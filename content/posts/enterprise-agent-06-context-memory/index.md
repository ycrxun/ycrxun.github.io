---
title: "第 6 篇 · 上下文窗口是预算，记忆是一套取舍"
description: "用固定 token 预算的实验，看看长期约束、摘要、最近消息和检索证据该怎么排，哪里又会丢。"
slug: enterprise-agent-06-context-memory
date: 2026-12-30T20:22:00+08:00
draft: false
categories:
    - Programming
tags:
    - Agent
    - 上下文工程
    - 记忆
series:
    - 企业 Agent 工程实战
series_order: 6
aliases:
    - enterprise-agent-04-context-memory
---

上一篇把长任务的进度存进了 checkpoint，可模型每一轮看到的，是打包好的上下文。一个订酒店任务聊到第十轮，用户最早说的“预算不超过 8000 元、不要不可退款、必须用公司协议价”还在不在上下文里？每轮都把全部消息塞进去，迟早超窗口；只保留最近几条，最早的约束就会消失。

这一篇写一个能按预算打包上下文的 `MemoryState`，先复现“只留最近几条”的问题，再看怎么修。

## 先给 models.py 补一个 token 估算

上下文预算是按 token 算的。在 `agentlab/models.py` 顶部加 `import re`，文件末尾加：

```python
_TOKEN_RE = re.compile(r"[\u3400-\u9fff]|[A-Za-z0-9_]+|[^\s]")


def estimate_tokens(value):
    if value is None:
        return 0
    if not isinstance(value, str):
        value = json.dumps(value, ensure_ascii=False, separators=(",", ":"))
    return len(_TOKEN_RE.findall(value))
```

一个中文字符算一个 token，英文单词和标点各算一个。它不是真 tokenizer，但足够做预算实验。

## 写 MemoryState

新建 `agentlab/memory.py`。它分三块：`pinned` 放长期约束，`summary` 放历史摘要，`recent_turns` 放最近消息；`render` 按预算从新到旧回填最近消息。

```python
import re
from dataclasses import dataclass, field

from .models import estimate_tokens


_MARKERS = ("预算", "不要", "不能", "必须", "截止", "禁止", "优先", "上限")


def extract_constraints(text):
    clauses = [part.strip(" ，。；;,\n") for part in re.split(r"[。！？!?；;\n]", text)]
    return [clause for clause in clauses if clause and any(marker in clause for marker in _MARKERS)]


@dataclass
class MemoryState:
    pinned: list = field(default_factory=list)
    summary: str = ""
    recent_turns: list = field(default_factory=list)

    def observe_user(self, text):
        self.recent_turns.append({"role": "user", "content": text})
        for clause in extract_constraints(text):
            if clause not in self.pinned:
                self.pinned.append(clause)

    def observe_assistant(self, text):
        self.recent_turns.append({"role": "assistant", "content": text})

    def render(self, max_tokens, *, max_recent=8):
        blocks = []
        if self.pinned:
            blocks.append("长期约束：\n" + "\n".join(f"- {item}" for item in self.pinned))
        if self.summary:
            blocks.append("历史摘要：\n" + self.summary.strip())

        prefix = "\n\n".join(blocks)
        chosen = []
        for message in reversed(self.recent_turns[-max_recent:]):
            label = message.get("name") or message["role"]
            rendered = f"{label}: {message['content']}"
            trial = "\n\n".join(part for part in [prefix, "最近消息：\n" + "\n".join(reversed([rendered, *chosen]))] if part)
            if estimate_tokens(trial) > max_tokens:
                break
            chosen.append(rendered)

        parts = [part for part in [prefix] if part]
        if chosen:
            parts.append("最近消息：\n" + "\n".join(reversed(chosen)))
        return "\n\n".join(parts)
```

`extract_constraints` 只是按关键词抓句子的规则演示，能说明保留机制，离直接上线还差得远。生产上更可靠的做法，是让任务状态维护明确字段：预算数值、币种、是否可退款、协议价要求、截止时间，每个字段记录来源消息和更新时间。这里先用它演示取舍。

## 复现“只留最近几条会丢约束”

`main.py` 里模拟一段十轮订酒店对话，先看朴素窗口，再看预算打包：

