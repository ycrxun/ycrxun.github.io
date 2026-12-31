---
title: "并发、取消与限流：用 asyncio 管住 Agent 的工具调用"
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

上一盘算并行收益时，底层的工具调用是串行的。要让这些调用真正并发起来，得回到语言运行时。Agent 一轮里可能同时查询告警、日志和变更记录。三个只读工具各耗时 300 毫秒，串行要 900 毫秒，并发只需约 300 毫秒。并发也带来新问题：同时打太多请求会触发限流；一个分支失败后其他分支是否继续；超时如何真正停止下游；取消时已经发出的写请求会不会丢结果。`asyncio` 能解决一部分，边界仍要自己设计。

`lab14` 用四个小实验观察这些行为。6 个 40 毫秒的模拟工具在并发上限 3 时全部完成，峰值并发为 3，总耗时约 82 毫秒，接近两批。`TaskGroup` 中一个任务在 20 毫秒失败后，仍在运行的兄弟任务被取消。`asyncio.timeout(0.03)` 等待 1 秒的任务，约 31 毫秒后超时，协程收到取消并执行 `finally`。`gather(..., return_exceptions=True)` 则保留快任务和慢任务的结果，把失败作为异常对象放回结果列表。

## 事件循环先把阻塞问题说清

`asyncio` 在单个线程里运行事件循环。协程遇到 `await`，如果等待对象尚未完成，就把控制权交回循环，循环去推进其他就绪任务。一个协程不会被操作系统随时抢占；它只在 `await`、调度点等位置切换。

协程函数调用后得到 coroutine 对象，单独写 `foo()` 并不会执行它，必须被 `await`，或者包装成 Task 交给事件循环。`asyncio.create_task` 立即安排调度，`TaskGroup` 负责创建和管理一组 Task 的生命周期；`asyncio.run` 启动事件循环直到根协程结束。

事件循环适合网络 IO、模型 API、HTTP 工具和可异步的数据库驱动。CPU 密集计算、阻塞式 SDK、`time.sleep`、同步文件大读取会占住线程，让所有协程都停住。CPU 工作放进程池，阻塞 IO 用 `asyncio.to_thread` 或专用 executor；数据库和 HTTP 客户端优先使用原生异步库并配置连接池。把 `requests.get` 塞进协程不会自动变成并发。

## Semaphore 限制的是同时在途数量

`asyncio.Semaphore(n)` 保存一个计数，`async with semaphore:` 进入时获取，离开时释放。任务太多时，后续任务停在获取处等待，不会一起发到模型或下游工具。

下面是一个最小工具调度骨架：

```python
import asyncio


async def run_tool_calls(calls, *, max_inflight: int, timeout_s: float):
    semaphore = asyncio.Semaphore(max_inflight)

    async def run_one(call):
        async with semaphore:
            try:
                async with asyncio.timeout(timeout_s):
                    return await call()
            except TimeoutError:
                # 转成业务可识别的工具错误；是否可重试由错误分类决定。
                return {"ok": False, "code": "TOOL_TIMEOUT"}

    async with asyncio.TaskGroup() as group:
        tasks = [group.create_task(run_one(call)) for call in calls]
    return [task.result() for task in tasks]
```

并发上限要按资源分别设：模型供应商 QPS 和 token 速率、向量库连接、工单下游并发、沙箱 worker 数。同一组工具调用可能受不同瓶颈限制，可以在不同层用多个 Semaphore 或令牌桶。Semaphore 本身只控制同时在途数，不控制每秒速率；令牌桶负责突发和补速，二者经常一起用。

还要区分“排队中”和“执行中”的超时。上面的超时在获取 Semaphore 之后开始，表示工具执行超时，不包含排队。如果用户端到端 SLA 是 5 秒，排队也要有预算，可以在获取前后分别计时，或用外层 `asyncio.timeout` 包住整段。排队没有上限时，队列会越来越长，后面的任务虽然没执行，用户早已放弃。生产上要给队列长度和排队时间设上限，满了就快速拒绝或降级。

