---
title: "第 10 篇 · 排障与成本：trace、指标和预算护栏"
description: "用 trace、分层指标和调用前预算护栏，定位 Agent 退化并避免一个循环把成本打穿。"
slug: enterprise-agent-10-operability
date: 2026-12-30T20:14:00+08:00
draft: false
categories:
    - Programming
tags:
    - Agent
    - 可观测性
    - 成本控制
    - 稳定性
series:
    - 企业 Agent 工程实战
series_order: 10
aliases:
    - enterprise-agent-08-operability
---

门禁管的是发布前。线上半夜出问题，还得靠 trace。凌晨两点，服务台 Agent 的任务成功率从 94% 掉到 81%，接口平均延迟只涨了 40 毫秒。盯着接口监控看不出原因，得把一次任务里的模型、工具、token 和成本串起来。下面先写脱敏，再写 trace 和成本模型。

## 写 telemetry.py

新建 `agentlab/telemetry.py`：

```python
import json
import time
import uuid
from contextlib import contextmanager
from dataclasses import dataclass, field
from pathlib import Path


_SECRET_WORDS = ("authorization", "api_key", "apikey", "password", "secret", "token", "cookie")


def redact(value):
    if isinstance(value, dict):
        cleaned = {}
        for key, item in value.items():
            lowered = str(key).lower()
            if any(word in lowered for word in _SECRET_WORDS) and lowered not in {"input_tokens", "output_tokens"}:
                cleaned[key] = "[REDACTED]"
            else:
                cleaned[key] = redact(item)
        return cleaned
    if isinstance(value, list):
        return [redact(item) for item in value]
    return value


@dataclass
class Span:
    trace_id: str
    span_id: str
    parent_id: str | None
    name: str
    start_ms: float
    duration_ms: float = 0.0
    status: str = "ok"
    attributes: dict = field(default_factory=dict)

    def to_dict(self):
        return {
            "trace_id": self.trace_id, "span_id": self.span_id, "parent_id": self.parent_id,
            "name": self.name, "start_ms": self.start_ms,
            "duration_ms": round(self.duration_ms, 3),
            "status": self.status, "attributes": redact(self.attributes),
        }


class Tracer:
    def __init__(self, trace_id=None):
        self.trace_id = trace_id or uuid.uuid4().hex[:16]
        self.spans = []
        self._stack = []

    @contextmanager
    def span(self, name, **attributes):
        span = Span(
            trace_id=self.trace_id,
            span_id=uuid.uuid4().hex[:12],
            parent_id=self._stack[-1] if self._stack else None,
            name=name,
            start_ms=time.time() * 1000,
            attributes=dict(attributes),
        )
        started = time.perf_counter()
        self._stack.append(span.span_id)
        try:
            yield span
        except BaseException as exc:
            span.status = "error"
            span.attributes["error_type"] = type(exc).__name__
            span.attributes["error"] = str(exc)
            raise
        finally:
            self._stack.pop()
            span.duration_ms = (time.perf_counter() - started) * 1000
            self.spans.append(span)

    def write_jsonl(self, path):
        target = Path(path)
        target.parent.mkdir(parents=True, exist_ok=True)
        with target.open("w", encoding="utf-8") as handle:
            for span in self.spans:
                handle.write(json.dumps(span.to_dict(), ensure_ascii=False) + "\n")


@dataclass(frozen=True)
class ModelPrice:
    input_per_million: float
    output_per_million: float


class CostModel:
    DEFAULT_PRICES = {
        "replay-model": ModelPrice(0.50, 2.00),
        "small": ModelPrice(0.20, 0.80),
        "medium": ModelPrice(1.00, 4.00),
        "frontier": ModelPrice(5.00, 20.00),
    }

    def __init__(self, prices=None):
        self.prices = {**self.DEFAULT_PRICES, **(prices or {})}

    def price(self, model_id):
        if model_id in self.prices:
            return self.prices[model_id]
        if model_id.startswith("small"):
            return self.prices["small"]
        if model_id.startswith("frontier"):
            return self.prices["frontier"]
        return self.prices["medium"]

    def cost_usd(self, model_id, input_tokens, output_tokens):
        price = self.price(model_id)
        return (input_tokens * price.input_per_million + output_tokens * price.output_per_million) / 1_000_000
```

`redact` 会把 `api_key`、`password`、`authorization` 这类字段替换掉，同时留下 `input_tokens`、`output_tokens`。这两个名字里虽然也有 token，记的却是用量。`Tracer.span` 用上下文管理器串起父子 span；遇到异常，先把状态标成 error，再原样抛出。

## 跑一段 trace，看成本和脱敏

`main.py` 里直接演示：

