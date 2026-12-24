---
title: "Designing a URL Shortening service like TinyURL"
source: "Designing a URL Shortening service like TinyURL.docx"
tags:
  - 架构
  - 系统设计
  - 面试
  - 短链服务
  - 复习笔记
date: 2026-09-22
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 19749
---

# Designing a URL Shortening service like TinyURL

> [!abstract] 全局主线
> 设计一个类似 TinyURL 的**短链服务**：为长 URL 生成**短且唯一**的别名（short link），用户访问短链时被**重定向**到原 URL。
> 全文按系统设计面试标准 12 步推进：**需求 → 容量估算 → API → 数据模型 → 核心算法（短 key 怎么生成）→ 分区与副本 → 缓存 → 负载均衡 → 清理 → 遥测 → 安全**。
> 两个最关键的考点：①**读多写少（100:1）**，所有估算与设计都围绕这个前提；②短 key 生成的两种方案——**Hash 编码** vs **离线 KGS（Key Generation Service）**——以及 KGS 如何解决冲突、并发与单点故障。

> [!tip] 复习定位
> 难度：**Easy**。这是系统设计面试的入门题，套路可直接迁移到 Pastebin、短 ID 生成、分布式 ID 等同类题。
> 记忆锚点：`500M/月`、`100:1`、`20K QPS`、`30B × 500B = 15TB`、`170GB 缓存`、`68.7B`、`412GB key-DB`。

## 1. Why do we need URL shortening?

**定义**：URL shortening 用于为长 URL 创建更短的别名，这些别名称为 **short links**；用户访问短链时被**重定向**到原 URL。

**价值**：

| 价值 | 说明 |
|---|---|
| 省空间 | 短链在**展示、打印、消息、推文**中节省大量空间 |
| 少打错 | 用户**更不容易输错**较短的 URL |
| 跨设备优化 | 优化跨设备的链接体验 |
| 追踪分析 | **追踪单个链接**以分析受众、衡量广告活动效果 |
| 隐藏原始 URL | 隐藏**联盟（affiliated）**原始 URL |

**实例（原文给出）**：

- 原 URL：`https://www.educative.io/courses/grokking-the-system-design-interview/m2ygV4E81AR`
- 短 URL：`https://tinyurl.com/rxcsyr3r`
- 结论：短 URL 的大小**接近原 URL 的三分之一**。

同类服务：**bit.ly、ow.ly、short.io**

> [!note] 核心考点
> 短链的 key 长度是后续所有容量估算的起点——本例 TinyURL 的 key 是 **8 个字符**（`rxcsyr3r`），但原文方案按 **6 个字符**设计。

## 2. Requirements and Goals of the System

> [!tip] 面试提醒（原文原话）
> "You should always clarify requirements at the beginning of the interview. Be sure to ask questions to find the exact scope of the system that the interviewer has in mind."

### 2.1 Functional Requirements（功能需求）

1. 给定一个 URL，服务应生成一个**更短且唯一**的别名（short link）；该链接要**短到便于复制粘贴**进各种应用；
2. 用户访问短链时，服务应将其**重定向**到原链接；
3. 用户**可选**地为自己的 URL **挑选自定义短链（custom short link）**；
4. 链接会在一个**标准的默认时长后过期**；用户**可以指定过期时间**。

### 2.2 Non-Functional Requirements（非功能需求）

| 需求 | 说明 |
|---|---|
| **高可用** | 必须高可用——**服务一旦宕机，所有 URL 重定向都会失败** |
| **实时低延迟** | URL 重定向必须**实时**发生，延迟最小 |
| **不可猜测** | 短链**不应可被猜出（not guessable / not predictable）** |

### 2.3 Extended Requirements（扩展需求）

- **分析统计**：例如「重定向发生了多少次」；
- **REST API**：服务也应能被其他服务通过 REST API 访问。

> [!warning] 易错点
> 「不可猜测」是非功能需求中容易被漏掉的一条，它直接影响第 6 节的方案选择——**顺序递增的 key 违反这一条**，所以才需要 KGS 生成随机 key。

## 3. Capacity Estimation and Constraints

**前提判断**：系统是 **read-heavy（读多写少）**——重定向请求远多于新建短链。假设**读写比 100:1**。

