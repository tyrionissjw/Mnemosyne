---
title: "System Design Interview — An Insider's Guide"
source: "System Design Interview An Insider’s.pdf"
author: "Alex Xu"
tags:
  - 架构
  - 系统设计
  - 面试
  - 复习笔记
date: 2026-09-23
type: review-note
pages: 269
status: 精读完成
rating: 核心必复习
source_chars: 289376
---

# System Design Interview — An Insider's Guide

> [!abstract] 全局主线（合上书先复述这 6 句）
> 1. **一切从单服务器开始，逐层加杠杆扩容**：DNS → 负载均衡 → 无状态 Web 层 → 主从复制数据库 → 缓存层 → **CDN** → 多数据中心 → [[消息队列]] 解耦 → 分库分表（**分库分表**）。
> 2. **先用估算定规模**：**CAP** 之外，面试官真正想听的是 QPS / 峰值 QPS / 存储量 / 带宽 / 单机上限的量级，靠 2 的幂 + 延迟数字 + 可用性 nines 三张表推导。
> 3. **四步法框架是全书骨架**：Step1 澄清需求与范围 → Step2 高层设计并拿到 buy-in → Step3 深度深挖（瓶颈/算法/存储） → Step4 收尾（瓶颈、故障、运维、下一级规模）。45 分钟时间分配 3-10 / 10-15 / 10-25 / 3-5。
> 4. **12 个设计题 = 12 套可复用模板**：[[限流]]、**一致性哈希**、键值存储、**分布式ID**、短链、爬虫、通知、信息流、聊天、搜索自动补全、YouTube、Google Drive。每题都按「估算 → 高层 → 深挖 → 收尾」展开。
> 5. **反模式红线**：Don't be like Jimmy（抢答）、过度设计（over-engineering）、沉默思考、一上来就钻细节、说"我的设计已经完美了"。
> 6. **没有标准答案，只有权衡**：初创公司（几万用户）与成熟公司（上亿用户）的设计完全不同，先问清楚规模再动手。

> [!tip] 怎么用这份笔记复习
> - 每章都按「**口语化面试对话** → 高层架构要点 → 深挖（估算/算法/存储） → 收尾话术」四段组织，面试前照着念一遍即可。
> - 所有 **数字（QPS、存储、延迟、单机上限）必须背下来**，这是区分"背过题"和"真懂"的分水岭。
> - 带 `> [!info] 建议复习原书图表` 的地方，脑子里要能默画出那张图。
> - 全部 16 章必须都能在 45 分钟内走完四步法，才算过关。

---

## 目录概览

| 章 | 主题（p 为起始页） | 一句话考点 |
|---|---|---|
| 前言 | FORWARD（p4） | 系统设计面试考的是**沟通 + 解题过程**，不是标准答案 |
| 1 | Scale from Zero to Millions of Users（p5） | 单服务器 → 百万用户的 12 级演进阶梯 |
| 2 | Back-of-the-Envelope Estimation（p34） | 2 的幂 / 延迟数字 / 可用性 nines / Twitter QPS 估算 |
| 3 | A Framework for System Design Interviews（p42） | 四步法 + 时间分配 + Dos & Don'ts |
| 4 | Design a Rate Limiter（p51） | 5 种限流算法对比 + Redis 实现 + 竞态与分布式 |
| 5 | Design Consistent Hashing（p71） | **一致性哈希** + 虚拟节点 + 再平衡 |
| 6 | Design a Key-Value Store（p87） | **CAP** 取舍 + 一致性模型 + 冲突解决（vector clock）|
| 7 | Design a Unique ID Generator（p110） | **分布式ID**：多主自增 / UUID / 号段 / Snowflake |
| 8 | Design a URL Shortener（p119） | 301 vs 302、哈希 + base62、3650 亿条估算 |
| 9 | Design a Web Crawler（p132） | BFS + URL 去重 + 礼貌爬取 + 可扩展组件 |
| 10 | Design a Notification System（p151） | iOS/Android/SMS 三通道 + [[消息队列]] 削峰 |
| 11 | Design a News Feed System（p166） | Fan-out 推 vs 拉 的取舍与混合方案 |
| 12 | Design a Chat System（p178） | 1v1 + 群聊 + 在线状态 + WebSocket 长连接 |
| 13 | Design a Search Autocomplete System（p200） | Trie 树 + 前缀查询 + 分区与实时更新 |
| 14 | Design YouTube（p220） | 上传流水线 + 转码 + **CDN** + 成本优化 |
| 15 | Design Google Drive（p244） | 分块同步 + 块存储 + 冲突与元数据同步 |
| 16 | The Learning Continues（p264） | 学无止境 |

---

## 第一部分：基础方法论（前言 + 第 1-3 章）

### 前言 FORWARD（p4）

> [!abstract] 前言主线
> 系统设计面试**没有固定套路**（no certain pattern），题目又大又模糊（very big scoped and vague），流程开放式、无标准答案。公司仍然广泛采用它，是因为它考察的**沟通能力与解题能力，和工程师日常工作高度一致**。

核心观点提炼：

| 维度 | 原文要点 |
|---|---|
| 面试形式 | 给一个模糊命题（news feed / Google search / chat system），要求设计架构 |
| 考察能力 | ① 如何分析模糊问题 ② 如何**分步求解** ③ 如何表达想法 ④ 如何**与他人讨论** ⑤ 如何**评估并优化**系统 |
| 评价标准 | **过程 > 结果**：怎么拆解、怎么沟通、怎么权衡 |
| 本书目标 | ① 提供可扩展系统的**扎实知识** ② 提供**逐步可执行的框架** ③ 用大量例题演示该框架 |

> [!note] 一个小细节
> 全书统一用**女性代词 "she"** 指代候选人/工程师（原文明确说明：这样行文比 "he or she" 更流畅，无冒犯之意）。

> [!tip] 复习建议
> 前言只记一句话就够：**系统设计面试 = 模拟两位同事协作解决一个模糊问题**。所有后续行为准则（多提问、别沉默、别过度设计）都从这句话推导出来。

---

### 第1章 Scale from Zero to Millions of Users（p5）

> [!abstract] 本章主线
> 从「一台服务器跑全部组件」出发，**每一步只解决一个具体瓶颈**，逐级加组件，最终支撑百万用户。这条演进链本身就是一道万能面试题：*"设计一个类 Twitter 系统"* 的前 15 分钟可以直接复用。

演进链（**必须能一口气背出来**）：

```
单服务器
  → 拆 Web 层 / 数据层
    → 垂直/水平扩容
      → 负载均衡器（LB）
        → 数据库主从复制
          → 缓存层
            → CDN 静态资源
              → 无状态 Web 层（session 外置）
                → 多数据中心（geoDNS）
                  → 消息队列解耦
                    → 日志/监控/自动化
                      → 分库分表（sharding）
```

#### 单服务器架构 Single server setup（p6）

一切跑在一台机器上：web app、database、cache 全在一起。

**请求流（request flow）4 步**：

1. 用户通过域名访问，如 `api.mysite.com`。**DNS 通常是第三方付费服务**，不由自家服务器托管。
2. DNS 返回 IP 地址（例：`15.125.23.214`）给浏览器/移动端。
3. 拿到 IP 后，浏览器直接向 Web 服务器发 HTTP 请求。
4. Web 服务器返回 HTML 页面或 JSON 响应供渲染。

**流量来源（traffic source）两类**：

| 来源 | 技术栈 | 通信/数据格式 |
|---|---|---|
| Web 应用 | 服务端语言（Java、Python 等）处理业务逻辑与存储；客户端语言（HTML + JavaScript）负责呈现 | HTTP + HTML |
| 移动应用 | HTTP 作为通信协议 | **JSON**（因其简洁，是最常用的 API 响应格式）|

示例 API（原样保留）：

```
GET /users/12 – Retrieve user object for id = 12
```

> [!info] 建议复习原书图表：第 6 页 - 图 1-1 / 图 1-2
> 图 1-1 是单服务器全景、图 1-2 是请求流；核心结论是**"DNS 不属于你、IP 直连 Web 服务器"这一跳是所有后续扩展的起点**——后面加 LB、加 CDN，本质上都是在 DNS 与真实服务器之间插层。

#### 数据库 Database（p8）

用户增长后一台不够：**拆成 Web/移动流量层（web tier）与数据库层（data tier）**，好处是**两层可独立扩容**。

**SQL vs NoSQL 选型表（面试必背）**：

| 对比项 | 关系型（RDBMS / SQL） | 非关系型（NoSQL） |
|---|---|---|
| 代表 | MySQL、Oracle、PostgreSQL | CouchDB、Neo4j、Cassandra、HBase、Amazon DynamoDB |
| 数据结构 | 表 + 行（tables and rows） | 四大类：**键值（key-value）、图（graph）、列族（column）、文档（document）** |
| Join | 支持，可用 SQL 跨表 join | **一般不支持 join** |
| 成熟度 | 40+ 年历史，久经考验 | 相对年轻 |

> [!note] 选 NoSQL 的 4 个信号（原书列举，逐字记住）
> 1. 应用需要**超低延迟**（super-low latency）；
> 2. 数据是**非结构化的**，或者压根没有关系型数据；
> 3. 只需要做**序列化 / 反序列化**（JSON、XML、YAML 等）；
> 4. 需要存储**海量数据**（a massive amount of data）。

> [!warning] 易错点
> 原书立场是「**对大多数开发者，关系型数据库是最佳选择**」——不要把 NoSQL 当成默认答案。只有在上面 4 个信号命中时才"beyond relational databases"。

#### 垂直扩容 vs 水平扩容 Vertical scaling vs horizontal scaling（p9）

| | 垂直扩容（scale up） | 水平扩容（scale out） |
|---|---|---|
| 定义 | 给**单机**加更多算力（CPU、RAM 等） | 向**资源池**里加更多服务器 |
| 优点 | 流量低时**简单**是最大优势 | 无硬上限 |
| 缺点 | ① **有硬上限**，不可能无限加 CPU/内存；② **无 failover、无冗余**，单机挂则全站挂 | 架构复杂度高 |
| 适用 | 低流量阶段 | **大规模应用更可取** |

> [!warning] 反直觉考点
> 垂直扩容的真正杀手不是"贵"，而是**没有故障转移与冗余**（does not have failover and redundancy）。

#### 负载均衡器 Load balancer（p10）

**作用**：把流量**均匀分发**到负载均衡集合（load-balanced set）中的各 Web 服务器。

关键设计（图 1-4）：

| 要点 | 说明 |
|---|---|
| 用户**直连 LB 的公网 IP** | Web 服务器**不再能被客户端直接访问** |
| 服务器间用**私有 IP** 通信 | 私有 IP 只能在同一网络内互通，**不可通过互联网访问**——这是安全性的关键 |
| 解决无 failover 问题 | Server 1 下线 → 全部流量切到 Server 2，并**补一台新健康服务器**进池 |
| 解决扩容问题 | 流量增长 → 只需往池子里加服务器，LB 自动开始转发 |

> [!info] 建议复习原书图表：第 10 页 - 图 1-4
> 公网 IP 只在 LB 上、后端全私有 IP；核心结论是**LB 同时解决了"单点故障"和"无法弹性扩容"两件事**，且顺带完成了内外网隔离。

#### 数据库主从复制 Database replication（p12）

引 Wikipedia 定义："Database replication can be used in many DBMS, usually with a **master/slave** relationship between the original (master) and the copies (slaves)"。

| 角色 | 能力 |
|---|---|
| Master | **一般只支持写**；所有 insert / delete / update 必须打到 master |
| Slave | 从 master 拿数据副本，**只支持读** |

**Slave 数量通常远多于 master**——因为**大多数应用的读写比远高于 1**（读多写少）。

**三大收益**：

1. **性能更好**：写/更新集中在 master，读分散到多个 slave，**并行处理更多查询**。
2. **可靠性**：即使某台数据库服务器被自然灾害（台风、地震）摧毁，数据仍在异地副本中保留。
3. **高可用**：数据跨地域复制，一台下线仍可从另一台读到数据。

**故障处理（面试高频追问）**：

| 故障 | 处理 |
|---|---|
| 只有 1 个 slave 且它下线 | 读操作**临时指向 master**，随即补一台新 slave 顶替 |
| 有多个 slave 且某个下线 | 读操作**重定向到其他健康 slave**，并补新机器 |
| **master 下线** | **提升（promote）一个 slave 为新 master**，所有操作临时在新 master 上执行，并立刻补一台新 slave 做复制 |

> [!warning] 易错点（原书明确点出）
> 生产环境**提升新 master 远比理论复杂**，因为 slave 上的数据**可能不是最新的**，缺失数据要靠**数据恢复脚本**补齐。多主（multi-masters）与环形复制（circular replication）可以缓解，但**配置更复杂，本书不展开**。

> [!info] 建议复习原书图表：第 14 页 - 图 1-6
> 加了 LB + 主从复制后的完整链路：DNS 拿 LB IP → 连 LB → LB 路由到 Server 1/2 → **读走 slave、写走 master**。核心结论是**读写分离是复制带来的第一个架构性收益**。

**图 1-6 后系统的完整请求流**（5 步，原样顺序）：

1. 用户从 DNS 拿到负载均衡器的 IP；
2. 用户用这个 IP 连上 LB；
3. HTTP 请求被路由到 Server 1 或 Server 2；
4. Web 服务器从 **slave 库读取**用户数据；
5. Web 服务器把**写/更新/删除**路由到 **master 库**。

#### 缓存 Cache（p15）

**定义**：临时存储区，把**昂贵响应的结果**或**高频访问数据**放在**内存**里，使后续请求更快。

**缓存层（cache tier）**：比数据库快得多的一层临时数据存储层。

| 收益 | 说明 |
|---|---|
| 系统性能更好 | 内存 vs 磁盘 |
| **降低数据库负载** | 命中即不查库 |
| 缓存层**可独立扩容** | 与 Web 层、数据层解耦 |

**Read-through cache 读穿透流程**（图 1-7）：

```
收到请求
 → Web 服务器先查缓存
    → 命中：直接回客户端
    → 未命中：查数据库 → 写入缓存 → 回客户端
```

> [!note] 缓存策略不止一种
> 原书只详细讲了 **read-through**，并指出"其他缓存策略取决于数据类型、大小与访问模式"，给了参考文献 [6]（codeahoy 的 *Caching Strategies and How to Choose the Right One*）。面试时至少要能说出 read-through / write-through / write-back / cache-aside 的名字与差异（本书未展开，属**笔记补充**）。

> [!warning] 原文缺失标注
> 语料中 "The following code snippet shows typical **Memcached APIs**" 之后**直接跳到下一节**，代码片段未被提取（PDF 中应为图片/代码块丢失）。此处如实标注：*原文 Memcached API 代码缺失*。

**使用缓存的 5 个考量（高频考点）**：

| 考量 | 要点 |
|---|---|
| **何时用缓存** | 数据**读频繁但修改不频繁**时才用。缓存存在**易失性内存**中，重启即丢，**不适合持久化**重要数据 |
| **过期策略** | 必须设过期；太短 → 频繁回源查库；太长 → 数据变陈旧（stale）。**两端都不能走极端** |
| **一致性** | 数据存储与缓存的修改**不在同一个事务里**，所以会不一致；**跨多区域（region）时保持一致尤其困难**（参考 Facebook《Scaling Memcache at Facebook》论文）|
| **缓解故障** | 单个缓存服务器 = **SPOF（单点故障）**。建议**跨多个数据中心部署多台缓存服务器**；另一种做法是**按一定百分比超配（overprovision）内存**作为缓冲 |
| **驱逐策略** | 缓存满后再写入会驱逐旧数据，叫 cache eviction。**LRU（最近最少使用）最流行**，另有 LFU（最不经常使用）、FIFO |

> [!note] SPOF 定义（Wikipedia 原样）
> "A single point of failure (SPOF) is a part of a system that, if it fails, will stop the entire system from working."

#### 内容分发网络 CDN（p17）

**定义**：由**地理上分散的服务器**组成的网络，用于分发**静态内容**（图片、视频、CSS、JavaScript 等）。

> [!note] 边界说明
> **动态内容缓存（dynamic content caching）是新概念，本书不展开**——它依据请求路径、query string、cookie、请求头来缓存 HTML 页面。本书只讲静态内容缓存。

**工作原理（直觉）**：用户访问网站时，**离用户最近的 CDN 服务器**提供静态内容；用户离 CDN 越远，网站加载越慢（例：CDN 在旧金山，洛杉矶用户比欧洲用户快）。

**CDN 工作流 6 步（图 1-10）**：

1. User A 用图片 URL 请求 `image.png`，URL 的域名**由 CDN 提供商提供**。两个真实样例：
   - `https://mysite.cloudfront.net/logo.jpg`（Amazon CloudFront）
   - `https://mysite.akamai.com/image-manager/img/logo.jpg`（Akamai）
2. CDN 服务器缓存中**没有** `image.png` → 向**源站（origin）**请求；源站可以是 Web 服务器，也可以是 **Amazon S3** 这类在线存储。
3. 源站返回图片给 CDN，响应里带可选的 HTTP 头 **Time-to-Live（TTL）**，描述图片缓存多久。
4. CDN 缓存图片并返回给 User A；**在 TTL 过期前一直缓存**。
5. User B 请求同一张图片。
6. **只要 TTL 未过期就直接从缓存返回**。

**使用 CDN 的 4 个考量**：

| 考量 | 要点 |
|---|---|
| **成本** | CDN 由**第三方运营**，**进出 CDN 的数据传输都收费**；**不常访问的资产放 CDN 没有明显收益，应当移出** |
| **设置合适的缓存过期时间** | 时间敏感内容必须设过期：太长 → 内容不新鲜；太短 → 反复回源 |
| **CDN 回退（fallback）** | 必须考虑 CDN 故障时怎么办：**临时中断期间客户端应能检测到问题并直接向源站请求资源** |
| **文件失效（invalidation）** | 两种做法：① 用 CDN 厂商 API 主动失效对象；② **对象版本化**：在 URL 加参数，如 `image.png?v=2` |

> [!info] 建议复习原书图表：第 17-18 页 - 图 1-9 / 图 1-10 / 图 1-11
> 图 1-9 说明"离得越近越快"；图 1-10 是回源 + TTL 的六步流程；图 1-11 是加完 CDN 与缓存后的完整架构。核心结论：**加 CDN 后静态资源（JS/CSS/图片）不再由 Web 服务器提供，数据库负载因缓存而减轻**。

#### 无状态 Web 层 Stateless web tier（p20）

要横向扩展 Web 层，**必须把状态（例如用户 session 数据）移出 Web 层**：存到关系型数据库或 NoSQL 这类**持久化存储**中，集群中每台 Web 服务器都能访问——这就是**无状态 Web 层**。

##### 有状态架构 Stateful architecture（p20）

有状态服务器**记住**客户端上一次请求到这一次请求之间的数据（state）；无状态服务器**不保存**任何状态信息。

图 1-12 的问题：

- User A 的 session 与头像存在 **Server 1** → 认证 User A 的请求**必须路由到 Server 1**；
- 打到 Server 2 会**认证失败**（Server 2 没有 User A 的 session）；
- 同理 User B 全部请求必须到 Server 2，User C 全部到 Server 3。

**后果**：同一客户端的每个请求都必须打到同一台服务器。虽然大多数 LB 支持 **sticky sessions（会话粘滞）** 实现，但：

> [!warning] 三大代价
> ① **增加额外开销**；② **加/删服务器变得困难得多**；③ **处理服务器故障非常棘手**。

##### 无状态架构 Stateless architecture（p20）

HTTP 请求可以打到**任意** Web 服务器，服务器从**共享数据存储**中取状态数据。

| 对比 | 有状态 | 无状态 |
|---|---|---|
| 状态存放 | 本机内存 | 共享数据存储（RDBMS / Memcached/Redis / NoSQL）|
| 路由约束 | 必须 sticky session | 任意分发 |
| 复杂度 | 高 | **更简单、更健壮、更易扩展** |

> [!note] 原书选择
> 图 1-14 中把 session 数据存到**持久化存储**，并特意选 **NoSQL**（因为**易于扩展**）。

**自动扩缩容（autoscaling）**：根据流量负载**自动增加或删除** Web 服务器。状态移出之后，自动扩缩容**很容易实现**。

#### 数据中心 Data centers（p23）

图 1-15：两个数据中心的例子。正常运行时用户被 **geoDNS 路由**（也叫 geo-routed）到最近的数据中心，流量按 **x% 在 US-East、(100−x)% 在 US-West** 切分。**geoDNS** 是一种能根据用户位置把域名解析到不同 IP 的 DNS 服务。

**故障切换**：发生严重数据中心故障时，**把所有流量导向健康的数据中心**（图 1-16：US-West 下线，100% 流量走 US-East）。

**多数据中心必须解决的 3 个技术挑战**：

| 挑战 | 解决思路 |
|---|---|
| **流量重定向** | GeoDNS，按用户位置导向最近的数据中心 |
| **数据同步** | 不同地区用户可能用不同本地库/缓存，故障切换时流量可能到一个**没有数据**的数据中心；常用策略是**跨多数据中心复制数据**（Netflix 的异步多数据中心复制实践）|
| **测试与部署** | 需要在不同地点测试；**自动化部署工具**对保持所有数据中心服务一致性至关重要 |

#### 消息队列 Message queue（p25）

**定义**：**存储在内存中的持久化组件**，支持**异步通信**。它充当**缓冲区**并分发异步请求。

| 角色 | 名称 |
|---|---|
| 输入服务 | **producers / publishers**（生产者/发布者）创建消息并发布到队列 |
| 其他服务/服务器 | **consumers / subscribers**（消费者/订阅者）连接队列并执行消息定义的动作 |

> [!note] 核心价值 = 解耦
> 有了消息队列，**消费者不可用时生产者仍可发消息**；**生产者不可用时消费者仍可读消息**。这是它成为构建**可扩展、可靠应用**首选架构的原因。

**实例：图片定制处理（裁剪、锐化、模糊）**（图 1-18）：

- Web 服务器把**图片处理任务发布到消息队列**；
- **图片处理 worker** 从队列取任务，**异步**执行；
- **生产者与消费者可独立扩容**：队列变长 → 加 worker 缩短处理时间；队列常空 → 减 worker。

> [!info] 建议复习原书图表：第 25 页 - 图 1-17 / 图 1-18
> 图 1-17 是 producer→queue→consumer 的基本模型；图 1-18 是图片处理流水线。核心结论：**消息队列把"耗时任务"从同步请求链路中摘出来，并让上下游的扩容节奏彻底解耦**。

#### 日志、指标、自动化 Logging, metrics, automation（p26）

小网站时这些是"好实践但非必需"；**规模变大后必须投入**。

**日志（Logging）**：监控错误日志以定位系统错误与问题。可以**单机级别**监控，也可以用工具**聚合到集中式服务**便于搜索查看。

**指标（Metrics）**：收集不同类型指标以获得业务洞察并了解系统健康状态。

| 指标层级 | 例子 |
|---|---|
| **主机级** | CPU、内存、磁盘 I/O 等 |
| **聚合级** | 整个数据库层、缓存层的性能等 |
| **关键业务级** | DAU、留存率、营收等 |

**自动化（Automation）**：系统变大变复杂后需要构建或借助自动化工具提升生产力。**持续集成（CI）是好实践**——每次代码提交都经过自动化验证，让团队**尽早发现问题**；此外自动化构建、测试、部署流程能显著提升开发效率。

**图 1-19 更新后的设计（只画一个数据中心，篇幅所限）**：

1. 加入了消息队列 → 系统**更松耦合、更能容忍故障**；
2. 加入了日志、监控、指标与自动化工具。

#### 数据库扩容 Database scaling（p28）

两大方向：**垂直扩容**与**水平扩容**。

##### 垂直扩容 Vertical scaling（p28）

也叫 scaling up，给现有机器的 CPU、RAM、DISK 加料。

> [!note] 必须记住的两个真实数字
> - Amazon **RDS** 可以提供**高达 24 TB RAM** 的数据库服务器 [12]；
> - **stackoverflow.com 在 2013 年有超过 1000 万月独立访客，但只有 1 个 master 数据库** [13]——垂直扩容能扛到的量级远超直觉。

**垂直扩容的 3 个严重缺点**：

1. **有硬件上限**：用户基数大时单机不够；
2. **单点故障风险更大**；
3. **总体成本高**：强悍的服务器贵得多。

##### 水平扩容 Horizontal scaling（p28）

也叫 **sharding（分片）**，即加更多服务器。

**Sharding 定义**：把大数据库拆成更小、更易管理的部分，叫 **shard**。每个 shard **共享同一份 schema**，但**每个 shard 上的实际数据是独有的**。

**分片路由示例（图 1-21）**：按 **user_id** 分配数据，访问时用哈希函数定位 shard——本例用 `user_id % 4`：

```text
user_id % 4 == 0 → shard 0 存取
user_id % 4 == 1 → shard 1 存取
其余以此类推
```

**分片键（sharding key / partition key）**：由**一列或多列**组成，决定数据如何分布（图 1-22 中是 `user_id`）。它让查询能**被路由到正确的数据库**从而高效读写。

> [!note] 选分片键最重要的标准
> **选择能把数据均匀分布的键**（a key that can evenly distributed data）——这是原书点名的第一准则。

**Sharding 引入的 3 大新挑战（高频考点）**：

| 挑战 | 描述 | 对策 |
|---|---|---|
| **再分片（Resharding data）** | ① 单个 shard 因快速增长装不下更多数据；② 数据分布不均导致**某些 shard 更快耗尽** | 需要**更新分片函数并搬移数据**；常用解法是 **一致性哈希（第 5 章）** |
| **名人问题（Celebrity problem）= 热点键问题（hotspot key）** | 对某个 shard 的过度访问导致服务器过载。想象 **Katy Perry、Justin Bieber、Lady Gaga** 的数据全落在同一个 shard 上 → 社交应用中该 shard 会被读操作压垮 | 给**每个名人分配一个 shard**，每个 shard 可能还需进一步分区 |
| **Join 与反规范化（de-normalization）** | 数据库跨多台分片后，**跨 shard 的 join 很难做** | 常见变通是**反规范化数据库**，让查询能在**单表**内完成 |

> [!info] 建议复习原书图表：第 30-31 页 - 图 1-20 / 1-21 / 1-22 / 1-23
> 图 1-20 对比垂直 vs 水平；图 1-21/1-22 展示 `user_id % 4` 的分片与 user 表；图 1-23 是分片 + 把部分非关系型功能迁到 NoSQL 以减轻数据库负载。核心结论：**分片是"不得不做"的最后一步，它换来容量，代价是 join、再平衡、热点三个新难题**。

#### 百万用户及以后 Millions of users and beyond（p32）

> [!abstract] 本章收尾的 8 条扩容清单（逐字背）
> - **Keep web tier stateless**（Web 层保持无状态）
> - **Build redundancy at every tier**（每一层都做冗余）
> - **Cache data as much as you can**（尽可能多缓存）
> - **Support multiple data centers**（支持多数据中心）
> - **Host static assets in CDN**（静态资源放 CDN）
> - **Scale your data tier by sharding**（数据层用分片扩容）
> - **Split tiers into individual services**（把各层拆成独立服务）
> - **Monitor your system and use automation tools**（监控系统并使用自动化工具）

> [!note] 扩容是迭代过程
> 本章学到的技术只是**基础**；再往上需要**更精细的调优与新的策略**，例如把系统**解耦成更小的服务**。

> [!question] 自测：第 1 章
> 1. 单服务器请求流的 4 步是什么？DNS 属于谁？
> 2. SQL 与 NoSQL 的选型表，NoSQL 的四类分别是什么？什么情况下该选 NoSQL？
> 3. 垂直扩容的两个致命缺点是什么？水平扩容呢？
> 4. 主从复制中 master/slave 各自支持什么操作？master 挂了怎么办？为什么"提升新 master"在生产上很复杂？
> 5. 缓存的 5 个考量各说一句（何时用、过期、一致性、故障、驱逐）。LRU 是什么？
> 6. CDN 工作流 6 步？TTL 是什么？文件失效有哪两种办法？
> 7. 有状态 vs 无状态架构的区别，sticky session 的 3 个代价？
> 8. 多数据中心的 3 个技术挑战？
> 9. 消息队列的 producer/consumer 模型，图片处理例子如何独立扩容？
> 10. 指标分哪三层？CI 的作用？
> 11. 垂直扩容数据库能到多强（举两个真实数字）？分片的 3 大挑战是什么？名人问题怎么解？
> 12. 最后 8 条扩容清单背出来。

---

### 第2章 Back-of-the-Envelope Estimation（p34）

> [!abstract] 本章主线
> 引 Jeff Dean（Google Senior Fellow）原话：*"back-of-the-envelope calculations are estimates you create using a combination of **thought experiments** and **common performance numbers** to get a good feel for which designs will meet your requirements"* [1]。
> 要有效做估算，**必须先掌握三块基础**：**2 的幂（power of two）**、**每个程序员都该知道的延迟数字**、**可用性数字（nines）**。

#### 2 的幂 Power of two（p35）

数据量再大，计算最终归结为基础。**要算对，关键是知道以 2 为幂的数据量单位**。

- **1 byte = 8 bits**（一个字节是 8 个比特的序列）
- **1 个 ASCII 字符 = 1 byte（8 bits）**

> [!warning] 原文缺失标注
> 语料中 "Below is a table explaining the data volume unit (**Table 2-1**)" 之后**表格内容未被提取**（PDF 中为图片）。以下为**笔记补充的通用常识值**（非原文内容，复习时以原书 Table 2-1 为准）：

| 单位 | 换算 | 近似 |
|---|---|---|
| 1 Byte | 8 bits | 1 个 ASCII 字符 |
| 1 KB | $2^{10}$ = 1,024 B | ~$10^3$ |
| 1 MB | $2^{20}$ = 1,048,576 B | ~$10^6$ |
| 1 GB | $2^{30}$ B | ~$10^9$ |
| 1 TB | $2^{40}$ B | ~$10^{12}$ |
| 1 PB | $2^{50}$ B | ~$10^{15}$ |

#### 每个程序员都该知道的延迟数字 Latency numbers every programmer should know（p36）

Dr. Dean 在 **2010** 年给出的典型计算机操作耗时 [1]。部分数字**已过时**（计算机变得更快更强），但仍能给出**快慢的量级感觉**。

**单位换算（原样保留）**：

```
ns = nanosecond, µs = microsecond, ms = millisecond
1 ns = 10^-9 seconds
1 µs = 10^-6 seconds = 1,000 ns
1 ms = 10^-3 seconds = 1,000 µs = 1,000,000 ns
```

> [!warning] 原文缺失标注
> 图 2-1（2020 版可视化延迟数字，**来源：参考文献 [3]**，即 Colin Scott 的交互版延迟图）**未以文本形式提取**。以下为**笔记补充的 Jeff Dean 经典量级**（非原文表格内容）：

| 操作 | 量级 |
|---|---|
| L1 cache reference | 0.5 ns |
| Branch mispredict | 5 ns |
| L2 cache reference | 7 ns |
| Mutex lock/unlock | 100 ns |
| Main memory reference | 100 ns |
| Compress 1K bytes with Zippy | 10 µs |
| Send 1 KB over 1 Gbps network | 10 µs |
| Read 1 MB sequentially from memory | 250 µs |
| Round trip within same datacenter | 500 µs |
| Disk seek | 10 ms |
| Read 1 MB sequentially from network | 10 ms |
| Read 1 MB sequentially from disk | 30 ms |
| Send packet CA → Netherlands → CA | 150 ms |

**分析图 2-1 得出的 5 条结论（原书逐条列出，必须记住）**：

1. **内存快，磁盘慢**（Memory is fast but the disk is slow）；
2. **尽可能避免磁盘 seek**（Avoid disk seeks if possible）；
3. **简单压缩算法很快**（Simple compression algorithms are fast）；
4. **通过互联网发送数据前，尽可能先压缩**（Compress data before sending it over the internet if possible）；
5. **数据中心通常在不同地区，之间传数据要花时间**。

> [!tip] 面试用法
> 这 5 条结论是**所有"优化"类追问的答案库**：问"怎么提速" → 答"加缓存（内存快磁盘慢）/ 顺序写代替随机写（避免 seek）/ 传输前压缩 / 减少跨机房调用"。

#### 可用性数字 Availability numbers（p38）

**高可用（High availability）** = 系统能**持续运行**很长时间的能力，用百分比衡量，**100% 表示 0 停机**。大多数服务落在 **99% 到 100%** 之间。

**SLA（Service Level Agreement，服务等级协议）**：服务提供方与客户之间的协议，**正式定义你将提供的 uptime 水平**。云厂商 **Amazon [4]、Google [5]、Microsoft [6] 都把 SLA 定在 99.9% 或以上**。

**Uptime 传统上按"9 的个数"来衡量，9 越多越好**。

> [!warning] 原文缺失标注
> 语料中 "As shown in **Table 2-3**, the number of nines correlate to the expected system downtime" 的**表格未被提取**。以下为**笔记补充的通用换算**：

| 可用性 | 俗称 | 每年停机 | 每天停机 |
|---|---|---|---|
| 99% | two nines | ~3.65 天 | ~14.4 分钟 |
| 99.9% | three nines | ~8.76 小时 | ~1.44 分钟 |
| 99.99% | four nines | ~52.6 分钟 | ~8.6 秒 |
| 99.999% | five nines | ~5.26 分钟 | ~0.86 秒 |

