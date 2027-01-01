---
title: "模型 profile：引用一个命名模型，而不是写死模型字符串"
description: "把写死的模型字符串换成可复用的模型 profile，spec 只引用 profile id。"
slug: mini2-01-model-profiles
date: 2026-12-31T10:00:00+08:00
draft: true
categories:
    - Programming
tags:
    - Agent
    - PydanticAI
    - AI 工程
    - AgenticOS
series:
    - 从零写一个简易版 AgenticOS
series_order: 10
---

## 这一篇做什么

现在 spec 里写死了 `"deepseek:deepseek-chat"`。这一篇把它改成"模型 profile"：模型是一张
表里的一行，spec 只引用它的 id。换模型、加模型都不用改 Agent 的 spec。

## 跟着做

新增迁移 `alembic/versions/0006_model_profiles.py`：

```python
from alembic import op

revision = "0006"
down_revision = "0005"
branch_labels = None
depends_on = None

def upgrade() -> None:
    op.execute("CREATE TABLE model_profiles (id INTEGER PRIMARY KEY AUTOINCREMENT, org_id INTEGER NOT NULL, name TEXT NOT NULL, model TEXT NOT NULL);")

def downgrade() -> None:
    op.execute("DROP TABLE model_profiles;")
```

`agents/spec.py`：`model` 字段换成 `model_profile_id`：

```python
class AgentSpec(BaseModel):
    name: str
    instructions: str
    model_profile_id: int
    capabilities: list[CapabilityBinding] = Field(default_factory=list)
```

`services/agents.py` 加两个函数：

```python
def create_model_profile(org_id: int, name: str, model: str) -> dict:
    with db.connect() as con:
        cur = con.execute("INSERT INTO model_profiles(org_id, name, model) VALUES(?, ?, ?)", (org_id, name, model))
        con.commit()
    return {"id": cur.lastrowid, "name": name, "model": model}

def resolve_model(profile_id: int) -> str:
    with db.connect() as con:
        row = con.execute("SELECT model FROM model_profiles WHERE id=?", (profile_id,)).fetchone()
    if row is None:
        raise DomainError("model_profile_not_found", "model profile not found")
    return row["model"]
```

`services/runs.py` 的 `build_agent` 用解析出来的模型字符串：

```python
from services.agents import resolve_model

def build_agent(spec: AgentSpec) -> Agent:
    model = resolve_model(spec.model_profile_id)
    tools = []
    for binding in spec.capabilities:
        tools.extend(REGISTRY[binding.id]["tools"](binding.config))
    return Agent(model, system_prompt=spec.instructions, tools=tools, deps_type=RunDeps)
```

`cli/bootstrap.py` 种子一个默认 profile，并把返回的 `profile_id` 记下来：

```python
profile = services.create_model_profile(org_id, "deepseek-chat", "deepseek:deepseek-chat")
```

`schemas/api.py` 加 `CreateModelProfile`，路由加 `POST /model-profiles`。创建 Agent 时
`CreateAgent` 的 `model` 换成 `model_profile_id`。

## 用 curl 验证

```bash
curl -X POST http://127.0.0.1:8000/model-profiles \
  -H "Content-Type: application/json" \
  -d '{"org_id":1,"name":"deepseek-chat","model":"deepseek:deepseek-chat"}'

curl -X POST http://127.0.0.1:8000/agents \
  -H "Content-Type: application/json" \
  -d '{"org_id":1,"user_id":1,"name":"helper","instructions":"你是一个助手。","model_profile_id":1,"capabilities":[]}'
```

## 发生了什么

spec 里现在只有 `model_profile_id` 这个引用，没有模型字符串。换模型是改 profile 一行，
不是改几十个 spec。这就是"引用，而不是值"在模型上的应用。

## 自己试试

- [ ] 创建两个 profile，分别建 Agent，确认它们跑不同的模型；
- [ ] 删掉一个被引用的 profile，运行应得到 `model_profile_not_found`；
- [ ] 说出 profile 和 spec 的关系。
