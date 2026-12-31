---
title: "让模型能调用，也让故障能追责"
description: "用确认丢失和重复建单的场景，讲清工具 schema、权限、错误分类、重试与幂等键的设计。"
slug: enterprise-agent-03-tools-protocol
date: 2026-12-30T20:28:00+08:00
draft: false
categories:
    - Programming
tags:
    - Agent
    - 工具调用
    - 幂等
    - 重试
series:
    - 企业 Agent 工程实战
series_order: 3
aliases:
    - enterprise-agent-02-tools-protocol
---

上一篇的循环里，两个工具是“假”的：`kb.search` 和 `calc.expression` 直接返回结果，没有校验、权限、重试和幂等。这一篇把它们补成真的，从最容易出事故的场景开始：请求超时了，但服务端其实已经写成功。

用户对 Agent 说“帮我建个 P2 跟进工单”，模型调用 `ticket.create`，下游数据库提交后响应在网络上丢了。运行时看到超时，让模型重试，第二次又提交一遍。日志里两次调用都失败或成功，工单表里却多了两条记录。要避免这个结果，需要两层配合：工具层的重试策略，和服务端的幂等约束。

## 先给 models.py 补一个调用者身份

鉴权需要知道“谁在调用”。在 `agentlab/models.py` 末尾加一个 `Principal`：

```python
@dataclass
class Principal:
    tenant_id: str
    user_id: str
    scopes: tuple = ()
```

租户和 scopes 后面每篇都会用到。现在它只有三个字段，先够用。

## 重写工具层：校验、权限、重试、幂等

上一篇的 `ToolRegistry` 只有登记和调用。现在把它整个替换成完整版，写进 `agentlab/tools.py`：

```python
import time
from dataclasses import dataclass, field
from typing import Any, Callable

from .models import Principal, ToolCall


class ToolError(Exception):
    def __init__(self, code, message, *, retryable=False, details=None):
        super().__init__(message)
        self.code = code
        self.message = message
        self.retryable = retryable
        self.details = details or {}

    def to_dict(self):
        return {
            "code": self.code,
            "message": self.message,
            "retryable": self.retryable,
            "details": self.details,
        }


@dataclass
class ToolResult:
    ok: bool
    content: Any = None
    error: dict | None = None
    meta: dict = field(default_factory=dict)


@dataclass(frozen=True)
class ToolSpec:
    name: str
    description: str
    input_schema: dict
    handler: Callable
    required_scopes: tuple = ()
    side_effect: bool = False
    max_attempts: int = 1

    def public_schema(self):
        return {"name": self.name, "description": self.description, "input_schema": self.input_schema}


def _type_matches(expected, value):
    if expected == "object":
        return isinstance(value, dict)
    if expected == "array":
        return isinstance(value, list)
    if expected == "string":
        return isinstance(value, str)
    if expected == "integer":
        return isinstance(value, int) and not isinstance(value, bool)
    if expected == "number":
        return isinstance(value, (int, float)) and not isinstance(value, bool)
    if expected == "boolean":
        return isinstance(value, bool)
    return True


def validate_schema(value, schema, path="$"):
    errors = []
    expected = schema.get("type")
    if expected and not _type_matches(expected, value):
        return [f"{path}: expected {expected}, got {type(value).__name__}"]
    if "enum" in schema and value not in schema["enum"]:
        errors.append(f"{path}: value {value!r} is not in {schema['enum']!r}")
    if isinstance(value, dict):
        props = schema.get("properties", {})
        for key in schema.get("required", []):
            if key not in value:
                errors.append(f"{path}.{key}: required property is missing")
        if schema.get("additionalProperties") is False:
            for key in value:
                if key not in props:
                    errors.append(f"{path}.{key}: additional property is not allowed")
        for key, item in value.items():
            if key in props:
                errors.extend(validate_schema(item, props[key], f"{path}.{key}"))
    if isinstance(value, list):
        item_schema = schema.get("items")
        if item_schema:
            for index, item in enumerate(value):
                errors.extend(validate_schema(item, item_schema, f"{path}[{index}]"))
    if isinstance(value, (int, float)) and not isinstance(value, bool):
        if "minimum" in schema and value < schema["minimum"]:
            errors.append(f"{path}: must be >= {schema['minimum']}")
        if "maximum" in schema and value > schema["maximum"]:
            errors.append(f"{path}: must be <= {schema['maximum']}")
    if isinstance(value, str):
        if "minLength" in schema and len(value) < schema["minLength"]:
            errors.append(f"{path}: shorter than {schema['minLength']}")
        if "maxLength" in schema and len(value) > schema["maxLength"]:
            errors.append(f"{path}: longer than {schema['maxLength']}")
    return errors


class ToolRegistry:
    def __init__(self, sleeper=None):
        self._tools = {}
        self._idempotency_cache = {}
        self._sleeper = sleeper or time.sleep

    def register(self, spec: ToolSpec):
        self._tools[spec.name] = spec

    def schemas(self):
        return [self._tools[name].public_schema() for name in sorted(self._tools)]

    def execute(self, call: ToolCall, principal: Principal) -> ToolResult:
        spec = self._tools.get(call.name)
        if spec is None:
            return ToolResult(ok=False, error=ToolError("UNKNOWN_TOOL", f"没有名为 {call.name} 的工具").to_dict())

        errors = validate_schema(call.arguments, spec.input_schema)
        if errors:
            return ToolResult(ok=False, error=ToolError(
                "INVALID_ARGUMENTS", "工具参数不符合 schema", details={"fields": errors},
            ).to_dict())

        missing = sorted(set(spec.required_scopes) - set(principal.scopes))
        if missing:
            return ToolResult(ok=False, error=ToolError(
                "PERMISSION_DENIED", "当前主体无权调用该工具", details={"missing_scopes": missing},
            ).to_dict())

        cache_key = None
        if spec.side_effect:
            raw = call.arguments.get("idempotency_key")
            if not isinstance(raw, str) or not raw.strip():
                return ToolResult(ok=False, error=ToolError(
                    "IDEMPOTENCY_KEY_REQUIRED", "有副作用的工具必须携带 idempotency_key",
                ).to_dict())
            cache_key = (principal.tenant_id, call.name, raw.strip())
            if cache_key in self._idempotency_cache:
                return ToolResult(ok=True, content=self._idempotency_cache[cache_key].content, meta={"cached": True})

        last_error = None
        attempts = max(1, spec.max_attempts)
        for attempt in range(1, attempts + 1):
            try:
                content = spec.handler(call.arguments, principal)
                result = ToolResult(ok=True, content=content, meta={"attempts": attempt})
                if cache_key is not None:
                    self._idempotency_cache[cache_key] = result
                return result
            except ToolError as exc:
                last_error = exc
                if not exc.retryable or attempt >= attempts:
                    break
                self._sleeper(min(0.05, 0.005 * (2 ** (attempt - 1))))
            except Exception as exc:
                last_error = ToolError("INTERNAL_TOOL_ERROR", f"工具内部异常: {type(exc).__name__}")
                break

        error = last_error or ToolError("TOOL_FAILED", "工具执行失败")
        return ToolResult(ok=False, error=error.to_dict(), meta={"attempts": attempts})
```

