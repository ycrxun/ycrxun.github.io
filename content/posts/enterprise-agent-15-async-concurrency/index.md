---
title: "第 15 篇 · 并发、取消与限流：asyncio 管住工具"
description: "用 lab14 复习事件循环、Semaphore、超时取消和异常传播，并对照 Go 与 Java 的并发模型。"
slug: enterprise-agent-15-async-concurrency
date: 2026-12-30T20:04:00+08:00
draft: false
categories:
    - Programming
tags:
    - Agent
    - Python
    - asyncio
    - 并发
    - Go
    - Java
series:
    - 企业 Agent 工程实战
series_order: 15
aliases:
    - enterprise-agent-12a-async-concurrency
---

上一篇算过并行能省多少时间，可底下真正发出的工具调用还是串行的。想让它并发，绕不开语言运行时。Agent 一轮里可能同时查告警、日志和变更记录：三个只读工具各耗时 300 毫秒，串行是 900 毫秒，并发大约 300 毫秒。麻烦也跟着来。请求打得太密，会撞上限流；一个分支失败了，别的分支要不要停；调用已经超时，下游是不是真的停手？

下面用 asyncio 写三个小实验。

## 写 concurrency.py

新建 `agentlab/concurrency.py`：

```python
import asyncio
import time
from dataclasses import dataclass, field


@dataclass(frozen=True)
class ToolJob:
    name: str
    delay_s: float
    fail: bool = False


async def run_bounded_jobs(jobs, *, limit):
    semaphore = asyncio.Semaphore(limit)
    completed, failed, cancelled = [], [], []
    active = 0
    peak = 0

    async def one(job):
        nonlocal active, peak
        async with semaphore:
            active += 1
            peak = max(peak, active)
            try:
                await asyncio.sleep(job.delay_s)
                if job.fail:
                    raise RuntimeError(f"job failed: {job.name}")
                completed.append(job.name)
            except asyncio.CancelledError:
                cancelled.append(job.name)
                raise
            finally:
                active -= 1

    started = time.perf_counter()
    try:
        async with asyncio.TaskGroup() as group:
            for job in jobs:
                group.create_task(one(job))
    except* RuntimeError as errors:
        failed.extend(str(error).removeprefix("job failed: ") for error in errors.exceptions)
    return {
        "completed": completed, "failed": failed, "cancelled": cancelled,
        "peak_concurrency": peak, "elapsed_s": time.perf_counter() - started,
    }


async def timeout_experiment(*, timeout_s, work_s):
    events = {"cancelled": False, "finally_ran": False}

    async def work():
        try:
            await asyncio.sleep(work_s)
            return "completed"
        except asyncio.CancelledError:
            events["cancelled"] = True
            raise
        finally:
            events["finally_ran"] = True

    timed_out = False
    result = None
    try:
        async with asyncio.timeout(timeout_s):
            result = await work()
    except TimeoutError:
        timed_out = True
    return {"timed_out": timed_out, "result": result, **events}


async def gather_partial(jobs):
    async def one(job):
        await asyncio.sleep(job.delay_s)
        if job.fail:
            raise RuntimeError(job.name)
        return job.name

    results = await asyncio.gather(*(one(job) for job in jobs), return_exceptions=True)
    return [
        {"ok": True, "value": item} if isinstance(item, str)
        else {"ok": False, "error_type": type(item).__name__, "message": str(item)}
        for item in results
    ]
```

`run_bounded_jobs` 用 `Semaphore` 限并发，再用 `TaskGroup` 管住一组任务：其中一个失败，仍在跑的兄弟任务会被取消。`timeout_experiment` 靠 `asyncio.timeout` 真正取消协程，`finally` 照样执行。`gather_partial` 则用 `return_exceptions=True` 保留成功结果，把失败作为异常对象放回列表。

## 跑三个实验

`main.py` 里逐个看：

