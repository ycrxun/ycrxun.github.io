---
title: "第 2 篇 · Agent 是数据：spec 与版本"
description: "把 Agent 变成可发布、可版本化的数据，并引入 Alembic 迁移。"
slug: build-agenticos-02-agent-is-data
date: 2026-12-31T09:02:00+08:00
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
series_order: 2
---

## 这一篇做什么

把 Agent 从"写死的代码"变成"可编辑、可发布、可版本化的数据"。这一篇引入三个新包：
`agents/`（spec）、`db/`（连接）、`services/`（业务），以及第一张表结构，用 Alembic
迁移管理。

## 跟着做

先建目录和 `__init__.py`：

```bash
mkdir -p agents core db services alembic/versions
touch agents/__init__.py core/__init__.py db/__init__.py services/__init__.py
```

加依赖：

```bash
uv add "alembic" "sqlalchemy"
```

`agents/spec.py`——Agent 的数据定义：

```python
from pydantic import BaseModel

class AgentSpec(BaseModel):
    name: str
    instructions: str
    model: str = "deepseek:deepseek-chat"
```

`core/exceptions.py`——域错误，不直接依赖 FastAPI：

```python
class DomainError(Exception):
    def __init__(self, code: str, message: str):
        self.code = code
        self.message = message
        super().__init__(message)
```

`db/session.py`——连接，返回 `sqlite3.Row`：

```python
import sqlite3

def connect() -> sqlite3.Connection:
    con = sqlite3.connect("mini_agenticos.db")
    con.row_factory = sqlite3.Row
    return con
```

`db/__init__.py`：

```python
from db.session import connect
```

`alembic.ini`：

```ini
[alembic]
script_location = alembic
sqlalchemy.url = sqlite:///mini_agenticos.db
```

`alembic/env.py`：

```python
from alembic import context
from sqlalchemy import create_engine, pool

config = context.config

def run_migrations_online() -> None:
    engine = create_engine(config.get_main_option("sqlalchemy.url"), poolclass=pool.NullPool)
    with engine.connect() as connection:
        context.configure(connection=connection)
        with context.begin_transaction():
            context.run_migrations()

run_migrations_online()
```

`alembic/versions/0001_initial.py`：

```python
from alembic import op

revision = "0001"
down_revision = None
branch_labels = None
depends_on = None

def upgrade() -> None:
    op.execute("CREATE TABLE agents (id INTEGER PRIMARY KEY AUTOINCREMENT, name TEXT NOT NULL, draft_json TEXT NOT NULL);")
    op.execute("CREATE TABLE versions (id INTEGER PRIMARY KEY AUTOINCREMENT, agent_id INTEGER NOT NULL, version INTEGER NOT NULL, spec_json TEXT NOT NULL);")
    op.execute("CREATE TABLE runs (id INTEGER PRIMARY KEY AUTOINCREMENT, agent_id INTEGER NOT NULL, version_id INTEGER NOT NULL, prompt TEXT NOT NULL, output TEXT, status TEXT NOT NULL);")

def downgrade() -> None:
    op.execute("DROP TABLE runs;")
    op.execute("DROP TABLE versions;")
    op.execute("DROP TABLE agents;")
```

`services/agents.py`：

```python
import db
from agents.spec import AgentSpec
from core.exceptions import DomainError

def create_agent(name: str, instructions: str) -> dict:
    spec = AgentSpec(name=name, instructions=instructions)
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
        count = con.execute("SELECT COUNT(*) FROM versions WHERE agent_id=?", (agent_id,)).fetchone()[0]
        version = count + 1
        cur = con.execute("INSERT INTO versions(agent_id, version, spec_json) VALUES(?, ?, ?)", (agent_id, version, spec.model_dump_json()))
        con.commit()
    return {"id": cur.lastrowid, "agent_id": agent_id, "version": version}
```

`services/runs.py`：