#### 实例：估算 Twitter 的 QPS 与存储需求（p39）

> [!note] 原书强调
> "Please note the following numbers are **for this exercise only** as they are **not real numbers** from Twitter."（仅用于练习，非真实数据）

**假设（Assumptions）**：

| 假设 | 值 |
|---|---|
| 月活用户 | 300 million（3 亿）|
| 日活比例 | 50% |
| 人均每天发推 | 2 条 |
| 含媒体比例 | 10% |
| 数据保存 | 5 年 |

**估算（Estimations）**：

**QPS 估算**：

- **DAU** = 300 million × 50% = **150 million（1.5 亿）**
- **Tweets QPS** = 150 million × 2 tweets / 24 hour / 3600 seconds = **~3500**
- **峰值 QPS** = 2 × QPS = **~7000**

$$\text{QPS} = \frac{1.5\times10^8 \times 2}{24 \times 3600} \approx 3500,\quad \text{Peak QPS} \approx 2 \times \text{QPS} \approx 7000$$

**单条推文平均大小**：

```
tweet_id   64 bytes
text       140 bytes
media      1 MB
```

**媒体存储估算**：

- 每天媒体存储 = 150 million × 2 × 10% × 1 MB = **30 TB / 天**
- 5 年媒体存储 = 30 TB × 365 × 5 = **~55 PB**

$$\text{Storage/day} = 1.5\times10^8 \times 2 \times 0.1 \times 1\text{MB} = 30\text{ TB}$$
$$\text{Storage/5yr} = 30\text{ TB} \times 365 \times 5 \approx 55\text{ PB}$$

> [!warning] 易错点
> 原书**只估算了媒体存储**，没有估算 `tweet_id + text` 的部分（"We will only estimate media storage here"）。面试时如果你要算文本部分，需自行补充：
> 文本部分 ≈ 150M × 2 × (64 + 140) B ≈ **61 GB/天**（**此为笔记补充，原书未算**）。

#### 估算的 4 条 Tips（p40）

> [!tip] 核心态度
> **Back-of-the-envelope estimation is all about the process. Solving the problem is more important than obtaining results.**（过程比结果重要，面试官测的是解题能力）

| Tip | 要点 |
|---|---|
| **取整与近似** | 面试中不必做复杂数学。例："99987 / 9.1" 直接简化成 **"100,000 / 10"**。**不要求精度**，别浪费宝贵时间 |
| **写下假设** | 把假设写下来，后面可以引用 |
| **标注单位** | 写 "5" 时是 5 KB 还是 5 MB？**写下单位以消除歧义**（"5 MB"）|
| **常考的估算项** | **QPS、峰值 QPS、存储、缓存、服务器数量**等——面试前可以专门练习这些计算 |

> [!question] 自测：第 2 章
> 1. Jeff Dean 对 back-of-the-envelope 的定义？
> 2. 1 byte = ? bits；ASCII 字符占几字节？
> 3. ns / µs / ms 的换算？
> 4. 延迟数字的 5 条结论？
> 5. SLA 是什么？几个 9 对应多少停机时间？主流云厂商 SLA 是多少？
> 6. 重做 Twitter 估算：DAU、QPS、峰值 QPS、媒体日存储、5 年存储分别是多少？
> 7. 估算的 4 条 tips？

---

### 第3章 A Framework for System Design Interviews（p42）

> [!abstract] 本章主线
> 系统设计面试**模拟真实工作场景**：两位同事在一个模糊问题上协作，拿出满足目标的方案。问题开放式、**没有完美答案**。**最终设计远不如设计过程重要**——过程用来展示你的设计能力、捍卫选择、并建设性地回应反馈。
>
> **面试官视角**：首要目标是**准确评估你的能力**，最不想要的是"信号不足、无法给出结论"的无效面试。考察点包括：**协作能力、抗压能力、建设性地化解模糊的能力**，以及**提问能力**（许多面试官专门看这一点）。
>
> **红旗（red flags）**：**过度设计（over-engineering）是很多工程师的真实"疾病"**——沉迷设计纯洁性而忽略权衡，且往往意识不到过度设计系统的**复合成本**。其他红旗还有**思维狭隘（narrow mindedness）、固执（stubbornness）**。

#### 高效系统设计面试的四步流程 A 4-step process（p43）

> [!note] 四步总览（贴在脑门上）
> | 步骤 | 内容 | 45 分钟面试中的时间 |
> |---|---|---|
> | **Step 1** | Understand the problem and establish design scope（理解问题、界定范围）| **3 - 10 分钟** |
> | **Step 2** | Propose high-level design and get buy-in（提出高层设计并取得认可）| **10 - 15 分钟** |
> | **Step 3** | Design deep dive（设计深挖）| **10 - 25 分钟** |
> | **Step 4** | Wrap up（收尾）| **3 - 5 分钟** |

##### Step 1 - 理解问题并界定设计范围（p43）

> [!tip] 全书最著名的比喻：DON'T be like Jimmy
> 老师问"老虎为什么吼？"，Jimmy 立刻举手："因为它饿了！"——**考满分、反应最快的那个孩子**。
> **在系统设计面试里，不假思索地抢答不加分**。在没有充分理解需求的情况下作答是**巨大的红旗**，因为**这不是一场知识竞赛（not a trivia contest），没有正确答案**。
> **慢下来，深入思考，提问以澄清需求与假设**。

**正确姿势**：

- 不要直接跳进去给方案；**放慢节奏、深度思考、提问澄清**；
- 提问后，面试官**要么直接回答**，要么**让你自己做假设**——若是后者，**把假设写到白板/纸上**，后面可能要用；
- 工程师最重要的技能之一就是**提出正确的问题、做出恰当的假设、收集构建系统所需的全部信息**。别怕提问。

**该问什么问题（原书列清单）**：

1. What specific features are we going to build?（要构建哪些具体功能？）
2. How many users does the product have?（产品有多少用户？）
3. How fast does the company anticipate to scale up? What are the anticipated scales in **3 months, 6 months, and a year**?（公司预期多快扩容？3 个月/6 个月/1 年的预期规模？）
4. What is the company's technology stack? What existing services you might leverage to simplify the design?（公司技术栈？有哪些现成服务可以复用？）

**示例对话（设计 news feed，原样保留问答结构）**：

| 候选人 | 面试官 |
|---|---|
| Is this a mobile app? Or a web app? Or both? | **Both.** |
| What are the most important features for the product? | Ability to make a post and see friends' news feed. |
| Is the news feed sorted in reverse chronological order or a particular order?（举例：亲密朋友的帖子权重高于群组）| To keep things simple, let us assume the feed is sorted by **reverse chronological order**. |
| How many friends can a user have? | **5000** |
| What is the traffic volume? | **10 million DAU** |
| Can feed contain images, videos, or just text? | It can contain media files, including both images and videos. |

> [!note] 这 6 个问答就是 Step 1 的标准模板
> 记住问的维度：**端（web/mobile）→ 核心功能 → 排序/业务规则 → 关系规模（好友数）→ 流量规模（DAU）→ 内容类型（是否含媒体）**。最后一个直接决定存储估算要不要算媒体。

##### Step 2 - 提出高层设计并取得认可（p44）

**目标**：开发一个高层设计，并与面试官就设计**达成一致**。过程中要**与面试官协作**。

| 动作 | 要点 |
|---|---|
| 画出初始蓝图并**征求反馈** | **把面试官当队友**，很多好面试官喜欢参与讨论 |
| **画方块图**，标出关键组件 | 客户端（mobile/web）、API、Web 服务器、数据存储、缓存、**CDN**、[[消息队列]] 等 |
| **做估算**验证蓝图是否满足规模约束 | **要出声思考（think out loud）**；在深入之前先和面试官确认是否需要做估算 |
| 走几个**具体用例（concrete use cases）** | 有助于框定高层设计，也**很可能帮你发现尚未考虑的边界情况** |

> [!note] API 端点与数据库 schema 要不要在这一步给？
> **取决于题目**：像"Design Google search engine"这种大题，这一步给 API/schema **太底层了**；而像"设计一个多人扑克游戏的后端"则**合适**。要**与面试官沟通**。

**示例：news feed 的高层设计**（第 11 章详解）

设计分成**两条流**：

- **Feed publishing（发贴流）**：用户发帖 → 数据写入 cache/数据库 → 帖子被填充（populate）到好友的信息流中；
- **Newsfeed building（信息流构建流）**：信息流由**好友的帖子按时间倒序聚合**而成。

> [!info] 建议复习原书图表：第 45 页 - 图 3-1 / 图 3-2
> 图 3-1 是 feed publishing 的高层设计，图 3-2 是 newsfeed building 的高层设计。核心结论：**信息流系统天然是"写路径"与"读路径"两条独立流程**，后面第 11 章的 fan-out 推/拉之争正是围绕这两条流展开。

##### Step 3 - 设计深挖（p46）

进入这一步时，你和面试官**应该已经**：

- 就**总体目标与功能范围**达成一致；
- 画出**整体设计的高层蓝图**；
- 就高层设计**获得了面试官反馈**；
- 基于反馈**初步有了深挖重点方向的想法**。

**做法**：与面试官一起**识别架构中各组件并排定优先级**。

> [!warning] 每场面试都不一样，看面试官暗示
> - 有时面试官暗示她**喜欢聚焦高层设计**；
> - 有时（**资深候选人**面试）讨论会集中在**系统性能特征**上，很可能聚焦**瓶颈与资源估算**；
> - 大多数情况下，她希望你**深挖某些组件的细节**。

**原书举的两个深挖点**：

- **URL shortener** → 深挖**把长 URL 转成短 URL 的哈希函数设计**；
- **Chat system** → 深挖**如何降低延迟**、**如何支持在线/离线状态**。

> [!warning] 时间管理是 essential
> 很容易被细枝末节带跑，而这些细节**并不能展示你的能力**。要**带着"信号"去展示**。
> **反面例子**：在系统设计面试里详细讲 **Facebook 的 EdgeRank 排序算法**——**占用大量宝贵时间，且不能证明你设计可扩展系统的能力**。

**示例（news feed 深挖）**：深挖两个最重要的用例

1. **Feed publishing**（发贴）
2. **News feed retrieval**（信息流读取）

> [!info] 建议复习原书图表：第 47-48 页 - 图 3-3 / 图 3-4
> 分别是 feed publishing 与 news feed retrieval 的详细设计（第 11 章详解）。核心结论：**深挖要落在"最核心的两个用例"上，而不是面面俱到**。

##### Step 4 - 收尾（p49）

最后一步，面试官可能追问，也可能给你自由讨论的空间。可走的方向：

| 方向 | 要点 |
|---|---|
| **识别系统瓶颈并讨论潜在改进** | **永远不要说你的设计已经完美、无可改进**。总有可以改进的地方——这是展示**批判性思维**、留下好印象的绝佳机会 |
| **简要回顾你的设计** | 尤其当你提了多个方案时，**刷新面试官记忆**很有用（长面试之后）|
| **错误场景** | 服务器故障、网络中断等 |
| **运维问题** | 如何监控指标与错误日志？如何**上线（roll out）**系统？ |
| **应对下一级规模** | 例如：当前设计支持 100 万用户，要支持 1000 万需要做什么改动？ |
| **若时间更多，还会做哪些优化** | 提出其他改进点 |

#### Dos and Don'ts（p50）

> [!note] Dos（要做的，逐字记）
> - **Always ask for clarification.** Do not assume your assumption is correct.（总是请求澄清，别假设你的假设是对的）
> - Understand the requirements of the problem.（理解问题需求）
> - **There is neither the right answer nor the best answer.** 为年轻初创公司设计的方案，与为拥有百万用户的成熟公司设计的方案**不同**。确保你理解需求。
> - **Let the interviewer know what you are thinking.** Communicate with your interviewer.（让面试官知道你在想什么）
> - **Suggest multiple approaches if possible.**（尽可能提出多种方案）
> - 一旦就蓝图达成一致，**逐个组件深入细节**；**先设计最关键的组件**。
> - **Bounce ideas off the interviewer.**（向面试官抛想法）一个好面试官会**像队友一样**和你协作。
> - **Never give up.**（永不放弃）

> [!warning] Don'ts（不要做的，逐字记）
> - **Don't be unprepared for typical interview questions.**
> - **Don't jump into a solution without clarifying the requirements and assumptions.**
> - **Don't go into too much detail on a single component in the beginning.** 先给高层设计，再下钻。
> - **If you get stuck, don't hesitate to ask for hints.**
> - **Again, communicate. Don't think in silence.**
> - **Don't think your interview is done once you give the design.** 面试官说结束才算结束。**尽早、频繁地征求反馈**。

> [!question] 自测：第 3 章
> 1. 四步法每步做什么？45 分钟内分别分配多少时间？
> 2. Jimmy 的故事说明什么？
> 3. Step 1 该问的 4 类问题？news feed 示例的 6 个问答？
> 4. Step 2 要不要给 API 和 schema？判断标准是什么？
> 5. Step 3 深挖时，URL shortener 和 chat system 各该深挖什么？EdgeRank 为什么不该讲？
> 6. Step 4 的 6 个方向？为什么不能说"我的设计很完美"？
> 7. Dos 和 Don'ts 各背 5 条。
> 8. 面试官眼中的红旗有哪些？过度设计的代价是什么？

---

## 第二部分：核心基础设施组件（第 4-7 章）

### 第4章 Design a Rate Limiter（p51）

> [!abstract] 本章主线
> [[限流]]（rate limiter）在网络系统中用于控制**客户端或服务发出的流量速率**。在 HTTP 世界里，它限制**指定时间段内**允许的客户端请求数；超过阈值，多余调用**全部被阻断**。
> 全程走四步法：Step1 澄清（客户端还是服务端？按 IP 还是 user ID？规模？分布式？独立服务还是嵌在应用代码里？）→ Step2 高层（中间件 / API 网关 + Redis 计数器）→ Step3 深挖（5 种算法、规则存储、429 处理、分布式竞态与同步、性能优化、监控）→ Step4 收尾（hard/soft、不同层级的限流、客户端如何避免被限流）。

**限流的真实业务例子（原书 3 条）**：

- 一个用户**每秒最多发 2 条帖子**；
- 同一个 IP 地址**每天最多创建 10 个账号**；
- 同一设备**每周最多领取 5 次奖励**。

**为什么需要限流（3 大收益，逐字记）**：

| 收益 | 说明 + 真实数字 |
|---|---|
| **防止 DoS 攻击导致的资源耗尽**（resource starvation）[1] | 几乎所有大厂 API 都强制某种限流：**Twitter 限制 3 小时内最多 300 条推文** [2]；**Google Docs API 默认限制：读请求 300 次/用户/60 秒** [3] |
| **降低成本** | 限制多余请求 = 更少服务器 + 把资源留给高优先级 API。对**按调用次数计费**的外部 API 尤其重要，例如：查信用（check credit）、付款（make a payment）、取健康档案（retrieve health records）|
| **防止服务器过载** | 过滤掉由**机器人或用户不当行为**产生的多余请求 |

#### Step 1 - 理解问题并界定设计范围（p52）

**模拟对话（原样保留）**：

| 候选人 | 面试官 |
|---|---|
| What kind of rate limiter are we going to design? Is it a client-side rate limiter or server-side API rate limiter? | Great question. We focus on the **server-side API rate limiter**. |
| Does the rate limiter throttle API requests based on IP, the user ID, or other properties? | The rate limiter should be **flexible enough to support different sets of throttle rules**. |
| What is the scale of the system? Is it built for a startup or a big company with a large user base? | The system must be able to handle a **large number of requests**. |
| Will the system work in a distributed environment? | **Yes.** |
| Is the rate limiter a separate service or should it be implemented in application code? | It is a **design decision up to you**. |

**需求汇总（Requirements，6 条）**：

1. **Accurately limit excessive requests**（准确限制过量请求）
2. **Low latency**——限流器**不应拖慢 HTTP 响应时间**
3. **Use as little memory as possible**（尽可能少用内存）
4. **Distributed rate limiting**——限流器要能被**多台服务器/多个进程共享**
5. **Exception handling**——请求被限流时向用户**展示清晰的异常**
6. **High fault tolerance**——限流器自身出问题（如缓存服务器下线）时，**不影响整个系统**

#### Step 2 - 提出高层设计并取得认可（p53）

##### 限流器放在哪里 Where to put the rate limiter?（p53）

| 方案 | 评价 |
|---|---|
| **客户端实现** | **客户端是不可靠的执行限流的地方**：请求容易被恶意行为者伪造（forged），而且**我们可能无法控制客户端的实现** |
| **服务端实现**（图 4-1）| 放在 API 服务器端 |
| **限流中间件**（图 4-2）| 不在 API 服务器里做，而是**创建一个限流中间件**来限流——原书推荐的设计 |

**图 4-3 的例子（必须记住）**：假设 API 允许**每秒 2 个请求**，客户端 1 秒内发 3 个请求：

```
第 1 个请求 → 路由到 API 服务器 ✓
第 2 个请求 → 路由到 API 服务器 ✓
第 3 个请求 → 被限流中间件拦截，返回 HTTP 429
```

> [!note] HTTP 429
> **HTTP 429 响应状态码表示用户发送了过多请求**（indicates a user has sent too many requests）。

##### API 网关 API gateway（p54）

云微服务（cloud microservices）[4] 广泛流行，**限流通常在一个叫 API 网关的组件里实现**。**API gateway 是一种全托管服务**，支持：

- rate limiting（限流）
- SSL termination（SSL 终结）
- authentication（认证）
- IP whitelisting（IP 白名单）
- servicing static content（提供静态内容）

> [!warning] 服务端 vs 网关，没有绝对答案
> 原书明确："There is no absolute answer. It depends on your company's current technology stack, engineering resources, priorities, goals, etc."

**4 条取舍准则**：

| 准则 | 说明 |
|---|---|
| 评估现有技术栈 | 编程语言、缓存服务等；确保当前语言在服务端实现限流是**高效的** |
| 确定符合业务需求的算法 | 全部自己实现 → **对算法有完全控制**；用第三方网关 → **选择可能受限** |
| 已有微服务 + API 网关 | 如果网关已在做认证、IP 白名单等，**可以把限流器加到 API 网关** |
| 自建成本 | **自研限流服务要花时间**；工程资源不足时，**商业 API 网关是更好的选择** |

##### 限流算法总览 Algorithms for rate limiting（p54）

> [!note] 原书定位
> "Even though this chapter does not focus on algorithms, understanding them at high-level helps to choose the right algorithm or combination of algorithms to fit our use cases."
> 5 种算法：**Token bucket / Leaking bucket / Fixed window counter / Sliding window log / Sliding window counter**

##### 令牌桶 Token bucket（p54）

**地位**：**应用最广泛的限流算法**，简单、易于理解，**Amazon [5] 和 Stripe [6] 都用它限流**。

**工作流程**：

1. 令牌桶是一个**有预定义容量（capacity）的容器**，令牌**按预设速率周期性放入**；**桶满后不再添加**。
2. 图 4-4 示例：**容量 = 4**，refiller **每秒放 2 个令牌**；桶满时多余令牌**溢出（overflow）**。
3. **每个请求消耗 1 个令牌**。请求到达时检查桶中是否有足够令牌。
4. **令牌够** → 每个请求取走 1 个令牌，请求放行；**令牌不够** → 请求被丢弃（dropped）。

**两个参数**：

| 参数 | 含义 |
|---|---|
| **Bucket size** | 桶中允许的最大令牌数 |
| **Refill rate** | 每秒放入桶中的令牌数 |

**需要多少个桶？（高频追问）**：

| 场景 | 桶的数量 |
|---|---|
| 一个用户允许「每秒 1 帖、每天加 150 个好友、每秒点赞 5 次」 | **每个用户需要 3 个桶** |
| 按 IP 地址限流 | **每个 IP 地址一个桶** |
| 系统允许每秒最多 10,000 个请求 | 用一个**全局桶（global bucket）**共享 |

| Pros | Cons |
|---|---|
| 易于实现 | **两个参数（桶大小、补充速率）可能很难调好**（challenging to tune them properly）|
| **内存高效** | |
| **允许短时间突发流量**——只要还有令牌就能通过 | |

> [!info] 建议复习原书图表：第 55-56 页 - 图 4-4 / 4-5 / 4-6
> 图 4-4 是容量 4、每秒补 2 个令牌的桶；图 4-5 是取令牌过程；图 4-6 是桶大小 4、补充速率 4/分钟的时序。核心结论：**令牌桶 = "匀速攒额度 + 允许突发"，这是它能成为业界首选的原因**。

##### 漏桶 Leaking bucket（p58）

**与令牌桶的区别**：令牌桶是"取令牌放行"，漏桶是**请求以固定速率被处理**，通常用 **FIFO 队列**实现。

**算法**：

1. 请求到达，检查**队列是否满**；不满 → 加入队列；
2. 队列满 → **请求被丢弃**；
3. **请求以固定间隔从队列取出并处理**。

**两个参数**：

| 参数 | 含义 |
|---|---|
| **Bucket size** | 等于**队列大小**；队列保存待以固定速率处理的请求 |
| **Outflow rate** | 定义**固定速率下每秒能处理多少请求** |

> [!note] 真实用例
> **Shopify（电商公司）使用 leaky bucket 做限流** [7]。

| Pros | Cons |
|---|---|
| 队列大小有限 → **内存高效** | **突发流量会用旧请求填满队列**，若来不及处理，**新请求反而被限流**（这是与令牌桶最关键的行为差异）|
| 请求按固定速率处理 → 适合**需要稳定流出速率**的场景 | 两个参数同样不易调优 |

> [!warning] 面试对比题：Token bucket vs Leaking bucket
> 两者都是"桶 + 两个参数"，但语义相反：
> - **Token bucket**：桶里放**令牌**，请求**取令牌**，**允许突发**（桶里攒的令牌可一次花掉）；
> - **Leaking bucket**：桶里放**请求**，以固定速率**漏出处理**，**不允许突发**，输出永远匀速。

##### 固定窗口计数器 Fixed window counter（p58）

**算法**：

1. 把时间线切分成**固定大小的时间窗口**，**每个窗口配一个计数器**；
2. 每个请求把计数器 **+1**；
3. 计数器达到**预定义阈值** → 新请求被丢弃，**直到下一个时间窗口开始**。

> [!warning] 致命缺陷（图 4-9，必须会讲）
> **窗口边界的突发流量会让通过的请求数超过配额。**
> 例子：系统允许**每分钟最多 5 个请求**，配额在"整分钟"重置。
> - 2:00:00 ~ 2:01:00 之间 **5 个请求**；
> - 2:01:00 ~ 2:02:00 之间 **5 个请求**；
> - 但在 **2:00:30 ~ 2:01:30 这个一分钟窗口内，通过了 10 个请求** —— **是允许量的 2 倍**。

| Pros | Cons |
|---|---|
| 内存高效 | **窗口边界的流量尖峰会让超过配额的请求通过** |
| 易于理解 | |
| 在单位时间窗口末尾重置配额，**契合某些业务场景** | |

##### 滑动窗口日志 Sliding window log（p60）

**修复固定窗口的边界问题**。

**算法**：

1. 算法**记录请求的时间戳**；时间戳数据通常存在缓存里，例如 **Redis 的 sorted sets（有序集合）** [8]；
2. 新请求到来 → **移除所有过期时间戳**（定义为**早于当前时间窗口起点**的时间戳）；
3. 把新请求的时间戳**加入日志**；
4. **日志大小 ≤ 允许数量** → 接受；否则拒绝。

**图 4-10 的例子（限流器允许每分钟 2 个请求）**（原书用可读时间代替 Linux 时间戳以便阅读）：

| 时间 | 动作 | 日志大小 | 结果 |
|---|---|---|---|
| 1:00:01 | 日志为空，插入 1:00:01 | 1 | **允许** |
| 1:00:30 | 插入 1:00:30 | 2（不超过 2）| **允许** |
| 1:00:50 | 插入 1:00:50 | 3（> 2）| **拒绝**——但**该时间戳仍留在日志中** |
| 1:01:40 | [1:00:40, 1:01:40) 为新窗口，1:00:01 与 1:00:30 过期被移除 | 2 | **接受** |

| Pros | Cons |
|---|---|
| **限流非常精确**——**任意滚动窗口内都不会超限** | **消耗大量内存**，因为**即使请求被拒绝，其时间戳仍可能被存着** |

##### 滑动窗口计数器 Sliding window counter（p61）

**混合方案**：结合 fixed window counter 与 sliding window log。

**公式（核心，必须背）**：

$$\text{滚动窗口请求数} = \text{当前窗口请求数} + \text{上一窗口请求数} \times \text{滚动窗口与上一窗口的重叠百分比}$$

**图 4-11 的例子**：限流器允许**每分钟最多 7 个请求**；上一分钟 5 个请求，当前分钟 3 个请求；新请求在**当前分钟的 30% 位置**到达：

```
3 + 5 * 70% = 3 + 5 * 0.7 = 6.5 请求
向下取整 → 6
因为上限是 7，所以当前请求放行；但再收 1 个请求就会达到上限。
```

> [!warning] 原文笔误标注
> 原书此处写作 "3 + 5 * **0.7%** = 6.5 request" —— **"0.7%" 应为 "70%（即 0.7）"**：30% 位置对应与上一窗口 **70% 的重叠**，代入 0.7% 会得到 3.035 而非 6.5。**原文此处存在笔误，本笔记按正确语义（0.7）记录**。

> [!note] 另一种实现
> 原书说滑动窗口计数器**有两种实现方式**，本章只讲了一种，另一种见参考文献 [9]（Medium: *System Design — Rate limiter and Data modelling*）。

| Pros | Cons |
|---|---|
| **平滑流量尖峰**——速率基于上一窗口的平均速率 | **只适用于不那么严格的回看窗口（not-so-strict look back window）**；它是**近似值**，因为**假设上一窗口的请求是均匀分布的** |
| **内存高效** | |

> [!note] 反直觉的好消息（Cloudflare 实验数据）
> 这个近似问题**可能没看起来那么糟**：**Cloudflare [10] 的实验显示，在 4 亿个请求中只有 0.003% 的请求被错误放行或错误限流**。

**5 种算法横向对比（复习速查表）**：

| 算法 | 内存 | 精确度 | 允许突发 | 关键参数 | 代表用户 |
|---|---|---|---|---|---|
| Token bucket | 低 | 中 | ✅ | bucket size + refill rate | Amazon、Stripe |
| Leaking bucket | 低（队列有界）| 中 | ❌（匀速流出）| bucket size(=queue) + outflow rate | Shopify |
| Fixed window counter | 低 | **差（边界翻倍）** | 边界处可翻倍 | window size + threshold | — |
| Sliding window log | **高**（存时间戳）| **最高**（任意滚动窗口不超限）| ❌ | window size + threshold | Redis sorted sets |
| Sliding window counter | 低 | 近似（近似误差经验值 0.003%）| 平滑 | window size + threshold | Cloudflare |

##### 高层架构 High-level architecture（p62）

**基本思想**：高层上需要一个**计数器**来记录来自同一用户 / IP 等的请求数；**计数器超过上限 → 拒绝**。

> [!note] 计数器存哪儿？
> **不要用数据库**（磁盘访问慢）。**选内存缓存**，因为它快且**支持基于时间的过期策略**。
> **Redis [11] 是实现限流的热门选择**，它提供两个命令：
> - **INCR**：把存储的计数器 +1
> - **EXPIRE**：给计数器设超时；超时后**计数器被自动删除**

**图 4-12 的高层架构流程**：

1. 客户端向**限流中间件**发请求；
2. 中间件从 Redis 中**对应桶**取出计数器，检查**是否已达上限**；
3. **已达上限** → 请求被拒绝；
4. **未达上限** → 请求发往 API 服务器；同时系统**递增计数器并写回 Redis**。

#### Step 3 - 设计深挖（p64）

图 4-12 的高层设计**没有回答两个问题**：

1. 限流规则**如何创建**？规则**存在哪里**？
2. **被限流的请求如何处理**？

##### 限流规则 Rate limiting rules（p64）

> [!note] 真实案例
> **Lyft 开源了他们的限流组件** [12]（github.com/lyft/ratelimit）。

**例子 1（原样保留配置）**：

```yaml
domain: messaging
descriptors:
  - key: message_type
    Value: marketing
    rate_limit:
      unit: day
      requests_per_unit: 5
```

含义：**系统被配置为每天最多允许 5 条营销消息**。

**例子 2（原样保留配置）**：

```yaml
domain: auth
descriptors:
  - key: auth_type
    Value: login
    rate_limit:
      unit: minute
      requests_per_unit: 5
```

含义：**客户端 1 分钟内不允许登录超过 5 次**。

> [!note] 存储
> **规则通常写在配置文件里，保存在磁盘上**（Rules are generally written in configuration files and saved on disk）。

##### 超出限流怎么办 Exceeding the rate limit（p64）

- API 返回 **HTTP 429（too many requests）** 给客户端；
- 视用例而定，**可以把被限流的请求排队稍后处理**。例如：**某些订单因系统过载被限流，可以先把订单留着稍后处理**。

##### 限流响应头 Rate limiter headers（p64）

**客户端如何知道自己被限流了？还允许多少个请求？** 答案在 HTTP 响应头里：

| Header | 含义 |
|---|---|
| **X-Ratelimit-Remaining** | 当前窗口内**剩余的允许请求数** |
| **X-Ratelimit-Limit** | 客户端**每个时间窗口可以调用多少次** |
| **X-Ratelimit-Retry-After** | **需要等待多少秒**才能再次请求而不被限流 |

用户发送过多请求时，返回 **429 too many requests 错误** + **X-Ratelimit-Retry-After 头**。

##### 详细设计 Detailed design（p65）

**图 4-13 的详细设计流程**：

1. **规则存在磁盘上**；**worker 频繁从磁盘拉取规则并存入缓存**；
2. 客户端请求先到**限流中间件**；
3. 中间件**从缓存加载规则**，并**从 Redis 缓存取计数器和上次请求时间戳**。据此判断：
   - **未被限流** → 转发给 API 服务器；
   - **被限流** → 返回 **429**；同时请求**要么被丢弃，要么被转发到队列**。

##### 分布式环境下的限流器（p66）

单服务器上实现限流不难；**扩展到多服务器 + 并发线程是另一回事**。两大挑战：

- **Race condition（竞态条件）**
- **Synchronization issue（同步问题）**

**竞态条件（图 4-14）**：

限流的高层操作是：

1. 从 Redis **读**计数器值；
2. 检查 `(counter + 1)` 是否超过阈值；
3. 若未超过，在 Redis 中把计数器 **+1**。

> [!warning] 竞态具体过程（必须能复述）
> 假设 Redis 中计数器值为 **3**。若两个请求在**任何一方写回之前**并发地读到计数器值，各自都会 +1 并写回，**都不检查另一个线程**。两个请求（线程）都认为自己得到了正确的计数器值 **4**，但**正确的计数器值应该是 5**。

**解法**：

- **锁（Locks）**是最显而易见的解法，但**会显著拖慢系统**；
- 常用两种策略：**Lua script** [13] 与 **Redis 的 sorted sets 数据结构** [8]（见参考文献）。

**同步问题（图 4-15）**：

- 要支持百万用户，**一个限流服务器可能不够**；
- 多个限流服务器时**必须同步**：client 1 发到 limiter 1，client 2 发到 limiter 2；由于 **Web 层是无状态的，客户端可能把请求发到不同的限流器**（图 4-15 右侧）；
- **若不同步，limiter 1 就没有 client 2 的任何数据 → 限流器无法正常工作**。

| 解法 | 评价 |
|---|---|
| **sticky sessions**（让客户端固定打到同一个限流器）| **不可取**：**既不具可扩展性也不灵活**（neither scalable nor flexible）|
| **使用 Redis 等集中式数据存储**（图 4-16）| **更好的方案** |

##### 性能优化 Performance optimization（p67）

| 方向 | 要点 |
|---|---|
| **多数据中心部署** | 对限流器至关重要，因为**离数据中心远的用户延迟很高**。云厂商在全球建了很多**边缘服务器（edge server）**位置：**截至 2020-05-20，Cloudflare 有 194 个地理分布的边缘服务器** [14]；流量**自动路由到最近的边缘服务器**以降低延迟 |
| **用最终一致性模型同步数据** | 若不清楚 eventual consistency，参考**第 6 章「Consistency」小节** |

##### 监控 Monitoring（p68）

限流器上线后，**收集分析数据以检查限流器是否有效**很重要。主要想确认：

- **限流算法是否有效**；
- **限流规则是否有效**。

**两个真实场景（原书举例）**：

1. **规则太严格** → 大量**合法请求被丢弃** → 需要**把规则放宽一点**；
2. **突发流量（如 flash sales 闪购）时限流器失效** → 可以**换一个支持突发流量的算法**——**Token bucket 非常适合这里**。

> [!tip] 为什么是 token bucket？
> 因为 token bucket 的 Cons 只是"参数不好调"，而它的 **Pros 明确包含"允许短时突发流量"**——正好对应 flash sale 场景。这是"根据监控结论反推算法选型"的标准答法。

#### Step 4 - 收尾（p69）

