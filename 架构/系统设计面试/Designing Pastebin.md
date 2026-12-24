---
title: Designing Pastebin
source: Designing Pastebin.docx
tags:
  - 架构
  - 系统设计
  - 面试
  - 复习笔记
date: 2026-09-22
type: review-note
status: 已精读
rating: ★★★★☆
source_chars: 11261
---

# Designing Pastebin

> [!abstract] 全文主线
> 设计一个 Pastebin 类服务：用户写入一段纯文本，系统返回**随机生成的 URL** 供访问。
> 同类的服务：pastebin.com、controlc.com、hastebin.com、privatebin.net。难度：**Easy**。
>
> 三条设计主线：
> 1. **读写比 5:1 的读多写少系统** → 缓存与读路径是重点
> 2. **元数据与内容分离存储** → 关系型/NoSQL 存元数据，对象存储（S3）存正文，两者可独立扩容
> 3. **唯一 key 的生成与冲突处理** → 随机串重试 vs 独立的 Key Generation Service（KGS）

> [!tip] 与短链服务的异同（原文明确点出）
> Pastebin 与 [[Designing a URL Shortening service like TinyURL]] **共享一部分需求**，但有**额外的设计考量**。
> 本文第 9–12 节（清理、分区复制、缓存与负载均衡、安全与权限）原文直接写"Please see Designing a URL Shortening service"，**本笔记不再重复**，复习时请接续看那一篇。

---

## 1. What is Pastebin?

> [!note] 定义
> 让用户通过网络（通常是互联网）**存储纯文本或图片**，并生成**唯一 URL** 来访问上传的数据。
> 用途：快速分享数据——用户只需把 URL 传出去，其他人就能看到。

> [!tip] 原文的学习建议
> 没用过 pastebin.com 的话，去创建一个新 Paste 并花时间过一遍它提供的**各种选项**。本章的理解会容易很多。
> ——这条建议值得照做：自定义别名、过期时间、语法高亮这些选项，正是需求清单的来源。

---

## 2. Requirements and Goals of the System

### 功能需求（Functional）

| # | 需求 | 关键点 |
|---|---|---|
| 1 | 用户能上传/"paste"数据并拿到唯一 URL | 核心写路径 |
| 2 | **用户只能上传文本** | 这是与图片分享服务的边界（虽然定义里提到可存图片） |
| 3 | 数据和链接**在指定时长后自动过期**；用户**也可自行指定过期时间** | 引入清理服务 |
| 4 | 用户可**选**为 paste 挑一个自定义别名 | 可选，非强制 |

### 非功能需求（Non-Functional）

| 需求 | 原文理由 |
|---|---|
| **高可靠** | 上传的数据不能丢 |
| **高可用** | 服务挂了用户就访问不到自己的 Paste 了 |
| **实时低延迟访问** | 用户要能实时读到 |
| **链接不可猜测** | Paste links 必须 not predictable |

> [!warning] 易错点：为什么"不可猜测"是硬需求
> Pastebin 的 URL 就是**唯一的访问控制手段**（没有登录才可见）。
> 如果 key 可预测（比如自增 ID），任何人遍历就能读到别人的私有内容。这决定了 key 必须**随机生成**，而短链服务通常没这么强的要求。

### 扩展需求（Extended）
- 分析能力：例如某个 paste 被访问了多少次
- 能被其他服务通过 **[[REST API]]** 访问

---

## 3. Some Design Considerations

> [!note] 两个必须主动提出的限制
> | 限制对象 | 建议值 | 理由 |
> |---|---|---|
> | 单次 paste 的文本大小 | **不超过 10MB** | 防止服务被滥用（stop the abuse） |
> | 自定义 URL 的长度 | 建议也加限制 | 保证 URL 数据库的**一致性**（consistent URL database） |

> [!tip] "自定义 URL 也要限长"容易被漏掉
> 自定义 URL 是**可选**功能，但原文指出：既然允许用户任选，就**应当**限制长度，否则 URL 表会参差不齐。
> 面试时主动提这条，能体现你对"用户可控输入"的警惕。

---

## 4. Capacity Estimation and Constraints

> [!note] 核心前提
> 本服务是 **read-heavy**（读远多于写），假设**读写比 5:1**。

### Traffic 估算

假设每天新增 **100 万** 条 paste（原文说明：Pastebin 不会有 Twitter/Facebook 量级的流量）。

