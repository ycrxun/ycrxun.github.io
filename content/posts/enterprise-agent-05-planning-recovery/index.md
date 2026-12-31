---
title: "任务为什么会卡住：规划、重规划和断点恢复"
description: "从计划粒度、重规划边界和三个崩溃窗口出发，解释如何让长任务在进程退出后仍能可信恢复。"
slug: enterprise-agent-05-planning-recovery
date: 2026-12-30T20:24:00+08:00
draft: false
categories:
    - Programming
tags:
    - Agent
    - 任务规划
    - 断点恢复
    - Checkpoint
series:
    - 企业 Agent 工程实战
series_order: 5
aliases:
    - enterprise-agent-03-planning-recovery
---

上一篇把工具层做扎实了。但到目前为止，运行时一重启，进行到一半的任务就没了。短任务里无所谓，任务一长，问题就变成：做到第几步了，哪些动作已经产生副作用，进程重启后从哪里继续。

这一篇给运行时加上 checkpoint。先做一个很具体的崩溃：模型已经决定创建工单，运行时也保存了待执行计划，但进程在真正调用工具前退出。恢复后，新进程要先做完那个已保存的调用，而不是重新问模型。

## 重写 runtime.py：状态可以存，也能恢复

把上一篇的 `agentlab/runtime.py` 整个替换成下面的版本。变化有三个：`RunState` 多了 `run_id`、`principal` 和 `pending_calls`；新增 `CheckpointStore` 负责原子写文件；`AgentRuntime.run` 支持从已有状态恢复。

```python
import json
import os
import uuid
from dataclasses import asdict, dataclass, field
from pathlib import Path

from .models import Principal, ToolCall
from .tools import ToolRegistry


class SimulatedCrash(RuntimeError):
    """注入的进程崩溃，用来演示断点恢复。"""


@dataclass
class RunLimits:
    max_model_calls: int = 8
    max_tool_calls: int = 8


@dataclass
class RunState:
    run_id: str
    principal: dict
    goal: str
    system_prompt: str
    messages: list = field(default_factory=list)
    status: str = "running"
    stop_reason: str | None = None
    pending_calls: list = field(default_factory=list)
    final: str | None = None
    model_calls: int = 0
    tool_calls: int = 0

    def to_dict(self):
        return asdict(self)

    @classmethod
    def from_dict(cls, raw):
        return cls(**raw)


class CheckpointStore:
    def __init__(self, path):
        self.path = Path(path)

    def save(self, state):
        self.path.parent.mkdir(parents=True, exist_ok=True)
        tmp = self.path.with_suffix(self.path.suffix + ".tmp")
        tmp.write_text(json.dumps(state.to_dict(), ensure_ascii=False, indent=2), encoding="utf-8")
        os.replace(tmp, self.path)

    def load(self):
        return RunState.from_dict(json.loads(self.path.read_text(encoding="utf-8")))


class AgentRuntime:
    def __init__(self, tools, limits=None, checkpoint_path=None, fault_injector=None):
        self.tools = tools
        self.limits = limits or RunLimits()
        self.checkpoint = CheckpointStore(checkpoint_path) if checkpoint_path else None
        self.fault_injector = fault_injector

    def _save(self, state):
        if self.checkpoint:
            self.checkpoint.save(state)

    def _fault(self, event, state):
        if self.fault_injector:
            self.fault_injector(event, state)

    def run(self, goal, model, principal, system_prompt, state=None):
        if state is None:
            state = RunState(
                run_id=uuid.uuid4().hex[:16],
                principal=asdict(principal),
                goal=goal,
                system_prompt=system_prompt,
                messages=[
                    {"role": "system", "content": system_prompt},
                    {"role": "user", "content": goal},
                ],
            )
            self._save(state)
        else:
            p = state.principal
            principal = Principal(
                tenant_id=p["tenant_id"], user_id=p["user_id"], scopes=tuple(p.get("scopes", [])),
            )

        # 恢复：先把上次保存的待执行调用做完
        while state.pending_calls and state.status == "running":
            call = state.pending_calls.pop(0)
            result = self.tools.execute(ToolCall(**call), principal)
            state.tool_calls += 1
            state.messages.append({
                "role": "tool", "tool_call_id": call["id"],
                "content": json.dumps(
                    {"ok": result.ok, "content": result.content, "error": result.error},
                    ensure_ascii=False,
                ),
            })
            self._save(state)

        while state.status == "running":
            if state.model_calls >= self.limits.max_model_calls:
                state.status = "limit_exhausted"
                state.stop_reason = "max_model_calls"
                self._save(state)
                break

            turn = model.decide(state.messages, self.tools.schemas())
            state.model_calls += 1
            message = {"role": "assistant", "content": turn.text}
            if turn.tool_calls:
                message["tool_calls"] = [
                    {"id": c.id, "name": c.name, "arguments": c.arguments}
                    for c in turn.tool_calls
                ]
            state.messages.append(message)

            if not turn.tool_calls:
                state.status = "completed"
                state.stop_reason = "final_answer"
                state.final = turn.text
                self._save(state)
                break

            state.pending_calls = [
                {"id": c.id, "name": c.name, "arguments": c.arguments}
                for c in turn.tool_calls
            ]
            self._save(state)               # 关键：先存计划，再执行工具
            self._fault("before_tool", state)

            while state.pending_calls:
                call = state.pending_calls.pop(0)
                if state.tool_calls >= self.limits.max_tool_calls:
                    state.status = "limit_exhausted"
                    state.stop_reason = "max_tool_calls"
                    self._save(state)
                    break
                state.tool_calls += 1
                result = self.tools.execute(ToolCall(**call), principal)
                state.messages.append({
                    "role": "tool", "tool_call_id": call["id"],
                    "content": json.dumps(
                        {"ok": result.ok, "content": result.content, "error": result.error},
                        ensure_ascii=False,
                    ),
                })
                self._save(state)

        return state
```

