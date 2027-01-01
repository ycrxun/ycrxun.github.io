---
title: "第 3 篇 · 工具只能走注册表"
description: "用能力注册表给 Agent 加工具，并在发布时校验。"
slug: build-agenticos-03-tools-and-registry
date: 2026-12-31T09:03:00+08:00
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
series_order: 3
---

## 这一篇做什么

给 Agent 加一个"计算器"工具，并且让工具只能通过一个能力注册表到达模型。spec 里配了
不存在的能力，发布时直接拒绝。

## 跟着做

`agents/tools.py`——安全计算器，不用 `eval`：

```python
import ast
import operator

_OPS = {
    ast.Add: operator.add,
    ast.Sub: operator.sub,
    ast.Mult: operator.mul,
    ast.Div: operator.truediv,
    ast.Pow: operator.pow,
    ast.USub: operator.neg,
    ast.UAdd: operator.pos,
}

def _eval(node):
    if isinstance(node, ast.Constant) and isinstance(node.value, (int, float)):
        return node.value
    if isinstance(node, ast.BinOp) and type(node.op) in _OPS:
        return _OPS[type(node.op)](_eval(node.left), _eval(node.right))
    if isinstance(node, ast.UnaryOp) and type(node.op) in _OPS:
        return _OPS[type(node.op)](_eval(node.operand))
    raise ValueError("unsupported expression")

def calculator_tool(expression: str) -> str:
    """计算一个数字表达式，只允许数字和 + - * / ** 以及括号。"""
    try:
        return str(_eval(ast.parse(expression, mode="eval").body))
    except Exception as exc:
        return f"error: {exc}"
```

`agents/capabilities.py`——注册表，代码定义能力，spec 只能引用：

```python
from pydantic import BaseModel, Field

from agents.tools import calculator_tool

class CalculatorConfig(BaseModel):
    max_digits: int = Field(default=8, title="最大位数")

def _calculator_tools(config: dict) -> list:
    CalculatorConfig.model_validate(config)
    return [calculator_tool]

REGISTRY = {
    "calculator": {"config_schema": CalculatorConfig, "tools": _calculator_tools},
}
```

`agents/spec.py` 加上能力绑定：

```python
from pydantic import BaseModel, Field

class CapabilityBinding(BaseModel):
    id: str
    config: dict = Field(default_factory=dict)

class AgentSpec(BaseModel):
    name: str
    instructions: str
    model: str = "deepseek:deepseek-chat"
    capabilities: list[CapabilityBinding] = Field(default_factory=list)
```

`services/agents.py` 的 `create_agent` 和 `publish_agent` 改成：

```python
def create_agent(name: str, instructions: str, capabilities: list[dict] | None = None) -> dict:
    spec = AgentSpec(name=name, instructions=instructions, capabilities=capabilities or [])
    with db.connect() as con:
        cur = con.execute("INSERT INTO agents(name, draft_json) VALUES(?, ?)", (spec.name, spec.model_dump_json()))
        con.commit()
    return {"id": cur.lastrowid, "name": spec.name, "draft": spec.model_dump()}

def publish_agent(agent_id: int) -> dict:
    with db.connect() as con:
        row = con.execute("SELECT * FROM agents WHERE id=?", (agent_id,)).fetchone()
        if row is None:
            raise DomainError("agent_not_found", "agent not found")
        spec = AgentSpec.model_validate_json(row["draft_json"])
        for binding in spec.capabilities:
            if binding.id not in REGISTRY:
                raise DomainError("unknown_capability", f"unknown capability: {binding.id}")
            REGISTRY[binding.id]["config_schema"].model_validate(binding.config)
        count = con.execute("SELECT COUNT(*) FROM versions WHERE agent_id=?", (agent_id,)).fetchone()[0]
        version = count + 1
        cur = con.execute("INSERT INTO versions(agent_id, version, spec_json) VALUES(?, ?, ?)", (agent_id, version, spec.model_dump_json()))
        con.commit()
    return {"id": cur.lastrowid, "agent_id": agent_id, "version": version}
```

`services/runs.py` 的 `build_agent` 从注册表收集工具：

```python
from agents.capabilities import REGISTRY

def build_agent(spec: AgentSpec) -> Agent:
    tools = []
    for binding in spec.capabilities:
        tools.extend(REGISTRY[binding.id]["tools"](binding.config))
    return Agent(spec.model, system_prompt=spec.instructions, tools=tools)
```

`schemas/api.py` 的 `CreateAgent` 加一个字段：

```python
class CreateAgent(BaseModel):
    name: str
    instructions: str
    capabilities: list[dict] = []
```

改 `app/api/routes/v1/routes.py` 里的 `create_agent` 路由，把 `capabilities` 传给服务：

```python
    @router.post("/agents")
    def create_agent(body: CreateAgent):
        try:
            return services.create_agent(body.name, body.instructions, body.capabilities)
        except DomainError as exc:
            raise HTTPException(400, exc.message) from exc
```

注意它还是嵌在 `create_router()` 函数里的，外面那层 `router = APIRouter()` 不变。

## 用 curl 验证

```bash
curl -X POST http://127.0.0.1:8000/agents \
  -H "Content-Type: application/json" \
  -d '{"name":"calc","instructions":"你会用计算器。","capabilities":[{"id":"calculator","config":{}}]}'

curl -X POST http://127.0.0.1:8000/agents \
  -H "Content-Type: application/json" \
  -d '{"name":"bad","instructions":"试试","capabilities":[{"id":"execute_anything","config":{}}]}'

curl -X POST http://127.0.0.1:8000/agents/publish \
  -H "Content-Type: application/json" \
  -d '{"agent_id":2}'
# 400 unknown capability: execute_anything
```

## 发生了什么

`REGISTRY` 是"代码里有什么能力"的唯一来源，spec 只能引用注册表里已有的 id，配置还要过
一遍 `config_schema`。校验发生在发布时，不是运行时。工具是普通 Python 函数，PydanticAI
从类型注解生成参数 schema；模型提出调用，PydanticAI 校验参数、执行函数、把返回值放回
消息历史，再请模型给最终回答。

## 没有 key 怎么办

用 `FunctionModel` 先发一次 `ToolCallPart("calculator_tool", {"expression": "2+3*4"})`，
再返回文本，确认工具循环和注册表校验都能走通。完整验证见配套代码 `tests/`。

## 自己试试

- [ ] 发布带 `calculator` 的 Agent，问"2+3*4 等于多少"，模型调用工具后答对；
- [ ] 发布带 `execute_anything` 的 Agent，得到 `unknown_capability`；
- [ ] 把 `calculator_tool` 换成 `eval`，再喂 `__import__('os').getcwd()`。

---

> 系列导航：[系列目录]({{< relref "/posts/build-agenticos-course" >}}) · [上一篇：Agent 是数据：spec 与版本]({{< relref "/posts/build-agenticos-02-agent-is-data" >}}) · [下一篇：模型参数不可信，服务端依赖才可信]({{< relref "/posts/build-agenticos-04-deps-boundary" >}})
