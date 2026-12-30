---
title: "企业 Agent 工程实战：从执行循环到生产交付"
description: "围绕一个可运行的企业服务台项目，展开 Agent 运行时、工具协议、企业 RAG、知识治理、评测、成本、安全与多租户交付。"
slug: enterprise-agent-course
date: 2026-12-30T20:40:00+08:00
draft: false
categories:
    - Programming
tags:
    - Agent
    - AI 工程
    - 系统工程
series:
    - 企业 Agent 工程实战
series_order: 99
---

这套课程从一个可运行的企业服务台项目出发，讨论 Agent 如何调用工具、管理上下文、使用企业知识、控制权限和成本，并让这些能力在故障与变更中保持可解释、可恢复、可比较。

课程使用一个贯穿项目：**星桥科技内部服务台 Agent**。员工可以问差旅报销、VPN 故障、工单进度，也可以让 Agent 创建工单、执行计算和运行受限 Python。项目保留了企业场景里最容易出错的几件事：两个租户、保密文档、同一主题的新旧政策、过期指南、外部同步的可疑内容和有副作用的写操作。

## 先跑起来

实验只依赖 Python 3.11+ 标准库，不需要 API Key，也不需要安装第三方包。先下载 [配套实验包](/downloads/enterprise-agent-labs.zip)，解压后运行：

```bash
unzip enterprise-agent-labs.zip -d enterprise-agent-labs
cd enterprise-agent-labs
python3 labs/run_lab.py lab01
python3 labs/run_lab.py all
PYTHONPATH=labs python3 -m unittest discover -s labs/tests -v
```

`labs/run_lab.py all` 会依次运行 14 个实验。当前参考环境的结果是：14 个实验全部完成，25 个单元测试通过。实验里的模型是 `ScriptedModel`，它按预先写好的决策回放，用来稳定验证运行时、工具、治理、评测器和门禁。它不代表真实模型能力，项目说明、技术分享和文档里都应保留这条边界。

如果要接真实模型，`labs/agentlab/models.py` 提供了 OpenAI-compatible Chat Completions 适配器：

```bash
export LLM_BASE_URL="https://your-endpoint/v1"
export LLM_API_KEY="..."
export LLM_MODEL="your-model-name"
```

真实模型实验应作为下一层验证：保持同一套任务集和门禁，多次运行，记录方差，再评估提示词、流程或模型选型是否真的更好。

## 系列目录

| 篇目 | 主题 | 对应实验 | 实践产出 |
| --- | --- | --- | --- |
| [00]({{< relref "/posts/enterprise-agent-00-map" >}}) | 画出 Agent 工程的能力地图 | 跑通全量实验 | 六周学习计划和能力映射 |
| [01A]({{< relref "/posts/enterprise-agent-01a-agent-foundations" >}}) | Agent 基础、ReAct、Plan-and-Execute 与状态机 | 对照案例分类 | 能判断何时不用自由规划 |
| [01]({{< relref "/posts/enterprise-agent-01-agent-loop" >}}) | Agent 执行循环与运行时 | `lab01` | 一条可追踪的工具调用链 |
| [02]({{< relref "/posts/enterprise-agent-02-tools-protocol" >}}) | 工具协议、重试与幂等 | `lab02` | 确认丢失时不重复建单的写工具 |
| [02A]({{< relref "/posts/enterprise-agent-02a-tooling-schema-mcp" >}}) | Pydantic、JSON Schema、按需工具与 MCP | `lab02` | 设计工具目录、校验链和 MCP 边界 |
| [03]({{< relref "/posts/enterprise-agent-03-planning-recovery" >}}) | 规划、重规划和断点恢复 | `lab03` | 可恢复的任务状态机 |
| [04]({{< relref "/posts/enterprise-agent-04-context-memory" >}}) | 上下文预算与记忆 | `lab04` | 固定 token 预算的上下文包 |
| [05]({{< relref "/posts/enterprise-agent-05-rag" >}}) | 解析、切分、混合检索与重排 | `lab05` | 可解释的企业检索链路 |
| [06]({{< relref "/posts/enterprise-agent-06-governance" >}}) | 权限、时效、版本、冲突与注入 | `lab06` | 一套可审计的知识治理规则 |
| [07]({{< relref "/posts/enterprise-agent-07-evaluation" >}}) | 任务级评测与回归门禁 | `lab07` | 能拒绝坏改动的发布门禁 |
| [08]({{< relref "/posts/enterprise-agent-08-operability" >}}) | 可观测性、成本与稳定性 | `lab08` | 基于 trace 的排障和预算护栏 |
| [09]({{< relref "/posts/enterprise-agent-09-sandbox-security" >}}) | 代码执行与安全边界 | `lab09` | 分层沙箱与威胁模型 |
| [10]({{< relref "/posts/enterprise-agent-10-enterprise-delivery" >}}) | 多租户、私有化与发布 | `lab10` | ToB 部署、隔离与灰度方案 |
| [11]({{< relref "/posts/enterprise-agent-11-capstone" >}}) | 综合项目：从代码到可复盘系统 | `lab11` | 架构图、项目说明和扩展计划 |
| [12]({{< relref "/posts/enterprise-agent-12-new-paradigms" >}}) | 上下文工程、多 Agent、长任务 | `lab12` | 用数据判断是否增加编排复杂度 |
| [12A]({{< relref "/posts/enterprise-agent-12a-async-concurrency" >}}) | asyncio 并发、限流、取消与 Go/Java 对照 | `lab14` | 画出有界、可取消的工具编排 |
| [13]({{< relref "/posts/enterprise-agent-13-foundations" >}}) | 计算机基础与 Agent 场景 | `lab13` | 15 道基础问题的回答骨架 |
| [14]({{< relref "/posts/enterprise-agent-14-review-handbook" >}}) | 项目复盘与技术评审的七个练习 | 全量复跑 | 项目稿、系统设计题和评审追问清单 |