关键只有一行注释里那件事：模型返回工具调用后，先把 assistant 消息和 `pending_calls` 写进 checkpoint，再执行工具。这样进程在工具前退出，恢复时知道“模型已经发过这个调用，只差执行”，不用重新问模型。

## 跑一次崩溃和恢复

`main.py` 里接上 `ticket.create`，第一轮让模型决定建单，然后在工具执行前崩溃：

```python
from agentlab.models import ModelTurn, Principal, ScriptedModel, ToolCall
from agentlab.runtime import AgentRuntime, CheckpointStore, SimulatedCrash
from agentlab.tools import ToolRegistry, ToolSpec
from agentlab.tickets import TicketService

tickets = TicketService()
registry = ToolRegistry()
registry.register(ToolSpec(
    name="ticket.create",
    description="创建工单，必须带稳定幂等键",
    input_schema={
        "type": "object",
        "required": ["title", "body", "priority", "idempotency_key"],
        "additionalProperties": False,
        "properties": {
            "title": {"type": "string", "minLength": 2},
            "body": {"type": "string", "minLength": 2},
            "priority": {"type": "string", "enum": ["P1", "P2", "P3", "P4"]},
            "idempotency_key": {"type": "string", "minLength": 4},
        },
    },
    required_scopes=("ticket.write",),
    side_effect=True,
    handler=lambda args, p: tickets.create(
        p.tenant_id, args["title"], args["body"], args["priority"], args["idempotency_key"],
    ),
))

principal = Principal(tenant_id="acme", user_id="u1", scopes=("ticket.write",))
goal = "帮我建一个 VPN 跟进工单"
system = "你是服务台 Agent。"
args = {"title": "VPN 连不上", "body": "TUN-17", "priority": "P2", "idempotency_key": "crash-demo"}

crasher = ScriptedModel([ModelTurn(tool_calls=[ToolCall(id="c1", name="ticket.create", arguments=args)])])

def crash_once(event, state):
    if event == "before_tool":
        raise SimulatedCrash("进程在工具执行前退出")

rt = AgentRuntime(registry, checkpoint_path=".runs/run.json", fault_injector=crash_once)
try:
    rt.run(goal, crasher, principal, system)
except SimulatedCrash as exc:
    print("第一次崩溃:", exc)

stored = CheckpointStore(".runs/run.json").load()
print("崩溃时待执行:", len(stored.pending_calls), "| 工单数:", tickets.count("acme"))

resume_model = ScriptedModel([ModelTurn(text="已为你创建跟进工单。")])
rt2 = AgentRuntime(registry, checkpoint_path=".runs/run.json")
state = rt2.run(goal, resume_model, principal, system, state=stored)
print("恢复后:", state.status, "| 工单数:", tickets.count("acme"), "| 模型调用:", state.model_calls)
```

