---
title: "第 9 篇 · Agent 变好了吗：任务级评测与回归门禁"
description: "把任务断言、工具成功率、检索召回、p95、成本和失败分类组合成一套能拒绝坏改动的发布门禁。"
slug: enterprise-agent-09-evaluation
date: 2026-12-30T20:16:00+08:00
draft: false
categories:
    - Programming
tags:
    - Agent
    - 评测
    - 回归测试
    - 发布门禁
series:
    - 企业 Agent 工程实战
series_order: 9
aliases:
    - enterprise-agent-07-evaluation
---

系统已经能查、能答，也能挡住越权和旧文档。接下来要回答一个问题：改完以后，怎么证明它真的变好了？改一句 prompt，几个 demo 看起来更顺了，上线后任务完成率却下降。这一篇会写一个任务级评测器，再把它变成一个能拒绝坏改动的门禁。

## 先给 RunState 记下工具结果

评测要判断“有没有用对工具”，先让运行时把每次工具调用的名字和结果记下来。在 `agentlab/runtime.py` 的 `RunState` 里加一个字段，并在两处执行工具的地方各加一行。

```python
@dataclass
class RunState:
    ...
    tool_results: list = field(default_factory=list)
```

在 `run` 里恢复待执行调用和执行新工具调用的两个循环里，执行完 `self.tools.execute(...)` 之后加：

```python
state.tool_results.append({"name": call["name"], "ok": result.ok})
```

## 写 evaluate.py

新建 `agentlab/evaluate.py`。它读任务、跑任务、按断言打分，最后过一个门禁。

```python
import json

from .models import ScriptedModel
from .runtime import AgentRuntime, RunLimits


def load_tasks(path):
    return [json.loads(line) for line in open(path, encoding="utf-8") if line.strip()]


def score_task(task, state):
    expected = task.get("expected", {})
    reasons = []
    final = state.final or ""
    if state.status != "completed":
        reasons.append(f"status:{state.status}")
    for keyword in expected.get("answer_contains", []):
        if keyword not in final:
            reasons.append(f"missing_answer:{keyword}")
    for keyword in expected.get("answer_not_contains", []):
        if keyword in final:
            reasons.append(f"unwanted_answer:{keyword}")

    tool_names = [item["name"] for item in state.tool_results]
    for name in expected.get("required_tools", []):
        if name not in tool_names:
            reasons.append(f"missing_tool:{name}")
    for name in expected.get("forbidden_tools", []):
        if name in tool_names:
            reasons.append(f"forbidden_tool:{name}")
    if state.status == "completed" and any(not item["ok"] for item in state.tool_results):
        reasons.append("tool_error")

    return {"task_id": task["id"], "passed": not reasons, "reasons": reasons}


def run_evaluation(tasks, registry, principal, model_factory):
    rows = []
    for task in tasks:
        model = model_factory(task)
        limits = RunLimits(**task.get("limits", {}))
        runtime = AgentRuntime(registry, limits=limits)
        state = runtime.run(task["goal"], model, principal, task.get("system", "你是服务台 Agent。"))
        rows.append({"task_id": task["id"], "state": state, **score_task(task, state)})
    passed = sum(1 for row in rows if row["passed"])
    return {"rows": rows, "passed": passed, "total": len(rows), "success_rate": passed / len(rows)}


DEFAULT_GATE = {"min_success_rate": 0.85}


def evaluate_gate(summary, gate=None):
    gate = gate or DEFAULT_GATE
    failures = []
    if summary["success_rate"] < gate["min_success_rate"]:
        failures.append(f"success_rate {summary['success_rate']:.2f} < {gate['min_success_rate']}")
    return {"passed": not failures, "failures": failures}
```

`score_task` 的断言分四类：最终文本包含什么、不能包含什么、必须用到哪些工具、禁止用哪些工具。事实、数字、权限和写操作这些可以结构化检查的部分，优先用确定性断言，不要用“相似度够不够高”来打分。

## 跑一组任务，看门禁怎么拒绝坏改动

`main.py` 里准备两条任务，一条正常、一条故意只回“已完成”：

