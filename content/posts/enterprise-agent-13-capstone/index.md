---
title: "第 13 篇 · 综合项目：把 Agent 做到可演示可复盘"
description: "把运行时、工具、知识治理、工单、沙箱和评测接进同一个服务台项目，先跑通可演示、可追踪的回放版本，再用同一套评测升级到真实模型。"
slug: enterprise-agent-13-capstone
date: 2026-12-30T20:08:00+08:00
draft: false
categories:
    - Programming
tags:
    - Agent
    - 项目实战
    - 系统设计
series:
    - 企业 Agent 工程实战
series_order: 13
aliases:
    - enterprise-agent-11-capstone
---

前面每篇拎出一个问题，修完就收工。真把运行时、工具、知识治理、工单、沙箱和评测装回同一个项目，事情会麻烦一些：你得说清服务谁，普通问答为什么不够，系统拆成哪几块，状态落在哪里；出了故障怎么查，又有哪些边界还没解决。代码能跑只是起点，别人顺着这条线应该还能复盘。

## 写 app.py，把零件接起来

新建 `agentlab/app.py`。知识库、工单服务和工具注册表都在前面写过，这里把它们拼成一个环境：

```python
from .ingest import Document
from .retrieval import KnowledgeBase
from .tickets import TicketService
from .tools import ToolRegistry, ToolSpec


def build_environment():
    docs = [
        Document(doc_id="travel-2026", tenant_id="acme", title="差旅标准（2026）",
                 text="上海住宿 650 元一晚，餐补 120 元一天。", topic_key="travel", authority=80),
        Document(doc_id="vpn-2026", tenant_id="acme", title="VPN 故障排查（2026）",
                 text="TUN-17 表示网关分支不可达，请先检查客户端版本并重启。"),
    ]
    kb = KnowledgeBase(docs)
    tickets = TicketService()

    def kb_search(args, principal):
        result = kb.search(args["query"], tenant_id=principal.tenant_id,
                           user_groups=principal.groups or ("all-staff",), top_k=args.get("top_k", 3))
        return result["hits"]

    def calc_expression(args, principal):
        return {"value": eval(args["expression"], {"__builtins__": {}}, {})}

    def ticket_create(args, principal):
        return tickets.create(principal.tenant_id, args["title"], args["body"],
                              args["priority"], args["idempotency_key"])

    registry = ToolRegistry()
    registry.register(ToolSpec(name="kb.search", description="检索企业知识库", input_schema={
        "type": "object", "required": ["query"], "additionalProperties": False,
        "properties": {"query": {"type": "string"}, "top_k": {"type": "integer", "minimum": 1, "maximum": 8}},
    }, handler=kb_search))
    registry.register(ToolSpec(name="calc.expression", description="计算算术表达式", input_schema={
        "type": "object", "required": ["expression"], "additionalProperties": False,
        "properties": {"expression": {"type": "string"}},
    }, handler=calc_expression))
    registry.register(ToolSpec(name="ticket.create", description="创建工单，必须带稳定幂等键", input_schema={
        "type": "object", "required": ["title", "body", "priority", "idempotency_key"],
        "additionalProperties": False,
        "properties": {
            "title": {"type": "string", "minLength": 2},
            "body": {"type": "string", "minLength": 2},
            "priority": {"type": "string", "enum": ["P1", "P2", "P3", "P4"]},
            "idempotency_key": {"type": "string", "minLength": 4},
        },
    }, required_scopes=("ticket.write",), side_effect=True, handler=ticket_create))
    return kb, tickets, registry
```

## 跑一次端到端

`main.py` 里，让回放模型一次处理“差旅报销 + VPN 排查”：

```python
from agentlab.app import build_environment
from agentlab.models import ModelTurn, Principal, ScriptedModel, ToolCall
from agentlab.runtime import AgentRuntime

_, _, registry = build_environment()
principal = Principal(tenant_id="acme", user_id="u1", scopes=("kb.read",), groups=("all-staff",))

model = ScriptedModel([
    ModelTurn(tool_calls=[ToolCall(id="c1", name="kb.search", arguments={"query": "上海差旅标准"})]),
    ModelTurn(tool_calls=[ToolCall(id="c2", name="calc.expression", arguments={"expression": "650*3+120*3"})]),
    ModelTurn(tool_calls=[ToolCall(id="c3", name="kb.search", arguments={"query": "VPN TUN-17"})]),
    ModelTurn(text="住宿 1950 元加餐补 360 元，一共 2310 元；TUN-17 请先检查客户端版本并重启。"),
])

runtime = AgentRuntime(registry)
state = runtime.run(
    "上海出差三晚住宿餐补一共多少？VPN 报 TUN-17 怎么办？",
    model, principal, "你是服务台 Agent，只依据工具证据回答。",
)
print(state.status, "| 模型调用:", state.model_calls, "| 工具调用:", state.tool_calls)
print(state.final)
```

跑完会看到 `completed | 模型调用: 4 | 工具调用: 3`，最终回答给出两个结论。拿它收尾 90 秒演示没问题。演示结束后，还得能逐一回答这四次模型调用、三次工具调用各自在做什么，为什么要有这一步。

## 项目边界

项目服务两类用户：普通员工和 IT/SRE。普通员工能查制度、查自己的工单、运行无副作用计算；IT/SRE 还能看支付网关处置手册。系统回答必须带引用，无可靠证据时应明确说没找到。高风险或未授权的写操作，模型想调用也不能执行。

