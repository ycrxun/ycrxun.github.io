---
title: "从零写一个简易版 AgenticOS"
description: "从零写出一个能跑的简易版 AgenticOS：spec 与版本、工具注册表、deps 边界、预算、多租户、密钥、真实审批、多入口和测试。"
slug: build-agenticos-course
date: 2026-12-31T09:30:00+08:00
draft: false
categories:
    - Programming
tags:
    - Agent
    - PydanticAI
    - AI 工程
    - AgenticOS
series:
    - 从零写一个简易版 AgenticOS
series_order: 99
---

这个系列带着你从零写出一个能跑的简易版 AgenticOS：用 PydanticAI 跑真模型，把 Agent 定义成可发布、可版本化的数据，用注册表收口工具，把模型参数和服务端依赖分开，先记账再花钱，加组织边界和加密密钥，把审批做成真的拦在工具调用上，最后多个入口共用一个运行逻辑。

最终结构是 `backend/` + `frontend/`。`app/` 和 `cli/` 都是薄入口，共享同级的 `agents / services / core / db / schemas`；建表用 Alembic 迁移，验证用 pytest。

## 十篇按顺序读

| 篇 | 这一篇做什么 |
| --- | --- |
| [00 搭好骨架，跑通第一个 Agent]({{< relref "/posts/build-agenticos-00-hello-pydantic-ai" >}}) | 建目录，跑通第一个真正的模型调用 |
| [01 把 Agent 放进 HTTP 服务]({{< relref "/posts/build-agenticos-01-http-service" >}}) | `app/` + `schemas/`，得到一个 /run 接口 |
| [02 Agent 是数据：spec 与版本]({{< relref "/posts/build-agenticos-02-agent-is-data" >}}) | `agents/` + `db/` + `services/` + Alembic |
| [03 工具只能走注册表]({{< relref "/posts/build-agenticos-03-tools-and-registry" >}}) | 能力注册表 + 发布时校验 |
| [04 模型参数不可信，服务端依赖才可信]({{< relref "/posts/build-agenticos-04-deps-boundary" >}}) | deps 安全边界 |
| [05 先记账，再花钱]({{< relref "/posts/build-agenticos-05-run-records-and-budget" >}}) | 两段提交 + 预算账本 |
| [06 多租户、权限和加密密钥]({{< relref "/posts/build-agenticos-06-tenancy-permissions-vault" >}}) | `core/` + `cli/`，组织隔离与密钥 |
| [07 审批真的拦在工具调用上]({{< relref "/posts/build-agenticos-07-approval-and-jobs" >}}) | deferral 审批 |
| [08 多个入口，一个运行逻辑]({{< relref "/posts/build-agenticos-08-one-runner-many-surfaces" >}}) | `frontend/` + surface |
| [09 测试与回顾]({{< relref "/posts/build-agenticos-09-wrap-up" >}}) | pytest + 全景回顾 |

## 配套代码

每篇的代码按篇演进，最终完整实现和端到端验证打包在 [参考实现](/downloads/build-agenticos-code.zip)。解压后：

```bash
unzip build-agenticos-code.zip -d mini-agenticos
cd mini-agenticos/backend
uv sync
uv run alembic upgrade head
uv run python -m cli.bootstrap
uv run pytest
```

`pytest` 的 6 项检查全过：运行与记账、未知能力拒绝、预算拒绝、租户隔离、密钥密文、真实审批的批准与拒绝。无密钥时用回放模型验证机制；接真实模型时把 `agents/spec.py` 里的模型字符串改成 `deepseek:deepseek-chat`，并设置 `DEEPSEEK_API_KEY`。