### 3.1 Traffic estimates（流量估算）

- 假设每月新增 **500M**（5 亿）条短链；
- 按 100:1 读写比，同期重定向次数：

$$100 \times 500M = 50B$$

**QPS 计算**：

```text
新增短链：500 million / (30 days * 24 hours * 3600 seconds) = ~200 URLs/s
重定向：  100 * 200 URLs/s = 20K/s
```

### 3.2 Storage estimates（存储估算）

- 保留期限：每个短链请求（及关联短链）保存 **5 年**；
- 总量：

$$500\ million \times 5\ years \times 12\ months = 30\ billion$$

- 单条对象大小假设：**500 bytes**；
- 总存储：

$$30\ billion \times 500\ bytes = 15\ TB$$

### 3.3 Bandwidth estimates（带宽估算）

| 方向 | 计算 | 结果 |
|---|---|---|
| 入向（写） | `200 * 500 bytes` | **100 KB/s** |
| 出向（读） | `20K * 500 bytes` | **~10 MB/s** |

### 3.4 Memory estimates（缓存内存估算）

遵循 **80-20 规则**：**20% 的 URL 产生 80% 的流量**，希望缓存这 20% 的热 URL。

```text
每秒 20K 请求 → 每天请求数：20K * 3600 seconds * 24 hours = ~1.7 billion
缓存 20%：    0.2 * 1.7 billion * 500 bytes = ~170GB
```

> [!note] 原文补充
> 由于会有**大量重复请求**（同一个 URL 被反复访问），**实际内存占用会少于 170GB**。

### 3.5 High-level estimates（汇总）

> [!warning] 语料缺失
> 原文在此处说 "In the following table, we can change our assumptions to see how the estimates change"，但**该表格未在抽取语料中出现**（原文此处缺失，不做补写）。

## 4. System APIs

> [!tip] 面试提醒（原文原话）
> "Once we've finalized the requirements, it's always a good idea to define the system APIs."

可用 **SOAP 或 REST** API 暴露服务功能。以下是创建与删除 URL 的 API 定义（以下签名由原文所列参数整理，原文未给出完整代码块）：

```text
createURL(api_dev_key, original_url, custom_alias=None, user_name=None, expire_date=None)
deleteURL(api_dev_key, url_key)
```

### 4.1 Parameters（参数）

| 参数 | 类型 | 说明 |
|---|---|---|
| `api_dev_key` | string | 注册账号的 **API developer key**；用途之一是**基于分配配额对用户限流（throttle）** |
| `original_url` | string | 待缩短的原始 URL |
| `custom_alias` | string | 可选的**自定义 key** |
| `user_name` | string | 可选的、用于编码的用户名 |
| `expire_date` | string | 可选的短链过期日期 |

### 4.2 Returns（返回值）

- 创建：插入成功返回**缩短后的 URL**，否则返回**错误码**；
- 删除：`url_key` 是表示待检索短 URL 的字符串，删除成功返回 **`URL Removed`**。

### 4.3 如何检测与防止滥用

**威胁**：恶意用户可以**耗尽当前设计中所有 URL key**，把我们搞垮。

**对策**：通过 **`api_dev_key`** 限制用户——每个 `api_dev_key` 可被限制为**在特定时间段内**只能创建/重定向**一定数量的 URL**（不同 developer key 可设置不同时长）。

> [!note] 核心考点
> `api_dev_key` 同时承担两件事：**身份识别**与**配额限流**。这是短链服务防刷的第一道闸门。

## 5. Database Design

> [!tip] 面试提醒（原文原话）
> "Defining the DB schema in the early stages of the interview would help to understand the data flow among various components and later would guide towards data partitioning."

### 5.1 数据性质的四点观察

| # | 观察 | 影响 |
|---|---|---|
| 1 | 需要存储**数十亿条**记录 | 必须能水平扩展 |
| 2 | 每个存储的对象**很小（小于 1K）** | 单条存储成本低 |
| 3 | 记录之间**没有关系**——除了要存「哪个用户创建了 URL」 | **不需要 join** → 可用 NoSQL |
| 4 | 服务是 **read-heavy** | 需要缓存层 |

### 5.2 Database Schema（数据库模式）

需要**两张表**：

