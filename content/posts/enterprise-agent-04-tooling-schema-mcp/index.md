---
title: "Function Calling 进阶：Schema、按需工具与 MCP"
description: "用 Pydantic 与 JSON Schema 校验工具参数，按任务检索和加载工具，并划清 MCP 与企业治理的边界。"
slug: enterprise-agent-04-tooling-schema-mcp
date: 2026-12-30T20:26:00+08:00
draft: false
categories:
    - Programming
tags:
    - Agent
    - Function Calling
    - Pydantic
    - MCP
    - JSON Schema
series:
    - 企业 Agent 工程实战
series_order: 4
aliases:
    - enterprise-agent-02a-tooling-schema-mcp
---

上一篇给工具层加上了校验、权限、重试和幂等，其中 `validate_schema` 只覆盖了最基础的规则。这一篇把它用到边界上，再回答工具变多之后的两件事：模型生成的 JSON 怎么在代码里可靠校验，几十个工具要不要每轮全部塞进上下文。

## 先把 validate_schema 用到边界上

写一个临时脚本 `schema_probe.py`，专门喂几组容易出错的参数：

```python
from agentlab.tools import validate_schema

schema = {
    "type": "object",
    "required": ["priority"],
    "additionalProperties": False,
    "properties": {
        "priority": {"type": "string", "enum": ["P1", "P2", "P3", "P4"]},
        "top_k": {"type": "integer", "minimum": 1, "maximum": 8},
    },
}

print(validate_schema({"priority": "P2", "top_k": True}, schema))
print(validate_schema({"priority": "urgent"}, schema))
print(validate_schema({"priority": "P2", "debug": 1}, schema))
print(validate_schema({"top_k": 3}, schema))
```

运行后四行分别是：`top_k` 报“expected integer, got bool”、`priority` 报枚举不合法、`debug` 报未知字段、缺 `priority` 报 required。前两个尤其重要：Python 里 `True` 是 `bool` 的子类，手写校验器如果不单独挡 `bool`，就会把 `True` 当成整数 1 放过去；枚举和必填则挡住模型“顺手”的漂移。

## JSON Schema 用来描述，Pydantic 用来在代码里校验

工具定义通常用 JSON Schema，它跨语言、模型供应商能理解，也方便生成文档。上面的 `validate_schema` 是手写子集；生产项目更常用成熟校验库，避免自己实现漏掉边界。

如果项目允许第三方包，Python 里更常见的写法是 Pydantic：

```python
from typing import Literal

from pydantic import BaseModel, ConfigDict, Field, ValidationError


class CreateTicketArgs(BaseModel):
    model_config = ConfigDict(extra="forbid")

    title: str = Field(min_length=2, max_length=80)
    body: str = Field(min_length=2, max_length=1000)
    priority: Literal["P1", "P2", "P3", "P4"]
    idempotency_key: str = Field(min_length=4, max_length=100)


def parse_ticket_args(raw: object) -> CreateTicketArgs:
    try:
        return CreateTicketArgs.model_validate(raw)
    except ValidationError as exc:
        raise ValueError(exc.errors(include_url=False)) from exc
```

`extra="forbid"` 对应 JSON Schema 的 `additionalProperties: false`，能挡住模型顺手塞进来的未知字段；`Literal` 生成枚举；`model_validate` 不通过就抛 `ValidationError`，handler 根本不会执行。Pydantic 默认会做宽松转换，例如字符串 `"3"` 可能被转成整数；如果协议要求严格类型，要评估 `strict=True`。本系列为保持零依赖继续用手写校验器，两者要表达的是同一条规则：模型输出是不可信输入，服务端必须独立校验，不能把“模型说它合法”当结果。

## 工具很多时，先按阶段门控再检索

工具少的时候全量给模型没问题；几十上百个时，每轮都带全部 schema 会挤占上下文、拖慢选择，也把本不该出现的写工具暴露出来。最便宜的一层是阶段门控：