## 六周学习节奏

按每周 8 到 10 小时安排。时间紧，可以先走「最短实践路径」：00 → 01A → 01 → 02 → 02A → 03 → 05 → 06 → 07 → 08 → 11 → 12A → 14，共约 14 到 16 小时。

| 周次 | 学习内容 | 必须留下的东西 |
| --- | --- | --- |
| 第 1 周 | 00、01A、01、02、02A | 画出一张运行时状态图；跑通前两个实验并改一次参数 |
| 第 2 周 | 03–04 | 手写崩溃窗口分析；做一份 4k token 的上下文预算表 |
| 第 3 周 | 05–06 | 带标注的 20 条检索问题；一页知识治理规则 |
| 第 4 周 | 07–08 | 一份按类别拆分的评测报告；一页 trace 排障记录 |
| 第 5 周 | 09–12 | 沙箱威胁模型；多租户架构图；多 Agent 可行性结论 |
| 第 6 周 | 13–14 | 15 道基础题口述；两次限时技术评审演练 |

## 每篇怎么学

读完一节，合上文档，用自己的话回答三个问题：它解决什么故障，关键状态或约束是什么，怎么用实验证明。每个实验至少做一次「改坏再修」：把 `max_attempts` 调小、把预算调紧、删掉一条权限过滤，观察指标或测试怎么变。真正有说服力的细节，通常来自你亲手制造的失败。

每篇末尾都有「设计评审会追问」。先口述，再对照参考答案。答案里要出现具体机制、边界和代价，例如“幂等键由业务动作生成，服务端用唯一约束兜底”，而不是只说“加了重试和幂等”。

## 实验目录说明

| 路径 | 内容 |
| --- | --- |
| `labs/agentlab/runtime.py` | 执行循环、预算、checkpoint 和恢复 |
| `labs/agentlab/tools.py` | JSON Schema、权限、重试、幂等缓存 |
| `labs/agentlab/retrieval.py` | BM25、哈希向量、RRF、ACL 与冲突治理 |
| `labs/agentlab/ingest.py` | Markdown/HTML/TXT 解析与结构切分 |
| `labs/agentlab/evaluate.py` | 任务断言、指标、失败分类、门禁 |
| `labs/agentlab/sandbox.py` | 受限 Python 子进程与静态检查 |
| `labs/agentlab/concurrency.py` | Semaphore、TaskGroup、超时取消与异常传播 |
| `labs/fixtures/` | 多租户语料、工单和 14 条评测任务 |
| `labs/tests/` | 运行时、知识治理、安全、评测和基础实验测试 |

这套材料提供一份能运行、能验证、能复盘的项目基础，以及一套可以继续扩展的工程代码。把脚本模型换成真实模型后，评测结果如何变化，取决于你的实验，而不是文档里的预设答案。