输出会是：第一次崩溃；崩溃时待执行 1、工单数 0；恢复后 `completed`、工单数 1、模型调用 2。这 2 次里有一次是崩溃前决定建单的那次，恢复过程只新增了一次模型调用，用来生成最终回答；那个建单决定是崩溃前就做好的，恢复时直接执行，没有重新问模型。

## 三个崩溃窗口

第一个窗口是模型返回后、checkpoint 写入前。此时没保存调用计划，进程退出后只能从上一个 checkpoint 重新请求模型。因为还没有副作用，通常可接受，代价可能是多一次模型费用或不同的计划。

第二个窗口是 checkpoint 后、工具执行前，就是上面演示的位置。恢复直接执行待调用，安全，不重复问模型。

第三个窗口最危险：工具已经提交，结果还没写回 checkpoint。恢复会再次看到待执行调用，所以工具必须幂等。第 3 篇的确认丢失实验正好覆盖这一类重复：服务端幂等键保证只写一次。断点恢复和幂等不是二选一，前者保存进度，后者兜住模糊失败。

## 重规划要有边界

新证据推翻假设时可以重规划，但也要写清不允许的事：用户只问“报销多少”，不能自作主张去订酒店；审批没满足，不能把“等待批准”改成“先执行”；预算用尽，不能自行提高预算。每次重规划都要保留旧计划、变更原因和影响到的已执行步骤。生产实现通常限制最多重规划几次，并要求每次都有新的工具结果或用户输入支撑，连续两次得到同样失败就停，不把“再想一遍”当策略。

## 亲手改坏它

把崩溃点从 `before_tool` 移到工具提交之后：在 `tickets.inject_ack_loss_after_commit` 之后让 handler 抛错，或者干脆把 `fault_injector` 改成在 `after_tool` 才触发。这时工单已经创建、结果也写回 checkpoint，恢复时 `pending_calls` 已空，运行时直接让模型继续生成最终回答，不会再次执行工具。再把故障放到“工具已提交、结果还没写回”之间，就需要幂等键兜底，否则第二次恢复会新增一张工单。

还可以问自己一个问题：恢复时如果工具 schema 已经升级，原来的参数不合法怎么办？稳妥做法是把状态标为待迁移或失败，保留原调用和错误，不自动丢弃副作用。升级前做兼容性测试，比事后猜更可靠。

## 设计评审会追问

**问：Agent 怎么规划复杂任务？**

答：先判断流程是否固定。固定部分用工作流或 DAG，节点要有可执行、可验证的产出；开放部分让模型在证据变化时重规划，限制次数和副作用范围。计划状态独立保存，不能只藏在 prompt 里。

**问：进程重启后怎么恢复？**

答：先加载 checkpoint，校验主体和工具版本，再执行已保存的 pending calls，最后继续模型循环。工具前恢复和工具后恢复处理不同，关键副作用要配合幂等或对账，模糊状态不能猜。

**问：为什么不在恢复时重新调一次模型？**

答：模型输出有随机性，重新调用可能改参数或换工具，导致原计划和实际执行分叉；还会增加成本和延迟。保存模型已经发出的工具计划，恢复时直接执行，能保证语义一致。

**问：规划循环一直改计划怎么办？**

答：设重规划上限和停止条件，要求每次改计划都有新证据，重复失败进入人工或失败状态。监控重规划次数、连续相同调用和步数分布，异常升高通常说明工具结果不清或提示词目标漂移。

下一篇讲每个模型调用都要面对的资源：上下文窗口。窗口不够时，先删什么，哪些内容必须用结构化状态保存。

---

---

> 系列导航：[系列目录]({{< relref "/posts/enterprise-agent-course" >}}) · [上一篇：Schema、按需工具与 MCP]({{< relref "/posts/enterprise-agent-04-tooling-schema-mcp" >}}) · [下一篇：上下文与记忆]({{< relref "/posts/enterprise-agent-06-context-memory" >}})