| 指标 | 计算 | 结果 |
|---|---|---|
| 新增 paste/秒 | $1M \div (24 \times 3600)$ | **≈ 12 pastes/sec** |
| paste 读取/秒 | $5M \div (24 \times 3600)$ | **≈ 58 reads/sec** |

### Storage 估算

- 单条上限 10MB，但 Pastebin 常用于分享源码/配置/日志，**文本不会太大** → 假设平均 **10KB/条**
- 每天：$1M \times 10KB = 10\,GB/day$
- 存 10 年：$10GB \times 365 \times 10 \approx 36\,TB$
- 10 年共 **36 亿（3.6B）** 条 paste

### Key 空间估算（关键考点）

用 **base64** 编码（字符集 `[A-Z, a-z, 0-9, ., -]`），**6 位字符串**：

$$64^6 \approx 687\,亿（68.7\,billion）\text{ 个唯一串}$$

1 字符占 1 byte → 存 3.6B 个 key 需要：

$$3.6B \times 6 = 22\,GB$$

> [!note] 22GB vs 36TB 的对比说明什么
> key 的存储量（22GB）相比内容存储（36TB）**可以忽略**。
> 结论：设计时**不必为 key 的存储发愁**，可以放心用 6 位甚至更多位。

### 70% 容量模型 → 51.4TB

$$36\,TB \div 0.7 \approx 51.4\,TB$$

> [!warning] 易错点
> 原文明确引入 **70% capacity model**：任何时刻**不使用超过总容量的 70%**，预留余量。
> 所以最终需求是 **51.4TB** 而不是 36TB。估算题里答 36TB 就漏了这一步。

### Bandwidth 估算

| 方向 | 计算 | 结果 |
|---|---|---|
| 入向（写） | $12 \times 10KB$ | **120 KB/s** |
| 出向（读） | $58 \times 10KB$ | **0.6 MB/s** |

> [!note] 原文提醒
> "虽然总入向和出向都不大，设计时仍要把这些数字记在心里。" ——估算的价值**不在数字大小，而在于它约束了后面的选型**。

### Memory（缓存）估算

遵循 **80-20 规则**：20% 的热 paste 产生 80% 的流量 → 缓存这 20%。

$$0.2 \times 5M \times 10KB \approx 10\,GB$$

---

## 5. System APIs

> [!note] 可用 SOAP 或 REST 暴露功能。

### addPaste

```
addPaste(api_dev_key, paste_data, custom_url=None, user_name=None,
         paste_name=None, expire_date=None)
```

| 参数 | 类型 | 作用 |
|---|---|---|
| `api_dev_key` | string | 注册账号的 API developer key；**用途之一是按配额限流（throttle）** |
| `paste_data` | string | paste 的文本数据 |
| `custom_url` | string | 可选，自定义 URL |
| `user_name` | string | 可选，用于生成 URL |
| `paste_name` | string | 可选，paste 的名字 |
| `expire_date` | string | 可选，过期时间 |

**返回**：成功插入返回可访问该 paste 的 URL；否则返回 error code。

### getPaste / deletePaste

```
getPaste(api_dev_key, api_paste_key)      # 返回 paste 的文本数据
deletePaste(api_dev_key, api_paste_key)   # 成功返回 'true'，否则 'false'
```

> [!note] `api_paste_key`
> 表示待取回 paste 的 Paste Key 的字符串。

> [!tip] 为什么每个 API 都要带 `api_dev_key`
> 原文点明它"among other things"用于**按分配配额限流**。
> 也就是说：即使 `getPaste` 读的是公开内容，也要带 dev key —— 因为**匿名读无法限流**，服务会被爬爆。

---

## 6. Database Design

### 数据性质的五条观察

| 观察 | 影响 |
|---|---|
| 需要存**数十亿**条记录 | 必须分片 |
| 每条**元数据对象很小**（< 1KB） | 元数据适合关系型/NoSQL |
| 每条 **paste 对象可能中等大小**（可达几 MB） | 内容不适合放关系库 |
| **记录之间没有关系**（除非要存"哪个用户创建了什么 paste"） | 不需要 JOIN，KV 化友好 |
| 服务是 **read-heavy** | 读路径要加缓存 |

### Schema：两张表

需要两张表：一张存 **Paste 相关信息**，一张存 **用户数据**。

