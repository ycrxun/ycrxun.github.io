---
title: "ToB 落地：多租户、私有化和发布"
description: "把租户隔离落到数据路径、缓存、幂等键和发布流程，讨论 Agent 产品的私有化交付与灰度回滚。"
slug: enterprise-agent-12-enterprise-delivery
date: 2026-12-30T20:10:00+08:00
draft: false
categories:
    - Programming
tags:
    - Agent
    - 多租户
    - 私有化
    - ToB
series:
    - 企业 Agent 工程实战
series_order: 12
aliases:
    - enterprise-agent-10-enterprise-delivery
---

单机跑通之后，接入第二家公司，很多假设就不成立了。演示环境只有一家公司，所有用户共享一份知识库和一套工具；接入第二家企业后，租户数据不能串、每家有自己的权限，部署还可能在客户内网。这一篇把租户隔离落到代码里，再讲私有化和发布。

## 给 Principal 补上租户和组

第 3 篇的 `Principal` 只有 `tenant_id`、`user_id`、`scopes`。现在加一个 `groups`，因为知识库的 ACL 是按组判的。在 `agentlab/models.py` 里改成：

```python
@dataclass
class Principal:
    tenant_id: str
    user_id: str
    scopes: tuple = ()
    groups: tuple = ()
```

## 租户隔离要落到每个数据路径

`tickets.py` 的 `create` 和幂等表都已经带 `tenant_id`，第 3 篇验证过同一个幂等键在 acme 和 globex 各建一张。现在验证读取也隔离。给 `TicketService` 补一个 `get`：

```python
    def get(self, tenant_id, ticket_id):
        with self._lock:
            ticket = self._tickets.get(ticket_id)
            if ticket is None or ticket["tenant_id"] != tenant_id:
                raise ToolError("TICKET_NOT_FOUND", "当前租户中不存在该工单")
            return deepcopy(ticket)
```

“工单不存在”和“存在但属于别的租户”返回同一个错误，避免泄露其他租户有没有这张工单。

## 跑跨租户场景

`main.py` 里建两个租户的工单，再互相读：

```python
from agentlab.models import Principal
from agentlab.tools import ToolError
from agentlab.tickets import TicketService

tickets = TicketService()
a = tickets.create("acme", "VPN 连不上", "TUN-17", "P2", "vpn-followup")
g = tickets.create("globex", "VPN offline", "London gateway", "P2", "vpn-followup")
print("两个租户各一张:", tickets.count(), a["ticket_id"], g["ticket_id"])

for tenant, ticket_id in [("acme", a["ticket_id"]), ("globex", a["ticket_id"]), ("acme", g["ticket_id"])]:
    try:
        tickets.get(tenant, ticket_id)
        print(tenant, ticket_id, "读到")
    except ToolError as exc:
        print(tenant, ticket_id, exc.code)
```

输出是：两个租户各一张、工单数 2；acme 读自己的能读到，globex 读 acme 的返回 `TICKET_NOT_FOUND`，acme 读 globex 的同样返回 `TICKET_NOT_FOUND`。

## 隔离模型和发布流程

隔离模型通常分三档：池化共享数据库、桥接共享基础设施但租户独立 schema 或实例、完全独立 silo。池化成本低、运维简单，但需要非常严格的查询隔离和噪声邻居控制；桥接适合中大型客户；silo 适合强合规或专属部署。产品早期多在池化上做逻辑隔离，合同和合规要求推动向桥接或 silo 演进，架构要允许迁移。跨租户测试要覆盖读、写、缓存、幂等、搜索、导出、日志和后台任务，隔离不是只在 API 加一个 if。

私有化把模型、数据库、对象存储、向量索引、消息队列、可观测组件和 Agent 服务放进客户控制的环境。它改变了升级、故障排查、容量规划和合规边界，并不会自动让系统更安全。模型选择要分层：合规要求数据不出域时用客户私有推理服务或本地模型；需要强规划时，可以在获得批准的脱敏输入上调用外部模型，或混合路由。交付制品应可重复构建：容器镜像固定 digest，依赖锁定，数据库迁移版本化，配置和密钥分离。

发布要能灰度和回滚。模型、提示词、工具 schema、检索参数、切分策略和索引版本都应该像代码一样版本化。发布流程先过离线评测门禁，再按内部租户或低风险流量灰度，观察任务成功率、工具错误、p95、成本、人工接管和投诉。数据库迁移采用先兼容后切换，索引重建用别名切换，出错切回。

## 亲手改坏它

把 `TicketService.get` 里 `ticket["tenant_id"] != tenant_id` 的判断删掉，再让 globex 读 acme 的工单，观察数据怎么串过去。再把幂等表的 key 从 `(tenant_id, idempotency_key)` 改成只含 `idempotency_key`，两个租户用同一个键建单，第二个租户会命中第一个的缓存——这正是“隔离要检查缓存”的原因。

## 设计评审会追问

**问：多租户怎么保证数据不串？**

答：认证后显式传 principal，查询在数据库和检索层强制带租户条件，表和索引以租户维度设计，缓存、幂等键、队列、对象存储和日志都带租户；关键数据用 RLS 或独立库做第二层，跨租户测试覆盖读、写、缓存和后台任务。

**问：私有化部署和 SaaS 最大的区别？**

答：私有化把模型、存储、升级和运维放到客户环境，升级节奏、模型能力、容量、可观测和合规边界都更受客户约束。产品要可重复构建和部署、模型可替换、配置迁移可回滚、诊断数据受控，且每版本都能跑同一评测门禁。

**问：Agent 产品怎么灰度发布？**

答：模型、提示词、工具和索引版本化，离线门禁通过后按租户或流量灰度，用同分布下的任务成功率、工具错误、p95、成本和安全指标比较，异常自动回滚或暂停；数据库迁移要兼容旧 checkpoint 和客户端。

**问：怎么防止大租户占满资源？**

答：入口限流和并发配额按租户分池，队列有优先级和上限，模型和工具调用设超时与预算，沙箱有资源限制，指标按租户观测；必要时把大客户迁到独立实例，避免噪声邻居。

下一篇把所有零件装回一个系统，做成一个可演示、可复盘的项目。

---

> 系列导航：[系列目录]({{< relref "/posts/enterprise-agent-course" >}}) · [上一篇：代码执行安全]({{< relref "/posts/enterprise-agent-11-sandbox-security" >}}) · [下一篇：综合项目]({{< relref "/posts/enterprise-agent-13-capstone" >}})