```python
TOOLS = [
    {"name": "kb.search", "stage": "read", "side_effect": False},
    {"name": "metrics.query", "stage": "read", "side_effect": False},
    {"name": "ticket.create", "stage": "write", "side_effect": True},
    {"name": "ticket.comment", "stage": "write", "side_effect": True},
]


def load_for_stage(tools, stage):
    return [t["name"] for t in tools if t["stage"] == stage]


print(load_for_stage(TOOLS, "read"))
print(load_for_stage(TOOLS, "write"))
```

当前处于“只读调查”阶段时只给 `kb.search` 和 `metrics.query`，进入写入阶段并完成确认后才加载两个写工具。门控放在检索之前，是硬过滤；真正按目录检索长尾工具（BM25 或向量）放在硬过滤之后，第 7 篇会做。

## MCP 解决哪一层

Function Calling 定义模型如何表达“我要调用哪个工具、参数是什么”。MCP（Model Context Protocol）进一步标准化工具和资源的发现、描述与调用，让不同客户端和服务器复用工具。可以先记住三个角色：Host 承载模型和用户交互，Client 是 Host 内与某个 Server 保持连接的协议客户端，Server 暴露工具、资源或提示词。

| 概念 | 作用 | 例子 |
| --- | --- | --- |
| Tools | 模型可发起的动作，可能产生副作用 | 查询指标、创建工单 |
| Resources | 应用或用户选择读取的上下文 | 文件、数据库记录、文档页面 |
| Prompts | 可复用的提示词模板 | 代码审查模板、故障复盘模板 |

一次典型交互是：`initialize` 协商协议版本和能力，`tools/list` 拿到工具和 schema，`tools/call` 发起调用。MCP 统一的是连接和接口形状，没有替业务系统解决授权、租户隔离、幂等写入、重试策略和审计。一个恶意的 MCP Server 同样可能用工具描述做注入，或诱导模型调用危险操作，不能因为用了协议就默认可信。

把第 3 篇的 `ToolRegistry` 扩展成企业 MCP 网关时，可以按一条链路设计：连接管理负责发现和重连，目录服务负责工具检索和 schema 版本，策略层做租户、scope、风险与审批，执行层负责超时、重试、幂等和审计，结果投影层做脱敏和截断。MCP 只落在连接和协议那一段，其余层仍属于你的 Agent 平台。

## 设计评审会追问

**问：模型已经按 JSON Schema 生成参数，为什么还要 Pydantic 校验？**

答：模型输出是不可信输入，供应商约束和提示词不能保证每次都合法。运行时要在 handler 前独立校验结构，再做语义、授权和业务检查。Pydantic 把 JSON 转成类型化对象，错误定位也更清楚。

**问：什么时候需要工具检索和按需加载？**

答：工具多、跨团队、按租户或阶段可用的集合不同，且全量 schema 明显挤占上下文或影响选择时。核心工具可直接加载，长尾工具按目录检索或让模型主动发现，同时保留硬权限过滤和漏召回兜底。

**问：MCP 和 Function Calling 是什么关系？**

答：Function Calling 解决模型如何表达工具意图；MCP 解决 Host/Client 如何连接外部 Server、发现工具和资源并调用。MCP 工具最终仍以模型可理解的函数描述出现，但权限、幂等、审计和结果治理仍由平台负责。

**问：接第三方 MCP Server 最担心什么？**

答：工具描述和返回值注入、权限过大、写操作不幂等、版本或 schema 悄悄变化、数据出域和审计缺失。需要来源审查、允许列表、最小权限、网络隔离、写操作审批与幂等、版本固定、输出投影和全链路 trace。

下一篇处理更长的任务：执行到一半进程退出，恢复时该从哪一步继续。

---

---

> 系列导航：[系列目录]({{< relref "/posts/enterprise-agent-course" >}}) · [上一篇：工具协议、重试与幂等]({{< relref "/posts/enterprise-agent-03-tools-protocol" >}}) · [下一篇：规划与恢复]({{< relref "/posts/enterprise-agent-05-planning-recovery" >}})