> [!note] 两个关键字段（原文明确解释）
> - **`URlHash`**：URL 对应的哈希，等价于 TinyURL 里的短码
> - **`ContentKey`**：**指向外部存储 paste 正文对象的引用**；正文外部存储的方案在本章后面讨论

> [!warning] 这是全章最重要的一个设计决策
> 数据库里**不存 paste 正文，只存指向正文的 `ContentKey`**。
> 好处：元数据（小、结构化、需要索引和查询）与内容（大、非结构化、只需按 key 取）**解耦**，可以**独立扩容**。

---

## 7. High Level Design

> [!note] 高层结构
> 需要一个 **application layer** 承载所有读写请求；应用层与 storage layer 通信来存取数据。
> **存储层拆成两部分**：
> - 一个数据库存 **每个 paste 的元数据、用户信息** 等
> - 另一个把 **paste 正文存在对象存储**（如 Amazon S3）
>
> 这种数据划分让我们可以**分别扩容**两者（元数据库走**分库分表**，正文库走**对象存储**扩容）。

```
[Client] → [Application Layer] → ┬→ [Metadata DB (MySQL / Dynamo / Cassandra)]
                                 └→ [Object Storage (Amazon S3)]
```

> [!tip] 一句话记住高层设计
> **元数据进数据库，正文进对象存储**。理由：元数据 <1KB 且要索引，正文可达数 MB 且只按 key 取。

---

## 8. Component Design

### a. Application layer

> [!note] 职责
> 处理所有 incoming/outgoing 请求；应用服务器与后端数据存储组件通信来服务请求。

#### 写请求处理流程

1. 收到写请求 → 应用服务器生成 **6 位随机字符串**作为 paste 的 key（**若用户未提供自定义 key**）
2. 把 paste 内容和生成的 key 存入数据库
3. 插入成功后把 key 返回给用户

#### 关键问题：重复 key 冲突

> [!warning] 易错点（必考）
> 因为 key 是**随机生成**的，新 key 有可能撞上已有的 key → 插入因 duplicate key 失败。

| 方案 | 做法 | 代价 |
|---|---|---|
| **方案一：重试** | 冲突就重新生成 key 再试，**一直重试到不再因重复 key 失败** | 实现简单，但每次冲突一次写往返 |
| **方案二：KGS** | 独立的 **Key Generation Service** 预先生成随机 6 位串存进 key-DB | 复杂但快，无需担心重复与冲突 |

**自定义 key 的处理**：如果用户提供的自定义 key 已存在于数据库，**直接返回错误给用户**（不是重试，因为用户指定的东西不能替他改）。

#### KGS（Key Generation Service）设计细节

| 设计点 | 原文方案 |
|---|---|
| 预生成 | 提前生成随机 6 位串并存入 **key-DB** |
| 使用方式 | 要存新 paste 时，直接取一个已生成的 key |
| 唯一性保证 | KGS 保证插入 key-DB 的 key 全部唯一 |
| 两张表 | 一张存**未使用**的 key，一张存**已使用**的 key |
| 流转 | KGS 把 key 给应用服务器后，就把它移到 used keys 表 |
| 内存加速 | KGS 常驻一部分 key 在内存，服务器要时立刻给 |
| **内存 key 的原子性** | key 一加载进内存就移到 used 表 → **保证每台服务器拿到的是不同的 key** |
| key 浪费 | KGS 在用完内存里的 key 前挂掉 → **浪费这批 key**；可接受，因为总量巨大 |

> [!warning] KGS 是不是单点故障？
> **是。** 解法：准备一个 **standby replica**，主 KGS 挂了就接管，继续生成和提供 key。

> [!note] 应用服务器能不能自己缓存一批 key？
> **可以**，能显著提速。代价：应用服务器在用完缓存的 key 前挂掉 → 丢失这批 key。
> 原文判断：**可以接受**，因为有 **687 亿**个 6 位唯一 key，远超需求。

#### 读请求处理流程

1. 收到读 paste 请求 → 应用服务层联系 datastore
2. datastore 搜索该 key
3. 找到 → 返回 paste 内容；没找到 → 返回 error code

### b. Datastore layer

> [!note] 存储层一分为二

| 层 | 选型 | 理由/特点 |
|---|---|---|
| **Metadata database** | 关系型（如 MySQL）**或** 分布式 KV 存储（如 Dynamo、Cassandra） | 元数据小、无关系，两种都能满足 |
| **Object storage** | 对象存储（如 Amazon S3） | 快满时**加机器就能扩容**，非常直接 |

