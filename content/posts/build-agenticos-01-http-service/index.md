---
title: "第 1 篇 · 把 Agent 放进 HTTP 服务"
description: "把 Agent 放进 app/ 的 HTTP 服务，得到一个 /run 接口。"
slug: build-agenticos-01-http-service
date: 2026-12-31T09:01:00+08:00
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
series_order: 1
---

## 这一篇做什么

把上一篇的 Agent 放进 `app/`，得到一个能 `curl` 的 HTTP 接口。从这一篇开始，代码按
最终结构落位：HTTP 组装在 `app/`，请求响应模型在 `schemas/`。

## 跟着做

装 FastAPI 和服务器：

```bash
uv add "fastapi" "uvicorn"
```

建目录和 `__init__.py`：

```bash
mkdir -p app/api/routes/v1 schemas
touch app/__init__.py app/api/__init__.py app/api/routes/__init__.py \
      app/api/routes/v1/__init__.py schemas/__init__.py
```

建请求响应模型 `schemas/api.py`：

```python
from pydantic import BaseModel

class RunRequest(BaseModel):
    prompt: str

class RunResponse(BaseModel):
    output: str
```

建路由 `app/api/routes/v1/routes.py`：

```python
from fastapi import APIRouter
from pydantic_ai import Agent

from schemas.api import RunRequest, RunResponse

agent = Agent(
    "deepseek:deepseek-chat",
    system_prompt="你是一个友善的助手，用一句话回答。",
)


def create_router() -> APIRouter:
    router = APIRouter()

    @router.post("/run")
    async def run(req: RunRequest) -> RunResponse:
        result = await agent.run(req.prompt)
        return RunResponse(output=result.output)

    return router
```

建组装入口 `app/main.py`：

```python
from fastapi import FastAPI

from app.api.routes.v1.routes import create_router


def create_app() -> FastAPI:
    app = FastAPI()
    app.include_router(create_router())
    return app


app = create_app()
```

在 `pyproject.toml` 里加上构建配置，让 `app` 和 `schemas` 成为可安装的包：

```toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.hatch.build.targets.wheel]
packages = ["app", "schemas"]

[tool.pytest.ini_options]
pythonpath = ["."]
```

启动并验证：

```bash
export DEEPSEEK_API_KEY=sk-你的密钥
uv run uvicorn app.main:app --reload
```

```bash
curl -X POST http://127.0.0.1:8000/run \
  -H "Content-Type: application/json" \
  -d '{"prompt": "用一句话介绍你自己"}'
```

## 发生了什么

请求进来，FastAPI 把 JSON 解析成 `RunRequest`；路由把 `prompt` 交给 Agent；Agent 运行
模型；路由把 `result.output` 包成 `RunResponse` 返回。

分层也开始了：`schemas/` 放请求响应模型，`app/` 放 HTTP 组装。`create_router` 和
`create_app` 是工厂函数，后面加更多路由时只往里挂，不散落在一个文件里。

Agent 现在还是写死的——指令和模型都硬编码在路由里。下一篇开始把它变成数据。

## 没有 key 怎么办

把 `routes.py` 里的 `Agent("deepseek:deepseek-chat", ...)` 换成第 0 篇的
`FunctionModel(generate)` 版本，服务照常启动，`curl` 照常返回。

## 自己试试

- [ ] `curl /run` 能拿到模型回答；
- [ ] 改一句 `system_prompt`，回答跟着变；
- [ ] 说出 `schemas/` 和 `app/` 各自放什么。

---

> 系列导航：[系列目录]({{< relref "/posts/build-agenticos-course" >}}) · [上一篇：搭好骨架，跑通第一个 Agent]({{< relref "/posts/build-agenticos-00-hello-pydantic-ai" >}}) · [下一篇：Agent 是数据：spec 与版本]({{< relref "/posts/build-agenticos-02-agent-is-data" >}})
