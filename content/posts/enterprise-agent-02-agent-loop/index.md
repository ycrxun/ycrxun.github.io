---
title: "一次工具调用背后，运行时到底在管什么"
description: "从一次知识检索和计算调用出发，拆开 Agent 执行循环、工具结果反馈、预算护栏和状态终止条件。"
slug: enterprise-agent-02-agent-loop
date: 2026-12-30T20:30:00+08:00
draft: false
categories:
    - Programming
tags:
    - Agent
    - 运行时
    - Function Calling
series:
    - 企业 Agent 工程实战
series_order: 2
aliases:
    - enterprise-agent-01-agent-loop
---

上一篇把 Agent、工作流和状态机分开了，这一篇落到最具体的一条链路上：用户问一句差旅报销，模型、工具和运行时之间到底发生了什么。用户问：“我下周去上海出差三晚，按新标准住宿和餐补一共能报多少？”模型可能直接给出一个看起来合理的数字，也可能先查知识库、再调用计算器，然后带着引用回答。前者有时猜对，后者才可验证。Agent 运行时的工作，是让第二种过程稳定发生，并在模型、工具或进程出错时知道停在哪里。

这一篇把这条链路写成代码。接着上一篇的项目，先写工具层，再写循环。

## 先把工具这一层写小

把下面代码写进 `agentlab/tools.py`。它只做两件事：登记工具，以及在调用时把结果或错误包成统一的 `ToolResult`。

```python
from dataclasses import dataclass


@dataclass
class ToolResult:
    ok: bool
    content: object = None
    error: str | None = None


@dataclass(frozen=True)
class ToolSpec:
    name: str
    description: str
    handler: object


class ToolRegistry:
    def __init__(self):
        self._tools = {}

    def register(self, spec: ToolSpec):
        self._tools[spec.name] = spec

    def schemas(self):
        return [{"name": s.name, "description": s.description} for s in self._tools.values()]

    def call(self, name: str, arguments: dict) -> ToolResult:
        spec = self._tools.get(name)
        if spec is None:
            return ToolResult(ok=False, error=f"UNKNOWN_TOOL: {name}")
        try:
            return spec.handler(arguments)
        except Exception as exc:
            return ToolResult(ok=False, error=f"{type(exc).__name__}: {exc}")
```

这里已经有一个值得注意的决策：工具抛出的异常不会把整个进程打崩，而是被转成 `ToolResult(ok=False)` 送回循环。模型下一轮可以据此换工具、改参数或者说明失败原因。

## 再把循环写出来

把下面代码写进 `agentlab/runtime.py`。运行时负责推进状态：调用模型、执行工具、把结果写回消息，并在超过步数上限时停下来。

```python
import json
from dataclasses import dataclass, field


@dataclass
class RunLimits:
    max_model_calls: int = 8
    max_tool_calls: int = 8


@dataclass
class RunState:
    messages: list = field(default_factory=list)
    status: str = "running"
    stop_reason: str | None = None
    model_calls: int = 0
    tool_calls: int = 0


class AgentRuntime:
    def __init__(self, tools, limits=None):
        self.tools = tools
        self.limits = limits or RunLimits()

    def run(self, goal, model, system_prompt):
        state = RunState(messages=[
            {"role": "system", "content": system_prompt},
            {"role": "user", "content": goal},
        ])

        while state.status == "running":
            if state.model_calls >= self.limits.max_model_calls:
                state.status = "limit_exhausted"
                state.stop_reason = "max_model_calls"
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
                break

            for call in turn.tool_calls:
                if state.tool_calls >= self.limits.max_tool_calls:
                    state.status = "limit_exhausted"
                    state.stop_reason = "max_tool_calls"
                    break
                state.tool_calls += 1
                result = self.tools.call(call.name, call.arguments)
                state.messages.append({
                    "role": "tool",
                    "tool_call_id": call.id,
                    "content": json.dumps(
                        {"ok": result.ok, "content": result.content, "error": result.error},
                        ensure_ascii=False,
                    ),
                })

        return state
```