```python
import db
from agents.spec import AgentSpec
from core.exceptions import DomainError
from pydantic_ai import Agent

def build_agent(spec: AgentSpec) -> Agent:
    return Agent(spec.model, system_prompt=spec.instructions)

async def run_agent(agent_id: int, prompt: str) -> dict:
    with db.connect() as con:
        agent = con.execute("SELECT * FROM agents WHERE id=?", (agent_id,)).fetchone()
        if agent is None:
            raise DomainError("agent_not_found", "agent not found")
        version = con.execute("SELECT * FROM versions WHERE agent_id=? ORDER BY version DESC LIMIT 1", (agent_id,)).fetchone()
        if version is None:
            raise DomainError("agent_not_published", "agent not published")
        spec = AgentSpec.model_validate_json(version["spec_json"])
        cur = con.execute("INSERT INTO runs(agent_id, version_id, prompt, status) VALUES(?, ?, ?, ?)", (agent_id, version["id"], prompt, "running"))
        con.commit()
        run_id = cur.lastrowid

    pydantic_agent = build_agent(spec)
    result = await pydantic_agent.run(prompt)

    with db.connect() as con:
        con.execute("UPDATE runs SET output=?, status=? WHERE id=?", (result.output, "completed", run_id))
        con.commit()
    return {"run_id": run_id, "output": result.output, "status": "completed"}
```

`services/__init__.py`：

```python
from services.agents import create_agent, publish_agent
from services.runs import build_agent, run_agent
```

更新 `schemas/api.py` 和 `app/api/routes/v1/routes.py`，把三个接口接上：

```python
# schemas/api.py
class CreateAgent(BaseModel):
    name: str
    instructions: str

class PublishAgent(BaseModel):
    agent_id: int

class RunRequest(BaseModel):
    agent_id: int
    prompt: str
```

```python
# app/api/routes/v1/routes.py
from fastapi import APIRouter, HTTPException

import services
from core.exceptions import DomainError
from schemas.api import CreateAgent, PublishAgent, RunRequest


def create_router() -> APIRouter:
    router = APIRouter()

    @router.post("/agents")
    def create_agent(body: CreateAgent):
        try:
            return services.create_agent(body.name, body.instructions)
        except DomainError as exc:
            raise HTTPException(400, exc.message) from exc

    @router.post("/agents/publish")
    def publish_agent(body: PublishAgent):
        try:
            return services.publish_agent(body.agent_id)
        except DomainError as exc:
            raise HTTPException(400, exc.message) from exc

    @router.post("/runs")
    async def run_agent(body: RunRequest):
        try:
            return await services.run_agent(body.agent_id, body.prompt)
        except DomainError as exc:
            raise HTTPException(400, exc.message) from exc

    return router
```

把 `agents`、`services`、`core`、`db` 加进 `pyproject.toml` 的 `packages` 列表。

迁移建库，启动，验证：

```bash
uv run alembic upgrade head
uv run uvicorn app.main:app --reload
```

```bash
curl -X POST http://127.0.0.1:8000/agents \
  -H "Content-Type: application/json" \
  -d '{"name":"helper","instructions":"你是一个友善的助手。"}'

curl -X POST http://127.0.0.1:8000/runs \
  -H "Content-Type: application/json" \
  -d '{"agent_id":1,"prompt":"你好"}'
# 未发布：400 agent_not_published

curl -X POST http://127.0.0.1:8000/agents/publish \
  -H "Content-Type: application/json" \
  -d '{"agent_id":1}'

curl -X POST http://127.0.0.1:8000/runs \
  -H "Content-Type: application/json" \
  -d '{"agent_id":1,"prompt":"你好"}'
```

## 发生了什么

`AgentSpec` 是 Agent 的数据定义。创建只存草稿进 `agents` 表，发布才复制成带递增编号的
`versions` 行，运行只读版本不读草稿。所以"创建了但没发布"的 Agent 不能运行。

分层也成形了：路由在 `app/`，请求模型在 `schemas/`，业务在 `services/`，数据定义在
`agents/`，连接在 `db/`，表结构在 `alembic/`。改表结构不再是改 `init_db`，而是新增一个
迁移文件、跑 `alembic upgrade head`。

## 没有 key 怎么办

用第 0 篇的 `FunctionModel` 替换 `services/runs.py` 里 `build_agent` 返回的 Agent，就能
在没有密钥时验证创建/发布/运行的完整数据流。

## 自己试试

- [ ] 未发布运行得到 `agent_not_published`；
- [ ] 发布后运行成功，再发布一次版本号变成 2；
- [ ] 说出 `services/`、`db/`、`alembic/` 各自负责什么。

---

> 系列导航：[系列目录]({{< relref "/posts/build-agenticos-course" >}}) · [上一篇：把 Agent 放进 HTTP 服务]({{< relref "/posts/build-agenticos-01-http-service" >}}) · [下一篇：给 Agent 加工具，但只能走注册表]({{< relref "/posts/build-agenticos-03-tools-and-registry" >}})