1. 一张存 **URL 映射信息**；
2. 一张存**创建短链的用户数据**。

> [!warning] 语料缺失
> 原文在此处标注 "Database Schema:" 并应有 ER/表结构图，但**具体字段清单未在抽取语料中出现**（原文此处缺失）。仅能从后文反推：URL 表含 `Hash`（或 KGS 生成的 key）、`OriginalURL`、`CreationDate`、`ExpirationDate`、`UserID`；用户表含 `UserID`、`Name`、`Email`、`CreationDate` 等。

### 5.3 选什么数据库？

**结论**：预期存储**数十亿行**，且**不需要对象间关系** → 使用 **NoSQL** 存储（如 **DynamoDB、Cassandra 或 Riak**）更合适；NoSQL 也**更容易扩展**。

> [!note] 核心考点
> 选型依据就两条：**规模（十亿行）+ 无关系**。这也解释了第 12 节为什么能用 Cassandra 的 wide-column 模型存权限表。

## 6. Basic System Design and Algorithm

**要解决的问题**：如何为给定 URL 生成一个**短且唯一**的 key。

TinyURL 例子中，短 URL 为 `https://tinyurl.com/rxcsyr3r`，**最后 8 个字符**就是我们要生成的短 key。原文探讨**两种方案**。

### 6.a Encoding actual URL（对真实 URL 做编码）

**做法**：
1. 对给定 URL 计算**唯一 hash**（如 **MD5** 或 **SHA256**）；
2. 把 hash **编码为可显示的字符串**：
   - **base36**（`[a-z, 0-9]`）
   - **base62**（`[A-Z, a-z, 0-9]`）
   - 若加上 `+` 和 `/` → **Base64**

**key 应该多长？6 / 8 / 10 个字符？**

| 编码 | key 长度 | 可表示字符串数 |
|---|---|---|
| base64 | 6 字符 | $64^6 \approx$ **68.7 billion（687 亿）** |
| base64 | 8 字符 | $64^8 \approx$ **281 trillion（281 万亿）** |

原文判断：**68.7B 个唯一字符串已足够 → 6 字母 key 够用**。

**MD5 长度不匹配问题**：
- MD5 产出 **128-bit** hash 值；
- base64 编码后得到**超过 21 个字符**的字符串（因为**每个 base64 字符编码 6 bit**）；
- 但短 key 只有 6（或 8）个字符的空间 → 取**编码串的前 6（或 8）个字母**作为 key；
- 这可能导致 **key 重复** → 解决办法：从编码串中**另选一些字符**，或**交换某些字符**。

**该方案的两个问题**：

| # | 问题 | 说明 |
|---|---|---|
| 1 | **同 URL 冲突** | 多个用户输入同一个 URL，会得到**相同的短 URL**——这是**不可接受的** |
| 2 | **URL 编码差异** | URL 部分被 URL-encoded 时会出问题：`http://www.educative.io/distributed.php?id=design` 与 `http://www.educative.io/distributed.php%3Fid%3Ddesign` 除 URL 编码外完全相同 |

**Workaround（变通方案）**：

| 方案 | 做法 | 副作用 |
|---|---|---|
| ① 追加递增序列号 | 给每个输入 URL **追加一个递增的序列号**使其唯一，再生成 hash。**不需要**把这个序列号存进数据库 | 序列号**会一直增长**（可能溢出）；**影响服务性能** |
| ② 追加 user id | 把（唯一的）**user id** 追加到输入 URL | 用户**未登录**时必须让用户**选择一个唯一性 key**；即使这样，**若仍冲突，就要不断生成直到拿到唯一的 key** |

> [!warning] 易错点
> 「只存 hash 不存序列号」意味着冲突后无法复现推导，只能靠重试。这也是为什么原文最终更推荐方案 b（KGS）。

### 6.b Generating keys offline（离线生成 key）— **推荐方案**

**做法**：设立一个独立的 **KGS（Key Generation Service）**，**预先**生成随机的**六字母字符串**并存入数据库（称为 **key-DB**）。每当要缩短一个 URL 时，**直接取一个已生成好的 key** 使用。

优点：**既不必对 URL 编码，也不必担心重复或碰撞**；KGS 保证插入 key-DB 的所有 key 都是唯一的。