执行顺序是固定的：先查工具是否存在，再查 schema，再查 scope，最后才进 handler。校验发生在业务逻辑之前，参数错了下游根本不会被碰到。注意 handler 的返回值变了：上一篇里 handler 直接返回 `ToolResult`，现在它只返回业务内容（dict 或值），由 `execute` 负责包成 `ToolResult`；handler 抛 `ToolError` 时，`execute` 再按错误码和可重试标记处理。

## 再写一个带幂等的工单服务

新建 `agentlab/tickets.py`。这里没有数据库，用内存字典加一把锁模拟，关键是 `_idempotency` 这张表：同一个 `(tenant_id, idempotency_key)` 只允许对应一张工单。

```python
import hashlib
import threading
from copy import deepcopy

from .tools import ToolError


class TicketService:
    def __init__(self):
        self._lock = threading.Lock()
        self._tickets = {}
        self._idempotency = {}          # (tenant_id, idempotency_key) -> ticket_id
        self._transient = {}            # (tenant_id, idempotency_key) -> 剩余失败次数
        self._ack_loss = set()          # 提交后模拟确认丢失一次的键

    def inject_transient_failures(self, tenant_id, idempotency_key, count):
        self._transient[(tenant_id, idempotency_key)] = count

    def inject_ack_loss_after_commit(self, tenant_id, idempotency_key):
        self._ack_loss.add((tenant_id, idempotency_key))

    def create(self, tenant_id, title, body, priority, idempotency_key):
        key = (tenant_id, idempotency_key)
        with self._lock:
            remaining = self._transient.get(key, 0)
            if remaining > 0:
                self._transient[key] = remaining - 1
                raise ToolError("UPSTREAM_UNAVAILABLE", "工单服务暂时不可用", retryable=True)

            existing = self._idempotency.get(key)
            if existing is None:
                digest = hashlib.sha256(f"{tenant_id}:{idempotency_key}".encode()).hexdigest()[:8]
                ticket_id = f"T-{digest}"
                self._tickets[ticket_id] = {
                    "ticket_id": ticket_id,
                    "tenant_id": tenant_id,
                    "title": title,
                    "body": body,
                    "priority": priority,
                    "status": "open",
                    "idempotency_key": idempotency_key,
                }
                self._idempotency[key] = ticket_id
            else:
                ticket_id = existing

            if key in self._ack_loss:
                self._ack_loss.remove(key)
                raise ToolError(
                    "UPSTREAM_ACK_LOST",
                    "写入已经提交，但确认响应在返回途中丢失",
                    retryable=True,
                    details={"ambiguous": True},
                )
            return deepcopy(self._tickets[ticket_id])

    def count(self, tenant_id=None):
        with self._lock:
            if tenant_id is None:
                return len(self._tickets)
            return sum(1 for t in self._tickets.values() if t["tenant_id"] == tenant_id)
```