注意两处顺序：模型调用前检查 `max_model_calls`，工具执行前检查 `max_tool_calls`。预算检查放在副作用发生之前，后面几篇会反复用到这个原则。

## 跑一次完整调用

在项目根目录写 `main.py`，接上两个假工具和一个三回合的回放模型：

```python
import json

from agentlab.models import ModelTurn, ToolCall, ScriptedModel
from agentlab.runtime import AgentRuntime, RunLimits
from agentlab.tools import ToolRegistry, ToolResult, ToolSpec


def kb_search(args):
    return ToolResult(ok=True, content={
        "docs": [{"id": "acme-travel-2026", "snippet": "上海住宿 650 元/晚，餐补 120 元/天"}]
    })


def calc_expression(args):
    allowed = set("0123456789+-*/(). ")
    expr = args["expression"]
    if not set(expr) <= allowed:
        return ToolResult(ok=False, error="INVALID_EXPRESSION")
    try:
        value = eval(expr, {"__builtins__": {}}, {})
    except Exception as exc:
        return ToolResult(ok=False, error=f"INVALID_EXPRESSION: {exc}")
    return ToolResult(ok=True, content={"value": value})


registry = ToolRegistry()
registry.register(ToolSpec(name="kb.search", description="在企业知识库检索片段", handler=kb_search))
registry.register(ToolSpec(name="calc.expression", description="计算一个算术表达式", handler=calc_expression))

model = ScriptedModel([
    ModelTurn(tool_calls=[ToolCall(id="c1", name="kb.search", arguments={"query": "上海差旅标准"})]),
    ModelTurn(tool_calls=[ToolCall(id="c2", name="calc.expression", arguments={"expression": "650*3+120*3"})]),
    ModelTurn(text="住宿 1950 元加餐补 360 元，一共 2310 元。"),
])

runtime = AgentRuntime(registry, limits=RunLimits(max_model_calls=8, max_tool_calls=8))
state = runtime.run(
    "上海出差三晚，住宿和餐补一共能报多少？",
    model,
    "你是企业内部服务台 Agent，只依据工具返回的证据回答。",
)

for message in state.messages:
    print(json.dumps(message, ensure_ascii=False))
print("status:", state.status, "| model_calls:", state.model_calls, "| tool_calls:", state.tool_calls)
```

运行 `python3 main.py`，输出里会有七条消息：system、user，然后是三轮模型输出和两轮工具结果。最后一行是 `status: completed | model_calls: 3 | tool_calls: 2`。

## 模型只返回一个 turn，循环负责推进状态

在这个版本里，模型每次返回一个 `ModelTurn`，里面要么有文本、要么有工具调用列表。模型不执行工具，也不修改运行状态。它只给出下一步动作，真正调用 `kb.search`、处理返回、累计步数的都是 `AgentRuntime`。

第一轮，模型返回 `kb.search`。运行时先把一条 assistant 消息写进对话历史，里面保留工具调用 ID、名称和参数；然后执行工具，把结果作为 `role=tool` 的消息追加，带上同一个 `tool_call_id`。下一轮模型看到的是完整因果链：自己发起了哪个调用，系统返回了什么证据。

第二轮，模型决定调用 `calc.expression`，参数是 `650*3+120*3`，工具返回 `{"value": 2310}`。第三轮模型不再调用工具，给出最终文本，状态转为 `completed`。

这套消息格式接近 OpenAI 的 function calling，也接近多数支持工具调用的模型接口。框架名字不同，最小状态差不多：当前消息、待执行调用、已执行结果、步数、最终状态。

## while 循环之外，至少还要有这几道闸

只有 `while not final` 的循环很容易写出事故。模型可能重复调用同一个工具，可能把 `top_k` 填成 100，也可能在工具持续报错时无限重规划。这里的 `AgentRuntime` 在每次模型调用和工具执行前检查步数上限，到达限制时不会假装任务成功，而是落到 `limit_exhausted`，保留已有状态和停止原因。