**并发问题与解法**：

- **问题**：key 一旦被使用就必须在数据库中**标记**，确保不再被使用。若多台服务器并发读 key，可能出现**两台或更多服务器读到同一个 key**。
- **解法**：KGS 用**两张表**存 key：

| 表 | 内容 |
|---|---|
| 未使用 key 表 | 尚未使用的 key |
| 已使用 key 表 | 所有已用过的 key |

- KGS 把 key 发给某台服务器时，就**把它们移到已使用 key 表**；
- KGS **始终在内存中保留一些 key**，以便服务器需要时快速提供；
- 为简化：KGS **一把 key 载入内存，就立刻把它们移到已使用表** → 保证每台服务器拿到的 key 都是唯一的；
- **KGS 在把已载入的 key 全部分配出去之前就挂掉** → 这些 key 会被**浪费**。鉴于 key 数量巨大，**这是可接受的**。

> [!warning] 并发关键点（必背）
> KGS 还必须确保**不会把同一个 key 发给多台服务器** → 在**从持有 key 的数据结构中移除 key 并交给服务器之前**，必须**同步（加锁）**该数据结构。

**key-DB 有多大？**

$$6\ (characters\ per\ key) \times 68.7B\ (unique\ keys) = 412\ GB$$

（假设**一个字母数字字符占 1 byte**）

**KGS 是单点故障吗？** 是。解法：准备一个 **standby replica（备用副本）**；主服务器挂掉时，备用服务器接管，继续生成和提供 key。

**每个应用服务器可以缓存一些 key 吗？** 可以，能显著提速。但**若应用服务器在消费完所有 key 之前挂掉，就会丢失那些 key**——鉴于有 **68B** 个唯一的六字母 key，**这也是可接受的**。

> [!note] 核心考点小结：KGS 方案的三个「可接受」
> ① KGS 挂掉浪费内存中的 key；② 应用服务器挂掉丢失缓存的 key；③ 后果都是**丢 key 而不是重复发 key**。这是用**空间换正确性**的典型取舍。

**如何进行 key lookup（查找）？**

| 情况 | 动作 |
|---|---|
| key 在数据库中存在 | 向浏览器发 **HTTP 302 Redirect**，把存储的 URL 放在请求的 **`Location`** 字段中 |
| key 不存在 | 发 **HTTP 404 Not Found**，或把用户重定向回首页 |

**是否要对自定义别名施加长度限制？** 要。用户可挑任意 key，但不强制。为保证 URL 数据库**一致性**，合理地（且通常 desirable）施加长度上限：假设**用户自定义 key 最多 16 个字符**（与上文数据库 schema 一致）。

> [!info] 建议复习原图：High level system design for URL shortening（6 节末尾）
> 核心结论：**KGS 是独立于应用服务器的组件**，应用服务器向 KGS 要 key、向 URL-DB 写映射，读路径走缓存 → DB。

## 7. Data Partitioning and Replication

为存储**数十亿 URL** 的信息，需要设计**分区方案**，把数据划分并存储到不同 DB 服务器。

### 7.a Range Based Partitioning（基于范围的分区）

- 做法：按 **hash key 的首字母**把 URL 存到不同分区——以 `A`(和 `a`) 开头的存一个分区，以 `B` 开头的存另一个，以此类推；
- 可以把**出现频率较低的某些字母合并**到同一个数据库分区；
- 属于**静态分区方案**，可**以可预测的方式**存取 URL。

> [!warning] 主要问题
> **会导致 DB 服务器负载不均衡**。例：把以字母 `E` 开头的所有 URL 放进一个分区，后来才发现**以 `E` 开头的 URL 太多**。

### 7.b Hash-Based Partitioning（基于哈希的分区）

- 做法：对要存储的对象取 **hash**，再由 hash 计算使用哪个分区；本例中可对 **`key`（短链）**取 hash 来决定存储分区；
- 哈希函数把 URL **随机分布**到不同分区（例如：哈希函数把任意 `key` 映射到 **[1…256]** 之间的数字，该数字即代表分区）。

> [!note] 残留问题
> 这种方法**仍可能导致某些分区过载** → 可用 **一致性哈希（Consistent Hashing）** 解决。

