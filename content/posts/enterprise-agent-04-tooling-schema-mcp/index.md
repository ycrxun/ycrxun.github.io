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

> 系列导航：[系列目录]({{< relref "/posts/enterprise-agent-course" >}}) · [上一篇：工具协议、重试与幂等]({{< relref "/posts/enterprise-agent-03-tools-protocol" >}}) · [下一篇：规划与恢复]({{< relref "/posts/enterprise-agent-05-planning-recovery" >}})

上一篇用 `ticket.create` 讲清了 schema、权限、重试和幂等。工具多起来以后，会出现三个新问题：模型生成的 JSON 怎样在代码里可靠校验；几十上百个工具是否每轮都要全部塞进上下文；不同团队提供的工具如何用统一协议接入。这一篇把这三个问题落到 Pydantic、JSON Schema、工具检索和 MCP。

## Function Calling 只产生受约束的意图

模型返回的 `tool_calls` 里，名称和参数仍然可能错：缺必填字段、多传字段、把 `P2` 写成 `urgent`、把数字写成字符串、嵌套对象结构不对。模型供应商会尽量按工具 schema 生成，但服务端不能把“模型说它合法”当成校验结果。

一个工具边界至少有四层检查。

1. **结构校验**：是不是合法 JSON，字段、类型、枚举、长度、范围和嵌套结构是否正确。
2. **语义校验**：日期是否合理、金额精度、开始时间是否早于结束时间、值之间是否矛盾。
3. **授权校验**：调用者是否有 scope，是否只能操作当前租户和本人资源。
4. **业务不变量**：工单状态是否允许、额度是否足够、是否需要审批。

JSON Schema 和 Pydantic 主要服务第一层，也能表达部分第二层；权限和业务不变量仍要业务代码或服务端策略完成。

## JSON Schema 用来描述，Pydantic 用来在代码里校验

Function Calling 的工具定义通常使用 JSON Schema。它跨语言、可被模型供应商理解，也方便生成文档。项目里的 `validate_schema` 手写了本项目用到的子集：`type`、`required`、`properties`、`additionalProperties`、`enum`、数值范围、字符串长度和数组元素。生产项目更常用成熟校验库，避免自己实现时漏掉边界。

Python 里，Pydantic 适合把外部输入解析成有类型的对象。下面是 `ticket.create` 参数的一个 Pydantic v2 写法：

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
        # 日志保留字段位置和错误类型，不要把未经处理的敏感参数写得到处都是。
        raise ValueError(exc.errors(include_url=False)) from exc
```

`extra="forbid"` 对应 JSON Schema 的 `additionalProperties: false`，可以挡住模型顺手塞进来的未知字段。`Literal` 生成枚举约束。`model_validate` 不通过时抛 `ValidationError`，工具 handler 根本不会执行。

如果模型协议需要 JSON Schema，可以让 Pydantic 生成：

```python
schema = CreateTicketArgs.model_json_schema()
```

生成结果可能包含 `$defs`、`anyOf`、默认值、格式约束等，不同模型供应商对 JSON Schema 子集的支持并不完全一致。上线前要检查目标模型是否支持某个关键字，必要时简化 schema，并在运行时继续用 Pydantic 完整校验。不要让“提供给模型的简化 schema”替代服务端校验。

## 严格模式之外，还有类型转换的坑

Pydantic 默认会在一些场景做宽松转换，例如字符串 `"3"` 可能被转成整数。如果协议要求严格类型，需要评估 `strict=True` 或字段级严格约束。对于工具参数，宽松转换有时方便，有时会把歧义悄悄藏起来：模型本来传错类型，服务端却替它修正了。

几个容易忽略的细节：

- `bool` 与 `int` 在 Python 里关系特殊，JSON Schema 校验时 `True` 不能被当成整数 1；手写校验器尤其要检查。
- `Optional` 表示字段可为 `null`，带默认值的字段表示可省略，两者语义不同；给模型的 schema 要写清 required。
- 日期、枚举和货币不要只靠字符串长度，能表达为 ISO 格式、固定枚举或整数最小单位就写出来。
- 嵌套结构中，错误信息要能定位到 `items[2].amount` 这样的路径，便于模型修正，也便于排查。
- schema 本身也要版本化。新增必填字段会破坏旧客户端和保存的 checkpoint，应先加可选字段、兼容迁移，再收紧。

为了保持标准库离线运行没有引入 Pydantic，`tools.py` 的手写校验器覆盖了同一组基础规则。实际项目可以把 `parse_ticket_args` 放在 handler 前，与 `ToolRegistry` 现有的结构校验合并或替换。测试不要只测正常参数，还要覆盖缺字段、未知字段、非法枚举、过短字符串、越界数字和数组元素类型错误。

## 工具很多时，为什么不能每轮全部加载

十个以内工具直接全量提供问题不大。增长到几十、上百个时，每轮请求都携带所有名称、描述和完整 JSON Schema，会带来三类问题。

第一是上下文预算。每个 schema 可能几百 token，一百个工具就是几万 token；这些内容每轮都重复，挤掉用户约束和工具结果，还增加缓存和传输成本。

第二是选择质量。名称相近、描述重叠的工具越多，模型越容易选错；未被使用的长尾工具会干扰常见任务。

第三是权限和维护。不同租户、角色、套餐能用的工具不同。如果只是把全量工具都塞给模型再靠提示词“不要调用”，既浪费上下文，也让越权风险留在应用层。

按需加载工具的目标是：先根据当前任务找到少量候选工具，再给模型加载这些工具的完整 schema；调用前继续做服务端鉴权。

```text
用户目标 + 当前阶段 + 用户角色
        │
        ▼
