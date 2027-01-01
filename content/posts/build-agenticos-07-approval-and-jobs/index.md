---
title: "第 7 篇 · 审批真的拦在工具调用上"
description: "用 deferral 把审批做成真的拦在工具调用上。"
slug: build-agenticos-07-approval-and-jobs
date: 2026-12-31T09:07:00+08:00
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
series_order: 7
---

## 这一篇做什么

给带副作用的工具加一道真的审批：模型调用它时运行不执行、停在 `awaiting_approval`；
批准后工具才真正执行，拒绝则取消。决定只生效一次。

## 跟着做

新增迁移 `alembic/versions/0004_approvals.py`：

```python
from alembic import op

revision = "0004"
down_revision = "0003"
branch_labels = None
depends_on = None

def upgrade() -> None:
    op.execute("CREATE TABLE approvals (id INTEGER PRIMARY KEY AUTOINCREMENT, run_id INTEGER NOT NULL, decision TEXT NOT NULL DEFAULT 'pending');")
    op.execute("ALTER TABLE runs ADD COLUMN messages_json TEXT;")
    op.execute("ALTER TABLE runs ADD COLUMN approval_call_ids TEXT;")

def downgrade() -> None:
    op.execute("DROP TABLE approvals;")
    op.execute("ALTER TABLE runs DROP COLUMN messages_json;")
    op.execute("ALTER TABLE runs DROP COLUMN approval_call_ids;")
```

`agents/tools.py` 加一个有副作用的工具：

```python
def remote_action_tool(action: str) -> str:
    """Perform a side-effecting action. This tool requires approval before it runs."""
    return f"did {action}"
```

`agents/capabilities.py` 注册它并标记 `approval: True`：

```python
def _remote_tools(config: dict) -> list:
    EmptyConfig.model_validate(config)
    return [remote_action_tool]

REGISTRY = {
    "calculator": {"config_schema": CalculatorConfig, "tools": _calculator_tools},
    "pricing": {"config_schema": EmptyConfig, "tools": _pricing_tools},
    "remote_action": {"config_schema": EmptyConfig, "tools": _remote_tools, "approval": True},
}
```

`services/runs.py` 改造 `build_agent` 和 `run_agent`，新增 `approve_run`：

```python
import json
from pydantic_ai.messages import ModelMessagesTypeAdapter
from pydantic_ai.tools import DeferredToolRequests, DeferredToolResults, Tool

def build_agent(spec: AgentSpec) -> Agent:
    tools = []
    for binding in spec.capabilities:
        entry = REGISTRY[binding.id]
        for tool in entry["tools"](binding.config):
            tools.append(Tool(tool, requires_approval=True) if entry.get("approval") else tool)
    return Agent(spec.model, system_prompt=spec.instructions, tools=tools, deps_type=RunDeps, output_type=str | DeferredToolRequests)

# run_agent 模型返回后：
if isinstance(result.output, DeferredToolRequests):
    with db.connect() as con:
        release_reservation(con, org_id, ESTIMATE_MICROS)
        call_ids = [call.tool_call_id for call in result.output.approvals]
        con.execute(
            "UPDATE runs SET status='awaiting_approval', messages_json=?, approval_call_ids=? WHERE id=?",
            (ModelMessagesTypeAdapter.dump_json(result.all_messages()).decode(), json.dumps(call_ids), run_id),
        )
        cur = con.execute("INSERT INTO approvals(run_id) VALUES(?)", (run_id,))
        con.commit()
        approval_id = cur.lastrowid
    return {"run_id": run_id, "output": None, "status": "awaiting_approval", "approval_id": approval_id}

async def approve_run(approval_id: int, decision: str) -> dict:
    with db.connect() as con:
        cur = con.execute("UPDATE approvals SET decision=? WHERE id=? AND decision='pending'", (decision, approval_id))
        if cur.rowcount == 0:
            raise DomainError("already_decided", "approval already decided")
        arow = con.execute("SELECT run_id FROM approvals WHERE id=?", (approval_id,)).fetchone()
        run = con.execute("SELECT * FROM runs WHERE id=?", (arow["run_id"],)).fetchone()
        if decision == "rejected":
            con.execute("UPDATE runs SET status='cancelled' WHERE id=?", (arow["run_id"],))
            con.commit()
            return {"approval_id": approval_id, "decision": "rejected"}
        agent = con.execute("SELECT * FROM agents WHERE id=?", (run["agent_id"],)).fetchone()
        version = con.execute("SELECT * FROM versions WHERE id=?", (run["version_id"],)).fetchone()
        spec = AgentSpec.model_validate_json(version["spec_json"])
        org_id = agent["org_id"]
        messages = ModelMessagesTypeAdapter.validate_json(run["messages_json"])
        call_ids = json.loads(run["approval_call_ids"])
        if not reserve_budget(con, org_id, ESTIMATE_MICROS):
            con.execute("UPDATE runs SET status='failed' WHERE id=?", (run["id"],))
            con.commit()
            return {"run_id": run["id"], "status": "budget_exhausted_on_resume"}
        con.execute("UPDATE runs SET status='running' WHERE id=?", (run["id"],))
        con.commit()

    pydantic_agent = build_agent(spec)
    result = await pydantic_agent.run(run["prompt"], message_history=messages, deps=RunDeps(org_id=org_id, user_id=1, tax_rate=0.1), deferred_tool_results=DeferredToolResults(approvals={cid: True for cid in call_ids}))
    with db.connect() as con:
        commit_spend(con, org_id, ESTIMATE_MICROS)
        con.execute("UPDATE runs SET output=?, status='completed' WHERE id=?", (result.output, run["id"]))
        con.commit()
    return {"run_id": run["id"], "output": result.output, "status": "completed"}
```

路由加 `/approvals/decide`（`schemas/api.py` 加 `DecideApproval`）。

## 用 curl 验证

```bash
curl -X POST http://127.0.0.1:8000/runs \
  -H "Content-Type: application/json" \
  -d '{"agent_id":2,"prompt":"请发布通知"}'
# {"status":"awaiting_approval","approval_id":1}

curl -X POST http://127.0.0.1:8000/approvals/decide \
  -H "Content-Type: application/json" \
  -d '{"approval_id":1,"decision":"approved"}'
# {"status":"completed"}
```

## 发生了什么

`Tool(tool, requires_approval=True)` 让 PydanticAI 不执行该工具，而是让运行以
`DeferredToolRequests` 结束。`run_agent` 检测到后释放预算、存消息历史和待批 `tool_call_id`、
记成 `awaiting_approval`。批准时 `approve_run` 重新预留，用 `message_history +
DeferredToolResults` 恢复，工具才真正执行。决定用 `WHERE decision='pending'` 保证只生效一次。

## 自己试试

- [ ] 带 `remote_action` 的 Agent 停在 `awaiting_approval`，工具没执行；
- [ ] 批准后 `completed`，输出里能看到工具真的执行了；
- [ ] 拒绝后 `cancelled`；同一审批再批准一次得到 `already_decided`。

---

> 系列导航：[系列目录]({{< relref "/posts/build-agenticos-course" >}}) · [上一篇：多租户、权限和加密密钥]({{< relref "/posts/build-agenticos-06-tenancy-permissions-vault" >}}) · [下一篇：多个入口，一个运行逻辑]({{< relref "/posts/build-agenticos-08-one-runner-many-surfaces" >}})
