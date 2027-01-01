---
title: "第 6 篇 · 多租户、权限和加密密钥"
description: "加组织边界、权限检查和加密密钥。"
slug: build-agenticos-06-tenancy-permissions-vault
date: 2026-12-31T09:06:00+08:00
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
series_order: 6
---

## 这一篇做什么

给系统加组织边界：每个 Agent 属于一个组织，预算按组织计，密钥加密落库。这一篇引入
`core/`（config、permissions、vault）和 `cli/`（bootstrap）。

## 跟着做

```bash
mkdir -p cli
touch cli/__init__.py
uv add cryptography
```

新增迁移 `alembic/versions/0003_orgs.py`：

```python
from alembic import op

revision = "0003"
down_revision = "0002"
branch_labels = None
depends_on = None

def upgrade() -> None:
    op.execute("CREATE TABLE organizations (id INTEGER PRIMARY KEY AUTOINCREMENT, name TEXT NOT NULL);")
    op.execute("CREATE TABLE memberships (org_id INTEGER NOT NULL, user_id INTEGER NOT NULL, role TEXT NOT NULL);")
    op.execute("CREATE TABLE secrets (id INTEGER PRIMARY KEY AUTOINCREMENT, org_id INTEGER NOT NULL, name TEXT NOT NULL, ciphertext TEXT NOT NULL);")
    op.execute("ALTER TABLE agents ADD COLUMN org_id INTEGER;")
    op.execute("DROP TABLE budgets;")
    op.execute("CREATE TABLE budgets (org_id INTEGER PRIMARY KEY, limit_micros INTEGER NOT NULL, used_micros INTEGER NOT NULL DEFAULT 0, reserved_micros INTEGER NOT NULL DEFAULT 0);")

def downgrade() -> None:
    op.execute("DROP TABLE secrets;")
    op.execute("DROP TABLE memberships;")
    op.execute("DROP TABLE organizations;")
    op.execute("DROP TABLE budgets;")
    op.execute("CREATE TABLE budgets (id INTEGER PRIMARY KEY CHECK (id = 1), limit_micros INTEGER NOT NULL, used_micros INTEGER NOT NULL DEFAULT 0, reserved_micros INTEGER NOT NULL DEFAULT 0);")
    op.execute("ALTER TABLE agents DROP COLUMN org_id;")
```

`core/config.py`：

```python
import os
from dataclasses import dataclass

@dataclass(frozen=True)
class Settings:
    master_key: str
    db_path: str

def get_settings() -> Settings:
    return Settings(
        master_key=os.environ.get("MASTER_KEY", ""),
        db_path=os.environ.get("MINI_AGENTICOS_DB", "mini_agenticos.db"),
    )
```

`core/vault.py`：

```python
from cryptography.fernet import Fernet
from core.config import get_settings

def _fernet() -> Fernet:
    key = get_settings().master_key
    if not key:
        raise RuntimeError("MASTER_KEY is not set")
    return Fernet(key.encode())

def encrypt(plaintext: str) -> str:
    return _fernet().encrypt(plaintext.encode()).decode()

def decrypt(ciphertext: str) -> str:
    return _fernet().decrypt(ciphertext.encode()).decode()
```

`core/permissions.py`：

```python
from core.exceptions import DomainError

def require_member(con, org_id: int, user_id: int) -> None:
    row = con.execute("SELECT 1 FROM memberships WHERE org_id=? AND user_id=?", (org_id, user_id)).fetchone()
    if row is None:
        raise DomainError("forbidden", "not a member of this organization")
```

`db/session.py` 改用配置里的路径：

```python
import sqlite3
from core.config import get_settings

def connect() -> sqlite3.Connection:
    con = sqlite3.connect(get_settings().db_path)
    con.row_factory = sqlite3.Row
    return con
```

`services/agents.py` 的 `create_agent`、`publish_agent` 加 `org_id`、`user_id` 和成员检查；
`services/secrets.py` 提供 `store_secret`、`list_secrets`；`services/runs.py` 的预算函数
和 `run_agent` 都按 `org_id` 过滤（从 Agent 行读 `org_id`）。完整代码见配套代码。

`cli/bootstrap.py`——跑迁移、建组织：

```python
from alembic import command
from alembic.config import Config
import services

def main() -> None:
    command.upgrade(Config("alembic.ini"), "head")
    print(services.bootstrap("acme"))

if __name__ == "__main__":
    main()
```

`schemas/api.py` 的 `CreateAgent`、`PublishAgent` 加 `org_id`、`user_id`，新增
`StoreSecret`；路由加 `/secrets`。

## 用 curl 验证

```bash
export MASTER_KEY=$(python -c 'from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())')
uv run alembic upgrade head
uv run python -m cli.bootstrap

curl -X POST http://127.0.0.1:8000/agents \
  -H "Content-Type: application/json" \
  -d '{"org_id":1,"user_id":1,"name":"helper","instructions":"你是一个助手。","capabilities":[]}'

curl -X POST http://127.0.0.1:8000/agents \
  -H "Content-Type: application/json" \
  -d '{"org_id":1,"user_id":999,"name":"intruder","instructions":"x","capabilities":[]}'
# 400 forbidden

curl -X POST http://127.0.0.1:8000/secrets \
  -H "Content-Type: application/json" \
  -d '{"org_id":1,"name":"db-password","plaintext":"hunter2"}'

curl "http://127.0.0.1:8000/secrets?org_id=1"
# [{"id":1,"name":"db-password"}]
```

## 发生了什么

隔离落在两层：服务层 `require_member`，数据层每条查询都带 `org_id`。密钥只进不出：
`store_secret` 存密文，列表只返回 `id` 和 `name`。`MASTER_KEY` 在环境变量里，数据库里
只有密文。`app/` 和 `cli/` 共享同一套 `agents/services/core/db/schemas`。

## 自己试试

- [ ] 非成员创建 Agent 得到 `forbidden`；
- [ ] 组织 A 的用户读组织 B 的 Agent，得到 `agent_not_found`；
- [ ] 存密钥后查库，密文里没有明文。

---

> 系列导航：[系列目录]({{< relref "/posts/build-agenticos-course" >}}) · [上一篇：先记账，再花钱]({{< relref "/posts/build-agenticos-05-run-records-and-budget" >}}) · [下一篇：审批真的拦在工具调用上]({{< relref "/posts/build-agenticos-07-approval-and-jobs" >}})
