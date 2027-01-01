---
title: "第 4 篇 · 模型参数不可信，服务端依赖才可信"
description: "把模型参数和服务端依赖分开，守住安全边界。"
slug: build-agenticos-04-deps-boundary
date: 2026-12-31T09:04:00+08:00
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
series_order: 4
---

## 这一篇做什么

给工具加一个税率，并且让模型碰不到它。模型只能填 `amount_cents`，税率从服务端 `deps`
里来。这是 PydanticAI 给安全设计留的关键一条缝。

## 跟着做

`agents/deps.py`：

```python
from dataclasses import dataclass

@dataclass
class RunDeps:
    tax_rate: float
```

在 `agents/tools.py` 里加工具，注意 `ctx` 必须是第一个参数：

```python
from pydantic_ai import RunContext
from agents.deps import RunDeps

def taxed_total(ctx: RunContext[RunDeps], amount_cents: int) -> str:
    """返回加税后的金额。税率来自服务端，不是模型给的。"""
    total = amount_cents * (1 + ctx.deps.tax_rate)
    return f"{int(total)} cents"
```

`agents/capabilities.py` 注册 `pricing`：

```python
from agents.tools import calculator_tool, taxed_total

REGISTRY = {
    "calculator": {"config_schema": CalculatorConfig, "tools": _calculator_tools},
    "pricing": {"config_schema": CalculatorConfig, "tools": lambda config: [taxed_total]},
}
```

`services/runs.py` 构造 Agent 时声明 deps 类型，运行时注入 deps：

```python
from agents.deps import RunDeps

def build_agent(spec: AgentSpec) -> Agent:
    tools = []
    for binding in spec.capabilities:
        tools.extend(REGISTRY[binding.id]["tools"](binding.config))
    return Agent(spec.model, system_prompt=spec.instructions, tools=tools, deps_type=RunDeps)

# run_agent 里：
result = await pydantic_agent.run(prompt, deps=RunDeps(tax_rate=0.1))
```

## 用 curl 验证

```bash
curl -X POST http://127.0.0.1:8000/agents \
  -H "Content-Type: application/json" \
  -d '{"name":"price","instructions":"你会算税。","capabilities":[{"id":"pricing","config":{}}]}'

curl -X POST http://127.0.0.1:8000/agents/publish \
  -H "Content-Type: application/json" \
  -d '{"agent_id":1}'

curl -X POST http://127.0.0.1:8000/runs \
  -H "Content-Type: application/json" \
  -d '{"agent_id":1,"prompt":"1000 cents 加税后是多少？"}'
# 回答里应包含 1100 cents（1000 × 1.1）
```

## 发生了什么

`taxed_total` 的签名里根本没有 `tax_rate`，模型无论怎么填工具参数都改不了税率。这就是
"如果某个值不该由模型选择，就别放进函数签名"。模型能填的只有参数，服务端解析的都进
`deps`。

## 自己试试

- [ ] 带 `pricing` 的 Agent 算出 1100 cents；
- [ ] 把 `tax_rate` 改成 0.2，重跑得到 1200 cents；
- [ ] 试着给 `taxed_total` 加一个 `tax_rate` 参数，再问自己：现在谁说了算？

---

> 系列导航：[系列目录]({{< relref "/posts/build-agenticos-course" >}}) · [上一篇：给 Agent 加工具，但只能走注册表]({{< relref "/posts/build-agenticos-03-tools-and-registry" >}}) · [下一篇：先记账，再花钱]({{< relref "/posts/build-agenticos-05-run-records-and-budget" >}})