注意 `create` 里先写库、再抛 `UPSTREAM_ACK_LOST` 的顺序：它模拟的是“副作用已经发生，只是调用方没收到确认”。这类模糊错误不能靠“再来一次”解决，只能靠服务端按幂等键去重。

## 跑三种故障

在 `main.py` 里接上工单工具，逐个试：

```python
from agentlab.models import Principal, ToolCall
from agentlab.tools import ToolRegistry, ToolSpec
from agentlab.tickets import TicketService

tickets = TicketService()
registry = ToolRegistry()
registry.register(ToolSpec(
    name="ticket.create",
    description="在当前租户创建一个服务台工单，必须带稳定幂等键",
    input_schema={
        "type": "object",
        "required": ["title", "body", "priority", "idempotency_key"],
        "additionalProperties": False,
        "properties": {
            "title": {"type": "string", "minLength": 2, "maxLength": 80},
            "body": {"type": "string", "minLength": 2, "maxLength": 1000},
            "priority": {"type": "string", "enum": ["P1", "P2", "P3", "P4"]},
            "idempotency_key": {"type": "string", "minLength": 4, "maxLength": 100},
        },
    },
    required_scopes=("ticket.write",),
    side_effect=True,
    max_attempts=3,
    handler=lambda args, principal: tickets.create(
        principal.tenant_id, args["title"], args["body"], args["priority"], args["idempotency_key"],
    ),
))

writer = Principal(tenant_id="acme", user_id="u1", scopes=("ticket.write",))
base = {
    "title": "VPN 连不上",
    "body": "Atlas Access 提示 TUN-17",
    "priority": "P2",
    "idempotency_key": "vpn-followup-1",
}

# 场景一：缺字段
missing = dict(base)
missing.pop("priority")
r1 = registry.execute(ToolCall(id="c1", name="ticket.create", arguments=missing), writer)
print(r1.ok, r1.error["code"], r1.error["details"])
print("工单数:", tickets.count("acme"))

# 场景二：没权限
reader = Principal(tenant_id="acme", user_id="u2", scopes=("kb.read",))
r2 = registry.execute(ToolCall(id="c2", name="ticket.create", arguments=base), reader)
print(r2.ok, r2.error["code"], r2.error["details"])
print("工单数:", tickets.count("acme"))

# 场景三：提交成功但确认丢失
tickets.inject_ack_loss_after_commit("acme", "vpn-followup-1")
r3 = registry.execute(ToolCall(id="c3", name="ticket.create", arguments=base), writer)
print(r3.ok, r3.meta, r3.content["ticket_id"])
print("工单数:", tickets.count("acme"))
```

三个场景的输出分别是：`INVALID_ARGUMENTS` 且工单数为 0；`PERMISSION_DENIED` 且工单数为 0；第三个场景 `ok=True`、`attempts` 为 2、工单数为 1。第三个场景里，第一次 handler 调用已经写入并抛出 `UPSTREAM_ACK_LOST`，注册表按可重试错误重试，第二次调用命中服务端幂等键，返回同一张工单，没有新增。

## 工具不是函数名加一句描述

注册一个工具时，至少要明确六件事：它做什么、参数 schema、调用者需要什么权限、是否有副作用、最多重试几次、成功后返回什么结构。`ToolSpec` 把这些字段放在一起：

| 字段 | 作用 | 缺失后的典型事故 |
| --- | --- | --- |
| `name` 与 `description` | 让模型知道何时选它 | 模型把查询工具当写入工具用 |
| `input_schema` | 在进入 handler 前校验参数 | 空标题、非法优先级到达下游 |
| `required_scopes` | 服务端鉴权 | 提示词被绕过，普通员工写入财务数据 |
| `side_effect` | 标记写操作，强制幂等键 | 创建、扣款、发信被重复执行 |
| `max_attempts` | 限制瞬时错误重试 | 下游故障时放大流量 |
| 返回结构 | 给模型和评测器稳定字段 | 模型只能猜一段自然语言里有没有成功 |

