---
title: "模型回退：主模型失败，自动切下一个"
description: "给模型 profile 加回退链，主模型调用失败时自动切下一个。"
slug: mini2-02-model-fallback
date: 2026-12-31T10:10:00+08:00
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
series_order: 11
---

## 这一篇做什么

给模型 profile 加回退链：主模型调用失败（比如超时、限流）时，自动用下一个 profile
再试，而不是直接让运行失败。

## 跟着做

新增迁移 `alembic/versions/0007_fallback.py`：

```python
from alembic import op

revision = "0007"
down_revision = "0006"
branch_labels = None
depends_on = None

def upgrade() -> None:
    op.execute("ALTER TABLE model_profiles ADD COLUMN fallback_profile_id INTEGER;")

def downgrade() -> None:
    op.execute("ALTER TABLE model_profiles DROP COLUMN fallback_profile_id;")
```

`services/agents.py` 的 `create_model_profile` 加 `fallback_profile_id`，并新增
`resolve_chain`：

```python
def resolve_chain(profile_id: int) -> list[str]:
    models = []
    seen = set()
    current = profile_id
    while current is not None and current not in seen:
        seen.add(current)
        with db.connect() as con:
            row = con.execute("SELECT model, fallback_profile_id FROM model_profiles WHERE id=?", (current,)).fetchone()
        if row is None:
            raise DomainError("model_profile_not_found", "model profile not found")
        models.append(row["model"])
        current = row["fallback_profile_id"]
    return models
```

`services/runs.py` 的 `build_agent` 接受显式模型，`run_agent` 沿链重试：

```python
from pydantic_ai.exceptions import ModelAPIError

def build_agent(spec: AgentSpec, model: str | None = None) -> Agent:
    if model is None:
        model = resolve_chain(spec.model_profile_id)[0]
    # ... 其余不变

async def run_agent(agent_id: int, prompt: str, surface: str = "api") -> dict:
    # ... 预留预算、写 running 行不变
    models = resolve_chain(spec.model_profile_id)
    for model in models:
        try:
            pydantic_agent = build_agent(spec, model)
            result = await pydantic_agent.run(prompt, deps=RunDeps(org_id=org_id, user_id=1, tax_rate=0.1))
            break
        except ModelAPIError:
            continue
    else:
        raise RuntimeError("no model available")
    # ... 提交入账不变
```

## 用 curl 验证

建一个主 profile 和一个回退 profile：

```bash
curl -X POST http://127.0.0.1:8000/model-profiles \
  -H "Content-Type: application/json" \
  -d '{"org_id":1,"name":"primary","model":"primary-model"}'

curl -X POST http://127.0.0.1:8000/model-profiles \
  -H "Content-Type: application/json" \
  -d '{"org_id":1,"name":"fallback","model":"deepseek:deepseek-chat","fallback_profile_id":1}'
```

把 Agent 绑到主 profile；主模型故障时运行会自动落到回退模型。

## 发生了什么

`resolve_chain` 顺着 `fallback_profile_id` 走出一条模型链，用 `seen` 防止环。`run_agent`
只在 `ModelAPIError`（模型调用层故障）时切下一个，其他异常照旧让运行失败。预算只预留
一次，整条链共享同一次运行的账。

## 自己试试

- [ ] 给 profile 配一条两级的回退链，确认 `resolve_chain` 返回两个模型；
- [ ] 让主模型抛 `ModelAPIError`，确认运行落到回退模型并 `completed`；
- [ ] 让两个都抛错，确认运行 `failed` 且预留释放。
