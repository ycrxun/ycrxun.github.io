---
title: "第 5 篇 · 先记账，再花钱"
description: "给运行加两段提交和预算账本。"
slug: build-agenticos-05-run-records-and-budget
date: 2026-12-31T09:05:00+08:00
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
series_order: 5
---

## 这一篇做什么

给每次运行加预算账本：调用模型前预留额度，成功后入账，失败释放，额度不够则不调用
模型、记一条 `rejected_budget`。

## 跟着做

新增迁移 `alembic/versions/0002_budgets.py`：

```python
from alembic import op

revision = "0002"
down_revision = "0001"
branch_labels = None
depends_on = None

def upgrade() -> None:
    op.execute("CREATE TABLE budgets (id INTEGER PRIMARY KEY CHECK (id = 1), limit_micros INTEGER NOT NULL, used_micros INTEGER NOT NULL DEFAULT 0, reserved_micros INTEGER NOT NULL DEFAULT 0);")

def downgrade() -> None:
    op.execute("DROP TABLE budgets;")
```

`services/runs.py` 加预算函数，并把 `run_agent` 改成两段：

```python
ESTIMATE_MICROS = 1000

def _seed_budget(con) -> None:
    con.execute("INSERT OR IGNORE INTO budgets(id, limit_micros) VALUES(1, 1000000)")

def reserve_budget(con, micros: int) -> bool:
    _seed_budget(con)
    cur = con.execute(
        "UPDATE budgets SET reserved_micros = reserved_micros + ? "
        "WHERE id=1 AND used_micros + reserved_micros + ? <= limit_micros",
        (micros, micros),
    )
    return cur.rowcount == 1

def commit_spend(con, micros: int) -> None:
    con.execute("UPDATE budgets SET reserved_micros = reserved_micros - ?, used_micros = used_micros + ? WHERE id=1", (micros, micros))

def release_reservation(con, micros: int) -> None:
    con.execute("UPDATE budgets SET reserved_micros = reserved_micros - ? WHERE id=1", (micros,))

async def run_agent(agent_id: int, prompt: str) -> dict:
    with db.connect() as con:
        # 读 agent、version、spec，和前面一样
        if not reserve_budget(con, ESTIMATE_MICROS):
            cur = con.execute("INSERT INTO runs(agent_id, version_id, prompt, status) VALUES(?, ?, ?, ?)", (agent_id, version["id"], prompt, "rejected_budget"))
            con.commit()
            return {"run_id": cur.lastrowid, "output": None, "status": "rejected_budget"}
        cur = con.execute("INSERT INTO runs(agent_id, version_id, prompt, status) VALUES(?, ?, ?, ?)", (agent_id, version["id"], prompt, "running"))
        con.commit()
        run_id = cur.lastrowid

    try:
        pydantic_agent = build_agent(spec)
        result = await pydantic_agent.run(prompt, deps=RunDeps(tax_rate=0.1))
    except Exception:
        with db.connect() as con:
            release_reservation(con, ESTIMATE_MICROS)
            con.execute("UPDATE runs SET status='failed' WHERE id=?", (run_id,))
            con.commit()
        raise

    output, status = result.output, "completed"
    with db.connect() as con:
        commit_spend(con, ESTIMATE_MICROS)
        con.execute("UPDATE runs SET output=?, status=? WHERE id=?", (output, status, run_id))
        con.commit()
    return {"run_id": run_id, "output": output, "status": status}
```

## 用 curl 验证

```bash
uv run alembic upgrade head
curl -X POST http://127.0.0.1:8000/runs \
  -H "Content-Type: application/json" \
  -d '{"agent_id":1,"prompt":"你好"}'
sqlite3 mini_agenticos.db "SELECT used_micros, reserved_micros FROM budgets WHERE id=1;"
# 1000|0

sqlite3 mini_agenticos.db "UPDATE budgets SET limit_micros=0 WHERE id=1;"
curl -X POST http://127.0.0.1:8000/runs \
  -H "Content-Type: application/json" \
  -d '{"agent_id":1,"prompt":"再来一次"}'
# {"run_id":..., "output":null, "status":"rejected_budget"}
```

## 发生了什么

`reserve_budget` 是带条件的更新：只有 `used + reserved + 本次估算 <= 上限` 才成功。并发
争同一余额时，数据库只放行符合条件的。运行分两段：第一段预留并写 `running`，第二段把
预留转已用、写回结果；模型抛错只释放预留，失败运行仍存在。

## 自己试试

- [ ] 运行后 `used_micros=1000`、`reserved_micros=0`；
- [ ] 模型抛错时预留归零、运行 `failed`；
- [ ] 上限设 0 时返回 `rejected_budget`，模型没被调用。

---

> 系列导航：[系列目录]({{< relref "/posts/build-agenticos-course" >}}) · [上一篇：模型参数不可信，服务端依赖才可信]({{< relref "/posts/build-agenticos-04-deps-boundary" >}}) · [下一篇：多租户、权限和加密密钥]({{< relref "/posts/build-agenticos-06-tenancy-permissions-vault" >}})
