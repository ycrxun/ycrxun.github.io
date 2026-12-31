---
title: "计算机基础在 Agent 系统里怎么被问到"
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

前面各篇散落着不少“为什么”：为什么重试会放大流量，为什么幂等写入靠数据库约束，租户查询索引怎么建。这一篇把它们收拢成可以单独回答的问题，并写两个小实验：令牌桶和复合索引。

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

令牌桶容量管突发，补速管持续速率。索引实验里，查询固定过滤 `tenant_id` 和 `status`、再按 `created_at` 排序，所以 `(tenant_id, status, created_at)` 能让数据库沿索引定位并顺序读取。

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

下面这些问题每一条都要能落到前面某篇的一个具体位置，而不是背定义。

1. **为什么 BM25 需要文档长度归一化？** 长文档包含更多词项，单纯词频会偏向长文档；归一化抑制这种偏差。
2. **Top-K 用堆还是全排序？** k 远小于 N 时用大小为 k 的最小堆；需要全序或 k 接近 N 时排序，多路召回还要去重和融合。
3. **为什么重试会导致雪崩？** 下游变慢引发超时，客户端重试放大请求，重试又拖慢下游；要有退避、抖动、重试预算、熔断和限流。
4. **进程、线程、协程怎么选？** CPU 密集用进程，阻塞 IO 可用线程，高并发网络 IO 可异步；看运行时和共享状态复杂度。
5. **为什么需要幂等键而不是只靠数据库唯一 ID？** 每次请求生成新 ID，重复提交仍会插入两行；幂等键表示同一业务动作，唯一约束才能让重复请求返回同一结果。
6. **先查再插为什么不够？** 两个并发请求可能同时查不到再同时插入；数据库唯一约束或原子条件写入才能保证只有一个成功。
7. **复合索引怎么设计？** 先看等值过滤列和高选择性列，再看范围、排序列，结合真实查询写 `EXPLAIN`。
8. **checkpoint 为什么不能只写本地文件？** 单机文件会因磁盘或节点故障丢失，不能跨实例恢复；生产需要复制或共享持久存储、版本和校验。
9. **超时后怎么判断能否重试？** 看操作是否幂等和错误语义；读通常可重试，写要看幂等键和是否可能已提交。
10. **SSE 断线后怎么办？** 用事件序号或游标续传，重连时从最后确认事件继续；写操作要有幂等键。
11. **为什么 p95 比均值重要？** 长尾失败和排队会被均值掩盖，用户体验和超时由尾部决定。
12. **HNSW 和 IVF 怎么选？** 看数据规模、内存、召回和更新频率；HNSW 查询快但内存高，IVF 需要训练和调 nprobe。
13. **分布式锁能解决幂等吗？** 不能替代业务幂等。锁有租约和失效问题，真正防重复仍需唯一约束或原子状态迁移。
14. **怎么定位 p95 高？** 先把 trace 拆成排队、模型、检索、工具和序列化耗时，看哪段尾部长，再按版本和租户切片。
15. **为什么向量索引要带过滤测试？** 近似检索先取候选或按图遍历，过滤后可能召回不足或延迟升高，权限、租户、时间条件下的召回和延迟要单独测。

## 设计评审会追问

**问：令牌桶的容量和补速分别决定什么？**

答：容量决定能吸收多强的瞬时突发，补速决定持续能扛多高的速率。两者一起决定排队体验：容量大，短突发不排队；补速低，持续过载时队列会涨。

**问：复合索引列顺序怎么定？**

答：先放等值过滤且选择性高的列，再放范围或排序列。顺序必须匹配真实查询的过滤和排序方式，用 `EXPLAIN` 验证，不能凭感觉。

**问：这些基础问题为什么要落到 Agent 场景？**

答：因为 Agent 的故障最后都落到具体的系统机制：幂等落到数据库约束，p95 落到排队和连接池，沙箱落到进程和权限，租户查询落到索引。能说出“它落在哪一层”，比背定义更有用。

下一篇练怎么把整套东西讲出去：项目介绍、白板、复盘和系统设计。

---

> 系列导航：[系列目录]({{< relref "/posts/enterprise-agent-course" >}}) · [上一篇：并发、取消与限流]({{< relref "/posts/enterprise-agent-15-async-concurrency" >}}) · [下一篇：项目复盘与技术评审]({{< relref "/posts/enterprise-agent-17-review-handbook" >}})
