---
title: "第 14 篇 · 多 Agent 与长任务：值得增加复杂度吗"
description: "用并行收益和 token 成本的估算实验，判断何时值得拆分多个 Agent，以及长任务为什么先要长期状态。"
slug: enterprise-agent-14-multi-agent
date: 2026-12-30T20:06:00+08:00
draft: false
categories:
    - Programming
tags:
    - Agent
    - 多 Agent
    - 上下文工程
    - 长任务
series:
    - 企业 Agent 工程实战
series_order: 14
aliases:
    - enterprise-agent-12-new-paradigms
---

项目跑起来以后，复杂度很容易越叠越高，理由却未必清楚。上下文工程、多智能体协作、长程任务这些词，常被拿来包装本来普通的工程问题。这个任务交给一个 Agent 配几件边界清楚的工具能不能做完？真要拆成多个角色，多出来的 token、延迟和交接损失又值不值？算过再决定，别拍脑袋。

这一篇写一个可行性计算器：输入你测到的每个分支耗时和 token，输出串行与并行的墙钟时间和 token 代价。

## 写 orchestration.py

新建 `agentlab/orchestration.py`：

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class Branch:
    name: str
    effort_ms: float
    tokens: int


def simulate(branches, *, max_workers=3, supervisor_overhead_ms=350.0,
             handoff_tokens_per_branch=300, integration_tokens=600, supervisor_tokens=500):
    if not branches:
        raise ValueError("at least one branch is required")
    single_wall = sum(branch.effort_ms for branch in branches)
    single_tokens = sum(branch.tokens for branch in branches) + integration_tokens

    ordered = sorted(branches, key=lambda item: -item.effort_ms)
    lanes = [0.0 for _ in range(max(1, max_workers))]
    for branch in ordered:
        lane = min(range(len(lanes)), key=lambda index: lanes[index])
        lanes[lane] += branch.effort_ms
    multi_wall = max(lanes) + supervisor_overhead_ms
    multi_tokens = (
        sum(branch.tokens for branch in branches)
        + handoff_tokens_per_branch * len(branches)
        + integration_tokens
        + supervisor_tokens
    )
    return {
        "single": {"wall_ms": single_wall, "tokens": single_tokens},
        "multi": {
            "wall_ms": round(multi_wall, 2), "tokens": int(multi_tokens),
            "max_workers": max_workers, "critical_lane_ms": round(max(lanes), 2),
        },
        "delta": {
            "wall_saved_ms": round(single_wall - multi_wall, 2),
            "wall_ratio": round(multi_wall / single_wall, 3) if single_wall else 1.0,
            "token_increase_ratio": round(multi_tokens / single_tokens, 3) if single_tokens else 1.0,
        },
    }
```

它用贪心把分支按耗时从大到小塞进最短的 lane，得到的是并行关键路径的上界，不能当成多 Agent 的实证结论。把它当规划计算器：拿测到的单分支工作量，先判断值不值得做 PoC。

## 跑三组数字

`main.py` 里比较三种情况：

```python
from agentlab.orchestration import Branch, simulate

three = [Branch("指标", 9000, 5000), Branch("日志", 9000, 4600), Branch("变更记录", 9000, 4500)]
one = [Branch("单调查", 9000, 5000)]
dependent = [Branch("先确认窗口再对比批次", 18000, 8000)]

for name, branches in [("三个独立分支", three), ("只有一个分支", one), ("两步有依赖", dependent)]:
    result = simulate(branches)
    print(name, "wall:", result["single"]["wall_ms"], "->", result["multi"]["wall_ms"],
          "| token 增加:", result["delta"]["token_increase_ratio"])
```

三个独立分支把 27000 毫秒压到约 9350 毫秒，代价是 token 增加。只有一个分支时，多 Agent 反而更慢，9000 变成 9350，多出来的是调度开销。两步有依赖时，只能合成一条 18000 毫秒的链；第二步要等第一步，worker 再多也帮不上忙。

## 什么时候拆分才有价值

最直观的收益来自独立并行。比如同时分析三个模块的影响面，或者在一次事件里同时查指标、日志和变更记录。各分支用不同工具、读不同数据，最后把结果汇总。并行缩短的是关键路径，总 token 通常还是会上升。

另一种情况是上下文隔离。某个分支要读大量日志或长文档，读完只返回结构化结论和引用，主 Agent 就不必把原始材料全装进上下文。这里子 Agent 就该像一个有界函数：输入明确，输出 schema 明确，失败可重试，预算独立。

还有权限隔离。高风险写操作交给只暴露特定工具、需要审批的执行角色，分析角色没有写权限。真正的安全边界要由服务端 scope 和工具注册表守住；角色提示词只能作补充，替代不了它们。

单 Agent 的默认优势也很实在：完整上下文共享，没有交接损耗，工具日志和 checkpoint 只有一条线，调试简单，成本也低。把它拆成“研究员、写作员、审核员”三个角色，常见结果是三个提示词轮流复述同一份材料。最后质量还是取决于证据和工具，跟角色叫什么名字关系不大。

## 亲手改坏它

先把 `max_workers` 从 3 改成 1，再跑三个独立分支。wall 会回到串行水平，算上调度开销甚至更慢。然后把 `handoff_tokens_per_branch` 调到 2000，看 token 代价如何吃掉并行省下的时间。最后故意把有依赖的两步当成两个独立分支交给 `simulate`：它照样报出并行收益，因为依赖没被建模。这就是为什么依赖关系要自己放进 DAG，worker 数管不了这件事。

## 设计评审会追问

问：什么时候用多 Agent，什么时候不用？

答：先找独立并行、上下文隔离或权限隔离带来的明确收益，再拿测到的分支耗时和 token 算并行上界与代价。单 Agent 配上边界清楚的工具就能做完的任务，拆角色多半只多出交接和 token。

问：多 Agent 的交接怎么做？

答：把子任务当成有界函数，输入、输出 schema、预算和失败语义都写清楚，结果以结构化形式返回。主 Agent 只消费结论和引用，不搬运原始大材料。交接过程要能重试、能恢复，别让几个 Agent 靠自然语言互相猜。

问：长任务和多 Agent 是什么关系？

答：长任务首先需要长期状态和断点恢复。多 Agent 只是可选的并行或隔离手段，不是长任务的必然解。把长任务分给多个角色，交接和一致性成本会更高。

问：怎么评估多 Agent 是否值得？

答：同一任务集上跑单 Agent 和多 Agent，比较任务成功率、墙钟时间、token、成本和失败分类。判断依据是并行收益能不能盖过交接和 token 代价，角色数量本身说明不了什么。

下一篇回到语言运行时本身：用 asyncio 把工具调用真正并发起来，并处理限流、超时和取消。

---

> 系列导航：[系列目录]({{< relref "/posts/enterprise-agent-course" >}}) · [上一篇：综合项目]({{< relref "/posts/enterprise-agent-13-capstone" >}}) · [下一篇：并发、取消与限流]({{< relref "/posts/enterprise-agent-15-async-concurrency" >}})
