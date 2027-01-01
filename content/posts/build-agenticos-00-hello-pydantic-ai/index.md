---
title: "第 0 篇 · 搭好骨架，跑通第一个 Agent"
description: "用 PydanticAI 在终端里跑通第一个真正的模型调用，并搭好项目骨架。"
slug: build-agenticos-00-hello-pydantic-ai
date: 2026-12-31T09:00:00+08:00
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
series_order: 0
---

## 这一篇做什么

这一篇做两件事：建好项目目录，然后跑通第一个真正的 PydanticAI Agent。跑通之后，
你会看到整个系列最终要搭成的结构，心里有张地图。

## 最终结构长这样

```
mini-agenticos/
├── backend/
│   ├── pyproject.toml
│   ├── alembic.ini
│   ├── alembic/versions/
│   ├── app/                 # 组装：HTTP 入口
│   ├── cli/                 # 组装：命令行入口
│   ├── agents/              # 领域：spec / deps / tools / capabilities
│   ├── services/            # 业务：agents / runs / secrets
│   ├── core/                # 基础设施：config / exceptions / permissions / vault
│   ├── db/                  # 数据访问：session
│   ├── schemas/             # 请求响应模型
│   └── tests/
└── frontend/                # 前端：无构建步骤的静态页
```

`app/` 和 `cli/` 都是薄薄的入口，不写业务；它们共享同级的 `agents / services / core /
db / schemas`。后面每一篇都在往这个骨架里加东西。

## 跟着做

建项目并初始化后端：

```bash
mkdir mini-agenticos && cd mini-agenticos
mkdir backend frontend
cd backend
uv init
uv add "pydantic-ai-slim[openai]"
```

`uv init` 只生成 `pyproject.toml`。包目录（`app/`、`agents/` 等）我们自己在后面的篇幅里
手工创建，最终把 `pyproject.toml` 的构建配置补成多包结构。

在 `backend/` 下建一个临时脚本 `hello_agent.py`：

```python
from pydantic_ai import Agent

agent = Agent(
    "deepseek:deepseek-chat",
    system_prompt="你是一个友善的助手，用一句话回答。",
)

result = agent.run_sync("用一句话解释：什么是 Agent？")
print(result.output)
```

```bash
export DEEPSEEK_API_KEY=sk-你的密钥
uv run python hello_agent.py
```

你会看到一句模型生成的回答。注意：这个临时脚本不属于最终结构，跑通后就删掉，下一篇
开始把 Agent 放进 `app/` 的 HTTP 服务里。

## 发生了什么

`Agent` 是 PydanticAI 的核心对象。`"deepseek:deepseek-chat"` 是模型，`system_prompt`
是每次对话都放在最前面的系统指令，`run_sync` 把问题发出去、`result.output` 是最终
文字回答。

这里有两个类型参数值得现在记住：`Agent[Deps, Output]`。

- `Deps` 是服务端给工具的上下文，模型看不到、也改不了；
- `Output` 是这次运行能接受的答案，默认是 `str`。

第 4 篇会专门讲 `Deps`。

## 没有 key 怎么办

把模型换成假模型，就能在没有密钥时验证代码路径：

```python
from pydantic_ai import Agent
from pydantic_ai.messages import ModelResponse, TextPart
from pydantic_ai.models.function import AgentInfo, FunctionModel

def generate(messages: list, info: AgentInfo) -> ModelResponse:
    return ModelResponse(parts=[TextPart("Agent 是能调用工具、按指令完成任务的程序。")])

agent = Agent(FunctionModel(generate), system_prompt="你是一个友善的助手。")
print(agent.run_sync("什么是 Agent？").output)
```

它不调用任何模型，但走的是同一条 `run_sync` 代码路径。

## 自己试试

- [ ] `hello_agent.py` 打印出一句模型生成的回答；
- [ ] 你能说出 `system_prompt` 和 `result.output` 各是什么；
- [ ] 默写出上面那张最终结构图。

---

> 系列导航：[系列目录]({{< relref "/posts/build-agenticos-course" >}}) · [下一篇：把 Agent 放进 HTTP 服务]({{< relref "/posts/build-agenticos-01-http-service" >}})