**额外可谈的点（时间允许时）**：

| 话题 | 内容 |
|---|---|
| **Hard vs soft rate limiting** | **Hard**：请求数**不能超过阈值**；**Soft**：请求**可以在短时间内超过阈值** |
| **不同层级的限流** | 本章只讲了**应用层（HTTP：第 7 层）**的限流。其实**其他层也可以限流**，例如用 **Iptables [15] 按 IP 地址限流（IP：第 3 层）** |
| **如何避免被限流（客户端最佳实践）** | ① 使用**客户端缓存**避免频繁调用 API；② **了解限额**，不要在短时间内发太多请求；③ 包含**捕获异常/错误的代码**，让客户端能**优雅恢复**；④ 重试逻辑中**加入足够的退避时间（back off time）** |

> [!note] OSI 七层模型（原书注释，原样保留）
> Layer 1: Physical layer（物理层）
> Layer 2: Data link layer（数据链路层）
> Layer 3: Network layer（网络层）
> Layer 4: Transport layer（传输层）
> Layer 5: Session layer（会话层）
> Layer 6: Presentation layer（表示层）
> Layer 7: Application layer（应用层）

> [!question] 自测：第 4 章
> 1. 限流的 3 大收益？Twitter 与 Google Docs 的真实限额是多少？
> 2. 限流的 6 条需求？
> 3. 限流器放客户端为什么不靠谱？API 网关支持哪些功能？服务端 vs 网关的 4 条取舍准则？
> 4. HTTP 429 是什么？三个 X-Ratelimit-* 头分别什么意思？
> 5. 5 种算法的原理、参数、pros/cons 各说一遍；固定窗口的边界问题举例；滑动窗口计数的公式与 Cloudflare 的 0.003% 数据。
> 6. Redis 的 INCR / EXPIRE 怎么用？高层架构 4 步流程？
> 7. 竞态条件的具体例子（3 → 4 还是 5）？两种解法？为什么不用锁？
> 8. 同步问题为什么 sticky session 不可取？更好的方案是什么？
> 9. 性能优化两个方向？Cloudflare 有多少边缘服务器（哪个日期）？
> 10. Hard vs soft？第 3 层与第 7 层限流？客户端避免被限流的 4 条最佳实践？

---

### 第5章 Design Consistent Hashing（p71）

> [!abstract] 本章主线
> 要实现**水平扩容**，关键是把请求/数据**高效且均匀**地分布到各服务器上。**一致性哈希**（consistent hashing）就是达成这个目标的常用技术。
> 全章结构：**rehashing problem（取模的痛点）→ 一致性哈希（hash space / hash ring / hash servers / hash keys / server lookup / 加节点 / 删节点）→ 基础方案的两个问题 → 虚拟节点 → 如何定位受影响的 key → wrap up（收益 + 真实应用）**。

#### 再哈希问题 The rehashing problem（p72）

若有 **n 台缓存服务器**，常见的负载均衡哈希方法是：

```
serverIndex = hash(key) % N        # N 是服务器池的大小
```

**表 5-1 的例子**：4 台服务器 + 8 个 string key（含各自哈希）。取服务器时做 `f(key) % 4`——例如 `hash(key0) % 4 = 1` 表示客户端必须联系 **server 1** 取缓存数据。

> [!warning] 问题出在"服务器数量变化"时
> 这个方法**只在服务器池大小固定、且数据分布均匀时才好用**。一旦**加服务器或删服务器**就出问题：
> 若 **server 1 下线**，服务器池变成 3 台。**用同一个哈希函数，key 的哈希值不变**；但**取模的基数从 4 变成 3，得到的服务器下标就变了**（表 5-2：`hash % 3`）。

> [!info] 建议复习原书图表：第 73-74 页 - 图 5-1 / 图 5-2 与表 5-1 / 表 5-2
> 图 5-2 显示：**大部分 key 都被重新分布了，而不只是原本存在 server 1 上的那些**。核心结论：**server 1 下线 → 大多数缓存客户端会连到错误的服务器去取数据 → 引发 cache miss 风暴（a storm of cache misses）**。这是 **一致性哈希** 要解决的核心问题。

#### 一致性哈希 Consistent hashing（p75）

**Wikipedia 定义（原文引用）**：

> "Consistent hashing is a special kind of hashing such that when a hash table is re-sized and consistent hashing is used, **only k/n keys need to be remapped on average**, where k is the number of keys, and n is the number of slots. In contrast, in most traditional hash tables, a change in the number of array slots causes **nearly all keys to be remapped**."

$$\text{平均只需重映射的 key 数} = \frac{k}{n}\quad(k=\text{key 总数},\ n=\text{slot 数})$$

##### 哈希空间与哈希环 Hash space and hash ring（p75）

- 假设用 **SHA-1** 作为哈希函数 $f$，输出范围是 $x_0, x_1, \dots, x_n$；
- **密码学中 SHA-1 的哈希空间是 0 到 $2^{160}-1$**：$x_0$ 对应 0，$x_n$ 对应 $2^{160}-1$，中间所有哈希值落在两者之间（图 5-3）；
- **把两端接起来，就得到一个哈希环（hash ring）**（图 5-4）。

$$\text{SHA-1 hash space}:\ [0,\ 2^{160}-1]$$

##### 哈希服务器 Hash servers（p75）

用**同一个哈希函数 $f$**，把服务器**按服务器 IP 或名字**映射到环上（图 5-5：4 台服务器映射到哈希环）。

##### 哈希键 Hash keys（p76）

> [!note] 关键区别
> 这里用的哈希函数**与"rehashing problem"里的不同**，而且**没有取模操作（no modular operation）**。图 5-6 中 4 个缓存 key（key0~key3）被哈希到哈希环上。

##### 服务器查找 Server lookup（p77）

**规则**：要确定一个 key 存在哪台服务器上，**从 key 在环上的位置顺时针走，直到遇到一台服务器**。

图 5-7 的结果：

| key | 顺时针遇到的服务器 |
|---|---|
| key0 | server 0 |
| key1 | server 1 |
| key2 | server 2 |
| key3 | server 3 |

##### 添加服务器 Add a server（p77）

按上述逻辑，**加一台新服务器只需重分布一小部分 key**。

**图 5-8 的例子**：加入 **server 4** 后，**只有 key0 需要重分布**，k1、k2、k3 留在原服务器。

逻辑细节：**加 server 4 之前 key0 在 server 0**；加完之后，从 key0 的位置**顺时针遇到的第一台服务器变成 server 4**，所以 key0 改存到 server 4。

##### 移除服务器 Remove a server（p78）

**图 5-9 的例子**：移除 server 1 时，**只有 key1 需要重映射到 server 2**，其余 key 不受影响。

> [!info] 建议复习原书图表：第 77-78 页 - 图 5-7 / 5-8 / 5-9
> 核心结论：**加/删节点时，只有"该节点与逆时针方向前一个节点之间"的那一段 key 需要迁移**——这正是 $\frac{k}{n}$ 这个公式的几何解释。

#### 基础方案的两个问题 Two issues in the basic approach（p79）

一致性哈希由 **MIT 的 Karger 等人提出** [1]。基础步骤：

1. 用**均匀分布的哈希函数**把服务器和 key 映射到环上；
2. 从 key 位置**顺时针**走，找到环上第一台服务器，即为该 key 的归属。

**两个问题**：

| 问题 | 描述 |
|---|---|
| **① 分区大小不可能保持一致** | **partition（分区）= 相邻服务器之间的哈希空间**。考虑到服务器可以增删，**无法让所有服务器的分区大小相同**——某些分区可能**非常小或相当大**。图 5-10：若 **s1 被移除，s2 的分区变成 s0 和 s3 的 2 倍大** |
| **② key 在环上可能分布不均** | 例如服务器被映射到图 5-11 的位置时，**大部分 key 都存在 server 2 上**，而 **server 1 和 server 3 没有数据** |

> [!note] 解法
> 一个叫**虚拟节点（virtual nodes）或副本（replicas）**的技术用来解决这两个问题。

#### 虚拟节点 Virtual nodes（p80）

**定义**：虚拟节点**指向真实节点**，**每台服务器在环上由多个虚拟节点表示**。

**图 5-12 的例子**：server 0 和 server 1 **各有 3 个虚拟节点**（3 是随意选的；**真实系统中虚拟节点数量大得多**）：

```
server 0 → s0_0, s0_1, s0_2
server 1 → s1_0, s1_1, s1_2
```

- 有了虚拟节点，**每台服务器负责多个分区**；
- 标 **s0** 的分区（边）由 server 0 管理，标 **s1** 的由 server 1 管理；
- **查找方式不变**：从 key 位置顺时针走，找到**遇到的第一个虚拟节点**。图 5-13：k0 顺时针遇到的第一个虚拟节点是 **s1_1** → 归属 **server 1**。

**虚拟节点数量的定量结论（高频考点）**：

| 虚拟节点数 | 标准差（相对均值） |
|---|---|
| **100** | **10%** |
| **200** | **5%** |

> [!note] 原理与权衡
> - **虚拟节点越多，key 分布越均衡**，因为**标准差变小**（标准差衡量数据的分散程度）；
> - 以上数据来自在线研究 [2]（tom-e-white.com 的 *Consistent Hashing*）；
> - **代价**：**需要更多空间存储虚拟节点的数据**。这是一个 **tradeoff**，可以**调节虚拟节点数量以适配系统需求**。

#### 找出受影响的 key Find affected keys（p82）

加/删服务器时，一部分数据需要重分布。**如何找到需要重分布的范围？**

| 操作 | 受影响范围（图） |
|---|---|
| **添加 server 4**（图 5-14）| 从 **s4（新加的节点）**开始**逆时针**走，直到遇到一台服务器（**s3**）。因此**位于 s3 和 s4 之间的 key 需要重分布到 s4** |
| **移除 s1**（图 5-15）| 从 **s1（被移除的节点）**开始**逆时针**走，直到遇到一台服务器（**s0**）。因此**位于 s0 和 s1 之间的 key 必须重分布到 s2** |

> [!warning] 易错点
> 注意方向：**找服务器是顺时针（clockwise），找受影响范围是逆时针（anticlockwise）**。这两个方向相反，极易记混。

> [!info] 建议复习原书图表：第 82-83 页 - 图 5-14 / 图 5-15
> 核心结论：**"新节点逆时针到前一个真实节点"这一段弧就是唯一需要迁移的数据区间**，这是实现"增量扩容/缩容"的算法基础（Cassandra、Dynamo 均按此实现）。

#### 收尾 Wrap up（p85）

**一致性哈希的 3 大收益**：

1. **加/删服务器时，被重分布的 key 数量最小**（Minimized keys are redistributed）；
2. **易于水平扩展**，因为**数据分布更均匀**；
3. **缓解热点键问题（hotspot key problem）**——对特定分片的过度访问会导致服务器过载（再次举 Katy Perry / Justin Bieber / Lady Gaga 落在同一分片的例子）；一致性哈希通过**更均匀地分布数据来缓解**该问题。

**真实系统中的应用（面试加分项，5 个）**：

| 系统 | 用途 |
|---|---|
| **Amazon Dynamo 数据库** [3] | 分区组件（partitioning component）|
| **Apache Cassandra** [4] | 集群中的数据分区（data partitioning across the cluster）|
| **Discord 聊天应用** [5] | 支撑 500 万并发用户（How Discord Scaled Elixir to 5,000,000 Concurrent Users）|
| **Akamai CDN** [6] | 内容分发网络 |
| **Maglev 网络负载均衡器** [7] | Google 的软件网络负载均衡器 |

> [!question] 自测：第 5 章
> 1. 取模法 `hash(key) % N` 的问题是什么？server 下线后为什么会有 cache miss 风暴？
> 2. Wikipedia 对一致性哈希的定义？平均重映射多少个 key（公式）？
> 3. SHA-1 的哈希空间范围？哈希环怎么来的？
> 4. 服务器和 key 怎么映射到环上？这里的哈希函数与取模法有什么不同（有没有取模）？
> 5. Server lookup 的规则？加 server 4 时哪个 key 要迁移？
> 6. 基础方案的两个问题是什么？图 5-10、5-11 各说明什么？
> 7. 虚拟节点是什么？100 个和 200 个虚拟节点对应的标准差是多少？权衡是什么？
> 8. 找受影响范围走的是顺时针还是逆时针？加节点和删节点各举一例。
> 9. 一致性哈希的 3 大收益？列举 5 个真实应用系统。

---

### 第6章 Design a Key-Value Store（p87）

> [!abstract] 本章主线
> 键值存储（key-value store / key-value database）是一种**非关系型数据库**：每个唯一标识符存为 key，关联的值存为 value，合称 **"key-value" 对**。
> 全章骨架：**单机 KV → 分布式 KV + **CAP** → 系统组件（分区 / 复制 / 一致性 / 冲突解决 / 故障处理）→ 架构图 → 写路径 → 读路径**。
> **本章内容主要基于三个真实系统：Dynamo [4]、Cassandra [5]、BigTable [6]**。

**核心约束**：

- **key 必须唯一**，value 可以通过 key 访问；
- key 可以是**纯文本**或**哈希值**；**出于性能考虑，短 key 更好**。

| key 类型 | 例子 |
|---|---|
| Plain text key | `"last_logged_in_at"` |
| Hashed key | `253DDEC4` |

- value 可以是 string、list、object 等；**value 在键值存储中通常被视为不透明对象（opaque object）**，如 Amazon Dynamo [1]、Memcached [2]、Redis [3]；
- 要支持的两个操作（原样保留）：

```
- put(key, value)  // insert “value” associated with “key”
- get(key)  // get “value” associated with “key”
```

> [!warning] 原文缺失标注
> 语料中 "Here is a data snippet in a key-value store:" 之后的**数据片段未被提取**（PDF 中为图片）。此处如实标注原文缺失。

#### 理解问题并界定设计范围（p88）

> [!note] 原书立场
> **"There is no perfect design."** 每个设计都是在**读、写、内存使用**的权衡中取得特定平衡；另一个必须做的权衡是**一致性与可用性**。

**本章要设计的 KV 存储的 7 条特征**：

| # | 特征 |
|---|---|
| 1 | **单个 key-value 对很小：小于 10 KB** |
| 2 | **Ability to store big data**（能存大数据） |
| 3 | **High availability**：即使发生故障，系统也**快速响应** |
| 4 | **High scalability**：能扩展以支撑大数据集 |
| 5 | **Automatic scaling**：**根据流量自动增删服务器** |
| 6 | **Tunable consistency**（可调一致性） |
| 7 | **Low latency** |

#### 单机键值存储 Single server key-value store（p89）

单机 KV 存储很容易实现：**直观做法是把 key-value 对存在哈希表（hash table）里，全部放内存**。

> [!warning] 内存放不下
> 尽管内存访问快，但**受空间限制，全放内存可能不可能**。两种优化可以在单机塞下更多数据：
> 1. **数据压缩（Data compression）**
> 2. **只在内存放常用数据，其余放磁盘**
>
> **即便有这两个优化，单机也会很快达到容量上限**——所以需要**分布式键值存储**来支撑大数据。

#### 分布式键值存储 Distributed key-value store（p90）

分布式键值存储也叫**分布式哈希表（distributed hash table）**，把 key-value 对**分布到多台服务器**上。

> [!note] 关键提醒
> **设计分布式系统时，理解 **CAP** 定理很重要**。

##### CAP 定理（p90）

**CAP 定理**：分布式系统**不可能同时提供三种保证中的两种以上**——consistency、availability、partition tolerance。

| 概念 | 定义（原书逐条） |
|---|---|
| **Consistency（一致性）** | **所有客户端在同一时间看到相同的数据**，无论它们连到哪个节点 |
| **Availability（可用性）** | **任何请求数据的客户端都能得到响应**，即使部分节点宕机 |
| **Partition Tolerance（分区容错性）** | **partition（分区）指两个节点之间的通信中断**；分区容错意味着**尽管发生网络分区，系统仍能继续运行** |

**三类系统的划分**：

| 类型 | 含义 | 评价 |
|---|---|---|
| **CP** | 支持 consistency + partition tolerance，**牺牲 availability** | 银行系统等对一致性要求极高的场景 |
| **AP** | 支持 availability + partition tolerance，**牺牲 consistency** | 高可用优先 |
| **CA** | 支持 consistency + availability，**牺牲 partition tolerance** | **由于网络故障不可避免，分布式系统必须容忍网络分区，因此 CA 系统在现实应用中不存在** |

> [!info] 建议复习原书图表：第 90 页 - 图 6-1
> CAP 三角，必须牺牲其一才能满足另两者。核心结论：**分区容错没得选（网络故障不可避免），所以真实系统只能在 C 与 A 之间二选一**——这就是为什么只存在 CP 与 AP，不存在 CA。

**具体例子（三副本 n1、n2、n3）**：

| 场景 | 描述 |
|---|---|
| **理想情况**（图 6-2）| **网络分区永不发生**。写入 n1 的数据自动复制到 n2、n3。**一致性与可用性同时达成** |
| **现实分布式系统**（图 6-3）| 分区不可避免。**n3 宕机**，无法与 n1、n2 通信。若客户端写数据到 n1 或 n2，**数据无法传播到 n3**；若数据写到 n3 但还没传到 n1、n2，**n1 和 n2 就会有陈旧（stale）数据** |

**两种选择**：

| 选择 | 行为 | 例子 |
|---|---|---|
| **CP：一致性优先于可用性** | 必须**阻塞对 n1 和 n2 的所有写操作**，避免三台服务器数据不一致——**这让系统不可用** | **银行系统通常有极高的一致性要求**：显示最新余额至关重要；若因网络分区产生不一致，**银行系统在不一致解决前返回错误** |
| **AP：可用性优先于一致性** | 系统**继续接受读**，即使可能返回陈旧数据；写方面 **n1 和 n2 继续接受写**，网络分区解决后再同步到 n3 | — |

> [!tip] 面试话术
> "Choosing the right CAP guarantees that fit your use case is an important step in building a distributed key-value store." —— **一定要和面试官讨论并据此设计**，不要直接默认某一种。

#### 系统组件 System components（p92）

本章要讨论的核心组件与技术（8 项）：

```
Data partition → Data replication → Consistency → Inconsistency resolution
→ Handling failures → System architecture diagram → Write path → Read path
```

##### 数据分区 Data partition（p93）

大数据集放不进单机 → **把数据切分成更小的分区（partitions），存到多台服务器上**。分区的两个挑战：

1. **把数据均匀分布到多台服务器**；
2. **增删节点时最小化数据迁移**。

> [!note] 解法
> **第 5 章讨论的 **一致性哈希** 是解决这两个问题的绝佳技术**。

**一致性哈希在分区中的工作方式（回顾）**：

- 首先，服务器被放到哈希环上。图 6-4 中 **8 台服务器 s0, s1, …, s7** 放在哈希环上；
- 接着，一个 key 被哈希到**同一个环**上，并**存储在顺时针方向遇到的第一台服务器**上（例：key0 存在 s1）。

**用一致性哈希做分区的两个优点**：

| 优点 | 说明 |
|---|---|
| **Automatic scaling** | 服务器可以**根据负载自动增删** |
| **Heterogeneity（异构性）** | **一台服务器的虚拟节点数量与该服务器的容量成正比**——**容量更高的服务器被分配更多虚拟节点** |

> [!tip] 这是第 5 章的延伸考点
> 第 5 章讲虚拟节点是为了"均衡分布 + 缓解热点"；第 6 章补了一条新用法：**虚拟节点数量可以按机器容量加权**，这样就支持了**异构集群**（heterogeneous cluster）。

##### 数据复制 Data replication（p94）

为实现高可用与高可靠，数据必须**异步复制到 N 台服务器**，其中 **N 是可配置参数**。

**选 N 台服务器的逻辑**：key 映射到环上某位置后，**从该位置顺时针走，选择环上前 N 台服务器**存数据副本。

图 6-5（**N = 3**）：key0 被复制到 **s1、s2、s3**。

> [!warning] 虚拟节点带来的坑
> 有了虚拟节点，**环上前 N 个节点可能属于少于 N 台物理服务器**（即同一台物理机的多个虚拟节点被选中）。为避免这个问题，**执行顺时针遍历时只选择唯一的服务器（only choose unique servers）**。

> [!note] 跨数据中心放置
> **同一数据中心的节点常常因为断电、网络问题、自然灾害等同时失效**。为获得更好的可靠性，**副本要放在不同的数据中心**，数据中心之间通过**高速网络**连接。

##### 一致性 Consistency（p95）

数据复制到多节点后必须**跨副本同步**。**Quorum consensus（法定人数共识）可以保证读和写操作的一致性**。

**三个定义（必背）**：

| 符号 | 定义 |
|---|---|
| **N** | **副本数量**（The number of replicas） |
| **W** | **写法定人数（write quorum）**：一次写操作要被视为成功，**必须收到 W 个副本的确认（acknowledgment）** |
| **R** | **读法定人数（read quorum）**：一次读操作要被视为成功，**必须等待至少 R 个副本的响应** |

> [!warning] 最易错的澄清（原书专门强调）
> **W = 1 并不意味着数据只写在一台服务器上**。以图 6-6 的配置为例，数据被复制到 s0、s1、s2；**W = 1 的意思是协调者（coordinator）必须收到至少一个确认，写操作才算成功**。例如收到了 s1 的 ack，就不必再等 s0 和 s2。
> **Coordinator（协调者）充当客户端与节点之间的代理（proxy）**。

**W、R、N 的配置是延迟与一致性之间的典型权衡**：

- **W = 1 或 R = 1** → 操作**快速返回**，因为协调者只需等任意一个副本的响应；
- **W 或 R > 1** → 系统**一致性更好**，但**查询更慢**，因为协调者必须**等待最慢的那个副本**。

**强一致性的条件**：

$$\text{若 } W + R > N\ \Rightarrow\ \textbf{强一致性得到保证}$$
$$\text{原因：必然存在至少一个重叠节点持有最新数据}$$

**四种典型配置**：

| 配置 | 效果 |
|---|---|
| **R = 1 且 W = N** | 系统**为快速读优化** |
| **W = 1 且 R = N** | 系统**为快速写优化** |
| **W + R > N** | **强一致性得到保证**（通常 **N = 3, W = R = 2**） |
| **W + R ≤ N** | **强一致性无法保证** |

> [!note] 可调一致性
> "Depending on the requirement, we can tune the values of W, R, N to achieve the desired level of consistency." —— 这正好对应前面需求里的 **tunable consistency**。

##### 一致性模型 Consistency models（p96）

一致性模型**定义数据一致的程度**，存在一个很宽的谱系：

| 模型 | 定义 |
|---|---|
| **Strong consistency（强一致）** | **任何读操作都返回与最近一次写入结果对应的值**；客户端**永远看不到过期数据** |
| **Weak consistency（弱一致）** | 后续的读操作**可能看不到最新的值** |
| **Eventual consistency（最终一致）** | **弱一致的一种特定形式**：**只要给足时间，所有更新都会被传播，所有副本最终一致** |

**强一致的实现代价**：通常通过**强制一个副本在所有副本都对当前写入达成一致之前不接受新的读/写**来实现。**这对高可用系统并不理想，因为它会阻塞新操作**。

> [!note] 本章的选型结论
> **Dynamo 和 Cassandra 采用最终一致性**，这也是**本书为我们的键值存储推荐的一致性模型**。
> 对于**并发写**，最终一致性**允许不一致的值进入系统，并强制客户端读取这些值来进行调和（reconcile）**。下一节讲版本化如何做调和。

##### 冲突解决：版本化 Inconsistency resolution: versioning（p97）

复制带来高可用，但也带来副本间的不一致。**版本化（versioning）与 vector locks 被用来解决不一致问题**。**版本化 = 把每次数据修改都当作数据的一个新的不可变版本**。

> [!warning] 原文笔误标注
> 原书此处写的是 "**vector locks**"，但本章全篇讲的是 **vector clock（向量时钟）**，且后文明确 "A **vector clock** is a common technique to solve this problem"。**"vector locks" 应为笔误，本笔记统一记为 vector clock**。

**冲突是怎么发生的（图 6-7 / 6-8）**：

| 步骤 | 状态 |
|---|---|
| 初始 | 副本节点 n1 和 n2 有**相同的值**（称为 original value）；server 1 与 server 2 对 `get("name")` 得到相同值 |
| 并发修改 | server 1 把 name 改成 **`johnSanFrancisco`**，server 2 把 name 改成 **`johnNewYork`**，**两个修改同时发生** |
| 结果 | 出现**冲突值**，称为版本 **v1 和 v2** |

> [!note] 关键判断
> 本例中 original value **可以忽略**（因为两次修改都是基于它做的），但**最后两个版本之间的冲突没有明确的解决办法**。因此**需要一个能检测冲突并调和冲突的版本化系统**——**vector clock 就是解决这个问题的常用技术**。

**Vector clock 是什么**：

- 向量时钟是与数据项关联的 **`[server, version]` 对**；
- 它可以用来**检查一个版本是先行于、后继于、还是与其他版本冲突**；
- 表示形式：$D([S_1, v_1], [S_2, v_2], \dots, [S_n, v_n])$，其中 **D 是数据项，$v_i$ 是版本计数器，$S_i$ 是服务器编号**；
- **若数据项 D 被写入服务器 $S_i$，系统必须执行以下之一**：
  - 若 $[S_i, v_i]$ **已存在** → **递增 $v_i$**；
  - 否则 → **创建新条目 $[S_i, 1]$**。

**图 6-9 的完整例子（5 步，必背）**：

| 步骤 | 事件 | 结果向量时钟 |
|---|---|---|
| 1 | 客户端写 D1，由 **Sx** 处理 | `D1([Sx, 1])` |
| 2 | 另一客户端读最新 D1，更新为 D2 写回。**D2 由 D1 派生，所以覆盖 D1**；仍由 Sx 处理 | `D2([Sx, 2])` |
| 3 | 另一客户端读最新 D2，更新为 D3 写回，由 **Sy** 处理 | `D3([Sx, 2], [Sy, 1])` |
| 4 | 另一客户端读最新 D2，更新为 D4 写回，由 **Sz** 处理 | `D4([Sx, 2], [Sz, 1])` |
| 5 | 另一客户端读到 D3 与 D4，**发现冲突**（D2 同时被 Sy 和 Sz 修改）。**冲突由客户端解决**，更新后的数据发回服务器，由 Sx 处理 | `D5([Sx, 3], [Sy, 1], [Sz, 1])` |

**冲突判定规则（两条，必背）**：

| 关系 | 判定条件 | 例子 |
|---|---|---|
| **祖先（ancestor，无冲突）** | 若版本 Y 的向量时钟中**每个参与者的计数都 ≥ 版本 X 中对应计数**，则 X 是 Y 的祖先 | `D([s0, 1], [s1, 1])` 是 `D([s0, 1], [s1, 2])` 的祖先 → **无冲突** |
| **兄弟（sibling，有冲突）** | 若 Y 的向量时钟中**存在某个参与者的计数 < X 中对应计数**，则 X 与 Y 是兄弟 | `D([s0, 1], [s1, 2])` 与 `D([s0, 2], [s1, 1])` → **存在冲突** |

**Vector clock 的两个显著缺点**：

1. **给客户端增加了复杂度**，因为**客户端需要实现冲突解决逻辑**；
2. **`[server: version]` 对可能快速增长**。解决办法是**给长度设阈值，超过限制就移除最旧的对**。

> [!warning] 截断的代价与业界实况
> 截断会导致**后代关系无法被准确判定**，从而降低调和效率。但**根据 Dynamo 论文 [4]，Amazon 在生产中尚未遇到过这个问题**——因此**对大多数公司而言这大概是一个可接受的方案**。

##### 故障处理 Handling failures（p99）

大规模系统中故障**不仅不可避免，而且很常见**。本节先讲**故障检测**，再讲**常见的故障解决策略**。

###### 故障检测 Failure detection（p99）

> [!note] 原则
> 在分布式系统中，**仅凭另一台服务器说某台服务器挂了，是不足以认定其宕机的**。通常**需要至少两个独立的信息来源**才能把一台服务器标记为 down。

| 方案 | 评价 |
|---|---|
| **All-to-all multicasting**（全对多播，图 6-10）| 直截了当的方案，但**当系统中服务器很多时效率低下** |
| **Gossip protocol（谣言协议）**（更好的方案）| 去中心化的故障检测方法 |

**Gossip 协议工作流程（5 步）**：

1. **每个节点维护一个节点成员列表（node membership list）**，包含 **成员 ID 与心跳计数器（heartbeat counters）**；
2. 每个节点**周期性递增自己的心跳计数器**；
3. 每个节点**周期性地向一组随机节点发送心跳**，这些节点**再传播给另一组节点**；
4. 节点收到心跳后，**成员列表被更新为最新信息**；
5. **若心跳超过预设周期数仍未增加，该成员被视为 offline**。

> [!info] 建议复习原书图表：第 100-101 页 - 图 6-11
> s0 维护左侧的成员列表 → s0 发现 s2（member ID = 2）的心跳计数器**长时间没有增加** → s0 把包含 s2 信息的心跳发给一组随机节点 → **一旦其他节点也确认 s2 心跳长时间未更新，s2 被标记为 down，并传播给其他节点**。核心结论：**"两个独立信息来源"是通过 gossip 的多轮交叉确认实现的**。

###### 处理临时故障 Handling temporary failures（p101）

故障被 gossip 检测到后，系统需要部署机制来保证可用性。**在严格 quorum 方式下，读写操作可能被阻塞**（如 quorum consensus 一节所示）。

**Sloppy quorum（松散法定人数）[4]** 用来提升可用性：

- **不再强制 quorum 要求**，而是**在哈希环上选前 W 个健康服务器做写、前 R 个健康服务器做读**；
- **离线服务器被忽略**。

**Hinted handoff（提示移交）**：

- 若某台服务器因网络或服务器故障不可用，**另一台服务器会临时处理请求**；
- **当宕机的服务器恢复时，变更会被推回去以达成数据一致性**，这个过程叫 **hinted handoff**；
- 图 6-12：**s2 不可用 → 读写临时由 s3 处理；s2 恢复上线后，s3 把数据交还给 s2**。

###### 处理永久故障 Handling permanent failures（p102）

Hinted handoff 处理的是**临时故障**。若**某个副本永久不可用**，则实现 **anti-entropy protocol（反熵协议）** 来保持副本同步。

- Anti-entropy 会**比较副本上的每一份数据，并把每个副本更新到最新版本**；
- 用 **Merkle tree** 来做**不一致检测**并**最小化传输的数据量**。

**Merkle tree 定义（引 Wikipedia [7]，原文引用）**：

> "A hash tree or Merkle tree is a tree in which **every non-leaf node is labeled with the hash of the labels or values (in case of leaves) of its child nodes**. Hash trees allow efficient and secure verification of the contents of large data structures."

**构建 Merkle 树的 4 步**（假设 key space 从 1 到 12）：

| 步骤 | 动作 | 图 |
|---|---|---|
| **Step 1** | **把 key space 划分成 buckets**（本例 4 个）。bucket 用作**根层节点**，以**维持树的有限深度** | 图 6-13 |
| **Step 2** | bucket 创建好后，**用统一哈希方法对 bucket 中每个 key 求哈希** | 图 6-14 |
| **Step 3** | **每个 bucket 创建一个哈希节点** | 图 6-15 |
| **Step 4** | **向上构建树直到根**（计算子节点的哈希） | 图 6-16 |

**比较两棵 Merkle 树**：

```
先比较 root hash
 → 一致 → 两台服务器数据相同
 → 不一致 → 先比较左子哈希，再比较右子哈希
   → 遍历树，找出哪些 bucket 未同步，只同步这些 bucket
```

> [!note] 核心价值与真实配置
> 用 Merkle 树，**需要同步的数据量与两个副本之间的差异成正比，而与它们包含的数据量无关**。
> 真实系统中 **bucket size 相当大**：一个可能的配置是 **每 10 亿个 key 配 100 万个 bucket，即每个 bucket 只含 1000 个 key**。

###### 处理数据中心故障 Handling data center outage（p103）

数据中心可能因**断电、网络中断、自然灾害**等整体下线。要构建能应对数据中心故障的系统，**关键是跨多个数据中心复制数据**。即使一个数据中心完全离线，用户**仍能通过其他数据中心访问数据**。

##### 系统架构图 System architecture diagram（p104）

**图 6-17 的架构要点（6 条）**：

1. 客户端通过**简单 API** 与键值存储通信：`get(key)` 和 `put(key, value)`；
2. **Coordinator（协调者）** 是**充当客户端与键值存储之间代理的节点**；
3. 节点**使用一致性哈希分布在环上**；
4. **系统完全去中心化**，因此**节点的添加与移动可以自动化**；
5. **数据被复制到多个节点**；
6. **没有单点故障**，因为**每个节点都承担相同的职责集合**。

> [!note] 去中心化的代价
> 由于设计是去中心化的，**每个节点要执行很多任务**（图 6-18）。

##### 写路径 Write path（p105）

> [!note] 原书声明
> "Please note the proposed designs for write/read paths are **primary based on the architecture of Cassandra** [8]."（写/读路径的设计主要基于 Cassandra 的架构）

**写路径 3 步（图 6-19）**：