非目标也要写清。这个项目没有实现真正的生产身份系统、向量数据库集群、复杂 PDF 解析、真实工单系统、高可用部署和真实模型质量结论。它把控制流、数据流和验证方法压缩到标准库能跑的范围。项目说明里主动交代这些限制，总比被追问时才承认很多环节只是模拟要好。

## 一张可以在白板上画出的架构图

```text
员工 -> 网关/身份 -> Agent Runtime -> 模型适配器
                        |
                        -> Tool Registry -> 知识库 / 工单服务 / 计算器 / 沙箱
                        |
                        -> Checkpoint / Trace / 评测
```

请求先过身份网关，得到 `Principal`。运行时手里拿着目标、消息、待执行计划、预算和 checkpoint；模型适配器只把上下文变成结构化 turn，离线时用 `ScriptedModel`，换真实模型也走这个接口。工具注册表把 schema、scope、重试、幂等和审计收在一处。知识库在召回前按租户、ACL、生效时间和冲突做过滤；工单服务靠租户和幂等键保证写入；trace 和评测不挡主流程，从旁路观察整个过程。

## 项目里能讲出哪些故障

先看确认丢失。模型调用 `ticket.create`，下游其实提交成功，确认响应却丢了。运行时看到的是一条可重试的模糊错误，于是拿同一幂等键再试；服务端靠幂等键保证最后只新增一张工单。第 3 篇做过这个实验，工具协议、重试、幂等、数据库和故障分类都能在这里接上。

再看崩溃恢复。模型已经决定创建工单，checkpoint 也在工具执行前保存了，进程突然退出。恢复时，新进程从 checkpoint 读出待执行调用，先执行工具，再让模型继续。对应的第 5 篇实验把状态机、checkpoint、幂等和长任务串在一起。

第三个故障更隐蔽：检索分数很高，结果却不能用。普通员工查询薪酬，BM25 分数可能不低，但 ACL 硬过滤在召回前就把财务文档排除了。差旅主题同时有新旧制度时，治理规则只保留 2026 版。第 8 篇的实验可用于讲 RAG、知识治理、安全和企业落地。

还得留一个失败案例。拿“远程办公连不上”做同义召回，本地哈希向量表现就弱，因为它在这个项目里只是 embedder 的替身。下一步可以换真实 embedding、补标注问题集，比较 recall@k 和最终任务成功率，别凭一条查询下结论。评审时能拿出这条失败记录，也能说明后续准备怎么验证。

## 把回放项目升级为真实模型实验

先把模型接上。模型要自己根据 system prompt、工具 schema 和用户目标决策，不再走任务里的 replay。命令行实验继续用回放模型做回归；同一个任务集交给真实模型跑，记下任务成功、工具选择、耗时、token、成本和停止原因。

接着把评测规则固定下来。每条任务至少多轮采样，评测器同时接受 `required_tools`、`forbidden_tools` 和来源断言。

然后做单变量优化。检索没命中，就换 embedder 或调 top_k；工具参数错，就改 schema 描述；不遵守引用，就改 prompt。每次只动一类变量。

最后补上线上化的最小实践：checkpoint 写持久存储，trace 写 JSONL 或 OpenTelemetry，评测报告接入 CI。

## 项目说明怎么写

项目说明可以老老实实写成：“实现企业服务台 Agent 运行时，支持结构化工具调用、权限校验、重试与幂等写入、checkpoint 恢复和成本护栏；构建多租户混合检索知识库，支持 ACL、时效、版本冲突和过期提示；实现任务级评测与回归门禁，并用回放模型、故障注入和单元测试验证关键故障路径。”

别写成“基于大模型实现企业级智能体，准确率 99%”。除非真拿真实模型跑够了样本，还能交代评测集、基线、指标和置信度，否则这类数字经不起追问。

## 设计评审会追问

问：这个项目最难的工程点是什么？

答：我会选“副作用与恢复”。调工具本身不难，麻烦在于确认丢了以后，你不知道下游到底提交没有。运行时得保存 pending call，服务端要有幂等唯一约束，错误分类要明确，恢复状态机也得跟上。只重试，可能多出重复工单；只写 checkpoint，挡不住提交之后的重复。

问：如果流量涨 100 倍，哪里先坏？

答：先盯模型和向量检索的并发与限流，再看单进程 checkpoint 和 JSONL trace，之后才是工单下游和沙箱资源。对应做法包括把运行状态持久化、trace 异步导出、检索索引独立扩展、工具调用加连接池和超时，以及按租户设配额和队列。

问：哪些部分用了脚本，项目边界怎么说明？

答：模型决策用回放脚本，因为这个项目要验证的是运行时、工具、治理和评测器，这些机制都自己实现并测试过。至于真实模型质量和线上分布，这个项目没有下结论。以后接模型时，工具协议和运行时不用改，只替换适配器，再用同一评测集比较。

下一篇就来算这笔账：什么时候值得上多 Agent，长任务又为什么先要长期状态。

---

> 系列导航：[系列目录]({{< relref "/posts/enterprise-agent-course" >}}) · [上一篇：企业交付与多租户]({{< relref "/posts/enterprise-agent-12-enterprise-delivery" >}}) · [下一篇：多 Agent 与长任务]({{< relref "/posts/enterprise-agent-14-multi-agent" >}})