## 8. Cache

缓存**被频繁访问的 URL**。可用现成方案如 **Memcached**，存储完整 URL 及其对应 hash。应用服务器**在打到后端存储之前**，先快速检查缓存中是否有目标 URL。

**缓存多大内存？**

- 起步：**缓存 20% 的每日流量**，再根据客户端使用模式调整缓存服务器数量；
- 前面估算：缓存 20% 日流量需要 **170GB** 内存；
- 现代服务器可有 **256GB** 内存 → **一台机器就能装下全部缓存**；也可以用**几台较小的服务器**存这些热 URL。

**用哪种缓存淘汰策略？**

- **LRU（Least Recently Used，最近最少使用）** 是合理策略：缓存满时**优先丢弃最近最少使用的 URL**；
- 实现：用 **Linked Hash Map** 或类似数据结构存储 URL 与 Hash，它同时**记录哪些 URL 最近被访问过**。

> [!note] 为什么是 LRU
> 短链访问具有明显的时间局部性（某条链接在一段时间内被集中点击），LRU 与之匹配。

**如何进一步提升效率 / 更新副本？**

- 可以**复制缓存服务器**以在它们之间分担负载；
- **缓存未命中**时服务器会打到后端数据库；此时**更新缓存，并把新条目传给所有缓存副本**；
- 每个副本通过**添加新条目**来更新自己的缓存；**若副本已有该条目，则直接忽略**。

## 9. Load Balancer (LB)

可以在**三个地方**加负载均衡层：

1. **Clients ↔ Application servers**（客户端与应用服务器之间）
2. **Application Servers ↔ database servers**（应用服务器与数据库服务器之间）
3. **Application Servers ↔ Cache servers**（应用服务器与缓存服务器之间）

**初始方案：Round Robin（轮询）**

| 优点 | 说明 |
|---|---|
| 实现简单 | **不引入任何开销** |
| 自动摘除故障 | 若某台服务器**死了**，LB 会**把它移出轮换**，不再给它发流量 |

> [!warning] Round Robin 的问题
> **不考虑服务器负载**。结果是：某台服务器**过载或变慢**时，LB **不会停止**给它发新请求。
> 解法：改用**更智能的 LB**，**周期性查询后端服务器的负载**并据此调整流量。

## 10. Purging or DB cleanup

**问题**：条目应永久保留还是清除？达到用户指定的过期时间后，链接该怎么办？

**结论：惰性清理（lazy cleanup）**

| 做法 | 原因 |
|---|---|
| ❌ 持续扫描过期链接并删除 | 会给数据库**带来很大压力** |
| ✅ **缓慢地移除**过期链接，做 **lazy cleanup** | 服务保证**只有过期链接会被删除**；某些过期链接可能**存活得更久，但永远不会返回给用户** |

**具体机制**：

1. 用户尝试访问一个**已过期**的链接时 → **删除该链接**并**向用户返回错误**；
2. 一个独立的 **Cleanup service** **周期性运行**，从存储和缓存中移除过期链接；
   - 该服务应**非常轻量**；
   - 应**安排在预期用户流量较低时**运行；
3. 可为每条链接设置**默认过期时间**（例如 **两年**）；
4. **删除过期链接后，可以把 key 放回 key-DB 以复用**。

**是否删除长期未被访问的链接（如六个月没访问）？**

> [!warning] 原文结论
> 这可能**比较棘手（tricky）**；由于**存储正变得便宜**，可以决定**永久保留链接**。

> [!info] 建议复习原图：Detailed component design for URL shortening（10 节末尾）
> 核心结论：完整架构 = **客户端 → LB → 应用服务器集群 →（缓存 / URL-DB）+ KGS → key-DB**，外加独立的 Cleanup service 与遥测链路。

## 11. Telemetry

**要回答的问题**：某个短 URL 被使用了多少次？用户位置是什么？这些统计怎么存？

> [!warning] 关键风险（原文设问）
> 如果统计是 **DB 行的一部分、每次浏览都更新它**，那么当**一个热门 URL 被大量并发请求冲击**时会发生什么？
> → 该行会成为**热点写（hot row）**，产生严重的写竞争。（原文只提出该风险，未在此节给出最终方案，需结合第 5 / 7 节的 NoSQL 与分区设计自行展开。）

