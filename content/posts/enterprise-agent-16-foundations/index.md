---
title: "第 16 篇 · 计算机基础在 Agent 系统里怎么被问到"
description: "把数据结构、操作系统、网络、数据库和性能并发放回 Agent 场景，整理 15 道基础问题的回答骨架。"
slug: enterprise-agent-16-foundations
date: 2026-12-30T20:02:00+08:00
draft: false
categories:
    - Programming
tags:
    - 计算机基础
    - 数据库
    - 并发
    - 性能
series:
    - 企业 Agent 工程实战
series_order: 16
aliases:
    - enterprise-agent-13-foundations
---

前面各篇留下不少为什么：重试为什么放大流量，幂等写入为什么靠数据库约束，租户查询的索引又该怎么建。这一篇把它们收拢成可以单独回答的问题，再动手做两个小实验：令牌桶和复合索引。

## 写 foundations.py

新建 `agentlab/foundations.py`：

```python
import sqlite3
import threading
import time


class TokenBucket:
    def __init__(self, capacity, refill_per_second, *, clock=None):
        self.capacity = float(capacity)
        self.refill_per_second = float(refill_per_second)
        self._clock = clock or time.monotonic
        self._tokens = float(capacity)
        self._last = self._clock()
        self._lock = threading.Lock()

    def allow(self, tokens=1.0):
        with self._lock:
            now = self._clock()
            elapsed = max(0.0, now - self._last)
            self._tokens = min(self.capacity, self._tokens + elapsed * self.refill_per_second)
            self._last = now
            if self._tokens >= tokens:
                self._tokens -= tokens
                return True
            return False


def sqlite_query_plan_demo(rows=5000):
    connection = sqlite3.connect(":memory:")
    connection.executescript(
        """
        CREATE TABLE tickets (
            ticket_id TEXT PRIMARY KEY,
            tenant_id TEXT NOT NULL,
            status TEXT NOT NULL,
            created_at INTEGER NOT NULL,
            title TEXT NOT NULL,
            payload TEXT NOT NULL
        );
        """
    )
    connection.executemany(
        "INSERT INTO tickets VALUES (?, ?, ?, ?, ?, ?)",
        [
            (f"T-{i:06d}", "acme" if i % 2 == 0 else "globex", "open" if i % 3 else "closed",
             1_760_000_000 + i, f"ticket {i}", "x" * 120)
            for i in range(rows)
        ],
    )
    query = "SELECT ticket_id, title FROM tickets WHERE tenant_id = ? AND status = ? ORDER BY created_at DESC LIMIT 20"
    before = [row[3] for row in connection.execute("EXPLAIN QUERY PLAN " + query, ("acme", "open"))]
    connection.execute("CREATE INDEX idx_tickets_tenant_status_created ON tickets(tenant_id, status, created_at)")
    connection.execute("ANALYZE")
    after = [row[3] for row in connection.execute("EXPLAIN QUERY PLAN " + query, ("acme", "open"))]
    connection.close()
    return {"before": before, "after": after}
```

令牌桶里，容量决定能吸收多大的突发，补速决定持续放行的速率。索引实验的查询固定用 `tenant_id` 和 `status` 过滤，再按 `created_at` 排序，所以 `(tenant_id, status, created_at)` 能让数据库沿索引定位并顺序读取。

## 跑两个实验

`main.py` 里用一个可控时钟让令牌桶的结果确定：

```python
from agentlab.foundations import TokenBucket, sqlite_query_plan_demo

now = [0.0]
bucket = TokenBucket(capacity=3, refill_per_second=2, clock=lambda: now[0])
print([bucket.allow() for _ in range(4)])   # 容量 3，前三个通过，第四个拒绝
now[0] = 0.5
print("0.5 秒后:", bucket.allow())          # 补了 1 个，通过

plan = sqlite_query_plan_demo()
print("建索引前:", plan["before"])
print("建索引后:", plan["after"])
```