## 取消是协作式的，不是杀线程

调用 `task.cancel()` 或 `asyncio.timeout` 到期时，事件循环会在任务下一次挂起点抛出 `asyncio.CancelledError`。它继承自 `BaseException`，不会被普通的 `except Exception` 捕获。协程如果正在等待一个支持取消的异步 IO，通常会中断；如果正在做纯同步循环，取消要等它回到事件循环才有机会生效。

`asyncio.timeout` 是推荐的超时写法，它使用取消实现等待上限，并在退出时把 `CancelledError` 转成 `TimeoutError`。外层捕获 `TimeoutError` 看起来是普通异常，内层仍应处理资源清理：

```python
async def fetch_with_cleanup(client, request_id):
    try:
        return await client.fetch(request_id)
    except asyncio.CancelledError:
        await client.mark_abandoned(request_id)  # 只做必须且可取消的清理
        raise
    finally:
        await client.close_scope(request_id)
```

捕获 `CancelledError` 后要重新抛出，不能吞掉。清理代码如果还要等待网络，自己也可能再次被取消；可以用短超时或受控清理任务。`asyncio.shield` 能保护某个内部任务不被外层直接取消，但调用方仍可能超时返回，后台任务继续跑会消耗资源，只适合“必须完成且可追踪”的短动作，不适合用来掩盖超时问题。

取消到达的时机很关键。如果写请求已经到达服务端并提交，本地取消或超时只表示调用方停止等待，不表示副作用没有发生。此时重试必须带稳定幂等键，或先按操作 ID 查询状态。不要把“协程被取消”直接翻译成“下游一定没执行”。

## 异常传播：TaskGroup 与 gather 的选择

`asyncio.TaskGroup` 采用结构化并发：进入 `async with` 后创建的任务都属于这个组，退出代码块前必须全部结束。一个子任务抛出未被处理的异常时，TaskGroup 会取消仍在运行的兄弟任务，等它们清理完成，再抛出 `ExceptionGroup`。

```python
try:
    async with asyncio.TaskGroup() as group:
        a = group.create_task(query_metrics())
        b = group.create_task(query_logs())
        c = group.create_task(propose_change())
except* RuntimeError as errors:
    report("one branch failed", [str(error) for error in errors.exceptions])
```

这适合“所有分支都必须成功，才能进入下一步”的组合。例如分析结果必须同时包含指标和日志；一个分支挂了，继续等其余分支没有意义。`ExceptionGroup` 能保留多个异常，Python 3.11+ 用 `except*` 分类型处理。

`asyncio.gather` 更早、更灵活。默认情况下，任一 awaitable 抛异常，`gather` 会把该异常传给等待者，但其他已提交任务通常仍在后台运行；它不是自动取消组。传 `return_exceptions=True` 时，异常作为返回值留在列表里，其他任务正常完成，适合“部分结果可用”的只读聚合。

```python
results = await asyncio.gather(
    query_metrics(),
    query_logs(),
    return_exceptions=True,
)
metrics, logs = results
```

Agent 工具编排按业务语义选择。答案缺一份证据就不能生成时用 TaskGroup，或自己管理任务并在失败时取消；多个查询允许部分失败时用 gather 返回异常，再把缺失项告诉模型或用户。无论哪种方式，都要限制并发、设置超时并在根协程退出时回收所有任务，避免留下无人等待的后台 Task。

异常进入模型前最好转成稳定错误结构：错误码、是否可重试、简短消息和 trace ID。`ExceptionGroup`、超时和取消在模型看来太底层，运行时负责翻译，同时保留原始异常给日志和排障。

## Agent 里哪些调用能并发