**值得追踪的统计项**：

- 访问者所在 **country**；
- 访问的 **date and time**；
- 引发点击的 **referring web page**；
- 访问页面所用的 **browser** 或 **platform**。

## 12. Security and Permissions

**问题**：用户能否创建**私有 URL**，或只允许**特定一组用户**访问某 URL？

**方案**：

| 要素 | 做法 |
|---|---|
| 权限级别 | 把 **permission level（public/private）** 与每个 URL **一起存在数据库中** |
| 授权用户 | 另建**一张表**存储**有权查看特定 URL 的 UserID** |
| 拒绝访问 | 用户无权限却尝试访问 → 返回 **HTTP 401** |
| 存储实现 | 用 **NoSQL wide-column 数据库（如 Cassandra）**：权限表的 **key = `Hash`（或 KGS 生成的 `key`）**；**columns 存放那些有权查看该 URL 的 UserID** |

> [!note] 核心考点
> 权限表用**短链 key 作 row key、UserID 作 column**——这是 Cassandra wide-column 模型的典型用法：一次 row 读取即可拿到全部授权用户，无需 join。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 短链服务的四大价值是什么？TinyURL 例子中短链长度约为原 URL 的几分之几？
> 2. 功能需求 4 条、非功能需求 3 条分别是哪些？「不可猜测」属于哪一类？
> 3. 为什么「服务宕机 → 所有重定向失败」使高可用成为硬需求？
> 4. 按月新增 500M、读写比 100:1，推导：50B 重定向、200 URLs/s、20K/s。
> 5. 5 年总对象数 30B 是怎么算的？单条 500 bytes 下总存储是多少 TB？
> 6. 入向带宽 100KB/s、出向 10MB/s 分别由哪两个式子得出？
> 7. 缓存 20% 日流量需要多少内存？推导 1.7 billion 与 170GB。原文为什么说实际占用会更少？
> 8. `createURL` / `deleteURL` 各自的参数与返回值是什么？`api_dev_key` 的两个作用？
> 9. 如何防止恶意用户耗尽 key 空间？
> 10. 为什么选 NoSQL（DynamoDB/Cassandra/Riak）而不是关系库？列出四条数据观察。
> 11. base64 下 6 字符和 8 字符分别有多少种可能？MD5 128-bit 编码后为什么超过 21 字符？
> 12. 「对 URL 做 hash 编码」方案的两个问题是什么？两种 workaround 各自有什么副作用？
> 13. KGS 方案为什么不需要处理碰撞？它用哪两张表？为什么「载入内存即标记已用」能保证唯一？
> 14. KGS 在移除 key 之前必须做什么才能保证并发安全？
> 15. key-DB 大小 412GB 是怎么算的？KGS 单点故障如何解？浪费 key 为什么可接受？
> 16. key 命中/未命中分别返回什么 HTTP 状态码？302 的原 URL 放在哪个字段？
> 17. 自定义别名建议的最大长度是多少？
> 18. Range-based 分区的最大问题是什么？Hash-based 分区残留什么问题、用什么技术解决？
> 19. 缓存淘汰为什么选 LRU？用什么数据结构实现？缓存副本如何更新（已有条目怎么办）？
> 20. 负载均衡加在哪三处？Round Robin 的优点与致命缺点分别是什么？
> 21. 为什么用惰性清理而不是持续扫描删除？Cleanup service 的运行原则是什么？默认过期时间建议多久？
> 22. 过期链接删除后 key 怎么处理？为什么可以决定「永久保留长期未访问的链接」？
> 23. 遥测若「每次浏览都更新同一 DB 行」会有什么风险？应追踪哪些统计项？
> 24. 私有 URL 的权限如何建模？无权限访问返回什么状态码？Cassandra 表的 key 与 columns 分别是什么？

## 相关笔记

- [[系统设计面试]]
- **短链服务**
- **KGS**
- **一致性哈希**
- **LRU缓存**
- **Memcached**
- **Cassandra**
- **DynamoDB**
- **数据分区**
- **读写分离**
- **容量估算**
- [[负载均衡]]
- **HTTP 302重定向**
- **惰性清理**
- [[限流]]

---