```python
from agentlab.memory import MemoryState, extract_constraints

state = MemoryState()
state.observe_user("预算不超过 8000 元，不要不可退款，必须用公司协议价。")
state.observe_assistant("好的，先看可退改、支持协议价的酒店。")
for index in range(1, 6):
    state.observe_assistant(f"候选 {index}：价格 {790 + index} 元。")
state.observe_user("第六个候选怎么样？")

# 只留最近 4 条消息
recent = state.recent_turns[-4:]
naive = "\n".join(f"{turn['role']}: {turn['content']}" for turn in recent)

budgeted = state.render(max_tokens=190)

print("三条约束在朴素窗口里:", all(word in naive for word in ["8000", "不可退款", "协议价"]))
print("三条约束在预算包里:", all(word in budgeted for word in ["8000", "不可退款", "协议价"]))
print("预算包 token 估算:", __import__("agentlab.models", fromlist=["estimate_tokens"]).estimate_tokens(budgeted))
```

运行后第一行是 `False`，第二行是 `True`：朴素窗口里三条约束全丢；预算包把它们固定在 `pinned` 里，不受最近消息窗口影响。

## 上下文包由哪些部分组成

一个能工作的请求，通常会把稳定指令、当前任务、必须遵守的约束、历史摘要、最近交互、按需检索的证据和工具定义装进去，还得给输出留空间。模型看到的输入 token 加它可能生成的输出 token，必须落在有效窗口内。预留不够，长回答会被截断，工具调用 JSON 也可能半截。

指令要稳定且清楚，别每轮把临时状态混进 system prompt。稳定前缀有利于缓存，变化的任务、约束、证据放后面。工具结果是最容易挤爆窗口的部分。生产系统通常把完整文档放对象存储，上下文只放可引用的片段和句柄，模型需要更多细节时再读取。

## 四类记忆不要混在一起

工作记忆装的是当前任务的短期状态，比如已确认的日期、预算、选择的方案和待执行动作。它应该结构化、能校验、能恢复。

会话记忆只覆盖一次对话里的历史和摘要。摘要不是事实来源，关键数字和权限仍应引用原始工具结果或结构化槽位。

长期记忆要跨会话，写入就得有策略：谁允许写、保存多久、用户能否查看和删除、权限变化后是否失效。

组织知识属于语义记忆，不该塞进用户记忆。企业政策应放知识库，带 owner、版本、ACL 和生效时间。

## 约束用结构化槽位，摘要才交给模型

摘要适合放低精度信息，比如“已经比较六家可退改酒店，价格区间 795 到 970 元，尚未最终选择”。它帮模型恢复进展，不适合承载“预算 8000”这种精确约束。若摘要与槽位冲突，以原始约束或用户最新确认为准，并记录冲突，不能静默覆盖。

打包上下文时也要讲优先级。预算很紧，先保留 system 指令、当前任务和硬约束，再放最近状态和相关证据，历史寒暄最先丢。上面的 `render` 先固定约束和摘要，再从最新消息往前填，直到 token 到上限。

## 亲手改坏它

把 `render(max_tokens=190)` 改成 `render(max_tokens=120)` 再运行。渲染器会先保住约束和摘要，能放的最近消息更少，最后那条“第六个候选怎么样”可能被挤掉。一个更完整的打包器会把当前用户问题视为硬约束，摘要其次，最近历史最后。然后再试一次：往 `summary` 里写一句“用户已同意不可退款”，看预算包会变成什么样。正确做法是以结构化槽位和最新用户原话为准，同时在日志里标记摘要冲突。

## 设计评审会追问

问：上下文超长时先删什么？

答：先丢寒暄、重复证据和可重新获取的大段工具输出，再压缩历史摘要。system 规则、当前任务、硬约束和本轮必要证据不能静默丢。超出预算就该触发裁剪或拒绝流程，别赌模型会自动忽略噪声。

问：为什么不用无限上下文模型？

答：窗口再大，长上下文仍会增加延迟和费用，关键信息更容易被稀释，缓存和重放成本也高。窗口大只说明装得下，不替你决定该装什么。把精确状态放结构化槽位，把大材料放外部存储，按需取用更可控。

问：长期记忆怎么写，什么时候删？

答：只保存对后续任务有复用价值、且允许保存的信息。写前做类型和权限校验，记录来源、写入时间、过期时间和用户可控的删除机制。权限撤销或组织规则变化时，相关记忆要失效或重新过滤。

问：怎么测上下文压缩有没有损伤？

答：用带必须保留事实和答案引用的任务集，比较压缩前后的事实保留率、任务成功率、token、延迟和成本。测试集里要专门塞进旧约束、否定条件、数字和日期，它们比一般叙述更容易在摘要里丢。

下一篇让企业文档变成能进上下文的证据：解析、切分、关键词召回和向量召回。

---

> 系列导航：[系列目录]({{< relref "/posts/enterprise-agent-course" >}}) · [上一篇：规划与恢复]({{< relref "/posts/enterprise-agent-05-planning-recovery" >}}) · [下一篇：企业知识库检索]({{< relref "/posts/enterprise-agent-07-rag" >}})