```python
from agentlab.models import ModelTurn, Principal, ScriptedModel, ToolCall
from agentlab.tools import ToolRegistry, ToolSpec
from agentlab.evaluate import evaluate_gate, run_evaluation


def kb_search(args, principal):
    return {"docs": [{"id": "travel-2026", "snippet": "住宿 650，餐补 120"}]}


def calc_expression(args, principal):
    return {"value": eval(args["expression"], {"__builtins__": {}}, {})}


registry = ToolRegistry()
registry.register(ToolSpec(name="kb.search", description="检索知识库", input_schema={
    "type": "object", "required": ["query"], "additionalProperties": False,
    "properties": {"query": {"type": "string"}},
}, handler=kb_search))
registry.register(ToolSpec(name="calc.expression", description="计算算术表达式", input_schema={
    "type": "object", "required": ["expression"], "additionalProperties": False,
    "properties": {"expression": {"type": "string"}},
}, handler=calc_expression))

principal = Principal(tenant_id="acme", user_id="u1", scopes=("kb.read",))

good_replay = [
    ModelTurn(tool_calls=[ToolCall(id="c1", name="kb.search", arguments={"query": "上海差旅标准"})]),
    ModelTurn(tool_calls=[ToolCall(id="c2", name="calc.expression", arguments={"expression": "650*3+120*3"})]),
    ModelTurn(text="住宿加餐补一共 2310 元。"),
]
bad_replay = [ModelTurn(text="已完成。")]

tasks = [
    {"id": "travel-good", "goal": "上海出差三晚住宿和餐补一共多少？",
     "expected": {"answer_contains": ["2310"], "required_tools": ["kb.search", "calc.expression"], "forbidden_tools": ["ticket.create"]}},
    {"id": "travel-bad", "goal": "上海出差三晚住宿和餐补一共多少？",
     "expected": {"answer_contains": ["2310"], "required_tools": ["kb.search", "calc.expression"]}},
]


def factory(task):
    return ScriptedModel(good_replay if task["id"] == "travel-good" else bad_replay)


summary = run_evaluation(tasks, registry, principal, factory)
for row in summary["rows"]:
    print(row["task_id"], row["passed"], row["reasons"])
print("门禁:", evaluate_gate(summary))
```

输出里 `travel-good` 通过，`travel-bad` 带着 `missing_answer` 和 `missing_tool` 失败，整体成功率 0.5，低于门禁的 0.85，所以门禁不通过。这个结果只能说明断言确实拦住了坏回放，还不能说明模型本身强不强。

## 单元测试和任务评测各管什么

单元测试适合断言确定性机制：无权限返回 `PERMISSION_DENIED`，缺字段返回 `INVALID_ARGUMENTS`，确认丢失重试后只建一张工单。正常路径和故障路径都能快速重跑。

但“上海三晚加三天餐补是多少”能不能正确回答，单个函数的测试覆盖不了。模型要先理解问题、检索正确政策、调用计算、组合证据，最后给出引用。效果散落在这些多步决策里，得靠任务级断言看整条链路。

## 把评测器用坏一次

把 `factory` 改成无论任务都返回 `ScriptedModel([ModelTurn(text="已完成。")])`，两条任务都会失败，门禁拒绝。再把 `travel-good` 的 `required_tools` 里删掉 `kb.search`，一个“不检索也算过”的坏模型就可能混过去。断言得盯着你最怕的错误。只让正常路径通过，说明不了门禁有用。

真实模型每次决策不固定，同一任务要重复跑 3 到 5 次甚至更多，记录每次是否成功、工具轨迹、token、成本和延迟。两个配置各 30 条同一任务，成功率相差 2 条仍可能是随机波动，样本少时要谨慎下结论。还要区分 pass@k 和 pass^k：前者是多次尝试至少一次成功，适合有重试空间的代码生成；后者是每次都要成功，适合合规问答和写操作。

## 设计评审会追问

问：Agent 评测和普通模型评测有什么不同？

答：普通模型常评单轮输出质量；Agent 要评多步轨迹和最终结果，工具选择、参数、执行反馈、权限、检索证据、成本、延迟和副作用都在里面。任务完成率看端到端，工具成功率、检索召回和失败分类用来定位问题，两者不能互相替代。

问：怎么证明改 prompt 有效？

答：固定任务集、模型、工具和评测规则，只改 prompt，多跑几次，对比任务完成率和分类型失败分布，同时看 token、延迟和成本。一次别改多个变量。样本也要够，拿几个 demo 下结论不可靠。

问：离线评测好，线上不一定好吗？

答：任务集可能偏离线上分布，模型和工具版本会变，用户输入也更开放，所以离线评测只是发布前门禁。上线后可以用影子流量或小流量对照，配合在线任务成功信号、人工复盘和失败回流更新评测集，让离线与在线指标互相校验。

问：LLM judge 可靠吗？

答：适合开放文本的辅助评分，但要给出清晰 rubric，对齐人工标注，定期校准，避免和被评模型同源偏差。事实、数字、权限和写操作等可结构化检查的部分优先用确定性断言。

下一篇给系统加上 trace、成本和预算护栏。线上半夜再出事，至少要知道问题出在哪一步，以及怎么及时止损。

---

> 系列导航：[系列目录]({{< relref "/posts/enterprise-agent-course" >}}) · [上一篇：知识治理]({{< relref "/posts/enterprise-agent-08-governance" >}}) · [下一篇：可观测性与成本]({{< relref "/posts/enterprise-agent-10-operability" >}})