1. 写请求**被持久化到 commit log 文件**；
2. 数据**保存到内存缓存（memory cache）**；
3. **当内存缓存满或达到预定义阈值时，数据被刷到磁盘上的 SSTable**。

> [!note] SSTable 定义（原书注释）
> **A sorted-string table (SSTable) is a sorted list of `<key, value>` pairs.**（有序字符串表，是 `<key, value>` 对的有序列表）更多信息见参考文献 [9]。

##### 读路径 Read path（p106）

**命中内存**（图 6-20）：读请求被定向到某节点后，**先检查数据是否在内存缓存中**，若在则**直接返回客户端**。

**未命中内存**（图 6-21）：若数据不在内存，则**从磁盘取回**。需要一种**高效的方式找出哪个 SSTable 包含该 key**——**Bloom filter [10] 常被用来解决这个问题**。

```
1. 系统先检查数据是否在内存中。若不在，进入步骤 2。
2. 若数据不在内存中，系统检查 bloom filter。
3. Bloom filter 用来判断哪些 SSTable 可能包含该 key。
4. SSTable 返回数据结果集。
5. 结果集返回给客户端。
```

> [!info] 建议复习原书图表：第 105-107 页 - 图 6-19 / 6-20 / 6-21
> 写路径是 "commit log → mem cache → SSTable" 三段（**LSM 树经典结构**）；读路径是 "mem → bloom filter → SSTable"。核心结论：**写路径用"先写日志再写内存、异步刷盘"换取高写入吞吐；读路径用 Bloom filter 避免无谓的磁盘 IO**。

##### 本章小结 Summary（p108）

> [!warning] 原文缺失标注
> 原书 p108 有一张 "**features 与对应 techniques**" 的总结表格（"the following table summarizes features and corresponding techniques used for a distributed key-value store"），**该表格未被文本提取**。下面按本章正文重构一份等价的速查表（**内容为本章已述要点，非新信息**）：

| 目标 / 特性 | 采用的技术 |
|---|---|
| 均匀分布 + 最小迁移 | **一致性哈希**（第 5 章）+ 虚拟节点 |
| 支持异构机器 | 虚拟节点数量 ∝ 服务器容量 |
| 高可用 / 高可靠 | 异步复制 N 份；副本跨数据中心 |
| 可调一致性 | Quorum：N / W / R，`W + R > N` → 强一致 |
| 冲突检测与调和 | 版本化 + **vector clock**（本书笔误写作 vector locks）|
| 故障检测 | Gossip protocol + 心跳计数器（需两个独立来源）|
| 临时故障 | sloppy quorum + **hinted handoff** |
| 永久故障 | anti-entropy protocol + **Merkle tree** |
| 数据中心故障 | 跨多数据中心复制 |
| 写入 | commit log → memory cache → **SSTable** |
| 读取 | memory cache → **Bloom filter** → SSTable |

> [!question] 自测：第 6 章
> 1. key-value 对的约束（key 唯一、短 key 更好）；put/get 两个操作？
> 2. 7 条设计特征是什么？
> 3. 单机 KV 的两种优化？为什么不够？
> 4. CAP 三个词的准确定义？CP / AP / CA 各牺牲什么？为什么 CA 不存在？
> 5. N / W / R 的定义？W=1 到底是什么意思（最易错）？`W+R>N` 为什么保证强一致？四种配置分别优化什么？
> 6. 三种一致性模型？强一致的代价？本章推荐哪种，谁在用？
> 7. vector clock 的表示、更新规则、祖先/兄弟判定规则？两个缺点及 Amazon 的实况？
> 8. 副本 N 台的选取逻辑？虚拟节点带来的坑怎么解？
> 9. gossip protocol 的 5 步？判定 down 需要几个信息来源？
> 10. sloppy quorum + hinted handoff？Merkle 树 4 步构建 + 比较方式 + 真实 bucket 配置（10 亿 key / 100 万 bucket）？
> 11. 写路径 3 步、读路径 5 步？SSTable 与 Bloom filter 各解决什么问题？

---

### 第7章 Design a Unique ID Generator in Distributed Systems（p110）

> [!abstract] 本章主线
> 第一反应可能是用传统数据库的 **primary key + `auto_increment`**；但 **`auto_increment` 在分布式环境下不管用**——**单个数据库服务器不够大**，而且**跨多个数据库以最小延迟生成唯一 ID 很有挑战性**。
> 四个候选方案：**Multi-master replication → UUID → Ticket server → Twitter snowflake**；本章最终**选定 snowflake**。

> [!warning] 原文缺失标注
> 语料中 "Here are a few examples of unique IDs:" 之后的**示例表格未被提取**（PDF 中为图片）。

#### Step 1 - 理解问题并界定设计范围（p111）

**模拟对话**：

| 候选人 | 面试官 |
|---|---|
| What are the characteristics of unique IDs? | **IDs must be unique and sortable.** |
| For each new record, does ID increment by 1? | **The ID increments by time but not necessarily only increments by 1.** 晚上创建的 ID 比同一天早上创建的大 |
| Do IDs only contain numerical values? | **Yes, that is correct.** |
| What is the ID length requirement? | **IDs should fit into 64-bit.** |
| What is the scale of the system? | **The system should be able to generate 10,000 IDs per second.** |

**最终需求（5 条）**：

1. **IDs must be unique**（唯一）
2. **IDs are numerical values only**（纯数值）
3. **IDs fit into 64-bit**（装进 64 位）
4. **IDs are ordered by date**（按日期有序）
5. **Ability to generate over 10,000 unique IDs per second**（每秒 1 万+）

#### Step 2 - 提出高层设计并取得认可（p112）

四种可选方案：**Multi-master replication / UUID / Ticket server / Twitter snowflake approach**。

##### 多主复制 Multi-master replication（p112）

**做法**：利用数据库的 **`auto_increment` 特性**，但**不是把下一个 ID 加 1，而是加 k**，其中 **k 是正在使用的数据库服务器数量**。

图 7-2 的例子：**下一个要生成的 ID = 同一台服务器上的上一个 ID + 2**。

> [!note] 收益
> 这解决了一部分可扩展性问题，因为 **ID 可以随数据库服务器数量一起扩展**。

**三个主要缺点**：

- **难以扩展到多个数据中心**（Hard to scale with multiple data centers）
- **跨多台服务器时，ID 不随时间递增**
- **增删服务器时扩展性不好**

##### UUID（p112）

**定义**：**UUID 是一个 128 位的数字**，用于识别计算机系统中的信息。**UUID 发生碰撞的概率极低**（原文用词 collusion，语义为 collision 碰撞）。

**Wikipedia 引用（必背数据）**：

> "after generating **1 billion UUIDs every second for approximately 100 years** would the probability of creating **a single duplicate** reach **50%**" [1]

**UUID 示例（原样保留）**：`09c93e62-50b4-468d-bf8a-c07e1040bfb2`

**设计（图 7-3）**：**每台 Web 服务器包含一个 ID 生成器，各 Web 服务器独立负责生成 ID**——**UUID 可以独立生成，服务器之间无需协调**。

| Pros | Cons |
|---|---|
| **生成 UUID 很简单**。服务器之间**无需协调**，因此**不会有同步问题** | **ID 是 128 位长，而我们的要求是 64 位** |
| **系统易于扩展**，因为每台 Web 服务器只负责生成自己消耗的 ID；ID 生成器可以随 Web 服务器一起扩展 | **ID 不随时间递增** |
| | **ID 可能是非数值的**（non-numeric） |

> [!tip] 面试判断
> UUID 三个 Cons **精准命中三条需求**（64 位、按时间有序、纯数值），所以直接被淘汰。这是"用需求逐条否决方案"的标准演示。

##### Ticket Server（p113）

> [!note] 真实来源
> **Flickr 开发了 ticket servers 来生成分布式主键** [2]（工程博客：*Ticket Servers: Distributed Unique Primary Keys on the Cheap*）。

**做法**：**在一台单独的数据库服务器（Ticket Server）上使用集中式的 `auto_increment` 特性**。

| Pros | Cons |
|---|---|
| **Numeric IDs**（数值型 ID） | **单点故障**。单台 ticket server 意味着**它一挂，所有依赖它的系统都会出问题** |
| **易于实现**，对**中小型应用**有效 | 为避免单点故障可以**部署多台 ticket server**，但这会**引入数据同步等新挑战** |

##### Twitter snowflake 方案（p114）

前面的方案都**不能满足我们的具体需求**，所以需要另一种方案。**Twitter 的唯一 ID 生成系统 "snowflake"** [3] 很有启发性且能满足需求。

> [!note] 核心思想：分而治之（Divide and conquer）
> 不直接生成一个 ID，而是**把一个 ID 划分成不同的段**。图 7-5 展示了一个 **64 位 ID 的布局**。

**64 位 ID 的分段（必背表格）**：

| 段 | 位数 | 说明 |
|---|---|---|
| **Sign bit** | **1 bit** | **永远为 0**，为将来使用保留；**可能用于区分有符号数与无符号数** |
| **Timestamp** | **41 bits** | **自 epoch 或自定义 epoch 起的毫秒数**。用 Twitter snowflake 默认 epoch **1288834974657**，等价于 **Nov 04, 2010, 01:42:54 UTC** |
| **Datacenter ID** | **5 bits** | $2^5 = $ **32 个数据中心** |
| **Machine ID** | **5 bits** | $2^5 = $ **每个数据中心 32 台机器** |
| **Sequence number** | **12 bits** | 该机器/进程**每生成一个 ID，序列号 +1**；**每毫秒重置为 0** |

$$64 = 1\ (\text{sign}) + 41\ (\text{timestamp}) + 5\ (\text{datacenter}) + 5\ (\text{machine}) + 12\ (\text{sequence})$$

#### Step 3 - 设计深挖（p115）

选定基于 **Twitter snowflake** 的方案。

> [!note] 固定 vs 动态
> **Datacenter ID 和 Machine ID 在系统启动时确定**，一般**系统跑起来后就固定了**。**这两个值的任何变更都需要仔细评审**，因为**意外变更会导致 ID 冲突**。
> **Timestamp 和 sequence number 则在 ID 生成器运行时生成**。

##### 时间戳 Timestamp（p115）

**最重要的 41 位构成 timestamp 段**。由于时间戳随时间增长，**ID 因此按时间可排序**。图 7-7 展示了**二进制表示如何转换为 UTC**（也可以反过来从 UTC 转回二进制）。

**41 位能表示的最大时间戳**：

$$2^{41} - 1 = 2199023255551\ \text{ms}$$

$$2199023255551\ \text{ms} \div 1000 \div 365 \div 24 \div 3600 \approx \mathbf{69\ 年}$$

> [!note] 推论
> 这意味着 **ID 生成器能工作 69 年**；**选择一个接近今天日期的自定义 epoch 可以推迟溢出时间**。
> **69 年之后，我们需要一个新的 epoch 时间，或采用其他技术来迁移 ID**。

##### 序列号 Sequence number（p116）

- 序列号 **12 位** → $2^{12} = $ **4096 种组合**；
- **该字段默认为 0**，除非**同一台服务器在同一毫秒内生成了多于一个 ID**；
- **理论上，一台机器每毫秒最多支持 4096 个新 ID**。

$$\text{单机理论上限} = 4096\ \text{IDs/ms} = 4.096 \times 10^6\ \text{IDs/s}$$

> [!warning] 与需求的对照
> 需求是每秒 1 万个 ID；单台机器理论上限是**每毫秒 4096 个**，远超需求——这是 snowflake 在性能上完胜的直接证据。

#### Step 4 - 收尾（p117）

**结论**：讨论了 multi-master replication、UUID、ticket server、Twitter snowflake 类方案，**最终选定 snowflake**，因为它**支持我们所有的用例且在分布式环境下可扩展**。

**额外可谈的点**：

| 话题 | 要点 |
|---|---|
| **时钟同步（Clock synchronization）** | 我们的设计**假设各 ID 生成服务器时钟相同**。当服务器运行在**多核**上时该假设可能不成立；**多机器场景同样存在这一挑战**。时钟同步的**解决方案超出本书范围**，但**理解问题存在很重要**。**NTP（Network Time Protocol）是最流行的解决方案** [4] |
| **分段长度调优（Section length tuning）** | 例如：**对于低并发且长期运行的应用，减少序列号位数、增加时间戳位数是有效的** |
| **高可用** | **ID 生成器是关键任务（mission-critical）系统，必须高可用** |

> [!question] 自测：第 7 章
> 1. 为什么 `auto_increment` 在分布式下不行？5 条需求是什么？
> 2. 多主复制怎么做（+k）？3 个缺点？
> 3. UUID 多少位？碰撞概率的经典说法（每秒 10 亿 × 100 年 → 50%）？3 个 Cons 分别否掉了哪条需求？
> 4. Ticket server 谁发明的？Pros/Cons？为什么多台会引入同步问题？
> 5. Snowflake 64 位的 5 个段各多少位？默认 epoch 是多少（对应什么日期）？
> 6. 41 位时间戳最大值？能撑多少年？（公式算出来）
> 7. 12 位序列号意味着什么？单机理论上限？
> 8. 哪些段启动时固定、哪些运行时生成？为什么随意改 datacenter/machine ID 会出问题？
> 9. 时钟同步问题？NTP？分段长度怎么调优？

---

### 第8章 Design a URL Shortener（p119）

> [!abstract] 本章主线
> 设计一个类似 **tinyurl** 的短链服务。三步走：**API 端点 + 301/302 重定向 + 短链生成**（高层）→ **数据模型 + 哈希函数（长度 / hash+冲突解决 / base 62）+ 缩短与重定向深挖**（深挖）→ **限流、扩缩容、分析、可用性**（收尾）。
> 全章最关键的两个数字：**3650 亿条记录** 与 **7 位 hashValue**。

#### Step 1 - 理解问题并界定设计范围（p120）

**模拟对话（含示例 URL）**：

| 候选人 | 面试官 |
|---|---|
| Can you give an example of how a URL shortener work? | 原始 URL `https://www.systeminterview.com/q=chatsystem&c=loggedin&v=v3&l=long`，你的服务创建一个更短的别名 **`https://tinyurl.com/y7keocwj`**；点击别名会重定向到原始 URL |
| What is the traffic volume? | **每天生成 1 亿个 URL** |
| How long is the shortened URL? | **As short as possible** |
| What characters are allowed in the shortened URL? | 可以是**数字（0-9）和字符（a-z, A-Z）**的组合 |
| Can shortened URLs be deleted or updated? | 为简化起见，**假设短链不能被删除或更新** |

**基本用例（3 条）**：

1. **URL shortening**：给定长 URL ⇒ 返回一个短得多的 URL
2. **URL redirecting**：给定短 URL ⇒ 重定向到原始 URL
3. **High availability, scalability, and fault tolerance considerations**

**容量估算（Back of the envelope，逐个数字背）**：

| 项 | 计算 | 结果 |
|---|---|---|
| 写操作 | — | **1 亿条 URL/天** |
| **写 QPS** | 100 million / 24 / 3600 | **1160** |
| **读操作** | 假设**读写比 = 10:1** | **1160 × 10 = 11,600** |
| **10 年记录数** | 100 million × 365 × 10 | **365 billion（3650 亿条）** |
| 平均 URL 长度 | — | **100**（bytes）|
| **10 年存储需求** | 365 billion × 100 bytes | 原书写 365 TB（见下方勘误）|

> [!warning] 原文计算笔误（重要）
> 原书写作：*"Storage requirement over 10 years: **365 billion * 100 bytes * 10 years = 365 TB**"*。
> 这里有**两处问题**：
> ① **重复乘了 10 年**——365 billion 本身已经是 `100 million × 365 × 10` 的结果，再乘 10 年是重复计算；
> ② 即使按原文式子算，正确的量级也应为 $365\times10^9 \times 100\ \text{B} = 3.65\times10^{13}\ \text{B} \approx$ **36.5 TB**，而非 365 TB。
> **本笔记按正确口径记录为 ≈36.5 TB，并标注原书此处存在计算笔误**。

> [!tip] 原书强调
> "It is important for you to **walk through the assumptions and calculations with your interviewer** so that both of you are on the same page."（一定要把假设和计算**和面试官一起走一遍**）

#### Step 2 - 提出高层设计并取得认可（p121）

##### API 端点（REST 风格）

短链服务主要需要**两个 API 端点**：

**1. URL shortening**——创建新短链，客户端发 **POST** 请求，包含一个参数：原始长 URL。

```
POST api/v1/data/shorten
• request parameter: {longUrl: longURLString}
• return shortURL
```

**2. URL redirecting**——把短链重定向到对应长链，客户端发 **GET** 请求。

```
GET api/v1/shortUrl
• Return longURL for HTTP redirection
```

##### URL 重定向 URL redirecting（p121）

浏览器输入 tinyurl 后：服务器收到 tinyurl 请求，把短 URL 换成长 URL，用 **301 redirect** 返回。

> [!note] 最直观的实现
> 用**哈希表**存 `<shortURL, longURL>` 对：
> ```
> longURL = hashTable.get(shortURL)   # 拿到 longURL 后执行重定向
> ```

##### 301 redirect vs 302 redirect（p122，高频考点）

| | **301 redirect** | **302 redirect** |
|---|---|---|
| 语义 | 请求的 URL 被**"永久"**移动到长 URL | URL 被**"临时"**移动到长 URL |
| 浏览器行为 | 因为永久重定向，**浏览器缓存该响应**；**后续对同一 URL 的请求不再发给短链服务**，而是**直接重定向到长 URL 服务器** | **后续对同一 URL 的请求仍会先发给短链服务**，再被重定向到长 URL 服务器 |
| 适用场景 | **优先降低服务器负载**——同一 URL 只有第一次请求会打到短链服务器 | **分析（analytics）很重要**——更容易**追踪点击率与点击来源** |

> [!tip] 一句话答法
> **要省服务器负载 → 301；要埋点统计 → 302。**

##### URL 缩短 URL shortening（p122）

假设短链形如 `www.tinyurl.com/{hashValue}`。**必须找到一个哈希函数 $f_x$，把长 URL 映射到 hashValue**（图 8-3）。

**哈希函数必须满足两条要求**：

1. **每个 longURL 必须被哈希到一个 hashValue**；
2. **每个 hashValue 必须能被映射回 longURL**。

> [!note] 原书提示
> 哈希函数的详细设计在 deep dive 中讨论。

#### Step 3 - 设计深挖（p124）

##### 数据模型 Data model（p124）

高层设计中一切都存在哈希表里——**这是个好的起点，但对真实系统不可行**，因为**内存资源有限且昂贵**。

> [!note] 更好的选择
> 把 **`<shortURL, longURL>` 映射存在关系型数据库中**。图 8-4 展示了一个简单的数据库表设计，**简化版的表包含 3 列：`id`、`shortURL`、`longURL`**。

##### 哈希函数 Hash function（p124）

###### 哈希值长度 Hash value length

- **hashValue 由 `[0-9, a-z, A-Z]` 中的字符组成**，共 **10 + 26 + 26 = 62 种可能字符**；
- 要确定 hashValue 的长度，就是**找到最小的 n，使得 $62^n \ge$ 365 billion**（基于前面估算，系统必须支持 3650 亿个 URL）。

$$62^n \ge 3.65 \times 10^{11}$$

> [!info] 建议复习原书图表/表格：第 124 页 - 表 8-1
> 表 8-1 列出不同 hashValue 长度与其可支持的最大 URL 数。核心结论：**n = 7 时 $62^7 \approx$ 3.5 trillion（3.5 万亿），远超 3650 亿，因此 hashValue 长度取 7**。

$$62^7 \approx 3.5 \times 10^{12} \gg 3.65 \times 10^{11} \Rightarrow \mathbf{hashValue\ 长度 = 7}$$

##### 两类哈希函数

要探索两种：**① "hash + collision resolution"**，**② "base 62 conversion"**。

###### 方案一：哈希 + 冲突解决（p125）

**做法**：实现一个把长 URL 哈希成 **7 字符串**的哈希函数。**直截了当的解法是用知名哈希函数，如 CRC32、MD5 或 SHA-1**。

> [!info] 建议复习原书图表/表格：第 125 页 - 表 8-2
> 表 8-2 比较了对 `https://en.wikipedia.org/wiki/Systems_design` 应用不同哈希函数的结果。核心结论：**即使最短的哈希值（来自 CRC32）也太长（超过 7 个字符）**。

**怎么变短？**

- **第一种做法**：**取哈希值的前 7 个字符**——但这**会导致哈希冲突**；
- **解决冲突**：**递归地追加一个新的预定义字符串，直到不再发现冲突**（图 8-5）；
- 这个方法**可以消除冲突**，但**为每个请求都去查数据库检查 shortURL 是否存在，代价很高**；
- **Bloom filter [2] 可以提升性能**——**bloom filter 是一种空间高效的概率型技术，用于测试一个元素是否是集合的成员**。

###### 方案二：Base 62 转换（p126）

**Base conversion（进制转换）** 是短链服务常用的另一种方法。**因为 hashValue 有 62 种可能字符，所以用 base 62 转换**。

**字符映射**：

```
0-0, ..., 9-9, 10-a, 11-b, ..., 35-z, 36-A, ..., 61-Z
（'a' 代表 10，'Z' 代表 61，等等）
```

**例子：把十进制的 11157 转成 base 62**（原书写作 1115710 表示 base 10 系统中的 11157）：

$$11157 = 2 \times 62^2 + 55 \times 62^1 + 59 \times 62^0 = [2, 55, 59] \rightarrow [2, T, X]$$

> [!warning] 原文排版说明
> 语料中该式被压平为 `1115710 = 2 x 622 + 55 x 621 + 59 x 620`，其中 `1115710` 表示 **base-10 的 11157**，`622/621/620` 实为 **$62^2/62^1/62^0$**（上标丢失）。**本笔记按数学正确的上标形式重写**。

- 因此短 URL 是 **`https://tinyurl.com/2TX`**（图 8-6 展示转换过程）。

> [!info] 建议复习原书图表/表格：第 127 页 - 表 8-3
> 表 8-3 对比了 hash+冲突解决 与 base 62 转换两种方案的差异。**本书最终选择 base 62 conversion**（见下节）。

##### URL 缩短深挖（p127）

**本书的设计使用 base 62 conversion**。图 8-7 的流程（6 步）：

```
1. 输入 longURL
2. 系统检查该 longURL 是否已在数据库中
3. 若已存在 → 说明该 longURL 之前已被转换过 → 从数据库取出 shortURL 直接返回给客户端
4. 若不存在 → 该 longURL 是新的 → 由唯一 ID 生成器生成一个新的唯一 ID（主键）
5. 用 base 62 conversion 把该 ID 转成 shortURL
6. 用 ID、shortURL、longURL 创建一条新的数据库行
```

**具体例子（原书数字，背下来）**：

| 步骤 | 值 |
|---|---|
| 输入 longURL | `https://en.wikipedia.org/wiki/Systems_design` |
| 唯一 ID 生成器返回 ID | **2009215674938** |
| base 62 转换后 shortURL | **`zn9edcu`** |
| 落库 | 把 ID、shortURL、longURL 存入数据库（表 8-4）|

> [!note] 与第 7 章的呼应
> **分布式唯一 ID 生成器值得专门提一句**：它的主要功能是**生成全局唯一 ID**，用于创建 shortURL。**在高度分布式的环境中实现唯一 ID 生成器很有挑战**——好在**第 7 章已经讨论过几种解法**（multi-master / UUID / ticket server / snowflake）。

##### URL 重定向深挖（p129）

**图 8-8 的详细设计**：由于**读远多于写（more reads than writes）**，**`<shortURL, longURL>` 映射被存在缓存中以提升性能**。

```
1. 用户点击短链 https://tinyurl.com/zn9edcu
2. 负载均衡器把请求转发给 Web 服务器
3. 若 shortURL 已在缓存中 → 直接返回 longURL
4. 若 shortURL 不在缓存中 → 从数据库取 longURL；
   若数据库中也没有 → 很可能是用户输入了无效的 shortURL
5. longURL 返回给用户
```

#### Step 4 - 收尾（p130）

| 额外话题 | 要点 |
|---|---|
| **限流（[[限流]]）** | 潜在安全问题：**恶意用户发送数量惊人的 URL 缩短请求**。限流器可以**基于 IP 地址或其他过滤规则过滤请求**——参见第 4 章 |
| **Web 层扩容** | **由于 Web 层是无状态的，通过增删 Web 服务器即可轻松扩容** |
| **数据库扩容** | **数据库复制（replication）与分片（sharding）**是常用技术 |
| **分析（Analytics）** | 数据对业务成功越来越重要。集成分析方案可以回答：**有多少人点了链接？他们什么时候点的？** 等 |
| **可用性、一致性、可靠性** | 这些概念是任何大型系统成功的核心，详见**第 1 章** |

> [!question] 自测：第 8 章
> 1. 估算：写 QPS、读 QPS（读写比）、10 年记录数、存储量？原书存储计算有什么问题？
> 2. 两个 REST API 端点分别是什么？请求参数与返回值？
> 3. 301 与 302 的区别、浏览器行为差异、各自适用场景？
> 4. 为什么不能全放哈希表？数据模型 3 列是什么？
> 5. hashValue 字符空间多大？为什么长度取 7（写出 $62^7$ 的量级）？
> 6. hash + 冲突解决的流程？为什么贵？Bloom filter 是什么？
> 7. base 62 的字符映射规则？把 11157 转成 base 62 的过程与结果？
> 8. 缩短流程 6 步？例子中的 ID 与 shortURL 是什么？
> 9. 重定向流程 5 步？为什么用缓存？
> 10. 收尾 5 个话题？

---

### 第9章 Design a Web Crawler（p132）

> [!abstract] 本章主线
> **网页爬虫也叫 robot 或 spider**，被搜索引擎广泛用于**发现网络上新增或更新的内容**（内容可以是网页、图片、视频、PDF 等）。**爬虫先收集少量网页，然后顺着这些页面上的链接去收集新内容**（图 9-1）。
> 全章骨架：**基本算法 3 步 → 澄清需求 + 5 大特性 → 估算（400 QPS / 30 PB）→ 11 个组件 + 11 步工作流 → 深挖（DFS vs BFS / URL frontier / HTML downloader / 健壮性 / 可扩展性 / 有害内容）→ 收尾**。

**爬虫的 4 大用途**：

| 用途 | 说明 | 例子 |
|---|---|---|
| **搜索引擎索引（Search engine indexing）** | **最常见的用例**：爬虫收集网页，为搜索引擎创建本地索引 | **Googlebot** 是 Google 搜索引擎背后的爬虫 |
| **网络存档（Web archiving）** | 从网络收集信息以保存数据供将来使用 | **美国国会图书馆（US Library of Congress）** [1]、**EU web archive** [2] |
| **网络挖掘（Web mining）** | 网络的爆炸式增长带来前所未有的数据挖掘机会，帮助从互联网发现有用的知识 | **顶级金融公司用爬虫下载股东大会与年报**，以了解公司关键动向 |
| **网络监控（Web monitoring）** | 帮助监控互联网上的版权与商标侵权 | **Digimarc** [3] 用爬虫发现盗版作品并举报 |

> [!note] 规模决定复杂度
> 开发爬虫的复杂度**取决于我们打算支持的规模**：可以是**几小时完成的小学校项目**，也可以是**需要专门工程团队持续改进的巨型项目**。因此要先探索规模与特性。

#### Step 1 - 理解问题并界定设计范围（p134）

**爬虫的基本算法（3 步）**：

```
1. 给定一组 URL，下载这些 URL 指向的所有网页
2. 从这些网页中提取 URL
3. 把新 URL 加入待下载列表。重复这 3 步
```

> [!warning] 原书提醒
> "Does a web crawler work truly as simple as this basic algorithm? **Not exactly.**" —— **设计一个高度可扩展的爬虫极其复杂**，不可能在面试时长内设计出大规模爬虫。**必须先提问**。

**模拟对话**：

| 候选人 | 面试官 |
|---|---|
| What is the main purpose of the crawler? Is it used for search engine indexing, data mining, or something else? | **Search engine indexing.** |
| How many web pages does the web crawler collect per month? | **1 billion pages.** |
| What content types are included? HTML only or other content types such as PDFs and images as well? | **HTML only.** |
| Shall we consider newly added or edited web pages? | **Yes**, we should consider the newly added or edited web pages. |
| Do we need to store HTML pages crawled from the web? | **Yes, up to 5 years** |
| How do we handle web pages with duplicate content? | **Pages with duplicate content should be ignored.** |

> [!tip] 原书提醒
> "Even if you are asked to design a **straightforward product** like a web crawler, you and your interviewer **might not have the same assumptions**."（即使是看似简单的产品，你和面试官的假设也可能不同）

**一个好的爬虫的 4 大特性（必背）**：

| 特性 | 说明 |
|---|---|
| **Scalability（可扩展性）** | 网络非常大，有数十亿网页。爬行应当**通过并行化做到极其高效** |
| **Robustness（健壮性）** | 网络充满陷阱：**糟糕的 HTML、无响应的服务器、崩溃、恶意链接**都很常见。爬虫**必须处理所有这些边界情况** |
| **Politeness（礼貌性）** | 爬虫**不应在短时间间隔内向一个网站发太多请求** |
| **Extensibility（可扩展性/可插拔）** | 系统足够灵活，**只需最小改动就能支持新的内容类型**。例如将来要爬图片文件，**不应需要重新设计整个系统** |

**容量估算（Back of the envelope）**：

| 项 | 计算 | 结果 |
|---|---|---|
| 假设 | 每月下载 **10 亿**网页 | — |
| **QPS** | 1,000,000,000 / 30 days / 24 hours / 3600 seconds | **~400 pages/second** |
| **峰值 QPS** | 2 × QPS | **800** |
| 平均网页大小 | — | **500k** |
| **每月存储** | 1-billion-page × 500k | **500 TB / 月** |
| **5 年存储** | 500 TB × 12 months × 5 years | **30 PB** |

> [!note] 原书提示
> "If you are unclear about digital storage units, go through **'Power of 2' section in Chapter 2** again."

#### Step 2 - 提出高层设计并取得认可（p136）

本高层设计**受到以往网络爬行研究的启发** [4] [5]（图 9-2）。

##### 11 个组件逐一说明

| # | 组件 | 作用与要点 |
|---|---|---|
| 1 | **Seed URLs** | 爬虫用种子 URL 作为爬行起点。例：爬某大学网站，直观做法是**用该大学的域名**。要爬整个网络则需要**有创意地选择种子 URL**——好种子能让爬虫遍历尽可能多的链接。**通用策略是把整个 URL 空间切成更小的空间**：① **按地域（locality）**，不同国家有不同的热门网站；② **按主题（topics）**，如购物、体育、医疗等。**种子 URL 选择是开放性问题，不要求完美答案，但要想出声** |
| 2 | **URL Frontier** | 现代爬虫把爬行状态分成两份：**待下载（to be downloaded）**与**已下载（already downloaded）**。**存储待下载 URL 的组件叫 URL Frontier**，可以看作一个 **FIFO 队列**（详见 deep dive）|
| 3 | **HTML Downloader** | 从互联网下载网页，URL 由 URL Frontier 提供 |
| 4 | **DNS Resolver** | 下载网页前必须把 URL 转成 IP 地址；HTML Downloader 调用 DNS Resolver 获取对应 IP。例：**`www.wikipedia.org` → `198.35.26.96`（截至 2019-03-05）** |
| 5 | **Content Parser** | 网页下载后必须**解析与校验**，因为**格式错误的网页会引发问题并浪费存储空间**。**在爬行服务器里实现 content parser 会拖慢爬行过程**，因此 content parser 是**独立组件** |
| 6 | **Content Seen?** | **在线研究 [6] 显示 29% 的网页是重复内容**，可能导致同一内容被存储多次。引入该数据结构**消除数据冗余、缩短处理时间**，帮助检测此前已存入系统的新内容。**比较两个 HTML 文档可以逐字符比，但慢且耗时**（尤其涉及数十亿网页）；**高效做法是比较两个网页的哈希值** [7] |
| 7 | **Content Storage** | 存储 HTML 内容的存储系统。选型取决于数据类型、数据大小、访问频率、生命周期等。**磁盘和内存都用**：**大部分内容存磁盘**（数据集太大放不进内存）；**热门内容放内存以降低延迟** |
| 8 | **URL Extractor** | 解析并从 HTML 页面提取链接（图 9-3）。**相对路径通过加上 `https://en.wikipedia.org` 前缀转为绝对 URL** |
| 9 | **URL Filter** | 排除某些内容类型、文件扩展名、错误链接，以及**"黑名单"站点**中的 URL |
| 10 | **URL Seen?** | 记录**之前访问过或已在 Frontier 中**的 URL。它**避免重复添加同一 URL**（这会增加服务器负载并可能导致**无限循环**）。**Bloom filter 与 hash table 是实现该组件的常用技术** [4] [8] |
| 11 | **URL Storage** | 存储**已访问过的 URL** |

> [!info] 建议复习原书图表：第 136-138 页 - 图 9-2 / 图 9-3 / 图 9-4
> 图 9-2 是高层组件图，图 9-3 是链接提取示例，图 9-4 是带序号的工作流图。核心结论：**爬虫是"种子 → Frontier → 下载 → 解析 → 去重 → 抽链 → 过滤 → 去重 → 回 Frontier"的闭环，两个"Seen?"去重结构是防止无限循环与冗余存储的关键**。