独立只读工具最适合并发：告警、日志、变更记录、知识检索互不依赖，可以同时发起。有依赖关系的步骤不必并发：先查灰度批次，才知道要比较哪个版本；先确认用户权限，才知道能不能查询敏感数据。把有依赖的调用硬拆并发，只会得到更复杂的错误处理。

并行结果还要控制顺序和证据 ID。两个检索返回片段时，按固定工具顺序合并，给每条证据保留来源；不要让完成更快的任务改变上下文顺序，导致评测不可复现。流式输出也一样：模型 token、工具进度和审批事件要按事件 ID 归并，不能靠到达顺序猜因果。

写操作通常不适合未经确认地并发。可以并行准备草稿、查询关联工单、校验字段，最终只发一个写请求；写请求自身用幂等键、超时上游和状态查询。重试由统一的重试器或下游幂等层负责，避免每个分支各自重试放大流量。

限流还要和上游预算联动。6 个工具各可能重试 3 次，真实峰值可能是 18 次请求；在 Semaphore 内部重试时仍占同一个并发名额，比每次重试重新抢名额更可控。总超时要覆盖排队、执行、退避和重试，预算不足时提前停止，不把最后一个重试发出去再发现已经超 SLA。

## 对照 Go：goroutine、channel 与 context

Go 的并发单位是 goroutine，由运行时调度到系统线程，适合写阻塞风格代码。通道用于 goroutine 间传值和同步，带缓冲通道可以作为计数信号量：容量为 3 时，发送三个 token 后，第四个 goroutine 在发送处等待；完成一个任务取走一个 token，才允许下一个开始。

更常用的是 `golang.org/x/sync/semaphore` 的 `Acquire/Release` 和 `errgroup.Group`。`errgroup.WithContext` 在第一个任务返回非 nil 错误时取消派生 context，其他任务通过检查 `ctx.Done()` 协作退出，`Wait` 返回该错误。它和 Python `TaskGroup` 的目标接近：一个有界、可取消、能传播错误的任务组。

超时通过 `context.WithTimeout` 创建派生上下文，传给 HTTP、数据库和工具函数。取消是协作式的：函数需要尊重 `ctx.Done()`，把 context 继续往下传；只创建 context 不传给下游，不会自动停止工作。`select` 可以同时等待结果、错误、超时和取消信号；`time.After` 放循环里可能积累计时器，循环场景要复用或取消 timer。

## 对照 Java：线程池、CompletableFuture 与虚拟线程

传统 Java 用 `ExecutorService` 管理线程池，`Semaphore` 控制许可，`Future.get(timeout, unit)` 或 `CompletableFuture.orTimeout` 做超时，`cancel(true)` 尝试中断任务。Java 的取消同样依赖任务响应中断，阻塞代码如果不响应 interrupt，取消不会立刻停止。线程池大小要按 IO 和 CPU 分开，不能把模型 HTTP 调用都堵在固定小池里，也不能无上限创建线程。

`CompletableFuture` 适合组合异步结果，`allOf` 等待全部完成，`handle`、`exceptionally`、`whenComplete` 处理异常和恢复。需要注意默认用哪个 Executor，公共 `ForkJoinPool.commonPool` 并不适合承载大量阻塞 IO；超时、异常和取消也要显式处理，否则一个 future 失败，其他 future 不会自动全部停止。

Java 21 起虚拟线程正式可用，同步阻塞风格代码也能以较低线程成本运行大量任务，适合 IO 密集型工具调用。虚拟线程仍需要超时、限流、连接池和结构化取消，不会自动解决下游过载。结构化并发 `StructuredTaskScope` 在不同 JDK 版本中处于预览或持续演进阶段，使用前要确认版本和 API；其目标与 Python `TaskGroup`、Go `errgroup` 相似：作用域内的子任务同生共死，结果或异常在作用域退出时统一收集。

三者可以这样对照：

