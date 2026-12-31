---
title: "综合项目：把服务台 Agent 做到可演示、可复盘"
description: "把运行时、工具、知识治理、工单、沙箱和评测装成一个可演示、可追踪、可升级的真实模型项目。"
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

前面每一篇都只解决一个问题，这一篇把它们装回同一个系统里。单个知识点会做，离一套可复盘的系统还有距离。项目讲述需要一条完整主线：什么业务问题，为什么普通问答不够，系统怎么拆，关键状态在哪里，遇到什么故障，最后哪些边界还没解决。

## 写 app.py，把零件接起来

新建 `agentlab/app.py`，用前面写好的知识库、工单服务和工具注册表拼出环境：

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

`main.py` 里用一个回放模型完成“差旅报销 + VPN 排查”：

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

输出是 `completed | 模型调用: 4 | 工具调用: 3`，最终回答带两个结论。这个输出适合作为 90 秒演示的结尾，但技术分享里更重要的是能解释每一步为什么存在。

## 项目边界

项目服务两类用户：普通员工和 IT/SRE。普通员工能查制度、查自己的工单、运行无副作用计算；IT/SRE 还能看支付网关处置手册。系统回答必须带引用，无可靠证据时应明确说没找到。高风险或未授权的写操作不能因为模型“想调用”就执行。

非目标也要写清。这个项目没有实现真正的生产身份系统、向量数据库集群、复杂 PDF 解析、真实工单系统、高可用部署和真实模型质量结论。它把控制流、数据流和验证方法压缩到标准库能跑的范围。在项目说明里主动写清边界，比被追问时才发现“原来都是模拟”好。

## 一张可以在白板上画出的架构图

```text
员工 -> 网关/身份 -> Agent Runtime -> 模型适配器
                        |
                        -> Tool Registry -> 知识库 / 工单服务 / 计算器 / 沙箱
                        |
                        -> Checkpoint / Trace / 评测
```

请求经过身份网关得到 `Principal`，运行时持有目标、消息、待执行计划、预算和 checkpoint。模型适配器只负责把上下文变成结构化 turn，可以是离线 `ScriptedModel`，也可以换成真实模型。工具注册表统一做 schema、scope、重试、幂等和审计。知识库在召回前做租户、ACL、生效时间和冲突过滤，工单服务用租户和幂等键保证写入，trace 和评测从旁路观察整个过程。

## 三个值得展开的项目故事

第一个讲“确认丢失”：模型调用 `ticket.create`，下游提交成功但确认响应丢失，运行时看到可重试的模糊错误，用同一幂等键重试，服务端幂等键保证只新增一张工单。这是第 3 篇的实验，能连接工具协议、重试、幂等、数据库和故障分类。

第二个讲“崩溃恢复”：模型已经决定创建工单，checkpoint 在工具执行前保存，进程突然退出；恢复时新进程直接从 checkpoint 读待执行调用，先执行工具再让模型继续。这是第 5 篇的实验，能连接状态机、checkpoint、幂等和长任务。

第三个讲“检索分数很高但不能用”：普通员工查询薪酬，BM25 分数可能不低，但 ACL 硬过滤在召回前就把财务文档排除；差旅主题同时存在新旧制度，治理规则只保留 2026 版。这是第 8 篇的实验，能连接 RAG、知识治理、安全和企业落地。

最好再准备一个失败故事。本地哈希向量对“远程办公连不上”的同义召回弱，说明本地 embedder 只是替身；解决方向是换真实 embedding、加入标注问题集、比较 recall@k 和最终任务成功率，而不是凭一个查询拍脑袋。真实、有边界的失败比“系统零缺陷”更可信。

## 把回放项目升级为真实模型实验

第一步接模型：让模型自己根据 system prompt、工具 schema 和用户目标决策，不再用任务里的 replay。命令行实验仍用回放模型做回归，真实模型在相同任务集上跑，记录任务成功、工具选择、耗时、token、成本和停止原因。第二步固定评测规则，每条任务至少多轮采样，评测器同时接受 `required_tools`、`forbidden_tools` 和来源断言。第三步做单变量优化：检索未命中就换 embedder 或调 top_k，工具参数错就改 schema 描述，不遵守引用就改 prompt，每次只改一类变量。第四步补线上化最小实践：checkpoint 写持久存储，trace 写 JSONL 或 OpenTelemetry，评测报告接入 CI。

## 项目说明怎么写

可以写：“实现企业服务台 Agent 运行时，支持结构化工具调用、权限校验、重试与幂等写入、checkpoint 恢复和成本护栏；构建多租户混合检索知识库，支持 ACL、时效、版本冲突和过期提示；实现任务级评测与回归门禁，并用回放模型、故障注入和单元测试验证关键故障路径。”不要写成“基于大模型实现企业级智能体，准确率 99%”。除非你真的用真实模型跑了足够样本，并能说明评测集、基线、指标和置信度，否则这些数字经不起追问。

## 设计评审会追问

**问：这个项目最难的工程点是什么？**

答：可以选“副作用与恢复”。调用工具本身不难，难点在确认丢失时不知道是否已提交；解决要同时有运行时保存 pending call、服务端幂等唯一约束、明确错误分类和恢复状态机。只做重试会产生重复工单，只做 checkpoint 也挡不住提交后的重复。

**问：如果流量涨 100 倍，哪里先坏？**

答：先看模型和向量检索的并发与限流，再看单进程 checkpoint 和 JSONL trace，随后是工单下游和沙箱资源。需要把运行状态持久化、trace 异步导出、检索索引独立扩展、工具调用加连接池和超时、按租户配额与队列。

**问：哪些部分用了脚本，项目边界怎么说明？**

答：模型决策用回放脚本，因为目标是验证运行时、工具、治理和评测器；这些机制都是自己实现并测试的。真实模型质量和线上分布没有声称。接模型时工具协议和运行时不用改，只替换适配器并用同一评测集比较。

下一篇想清楚什么时候才值得上多 Agent，以及长任务先要什么。

---

> 系列导航：[系列目录]({{< relref "/posts/enterprise-agent-course" >}}) · [上一篇：企业交付与多租户]({{< relref "/posts/enterprise-agent-12-enterprise-delivery" >}}) · [下一篇：多 Agent 与长任务]({{< relref "/posts/enterprise-agent-14-multi-agent" >}})