##### 爬虫工作流（11 步，图 9-4）

```
Step 1 : 把 seed URLs 加入 URL Frontier
Step 2 : HTML Downloader 从 URL Frontier 取一批 URL
Step 3 : HTML Downloader 从 DNS resolver 取 IP 地址并开始下载
Step 4 : Content Parser 解析 HTML 页面并检查页面是否 malformed（格式错误）
Step 5 : 内容解析校验通过后，传给 "Content Seen?" 组件
Step 6 : "Content Seen?" 检查该 HTML 页面是否已在存储中
         · 已在存储中 → 说明同一内容在另一个 URL 下已被处理过 → 丢弃该页面
         · 不在存储中 → 系统此前未处理过该内容 → 传给 Link Extractor
Step 7 : Link extractor 从 HTML 页面提取链接
Step 8 : 提取出的链接传给 URL filter
Step 9 : 过滤后的链接传给 "URL Seen?" 组件
Step 10: "URL Seen?" 检查 URL 是否已在存储中；若是，说明处理过了，无事可做
Step 11: 若该 URL 此前未被处理过 → 加入 URL Frontier
```

#### Step 3 - 设计深挖（p140）

要深挖的 6 个主题：**DFS vs BFS / URL frontier / HTML Downloader / Robustness / Extensibility / Detect and avoid problematic content**。

##### DFS vs BFS（p140）

**建模**：可以把网络看成**有向图**——**网页是节点，超链接（URL）是边**。爬行过程就是**从一个网页到其他网页的有向图遍历**。

| 算法 | 评价 |
|---|---|
| **DFS** | **通常不是好选择**，因为 **DFS 的深度可能非常深** |
| **BFS** | **被网络爬虫普遍采用**，用 **FIFO 队列**实现——URL 按入队顺序出队 |

**标准 BFS 的两个问题**：

1. **同一网页的大多数链接都指回同一主机**。图 9-5：wikipedia.com 中的所有链接都是内部链接，导致爬虫忙于处理同一主机（wikipedia.com）的 URL。**当爬虫并行下载时，Wikipedia 服务器会被请求淹没——这被认为是不"礼貌"（impolite）的**；
2. **标准 BFS 不考虑 URL 的优先级**。网络很大，**并非每个页面的质量和重要性都相同**，因此可能希望**按 PageRank、网站流量、更新频率等来给 URL 排优先级**。

##### URL Frontier（p141）

URL frontier 就是用来解决上述问题的。**它是存储待下载 URL 的数据结构**，是**保证礼貌性（politeness）、URL 优先级（prioritization）与新鲜度（freshness）的重要组件**。

###### 礼貌性 Politeness

- **一般原则**：爬虫应**避免在短时间内向同一托管服务器发送过多请求**。发太多请求被视为"不礼貌"，**甚至会被当成 DoS 攻击**。例如不加约束时，爬虫**每秒可以向同一网站发数千个请求**，这会压垮 Web 服务器；
- **一般思路**：**同一主机一次只下载一个页面**，**两个下载任务之间加延迟**；
- **实现方式**：**维护一个从网站主机名到下载（worker）线程的映射**。

**图 9-6 的礼貌性设计 5 个部件**：

| 部件 | 作用 |
|---|---|
| **Queue router** | 确保每个队列（b1, b2, … bn）**只包含来自同一主机的 URL** |
| **Mapping table** | 把**每个主机映射到一个队列** |
| **FIFO queues b1, b2 … bn** | 每个队列**只包含来自同一主机的 URL** |
| **Queue selector** | **每个 worker 线程映射到一个 FIFO 队列**，只从该队列下载 URL；队列选择逻辑由它完成 |
| **Worker thread 1 to N** | 一个 worker 线程**从同一主机逐个下载网页**；**两个下载任务之间可加延迟** |

###### 优先级 Priority（p142）

> [!note] 直觉例子
> **一个 Apple 产品论坛里的随机帖子，与 Apple 主页上的帖子，权重完全不同**。即使都含 "Apple" 关键词，**先爬 Apple 主页是合理的**。

- **按 usefulness（有用性）给 URL 排优先级**，可用 **PageRank** [10]、**网站流量**、**更新频率**等衡量；
- **"Prioritizer" 是处理 URL 优先级的组件**。

**图 9-7 的优先级设计 3 个部件**：

| 部件 | 作用 |
|---|---|
| **Prioritizer** | 以 URL 为输入，**计算优先级** |
| **Queue f1 to fn** | **每个队列有一个指定的优先级**；**高优先级队列被选中的概率更高** |
| **Queue selector** | **随机选择一个队列，但偏向高优先级队列**（randomly choose a queue with a bias towards queues with higher priority）|

> [!info] 建议复习原书图表：第 143 页 - 图 9-8
> URL frontier 的完整设计包含两个模块：**Front queues 管优先级（prioritization）**、**Back queues 管礼貌性（politeness）**。核心结论：**"先按优先级分队列，再按主机分队列"的两级队列结构，同时解决了"重要页面优先爬"和"别把人家网站打挂"两个目标**。

###### 新鲜度 Freshness（p144）

网页**不断被添加、删除和编辑**，爬虫必须**周期性重爬已下载的页面**以保持数据集新鲜。**重爬所有 URL 既耗时又耗资源**。优化新鲜度的策略：

1. **根据网页的更新历史来决定重爬**（Recrawl based on web pages' update history）；
2. **给 URL 排优先级，优先且更频繁地重爬重要页面**。

###### URL Frontier 的存储 Storage for URL Frontier（p144）

- 在真实搜索引擎爬行中，**frontier 中的 URL 数量可能达到数亿** [4]；
- **全放内存**：既不持久也不可扩展；**全放磁盘**：磁盘慢，**很容易成为爬行的瓶颈**；
- **混合方案（hybrid approach）**：**大多数 URL 存磁盘**（存储空间不是问题）；为**降低磁盘读写成本，在内存中维护 enqueue/dequeue 缓冲区**，**缓冲区中的数据周期性写入磁盘**。

##### HTML Downloader（p144）

用 **HTTP 协议**从互联网下载网页。

###### robots.txt（Robots Exclusion Protocol，p145）

**robots.txt 是网站用来与爬虫通信的标准**，它**规定爬虫可以下载哪些页面**。**在尝试爬取一个网站之前，爬虫应先检查其对应的 robots.txt 并遵守规则**。

**为避免重复下载 robots.txt，我们缓存该文件的结果——文件被周期性下载并保存到缓存**。

**真实样例（取自 `https://www.amazon.com/robots.txt`，原样保留）**：

```
User-agent: Googlebot
Disallow: /creatorhub/*
Disallow: /rss/people/*/reviews
Disallow: /gp/pdp/rss/*/reviews
Disallow: /gp/cdp/member-reviews/
Disallow: /gp/aw/cr/
```

（其中 `creatorhub` 等目录对 Google bot 是 disallowed 的。）

###### 性能优化（4 项，p145）

| # | 优化 | 要点 |
|---|---|---|
| 1 | **分布式爬行（Distributed crawl）** | 为获得高性能，**爬行任务被分布到多台服务器，每台服务器跑多个线程**。**URL 空间被切分成更小的片**，因此**每个 downloader 只负责 URL 的一个子集**（图 9-9）|
| 2 | **缓存 DNS Resolver** | **DNS Resolver 是爬虫的瓶颈**，因为**很多 DNS 接口是同步的，DNS 请求可能耗时**。**DNS 响应时间在 10ms 到 200ms 之间**。一个爬虫线程发起 DNS 请求时，**其他线程被阻塞直到第一个请求完成**。**维护自己的 DNS 缓存以避免频繁调用 DNS，是有效的提速手段**。我们的 DNS 缓存**保存域名到 IP 的映射，并由 cron job 周期性更新** |
| 3 | **局部性（Locality）** | **按地理分布部署爬行服务器**。爬行服务器**离网站主机越近，下载越快**。局部性设计适用于大部分系统组件：爬行服务器、缓存、队列、存储等 |
| 4 | **短超时（Short timeout）** | 有些 Web 服务器响应很慢或**根本不响应**。为避免长时间等待，**指定一个最大等待时间**；**若主机在预定义时间内未响应，爬虫停止该任务去爬其他页面** |

> [!note] 必须记住的数字
> **DNS 响应时间范围：10ms – 200ms**（这是论证"必须缓存 DNS"的关键数据）。

##### 健壮性 Robustness（p146）

| 手段 | 要点 |
|---|---|
| **一致性哈希** | 有助于**在 downloader 之间分发负载**；**可以用一致性哈希来增删 downloader 服务器**（详见第 5 章）|
| **保存爬行状态与数据** | 为防故障，**爬行状态与数据被写入存储系统**；**被中断的爬行可以通过加载已保存的状态与数据轻松重启** |
| **异常处理** | 在大规模系统中**错误不可避免且常见**；爬虫**必须优雅地处理异常而不使系统崩溃** |
| **数据校验** | 这是**防止系统错误的重要措施** |

##### 可扩展性 Extensibility（p146）

系统演进是常态，设计目标之一是**足够灵活以支持新的内容类型**。**爬虫可以通过插入新模块来扩展**（图 9-10）：

- **PNG Downloader 模块**被插入以下载 PNG 文件；
- **Web Monitor 模块**被加入以监控网络、防止版权与商标侵权。

##### 检测与避免有问题的内容 Detect and avoid problematic content（p147）

| 类别 | 描述与对策 |
|---|---|
| **1. 冗余内容（Redundant content）** | 如前所述，**近 30% 的网页是重复的**。**哈希（hashes）或校验和（checksums）有助于检测重复** [11] |
| **2. 蜘蛛陷阱（Spider traps）** | **蜘蛛陷阱是一个导致爬虫陷入无限循环的网页**。例如**无限深的目录结构**：`www.spidertrapexample.com/foo/bar/foo/bar/foo/bar/…`。**可以通过给 URL 设置最大长度来避免**；**但检测蜘蛛陷阱没有万能解法**。含陷阱的网站**由于在单个站点上发现了异常大量的网页而容易被识别**。**很难开发自动算法来避免蜘蛛陷阱**；不过**用户可以手动验证和识别，然后从爬虫中排除这些网站，或应用一些定制的 URL 过滤器** |
| **3. 数据噪声（Data noise）** | 有些内容**价值很小或没有价值**，如**广告、代码片段、垃圾 URL 等**。这些内容对爬虫无用，**应尽可能排除** |

#### Step 4 - 收尾（p149）

先回顾了好爬虫的 4 个特性：**scalability、politeness、extensibility、robustness**，然后提出设计并讨论了关键组件。

> [!warning] 原书自评
> "Building a scalable web crawler is **not a trivial task** because the web is enormously large and full of traps. **Even though we have covered many topics, we still miss many relevant talking points**"（仍有许多相关话题没覆盖）。

| 遗漏话题 | 要点 |
|---|---|
| **服务端渲染（Server-side rendering）** | 许多网站用 **JavaScript、AJAX 等脚本动态生成链接**。若直接下载并解析网页，**无法获取动态生成的链接**。解决办法是**在解析页面前先执行服务端渲染（也称动态渲染）** [12] |
| **过滤掉不需要的页面** | 鉴于**存储容量与爬行资源有限**，**一个反垃圾（anti-spam）组件有助于过滤低质量与垃圾页面** [13] [14] |
| **数据库复制与分片** | replication 与 sharding 用于**提升数据层的可用性、可扩展性与可靠性** |
| **水平扩容** | 大规模爬行需要**数百甚至数千台服务器**执行下载任务。**关键是保持服务器无状态** |
| **可用性、一致性、可靠性** | 这些是任何大型系统成功的核心，详见第 1 章 |
| **分析（Analytics）** | 收集与分析数据是任何系统的重要组成部分，因为**数据是调优的关键原料** |

> [!question] 自测：第 9 章
> 1. 爬虫的 4 大用途？各自例子（Googlebot / 国会图书馆 / Digimarc）？
> 2. 基本算法 3 步？好爬虫的 4 大特性（scalability/robustness/politeness/extensibility）？
> 3. 估算：QPS、峰值 QPS、平均页面大小、月存储、5 年存储？
> 4. 11 个组件分别是什么？Content Seen? 与 URL Seen? 的区别与各自实现技术？29% 重复内容出自哪里？
> 5. 11 步工作流？
> 6. 为什么 DFS 不好？标准 BFS 的两个问题？
> 7. URL frontier 的礼貌性设计 5 个部件？优先级设计 3 个部件？Front/Back queues 各管什么？
> 8. Freshness 的两条策略？frontier 存储为什么用混合方案？
> 9. robots.txt 是什么？为什么要缓存？
> 10. HTML downloader 的 4 项性能优化？DNS 响应时间范围？
> 11. Robustness 的 4 个手段？Extensibility 怎么插模块？
> 12. 三类问题内容（冗余/蜘蛛陷阱/噪声）及对策？收尾 6 个话题？

---

## 第三部分：典型业务系统设计（第 10-15 章）

### 第10章 Design a Notification System（p151）

> [!abstract] 本章主线
> 通知系统用重要信息提醒用户：**突发新闻、产品更新、事件、优惠**等。
> **通知不只是移动端推送**——三种格式：**mobile push notification、SMS message、Email**（图 10-1）。
> 骨架：**澄清需求（软实时、设备类型、触发方式、opt-out、日发送量）→ 高层（各通知类型的第三方服务 / 联系信息收集流 / 收发流，并做"初始设计 → 改进设计"两版）→ 深挖（可靠性 + 6 个附加组件）→ 收尾**。

#### Step 1 - 理解问题并界定设计范围（p152）

> [!note] 原书提醒
> 构建一个**每天发出数百万条通知**的可扩展系统并不容易，它需要**对通知生态的深度理解**。题目**故意设计成开放式且模糊**，**提问澄清需求是你的责任**。

**模拟对话**：

| 候选人 | 面试官 |
|---|---|
| What types of notifications does the system support? | **Push notification, SMS message, and email.** |
| Is it a real-time system? | Let us say it is a **soft real-time** system. 我们希望用户**尽快**收到通知；但若系统负载很高，**轻微延迟是可接受的** |
| What are the supported devices? | **iOS devices, android devices, and laptop/desktop.** |
| What triggers notifications? | 通知可以由**客户端应用触发**，也可以**在服务端被调度（scheduled）** |
| Will users be able to opt-out? | **Yes**, 选择 opt-out 的用户将不再收到通知 |
| How many notifications are sent out each day? | **1000 万条移动推送、100 万条 SMS、500 万封邮件** |

> [!tip] 关键数字
> **日发送量：10M push + 1M SMS + 5M email = 1600 万条/天**。这个量级直接决定了必须引入 [[消息队列]] 做削峰。

#### Step 2 - 提出高层设计并取得认可（p153）

结构：**不同类型的通知 → 联系信息收集流 → 通知发送/接收流**。

##### 不同类型的通知（p153）

**iOS 推送**：发送 iOS 推送主要需要**三个组件**：

| 组件 | 说明 |
|---|---|
| **Provider** | 构建并向 **Apple Push Notification Service（APNS）**发送通知请求。构造推送通知时 provider 提供：**① Device token**（用于发送推送通知的唯一标识符）；**② Payload**（一个包含通知载荷的 **JSON dictionary**）|
| **APNS** | Apple 提供的**远程服务**，用于把推送通知传播到 iOS 设备 |
| **iOS Device** | 接收推送通知的终端客户端 |

> [!warning] 原文缺失标注
> 语料中 "Payload: This is a JSON dictionary... Here is an example:" 之后的 **JSON payload 示例未被提取**（PDF 中为图片）。此处如实标注原文缺失。

**Android 推送**：采用**类似的通知流程**，但**不使用 APNs**，而是通常用 **Firebase Cloud Messaging（FCM）**向 Android 设备发送推送。

**SMS**：通常使用**第三方 SMS 服务**，如 **Twilio** [1]、**Nexmo** [2] 等，**大多是商业服务**。

**Email**：虽然公司可以自建邮件服务器，**但很多公司选择商业邮件服务**。**Sendgrid** [3] 和 **Mailchimp** [4] 是最流行的邮件服务之一，**提供更好的投递率与数据分析**。

> [!info] 建议复习原书图表：第 154 页 - 图 10-6
> 接入全部第三方服务后的设计图。核心结论：**通知系统本身不投递，只负责"组装 + 调度"，真正的投递交给 APNS / FCM / 第三方 SMS / 邮件服务**。

##### 联系信息收集流 Contact info gathering flow（p155）

发送通知需要收集**移动设备 token、电话号码或邮箱地址**。如图 10-7：**当用户安装我们的应用或首次注册时，API 服务器收集用户联系信息并存入数据库**。

**简化的数据库表设计（图 10-8）**：

| 表 | 存什么 |
|---|---|
| **user 表** | **邮箱地址与电话号码** |
| **device 表** | **device token** |

> [!note] 一个用户可有多台设备
> 这意味着**一条推送通知可以被发送到该用户的所有设备**。

##### 通知发送/接收流（p156）

###### 初始设计（图 10-9）

| 组件 | 说明 |
|---|---|
| **Service 1 to N** | 可以是**微服务、cron job 或分布式系统**，用于触发通知发送事件。例：**计费服务发邮件提醒客户付款到期**；**购物网站用 SMS 告诉客户包裹明天送达** |
| **Notification system** | 发送/接收通知的**核心**。从简单开始，**只用一台 notification server**：它为 service 1~N 提供 API，并**为第三方服务构建通知 payload** |
| **Third-party services** | 负责**把通知投递给用户**。集成第三方时要**格外注意可扩展性**——好的可扩展性意味着**能轻松插拔一个第三方服务**。另一个重要考量是：**某个第三方服务可能在新市场或将来不可用**。例如：**FCM 在中国不可用**，因此那里使用 **Jpush、PushY** 等替代第三方服务 |
| **iOS, Android, SMS, Email** | 用户在各自设备上接收通知 |

**初始设计的 3 个问题（必背）**：

| 问题 | 说明 |
|---|---|
| **单点故障（SPOF）** | 单台 notification server 意味着 **SPOF** |
| **难以扩展** | 通知系统在一台服务器上处理与推送通知相关的**一切**；**难以独立扩展数据库、缓存和不同的通知处理组件** |
| **性能瓶颈** | 处理与发送通知**可能是资源密集型的**。例如**构造 HTML 页面、等待第三方服务的响应**都可能需要时间。**把所有事放在一个系统里处理会导致系统过载，尤其在高峰时段** |

###### 改进后的高层设计（图 10-10，p157）

**三项改进**：

1. **把数据库与缓存移出 notification server**；
2. **增加更多 notification server，并设置自动水平扩容**；
3. **引入 [[消息队列]] 解耦系统组件**。

**各组件职责**：

| 组件 | 职责 |
|---|---|
| **Service 1 to N** | 通过 notification server 提供的 API 发送通知 |
| **Notification servers** | ① 为各服务**提供发送通知的 API**——这些 API **仅内部可访问或对已验证客户端开放，以防垃圾信息**；② 执行**基础校验**（验证邮箱、电话号码等）；③ **查询数据库或缓存**以取回渲染通知所需的数据；④ **把通知数据放入消息队列**以并行处理 |
| **Cache** | 缓存**用户信息、设备信息、通知模板** |
| **DB** | 存储**用户、通知、设置**等数据 |
| **Message queues** | **消除组件之间的依赖**；**在需要发送大量通知时充当缓冲区**。**每种通知类型分配一个独立的消息队列**，这样**某一个第三方服务宕机不会影响其他通知类型** |
| **Workers** | 一组服务器，**从消息队列拉取通知事件**并**发送给对应的第三方服务** |
| **Third-party services / iOS, Android, SMS, Email** | 同初始设计 |

**发送一条通知的完整流程（6 步）**：

```
1. 某个 service 调用 notification server 提供的 API 发送通知
2. Notification server 从缓存或数据库取元数据（用户信息、device token、通知设置）
3. 通知事件被发送到对应的队列等待处理。例：iOS 推送事件 → iOS PN queue
4. Workers 从消息队列拉取通知事件
5. Workers 把通知发送给第三方服务
6. 第三方服务把通知发到用户设备
```

**发送邮件的 API 示例（原样保留）**：

```
POST https://api.example.com/v/sms/send
Request body
```

> [!warning] 原文缺失标注
> 该 API 的 **request body 内容未被提取**（PDF 中应为图片/代码块丢失）；另注意原书此处示例 URL 路径为 `/v/sms/send`，与前文"example of the API to send an email"的措辞不完全一致，**疑为原书笔误，如实标注**。

#### Step 3 - 设计深挖（p160）

深挖主题：**可靠性（Reliability）→ 附加组件与考量（通知模板、通知设置、限流、重试机制、推送安全、监控队列通知、事件追踪）→ 更新后的设计**。

##### 可靠性 Reliability

**① 如何防止数据丢失？**

> [!note] 最重要的需求之一
> 通知系统中**最重要的一条需求是不能丢数据**。**通知通常可以被延迟或重排序，但绝不能丢失**。
> 为满足该需求，通知系统**把通知数据持久化到数据库中并实现重试机制**。如图 10-11，**引入了 notification log database 用于数据持久化**。

**② 接收者会恰好收到一次通知吗？（Will recipients receive a notification exactly once?）**

> [!warning] 反直觉结论（必背）
> **简短回答是：不会（The short answer is no）。**
> 尽管**大多数情况下通知被恰好投递一次**，但**分布式的本质可能导致重复通知**。为减少重复发生，我们**引入去重（dedupe）机制并仔细处理每种失败情况**。
> **简单去重逻辑**：通知事件首次到达时，**通过检查 event ID 判断它是否之前出现过**；**若出现过则丢弃**，否则才发送出去。
> （关于"为什么不可能做到 exactly-once delivery"，原书指向参考文献 [5]：*You Cannot Have Exactly-Once Delivery*。）

##### 附加组件与考量（p160）

| 组件 | 要点 |
|---|---|
| **通知模板（Notification template）** | 大型通知系统每天发出数百万条通知，**许多通知格式相似**，因此引入模板以避免**从零构建每条通知**。通知模板是**预格式化的通知**，通过**自定义参数、样式、追踪链接**等来创建你的专属通知 |
| **通知设置（Notification setting）** | 用户通常每天收到太多通知，**很容易感到不堪其扰**。因此很多网站和应用**给用户提供细粒度的通知设置控制** |
| **限流（[[限流]]）** | 为避免用过多通知淹没用户，**可以限制一个用户能收到的通知数量**。这很重要，因为**如果我们发得太频繁，接收者可能会彻底关掉通知** |
| **重试机制（Retry mechanism）** | **当第三方服务发送通知失败时，通知会被加回消息队列以待重试**。**若问题持续存在，会向开发人员发出告警（alert）** |
| **推送通知安全（Security in push notifications）** | 对 iOS 或 Android 应用，**用 appKey 与 appSecret 来保护推送通知 API** [6]。**只有通过认证或已验证的客户端才允许用我们的 API 发送推送通知** |
| **监控队列中的通知（Monitor queued notifications）** | **要监控的一个关键指标是"排队中的通知总数"**。**若该数字很大，说明 worker 处理通知事件的速度不够快**。为避免投递延迟，**需要更多 worker**（图 10-12，素材来自 [7]）|
| **事件追踪（Events tracking）** | **通知指标如打开率（open rate）、点击率（click rate）、参与度（engagement）**对理解客户行为很重要。**分析服务（analytics service）实现事件追踪**；**通知系统与分析服务的集成通常是必需的**（图 10-13）|

**通知模板示例（原样保留）**：

```
BODY:
You dreamed of it. We dared it. [ITEM NAME] is back — only until [DATE].
CTA:
Order Now. Or, Save My [ITEM NAME]
```

> [!note] 使用模板的 3 个好处
> **保持一致格式（consistent format）**、**降低出错概率（reducing the margin error）**、**节省时间（saving time）**。

**通知设置表字段（原样保留）**：

```
user_id   bigInt
channel   varchar    # push notification, email or SMS
opt_in    boolean    # opt-in to receive notification
```

> [!note] 发送前的检查
> **在向用户发送任何通知之前，我们先检查该用户是否 opt-in 接收这类通知**。

##### 更新后的设计（图 10-14，p162）

相比前一版新增了许多组件：

- **Notification server 增加了两个关键特性：认证（authentication）与限流（rate-limiting）**；
- **增加了重试机制**以处理通知失败：**若系统发送失败，通知被放回消息队列，worker 会重试预定义次数**；
- **通知模板**提供**一致且高效的通知创建流程**；
- 最后，**监控与追踪系统**被加入，用于**系统健康检查与未来改进**。

#### Step 4 - 收尾（p164）

本章设计了一个**支持多种通知格式（push / SMS / email）的可扩展通知系统**，并**采用消息队列来解耦系统组件**。除高层设计外，还深挖了更多组件与优化：

| 主题 | 结论 |
|---|---|
| **可靠性** | 提出了**健壮的重试机制**以最小化失败率 |
| **安全性** | **AppKey / appSecret 配对**确保只有已验证的客户端能发通知 |
| **追踪与监控** | 在通知流的**任何阶段**实施，以捕获重要统计 |
| **尊重用户设置** | 用户可以 **opt-out**；**系统先检查用户设置再发送** |
| **限流** | 用户会**感激**对他们收到的通知数量做**频次上限（frequency capping）** |

> [!question] 自测：第 10 章
> 1. 三种通知格式？日发送量各多少？软实时的含义？
> 2. iOS 推送的 3 个组件？device token 与 payload 是什么？Android 用什么？
> 3. SMS 与 Email 各用哪些第三方服务？为什么要注意可扩展性？FCM 在哪个市场不可用，替代方案？
> 4. 联系信息收集流？user 表与 device 表各存什么？
> 5. 初始设计的 3 个问题（SPOF / 难扩展 / 性能瓶颈）？改进的 3 项措施？
> 6. 改进后各组件职责？发送通知 6 步流程？为什么每种通知类型单独一个队列？
> 7. 为什么不能丢数据？怎么保证？能否 exactly-once？去重逻辑是什么？
> 8. 通知模板的好处？通知设置的 3 个字段？
> 9. 限流、重试、appKey/appSecret、监控队列数量、事件追踪各是什么？
> 10. 更新后设计新增了什么？收尾 5 个主题？

---

### 第11章 Design a News Feed System（p166）

> [!abstract] 本章主线
> 引 Facebook 帮助页定义：**"News feed is the constantly updating list of stories in the middle of your home page. News Feed includes status updates, photos, videos, links, app activity, and likes from people, pages, and groups that you follow on Facebook"** [1]。
> 同类题目：**design Facebook news feed、Instagram feed、Twitter timeline**。
> 骨架：**两条流（feed publishing / news feed building）→ API → 深挖（Web 服务器、Fanout 服务、推 vs 拉、5 层缓存架构）→ 收尾（数据库扩容与其他话题）**。

#### Step 1 - 理解问题并界定设计范围（p167）

**模拟对话（与第 3 章示例一致，但多了媒体）**：

| 候选人 | 面试官 |
|---|---|
| Is this a mobile app? Or a web app? Or both? | **Both** |
| What are the important features? | 用户可以**发帖**，并在信息流页面**看到好友的帖子** |
| Is the news feed sorted by reverse chronological order or any particular order such as topic scores?（例：亲密朋友的帖子分数更高）| To keep things simple, 假设按**时间倒序**排序 |
| How many friends can a user have? | **5000** |
| What is the traffic volume? | **10 million DAU** |
| Can feed contain images, videos, or just text? | **It can contain media files, including both images and videos.** |

> [!tip] 关键数字
> **好友数上限 5000 + DAU 1000 万 + 含媒体内容** —— 这三个数字决定了后面 **fanout 推/拉之争**的取舍：5000 好友意味着"推"的写放大最多 5000 倍；含媒体意味着必须用 **CDN**。

#### Step 2 - 提出高层设计并取得认可（p168）

**设计分成两条流**：

| 流 | 说明 |
|---|---|
| **Feed publishing（发贴）** | 用户发帖时，相应数据被写入**缓存和数据库**；**帖子被填充（populated）到好友的信息流中** |
| **Newsfeed building（信息流构建）** | 为简化，假设信息流是**把好友的帖子按时间倒序聚合**而成 |

##### News Feed APIs（p168）

这些 API 是**客户端与服务器通信的主要方式**，**基于 HTTP**，允许客户端执行**发状态、取信息流、加好友**等操作。这里讨论两个最重要的 API：

**① Feed publishing API**——发帖子用 HTTP POST：

```
POST /v1/me/feed
Params:
• content: content is the text of the post.
• auth_token: it is used to authenticate API requests.
```

**② Newsfeed retrieval API**——取信息流：

```
GET /v1/me/feed
Params:
• auth_token: it is used to authenticate API requests.
```

##### Feed publishing（p168，图 11-2）

| 组件 | 作用 |
|---|---|
| **User** | 可以在浏览器或移动应用上查看信息流。用户通过 API 发一条内容为 "Hello" 的帖子：`/v1/me/feed?content=Hello&auth_token={auth_token}` |
| **Load balancer** | 把流量分发到 Web 服务器 |
| **Web servers** | 把流量重定向到不同的内部服务 |
| **Post service** | 把帖子**持久化到数据库和缓存** |
| **Fanout service** | **把新内容推送到好友的信息流**。**信息流数据存在缓存中以便快速读取** |
| **Notification service** | **通知好友有新内容可用**并**发出推送通知** |

##### Newsfeed building（p169，图 11-3）

| 组件 | 作用 |
|---|---|
| **User** | 发请求取信息流：`/v1/me/feed` |
| **Load balancer** | 把流量重定向到 Web 服务器 |
| **Web servers** | 把请求路由到 newsfeed service |
| **Newsfeed service** | 从**缓存**中取信息流 |
| **Newsfeed cache** | 存储**渲染信息流所需的 news feed IDs** |

#### Step 3 - 设计深挖（p171）

图 11-4 是 feed publishing 的详细设计；大部分组件已在高层设计中讨论过，这里聚焦两个：**web servers** 与 **fanout service**。

##### Web 服务器（p171）

除了与客户端通信，**Web 服务器还执行认证与限流**。

- **只有用有效 `auth_token` 登录的用户才允许发帖**；
- **系统限制一个用户在一定时间内可以发的帖子数量**——这对**防止垃圾信息与滥用内容**至关重要。

##### Fanout 服务（p172，本章核心）

**Fanout（扇出）是把一条帖子投递给所有好友的过程**。两种模型：

| 模型 | 别名 | 时机 |
|---|---|---|
| **Fanout on write** | **push model（推模型）** | **在写时预计算信息流**。新帖子在发布后**立即投递到好友的缓存** |
| **Fanout on read** | **pull model（拉模型）** | **在读时生成信息流**，是**按需（on-demand）模型**。**用户加载主页时才拉取最近的帖子** |

**Fanout on write（推）**：

| Pros | Cons |
|---|---|
| **信息流是实时生成的**，可以**立即推送给好友** | **如果一个用户有很多好友，获取好友列表并为他们所有人生成信息流会很慢、很耗时**——这被称为 **hotkey problem（热键问题）** |
| **读取信息流很快**，因为信息流**在写时已预计算** | **对不活跃用户或很少登录的用户，预计算信息流会浪费计算资源** |

**Fanout on read（拉）**：

| Pros | Cons |
|---|---|
| **对不活跃或很少登录的用户效果更好**——不会在他们身上浪费计算资源 | **读取信息流较慢**，因为信息流**没有预计算** |
| **数据不被推送给好友，因此没有 hotkey problem** | |

> [!note] 本书的选型：**混合方案（hybrid approach）**
> "We adopt a hybrid approach to get benefits of both approaches and avoid pitfalls in them."
> - **由于快速获取信息流至关重要，对大多数用户使用 push 模型**；
> - **对名人（celebrities）或拥有很多好友/粉丝的用户，让粉丝按需拉取（pull）新闻内容，以避免系统过载**；
> - **一致性哈希 是缓解 hotkey 问题的有用技术**，因为它有助于**更均匀地分发请求/数据**。

**Fanout 服务的工作流程（图 11-5，5 步）**：

```
1. 从图数据库（graph database）获取好友 ID。
   图数据库适合管理好友关系与好友推荐（参考文献 [2]）。
2. 从 user cache 获取好友信息。系统随后根据用户设置过滤好友。
   例：如果你 mute 了某人，即使你们仍是好友，她的帖子也不会出现在你的信息流中；
   另一个不显示的原因是用户可以选择性地与特定好友分享信息或对其他人隐藏。
3. 把好友列表和新帖子 ID 发到消息队列。
4. Fanout worker 从消息队列取数据，并把信息流数据存入 news feed cache。
   可以把 news feed cache 看作一个 <post_id, user_id> 映射表。
   每当有新帖子产生，它就被追加到 news feed 表中（图 11-6）。
5. 把 <post_id, user_id> 存入 news feed cache。
```

> [!warning] 内存优化的关键设计（原书强调）
> **如果把完整的 user 和 post 对象都存进缓存，内存消耗会变得非常大。因此只存 ID。**
> 为进一步**保持内存规模小**，我们**设置一个可配置的限制（configurable limit）**。
> **用户在信息流中滚动翻阅数千条帖子的可能性很小**；**大多数用户只对最新内容感兴趣，因此缓存未命中率很低**。