第一行是 `[True, True, True, False]`：容量 3，突发四个只放三个。0.5 秒按每秒补 2 个补了 1 个，所以再放一个。建索引前查询计划是 `SCAN tickets` 加临时排序，建索引后变成 `SEARCH ... USING INDEX`，临时排序消失。

## 十五道基础问题的回答骨架

下面每道题，都要能说清它对应前面哪一篇的哪个机制。只背定义，评审时接不住追问。

1. BM25 要做文档长度归一化，是因为长文档包含的词项更多，只看词频会偏向长文档；归一化能压住这种偏差。
2. Top-K 在 k 远小于 N 时，用大小为 k 的最小堆；需要全序或 k 接近 N 时再排序。多路召回还要去重和融合。
3. 重试会雪崩，是因为下游变慢引发超时，客户端重试放大请求，更多请求又拖慢下游。对策包括退避、抖动、重试预算、熔断和限流。
4. 进程、线程、协程没有通用答案。CPU 密集用进程，阻塞 IO 可用线程，高并发网络 IO 可异步；还要看运行时和共享状态的复杂度。
5. 只靠数据库唯一 ID 不够。每次请求都生成新 ID，重复提交仍会插入两行；幂等键标识同一个业务动作，唯一约束才能让重复请求返回同一结果。
6. 先查再插挡不住并发：两个请求可能同时查不到，又同时插入。要保证只有一个成功，得靠数据库唯一约束或原子条件写入。
7. 复合索引先看等值过滤列和高选择性列，再看范围和排序列。最后要拿真实查询写 `EXPLAIN` 验证。
8. checkpoint 只写本地文件不够，因为磁盘或节点故障会把它弄丢，也没法跨实例恢复。生产需要复制或共享的持久存储，还要有版本和校验。
9. 超时后能不能重试，看操作是否幂等，也看错误语义。读通常可重试；写要看幂等键，还要看它是否可能已经提交。
10. SSE 断线后用事件序号或游标续传，重连时从最后确认的事件继续。写操作照样要有幂等键。
11. 均值会掩盖长尾失败和排队，可用户体验和超时都由尾部决定，所以 p95 比均值更值得盯。
12. HNSW 和 IVF 怎么选，看数据规模、内存、召回和更新频率。HNSW 查询快但内存高；IVF 需要训练和调 nprobe。
13. 分布式锁替代不了业务幂等。锁有租约和失效问题，真正防重复仍要靠唯一约束或原子状态迁移。
14. 定位 p95 高，先把 trace 拆成排队、模型、检索、工具和序列化耗时，看哪段尾巴长，再按版本和租户切片。
15. 向量索引要带过滤测试，是因为近似检索会先取候选或按图遍历，过滤后可能召回不足或延迟升高。权限、租户、时间条件下的召回和延迟，都要单独测。

## 设计评审会追问

问：令牌桶的容量和补速分别决定什么？

答：容量决定能吸收多强的瞬时突发，补速决定能长期承受多高的速率。两者一起影响排队：容量大，短时突发不用排队；补速低，持续过载时队列会越积越长。

问：复合索引列顺序怎么定？

答：等值过滤且选择性高的列放前面，范围和排序列放后面。顺序要匹配真实查询怎样过滤、怎样排序，最后拿 `EXPLAIN` 验证。列顺序得跟查询对得上，不能凭感觉。

问：这些基础问题为什么要落到 Agent 场景？

答：Agent 出故障，最后都要落到具体机制上：幂等落到数据库约束，p95 落到排队和连接池，沙箱落到进程和权限，租户查询落到索引。答题时能指出它落在哪一层，才算真懂；只复述定义没用。

下一篇练怎么把整套东西讲出去：项目介绍、白板、复盘和系统设计。

---

> 系列导航：[系列目录]({{< relref "/posts/enterprise-agent-course" >}}) · [上一篇：并发、取消与限流]({{< relref "/posts/enterprise-agent-15-async-concurrency" >}}) · [下一篇：项目复盘与技术评审]({{< relref "/posts/enterprise-agent-17-review-handbook" >}})