```python
import asyncio

from agentlab.concurrency import ToolJob, gather_partial, run_bounded_jobs, timeout_experiment


async def main():
    jobs = [ToolJob(f"job-{i}", 0.04) for i in range(6)]
    result = await run_bounded_jobs(jobs, limit=3)
    print("限流:", result["completed"], "峰值并发:", result["peak_concurrency"], "耗时:", round(result["elapsed_s"], 3))

    bad = [ToolJob("slow", 1.0), ToolJob("boom", 0.02, fail=True), ToolJob("fast", 0.03)]
    result = await run_bounded_jobs(bad, limit=3)
    print("失败取消:", result["completed"], result["failed"], result["cancelled"])

    print("超时:", await timeout_experiment(timeout_s=0.03, work_s=1.0))
    print("部分失败:", await gather_partial([ToolJob("fast", 0.01), ToolJob("boom", 0.01, fail=True)]))


asyncio.run(main())
```

第一组有 6 个 40 毫秒的任务，并发上限设为 3，实测峰值并发就是 3，总耗时接近两批。第二组里，`boom` 失败后 `slow` 被取消，`fast` 已经完成。超时实验约 31 毫秒返回，`timed_out=True`、`cancelled=True`、`finally_ran=True`。最后一项里，快任务的结果被保留，失败的任务作为异常对象返回。

## 并发模型怎么选

Python 这边，asyncio 适合高并发网络 IO。事件循环是单线程的，靠 `await` 让出控制权，`Semaphore` 限流，`TaskGroup` 管结构化并发。碰到 CPU 密集任务，用进程或线程池；阻塞 IO 用线程或异步库。Go 用 goroutine，channel 通信，`context` 传播取消，`errgroup` 做结构化并发和错误收集。Java 有线程池、`CompletableFuture` 和虚拟线程。语法各不相同，落到系统里要处理的边界却相似：并发上限、取消传播、异常归集。

工具调用这几条边界，得自己定义。并发上限按下游容量定，开大不一定是好事。超时和取消只说明调用方不等了，下游可能已经提交，所以写请求要配幂等键。一个分支失败后，其余分支取消还是继续，要看任务允许尽力而为，还是必须全部成功。

## 亲手改坏它

先把 `limit` 从 3 改成 1，6 个任务会退回串行。再把 `timeout_experiment` 的 `work` 里 `finally` 删掉，看取消时清理逻辑是不是也跟着丢了。还可以给 `run_bounded_jobs` 里的一个任务加很长的 `delay_s`，再把超时设短：`TaskGroup` 不会一直等它，外层 `asyncio.timeout` 或取消信号会取消这个任务。但取消抹不掉写请求已经发出的事实。

## 设计评审会追问

问：Semaphore 和限流是什么关系？

答：Semaphore 管的是本进程里同时执行多少个任务，相当于并发上限。限流通常还要算速率、租户配额和拒绝策略。两件事要配合：Semaphore 控并发，令牌桶控持续速率，入口再按租户分池。

问：TaskGroup 和 gather 怎么选？

答：TaskGroup 的结构化约束更强，一个任务失败会取消其余兄弟，适合必须全部成功、否则整体失败的场景。`gather(return_exceptions=True)` 则适合各做各的，最后统一看谁成了、谁挂了。

问：超时之后任务真的停了吗？

答：`asyncio.timeout` 会向协程注入取消，协程到下一个 `await` 点抛出 `CancelledError`。如果它卡在不可取消的同步调用里，就真的停不下来。写请求超时还可能已经提交，所以要有幂等和对账。

问：Python、Go、Java 的并发模型怎么对应？

答：可以拿 goroutine、channel、context、errgroup，以及 Java 的虚拟线程、CompletableFuture 来对照 asyncio。真正能对应的是限流、取消传播、异常归集和背压这些能力与边界，没法把某个框架的 API 逐字翻译过去。

下一篇把散落各篇的计算机基础收拢成可以单独回答的问题。

---

> 系列导航：[系列目录]({{< relref "/posts/enterprise-agent-course" >}}) · [上一篇：多 Agent 与长任务]({{< relref "/posts/enterprise-agent-14-multi-agent" >}}) · [下一篇：计算机基础]({{< relref "/posts/enterprise-agent-16-foundations" >}})
