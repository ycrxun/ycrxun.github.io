---
title: "第 8 篇 · 多个入口，一个运行逻辑"
description: "给系统加第二个入口，但运行逻辑只有一份。"
slug: build-agenticos-08-one-runner-many-surfaces
date: 2026-12-31T09:08:00+08:00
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
series_order: 8
---

## 这一篇做什么

加一个极简网页入口。网页和 API 都调用同一个 `run_agent`，只把来源记进 `surface`。
这一篇引入 `frontend/`，由 FastAPI 托管静态文件。

## 跟着做

新增迁移 `alembic/versions/0005_surface.py`：

```python
from alembic import op

revision = "0005"
down_revision = "0004"
branch_labels = None
depends_on = None

def upgrade() -> None:
    op.execute("ALTER TABLE runs ADD COLUMN surface TEXT NOT NULL DEFAULT 'api';")

def downgrade() -> None:
    op.execute("ALTER TABLE runs DROP COLUMN surface;")
```

`services/runs.py` 的 `run_agent` 加 `surface` 参数，两处 `INSERT INTO runs` 带上它。
新增 `get_budget` 和 `list_approvals`；路由加 `GET /budgets` 和 `GET /approvals`。

`app/main.py` 挂载前端：

```python
from pathlib import Path
from fastapi.staticfiles import StaticFiles

FRONTEND_DIR = Path(__file__).resolve().parents[3] / "frontend"

def create_app() -> FastAPI:
    app = FastAPI()
    app.include_router(create_router())
    app.mount("/", StaticFiles(directory=FRONTEND_DIR, html=True), name="frontend")
    return app
```

前端三个文件：`frontend/index.html`（表单 + 对话 + 预算 + 审批）、`frontend/app.js`
（fetch 调 `/agents`、`/runs`、`/budgets`、`/approvals`、`/approvals/decide`）、
`frontend/styles.css`。完整代码见配套代码。

## 用 curl 验证

```bash
curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:8000/
# 200

curl -X POST http://127.0.0.1:8000/runs \
  -H "Content-Type: application/json" \
  -d '{"agent_id":1,"prompt":"你好","surface":"web"}'

sqlite3 mini_agenticos.db "SELECT id, surface FROM runs ORDER BY id DESC LIMIT 2;"
# web / api
```

## 发生了什么

入口只负责"认证 + 传输"，运行只有一份。`surface` 记录来源，但预算、审批、记录都是
同一个函数里的同一段代码。

## 自己试试

- [ ] 网页和 `curl` 各发一次，`surface` 分别是 `web` 和 `api`；
- [ ] 预算上限调 0，两个入口都返回 `rejected_budget`。

---

> 系列导航：[系列目录]({{< relref "/posts/build-agenticos-course" >}}) · [上一篇：审批真的拦在工具调用上]({{< relref "/posts/build-agenticos-07-approval-and-jobs" >}}) · [下一篇：测试与回顾]({{< relref "/posts/build-agenticos-09-wrap-up" >}})
