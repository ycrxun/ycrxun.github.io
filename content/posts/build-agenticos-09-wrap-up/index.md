---
title: "第 9 篇 · 测试与回顾"
description: "用 pytest 钉住机制，回顾整套迷你 AgenticOS。"
slug: build-agenticos-09-wrap-up
date: 2026-12-31T09:09:00+08:00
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
series_order: 9
---

## 这一篇做什么

把前面八篇的机制用测试钉住，然后回顾整套系统。从这一篇起，改动前先跑测试。

## 跟着做

```bash
uv add --dev pytest ruff
mkdir -p tests
touch tests/__init__.py
```

`tests/conftest.py`——每个测试用临时库 + 迁移：

```python
from pathlib import Path
import pytest
from alembic import command
from alembic.config import Config
from cryptography.fernet import Fernet

ROOT = Path(__file__).resolve().parents[1]

@pytest.fixture(autouse=True)
def _database(tmp_path, monkeypatch):
    db_file = tmp_path / "test.db"
    monkeypatch.setenv("MINI_AGENTICOS_DB", str(db_file))
    monkeypatch.setenv("MASTER_KEY", Fernet.generate_key().decode())
    cfg = Config(str(ROOT / "alembic.ini"))
    cfg.set_main_option("script_location", str(ROOT / "alembic"))
    cfg.set_main_option("sqlalchemy.url", f"sqlite:///{db_file}")
    command.upgrade(cfg, "head")
    yield
```

`tests/test_end_to_end.py` 覆盖：运行与记账、未知能力拒绝、预算拒绝、租户隔离、密钥密文、
审批批准与拒绝。用 `FunctionModel` 回放模型，不依赖真实 key。完整代码见配套代码。

```bash
uv run pytest
# 6 passed
```

## 你搭出来的骨架

```
spec → 工厂装配 → PydanticAI Agent
          ↓
     一个 runner（两段提交 + 预算账本）
          ↓
     组织 + 权限 + 密钥 + 真实审批
          ↓
     多个入口（HTTP + 网页）
```

`app/` 和 `cli/` 是薄入口，共享 `agents / services / core / db / schemas`。这就是一个
能当底子的迷你 AgenticOS。

## 下一步可以往哪长

- 预算从固定估算改成按真实 token 用量；
- 把"恢复"放到独立进程；
- 密钥升级成按属主封口；
- 记录实际发给模型的提示词和工具定义。

## 自己试试

- [ ] `uv run pytest` 6 项全过；
- [ ] 删掉数据库从头 `alembic upgrade head` + `bootstrap` 重建一遍；
- [ ] 挑"下一步"里的一项实现出来。

---

> 系列导航：[系列目录]({{< relref "/posts/build-agenticos-course" >}}) · [上一篇：多个入口，一个运行逻辑]({{< relref "/posts/build-agenticos-08-one-runner-many-surfaces" >}})