> [!tip] 为什么元数据两种选型都行
> 回到第 6 节的五条观察：**数十亿条 + 每条 <1KB + 记录间没有关系**。
> 没有 JOIN 需求 → 关系型的优势用不上；数据量巨大 → 需要分布式。所以 MySQL（分库分表）和 Cassandra/Dynamo 都是合理答案，关键是**说清为什么**。

---

## 9. Purging or DB Cleanup

> [!info] 原文指向
> **Please see Designing a URL Shortening service.**
> → 复习请接续 [[Designing a URL Shortening service like TinyURL]]

> [!note] 本章特有的清理需求（来自第 2 节）
> 数据/链接**自动过期**，用户也可**指定过期时间**。
> 所以 Pastebin 的清理是**到期驱动的主动清理**，比短链服务更有必要——短链可能长期有效，而 paste 有明确 TTL。

## 10. Data Partitioning and Replication

> [!info] 原文指向
> **Please see Designing a URL Shortening service.**
> → 复习请接续 [[Designing a URL Shortening service like TinyURL]]

> [!note] 本章的分区提示
> 需要存**数十亿**条记录（3.6B / 10 年），分区是必须的。分区键自然落在 **`URlHash`（paste key）** 上。

## 11. Cache and Load Balancer

> [!info] 原文指向
> **Please see Designing a URL Shortening service.**
> → 复习请接续 [[Designing a URL Shortening service like TinyURL]]

> [!note] 本章的缓存数字
> 按 80-20 规则缓存 20% 热 paste → 需要约 **10 GB** 内存（见第 4 节）。

## 12. Security and Permissions

> [!info] 原文指向
> **Please see Designing a URL Shortening service.**
> → 复习请接续 [[Designing a URL Shortening service like TinyURL]]

> [!note] 本章特有的安全需求（来自第 2 节）
> **Paste links 必须不可猜测（not predictable）** —— 见第 2 节易错点。
> 另外每个 API 都要求带 `api_dev_key`，用于**按配额限流**。

---

## 复习检查清单

> [!question]
> 1. Pastebin 的四个同类服务是什么？难度定级是？
> 2. 四条功能需求分别是什么？其中"只能上传文本"与定义里的"或图片"是否矛盾，该怎么理解？
> 3. 四条非功能需求是什么？**为什么"链接不可猜测"是硬需求**？
> 4. 单条 paste 的大小上限是多少？为什么要限制自定义 URL 的长度？
> 5. 读写比假设是多少？每天新增多少 paste？据此算出**写 QPS 和读 QPS**。
> 6. 平均每条多大？**每天存储量、10 年存储量**分别是多少？
> 7. base64 字符集是什么？6 位能表示多少个唯一串？存 3.6B 个 key 占多少空间？
> 8. **70% 容量模型**下，最终存储需求是多少 TB？不套这个模型会答错成多少？
> 9. 入向带宽和出向带宽各是多少？
> 10. 按 80-20 规则缓存 20% 热 paste，需要多少内存？
> 11. `addPaste` 的六个参数分别是什么？**为什么每个 API 都要带 `api_dev_key`**？
> 12. 自定义 key 冲突时怎么处理？随机 key 冲突时怎么处理？两者为什么不同？
> 13. **KGS 的两张表**分别存什么？如何保证多台应用服务器拿到不同的 key？
> 14. **KGS 是不是单点故障**？怎么解决？KGS 挂掉会浪费什么？为什么可接受？
> 15. 两个关键字段 `URlHash` 和 `ContentKey` 分别是什么？**为什么正文不直接存在数据库里**？
> 16. 存储层分成哪两部分？各自推荐什么选型？为什么元数据两种选型都说得通？
> 17. 第 9–12 节为什么本文没展开？复习时应该接续看哪一篇？

## 相关笔记

- [[System Design Interview]]
- [[Designing a URL Shortening service like TinyURL]]
- **系统设计**
- **对象存储**
- [[缓存]]
- **分库分表**
- [[限流]]
- **高可用**
- [[系统设计面试]]
- [[MySQL]]
- [[REST API]]
- **base64**
- **KGS**
- **Key Generation Service**
- [[负载均衡]]
- **TTL**