> [!info] 建议复习原书图表：第 173-174 页 - 图 11-5 / 图 11-6
> 图 11-5 是 fanout service 的详细流程，图 11-6 是缓存中信息流的样子。核心结论：**缓存里只放 `<post_id, user_id>` 的 ID 映射 + 可配置的长度上限**，用"用户只看最新"的访问局部性换取内存可控。

##### 信息流读取深挖（p174，图 11-7）

**媒体内容（图片、视频等）存在 **CDN** 中以便快速获取**。

**客户端获取信息流的 6 步**：

```
1. 用户发请求获取她的信息流：/v1/me/feed
2. 负载均衡器把请求重新分发到 Web 服务器
3. Web 服务器调用 news feed service 获取信息流
4. News feed service 从 news feed cache 拿到一个 post ID 列表
5. 用户的信息流不只是一个 feed ID 列表——它还包含用户名、头像、帖子内容、帖子图片等。
   因此 news feed service 从缓存（user cache 和 post cache）取完整的 user 和 post 对象，
   以构造完全"注水"（fully hydrated）的信息流
6. 完全注水的信息流以 JSON 格式返回给客户端用于渲染
```

##### 缓存架构 Cache architecture（p175）

> [!note] 缓存对信息流系统极其重要。**缓存层被划分为 5 层**（图 11-8）：

| 层 | 存什么 |
|---|---|
| **News Feed** | 存**信息流的 ID** |
| **Content** | 存**每一条帖子的数据**。**热门内容存在 hot cache 中** |
| **Social Graph** | 存**用户关系数据** |
| **Action** | 存**用户是否点赞了某帖、回复了某帖、或对帖子做了其他操作** |
| **Counters** | 存**点赞、回复、关注者、关注中**等的计数器 |

#### Step 4 - 收尾（p176）

> [!note] 原书提醒
> "Like any system design interview questions, **there is no perfect way to design a system**. Every company has its unique constraints... **Understanding the tradeoffs of your design and technology choices are important.**"

**扩展数据库（Scaling the database）**：

- Vertical scaling vs Horizontal scaling
- SQL vs NoSQL
- Master-slave replication
- Read replicas
- Consistency models
- Database sharding

**其他话题**：

- **Keep web tier stateless**（Web 层保持无状态）
- **Cache data as much as you can**（尽可能多缓存）
- **Support multiple data centers**（支持多数据中心）
- **Lose couple components with message queues**（用消息队列松耦合组件）
- **Monitor key metrics**（监控关键指标）——例如：**高峰时段的 QPS**，以及**用户刷新信息流时的延迟**

> [!question] 自测：第 11 章
> 1. 澄清对话的 6 个问答？三个关键数字（好友上限/DAU/是否含媒体）？
> 2. 两条流分别是什么？两个 API 的参数？
> 3. Feed publishing 的 6 个组件？Newsfeed building 的 5 个组件？
> 4. Web 服务器除了通信还做什么？为什么要限流？
> 5. Fanout on write 与 fanout on read 的 pros/cons 各 2 条？hotkey problem 是什么？
> 6. 本书的混合方案是怎么做的？一致性哈希在这里的作用？
> 7. Fanout 服务的 5 步流程？为什么只存 ID？可配置限制的依据是什么？
> 8. 信息流读取的 6 步？媒体内容存在哪？
> 9. 缓存 5 层分别存什么？
> 10. 收尾的数据库扩容 6 项 + 其他 5 项？

---

### 第12章 Design a Chat System（p178）

> [!abstract] 本章主线
> 聊天应用对不同的人做不同的事，**钉死（nail down）确切需求极其重要**——例如**不要设计了一个专注群聊的系统，而面试官想的是 1v1 聊天**。
> 骨架：**澄清（1v1 / 群聊 / 上限 / 特性 / 消息长度 / 加密 / 存储时长）→ 通信协议选型（polling → long polling → WebSocket）→ 高层（无状态 / 有状态 / 第三方集成；存储选型；数据模型；message_id）→ 深挖（服务发现、消息流、在线状态）→ 收尾**。

#### Step 1 - 理解问题并界定设计范围（p179）

**市场分类**：

| 类型 | 代表 |
|---|---|
| **1 对 1 聊天应用** | Facebook Messenger、WeChat、WhatsApp |
| **专注群聊的办公聊天应用** | Slack |
| **专注大群互动与低语音延迟的游戏聊天应用** | Discord |

**模拟对话（原书完整 9 问）**：

| 候选人 | 面试官 |
|---|---|
| What kind of chat app shall we design? 1 on 1 or group based? | **It should support both 1 on 1 and group chat.** |
| Is this a mobile app? Or a web app? Or both? | **Both.** |
| What is the scale of this app? A startup app or massive scale? | **It should support 50 million DAU.** |
| For group chat, what is the group member limit? | **A maximum of 100 people** |
| What features are important for the chat app? Can it support attachment? | **1 on 1 chat, group chat, online indicator. The system only supports text messages.** |
| Is there a message size limit? | **Yes, text length should be less than 100,000 characters long.** |
| Is end-to-end encryption required? | **Not required for now** but we will discuss that if time allows. |
| How long shall we store the chat history? | **Forever.** |

**本章聚焦的功能（设计一个像 Facebook Messenger 的应用）**：

- **低投递延迟的 1 对 1 聊天**
- **小群聊天（最多 100 人）**
- **在线状态（Online presence）**
- **多设备支持**——同一账号可以同时登录多个设备
- **推送通知**

**规模**：设计一个支持 **5000 万 DAU** 的系统。

#### Step 2 - 提出高层设计并取得认可（p180）

**基本模型**：客户端可以是移动应用或 Web 应用。**客户端之间不直接通信**，而是**每个客户端连接到一个 chat service**，由它支持上述所有功能。

**聊天服务必须支持的 3 个基本功能**：

1. **接收来自其他客户端的消息**；
2. **为每条消息找到正确的接收者，并把消息转发给接收者**；
3. **若接收者不在线，在服务端为该接收者保存消息，直到她上线**。

##### 网络协议选型（p180）

**发送端**：请求由客户端发起，对聊天应用的发送端也是如此。**发送方通过 chat service 给接收方发消息时，用的是久经考验的 HTTP 协议**——客户端与 chat service 建立 HTTP 连接并发送消息。

> [!note] keep-alive 的作用
> **keep-alive 对此很高效**，因为 **keep-alive 头允许客户端与 chat service 维持一个持久连接**，并**减少 TCP 握手次数**。
> **HTTP 在发送端是个不错的选择**——许多流行聊天应用如 **Facebook [1] 最初就用 HTTP 发送消息**。

**接收端则更复杂**：由于 **HTTP 是客户端发起的**，**从服务器发送消息并不简单**。多年来使用了多种技术来**模拟服务端发起的连接**：**polling、long polling、WebSocket**。

###### Polling（轮询，图 12-3）

客户端**周期性地问服务器是否有消息可用**。

> [!warning] 缺点
> **取决于轮询频率，polling 可能代价高昂**：它**会消耗宝贵的服务器资源，去回答一个大多数时候答案是"没有"的问题**。

###### Long polling（长轮询，图 12-4）

客户端**保持连接打开，直到真的有新消息可用，或达到超时阈值**。**一旦客户端收到新消息，它立即再发一个请求给服务器，重启该过程**。

**3 个缺点（必背）**：

1. **发送方和接收方可能没有连到同一个 chat server**。基于 HTTP 的服务器**通常是无状态的**；**如果你用 round robin 做负载均衡，收到消息的那台服务器可能与接收消息的客户端之间没有长轮询连接**；
2. **服务器没有好办法判断客户端是否断开**；
3. **效率低**。如果用户**不怎么聊天**，**长轮询在超时后仍会周期性地建立连接**。

###### WebSocket（图 12-5，p182）

**是从服务器向客户端发送异步更新最常用的解决方案**。

| 特性 | 说明 |
|---|---|
| 发起方 | **WebSocket 连接由客户端发起** |
| 方向性 | **双向（bi-directional）** |
| 持久性 | **持久（persistent）** |
| 建立方式 | **以 HTTP 连接开始其生命周期**，可**通过一些定义良好的握手"升级"为 WebSocket 连接** |
| 穿透性 | 通过这条持久连接，**服务器可以向客户端发送更新**。**即使有防火墙，WebSocket 连接通常也能工作**——因为它们**使用 80 或 443 端口，这也正是 HTTP/HTTPS 使用的端口** |

> [!note] 发送端也用 WebSocket
> 前面说发送端用 HTTP 没问题，**但既然 WebSocket 是双向的，没有强烈的技术理由不把它也用于发送**（图 12-6）。
> **发送和接收都用 WebSocket，可以简化设计，并让客户端与服务器的实现更直观**。**由于 WebSocket 连接是持久的，服务端高效的连接管理至关重要**。

> [!warning] 重要澄清
> 选择 WebSocket 作为**客户端与服务器之间实时消息**的主通信协议，**并不意味着其他一切都必须用 WebSocket**。事实上，**聊天应用的大多数功能（注册、登录、用户资料等）都可以用基于 HTTP 的传统请求/响应方式**。

##### 高层设计（p184，图 12-7）

聊天系统被分成**三大类**：**无状态服务（stateless services）、有状态服务（stateful services）、第三方集成（third-party integration）**。

| 类别 | 说明 |
|---|---|
| **Stateless Services** | 传统的**面向公众的请求/响应服务**，用于管理**登录、注册、用户资料**等。这些是很多网站和应用的常见功能。**无状态服务位于负载均衡器之后**，负载均衡器的工作是**根据请求路径把请求路由到正确的服务**。这些服务**可以是单体也可以是独立的微服务**。**我们不需要自己构建很多这类无状态服务**，市场上已有可轻松集成的服务。**其中会在深挖中详述的一个是 service discovery**——它的主要工作是**给客户端一份可连接的 chat server 的 DNS 主机名列表** |
| **Stateful Service** | **唯一的有状态服务就是 chat service**。之所以有状态，是因为**每个客户端都与一台 chat server 维持一条持久网络连接**。在这个服务中，**只要服务器仍然可用，客户端通常不会切换到另一台 chat server**。**service discovery 与 chat service 紧密协作以避免服务器过载** |
| **Third-party integration** | 对聊天应用而言，**推送通知是最重要的第三方集成**——它是在**应用未运行时也能告知用户有新消息到达**的方式。**正确集成推送通知至关重要**（详见第 10 章）|

##### 可扩展性（p185）

小规模时，上述所有服务**可以放在一台服务器上**。即使在我们设计的这个规模，**理论上也有可能把所有用户连接放进一台现代云服务器**。**一台服务器能处理的并发连接数很可能就是限制因素**。

> [!note] 原书给出的量级计算（必背）
> 在我们的场景中，**100 万并发用户**，假设**每个用户连接在服务器上需要 10K 内存**（这是个**非常粗略的数字，且高度依赖语言选择**），那么**一台机器上只需约 10GB 内存就能容纳所有连接**。

> [!warning] 但绝对不要这么设计
> "If we propose a design where everything fits in one server, **this may raise a big red flag in the interviewer's mind**. No technologist would design such a scale in a single server. **Single server design is a deal breaker** due to many factors. **The single point of failure is the biggest among them.**"
> **不过，从单服务器设计开始是完全没问题的**——**只要确保面试官知道这只是一个起点**。

**图 12-8 调整后的高层设计**：

- 客户端与 chat server **维持一条持久的 WebSocket 连接**用于实时消息；
- **Chat servers**：促进消息的发送/接收；
- **Presence servers**：管理**在线/离线状态**；
- **API servers**：处理**用户登录、注册、修改资料**等一切其他事情；
- **Notification servers**：发送推送通知；
- **Key-value store**：**存储聊天历史**。**当离线用户上线时，她会看到之前所有的聊天历史**。

##### 存储 Storage（p186）

需要决定用**关系型数据库还是 NoSQL 数据库**。要做出明智决定，需**考察数据类型与读写模式**。

**两类数据**：

| 类型 | 内容 | 存储方案 |
|---|---|---|
| **通用数据（generic data）** | **用户资料、设置、好友列表** | 存放在**健壮可靠的关系型数据库**中；**用复制与分片**满足可用性与可扩展性需求 |
| **聊天历史数据（chat history data）** | **聊天系统独有** | 见下 |

**聊天历史数据的读写模式（4 条，必背）**：

1. **对聊天系统而言，数据量是巨大的**。一项研究 [2] 显示：**Facebook Messenger 和 WhatsApp 每天处理 600 亿条消息**；
2. **只有最近的聊天被频繁访问**。**用户通常不会去查旧聊天**；
3. 尽管大多数情况下查看的是**非常近期的聊天历史**，**用户也可能使用需要随机访问数据的功能**，例如**搜索、查看你的 @ 提及、跳转到特定消息**等。**这些场景应该被数据访问层支持**；
4. **对 1 对 1 聊天应用，读写比约为 1:1**。

> [!note] 推荐键值存储的 4 个理由
> 1. **键值存储易于水平扩展**；
> 2. **键值存储提供非常低的数据访问延迟**；
> 3. **关系型数据库不能很好地处理数据的长尾（long tail）[3]**——**当索引变大时，随机访问代价高昂**；
> 4. **键值存储已被其他经过验证的可靠聊天应用采用**：**Facebook Messenger 用 HBase [4]**，**Discord 用 Cassandra [5]**。

##### 数据模型 Data models（p187）

**1 对 1 聊天的消息表**（图 12-9）：

- **主键是 `message_id`**，它**用来决定消息顺序**；
- **不能依赖 `created_at` 来决定消息顺序**，因为**两条消息可能在同一时间被创建**。

**群聊的消息表**（图 12-10）：

- **复合主键是 `(channel_id, message_id)`**；
- **这里 channel 和 group 表示同一个意思**；
- **`channel_id` 是分区键（partition key）**，因为**群聊中的所有查询都在一个 channel 内进行**。

##### Message ID（p189）

**`message_id` 承载着确保消息顺序的责任**。要保证消息顺序，message_id 必须满足两条要求：

1. **IDs must be unique**（唯一）
2. **IDs should be sortable by time**（可按时间排序，即新行的 ID 比旧行大）

**三种方案**：

| 方案 | 说明 |
|---|---|
| **① MySQL 的 `auto_increment`** | 最先想到的，但 **NoSQL 数据库通常不提供这个特性** |
| **② 全局 64 位序列号生成器，如 Snowflake** [6] | 详见**第 7 章** |
| **③ 本地序列号生成器（local sequence number generator）** | **"本地"意味着 ID 只在一个组内唯一**。之所以可行，是因为**维护消息顺序只需在 1 对 1 channel 或群 channel 内做到就够了**。**相比全局 ID 实现，这种做法更容易实现** |

#### Step 3 - 设计深挖（p190）

深挖三个方向：**service discovery、messaging flows、online/offline indicators**。

##### 服务发现 Service discovery（p190）

**主要作用**：**根据地理位置、服务器容量等标准，为客户端推荐最佳的 chat server**。

> [!note] 工具
> **Apache Zookeeper** [7] 是**流行的开源服务发现解决方案**。它**注册所有可用的 chat server**，并**根据预定义标准为客户端挑选最佳 chat server**。

**图 12-11 的流程（4 步）**：

```
1. User A 尝试登录应用
2. 负载均衡器把登录请求发给 API servers
3. 后端完成用户认证后，service discovery 为 User A 找到最佳 chat server。
   本例中选中 server 2，并把服务器信息返回给 User A
4. User A 通过 WebSocket 连接到 chat server 2
```

##### 消息流 Message flows（p190）

###### 1 对 1 聊天流（图 12-12）

```
1. User A 向 Chat server 1 发送一条聊天消息
2. Chat server 1 从 ID generator 获取一个 message ID
3. Chat server 1 把消息发到 message sync queue
4. 消息被存入 key-value store
5.a. 若 User B 在线 → 消息被转发到 User B 连接的 Chat server 2
5.b. 若 User B 离线 → 从 push notification（PN）servers 发出推送通知
6. Chat server 2 把消息转发给 User B。
   （User B 与 Chat server 2 之间有一条持久的 WebSocket 连接）
```

###### 多设备消息同步（图 12-13，p192）

图 12-13 中 **User A 有两台设备：手机和笔记本电脑**。用手机登录时，它与 Chat server 1 建立 WebSocket 连接；笔记本与 Chat server 1 之间也有一条连接。

**核心机制**：**每台设备维护一个叫 `cur_max_message_id` 的变量**，**记录该设备上的最新消息 ID**。满足以下**两个条件**的消息被视为**新消息**：

1. **接收者 ID 等于当前登录用户的 ID**；
2. **键值存储中的消息 ID 大于 `cur_max_message_id`**。

> [!note] 结论
> **由于每台设备有各自不同的 `cur_max_message_id`，消息同步变得容易**——每台设备都能从 KV 存储拿到新消息。

###### 小群聊天流（图 12-14 / 12-15，p193）

假设群里有 3 个成员（User A、B、C）。**User A 的消息被复制到每个群成员的 message sync queue**：一个给 User B，一个给 User C。**可以把 message sync queue 想象成接收者的收件箱（inbox）**。

**这个设计选择对小群聊天是好的，因为**：

- **它简化了消息同步流程**——**每个客户端只需检查自己的收件箱就能拿到新消息**；
- **当群人数较少时，在每个接收者的收件箱里存一份副本并不算太昂贵**。

> [!note] 真实上限
> **WeChat 使用类似的做法，并把群限制在 500 人** [8]。**但对于成员很多的群，为每个成员存一份消息副本是不可接受的**。

**接收端**：一个接收者可以收到来自多个用户的消息。**每个接收者有一个收件箱（message sync queue），其中包含来自不同发送者的消息**（图 12-15）。

##### 在线状态 Online presence（p194）

**在线状态指示器是许多聊天应用的基本功能**——通常在用户头像或用户名旁看到一个绿点。

**高层设计中，presence servers 负责管理在线状态并通过 WebSocket 与客户端通信**。会触发在线状态变更的几种流：

| 流 | 说明 |
|---|---|
| **用户登录（User login）** | 登录流程在"Service Discovery"一节已说明。**客户端与实时服务之间建立 WebSocket 连接后，user A 的在线状态与 `last_active_at` 时间戳被保存到 KV store**。**登录之后，presence indicator 显示该用户在线** |
| **用户登出（User logout）** | 走 user logout 流程（图 12-17）。**KV store 中的在线状态被改为 offline**，presence indicator 显示用户离线 |
| **用户断线（User disconnection）** | 见下 |

###### 用户断线与心跳机制（p195）

**朴素做法的问题**：把用户标记为 offline，等连接重建时再改成 online。**但这个做法有一个重大缺陷**：**用户在短时间内频繁断开并重连是很常见的**（例如**穿过隧道时网络会反复断连**）。**每次断线/重连都更新在线状态会让状态指示器变化过于频繁，导致糟糕的用户体验**。

**解决方案：心跳机制（heartbeat mechanism）**：

- **在线客户端周期性地向 presence servers 发送心跳事件**；
- **若 presence server 在一定时间内（比如 x 秒）收到来自客户端的心跳事件，则认为该用户在线；否则视为离线**。

> [!info] 建议复习原书图表：第 195 页 - 图 12-18
> 客户端**每 5 秒**向服务器发一次心跳事件；**发了 3 次心跳后客户端断开，且在 x = 30 秒内没有重连**（该数字是为演示逻辑而任意选取的），**在线状态被改为 offline**。
> 核心结论：**用"心跳 + 超时窗口"把抖动的网络断连过滤掉，避免状态闪烁**——5 秒心跳 / 30 秒超时是一组可直接引用的示例参数。

###### 在线状态扇出 Online status fanout（p196）

**User A 的好友如何知道状态变化？（图 12-19）**

- **Presence servers 使用发布-订阅模型（publish-subscribe model）**，**每一对好友维持一个 channel**；
- **当 User A 的在线状态变化时，它把事件发布到三个 channel：A-B、A-C、A-D**。这三个 channel 分别被 User B、C、D 订阅；
- 因此**好友很容易获得在线状态更新**。**客户端与服务器之间的通信通过实时 WebSocket**。

> [!warning] 大规模时的瓶颈
> 上述设计**对小的用户群是有效的**（例如 **WeChat 用类似做法，因为其用户群上限是 500**）。
> **但对于更大的群，通知所有成员在线状态既昂贵又耗时**：假设一个群有 **100,000 个成员**，**每次状态变更会产生 100,000 个事件**。
> **解决该性能瓶颈的一个可能方案是：只在用户进入一个群或手动刷新好友列表时才拉取在线状态。**

> [!info] 建议复习原书图表：第 184-196 页 - 图 12-7 / 12-8 / 12-11 / 12-12 / 12-13 / 12-14 / 12-15 / 12-19
> 核心结论：**聊天系统 = 有状态长连接层（chat/presence server）+ 无状态 API 层 + KV 存储 + 推送通知**；消息靠"每个接收者一个 sync queue（收件箱）"同步，在线状态靠"心跳 + pub/sub channel"传播。

#### Step 4 - 收尾（p198）

本章提出了**同时支持 1 对 1 聊天与小群聊天的聊天系统架构**。**WebSocket 用于客户端与服务器之间的实时通信**。系统包含以下组件：

| 组件 | 职责 |
|---|---|
| **chat servers** | 实时消息收发 |
| **presence servers** | 管理在线状态 |
| **push notification servers** | 发送推送通知 |
| **key-value stores** | 聊天历史持久化 |
| **API servers** | 其他功能 |

**额外可谈的点**：

| 话题 | 要点 |
|---|---|
| **支持媒体文件（照片和视频）** | **媒体文件在体积上比文本大得多**。**压缩、云存储、缩略图**都是值得谈的话题 |
| **端到端加密** | **WhatsApp 支持消息端到端加密**，**只有发送者和接收者能读到消息**（参考文献 [9]）|
| **客户端缓存消息** | **在客户端缓存消息对减少客户端与服务器之间的数据传输很有效** |
| **改善加载时间** | **Slack 构建了一个地理分布的网络来缓存用户数据、channel 等，以获得更好的加载时间** [10]（Flannel）|
| **错误处理 ①：chat server 故障** | **一台 chat server 上可能有数十万甚至更多的持久连接**。**若一台 chat server 下线，service discovery（Zookeeper）会为客户端提供一个新的 chat server 以建立新连接** |
| **错误处理 ②：消息重发机制** | **重试（retry）与排队（queueing）是重发消息的常用技术** |

> [!question] 自测：第 12 章
> 1. 9 个澄清问答？本章聚焦的 5 个功能？DAU 与群成员上限？
> 2. 聊天服务的 3 个基本功能？
> 3. 发送端为什么 HTTP 可以？keep-alive 的作用？
> 4. Polling / Long polling / WebSocket 各自的缺点或特性？Long polling 的 3 个缺点？
> 5. WebSocket 的 5 个特性（谁发起、双向、持久、如何建立、端口）？为什么其他功能仍用 HTTP？
> 6. 三大类组件（无状态/有状态/第三方集成）？service discovery 的作用？
> 7. 单机能扛多少连接（100 万并发 × 10K = 10GB）？为什么仍不能用单服务器设计？
> 8. 两类数据分别存什么？聊天历史的 4 条读写模式？600 亿条/天出自哪里？为什么选 KV 存储（4 条理由 + HBase/Cassandra）？
> 9. 1v1 与群聊的消息表主键？为什么不能用 created_at 排序？message_id 三种生成方案？
> 10. 1v1 消息流 6 步？多设备同步的 `cur_max_message_id` 机制？
> 11. 小群聊为什么给每个成员复制一份消息？WeChat 的群上限？
> 12. 心跳机制的参数（5 秒 / 30 秒）？在线状态扇出的 pub/sub 模型？10 万人大群怎么办？
> 13. 收尾 6 个话题（媒体、E2E 加密、客户端缓存、Slack Flannel、chat server 故障、重发）？

---

### 第13章 Design a Search Autocomplete System（p200）

> [!abstract] 本章主线
> 在 Google 搜索或 Amazon 购物时，**你在搜索框里打字就会呈现一个或多个匹配项**，这个功能叫 **autocomplete、typeahead、search-as-you-type 或 incremental search**。
> 本题也叫 **"design top k"** 或 **"design top k most searched queries"**。
> 骨架：**澄清（前缀匹配 / 返回 5 条 / 按热度排序 / 无拼写检查 / 仅英文 / 小写字母）→ 估算（24,000 QPS）→ 高层（数据收集服务 + 查询服务）→ 深挖（Trie 数据结构 / 数据收集 / 查询服务 / 存储扩容 / Trie 操作）→ 收尾（多语言 / 分国家 / 实时热搜）**。

#### Step 1 - 理解问题并界定设计范围（p201）

**模拟对话（7 问）**：

| 候选人 | 面试官 |
|---|---|
| Is the matching only supported at the beginning of a search query or in the middle as well? | **Only at the beginning**（只支持前缀匹配）|
| How many autocomplete suggestions should the system return? | **5** |
| How does the system know which 5 suggestions to return? | **由热度（popularity）决定，取决于历史查询频率** |
| Does the system support spell check? | **No**, spell check or autocorrect is not supported. |
| Are search queries in English? | **Yes.** 若时间允许最后可讨论多语言支持 |
| Do we allow capitalization and special characters? | **No**, 假设所有查询都是**小写字母字符** |
| How many users use the product? | **10 million DAU** |

**需求汇总（5 条）**：

| 需求 | 说明 + 关键数字 |
|---|---|
| **Fast response time** | 用户打字时建议必须**足够快地出现**。一篇关于 **Facebook autocomplete 系统**的文章 [1] 揭示：**系统需要在 100 毫秒内返回结果，否则会造成卡顿（stuttering）** |
| **Relevant** | 建议应与搜索词相关 |
| **Sorted** | 返回结果**必须按热度或其他排序模型排序** |
| **Scalable** | 能处理高流量 |
| **Highly available** | **系统的一部分离线、变慢或出现意外网络错误时，系统仍应可用可访问** |

**容量估算（每一步都要会推）**：

| 项 | 计算 | 结果 |
|---|---|---|
| DAU | — | **1000 万** |
| 人均搜索 | — | **10 次/天** |
| **每个 query string 的数据量** | 用 **ASCII 编码，1 字符 = 1 byte**；假设**一个 query 含 4 个单词，每个单词平均 5 个字符** | **4 × 5 = 20 bytes/query** |
| **每个字符一次请求** | 用户往搜索框**每输入一个字符**，客户端就向后端发一次请求。**平均每个搜索 query 发 20 个请求**。例如打完 "dinner" 会发出 6 个请求 | 见下方代码块 |
| **QPS** | 10,000,000 users × 10 queries/day × 20 characters / 24 hours / 3600 seconds | **~24,000 QPS** |
| **峰值 QPS** | QPS × 2 | **~48,000** |
| **每日新增存储** | 假设 **20% 的每日查询是新的**：10 million × 10 queries/day × 20 byte/query × 20% | **0.4 GB/天** |

**打字 "dinner" 时发出的 6 个请求（原样保留）**：

```
search?q=d
search?q=di
search?q=din
search?q=dinn
search?q=dinne
search?q=dinner
```

> [!note] 两个必须记住的数字
> **100 ms 响应上限**（Facebook 的经验值）与 **24,000 QPS / 峰值 48,000**。

#### Step 2 - 提出高层设计并取得认可（p203）

**系统分成两块**：

| 服务 | 说明 |
|---|---|
| **Data gathering service** | **收集用户输入的查询并实时聚合**。**对大数据集而言实时处理并不现实**，但**这是一个好的起点**（深挖中会给出更现实的方案）|
| **Query service** | **给定一个搜索 query 或前缀，返回 5 个最常被搜索的词** |

##### Data gathering service（p203）

简化示例：**假设有一个 frequency table 存 query string 及其频率**（图 13-2）。**开始时表为空**；随后用户依次输入查询 **"twitch"、"twitter"、"twitter"、"twillo"**，图 13-2 展示了 frequency table 如何被更新。

##### Query service（p203）

假设有一个 frequency table（表 13-1），有两个字段：

| 字段 | 含义 |
|---|---|
| **Query** | 存查询字符串 |
| **Frequency** | 表示该查询被搜索的次数 |

**用户输入 "tw" 时，显示如下 top 5 搜索查询**（图 13-3，基于表 13-1）。

> [!warning] 原文缺失标注
> 原书 "To get top 5 frequently searched queries, execute the following SQL query:" 之后的 **SQL 语句未被提取**（PDF 中为图片）。此处如实标注原文缺失。

> [!note] 原书判断
> "This is an acceptable solution **when the data set is small**. When it is large, **accessing the database becomes a bottleneck**." —— 深挖中探索优化。

#### Step 3 - 设计深挖（p206）

深挖与优化方向：**Trie 数据结构 → Data gathering service → Query service → Scale the storage → Trie operations**。

##### Trie 数据结构（p206）

> [!note] 为什么要 Trie
> 高层设计用关系型数据库存储，但**从关系型数据库取 top 5 搜索查询效率低下**。用 **trie（前缀树，prefix tree）** 来克服该问题。**由于 trie 对该系统至关重要，我们会花大量时间设计一个定制化的 trie**（部分想法来自文章 [2] 和 [3]）。

**原书的边界说明**：理解基础 trie 对本题是必需的，**但这更像数据结构题而非系统设计题**，且网上资料很多；**本章只讨论 trie 的概览，重点放在如何优化基础 trie 以提升响应时间**。

**Trie 的核心概念（4 条）**：

1. **Trie 是一种树状数据结构**（发音 "try"，名字来自 **retrieval**，表明它是为字符串检索操作设计的）；
2. **根节点代表空字符串**；
3. **每个节点存一个字符，并有 26 个子节点**（每个可能的字符一个）。**为节省空间，我们不画出空链接**；
4. **每个树节点代表一个单词或一个前缀字符串**。

图 13-5 展示了一个包含搜索查询 **"tree"、"try"、"true"、"toy"、"wish"、"win"** 的 trie（**搜索查询用更粗的边框高亮**）。

**加入频率信息**：基础 trie 在节点中存字符。**要支持按频率排序，节点中需要包含频率信息**。加入频率信息后，更新后的 trie 如图 13-6。

##### Autocomplete 算法与复杂度（p208）

**先定义术语**：

| 符号 | 含义 |
|---|---|
| **p** | **前缀的长度** |
| **n** | **trie 中节点的总数** |
| **c** | **给定节点的子节点数** |

**获取 top k 最常搜索查询的 3 步**：

| 步骤 | 动作 | 时间复杂度 |
|---|---|---|
| **1. 找到前缀** | Find the prefix | **O(p)** |
| **2. 从前缀节点遍历子树，得到所有合法子节点** | 一个子节点**若能构成合法的 query string** 则是合法的 | **O(c)** |
| **3. 对子节点排序并取 top k** | Sort the children and get top k | **O(c log c)** |

**总时间复杂度**：

$$O(p) + O(c) + O(c\log c)$$

**图 13-7 的例子**：设 **k = 2**，用户输入 "tr"：

```
Step 1: 找到前缀节点 "tr"
Step 2: 遍历子树得到所有合法子节点。本例中 [tree: 10]、[true: 35]、[try: 29] 是合法的
Step 3: 排序并取 top 2 → [true: 35] 和 [try: 29] 是前缀 "tr" 的 top 2 查询
```

> [!warning] 为什么太慢
> "The above algorithm is straightforward. However, **it is too slow because we need to traverse the entire trie to get top k results in the worst-case scenario**."

**两项优化**：

###### 优化 1：限制前缀的最大长度（p209）

**用户很少在搜索框里输入很长的查询**，因此可以**安全地说 p 是一个小整数，比如 50**。若限制前缀长度，**"找前缀"的时间复杂度可从 O(p) 降到 O(small constant)，即 O(1)**。

###### 优化 2：在每个节点缓存 top 搜索查询（p209）

**为避免遍历整棵 trie，我们在每个节点存 top k 最常使用的查询**。由于 **5 到 10 条自动补全建议对用户就足够了**，**k 是一个相对小的数**。**在我们的具体场景中，只缓存 top 5 搜索查询**。

> [!note] 权衡（原书原话）
> "By caching top search queries at every node, we **significantly reduce the time complexity** to retrieve the top 5 queries. However, **this design requires a lot of space** to store top queries at every node. **Trading space for time is well worth it as fast response time is very important.**"

图 13-8：每个节点存 top 5 查询。例如**前缀 "be" 的节点存：`[best: 35, bet: 29, bee: 20, be: 15, beer: 10]`**。

**优化后的复杂度**：

| 步骤 | 复杂度 |
|---|---|
| 1. 找到前缀节点 | **O(1)** |
| 2. 返回 top k（因已缓存）| **O(1)** |

$$\Rightarrow \text{获取 top k 查询只需 } \mathbf{O(1)}$$

##### Data gathering service（重设计，p210）

> [!warning] 原方案为什么不现实（2 条）
> 1. **用户每天可能输入数十亿条查询**。**在每条查询上都更新 trie 会显著拖慢查询服务**；
> 2. **trie 一旦建好，top 建议可能变化不大**。因此**没必要频繁更新 trie**。

**统一的基础**：尽管用例不同（**Twitter 这类实时应用需要最新的自动补全建议**；而**许多 Google 关键词的建议可能每天变化不大**），**数据收集服务的底层基础是相同的**——**用于构建 trie 的数据通常来自 analytics 或 logging 服务**。