```python
from agentlab.telemetry import CostModel, Tracer

tracer = Tracer()

def model_call():
    with tracer.span("model.call", model="replay-model", input_tokens=1713, output_tokens=70):
        return "ok"

def tool_call():
    with tracer.span("tool.calc.expression", expression="650*3+120*3", authorization="sk-secret"):
        return 2310

with tracer.span("agent.run", tenant_id="acme"):
    model_call()
    tool_call()

tracer.write_jsonl(".runs/trace.jsonl")
print(open(".runs/trace.jsonl", encoding="utf-8").read())

cost = CostModel()
print("成本:", cost.cost_usd("replay-model", 1713, 70))
```

打开 `.runs/trace.jsonl` 会看到三个 span：`agent.run` 是顶层，`model.call` 和 `tool.calc.expression` 的 `parent_id` 指向它；工具 span 里的 `authorization` 被写成 `[REDACTED]`。成本约 0.001 美元：1713 输入 token 按每百万 0.5 美元、70 输出 token 按每百万 2 美元。这些单价只是演示值，别拿去做报价。

## trace 回答“哪一步错了”，指标回答“整体怎样”

出问题时，日志能告诉你某个时刻发生了什么，指标反映系统整体状态，trace 则把一次请求里的因果链串起来。线上 trace 至少带租户、模型名和版本、提示词模板版本、工具版本、索引版本、重试次数、输入输出 token、预估成本、错误码和最终停止原因。凭证、密码、验证码和完整个人数据不能进 span。

指标层面至少拆四组：体验看 p50/p95、首 token 或首响应时间；效果看任务成功、拒答正确、引用完整；可靠性看模型错误、工具成功率、重试率、超时、预算终止；资源看每个任务的 token、模型费用、检索费用、缓存命中率。按租户、场景、模型版本、工具版本和索引版本打标签，才能知道退化影响了谁。平均值会掩盖两类问题：长尾延迟和多步循环，要给连续相同工具调用、超过常规步数、重试集中触发告警。

## 成本控制放在调用之前

成本主要是输入 token、输出 token、重试和失败任务。控制成本，先看每个 token 换来了多少任务价值：裁剪上下文、缓存稳定前缀和检索结果、限制输出长度、把简单分类路由到小模型、失败重试设上限。预算护栏分三层：请求前估算最大成本，超过直接拒绝或降级；运行中累计，超过阈值停止后续动作；租户和全局做配额与限流。护栏要定义“超过了怎么办”：读取类任务可以返回已有结果并说明预算不足，需要外部写入的任务应停在未执行状态，保留 checkpoint，等确认后再继续，不要让模型在下一轮自己决定提高上限。

## 亲手改坏它

给 `Tracer.span` 加一个 `api_key="abc"` 属性，确认写进 JSONL 时被脱敏。再故意让一个 span 抛异常，观察它的 `status` 变成 `error`、`error_type` 被记下，而且异常没有被吞掉。最后把 `CostModel.cost_usd` 的模型名换成 `frontier`，看同样 1713/70 token 的成本怎么变。这样也能理解，为什么换便宜模型这件事，可以放到裁剪上下文等工作之后再做评估。

## 设计评审会追问

问：线上任务成功率下降，你怎么查？

答：先按租户、场景、模型版本、索引版本和工具版本切范围，结合失败分类判断问题出在检索、工具、模型还是系统。再对比成功和失败 trace，找最近变更和证据缺口，做离线重放或小流量验证，最后决定回滚、修补或调整路由。

问：如何控制 Agent 成本？

答：减少无效上下文和重复检索，做提示词缓存与结果缓存，按任务路由模型，限制最大输出和重试，设置请求预算、运行中护栏和租户配额。指标要落到每个成功任务的成本上，调用单价只是其中一项。

问：trace 里要记录什么，不能记录什么？

答：要记录可关联的 trace/span、版本、耗时、状态、工具名、重试、token、成本、错误码和脱敏业务标识；密码、密钥、验证码、完整证件和未授权内容不要进 trace。采样要覆盖错误、慢请求和高风险写操作。

问：模型服务挂了怎么降级？

答：按场景定义：查证类不能无依据作答，可返回暂不可用或引导人工；排序类回退融合分；摘要类保留最近消息；写入类依赖幂等和对账。降级路径要演练，并在指标里显式标记。

下一篇看模型生成代码以后怎么执行：AST 白名单能挡什么，子进程和超时又补上哪一层。

---

> 系列导航：[系列目录]({{< relref "/posts/enterprise-agent-course" >}}) · [上一篇：评测与门禁]({{< relref "/posts/enterprise-agent-09-evaluation" >}}) · [下一篇：代码执行安全]({{< relref "/posts/enterprise-agent-11-sandbox-security" >}})
