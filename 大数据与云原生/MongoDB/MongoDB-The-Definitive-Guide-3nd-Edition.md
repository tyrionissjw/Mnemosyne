---
title: MongoDB: The Definitive Guide, 3rd Edition
source: "9d50dc72742a0a88.txt"
author: "Shannon Bradshaw, Eoin Brazil, Kristina Chodorow"
tags:
  - 大数据与云原生/MongoDB
  - 数据库/文档数据库
  - NoSQL
  - 聚合框架
  - 副本集
  - 分片集群
  - 复习笔记
date: 2026-09-25
type: review-note
pages: 514
status: 精读完成（全书 24 章 + 附录 A/B）
rating: 核心必复习
source_chars: 948098
---

# MongoDB: The Definitive Guide, 3rd Edition（第 3 版）

> [!abstract] 全书主线
> 六个部分一条递进路线：**用** MongoDB（Part I：文档模型 / CRUD / 查询）→ **设计**应用（Part II：**索引** / 特殊索引与集合 / **聚合框架** / [[事务]] / schema 设计）→ **扩容**（Part III **副本集**、Part IV **分片**）→ **运维**（Part V 应用管理、Part VI 服务器管理）。
> 贯穿全书的三条暗线：
> 1. **文档模型**（**文档模型**）：MongoDB 不是"表 + 行"，而是"文档 + 集合"，嵌套、数组、动态 schema 决定了所有后续设计取舍。
> 2. **索引即查询设计**：`explain("executionStats")` 是全书出现频率最高的"裁判"，`nReturned / totalKeysExamined / totalDocsExamined` 三个数字决定一切。
> 3. **可伸缩 + 持久化的权衡 Param 三件套**：`writeConcern`（`w` / `j` / `wtimeout`）与 `readConcern`（`local` / `majority` / `linearizable` / `snapshot`）贯穿副本集、[[事务]]、**变更流**。
> 版本背景：本书对应 **MongoDB 4.0 / 4.2 时代**（多文档 [[事务]] 于 4.0 引入、4.2 支持分布式事务与 **变更流**），默认存储引擎为 **WiredTiger**。

> [!tip] 本笔记的页码说明
> 语料中 `<<<PAGE n>>>` 是 **PDF 物理页码**，与书页印刷页码存在固定偏移（正文第一章对 PDF p25）。
> 本笔记标题里的 `（pXX）` 一律是 **PDF 页码**，方便回查语料。

---

## 目录概览（TOC 全展开）

> [!info] 原书结构与本笔记覆盖情况
> 下表节号来自原书 TOC（目录页 PDF p7-p16）。**全书 24 章 + 附录 A/B 已全部精读完成（语料第 1–21420 行），末端进度锚点已移除。**

| 部分 | 章 | 标题 | PDF 起始行 |
|---|---|---|---|
| Part I | 1 | Introduction | 646（p25） |
| Part I | 2 | Getting Started | 762（p29） |
| Part I | 3 | Creating, Updating, and Deleting Documents | 1698（p51） |
| Part I | 4 | Querying | 2768（p75） |
| Part II | 5 | Indexes | 3555（p97） |
| Part II | 6 | Special Index and Collection Types | 6389（p155） |
| Part II | 7 | Introduction to the Aggregation Framework | 7435（p183） |
| Part II | 8 | Transactions | 9293（p221） |
| Part II | 9 | Application Design | 9606（p229） |
| Part III | 10 | Setting Up a Replica Set | — |
| Part III | 11 | Components of a Replica Set | — |
| Part III | 12 | Connecting to a Replica Set from Your Application | — |
| Part III | 13 | Administration | — |
| Part IV | 14 | Introduction to Sharding | — |
| Part IV | 15 | Configuring Sharding | — |
| Part IV | 16 | Choosing a Shard Key | — |
| Part IV | 17 | Sharding Administration | — |
| Part V | 18 | Seeing What Your Application Is Doing | — |
| Part V | 19 | An Introduction to MongoDB Security | — |
| Part V | 20 | Durability | — |
| Part VI | 21 | Setting Up MongoDB in Production | — |
| Part VI | 22 | Monitoring MongoDB | — |
| Part VI | 23 | Making Backups | — |
| Part VI | 24 | Deploying MongoDB | — |
| 附录 | A | Installing MongoDB | — |
| 附录 | B | MongoDB Internals | — |

**六个 Part 的一句话职责**

| Part | 名称 | 回答的问题 |
|---|---|---|
| I | Introduction to MongoDB | MongoDB 是什么、怎么用 shell 写第一个文档 |
| II | Designing Your Application | 怎么让它**快**（索引/聚合）且**结构合理**（schema） |
| III | Replication | 怎么让它**不丢数据、能故障切换**（**副本集**） |
| IV | Sharding | 怎么让它**装得下、写得散**（**分片**） |
| V | Application Administration | 怎么**看懂它在干什么**、怎么给它上锁、怎么保证持久性 |
| VI | Server Administration | 怎么**部署、监控、备份、调系统参数** |

---

## Part I. Introduction to MongoDB（p23）

> [!abstract] Part I 主线
> 三章铺好地基：**第 1 章讲"为什么是 MongoDB"**（文档模型 + 横向扩展的设计动机）→ **第 2 章讲"核心词汇与上手"**（**文档模型**、集合、database、ObjectId、shell、数据类型）→ **第 3、4 章讲"怎么用"**（写入 + 查询）。
> 一句话记住 Part I：**MongoDB 用"文档"换掉了"行"，换来的是既能表达层次结构、又容易被拆到多台机器上的数据模型。**

---

### 第 1 章 Introduction（p25）

> [!tip] 本章定位
> 全书的"设计动机"章，没有一行代码。它回答一个问题：**为什么放弃关系模型？**
> 答案就是本章五个小节的标题顺序：**易用 → 能扩展 → 功能丰富 → 还不慢 → 以上取舍背后的哲学**。
> 复习时把这五节当成"MongoDB 的设计约束清单"来背，后面每一章的技术细节都能在上面找到出处。

> [!abstract] 第 1 章一句话
> MongoDB 是一个**面向文档（document-oriented）的通用数据库**，兼具关系库的大部分能力与横向扩展能力；放弃关系模型的**首要理由是为了更容易 scale out**，副产品是更灵活的开发体验。

#### 1.1 Ease of Use（p25）

| 要点 | 具体内容 |
|---|---|
| 核心定义 | MongoDB 是 **document-oriented database**，不是关系型健database |
| **离开关系模型的首要动机** | 让 **scaling out 更容易**（这是首要原因，其余都是附带收益） |
| 行的替代 | 用"**document（文档）**"替代"row（行）"，是更灵活的模型 |
| 关键能力 | **允许内嵌文档（embedded documents）和数组**，因此**单条记录**就能表达复杂的层次关系 |
| 为什么贴合开发者 | 这种表达方式天然契合**现代面向对象语言**里人们对数据的思考方式 |
| 无固定 schema | 文档的 key 和 value **没有固定的类型或大小** |
| 带来的收益 | ① 按需增删字段更容易 → **开发更快、迭代更快**；② **更容易试错**，可以尝试几十种数据模型后再挑最好的那个 |

> [!note] 核心考点
> "单条记录表达复杂层次关系"——**这是文档模型区别于关系模型最本质的一条**，也是后面第 9 章 schema 设计（嵌入 vs 引用）的根源。

#### 1.2 Designed to Scale（p26）

**背景**：应用数据集规模增长极快；带宽提升 + 存储便宜，使得**即使是小应用**要存的数据量也超出了许多传统 database 的设计上限。**1 TB 数据过去闻所未闻，如今司空见惯。**

**两条扩容路线（必背对比表）**：

| 维度 | **Scale up（纵向扩展）** | **Scale out（横向扩展）** |
|---|---|---|
| 做法 | 换**更大的机器** | 把数据 **partition（分区）** 到更多机器上 |
| 优点 | **阻力最小**（path of least resistance） | **更便宜、更可伸缩** |
| 缺点 | 大型机**非常昂贵**；且最终会遇到**物理上限**——再多的钱也买不到更强的机器 | **运维难度高**：照顾 1000 台机器远比照顾 1 台难 |

**MongoDB 的选择**：**designed to scale out**。

- **文档模型**让"把数据拆分到多台服务器"变得更容易。
- MongoDB **自动处理**集群内的 **数据均衡与负载均衡**：自动重新分布文档、把读写路由到正确的机器。
- **拓扑对应用透明**：应用连过去时，**并不知道对面是单节点还是集群**，也无需关心。因此开发者可以专注写业务，不必写扩缩容逻辑。
- 推论：**当部署拓扑需要改变以支撑更大负载时，应用逻辑可以保持不变。**

> [!info] 建议复习原书图表：第 26 页 - 图 1-1（Scaling out MongoDB using sharding across multiple servers）
> 一句话概括：多台服务器各自持有数据的一个分片，前面有统一的路由层对应用隐藏拓扑。
> 核心结论：**"sharding + 对应用透明的路由"是 MongoDB 实现横向扩展的两块基石**——应用不该知道数据在哪台机器上。

#### 1.3 Rich with Features…（p27）

MongoDB 是 **general-purpose database**，除 CRUD 外还提供 DBMS 该有的大部分能力，另有若干独有能力：

| 特性 | 说明 |
|---|---|
| **Indexing（**索引**）** | 支持**通用二级索引（generic secondary indexes）**；提供 **unique / compound / geospatial / full-text** 索引能力；**支持嵌套文档与数组上的二级索引**，让开发者能按最适合应用的方式建模 |
| **Aggregation（**聚合框架**）** | 基于 **data processing pipelines（数据处理管道）** 概念的聚合框架；通过**一系列相对简单的 stage 在服务端处理数据**，从而构建复杂分析引擎，并**充分利用数据库侧的优化** |
| **Special collection and index types** | **TTL（time-to-live）集合**：给应当过期的数据用，如 session；**capped（固定大小）集合**：装最近数据，如日志；**partial index（部分索引）**：只索引匹配 filter 条件的文档，**提升效率并减少存储空间** |
| **File storage** | 提供易用的协议存储**大文件及其元数据**（即 GridFS，详见第 6 章） |

> [!warning] 易错点：关系库里"理所当然"的东西，MongoDB 是刻意没有的
> **复杂 join 在 MongoDB 中不存在**。
> - MongoDB 只在很有限的程度上支持 join：通过 **3.2 引入的 `$lookup`** 聚合操作符。
> - **3.6 起**支持**多 join 条件**以及**不相关子查询（unrelated subqueries）** 的更复杂 join。
> - **原因不是做不到，而是架构取舍**：join 在**分布式系统中很难高效提供**。MongoDB 对 join 的处理方式正是为了换取更大的可扩展性。

#### 1.4 …Without Sacrificing Speed（p28）

**Performance 是 MongoDB 的驱动目标之一，并塑造了它的大量设计。**

| 提速手段 | 具体机制 |
|---|---|
| 并发 | **WiredTiger** 存储引擎使用 **opportunistic locking（乐观/机会锁）** 最大化并发与吞吐 |
| 缓存 | **尽可能多地使用 RAM 作为自己的 cache** |
| 索引选择 | **自动**尝试为查询选择**正确的 索引** |

**另一面——有意的功能让渡**：

- MongoDB 虽然吸收了关系系统的很多特性，但**并不打算做关系库做的每件事**。
- 对某些功能，**数据库服务器会把处理和逻辑 offload（卸载）到客户端**，由 **driver** 或 **用户的应用程序代码**承担。
- **保持这种精简设计（streamlined design）正是 MongoDB 能达到高性能的原因之一。**

> [!note] 记忆锚点
> "速度"不是靠堆功能得的，而是靠**两件事**：① WiredTiger 的乐观锁 + 大缓存；② **敢于不做**（复杂 join、部分逻辑交给客户端）。

#### 1.5 The Philosophy（p28）

- 全书会不断标注**某个决策背后的推理或动机**，以此传递 MongoDB 的哲学。
- **对 MongoDB 项目最好的总结 = 它最主要的关注点**：创造一个 **scalable、flexible、fast** 的 **full-featured data store**。

> [!question] 第 1 章自测
> 1. MongoDB 离开关系模型的**首要原因**是什么？（答：让 scale out 更容易——不是"灵活"，灵活只是附带）
> 2. scale up 和 scale out 各自的**致命缺点**是什么？
> 3. `$lookup` 是在哪个版本引入的？3.6 又增强了什么？为什么 MongoDB 不支持复杂 join？
> 4. WiredTiger 提升并发的手段叫什么？
> 5. 本书用哪三个词总结 MongoDB 的目标？

---

### 第 2 章 Getting Started（p29）

> [!tip] 本章定位
> 全书**词汇表 + 上手章**。五个必背概念：`document` ≈ row（但表达力强得多）、`collection` ≈ 动态 schema 的 table、**一个实例可托管多个 database**、**每个文档都有集合内唯一的 `_id`**、**`mongo` shell 是 JS 解释器 + 管理工具 + 客户端**。
> 本章两遍读法：第一遍跟着敲出 CRUD，第二遍把 **shell 定制技巧**（`.mongorc.js`、`prompt`、`EDITOR`、`getCollection`）记住，这些是长期提高效率的地方。

#### 2.1 Documents（p29）

**定义**：document 是 MongoDB 的**基本数据单元**，是**一组有序的 key 及与之关联的 value**。

```javascript
{"greeting" : "Hello, world!"}                      // 单 key
{"greeting" : "Hello, world!", "views" : 3}         // 多 key/value 对
```

- 不同语言的表示方式不同，但大多数语言都有天然对应的数据结构：**map / hash / dictionary**；JavaScript 里就是 **object**。
- value 不只是 blob，可以是**多种数据类型之一**，甚至是一整个内嵌文档。上例中 `"greeting"` 是 string，`"views"` 是 integer。

**key 的规则（表 2-1）**：

| 规则 | 内容 |
|---|---|
| key 的类型 | **字符串**，允许任意 UTF-8 字符 |
| 例外 1 | key **不得包含 `\0`（空字符）**——该字符被用来**标识 key 的结束** |
| 例外 2 | `.` 和 `$` **有特殊性质**，只应在特定场合使用；**一般应视为保留字符**，driver 在不恰当地使用它们时会报错 |

**三条注意事项（都是考点）**：

```javascript
{"count" : 5}      {"count" : "5"}      // 不同：MongoDB 是 type-sensitive
{"count" : 5}      {"Count" : 5}        // 不同：MongoDB 是 case-sensitive
{"greeting" : "Hello, world!", "greeting" : "Hello, MongoDB!"}   // 非法：文档不能有重复 key
```

> [!warning] 易错点三连
> 1. **类型敏感**：`5` ≠ `"5"`。
> 2. **大小写敏感**：`count` ≠ `Count`。
> 3. **不允许重复 key**——上面那个双 `greeting` 的例子**不是合法文档**。

#### 2.2 Collections（p30）

**定义**：collection 是**一组文档**。文档 ≈ row，则 collection ≈ table。

##### 2.2.1 Dynamic Schemas（p30）

**动态 schema**：同一 collection 内的文档可以有**任意多种不同"形状"**。

```javascript
{"greeting" : "Hello, world!", "views": 3}     // 与
{"signoff": "Good night, and good luck"}       // 可以共存于同一个 collection
```

这两个文档的 key 不同、key 数量不同、value 类型也不同。

> [!question] 灵魂拷问：既然任何文档都能放进任何集合，为什么还需要多个集合？
> 书中给了 **4 个理由**（必背）：
> 1. **开发与运维的噩梦**：开发者必须确保每个查询只返回符合特定 schema 的文档，或让应用代码能处理不同形状的文档。查 blog 文章时还要从中剔除作者数据，非常麻烦。
> 2. **取集合列表比"提取集合里文档的类型列表"快得多**：例如每个文档用 `"type"` 字段标注 `skim / whole / chunky monkey`，在单个集合里找出这三个值，比拆成三个集合直接查目标集合**慢得多**。
> 3. **数据局部性（data locality）**：同类文档放一起，从只含文章的集合里取若干文章，通常比从"文章 + 作者"混装的集合里取**需要更少的磁盘 seek**。
> 4. **索引 会反向施加结构**：创建索引（尤其 **unique index**）时就开始对文档施加某种结构，而**索引是按集合定义的**。同一集合只放单一类型的文档，索引才更高效。

> [!note] 结论
> **虽然 MongoDB 默认不强制 schema，但为应用定义 schema 是良好实践**，可通过 **MongoDB 的 document validation 功能**和各类语言的 **ODM（object–document mapping）库**来强制。

##### 2.2.2 Naming（p31）

**集合名可以是任意 UTF-8 字符串，但有以下限制**：

| 限制 | 说明 |
|---|---|
| 空字符串 `""` | **不是**合法集合名 |
| `\0` | 集合名中不得包含空字符——它用来**界定集合名的结束** |
| `system.` 前缀 | **不应创建**以此开头的集合，该前缀保留给内部集合。例：`system.users` 存数据库用户，`system.namespaces` 存该库所有集合的信息 |
| `$` 字符 | 用户创建的集合名**不应包含**保留字符 `$`。各 driver **确实支持**（因为某些系统生成的集合含 `$`），但除非访问这些系统集合，否则不要用 |

**Subcollections（子集合）**：

- 约定：用 `.` 做命名空间分隔，如博客应用可以有 `blog.posts` 和 `blog.authors`。
- **纯粹是组织手段**——`blog` 集合与它的"子集合"之间**没有任何关系**（`blog` 甚至可以不存在）。
- 虽然**没有特殊属性**，但很有用，且被整合进很多 MongoDB 工具：
  - **GridFS**（存大文件的协议）用子集合把**文件元数据**与**内容 chunk** 分开存（详见第 6 章）。
  - 多数 driver 提供访问子集合的**语法糖**：shell 里 `db.blog` 得到 `blog` 集合，`db.blog.posts` 得到 `blog.posts` 集合。

#### 2.3 Databases（p32）

**一个 MongoDB 实例可以承载多个 database**，每个 database 聚合零个或多个 collection。

- **经验法则**：**单个应用的所有数据放在同一个 database**。只有当同一台 MongoDB 服务器上要存多个应用或多个用户的数据时，才用多个 database。

**数据库名限制（与集合名不同，特别注意）**：

| 限制 | 内容 |
|---|---|
| 空字符串 `""` | 非法 |
| 禁用字符 | `/  \  .  "  *  <  >  :  \|  ?  $`、**单个空格**、**`\0`** —— 结论：**坚持用 ASCII 字母数字** |
| 大小写 | **数据库名是大小写不敏感的**（注意：集合名没有这条限制） |
| 长度 | 最大 **64 bytes** |

> [!info] 为什么有这些奇怪的字符限制？
> **历史原因**：在使用 **WiredTiger 之前**的老存储引擎时代，**数据库名会成为文件系统上的文件名**，所以才有一整串禁用字符。**现在已经不是这样了**（WiredTiger 下不再一一对应文件），但限制被保留了下来。这是本书明确点出的"历史包袱"。

**保留数据库名（可访问，但有特殊语义）**：

| 库名 | 语义 |
|---|---|
| **`admin`** | 在**认证与授权**中扮演角色；某些管理操作需要有该库的访问权限（详见第 19 章） |
| **`local`** | 存**单台服务器特有**的数据。副本集中，`local` 存复制过程用到的数据；**`local` 库本身永不被复制**（详见第 10 章） |
| **`config`** | **分片 集群**（第 14 章）用它存每个 shard 的信息 |

**Namespace（命名空间）**：

- `数据库名.集合名` = **完全限定集合名**，叫 namespace。
- 例：`cms` 库里的 `blog.posts` 集合 → namespace 为 **`cms.blog.posts`**。
- **namespace 长度上限 120 bytes**，实践中应**少于 100 bytes**。
- 更多细节见附录 B。

#### 2.4 Getting and Starting MongoDB（p33）

**启动服务器**：在 Unix 命令行运行 `mongod`。

```bash
$ mongod
2016-04-27T22:15:55.871-0400 I CONTROL  [initandlisten] MongoDB starting :
pid=8680 port=27017 dbpath=/data/db 64-bit host=morty
2016-04-27T22:15:55.872-0400 I CONTROL  [initandlisten] db version v4.2.0
2016-04-27T22:15:55.872-0400 I CONTROL  [initandlisten] git version:
34e65e5383f7ea1726332cb175b73077ec4a1b02
2016-04-27T22:15:55.872-0400 I CONTROL  [initandlisten] allocator: system
2016-04-27T22:15:55.872-0400 I CONTROL  [initandlisten] modules: none
2016-04-27T22:15:55.872-0400 I CONTROL  [initandlisten] build environment:
2016-04-27T22:15:55.872-0400 I CONTROL  [initandlisten]     distarch: x86_64
2016-04-27T22:15:55.872-0400 I CONTROL  [initandlisten]     target_arch: x86_64
2016-04-27T22:15:55.872-0400 I CONTROL  [initandlisten] options: {}
2016-04-27T22:15:55.889-0400 I JOURNAL  [initandlisten]
journal dir=/data/db/journal
2016-04-27T22:15:55.889-0400 I JOURNAL  [initandlisten] recover :
no journal files present, no recovery needed
2016-04-27T22:15:55.909-0400 I JOURNAL  [durability] Durability thread started
2016-04-27T22:15:55.909-0400 I JOURNAL  [journal writer] Journal writer thread started
2016-04-27T22:15:55.909-0400 I CONTROL  [initandlisten]
2016-04-27T22:15:56.777-0400 I NETWORK  [HostnameCanonicalizationWorker]
Starting hostname canonicalization worker
2016-04-27T22:15:56.778-0400 I FTDC     [initandlisten] Initializing full-time
diagnostic data capture with directory '/data/db/diagnostic.data'
2016-04-27T22:15:56.779-0400 I NETWORK  [initandlisten] waiting for connections
on port 27017
```

Windows 上则是：

```bash
> mongod.exe
```

**启动要点清单**：

| 项 | 内容 |
|---|---|
| 默认数据目录 | Unix **`/data/db/`**；Windows **当前盘符下 `\data\db\`** |
| 必备准备 | **必须先 `mkdir -p /data/db/` 并确保用户有写权限**，否则服务器**启动失败** |
| 默认端口 | **27017**；端口被占用会启动失败——**最常见原因是已经有一个 mongod 在跑** |
| 停止方式 | 在启动 mongod 的命令行里按 **Ctrl-C**（安全停止） |
| 安全提醒 | **务必为你的 mongod 实例加安全防护**（详见第 19 章） |
| 更多启停选项 | 见第 21 章 |

> [!warning] 易错点
> 日志时间戳是 **`2016-04-27`** 但版本号是 **v4.2.0**——这是书中示例的年代不一致（MongoDB 4.2 发布于 2019 年），属于**示例遗留，不影响理解**，但不要以为 4.2 是 2016 年发布的。

#### 2.5 Introduction to the MongoDB Shell（p35）

`mongo` shell 是随 MongoDB 附带的 **JavaScript shell**，用于：执行管理功能、**检查运行中的实例**、探索 MongoDB。**它是使用 MongoDB 的关键工具**。

##### 2.5.1 Running the Shell（p35）

```bash
$ mongo
MongoDB shell version: 4.2.0
connecting to: test
>
```

- shell 启动时会**自动尝试连接本机的 MongoDB 服务器**，所以**务必先启动 mongod 再启动 shell**。
- shell 是**全功能的 JavaScript 解释器**，能跑任意 JS 程序：

```javascript
> x = 200;
200
> x / 5;
40
> Math.sin(Math.PI / 2);
1
> new Date("20109/1/1");
ISODate("2019-01-01T05:00:00Z")
> "Hello, World!".replace("World", "MongoDB");
Hello, MongoDB!
> function factorial (n) {
... if (n <= 1) return 1;
... return n * factorial(n - 1);
... }
> factorial(5);
120
```

> [!note] 注意 shell 输出的两处"原文痕迹"
> - `new Date("20109/1/1")` 得到 `ISODate("2019-01-01T05:00:00Z")`——这是**书中的输入笔误**（多打了一个 `9`），JS 实际解析成了 2019-01-01。**此处显式标注：原文输入有误**，不要照抄。
> - `Z` 结尾说明是 UTC；shell **按本地时区显示**日期，但**数据库里只存 epoch 毫秒数，不含时区**（见 2.6.2）。

**多行命令**：按 Enter 时 shell 会检测 JS 语句是否完整；不完整则允许在下一行继续。**连按三次 Enter** 会**取消**这条半成品命令并回到 `>` 提示符。

##### 2.5.2 A MongoDB Client（p36）

**shell 的真正威力在于它同时是一个独立的 MongoDB 客户端。**

- 启动时 shell 连接到 MongoDB 服务器上的 **`test` 数据库**，并把这个连接赋给全局变量 **`db`**。`db` 是通过 shell 访问 MongoDB 服务器的**主要入口**。

```javascript
> db
test
> use video
switched to db video
> db
video
```

> [!note] `use` 是什么？
> shell 里有一些 **不是合法 JavaScript 语法的附加件（add-ons）**，之所以实现它们是因为**熟悉 SQL shell 的用户用着习惯**。它们**不提供任何额外功能**，只是**语法糖**。最重要的一个就是 `use`（切换数据库）。
> 另外注意：因为这是 JS shell，**键入变量名会把它当表达式求值**并打印其值。

访问集合：

```javascript
> db.movies      // 返回当前数据库中的 movies 集合
```

##### 2.5.3 Basic Operations with the Shell（p36）

四个基本操作 **CRUD**：

**Create**

```javascript
> movie = {"title" : "Star Wars: Episode IV - A New Hope",
... "director" : "George Lucas",
... "year" : 1977}
> db.movies.insertOne(movie)
{
    "acknowledged" : true,
    "insertedId" : ObjectId("5721794b349c32b32a012b11")
}
> db.movies.find().pretty()
{
    "_id" : ObjectId("5721794b349c32b32a012b11"),
    "title" : "Star Wars: Episode IV - A New Hope",
    "director" : "George Lucas",
    "year" : 1977
}
```

- 观察到：**自动多了一个 `_id` key**，其余 key/value 原样保存。`_id` 突然出现的原因在本章末尾（见 2.6.5）。

**Read**

```javascript
> db.movies.findOne()
```

- `find` 与 `findOne` 都可接受**查询文档形式**的 criteria 来限制匹配的文档。
- **shell 默认只显示 `find` 匹配的前 20 个文档**，可以取更多（详见第 4 章）。

**Update**

```javascript
> db.movies.updateOne({title : "Star Wars: Episode IV - A New Hope"},
... {$set : {reviews: []}})
WriteResult({"nMatched": 1, "nUpserted": 0, "nModified": 1})
```

- `updateOne` 至少两个参数：**① 定位要更新文档的 criteria；② 描述更新内容的文档**。
- 修改必须用**更新操作符**，这里用 **`$set`**（否则会变成整文档替换，见第 3 章）。

**Delete**

```javascript
> db.movies.deleteOne({title : "Star Wars: Episode IV - A New Hope"})
```

- **`deleteOne` / `deleteMany` 永久删除**文档，都接受一个 filter 文档指定删除条件。

#### 2.6 Data Types（p38）

> [!abstract] 本节主线
> MongoDB 文档是 **"JSON-like"**——概念上类似 JS 对象，但**在 JSON 的 6 种类型之外扩展了一批数据库必需的类型**（日期、多种数字、正则、ObjectId、二进制…）。

**为什么 JSON 不够？**

| JSON 的 6 种类型 | 关键缺失 |
|---|---|
| `null` / `boolean` / `numeric` / `string` / `array` / `object` | ① **没有日期类型**；② **只有一个 number 类型**——无法区分浮点与整数，更别提 32 位与 64 位；③ 无法表示**正则表达式**或**函数** |

MongoDB **在保留 JSON 本质 key/value 特性的同时**补充了大量类型。以下按 shell 中的表示列出：

##### 2.6.1 Basic Data Types（p38）

| 类型 | shell 表示 | 要点 |
|---|---|---|
| **Null** | `{"x" : null}` | 既可表示 **null 值**，也可表示**字段不存在** |
| **Boolean** | `{"x" : true}` | `true` / `false` |
| **Number** | `{"x" : 3.14}` / `{"x" : 3}` | **shell 默认用 64 位浮点数**，所以这两个在 shell 里都"看起来正常" |
| 整数显式指定 | `{"x" : NumberInt("3")}` / `{"x" : NumberLong("3")}` | `NumberInt` = **4 字节**有符号整数；`NumberLong` = **8 字节**有符号整数 |
| **String** | `{"x" : "foobar"}` | 任意 UTF-8 字符串 |
| **Date** | `{"x" : new Date()}` | 存为 **64 位整数 = 自 Unix epoch（1970-01-01）起的毫秒数**；**不存时区** |
| **Regular expression** | `{"x" : /foobar/i}` | 查询可用 JS 正则语法 |
| **Array** | `{"x" : ["a", "b", "c"]}` | 集合或列表 |
| **Embedded document** | `{"x" : {"foo" : "bar"}}` | 文档作为 key 的 value |
| **Object ID** | `{"x" : ObjectId()}` | **12 字节**的文档 ID |
| **Binary data** | — | 任意字节串；**无法在 shell 中操作**；**是往数据库里存非 UTF-8 字符串的唯一方式** |
| **Code** | `{"x" : function() { /* ... */ }}` | MongoDB 允许在**查询和文档**中存任意 JavaScript |

> [!note] 还有少量"主要供内部使用（或已被其他类型取代）"的类型，书中用到时再讲。数据格式详见附录 B。

##### 2.6.2 Dates（p40）

```javascript
{"x" : new Date()}
```

- **必须写 `new Date()`，绝不写 `Date()`**：把构造函数当函数调用（不加 `new`）返回的是**日期的字符串表示**，不是 Date 对象。**这不是 MongoDB 的选择，是 JavaScript 本身的特性。**
- 后果很严重：如果没注意，数据库中会**混进一堆 string 和 date**；而 **string 不匹配 date，date 也不匹配 string**，会导致**删除、更新、查询……几乎一切操作出问题**。
- JS `Date` 类的完整格式说明见 **ECMAScript 规范 15.9 节**。

> [!warning] 易错点：时区
> **shell 中的日期按本地时区设置显示**；但**数据库中的日期只是自 epoch 起的毫秒数，本身不携带任何时区信息**。
> 如果需要时区，**把它作为另一个 key 的 value 存起来**。

##### 2.6.3 Arrays（p41）

```javascript
{"things" : ["pie", 3.14]}
```

- 数组既可做**有序操作**（像 list / stack / queue），也可做**无序操作**（像 set）。
- 数组元素可以是**任意受支持的值类型**，包括**不同类型的混合**（上例是 string + float），甚至**嵌套数组**。

**MongoDB 对数组的"理解"（关键能力）**：

| 能力 | 说明 |
|---|---|
| 探入数组内部 | MongoDB **理解数组结构并知道如何进入其内部**对其内容执行操作 |
| 查询数组 | 例如可以查询"**`3.14` 是 `things` 数组的元素**"的所有文档 |
| 数组上建 **索引** | 若这是常见查询，可在 `things` key 上建索引提速 |
| **原子更新**数组内容 | 允许修改数组内容的原子更新，例如**探入数组把 `"pie"` 改成 `pi`** |

##### 2.6.4 Embedded Documents（p41）

```javascript
{
    "name" : "John Doe",
    "address" : {
        "street" : "123 Park Street",
        "city" : "Anytown",
        "state" : "NY"
    }
}
```

- MongoDB **理解内嵌文档的结构**，能**探入其内部**建索引、查询、更新。
- **与关系模型的对比**：上面的数据在关系库里大概要拆成 `people` 和 `addresses` **两张表的两行**；MongoDB 可以把 `address` 文档**直接嵌入** `person` 文档。用得当时，内嵌文档提供了**更自然的信息表示**。

> [!warning] 反面：数据重复（data repetition）
> 假设关系库里 `addresses` 是独立的表，我们要修一个地址里的拼写错误 —— 做一次 **`people` JOIN `addresses`** 之后，**所有共享该地址的人都会拿到修正后的地址**。
> 而在 MongoDB 里，**我们得在每个 person 文档里各修一遍**。
> 这就是**内嵌 vs 引用**的经典取舍（第 9 章会深入），本书此处就已埋下伏笔。

##### 2.6.5 _id and ObjectIds（p42）

**规则**：MongoDB 中存储的**每个文档都必须有 `_id` key**。

- `_id` 的值**可以是任意类型**，但**默认是 ObjectId**。
- **单个集合内每个文档的 `_id` 必须唯一**，以保证集合内的文档可被唯一标识。
- **跨集合不要求唯一**：两个不同的集合**可以各有一个 `_id` 为 `123` 的文档**；但**同一个集合里不能有两个 `_id` 为 `123` 的文档**。

###### ObjectIds（p42）

**为什么用 ObjectId 而不是自增主键？**

| 诉求 | 说明 |
|---|---|
| 设计目标 | 轻量，**同时易于在跨机器的分布式环境下生成**，且全局唯一 |
| 根因 | MongoDB 的**分布式本质**。在**多台服务器间同步自增主键既困难又耗时**，而 MongoDB 从设计之初就是分布式数据库，**在分片环境下生成唯一标识符的能力至关重要** |

**ObjectId 的存储与表示**：

- 占用 **12 bytes**，字符串形式是 **24 个十六进制数字**（每字节 2 位）。
- **它看起来比实际大得多**——这常让人紧张，但要记住：**字符串长度是实际存储数据的两倍**。

**12 字节结构**：

```
0  1  2  3  4  5  6  7  8  9  10 11
|-----------|  |------------|  |---|
 Timestamp        Random       Counter (random start value)
 (4 bytes)       (5 bytes)      (3 bytes)
```

| 字节位 | 内容 | 性质 |
|---|---|---|
| **前 4 字节** | **自 epoch 起的秒级 timestamp** | 见下方三条要点 |
| **中间 5 字节** | **随机值（random value）** | 与时间戳一起，**保证跨机器、跨进程在同一秒内的唯一性** |
| **最后 3 字节** | **计数器（counter）**，**起始值是随机的** | 保证**单进程、单秒内**的唯一性；起始随机是为了**避免不同机器生成冲突的 ObjectId** |

**前 4 字节时间戳带来的三条性质**：

1. 时间戳**与接下来 5 字节结合**，提供**秒级粒度**的唯一性。
2. **因为时间戳在前，ObjectId 大致按插入顺序排序**——这不是强保证，但有一些好性质，例如**让 ObjectId 建索引很高效**。
3. **这 4 字节里隐含了每个文档的创建时间**，**大多数 driver 都提供方法从 ObjectId 中提取该信息**。

> [!warning] 易错点：时钟需要同步吗？
> 因为 ObjectId 用到当前时间，**有些用户担心服务器必须时钟同步**。结论：**ObjectId 并不关心时间戳的实际值**，只要求它**经常是新的（每秒至少一次）且递增**。
> 当然，**出于其他原因**（见"Synchronizing Clocks"，p462）**时钟同步依然是个好主意**。

> [!note] 核心数字（必背）
> 单个进程中，一秒内最多可生成 **`256^3` = 16,777,216** 个不同的 ObjectId。
> 且由于最后 3 字节计数器**随机起始**，不同机器间不会撞。

###### Autogeneration of _id（p44）

如果插入文档时**没有 `_id` key**，会**自动添加一个**到被插入的文档中。这件事**可以由 MongoDB 服务器完成，但通常由客户端 driver 完成**。

#### 2.7 Using the MongoDB Shell（p44）

##### 2.7.1 连接任意实例（p44）

**连接非本机的 mongod**：启动时指定 **hostname、port、database**。

```bash
$ mongo some-host:30000/myDB
MongoDB shell version: 4.2.0
connecting to: some-host:30000/myDB
>
```

此后 `db` 就指向 `some-host:30000` 上的 `myDB` 数据库。

**启动时不连接任何 mongod**：加 **`--nodb`**。

```bash
$ mongo --nodb
MongoDB shell version: 4.2.0
>
```

之后随时可以连：

```javascript
> conn = new Mongo("some-host:30000")
connection to some-host:30000
> db = conn.getDB("myDB")
myDB
```

> [!tip] 实用价值
> 这两条命令可以在**任何时刻**用来切换到不同的数据库或服务器。搭建集群（Part III / IV）时会反复用到。

##### 2.7.2 Tips for Using the Shell（p44）

因为 `mongo` 就是一个 JS shell，所以很多问题可以**直接查 JavaScript 在线文档**。MongoDB 专有的功能则有内建 `help`：

```javascript
> help
    db.help()                    help on db methods
    db.mycoll.help()             help on collection methods
    sh.help()                    sharding helpers
    ...
    show dbs                     show database names
    show collections             show collections in current database
    show users                   show users in current database
    ...
```

- **database 级帮助**：`db.help()`；**collection 级帮助**：`db.foo.help()`。

**最强技巧：不带括号输入函数名 → 打印该函数的 JS 源代码。** 想知道某个函数怎么工作、或忘了参数顺序，就这么干：

```javascript
> db.movies.updateOne
function (filter, update, options) {
    var opts = Object.extend({}, options || {});
    // Check if first key in update statement contains a $
    var keys = Object.keys(update);
    if (keys.length == 0) {
        throw new Error("the update operation document must contain at
        least one atomic operator");
    }
    ...
```

> [!note] 从这里能白嫖到一条规则
> shell 源码注释直接印证了第 3 章的规则：**update 语句必须至少包含一个原子操作符**（即 update 文档的**第一个 key 必须含 `$`**），否则抛错。

##### 2.7.3 Running Scripts with the Shell（p45）

```bash
$ mongo script1.js script2.js script3.js
MongoDB shell version: 4.2.1
connecting to: mongodb://127.0.0.1:27017
MongoDB server version: 4.2.1
loading file: script1.js
I am script1.js
loading file: script2.js
I am script2.js
loading file: script3.js
I am script3.js
...
```

- **`mongo` shell 会依次执行列出的脚本然后退出。**
- 要连非默认 host/port 执行脚本：**先写地址，再写脚本**。

```bash
$ mongo server-1:30000/foo --quiet script1.js script2.js script3.js
```

- 脚本里可用 **`print`** 输出到 stdout，从而把 shell 用作命令管道的一环；**打算把输出 pipe 给其他命令时，用 `--quiet`** 阻止打印 "MongoDB shell version v4.2.0" 横幅。
- **交互式 shell 内部**也能跑脚本：用 **`load()`**。

```javascript
> load("script1.js")
I am script1.js
true
>
```

- 脚本**可以访问 `db` 变量**以及其他全局变量；但 **shell helper（如 `use db`、`show collections`）在文件中不工作**。它们的 JavaScript 等价物如下：

**表 2-1. JavaScript equivalents to shell helpers（p46）**

| Helper | 等价 JavaScript |
|---|---|
| `use video` | `db.getSisterDB("video")` |
| `show dbs` | `db.getMongo().getDBs()` |
| `show collections` | `db.getCollectionNames()` |

**用脚本注入变量 / 自定义助手函数**（对 Part III、Part IV 特别有用）：

```javascript
// defineConnectTo.js
/**
 * Connect to a database and set db.
 */
var connectTo = function(port, dbname) {
    if (!port) {
        port = 27017;
    }
    if (!dbname) {
        dbname = "test";
    }
    db = connect("localhost:"+port+"/"+dbname);
    return db;
};
```

```javascript
> typeof connectTo
undefined
> load('defineConnectTo.js')
> typeof connectTo
function
```

**脚本路径与 run 命令（p47）**：

| 事项 | 说明 |
|---|---|
| 默认查找目录 | shell 启动时的目录（用 **`pwd()`** 查看） |
| 指定路径 | 不在当前目录就给**相对或绝对路径**；**`load` 不能解析 `~`**，要写全如 `/home/myUser/my-scripts/defineConnectTo.js` |
| 执行外部命令 | 用 **`run()`**，参数作为函数参数传入 |

```javascript
> run("ls", "-l", "/home/myUser/my-scripts/")
sh70352| -rw-r--r--  1 myUser myUser 2012-12-13 13:15 defineConnectTo.js
sh70532| -rw-r--r--  1 myUser myUser 2013-02-22 15:10 script1.js
sh70532| -rw-r--r--  1 myUser myUser 2013-02-22 15:12 script2.js
sh70532| -rw-r--r--  1 myUser myUser 2013-02-22 15:13 script3.js
```

> [!warning] `run()` 的局限
> **用途有限**：输出格式很怪，而且**不支持管道（pipes）**。

##### 2.7.4 Creating a .mongorc.js（p47）

频繁加载的脚本，可以放进 **`.mongorc.js`**——**每次启动 shell 时都会运行这个文件**。

```javascript
// .mongorc.js
var compliment = ["attractive", "intelligent", "like Batman"];
var index = Math.floor(Math.random()*3);
print("Hello, you're looking particularly "+compliment[index]+" today!");
```

```bash
$ mongo
MongoDB shell version: 4.2.1
connecting to: test
Hello, you're looking particularly like Batman today!
>
```

**更实际的用途**：设置全局变量、把长名字起短别名、**覆盖内建函数**。

> [!tip] 最常见用途：给危险操作加护栏
> `.mongorc.js` 最常见的用途之一是**移除那些"比较危险的" shell helper**。可以用 no-op **覆盖** `dropDatabase` / `deleteIndexes` 之类，或者干脆 **undefine**：

```javascript
var no = function() {
    print("Not on my watch.");
};
// Prevent dropping databases
db.dropDatabase = DB.prototype.dropDatabase = no;
// Prevent dropping collections
DBCollection.prototype.drop = no;
// Prevent dropping an index
DBCollection.prototype.dropIndex = no;
// Prevent dropping indexes
DBCollection.prototype.dropIndexes = no;
```

> [!warning] 这条护栏的真实能力边界
> 书中明确提醒：**这种技巧不能防恶意用户，它只能防止你自己的"手滑"（fat-fingering）。**

用 **`--norc`** 选项可以在启动 shell 时**禁止加载 `.mongorc.js`**。

##### 2.7.5 Customizing Your Prompt（p48）

把 `prompt` 变量设为一个**字符串或一个函数**即可覆盖默认提示符。

**示例一：显示当前时间**（跑耗时几分钟的查询时，能看到上一次操作何时结束）：

```javascript
prompt = function() {
    return (new Date())+"> ";
};
```

**示例二：显示当前数据库（推荐用法）**：

```javascript
prompt = function() {
    if (typeof db == 'undefined') {
        return '(nodb)> ';
    }
    // Check the last db operation
    try {
        db.runCommand({getLastError:1});
    }
    catch (e) {
        print(e);
    }
    return db+"> ";
};
```

> [!warning] 两条硬性要求
> 1. prompt 函数**必须返回字符串**，并且**要非常小心地捕获异常**——**如果提示符自己抛异常，会让人极其困惑**。
> 2. 一般而言 **prompt 函数应当包含一次 `getLastError` 调用**：它会**捕获写入的错误**，并在 shell 断连时（例如你重启了 mongod）**自动重连**。
>
> 想长期用自定义 prompt，就把它写进 `.mongorc.js`。

##### 2.7.6 Editing Complex Variables（p48）

- shell 的多行支持**比较有限**：**不能编辑已输入的前面几行**——当你在第 15 行发现第 1 行有 typo 时会很烦。
- 解决办法：对大段代码或对象，**在编辑器里编辑**。在 shell（或环境变量）里设置 **`EDITOR`**：

```javascript
> EDITOR="/usr/bin/emacs"
> var wap = db.books.findOne({title: "War and Peace"});
> edit wap
```

改完保存退出编辑器，变量会被解析并载回 shell。建议把 `EDITOR="/path/to/editor";` 写进 `.mongorc.js`。

##### 2.7.7 Inconvenient Collection Names（p50）

**`db.collectionName` 语法几乎总是有效，除非集合名是保留字或非法的 JS 属性名。**

**典型坑：`version` 集合**

```javascript
> db.version
function () {
    return this.serverBuildInfo().version;
}
```

`db.version` 是 `db` 上的一个**方法**（返回运行中 MongoDB 服务器的版本），所以**拿不到 version 集合**。必须用 **`getCollection`**：

```javascript
> db.getCollection("version");
test.version
```

- `getCollection` 同样适用于**含非法 JS 属性名字符**的集合名，如 **`foo-bar-baz`** 和 **`123abc`**（JS 属性名只能含**字母、数字、`$`、`_`**，且**不能以数字开头**）。

**另一种绕过方式：数组访问语法**。JS 里 `x.y` 与 `x['y']` 完全等价，因此子集合可以用**变量**访问，而不只是字面量：

```javascript
var collections = ["posts", "comments", "authors"];
for (var i in collections) {
    print(db.blog[collections[i]]);
}
```

**优于**把三行写死：

```javascript
print(db.blog.posts);
print(db.blog.comments);
print(db.blog.authors);
```

> [!warning] 易错点：`db.blog.i` ≠ `db.blog[i]`
> **`db.blog.i` 会被解释为 `test.blog.i`**，而不是 `test.blog.posts`。
> **必须**用 **`db.blog[i]`** 语法，`i` 才会被当作变量解释。

奇葩集合名同理：

```javascript
> var name = "@#&!"
> db[name].find()
```

直接写 `db.@#&!` 是**非法**的，但 `db[name]` 可以工作。

> [!question] 第 2 章自测
> 1. 文档 key 的 3 条禁令？文档对重复 key 的态度？`{"count":5}` 与 `{"count":"5"}` 是否相同？
> 2. 既然动态 schema，为什么还要分多个集合？（4 条理由）
> 3. 数据库名与集合名的限制有哪些**不同**？（大小写敏感性 / 禁用字符集 / 长度）
> 4. `admin` / `local` / `config` 三个保留库各自的语义？其中哪一个**永不被复制**？
> 5. ObjectId 的 12 字节怎么切分？单进程单秒最多多少个？
> 6. `mongod` 默认数据目录与端口？
> 7. `show dbs` / `show collections` / `use video` 的 JS 等价写法？
> 8. 怎么让 shell 不执行 `dropDatabase`？怎么禁用 `.mongorc.js`？

---

### 第 3 章 Creating, Updating, and Deleting Documents（p51）

> [!tip] 本章定位
> **四种写操作 + 一个贯穿全章的取舍：安全 vs 速度**（<｜hy_place▁holder▁no▁813｜>原文：choosing the correct level of safety versus speed）。
> 必背要点：`insertMany` 的 **ordered/unordered**、**16 MB 文档上限**、**48 MB 消息上限**、**更新必须带 `$` 操作符**、`replaceOne` 的**重复 `_id` 陷阱**、`$inc` 只能用于数值、`$push` 的 `$each`/`$slice`/`$sort`、位置操作符 `$` 只改第一个、**`arrayFilters`（3.6）**、`upsert` + `$setOnInsert`、`findOneAndUpdate` 的 `returnNewDocument`。

> [!abstract] 全章三步走
> ① **插入**（`insertOne` / `insertMany`）→ ② **删除**（`deleteOne` / `deleteMany` / `drop`）→ ③ **更新**（`updateOne` / `updateMany` / `replaceOne`，以及 `findOneAnd*` 三兄弟）。

#### 3.1 Inserting Documents（p51）

`insertOne` 是往集合加单个文档的方法：

```javascript
> db.movies.insertOne({"title" : "Stand by Me"})
```

- `insertOne` 会**给文档添加 `_id` key**（如果你没提供），然后把文档存进 MongoDB。

##### 3.1.1 insertMany（p51）

**为什么要用它**：一次传**一个文档数组**，而不是每个文档单独往返一次数据库 → **效率高得多（bulk 插入）**。

```javascript
> db.movies.drop()
true
> db.movies.insertMany([{"title" : "Ghostbusters"},
...                        {"title" : "E.T."},
...                        {"title" : "Blade Runner"}]);
{
      "acknowledged" : true,
       "insertedIds" : [
           ObjectId("572630ba11722fac4b6b4996"),
           ObjectId("572630ba11722fac4b6b4997"),
           ObjectId("572630ba11722fac4b6b4998")
       ]
}
> db.movies.find()
{ "_id" : ObjectId("572630ba11722fac4b6b4996"), "title" : "Ghostbusters" }
{ "_id" : ObjectId("572630ba11722fac4b6b4997"), "title" : "E.T." }
{ "_id" : ObjectId("572630ba11722fac4b6b4998"), "title" : "Blade Runner" }
```

- **一次发送几十、几百甚至几千个文档，会让插入显著变快。**
- 若只是导入原始数据（如从数据源或 MySQL），可以用命令行工具 **`mongoimport`** 代替批量插入；但如果要在入库前 **munge（清洗/改造）** 数据（例如转换日期类型、添加自定义 `_id`），就用 `insertMany`。

**容量限制**：

| 限制 | 数值 |
|---|---|
| 单条消息上限 | 当前版本 MongoDB **不接受超过 48 MB 的消息** |
| 超限处理 | 许多 driver 会把这批插入**自动拆分成多个 48 MB 的批量插入**（详见 driver 文档） |

**ordered vs unordered（第二个参数 options 文档里的 `"ordered"` key）**：

| 取值 | 行为 | 出错时的结果 |
|---|---|---|
| **`true`（默认）** | 保证按数组顺序顺序插入 | **出错点之后的文档都不会被插入** |
| **`false`** | MongoDB **可以重排插入顺序以提升性能** | **MongoDB 会尝试插入所有文档**，无论部分是否出错 |

**Ordered 示例（默认）——只插进前两个，第三个 `_id` 重复报错**：

```javascript
> db.movies.insertMany([
    ... {"_id" : 0, "title" : "Top Gun"},
    ... {"_id" : 1, "title" : "Back to the Future"},
    ... {"_id" : 1, "title" : "Gremlins"},
    ... {"_id" : 2, "title" : "Aliens"}])
2019-04-22T12:27:57.278-0400 E QUERY    [js] BulkWriteError: write
error at item 2 in bulk operation :
BulkWriteError({
    "writeErrors" : [
        {
            "index" : 2,
            "code" : 11000,
            "errmsg" : "E11000 duplicate key error collection:
            test.movies index: _id_ dup key: { _id: 1.0 }",
            "op" : {
                "_id" : 1,
                "title" : "Gremlins"
            }
        }
    ],
    "writeConcernErrors" : [ ],
    "nInserted" : 2,
    "nUpserted" : 0,
    "nMatched" : 0,
    "nModified" : 0,
    "nRemoved" : 0,
    "upserted" : [ ]
})
BulkWriteError@src/mongo/shell/bulk_api.js:367:48
BulkWriteResult/this.toError@src/mongo/shell/bulk_api.js:332:24
Bulk/this.execute@src/mongo/shell/bulk_api.js:1186:23
DBCollection.prototype.insertMany@src/mongo/shell/crud_api.js:314:5
@(shell):1:1
```

**Unordered 示例——插进第 1、2、4 个，只有第 3 个失败**：

```javascript
> db.movies.insertMany([
... {"_id" : 3, "title" : "Sixteen Candles"},
... {"_id" : 4, "title" : "The Terminator"},
... {"_id" : 4, "title" : "The Princess Bride"},
... {"_id" : 5, "title" : "Scarface"}],
... {"ordered" : false})
2019-05-01T17:02:25.511-0400 E QUERY    [thread1] BulkWriteError: write
error at item 2 in bulk operation :
BulkWriteError({
  "writeErrors" : [
    {
      "index" : 2,
      "code" : 11000,
      "errmsg" : "E11000 duplicate key error index: test.movies.$_id_
      dup key: { : 4.0 }",
      "op" : {
        "_id" : 4,
        "title" : "The Princess Bride"
      }
    }
  ],
  "writeConcernErrors" : [ ],
  "nInserted" : 3,
  "nUpserted" : 0,
  "nMatched" : 0,
  "nModified" : 0,
  "nRemoved" : 0,
  "upserted" : [ ]
})
BulkWriteError@src/mongo/shell/bulk_api.js:367:48
BulkWriteResult/this.toError@src/mongo/shell/bulk_api.js:332:24
Bulk/this.execute@src/mongo/shell/bulk_api.js:1186.23
DBCollection.prototype.insertMany@src/mongo/shell/crud_api.js:314:5
@(shell):1:1
```

> [!note] 错误码速记
> **`code: 11000` = duplicate key error**。注意它是 **array index 从 0 开始**（`"index" : 2` 指第三个文档）。

**顺藤摸瓜到 Bulk Write API**：仔细看这两个例子会发现，输出暗示**批量写除了 insert 还支持其他操作**。但 **`insertMany` 本身不支持 insert 以外的操作**。MongoDB 另有 **Bulk Write API**，可以在**一次调用里批处理多种不同类型的操作**（超出本章范围，见官方文档）。

##### 3.1.2 Insert Validation（p54）

**MongoDB 对插入数据只做极少量检查**：

| 检查项 | 内容 |
|---|---|
| 基本结构检查 | 检查文档的基本结构 |
| 补 `_id` | 若 `_id` 不存在，添加一个 |
| **大小检查** | **所有文档必须小于 16 MB** |

```javascript
Object.bsonsize(doc)     // 在 shell 中查看文档 doc 的 BSON 大小（字节）
```

> [!note] 关于 16 MB 上限的态度
> 书中说明这是一个 **somewhat arbitrary（有点武断）的限制**，**未来可能会提高**。
> 它的主要意图是：**防止糟糕的 schema 设计，并保证一致的性能**。
> **直观参照**：《战争与和平》全文只有 **3.14 MB**。

> [!warning] 安全红线：MongoDB 默认不做数据校验
> 这些"极少量检查"意味着**插入非法数据相当容易**（如果你刻意想这么做）。因此：
> 1. **只应让可信来源**（例如你的应用服务器）连接数据库。
> 2. **所有主流语言（以及大多数小众语言）的 MongoDB driver** 在把数据发给数据库之前，**都会做各种非法数据检查**——包括**文档过大、包含非 UTF-8 字符串、使用了无法识别的类型**。

##### 3.1.3 insert（p55）

| 版本节点 | 事实 |
|---|---|
| MongoDB **3.0 之前** | **`insert`** 是插入文档的主要方法 |
| MongoDB **3.0** 服务器发布同时 | 各 driver 引入了新的 **CRUD API** |
| MongoDB **3.2** 起 | **`mongo` shell 也开始支持**这套 API，包括 `insertOne` / `insertMany` 及若干其他方法 |

**当前 CRUD API 的目标**：让**所有 CRUD 操作的语义在 driver 与 shell 之间保持一致且清晰**。

> [!note] 结论（易考点）
> 虽然 `insert` 之类的方法**为了向后兼容仍然受支持**，但**后续应用中不应再使用**；创建文档应优先用 **`insertOne` 和 `insertMany`**。

#### 3.2 Removing Documents（p55）

CRUD API 提供 **`deleteOne` 和 `deleteMany`**，二者**都以 filter 文档作为第一个参数**。

```javascript
> db.movies.find()
{ "_id" : 0, "title" : "Top Gun"}
{ "_id" : 1, "title" : "Back to the Future"}
{ "_id" : 3, "title" : "Sixteen Candles"}
{ "_id" : 4, "title" : "The Terminator"}
{ "_id" : 5, "title" : "Scarface"}
> db.movies.deleteOne({"_id" : 4})
{ "acknowledged" : true, "deletedCount" : 1 }
> db.movies.find()
{ "_id" : 0, "title" : "Top Gun"}
{ "_id" : 1, "title" : "Back to the Future"}
{ "_id" : 3, "title" : "Sixteen Candles"}
{ "_id" : 5, "title" : "Scarface"}
```

> [!warning] 易错点：`deleteOne` 匹配多个文档时，"第一个"是哪个是不可靠的
> 上例的 filter 只可能匹配一个文档（`_id` 集合内唯一）。但如果 filter **能匹配多个文档**，`deleteOne` 会**删除找到的第一个匹配文档**。而"哪个先被找到"取决于多个因素：
> - 文档的**插入顺序**
> - 对文档做了哪些更新（**对某些存储引擎而言**）
> - **指定了哪些 索引**
>
> 结论：像任何数据库操作一样，**务必清楚你这次 `deleteOne` 对数据会造成什么影响。**

**删除所有匹配文档 → `deleteMany`**：

```javascript
> db.movies.find()
{ "_id" : 0, "title" : "Top Gun", "year" : 1986 }
{ "_id" : 1, "title" : "Back to the Future", "year" : 1985 }
{ "_id" : 3, "title" : "Sixteen Candles", "year" : 1984 }
{ "_id" : 4, "title" : "The Terminator", "year" : 1984 }
{ "_id" : 5, "title" : "Scarface", "year" : 1983 }
> db.movies.deleteMany({"year" : 1984})
{ "acknowledged" : true, "deletedCount" : 2 }
> db.movies.find()
{ "_id" : 0, "title" : "Top Gun", "year" : 1986 }
{ "_id" : 1, "title" : "Back to the Future", "year" : 1985 }
{ "_id" : 5, "title" : "Scarface", "year" : 1983 }
```

更贴近实际的场景：删除 `mailing.list` 集合里所有 `opt-out` 为 `true` 的用户：

```javascript
> db.mailing.list.deleteMany({"opt-out" : true})
```

**历史包袱 `remove`**：

| 版本节点 | 事实 |
|---|---|
| MongoDB **3.0 之前** | **`remove`** 是删除文档的主要方法 |
| MongoDB **3.0** | driver 引入 `deleteOne` / `deleteMany` |
| MongoDB **3.2** | shell 开始支持这两个方法 |

> [!note] 为什么必须用新 API
> `remove` 仍为向后兼容而保留，但应用里**应该用 `deleteOne` / `deleteMany`**。理由：当前 CRUD API 提供了**更清晰的一组语义**，并且**尤其对于多文档操作**，能帮开发者**避开旧 API 的几个常见坑**。

##### 3.2.1 drop（p56）

**清空整个集合的两种做法对比**：

| 做法 | 命令 | 特点 |
|---|---|---|
| `deleteMany({})` | `> db.movies.deleteMany({})`<br>`{ "acknowledged" : true, "deletedCount" : 5 }` | 逐条删，**可行但慢** |
| **`drop()`** | `> db.movies.drop()`<br>`true` | **更快**；但要**在空集合上重建索引** |

```javascript
> db.movies.find()
{ "_id" : 0, "title" : "Top Gun", "year" : 1986 }
{ "_id" : 1, "title" : "Back to the Future", "year" : 1985 }
{ "_id" : 3, "title" : "Sixteen Candles", "year" : 1984 }
{ "_id" : 4, "title" : "The Terminator", "year" : 1984 }
{ "_id" : 5, "title" : "Scarface", "year" : 1983 }
> db.movies.deleteMany({})
{ "acknowledged" : true, "deletedCount" : 5 }
> db.movies.find()
```

> [!warning] 不可逆警告
> **数据一旦被移除，就永远消失了。**
> **没有任何办法撤销一次 delete 或 drop 操作，也没有办法恢复已删除的文档**——除非**恢复一份之前备份的数据版本**（详见第 23 章 MongoDB 备份与恢复）。
> 这也是第 2 章提到的 `.mongorc.js` 把 `drop` 覆盖成 no-op 的实践动机。

#### 3.3 Updating Documents（p57）

**三个更新方法签名对比（必背）**：

| 方法 | 参数 1 | 参数 2 |
|---|---|---|
| **`updateOne`** | filter 文档 | **modifier 文档**（描述要做的修改） |
| **`updateMany`** | filter 文档 | **modifier 文档** |
| **`replaceOne`** | filter 文档 | **一个文档**——用它**替换**匹配 filter 的文档 |

**更新是原子的（atomic）**：

- 如果两个更新同时发生，**先到达服务器的先被应用，然后是下一个**。
- 因此**冲突的更新可以快速连续地安全发送**，不会有文档损坏：**最后一个更新"赢"（last write wins）**。
- 如果你不想要这个默认行为，值得考虑 **Document Versioning pattern（文档版本化模式）**（见 p208 "Schema Design Patterns"）。

##### 3.3.1 Document Replacement（p57）

`replaceOne` 用新文档**完全替换**匹配的文档。**做剧烈的 schema 迁移时很有用**（第 9 章讲 schema 迁移策略）。

**示例：把 `friends` / `enemies` 两个字段迁移成 `relationships` 子文档**

```javascript
{
    "_id" : ObjectId("4b2b9f67a1f631733d917a7a"),
    "name" : "joe",
    "friends" : 32,
    "enemies" : 2
}
```

```javascript
> var joe = db.users.findOne({"name" : "joe"});
> joe.relationships = {"friends" : joe.friends, "enemies" : joe.enemies};
{
    "friends" : 32,
    "enemies" : 2
}
> joe.username = joe.name;
"joe"
> delete joe.friends;
true
> delete joe.enemies;
true
> delete joe.name;
true
> db.users.replaceOne({"name" : "joe"}, joe);
```

结果：

```javascript
{
    "_id" : ObjectId("4b2b9f67a1f631733d917a7a"),
    "username" : "joe",
    "relationships" : {
        "friends" : 32,
        "enemies" : 2
    }
}
```

> [!warning] 经典陷阱：`replaceOne` 的 filter 匹配了多个文档 → 重复 `_id` 报错
> **常见错误**：criteria 匹配到多个文档，然后第二个参数造成了**重复的 `_id` 值**。此时**数据库会抛错，且不会有任何文档被更新。**

```javascript
> db.people.find()
{"_id" : ObjectId("4b2b9f67a1f631733d917a7b"), "name" : "joe", "age" : 65}
{"_id" : ObjectId("4b2b9f67a1f631733d917a7c"), "name" : "joe", "age" : 20}
{"_id" : ObjectId("4b2b9f67a1f631733d917a7d"), "name" : "joe", "age" : 49}
> joe = db.people.findOne({"name" : "joe", "age" : 20});
{
    "_id" : ObjectId("4b2b9f67a1f631733d917a7c"),
    "name" : "joe",
    "age" : 20
}
> joe.age++;
> db.people.replaceOne({"name" : "joe"}, joe);
E11001 duplicate key on update
```

**发生了什么**：更新时数据库查找匹配 `{"name" : "joe"}` 的文档，**先找到的是 65 岁的 Joe**；它试图用 `joe` 变量替换那个文档，但**集合里已经有一个 `_id` 相同的文档**了，`_id` 必须唯一 → **更新失败**。

**正确做法**：**确保更新总是指定唯一的文档**——最好**用 `_id` 之类唯一 key 去匹配**：

```javascript
> db.people.replaceOne({"_id" : ObjectId("4b2b9f67a1f631733d917a7c")}, joe)
```

> [!tip] 附带好处
> **用 `_id` 做 filter 也更高效**——因为 `_id` 的值构成了集合的**主索引（primary index）** 的基础。主索引与二级索引、以及索引如何影响更新和其他操作，见第 5 章。

##### 3.3.2 Using Update Operators（p59）

**为什么要更新操作符**：通常只需要更新文档的**某些部分**。可以用**原子更新操作符**更新文档中的特定字段。更新操作符是**特殊的 key**，用来指定复杂更新操作，例如**修改、添加或删除 key**，甚至**操纵数组和内嵌文档**。

**示例：网站访问量计数器**

```javascript
{
    "_id" : ObjectId("4b253b067525f35f94b60a31"),
    "url" : "www.example.com",
    "pageviews" : 52
}
```

```javascript
> db.analytics.updateOne({"url" : "www.example.com"},
... {"$inc" : {"pageviews" : 1}})
{ "acknowledged" : true, "matchedCount" : 1, "modifiedCount" : 1 }
> db.analytics.findOne()
{
    "_id" : ObjectId("4b253b067525f35f94b60a31"),
    "url" : "www.example.com",
    "pageviews" : 53
}
```

> [!warning] `_id` 与 `_id` 之外的差别
> **使用操作符时，`_id` 的值不能被修改。**
> 注意括号里的补充：**`_id` 是可以通过整文档替换（whole-document replacement）来修改的。**
> 而**其他任何 key 的值**（**包括其他被唯一索引的 key**）**都可以被修改**。

###### `$set` 修饰符（p59）

`$set` **设置一个字段的值**；**若字段不存在则创建它**。用于更新 schema 或添加用户自定义 key 非常方便。

```javascript
> db.users.findOne()
{
    "_id" : ObjectId("4b253b067525f35f94b60a31"),
    "name" : "joe",
    "age" : 30,
    "sex" : "male",
    "location" : "Wisconsin"
}
> db.users.updateOne({"_id" : ObjectId("4b253b067525f35f94b60a31")},
... {"$set" : {"favorite book" : "War and Peace"}})
> db.users.findOne()
{
    "_id" : ObjectId("4b253b067525f35f94b60a31"),
    "name" : "joe",
    "age" : 30,
    "sex" : "male",
    "location" : "Wisconsin",
    "favorite book" : "War and Peace"
}
```

**`$set` 的三条性质**：

| 性质 | 示例 |
|---|---|
| 改值 | `> db.users.updateOne({"name" : "joe"}, {"$set" : {"favorite book" : "Green Eggs and Ham"}})` |
| **甚至可以改变所修改 key 的类型** | 把 string 改成 array：`> db.users.updateOne({"name" : "joe"}, {"$set" : {"favorite book" : ["Cat's Cradle", "Foundation Trilogy", "Ender's Game"]}})` |
| 删 key 用 **`$unset`** | `> db.users.updateOne({"name" : "joe"}, {"$unset" : {"favorite book" : 1}})` |

**`$set` 可以探入内嵌文档：**

```javascript
> db.blog.posts.updateOne({"author.name" : "joe"},
... {"$set" : {"author.name" : "joe schmoe"}})
> db.blog.posts.findOne()
{
    "_id" : ObjectId("4b253b067525f35f94b60a31"),
    "title" : "A Blog Post",
    "content" : "...",
    "author" : {
        "name" : "joe schmoe",
        "email" : "joe@example.com"
    }
}
```

> [!warning] 头号新手错误（必考）
> **添加、修改、删除 key 时，必须始终使用 `$` 修饰符。** 新手常想这么写：
> ```javascript
> > db.blog.posts.updateOne({"author.name" : "joe"},
> ... {"author.name" : "joe schmoe"})
> ```
> **这会报错。update 文档必须包含更新操作符。**
> 而且这里藏着一段历史：**旧版 CRUD API 不会捕获这类错误**——那时的 update 方法在这种情形下**会直接执行一整个文档替换！**
> **正是这类陷阱导致了新 CRUD API 的诞生。**（与 2.7.2 里 `updateOne` 源码注释中的 "must contain at least one atomic operator" 互相印证）

###### Incrementing and decrementing（p61）

`$inc` 用于**改变已有 key 的值**，或**在 key 不存在时创建新 key**。适用于 **analytics、karma、votes**，或任何**数值会变**的东西。

**弹球游戏示例**：

```javascript
> db.games.insertOne({"game" : "pinball", "user" : "joe"})
> db.games.updateOne({"game" : "pinball", "user" : "joe"},
... {"$inc" : {"score" : 50}})
> db.games.findOne()
{
     "_id" : ObjectId("4b2d75476cc613d5ee930164"),
     "game" : "pinball",
     "user" : "joe",
     "score" : 50
}
> db.games.updateOne({"game" : "pinball", "user" : "joe"},
... {"$inc" : {"score" : 10000}})
> db.games.findOne()
{
     "_id" : ObjectId("4b2d75476cc613d5ee930164"),
     "game" : "pinball",
     "user" : "joe",
     "score" : 10050
}
```

- **`score` key 原本不存在 → 被 `$inc` 创建并设为增量值 50**；已存在且是数值时 → **加上 10000**。
- `$inc` 与 `$set` 相似，但**专为数值增减设计**。

> [!warning] `$inc` 的两条硬约束
> 1. **`$inc` 只能用于 integer、long、double、decimal 类型的值。用在其他任何类型上都会失败**——包括**那些许多语言会自动转型成数字的类型：`null`、布尔、数字字符串**。
> 2. **`$inc` 的值必须是数字**。不能用 string、array 或其他非数字值去自增，否则报 **`Modifier "$inc" allowed for numbers only`** 错误。要改其他类型，用 `$set` 或下面讲的数组操作符。

```javascript
> db.strcounts.insert({"count" : "1"})
WriteResult({ "nInserted" : 1 })
> db.strcounts.update({}, {"$inc" : {"count" : 1}})
WriteResult({
  "nMatched" : 0,
  "nUpserted" : 0,
  "nModified" : 0,
  "writeError" : {
    "code" : 16837,
    "errmsg" : "Cannot apply $inc to a value of non-numeric type.
    {_id: ObjectId('5726c0d36855a935cb57a659')} has the field 'count' of
    non-numeric type String"
  }
})
```

> [!note] 错误码 **`16837`** = 试图对非数值类型应用 `$inc`。

###### Array operators（p63）

数组非常常见且强大：**既是可以按 index 引用的列表，又能兼作集合（set）**。

**（a）Adding elements — `$push`（p63）**

`$push` **在数组存在时把元素加到末尾，数组不存在时创建新数组**。

```javascript
> db.blog.posts.findOne()
{
    "_id" : ObjectId("4b2d75476cc613d5ee930164"),
    "title" : "A blog post",
    "content" : "..."
}
> db.blog.posts.updateOne({"title" : "A blog post"},
... {"$push" : {"comments" :
...     {"name" : "joe", "email" : "joe@example.com",
...     "content" : "nice post."}}})
{ "acknowledged" : true, "matchedCount" : 1, "modifiedCount" : 1 }
> db.blog.posts.findOne()
{
    "_id" : ObjectId("4b2d75476cc613d5ee930164"),
    "title" : "A blog post",
    "content" : "...",
    "comments" : [
        {
            "name" : "joe",
            "email" : "joe@example.com",
            "content" : "nice post."
        }
    ]
}
```

**`$push` 的三个修饰符（MongoDB query language 为部分操作符提供的 modifier）**：

| Modifier | 作用 | 示例 |
|---|---|---|
| **`$each`** | 一次 `$push` 多个值 | `> db.stock.ticker.updateOne({"_id" : "GOOG"},`<br>`... {"$push" : {"hourly" : {"$each" : [562.776, 562.790, 559.123]}}})` |
| **`$slice`** | 限制数组长度，做一个 **"Top N" 列表** | `> db.movies.updateOne({"genre" : "horror"},`<br>`... {"$push" : {"top10" : {"$each" : ["Nightmare on Elm Street", "Saw"],`<br>`...                        "$slice" : -10}}})` |
| **`$sort`** | 在裁剪（trimming）**之前**对数组排序 | 见下方示例 |

`$slice : -10` 的语义：

| 情形 | 结果 |
|---|---|
| push 后数组**不足 10 个元素** | **全部保留** |
| push 后数组**超过 10 个元素** | **只保留最后 10 个** |

> [!tip] `$slice` 的妙用
> 因此 **`$slice` 可以用来在文档中创建队列（queue）**。

`$each` + `$slice` + `$sort` 组合：

```javascript
> db.movies.updateOne({"genre" : "horror"},
... {"$push" : {"top10" : {"$each" : [{"name" : "Nightmare on Elm Street",
...                                    "rating" : 6.6},
...                                   {"name" : "Saw", "rating" : 4.3}],
...                        "$slice" : -10,
...                        "$sort" : {"rating" : -1}}}})
```

这会对数组中的所有对象**按 `rating` 字段排序，然后保留前 10 个**。

> [!warning] 组合规则
> **必须包含 `$each`；不能只用 `$push` 去 `$slice` 或 `$sort` 一个数组。**

**（b）Using arrays as sets — `$ne` / `$addToSet`（p64）**

| 方案 | 写法 | 适用 |
|---|---|---|
| `$ne` + `$push` | `> db.papers.updateOne({"authors cited" : {"$ne" : "Richie"}},`<br>`... {$push : {"authors cited" : "Richie"}})` | 只在元素**不存在时**添加 |
| **`$addToSet`** | `> db.users.updateOne({"_id" : ObjectId("4b2d75476cc613d5ee930164")},`<br>`... {"$addToSet" : {"emails" : "joe@gmail.com"}})`<br>`{ "acknowledged" : true, "matchedCount" : 1, "modifiedCount" : 0 }` | **`$ne` 搞不定的场合**，或**`$addToSet` 更能表达意图的场合** |

- `modifiedCount : 0` 说明**已存在的值不会被重复加入**。加入新值才返回 `modifiedCount : 1`。

**`$addToSet` + `$each`：一次添加多个唯一值——这是 `$ne`/`$push` 组合做不到的。**

```javascript
> db.users.updateOne({"_id" : ObjectId("4b2d75476cc613d5ee930164")},
... {"$addToSet" : {"emails" : {"$each" :
...     ["joe@php.net", "joe@example.com", "joe@python.org"]}}})
{ "acknowledged" : true, "matchedCount" : 1, "modifiedCount" : 1 }
> db.users.findOne({"_id" : ObjectId("4b2d75476cc613d5ee930164")})
{
    "_id" : ObjectId("4b2d75476cc613d5ee930164"),
    "username" : "joe",
    "emails" : [
        "joe@example.com",
        "joe@gmail.com",
        "joe@yahoo.com",
        "joe@hotmail.com"
        "joe@php.net"
        "joe@python.org"
    ]
}
```

> [!info] 原文笔误标注
> 上面这段 p66 的输出中，`"joe@hotmail.com"`、`"joe@php.net"` 两行**末尾缺少逗号**（`"joe@python.org"` 是最后一项本可无逗号）。**这是原文排版笔误**，实际 shell 输出的数组是合法的。

**（c）Removing elements — `$pop` / `$pull`（p66）**

| 操作符 | 语义 |
|---|---|
| `{"$pop" : {"key" : 1}}` | 从数组**末尾**移除一个元素 |
| `{"$pop" : {"key" : -1}}` | 从数组**开头**移除一个元素 |
| **`$pull`** | 按**给定条件**移除数组中匹配的元素（而不是按位置） |

```javascript
> db.lists.insertOne({"todo" : ["dishes", "laundry", "dry cleaning"]})
> db.lists.updateOne({}, {"$pull" : {"todo" : "laundry"}})
> db.lists.findOne()
{
    "_id" : ObjectId("4b2d75476cc613d5ee930164"),
    "todo" : [
        "dishes",
        "dry cleaning"
    ]
}
```

> [!warning] `$pull` 会删掉**所有**匹配元素，不是一个
> 如果数组是 `[1, 1, 2, 1]` 并 pull 掉 `1`，**结果只剩单元素数组 `[2]`**。

> [!warning] 数组操作符的类型限制
> **数组操作符只能用在值为数组的 key 上。** 例如**不能 push 到一个整数、不能从字符串 pop**。要改标量值，用 **`$set` 或 `$inc`**。

**（d）Positional array modifications（p67）**

两种操纵数组中元素的方式：**按位置**或**用位置操作符（`the $ character`）**。

- 数组**使用 0-based 索引**，元素的索引可以**像文档 key 一样**被选中：

```javascript
> db.blog.updateOne({"post" : post_id},
... {"$inc" : {"comments.0.votes" : 1}})
```

- **多数情况下，不先查询并检查文档，我们并不知道要修改数组的哪个 index**。为此 MongoDB 提供了**位置操作符 `$`**：它会**推断查询文档匹配到了数组的哪个元素，并更新那个元素**。

```javascript
> db.blog.updateOne({"comments.author" : "John"},
... {"$set" : {"comments.$.author" : "Jim"}})
```

> [!warning] 位置操作符的局限（易错）
> **位置操作符只更新第一个匹配项。** 因此如果 John 留了不止一条评论，**只有他留的第一条评论的名字会被改掉**。
> → 这正是下面 `arrayFilters` 诞生的原因。

**（e）Updates using array filters（p68）**

**MongoDB 3.6** 引入了另一种更新单个数组元素的选项：**`arrayFilters`**，使我们能修改**匹配特定条件的数组元素**。

```javascript
db.blog.updateOne(
   {"post" : post_id },
   { $set: { "comments.$[elem].hidden" : true } },
   {
     arrayFilters: [ { "elem.votes": { $lte: -5 } } ]
   }
)
```

- 这条命令把 **`elem` 定义为 `comments` 数组中每个匹配元素的标识符**。
- 如果 `elem` 标识的那条评论的 `votes` 值 **≤ -5**，就会给该 `comments` 文档**添加一个 `hidden` 字段并设为 `true`**。

> [!note] 三兄弟对比（复习用）
> | 手段 | 能命中 | 引入版本 |
> |---|---|---|
> | `comments.0.votes` | 固定下标 | 早期 |
> | `comments.$.author` | **第一个**匹配的元素 | 早期 |
> | `comments.$[elem].xxx` + `arrayFilters` | **所有**满足 arrayFilters 的元素 | **3.6** |

##### 3.3.3 Upserts（p68）

**定义**：upsert 是一种特殊类型的 update。

- **如果找不到匹配 filter 的文档 → 用 criteria 文档与 update 文档组合创建新文档。**
- **如果找到了匹配文档 → 正常更新。**
- **好处**：**可以免去给集合"播种（seed）"的需要**——同一份代码既能创建又能更新文档。

**不用 upsert 的写法（p69，反面教材）**：

```javascript
// check if we have an entry for this page
blog = db.analytics.findOne({url : "/blog"})
// if we do, add one to the number of views and save
if (blog) {
  blog.pageviews++;
  db.analytics.save(blog);
}
// otherwise, create a new document for this page
else {
  db.analytics.insertOne({url : "/blog", pageviews : 1})
}
```

**它的三个问题**：

1. 每有人访问就**往数据库往返一次**（查询），外加发一次 update 或 insert。
2. **多进程运行时存在竞态条件**：同一个 URL **可能被插入多个文档**。
3. 代码量大。

**用 upsert**：`updateOne` / `updateMany` 的**第三个参数是 options 文档**，可在这里指定：

```javascript
> db.analytics.updateOne({"url" : "/blog"}, {"$inc" : {"pageviews" : 1}},
... {"upsert" : true})
```

> [!tip] 一行顶一大段
> **这一行做的和上面那段代码完全一样，只是更快而且是原子的！**
> 新文档的创建方式：**以 criteria 文档为基础，再对其应用 modifier 文档。**

**"以 criteria 为基础并应用 modifier" 的具体含义**：

```javascript
> db.users.updateOne({"rep" : 25}, {"$inc" : {"rep" : 3}}, {"upsert" : true})
WriteResult({
    "acknowledged" : true,
    "matchedCount" : 0,
    "modifiedCount" : 0,
    "upsertedId" : ObjectId("5a93b07aaea1cb8780a4cf72")
})
> db.users.findOne({"_id" : ObjectId("5727b2a7223502483c7f3acd")} )
{ "_id" : ObjectId("5727b2a7223502483c7f3acd"), "rep" : 28 }
```

- upsert **先创建 `rep` 为 25 的新文档**，然后**加 3** → 得到 `rep : 28`。
- 若没指定 upsert 选项，`{"rep" : 25}` 匹配不到任何文档 → **什么都不发生**。

> [!warning] 易错点：再跑一次会创建新文档
> 如果**用同样的 criterion `{"rep" : 25}` 再跑一次 upsert，它会创建另一个新文档**——因为这个 criterion **匹配不到集合里那个唯一的文档**（它的 `rep` 已经是 28 了）。
> 说明书为了演示，这里 **第二个 `findOne` 用的 `_id`（`5727b2a7223502483c7f3acd`）与 upsert 返回的 `upsertedId`（`5a93b07aaea1cb8780a4cf72`）不一致**——**原文此处存在前后不一致（疑为笔误）**，理解机制即可。

**`$setOnInsert`（p70）**：

- 用途：**有些字段需要在文档被创建时设置，但在后续更新时不改变。**
- 语义：**只在文档被插入时**设置字段值。

```javascript
> db.users.updateOne({}, {"$setOnInsert" : {"createdAt" : new Date()}},
... {"upsert" : true})
{
    "acknowledged" : true,
    "matchedCount" : 0,
    "modifiedCount" : 0,
    "upsertedId" : ObjectId("5727b4ac223502483c7f3ace")
}
> db.users.findOne()
{
    "_id" : ObjectId("5727b4ac223502483c7f3ace"),
    "createdAt" : ISODate("2016-05-02T20:12:28.640Z")
}
> db.users.updateOne({}, {"$setOnInsert" : {"createdAt" : new Date()}},
... {"upsert" : true})
{ "acknowledged" : true, "matchedCount" : 1, "modifiedCount" : 0 }
> db.users.findOne()
{
    "_id" : ObjectId("5727b4ac223502483c7f3ace"),
    "createdAt" : ISODate("2016-05-02T20:12:28.640Z")
}
```

- 第二次运行：**匹配到了已有文档 → 没有插入 → `createdAt` 不变**（`modifiedCount : 0`）。

> [!note] `createdAt` 其实常常不需要
> 书中提醒：**一般你不需要维护 `createdAt` 字段，因为 ObjectIds 本身就包含了文档的创建时间戳**（回顾 2.6.5）。
> 不过 `$setOnInsert` 在**创建 padding（填充）、初始化计数器、以及不使用 ObjectIds 的集合**上仍然有用。

**The save shell helper（p70）**

- `save` 是一个 **shell 函数**（注意：不是 CRUD API 的一部分）：文档不存在则插入，存在则更新。**只接受一个参数：一个文档。**
- 判断逻辑：**若文档含 `_id` key → 执行 upsert；否则 → 执行 insert。**
- 本质：**只是一个便利函数**，方便程序员在 shell 里快速改文档。

```javascript
> var x = db.testcol.findOne()
> x.num = 42
42
> db.testcol.save(x)
```

不用 `save` 的话最后一行会更啰嗦：

```javascript
db.testcol.replaceOne({"_id" : x._id}, x)
```

##### 3.3.4 Updating Multiple Documents（p71）

- **`updateOne` 只更新找到的第一个匹配 filter 的文档**；**其余匹配文档保持原样**。
- **`updateMany`** 修改**所有**匹配 filter 的文档，**语义与 `updateOne` 相同、参数相同，唯一区别是可能被修改的文档数量**。

> [!tip] `updateMany` 的典型用途
> **执行 schema 迁移**，或**向特定用户群推出新功能**。

```javascript
> db.users.insertMany([
... {birthday: "10/13/1978"},
... {birthday: "10/13/1978"},
... {birthday: "10/13/1978"}])
{
    "acknowledged" : true,
    "insertedIds" : [
        ObjectId("5727d6fc6855a935cb57a65b"),
        ObjectId("5727d6fc6855a935cb57a65c"),
        ObjectId("5727d6fc6855a935cb57a65d")
    ]
}
> db.users.updateMany({"birthday" : "10/13/1978"},
... {"$set" : {"gift" : "Happy Birthday!"}})
{ "acknowledged" : true, "matchedCount" : 3, "modifiedCount" : 3 }
```

##### 3.3.5 Returning Updated Documents（p71）

**为什么需要**：某些场景下**必须返回被修改的文档**。

| 时代 | 方法 | 评价 |
|---|---|---|
| 早期 MongoDB | **`findAndModify`** | 适合操纵队列以及其他需要 **get-and-set 式原子性** 的操作；但**容易用错**，因为它是一个复杂方法，**把 delete / replace / update（含 upserts）三类操作的功能合在了一起** |
| **MongoDB 3.2** | 新增三个集合方法：`findOneAndDelete`、`findOneAndReplace`、`findOneAndUpdate` | **语义更容易学习和记忆**；与 `updateOne` 等的**主要区别在于能原子地取回被修改文档的值** |
| **MongoDB 4.2** | **扩展 `findOneAndUpdate` 使其接受聚合管道作为 update** | 管道可含这些 stage：**`$addFields`（别名 `$set`）、`$project`（别名 `$unset`）、`$replaceRoot`（别名 `$replaceWith`）** |

**经典场景：进程队列（p72）**

文档形如：

```javascript
{
    "_id" : ObjectId(),
    "status" : "state",
    "priority" : N
}
```

`status` 取值：`READY` / `RUNNING` / `DONE`。需求：**找到 `READY` 状态中 priority 最高的 job，跑 `process` 函数，然后把状态改成 `DONE`。**

**天真的写法（有竞态）**：

```javascript
var cursor = db.processes.find({"status" : "READY"});
ps = cursor.sort({"priority" : -1}).limit(1).next();
db.processes.updateOne({"_id" : ps._id}, {"$set" : {"status" : "RUNNING"}});
do_something(ps);
db.processes.updateOne({"_id" : ps._id}, {"$set" : {"status" : "DONE"}});
```

> [!warning] 竞态分析（必考）
> 假设两个线程。若线程 A 取出文档后、把状态改成 `RUNNING` **之前**，线程 B 又取出了**同一个文档** → **两个线程会跑同一个进程**。
> 可以在 update 查询里顺便检查结果来避免，但**代码变得复杂**：

```javascript
var cursor = db.processes.find({"status" : "READY"});
cursor.sort({"priority" : -1}).limit(1);
while ((ps = cursor.next()) != null) {
    var result = db.processes.updateOne({"_id" : ps._id, "status" : "READY"},
                              {"$set" : {"status" : "RUNNING"}});
    if (result.modifiedCount === 1) {
        do_something(ps);
        db.processes.updateOne({"_id" : ps._id}, {"$set" : {"status" : "DONE"}});
        break;
    }
    cursor = db.processes.find({"status" : "READY"});
    cursor.sort({"priority" : -1}).limit(1);
}
```

而且**视时序而定，一个线程可能干完全部活，另一个线程白跟着跑**：线程 A 总是先抢到进程，B 试图抢同一个、失败，于是所有活都留给 A。

**正解：`findOneAndUpdate` —— 在单个操作里既返回该项又更新它。**

```javascript
> db.processes.findOneAndUpdate({"status" : "READY"},
... {"$set" : {"status" : "RUNNING"}},
... {"sort" : {"priority" : -1}})
{
    "_id" : ObjectId("4b3e7a18005cab32be6291f7"),
    "priority" : 1,
    "status" : "READY"
}
```

> [!warning] 反直觉默认行为（易错）
> 返回文档里 `status` 仍是 **`READY`** —— 因为 **`findOneAndUpdate` 默认返回文档被修改【之前】的状态**。
> 要返回**更新后**的文档，得在 **options 文档（第三个参数）** 里把 **`returnNewDocument`** 设为 **`true`**：

```javascript
> db.processes.findOneAndUpdate({"status" : "READY"},
... {"$set" : {"status" : "RUNNING"}},
... {"sort" : {"priority" : -1},
...  "returnNewDocument": true})
{
    "_id" : ObjectId("4b3e7a18005cab32be6291f7"),
    "priority" : 1,
    "status" : "RUNNING"
}
```

最终程序变成：

```javascript
ps = db.processes.findOneAndUpdate({"status" : "READY"},
                                   {"$set" : {"status" : "RUNNING"}},
                                   {"sort" : {"priority" : -1},
                                    "returnNewDocument": true})
do_something(ps)
db.process.updateOne({"_id" : ps._id}, {"$set" : {"status" : "DONE"}})
```

**另外两个方法**：

| 方法 | 参数 | 返回值 |
|---|---|---|
| **`findOneAndReplace`** | 参数相同 | 依据 `returnNewDocument` 返回**替换前或替换后**匹配 filter 的文档 |
| **`findOneAndDelete`** | **不接受 update 文档**；且只有另外两者的**一部分 options** | **返回被删除的文档** |

> [!question] 第 3 章自测
> 1. 单文档大小上限？单条消息上限？怎么看文档的 BSON 字节数？
> 2. `insertMany` 的 ordered = true / false 在出错时分别留下哪些文档？`nInserted` 各是多少？
> 3. `replaceOne` 造成重复 `_id` 的错误码是什么？怎么避免？
> 4. update 文档**必须**包含什么？老版本 API 在这种情况下会做什么坏事？
> 5. `$inc` 能用于哪些类型？对字符串 `"1"` 应用的错误码？
> 6. 想维护"最近 10 条 / Top N"用什么组合？`$slice` 与 `$sort` 能否脱离 `$each` 单独用？
> 7. 位置操作符 `$` 的局限是什么？3.6 用什么解决？
> 8. upsert 新文档是怎么构造出来的？`$setOnInsert` 解决什么问题？
> 9. `findOneAndUpdate` 默认返回修改前还是修改后？怎么切换？
> 10. 为什么通常不用 `createdAt` 字段？

---

### 第 4 章 Querying（p75）

> [!tip] 本章定位
> 三大块：**① `$` 条件符**（范围、集合包含、不等式…）→ **② 游标**（database cursor **惰性**返回批量文档）→ **③ 游标元操作**（skip / limit / sort）。
> 本章是全书被引用最多的一章——第 5 章的 **索引**、第 7 章的 **聚合框架** 全都建立在第 4 章的查询语法之上。

#### 4.1 Introduction to find（p75）

- `find` 用来执行查询，返回集合中文档的**一个子集**（从空集到整个集合不等）。
- **返回哪些文档由 `find` 的第一个参数决定**——一个**指定查询条件（query criteria）的文档**。

| 情形 | 行为 |
|---|---|
| **空查询文档 `{}`** | 匹配集合中**所有**文档 |
| **不给查询文档** | **默认为 `{}`** |

```javascript
> db.c.find()        // 匹配集合 c 中的每个文档（并批量返回）
```

- 往查询文档里加 key/value 对就开始限制搜索范围。
- **匹配规则很直观**：数字匹配数字、布尔匹配布尔、字符串匹配字符串。

```javascript
> db.users.find({"age" : 27})
> db.users.find({"username" : "joe"})
```

**多条件是 AND**：

```javascript
> db.users.find({"username" : "joe", "age" : 27})
```

多个 key/value 对被解释为 **"condition1 AND condition2 AND … AND conditionN"**（即查找 username 为 joe **且** age 为 27 的用户）。

##### 4.1.1 Specifying Which Keys to Return（p76）

**第二个参数**：指定想要哪些 key。

> [!note] 为什么要做投影（projection）
> 它**同时**减少：① **通过网络传输的数据量**；② **客户端解码文档所花的时间和内存**。

```javascript
> db.users.find({}, {"username" : 1, "email" : 1})
{
    "_id" : ObjectId("4ba0f0dfd22aa494fd523620"),
    "username" : "joe",
    "email" : "joe@example.com"
}
```

**排除特定 key（值为 0）**：

```javascript
> db.users.find({}, {"fatal_weakness" : 0})
> db.users.find({}, {"username" : 1, "_id" : 0})
{
    "username" : "joe",
}
```

> [!warning] 易错点：`_id` 默认一定返回
> 从上面的输出可以看到，**即使没有明确请求，`_id` key 也会默认返回**。
> 想要去掉，必须**显式写 `"_id" : 0`**。

##### 4.1.2 Limitations（p77）

**核心限制**：**查询文档的值，对数据库而言必须是常量**（在你自己的代码里可以是普通变量）。

- 也就是说，**不能引用文档中另一个 key 的值**。
- 例如库存场景，同时有 `in_stock` 和 `num_sold` 两个 key，**不能**这样比较它们的值：

```javascript
> db.stock.find({"in_stock" : "this.num_sold"}) // doesn't work
```

| 可行方案 | 说明 |
|---|---|
| `$where` 查询（见 p65） | 能做，但代价高 |
| **重构文档（推荐）** | 通常**通过稍微重构文档能获得更好的性能**，让"普通"查询就够用 |

**推荐重构示例**：改用 `initial_stock` 与 `in_stock` 两个 key，**每次有人买东西就把 `in_stock` 减 1**，最后用一个简单查询查出哪些商品缺货：

```javascript
> db.stock.find({"in_stock" : 0})
```

#### 4.2 Query Criteria（p77）

查询可以超越精确匹配，匹配更复杂的条件：**范围（ranges）、OR 子句、取反（negation）**。

##### 4.2.1 Query Conditionals（p77）

**四个比较操作符**：

| 操作符 | 对应符号 |
|---|---|
| **`$lt`** | `<` |
| **`$lte`** | `<=` |
| **`$gt`** | `>` |
| **`$gte`** | `>=` |

**组合成范围查询**：

```javascript
> db.users.find({"age" : {"$gte" : 18, "$lte" : 30}})
```

这会找出所有 `age` 字段 **≥ 18 且 ≤ 30** 的文档。

> [!tip] 日期范围查询为什么是常态
> 这类范围查询**对日期特别有用**。例如查 2007-01-01 之前注册的人：
> ```javascript
> > start = new Date("01/01/2007")
> > db.users.find({"registered" : {"$lt" : start}})
> ```
> 原因：**日期以毫秒精度存储**，所以**精确匹配往往没什么用**。你通常想要**一整天、一整周或一整月** → **范围查询成为必需**。

**不等：`$ne`（not equal）**：

```javascript
> db.users.find({"username" : {"$ne" : "joe"}})
```

- **`$ne` 可以用于任何类型。**

##### 4.2.2 OR Queries（p78）

**两种 OR 的分工**：

| 操作符 | 适用范围 |
|---|---|
| **`$in`** | 查询**单个 key** 的多种取值 |
| **`$or`** | 更通用，可查询**跨多个 key** 的任意给定值 |

```javascript
> db.raffle.find({"ticket_no" : {"$in" : [725, 542, 390]}})
```

> [!note] `$in` 的两个灵活之处
> 1. **允许指定不同类型的 criteria 以及不同类型的值**。例如正在把 schema 从 user ID 迁移到 username 时，可以同时查两者：
>    `> db.users.find({"user_id" : {"$in" : [12345, "joe"]}})`
>    → 匹配 `user_id` 为 `12345` 的文档**和** `user_id` 为 `"joe"` 的文档。
> 2. **单值数组的 `$in` 等价于直接匹配**：`{ticket_no : {$in : [725]}}` 与 `{ticket_no : 725}` 匹配同样的文档。

**`$nin` = `$in` 的反面**：返回**不匹配数组中任何 criteria** 的文档。

```javascript
> db.raffle.find({"ticket_no" : {"$nin" : [725, 542, 390]}})
```

**`$or`：跨 key 的 OR**。`$or` 接受**一个可能的 criteria 数组**：

```javascript
> db.raffle.find({"$or" : [{"ticket_no" : 725}, {"winner" : true}]})
```

**`$or` 可以互相嵌套其他条件符**：

```javascript
> db.raffle.find({"$or" : [{"ticket_no" : {"$in" : [725, 542, 390]}},
...                        {"winner" : true}]})
```

> [!warning] 性能优化要点（反直觉，易错）
> | 查询类型 | 最优写法原则 |
> |---|---|
> | **普通 AND 型查询** | 你希望**用尽可能少的参数把结果范围收得尽可能窄** |
> | **OR 型查询** | **正相反**：**前面的参数匹配到尽可能多的文档时效率最高** |
>
> 另有一条硬结论：**虽然 `$or` 总能工作，但只要能用 `$in` 就用 `$in`**——因为**查询优化器处理 `$in` 更高效**。

##### 4.2.3 $not（p79）

**`$not` 是一个元条件符（metaconditional）**：**可以施加在任何其他条件之上。**

先引出一个例子 **`$mod`（取模操作符）**：查询那些"值除以第一个给定值后余数为第二个给定值"的 key。

```javascript
> db.users.find({"id_num" : {"$mod" : [5, 1]}})
```

返回 `id_num` 为 **1, 6, 11, 16 …** 的用户。要反过来取 `2, 3, 4, 5, 7, 8, 9, 10, 12 …`，就用 `$not`：

```javascript
> db.users.find({"id_num" : {"$not" : {"$mod" : [5, 1]}}})
```

> [!tip] `$not` 的另一个高价值用途
> **与正则表达式配合，找出所有不匹配某个模式的文档**（正则用法见 p58 "Regular Expressions"）。

#### 4.3 Type-Specific Queries（p79）

第 2 章讲过 MongoDB 文档里可以用很多类型，**其中一些类型在查询时有特殊行为**。

##### 4.3.1 null（p79）

**`null` 的行为有点奇怪——它是一个双重语义陷阱。**

```javascript
> db.c.find()
{ "_id" : ObjectId("4ba0f0dfd22aa494fd523621"), "y" : null }
{ "_id" : ObjectId("4ba0f0dfd22aa494fd523622"), "y" : 1 }
{ "_id" : ObjectId("4ba0f148d22aa494fd523623"), "y" : 2 }
> db.c.find({"y" : null})
{ "_id" : ObjectId("4ba0f0dfd22aa494fd523621"), "y" : null }
```

到这里都符合预期。**但是：**

```javascript
> db.c.find({"z" : null})
{ "_id" : ObjectId("4ba0f0dfd22aa494fd523621"), "y" : null }
{ "_id" : ObjectId("4ba0f0dfd22aa494fd523622"), "y" : 1 }
{ "_id" : ObjectId("4ba0f148d22aa494fd523623"), "y" : 2 }
```

> [!warning] 头号陷阱：`null` 也匹配"不存在"
> **`null` 不仅能匹配自身，也能匹配"字段不存在"。**
> 因此**查询某个 key 的值为 `null`，会返回所有【缺少该 key】的文档**（上例三个文档都没有 `z`，于是全部返回）。
>
> **只想找值真正为 `null` 的 key** → 用 **`$exists`** 组合校验：
> ```javascript
> > db.c.find({"z" : {"$eq" : null, "$exists" : true}})
> ```

##### 4.3.2 Regular Expressions（p80）

**`$regex`** 为查询中的字符串模式匹配提供正则表达式能力。

```javascript
> db.users.find( {"name" : {"$regex" : /joe/i } })
> db.users.find({"name" : /joey?/i})
```

- **正则标志（如 `i`）允许但不是必需**。
- 上例分别实现：大小写不敏感匹配 "Joe"/"joe"；以及匹配 joey / joe 的各种大小写。

> [!note] 引擎与调试建议
> MongoDB 使用 **PCRE（Perl Compatible Regular Expression）库**匹配正则；**PCRE 允许的任何正则语法在 MongoDB 里都允许**。
> 建议：**在 JavaScript shell 里先验证语法**，确认它匹配的是你以为的东西，再放到查询里用。

> [!warning] 正则与 **索引**（重点，几乎必考）
> 1. MongoDB **可以为【前缀】正则表达式**（如 `/^joey/`）**利用索引**。
> 2. **索引不能用于大小写不敏感的搜索**（`/^joey/i`）。
> 3. 什么叫"前缀表达式"：**以插入符 `^` 或左锚 `\A` 开头**。
> 4. 工作机理：**如果是大小写敏感的查询，且该字段上存在索引，那么匹配可以针对索引中的值进行；如果它还是前缀表达式，那么搜索可以被限制在该前缀在索引中形成的那个范围内。**

**正則可以匹配自身**（虽然很少有人往库里插正则）：

```javascript
> db.foo.insertOne({"bar" : /baz/})
> db.foo.find({"bar" : /baz/})
{
    "_id" : ObjectId("4b23c3ca7525f35f94b60a2d"),
    "bar" : /baz/
}
```

##### 4.3.3 Querying Arrays（p81）

**设计目标**：查询数组元素的行为**被设计成与查询标量一致**。

```javascript
> db.food.insertOne({"fruit" : ["apple", "banana", "peach"]})
> db.food.find({"fruit" : "banana"})      // 成功匹配
```

> [!note] 心智模型
> 可以像面对这样一个（非法的）文档那样去理解：`{"fruit" : "apple", "fruit" : "banana", "fruit" : "peach"}`。

**`$all`：按多个元素匹配数组**

```javascript
> db.food.insertOne({"_id" : 1, "fruit" : ["apple", "banana", "peach"]})
> db.food.insertOne({"_id" : 2, "fruit" : ["apple", "kumquat", "orange"]})
> db.food.insertOne({"_id" : 3, "fruit" : ["cherry", "banana", "apple"]})
> db.food.find({fruit : {$all : ["apple", "banana"]}})
{"_id" : 1, "fruit" : ["apple", "banana", "peach"]}
{"_id" : 3, "fruit" : ["cherry", "banana", "apple"]}
```

| 要点 | 说明 |
|---|---|
| **顺序无关** | 注意第二条结果里 `banana` 排在 `apple` 前面，照样匹配 |
| 单元素退化 | `{$all : ['apple']}` 与 `{fruit : 'apple'}` 匹配同样的文档 |

**精确匹配整个数组**：能匹配，但**缺一个元素或多一个元素都匹配不上**。

```javascript
> db.food.find({"fruit" : ["apple", "banana", "peach"]})   // 匹配 _id 为 1 的
> db.food.find({"fruit" : ["apple", "banana"]})            // 不匹配
> db.food.find({"fruit" : ["banana", "apple", "peach"]})   // 也不匹配
```

> [!question] 开启下一个小节的自测
> 想按**数组下标**查询某个特定元素怎么办？（答：用 **`key.index`** 语法，见下一段。）

**按下标查询：`key.index` 语法**

```javascript
> db.food.find({"fruit.2" : "peach"})
```

> [!note] 数组**始终**是 0-indexed，所以上面匹配的是**第三个**数组元素是否等于 `"peach"`。

**`$size`：按数组长度查询**

```javascript
> db.food.find({"fruit" : {"$size" : 3}})
```

> [!warning] `$size` 的限制（必考）
> **常见需求是查某个【长度范围】。但 `$size` 不能与另一个 `$` 条件（本例中是 `$gt`）组合使用。**
> **变通方案：给文档加一个 `size` key**，每次往数组里加元素就 `$inc` 它的值。

改进前：

```javascript
> db.food.update(criteria, {"$push" : {"fruit" : "strawberry"}})
```

改进后：

```javascript
> db.food.update(criteria,
... {"$push" : {"fruit" : "strawberry"}, "$inc" : {"size" : 1}})
```

- **自增非常快，性能损耗可以忽略**。
- 于是可以这样查：`> db.food.find({"size" : {"$gt" : 3}})`
- **局限**：这个技巧**在 `$addToSet` 操作符下不太好使**（因为可能没真的加进去）。

**`$slice`（投影版，注意与 `$push` 的 modifier 版区分）**

回顾：`find` 的**可选第二个参数**指定要返回哪些 key。**特殊的 `$slice` 操作符**可用于**返回某个数组 key 的元素子集**。

```javascript
> db.blog.posts.findOne(criteria, {"comments" : {"$slice" : 10}})    // 前 10 条评论
> db.blog.posts.findOne(criteria, {"comments" : {"$slice" : -10}})   // 后 10 条评论
> db.blog.posts.findOne(criteria, {"comments" : {"$slice" : [23, 10]}})
```

- `[23, 10]` 形式：**跳过前 23 个元素，返回第 24 到第 33 个**。若数组**不足 33 个元素，则能返回多少返回多少**。

> [!warning] `$slice` 与其他投影规则不一致（反直觉）
> **除非另行指定，使用 `$slice` 时文档中的【所有 key】都会被返回。**
> 这一点**与其他 key 指定符不同**——后者会抑制未被提及的 key。

示例：对上面那个 blog 文档取最后一条评论：

```javascript
> db.blog.posts.findOne(criteria, {"comments" : {"$slice" : -1}})
{
    "_id" : ObjectId("4b2d75476cc613d5ee930164"),
    "title" : "A blog post",
    "content" : "...",
    "comments" : [
        {
            "name" : "bob",
            "email" : "bob@example.com",
            "content" : "good post."
        }
    ]
}
```

注意 **`title` 和 `content` 依然被返回**，尽管它们**没有显式包含在 key 指定符里**。

**Returning a matching array element（返回匹配的那个数组元素）**

- `$slice` 适用于**已知 index** 的情形；但有时你想要的是**匹配你条件的那个数组元素** —— 用 **`$` 操作符**返回匹配元素：

```javascript
> db.blog.posts.find({"comments.name" : "bob"}, {"comments.$" : 1})
{
    "_id" : ObjectId("4b2d75476cc613d5ee930164"),
    "comments" : [
        {
            "name" : "bob",
            "email" : "bob@example.com",
            "content" : "good post."
        }
    ]
}
```

> [!warning] 只返回每个文档的第一个匹配项
> 如果 Bob 在这篇 post 上留了多条评论，**只有 `comments` 数组中的第一条会被返回**。（与更新时的位置操作符 `$` 同样的限制。）

**Array and range query interactions（数组与范围查询的交互 —— 本小节是全书最"坑"的一节）**

规则对比：

| 情形 | 匹配规则 |
|---|---|
| **标量（非数组元素）** | **必须满足查询 criteria 的每一个子句**。例如 `{"x" : {"$gt" : 10, "$lt" : 20}}` 要求 `x` **同时** > 10 且 < 20 |
| **数组字段** | 只要**存在满足 criteria 每个部分的数组元素**即算匹配，**但每个查询子句可以匹配不同的数组元素！** |

**示例（必背）**：

```javascript
{"x" : 5}
{"x" : 15}
{"x" : 25}
{"x" : [5, 25]}
```

天真期望：`db.test.find({"x" : {"$gt" : 10, "$lt" : 20}})` 应返回 `{"x" : 15}`。实际返回**两个**：

```javascript
> db.test.find({"x" : {"$gt" : 10, "$lt" : 20}})
{"x" : 15}
{"x" : [5, 25]}
```

> [!warning] 为什么 `[5, 25]` 会被返回？
> **5 和 25 都不在 10 到 20 之间**，但文档被返回了，因为 **25 匹配第一个子句（> 10），而 5 匹配第二个子句（< 20）**。
> 结论：**这使得针对数组的范围查询基本上无用——任何多元素数组都能被某个范围匹配上。**

**两种获得预期行为的办法**：

**方案 A：`$elemMatch`** —— 强制 MongoDB 用**同一个数组元素**去比较两个子句。

```javascript
> db.test.find({"x" : {"$elemMatch" : {"$gt" : 10, "$lt" : 20}}})
> // no results
```

> [!warning] `$elemMatch` 的代价（易错）
> **但问题是 `$elemMatch` 不会匹配非数组元素**：上例中 `{"x" : 15}` **不再匹配**，因为它的 `x` 字段**不是数组**。
> 书中评价：**你应该有充足的理由才在同一个字段里混用数组和标量值；很多用例并不需要混用。对于那些用例，`$elemMatch` 为数组元素上的范围查询提供了很好的解决方案。**

**方案 B：索引 + `min` / `max`**（前提：**查询字段上有索引**，见第 5 章）

```javascript
> db.test.find({"x" : {"$gt" : 10, "$lt" : 20}}).min({"x" : 10}).max({"x" : 20})
{"x" : 15}
```

- 现在**只遍历索引中 10 到 20 的部分**，因而**漏掉 5 和 25 的条目**。
- 限制：**只有在你在查询的字段上有索引时才能使用 `min` 和 `max`，而且必须把索引的所有字段都传给 `min` 和 `max`。**

> [!note] 为什么推荐用 min/max
> **在查询可能包含数组的文档上的范围时，使用 min 和 max 通常是个好主意。**
> 因为**数组上的 `$gt`/`$lt` 查询的索引边界（index bounds）是低效的**——它**基本上接受任何值，因此会搜索每一个索引条目，而不只是范围内的那些**。

##### 4.3.4 Querying on Embedded Documents（p85）

**两种方式**：查询**整个内嵌文档**，或查询**它内部的单个 key/value 对**。

**方式一：整个内嵌文档查询 —— 与普通查询工作方式完全相同**

```javascript
{
    "name" : {
        "first" : "Joe",
        "last" : "Schmoe"
    },
    "age" : 45
}
```

```javascript
> db.people.find({"name" : {"first" : "Joe", "last" : "Schmoe"}})
```

> [!warning] 全子文档查询的两个致命缺点（必考）
> 1. **必须完全匹配子文档**。如果 Joe 决定加一个 middle name 字段，**这个查询会瞬间失效**——它不再匹配整个内嵌文档了！
> 2. **顺序敏感**：`{"last" : "Schmoe", "first" : "Joe"}` **不会**匹配。

**方式二（推荐）：点号表示法查询特定 key**

```javascript
> db.people.find({"name.first" : "Joe", "name.last" : "Schmoe"})
```

- 现在**即使 Joe 加了更多 key，这个查询仍然能匹配他的 first 和 last name**。

> [!note] 为什么.insert 的文档不能含 `.`
> **点号表示法是查询文档与其他类型文档之间的主要区别。** 查询文档**可以包含点，点意味着"探入一个内嵌文档"**。
> **也正是点号表示法，导致【要被插入的文档】不能包含 `.` 字符。**
> 常见踩坑场景：**试图把 URL 当作 key 保存**。变通办法之一：**在插入前或取出后总是做一次全局替换**，用一个**在 URL 中不合法的字符**去替换点号。

**更复杂的场景：`$elemMatch` 的正确用法（p86）**

假设 blog post 模型如下，我们想**找出 Joe 写的、且评分至少为 5 的评论**：

```javascript
> db.blog.find()
{
    "content" : "...",
    "comments" : [
        {
            "author" : "joe",
            "score" : 3,
            "comment" : "nice post"
        },
        {
            "author" : "mary",
            "score" : 6,
            "comment" : "terrible post"
        }
    ]
}
```

**两种错误写法**：

| 错误写法 | 为什么错 |
|---|---|
| `db.blog.find({"comments" : {"author" : "joe", "score" : {"$gte" : 5}}})` | **内嵌文档匹配必须匹配整个文档**，而这里没有匹配 `comment` key |
| `db.blog.find({"comments.author" : "joe", "comments.score" : {"$gte" : 5}})` | **`author` 条件可能匹配到与 `score` 条件不同的评论** —— 会返回上面那个文档：它匹配**第一条**评论的 `author : "joe"` 和**第二条**评论的 `score : 6` |

**正确写法：`$elemMatch`**

```javascript
> db.blog.find({"comments" : {"$elemMatch" :
... {"author" : "joe", "score" : {"$gte" : 5}}}})
```

> [!note] `$elemMatch` 的定位
> 这个**名字起得很含糊**的条件符，允许你**只部分指定 criteria 来匹配数组中的单个内嵌文档**，从而**无需指定每一个 key**。
> **`$elemMatch` 让你把 criteria"分组"起来。正因如此，只有当你对内嵌文档中有【一个以上】key 想匹配时，才需要它。**

#### 4.4 $where Queries（p87）

- key/value 对**表达能力已经相当强，但有些查询它表示不了**。对于**别无他法**的查询，有 **`$where` 子句**——允许你**把任意 JavaScript 作为查询的一部分来执行**，几乎能在查询里做任何事。

> [!warning] 安全红线
> **出于安全考虑，`$where` 子句的使用应当被高度限制或干脆消除。**
> **绝不能允许终端用户执行任意 `$where` 子句。**

**最常见用例：比较文档中两个 key 的值**（呼应 4.1.2 的 Limitations）

```javascript
> db.foo.insertOne({"apple" : 1, "banana" : 6, "peach" : 3})
> db.foo.insertOne({"apple" : 8, "spinach" : 4, "watermelon" : 4})
> db.foo.find({"$where" : function () {
... for (var current in this) {
...     for (var other in this) {
...         if (current != other && this[current] == this[other]) {
...             return true;
...         }
...     }
... }
... return false;
... }});
```

- 需求：返回**任意两个字段值相等**的文档（第二个文档里 `spinach` 和 `watermelon` 都是 4，应被返回）。
- **函数返回 `true` → 文档进入结果集；返回 `false` → 不进入。**

> [!warning] 性能为什么那么差（必背三条）
> 1. **`$where` 查询除非绝对必要，否则不要用：它比普通查询慢得多。**
> 2. **每个文档都必须先从 BSON 转换成 JavaScript 对象，然后再跑一遍 `$where` 表达式。**
> 3. **索引 也无法用来满足 `$where`。**
>
> **降低损耗的办法**：**把 `$where` 与其他查询过滤器组合使用**。如果可能，**会用索引来基于非 `$where` 子句做过滤；`$where` 表达式只用来做结果的精调（fine-tune）。**

> [!note] 现代替代：`$expr`（MongoDB 3.6）
> **MongoDB 3.6 增加了 `$expr` 操作符**，允许**在 MongoDB 查询语言中使用聚合表达式**。
> **它比 `$where` 更快，因为它不执行 JavaScript**，**在可行的地方推荐用它替代 `$where`。**
>
> 另一种做复杂查询的办法：**使用聚合工具之一**（第 7 章）。

#### 4.5 Cursors（p88）

- 数据库**用游标（cursor）返回 `find` 的结果**。客户端游标实现通常允许你**大量控制查询的最终输出**：**限制结果数量、跳过若干结果、按任意 key 组合与任意方向排序**，以及执行许多其他强大操作。

**在 shell 里创建游标**：把查询结果赋给一个**局部变量**（用 `var` 定义的是局部的）。

```javascript
> for(i=0; i<100; i++) {
...     db.collection.insertOne({x : i});
... }
> var cursor = db.collection.find();
```

> [!tip] 为什么要赋给局部变量
> **好处是可以一次只看一个结果。**
> 如果你把结果存在**全局变量里或根本不存变量**，MongoDB shell 会**自动遍历并显示前几个文档**——这正是我们到目前为止看到的行为，**适合"看看集合里有什么"而不用 shell 做实际编程的场景**。

**遍历结果的两种方式**：

```javascript
> while (cursor.hasNext()) {
...     obj = cursor.next();
...     // do stuff
... }
```

- `cursor.hasNext()` 检查下一个结果是否存在；`cursor.next()` 取出它。

```javascript
> var cursor = db.people.find();
> cursor.forEach(function(x) {
...     print(x.name);
... });
adam
matt
zak
```

- 游标类**还实现了 JavaScript 的 iterator 接口**，所以可以在 `forEach` 循环里用。

**惰性执行（lazy evaluation）与链式调用**：

> [!note] 核心机制（必考）
> **调用 `find` 时，shell 并不会立即查询数据库。它会等到你【开始请求结果】时才发送查询**——这让你可以**在执行之前把额外选项链到查询上**。
> **游标对象上几乎每个方法都返回游标本身**，因此**可以以任意顺序链选项**。以下三者**完全等价**：

```javascript
> var cursor = db.foo.find().sort({"x" : 1}).limit(1).skip(10);
> var cursor = db.foo.find().limit(1).sort({"x" : 1}).skip(10);
> var cursor = db.foo.find().skip(10).limit(1).sort({"x" : 1});
```

- 到这一步**查询还没执行**，所有这些函数**只是在构建查询**。真正触发点是 `cursor.hasNext()` 之类的请求。

**取数据的批次机制**：

| 步骤 | 行为 |
|---|---|
| 首次请求 | shell **一次性取回前 100 个结果或前 4 MB 结果（取两者中较小者）**，这样随后调用 `next` / `hasNext` **就不必再去服务器往返** |
| 批量用完后 | shell **再次联系数据库，用 `getMore` 请求索取更多结果** |
| `getMore` 内容 | **基本上只包含一个游标标识符**，询问数据库是否还有更多结果，有则返回下一批 |
| 终止 | 该过程持续到**游标耗尽、所有结果都返回**为止 |

##### 4.5.1 Limits, Skips, and Sorts（p89）

**最常见的三个查询选项**：限制返回数量、跳过若干结果、排序。**所有这些选项都必须在查询发给数据库【之前】添加。**

| 方法 | 语义 | 边界行为 |
|---|---|---|
| **`limit(3)`** | 只返回 3 个结果 | 若匹配文档少于 3 个，**只返回匹配到的数量**——**limit 设的是上限，不是下限** |
| **`skip(3)`** | 跳过前 3 个匹配文档，返回其余 | 若集合中不足 3 个文档，**不返回任何文档** |
| **`sort({...})`** | 接受一个对象：key 是字段名，value 是排序方向 | 方向：**`1`（升序）/ `-1`（降序）**；多个 key 时**按给定顺序排序** |

```javascript
> db.c.find().limit(3)
> db.c.find().skip(3)
> db.c.find().sort({username : 1, age : -1})     // 先按 username 升序、再按 age 降序
```

**组合使用 → 分页**：

```javascript
> db.stock.find({"desc" : "mp3"}).limit(50).sort({"price" : -1})
> db.stock.find({"desc" : "mp3"}).limit(50).skip(50).sort({"price" : -1})
```

- 第一页：搜 "mp3"，**每页 50 条、价格从高到低**；点"下一页"就**加一个 skip 跳过前 50 条**（用户已在第 1 页看过）。
- 提示：**大 skip 性能不好**，下一节讲怎么避免。

##### 4.5.2 Comparison order（p90）

**MongoDB 对类型如何比较有一个层级（hierarchy）规定。**

> [!note] 为什么需要它
> 有时**同一个 key 上会有多种类型的值**：例如整数和布尔混在一起，或字符串和 null 混在一起。**如果对一个类型混合的 key 排序，它们会按一个预定义的顺序排。**

**从小到大（least → greatest）：**

| # | 类型 |
|---|---|
| 1 | Minimum value |
| 2 | Null |
| 3 | Numbers（integers, longs, doubles, decimals） |
| 4 | Strings |
| 5 | Object/document |
| 6 | Array |
| 7 | Binary data |
| 8 | Object ID |
| 9 | Boolean |
| 10 | Date |
| 11 | Timestamp |
| 12 | Regular expression |
| 13 | Maximum value |

> [!question] 记忆检查
> **Boolean 排在 Date 之前（更小）**、**null 比数字小**、**Date 比 Regular expression 小**——这条序列很容易记反，建议按"最小/最大哨兵包住中间 11 类"来记。

##### 4.5.3 Avoiding Large Skips（p90）

- **对少量文档用 `skip` 是没问题的**；但对大量结果，**`skip` 可能很慢，因为它必须先找到再丢弃所有被跳过的文档**。
- **大多数数据库会在 **索引** 里保留更多元数据来帮助 skip，但 MongoDB 目前还不支持这一点**，所以**应该避免大 skip**。
- 通常**可以根据前一次查询的结果算出下一次查询**。

**Paginating results without skip（不用 skip 的分页）**

**反面教材（skip 分页）**：

```javascript
> // do not use: slow for large skips
> var page1 = db.foo.find(criteria).limit(100)
> var page2 = db.foo.find(criteria).skip(100).limit(100)
> var page3 = db.foo.find(criteria).skip(200).limit(100)
...
```

**正解（基于上一页最后一个值做偏移）**：

```javascript
> var page1 = db.foo.find().sort({"date" : -1}).limit(100)
```

```javascript
var latest = null;
// display first page
while (page1.hasNext()) {
   latest = page1.next();
   display(latest);
}
// get next page
var page2 = db.foo.find({"date" : {"$lt" : latest.date}});
page2.sort({"date" : -1}).limit(100);
```

- **假设 `date` 是唯一的**，就可以**用最后一个文档的 `date` 值作为取下一页的条件** → **查询不再需要 skip**。

**Finding a random document（取随机文档）**

**天真且慢的做法**：

```javascript
> // do not use
> var total = db.foo.count()
> var random = Math.floor(Math.random()*total)
> db.foo.find().skip(random).limit(1)
```

> [!warning] 两处低效
> 1. **必须先 count**（**如果带 criteria，count 可能很昂贵**）；
> 2. **跳过大量元素很耗时**。

**高效做法：插入时给每个文档加一个额外的 random key**

```javascript
> db.people.insertOne({"name" : "joe", "random" : Math.random()})
> db.people.insertOne({"name" : "john", "random" : Math.random()})
> db.people.insertOne({"name" : "jim", "random" : Math.random()})
```

```javascript
> var random = Math.random()
> result = db.people.findOne({"random" : {"$gt" : random}})
```

- `Math.random()` 生成 **0 到 1 之间**的随机数。
- **兜底**：有小概率 `random` 大于集合中所有 `random` 值，导致没结果 → **反向再取一次**：

```javascript
> if (result == null) {
...     result = db.people.findOne({"random" : {"$lte" : random}})
... }
```

- **若集合里没有任何文档，这个技巧最终会返回 `null`**——这是合理的。

> [!note] 与索引的配合
> 这个技巧**可以用于任意复杂的查询**；**只要确保有一个包含该 random key 的 索引**。
> 例如要找"加州的一个随机水管工"，就在 **`profession`、`state`、`random`** 上建复合索引：
> ```javascript
> > db.people.ensureIndex({"profession" : 1, "state" : 1, "random" : 1})
> ```
> （注意：此处原文用的是 `ensureIndex`，它是**旧版方法名**，现代对应 **`createIndex`**；**此处显式标注为原文遗留写法**。）

##### 4.5.4 Immortal Cursors（p92）

**游标有两面**：客户端游标 + 它所代表的**数据库端游标**。

**为什么要关心**：**在服务端，游标占用内存和资源**。一旦游标**用完结果**或**客户端发消息让它死亡**，数据库就能释放它占用的资源。**尽快（在合理范围内）释放游标是我们想要的结果。**

**游标死亡（及清理）的三种触发条件**：

| # | 触发条件 |
|---|---|
| 1 | **游标遍历完匹配结果** → 自己清理掉 |
| 2 | **游标在客户端离开作用域（out of scope）** → driver 给数据库发一条特殊消息，通知可以杀掉该游标 |
| 3 | **即使用户没遍历完、游标仍在作用域内，【10 分钟不活动】后数据库游标会自动"死亡"** |

> [!note] 10 分钟超时的意义
> 这样，若客户端崩溃或有 bug，**MongoDB 不会剩下成千上万个打开的游标**。

- **"超时死亡"通常是期望的行为**：**很少有应用指望用户坐等几分钟等结果**。
- 但如果你**确实需要一个长时间存活的游标**，**许多 driver 实现了一个叫 `immortal` 的函数（或类似机制）**，告诉数据库**不要让该游标超时**。

> [!warning] 关掉超时的代价
> **如果你关掉游标的超时，你必须遍历完它的所有结果或主动杀掉它，以确保它被关闭。**
> 否则**它会一直待在数据库里占用资源，直到服务器重启**。

> [!question] 第 4 章自测
> 1. `find` 的第二参数怎么排除 `_id`？`$slice` 与其他投影规则有什么不同？
> 2. `null` 查询为什么危险？只想找真正的 null 该怎么写？
> 3. 正则什么时候能用索引？什么叫"前缀表达式"？大小写敏感有什么影响？
> 4. 为什么数组上的范围查询"基本上无用"？两种解决办法各有什么代价？
> 5. 全子文档查询的两个缺点？点号表示法为什么导致插入文档不能含 `.`？
> 6. 什么时候才需要用 `$elemMatch`？
> 7. `$where` 为什么慢？3.6 用什么替代它？
> 8. `find()` 什么时候真正发请求到服务器？首次取回多少？
> 9. 类型比较顺序里 Boolean 和 Date 谁更小？Array 和 Object 谁更小？
> 10. 不用 skip 怎么分页？怎么高效取随机文档？
> 11. 数据库游标多久超时？关掉超时要注意什么？

---

## Part II. Designing Your Application（p95）

> [!abstract] Part II 主线
> 五章回答"怎么把这个应用做好"：**索引（5）→ 特殊索引与集合类型（6）→ **聚合框架**（7）→ [[事务]]（8）→ schema 设计（9）**。
> 一句话：**第 5 章给速度，第 6 章给特殊能力，第 7 章给分析能力，第 8 章给一致性，第 9 章给结构。**

---

### 第 5 章 Indexes（p97）

> [!tip] 本章定位
> 全书**分量最重的一章**（约 60 页）。四个目标：① 索引是什么、为什么要用；② **如何选字段建索引**；③ **如何强制与评估索引使用**；④ 创建/删除索引的管理细节。
> 一句话立场：**"为你的集合选择合适的 **索引**，对性能至关重要。"**
> 复习方法：**本章所有结论都可以用 `explain("executionStats")` 里的三个数字验证：`nReturned` / `totalKeysExamined` / `totalDocsExamined`。**

#### 5.1 Introduction to Indexes（p97）

**类比**：**数据库索引类似于书的索引**——不必通读全书，数据库走个捷径，只看一个**有序的列表**及其对内容的引用。**这让 MongoDB 的查询快上几个数量级。**

> [!note] 关键术语
> **不使用索引的查询称为集合扫描（collection scan）**，意思是**服务器必须"通读全书"去找结果**——就像在一本没有索引的书里找信息，你会**从第 1 页开始一直读到最后**。
> **一般而言，你要避免让服务器做集合扫描**，因为**对大集合来说这个过程非常慢**。

**实验数据集：100 万文档（p98）**

```javascript
> for (i=0; i<1000000; i++) {
...     db.users.insertOne(
...         {
...              "i" : i,
...              "username" : "user"+i,
...              "age" : Math.floor(Math.random()*120),
...              "created" : new Date()
...         }
...     );
... }
```

（书中原话：可以装 1000 万或 1 亿，**如果你有耐心的话**。）

**【基线】无索引时的 explain（p98）**

**推荐的用法**：虽然底层是 `explain` 命令，但**推荐通过包装该命令的 cursor helper 方法**来使用。**explain 游标方法提供关于各种 CRUD 操作执行的信息，且可以以若干种 verbosity 模式运行。**本书用 **`executionStats` 模式**，因为它**有助于理解用索引满足查询的效果**。

```javascript
> db.users.find({"username": "user101"}).explain("executionStats")
{
    "queryPlanner" : {
        "plannerVersion" : 1,
        "namespace" : "test.users",
        "indexFilterSet" : false,
        "parsedQuery" : {
            "username" : {
                "$eq" : "user101"
            }
        },
        "winningPlan" : {
            "stage" : "COLLSCAN",
            "filter" : {
                "username" : {
                    "$eq" : "user101"
                }
            },
            "direction" : "forward"
        },
        "rejectedPlans" : [ ]
    },
    "executionStats" : {
        "executionSuccess" : true,
        "nReturned" : 1,
        "executionTimeMillis" : 419,
        "totalKeysExamined" : 0,
        "totalDocsExamined" : 1000000,
        "executionStages" : {
            "stage" : "COLLSCAN",
            "filter" : {
                "username" : {
                    "$eq" : "user101"
                }
            },
            "nReturned" : 1,
            "executionTimeMillisEstimate" : 375,
            "works" : 1000002,
            "advanced" : 1,
            "needTime" : 1000000,
            "needYield" : 0,
            "saveState" : 7822,
            "restoreState" : 7822,
            "isEOF" : 1,
            "invalidates" : 0,
            "direction" : "forward",
            "docsExamined" : 1000000
        }
    },
    "serverInfo" : {
        "host" : "eoinbrazil-laptop-osx",
        "port" : 27017,
        "version" : "4.0.12",
        "gitVersion" : "5776e3cbf9e7afe86e6b29e22520ffb6766e95d4"
    },
    "ok" : 1
}
```

> [!note] 只看三个字段就够了
> 书中提示：p116 的 "explain Output" 会解释输出字段，**目前几乎全都可以忽略**，只看 `executionStats` 里的 **`totalDocsExamined`**、**`nReturned`**、**`executionTimeMillis`**。

| 字段 | 本例数值 | 含义 |
|---|---|---|
| **`totalDocsExamined`** | **1,000,000** | MongoDB 为满足查询而**查看过的文档数**——**等于集合中的每一个文档**。即 MongoDB **不得不看遍每个文档的每个字段** |
| **`executionTimeMillis`** | **419** | 实际执行耗时（作者在笔记本上跑，**接近半秒**） |
| **`nReturned`** | **1** | 返回结果数（只有一个用户的 username 是 `user101`） |
| `totalKeysExamined` | **0** | 检查的索引键数（无索引可用） |
| stage | **`COLLSCAN`** | 集合扫描 |

> [!note] 为什么 MongoDB 不得不全表扫？
> **因为它并不知道 username 是唯一的。**
> 由此引出核心原则：**为了让 MongoDB 高效响应查询，你应用中【所有的查询模式（query patterns）】都应该有索引支持。**
> **"查询模式" = 你的应用向数据库提出的【不同类型的question】。**本例中"按 username 查 users 集合"就是一个具体的查询模式。**在许多应用中，单个 **索引** 可以支持多种查询模式。**

##### 5.1.1 Creating an Index（p100）

用 **`createIndex`** 集合方法创建索引：

```javascript
> db.users.createIndex({"username" : 1})
{
    "createdCollectionAutomatically" : false,
    "numIndexesBefore" : 1,
    "numIndexesAfter" : 2,
    "ok" : 1
}
```

> [!tip] 索引构建卡住了怎么办
> **创建索引通常不应超过几秒**（除非你把集合做得特别大）。
> **如果 `createIndex` 调用几秒后没返回，在另一个 shell 里运行 `db.currentOp()`，或查看 mongod 的日志**来观察索引构建进度。

**建完索引后再跑同一个查询（p100-102）**：

```javascript
> db.users.find({"username": "user101"}).explain("executionStats")
{
    "queryPlanner" : {
        "plannerVersion" : 1,
        "namespace" : "test.users",
        "indexFilterSet" : false,
        "parsedQuery" : {
            "username" : {
                "$eq" : "user101"
            }
        },
        "winningPlan" : {
            "stage" : "FETCH",
            "inputStage" : {
                "stage" : "IXSCAN",
                "keyPattern" : {
                    "username" : 1
                },
                "indexName" : "username_1",
                "isMultiKey" : false,
                "multiKeyPaths" : {
                    "username" : [ ]
                },
                "isUnique" : false,
                "isSparse" : false,
                "isPartial" : false,
                "indexVersion" : 2,
                "direction" : "forward",
                "indexBounds" : {
                    "username" : [
                        "[\"user101\", \"user101\"]"
                    ]
                }
            }
        },
        "rejectedPlans" : [ ]
    },
    "executionStats" : {
        "executionSuccess" : true,
        "nReturned" : 1,
        "executionTimeMillis" : 1,
        "totalKeysExamined" : 1,
        "totalDocsExamined" : 1,
        "executionStages" : {
            "stage" : "FETCH",
            "nReturned" : 1,
            "executionTimeMillisEstimate" : 0,
            "works" : 2,
            "advanced" : 1,
            "needTime" : 0,
            "needYield" : 0,
            "saveState" : 0,
            "restoreState" : 0,
            "isEOF" : 1,
            "invalidates" : 0,
            "docsExamined" : 1,
            "alreadyHasObj" : 0,
            "inputStage" : {
                "stage" : "IXSCAN",
                "nReturned" : 1,
                "executionTimeMillisEstimate" : 0,
                "works" : 2,
                "advanced" : 1,
                "needTime" : 0,
                "needYield" : 0,
                "saveState" : 0,
                "restoreState" : 0,
                "isEOF" : 1,
                "invalidates" : 0,
                "keyPattern" : {
                    "username" : 1
                },
                "indexName" : "username_1",
                "isMultiKey" : false,
                "multiKeyPaths" : {
                    "username" : [ ]
                },
                "isUnique" : false,
                "isSparse" : false,
                "isPartial" : false,
                "indexVersion" : 2,
                "direction" : "forward",
                "indexBounds" : {
                    "username" : [
                        "[\"user101\", \"user101\"]"
                    ]
                },
                "keysExamined" : 1,
                "seeks" : 1,
                "dupsTested" : 0,
                "dupsDropped" : 0,
                "seenInvalidated" : 0
            }
        }
    },
    "serverInfo" : {
        "host" : "eoinbrazil-laptop-osx",
        "port" : 27017,
        "version" : "4.0.12",
        "gitVersion" : "5776e3cbf9e7afe86e6b29e22520ffb6766e95d4"
    },
    "ok" : 1
}
```

**前后对比（这组数字值得背下来）**：

| 指标 | 无索引（COLLSCAN） | 有索引（IXSCAN + FETCH） |
|---|---|---|
| `executionTimeMillis` | **419** | **1** |
| `totalKeysExamined` | **0** | **1** |
| `totalDocsExamined` | **1,000,000** | **1** |
| `nReturned` | 1 | 1 |
| `winningPlan.stage` | `COLLSCAN` | `FETCH` ← `IXSCAN` |

- 结论：**查询现在几乎是瞬时的**，而且**查任意 username 的耗时都相近**（例如 `user999999`）。

> [!warning] 索引的代价（必考）
> **索引 是有价格的：修改【被索引字段】的写操作（inserts、updates、deletes）会变慢。**
> 原因：**MongoDB 除了更新文档本身，还必须在数据变化时更新索引。**
> **通常这个权衡是值得的。真正棘手的部分变成：搞清楚该给哪些字段建索引。**

> [!tip] 给有 RDBMS 背景的读者
> 书中原话：**MongoDB 的索引工作方式与普通关系数据库索引【几乎完全相同】**，所以如果你熟悉后者，**可以只略读本节看看语法细节**。

**如何挑要建索引的字段**：

1. **浏览你的【频繁查询】以及【需要很快的查询】**，试着**从这些查询里找出一组公共的 key**。
2. 例：前面这个例子按 `username` 查询。**如果这是一个特别常见的查询、或正在成为瓶颈，那么给 `username` 建索引就是个好选择。**
3. 反之，**如果这是个罕见的查询，或者只有不在乎耗时的管理员才会跑，那它就不是索引的好选择。**

##### 5.1.2 Introduction to Compound Indexes（p103）

**为什么需要复合索引**：索引的目的是**让查询尽可能高效**。对很多查询模式而言，**必须基于两个或更多 key 来构建 索引**。

**切入例子：排序**

- **索引 的所有值都保持有序**，所以**按索引 key 排序文档会快得多**。
- **但索引只有在它是【排序的前缀】时才能帮上忙**。例如 `username` 上的索引对这个排序帮不上什么忙：

```javascript
> db.users.find().sort({"age" : 1, "username" : 1})
```

它**先按 `age` 再按 `username` 排序**，所以**严格按 `username` 排没多大用**。要优化这个排序，可以在 `age` 和 `username` 上建索引：

```javascript
> db.users.createIndex({"age" : 1, "username" : 1})
```

> [!note] 定义
> **这叫复合索引（compound index），当你的查询有多个排序方向或 criteria 里有多个 key 时很有用。复合索引就是【多于一个字段】上的索引。**

**索引的内部形态（`{"age" : 1, "username" : 1}`）**：

先看一下无排序（**natural order**）时的 users 集合：

```javascript
> db.users.find({}, {"_id" : 0, "i" : 0, "created" : 0})
{ "username" : "user0", "age" : 69 }
{ "username" : "user1", "age" : 50 }
{ "username" : "user2", "age" : 88 }
{ "username" : "user3", "age" : 52 }
{ "username" : "user4", "age" : 74 }
{ "username" : "user5", "age" : 104 }
{ "username" : "user6", "age" : 59 }
{ "username" : "user7", "age" : 102 }
{ "username" : "user8", "age" : 94 }
{ "username" : "user9", "age" : 7 }
{ "username" : "user10", "age" : 80 }
...
```

按 `{"age" : 1, "username" : 1}` 建索引后，索引形态可以表示成：

```
[0, "user100020"] -> 8623513776
[0, "user1002"] -> 8599246768
[0, "user100388"] -> 8623560880
...
[0, "user100414"] -> 8623564208
[1, "user100113"] -> 8623525680
[1, "user100280"] -> 8623547056
[1, "user100551"] -> 8623581744
...
[1, "user100626"] -> 8623591344
[2, "user100191"] -> 8623535664
[2, "user100195"] -> 8623536176
[2, "user100197"] -> 8623536432
...
```

> [!note] 结构解读
> **每个索引条目包含一个 age 和一个 username，并指向一个 record identifier（记录标识符）**——**存储引擎内部用它来定位文档的数据**。
> 注意：**`age` 字段严格升序排列，并且在每个 age 内部，username 也是升序排列。**
> 本例数据集中**每个 age 大约关联 8000 个 username**（书中只列出了示意所需的部分）。

**MongoDB 使用这个索引的三种最常见方式（必背）**：

**① 等值查询 + 排序**

```javascript
db.users.find({"age" : 21}).sort({"username" : -1})
```

- 这是一个**等值查询（equality query）**，搜索**单个值**；可能有多个文档具有该值。
- **由于索引的第二个字段，结果已经处于排序所需的正确顺序**：MongoDB **可以从 `{"age" : 21}` 的最后一个匹配项开始，按序遍历索引**：

```
[21, "user100154"] -> 8623530928
[21, "user100266"] -> 8623545264
[21, "user100270"] -> 8623545776
[21, "user100285"] -> 8623547696
[21, "user100349"] -> 8623555888
...
```

- **这类查询非常高效**：MongoDB **可以直接跳到正确的 age，而且不需要排序结果**，因为**遍历索引就能按正确顺序返回数据**。

> [!note] 排序方向不重要
> **MongoDB 可以沿任一方向遍历索引**，所以 `sort({"username" : -1})` 也能被同一索引满足。

**② 纯范围查询（多值查询）**

```javascript
db.users.find({"age" : {"$gte" : 21, "$lte" : 30}})
```

- 这是一个**范围查询**，寻找匹配**多个值**的文档（本例是 21 到 30 岁）。
- MongoDB **会用索引的第一个 key `age` 返回匹配文档**：

```
[21, "user100154"] -> 8623530928
[21, "user100266"] -> 8623545264
[21, "user100270"] -> 8623545776
...
[21, "user999390"] -> 8765250224
[21, "user999407"] -> 8765252400
[21, "user999600"] -> 8765277104
[22, "user100017"] -> 8623513392
...
[29, "user999861"] -> 8765310512
[30, "user100098"] -> 8623523760
[30, "user100155"] -> 8623531056
[30, "user100168"] -> 8623532720
...
```

> [!note] 通则
> **通常，如果 MongoDB 为查询使用了索引，它会按【索引顺序】返回结果文档。**

**③ 范围查询 + 排序（最需要警惕的一种）**

```javascript
db.users.find({"age" : {"$gte" : 21, "$lte" : 30}}).sort({"username" : 1})
```

- 这是一个**多值查询**，但**这次带排序**。
- MongoDB 仍**会用索引匹配 criteria**，**但索引返回的 username 不是有序的**，而查询要求按 username 排序 → **MongoDB 必须先在内存中对结果排序再返回**，而不是简单地遍历一个文档已按需排好序的索引。
- **这类查询通常效率较低。**

> [!warning] 硬限制：32 MB 内存排序
> 当然，**速度取决于有多少结果匹配你的 criteria**：**如果结果集只有几个文档，MongoDB 排序工作量不大**；**但结果更多时会变慢，甚至完全不工作**。
> **如果结果超过 32 MB，MongoDB 会直接报错，拒绝排序这么多数据：**
> ```javascript
> Error: error: {
>     "ok" : 0,
>     "errmsg" : "Executor error during find command: OperationFailed:
> Sort operation used more than the maximum 33554432 bytes of RAM. Add
> an index, or specify a smaller limit.",
>     "code" : 96,
>     "codeName" : "OperationFailed"
> }
> ```
> **33,554,432 bytes = 32 MB**，错误码 **`code : 96` / `codeName : "OperationFailed"`**。
>
> **要避免这个错误，你必须创建支持该排序操作的 **索引**，或者把 sort 与 limit 结合使用把结果压到 32 MB 以下。**

**另一种解法：把同样的 key 反过来建 `{"username" : 1, "age" : 1}`**

MongoDB 会**遍历所有索引条目，但顺序正是你想要的顺序**，并用 **`age` 部分**来挑出匹配文档：

```
[user0, 4]
[user1, 67]
[user10, 11]
[user100, 92]
[user1000, 10]
[user10000, 31]
[user100000, 21] -> 8623511216
[user100001, 52]
[user100002, 69]
[user100003, 27] -> 8623511600
[user100004, 22] -> 8623511728
[user100005, 95]
...
```

| 优点 | 代价 |
|---|---|
| **不需要任何巨大的内存排序** | **必须扫描整个索引才能找到全部匹配** |

> [!note] 最佳实践预告
> **把排序 key 放在第一位，通常是设计复合索引时的好策略。**
> 正如稍后会看到的，**在考虑如何构造兼顾【等值查询、多值查询、排序】的复合索引时，这是若干最佳实践之一。**

##### 5.1.3 How MongoDB Selects an Index（p106）

**假设我们有五个索引。当一个查询进来，MongoDB 会看查询的"形状（shape）"。**

- **形状**与**正在搜索哪些字段**有关，还包含**附加信息，例如是否有排序**。
- 基于这些信息，系统**识别出一组候选索引（candidate indexes）**——它可能能用这些索引来满足查询。

**竞赛机制（p106）**：

1. 假设某个查询进来，**五个索引中有三个被识别为该查询的候选**。
2. MongoDB **为这三个索引各创建一个查询计划**，然后**在三个并行线程中各跑一次查询，每个用不同的索引**。
3. 目的是**看哪个能最快返回结果**。
4. 形象化理解：**可以把它想成一场赛跑**（图 5-1）。**第一个达到目标状态的查询计划就是赢家。**
5. **更重要的是，今后具有相同查询形状的查询，会直接选用它作为索引。**
6. **这些计划会互相"比赛"一段时间（称为 trial period / 试用期）**，之后**每场比赛的结果被用来计算总体的获胜计划**。

> [!info] 建议复习原书图表：第 106 页 - 图 5-1（How the MongoDB Query Planner selects an index, visualized as a race）
> 一句话概括：多个候选计划并行起跑，先到终点者胜出并被缓存为该类查询形状的固定计划。
> 核心结论：**MongoDB 不是靠静态规则"算"出最优索引，而是靠【并行试跑 + 结果缓存】**；因此**第一次遇到某种查询形状时的表现不代表稳定后的表现**。

**赢得比赛的条件**：

- 一个查询线程**必须是第一个【返回全部查询结果】或【按排序顺序返回 trial 数量的结果】的那个**。
- **排序那部分很重要**，因为**执行内存排序代价昂贵**。

** plan cache（计划缓存）的生命周期 —— 什么会导致计划被驱逐**：

| 情形 | 是否导致重算 |
|---|---|
| 后续**相同查询形状**的查询 | **不会**——服务器维护一个查询计划缓存，**获胜计划被存入缓存供同形状查询复用** |
| 随着时间推移，**集合变化、索引变化** | 某个查询计划**可能最终被从缓存中驱逐**，MongoDB **会再次试验可能的查询计划** |
| **重建某个索引** | ✅ 会 |
| **增加或删除索引** | ✅ 会 |
| **显式清除 plan cache** | ✅ 会 |
| **重启 mongod 进程** | ✅ **查询计划缓存无法在 mongod 进程重启后存活** |

##### 5.1.4 Using Compound Indexes（p107）

- 前面几节已经用到复合索引了，它们是**含一个以上 key 的 索引**。
- **复合索引比单 key 索引思考起来要复杂一些，但它们非常强大。**本节更深入地展开。

> [!tip] 本节方法论（先记住这三句）
> 1. 本节要**走一个例子**，让你体会设计复合索引时**需要做的那类思考**。目标是**让读写操作尽可能高效**——但**和很多事情一样，这需要一些前置思考和实验**。
> 2. **为了确定索引是否到位，必须在一些真实世界负载下测试索引并据此调整。**
> 3. 不过，**在设计索引时可以套用一些最佳实践。**

**首先要考虑的：选择性（selectivity）**

> [!note] 定义
> 我们需要考虑**索引的选择性**：关注的是**对于给定查询模式，该索引能把被扫描的记录数压到多小**。
> **必须结合"满足一个查询所需的全部操作"来考虑选择性，有时还需要做出权衡**——例如**要考虑排序是怎么处理的**。

**实验数据集：学生数据集（约 100 万条记录）**：

```javascript
{
    "_id" : ObjectId("585d817db4743f74e2da067c"),
    "student_id" : 0,
    "scores" : [
    {
        "type" : "exam",
        "score" : 38.05000060199827
    },
    {
        "type" : "quiz",
        "score" : 79.45079445008987
    },
    {
        "type" : "homework",
        "score" : 74.50150548699534
    },
    {
        "type" : "homework",
        "score" : 74.68381684615845
    }
    ],
    "class_id" : 127
}
```

**先建两个索引**：

```javascript
> db.students.createIndex({"class_id": 1})
> db.students.createIndex({student_id: 1, class_id: 1})
```

**考察的查询（贯穿本节的例子）**：

```javascript
> db.students.find({student_id:{$gt:500000}, class_id:54})
...          .sort({student_id:1})
...          .explain("executionStats")
```

**这个查询的三个特征**：

| 特征 | 说明 |
|---|---|
| `student_id > 500000` | 请求 **ID 大于 500,000 的所有记录** → **大约一半的记录** |
| `class_id = 54` | 把搜索限制在 class ID 为 54 的记录；**该数据集里约有 500 个 class** |
| `sort({student_id : 1})` | **按 `student_id` 升序排序** —— 注意**这与我们做多值查询的是同一个字段** |

**实际 explain 输出（p109-111）**：

```javascript
{
  "queryPlanner": {
    "plannerVersion": 1,
    "namespace": "school.students",
    "indexFilterSet": false,
    "parsedQuery": {
      "$and": [
        {
          "class_id": {
            "$eq": 54
          }
        },
        {
          "student_id": {
            "$gt": 500000
          }
        }
      ]
    },
    "winningPlan": {
      "stage": "FETCH",
      "inputStage": {
        "stage": "IXSCAN",
        "keyPattern": {
          "student_id": 1,
          "class_id": 1
        },
        "indexName": "student_id_1_class_id_1",
        "isMultiKey": false,
        "multiKeyPaths": {
          "student_id": [ ],
          "class_id": [ ]
        },
        "isUnique": false,
        "isSparse": false,
        "isPartial": false,
        "indexVersion": 2,
        "direction": "forward",
        "indexBounds": {
          "student_id": [
            "(500000.0, inf.0]"
          ],
          "class_id": [
            "[54.0, 54.0]"
          ]
        }
      }
    },
    "rejectedPlans": [
      {
        "stage": "SORT",
        "sortPattern": {
          "student_id": 1
        },
        "inputStage": {
          "stage": "SORT_KEY_GENERATOR",
          "inputStage": {
            "stage": "FETCH",
            "filter": {
              "student_id": {
                "$gt": 500000
              }
            },
            "inputStage": {
              "stage": "IXSCAN",
              "keyPattern": {
                "class_id": 1
              },
              "indexName": "class_id_1",
              "isMultiKey": false,
              "multiKeyPaths": {
                "class_id": [ ]
              },
              "isUnique": false,
              "isSparse": false,
              "isPartial": false,
              "indexVersion": 2,
              "direction": "forward",
              "indexBounds": {
                "class_id": [
                  "[54.0, 54.0]"
                ]
              }
            }
          }
        }
      }
    ]
  },
  "executionStats": {
    "executionSuccess": true,
    "nReturned": 9903,
    "executionTimeMillis": 4325,
    "totalKeysExamined": 850477,
    "totalDocsExamined": 9903,
    "executionStages": {
      "stage": "FETCH",
      "nReturned": 9903,
      "executionTimeMillisEstimate": 3485,
      "works": 850478,
      "advanced": 9903,
      "needTime": 840574,
      "needYield": 0,
      "saveState": 6861,
      "restoreState": 6861,
      "isEOF": 1,
      "invalidates": 0,
      "docsExamined": 9903,
      "alreadyHasObj": 0,
      "inputStage": {
        "stage": "IXSCAN",
        "nReturned": 9903,
        "executionTimeMillisEstimate": 2834,
        "works": 850478,
        "advanced": 9903,
        "needTime": 840574,
        "needYield": 0,
        ...
```

**关键数字解读（p111 起的性能分析核心）**：

| 指标 | 数值 | 含义 |
|---|---|---|
| `nReturned` | **9,903** | 实际返回约 1 万条 |
| `executionTimeMillis` | **4,325** | 4.3 秒 |
| **`totalKeysExamined`** | **850,477** | **扫描了 85 万个索引键** ⚠️ |
| `totalDocsExamined` | **9,903** | 与 nReturned 相等，说明没有多余的文档回查 |

> [!warning] 这里的反直觉之处
> 赢家计划用的是 `student_id_1_class_id_1`，它**在 `student_id` 上做 IXSCAN + indexBounds `(500000.0, inf.0]`，再用 `class_id` 的 `[54.0, 54.0]` 做边界**。虽然 `docsExamined == nReturned`（回查没有浪费），但**为了凑出这 9903 条，它扫了 85 万个索引键**——因为 `student_id > 500000` 覆盖了大约一半的数据，而 `class_id = 54` 只占 1/500。
> 这正是下一节要优化的起点：**考虑把等值字段（class_id）放在复合索引首位。**

**读 explain 的顺序（书中给出的官方读法）**

> [!note] 先看下半部分的 executionStats
> 与 MongoDB 的大多数数据输出一样，**explain 输出是 JSON**。
> **先看输出的下半部分**（几乎全是 execution stats）：**`executionStats` 字段包含描述【获胜查询计划】已完成查询执行的统计信息**。

**`executionStats` 里第一眼看什么**：

| 字段 | 本例 | 含义 |
|---|---|---|
| **`totalKeysExamined`** | **850,477** | **MongoDB 为生成结果集而在索引中走过的 key 数量** |
| `nReturned` | **9,903** | 匹配到的文档数 |
| `executionTimeMillis` | **4,325** | 超过 **4.3 秒** |
| `totalDocsExamined` | 9,903 | 实际回查的文档数 |

> [!warning] 核心判据（全书最实用的一条）
> **把 `totalKeysExamined` 与 `nReturned` 比较，就能感受到 MongoDB 为了找到匹配文档而【不得不遍历了多少索引】。**
> 本例：**为定位这 9,903 个匹配文档，检查了 850,477 个索引 key。**
> → **这意味着用来满足此查询的索引【选择性很差】（not very selective）。** `executionTimeMillis` 超过 4.3 秒**进一步印证了这一点**。
> **选择性是我们设计索引时的关键目标之一。**

**再看上半部分的 winningPlan 与 rejectedPlans**

> [!note] 查询计划是什么
> **`winningPlan` 字段 = 获胜查询计划，它描述 MongoDB 为满足查询所采取的步骤。**
> 这**以 JSON 形式呈现了"把若干查询计划互相赛跑"的具体结果**。
> 我们**特别关心：用了哪些索引、以及 MongoDB 是否不得不做内存排序。**
> **获胜计划下面是被否决的计划（rejectedPlans）。**

**explain 把查询计划呈现为一棵"阶段树（tree of stages）"**：

- **一个 stage 可以有一个或多个 input stage**，取决于它有多少个子阶段。
- **input stage 向其父阶段提供文档或索引键。**
- 本例：**只有一个 input stage —— 一次索引扫描（IXSCAN），它把匹配查询的文档的 record ID 提供给它的父阶段 `FETCH`**；**`FETCH` 阶段接着去检索文档本身，并按客户端请求分批返回。**

**本次用到的 IXSCAN 细节（补充上文未贴完的部分）**：

```javascript
        "keysExamined": 850477,
        "seeks": 840575,
        "dupsTested": 0,
        "dupsDropped": 0,
        "seenInvalidated": 0
      }
    }
  },
  "serverInfo": {
    "host": "SGB-MBP.local",
    "port": 27017,
    "version": "3.4.1",
    "gitVersion": "5e103c4f5583e2566a45d740225dc250baacfbd7"
  },
  "ok": 1
}
```

**输掉的那个计划（只有一个）**：它**本会用基于 `class_id` 的索引，但那样就必须做一次内存排序**。下面这段查询计划正是这个意思：

```javascript
"rejectedPlans": [
  {
    "stage": "SORT",
    "sortPattern": {
      "student_id": 1
    },
```

> [!warning] 看到 `SORT` stage 意味着什么（必考）
> **当你在查询计划中看到 `SORT` stage，就意味着 MongoDB 无法用索引在数据库中对结果集排序，而不得不进行一次内存排序（in-memory sort）。**

**为什么"慢的那个"反而赢了这场比赛（反直觉，p113）**：

| 计划 | 获胜条件 |
|---|---|
| **`student_id_1_class_id_1`（胜出）** | **只需达到【排序结果的 trial 数量】即可获胜**——它能直接返回有序输出 |
| **`class_id_1`（落败）** | **必须【先返回整个结果集】（近 10,000 个文档）才能获胜**，因为那些文档随后还得在内存里排序 |

**根因分析（p113）**：这是**选择性问题**。

- 我们跑的这个**多值查询**指定了**很宽的 `student_id` 范围**（`student_id > 500,000` ≈ **集合中大约一半的记录**）。
- 而这个查询**既有【多值部分】也有【等值部分】**：等值部分是 `class_id = 54`。**该数据集只有约 500 个 class**，虽然每个 class 里有大量学生成绩，但 **`class_id` 会是执行此查询时选择性高得多的依据。**
- **正是这个 `class_id` 值把结果集约束到了不到 1 万条记录，而不是多值部分所识别出的约 85 万条。**

**MongoDB 提供的两种"强制指定索引"的办法（p114）**

> [!warning] 强烈警告（原文重笔）
> 换句话说，**就我们现有的索引而言，最好使用仅基于 `class_id` 的那个索引——也就是落败查询计划里的那个。**
> **MongoDB 提供了两种强制数据库使用特定索引的方式。但是，我再怎么强调都不为过：你应该【谨慎】使用这些覆盖查询计划器结果的方式。这些不是你应该在生产部署中使用的技术。**

| 手段 | 机制 |
|---|---|
| **cursor `hint` 方法** | **指定要使用的某个索引**，既可以**指定其形状（shape）**也可以**指定其名称** |
| **index filter（索引过滤器）** | **使用查询形状（query shape）**——**查询、排序、投影规范的组合**。**`planCacheSetFilter` 函数可与索引过滤器配合使用，把查询优化器限制为【只考虑索引过滤器中指定的那些索引】** |

> [!note] 优先级与生命周期
> **如果某个查询形状上存在索引过滤器，MongoDB 将忽略 `hint`。**
> **索引过滤器只在 mongod 服务器进程的存续期间保持；它们在关闭后不会保留（不像 hint 是写在查询里的）。**

**用 `hint` 改写查询**：

```javascript
> db.students.find({student_id:{$gt:500000}, class_id:54})
...          .sort({student_id:1})
...          .hint({class_id:1})
...          .explain("executionStats")
```

**结果对比（p114-115）**：

| 指标 | 不用 hint（`student_id_1_class_id_1`） | 用 hint（`class_id_1`） |
|---|---|---|
| `totalKeysExamined` | **850,477** | **20,076** |
| `executionTimeMillis` | **4,325**（4.3 s） | **272**（272 ms） |
| `nReturned` | 9,903 | 9,903 |
| `totalDocsExamined` | 9,903 | 20,076 |
| 是否 in-memory sort | 否（索引有序） | **是**（出现 `SORT` + `SORT_KEY_GENERATOR` stage） |

hint 后的 winningPlan（含 SORT）：

```javascript
    "winningPlan": {
      "stage": "SORT",
      "sortPattern": {
        "student_id": 1
      },
      "inputStage": {
        "stage": "SORT_KEY_GENERATOR",
        "inputStage": {
          "stage": "FETCH",
          "filter": {
            "student_id": {
              "$gt": 500000
            }
          },
          "inputStage": {
            "stage": "IXSCAN",
            "keyPattern": {
              "class_id": 1
            },
            "indexName": "class_id_1",
            "isMultiKey": false,
            "multiKeyPaths": {
              "class_id": [ ]
            },
            "isUnique": false,
            "isSparse": false,
            "isPartial": false,
            "indexVersion": 2,
            "direction": "forward",
            "indexBounds": {
              "class_id": [
                "[54.0, 54.0]"
              ]
            }
          }
        }
      }
    },
    "rejectedPlans": [ ]
  },
  "executionStats": {
    "executionSuccess": true,
    "nReturned": 9903,
    "executionTimeMillis": 272,
    "totalKeysExamined": 20076,
    "totalDocsExamined": 20076,
    "executionStages": {
      "stage": "SORT",
      ...
      "memUsage": 2386623,
      "memLimit": 33554432,
      ...
      "inputStage": {
        "stage": "IXSCAN",
        ...
        "keysExamined": 20076,
        "seeks": 1,
        ...
```

- 结果：**扫描的索引键从约 850,000 降到约 20,000**，就得到了不到 1 万条的结果集；**执行时间从 4.3 秒降到 272 毫秒**。
- SORT stage 里出现了 **`memUsage : 2,386,623`** 与 **`memLimit : 33,554,432`**（32 MB）——**这就是 4.3.2 提到的那个 32 MB 排序上限在 explain 里的样子**。

> [!question] 但 hint 是最终答案吗？
> **不是。**书中明确：**我们真正想看到的，是 `nReturned` 与 `totalKeysExamined`【非常接近】；此外，我们还希望能【不必使用 hint】就能高效执行这个查询。**
> **同时解决这两个顾虑的办法，是设计一个更好的索引。**

###### 5.1.4.1 设计更好的索引：`{class_id:1, student_id:1}`（p117）

**对这个查询模式而言，更好的索引是基于 `class_id` 和 `student_id`（按此顺序）的索引。**

```javascript
> db.students.createIndex({class_id:1, student_id:1})
```

> [!note] 为什么这么排
> **以 `class_id` 作为前缀，我们是在用查询中的【等值过滤器】去限制索引中被考虑的键。**
> **这是我们查询中【选择性最高】的组件**，因此**有效地约束了 MongoDB 为满足此查询所需考虑的键的数量**。

> [!note] 通用法则（第一条）
> **虽然并非对每个数据集都成立，但一般而言，你应该把复合索引设计成：【将用于等值过滤器的字段排在那些应用将用于多值过滤器的字段之前】。**

**新索引就位后重跑查询（不需要 hint）（p118）**：

```javascript
"executionStats": {
  "executionSuccess": true,
  "nReturned": 9903,
  "executionTimeMillis": 37,
  "totalKeysExamined": 9903,
  "totalDocsExamined": 9903,
  "executionStages": {
    "stage": "FETCH",
    "nReturned": 9903,
    "executionTimeMillisEstimate": 36,
    "works": 9904,
    "advanced": 9903,
    "needTime": 0,
    "needYield": 0,
    "saveState": 81,
    "restoreState": 81,
    "isEOF": 1,
    "invalidates": 0,
    "docsExamined": 9903,
    "alreadyHasObj": 0,
    "inputStage": {
      "stage": "IXSCAN",
      ...
      "keyPattern": {
        "class_id": 1,
        "student_id": 1
      },
      "indexName": "class_id_1_student_id_1",
      ...
      "indexBounds": {
        "class_id": [
          "[54.0, 54.0]"
        ],
        "student_id": [
          "(500000.0, inf.0]"
        ]
      },
      "keysExamined": 9903,
      "seeks": 1,
      "dupsTested": 0,
      "dupsDropped": 0,
      "seenInvalidated": 0
    }
  }
},
```

| 指标 | 新索引 `{class_id:1, student_id:1}` |
|---|---|
| `executionTimeMillis` | **37 ms** |
| **`nReturned`** | **9,903** |
| **`totalKeysExamined`** | **9,903** ← **完全相等！** |
| `totalDocsExamined` | 9,903 |
| `seeks` | **1** |

> [!tip] 理想状态达成
> **`nReturned` 等于 `totalKeysExamined`，且无需 hint。**

**为什么它能这么工作（p119）**：

`[class_id, student_id]` 索引由这样的 key 对组成：

```
...
[53, 999617]
[53, 999780]
[53, 999916]
[54, 500001]
[54, 500009]
[54, 500048]
...
```

**由于在这些 key 对中，student ID 是有序的，所以为满足我们的排序，MongoDB 只需从 `class_id` 为 54 的第一个 key 对开始，走遍所有 key 对即可。**

###### 5.1.4.2 换排序字段：`final_grade`（p120）

> [!warning] 前面的例子是个"特例"
> **虽然我们已经用 `[class_id, student_id]` 索引处理完了本例查询的三个因素，但这个查询写法其实代表了复合索引问题的一个【特例】——因为【我们排序所用的字段同时也是我们过滤所用的字段之一】。**

**去掉特例性：改成按 `final_grade` 排序**

```javascript
> db.students.find({student_id:{$gt:500000}, class_id:54})
...          .sort({final_grade:1})
...          .explain("executionStats")
```

```javascript
"executionStats": {
  "executionSuccess": true,
  "nReturned": 9903,
  "executionTimeMillis": 136,
  "totalKeysExamined": 9903,
  "totalDocsExamined": 9903,
  "executionStages": {
    "stage": "SORT",
    "nReturned": 9903,
    "executionTimeMillisEstimate": 36,
    "works": 19809,
    "advanced": 9903,
    "needTime": 9905,
    ...
    "sortPattern": {
      "final_grade": 1
    },
    "memUsage": 2386623,
    "memLimit": 33554432,
    "inputStage": {
      "stage": "SORT_KEY_GENERATOR",
      ...
      "inputStage": {
        "stage": "IXSCAN",
        "keyPattern": {
          "class_id": 1,
          "student_id": 1
        },
        "indexName": "class_id_1_student_id_1",
        ...
        "keysExamined": 9903,
        "seeks": 1,
        ...
```

| 指标 | 按 `student_id` 排序 | 按 `final_grade` 排序 |
|---|---|---|
| `executionTimeMillis` | **37 ms** | **136 ms**（**慢了一个数量级**） |
| `totalKeysExamined` | 9,903 | 9,903（一样） |
| 有无 `SORT` stage | 无 | **有**（in-memory sort） |

- 虽然 136 ms **仍然很快**，但它**比按 `student_id` 排序时慢了一个数量级**，原因就是**现在在做内存排序**。

> [!tip] 为什么值得消灭内存排序
> **如果我们能通过更好的索引设计避免内存排序，就应该去做。**
> **这将使我们在【数据集规模】和【系统负载】两方面更易于扩展。**

**但要付出代价——这正是设计复合索引时的常态权衡**：

> [!warning] 权衡的本质
> **为了复合索引，经常需要【检查比返回文档数更多的键】才能避免内存排序。**
> **要用索引来排序，MongoDB 必须能够【按顺序走索引键】。这意味着我们必须把排序字段包含在复合索引的键当中。**

**新索引的键顺序应为：`[class_id, final_grade, student_id]`**

```javascript
> db.students.createIndex({class_id:1, final_grade:1, student_id:1})
```

> [!note] 排列原则（必背）
> **注意我们把【排序组件】放在【等值过滤器】之后、【多值过滤器】之前。**
> 效果分两步：
> 1. **这个索引会非常有选择性地收窄为此查询考虑的键集合**（靠 `class_id` 前缀）。
> 2. **然后，通过遍历该索引中匹配等值过滤器的 key 三元组，MongoDB 可以识别出匹配多值过滤器的记录，而这些记录会按 final grade 升序【排好序】。**

> [!warning] 代价
> **这个复合索引迫使 MongoDB 检查【比最终结果集更多】的文档的键。**
> **但是，通过用索引来保证我们拿到的是已排序文档，我们节省了执行时间。**

**再跑一次（p122-124）**：

```javascript
"executionStats": {
  "executionSuccess": true,
  "nReturned": 9903,
  "executionTimeMillis": 42,
  "totalKeysExamined": 9905,
  "totalDocsExamined": 9903,
  "executionStages": {
    "stage": "FETCH",
    ...
    "inputStage": {
      "stage": "IXSCAN",
      ...
      "keyPattern": {
        "class_id": 1,
        "final_grade": 1,
        "student_id": 1
      },
      "indexName": "class_id_1_final_grade_1_student_id_1",
      ...
      "indexBounds": {
        "class_id": [
          "[54.0, 54.0]"
        ],
        "final_grade": [
          "[MinKey, MaxKey]"
        ],
        "student_id": [
          "(500000.0, inf.0]"
        ]
      },
      "keysExamined": 9905,
      "seeks": 2,
      ...
```

| 指标 | `{class_id:1, student_id:1}` + 内存排序 | `{class_id:1, final_grade:1, student_id:1}` |
|---|---|---|
| `executionTimeMillis` | 136 ms | **42 ms** |
| `totalKeysExamined` | 9,903 | **9,905**（略多） |
| `nReturned` | 9,903 | 9,903 |
| `seeks` | 1 | **2** |
| SORT stage | 有 | **无** |

- 注意 `final_grade` 的 indexBounds 是 **`[MinKey, MaxKey]`**（因为查询没对 final_grade 过滤）。
- 书中提示：**这会因你的硬件以及系统上还在跑什么而不同**，但**你能看到获胜计划不再包含内存排序**，而是用我们刚创建的索引来满足查询（含排序）。

###### 5.1.4.3 复合索引设计准则总结（p124）

> [!abstract] 三大准则（本章最重要的三行）
> 设计复合索引时：
> 1. **等值过滤器的键（Keys for equality filters）应当排在最前面。**
> 2. **用于排序的键（Keys used for sorting）应当排在多值字段之前。**
> 3. **多值过滤器的键（Keys for multivalue filters）应当排在最后。**
>
> 即：**等值 → 排序 → 多值（ESR 规则）**。

> [!note] 适用范围的诚实说明
> 本节提供了设计复合索引的一些最佳实践的**具体示例**。
> **虽然这些准则并非在每种情况下都成立，但它们对大多数情况成立，并且【应当是你构造复合索引时首先考虑的思路】。**
> 最后一步别忘了：**按这套准则设计出复合索引后，要在【真实世界负载】下，针对该索引设计要支持的【各种查询模式】进行测试。**

###### 5.1.4.4 Choosing key directions（p124）

**背景**：到目前为止，我们所有的索引条目都按**升序（ascending，least-to-greatest）**排序。但**如果你需要按两个（或更多）条件排序，你可能需要让索引键走不同的方向**。

**例子**：回到 users 集合，假设要**按 age 从年轻到年长排序，并按 name 从 Z 到 A 排序**。之前的索引对这个需求效率很低：**在每个 age 分组内，用户名是按升序排的（A→Z，而不是 Z→A）**。

```javascript
> db.users.createIndex({"age" : 1, "username" : -1})
```

数据组织形态（p125）：

```
[21, user999600] -> 8765277104
[21, user999407] -> 8765252400
[21, user999390] -> 8765250224
...
[21, user100270] -> 8623545776
[21, user100266] -> 8623545264
[21, user100154] -> 8623530928
...
[30, user100168] -> 8623532720
[30, user100155] -> 8623531056
[30, user100098] -> 8623523760
```

- **age 从年轻到年长排列，且在每个 age 内，username 从 Z 到 A 排序**（考虑到我们的用户名是数字，实际是 9 到 0）。

**方向规则（四条，必背）**：

| 规则 | 说明 |
|---|---|
| ① 匹配你的排序方向 | **要确定索引该用什么方向，只需【匹配你的排序所用的方向】** |
| ② 反向索引等价 | **注意【反向索引】（把每个方向乘以 −1）是等价的**：`{"age" : 1, "username" : -1}` 与 `{"age" : -1, "username" : 1}` **适用于同样的查询** |
| ③ 需要第二个性 Sorting 就再建一个 | 如果应用还需要优化 `{"age" : 1, "username" : 1}` 的排序，**就必须再创建一个那种方向的索引** |
| ④ **单键排序时方向无所谓** | **索引方向只在你基于【多个条件】排序时才真正重要。**如果只按单个 key 排序，**MongoDB 同样轻松地反着读索引即可**：有 `{"age" : -1}` 的排序和 `{"age" : 1}` 的索引时，MongoDB 的优化效果与有 `{"age" : -1}` 索引一样好——**所以不要两个都建！** |

###### 5.1.4.5 Using covered queries（p125）

**背景**：在前面的例子里，**索引总是被用来找到正确的文档，然后顺着指针回去取实际文档**。

> [!note] 覆盖查询的定义（Covered Query）
> **但如果你的查询【只查找包含在索引中的那些字段】，它就不需要去取文档。**
> **当一个索引包含了查询所请求的【所有】值时，该查询被认为是被覆盖的（covered）。**
> **只要可行，就应优先使用覆盖查询，而不是回到文档里去取**——**这样你可以让工作集（working set）小得多。**

**要让查询能"只用索引"，两件事**：

1. **使用投影（projections）**（它把返回字段限制为你查询中指定的那些；见 p54 "Specifying Which Keys to Return"），**以避免返回 `_id` 字段（除非 `_id` 是索引的一部分）**。
2. **你可能还得为你并不查询的字段建索引** —— 所以**要在"更快的查询"的收益与"这会给写入带来的额外开销"之间做平衡**。

> [!note] 怎么从 explain 判断命中了覆盖查询（必考）
> **如果你对一个覆盖查询跑 explain，结果里会有一个【不是 `FETCH` 后代】的 `IXSCAN` stage**，并且**在 `executionStats` 中，`totalDocsExamined` 的值为 `0`。**

###### 5.1.4.6 Implicit indexes（p126）

**核心规律：复合索引可以"身兼数职"，对不同查询充当不同索引。**

- 如果我们有一个 `{"age" : 1, "username" : 1}` 上的索引，**`age` 字段的排序方式，与我们只有一个 `{"age" : 1}` 索引时【完全相同】**。
- 因此，**该复合索引可以像单靠 `{"age" : 1}` 索引那样被使用**。

**推广**：

> [!note] 前缀规则
> **这可以推广到任意多个键：如果一个索引有 N 个键，你会免费得到【这些键的任意前缀】上的一个"免费"索引。**
> 例：有 `{"a": 1, "b": 1, "c": 1, ..., "z": 1}`，**我们实际上就拥有了 `{"a": 1}`、`{"a": 1, "b" : 1}`、`{"a": 1, "b": 1, "c": 1}` …… 上的索引。**

> [!warning] 只对【前缀】成立，不对任意子集成立（易错）
> **注意这不适用于键的任意子集：**
> 那些会用 **`{"b": 1}`** 或 **`{"a": 1, "c": 1}`** 的查询（举例）**不会得到优化**。
> **只有那些能用上该索引的某个【前缀】的查询，才能利用它。**

##### 5.1.5 How $ Operators Use Indexes（p126）

**有些查询能比其他查询更高效地使用索引；有些查询根本无法使用索引。本节覆盖各种查询操作符如何被 MongoDB 处理。**

###### 5.1.5.1 Inefficient operators（p126）

> [!abstract] 总则
> **一般而言，取反（negation）是低效的。**

| 操作符 | 能不能用 **索引** | 具体表现 |
|---|---|---|
| **`$ne`** | **能用，但用得很不好** | **它必须查看除 `$ne` 所指定的那个之外的所有索引条目，因此基本上不得不扫描整个索引** |
| **`$not`** | **有时能用，但常常不知道怎么用** | **它可以反转基本范围**（`{"key" : {"$lt" : 7}}` 变成 `{"key" : {"$gte" : 7}}`）**和正则表达式**。**但大多数带 `$not` 的其他查询会退化成全表扫描（table scan）** |
| **`$nin`** | **不能** | **总是使用 table scan** |

**`$ne` 的索引范围示例**：对一个在字段 `i` 上有索引的集合：

```javascript
db.example.find({"i" : {"$ne" : 3}}).explain()
{
    "queryPlanner" : {
        ...,
        "parsedQuery" : {
            "i" : {
                "$ne" : "3"
            }
        },
        "winningPlan" : {
        {
            ...,
            "indexBounds" : {
                "i" : [
                    [
                        {
                            "$minElement" : 1
                        },
                        3
                    ],
                    [
                        3,
                        {
                            "$maxElement" : 1
                        }
                    ]
                ]
                }
            }
        },
        "rejectedPlans" : [ ]
    },
    "serverInfo" : {
        ...,
    }
}
```

> [!note] 两个 indexBounds 区间说明了什么
> **这个查询查看所有小于 3 的索引条目，以及所有大于 3 的索引条目。**
> **如果集合中有很大一片的值是 3，这可能还算高效；否则它必须检查几乎全部内容。**

> [!tip] 通用优化策略
> **如果你需要快速执行这类查询之一，想想是否能给查询加上另一个子句，让 MongoDB 在尝试做非索引匹配【之前】先用索引把结果集过滤到少量文档。**

###### 5.1.5.2 Ranges（p127）

**复合索引能帮助 MongoDB 高效执行带多个子句的查询。设计多字段索引时：**

> [!note] 排列法则（与 ESR 一致）
> **把将用于【精确匹配】的字段放在前面**（如 `"x" : 1`），**把范围放在最后**（如 `"y": {"$gt" : 3, "$lt" : 5}`）。
> **这让查询可以先为第一个索引键找到一个精确值，然后在该范围内搜索第二个索引范围。**

**示例 A：`{"age" : 1, "username" : 1}` 索引 —— 精确 + 范围（好）**

```javascript
> db.users.find({"age" : 47, "username" :
... {"$gt" : "user5", "$lt" : "user8"}}).explain('executionStats')
```

winningPlan 的 indexBounds：

```javascript
                "indexBounds": {
                    "age" : [
                        "[47.0, 47.0]"
                    ],
                    "username" : [
                        "(\"user5\", \"user8\")"
                    ]
                }
```

executionStats：

| 指标 | 数值 |
|---|---|
| `nReturned` | **2,742** |
| **`executionTimeMillis`** | **5** |
| **`totalKeysExamined`** | **2,742** |
| `totalDocsExamined` | 2,742 |
| `seeks` | **1** |
| stage | `FETCH` ← `IXSCAN`（`age_1_username_1`） |

> [!note] 执行语义
> **查询直接到 `age : 47`，然后在该范围内搜索介于 `user5` 和 `user8` 之间的用户名。**
> **`nReturned == totalKeysExamined == 2,742`，5 毫秒。**

**示例 B：`{"username" : 1, "age" : 1}` 索引 —— 同样的查询（差）**

```javascript
> db.users.find({"age" : 47, "username" : {"$gt" : "user5", "$lt" : "user8"}})
                .explain('executionStats')
```

实际 winningPlan（注意它选的是单键 `username_1`，并把复合 `username_1_age_1` 放进了 rejectedPlans）：

```javascript
        "winningPlan": {
            "stage": "FETCH",
            "filter": {
                "age": {
                    "$eq": 47
                }
            },
            "inputStage": {
                "stage": "IXSCAN",
                "keyPattern": {
                    "username": 1
                },
                "indexName": "username_1",
                ...
                "indexBounds": {
                    "username": [
                        "(\"user5\", \"user8\")"
                    ]
                }
            }
        },
        "rejectedPlans": [
            {
                "stage": "FETCH",
                "inputStage": {
                    "stage": "IXSCAN",
                    "keyPattern": {
                        "username": 1,
                        "age": 1
                    },
                    "indexName": "username_1_age_1",
                    ...
                    "indexBounds": {
                        "username": [
                            "(\"user5\", \"user8\")"
                        ],
                        "age": [
                            "[47.0, 47.0]"
                        ]
                    }
                }
            }
        ]
```

executionStats：

| 指标 | A：`age_1_username_1`（正确顺序） | B：`username_1_age_1`（错误顺序） |
|---|---|---|
| `nReturned` | **2,742** | **2,742** |
| **`executionTimeMillis`** | **5** | **369** |
| **`totalKeysExamined`** | **2,742** | **333,332** |
| `totalDocsExamined` | 2,742 | **333,332** |
| `seeks` | 1 | 1 |

> [!warning] 为什么 B 慢了 70 倍
> **查询必须查看 `user5` 到 `user8` 之间的所有用户，然后再从中挑出 `age : 47` 的那些**——因为**范围字段在前**时，`age` 的精确约束**变成了 FETCH 阶段的后置 `filter`**，无法用于收窄索引扫描范围。
> 注意 `totalKeysExamined`（333,332）远大于 `nReturned`（2,742），**这正是"选择性差"的典型信号**。

> [!warning] 书中给出的量化结论（p134 开头）
> **这迫使 MongoDB 扫描的索引条目数量是使用前一个索引时的 100 倍。**
> **在查询中使用【两个范围】基本上总是会迫使产生这种效率较低的查询计划。**

###### 5.1.5.3 OR queries（p134）

> [!note] 基本规则（写作本书时的状况）
> **截至本书写作时，MongoDB 每个查询只能使用一个索引。**
> 也就是说，如果你在 `{"x" : 1}` 上建了一个索引、又在 `{"y" : 1}` 上建了另一个，然后查询 `{"x" : 123, "y" : 456}`，**MongoDB 会使用你创建的其中一个索引，而不是两个都用。**

**唯一的例外是 `$or`**：

```javascript
db.foo.find({"$or" : [{"x" : 123}, {"y" : 456}]}).explain()
{
    "queryPlanner" : {
        "plannerVersion" : 1,
        "namespace" : "foo.foo",
        "indexFilterSet" : false,
        "parsedQuery" : {
            "$or" : [
                {
                    "x" : {
                        "$eq" : 123
                    }
                },
                {
                    "y" : {
                        "$eq" : 456
                    }
                }
            ]
        },
        "winningPlan" : {
            "stage" : "SUBPLAN",
            "inputStage" : {
                "stage" : "FETCH",
                "inputStage" : {
                    "stage" : "OR",
                    "inputStages" : [
                        {
                            "stage" : "IXSCAN",
                            "keyPattern" : {
                                "x" : 1
                            },
                            "indexName" : "x_1",
                            ...
                            "indexBounds" : {
                                "x" : [
                                    "[123.0, 123.0]"
                                ]
                            }
                        },
                        {
                            "stage" : "IXSCAN",
                            "keyPattern" : {
                                "y" : 1
                            },
                            "indexName" : "y_1",
                            ...
                            "indexBounds" : {
                                "y" : [
                                    "[456.0, 456.0]"
                                ]
                            }
                        }
                    ]
                }
            }
        },
        "rejectedPlans" : [ ]
    },
    "serverInfo" : {
    ...,
     },
    "ok" : 1
}
```

**机制**：**`$or` 可以为每个 `$or` 子句使用一个索引**，因为 **`$or` 执行两次查询然后合并（merge）结果**。如上所见，**这个 explain 需要对两个索引各做一次独立查询**（由两个 `IXSCAN` stage 表明）。

> [!warning] 两条实操结论
> 1. **一般而言，做两次查询再合并结果【远不如】做一次查询高效；因此，只要可能，优先用 `$in` 而不是 `$or`。**（呼应 4.2.2 的结论）
> 2. **如果你必须用 `$or`，记住 MongoDB 需要【遍历两次查询的结果并去重】**（删除那些匹配了多个 `$or` 子句的重复文档）。

> [!note] `$in` 的顺序不可控
> **跑 `$in` 查询时，除了排序，没有任何办法控制返回文档的顺序。**
> 例如 **`{"x" : {"$in" : [1, 2, 3]}}` 与 `{"x" : {"$in" : [3, 2, 1]}}` 返回的文档顺序相同。**

##### 5.1.6 Indexing Objects and Arrays（p136）

**MongoDB 允许你探入文档内部，在嵌套字段和数组上创建 **索引**。**

- **内嵌对象字段和数组字段可以与顶层字段组合进复合索引**；
- **虽然它们在某些方面很特殊，但大多数行为方式与"普通"索引字段一致。**

###### 5.1.6.1 Indexing embedded docs（p136）

**在内嵌文档的 key 上创建索引，与在普通 key 上创建索引的方式完全相同。**

```javascript
{
    "username" : "sid",
    "loc" : {
        "ip" : "1.2.3.4",
        "city" : "Springfield",
        "state" : "NY"
    }
}
```

```javascript
> db.users.createIndex({"loc.city" : 1})
```

- **你可以想嵌套多深就多深**：愿意的话可以索引 `"x.y.z.w.a.b.c"` 等等。

> [!warning] 关键区别：索引整个内嵌文档 ≠ 索引它的某个字段
> **注意，索引内嵌文档本身（`"loc"`）与索引该内嵌文档的某个字段（`"loc.city"`）行为【非常不同】。**
>
> | 索引对象 | 能帮到的查询 |
> |---|---|
> | **整个子文档 `"loc"`** | **只对"查询整个子文档"的查询有帮助**。查询优化器只能在【用正确顺序的字段描述整个子文档】的查询上使用该索引，例如 `db.users.find({"loc" : {"ip" : "123.456.789.000", "city" : "Shelbyville", "state" : "NY"}}})` |
> | **子字段 `"loc.city"`** | 能被 `db.users.find({"loc.city" : "Shelbyville"})` 这类查询使用 |
>
> **索引整个子文档的索引【不能】用于形如 `db.users.find({"loc.city" : "Shelbyville"})` 的查询。**

###### 5.1.6.2 Indexing arrays（p137）

**你也可以为数组建索引，这让你能用索引高效地搜索特定数组元素。**

场景：blog post 集合中每个文档是一篇 post，每篇有 `comments` 字段（comment 子文档的数组）。想找出最近被评论的 post：

```javascript
> db.blog.createIndex({"comments.date" : 1})
```

> [!warning] 代价：索引条目爆炸
> **为数组建索引会为数组的【每个元素】创建一个索引条目**，所以**如果一篇 post 有 20 条评论，它就会有 20 个索引条目**。
> **这使得数组索引比单值索引昂贵得多**：**对一次单独的 insert、update 或 remove，每个数组条目都可能要被更新（可能有成千上万个索引条目）。**

**与前面 `loc` 例子的差别**：

| 对比项 | 结论 |
|---|---|
| 能否"把整个数组作为单一实体"索引 | **不能**。索引一个数组字段，索引的是**数组的每个元素，而不是数组本身** |
| 是否保留位置信息 | **数组元素上的索引不保留任何位置概念：你无法用索引查询某个特定数组元素，例如 `comments.4`** |
| 变通：索引某个具体下标 | 可以这样：`> db.blog.createIndex({"comments.10.votes": 1})`；**但这个索引只对等于是第 11 个数组元素（数组从 0 开始）的查询有用** |

> [!warning] 复合多键索引的铁律：一个索引条目中【只能有一个字段】来自数组
> **这样做的目的是避免多个多键（multikey）索引带来的索引条目爆炸式增长：每一种可能的元素配对都必须被索引，导致每个文档产生 n*m 个索引条目。**
>
> 例如在 `{"x" : 1, "y" : 1}` 上有索引时：
> ```javascript
> > // x is an array - legal
> > db.multi.insert({"x" : [1, 2, 3], "y" : 1})
> >
> > // y is an array - still legal
> > db.multi.insert({"x" : 1, "y" : [4, 5, 6]})
> >
> > // x and y are arrays - illegal!
> > db.multi.insert({"x" : [1, 2, 3], "y" : [4, 5, 6]})
> cannot index parallel arrays [y] [x]
> ```
> **如果 MongoDB 真去索引最后一个例子，它就必须为 `{x:1,y:4}`、`{x:1,y:5}`、`{x:1,y:6}`、`{x:2,y:4}`、`{x:2,y:5}`、`{x:2,y:6}`、`{x:3,y:4}`、`{x:3,y:5}`、`{x:3,y:6}` 各创建一个索引条目**（而这些数组**只有三个元素长**）。
> 错误信息原文：**`cannot index parallel arrays [y] [x]`**。

###### 5.1.6.3 Multikey index implications（p138）

| 要点 | 内容 |
|---|---|
| 自动标记 | **如果任何文档在被索引的 key 上拥有数组字段，该索引会立即被标记为 multikey index** |
| 怎么看 | **可以从 explain 的输出中看出一个索引是否为 multikey：如果使用了 multikey 索引，`isMultikey` 字段将为 `true`** |
| **不可逆** | **一旦一个索引被标记为 multikey，它就永远无法取消这个标记，即使该字段包含数组的所有文档都被删除了。** **取消 multikey 的唯一办法是删除并重建该索引** |
| 性能 | **Multikey 索引可能比非 multikey 索引稍慢：许多索引条目可能指向同一个文档，因此 MongoDB 可能需要在返回结果之前做一些去重（deduplication）** |

##### 5.1.7 Index Cardinality（p138）

**定义**：**cardinality（基数）指一个字段在集合中有多少个不同的值。**

| 类别 | 例子 | cardinality |
|---|---|---|
| 极低 | **`gender`** 或 **`newsletter opt-out`** | 可能只有两个取值 → **非常低** |
| 高 | **`username`** 或 **`email`** | 每个文档一个唯一值 → **高** |
| 中间 | **`age`** 或 **`zip code`** | 介于两者之间 |

> [!note] 核心规律（必背）
> **一般而言，一个字段的 cardinality 越高，该字段上的索引就越有帮助。**
> 原因：**索引可以快速把搜索空间收窄到小得多的结果集。而对于低 cardinality 字段，索引一般无法排除那么多可能的匹配。**

**书里的例子（p138）**：

| 场景 | 过程 |
|---|---|
| 在 `gender` 上建索引，找名叫 Susan 的女性 | **只能把结果空间缩小约 50%**，然后还得**去逐个文档里查 `name`** |
| 在 `name` 上建索引（反过来） | **可以立刻把结果集缩小到名叫 Susan 的极小部分用户**，然后再去这些文档里检查 gender |

> [!abstract] 经验法则
> **试着在【高 cardinality 的 key】上创建索引，或者至少把高 cardinality 的 key 放在复合索引中靠前的位置（在低 cardinality 的 key 之前）。**

#### 5.2 explain Output（p138）

> [!tip] 本节定位
> 正如你所见，**explain 给你关于查询的大量信息。它是诊断慢查询最重要的工具之一。**
> **你可以在任何查询末尾加上一次 `explain` 调用**（就像加 `sort` 或 `limit` 那样，**但 `explain` 必须是最后一个调用**），从而得知哪些索引被使用了以及如何使用。

**三种变体**：

- **你最常看到的两种 explain 输出：针对【有索引】和【无索引】的查询。**
- **特殊索引类型可能产生略有不同的查询计划，但大多数字段应当相似。**
- **分片会返回一组 explain 的聚合结果**（如第 14 章所述），因为**它要在多台服务器上运行该查询**。

##### 5.2.1 基本的无索引 explain（p139）

**你可以判断一个查询没有使用索引，因为它使用了 `COLLSCAN`。**

##### 5.2.2 有索引的 explain（p139）

**最简单的情形**（这里给 `age` 加了索引）**大致如下**：

```javascript
> db.users.find({"age" : 42}).explain('executionStats')
{
    "queryPlanner" : {
        "plannerVersion" : 1,
        "namespace" : "test.users",
        "indexFilterSet" : false,
        "parsedQuery" : {
            "age" : {
                "$eq" : 42
            }
        },
        "winningPlan" : {
            "stage" : "FETCH",
            "inputStage" : {
                "stage" : "IXSCAN",
                "keyPattern" : {
                    "age" : 1,
                    "username" : 1
                },
                "indexName" : "age_1_username_1",
                "isMultiKey" : false,
                "multiKeyPaths" : {
                    "age" : [ ],
                    "username" : [ ]
                },
                "isUnique" : false,
                "isSparse" : false,
                "isPartial" : false,
                "indexVersion" : 2,
                "direction" : "forward",
                "indexBounds" : {
                    "age" : [
                        "[42.0, 42.0]"
                    ],
                    "username" : [
                        "[MinKey, MaxKey]"
                    ]
                }
            }
        },
        "rejectedPlans" : [ ]
    },
    "executionStats" : {
        "executionSuccess" : true,
        "nReturned" : 8449,
        "executionTimeMillis" : 15,
        "totalKeysExamined" : 8449,
        "totalDocsExamined" : 8449,
        "executionStages" : {
            "stage" : "FETCH",
            "nReturned" : 8449,
            "executionTimeMillisEstimate" : 10,
            "works" : 8450,
            "advanced" : 8449,
            "needTime" : 0,
            "needYield" : 0,
            "saveState" : 66,
            "restoreState" : 66,
            "isEOF" : 1,
            "invalidates" : 0,
            "docsExamined" : 8449,
            "alreadyHasObj" : 0,
            "inputStage" : {
                "stage" : "IXSCAN",
                "nReturned" : 8449,
                "executionTimeMillisEstimate" : 0,
                "works" : 8450,
                "advanced" : 8449,
                "needTime" : 0,
                "needYield" : 0,
                "saveState" : 66,
                "restoreState" : 66,
                "isEOF" : 1,
                "invalidates" : 0,
                "keyPattern" : {
                    "age" : 1,
                    "username" : 1
                },
                "indexName" : "age_1_username_1",
                "isMultiKey" : false,
                "multiKeyPaths" : {
                    "age" : [ ],
                    "username" : [ ]
                },
                "isUnique" : false,
                "isSparse" : false,
                "isPartial" : false,
                "indexVersion" : 2,
                "direction" : "forward",
                "indexBounds" : {
                    "age" : [
                        "[42.0, 42.0]"
                    ],
                    "username" : [
                        "[MinKey, MaxKey]"
                    ]
                },
                "keysExamined" : 8449,
                "seeks" : 1,
                "dupsTested" : 0,
                "dupsDropped" : 0,
                "seenInvalidated" : 0
            }
        }
    },
    "serverInfo" : {
        "host" : "eoinbrazil-laptop-osx",
        "port" : 27017,
        "version" : "4.0.12",
        "gitVersion" : "5776e3cbf9e7afe86e6b29e22520ffb6766e95d4"
    },
    "ok" : 1
}
```

> [!info] 原文小瑕疵标注
> 书中紧接着写："**这个输出首先告诉你使用了哪个索引：`imdb.rating`。**"——但**本例实际用的索引是 `age_1_username_1`**，`imdb.rating` 显然是**从别处示例遗留下来的文字（笔误）**。请以上面的 JSON 为准。

##### 5.2.3 explain 关键字段逐条解读（p141）

| 字段 | 本例值 | 含义 |
|---|---|---|
| **`isMultiKey`** | `false` | **如果此查询使用了 multikey 索引（见 p114 "Indexing Objects and Arrays"），该字段为 `true`** |
| **`nReturned`** | `8449` | **查询返回的文档数量** |
| **`totalDocsExamined`** | `8449` | **MongoDB 不得不顺着索引指针去访问磁盘上实际文档的次数**。如果**查询包含不属于索引的条件、或请求了不包含在索引中的字段，MongoDB 就必须查找每个索引条目所指向的文档** |
| **`totalKeysExamined`** | `8449` | **查看过的索引条目数**（前提是用了索引）。**如果这是一次 table scan，它就是被检查的文档数** |
| **`stage`** | `IXSCAN` | **MongoDB 能够使用 **索引** 完成此查询；否则 `COLSCAN`（原文如此，实际多数位置写作 `COLLSCAN`）表示它不得不执行一次集合扫描来完成查询** |
| **`needYield`** | `0` | **此查询让出（暂停）以允许写请求继续的次数。如果有写在等待，查询会周期性地释放它们的锁让写继续。本系统上没有写在等待，所以查询从未 yield** |
| **`executionTimeMillis`** | `15` | **数据库执行该查询所花的毫秒数。这个数字越低越好** |
| **`indexBounds`** | 见下 | **描述索引是如何被使用的，给出被遍历的索引范围** |

其余辅助字段：

| 字段 | 含义 |
|---|---|
| `executionTimeMillisEstimate` | 该 stage 的估算耗时（注意与 `executionTimeMillis` 区分） |
| `works` / `advanced` / `needTime` | 查询执行单元计数；`needTime` 大说明大量工作未完成统治者需要更多调用 |
| `saveState` / `restoreState` | 因 yield 而保存/恢复状态的次数 |
| `isEOF` | 是否已到达流的末端 |
| `invalidates` | 使正在被使用的状态失效的次数 |
| `keysExamined` / `seeks` | IXSCAN 层级的索引键查看数与定位次数 |
| `dupsTested` / `dupsDropped` | multikey 去重相关的计数 |

**关于 `indexBounds` 的具体解读**：

> [!note] 为什么 username 是 `[MinKey, MaxKey]`
> **本例中，因为查询的第一个子句是精确匹配，索引只需要查看那个值：42。**
> **第二个索引键是自由变量，因为查询没有对它指定任何限制。** 因此，数据库在 `age : 42` 内部**查找介于负无穷（`$minElement : 1`）与无穷（`$maxElement : 1`）之间的 username 值**。

**本节例子的一个关键观察（p142）**：

> [!warning] `executionTimeMillis` 不一定是你要的那个数字
> 本例中 MongoDB **发现了所有匹配文档**（因为 `totalKeysExamined` 与 `totalDocsExamined` 相同）。**然而，查询被告知要返回匹配文档中的每一个字段，而索引只包含 `age` 和 `username` 字段** → 必然要回表 FETCH。
> 另外：**`executionTimeMillis` 报告查询执行有多快，从服务器收到请求算起直到发出响应。然而，它可能并不总是你要找的那个数字。如果 MongoDB 尝试了多个查询计划，`executionTimeMillis` 会反映【它们全部】跑完所花的时间，而不是被选为最优的那个所花的时间。**

##### 5.2.4 两个竞争索引时谁胜出（p142）

**场景**：`{"username" : 1, "age" : 1}` 与 `{"age" : 1, "username" : 1}` 两个索引都在。查询 `username` 和 `age` 会发生什么？**取决于查询：**

**情形 A：username 精确 + age 范围**

```javascript
> db.users.find({"age" : {$gt : 10}, "username" : "user2134"}).explain()
```

```javascript
        "winningPlan" : {
            "stage" : "FETCH",
            "filter" : {
                "age" : {
                    "$gt" : 10
                }
            },
            "inputStage" : {
                "stage" : "IXSCAN",
                "keyPattern" : {
                    "username" : 1
                },
                "indexName" : "username_1",
                ...
                "indexBounds" : {
                    "username" : [
                        "[\"user2134\", \"user2134\"]"
                    ]
                }
            }
        },
        "rejectedPlans" : [
            {
                "stage" : "FETCH",
                "inputStage" : {
                    "stage" : "IXSCAN",
                    "keyPattern" : {
                        "age" : 1,
                        "username" : 1
                    },
                    "indexName" : "age_1_username_1",
                    ...
                    "indexBounds" : {
                        "age" : [
                            "(10.0, inf.0]"
                        ],
                        "username" : [
                            "[\"user2134\", \"user2134\"]"
                        ]
                    }
                }
            }
        ]
```

- **我们在 `username` 上做精确匹配、在 `age` 上做范围查询，所以数据库选择使用 `{"username" : 1, "age" : 1}` 索引（此处实际生效的是其前缀 `username_1`），把查询的项【倒了过来】。**

**情形 B：age 精确 + username 范围（正则）**

```javascript
> db.users.find({"age" : 14, "username" : /.*/}).explain()
```

```javascript
        "winningPlan" : {
            "stage" : "FETCH",
            "inputStage" : {
                "stage" : "IXSCAN",
                "filter" : {
                    "username" : {
                        "$regex" : ".*"
                    }
                },
                "keyPattern" : {
                    "age" : 1,
                    "username" : 1
                },
                "indexName" : "age_1_username_1",
                ...
                "indexBounds" : {
                    "age" : [
                        "[14.0, 14.0]"
                    ],
                    "username" : [
                        "[\"\", {})",
                        "[/.*/, /.*/]"
                    ]
                }
            }
        },
```

- **如果我们反过来查询精确的 age 和一个范围的名字，MongoDB 会使用另一个索引**（此处 `age_1_username_1`）。
- 注意正则导致的 username indexBounds 分为两段：`["", {})` 与 `[/.*/, /.*/]`。

##### 5.2.5 用 hint 强制（p146）

```javascript
> db.users.find({"age" : 14, "username" : /.*/}).hint({"username" : 1, "age" : 1})
```

> [!warning] 强制之前先验证（书中明确提醒）
> **如果你发现 Mongo 对某个查询使用了你不想要的索引，可以用 `hint` 强制它使用某个索引。**
> **但如果一个查询没有使用你想要的索引、而你用 hint 改变了它，在【部署之前】要先对 hint 后的查询跑一次 explain。**
> **如果你强迫 MongoDB 在一个它【根本不知道怎么用索引】的查询上使用索引，你最终可能让这个查询变得比不用索引时【更低效】。**

#### 5.3 When Not to Index（p147）

> [!abstract] 核心权衡
> **索引 在检索数据的【小子集】时最有效，有些类型的查询没有索引反而更快。**
> **当你需要获取集合中【更大百分比】的数据时，索引会变得越来越低效**，因为**使用索引需要两次查找：一次查看索引条目，一次顺着索引指针去取文档；而集合扫描只需要一次：查看文档。**
> **在最坏情况下（返回集合中的所有文档），使用索引会多花一倍的查找次数，而且通常比集合扫描显著更慢。**

> [!note] 没有硬性规则
> **不幸的是，关于索引何时有帮助、何时有妨碍，并没有一条铁律**——**它实际上取决于你的数据、索引、文档的大小以及平均结果集**（表 5-1）。
> **作为一个经验法则：如果查询返回集合的 30% 或更多，索引往往会减慢速度。** **但这个数字可能在 2% 到 60% 之间变化。**

> [!warning] 原文自相矛盾（显式标注）
> 上一句原文为："**As a rule of thumb, an index often speeds things up if the query is returning 30% or more of the collection.**"（直译：查询返回集合 **30% 或更多**时，索引往往【加速】查询。）
> 这与本段开头"结果集占比越大索引越低效"的**总体论点是相反的**——**按上下文与表 5-1 判断，此处应为 "slows things down"（减速）才自洽**。
> **本书此处存在用词矛盾/笔误，记忆请以"返回大比例数据时索引往往无效甚至有害"为准。**

**表 5-1. Properties that affect the effectiveness of indexes（p147）**

| **Indexes often work well for（索引通常有效）** | **Collection scans often work well for（集合扫描通常有效）** |
|---|---|
| Large collections | Small collections |
| Large documents | Small documents |
| Selective queries | Nonselective queries |

**一个真实演变例子（p147）**：

```javascript
> db.entries.find({"created_at" : {"$lt" : hourAgo}})
```

| 时间点 | 现象 |
|---|---|
| 刚上线 | **结果集很小，查询瞬间返回** |
| 几周后 | **开始是很多数据了** |
| 一个月后 | **这个查询已经跑得太慢了** |

- 我们给 `created_at` 建了索引来加速这个查询，但随数据增长它最终变成了"返回大部分数据集"的查询。
- **对大多数应用来说，这大概是"错误的"查询**：**你真的想要一个返回你大部分数据集的查询吗？大多数应用（尤其是数据集大的那些）并不想要。**
- **但也有一些合理场景你会想要大部分或全部数据**：例如**把数据导出到报表系统**或**用于批处理作业**。这些情况下，你会希望**尽快返回数据集的这个大比例部分**。

#### 5.4 Types of Indexes（p148）

**构建索引时可以指定若干索引选项来改变索引的行为方式。下面几节描述最常见的变体；更高级或特殊场景的选项在下一章描述。**

##### 5.4.1 Unique Indexes（p148）

**唯一索引保证每个值在索引中最多出现一次。**

```javascript
> db.users.createIndex({"firstname" : 1},
... {"unique" : true, "partialFilterExpression":{
     "firstname": {$exists: true } } } )
{
    "createdCollectionAutomatically" : false,
    "numIndexesBefore" : 3,
    "numIndexesAfter" : 4,
    "ok" : 1
}
```

> [!info] 原文示例的小混乱标注
> 书中这句话的表述与代码并不完全一致：文字说"**确保没有两个文档能在 `username` key 上取相同值**"，但示例实际建的是 **`firstname`** 上的唯一索引（并带 `partialFilterExpression`）。**按原样保留，注意别把字段名记混。**

**违反唯一约束时的样子**：

```javascript
> db.users.insert({firstname: "bob"})
WriteResult({ "nInserted" : 1 })
> db.users.insert({firstname: "bob"})
WriteResult({
  "nInserted" : 0,
  "writeError" : {
    "code" : 11000,
    "errmsg" : "E11000 duplicate key error collection: test.users index:
               firstname_1 dup key: { : \"bob\" }"
  }
})
```

- 检查集合会看到**只有第一个 "bob" 被存储**。

> [!warning] 性能建议
> **抛出 duplicate key 异常并不是很高效，所以请把 unique 约束用于【偶尔出现的重复】，而不是用来每秒过滤掉海量的重复。**

**你大概已经熟悉的那个唯一索引：`_id` 上的索引** —— **它在你创建集合时被自动创建。这是一个普通的唯一索引**（**唯一区别是它不能被删除，而其他唯一索引可以**）。

> [!warning] 缺失字段 = null（唯一索引的经典陷阱，p149）
> **如果一个 key 不存在，索引会把该文档的值存为 `null`。**
> **这意味着：如果你创建了唯一索引，然后试图插入【多于一个】缺少该被索引字段的文档，插入会失败——因为你已经有一个值为 null 的文档了。**
> 处理办法见 p128 "Partial Indexes"。

**索引键大小限制的历史变化**：

| 版本 | 行为 |
|---|---|
| **某些情况下一个值不会被索引**：**索引桶（index buckets）大小有限，如果某个索引条目超过了它，它就不会被包含在索引中** | 这会造成困惑，**因为它让文档对使用该索引的查询"不可见"** |
| **MongoDB 4.2 之前** | **一个字段必须小于 1,024 字节才能被包含在索引中** |
| **MongoDB 4.2 及之后** | **这个约束被移除了** |
| 报错行为 | **如果某个文档的字段因大小原因无法被索引，MongoDB 【不会】返回任何类型的错误或警告** |
| 推论 | **这意味着【长于 8 KB】的 key 不受唯一索引约束的限制：例如你可以插入相同的 8 KB 字符串** |

**Compound unique indexes（p149）**

**你也可以创建复合唯一索引。如果这么做，单个 key 可以有相同的值，但【一个索引条目中所有 key 的值的组合】在索引中最多只能出现一次。**

例如在 `{"username" : 1, "age" : 1}` 上有唯一索引时，以下插入**都是合法的**：

```javascript
> db.users.insert({"username" : "bob"})
> db.users.insert({"username" : "bob", "age" : 23})
> db.users.insert({"username" : "fred", "age" : 23})
```

但是，**试图插入这些文档中任意一个的第二份拷贝都会导致 duplicate key 异常。**

> [!note] 真实案例：GridFS
> **GridFS —— MongoDB 存储大文件的标准方法（见 p156 "Storing Files with GridFS"）——就使用了复合唯一索引。**
> **存放文件内容的那个集合在 `{"files_id" : 1, "n" : 1}` 上有一个唯一索引**，这允许形如下列（节选）的文档共存：
> ```javascript
> {"files_id" : ObjectId("4b23c3ca7525f35f94b60a2d"), "n" : 1}
> {"files_id" : ObjectId("4b23c3ca7525f35f94b60a2d"), "n" : 2}
> {"files_id" : ObjectId("4b23c3ca7525f35f94b60a2d"), "n" : 3}
> {"files_id" : ObjectId("4b23c3ca7525f35f94b60a2d"), "n" : 4}
> ```
> **注意所有 `files_id` 的值都一样，但 `n` 不同。**

**Dropping duplicates（p150）**

**如果你试图在一个已有集合上构建唯一索引，只要存在重复值，它就构建失败：**

```javascript
> db.users.createIndex({"age" : 1}, {"unique" : true})
WriteResult({
    "nInserted" : 0,
    "writeError" : {
        "code" : 11000,
        "errmsg" : "E11000 duplicate key error collection:
                   test.users index: age_1 dup key: { : 12 }"
    }
})
```

> [!tip] 怎么办
> **一般而言，你需要处理你的数据（聚合框架可以帮忙），找出重复在哪里，以及拿它们怎么办。**

##### 5.4.2 Partial Indexes（p150）

**动机**：上一节说过**唯一索引把 `null` 当做一个值**，所以**你不能让多个文档缺少那个 key 同时还保留唯一索引**。然而**有很多情况你希望唯一索引【只在该 key 存在时】才被强制**。

> [!note] 与 RDBMS sparse index 的区别（书中特别澄清）
> **MongoDB 中的部分索引【只在数据的一个子集上】创建。**
> **这与关系数据库上的 sparse index 不同**——后者的做法是**创建更少的索引条目指向一个数据块**，但 **RDBMS 中所有数据块都会有一个关联的 sparse index 条目**。

**创建方式**：包含 **`partialFilterExpression`** 选项。**部分索引代表了稀疏索引（sparse indexes）功能的超集**，用一个**表示过滤表达式的文档**来指定。

```javascript
> db.users.ensureIndex({"email" : 1}, {"unique" : true, "partialFilterExpression" :
... { email: { $exists: true } }})
```

场景：**提供 email 地址是可选的，但如果提供了就应当唯一。**

- **部分索引不一定非得是唯一的。要创建非唯一的部分索引，只需不包含 `unique` 选项即可。**

> [!warning] 部分索引最危险的副作用：同一查询可能返回不同结果
> **需要注意的一点是：同一个查询可能根据【是否使用了该部分索引】返回不同的结果。**
>
> ```javascript
> > db.foo.find()
> { "_id" : 0 }
> { "_id" : 1, "x" : 1 }
> { "_id" : 2, "x" : 2 }
> { "_id" : 3, "x" : 3 }
> ```
> 在 `x` 上建索引之前：
> ```javascript
> > db.foo.find({"x" : {"$ne" : 2}})
> { "_id" : 0 }
> { "_id" : 1, "x" : 1 }
> { "_id" : 3, "x" : 3 }
> ```
> **如果我们在 `x` 上创建一个部分索引，`_id : 0` 的文档不会被包含在索引中。** 于是现在如果用索引查 `x`：
> ```javascript
> > db.foo.find({"x" : {"$ne" : 2}})
> { "_id" : 1, "x" : 1 }
> { "_id" : 3, "x" : 3 }
> ```
> **MongoDB 会使用索引，并且不返回 `{"_id" : 0}` 这个文档。**
> **如果你需要那些缺失字段的文档，可以用 `hint` 强制它做一次 table scan。**

#### 5.5 Index Administration（p151）

**可以用 `createIndex` 函数创建新索引。一个索引每个集合只需要创建一次；如果你再次尝试创建同一个索引，什么都不会发生。**

> [!note] 索引元数据存储在哪里
> **关于数据库索引的所有信息都存储在 `system.indexes` 集合中。**
> **这是一个保留集合，所以你不能修改它的文档或从中删除文档。你只能通过 `createIndex`、`createIndexes` 和 `dropIndexes` 这些数据库命令来操作它。**
> 也可以直接运行 **`db.collectionName.getIndexes()`** 查看某个集合上所有索引的信息：

```javascript
> db.students.getIndexes()
[
    {
        "v" : 2,
        "key" : {
            "_id" : 1
        },
    "name" : "_id_",
    "ns" : "school.students"
    },
    {
    "v" : 2,
    "key" : {
        "class_id" : 1
    },
    "name" : "class_id_1",
    "ns" : "school.students"
    },
    {
    "v" : 2,
    "key" : {
        "student_id" : 1,
        "class_id" : 1
    },
    "name" : "student_id_1_class_id_1",
    "ns" : "school.students"
    }
]
```

> [!note] 两个重要字段
> - **`key` 和 `name` 是重要的字段。**
> - **`key` 可用于 hint 以及其他必须指定索引的地方。这是字段顺序重要的地方：`{"class_id" : 1, "student_id" : 1}` 上的索引【不等同于】`{"student_id" : 1, "class_id" : 1}` 上的索引。**
> - **索引 `name` 被用作许多管理型索引操作（如 `dropIndexes`）的标识符。**
> - **一个索引是否为 multikey【并没有】在它的 spec 里被指明。**

**`"v"` 字段**：**内部用于索引版本控制。如果你有任何索引连一个 `"v" : 1` 字段都没有，它们正以一种较老、较低效的格式存储。你可以【确保你至少运行 MongoDB 2.0 版】并【删除并重建这些索引】来升级它们。**

##### 5.5.1 Identifying Indexes（p152）

**一个集合中的每个索引都有一个唯一标识它的名字，服务器用它来删除或操作该索引。**

**默认命名规则**：

```
keyname1_dir1_keyname2_dir2_..._keynameN_dirN
```

- `keynameX` = 索引的 key
- `dirX` = 索引的方向（`1` 或 `-1`）

**如果索引包含超过几个 key，这个名字会变得很笨重，所以你可以把自己的名字作为 `createIndex` 的一个选项来指定：**

```javascript
> db.soup.createIndex({"a" : 1, "b" : 1, "c" : 1, ..., "z" : 1},
... {"name" : "alphabet"})
```

> [!note] 为什么要自定义名字
> **索引名字中的字符数是有限制的，所以复杂的索引可能需要创建自定义名字。**
> **调用 `getLastError` 会显示索引创建是否成功，或者为什么没成功。**

##### 5.5.2 Changing Indexes（p152）

**随着应用的成长与变化，你可能会发现数据或查询变了，曾经好用的索引不再好用了。可以用 `dropIndex` 命令移除不需要的索引：**

```javascript
> db.people.dropIndex("x_1_y_1")
{ "nIndexesWas" : 3, "ok" : 1 }
```

> [!note] 用 `name` 字段指定要删哪个索引。

**索引构建方式的版本演进（重要运维知识）**：

| 版本 / 方式 | 行为 |
|---|---|
| **4.2 之前，前台构建（默认）** | **MongoDB 会尽可能快地构建索引，【阻塞该数据库上的所有读写】直到索引构建完成** |
| **4.2 之前，`"background"` 选项** | **让索引构建偶尔让位（yield）给其他操作，使数据库对读写保持一定响应性。但它【仍可能】对你的应用造成严重影响**（详见 p283 "Building Indexes"）。**后台索引构建也【比前台慢得多】** |
| **MongoDB 4.2 引入：hybrid index build（混合索引构建）** | **它【只在索引构建的开始和结束时持有排他锁】；构建过程的其余部分会让位给交错的读写操作。它在 MongoDB 4.2 中【取代了】前台与后台这两种索引构建类型** |

> [!tip] 两个额外提示
> 1. **如果可以选：【在已有文档上创建索引】比"先创建索引再插入所有文档"【略快一些】。**
> 2. **更多关于构建索引的运维方面内容见第 19 章。**

> [!question] 第 5 章自测
> 1. 不使用索引的查询叫什么？怎么从 explain 里认出它？
> 2. 三个数字 `nReturned` / `totalKeysExamined` / `totalDocsExamined` 各代表什么？理想关系是什么？
> 3. 覆盖查询（covered query）在 explain 里的两个特征？
> 4. MongoDB 是怎么选索引的？（竞赛 + trial period + plan cache）什么会导致 plan cache 被清空？
> 5. 什么情况下会触发 32 MB 排序错误？错误码与确切字节数？
> 6. **复合索引 ESR 三条准则**分别是什么？为什么 `class_id, student_id` 优于 `student_id, class_id`？
> 7. 隐式索引（前缀）规则？`{a,b,c}` 能优化 `{b}` 或 `{a,c}` 吗？
> 8. `$ne` / `$not` / `$nin` 使用索引的能力分别如何？
> 9. 索引方向的规则？单键排序时是否需要两个方向的索引？
> 10. multikey 索引能否取消 multikey 标记？并行数组为什么非法？
> 11. 部分索引为什么会让同一查询返回不同结果？
> 12. 索引构建：4.2 前后有何不同？

---

### 第 6 章 Special Index and Collection Types（p155）

> [!tip] 本章定位
> 五种"特殊能力"一次讲清：**Capped collections（队列式数据）→ TTL indexes（缓存）→ Full-text indexes（简单字符串搜索）→ Geospatial indexes（2D 与球面几何）→ GridFS（存大文件）**。
> 复习建议：把每种类型的**创建命令**、**适用/不适用场景**、**硬性限制**三件事列成卡片。

#### 6.1 Geospatial Indexes（p155）

**MongoDB 有两种地理空间索引：`2dsphere` 和 `2d`。**

| 索引类型 | 几何模型 | 适用 |
|---|---|---|
| **`2dsphere`** | **球面几何**，基于 **WGS84 datum（基准）** 为地球表面建模；**该 datum 把地球表面建模为一个 oblate spheroid（扁椭球），意味着两极有一定程度的扁平** | **因此用 2dsphere 索引的距离计算【考虑了地球的形状】，对例如两座城市之间的距离提供更准确的处理** |
| **`2d`** | 平面 | **用于存储在二维平面上的点**（use 2d indexes for points stored on a two-dimensional plane） |

> [!note] 一句话选择标准
> **要处理真实地球表面上的球面距离 → `2dsphere`；只是在一个平面上做 2D 计算 → `2d`。**

**GeoJSON 三种几何体（point / line / polygon）**：

- **`2dsphere` 允许你以 GeoJSON 格式指定点、线和多边形。**
- **一个点由一个两元素数组给出，表示 `[longitude, latitude]`（[经度, 纬度]）**。

**Point**：

```javascript
{
    "name" : "New York City",
    "loc" : {
        "type" : "Point",
        "coordinates" : [50, 2]
    }
}
```

**LineString**：

```javascript
{
    "name" : "Hudson River",
    "loc" : {
        "type" : "LineString",
        "coordinates" : [[0,1], [0,2], [1,2]]
    }
}
```

**Polygon**（**与 line 的指定方式相同——一个点的数组——但 `type` 不同**）：

```javascript
{
    "name" : "New England",
    "loc" : {
        "type" : "Polygon",
        "coordinates" : [[0,1], [0,2], [1,2]]
    }
}
```

> [!warning] 字段名约束
> **我们命名"loc"这个外层字段可以叫任何名字，但【内嵌对象中的字段名是由 GeoJSON 规定的，不能更改】**（即必须是 `type` 与 `coordinates`）。

**创建 geospatial 索引**：用 `createIndex` 指定 `"2dsphere"` 类型。

```javascript
> db.openStreetMap.createIndex({"loc" : "2dsphere"})
```

> [!note] 创建方法
> **要创建 2dsphere 索引，向 `createIndex` 传入一个文档，指定【包含你想为该集合索引的几何形状的字段】，并把 `"2dsphere"` 作为其值。**

##### 6.1.1 Types of Geospatial Queries（p156）

**三种地理空间查询：`intersection（相交）`、`within（包含于）`、`nearness（邻近）`。**

- **你把你正在寻找的东西指定为一个形如 `{"$geometry" : geoJsonDesc}` 的 GeoJSON 对象。**

**① `$geoIntersects`（相交）**

```javascript
> db.openStreetMap.find(
... {"loc" : {"$geoIntersects" : {"$geometry" : eastVillage}}})
```

- 上例 eastern village 的多边形定义如下（East Village, New York City）：

```javascript
> var eastVillage = {
... "type" : "Polygon",
... "coordinates" : [
...  [
...    [ -73.9732566, 40.7187272 ],
...    [ -73.9724573, 40.7217745 ],
...    [ -73.9717144, 40.7250025 ],
...    [ -73.9714435, 40.7266002 ],
...    [ -73.975735, 40.7284702 ],
...    [ -73.9803565, 40.7304255 ],
...    [ -73.9825505, 40.7313605 ],
...    [ -73.9887732, 40.7339641 ],
...    [ -73.9907554, 40.7348137 ],
...    [ -73.9914581, 40.7317345 ],
...    [ -73.9919248, 40.7311674 ],
...    [ -73.9904979, 40.7305556 ],
...    [ -73.9907017, 40.7298849 ],
...    [ -73.9908171, 40.7297751 ],
...    [ -73.9911416, 40.7286592 ],
...    [ -73.9911943, 40.728492 ],
...    [ -73.9914313, 40.7277405 ],
...    [ -73.9914635, 40.7275759 ],
...    [ -73.9916003, 40.7271124 ],
...    [ -73.9915386, 40.727088 ],
...    [ -73.991788, 40.7263908 ],
...    [ -73.9920616, 40.7256489 ],
...    [ -73.9923298, 40.7248907 ],
...    [ -73.9925954, 40.7241427 ],
...    [ -73.9863029, 40.7222237 ],
...    [ -73.9787659, 40.719947 ],
...    [ -73.9772317, 40.7193229 ],
...    [ -73.9750886, 40.7188838 ],
...    [ -73.9732566, 40.7187272 ]
...  ]
... ]}
```

> [!note] 结果含义
> **这会找出所有位于纽约市 East Village 中、含有一个点的【点 / 线 / 多边形】文档。**

**② `$geoWithin`（完全包含于）**

```javascript
> db.openStreetMap.find({"loc" : {"$geoWithin" : {"$geometry" : eastVillage}}})
```

- 用途例："**东村（East Village）里有哪些餐厅？**"
- **与第一个查询不同，这不会返回那些【仅仅穿过】东村的东西（如街道），或者【部分重叠】它的东西（如描述曼哈顿的多边形）。**

**③ `$near`（邻近）**

```javascript
> db.openStreetMap.find({"loc" : {"$near" : {"$geometry" : eastVillage}}})
```

> [!note] 唯一的排序语义
> **注意 `$near` 是唯一隐含排序的地理空间操作符：`$near` 的结果【总是】按距离顺序返回，从最近到最远。**

##### 6.1.2 Using Geospatial Indexes（p158）

**MongoDB 的地理空间索引让你能在一个包含地理空间形状与点的集合上高效执行空间查询。**

**示例应用：帮用户在纽约市找餐厅的手机应用，必须做到三件事**：

1. **确定用户当前所在的社区（neighborhood）**
2. **显示该社区里餐厅的数量**
3. **找出指定距离范围内的餐厅**

**我们将用一个 `2dsphere` 索引来查询这些球面几何数据。**

###### 2D versus spherical geometry in queries（p158）

**地理空间查询可以使用球面或 2D（平面）几何，这取决于【查询本身】和【正在使用的索引类型】。**

**表 6-1. Query types and geometries in MongoDB（p158-159）**

| Query type | Geometry type |
|---|---|
| `$near`（GeoJSON point, 2dsphere index） | Spherical |
| `$near`（legacy coordinates, 2d index） | Flat |
| `$geoNear`（GeoJSON point, 2dsphere index） | Spherical |
| `$geoNear`（legacy coordinates, 2d index） | Flat |
| `$nearSphere`（GeoJSON point, 2dsphere index） | Spherical |
| `$nearSphere`（legacy coordinates, 2d index）ᵃ | Spherical |
| `$geoWithin : { $geometry: ... }` | Spherical |
| `$geoWithin: { $box: ... }` | Flat |
| `$geoWithin: { $polygon: ... }` | Flat |
| `$geoWithin : { $center: ... }` | Flat |
| `$geoWithin : { $centerSphere: ... }` | Spherical |
| `$geoIntersects` | Spherical |

> 表注 **ᵃ**：**Use GeoJSON points instead.（改用 GeoJSON 点。）**

> [!note] 三条补充要点
> 1. **`2d` 索引同时支持平面几何【以及】球面上的纯距离计算（即使用 `$nearSphere`）。但是，使用球面几何的查询在 `2dsphere` 索引上会【性能更好、也更准确】。**
> 2. **`$geoNear` 操作符是一个【聚合操作符】。聚合框架在第 7 章讨论。** **除了 `$near` 查询操作，`$geoNear` 聚合操作符和特殊的 `geoNear` 命令也能让我们查询附近位置。**
> 3. **记住 `$near` 查询操作符在使用 **分片**（MongoDB 的扩容方案，见第 15 章）分布的集合上【不工作】。**

> [!warning] 索引数量限制（`$geoNear` vs 其他操作符）
> | 类别 | 限制 |
> |---|---|
> | **`geoNear` 命令与 `$geoNear` 聚合操作符** | **要求一个集合【最多】有一个 `2dsphere` 索引且【最多】一个 `2d` 索引** |
> | **地理空间查询操作符（如 `$near`、`$geoWithin`）** | **允许集合有多个地理空间索引** |
>
> **为什么存在这个限制？**
> **因为 `geoNear` 命令和 `$geoNear` 语法【都不包含 location 字段】。因此，在多个 `2d` 索引或多个 `2dsphere` 索引之间做索引选择是【有歧义的】。**
> **对地理空间查询操作符则没有这种限制；这些操作符接受一个 location 字段，从而消除了歧义。**

###### Distortion（p159）

**由于把诸如地球这样的三维球体投影到一个平面上的本质，**球面几何**在地图上可视化时会显得失真（distorted）。**

例如：由经纬度点 **(0,0)、(80,0)、(80,80)、(0,80)** 定义的一个"球面正方形"。

> [!info] 建议复习原书图表：第 160 页 - 图 6-1（The spherical square defined by the points (0,0), (80,0), (80, 80), and (0,80)）
> 一句话概括：一个在"经纬度数值上"规规矩矩的正方形，画到地图上边缘是向外凸的弧线，而不是直线。
> 核心结论：**"经纬度范围 = 平面矩形"的直觉是错的**；用 `2dsphere` 做范围查询时，必须按球面来理解 `$geoWithin` / `$geoIntersects` 命中什么区域。

###### Searching for restaurants（p160）

**本节使用基于纽约市的 neighborhoods 和 restaurants 数据集。示例数据集可从 GitHub 下载。**

**导入数据**：用 **`mongoimport`** 工具：

```bash
$ mongoimport <path to neighborhoods.json> -c neighborhoods
$ mongoimport <path to restaurants.json> -c restaurants
```

**创建 2dsphere 索引**（在 mongo shell 中用 `createIndex` 命令）：

```javascript
> db.neighborhoods.createIndex({location:"2dsphere"})
> db.restaurants.createIndex({location:"2dsphere"})
```

**Exploring the data（p161）**：用几个快速查询摸清 schema。

```javascript
> db.neighborhoods.find({name: "Clinton"})
{
  "_id": ObjectId("55cb9c666c522cafdb053a4b"),
  "geometry": {
    "coordinates": [
      [
        [-73.99,40.77],
        .
        .
        .
        [-73.99,40.77],
        [-73.99,40.77]]
      ]
    ],
    "type": "Polygon"
  },
  "name": "Clinton"
}
> db.restaurants.find({name: "Little Pie Company"})
{
  "_id": ObjectId("55cba2476c522cafdb053dea"),
  "location": {
    "coordinates": [
```

> [!info] 结构观察
> - **neighborhoods** 集合用 **`geometry`** 字段承载 Polygon 形状的 GeoJSON。
> - **restaurants** 集合用 **`location`** 字段承载点坐标。
> - 因此上面两条 `createIndex` 分别针对 **`location`** 字段（本书随后统一以 `location` 称谓）。注意 neighborhoods 文档里字段名是 `geometry` —— **两个集合索引字段名不一致，是本节示例的实际写法**。

```javascript
{
  "_id": ObjectId("55cba2476c522cafdb053dea"),
  "location": {
    "coordinates": [
      -73.99331699999999,
      40.7594404
    ],
    "type": "Point"
  },
  "name": "Little Pie Company"
}
```

> [!info] 建议复习原书图表：第 162 页 - 图 6-2（The Hell's Kitchen (Clinton) neighborhood of New York City）+ 第 163 页 - 图 6-3（The Little Pie Company at 424 West 43rd Street）
> 一句话概括：图 6-2 是 Clinton 社区的多边形边界；图 6-3 是落在另一个位置上的面包店 Point。
> 核心结论：**后续查询的本质就是——用一个 Point 去打社区 Polygon 集合（`$geoIntersects`），再用那个 Polygon 去套 Point 集合（`$geoWithin`）**，两张空间数据是互补的。

**① Finding the current neighborhood（p163）**

**假设用户的移动设备能给出合理准确的位置，用 `$geoIntersects` 找出用户当前所在社区是很简单的。**

设用户位于经度 **−73.93414657**、纬度 **40.82302903**。用 GeoJSON 格式通过特殊的 `$geometry` 字段指定一个点：

```javascript
> db.neighborhoods.findOne({geometry:{$geoIntersects:{$geometry:{type:"Point",
... coordinates:[-73.93414657,40.82302903]}}}})
{
  "_id":ObjectId("55cb9c666c522cafdb053a68"),
  "geometry":{
    "type":"Polygon",
    "coordinates":[[[-73.93383000695911,40.81949109558767],...]]},
    "name":"Central Harlem North-Polo Grounds"
}
```

> [!warning] 原文此处的结果不一致（显式标注）
> 正文说"要找到当前社区（**Hell's Kitchen**）"，但紧随其后的返回结果 **`name` 是 `"Central Harlem North-Polo Grounds"`**。
> **原书此处存在前后不匹配（疑为示例更新未同步导致的笔误）。**请关注写法本身，不要把这个社区名当成该坐标的权威答案。

**② Finding all restaurants in the neighborhood（p164）**

**分两步：先用点找出包含用户的社区，再统计该社区内的餐厅。**

```javascript
> var neighborhood = db.neighborhoods.findOne({
  geometry: {
    $geoIntersects: {
      $geometry: {
        type: "Point",
        coordinates: [-73.93414657,40.82302903]
      }
    }
  }
});
> db.restaurants.find({
    location: {
      $geoWithin: {
        // Use the geometry from the neighborhood object we retrieved above
        $geometry: neighborhood.geometry
      }
    }
  },
  // Project just the name of each matching restaurant
  {name: 1, _id: 0});
```

结果：

```
{
  "name": "White Castle"
}
{
  "name": "Touch Of Dee'S"
}
{
  "name": "Mcdonald'S"
}
{
  "name": "Popeyes Chicken & Biscuits"
}
{
  "name": "Make My Cake"
}
{
  "name": "Manna Restaurant Ii"
}
...
{
  "name": "Harlem Coral Llc"
}
```

> [!note] 数量结论
> **这个查询会告诉你，所请求的社区里有 127 家餐厅**（书中给出的数字）。
> 写法要点：**把第一步拿到的 `neighborhood.geometry` 直接作为第二步 `$geoWithin` 的 `$geometry`**，并用 `{name: 1, _id: 0}` 做投影。

**③ Finding restaurants within a distance（p165）**

**两种做法，取决于你是否需要排序**：

| 目标 | 写法 | 是否有序 |
|---|---|---|
| 只要"在某个圆形区域内" | **`$geoWithin` + `$centerSphere`** | **无序**（可能先返回最远的文档） |
| 需要"按距离由近到远" | **`$nearSphere` + `$maxDistance`** | **有序** |

**方案 A：`$centerSphere`（半径单位是【弧度】）**

```javascript
> db.restaurants.find({
  location: {
    $geoWithin: {
      $centerSphere: [
        [-73.93414657,40.82302903],
        5/3963.2
      ]
    }
  }
})
```

> [!note] 弧度换算（必背）
> **`$centerSphere` 的第二个参数接受以【弧度】表示的半径。**
> **该查询通过【除以地球近似赤道半径 3,963.2 英里】把距离换算成弧度。**
> 上例 `5/3963.2` = 半径 5 英里。

**关于是否需要索引**：

- **应用可以在没有地理空间索引的情况下使用 `$centerSphere`。**
- **但是，地理空间索引支持的查询比无索引的等价查询快得多。**
- **`2dsphere` 和 `2d` 两种地理空间索引都支持 `$centerSphere`。**

**方案 B：`$nearSphere` + `$maxDistance`（单位是【米】，且结果有序）**

```javascript
> var METERS_PER_MILE = 1609.34;
db.restaurants.find({
  location: {
    $nearSphere: {
      $geometry: {
        type: "Point",
        coordinates: [-73.93414657,40.82302903]
      },
      $maxDistance: 5*METERS_PER_MILE
    }
  }
});
```

> [!note] 单位对比小结
> | 操作符 | 单位 |
> |---|---|
> | `$maxDistance`（配合 `$nearSphere` + GeoJSON point） | **米（meters）** |
> | `$centerSphere` 半径 | **弧度（radians）** |

##### 6.1.3 Compound Geospatial Indexes（p166）

**与其他类型的索引一样，你可以把地理空间索引与其他字段组合起来，以优化更复杂的查询。**

场景："**Hell's Kitchen 里有哪些餐厅？**"——只用地理空间索引，我们可以把范围收窄到 Hell's Kitchen 里的一切，但**要进一步收窄到只有"restaurants"或"pizza"，就需要索引里有另一个字段**：

```javascript
> db.openStreetMap.createIndex({"tags" : 1, "location" : "2dsphere"})
```

然后就能快速找到 Hell's Kitchen 里的一家披萨店：

```javascript
> db.openStreetMap.find({"loc" : {"$geoWithin" :
... {"$geometry" : hellsKitchen.geometry}},
... "tags" : "pizza"})
```

> [!note] 字段顺序怎么定
> **我们可以把这个"普通（vanilla）"索引字段放在 `2dsphere` 字段【之前或之后】，这取决于我们是想先按 vanilla 字段过滤还是先按 location 过滤。**
> **选择【更具选择性】的那个作为第一个索引项**（即**作为第一个索引词能过滤掉更多结果的那个**）。

> [!info] 示例中的字段名不一致标注
> 上例中 `createIndex` 用的是 `"location"`，而 `find` 里查询的却是 `"loc"`。**这是原文示例的字段名不统一（笔误）**，实际使用时两处必须是同一个字段。

##### 6.1.4 2d Indexes（p166）

**对于非球面地图（电子游戏地图、时间序列数据等），你可以用 `"2d"` 索引代替 `"2dsphere"`：**

```javascript
> db.hyrule.createIndex({"tile" : "2d"})
```

| 要点 | 内容 |
|---|---|
| 几何假设 | **`2d` 索引假设一个【完全平坦的表面】，而不是球面** |
| 不要用在哪 | **因此，`2d` 索引不应与球面一起使用，除非你不在乎两极附近的巨大失真** |
| 文档格式 | **文档对其 `"2d"` 索引字段应使用【两元素数组】**；**数组中的元素应分别反映 longitude（经度）和 lattitude（纬度）坐标** |

```javascript
{
    "name" : "Water Temple",
    "tile" : [ 32, 22 ]
}
```

> [!warning] 三条重要限制
> 1. **如果你打算存 GeoJSON 数据，不要使用 `2d` 索引——它们【只能索引点】。**
> 2. **你可以存一个点的数组，但它会被原样存成"一个点的数组"，而不是一条线。这对 `$geoWithin` 查询尤其重要：** **如果你把一条街道存成一个点的数组，只要其中【有一个点】落在给定形状内，该文档就会匹配 `$geoWithin`—— 然而，由这些点连成的线可能并不完全包含在该形状内。**
> 3. **默认情况下，`2d` 索引假设你的值范围是 −180 到 180。如果你预期更大或更小的边界，可以把最小值和最大值作为 `createIndex` 的选项指定：**

```javascript
> db.hyrule.createIndex({"light-years" : "2d"}, {"min" : -1000, "max" : 1000})
```

- **这会创建一个针对 2,000 × 2,000 方块校准的空间索引。**

**`2d` 索引支持的查询选择器**：**`$geoWithin`、`$nearSphere` 和 `$near`。**

**`$geoWithin` 的四种形状**（都用 `$geometry` 之外的专用操作符）：

**矩形 `$box`** —— 查询左下角 `[10, 10]`、右上角 `[100, 100]` 定义的矩形内的文档：

```javascript
> db.hyrule.find({
  tile: {
    $geoWithin: {
      $box: [[10, 10], [100, 100]]
    }
   }
})
```

> [!note] `$box` 参数
> **`$box` 接受一个两元素数组：第一个元素指定左下角的坐标，第二个元素指定右上角的坐标。**

**圆 `$center`** —— 查询以 `[−17, 20.5]` 为圆心、半径 25 的圆内的文档：

```javascript
> db.hyrule.find({
  tile: {
    $geoWithin: {
      $center: [[-17, 20.5] , 25]
    }
  }
})
```

**多边形 `$polygon`** —— 返回坐标落在由 `[0,0]`、`[3,6]`、`[6,0]` 定义的多边形内的所有文档：

```javascript
> db.hyrule.find({
  tile: {
    $geoWithin: {
      $polygon: [[0, 0], [3, 6], [6, 0]]
    }
  }
})
```

> [!note] 多边形如何闭合
> **你把多边形指定为一个点的数组。列表中的【最后一个点会被"连接"到第一个点】以构成该多边形。**
> 上例会定位所有包含落在该三角形内的点的文档。

**球面 `$centerSphere`（legacy 支持）**

**出于遗留原因，MongoDB 也支持在平面 `2d` 索引上做初级的球面查询。一般而言，球面计算应当使用 `2dsphere` 索引**（见 p136 "2D versus spherical geometry in queries"）。**但要查询遗留坐标对在一个球体内的情况，可以用 `$geoWithin` 配合 `$centerSphere` 操作符。指定一个数组，其中包含：**

- **圆心的网格坐标**
- **以弧度计量的圆半径**

```javascript
> db.hyrule.find({
  loc: {
    $geoWithin: {
      $centerSphere: [[88, 30], 10/3963.2]
    }
  }
})
```

**`$near` 邻近查询**

> [!note] 语义
> **邻近查询返回与定义点最接近的坐标对所对应的文档，并把结果【按距离排序】。**

下面的例子找出 hyrule 集合中按距点 `(20, 21)` 的距离排序的所有文档：

```javascript
> db.hyrule.find({"tile" : {"$near" : [20, 21]}})
```

> [!warning] `$near` 的默认 limit
> **如果没有指定 limit，会应用一个【100 个文档】的默认限制。**
> **如果你不需要那么多结果，应当设置一个 limit 以节省服务器资源。**例如返回距 `(20, 21)` 最近的 10 个文档：
> ```javascript
> > db.hyrule.find({"tile" : {"$near" : [20, 21]}}).limit(10)
> ```

#### 6.2 Indexes for Full Text Search（p168）

> [!tip] 本节定位
> MongoDB 的 **text 索引**支持全文检索需求。
> **不要把它与 MongoDB Atlas Full-Text Search Indexes 混淆**——后者**利用 Apache Lucene**，相比 MongoDB text 索引提供了额外的文本搜索能力。

**什么时候用 text index**：**如果你的应用需要让用户提交关键词查询，并且这些关键词应当匹配集合内的标题、描述和其他字段中的文本。**

**为什么不能只用精确匹配和正则（前文技术）**：

| 前文技术的局限 | 具体表现 |
|---|---|
| 正则慢 | **在一大段文本里搜索正则表达式是慢的** |
| 难处理形态学 | **很难把形态学（例如 "entry" 应当匹配 "entries"）以及人类语言带来的其他挑战考虑进去** |

**text index 提供什么**：**快速搜索文本的能力**，并支持常见搜索引擎需求，如**符合语言特性的分词（language-appropriate tokenization）、停用词（stop words）和词干提取（stemming）**。

> [!warning] 三条代价清单（必背）
> 1. **资源消耗**：**text 索引需要的 key 数量与【被索引字段中的单词数】成正比。因此，创建 text 索引可能消耗大量系统资源。** 应当**在一个不会对用户造成应用性能影响的时机创建这种索引，或者在可能的情况下在【后台】构建索引**。
> 2. **必须常驻 RAM**：**为保证良好性能（与所有索引一样），你还应当留意让你创建的任何 text 索引【放得进 RAM】**（创建索引时如何最小限度地影响应用，详见第 19 章）。
> 3. **写入开销大**：**对一个集合的写入要求【所有索引】都被更新。如果你在用 text search，字符串将被分词、提取词干，并且索引可能在【许多处】被更新。因此，涉及 text 索引的写入通常比写入单字段、复合、甚至多键索引【更昂贵】。所以在 text 索引的集合上，你往往会看到较差的写入性能。它们也会拖慢**分片**下的数据迁移：所有文本在迁移到新 shard 时必须被重新索引。**

##### 6.2.1 Creating a Text Index（p169）

**假设我们有一个想要索引的维基百科文章集合。要对文本跑搜索，首先需要创建一个 text 索引。**

```javascript
> db.articles.createIndex({"title": "text",
                           "body" : "text"})
```

> [!note] 这不是"普通"的复合索引
> **这不像普通的复合索引那样在 key 上有顺序之分。**
> **默认情况下，在一个 text 索引中每个字段被【同等对待】。**
> **但你可以通过指定 weights 来控制 MongoDB 赋予每个字段的相对重要性：**

```javascript
> db.articles.createIndex({"title": "text",
                           "body": "text"},
                          {"weights" : {
                               "title" : 3,
                               "body" : 2}})
```

- **这会把 `title` 字段相对 `body` 字段按 3:2 的比例加权。**

> [!warning] 权重不可改（p170）
> **在索引创建之后你【不能】改变字段权重**（除非删除索引再重建它），**所以你可能想先在一份样本数据集上把权重调着玩玩，再在生产数据上创建索引。**

**通配 `$**`（不知道文档会含哪些字段时）**：

- **你可以在文档中【所有字符串字段】上创建一个全文索引，方法是在 `"$**"` 上创建索引** —— **这不仅会索引所有顶层字符串字段，还会【深入内嵌文档和数组】去搜索字符串字段**。

```javascript
> db.articles.createIndex({"$**" : "text"})
```

##### 6.2.2 Text Search（p170）

**用 `$text` 查询操作符在一个有 text 索引的集合上执行文本搜索。**

> [!note] 分词与默认逻辑（必背）
> **`$text` 会用【空白符和大多数标点符号】作为分隔符把搜索字符串分词，并对搜索字符串中所有这样的词元执行【逻辑 OR】。**

```javascript
> db.articles.find({"$text": {"$search": "impact crater lunar"}},
                   {title: 1}
                  ).limit(10)
{ "_id" : "170375", "title" : "Chengdu" }
{ "_id" : "34331213", "title" : "Avengers vs. X-Men" }
{ "_id" : "498834", "title" : "Culture of Tunisia" }
{ "_id" : "602564", "title" : "ABC Warriors" }
{ "_id" : "40255", "title" : "Jupiter (mythology)" }
{ "_id" : "80356", "title" : "History of Vietnam" }
{ "_id" : "22483", "title" : "Optics" }
{ "_id" : "8919057", "title" : "Characters in The Legend of Zelda series" }
{ "_id" : "20767983", "title" : "First inauguration of Barack Obama" }
{ "_id" : "17845285", "title" : "Kushiel's Mercy" }
```

**为什么结果"不太相关"（书中自问自答，p170）**：**两个问题：**

1. **我们的查询相当宽泛** —— 因为 MongoDB **用 "impact"、"crater" 和 "lunar" 的逻辑 OR 来发出该查询**。
2. **默认情况下，文本搜索【不会】按相关性对结果排序。**

**（a）用短语收窄：`"` 包起来**

**你可以用双引号把精确短语包起来进行搜索。** 例如找出所有包含短语 "impact crater" 的文档：

```javascript
> db.articles.find({$text: {$search: "\"impact crater\" lunar"}},
                   {title: 1}
                     ).limit(10)
{ "_id" : "2621724", "title" : "Schjellerup (crater)" }
{ "_id" : "2622075", "title" : "Steno (lunar crater)" }
{ "_id" : "168118", "title" : "South Pole–Aitken basin" }
{ "_id" : "1509118", "title" : "Jackson (crater)" }
{ "_id" : "10096822", "title" : "Victoria Island structure" }
{ "_id" : "968071", "title" : "Buldhana district" }
{ "_id" : "780422", "title" : "Puchezh-Katunki crater" }
{ "_id" : "28088964", "title" : "Svedberg (crater)" }
{ "_id" : "780628", "title" : "Zeleny Gai crater" }
{ "_id" : "926711", "title" : "Fracastorius (crater)" }
```

> [!warning] 反直觉：MongoDB 会把它当成 AND
> **可能令人惊讶的是，MongoDB 会把这个查询发成 "impact crater" 【AND】"lunar"。**

**（b）组合逻辑的完整规则（p171）**

> [!abstract] `$text` 搜索串的三条语义规则
> 1. **短语**（双引号包裹）与**单个词**之间 → **逻辑 AND**
> 2. **单个词与单个词之间** → **逻辑 OR**
> 3. **想让若干单个词之间是 AND** → **把每个词都当作短语处理（各自加双引号）**

**例子 1：`"impact crater" lunar meteor`** → MongoDB 发出的查询是 **`"impact crater" AND ("lunar" OR "meteor")`**：

```javascript
> db.articles.find({$text: {$search: "\"impact crater\" lunar meteor"}},
                 {title: 1}

).limit(10)
```

**例子 2：全部加引号 → `"impact crater" AND "lunar" AND "meteor"`**：

```javascript
> db.articles.find({$text: {$search: "\"impact crater\" \"lunar\" \"meteor\""}},
                   {title: 1}


     ).limit(10)
{ "_id" : "168118", "title" : "South Pole–Aitken basin" }
{ "_id" : "330593", "title" : "Giordano Bruno (crater)" }
{ "_id" : "421051", "title" : "Opportunity (rover)" }
{ "_id" : "2693649", "title" : "Pascal Lee" }
{ "_id" : "275128", "title" : "Tektite" }
{ "_id" : "14594455", "title" : "Beethoven quadrangle" }
{ "_id" : "266344", "title" : "Space debris" }
{ "_id" : "2137763", "title" : "Wegener (lunar crater)" }
{ "_id" : "929164", "title" : "Dawes (lunar crater)" }
{ "_id" : "24944", "title" : "Plate tectonics" }
```

**（c）按相关性排序：`$meta` + `textScore`（p172）**

> [!note] 机制
> **文本查询会让每个查询结果关联一些【元数据（metadata）】。**
> **除非我们用 `$meta` 操作符显式把它投影出来，否则这些元数据不会显示在查询结果中。**
> **相关性分数存储在名为 `"textScore"` 的元数据字段中。**

```javascript
> db.articles.find({$text: {$search: "\"impact crater\" lunar"}},
                   {title: 1, score: {$meta: "textScore"}}


     ).limit(10)
{"_id": "2621724", "title": "Schjellerup (crater)", "score": 2.852987132352941}
{"_id": "2622075", "title": "Steno (lunar crater)", "score": 2.4766639610389607}
{"_id": "168118", "title": "South Pole–Aitken basin", "score": 2.980198136295181}
{"_id": "1509118", "title": "Jackson (crater)", "score": 2.3419137286324787}
{"_id": "10096822", "title": "Victoria Island structure",
 "score": 1.782051282051282}
{"_id": "968071", "title": "Buldhana district", "score": 1.6279783393501805}
{"_id": "780422", "title": "Puchezh-Katunki crater", "score": 1.9295977011494254}
{"_id": "28088964", "title": "Svedberg (crater)", "score": 2.497767857142857}
{"_id": "780628", "title": "Zeleny Gai crater", "score": 1.4866071428571428}
{"_id": "926711", "title": "Fracastorius (crater)", "score": 2.7511877111486487}
```

> [!warning] 投影出来 ≠ 排好序
> 注意**它们并没有被排序**。**要按相关性分数排序，我们必须再调用一次 `sort`，同样用 `$meta` 指定 `"textScore"` 字段值。**
> **注意我们必须在 sort 中使用与投影中【相同的字段名】**（本例都用 `score`）。

```javascript
> db.articles.find({$text: {$search: "\"impact crater\" lunar"}},
                   {title: 1, score: {$meta: "textScore"}}


     ).sort({score: {$meta: "textScore"}}).limit(10)
{"_id": "1621514", "title": "Lunar craters", "score": 3.1655242042922014}
{"_id": "14580008", "title": "Kuiper quadrangle", "score": 3.0847527829208814}
{"_id": "1019830", "title": "Shackleton (crater)", "score": 3.076471119932001}
{"_id": "2096232", "title": "Geology of the Moon", "score": 3.064981949458484}
{"_id": "927269", "title": "Messier (crater)", "score": 3.0638183133686008}
{"_id": "206589", "title": "Lunar geologic timescale", "score": 3.062029540854157}
{"_id": "14536060", "title": "Borealis quadrangle", "score": 3.0573010719646687}
{"_id": "14609586", "title": "Michelangelo quadrangle",
 "score": 3.057224063486582}
{"_id": "14568465", "title": "Shakespeare quadrangle",
 "score": 3.0495256481056443}
{"_id": "275128", "title": "Tektite", "score" : 3.0378807169646915}
```

> [!note] 收尾
> **如你所见，结果现在按相关性【降序】排列。**
> **文本搜索在聚合管道中也可用。聚合管道我们在第 7 章讨论。**

##### 6.2.3 Optimizing Full-Text Search（p173）

**有几种方式可以优化全文搜索。**

**方案 A：前缀（prefix）分区 —— 先用其他准则收窄**

**如果你能先用其他准则收窄搜索结果，可以创建一个【以那些准则为前缀、后接全文字段】的复合索引：**

```javascript
> db.blog.createIndex({"date" : 1, "post" : "text"})
```

> [!note] 术语：分区（partitioning）
> **这被称为【对全文索引进行分区】，因为它根据 `date`（本例中）把它拆成了几棵更小的树。**
> **这使得针对某个特定日期或日期范围的全文搜索快得多。**

**方案 B：后缀（postfix）覆盖 —— 用于覆盖查询**

**你也可以用其他准则做后缀，以便用该索引覆盖查询。** 例如**如果我们只返回 `author` 和 `post` 字段**，可以在两者上创建复合索引：

```javascript
> db.blog.createIndex({"post" : "text", "author" : 1})
```

**两种形式可以组合**：

```javascript
> db.blog.createIndex({"date" : 1, "post" : "text", "author" : 1})
```

> [!tip] 一句话记忆
> **前缀用来"切小"（分区，提速）；后缀用来"凑齐"（覆盖查询，免回表）。二者可叠加。**

##### 6.2.4 Searching in Other Languages（p173）

**当一个文档被插入（或索引首次被创建）时，MongoDB 会查看索引的字段并【对每个词做词干提取（stemming）】，把它归约成一个基本单元。**

- **然而，不同语言提取词干的方式不同，所以你必须指定该索引或文档所用的是什么语言。**
- **text 索引允许指定 `"default_language"` 选项，它默认为 `"english"`，但可以被设置为许多其他语言**（最新列表见在线文档）。

```javascript
> db.users.createIndex({"profil" : "text",
                        "intérêts" : "text"},
                       {"default_language" : "french"})
```

- **这样法语就会被用于词干提取，除非另行指定。**

**逐文档指定语言**：**你可以基于每个文档，通过让文档带一个描述其语言的 `"language"` 字段来指定另一种词干提取语言：**

```javascript
> db.users.insert({"username" : "swedishChef",
... "profile" : "Bork de bork", language : "swedish"})
```

#### 6.3 Capped Collections（p173）

**MongoDB 中的"普通"集合是动态创建的，并会自动增长以容纳更多数据。MongoDB 还支持一种不同类型的集合，称为 capped collection（固定大小集合），它【被提前创建】并且【大小固定】（见图 6-4）。**

> [!info] 建议复习原书图表：第 174 页 - 图 6-4（New documents are inserted at the end of queue）+ 第 175 页 - 图 6-5（When the queue is full, the oldest element will be replaced by the newest）
> 一句话概括：图 6-4 是"新文档插到队尾"；图 6-5 是"队列满了之后，最老的元素被最新的元素顶掉"。
> 核心结论：**capped collection = 环形队列（circular queue）**，它天然适合日志这类"只关心最近 N 条"的场景。

**核心行为：满了怎么办？**

> [!note] 环形队列语义
> **答案就是：capped collections 表现得像【循环队列（circular queues）】——如果我们空间用完了，【最老的文档会被删除】，新的文档取而代之**（见图 6-5）。
> **这意味着 capped collections 会在插入新文档时【自动淘汰（age out）最老的文档】。**

**不允许的操作（为了保证 O(1) 的顺序性）**：

| 禁止 | 原因 |
|---|---|
| **不能删除（remove/delete）文档**（除了上面描述的自动淘汰） | 见下 |
| **不允许会让文档【变大】的更新** | 见下 |

> [!note] 为什么禁止这两个？
> **通过阻止这两个操作，我们保证了 capped collection 中的文档【按插入顺序存储】，并且【不需要为被删文档腾出的空间维护一个空闲列表（free list）】。**

**访问模式的优势**：

- **Capped collections 具有与大多数 MongoDB 集合不同的访问模式：【数据在磁盘的一段固定区域上被顺序写入】。**
- **这使得它们在【旋转磁盘（spinning disks）】上写入往往很快，尤其是当它们能被单独给一块磁盘（从而不被其他集合的随机写"打断"）时。**

> [!warning] 现代建议：优先 TTL 而非 capped（p175）
> **一般而言，推荐用 MongoDB 的 TTL 索引而不是 capped collections，因为它们在 **WiredTiger** 存储引擎下表现更好。**
> **TTL 索引根据一个日期类型字段的值和该索引的一个 TTL 值，从普通集合中让数据过期并移除。**（详见本章后面的 Time-To-Live Indexes。）

> [!warning] 两条硬性限制（书中标注）
> 1. **Capped collections 【不能被分片（sharded）】。**
> 2. **如果一个 update 或 replacement 操作改变了 capped collection 中文档的大小，该操作会失败。**

**适用场景**：**Capped collections 往往对日志记录很有用，尽管它们缺乏灵活性：除了在创建集合时设置一个大小之外，你【无法控制数据何时老化淘汰】。**

##### 6.3.1 Creating Capped Collections（p176）

**与普通集合不同，capped collections 必须【在使用前显式创建】。用 `create` 命令创建；在 shell 里可以用 `createCollection`：**

```javascript
> db.createCollection("my_collection", {"capped" : true, "size" : 100000});
```

- **上面的命令创建了一个固定大小为 100,000 字节的 capped collection `my_collection`。**

**也可以限制文档数量**：

```javascript
> db.createCollection("my_collection2",
                      {"capped" : true, "size" : 100000, "max" : 100});
```

- **你可以用它来保存比如最新的 10 篇新闻文章，或把用户限制为 1,000 个文档。**

> [!warning] 不可变 + Age-out 规则
> 1. **一旦 capped collection 被创建，它就【不能被改变】**（如果你想改它的属性，必须删除并重建它）。**因此，在创建大集合之前应当仔细考虑它的大小。**
> 2. **在限制 capped collection 中文档数量时，你必须【同时】指定大小限制。**
> 3. **淘汰（age-out）基于【哪个限制先到达】：它既不能容纳超过 `max` 个文档，也不能占用超过 `size` 的空间。**

**把已有普通集合转成 capped**：用 **`convertToCapped`** 命令。

```javascript
> db.runCommand({"convertToCapped" : "test", "size" : 10000});
{ "ok" : true }
```

> [!note] 不可逆
> **没有办法给一个 capped collection"摘帽"（uncap）（除了删掉它）。**

##### 6.3.2 Tailable Cursors（p176）

**Tailable cursor 是一种特殊类型的游标，【在结果耗尽时不会关闭】。**

- **它们的灵感来自 `tail -f` 命令，与那个命令类似，会【尽可能长时间地持续获取输出】。**
- **因为这些游标在用完结果时不会死掉，它们可以随着文档被加入集合而持续获取新结果。**

| 要点 | 内容 |
|---|---|
| 使用前提 | **Tailable cursors 【只能用在 capped collections 上】**，因为**普通集合【不跟踪插入顺序】** |
| 现代替代（重点） | **对绝大多数用途，推荐使用 **变更流**（change streams，第 16 章会讲到）而不是 tailable cursors** —— **它们提供多得多的控制与配置，而且能用在普通集合上** |
| 典型用途 | **处理那些被插入"工作队列"（即那个 capped collection）的文档** |
| 超时风险 | **因为 tailable cursors 【在 10 分钟没有结果后会超时】，所以很重要的一点是要包含"如果它们死了就重新查询该集合"的逻辑** |

> [!note] shell 不支持
> **`mongo` shell 不允许你使用 tailable cursors。**下面是 PHP 里的用法：

```php
$cursor = $collection->find([], [
    'cursorType' => MongoDB\Operation\Find::TAILABLE_AWAIT,
    'maxAwaitTimeMS' => 100,
]);
while (true) {
   if ($iterator->valid()) {
      $document = $iterator->current();
      printf("Consumed document created at: %s\n", $document->createdAt);
   }
   $iterator->next();
}
```

> [!note] 生命周期
> **该游标会处理结果，或者等待更多结果到来，直到它超时或有人杀掉这个查询操作。**

#### 6.4 Time-To-Live Indexes（p177）

**如上一节所述，capped collections 对其内容【何时被覆盖】只提供有限的控制。如果你需要一个更灵活的淘汰系统，TTL 索引允许你为每个文档设置一个超时时间。当一个文档达到【预先配置的年龄】时，它会被删除。这种索引对诸如 session 存储的缓存场景很有用。**

**创建方式**：**在 `createIndex` 的第二个参数里指定 `"expireAfterSeconds"` 选项。**

```javascript
> // 24-hour timeout
> db.sessions.createIndex({"lastUpdated" : 1}, {"expireAfterSeconds" : 60*60*24})
```

> [!note] 过期判定规则（必背）
> **这在 `lastUpdated` 字段上创建了一个 TTL 索引。**
> **如果一个文档的 `lastUpdated` 字段【存在且是一个日期】，那么一旦【服务器时间比文档的时间超前了 `expireAfterSeconds` 秒】，该文档就会被移除。**

**如何保活**：**为防止一个活跃 session 被移除，你可以在有活动时就把 `lastUpdated` 字段更新为当前时间。一旦 `lastUpdated` 达到 24 小时之前，该文档就会被移除。**

**精度与调整**：

| 事项 | 内容 |
|---|---|
| 清理频率 | **MongoDB 每分钟（once per minute）扫描一次 TTL 索引，所以你【不应】依赖精确到秒的粒度** |
| 修改过期时间 | **你可以用 `collMod` 命令修改 `expireAfterSeconds`：**

```javascript
> db.runCommand( {"collMod" : "someapp.cache" , "index" : { "keyPattern" :
... {"lastUpdated" : 1} , "expireAfterSeconds" : 3600 } } );
```

> [!note] 限制
> **你可以在一个给定集合上有多个 TTL 索引。它们【不能是复合索引】，但可以像"普通"索引一样用于排序和查询优化。**

#### 6.5 Storing Files with GridFS（p178）

**GridFS 是一种在 MongoDB 中存储大型二进制文件的机制。**

**考虑使用 GridFS 的几个理由（优点）**：

| # | 理由 |
|---|---|
| 1 | **可以简化你的技术栈。如果你已经在用 MongoDB，你或许可以用 GridFS 代替一个独立的文件存储工具。** |
| 2 | **GridFS 会利用你为 MongoDB 建立的任何现有复制或自动分片，因此更容易获得文件存储的故障转移与横向扩展。** |
| 3 | **GridFS 可以缓解某些文件系统在存储用户上传时表现出的一些问题。例如，GridFS 不存在"在同一个目录里存大量文件"的问题。** |

**缺点**：

| # | 问题 |
|---|---|
| 1 | **性能较慢。从 MongoDB 访问文件不会像直接通过文件系统那样快。** |
| 2 | **你只能通过【删除然后整份重新保存】来修改文档。MongoDB 把文件存为多个文档，所以它无法同时锁住一个文件的所有 chunk。** |

> [!abstract] 一句话适用场景
> **GridFS 通常在你有【大文件】、将以【顺序方式】访问、且【不会频繁变动】时最为合适。**

##### 6.5.1 Getting Started with GridFS: mongofiles（p178）

**试用 GridFS 最容易的方式是使用 `mongofiles` 工具。**

- **`mongofiles` 随所有 MongoDB 发行版提供，可用于上传、下载、列出、搜索或删除 GridFS 中的文件。**
- **与其他命令行工具一样，运行 `mongofiles --help` 可以看到可用选项。**

```bash
$ echo "Hello, world" > foo.tx
$ mongofiles put foo.txt
2019-10-30T10:12:06.588+0000  connected to: localhost
2019-10-30T10:12:06.588+0000  added file: foo.txt
$  mongofiles list
2019-10-30T10:12:41.603+0000  connected to: localhost
foo.txt 13
$ rm foo.txt
$ mongofiles get foo.txt
2019-10-30T10:13:23.948+0000  connected to: localhost
2019-10-30T10:13:23.955+0000  finished writing to foo.txt
$ cat foo.txt
Hello, world
```

**五个基本操作**：

| 操作 | 含义 |
|---|---|
| **`put`** | **取文件系统中的一个文件并把它加入 GridFS** |
| **`list`** | **列出已加入 GridFS 的所有文件** |
| **`get`** | **与 `put` 相反：取 GridFS 中的一个文件并写到文件系统** |
| **`search`** | **按文件名在 GridFS 中查找文件** |
| **`delete`** | **从 GridFS 移除文件** |

> [!info] 原文小笔误标注
> 上面第一条命令写的是 **`echo "Hello, world" > foo.tx`**（少了最后的 `t`），但后面 `put foo.txt` 用的是 `foo.txt`。**这是原文的拼写笔误**，不影响理解。

##### 6.5.2 Working with GridFS from the MongoDB Drivers（p179）

**所有客户端库都有 GridFS API。** 以 **PyMongo（MongoDB 的 Python driver）**为例（假设 **Python 3**，且本地有跑在端口 **27017** 上的 mongod）：

```python
>>> import pymongo
>>> import gridfs
>>> client = pymongo.MongoClient()
>>> db = client.test
>>> fs = gridfs.GridFS(db)
>>> file_id = fs.put(b"Hello, world", filename="foo.txt")
>>> fs.list()
['foo.txt']
>>> fs.get(file_id).read()
b'Hello, world'
```

> [!note] 结论
> **从 PyMongo 使用 GridFS 的 API 与 mongofiles 非常相似：你可以轻松地执行基本的 `put`、`get` 和 `list` 操作。**
> **几乎所有 MongoDB driver 都遵循这个基本的 GridFS 使用模式，同时往往还会暴露更多高级功能。**（driver 特有的信息请查阅具体 driver 的文档。）

##### 6.5.3 Under the Hood（p180）

**GridFS 是一个构建在普通 MongoDB 文档之上的轻量级文件存储规范。**

> [!note] 关键认知
> **MongoDB 服务器实际上【几乎不做】任何"特殊处理"来支持 GridFS 请求；所有工作都由【客户端 driver 和工具】承担。**

**基本思想**：

1. **我们可以通过把一个大文件【切分成 chunk】并把【每个 chunk 作为一个独立文档】存储来存大文件。**
2. **因为 MongoDB 支持在文档中存储二进制数据，我们可以把 chunk 的存储开销保持在最小。**
3. **除了存储文件的每个 chunk 之外，我们还存储一个【把这些 chunk 组织在一起】并【包含该文件元数据】的单一文档。**

**chunk 集合**（默认 **`fs.chunks`**，可被覆盖）：

```javascript
{
    "_id" : ObjectId("..."),
    "n" : 0,
    "data" : BinData("..."),
    "files_id" : ObjectId("...")
}
```

| 键 | 含义 |
|---|---|
| `_id` | **像任何其他 MongoDB 文档一样，一个 chunk 有它自己唯一的 `_id`** |
| **`files_id`** | **包含该文件元数据的那个 file 文档的 `_id`** |
| **`n`** | **该 chunk 在文件中的位置，相对于其他 chunk** |
| **`data`** | **该文件这一 chunk 中的字节** |

**文件元数据集合**（默认 **`fs.files`**）：

- **每个文档代表 GridFS 中的一个文件，并且可以包含任何应当与该文件的自定义元数据。**
- **除了任何用户定义的 key 之外，还有几个由 GridFS 规范强制要求的 key：**

| 键 | 含义 |
|---|---|
| **`_id`** | **该文件的唯一 ID——这就是会被存在每个 chunk 的 `files_id` 值里的那个** |
| **`length`** | **构成该文件内容的总字节数** |
| **`chunkSize`** | **构成该文件的每个 chunk 的大小（字节）。默认为 255 KB，但可以按需调整** |
| **`uploadDate`** | **表示该文件何时被存入 GridFS 的时间戳** |
| **`md5`** | **该文件内容的 MD5 校验和，【在服务器端生成】** |

> [!note] `md5` 的价值
> **在所有必需 key 中，也许最有趣（或最不自我解释的）就是 `md5`。**
> **`md5` 的值由 MongoDB 服务器使用 `filemd5` 命令生成，该命令计算【已上传 chunk 的 MD5 校验和】。**
> **这意味着用户可以检查 `md5` key 的值，以确保文件被正确上传。**

> [!tip] 你可以自由扩展 fs.files
> **如前所述，你并不局限于 `fs.files` 中的必需字段：也可以在这个集合里保存任何其他文件元数据。**
> **你可能想保存诸如下载次数、MIME 类型或用户评分这样的信息。**

**理解了规范就能自己实现：**

```javascript
> db.fs.files.distinct("filename")
[ "foo.txt" , "bar.txt" , "baz.txt" ]
```

> [!note] 结束语（通向下一章）
> **一旦你理解了底层的 GridFS 规范，实现你所用 driver 没有提供 helper 的功能就变得轻而易举**——例如上面用 `distinct` 拿到 GridFS 中存储的唯一文件名列表。
> **下一章我们会稍微换个方向，介绍 **聚合框架**。它提供了一系列数据分析工具来处理数据库中的数据。**

> [!question] 第 6 章自测
> 1. `2dsphere` 与 `2d` 的几何模型和各自适用场景？
> 2. GeoJSON 三种几何体的表示？Point 的 coordinates 顺序是 `[经度, 纬度]` 还是相反？
> 3. `$geoIntersects` / `$geoWithin` / `$near` 三者语义差别？哪个是唯一隐含排序的？
> 4. `$centerSphere` 的单位？`$maxDistance` 的单位？地球赤道半径英里数？
> 5. `geoNear` 命令 / `$geoNear` 聚合操作符对索引数量有什么限制？为什么？
> 6. 为什么 `$near` 不能在分片集合上工作？
> 7. text 索引的默认 fields 权重？`$**` 的作用？三种写入代价？
> 8. `$text` 搜索串的三条逻辑规则？怎么投影和排序 `textScore`？
> 9. 全文复合索引的"前缀分区"与"后缀覆盖"分别解决什么问题？
> 10. capped collection 的两个禁止操作及其原因？能否分片？为什么推荐 TTL？
> 11. TTL 索引的清理频率？能否是复合索引？
> 12. GridFS 的两个集合名与它们各自的关键字段？默认 chunkSize？

---

### 第 7 章 Introduction to the Aggregation Framework（p183）

> [!tip] 本章定位
> **许多应用都需要某种形式的数据分析。MongoDB 通过聚合框架提供强大的原生分析支持。**
> 四块内容：**① 聚合框架本身；② 聚合 stage；③ 聚合表达式；④ 聚合累加器（accumulators）**。
> 下一章（按书中前言的说法）会更深入一点看更高级的聚合功能，**包括跨集合执行 join 的能力**。
> 复习方法：**本章所有能力都用 `db.companies.aggregate([...])` 这一个入口驱动**，把 companies 数据集记牢。

#### 7.1 Pipelines, Stages, and Tunables（p183）

**聚合框架是 MongoDB 内部的一套分析工具，允许你对一个或多个集合中的文档做分析。**

**它基于【管道（pipeline）】这一概念**：

- **通过一条聚合管道，我们从 MongoDB 的一个集合取得输入，并把该集合中的文档依次通过【一个或多个 stage】，每个 stage 对其输入执行不同的操作（图 7-1）。**
- **每个 stage 把它前一个 stage 产生的输出作为输入。**
- **所有 stage 的输入和输出都是文档——如果你愿意，可以把它想成【一条文档流（a stream of documents）】。**

> [!info] 建议复习原书图表：第 184 页 - 图 7-1（The aggregation pipeline）
> 一句话概括：集合 → stage → stage → … → 输出文档流，构成一条单向流水线。
> 核心结论：**"pipeline"（管道）这个名词直接照搬 Linux shell 的管道思想**——**每个 stage 只做一件事，靠"文档流"串联**，而不是靠一个庞大的查询参数。

**与 Linux shell 管道的相似性（p184）**：

- **如果你熟悉 Linux shell（如 bash）里的管道，这是一个非常相似的想法。**
- **每个 stage 有一个它做的特定工作。它期待特定形式的文档，并产生特定的输出，而该输出本身又是一条文档流。**
- **在管道末端，我们获得对该输出的访问权，方式与执行一次 `find` 查询大体相同。** 即**我们得到一条文档流，然后可以用它做额外的工作**——**无论是生成某种报表、生成一个网站，还是其他类型的任务**。

**单个 stage 的工作方式（图 7-2）**：

> [!info] 建议复习原书图表：第 184 页 - 图 7-2（Stages of the aggregation pipeline）
> 一句话概括：一个 stage 是一个数据处理单元，一次进一个文档、一次处理一个、一次产出一个。
> 核心结论：**stage 是【逐文档流式】处理的，不是"先把整批读进内存再处理"**——这决定了它的内存行为与调优方向。

- **聚合管道的单个 stage 是一个【数据处理单元】。它一次接收一条输入文档流，一次处理一个文档，并一次产出一条输出文档流（图 7-2）。**

**Tunables（旋钮 / 可调参数）**：

- **每个 stage 提供一组旋钮（knobs），或称 tunables，我们可以控制它们来参数化该 stage，以执行我们感兴趣的任何任务。**
- **一个 stage 执行的是某种通用的、一般性目的的任务，而我们通过参数化该 stage 来适配我们正在处理的那个特定集合，以及我们究竟想让这个 stage 对这些文档做什么。**
- **这些 tunables 通常采取【操作符】的形式**，我们可以提供它们来**修改字段、执行算术运算、重塑（reshape）文档、或执行某种累加任务，以及其他各种各样的事情。**

> [!warning] 常见的构造习惯（图 7-3，必考思路）
> **在深入具体例子之前，管道还有一个方面在你开始使用时尤其要牢记。**
> **我们经常想在【单条管道中多次包含同类型的 stage】（图 7-3）。**
> 例如：**我们可能想先做一次初始过滤，这样就不必把整个集合传进管道；之后在一些额外处理之后，我们可能又想进一步过滤，应用另一套 criteria。**

> [!info] 建议复习原书图表：第 185 页 - 图 7-3（Repeated stages in the aggregation pipeline）
> 一句话概括：同一条管道里 `$match` 之类同一类型的 stage 可以出现多次（例如开头过滤一次、加工之后再过滤一次）。
> 核心结论：**不要把 stage 想成"每种最多用一次"；多次 `$match` / `$project` 是常规写法，而且是重要的性能手段。**

> [!abstract] 小结（p185 原文 recap）
> **管道作用于 MongoDB 集合。它们由 stage 组成，每个 stage 对其输入执行不同的数据处理任务，并把文档作为输出传给下一个 stage。最后，在处理结束时，一条管道产生输出，我们可以在应用里拿它做点什么，或者把它发到一个集合里留作后用。**
> **在许多情况下，为了完成我们需要做的分析，我们会在单条管道内多次包含同类型的 stage。**

#### 7.2 Getting Started with Stages: Familiar Operations（p185）

**为了上手开发聚合管道，我们先构建一些涉及你已经熟悉的操作的管道。我们将考察 `match`、`project`、`sort`、`skip` 和 `limit` 这几个 stage。**

**示例数据集（companies）**：

- **公司数据集合**，有若干字段说明公司的细节，如 **name、公司的简短描述、以及公司成立的年份**。
- **还有描述公司经历过的融资轮次（funding rounds）、公司重要里程碑、公司是否经历过 IPO（首次公开募股），以及如果经历过的话该 IPO 的细节** 的字段。

Facebook, Inc. 的示例文档：

```javascript
{
  "_id" : "52cdef7c4bab8bd675297d8e",
  "name" : "Facebook",
  "category_code" : "social",
  "founded_year" : 2004,
  "description" : "Social network",
  "funding_rounds" : [{
      "id" : 4,
      "round_code" : "b",
      "raised_amount" : 27500000,
      "raised_currency_code" : "USD",
      "funded_year" : 2006,
      "investments" : [
        {
          "company" : null,
          "financial_org" : {
            "name" : "Greylock Partners",
            "permalink" : "greylock"
          },
          "person" : null
        },
        {
          "company" : null,
          "financial_org" : {
            "name" : "Meritech Capital Partners",
            "permalink" : "meritech-capital-partners"
          },
          "person" : null
        },
        {
          "company" : null,
          "financial_org" : {
            "name" : "Founders Fund",
            "permalink" : "founders-fund"
          },
          "person" : null
        },
        {
          "company" : null,
          "financial_org" : {
            "name" : "SV Angel",
            "permalink" : "sv-angel"
          },
          "person" : null
        }
      ]
    },
    {
      "id" : 2197,
      "round_code" : "c",
      "raised_amount" : 15000000,
      "raised_currency_code" : "USD",
      "funded_year" : 2008,
      "investments" : [
        {
          "company" : null,
          "financial_org" : {
            "name" : "European Founders Fund",
            "permalink" : "european-founders-fund"
          },
          "person" : null
        }
      ]
    }],
  "ipo" : {
    "valuation_amount" : NumberLong("104000000000"),
    "valuation_currency_code" : "USD",
    "pub_year" : 2012,
    "pub_month" : 5,
    "pub_day" : 18,
    "stock_symbol" : "NASDAQ:FB"
  }
}
```

**① 最简单的 `$match`（等价于 `find`）**

```javascript
db.companies.aggregate([
    {$match: {founded_year: 2004}},
])
```

等价于：

```javascript
db.companies.find({founded_year: 2004})
```

**② 加 `$project` 收窄输出**

```javascript
db.companies.aggregate([
  {$match: {founded_year: 2004}},
  {$project: {
    _id: 0,
    name: 1,
    founded_year: 1
  }}
])
```

```
{"name": "Digg", "founded_year": 2004 }
{"name": "Facebook", "founded_year": 2004 }
{"name": "AddThis", "founded_year": 2004 }
{"name": "Veoh", "founded_year": 2004 }
{"name": "Pando Networks", "founded_year": 2004 }
{"name": "Jobster", "founded_year": 2004 }
{"name": "AllPeers", "founded_year": 2004 }
{"name": "blinkx", "founded_year": 2004 }
{"name": "Yelp", "founded_year": 2004 }
{"name": "KickApps", "founded_year": 2004 }
{"name": "Flickr", "founded_year": 2004 }
{"name": "FeedBurner", "founded_year": 2004 }
{"name": "Dogster", "founded_year": 2004 }
{"name": "Sway", "founded_year": 2004 }
{"name": "Loomia", "founded_year": 2004 }
{"name": "Redfin", "founded_year": 2004 }
{"name": "Wink", "founded_year": 2004 }
{"name": "Techmeme", "founded_year": 2004 }
{"name": "Eventful", "founded_year": 2004 }
{"name": "Oodle", "founded_year": 2004 }
...
```

**管道的形态要点（p188）**：

| 要点 | 内容 |
|---|---|
| 入口方法 | **我们使用的是 `aggregate` 方法——这是我们想跑聚合查询时调用的方法** |
| 管道是什么 | **要进行聚合，我们传入一条聚合管道。管道是一个【以文档为元素的数组】** |
| 元素要求 | **其中每个文档都必须【规定某个特定的 stage 操作符】** |
| 本例构成 | 两个 stage：**一个用于过滤的 `match` stage**，以及**一个把每个文档的输出限制为仅两个字段的 `project` stage** |
| 数据流 | **`match` stage 对集合做过滤，并把结果文档【逐个】传给 `project` stage。`project` stage 接着执行自己的操作（重塑文档），然后把输出传出管道回到我们这里** |

**③ 加 `$limit` —— 注意 stage 顺序**

```javascript
db.companies.aggregate([
  {$match: {founded_year: 2004}},
  {$limit: 5},
  {$project: {
    _id: 0,
    name: 1}}
])
```

```
{"name": "Digg"}
{"name": "Facebook"}
{"name": "AddThis"}
{"name": "Veoh"}
{"name": "Pando Networks"}
```

> [!warning] stage 顺序影响开销（重要）
> **注意我们构建这条管道的方式是【把 limit 放在 project stage 之前】。**
> **如果我们先跑 project stage 再 limit（如下），我们会得到完全一样的结果，但我们不得不让成百上千个文档通过 project stage，最后才把结果限制到 5 个：**
> ```javascript
> db.companies.aggregate([
>   {$match: {founded_year: 2004}},
>   {$project: {
>     _id: 0,
>     name: 1}},
>   {$limit: 5}
> ])
> ```
>
> **无论某个发布版本的 MongoDB 查询计划器具备什么样的优化能力，你都应当【始终考虑你的聚合管道的效率】。在构建管道时，确保你在限制【需要从一个 stage 传往下一个 stage 的文档数量】。**

**④ 排序 `$sort` —— 顺序何时重要**

> [!abstract] 决策规则（p189）
> **这需要仔细考虑文档流过一整条管道的整个过程。**
> - **在上一个查询的情形中，我们只关心匹配查询的前五个文档，无论它们如何排序，所以把 limit 作为第二个 stage 完全没问题。**
> - **然而，如果【顺序重要】，那么我们就【需要在 limit stage 之前先 sort】。**

```javascript
db.companies.aggregate([
    { $match: { founded_year: 2004 } },
    { $sort: { name: 1} },
    { $limit: 5 },
    { $project: {
        _id: 0,
        name: 1 } }
])
```

```
{"name": "1915 Studios"}
{"name": "1Scan"}
{"name": "2GeeksinaLab"}
{"name": "2GeeksinaLab"}
{"name": "2threads"}
```

- **注意我们现在看到的是【不同的一组五家公司】，得到的是按 name 字母数字顺序排列的前五个文档。**

**⑤ 加 `$skip` —— 五个 stage 的完整例子**

```javascript
db.companies.aggregate([
  {$match: {founded_year: 2004}},
  {$sort: {name: 1}},
  {$skip: 10},
  {$limit: 5},
  {$project: {
    _id: 0,
    name: 1}},
])
```

> [!note] 五阶段复盘（p189-190）
> 1. **过滤 companies 集合，只找 `founded_year` 为 2004 的文档**
> 2. **按 name 升序排序**
> 3. **跳过前 10 个匹配**
> 4. **把最终结果限制到 5 个**
> 5. **把这 5 个文档交给 project stage，在那里重塑文档，使输出文档只包含公司名**

> [!note] 为什么要有这些"你已经熟悉"的操作？
> **我们看了如何用执行你已经熟悉的操作的那些 stage 来构建管道。之所以在聚合框架里提供这些操作，是因为它们对于我们在后续各节讨论的 stage 想要完成的那类分析是【必需的】。**
> **随着本章余下部分的展开，我们将深入探讨聚合框架提供的其他操作。**

#### 7.3 Expressions（p190）

**随着我们对聚合框架的讨论深入，了解【有哪些不同类型的表达式】可供你在构建聚合管道时使用是很重要的。聚合框架支持许多不同类别的表达式：**

| 表达式类别 | 能力 |
|---|---|
| **Boolean expressions（布尔）** | 允许我们使用 **AND、OR、NOT** 表达式 |
| **Set expressions（集合）** | 允许我们**把数组当集合来处理**。特别是**可以取两个或更多集合的【交集（intersection）或并集（union）】；也可以取两个集合的【差（difference）】，以及执行许多其他集合操作** |
| **Comparison expressions（比较）** | 使我们能够表达**许多不同类型的范围过滤器** |
| **Arithmetic expressions（算术）** | 使我们能计算 **ceiling（上限取整）、floor（下限取整）、natural log（自然对数）和 log（对数）**，以及执行**乘、除、加、减**等简单算术运算。**我们甚至可以做更复杂的运算，例如计算一个值的平方根（square root）** |
| **String expressions（字符串）** | 允许我们**拼接（concatenate）、查找子串（find substrings），以及执行与大小写和文本搜索相关的操作** |
| **Array expressions（数组）** | 为操纵数组提供大量能力，包括**过滤数组元素、对数组切片（slice）、或从一个特定数组取一段范围的值** |
| **Variable expressions（变量）** | （本书不深入）允许我们**处理字面量、解析日期值的表达式以及条件表达式** |
| **Accumulators（累加器）** | 提供**计算总和、描述性统计（descriptive statistics）以及许多其他类型的值**的能力 |

#### 7.4 $project（p191）

**现在我们要更深入地研究 project stage 与文档重塑，探索在你开发的应用中最常见的那类重塑操作。**

##### 7.4.1 提升嵌套字段（promoting nested fields）

```javascript
db.companies.aggregate([
  {$match: {"funding_rounds.investments.financial_org.permalink": "greylock" }},
  {$project: {
    _id: 0,
    name: 1,
    ipo: "$ipo.pub_year",
    valuation: "$ipo.valuation_amount",
    funders: "$funding_rounds.investments.financial_org.permalink"
  }}
]).pretty()
```

- **我们正在过滤所有【曾有 Greylock Partners 参与过的融资轮次】的公司。permalink 值 `"greylock"` 是这类文档的唯一标识符。**

**`project` stage 做了什么（p194）**：

| 动作 | 说明 |
|---|---|
| 抑制 `_id` | **`_id: 0`** |
| 保留 `name` | **`name: 1`** |
| **提升（promote）嵌套字段** | **这个 project 用【点号表示法（dot notation）】表达字段路径，探入 `ipo` 字段和 `funding_rounds` 字段，从那些嵌套文档和数组中选择值。** **该 project stage 会让这些值成为它产出的输出文档中的【顶层字段】** |

**输出示例**：

```javascript
{
  "name" : "Digg",
  "funders" : [
    [
      "greylock",
      "omidyar-network"
    ],
    [
      "greylock",
      "omidyar-network",
      "floodgate",
      "sv-angel"
    ],
    [
      "highland-capital-partners",
      "greylock",
      "omidyar-network",
      "svb-financial-group"
    ]
  ]
}
{
  "name" : "Facebook",
  "ipo" : 2012,
  "valuation" : NumberLong("104000000000"),
  "funders" : [
    [
      "accel-partners"
    ],
    [
      "greylock",
      "meritech-capital-partners",
      "founders-fund",
      "sv-angel"
    ],
    ...
    [
      "goldman-sachs",
      "digital-sky-technologies-fo"
    ]
  ]
}
{
  "name" : "Revision3",
  "funders" : [
    [
      "greylock",
      "sv-angel"
    ],
    [
      "greylock"
    ]
  ]
}
...
```

**语义要点**：

> [!note] `$` 在这里是什么意思
> **在输出中，每个文档有一个 `name` 字段和一个 `funders` 字段。对于那些经历过 IPO 的公司，`ipo` 字段包含公司上市的年份，`valuation` 字段包含公司在 IPO 时的估值。**
> **注意在所有这些文档中，这些都是【顶层字段】，而这些字段的值是从嵌套文档和数组中【提升】上来的。**
> **在我们的 project stage 中用来为 `ipo`、`valuation` 和 `funders` 指定值的 `$` 字符，表示这些值【应被解释为字段路径】，并被用来分别为每个字段选择应当被投影的值。**

**为什么 `funders` 是"数组的数组"（p195）**：

> [!warning] 易错现象
> **你可能注意到的一件事是，我们看到 `funders` 打印出了多个值。事实上，我们看到的是一个【数组的数组（an array of arrays）】。**
> 原因链：
> 1. 根据我们对 Facebook 示例文档的检视，我们知道**所有出资方都列在一个名为 `investments` 的数组中**。
> 2. **我们的 stage 指定：我们要为【每一轮融资】的 `investments` 数组中的每一项投影出 `financial_org.permalink` 值。**
> 3. **于是，就构建出了一个由出资方名字数组组成的数组。**

> [!note] `$project` 的唯一做不到的事（p196）
> **在后面几节中，我们会看如何对字符串、日期和许多其他值类型执行算术及其他操作，以投影出各种形状和大小的文档。**
> **在 project stage 中我们【几乎唯一做不到】的事情就是【改变一个值的数据类型】。**

#### 7.5 $unwind（p196）

**在聚合管道中处理数组字段时，经常需要包含一个或多个 unwind stage。这让我们能产生这样的输出：【指定数组字段中的每个元素对应一个输出文档】。**

> [!info] 建议复习原书图表：第 196 页 - 图 7-4（\$unwind takes an array from the input document and creates an output document for each element in that array）
> 一句话概括：输入文档有 3 个 key，第 3 个 key 的值是含 3 个元素的数组；`$unwind` 之后产出 3 个文档，每个文档的 key3 是【单个值】而不是数组。
> 核心结论：**`$unwind` 是"一对多展开"——数组有几个元素就产出几个文档**；若数组有 10 个元素，unwind stage 就会产出 10 个输出文档。

**回到 companies 例子（p196-197）**：

```javascript
db.companies.aggregate([
  {$match: {"funding_rounds.investments.financial_org.permalink": "greylock"} },
  {$project: {
    _id: 0,
    name: 1,
    amount: "$funding_rounds.raised_amount",
    year: "$funding_rounds.funded_year"
  }}
])
```

**不加 unwind 时的问题 —— 输出里 `amount` 和 `year` 都是数组**：

```javascript
{
  "name" : "Digg",
  "amount" : [
    8500000,
    2800000,
    28700000,
    5000000
  ],
  "year" : [
    2006,
    2005,
    2008,
    2011
  ]
}
{
  "name" : "Facebook",
  "amount" : [
    500000,
    12700000,
    27500000,
    ...
```

> [!warning] 为什么是数组
> **该查询产生的文档中 `amount` 和 `year` 都是数组，因为我们在访问 `funding_rounds` 数组【每个元素】的 `raised_amount` 和 `funded_year`。**

**加上 `$unwind`（p199）**：

> [!info] 建议复习原书图表：第 199 页 - 图 7-5（The outline of our aggregation pipeline so far, matching for "greylock" then unwinding the "funding_rounds", and finally projecting out the name, amount, and year for each of the funding rounds）
> 一句话概括：管道顺序 = `$match`（先按 greylock 过滤公司）→ `$unwind: "$funding_rounds"`（把每轮融资摊平）→ `$project`（输出每一轮的 name/amount/year）。
> 核心结论：**`$unwind` 必须放在需要"逐元素"读取的 `$project` 之前**，否则拿到的还是数组。

```javascript
db.companies.aggregate([
  { $match: {"funding_rounds.investments.financial_org.permalink": "greylock"} },
  { $unwind: "$funding_rounds" },
  { $project: {
    _id: 0,
    name: 1,
    amount: "$funding_rounds.raised_amount",
    year: "$funding_rounds.funded_year"
  } }
])
```

> [!note] `$unwind` 的输出形态
> **unwind stage 会为它接收到的每一个输入文档产出一份精确的副本。所有字段都具有相同的 key 和 value，唯一例外是 `funding_rounds` 字段——它不再是一个由 `funding_rounds` 文档组成的数组，而是拥有一个【单个文档】的值，对应于一轮个别的融资。**

```
{"name": "Digg", "amount": 8500000, "year": 2006 }
{"name": "Digg", "amount": 2800000, "year": 2005 }
{"name": "Digg", "amount": 28700000, "year": 2008 }
{"name": "Digg", "amount": 5000000, "year": 2011 }
{"name": "Facebook", "amount": 500000, "year": 2004 }
{"name": "Facebook", "amount": 12700000, "year": 2005 }
{"name": "Facebook", "amount": 27500000, "year": 2006 }
{"name": "Facebook", "amount": 240000000, "year": 2007 }
{"name": "Facebook", "amount": 60000000, "year": 2007 }
{"name": "Facebook", "amount": 15000000, "year": 2008 }
{"name": "Facebook", "amount": 100000000, "year": 2008 }
{"name": "Facebook", "amount": 60000000, "year": 2008 }
{"name": "Facebook", "amount": 200000000, "year": 2009 }
{"name": "Facebook", "amount": 210000000, "year": 2010 }
{"name": "Facebook", "amount": 1500000000, "year": 2011 }
{"name": "Revision3", "amount": 1000000, "year": 2006 }
{"name": "Revision3", "amount": 8000000, "year": 2007 }
...
```

**再加一个字段，暴露出管道的一个问题（p200）**：

```javascript
db.companies.aggregate([
  { $match: {"funding_rounds.investments.financial_org.permalink": "greylock"} },
  { $unwind: "$funding_rounds" },
  { $project: {
    _id: 0,
    name: 1,
    funder: "$funding_rounds.investments.financial_org.permalink",
    amount: "$funding_rounds.raised_amount",
    year: "$funding_rounds.funded_year"
  } }
])
```

输出（注意 `funder` 又成了数组）：

```javascript
{
  "name" : "Digg",
  "funder" : [
    "greylock",
    "omidyar-network"
  ],
  "amount" : 8500000,
  "year" : 2006
}
{
  "name" : "Digg",
  "funder" : [
    "greylock",
    "omidyar-network",
    "floodgate",
    "sv-angel"
  ],
  "amount" : 2800000,
  "year" : 2005
}
...
{
  "name" : "Farecast",
  "funder" : [
    "madrona-venture-group",
    "wrf-capital"
  ],
  "amount" : 1500000,
  "year" : 2004
}
{
  "name" : "Farecast",
  "funder" : [
    "greylock",
    "madrona-venture-group",
    "wrf-capital"
  ],
  "amount" : 7000000,
  "year" : 2005
}
{
  "name" : "Farecast",
  "funder" : [
    "greylock",
    "madrona-venture-group",
    "par-capital-management",
    "pinnacle-ventures",
    "sutter-hill-ventures",
    "wrf-capital"
  ],
  "amount" : 12100000,
  "year" : 2007
}
```

**两个问题（p201-202）**：

> [!warning] 问题 1：`funder` 为什么又成了数组？
> **`funding_rounds.investments` 字段【本身】就是一个数组。多个出资方可以参与每一轮融资，所以 `investments` 会列出这些出资方中的每一个。**
> **于是正如我们最初在 `raised_amount` 和 `funded_year` 字段上看到的那样，因为 `investments` 是一个数组值字段，我们在 `funder` 上又看到了数组。**

> [!warning] 问题 2：混进了 Greylock 并未参与的融资轮次
> **另一个问题是，由于我们编写这条管道的方式，【许多代表 Greylock 并未参与的融资轮次的文档】被传给了 project stage。看看 Farecast 的融资轮次就能发现这一点。**
> **这个问题源于：我们的 match stage 选出的是"Greylock 至少参与过一轮融资"的【所有公司】。**
> **如果我们只想考虑 Greylock 实际参与的那些融资轮次，就需要想办法用不同的方式过滤。**

**解法对比（p202）**：

| 方案 | 评价 |
|---|---|
| **把 unwind 与 match 的顺序倒过来**（即先 unwind 再 match） | **这保证我们只会匹配从 unwind stage 出来的文档。但仔细想想就清楚：以 unwind 作为第一个 stage，我们会【扫描整个集合】** |
| **再加第二个 match stage（推荐）** | 见下 |

> [!abstract] 效率总则（必背）
> **为了效率，我们希望【在管道中尽可能早地 match】。这能让聚合框架例如去利用 **索引**。**

**最终写法：同类型 stage 出现两次**

```javascript
db.companies.aggregate([
  { $match: {"funding_rounds.investments.financial_org.permalink": "greylock"} },
  { $unwind: "$funding_rounds" },
  { $match: {"funding_rounds.investments.financial_org.permalink": "greylock"} },
  { $project: {
    _id: 0,
    name: 1,
    individualFunder: "$funding_rounds.investments.person.permalink",
    fundingOrganization: "$funding_rounds.investments.financial_org.permalink",
    amount: "$funding_rounds.raised_amount",
    year: "$funding_rounds.funded_year"
  } }
])
```

| 阶段 | 作用 |
|---|---|
| 第 1 个 `$match` | **先过滤出"Greylock 至少参与过一轮融资"的公司** |
| `$unwind` | **把融资轮次摊平** |
| 第 2 个 `$match` | **再过滤一次，于是只有那些代表 Greylock 实际参与过的融资轮次的文档会被传给 project stage** |

> [!note] 呼应第 7.1 节
> **正如本章开头提到的，我们经常需要包含【多个同类型的 stage】。这就是一个好例子：**
> **我们先通过过滤，把"待考虑文档集"收窄到 Greylock 至少参与过一轮融资的那些公司，以此减少我们最初要查看的文档数量。**
> **然后，通过 unwind stage，我们得到一批代表融资轮次的文档——这些轮次来自 Greylock 确实投资过的公司，但其中有个别轮次 Greylock 并未参与。**
> **我们只需再包含一个过滤器（用第二个 match stage），就能把所有我们不感兴趣的融资轮次清掉。**

#### 7.6 Array Expressions（p203）

**现在我们把注意力转向数组表达式。作为深入的一部分，我们考察在 project stage 中使用数组表达式。**

##### 7.6.1 `$filter` 表达式（p203）

**我们要考察的第一个表达式是一个 filter（过滤）表达式。filter 表达式根据过滤条件选择数组中的一个子集元素。**

```javascript
db.companies.aggregate([
  { $match: {"funding_rounds.investments.financial_org.permalink": "greylock"} },
  { $project: {
    _id: 0,
    name: 1,
    founded_year: 1,
    rounds: { $filter: {
      input: "$funding_rounds",
      as: "round",
      cond: { $gte: ["$$round.raised_amount", 100000000] } } }
  } },
  { $match: {"rounds.investments.financial_org.permalink": "greylock" } },
]).pretty()
```

**`$filter` 的三个必填选项（p203-204）**：

| 选项 | 作用 | 本例取值 |
|---|---|---|
| **`input`** | **我们简单地指定一个数组。本例中用一个字段路径指示符来标识 companies 集合文档中的 `funding_rounds` 数组** | `"$funding_rounds"` |
| **`as`** | **指定我们希望在 filter 表达式其余部分中用来称呼这个 `funding_rounds` 数组的名字** | `"round"` |
| **`cond`** | **指定一个条件。该条件应提供用来过滤我们作为 input 提供的那个数组的 criteria，从而选出一个子集** | `{ $gte: ["$$round.raised_amount", 100000000] }` |

**本例的过滤语义**：**我们只选择那些 `funding_round` 的 `raised_amount` 【大于或等于 1 亿】的元素。**

> [!note] `$$` 的作用（必考）
> **在指定条件时，我们使用了 `$$`。我们用 `$$` 来【引用一个在我们正在编写的表达式中定义的变量】。**
> **`as` 子句在我们的 filter 表达式内定义了一个变量。这个变量名为 `round`，因为那是我们在 `as` 子句中给它的标签。**
> **这样做是为了【消除"对变量的引用"与"字段路径"之间的歧义】。**
> **本例中，我们的比较表达式接受一个两值数组，并在第一个提供的值【大于或等于】第二个值时返回 true。**

**输出语义**：

> [!note] 这条管道的 project stage 会产出什么
> **鉴于这个 filter，输出文档会有 `name`、`founded_year` 和 `rounds` 字段。**
> **`rounds` 的值将是【由匹配我们过滤条件的元素组成的数组】：即 raised amount 大于 100,000,000 美元。**
> **在随后的 match stage 中，像我们之前做过的那样，我们简单地把输入文档过滤为那些以某种方式被 Greylock 投资过的。**

输出示例（Dropbox）：

```javascript
{
  "name" : "Dropbox",
  "founded_year" : 2007,
  "rounds" : [
    {
      "id" : 25090,
      "round_code" : "b",
      "source_description" :
        "Dropbox Raises $250M In Funding, Boasts 45 Million Users",
      "raised_amount" : 250000000,
      "raised_currency_code" : "USD",
      "funded_year" : 2011,
      "investments" : [
        {
          "financial_org" : {
            "name" : "Index Ventures",
            "permalink" : "index-ventures"
          }
        },
        {
          "financial_org" : {
            "name" : "RIT Capital Partners",
            "permalink" : "rit-capital-partners"
          }
        },
        {
          "financial_org" : {
            "name" : "Valiant Capital Partners",
            "permalink" : "valiant-capital-partners"
          }
        },
        {
          "financial_org" : {
            "name" : "Benchmark",
            "permalink" : "benchmark-2"
          }
        },
        {
          "company" : null,
          "financial_org" : {
            "name" : "Goldman Sachs",
            "permalink" : "goldman-sachs"
          },
          "person" : null
        },
        {
          "financial_org" : {
            "name" : "Greylock Partners",
            "permalink" : "greylock"
          }
        },
        {
          "financial_org" : {
            "name" : "Institutional Venture Partners",
            "permalink" : "institutional-venture-partners"
          }
        },
        {
          "financial_org" : {
            "name" : "Sequoia Capital",
            "permalink" : "sequoia-capital"
          }
        },
        {
          "financial_org" : {
            "name" : "Accel Partners",
            "permalink" : "accel-partners"
          }
        },
        {
          "financial_org" : {
            "name" : "Glynn Capital Management",
            "permalink" : "glynn-capital-management"
          }
        },
        {
          "financial_org" : {
            "name" : "SV Angel",
            "permalink" : "sv-angel"
          }
        }
      ]
    }
  ]
}
```

> [!note] 结论
> **只有那些 raised amount 超过 100,000,000 美元的 `rounds` 数组元素会通过过滤器。就 Dropbox 而言，只有一轮满足该条件。**
> **你在如何设置 filter 表达式上有很大的灵活性，但这是它的基本形式，也是这个特定数组表达式的一个具体用例。**

##### 7.6.2 `$arrayElemAt` 数组元素操作符（p206）

**场景：我们只想取出第一轮和最后一轮**（例如想看它们发生在什么时候，或比较它们的金额——**这些是我们可以用日期和算术表达式做的事，见下一节**）。

```javascript
db.companies.aggregate([
  { $match: { "founded_year": 2010 } },
  { $project: {
    _id: 0,
    name: 1,
    founded_year: 1,
    first_round: { $arrayElemAt: [ "$funding_rounds", 0 ] },
    last_round: { $arrayElemAt: [ "$funding_rounds", -1 ] }
  } }
]).pretty()
```

> [!note] 语法要点
> **注意在 project stage 中使用 `$arrayElemAt` 的语法。我们定义一个想投影出来的字段，并把它的值指定为一个【以 `$arrayElemAt` 作为字段名、以一个两元素数组作为值】的文档。**
> - **第一个元素应当是一个字段路径，指定我们要从中选择的数组字段。**
> - **第二个元素标识我们想要的该数组内的位置（slot）。记住【数组是 0-indexed】。**

> [!tip] 从末尾取：`-1`
> **在许多情况下，数组的长度并不容易获得。要从数组末尾开始选择数组位置，请使用【负整数】。数组中的最后一个元素用 `-1` 标识。**

输出示例：

```javascript
{
  "name" : "vufind",
  "founded_year" : 2010,
  "first_round" : {
    "id" : 19876,
    "round_code" : "angel",
    "source_url" : "",
    "source_description" : "",
    "raised_amount" : 250000,
    "raised_currency_code" : "USD",
    "funded_year" : 2010,
    "funded_month" : 9,
    "funded_day" : 1,
    "investments" : [ ]
  },
  "last_round" : {
    "id" : 57219,
    "round_code" : "seed",
    "source_url" : "",
    "source_description" : "",
    "raised_amount" : 500000,
    "raised_currency_code" : "USD",
    "funded_year" : 2012,
    "funded_month" : 7,
    "funded_day" : 1,
    "investments" : [ ]
  }
}
```

##### 7.6.3 `$slice` 表达式（p206）

**与 `$arrayElemAt` 相关的是 `$slice` 表达式。这让我们能不只返回一个、而是按顺序返回【多个】数组元素，从某个特定索引开始：**

```javascript
db.companies.aggregate([
  { $match: { "founded_year": 2010 } },
  { $project: {
    _id: 0,
    name: 1,
    founded_year: 1,
    early_rounds: { $slice: [ "$funding_rounds", 1, 3 ] }
  } }
]).pretty()
```

> [!note] 本例语义
> **这里同样针对 `funding_rounds` 数组：我们从索引 1 开始，从数组中取三个元素。**
> **也许我们知道在这个数据集中第一轮融资没那么有意思，或者我们只是想要一些早期的轮次但不想要最第一轮的。**

##### 7.6.4 `$size` 操作符（p207）

> [!note] 定位
> **过滤和选择数组的个别元素或切片，是我们需要对数组执行的较常见操作之一。但【最常见的】大概还是确定一个数组的大小或长度。为此可以用 `$size` 操作符：**

```javascript
db.companies.aggregate([
  { $match: { "founded_year": 2004 } },
  { $project: {
    _id: 0,
    name: 1,
    founded_year: 1,
    total_rounds: { $size: "$funding_rounds" }
  } }
]).pretty()
```

- **当在 project stage 中使用时，一个 `$size` 表达式会简单地提供一个值，即该数组中的元素个数。**

> [!tip] 收尾提示
> **在本节中，我们探索了一些最常见的数组表达式。还有更多，而且这个列表随着每个版本发布还在增长。请查阅 MongoDB 文档中的 Aggregation Pipeline Quick Reference，以获得所有可用表达式的摘要。**

#### 7.7 Accumulators（p208）

**至此，我们已经覆盖了几种不同类型的表达式。接下来看聚合框架提供了哪些累加器（accumulators）。**

> [!note] 定义
> **累加器本质上是另一种类型的表达式，但我们把它们单独归为一类来思考，因为【它们从【多个文档】里的字段值中计算出一个值】。**

**聚合框架提供的累加器一览（p208）**：

| 累加器 | 作用 |
|---|---|
| **`$sum`** | **对某个特定字段中的所有值求和** |
| **`$avg`** | 计算平均值 |
| **`$first` / `$last`** | **我们同样把 `$first` 和 `$last` 视为累加器，因为它们【考虑流经该 stage 的【所有文档】中的值】** |
| **`$max` / `$min`** | **另外两个累加器的例子，它们考察一条文档流并【只保存它们看到的值中的一个】** |
| **`$mergeObjects`** | **可以把多个文档合并成一个文档** |
| **`$push`** | **面向数组的累加器：随着文档流经管道 stage，可以把值 push 到一个数组上** |
| **`$addToSet`** | **与 `$push` 非常相似，【唯一区别是它确保结果数组中不包含重复值】** |
| 描述性统计类 | **还有一些用于计算描述性统计的表达式——例如用于计算【样本标准差】与【总体标准差】。两者都作用于流经管道 stage 的文档流** |

> [!warning] 版本演进（必考）
> **在 MongoDB 3.2 之前，累加器【只在 group stage 中可用】。**
> **MongoDB 3.2 引入了在 project stage 中访问【累加器的一个子集】的能力。**
> **group stage 中的累加器与 project stage 中的累加器之间的主要区别是：**
> - **在 project stage 中，`$sum` 和 `$avg` 这类累加器【必须作用于单个文档内的数组】；**
> - **而 group stage 中的累加器（我们将在后面一节看到）让你具备【跨多个文档】的值执行计算的能力。**

##### 7.7.1 Using Accumulators in Project Stages（p208）

**第一个例子：在 project stage 中使用累加器。**

```javascript
db.companies.aggregate([
  { $match: { "funding_rounds": { $exists: true, $ne: [ ]} } },
  { $project: {
    _id: 0,
    name: 1,
    largest_round: { $max: "$funding_rounds.raised_amount" }
  } }
])
```

| 要点 | 说明 |
|---|---|
| `$match` 的写法 | **我们的 match stage 过滤出【含有 `funding_rounds` 字段】且【funding_rounds 数组非空】的文档** |
| 为什么能用累加器 | **因为在每个公司文档内 `$funding_rounds` 的值是一个数组，所以我们可以使用累加器** |
| 前提 | **记住：在 project stage 中，累加器【必须作用于一个数组值的字段】** |

> [!tip] 这个例子"很酷"的地方
> **我们可以通过【探入该数组内的一个内嵌文档】，轻松识别出数组中的最大值，并在输出文档中投影这个 max 值。**

```
{ "name" : "Wetpaint", "largest_round" : 25000000 }
{ "name" : "Digg", "largest_round" : 28700000 }
{ "name" : "Facebook", "largest_round" : 1500000000 }
{ "name" : "Omnidrive", "largest_round" : 800000 }
{ "name" : "Geni", "largest_round" : 10000000 }
{ "name" : "Twitter", "largest_round" : 400000000 }
{ "name" : "StumbleUpon", "largest_round" : 17000000 }
{ "name" : "Gizmoz", "largest_round" : 6500000 }
{ "name" : "Scribd", "largest_round" : 13000000 }
{ "name" : "Slacker", "largest_round" : 40000000 }
{ "name" : "Lala", "largest_round" : 20000000 }
{ "name" : "eBay", "largest_round" : 6700000 }
{ "name" : "MeetMoi", "largest_round" : 2575000 }
{ "name" : "Joost", "largest_round" : 45000000 }
{ "name" : "Babelgum", "largest_round" : 13200000 }
{ "name" : "Plaxo", "largest_round" : 9000000 }
{ "name" : "Cisco", "largest_round" : 2500000 }
{ "name" : "Yahoo!", "largest_round" : 4800000 }
{ "name" : "Powerset", "largest_round" : 12500000 }
{ "name" : "Technorati", "largest_round" : 10520000 }
...
```

**第二个例子：用 `$sum` 累加器计算每个公司的总融资额**：

```javascript
db.companies.aggregate([
  { $match: { "funding_rounds": { $exists: true, $ne: [ ]} } },
  { $project: {
    _id: 0,
    name: 1,
    total_funding: { $sum: "$funding_rounds.raised_amount" }
  } }
])
```

> [!note] 收尾
> **这只是用 project stage 中的累加器所能做到的事情的一瞥。同样，建议你查阅 MongoDB 文档中的 Aggregation Pipeline Quick Reference，以获得可用累加器表达式的完整概览。**

#### 7.8 Introduction to Grouping（p209）

> [!note] 历史定位
> **历史上，累加器是 MongoDB 聚合框架中 group stage 的专属领域。**
> **group stage 执行的功能【类似于 SQL 的 `GROUP BY` 命令】。**
> **在一个 group stage 中，我们可以把来自多个文档的值聚合在一起，并对它们执行某种聚合操作，例如计算平均值。**

**例子一：按成立年份分组，算平均员工数（p210）**

```javascript
db.companies.aggregate([
  { $group: {
    _id: { founded_year: "$founded_year" },
    average_number_of_employees: { $avg: "$number_of_employees" }
  } },
  { $sort: { average_number_of_employees: -1 } }
])
```

- **这里我们用 group stage 把所有公司按它们成立的年份聚合在一起，然后计算每一年的平均员工数。**

```
{ "_id" : { "founded_year" : 1847 }, "average_number_of_employees" : 405000 }
{ "_id" : { "founded_year" : 1896 }, "average_number_of_employees" : 388000 }
{ "_id" : { "founded_year" : 1933 }, "average_number_of_employees" : 320000 }
{ "_id" : { "founded_year" : 1915 }, "average_number_of_employees" : 186000 }
{ "_id" : { "founded_year" : 1903 }, "average_number_of_employees" : 171000 }
{ "_id" : { "founded_year" : 1865 }, "average_number_of_employees" : 125000 }
{ "_id" : { "founded_year" : 1921 }, "average_number_of_employees" : 107000 }
{ "_id" : { "founded_year" : 1835 }, "average_number_of_employees" : 100000 }
{ "_id" : { "founded_year" : 1952 }, "average_number_of_employees" : 92900 }
{ "_id" : { "founded_year" : 1946 }, "average_number_of_employees" : 91500 }
{ "_id" : { "founded_year" : 1947 }, "average_number_of_employees" : 88510.5 }
{ "_id" : { "founded_year" : 1898 }, "average_number_of_employees" : 80000 }
{ "_id" : { "founded_year" : 1968 }, "average_number_of_employees" : 73550 }
{ "_id" : { "founded_year" : 1957 }, "average_number_of_employees" : 70055 }
{ "_id" : { "founded_year" : 1969 }, "average_number_of_employees" : 67635.1 }
{ "_id" : { "founded_year" : 1928 }, "average_number_of_employees" : 51000 }
{ "_id" : { "founded_year" : 1963 }, "average_number_of_employees" : 50503 }
{ "_id" : { "founded_year" : 1959 }, "average_number_of_employees" : 47432.5 }
{ "_id" : { "founded_year" : 1902 }, "average_number_of_employees" : 41171.5 }
{ "_id" : { "founded_year" : 1887 }, "average_number_of_employees" : 35000 }
...
```

**输出结构与业务含义**：

- **输出包含的文档，其 `_id` 值是一个【文档】，然后是一份关于平均员工数的报告。**
- **这是我们在评估"公司成立年份"与其成长之间的相关性时可能做的第一步分析，或许还要对公司年龄做归一化。**

**`_id` 字段是 group stage 的根本（p210-211）**：

> [!abstract] 机制
> **如你所见，我们构建的这条管道有两个 stage：一个 group stage 和一个 sort stage。**
> **group stage 的根本是【我们作为该文档一部分而指定的 `_id` 字段】。**
> **这是 `$group` 操作符本身的值（采用非常严格的解释）。我们用这个字段来定义 group stage 用它来组织它所看到的文档的依据。**
> **因为 group stage 在最前面，aggregate 命令会把 companies 集合中的【所有文档】都通过这个 stage。**
> **group stage 会把每一个 `founded_year` 值相同的文档视为【一个组】。**
> **在构造该字段的值时，这个 stage 会用 `$avg` 累加器来计算所有具有相同 `founded_year` 的公司的平均员工数。**

**`$avg` 的内部做法（p211）**：

> [!note] 你可以这样理解它
> **每当 group stage 遇到一个具有特定成立年份的文档，它就把该文档中 `number_of_employees` 的值加到一个【员工数的累计和（running sum）】上，并把【到目前为止该年份已看到的文档计数】加一。**
> **一旦所有文档都通过了 group stage，它就可以用那个累计和与计数，为它基于成立年份识别出的每一个文档分组计算平均值。**
> **在这条管道的末端，我们按 `average_number_of_employees` 降序排序。**

**例子二：用 `relationships` 找出"与较多公司有关联的人"（p211）**

`relationships` 字段形态：

```javascript
{
  "_id" : "52cdef7c4bab8bd675297d8e",
  "name" : "Facebook",
  "permalink" : "facebook",
  "category_code" : "social",
  "founded_year" : 2004,
  ...
  "relationships" : [
    {
      "is_past" : false,
      "title" : "Founder and CEO, Board Of Directors",
      "person" : {
        "first_name" : "Mark",
        "last_name" : "Zuckerberg",
        "permalink" : "mark-zuckerberg"
      }
    },
    {
      "is_past" : true,
      "title" : "CFO",
      "person" : {
        "first_name" : "David",
        "last_name" : "Ebersman",
        "permalink" : "david-ebersman"
      }
    },
    ...
  ],
  ...
}
```

聚合管道：

```javascript
db.companies.aggregate( [
  { $match: { "relationships.person": { $ne: null } } },
  { $project: { relationships: 1, _id: 0 } },
  { $unwind: "$relationships" },
  { $group: {
    _id: "$relationships.person",
    count: { $sum: 1 }
  } },
  { $sort: { count: -1 } }
]).pretty()
```

**逐步解读**：

| stage | 作用 |
|---|---|
| `$match` | **对 `relationships.person` 做匹配：过滤出所有 `person` 不为 null 的 relationships** |
| `$project` | **把匹配文档的 relationships 全部投影出来。我们只把 relationships 传给管道的下一个 stage，也就是 unwind** |
| `$unwind` | **把 relationships 摊平，使数组中的【每一个】relationship 都能进入随后的 group stage** |
| `$group` | **在 group stage 中，我们用一个字段路径标识每个 `relationship` 文档中的 person。所有 `person` 值相同的文档会被归到同一组** |
| | **正如我们前面看到的，用一个【文档】作为我们分组所围绕的值是完全没问题的** —— **所以，一个 person 的 first name、last name 和 permalink 都匹配的每一次出现，都会被聚合在一起** |
| | **我们用 `$sum` 累加器来统计每个人参与过的 relationship 的数量** |
| `$sort` | **最后按降序排序** |

输出：

```javascript
{
  "_id" : {
    "first_name" : "Tim",
    "last_name" : "Hanlon",
    "permalink" : "tim-hanlon"
  },
  "count" : 28
}
{
  "_id" : {
    "first_name" : "Pejman",
    "last_name" : "Nozad",
    "permalink" : "pejman-nozad"
  },
  "count" : 24
}
{
  "_id" : {
    "first_name" : "David S.",
    "last_name" : "Rose",
    "permalink" : "david-s-rose"
  },
  "count" : 24
}
{
  "_id" : {
    "first_name" : "Saul",
    "last_name" : "Klein",
    "permalink" : "saul-klein"
  },
  "count" : 24
}
...
```

> [!warning] 本节最重要的警示（p213-214，必考）
> **Tim Hanlon 是在本集合的公司中参与 relationships 最多的个人。**
> **有可能是 Hanlon 先生确实与 28 家公司有过关系，但我们【无法确知】，因为【同样有可能他与一家或多家公司有过多个关系，每个关系头衔不同】。**
>
> **这个例子说明了关于聚合管道的一个【非常重要的点】：**
> **在你做计算时，尤其是当你用某种累加器表达式计算聚合值时，【确保你完全理解你正在处理的是什么】。**
>
> **在本例中，我们可以说：Tim Hanlon 在我们集合中各公司的 `relationships` 文档中出现了 28 次。**
> **要弄清他究竟关联了多少家【不同的公司】，我们还得再挖深一点——但构建那条管道就留给你作为练习了。**

#### 7.9 The _id Field in Group Stages（p213）

**在继续深入讨论 group stage 之前，让我们再多谈一点 `_id` 字段，并看一些为 group 聚合 stage 构造该字段值的最佳实践。我们会走几个例子，展示我们通常对文档分组的几种不同方式。**

**例子一（p214）**：

```javascript
db.companies.aggregate([
  { $match: { founded_year: { $gte: 2013 } } },
  { $group: {
    _id: { founded_year: "$founded_year"},
    companies: { $push: "$name" }
  } },
  { $sort: { "_id.founded_year": 1 } }
]).pretty()
```

输出：

```javascript
{
  "_id" : {
    "founded_year" : 2013
  },
  "companies" : [
    "Fixya",
    "Wamba",
    "Advaliant",
    "Fluc",
    "iBazar",
    "Gimigo",
    "SEOGroup",
    "Clowdy",
    "WhosCall",
    "Pikk",
    "Tongxue",
    "Shopseen",
    "VistaGen Therapeutics"
  ]
}
...
```

- **在我们的输出中，文档有两个字段：`_id` 和 `companies`。这些文档中的每一个都包含一份在相应 `founded_year` 成立的公司列表，`companies` 是一个公司名数组。**

> [!tip] 最佳实践：给 `_id` 分组值打标签（p214）
> 原文设问：为什么不直接把成立年份作为 `_id`，而要把它包进一个字段叫 `founded_year` 的文档里？
> 答案是**语义清晰**。若不打标签，输出里 `_id: 2013` 无法自解释它是「成立年份」还是「IPO 年份」还是「融资年份」。
> **规则：`$group` 的 `_id` 尽量写成 `{ 语义名: "$字段路径" }` 的形式。**

| 写法 | 输出中的 `_id` | 可读性 |
| --- | --- | --- |
| `_id: "$founded_year"` | `_id: 2013` | 差 —— 裸值，靠猜 |
| `_id: { founded_year: "$founded_year" }` | `_id: { founded_year: 2013 }` | 好 —— 自解释 |

**例子二：`_id` 是含多个字段的子文档（p215）**

有些场景需要按「多个字段的组合」分组。下面按**成立年份 + 类别代码**分组：

```javascript
db.companies.aggregate([
  { $match: { founded_year: { $gte: 2010 } } },
  { $group: {
    _id: { founded_year: "$founded_year", category_code: "$category_code" },
    companies: { $push: "$name" }
  } },
  { $sort: { "_id.founded_year": 1 } }
]).pretty()
```

- **在 group stage 里用「多字段文档」当 `_id` 是完全合法的（perfectly fine）。**
- **排序时用 `"_id.founded_year"` 这种带引号的字段路径引用 `_id` 里的子字段。**

**例子三：按内嵌文档里的字段路径分组（p216）**

```javascript
db.companies.aggregate([
  { $group: {
    _id: { ipo_year: "$ipo.pub_year" },
    companies: { $push: "$name" }
  } },
  { $sort: { "_id.ipo_year": 1 } }
]).pretty()
```

- **这里分组依据是公司的 IPO 年份，而该年份其实是 `ipo` 这个内嵌文档里的 `pub_year` 字段。**
- **把「能伸进内嵌文档的字段路径」作为 group stage 的分组值，是很常见的做法。**

输出形如（1999 年上市的 15 家公司）：

```javascript
{
  "_id" : {
    "ipo_year" : 1999
  },
  "companies" : [
    "Akamai Technologies",
    "TiVo",
    "XO Group",
    "Nvidia",
    "Blackberry",
    "Blue Coat Systems",
    "Red Hat",
    "Brocade Communications Systems",
    "Juniper Networks",
    "F5 Networks",
    "Informatica",
    "Iron Mountain",
    "Perficient",
    "Sitestar",
    "Oxford Instruments"
  ]
}
```

> [!note] 本节新出现的累加器 `$push`（p216）
> **`$push` 是本节第一次出现的 accumulator。** 随着 group stage 逐个处理输入流中的文档，`$push` 表达式会把求值结果**追加进一个它在整轮运行中不断构建的数组**。
> 在上面这条管道里，group stage 构建的就是一个公司名数组。
> 对比：`$sum` 累加出的是一个标量，`$push` 累加出的是一个数组。

**例子四：按「文档值」分组（p217）**

这是前面已经见过、这里为了完整性再列一遍的例子：

```javascript
db.companies.aggregate( [
  { $match: { "relationships.person": { $ne: null } } },
  { $project: { relationships: 1, _id: 0 } },
  { $unwind: "$relationships" },
  { $group: {
    _id: "$relationships.person",
    count: { $sum: 1 }
  } },
  { $sort: { count: -1 } }
] )
```

| 对比 | 例子三（IPO 年） | 例子四（relationships） |
| --- | --- | --- |
| `_id` 的字段路径 | `"$ipo.pub_year"` | `"$relationships.person"` |
| 路径解析结果 | **标量值**（一个年份数字） | **文档**（含 `first_name`、`last_name`、`permalink` 三个字段） |
| 结论 | group stage 支持按标量分组 | **group stage 同样支持按文档值分组** |

> [!abstract] 7.9 小结（p217）
> 到这里我们看了 4 种构造 group stage `_id` 的方式：单字段标签文档、多字段文档、内嵌文档字段路径、**文档值本身**。
> **总原则：确保输出里 `_id` 值的语义是清晰的（make sure that in our output, the semantics of our `_id` value are clear）。**

#### 7.10 Group Versus Project（p217）

**本节目的：为了讲完 group aggregation stage，再看几个在 project stage 里「用不了」的累加器，从而促使你更深入地思考——面对不同的 accumulator，什么时候该用 project、什么时候该用 group。**

**例子一：用 `$push` 构造「已排序」的融资轮次数组（p217）**

```javascript
db.companies.aggregate([
  { $match: { funding_rounds: { $ne: [ ] } } },
  { $unwind: "$funding_rounds" },
  { $sort: { "funding_rounds.funded_year": 1,
    "funding_rounds.funded_month": 1,
    "funding_rounds.funded_day": 1 } },
  { $group: {
    _id: { company: "$name" },
    funding: {
      $push: {
        amount: "$funding_rounds.raised_amount",
        year: "$funding_rounds.funded_year"
      } }
  } },
] ).pretty()
```

逐步拆解：

| 步骤 | stage | 作用 |
| --- | --- | --- |
| 1 | `$match: { funding_rounds: { $ne: [ ] } }` | 过滤掉 `funding_rounds` 数组为空的公司 |
| 2 | `$unwind: "$funding_rounds"` | 拆开数组 —— 每家公司的每一轮融资变成**一个独立文档** |
| 3 | `$sort`（year → month → day，全升序） | **全局**对所有融资轮次按时间排序；因为已在第 5 章学过，这种排序可以用**复合索引**支撑 |
| 4 | `$group` + `$push` | 按公司名分组，把各轮融资**按已排序顺序**推入数组 |

输出形如：

```javascript
{
  "_id" : {
    "company" : "Green Apple Media"
  },
  "funding" : [
    { "amount" : 30000000,  "year" : 2013 },
    { "amount" : 100000000, "year" : 2013 },
    { "amount" : 2000000,   "year" : 2013 }
  ]
}
```

> [!warning] 「排序 → 分组」的顺序是这段管道的命门（p218）
> 因为 `$sort` 在 `$group` **之前**且是**全局排序**，所以进入 group 时融资轮次已按时间先后排列；
> `$push` 是往数组**尾部**追加，于是天然保证每家公司的融资额数组是**按时间顺序**的。
> **如果先 `$group` 再 `$sort`，这个保证就不成立。**

> [!note] `$push` 只能在 group stage 用（p218）
> **`$push` expressions only work in group stages。**
> 原因：group stage 的设计目的就是「接收一个文档输入流，逐个处理并**跨文档累加**值」；
> 而 project stage 是**逐文档独立处理**输入流中的每个文档，没有跨文档累加的能力。

> [!info] 建议复习原书图表：第 218 页 - 图 7-6（`$push` 累加数组）
> 核心结论：`$push` 在 group stage 中把流经的每个文档的表达式结果追加到同一个数组尾部；排序必须在 group 之前完成，才能产出有序数组。

**例子二：`$first` / `$last` / `$sum` 组合（p218）**

这条管道比上一条更长，但完全建立在它之上：

```javascript
db.companies.aggregate([
  { $match: { funding_rounds: { $exists: true, $ne: [ ] } } },
  { $unwind: "$funding_rounds" },
  { $sort: { "funding_rounds.funded_year": 1,
    "funding_rounds.funded_month": 1,
    "funding_rounds.funded_day": 1 } },
  { $group: {
    _id: { company: "$name" },
    first_round: { $first: "$funding_rounds" },
    last_round: { $last: "$funding_rounds" },
    num_rounds: { $sum: 1 },
    total_raised: { $sum: "$funding_rounds.raised_amount" }
  } },
  { $project: {
    _id: 0,
    company: "$_id.company",
    first_round: {
      amount: "$first_round.raised_amount",
      article: "$first_round.source_url",
      year: "$first_round.funded_year"
    },
    last_round: {
      amount: "$last_round.raised_amount",
      article: "$last_round.source_url",
      year: "$last_round.funded_year"
    },
    num_rounds: 1,
    total_raised: 1,
  } },
  { $sort: { total_raised: -1 } }
] ).pretty()
```

四个累加器逐个说明：

| 累加器 | 含义 | 本例中的值 |
| --- | --- | --- |
| `$first` | **保存**流经该 stage 输入流的**第一个**值 | 最早的那一轮融资（`first_round`） |
| `$last` | 一路跟踪流经 group stage 的值，**只保留最后一个** | 最晚的那一轮融资（`last_round`） |
| `$sum: 1` | 表达式直接给常量 `1`，作用就是**数文档个数** | `num_rounds`（融资轮数） |
| `$sum: "$字段路径"` | 对字段值求和 | `total_raised`（累计融资额） |

> [!warning] `$first` / `$last` 同样不能用在 project stage（p219）
> 原因与 `$push` 完全相同：**project stage 不是为「基于多个流过的文档累加值」而设计的，它是为「逐个重塑单个文档」而设计的。**
> 能放在 `$project` 里的 accumulator 只有那些**单文档内**就能算完的（如 `$sum` 作用于一个数组字段、`$max`/`$min`/`$avg` 作用于数组），参见 **聚合框架** 7.7.1 节。

> [!tip] `$project` 在这里只做「美化输出」（p219）
> 这段 `$project` 看起来复杂，其实只干了一件事：把整份 `funding_rounds` 文档裁剪成 **只保留 `amount` / `article` / `year` 三个精华字段**的摘要子文档，并把 `num_rounds`、`total_raised` 原样透传。
> **注意它维持了良好的语义：每个值都有清晰的标签。**

输出形如（p220）：

```javascript
{
  "first_round" : {
    "amount" : 7500000,
    "article" : "http://www.teslamotors.com/display_data/pressguild.swf",
    "year" : 2004
  },
  "last_round" : {
    "amount" : 10000000,
    "article" : "http://www.bizjournals.com/sanfrancisco/news/2012/10/10/
                 tesla-motors-to-get-10-million-from.html",
    "year" : 2012
  },
  "num_rounds" : 11,
  "total_raised" : 823000000,
  "company" : "Tesla Motors"
}
```

> [!note] 原文笔误标注（p218 / p219）
> - p218：*"...the the funding amounts for each company are sorted..."* —— 原文多了一个 `the`。
> - 上面 Tesla 输出里的 `article` URL 在原书中因排版换行被折断，此处按原文换行保留。

**原文原句收尾（p220）：** *"And with that, we've concluded an overview of the group stage."*

#### Writing Aggregation Pipeline Results to a Collection（p220）

> [!note] 编号说明
> 原书目录与本页均**未给这一小节编号**（它紧跟 7.10 之后，是第 7 章的无编号收尾小节）。这里照原书样式保留为不带编号的 `####` 标题。

**有两个专门的 stage 可以把聚合管道的结果写入集合：`$out` 和 `$merge`。**

| 规则 | 说明 |
| --- | --- |
| 二选一 | 一条管道里**只能用其中一个** |
| 位置 | **必须是管道的最后一个 stage** |
| 首选 | **`$merge`**（MongoDB **4.2** 引入），只要版本可用就优先用它 |

**`$out` 的局限 vs `$merge` 的能力：**

| 能力 | `$out` | `$merge` |
| --- | --- | --- |
| 目标库 | **只能写同一个数据库** | 可写**任意**数据库和集合 |
| 目标集合已存在 | **整体覆盖**（overwrite） | 可选择处理方式，见下 |
| 分片集合 | **不能写** | 可写分片或未分片集合 |
| 引入版本 | 早期版本即有 | **MongoDB 4.2** |

**`$merge` 遇到已存在文档时的 5 种处理方式：**

1. **insert** —— 插入新文档
2. **merge** —— 与已有文档合并
3. **fail** —— 让整个操作失败
4. **keep existing** —— 保留已有文档不动
5. **custom update** —— 用自定义的 update 处理所有文档

> [!abstract] `$merge` 真正的杀手锏（p220）
> **`$merge` 可以创建 on-demand materialized views（按需物化视图）** —— 输出集合的内容会在**每次运行管道时增量更新**。
> 这正是 **聚合框架** 与「预计算报表 / 缓存集合」结合的关键点。

> [!question] 第 7 章自测
> 1. `$match` → `$unwind` → `$sort` → `$group` 这条顺序为什么能产出**有序**的 `$push` 数组？
> 2. `$push`、`$first`、`$last`、`$sum: 1` 分别累加出什么？哪些不能放进 `$project`？
> 3. group stage 的 `_id` 可以是标量、多字段文档、内嵌文档字段路径、还是文档值？为什么要打标签？
> 4. `$out` 与 `$merge` 在「跨库」「已存在集合」「分片」三点上的差异是什么？`$merge` 从哪个版本开始有？

### 第 8 章 Transactions（p221）

> [!tip] 本章定位
> [[事务]]是 [[MongoDB]] 中最「重」的一致性工具。本章回答三件事：**什么是事务**、**ACID 到底指什么**、**在应用里怎么用事务**（含 core API 与 callback API 两套写法），以及如何针对你的应用**调参**。
> **本章主线：事务很强，但要省着用 —— 优先靠 **文档模型** 的设计（schema design patterns）避免事务。**

**事务（transaction）是数据库中的逻辑处理分组，每个分组/事务可以包含一个或多个操作，例如跨多个文档的读和/或写。MongoDB 支持跨多个操作、集合、数据库、文档和分片的 ACID 合规事务。**

本章覆盖：

- **什么是事务**（What a transaction is）
- **如何使用事务**（How to use transactions）
- **针对应用调优事务限制**（Tuning transaction limits for your application）

#### 8.1 Introduction to Transactions（p221）

**事务是数据库中的一个逻辑处理单元，包含一个或多个数据库操作（可以是读操作，也可以是写操作）。**

| 要点 | 说明 |
| --- | --- |
| 何时需要 | 应用需要把**对多个文档（位于一个或多个集合）的读写**作为同一个逻辑处理单元 |
| 关键性质 | **事务永远不会部分完成 —— 要么成功，要么失败**（it either succeeds or fails） |
| 与 **文档模型** 的关系 | MongoDB 的单文档写入本身是原子的；事务是为了**跨文档/跨集合/跨库/跨分片**才引入的 |

> [!warning] 使用事务的前置条件（p221）
> - MongoDB 部署必须是 **4.2 或更高版本**
> - MongoDB **驱动**也必须更新到适配 4.2 或更高版本
> - MongoDB 官方提供 **Driver Compatibility Reference** 页面用于核对驱动版本兼容性
>
> 也就是说：**服务端升级了但驱动没升级，事务照样用不了。**

#### 8.2 A Definition of ACID（p222）

**ACID 是一组公认的属性，一个事务必须满足它们才算是「真正的」事务。ACID 是 Atomicity（原子性）、Consistency（一致性）、Isolation（隔离性）、Durability（持久性）的首字母缩写。**

**ACID 事务保证你的数据以及数据库状态的有效性，即使发生掉电或其他错误。**

| 字母 | 属性 | 原文定义要点 |
| --- | --- | --- |
| **A** | **Atomicity** 原子性 | 事务内的所有操作**要么全部生效，要么一个都不生效**；事务永不被部分应用 —— 要么 commit 要么 abort |
| **C** | **Consistency** 一致性 | 若事务成功，数据库会从**一个一致状态转移到下一个一致状态** |
| **I** | **Isolation** 隔离性 | 允许多个事务**同时**在库中运行；保证一个事务**不会看到任何其他事务的部分结果**，因此多个并行事务的结果与**串行执行**这些事务的结果相同 |
| **D** | **Durability** 持久性 | 事务一旦提交，即使发生系统故障，所有数据**也会持久保留** |

- **当一个数据库确保满足以上全部属性、且只处理成功的事务时，就称它是 ACID-compliant 的。**
- **在事务完成前发生故障的情况下，ACID 合规保证不会有任何数据被更改。**

> [!note] MongoDB 的特殊之处（p222）
> MongoDB 是**分布式数据库**，其 ACID 合规事务**跨 **副本集** 和/或跨 分片**。网络层额外增加了一层复杂度。
> MongoDB 工程团队发布了若干 **chalk and talk 视频**，讲解他们如何实现支撑 ACID 事务所必需的特性。

#### 8.3 How to Use Transactions（p222）

**MongoDB 提供两套使用事务的 API：**

| API | 特点 |
| --- | --- |
| **core API** | 语法类似关系型数据库（`start_transaction` / `commit_transaction`） |
| **callback API** | **推荐**的使用事务的方式 |

**core API 不为大多数错误提供 retry 逻辑，开发者必须自己编写：操作逻辑、事务 commit 函数、以及所需的全部 retry 与错误处理逻辑。**

**callback API 提供单个函数，相比 core API 封装了大量功能，包括：**

1. **启动**一个与指定 logical session 关联的事务
2. **执行**作为 callback 传入的函数
3. **提交**事务（或在出错时 **abort**）
4. **内含处理 commit 错误的 retry 逻辑**

> [!tip] callback API 的定位（p223）
> **callback API 在 MongoDB 4.2 中引入**，目的是**简化事务的应用开发**，并**让为处理事务错误而添加应用级 retry 逻辑变得更容易**。

> [!abstract] 两套 API 的共同点：logical session（p223）
> **两个 API 都由开发者负责启动事务将使用的 logical session，并且都要求事务中的操作与某个特定 logical session 关联（即：把 session 传给每一个操作）。**
>
> **logical session 在 MongoDB 中跟踪整个部署上下文中操作的时间与顺序。**
> logical session（也叫 **server session**）是支撑 **retryable writes（可重试写入）** 与 **causal consistency（因果一致性）** 的底层框架的一部分 —— **这两个特性都是 MongoDB 3.6 版本加入的，属于支撑事务所必需的基础**。
>
> - **causally consistent client session**：一组读写操作，其顺序反映了它们之间的因果关系
> - **client session** 由应用启动，用于与 **server session** 交互

> [!info] 延伸阅读（p223）
> 2019 年，MongoDB 的六位资深工程师在 **SIGMOD 2019** 会议上发表了论文
> *"Implementation of Cluster-wide Logical Clock and Causal Consistency in MongoDB"*。
> 该论文更深入地从技术层面解释了 logical session 与因果一致性的机制，记录了一个**多团队、多年**的工程项目的成果，涉及：改动存储层、新增复制共识协议、修改分片架构、重构分片集群元数据、以及加入**全局逻辑时钟**。
> **这些改动是数据库在加入 ACID 合规事务之前必需的地基。**
> （作者：Misha Tyulenev、Andy Schwerin、Asya Kamsky、Randolph Tan、Alyson Cabral、Jack Mulrow）

> [!info] 建议复习原书表格：第 224 页 - 表 8-1（Core API versus Callback API）

| 维度 | Core API | Callback API |
| --- | --- | --- |
| 事务开始/提交 | **需要显式调用** start transaction 与 commit transaction | 一个函数搞定：启动事务 → 执行指定操作 → 提交（出错则 abort） |
| 错误处理 | **不含** `TransientTransactionError` 与 `UnknownTransactionCommitResult` 的处理逻辑；提供**自定义**错误处理的灵活性 | **自动内含**对 `TransientTransactionError` 与 `UnknownTransactionCommitResult` 的处理逻辑 |
| logical session | 必须显式传给 API | 必须显式传给 API（**两者相同**） |

> [!abstract] 为什么推荐 callback API（p223）
> **应用中所需的复杂度与额外编码量，是推荐 callback API 而非 core API 的主要原因。**

**本节贯穿示例（p224）：一个电商下单事务。** 下单的同时把对应商品从可用库存中扣掉，**在一个事务里涉及两个不同集合的两个文档**：

```python
orders.insert_one({"sku": "abc123", "qty": 100}, session=session)
inventory.update_one({"sku": "abc123", "qty": {"$gte": 100}},
                     {"$inc": {"qty": -100}}, session=session)
```

##### 8.3.1 core API 的 Python 写法（p224）

**Step 0（前置）：先把集合建出来 —— 事务中的 CRUD 操作必须作用于已存在的集合。**

```python
# Define the uriString using the DNS Seedlist Connection Format
# for the connection
uri = 'mongodb+srv://server.example.com/'
client = MongoClient(uriString)
my_wc_majority = WriteConcern('majority', wtimeout=1000)
# Prerequisite / Step 0: Create collections, if they don't already exist.
# CRUD operations in transactions must be on existing collections.
client.get_database( "webshop",
                     write_concern=my_wc_majority).orders.insert_one({"sku":
                     "abc123", "qty":0})
client.get_database( "webshop",
                     write_concern=my_wc_majority).inventory.insert_one(
                     {"sku": "abc123", "qty": 1000})
```

> [!warning] 原文笔误标注（p224）
> 第 1 行定义的是 `uri = 'mongodb+srv://server.example.com/'`，但第 3 行却写成 `client = MongoClient(uriString)` —— **变量名不一致（原书笔误）**。正确应统一为 `uriString`（callback API 那段代码里用的就是 `uriString`）。

**Step 1：定义事务内的操作及其顺序（p225）**

```python
# Step 1: Define the operations and their sequence within the transaction
def update_orders_and_inventory(my_session):
    orders = session.client.webshop.orders
    inventory = session.client.webshop.inventory
    with session.start_transaction(
            read_concern=ReadConcern("snapshot"),
            write_concern=WriteConcern(w="majority"),
            read_preference=ReadPreference.PRIMARY):
        orders.insert_one({"sku": "abc123", "qty": 100}, session=my_session)
        inventory.update_one({"sku": "abc123", "qty": {"$gte": 100}},
                             {"$inc": {"qty": -100}}, session=my_session)
        commit_with_retry(my_session)
```

> [!note] 原文笔误标注（p225）
> Step 1 的代码里，第 2、3 行取集合用的是全局 `session.client`，而事务体里用的是参数 `my_session`，`with session.start_transaction(...)` 也用的是 `session` —— **原书这段示例代码的变量名前后不一致**，实际使用时必须统一为同一个 session 对象。

**Step 2：带 retry 逻辑地尝试运行并提交事务**

```python
# Step 2: Attempt to run and commit transaction with retry logic
def commit_with_retry(session):
    while True:
        try:
            # Commit uses write concern set at transaction start.
            session.commit_transaction()
            print("Transaction committed.")
            break
        except (ConnectionFailure, OperationFailure) as exc:
            # Can retry commit
            if exc.has_error_label("UnknownTransactionCommitResult"):
                print("UnknownTransactionCommitResult, retrying "
                      "commit operation ...")
                continue
            else:
                print("Error during commit ...")
                raise
```

**Step 3：带 retry 逻辑地尝试运行事务函数 `txn_func`**

```python
# Step 3: Attempt with retry logic to run the transaction function txn_func
def run_transaction_with_retry(txn_func, session):
    while True:
        try:
            txn_func(session)  # performs transaction
            break
        except (ConnectionFailure, OperationFailure) as exc:
            # If transient error, retry the whole transaction
            if exc.has_error_label("TransientTransactionError"):
                print("TransientTransactionError, retrying transaction ...")
                continue
            else:
                raise
```

**Step 4 / Step 5：启动 session 并调用（p225-226）**

```python
# Step 4: Start a session.
with client.start_session() as my_session:
# Step 5: Call the function 'run_transaction_with_retry' passing it the function
# to call 'update_orders_and_inventory' and the session 'my_session' to associate
# with this transaction.
    try:
        run_transaction_with_retry(update_orders_and_inventory, my_session)
    except Exception as exc:
        # Do something with error. The error handling code is not
        # implemented for you with the Core API.
        raise
```

> [!abstract] core API 的 retry 双循环（务必记住）
> | 错误标签 | 该重试什么 | 代码位置 |
> | --- | --- | --- |
> | **`UnknownTransactionCommitResult`** | 只重试 **commit** 这一步 | Step 2 `commit_with_retry`，`continue` 后重新 `commit_transaction()` |
> | **`TransientTransactionError`** | 重试**整个事务**（从头再跑一遍 callback） | Step 3 `run_transaction_with_retry`，`continue` 后重新 `txn_func(session)` |
>
> **这两段 while-True 循环就是 core API 相对 callback API 的全部额外负担。**

##### 8.3.2 callback API 的 Python 写法（p226）

**同一个下单事务，用 callback API 只需 3 步：**

```python
# Define the uriString using the DNS Seedlist Connection Format
# for the connection
uriString = 'mongodb+srv://server.example.com/'
client = MongoClient(uriString)
my_wc_majority = WriteConcern('majority', wtimeout=1000)
# Prerequisite / Step 0: Create collections, if they don't already exist.
# CRUD operations in transactions must be on existing collections.
client.get_database( "webshop",
                     write_concern=my_wc_majority).orders.insert_one({"sku":
                     "abc123", "qty":0})
client.get_database( "webshop",
                     write_concern=my_wc_majority).inventory.insert_one(
                     {"sku": "abc123", "qty": 1000})
# Step 1: Define the callback that specifies the sequence of operations to
# perform inside the transactions.
def callback(my_session):
    orders = my_session.client.webshop.orders
    inventory = my_session.client.webshop.inventory
    # Important:: You must pass the session variable 'my_session' to
    # the operations.
    orders.insert_one({"sku": "abc123", "qty": 100}, session=my_session)
    inventory.update_one({"sku": "abc123", "qty": {"$gte": 100}},
                         {"$inc": {"qty": -100}}, session=my_session)
#. Step 2: Start a client session.
with client.start_session() as session:
# Step 3: Use with_transaction to start a transaction, execute the callback,
# and commit (or abort on error).
    session.with_transaction(callback,
                             read_concern=ReadConcern('local'),
                             write_concern=my_write_concern_majority,
                             read_preference=ReadPreference.PRIMARY)
}
```

> [!warning] 原文笔误标注（p226，共 3 处）
> 1. `#. Step 2:` —— 注释里的句号写成了 `#.`，应为 `# Step 2:`。
> 2. `write_concern=my_write_concern_majority` —— 变量名与上文定义的 `my_wc_majority` **不一致**（原书笔误）。
> 3. 代码块末尾多出一个孤立的 `}` —— 这是 **Python** 代码，不应有大括号结尾，疑为原书从其他语言示例残留的排版错误。

| 对比 | core API（8.3.1） | callback API（8.3.2） |
| --- | --- | --- |
| 步骤数 | **5 步**（Step 0–5），含两个手写 while-True retry 函数 | **3 步**（Step 0–3） |
| retry 逻辑 | 手写 `commit_with_retry` + `run_transaction_with_retry` | **由 `with_transaction` 内含** |
| 启动事务 | `session.start_transaction(...)` 显式调用 | `session.with_transaction(callback, ...)` |
| 提交 | `session.commit_transaction()` 显式调用 | 自动 commit，出错自动 abort |
| read concern 示例值 | `ReadConcern("snapshot")` | `ReadConcern('local')` |

> [!warning] 事务里不能做什么（p227，原文重点框）
> **在 MongoDB 的多文档事务中，你只能对已存在的集合或数据库执行读/写（CRUD）操作。**
> 如示例所示：**若想往某个集合里插入数据参与事务，必须先在事务之外把这个集合创建出来。**
> 事务中**不允许**执行 create、drop 或 index 操作。

#### 8.4 Tuning Transaction Limits for Your Application（p227）

**有几个参数在使用事务时非常重要，调整它们可以确保你的应用对事务的利用达到最优。**

#### 8.5 Timing and Oplog Size Limits（p227）

**MongoDB 事务的限制分两大类：**

1. **时间限制** —— 事务能跑多久、等多久锁、所有事务的总运行时长上限
2. **oplog 条目与单条目大小限制**

##### 8.5.1 Time limits（p227）

| 限制 | 默认值 | 控制参数 | 说明 |
| --- | --- | --- | --- |
| **事务最长运行时间** | **1 分钟或更短** | `transactionLifetimeLimitSeconds`（**mongod 实例级**） | 超时后事务被视为 **expired**，由**周期性运行的 cleanup 进程**中止。分片集群下**必须在所有 shard 副本集成员上设置** |
| **cleanup 进程周期** | 每 **60 秒** 或 `transactionLifetimeLimitSeconds/2`，**取两者较小值** | —— | —— |
| **等待获取锁的最长时间** | **5 ms** | `maxTransactionLockRequestTimeoutMillis` | 超时取不到锁则事务 **abort** |

**关于 `maxTransactionLockRequestTimeoutMillis` 的取值：**

| 取值 | 含义 |
| --- | --- |
| `0` | 若**无法立即**获取所需的全部锁，事务直接 abort |
| `-1` | 使用**操作级**超时，即由 `maxTimeMS` 指定 |
| `> 0` | 配置事务尝试获取所需锁的等待时长（按原书文字为「that time in seconds」） |

> [!tip] 显式设置事务时间限制的正确姿势（p227）
> **推荐在 `commitTransaction` 上指定 `maxTimeMS`。**
> 若未设置 `maxTimeMS`，则使用 `transactionLifetimeLimitSeconds`；
> 若设置了但**超过了** `transactionLifetimeLimitSeconds`，**仍以 `transactionLifetimeLimitSeconds` 为准**。
> 即：**`maxTimeMS` 只能把上限往小收紧，不能往上放宽。**

##### 8.5.2 Oplog size limits（p228）

- **MongoDB 会为事务中的写操作创建所需数量的 oplog 条目。**
- **但每个 oplog 条目都必须落在 BSON 文档大小限制 `16MB` 之内。**

> [!question] 第 8 章自测
> 1. ACID 四个字母各自的定义是什么？哪一条保证「并行事务的结果 = 串行执行的结果」？
> 2. core API 与 callback API 在三件事（start/commit、两类错误的 retry、session 传递）上的差异？
> 3. `UnknownTransactionCommitResult` 与 `TransientTransactionError` 分别该重试什么？
> 4. 事务里能不能建集合、删集合、建索引？为什么？
> 5. 事务默认最长运行多久？等锁默认多久？`maxTimeMS` 能否超过 `transactionLifetimeLimitSeconds`？

### 第 9 章 Application Design（p229）

> [!tip] 本章定位
> 本章讲**如何设计应用才能高效地配合 [[MongoDB]] 工作**，是 **文档模型** 设计的核心章节，也是全书最「经验性」的一章。
> 覆盖：**schema 设计考虑因素 / schema 设计模式 / 规范化 vs 反规范化 / 数据表示实例 / 基数（cardinality）/ 社交关系 / 数据操作优化 / 删除旧数据 / 规划库与集合 / 一致性管理 / schema 迁移 / schema 管理 / 何时不该用 MongoDB**。

**本章讨论：**

- Schema design considerations（schema 设计考虑因素）
- **Trade-offs when deciding whether to embed data or to reference it**（嵌入还是引用的取舍）
- Tips for optimization（优化技巧）
- Consistency considerations（一致性考量）
- How to migrate schemas（如何迁移 schema）
- How to manage schemas（如何管理 schema）
- When MongoDB isn't a good choice of data store（何时 MongoDB 不是好的存储选择）

#### 9.1 Schema Design Considerations（p229）

> [!abstract] 与关系型建模的根本差异
> **数据表示的关键一环是 schema 设计，也就是数据在你的文档中是如何表示的。**
> 最好的做法是**按你的应用希望看到的样子来表示数据**。
> 因此，**与关系型数据库不同，你在建模 schema 之前，必须先理解你的查询和数据访问模式。**
> （关系库：先建规范化模型再写查询；MongoDB：**先有访问模式，再有 schema**。）

设计 schema 时需要考虑的关键方面：

##### Constraints（p229）

**你需要理解任何数据库或硬件层面的限制，也需要考虑若干 MongoDB 特有的方面：**

| MongoDB 特有约束 | 含义 |
| --- | --- |
| **单文档最大 16 MB** | maximum document size of 16 MB |
| **整文档读写** | full documents get read and written from disk —— 不能只读/只写文档的一部分 |
| **更新重写整个文档** | 一次 update 会重写整个文档 |
| **原子性在文档级别** | atomic updates are at the document level（跨文档原子性要靠 [[事务]]，见第 8 章） |

##### Access patterns of your queries and of your writes（p230）

**你需要识别并量化你的应用以及更广泛系统的工作负载（workload），它涵盖读和写两部分。**

1. **先摸清**查询在什么时候运行、运行多频繁 → 识别出**最常见的查询**
2. **这些最常见的查询，就是你要设计 schema 去支撑的查询**
3. 识别出它们之后，应尽量**减少查询次数**，并在设计中保证**会被一起查询的数据存放在同一个文档里**
4. **这些查询用不到的数据应放进另一个集合；不常使用的数据也应移到另一个集合**
5. **值得考虑把「动态数据（读/写）」与「静态数据（多为读）」分开**

> [!tip] 一句话总结（p230）
> **最好的性能结果，来自把 schema 设计优先服务于你最频繁的查询。**

##### Relation types（p230）

**你应从应用需求出发考虑哪些数据是相关的，以及文档之间的关系。然后确定嵌入或引用数据/文档的最佳方式。**

你需要想清楚：

- **如何在不执行额外查询的前提下引用文档**
- **当某个关系发生变化时，有多少文档需要更新**
- **数据结构是否易于查询**，例如嵌套数组（数组套数组）可以支持建模某些关系

##### Cardinality（p230）

**一旦确定了文档与数据之间的关联方式，就应考虑这些关系（relationships）的基数（cardinality）。**

具体要问：**它是 one-to-one、one-to-many、many-to-many、one-to-millions，还是 many-to-billions？**

**确定关系的基数非常重要，这能确保你在 MongoDB schema 中用最好的格式来建模它们。**

还应考虑：

- **many / millions 那一侧的对象，是被单独访问，还是只在父对象的上下文中被访问**
- **该数据字段的更新与读取之比（ratio of updates to reads）**

> [!note] 这些问题的答案决定了什么
> 它们帮助你判断：**应该嵌入文档还是引用文档，以及是否应该跨文档做反规范化（denormalizing data across documents）。**
> （注意：这里出现的 "Cardinality" 是 9.1 内部的第 4 个关键考虑因素；**第 9.5 节还有一个同名的编号小节 9.5 Cardinality（p238）**，两者内容互补，复习时别混淆。）

#### 9.2 Schema Design Patterns（p230）

> [!abstract] 为什么要有「模式」
> **Schema 设计在 MongoDB 中很重要，因为它直接影响应用性能。**
> schema 设计中许多常见问题可以通过**已知的模式（patterns）或称「building blocks（构建块）」**来解决。
> **最佳实践是：把一个或多个模式组合起来使用。**

> [!note] 原文笔误标注（p231）
> 原文小标题写作 **"Scheme design patterns"**，应为 **"Schema design patterns"**（原文拼错）。

**速查表（11 个模式）：**

| 模式 | 适用场景 | 核心做法 |
| --- | --- | --- |
| **Polymorphic** | 集合内所有文档结构**相似但不完全相同** | 识别支撑通用查询的公共字段；用特定字段/子文档区分差异，在应用里用不同代码路径或类/子类管理 |
| **Attribute** | 文档中有**一组共享特征的子集字段**需要排序/查询；或要排序的字段**只存在于部分文档中**；或两者兼具 | 把数据重塑为 **key/value 对数组**，并对数组元素建索引；可加 qualifier 作为额外字段 → **索引更少、查询更简单** |
| **Bucket** | **时间序列数据**（按时间流式采集） | 把数据「分桶」进一组文档，每个文档持有一段时间范围的数据（如一小时一桶），文档带 start/end 时间；**远比「每个时间点一个文档」高效** |
| **Outlier** | 少数文档的查询**偏离应用的正常模式**（ popularity 是因素：社交网络大 V、图书销量、影评等） | 用**标志位**标记 outlier，把溢出数据存进一个或多个通过 `_id` 回指首文档的文档；应用代码据此发起额外查询 |
| **Computed** | 数据需要**频繁计算**；或访问模式是**读密集型** | 计算放到**后台**做，定期更新主文档 → 得到「有效的近似值」而**不必每次查询都重算**；在高读写比下显著**降低 CPU 压力** |
| **Subset** | **工作集超过机器可用 RAM**（大文档里塞了大量应用用不到的信息） | 把**常用数据**与**不常用数据**拆进**两个集合**（如电商只把最近 10 条评论放主集合） |
| **Extended Reference** | 有**许多不同逻辑实体**，各有自己的集合，但某个功能需要把它们**聚合**起来（如 orders / customers / inventory） | 识别**高频访问字段**并**复制**进主文档（如订单里冗余客户姓名与地址）；**用数据冗余换取查询次数下降** |
| **Approximation** | 需要**资源昂贵**（时间/内存/CPU）的计算，但**不要求绝对精确** | 如点赞数/浏览量计数器：**每 100 次或更多次浏览才更新一次** → 大幅减少写入 |
| **Tree** | 大量查询 + 数据**主要是层级结构** | 把层级存进同一文档的数组：一个字段存**完整层级**，一个字段存**直接类目**；完整层级字段可用 **multikey 索引** |
| **Preallocation** | 主要用于 **MMAP 存储引擎**，但仍有用途 | 先创建**初始的空结构**待日后填充（如预订系统的「资源 × 天数」二维结构） |
| **Document Versioning** | 需要**保留文档的旧版本** | 主集合每个文档加一个**版本字段**，另加一个集合存放所有历史版本 |

> [!note] Preallocation 模式的历史背景
> 原文明确说它 *"was primarily used with the MMAP storage engine"*。MMAPv1 在 MongoDB 3.2 后已不是默认引擎，**WiredTiger** 成为默认后该模式不再是性能刚需，但在**固定二维结构**（如预订表）场景仍有价值。

> [!warning] Document Versioning 模式的三个前提假设（p233）
> 1. **每个文档的修订版本数量有限**
> 2. **需要版本化的文档数量不大**
> 3. **查询主要针对每个文档的当前版本**
>
> 这三条假设不成立时，需要改造该模式或换用别的 schema 设计模式。

> [!info] 延伸学习资源（p233）
> - **MongoDB University 免费课程：M320 Data Modeling**
> - 官方博客系列：**"Building with Patterns"**

#### 9.3 Normalization Versus Denormalization（p233）

**表示数据的方式有很多，其中一个最重要的问题是：数据该「规范化」到什么程度。**

| 概念 | 定义 | 后果 |
| --- | --- | --- |
| **Normalization 规范化** | 把数据**拆分到多个集合**，集合之间用**引用**关联；每份数据只存在**一个**集合里（虽然多个文档可能引用它） | **改数据时只需更新一个文档**；但读取往往需要多次查询 |
| **Denormalization 反规范化** | 与规范化相反：**把所有数据嵌入单个文档**；不再有「唯一权威副本」，而是**许多文档各持一份拷贝** | **信息变更时要更新多个文档**；但**一次查询即可取到全部相关数据** |

> [!tip] 取舍口诀（p234）
> **规范化让写更快（normalizing makes writes faster），反规范化让读更快（denormalizing makes reads faster）。**
> 决策难点正在于此 —— 你必须判断哪种取舍对你的应用更合理。

> [!note] `$lookup` 是规范化的补偿手段（p233）
> **MongoDB **聚合框架** 通过 `$lookup` stage 提供 join 能力**：它执行**左外连接（left outer join）**，为「joined」集合中存在匹配文档的那些文档，新增一个数组字段，里面是源集合中匹配文档的详情。
> **这些被重塑后的文档随后可在下一个 stage 中继续处理。**

#### 9.4 Examples of Data Representations（p234）

**假设我们要存储「学生」和他们所上「课程」的信息。**

##### 方案 1：三集合 + join 表（p234）

一个 `students` 集合（每个学生一个文档）、一个 `classes` 集合（每门课一个文档），再加第三个集合 `studentClasses` 保存学生与课程的**引用**：

```javascript
> db.studentClasses.findOne({"studentId" : id})
{
    "_id" : ObjectId("512512c1d86041c7dca81915"),
    "studentId" : ObjectId("512512a5d86041c7dca81914"),
    "classes" : [
        ObjectId("512512ced86041c7dca81916"),
        ObjectId("512512dcd86041c7dca81917"),
        ObjectId("512512e6d86041c7dca81918"),
        ObjectId("512512f0d86041c7dca81919")
    ]
}
```

- **熟悉关系型数据库的人对这种 join 表不陌生**（只不过关系库通常一条文档放「一个学生 + 一门课」，而不是一列课程 `_id`）。
- **把课程放进数组更「MongoDB 化」一点，但你通常不会想这样存 —— 因为它需要大量查询才能拿到真正的信息。**

**代价：查「某学生上了哪些课」要跑 3 趟服务器** —— ① 查 `students` 找学生 → ② 查 `studentClasses` 拿课程 `_id` → ③ 查 `classes` 拿课程信息。

> [!warning] 什么时候才用方案 1（p234）
> **除非课程和学生都在不断变化、且读取不需要很快**，否则一般**不应**用这种结构。

##### 方案 2：把课程引用嵌入学生文档（p235）

**去掉一次解引用查询，把 class 引用嵌进学生文档：**

```javascript
{
    "_id" : ObjectId("512512a5d86041c7dca81914"),
    "name" : "John Doe",
    "classes" : [
        ObjectId("512512ced86041c7dca81916"),
        ObjectId("512512dcd86041c7dca81917"),
        ObjectId("512512e6d86041c7dca81918"),
        ObjectId("512512f0d86041c7dca81919")
    ]
}
```

- `"classes"` 字段保存 John Doe 所上课程的 `_id` 数组；要拿课程信息时，用这些 `_id` 去查 `classes` 集合，**只需 2 次查询**。
- **这是一种相当流行的数据组织方式**：适用于**不需要即时可访问、会变化但不频繁变化**的数据。

##### 方案 3：完全反规范化 —— 内嵌子文档（p235）

**若要进一步优化读，可以完全反规范化，把每门课作为内嵌文档存进 `"classes"` 字段：**

```javascript
{
    "_id" : ObjectId("512512a5d86041c7dca81914"),
    "name" : "John Doe",
    "classes" : [
        {
            "class" : "Trigonometry",
            "credits" : 3,
            "room" : "204"
        },
        {
            "class" : "Physics",
            "credits" : 3,
            "room" : "159"
        },
        {
            "class" : "Women in Literature",
            "credits" : 3,
            "room" : "14b"
        },
        {
            "class" : "AP European History",
            "credits" : 4,
            "room" : "321"
        }
    ]
}
```

| 优点 | 缺点 |
| --- | --- |
| **只需 1 次查询**即可拿到全部信息 | 占用更多空间 |
| | **更难保持同步** —— 例如若发现 Physics 应该是 4 学分而不是 3 学分，**每个上物理课的学生文档都要更新**（而不是只更新一份中心「Physics」文档） |

##### 方案 4：Extended Reference 混合模式（p236）

**还可以用前面提过的 Extended Reference 模式 —— 它是嵌入与引用的混合体：创建子文档数组，里面放常用信息，同时保留指向真实文档的引用以便获取更多信息：**

```javascript
{
    "_id" : ObjectId("512512a5d86041c7dca81914"),
    "name" : "John Doe",
    "classes" : [
        {
            "_id" : ObjectId("512512ced86041c7dca81916"),
            "class" : "Trigonometry"
        },
        {
            "_id" : ObjectId("512512dcd86041c7dca81917"),
            "class" : "Physics"
        },
        {
            "_id" : ObjectId("512512e6d86041c7dca81918"),
            "class" : "Women in Literature"
        },
        {
            "_id" : ObjectId("512512f0d86041c7dca81919"),
            "class" : "AP European History"
        }
    ]
}
```

- **这个方案的好处是：嵌入的信息量可以随需求变化而变化** —— 想在页面上多显示或少显示一些信息，就多嵌或少嵌一些。

##### 「变更频率 vs 读取频率」判据（p236）

- **若信息会被定期更新 → 规范化是好主意**
- **若变更不频繁 → 为了优化更新流程而牺牲应用每一次读取，收益甚微**

> [!example] 教科书式例子（p236）
> 典型的规范化用例是把 **user 与 address 存进不同集合**。
> **但人们的地址极少变动，所以一般不应该为了「万一有人搬家」而惩罚每一次读取。**
> **正确做法：把 address 嵌入 user 文档。**

> [!warning] 反规范化后必须解决「更新传播」问题（p236）
> 如果你决定用内嵌文档且需要更新它们，**应设置一个 cron job 来确保你所做的更新成功传播到每一个文档**。
> 例如：你发起一次 multi-update，但**服务器在全部文档更新完成前崩溃了** —— 你必须有一种办法**检测到这种情况并重试更新**。

> [!abstract] 幂等性：更新操作符的关键区别（p237）
> **`"$set"` 是幂等的（idempotent），但 `"$inc"` 不是。**
>
> | 性质 | 含义 | 网络出错时 |
> | --- | --- | --- |
> | **幂等**（如 `$set`） | 执行一次或多次，**结果相同** | **直接重试**该操作即可完成更新 |
> | **非幂等**（如 `$inc`） | 多次执行结果不同 | 必须**拆成两个各自幂等**的操作 |
>
> **`$inc` 变幂等的做法**：
> 1. 第一个操作写入一个**唯一的 pending token**
> 2. 第二个操作同时使用**唯一 key** 与**该唯一 pending token**
>
> 因为**每次单独的 `updateOne` 都是幂等的**，于是 `$inc` 整体就变成了幂等的。

##### 嵌入 vs 引用的进一步判据（p237）

- **你生成的信息越多，嵌入的就应该越少。**
- **若内嵌字段的内容或数量会无界增长，通常应该引用而不是嵌入。** 像**评论树（comment trees）或活动列表（activity lists）**这类东西，**应作为独立文档存储，而不要内嵌**。
- 也值得考虑用 **Subset 模式**（见 9.2 节）只把**最近若干条**（或其他某个子集）留在文档里。
- **最后，被包含的字段应当是文档数据的有机组成部分。** 如果某个字段在查询文档时**几乎总是被排除在结果之外**，那就是一个信号 —— **它可能属于另一个集合**。

> [!info] 建议复习原书表格：第 237 页 - 表 9-1（Comparison of embedding versus references）

| **Embedding（嵌入）更适合…** | **References（引用）更适合…** |
| --- | --- |
| Small subdocuments（小子文档） | Large subdocuments（大子文档） |
| Data that does not change regularly（不常变化的数据） | Volatile data（易变数据） |
| When eventual consistency is acceptable（最终一致性可接受） | When immediate consistency is necessary（需要即时一致性） |
| Documents that grow by a small amount（增长量小的文档） | Documents that grow by a large amount（增长量大的文档） |
| Data that you'll often need to perform a second query to fetch（常常需要二次查询去取的数据） | Data that you'll often exclude from the results（常常被排除在结果之外的数据） |
| Fast reads（快速读） | Fast writes（快速写） |

**以 `users` 集合为例，几个典型字段该不该嵌入（p237-238）：**

| 字段 | 结论 | 理由 |
| --- | --- | --- |
| **Account preferences 账户偏好** | **应嵌入** | 只与这个 user 文档相关，且大概率会和文档中其他用户信息一起被取出 |
| **Recent activity 最近活动** | **视情况** | 取决于它增长和变化的幅度；若是**固定大小**字段（比如最近 10 件事），嵌入或用 **Subset 模式**都有用 |
| **Friends 好友** | **一般不应嵌入**（至少不应全嵌） | 见 9.6 节 |
| **All of the content this user has produced 该用户产出的全部内容** | **不应嵌入** | 无界增长 |

#### 9.5 Cardinality（p238）

**基数（cardinality）是指一个集合对另一个集合拥有多少引用的指示。常见关系有 one-to-one、one-to-many、many-to-many。**

以博客应用为例：

| 关系 | 例子 |
| --- | --- |
| **one-to-one** | 每篇 post 有一个 title |
| **one-to-many** | 每个 author 有很多 posts |
| **many-to-many** | posts 有很多 tags，tags 也指向很多 posts |

> [!abstract] MongoDB 的关键细化：把 "many" 再拆成 "many" 与 "few"（p238）
> **在使用 MongoDB 时，把「many」再细分成「many」和「few」在概念上很有用。**
>
> | 关系 | 例子 |
> | --- | --- |
> | **one-to-few** | author 与 posts：每个作者只写**几篇**文章 |
> | **many-to-few** | blog posts 与 tags：博客文章**远多于**标签 |
> | **one-to-many** | blog posts 与 comments：每篇文章有**很多**评论 |
>
> **判断「few」还是「many」，能帮你决定该嵌入还是该引用。**
> 一般规律：**「few」关系更适合嵌入；「many」关系更适合引用。**

#### 9.6 Friends, Followers, and Other Inconveniences（p238）

> [!quote] 原文俏皮话
> **"Keep your friends close and your enemies embedded."**（亲近你的朋友，把你的敌人嵌进来 —— 化用《教父》名句）

**本节覆盖社交图（social graph）数据的考量。** 许多社交应用需要把人、内容、关注者、好友等连接起来。**如何在嵌入与引用之间平衡这种高度互联的信息很棘手**，但一般而言：**关注（following）、加好友（friending）、收藏（favoriting）都可以简化为一个发布/订阅（publication/subscription）系统 —— 一个用户订阅另一个用户的通知。**

**因此需要高效支持两个基本操作：**

1. **存储订阅者（storing subscribers）**
2. **把某事件通知给所有相关方（notifying all interested parties of an event）**

**人们通常用三种方式实现订阅：**

##### 方式 1：把「生产者」放进订阅者文档（p238）

```javascript
{
    "_id" : ObjectId("51250a5cd86041c7dca8190f"),
    "username" : "batman",
    "email" : "batman@waynetech.com"
    "following" : [
        ObjectId("51250a72d86041c7dca81910"),
        ObjectId("51250a7ed86041c7dca81936")
    ]
}
```

拿到用户文档后，可以这样查他可能感兴趣的所有已发布活动：

```javascript
db.activities.find({"user" : {"$in" :
      user["following"]}})
```

**但反过来，若你要找出「对一条新发布活动感兴趣的所有人」，就得跨所有用户去查 `following` 字段。**

> [!warning] 原文笔误标注（p238-239）
> 上面 `"email" : "batman@waynetech.com"` 后面**缺少逗号**（原书排版遗漏）；下面的 joker 文档同样缺少逗号。JSON 中这是语法错误。

##### 方式 2：把「关注者」追加到生产者文档（p239）

```javascript
{
    "_id" : ObjectId("51250a7ed86041c7dca81936"),
    "username" : "joker",
    "email" : "joker@mailinator.com"
    "followers" : [
        ObjectId("512510e8d86041c7dca81912"),
        ObjectId("51250a5cd86041c7dca8190f"),
        ObjectId("512510ffd86041c7dca81910")
    ]
}
```

- **好处：这个用户一有动作，所有需要通知的用户就在手边。**
- **坏处：现在要查「某用户关注了谁」，就得查询整个 users 集合**（与上一方案**正好相反的局限**）。

##### 方式 3：进一步规范化 —— 订阅关系单独成集合（p239）

> [!note] 两种方案的共同缺点
> 前两种方案都有额外缺点：**它们让你的 user 文档变得更大、更易变（volatile）。**
> 而 `"following"`（或 `"followers"`）字段**常常根本不需要被返回** —— 你有多频繁想要列出每一个关注者？
> **第三种方案通过进一步规范化、把订阅存进另一个集合来抵消这些缺点。**
> **规范化到这个程度通常是过度设计（overkill），但对于一个「极易变且常常不随文档其余部分一起返回」的字段会很有用。`"followers"` 就是这样一种适合这样规范化的字段。**

```javascript
{
    "_id" : ObjectId("51250a7ed86041c7dca81936"), // followee's "_id"
    "followers" : [
        ObjectId("512510e8d86041c7dca81912"),
        ObjectId("51250a5cd86041c7dca8190f"),
        ObjectId("512510ffd86041c7dca81910")
    ]
}
```

- **好处：让你的 user 文档保持苗条（svelte）**
- **代价：取 followers 需要额外一次查询**

##### Dealing with the Wil Wheaton effect（p240）

> [!abstract] 无论用哪种策略，嵌入都只适用于「数量有限」的子文档或引用
> **如果你有名人用户（celebrity users），他们可能撑爆（overflow）任何你用来存 followers 的文档。**
> **典型的补偿办法是用 9.2 节讲的 Outlier 模式，必要时加一个「续篇（continuation）」文档。**

```javascript
> db.users.find({"username" : "wil"})
{
    "_id" : ObjectId("51252871d86041c7dca8191a"),
    "username" : "wil",
    "email" : "wil@example.com",
    "tbc" : [
        ObjectId("512528ced86041c7dca8191e"),
        ObjectId("5126510dd86041c7dca81924")
    ]
    "followers" : [
        ObjectId("512528a0d86041c7dca8191b"),
        ObjectId("512528a2d86041c7dca8191c"),
        ObjectId("512528a3d86041c7dca8191d"),
        ...
    ]
}
{
    "_id" : ObjectId("512528ced86041c7dca8191e"),
    "followers" : [
        ObjectId("512528f1d86041c7dca8191f"),
        ObjectId("512528f6d86041c7dca81920"),
        ObjectId("512528f8d86041c7dca81921"),
        ...
    ]
}
{
    "_id" : ObjectId("5126510dd86041c7dca81924"),
    "followers" : [
        ObjectId("512673e1d86041c7dca81925"),
        ObjectId("512650efd86041c7dca81922"),
        ObjectId("512650fdd86041c7dca81923"),
        ...
    ]
}
```

**然后在应用里加逻辑，支持去取 `"tbc"`（to be continued）数组里的那些文档。**

> [!warning] 原文笔误标注（p240）
> 上例主文档里 `"tbc"` 数组结束后、`"followers"` 之前**同样缺少逗号**；且 `"tbc"` 数组右括号后也无逗号。原书示例代码的 JSON 标点有多处遗漏，此处照原文保留。

> [!question] 第 9 章（前半）自测
> 1. MongoDB 建模与关系库建模的**顺序差异**是什么？为什么先要有访问模式？
> 2. 11 个 schema design patterns 里，哪几个分别针对「时间序列」「大 V 溢出」「读密集型计算」「工作集超 RAM」？
> 3. 「嵌入 vs 引用」表 9-1 的 6 行判据分别是什么？
> 4. 为什么 `$set` 幂等而 `$inc` 不幂等？如何让 `$inc` 变幂等？
> 5. 「few」和「many」分别适合嵌入还是引用？Wil Wheaton effect 用什么模式化解？

#### 9.7 Optimizations for Data Manipulation（p241）

**要优化你的应用，首先必须通过评估其读写性能来确定瓶颈在哪里。**

| 优化目标 | 做法 |
| --- | --- |
| **优化读** | ① 拥有**正确的 索引**；② 让**尽可能多的信息在单个文档中返回** |
| **优化写** | ① **最小化索引数量**；② 让**更新尽可能高效** |

**「为快速写入优化」的 schema 与「为快速读取优化」的 schema 之间往往存在取舍**，所以你可能必须决定哪一个对你的应用更重要。

> [!tip] 权衡时不仅要看「读重要还是写重要」，还要看**比例**（p241）
> **如果写更重要，但你每写 1 次就要读 1000 次，那么你可能仍然应该先优化读。**

#### 9.8 Removing Old Data（p241）

**有些数据只在很短时间内重要：几周或几个月之后，它就只是在浪费存储空间。删除旧数据有三种流行选项：**

| 方案 | 机制 | 优点 | 缺点 |
| --- | --- | --- | --- |
| **① Capped collection** | 设一个较大的 size，让旧数据从尾部「掉出去（fall off）」 | **最简单** | 对可执行的操作**有若干限制**；**易受流量尖峰影响** —— 尖峰会**临时缩短**它能持有的时间跨度。详见 6.3 节 |
| **② TTL collection** | 用 TTL 索引到期删除 | 对「文档何时被删除」有**更细粒度**的控制；若跟得上负载，**大概是最容易实现的方案** | 对**极高写入量**的集合可能**不够快** —— 它通过**遍历 TTL 索引**来删文档，**方式与用户主动发起的 remove 相同**。详见 6.4 节 |
| **③ 按时间周期分集合 + drop** | 例如**每月一个集合**；月份一变，应用就开始用本月（空的）集合，并**在当前月和上一个月的集合里同时检索**；超过（比如）6 个月的集合直接 **drop** | **几乎能跟上任何流量** | **围绕它构建应用更复杂** —— 必须用**动态的集合（或数据库）名**，并且可能需要**查询多个数据库** |

#### 9.9 Planning Out Databases and Collections（p242）

**一旦草拟好文档长什么样，就必须决定把它们放进哪些集合或数据库。这通常是个相当直觉的过程，但有一些准则要记住。**

**通用准则：**

- **一般而言，schema 相似的文档应放在同一个集合里。**
- **MongoDB 通常不允许把来自多个集合的数据组合在一起**，所以**如果有文档需要被一起查询或一起聚合，它们就适合放进一个大的集合**。
  - 例如：你可能有一些「形状」差异很大的文档，但**如果你要对它们做聚合，它们就应该都住在同一个集合里**（或者，若它们分处不同集合/数据库，可以用 **`$merge`** stage）。

**对集合而言，要重点考虑的两大问题是：锁（locking）与存储（storage）。**

| 议题 | 说明 |
| --- | --- |
| **Locking** | **每个文档**上会有一把读/写锁 |
| **Storage** | **高写入负载**下可能需要**使用多个物理卷**来降低 I/O 瓶颈 |
| **`--directoryperdb`** | 启用后**每个数据库可以位于自己的目录**，从而**把不同数据库挂载到不同卷上** |

**因此，你可能希望一个数据库内的所有条目具有相似的「quality」—— 相似的访问模式或相似的流量级别。**

> [!example] 按重要性拆库的例子（p242）
> 假设一个应用有几个组件：
> - **logging 组件** —— 产生**海量**、**价值不高**的数据
> - **user collection** —— **高价值**，用户数据的安全很重要
> - **几个用户生成数据的集合** —— 同样高价值
> - **高流量的社交活动集合** —— **重要性较低**，但不像日志那样不重要；**几乎是一个 append-only 集合**（主要用于用户通知）
>
> **按重要性拆分，你可能最终得到三个数据库：`logs`、`activities`、`users`。**
>
> **这个策略的妙处在于：你可能会发现最高价值的数据恰恰也是你拥有最少的数据**（用户产生的数据量大概远不如日志）。
> **你可能买不起覆盖整个数据集的 SSD，但也许能给你的 users 配一块；或者对 users 用 RAID10，对 logs 和 activities 用 RAID0。**

> [!warning] 多数据库的限制（p242）
> **在 MongoDB 4.2 之前（以及 **聚合框架** 引入 `$merge` 操作符之前），使用多数据库存在若干限制。**
> `$merge` 允许你把一个数据库中的聚合结果**存到另一个数据库中的另一个集合里**。
> 另一点要注意：**`renameCollection` 命令在跨数据库复制集合时会更慢**，因为它必须把所有文档复制到新数据库。

#### 9.10 Managing Consistency（p243）

**你必须弄清楚你的应用的读需要多强的一致性。MongoDB 支持极多的一致性级别，从「总能读到自己的写入」到「读到陈旧程度未知的数据」。**

| 场景 | 需要的一致性 |
| --- | --- |
| 报表统计过去一年的活动 | 可能只需要「正确到最近几天」的数据 |
| 实时交易（real-time trading） | 可能需要**立即**读到最新的写入 |

> [!abstract] 底层机制：per-connection 请求队列（p243）
> **服务器为每个连接维护一个请求队列。客户端发送请求时，请求被放到该连接队列的末尾。该连接上的任何后续请求，都会在前一个入队操作处理完之后才发生。**
> **因此：单个连接拥有数据库的一致视图，并且总能读到自己的写入。**
>
> **注意这是「每连接」队列：**
> - 如果开**两个 shell**，就有**两个连接**。在其中一个 shell 里插入文档，**另一个 shell 里紧接着的查询可能返回不到**这条文档。
> - 但**在单个 shell 内，插入后再查询，文档一定会被返回**。
>
> **这种行为手工很难复现，但在繁忙的服务器上，交错的插入与查询很可能发生。**
> 开发者常这样踩坑：**在一个线程里插入数据，然后在另一个线程里检查是否插入成功** —— 有那么一两刻看起来数据没插入，然后它突然出现了。

> [!warning] 连接池放大了这个坑（p243）
> **使用 Ruby、Python 和 Java 驱动时尤其要记住这一点，因为三者都使用连接池（connection pooling）。**
> 为了效率，这些驱动会**打开多个连接（一个池）**并把请求分发到这些连接上。
> **不过它们都提供了机制来保证「一系列请求由单个连接处理」。**
> 各语言的连接池细节见 **MongoDB Drivers Connection Monitoring and Pooling specification**。

> [!note] 读 secondary 时的陈旧问题（p243）
> **当你把读发给 **副本集** 的 secondary 时（见第 12 章），这个问题会被放大。**
> **Secondary 可能落后于 primary，导致读到几秒、几分钟甚至几小时前的数据。**
> 应对办法有多种，**最简单的是：如果你在意陈旧（staleness），就把所有读都发给 primary**。

> [!abstract] `readConcern` 的五个级别（p243）
> **MongoDB 提供 `readConcern` 选项来控制所读数据的一致性与隔离属性。它可以与 `writeConcern` 组合使用，以控制向你的应用做出的一致性与可用性保证。**
>
> 五个级别：**`"local"`、`"available"`、`"majority"`、`"linearizable"`、`"snapshot"`**。
>
> | 级别 | 语义 |
> | --- | --- |
> | **`"majority"`** | 只返回**已被副本集多数成员确认（majority-acknowledged）的持久数据**，**不会被回滚**。想避免读陈旧时优先考虑它 |
> | **`"linearizable"`** | 返回**反映在该读操作开始之前已完成的、所有成功的多数确认写入**的数据。**MongoDB 可能在返回结果前等待并发执行的写操作完成** |

> [!info] 延伸阅读（p244）
> MongoDB 的三位资深工程师在 **2019 年 PVLDB 会议**上发表了论文 **"Tunable Consistency in MongoDB"**。
> 该论文梳理了 MongoDB 用于复制的**不同一致性模型**，以及**应用开发者如何利用这些模型**。
> （作者：William Schultz、Tess Avitabile、Alyson Cabral）

#### 9.11 Migrating Schemas（p244）

**随着应用成长、需求变化，你的 schema 可能也必须成长和变化。** 有几种实现方式，**但无论选哪种方法，你都应仔细记录你的应用使用过的每一个 schema。理想情况下，应考虑 Document Versioning 模式（见 9.2 节）是否适用。**

| 方法 | 做法 | 评价 |
| --- | --- | --- |
| **① 让 schema 自由演进** | 应用支持**所有旧版本**的 schema（例如容忍字段存在或不存在、优雅地处理多种字段类型） | **最简单**，但**会变得混乱（messy）**，尤其当 schema 版本互相冲突时 —— 例如一个版本要求有 `"mobile"` 字段，另一个版本要求**不能有** `"mobile"` 而是要有别的字段，第三个版本把 `"mobile"` 当可选。**追踪这些不断变动的需求会逐渐把你的代码变成一坨意大利面（spaghetti）** |
| **② 加 `"version"`（或 `"v"`）字段** | 每个文档带版本号，应用据此判断该文档结构该按哪版 schema 校验 | **更结构化**，对 schema 的强制更严格：**文档必须对某个版本的 schema 合法**（不必是当前版本）。**但仍需支持旧版本** |
| **③ schema 变更时全量迁移数据** | 一次性改掉所有文档 | **通常不是好主意** —— MongoDB 允许动态 schema 正是为了**避免迁移**，因为**迁移会给系统施加很大压力**。若真要改每个文档，**必须确保所有文档都成功更新**。**MongoDB 支持 [[事务]]，可以支撑这类迁移：如果 MongoDB 在事务中途崩溃，旧 schema 会被保留** |

#### 9.12 Managing Schemas（p245）

**MongoDB 在 3.2 版本引入了 schema validation（模式校验），允许在更新和插入时进行校验。**

| 版本 | 能力 |
| --- | --- |
| **3.2** | 引入 **schema validation**，支持在 **updates 与 insertions** 期间校验 |
| **3.6** | 通过 **`$jsonSchema`** 操作符加入 **JSON Schema 校验** —— **现在是 MongoDB 中所有 schema 校验的推荐方式** |

> [!note] 版本提示（p245）
> 在本书写作时，MongoDB 支持 **JSON Schema draft 4**；请以官方文档获取该功能的最新信息。

**校验的关键特性与配置项：**

| 特性 / 选项 | 说明 |
| --- | --- |
| **不校验存量文档** | **Validation 不会检查已有文档，直到它们被修改（does not check existing documents until they are modified）** |
| **按集合配置** | 校验是 **per collection** 配置的 |
| **给已有集合加校验** | 用 **`collMod`** 命令配合 **`validator`** 选项 |
| **给新集合加校验** | 在使用 **`db.createCollection()`** 时指定 **`validator`** 选项 |
| **`validationLevel`** | 决定在一次 update 期间，校验规则**对已有文档应用的严格程度** |
| **`validationAction`** | 决定是**报错并拒绝（error plus rejection）**，还是**警告但允许非法文档（warning with allowance for illegal documents）** |

#### 9.13 When Not to Use MongoDB（p245）

**虽然 MongoDB 是一个通用型数据库，对大多数应用都工作良好，但它并非样样都行。有几个你可能需要避开它的理由：**

1. **跨许多不同维度、连接（join）许多不同类型的数据** —— **这恰恰是关系型数据库的强项**。MongoDB **不打算**在这方面做得好，**而且很可能永远不会**。
2. **你使用的工具不支持它**（这是一个「很大的、但愿是暂时的」理由去选关系库而非 MongoDB）—— **从 SQLAlchemy 到 WordPress，有成千上万的工具生来就不支持 MongoDB。** **支持它的工具池在增长，但其生态规模还远不及关系型数据库。**

> [!question] 第 9 章（后半）自测
> 1. 删除旧数据的三种方案各自的适用边界是什么？为什么说 capped collection 在流量尖峰下会「临时缩短保留时长」？
> 2. `--directoryperdb` 解决了什么问题？为什么建议一个库内的条目具有相似 quality？
> 3. 为什么「单连接总能读到自己的写入」，而开两个 shell 就不一定？连接池如何放大这个现象？
> 4. `readConcern` 五个级别中，`"majority"` 与 `"linearizable"` 的语义差异？
> 5. 三种 schema 迁移方式各自的代价？为什么全量迁移「通常不是好主意」？
> 6. `$jsonSchema` 从哪个版本开始是推荐的校验方式？`validationLevel` 与 `validationAction` 各管什么？

## Part III. Replication（p247）

> [!tip] 本 Part 定位
> Part III 讲 **副本集**（replica set）—— MongoDB 的**高可用系统**。
> 覆盖：副本集是什么 / 怎么搭建 / 成员有哪些配置选项 / 副本集的各个组成部分 / 应用如何连接副本集 / 副本集运维管理。
> 对应第 10–13 章。

### 第 10 章 Setting Up a Replica Set（p249）

> [!tip] 本章定位
> 本章介绍 MongoDB 的高可用系统：**replica sets（副本集）**。
> 覆盖：
> - **What replica sets are**（副本集是什么）
> - **How to set up a replica set**（如何搭建副本集）
> - **What configuration options are available for replica set members**（副本集成员可用的配置选项）

#### 10.1 Introduction to Replication（p249）

**从第一章开始，我们一直在用一个 standalone server —— 单个 `mongod` 服务器。这是上手的好办法，但在生产环境中这么跑是危险的。**

**单机（standalone）的风险清单：**

| 风险 | 后果 |
| --- | --- |
| 服务器崩溃或不可用 | 数据库**至少会有一小段时间不可用** |
| 硬件出问题 | 你可能得**把数据搬到另一台机器** |
| **最坏情况**：磁盘或网络故障 | 可能留下**损坏或不可访问的数据** |

**复制（replication）是一种在多个服务器上保存相同数据副本的方式，推荐用于所有生产部署。**

> [!abstract] 复制的价值（p249）
> **即使你的一台或多台服务器出了问题，复制也能让你的应用持续运行、数据安全。**

**在 MongoDB 中，你通过创建 replica set 来建立复制。**

| 角色 | 定义 |
| --- | --- |
| **primary** | **接收写入**的服务器（一个副本集里**一个**） |
| **secondaries** | **保存 primary 数据副本**的服务器（**多个**） |
| **选举** | **如果 primary 崩溃，secondaries 可以从它们之间选举出一个新的 primary** |

**收益：**

- **如果你用了复制且某台服务器宕机，你仍然可以从集合中的其他服务器访问数据。**
- **如果某台服务器上的数据损坏或不可访问，你可以从集合的其他成员那里重新做一份数据副本。**

> [!tip] 不想折腾复制机制？两条现成路径（p250）
> - **只想为测试/开发或生产创建一个副本集** → 用 MongoDB 的云方案 **MongoDB Atlas**：易用，且提供 **free-tier** 供试验。
> - **想在自有基础设施里管理 MongoDB 集群** → 用 **Ops Manager**。

> [!note] 配套代码仓库（p250）
> 原书脚注给出仓库地址：`https://github.com/mongodb-the-definitive-guide-3e/mongodb-the-definitive-guide-3e`

#### 10.2 Setting Up a Replica Set, Part 1（p250）

**本章会展示如何在一台机器上搭建一个三节点副本集，以便你开始试验副本集机制。**

> [!warning] 这是「试验型」搭建，不是生产配置（p250）
> **在生产环境中，你应当始终使用副本集，并为每个成员分配专用主机（dedicated host），以避免资源争用并提供对服务器故障的隔离。**
> **为进一步提升韧性，还应使用 DNS Seedlist Connection format 来指定应用如何连接副本集。**
> 用 DNS 的好处：**承载副本集成员的服务器可以轮换更换，而不需要重新配置客户端（具体来说，不需要改它们的连接字符串）。**

**原书还提供了一份 Vagrant 脚本**，用于试验「每个成员各占一台专用主机」的搭建方式。

**第一步：为每个节点创建独立的数据目录。**

Linux 或 macOS，在终端执行：

```bash
$ mkdir -p ~/data/rs{1,2,3}
```

**这会创建 `~/data/rs1`、`~/data/rs2`、`~/data/rs3` 三个目录（`~` 表示你的家目录）。**

Windows，在命令提示符（cmd）或 PowerShell 中执行：

```powershell
> md c:\data\rs1 c:\data\rs2 c:\data\rs3
```

**第二步：在 Linux 或 macOS 上，分别在独立的终端里运行下面每条命令（p251）：**

```bash
$ mongod --replSet mdbDefGuide --dbpath ~/data/rs1 --port 27017 \
    --smallfiles --oplogSize 200
$ mongod --replSet mdbDefGuide --dbpath ~/data/rs2 --port 27018 \
    --smallfiles --oplogSize 200
$ mongod --replSet mdbDefGuide --dbpath ~/data/rs3 --port 27019 \
    --smallfiles --oplogSize 200
```

**Windows 上，在各自独立的命令提示符或 PowerShell 窗口中运行（p251）：**

```powershell
> mongod --replSet mdbDefGuide --dbpath c:\data\rs1 --port 27017 \
    --smallfiles --oplogSize 200
> mongod --replSet mdbDefGuide --dbpath c:\data\rs2 --port 27018 \
    --smallfiles --oplogSize 200
> mongod --replSet mdbDefGuide --dbpath c:\data\rs3 --port 27019 \
    --smallfiles --oplogSize 200
```

**启动完毕后，你应该有三个独立的 `mongod` 进程在运行。**

| 参数 | 含义 |
| --- | --- |
| `--replSet mdbDefGuide` | 副本集名称（三个成员必须相同，否则组不成一个集） |
| `--dbpath` | 各自独立的数据目录 |
| `--port` | **27017 / 27018 / 27019** —— 同一台机器上必须用不同端口 |
| `--smallfiles` | 使用较小的默认文件大小（试验环境节省空间） |
| `--oplogSize 200` | oplog 大小设为 **200 MB** |

> [!warning] `--smallfiles` 已过时（原文为旧版本写法）
> `--smallfiles` 选项在 **MongoDB 3.2 之后针对 MMAPv1 已废弃，且在 **WiredTiger**（3.2 起的默认存储引擎）下无效**。
> 现代版本（4.x）中该选项已**被移除**。此处按原文保留以忠实记录原书命令，实际操作时请去掉该参数。

> [!note] 适用范围（p251）
> **本章后续要讲的这些原则，同样适用于生产部署中的副本集……**（原句在本页末尾被分页截断，下一页继续。）

> [!note] 接上一页被截断的句子（p251）
> **「……本章后续要讲的这些原则，同样适用于每个 mongod 各占一台专用主机的生产部署副本集。不过，还有一些与副本集安全加固相关的额外细节我们在第 19 章讨论；这里只是作为预览 briefly 涉及。」**

#### 10.3 Networking Considerations（p251）

> [!warning] 第一条铁律
> **集合中的每一个成员都必须能够与集合中其他每一个成员（包括它自己）建立连接。**
> 如果你看到「成员无法连到其他成员」的报错，而你确定那些成员是在运行的，那么**你可能需要修改网络配置以允许它们之间的连接。**

**你启动的这些进程同样可以跑在不同的服务器上。但是：**

> [!warning] MongoDB 3.6 起的默认绑定变化（p251）
> **随着 MongoDB 3.6 的发布，`mongod` 默认只绑定 localhost（127.0.0.1）。**
> **为了让副本集的每个成员能与其他成员通信，你还必须绑定一个其他成员可访问的 IP 地址。**

**示例：假设某服务器的网卡 IP 是 `198.51.100.1`，想让它作为副本集成员（各成员分布在不同服务器），可以用命令行参数 `--bind_ip`，或在配置文件里用 `bind_ip`：**

```bash
$ mongod --bind_ip localhost,192.51.100.1 --replSet mdbDefGuide \
    --dbpath ~/data/rs1 --port 27017 --smallfiles --oplogSize 200
```

> [!warning] 原文笔误标注（p251）
> 正文说该服务器的网卡 IP 是 **`198.51.100.1`**，但示例命令里写的是 **`192.51.100.1`**（`198` vs `192`，第二位数字不同）。
> **这是原书的笔误**，按上下文应以正文的 `198.51.100.1` 为准。此处照原文保留命令原文。
> （`198.51.100.0/24` 是 RFC 5737 保留的文档用 TEST-NET-2 网段，可证实正文写法才是规范的示例地址。）

**无论运行在 Linux、macOS 还是 Windows，都要对其他 mongod 做类似的修改。**

#### 10.4 Security Considerations（p252）

**在你绑定到 localhost 以外的 IP 地址之前，配置副本集时你应该：**

| 事项 | 要求 |
| --- | --- |
| **授权控制** | 启用 authorization controls，并指定一种 authentication mechanism |
| **静态加密** | 加密磁盘上的数据（encrypt data on disk） |
| **传输加密** | 加密**副本集成员之间**以及**集合与客户端之间**的通信 |

**关于副本集安全加固的更多细节见第 19 章。**

#### 10.5 Setting Up a Replica Set, Part 2（p252）

**回到我们的例子：到目前为止，每个 mongod 还不知道其他 mongod 的存在。要告诉它们彼此的存在，我们需要创建一个列出每个成员的配置（configuration），并把这个配置发给其中一个 mongod 进程 —— 它会负责把配置传播给其他成员。**

**步骤 1：在第四个终端 / Windows 命令提示符 / PowerShell 窗口中，启动一个连接到其中一个运行中 mongod 的 mongo shell（p252）：**

```bash
$ mongo --port 27017
```

**步骤 2：在 mongo shell 里创建配置文档，并把它传给 `rs.initiate()` helper 来初始化副本集（p252）：**

```javascript
> rsconf = {
    _id: "mdbDefGuide",
    members: [
      {_id: 0, host: "localhost:27017"},
      {_id: 1, host: "localhost:27018"},
      {_id: 2, host: "localhost:27019"}
    ]
  }
> rs.initiate(rsconf)
{ "ok" : 1, "operationTime" : Timestamp(1501186502, 1) }
```

**副本集配置文档的几个重要组成部分：**

| 字段 | 要求 |
| --- | --- |
| 配置的 **`_id`** | **就是你在命令行传入的副本集名称**（本例为 `"mdbDefGuide"`）。**必须确保这个名字完全匹配（matches exactly）** |
| **`members`** 数组 | 集合的成员数组。**每个成员需要两个字段**：① **`_id`** —— 一个整数，且在副本集成员中**唯一**；② **hostname** |

> [!warning] 关于用 localhost 当 hostname（p253）
> **本例中我们用 localhost 作为各成员的 hostname，这仅作示例用途。**
> 在后续讨论副本集安全加固的章节里，会看到更适合生产部署的配置。
> **MongoDB 允许「全 localhost」的副本集用于本地测试，但如果你在配置里混用 localhost 和非 localhost 服务器，它会抗议（protest）。**

**步骤 3：配置传播与选举（p253）**

- **这份配置文档就是你的副本集配置。运行在 `localhost:27017` 的那个成员会解析该配置，并向其他成员发送消息，通知它们新配置。**
- **一旦它们都加载了配置，就会选举出一个 primary，并开始处理读写。**

> [!warning] 单机转副本集必然有停机（p253，原文重点框）
> **你无法把一个 standalone server 转换成副本集而不经历一定停机时间**（需要重启它并初始化集合）。
> **因此，即使你一开始只有一台服务器，也可能想把它配置成一个「单成员副本集」。**
> **这样，如果以后想加更多成员，就可以无停机地添加。**

> [!tip] 从已有数据启动时该把配置发给谁（p253）
> - **如果你是全新启动一个集合** → 配置可以发给集合中的**任意**成员
> - **如果你是在某个成员上已有数据** → **必须把配置发给那个有数据的成员**
> - **不能在多于一个成员都有数据的情况下初始化副本集**

**步骤 4：用 `rs.status()` 查看状态（p253）**

```javascript
> rs.status()
{
    "set" : "mdbDefGuide",
    "date" : ISODate("2017-07-27T20:23:31.457Z"),
    "myState" : 1,
    "term" : NumberLong(1),
    "heartbeatIntervalMillis" : NumberLong(2000),
    "optimes" : {
        "lastCommittedOpTime" : {
            "ts" : Timestamp(1501187006, 1),
            "t" : NumberLong(1)
        },
        "appliedOpTime" : {
            "ts" : Timestamp(1501187006, 1),
            "t" : NumberLong(1)
        },
        "durableOpTime" : {
            "ts" : Timestamp(1501187006, 1),
            "t" : NumberLong(1)
        }
    },
    "members" : [
        {
            "_id" : 0,
            "name" : "localhost:27017",
            "health" : 1,
            "state" : 1,
            "stateStr" : "PRIMARY",
            "uptime" : 688,
            "optime" : {
                "ts" : Timestamp(1501187006, 1),
                "t" : NumberLong(1)
            },
            "optimeDate" : ISODate("2017-07-27T20:23:26Z"),
            "electionTime" : Timestamp(1501186514, 1),
            "electionDate" : ISODate("2017-07-27T20:15:14Z"),
            "configVersion" : 1,
            "self" : true
        },
        ...
    ]
}
```

**`rs.status()` 输出的关键字段解读：**

| 字段 | 含义 / 本例值 |
| --- | --- |
| `"set"` | 副本集名 = `mdbDefGuide` |
| `"myState"` | 当前所在成员的状态码（`1` = PRIMARY） |
| `"term"` | `NumberLong(1)` —— 选举任期 |
| `"heartbeatIntervalMillis"` | `NumberLong(2000)` —— 心跳间隔 **2 秒** |
| `"optimes.lastCommittedOpTime"` | 已被多数提交的最新 opTime |
| `"optimes.appliedOpTime"` | 本成员已应用的 opTime |
| `"optimes.durableOpTime"` | 本成员已持久化的 opTime |
| `members[].health` | `1` = 健康 |
| `members[].state` / `stateStr` | `1`/`PRIMARY`、`2`/`SECONDARY` |
| `members[].syncingTo` | secondary 的同步源（本例为 `localhost:27017`） |
| `members[].pingMs` | 心跳往返延迟（本例 `NumberLong(0)`） |
| `members[].self` | `true` 表示就是当前连接的这个成员 |
| `members[].configVersion` | 配置版本（本例全是 `1`） |

> [!note] 关于输出中的时间戳（p253）
> **如果你自己动手试，`"date"` 和几个 `Timestamp` 值肯定会不同；你可能还会发现被选为 primary 的是另一个 mongod —— 这完全没问题（that's totally fine）。**

##### rs Helper Functions（p255）

> [!tip] `rs` 是什么
> **`rs` 是一个全局变量，包含复制相关的 helper 函数**（执行 `rs.help()` 可以看到它暴露的 helpers）。
> **这些函数几乎总是数据库命令的包装器（wrappers）。**

**例如，下面这条数据库命令等价于 `rs.initiate(config)`：**

```javascript
> db.adminCommand({"replSetInitiate" : config})
```

> [!abstract] 为什么要两种都熟
> **同时熟悉 helper 与底层命令是有好处的，因为有时用命令形式反而更方便。**

#### 10.6 Observing Replication（p255）

**如果你的副本集把 27017 端口上的 mongod 选为 primary，那么用于初始化副本集的那个 mongo shell 当前就连接着 primary。你应该会看到提示符变成类似这样（p255）：**

```javascript
mdbDefGuide:PRIMARY>
```

**这表示我们连接的是 `_id` 为 `"mdbDefGuide"` 的副本集的 primary。为简化与清晰起见，后续复制相关示例里我们把 mongo shell 提示符统一简写为 `>`。**

**如果你的副本集选了别的节点当 primary，就退出 shell，用正确的端口号连过去（p256）：**

```bash
$ mongo --port 27018
```

**连上 primary 后，试着做一些写操作看看会发生什么。首先插入 1,000 个文档（p256）：**

```javascript
> use test
> for (i=0; i<1000; i++) {db.coll.insert({count: i})}
>
> // make sure the docs are there
> db.coll.count()
1000
```

**现在检查其中一个 secondary，验证它也拥有这些文档的全部副本。** 你可以退出 shell 再用某个 secondary 的端口号连过去，但**更简单的办法是在当前 shell 里用 `Mongo` 构造函数实例化一个到 secondary 的连接对象。**

**先用你在 primary 上的 test 数据库连接执行 `isMaster` 命令（p256）：**

```javascript
> db.isMaster()
{
    "hosts" : [
        "localhost:27017",
        "localhost:27018",
        "localhost:27019"
    ],
    "setName" : "mdbDefGuide",
    "setVersion" : 1,
    "ismaster" : true,
    "secondary" : false,
    "primary" : "localhost:27017",
    "me" : "localhost:27017",
    "electionId" : ObjectId("7fffffff0000000000000004"),
    "lastWrite" : {
        "opTime" : {
            "ts" : Timestamp(1501198208, 1),
            "t" : NumberLong(4)
        },
        "lastWriteDate" : ISODate("2017-07-27T23:30:08Z")
    },
    "maxBsonObjectSize" : 16777216,
    "maxMessageSizeBytes" : 48000000,
    "maxWriteBatchSize" : 1000,
    "localTime" : ISODate("2017-07-27T23:30:08.722Z"),
    "maxWireVersion" : 6,
    "minWireVersion" : 0,
    "readOnly" : false,
    "compression" : [
        "snappy"
    ],
    "ok" : 1,
    "operationTime" : Timestamp(1501198208, 1)
}
```

> [!tip] `isMaster` 的用途（p256）
> **它会显示副本集的状态，形式比 `rs.status()` 简洁得多。**
> **它也是编写应用代码或脚本时判断哪个成员是 primary 的便捷手段。**
> **如果在任何时刻发生了选举、你所连接的 mongod 变成了 secondary，你可以用 `isMaster` 命令来确定哪个成员变成了 primary。**

**`isMaster` 输出里几个值得记住的常量（本例）：**

| 字段 | 值 | 含义 |
| --- | --- | --- |
| `maxBsonObjectSize` | `16777216` | **16 MB** —— 单文档大小上限 |
| `maxMessageSizeBytes` | `48000000` | 单条消息上限（约 48 MB） |
| `maxWriteBatchSize` | `1000` | 单批写入上限 **1000** |
| `maxWireVersion` / `minWireVersion` | `6` / `0` | 线协议版本范围 |
| `compression` | `["snappy"]` | 支持的压缩算法 |
| `readOnly` | `false` | 当前成员是否只读 |

**上面的输出告诉我们 `localhost:27018` 和 `localhost:27019` 都是 secondary，两个都可以用。我们实例化一个到 `localhost:27019` 的连接（p257）：**

```javascript
> secondaryConn = new Mongo("localhost:27019")
connection to localhost:27019
>
> secondaryDB = secondaryConn.getDB("test")
test
```

**现在，如果我们尝试在这个已复制到 secondary 的集合上做读操作，会得到一个错误（p257）：**

```javascript
> secondaryDB.coll.find()
Error: error: {
    "operationTime" : Timestamp(1501200089, 1),
    "ok" : 0,
    "errmsg" : "not master and slaveOk=false",
    ...
```

    "code" : 13435,
    "codeName" : "NotMasterNoSlaveOk"
}
```

> [!abstract] 为什么默认拒绝从 secondary 读（p257）
> **Secondaries 可能落后于 primary（即 lag），因此不持有最新的写入。**
> **所以 secondaries 默认拒绝读请求，以防止应用意外读到陈旧数据。**
> 因此，你查询 secondary 时会得到一个「它不是 primary」的错误 —— **这是为了保护你的应用，避免它不小心连到 secondary 上读到陈旧数据。**

**要允许在 secondary 上查询，我们可以设置一个「我接受从 secondary 读」的标志（p257）：**

```javascript
> secondaryConn.setSlaveOk()
```

> [!warning] `slaveOk` 设在**连接**上，不是数据库上（p257）
> **注意 `slaveOk` 是设在连接（`secondaryConn`）上的，而不是设在数据库（`secondaryDB`）上的。**

**现在就可以正常从这个成员读了（p258）：**

```javascript
> secondaryDB.coll.find()
{ "_id" : ObjectId("597a750696fd35621b4b85db"), "count" : 0 }
{ "_id" : ObjectId("597a750696fd35621b4b85dc"), "count" : 1 }
{ "_id" : ObjectId("597a750696fd35621b4b85dd"), "count" : 2 }
{ "_id" : ObjectId("597a750696fd35621b4b85de"), "count" : 3 }
{ "_id" : ObjectId("597a750696fd35621b4b85df"), "count" : 4 }
{ "_id" : ObjectId("597a750696fd35621b4b85e0"), "count" : 5 }
{ "_id" : ObjectId("597a750696fd35621b4b85e1"), "count" : 6 }
{ "_id" : ObjectId("597a750696fd35621b4b85e2"), "count" : 7 }
{ "_id" : ObjectId("597a750696fd35621b4b85e3"), "count" : 8 }
{ "_id" : ObjectId("597a750696fd35621b4b85e4"), "count" : 9 }
{ "_id" : ObjectId("597a750696fd35621b4b85e5"), "count" : 10 }
{ "_id" : ObjectId("597a750696fd35621b4b85e6"), "count" : 11 }
{ "_id" : ObjectId("597a750696fd35621b4b85e7"), "count" : 12 }
{ "_id" : ObjectId("597a750696fd35621b4b85e8"), "count" : 13 }
{ "_id" : ObjectId("597a750696fd35621b4b85e9"), "count" : 14 }
{ "_id" : ObjectId("597a750696fd35621b4b85ea"), "count" : 15 }
{ "_id" : ObjectId("597a750696fd35621b4b85eb"), "count" : 16 }
{ "_id" : ObjectId("597a750696fd35621b4b85ec"), "count" : 17 }
{ "_id" : ObjectId("597a750696fd35621b4b85ed"), "count" : 18 }
{ "_id" : ObjectId("597a750696fd35621b4b85ee"), "count" : 19 }
Type "it" for more
```

**可以看到我们所有的文档都在。**

**现在，试着往 secondary 写入（p258）：**

```javascript
> secondaryDB.coll.insert({"count" : 1001})
WriteResult({ "writeError" : { "code" : 10107, "errmsg" : "not master" } })
> secondaryDB.coll.count()
1000
```

> [!warning] Secondary 只接受「通过复制来的」写（p258）
> **可以看到 secondary 不接受这次写入。一个 secondary 只会执行它通过复制得到的写操作，不会执行来自客户端的写。**

| 错误 | code | codeName / errmsg |
| --- | --- | --- |
| 从 secondary 读（未开 slaveOk） | **13435** | `NotMasterNoSlaveOk` / `"not master and slaveOk=false"` |
| 往 secondary 写 | **10107** | `"not master"` |

##### 自动故障转移（automatic failover）试验（p258）

**还有一个你应该试一试的有趣特性：自动故障转移（automatic failover）。如果 primary 挂了，其中一个 secondary 会被自动选为 primary。**

**停掉 primary 来测试：**

```javascript
> db.adminCommand({"shutdown" : 1})
```

**你会看到一些错误信息，因为运行在 27017 端口的 mongod（我们所连接的成员）会终止，而我们正在使用的 shell 会失去连接（p258-259）：**

```
2017-07-27T20:10:50.612-0400 E QUERY    [thread1] Error: error doing query:
 failed: network error while attempting to run command 'shutdown' on host
 '127.0.0.1:27017'  :
DB.prototype.runCommand@src/mongo/shell/db.js:163:1
DB.prototype.adminCommand@src/mongo/shell/db.js:179:16
@(shell):1:1
2017-07-27T20:10:50.614-0400 I NETWORK  [thread1] trying reconnect to
 127.0.0.1:27017 (127.0.0.1) failed
2017-07-27T20:10:50.615-0400 I NETWORK  [thread1] reconnect
 127.0.0.1:27017 (127.0.0.1) ok
MongoDB Enterprise mdbDefGuide:SECONDARY>
2017-07-27T20:10:56.051-0400 I NETWORK  [thread1] trying reconnect to
 127.0.0.1:27017 (127.0.0.1) failed
2017-07-27T20:10:56.051-0400 W NETWORK  [thread1] Failed to connect to
 127.0.0.1:27017, in(checking socket for error after poll), reason:
 Connection refused
2017-07-27T20:10:56.051-0400 I NETWORK  [thread1] reconnect
 127.0.0.1:27017 (127.0.0.1) failed failed
MongoDB Enterprise >
MongoDB Enterprise > secondaryConn.isMaster()
2017-07-27T20:11:15.422-0400 E QUERY    [thread1] TypeError:
 secondaryConn.isMaster is not a function :
@(shell):1:1
```

> [!note] 上面这个 `TypeError` 不是问题（p259）
> **`secondaryConn.isMaster is not a function` 不会导致 shell 崩溃** —— 因为 `isMaster` 是**数据库**（db）上的方法，不是**连接**（Mongo 对象）上的。
> **正确做法是在 secondary 的 DB 对象上跑 `isMaster`，来看看谁变成了新的 primary。**

```javascript
> secondaryDB.isMaster()
{
    "hosts" : [
        "localhost:27017",
        "localhost:27018",
        "localhost:27019"
    ],
    "setName" : "mdbDefGuide",
    "setVersion" : 1,
    "ismaster" : true,
    "secondary" : false,
    "primary" : "localhost:27018",
    "me" : "localhost:27019",
    "electionId" : ObjectId("7fffffff0000000000000005"),
    "lastWrite" : {
        "opTime" : {
            "ts" : Timestamp(1501200681, 1),
            "t" : NumberLong(5)
        },
        "lastWriteDate" : ISODate("2017-07-28T00:11:21Z")
    },
    "maxBsonObjectSize" : 16777216,
    "maxMessageSizeBytes" : 48000000,
    "maxWriteBatchSize" : 1000,
    "localTime" : ISODate("2017-07-28T00:11:28.115Z"),
    "maxWireVersion" : 6,
    "minWireVersion" : 0,
    "readOnly" : false,
    "compression" : [
        "snappy"
    ],
    "ok" : 1,
    "operationTime" : Timestamp(1501200681, 1)
}
```

- **注意 primary 已经切到了 27018。你的 primary 可能是另一台服务器 —— 哪个 secondary 先发现 primary 挂了，哪个就会被选上。**
- **现在你就可以向新的 primary 发写操作了。**

> [!warning] `isMaster` 的术语包袱（p260）
> **`isMaster` 是一个非常古老的命令，早于副本集，来自 MongoDB 只支持 master/slave 复制的年代。**
> **因此它并没有一致地使用副本集术语 —— 它仍然把 primary 叫做 "master"。**
> **一般来说，你可以把 "master" 等同于 "primary"，"slave" 等同于 "secondary"。**

**接下来把 `localhost:27017` 上那台服务器重新拉起来（p260）：** 找到你当初启动它的那个命令行界面（你会看到一些表明它已终止的消息），**用与原来完全相同的命令再运行一次即可。**

> [!abstract] 第 10 章第一个实操闭环（p260）
> **恭喜！你刚刚搭建、使用，甚至还「戳」了一下副本集 —— 强制关闭它并触发了一次新 primary 选举。**
>
> **几个必须记住的关键概念：**
> 1. **客户端可以向 primary 发送它与 standalone server 相同的所有操作**（读、写、命令、建索引等）
> 2. **客户端不能向 secondaries 写入**
> 3. **客户端默认不能从 secondaries 读取** —— 你可以通过在连接上**显式设置**「我知道我在从 secondary 读」来启用它

#### 10.7 Changing Your Replica Set Configuration（p260）

**副本集配置可以随时更改：成员可以被添加、移除或修改。有一些 shell helpers 用于常见操作。**

**添加成员：**

```javascript
> rs.add("localhost:27020")
```

**移除成员：**

```javascript
> rs.remove("localhost:27017")
{ "ok" : 1, "operationTime" : Timestamp(1501202441, 2) }
```

**可以通过在 shell 里运行 `rs.config()` 来检查一次重配置是否成功（p261）：**

```javascript
> rs.config()
{
    "_id" : "mdbDefGuide",
    "version" : 3,
    "protocolVersion" : NumberLong(1),
    "members" : [
        {
            "_id" : 1,
            "host" : "localhost:27018",
            "arbiterOnly" : false,
            "buildIndexes" : true,
            "hidden" : false,
            "priority" : 1,
            "tags" : {

            },
            "slaveDelay" : NumberLong(0),
            "votes" : 1
        },
        {
            "_id" : 2,
            "host" : "localhost:27019",
            "arbiterOnly" : false,
            "buildIndexes" : true,
            "hidden" : false,
            "priority" : 1,
            "tags" : {

            },
            "slaveDelay" : NumberLong(0),
            "votes" : 1
        },
        {
            "_id" : 3,
            "host" : "localhost:27020",
            "arbiterOnly" : false,
            "buildIndexes" : true,
            "hidden" : false,
            "priority" : 1,
            "tags" : {

            },
            "slaveDelay" : NumberLong(0),
            "votes" : 1
        }
    ],
    "settings" : {
        "chainingAllowed" : true,
        "heartbeatIntervalMillis" : 2000,
        "heartbeatTimeoutSecs" : 10,
        "electionTimeoutMillis" : 10000,
        "catchUpTimeoutMillis" : -1,
        "getLastErrorModes" : {

        },
        "getLastErrorDefaults" : {
            "w" : 1,
            "wtimeout" : 0
        },
        "replicaSetId" : ObjectId("597a49c67e297327b1e5b116")
    }
}
```

**`rs.config()` 输出的成员级字段（默认取值）：**

| 字段 | 本例值 | 含义 |
| --- | --- | --- |
| `_id` | `1` / `2` / `3` | 成员唯一整数 id |
| `host` | `"localhost:27018"` 等 | 主机名 |
| `arbiterOnly` | `false` | 是否为仲裁者（见 10.10.3） |
| `buildIndexes` | `true` | 是否建索引（见 10.10.4） |
| `hidden` | `false` | 是否隐藏成员（见 10.10.2） |
| `priority` | `1` | 选举优先级（见 10.10.1） |
| `tags` | `{ }` | 用于自定义复制保证的标签 |
| `slaveDelay` | `NumberLong(0)` | 延迟复制秒数 |
| `votes` | `1` | 投票数 |

**`settings` 段的关键默认值：**

| 字段 | 默认值 | 含义 |
| --- | --- | --- |
| `chainingAllowed` | `true` | 是否允许链式复制（secondary 从另一个 secondary 同步） |
| `heartbeatIntervalMillis` | `2000` | 心跳间隔 2 秒 |
| `heartbeatTimeoutSecs` | `10` | 心跳超时 10 秒 |
| `electionTimeoutMillis` | `10000` | 选举超时 10 秒 |
| `catchUpTimeoutMillis` | `-1` | 新 primary 追赶超时（`-1` 表示无限等待） |
| `getLastErrorDefaults.w` | `1` | 默认 write concern |
| `getLastErrorDefaults.wtimeout` | `0` | 无超时 |

> [!note] `version` 字段（p261）
> **每次你更改配置，`"version"` 字段都会递增。它从 version 1 开始。**
> （本例已经是 `3`，说明此前做过两次变更：一次 `rs.add`、一次 `rs.remove`。）

##### 修改已有成员（p261）

**你也可以修改已有的成员，而不只是增删。做法是：在 shell 里创建出你想要的配置文档，然后调用 `rs.reconfig()`。**

**示例场景：有人误把成员 0 用 IP 地址加进来了，而不是用它的 hostname。**

```javascript
> rs.config()
{
    "_id" : "testReplSet",
    "version" : 2,
    "members" : [
        {
            "_id" : 0,
            "host" : "198.51.100.1:27017"
        },
        {
            "_id" : 1,
            "host" : "localhost:27018"
        },
        {
            "_id" : 2,
            "host" : "localhost:27019"
        }
    ]
}
```

**改法：先把当前配置载入 shell，然后修改相关字段（p262）：**

```javascript
> var config = rs.config()
> config.members[0].host = "localhost:27017"
```

**配置文档改正确之后，用 `rs.reconfig()` helper 把它发给数据库：**

```javascript
> rs.reconfig(config)
```

> [!tip] 什么时候用 `rs.reconfig()`（p263）
> **对于复杂操作，`rs.reconfig()` 往往比 `rs.add()` 和 `rs.remove()` 更有用**，例如：修改成员的配置，或**一次性添加/移除多个成员**。
> **你可以用它做任何合法的配置变更：只需创建出代表你期望配置的配置文档，然后传给 `rs.reconfig()`。**

#### 10.8 How to Design a Set（p263）

> [!abstract] 副本集设计的第一原则：一切围绕「多数派（majority）」
> 规划你的集合时，必须熟悉若干概念（下一章会详细展开），**其中最重要的是：副本集的一切都关乎多数派 ——**
>
> 1. **选举 primary 需要多数派成员**
> 2. **primary 只有在能连到多数派时才能保持 primary 身份**
> 3. **一次写入在已复制到多数派时才是安全的**
>
> **「多数派」被定义为「集合中超过半数的所有成员」。**

> [!info] 建议复习原书表格：第 263 页 - 表 10-1（What is a majority?）

| 集合中的成员数 | 多数派是 |
| --- | --- |
| 1 | 1 |
| 2 | 2 |
| 3 | 2 |
| 4 | 3 |
| 5 | 3 |
| 6 | 4 |
| 7 | 4 |

> [!warning] 多数派是按**配置**算的，不是按「当前活着几台」算的（p263）
> **注意有多少成员宕机或不可用并不重要；多数派是基于集合的配置（configuration）来定义的。**

**例子：一个五成员集合，其中三个成员宕机（p263）**

- 还剩两个成员活着。
- **这两个成员无法达到集合的多数派（至少三个成员），所以它们无法选出 primary。**
- **如果其中一个是 primary，它一发现自己无法连到多数派就会主动下台（step down）。**
- **几秒之后，你的集合就会由两个 secondaries 和三个不可达成员组成。**

> [!info] 建议复习原书图表：第 264 页 - 图 10-1（With a minority of the set available, all members will be secondaries）
> 核心结论：**集合中只剩少数派可用时，所有成员都会变成 secondary —— 一个 primary 都不会有。**

> [!question] 很多用户觉得沮丧：为什么剩下这两台不能选个 primary？（p264）
> **问题在于：有可能那另外三个成员并没有真的宕机，而是网络断了**（见原书图 10-2）。
> 在这种情况下，**左边那三个成员会选出 primary**，因为它们能达到集合的多数派（五分之三）。
> **在网络分区的场景下，我们不希望分区的两侧各自选出 primary —— 那样集合就会有两个 primary。两个 primary 都会往库里写，数据集就会分叉（diverge）。**
> **「要求多数派才能选举或保持 primary」正是避免出现多于一个 primary 的巧妙办法。**

> [!info] 建议复习原书图表：第 264 页 - 图 10-2（For the members, a network partition looks identical to servers on the other side of the partition going down）
> 核心结论：**对成员而言，「网络分区」与「分区另一侧的服务器宕机」在观感上完全一样** —— 这正是必须用多数派来防止脑裂（split-brain）的原因。

**因此，配置集合时的重要目标是：让你通常能拥有一个 primary。** 例如上面那个五成员集合，若成员 1、2、3 在一个数据中心，成员 4、5 在另一个，**那么第一个数据中心里几乎总能有多数派可用**（数据中心之间发生网络中断的概率高于数据中心内部）。

**两种推荐的常见配置：**

| 配置 | 做法 | 优点 | 缺点 |
| --- | --- | --- | --- |
| **① 多数派放在一个数据中心** | 如原书图 10-2：主数据中心放多数派成员 | **适合你有一个「主数据中心」、希望 primary 始终位于那里的场景**。只要主数据中心健康，你就一定有 primary | **如果该数据中心整体不可用，你的备数据中心将无法选出新 primary** |
| **② 各数据中心等量 + 第三个地点放一台「打破平局」的服务器** | 每个数据中心放等量服务器，再加一台 tie-breaking server 在第三处 | **适合各数据中心「地位相等」的场景** —— 任一数据中心的服务器通常都能看到集合的多数派 | **需要三个独立的服务器地点** |

**更复杂的需求可能需要不同的配置，但你应该始终牢记：在不利条件下，你的集合将如何取得多数派。**

> [!abstract] 为什么 MongoDB 只支持一个 primary（p265）
> **如果 MongoDB 支持多于一个 primary，上面这些复杂性就都消失了。但这会带来它自己的一大堆复杂性。**
> **有了两个 primary，你就必须处理冲突写入**（例如：有人在一个 primary 上更新了某文档，同时有人在另一个 primary 上删除了它）。
>
> **支持多写入者的系统里有两种流行的冲突处理方式：**
>
> | 方式 | 问题 |
> | --- | --- |
> | **手工调停（manual reconciliation）** | 对开发者而言都不是容易编码的模型 —— **你无法确定你写入的数据不会在你底下被改掉** |
> | **系统任意挑一个「赢家」（arbitrarily pick a "winner"）** | 同上 |
>
> **因此 MongoDB 选择只支持单个 primary。这让开发更简单，但可能导致副本集出现「只读期」**（periods when the replica set is read-only）。

#### 10.9 How Elections Work（p265）

**当一个 secondary 无法连到 primary 时，它会联系所有其他成员，请求选举自己为 primary。这些其他成员会做几项健全性检查（sanity checks）：**

1. **它们能否连到一个「发起选举的成员连不上」的 primary？**
2. **发起选举的成员在复制上是否是最新的（up to date with replication）？**
3. **是否存在优先级更高、更应该被选上的可用成员？**

> [!note] 复制协议 version 1（p265）
> **MongoDB 在 3.2 版本引入了复制协议的第 1 版。Protocol version 1 基于 Diego Ongaro 与 John Ousterhout 在斯坦福大学开发的 RAFT 共识协议。**
> **它最好被描述为「RAFT-like」** —— 它被裁剪以纳入若干 MongoDB 特有的复制概念，如 **arbiters、priority、nonvoting members、write concern** 等。
>
> **Protocol version 1 为新特性提供了基础，例如：**
> - **更短的故障转移时间（shorter failover time）**
> - **大幅缩短检测「假 primary」情形的时间**
> - **通过 term IDs 防止重复投票（double voting）**

> [!info] RAFT 是什么（p265，原文知识框）
> **RAFT 是一种被分解为若干相对独立子问题的共识算法。**
> **共识（consensus）是多个服务器或进程就取值达成一致的过程。**
> **RAFT 确保这样的一致性：同一串命令产生同一串结果，并在部署的各成员间到达同一串状态。**

**心跳与选举行为（p266）：**

| 机制 | 数值 / 行为 |
| --- | --- |
| **心跳间隔** | 副本集成员**每 2 秒**互相发送 heartbeat（ping） |
| **失联判定** | 若某成员的心跳在 **10 秒**内没有返回，其他成员就把它标记为 **inaccessible** |
| **选举发起** | 选举算法会做「best-effort」尝试，让**可用的、优先级最高的 secondary** 发起选举 |
| **优先级的作用** | **同时影响选举的时机与结果**：优先级更高的 secondary **相对更早**发起选举，也更可能获胜 |
| **例外** | **即使有更高优先级的 secondary 可用，低优先级实例仍可能在短时间内被选为 primary** |
| **收敛** | **副本集成员会持续发起选举，直到可用的最高优先级成员成为 primary** |

> [!warning] 当选 primary 的硬性条件：数据必须够新（p266）
> **要当选 primary，一个成员必须在复制上是最新的 —— 以它能连到的成员所知为限。**
> **所有被复制的操作都由一个递增标识符严格排序，因此候选者必须拥有「晚于或等于」它所能连到的任何成员的操作。**

#### 10.10 Member Configuration Options（p266）

> [!tip] 为什么需要成员级配置
> **到目前为止我们搭建的副本集都相当一致 —— 每个成员的配置与其他成员完全相同。**
> **但有很多情况你并不希望成员彼此相同**：例如你可能希望某个成员**优先成为 primary**，或者让某个成员**对客户端不可见**，从而没有读请求被路由到它。
> **这些以及许多其他配置选项都可以在副本集配置的 member 子文档中指定。**

##### 10.10.1 Priority（p266）

**优先级（priority）表示该成员「想要」成为 primary 的强烈程度。取值范围是 0 到 100，默认值是 1。**

> [!warning] `priority: 0` 的特殊含义（p266）
> **优先级为 0 的成员永远不能成为 primary。这类成员被称为 passive members（被动成员）。**

**只要最高优先级成员能达到集合的多数派且拥有最新的数据，它就总会被选为 primary。** 例如，添加一个优先级为 1.5 的成员：

```javascript
> rs.add({"host" : "server-4:27017", "priority" : 1.5})
```

**假设集合中其他成员的优先级都是 1，那么一旦 server-4 追上了集合的其余部分，当前 primary 就会自动下台，server-4 会选举自己。**

**如果 server-4 由于某种原因无法追上，当前 primary 会继续担任 primary。**

> [!tip] 设置优先级的两条「永不」保证（p266）
> 1. **设置优先级永远不会导致你的集合陷入「无 primary」状态（will never cause your set to go primary-less）**
> 2. **它也永远不会让一个落后的成员成为 primary（直到它追上为止）**

> [!note] 优先级只看**相对大小**（p267）
> **`"priority"` 的绝对值只在「它比其他优先级大还是小」这个意义上起作用。**
> **优先级为 100、1、1 的成员，其行为与另一个集合中优先级为 2、1、1 的成员相同。**

##### 10.10.2 Hidden Members（p267）

**客户端不会把请求路由到 hidden members，hidden members 也不会被优先选作复制源**（不过在没有更理想的源时，它们仍会被使用）。**因此，许多人会隐藏性能较弱的服务器或备份服务器。**

**例如，假设你的集合长这样：**

```javascript
> rs.isMaster()
{
    ...
    "hosts" : [
        "server-1:27107",
        "server-2:27017",
        "server-3:27017"
    ],
    ...
}
```

> [!warning] 原文笔误标注（p267）
> 上例中 `"server-1:27107"` 的端口号是 **27107**，而另外两个都是 **27017** —— **原书笔误**，应为 `27017`。

**要隐藏 server-3，可以在它的配置里加 `hidden: true` 字段。成员必须 `priority` 为 0 才能被隐藏（你不能有一个 hidden primary）：**

```javascript
> var config = rs.config()
> config.members[2].hidden = true
0
> config.members[2].priority = 0
0
> rs.reconfig(config)
```

**再运行 `isMaster` 就会变成（p267）：**

```javascript
> rs.isMaster()
{
    ...
    "hosts" : [
        "server-1:27107",
        "server-2:27017"
    ],
    ...
}
```

> [!abstract] hidden member 的可见性边界（p267）
> **`rs.status()` 和 `rs.config()` 仍然会显示这个成员；它只是从 `isMaster` 里消失了。**
> **当客户端连接到副本集时，它们会调用 `isMaster` 来确定集合的成员。因此，hidden members 永远不会被用于读请求。**
>
> **要取消隐藏，把 `hidden` 选项改成 `false`，或干脆把该选项整个删掉。**

##### 10.10.3 Election Arbiters（p268）

**两成员集合在多数派要求上有明显劣势。然而，许多小规模部署的用户不想保留三份数据副本 —— 他们觉得两份够了，保留第三份不值得付出管理、运维和财务成本。**

> [!abstract] arbiter 的定义（p268）
> **针对这些部署，MongoDB 支持一种特殊类型的成员，叫做 arbiter（仲裁者），其唯一目的就是参与选举。**
> **Arbiters 不持有任何数据，也不被客户端使用：它们只是为两成员集合提供一个多数派。**
> **一般而言，不带 arbiter 的部署更可取。**

**部署建议：**

- **由于 arbiter 不承担 mongod 服务器的任何传统职责，你可以把 arbiter 作为一个轻量级进程跑在一台比你平时跑 MongoDB 更弱的（wimpier）服务器上。**
- **如果可能，最好把 arbiter 跑在一个与其他成员不同的故障域（separate failure domain）里**，这样它能对集合有一个「外部视角（outside perspective）」。

**启动方式：与普通 mongod 相同，使用 `--replSet name` 选项和一个空的数据目录。可以用 `rs.addArb()` helper 把它加入集合：**

```javascript
 > rs.addArb("server-5:27017")
```

**等价地，也可以在成员配置里指定 `"arbiterOnly"` 选项：**

```javascript
> rs.add({"_id" : 4, "host" : "server-5:27017", "arbiterOnly" : true})
```

> [!warning] arbiter 身份不可逆（p268）
> **一个 arbiter 一旦被加入集合，就永远是 arbiter：你无法把 arbiter 重配置成非 arbiter，反之亦然。**

**Arbiter 的另一个用途：在更大的集群里打破平局（breaking ties）。如果你有偶数个节点，可能出现一半节点投票给一个成员、另一半投票给另一个成员的情况 —— 一个 arbiter 可以投出决定性的一票。**

###### Use at most one arbiter（p268）

> [!warning] 两种用途下，你**最多只需要一个** arbiter
> **如果你有奇数个节点，你根本不需要 arbiter。**
> **一个常见的误解似乎是「应该多加几个 arbiter 以防万一」。然而，加额外的 arbiter 既不会让选举更快，也不会提供任何额外的数据安全性。**

**举例说明为什么反而更糟（p268-269）：**

| 场景 | 选举所需成员数 | 需要在线的比例 |
| --- | --- | --- |
| 三成员集合 | **2** | **67%** |
| 加了一个 arbiter 后变成四成员集合 | **3** | **75%** |

**因此你的集合反而**潜在地更不稳定**：本来要求 67% 在线，现在要求 75%。**

**成员过多还会让选举耗时更长。如果你因为加了 arbiter 而变成偶数个节点，你的 arbiters 可能**制造**平局，而不是**阻止**平局。**

###### The downside to using an arbiter（p269）

> [!tip] 铁律：能在「数据节点」和「arbiter」之间选时，**选数据节点**（p269）
> **在小集合里用 arbiter 替代数据节点，会让某些运维任务变得更困难。**

| 架构 | 某个数据成员彻底死亡（数据不可恢复）时 |
| --- | --- |
| **两「正常」成员 + 1 个 arbiter** | 你必须**从当前 primary 拷一份数据**到即将用作 secondary 的新服务器。**拷贝数据会给服务器施加很大压力，从而拖慢你的应用。**（一般拷几个 GB 到新服务器是小事，但**超过 100 GB 就开始变得不切实际**） |
| **三个数据成员** | **有更多「喘息空间」** —— 你可以用**剩下那个 secondary** 来引导（bootstrap）新服务器，而不必依赖 primary |

**在「两成员 + arbiter」的场景里，primary 是你最后一份完好的数据副本，而且它一边要扛着你应用的负载，一边你还得想办法把另一份数据拉起来。**

**因此，如果可能，使用奇数个「正常」成员，而不是用 arbiter。**

> [!warning] PSA 架构的已知问题（p269，原文重点框）
> **在采用 primary-secondary-arbiter（PSA）架构的三成员副本集，或分片为三成员 PSA 的分片集群中，存在一个已知问题：**
> **如果两个承载数据的节点中有任意一个宕机、且启用了 `"majority"` read concern，则缓存压力（cache pressure）会增加。**
>
> **理想做法：对这些部署，用承载数据的成员替换掉 arbiter。**
> **替代方案：为防止存储缓存压力，可以在部署中的每个 mongod 实例（或各分片）上禁用 `"majority"` read concern。**

##### 10.10.4 Building Indexes（p269）

**有时一个 secondary 并不需要拥有与 primary 相同（或任何）索引。如果你只是把某个 secondary 用于备份数据或离线批处理任务，你可能想在它的配置里指定 `"buildIndexes" : false`。**

> [!warning] 这个选项是不可逆的永久设置（p270）
> **这是一个永久设置：被指定为 `"buildIndexes" : false` 的成员，永远无法再被重配置回「正常」的建索引成员。**
> **如果你想把一个不建索引的成员改成建索引的成员，你必须：**
> 1. **把它从集合中移除**
> 2. **删除它的全部数据**
> 3. **把它重新加回集合**
> 4. **让它从头重新同步（resync from scratch）**
>
> **与 hidden members 一样，这个选项也要求该成员的 priority 为 0。**

> [!question] 第 10 章自测
> 1. `rs.initiate()` / `rs.add()` / `rs.remove()` / `rs.reconfig()` 分别对应的底层命令是什么？为什么两种都该熟？
> 2. 从 secondary 读需要做什么设置？设在连接上还是数据库上？报错 code 是多少？
> 3. 五成员集合中三台宕机会发生什么？为什么「多数派」能防止脑裂？
> 4. 心跳间隔、失联判定、选举超时各是多少秒？候选者当选的硬性数据条件是什么？
> 5. `priority: 0`（passive member）、hidden member、`buildIndexes: false` 三者是否都要求 priority 为 0？哪些设置是不可逆的？
> 6. 为什么「最多一个 arbiter」？三成员集合加一个 arbiter 后，在线比例要求从多少升到多少？

### 第 11 章 Components of a Replica Set（p271）

> [!abstract] 本章主线
> 上一章讲「怎么搭起来」，本章拆开副本集的部件讲「各部件怎么咬合」：[[oplog]] 同步（Syncing / Initial Sync / Replication / Staleness）→ 心跳 → 成员状态机 → [[选举]] → **rollback**。
> 一句话记忆：**复制靠 oplog，高可用靠心跳+选举，一致性的代价靠 rollback 兜底。**

> [!tip] 本章覆盖的四个问题
> ① 成员如何复制新数据 ② 新成员如何上线 ③ 选举如何进行 ④ 可能的服务器与网络故障场景

#### Syncing（p271）

**机制一句话**：primary 把每一笔写操作记进 **[[oplog]]（operations log）**——这是 `local` 库里的一个 **capped collection**；secondary 查询这个集合拿到要复制的操作。

| 要点 | 说明 |
|---|---|
| oplog 在哪 | primary 的 **`local` 数据库**，是**固定集合（capped collection）** |
| 每个成员都有 | **每个 secondary 也维护自己的 oplog**，记录它从 primary 复制来的每条操作 |
| 直接后果 | **任何成员都可以作为任何其他成员的同步源（sync source）** |
| 复制流程 | secondary 从同步源取操作 → 应用到自己的数据集 → **再写进自己的 oplog** |
| 应用失败 | 若某条操作应用失败（**只应是**底层数据损坏、或与 primary 数据不一致），**该 secondary 会退出（exit）** |

> [!info] 建议复习原书图表：第 272 页 - 图 11-1
> 每个成员各持一份 oplog，内容与 primary 的**除一定延迟外完全一致**；核心结论是**oplog 是一条「有序写操作列表」，复制的本质就是各成员按同一份顺序重放**。

> [!warning] 重启从 oplog 末条开始 → 操作必须幂等
> secondary 宕机重启后，从**自己 oplog 的最后一条操作**开始同步；而「先应用数据、后写 oplog」的顺序意味着**它可能重放已经应用过的操作**。
> MongoDB 的正确性正建立在这上面：**oplog 中的每条操作都是幂等的（idempotent）** —— 对目标数据集应用 1 次与应用多次，结果相同。

**oplog 大小与容量规划**：

- oplog 是**固定大小**，只能容纳有限条操作。
- 通常消耗速率 ≈ 写入速率：primary 上 **1 KB/minute** 的写入，oplog 大约也按 **1 KB/minute** 被填满。
- **关键例外**：影响多个文档的操作（remove、multi-update）会被**展开（explode）成多条 oplog 条目** —— primary 上的 1 次操作 = **每个受影响的文档 1 条 oplog op**。

```javascript
// 例：一次 remove 删掉 100 万个文档
db.coll.remove()
// → 变成 1,000,000 条 oplog 条目，每条删一个文档
```

> [!note] 需要更大 oplog 的三类工作负载（p272-273）
> 1. **一次更新多个文档**：为保持幂等性，multi-update 必须翻译成逐条操作 → **oplog 空间暴涨，但数据大小/磁盘用量并不对应增长**。
> 2. **删除量与插入量相当**：磁盘上的库大小几乎不增长，但**操作日志的规模可以非常大**。
> 3. **大量 in-place update**（不增大文档体积的更新）：磁盘上数据量不变，但**记录下来的操作条数极多**。
>
> 反之：以读为主、写入极少的应用，可以用**更小的 oplog**。

- **设置方式**：mongod **创建 oplog 之前**，可用 `oplogSizeMB` 选项指定大小；**一旦成员首次启动过**，就只能走「Change the Size of the Oplog」流程（见第 13 章 Resizing the Oplog，p282）。

**两种数据同步形式**：

| 形式 | 作用 |
|---|---|
| **initial sync** | 给新成员灌入**全量数据集** |
| **replication** | 对全体数据集应用**持续的增量变更** |

##### Initial Sync（p273）

**触发**：成员启动时会检查自己是否处于「可开始从别人同步」的合法状态；若是，就尝试从集合中另一个成员**全量拷贝数据**。整个过程可以在 mongod 日志中逐步跟踪。

**步骤**：

1. **克隆除 `local` 之外的所有数据库**：mongod 扫描源库的每个集合，把全部数据插入目标成员自己的副本。
2. **开始克隆前，目标成员上的任何既有数据都会被 drop 掉。**
3. **MongoDB 3.4 及以后**：在拷贝每个集合的文档时**同时构建该集合的全部索引**（更早版本在此阶段只建 `_id` 索引）；并且**在数据拷贝阶段就拉取新增的 oplog 记录** → 要确保目标成员的 `local` 库有足够磁盘空间存放这些记录。
4. 所有库克隆完后，mongod 用**源成员的 oplog** 更新自己的数据集，追平拷贝进行期间发生的所有变更（可能是 insert / update / delete 任何一种写）。
5. 该过程可能**重新克隆（reclone）某些因被移动而让 cloner 漏掉的文档**（取决于流量大小和同步源上的操作类型，你可能遇到也可能遇不到 missing objects）。
6. 数据追平到「primary 在历史上某个时间点存在过的状态」→ initial sync 完成 → 转入 normal syncing → 得以成为 secondary。

> [!warning] initial sync 会先删光你的数据目录（p273，原文警示框）
> **只有在你不想要数据目录里的数据、或已把它挪到别处时，才做 initial sync —— mongod 的第一个动作就是把它全部删掉。**

**日志样例（有文档需要 reclone 时）**：

```
Mon Jan 30 15:38:36 [rsSync] oplog sync 1 of 3
Mon Jan 30 15:38:36 [rsBackgroundSync] replSet syncing to: server-1:27017
Mon Jan 30 15:38:37 [rsSyncNotifier] replset setting oplog notifier to server-1:27017
Mon Jan 30 15:38:37 [repl writer worker 2] replication update of non-mod failed:
    { ts: Timestamp 1352215827000|17, h: -5618036261007523082, v: 2, op: "u",
      ns: "db1.someColl", o2: { _id: ObjectId('50992a2a7852201e750012b7') },
      o: { $set: { count.0: 2, count.1: 0 } } }
Mon Jan 30 15:38:37 [repl writer worker 2] replication info adding missing object
Mon Jan 30 15:38:37 [repl writer worker 2] replication missing object
    not found on source. presumably deleted later in oplog
```

> [!note] oplog 条目结构（从上面日志反推，值得记住）
> 一条 oplog 文档形如 `{ts, h, v, op, ns, o2, o}`：
> `ts` = 时间戳（BSON Timestamp）、`h` = 唯一哈希、`v` = oplog 版本、`op` = 操作类型（`u`=update / `i`=insert / `d`=delete / `n`=noop / `c`=command）、`ns` = 命名空间、`o2` = update 时的定位条件（通常是 `_id`）、`o` = 实际操作内容。
> 这也正是 [[变更流]]（change stream）与 [[oplog]] 拉解析工具所依赖的字段集。

**initial sync vs 从备份恢复**：

| 对比项 | initial sync（空数据目录启动 mongod） | 从备份恢复（第 23 章） |
|---|---|---|
| 操作难度 | **极简单** | 需要先有备份 |
| 速度 | 通过 mongod 拷贝全部数据 | **通常更快** |
| 副作用 | **会毁掉同步源的工作集（working set）** | 无此问题 |
| 适用 | **小数据集、服务器有余量**时的好选择 | 大数据集首选 |

> [!warning] 为什么 initial sync 会拖垮同步源（p274）
> 很多部署最终会形成「一小部分数据被频繁访问、常驻内存」的工作集。**执行 initial sync 会强制该成员把所有数据换页进内存，把常驻的热点数据挤出去** —— 于是那些本来在 RAM 里就能处理的请求突然被迫走磁盘，**成员性能急剧下降**。

> [!warning] 最常见的坑：initial sync 太慢 →「掉出 oplog」（p274）
> 新成员落后太多，同步源的 oplog 已经覆盖了它继续复制所需要的那条数据 → **再也追不上**。
> **无法修复**，只能：① 挑一个更不忙的时间重试 initial sync；② 从备份恢复。
> **成员一旦掉出同步源的 oplog，initial sync 就无法继续进行。**

##### Replication（p275）

持续同步阶段：secondary 从同步源拷贝 oplog，并在**异步进程**中应用这些操作。

**选择同步源的规则（必背）**：

- secondary 会根据 **ping 时间**和其他成员的复制状态，**自动更换**同步源。
- **有 1 票的成员，不能从 0 票（non-voting）成员同步。**
- secondary 会**避开** delayed 成员和 hidden 成员。

##### Handling Staleness（p275）

**stale（过期）的定义**：secondary 落后同步源上的实际操作太远 —— 同步源 oplog 里的每一条操作都太超前，**继续同步就等于在跳操作**。

**成因**：secondary 有过停机、写入量超出它能处理的量、或忙于处理读请求。

**自救流程**：

1. secondary 变 stale 后，会**依次尝试从集合中每个成员复制**，看有没有谁的 oplog 更长、能让它 bootstrap。
2. 若**没有任何成员的 oplog 足够长** → 该成员上的复制**停止**，必须**完全重新同步（fully resync）**或从更新的备份恢复。

> [!note] 容量经验值（p275）
> 为避免 secondary 失联，oplog 要够大。**经验法则：oplog 应提供覆盖（replication window）2~3 天正常操作量的能力。**
> 更大的 oplog 当然多用磁盘，但通常磁盘便宜，而且 oplog **常用部分很小、占不了多少 RAM** —— **这是一笔划算的买卖**。

##### Heartbeats（p275）

| 要点 | 数值 / 说明 |
|---|---|
| 频率 | **每 2 秒**向集合中**其他每一个成员**发送一次心跳请求 |
| 内容 | 一条短消息，用来检查各成员状态 |
| 最重要功能 | 让 **primary 知道自己能否触达多数派** |
| 关键行为 | primary 若**无法再触达多数派 → 自我降级为 secondary** |

##### Member States（p276）

成员通过心跳互相通告自己所处的状态。**正常状态**：

| 状态 | 含义 |
|---|---|
| **STARTUP** | 成员刚启动、MongoDB 正在**加载副本集配置**时的状态。配置加载完成后转入 STARTUP2 |
| **STARTUP2** | 贯穿整个 initial sync 过程（通常只需几秒）。成员 fork 出几个线程处理复制和选举，然后转入 RECOVERING |
| **RECOVERING** | **成员运行正常，但不可用于读**。常见于：① 启动时所有成员都要先做若干合法性检查才能接受读，因此**启动时都会短暂经过此态**；② `compact` 等长耗时操作；③ 响应 `replSetMaintenance` 命令；④ **落后太多追不上**（一般是需要 resync 的失败态 —— 之所以不进 error 态，是「抱着希望」等某个 oplog 足够长的成员上线把它救回来） |
| **ARBITER** | arbiter 的专用状态，正常运行时**永远**应处于此态 |

**问题/异常状态**：

| 状态 | 含义 |
|---|---|
| **DOWN** | 成员原本在线，后来变为不可达。注意：**被报为 down 的成员可能其实还活着**，只是因网络问题不可达 |
| **UNKNOWN** | 某成员**从未**成功触达过另一个成员，因此不知道对方状态 → 一般说明对方宕机，或两者之间存在网络问题 |
| **REMOVED** | 已从集合中移除的成员所处的状态。**若被重新加回集合，会转回它的「正常」状态** |
| **ROLLBACK** | 正在回滚数据（见下节）。回滚结束时 → **RECOVERING** → secondary |

#### Elections（p277）

**触发条件**：成员**无法触达 primary**，且它自身**有资格成为 primary**。

**流程**：

1. 参选成员向**它能触达的所有成员**发出通知。
2. 收到通知的成员可能知道它不适合当 primary（**它复制落后**、或**存在一个它触达不到的、实际还活着的 primary**）→ **投反对票**。
3. 若没有反对理由 → 投赞成票。
4. 参选者获得**集合多数派的选票** → 选举成功 → 转入 **PRIMARY** 态。
5. **未获多数** → 仍是 secondary，**稍后可能再次尝试**成为 primary。

**primary 保持 primary 的边界**：直到 ① 无法触达多数派成员、② 宕机、③ 被 step down、④ 集合被 reconfigure。

> [!note] 选举耗时（p278，重要数值）
> - **健康网络 + 多数服务器在线**：成员**最多 2 秒**发现 primary 挂了（因为心跳间隔是 2 秒），随后**立即发起选举，选举本身只需几毫秒**。
> - **非理想情况**（网络问题、或服务器过载导致响应太慢）：**选举可能耗时更久 —— 甚至长达几分钟**。

#### Rollbacks（p277）

**成因**：上一节的选举机制意味着 —— 如果 primary 做了一次写、在 secondary 来得及复制它之前就挂了，那么**下一个被选出的 primary 可能并没有这次写**。

**场景推演（图 11-2 ~ 11-5）**：两个数据中心，DC1 有 1 个 primary + 1 个 secondary，DC2 有 3 个 secondary → 两个 DC 之间发生网络分区 → DC1 已经做到 op 126 但还没复制到 DC2 → DC2 的 3/5 仍能构成多数派，其中一个当选新 primary 并开始接受自己的写 → 网络修复后，DC1 的服务器想从 op 126 开始同步却**找不到它** → 触发 **rollback**。

> [!info] 建议复习原书图表：第 278-279 页 - 图 11-2 / 11-3 / 11-4 / 11-5
> 核心结论：**回滚点 = 两份 oplog 的最后一个公共点（common point）**。图 11-5 中 A 在把 op 126−128 复制出去之前就崩了，而 B 已经拥有更新的操作 → **A 必须回滚掉这 3 条操作才能恢复同步**。

**rollback 的实际动作**：

1. 遍历自己 oplog 中待回滚的操作，把**每条操作所影响文档的「自己这一份版本」**写到数据目录下 **`rollback` 目录**中的一个 **`.bson` 文件**里（例如 op 126 是一次 update，就把被 126 更新的文档写进 `<collectionName>.bson`）。
2. 然后**从当前 primary 拷贝该文档的版本**来覆盖自己。

**典型 rollback 日志（值得认脸）**：

```
Fri Oct  7 06:30:35 [rsSync] replSet syncing to: server-1
Fri Oct  7 06:30:35 [rsSync] replSet our last op time written: Oct  7 06:30:05:3
Fri Oct  7 06:30:35 [rsSync] replset source's GTE: Oct  7 06:30:31:1
Fri Oct  7 06:30:35 [rsSync] replSet rollback 0
Fri Oct  7 06:30:35 [rsSync] replSet ROLLBACK
Fri Oct  7 06:30:35 [rsSync] replSet rollback 1
Fri Oct  7 06:30:35 [rsSync] replSet rollback 2 FindCommonPoint
Fri Oct  7 06:30:35 [rsSync] replSet info rollback our last optime:   Oct  7 06:30:05:3
Fri Oct  7 06:30:35 [rsSync] replSet info rollback their last optime: Oct  7 06:30:31:2
Fri Oct  7 06:30:35 [rsSync] replSet info rollback diff in end of log times: -26 seconds
Fri Oct  7 06:30:35 [rsSync] replSet rollback found matching events at Oct  7 06:30:03:4118
Fri Oct  7 06:30:35 [rsSync] replSet rollback findcommonpoint scanned : 6
Fri Oct  7 06:30:35 [rsSync] replSet rollback 3 fixup
Fri Oct  7 06:30:35 [rsSync] replSet rollback 3.5
Fri Oct  7 06:30:35 [rsSync] replSet rollback 4 n:3
Fri Oct  7 06:30:35 [rsSync] replSet minvalid=Oct  7 06:30:31 4e8ed4c7:2
Fri Oct  7 06:30:35 [rsSync] replSet rollback 4.6
Fri Oct  7 06:30:35 [rsSync] replSet rollback 4.7
Fri Oct  7 06:30:35 [rsSync] replSet rollback 5 d:6 u:0
Fri Oct  7 06:30:35 [rsSync] replSet rollback 6
Fri Oct  7 06:30:35 [rsSync] replSet rollback 7
Fri Oct  7 06:30:35 [rsSync] replSet rollback done
Fri Oct  7 06:30:35 [rsSync] replSet RECOVERING
Fri Oct  7 06:30:36 [rsSync] replSet syncing to: server-1
Fri Oct  7 06:30:36 [rsSync] replSet SECONDARY
```

- 本例中公共点在 **26 秒前**（`-26 seconds`）；`rollback 5 d:6 u:0` 表示本次回滚涉及 **6 个 delete、0 个 update**；结束后 → RECOVERING → 正常同步 → SECONDARY。

**把回滚掉的写重新应用到当前 primary 的标准三步流程**：

```bash
# 1) 用 mongorestore 把回滚文件装载到一个临时集合
$ mongorestore --db stage --collection stuff \
    /data/db/rollback/important.stuff.2018-12-19T18-27-14.0.bson
```

```javascript
// 2) 用 shell 检查这些文档，与它们原来所属集合的当前内容做比对
//    例：回滚成员上建的是"普通"索引，而当前 primary 上建的是唯一索引
//    → 你要确认回滚数据里没有重复值，若有先解决掉

// 3) 暂存集合里的文档版本满意后，灌回主集合
> staging.stuff.find().forEach(function(doc) {
...     prod.stuff.insert(doc);
... })
```

> [!warning] 合并策略因集合类型而异（p280）
> - **只插入（insert-only）的集合**：可以把回滚文档**直接**装载回集合。
> - **有 update 的集合**：合并回滚数据时**必须更加小心**（否则会重复或冲突）。

> [!warning] 别乱改 votes（p280，原文点名的「最常被误用的成员配置项」）
> **操纵每个成员的票数几乎永远不是你想要做的事，而且会导致大量 rollback**（这正是上一章的成员配置选项清单里刻意不列它的原因）。
> **除非你已经准备好应付频繁的 rollback，否则不要改票数。**

##### When Rollbacks Fail（p281）

| 版本 | 限制 |
|---|---|
| **MongoDB 4.0 之前** | 待回滚数据 **> 300 MB**，或需回滚的操作跨度**约 30 分钟以上** → rollback 会失败 → **必须 resync 那个卡在 rollback 的节点** |
| **MongoDB 4.0 及以后** | **对可回滚的数据量不再设任何上限** |

**最常见的成因**：secondary 大面积滞后 + primary 宕机 → 其中一个 secondary 当选，它缺失老 primary 上的大量操作。

**根本对策**：**尽最大努力让 secondary 保持最新**。

> [!question] 第 11 章自测
> 1. oplog 存在哪个库、是什么类型的集合？为什么删 100 万个文档会产生 100 万条 oplog 条目？
> 2. initial sync 的 6 个步骤是什么？为什么它可能毁掉同步源的工作集？
> 3. secondary 在哪些情况下「不能」选某个成员作为同步源？
> 4. 心跳间隔、primary 自我降级条件、选举耗时各是多少？
> 5. STARTUP / STARTUP2 / RECOVERING / DOWN / UNKNOWN / REMOVED 分别在什么场景出现？
> 6. rollback 的公共点怎么找？回滚文件落在哪、什么格式？手工重新应用的三步是什么？
> 7. 4.0 之前 rollback 失败的阈值是什么？votes 为什么不能乱改？

---

### 第 12 章 Connecting to a Replica Set from Your Application（p283）

> [!abstract] 本章主线
> 从**驱动（driver）视角**看复制：连接与故障转移 → 用 writeConcern 等待复制 → 用 read preference 把读路由到正确的成员。
> 一句话：**写用 writeConcern 换持久性，读用 read preference 换延迟/可用性 —— 二者都在牺牲一致性。**

> [!tip] 本章覆盖
> ① 连接与 failover 如何工作 ② 写操作时等待复制 ③ 把读路由到正确的成员

#### Client−to−Replica Set Connection Behavior（p283）

**默认行为**：驱动**连接 primary 并把所有流量路由给它**。应用可以像在对一个 standalone 服务器一样读写，而副本集在后台悄悄维持着热备。

**seed list（种子列表）**：

```javascript
"mongodb://server-1:27017,server-2:27017,server-3:27017"
```

| 要点 | 说明 |
|---|---|
| 是什么 | 就是一个**服务器地址列表** |
| 要列全吗 | **不需要列出所有成员**（列全也可以）。驱动连上种子后，会**从它们发现其他成员** |
| 怎么用 | 用驱动里的 `MongoClient` 类（或等价物）并提供 seed list |

> [!note] 提高弹性的推荐做法（p284）
> 还应使用 **DNS Seedlist Connection Format**（`mongodb+srv://`）来指定应用如何连接副本集。
> **好处：承载 MongoDB 成员的服务器可以在轮换中被更换，而无需重新配置客户端（尤其是它们的连接串）。**

**SDAM 规范**：所有 MongoDB 驱动都遵循 **server discovery and monitoring（SDAM）** 规范：

- **持续监控**副本集**拓扑**，检测应用访问各成员能力的变化；
- 同时维护**哪个成员是 primary** 的信息。

**primary 宕机期间的行为**：

- 驱动会自动找到新 primary（一旦选出），并**尽快**把请求路由过去；
- **但在没有可触达 primary 的这段时间里，应用无法执行写操作**；
- 无 primary 的时间可能很短（选举中），也可能很长（没有可当选的成员）；
- **默认情况下，这段时间内驱动不处理任何请求 —— 读和写都不处理**；
- 必要时可以配置驱动用 secondary 处理读请求。

> [!warning] 没有驱动能把选举过程「完全隐藏」起来（p284）→ 重试策略是必答题
> 两个理由：① 驱动**只能在有限时间内**掩盖「没有 primary」这件事；② **驱动往往是「因为某个操作失败了」才发现 primary 挂了，这意味着它并不知道 primary 究竟有没有处理这个操作**。
> 这是一个**无法回避的分布式系统根本问题**：到底该在新 primary 上重试？还是假定它在老 primary 上已经成功？还是去新 primary 上查一下？

**三类错误 × 三种重试策略（p284-285，核心推导，用「计数器自增」为例）**：

| 错误类型 | 不重试 | 重试固定 N 次 | **最多重试 1 次** |
|---|---|---|---|
| **瞬时网络错误** | 可能**少计数**（undercount） | 可能**多计数**（overcount，因为第一次其实已成功） | 可能 overcount（配合幂等可消除） |
| **持续性故障**（网络或服务器） | ✅ 正确 | ❌ 纯属浪费 | ✅ 正确 |
| **命令错误**（服务端拒绝，如 not authorized） | ✅ 正确 | ❌ 纯属浪费 | ✅ 正确 |

> [!note] 结论：**最多重试一次**（p285）
> 如果能保证操作是**幂等**的，那么「网络错误最多重试 1 次」就是**唯一能同时较好应对这三类错误**的策略。

**retryable writes（可重试写入）**：

- **自 MongoDB 3.6 起，服务端和所有 MongoDB 驱动都支持** `retryable writes` 选项。
- 开启后驱动**自动遵循「最多重试一次」策略**：
  - **命令错误** → 直接返回给应用，交由客户端处理；
  - **网络错误** → 在一段**足以容纳正常情况下一次 primary 选举**的延迟后，重试一次。
- **实现原理（关键）**：服务端为**每个写操作维护一个唯一标识符**，因此**能识别出驱动正在重试一个已经成功过的命令** —— 它不再重复应用该写，而是直接返回「该写已成功」的消息，从而消除瞬时网络问题带来的重复写。

#### Waiting for Replication on Writes（p285）

**问题场景**：应用发一次写到 primary，**收到确认后 primary 立刻崩溃**，还没来得及复制到任何 secondary → 应用以为能访问这次写，但集合当前成员里**没有它的副本** → 某个 secondary 后来当选并接受新写 → 老 primary 回来后发现「自己有、当前 primary 没有」的写 → 这些操作**被撤销并写进特殊的 rollback 文件**，必须人工应用到当前 primary。**MongoDB 无法自动应用它们，因为它们可能与崩溃之后发生的其他写冲突。**

- 对很多应用（例如博客，回滚一两条读者评论）**不是问题**；
- 对另一些应用，**任何写被回滚都不可接受**。

**解法：writeConcern（自 MongoDB 2.6 起与写操作集成）**：

```javascript
try {
   db.products.insertOne(
       { "_id": 10, "item": "envelopes", "qty": 100, type: "Self-Sealing" },
       { writeConcern: { "w" : "majority", "wtimeout" : 100 } }
   );
} catch (e) {
   print (e);
}
```

| 结果 | 返回值 / 说明 |
|---|---|
| 成功 | `{ "acknowledged" : true, "insertedId" : 10 }` —— **但服务端要等到该写已复制到多数派成员后才响应** |
| 超时 | `WriteConcernError({ "code" : 64, "errInfo" : { "wtimeout" : true }, "errmsg" : "waiting for replication timed out" })` |

> [!note] 为什么 `w: majority` 能杜绝回滚（p286-287）
> **write concern majority + 副本集选举协议**共同保证：发生 primary 选举时，**只有与「已被确认的写」保持同步的 secondary 才能被选为 primary**（成员必须足够新才能当选）。
> 反过来，若应用**没收到**确认或收到错误，它就知道要重试 —— 因为该写在 primary 崩溃前没有传播到多数派。
> 加上 `wtimeout`，你还得到一个**可调参数**，能在应用层**发现并标记长时间运行的写**。

##### Other Options for “w”（p287）

```javascript
db.products.insertOne(
    { "_id": 10, "item": "envelopes", "qty": 100, type: "Self-Sealing" },
    { writeConcern: { "w" : 2, "wtimeout" : 100 } }
);
```

| 取值 | 含义 |
|---|---|
| `"w" : "majority"` | 复制到**多数派** |
| `"w" : n`（数字） | 等待 **n 个成员**（**包含 primary**）持有该写 |
| `"w" : 1` | **等价于完全不传 `"w"`** —— 只检查该写是否在 primary 上成功 |
| 想让 **n 个 secondary** 收到 | 必须设 **`"w" : n+1`**（因为数字含 primary） |

> [!warning] 用字面数字的缺点（p287）
> **副本集配置一变，你的应用就得跟着改。** 用 `"majority"` 则不需要。

#### Custom Replication Guarantees（p287）

**动机**：写到多数派被视为「安全」。但有些集合要求更复杂 —— 例如**每个数据中心至少一台服务器**，或**非隐藏成员的多数派**。副本集允许你创建**自定义规则**，传给 `getLastError` 来保证复制到你需要的任意服务器组合。

**三步通用配方（p289，必背）**：

1. **给成员打 tag**：分配 key/value 对。**key 描述分类维度**（如 `"data_center"` / `"region"` / `"serverQuality"`）；**value 决定该服务器在该维度下属于哪个组**（如 `"us-east"` / `"us-west"` / `"aust"`）。
2. **基于分类创建规则**：规则形如 `{"name" : {"key" : number}}` —— 含义是**至少要有来自 number 个不同组的、每组至少一台服务器确认了写，才算成功**。例如 `{"twoDCs" : {"data_center" : 2}}`。
3. **在 `getLastErrorModes` 中使用该规则**。

> [!note] 术语考古（p288）
> `getLastErrorModes` 这个名字是**历史遗留**：**在 MongoDB 2.6 之前**，应用是用一个叫 `getLastError` 的方法来指定写关注的。
> 规则名 `name` 应当**描述这条规则做什么**，因为**客户端调用时会用到这个名字**。

##### Guaranteeing One Server per Data Center（p287）

**动机**：**数据中心之间的网络问题远比数据中心内部常见**，而且**整个数据中心失联**的可能性也高于「等量服务器分散在多个 DC 各自出事」。因此值得为写加一点 DC 相关逻辑：**在确认写成功之前保证每个 DC 都拿到了一份** → 万一「刚写完就整个 DC 掉线」，其他每个 DC 都至少有**一份本地副本**。

```javascript
// 第一步：按数据中心给成员打 tag
> var config = rs.config()
> config.members[0].tags = {"dc" : "us-east"}
> config.members[1].tags = {"dc" : "us-east"}
> config.members[2].tags = {"dc" : "us-east"}
> config.members[3].tags = {"dc" : "us-east"}
> config.members[4].tags = {"dc" : "us-west"}
> config.members[5].tags = {"dc" : "us-west"}
> config.members[6].tags = {"dc" : "us-west"}
```

```javascript
// 第二步：在 config.settings 里加规则（number=2 → 两个 DC 各至少一台）
> config.settings = {}
> config.settings.getLastErrorModes = [{"eachDC" : {"dc" : 2}}]
> rs.reconfig(config)
```

```javascript
// 第三步：应用里使用这条规则
db.products.insertOne(
    { "_id": 10, "item": "envelopes", "qty": 100, type: "Self-Sealing" },
    { writeConcern: { "w" : "eachDC", wtimeout : 1000 } }
);
```

| 细节 | 说明 |
|---|---|
| `"tags"` 的类型 | 一个 **object**，**每个成员可以有多个 tag**。例如一台 us-east 的「高质量」服务器：`{"dc": "us-east", "quality" : "high"}` |
| 规则里的 `key` | 就是 tag 中的 key，本例中是 `"dc"` |
| 规则里的 `number` | **永远表示「至少来自 number 个组，且每组至少一台」** |
| `getLastErrorModes` 的位置 | 副本集配置的 **`"settings"` 子对象**中（该子对象里还有几个集合级别的可选设置） |

> [!note] 规则的价值 = 对应用开发者的抽象（p289）
> 开发者**不需要知道 `eachDC` 里具体有哪些服务器**就能使用这条规则；而且**规则改了应用也不用改** —— 你可以加一个数据中心、或换掉集合成员，应用完全无感知。

##### Guaranteeing a Majority of Nonhidden Members（p288）

**场景**：hidden 成员某种程度上是「二等公民」—— 你永远不会故障转移到它，它也肯定不接读。所以你可能只关心**非隐藏成员**收到了写，hidden 成员让它们自己慢慢追。

```javascript
// 5 个成员 host0~host4，其中 host4 是 hidden member
> var config = rs.config()
> config.members[0].tags = [{"normal" : "A"}]
> config.members[1].tags = [{"normal" : "B"}]
> config.members[2].tags = [{"normal" : "C"}]
> config.members[3].tags = [{"normal" : "D"}]
// 注意：hidden 的 host4 不给 tag
> config.settings.getLastErrorModes = [{"visibleMajority" : {"normal" : 3}}]
> rs.reconfig(config)
```

```javascript
db.products.insertOne(
    { "_id": 10, "item": "envelopes", "qty": 100, type: "Self-Sealing" },
    { writeConcern: { "w" : "visibleMajority", wtimeout : 1000 } }
);
```

- 目标：**host0、host1、host2、host3 这 4 台非隐藏成员中至少 3 台**持有该写。

> [!warning] 原文写法不一致标注（p288）
> 本小节给成员打 tag 时写作 **`tags = [{"normal" : "A"}]`（数组形式）**，而上一小节写作 **`tags = {"dc" : "us-east"}`（对象形式）**；原文在上一小节刚明确说过 *「`tags` 字段是一个 object」*。
> **两处写法互相矛盾，疑为原文笔误。** 此处按原文如实呈现，不做改写；实际配置时请按官方语义把 `tags` 写成对象。

##### Creating Other Guarantees（p289）

- 能创建的规则**没有限制**，但**永远是那两步**：打 tag → 建规则。
- 例：`{"twoDCs" : {"data_center" : 2}}` = **被打了 tag 的数据中心中，至少两个 DC 各有一台确认**，写才算成功。

> [!warning] 复杂度警告（p290，原文给出的明确建议）
> 规则是**极其强大**的复制配置手段，但**理解起来和搭建起来都很复杂**。
> **除非你有相当复杂的复制需求，否则老老实实 sticking with `"w" : "majority"` 就已经非常安全了。**

#### Sending Reads to Secondaries（p290）

**默认**：驱动把所有请求路由到 primary。可以通过在驱动里设置 **read preference** 指定查询应发给哪类服务器。

> [!warning] 本章最响的一句忠告（p290）
> **把读请求发给 secondary 通常是个坏主意。** 只有一些特定场景下才说得通，一般而言你应当把**所有流量都发给 primary**。
> 如果你正在考虑从 secondary 读，**务必非常仔细地权衡利弊之后**再允许它。

##### Consistency Considerations（p290）

| 论点 | 说明 |
|---|---|
| 强一致读不能走 secondary | secondary 通常只比 primary 落后几毫秒，但**没有任何保证**：因负载、错误配置、网络错误等，**可能落后几分钟、几小时、甚至几天** |
| 客户端库**无法判断** secondary 有多新 | 于是客户端会**很开心地把查询发给远远落后的 secondary** |
| 把 secondary 从客户端读中隐藏 | **可以做，但是一个手工流程** |
| **读自己的写**（read-your-writes） | 若应用插入一个文档后立刻查询并希望查到它，**不要**把读发给 secondary（除非该写用 `"w"` 等到了复制到**所有** secondary） |
| 根因 | **客户端发起请求的速度，可以快过复制拷贝操作的速度** |

- 要保证强一致 → read preference 设为 **`primary`**（或干脆不管，因为它就是默认值）。
- **没有 primary 时查询会报错** → 应用在 failover / 网络分区期间无法查询。若你的应用能承受这段停机、或者**绝对不能接受陈旧数据**，这是可接受的选择。

##### Load Considerations（p291）

**典型错误用法**：用 secondary 分摊读负载。例：每台服务器只能扛 **10,000 queries/second**，你需要扛 **30,000** → 建几个 secondary 分摊。

> [!warning] 死亡螺旋推演（p291，值得完整复述）
> 1. 建一个 **4 成员**副本集来扛 30,000 读（其中一个配成 **nonvoting，以防止选举出现平票**）—— 每个 secondary 都远低于其最大负载，系统完美运行。
> 2. **直到其中一个 secondary 崩溃。**
> 3. 现在**剩下的每个成员都在按 100% 的最大负载**工作。
> 4. 你要重建崩溃的成员 → 它可能需要**从其他某台服务器拷贝数据** → 把剩下的服务器压垮。
> 5. **过载的服务器性能更差** → 集合总容量进一步下降 → 其他成员被迫承担更多负载 → 它们也变慢 → **死亡螺旋（death spiral）**。
> 6. 过载还会**拖慢复制**，让剩下的 secondary 落后 → 你同时面临**一个成员宕机 + 一个成员滞后**，一切都不堪重负、毫无腾挪空间。

**「我算得更准就行」的反驳**：就算你很清楚每台服务器能扛多少、改用了 5 台而不是 4 台、并且只损失了你预期的那几台 —— **你仍然要在其他服务器承受更大压力的情况下收拾残局**。

> [!note] 正确解法
> **更好的选择是用 [[分片]]（sharding）来分摊负载** —— 见第 14 章。

##### Reasons to Read from Secondaries（p291）

**五种 read preference 对照表**：

| read preference | 行为 | 适用场景 |
|---|---|---|
| **`primary`** | 只发给 primary；**没有 primary 就报错** | 需要强一致 / 读自己的写 |
| **`primaryPreferred`** | 优先 primary，primary 挂了就临时走 secondary（= **集合失去 primary 时的临时只读模式**） | **把读分发到 secondary 最常见的正当理由** |
| **`secondary`** | **总是**发给 secondary；**没有可用 secondary 就报错**，而不是退回 primary | 完全不在乎陈旧数据、只想把 primary 留给写的应用。**对数据陈旧性有任何顾虑就不推荐** |
| **`secondaryPreferred`** | 有 secondary 就发 secondary；没有就发给 primary | 同上，但更宽容（不会报错） |
| **`nearest`** | 按**从驱动到各成员的平均 ping 时间**，路由到**最低延迟**的成员 | 低延迟读 |

**`nearest` 的取舍（p292）**：

- 若应用需要**在多个数据中心以低延迟访问同一份文档**，这是**唯一**能做到的办法。
- 但若你的文档更偏**位置相关**（这个 DC 的应用服务器要低延迟访问其中一部分数据，另一个 DC 的应用服务器要低延迟访问另一部分）→ **这件事应该用 [[分片]] 来做**。
- **若你的应用同时要求低延迟读和低延迟写，就必须用分片** —— 因为**副本集只允许在一个位置写入**（primary 在哪就写在哪）。

**权衡的本质（p292）**：

- 从「可能还没复制完全部写的成员」上读 → **你必须愿意牺牲一致性**；
- 或者反过来 → **牺牲写速度**（等到写复制到所有成员）。

**其他正当理由 —— 读负载与写负载截然不同**：

- 有时读负载和写负载差异极大（你读的数据和你写的数据完全不是一批）。你可能想要**几十个用于离线处理的索引**，而这些索引你不想建在 primary 上。
- 可以为这个用途建一个**索引与 primary 不同的** secondary。
- 这种用法应当**从驱动直接建立到该 secondary 的连接**，而**不要使用副本集连接**。

> [!note] 可以混用（p292）
> 某些读必须来自 primary → 用 `primary`；某些读可以接受不是最新数据 → 用 `primaryPreferred`；某些请求**低延迟优先于一致性** → 用 `nearest`。**按请求分别设定，组合使用。**

> [!question] 第 12 章自测
> 1. 驱动默认把流量发到哪？seed list 需要列全成员吗？SDAM 规范做哪两件事？
> 2. 为什么「最多重试一次」是最优策略？retryable writes 从哪个版本开始？服务端靠什么识别重复的重试？
> 3. `w: 2` 包含 primary 吗？想让 3 个 secondary 收到该写应设成几？`w: 1` 等价于什么？
> 4. `w: majority` 为什么能杜绝回滚？超时错误的 code 与 errmsg 是什么？
> 5. 自定义复制规则的两步是什么？`{"eachDC" : {"dc" : 2}}` 里的 2 到底指什么？
> 6. 五种 read preference 各自的行为？哪些在「没有可用成员」时会报错？
> 7. 「用 secondary 分摊读负载」为什么会引发死亡螺旋？正确的扩容手段是什么？

---

### 第 13 章 Administration（p293）

> [!abstract] 本章主线
> 副本集的**运维手册**：单机（standalone）维护模式 → 配置改法（增删成员、大集合、强制重配）→ 手工操纵成员状态 → 监控复制（status / 复制图 / lag / oplog 扩容）→ 建索引 → 低成本复制方案。
> 一句话：**所有"不能在线上跑"的活，都在 standalone 模式下干；所有配置改动，都必须经 `rs.reconfig()`。**

> [!tip] 本章覆盖
> ① 对单个成员做维护 ② 在各种情形下配置集合 ③ 获取 oplog 信息并调整其大小 ④ 一些更" exotic"的集合配置 ⑤ 从 master/slave 转换到副本集

#### Starting Members in Standalone Mode（p293）

**为什么需要**：很多维护任务**不能在 secondary 上做**（因为涉及写），也**不应该在 primary 上做**（会影响应用性能）。因此本章后续小节频繁提到「以 standalone 模式启动服务器」—— 即**临时**把它重启成一个 standalone 服务器，而不是副本集成员。

**操作步骤**：

```javascript
// 1) 先看清它现在的启动参数
> db.serverCmdLineOpts()
{
    "argv" : [ "mongod", "-f", "/var/lib/mongod.conf" ],
    "parsed" : {
        "replSet": "mySet",
        "port": "27017",
        "dbpath": "/var/lib/db"
    },
    "ok" : 1
}
```

```javascript
// 2) 从 mongo shell 关闭它
> db.shutdownServer()
```

```bash
# 3) 在 OS shell（如 bash）里，换一个端口、去掉 replSet 参数重启
$ mongod --port 30000 --dbpath /var/lib/db
```

| 三个关键改动 | 目的 |
|---|---|
| **去掉 `replSet` 选项** | 变成一个普通 standalone mongod，可读可写 |
| **换一个端口（如 30000）** | 不想让集合里其他服务器能联系到它（它们还会去 27017 找它，然后认为它 down 了） |
| **保持 `dbpath` 不变** | 因为你多半正是为了改动这台服务器的数据才这么启动的 |

- 维护完成后，关掉它、用**原始选项**重启 —— 它会自动与集合其余部分同步，补上它"离开"期间错过的所有操作。

#### Replica Set Configuration（p294）

> [!warning] 铁律（p294）
> 副本集配置**永远保存在 `local.system.replset` 集合中的一个文档里**，该文档在**所有成员上相同**。
> **绝不要用 update 去更新这个文档。永远使用 `rs` helper 或 `replSetReconfig` 命令。**

##### Creating a Replica Set（p294）

```javascript
> var config = {
... "_id" : <setName>,
... "members" : [
...     {"_id" : 0, "host" : <host1>},
...     {"_id" : 1, "host" : <host2>},
...     {"_id" : 2, "host" : <host3>}
... ]}
> rs.initiate(config)
```

- **只在一个成员上调用 `rs.initiate()`** —— 收到配置的那个成员会把配置传给其他成员。

> [!warning] 一定要显式传 config（p295，原文警示框）
> **你应该总是给 `rs.initiate()` 传一个 config 对象。** 如果不传，MongoDB 会尝试**自动为一个"单成员副本集"生成配置** —— 它可能**用不到你想要的 hostname**，也可能**没把集合配置正确**。

##### Changing Set Members（p295）

**加入新成员的前提**：它要么**数据目录是空的**（→ 会执行 initial sync），要么**已有从其他成员拷来的一份数据**（见第 23 章备份与恢复）。

```javascript
> rs.add("spock:27017")                                        // 简单形式
> rs.add({"host" : "spock:27017", "priority" : 0, "hidden" : true})  // 复杂成员配置
> rs.remove("spock:27017")                                     // 按 "host" 字段移除
```

**reconfig 时改成员设置的四条限制（必背）**：

| 限制 | 说明 |
|---|---|
| ❶ | **不能改成员的 `"_id"`** |
| ❷ | **不能把「你正在发送 reconfig 的那个成员」（通常是 primary）的 priority 设为 0** |
| ❸ | **不能把 arbiter 变成非 arbiter，反之亦然** |
| ❹ | **不能把成员的 `"buildIndexes"` 字段从 `false` 改成 `true`** |

> [!note] 值得注意：**`"host"` 字段是可以改的。**
> 如果你一开始把 host 写错了（比如用了公网 IP 而不是内网 IP），后面可以直接改回正确 IP。

```javascript
> var config = rs.config()
> config.members[0].host = "spock:27017"
spock:27017
> rs.reconfig(config)
```

- **通用套路**：`rs.config()` 取配置 → 改任意部分 → `rs.reconfig(新配置)` 重配集合。**改任何其他选项都适用。**

##### Creating Larger Sets（p296）

| 上限 | 数值 | 原因 |
|---|---|---|
| 成员总数 | **50** | — |
| **投票成员** | **7** | 减少"每个人都要给其他人发心跳"所需的网络流量，并**限制选举耗时** |

- 若集合超过 7 个成员，**每个多余的成员都必须被赋予 0 票**：

```javascript
> rs.add({"_id" : 7, "host" : "server-7:27017", "votes" : 0})
```

- 这会**阻止这些成员在选举中投赞成票**。

##### Forcing Reconfiguration（p296）

**场景**：你**永久性地失去了多数派**，却想在没有 primary 的情况下重配集合。这有点棘手，因为通常 reconfig 是发给 primary 的。

```javascript
> rs.reconfig(config, {"force" : true})   // 连到某个 secondary 上执行
```

| 要点 | 说明 |
|---|---|
| 仍然要合法 | **强制重配遵循与正常重配相同的规则** —— 你仍必须发送一个合法、格式正确的配置。**`force` 选项不允许非法配置，它只是允许一个 secondary 接受 reconfig。** |
| **版本号会跳变** | 强制重配会把副本集的 `"version"` 号**抬升一大截 —— 你可能看到它跳了几万甚至几十万。这是正常的**，目的是防止版本号冲突（以防网络分区两侧各发生一次 reconfig）。 |
| 传播条件 | secondary 收到重配后会更新自己的配置并传给其他成员；但**只有当其他成员认为发送方是它们当前配置里的成员时，它们才会接受这次变更。** |
| 主机名改变的两种对策 | ① 若**部分**成员改了 hostname → 从一个**保留旧 hostname** 的成员上强制重配；② 若**所有**成员都换了 hostname → 逐个关闭成员、**以 standalone 模式启动、手工改它的 `local.system.replset` 文档**、再重启。 |

#### Manipulating Member State（p297）

> [!note] 重要提醒（p297）
> 有多种手工改变成员状态的方式（用于维护或应对负载）。
> 但**没有任何办法强制一个成员成为 primary** —— 除非你把集合配置得当，也就是**给该成员的 priority 设得高于集合中所有其他成员**。

##### Turning Primaries into Secondaries（p297）

```javascript
> rs.stepDown()      // 让 primary 降级
> rs.stepDown(600)   // 10 minutes
```

| 要点 | 说明 |
|---|---|
| 默认时长 | 使 primary 降级为 **SECONDARY 状态 60 秒** |
| 到期行为 | 若这段时间内**没有别的 primary 被选出**，它**可以再次尝试参选** |
| 自定义时长 | 传入秒数即可，如 `rs.stepDown(600)` = 10 分钟 |

##### Preventing Elections（p297）

**场景**：你要在 primary 上做维护，但**不希望**期间任何有资格的成员变成 primary。

```javascript
> rs.freeze(10000)   // 在每个"其他成员"上执行；参数是保持 secondary 的秒数
> rs.freeze(0)       // 提前做完维护 → 解冻
```

- 解冻后，该成员**可以**发起/参与选举（如果它选择这么做）。
- **`rs.freeze(0)` 也可以用来解冻已经被 step down 的 primary。**

#### Monitoring Replication（p297）

- 重要的是能监控集合状态：**不只是所有成员是否在线，还包括它们处于什么状态、复制有多新。**
- 可用命令：Atlas、Cloud Manager、Ops Manager（见第 22 章）等托管服务与管理工具也提供复制监控机制与关键复制指标仪表盘。
- **很多复制问题是瞬时的**（某台服务器刚刚连不上另一台，现在又能连上了）。**发现这类问题最简单的办法是看日志** —— 确保**你知道日志存在哪（并且确实在被写入）**，而且你能访问它们。

##### Getting the Status（p298）

**最有用的命令之一：`replSetGetStatus`（shell helper 是 `rs.status()`）** —— 从**你运行它的那个成员的视角**，获取集合中每个成员的当前信息。

```javascript
> rs.status()
   "set" : "replset",
   "date" : ISODate("2019-11-02T20:02:16.543Z"),
   "myState" : 1,
   "term" : NumberLong(1),
   "heartbeatIntervalMillis" : NumberLong(2000),
   "optimes" : {
         "lastCommittedOpTime" : { "ts" : Timestamp(1478116934, 1), "t" : NumberLong(1) },
         "readConcernMajorityOpTime" : { "ts" : Timestamp(1478116934, 1), "t" : NumberLong(1) },
         "appliedOpTime" : { "ts" : Timestamp(1478116934, 1), "t" : NumberLong(1) },
         "durableOpTime" : { "ts" : Timestamp(1478116934, 1), "t" : NumberLong(1) }
      },
   "members" : [
      {
            "_id" : 0,
            "name" : "m1.example.net:27017",
            "health" : 1,
            "state" : 1,
            "stateStr" : "PRIMARY",
            "uptime" : 269,
            "optime" : { "ts" : Timestamp(1478116934, 1), "t" : NumberLong(1) },
            "optimeDate" : ISODate("2019-11-02T20:02:14Z"),
            "infoMessage" : "could not find member to sync from",
            "electionTime" : Timestamp(1478116933, 1),
            "electionDate" : ISODate("2019-11-02T20:02:13Z"),
            "configVersion" : 1,
            "self" : true
      },
      {
            "_id" : 1,
            "name" : "m2.example.net:27017",
            "health" : 1,
            "state" : 2,
            "stateStr" : "SECONDARY",
            "uptime" : 14,
            "optime" : { "ts" : Timestamp(1478116934, 1), "t" : NumberLong(1) },
            "optimeDurable" : { "ts" : Timestamp(1478116934, 1), "t" : NumberLong(1) },
            "optimeDate" : ISODate("2019-11-02T20:02:14Z"),
            "optimeDurableDate" : ISODate("2019-11-02T20:02:14Z"),
            "lastHeartbeat" : ISODate("2019-11-02T20:02:15.618Z"),
            "lastHeartbeatRecv" : ISODate("2019-11-02T20:02:14.866Z"),
            "pingMs" : NumberLong(0),
            "syncingTo" : "m3.example.net:27017",
            "configVersion" : 1
      },
      { /* _id : 2, m3.example.net:27017, syncingTo : "m1.example.net:27018", ... */ }
   ],
   "ok" : 1
}
```

**字段释义（p300-301）**：

| 字段 | 含义 |
|---|---|
| **`"self"`** | **只出现在运行 `rs.status()` 的那个成员上**（本例中是 `m1.example.net:27017`） |
| **`"stateStr"`** | 描述服务器状态的字符串（"Member States" 见第 254 页 / 本章上文） |
| **`"uptime"`** | 该成员**可被触达的秒数**；对 `self` 成员则是**自本服务器启动以来的时间**。例中 server-1 是 269 秒，server-2/3 是 14 秒 |
| **`"optimeDate"`** | 各成员 oplog 里的最后一个 optime（**即该成员同步到了哪**）。注意这是**通过心跳上报的状态，所以这里报的 optime 可能有几秒误差** |
| **`"lastHeartbeat"`** | 本服务器**最后一次收到**该成员心跳的时间。若有网络问题或服务器繁忙，可能**远超过 2 秒** |
| **`"pingMs"`** | 到该服务器的心跳耗时**运行平均值**。**用于决定从哪个成员同步** |
| **`"errmsg"`** | 该成员选择在心跳请求中返回的任何状态消息。**往往只是信息性的，并非错误消息** —— 例如 server-3 的 `errmsg` 表示它正在做 initial sync，其中的十六进制数 `507e9a30:851` 是**它要追到哪个时间戳才能完成 initial sync** |

**重叠字段（p301）**：

| 关系 | 说明 |
|---|---|
| `"state"` vs `"stateStr"` | 同一个状态的**内部 ID** 与字符串表示 |
| `"health"` | 只反映该服务器**可达（1）还是不可达（0）**，这一点也由 `"state"/"stateStr"` 体现（不可达时是 UNKNOWN 或 DOWN） |
| `"optime"` vs `"optimeDate"` | 同一个值的两种表示：前者是**自 epoch 起的毫秒数**（`"t" : 135...`），后者是**人类可读日期** |

> [!warning] 视角偏差（p301，原文警示框）
> **这份报告是从「你运行它的那个集合成员」的视角出发的**：由于网络问题，它包含的信息**可能是错误的或过时的**。

##### Visualizing the Replication Graph（p301）

- 在 **secondary** 上运行 `rs.status()` 会出现顶层字段 **`"syncingTo"`** —— 给出该成员正在从哪个主机复制。
- **对集合里每个成员都跑一次 `replSetGetStatus`，就能画出复制图**：

```javascript
> server1.adminCommand({replSetGetStatus: 1})['syncingTo']
server0:27017
> server2.adminCommand({replSetGetStatus: 1})['syncingTo']
server1:27017
> server3.adminCommand({replSetGetStatus: 1})['syncingTo']
server1:27017
> server4.adminCommand({replSetGetStatus: 1})['syncingTo']
server2:27017
```

→ server0 是 server1 的复制源；server1 是 server2 和 server3 的复制源；server2 是 server4 的复制源。

> [!note] 同步源选择算法（p301）
> MongoDB **基于 ping 时间**决定同步源：一个成员给另一个成员发心跳时会**计时**，并保留这些耗时的**运行平均值**。
> 选择同步源时，它找的是**离它最近、且复制进度领先于它**的那个成员 —— **因此不可能出现复制环**（成员只会从 primary 或更靠前的 secondary 复制）。

> [!info] 建议复习原书图表：第 302 页 - 图 13-1 / 图 13-2
> 图 13-1 核心结论：**新 secondary 一般会选择从同一数据中心的成员同步**，从而把 WAN 流量降到最低。
> 图 13-2 核心结论：**自动复制链（chaining）的代价是 —— 链越长，写传播到所有成员的耗时越久**，链上每个 secondary 都会比它"前面"那个更落后一点。

**手工改同步源**：

```javascript
> secondary.adminCommand({"replSetSyncFrom" : "server0:27017"})
```

- 切换同步源**可能需要几秒**；再跑一次 `rs.status()` 应能看到 `"syncingTo"` 变成了 `server0:27017`。
- 该成员（server4）会**继续从 server0 复制**，直到 server0 不可用、或（若 server0 是 secondary）**显著落后于其他成员**。

##### Replication Loops（p302）

**定义**：成员之间互相复制 —— 例如 **A 从 B 同步，B 从 C 同步，C 又从 A 同步**。

**后果**：**复制环里的成员没有一个是 primary**，因此它们**收不到任何新操作可复制，会一路落后**。

> [!warning] 自动选择时本不可能出现复制环（p303）
> 但**你可以用 `replSetSyncFrom` 命令强行造出复制环**。
> **手工改同步目标前请仔细检查 `rs.status()` 的输出，小心别造出环。**
> **`replSetSyncFrom` 命令在你没有选择「严格领先」的成员时会警告你，但它仍然允许你这么做。**

##### Disabling Chaining（p303）

**Chaining（链式复制）**：一个 secondary 从**另一个 secondary**（而非 primary）同步。

```javascript
> var config = rs.config()
> // create the settings subobject, if it does not already exist
> config.settings = config.settings || {}
> config.settings.chainingAllowed = false
> rs.reconfig(config)
```

| 取值 | 行为 |
|---|---|
| `true`（**默认**） | 成员可以自动决定从其他成员同步 |
| `false` | **强制所有成员都从 primary 同步**；**若 primary 不可用，它们会回退到从 secondary 同步** |

##### Calculating Lag（p303）

**Lag（滞后）定义**：secondary 落后多远 = **primary 已执行的最后一个操作的时间戳** 与 **secondary 已应用的最后一个操作的时间戳** 之间的差。

**`rs.printReplicationInfo()` —— primary 的 oplog 概要**：

```javascript
> rs.printReplicationInfo();
    configured oplog size:   10.48576MB
    log length start to end: 3590 secs (1.00hrs)
    oplog first event time:  Tue Apr 10 2018 09:27:57 GMT-0400 (EDT)
    oplog last event time:   Tue Apr 10 2018 10:27:47 GMT-0400 (EDT)
    now:                     Tue Apr 10 2018 10:27:47 GMT-0400 (EDT)
```

- 本例中 oplog 约 **10 MB（10 MiB）**，**只装得下大约 1 小时的操作**。

> [!note] 判断标准（p304）
> **我们希望 log length 至少长到「足够完成一次全量 resync」的时间**。这样就不会出现「secondary 在 initial sync 完成前就掉出 oplog 末端」的情况。
> 上例若是真实部署，**oplog 应该更大**。

> [!warning] log length 的计算口径（p304，原文警示框）
> **log length 是「oplog 填满之后」，取 oplog 中第一条与最后一条操作的时间差算出来的。**
> 如果服务器**刚启动、oplog 里什么都没有**，那么最早那条操作会相当新 → **此时 log length 会很小，尽管 oplog 可能还有大量空闲空间**。
> **这个指标只对「已经运行得足够久、至少把整个 oplog 写过一遍」的服务器才有意义。**

**`rs.printSlaveReplicationInfo()` —— 每个成员的 syncedTo**：

```javascript
> rs.printSlaveReplicationInfo();
source: m1.example.net:27017
    syncedTo: Tue Apr 10 2018 10:27:47 GMT-0400 (EDT)
    0 secs (0 hrs) behind the primary
source: m2.example.net:27017
    syncedTo: Tue Apr 10 2018 10:27:43 GMT-0400 (EDT)
    0 secs (0 hrs) behind the primary
source: m3.example.net:27017
    syncedTo: Tue Apr 10 2018 10:27:39 GMT-0400 (EDT)
    0 secs (0 hrs) behind the primary
```

> [!warning] 幽灵滞后尖刺（p304，反直觉考点）
> **成员的 lag 是相对 primary 计算的，而不是相对「墙上时间（wall time）」。**
> 通常无所谓，但在**极低写入量**的系统上，这会造成**幽灵般的复制滞后「尖刺」**：
> 假设你**每小时才写一次** —— 刚写完、还没被复制前，secondary 看起来**落后了整整一小时**；但它其实能在**几毫秒内**把这一「小时份」的操作追完。监控低吞吐系统时这常引起困惑。

##### Resizing the Oplog（p304）

> [!note] 核心比喻（p304）
> **应当把 primary 的 oplog 理解为你的「维护窗口（maintenance window）」。**
> 如果 primary 的 oplog 只有 1 小时长，那么**出任何问题你都只有 1 小时去修复**，之后 secondary 就会落后太多、必须从零重新同步。
> 因此**一般希望 oplog 能装下几天到一周的数据**，出事时才有喘息空间。

- **坏消息**：**没有什么简单办法能在 oplog 填满之前预知它会是多长。**
- **好消息**：**WiredTiger 存储引擎允许在服务器运行时在线调整 oplog 大小。**

> [!warning] 顺序要求（p305）
> **应当先在每个 secondary 上执行这些步骤；只有这些都改完之后，才能去改 primary。**
> 记住：**每一个有可能成为 primary 的服务器，都应该有足够大的 oplog，以给你一个合理的维护窗口。**

**增大 oplog 的标准四步**：

1. **连接到该副本集成员。** 若启用了认证，务必使用**有权限修改 `local` 数据库**的用户。
2. **确认 oplog 当前大小**：

   ```javascript
   > use local
   > db.oplog.rs.stats(1024*1024).maxSize
   ```

   （以 MB 显示集合大小）

3. **修改该成员的 oplog 大小**：

   ```javascript
   > db.adminCommand({replSetResizeOplog: 1, size: 16000})
   ```

   上面这条把该成员的 oplog 改为 **16 GB（16000 MB）**。

4. **若你是缩小了 oplog**，可能需要运行 `compact` 来回收已分配的磁盘空间。**不应在成员还是 primary 时对其执行 compact。** 详见 MongoDB 文档中的「Change the Size of the Oplog」教程。

> [!warning] 一般不应该缩小 oplog（p305）
> **尽管 oplog 可能有几个月那么长，但通常磁盘空间充裕，而且它并不消耗 RAM 或 CPU 这类宝贵资源。**

##### Building Indexes（p305）

**默认方式及其风险**：把建索引请求发给 primary → primary 正常建索引 → **secondary 在复制到"build index"这条操作时也会建索引**。

> [!warning] 默认方式的致命问题（p305-306）
> 这是**最简单**的建索引方式，但**建索引是资源密集型操作，可能让成员不可用**。
> **如果你的所有 secondary 同时开始建索引，那么集合中几乎每一个成员都会在建索引完成前处于离线状态。**
> （此流程**仅适用于副本集**；分片集群请见 MongoDB 文档中「在分片集群上建索引」的教程。）

> [!warning] 唯一索引必须停写（p306，原文警示框）
> **创建 `"unique"` 索引时，你必须停止对该集合的所有写操作。**
> **如果不停止，你最终可能在副本集各成员之间得到不一致的数据。**

**推荐做法：一次只在一个成员上建索引（五步）**：

1. **关闭**一个 secondary。
2. **以 standalone 服务器**重启它。
3. 在 standalone 服务器上**建索引**。
4. 索引建完后，**以副本集成员身份**重启该服务器。（重启时**需要把命令行选项或配置文件中的 `disableLogicalSessionCacheRefresh` 参数移除**，如果它存在的话。）
5. 对副本集中的**每个 secondary 重复步骤 1~4**。

**此时只剩 primary 没有该索引，两条路可选（选对生产系统影响最小的那条）**：

| 方案 | 做法 | 后果 |
|---|---|---|
| **① 在 primary 上直接建** | 挑一个流量低的"off"时间；也可以临时调整 read preference，把更多负载分流到 secondary | primary 会把建索引操作复制给 secondary，**但它们已经有该索引了，所以对它们来说是 no-op** |
| **② 让 primary step down** | 然后按前面流程的步骤 2~4 处理 | **需要一次 failover**，但**在老 primary 建索引期间你有一个正常运转的 primary**。索引建完后可以把它重新引入集合 |

> [!note] 附加技巧（p306-307）
> 你也可以用这个技术**在某个 secondary 上建与集合其余部分不同的索引**（对离线处理很有用）——
> 但**务必确保这个索引不同的成员永远不可能成为 primary：它的 priority 应该始终为 0。**

> [!warning] 唯一索引的复制陷阱（p307）
> 如果你在建**唯一索引**，要确保 **primary 没有在插入重复值**，或者**先在 primary 上建好索引**。
> 否则 primary 可能正在插入重复值 → 进而在 secondary 上**引发复制错误** → **该 secondary 会自行关闭（shut itself down）**。
> 此时你必须：以 standalone 重启它 → **删掉那个唯一索引** → 再重启。

##### Replication on a Budget（p307）

**场景**：难以搞到**一台以上**的高质量服务器 → 那就弄**一台纯粹用于灾难恢复的 secondary**：更少的 RAM 和 CPU、更慢的磁盘 I/O 等。**好服务器永远是 primary，便宜服务器永远不承载任何客户端流量**（把客户端配置成所有读都发给 primary）。

| 便宜机器上的配置 | 作用 |
|---|---|
| `"priority" : 0` | **你不希望这台服务器 ever 成为 primary** |
| `"hidden" : true` | **你不希望客户端 ever 把读发给这个 secondary** |
| `"buildIndexes" : false` | **可选**，但能**显著降低**这台服务器要承担的负载。**如果你将来需要从这台服务器恢复，就得重建索引。** |
| `"votes" : 0` | **如果你只有两台机器**，把这个 secondary 的 `votes` 设为 0，这样**这台机器宕机时 primary 仍能保持 primary**。**如果你有第三台服务器（哪怕就是你的应用服务器），那就在上面跑一个 arbiter，而不是把 `votes` 设成 0。** |

- 结论：**这让你在不必投资两台高性能服务器的前提下，获得拥有一台 secondary 的安全性与保障。**

> [!question] 第 13 章自测
> 1. 副本集配置存在哪个集合？为什么绝不能用 update 改它？
> 2. 以 standalone 模式启动成员要做哪三处改动（`replSet` / 端口 / `dbpath`）？各自目的？
> 3. reconfig 改成员设置的四条限制是什么？哪些字段可以改？
> 4. 副本集成员总数与投票成员上限各是多少？为什么限制投票成员数？
> 5. 强制重配用什么命令？为什么 version 会跳变几万？
> 6. `rs.stepDown()` 默认多少秒？`rs.freeze(0)` 的两个用途？
> 7. `rs.status()` 里 `self` / `uptime` / `optimeDate` / `lastHeartbeat` / `pingMs` / `errmsg` 分别是什么？
> 8. 什么是 chaining？如何禁用？禁用后 primary 不可用时怎么办？
> 9. lag 是相对什么算的？低写入量系统为什么会出现"幽灵滞后"？
> 10. 在线调整 oplog 大小用什么命令？顺序要求是什么？为什么不应缩小？
> 11. 副本集上"一次只在一个成员建索引"的五步是什么？primary 最后两条路怎么选？
> 12. Replication on a Budget 的四个配置项各起什么作用？有两台机器时 votes 该怎么设、有第三台时呢？

---

## Part IV. Sharding（p309）

> [!abstract] 第四部分主线
> 前面三部分是「怎么把一份数据用好」，第四部分是「**怎么把数据拆开放到很多台机器上**」：第 14 章概念与组件 → 第 15 章配置 → 第 16 章片键选择 → 第 17 章分片运维。
> 一句话：**复制是「多份相同的拷贝」，[[分片]]是「每片存不同的子集」**——这是二者最根本的区别。

### 第 14 章 Introduction to Sharding（p311）

> [!abstract] 本章主线
> 回答三件事：**[[分片]]（sharding）是什么、集群由哪些组件构成、怎么搭一个能跑的集群**，以及分片与应用如何交互的基础。
> 一句话：**mongos 是"目录 + 路由器"，config server 是"大脑"，shard 是真正存数据的一片副本集。**

> [!tip] 本章覆盖
> ① sharding 是什么、集群的组件 ② 如何配置分片 ③ 分片如何与应用交互的基础

#### What Is Sharding?（p311）

**定义**：**sharding（分片）指把数据拆分到多台机器上的过程**；有时也用 **partitioning（分区）** 来描述同一概念。

| 要点 | 说明 |
|---|---|
| 基本原理 | 每台机器放**一个数据子集** → 能存更多数据、扛更大负载 |
| 关键收益 | **不需要更大或更强的机器 —— 只需要更大量的、更弱的机器** |
| 其他用途 | ① 把**访问更频繁的数据**放到**性能更高的硬件**上；② 按**地理位置**拆分数据集，让某个 locale 的用户文档**靠近**最常访问它们的应用服务器 |

**手工分片 vs autosharding**：

| 方式 | 做法 | 缺点 |
|---|---|---|
| **手工分片** | 应用维护到**若干个完全独立的**数据库服务器的连接，自己管理「什么数据存哪台」以及「查哪台把数据取回来」 | **能工作**，但**在集群增删节点、数据分布或负载模式发生变化时难以维护** |
| **autosharding**（MongoDB 支持） | ① 把架构**从应用中抽象掉**；② **简化这类系统的管理** | — |

- MongoDB 让应用**在某种程度上**可以忽略「它并不是在跟一个 standalone MongoDB 服务器对话」这件事；在运维侧，MongoDB **自动在分片间平衡数据**，并让**增删容量**变得更容易。

> [!warning] 分片是配置 MongoDB 最复杂的方式（p312）
> **无论从开发视角还是运维视角都是如此。有非常多元件需要配置和监控，而且数据会在集群中自动移动。**
> **在尝试部署或使用分片集群之前，你应该已经对 standalone 服务器和副本集感到自如。**
> 与副本集一样，**配置和部署分片集群的推荐途径是 MongoDB Ops Manager 或 MongoDB Atlas**：
>
> | 工具 | 何时推荐 |
> |---|---|
> | **Ops Manager** | 你需要**自己掌控**计算基础设施时 |
> | **Atlas** | 你可以把基础设施管理**交给 MongoDB** 时（可选运行在 Amazon AWS / Microsoft Azure / Google Compute Cloud） |

#### Understanding the Components of a Cluster（p312）

**mongos（路由进程）**：

- MongoDB 的分片允许你创建由很多机器（**shard**）组成的集群，并把一个集合**拆分**到它们之上，**每个分片放一个数据子集** → 应用得以**超越 standalone 服务器或副本集的资源上限**。
- 分片的目标之一是：**让一个 2 个、3 个、10 个、乃至数百个分片的集群，对应用看起来就像一台机器。**
- 为把这个细节从应用中藏起来，我们在分片**前面跑一个或多个路由进程，称为 `mongos`**。
- **`mongos` 维护一张"目录表（table of contents）"，告诉它哪个分片包含哪些数据。**
- 应用可以连到这个 router 并**正常地**发请求（图 14-1）。router 知道什么数据在哪个分片上，于是能把请求**转发给合适的分片**；若一个请求产生了多个响应，router 会**收集它们、必要时合并**，再发回给应用。
- **就应用所知，它连的是一个 standalone mongod**（图 14-2）。

> [!warning] 复制 vs 分片（p312，原文警示框，最经典的区分）
> **复制（replication）是在多台服务器上创建你数据的精确副本，因此每一台服务器都是其他每一台服务器的镜像（mirror image）。**
> **相反，每一个分片包含的都是一个不同的数据子集。**
> 很多人搞混这二者 —— 记住这句话就够了。

> [!info] 建议复习原书图表：第 313 页 - 图 14-1 / 图 14-2
> 图 14-1（分片客户端连接）：客户端 → mongos → 多个分片；核心结论是**mongos 这层"目录 + 转发 + 合并"是分片对应用透明的唯一原因**。
> 图 14-2（非分片客户端连接）：客户端 → 单个 mongod。两图对比的结论：**应用侧的拓扑完全一样，差异全在 mongos 后面。**

#### Sharding on a Single-Machine Cluster（p313）

**第一步：启动一个不带数据库的 shell**：

```bash
$ mongo --nodb --norc
```

**第二步：用 `ShardingTest` 类创建集群**：

```javascript
st = ShardingTest({
  name:"one-min-shards",
  chunkSize:1,
  shards:2,
  rs:{
    nodes:3,
    oplogSize:10
  },
  other:{
    enableBalancer:true
  }
});
```

| 选项 | 含义 |
|---|---|
| `chunkSize: 1` | chunk 大小（**第 17 章详述**），这里先简单设为 1 |
| `name` | 给这个分片集群一个**标签** |
| `shards: 2` | 集群由**两个分片**组成（为了把本例的资源需求压低） |
| `rs: {nodes: 3, oplogSize: 10}` | 把**每个分片定义为一个 3 节点副本集**，oplogSize 为 **10 MiB**（同样是为了压低资源占用） |
| `other: {enableBalancer: true}` | 集群拉起后**启用 balancer**，确保数据**均匀分布在两个分片上** |

> [!note] 为什么每个分片都建成副本集（p314）
> **虽然每个分片跑一个 standalone mongod 也是可以的，但把每个分片建成副本集，能更清晰地呈现分片集群的典型架构。**

> [!warning] 关于 ShardingTest 的定位（p314，务必知道）
> `ShardingTest` 是 **MongoDB Engineering 内部使用**的类，**因此对外部是无文档的**。
> 但由于它**随 MongoDB server 一起发布**，它提供了**试验分片集群最直接的手段**。
> 它最初就是为支持 server 测试套件而设计的，至今仍用于此目的。默认提供若干便利：**尽量压低资源占用**、**搭起分片集群相对复杂的架构**。
> **它假定你的机器上存在一个 `/data/db` 目录 —— 若 `ShardingTest` 跑不起来，就创建这个目录再重跑一次。**

**ShardingTest 帮你自动做的事**：

1. 创建一个**带两个分片的新集群**，每个分片是一个副本集；
2. **配置副本集**，并以建立复制协议所需的选项启动每个节点；
3. 启动一个 **mongos** 来跨分片管理请求 → 客户端就能「**在某种程度上**像跟 standalone mongod 通信一样」与集群交互；
4. 额外启动**一个用于 config server 的副本集**，它们维护**保证查询被导向正确分片所必需的路由表信息**。

**进程与端口**：

| 项 | 数值 |
|---|---|
| 进程总数 | **10 个** —— 2 个三节点副本集（6）+ 1 个三节点 config server 副本集（3）+ 1 个 mongos（1） |
| 起始端口 | 默认**从 20000 开始** |
| mongos 端口 | **20009** |
| 端口漂移 | 本机上其他正在跑的进程、以及此前对 `ShardingTest` 的调用，**都会影响它用哪些端口** —— 但不难判断实际端口 |

**连接 mongos**（另开一个终端，因为整个集群的日志会倾倒到第一个 shell）：

```bash
$ mongo --nodb
```

```javascript
> db = (new Mongo("localhost:20009")).getDB("accounts")
```

- 提示符会变化，反映你**已经连到了一个 mongos**。现在你就处于图 14-1 所示的位置：shell 是客户端，连着 mongos。
- **你基本不需要知道关于分片的任何事**（有几个分片、地址是什么）。只要有分片在那儿，把请求交给 mongos，让它去转发即可。

**插入数据（与 standalone 完全一样）**：

```javascript
> for (var i=0; i<100000; i++) {
...     db.users.insert({"username" : "user"+i, "created_at" : new Date()});
... }
> db.users.count()
100000
```

**`sh.status()` —— 集群总览（分片前）**：

```javascript
> sh.status()
--- Sharding Status ---
sharding version: {
  "_id": 1,
  "minCompatibleVersion": 5,
  "currentVersion": 6,
  "clusterId": ObjectId("5a4f93d6bcde690005986071")
}
shards:
{
  "_id" : "one-min-shards-rs0",
  "host" :
    "one-min-shards-rs0/MBP:20000,MBP:20001,MBP:20002",
  "state" : 1 }
{  "_id" : "one-min-shards-rs1",
   "host" :
     "one-min-shards-rs1/MBP:20003,MBP:20004,MBP:20005",
   "state" : 1 }
active mongoses:
  "3.6.1" : 1
autosplit:
  Currently enabled: no
balancer:
  Currently enabled:  no
  Currently running:  no
  Failed balancer rounds in last 5 attempts:  0
  Migration Results for the last 24 hours:
    No recent migrations
databases:
  {  "_id" : "accounts",  "primary" : "one-min-shards-rs1",
     "partitioned" : false }
  {  "_id" : "config",  "primary" : "config",
     "partitioned" : true }
  config.system.sessions
    shard key: { "_id" : 1 }
    unique: false
    balancing: true
    chunks:
      one-min-shards-rs0 1
      { "_id" : { "$minKey" : 1 } } -->> { "_id" : { "$maxKey" : 1 } }
      on : one-min-shards-rs0 Timestamp(1, 0)
```

> [!note] `sh` 与 `rs` 的关系（p316）
> **`sh` 类似于 `rs`，只不过是针对分片的** —— 它是一个全局变量，定义了一批分片 helper 函数，运行 `sh.help()` 可以看到。
> 从上例输出可见：你有**两个分片**和**两个数据库**（`config` 是自动创建的）。

**primary shard（主分片）**：

- **primary shard 是为每个数据库随机选择的一个"home base（大本营）"分片。**
- **你的所有数据都会在这个 primary shard 上。**
- **MongoDB 还无法自动分发你的数据，因为它不知道你想（或者是否想）分发。** → **你必须逐个集合地告诉它你希望数据怎么分发。**

> [!warning] primary shard ≠ replica set primary（p316，原文警示框，高频混淆点）
> - **primary shard（主分片）指的是构成该分片的整个副本集**；
> - **副本集中的 primary（主节点）是该集合中唯一能接受写的那台服务器。**
> 两个 "primary" 完全不是一回事。

**开启分片的三步**：

```javascript
// 1) 先在该集合所属的数据库上启用分片
> sh.enableSharding("accounts")

// 2) 选择片键（shard key）并在其上建索引 —— 必须先有索引！
> db.users.createIndex({"username" : 1})

// 3) 按该片键分片集合
> sh.shardCollection("accounts.users", {"username" : 1})
```

**片键（shard key）的本质**：

- 片键是 **MongoDB 用来拆分数据的一个或两个字段**。
- 例：选 `username` → MongoDB 把数据拆成 **username 的范围区间**：`"a1-steak-sauce"` ~ `"defcon"`、`"defcon1"` ~ `"howie1998"`、等等。
- **选择片键可以被看作是"为集合中的数据选择一种排序方式"。**
- **这与索引的概念相似，而且有充分的理由：随着集合变大，片键会成为你集合上最重要的索引。**
- **要创建片键，该字段必须已经被索引。**

> [!warning] 片键是最难改的决定（p317）
> 本节是"不多加思考地"随便选一个片键，但在**真实系统中这是一个应当仔细斟酌的重要决定**。详见第 16 章。

**分片后 `sh.status()` 的变化（p317-318）**：

```javascript
> sh.status()
  ...
  autosplit:
    Currently enabled: no
  balancer:
    Currently enabled:  yes
    Currently running:  no
    Failed balancer rounds in last 5 attempts:  0
    Migration Results for the last 24 hours:
      6 : Success
  databases:
    {  "_id" : "accounts",  "primary" : "one-min-shards-rs1",
       "partitioned" : true }
  accounts.users
    shard key: { "username" : 1 }
    unique: false
    balancing: true
    chunks:
      one-min-shards-rs0 6
      one-min-shards-rs1 7
      { "username" : { "$minKey" : 1 } } -->>
        { "username" : "user17256" } on : one-min-shards-rs0 Timestamp(2, 0)
      { "username" : "user17256" } -->>
        { "username" : "user24515" } on : one-min-shards-rs0 Timestamp(3, 0)
      { "username" : "user24515" } -->>
        { "username" : "user31775" } on : one-min-shards-rs0 Timestamp(4, 0)
      { "username" : "user31775" } -->>
        { "username" : "user39034" } on : one-min-shards-rs0 Timestamp(5, 0)
      { "username" : "user39034" } -->>
        { "username" : "user46294" } on : one-min-shards-rs0 Timestamp(6, 0)
      { "username" : "user46294" } -->>
        { "username" : "user53553" } on : one-min-shards-rs0 Timestamp(7, 0)
      { "username" : "user53553" } -->>
        { "username" : "user60812" } on : one-min-shards-rs1 Timestamp(7, 1)
      { "username" : "user60812" } -->>
        { "username" : "user68072" } on : one-min-shards-rs1 Timestamp(1, 7)
      { "username" : "user68072" } -->>
        { "username" : "user75331" } on : one-min-shards-rs1 Timestamp(1, 8)
      { "username" : "user75331" } -->>
        { "username" : "user82591" } on : one-min-shards-rs1 Timestamp(1, 9)
      { "username" : "user82591" } -->>
        { "username" : "user89851" } on : one-min-shards-rs1 Timestamp(1, 10)
      { "username" : "user89851" } -->>
        { "username" : "user9711" } on : one-min-shards-rs1 Timestamp(1, 11)
      { "username" : "user9711" } -->>
        { "username" : { "$maxKey" : 1 } } on : one-min-shards-rs1 Timestamp(1, 12)
```

- 集合被拆成了 **13 个 chunk**，每个 chunk 是你数据的一个子集，**按片键范围列出**（`{"username" : minValue} -->> {"username" : maxValue}` 表示每个 chunk 的范围）。
- 看输出里的 `"on" : shard` 部分，可以看到这些 chunk 已经**在分片之间均匀分布**（6 / 7）。
- 注意 balancer 从 `Currently enabled: no` 变成了 **`yes`**，且 `Migration Results for the last 24 hours: 6 : Success` —— 说明发生了 **6 次迁移**。

> [!info] 建议复习原书图表：第 318-319 页 - 图 14-3 / 图 14-4 / 图 14-5
> 图 14-3：**分片之前，集合本质上就是一个 chunk**（从片键最小值到最大值的单块）。
> 图 14-4：**分片按片键范围把集合切成很多 chunk**。
> 图 14-5：**chunk 被均匀分布到可用的分片上**。
> 三图连贯的核心结论：**分片 = 单块 → 按范围切块 → 把块均匀摊到各片。**

**`$minKey` / `$maxKey`（chunk 范围两端的"盖子"）**：

| 常量 | 含义 |
|---|---|
| **`$minKey`** | 可理解为 **"负无穷"** —— **比 MongoDB 中任何其他值都小** |
| **`$maxKey`** | 类似 **"正无穷"** —— **比任何其他值都大** |
| 为什么总有它们 | **你会看到它们永远作为 chunk 范围两端的"帽子"**；**你的片键值永远落在 `$minKey` 与 `$maxKey` 之间** |
| 类型与使用 | **它们实际上是 BSON 类型，不应在你的应用里使用，主要供内部使用。** 若需在 shell 中引用，使用 **`MinKey`** 和 **`MaxKey`** 常量。 |

**两类查询：targeted vs scatter-gather（p319-323，核心考点）**

```javascript
// ① 带片键的查询
> db.users.find({username: "user12345"}).explain()
{
  "queryPlanner" : {
    "mongosPlannerVersion" : 1,
    "winningPlan" : {
      "stage" : "SINGLE_SHARD",
      "shards" : [{
    "shardName" : "one-min-shards-rs0",
    "connectionString" :
      "one-min-shards-rs0/MBP:20000,MBP:20001,MBP:20002",
    "serverInfo" : {
        "host" : "MBP",
        "port": 20000,
      "version" : "3.6.1",
      "gitVersion" : "025d4f4fe61efd1fb6f0005be20cb45a004093d1"
    },
    "plannerVersion" : 1,
    "namespace" : "accounts.users",
    "indexFilterSet" : false,
    "parsedQuery" : { "username" : { "$eq" : "user12345" } },
    "winningPlan" : {
      "stage" : "FETCH",
      "inputStage" : {
        "stage" : "SHARDING_FILTER",
          "inputStage" : {
              "stage" : "IXSCAN",
          "keyPattern" : { "username" : 1 },
          "indexName" : "username_1",
          "isMultiKey" : false,
          "multiKeyPaths" : { "username" : [ ] },
          "isUnique" : false,
              "isSparse" : false,
            "isPartial" : false,
          "indexVersion" : 2,
          "direction" : "forward",
          "indexBounds" : { "username" : [ "[\"user12345\", \"user12345\"]" ] }
          }
        }
      },
      "rejectedPlans" : [ ]
    }]
  },
  "ok" : 1
}
```

```javascript
// ② 不带片键的全表查询
> db.users.find().explain()
{
  "queryPlanner":{
    "mongosPlannerVersion":1,
    "winningPlan":{
      "stage":"SHARD_MERGE",
      "shards":[
        { "shardName":"one-min-shards-rs0",
          "winningPlan":{ "stage":"SHARDING_FILTER",
            "inputStage":{ "stage":"COLLSCAN", "direction":"forward" } },
          "rejectedPlans":[ ] },
        { "shardName":"one-min-shards-rs1",
          "winningPlan":{ "stage":"SHARDING_FILTER",
            "inputStage":{ "stage":"COLLSCAN", "direction":"forward" } },
          "rejectedPlans":[ ] }
      ]
    }
  },
  "ok":1
}
```

| 查询类型 | 定义 | explain 中的 stage |
|---|---|---|
| **targeted query（定向查询）** | **包含片键**、可以发给**单个分片或一部分分片**的查询 | **`SINGLE_SHARD`** |
| **scatter-gather（broadcast）query（广播查询）** | **必须发给所有分片**的查询 —— mongos 把查询 **scatter** 出去，再 **gather** 结果 | **`SHARD_MERGE`** |

> [!note] 一般规则（p323）
> **一般而言，如果我们没有在查询中使用片键，mongos 就必须把查询发给每一个分片。**
> 上例中 `user12345` 落在 `one-min-shards-rs0` 第一个 chunk 的键范围内，而因为 `"username"` 是片键，**mongos 得以把查询直接路由到正确的分片**。

> [!note] `SHARDING_FILTER` 阶段（分片执行计划的标志）
> 两个 explain 的分片内部计划里都出现了 **`SHARDING_FILTER`** 阶段 —— 它负责**过滤掉不属于本分片的文档**（chunk 迁移过程中可能残留）。
> **看到 `SHARDING_FILTER` 就说明这是一个分片集群上的执行计划。**
> 注意 ① 是 `FETCH ← SHARDING_FILTER ← IXSCAN(username_1)`，② 是 `SHARDING_FILTER ← COLLSCAN` —— **有没有走上片键索引，是两者性能差距的根源。**

> [!warning] 原文代码笔误（p320）
> 原文写作 `> db.users.find({username: "user12345"}}).explain()` —— **右花括号多了一个 `}`**，正确写法应为 `db.users.find({username: "user12345"}).explain()`。此为原文笔误，此处如实标注，不替其圆过去。

**收尾**：

```javascript
> st.stop()   // 切回原来的 shell，按几次回车回到命令行后执行，干净关闭所有服务器
```

> [!tip] 一个实用习惯（p323）
> **如果你对某个操作会做什么没有把握，用 `ShardingTest` 快速起一个本地集群试一下，会很有帮助。**

> [!question] 第 14 章自测
> 1. sharding 与 replication 最根本的区别是什么？（一句话）
> 2. primary shard 与 replica set primary 的区别？未分片时数据都在哪？
> 3. mongos 的"目录表"记的是什么？它在请求链路上做哪三件事？
> 4. `ShardingTest` 拉起后一共有几个进程、mongos 在哪个端口？它对 `/data/db` 有什么假设？
> 5. 开启分片的三个命令依次是什么？为什么必须先建索引？
> 6. `$minKey` / `$maxKey` 是什么？shell 里用什么常量引用？能不能在应用里用？
> 7. targeted query 与 scatter-gather query 的定义、explain stage 分别是什么？`SHARDING_FILTER` 说明什么？
> 8. 本例 100000 条数据最终被切成几个 chunk、如何分布？

---

### 第 15 章 Configuring Sharding（p325）

> [!abstract] 本章主线
> 上一章用 `ShardingTest` 在一台机器上"假装"了集群；本章搭一个**真实的**集群：config server → mongos → shard，再加容量、切数据、看 MongoDB 怎么追踪与搬动 chunk。
> 一句话：**config server 是大脑（元数据），mongos 是路由器（无状态），shard 是副本集（数据）。三者少一个都不叫集群。**

> [!tip] 本章覆盖
> ① 如何搭建 config servers、shards 和 mongos 进程 ② 如何给集群增加容量 ③ 数据如何存储与分发

#### When to Shard（p325）

> [!note] 决定何时分片是一种**平衡术（balancing act）**
> - **一般不想分片太早**：它**给你的部署增加运维复杂度**，并且**迫使你做出以后难以更改的设计决策**。
> - **也不想等太久**：因为**要在不停机的情况下给一个已经过载的系统分片，是很困难的**。

**分片的四个典型目的**：

1. **增加可用 RAM**
2. **增加可用磁盘空间**
3. **降低单台服务器上的负载**
4. **以超过单个 mongod 能承受的吞吐量来读或写数据**

> [!note] 因此**良好的监控**很重要
> 要**仔细度量上面的每一项指标**。一般而言，**人们冲向其中某一个瓶颈的速度远快于其他几个** —— 所以**先搞清楚你的部署会首先撞上哪个瓶颈，并提前很久就做好「何时、如何把你的副本集转换过来」的计划。**

#### Starting the Servers（p326）

**三个组件**：上一章提到的 **`mongos`** 和 **shards**，加上第三个组件 —— **config servers**。

- **config servers 是普通的 mongod 服务器**，存储**集群配置**：**哪些副本集承载了分片**、**哪些集合按什么分片**、**每个 chunk 位于哪个分片**。
- **MongoDB 3.2 引入用副本集作为 config servers**，取代了 config servers 原本使用的同步机制；**使用该机制的能力在 MongoDB 3.4 中被移除。**

##### Config Servers（p326）

**定位与硬性要求**：

| 要点 | 说明 |
|---|---|
| 角色 | **集群的大脑（brains）**：持有「哪些服务器持有什么数据」的**全部元数据** |
| 搭建顺序 | **必须最先搭建** |
| 数据安全 | 它们持有的数据**极其重要**：确保**以 journaling 开启的方式运行**，且**数据存放在非临时（nonephemeral）驱动器**上 |
| 生产部署规模 | config server 副本集**应至少由三个成员组成**；**每个 config server 应位于独立的物理机器上，最好地理分布** |
| 启动顺序 | **必须在任何 mongos 进程之前启动**，因为 **mongos 要从它们拉取配置** |

**在三台独立机器上启动**：

```bash
$ mongod --configsvr --replSet configRS --bind_ip localhost,198.51.100.51 mongod --dbpath /var/lib/mongodb

$ mongod --configsvr --replSet configRS --bind_ip localhost,198.51.100.52 mongod --dbpath /var/lib/mongodb

$ mongod --configsvr --replSet configRS --bind_ip localhost,198.51.100.53 mongod --dbpath /var/lib/mongodb
```

> [!warning] 原文此处命令行疑似排版错乱（p326）
> 三条命令中，`mongod` 在 `--bind_ip localhost,<IP>` 之后**重复出现了一次**（`... --bind_ip localhost,198.51.100.51 mongod --dbpath ...`），疑为换行/排版导致的 OCR 错误。
> 合理理解应为：`mongod --configsvr --replSet configRS --bind_ip localhost,<IP> --dbpath /var/lib/mongodb`。此处按原文如实呈现并标注，不替其改写。

**然后把 config servers 初始化为一个副本集**：

```bash
$ mongo --host <hostname> --port <port>
```

```javascript
> rs.initiate(
  {
    _id: "configRS",
    configsvr: true,
    members: [
      { _id : 0, host : "cfg1.example.net:27019" },
      { _id : 1, host : "cfg2.example.net:27019" },
      { _id : 2, host : "cfg3.example.net:27019" }
    ]
  }
)
```

| 要点 | 说明 |
|---|---|
| 名称一致性 | 这里使用 `configRS` 作为副本集名。**该名字既出现在实例化每个 config server 的命令行上，也出现在 `rs.initiate()` 的调用里。** |
| **`--configsvr` 的作用** | 向 mongod 表明**你打算把它用作 config server**。**在以该选项运行的服务器上，客户端（即其他集群组件）不能向除 `config` 或 `admin` 之外的任何数据库写数据。** |
| `admin` 库 | 包含**与认证和授权相关的集合**，以及其他供内部使用的 `system.*` 集合 |
| `config` 库 | 包含**保存分片集群元数据的集合**。**当元数据发生变化时（例如一次 chunk 迁移或一次 chunk 分裂之后），MongoDB 会向 `config` 库写数据。** |

> [!note] config server 的读写关注（p327，必背）
> - **写 config server 时，MongoDB 使用 writeConcern `"majority"`** —— 确保分片集群元数据**在它不可能被回滚之前，不会被提交到 config server 副本集**。
> - **读 config server 时，MongoDB 使用 readConcern `"majority"`** —— 确保**只读到那些能在 config server 故障后仍然存活的元数据**。
> - 根本目的：**确保所有 mongos 路由器对「分片集群中数据是如何组织的」拥有一致的视图。**

**资源供给建议**：

- config server 应**在网络和 CPU 资源上被充分供给**。
- **它们只持有集群数据的"目录表"，所以所需的存储资源极少。**
- **应部署在独立的硬件上，以避免争抢该机器的资源。**

> [!warning] config server 全丢的后果（p327，原文警示框，最重要的一条运维警告）
> **如果你所有的 config server 都丢了，你就必须去翻查你分片上的数据，才能搞清楚哪些数据在哪里。这是可行的，但缓慢且令人不快。**
> **请频繁备份 config server 的数据。在执行任何集群维护之前，永远先对 config server 做一次备份。**

##### The mongos Processes（p327）

```bash
$ mongos --configdb \
  configRS/cfg1.example.net:27019, \
  cfg2.example.net:27019,cfg3.example.net:27019 \
--bind_ip localhost,198.51.100.100 --logpath /var/log/mongos.log
```

| 要点 | 说明 |
|---|---|
| **`--configdb`** | mongos 需要知道 config server 在哪 → **必须总是用 `--configdb` 启动 mongos** |
| 默认端口 | **27017** |
| **数据目录** | **不需要**（**mongos 自身不持有任何数据**，它在启动时从 config server 加载集群配置） |
| **`--logpath`** | **务必设置**，把 mongos 日志存到安全的地方 |
| 数量与位置 | 应**启动少量 mongos 进程，并让它们尽可能靠近所有分片** —— 这能提升**需要访问多个分片或执行 scatter/gather 操作的查询**的性能 |
| 最小高可用配置 | **至少两个 mongos 进程** |
| 上限 | **跑几十甚至上百个 mongos 是可能的，但这会在 config server 上造成资源争用。推荐做法是提供一个小的路由器池（a small pool of routers）。** |

##### Adding a Shard from a Replica Set（p328）

**两种起点**：你可能已有副本集，也可能从零开始。本节讲**已有副本集**；若从零开始，**先初始化一个空集合，然后照这里的步骤做**。

**完整步骤（p328-331）**：

```bash
# 1) 用 mongo shell 连到其中一个成员
$ mongo srv1.example.net
```

```javascript
// 2) 用 rs.status() 判断谁是 primary、谁是 secondary
> rs.status()
   "set" : "rs0", ...
   "members" : [
      { "_id" : 0, "name" : "svr1.example.net:27017", "stateStr" : "PRIMARY", ... },
      { "_id" : 1, "name" : "svr2.example.net:27017", "stateStr" : "SECONDARY", ... },
      { "_id" : 2, "name" : "svr3.example.net:27017", "stateStr" : "SECONDARY", ... }
   ]
```

> [!note] 版本要求（p330）
> **从 MongoDB 3.4 起，对于分片集群，shard 的 mongod 实例必须配置 `--shardsvr` 选项** —— 通过配置文件设置 **`sharding.clusterRole`**，或通过命令行选项 **`--shardsvr`**。

```bash
# 3) 逐个重启每个 secondary，加上 --shardsvr
#    （注意每个 secondary 要用它自己的正确 IP）
$ mongod --replSet "rs0" --shardsvr --port 27017 \
    --bind_ip localhost,<ip address of member>

# 4) 连到 primary 并让它 step down
$ mongo m1.example.net
> rs.stepDown()

# 5) 用 --shardsvr 重启前 primary
$ mongod --replSet "rs0" --shardsvr --port 27017 \
    --bind_ip localhost,<ip address of the former primary>

# 6) 连到 mongos 的 admin 数据库
$ mongo mongos1.example.net:27017/admin
```

```javascript
// 7) 把副本集作为分片加入集群
> sh.addShard(
    "rs0/svr1.example.net:27017,svr2.example.net:27017,svr3.example.net:27017" )
```

| 要点 | 说明 |
|---|---|
| seed list | **你可以指定集合的所有成员，但不必如此。mongos 会自动发现未被包含在 seed list 中的任何成员。** |
| 分片标识 | **集合名 `rs0` 被当作这个分片的标识符。** 将来**移除这个分片或往它迁移数据时，可以用 `rs0` 来描述它** —— **这比用某台具体服务器（如 `svr1.example.net`）更好，因为副本集的成员与状态会随时间变化。** |
| 客户端切换 | 加为分片后，就可以把应用从"连副本集"改成"连 mongos"。**加分片时，mongos 会登记：该副本集中的所有数据库都「归」这个分片所有**，于是**它会把所有查询透传给你的新分片** |
| failover | **mongos 也会像你的客户端库那样自动为你处理 failover：它会把错误透传给你** |

> [!tip] 建议做的验证（p331）
> **在开发环境测试一次分片 primary 的 failover**，以确保你的应用**正确处理从 mongos 收到的错误**（**这些错误应当与你直接跟 primary 通信时收到的错误完全相同**）。

> [!warning] 加了分片后必须立刻切换所有客户端（p331，原文警示框）
> **一旦你加了分片，你必须把所有客户端都设置成向 mongos 发请求，而不是直接联系副本集。**
> **如果仍有部分客户端直接（不经 mongos）向副本集发请求，分片将无法正常工作。**
> **在加完分片之后立刻把所有客户端切到 mongos，并设置一条防火墙规则，确保它们无法直接连到分片。**

> [!note] 版本变更（p332）
> **在 MongoDB 3.6 之前，可以创建一个 standalone mongod 作为分片。在 3.6 之后的版本中这不再是一个选项 —— 所有分片都必须是副本集。**

#### Adding Capacity（p332）

**加容量 = 加分片**。加一个**新的空分片**：

1. **创建一个副本集** —— **确保它的名字与你任何现有分片的名字都不同**。
2. 一旦它初始化完成并有了 primary，就**通过 mongos 运行 `addShard` 命令**把它加入集群，**指定新副本集的名字和它的主机作为 seed**。

**把多个已有（还不是分片的）副本集一次性加进来**：

- 可以这么做，**只要它们之间没有任何同名的数据库**。
- 例：RS-A 有 `blog`，RS-B 有 `calendar`，RS-C 有 `mail`、`tel`、`music` → 可以把每个副本集都加为分片，最终得到**一个 3 分片、5 数据库的集群**。
- **但如果你有第四个副本集，它也有一个名为 `tel` 的数据库，mongos 会拒绝把它加入集群。**

#### Sharding Data（p332）

> [!note] 核心原则
> **MongoDB 不会自动分发你的数据，除非你告诉它怎么做。你必须显式地告诉「数据库」和「集合」你希望它们被分发。**

```javascript
> db.enableSharding("music")                          // ① 先给数据库启用分片
> sh.shardCollection("music.artists", {"name" : 1})   // ② 再按 "name" 给集合分片
```

| 要点 | 说明 |
|---|---|
| 顺序 | **给数据库启用分片，永远是给它的某个集合分片的前置条件（prerequisite）** |
| **已有集合** | **`"name"` 字段上必须有索引，否则 `shardCollection` 调用会返回错误** |
| 报错怎么办 | **创建索引再重试 `shardCollection`** —— **mongos 会作为错误消息的一部分返回它建议的那个索引** |
| 集合还不存在 | **mongos 会自动为你创建片键索引** |
| chunk | **`shardCollection` 命令把集合切分成 chunk —— chunk 是 MongoDB 用来搬动数据的单位** |
| **初始平衡** | 命令成功返回后，**MongoDB 就会开始在集群的各分片间平衡该集合**。**这个过程不是瞬时的：对于大集合，这次初始平衡可能要花上数小时** |
| **加速手段** | **可以用 presplitting（预分裂）缩短这个时间 —— 在载入数据之前就在分片上创建好 chunk。此后载入的数据会被直接插入到当前分片，无需额外的平衡。** |

#### How MongoDB Tracks Cluster Data（p333）

**为什么要有 chunk**：每个 mongos 必须**始终知道「给定片键，去哪儿找这个文档」**。理论上 MongoDB 可以跟踪每一个文档住在哪里，但**对于拥有百万或十亿级文档的集合，这就变得难以驾驭（unwieldy）**。因此 **MongoDB 把文档分组为 chunk** —— 即**位于片键某个给定范围内的文档集合**。

| 要点 | 说明 |
|---|---|
| chunk 与分片的关系 | **一个 chunk 永远只位于单个分片上** → MongoDB 只需维护**一张很小的「chunk → 分片」映射表** |
| 例子 | 片键 `{"age" : 1}`，一个 chunk 可能是**所有 `"age"` 在 3 到 17 之间的文档**。mongos 收到 `{"age" : 5}` 的查询 → 直接路由到**这个 chunk 所在的那个分片** |
| 动态变化 | **insert 会让一个 chunk 包含更多文档，remove 让它包含更少** |
| 自动分裂 | **一旦 chunk 增长到某个大小，MongoDB 会自动把它分裂成两个更小的 chunk。** 上例 3~17 → **3~11** 和 **12~17**。注意：**这两个 chunk 合起来仍然覆盖原 chunk 覆盖的完整范围 3~17**；新 chunk 继续增长还能继续分裂，**直到每个 age 一个 chunk** |
| **为什么不能重叠** | **你不能有范围重叠的 chunk**（如 3−15 和 12−17）—— 否则 MongoDB 查找 14 时就得**检查两个 chunk**。**只查一个地方更高效，尤其是一旦 chunk 开始在集群里移动之后。** |
| **一文档一 chunk** | **一个文档永远属于且只属于一个 chunk** |

> [!warning] 由「一文档一 chunk」推出的硬约束（p333）
> **你不能使用数组字段作为片键**，因为 **MongoDB 会为数组创建多个索引条目**。
> 例如某文档的 `"age"` 字段是 `[5, 26, 83]`，它就会**同时属于最多三个 chunk**。

> [!warning] 关于 chunk 的常见误解（p334，原文警示框）
> **一个常见的误解是：一个 chunk 中的数据在磁盘上是物理上分组存放的。这是不正确的 —— chunk 对 mongod 如何存储集合数据没有任何影响（chunks have no effect on how mongod stores collection data）。**

##### Chunk Ranges（p334）

| 要点 | 说明 |
|---|---|
| 描述方式 | **每个 chunk 由它所包含的范围来描述** |
| 起点 | **一个新分片的集合从单个 chunk 开始**，每个文档都住在这个 chunk 里；其边界是**负无穷到正无穷**，shell 中显示为 **`$minKey` 和 `$maxKey`** |
| 分裂规则 | 随 chunk 增长，MongoDB 自动把它分裂成两个：**负无穷 ~ `<some value>`** 与 **`<some value>` ~ 正无穷**。`<some value>` 对两个 chunk 是**同一个值**：**下 chunk 包含直到（但不包括）该值的一切；上 chunk 包含该值以及更高的一切** |

**具体例子（片键 `"age"`）**：

- 分片前：所有 age 在 3~17 的文档在一个 chunk 里，记作 **`3 ≤ "age" < 17`**。
- 分裂后得到两个范围：**`3 ≤ "age" < 12`** 与 **`12 ≤ "age" < 17`**。
- **`12` 被称为 split point（分裂点）。**

**chunk 信息存储在 `config.chunks` 集合中**：

```javascript
> db.chunks.find(criteria, {"min" : 1, "max" : 1})
{
    "_id" : "test.users-age_-100.0",
    "min" : {"age" : -100},
    "max" : {"age" : 23}
}
{
    "_id" : "test.users-age_23.0",
    "min" : {"age" : 23},
    "max" : {"age" : 100}
}
{
    "_id" : "test.users-age_100.0",
    "min" : {"age" : 100},
    "max" : {"age" : 1000}
}
```

| 文档 | 落在哪个 chunk | 理由 |
|---|---|---|
| `{"_id" : 123, "age" : 50}` | **第二个** | 该 chunk 包含所有 `"age"` 在 23 到 100 之间的文档 |
| `{"_id" : 456, "age" : 100}` | **第三个** | **下界是闭区间（inclusive）**：第二个 chunk 包含直到 `"age" : 100` 之前的文档，**但不包含任何 `"age"` 等于 100 的文档** |
| `{"_id" : 789, "age" : -101}` | **这些 chunk 里都不是** | 它会在某个**范围比第一个 chunk 更低**的 chunk 里 |

**复合片键（p335）**：

- **复合片键的分片范围，其工作方式与「按这两个键排序」完全一样。**

```javascript
{ "_id" : "test.users-username_MinKeyage_MinKey",
    "min" : { "username" : { "$minKey" : 1 }, "age" : { "$minKey" : 1 } },
    "max" : { "username" : "user107487", "age" : 73 } }
{ "_id" : "test.users-username_\"user107487\"age_73.0",
    "min" : { "username" : "user107487", "age" : 73 },
    "max" : { "username" : "user114978", "age" : 119 } }
{ "_id" : "test.users-username_\"user114978\"age_119.0",
    "min" : { "username" : "user114978", "age" : 119 },
    "max" : { "username" : "user122468", "age" : 68 } }
```

> [!warning] 复合片键最经典的困惑点（p336）
> **mongos 可以很容易地根据给定的 username（或 username + age）找到某人住在哪个 chunk；但如果只给定 age，mongos 就必须检查全部、或几乎全部的 chunk。**
> **如果你希望按 age 来定向查询，就必须使用「相反」的片键：`{"age" : 1, "username" : 1}`。**
> **这常常是困惑的来源：对片键后半部分做范围查询，会横跨多个 chunk。**

##### Splitting Chunks（p336）

**触发与流程**：

- **每个分片的 primary mongod 跟踪其当前的 chunk**，一旦达到某个阈值，就检查该 chunk 是否需要分裂（图 15-1、15-2）。
- 若需要分裂：**mongod 会向 config server 请求全局 chunk size 配置值** → 执行 chunk 分裂 → **更新 config server 上的元数据**（**在 config server 上创建新的 chunk 文档，并修改旧 chunk 的范围 `"max"`**）。
- **若该 chunk 是该分片的 top chunk（最高 chunk），mongod 会请求 balancer 把这个 chunk 移到另一个分片** —— **其用意是防止某个分片变「热」（hot），尤其是在片键使用单调递增键的情况下。**
- **分片 primary 只请求把「分裂后的 top chunk」交给 balancer 迁移；其他 chunk 会留在该分片上，除非被手工移动。**

**找不到分裂点的情况（p336-337）**：

- **一个分片可能找不到任何分裂点**，即使对于一个很大的 chunk 也一样 —— 因为**合法地分裂一个 chunk 的方式很有限**。
- **任意两个片键相同的文档必须住在同一个 chunk 里**，所以**chunk 只能在片键值发生变化的地方被分裂。**

```
{"age" : 13, "username" : "ian"}
{"age" : 13, "username" : "randolph"}
------------ // split point
{"age" : 14, "username" : "randolph"}
{"age" : 14, "username" : "eric"}
{"age" : 14, "username" : "hari"}
{"age" : 14, "username" : "mathias"}
------------ // split point
{"age" : 15, "username" : "greg"}
{"age" : 15, "username" : "andrew"}
```

- 反之，若一个 chunk 里所有文档的 age 都是 12（kevin / spencer / alberto / tad），**它就根本无法被分裂**（除非应用开始插入小数年龄）。

> [!note] 由此得出的片键原则（p337）
> **因此，让你的片键拥有丰富多样的取值是非常重要的。**（其他重要属性在下一章展开。）

**split storm（分裂风暴）（p337，重点故障模式）**：

- **如果 mongod 尝试分裂时有一个 config server 宕机，mongod 就无法更新元数据**（图 15-3）。
- **所有 config server 都必须在线且可达，分裂才能发生。**
- 若 mongod **继续收到**针对该 chunk 的写请求，它**会不停地尝试分裂该 chunk 并失败**。
- **只要 config server 不健康，分裂就一直无法工作；而所有这些分裂尝试会拖慢 mongod 和相关的分片**（**每来一次写，就重复一遍图 15-1 到 15-3 所示的过程**）。
- **mongod 反复尝试分裂一个 chunk 却始终做不到的这个过程，叫做 split storm（分裂风暴）。**
- **防止 split storm 的唯一办法，就是尽可能让你的 config server 保持在线和健康。**

> [!info] 建议复习原书图表：第 337-338 页 - 图 15-1 / 15-2 / 15-3
> 图 15-1：**客户端写入 chunk 时，mongod 检查该 chunk 的 split threshold**。
> 图 15-2：**若已达到分裂阈值，mongod 向 balancer 发请求迁移 top chunk；否则该 chunk 留在本分片**。
> 图 15-3：**mongod 选定 split point 并试图通知 config server，却连不上 → 它对该 chunk 仍然超过分裂阈值 → 后续任何一次写都会再次触发整个流程**。
> 三图连贯的核心结论：**分裂依赖 config server，config server 不健康 = split storm = 写放大 + 分片变慢。**

##### The Balancer（p338）

| 要点 | 说明 |
|---|---|
| 职责 | **balancer 负责迁移数据。** 它**定期检查分片之间的不平衡**，一旦发现不平衡就开始迁移 chunk |
| **位置（版本差异）** | **MongoDB 3.4+：balancer 位于 config server 副本集的 primary 成员上**；**在此之前的版本，每个 mongos 会偶尔扮演「the balancer」的角色** |
| 形态 | **config server 副本集 primary 上的一个后台进程**，**监控每个分片上的 chunk 数量**。**只有当某个分片的 chunk 数量达到特定的迁移阈值（migration threshold）时，它才变为活跃** |

> [!note] 并发迁移数（p338）
> **MongoDB 3.4+ 把并发迁移数提高到「每个分片一次迁移」，并发迁移的最大总数为分片总数的一半。**
> **更早的版本只支持总共一次并发迁移。**

**迁移流程**：

1. 假设某些集合已达到阈值 → balancer 开始迁移 chunk。
2. **它从过载的分片挑一个 chunk，并询问该分片在迁移之前是否需要把它分裂。**
3. 做完必要的分裂后，**把这个（些）chunk 迁到 chunk 更少的机器上。**

**对应用是透明的（p338-339，重要）**：

- **使用集群的应用不需要知道数据在移动：所有的读和写都被路由到旧的 chunk，直到移动完成。**
- **一旦元数据被更新，任何试图访问旧位置数据的 mongos 进程都会收到一个错误。这些错误不应该被客户端看到：mongos 会静默地处理这个错误，并在新的分片上重试该操作。**
- **这是你在 mongos 日志中看到的、与 "unable to setShardVersion" 相关的错误的常见成因。**
- mongos 收到这类错误时：**从 config server 查到数据的新位置 → 更新自己的 chunk 表 → 再次尝试该请求**。若成功从新位置取回数据，**它会像什么都没发生一样把数据返回给客户端（但会在日志里打印一条消息说明该错误发生过）**。
- **若 mongos 因 config server 不可用而无法取回新的 chunk 位置，它会向客户端返回错误。** —— **这是「必须始终让 config server 保持在线和健康」的又一个理由。**

#### Collations（p339）

- **Collations（排序规则）允许指定用于字符串比较的语言特定规则。** 这些规则的例子包括：**字母大小写（lettercase）**和**重音符号（accent marks）**如何被比较。
- **可以对一个使用默认 collation 的集合进行分片，但有两个要求**：

| # | 要求 |
|---|---|
| 1 | **该集合必须有一个以片键为前缀（whose prefix is the shard key）的索引** |
| 2 | **该索引还必须具有 collation `{ locale: "simple" }`** |

#### Change Streams（p339）

- **[[变更流]]（Change Streams）让应用能够跟踪数据库中数据的实时变化。**
- **在 MongoDB 3.6 之前，这只能通过 tailing the [[oplog]] 来实现，而且是一个复杂、易出错的操作。**
- 变更流提供了一个**订阅机制**，可订阅：

  | 订阅范围 |
  |---|
  | 一个集合（a collection） |
  | 一组集合（a set of collections） |
  | 一个数据库（a database） |
  | **整个部署（across a full deployment）** |

- **这个功能使用了 [[聚合框架]]（aggregation framework）** —— 它允许应用**过滤特定的变更**，或**转换所收到的变更通知**。
- **在分片集群中，所有 change stream 操作都必须针对 mongos 发出。**

**跨分片的有序性保证（p339）**：

- **跨分片集群的变更通过「全局逻辑时钟（global logical clock）」保持有序。**
- 这**保证了变更的顺序**，**通知流（stream notifications）可以按接收顺序被安全地解释**。
- **mongos 在收到一条变更通知时，需要与每个分片核对，以确保没有任何分片看到了更近期的变更。**
- **集群的活动水平**与**分片的地理分布**，**都会影响这种核对的响应时间**。**在这些情况下，使用通知过滤器（notification filters）可以改善响应时间。**

> [!warning] 在分片集群上使用变更流的注意事项（p339，原文警示框）
> - 你通过发出一个 **open change stream 操作**来打开变更流。**在分片部署中，这必须针对 mongos 发出。**
> - **若对一个已打开变更流的分片集合执行了 `multi: true` 的 update 操作，则有可能为「孤儿文档（orphaned documents）」发送通知。**
> - **若移除了一个分片，可能导致一个已打开的 change stream cursor 关闭 —— 而且该 cursor 可能无法完全恢复（may not be fully resumable）。**

> [!question] 第 15 章自测
> 1. 何时该分片、何时不该？分片的四个典型目的是什么？
> 2. config server 存什么？从哪个版本起用副本集做 config server？旧机制何时被移除？
> 3. config server 的写/读关注分别是什么？为什么？
> 4. 启动 mongos 必须带哪个选项？它需要数据目录吗？推荐跑几个？
> 5. 把已有副本集变成分片需要哪些步骤？`--shardsvr` 从哪个版本起成为必需？
> 6. 为什么加完分片必须立刻把所有客户端切到 mongos？还要做什么？
> 7. 为什么不能用数组作为片键？chunk 在磁盘上是否物理聚簇？
> 8. chunk 边界是左闭右开还是左开右闭？`age:100` 落在哪个 chunk？
> 9. 复合片键 `{"username":1,"age":1}` 下，只按 age 查询会发生什么？怎么改？
> 10. 什么是 split storm？唯一防止办法是什么？
> 11. balancer 在 3.4+ 位于哪里？并发迁移数是多少？"unable to setShardVersion" 是什么造成的？
> 12. 分片集合使用默认 collation 的两个要求是什么？变更流在分片集群上必须针对谁发出？

---

### 第 16 章 Choosing a Shard Key（p341）

> [!abstract] 本章主线
> **使用分片时最重要的任务，就是选择你的数据将如何分布。** 要做出明智选择，你必须理解 MongoDB 如何分发数据。
> 覆盖面：① 如何在多个候选片键之间做决定 ② 若干用例的片键 ③ 什么**不能**当片键 ④ 想自定义分布时的替代策略 ⑤ 如何手工分片。
> 一句话：**片键一旦选定就改不了 —— 它是分片集群里最不可逆的一个决定。**

> [!tip] 前提
> 本章假设你已理解前两章讲过的分片基础组件。

#### Taking Stock of Your Usage（p341）

- 当你分片一个集合时，你**挑一个或两个字段**用来拆分数据；这个（些）键被称为 **shard key（片键）**。
- **一旦你分片了一个集合，你就无法再更改你的片键** —— 所以**选对很重要**。

> [!note] 怎么才能选对？
> 你需要理解**你的工作负载**，以及**你的片键将如何分发你应用的请求**。
> 这可能很难想象 —— **试着推导出一些例子，或者更好：拿一份备份数据集配上样例流量实际试一下。**
> **本节有很多图示和解释，但没有什么能替代在你自己的数据上试一把。**

**为计划分片的每个集合，先回答这四个问题（p342）**：

| # | 问题 | 说明 / 判定标准 |
|---|---|---|
| 1 | **你计划增长到多少个分片？** | **一个三分片集群比一个千分片集群有极大的灵活性优势。随着集群变大，你不应该计划发起会命中所有分片的查询，所以几乎所有查询都必须包含片键。** |
| 2 | **你分片是为了降低读延迟还是写延迟？** | *Latency（延迟）指某件事要花多长时间*，例如一次写要 20 ms，但你需要它 10 ms。**降低写延迟通常涉及把请求发到地理上更近、或更强的机器。** |
| 3 | **你分片是为了提高读吞吐量还是写吞吐量？** | *Throughput（吞吐量）指集群能同时处理多少请求*，例如集群能在 20 ms 内做 1,000 次写，但你需要它在 20 ms 内做 5,000 次写。**提高吞吐量通常涉及增加并行度，并确保请求在集群间均匀分布。** |
| 4 | **你分片是为了增加系统资源吗？**（例如给 MongoDB 每 GB 数据更多 RAM） | 若是，**你希望工作集（working set size）尽可能小** |

**怎么用这四个答案**：用它们去评估下面各种片键的描述，并判断你正在考虑的那个片键在你的处境下是否好用 ——

- 它**给了你需要的定向查询（targeted queries）**吗？
- 它**以你需要的方式改变了系统的吞吐量或延迟**吗？
- 如果你需要一个紧凑的工作集，**它提供了吗**？

#### Picturing Distributions（p342）

- 人们选择拆分数据**最常见的方式**有三种：**ascending（升序）**、**random（随机）**、**location-based（基于位置）**。
- 还有其他类型的键可以用，但**大多数用例都落在这三类之中**。

##### Ascending Shard Keys（p342）

**定义**：升序片键通常是**一个 `"date"` 字段、或 ObjectId** —— **任何随时间稳定增长的东西**。**自增主键**是另一个例子（**尽管它在 MongoDB 中不怎么出现，除非你从别的数据库导入**）。

**推演**：假设按 `_id`（使用 ObjectId）分片 → 数据被切成 **`_id` 范围的 chunk**（图 16-1），这些 chunk 分布在（假设）一个三分片集群上（图 16-2）。

| 问题 | 答案 |
|---|---|
| 新建一个文档，它会落在哪个 chunk？ | **范围从 `ObjectId("5112fae0b4a4b396ff9d0ee5")` 到 `$maxKey` 的那个 chunk** |
| 这个 chunk 叫什么？ | **max chunk** —— 因为它是**那个包含 `$maxKey` 的 chunk** |
| 再插一个文档呢？ | **它也落在 max chunk 里。事实上，此后每一次 insert 都会进入 max chunk！** |
| 为什么？ | **每一次 insert 的 `_id` 字段都比前一次更接近无穷（因为 ObjectIds 永远是升序的）** |

**这带来两个（往往不受欢迎的）性质（p344）**：

| # | 性质 |
|---|---|
| ❶ | **你所有的写都会被路由到一个分片**（本例中是 shard0002）。**这个 chunk 将是唯一在增长和分裂的 chunk，因为它是唯一接收 insert 的那个。** 随着你插入数据，**新的 chunk 会从这个 chunk 上"掉下来"**，如图 16-3 所示。 |
| ❷ | **这种模式常常让 MongoDB 更难保持 chunk 均匀分布** —— **因为所有 chunk 都由同一个分片创建**。因此 **MongoDB 必须不断地把 chunk 搬到别的分片，而不是像分布更均匀的系统那样只去纠正小的不平衡。** |

> [!info] 建议复习原书图表：第 343-345 页 - 图 16-1 / 16-2 / 16-3
> 图 16-1：**集合被切成 ObjectId 的范围，每个范围是一个 chunk**。
> 图 16-2：**chunk 以随机顺序分布在各分片上**。
> 图 16-3：**max chunk 持续增长，并被分裂成多个 chunk**。
> 三图连贯的核心结论：**升序片键 = 所有写都打向 max chunk = 单分片写热点 + 持续不断的 chunk 迁移。**

> [!note] MongoDB 4.2 的 top chunk optimization（p345）
> **在 MongoDB 4.2 中，把 autosplit 功能移到分片 primary mongod 的同时，加入了 top chunk optimization（顶部 chunk 优化）来应对升序片键这种模式。**
> **balancer 会决定把 top chunk 放到哪个其他分片上。这有助于避免「所有新 chunk 都只在某一个分片上被创建」的局面。**

##### Randomly Distributed Shard Keys（p345）

**定义**：随机分布的键可以是 **usernames、email addresses、UUIDs、MD5 hashes**，或**任何在你的数据集中没有可识别模式的键**。

- 例：片键是**一个 0 到 1 之间的随机数** → 你最终会在各分片上得到**一个随机的 chunk 分布**（图 16-4）。
- **随着更多数据被插入，数据的随机性质意味着 insert 应当相当均匀地命中每一个 chunk。**

**自己验证（插入 10,000 个文档看它们落在哪）**：

```javascript
> var servers = {}
> var findShard = function (id) {
...     var explain = db.random.find({_id:id}).explain();
...     for (var i in explain.shards) {
...         var server = explain.shards[i][0];
...         if (server.n == 1) {
...             if (server.server in servers) {
...                 servers[server.server]++;
...             } else {
...                 servers[server.server] = 1;
...             }
...         }
...     }
... }
> for (var i = 0; i < 10000; i++) {
...     var id = ObjectId();
...     db.random.insert({"_id" : id, "x" : Math.random()});
...     findShard(id);
... }
> servers
{
    "spock:30001" : 2942,
    "spock:30002" : 4332,
    "spock:30000" : 2726
}
```

| 结论 | 说明 |
|---|---|
| 优点 | **由于写是随机分布的，各分片应当以大致相同的速率增长 → 限制了需要发生的迁移（migrate）次数。** |
| **唯一缺点** | **MongoDB 在超出 RAM 大小之后随机访问数据并不高效。** |
| 什么时候仍可用 | **如果你有这个容量、或不在乎这点性能损失，随机键能很好地把负载分摊到你的集群上。** |

##### Location-Based Shard Keys（p347）

**定义**：基于位置的片键可以是**用户的 IP、纬度与经度、或地址**。**它们不一定要关联到一个物理位置字段 —— 这个"location"可以是「数据应当被归组在一起」的更抽象的方式。**

- 无论如何，**location-based key 是这样一种键：具有某种相似性的文档，会基于这个字段落入一个范围**。
- 用途：① **把数据放在靠近其用户的地方**；② **把相关数据一起保持在磁盘上**；③ **它也可能是为了满足 GDPR 或其他类似数据隐私法规的合规要求**。
- **MongoDB 使用 Zoned Sharding（区域分片）来管理这一点。**

> [!note] MongoDB 4.0.3+ 的改进（p347）
> **在 MongoDB 4.0.3+ 中，你可以在分片一个集合之前就定义好 zones 和 zone ranges** —— 这会**同时为 zone ranges 和片键值填充 chunk，并执行这些 chunk 的初始分布**。
> **这大大降低了分片 zone 搭建的复杂度。**

**示例：按 IP 分片**：

- 文档会**基于它们的 IP 被组织进 chunk**，并**随机散布到集群**，如图 16-5 所示。
- 如果我们希望**某些 chunk 范围被挂到某些分片上**，我们可以**给这些分片划 zone，然后把 chunk 范围分配给每个 zone**。

```javascript
// ① 给分片划 zone
> sh.addShardToZone("shard0000", "USPS")
> sh.addShardToZone("shard0000", "Apple")
> sh.addShardToZone("shard0002", "Apple")
```

```javascript
// ② 创建规则
> sh.updateZoneKeyRange("test.ips", {"ip" : "056.000.000.000"},
... {"ip" : "057.000.000.000"}, "USPS")
//   把 >= 56.0.0.0 且 < 57.0.0.0 的所有 IP 绑到 zone 为 "USPS" 的分片上

> sh.updateZoneKeyRange("test.ips", {"ip" : "017.000.000.000"},
... {"ip" : "018.000.000.000"}, "Apple")
```

| 例子 | 含义 |
|---|---|
| `56.*.*.*` | **美国邮政服务（USPS）的 IP 段** → 放在 shard0000 |
| `17.*.*.*` | **Apple 的 IP 段** → 放在 shard0000 **或** shard0002 |
| 其他 IP | 不关心在哪 |

> [!warning] zone 迁移不是即时的（p348）
> **当 balancer 移动 chunk 时，它会尝试把落入这些范围的 chunk 移到那些分片上。**
> **但这个过程不是即时的。未被某个 zone key range 覆盖的 chunk 会被照常搬来搬去。balancer 会继续尝试在分片之间均匀分布 chunk。**

#### Shard Key Strategies（p349）

> [!tip] 本节定位
> 本节给出**针对各类应用的若干片键选项**：Hashed Shard Key（及 GridFS 变体）、The Firehose Strategy、Multi-Hotspot。

##### Hashed Shard Key（p349）

| 要点 | 说明 |
|---|---|
| **何时最佳** | **为了尽可能快地载入数据，hashed shard key 是最佳选项** |
| 作用 | **hashed shard key 可以让任何字段变成随机分布** → **如果你打算在大量查询中使用一个升序键，但希望写是随机分布的，它是个好选择** |
| **代价** | **你永远无法用 hashed shard key 做定向的范围查询（targeted range query）** |
| 结论 | **如果你不做范围查询，hashed shard key 是个好选项** |

```javascript
> db.users.createIndex({"username" : "hashed"})          // ① 先建 hashed 索引
> sh.shardCollection("app.users", {"username" : "hashed"}) // ② 再分片
{ "collectionsharded" : "app.users", "ok" : 1 }
```

> [!note] 在"还不存在的集合"上建 hashed 片键的有趣行为（p349）
> **它假定你想要均匀分布的 chunk，于是立即创建一批空 chunk 并把它们分布到你的集群上。**

```javascript
> sh.status()   // shardCollection 刚返回时
  databases:
    {  "_id" : "admin",  "partitioned" : false,  "primary" : "config" }
    {  "_id" : "test",  "partitioned" : true,  "primary" : "shard0001" }
        test.foo
            shard key: { "username" : "hashed" }
            chunks:
                shard0000       2
                shard0001       2
                shard0002       2
            { "username" : { "$MinKey" : true } }
                -->> { "username" : NumberLong("-6148914691236517204") }
                on : shard0000 { "t" : 3000, "i" : 2 }
            { "username" : NumberLong("-6148914691236517204") }
                -->> { "username" : NumberLong("-3074457345618258602") }
                on : shard0000 { "t" : 3000, "i" : 3 }
            { "username" : NumberLong("-3074457345618258602") }
                -->> { "username" : NumberLong(0) }
                on : shard0001 { "t" : 3000, "i" : 4 }
            { "username" : NumberLong(0) }
                -->> { "username" : NumberLong("3074457345618258602") }
                on : shard0001 { "t" : 3000, "i" : 5 }
            { "username" : NumberLong("3074457345618258602") }
                -->> { "username" : NumberLong("6148914691236517204") }
                on : shard0002 { "t" : 3000, "i" : 6 }
            { "username" : NumberLong("6148914691236517204") }
                -->> { "username" : { "$MaxKey" : true } }
                on : shard0002 { "t" : 3000, "i" : 7 }
```

- **注意：此时集合里还没有任何文档**，但**当你开始插入时，写从一开始（from the get-go）就应该在各分片间均匀分布**。
- **通常你得等到 chunk 增长、分裂、移动之后，才能开始往其他分片写。有了这种自动"预置（automatic priming）"，你立刻就在所有分片上都有了 chunk 范围。**

> [!warning] hashed shard key 的三条限制（p350，原文警示框）
> 1. **你不能使用 `unique` 选项。**
> 2. **与其他片键一样，你不能使用数组字段。**
> 3. **注意：浮点值在哈希之前会被四舍五入为整数 —— 所以 `1` 和 `1.999999` 会被哈希成同一个值。**

###### Hashed Shard Keys for GridFS（p350）

> [!warning] 术语重载（p350，原文明确提示）
> 在下面的解释中，**"chunks" 这个词被重载了**：**GridFS 把文件切成 chunk，而分片把集合切成 chunk**。
> 因此这两种 chunk 分别被称为 **"GridFS chunks"** 和 **"sharding chunks"**。

- 前提：**在尝试分片 GridFS 集合之前，确保你理解 GridFS 如何存储数据**（见第 6 章）。
- **GridFS 集合通常是分片的极佳候选**（它们包含海量文件数据）。
- **但 `fs.chunks` 上自动创建的两个索引都不是什么好片键**：

| 自动索引 | 为什么不好 |
|---|---|
| `{"_id" : 1}` | **一个升序键** |
| `{"files_id" : 1, "n" : 1}` | **它捡起了 `fs.files` 的 `_id` 字段，所以它也是一个升序键** |

- **对策**：**如果你在 `"files_id"` 字段上创建一个 hashed 索引，那么每个文件会被随机分布到整个集群，而且一个文件永远被包含在单个 chunk 中。这是两全其美：写会均匀地落到所有分片，而读一个文件的数据只需命中单个分片。**

```javascript
> db.fs.chunks.ensureIndex({"files_id" : "hashed"})
> sh.shardCollection("test.fs.chunks", {"files_id" : "hashed"})
{ "collectionsharded" : "test.fs.chunks", "ok" : 1 }
```

> [!note] 两个补充点（p351）
> - **你必须新建一个 `{"files_id" : "hashed"}` 索引** —— **就本书写作时而言，mongos 不能使用复合索引的一个子集作为片键。**
> - **顺带一提：`fs.files` 集合可能需要、也可能不需要被分片，因为它会比 `fs.chunks` 小得多。你想分片也可以，但多半没必要。**

##### The Firehose Strategy（p351）

**场景**：如果你有些服务器比其他的更强，**你可能想让它们按比例承担比弱服务器更多的负载**。例如：你有一个能扛 **10 倍**于其他机器负载的分片，而你另有 **10 个**分片。

**做法**：**强制所有 insert 都去那个更强的分片，然后让 balancer 把较旧的 chunk 移到其他分片** → **这会给你更低延迟的写。**

**实现：把最高的 chunk 钉（pin）在更强的那个分片上**：

```javascript
// ① 给该分片划 zone
> sh.addShardToZone("<shard-name>", "10x")

// ② 把「升序键的当前值 ~ 无穷」钉到该分片，于是所有新写都去它
> sh.updateZoneKeyRange("<dbName.collName>", {"_id" : ObjectId()},
... {"_id" : MaxKey}, "10x")
```

- **现在所有 insert 都会被路由到最后一个 chunk，而它永远住在被划为 zone `"10x"` 的那个分片上。**

**问题与绕法（p351-352）**：

- **问题**：**从现在一直到无穷的范围都会被困在这个分片上，除非我们修改 zone key range。**
- **绕法**：**设一个 cron job，每天更新一次 key range**：

```javascript
> use config
> var zone = db.tags.findOne({"ns" : "<dbName.collName>",
... "max" : {"<shardKey>" : MaxKey}})
> zone.min.<shardKey> = ObjectId()
> db.tags.save(zone)
```

- **这样，前一天的所有 chunk 就能移到其他分片了。**

**另一个缺点**：**这种策略在扩展上需要做一些改动** —— **如果你最强的服务器已经扛不住涌进来的写量，没有什么简单的办法把负载在这台服务器与另一台之间分摊。**

> [!warning] 使用前提（p352，原文明确）
> **如果你没有一台高性能服务器可供 firehose，或者你没有使用 zone sharding，那就不要用升序键作为片键。**
> **如果你这么做了，所有写都会打到单个分片。**

##### Multi-Hotspot（p352）

**根本矛盾**：**Standalone mongod 服务器在做升序写时效率最高** —— 而**这与分片冲突：分片在写被摊到整个集群时效率最高**。

**技术思路**：**这里描述的技术本质上是创建多个 hotspot（热点）—— 最优情况下每个分片上几个 —— 于是写在集群间均匀平衡，而在分片内部是升序的。**

**实现：使用一个复合片键**：

| 片键部分 | 要求 | 作用 |
|---|---|---|
| **第一部分** | **一个粗略的、随机的、基数偏低（low-ish cardinality）的值** | 可以把第一部分的每个值想象成一个 chunk（图 16-6）。随着你插入更多数据，这最终会自行理顺，**虽然大概永远不会分得这么整齐（正好落在 `$minKey` 线上）**。但只要插入足够多的数据，**你最终应该大致做到「每个随机值一个 chunk」**；继续插入则会出现**多个具有相同随机值的 chunk** |
| **第二部分** | **一个升序键** | **在一个 chunk 内部，值永远是递增的**（图 16-7）。**于是如果你每个分片有一个 chunk，你就得到了完美的设置：每个分片上都是升序写**（图 16-8） |

**可扩展性权衡（p353，关键）**：

- **当然，把 n 个带 n 个热点的 chunk 摊在 n 个分片上并不太可扩展 —— 加一个新分片，它不会得到任何写，因为没有热点 chunk 可以放到它上面。**
- 因此：**你希望每个分片上有几个热点 chunk（给自己留出成长空间），但不要太多。**
- **有几个热点 chunk，会保持升序写的效率；但比如说在一个分片上放一千个热点，最终就等同于随机写。**

**形象化比喻（p355）**：

> [!note] 「一摞升序文档的栈」
> **可以把这个设置想象成：每个 chunk 是一摞升序文档的栈（a stack of ascending documents）。**
> **每个分片上有多个栈，每个栈升序增长，直到该 chunk 被分裂。**
> **一旦一个 chunk 被分裂，只有其中一个新 chunk 会成为热点 chunk —— 另一个 chunk 本质上就「死」了，再也不会增长。**
> **如果这些栈在各分片间均匀分布，写就会被均匀分布。**

> [!info] 建议复习原书图表：第 353-355 页 - 图 16-6 / 16-7 / 16-8
> 图 16-6：**chunk 的一个子集 —— 每个 chunk 包含一个单独的 state 以及一段 `_id` 值范围**。
> 图 16-7：**插入文档的一个样本列表（注意所有 `_id` 值都在递增）**。
> 图 16-8：**这些文档被切分进 chunk（注意在每个 chunk 内部，`_id` 值是递增的）**。
> 三图连贯的核心结论：**multi-hotspot = 片键「粗随机前缀 + 升序后缀」—— 这是「集群间写均匀」与「分片内写升序」唯一能兼得的办法；热点数量要少而够用，太多就退化成随机写。**

#### Shard Key Rules and Guidelines（p356）

- 在选择片键之前，有若干**实际限制**需要留意。
- **决定按哪个键分片、以及创建片键，应当让你想起建索引 —— 因为这两个概念是相似的。事实上，你的片键往往就只是你最常使用的那个索引（或者它的某种变体）。**

##### Shard Key Limitations（p356）

| 限制 | 说明 |
|---|---|
| **不能是数组** | **`sh.shardCollection()` 在任何键含数组值时会失败**，并且**不允许往该字段插入数组** |
| **片键值可否修改** | **文档一旦插入，其片键值是可以被修改的，除非该片键字段是不可变的 `_id` 字段。在 MongoDB 4.2 之前的旧版本中，是无法修改一个文档的片键值的。** |
| **特殊索引类型** | **大多数特殊类型的索引不能用于片键。特别是，你不能在一个地理空间（geospatial）索引上分片。** 而**使用 hashed 索引作为片键是允许的**（如前所述） |

##### Shard Key Cardinality（p356）

- **无论你的片键是跳来跳去还是稳定增长，重要的是选择一个取值会变化（vary）的键。**
- **与索引一样，分片在高基数（high-cardinality）字段上表现更好。**
- **反例**：若你有一个 `"logLevel"` 键，只有 `"DEBUG"`、`"WARN"`、`"ERROR"` 三个值 → **MongoDB 就无法把你的数据拆分成超过三个 chunk**（因为片键只有三个不同的值）。
- **对策**：**如果你有一个变化很小的键却仍想用它当片键，你可以在该键与一个变化更多的键上创建复合片键**，例如 `"logLevel"` 和 `"timestamp"`。
- **关键在于：这些键的组合必须具有高基数。**

#### Controlling Data Distribution（p356）

- **有时，自动的数据分发无法满足你的需求。** 本节给出「选一个片键、然后让 MongoDB 全自动做一切」之外的一些选项。
- **随着你的集群变得更大或更忙，这些方案会变得不那么实用。但对于小集群，你可能想要更多的控制权。**

##### Using a Cluster for Multiple Databases and Collections（p357）

**动机**：**MongoDB 会把集合均匀分布在集群里的每一个分片上** —— 存同质数据时这很好。但：

- 如果你有一个**价值较低**的 log 集合，你可能**不想**它占用你更昂贵服务器上的空间；
- 或者，如果你有一个强力分片，你可能想**只让它用于一个实时集合**，而不允许其他集合使用它。

**做法**：你可以创建独立的集群，但也可以**给 MongoDB 关于「你希望它把某些数据放哪」的具体指示** —— 使用 shell helper **`sh.addShardToZone()`**：

```javascript
> sh.addShardToZone("shard0000", "high")
> // shard0001 - no zone
> // shard0002 - no zone
> // shard0003 - no zone
> sh.addShardToZone("shard0004", "low")
> sh.addShardToZone("shard0005", "low")
```

```javascript
// 超重要的实时集合 → 只放 "high"
> sh.updateZoneKeyRange("super.important", {"<shardKey>" : MinKey},
... {"<shardKey>" : MaxKey}, "high")

// 低价值的日志集合 → 只放 "low"
> sh.updateZoneKeyRange("some.logs", {"<shardKey>" : MinKey},
... {"<shardKey>" : MaxKey}, "low")
```

| 要点 | 说明 |
|---|---|
| 第一条规则的含义 | "**对这个集合，从负无穷到正无穷，把它存在 tag 为 `high` 的分片上**" → **`super.important` 集合不会有任何数据被存放在其他任何服务器上** |
| 对其他集合的影响 | **注意这不影响其他集合的分布** —— **它们仍会在该分片与其他分片之间均匀分布** |
| 日志集合的结果 | 现在会在 **shard0004 和 shard0005 之间被均匀切分** |
| **不是即时的** | **给一个集合指派一个 zone key range 不会立刻生效。它是发给 balancer 的一条指令，声明「当它运行时，这些是移动该集合的可行目标」。** 因此，若整个 log 集合当前在 shard0002 上、或均匀分布各分片，**需要一点时间才能把所有 chunk 迁移到 shard0004 和 shard0005** |
| 一个分片可以有多个 zone | 例如把 shard0001~0005 全部加进 `"whatever"` → `normal.coll` 就在这五个分片间分布 |

```javascript
> sh.addShardToZone("shard0001", "whatever")
> sh.addShardToZone("shard0002", "whatever")
> sh.addShardToZone("shard0003", "whatever")
> sh.addShardToZone("shard0004", "whatever")
> sh.addShardToZone("shard0005", "whatever")
> sh.updateZoneKeyRange("normal.coll", {"<shardKey>" : MinKey},
... {"<shardKey>" : MaxKey}, "whatever")
```

> [!warning] 不能动态指派集合（p358，原文警示框）
> **你不能动态地指派集合 —— 也就是说，你不能说「当一个集合被创建时，随机把它安家（home）到某个分片」。**
> **不过，你可以搞一个 cron job，定期遍历并替你做这件事。**

**撤销操作**：

```javascript
> sh.removeShardFromZone("shard0005", "whatever")
```

> [!warning] 把某个 zone 的所有分片都移走的后果（p358）
> **如果你把某个 zone key range 所描述的 zone 中的所有分片都移走了（例如把 shard0000 从 zone `"high"` 移走），balancer 就不会再把数据分发到任何地方，因为没有任何有效的位置被列出。**
> **所有数据仍然可读可写；只是在你修改你的 tags 或 tag ranges 之前，它无法被迁移。**

```javascript
// 从 zone 移除一个 key range
// 指定的范围必须与之前为该 namespace 和某个 zone 定义的范围精确匹配（exact match）
> sh.removeRangeFromZone("some.logs", {"<shardKey>" : MinKey},
... {"<shardKey>" : MaxKey})
```

##### Manual Sharding（p358）

- **有时，出于复杂的需求或特殊的情况，你可能更希望对「哪些数据分布到哪」拥有完全的控制权。**
- **你可以关掉 balancer**（如果你不想数据被自动分发）**，并使用 `moveChunk` 命令手工分发数据。**

```javascript
// 连到任意一个 mongos（any mongos is fine），关闭 balancer
> sh.stopBalancer()
```

```javascript
// 关掉之后，确认没有迁移在进行中
> use config
> while(sh.isBalancerRunning()) {
...  print("waiting...");
...  sleep(1000);
... }
```

| 要点 | 说明 |
|---|---|
| 生效时机 | **如果当前有一个 migrate 正在进行，该设置要等这次 migrate 完成后才会生效。不过，一旦所有进行中的迁移结束，balancer 就会停止搬动数据。** |
| 查看 chunk 在哪 | `> use config` → `> db.chunks.find()` |
| **手工迁移** | **指定要迁移的那个 chunk 的下界（lower bound），并给出你想把它移到哪个分片的名字** |

```javascript
> sh.moveChunk(
... "test.manual.stuff",
... {user_id: NumberLong("-1844674407370955160")},
... "test-rs1")
```

> [!warning] 强烈建议改用自动分片（p359，原文明确结论）
> **除非你处于特殊情况，否则你应当使用 MongoDB 的自动分片，而不是手工来做。**
> **如果你最终在一个你没预料到的分片上出现了热点，你可能最后会把你的大部分数据都堆在那个分片上。**
> **特别地：不要把「手工设置非常规分布」与「运行 balancer」混在一起用 —— 如果 balancer 检测到 chunk 数量不均匀，它会简单地把你所有的手工成果重新洗牌，好让集合重新变得均匀平衡。**
> **如果你想要不均匀的 chunk 分布，请使用「Using a Cluster for Multiple Databases and Collections」一节讨论的 zone sharding 技术。**

> [!question] 第 16 章自测
> 1. 片键选定后还能改吗？选片键前要先回答哪四个问题？
> 2. 升序片键的两个不良性质是什么？什么是 max chunk？4.2 的 top chunk optimization 做了什么？
> 3. 随机片键唯一的缺点是什么？实验里 10,000 条数据大致如何分布？
> 4. location-based 片键靠什么机制实现？`sh.addShardToZone` / `sh.updateZoneKeyRange` 怎么用？是否即时生效？
> 5. hashed 片键的代价是什么？三条限制是什么？在空集合上建会怎样？
> 6. GridFS 的两个自动索引为什么不适合当片键？正确做法是什么？为什么 `fs.files` 一般不用分片？
> 7. Firehose 策略怎么实现？为什么需要 cron job？它的前提是什么？
> 8. Multi-Hotspot 的复合片键两部分分别是什么？为什么热点数量不能太多也不能太少？
> 9. 片键三条限制（数组 / 可修改性 / 特殊索引类型）分别是什么？4.2 前后有何变化？
> 10. 低基数字键会怎样？怎么救？
> 11. 把某 zone 的所有分片都移走会发生什么？`sh.removeRangeFromZone` 的范围匹配要求是什么？
> 12. 手工分片怎么关 balancer、怎么确认没有迁移在跑、怎么手工移动 chunk？为什么原文不建议这么干？

---

### 第 17 章 Sharding Administration（p361）

> [!abstract] 本章主线
> 分片集群的**运维三件事**：① 看清状态（成员是谁 / 数据在哪 / 连接有哪些）② 增删改集群成员 ③ 管理数据移动（balancer / chunk 大小 / 手工搬 chunk / jumbo chunk）。
> 一句话：**`sh.status()` 看状态、`config.*` 看真相、`sh.setBalancerState()` 控搬动、`flushRouterConfig` 清缓存。**

> [!tip] 本章覆盖 & 现实建议
> 与副本集一样，管理分片集群有多种选择；**手工管理只是其中一种**。如今**越来越常见**的是使用 **Ops Manager、Cloud Manager** 以及 **Atlas Database-as-a-Service（DBaaS）** 来完成**所有**集群管理。本章演示的则是**如何手工管理**一个分片集群：
> ① 检查集群状态 ② 添加、移除和更改集群成员 ③ 管理数据移动与手工搬数据

#### Seeing the Current State（p361）

> [!tip] 有若干 helper 可用来查明「什么数据在哪、分片有哪些、集群正在做什么」。

##### Getting a Summary with sh.status()（p361）

- **`sh.status()` 给出你的分片、数据库和分片集合的概览。**
- **如果 chunk 数量很少，它还会打印「哪些 chunk 在哪」的明细；否则它只会给出集合的片键，并报告每个分片有多少个 chunk。**

```javascript
> sh.status()
--- Sharding Status ---
sharding version: {
  "_id" : 1,
  "minCompatibleVersion" : 5,
  "currentVersion" : 6,
  "clusterId" : ObjectId("5bdf51ecf8c192ed922f3160")
}
shards:
  {  "_id" : "shard01",
     "host" : "shard01/localhost:27018,localhost:27019,localhost:27020",
     "state" : 1 }
  {  "_id" : "shard02",
     "host" : "shard02/localhost:27021,localhost:27022,localhost:27023",
     "state" : 1 }
  {  "_id" : "shard03",
     "host" : "shard03/localhost:27024,localhost:27025,localhost:27026",
     "state" : 1 }
active mongoses:
  "4.0.3" : 1
autosplit:
  Currently enabled: yes
balancer:
  Currently enabled:  yes
  Currently running:  no
  Failed balancer rounds in last 5 attempts:  0
  Migration Results for the last 24 hours:
    6 : Success
  databases:
    {  "_id" : "config",  "primary" : "config",  "partitioned" : true }
      config.system.sessions
        shard key: { "_id" : 1 }
        unique: false
        balancing: true
        chunks:
          shard01 1
          { "_id" : { "$minKey" : 1 } } -->>
          { "_id" : { "$maxKey" : 1 } } on : shard01 Timestamp(1, 0)
    {  "_id" : "video",  "primary" : "shard02",  "partitioned" : true,
       "version" :
          {  "uuid" : UUID("3d83d8b8-9260-4a6f-8d28-c3732d40d961"),
             "lastMod" : 1 } }
       video.movies
         shard key: { "imdbId" : "hashed" }
         unique: false
         balancing: true
         chunks:
           shard01 3
           shard02 4
           shard03 3
           { "imdbId" : { "$minKey" : 1 } } -->>
               { "imdbId" : NumberLong("-7262221363006655132") } on :
               shard01 Timestamp(2, 0)
           ...
```

| 要点 | 说明 |
|---|---|
| **verbose 模式** | **一旦 chunk 超过几个，`sh.status()` 会改为汇总 chunk 统计，而不是逐个打印。要看全部 chunk，运行 `sh.status(true)`**（`true` 告诉 `sh.status()` 要 verbose） |
| **数据来源** | **`sh.status()` 展示的所有信息都是从你的 `config` 数据库中收集来的** |

##### Seeing Configuration Information（p363）

- **关于你集群的全部配置信息，都保存在 config servers 上 `config` 数据库的各个集合里。**
- shell 有若干 helper 可以把这些信息以更易读的方式暴露出来。**但你总是可以直接查询 `config` 数据库来获取你集群的元数据。**

> [!warning] 永远不要直接连 config server（p363，原文警示框）
> **绝不要直接连接到你的 config servers，因为你不想冒「意外更改或删除 config server 数据」的风险。**
> **相反，连接到 mongos 进程，并像使用任何其他数据库那样使用 `config` 数据库来查看它的数据：**
>
> ```javascript
> > use config
> ```
>
> **如果你通过 mongos（而不是直连 config servers）来操作 config 数据，mongos 会确保你所有的 config servers 保持同步，并阻止各种危险操作，例如意外 drop 掉 `config` 数据库。**

- **一般而言，你不应该直接修改 `config` 数据库中的任何数据**（后续小节会注明例外）。**如果你改了任何东西，你通常必须重启你所有的 mongos 服务器才能看到它的效果。**

###### config.shards（p364）

- **`shards` 集合跟踪集群中的所有分片。**

```javascript
> db.shards.find()
{ "_id" : "shard01",
  "host" : "shard01/localhost:27018,localhost:27019,localhost:27020",
  "state" : 1 }
{ "_id" : "shard02",
  "host" : "shard02/localhost:27021,localhost:27022,localhost:27023",
  "state" : 1 }
{ "_id" : "shard03",
  "host" : "shard03/localhost:27024,localhost:27025,localhost:27026",
  "state" : 1 }
```

| 要点 | 说明 |
|---|---|
| `"_id"` 来源 | **分片的 `"_id"` 取自副本集的名字 —— 因此集群中的每一个副本集都必须有一个唯一的名字** |
| 自动更新 | **当你更新副本集配置（例如增删成员）时，`"host"` 字段会自动被更新** |

###### config.databases（p364）

- **`databases` 集合跟踪集群所知道的**、**分片的和未分片的**、**所有数据库**。

```javascript
> db.databases.find()
{ "_id" : "video", "primary" : "shard02", "partitioned" : true,
  "version" : { "uuid" : UUID("3d83d8b8-9260-4a6f-8d28-c3732d40d961"),
  "lastMod" : 1 } }
```

| 字段 | 含义 |
|---|---|
| `"partitioned"` | **如果对某个数据库运行过 `enableSharding`，它就是 `true`** |
| `"primary"` | **该数据库的 "home base"。默认情况下，该数据库中所有新集合都会被创建在该数据库的 primary shard 上** |

###### config.collections（p364）

- **`collections` 集合跟踪所有「已分片的」集合（未分片的集合不会被显示）。**

```javascript
> db.collections.find().pretty()
{
    "_id" : "config.system.sessions",
    "lastmodEpoch" : ObjectId("5bdf53122ad9c6907510c22d"),
    "lastmod" : ISODate("1970-02-19T17:02:47.296Z"),
    "dropped" : false,
    "key" : { "_id" : 1 },
    "unique" : false,
    "uuid" : UUID("7584e4cd-fac4-4305-a9d4-bd73e93621bf")
}
{
    "_id" : "video.movies",
    "lastmodEpoch" : ObjectId("5bdf72c021b6e3be02fabe0c"),
    "lastmod" : ISODate("1970-02-19T17:02:47.305Z"),
    "dropped" : false,
    "key" : { "imdbId" : "hashed" },
    "unique" : false,
    "uuid" : UUID("e6580ffa-fcd3-418f-aa1a-0dfb71bc1c41")
}
```

| 重要字段 | 含义 |
|---|---|
| `"_id"` | **集合的 namespace** |
| `"key"` | **片键**。本例中是 `"imdbId"` 上的一个 hashed 片键 |
| `"unique"` | 表示**片键不是一个唯一索引**。**默认情况下，片键不是唯一的** |

###### config.chunks（p365）

- **`chunks` 集合保存所有集合中每一个 chunk 的记录。**

```javascript
> db.chunks.find().skip(1).limit(1).pretty()
{
    "_id" : "video.movies-imdbId_MinKey",
    "lastmod" : Timestamp(2, 0),
    "lastmodEpoch" : ObjectId("5bdf72c021b6e3be02fabe0c"),
    "ns" : "video.movies",
    "min" : { "imdbId" : { "$minKey" : 1 } },
    "max" : { "imdbId" : NumberLong("-7262221363006655132") },
    "shard" : "shard01",
    "history" : [
        { "validAfter" : Timestamp(1541370579, 3096), "shard" : "shard01" }
    ]
}
```

| 最有用的字段 | 含义 |
|---|---|
| `"_id"` | **该 chunk 的唯一标识符。一般而言它是 namespace + 片键 + chunk 下界** |
| `"ns"` | **这个 chunk 来自哪个集合** |
| `"min"` | **该 chunk 范围中的最小值（含，inclusive）** |
| `"max"` | **该 chunk 中的所有值都小于这个值（不含）** |
| `"shard"` | **该 chunk 住在哪个分片上** |

> [!note] `"lastmod"` 的版本语义（p366，重要）
> **`"lastmod"` 字段跟踪 chunk 的版本。** 例如，若 chunk `video.movies-imdbId_MinKey` 被分裂成两个，我们就会需要一种方式，把新的、更小的两个 `video.movies-imdbId_MinKey` chunk 与它们此前「作为单个 chunk」的那个化身区分开。因此：
> - **Timestamp 值的第一个分量 = 该 chunk 被迁移到一个新分片的次数**
> - **Timestamp 值的第二个分量 = 分裂的次数**
> - **`"lastmodEpoch"` 字段指定该集合的创建 epoch。它用于在「集合被 drop 后又立刻被重建」的情况下，区分对同一个集合名的请求**
>
> **`sh.status()` 就是使用 `config.chunks` 集合来收集它的大部分信息的。**

###### config.changelog（p366）

- **`changelog` 集合对于「跟踪一个集群在做什么」很有用，因为它记录了所有已发生的分裂（splits）和迁移（migrations）。**

**分裂记录**（`details` 给出「原文档长什么样」以及「它被分裂成了什么」）：

```javascript
> db.changelog.find({what: "split"}).pretty()
{
    "_id" : "router1-2018-11-05T09:58:58.915-0500-5be05ab2f8c192ed922ffbe7",
    "server" : "bob",
    "clientAddr" : "127.0.0.1:64621",
    "time" : ISODate("2018-11-05T14:58:58.915Z"),
    "what" : "split",
    "ns" : "video.movies",
    "details" : {
        "before" : { "min" : {...2484315172280977547}, "max" : {...4436141279217488250},
                     "lastmod" : Timestamp(9, 1), ... },
        "left"  : { "min" : {...2484315172280977547}, "max" : {...3459137475094092005},
                     "lastmod" : Timestamp(9, 2), ... },
        "right" : { "min" : {...3459137475094092005}, "max" : {...4436141279217488250},
                     "lastmod" : Timestamp(9, 3), ... }
    }
}
```

- 上面展示的是一个集合的**第一次 chunk 分裂**长什么样。**注意每个新 chunk 的 `"lastmod"` 第二个分量被更新，分别变成 `Timestamp(9, 2)` 和 `Timestamp(9, 3)`。**

**迁移记录（p367，重要）**：

- **迁移要复杂一些，实际上会创建四个独立的 changelog 文档**：
  1. 一条标记 migrate 的**开始**
  2. **"from" 分片**一条
  3. **"to" 分片**一条
  4. **迁移最终确定时**的 commit 一条
- **中间那两条文档最有意思，因为它们给出了流程中每一步耗时的细分。这能让你判断究竟是磁盘、网络、还是别的什么造成了 migrate 的瓶颈。**

```javascript
> db.changelog.findOne({what: "moveChunk.to"})
{
    "_id" : "router1-2018-11-04T17:29:39.702-0500-5bdf72d32ad9c69075112f08",
    "server" : "bob",
    "clientAddr" : "",
    "time" : ISODate("2018-11-04T22:29:39.702Z"),
    "what" : "moveChunk.to",
    "ns" : "video.movies",
    "details" : {
        "min" : { "imdbId" : { "$minKey" : 1 } },
        "max" : { "imdbId" : NumberLong("-7262221363006655132") },
        "step 1 of 6" : 965,
        "step 2 of 6" : 608,
        "step 3 of 6" : 15424,
        "step 4 of 6" : 0,
        "step 5 of 6" : 72,
        "step 6 of 6" : 258,
        "note" : "success"
    }
}
```

- **`details` 中列出的每一步都被计时，`"stepN of N"` 消息显示每一步花了多少毫秒。**

**"from" 分片收到 mongos 的 `moveChunk` 命令后（五步）**：

1. **检查命令参数。**
2. **与 config servers 确认它能获取用于该 migrate 的分布式锁。**
3. **尝试联系 "to" 分片。**
4. **拷贝数据。这被称为并记录为「the critical section（临界区）」。**
5. **与 "to" 分片和 config servers 协调，确认这次迁移。**

> [!warning] 网络抖动会让 mongod 就地关闭（p368）
> **注意：从 `"step4 of 6"` 开始，"to" 和 "from" 分片必须保持密切通信 —— 这些分片会彼此直接对话，并与 config server 对话，以执行这次迁移。**
> **如果 "from" 服务器在最后几步期间网络连通性不稳定（flaky），它可能最终陷入一种「既无法撤销这次迁移、也无法继续推进」的状态。在这种情况下，该 mongod 会关闭（shut down）。**

**"to" 分片收到 "from" 分片的命令后（p369，六步）**：

| 步骤 | 动作 |
|---|---|
| 1 | **迁移索引。** 如果这个分片此前从未持有过被迁移集合的 chunk，它需要知道哪些字段被索引了。**如果这不是该集合的 chunk 第一次被移到这个分片，那么这应当是一个 no-op。** |
| 2 | **删除该 chunk 范围中任何既存的数据。** 可能有残留自一次失败的迁移或恢复流程的数据，我们不想它们干扰当前数据 |
| 3 | **把该 chunk 中的所有文档拷贝到 "to" 分片** |
| 4 | **在 "to" 分片上重放拷贝期间发生在这些文档上的所有操作** |
| 5 | **等待 "to" 分片把新迁移来的数据复制到多数派服务器** |
| 6 | **通过修改该 chunk 的元数据（声明它现在住在 "to" 分片上）来提交这次迁移** |

###### config.settings（p369）

- **这个集合包含代表当前 balancer 设置与 chunk 大小的文档。**
- **通过修改这个集合里的文档，你可以打开或关闭 balancer、或者改变 chunk 大小。**
- **注意：要修改这个集合里的值，你应当始终连接到 mongos，而不是直接连到 config servers。**

##### Tracking Network Connections（p370）

> [!tip] 集群各组件之间有大量连接。本节覆盖一些**分片特有的**信息（网络详见第 24 章）。

###### Getting Connection Statistics（p370）

- **`connPoolStats` 命令返回「从当前数据库实例到分片集群或副本集其他成员的、已打开的出向连接」的相关信息。**
- **为了避免干扰任何正在运行的操作，`connPoolStats` 不获取任何锁（does not take any locks）。因此在它收集信息的过程中，计数可能略有变化，导致 hosts 与 pools 的连接计数之间出现细微差异。**

```javascript
> db.adminCommand({"connPoolStats": 1})
{
    "numClientConnections" : 10,
    "numAScopedConnections" : 0,
    "totalInUse" : 0,
    "totalAvailable" : 13,
    "totalCreated" : 86,
    "totalRefreshing" : 0,
    "pools" : { ... },
    "hosts" : { ... },
    "replicaSets" : { ... },
    "ok" : 1
}
```

| 字段 | 含义 |
|---|---|
| **`"totalAvailable"`** | 从当前 mongod/mongos 实例到分片集群或副本集其他成员的**可用出向连接总数** |
| **`"totalCreated"`** | 当前实例**曾经创建过的**出向连接总数 |
| **`"totalInUse"`** | 当前**正在使用中**的出向连接总数 |
| **`"totalRefreshing"`** | 当前**正在被刷新**的出向连接总数 |
| **`"numClientConnections"`** | 当前实例的**活跃与已存储的出向同步连接**数。**它们构成 `totalAvailable`、`totalCreated`、`totalInUse` 所报连接的一个子集** |
| **`"numAScopedConnection"`** | **活跃与已存储的出向 scoped 同步连接**数，同样是上述三者的子集 |
| **`"pools"`** | 按**连接池**分组的连接统计（in use / available / created / refreshing）。**一个 mongod 或 mongos 有两大类出向连接池：**<br>— **DBClient-based pools（"write path"）**，在 `pools` 文档中由字段名 **`"global"`** 标识<br>— **NetworkInterfaceTL-based pools（"read path"）** |
| **`"hosts"`** | 按**主机**分组的连接统计，报告当前 mongod/mongos 实例与分片集群/副本集每个成员之间的连接 |

> [!warning] 看到"连到其他分片"的连接不要慌（p376，原文明确说明）
> **你可能会在 `connPoolStats` 的输出中看到连到其他分片的连接。这些连接表明「分片正在连到其他分片以迁移数据」—— 一个分片的 primary 会直接连到另一个分片的 primary，并"suck（吸）"它的数据。**
> **当一次迁移发生时，一个分片会建立一个 `ReplicaSetMonitor`（一个监控副本集健康状态的进程）来跟踪迁移对端那个分片的健康状况。mongod 从不销毁这个 monitor，所以你可能在某个副本集的日志里看到关于另一个副本集成员的消息。**
> **这完全是正常的，对你的应用没有任何影响。**

###### Limiting the Number of Connections（p376）

**为什么会连接爆炸**：

- **当一个客户端连接到 mongos 时，mongos 会创建一条到至少一个分片的连接来传递该客户端的请求。因此，每一个进入 mongos 的客户端连接，都会产生至少一条从 mongos 到分片的出向连接。**
- **如果你有很多 mongos 进程，它们可能创建出超过你分片所能承受的连接数 —— 默认情况下一个 mongos 最多接受 65,536 条连接（与 mongod 相同），所以如果你有 5 个 mongos 进程、每个有 10,000 个客户端连接，它们可能在试图创建 50,000 条到某个分片的连接！**

**对策**：用 **`--maxConns`** 选项限制 mongos 能创建的连接数。

**单个 mongos 可用的最大连接数公式（p377）**：

```
maxConns = maxConnsPrimary − (numMembersPerReplicaSet × 3) −
(other x 3) / numMongosProcesses
```

| 分量 | 含义 |
|---|---|
| `maxConnsPrimary` | **Primary 上的最大连接数，通常设为 20,000**，以避免被来自 mongos 的连接压垮 |
| `(numMembersPerReplicaSet × 3)` | **primary 为每个 secondary 创建一条连接，而每个 secondary 又创建两条到 primary 的连接，合计三条** |
| `(other x 3)` | **Other 是可能连接到你的 mongod 的杂项进程数量**，例如**监控或备份 agent、直接用于管理的 shell 连接、或为迁移而连到其他分片的连接** |
| `numMongosProcesses` | 分片集群中 mongos 的**总数** |

> [!warning] `--maxConns` 的实际行为（p377）
> **注意 `--maxConns` 只是阻止 mongos 创建超过这个数量的连接。当这个上限被达到时，它并不会做什么特别有用的事 —— 它只会阻塞请求，等待连接被"释放"（freed）。**
> **因此，你必须防止你的应用用到这么多连接，尤其是在你的 mongos 进程数量增长的时候。**

**连接与宕机的关系（p377-378）**：

| 情形 | 行为 |
|---|---|
| **干净退出** | **当一个 MongoDB 实例干净退出时，它会在停止之前关闭所有连接。曾经连接到它的成员会立刻在这些连接上收到 socket 错误，并能够刷新它们。** |
| **突然下线**（断电、崩溃、网络问题） | **它多半不会干净地关闭它的所有 socket。此时集群中其他服务器可能一直认为它们的连接是健康的，直到它们试图在其上执行一个操作。到那时它们会收到一个错误，并刷新该连接（如果该成员那时已经起来了）。** |

- **当连接只有几条时，这个过程很快。但是当有数千条连接必须被一条条刷新时，你可能收到大量错误** —— 因为**到那个宕掉成员的每一条连接都必须被尝试、被判定为坏掉、再被重新建立**。
- **除了重启那些陷入"重连风暴（reconnection storm）"的进程之外，并没有什么特别好的办法可以防止这一点。**

#### Server Administration（p378）

> [!tip] 随着集群增长，你需要添加容量或更改配置。本节覆盖如何在集群中**添加和移除服务器**。

##### Adding Servers（p378）

| 加什么 | 怎么做 |
|---|---|
| **新的 mongos 进程** | **你可以随时添加。确保它们的 `--configdb` 选项指定了正确的那组 config servers，它们就应该立刻可供客户端连接。** |
| **新的分片** | **使用 `addShard` 命令**（如第 15 章所示） |

##### Changing Servers in a Shard（p378）

- **要更改一个分片的成员构成：直接连接到该分片的 primary（不要通过 mongos），然后发起一次副本集 reconfig。**
- **集群配置会自动拾取这个变更，并自动更新 `config.shards`。不要手工修改 `config.shards`。**
- **唯一的例外是：如果你是用 standalone 服务器（而非副本集）作为分片来启动你的集群的。**

###### Changing a shard from a standalone server to a replica set（p378）

- **最简单的做法是：添加一个新的、空的副本集分片，然后移除那个 standalone 服务器分片（如「Removing a Shard」一节所述）。迁移会负责把你的数据搬到新分片。**

##### Removing a Shard（p378）

> [!warning] 一般原则（p378）
> **一般而言，分片不应该被从集群中移除。如果你在频繁地添加和移除分片，你就是在给系统施加远超必要的压力。**
> **如果你加了太多分片，更好的做法是让你的系统成长到配得上它们（grow into them），而不是把它们移除、以后再加回来。**
> **不过，如果有必要，你是可以移除分片的。**

**流程**：

1. **首先确保 balancer 是开着的。** **balancer 会承担起「把你想移除的那个分片上的所有数据搬到其他分片」的任务，这个过程叫做 draining（排空）。**

```javascript
> db.adminCommand({"removeShard" : "shard03"})
{
    "msg" : "draining started successfully",
    "state" : "started",
    "shard" : "shard03",
    "note" : "you need to drop or movePrimary these databases",
    "dbsToMove" : [ ],
    "ok" : 1,
    "operationTime" : Timestamp(1541450091, 2),
    "$clusterTime" : { ... }
}
```

2. **如果要搬的 chunk 很多或很大，draining 可能耗时很久。如果你有 jumbo chunks（见「Jumbo Chunks」一节），你可能必须临时增大 chunk 大小，才能让 draining 搬动它们。**

3. **想跟踪搬了多少，就再运行一次 `removeShard` 来得到当前状态：**

```javascript
> db.adminCommand({"removeShard" : "shard02"})
{
    "msg" : "draining ongoing",
    "state" : "ongoing",
    "remaining" : {
        "chunks" : NumberLong(3),
        "dbs" : NumberLong(0)
    },
    "note" : "you need to drop or movePrimary these databases",
    "dbsToMove" : [
          "video"
       ],
    "ok" : 1, ...
}
```

- **你可以想运行多少次 `removeShard` 就运行多少次。**

**draining 期间 chunk 数会先增加（p380，反直觉）**：

- **chunk 可能必须先被分裂才能被移动，所以在 drain 期间你可能看到系统中的 chunk 数量增加。**
- 例：一个五分片集群的 chunk 分布为 `test-rs0: 10 / test-rs1: 10 / test-rs2: 10 / test-rs3: 11 / test-rs4: 11`，**共 52 个 chunk**。如果移除 `test-rs3`，我们可能最终得到：
  ```
  test-rs0    15
  test-rs1    15
  test-rs2    15
  test-rs4    15
  ```
  **集群现在有 60 个 chunk，其中 18 个来自分片 test-rs3（11 个是原本就在那儿的，7 个是 draining 的分裂产生的）。**

**还有 primary 数据库的情况（p380-381）**：

- **一旦所有 chunk 都搬完了，如果仍有数据库把被移除的分片作为它们的 primary，你就必须先把它们移除，该分片才能被移除。**
- **分片集群中的每个数据库都有一个 primary shard。如果你要移除的那个分片同时也是集群中某个数据库的 primary，`removeShard` 会在 `"dbsToMove"` 字段里列出该数据库。**
- **要完成移除，你必须：要么 ① 在把该分片的所有数据迁移走之后，把这个数据库移到一个新分片；要么 ② drop 掉这个数据库（删除相关的数据文件）。**

```javascript
> db.adminCommand({"movePrimary" : "video", "to" : "shard01"})
{ "ok" : 1, "operationTime" : Timestamp(1541450554, 12), "$clusterTime" : { ... } }
```

```javascript
> db.adminCommand({"removeShard" : "shard02"})
{
    "msg" : "removeshard completed successfully",
    "state" : "completed",
    "shard" : "shard03",
    "ok" : 1, "operationTime" : Timestamp(1541450619, 2), "$clusterTime" : { ... }
}
```

| 要点 | 说明 |
|---|---|
| 最后再跑一次是否必要 | **这并非绝对必要，但它确认你已经完成了整个流程。如果没有任何数据库以该分片为 primary，那么一旦所有 chunk 都迁出了该分片，你就会立刻得到这个响应。** |

> [!warning] draining 无法中止（p381，原文警示框）
> **一旦你开始了一个分片的 draining，就没有内置的办法把它停下来。**

#### Balancing Data（p381）

> [!tip] **一般而言 MongoDB 会自动负责平衡数据。** 本节覆盖如何**启用和禁用**这种自动平衡，以及如何**干预**平衡过程。

##### The Balancer（p382）

- **关闭 balancer 几乎是任何管理活动的前置条件（prerequisite）。有一个 shell helper 让这更容易：**

```javascript
> sh.setBalancerState(false)
```

- **关掉 balancer 之后，新的一轮平衡不会开始；但关掉它并不会强制正在进行的一轮立即停止 —— 迁移一般无法「说停就停」（migrations generally cannot stop on a dime）。**
- **因此，你应该检查 `config.locks` 集合，看是否仍有一轮平衡在进行：**

```javascript
> db.locks.find({"_id" : "balancer"})["state"]
0
```

- **`0` 表示 balancer 是关闭的。**

**迁移的代价（p382）**：

> [!note] **平衡会给你的系统带来负载**：**目标分片必须向源分片查询一个 chunk 中的全部文档并插入它们，然后源分片必须把它们删除。**

**两种特别容易引发性能问题的情形**：

| # | 情形 |
|---|---|
| 1 | **使用一个热点片键会强制持续不断的迁移**（因为所有新 chunk 都会在热点上被创建）。**你的系统必须有能力处理从你的热点分片上涌出的那股数据流。** |
| 2 | **添加一个新分片会触发一连串迁移**，因为 balancer 要尝试填充它 |

**设置平衡窗口（p382-383）**：

- **如果你发现迁移正在影响你应用的性能，你可以在 `config.settings` 集合里为平衡安排一个窗口。运行下面的 update，只允许在下午 1 点到 4 点之间平衡。先确保 balancer 是开着的，然后安排窗口：**

```javascript
> sh.setBalancerState( true )
{ "ok" : 1, ... }
> db.settings.update(
   { _id: "balancer" },
   { $set: { activeWindow : { start : "13:00", stop : "16:00" } } },
   { upsert: true }
)
WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 1 })
```

> [!warning] 设了窗口就要监控（p383）
> **如果你设置了一个平衡窗口，请密切监控它，以确保 mongos 确实能在你分配给它的时间内保持你的集群平衡。**

> [!warning] 手工平衡 × 自动 balancer 的陷阱（p383，经典场景）
> **如果你打算把手工平衡与自动 balancer 结合起来用，必须小心 —— 因为自动 balancer 总是根据集合的当前状态来决定搬什么，而不考虑集合的历史。**
> 例：假设 shardA 和 shardB 各持有 500 个 chunk。shardA 收到大量写，于是你关掉 balancer 并把 30 个**最活跃**的 chunk 移到 shardB。**如果你在此时把 balancer 打开，它会立刻冲进来，把 30 个 chunk（可能是不同的 30 个）从 shardB 搬回 shardA，以平衡 chunk 计数。**
> **要防止这一点：在启动 balancer 之前，先从 shardB 把 30 个静止的（quiescent）chunk 移到 shardA。** 这样分片之间就没有不平衡，balancer 就会乐于保持现状。
> **另一个办法：在 shardA 的 chunk 上执行 30 次分裂，把 chunk 计数拉平。**

> [!note] balancer 只按「chunk 数量」衡量，不按数据量（p383，高频考点）
> **注意 balancer 只使用「chunk 的数量」作为指标，而不使用数据的大小。移动一个 chunk 称为一次迁移（migration），这就是 MongoDB 在你的集群间平衡数据的方式。**
> **因此，一个持有少量大 chunk 的分片，可能成为「从持有许多小 chunk（但总数据量更小）的分片」迁移过来的目标。**

##### Changing Chunk Size（p383）

| 要点 | 说明 |
|---|---|
| chunk 里的文档数 | **可以从零到数百万个文档** |
| 大小与迁移 | **一般而言，chunk 越大，把它迁移到另一个分片所需的时间就越长** |
| 第 14 章的 1 MB | **我们用了 1 MB 的 chunk 大小，以便容易且快速地看到 chunk 移动。这在在线系统里一般是不切实际的** —— **MongoDB 为了保持各分片之间只差几 MB，会做大量不必要的工作** |
| **默认值** | **默认情况下 chunk 是 64 MB** —— **这一般在「迁移的容易程度」与「迁移 churn」之间提供了良好的平衡** |

```javascript
> db.settings.findOne()
{
    "_id" : "chunksize",
    "value" : 64
}
> db.settings.save({"_id" : "chunksize", "value" : 32})
WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 1 })
```

- 上面的 update 会把 chunk 大小改成 **32 MB**。
- **但已有的 chunk 不会立刻被改变 —— 自动分裂只在 insert 或 update 时发生。因此，如果你调小了 chunk 大小，可能需要一段时间所有 chunk 才会分裂到新的大小。**
- **分裂无法被撤销（Splits cannot be undone）。如果你调大 chunk 大小，已有的 chunk 只会通过插入或更新继续增长，直到达到新的大小。**
- **chunk 大小的允许范围是 1 到 1,024 MB（含端点，inclusive）。**
- **注意这是一个集群范围（cluster-wide）的设置：它影响所有集合和数据库。因此，如果你需要一个集合用小 chunk、另一个集合用大 chunk，你可能不得不妥协取一个介于两个理想值之间的 chunk 大小（或者把这些集合放到不同的集群里）。**

> [!note] 何时调大（p384）
> **如果 MongoDB 在做太多迁移、或者你的文档很大，你可能想要增大你的 chunk 大小。**

##### Moving Chunks（p384）

- **如前面提到的，一个 chunk 中的所有数据都住在某个分片上。如果那个分片最终比其他分片拥有更多 chunk，MongoDB 会把一些 chunk 搬离它。**
- **你也可以用 `moveChunk` shell helper 手工移动 chunk：**

```javascript
> sh.moveChunk("video.movies", {imdbId: 500000}, "shard02")
{ "millis" : 4079, "ok" : 1 }
```

| 要点 | 说明 |
|---|---|
| 语义 | **把包含 `"imdbId"` 为 500000 的那个文档所在的 chunk，移到名为 shard02 的分片** |
| 定位方式 | **你必须使用片键（本例中是 `"imdbId"`）来找到要移动哪个 chunk** |
| 怎么指定 chunk | **一般而言，最简单的办法是用它的下界（lower bound）来指定一个 chunk；不过该 chunk 中的任何值都可以（上界不行，因为它实际上并不在这个 chunk 里）** |
| 阻塞性 | **这个命令会在返回之前完成移动，所以它可能要跑一会儿。如果耗时很久，日志是观察它在做什么的最佳位置。** |

**chunk 太大时 mongos 会拒绝移动（p384-385）**：

```javascript
> sh.moveChunk("video.movies", {imdbId: NumberLong("8345072417171006784")}, "shard02")
{
    "cause" : {
        "chunkTooBig" : true,
        "estimatedChunkSize" : 2214960,
        "ok" : 0,
        "errmsg" : "chunk too big to move"
    },
    "ok" : 0,
    "errmsg" : "move failed"
}
```

**对策：先用 `splitAt` 手工分裂该 chunk**：

```javascript
> db.chunks.find({ns: "video.movies", "min.imdbId":
  NumberLong("6386258634539951337")}).pretty()
{
    "_id" : "video.movies-imdbId_6386258634539951337",
    "ns" : "video.movies",
    "min" : { "imdbId" : NumberLong("6386258634539951337") },
    "max" : { "imdbId" : NumberLong("8345072417171006784") },
    "shard" : "shard02",
    "lastmod" : Timestamp(1, 9),
    "lastmodEpoch" : ObjectId("5bdf72c021b6e3be02fabe0c"),
    "history" : [ { "validAfter" : Timestamp(1541370559, 4), "shard" : "shard02" } ]
}
> sh.splitAt("video.movies", {"imdbId": NumberLong("7000000000000000000")})
{ "ok" : 1, "operationTime" : Timestamp(1541453304, 1), "$clusterTime" : { ... } }
> db.chunks.find({ns: "video.movies", "min.imdbId":
  NumberLong("6386258634539951337")}).pretty()
{
    "_id" : "video.movies-imdbId_6386258634539951337",
    "lastmod" : Timestamp(15, 2),
    "lastmodEpoch" : ObjectId("5bdf72c021b6e3be02fabe0c"),
    "ns" : "video.movies",
    "min" : { "imdbId" : NumberLong("6386258634539951337") },
    "max" : { "imdbId" : NumberLong("7000000000000000000") },
    "shard" : "shard02",
    "history" : [ { "validAfter" : Timestamp(1541370559, 4), "shard" : "shard02" } ]
}
```

- **一旦该 chunk 被分裂成更小的块，它就应当可以被移动了。**
- **替代方案：你也可以抬高 max chunk size 然后移动它 —— 但你应该尽可能把大 chunk 拆开。**
- **不过有些时候 chunk 就是拆不开 —— 这就是下一节的情形。**

> [!info] 原文脚注（p386，脚注 1）
> **MongoDB 4.4 计划在 `moveChunk` 函数中新增一个参数 `forceJumbo`，并新增一个 balancer 配置设置 `attemptToBalanceJumboChunks`，以应对 jumbo chunks。**（细节见原文引用的 JIRA ticket。）

##### Jumbo Chunks（p386）

**成因示例**：假设你选择了 `"date"` 字段作为片键，而这个集合里的 `"date"` 是一个形如 `"year/month/day"` 的字符串 → **这意味着 mongos 每天最多只能创建一个 chunk**。这在一段时间内工作良好，**直到你的应用突然爆红（goes viral）、某一天拿到了平时一千倍的流量。**

- **这一天那个 chunk 会比任何其他天的大得多，但它同时也完全无法被分裂（completely unsplittable），因为每一个文档的片键都是同一个值。**

**定义（p386-387，必背）**：

> [!note] **一旦一个 chunk 大于 `config.settings` 中设置的 max chunk size，balancer 就不被允许搬动这个 chunk。这些「无法分裂、无法搬动」的 chunk 被称为 jumbo chunks，并且它们处理起来很不方便。**

**后果推演（p387）**：

- 例：三个分片 shard1、shard2、shard3。如果你使用升序热点片键模式，所有写都会去同一个分片（假设是 shard1）。
- **分片 primary mongod 会请求 balancer 把每个新的 top chunk 均匀地分到其他分片，但 balancer 唯一能搬的只有非 jumbo chunk，于是它会把所有小 chunk 迁离这个热分片。**
- **现在所有分片都拥有大致相同数量的 chunk，但 shard2 和 shard3 的所有 chunk 都小于 64 MB；而且如果 jumbo chunk 在持续产生，shard1 上越来越多的 chunk 会大于 64 MB。**
- **因此 shard1 会比另外两个快得多地被填满 —— 尽管三个分片之间的 chunk 数量是完全平衡的。**

**两个诊断信号（p387）**：

| # | 信号 |
|---|---|
| 1 | **你存在 jumbo chunk 问题的指标之一是：某一个分片的大小增长得比其他分片快得多** |
| 2 | **你也可以查看 `sh.status()` 的输出 —— jumbo chunk 会被标记上 `jumbo` 属性** |

```javascript
> sh.status()
...
    { "x" : -7 } -->> { "x" : 5 } on : shard0001
    { "x" : 5 } -->> { "x" : 6 } on : shard0001 jumbo
    { "x" : 6 } -->> { "x" : 7 } on : shard0001 jumbo
    { "x" : 7 } -->> { "x" : 339 } on : shard0001
...
```

**用 `dataSize` 命令检查 chunk 大小（p387-388）**：

```javascript
// ① 先用 config.chunks 找出 chunk 范围
> use config
> var chunks = db.chunks.find({"ns" : "acme.analytics"}).toArray()

// ② 再用这些范围找出可能是 jumbo 的 chunk
> use <dbName>
> db.runCommand({"dataSize" : "<dbName.collName>",
... "keyPattern" : {"date" : 1}, // shard key
... "min" : chunks[0].min,
... "max" : chunks[0].max})
{
    "size" : 33567917,
    "numObjects" : 108942,
    "millis" : 634,
    "ok" : 1, ...
}
```

> [!warning] `dataSize` 要扫数据（p387-388）
> **不过要小心 —— `dataSize` 命令确实必须扫描该 chunk 的数据，才能算出它有多大。**
> **如果可以，请用你对自己数据的了解来缩小搜索范围：jumbo chunk 是在某个特定日期产生的吗？** 例如，如果 **7 月 1 日**是非常繁忙的一天，就去查找片键范围中包含那一天的那些 chunk。
> **如果你在使用 GridFS 并按 `"files_id"` 分片，你可以查看 `fs.files` 集合来得到某个文件的大小。**

###### Distributing jumbo chunks（p388）

- **要修复一个被 jumbo chunk 打破平衡的集群，你必须把它们均匀地分布到各分片之间。**
- **这是一个复杂的手工过程，但不应造成任何停机（可能造成变慢，因为你会迁移大量数据）。**

**术语**：下文把持有 jumbo chunk 的那个分片称为 **"from" shard**，jumbo chunk 被迁移到的那些分片称为 **"to" shards**。**你可能希望从多个 "from" 分片上搬走 chunk —— 对每个都重复这些步骤。**

| 步骤 | 操作 |
|---|---|
| **1** | **关闭 balancer。你不希望 balancer 在这个过程中试图"帮忙"：** `> sh.setBalancerState(false)` |
| **2** | **MongoDB 不允许你搬动大于 max chunk size 的 chunk，所以临时增大 chunk 大小。记下你原来的 chunk 大小，然后把它改成某个很大的值，比如 10000。chunk 大小以兆字节（megabytes）为单位：** `> use config` → `> db.settings.findOne({"_id" : "chunksize"})` → `> db.settings.save({"_id" : "chunksize", "value" : 10000})` |
| **3** | **使用 `moveChunk` 命令把 jumbo chunk 搬离 "from" 分片** |
| **4** | **在 "from" 分片上剩余的 chunk 上运行 `splitChunk`，直到它的 chunk 数量与 "to" 分片大致相同** |
| **5** | **把 chunk 大小改回它的原值：** `> db.settings.save({"_id" : "chunksize", "value" : 64})` |
| **6** | **打开 balancer：** `> sh.setBalancerState(true)` |

- **当 balancer 再次被打开时，它又会无法搬动那些 jumbo chunk —— 它们本质上是被自己的大小"钉"在原地（held in place by their size）。**

###### Preventing jumbo chunks（p389）

- **随着你存储的数据量增长，上一节描述的手工过程会变得难以为继（unsustainable）。因此，如果你正被 jumbo chunk 问题困扰，你应当把「防止它们形成」作为一件优先事项。**
- **为了防止 jumbo chunk，请修改你的片键使其具有更细的粒度（more granularity）。**
- **你希望：几乎每一个文档都有一个唯一的片键值，或者至少永远不会有「超过一个 chunk size 那么多的数据」拥有同一个片键值。**

| 原片键 | 改进办法 |
|---|---|
| `year/month/day` | **可以通过加上小时、分钟和秒来快速变得更细粒度** |
| 粗粒度字段（如 log level） | **在片键上加第二个具有高粒度（a lot of granularity）的字段**，例如**一个 MD5 hash 或 UUID** |

- **这样，即使第一个字段对很多文档来说是相同的，你也总能够分裂一个 chunk。**

##### Refreshing Configurations（p389）

- **最后一个提示：有时候 mongos 不会正确地从 config servers 更新它的配置。**
- **如果你得到一个你没预料到的配置，或者某个 mongos 看起来是过时的、或者找不到你明确知道存在的数据，请使用 `flushRouterConfig` 命令来手工清空所有缓存：**

```javascript
> db.adminCommand({"flushRouterConfig" : 1})
```

- **如果 `flushRouterConfig` 不起作用，重启你所有的 mongos 或 mongod 进程会清空任何缓存数据。**

> [!question] 第 17 章自测
> 1. `sh.status()` 什么时候打印 chunk 明细、什么时候只汇总？怎么看全部 chunk？它的数据从哪来？
> 2. 为什么不能直连 config server？应该通过什么访问 `config` 库？改了 config 数据后通常要做什么？
> 3. `config.shards` / `databases` / `collections` / `chunks` / `changelog` / `settings` 各存什么？
> 4. `config.chunks` 里 `min`/`max` 哪个闭哪个开？`lastmod` 的两个 Timestamp 分量各表示什么？
> 5. 一次迁移会写几条 changelog？中间两条为什么最有价值？"from" 五步和 "to" 六步分别是什么？"critical section" 指哪一步？
> 6. `connPoolStats` 的 `totalAvailable`/`totalCreated`/`totalInUse` 是什么？`pools` 里 `"global"` 表示哪类池？
> 7. mongos 默认最多多少连接？`maxConns` 公式的四个分量是什么？到达上限后 mongos 会怎样？
> 8. 移除分片时 `dbsToMove` 是干什么的？为什么 drain 期间 chunk 数会变多？drain 能中止吗？
> 9. 怎么确认 balancer 真的停了（查哪个集合、什么值）？手工平衡 + 自动 balancer 混用会出什么问题、怎么防？
> 10. 默认 chunk 大小是多少？允许范围？调小/调大后已有 chunk 会怎样？
> 11. `moveChunk` 怎么定位 chunk？上界为什么不行？chunk 太大时怎么办？
> 12. 什么是 jumbo chunk？两个诊断信号是什么？手工分布的六步是什么？怎么从片键上预防？
> 13. mongos 配置看起来过时了怎么办？

---

## Part V. Application Administration（p391）

> [!abstract] 第五部分主线
> 前四部分是「怎么把 MongoDB 搭起来、拆开来」，第五部分是「**上线之后怎么管**」：第 18 章看应用在做什么（慢查询、统计、命令行工具）→ 第 19 章安全 → 第 20 章持久性 → 第 21 章生产部署 → 第 22 章监控 → 第 23 章备份 → 第 24 章部署。
> 一句话：**能看到系统在做什么，才谈得上优化；能备份，才谈得上安全。**

### 第 18 章 Seeing What Your Application Is Doing（p393）

> [!abstract] 本章主线
> 应用上线之后，**你怎么知道它在做什么**？本章回答三件事：**MongoDB 在跑什么查询、写了多少数据、以及它实际在做什么的细节**。
> 三板斧：**`db.currentOp()` 抓当下 → `system.profile` 抓历史 → `mongotop`/`mongostat` 抓实时全貌**；容量侧靠 `Object.bsonsize()` / `stats()` 量尺寸。

> [!tip] 本章覆盖
> ① 找出慢操作并杀掉它们 ② 获取并解读集合与数据库的统计信息 ③ 使用命令行工具给出 MongoDB 在做什么的图景

#### Seeing the Current Operations（p393）

> [!note] 为什么先看 currentOp
> **找慢操作的一个简单办法是看正在跑什么。任何慢的东西更有可能出现、并且已经运行了更久。这并不保证，但这是看出「什么可能在拖慢应用」的一个好的第一步。**

```javascript
> db.currentOp()
{
  "inprog": [{
    "type" : "op",
    "host" : "eoinbrazil-laptop-osx:27017",
    "desc" : "conn3",
    "connectionId" : 3,
    "client" : "127.0.0.1:57181",
    "appName" : "MongoDB Shell",
    "clientMetadata" : { ... },
    "active" : true,
    "currentOpTime" : "2019-09-03T23:25:46.380+0100",
    "opid" : 13594,
    "lsid" : { ... },
    "secs_running" : NumberLong(0),
    "microsecs_running" : NumberLong(969),
    "op" : "insert",
    "ns" : "sample_mflix.items",
    "command" : { "insert" : "items", "ordered" : false, "$db" : "sample_mflix" },
    "numYields" : 0,
    "locks" : { "ParallelBatchWriterMode" : "r", "ReplicationStateTransition" : "w",
                "Global" : "w", "Database" : "w", "Collection" : "w" },
    "waitingForLock" : false,
    "lockStats" : { ... },
    "waitingForFlowControl" : false,
    "flowControlStats" : { "acquireCount" : NumberLong(4) }
  }],
  "ok": 1
}
```

**重要字段释义（p395-396）**：

| 字段 | 含义 |
|---|---|
| **`"opid"`** | **该操作的唯一标识符。你可以用这个数字来 kill 一个操作**（见「Killing Operations」） |
| **`"active"`** | **该操作是否在运行。如果此字段为 `false`，意味着该操作已经 yield（让出），或正在等待一把锁** |
| **`"secs_running"`** | 该操作的**持续秒数**。可用它找出耗时过长的查询 |
| **`"microsecs_running"`** | 该操作的**持续微秒数**。同样用于找慢查询 |
| **`"op"`** | **操作类型。一般是 `"query"`、`"insert"`、`"update"` 或 `"remove"`。注意：数据库命令是按 query 处理的** |
| **`"desc"`** | **一个客户端标识符。可以与日志中的消息对应起来。本例中，与该连接相关的每条日志消息都会以 `[conn3]` 为前缀，所以你可以用它来 grep 日志里的相关信息** |
| **`"locks"`** | 该操作**所持有的锁的类型**的描述 |
| **`"waitingForLock"`** | 该操作**当前是否在阻塞、等待获取一把锁** |
| **`"numYields"`** | **该操作 yield 的次数 —— 释放它的锁以让其他操作通过。一般而言，任何搜索文档的操作（queries、updates、removes）都可以 yield。一个操作只有在有其他操作排队等待获取它的锁时才会 yield。基本上，如果没有任何操作处于 `waitingForLock` 状态，当前的操作就不会 yield** |
| **`"lockstats.timeAcquiringMicros"`** | 该操作**获取它所需的锁花了多长时间** |

**过滤（重要用法）**：

```javascript
> db.currentOp(
   {
     "active" : true,
     "secs_running" : { "$gt" : 3 },
     "ns" : /^db1\./
   }
)
```

- **你可以对 `currentOp` 中的任何字段做查询，使用所有常规的查询操作符。**

##### Finding Problematic Operations（p396）

- **`db.currentOp()` 最常见的用途是寻找慢操作。** 你可以用上一节描述的过滤技术**找出所有耗时超过某个时长的查询 —— 这可能暗示一个缺失的索引、或不恰当的字段过滤**。
- **有时人们会发现「有预料之外的查询在跑」—— 一般是因为有一台 app server 在跑一个旧版本、或有 bug 的软件版本。此时 `"client"` 字段可以帮你追查这些意外操作来自哪里。**

##### Killing Operations（p397）

```javascript
> db.killOp(123)
```

| 要点 | 说明 |
|---|---|
| 什么能杀 | **并非所有操作都能被杀掉。一般而言，操作只有在它们 yield 时才能被杀掉 —— 所以 updates、finds 和 removes 都能被杀掉，但持有或等待锁的操作通常无法被杀掉。** |
| 怎么确认死了 | **一旦你向一个操作发送了 "kill" 消息，它在 `db.currentOp()` 的输出里会多出一个 `"killed"` 字段。但在它从当前操作列表中消失之前，它实际上还没死。** |
| **4.0 的增强** | **在 MongoDB 4.0 中，`killOp` 方法被扩展为允许在 mongos 上运行。它现在可以杀掉集群中跨多个分片运行的查询（读操作）。在之前的版本中，这需要手工在每个分片各自的 primary mongod 上发出 kill 命令。** |

##### False Positives（p397）

- **如果你去找慢操作，你可能会看到一些长时间运行的「内部操作」被列出来。** 取决于你的配置，MongoDB 可能有若干长时间运行的请求，**最常见的是**：
  1. **复制线程（replication thread）** —— 它会**尽可能久地持续从同步源拉取更多操作**；
  2. **用于分片的 writeback listener**。

> [!note] 可以安全忽略的两类
> **任何针对 `local.oplog.rs` 的长时间运行查询都可以被忽略，任何 `writebacklistener` 命令也一样。**

> [!warning] 别杀它们（p398）
> **如果你杀掉这两者中的任何一个，MongoDB 只会把它们重启。不过，你一般不应该这么做：**
> - **杀掉复制线程会短暂地中止复制；**
> - **杀掉 writeback listener 可能导致 mongos 漏掉合法的写错误。**

##### Preventing Phantom Operations（p397）

**现象（p397-398）**：有一个**奇怪的、MongoDB 特有**的问题你可能会遇到，**尤其是当你往一个集合里批量载入数据时**。假设你有一个 job 正在向 MongoDB 发射**数千个 update 操作**，MongoDB 正被拖到几乎停摆。你**迅速停掉这个 job，并 kill 掉当前正在发生的所有 update**。然而 —— **你一杀掉旧的，就继续看到新的 update 冒出来，尽管那个 job 已经不再运行了！**

**原因（p398）**：

> [!warning] unacknowledged write + socket buffer = 幽灵写
> **如果你是用 unacknowledged writes 载入数据的，你的应用会以「可能快过 MongoDB 处理能力」的速度向 MongoDB 发射写。**
> **如果 MongoDB 出现积压（gets backed up），这些写会堆积在操作系统的 socket buffer 里。**
> **当你杀掉 MongoDB 正在处理的那些写时，这就让 MongoDB 得以开始处理缓冲区里的写。**
> **即使你阻止客户端继续发送写，任何已经进入缓冲区的写仍然会被 MongoDB 处理 —— 因为它们已经被「接收」了（只是还没被处理）。**

**对策**：**防止这些幽灵写（phantom writes）的最佳办法是做 acknowledged writes —— 让每一次写都等到前一次写完成，而不只是等到前一次写躺在数据库服务器的一个缓冲区里。**

#### Using the System Profiler（p398）

| 要点 | 说明 |
|---|---|
| 是什么 | **system profiler 把操作记录到一个特殊的 `system.profile` 集合中** |
| **代价** | **它会拖慢 mongod 的整体性能** → **你可能只想周期性地打开 profiler，抓取一段流量切片** |
| 何时不用 | **如果你的系统已经重度负载，你可能希望改用本章描述的其他技术来诊断问题** |
| 默认 | **profiler 默认是关闭的、不记录任何东西** |

```javascript
> db.setProfilingLevel(2)
{ "was" : 0, "slowms" : 100, "ok" : 1 }
```

| 级别 | 含义 |
|---|---|
| **0** | 关闭 profiling |
| **1** | **默认只 profile 耗时超过 100 ms 的操作。**可传第二个参数自定义"慢"的阈值： |
| **2** | **"profile everything"** —— **数据库收到的每一个读和写请求都会被记录到当前数据库的 `system.profile` 集合中** |

```javascript
> db.setProfilingLevel(1, 500)   // 记录所有耗时超过 500 ms 的操作
{ "was" : 2, "slowms" : 100, "ok" : 1 }
> db.setProfilingLevel(0)        // 关闭
{ "was" : 1, "slowms" : 500, "ok" : 1 }
```

> [!warning] level 2 的真实代价（p398）
> **Profiling 是按数据库（per-database）启用的，并带来很重的性能损耗：每一次写都必须额外再写一次；而每一次读都必须获取一把写锁（因为它必须往 `system.profile` 集合里写一条记录）。**
> **不过，它会给你一份关于你的系统正在做什么的详尽清单。**

**`system.profile` 中的典型条目（p398-400）**：

```javascript
> db.foo.insert({x:1})
> db.foo.update({},{$set:{x:2}})
> db.foo.remove()
> db.system.profile.find().pretty()
{
    "op" : "insert", "ns" : "sample_mflix.foo",
    "command" : { "insert" : "foo", "ordered" : true, "$db" : "sample_mflix" },
    "ninserted" : 1, "keysInserted" : 1, "numYield" : 0,
    "flowControl" : { "acquireCount" : NumberLong(3) },
    "responseLength" : 45, "protocol" : "op_msg", "millis" : 33,
    "client" : "127.0.0.1", "appName" : "MongoDB Shell", "allUsers" : [ ], "user" : ""
}
{
    "op" : "update", "ns" : "sample_mflix.foo",
    "command" : { "q" : { }, "u" : { "$set" : { "x" : 2 } },
                  "multi" : false, "upsert" : false },
    "keysExamined" : 0, "docsExamined" : 1, "nMatched" : 1, "nModified" : 1,
    "numYield" : 0, "millis" : 0,
    "planSummary" : "COLLSCAN", "execStats" : { ... "inputStage" : { ... } },
    "ts" : ISODate("2019-09-03T22:39:33.856Z"),
    "client" : "127.0.0.1", "appName" : "MongoDB Shell", "allUsers" : [ ], "user" : ""
}
{
     "op" : "remove", "ns" : "sample_mflix.foo",
    "command" : { "q" : { }, "limit" : 0 },
    "keysExamined" : 0, "docsExamined" : 1, "ndeleted" : 1, "keysDeleted" : 1,
    "numYield" : 0, "millis" : 0,
    "planSummary" : "COLLSCAN", "execStats" : { ... },
    "ts" : ISODate("2019-09-03T22:39:33.858Z"),
    "client" : "127.0.0.1", "appName" : "MongoDB Shell", "allUsers" : [ ], "user" : ""
}
```

- **你可以用 `"client"` 字段来看哪些用户在向数据库发送哪些操作。如果你启用了认证，你还能看到哪个用户在做每一个操作。**

> [!warning] slowms 的隐藏副作用（p401，非常容易踩）
> **一般不建议把 `slowms` 设得过低。即使 profiling 是关闭的，`slowms` 仍然对 mongod 有影响：它设定了「在日志中打印慢操作」的阈值。**
> **因此，如果你把 slowms 设为 2，那么每一个耗时超过 2 ms 的操作都会出现在日志里 —— 即使 profiling 是关闭的。**
> **所以，如果你为了 profile 某样东西而调低了 slowms，在关掉 profiling 之前，你可能想把它再调回去。**

| 其他要点 | 说明 |
|---|---|
| 查看当前级别 | **`db.getProfilingLevel()`** |
| 持久性 | **profiling 级别不是持久的：重启数据库会清掉该级别** |
| 命令行选项 | **`--profile level` 和 `--slowms time`**；但**调高 profiling 级别一般只是一种临时调试手段，而不是你想长期加进配置里的东西** |

> [!note] MongoDB 4.2 的增强（p401）
> **在 MongoDB 4.2 中，profiler 条目与诊断日志消息针对读/写操作被扩展，以帮助改进慢查询的识别 —— 新增了 `queryHash` 和 `planCacheKey` 字段：**
>
> | 字段 | 含义 |
> |---|---|
> | **`queryHash`** | **表示「查询形状（query shape）」的一个哈希，且只依赖于查询形状。每个查询形状关联一个 `queryHash`，这使得突出那些使用相同形状的查询变得更容易** |
> | **`planCacheKey`** | **与该查询相关联的 plan cache 条目的 key 的哈希。它同时包含查询形状的细节、以及该形状当前可用的索引** |
>
> **这些帮助你把 profiler 中的可用信息关联起来，辅助查询性能诊断。**

**`system.profile` 的容量（p401）**：

- **如果你打开 profiling 时 `system.profile` 集合还不存在，MongoDB 会为它创建一个小的 capped collection（几 MB 大小）。**
- **如果你想让 profiler 跑一段较长时间，这对你需要记录的操作数量来说可能不够。**
- **做法**：**关掉 profiling → drop 掉 `system.profile` 集合 → 创建一个你期望大小的新的 `system.profile` capped collection → 然后在该数据库上启用 profiling。**

#### Calculating Sizes（p401）

> [!tip] 为了供给（provision）正确数量的磁盘和 RAM，知道**文档、索引、集合和数据库**占用多少空间是很有用的。（工作集计算见「Calculating the Working Set」p429）

##### Documents（p401）

```javascript
> Object.bsonsize({_id:ObjectId()})
22
> // ""+ObjectId() converts the ObjectId to a string
> Object.bsonsize({_id:""+ObjectId()})
39
```

- **可以看到：把 `_id` 存成 ObjectId 比存成字符串更高效（22 vs 39 字节）。**

```javascript
> Object.bsonsize(db.users.findOne())
```

- **这精确显示一个文档在磁盘上占用多少字节。不过它不计入 padding 或索引 —— 而这两者在集合大小中往往是非常重要的因素。**

##### Collections（p402）

```javascript
> db.movies.stats()
{
    "ns" : "sample_mflix.movies",
    "size" : 65782298,
    "count" : 45993,
    "avgObjSize" : 1430,
    "storageSize" : 45445120,
    "capped" : false,
    "wiredTiger" : { ... },
    "nindexes" : 5,
    "indexBuilds" : [ ],
    "totalIndexSize" : 46292992,
    "indexSizes" : {
        "_id_" : 446464,
        "$**_text" : 44474368,
        "genres_1_imdb.rating_1_metacritic_1" : 724992,
        "tomatoes_rating" : 307200,
        "getMovies" : 339968
    },
    "scaleFactor" : 1,
    "ok" : 1
}
```

| 字段 | 含义 |
|---|---|
| `"ns"` | namespace，如 `sample_mflix.movies` |
| `"count"` | **集合中所有文档的计数** |
| **`"size"`** | **如果你对集合中每个元素调用 `Object.bsonsize()` 再把所有大小加起来，就会得到这个数 —— 即集合中文档在内存中未压缩时实际占用的字节数。等价地：`"avgObjSize" × "count"` = 未压缩的 `"size"`** |
| **`"storageSize"`** | **可以是一个比 `"size"` 更小的数字，反映压缩所节省下来的空间** |
| **`"nindexes"`** | **集合上索引的数量。一个索引在建完之前不会被计入 `"nindexes"`，而且在它出现在这个列表之前也无法被使用** |
| `"totalIndexSize"` / `"indexSizes"` | 索引总大小 / 每个索引各自的大小 |

**索引空间的经验值（p406-407，值得记住）**：

- **一般而言，索引会比它们所存储的数据量大得多。**
- **你可以通过「右平衡索引（right-balanced indexes）」来最小化这部分空闲空间**（如「Introduction to Compound Indexes」p81 所述）。
- **随机分布的索引一般约有 50% 的空闲空间；而升序（ascending-order）索引约有 10% 的空闲空间。**

**scale 参数**：

- **随着集合变大，以数十亿字节计的 stats 输出会变得难以阅读。因此你可以传入一个缩放因子：1024 表示千字节，1024*1024 表示兆字节，以此类推。**

```javascript
> db.big.stats(1024*1024*1024*1024)   // 以 TB 为单位
```

##### Databases（p407）

```javascript
> db.stats()
{
    "db" : "sample_mflix",
    "collections" : 5,
    "views" : 0,
    "objects" : 98308,
    "avgObjSize" : 819.8680982219148,
    "dataSize" : 80599593,
    "storageSize" : 53620736,
    "numExtents" : 0,
    "indexes" : 12,
    "indexSize" : 47001600,
    "scaleFactor" : 1,
    "fsUsedSize" : 355637043200,
    "fsTotalSize" : 499963174912,
    "ok" : 1
}
```

| 字段 | 含义 |
|---|---|
| `"db"` / `"collections"` / `"views"` | 数据库名、集合数、视图数 |
| **`"objects"`** | **该数据库中所有集合的文档总数** |
| **`"fsTotalSize"`** | **应该永远是最大的：它是「MongoDB 实例存放数据的那个文件系统」的磁盘总容量** |
| **`"fsUsedSize"`** | **MongoDB 当前在该文件系统中使用的总空间。它应当对应你的数据目录中所有文件占用的总空间** |
| **`"dataSize"`** | **一般是次大的字段：该数据库中未压缩数据的大小。它与 `"storageSize"` 不相等，因为数据在 WiredTiger 中通常是被压缩的** |
| **`"indexSize"`** | **该数据库所有索引占用的空间** |

- **`db.stats()` 可以像集合的 stats 函数那样接受一个 scale 参数。**
- **如果你对一个不存在的数据库调用 `db.stats()`，所有值都会是零。**

> [!warning] 高锁百分比下别列数据库（p408）
> **请记住：在一个锁百分比很高的系统上列出数据库可能非常慢，并且会阻塞其他操作。如果可能，避免这么做。**

#### Using mongotop and mongostat（p408）

> [!tip] **MongoDB 自带若干命令行工具，通过每隔几秒打印一次统计信息，帮助你判断它在做什么。**

| 工具 | 作用 |
|---|---|
| **`mongotop`** | **类似于 Unix 的 `top` 工具：给出「哪些集合最繁忙」的概览。你还可以运行 `mongotop --locks`，来得到每个数据库的加锁统计** |
| **`mongostat`** | **给出服务器范围（server-wide）的信息。默认每秒打印一次统计列表**（可以通过在命令行传入一个不同的秒数来配置）。**每个字段给出「自该字段上次被打印以来，该活动发生了多少次」的计数** |

**mongostat 字段释义（p408-409，全部要认得）**：

| 字段 | 含义 |
|---|---|
| `insert/query/update/delete/getmore/command` | **各类操作的简单计数** |
| `flushes` | **mongod 把数据 flush 到磁盘的次数** |
| `mapped` | **mongod 已映射的内存量。一般大致等于你数据目录的大小** |
| `vsize` | **mongod 正在使用的虚拟内存量。一般是数据目录大小的两倍（一次用于映射文件，再一次用于 journaling）** |
| `res` | **mongod 正在使用的内存量。一般应当尽可能接近机器上的全部内存** |
| `locked db` | **在上一个时间片中锁住时间最长的那个数据库。该字段报告「该数据库被锁住的时间百分比」与「全局锁被持有的时长」的组合 —— 这意味着这个值可能超过 100%** |
| **`idx miss %`** | **索引访问中必须发生 page fault 的百分比**（因为被搜索的那个索引条目或索引区段不在内存中，mongod 不得不去磁盘）。**这是 mongostat 输出中命名最令人困惑的字段（the most confusingly named field）** |
| `qr\|qw` | **读和写的队列大小**（即有多少读和写正在阻塞、等待被处理） |
| `ar\|aw` | **有多少活跃客户端**（即当前正在执行读和写的客户端） |
| `netIn` | **网络入向字节数，按 MongoDB 自己的计数（不一定与 OS 的度量相同）** |
| `netOut` | **网络出向字节数** |
| `conn` | **该服务器打开的连接数，入向和出向都算** |
| `time` | **这些统计信息被采集的时间** |

**在副本集/分片集群上使用（p409）**：

- **你可以在副本集或分片集群上运行 mongostat。如果使用 `--discover` 选项，mongostat 会尝试从它最初连接到的那个成员发现集合或集群的所有成员，并每秒为每个服务器打印一行。**
- **对大型集群来说，这很快就会变得难以管理（can get unmanageable fast）；但对于小集群、以及那些能够消费这些数据并以更易读形式呈现的工具来说，它会很有用。**

> [!note] 定位
> **`mongostat` 是快速抓取「你的数据库正在做什么」的一个很好的方式；但对于长期监控，像 MongoDB Atlas 或 Ops Manager 这样的工具才是首选**（见第 22 章）。

> [!question] 第 18 章自测
> 1. `db.currentOp()` 里 `opid` / `active` / `secs_running` / `op` / `desc` / `numYields` / `waitingForLock` 分别是什么？怎么过滤？
> 2. 哪些操作能被 kill？`killed` 字段出现后就算死了吗？4.0 对 `killOp` 做了什么增强？
> 3. 哪两类"假阳性"长操作可以忽略？杀掉它们分别有什么后果？
> 4. 什么是 phantom writes？根因是什么？怎么防？
> 5. profiler 三个级别分别是什么？level 2 的性能代价具体是什么？
> 6. `slowms` 在 profiling 关闭时还有什么作用？为什么不建议调太低？
> 7. 4.2 新增的 `queryHash` 与 `planCacheKey` 各是什么？
> 8. `system.profile` 默认多大？想长时间开 profiler 怎么办？
> 9. `Object.bsonsize({_id:ObjectId()})` 与存成字符串各是多少字节？`bsonsize` 不计入什么？
> 10. `stats()` 里 `size` 与 `storageSize` 的区别？`nindexes` 何时才计入一个新索引？
> 11. 随机分布索引与升序索引的空闲空间比例各是多少？
> 12. `db.stats()` 里 `fsTotalSize` / `fsUsedSize` / `dataSize` / `indexSize` 各是什么？
> 13. `mongostat` 的 `idx miss %` / `qr|qw` / `ar|aw` / `vsize` / `res` 各是什么？`--discover` 干什么？

---

### 第 19 章 An Introduction to MongoDB Security（p411）

> [!abstract] 本章主线
> 保护 MongoDB 集群及其持有的数据，需要采用**三项安全措施**：
> 1. **Enable authorization and enforce authentication**（启用授权并强制认证）
> 2. **Encrypt communication**（加密通信）
> 3. **Encrypt data**（加密数据）
>
> 本章用一个**完整教程**演示**前两项**：用 MongoDB 对 **x.509** 的支持配置认证，并用**传输层加密（TLS）**确保副本集中客户端与服务器之间的通信安全。**存储层的数据加密留到后面章节。**

#### MongoDB Authentication and Authorization（p411）

> [!note] 认证 ≠ 授权（必背区分）
> 尽管 **authentication（认证）** 与 **authorization（授权）** 紧密相连，但**认证是区别于授权的**：
> - **认证的目的：验证一个用户的身份（verify the identity of a user）**
> - **授权决定：这个已验证用户对资源与操作的访问权限**

##### Authentication Mechanisms（p411）

- **在 MongoDB 集群上启用 authorization 会强制 authentication，并确保用户只能执行「由他们的角色所决定、他们被授权执行」的操作。**

| 版本 | 支持的认证机制 |
|---|---|
| **Community** | **SCRAM（Salted Challenge Response Authentication Mechanism）**、**x.509 证书认证** |
| **Enterprise（在以上两者之外额外支持）** | **Kerberos 认证**、**LDAP proxy 认证** |

- **本章聚焦于 x.509 认证。**
- **一张 x.509 数字证书使用被广泛接受的 x.509 公钥基础设施（PKI）标准，来验证「一个公钥属于出示它的那一方」。**

##### Authorization（p412）

| 要点 | 说明 |
|---|---|
| 认证数据库 | **添加用户时，你必须在一个特定的数据库中创建该用户。该数据库就是这个用户的认证数据库（authentication database）；你可以用任何数据库来做这件事** |
| 唯一标识 | **用户名 + 认证数据库 构成该用户的唯一标识符** |
| 权限范围 | **但一个用户的权限并不局限于他的认证数据库。创建用户时，你可以指定该用户对「他应当有权访问的任何资源」可以执行哪些操作。资源包括：集群（cluster）、数据库（databases）、集合（collections）** |

**内置角色（built-in roles）全表（p412-413，强烈建议背下来）**：

| 角色 | 权限 |
|---|---|
| **`read`** | **读取所有非系统集合，以及以下系统集合：`system.indexes`、`system.js`、`system.namespaces`** |
| **`readWrite`** | **与 `read` 相同的权限，外加修改所有非系统集合以及 `system.js` 集合的能力** |
| **`dbAdmin`** | **执行管理任务，例如与 schema 相关的任务、建索引、收集统计信息（不授予用户与角色管理的权限）** |
| **`userAdmin`** | **在当前数据库上创建和修改角色与用户** |
| **`dbOwner`** | **合并 `readWrite` + `dbAdmin` + `userAdmin` 三个角色所授予的权限** |
| **`clusterManager`** | **在集群上执行管理与监控动作** |
| **`clusterMonitor`** | **提供对监控工具的只读访问**，例如 **MongoDB Cloud Manager 与 Ops Manager 的监控 agent** |
| **`hostManager`** | **监控和管理服务器** |
| **`clusterAdmin`** | **合并 `clusterManager` + `clusterMonitor` + `hostManager`，外加 `dropDatabase` 动作** |
| **`backup`** | **提供足够的权限以使用 MongoDB Cloud Manager backup agent 或 Ops Manager backup agent，或使用 `mongodump` 备份整个 mongod 实例** |
| **`restore`** | **提供从备份恢复数据所需的权限（这些备份不包含 `system.profile` 集合数据）** |
| **`readAnyDatabase`** | **除 `local` 和 `config` 外所有数据库上的 `read` 权限，外加在整个集群上的 `listDatabases` 动作** |
| **`readWriteAnyDatabase`** | **同上，但权限级别为 `readWrite`** |
| **`userAdminAnyDatabase`** | **除 `local` 和 `config` 外所有数据库上的 `userAdmin` 权限（实际上是一个超级用户角色）** |
| **`dbAdminAnyDatabase`** | **除 `local` 和 `config` 外所有数据库上的 `dbAdmin` 权限，外加 `listDatabases` 动作** |
| **`root`** | **把 `readWriteAnyDatabase`、`dbAdminAnyDatabase`、`userAdminAnyDatabase`、`clusterAdmin`、`restore`、`backup` 的操作与全部资源合并在一起** |

- **你还可以创建所谓的 "user-defined roles"（用户自定义角色）—— 即把「执行特定操作的授权」归组在一起、并用一个名字标记出来的自定义角色，这样你可以方便地把这套权限授予多个用户。**

> [!warning] 两个极易踩的实践要点（p413-414）
> 1. **为了确保你能在需要时添加新用户，你必须先创建一个 admin 用户。**
>    **MongoDB 在启用 authentication 和 authorization 时，不会创建任何默认的 root 或 admin 用户 —— 无论你使用哪种认证模式（x.509 也不例外）。**
> 2. **在 MongoDB 中，authentication 和 authorization 默认是不启用的。你必须显式启用它们** —— 使用 **mongod 命令的 `--auth` 选项**，或**在 MongoDB 配置文件中为 `security.authorization` 设置指定值 `"enabled"`**。
>
> **配置副本集的正确顺序：先在「未启用认证与授权」的情况下把它拉起来 → 创建 admin 用户 → 再创建你为每个客户端需要的用户。**

#### Using x.509 Certificates to Authenticate Both Members and Clients（p414）

**为什么必须双向认证**：

- **由于所有生产 MongoDB 集群都由多个成员组成，要保护一个集群，集群内所有互相通信的服务都必须彼此认证。**
- **副本集的每一个成员都必须与其他成员认证，以便交换数据。**
- **同样地，客户端必须与它们所通信的 primary 以及任何 secondary 认证。**

**CA 的作用（p414）**：

- **对于 x.509，必须由一个受信任的证书颁发机构（CA）签署所有证书。**
- **签署（Signing）这一动作，证明「证书中所命名的主体（subject）拥有与该证书关联的公钥」。**
- **CA 充当受信任的第三方，以防止中间人攻击（man-in-the-middle attacks）。**

> [!info] 建议复习原书图表：第 415 页 - 图 19-1
> 该图展示本章所用**三成员副本集的 x.509 认证信任层级**：客户端 ↔ 各副本集成员之间的认证，以及它们各自与 CA 的信任关系。
> 核心结论：**信任的根在 CA，不在成员之间 —— 每个成员和每个客户端各持一张由同一个 CA 签署的证书，是安全副本集的全部基础。**

- **成员和客户端各自拥有由 CA 签署的证书。**
- **生产用途下，你的 MongoDB 部署应当使用由「单一证书颁发机构」生成并签署的有效证书。**
  - 你或你的组织**可以生成并维护一个独立的证书颁发机构**；
  - **也可以使用由第三方 TLS/SSL 厂商生成的证书。**
- **我们把「用于内部认证、以验证集群成员身份」的证书称为 member certificates（成员证书）。**

**证书结构示例（p415-416）**：

```
Certificate:
    Data:
        Version: 1 (0x0)
        Serial Number: 1 (0x1)
    Signature Algorithm: sha256WithRSAEncryption
        Issuer: C=US, ST=NY, L=New York, O=MongoDB, CN=CA-SIGNER
        Validity
            Not Before: Nov 11 22:00:03 2018 GMT
            Not After : Nov 11 22:00:03 2019 GMT
        Subject: C=US, ST=NY, L=New York, O=MongoDB, OU=MyServers, CN=server1
        Subject Public Key Info:
            Public Key Algorithm: rsaEncryption
                Public-Key: (2048 bit)
```

> [!note] 成员证书 vs 客户端证书：靠 `OU` 区分
> 上面的 `Subject` 里 `OU=MyServers, CN=server1`；客户端证书则会是 `OU=MyClients, CN=client1`。**成员证书与客户端证书（用于认证客户端）具有类似的结构，区别就在组织部分。**

**x.509 成员证书的四条硬性要求（p417，必背）**：

| # | 要求 |
|---|---|
| **1** | **必须由一个单一的 CA 为集群成员签发所有 x.509 证书** |
| **2** | **成员证书 subject 中的 Distinguished Name（DN），必须为以下属性中至少一个指定非空值：Organization（O）、Organizational Unit（OU）、或 Domain Component（DC）** |
| **3** | **O、OU 和 DC 这些属性，必须与集群其他成员的证书中的对应属性相匹配** |
| **4** | **Common Name（CN）或某个 Subject Alternative Name（SAN），必须与「集群其他成员所使用的服务器主机名」相匹配** |

#### A Tutorial on MongoDB Authentication and Transport Layer Encryption（p417）

> [!tip] 教程目标
> 本教程将搭建**一个 root CA 和一个 intermediate CA**。**最佳实践建议用 intermediate CA 来签署服务器证书和客户端证书。**
> 本章所有代码示例可从本书维护的 GitHub 仓库获取；示例取自一个「用于部署安全副本集」的脚本。

##### Establish a CA（p417）

**在为副本集成员生成已签署的证书之前，我们必须先解决证书颁发机构的问题。** 如前所述，我们**可以生成并维护一个独立的 CA**，也**可以使用由第三方 TLS/SSL 厂商生成的证书**。本教程自己生成 CA 用于贯穿本章的运行示例。

###### Generate a root CA（p417）

- **我们用 OpenSSL 生成 CA。**（跟随操作请确保本机可访问 OpenSSL。）
- **root CA 位于证书链的顶端。这是最终的信任来源（the ultimate source of trust）。**
- **理想情况下应当使用第三方 CA。但在隔离网络（典型于大型企业环境）或出于测试目的时，你需要使用一个本地 CA。**

**① 初始化变量**：

```bash
dn_prefix="/C=US/ST=NY/L=New York/O=MongoDB"
ou_member="MyServers"
ou_client="MyClients"
mongodb_server_hosts=( "server1" "server2" "server3" )
mongodb_client_hosts=( "client1" "client2" )
mongodb_port=27017
```

**② 创建密钥对**：

```bash
# !!! In production you will want to password-protect the keys
# openssl genrsa -aes256 -out root-ca.key 4096
openssl genrsa -out root-ca.key 4096
```

**③ 创建 OpenSSL 配置文件 `openssl.cnf`**（保存生成证书所用的设置）：

```ini
# For the CA policy
[ policy_match ]
countryName = match
stateOrProvinceName = match
organizationName = match
organizationalUnitName = optional
commonName = supplied
emailAddress = optional

[ req ]
default_bits        = 4096
default_keyfile     = server-key.pem
default_md      = sha256
distinguished_name  = req_dn
req_extensions = v3_req
x509_extensions = v3_ca # The extensions to add to the self-signed cert

[ v3_req ]
subjectKeyIdentifier  = hash
basicConstraints = CA:FALSE
keyUsage = critical, digitalSignature, keyEncipherment
nsComment = "OpenSSL Generated Certificate"
extendedKeyUsage  = serverAuth, clientAuth

[ req_dn ]
countryName = Country Name (2-letter code)
countryName_default = US
countryName_min = 2
countryName_max = 2
stateOrProvinceName = State or Province Name (full name)
stateOrProvinceName_default = NY
stateOrProvinceName_max = 64
localityName = Locality Name (eg, city)
localityName_default = New York
localityName_max = 64
organizationName = Organization Name (eg, company)
organizationName_default = MongoDB
organizationName_max = 64
organizationalUnitName = Organizational Unit Name (eg, section)
organizationalUnitName_default = Education
organizationalUnitName_max = 64
commonName = Common Name (eg, YOUR name)
commonName_max = 64

[ v3_ca ]
# Extensions for a typical CA
subjectKeyIdentifier = hash
basicConstraints = critical,CA:true
authorityKeyIdentifier = keyid:always,issuer:always
# Key usage: this is typical for a CA certificate. However, since it will
# prevent it being used as a test self-signed certificate it is best
# left out by default.
keyUsage = critical,keyCertSign,cRLSign
```

**④ 创建 root 证书（自签名）**：

```bash
openssl req -new -x509 -days 1826 -key root-ca.key -out root-ca.crt \
  -config openssl.cnf -subj "$dn_prefix/CN=ROOTCA"
```

- **由于 root 位于授权链的最顶端，我们用上一步创建的私钥（存于 `root-ca.key`）自签名这个证书。`-x509` 选项告诉 `openssl req` 命令：我们想用 `-key` 选项所提供的那个私钥来自签名该证书。输出是一个名为 `root-ca.crt` 的文件。**

**⑤ 验证内容**：

```bash
openssl x509 -noout -text -in root-ca.crt
```

- **如果查看 `root-ca.crt` 文件，你会发现它包含 root CA 的公开证书。可以用上面这条命令产生的、人类可读的证书版本来验证其内容。**
- 输出要点：**Version: 3 (0x2)**、`Signature Algorithm: sha256WithRSAEncryption`、Issuer 与 Subject 均为 **`C = US, ST = NY, L = New York, O = MongoDB, CN = ROOTCA`**、**RSA Public-Key: (4096 bit)**、`X509v3 Basic Constraints: critical CA:TRUE`、`X509v3 Key Usage: critical Certificate Sign, CRL Sign`。

###### Create an intermediate CA for signing（p421）

- **intermediate CA 只不过是一张「用我们的 root 证书签署的证书」。**
- **最佳实践：使用 intermediate CA 来签署服务器（即成员）证书和客户端证书。**

> [!note] 为什么要用 intermediate CA（p421，核心理由）
> **通常，一个 CA 会用不同的 intermediate CA 来签署不同类别的证书。**
> **如果某个 intermediate CA 被攻破、其证书需要被吊销，那么只有信任树的一部分受到影响，而不是「由该 CA 签署的所有证书」全部受影响 —— 如果直接用 root CA 来签署所有证书，就会是后一种情况。**

```bash
# again, in production you would want to password protect your signing key:
# openssl genrsa -aes256 -out signing-ca.key 4096
openssl genrsa -out signing-ca.key 4096
openssl req -new -key signing-ca.key -out signing-ca.csr \
  -config openssl.cnf -subj "$dn_prefix/CN=CA-SIGNER"
openssl x509 -req -days 730 -in signing-ca.csr -CA root-ca.crt -CAkey \
  root-ca.key -set_serial 01 -out signing-ca.crt -extfile openssl.cnf \
  -extensions v3_ca
```

- **注意上面的语句中，我们先用 `openssl req` 命令、再用（用于签署的）命令，用我们的 root 证书来签署我们的 signing 证书。`openssl req` 创建签名请求，而签署命令把该请求作为输入，创建一张已签署的 intermediate（signing）证书。**

**把两个 CA 拼成一个 pem（p422)**：

```bash
cat root-ca.crt > root-ca.pem
cat signing-ca.crt >> root-ca.pem
```

- **作为创建 signing CA 的最后一步，我们把 root 证书（含 root 公钥）与 signing 证书（含 signing 公钥）拼接进单个 pem 文件。**
- **这个文件稍后会作为 `--tlsCAFile` 选项的值，提供给我们的 mongod 或客户端进程。**

##### Generate and Sign Member Certificates（p422）

- **成员证书通常被称为 x.509 server certificates。这类证书用于 mongod 和 mongos 进程。**
- **MongoDB 集群的成员用这些证书来验证其在集群中的成员身份。换句话说，一个 mongod 使用一张 server certificate 与副本集的其他成员相互认证。**

```bash
# Pay attention to the OU part of the subject in "openssl req" command
for host in "${mongodb_server_hosts[@]}"; do
    echo "Generating key for $host"
    openssl genrsa -out ${host}.key 4096

openssl req -new -key ${host}.key -out ${host}.csr -config openssl.cnf \
-subj "$dn_prefix/OU=$ou_member/CN=${host}"

openssl x509 -req -days 365 -in ${host}.csr -CA signing-ca.crt -CAkey \
signing-ca.key -CAcreateserial -out ${host}.crt -extfile openssl.cnf \
-extensions v3_req
    cat ${host}.crt > ${host}.pem
    cat ${host}.key >> ${host}.pem
done
```

**每张证书涉及三步**：

1. **使用 `openssl genrsa` 命令创建一个新的密钥对**
2. **使用 `openssl req` 命令为该密钥生成一个签名请求**
3. **使用 `openssl x509` 命令，用 signing CA 签署并输出一张证书**

> [!note] `$ou_member` 的意义（p423，关键约束）
> **注意变量 `$ou_member`。它标明了 server 证书与 client 证书之间的区别。**
> **服务器证书与客户端证书必须在 Distinguished Names 的组织部分有所不同。更具体地说，它们必须至少在 O、OU 或 DC 之一上不同。**

##### Generate and Sign Client Certificates（p423）

- **客户端证书被 mongo shell、MongoDB Compass、MongoDB 实用工具与工具，以及当然还有使用 MongoDB driver 的应用程序所使用。**
- **生成客户端证书的过程与成员证书基本相同。唯一的区别是我们使用变量 `$ou_client`** —— **这确保 O、OU、DC 值的组合会与上面生成的服务器证书不同。**

```bash
# Pay attention to the OU part of the subject in "openssl req" command
for host in "${mongodb_client_hosts[@]}"; do
    echo "Generating key for $host"
    openssl genrsa -out ${host}.key 4096
    openssl req -new -key ${host}.key -out ${host}.csr -config openssl.cnf \
-subj "$dn_prefix/OU=$ou_client/CN=${host}"
    openssl x509 -req -days 365 -in ${host}.csr -CA signing-ca.crt -CAkey \
      signing-ca.key -CAcreateserial -out ${host}.crt -extfile openssl.cnf \
      -extensions v3_req
    cat ${host}.crt > ${host}.pem
    cat ${host}.key >> ${host}.pem
done
```

##### Bring Up the Replica Set Without Authentication and Authorization Enabled（p423）

```bash
mport=$mongodb_port
for host in "${mongodb_server_hosts[@]}"; do
    echo "Starting server $host in non-auth mode"
    mkdir -p ./db/${host}
    mongod --replSet set509 --port $mport --dbpath ./db/$host \
        --fork --logpath ./db/${host}.log
    let "mport++"
done
```

```bash
myhostname=`hostname`
cat > init_set.js <<EOF
rs.initiate();
mport=$mongodb_port;
mport++;
rs.add("localhost:" + mport);
mport++;
rs.add("localhost:" + mport);
EOF
mongo localhost:$mongodb_port init_set.js
```

- **注意上面的代码只是构造一系列命令、把这些命令存进一个 JavaScript 文件，然后运行 mongo shell 来执行这个刚被创建的小脚本。**
- **这些命令在 mongo shell 中被执行时，会连接到运行在端口 27017 的 mongod（即变量 `$mongodb_port` 的值），初始化副本集，然后把另外两个 mongod（运行在端口 27018 和 27019）加入副本集。**

##### Create the Admin User（p424）

- **现在，我们基于前面创建的一张客户端证书来创建一个 admin 用户。当从 mongo shell 或另一个客户端连接以执行管理任务时，我们将以这个用户身份认证。**
- **要用客户端证书认证，你必须首先把该客户端证书的 subject 值添加为一个 MongoDB 用户。**
- **每一张唯一的 x.509 客户端证书对应一个 MongoDB 用户 —— 也就是说，你不能使用一张客户端证书去认证多于一个 MongoDB 用户。**
- **我们必须在 `$external` 数据库中添加该用户 —— 即认证数据库就是 `$external`。**

```bash
# ① 用 openssl x509 命令取客户端证书的 subject
openssl x509 -in client1.pem -inform PEM -subject -nameopt RFC2253 | grep subject
# → subject= CN=client1,OU=MyClients,O=MongoDB,L=New York,ST=NY,C=US
```

```bash
# ② 用 mongo shell 连到副本集的 primary
mongo --norc localhost:27017
```

```javascript
// ③ 创建 admin 用户
db.getSiblingDB("$external").runCommand(
    {
        createUser: "CN=client1,OU=MyClients,O=MongoDB,L=New York,ST=NY,C=US",
        roles: [
             { role: "readWrite", db: 'test' },
             { role: "userAdminAnyDatabase", db: "admin" },
             { role: "clusterAdmin", db:"admin"}
           ],
        writeConcern: { w: "majority" , wtimeout: 5000 }
    }
);
```

- **注意这条命令中 `$external` 数据库的使用，以及「我们把客户端证书的 subject 指定为用户名」这一事实。**

##### Restart the Replica Set with Authentication and Authorization Enabled（p425）

- **现在我们有了一个 admin 用户，就可以在启用认证与授权的情况下重启副本集，并作为客户端连接。**
- **如果没有任何类型的用户，就不可能在启用 auth 的情况下连接到一个副本集。**

```bash
# 停掉当前（未启用 auth 形态的）副本集
kill $(ps -ef | grep mongod | grep set509 | awk '{print $2}')
```

**要添加到每次 mongod 调用的命令行选项**：

| 选项 | 说明 / 本例取值 |
|---|---|
| **`--tlsMode`** | 本例取 **`requireTLS`** |
| **`--clusterAuthMode`** | 本例取 **`x509`** |
| **`--tlsCAFile`** | **root CA 文件（`root-ca.pem`）** |
| **`--tlsCertificateKeyFile`** | **该 mongod 的证书文件** |
| **`--tlsAllowInvalidHostnames`** | **仅用于测试；允许无效的主机名** |

> [!note] `--tlsCAFile` 如何建立信任链（p425）
> **我们作为 `tlsCAFile` 选项值提供的那个文件，被用来建立一条信任链。**
> **如你所记，`root-ca.pem` 文件包含 root CA 的证书以及 signing CA 的证书。通过把该文件提供给 mongod 进程，我们声明：我们希望信任这个文件里包含的证书、以及由这些证书签署的所有其他证书。**
>
> （生产环境中我们会把每个证书与密钥文件拷贝到它们对应的主机上；本教程为了简单全部在 localhost 上做。）

```bash
mport=$mongodb_port
for host in "${mongodb_server_hosts[@]}"; do
    echo "Starting server $host"
    mongod --replSet set509 --port $mport --dbpath ./db/$host \
        --tlsMode requireTLS --clusterAuthMode x509 --tlsCAFile root-ca.pem \
        --tlsAllowInvalidHostnames --fork --logpath ./db/${host}.log \
        --tlsCertificateKeyFile ${host}.pem --tlsClusterFile ${host}.pem \
        --bind_ip 127.0.0.1
    let "mport++"
done
```

- **至此，我们就有了一个使用 x.509 证书做认证与传输层加密的三成员安全副本集。唯一剩下要做的事就是用 mongo shell 连接。**

**用 mongo shell 连接（用 client1 证书 —— 因为我们正是为它创建了 admin 用户）**：

```bash
mongo --norc --tls --tlsCertificateKeyFile client1.pem --tlsCAFile root-ca.pem \
--tlsAllowInvalidHostnames --authenticationDatabase "\$external" \
--authenticationMechanism MONGODB-X509
```

- **连接成功后，建议你通过往一个集合里插入一些数据来实验。你也应当尝试用任何其他用户（例如使用 `client2.pem`）连接 —— 连接尝试会产生类似下面的错误：**

```
MongoDB shell version v4.2.0
2019-09-11T23:18:31.696+0100 W  NETWORK  [js] The server certificate does not
match the host name. Hostname: 127.0.0.1 does not match
2019-09-11T23:18:31.702+0100 E  QUERY    [js] Error: Could not find user
"CN=client2,OU=MyClients,O=MongoDB,L=New York,ST=NY,C=US" for db "$external" :
connect@src/mongo/shell/mongo.js:341:17
@(connect):3:6
2019-09-11T23:18:31.707+0100 F  -        [main] exception: connect failed
2019-09-11T23:18:31.707+0100 E  -        [main] exiting with code 1
```

> [!note] 同样的流程适用于分片集群（p426）
> **本章教程中我们看了「用 x.509 证书作为认证基础、并加密副本集中客户端与成员之间通信」的一个例子。同样的流程对分片集群也一样适用。**

> [!warning] 保护一个 MongoDB 集群的两条提醒（p426，原文明确）
> 1. **你为成员机器或客户端生成并签署证书的「那些目录、root CA 和 signing CA，以及执行生成与签署的那台主机本身」，都应当被保护，免受未授权访问。**
> 2. **为简单起见，本教程中的 root CA 和 signing CA 密钥没有用密码保护。在生产环境中，必须使用密码来保护密钥免受未授权使用。**

> [!question] 第 19 章自测
> 1. 保护 MongoDB 的三项安全措施是什么？本章覆盖哪两项？
> 2. authentication 与 authorization 的区别？Community 与 Enterprise 各支持哪些机制？
> 3. 认证数据库与用户唯一标识是什么关系？用户的权限范围受限于认证数据库吗？
> 4. `dbAdmin` 不授予什么权限？`clusterAdmin` 合并了哪三个角色外加什么动作？`root` 合并了哪些？
> 5. 启用 auth 的两种方式是什么？为什么必须先创建 admin 用户？配置副本集的正确顺序是什么？
> 6. x.509 成员证书的四条硬性要求是什么？CA 的作用是什么？
> 7. 为什么推荐用 intermediate CA 而不是 root CA 直接签？`root-ca.pem` 里拼了哪两个文件、给哪个选项用？
> 8. 成员证书与客户端证书必须在什么上不同？靠本教程里的哪个变量区分？
> 9. 生成一张证书的三步是哪三个 openssl 命令？
> 10. 创建 x.509 admin 用户必须加在哪个数据库？用什么作为用户名？一张证书能认证多个用户吗？
> 11. 启用 auth 重启 mongod 需要哪五个 TLS/认证相关选项？`--tlsAllowInvalidHostnames` 的定位是什么？
> 12. 用 client2.pem 连接为什么会报错？错误信息里最关键的一句是什么？

---

### 第 20 章 Durability（p427）

> [!abstract] 本章主线
> **Durability（持久性）是数据库系统的一个属性，它保证「已经提交到数据库的写操作将永久存活」。**
> 例：如果一个订票系统报告你的演唱会座位已经订好，那么**即使订票系统的某个部分崩溃，你的座位也应当仍然是订好的**。
> **对 MongoDB 而言，我们需要在集群（更具体地说，副本集）层面来考量持久性。**
> 三层次的持久性：**成员级靠 journal（WAL）→ 集群级靠 write concern（写）与 read concern（读）→ 事务级靠事务级 write concern。**

> [!tip] 本章覆盖
> ① MongoDB 如何通过 journaling 在**副本集成员级别**保证持久性 ② 如何用 **write concern** 在集群级别保证持久性 ③ 如何配置应用与集群以得到你需要的持久性级别 ④ 如何用 **read concern** 在集群级别保证持久性 ⑤ 如何为副本集中的**事务**设置持久性级别
>
> **本章全程讨论副本集中的持久性。三成员副本集是生产应用推荐的最基本集群。这里的讨论同样适用于成员更多的副本集、以及分片集群。**

#### Durability at the Member Level Through Journaling（p427）

- **为了在服务器故障的情况下提供持久性，MongoDB 使用一种称为 journal 的 write-ahead log（WAL，预写日志）。WAL 是数据库系统中一种常用的持久性技术。**
- **其思想是：在把这些变更应用到数据库本身之前，我们先把「将要对数据库做出的变更」的一种表示写入一个持久介质（即磁盘）。**
- **在许多数据库系统中，WAL 也被用来提供「原子性」这一数据库属性。然而，MongoDB 使用其他技术来确保原子写。**

**4.0 起 journal 与 oplog 同格式（p428）**：

- **从 MongoDB 4.0 开始，随着一个应用对副本集执行写，对于所有被复制集合中的数据，MongoDB 使用与 [[oplog]] 相同的格式来创建 journal 条目。**
- 如第 11 章所述，**MongoDB 使用基于 oplog 的 statement-based replication（基于语句的复制）**。oplog 中的语句是「一次写对每个受影响文档所做的实际 MongoDB 变更」的一种表示。因此：
  - **oplog 语句很容易被应用到副本集的任何成员，无论成员之间的版本、硬件或任何其他差异如何；**
  - **此外，每一条 oplog 语句都是幂等的** —— 意味着它可以被应用任意多次，结果永远是数据库上的同一次变更。

> [!note] 原文脚注 1（p428）
> **MongoDB 对 `local` 数据库的写使用不同的格式**（`local` 存放复制过程中使用的数据以及其他实例特有的数据），**但其原理与应用是相似的。**

**内存视图与 flush 时序（p428，必背数值）**：

| 项 | 默认间隔 |
|---|---|
| **journal 条目 flush 到磁盘** | **每 50 毫秒** |
| **数据库文件 flush 到磁盘** | **每 60 秒** |

- **与大多数数据库一样，MongoDB 同时维护 journal 与数据库数据文件的内存视图（in-memory views）。**
- **flush 数据文件的那个 60 秒间隔被称为一个 checkpoint（检查点）。**
- **journal 被用来为「自上一个 checkpoint 以来被写入的数据」提供持久性。** 就持久性而言：**如果服务器突然停止，那么当它被重启时，journal 可以被用来重放任何在关闭之前还没被 flush 到磁盘的写。**

**journal 文件的组织（p428）**：

| 要点 | 说明 |
|---|---|
| 位置 | **MongoDB 在 `dbPath` 目录下创建一个名为 `journal` 的子目录** |
| 命名 | **WiredTiger（MongoDB 默认存储引擎）的 journal 文件名格式为 `WiredTigerLog.<sequence>`，其中 `<sequence>` 是一个从 `0000000001` 开始的、以零填充的数字** |
| 压缩 | **除了非常小的日志记录之外，MongoDB 会压缩写入 journal 的数据** |
| 大小上限 | **journal 文件的最大大小限制约为 100 MB。一旦某个 journal 文件超过该限制，MongoDB 会创建一个新的 journal 文件，并开始在那里写入新记录** |
| 自动清理 | **由于 journal 文件只在「恢复自上一个 checkpoint 以来的数据」时才被需要，MongoDB 会在写入一个新的 checkpoint 之后自动删除"旧的" journal 文件 —— 即那些在最近的 checkpoint 之前写入的文件** |

**崩溃恢复（p428）**：

- **如果发生崩溃（或 `kill -9`），mongod 会在启动时重放它的 journal 文件。**
- **默认情况下，可能丢失的写入的最大范围是：最后 100 ms 内所做的那些写，加上把 journal 写 flush 到磁盘所需的时间。**

> [!warning] 想缩短这个窗口 → 两个选项 + 一个代价（p428-429）
> 1. **用 mongod 命令的 `--journalCommitInterval` 选项来改变间隔。该选项接受 1 到 500 ms 之间的值。**
> 2. **在 write concern 中指定「所有写都应当 journal 到磁盘」**（见下一节）。
>
> **缩短 journal 落盘间隔会对性能产生负面影响 —— 所以在更改 journaling 默认值之前，你需要确信这对你的应用意味着什么。**

#### Durability at the Cluster Level Using Write Concern（p429）

- **借助 write concern，你可以指定你的应用在响应写请求时所需要什么级别的确认（acknowledgment）。**
- **在一个副本集中，网络分区、服务器故障或数据中心中断，都可能使写无法被复制到每一个成员，甚至无法复制到多数派成员。**
- **当副本集恢复到正常状态时，那些「没有被复制到多数派的写」是有可能被回滚的。在这些情况下，客户端与数据库对「哪些数据已被提交」可能持有不同的视图。**
- **有些应用在某些情况下接受写被回滚** —— 例如，在某类社交应用中回滚少量评论是可以接受的。
- **MongoDB 在集群级别支持一系列持久性保证，使应用设计者能够为他们的用例选择最合适的持久性级别。**

##### The w and wtimeout Options for writeConcern（p429）

- **MongoDB 查询语言支持为所有 insert 和 update 方法指定一个 write concern。**

```javascript
try {
   db.products.insertOne(
       { sku: "H1100335456", item: "Electric Toothbrush Head", quantity: 3 },
       { writeConcern: { w : "majority", wtimeout : 100 } }
   );
} catch (e) {
   print (e);
}
```

| 要点 | 说明 |
|---|---|
| 传参方式 | **所有 insert 和 update 方法都接受第二个参数 —— 一个文档。在这个文档中你可以为 `writeConcern` 指定一个值** |
| `w : "majority"` 的语义 | **只有当该写被成功复制到我们应用副本集的多数派成员时，我们才希望看到服务端返回的「写已成功完成」的确认** |
| `wtimeout : 100` 的语义 | **如果该写在 100 ms 或更短时间内没有被复制到多数派成员，该写应当返回一个错误** |

> [!warning] 超时 ≠ 回滚（p429，重要）
> **在这种错误的情况下，MongoDB 不会撤销「在 write concern 超出时限之前已经成功执行的数据修改」—— 如何处理这类超时，将取决于应用自己。**
> **一般而言，你应当把 `wtimeout` 值配置成「只有在异常情况（unusual circumstances）下应用才会经历超时」，并且你的应用针对一个超时错误所采取的任何行动，都要能确保你数据的正确状态。**
> **在大多数情况下，你的应用应当尝试判断：这个超时究竟是网络通信的一次瞬时变慢，还是某种更严重（significant）的问题。**

**`w` 的三种取值（p430）**：

| 取值 | 含义 |
|---|---|
| **`"majority"`** | 多数派（如前例） |
| **0 到「副本集成员数」之间的一个整数** | 指定一个具体数字 |
| **一个 tag set** | **你可以给副本集成员打 tag —— 比如说用来标识哪些跑在 SSD 上、哪些跑在机械盘（spinning disks）上，或者哪些用于报表、哪些用于 OLTP 负载。你可以把一个 tag set 作为 `w` 的值，以确保「只有在该写已被提交到匹配所提供 tag set 的至少一个成员之后」，才对它进行确认** |

##### The j (Journaling) Option for writeConcern（p430）

- **除了为 `w` 提供一个值之外，你还可以通过在 write concern 文档中使用 `j` 选项，来请求「该写操作已经被写入 journal」的确认。**
- **当 `j` 的值为 `true` 时，只有在「所请求数量的成员（`w` 的值）都已经把该操作写入它们磁盘上的 journal」之后，MongoDB 才会确认一次成功的写。**

```javascript
try {
   db.products.insertOne(
       { sku: "H1100335456", item: "Electric Toothbrush Head", quantity: 3 },
       { writeConcern: { w : "majority", wtimeout : 100, j : true } }
   );
} catch (e) {
   print (e);
}
```

| 方案 | 后果 |
|---|---|
| **不等待 journaling** | **在每个成员上有一段大约 100 ms 的短暂窗口：如果服务器进程或硬件在这期间宕机，一次写可能会被丢失** |
| **等待 journaling 后再确认** | **确实带有性能代价（performance penalty）** |

> [!note] 本章反复强调的原则（p430）
> **在处理你应用的持久性关切时，至关重要的一点是：仔细评估你的应用有哪些需求，并权衡你所选择的持久性设置带来的性能影响。**

#### Durability at a Cluster Level Using Read Concern（p430）

- **在 MongoDB 中，read concerns 允许配置「结果在什么时点被读取」。这可以让客户端在这些写变得持久之前就看到写的结果。**
- **一个 read concern 可以与一个 write concern 一起使用，来控制向一个应用所做出的「一致性级别」与「可用性保证」。**

> [!warning] read concern ≠ read preference（p431，最高频的混淆点）
> - **read preferences 处理的是「数据从哪里被读取」—— 具体来说，read preferences 决定副本集中承载数据的那个（些）成员。默认的 read preference 是从 primary 读。**
> - **read concern 决定的是「正在被读取的数据的一致性与隔离属性」。**
> **两者不应该被混淆。**

**三种 read concern（p431）**：

| read concern | 语义 |
|---|---|
| **`local`（默认）** | **返回数据时，不保证这些数据已经被写入多数派承载数据的副本集成员。这可能导致这些数据在未来被回滚** |
| **`majority`** | **只返回持久的数据（不会被回滚）—— 即那些已经被副本集多数派成员确认过的数据** |
| **`linearizable`**（**MongoDB 3.4 加入**） | **确保所返回的数据反映了「在该读操作开始之前已经完成的、所有成功的多数派确认写」。它可能会等待并发执行的写完成，然后才提供结果** |

- **同样地，与 write concerns 一样 —— 在为你的应用选择适当的 concern 之前，你需要把 read concerns 的性能影响，与它们所提供的持久性和隔离保证放在一起权衡。**

#### Durability of Transactions Using a Write Concern（p431）

**为什么很多应用不需要事务**：

- **在 MongoDB 中，针对单个文档的操作是原子的。你可以使用嵌入文档和数组来在单个文档中表达实体之间的关系，而不是使用一个「把实体和关系拆分到多个集合」的规范化数据模型。**
- **因此，许多应用并不需要多文档事务。**

**什么时候需要**：

- **然而，对于那些需要对「多个文档的更新」具备原子性的用例，MongoDB 提供了对副本集执行多文档事务的能力。**
- **多文档事务可以跨多个操作、多个文档、多个集合和多个数据库使用。**
- **[[事务]]要求事务内的所有数据变更都成功。如果任何一个操作失败，事务就中止（aborts），并且所有数据变更被丢弃。如果所有操作都成功，事务中所做的所有数据变更被保存，并且这些写对未来的读变得可见。**

**事务的 write concern 规则（p431-432，必背）**：

| 规则 | 说明 |
|---|---|
| **设置层级** | **与单个写操作一样，你可以为事务指定一个 write concern。你要在「事务级别」设置 write concern，而不是在单个操作级别** |
| **commit 时用哪个** | **在 commit 时，事务使用事务级别的 write concern 来提交这些写操作。为事务内部的单个操作所设置的 write concern 会被忽略** |
| **设置时机** | **你可以在事务开始时为事务的 commit 设置 write concern** |
| **`w: 0`** | **事务不支持 write concern 为 0** |
| **`w: 1`** | **如果对事务使用 write concern 1，那么在发生 failover 时它可能被回滚** |
| **`w: "majority"`** | **你可以使用 `"majority"` 的 writeConcern，以确保事务在面对「可能迫使副本集发生 failover 的网络与服务器故障」时是持久的** |

```javascript
function updateEmployeeInfo(session) {
    employeesCollection = session.getDatabase("hr").employees;
    eventsCollection = session.getDatabase("reporting").events;
    session.startTransaction( {writeConcern: { w: "majority" } } );
    try{
        employeesCollection.updateOne( { employee: 3 },
                                       { $set: { status: "Inactive" } } );
        eventsCollection.insertOne( { employee: 3, status: { new: "Inactive",
                                      old: "Active" } } );
    } catch (error) {
        print("Caught exception during transaction, aborting.");
        session.abortTransaction();
        throw error;
    }
    commitWithRetry(session);
}
```

#### What MongoDB Does Not Guarantee（p432）

> [!warning] MongoDB 无法保证持久性的几种情况
> 1. **存在硬件问题或文件系统 bug 时。特别是：如果一块硬盘损坏了，MongoDB 没有任何办法保护你的数据。**
> 2. **不同种类的硬件和软件可能有不同的持久性保证。例如，一些更廉价或更老旧的硬盘会在「一次写被排队等待写入」时就报告该写成功，而不是在它实际被写入时。MongoDB 无法防御这种层面的错报（misreporting）：如果系统崩溃，数据可能会丢失。**
>
> **基本上，MongoDB 只和底层系统一样安全：如果硬件或文件系统破坏了数据，MongoDB 无法阻止它。**
> **请使用复制来防御系统问题 —— 如果一台机器失败了，希望还有另一台仍在正常运转。**

#### Checking for Corruption（p432）

- **`validate` 命令可以被用来检查一个集合是否损坏。**

```javascript
db.movies.validate({full: true})
{
  "ns" : "sample_mflix.movies",
  "nInvalidDocuments" : NumberLong(0),
  "nrecords" : 45993,
  "nIndexes" : 5,
  "keysPerIndex" : {
     "_id_" : 45993,
     "$**_text" : 3671341,
     "genres_1_imdb.rating_1_metacritic_1" : 94880,
     "tomatoes_rating" : 45993,
     "getMovies" : 45993
  },
  "indexDetails" : {
     "$**_text" : { "valid" : true },
     "_id_" : { "valid" : true },
     "genres_1_imdb.rating_1_metacritic_1" : { "valid" : true },
     "getMovies" : { "valid" : true },
     "tomatoes_rating" : { "valid" : true }
  },
  "valid" : true,
  "warnings" : [ ],
  "errors" : [ ],
  "extraIndexEntries" : [ ],
  "missingIndexEntries" : [ ],
  "ok" : 1
}
```

| 要点 | 说明 |
|---|---|
| **主要看哪个字段** | **你要找的主要字段是 `"valid"` —— 希望它是 `true`。如果不是，`validate` 会给出它所发现的损坏的一些细节。** |
| 输出可读性 | **validate 的大部分输出描述的是集合的内部结构、以及用于理解跨集群操作顺序的时间戳。这些对调试并不特别有用**（关于集合内部结构的更多信息见附录 B）。 |
| 适用范围与索引检查 | **你只能对集合运行 `validate`**；**它也会在 `indexDetails` 字段中检查相关的索引 —— 但这需要一次 full validate，即用 `{ full: true }` 选项来配置。** |

> [!question] 第 20 章自测
> 1. 什么是 durability？为什么要在副本集/集群层面考量它？
> 2. journal 是什么？MongoDB 默认多久 flush journal、多久 flush 数据文件？checkpoint 指哪个间隔？
> 3. journal 文件在哪、叫什么格式、单个文件上限多少、什么时候被自动删除？
> 4. 崩溃后 mongod 做什么？默认最多丢多少写？`--journalCommitInterval` 的取值范围？
> 5. `wtimeout` 超时后 MongoDB 会撤销已成功的修改吗？应用应该怎么处理超时？
> 6. `w` 可以取哪三种值？tag set 的用途举例？
> 7. `j: true` 的语义与代价分别是什么？
> 8. read concern 与 read preference 的区别？三种 read concern 各自语义？默认哪个？
> 9. 事务的 write concern 设在哪一层？单个操作上的会被怎样？`w: 0` / `w: 1` / `w: majority` 各有什么说法？
> 10. MongoDB 不保证持久性的两种情况是什么？根本对策是什么？
> 11. `validate` 主要看哪个字段？要连索引一起检查需要什么选项？

---

## Part VI. Server Administration（p435）

> [!abstract] 第六部分主线
> 前面是「怎么设计应用」，第六部分是「**怎么把服务器跑起来并管住它**」：第 21 章生产部署与启动选项 → 第 22 章监控 → 第 23 章备份 → 第 24 章部署与网络。
> 一句话：**能在生产上稳稳跑起来、看得见、备份得了、扩得动，前面所有设计才有意义。**

### 第 21 章 Setting Up MongoDB in Production（p437）

> [!abstract] 本章主线
> 第 2 章讲过「怎么把 mongod 跑起来」，本章讲「**在生产上怎么跑**」：常用启动选项 → 配置文件（YAML + 4.2 的 expansion directives）→ 安全关闭 → 安全相关选项 → 静态加密 → TLS → 日志。
> 一句话：**启动选项决定了这台机器上 mongod 的身份（端口、数据目录、日志、绑定网卡），关闭方式决定了会不会丢数据。**

> [!tip] 本章覆盖点
> - 常用选项：`--dbpath` / `--port` / `--fork` / `--logpath` / `--directoryperdb` / `--config`
> - `local.startup_log`：每次启动写入一条文档，可用于追踪升级
> - 配置文件：YAML 格式、`--configExpand` + `__rest` / `__exec`
> - 关闭：`{shutdown:1}`、`force:true`、SIGINT / SIGTERM / SIGUSR1
> - 安全：`--bind_ip`（3.6+ 默认 localhost）、`--nounixsocket`、`--noscripting`
> - 加密：企业版 `--enableEncryption` / `--encryptionCipherMode` / `--encryptionKeyFile`
> - 日志：`logLevel`、`logComponentVerbosity`、`setProfilingLevel(1,500)`、`logRotate`

#### Starting from the Command Line（p437）

MongoDB 服务器由 `mongod` 可执行文件启动，选项非常多 —— 全部列表用 `mongod --help` 查看。下面是生产上最常用、也最该记牢的几个。

| 选项 | 作用 | 关键细节 |
|---|---|---|
| `--dbpath` | 指定数据目录 | 默认 `/data/db/`（Windows 为二进制所在卷的 `\data\db\`）；**同一台机器上的每个 mongod 必须有独立数据目录** |
| `--port` | 监听端口 | 默认 `27017`；同机多实例必须不同端口 |
| `--fork` | Unix 下以守护进程方式运行 | **必须同时指定 `--logpath`** |
| `--logpath` | 输出重定向到文件 | 文件不存在则创建；**已存在则覆盖**，想保留旧日志必须加 `--logappend` |
| `--directoryperdb` | 每个数据库单独一个目录 | 便于把不同库挂到不同磁盘（如把 `local` 库单独放一块盘、把重负载库放 SSD） |
| `--config` | 从配置文件读取选项 | 保证重启之间选项一致 |

启动时的两类典型报错（必须认得）：

```
exception in initAndListen: DBPathInUse: Unable to lock the
      lock file: \ data/db/mongod.lock (Resource temporarily unavailable).
      Another mongod instance is already running on the
      data/db directory,
      \ terminating
```

```
Failed to set up listener: SocketException: Address already in use.
```

> [!note] `mongod.lock` 与预分配
> `mongod` 启动时会在数据目录创建 `mongod.lock` 文件，**阻止其它 mongod 进程使用该目录**（对应上面第一条 `DBPathInUse`）。
> 首次启动（空数据目录）时，文件系统预分配数据库文件可能要几分钟；`--fork` 的父进程会等到预分配完成、mongod 可以接受连接后才返回 —— 所以 **fork 看起来像卡住了**，此时应该去 `tail` 日志看它在做什么。

启动示例（守护进程 + 5586 端口 + 日志追加）：

```bash
$ ./mongod --dbpath data/db --port 5586 --fork --logpath mongodb.log --logappend
2019-09-06T22:52:25.376-0500 I CONTROL [main]
    Automatically disabling TLS 1.0, \ to force-enable TLS 1.0 specify
    --sslDisabledProtocols 'none'
    about to fork child process, waiting until server is ready for connections.
    forked process: 27610
    child process started successfully, parent exiting
```

> [!warning] 启动日志一定要看一眼
> 从 init 脚本启动时最容易漏掉这一步，但**日志里经常藏着能避免后续故障的重要 warning**。mongod 会警告的典型问题：
> - 跑在 32 位机器上（MongoDB 不是为 32 位设计的）
> - 开启了 NUMA（会把应用拖慢到爬行）
> - 系统允许的打开文件描述符不够（MongoDB 会用很多 fd）
>
> 启动 banner 不会随重启变化，所以确认过之后可以放心忽略；但**每次安装、升级、崩溃恢复之后都要再看一遍**。启动 warning 也会在 shell 启动时显示。

##### local.startup_log（p439）

每次启动数据库，MongoDB 都会往 `local.startup_log` 写一条文档，描述 MongoDB 版本、宿主系统以及**本次启动实际使用的选项**：

```javascript
> db.startup_log.findOne()   // 在 local 库下
{
    "gitVersion" : "a4b751dcf51dd249c5865812b390cfd1c0129c30",
    "modules" : [ "enterprise" ],
    "allocator" : "system",
    "javascriptEngine" : "mozjs",
    "sysInfo" : "deprecated",
    "versionArray" : [ 4, 2, 0, 0 ],
    "openssl" : { "running" : "Apple Secure Transport" },
    "buildEnvironment" : {
        "distmod" : "",
        "distarch" : "x86_64",
        "cc" : "gcc: Apple LLVM version 8.1.0 (clang-802.0.42)",
        "target_arch" : "x86_64",
        "target_os" : "macOS"
    },
    "bits" : 64,
    "debug" : false,
    "maxBsonObjectSize" : 16777216,
    "storageEngines" : [
        "biggie", "devnull", "ephemeralForTest",
        "inMemory", "queryable_wt", "wiredTiger"
    ]
}
```

> [!tip] 为什么有用
> `startup_log` 是**追踪升级与行为变化**的好工具：升级前后各存一份，就能直接 diff 出版本、编译环境、启用的存储引擎、实际生效选项的差异。

#### File-Based Configuration（p441）

选项多、或需要自动化启动时，用配置文件。通过 `-f` 或 `--config` 指定：

```bash
$ mongod --config ~/.mongodb.conf
```

配置文件支持的选项与命令行**完全相同，只是格式不同**；自 MongoDB 2.6 起使用 **YAML** 格式。下面这份配置与前面命令行启动完全等价：

```yaml
systemLog:
   destination: file
   path: "mongod.log"
   logAppend: true
storage:
   dbPath: data/db
processManagement:
   fork: true
net:
   port: 5586
```

> [!note] YAML vs startup_log 里的 JSON
> 同一批选项在 `startup_log` 文档里是以 **JSON**（而不是 YAML）呈现的，内容一致、只是序列化格式不同。

##### Expansion Directives（4.2 新增，p441）

MongoDB 4.2 加入 **expansion directives**，允许加载配置文件中的**某个值**，甚至加载**整个配置文件**。最大好处是：**密码、安全证书这类机密信息不必直接写进配置文件**。

- 通过命令行选项 `--configExpand` 启用，且必须列出你想启用的具体 directive
- 当前实现了两种：`__rest` 与 `__exec`

| Directive | 从哪里加载 |
|---|---|
| `__rest` | 从 **REST endpoint** 加载指定配置值或整个配置文件 |
| `__exec` | 从 **shell / 终端命令**的输出加载指定配置值或整个配置文件 |

#### Stopping MongoDB（p442）

能安全地把 MongoDB 停下来，至少和能启动它一样重要。

**干净关闭的首选：`shutdown` 命令**（admin 命令，必须在 `admin` 库上执行）：

```javascript
> use admin
switched to db admin
> db.shutdownServer()
server should be down...
```

> [!important] 在 primary 上执行时会先 step down
> 在 primary 上执行 `shutdown` 时，mongod 会**先主动 step down，并等待一个 secondary 追上**，再关闭服务器 —— 这样能把 [[选举]] 后发生 rollback 的概率降到最低。
> 但这个关闭**不保证成功**：如果几秒内没有能追上的 secondary，命令会失败、primary 也不会关闭：

```javascript
> db.shutdownServer()
{
    "closest" : NumberLong(1349465327),
    "difference" : NumberLong(20),
    "errmsg" : "no secondaries within 10 seconds of my optime",
    "ok" : 0
}
```

需要强关 primary 时加 `force`：

```javascript
db.adminCommand({"shutdown" : 1, "force" : true})
```

| 方式 | 怎么发 | 后果 |
|---|---|---|
| `{shutdown:1}`（secondary / 无副本集） | `db.shutdownServer()` | 干净关闭 |
| `{shutdown:1}`（primary） | 同上 | 先 step down、等 secondary 追上；失败则报 `no secondaries within 10 seconds of my optime` |
| `{shutdown:1, force:true}` | `db.adminCommand(...)` | 等价于 SIGINT / SIGTERM：干净关闭，但**可能有未复制的数据** |
| SIGINT | 前台终端按 `Ctrl-C`；或 `kill -2 10014` | 干净关闭 |
| SIGTERM | `kill 10014` | 干净关闭 |
| SIGUSR1 | `kill -USR1 <pid>` | **日志轮转**（不是关闭） |
| `logRotate` 命令 | `db.adminCommand({"logRotate":1})` | 日志轮转 |

> [!note] SIGINT / SIGTERM 时 mongod 做什么
> 收到信号后 mongod 会做干净关闭：**等待正在运行的操作和文件预分配结束**（可能要一会儿）→ 关闭所有打开的连接 → **把所有数据 flush 到磁盘** → 停止。

#### Security（p443）

第一原则：**不要把 MongoDB 服务器暴露在公网**。应当用防火墙把 MongoDB 限制在内网地址可达。

在此之上，可以在配置文件里加这几个选项：

| 选项 | 作用与注意点 |
|---|---|
| `--bind_ip` | 指定监听的网卡。一般应为**内网 IP**：应用服务器和集群其它成员能访问、外网访问不到。`mongos` 若与应用服务器同机，`localhost` 即可；**config server 和 shard 必须能被其它机器访问，要用非 localhost 地址** |
| `--nounixsocket` | 禁用 UNIX domain socket 监听。只有在「本机同时跑应用服务器」时才需要走文件系统 socket，否则一律禁掉更省事 |
| `--noscripting` | 禁用服务端 JavaScript 执行。已报告的若干 MongoDB 安全问题与 JS 相关，应用允许的话建议禁用 |

> [!warning] 3.6 起默认只绑 localhost
> 从 MongoDB 3.6 开始，`mongod` 与 `mongos` **默认绑定到 localhost**，只接受来自本机的连接 —— 这是为了降低未加防护实例暴露在外的风险。要绑其它地址，用配置文件 `net.bindIp` 或命令行 `--bind_ip` 指定主机名 / IP 列表。

> [!warning] `--noscripting` 的副作用
> 若干 shell helper 依赖服务端 JavaScript，**最典型的是 `sh.status()`**。禁用 JS 后运行这些 helper 会报错。

#### Data Encryption（p444）

数据加密（encryption at rest）是 **MongoDB Enterprise 专有**功能，社区版不支持。

加密流程四步：

1. 生成 **master key**
2. 为每个数据库生成 **database key**
3. 用 database key **加密数据**
4. 用 master key **加密 database key**

使用数据加密时，**所有数据文件在文件系统层面都是加密的**；数据只在**内存中**和**传输过程中**是明文。若要加密所有网络流量，用 TLS/SSL。

| 选项 | 说明 |
|---|---|
| `--enableEncryption` | 在 WiredTiger 存储引擎上启用加密，即「**encryption at rest**」；内存与磁盘中的数据都会被加密。**默认 false**，必须设为 true 才能传入密钥并配置加密 |
| `--encryptionCipherMode` | 设置静态加密的 cipher mode，两种可选：`AES256-CBC`（256 位 AES，Cipher Block Chaining 模式）与 `AES256-GCM`（Galois/Counter Mode）。**自 MongoDB 4.0 起，Windows 上的企业版不再支持 AES256-GCM** |
| `--encryptionKeyFile` | 若不使用 KMIP 管理密钥，用此项指定本地 keyfile 路径 |

> [!info] KMIP
> MongoDB Enterprise 还支持通过 **KMIP（Key Management Interoperability Protocol）**管理密钥，书中不展开。

#### SSL Connections（p445）

如第 18 章所述，MongoDB 支持用 TLS/SSL 做**传输加密**，该特性**所有版本都有**。默认连接是明文传输的；用 `--tlsMode` 及相关选项配置。驱动侧如何建立 TLS/SSL 连接需查对应语言驱动文档。

#### Logging（p445）

默认 `mongod` 把日志输出到 **stdout**，大多数 init 脚本用 `--logpath` 改到文件。

> [!note] 多实例必须分开日志文件
> 一台机器上同时跑 `mongod` 和 `mongos` 时，务必让它们的日志写到**不同文件**，并确保你知道日志在哪、且有读权限。

> [!warning] 不要用 `--quiet`
> MongoDB 日志很多，但**不要加 `--quiet`**（会屏蔽部分日志）。保持默认级别通常刚刚好：足够做基本排障（为什么慢、为什么起不来），又不会占太多空间。

需要更多日志时，两种做法：

```javascript
// 全局日志级别调到 3
> db.adminCommand({"setParameter" : 1, "logLevel" : 3})

// 只把 query 组件调到 2，默认 verbosity 设为 1
> db.adminCommand({"setParameter" : 1, logComponentVerbosity:
        { verbosity: 1, query: { verbosity: 2 }}})
```

也可以在启动时用 `--setParameter` 传入。

| 级别 | 表现 |
|---|---|
| 0 | 默认，调试结束**记得调回 0** |
| 1–4 | 逐级更详细 |
| 5 | 几乎打印每一个动作，**包括每个请求的内容**；会产生大量 I/O，忙系统上会变慢 |

> [!tip] 需要看「每个操作」时，开 profiler 比开 logLevel 5 更好
> 想看实时发生的每一个操作，启用 profiling 是更合适的选择，而不是把日志拉到 5。

慢查询阈值默认 **100 ms**，可用 `setProfilingLevel` 改：

```javascript
> // Only log queries that take longer than 500 ms
> db.setProfilingLevel(1, 500)
{ "was" : 0, "slowms" : 100, "ok" : 1 }
> db.setProfilingLevel(0)
{ "was" : 1, "slowms" : 500, "ok" : 1 }
```

> [!warning] `slowms` 的副作用（易错）
> 第二行把 profiling 关掉了，但**第一行给的毫秒值会继续作为全库范围的日志阈值**保留。也可用 `--slowms` 在重启时设置该参数。

最后，**配一个 cron 每天或每周轮转日志**。若 MongoDB 是用 `--logpath` 启动的，向进程发 **SIGUSR1** 信号即可轮转；等价命令：

```javascript
> db.adminCommand({"logRotate" : 1})
```

> [!warning] 没有 `--logpath` 就不能轮转日志。

> [!question] 第 21 章自测
> 1. 同一台机器上跑三个 mongod，必须分别指定什么？
> 2. `--fork` 必须搭配哪个选项？首次启动时 fork「卡住」通常是什么原因、怎么确认？
> 3. 为什么 `--logpath` 建议配合 `--logappend`？
> 4. `--directoryperdb` 解决了什么问题？举两个使用场景。
> 5. `local.startup_log` 里能看到什么？它的实际用途是什么？
> 6. 在 primary 上执行 `db.shutdownServer()` 会发生什么？失败时报错信息是什么？怎么强关？
> 7. `{shutdown:1, force:true}` 与 SIGINT / SIGTERM 的关系是什么？代价是什么？
> 8. 从 3.6 起 mongod/mongos 默认绑定什么？config server 和 shard 为什么不能这样？
> 9. 关掉服务端 JavaScript 后，哪个常用 shell helper 会失效？
> 10. 企业版静态加密的四步流程是什么？两种 cipher mode 及 Windows 上的限制？
> 11. 日志级别调到 5 有什么风险？想看每个实时操作应该用什么替代？
> 12. `setProfilingLevel(0)` 之后 `slowms` 会变成什么？
> 13. 轮转日志有哪两种方式？前提条件是什么？

---

### 第 22 章 Monitoring MongoDB（p447）

> [!abstract] 本章主线
> 部署之前就该把监控搭好。本章讲三件事：**怎么跟踪 MongoDB 的内存使用**、**怎么跟踪应用性能指标**、**怎么诊断复制问题**。
> 书中示例图来自 **MongoDB Ops Manager**（Atlas 的监控能力与其非常相似；MongoDB 还有免费监控服务，覆盖 standalone 与副本集，数据保留 24 小时，提供操作执行时间、内存、CPU、操作计数的粗粒度统计）。
> 一句话：**监控不一定要用 Ops Manager / Atlas，但一定要有 —— 它能让你在问题变成故障前发现它。**

> [!tip] 本章覆盖点
> - 三种内存指标：resident / virtual / mapped
> - page faults 与 I/O wait
> - working set 的计算与五个层级
> - CPU、排队（read/write tickets，默认各 128）
> - 磁盘剩余空间与六种扩容手段
> - [[副本集]] 监控：replication lag 与 oplog 长度

#### Monitoring Memory Usage（p447）

内存访问快、磁盘访问慢；但内存贵、磁盘便宜，**MongoDB 通常先把内存耗尽，再耗尽其它任何资源**。

> [!info] 建议复习原书图表：第 448 页 - 图 22-1
> 从上到下三条线依次是 **virtual、resident、mapped** 内存。mapped 只对 4.0 之前使用 MMAP 引擎的部署有意义；WiredTiger 下应为 0。

##### Introduction to Computer Memory（p448）

- 计算机典型形态：**少量访问快的内存 + 大量访问慢的磁盘**
- 请求一个还在磁盘上的数据页时，系统发生 **page fault**，把该页从磁盘拷进内存；之后访问就极快
- 若程序不再使用该页、且内存被其它页填满，**旧页会被逐出（evict）**，重新只存在于磁盘
- 结论：**MongoDB 越少从磁盘拷数据越好**；能几乎全在内存中运行就最快 → 内存使用是最该跟踪的指标之一

##### Tracking Memory Usage（p448）

Ops Manager 报告三种「内存」：

| 类型 | 含义 |
|---|---|
| **resident memory** | MongoDB 在 RAM 中**明确拥有**的内存。查询一个文档、该页被 page in，这一页就计入 resident |
| **virtual memory** | 操作系统提供的抽象，对进程隐藏物理存储细节，每个进程看到连续地址空间。Ops Manager 中通常**约为 mapped 的两倍** |
| **mapped memory** | MongoDB **曾经访问过的全部数据**（拥有地址的全部页），通常约等于数据集大小 |

> [!note] 虚拟地址不是物理地址
> MongoDB 拿到的是页的**虚拟地址**，不是 RAM 中的真实地址。内核即使把该页逐出，MongoDB 仍可用这个地址访问：向内核请求 → 内核查 page cache → 发现不在 → page fault 拷入 → 返回。

- 数据能完全放进内存时，resident 应**约等于数据大小**
- 「数据在内存中」永远指数据在 **RAM** 中

> [!info] 建议复习原书图表：第 449 页 - 图 22-1 说明
> **mapped memory 仅对 4.0 之前使用 MMAP 存储引擎的部署有意义**；现在用 WiredTiger，mapped 应为 **0**。
> MongoDB 专用机器上，resident 应**略小于总内存**（假设 working set ≥ 内存大小）。

> [!warning] resident 本身说明不了太多
> resident 是真正跟踪「有多少数据在物理 RAM 中」的指标，但**单看它并不能说明 MongoDB 是如何使用内存的** —— 还要结合 page faults。

##### Tracking Page Faults（p449）

page faults 数量 = MongoDB 要找的数据**不在 RAM 中**的次数。

> [!info] 建议复习原书图表：第 450 页 - 图 22-2 / 图 22-3
> 图 22-2 是每分钟缺页数百次的系统，图 22-3 是每分钟缺页几次。**单看数字没有意义**：如果图 22-2 的磁盘扛得住、应用也能接受寻道延迟，那缺页多本身不是问题。

关键判断标准：

- 应用能接受 → 没问题；应用无法接受磁盘读取带来的延迟增加 → **只能把全部数据放进内存，或换 SSD**
- **磁盘过载时缺页才真正成为问题**：磁盘负载能力不是线性的，一旦开始过载，每个操作排队时间越来越长，形成连锁反应，通常存在一个**性能开始快速下降的拐点** → 别贴着磁盘最大负载跑

> [!tip] 建立基线再告警
> 持续跟踪缺页数：应用在某个缺页数量下表现良好，就有了「系统能扛多少」的基线；一旦缺页开始爬升、性能恶化，就有了可以告警的阈值。

```javascript
> db.adminCommand({"serverStatus": 1})["extra_info"]
{ "note" : "fields vary by platform", "page_faults" : 50 }
```

`"page_faults"` 是自启动以来 MongoDB **不得不访问磁盘的次数**。

##### I/O Wait（p451）

缺页与 **I/O wait**（CPU 空闲等待磁盘的时间）紧密相关。少量 I/O wait 是正常的 —— MongoDB 有时必须访问磁盘，虽然它尽量避免阻塞，但无法完全避免。

> [!info] 建议复习原书图表：第 451 页 - 图 22-4
> I/O wait **在 100% 附近徘徊** → 说明磁盘正在过载。判据：I/O wait 不在上升、也不接近 100%。

##### Calculating the Working Set（p451）

一般规律：内存中数据越多，MongoDB 越快。按**从快到慢**排列，应用可能处于五档：

| 档位 | 状态 |
|---|---|
| 1 | **整个数据集**在内存中 —— 很好但往往太贵或不可行；依赖极快响应时间的应用可能需要 |
| 2 | **working set** 在内存中 —— **最常见的选择** |
| 3 | **索引**在内存中 |
| 4 | **索引的 working set** 在内存中 |
| 5 | **没有任何有用的数据子集**在内存 —— 尽量避免，会很慢 |

> [!note] 什么是 working set
> working set = **应用真正使用的数据和索引**。可能等于全部，但通常存在一个覆盖 90% 请求的核心数据集（例如 `users` 集合 + 最近一个月的活动）。
> 它装得进 RAM 时 MongoDB 通常就很快：只有少数「不寻常」的请求需要访问磁盘。

**怎么估算大小**：跟踪常见操作，看应用读写多少。示例：

- 应用每周新增 2 GB 数据，其中 **800 MB 会被经常访问**
- 用户通常访问**一个月以内**的数据，更早的基本不用
- → working set ≈ 800 MB/周 × 4 周 = **3.2 GB**，再加索引的余量，**姑且算 5 GB**

> [!info] 建议复习原书图表：第 452 页 - 图 22-5 / 图 22-6
> 按「数据年龄」画访问分布，选一个**覆盖 90% 请求的 cutoff**（图 22-6 中的竖线），该时间窗内产生的数据（与索引）就是 working set。
> 这里以「时间」为维度，但你的应用可能存在更合理的其它访问模式（时间只是最常见的一种）。

##### Some Working Set Examples（p453）

| 场景 | 结果 |
|---|---|
| working set 40 GB，90% 请求命中它，10% 命中其它数据；**总数据 500 GB、RAM 50 GB** | working set 完全装得进 RAM。经过 **preheating（预热）**后，working set 再也不需要访问磁盘；剩下 10 GB 空间留给 460 GB 的低频数据 —— 访问非 working set 数据时几乎必然要读盘 |
| working set 40 GB，但**只有 35 GB RAM** | working set 装不下。它因访问频繁而更有可能留在 RAM 里，但迟早会有低频数据被 page in，把 working set（或其它低频数据）**逐出** → 磁盘与内存之间**持续 churn**，访问 working set 的性能变得不可预测 |

#### Tracking Performance（p453）

- MongoDB 的 CPU **可能是 I/O bound**（表现为 I/O wait 高）
- **WiredTiger 是多线程的**，能利用更多 CPU 核；相比老的 MMAP 引擎，CPU 各项指标使用率会更高
- 若 **user 或 system time 接近 100%**（或 100% × CPU 核数），**最常见原因是常用查询缺索引**
- 建议持续跟踪 CPU（尤其是**部署新版本应用之后**），确认所有查询表现正常

> [!info] 建议复习原书图表：第 454 页 - 图 22-7
> 该图是**健康**的：上线是 user、下线是 system，其它统计都接近 0%。缺页很少时，I/O wait 会被其它 CPU 活动淹没 —— 只有其它活动开始爬升时，才应怀疑是坏索引作祟。

**排队（queuing）**：请求在等待读或写所需的锁时被视为排队。

> [!info] 建议复习原书图表：第 454 页 - 图 22-8
> 读队列与写队列随时间变化。**最好是没有队列（图基本为空）**，但图中这种程度无需惊慌 —— 繁忙系统中，操作稍微等一下锁是常见的。

> [!note] WiredTiger 的 ticketing
> WiredTiger 提供**文档级并发**，允许多个写操作同时作用于同一集合。它用 **ticketing 系统**控制线程数量以避免饥饿：
> - 为读、写操作发票，**默认各 128 张**
> - 票发完后，新的读/写操作**开始排队**
> - 用 `serverStatus` 的 `wiredTiger.concurrentTransactions.read.available` 与 `wiredTiger.concurrentTransactions.write.available` 跟踪**可用票数是否降到 0**（降到 0 即表示对应操作正在排队）

> [!warning] 队列持续很长 = 扛不住了
> 队列长度应该很低。队列**又大又一直存在**，说明 mongod 无法跟上负载，应尽快给这台服务器减负。

#### Tracking Free Space（p455）

磁盘用量是最基础但也必须监控的指标 —— 别等到磁盘满了才想办法。跟踪剩余空间可以**预测当前磁盘还能撑多久**并提前规划。

空间不够时的六种手段：

1. **用了 [[分片]]** → 再加一个 shard
2. 有**未使用的索引** → 删掉；可用聚合的 **`$indexStats`** 针对具体集合找出它们
3. 没跑过 **compaction** → 在一个 secondary 上试跑看是否奏效；通常只在「删除了大量数据或索引且不会被补回」时才有用
4. **逐个**关闭副本集成员 → 把数据拷到更大的磁盘并挂载 → 重启该成员 → 处理下一个
5. **用更大硬盘的成员替换**：移除旧成员、加入新成员、等它追上，对集合中每个成员重复
6. 用了 **`directoryperdb`** 且某个库增长特别快 → 把它移到独立磁盘，再把该卷挂载为数据目录下的一个目录，其余数据不用动

> [!tip] 无论选哪种，都要提前规划
> 你需要时间做备份、逐个修改集合成员、来回拷贝数据 —— 提前规划才能把对应用的影响降到最低。

#### Monitoring Replication（p455）

两个必须跟踪的复制指标：**replication lag** 与 **oplog 长度**。

##### Replication Lag（p455）

**lag = primary 上最后一个 op 的时间 − secondary 上最后应用的 op 的时间**。

例：secondary 刚应用了 3:26:00 p.m. 的 op，primary 刚应用了 3:29:45 p.m. 的 op → **滞后 3 分 45 秒**。

- 期望 lag **尽可能接近 0**，通常是**毫秒级**

> [!info] 建议复习原书图表：第 456 页 - 图 22-9
> secondary 能跟上 primary 时，lag 图基本**一直是 0** —— 这就是你想看到的形态。

三类异常形态：

| 形态 | 含义与原因 |
|---|---|
| **lag 每秒增加一秒**（陡峭斜率，图 22-10） | **复制卡住**：secondary 因某种原因无法再应用任何操作。可能由网络问题、或集合**缺少 `"_id"` 索引**导致（复制正常工作要求每个集合都有 `_id` 索引） |
| **缓慢增长、无特征斜率** | 系统过载，secondary 逐渐落后；复制仍在进行，所以看不到「每秒一秒」的特征斜率 |
| **突然的尖刺**（图 22-11） | 出现在**极低负载**系统上的「**phantom lag（幻影滞后）**」：mongod 每几分钟才处理一次写，采样时刻刚好卡在 primary 写入前，看起来就像落后了几分钟。**提高写入速率后尖刺应消失** |

> [!warning] 集合缺 `_id` 索引时的处理（易错）
> 把该服务器**移出副本集** → 以 **standalone** 方式启动 → 建 `_id` 索引 → **必须建为 unique index**。
> 一旦创建，**`_id` 索引不能删除或修改**（除非 drop 整个集合）。

> [!info] 建议复习原书图表：第 457 页 - 图 22-10 / 图 22-11
> 图 22-10：复制卡住，2 月 10 日前开始恢复；**竖线是服务器重启**。
> 图 22-11：低写入系统的「幻影 lag」，尖刺由采样变化造成，并非真实滞后。

> [!important] primary 不会为 secondary 降速
> **primary 不会限制写来帮助 secondary 追上**，所以secondaries 在过载系统上落后很常见（尤其 MongoDB 倾向于**优先写而非读**，导致 primary 上的复制被饿死）。
> 缓解手段：
> 1. 用 write concern 的 **`"w"`** 在一定程度上强制 primary 节流
> 2. 把 secondary 承担的请求路由到其它成员，给它减负

##### Oplog 长度（p457）

- **每个可能成为 primary 的成员，[[oplog]] 都应该长于一天**
- **可能作为其它成员 sync source 的成员，oplog 应长于一次 initial sync 完成所需的时间**

> [!info] 建议复习原书图表：第 458 页 - 图 22-12 / 图 22-13
> 图 22-12 是标准形态：**1,111 小时 ≈ 一个多月的数据**，非常优秀。
> 图 22-13 是短 oplog + 波动流量的变体：6–11 小时的维护窗口，仍然健康，但**这个 oplog 太短了**，管理员应找机会把它加长。

> [!tip] oplog 尽量长
> 一般原则是：**oplog 长到你磁盘空间能承受的程度为止**。按它的使用方式，oplog 基本不占内存；而一个长 oplog 可能就是「痛苦的运维」与「轻松的运维」之间的差别。

> [!question] 第 22 章自测
> 1. Ops Manager 报告的三种内存分别是什么？WiredTiger 下哪种应为 0？
> 2. mapped memory 与 resident memory 的区别？virtual 通常约为 mapped 的几倍？
> 3. 为什么 MongoDB 拿到的是虚拟地址而不是物理地址？逐出后还能用同一地址访问吗？
> 4. 缺页多一定有问题吗？判断的真正标准是什么？
> 5. 怎么看 `page_faults`？它统计的是哪个时间范围？
> 6. I/O wait 到什么程度说明磁盘过载？
> 7. working set 的五档从快到慢是什么？最常见的是哪一档？
> 8. 估算示例：每周新增 2 GB、800 MB 常访问、用户只看一个月内 → working set 大约多少？
> 9. 40 GB working set 配 50 GB RAM / 500 GB 数据 vs 配 35 GB RAM，分别会怎样？
> 10. user/system time 接近 100% 最常见的原因是什么？
> 11. WiredTiger 的 read/write ticket 默认各多少？用哪两个 serverStatus 字段跟踪是否排队？
> 12. 磁盘快满时的六种应对手段？用哪个聚合操作符找未使用索引？
> 13. replication lag 怎么计算？「每秒增加一秒」的斜率说明什么？可能原因有哪些？
> 14. 什么是 phantom lag？怎么让它消失？
> 15. primary 会为 secondary 节流吗？两种缓解手段是什么？
> 16. oplog 长度的两条经验规则是什么？

---

### 第 23 章 Making Backups（p459）

> [!abstract] 本章主线
> 定期备份很重要：备份能防住绝大多数类型的故障，**几乎没有什么问题是「从一份干净的备份恢复」解决不了的**。
> 本章三条线：单服务器备份（含快照备份与恢复流程）→ 副本集备份的特殊考虑 → 分片集群的备份。
> 一句话：**备份只有在你确信能在紧急情况下用起来时才算数 —— 备份和恢复都要反复练到顺手为止。**

> [!tip] 本章覆盖点
> - 托管方案：Atlas 的 continuous backup / cloud provider snapshot，Cloud Manager 与 Ops Manager
> - 三种单服务器方法：filesystem snapshot、拷贝数据文件（`fsyncLock`）、`mongodump`
> - [[副本集]] 备份：从 secondary 做、必须捕获副本集状态、恢复后要**手工建 [[oplog]]**
> - [[分片]] 集群：先关 balancer、分片备份、单分片恢复的 chunk 丢失问题

> [!warning] 原文笔误标注
> 本章开头的要点列表第三条原文写作 **“Baking up a sharded cluster”**，应为 **“Backing up a sharded cluster”**（排版错误），此处按正确含义理解。

#### Backup Methods（p459）

| 方案 | 说明 |
|---|---|
| **MongoDB Atlas — continuous backups** | 对集群数据做**增量备份**，备份通常只比操作系统落后几秒钟。**大多数场景下的最佳选择** |
| **MongoDB Atlas — cloud provider snapshots** | 利用集群所在云服务商（AWS / Microsoft Azure / Google Cloud Platform）的快照功能，提供**本地化的备份存储** |
| **Cloud Manager** | MongoDB 的**托管**备份、监控与自动化服务 |
| **Ops Manager** | **本地部署（on-premise）**方案，功能与 Cloud Manager 类似 |

> [!note] 章节立场
> 对于**直接管理 MongoDB 集群**的个人与团队，本章其余部分给出几种可选策略。

#### Backing Up a Server（p460）

创建备份的方式很多，但无论哪种，**备份都会给系统带来压力：它通常要求把所有数据读进内存**。因此：

- 备份一般应在**副本集的 secondary** 上做（而不是 primary）
- standalone 服务器则应选择**业务低峰时段**

> [!note] 适用范围
> 本节技术适用于**任何 mongod**（standalone 或副本集成员），除非另有说明。

##### Filesystem Snapshot（p460）

用**系统级工具**创建存放 MongoDB 数据文件的设备副本。这类方法**完成快、可靠，但需要在 MongoDB 之外做额外的系统配置**。

> [!important] 版本差异：数据文件与 journal 是否必须同卷
> - **MongoDB 3.2 起**：使用 WiredTiger 的实例做 volume-level backup 时，**数据文件与 journal 文件可以位于不同卷**
> - **3.2 之前**：要求数据文件与 journal **必须在同一卷**
> - 但无论哪个版本，**为创建一致备份，数据库都必须被 lock、所有写都必须暂停**

快照原理：

- 在 live data 与一个特殊的 snapshot volume 之间创建指针，理论上等价于 **hard links**
- 工作数据偏离快照时，快照过程采用 **copy-on-write** 策略 → **快照只存储被修改过的数据**
- 快照完成后挂载镜像、拷出数据，得到的是**全量数据副本**

一致性要求：

| 要求 | 说明 |
|---|---|
| 快照发生时数据库必须 valid | 数据库已接受的所有写都必须**完整落盘**（写入 journal 或数据文件）；否则备份不会反映这些变更 |
| WiredTiger 的一致性点 | 数据文件反映**截至最后一个 checkpoint** 的一致状态，**checkpoint 每分钟发生一次** |
| 隔离建议 | 快照是整盘/整卷镜像 → 把 MongoDB 数据文件、journal（如适用）、配置**单独放在一个不含其它数据的逻辑磁盘**上；或用专用设备，避免备份时复制无关数据 |
| 异地保存 | **务必把数据从快照拷贝到其它系统**，以防站点级故障 |
| journaling 开启时 | 可以使用任何文件系统或 volume/block-level 快照工具 |

自建 Linux 基础设施时用 **LVM（Logical Volume Manager）**提供磁盘打包与快照能力（云/虚拟化环境中也可用 LVM）。LVM 初始设置顺序：

```
pvcreate   # 磁盘分区 → physical volumes
vgcreate   # 一个或多个 PV → volume group
lvcreate   # 基于 VG 创建 logical volumes
mkfs       # 在 LV 上建文件系统
mount      # 挂载后即可使用
```

##### Snapshot backup and restore procedure（p461）

> [!warning] 以下仅为流程指引
> 生产备份系统必须考虑大量应用特定需求与环境特有因素，请只把它当作 guideline。

**创建快照**（root 执行）：

```bash
# lvcreate --size 100M --snapshot --name mdb-snap01 /dev/vg0/mongodb
```

- 在卷组 `vg0` 中为 `mongodb` 卷创建名为 `mdb-snap01` 的 LVM 快照，位于 `/dev/vg0/mdb-snap01`
- `--size 100M` **不是磁盘上数据的总量**，而是 `/dev/vg0/mongodb` 当前状态与快照之间**差异量**的上限
- 命令返回时快照即已存在，可随时直接从快照恢复，或新建 LV 恢复到备用镜像

> [!warning] 快照不是好的备份存储格式
> 快照通常**依赖并驻留在与原磁盘镜像相同的存储基础设施上**。因此必须**归档这些快照并存放到别处**。

**归档（块级拷贝 + 压缩）**：

```bash
# umount /dev/vg0/mdb-snap01
# dd if=/dev/vg0/mdb-snap01 | gzip > mdb-snap01.gz
```

两步的作用：确保设备未挂载 → 用 `dd` 做整个快照镜像的**块级拷贝**并 gzip 压缩到当前目录。

> [!warning] `dd` 会在当前工作目录生成很大的 `.gz` 文件，务必在**有足够空闲空间**的文件系统上运行。

**从 `.gz` 恢复**：

```bash
# lvcreate --size 1G --name mdb-new vg0
# gzip -d -c mdb-snap01.gz | dd of=/dev/vg0/mdb-new
# mount /dev/vg0/mdb-new /srv/mongodb
```

三步：在 `/dev/vg0` 卷组创建名为 `mdb-new` 的新 LV（1G 可按需要改，名字也可换）→ 解压归档写入 `mdb-new` 磁盘镜像 → 挂载到 `/srv/mongodb`（挂载点按实际数据目录调整）。

> [!warning] 恢复出的快照带有 stale `mongod.lock`（易错）
> 如果不删掉，MongoDB 可能认为这个过期锁文件代表一次**不干净关闭**。
> - 开启 `storage.journal.enabled` **且没有**用 `db.fsyncLock()` → **不需要**删除
> - **用了 `db.fsyncLock()` → 必须删除**

**不经 `.gz` 直接恢复**：

```bash
# umount /dev/vg0/mdb-snap01
# lvcreate --size 1G --name mdb-new vg0
# dd if=/dev/vg0/mdb-snap01 of=/dev/vg0/mdb-new
# mount /dev/vg0/mdb-new /srv/mongodb
```

**跨系统（off-system）备份与恢复，结合 SSH**：

```bash
umount /dev/vg0/mdb-snap01
dd if=/dev/vg0/mdb-snap01 | ssh username@example.com gzip > /opt/backup/mdb-snap01.gz
lvcreate --size 1G --name mdb-new vg0
ssh username@example.com gzip -d -c /opt/backup/mdb-snap01.gz | dd of=/dev/vg0/mdb-new
mount /dev/vg0/mdb-new /srv/mongodb
```

**何时必须 `fsyncLock`**：

- mongod **未开启 journaling**，或
- **journal 文件位于独立卷**

→ 必须把所有写刷到磁盘并锁库，防止备份过程中有写入。副本集环境下应使用一个**不接收读请求的 secondary（hidden member）**：

```javascript
> db.fsyncLock();
// ... 执行上面描述的备份操作 ...
> db.fsyncUnlock();
```

##### Copying Data Files（p464）

另一种单服务器备份方式：直接拷贝数据目录里的全部内容。因为在没有文件系统支持的情况下**无法在同一瞬间拷贝所有文件**，所以必须阻止数据文件在拷贝期间变化 —— 用 `fsyncLock`：

```javascript
> db.fsyncLock()
```

- 该命令**锁住数据库禁止进一步写入**，然后把所有**脏数据 fsync 到磁盘**，确保数据目录中的文件是最新的、一致的、且不再变化
- 命令执行后，mongod 把所有进来的写**排队**，直到解锁才处理
- **注意：它停止的是所有数据库的写入，不只是当前连接的那个 db**

```bash
$ cp -R /data/db/* /mnt/external-drive/backup
```

> [!warning] 必须拷贝**每一个**文件和目录
> 漏掉任何文件或目录都可能让备份**不可用或损坏**。

拷完后解锁：

```javascript
> db.fsyncUnlock()
```

> [!warning] 认证 + `fsyncLock` 的坑（易错）
> 开启认证时，在 `fsyncLock()` 与 `fsyncUnlock()` 之间**不要关闭 shell**；一旦断开，你可能无法重新连接，只能重启 mongod。
> `fsyncLock` 的设置在**重启之间不会持久化** —— mongod 启动时总是处于未锁状态。

**替代方案**：直接关掉 mongod → 拷文件 → 再启动。关机本身就完成了「刷盘 + 防止新写入」。

**恢复**：确保 mongod 未运行、目标数据目录为空 → 拷回备份文件 → 启动 mongod：

```bash
$ cp -R /mnt/external-drive/backup/* /data/db/
$ mongod -f mongod.conf
```

> [!tip] 只备份单个数据库
> 虽然前面警告过不要做部分数据目录拷贝，但**使用 `--directoryperdb` 时可以**备份单个数据库：直接拷贝整个 `myDB` 目录即可。
> **局部数据目录拷贝只有在 `--directoryperdb` 下才可行。**
> 恢复时也必须从**干净关闭**开始；如果发生过崩溃或硬关机，**不要尝试只恢复单个数据库** —— 应替换整个目录并让 mongod 回放 journal。

> [!warning] 绝不要把 `fsyncLock` 与 `mongodump` 一起用
> 取决于数据库当时在做什么，`mongodump` 在数据库被锁住时**可能永久挂起**。

##### Using mongodump（p465）

`mongodump` 放在最后讲，是因为它有缺点：**更慢**（备份和恢复都慢），且在副本集下有一些问题（见后文）。但它的好处也很明确：**适合备份单个数据库、单个集合，甚至集合的子集**。

```bash
$ mongodump -p 31000
```

- 在当前目录生成 `dump/` 目录，按数据库、集合组织成目录与子目录
- 实际数据存在 **`.bson` 文件**中 —— 内容就是把集合里的每个文档以 BSON 形式**拼接**在一起
- 可用 MongoDB 自带的 **`bsondump`** 工具查看 `.bson` 文件

**甚至可以不需要服务器在跑** —— 用 `--dbpath` 直接指定数据目录：

```bash
$ mongodump --dbpath /data/db
```

> [!warning] mongod 正在运行时不要使用 `--dbpath`。

> [!important] 非瞬时备份的问题
> `mongodump` 不是瞬时备份：备份期间系统仍可能在写入。典型场景：用户 A 开始备份、mongodump 正在 dump 数据库 A 时，用户 B 把 A drop 了 —— 但 mongodump 已经 dump 过了，于是你得到一份**与源服务器状态不一致**的数据快照。

解决办法：以 `--replSet` 运行 mongod 时使用 **`--oplog`** 选项 —— 它会记录 dump 期间服务器上发生的所有操作，恢复时可以重放，从而得到源服务器的 **point-in-time 一致快照**。

> [!note] 从哪个成员 dump
> 传入副本集连接字符串（如 `"setName/seed1,seed2,seed3"`）时，mongodump 会**自动选择 primary**。想用 secondary 需指定 read preference，可通过 `--uri` 连接串、`uri` 的 `readPreferenceTags` 选项、或 `--readPreference` 命令行选项指定。

**恢复**：

```bash
$ mongorestore -p 31000 --oplogReplay dump/
```

- 如果 dump 时用了 `--oplog`，**必须**在 `mongorestore` 上加 `--oplogReplay` 才能得到 point-in-time 快照
- 若要在运行中的服务器上替换数据，可考虑 `--drop`（恢复前先删除集合）
- **尽量使用相同版本的 `mongodump` / `mongorestore`**（用 `--version` 查看），以避免兼容性问题

> [!warning] 4.2 起不能用它备份分片集群
> 从 MongoDB 4.2 开始，**不能**用 `mongodump` 或 `mongorestore` 作为分片集群的备份策略 —— 这两个工具**不维护跨分片 [[事务]] 的原子性保证**。

###### Moving collections and databases with mongodump and mongorestore（p467）

可以恢复到**与 dump 时完全不同的数据库和集合** —— 不同环境用不同库名（如 `dev` 与 `prod`）但集合名相同时很有用：

```bash
$ mongorestore --db newDb --collection someOtherColl dump/oldDB/oldColl.bson
```

配合 SSH 与 **archive** 特性，可以**完全不产生磁盘 I/O** 完成数据迁移，把以前的「备份到磁盘 → 拷贝文件到目标机 → 在目标机上 mongorestore」三步合并为一步：

```bash
$ ssh eoin@proxy.server.com mongodump --host source.server.com\ --archive \
        | ssh eoin@target.server.com mongorestore --archive
```

再加上 `--gzip` 压缩，进一步减少传输量：

```bash
$ ssh eoin@proxy.server.com mongodump --host source.server.com\ --archive \
        --gzip | ssh eoin@target.server.com mongorestore --archive --gzip
```

###### Administrative complications with unique indexes（p467）

如果任何集合上有 **`"_id"` 之外的 unique index**，应考虑改用其它备份方式，而不是 `mongodump`/`mongorestore`。

原因：唯一索引要求**数据在拷贝过程中不发生会违反唯一约束的变化**。保证这一点最安全的做法是选择一种能「**冻结**」数据的方法（即前面 filesystem snapshot 或 copy data files 两节所述）。

> [!note] 如果一定要用
> 可能需要在**从备份恢复时对数据进行预处理**。

#### Specific Considerations for Replica Sets（p468）

备份 [[副本集]] 时额外的核心考虑：除了数据，**还必须捕获副本集的状态**，才能得到部署的准确 point-in-time 快照。

- 一般应**从 secondary 备份**：不给 primary 加负载；且可以锁住 secondary 而不影响应用（前提是应用不向它发读请求）
- 前面三种方法都能用于副本集成员，但**推荐 filesystem snapshot 或 data file copy**，两者可直接套用在 secondary 上，无需改动

> [!important] mongodump 在开启复制时的两个硬性要求
> 1. 必须使用 **`--oplog`** 才能得到 point-in-time 快照，否则备份状态与集群其它成员都不匹配
> 2. 从 mongodump 备份恢复时，**还必须创建 [[oplog]]**，否则恢复出来的成员不知道自己同步到了哪里

**从 mongodump 备份恢复副本集成员的步骤**：

1. 以 **standalone** 方式、使用**空数据目录**启动目标成员
2. 在其上运行 `mongorestore`（如前一节所述）并加 **`--oplogReplay`** → 现在有完整数据，但还没有 oplog
3. 用 `createCollection` 创建 [[oplog]]（**size 单位为字节**，oplog 大小建议参见 p282 “Resizing the Oplog”）：

```javascript
> use local
> db.createCollection("oplog.rs", {"capped" : true, "size" : 10000000})
```

4. 填充 oplog —— 最简单的做法是把 dump 中的 `oplog.bson` 恢复到 `local.oplog.rs`：

```bash
$ mongorestore -d local -c oplog.rs dump/oplog.bson
```

> [!warning] 别搞混两个文件（易错）
> 这里恢复的**不是 oplog 本身的 dump**（即不是 `dump/local/oplog.rs.bson`），而是 **dump 期间发生的 oplog 操作**。
> 这次 `mongorestore` 完成后，即可把该服务器作为副本集成员重启。

#### Specific Considerations for Sharded Clusters（p468）

用本章方法备份 [[分片]] 集群时的核心限制：**只能在各个组件 active 时分片地备份**，而活跃的分片集群**不可能被「完美」备份** —— 你拿不到整个集群在某一时刻的快照。

不过这个限制通常被一个事实化解：**集群越大，你越不可能需要从备份恢复整个集群**。因此在分片集群上，我们把重点放在**分片备份**：**分别备份 config servers 和各个副本集**。

- 如果需要「整个集群恢复到某个时间点」的能力，或想要自动化方案 → 使用 **MongoDB Cloud Manager 或 Atlas 的备份功能**

> [!warning] 操作前必须关闭 balancer
> 在分片集群上执行**任何**备份或恢复操作之前，**先关闭 balancer** —— chunk 到处迁移时不可能得到一致的全局快照（开关 balancer 参见 p359 “Balancing Data”）。

##### Backing Up and Restoring an Entire Cluster（p469）

集群**很小或处于开发环境**时，可能确实想 dump / restore 整个集群：

- 做法：**关闭 balancer** → 通过 **mongos** 运行 `mongodump`。这会在运行 mongodump 的机器上创建所有 shard 的备份
- 恢复：`mongorestore` **连接到 mongos** 运行
- 替代做法：关闭 balancer 后，对每个 shard 和 config server 分别做文件系统 / 数据目录备份。但**不可避免地各份拷贝的时间点略有差异**；而且一旦重新开启 balancer 并发生迁移，你从某个 shard 备份的某些数据可能已经不在那里了

##### Backing Up and Restoring a Single Shard（p469）

大多数情况下**只需要恢复集群中的一个分片**，用前面任一单服务器方法从该分片的备份恢复即可。

> [!warning] 但有一个必须知道的问题
> 假设周一做了备份，周四磁盘烧毁、必须从备份恢复。这中间几天里**可能有新的 chunk 迁移到了这个分片** —— 周一的备份并不包含这些新 chunk。
> 理论上可以借助 config server 备份推断这些「消失的 chunk」周一在哪儿，但那**比直接恢复分片麻烦得多**。多数情况下，**恢复分片、并接受丢失那些 chunk 中的数据，是更可取的做法**。

可以**直连分片**（而不是经过 mongos）来从备份恢复。

> [!question] 第 23 章自测
> 1. Atlas 提供哪两种备份？大多数场景推荐哪种？为什么？
> 2. 备份对系统的压力来自哪里？为什么应在 secondary 上做？
> 3. WiredTiger 下做 volume-level 备份，3.2 前后对 journal 位置的要求有何不同？一致备份的必要条件是什么？
> 4. 快照的 copy-on-write 意味着什么？WiredTiger 数据文件反映哪个时间点的一致状态？checkpoint 多久一次？
> 5. `lvcreate --size 100M --snapshot` 里的 100M 指的是什么？
> 6. 为什么快照不能当最终备份存储？归档命令是什么？
> 7. 恢复出的快照里的 `mongod.lock` 什么时候必须删、什么时候不用删？
> 8. 什么情况下必须用 `db.fsyncLock()`？副本集里应该选哪种成员？
> 9. `fsyncLock` 锁的是单个库还是所有库？开启认证时有什么注意事项？
> 10. 只备份/恢复单个数据库的前提条件是什么？崩溃后还能这么做吗？
> 11. 为什么 `fsyncLock` 不能和 `mongodump` 一起用？
> 12. `mongodump` 的 `.bson` 文件是什么？用什么工具查看？mongod 运行时能加 `--dbpath` 吗？
> 13. `mongodump` 非瞬时备份会导致什么典型不一致？怎么解决？恢复时对应要加什么选项？
> 14. 从 4.2 起 `mongodump/mongorestore` 在分片集群上有什么禁令？原因是什么？
> 15. 用 archive + SSH 免磁盘 I/O 迁移的命令怎么写？加压缩呢？
> 16. 有非 `_id` 唯一索引时为什么不建议用 mongodump/mongorestore？
> 17. 备份副本集时，除了数据还必须捕获什么？为什么推荐从 secondary 做？
> 18. 用 mongodump 恢复副本集成员为什么要自建 [[oplog]]？命令是什么？`dump/oplog.bson` 与 `dump/local/oplog.rs.bson` 的区别？
> 19. 活跃的分片集群为什么无法「完美」备份？备份前必须先做什么？
> 20. 恢复单个分片时可能丢失什么数据？通常怎么处理？可以经过 mongos 恢复吗？

---

### 第 24 章 Deploying MongoDB（p471）

> [!abstract] 本章主线
> 本章给出把服务器送上生产的建议：硬件怎么选怎么配 → 虚拟化环境的坑 → 关键的内核与磁盘 I/O 设置 → 网络怎么连（谁需要连谁）。
> 一句话：**目标是在「数据安全」与「你能负担的最快访问」之间取最优解 —— 存储、内存、文件系统、NUMA、调度算法、时钟、OOM，每一层都会偷偷决定你的延迟。**

> [!tip] 本章覆盖点
> - 介质优先级 RAM > SSD > 机械盘；RAID 选型（**推荐 RAID10，禁用 RAID5**）
> - CPU 与 OS 选型；swap；文件系统（**Linux 只推荐 XFS**）
> - 虚拟化：overcommit、mystery memory、网络盘 I/O、ephemeral 盘
> - 系统设置：NUMA、readahead（**8–32**）、THP、磁盘调度算法、atime、ulimit
> - 网络连通性表（Table 24-1）
> - 运维杂项：时钟同步、OOM killer、周期任务

#### Designing the System（p471）

优化目标：**数据安全** + **你能负担的最快访问**。

##### Choosing a Storage Medium（p471）

按优先顺序，我们希望从以下介质存取数据：

1. **RAM**
2. **SSD**
3. **Spinning disk（机械盘）**

多数人预算有限或数据量太大 → 典型部署是**相对总数据量较小的 RAM + 大量机械盘空间**。这时关键是：**working set 必须小于 RAM**，且准备好在 working set 变大时 **scale out**。

> [!note] 数量级直觉（全书最值得记住的一组数字）
> - 从 RAM 读数据：**约 100 纳秒**
> - 从磁盘读数据：**约 10 毫秒**
>
> 把两个数同时放大 10,000,000 倍，就变得可感知了：**如果访问 RAM 要 1 秒，访问磁盘就要超过一天！**
> ```
> 100 nanoseconds × 10,000,000 = 1 second
> 10 milliseconds × 10,000,000 = 1.16 days
> ```
> 这很粗糙（你的磁盘可能快一点、RAM 可能慢一点），但**数量级差异不会变** → 结论：**尽可能少访问磁盘**。

##### Recommended RAID Configurations（p472）

RAID 是让你把多块盘当作一块盘用的硬件或软件，可用于可靠性、性能或两者。一组使用 RAID 的磁盘称为 **RAID array**（RAID 本身是 redundant array of inexpensive disks，所以这个说法略有冗余）。

| 级别 | 机制 | 评价 |
|---|---|---|
| **RAID0** | **Striping**，每块盘存一部分数据（类似 MongoDB 的 [[分片]]）；多块盘可同时写，提升写吞吐 | 性能好，但**一块盘故障就丢数据、无副本**；某些卷较慢时会导致读变慢 |
| **RAID1** | **Mirroring**，向阵列每个成员写入相同副本 | 可靠性好：坏一块盘仍有数据。**性能低于 RAID0** —— 单个慢盘会拖慢所有写 |
| **RAID5** | Striping + **额外校验数据**，可容忍一块盘故障并对用户隐藏 | **比其它所有级别都慢**（每次写入都要计算那份额外信息）；对 MongoDB 这类**大量小写**的典型负载尤其昂贵 |
| **RAID10** | **RAID0 + RAID1**：条带化提速 + 镜像保可靠 | **官方推荐** |

> [!warning] 不要用 RAID5：它非常、非常慢。
> 有人觉得副本集之上再叠 RAID1 是过度设计而选择 RAID0 —— 这是个人取舍：**你愿意用多少风险换多少性能？**
> RAID10 比 RAID0 安全，又能平滑 RAID1 可能出现的性能问题。

##### CPU（p473）

- 历史上 MongoDB 对 CPU 消耗很轻，但**用了 WiredTiger 之后不再如此**。WiredTiger 是**多线程**的，能利用更多 CPU 核 → 应在**内存**和 **CPU** 之间平衡投入
- 在**主频**与**核数**之间选择时：**选主频**。MongoDB 更擅长利用单个处理器上更多的时钟周期，而不是靠更多并行

##### Operating System（p473）

| 系统 | 评价 |
|---|---|
| **64 位 Linux** | MongoDB 跑得最好的系统，优先选；CentOS / Red Hat Enterprise Linux 最流行，Ubuntu 与 Amazon Linux 也常见 |
| **64 位 Windows** | 支持良好 |
| **其它 Unix 变体** | 支持不佳，用 Solaris 或 BSD 变体要谨慎（历史上这些构建问题很多）。MongoDB 已于 **2017 年 8 月正式停止支持 Solaris**（用户采用率低） |

> [!tip] 一定要用操作系统的**最新稳定版** —— 旧的有 bug 的包或内核有时会引发问题。

> [!note] 跨平台兼容性（很有用）
> MongoDB 在所有系统上使用**相同的 wire protocol**，且**数据文件布局完全相同** → 可以混合部署：比如 mongos 跑在 Windows 上、作为 shard 的 mongod 跑在 Linux 上；数据文件也可以在 Windows 与 Linux 之间互相拷贝，没有兼容问题。

##### Swap Space（p474）

应分配**少量 swap**，以防内存达到上限时内核杀掉 MongoDB。

- MongoDB **通常完全不用 swap**，但极端情况下 WiredTiger 可能会用一点 → 出现这种情况就该考虑**增加机器内存**或**审视 workload**
- MongoDB 使用的大部分内存是 **"slippery"** 的：系统一要空间，它就立刻被刷到磁盘并被其它内存替换 → **数据库数据不应被写到 swap**（它本来就会先被刷回磁盘）
- 但偶尔 MongoDB 会在**需要排序数据的操作**上使用 swap：**建索引**或**排序**。它尽量少用这类操作的内存，但同时执行很多这类操作时可能迫使 swapping
- 如果应用让 MongoDB 用上了 swap → 应**重新设计应用**或给这台服务器减负

##### Filesystem（p474）

- **Linux + WiredTiger：只推荐 XFS**。可以用 ext4，但要注意已知性能问题（**WiredTiger checkpoint 时可能 stall**）
- **Windows：NTFS 或 FAT 都可以**

> [!warning] 绝不要把直接挂载的 NFS 用作 MongoDB 存储
> 某些客户端版本：① 在 flush 上撒谎；② 随机重新挂载并 flush page cache；③ 不支持独占文件锁。
> 使用 NFS **可能导致 journal 损坏**，务必不惜代价避免。

#### Virtualization（p475）

虚拟化是获得廉价硬件、快速扩容的好办法，但有缺点 —— 尤其是**网络和磁盘 I/O 不可预测**。

##### Memory Overcommitting（p475）

Linux 内核的 **memory overcommit** 设置控制「进程向 OS 请求过多内存时会发生什么」。内核可能把**实际并不可用**的内存分配给进程（赌进程真正需要时会有）—— 这叫 overcommitting：**内核承诺了并不存在的内存**。这个内核设置与 MongoDB 配合得很差。

`vm.overcommit_memory` 的取值：

| 值 | 含义 |
|---|---|
| 0 | 内核**猜测**该 overcommit 多少 |
| 1 | 内存分配**总是成功** |
| 2 | 不提交超过「swap 空间 + overcommit ratio 的一部分」的虚拟地址空间 —— 复杂，但是**最佳选项** |

```bash
$ echo 2 > /proc/sys/vm/overcommit_memory
```

> [!note] 修改这个操作系统设置后**不需要重启 MongoDB**。

##### Mystery Memory（p475）

有时虚拟化层不能正确处理内存供给：你可能有台声称 **100 GB RAM** 的虚拟机，但**实际只能访问 60 GB**；反之也有人号称 20 GB 内存，却把整个 100 GB 数据集装进了 RAM。

> [!note] 运气不好的话基本无解
> 如果确认 OS 的 **readahead** 设置正确、虚拟机就是不肯用满它该有的内存，可能只能**换一个虚拟机**。

##### Handling Network Disk I/O Issues（p475）

虚拟化硬件最大的问题之一是**你通常在和其它租户共享一块磁盘**，这会放大前述的磁盘慢问题（所有人都在抢 I/O）→ 虚拟化磁盘性能**非常不可预测**：邻居不忙时一切正常，别人一开始猛打磁盘就突然慢到爬行。

另一个问题：这些存储**通常并不物理连接在 MongoDB 运行的机器上** → 即使磁盘独占，I/O 也比本地盘慢。此外还有一个不太可能但可能发生的场景：**MongoDB 服务器与它的数据之间失去网络连接**。

**Amazon EBS 是最广泛使用的网络块存储**，可挂到 EC2 实例上，让你立刻给机器任意大小的磁盘。

> [!tip] 用 EC2 时的配套建议
> - 若实例类型支持，启用 **AWS Enhanced Networking**
> - **禁用动态电压与频率调节（DVFS）**与 **CPU 节能模式**
> - **禁用超线程（hyperthreading）**

| EBS | 说明 |
|---|---|
| 优点 | **备份极其容易**：从 secondary 打快照 → 在另一个实例上挂载该 EBS 盘 → 启动 mongod |
| 缺点 | **性能可能波动** |

需要更可预测性能时的选择：

1. **自建服务器** —— 你知道没人在拖慢你（但对很多人不现实）
2. 在云上买**保证一定 IOPS** 的实例（参见 http://docs.mongodb.org 获取托管方案的最新建议）
3. 都不可行且需要的磁盘 I/O 超过过载 EBS 卷的承受力 → 有个 hack：**持续监控 MongoDB 使用的卷，一旦变慢立刻杀掉该实例，用一个不同的数据卷起新实例**

> [!warning] 这个「assassination script」要盯哪些指标
> - **I/O utilization 尖峰**（Cloud Manager/Atlas 上的 “IO wait”）
> - **page fault 率尖峰** —— 注意应用行为变化也会引起 working set 变化，**部署新版本应用之前要先禁用这个脚本**
> - **丢失的 TCP 包数量上升**（Amazon 在这方面尤其糟糕：性能一开始下降就到处丢 TCP 包）
> - **MongoDB 读写队列尖峰**（Cloud Manager/Atlas 上可见，或 `mongostat` 的 **qr/qw** 列）
>
> 若负载按天/周波动，脚本必须把这个考虑进去 —— 别让一个失控的 cron job 因为周一早高峰就把你所有实例都杀了。
> 这个 hack 依赖**你有最近的备份或数据集能较快同步**；每个实例几 TB 数据的话就别这么干。而且它只是「**可能**」有效：新卷也可能同样被别人打爆。

##### Using Non-Networked Disks（p477）

**Ephemeral drives** 是 VM 所在物理机上真实挂载的磁盘，没有网络存储的那些问题。本地盘仍可能被同机的其它用户打爆，但用大规格实例基本可以保证不会与太多人共享；即使小规格实例，只要其它租户不做大量 IOPS，ephemeral 盘通常也比网络盘表现更好。

> [!warning] 缺点就在名字里：ephemeral
> 如果 EC2 实例挂了，重启后**不保证落在同一台机器上** —— 那你的数据就没了。
> 使用原则：
> - 不要在 ephemeral 盘上存放任何**重要的、或未被复制的数据**
> - **不要把 journal 放在 ephemeral 盘上，也不要把数据库放在网络存储上**
> - 把 ephemeral 盘当作**一个慢速缓存**，而不是一块快速磁盘

#### Configuring System Settings（p477）

##### Turning Off NUMA（p477）

单 CPU 时代，所有 RAM 的访问时间基本相同；多处理器出现后，工程师发现「让每块内存离每个 CPU 一样远」（图 24-1）不如「**让每个 CPU 拥有一部分特别近、访问特别快的内存**」（图 24-2）高效 —— 这就是 **NUMA（nonuniform memory architecture）**。

> [!info] 建议复习原书图表：第 478 页 - 图 24-1 / 图 24-2
> 图 24-1：**UMA**，所有内存对每个 CPU 的访问代价相同。
> 图 24-2：**NUMA**，部分内存挂在某个 CPU 上，该 CPU 访问更快；CPU 仍可访问其它 CPU 的内存，但更贵。

**为什么 NUMA 对 MongoDB 特别糟**：

- 对多数应用 NUMA 很好（不同 CPU 跑不同程序、需要不同数据）
- 但数据库、尤其 MongoDB 的内存访问模式截然不同：**MongoDB 使用海量内存，且需要能访问「属于其它 CPU 的」内存**
- 默认 NUMA 设置下：CPU 偏爱使用挂在自己身上的内存，进程又倾向于固定在某个 CPU → **内存填充不均**（图 24-3：一个 CPU 用满 100% 本地内存，其它 CPU 只用了一小部分）
- 后果：CPU1 需要新数据、本地内存却满了，只能逐出本地数据腾地方 —— **尽管 CPU2 上还空着一大片内存**。MongoDB 于是只有它本应拥有的内存的一小部分，跑得比预期慢得多
- 关键取舍：**MongoDB 极度偏好「对更多数据的半高效访问」，而不是「对更少数据的极高效访问」**

> [!info] 建议复习原书图表：第 478 页 - 图 24-3
> NUMA 系统中的内存使用示例：某个 CPU 的本地内存被打满，其它 CPU 的内存大量闲置 —— 这正是 MongoDB 变慢的根源。

**怎么做**：在 NUMA 硬件上运行 MongoDB 服务器与客户端时，应配置 **memory interleave policy**，让主机表现得像非 NUMA 机器。

> [!note] MongoDB 会自检
> 部署在 Linux 和 Windows 上时，MongoDB **启动时会检查 NUMA 设置**；若 NUMA 配置可能降低性能，会**打印 warning**。

- **Windows**：必须通过该机器的 **BIOS** 启用 memory interleaving
- **Linux**：两步都要做才能完全禁用 NUMA 行为
  1. 在 sysctl 设置中关闭 zone reclaim：
     ```bash
     echo 0 | sudo tee /proc/sys/vm/zone_reclaim_mode
     sudo sysctl -w vm.zone_reclaim_mode=0
     ```
  2. 用 `numactl` 启动 mongod 实例（**包括 config servers、mongos 实例，以及任何客户端**）：
     ```bash
     numactl --interleave=all <path> <options>
     ```
     `<path>` 是要启动的程序路径，`<options>` 是传给程序的任意可选参数。没有 `numactl` 命令就按操作系统文档安装 `numactl` 包。

##### Setting Readahead（p479）

**Readahead** 是一种优化：操作系统读取比实际请求更多的数据。多数负载是顺序的（加载视频前 20 MB，大概马上就要接下来的几 MB）→ 系统多读一些存进内存备用。

- 对 WiredTiger 存储引擎：**无论存储介质类型（机械盘、SSD 等），readahead 都应设在 8 到 32 之间**
- 设更高有利于顺序 I/O；但由于 **MongoDB 的磁盘访问模式通常是随机的**，更高值收益有限，**甚至可能导致性能下降**
- 对多数负载，**8 到 32** 提供最优性能；除非测试表明更高值**可测量、可重复、可靠地**有益，否则不要超出该范围

##### Disabling Transparent Huge Pages (THP)（p480）

THP 造成的问题与高 readahead 类似。**除非**满足以下两条，否则不要启用：

1. **所有数据都装得进内存**，且
2. **从不打算让它增长到超出内存**

原因：MongoDB 需要 **page in 大量极小的内存块**，使用 THP 会导致**更多的磁盘 I/O**。

| 背景 | 说明 |
|---|---|
| 普通页 | 系统在磁盘与内存之间以**页**为单位搬数据，页一般几 KB（**x86 默认 4,096 字节**） |
| THP 的初衷 | 内存几十 GB 时，跟踪大量（相对极小的）页比跟踪少量大粒度页更慢 → THP 允许页大到 **256 MB**（IA-64 架构） |
| 数据装不进 RAM 时的后果 | 换入更大的块只会**迅速填满内存**（然后又要换出）；而且 **flush 变更到磁盘更慢** —— 磁盘必须写几 MB 的脏数据，而不是几 KB |

> [!note] 一个反直觉点
> THP **本来是为数据库开发的**，所以有经验的 DBA 可能会感到意外。但 **MongoDB 的顺序磁盘访问远少于关系型数据库**。

> [!warning] Windows 上叫 **Large Pages**（不是 Huge Pages）
> 某些 Windows 版本默认启用、某些不启用 → **检查并确保它是关闭的**。

##### Choosing a Disk Scheduling Algorithm（p480）

磁盘控制器按调度算法决定处理请求的顺序。有时换算法能提升磁盘性能，对另一些硬件和负载则没差别 —— **最好的办法是在你自己的负载上实测**。

| 场景 | 推荐算法 |
|---|---|
| 通用 | **Deadline** 与 **CFQ（completely fair queueing）** 通常都是好选择 |
| **虚拟化环境** | **noop** —— 尽快把操作透传给底层磁盘控制器，让真实控制器做重排 |
| **SSD** | **noop** —— SSD 没有机械盘的 locality 问题 |
| **带缓存的 RAID 控制器** | **noop** —— 缓存行为类似 SSD，会高效地把写传播到磁盘 |
| **非虚拟化的物理服务器** | **deadline** —— 限制单请求最大延迟，并保持适合磁盘密集型数据库应用的合理吞吐 |

通过 boot 配置中的 `--elevator` 选项修改算法。

> [!note] 为什么叫 "elevator"
> 因为调度器的行为像电梯：从不同楼层（进程/时刻）接上人（I/O 请求），再以某种可论证为最优的方式把他们送到目的地。
> 通常所有算法都工作得不错，你可能看不出明显区别。

##### Disabling Access Time Tracking（p481）

系统默认会跟踪文件的最后访问时间。由于 MongoDB 的数据文件访问极其频繁，**禁用这个跟踪可以获得性能提升**。

Linux：在 `/etc/fstab` 中把 `atime` 改为 `noatime`：

```
/dev/sda7 /data xfsf rw,noatime 1  2
```

> [!warning] 必须**重新挂载设备**改动才会生效。

> [!note] 两点补充
> - `atime` 在**较老的内核**（如 ext3）上问题更大；较新的内核默认使用 `relatime`，更新不那么激进
> - 注意设置 `noatime` 会影响该分区上的其它程序（如 mutt 或备份工具）

Windows：设置 `disablelastaccess`，**必须重启**才生效（可能影响 remote storage service）：

```
C:\> fsutil behavior set disablelastaccess 1
```

##### Modifying Limits（p482）

MongoDB 容易撞破两个限制：**进程可派生的线程数** 与 **进程可打开的文件描述符数**。两者一般都应设为 **unlimited**。

**线程数**：MongoDB 每接受一个连接就派生一个线程处理该连接上的全部活动 → **3,000 个连接 = 3,000 个线程**（再加几个非客户端任务线程）。

应用服务器通常会随流量动态派生子进程，务必确保这些子进程数量不会把 MongoDB 的限制打满：

```
20 台应用服务器 × 每台 100 个子进程 × 每进程 10 个连 MongoDB 的线程 = 20,000 个连接（峰值）
```

MongoDB 派生数万个线程不会开心；**一旦每进程线程数耗尽，它会直接开始拒绝新连接**。

**文件描述符**：每个进出的连接都占用一个 fd → 上面那场连接风暴会创建 20,000 个打开的文件句柄。**mongos 尤其**会创建到许多 shard 的连接：客户端连到 mongos 发请求时，mongos 会打开到**所有必要 shard** 的连接。

```
100 个 shard 的集群 × 100 个到 mongos 的入站连接 = 10,000 个到 shard 的连接
```

> [!note] 这是一个极端例子（假设每个连接都发非定向查询，那本身就是糟糕的设计），但足以说明连接数会怎样爆炸。

应对：

- 很多人**故意用 `maxConns` 选项给 mongos 限定入站连接数** —— 这是约束客户端行为良好的好办法
- 提高文件描述符上限：默认（一般 **1,024**）**实在太低** → 设为 unlimited，或保守一点设 **20,000**；**hard limit 与 soft limit 都要改**（hard limit 由内核强制、只有管理员能改；soft limit 用户可自行配置）

> [!warning] Cloud Manager 会告警
> 若最大连接数仍停在 1,024，Cloud Manager 会在主机列表中把该主机显示为**黄色**；如果低限制是触发告警的原因，**Last Ping** 标签页会显示类似图 24-4 的消息。

> [!info] 建议复习原书图表：第 483 页 - 图 24-4
> Cloud Manager 的 **low ulimit (file descriptors) 警告**。即使是非分片部署、应用只用很少连接，也建议把 hard/soft 限制提到至少 **4,096** —— 既消除告警，也留出余量。

#### Configuring Your Network（p483）

本节说明哪些服务器应当能连通哪些服务器。出于网络安全（与常识）考虑，你通常会想限制 MongoDB 服务器的连通性。

> [!note] 容错 vs 设计
> 多服务器 MongoDB 部署**应该能**处理网络分区或中断，但这**不推荐作为常规的部署策略**。

| 部署形态 | 连通性要求 |
|---|---|
| **Standalone** | 客户端必须能连到该 mongod |
| **[[副本集]]** | 成员之间**必须能互相连接**；客户端必须能连所有**非 hidden、非 arbiter** 的成员；取决于网络配置，成员也可能尝试连自己 → **应允许 mongod 创建到自身的连接** |
| **[[分片]]** | 见下方三点与 Table 24-1 |

分片的四个组件：**mongos servers、shards、config servers、clients**。连通性可归纳为三点：

1. 客户端必须能连到 **mongos**
2. **mongos** 必须能连到 **shards** 和 **config servers**
3. **shard** 必须能连到**其它 shards** 和 **config servers**

**Table 24-1. Sharding connectivity**

> [!note] 读表说明
> 下表中**行 = 连接目标（to）**，**列 = 连接发起方（from）** —— 这样读才与正文的三点要求及「config server 不主动连接任何人」一致。

| to ↓ / from → | mongos | Shard | Config server | Client |
|---|---|---|---|---|
| **mongos** | Not required | Not required | Not required | **Required** |
| **Shard** | **Required** | **Required** | Not required | Not recommended |
| **Config server** | **Required** | **Required** | Not required | Not recommended |
| **Client** | Not required | Not required | Not required | Not MongoDB-related |

三种取值的含义：

| 取值 | 含义 |
|---|---|
| **Required** | 这两个组件之间的连通性是分片按设计工作所**必需**的。若因网络问题丢失这些连接，MongoDB 会**尝试优雅降级**，但你不该故意这么配 |
| **Not required** | 这两个元素在指定方向上**从不通信**，因此不需要连通性 |
| **Not recommended** | 这两个元素**本不该通信**，但用户错误下可能发生。例：客户端只应连 mongos 而不是 shard，以免**无意中直接向 shard 发请求**；同理客户端不应能直接访问 config server，以防**误改 config 数据** |

> [!important] 三条容易记错的事实
> 1. **mongos 进程和 shard 都会与 config server 通信，但 config server 不与任何人建立连接 —— 甚至彼此之间也不**
> 2. **shard 之间在 migrate 期间必须互相通信**：shard 直接建立连接传输数据
> 3. 组成 shard 的**副本集成员应能连接自己**

#### System Housekeeping（p484）

##### Synchronizing Clocks（p484）

- 一般最安全的做法是让各系统时钟**彼此相差在 1 秒以内**
- [[副本集]] 应能处理几乎任何 clock skew；[[分片]] 能容忍一定 skew（**超过几分钟日志里就开始出现 warning**），但仍应尽量减小
- 时钟同步还有个实际好处：**从日志推断发生了什么更容易**
- 工具：Windows 用 **w32tm**，Linux 用 **ntp daemon**

##### The OOM Killer（p485）

极偶尔地，MongoDB 分配的内存会让它被 **out-of-memory (OOM) killer** 盯上 —— 这尤其容易发生在**建索引**期间，因为那是 MongoDB 的 resident memory 唯一会对系统造成压力的少数场景之一。

**排查方法**：如果 MongoDB 进程突然死亡，而日志里**没有任何错误或退出信息**，去查 `/var/log/messages`（或你的内核记录这类信息的位置）：

```
kernel: Killed process 2771 (mongod)
kernel: init invoked oom-killer: gfp_mask=0x201d2, order=0, oomkilladj=0
```

| 情况 | 处理 |
|---|---|
| 当时**开了 journaling** | 直接**重启 mongod** 即可 |
| 当时**没开 journaling** | **从备份恢复**，或从副本重新同步数据 |
| 被杀的是 **mongos** | 直接重启即可 |

> [!tip] 配置适量 swap 可防止 OOM killer「大开杀戒」
> 在**没有 swap 空间**且内存开始吃紧时，OOM killer 特别容易发作。如前所述，MongoDB 本不该用到 swap，但**有 swap 会让 OOM killer 满意**。

##### Turn Off Periodic Tasks（p485）

检查是否存在会周期性活过来抢资源的 **cron job、杀毒扫描器、或守护进程**。我们见过的一个元凶是**包管理器的自动更新**：这些程序会突然活过来、吃掉大量 RAM 和 CPU、然后消失 —— **这不是你想要跑在生产服务器上的东西**。

> [!question] 第 24 章自测
> 1. 存储介质的优先顺序？RAM 与磁盘访问延迟的数量级对比是什么？
> 2. RAID0 / RAID1 / RAID5 / RAID10 各自的机制与评价？推荐哪个、禁用哪个？
> 3. 主频与核数之间选哪个？为什么？
> 4. MongoDB 最佳 OS？Solaris 现状？跨平台数据文件能互相拷贝吗？
> 5. 为什么要配少量 swap？什么操作偶尔会用上 swap？
> 6. Linux + WiredTiger 推荐哪个文件系统？用 ext4 有什么已知问题？能不能用 NFS？
> 7. `vm.overcommit_memory` 三个取值？推荐哪个、怎么设置？改完要重启 MongoDB 吗？
> 8. 什么是 mystery memory？
> 9. 用 EC2 时应启用/禁用哪些东西？EBS 的优缺点？
> 10. EBS 变慢就换卷的 hack 要监控哪四个指标？部署新版本应用时要注意什么？
> 11. ephemeral 盘的优缺点？journal 能不能放上面？
> 12. NUMA 为什么对 MongoDB 特别糟？Linux 上彻底禁用 NUMA 需要哪两步？
> 13. WiredTiger 的 readahead 应设多少？为什么不能设更高？
> 14. 什么条件下才能用 THP？Windows 上叫什么？
> 15. noop 适合哪三种场景？物理非虚拟化服务器用什么？通过什么选项修改？
> 16. 禁用 atime：Linux 与 Windows 分别怎么做？生效条件？
> 17. 哪两个限制该设为 unlimited？hard 与 soft limit 的区别？建议最低值？
> 18. 分片集群的三条连通性要求？config server 会主动连接谁？shard 之间何时必须通信？
> 19. Table 24-1 中三种取值分别是什么意思？客户端为什么不该直连 shard / config server？
> 20. 时钟偏差应控制在多少？OOM 杀掉 mongod 后，开/没开 journaling 分别怎么处理？

---

### Appendix A: Installing MongoDB（p487）

> [!abstract] 附录 A 主线
> MongoDB 二进制可用于 Linux、macOS、Windows 和 Solaris —— 大多数平台上从 MongoDB Download Center 下载归档、解压、直接跑二进制即可。
> 服务器只需要两样东西：**一个能写数据库文件的目录** + **一个能监听连接的端口**。
> 所谓「安装 MongoDB」，一般指设置 **mongod**（核心数据库服务器）；它既能作 standalone 也能作 [[副本集]] 成员，多数时候你用的就是它。

#### Choosing a Version（p487）

**版本号规则很简单：偶数点版本为稳定版，奇数点版本为开发版。**

- `4.2` 开头（4.2.0、4.2.1、4.2.8）→ **stable release**
- `4.3` 开头（4.3.0、4.3.2、4.3.12）→ **development release**

以 4.2 / 4.3 为例，版本时间线的 8 个步骤：

| 步 | 发生了什么 |
|---|---|
| 1 | **4.2.0 发布** —— major release，有很长的 changelog |
| 2 | 开发者开始做 4.4（下一个主要稳定版）的里程碑后，发布 **4.3.0** —— 新的开发分支，与 4.2.0 相当相似，可能多一两个功能，也可能多几个 bug |
| 3 | 继续加功能，发布 4.3.1、4.3.2…… —— **这些版本不应在生产使用** |
| 4 | 少量 bug 修复可能 **backport** 到 4.2 分支 → 发布 4.2.1、4.2.2…… 开发者对 backport 很保守：**稳定版基本只合 bug 修复，几乎不加新功能** |
| 5 | 4.4.0 的所有主要里程碑达成后，**4.3.7**（或当时最新的开发版）转为 **4.4.0-rc0** |
| 6 | 大量测试 4.4.0-rc0 后通常还有几个小 bug → 修复后发布 **4.4.0-rc1** |
| 7 | 重复第 6 步直到没有新 bug → **4.4.0-rc2**（或最终版本）改名为 **4.4.0** |
| 8 | 从第 1 步重新开始，**所有版本号 +0.2** |

> [!tip] 怎么看生产版还有多远
> 在 MongoDB bug tracker 上浏览 **core server roadmap**。

**该怎么选**：

- **生产环境 → 用稳定版**。如果打算在生产用开发版，先到邮件列表或 IRC 问问开发者的意见
- **刚起步的项目**用开发版可能是更好的选择 —— 等你上生产时，大概已经有包含你所用特性的稳定版了（MongoDB 试图保持**每 12 个月一个稳定版**的周期）
- 但要权衡另一面：你**可能踩到服务器 bug**，这对新用户来说很打击信心

#### Windows Install（p488）

1. 从 MongoDB Download Center 下载 Windows **`.msi`**（版本按上一节的建议选）
2. 双击 `.msi` 图标启动安装程序
3. 准备数据目录：默认 MongoDB 尝试使用当前驱动器的 **`\data\db`**（例如 Windows 上在 C: 运行 mongod，会用 `C:\Program Files\MongoDB\Server\&<VERSION>\data`），**安装程序会自动创建它**。若选择其它目录，启动时必须用 `--dbpath` 指定
4. 打开 `cmd.exe`，进入解压 MongoDB 二进制的目录，运行：

```
$ C:\Program Files\MongoDB\Server\&<VERSION>\bin\mongod.exe
```

若数据目录不是 `C:\Program Files\MongoDB\Server\&<VERSION>\data`，要显式指定：

```
$ C:\Program Files\MongoDB\Server\&<VERSION>\bin\mongod.exe \
        --dbpath C:\Documents and Settings\Username\My Documents\db
```

> [!note] 更多常见选项见第 21 章，或运行 `mongod.exe --help` 查看全部选项。

##### Installing as a Service（p489）

MongoDB 也能在 Windows 上装成服务：使用**完整路径**、**转义空格**、并加 `--install` 选项：

```
$ C:\Program Files\MongoDB\Server\4.2.0\bin\mongod.exe \
          --dbpath "\"C:\Documents and Settings\Username\My Documents\db\"" \
          --install
```

之后即可从**控制面板**启动与停止。

#### POSIX (Linux and Mac OS X) Install（p489）

1. 按 “Choosing a Version” 选好版本，到 MongoDB Download Center 选择对应 OS 的版本

> [!warning] macOS Catalina 10.15+
> 应使用 **`/System/Volumes/Data/db`** 而不是 `/data/db`。该版本把根文件夹改为**只读且重启会重置**，这会导致你的 MongoDB 数据目录丢失。

2. 创建目录并设置权限：

```bash
$ mkdir -p /data/db
$ chown -R $USER:$USER /data/db
```

- `mkdir -p` 创建该目录及其所有父目录（若 `/data` 不存在，会先建 `/data` 再建 `/data/db`）
- `chown` 改变 `/data/db` 的所有权，使你的用户可以写入
- 当然，你也可以**在家目录下建一个目录**并在启动数据库时指定它，彻底避开权限问题

3. 解压下载的 `.tar.gz`：

```bash
$ tar zxf mongodb-linux-x86_64-enterprise-rhel62-4.2.0.tgz
$ cd mongodb-linux-x86_64-enterprise-rhel62-4.2.0
```

4. 启动数据库：

```bash
$ bin/mongod
$ bin/mongod --dbpath ~/db      # 使用其它数据目录
```

#### Installing from a Package Manager（p490）

- **官方包**：Red Hat、Debian、Ubuntu
- **非官方包**：其它许多系统也有（用非官方版本时要确保它安装的是**相对较新**的版本）

macOS 上有 Homebrew 与 MacPorts 的非官方包。使用 MongoDB Homebrew tap：

```bash
$ brew tap mongodb/brew
$ brew install mongodb-community     # 最新生产版 Community Server，含所有命令行工具
```

> [!warning] MacPorts 版本请慎重
> 编译 Boost 库（MongoDB 的前置依赖）要花**几个小时** —— 建议晚上开始下载然后放着让它跑。

> [!tip] 无论用哪个包管理器
> **在你出问题需要找日志之前**，就先搞清楚它把 MongoDB 的日志文件放在哪里，并确认它们被正确保存。

---

### Appendix B: MongoDB Internals（p491）

> [!abstract] 附录 B 主线
> 理解 MongoDB 内部机制并不是用好它的前提，但对想做工具、想贡献代码、或只是想搞清楚底层在发生什么的人很有价值。
> 源码地址：https://github.com/mongodb/mongo
> 本附录覆盖：**BSON → Wire Protocol → Data Files → Namespaces → WiredTiger Storage Engine**。

#### BSON（p491）

MongoDB 中的文档是一个**抽象概念** —— 具体表示随所用驱动/语言而不同。但由于文档在 MongoDB 中被大量用于通信，需要一种**所有驱动、工具、进程共享**的文档表示，这就是 **Binary JSON（BSON）**（没人知道那个 J 去哪了）。

- BSON 是一种**轻量级二进制格式**，能把任何 MongoDB 文档表示为一串字节
- 数据库理解 BSON，**文档以 BSON 格式保存到磁盘**
- 驱动拿到要插入/用作查询的文档时，会先把它**编码为 BSON** 再发给服务器；服务器返回给客户端的文档同样是 BSON 字符串，由驱动**解码**为其原生文档表示后再返回

**BSON 格式的三个主要目标**：

| 目标 | 说明 |
|---|---|
| **Efficiency** | 高效表示数据、不浪费额外空间。**最坏情况下** BSON 比 JSON 略低效；**最好情况下**（如存二进制数据或大数值）高效得多 |
| **Traversability** | 某些情况下**牺牲空间效率换取易遍历性**。例：字符串值**带长度前缀**，而不是依赖终止符标识字符串结束 —— MongoDB 服务器需要 **introspect** 文档时非常有用 |
| **Performance** | 编解码要快。使用 **C 风格的类型表示**，在大多数编程语言中都处理得很快 |

> [!note] 精确规范见 http://www.bsonspec.org

#### Wire Protocol（p492）

驱动通过**轻量级的 TCP/IP wire protocol** 访问 MongoDB 服务器。该协议在 MongoDB 文档站点上有说明，基本上就是 **BSON 数据外面包一层薄壳**。

例如一条 **insert 消息**由三部分组成：

1. **20 字节的头部数据**（其中包含一个告诉服务器执行 insert 的**代码**，以及**消息长度**）
2. 要插入的**集合名**
3. 一组要插入的 **BSON 文档**

#### Data Files（p492）

在数据目录（默认 `/data/db/`）内部，**每个集合和每个索引各自存储为一个独立文件**。

> [!note] 文件名不对应集合/索引名
> 但可以用 mongo shell 的 stats 找出对应关系 —— `"wiredTiger.uri"` 字段包含要在数据目录中查找的文件名。

对 `sample_mflix` 数据库的 `movies` 集合执行 stats，得到 `collection-14--2146526997547809066`：

```javascript
>db.movies.stats()
{
    "ns" : "sample_mflix.movies",
    "size" : 65782298,
    "count" : 45993,
    "avgObjSize" : 1430,
    "storageSize" : 45445120,
    "capped" : false,
    "wiredTiger" : {
        "metadata" : {
            "formatVersion" : 1
        },
        "creationString" : "access_pattern_hint=none,allocation_size=4KB,\
    app_metadata=(formatVersion=1),assert=(commit_timestamp=none,\
    read_timestamp=none),block_allocation=best,\
    block_compressor=snappy,cache_resident=false,checksum=on,\
    ...
    split_pct=90,type=file,value_format=u",
        "type" : "file",
        "uri" : "statistics:table:collection-14--2146526997547809066",
    ...
}
```

然后在数据目录中验证该文件：

```bash
ls -alh collection-14--2146526997547809066.wt
-rw-------  1 braz  staff  43M 28 Sep 23:33 collection-14--2146526997547809066.wt
```

也可以用 [[聚合框架]] 找出集合中每个索引的 URI：

```javascript
db.movies.aggregate([{
      $collStats:{storageStats:{}}}]).next().storageStats.indexDetails
{
    "_id_" : {
        "metadata" : {
            "formatVersion" : 8,
            "infoObj" : "{ \"v\" : 2, \"key\" : { \"_id\" : 1 },\
             \"name\" : \"_id_\", \"ns\" : \"sample_mflix.movies\" }"
        },
        ...
        "uri" : "statistics:table:index-17--2146526997547809066",
    ...
    },
    "$**_text" : {
    ...
      "uri" : "statistics:table:index-29--2146526997547809066",
    ...
    },
    "genres_1_imdb.rating_1_metacritic_1" : {
    ...
      "uri" : "statistics:table:index-30--2146526997547809066",
    ...
    }
}
```

> [!note] 几个值得记住的细节
> - WiredTiger 把**每个集合或索引存在单个可任意增大的文件中**，影响其最大潜在大小的**唯一限制是文件系统大小限制**
> - **更新文档时，WiredTiger 会写入整份文档的一个新副本**；磁盘上的旧副本被**标记可复用**，通常会在**下一个 checkpoint** 被覆盖 —— 这是在 WiredTiger 文件**内部**回收空间
> - 可以运行 **`compact` 命令**把文件内的数据移到开头、末端留出空空间
> - WiredTiger **定期通过 truncate 文件移除多余空空间**；compact 过程结束后，多余空间**归还文件系统**

#### Namespaces（p494）

每个数据库被组织为 **namespaces**，namespaces 再映射到 WiredTiger 文件。这一层抽象把**存储引擎的内部细节**与 **MongoDB 查询层**分离开来。

#### WiredTiger Storage Engine（p494）

WiredTiger 是 MongoDB 的**默认存储引擎**。服务器启动时打开数据文件，并开始 **checkpointing** 与 **journaling** 进程；它与操作系统协同工作 —— **OS 负责 page in/out 以及把数据 flush 到磁盘**。

该存储引擎的几个重要属性：

| 属性 | 说明 |
|---|---|
| **Compression（压缩）** | 集合和索引**默认开启压缩**。默认算法是 Google 的 **snappy**；其它选项包括 Facebook 的 **Zstandard (zstd)** 与 **zlib**，也可以完全不压缩。**以额外的 CPU 开销换取最小的存储占用** |
| **Document-level concurrency（文档级并发）** | 允许多个客户端**同时**更新同一集合中的不同文档。WiredTiger 使用 **MVCC（MultiVersion Concurrency Control）**隔离读写操作，确保客户端在操作开始时看到**一致的 point-in-time 视图** |
| **Checkpointing** | 创建一致的 point-in-time 数据快照，**每 60 秒**发生一次。包括把快照中的**所有数据写盘**并**更新相关元数据** |
| **Journaling + checkpointing** | 确保**不存在任何「mongod 进程失败就会丢数据」的时间点**。WiredTiger 使用 **write-ahead log（journal）**，在修改被应用之前先存储它们 |

> [!question] 附录 A / B 自测
> 1. 奇数点版本与偶数点版本分别是什么性质？举 4.2 / 4.3 的例子。
> 2. 稳定版会合入新功能吗？4.3.7 之后会变成什么？生产环境该用哪种版本？
> 3. Windows 上默认数据目录是什么？装成服务的命令怎么写（注意空格转义）？
> 4. macOS Catalina 10.15+ 为什么不能用 `/data/db`？应改用哪个路径？
> 5. POSIX 下创建数据目录的两条命令分别做什么？
> 6. Homebrew 安装 MongoDB 的两条命令？MacPorts 的坑是什么？
> 7. BSON 的三个设计目标分别是什么？字符串为什么用长度前缀？
> 8. 一条 insert 消息由哪三部分组成？头部多少字节？
> 9. 怎么从 stats 或聚合结果里找到集合/索引对应的实际文件名？
> 10. WiredTiger 更新文档时是原地改还是写新副本？旧副本什么时候被覆盖？`compact` 做什么？
> 11. WiredTiger 四种压缩选项？默认是哪个？
> 12. MVCC 保证了什么？checkpoint 多久一次？journal 的作用是什么？
> 13. Namespace 这一层抽象解决了什么问题？

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. **文档模型**：MongoDB 与关系库在数据模型上的根本差异是什么？嵌套文档、数组、动态 schema 各自带来哪些设计取舍？`_id`、`ObjectId` 的结构与保留字符有哪些？
> 2. **CRUD**：`insert` / `save` / `update` 的区别？`$set`、`$inc`、`$push`、`$addToSet`、`$pull`、位置操作符 `$`、`$[]`、`$[<identifier>]` 分别用在什么场景？`upsert` 的并发语义？
> 3. **查询**：`$in` / `$nin` / `$all` / `$slice` / `$elemMatch` 的区别？数组查询与「多键索引」的相互作用？`$where` 为什么慢、什么时候禁用？游标与 `hasNext` 的批量返回机制？
> 4. **[[索引]]**：单字段 / 复合 / 多键 / 唯一 / 稀疏 / 部分 / TTL / 文本 / 2d / 2dsphere / hashed 各解决什么问题？**ESR 规则**（Equality–Sort–Range）怎么用？`$indexStats` 怎么找没用的索引？
> 5. **`explain`**：`queryPlanner` / `executionStats` / `allPlansExecution` 三档分别给什么？`nReturned`、`totalKeysExamined`、`totalDocsExamined` 的理想关系是什么？怎么识别 `COLLSCAN` 与 `SORT` 阶段的内存排序？
> 6. **[[聚合框架]]**：`$match` / `$project` / `$group` / `$unwind` / `$sort` / `$lookup` / `$facet` 各自位置与代价？管道里 `$match` 为什么要尽量前置？`$unwind` 的 `preserveNullAndEmptyArrays`？写回集合用 `$out` / `$merge`？
> 7. **[[事务]] 与一致性**：多文档事务的隔离级别与 snapshot？事务的运行时长与 oplog 大小限制？`readConcern` / `writeConcern` 在事务级别怎么用？
> 8. **Schema 设计**：范式化 vs 反范式化？基数（cardinality）怎么决定引用还是内嵌？「Wil Wheaton 效应」指什么？bucket / attribute / approximation 等模式各自适用？
> 9. **[[副本集]]**：成员角色（primary / secondary / arbiter / hidden / delayed / priority 0 / 0 票）？成员上限 50、投票成员上限 7 是为什么？`rs.initiate` / `rs.add` / `rs.remove` / `rs.reconfig` / `rs.stepDown` / `rs.freeze` 各自作用？
> 10. **[[oplog]]**：为什么是 capped collection、在 `local` 库？幂等性怎么保证？multi-update / remove 为什么会「炸开」成多条？oplog 条目 `ts/h/v/op/ns/o2/o` 各字段含义？怎么在线调整大小？
> 11. **同步**：initial sync 六步？sync source 选择的规则（ping 时间、不能从 0 票 / delayed / hidden 同步）？`replSetSyncFrom` 与 `chainingAllowed`？
> 12. **心跳与状态机**：心跳间隔？STARTUP / STARTUP2 / RECOVERING / ARBITER / DOWN / UNKNOWN / REMOVED / ROLLBACK / PRIMARY / SECONDARY 各代表什么？
> 13. **[[选举]]**：什么会触发选举？多数派与 `term` 的作用？为什么 0 票成员和 arbiter 会影响可用性？
> 14. **Rollback**：什么情况下发生？公共点（common point）是什么？rollback 目录里的 `.bson` 怎么处理？4.0 前后的限制差异？
> 15. **驱动与连接**：SDAM 与 seed list？`mongodb+srv://` 解决了什么？retryable writes 的限制（3.6 起、最多重试一次）？`writeConcern` 的 `w` / `wtimeout` / `j`？`getLastErrorModes` 与 tag sets？五种 read preference 的取舍？`local` / `majority` / `linearizable` 三种 read concern？
> 16. **[[分片]]**：mongos / config server / shard 各自职责？chunk 默认 64MB、允许 1–1024MB、左闭右开、`lastmod` 双分量？balancer 在 3.4+ 跑在哪、并发迁移数怎么算？jumbo chunk 怎么处理？zone sharding 的四个命令？`removeShard` 的 draining 流程？
> 17. **片键**：ascending / random / location-based / hashed 各自的代价？为什么 hashed 不支持范围查询与 unique？GridFS 为什么用 `files_id` hashed？Firehose 与 Multi-Hotspot（粗随机 + 升序）怎么做？片键的基数要求与三条硬限制？
> 18. **集群数据追踪**：`config.shards` / `databases` / `collections` / `chunks` / `changelog` / `settings` 各存什么？`connPoolStats` 与 `--maxConns` 公式？什么时候要 `flushRouterConfig`？
> 19. **应用可观测性**：`db.currentOp()` 的关键字段？怎么 `killOp`？`system.profile` 三档 level 与 `slowms` 的副作用？`Object.bsonsize()`？`stats()` 里 `size` vs `storageSize`、`nindexes`、`totalIndexSize` 与 50% / 10% 空闲空间？`mongotop` / `mongostat` 关键列？
> 20. **安全**：authentication vs authorization？SCRAM / x.509 / Kerberos / LDAP？内置角色 read / readWrite / dbAdmin / userAdmin / dbOwner / cluster* / hostManager / backup / restore / *AnyDatabase / root？x.509 成员证书的四条要求？用 OpenSSL 建 root CA + intermediate CA 的命令？`--auth` 与 TLS 相关选项？
> 21. **持久性**：journal 的 flush 间隔与 checkpoint 周期？`WiredTigerLog.<seq>` 文件？崩溃最多丢多少？`--journalCommitInterval` 的范围？`w:0` / `w:1` / `w:"majority"` 在事务上的语义差异？`validate({full:true})` 怎么查损坏？
> 22. **生产部署**：`--dbpath` / `--port` / `--fork` / `--logpath` / `--directoryperdb` / `--config` 各自坑点？`local.startup_log` 有什么用？YAML 配置与 `--configExpand` 的 `__rest` / `__exec`？三种关闭方式（含 `force`）的后果？3.6 起默认绑定什么？`--noscripting` 的副作用？
> 23. **监控**：resident / virtual / mapped 三种内存？page faults 怎么判断有无问题？WiredTiger 读写 ticket 默认各多少、用哪两个字段跟踪？working set 的五档与估算方法？replication lag 的三种异常形态（含 phantom lag）？oplog 长度的两条经验规则？
> 24. **备份**：三种单服务器方法的取舍？WiredTiger 快照的一致性点（checkpoint 每分钟）？`fsyncLock` 的五个坑（锁全库、认证下不能断 shell、不能与 mongodump 同用、stale lock、只支持 `--directoryperdb` 的局部拷贝）？`mongodump --oplog` + `--oplogReplay` 为什么必须配套？副本集恢复为什么要手工建 [[oplog]]？分片集群备份前必须先做什么？4.2 起 mongodump 在分片集群上的禁令？
> 25. **部署与系统**：RAM / SSD / 机械盘的延迟数量级？RAID 选型（推荐 RAID10、禁用 RAID5）？Linux 只推荐 XFS、禁用 NFS 的原因？`vm.overcommit_memory=2`？readahead 8–32？THP 何时可用？noop 的三种场景？ulimit 该设多少？NUMA 的两步关闭法？分片连通性表？OOM killer 杀了 mongod 后怎么处理？
> 26. **内部机制**：BSON 的三个设计目标？wire protocol 的 insert 消息结构？怎么从 `wiredTiger.uri` 找到集合/索引文件？WiredTiger 更新时写新副本 + checkpoint 覆盖的机制？默认压缩算法与可选项？MVCC 保证什么？

## 相关笔记

- [[MongoDB]] —— MongoDB 主题索引/总览
- [[副本集]] —— Part III，第 8–13 章：成员、[[oplog]]、同步、心跳、[[选举]]、rollback、运维
- [[分片]] —— Part IV，第 14–17 章：mongos / config server / chunk / balancer / 片键策略
- [[oplog]] —— 复制的血液：capped collection、幂等性、大小与窗口、initial sync
- [[选举]] —— 触发条件、多数派投票、`term`、`stepDown` / `freeze`
- [[索引]] —— Part II 核心：类型、ESR 规则、`explain` 解读、`$indexStats`
- [[聚合框架]] —— 管道阶段、累加器、`$unwind` / `$lookup`、写回集合
- [[事务]] —— 多文档事务、快照隔离、与 read/write concern 的关系
- [[变更流]] —— 基于 [[oplog]] 的实时变更订阅，与副本集/分片的关系
- [[文档模型]] —— Part I：文档、集合、嵌套、数组与动态 schema
- [[WiredTiger]] —— 默认存储引擎：压缩、MVCC、文档级并发、checkpoint 与 journal