**图 13-9 重设计后的各组件**：

| 组件 | 说明 |
|---|---|
| **Analytics Logs** | **存储关于搜索查询的原始数据**。**日志是追加-only（append-only）的，且不带索引**。表 13-3 是日志文件的一个例子 |
| **Aggregators（聚合器）** | **analytics logs 的规模通常非常大，且数据格式不适合**。我们需要**聚合数据**以便系统处理。**根据用例不同，聚合方式也不同**：**对 Twitter 这类实时应用，用更短的时间间隔聚合**；反之，**每周聚合一次对很多用例可能就够了**。**面试时要确认实时结果是否重要。我们假设 trie 每周重建一次** |
| **Aggregated Data** | 表 13-4 是聚合后的周数据示例。**"time" 字段表示一周的开始时间**；**"frequency" 字段是该周对应查询出现次数的总和** |
| **Workers** | **一组按固定间隔执行异步任务的服务器**。**它们构建 trie 数据结构并把它存入 Trie DB** |
| **Trie Cache** | **分布式缓存系统，把 trie 保存在内存中以便快速读取**。**它对 DB 做每周快照** |
| **Trie DB** | **持久化存储**。有两个选项（见下）|

**Trie DB 的两种存储选项（p212）**：

| 选项 | 做法 |
|---|---|
| **① 文档存储（Document store）** | **由于新 trie 是每周构建的，我们可以周期性地对它做快照、序列化，并把序列化后的数据存进数据库**。**MongoDB [4] 这类文档存储很适合序列化数据** |
| **② 键值存储（Key-value store）** | 通过以下逻辑**把 trie 表示成哈希表形式**：**trie 中的每个前缀映射到哈希表的一个 key**；**每个 trie 节点上的数据映射到哈希表的一个 value**（图 13-10）|

> [!info] 建议复习原书图表：第 212 页 - 图 13-10
> 左侧每个 trie 节点映射到右侧的 `<key, value>` 对。核心结论：**trie 可以被"扁平化"成前缀 → top-k 列表的 KV 映射**，从而直接复用第 6 章的分布式键值存储。

##### Query service（p213）

高层设计中 query service 直接查数据库取 top 5 结果（低效）。图 13-11 是改进后的设计：

```
1. 搜索查询被发送到负载均衡器
2. 负载均衡器把请求路由到 API servers
3. API servers 从 Trie Cache 取 trie 数据，并为客户端构造自动补全建议
4. 若数据不在 Trie Cache 中，我们把数据补回缓存。
   这样，同一前缀的后续请求都从缓存返回。
   缓存未命中可能发生在：缓存服务器内存耗尽或离线时
```

**Query service 需要闪电般的速度，提出 3 项优化**：

| 优化 | 要点 |
|---|---|
| **AJAX 请求** | 对 Web 应用，浏览器通常**发送 AJAX 请求来获取自动补全结果**。**AJAX 的主要好处是：发送/接收请求/响应不会刷新整个网页** |
| **浏览器缓存** | 对很多应用，**自动补全建议在短时间内可能变化不大**，因此可以**保存在浏览器缓存中，让后续请求直接从缓存取结果**。**Google 搜索引擎使用了同样的缓存机制**。图 13-12 是在 Google 输入 "system design interview" 时的响应头——**Google 把结果在浏览器中缓存 1 小时** |
| **数据采样（Data sampling）** | 对大规模系统，**记录每一条搜索查询需要大量处理能力与存储**。**数据采样很重要**。例如：**系统只记录每 N 个请求中的 1 个** |

> [!note] HTTP 缓存头解读（原书给出）
> **`private`** 在 cache-control 中表示**结果面向单个用户，不能被共享缓存缓存**；**`max-age=3600`** 表示**缓存有效期为 3600 秒，即 1 小时**。

##### Trie 操作（p215）

| 操作 | 说明 |
|---|---|
| **Create** | **Trie 由 workers 使用聚合后的数据创建**。数据来源是 **Analytics Log/DB** |
| **Update** | 两种方式（见下）|
| **Delete** | 见下 |

**Update 的两种方式**：

| 选项 | 说明 |
|---|---|
| **Option 1：每周更新 trie** | **一旦新 trie 被创建，新 trie 就替换旧的** |
| **Option 2：直接更新单个 trie 节点** | **我们尽量避免这个操作，因为它很慢**。但如果 **trie 规模小，这是可接受的方案**。**当我们更新一个 trie 节点时，它一直到根的所有祖先都必须更新**，因为**祖先存着子节点的 top queries**。图 13-13：左侧查询 "beer" 原值 10，右侧被更新为 30 —— **该节点及其祖先的 "beer" 值都被更新为 30** |

**Delete（p216）**：

- **我们必须移除仇恨、暴力、色情或危险的自动补全建议**；
- **我们在 Trie Cache 前面加一个过滤层（filter layer）**（图 13-14）来**过滤掉不想要的建议**。**有了过滤层，我们就可以灵活地根据不同的过滤规则移除结果**；
- **不想要的建议会被异步地从数据库中物理删除**，这样**下一个更新周期就会用正确的数据集来构建 trie**。

##### 存储扩容 Scale the storage（p216）

当 trie 增长到**一台服务器装不下**时怎么办？

**朴素做法：按首字母分片**。由于只支持英文，可以这样做：

| 服务器数 | 分片方式 |
|---|---|
| 2 台 | 第 1 台存 **'a'–'m'**，第 2 台存 **'n'–'z'** |
| 3 台 | 拆成 **'a'–'i'**、**'j'–'r'**、**'s'–'z'** |
| 最多 26 台 | 因为英文字母有 26 个 |

**定义基于第一个字符的分片为"第一级分片（first level sharding）"**。**要存储超过 26 台服务器的数据，可以在第二级甚至第三级再分片**。例如：**以 'a' 开头的查询可以拆成 4 台服务器：'aa-ag'、'ah-an'、'ao-au'、'av-az'**。

> [!warning] 致命缺陷
> "At the first glance this approach seems reasonable, **until you realize that there are a lot more words that start with the letter 'c' than 'x'. This creates uneven distribution.**"（以 c 开头的单词远多于以 x 开头的 → **分布不均**）

**解法（p217）**：**分析历史数据的分布模式，应用更聪明的分片逻辑**（图 13-15）。**Shard map manager 维护一个查找数据库，用于标识各行应该存在哪里**。例如：**如果历史上 's' 的查询数量与 'u','v','w','x','y','z' 加起来的数量相近，我们可以维护两个分片：一个给 's'，一个给 'u'–'z'**。

> [!info] 建议复习原书图表：第 206-217 页 - 图 13-5 / 13-6 / 13-7 / 13-8 / 13-9 / 13-10 / 13-11 / 13-13 / 13-15
> 核心结论：**trie 的两大优化（限前缀长度 p≤50 + 每节点缓存 top 5）把查询从 O(p)+O(c)+O(c logc) 降到 O(1)**；**分片不能用"按首字母均匀切"，必须靠 shard map manager 依据历史分布做非均匀映射**。

#### Step 4 - 收尾（p218）

**面试官追问 1：如何扩展设计以支持多语言？**

> 为支持非英文查询，**我们在 trie 节点中存储 Unicode 字符**。Unicode 定义（若不熟悉）：**"an encoding standard covers all the characters for all the writing systems of the world, modern and ancient"** [5]。

**面试官追问 2：如果某个国家的 top 搜索查询与其他国家不同怎么办？**

> 这种情况下，**我们可以为不同国家构建不同的 trie**。为提升响应时间，**可以把 trie 存在 **CDN** 中**。

**面试官追问 3：如何支持 trending（实时）搜索查询？**

假设一个新闻事件爆发，某个搜索查询突然变火。**我们原来的设计将不起作用，因为**：

- **离线 worker 还没被调度去更新 trie**（因为这是**按周调度**的）；
- **即使被调度了，构建 trie 也要花很长时间**。

> [!note] 原书边界
> **构建实时搜索自动补全很复杂，超出本书范围**，这里只给几个思路：
> 1. **通过分片减少工作数据集**；
> 2. **改变排序模型，给最近的搜索查询更大的权重**；
> 3. **数据可能以流的形式到来，我们无法一次拿到全部数据**。流式处理需要一整套不同的系统：**Apache Hadoop MapReduce [6]、Apache Spark Streaming [7]、Apache Storm [8]、Apache Kafka [9]** 等（这些话题需要专门领域知识，此处不展开）。

> [!question] 自测：第 13 章
> 1. 7 个澄清问答？5 条需求？Facebook 的响应时间上限是多少毫秒？
> 2. 估算：20 bytes/query 怎么来的？为什么每次输入要发一个请求（20 次/query）？QPS 与峰值 QPS？每日新增存储？
> 3. 两个服务分别是什么？frequency table 的两个字段？
> 4. Trie 的 4 条核心概念？为什么要在节点里加频率？
> 5. Top k 算法的 3 步与各自复杂度？总复杂度？
> 6. 两项优化分别是什么？优化后的复杂度？"以空间换时间"的原话依据？
> 7. 为什么实时更新 trie 不现实（2 条）？重设计后的 6 个组件？聚合周期怎么定？
> 8. Trie DB 的两种存储选项？trie 怎么映射成哈希表？
> 9. 查询服务 4 步流程？3 项优化？`max-age=3600` 和 `private` 各是什么意思？
> 10. Trie 的 create/update/delete？为什么更新单个节点要一路更新到根？过滤层的作用？
> 11. 按首字母分片的问题？shard map manager 怎么解决？
> 12. 3 个收尾追问（多语言、分国家、实时热搜）？

---

### 第14章 Design YouTube（p220）

> [!abstract] 本章主线
> 本题的解法**可以应用到其他视频分享平台的面试题，如 Netflix 和 Hulu**。
> **YouTube 看起来简单：内容创作者上传视频，观众点播放。但在这份简单之下有大量复杂技术。**
> 骨架：**真实统计数据 → 澄清（功能/客户端/DAU/时长/国际化/分辨率/加密/文件大小/是否用云）→ 估算（150 TB/天、CDN $150,000/天）→ 高层（Client / CDN / API servers；上传流 + 播放流）→ 深挖（转码 + DAG 模型 + 转码架构 6 组件 + 速度/安全/成本优化 + 错误处理）→ 收尾**。

**2020 年 YouTube 的真实统计（原书列举，面试加分素材）**：

| 指标 | 数值 |
|---|---|
| **月活用户总数** | **20 亿** |
| **每天观看的视频数** | **50 亿** |
| **使用 YouTube 的美国成年人比例** | **73%** |
| **创作者数量** | **5000 万** |
| **2019 全年广告收入** | **$151 亿**，**较 2018 年增长 36%** |
| **占移动互联网总流量的比例** | **37%** |
| **支持的语言** | **80 种** |

> [!note] 结论
> 从这些统计可知 **YouTube 是巨大的、全球化的，并且很赚钱**。

> [!warning] 注意区分"真实数据"与"设计规模"
> 上面的统计是**真实 YouTube 2020 年的数据**；而本次设计要支持的规模**只有 500 万 DAU**（见下）。**这是面试中刻意缩小的假设规模，不是真实 YouTube 的规模，不要混为一谈。**

#### Step 1 - 理解问题并界定设计范围（p221）

> [!note] 原书提醒
> 除了看视频，你在 YouTube 上还能做很多事：**评论、分享、点赞、存入播放列表、订阅频道**等。**在 45 或 60 分钟的面试里不可能设计所有东西**，因此**必须提问以缩小范围**。

**模拟对话（8 问）**：

| 候选人 | 面试官 |
|---|---|
| What features are important? | **Ability to upload a video and watch a video.** |
| What clients do we need to support? | **Mobile apps, web browsers, and smart TV.** |
| How many daily active users do we have? | **5 million** |
| What is the average daily time spent on the product? | **30 minutes** |
| Do we need to support international users? | **Yes, a large percentage of users are international users.** |
| What are the supported video resolutions? | **The system accepts most of the video resolutions and formats.** |
| Is encryption required? | **Yes** |
| Any file size requirement for videos? | 平台聚焦**中小型视频**，**最大允许视频体积 1GB** |
| Can we leverage some of the existing cloud infrastructures provided by Amazon, Google, or Microsoft? | That is a great question. **Building everything from scratch is unrealistic for most companies**——**建议复用一些现有的云服务** |

**本章聚焦的功能**：

- **Ability to upload videos fast**（快速上传）
- **Smooth video streaming**（流畅播放）
- **Ability to change video quality**（可切换画质）
- **Low infrastructure cost**（低基础设施成本）
- **High availability, scalability, and reliability requirements**
- **客户端支持：移动应用、Web 浏览器、智能电视**

**容量估算（p221）**：

| 项 | 假设 / 计算 | 结果 |
|---|---|---|
| DAU | — | **500 万** |
| 观看量 | — | **每人每天看 5 个视频** |
| 上传量 | — | **10% 的用户每天上传 1 个视频** |
| 平均视频大小 | — | **300 MB** |
| **每日存储需求** | 5 million × 10% × 300 MB | **150 TB/天** |

**CDN 成本估算（p222，本章最震撼的数字）**：

- **当云 CDN 提供视频时，你按从 CDN 传出的数据量付费**；
- **用 Amazon 的 CDN CloudFront 做成本估算**（图 14-2）[3]。假设 **100% 流量来自美国**。**每 GB 平均成本 $0.02**；
- **为简化，只计算视频流的成本**：

$$5{,}000{,}000 \times 5\ \text{videos} \times 0.3\ \text{GB} \times \$0.02 = \mathbf{\$150{,}000\ \text{每天}}$$

> [!warning] 核心结论
> "From the rough cost estimation, we know **serving videos from the CDN costs lots of money**. Even though cloud providers are willing to **lower the CDN costs significantly for big customers**, **the cost is still substantial**." —— 这也是本章深挖"成本优化"的动机。

#### Step 2 - 提出高层设计并取得认可（p223）

**为什么不自建一切？两个理由**：

1. **系统设计面试不是"从零构建一切"**。**在有限时间内，选择正确的技术把事情做对，比详细解释该技术如何工作更重要**。例如：**提到用 blob storage 存源视频就够了**；**详细讲 blob storage 的设计可能是 overkill（过度）**；
2. **构建可扩展的 blob storage 或 CDN 极其复杂且昂贵**。**即使是 Netflix 或 Facebook 这样的大公司也不自建一切**：**Netflix 复用 Amazon 的云服务** [4]，**Facebook 使用 Akamai 的 CDN** [5]。

**要复用的云服务：CDN 与 blob storage**。

**高层上系统包含三个组件（图 14-3）**：

| 组件 | 说明 |
|---|---|
| **Client** | 你可以在电脑、手机和智能电视上看 YouTube |
| **CDN** | **视频存在 CDN 中**。当你按播放，视频从 CDN 流式传输 |
| **API servers** | **除视频流之外的一切都走 API servers**。包括：**feed 推荐、生成视频上传 URL、更新元数据数据库与缓存、用户注册**等 |

面试官对**两条流**表现出兴趣：**Video uploading flow** 与 **Video streaming flow**。

##### 视频上传流（p223，图 14-4）

**组件清单**：

| 组件 | 说明 |
|---|---|
| **User** | 在电脑、手机或智能电视等设备上观看 YouTube |
| **Load balancer** | 把请求**均匀分发**到 API servers |
| **API servers** | **除视频流之外的所有用户请求都走 API servers** |
| **Metadata DB** | **视频元数据存于 Metadata DB**。**它被分片并复制**以满足性能与高可用需求 |
| **Metadata cache** | 为更好的性能，**视频元数据和用户对象被缓存** |
| **Original storage** | **一个 blob storage 系统，用于存储原始视频**。Wikipedia 对 blob storage 的引用：**"A Binary Large Object (BLOB) is a collection of binary data stored as a single entity in a database management system"** [6] |
| **Transcoding servers** | **视频转码也叫视频编码**，是**把一种视频格式转换为其他格式（MPEG、HLS 等）的过程**，为**不同设备与带宽能力**提供**最佳的视频流** |
| **Transcoded storage** | **存储转码后视频文件的 blob storage** |
| **CDN** | **视频被缓存在 CDN 中**。点击播放时，视频从 CDN 流式传输 |
| **Completion queue** | **一个消息队列，存储关于视频转码完成事件的信息** |
| **Completion handler** | **一组 worker，从 completion queue 拉取事件数据并更新 metadata cache 与数据库** |

**上传流被拆成两个并行运行的过程**：

- **a. 上传实际视频**
- **b. 更新视频元数据**（元数据包含**视频 URL、大小、分辨率、格式、用户信息**等）

**Flow a：上传实际视频（图 14-5，p226）**

```
1. 视频被上传到 original storage
2. Transcoding servers 从 original storage 取视频并开始转码
3. 转码完成后，并行执行以下两步：
   3a. 转码后的视频被送到 transcoded storage
   3b. 转码完成事件被排入 completion queue
   3a.1. 转码后的视频被分发到 CDN
   3b.1. Completion handler 包含一组持续从队列拉取事件数据的 worker
   3b.1.a. 和 3b.1.b.
        视频转码完成时，completion handler 更新 metadata database 和 cache
4. API servers 通知客户端：视频已成功上传并可用于流式播放
```

**Flow b：更新元数据（图 14-6）**

**当文件正被上传到 original storage 时，客户端并行地发一个请求更新视频元数据**。请求包含视频元数据，包括**文件名、大小、格式**等。**API servers 更新 metadata cache 和数据库**。

##### 视频播放流（p227）

**streaming 与 downloading 的区别**：

| | 含义 |
|---|---|
| **Downloading** | **整个视频被复制到你的设备** |
| **Streaming** | 你的设备**持续地**从远程源视频**接收视频流**。**客户端一次只加载一点点数据**，这样你可以**立即且连续地观看** |

**流媒体协议（streaming protocol）**：这是**控制视频流数据传输的标准化方式**。流行的协议：

| 协议 | 全称 |
|---|---|
| **MPEG–DASH** | MPEG = **"Moving Picture Experts Group"**；DASH = **"Dynamic Adaptive Streaming over HTTP"** |
| **Apple HLS** | **"HTTP Live Streaming"** |
| **Microsoft Smooth Streaming** | — |
| **Adobe HTTP Dynamic Streaming (HDS)** | — |

> [!note] 原书提醒
> "You do not need to fully understand or even remember those streaming protocol names as they are low-level details that require specific domain knowledge." —— **重要的是理解不同的流媒体协议支持不同的视频编码与播放播放器**，设计时必须**选择合适的协议以支撑用例**。

**视频直接从 CDN 流式传输**。**离你最近的边缘服务器会投递视频，因此延迟非常小**（图 14-7）。

#### Step 3 - 设计深挖（p229）

##### 视频转码 Video transcoding

录制视频时，设备（通常是手机或相机）会给视频文件一个特定格式。**若想让视频在其他设备上流畅播放，视频必须被编码成兼容的比特率与格式**。

> [!note] Bitrate 定义
> **Bitrate 是单位时间内处理的比特的速率**。**更高的比特率通常意味着更高的视频质量**。**高比特率流需要更强的处理能力和更快的网速**。

**视频转码为什么重要（4 条理由）**：

1. **原始视频消耗大量存储空间**。**一段以 60 帧/秒录制的一小时高清视频可能占用几百 GB**；
2. **许多设备和浏览器只支持某些类型的视频格式**，因此**出于兼容性考虑必须把视频编码成不同格式**；
3. **为保证用户在保持流畅播放的同时看到高质量视频**，**给高带宽用户投递更高分辨率、给低带宽用户投递更低分辨率**是个好主意；
4. **网络条件会变化，尤其在移动设备上**。为保证视频连续播放，**根据网络条件自动或手动切换画质**对流畅的用户体验至关重要。

**编码格式的两大部分**：

| 部分 | 说明 |
|---|---|
| **Container（容器）** | **像一个篮子，装着视频文件、音频和元数据**。**可以通过文件扩展名判断容器格式**，如 **`.avi`、`.mov`、`.mp4`** |
| **Codecs（编解码器）** | **压缩与解压缩算法，目的是在保持视频质量的同时减小视频体积**。**最常用的视频 codec：H.264、VP9、HEVC** |

##### DAG（有向无环图）模型（p229）

> [!note] 动机
> **转码一个视频计算昂贵且耗时**。此外，**不同内容创作者可能有不同的视频处理需求**：**有些要求视频上加水印，有些自己提供缩略图，有些上传高清视频而另一些不上传**。
> **为支持不同的视频处理流水线并保持高并行度，重要的是增加一层抽象，让客户端程序员定义要执行哪些任务**。
> 例如：**Facebook 的流视频引擎使用有向无环图（DAG）编程模型，把任务定义在多个阶段中，以便顺序或并行执行** [8]。**我们的设计采用类似的 DAG 模型以实现灵活性与并行性**（图 14-8）。

**图 14-8 中，原始视频被拆分为 video、audio 和 metadata。可对视频文件执行的任务包括**：

| 任务 | 说明 |
|---|---|
| **Inspection（检查）** | **确保视频质量良好且没有格式错误** |
| **Video encodings（视频编码）** | **把视频转换为支持不同分辨率、codec、比特率等**（图 14-9 是编码后文件的示例）|
| **Thumbnail（缩略图）** | **缩略图可以由用户上传，也可以由系统自动生成** |
| **Watermark（水印）** | **覆盖在视频之上的一张图片，包含该视频的识别信息** |

##### 视频转码架构（p231，图 14-10）

**六个主要组件**：**preprocessor、DAG scheduler、resource manager、task workers、temporary storage、encoded video（输出）**。

###### Preprocessor（预处理器，4 项职责，p232）

| # | 职责 |
|---|---|
| 1 | **Video splitting（视频切分）**：**视频流被切分或进一步切分成更小的 Group of Pictures（GOP）对齐单元**。**GOP 是按特定顺序排列的一组/一大块帧**。**每个 chunk 是一个可独立播放的单元，通常长度为几秒** |
| 2 | **一些老旧移动设备或浏览器可能不支持视频切分**。预处理器**为老客户端按 GOP 对齐切分视频** |
| 3 | **DAG generation**：**处理器根据客户端程序员编写的配置文件生成 DAG**。图 14-12 是一个**含 2 个节点和 1 条边**的简化 DAG 表示，它由下面两个配置文件生成（图 14-13）|
| 4 | **Cache data**：**预处理器是分段视频的缓存**。**为更好的可靠性，预处理器把 GOP 和元数据存入临时存储**。**若视频编码失败，系统可以用持久化的数据做重试** |

###### DAG scheduler（p233）

**DAG scheduler 把一个 DAG 图拆分成多个阶段的任务，并把它们放入 resource manager 的 task queue**（图 14-15）。

图 14-15 的例子：**原始视频被拆成三个阶段；Stage 1：video、audio、metadata**。**视频文件在 Stage 2 进一步拆成两个任务：video encoding 和 thumbnail**。**音频文件则在 Stage 2 需要 audio encoding 任务**。

###### Resource manager（p234，图 14-17）

**负责管理资源分配的效率**。**它包含 3 个队列和一个 task scheduler**：

| 部件 | 说明 |
|---|---|
| **Task queue** | **优先队列**，包含**待执行的任务** |
| **Worker queue** | **优先队列**，包含**worker 的利用率信息** |
| **Running queue** | 包含**当前正在运行的任务**以及**运行这些任务的 worker** 的信息 |
| **Task scheduler** | **挑选最优的 task/worker**，并**指示被选中的 task worker 执行该作业** |

**Resource manager 的工作流程（5 步）**：

```
1. Task scheduler 从 task queue 取优先级最高的任务
2. Task scheduler 从 worker queue 取最优的 task worker 来运行该任务
3. Task scheduler 指示被选中的 task worker 运行该任务
4. Task scheduler 把 task/worker 信息绑定并放入 running queue
5. 作业完成后，task scheduler 把它从 running queue 中移除
```

###### Task workers（p235）

**Task workers 运行在 DAG 中定义的任务**。**不同的 task worker 可以运行不同的任务**（图 14-19）。

###### Temporary storage（p235）

**这里使用了多种存储系统**。**存储系统的选择取决于数据类型、数据大小、访问频率、数据生命周期等因素**。例如：**metadata 被 worker 频繁访问且数据量通常很小，因此把 metadata 缓存在内存中是个好主意**；**对于视频或音频数据，我们把它放到 blob storage**。**一旦相应的视频处理完成，临时存储中的数据就被释放**。

###### Encoded video

**编码后的视频是编码流水线的最终输出**。输出示例：**`funny_720p.mp4`**。

##### 系统优化（p236）

###### 速度优化 ①：并行化视频上传

**把视频作为一个整体上传是低效的**。**我们可以按 GOP alignment 把视频切成更小的块**（图 14-22）。**这使得前一次上传失败时能快速断点续传**。**按 GOP 切分视频文件的工作可以由客户端实现以提升上传速度**（图 14-23）。

###### 速度优化 ②：把上传中心放在离用户近的地方

**另一种提升上传速度的方式是在全球建立多个上传中心**（图 14-24）。**美国人可以上传到北美上传中心，中国人可以上传到亚洲上传中心**。为实现这一点，**我们用 CDN 作为上传中心**。

###### 速度优化 ③：处处并行

**实现低延迟需要认真的努力**。另一个优化是**构建松耦合系统并启用高并行度**。

> [!note] 图 14-25 的问题
> 原设计"视频从 original storage 传到 CDN"的流程**显示输出依赖上一步的输入**。**这种依赖使并行变得困难**。

**解法：引入消息队列（图 14-26）**：

- **引入消息队列之前**：**编码模块必须等待下载模块的输出**；
- **引入消息队列之后**：**编码模块不再需要等待下载模块的输出**。**只要消息队列中有事件，编码模块就可以并行执行这些作业**。

###### 安全优化 ①：预签名上传 URL（pre-signed upload URL，p238）

**为确保只有授权用户能把视频上传到正确的位置，我们引入预签名 URL**（图 14-27）。

**更新后的上传流程（3 步）**：

```
1. 客户端向 API servers 发一个 HTTP 请求以获取 pre-signed URL，
   该 URL 授予对 URL 中所标识对象的访问权限。
   （"pre-signed URL" 这个术语用于向 Amazon S3 上传文件。
    其他云服务商可能用不同的名字。例如，Microsoft Azure blob storage
    支持同样的特性，但称之为 "Shared Access Signature" [10]）
2. API servers 返回一个 pre-signed URL
3. 客户端收到响应后，使用该 pre-signed URL 上传视频
```

###### 安全优化 ②：保护你的视频（p238）

**许多内容创作者不愿把视频发到网上，因为担心原创视频被盗**。为保护受版权保护的视频，可以采用以下**三种安全选项之一**：

| 选项 | 说明 |
|---|---|
| **DRM（数字版权管理）系统** | **三大 DRM 系统：Apple FairPlay、Google Widevine、Microsoft PlayReady** |
| **AES 加密** | **可以加密视频并配置授权策略**。**加密的视频在播放时被解密**。这确保**只有授权用户能观看加密视频** |
| **可视水印（Visual watermarking）** | **覆盖在视频之上的一张图片，包含该视频的识别信息**，可以是**公司 logo 或公司名称** |

###### 成本优化（Cost-saving optimization，p239）

> [!note] 前提观察
> **CDN 是我们系统的关键组件，它确保全球范围的快速视频投递。但从前面的估算我们知道 CDN 很贵，尤其当数据量大时。**
> **以往研究表明，YouTube 的视频流遵循长尾分布（long-tail distribution）** [11] [12]：**少数热门视频被频繁访问，而许多其他视频观看者很少或没有**。

**基于此观察，我们实施 4 项优化**：

| # | 优化 |
|---|---|
| 1 | **只把最热门的视频从 CDN 提供，其他视频从我们大容量的存储视频服务器提供**（图 14-28）|
| 2 | **对不那么热门的内容，可能不需要存储很多编码版本**。**短视频可以按需编码（encoded on-demand）** |
| 3 | **有些视频只在特定地区流行**。**没有必要把这些视频分发到其他地区** |
| 4 | **像 Netflix 一样自建 CDN，并与 ISP（互联网服务提供商）合作**。**自建 CDN 是个巨型项目，但对大型流媒体公司来说可能是合理的**。ISP 可以是 **Comcast、AT&T、Verizon** 或其他互联网提供商。**ISP 遍布全球且靠近用户**。**通过与 ISP 合作，可以改善观看体验并降低带宽费用** |

> [!tip] 原书提醒
> "All those optimizations are based on **content popularity, user access pattern, video size, etc**. **It is important to analyze historical viewing patterns before doing any optimization.**"

##### 错误处理 Error handling（p240）

**对大规模系统，系统错误不可避免**。要构建高容错系统，**必须优雅地处理错误并快速恢复**。存在**两类错误**：

| 类型 | 处理方式 | 例子 |
|---|---|---|
| **可恢复错误（Recoverable error）** | **一般思路是重试几次操作**。**若任务持续失败且系统认为不可恢复，则向客户端返回合适的错误码** | **视频分段转码失败** |
| **不可恢复错误（Non-recoverable error）** | **系统停止与该视频关联的运行中任务，并向客户端返回合适的错误码** | **格式错误的视频（malformed video format）** |

**各组件典型错误的处置手册（playbook，必背）**：

| 组件错误 | 处置 |
|---|---|
| **Upload error** | **重试几次** |
| **Split video error** | **若旧版本客户端无法按 GOP alignment 切分视频，则整个视频传给服务器，切分工作在服务端完成** |
| **Transcoding error** | **重试** |
| **Preprocessor error** | **重新生成 DAG 图** |
| **DAG scheduler error** | **重新调度一个任务** |
| **Resource manager queue down** | **使用副本（replica）** |
| **Task worker down** | **在新 worker 上重试该任务** |
| **API server down** | **API servers 是无状态的，请求会被导向另一台 API server** |
| **Metadata cache server down** | **数据被复制多份**。若一个节点挂了，**仍可访问其他节点取数据**；**可以起一台新的缓存服务器替换死掉的那台** |
| **Metadata DB server down（Master 挂）** | **提升（promote）其中一个 slave 作为新的 master** |
| **Metadata DB server down（Slave 挂）** | **可以用另一个 slave 做读**，并**起一台新数据库服务器替换死掉的那台** |

#### Step 4 - 收尾（p242）

| 额外话题 | 要点 |
|---|---|
| **扩展 API 层** | **因为 API servers 是无状态的，很容易水平扩展 API 层** |
| **扩展数据库** | 可以谈**数据库复制与分片** |
| **直播（Live streaming）** | 指**视频被实时录制并广播的过程**。虽然我们的系统**不是专门为直播设计的**，直播与非直播**有一些相似之处：都需要上传、编码和流式传输**。显著区别是：**① 直播有更高的延迟要求，可能需要不同的流媒体协议；② 直播对并行度的要求较低，因为小数据块已经是被实时处理的；③ 直播需要不同的错误处理集合——任何耗时过长的错误处理都是不可接受的** |
| **视频下架（Video takedowns）** | **侵犯版权、色情或其他违法行为的视频应被移除**。**有些可以在上传过程中被系统发现，有些则可能通过用户举报发现** |

> [!question] 自测：第 14 章
> 1. 2020 年 YouTube 的 7 项真实统计？为什么设计规模只有 500 万 DAU？
> 2. 8 个澄清问答？本章聚焦的 6 项？
> 3. 每日存储 150 TB 怎么算出来的？CDN 每天 $150,000 怎么算的（单价 $0.02/GB）？
> 4. 为什么不自建 blob storage / CDN（2 条理由 + Netflix/Akamai 的例子）？
> 5. 高层 3 个组件？上传流的 11 个组件？
> 6. 上传流 a 的 4 步（含 3a/3b 并行）？流 b 做什么？
> 7. streaming 与 downloading 的区别？4 种流媒体协议？
> 8. 为什么需要转码（4 条）？container 与 codec 的区别？常用 codec 有哪 3 个？
> 9. DAG 模型的动机与 4 类任务？转码架构 6 个组件？Resource manager 的 3 个队列 + 5 步流程？
> 10. 3 项速度优化？pre-signed URL 的 3 步流程与 Azure 的叫法？
> 11. 三种视频保护选项？三大 DRM 系统？
> 12. 长尾分布与 4 项成本优化？
> 13. 可恢复 vs 不可恢复错误？错误处理 playbook 10 条？
> 14. 收尾 4 个话题？直播与非直播的 3 点区别？

---

### 第15章 Design Google Drive（p244）

> [!abstract] 本章主线
> 近年来云存储服务（**Google Drive、Dropbox、Microsoft OneDrive、Apple iCloud**）非常流行。**Google Drive 是一个文件存储与同步服务**，帮你把文档、照片、视频和其他文件存在云里，**可以从任何电脑、智能手机和平板访问**，并**轻松地与朋友、家人和同事共享** [1]。
> 本章用了**不一样的叙述方式**：**不一开始就给高层架构图，而是从"全塞在一台服务器"开始，逐步扩容到支持百万用户**（借此复习全书前 14 章的重要主题）。
> 核心设计点：**分块（block）上传 + delta sync + 压缩 + 加密 → S3 → 强一致元数据 + 长轮询通知**。

#### Step 1 - 理解问题并界定设计范围（p246）

**模拟对话（6 问）**：