描述要帮模型做选择，也要把边界说清。`kb.search` 应说明结果带权限过滤和引用；`ticket.create` 应说明必须有稳定的 `idempotency_key`。描述里写“强大、智能、万能”没有用，写出输入、输出和限制才有用。

## 重试之前先分类错误

不是所有失败都该重试。参数错误、权限不足、资源不存在、业务规则拒绝，重试一百次结果也一样，而且会拖慢响应。连接重置、上游 503、明确的短暂限流通常可重试。最麻烦的是模糊错误：超时、连接中断、确认响应丢失，调用方不知道副作用是否已经发生。

`tickets.py` 里 `UPSTREAM_UNAVAILABLE` 和 `UPSTREAM_ACK_LOST` 都标了 `retryable=True`，但含义不同：前者还没提交，重试是安全的；后者已经提交，重试靠服务端幂等键去重。把两者都标成可重试，是把“再试一次”交给工具层，而把“重复不产生效果”交给服务端。

## 幂等键属于业务动作

幂等键不能每次请求随机生成。随机 UUID 每次重试都不一样，等于没有幂等。`vpn-followup-1` 表示“为这个 VPN 问题补一次诊断包”，它由具体业务动作确定。用户重复点击同一个提交按钮，或系统重试同一个动作，都应得到同一个键。

键的粒度也要想清楚。一个会话一个键，会把同一会话里两个不同的创建动作误判成重复；一次工具调用一个键，如果模型重试时重新生成了调用 ID，又会失效。工程上通常由工作流节点生成，例如 `tenant + workflow_run_id + step_id`，或在写操作前把键固化进待执行计划。

这里还有两层保护。注册表的 `_idempotency_cache` 挡住进程内完全相同的重复调用；真正的安全底座是 `TicketService` 的 `_idempotency` 表，它挡得住“第一次请求已到服务端，但本进程没收到响应”甚至进程重启后的重复。只做内存缓存不够，只做 `SELECT` 再 `INSERT` 也不够，并发下两个请求可能都查不到。数据库唯一约束或等价的原子条件写入才是最后一道线。

## 亲手改坏它

把 `ticket.create` 的 `max_attempts` 临时改成 2，给同一个键先注入两次 `UPSTREAM_UNAVAILABLE`，再执行：两次重试都用完，结果以 `UPSTREAM_UNAVAILABLE` 失败，工单数还是 0。这说清了一件事：重试次数解决“给瞬时错误几次机会”，解决不了“第三次之后仍然失败”。

再把确认丢失场景里 `UPSTREAM_ACK_LOST` 的 `retryable` 改成 `False` 跑一次：工具直接失败，模型会说创建失败，但服务端其实已有工单。这类不一致要靠对账、查询幂等状态或让写接口返回可查询的操作 ID 解决，不能靠模型猜。

## 设计评审会追问

**问：有了重试，为什么还要幂等？**

答：重试提高瞬时故障下的成功率，同时制造重复请求。幂等保证同一业务动作执行多次和一次的效果一致。尤其超时和确认丢失属于模糊失败，调用方无法判断第一次是否提交，必须让服务端按幂等键去重。

**问：幂等缓存和数据库唯一约束选哪个？**

答：缓存只能作为性能优化或进程内快速去重，进程退出、实例切换、缓存淘汰都会丢。数据库唯一约束配合事务或条件写入，能处理并发和重启。生产上两者可以同时存在，但正确性由持久层保证。

**问：所有工具都重试三次合适吗？**

答：不合适。读操作和明确可重试的瞬时错误可以有限重试，带退避和抖动；参数、权限、业务拒绝不重试；写操作只在幂等保护和明确错误分类下重试，并设总超时和重试预算，避免下游故障时放大流量。

**问：工具结果里有敏感信息怎么办？**

答：入参在 trace 里按字段脱敏，工具返回给模型前最小化，验证码、密钥、令牌不进入模型和日志。审计需要时只留摘要或受控引用。这个脱敏函数会在第 10 篇写出来。

下一篇处理工具变多之后的问题：模型生成的 JSON 怎么可靠校验，几十个工具要不要每轮全塞进上下文，不同团队的工具怎么用统一协议接进来。

---

---

> 系列导航：[系列目录]({{< relref "/posts/enterprise-agent-course" >}}) · [上一篇：执行循环]({{< relref "/posts/enterprise-agent-02-agent-loop" >}}) · [下一篇：Schema、按需工具与 MCP]({{< relref "/posts/enterprise-agent-04-tooling-schema-mcp" >}})