| 关注点 | Python asyncio | Go | Java |
| --- | --- | --- | --- |
| 并发执行单元 | Task/协程 | goroutine | 线程/虚拟线程、任务 |
| 并发上限 | `asyncio.Semaphore` | 带缓冲 channel、`x/sync/semaphore` | `Semaphore`、线程池大小 |
| 超时 | `asyncio.timeout` | `context.WithTimeout` | Future/CompletableFuture 超时、作用域超时 |
| 取消 | `Task.cancel()`、`CancelledError` | `context.CancelFunc`、`ctx.Done()` | `Future.cancel(true)`、中断、作用域取消 |
| 任务组错误传播 | `TaskGroup`/`ExceptionGroup` | `errgroup.WithContext` | `CompletableFuture` 组合、结构化任务作用域 |
| 部分失败聚合 | `gather(return_exceptions=True)` | `errgroup` 加结果通道/单独收集 | 逐个 `Future` 或自定义作用域处理 |

共同点比 API 名称重要：并发需要一个作用域和上限；取消需要向下传递并完成清理；异常要按业务决定“全体失败”还是“保留部分结果”；超时只是调用方停止等待，副作用一致性仍靠幂等和对账。

## 用 lab14 观察边界

运行 `python3 labs/run_lab.py lab14`，会看到四个结果。

第一组六个 40 毫秒工具、并发上限 3，`peak_concurrency` 为 3，完成 6 个，总耗时约 82 毫秒。把上限改成 1，耗时会接近 240 毫秒；改成 6，理论接近 40 毫秒，但真实系统还要看下游限流和连接池。

第二组 `TaskGroup` 中 `bad-call` 很快失败，仍在运行的 `slow-read` 收到取消；等待 Semaphore 的任务可能在调度边界短暂拿到名额后被取消，所以取消日志不一定只出现一个名字。这里更该关注的是：失败被传播、兄弟任务被取消、组在全部清理后退出，而不是死记输出顺序。

第三组 `asyncio.timeout` 证明超时不是返回一个假值后什么都不做，它通过取消打断等待，并让 `finally` 得到执行。第四组 `gather(return_exceptions=True)` 保留 fast 和 slow 的结果，把 bad 的 `RuntimeError` 留在结果列表。把 `return_exceptions` 去掉，再观察调用者会收到哪一个异常、其他任务是否继续完成。

## 设计评审会追问

**问：asyncio 为什么能并发，多个协程会不会同时改同一个变量？**

答：单线程事件循环在 await 点切换任务，同一时刻只有一个协程在运行普通 Python 代码，所以不是多核并行。两个协程可能交错执行共享状态，例如先读后等待再写会覆盖；需要避免共享可变状态，或用锁、队列、单写者管理。CPU 密集和多核并行用多进程。

**问：Semaphore 和令牌桶有什么区别？**

答：Semaphore 限制同时在途数量，控制并发和资源占用；令牌桶按容量和补速控制请求速率，允许一定突发。下游既可能限并发也限 QPS，Agent 调度常同时需要两者；超时还要覆盖排队和执行。

**问：TaskGroup 和 gather 怎么选？**

答：所有分支都必须成功，任一失败应取消其他分支时用 TaskGroup；允许部分结果、需要逐个处理异常时用 gather(return_exceptions=True) 或自己管理任务。gather 默认不会自动取消所有其他任务，TaskGroup 抛出 ExceptionGroup，要处理异常组。

**问：工具超时后可以直接重试吗？**

答：读工具通常可以有限重试；写工具要看幂等键和服务端语义。超时或取消只说明调用方不再等待，下游可能已经提交。必须先确认幂等或查询操作状态，重试还要受总超时、退避和并发预算约束。

---

> 系列导航：[系列目录]({{< relref "/posts/enterprise-agent-course" >}}) · [上一篇：多 Agent 与长任务]({{< relref "/posts/enterprise-agent-14-multi-agent" >}}) · [下一篇：计算机基础]({{< relref "/posts/enterprise-agent-16-foundations" >}})