我们只加了步数上限，真实运行时还有预算、checkpoint、重试和幂等。工具返回失败时，循环把错误对象交给模型，而不是把进程抛崩；是否重试属于工具层的决策，运行时只确保错误被结构化地送回去。这些会在第 3 篇和第 5 篇补齐。

## 任务完成和模型结束是两件事

模型说出最终文本，运行时只能记录“循环以 final answer 结束”。这句话是否正确，需要任务级断言来验证。比如用户问三晚住宿加三天餐补，模型回答“住宿 1950 元”也算完成，但没有回答总额。

因此状态机里 `completed` 表示执行协议走完，评测层再用答案关键词、引用、必需工具和禁止工具判断任务是否成功。线上也要区分“技术成功率”和“业务成功率”：前者看服务有没有报错，后者看用户问题有没有被正确解决。第 9 篇会把两者做成不同指标。

## 把循环画成一张可检查的图

一个最小但可恢复的执行过程可以写成下面的状态转移：

```text
NEW ──> MODEL_CALL ──> COMPLETED
              │
              └─ tool_calls ─> TOOL_EXECUTE ── tool_result ──> MODEL_CALL
```

每次 `MODEL_CALL` 前检查模型调用数；每次 `TOOL_EXECUTE` 前检查工具调用数；工具执行后立即把结果写回消息并累计步数。下一版运行时会在工具执行前加 checkpoint，那是断点恢复的关键，第 5 篇会专门做。

## 亲手改坏它

先把 `RunLimits(max_model_calls=8, max_tool_calls=1)` 传给 `AgentRuntime`，再运行同一段脚本。第一次工具调用完成后，第二次工具调用前会触发 `limit_exhausted`，状态里保留第一轮的检索结果，但没有最终回答。这个实验能帮你理解为什么“模型会调用工具”只是开始，预算和终止条件才是运行时责任。

再把第一个回合的工具名从 `kb.search` 改成不存在的 `hotel.book`。`ToolRegistry` 会返回 `UNKNOWN_TOOL`，模型下一轮仍然按脚本继续调用 `calc.expression`，所以最终还能结束。不要吞掉未知工具错误，否则模型和日志都不知道自己调错了工具。

## 设计评审会追问

**问：直接写个 while 循环调模型不就行了吗？**

答：原型可以。上线后要回答谁限制循环、谁执行工具、谁校验参数、工具超时后状态是什么、进程崩溃后从哪恢复、怎么计算成本、怎么把一次任务串成 trace。把这些职责放进运行时，模型适配器和工具才能独立替换、独立测试。

**问：模型返回了工具调用，但参数不对怎么办？**

答：工具注册表先按 JSON Schema 校验 required、类型、枚举和范围，校验失败返回 `INVALID_ARGUMENTS` 和字段路径，不进入业务 handler。模型可以在下一轮修正。这个校验层会在第 3、4 篇写出来。

**问：怎么判断是模型问题还是工具问题？**

答：看消息历史和任务断言。工具返回成功、参数正确、结果也正确，但最终答案错，先查模型；模型选择的工具或参数错，查工具描述、schema 和上下文；工具调用失败或超时，查工具层和下游。评测里的失败分类要能映射到这个判断。

**问：工具成功率和任务完成率有什么区别？**

答：工具成功率是调用成功数除以总调用数，反映接口可靠性；任务完成率是满足最终答案、引用、工具和权限约束的任务数除以总任务数，反映端到端效果。工具全成功但模型没用上证据，任务仍然失败。

下一篇把工具层补完整：参数校验、权限、重试和幂等。重点是一个看起来成功的重试，为什么可能给用户创建两张工单。

---

---

> 系列导航：[系列目录]({{< relref "/posts/enterprise-agent-course" >}}) · [上一篇：LLM 与 Agent 的区别]({{< relref "/posts/enterprise-agent-01-agent-foundations" >}}) · [下一篇：工具协议、重试与幂等]({{< relref "/posts/enterprise-agent-03-tools-protocol" >}})