| 候选人 | 面试官 |
|---|---|
| What are the most important features? | **Upload and download files, file sync, and notifications.** |
| Is this a mobile app, a web app, or both? | **Both.** |
| What are the supported file formats? | **Any file type.** |
| Do files need to be encrypted? | **Yes, files in the storage must be encrypted.** |
| Is there a file size limit? | **Yes, files must be 10 GB or smaller.** |
| How many users does the product have? | **10M DAU.** |

**本章聚焦的功能（6 项）**：

1. **Add files**——最简单的添加方式是**拖放文件到 Google Drive**；
2. **Download files**；
3. **Sync files across multiple devices**——**当一个文件被加到一台设备上时，它会自动同步到其他设备**；
4. **See file revisions**（查看文件修订历史）；
5. **Share files** with your friends, family, and coworkers；
6. **Send a notification** when a file is edited, deleted, or shared with you。

> [!note] 明确不在范围内
> **Google doc 的编辑与协作**（允许**多人同时编辑同一个文档**）**超出设计范围**。

**非功能性需求（5 条，必背）**：

| 需求 | 说明 |
|---|---|
| **Reliability** | **对存储系统而言可靠性极其重要**。**数据丢失是不可接受的** |
| **Fast sync speed** | **如果文件同步耗时太久，用户会变得不耐烦并放弃产品** |
| **Bandwidth usage** | **如果产品占用大量不必要的网络带宽，用户会不满，尤其是在使用移动数据套餐时** |
| **Scalability** | 系统应能处理**高流量** |
| **High availability** | **当部分服务器离线、变慢或出现意外网络错误时，用户仍应能使用系统** |

**容量估算（p246）**：

| 项 | 计算 | 结果 |
|---|---|---|
| 注册用户 / DAU | — | **5000 万注册 / 1000 万 DAU** |
| 免费空间 | — | **每人 10 GB** |
| 上传行为 | — | **每人每天上传 2 个文件，平均文件大小 500 KB** |
| 读写比 | — | **1:1** |
| **总分配空间** | 50 million × 10 GB | **500 PB** |
| **上传 API 的 QPS** | 10 million × 2 uploads / 24 hours / 3600 seconds | **~240** |
| **峰值 QPS** | QPS × 2 | **480** |

#### Step 2 - 高层设计（从单服务器演进）（p248）

##### 单服务器起步

```
• 一个 web server 用于上传和下载文件
• 一个 database 记录元数据：用户数据、登录信息、文件信息等
• 一个 storage system 存储文件。我们分配 1TB 存储空间来存文件
```

**具体搭建**：花几小时搭一个 **Apache web server**、一个 **MySQL 数据库**，以及**一个叫 `drive/` 的目录作为存储上传文件的根目录**。

- 在 `drive/` 目录下有一串子目录，称为 **namespaces**；
- **每个 namespace 包含该用户所有上传的文件**；
- **服务器上的文件名与原始文件名保持一致**；
- **每个文件或文件夹可以通过把 namespace 与相对路径拼接来唯一标识**（图 15-3）。

##### APIs（3 个主要 API，p248）

**① 上传文件到 Google Drive**——支持两种上传类型：

| 类型 | 使用场景 |
|---|---|
| **Simple upload** | **文件较小时使用** |
| **Resumable upload** | **文件较大且有很高概率发生网络中断时使用** |

**Resumable upload API 示例（原样保留）**：

```
https://api.example.com/files/upload?uploadType=resumable
Params:
• uploadType=resumable
• data: Local file to be uploaded.
```

**Resumable upload 通过 3 步实现** [2]：

1. **发送初始请求以获取可续传的 URL**（resumable URL）；
2. **上传数据并监控上传状态**；
3. **若上传被中断，则恢复上传**。

**② 从 Google Drive 下载文件**：

```
Example API: https://api.example.com/files/download
Params:
• path: download file path.

Example params:
{
"path": "/recipes/soup/best_soup.txt"
}
```

**③ 获取文件修订历史**：

```
Example API: https://api.example.com/files/list_revisions
Params:
• path: The path to the file you want to get the revision history.
• limit: The maximum number of revisions to return.

Example params:
{
"path": "/recipes/soup/best_soup.txt",
"limit": 20
}
```

> [!note] 安全
> **所有 API 都需要用户认证并使用 HTTPS**。**SSL（Secure Sockets Layer）保护客户端与后端服务器之间的数据传输**。

##### 走出单服务器（p249）

随着文件越传越多，最终收到**空间已满告警**（图 15-4）：**只剩 10 MB 存储空间！** 这是紧急事件，因为**用户无法再上传文件**。

**第一个想到的方案是分片（shard）数据，存到多台存储服务器上**。图 15-5 展示了**基于 `user_id` 分片**的例子。

> [!note] 真实选型
> 你通宵搭建了数据库分片并密切监控，一切恢复正常。但你**仍担心存储服务器宕机导致的数据丢失**。请教后端大牛 Frank 后得知：**Netflix 和 Airbnb 等领先公司都用 Amazon S3 做存储**。
> 引原文：**"Amazon Simple Storage Service (Amazon S3) is an object storage service that offers industry-leading scalability, data availability, security, and performance"** [3]。

**Amazon S3 的关键特性**：

- **支持同区域（same-region）与跨区域（cross-region）复制**；
- **region（区域）是 AWS 拥有数据中心的地理区域**；
- 图 15-6：数据可以**在同区域复制（左）**也可以**跨区域复制（右）**；
- **冗余文件被存放在多个区域，以防数据丢失并确保可用性**；
- **bucket 就像文件系统里的一个文件夹**。

**进一步的改进（4 项，p250）**：

| 改进 | 说明 |
|---|---|
| **Load balancer** | **加一个负载均衡器分发网络流量**。它**确保流量均匀分布**，且**若某台 web server 挂了，它会重新分发流量** |
| **Web servers** | **加了负载均衡器之后，可以根据流量负载轻松增删更多 web server** |
| **Metadata database** | **把数据库移出服务器以避免单点故障**；同时**设置数据复制与分片**以满足可用性与可扩展性需求 |
| **File storage** | **用 Amazon S3 存文件**。为**确保可用性与持久性，文件在两个独立的地理区域被复制** |

应用上述改进后，**web server、metadata database 与 file storage 成功从单服务器解耦**（图 15-7）。

##### 同步冲突 Sync conflicts（p251）

对 Google Drive 这样的大型存储系统，**同步冲突时有发生**——**当两个用户同时修改同一个文件或文件夹时就会发生冲突**。

> [!note] 本章的冲突解决策略
> **先被处理的那个版本胜出（the first version that gets processed wins），后处理的那个版本收到冲突（receives a conflict）**。

**图 15-8 的例子**：user 1 和 user 2 同时尝试更新同一个文件，**但 user 1 的文件先被我们的系统处理**。**User 1 的更新操作通过，而 user 2 遇到同步冲突**。

**如何为 user 2 解决冲突？** **我们的系统呈现同一文件的两份副本：user 2 的本地副本，以及来自服务器的最新版本**（图 15-9）。**User 2 可以选择合并两个文件，或者用一个版本覆盖另一个**。

> [!note] 原书边界
> **当多个用户同时编辑同一个文档时，保持文档同步很有挑战**（详见参考文献 [4] [5]：*Differential Synchronization*）——超出本章范围。

##### 高层设计（图 15-10，p252）

| 组件 | 说明 |
|---|---|
| **User** | 通过**浏览器或移动应用**使用 |
| **Block servers** | **把 block 上传到云存储**。**块存储（block storage，也称 block-level storage）是一种在基于云的环境中存储数据文件的技术**。**一个文件可以被切成若干个 block，每个 block 有一个唯一的哈希值，存在我们的 metadata database 中**。**每个 block 被当作独立对象存储在我们的存储系统（S3）中**。**要重建一个文件，需按特定顺序把 block 拼接起来**。**关于 block 大小，我们以 Dropbox 为参考：它把 block 的最大尺寸设为 4MB** [6] |
| **Cloud storage** | **一个文件被切成更小的 block 后存在云存储中** |
| **Cold storage** | **冷存储是为存储非活跃数据而设计的计算机系统**，即**文件长时间不被访问** |
| **Load balancer** | 把请求**均匀分发**到 API servers |
| **API servers** | **负责除上传流之外的几乎所有事情**：**用户认证、管理用户资料、更新文件元数据**等 |
| **Metadata database** | **存储用户、文件、block、版本等的元数据**。**注意：文件存在云上，metadata database 只包含元数据** |
| **Metadata cache** | **部分元数据被缓存以加快取回** |
| **Notification service** | **一个发布/订阅（publisher/subscriber）系统**，**允许在某些事件发生时把数据从通知服务传输到客户端**。在我们的具体场景中：**当文件在其他地方被添加/编辑/删除时，通知服务通知相关客户端，以便它们拉取最新变更** |
| **Offline backup queue** | **若客户端离线且无法拉取最新文件变更，离线备份队列存储这些信息，以便客户端上线时变更能被同步** |

#### Step 3 - 设计深挖（p255）

深挖 7 项：**block servers / metadata database / upload flow / download flow / notification service / save storage space / failure handling**。

##### Block servers（p255）

> [!note] 动机
> **对于经常被更新的大文件，每次更新都发送整个文件会消耗大量带宽**。提出**两项优化**以最小化传输的网络流量：

| 优化 | 说明 |
|---|---|
| **Delta sync（增量同步）** | **当文件被修改时，只同步被修改的 block，而不是整个文件**（使用同步算法 [7] [8]，如 rsync）|
| **Compression（压缩）** | **对 block 做压缩可以显著减小数据大小**。**根据文件类型用不同的压缩算法压缩 block**：例如 **gzip 和 bzip2 用于压缩文本文件**；**压缩图片和视频需要不同的压缩算法** |

**Block servers 承担上传文件的重活**：**它们处理从客户端传来的文件——把文件切成 block、压缩每个 block、并加密它们**。**不是把整个文件上传到存储系统，而是只传输被修改的 block**。

**图 15-11：新增一个文件时的 block server 流程**：

```
1. 一个文件被切成更小的 block
2. 每个 block 用压缩算法压缩
3. 为确保安全，每个 block 在发送到云存储之前被加密
4. Block 被上传到云存储
```

**图 15-12 展示了 delta sync**：**只有被修改的 block 被传输到云存储**。高亮的 **"block 2" 和 "block 5"** 代表发生变化的 block。**使用 delta sync，只有这两个 block 被上传到云存储**。

> [!tip] 结论
> **Block servers 通过提供 delta sync 与压缩，让我们节省网络流量。**

##### 高一致性要求 High consistency requirement（p256）

> [!note] 本章立场
> **我们的系统默认要求强一致性**。**同一个文件在不同客户端上同时显示成不同的样子是不可接受的**。**系统需要为 metadata cache 和 database 层提供强一致性**。

**内存缓存默认采用最终一致性模型**，这意味着**不同副本可能持有不同的数据**。要实现强一致性，必须确保：

1. **缓存副本与主节点中的数据是一致的**；
2. **在数据库写入时使缓存失效（invalidate caches on database write），以确保缓存与数据库持有相同的值**。

> [!note] 数据库选型
> **在关系型数据库中实现强一致性很容易，因为它维持 ACID（Atomicity, Consistency, Isolation, Durability）属性** [9]。
> 然而，**NoSQL 数据库默认不支持 ACID 属性——ACID 属性必须以编程方式纳入同步逻辑中**。
> **在我们的设计中，我们选择关系型数据库，因为 ACID 是原生支持的**。

> [!warning] 与第 6 章的对比（易混淆）
> **第 6 章的键值存储推荐最终一致性（Dynamo / Cassandra）**；**本章的 Google Drive 明确要求强一致性，并为此选择关系型数据库**。二者的取舍不同，原因是业务不同：**聊天/信息流可以容忍短暂不一致，文件系统元数据不行**。

##### Metadata database（p256）

图 15-13 展示了数据库 schema 设计。**请注意这是一个高度简化的版本，只包含最重要的表和有意思的字段**：

| 表 | 说明 |
|---|---|
| **User** | 包含用户的基本信息，如**用户名、邮箱、头像**等 |
| **Device** | 存储设备信息。**`push_id` 用于发送和接收移动推送通知**。**注意一个用户可以有多台设备** |
| **Namespace** | **namespace 是用户的根目录** |
| **File** | 存储**与最新文件相关的一切** |
| **File_version** | 存储**文件的版本历史**。**已有行是只读的，以保证文件修订历史的完整性** |
| **Block** | 存储**与文件 block 相关的一切**。**任何版本的文件都可以通过按正确顺序拼接所有 block 来重建** |

##### Upload flow（上传流，图 15-14，p257）

**两个请求并行发出**：**添加文件元数据** 与 **把文件上传到云存储**。**两个请求都源自 client 1**。

**A. 添加文件元数据**：

```
1. Client 1 发送一个请求，添加新文件的元数据
2. 把新文件的元数据存入 metadata DB，并把文件上传状态置为 "pending"
3. 通知 notification service 正在添加一个新文件
4. Notification service 通知相关客户端（client 2）有一个文件正在被上传
```

**B. 把文件上传到云存储**：

```
2.1 Client 1 把文件内容上传到 block servers
2.2 Block servers 把文件切分成 block，压缩、加密这些 block，并上传到云存储
2.3 文件上传完成后，云存储触发 upload completion callback。该请求被发到 API servers
2.4 Metadata DB 中的文件状态变更为 "uploaded"
2.5 通知 notification service 文件状态已变为 "uploaded"
2.6 Notification service 通知相关客户端（client 2）文件已完全上传
```

> [!note] 原书说明
> **当一个文件被编辑时，流程类似，不再重复。**

##### Download flow（下载流，p258）

**下载流在文件在其他地方被添加或编辑时触发**。**客户端如何知道文件被其他客户端添加或编辑了？两种方式**：

| 情况 | 机制 |
|---|---|
| **Client A 在线时**文件被其他客户端修改 | **notification service 会通知 client A 某处发生了变更，因此它需要拉取最新数据** |
| **Client A 离线时**文件被其他客户端修改 | **数据会被保存到缓存中**。**当离线客户端重新上线时，它拉取最新的变更** |

**一旦客户端知道文件发生了变化，它先通过 API servers 请求元数据，然后下载 block 来重建文件**（图 15-15，9 步）：

```
1. Notification service 通知 client 2：某处的文件发生了变化
2. 一旦 client 2 知道有新更新可用，它就发请求获取元数据
3. API servers 调用 metadata DB 获取变更的元数据
4. 元数据返回给 API servers
5. Client 2 拿到元数据
6. 客户端收到元数据后，向 block servers 发请求下载 block
7. Block servers 先从云存储下载 block
8. 云存储把 block 返回给 block servers
9. Client 2 下载所有新的 block 以重建文件
```

##### Notification service（p259）

**为保持文件一致性，任何在本地执行的文件变更都需要被告知其他客户端，以减少冲突**。**Notification service 就是为此而建的**。

**两个可选方案**：

| 方案 | 说明 |
|---|---|
| **Long polling** | **Dropbox 使用长轮询** [10] |
| **WebSocket** | **在客户端与服务器之间提供一条持久连接**，**通信是双向的** |

> [!note] 本章选型：Long polling（两个理由，必背）
> 1. **通知服务的通信不是双向的**。**服务器把文件变更信息发给客户端，反之则不然**；
> 2. **WebSocket 适合实时双向通信，比如聊天应用**。**对 Google Drive 而言，通知发送并不频繁，也没有数据突发**。

**Long polling 的工作方式**：

- **每个客户端与通知服务建立一条长轮询连接**；
- **若检测到文件变更，客户端会关闭这条长轮询连接**；
- **关闭连接意味着客户端必须连接到 metadata server 以下载最新变更**；
- **在收到响应或连接超时后，客户端立即发送一个新请求以保持连接打开**。

##### 节省存储空间 Save storage space（p260）

**为支持文件版本历史并确保可靠性，同一文件的多个版本被存储在多个数据中心**。**频繁备份所有文件修订会迅速填满存储空间**。提出**三项技术**以降低存储成本：

| 技术 | 说明 |
|---|---|
| **1. 去重数据块（De-duplicate data blocks）** | **在账户级别消除冗余 block 是节省空间的简单办法**。**两个 block 若哈希值相同则它们是相同的** |
| **2. 采用智能的数据备份策略** | 见下两条子策略 |
| **3. 把不常使用的数据移到冷存储** | **冷数据是数月或数年未被活跃访问的数据**。**Amazon S3 Glacier [11] 这类冷存储比 S3 便宜得多** |

**智能备份策略的两条子策略**：

| 子策略 | 说明 |
|---|---|
| **设置上限（Set a limit）** | **可以为要存储的版本数设一个上限**。**达到上限时，最旧的版本会被新版本替换** |
| **只保留有价值的版本（Keep valuable versions only）** | **有些文件可能被频繁编辑**。例如：**为一个被大量修改的文档保存每一个编辑版本，可能意味着该文件在短时间内被保存超过 1000 次**。为避免不必要的副本，**可以限制保存的版本数量**。**我们给近期的版本更大的权重**。**通过实验找出要保存的最优版本数是很有帮助的** |

##### 故障处理 Failure Handling（p260）

**面试官可能想听你如何处理以下系统故障（8 类，必背）**：

| 故障 | 处置 |
|---|---|
| **Load balancer failure** | **若某个负载均衡器失效，备用（secondary）会变为 active 并接管流量**。**负载均衡器之间通常用心跳（heartbeat，一种在负载均衡器之间周期性发送的信号）互相监控**。**若某个负载均衡器有一段时间没有发送心跳，就被认为失效** |
| **Block server failure** | **若某台 block server 失效，其他服务器接管未完成或待处理（pending）的作业** |
| **Cloud storage failure** | **S3 bucket 在不同区域被复制多份**。**若某个区域中文件不可用，可以从其他区域获取** |
| **API server failure** | **这是一个无状态服务**。**若某台 API server 失效，流量会被负载均衡器重定向到其他 API server** |
| **Metadata cache failure** | **Metadata cache 服务器被复制多份**。**若一个节点挂了，仍可访问其他节点取数据**。**我们会起一台新的缓存服务器来替换失效的那台** |
| **Metadata DB failure（Master 挂）** | **提升其中一个 slave 作为新的 master，并起一个新的 slave 节点** |
| **Metadata DB failure（Slave 挂）** | **可以用另一个 slave 做读操作，并起另一台数据库服务器来替换失效的那台** |
| **Notification service failure** | **每个在线用户都与通知服务器保持一条长轮询连接**，因此**每台通知服务器连接着很多用户**。**根据 Dropbox 在 2012 年的分享 [6]，每台机器上有超过 100 万个连接处于打开状态**。**若一台服务器挂了，所有长轮询连接都会丢失，客户端必须重连到另一台服务器**。**尽管一台服务器可以保持很多打开的连接，但它无法一次性重连所有丢失的连接——与所有丢失的客户端重连是一个相对缓慢的过程** |
| **Offline backup queue failure** | **队列被复制多份**。**若一个队列失效，该队列的消费者可能需要重新订阅备份队列** |

> [!note] 必记数字
> **Dropbox 2012 年的数据：每台通知服务器超过 100 万个打开的连接**（论证"通知服务器宕机重连很慢"的关键数字）。

#### Step 4 - 收尾（p262）

本章提出了支持 Google Drive 的系统设计。**强一致性、低网络带宽与快速同步的结合使这个设计很有意思**。我们的设计包含**两条流：管理文件元数据 与 文件同步**。**Notification service 是系统的另一个重要组件，它用长轮询让客户端与文件变更保持同步**。

**可以讨论的其他设计选择**：

> [!tip] 备选方案：客户端直传云存储（不经 block servers）
> **优点**：**文件上传更快**，因为**文件只需要被传输到云存储一次**。**在我们的设计中，文件先被传到 block servers，再传到云存储**。
> **缺点（2 条）**：
> 1. **同样的分块、压缩与加密逻辑必须在不同平台（iOS、Android、Web）上各实现一遍**。**这容易出错，且需要大量工程投入**。而在我们的设计中，**所有逻辑都实现在一个集中式的地方：block servers**；
> 2. **由于客户端很容易被破解或操纵，在客户端实现加密逻辑并不理想**。

**另一个有意思的演进**：**把在线/离线逻辑移到一个独立的服务中，我们称之为 presence service**。**通过把 presence service 从 notification servers 中移出，在线/离线功能就可以很容易地被其他服务集成**。

> [!question] 自测：第 15 章
> 1. 6 个澄清问答？本章聚焦的 6 个功能？不包括什么？
> 2. 5 条非功能需求？估算：总空间 500 PB、上传 QPS 240、峰值 480 怎么算？
> 3. 单服务器起步的三件套？namespace 与相对路径如何唯一标识文件？
> 4. 3 个 API？simple upload vs resumable upload？resumable 的 3 步？
> 5. 空间满之后的演进：按什么分片？为什么选 S3（原话）？S3 的 same-region / cross-region 复制？bucket 是什么？
> 6. 4 项改进（LB / web servers / metadata DB / file storage）？
> 7. 同步冲突的策略？user 2 怎么解决？
> 8. 高层设计 10 个组件？block 最大多少 MB（参考哪家）？cold storage 是什么？
> 9. Block server 的两项优化？新增文件的 4 步？delta sync 图示含义？
> 10. 为什么要求强一致性？缓存副本怎么保证一致？为什么选关系型数据库（ACID）？与第 6 章 KV 存储的取舍对比？
> 11. 6 张表分别存什么？File_version 的行为什么只读？
> 12. 上传流的两条并行路径各几步？下载流 9 步？
> 13. 通知服务为什么选长轮询而不是 WebSocket（2 条理由）？长轮询怎么工作？
> 14. 节省存储的 3 项技术？智能备份的 2 条子策略？
> 15. 8 类故障的处置？Dropbox 每台机器多少连接？
> 16. 客户端直传云存储的优缺点？presence service 是什么？

---

## 第四部分：进阶与收尾（第 16 章 + 后记）

### 第16章 The Learning Continues（p264）

> [!abstract] 本章主线
> **设计好的系统需要多年的知识积累**。**一条捷径是深入真实世界的系统架构**。下面是一份有用的阅读材料集合。
> **强烈建议你同时关注"共通的原则"与"底层的技术"。**研究每一项技术并理解它解决什么问题，是**夯实知识基础、打磨设计流程**的好方法。

#### 真实世界系统 Real-world systems（p265）

以下材料可帮你理解**不同公司背后真实系统架构的通用设计思想**（原书按公司分组罗列）：

**Facebook**：

| 主题 | 材料 |
|---|---|
| Timeline 与反规范化 | Facebook Timeline: Brought To You By The Power Of Denormalization |
| 整体规模 | Scale at Facebook |
| Timeline 构建 | Building Timeline: Scaling up to hold your life story |
| 聊天（Erlang） | Erlang at Facebook (Facebook chat) |
| 聊天 | Facebook Chat |
| 照片存储 | Finding a needle in Haystack: Facebook's photo storage |
| Multifeed | Serving Facebook Multifeed: Efficiency, performance gains through redesign |
| 缓存 | Scaling Memcache at Facebook |
| 社交图数据存储 | TAO: Facebook's Distributed Data Store for the Social Graph |

**Amazon**：Amazon Architecture、**Dynamo: Amazon's Highly Available Key-value Store**

**Netflix**：A 360 Degree View Of The Entire Netflix Stack、It's All A/Bout Testing（实验平台）、Netflix Recommendations: Beyond the 5 stars（Part 1 / Part 2）

**Google**：Google Architecture、**The Google File System**、**Differential Synchronization（Google Docs）**

**YouTube**：YouTube Architecture、Seattle Conference on Scalability: YouTube Scalability

**其他大厂与产品**：

- **Bigtable: A Distributed Storage System for Structured Data**
- **Instagram Architecture: 14 Million Users, Terabytes Of Photos, 100s Of Instances, Dozens Of Technologies**
- **The Architecture Twitter Uses To Deal With 150M Active Users**
- **Scaling Twitter: Making Twitter 10000 Percent Faster**
- **Announcing Snowflake**（"Snowflake is a network service for generating unique ID numbers at high scale with some simple guarantees"）
- **Timelines at Scale**
- **How Uber Scales Their Real-Time Market Platform**
- **Scaling Pinterest / Pinterest Architecture Update**（p265-266）
- **A Brief History of Scaling LinkedIn**
- **Flickr Architecture**
- **How We've Scaled Dropbox**
- **The WhatsApp Architecture Facebook Bought For $19 Billion**

> [!tip] 复习建议
> 这份清单本身就是一张"面试知识地图"——第 5/6/7/11/12/14/15 章的设计几乎都能在这里找到对应的真实案例（Dynamo→一致性哈希与 KV 存储、Snowflake→**分布式ID**、Dropbox→Google Drive、Haystack→对象存储、TAO→社交图、Scaling Memcache→缓存一致性）。

#### 公司工程博客 Company engineering blogs（p267）

> [!note] 原书建议
> **如果你要去某公司面试，读他们的工程博客、熟悉那里采用和实现的技术与系统是个好主意**。此外，**工程博客提供关于某些领域的宝贵洞察**。**定期阅读它们能帮我们成为更好的工程师**。

原书列出的工程博客清单（**按字母序，原样保留**）：

| 公司 | 博客 |
|---|---|
| Airbnb | https://medium.com/airbnb-engineering |
| Amazon | https://developer.amazon.com/blogs |
| Asana | https://blog.asana.com/category/eng |
| Atlassian | https://developer.atlassian.com/blog |
| Bittorrent | http://engineering.bittorrent.com |
| Cloudera | https://blog.cloudera.com |
| Docker | https://blog.docker.com |
| Dropbox | https://blogs.dropbox.com/tech |
| eBay | http://www.ebaytechblog.com |
| Facebook | https://code.facebook.com/posts |
| GitHub | https://githubengineering.com |
| Google | https://developers.googleblog.com |
| Groupon | https://engineering.groupon.com |
| Highscalability | http://highscalability.com |
| Instacart | https://tech.instacart.com |
| Instagram | https://engineering.instagram.com |
| Linkedin | https://engineering.linkedin.com/blog |
| Mixpanel | https://mixpanel.com/blog |
| Netflix | https://medium.com/netflix-techblog |
| Nextdoor | https://engblog.nextdoor.com |
| PayPal | https://www.paypal-engineering.com |
| Pinterest | https://engineering.pinterest.com |
| Quora | https://engineering.quora.com |
| Reddit | https://redditblog.com |
| Salesforce | https://developer.salesforce.com/blogs/engineering |
| Shopify | https://engineering.shopify.com |
| Slack | https://slack.engineering |
| Soundcloud | https://developers.soundcloud.com/blog |
| Spotify | https://labs.spotify.com |
| Stripe | https://stripe.com/blog/engineering |
| System design primer | https://github.com/donnemartin/system-design-primer |
| Twitter | https://blog.twitter.com/engineering/en_us.html |
| Thumbtack | https://www.thumbtack.com/engineering |
| Uber | http://eng.uber.com |
| Yahoo | https://yahooeng.tumblr.com |
| Yelp | https://engineeringblog.yelp.com |
| Zoom | https://medium.com/zoom-developer-blog |

### 后记 AFTERWORD（p269）

> [!note] 原书结语要点
> - **恭喜你走到这本面试指南的末尾**，你已经积累了设计系统所需的技能与知识。**不是每个人都有自律去学你所学到的东西**。
> - **拿到理想的工作是一段漫长的旅程，需要大量时间与精力。熟能生巧（Practice makes perfect）。**
> - 若发现书中任何错误，欢迎发邮件至 `systemdesigninsider@gmail.com` 以便在下个版本更正。

> [!question] 自测：第 16 章
> 1. 本章给出的学习捷径是什么？为什么关注"共通原则 + 底层技术"两者？
> 2. 能说出与第 5/6/7/11/14/15 章分别对应的真实系统材料吗？
> 3. 为什么面试前要读目标公司的工程博客？

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. **第 1 章**：从单服务器到百万用户的演进链条，12 个组件各解决什么问题？最后 8 条扩容清单是什么？
> 2. **第 1 章**：SQL vs NoSQL 的选型表？选 NoSQL 的 4 个信号？主从复制中 master 挂了怎么切换，为什么生产上很复杂？缓存的 5 个考量？CDN 工作流 6 步？分片的 3 大挑战（resharding / celebrity / join）？
> 3. **第 2 章**：Twitter 估算全流程——DAU 1.5 亿、QPS ~3500、峰值 ~7000、媒体 30 TB/天、5 年 ~55 PB；原书只算了媒体，文本部分没算（你会补吗）？估算的 4 条 tips？
> 4. **第 3 章**：四步法每步做什么、45 分钟内怎么分配时间？Jimmy 的教训？Step 1 的 4 类问题？Step 4 为什么不能说"设计已完美"？Dos 与 Don'ts 各 8 条？
> 5. **第 4 章**：5 种[[限流]]算法的原理、参数、pros/cons？固定窗口的边界翻倍问题？滑动窗口计数的公式与 Cloudflare 的 0.003%？Redis 的 INCR/EXPIRE？竞态条件 3→4 还是 5？为什么不用锁、不用 sticky session？
> 6. **第 5 章**：取模法的问题？**一致性哈希**的环、顺时针查服务器 / 逆时针找受影响范围？基础方案的 2 个问题？虚拟节点 100 个→10%、200 个→5% 标准差？5 个真实应用系统？
> 7. **第 6 章**：**CAP** 三定义 + CP/AP/CA（为什么 CA 不存在）？N/W/R 定义与 `W+R>N` 的强一致条件？W=1 的真正含义？三种一致性模型？vector clock 的祖先/兄弟判定？gossip 5 步？sloppy quorum + hinted handoff？Merkle 树 4 步 + 1000 keys/bucket？写路径 3 步 / 读路径 5 步？
> 8. **第 7 章**：**分布式ID** 四个方案的 pros/cons？Snowflake 64 位的 5 段与位数？$2^{41}-1$ 毫秒 ≈ 69 年？每毫秒 4096 个 ID？
> 9. **第 8 章**：1160 写 QPS / 11,600 读 QPS / 3650 亿条 / 7 位 hashValue（$62^7\approx3.5$ 万亿）？301 vs 302？hash+冲突解决 vs base 62？缩短流程 6 步 / 重定向流程 5 步？
> 10. **第 9 章**：好爬虫的 4 大特性？400 QPS / 500 TB 月 / 30 PB 五年？11 个组件？11 步工作流？URL frontier 的礼貌性 5 部件 + 优先级 3 部件？robots.txt？DNS 10-200ms？蜘蛛陷阱？
> 11. **第 10 章**：三种通知渠道与各自第三方服务？初始设计 3 个问题 → 改进 3 项？发送 6 步？为什么不能 exactly-once？去重逻辑？通知设置 3 字段？appKey/appSecret？
> 12. **第 11 章**：fanout on write vs fanout on read 的 pros/cons？本书的混合方案？hotkey problem？fanout 服务 5 步？为什么只存 ID？缓存 5 层？
> 13. **第 12 章**：polling / long polling / WebSocket 的差异？Long polling 的 3 个缺点？100 万并发 × 10K = 10GB 但为什么仍不能单服务器？为什么选 KV 存储（4 条理由）？1v1 消息流 6 步？`cur_max_message_id`？心跳 5 秒/30 秒？pub/sub 状态扇出与 10 万人群的瓶颈？
> 14. **第 13 章**：24,000 QPS / 峰值 48,000 / 0.4 GB 每日新增？100 ms 上限？Trie 三步与复杂度？两项优化如何把复杂度降到 O(1)？trie 每周重建 vs 实时？按首字母分片为什么不均、shard map manager 怎么解？
> 15. **第 14 章**：150 TB/天存储、CDN $150,000/天怎么算？上传流 a/b 两条并行过程？转码为什么重要（4 条）？DAG 模型与转码架构 6 组件？3 项速度优化 + pre-signed URL + 3 种视频保护？长尾分布与 4 项成本优化？错误处理 playbook？
> 16. **第 15 章**：500 PB / 240 QPS / 480 峰值？block 4MB（Dropbox）？delta sync + 压缩？为什么要求强一致并选关系型数据库（ACID）？6 张表？上传流两条并行路径、下载流 9 步？为什么通知用长轮询不用 WebSocket？节省存储 3 项技术？8 类故障处置？
> 17. **横向串联一**：哪几章用了 **一致性哈希**？分别解决什么问题（缓存节点 / 数据分区 / 下载器负载 / 缓解 hotkey）？
> 18. **横向串联二**：哪几章用 [[消息队列]]？各自解耦了什么（削峰 / 异步转码 / fanout / 通知 / 爬虫 frontier）？
> 19. **横向串联三**：全书的"估算"共出现几次？把 QPS、峰值 QPS、存储量、带宽/成本 四列拉成一张表，能默算出来吗？
> 20. **横向串联四**：全书的"故障处理"共出现几次？把 LB / API server / cache / DB master / DB slave / 队列 / 第三方服务 的处置方式拉成一张对照表，能在面试官追问时脱口而出吗？

## 相关笔记

- **一致性哈希**
- **CAP**
- [[限流]]
- **CDN**
- [[消息队列]]
- **分布式ID**
- **分库分表**
- **DNS**
- [[负载均衡]]
- **数据库主从复制**
- **缓存穿透与缓存一致性**
- **WebSocket**
- **Trie**
- **系统设计面试四步法**