工具目录检索（名称/描述/标签/示例/风险）
        │ top-k 候选
        ▼
加载完整 schema + 可用性检查
        │
        ▼
模型选择并生成参数 ──> 结构校验 ──> 授权/审批 ──> 执行
```

可以分三种粒度组合。

**命名空间和阶段门控**成本最低。当前处于“只读调查”阶段，就只暴露 `kb.*`、`metrics.*`、`logs.query`；进入“写入”阶段并完成确认后，才加载 `ticket.create`。核心高频工具固定置顶，不必每轮检索。

**工具目录检索**适合长尾工具很多的产品。每个工具建一条可检索记录：名称、用途、输入输出摘要、标签、典型说法、所需 scope、是否有副作用。可以用 BM25、向量或混合检索，先取前 5 到 10 个候选，再加载完整 schema。工具描述要围绕“何时使用”，同时写“何时不要使用”，两者比华丽描述更有价值。

**真正的按需发现**是模型先调用 `tool_search` 或读取资源清单，再请求激活某个工具。MCP 的动态工具列表和资源读取可以支持这种模式，但会增加一次模型或协议往返，延迟敏感场景更适合服务端预检索。

按需加载也有风险。检索器漏掉唯一能解决问题的长尾工具，模型会硬用相似工具或直接答不出；目录筛选还可能出现“明明有权限但没加载”的情况。工程上要保留核心工具白名单、支持模型或用户主动搜索工具目录、记录工具检索未命中日志，并用带目标的工具选择评测集衡量 recall@k、误选率和 token 节省。

项目里的 `ToolRegistry.schemas()` 目前返回全部工具，因为只有五个，适合看清协议。扩展时不要直接改成一个全局向量库就结束，应先按 tenant、role、阶段和风险做硬过滤，再在可用集合里检索和加载。

## MCP 解决哪一层问题

Model Context Protocol（MCP）是一套开放协议，用统一方式把模型应用连接到外部工具和数据源。它常基于 JSON-RPC 2.0，让 Host/Client 与 MCP Server 协商能力、发现和调用能力。

可以先记住三个角色和服务端提供的三类内容。

| 概念 | 作用 | 例子 |
| --- | --- | --- |
| Host | 承载模型和用户交互的应用 | IDE、聊天客户端、企业 Agent 平台 |
| Client | Host 内与某个 Server 保持连接的协议客户端 | 负责初始化、请求和通知 |
| Server | 暴露工具、资源或提示词的服务 | 工单系统、代码仓库、知识库连接器 |
| Tools | 模型可发起的动作，可能产生副作用 | 查询指标、创建工单、执行查询 |
| Resources | 应用或用户选择读取的上下文资源 | 文件、数据库记录、文档页面 |
| Prompts | 可复用的提示词模板或工作流入口 | 代码审查模板、故障复盘模板 |

Tools 通常由模型决定是否调用，Resources 偏向应用或用户选择的上下文，Prompts 是可选择的模板。把工单系统接成 MCP Server，Agent 不必为每个工具写一套专有适配器，Host 也可以通过标准请求发现工具列表和 schema。

传输方式常见两类。本地进程通过 stdio 通信，部署简单，Server 随 Host 启动；远程服务使用 Streamable HTTP 等 HTTP 传输，需要处理认证、会话、超时和网络访问控制。早期一些实现使用 HTTP+SSE，阅读方案时要区分传输细节和上层 tools/resources/prompts 模型。

一次典型交互可以简化为：

```text
Client ── initialize（协议版本、能力）──> Server
Client <─ server capabilities ────────── Server
Client ── tools/list ──────────────────> Server
Client <─ tools + inputSchema ────────── Server
Client ── tools/call(name, arguments) ─> Server
Client <─ content / structuredContent ── Server
```

MCP 的实际消息还包含请求 ID、分页游标、错误码、通知和资源模板等。Host 在调用前要把动态发现的工具纳入自己的权限与审批模型，不能因为 Server 返回了 `delete_all` 就自动允许模型调用。

## MCP 没有替你解决的事

MCP 统一的是连接和接口形状，企业落地仍要自己解决治理问题。

**身份与授权。** Server 看到的请求属于哪个租户、哪个用户、拥有哪些 scope？远程 MCP 常涉及 OAuth、短期令牌和按连接授权；多租户平台要把 Principal 传到网关或 Server，并按用户而不是按服务账号做最小权限。

**工具信任。** 安装一个 MCP Server 相当于引入一批可被模型调用的远程能力。企业应维护允许列表、来源和版本，审查 Server 描述与 schema 变更，限制网络出口；对写工具要求审批、幂等键和审计。恶意 Server 可能用工具描述做提示注入，或在返回内容里诱导模型继续调用危险工具。

**幂等与重试。** JSON-RPC 请求超时只说明调用方没收到结果，不说明服务端没有提交。写工具仍要业务幂等键、持久去重、可查询操作状态和对账，MCP 协议本身不会让扣款或建单变成恰好一次。

**返回内容治理。** Tool result 里的文本、图片、资源链接都可能是外部数据。进入模型前要标记可信级别、截断敏感字段、限制大小，并把它当数据而非指令。RAG 的权限、时效和注入防护同样适用于资源内容。

**可观测性。** 需要记录 Server、工具版本、调用延迟、错误码、重试、参数摘要和结果大小，传播 trace 上下文，但不要把令牌、验证码和完整敏感参数写入日志。

**版本与能力差异。** 不同 Server 支持的协议版本、分页、结构化输出和传输方式可能不同。Host 要在初始化时协商能力，对未知字段宽容、对关键能力缺失明确降级；工具列表变化要记录版本和 diff，避免模型在不知情时调用刚被替换的实现。

把项目里的 `ToolRegistry` 扩展成企业 MCP 网关时，可以按一条清楚链路设计：连接管理负责发现和重连，目录服务负责工具检索和 schema 版本，策略层做租户、scope、风险与审批，执行层负责超时、重试、幂等和审计，结果投影层做脱敏和截断。MCP 位于连接和协议部分，其余层仍属于你的 Agent 平台。

## 三个动手练习

第一，把 `ticket.create` 的 schema 写成 Pydantic 模型，分别传入缺少 `priority`、`priority="urgent"`、多一个 `debug=True`、`idempotency_key="abc"` 的参数，检查 `ValidationError` 的字段路径，并和项目手写校验器的错误结构对比。

第二，准备 30 到 50 个工具描述，覆盖查询、统计、通知、写入、审批、代码和知识库。给 20 个自然语言任务标注应使用的工具，比较“全量 schema”和“目录检索 top 5 再加载 schema”的工具 recall@k、最终选对率、每轮 schema token 和延迟。不要只看省了多少 token，也看漏掉了什么。

第三，画一张 MCP 写调用时序图，标出初始化、发现、调用、超时重试和审计位置。假设工单 Server 在提交后断开连接，回答三个问题：恢复时如何避免重复建单，哪个组件保存幂等键，工具返回中的不可信文本由哪一层处理。

## 设计评审会追问

**问：模型已经按 JSON Schema 生成参数，为什么还要 Pydantic 校验？**

答：模型输出是不可信输入，供应商约束和提示词不能保证每次都合法。运行时要在 handler 前独立校验结构，再做语义、授权和业务检查。Pydantic 把 JSON 转成类型化对象，错误定位也更清楚。

**问：什么时候需要工具检索和按需加载？**

答：工具多、跨团队、按租户或阶段可用的集合不同，且全量 schema 明显挤占上下文或影响选择时。核心工具可直接加载，长尾工具按目录检索或让模型主动发现，同时保留硬权限过滤和漏召回兜底。

**问：MCP 和 Function Calling 是什么关系？**

答：Function Calling 解决模型如何表达工具意图；MCP 解决 Host/Client 如何连接外部 Server、发现工具和资源并调用。MCP 工具最终仍以模型可理解的函数或工具描述出现，但权限、幂等、审计和结果治理仍由平台负责。

**问：接第三方 MCP Server 最担心什么？**

答：工具描述和返回值注入、权限过大、写操作不幂等、版本或 schema 悄悄变化、数据出域和审计缺失。需要来源审查、允许列表、最小权限、网络隔离、写操作审批与幂等、版本固定、输出投影和全链路 trace。
