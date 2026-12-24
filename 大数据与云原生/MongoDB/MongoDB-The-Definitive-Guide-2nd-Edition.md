---
title: "MongoDB: The Definitive Guide, 2nd Edition"
source: "498d062dae75483f.txt"
author: "Kristina Chodorow"
tags:
  - 数据库/NoSQL
  - MongoDB
  - 文档数据库
  - 副本集
  - 分片
  - 运维
  - 复习笔记
date: 2026-09-24
type: review-note
pages: 391
status: 精读完成
rating: 核心必复习
source_chars: 799302
---

# MongoDB: The Definitive Guide, 2nd Edition

> [!abstract] 全书主线
> 一本按「**用 → 设计 → 复制 → 分片 → 运维**」五段式推进的 MongoDB 权威指南（O'Reilly，2013-05，对应 MongoDB 2.4/2.6 时代）。
> 1. **Part I 入门（第 1-4 章）**：为什么用 **文档** 模型 → **集合**/数据库/**文档** 的基本概念 → shell 操作 → **写**（insert/remove/update）→ **读**（find/游标/命令）。
> 2. **Part II 应用设计（第 5-8 章）**：**索引**（复合索引、`explain()`、查询优化器）→ 特殊索引与集合类型（capped、TTL、全文、地理空间、**GridFS**）→ **聚合框架** 与 [[MapReduce]] → 范式化 vs 反范式化的 schema 设计。
> 3. **Part III 复制（第 9-12 章）**：**副本集** 搭建、成员配置、**oplog** 同步、**选举**、回滚、写关注（write concern）、读偏好、运维与故障恢复。
> 4. **Part IV **分片**（第 13-16 章）**：**mongos**/config server/**chunk** 三大组件 → 集群搭建 → **片键选择（全书最需要反复读的一章）** → 均衡器、chunk 迁移、jumbo chunk 等管理动作。
> 5. **Part V/VI 运维（第 17-23 章）**：当前操作与 profiler、认证与索引构建、**journal** 持久性、启停与配置、监控（工作集、缺页、btree miss）、备份恢复、部署（硬件/文件系统/NUMA/hugepages/网络）。
>
> **全书隐藏主线**：MongoDB 的所有复杂机制，本质上都在解决两个问题——**如何在无 schema 的文档模型上高效查询（索引 + 聚合）**，以及**如何把单机能力横向扩展到多机（副本集保可用、分片保容量）**。

> [!warning] 版本注意（读本书前必须建立的心理锚点）
> 本书写作时对应 **MongoDB 2.4 / 2.6 dev**：存储引擎是 **MMAPv1**（不是今天的 **WiredTiger**）、没有文档级锁（2.4 是**库级锁**，2.8 起才有 **WiredTiger**、3.0+ 才普及）、聚合用的是 `$group/$project` 早期语法、**`explain()` 输出格式与今天完全不同**、全文索引是实验特性、`MMAPv1` 的"预分配数据文件 / 内存映射 / 缺页"一整套概念和现代 MongoDB 差别很大。
> **复习策略**：把第 5-8、13-16、23 章当"原理与设计哲学"读（这些历久弥新），把第 17-22 章的工具参数当"历史版本快照"读。

---

## 目录概览

| 部分 | 章 | 主题 | 起始页 |
|---|---|---|---|
| Part I | 1 | Introduction（为什么是 MongoDB） | p3 |
| Part I | 2 | Getting Started（文档/集合/shell/数据类型） | p7 |
| Part I | 3 | Creating, Updating, and Deleting Documents | p29 |
| Part I | 4 | Querying（find/条件/数组/内嵌/游标/命令） | p53 |
| Part II | 5 | Indexing | p81 |
| Part II | 6 | Special Index and Collection Types | p109 |
| Part II | 7 | Aggregation | p127 |
| Part II | 8 | Application Design | p153 |
| Part III | 9 | Setting Up a Replica Set | p169 |
| Part III | 10 | Components of a Replica Set | p187 |
| Part III | 11 | Connecting to a Replica Set from Your Application | p199 |
| Part III | 12 | Administration（复制运维） | p209 |
| Part IV | 13 | Introduction to Sharding | p231 |
| Part IV | 14 | Configuring Sharding | p241 |
| Part IV | 15 | Choosing a Shard Key | p257 |
| Part IV | 16 | Sharding Administration | p275 |
| Part V | 17 | Seeing What Your Application Is Doing | p299 |
| Part V | 18 | Data Administration | p311 |
| Part V | 19 | Durability | p323 |
| Part VI | 20 | Starting and Stopping MongoDB | p333 |
| Part VI | 21 | Monitoring MongoDB | p341 |
| Part VI | 22 | Making Backups | p357 |
| Part VI | 23 | Deploying MongoDB | p365 |
| 附录 | A / B | Installing MongoDB / MongoDB Internals | p385 / p389 |

---

## Part I Introduction to MongoDB

> [!abstract] Part I 主线
> **先建立"文档世界观"，再建立"操作手感"**。第 1 章回答"为什么 MongoDB 长这样"，第 2 章把 **文档** → **集合** → 数据库 → shell 这条链路跑通，第 3-4 章分别把**写**和**读**两件事讲透。
> 页码换算备忘：语料里的 `<<<PAGE n>>>` 是 PDF 物理页，**正文页码 = PDF 页码 − 22**（例如 `<<<PAGE 29>>>` = 正文 p7）。罗马数字前置页（Foreword/Preface）不适用此换算。

### 前言与序言（Foreword p xiii / Preface p xv）

> [!tip] 复习建议
> 前言价值不高，但 Jeremy Zawodny（Craigslist 工程师，2010-08）写的 Foreword **一句话概括了 MongoDB 的立身之本**，值得记住。

**Foreword 的核心论证链**（p xiii-xiv）：

1. MySQL 时代的成长路径：单库小数据 → 加**复制**扩读 + 抗故障 → 加**缓存层**、调查询、堆硬件 → 最后不得不**分片**，并重写大量应用逻辑。
2. 分片之后发现**被 schema 锁死**：数据量太大，`ALTER TABLE` 耗时且要占用宝贵 DBA 时间，只好在代码里绕开 → 小团队耗掉数月。
3. MongoDB 的吸引力在 **pragmatic（务实）**：不试图"对所有人做成所有事"，在**特性与复杂度之间取平衡**，偏向"把以前困难的事变简单"。
4. 它具备今天 Web 应用真正用得上的特性：**索引、复制、分片、丰富的查询语法、非常灵活的数据模型**，而且**不牺牲速度**。

> [!note] Preface 的组织方式（p xv-xvii，全书六段式）
> | 部分 | 章 | 内容 |
> |---|---|---|
> | Getting Started | 1-4 | 背景与动机 → 核心概念与 shell → 写操作（含不同安全/速度级别）→ 查询与游标（limit/skip/sort） |
> | Developing | 5-8 | **索引** → 特殊索引与集合类型 → 聚合（count/distinct/group/**聚合框架**/[[MapReduce]]）→ 应用设计 |
> | Replication | 9-12 | 本地快速搭建 + 配置选项 → 复制概念 → 与应用交互 → 运维 |
> | Sharding | 13-16 | 本地快速搭建 → 集群组件与搭建 → **片键选择** → 集群管理 |
> | Application Administration | 17-19 | 内省 MongoDB 在干什么 → 建索引/搬数据/压缩 → 持久性 |
> | Server Administration | 20-23 | 启停 → 监控 → 备份恢复 → 部署时的系统设置 |
>
> 附录 A：版本方案 + Windows/OS X/Linux 安装；附录 B：内部原理（**存储引擎、数据格式、wire protocol**）。

- **排版约定**（p xviii-xix）：*Italic* = 新术语/URL/集合名/数据库名/文件名；`Constant width` = 程序清单与程序元素；`Constant width bold` = 用户应**逐字输入**的命令；`Constant width italic` = 需要替换成用户实际值的占位符。
- **原文笔误标注**：p xvii "Appendix B details **ow** MongoDB works internally" —— 原文此处缺字母 h（应为 how），语料与纸本一致，属印刷错误。

---

### 第 1 章 Introduction（p3）

> [!abstract] 本章主线
> 一章讲清 MongoDB 的**五个设计取舍**：易用（文档模型）→ 易扩展（scale out）→ 特性多（索引/聚合/TTL/capped/文件存储）→ 不牺牲速度（padding、预分配、RAM cache）→ 上手即用。
> 一句话：**MongoDB 是为了"能在分布式环境下高效工作"而主动放弃了 join 与复杂多行事务。**

#### Ease of Use（p3）

| 对比项 | 关系型 | MongoDB |
|---|---|---|
| 基本单位 | **row（行）** | **document（文档）** |
| 表达能力 | 需拆表 + join 才能表达层级关系 | **内嵌文档 + 数组**，一条记录即可表达复杂层级 |
| schema | 预定义，字段类型/长度固定 | **无预定义 schema**，key 和 value 的类型与大小都不固定 |
| 开发体验 | 改结构要迁移 | 加/删字段随需而变，**迭代更快、更易试验**（可以先试几十种数据模型再挑最好的） |

> [!note] 核心考点
> 文档模型之所以"更贴合开发者"，是因为它对应了**面向对象语言里对象的自然形状**（map / hash / dict）。这是选型论据，不是技术细节。

#### Easy Scaling（p3-p4）

- 数据量的现实：**1 TB 曾经是闻所未闻，如今司空见惯**（带宽增长 + 存储便宜）。
- 两条扩展路线的取舍：

| 路线 | 做法 | 优点 | 缺点 |
|---|---|---|---|
| **scale up（纵向）** | 买更大的机器 | **阻力最小** | 大机器很贵；**最终会撞上物理上限**——再有钱也买不到更强的机器 |
| **scale out（横向）** | 把数据分区到更多机器 | **更便宜、更可扩展** | 管理 1000 台机器比管 1 台难得多 |

- MongoDB **按 scale out 设计**：文档模型本身就更易拆分；**自动平衡集群中的数据与负载**、自动重分布文档、**把请求路由到正确的机器**。开发者专注写应用，不用操心扩容；加机器后 MongoDB 自己算怎么把存量数据摊过去。

#### Tons of Features…（p4）

MongoDB 定位是**通用数据库**，除 CRUD 外还提供：

| 特性 | 具体能力 |
|---|---|
| Indexing | 通用**二级索引**；另支持 unique、compound、**geospatial（地理空间）**、**full-text（全文）** |
| Aggregation | **aggregation pipeline（聚合管道）**：用简单片段拼出复杂聚合，**由数据库来优化它** |
| 特殊集合类型 | **TTL 集合**（到点自动过期，如 session）；**定长集合**（capped，适合放最近数据，如日志） |
| File storage | 易用的协议存**大文件及其元数据**（即 **GridFS**） |

> [!warning] 易错点：缺失的能力是**主动取舍**
> **join** 和**复杂多行事务**在 MongoDB 中**不存在**。原文明确说这是 architectural decision（架构决策）——因为这两者在分布式系统里**很难高效实现**，砍掉它们是为了换取**更强的可扩展性**。
> 面试/设计评审时别说"MongoDB 不支持事务是不成熟"，要说"是为了 scale out 主动放弃"。

#### …Without Sacrificing Speed（p5）

性能是 MongoDB 的**主要目标**，并且**反过来塑造了它的设计**：

1. **动态 padding（文档填充）** —— 给文档留出增长空间（避免文档变大就搬家）。
2. **预分配数据文件（preallocate data files）** —— 用额外的空间占用换**稳定的性能**。
3. **尽可能把 RAM 当缓存用**。
4. **自动为查询挑选正确的索引**。

> [!note] 关键机制：把逻辑推给客户端
> MongoDB **尽可能把处理与逻辑下放给客户端**（由 driver 或应用代码承担）。**保持这种精简设计是 MongoDB 能达到高性能的原因之一**。
> → 这解释了为什么 MongoDB 服务端功能看着"少"：不是做不到，是**刻意不让服务端变重**。

#### Let's Get Started（p5）

- 本书的写作方式：凡涉及 MongoDB 开发中的某个决策，都会**交代其背后的理由/动机（reasoning or motivation）**，目的是**传递 MongoDB 的设计哲学**。
- 一句话总结 MongoDB 项目：**创建一个 scalable、flexible、fast 的全功能数据存储**。

---

### 第 2 章 Getting Started（p7）

> [!abstract] 本章主线
> 五个基本概念 + 一套上手动作：**文档（≈行，但表达力强得多）→ **集合**（≈动态 schema 的表）→ 数据库（一个 mongod 可托管多个）→ `_id`（集合内唯一）→ mongo shell（管理与操作数据的 JS 壳）**。
> 本章末尾的**数据类型**是全书的"类型字典"，查询与索引章节会反复引用。

> [!info] 建议复习原书图表：无图（本章以 shell 交互为主）
> 复习方式应该是**把 p7 的五个要点原文默写出来**，然后自己在 shell 里从 `mongod` → `mongo` → `insert/find/update/remove` 走一遍。

#### Documents（p7-p8）

**文档 = 有序的 key 及其关联 value 的集合**。多数语言都有天然对应的结构（map / hash / dictionary）；JavaScript 里就是对象。

```javascript
{"greeting" : "Hello, world!"}
{"greeting" : "Hello, world!", "foo" : 3}
```

**key 的规则（必背）**：

| 规则 | 说明 |
|---|---|
| key 是**字符串**，允许任意 **UTF-8** 字符 | — |
| **不得含 `\0`（空字符）** | `\0` 用来标记 key 的**结束** |
| `.` 和 `$` 有特殊语义 | **应视为保留字符**；driver 在被不当使用时会报错 |
| key 不能重复 | `{"greeting" : "Hello, world!", "greeting" : "Hello, MongoDB!"}` **不是合法文档** |

> [!warning] 三重敏感：type-sensitive + case-sensitive + order-sensitive
> - **类型敏感**：`{"foo" : 3}` ≠ `{"foo" : "3"}`
> - **大小写敏感**：`{"foo" : 3}` ≠ `{"Foo" : 3}`
> - **有序**：`{"x" : 1, "y" : 2}` ≠ `{"y" : 2, "x" : 1}`
>
> 但是——**不要设计出依赖字段顺序的 schema**，因为 **MongoDB 可能重排字段**；本书只在特殊场景（后续章节会点名）才讨论顺序。
> 另注：**Python 的 dict、Perl/Ruby 1.8 的 hash 默认不保序**，这些语言的 driver 通常另外提供保序文档的机制。

#### Collections（p8）

**集合 = 一组文档**；若文档 ≈ 行，则集合 ≈ 表。

##### Dynamic Schemas（p8-p9）

集合是**动态 schema**：同一个集合里的文档可以有完全不同的"形状"。

```javascript
{"greeting" : "Hello, world!"}   // 字符串值 + greeting 键
{"foo" : 5}                      // 整型值 + foo 键
```

> [!question] 自测：既然任何文档都能塞进任何集合，为什么还要分集合？（原文给了 4 条，必背）
> 1. **开发与运维会变成噩梦**：每个查询都得确保只返回某种类型的文档，或应用代码得能处理不同形状（查 blog 文章时还得剔除作者数据）。
> 2. **取集合列表比取"集合内有哪些类型"快得多**：与其在单集合里靠 `type` 字段区分 skim/whole/chunky monkey，不如拆成 3 个集合直接查对的那个。
> 3. **数据局部性（data locality）**：只装文章的集合，取几篇文章**磁盘寻道更少**，优于从"文章 + 作者混装"的集合里取。
> 4. **索引是按集合定义的**：建索引（尤其 unique 索引）就在给文档**施加结构**；同类文档放一起才能**高效索引**。
>
> 结论：**即使 MongoDB 不强制，也应该自己建立 schema 并把同类文档归拢**。

##### Naming（p9-p10）

集合名可以是任意 UTF-8 字符串，限制如下：

| 限制 | 说明 |
|---|---|
| 空字符串 `""` 非法 | — |
| 不得含 `\0` | 该字符标识集合名结束 |
| **不应以 `system.` 开头** | 保留给内部集合：`system.users` 存数据库用户，`system.namespaces` 存该库所有集合的信息 |
| **用户自建集合不应含 `$`** | driver 支持 `$` 只是为了访问**系统生成的**集合 |

##### Subcollections（p10）

- 约定：用 `.` 分隔的**命名空间式子集合**，如 `blog.posts` 与 `blog.authors`。
- **这纯粹是组织手段**——`blog` 与它的"子集合"之间**没有任何关系**（`blog` 甚至可以不存在）。
- 但工具链认它：
  - **GridFS** 用子集合**把文件元数据与内容 chunk 分开存**（第 6 章）。
  - 多数 driver 提供语法糖：shell 里 `db.blog` 取 `blog`，`db.blog.posts` 取 `blog.posts`。
- 原文评价：**"highly recommended"**（强烈推荐使用）。

#### Databases（p10-p11）

**数据库 = 集合的上一级分组**；一个 mongod 实例可托管多个数据库，每个库**有独立权限**、**在磁盘上存于独立文件**。经验法则：**一个应用的数据放同一个库**；多个应用/用户共用一台 mongod 时才分库。

**库名限制**：

| 限制 | 内容 |
|---|---|
| 空字符串非法 | — |
| 禁用字符 | `/ \ . " * < > : \| ? $`、（空格）、`\0` —— **基本上只用字母数字 ASCII** |
| 大小写敏感 | **即使在不区分大小写的文件系统上也是**；建议**只用小写** |
| 最大长度 | **64 bytes** |

> [!warning] 为什么库名这么多限制？
> 因为**库名最终会变成文件系统上的真实文件名**。理解了这一点，上面那串禁用字符就不用死记了。

**三个保留库（可访问，但有特殊语义）**：

| 库 | 语义 |
|---|---|
| `admin` | 认证意义上的 **root 库**。加到 admin 的用户**自动继承所有库的权限**；某些**服务器级命令只能从 admin 库执行**（如列出所有数据库、关闭服务器） |
| `local` | **永远不会被复制**，用于存放**只属于单台服务器**的集合（第 9 章讲复制时会再提） |
| `config` | **分片**部署时，MongoDB 用它存 shard 的元信息（第 13 章） |

**命名空间（namespace）** = 库名 + 集合名，如 `cms.blog.posts`。

- 长度上限 **121 bytes**，实践中**应少于 100 bytes**。
- 内部表示见附录 B。

#### Getting and Starting MongoDB（p11-p12）

```bash
$ mongod
mongod --help for help and startup options
Thu Oct 11 12:36:48 [initandlisten] MongoDB starting : pid=2425 port=27017
    dbpath=/data/db/ 64-bit host=spock
Thu Oct 11 12:36:48 [initandlisten] db version v2.4.0, pdfile version 4.5
Thu Oct 11 12:36:48 [initandlisten] git version:
    3aaea5262d761e0bb6bfef5351cfbfca7af06ec2
Thu Oct 11 12:36:48 [initandlisten] build info: Darwin spock 11.2.0 Darwin Kernel
    Version 11.2.0: Tue Aug 9 20:54:00 PDT 2011;
    root:xnu-1699.24.8~1/RELEASE_X86_64 x86_64 BOOST_LIB_VERSION=1_48
Thu Oct 11 12:36:48 [initandlisten] options: {}
Thu Oct 11 12:36:48 [initandlisten] journal dir=/data/db/journal
Thu Oct 11 12:36:48 [initandlisten] recover : no journal files present, no
    recovery needed
Thu Oct 11 12:36:48 [websvr] admin web console waiting for connections on
    port 28017
Thu Oct 11 12:36:48 [initandlisten] waiting for connections on port 27017
```

| 事实 | 数值 / 要点 |
|---|---|
| 启动命令 | `mongod`（Windows 用 `mongod.exe`） |
| **默认数据目录** | `/data/db/`（Windows 为当前卷的 `\data\db\`） |
| 目录不存在或不可写 | **服务器启动失败** → 必须先 `mkdir -p /data/db/` 并确保有写权限 |
| **默认端口** | **27017**；端口被占用则启动失败（最常见原因是**已有 mongod 实例在跑**） |
| **HTTP 管理端口** | 比主端口**高 1000**，即 **28017**；浏览器访问 `http://localhost:28017` 可看管理信息 |
| 停止方式 | 在运行服务器的 shell 里按 **Ctrl-C** 即可安全停止 |
| 日志要点 | `journal dir=/data/db/journal`、`no journal files present, no recovery needed`（干净启动时不需要恢复） |

> [!warning] 版本印记
> 上面日志里的时间是 **Thu Oct 11 2012**、版本 **v2.4.0**、pdfile version **4.5**。今天的 MongoDB 已无 28017 的 HTTP 控制台（3.6 起默认移除），**别拿这条去对现代部署**。

#### Introduction to the MongoDB Shell（p12-p13）

- mongo shell 是 **JavaScript shell**，用于管理 MongoDB 实例、检查运行中的实例、以及"随便玩玩"。**它是全书使用最频繁的工具**。

##### Running the Shell（p13）

```javascript
$ mongo
MongoDB shell version: 2.4.0
connecting to: test
>
```

- 启动时**自动尝试连接 MongoDB 服务器**，所以**必须先启动 mongod 再启动 shell**。
- shell 是**完整的 JS 解释器**，能跑任意 JS 程序：

```javascript
> x = 200
200
> x / 5;
40
> Math.sin(Math.PI / 2);
1
> new Date("2010/1/1");
"Fri Jan 01 2010 00:00:00 GMT-0500 (EST)"
> "Hello, World!".replace("World", "MongoDB");
Hello, MongoDB!
> function factorial (n) {
... if (n <= 1) return 1;
... return n * factorial(n - 1);
... }
> factorial(5);
120
```

> [!tip] shell 的多行输入规则
> 按下 Enter 时，shell 会**判断 JS 语句是否完整**；不完整则允许继续在下一行写。**连续按三次 Enter** 会取消这个半成品命令并回到 `>` 提示符。

##### A MongoDB Client（p13-p14）

- 启动后 shell 连接到 **test 数据库**，并把这个连接赋给全局变量 **`db`** —— **`db` 是 shell 访问 MongoDB 的主入口**。
- 输入 `db` 回车，会把变量转成字符串（此处即库名）并打印：

```javascript
> db
test
> use foobar
switched to db foobar
> db
foobar
```

> [!note] 语法糖（非标准 JS）
> `use foobar` 这类**不是合法 JavaScript**，是 shell 为了让 SQL shell 用户感到熟悉而加的 add-on，**不提供额外功能**，只是糖。
> 集合通过 `db` 变量访问：`db.baz` 返回当前库中的 `baz` 集合。

##### Basic Operations with the Shell（p14-p16）

**Create —— insert**

```javascript
> post = {"title" : "My Blog Post",
... "content" : "Here's my blog post.",
... "date" : new Date()}
{
    "title" : "My Blog Post",
    "content" : "Here's my blog post.",
    "date" : ISODate("2012-08-24T21:12:09.982Z")
}
> db.blog.insert(post)
> db.blog.find()
{
    "_id" : ObjectId("5037ee4a1084eb3ffeef7228"),
    "title" : "My Blog Post",
    "content" : "Here's my blog post.",
    "date" : ISODate("2012-08-24T21:12:09.982Z")
}
```

**Read —— find / findOne**

```javascript
> db.blog.findOne()
> db.blog.find({title : "My Blog Post"})   // 用查询文档做条件
```

> [!note] 两个必记现象
> 1. **`_id` 是自己冒出来的** —— insert 时 MongoDB 自动加上（原因在本章末尾 `_id and ObjectIds` 解释）。
> 2. **`find()` 默认只自动显示 20 个匹配文档**，可以继续取更多（详见第 4 章）。

**Update —— update（至少两个参数）**

```javascript
> post.comments = []
[  ]
> db.blog.update({title : "My Blog Post"}, post)   // 参数1=定位条件，参数2=新文档
```

> [!warning] 易错点：`update` 的第二个参数是**整文档替换**
> 这里是把"原来的 post 变量（已加 comments）"整体替换回去，所以 title/content/date 都在。**如果第二个参数只写 `{comments : []}`，整条文档会被替换成只剩 `_id` 和 `comments`**。文档替换语义详见第 3 章。

**Delete —— remove**

```javascript
> db.blog.remove({title : "My Blog Post"})   // 带条件：删掉这一篇
> db.blog.remove()                           // 无参数：清空整个集合（永久删除）
```

#### Data Types（p16）

MongoDB 支持的 value 类型远多于 JSON，本章给出"类型字典"。

##### Basic Data Types（p16-p17）

> [!note] 为什么 JSON 不够用（原文论证，必背）
> JSON 规范**只有约一段话就能描述完、只列 6 种数据类型**（null、boolean、numeric、string、array、object）——易理解、易解析、易记忆，但**表达能力受限**：
> - **没有日期类型** → 处理日期比平时更烦；
> - **只有一个数字类型** → 分不清 float 与 integer，更别提 32 位与 64 位；
> - **无法表示正则、函数**等常用类型。
>
> MongoDB 在**保留 JSON 的 key/value 本质**的同时**补充了大量类型**。

**常见类型（shell 中的表示）**：

| 类型 | shell 表示 | 要点 |
|---|---|---|
| null | `{"x" : null}` | 既可表示 **null 值**，也可表示**字段不存在** |
| boolean | `{"x" : true}` | 只有 `true` / `false` |
| number | `{"x" : 3.14}` 或 `{"x" : 3}` | **shell 默认使用 64 位浮点数**，所以数字在 shell 里看起来"正常" |
| string | `{"x" : "foobar"}` | 任意 **UTF-8** 字符串 |
| date | `{"x" : new Date()}` | 存为**自 epoch 起的毫秒数**，**不存时区** |
| regular expression | `{"x" : /foobar/i}` | 用 JavaScript 正则语法 |
| array | `{"x" : ["a", "b", "c"]}` | 值集合/列表 |
| embedded document | `{"x" : {"foo" : "bar"}}` | 文档作为 value 内嵌 |

**整数要显式声明**（否则 shell 给你的是 double）：

```javascript
{"x" : NumberInt("3")}    // 4-byte signed integer
{"x" : NumberLong("3")}   // 8-byte signed integer
```

**较少用但可能需要的类型**：

| 类型 | 要点 |
|---|---|
| binary data | 任意字节串；**无法在 shell 中操作**；是**保存非 UTF-8 字符串到数据库的唯一方式** |
| code | 查询与文档可含任意 JS 代码：`{"x" : function() { /* ... */ }}` |

> [!note] object id 预告
> `{"x" : ObjectId()}` —— **12 字节**的文档 ID，详见下文 `_id and ObjectIds`（p20）。
> 另有一批**主要内部使用（或已被其他类型取代）**的类型，本书按需出现时再讲。完整数据格式见 **附录 B**。

##### Dates（p17）

> [!warning] 三大易错点
> 1. **必须写 `new Date(...)`，不能写 `Date(...)`**。不加 `new` 当作函数调用时，返回的是**日期的字符串表示**，而不是 `Date` 对象。原文强调：**这不是 MongoDB 的选择，是 JavaScript 本身的行为**。
> 2. 后果很严重：不留意就会**混进一堆字符串和 Date**。而**字符串不匹配日期，日期也不匹配字符串** → 删除、更新、查询……几乎所有操作都会出问题。
> 3. **shell 中按本地时区显示，但数据库里只存"自 epoch 起的毫秒数"，本身不带任何时区信息**（时区完全可以另存一个 key）。

- 完整语义见 ECMAScript 规范 **15.9 节**。

##### Arrays（p18）

```javascript
{"things" : ["pie", 3.14]}
```

| 要点 | 说明 |
|---|---|
| 双重身份 | 既可做**有序**操作（list / stack / queue），也可做**无序**操作（set） |
| 元素类型 | 可以混装不同类型（上例为 string + float）；可以是任何普通 key/value 支持的值，**甚至可以嵌套数组** |
| MongoDB "理解"数组结构 | 能**探进数组内部**对其内容做操作 → 可以**按数组内容查询**、**按数组内容建索引**（例如查 `3.14` 是 `things` 的元素；高频查询就在 `things` 上建索引） |
| 原子更新 | 支持原子地修改数组内容，例如把数组里的 `pie` 改成 `pi` |

##### Embedded Documents（p18-p19）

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

- 与数组一样，**MongoDB "理解"内嵌文档的结构**，能探进去**建索引、查询、更新**。
- 关系型里这份数据大概是 `people` 和 `addresses` 两张表的两行；MongoDB 直接把 address **嵌进** person 文档 → **信息表示更自然**。

> [!warning] 内嵌的代价：数据重复（这是反范式化的核心 trade-off，第 8 章会展开）
> 关系型里 addresses 是独立表，**改一个地址拼写错误**，再次 join 时所有共享该地址的人都会拿到修正后的值。
> MongoDB 里则必须**在每个人的文档里各改一遍**。

##### _id and ObjectIds（p19-p21）

**规则（必背）**：

| 规则 | 内容 |
|---|---|
| 每个文档**必须**有 `_id` | 值可以是**任意类型**，**默认是 ObjectId** |
| 唯一性范围 | **同一集合内** `_id` 必须唯一 → 保证集合内每个文档可唯一标识 |
| 跨集合 | 两个集合**各可以**有一个 `_id` 为 123 的文档；但**单个集合内不能有两个** `_id` 为 123 的文档 |

**为什么用 ObjectId 而不是自增主键？**

> [!note] 核心考点
> ObjectId 设计目标是 **lightweight（轻量）**，同时**易于跨机器全局唯一地生成**。
> MongoDB 的**分布式本性**是它不用传统自增主键的主要原因：**跨多台服务器同步自增主键既困难又耗时**。因为 MongoDB 天生为分布式数据库设计，**能在分片环境下生成唯一标识符**是硬需求。

**ObjectId 的 12 字节布局**（p20，必背图）：

```
 0  1  2  3     4  5  6     7  8     9  10  11
+-----------+ +---------+ +------+ +----------+
 Timestamp     Machine      PID     Increment
 (4 bytes)    (3 bytes)   (2 bytes) (3 bytes)
```

| 字节 | 含义 | 作用与性质 |
|---|---|---|
| 0-3 | **时间戳**（秒级，自 epoch 起） | ① 与后 5 字节合起来提供**秒级唯一性**；② **时间戳在最前面** → ObjectId **大致按插入顺序排序**（不是强保证，但**利于索引效率**）；③ 隐含了文档的**创建时间**，多数 driver 提供提取方法 |
| 4-6 | **机器标识**（通常是 hostname 的 hash） | 保证**不同机器不会生成冲突**的 ObjectId |
| 7-8 | **PID**（进程标识符） | 保证**同一机器上并发的多个进程**之间不冲突 |
| 9-11 | **自增计数器** | 负责**单进程内单秒**的唯一性 |

- 12 字节 → 字符串形式是 **24 个十六进制数字**（每字节 2 位）。所以 ObjectId **看起来比实际大一倍**，"让一些人紧张"——**字符串长度是实际存储数据的两倍**。
- 单进程单秒可生成 **256³ = 16,777,216** 个唯一 ObjectId。

> [!warning] 时钟同步的真伪需求
> 因为 ObjectId 用到当前时间，有人担心服务器必须时钟同步。**实际上时间戳的具体值对 ObjectId 不重要**，只要它**经常变化（每秒一次）且递增**即可。
> 时钟同步本身仍是好习惯（见 p383 "Synchronizing Clocks"），但**不是 ObjectId 的硬性前提**。

> [!info] 语料排版说明
> 原文 p20 "up to 2563 (16,777,216) unique ObjectIds" 中的 `2563` 实为 **256³**（上标在语料抽取中丢失），括号内 16,777,216 可反推验证。

**Autogeneration of _id（p21）**

- insert 时若没有 `_id`，会**自动补上**。可以**由 MongoDB 服务端**做，但**一般由客户端 driver 做**。

> [!note] 又一个"把活推给客户端"的例子
> 原文点明这是 MongoDB 整体哲学的体现：**只要可能，就把工作从服务端推给 driver**。
> 理由是：**即使在 MongoDB 这样的可扩展数据库里，在应用层横向扩容也比在数据库层容易**。把工作移到客户端 → **降低数据库必须承担的扩展负担**。这与第 1 章"offload processing to the client"是同一条主线。

#### Using the MongoDB Shell（p21-p22）

**连接任意实例**：

```bash
$ mongo some-host:30000/myDB
MongoDB shell version: 2.4.0
connecting to: some-host:30000/myDB
>
```

→ `db` 现在指向 `some-host:30000` 上的 `myDB`。

**不连接任何 mongod 启动**：

```javascript
$ mongo --nodb
MongoDB shell version: 2.4.0
>
> conn = new Mongo("some-host:30000")
connection to some-host:30000
> db = conn.getDB("myDB")
myDB
```

→ 这两条命令可**随时切换数据库或服务器**。

##### Tips for Using the Shell（p22-p23）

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

- 库级帮助 `db.help()`，集合级帮助 `db.foo.help()`。
- 因为是 JS shell，**查 JS 文档即可**；MongoDB 特有的功能用内置 `help`。

> [!tip] 神技：不加括号打印函数源码
> 想知道某个函数在干什么、或忘了参数顺序，**直接输入函数名不加括号**，会打印该函数的 JS 源码：
> ```javascript
> > db.foo.update
> function (query, obj, upsert, multi) {
>     assert(query, "need a query");
>     assert(obj, "need an object");
>     this._validateObject(obj);
>     this._mongo.update(this._fullName, query, obj,
>                        upsert ? true : false, multi ? true : false);
> }
> ```
> → 一眼看出 `update` 的四个参数是 `query, obj, upsert, multi`。

##### Running Scripts with the Shell（p23-p24）

```bash
$ mongo script1.js script2.js script3.js
MongoDB shell version: 2.4.0
connecting to: test
I am script1.js
I am script2.js
I am script3.js
$
```

| 用法 | 命令 / 要点 |
|---|---|
| 执行多个脚本 | 命令行直接列出，**shell 依次执行后退出** |
| 指定非默认 host/port | **地址写在脚本前面**：`mongo --quiet server-1:30000/foo script1.js script2.js script3.js` |
| 选项位置 | **所有命令行选项必须放在地址之前** |
| 脚本内打印 | 用 `print()`，这样 shell 能**接入命令管道** |
| 抑制 banner | 用 **`--quiet`** 去掉 "MongoDB shell version..." 横幅（管道场景必备） |
| 交互式里跑脚本 | `load("script1.js")` |

**表 2-1：shell 语法糖的 JS 等价写法**（p24，脚本里不能用糖，必须写等价形式）：

| Helper | JS 等价 |
|---|---|
| `use foo` | `db.getSisterDB("foo")` |
| `show dbs` | `db.getMongo().getDBs()` |
| `show collections` | `db.getCollectionNames()` |

- 脚本里能用 `db` 及其他全局变量，但 **`use db`、`show collections` 这类 helper 在文件中不工作**。
- 脚本还能**注入变量/辅助函数**，例：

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

- **脚本查找路径**：默认在**启动 shell 时所在目录**（用 `run("pwd")` 查看）；不在则用相对/绝对路径。**`load` 不能解析 `~`**。
- 可用 `run()` 从 shell 跑命令行程序：`run("ls", "-l", "/home/myUser/my-scripts/")`。原文评价：**用处有限**——输出格式怪异，且**不支持管道**。

##### Creating a .mongorc.js（p24-p25）

- 放**家目录**下的 `.mongorc.js`，**每次启动 shell 时自动运行**。
- 典型用途：设置全局变量、给长名字起别名、**覆盖内置函数**。

```javascript
// mongorc.js
var compliment = ["attractive", "intelligent", "like Batman"];
var index = Math.floor(Math.random()*3);
print("Hello, you're looking particularly "+compliment[index]+" today!");
```

**最常见的实用用途：把危险的 shell helper 变成空操作**

```javascript
var no = function() {
    print("Not on my watch.");
};
// Prevent dropping databases
db.dropDatabase = DB.prototype.dropDatabase = no;
// Prevent dropping collections
DBCollection.prototype.drop = no;
// Prevent dropping indexes
DBCollection.prototype.dropIndex = no;
```

> [!warning] 改 db 函数必须改两处 + 它不是安全机制
> 1. 必须**同时**改 `db` 变量**和** `DB prototype`（如上例）。只改一处的话：要么 `db` 变量看不到改动，要么 `use anotherDB` 之后的新数据库看不到改动。
> 2. **这个技巧不能防恶意用户，只能防手滑（fat-fingering）**。
> 3. 启动时加 **`--norc`** 可禁止加载 `.mongorc.js`。

##### Customizing Your Prompt（p25-p26）

```javascript
// 显示当前时间（跑耗时查询时看得出上一步何时结束）
prompt = function() {
    return (new Date())+"> ";
};

// 显示当前数据库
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

- `prompt` 可设为**字符串或函数**；函数**必须返回字符串**，且**要非常小心地捕获异常**（否则提示符本身变成异常会非常混乱）。

> [!tip] 为什么 prompt 里要调 getLastError
> 一般建议 prompt 函数**包含一次 `getLastError` 调用**：它既能**捕获写操作的错误**，又能在 shell 断连时（比如重启了 mongod）**"自动"重连**。
> 想长期用自定义 prompt，把它写进 `.mongorc.js`。

##### Editing Complex Variables（p27）

- shell 的多行支持有限：**不能编辑前面的行**（写到第 15 行才发现第 1 行有错会很恼火）→ 大块代码/对象**用编辑器改**。
- 设置 **`EDITOR`** 变量（写在 `.mongorc.js` 里就不用每次设）：

```javascript
> EDITOR="/usr/bin/emacs"
> var wap = db.books.findOne({title: "War and Peace"})
> edit wap
```

→ 保存退出编辑器后，变量会被解析并载回 shell。

##### Inconvenient Collection Names（p27-p28）

| 场景 | 问题 | 解法 |
|---|---|---|
| 集合名是**保留字/已有方法名** | `db.version` 返回的是 **db 的方法**（返回服务器版本），不是 `version` 集合 | `db.getCollection("version")` → `test.version` |
| 集合名含 JS 非法属性字符 | JS 属性名只能含字母、数字、`$`、`_`，且**不能以数字开头** | 同上，或数组访问语法 |
| 需要**动态**访问子集合 | `db.blog.i` 会被解释成 `test.blog.i`（字面量），**不会**当变量 `i` 用 | 必须用 `db.blog[i]` |

- 遍历子集合：

```javascript
var collections = ["posts", "comments", "authors"];
for (var i in collections) {
    print(db.blog[collections[i]]);
}
```

- 畸形名字也靠数组语法：

```javascript
> var name = "@#&!"
> db[name].find()
```

> [!note] 原理
> JS 中 `x.y` 与 `x['y']` 完全等价 —— 这就是 `db[name]` 能work的根据。

---

### 第 3 章 Creating, Updating, and Deleting Documents（p29）

> [!abstract] 本章主线
> 三件事 + 一个贯穿变量：
> - **写进**：`insert` / `batchInsert`
> - **删掉**：`remove` / `drop`
> - **改**：`update` 的两种形态 —— **整文档替换** vs **原子修改器（`$set`/`$inc`/`$push`/...）**
> - 贯穿变量：**安全 vs 速度（safety versus speed）的取舍** —— 每条写操作都要选对级别（本章末尾 Setting a Write Concern）。
>
> 本章最容易栽的坑：**`update` 的第二个参数不是修改器就是"整文档替换"，写错就是数据丢失**。

#### Inserting and Saving Documents（p29）

```javascript
> db.foo.insert({"bar" : "baz"})
```

- insert 会**给文档加 `_id`**（若原本没有）后存入。

##### Batch Insert（p29-p30）

```javascript
> db.foo.batchInsert([{"_id" : 0}, {"_id" : 1}, {"_id" : 2}])
> db.foo.find()
{ "_id" : 0 }
{ "_id" : 1 }
{ "_id" : 2 }
```

| 要点 | 内容 |
|---|---|
| 作用 | 一次传**文档数组**，显著加快插入（**几十、几百甚至几千**条一批） |
| 限制一 | **只对"往单个集合插多个文档"有用**；不能用一个请求插多个集合 |
| 替代方案 | 导入原始数据（data feed / MySQL）用 **`mongoimport`**；但常需要先 munge 数据（转日期类型、加自定义 `_id`），此时 batch insert 也适合做导入 |
| 限制二（消息大小） | 当前版本**不接受超过 48 MB 的消息**；超过时多数 driver 会**拆成多个 48 MB 的批量** |
| 失败语义 | 批中间某文档失败 → **它之前的都会被插入，之后的都不会** |

```javascript
> db.foo.batchInsert([{"_id" : 0}, {"_id" : 1}, {"_id" : 1}, {"_id" : 2}])
// 只有前两个被插入：第三个 _id 重复会报错
```

> [!note] continueOnError
> 若想**忽略错误继续插剩下的**，用 **`continueOnError`** 选项（上例会插入第 1、2、4 个）。
> **shell 不支持这个选项，但所有 driver 都支持。**

##### Insert Validation（p30）

- MongoDB 对插入数据**只做极少检查**：检查**基本结构**，没有 `_id` 就加一个。
- **基本结构检查之一就是大小：所有文档必须小于 16 MB**。

> [!warning] 16 MB 限制的性质与度量
> - 原文承认这是个**"somewhat arbitrary"（有点随意）的限制**，未来可能提高；主要目的是**防止糟糕的 schema 设计**并**保证一致的性能**。
> - 查看文档 BSON 字节数：`Object.bsonsize(doc)`。
> - 直观参照：**《战争与和平》全文只有 3.14 MB**。
> - **极少检查意味着很容易插入非法数据（如果你是故意的）** → **只应让可信来源（如应用服务器）连数据库**。
> - 主流语言（及多数小众语言）的 driver **会在发送前**检查各类非法数据：**过大的文档、含非 UTF-8 字符串、使用了无法识别的类型**。

#### Removing Documents（p31）

```javascript
> db.foo.remove()                              // 删除 foo 集合中所有文档
> db.mailing.list.remove({"opt-out" : true})   // 只删匹配条件的
```

- `remove()` 带**查询文档**参数时只删匹配项。
- **`remove()` 不会删除集合本身**，集合的**元信息仍然存在**。
- **数据一旦删除就永久消失**：**无法撤销 remove，也无法恢复被删文档**。

##### Remove Speed（p31-p32）

```javascript
> for (var i = 0; i < 1000000; i++) {
... db.tester.insert({"foo": "bar", "baz": i, "z": 10 - i})
... }
> var timeRemoves = function() {
... var start = (new Date()).getTime();
...
... db.tester.remove();
... db.findOne(); // makes sure the remove finishes before continuing
...
... var timeDiff = (new Date()).getTime() - start;
... print("Remove took: "+timeDiff+"ms");
... }
> timeRemoves()
```

| 操作 | MacBook Air 实测耗时 |
|---|---|
| `db.tester.remove()`（删 100 万文档） | **9676 ms** |
| `db.tester.drop()` | **1 ms** |

> [!note] 结论与代价
> **清空整个集合时应 drop 再重建索引**，快三个数量级。
> 代价是**失去粒度**：drop 不能带任何条件，**整个集合及其全部元数据都被删掉**。
> 另注：脚本里 `db.findOne()` 那一行是为了**确保 remove 真正完成后再继续计时**——这是 shell 里测"异步写"耗时的常见手法。

#### Updating Documents（p32）

- `update` 接受两个参数：**① query document（定位要更新的文档）② modifier document（描述要做哪些修改）**。

> [!note] 更新的原子性（原文表述，必背）
> **更新一个文档是原子的**：两个 update 同时发生时，**先到达服务器的先应用**，然后是下一个。
> 因此**冲突的更新可以安全地快速连发，不会有文档被损坏**——**最后一个 update"赢"**。
> ⚠️ 注意这是**单文档**级别的原子性，不是多行事务。

##### Document Replacement（p32-p33）

**整文档替换**适合做**剧烈的 schema 迁移**：

```javascript
> var joe = db.users.findOne({"name" : "joe"});
> joe.relationships = {"friends" : joe.friends, "enemies" : joe.enemies};
{ "friends" : 32, "enemies" : 2 }
> joe.username = joe.name;
"joe"
> delete joe.friends;
true
> delete joe.enemies;
true
> delete joe.name;
true
> db.users.update({"name" : "joe"}, joe);
```

结果：

```javascript
{
    "_id" : ObjectId("4b2b9f67a1f631733d917a7a"),
    "username" : "joe",
    "relationships" : { "friends" : 32, "enemies" : 2 }
}
```

> [!warning] 经典错误：条件匹配到多个文档 → 重复 `_id`
> ```javascript
> > db.people.find()
> {"_id" : ObjectId("4b2b9f67a1f631733d917a7b"), "name" : "joe", "age" : 65},
> {"_id" : ObjectId("4b2b9f67a1f631733d917a7c"), "name" : "joe", "age" : 20},
> {"_id" : ObjectId("4b2b9f67a1f631733d917a7d"), "name" : "joe", "age" : 49}
> > joe = db.people.findOne({"name" : "joe", "age" : 20});
> > joe.age++;
> > db.people.update({"name" : "joe"}, joe);
> E11001 duplicate key on update
> ```
> **发生了什么**：`update` 用 `{"name" : "joe"}` 找到的第一个文档是 **65 岁的 Joe**，然后试图把 joe 变量替换进去，但**集合里已存在相同 `_id` 的文档** → 因 `_id` 必须唯一而**失败，且没有任何文档被更新**。
> **正解**：**始终用能唯一确定文档的条件**，最好按 `_id` 匹配：
> ```javascript
> > db.people.update({"_id" : ObjectId("4b2b9f67a1f631733d917a7c")}, joe)
> ```
> **附带好处**：`_id` 上有索引，**按 `_id` 查询也比按随机字段快**（索引如何影响 update 见第 5 章）。

##### Using Modifiers（p34）

通常只需更新文档的一部分 → 用**原子更新修改器（atomic update modifiers）**。它们是**特殊的 key**，可表达复杂操作：改/加/删 key，**甚至操作数组和内嵌文档**。

**`_id` 的特殊性**：

> [!warning] 用修改器时 **`_id` 不能被修改**
> 注意：**只有整文档替换才能改 `_id`**。除 `_id` 外的任何 key（**包括其他唯一索引的 key**）都可以用修改器改。

###### Getting started with the "$set" modifier（p34-p35）

```javascript
> db.users.update({"_id" : ObjectId("4b253b067525f35f94b60a31")},
... {"$set" : {"favorite book" : "War and Peace"}})     // 字段不存在 → 创建
> db.users.update({"name" : "joe"},
... {"$set" : {"favorite book" : "Green Eggs and Ham"}}) // 改值
> db.users.update({"name" : "joe"},
... {"$set" : {"favorite book" :
...     ["Cat's Cradle", "Foundation Trilogy", "Ender's Game"]}})  // 可改类型
> db.users.update({"name" : "joe"},
... {"$unset" : {"favorite book" : 1}})                  // 整个 key 删除
```

**`$set` 也能探进内嵌文档**（点号路径）：

```javascript
> db.blog.posts.update({"author.name" : "joe"},
... {"$set" : {"author.name" : "joe schmoe"}})
```

> [!warning] 新手第一大坑：忘了写 `$`
> ```javascript
> > db.coll.update(criteria, {"foo" : "bar"})   // ❌ 不是"把 foo 设为 bar"
> ```
> 这**不会按你想要的那样工作**——它做的是**整文档替换**，把匹配到的文档换成 `{"foo" : "bar"}`。
> **增删改单个 key/value 对，永远要用 `$` 操作符。**

###### Incrementing and decrementing（p35-p36）

```javascript
> db.games.insert({"game" : "pinball", "user" : "joe"})
> db.games.update({"game" : "pinball", "user" : "joe"}, {"$inc" : {"score" : 50}})
// score 原本不存在 → 被 $inc 创建并设为增量值 50
> db.games.update({"game" : "pinball", "user" : "joe"}, {"$inc" : {"score" : 10000}})
// score 已存在且是数字 → 加 10000 → 10050
```

| 规则 | 说明 |
|---|---|
| 适用类型 | **只能用于 integer / long / double** |
| 不适用 | 其他任何类型都**会失败**——**包括很多语言会自动转成数字的类型**：`null`、布尔、数字字符串 |
| 报错示例 | `Cannot apply $inc modifier to non-number` |
| `$inc` 的**值**也必须是数字 | 不能用字符串/数组做增量，否则报 `Modifier "$inc" allowed for numbers only`；非数字类型请用 `$set` 或数组操作符 |

```javascript
> db.foo.insert({"count" : "1"})
> db.foo.update({}, {"$inc" : {"count" : 1}})
Cannot apply $inc modifier to non-number
```

- 典型用途：**analytics、karma、投票**，或任何**可变的数值**。

###### Array modifiers（p37）

> [!note] 数组为什么重要
> 数组不仅是**可按下标引用的 list**，还能**同时充当 set**。修改器 accordingly 分两大类。

**Adding elements —— `$push` / `$each` / `$slice` / `$sort`**

```javascript
> db.blog.posts.update({"title" : "A blog post"},
... {"$push" : {"comments" :
...     {"name" : "joe", "email" : "joe@example.com", "content" : "nice post."}}})
// comments 数组不存在 → $push 会创建数组并加入元素
```

| 子操作符 | 用法 | 要点 |
|---|---|---|
| `$each` | `{"$push" : {"hourly" : {"$each" : [562.776, 562.790, 559.123]}}}` | 一次 push 多个值；**传单元素数组即等价于普通 `$push`** |
| `$slice` | `{"$push" : {"top10" : {"$each" : [...], "$slice" : -10}}}` | 限制数组长度，做 **"top N" 列表**。**`$slice` 必须为负数**（保留最后 N 个）。小于 N 时全留，大于 N 时只留最后 N 个 → **可用来在文档里实现队列** |
| `$sort` | `{"$push" : {"top10" : {"$each" : [{name:..., rating:6.6}, {name:..., rating:4.3}], "$slice" : -10, "$sort" : {"rating" : -1}}}}` | **先排序再截断**，只对 push **子对象**有效；**必须同时带 `$each`**——不能只对数组 `$slice` 或 `$sort` |

> [!warning] 原文笔误标注（p61 / 正文 p39-p40）
> 书中这两处示例写的是 **`db.movies.find({"genre" : "horror"}, {"$push" : {...}})`** —— `find()` 不接受修改器，语义上应为 **`db.movies.update(...)`**。这是本书已知印刷/示例错误，语料与纸本一致，**读时按 `update` 理解**。

**Using arrays as sets —— `$ne` + `$push` vs `$addToSet`**

```javascript
// 做法一：用 $ne 保证不存在才 push
> db.papers.update({"authors cited" : {"$ne" : "Richie"}},
... {$push : {"authors cited" : "Richie"}})

// 做法二：$addToSet（$ne 不适用时，或语义更贴切时）
> db.users.update({"_id" : ObjectId("4b2d75476cc613d5ee930164")},
... {"$addToSet" : {"emails" : "joe@gmail.com"}})     // 已存在 → 无变化
> db.users.update({"_id" : ObjectId("4b2d75476cc613d5ee930164")},
... {"$addToSet" : {"emails" : "joe@hotmail.com"}})   // 不存在 → 加入
```

- **`$addToSet` + `$each`** 可一次加入多个**去重**的值，这是 **`$ne`/`$push` 组合做不到的**：

```javascript
> db.users.update({"_id" : ObjectId("4b2d75476cc613d5ee930164")}, {"$addToSet" :
... {"emails" : {"$each" : ["joe@php.net", "joe@example.com", "joe@python.org"]}}})
// 结果只新增 joe@php.net 与 joe@python.org（joe@example.com 已存在被去重）
```

**Removing elements —— `$pop` / `$pull`**

| 操作符 | 语义 |
|---|---|
| `{"$pop" : {"key" : 1}}` | 从数组**末尾**移除一个元素（当队列/栈用） |
| `{"$pop" : {"key" : -1}}` | 从数组**开头**移除一个元素 |
| `{"$pull" : {"todo" : "laundry"}}` | 按**条件**移除元素（不按位置） |

> [!warning] `$pull` 会移除**所有**匹配项
> 数组 `[1, 1, 2, 1]` 上 `pull 1` → 结果是**单元素数组 `[2]`**，不是只删第一个。
> 另：**数组操作符只能用于值为数组的 key**——不能 push 到整数上、不能从字符串上 pop。标量值请用 **`$set` 或 `$inc`**。

###### Positional array modifications（p41）

**两种方式**：**按下标** 或 **用位置操作符 `$`**。数组是 **0-based**，下标可以像文档 key 一样选中元素：

```javascript
> db.blog.update({"post" : post_id}, {"$inc" : {"comments.0.votes" : 1}})   // 给第一条评论 +1 票
```

但**多数情况下不先查文档就不知道下标** → MongoDB 提供**位置操作符 `$`**，它会自动定位**查询文档匹配到的那个数组元素**：

```javascript
db.blog.update({"comments.author" : "John"},
... {"$set" : {"comments.$.author" : "Jim"}})
```

> [!warning] `$` 只更新**第一个**匹配元素
> 如果 John 留了多条评论，**只有第一条的 author 会被改**。需要改多条时必须另想办法（逐个处理或重构 schema）。

###### Modifier speed（p42-p44）

**核心机制：文档搬家 + padding factor**

1. 插入时 MongoDB 把**每个文档紧挨着前一个放在磁盘上**。
2. 文档**变大**后装不进原来的空间 → **被搬到集合的其他位置**。

```javascript
> db.coll.insert({"x" :"a"})
> db.coll.insert({"x" :"b"})
> db.coll.insert({"x" :"c"})
> db.coll.find()
{ "_id" : ObjectId("507c3581d87d6a342e1c81d3"), "x" : "a" }
{ "_id" : ObjectId("507c3583d87d6a342e1c81d4"), "x" : "b" }
{ "_id" : ObjectId("507c3585d87d6a342e1c81d5"), "x" : "c" }
> db.coll.update({"x" : "b"}, {$set: {"x" : "bbb"}})
> db.coll.find()
{ "_id" : ObjectId("507c3581d87d6a342e1c81d3"), "x" : "a" }
{ "_id" : ObjectId("507c3585d87d6a342e1c81d5"), "x" : "c" }
{ "_id" : ObjectId("507c3583d87d6a342e1c81d4"), "x" : "bbb" }   // b 被顶到末尾
```

| padding factor 行为 | 数值 |
|---|---|
| 初始 | **1**（为每个新文档**恰好分配文档本身大小**） |
| 发生一次搬家后 | 涨到约 **1.5**（每个新文档额外获得**自身大小一半**的空闲空间） |
| 继续发生搬家 | 继续增长（但**不如第一次那么剧烈**） |
| 不再发生搬家 | **缓慢下降** |

> [!info] 建议复习原书图表：第 42-43 页 - 图 3-1 / 图 3-2 / 图 3-3
> 核心结论：**padding factor 是 MongoDB 对"文档会长大"的自适应补偿**——图 3-1 是"文档紧挨着无空隙"，图 3-2 是"文档长大被搬走、原地留下空洞且 padding 增大"，图 3-3 是"新文档按 padding factor 预留空隙插入、若不再搬家则 padding 缓慢回落"。
> **复习要点：padding factor 越接近 1 越好**（空间利用率高、搬家少）。

> [!warning] 搬家很慢 + padding 不可手调
> - **移动文档很慢**：MongoDB 必须**释放原空间**并**把文档写到别处** → 应尽量让 padding factor **接近 1**。
> - **不能手动设置 padding factor**（除非 **compact 集合**，见 p320 "Compacting Data"）；只能**设计一个不依赖文档无限增长的 schema**（第 8 章）。
> - **截至写作时，MongoDB 不擅长复用空闲空间**，频繁搬文档会导致数据文件里大片空白，日志里出现：`info DFM::findAll(): extent a:7f18dc00 was empty, skipping ahead`（含义：查询时 MongoDB 扫过了一整个 **extent**，发现是空的就跳过）。extent 概念见附录 B。

**实测对比（MacBook Air，10 万次更新）**：

| 修改器 | 是否改变文档大小 | 耗时 | 吞吐 |
|---|---|---|---|
| `$inc`（x 从 1 累加） | **原地修改**，只改几个字节 | **7.33 秒** | **> 13,000 次/秒** |
| `$push`（往数组加元素） | **可能改变文档大小** → 触发搬家 | **67.58 秒** | **< 1,500 次/秒** |

```javascript
> db.tester.insert({"x" : 1})
> var timeInc = function() {
... var start = (new Date()).getTime();
... for (var i=0; i<100000; i++) {
...     db.tester.update({}, {"$inc" : {"x" : 1}});
...     db.getLastError();
... }
... var timeDiff = (new Date()).getTime() - start;
... print("Updates took: "+timeDiff+"ms");
... }
> timeInc()
```

> [!note] 结论
> `$inc` **原地修改**，效率极高；`$set` 若**不改变大小**也能原地，**否则与数组操作符受同样的性能限制**。
> `$push` 等数组修改器**该用还得用**（常常无法避免），但要知道代价；若 `$push` 成为瓶颈，可考虑：**把内嵌数组拆成独立集合**、**手工 padding**、或第 8 章的其他技巧。

**改善磁盘复用：`usePowerOf2Sizes`**（p44-p45）

```javascript
> db.runCommand({"collMod" : collectionName, "usePowerOf2Sizes" : true})
```

| 要点 | 说明 |
|---|---|
| 效果 | 该集合**后续所有分配**都按 **2 的幂**大小的块进行 |
| 适用场景 | **只用于高 churn（大量搬家 / 大量插入删除）的集合** |
| 副作用 | **初始空间分配效率变差**；设在一个"只插入 / 只原地更新"的集合上会**让写变慢** |
| 关闭 | `"usePowerOf2Sizes" : false` |
| 安全性 | **只影响新分配的记录**，所以对已有集合执行或来回切换值**都无副作用** |

##### Upserts（p45-p46）

**upsert = 找不到匹配文档时，用「条件文档 + 修改文档」合成一个新文档；找到了就正常更新**。好处是**省掉"播种"集合**的步骤——**同一段代码既能创建也能更新**。

**没有 upsert 时的写法（p45，对比用）**：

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
  db.analytics.save({url : "/blog", pageviews : 1})
}
```

问题：**每次访问都要一次往返 + 一次写**；且**多进程下存在竞态**（同一个 URL 可能被插入多个文档）。

**用 upsert（`update` 的第三个参数）**：

```javascript
db.analytics.update({"url" : "/blog"}, {"$inc" : {"pageviews" : 1}}, true)
```

> [!note] 核心考点
> 这一行**等价于上面整个代码块，但更快且是原子的**（消除竞态）。
> **新文档的生成方式：以条件文档为基础，再把修改器作用上去**。

```javascript
> db.users.update({"rep" : 25}, {"$inc" : {"rep" : 3}}, true)
> db.users.findOne()
{ "_id" : ObjectId("4b3295f26cc613d5ee93018f"), "rep" : 28 }
```

- 上例：先用条件造出 `rep : 25`，再 +3 → **28**。若不开 upsert，`{"rep" : 25}` 匹配不到任何文档 → **什么都不发生**。

> [!warning] 再跑一次会**再建一个**文档
> 仍用条件 `{"rep" : 25}` 再 upsert 一次 → **匹配不到**（现有文档的 rep 是 28）→ **又插入一个新文档**。upsert 的条件必须能稳定命中。

**`$setOnInsert`（p46）**：只在**文档被插入时**设值，后续更新不改它。

```javascript
> db.users.update({}, {"$setOnInsert" : {"createdAt" : new Date()}}, true)
> db.users.findOne()
{ "_id" : ObjectId("512b8aefae74c67969e404ca"), "createdAt" : ISODate("2013-02-25T16:01:50.742Z") }
> db.users.update({}, {"$setOnInsert" : {"createdAt" : new Date()}}, true)  // 再跑：匹配到已有文档
> db.users.findOne()
{ "_id" : ObjectId("512b8aefae74c67969e404ca"), "createdAt" : ISODate("2013-02-25T16:01:50.742Z") }  // 不变
```

> [!tip] 一般不需要 `createdAt`
> 因为 **ObjectId 自带创建时间戳**。但 `$setOnInsert` 可用于：**创建 padding、初始化计数器**，以及**不使用 ObjectId 的集合**。

##### The save shell helper（p46）

- `save` 是 **shell 函数**，只接受**一个文档参数**：
  - 文档**含 `_id`** → 做 **upsert**
  - 文档**不含 `_id`** → 做 **insert**

```javascript
> var x = db.foo.findOne()
> x.num = 42
42
> db.foo.save(x)
// 不用 save 就得写：db.foo.update({"_id" : x._id}, x)
```

##### Updating Multiple Documents（p46-p47）

- **默认只更新匹配到的第一个文档**，其余保持不变。
- 要更新全部匹配文档 → **`update` 的第四个参数传 `true`**。

```javascript
> db.users.update({"birthday" : "10/13/1978"}, {"$set" : {"gift" : "Happy Birthday!"}}, false, true)
```

> [!warning] 务必显式写明 multi 参数
> 原文提示：**update 的行为未来可能改变**（服务器可能默认更新所有匹配文档，只有传 `false` 才更新一个）。
> 所以**建议永远显式指定是否要多文档更新**：① 意图更清晰；② **默认值真变了你的程序也不会崩**。

**查看被更新了多少文档** → 用 `getLastError`（可理解为"返回上一次操作的信息"），看 **`n`**：

```javascript
> db.count.update({x : 1}, {$inc : {x : 1}}, false, true)
> db.runCommand({getLastError : 1})
{
    "err" : null,
    "updatedExisting" : true,
    "n" : 5,
    "ok" : true
}
```

- `n : 5` = **5 个文档被影响**；`updatedExisting : true` = 更新的是**已存在的**文档。

##### Returning Updated Documents（p47-p50）

`getLastError` 只给**有限信息**，**不返回被更新的文档**本身 → 需要 **`findAndModify`** 命令。它适合**操作队列**以及需要 **get-and-set 型原子性**的场景。

**动机示例：任务队列**（status 为 `READY` / `RUNNING` / `DONE`）

朴素做法（有竞态）：

```javascript
var cursor = db.processes.find({"status" : "READY"});
ps = cursor.sort({"priority" : -1}).limit(1).next();
db.processes.update({"_id" : ps._id}, {"$set" : {"status" : "RUNNING"}});
do_something(ps);
db.processes.update({"_id" : ps._id}, {"$set" : {"status" : "DONE"}});
```

- 竞态：线程 A 取出文档后、还没改成 `RUNNING` 之前，线程 B 也取到**同一个文档** → **两个线程跑同一个任务**。
- 把 status 加进 update 条件能规避，但代码变复杂（需要 while 循环 + 检查 `lastOp.n == 1` 反复重试）；而且**可能出现一个线程干所有活、另一个线程白跑**。

**用 findAndModify**（p49）：

```javascript
> ps = db.runCommand({"findAndModify" : "processes",
... "query" : {"status" : "READY"},
... "sort" : {"priority" : -1},
... "update" : {"$set" : {"status" : "RUNNING"}}})
{
    "ok" : 1,
    "value" : {
        "_id" : ObjectId("4b3e7a18005cab32be6291f7"),
        "priority" : 1,
        "status" : "READY"      // ← 注意返回的是"修改前"的状态
    }
}
> db.processes.findOne({"_id" : ps.value._id})
{ "_id" : ObjectId("4b3e7a18005cab32be6291f7"), "priority" : 1, "status" : "RUNNING" }
```

于是程序简化为：

```javascript
ps = db.runCommand({"findAndModify" : "processes",
    "query" : {"status" : "READY"},
    "sort" : {"priority" : -1},
    "update" : {"$set" : {"status" : "RUNNING"}}}).value
do_something(ps)
db.process.update({"_id" : ps._id}, {"$set" : {"status" : "DONE"}})
```

**也可以直接删掉而不是更新**：

```javascript
ps = db.runCommand({"findAndModify" : "processes",
    "query" : {"status" : "READY"},
    "sort" : {"priority" : -1},
    "remove" : true}).value
do_something(ps)
```

**findAndModify 字段表**（p50，必背）：

| 字段 | 类型 / 含义 |
|---|---|
| `findAndModify` | 字符串，**集合名** |
| `query` | 查询文档，检索条件 |
| `sort` | 排序条件（**可选**），决定匹配多个时取哪一个 |
| `update` | 修改器文档（`update` 与 `remove` **必须指定其一**） |
| `remove` | 布尔，是否删除匹配文档（与 `update` **二选一**） |
| `new` | 布尔，返回**更新后**还是**更新前**的文档（**默认返回更新前**） |
| `fields` | 返回哪些字段（**可选**） |
| `upsert` | 布尔，是否 upsert（**默认 false**） |

> [!warning] 两条硬约束
> 1. `update` 与 `remove` **必须包含其一，且不能同时出现**。
> 2. **找不到匹配文档时，命令返回错误**。

##### Setting a Write Concern（p51-p52）

**write concern = 客户端设置，描述"写操作要被存得多安全，应用才继续往下走"**。

| 类型 | 行为 | 适用 |
|---|---|---|
| **Acknowledged（确认写，默认）** | 应用**等数据库响应**（写成功还是失败）；失败时客户端一般**抛异常** | **一般应用应坚持用这个** |
| **Unacknowledged（非确认写）** | **不返回任何响应** → 你不知道写成功没有 | **低价值数据**：日志、批量数据加载等"不想等一个你根本不关心的响应"的场景 |

> [!warning] 非确认写**不免除**应用的错误检查
> - 它只是**不返回数据库错误**；**socket 被关闭或写入出错时仍会抛异常**。
> - **最容易漏掉的一类错误是插入非法数据**，例如重复 `_id`：
> ```javascript
> > db.foo.insert({"_id" : 1})
> > db.foo.insert({"_id" : 1})
> E11000 duplicate key error index: test.foo.$_id_  dup key: { : 1.0 }
> ```
> 若第二次写用非确认写 → **不会抛异常**。重复键只是常见错误之一，还有**非法 `$` 修改器、磁盘写满**等。

**shell 的特殊行为（重要）**：shell **并不像客户端库那样支持 write concern** —— 它做**非确认写**，然后**在画提示符之前检查最后一次操作是否成功**。后果：

```javascript
> db.foo.insert({"_id" : 1}); db.foo.insert({"_id" : 1}); db.foo.count()
1                               // ← 连续非法操作后跟一个合法操作，shell 不报错！
```

**手动强制检查**：调 `getLastError`：

```javascript
> db.foo.insert({"_id" : 1}); db.foo.insert({"_id" : 1}); print(
... db.getLastError()); db.foo.count()
E11000 duplicate key error index: test.foo.$_id_  dup key: { : 1.0 }
1
```

> [!tip] 写 shell 脚本时这一招很有用。

> [!note] 历史变更：默认 write concern 在 2012 年被改过
> - **改动之前，写默认是 unacknowledged**，所以**遗留代码行为可能不同**。
> - **判断方法（非常实用）**：所有 driver 在改为默认安全写的同时，**开始使用一个叫 `MongoClient` 的类**。
>   - 代码里用的是 **`MongoClient`** → 写是安全的（**在改动前，没有任何语言用 `MongoClient` 作类名**）。
>   - 用的是 **`Mongo` / `Connection`** 之类 → 你在用**旧的、默认不安全的 API**，应**尽量把非确认写改成确认写**。
> - 其他 write concern 选项：**第 11 章**（多服务器场景）、**第 19 章**（按写提交到磁盘）。

---

### 第 4 章 Querying（p53）

> [!abstract] 本章主线
> 四条主线：
> 1. **`find` / `findOne` + 查询文档**做即席查询；
> 2. 用 **`$` 条件符**表达范围、集合包含、不等、否定等复杂条件；
> 3. 查询返回的是**游标（cursor）**，**惰性**按批返回文档；
> 4. 游标上的元操作：**skip / limit / sort**，以及 `$maxscan`、`$min`/`$max`、`$showDiskLoc`、snapshot 等高级选项。
>
> **本章最该记住的三个坑**：`null` 匹配"不存在"；**数组 + 范围查询会跨元素匹配**（要用 `$elemMatch` 或 `min()/max()`）；**大 skip 很慢**。

#### Introduction to find（p53）

```javascript
> db.c.find()                                  // 空查询文档 {} → 匹配全部
> db.users.find({"age" : 27})                  // 数字匹配数字
> db.users.find({"username" : "joe"})
> db.users.find({"username" : "joe", "age" : 27})   // 多条件 = AND
```

| 要点 | 说明 |
|---|---|
| 返回范围 | 从**空集合结果**到**整个集合**，由 `find` 的第一个参数（查询文档）决定 |
| 空查询文档 | `{}` 匹配一切；不给查询文档时**默认为 `{}`** |
| 类型匹配 | 数字配数字、布尔配布尔、字符串配字符串 |
| 多条件语义 | `condition1 AND condition2 AND … AND conditionN` |

#### Specifying Which Keys to Return（p54）

第二个参数 = **投影（projection）**，减少**线上传输数据量**和**客户端解码的时间与内存**。

```javascript
> db.users.find({}, {"username" : 1, "email" : 1})
{
    "_id" : ObjectId("4ba0f0dfd22aa494fd523620"),
    "username" : "joe",
    "email" : "joe@example.com"
}
> db.users.find({}, {"fatal_weakness" : 0})          // 排除特定 key
> db.users.find({}, {"username" : 1, "_id" : 0})     // 连 _id 也排除
{ "username" : "joe" }
```

> [!note] `_id` 默认返回
> 即使没有显式要求，**`_id` 也会被返回**；要去掉必须显式写 `_id : 0`。

#### Limitations（p55）

> [!warning] 查询文档的值必须是"常量"
> 从数据库的角度，**查询文档的值必须是常量**（在你自己的代码里可以是普通变量），**不能引用文档中另一个 key 的值**。
> ```javascript
> > db.stock.find({"in_stock" : "this.num_sold"}) // doesn't work
> ```
> 解法有二：① 用 **`$where`**（p65）；② 更推荐 —— **重构文档结构让普通查询够用**。
> 上例正解：改用 `initial_stock` 与 `in_stock` 两个 key，**每次有人买就把 `in_stock` 减 1**，然后：
> ```javascript
> > db.stock.find({"in_stock" : 0})
> ```
> 原文明确说：**通常重构后性能更好**。

#### Query Criteria（p55）

##### Query Conditionals（p55）

| 操作符 | 对应符号 |
|---|---|
| `$lt` / `$lte` / `$gt` / `$gte` | `<` / `<=` / `>` / `>=` |
| `$ne` | **不等于**（可用于**任何类型**） |

```javascript
> db.users.find({"age" : {"$gte" : 18, "$lte" : 30}})      // 18 ≤ age ≤ 30
> start = new Date("01/01/2007")
> db.users.find({"registered" : {"$lt" : start}})          // 2007-01-01 之前注册
> db.users.find({"username" : {"$ne" : "joe"}})
```

> [!note] 日期几乎总是范围查询
> 因为**日期只以毫秒精度存储**，精确匹配一个日期用处不大；通常要的是**一整天 / 一周 / 一个月** → **必须用范围查询**。

##### OR Queries（p56）

| 操作符 | 适用范围 | 示例 |
|---|---|---|
| `$in` | **单个 key** 的多个可能值 | `db.raffle.find({"ticket_no" : {"$in" : [725, 542, 390]}})` |
| `$nin` | `$in` 的反面，返回**一个都不匹配**的 | `db.raffle.find({"ticket_no" : {"$nin" : [725, 542, 390]}})` |
| `$or` | **跨多个 key** 的通用 OR | `db.raffle.find({"$or" : [{"ticket_no" : 725}, {"winner" : true}]})` |

- `$in` 非常灵活，**条件可以是不同类型的值**：`db.users.find({"user_id" : {"$in" : [12345, "joe"]}})`（schema 从数字 ID 迁到 username 的过渡期很有用）。
- **`$in` 传单元素数组 == 直接等值匹配**：`{ticket_no : {$in : [725]}}` 等价于 `{ticket_no : 725}`。
- `$or` 可以**嵌套其他条件符**：

```javascript
> db.raffle.find({"$or" : [{"ticket_no" : {"$in" : [725, 542, 390]}}, {"winner" : true}]})
```

> [!warning] AND 与 OR 的优化方向相反（必背）
> - **AND 型查询**：应**用尽可能少的条件把结果收窄到最小**。
> - **OR 型查询**：**最前面的参数匹配尽可能多的文档才最高效**。
> - **能用 `$in` 就用 `$in`** —— `$or` 永远能work，但**查询优化器处理 `$in` 更高效**。

##### $not（p57）

`$not` 是 **metaconditional（元条件）**，可**叠加在任何其他条件之上**。

```javascript
> db.users.find({"id_num" : {"$mod" : [5, 1]}})            // id_num 除以 5 余 1 → 1, 6, 11, 16...
> db.users.find({"id_num" : {"$not" : {"$mod" : [5, 1]}}}) // 反过来 → 2,3,4,5,7,8,9,10,12...
```

- `$not` 配合**正则**尤其有用：找出**不匹配某模式**的所有文档。

##### Conditional Semantics（p57）

> [!note] `$` 前缀的位置规律（必背）
> - **查询里**：条件符是**内层文档**的 key（`{"age" : {"$lt" : 30}}`）
> - **更新里**：修改器**总是外层文档**的 key（`{"$inc" : {"age" : 1}}`）
>
> 一般规律成立：**conditionals 是 inner document key，modifiers 永远是 outer document key**。

| 对比 | 查询条件符 | 更新修改器 |
|---|---|---|
| 同一 key 用多个 | **可以**：`{"age" : {"$lt" : 30, "$gt" : 20}}` | **不可以**：`{"$inc" : {"age" : 1}, "$set" : {age : 40}}` 非法（对 age 改了两次） |
| 元操作符 | **`$and` / `$or` / `$nor` 放在外层文档** | — |

```javascript
> db.users.find({"$and" : [{"x" : {"$lt" : 1}}, {"x" : 4}]})   // 看似矛盾，但 x 是数组时成立：{"x" : [0, 4]}
```

> [!warning] `$and` 不被优化器优化
> 上面这句**查询优化器对 `$and` 的优化不如其他操作符**，更高效写法：
> ```javascript
> > db.users.find({"x" : {"$lt" : 1, "$in" : [4]}})
> ```

#### Type-Specific Queries（p58）

##### null（p58）

```javascript
> db.c.find()
{ "_id" : ObjectId("4ba0f0dfd22aa494fd523621"), "y" : null }
{ "_id" : ObjectId("4ba0f0dfd22aa494fd523622"), "y" : 1 }
{ "_id" : ObjectId("4ba0f0dfd22aa494fd523623"), "y" : 2 }

> db.c.find({"y" : null})     // 匹配自身，符合预期 → 只返回第一条
> db.c.find({"z" : null})     // ⚠️ 返回全部三条！
```

> [!warning] 易错点：`null` 既匹配自身，也匹配"不存在"
> 查一个值为 null 的 key，**会把所有缺少该 key 的文档也返回**。
> 只想找**值真的是 null** 的：加上 **`$exists`**：
> ```javascript
> > db.c.find({"z" : {"$in" : [null], "$exists" : true}})
> ```
> 原文吐槽：**没有 `$eq` 操作符**，所以只能这么绕；**`$in` 传单元素即等价于等值**。

##### Regular Expressions（p58）

```javascript
> db.users.find({"name" : /joe/i})      // 忽略大小写匹配 Joe / joe
> db.users.find({"name" : /joey?/i})    // 再匹配 joey
```

| 要点 | 说明 |
|---|---|
| 引擎 | **PCRE（Perl Compatible Regular Expression）**；PCRE 允许的语法 MongoDB 都允许 |
| flag | 例如 `i` **允许但非必需** |
| 调试建议 | **先在 JS shell 里验证正则语法**，确认匹配的是你以为的东西再放进查询 |

> [!warning] 索引与正则（必背）
> - MongoDB **能利用索引**做**前缀正则**（如 `/^joey/`）；
> - **大小写不敏感搜索（`/^joey/i`）无法使用索引**。

- 正则**也能匹配自身**（虽然很少有人往库里插正则）：
```javascript
> db.foo.insert({"bar" : /baz/})
> db.foo.find({"bar" : /baz/})
{ "_id" : ObjectId("4b23c3ca7525f35f94b60a2d"), "bar" : /baz/ }
```

#### Querying Arrays（p59）

**设计原则：数组元素的查询行为与标量一致**。

```javascript
> db.food.insert({"fruit" : ["apple", "banana", "peach"]})
> db.food.find({"fruit" : "banana"})     // 能匹配
```

- 可以理解为"查起来就像文档是 `{fruit: "apple", fruit: "banana", fruit: "peach"}` 一样"（当然这个文档是非法的，因为 key 重复）。

##### $all（p59）

```javascript
> db.food.insert({"_id" : 1, "fruit" : ["apple", "banana", "peach"]})
> db.food.insert({"_id" : 2, "fruit" : ["apple", "kumquat", "orange"]})
> db.food.insert({"_id" : 3, "fruit" : ["cherry", "banana", "apple"]})
> db.food.find({fruit : {$all : ["apple", "banana"]}})
      {"_id" : 1, "fruit" : ["apple", "banana", "peach"]}
      {"_id" : 3, "fruit" : ["cherry", "banana", "apple"]}
```

- **顺序无关**（第二条结果里 banana 在 apple 前面）。
- **单元素 `$all` 等价于不用 `$all`**。

##### 精确匹配整个数组 / 按下标查（p59-p60）

| 查询 | 结果 |
|---|---|
| `db.food.find({"fruit" : ["apple", "banana", "peach"]})` | ✅ 匹配 |
| `db.food.find({"fruit" : ["apple", "banana"]})` | ❌ 缺元素 |
| `db.food.find({"fruit" : ["banana", "apple", "peach"]})` | ❌ 顺序不同 |
| `db.food.find({"fruit.2" : "peach"})` | ✅ **按下标**（数组**始终 0-indexed**，`.2` = 第三个元素） |

##### $size（p60）

```javascript
> db.food.find({"fruit" : {"$size" : 3}})     // 查长度为 3 的数组
```

> [!warning] `$size` 不能与其他 `$` 条件组合（不能查范围）
> 想查"长度在某个范围"，**$size 做不到**（原文：`$size` cannot be combined with another `$` conditional）。
> **标准解法：额外维护一个 `size` 字段**：
> ```javascript
> // 原来：
> > db.food.update(criteria, {"$push" : {"fruit" : "strawberry"}})
> // 改成：
> > db.food.update(criteria, {"$push" : {"fruit" : "strawberry"}, "$inc" : {"size" : 1}})
> > db.food.find({"size" : {"$gt" : 3}})
> ```
> 自增极快，性能损耗可忽略。
> ⚠️ **这个技巧对 `$addToSet` 效果不好**（因为 addToSet 可能不改变大小，无法无条件 +1）。

##### The $slice operator（p60-p61）

`$slice` 用在 `find` 的**第二个参数**里，返回数组 key 的**子集**：

```javascript
> db.blog.posts.findOne(criteria, {"comments" : {"$slice" : 10}})      // 前 10 条
> db.blog.posts.findOne(criteria, {"comments" : {"$slice" : -10}})     // 后 10 条
> db.blog.posts.findOne(criteria, {"comments" : {"$slice" : [23, 10]}}) // 跳过前 23 个，取第 24-33 个
```

> [!warning] `$slice` 与其他投影指定符行为相反
> **除非另行指定，使用 `$slice` 时文档的所有 key 都会被返回**——不像其他投影指定符会**抑制未提及的 key**。
> 例中 `{"comments" : {"$slice" : -1}}` 返回的文档里 **`title` 和 `content` 依然在**，尽管没有显式包含它们。

##### Returning a matching array element（p61）

```javascript
> db.blog.posts.find({"comments.name" : "bob"}, {"comments.$" : 1})
{
    "_id" : ObjectId("4b2d75476cc613d5ee930164"),
    "comments" : [ { "name" : "bob", "email" : "bob@example.com", "content" : "good post." } ]
}
```

> [!warning] 每个文档只返回**第一个**匹配元素
> 如果 Bob 留了多条评论，**只有 `comments` 数组里的第一条会被返回**。

##### Array and range query interactions（p62）

**规则**：

- **标量**：必须**满足查询的每一个子句**（`{"x" : {"$gt" : 10, "$lt" : 20}}` 要求 x 既 >10 又 <20）。
- **数组**：只要有元素满足即可，**但每个子句可以匹配不同的数组元素**。

```javascript
{"x" : 5}
{"x" : 15}
{"x" : 25}
{"x" : [5, 25]}

> db.test.find({"x" : {"$gt" : 10, "$lt" : 20}})
{"x" : 15}
{"x" : [5, 25]}      // ⚠️ 意外命中！25 满足 >10，5 满足 <20
```

> [!warning] 结论：**对数组做范围查询基本没用**
> 一个范围会匹配**任何多元素数组**。两种解法：

**解法一：`$elemMatch`** —— 强制**两个子句作用于同一个数组元素**

```javascript
> db.test.find({"x" : {"$elemMatch" : {"$gt" : 10, "$lt" : 20}})
> // no results
```

> **代价**：`$elemMatch` **不匹配非数组元素** —— `{"x" : 15}` 因为 x 不是数组而落选。

**解法二：`min()` / `max()`**（需要该字段上有索引）

```javascript
> db.test.find({"x" : {"$gt" : 10, "$lt" : 20}).min({"x" : 10}).max({"x" : 20})
{"x" : 15}
```

- 限制：**必须在该字段上有索引**，且**必须把索引的所有字段都传给 `min()` 和 `max()`**。
- 原理：把索引遍历范围**限定在 10 到 20**，从而跳过 5 和 25。

> [!note] 为什么值得这么做（原文给了索引层面的理由）
> 看一眼"数组上的 `$gt`/`$lt` 查询"的**索引边界**就知道它**极其低效**：它基本上**接受任何值**，于是**会搜索每一个索引项**，而不只是范围内的那些。
> 所以：**在对可能含数组的文档做范围查询时使用 `min()`/`max()` 通常是个好主意**。

#### Querying on Embedded Documents（p63-p64）

**两种方式：整个内嵌文档匹配 / 按其单个 key/value 匹配**

```javascript
{
    "name" : { "first" : "Joe", "last" : "Schmoe" },
    "age" : 45
}
> db.people.find({"name" : {"first" : "Joe", "last" : "Schmoe"}})   // 整个子文档匹配
> db.people.find({"name.first" : "Joe", "name.last" : "Schmoe"})    // 点号（推荐）
```

> [!warning] 整个子文档匹配的两个陷阱
> 1. **必须完全匹配**：Joe 加了个 middle name 字段，这个查询就**突然失效**了。
> 2. **顺序敏感**：`{"last" : "Schmoe", "first" : "Joe"}` **不匹配**。
>
> → **尽量只查内嵌文档的特定 key**：schema 变化时查询不会集体崩溃。

> [!note] 点号是查询文档的专属能力，也是插入文档不能含 `.` 的原因
> **查询文档可以含点号，意思是"探进内嵌文档"**；这也正是**待插入的文档不能包含 `.` 字符**的原因。
> 常见的踩坑场景：**想用 URL 当 key**。绕法：**插入前 / 取出后做一次全局替换**，用一个**在 URL 中非法**的字符替代点号。

**数组里的内嵌文档 —— 必须用 `$elemMatch`**（p64-p65）：

```javascript
{
    "content" : "...",
    "comments" : [
        { "author" : "joe",  "score" : 3, "comment" : "nice post" },
        { "author" : "mary", "score" : 6, "comment" : "terrible post" }
    ]
}
```

| 写法 | 为什么不对 |
|---|---|
| `db.blog.find({"comments" : {"author" : "joe", "score" : {"$gte" : 5}}})` | 内嵌文档匹配**必须匹配整个文档**，这里没匹配 `comment` key |
| `db.blog.find({"comments.author" : "joe", "comments.score" : {"$gte" : 5}})` | **author 条件可能匹配到与 score 条件不同的那条评论**（上例：author 命中第 1 条、score 命中第 2 条 → 文档被错误返回） |

**正解**：

```javascript
> db.blog.find({"comments" : {"$elemMatch" : {"author" : "joe", "score" : {"$gte" : 5}}}})
```

> [!note] `$elemMatch` 的定位
> 它让你**只指定部分条件就能匹配数组中的单个内嵌文档**（"group" 你的条件）。
> **只有当你要在内嵌文档上匹配多个 key 时才需要它**。

#### $where Queries（p65）

- 用途：key/value 无法表达的查询 → **在查询里执行任意 JavaScript**。

```javascript
> db.foo.insert({"apple" : 1, "banana" : 6, "peach" : 3})
> db.foo.insert({"apple" : 8, "spinach" : 4, "watermelon" : 4})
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

- 语义：函数**返回 true 则文档进入结果集**，false 则不进。
- 典型案例：**比较同一文档中两个 key 的值**（原文说 MongoDB 大概永远不会为此提供 `$` 条件符）。

> [!warning] `$where` 三大代价（能不用就不用）
> 1. **慢得多**：每个文档都要**从 BSON 转成 JavaScript 对象**，再跑一遍 `$where` 表达式。
> 2. **索引无法用于满足 `$where`**。
> 3. **安全风险**：为安全起见，`$where` 的使用应**被严格限制或直接禁掉**；**绝不允许终端用户执行任意 `$where` 子句**。
>
> **缓解**：把 `$where` 与其他查询过滤条件**组合使用** —— 非 `$where` 子句可能走索引先过滤，`$where` 只做**精调**。
> **替代方案**：用**聚合工具**（第 7 章）。

#### Server-Side Scripting（p66）

> [!warning] 服务端 JS 的注入风险
> 服务端执行 JavaScript **必须非常小心安全**，做错了会**遭受类似关系型数据库的注入攻击**。
> 也可以**用 `--noscripting` 启动 mongod，彻底关闭 JavaScript 执行**。

**注入示例（必背）**：

```javascript
> func = "function() { print('Hello, "+name+"!'); }"
// 若 name = "'); db.dropDatabase(); print('" 则变成：
> func = "function() { print('Hello, '); db.dropDatabase(); print('!'); }"
// 跑一下 → 整个数据库被 drop！
```

**正解：用 scope 传参**（Python/**PyMongo** 示例）：

```python
func = pymongo.code.Code("function() { print('Hello, '+username+'!'); }",
            {"username": name})
# 输出变成无害的：Hello, '); db.dropDatabase(); print('!
```

- **scope = 把变量名映射到值的文档**，它会成为被执行的 JS 函数的**局部作用域**，函数里就能访问 `username` 变量。
- 多数 driver **都有发送 code 到数据库的专门类型**，因为 **code 实际上是"字符串 + scope"的复合体**。

> [!note] shell 的限制
> **shell 没有带 scope 的 code 类型**，只能用**字符串或 JS 函数**。

#### Cursors（p67）

```javascript
> for(i=0; i<100; i++) { db.collection.insert({x : i}); }
> var cursor = db.collection.find();       // 用 var → 局部变量
> while (cursor.hasNext()) { obj = cursor.next(); /* do stuff */ }
> var cursor = db.people.find();
> cursor.forEach(function(x) { print(x.name); });   // cursor 实现了 JS iterator 接口
```

| 要点 | 说明 |
|---|---|
| 赋值给局部变量（用 `var`） | 可以**一次看一个结果** |
| 赋给全局变量或不赋值 | **shell 会自动迭代并显示前若干个文档**（之前一直看到的就是这个行为）——适合"看看集合里有什么"，**不适合真正编程** |
| `hasNext()` / `next()` | 检查是否有下一个结果 / 取出它 |
| `forEach` | cursor 类实现了 JS 的 iterator 接口 |

**惰性执行与批处理（p68，必背）**：

- 调用 `find` 时 **shell 并不立即查询数据库**，而是**等你开始要结果时才发查询** → 允许你在执行前**链式追加选项**。
- **几乎每个 cursor 方法都返回 cursor 本身**，所以**可以以任意顺序链式调用**：

```javascript
> var cursor = db.foo.find().sort({"x" : 1}).limit(1).skip(10);
> var cursor = db.foo.find().limit(1).sort({"x" : 1}).skip(10);
> var cursor = db.foo.find().skip(10).limit(1).sort({"x" : 1});
// 三者等价
```

- 直到调用 `cursor.hasNext()`，查询才真正发给服务器。
- **首批取回：前 100 个结果，或前 4 MB 结果**（**取较小者**）→ 后续的 `next`/`hasNext` 不用再访问服务器。
- 首批跑完后，shell 再发 **`getMore`** 请求要下一批（getMore 里带着查询的标识符）→ **直到 cursor 耗尽**。

##### Limits, Skips, and Sorts（p68）

```javascript
> db.c.find().limit(3)                     // 最多 3 条（少于 3 条匹配就全返回：limit 是上限不是下限）
> db.c.find().skip(3)                      // 跳过前 3 条匹配文档（不足 3 条则什么都不返回）
> db.c.find().sort({username : 1, age : -1})  // 1=升序，−1=降序；多 key 按给出顺序排
> db.stock.find({"desc" : "mp3"}).limit(50).sort({"price" : -1})           // 第 1 页
> db.stock.find({"desc" : "mp3"}).limit(50).skip(50).sort({"price" : -1})  // 第 2 页
```

> [!warning] 所有选项必须在查询发往数据库**之前**加上。大 skip 性能差，见下节。

**Comparison order（p69）** —— 混合类型排序时 MongoDB 的**预定义顺序**（从小到大，**建议背下来**）：

| # | 类型 | # | 类型 |
|---|---|---|---|
| 1 | Minimum value | 8 | Object ID |
| 2 | null | 9 | Boolean |
| 3 | Numbers (integers, longs, doubles) | 10 | Date |
| 4 | Strings | 11 | Timestamp |
| 5 | Object/document | 12 | Regular expression |
| 6 | Array | 13 | Maximum value |
| 7 | Binary data | | |

##### Avoiding Large Skips（p70）

- 少量 skip 没问题；**大量 skip 很慢**，因为**必须先找到再丢弃所有被跳过的文档**。
- **多数数据库在索引里保存更多元数据来帮助 skip，但 MongoDB 当时还不支持** → **应避免大 skip**。

**Paginating results without skip（p70）**

```javascript
> // do not use: slow for large skips
> var page1 = db.foo.find(criteria).limit(100)
> var page2 = db.foo.find(criteria).skip(100).limit(100)
> var page3 = db.foo.find(criteria).skip(200).limit(100)
```

**改用"上一页最后一个值"作条件**：

```javascript
> var page1 = db.foo.find().sort({"date" : -1}).limit(100)
var latest = null;
// display first page
while (page1.hasNext()) {
   latest = page1.next();
   display(latest);
}
// get next page
var page2 = db.foo.find({"date" : {"$gt" : latest.date}});
page2.sort({"date" : -1}).limit(100);
```

**Finding a random document（p70-p71）**

```javascript
> // do not use
> var total = db.foo.count()
> var random = Math.floor(Math.random()*total)
> db.foo.find().skip(random).limit(1)
```

- 低效原因：**count 本身可能很贵**（带条件时），加上 **skip 大量元素耗时**。

**高效做法：插入时给每个文档加一个随机数 key**

```javascript
> db.people.insert({"name" : "joe", "random" : Math.random()})   // Math.random() → 0~1
> var random = Math.random()
> result = db.foo.findOne({"random" : {"$gt" : random}})
> if (result == null) {                       // 兜底：random 比所有值都大
...     result = db.foo.findOne({"random" : {"$lt" : random}})
... }
```

- 集合为空时最终返回 `null`（合理）。
- 配合复杂查询时：**确保索引包含 random key**。例如找"加州的一个随机水管工"：

```javascript
> db.people.ensureIndex({"profession" : 1, "state" : 1, "random" : 1})
```

##### Advanced Query Options（p71-p72）

**两种查询：plain（普通）与 wrapped（包装）**

```javascript
> var cursor = db.foo.find({"foo" : "bar"})              // plain
> var cursor = db.foo.find({"foo" : "bar"}).sort({"x" : 1})
// 实际发给数据库的是：
{"$query" : {"foo" : "bar"}, "$orderby" : {"x" : 1}}     // wrapped
```

| 选项 | 含义 / 用法 |
|---|---|
| **`$maxscan : integer`** | **限制查询最多扫描多少文档**。`db.foo.find(criteria)._addSpecial("$maxscan", 20)`。适合"不想让查询跑太久、又不确定要扫多少"的场景；**代价是可能漏掉后面其实匹配的文档** |
| **`$min : document`** | 查询的**起始**条件。**document 必须精确匹配所用索引的 key**，会**强制使用该索引**。一般应优先用 `$gt`；可用它**强制索引扫描的下界** |
| **`$max : document`** | 查询的**结束**条件，同样**必须精确匹配索引 key**、**强制使用该索引**。一般应优先用 `$lt` |
| **`$showDiskLoc : true`** | 结果里加一个 **`$diskLoc`** 字段，显示该结果**在磁盘上的位置** |

```javascript
> db.foo.find()._addSpecial('$showDiskLoc',true)
{ "_id" : 0, "$diskLoc" : { "file" : 2, "offset" : 154812592 } }
{ "_id" : 1, "$diskLoc" : { "file" : 2, "offset" : 154812628 } }
```

- **file 号**表示文档在哪个文件（若用 test 库，上例即在 `test.2`）；**第二个字段**是文档**在文件内的字节偏移**。

##### Getting Consistent Results（p72-p74）

**典型处理模式**：从 MongoDB 取出数据 → 改动 → 存回去

```javascript
cursor = db.foo.find();
while (cursor.hasNext()) {
    var doc = cursor.next();
    doc = process(doc);
    db.foo.save(doc);
}
```

- 结果集**小**时没问题；**大**时 **MongoDB 可能重复返回同一个文档**。

> [!info] 建议复习原书图表：第 73-74 页 - 图 4-1 / 4-2 / 4-3 / 4-4
> 核心结论：**"边遍历边写回"会因文档搬家而重复读到文档**——图 4-1 是集合被查询的初始状态（雪花=文档），图 4-2 是文档变大装不下原位，图 4-3 是 MongoDB 把它**搬到集合末尾**，图 4-4 是**游标在后面的批次里又把它读了一遍**。
> 根因：**文档 grow → 被 relocate（通常搬到集合末尾）→ 游标向右推进时再次扫到它**。

**解法：snapshot（快照查询）**

```javascript
> db.foo.find().snapshot()
```

- 原理：加上该选项后，查询**通过遍历 `_id` 索引来执行**，从而**保证每个文档只返回一次**。

> [!warning] snapshot 的代价与适用
> - **快照会让查询变慢**，所以**只在必要时用**。
> - 例子：**`mongodump`**（第 22 章的备份工具）**默认使用快照查询**。
> - **不用快照也不会不一致的情况**：**只返回一个批次结果的查询，实际上等同于被快照了**。不一致**只在"游标等待取下一批结果期间集合发生了变化"时才会出现**。

#### Immortal Cursors（p74-p75）

**游标有两面**：**客户端游标** 与 它所代表的**服务端游标**。

| 服务端游标的"死法" | 说明 |
|---|---|
| ① 自然结束 | 迭代完所有匹配结果后**自行清理** |
| ② 客户端通知 | 客户端游标**离开作用域**时，driver 发**特殊消息**让数据库可以 kill 它 |
| ③ **超时（10 分钟不活动）** | 即使用户没迭代完、游标仍在作用域内，**10 分钟无活动后数据库游标自动"死亡"** → 客户端崩溃或有 bug 时，MongoDB 不会留下几千个打开的游标 |

- 服务端游标**占用内存与资源**，尽快释放能让数据库把资源用在别处。

> [!warning] `immortal` 的代价
> 多数 driver 提供了 **`immortal`** 函数（或类似机制）告诉数据库**不要超时**。
> **一旦关掉游标超时，你必须迭代完所有结果或手动 kill 它**，否则它会**一直占着数据库资源直到服务器重启**。

#### Database Commands（p75）

**数据库命令 = 一种非常特殊的查询**，负责"**其他所有事情**"：管理任务（关服务器、克隆数据库）、统计集合文档数、执行聚合……（CRUD 之外的一切）。

```javascript
> db.runCommand({"drop" : "test"});
{
    "nIndexesWas" : 1,
    "msg" : "indexes dropped for collection",
    "ns" : "test.test",
    "ok" : true
}
> db.test.drop()      // 等价的 shell helper，包装了命令，接口更简单
```

> [!tip] 为什么要知道底层 command
> 通常 shell helper 就够；但**如果你被困在一台装了旧版 shell 却连着新版数据库的机器上**，shell 可能**没有新命令的 wrapper** —— 此时你**仍然可以用 `runCommand()` 直接跑**。

- 前文已用过 `getLastError` 命令来查看 update 影响了多少文档（第 3 章）。
- **列出所有命令**：`db.listCommands()`。

##### How Commands Work（p76-p77）

**返回结果的约定**：

| 字段 | 含义 |
|---|---|
| `ok` | **总是存在**。`1` = 成功，`0` = 因某种原因失败 |
| `errmsg` | **`ok` 为 0 时会出现**，字符串，解释失败原因 |

```javascript
> db.runCommand({"drop" : "test"});     // 再 drop 一次已被删掉的集合
{ "errmsg" : "ns not found", "ok" : false }
```

**实现机制（必背）**：

- 命令在 MongoDB 中**实现为一种特殊类型的查询**，执行在 **`$cmd` 集合**上。
- `runCommand` 只是**把命令文档转成等价的查询**：

```javascript
db.$cmd.findOne({"drop" : "test"});     // 等价于 db.runCommand({"drop" : "test"})
```

- 服务器收到对 `$cmd` 集合的查询时，**用特殊逻辑处理，而不是普通的查询处理代码**。
- 几乎所有 driver 都提供类似 `runCommand` 的 helper，但**命令永远可以用一个简单查询来执行**。

**需要管理员权限的命令**：

```javascript
> use temp
switched to db temp
> db.runCommand({shutdown:1})
{ "errmsg" : "access denied; use admin db", "ok" : 0 }
> db.adminCommand({"shutdown" : 1})     // 用 adminCommand 而不是 runCommand
```

> [!warning] 命令是**少数几个字段顺序敏感**的地方
> **命令名必须永远是命令的第一个字段**。
> ✅ `{"getLastError" : 1, "w" : 2}` 可以
> ❌ `{"w" : 2, "getLastError" : 1}` **不行**

---

## Part II Designing Your Application

> [!abstract] Part II 主线
> 从"会用"升级到"用得好"：**索引（第 5 章）→ 特殊索引与集合类型（第 6 章）→ **聚合框架**/[[MapReduce]]（第 7 章）→ schema 设计（第 8 章）**。
> 一句话：**Part I 教你怎么把数据放进去拿出来，Part II 教你放进去的形状和拿出来的速度该怎么设计。**

---

### 第 5 章 Indexing（p81）

> [!abstract] 本章主线
> 四问：**索引是什么、为什么要用** → **该给哪些字段建索引** → **如何强制使用并评估索引** → **创建与删除索引的运维细节**。
> 原文警告：**"Choosing the right indexes for your collections is critical to performance."**
>
> 本章最重要的两个可迁移结论：① **`{sortKey : 1, queryCriteria : 1}` 这个索引模式在多数应用里效果好**；② **返回集合 30% 以上时，索引可能反而更慢**。

> [!info] 读者定位提示（原文 p84）
> **MongoDB 的索引与典型关系型数据库索引几乎一模一样**，熟悉后者的读者可以**只扫语法细节**。
> **MySQL / Oracle / SQLite 上关于索引的大部分资料同样适用于 MongoDB**（原文点名推荐 "Use the Index, Luke!" 教程）。

#### Introduction to Indexing（p81-p83）

**类比**：数据库索引**就像书的索引** —— 不用翻整本书，而是**看一张有序列表直接指到内容**，从而**快上几个数量级**。

- **不使用索引的查询叫 table scan（全表扫描，术语承自关系型数据库）** —— 服务器必须"翻完一整本书"：**从第 1 页读到尾**。
- **一般要避免让服务器做全表扫描**，因为**对大集合来说非常慢**。

**实验：100 万文档的 users 集合**

```javascript
> for (i=0; i<1000000; i++) {
...     db.users.insert(
...         {
...              "i" : i,
...              "username" : "user"+i,
...              "age" : Math.floor(Math.random()*120),
...              "created" : new Date()
...         }
...     );
... }
```

**无索引时**：

```javascript
> db.users.find({username: "user101"}).explain()
{
    "cursor" : "BasicCursor",
    "nscanned" : 1000000,
    "nscannedObjects" : 1000000,
    "n" : 1,
    "millis" : 721,
    "nYields" : 0,
    "nChunkSkips" : 0,
    "isMultiKey" : false,
    "indexOnly" : false,
    "indexBounds" : { }
}
```

- `nscanned` = **MongoDB 为满足查询而查看的文档数** = **100 万（集合中的每一个文档）**，即**查看了每个文档的每个字段**。
- `millis` = 721 → **将近 1 秒**。
- `n = 1` → 只返回 1 条（合理，只有一个 `user101`）。
- 为什么这么笨：**MongoDB 并不知道 username 是唯一的**。

**加 `limit(1)` 的"优化"**：

```javascript
> db.users.find({username: "user101"}).limit(1).explain()
{ "cursor" : "BasicCursor", "nscanned" : 102, "nscannedObjects" : 102, "n" : 1, "millis" : 2, ... }
```

- 扫描数骤降到 102，耗时 2 ms。

> [!warning] 但 `limit(1)` 不是通用解法
> 如果要找的是 **user999999**，仍然要**遍历整个集合**，而且**随着用户增加服务只会越来越慢**。

**建索引**：

```javascript
> db.users.ensureIndex({"username" : 1})
```

- 建索引**可能要几分钟**（取决于机器与集合大小）；**若 `ensureIndex` 几秒不返回，另开一个 shell 跑 `db.currentOp()`**，或**查 mongod 日志**看构建进度。

```javascript
> db.users.find({"username" : "user101"}).explain()
{
    "cursor" : "BtreeCursor username_1",
    "nscanned" : 1, "nscannedObjects" : 1, "n" : 1,
    "millis" : 3, ...
    "indexBounds" : { "username" : [ [ "user101", "user101" ] ] }
}
> db.users.find({username: "user999999"}).explain().millis
1
```

| 对比 | 无索引 | `limit(1)` | 有索引 |
|---|---|---|---|
| `nscanned` | 1,000,000 | 102 | **1** |
| `millis` | 721 | 2 | **3 / 1** |
| 对任意 username | 越靠后越慢 | 越靠后越慢 | **几乎恒定** |

**索引的代价（必背）**：

> [!warning] 每个索引都会拖慢每一次写
> **每加一个索引，每次写（insert / update / delete）都会变慢** —— 因为数据变化时 MongoDB **必须更新所有索引，还要更新文档本身**。
> - **MongoDB 限制每个集合最多 64 个索引**。
> - **一般一个集合上不应超过两三个索引**。
> - **难点变成：判断该给哪些字段建索引**。

**选字段的方法**：

> [!note] 选索引字段的准则
> 通读你的**常见查询**与**需要很快的查询**，从中**找出一组共同的 key**。
> - 上例中常按 `username` 查 → 若这是**高频查询或已成为瓶颈** → 索引 `username` 是好选择。
> - 若这是**罕见查询**，或**只有不关心耗时的管理员才会跑** → 就**不是好的索引选择**。

##### Introduction to Compound Indexes（p84-p89）

- 索引**把值按有序保存** → **按被索引的 key 排序会快得多**；但**只有当该索引是 sort 的前缀时才帮得上忙**。

```javascript
> db.users.find().sort({"age" : 1, "username" : 1})     // 单列 username 索引帮不上忙
> db.users.ensureIndex({"age" : 1, "username" : 1})     // composite / compound index（复合索引）
```

**复合索引长什么样**（p85，按 `{"age" : 1, "username" : 1}` 索引后）：

```
[0, "user100309"] -> 0x0c965148
[0, "user100334"] -> 0xf51f818e
[0, "user100479"] -> 0x00fd7934
...
[0, "user99985" ] -> 0xd246648f
[1, "user100156"] -> 0xf78d5bdd
[1, "user100187"] -> 0x68ab28bd
...
[2, "user100141"] -> 0x3996dd46
```

- **每个索引项含一个 age 和一个 username，并指向文档在磁盘上的位置**（十六进制数，可忽略）。
- **age 严格升序**；**每个 age 内部 username 也升序**（每个 age 大约关联 8,000 个 username）。

**三种最常见的用法（必背）**：

| # | 查询 | 类型 | 索引如何被使用 |
|---|---|---|---|
| ① | `db.users.find({"age" : 21}).sort({"username" : -1})` | **point query（点查询）**：搜单个值（该值可能对应多个文档） | 因为有第二个字段，**结果已经是正确的排序顺序**：MongoDB **从 `{age:21}` 的最后一个匹配项开始，按序遍历索引**即可（`[21, "user999977"] → [21, "user999954"] → ...`）。**极其高效**：直接跳到正确的 age，且**不需要排序** |
| ② | `db.users.find({"age" : {"$gte" : 21, "$lte" : 30}})` | **multi-value query（多值查询）** | MongoDB 用索引第一个 key `age` 返回匹配文档（`[21, ...] → [22, ...] → ... → [30, ...]`）。**一般规律：若 MongoDB 用索引做查询，返回的文档是索引顺序** |
| ③ | `db.users.find({"age" : {"$gte" : 21, "$lte" : 30}}).sort({"username" : 1})` | **多值查询 + 排序** | 索引能匹配条件，**但 username 不是有序返回的**，所以 **MongoDB 必须在内存中排序后再返回** → **通常比上面两种低效** |

> [!note] 排序方向不影响效率
> ① 这类查询里 **sort direction 无所谓**：**MongoDB 可以 comfortably 双向遍历索引**。

**③ 的内存排序上限（必背）**：

```javascript
Mon Oct 29 16:25:26 uncaught exception: error: {
    "$err" : "too much data for sort() with no index.  add an index or specify a smaller limit",
    "code" : 10128
}
```

- **结果超过 32 MB 时 MongoDB 直接报错，拒绝排序这么多数据**。
- 速度取决于**匹配结果多少**：结果少时排序开销小；结果多则慢或**根本跑不出来**。

**③ 的另一种索引：`{"username" : 1, "age" : 1}`（p87）**

- MongoDB **按你想要的返回顺序遍历索引**，同时**用索引里的 `age` 部分挑出匹配文档**：

```
["user0", 69] ["user1", 50] ["user10", 80] ["user100", 48] ...
["user100000", 21] -> 0x73f0b48d
["user100003", 27] -> 0x0078f55f
["user100004", 22] -> 0x5f0d3088
```

- 优点：**不需要巨大的内存排序**；缺点：**必须扫描整个索引**才能找齐所有匹配。
- → **当你用了 `limit` 时，把 sort key 放前面通常是好策略**：MongoDB **扫到几个匹配就能停下来**。

**用 explain() 实测两种索引（p87-p89，本章最重要的实验）**：

| 查询 | 索引 | `nscanned` | `scanAndOrder` | `millis` |
|---|---|---|---|---|
| `find({age:$gte21,$lte30}).sort({username:1})` | **默认选中** `{age:1, username:1}` | **83,484** | **true**（内存排序） | **2,766** |
| 同上，强制 `hint({username:1, age:1})` | `{username:1, age:1}` | **984,434** | **false** | **14,820** |

```javascript
> db.users.find({"age" : {"$gte" : 21, "$lte" : 30}}).sort({"username" : 1}).explain()
{ "cursor" : "BtreeCursor age_1_username_1", "n" : 83484, "nscanned" : 83484,
  "scanAndOrder" : true, "millis" : 2766, "indexBounds" : { "age" : [[21, 30]], "username" : [[{"$minElement":1}, {"$maxElement":1}]] } }
> ... .hint({"username" : 1, "age" : 1}).explain()
{ "cursor" : "BtreeCursor username_1_age_1", "n" : 83484, "nscanned" : 984434, "nscannedObjects" : 83484, "scanAndOrder" : false, "millis" : 14820 }
```

**加上 `limit(1000)` 后，胜负反转（p89，必背）**：

| 索引 | `millis` |
|---|---|
| `hint({age:1, username:1})` | **2,031** |
| `hint({username:1, age:1})` | **181** |

> [!note] 结论一：**必须对应用真正跑的查询（含全部选项）做 `explain()`**
> 第二个查询现在**不到五分之一秒**！而第一个仍徘徊在 2-3 秒。
> **省略任何选项都可能让 `explain()` 的输出产生误导。**

> [!note] 结论二：`{sortKey : 1, queryCriteria : 1}` 是好模式
> **索引模式 `{"sortKey" : 1, "queryCriteria" : 1}` 在应用中通常效果很好**，因为**多数应用并不想要一个查询的所有可能结果，只要前面几条**。
> **而且它扩展性好**，原因在索引的内部组织方式（见下条）。

**Right-balanced index（右平衡索引，p89，必背）**：

- **索引基本是树**：**最小值在最左叶子，最大值在最右叶子**。
- 若 **sortKey 是日期（或任何随时间增长的值）**，那么**从左往右遍历树 ≈ 在时间上向前推进**。
- → **对于更常使用近期数据的应用，MongoDB 只需把树最右边（最新）的分支留在内存里，不必留整棵树**。
- 这种索引叫 **right-balanced（右平衡）**，**只要可能就应该让你的索引右平衡**。
- **`_id` 索引就是右平衡索引的一个例子**。

#### Using Compound Indexes（p89）

##### Choosing key directions（p90）

- 若要在**两个（或更多）条件上排序**，可能需要**让索引 key 方向不同**。
- 例：要按 **age 从小到大（ youngest → oldest）** 且 **username 从 Z 到 A** 排序 → 之前的索引无用（每个 age 组内 username 是 A-Z 升序）。

```javascript
> db.users.ensureIndex({"age" : 1, "username" : -1})
[21, "user999977"] -> 0xe57bf737
[21, "user999954"] -> 0x8bffa512
...
[30, "user999936"] -> 0x7f39a81a
[30, "user100050"] -> 0x223c35b1
```

- **确定方向的办法：直接照抄你的 sort 用的方向**。
- **互逆索引等价**：**`{"age" : 1, "username" : -1}` 与 `{"age" : -1, "username" : 1}` 适用于同样的查询**（每个方向乘 −1）。

> [!warning] 单 key 排序时方向**无关紧要**
> **方向只在多条件排序（multikey sorts）时才有意义**。
> 若只对**单个 key** 排序，MongoDB **一样可以反向读索引**：有 `{"age" : -1}` 的排序 + `{"age" : 1}` 的索引，MongoDB 能优化得**和用 `{"age" : -1}` 索引一样好** → **不要两个都建**！

##### Using covered indexes（p90-p91）

- **通常流程**：用查询找到正确文档 → **顺着指针回表取真正的文档**。
- **若查询只找索引里已包含的字段，就不需要回表取文档** → 该索引**覆盖（covering）了查询**。

| 要点 | 说明 |
|---|---|
| 建议 | **只要可行，优先用覆盖索引，而不是回表** → **可以显著缩小工作集**（尤其与**右平衡索引**结合时） |
| 必要条件 | 用**投影**（见 p54）**不要返回 `_id`**（除非 `_id` 是索引的一部分） |
| 代价 | 可能**要为不查询的字段也建索引** → 需在"查询更快"与"写负担更重"之间权衡 |
| 判定 | 对覆盖查询跑 explain，**`indexOnly` 字段会是 `true`** |

> [!warning] 含数组的字段上的索引**永远无法覆盖查询**
> 由于数组在索引中的存储方式（详见 p95 "Indexing Objects and Arrays"），**即使你把数组字段从返回字段里排除掉，也无法用这样的索引覆盖查询**。

##### Implicit indexes（p91）

- **复合索引可以"一索多用"**，对不同查询表现得像不同索引。
- 若有 `{"age" : 1, "username" : 1}`，则 **`age` 字段的排序方式与你只建 `{"age" : 1}` 时完全相同** → 该复合索引**可以当 `{"age" : 1}` 用**。
- 推广：**若索引有 N 个 key，你就免费得到其任意前缀上的"索引"**。例：`{"a":1,"b":1,"c":1,...,"z":1}` → 等价于同时有 `{"a":1}`、`{"a":1,"b":1}`、`{"a":1,"b":1,"c":1}`……

> [!warning] 只对**前缀**成立，不是任意子集
> 需要 `{"b":1}` 或 `{"a":1,"c":1}` 的查询**不会被优化**：**只有能用索引前缀的查询才能受益**。

##### How $-Operators Use Indexes（p91-p93）

**完全无法用索引的查询**：

| 查询 | 说明 |
|---|---|
| **`$where`** | 无法用索引 |
| **`{"key" : {"$exists" : true}}`** | 无法用索引 |

**能用但效率不高的**：

| 操作符 | 行为 |
|---|---|
| **`$exists : false`** | 若 `x` 上有普通索引，**可以用索引**；但**索引中不存在的字段与 null 字段存储方式相同** → **必须访问每个文档来确认值到底是 null 还是不存在** |
| **sparse index（稀疏索引）** | **既不能用于 `$exists : true`，也不能用于 `$exists : false`** |
| **`$ne`** | **能用索引但用得很差**：必须查看**除 `$ne` 指定值以外的所有索引项** → **基本要扫整个索引** |
| **`$not`** | **有时能用索引，但常常不知道怎么用**。能反转**基本范围**（`{"key" : {"$lt" : 7}}` → `{"key" : {"$gte" : 7}}`）和**正则**；**其他大多数 `$not` 查询会退化为全表扫描** |
| **`$nin`** | **总是使用全表扫描** |

**`$ne` 的索引边界示例（p92）**：

```javascript
> db.example.find({"i" : {"$ne" : 3}}).explain()
{ "cursor" : "BtreeCursor i_1 multi", "indexBounds" : { "i" : [ [ {"$minElement":1}, 3 ], [ 3, {"$maxElement":1} ] ] } }
```

- 即**看所有小于 3 的索引项 + 大于 3 的索引项**。**只有当集合中很大一片就是 3 时这才高效**，否则几乎要检查全部。

> [!tip] 通用优化套路（原文给出）
> 一般规律：**否定（negation）是低效的**。若你需要快速执行这类查询，**看看能不能再加一个能用索引的子句**，**先把结果集过滤到少量文档**，MongoDB 再去对它们做非索引匹配。
> ```javascript
> > db.users.find({"birthday" : {"$exists" : false}, "_id" : {"$lt" : march20Id}})
> ```
> （已知应用从 3 月 20 日才开始加 birthday 字段 → 用 `_id` 范围把范围缩到那天之前。）
>
> **查询中字段的顺序无关紧要**：MongoDB **无论顺序如何都能找出哪些字段可用索引**。

##### Ranges（p93-p94）

> [!note] 设计复合索引的黄金法则（必背）
> **把用于精确匹配的字段放前面**（如 `"x" : "foo"`），**把用于范围的字段放后面**（如 `"y" : {"$gt" : 3, "$lt" : 5}`）。
> 这样查询可以**先为第一个索引 key 找到精确值，再在其中搜索第二个索引范围**。

```javascript
> db.users.find({"age" : 47, "username" : {"$gt" : "user5", "$lt" : "user8"}}).explain()
// 用 {age:1, username:1}：
{ "cursor" : "BtreeCursor age_1_username_1", "n" : 2788, "nscanned" : 2788,
  "indexBounds" : { "age" : [[47, 47]], "username" : [["user5", "user8"]] } }
// 用 {username:1, age:1}：
{ "cursor" : "BtreeCursor username_1_age_1", "n" : 2788, "nscanned" : 319499 }
```

- 前者：**直接定位到 `age : 47`，再在其中搜 user5~user8** → `nscanned = 2788`。
- 后者：必须**查看 user5~user8 之间的所有用户再挑出 age=47** → `nscanned = 319499`（**前者的 100 多倍**）。

> [!warning] 查询里用两个范围基本总会逼出这种低效计划。

##### OR queries（p94-p95）

> [!warning] 截至写作时，**MongoDB 每个查询只能用一个索引**
> 建了 `{x:1}` 和 `{y:1}` 两个索引，再查 `{"x" : 123, "y" : 456}` → **MongoDB 只用其中一个，不会两个都用**。
> **唯一例外是 `$or`**：**`$or` 的每个子句可以用一个索引**，因为 **`$or` 实际执行两次查询然后合并结果**。

```javascript
> db.foo.find({"$or" : [{"x" : 123}, {"y" : 456}]}).explain()
{ "clauses" : [ { "cursor" : "BtreeCursor x_1", "n" : 1, "nscanned" : 1, ... },
                { "cursor" : "BtreeCursor y_1", "n" : 1, "nscanned" : 1, ... } ],
  "n" : 2, "nscanned" : 2, "millis" : 0 }
```

- 这个 explain **就是两个独立查询的聚合体**。

> [!note] 结论与注意事项
> 1. **一般"做两次查询再合并结果"远不如"做一次查询"高效** → **只要可能，优先用 `$in` 而不是 `$or`**。
> 2. 必须用 `$or` 时记住：**MongoDB 需要过一遍两个查询的结果并去重**（匹配了多个 `$or` 子句的文档）。
> 3. **`$in` 查询无法控制返回文档的顺序**（除非排序）：`{"x" : [1, 2, 3]}` 与 `{"x" : [3, 2, 1]}` **返回顺序相同**。

#### Indexing Objects and Arrays（p95-p97）

MongoDB 允许**探进文档内部**，对**嵌套字段和数组**建索引。内嵌对象和数组字段**都能与顶层字段组合成复合索引**，虽然有些特殊之处，**但多数行为与普通索引字段一致**。

##### Indexing embedded docs（p96）

```javascript
{
    "username" : "sid",
    "loc" : { "ip" : "1.2.3.4", "city" : "Springfield", "state" : "NY" }
}
> db.users.ensureIndex({"loc.city" : 1})
```

- 想多深就多深：**你可以索引 `x.y.z.w.a.b.c`**，以此类推。

> [!warning] 索引"整个内嵌文档"与索引"其中某个字段"行为**截然不同**
> - 索引 `loc.city` → 加速 `db.users.find({"loc.city" : "Shelbyville"})` 这类查询。
> - 索引 **`loc` 本身** → **只对"查询整个子文档"的查询有帮助**，且**字段顺序必须正确**：
>   ```javascript
>   db.users.find({"loc" : {"ip" : "123.456.789.000", "city" : "Shelbyville", "state" : "NY"}})
>   ```
>   **它无法用于 `db.users.find({"loc.city" : "Shelbyville"})`**。

##### Indexing arrays（p96-p97）

```javascript
> db.blog.ensureIndex({"comments.date" : 1})     // 为能快速找出"最近被评论"的博文
```

| 要点 | 说明 |
|---|---|
| **索引数组 = 为数组的每个元素建一个索引项** | 一篇有 **20 条评论**的博文 → **20 个索引项** |
| **代价** | **数组索引比单值索引贵**：一次 insert/update/remove **可能要更新每一个数组索引项**（**可能数千个**） |
| **不能把整个数组当单一实体索引** | 索引一个数组字段 = 索引**每个元素**，**不是数组本身**（与上面的 `loc` 不同） |
| **索引项不保留位置概念** | **不能**用索引来查"特定数组元素"，如 `comments.4` |
| **可以索引某个具体下标** | `db.blog.ensureIndex({"comments.10.votes": 1})` —— 但**只对"恰好查第 11 个元素"（0-based）的查询有用** |

> [!warning] 一条索引项里**只能有一个字段来自数组**
> 这是为了**避免多 multikey 索引导致的索引项爆炸**：若两个字段都是数组，**每一对可能的元素组合都得建索引**，索引变成每文档 **n×m** 项。
> ```javascript
> > // x is an array - legal
> > db.multi.insert({"x" : [1, 2, 3], "y" : 1})
> > // y is an array - still legal
> > db.multi.insert({"x" : 1, "y" : [4, 5, 6]})
> > // x and y are arrays - illegal!
> > db.multi.insert({"x" : [1, 2, 3], "y" : [4, 5, 6]})
> cannot index parallel arrays [y] [x]
> ```
> 若真要索引最后这个例子，得为 `{"x":1,"y":4}`、`{"x":1,"y":5}`…`{"x":3,"y":6}` **共 9 项**（而这数组才 3 个元素长）。

##### Multikey index implications（p97）

- **任何文档的被索引 key 是数组时，该索引立即被标记为 multikey**（多键索引）。
- 判断方法：explain 输出里 **`isMultikey` 为 `true`**。
- **一旦被标记为 multikey，就永远无法取消标记** —— **即使把所有含数组的文档都删掉也一样**。**唯一恢复办法是删除并重建索引**。
- **multikey 索引可能比非 multikey 略慢**：**多个索引项可能指向同一个文档**，MongoDB **返回前可能需要做去重（de-duping）**。

#### Index Cardinality（p98）

**基数（cardinality）= 一个字段在集合中有多少个不同的值**。

| 基数 | 例子 |
|---|---|
| **很低** | `gender`、`newsletter opt-out`（只有 2 个可能值） |
| **很高** | `username`、`email`（每个文档一个唯一值） |
| 中等 | `age`、`zip code` |

> [!note] 核心结论
> **一般字段基数越高，该字段上的索引越有帮助** —— 因为**索引能把搜索空间迅速收窄到很小的结果集**；低基数字段的索引**无法排除掉那么多可能的匹配**。
> - 例：索引 `gender`，找"叫 Susan 的女性" → 只能**先收窄约 50%**，再逐个文档查 `name`。
> - 反之索引 `name` → **立刻收窄到"叫 Susan 的极小一部分用户"**，再回表检查 gender。
>
> **经验法则：尽量在高基数 key 上建索引；复合索引里至少要把高基数 key 放在低基数 key 前面。**

#### Using explain() and hint()（p98-p101）

- `explain()` 是**诊断慢查询最重要的工具之一**。
- 用法：**加在查询最后**（像 `sort()`/`limit()` 那样，**但 `explain()` 必须是最后一个调用**）。

**两种最常见的输出类型**：**走索引的** 与 **不走索引的**（特殊索引类型的计划略有不同，但大多数字段相似；**分片返回的是多个 explain() 的聚合体**，见第 13 章）。

| 判定 | cursor 类型 |
|---|---|
| **没用索引** | **`BasicCursor`** |
| **用了索引** | 多数是 **`BtreeCursor`**（地理空间等特殊索引用自己的 cursor 类型） |

**完整字段释义（p99-p101，必背）**：

```javascript
> db.users.find({"age" : 42}).explain()
{
    "cursor" : "BtreeCursor age_1_username_1",
    "isMultiKey" : false,
    "n" : 8332,
    "nscannedObjects" : 8332,
    "nscanned" : 8332,
    "nscannedObjectsAllPlans" : 8332,
    "nscannedAllPlans" : 8332,
    "scanAndOrder" : false,
    "indexOnly" : false,
    "nYields" : 0,
    "nChunkSkips" : 0,
    "millis" : 91,
    "indexBounds" : {
        "age" : [ [ 42, 42 ] ],
        "username" : [ [ {"$minElement" : 1}, {"$maxElement" : 1} ] ]
    },
    "server" : "ubuntu:27017"
}
```

| 字段 | 含义 |
|---|---|
| **`cursor`** | `BtreeCursor` = 用了索引，这里是 `{age:1, username:1}`。还可能看到 **`reverse`**（反向遍历索引，如为排序）或 **`multi`**（用了 multikey 索引） |
| **`isMultiKey`** | 是否用了 multikey 索引 |
| **`n`** | **查询返回的文档数** —— **不反映 MongoDB 做了多少工作** |
| **`nscannedObjects`** | **MongoDB 顺着索引指针去磁盘取真实文档的次数**。若查询含**不在索引中的条件**，或**要返回不在索引中的字段**，MongoDB **必须对每个索引项都去查一次文档** |
| **`nscanned`** | **若用了索引 = 查看的索引项数**；**若是全表扫描 = 检查的文档数** |
| **`scanAndOrder`** | 是否**必须在内存中排序**（一般很慢，且受结果数量限制） |
| **`indexOnly`** | 是否**只用索引项就满足了查询**（覆盖索引，见 p90）。上例 `nscanned == n` 说明全靠索引找到匹配，但要返回文档的所有字段而索引只有 age/username → 未覆盖；**把第二个参数改成 `{"_id" : 0, "age" : 1, "username" : 1}` 就能覆盖，`indexOnly` 变 `true`** |
| **`nYields`** | 查询**让出（暂停）以放行写请求的次数**。有写在等待时，查询会周期性释放锁让写先走 |
| **`millis`** | 数据库执行查询的**毫秒数**（**从服务器收到请求到发出响应**）。⚠️ **若 MongoDB 试了多个查询计划，`millis` 反映的是所有计划跑完的总时间，而非被选中的那个** |
| **`indexBounds`** | **描述索引如何被使用，给出被遍历的索引范围**。上例第一个子句是精确匹配 → 索引只需看 `42`；第二个索引 key 是自由变量 → 在 `age:42` 内查找 **负无穷（`$minElement:1`）到正无穷（`$maxElement:1`）** |

**优化器如何挑索引（p101）**：

```javascript
> db.c.find({age : {$gt : 10}, username : "sally"}).explain()
{ "cursor" : "BtreeCursor username_1_age_1", "indexBounds" : [[{"username":"sally","age":10},{"username":"sally","age":1.7976931348623157e+308}]], "nscanned" : 13, "millis" : 5 }
> db.c.find({"age" : 14, "username" : /.*/}).explain()
{ "cursor" : "BtreeCursor age_1_username_1 multi", ..., "nscanned" : 2, "millis" : 2 }
```

- **username 精确 + age 范围** → 选 `{username:1, age:1}`，**把查询条件反过来用**。
- **age 精确 + username 范围** → 选 `{age:1, username:1}`。

**`hint()` 强制使用某索引**：

```javascript
> db.c.find({"age" : 14, "username" : /.*/}).hint({"username" : 1, "age" : 1})
```

> [!warning] 用 hint 之前必须先 explain
> 如果发现 MongoDB 用的索引不是你想要的，可以用 `hint()` 强制。
> **但部署前一定要对 hint 过的查询再跑一次 `explain()`** —— **若你强迫 MongoDB 在一个它不会用索引的查询上用索引，结果可能比不用索引还慢**。

#### The Query Optimizer（p102）

> [!note] MongoDB 查询优化器的独特工作方式（必背）
> 1. **若某个索引与查询精确匹配**（查 `x` 且有 `x` 上的索引）→ **直接用它**。
> 2. 否则可能有几个索引都还行 → MongoDB **挑出一部分可能的索引**，**用每个计划并行跑一次查询**。
> 3. **第一个返回 100 个结果的计划是"赢家"**，其余计划的执行被中止。
> 4. 该计划**被缓存**，之后**同一查询一直用它**，**直到集合发生一定量的 churn**。
> 5. 重新竞速的触发条件：**集合自上次评估后变化达到一定程度**、**创建索引后**、或**每 1,000 次查询**。
> 6. `explain()` 输出里的 **`allPlans`** 字段显示**查询尝试跑过的每个计划**。

#### When Not to Index（p102-p103）

- 索引**最擅长取小子集**；**有些查询不用索引反而更快**。
- **需要取的集合比例越大，索引效率越低**，因为**用索引要两次查找**：**① 看索引项 ② 顺着指针找到文档**；而**全表扫描只要一次**（直接看文档）。

> [!warning] 最坏情况
> **返回集合中全部文档**时，用索引**查找次数是两倍**，**通常显著慢于全表扫描**。

- **没有硬性规则**，取决于**数据大小、索引大小、文档大小、平均结果集大小**（表 5-1）。

**表 5-1：影响索引有效性的属性**（p103）：

| 索引通常有效 | 全表扫描通常有效 |
|---|---|
| **大集合** | **小集合** |
| **大文档** | **小文档** |
| **高选择性查询** | **非选择性查询** |

> [!note] 经验法则
> **如果查询返回集合的 30% 或更多，就该开始比较"索引 vs 全表扫描"哪个更快**。
> **但这个数字可能在 2% 到 60% 之间浮动。**

**案例：分析系统（p103）**

```javascript
> db.entries.find({"created_at" : {"$lt" : hourAgo}})
```

- 刚上线时结果集很小 → 秒回；**几周后数据变多**；**一个月后这个查询已经太慢**。
- 对大多数应用，这**大概是个"错的"查询** —— 你真的想要一个返回大部分数据集的查询吗？**大多数应用（尤其大数据集）不需要**。
- **但确实有正当场景**要取大部分/全部数据：**导出到报表系统**、**跑批处理任务**。

**强制全表扫描**：

```javascript
> db.entries.find({"created_at" : {"$lt" : hourAgo}}).hint({"$natural" : 1})
```

- **`$natural` 在 sort 中表示磁盘上的顺序**（详见第 109 页 "Capped Collections"），**`$natural` 会强制 MongoDB 做全表扫描**。
- **副作用**：按 `$natural` 排序**给出的是磁盘顺序**。
  - 对**活跃集合**这通常**没有意义**：文档 grow/shrink 会被搬动，新文档还会被写进别人留下的"洞"里。
  - 但对 **insert-only 的负载**，`$natural` **可用于取最新（或最早）的文档**。

#### Types of Indexes（p104）

> [!tip] 本章定位
> 建索引时可指定若干选项改变其行为。**最常见的几种变体**在本节；**更高级/特殊场景的选项在第 6 章**。

##### Unique Indexes（p104）

```javascript
> db.users.ensureIndex({"username" : 1}, {"unique" : true})
> db.users.insert({username: "bob"})
> db.users.insert({username: "bob"})
E11000 duplicate key error index: test.users.$username_1  dup key: { : "bob" }
```

- 唯一索引**保证每个值在索引中最多出现一次**；上例只有第一个 bob 被存下。

> [!warning] 抛重复键异常并不高效
> **抛 duplicate key exception 效率不高** → **唯一约束只应用于"偶尔出现重复"的场景**，而**不要用来每秒过滤成千上万的重复**。

- **`_id` 上的索引就是一个唯一索引**（你可能已经熟悉）：**创建集合时自动创建**，是**普通唯一索引**，**唯一区别是不能像其他唯一索引那样被 drop**。

**缺失字段 = null（p104 侧栏，必背）**：

> [!warning] 唯一索引把"字段不存在"当作 null
> key 不存在时，索引**把该文档的值存为 null** → **若你建了唯一索引，然后插入多个"缺这个字段"的文档，插入会失败**（因为已经有值为 null 的文档了）。
> 解决办法见 **稀疏索引（p106）**。

**索引项大小限制（p104，非常隐蔽的坑）**：

> [!warning] 超过大小的字段**根本不会被索引**
> **索引桶（index bucket）大小有限**，**索引项超出就直接不包含在索引里** → **该文档对使用该索引的查询"不可见"**，很容易造成困惑。
> - **所有字段必须小于 1024 bytes 才会被纳入索引**。
> - **MongoDB 不会返回任何错误或警告**。
> - 后果：**长于 8 KB 的 key 不受唯一索引约束** —— 你可以插入多个相同的 8 KB 字符串。

##### Compound unique indexes（p105）

- **单个 key 可以有重复值**，但**索引项中各 key 的值组合**最多只能出现一次。

```javascript
> db.users.ensureIndex({"username" : 1, "age" : 1})   // 复合唯一
> db.users.insert({"username" : "bob"})               // 合法
> db.users.insert({"username" : "bob", "age" : 23})   // 合法
> db.users.insert({"fred", "age" : 23})               // 合法
```

- **GridFS 用的就是复合唯一索引**：存文件内容的集合上有 `{"files_id" : 1, "n" : 1}` 唯一索引 → 允许同一个 `files_id` 下 `n` 为 1、2、3、4……

##### Dropping duplicates（p105）

```javascript
> db.users.ensureIndex({"age" : 1}, {"unique" : true})
E11000 duplicate key error index: test.users.$age_1  dup key: { : 12 }
```

- **在已有集合上建唯一索引，只要有重复值就会构建失败**。
- **通常做法**：**先处理数据**（**聚合框架能帮忙**），找出重复在哪、打算怎么办。

> [!warning] `dropDups` 是极端选项，慎用
> ```javascript
> > db.people.ensureIndex({"username" : 1}, {"unique" : true, "dropDups" : true})
> ```
> `dropDups` 会**保留找到的第一个文档，删除后续所有重复值文档**，强制完成唯一索引构建。
> 但**你无法控制删掉哪些、保留哪些**，**MongoDB 也不会告诉你删了哪些（如果有）**。
> **原文直白警告：If your data is of any importance, do not use "dropDups".**

##### Sparse Indexes（p106）

- 场景：**字段可有可无，但一旦存在就必须唯一** → **`unique` + `sparse` 组合**。

```javascript
> db.ensureIndex({"email" : 1}, {"unique" : true, "sparse" : true})
```

- **稀疏索引不必唯一**：不加 `unique` 即可建非唯一稀疏索引。

> [!warning] 概念辨析：**MongoDB 的 sparse 与关系型数据库的 sparse 完全不同**
> **MongoDB 的稀疏索引基本就是"不必把每个文档都作为索引项包含进来"的索引**。

**稀疏索引会让同一查询返回不同结果（p106，必背）**：

```javascript
> db.foo.find()
{ "_id" : 0 }
{ "_id" : 1, "x" : 1 }
{ "_id" : 2, "x" : 2 }
{ "_id" : 3, "x" : 3 }

> db.foo.find({"x" : {"$ne" : 2}})          // 建索引前
{ "_id" : 0 } { "_id" : 1, "x" : 1 } { "_id" : 3, "x" : 3 }

// 在 x 上建稀疏索引后，{"_id" : 0} 不含 x → 不在索引中
> db.foo.find({"x" : {"$ne" : 2}})          // 建索引后：走索引，_id:0 消失！
{ "_id" : 1, "x" : 1 } { "_id" : 3, "x" : 3 }
```

- **解法**：需要含缺失字段的文档时，**用 `hint()` 强制全表扫描**。

#### Index Administration（p107）

- 用 `ensureIndex` 建索引，**每个集合只需创建一次**；**重复创建同一索引什么都不会发生**。
- **所有索引信息存在 `system.indexes` 集合**中。这是**保留集合**：**不能修改其文档、不能删除其文档**，**只能通过 `ensureIndex` 和 `dropIndexes` 命令操作**。

```javascript
> db.foo.getIndexes()
[
    { "v" : 1, "key" : { "_id" : 1 },       "ns" : "test.foo", "name" : "_id_" },
    { "v" : 1, "key" : { "y" : 1 },         "ns" : "test.foo", "name" : "y_1" },
    { "v" : 1, "key" : { "x" : 1, "y" : 1 },"ns" : "test.foo", "name" : "x_1_y_1" }
]
```

| 字段 | 要点 |
|---|---|
| **`key`** | 用于 **`hint`、`max`、`min`** 及其他必须指定索引的地方。**字段顺序在这里是敏感的**：`{x:1,y:1}` ≠ `{y:1,x:1}` |
| **`name`** | 作为**很多管理型索引操作（如 `dropIndex`）的标识符** |
| **`v`** | 内部**索引版本**。⚠️ **任何没有 `"v" : 1` 字段的索引都是用更旧、更低效的格式存储的** → **确保至少跑 MongoDB 2.0，然后删掉重建来升级** |
| 是否 multikey | **不在 spec 里标明**（只能通过 explain 的 `isMultiKey` 看） |

##### Identifying Indexes（p108）

- **默认命名规则**：`keyname1_dir1_keyname2_dir2_..._keynameN_dirN`（`dirX` 为 `1` 或 `-1`）。
- **key 多时名字会很难看** → 可**自定义名字**：

```javascript
> db.foo.ensureIndex({"a" : 1, "b" : 1, "c" : 1, ..., "z" : 1}, {"name" : "alphabet"})
```

- **索引名有字符数限制**，复杂索引**可能需要自定义名字**才能创建。
- **调用 `getLastError` 可查看索引创建是否成功 / 为何失败**。

##### Changing Indexes（p108）

```javascript
> db.people.dropIndex("x_1_y_1")
{ "nIndexesWas" : 3, "ok" : 1 }
```

- 用**索引描述里的 `name` 字段**指定要删哪个索引。

> [!warning] 建索引会阻塞读写（p108，生产必知）
> **构建新索引耗时且耗资源**。默认 MongoDB **尽可能快地构建索引**，并**阻塞该数据库上的所有读写，直到构建完成**。
> - 想让数据库**仍对读写有一定响应** → 用 **`background` 选项**：索引构建**会不时让位给其他操作**。
> - 但**仍可能对应用造成严重影响**（详见 p222 "Building Indexes"），且 **background 索引构建比 foreground 慢得多**。
> - **若可以选择**：**在已有文档上建索引，比"先建索引再插全部文档"略快**。
> - 更多关于建索引的运维内容见**第 18 章**。

---

### 第 6 章 Special Index and Collection Types（p109）

> [!abstract] 本章主线
> 五种"特殊装备"，每一种都对应一类具体需求：
> | 类型 | 解决什么 |
> |---|---|
> | **Capped collections** | 队列型数据（日志） |
> | **TTL indexes** | 缓存（session）自动过期 |
> | **Full-text indexes** | 简单的字符串搜索 |
> | **Geospatial indexes** | 2D 与球面几何 |
> | **GridFS** | 存大文件 |

#### Capped Collections（p109-p110）

- **普通集合**是**动态创建**、**自动增长**的；**capped 集合**必须**预先创建**且**大小固定**。

> [!info] 建议复习原书图表：第 109-110 页 - 图 6-1 / 图 6-2
> 核心结论：**capped 集合 = 环形队列（circular queue）**——图 6-1 是新文档插到队列尾部，图 6-2 是**队列满时最老的文档被删掉、新文档顶替其位置**。
> 因此 **capped 集合会随新文档插入自动 age-out（淘汰最老的文档）**。

**被禁止的操作**：

| 禁止 | 原因 |
|---|---|
| **不能删除文档**（除自动 age-out） | 通过禁止这两类操作，**保证 capped 集合中的文档按插入顺序存储**，且**不需要为空闲空间维护 free list** |
| **禁止会导致文档变大的更新** | 同上 |

**其他特性**：

| 特性 | 说明 |
|---|---|
| 访问模式不同 | **数据在一块固定磁盘区域上顺序写入** → **在机械盘上写往往很快**，**尤其如果能给它独占一块盘**（不被其他集合的随机写"打断"） |
| **不能被分片** | — |
| 典型用途 | **日志**。缺点是**不够灵活**：**除了创建时设定大小，你无法控制数据何时老化淘汰** |

##### Creating Capped Collections（p111）

```javascript
> db.createCollection("my_collection", {"capped" : true, "size" : 100000});
{ "ok" : true }
> db.createCollection("my_collection2", {"capped" : true, "size" : 100000, "max" : 100});
{ "ok" : true }
```

- 与普通集合不同，**capped 集合必须在使用前显式创建**（用 `create` 命令，shell 里即 `createCollection`）。
- `size` = **固定字节数**；`max` = **文档数上限**（例如"只保留最新的 10 条新闻"或"限制用户 1000 条"）。

> [!warning] 三条硬约束
> 1. **capped 集合创建后不能更改**（要改属性必须 **drop 后重建**）→ 创建大集合前**必须仔细想好大小**。
> 2. **限制文档数时必须同时指定 `size`**。
> 3. **age-out 按"哪个限制先到"触发**：既不能超过 `max` 个文档，也不能超过 `size` 字节。

**把普通集合转成 capped**：

```javascript
> db.runCommand({"convertToCapped" : "test", "size" : 10000});
{ "ok" : true }
```

- **没有办法"uncap"一个 capped 集合**（除了 drop 掉它）。

##### Sorting Au Naturel（p112）

- **natural sort（自然排序）= 按文档在磁盘上出现的顺序返回**。

> [!info] 建议复习原书图表：第 112-113 页 - 图 6-3 / 图 6-4
> 核心结论：**对大多数集合，自然排序没啥用（文档会到处搬）；但 capped 集合的文档始终保持插入顺序 → 自然顺序 == 插入顺序**。
> 图 6-3 = `{"$natural" : 1}`（最老 → 最新），图 6-4 = `{"$natural" : -1}`（最新 → 最老）。

```javascript
> db.my_collection.find().sort({"$natural" : -1})
```

##### Tailable Cursors（p113）

- **tailable cursor（可尾随游标）= 结果耗尽时不关闭的特殊游标**，灵感来自 **`tail -f`** 命令。
- **只能用在上 capped 集合上**（因为**普通集合不跟踪插入顺序**）。
- **典型用途**：把 capped 集合当"工作队列"，**文档一插入就处理**。

> [!warning] tailable cursor 会超时，代码必须能重新查询
> **10 分钟无结果后 tailable cursor 会超时**，因此**必须包含"若它死了就重新查询集合"的逻辑**。
> **mongo shell 不支持 tailable cursor**。PHP 示例：

```php
$cursor = $collection->find()->tailable();
while (true) {
    if (!$cursor->hasNext()) {
        if ($cursor->dead()) {
            break;
        }
        sleep(1);
    }
    else {
        while ($cursor->hasNext()) {
            do_stuff($cursor->getNext());
        }
    }
}
```

- 游标会**处理结果或等待新结果**，**直到游标死亡**（**10 分钟无插入**，或**有人 kill 掉该查询操作**）。

##### No-_id Collections（p113-p114）

- **默认每个集合都有 `_id` 索引**；可在 `createCollection` 时设 **`autoIndexId : false`** 关掉。
- **不推荐**，但**对"只插入"的集合能带来一点速度提升**。

> [!warning] 致命后果：无 `_id` 索引的集合**永远无法复制**
> **复制要求每个集合都有 `_id` 索引**（复制必须能唯一标识集合中的每个文档）。
>
> **2.2 之前的 capped 集合默认没有 `_id` 索引**（除非显式 `autoIndexId : true`）。处理"老" capped 集合时：
> 1. **确保应用会填 `_id` 字段**（多数 driver 自动做）；
> 2. 再用 `ensureIndex` 建 `_id` 索引。
> 3. **记得把 `_id` 索引建成 unique 的**。
> 4. **务必先演练再上生产** —— **与其他索引不同，`_id` 索引创建后不能删除**，**必须一次做对**；做错了只能 **drop 集合重建**。

#### Time-To-Live Indexes（p114-p115）

- **TTL 索引**给**每个文档**设超时：文档**达到预设年龄就被删除**。适合**缓存类问题（如 session 存储）**。

```javascript
> // 24-hour timeout
> db.foo.ensureIndex({"lastUpdated" : 1}, {"expireAfterSecs" : 60*60*24})
```

| 要点 | 说明 |
|---|---|
| 触发条件 | 文档的 `lastUpdated` **存在且是 date 类型**时，**服务器时间超过文档时间 `expireAfterSecs` 秒**就删除该文档 |
| 保活 | **只要有活动就把 `lastUpdated` 更新为当前时间**，这样活跃 session 不会被删 |
| **清理频率** | **MongoDB 每分钟清扫一次 TTL 索引** → **不要依赖秒级精度** |
| 修改过期时间 | `db.runCommand({"collMod" : "someapp.cache", "expireAfterSecs" : 3600})` |
| 数量与形态 | **一个集合可以有多个 TTL 索引**；**不能是复合索引**，但**可当"普通"索引用于排序和查询优化** |

#### Full-Text Indexes（p115-p119）

- 之前的字符串查询手段是**精确匹配**和**正则**，两者都有局限：**在大段文本里搜正则很慢**，且**难以处理语言问题**（如 `entry` 应匹配 `entries`）。
- 全文索引提供：**快速文本搜索** + **内置多语言词干还原（stemming）和停用词（stop words）**。

> [!warning] 全文索引是"重型"索引（原文四条警告，必背）
> 1. **所有索引创建都很贵，全文索引尤其重**。在**繁忙集合上建全文索引会让 MongoDB 过载** → **必须离线建，或在性能无所谓的时段建**。
> 2. **警惕创建放不进 RAM 的全文索引**（除非你有 SSD）。→ 见第 18 章"如何把建索引对应用的影响降到最低"。
> 3. **写性能损失比普通索引更严重**：**所有字符串都要被切分、词干还原，并存在好几处**。**分片时会拖慢数据迁移**：**文本迁移到新 shard 时必须全部重建索引**。
> 4. **截至写作时全文索引是"experimental"（实验性）特性，必须显式开启**：
> ```bash
> mongod --setParameter textSearchEnabled=true
> ```
> ```javascript
> > db.adminCommand({"setParameter" : 1, "textSearchEnabled" : true})
> ```

**基本用法（Hacker News JSON API 示例）**：

```javascript
> db.hn.ensureIndex({"title" : "text"})
> db.runCommand({"text" : "hn", "search" : "ask hn"})
{
    "queryDebugString" : "ask|hn||||||",
    "language" : "english",
    "results" : [
        { "score" : 2.25,   "obj" : { "_id" : ObjectId("50dcab296803fa7e4f000011"), "title" : "Ask HN: Most valuable skills you have?", ... } },
        { "score" : 0.5625, "obj" : { "_id" : ObjectId("50dcab296803fa7e4f000001"), "title" : "Show HN: How I turned an old book...", ... } },
        { "score" : 0.5555555555555556, "obj" : { "_id" : ObjectId("50dcab296803fa7e4f000010"), "title" : "Show HN: ShotBlocker - iOS Screenshot detector...", ... } }
    ],
    "stats" : { "nscanned" : 4, "nscannedObjects" : 0, "n" : 3, "timeMicros" : 89 },
    "ok" : 1
}
```

| 要点 | 说明 |
|---|---|
| 语法 | **必须用 `text` 命令**（截至写作时，**全文索引无法配合"普通"查询使用**） |
| 结果排序 | **按相关性递减**返回；每条结果前的 **`score`** 描述匹配程度 |
| 大小写 | **[a-zA-Z] 范围内大小写不敏感**；全文索引用 **`toLower`** 转小写，**而 `toLower` 是 locale 相关的** → **其他语言的用户可能发现 MongoDB 的大小写敏感性不可预测**。更好的 collation 支持在开发中 |

**多字段与权重（p117）**：

```javascript
> db.blobs.ensureIndex({"title" : "text", "desc" : "text", "author" : "text"})
> db.hn.ensureIndex({"title" : "text", "desc" : "text", "author" : "text"},
... {"weights" : {"title" : 3, "author" : 2}})
```

| 要点 | 说明 |
|---|---|
| 只索引字符串 | **全文索引只索引字符串数据**，其他类型被忽略、不入索引 |
| 数量限制 | **每个集合只允许一个全文索引**，但**可包含多个字段** |
| 字段平等 | **与普通 multikey 索引不同（那里 key 有顺序），全文索引各字段被平等对待** |
| 权重 | **默认权重 1，可用范围 1 到 10 亿**。上例 title 最重，其次 author，desc 未列出 → 默认 1 |
| **权重不可改** | **创建后无法改字段权重**（除非删索引重建）→ **应先用样本数据集调权重** |
| **`$**`** | **给所有字符串字段建全文索引**：`db.blobs.ensureIndex({"$**" : "text"})` —— **不仅索引所有顶层字符串字段，还会搜索内嵌文档和数组中的字符串字段**。`$**` 也可给权重（此时字段列表可随便写，如上例 `"whatever"`） |

##### Search Syntax（p118）

| 语法 | 含义 | 示例 |
|---|---|---|
| 默认 | **所有词的 OR**（"ask OR hn"），**这是最高效的全文查询方式** | `{"text" : "hn", "search" : "ask hn"}` |
| **引号** | **精确短语搜索** | `{"text": "hn", "search": "\"ask hn\""}` |
| 混合 | 一部分精确、一部分可选 | `{"text": "hn", "search": "\"ask hn\" ipod"}` → 精确匹配 "ask hn" 且可选 "ipod" |
| **`-` 前缀** | **NOT（排除某词）** | `{"text": "hn", "search": "-startup vc"}` → 匹配 vc 且不含 startup |

> [!note] 精确短语更慢
> **比 OR 型匹配慢**，因为 **MongoDB 先做 OR 匹配，再对文档做后处理以确保它们同时也是 AND 匹配**。
> （实测：OR 型 `timeMicros : 89`、`n : 3`；精确短语 `timeMicros : 20392`、`n : 1`。）

##### Full-Text Search Optimization（p119）

| 手法 | 示例 | 效果 |
|---|---|---|
| **前缀分区（partitioning）** | `db.blog.ensureIndex({"date" : 1, "post" : "text"})` | 把全文索引**按 `date` 拆成几棵更小的树** → 某个日期内的全文搜索快得多 |
| **后缀覆盖** | `db.blog.ensureIndex({"post" : "text", "author" : 1})` | 若只返回 `author` 和 `post` 字段，可用索引**覆盖查询** |
| **两者结合** | `db.blog.ensureIndex({"date" : 1, "post" : "text", "author" : 1})` | — |

> [!warning] 两条限制
> 1. **前缀或后缀字段不能用 multikey 字段**。
> 2. **创建全文索引会自动在该集合上启用 `usePowerOf2Sizes`**（控制空间分配），**不要关掉它**，因为它**应该能提升写速度**。

##### Searching in Other Languages（p119）

- 插入文档（或首次创建索引）时，MongoDB **查看索引字段并对每个词做词干还原**。不同语言词干规则不同 → **必须指定索引/文档的语言**。
- **`default_language` 选项，默认 `"english"`**。

```javascript
> db.users.ensureIndex({"profil" : "text", "intérêts" : "text"}, {"default_language" : "french"})
> db.users.insert({"username" : "swedishChef", "profile" : "Bork de bork", language : "swedish"})
```

- 也可以**在每篇文档上用 `language` 字段**逐文档指定词干语言。

#### Geospatial Indexing（p120）

两种最常用的地理空间索引：

| 类型 | 适用 |
|---|---|
| **`2dsphere`** | **地球表面类型的地图** |
| **`2d`** | **平面地图**（以及**时间序列数据**） |

**GeoJSON 格式（`2dsphere`）**：

```javascript
// 点：两元素数组 [longitude, latitude]
{ "name" : "New York City", "loc" : { "type" : "Point", "coordinates" : [50, 2] } }
// 线：点的数组
{ "name" : "Hudson River", "loc" : { "type" : "Line", "coordinates" : [[0,1], [0,2], [1,2]] } }
// 多边形：同样是点的数组，只是 type 不同
{ "name" : "New England", "loc" : { "type" : "Polygon", "coordinates" : [[0,1], [0,2], [1,2]] } }
> db.world.ensureIndex({"loc" : "2dsphere"})
```

- **`loc` 字段叫什么名字都行**，但**其子对象里的字段名由 GeoJSON 规定，不能改**。

##### Types of Geospatial Queries（p120-p121）

查询时把要找的东西写成 **GeoJSON 对象**：`{"$geometry" : geoJsonDesc}`。

```javascript
> var eastVillage = {
... "type" : "Polygon",
... "coordinates" : [[-73.9917900, 40.7264100], [-73.9917900, 40.7321400],
...                   [-73.9829300, 40.7321400], [-73.9829300, 40.7264100]]}
> db.open.street.map.find({"loc" : {"$geoIntersects" : {"$geometry" : eastVillage}}})
> db.open.street.map.find({"loc" : {"$within"      : {"$geometry" : eastVillage}}})
> db.open.street.map.find({"loc" : {"$near"        : {"$geometry" : eastVillage}}})
```

| 操作符 | 语义 |
|---|---|
| **`$geoIntersects`** | **相交**：找出所有含点/线/多边形且有落在该区域的文档（"东村范围内有任何一点的东西"） |
| **`$within`** | **完全包含**：如"东村有哪些餐厅？" → **不会**返回只是穿过东村的（如街道）或仅部分重叠的（如描述曼哈顿的多边形） |
| **`$near`** | **邻近**。⚠️ **`$near` 是唯一隐含排序的地理操作符：结果总是按距离由近到远返回** |

> [!note] 是否需要索引
> **`$geoIntersects` 和 `$within` 不需要地理空间索引也能用**（**`$near` 必须有索引**）。
> 但**在 geo 字段上建索引会显著加速查询**，所以**通常推荐建**。

##### Compound Geospatial Indexes（p121）

```javascript
> db.open.street.map.ensureIndex({"tags" : 1, "location" : "2dsphere"})
> db.open.street.map.find({"loc" : {"$within" : {"$geometry" : eastVillage}}, "tags" : "pizza"})
```

- 只用地理索引能收窄到"东村内的所有东西"，**但要再收窄到"餐厅"或"披萨"就需要在索引里再加一个字段**。
- **"普通"索引字段可以放在 `2dsphere` 字段前面或后面**，取决于**你想先用哪个字段过滤** → **选那个能过滤掉更多结果的作为第一个索引项**。

##### 2D Indexes（p122-p123）

- 用于**非球面地图**（游戏地图、时间序列数据等）。

```javascript
> db.hyrule.ensureIndex({"tile" : "2d"})
{ "name" : "Water Temple", "tile" : [ 32, 22 ] }
```

| 要点 | 说明 |
|---|---|
| 假设 | **`2d` 索引假设表面完全平坦，而非球面** → **不应与球体一起使用**，除非你能接受**极点附近的严重畸变** |
| 数据格式 | **用两元素数组**（**不是** GeoJSON 文档） |
| 只能索引点 | **可以存点的数组，但存的就是"点的数组"，不是线**。这对 `$within` 很重要：若把一条街道存成点的数组，**只要其中一个点在形状内，文档就会命中 `$within`**，而**这些点连成的线可能并不完全包含在形状内** |
| 默认边界 | **假定取值范围 −180 到 180**；可自定义：`db.star.trek.ensureIndex({"light-years" : "2d"}, {"min" : -1000, "max" : 1000})` → 校准为 **2,000 × 2,000** 的方形 |
| 查询更简单 | **`2d` 早于 `2dsphere`，只能用 `$near` 或 `$within`，且都没有 `$geometry` 子对象**，直接写坐标 |

```javascript
> db.hyrule.find({"tile" : {"$near" : [20, 21]}})                          // 默认 limit 100
> db.hyrule.find({"tile" : {"$near" : [20, 21]}}).limit(10)                // 建议显式 limit 以节省服务器资源
> db.hyrule.find({"tile" : {"$within" : {"$box"     : [[10, 20], [15, 30]]}}})   // 矩形：左下角、右上角
> db.hyrule.find({"tile" : {"$within" : {"$center"  : [[12, 25], 5]}}})          // 圆形：[圆心, 半径]
> db.hyrule.find({"tile" : {"$within" : {"$polygon" : [[0, 20], [10, 0], [-10, 0]]}}})  // 多边形：最后一个点会与第一个点相连
```

#### Storing Files with GridFS（p123）

**GridFS = 在 MongoDB 中存储大二进制文件的机制**。

**优点**：

| # | 优点 |
|---|---|
| 1 | **简化技术栈** —— 已用 MongoDB 就不必再上一套文件存储工具 |
| 2 | **能复用已有的复制或自动分片设置** → 文件存储的 failover 与 scale-out 更容易 |
| 3 | **规避某些文件系统存用户上传时的问题**，例如 **GridFS 没有"同一目录放大量文件"的问题** |
| 4 | **磁盘局部性很好**，因为 **MongoDB 以 2 GB 为单位分配数据文件** |

**缺点**：

| # | 缺点 |
|---|---|
| 1 | **性能较慢** —— 从 MongoDB 取文件**不如直接走文件系统快** |
| 2 | **只能"删除后整体重存"来修改文档** —— MongoDB 把文件存成多个文档，**无法同时锁住一个文件的所有 chunk** |

> [!note] 适用场景
> **GridFS 最适合"大文件 + 顺序访问 + 不怎么改动"的场景**。

##### Getting Started with GridFS: mongofiles（p124）

```bash
$ echo "Hello, world" > foo.txt
$ ./mongofiles put foo.txt
connected to: 127.0.0.1
added file: { _id: ObjectId('4c0d2a6c3052c25545139b88'),
              filename: "foo.txt", length: 13, chunkSize: 262144,
              uploadDate: new Date(1275931244818),
              md5: "a7966bf58e23583c9a5a4059383ff850" }
done!
$ ./mongofiles list
connected to: 127.0.0.1
foo.txt 13
$ rm foo.txt
$ ./mongofiles get foo.txt
connected to: 127.0.0.1
done write to: foo.txt
$ cat foo.txt
Hello, world
```

**五种操作**：`put`（上传）、`list`（列出）、`get`（下载）、`search`（按文件名找）、`delete`（删除）。和其他命令行工具一样，**`mongofiles --help` 看全部选项**。

##### Working with GridFS from the MongoDB Drivers（p124-p125）

```python
>>> from pymongo import Connection
>>> import gridfs
>>> db = Connection().test
>>> fs = gridfs.GridFS(db)
>>> file_id = fs.put("Hello, world", filename="foo.txt")
>>> fs.list()
[u'foo.txt']
>>> fs.get(file_id).read()
'Hello, world'
```

- **所有客户端库都有 GridFS API**，PyMongo 的模式与 mongofiles 非常相似（put / get / list），**几乎所有 driver 都遵循这个基本模式**，并常暴露更高级功能。

##### Under the Hood（p125-p126）

- **GridFS 是建立在普通 MongoDB 文档之上的轻量规范**；**MongoDB 服务端几乎不"特殊处理" GridFS 请求**，**所有工作都由客户端 driver 和工具完成**（呼应第 1 章"把逻辑推给客户端"）。
- 基本思想：**把大文件切分成 chunk，每个 chunk 存成一个独立文档**；另存**一个文档把 chunk 归组并保存文件元数据**。

**chunk 文档结构（默认集合 `fs.chunks`，可覆盖）**：

```javascript
{
    "_id" : ObjectId("..."),
    "n" : 0,
    "data" : BinData("..."),
    "files_id" : ObjectId("...")
}
```

| 字段 | 含义 |
|---|---|
| `files_id` | 该文件在 `fs.files` 中元数据文档的 `_id` |
| `n` | 该 chunk **在文件中的位置**（相对其他 chunk） |
| `data` | 该 chunk 的**字节内容** |

**文件元数据（`fs.files`）的必需 key**：

| 字段 | 含义 |
|---|---|
| `_id` | 文件唯一 ID —— **会被存进每个 chunk 的 `files_id`** |
| `length` | 文件内容的**总字节数** |
| `chunkSize` | 每个 chunk 的字节数，**默认 256K**，可调 |
| `uploadDate` | 存入 GridFS 的**时间戳** |
| `md5` | 文件内容的 **md5 校验和，由服务端生成** |

> [!note] `md5` 的用途
> 由 **MongoDB 服务端用 `filemd5` 命令**计算已上传 chunk 的校验和 → **用户可检查 `md5` 值来确认文件上传正确**。
> 另：**`fs.files` 不限于这些必需字段**，可自由保存任意元数据（下载次数、mimetype、用户评分等）。

**理解规范后可实现 driver 没提供的功能**，例如：

```javascript
> db.fs.files.distinct("filename")
[ "foo.txt" , "bar.txt" , "baz.txt" ]
```

---

### 第 7 章 Aggregation（p127）

> [!abstract] 本章主线
> 三类聚合工具，按能力从强到弱：
> 1. **聚合框架（aggregation framework）** —— 管道式，主力工具
> 2. **[[MapReduce]]** —— 更灵活但更重
> 3. **简单聚合命令** —— `count`、`distinct`、`group`

#### The Aggregation Framework（p127-p129）

- 聚合框架让你**转换并组合集合中的文档**：**构建一条管道，让文档流经过若干积木**：**过滤、投影、分组、排序、限制、跳过**。

**示例：找出最高产的作者**（每篇文章一个文档）

| 步骤 | 管道操作符 |
|---|---|
| 1. 把 author 从每篇文档里投影出来 | `{"$project" : {"author" : 1}}` |
| 2. 按名字分组，统计出现次数 | `{"$group" : {"_id" : "$author", "count" : {"$sum" : 1}}}` |
| 3. 按出现次数降序排序 | `{"$sort" : {"count" : -1}}` |
| 4. 只取前 5 条 | `{"$limit" : 5}` |

```javascript
> db.articles.aggregate({"$project" : {"author" : 1}},
... {"$group" : {"_id" : "$author", "count" : {"$sum" : 1}}},
... {"$sort" : {"count" : -1}},
... {"$limit" : 5})
{
    "result" : [
        { "_id" : "R. L. Stine",         "count" : 430 },
        { "_id" : "Edgar Wallace",       "count" : 175 },
        { "_id" : "Nora Roberts",        "count" : 145 },
        { "_id" : "Erle Stanley Gardner","count" : 140 },
        { "_id" : "Agatha Christie",     "count" : 85 }
    ],
    "ok" : 1
}
```

**逐步释义**：

1. `{"$project" : {"author" : 1}}` —— 语法**与查询的字段选择器类似**：`"fieldname" : 1` 选中、`"fieldname" : 0` 排除。之后每个结果文档形如 `{"_id" : id, "author" : "authorName"}`。**这些结果文档只存在于内存中，不会写到磁盘任何地方**。
2. `{"$group" : {"_id" : "$author", "count" : {"$sum" : 1}}}` —— `_id : "$author"` 指定按 author 分组（**可以理解为：group 之后每个作者一个结果文档，所以 author 成了唯一标识符 `_id`**）；`count` 是 **`$group` 新建的字段**（**输入文档里本来没有 count**），每来一个文档就 +1。结束时形如 `{"_id" : "authorName", "count" : articleCount}`。
3. `{"$sort" : {"count" : -1}}` —— 按 count 从大到小。
4. `{"$limit" : 5}` —— 只留前 5 条。

> [!tip] 调试管道的方法（原文给出）
> **先只跑第一个管道操作符**；结果对了，**再加下一个**。上例顺序：`$project` → `+ $group` → `+ $sort` → `+ $limit`。这样能**定位是哪个操作符出问题**。

> [!warning] 结果大小限制
> **截至写作时，聚合框架不能写入集合**，所以**所有结果必须返回给客户端** → **聚合结果限制在 16 MB（最大响应大小）**。

#### Pipeline Operations（p129）

- **每个操作符接收一个文档流，做某种转换，再把结果传下去**。**若是最后一个管道操作符，结果返回给客户端**；否则**流式传给下一个操作符作输入**。
- **操作符可以任意顺序组合，也可重复任意次**（例如 `$match` → `$group` → 再用不同条件 `$match`）。

##### $match（p129）

- `$match` **过滤文档**，让你只在子集上做聚合。
- 例：`{$match : {"state" : "OR"}}`。
- **可以使用所有常规查询操作符**（`$gt`、`$lt`、`$in` 等）；**一个值得注意的例外：不能在 `$match` 里使用地理空间操作符**。

> [!note] 为什么 `$match` 要尽量靠前（必背）
> 两个好处：
> 1. **快速过滤掉不需要的文档**，**减轻管道后续工作量**；
> 2. **若 `$match` 在任何 projection 或 grouping 之前运行，该查询可以使用索引**。

##### $project（p130-p133）

- 管道里的投影**比"普通"查询语言中的投影强大得多**：可**从子文档提取字段、重命名字段、并对它们做有趣的操作**。

**最简单的用法 —— 选字段**：

```javascript
> db.articles.aggregate({"$project" : {"author" : 1, "_id" : 0}})
```

- **默认 `_id` 存在就会被返回**（某些管道操作符会移除 `_id`，也可以在前面的投影里去掉）。**包含/排除规则与普通查询一致**。

**重命名**：

```javascript
> db.users.aggregate({"$project" : {"userId" : "$_id", "_id" : 0}})
{ "result" : [ { "userId" : ObjectId("50e4b32427b160e099ddbee7") }, ... ], "ok" : 1 }
```

- **`"$fieldname"` 语法表示取该字段的值**：`$age` 会被替换成 age 字段的内容，`$tags.3` 是 tags 数组的第 4 个元素。
- **必须显式排除 `_id`**，否则会把该字段返回两次（一次叫 `userId`，一次叫 `_id`）。这个技巧也可以用来**为一个字段做多份拷贝供后面的 `$group` 使用**。

> [!warning] 重命名后索引失效（必背）
> **MongoDB 不跟踪字段名历史**。所以如果索引建在 `originalFieldname` 上，下面这条聚合**无法用该索引做 sort**，尽管人眼一看就知道 `newFieldname` 就是 `originalFieldname`：
> ```javascript
> > db.articles.aggregate({"$project" : {"newFieldname" : "$originalFieldname"}}, {"$sort" : {"newFieldname" : 1}})
> ```
> → **尽量在改字段名之前利用索引**。

##### Pipeline expressions（p131）

表达式可以**把多个字面量和变量组合成一个值**，**可任意组合和嵌套到任意深度**。

**数学表达式（p131-p132）**：

| 操作符 | 语法 / 语义 |
|---|---|
| `$add` | `"$add" : [expr1[, expr2, ..., exprN]]` —— 一个或多个表达式相加 |
| `$subtract` | `"$subtract" : [expr1, expr2]` —— 第一个减第二个 |
| `$multiply` | `"$multiply" : [expr1[, expr2, ..., exprN]]` —— 相乘 |
| `$divide` | `"$divide" : [expr1, expr2]` —— 第一个除以第二个 |
| `$mod` | `"$mod" : [expr1, expr2]` —— 取余 |

```javascript
> db.employees.aggregate({ "$project" : { "totalPay" : { "$add" : ["$salary", "$bonus"] } } })
> db.employees.aggregate({ "$project" : { "totalPay" : { "$subtract" : [{"$add" : ["$salary", "$bonus"]}, "$401k"] } } })
```

**日期表达式（p132）**：

- 可用：`$year`、`$month`、`$week`、`$dayOfMonth`、`$dayOfWeek`、`$dayOfYear`、`$hour`、`$minute`、`$second`。
- **只能用于 date 类型字段，不能用于数值类型**。
- 每个都**接收一个日期表达式并返回一个数字**。

```javascript
> db.employees.aggregate({ "$project" : { "hiredIn" : {"$month" : "$hireDate"} } })
> db.employees.aggregate({ "$project" : { "tenure" : { "$subtract" : [{"$year" : new Date()}, {"$year" : "$hireDate"}] } } })
```

**字符串表达式（p132-p133）**：

| 操作符 | 语法 / 语义 |
|---|---|
| `$substr` | `"$substr" : [expr, startOffset, numToReturn]` —— 从 **第 startOffset 个字节**开始，取 **numToReturn 个字节**。⚠️ **按字节计，不是按字符**，多字节编码要小心。`expr` 必须求值为字符串 |
| `$concat` | `"$concat" : [expr1[, expr2, ..., exprN]]` —— 拼接 |
| `$toLower` | `"$toLower" : expr` —— 转小写 |
| `$toUpper` | `"$toUpper" : expr` —— 转大写 |

- **大小写转换只保证对罗马字母有效**。

```javascript
> db.employees.aggregate({ "$project" : { "email" : { "$concat" : [
...     {"$substr" : ["$firstName", 0, 1]}, ".", "$lastName", "@example.com" ] } } })
```

**逻辑表达式（p133）** —— 比较类：

| 操作符 | 语义 |
|---|---|
| `$cmp : [expr1, expr2]` | 相等返回 **0**；expr1 < expr2 返回**负数**；expr2 < expr1 返回**正数** |
| `$strcasecmp : [string1, string2]` | **大小写不敏感**比较，**只对罗马字符有效** |
| `$eq / $ne / $gt / $gte / $lt / $lte : [expr1, expr2]` | 做比较，返回 true / false |

**布尔类**：`"$and" : [expr1[, expr2, ..., exprN]]` —— **所有表达式都为 true 时返回 true**。

**布尔类（续）与控制语句（p134）**：

| 操作符 | 语义 |
|---|---|
| `"$or" : [expr1[, expr2, ..., exprN]]` | 至少一个为 true 则返回 true |
| `"$not" : expr` | 返回 expr 的布尔取反 |
| `"$cond" : [booleanExpr, trueExpr, falseExpr]` | booleanExpr 为 true 返回 trueExpr，否则返回 falseExpr |
| `"$ifNull" : [expr, replacementExpr]` | expr 为 null 则返回 replacementExpr，否则返回 expr |

> [!note] 为什么条件表达式很重要（原文点明）
> **管道对"输入是否格式正确"很挑剔**，所以这些操作符**在填充默认值时价值连城**：
> **算术操作符会抱怨非数字、日期操作符会抱怨非日期、字符串操作符会抱怨非字符串、所有操作符都会抱怨字段缺失**。
> **数据集不一致时，用这些条件检测缺失值并补上。**

**综合示例：算成绩（p134）** —— 出勤 10%、测验 30%、考试 60%；若是老师的宠儿则直接 100 分：

```javascript
> db.students.aggregate(
... {
...     "$project" : {
...         "grade" : {
...             "$cond" : [
...                 "$teachersPet",
...                 100, // if
...                 {    // else
...                     "$add" : [
...                         {"$multiply" : [.1, "$attendanceAvg"]},
...                         {"$multiply" : [.3, "$quizzAvg"]},
...                         {"$multiply" : [.6, "$testAvg"]}
...                     ]
...                 }
...             ]
...         }
...     }
... })
```

##### $group（p135-p137）

**思路**：选定分组字段，作为 `$group` 的 **`_id`** 传入。

| 场景 | 分组写法 |
|---|---|
| 按分钟测量 → 求每天平均湿度 | `{"$group" : {"_id" : "$day"}}` |
| 学生按年级分组 | `{"$group" : {"_id" : "$grade"}}` |
| 用户按城市统计 → **不能只按 city**（不同州有同名城市） | `{"$group" : {"_id" : {"state" : "$state", "city" : "$city"}}}` |

- 只写 `_id` 时，**每组一个文档、只有一个字段**（分组键）→ **这实际上是获取某字段所有不同值的好办法**（如 `{"result" : [{"_id" : "A+"}, {"_id" : "A"}, ...]}`）。
- 要计算东西 → **加用分组操作符的字段**。

**算术类分组操作符（p135-p136）**：

| 操作符 | 语义 |
|---|---|
| `"$sum" : value` | 对每个文档累加 value 并返回总和。**可以不是字面量 1**，也可以是复杂表达式 |
| `"$avg" : value` | 返回组内所有输入值的平均值 |

```javascript
> db.sales.aggregate({ "$group" : { "_id" : "$country", "totalRevenue" : {"$sum" : "$revenue"} } })
> db.sales.aggregate({ "$group" : { "_id" : "$country", "totalRevenue" : {"$average" : "$revenue"}, "numSales" : {"$sum" : 1} } })
```

> [!warning] 原文不一致标注（p136）
> 本节标题与说明中操作符写作 **`"$average"`**，而上面 `$sum` 条目旁的小标题写的是 **`"$avg"`** —— 书中两处命名不一致（实际 MongoDB 的操作符是 `$avg`）。**阅读时以 `$avg` 为准**。

**极值类（p136-p137）**：

| 操作符 | 语义 |
|---|---|
| `"$max" : expr` | 最大值 |
| `"$min" : expr` | 最小值 |
| `"$first" : expr` | **组里看到的第一个值**（忽略后续）。**只有当你知道数据处理顺序（即 sort 之后）时才有意义** |
| `"$last" : expr` | 组里看到的**最后一个值** |

```javascript
> db.scores.aggregate({ "$group" : { "_id" : "$grade", "lowestScore" : {"$min" : "$score"}, "highestScore" : {"$max" : "$score"} } })
> db.scores.aggregate({ "$sort" : {"score" : 1} },
...                   { "$group" : { "_id" : "$grade", "lowestScore" : {"$first" : "$score"}, "highestScore" : {"$last" : "$score"} } })
```

> [!note] 效率取舍
> - **`$min`/`$max`** 会**逐个文档找极值** → **数据未排序时好用，数据已排序时略浪费**。
> - **`$first`/`$last`** 在**数据已按目标字段排序**时给出有用结果。
> - **数据已排序 → `$first`/`$last` 比 `$min`/`$max` 高效**；**数据不会排序 → `$min`/`$max` 比"先排序再 `$first`/`$last`"高效**。

**数组类（p137）**：

| 操作符 | 语义 |
|---|---|
| `"$addToSet" : expr` | 维护一个值数组，**expr 不在数组中才加入**。每个值**最多出现一次**，**不保证顺序** |
| `"$push" : expr` | **不加区分地把每个值加入数组**，返回所有值的数组 |

**Grouping behavior —— roadblock（p137，重要）**：

> [!note] `$group` 是"路障"操作符
> **`$group` 是前面描述的流式处理无法处理的两个"roadblock"操作符之一**（另一个是 `$sort`）。
> 大多数操作符能**边来边处理**，但 **`$group` 必须收集完所有文档、分成组，再发给管道下一个操作符**。
> **分片时的行为**：**`$group` 先在各 shard 上跑**，**各 shard 的分组结果再送到 **mongos** 做最终分组**，**管道剩余部分在 mongos 上跑（不在 shard 上）**。

##### $unwind（p137-p138）

**unwind = 把数组的每个元素变成一个独立文档**。

```javascript
> db.blog.aggregate({"$unwind" : "$comments"})
{ "results" : [
    { "_id" : ObjectId("50eeffc4c82a5271290530be"), "author" : "k", "post" : "Hello, world!",
      "comments" : { "author" : "mark", "date" : ISODate("2013-01-10T17:52:04.148Z"), "text" : "Nice post" } },
    { "_id" : ObjectId("50eeffc4c82a5271290530be"), "author" : "k", "post" : "Hello, world!",
      "comments" : { "author" : "bill", "date" : ISODate("2013-01-10T17:52:04.148Z"), "text" : "I agree" } }
  ],
  "ok" : 1 }
```

> [!note] 杀手级用途：普通查询语言做不到的事
> **在普通查询语言里，无法"只返回某用户的所有评论、而不返回他们评论的那些帖子"**。
> 但**先投影、再 unwind、再 match 就变得 trivial**：
> ```javascript
> > db.blog.aggregate({"$project" : {"comments" : "$comments"}},
> ... {"$unwind" : "$comments"},
> ... {"$match" : {"comments.author" : "Mark"}})
> ```
> 你可能想**最后再加一个 `$project`** 把输出格式化得好看些，因为所有注释仍会在 `comments` 子文档里。

##### $sort（p139）

- 语法**与普通查询语言相同**，可对任意字段排序。
- **若排序的文档数量不小，强烈建议在管道开头做排序，并且有它能用的索引**。否则**排序可能很慢且占用大量内存**。
- **排序既能用已有字段，也能用投影出来的字段**：

```javascript
> db.employees.aggregate(
... { "$project" : { "compensation" : { "$add" : ["$salary", "$bonus"] }, "name" : 1 } },
... { "$sort" : {"compensation" : -1, "name" : 1} })
```

- 方向：`1` 升序、`-1` 降序。

> [!warning] `$sort` 也是 roadblock
> **`$sort` 必须收集完所有文档才能正确排序**；**分片时把各 shard 的排序结果送到 mongos 再处理**。

##### $limit / $skip（p139）

- `$limit` 取数字 n，**返回前 n 个结果文档**。
- `$skip` 取数字 n，**丢弃结果集的前 n 个文档**。与普通查询一样，**大 skip 效率低**（必须先找到所有要跳过的匹配项再丢弃）。

#### Using Pipelines（p140）

> [!note] 管道使用原则（必背）
> 1. **尽量在管道开头过滤掉尽可能多的文档、以及尽可能多的字段**，**在碰到任何 `$project`、`$group`、`$unwind` 之前**。
> 2. 原因：**一旦管道不再直接使用集合里的数据，索引就无法再用于过滤和排序**。
> 3. **聚合管道会在可能的情况下自动为你重排操作**，以便能用上索引。

> [!warning] 内存上限（p140）
> **MongoDB 不允许单次聚合使用超过系统内存的一定比例**：**若它算出该聚合已用掉超过 20% 的内存，聚合直接报错退出**。
> **允许把输出管道写入集合（这会大幅降低所需内存）是计划中的未来特性。**

- **实时聚合的可行性**：**若能用高选择性的 `$match` 迅速削减结果集规模，就可以把管道用于实时聚合**；**随着管道要纳入更多文档、变得更复杂，能拿到实时结果的可能性就更低**。

#### MapReduce（p140-p141）

> [!abstract] 定位
> MapReduce 是**强大而灵活**的聚合工具，**能解决一些用聚合框架查询语言难以表达的复杂问题**。
> **它用 JavaScript 作为"查询语言"，所以能表达任意复杂的逻辑**。
> **代价：MapReduce 往往相当慢，不应用于实时数据分析。**
>
> 优势：**易于在多台服务器间并行** —— 把问题拆分、把块发给不同机器、各自解一部分，全部完成后**把各部分解合并成完整解**。

**三个阶段（必背）**：

| 阶段 | 做什么 |
|---|---|
| **map** | **把一个操作映射到集合中的每个文档**。该操作可以是"什么都不做"，也可以是"emit 这些 key 及 X 值" |
| **shuffle**（中间阶段） | **key 被分组**，**为每个 key 创建"被 emit 的值的列表"** |
| **reduce** | **拿到这个值的列表，把它归约为单个元素**。该元素**又被送回 shuffle 阶段**，**直到每个 key 的列表只含一个值：即结果** |

##### Example 1: Finding All Keys in a Collection（p141-p142）

> [!note] 为什么需要 MapReduce 来找所有 key
> **MongoDB 假定你的 schema 是动态的，所以它不跟踪每个文档里有哪些 key**。
> 找出集合中所有 key（以及每个 key 出现多少次）的**通用最佳办法就是 MapReduce**。（本例不包含内嵌文档的 key，但加几行 map 函数即可。）

**map 函数** —— 用特殊函数 **`emit`** "返回"稍后要处理的值；**`this` 是当前正在映射的文档**：

```javascript
> map = function() {
... for (var key in this) {
...     emit(key, {count : 1});
... }};
```

**reduce 函数** —— 接收两个参数：**key**（emit 的第一个参数）与**该 key 被 emit 出来的 `{count : 1}` 文档数组**：

```javascript
> reduce = function(key, emits) {
... total = 0;
... for (var i in emits) {
...     total += emits[i].count;
... }
... return {"count" : total};
... }
```

> [!warning] reduce 必须可重复调用（MapReduce 的核心约束，必背）
> **reduce 必须能被反复调用**，其输入**既可能来自 map 阶段，也可能来自之前的 reduce 阶段**。
> 因此 **reduce 必须返回一个"可以作为其第二个参数的元素再次送进 reduce"的文档**。
> ```javascript
> > r1 = reduce("x", [{count : 1, id : 1}, {count : 1, id : 2}])   // {count : 2}
> > r2 = reduce("x", [{count : 1, id : 3}])                        // {count : 1}
> > reduce("x", [r1, r2])                                          // {count : 3}
> ```
> **你不能依赖第二个参数"总是装着初始文档（本例的 `{count : 1}`）"，也不能依赖它的长度。**

**执行与返回**：

```javascript
> mr = db.runCommand({"mapreduce" : "foo", "map" : map, "reduce" : reduce})
{
    "result" : "tmp.mr.mapreduce_1266787811_1",
    "timeMillis" : 12,
    "counts" : { "input" : 6, "emit" : 14, "output" : 5 },
    "ok" : true
}
> db[mr.result].find()
{ "_id" : "_id", "value" : { "count" : 6 } }
{ "_id" : "a",   "value" : { "count" : 4 } }
{ "_id" : "b",   "value" : { "count" : 2 } }
{ "_id" : "x",   "value" : { "count" : 1 } }
{ "_id" : "y",   "value" : { "count" : 1 } }
```

| 返回字段 | 含义 |
|---|---|
| `result` | **结果存放的集合名**。这是**临时集合**，**执行 MapReduce 的连接关闭时会被删除**（如何改名字/持久化见后文） |
| `timeMillis` | 操作耗时（毫秒） |
| `counts.input` | **送进 map 函数的文档数** |
| `counts.emit` | **map 函数中 emit 被调用的次数** |
| `counts.output` | **结果集合中创建的文档数** |

- **每个 key 值成为 `_id`，reduce 步骤的最终结果成为 `value`**。

##### Example 2: Categorizing Web Pages（p143）

场景：类似 reddit 的链接提交站点，提交者可给链接打标签（"politics"、"geek"…），**要按"近期性 + 得票数"的组合找出最热门的话题**。

```javascript
map = function() {
    for (var i in this.tags) {
        var recency = 1/(new Date() - this.date);
        var score = recency * this.score;
        emit(this.tags[i], {"urls" : [this.url], "score" : score});
    }
};
reduce = function(key, emits) {
    var total = {urls : [], score : 0}
    for (var i in emits) {
        emits[i].urls.forEach(function(url) {
            total.urls.push(url);
        }
        total.score += emits[i].score;
    }
    return total;
};
```

- 最终集合里**每个 tag 有一个完整的 URL 列表和一个表示该 tag 热度的 score**。

#### MongoDB and MapReduce（p143-p145）

**必需 key**：`mapreduce`、`map`、`reduce` 三个。
**可选 key 全表（p143-p145，必背）**：

| key | 含义 |
|---|---|
| `"finalize" : function` | 最后一步，**reduce 的输出会送进它** |
| `"keeptemp" : boolean` | 连接关闭时**是否保留临时结果集合** |
| `"out" : string` | **输出集合的名字**。**设置该项即隐含 `keeptemp : true`** |
| `"query" : document` | **在送进 map 之前过滤文档的查询** |
| `"sort" : document` | 送进 map 前对文档排序（**与 `limit` 配合时有用**） |
| `"limit" : integer` | **送进 map 函数的最大文档数** |
| `"scope" : document` | **可在任何 JS 代码中使用的变量** |
| `"verbose" : boolean` | 服务器日志中是否输出更详细的信息 |

##### The finalize function（p144）

- **在最后一个 reduce 的输出保存到临时集合之前运行**。
- 返回大结果集**对 MapReduce 不像对 group 那么要命**（**整个结果不必塞进 4 MB**），但**信息最终还是要过网线** → **finalize 是取平均值、砍掉数组、去掉多余信息的好时机**。

##### Keeping output collections（p144-p145）

- **默认**：MongoDB 创建一个**你不太可能自己取的临时集合名** —— 点分字符串，含 `mr`、被 MapReduce 的集合名、时间戳、job ID，形如 **`mr.stuff.18234210220.2`**。**连接关闭时自动销毁**（也可手动 drop）。
- **持久化**：`"keeptemp" : true`。
- **改名**：用 **`out`** 选项（字符串）；**指定 `out` 就不必再写 `keeptemp : true`（隐含）**。

> [!note] 原子改名机制
> **即使你指定了"漂亮"的集合名，MongoDB 在 MapReduce 的中间步骤仍会用自动生成的名字**；**完成后自动且原子地把它重命名为你选的名字**。
> → **多次用同一个目标集合跑 MapReduce，你永远不会用到一个不完整的集合**。
> 另外：**MapReduce 创建的输出集合就是普通集合** → **可以对它再做 MapReduce，对结果再做 MapReduce，无穷无尽**。

##### MapReduce on a subset of documents（p145）

> [!note] 为什么过滤能大幅提速
> **每个送进 map 函数的文档都必须从 BSON 反序列化成 JavaScript 对象，这是相当昂贵的操作**。若你只需要对子集跑 MapReduce，**加过滤器能极大加快命令**。
> 过滤器由 **`query`、`limit`、`sort`** 三个 key 指定。

```javascript
> db.runCommand({"mapreduce" : "analytics", "map" : map, "reduce" : reduce, "query" : {"date" : {"$gt" : week_ago}}})
> db.runCommand({"mapreduce" : "analytics", "map" : map, "reduce" : reduce, "limit" : 10000, "sort" : {"date" : -1}})
```

- `query`、`limit`、`sort` **可任意组合**，但 **`sort` 若没有 `limit` 就没用**。

##### Using a scope（p145）

> [!warning] MapReduce **忽略** code 类型自带的 scope
> 多数语言允许给 code 指定 scope，但 **MapReduce 会忽略它**。
> **它有自己的 `scope` key**，想用客户端的值**必须用它**：`variable_name : value` 形式的普通文档，在 map / reduce / finalize 里都可用。
> **该 scope 在这些函数内部是不可变的（immutable）**。

```javascript
> db.runCommand({"mapreduce" : "webpages", "map" : map, "reduce" : reduce, "scope" : {now : new Date()}})
// 于是 map 里可以写 1/(now - this.date)
```

##### Getting more output（p145）

- `"verbose" : true` 可看 MapReduce 的运行进度。
- **map / reduce / finalize 函数里可以用 `print`**，**`print` 会打印到服务器日志**。

#### Aggregation Commands（p146）

> [!note] 定位
> 这些命令**在聚合框架之前就有了，大部分已被聚合框架取代**。
> 但 **复杂的 group 仍可能需要 JavaScript**，**count 和 distinct 作为非框架命令跑起来可能更简单**。

##### count（p146）

```javascript
> db.foo.count()
> db.foo.count({"x" : 1})
```

| 要点 | 说明 |
|---|---|
| 统计集合总数 | **无论集合多大都很快** |
| 用途 | 分页的"总数"（"displaying results 0–10 of 439"） |
| **加条件会变慢** | **count 可以用索引，但索引里没有足够的元数据能让计数比"真的按条件查一遍"更高效** |

##### distinct（p147）

```javascript
> db.runCommand({"distinct" : "people", "key" : "age"})
{"values" : [20, 35, 60], "ok" : 1}
```

- **必须指定集合和 key**。

> [!note] 常见追问
> **有没有办法取集合中所有的不同 key？** 原文：**没有内置办法**，但**可以用 MapReduce 自己写一个**（见 p140）。

##### group（p147-p149）

- **选一个 key 分组，MongoDB 把集合按该 key 的每个值切成若干组**，**对每组生成一个结果文档**。**若熟悉 SQL，group 类似于 SQL 的 `GROUP BY`**。

**案例：求过去 30 天的收盘价**

```javascript
> db.runCommand({"group" : {
... "ns" : "stocks",
... "key" : "day",
... "initial" : {"time" : 0},
... "$reduce" : function(doc, prev) {
...     if (doc.time > prev.time) {
...         prev.price = doc.price;
...         prev.time = doc.time;
...     }
... }}})
```

| key | 含义 |
|---|---|
| `ns` | 在哪个集合上跑 |
| `key` | **按哪个 key 分组**（本例 `day`）；**所有 `day` 相同的文档归为一组** |
| `initial` | **某组的 reduce 函数第一次被调用时，传入的初始化文档**。**同一组内共用同一个 accumulator**，所以**对它的修改能持续** |
| `$reduce` | **集合中每个文档调用一次**。参数：**当前文档 + accumulator 文档（该组目前为止的结果）**。**每组有独立的 accumulator，不用担心不同天共用** |

> [!warning] 原文旁注（p148）
> **永远不要把金额存成浮点数**（不精确问题），本例为了简单才这么写。

**加过滤条件**（只要最近 30 天，而不是遍历整个集合）：

```javascript
> db.runCommand({"group" : { ...,
... "condition" : {"day" : {"$gt" : "2010/09/30"}}
... }})
```

- 有些文档里写 **`cond`** 或 **`q`**，**都与 `condition` 完全相同**（只是不那么具有描述性）。

**返回结构**：

```javascript
{
    "retval" : [ { "day" : "2010/10/04", "time" : "Mon Oct 04 2010 11:28:39 GMT-0400 (EST)", "price" : 4.27 }, ... ],
    "count" : 734,
    "keys" : 30,
    "ok" : 1
}
```

- **若某些文档不含该 key，它们会被归到 `day : null` 的单独一组** → 加 `"day" : {"$exists" : true}` 到 `condition` 可消除。
- **分组的 key 默认会包含在每个 `retval` 子文档里**；不想返回它 → **用 finalizer 改造**。

##### Using a finalizer（p150-p151）

- **finalize 在结果发回客户端之前，对每组运行一次**。
- 动机：**group 命令的输出必须塞进单个数据库响应**，所以 **finalizer 用于最小化需要传输的数据量**。

**案例：找每天最热门的 tag**

```javascript
> db.runCommand({"group" : {
... "ns" : "posts",
... "key" : {"day" : true},
... "initial" : {"tags" : {}},
... "$reduce" : function(doc, prev) {
...     for (i in doc.tags) {
...         if (doc.tags[i] in prev.tags) { prev.tags[doc.tags[i]]++; }
...         else { prev.tags[doc.tags[i]] = 1; }
...     }},
... "finalize" : function(prev) {
...     var mostPopular = 0;
...     for (i in prev.tags) {
...         if (prev.tags[i] > mostPopular) { prev.tag = i; mostPopular = prev.tags[i]; }
...     }
...     delete prev.tags
... }}})
```

| 对比 | 输出 |
|---|---|
| **无 finalize** | `[{"day" : "2010/01/12", "tags" : {"nosql" : 4, "winter" : 10, "sledding" : 2}}, ...]` |
| **有 finalize** | `[{"day" : "2010/01/12", "tag" : "winter"}, {"day" : "2010/01/13", "tag" : "soda"}, {"day" : "2010/01/14", "tag" : "nosql"}]` |

- **finalize 既可以修改传入的参数，也可以返回一个新值**。

##### Using a function as a key（p151）

- 若分组条件复杂（不只是单个 key），例如**分类名大小写不一致**（"MongoDB" vs "mongodb" 会被分成两组）→ **定义函数来决定分组 key**。
- **必须用 `$keyf`（而不是 `key`）**：

```javascript
> db.posts.group({"ns" : "posts",
... "$keyf" : function(x) { return x.category.toLowerCase(); },
... "initializer" : ... })
```

- **`$keyf` 允许按任意复杂的条件分组。**

---

### 第 8 章 Application Design（p153）

> [!abstract] 本章主线
> 五个议题：**内嵌 vs 引用（范式化 vs 反范式化）** → **优化技巧** → **一致性考量** → **如何做 schema 迁移** → **什么时候不该用 MongoDB**。
> 一句话：**本章是"把 Part I/II 的 API 知识转成设计能力"的一章，也是全书中"最像架构师经验谈"的一章。**

#### Normalization versus Denormalization（p153）

| | **Normalization（范式化）** | **Denormalization（反范式化）** |
|---|---|---|
| 做法 | **把数据拆到多个集合，集合之间用引用关联** | **把所有数据内嵌进单个文档** |
| 数据副本 | **每份数据只在一个集合中**，其他文档引用它 | **许多文档各持一份数据副本** |
| 改数据 | **只需更新一个文档** | **信息变化时要更新多个文档** |
| 读数据 | **MongoDB 没有 join 能力**，从多个集合取文档**需要多次查询** | **一次查询就能取到所有相关数据** |

> [!note] 核心 trade-off（必背）
> **通常：范式化让写更快，反范式化让读更快。**
> 决定何时范式化、何时反范式化可能很困难 —— **你需要找到对你的应用说得通的平衡点**。

##### Examples of Data Representations（p154-p156）

场景：学生 & 课程。四种表示法，查询次数递减：

**① 三个集合 + join 表（`studentClasses`）—— 3 次查询**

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

- 熟悉关系型的人会认出这种 join 表，只是**通常一个文档放一个学生+一门课**（而不是一列 class `_id`）。**把 classes 放进数组更"MongoDB 味"**，但**通常不该这么存，因为要取到实际信息需要大量查询**。
- 查"某学生选了哪些课"：**students 查学生 → studentClasses 查课程 `_id` → classes 查课程信息 = 三次往返**。
- 适用：**除非 classes 和 students 在不断变化、且读不需要很快**，否则一般不这么设计。

**② 把课程引用内嵌进学生文档 —— 2 次查询**

```javascript
{
    "_id" : ObjectId("512512a5d86041c7dca81914"),
    "name" : "John Doe",
    "classes" : [ ObjectId("512512ced86041c7dca81916"), ... ]
}
```

- 适合**不需要即时可访问、会变但不常变**的数据。

**③ 完全反范式化 —— 1 次查询**

```javascript
{
    "_id" : ObjectId("512512a5d86041c7dca81914"),
    "name" : "John Doe",
    "classes" : [
        { "class" : "Trigonometry", "credits" : 3, "room" : "204" },
        { "class" : "Physics", "credits" : 3, "room" : "159" },
        { "class" : "Women in Literature", "credits" : 3, "room" : "14b" },
        { "class" : "AP European History", "credits" : 4, "room" : "321" }
    ]
}
```

- 优点：**一次查询拿到信息**；缺点：**占更多空间、更难保持同步**（若物理课其实 4 学分，**每个上物理课的学生文档都要改**，而不是改一个中央的 "Physics" 文档）。

**④ 混合：内嵌常用信息 + 留引用**

```javascript
{
    "_id" : ObjectId("512512a5d86041c7dca81914"),
    "name" : "John Doe",
    "classes" : [
        { "_id" : ObjectId("512512ced86041c7dca81916"), "class" : "Trigonometry" },
        { "_id" : ObjectId("512512dcd86041c7dca81917"), "class" : "Physics" },
        ...
    ]
}
```

- **内嵌多少信息可以随需求变化而调整**（页面要显示更多/更少 → 内嵌更多/更少）。

**决策准则（p156，必背）**：

| 考量 | 结论 |
|---|---|
| **变更频率 vs 读取频率** | **会定期更新 → 范式化更好**；**很少变化 → 不值得为了优化更新而牺牲每一次读** |
| 教科书式的范式化反例 | 把 user 和 address 分到两个集合。**但人们几乎从不改地址** → **不应为了"万一有人搬家"而惩罚每次读** → **应该把 address 内嵌进 user 文档** |
| **用内嵌又需要更新时** | **应设一个 cron job 确保更新成功传播到每个文档**。例如你做了一次 multiupdate 但**服务器在完成前崩溃** → **需要有办法检测并重试** |
| **生成量越大，越不该内嵌** | 若内嵌字段或内嵌字段数量**会无界增长** → **一般应该引用而非内嵌**。**评论树、活动列表应该存成自己的文档，不要内嵌** |
| **是否属于该文档的核心数据** | 若某字段**在查询该文档时几乎总是被排除在结果之外** → **它可能属于另一个集合** |

**表 8-1：内嵌 vs 引用（p157，必背）**

| 内嵌更适合…… | 引用更适合…… |
|---|---|
| **小的子文档** | **大的子文档** |
| **不常变化的数据** | **易变（volatile）的数据** |
| **最终一致性可接受** | **必须即时一致** |
| **文档增长量小** | **文档增长量大** |
| **常需要二次查询才能取到的数据** | **常从结果中排除的数据** |
| **快读** | **快写** |

**users 集合字段示例（p157）**：

| 字段 | 该不该内嵌 |
|---|---|
| **Account preferences（账户偏好）** | **应该** —— 只与本 user 文档相关，且大概率会和该文档的其他用户信息一起暴露 |
| **Recent activity（最近活动）** | **看情况** —— 取决于它增长和变化的幅度。**若是固定大小字段（最近 10 件事），内嵌可能有用** |
| **Friends（好友）** | **一般不该内嵌，至少不该完整内嵌**（见下文社交网络建议） |
| **该用户产出的全部内容** | **No.** |

##### Cardinality（p157-p158）

**基数 = 一个集合对另一个集合有多少引用**。常见关系：one-to-one、one-to-many、many-to-many。

> [!note] 关键技巧：把 "many" 再拆成 "many" 和 "few"（必背）
> | 关系 | 例子 | 属于 |
> |---|---|---|
> | one-to-one | 每篇 post 有一个 title | — |
> | **one-to-few** | 每个 author 只写**几篇** post | few |
> | **many-to-few** | post 与 tag：post 比 tag 多得多 | few |
> | **one-to-many** | 每篇 post 有**很多** comments | many |
>
> **一般规律："few" 关系更适合内嵌，"many" 关系更适合用引用。**

##### Friends, Followers, and Other Inconveniences（p158-p159）

> [!tip] 原文金句
> **"Keep your friends close and your enemies embedded."**

- 社交应用需要把人、内容、关注者、好友连起来。**关键洞察**：**following / friending / favoriting 都可以简化成"发布-订阅（publication-subscription）系统"** —— **一个用户订阅另一个用户的通知**。
- 因此需要高效的操作只有两个：**① 如何存订阅者 ② 如何把事件通知给所有相关方**。

**三种实现方式**：

| 方案 | 结构 | 优点 | 缺点 |
|---|---|---|---|
| **① 把生产者放进订阅者文档** | 用户文档里有 `following : [ObjectId...]` | **给定用户文档，一次查询就能找到她感兴趣的所有活动**：`db.activities.find({"user" : {"$in" : user["following"]}})` | 要找"谁对新发布的活动感兴趣" → **必须跨所有用户查 `following` 字段** |
| **② 把关注者追加到生产者文档** | 用户文档里有 `followers : [ObjectId...]` | **该用户一有动作，所有要通知的人就在手边** | 要找"某用户关注了谁" → **必须查整个 users 集合**（与 ① 相反的局限） |
| **③ 再范式化一层：订阅存到另一个集合** | 一个 `followers` 集合，`_id` 是被关注者的 `_id`，文档里是 followers 数组 | **用户文档保持苗条**；**followers 数组通常大小变化剧烈 → 可以在这个集合上开 `usePowerOf2Sizes`，同时让 users 集合尽可能小**；**若把这个集合放到另一个数据库，还能在不怎么影响 users 的情况下 compact 它** | **多一次查询才能拿到 followers** |

- ①② 的共同缺点：**让 user 文档更大、更易变**；**`following`/`followers` 字段往往根本不需要被返回**（你多久会列一次全部粉丝？）；**频繁关注/取关会造成大量碎片（fragmentation）**。
- 原文评价 ③：**这样范式化往往是 overkill**，但**对一个"极度易变、且常常不随文档其余部分一起返回"的字段很有用** —— **`followers` 就是一个合理的候选**。

##### Dealing with the Wil Wheaton effect（p159-p160）

- **内嵌只在子文档/引用数量有限时才可行**。若你有**名人用户**，他们**可能撑爆你存放 followers 的任何文档**。
- **补偿办法：必要时用"续篇（continuation）文档"**：

```javascript
> db.users.find({"username" : "wil"})
{ "_id" : ObjectId("51252871d86041c7dca8191a"), "username" : "wil", "email" : "wil@example.com",
  "tbc" : [ ObjectId("512528ced86041c7dca8191e"), ObjectId("5126510dd86041c7dca81924") ],
  "followers" : [ ObjectId("512528a0d86041c7dca8191b"), ... ] }
{ "_id" : ObjectId("512528ced86041c7dca8191e"), "followers" : [ ObjectId("512528f1d86041c7dca8191f"), ... ] }
{ "_id" : ObjectId("5126510dd86041c7dca81924"), "followers" : [ ObjectId("512673e1d86041c7dca81925"), ... ] }
```

- 然后**在应用逻辑里支持去取 `tbc`（"to be continued"）数组里的文档**。

#### Optimizations for Data Manipulation（p160-p161）

- **优化的前提：先用读写性能评估找出瓶颈在哪**。
  - **优化读**：**有正确的索引** + **在单个文档里返回尽可能多的信息**。
  - **优化写**：**尽量减少索引数量** + **让更新尽可能高效**。
- **读写 schema 之间常有 trade-off**，可能必须决定哪个对应用更重要。

> [!note] 权衡要算比例，不只是重要度（p160）
> 要同时考虑**读 vs 写的重要性**和**它们的比例**：
> **如果写更重要，但你每一千次读才对应一次写，你可能仍然应该先优化读。**

##### Optimizing for Document Growth（p160-p161）

- 若要更新数据，**先确定文档会不会增长、增长多少**。**若增长量可预测，手工 padding 可以避免搬家，让写更快**。
- **检查 padding factor**：**若约为 1.2 或更高，考虑手工 padding**。

**手工 padding 的做法（p161）**：

```javascript
// 原始文档
{
    "_id" : ObjectId(),
    "restaurant" : "Le Cirque",
    "review" : "Hamburgers were overpriced."
    "userId" : ObjectId(),
    "tags" : []
}
// 常见更新
> db.reviews.update({"_id" : id},
... {"$push" : {"tags" : {"$each" : ["French", "fine dining", "hamburgers"]}}}})
```

**加 padding 后**：

```javascript
{
    "_id" : ObjectId(),
    "restaurant" : "Le Cirque",
    "review" : "Hamburgers were overpriced."
    "userId" : ObjectId(),
    "tags" : [],
    "garbage" : "........................................................"+
        "................................................................"+
        "................................................................"
}
```

**更新时务必 `$unset` 掉 garbage**：

```javascript
> db.reviews.update({"_id" : id},
... {"$push" : {"tags" : {"$each" : ["French", "fine dining", "hamburgers"]}}},
...  "$unset" : {"garbage" : true}})
```

| 要点 | 说明 |
|---|---|
| 原理 | **创建文档时放一个大字段（之后删掉）**，**预先分配文档将来需要的空间** |
| 时机 | **insert 时做**；若文档由 upsert 创建，用 **`$setOnInsert`** 在首次插入时创建该字段 |
| `$unset` 的幂等性 | **garbage 存在就删掉，不存在则是 no-op** |
| 字段顺序 | **若文档有一个会增长的字段，尽量让它成为文档的最后一个字段（但在 `garbage` 之前）** —— **这样 tags 增长时 MongoDB 不必重写它后面的字段，略高效** |

#### Removing Old Data（p162）

有些数据只在短时间内重要，几周/几个月后就是在浪费存储空间。**三种主流清理方式**：

| 方案 | 优点 | 缺点 |
|---|---|---|
| **① Capped collection** | **最省事**：设一个大 size，让老数据"掉队尾" | **对可执行的操作有限制**；**易受流量尖峰影响** —— 尖峰会**临时缩短它能保存的时间长度**（见 p109） |
| **② TTL collection** | **对"何时删除文档"有更细粒度的控制**；**若跟得上，可能是最简单的方案**（见 p114） | **对写入量极高的集合可能不够快** —— **它删除文档的方式和"用户发起的 remove"一样，靠遍历 TTL 索引** |
| **③ 按时间分多个集合**（如每月一个集合） | **几乎能跟上任何流量** | **围绕它构建应用更复杂**：**必须用动态集合（或数据库）名**，**可能还得查多个数据库** |

- ③ 的做法：**月份一变，应用开始用本月（空）集合，并同时在本月和上月集合里搜数据**；**超过（比如）6 个月的集合直接 drop**。

#### Planning Out Databases and Collections（p162-p163）

**集合层面**：

> [!note] 准则
> **一般 schema 相似的文档应放在同一个集合**。
> **MongoDB 通常不允许把多个集合的数据组合在一起** → **若有些文档需要一起查询或聚合，它们就适合放进一个大集合**。
> 例如：文档"形状"可能很不一样，但**只要你要聚合它们，它们就必须住在同一个集合里**。

**数据库层面两大考量**：

| 考量 | 说明 |
|---|---|
| **锁** | **每个数据库一个读写锁（read/write lock per database）** |
| **存储** | **每个数据库位于自己的文件、通常还有自己的磁盘目录** → **可以把不同数据库挂载到不同卷** |

- → **同一个库内的东西最好"质量"相近、访问模式相近、流量级别相近**。

**案例（p163）**：一个应用有 ① 日志组件（海量、低价值）② 用户集合（高价值）③ 若干用户生成数据集合（高价值）④ 社交活动集合（高流量、低重要性、几乎 append-only）。

> 按重要性拆分 → **三个数据库：`logs`、`activities`、`users`**。
> 好处：**你最高价值的数据往往也是最小的**（用户产生的数据量远不如日志）→ **你可能买不起覆盖整个数据集的 SSD，但买得起一块只给 users 的 SSD**；或者 **users 用 RAID10，logs 和 activities 用 RAID0**。

> [!warning] 多数据库的限制
> **MongoDB 一般不允许你直接把数据从一个数据库移到另一个**：
> - **不能把 MapReduce 的结果存到与执行它的数据库不同的库**；
> - **不能用 `renameCollection` 把集合从一个库移到另一个库**（可以把 `foo.bar` 改名成 `foo.baz`，但**不能**改成 `foo2.baz`）。

#### Managing Consistency（p163-p164）

- **必须先想清楚应用的读需要多一致**。MongoDB 支持的一致性级别跨度很大：**从"总是读到自己的写"到"读不知道有多旧的数据"**。
  - 报表（过去一年的活动）→ **只需要"最近几天内正确"的数据**；
  - 实时交易 → **必须立刻读到最新写入**。

**底层机制（必背）**：

> [!note] per-connection 队列
> **服务器为每条连接维护一个请求队列**。客户端发请求 → **排进该连接队列的末尾**。**该连接上的后续请求一定在已入队的操作处理完之后才发生**。
> → **单条连接对数据库有一致的视图，并且总能读到自己的写**。

> [!warning] 这是**每连接**队列，不是全局（p163 的常见困惑，必背）
> 开两个 shell = **两条连接**。**在其中一个 shell 里 insert，另一个 shell 随后的查询可能读不到该文档**；但**在同一个 shell 里 insert 后再查，一定能查到**。
> **这个行为很难手工复现**（要忙服务器上交错的 insert 与 query 才容易出现）。**开发者常在这里踩坑：在一个线程里插入数据，然后到另一个线程检查是否插入成功** → **有那么一小会儿看起来数据没插进去，然后它突然出现了**。

**driver 的连接池**（p164）：

> [!warning] Ruby / Python / Java driver 都用连接池
> 为了效率，这三个 driver **会开多条连接（一个池）并把请求分散到这些连接上**。
> **但它们都有机制保证"一串请求由同一条连接处理"**（详见 MongoDB wiki 上各语言的连接池文档）。
> **把读发给副本集 secondary 时这个问题会更大**（第 11 章）：**secondary 可能落后 primary 几秒、几分钟甚至几小时**。

应对方式：

| 方式 | 说明 |
|---|---|
| 最简单 | **若在意陈旧（staleness），就干脆把所有读发给 primary** |
| 自动脚本 | **检测 secondary 的 lag，落后太多就把它置入 maintenance mode** |
| 小集合上 | **用 `"w" : setSize` 作为 write concern**，**若 `getLastError` 没有成功返回就把后续读发给 primary** |

#### Migrating Schemas（p164-p165）

> [!tip] 无论选哪种方法，**都应该仔细记录你的应用使用过的每一个 schema**。

| 方法 | 做法 | 评价 |
|---|---|---|
| **① 让 schema 随应用演进** | **确保应用支持所有旧版本 schema**（容忍字段存在/不存在、优雅处理多种字段类型） | **会变 messy**，**尤其当版本要求互相冲突时**（一版要求有 `mobile`，一版要求**没有** `mobile` 但必须有另一个字段，还有一版认为 `mobile` 可选）→ **追踪这些要求会逐渐把代码变成 spaghetti** |
| **② 加 `version`（或 `v`）字段** | **每个文档带版本号**，用它决定应用接受哪种文档结构 | **更结构化**，**更严格地强制 schema**：**文档必须对某个版本的 schema 有效**（不一定是当前版本）。**但仍需支持旧版本** |
| **③ schema 变化时迁移全部数据** | — | **一般不是好主意** —— **MongoDB 允许动态 schema 正是为了避免迁移**，**迁移给系统压力很大** |

> [!warning] 若真要改每一个文档（p164-p165）
> **你必须确保所有文档都被成功更新**。
> **MongoDB 不支持原子的 multiupdate**（**跨多个文档时不能保证"要么全发生、要么全不发生"**）。
> **若 MongoDB 在迁移中途崩溃，你可能落得"一部分已更新、一部分未更新"的文档**。

#### When Not to Use MongoDB（p165）

**MongoDB 不擅长/不适合的三类场景**：

| # | 场景 | 说明 |
|---|---|---|
| 1 | **需要事务的系统** | **MongoDB 不支持事务**。有一些 hack 可以实现**简单的类事务语义**（尤其在**单文档**上），但**没有数据库层的强制**。你可以让所有客户端都同意遵守你设定的语义（例如"做任何操作前先检查 `locks` 字段"），但**无法阻止一个无知的或恶意的客户端把事情搞砸** |
| 2 | **跨很多维度 join 很多不同类型的数据** | **这是关系型数据库极其擅长的**。MongoDB 本来就不打算做好这件事，**而且很可能永远也不会** |
| 3 | **你用的工具不支持 MongoDB**（原文称这是"很大的、但愿是暂时的"理由） | 从 **SQLAlchemy** 到 **Wordpress**，**有成千上万的工具天生就没为支持 MongoDB 而构建**。支持 MongoDB 的工具池在增长，**但还远不及关系型数据库的生态规模** |

---

## Part III Replication

> [!abstract] Part III 主线
> 四章讲透 **副本集**：**第 9 章搭建 + 成员配置选项 → 第 10 章内部组件（**oplog**/同步/心跳/成员状态/**选举**/回滚）→ 第 11 章应用如何连接（写关注、读偏好）→ 第 12 章运维**。
> 一句话：**副本集的一切规则，几乎都能从"多数派（majority）"这一个概念推出来。**

---

### 第 9 章 Setting Up a Replica Set（p169）

> [!abstract] 本章主线
> 三件事：**副本集是什么** → **怎么搭建** → **成员有哪些配置选项**。

#### Introduction to Replication（p169）

| 概念 | 说明 |
|---|---|
| 我们之前用的 | **standalone server（独立服务器）**：单个 mongod。**上手容易，但生产上这么跑很危险** |
| 风险 | 服务器崩溃/不可用 → **数据库至少会有一段时间不可用**；硬件有问题 → **可能得把数据搬到另一台机器**；**最坏情况：磁盘或网络问题导致数据损坏或不可访问** |
| **Replication（复制）** | **在多个服务器上保存数据的相同副本**。**推荐用于所有生产部署** —— **即使一台或多台服务器出事，也能让应用继续跑、数据安全** |
| **Replica set（副本集）** | **一组服务器，其中一个是 primary（接收客户端请求），其余是 secondaries（保存 primary 数据的副本）**。**primary 崩溃时，secondaries 可以从它们中间选出一个新 primary** |

- 用了复制后：**一台服务器挂了，你仍可从集合中的其他服务器访问数据**；**某台服务器上的数据损坏或不可访问，你可以从集合中其他成员重新做一份数据副本**。

#### A One-Minute Test Setup（p170-p173）

> [!tip] 用 `ReplSetTest` 在本地玩（**不适合生产**，但熟悉复制的好办法）

```javascript
$ mongo --nodb
> replicaSet = new ReplSetTest({"nodes" : 3})
> // starts three mongod processes
> replicaSet.startSet()
> // configures replication
> replicaSet.initiate()
```

- 会在本地拉起三个 mongod，端口 **31000、31001、31002**（**注意：数据存在 `/data/db`，运行前确保该目录存在且可写**）。
- 三个 mongod 都把日志倒进当前 shell（很吵）→ **把这个 shell 搁在一边，另开一个**。

**连接 primary**：

```javascript
> conn1 = new Mongo("localhost:31000")
connection to localhost:31000
testReplSet:PRIMARY>
```

- **连接到副本集成员时提示符会变化**：`testReplSet:PRIMARY>` —— **`PRIMARY` 是该成员的状态，`testReplSet` 是该集合的标识符**（`ReplSetTest` 的默认名）。

**`isMaster()` 查看集合状态**：

```javascript
> primaryDB.isMaster()
{
    "setName" : "testReplSet",
    "ismaster" : true,
    "secondary" : false,
    "hosts" : [ "wooster:31000", "wooster:31002", "wooster:31001" ],
    "primary" : "wooster:31000",
    "me" : "wooster:31000",
    "maxBsonObjectSize" : 16777216,
    "localTime" : ISODate("2012-09-28T15:48:11.025Z"),
    "ok" : 1
}
```

- 关键字段：**`ismaster : true`（本节点是 primary）** 与 **`hosts`（集合成员列表）**。
- 若 `ismaster : false` → **看 `primary` 字段找出谁是 primary，再对那个 host/port 重复连接步骤**。

**写入 + 验证复制**：

```javascript
> for (i=0; i<1000; i++) { primaryDB.coll.insert({count: i}) }
> primaryDB.coll.count()
1000
> conn2 = new Mongo("localhost:31001")
> secondaryDB = conn2.getDB("test")
> secondaryDB.coll.find()
error: { "$err" : "not master and slaveok=false", "code" : 13435 }
> conn2.setSlaveOk()          // 注意：slaveOk 设在连接（conn2）上，不是数据库（secondaryDB）上
> secondaryDB.coll.count()
1000
> secondaryDB.coll.insert({"count" : 1001})
> secondaryDB.runCommand({"getLastError" : 1})
{ "err" : "not master", "code" : 10058, "n" : 0, ... }
```

> [!note] 两条默认行为（必背）
> 1. **secondary 默认拒绝读请求**，**以防止应用意外读到陈旧数据**（报错 `not master and slaveok=false`）。要允许在 secondary 上查询，需设置"我知道我在从 secondary 读"的标志：**`conn2.setSlaveOk()`**。
> 2. **客户端不能写 secondary** —— **secondary 只执行通过复制而来的写，不接受客户端的写**（`getLastError` 返回 `not master`）。

**自动故障转移（automatic failover）**：

```javascript
> primaryDB.adminCommand({"shutdown" : 1})   // 停掉 primary
> secondaryDB.isMaster()                      // 看谁成了新 primary
{ "ismaster" : true, "primary" : "wooster:31001", ... }
```

- **哪个 secondary 先发现 primary 挂了，哪个就会被选为 primary**。

> [!note] `isMaster` 的术语包袱（p173）
> **`isMaster` 是个非常老的命令，早于副本集，来自 MongoDB 只支持 master-slave 复制的年代**，所以**它使用副本集术语并不一致：仍把 primary 叫做 "master"**。
> **一般可以把 "master" 等同于 "primary"、"slave" 等同于 "secondary"。**

**收尾**：

```javascript
> replicaSet.stopSet()      // 在第一个 shell 里（那个满是日志输出的 shell，按几次 Enter 回到提示符）
```

**本章小结的三条关键概念（p173，必背）**：

1. **客户端可以给 primary 发所有它能发给独立服务器的操作**（读、写、命令、建索引等）。
2. **客户端不能写 secondary**。
3. **客户端默认不能读 secondary**；**显式设置"我知道我在从 secondary 读"之后才可以读**。

#### Configuring a Replica Set（p174-p175）

**场景**：已有一台 standalone mongod（`server-1:27017`）上有数据。

**步骤**：

1. **给集合起名**（任意 UTF-8 字符串，本例 `spock`）。
2. **用 `--replSet name` 重启 server-1**：

```bash
$ mongod --replSet spock -f mongod.conf --fork
$ ssh server-2
server-2$ mongod --replSet spock -f mongod.conf --fork
server-2$ exit
$ ssh server-3
server-3$ mongod --replSet spock -f mongod.conf --fork
server-3$ exit
```

3. **其他成员的数据目录应是空的**（即使第一个成员有数据）—— **它们一旦被加入集合就会自动从第一个成员克隆数据**。
4. **把 `replSet` 选项写进每个成员的 `mongod.conf`**，以后启动都生效。
5. **创建配置并发给 server-1**（由它负责传播给其他成员）：

```javascript
> config = {
    "_id" : "spock",
    "members" : [
        {"_id" : 0, "host" : "server-1:27017"},
        {"_id" : 1, "host" : "server-2:27017"},
        {"_id" : 2, "host" : "server-3:27017"}
    ]
}
> // connect to server-1
> db = (new Mongo("server-1:27017")).getDB("test")
> // initiate replica set
> rs.initiate(config)
{
    "info" : "Config now saved locally.  Should come online in about a minute.",
    "ok" : 1
}
```

| 配置项要点 | 说明 |
|---|---|
| config 的 `_id` | **必须与你命令行传入的集合名完全一致**（本例 `spock`） |
| `members` 数组 | 每个成员需要**两个字段**：**唯一的整数 `_id`** 与 **hostname** |
| 发给谁 | **新集合可以发给任意成员**；**若某成员上已有数据，必须发给那个有数据的成员**。⚠️ **不能在多个成员都有数据时初始化集合** |

> [!warning] 两条运维提示（p175）
> 1. **把独立服务器转成副本集不可避免地要有停机**（要重启 + 初始化集合）→ **即使一开始只有一台服务器，也建议把它配成"单成员副本集"**，这样以后加成员就不用停机。
> 2. **必须使用 mongo shell 配置副本集** —— **没有基于文件的副本集配置方式**。

##### rs Helper Functions（p175）

- **`rs` 是包含复制辅助函数的全局变量**（`rs.help()` 看全部）。
- **这些函数几乎总是数据库命令的包装**。例如与 `rs.initiate(config)` 等价的命令：

```javascript
> db.adminCommand({"replSetInitiate" : config})
```

> [!tip] 建议**对 helper 和底层命令都有个大概了解** —— 有时用命令形式更方便。

##### Networking Considerations（p176）

- **每个成员都必须能连上其他每一个成员（包括它自己）**。
- 若报"成员连不上其他成员"而你确信那些成员在跑 → **可能需要改网络配置以允许它们之间的连接**。

> [!warning] 不要用 localhost 作 hostname
> **副本集配置不应使用 localhost**：
> - 在一台机器上跑副本集没什么意义；
> - **localhost 在别的机器上无法正确解析**；
> - **MongoDB 允许全 localhost 的副本集用于本地测试**，但**若你把 localhost 和非 localhost 服务器混在同一个 config 里，它会抗议**。

##### Changing Your Replica Set Configuration（p176-p178）

```javascript
> rs.add("server-4:27017")
> rs.remove("server-1:27017")
Fri Sep 28 16:44:46 DBClientCursor::init call() failed
Fri Sep 28 16:44:46 query failed : admin.$cmd { replSetReconfig: { _id: "testReplSet", version: 2, members: [...] } } to: localhost:31000
Fri Sep 28 16:44:46 Error: error doing query: failed src/mongo/shell/collection.js:155
Fri Sep 28 16:44:46 trying reconnect to localhost:31000
Fri Sep 28 16:44:46 reconnect localhost:31000 ok
```

> [!warning] 那坨又大又丑的错误其实是**成功的标志**（p176，必背）
> **删除成员（或做几乎任何"除添加成员以外"的配置变更）时，shell 会报一大坨连不上数据库的错误**。**这没关系 —— 它实际上意味着重配置成功了！**
> 原因：**重配置时，primary 会把"关闭所有连接"作为重配置流程的最后一步** → **shell 会短暂断连，但下一次操作时会自动重连**。
> 更深层原因：**每次重配置集合，primary 都会短暂 step down**。它应该会立刻重新 step up，但**重配置之后有那么一两秒集合里没有 primary**。

**确认重配置成功**：

```javascript
> rs.config()
{
    "_id" : "testReplSet",
    "version" : 2,
    "members" : [
        { "_id" : 1, "host" : "server-2:27017" },
        { "_id" : 2, "host" : "server-3:27017" },
        { "_id" : 3, "host" : "server-4:27017" }
    ]
}
```

- **每次改配置，`version` 字段都会递增**，**从 version 1 开始**。

**修改已有成员（而不是增/删）** —— 用 `rs.reconfig`：

```javascript
> var config = rs.config()
> config.members[1].host = "server-2:27017"    // 有人误用 IP 加了成员 1，改回 hostname
> rs.reconfig(config)
```

> [!note] `rs.reconfig` 的定位
> **对复杂操作（修改成员配置、一次增删多个成员）`rs.reconfig` 通常比 `rs.add`/`rs.remove` 更有用**。
> **原则：创建出代表你期望配置的 config 文档，交给 `rs.reconfig`，可以做任何合法的配置变更。**

#### How to Design a Set（p178-p180）

> [!abstract] 核心概念：**副本集的一切都关乎多数派（majority）**
> - **选举 primary 需要多数派**；
> - **primary 只有在能联系到多数派时才能保持 primary**；
> - **写被复制到多数派时才是安全的**。
> **多数派定义为"集合中所有成员的一半以上"**（表 9-1）。

**表 9-1：什么是多数派（p178，必背）**

| 集合成员数 | 多数派 |
|---|---|
| 1 | **1** |
| 2 | **2** |
| 3 | **2** |
| 4 | **3** |
| 5 | **3** |
| 6 | **4** |
| 7 | **4** |

> [!warning] 多数派基于**集合的配置**，与"当前有多少成员宕机/不可用"无关
> 例：**5 成员集合中挂了 3 个**，还剩 2 个在跑 → **这 2 个达不到多数派（至少 3 个），无法选出 primary**。若其中一个是 primary，**它一发现自己联系不到多数派就会 step down** → **几秒后你的集合变成"2 个 secondary + 3 个不可达成员"**。

> [!info] 建议复习原书图表：第 179-180 页 - 图 9-1 / 图 9-2 / 图 9-3
> 核心结论：**"少数派不能选 primary"不是为了刁难用户，而是为了防止脑裂（split brain）**——
> - 图 9-1：5 成员里只剩 2 个可达 → 全是 secondary；
> - 图 9-2：**对成员来说，"网络分区"和"分区另一侧的服务器宕机"看起来完全一样**。那 3 个成员能联系到多数派，就会选出自己的 primary；
> - 图 9-3：**偶数成员时，分区两侧都没有多数派** → 两边都只剩 secondary。
> **若允许两侧各选一个 primary → 两个 primary 同时在写、数据集发散。要求多数派是避免"出现多于一个 primary"的巧妙办法。**

**不推荐的常见配置：两成员集合（p180）**

> [!warning] 一个 primary + 一个 secondary **通常不是你想要的**
> 一个成员不可用 → 另一个看不到它 → **分区两侧都没有多数派** → **你最终得到两个 secondary**。

**两种推荐配置（p180）**：

| 方案 | 优点 | 缺点 |
|---|---|---|
| **① 多数派放在一个数据中心** | **适合有"主数据中心"、希望 primary 总在那里的场景**。**只要主数据中心健康，你就有 primary** | **若该数据中心整体不可用，备用数据中心将无法选出新 primary** |
| **② 每个数据中心放相同数量的服务器 + 第三个位置放一台"打破平局"的服务器** | **适合两个数据中心"地位相等"的场景**：**任一侧的服务器一般都能看到多数派** | **需要三个独立的服务器位置** |

> [!note] 为什么 MongoDB 只支持单 primary（p180，原文解释，很有价值）
> **如果 MongoDB 支持多 primary（multimaster），上面这些复杂性就都消失了。但 multimaster 会带来它自己的一大堆复杂性**：
> **两个 primary 时你必须处理冲突写**（例如一个人在一个 primary 上更新某文档、另一个人在另一个 primary 上删除它）。
> **支持多写入者的系统里处理冲突有两种流行方式：手工对账（manual reconciliation），或让系统任意挑一个"赢家"**。
> **这两种对开发者来说都不是容易编码的模型 —— 你无法确信你写下去的数据不会在你脚下改变**。
> → **MongoDB 选择只支持单个 primary**：**这让开发更容易，但代价是副本集会有"只读"的时期**。

#### How Elections Work（p180-p181）

**流程**：

1. **secondary 联系不上 primary 时，会联系所有其他成员，请求自己被选为 primary**。
2. **其他成员做几项健全性检查（sanity checks）**：
   - 它们能否联系到"寻求选举者联系不到的"某个 primary？
   - 寻求选举的成员**在复制上是否是最新的**？
   - 是否有**优先级更高**的成员可用、更应该被选上？
3. **若寻求选举者收到多数派的"赞成（ayes）"，它成为 primary**。
4. **只要有一台服务器否决（veto），选举就被取消**。成员**在知道任何"该成员不该成为 primary"的理由时就否决**。

**日志里的巨大负数（p181，必背）**：

```
Wed Jun 20 17:44:02 [rsMgr] replSet info electSelf 1
Wed Jun 20 17:44:02 [rsMgr] replSet couldn't elect self, only received -9999 votes
```

> [!note] **否决被记为 10,000 票**
> 所以你常看到 **`-9999`** 这类数字（一个成员投了赞成、另一个否决）：
> - 1 赞成 + 1 否决 → **−9999**
> - 1 赞成 + 2 否决 → **−19999**（原文说"the election results would be 19,999"，即绝对值 19,999）
> **这些消息是正常的，不用担心。**

**"必须与复制保持同步"的具体含义（p181）**：

- **候选者（candidate）在它能联系到的成员看来必须是复制最新的**。**所有复制操作严格按时间戳升序排列**，所以**候选者必须拥有"不早于它能联系到的任何成员"的操作**。
- 例：**候选者复制到的最新操作是 op 123**，它联系其他成员，**其中一个已复制到 op 124** → **那个成员会否决候选者的选举**。候选者继续同步，**同步到 op 124 之后再次发起选举**（前提是期间没人成为 primary）→ 这次之前否决它的成员会投赞成票。

> [!warning] 常见误解：**成员总是为自己寻求选举**
> **为了简单起见，邻居不能"提名"另一台服务器当 primary，它们只能在它寻求选举时投它的票。**

#### Member Configuration Options（p181）

至今为止我们搭的集合成员都是同构的。但很多情况下你不希望成员完全一样：**你可能希望某个成员优先成为 primary，或让某个成员对客户端不可见、这样不会有读请求被路由到它**。

##### Creating Election Arbiters（p182-p183）

**动机**：两成员集合在多数派上有劣势，但**许多小规模部署的人不想保留三份数据**（觉得两份够了，第三份不值得那份管理/运维/财务成本）。

| 要点 | 说明 |
|---|---|
| **arbiter（仲裁者）** | **唯一目的就是参与选举**。**不持有数据，也不被客户端使用**，**只是为两成员集合提供多数派** |
| 部署 | 启动方式与普通 mongod 相同（**`--replSet name` + 空数据目录**）。**可以在比一般 MongoDB 更弱的服务器上当轻量进程跑** |
| 建议 | **尽量把 arbiter 放在与其他成员不同的故障域（failure domain）**，让它对集合有"外部视角" |
| 添加 | `rs.addArb("server-5:27017")`；等价写法：`rs.add({"_id" : 4, "host" : "server-5:27017", "arbiterOnly" : true})` |
| **不可逆** | **arbiter 一旦加入集合就永远是 arbiter**：**不能把它重配置成非 arbiter，反之亦然** |
| 另一用途 | **在大集群里打破平局**：偶数个节点时可能一半投 A 一半投 B，**加一个 arbiter 可以提供决定性的一票** |

> [!warning] **最多用 1 个 arbiter**（p182，必背）
> - **奇数个节点时你根本不需要 arbiter**。
> - **常见误解：应该"以防万一"多加几个 arbiter。但多加 arbiter 既不会让选举更快，也不提供任何数据安全性。**
> - 反例计算：**3 成员集合需要 2 个成员选 primary**；**加一个 arbiter 变成 4 成员集合，就需要 3 个成员** → **集合潜在更不稳定：从要求 67% 在线变成要求 75% 在线**。
> - **额外成员还会让选举变慢**；**如果你加了 arbiter 导致偶数个节点，你的 arbiter 可能造成平局，而不是防止平局**。

**arbiter 的缺点（p183）**：

> [!note] **能在"数据节点"和"arbiter"之间选时，选数据节点。**
> 场景：**2 个正常成员 + 1 个 arbiter，其中一个数据成员彻底挂了（数据不可恢复）** → **你必须从当前 primary 拷一份数据到新服务器**。
> **拷数据会给服务器很大压力，从而拖慢应用**（**拷几 GB 很轻松，超过 100 GB 就开始不切实际了**）。
> 反之，**若有 3 个数据成员**，一台彻底挂掉时有更多"回旋余地"：**可以用剩下的 secondary 来 bootstrap 新服务器，而不必依赖 primary**。
> **在"2 成员 + arbiter"场景里，primary 是你最后一份完好的数据副本，而它同时还要扛应用的负载，你还得从它身上再拷贝一份数据。**
> → **如果可能，用奇数个"正常"成员，而不是 arbiter。**

##### Priority（p183）

- **priority = 该成员有多"想"成为 primary**。**范围 0 到 100，默认 1**。

```javascript
> rs.add({"_id" : 4, "host" : "server-4:27017", "priority" : 1.5})
```

| 要点 | 说明 |
|---|---|
| **priority = 0 的特殊含义** | **永远不能成为 primary**。这类成员叫 **passive members（被动成员）** |
| 谁会当选 | **优先级最高的成员总是会被选为 primary**（前提是它能联系到多数派、且拥有最新的数据） |
| 上例行为 | **server-4 追上集合后，当前 primary 会自动 step down，server-4 选举自己**。若 server-4 因某种原因追不上，当前 primary 保持 primary |
| **安全性** | **设置优先级永远不会导致你的集合没有 primary**；**也永远不会让一个落后的成员成为 primary**（直到它追上） |

> [!warning] 重配置的限制（p183）
> **重配置必须发给"在新配置下可能成为 primary"的成员**。
> → **你无法用一次 reconfig 把当前 primary 的 priority 设为 0**；**也不能配置一个所有 priority 都是 0 的集合**。
>
> **priority 的绝对值只在"相对大小"上有意义**：**priority 为 500、1、1 的集合，行为与 2、1、1 的集合完全相同**。

##### Hidden（p184）

- **客户端不会把请求路由到 hidden 成员**，**hidden 成员也不被优先当作复制源**（但**若更理想的源不可用，它们仍会被使用**）→ **很多人用它隐藏性能较弱的服务器或备份服务器**。

```javascript
> var config = rs.config()
> config.members[2].hidden = 0
0
> config.members[2].priority = 0
0
> rs.reconfig(config)
> rs.isMaster()
{ ... "hosts" : [ "server-1:27107", "server-2:27017" ], ... }   // server-3 消失了
```

> [!warning] 原文笔误标注（p184）
> 正文说"add the **`hidden: true`** field"，但上面的示例写的是 **`config.members[2].hidden = 0`**（设为 0 而非 true）。**按语义应为 `true`**，语料与纸本一致，属印刷/示例错误。

| 要点 | 说明 |
|---|---|
| 前提条件 | **成员必须有 priority = 0 才能被隐藏**（**不能有 hidden 的 primary**） |
| 可见性差异 | **`rs.status()` 和 `rs.config()` 仍会显示该成员**，**它只是从 `isMaster()` 中消失** |
| 对客户端的影响 | **客户端连接副本集时会调用 `isMaster()` 来确定集合成员** → **hidden 成员永远不会被用于读请求** |
| 取消隐藏 | 把 `hidden` 改成 `false`，或直接删掉该选项 |

##### Slave Delay（p185）

**动机**：**数据总有可能被人肉误操作摧毁** —— 有人误 drop 了主数据库，或新部署的应用版本有 bug 把所有数据换成了垃圾。

- **`slaveDelay`** 让一个 secondary **故意滞后指定的秒数** → **若有人手滑删掉了主集合，你可以从这份"早先的相同副本"恢复**（详见 p221 "Restoring from a Delayed Secondary"）。

| 要点 | 说明 |
|---|---|
| 前提 | **`slaveDelay` 要求成员 priority = 0** |
| 配合 hidden | **若应用会把读路由到 secondary，应该把 slave delayed 成员设为 hidden**，这样读不会被路由到它 |

##### Building Indexes（p185）

- 有时 secondary 不需要与 primary 相同（或任何）索引 —— 若你**只用某个 secondary 做备份数据或离线批处理**，可指定 **`"buildIndexes" : false`**。

> [!warning] 这是一个**永久性设置**
> **指定了 `buildIndexes : false` 的成员永远不能被重配置回"正常"的建索引成员**。若想改，必须：**把它从集合中移除 → 删除它的全部数据 → 重新加回集合 → 让它从头 resync**。
> 同样，该选项**要求成员 priority = 0**。

---

### 第 10 章 Components of a Replica Set（p187）

> [!abstract] 本章主线
> 四个议题：**成员如何复制新数据** → **新成员上线（initial sync）如何工作** → **选举如何工作** → **可能的服务器与网络故障场景**。

#### Syncing（p187-p188）

**核心机制：oplog**

| 要点 | 说明 |
|---|---|
| 是什么 | **MongoDB 通过保存一份操作日志（a log of operations，即 oplog）来实现复制**，**包含 primary 执行的每一次写** |
| 在哪 | **primary 上 `local` 数据库里的一个 capped collection**。**secondaries 查询这个集合来取要复制的操作** |
| 每个 secondary 也有自己的 oplog | **记录它从 primary 复制的每一个操作** → **任何成员都可以作为任何其他成员的同步源** |
| 同步动作顺序 | **secondaries 从同步源取操作 → 把操作应用到自己的数据集 → 再把操作写进 oplog** |
| 失败处理 | **若应用某个操作失败**（**只应发生在底层数据已损坏、或与 primary 数据不一致时**），**secondary 会退出** |

> [!info] 建议复习原书图表：第 188 页 - 图 10-1
> 核心结论：**oplog 保存一份"已发生写操作"的有序列表；每个成员都有自己的一份 oplog 副本，除了一定的 lag 外应与 primary 的完全相同。**
> 复习要点：**oplog 是"可重放"的**——**重放 oplog 操作多次与重放一次结果相同**，这是 MongoDB 崩溃恢复能正确的前提。

**secondary 重启后**：**从自己 oplog 的最后一个操作开始同步**。**因为操作是先应用到数据再写进 oplog，secondary 可能重放它已经应用过的操作** —— **MongoDB 就是为正确处理这一点而设计的**。

**oplog 大小与"爆炸"（p188，重要）**：

- oplog 是固定大小，**只能容纳一定数量的操作**。
- **一般 oplog 的消耗速率与写入系统的速率大致相同**：**primary 上每分钟写 1 KB，oplog 大约也每分钟填满 1 KB**。
- **但有例外**：**影响多个文档的操作（如 remove 或 multi-update）会被"炸开"成许多 oplog 条目** —— **primary 上的一个操作会被拆成"每个受影响文档一条"oplog op**。
  - 例：**`db.coll.remove()` 删掉 100 万个文档 → 变成 100 万条"一次删一个文档"的 oplog 条目**。
  - → **做大量批量操作时，oplog 可能比你预期的填满得快得多**。

##### Initial Sync（p188-p190）

**触发**：成员启动时会**检查自己是否处于能开始从别人同步的有效状态**；**若不是，就尝试从集合的另一个成员做一份完整的数据拷贝**。

**七个步骤（可在 mongod 日志里跟踪，p188-p190，必背）**：

| # | 步骤 | 日志要点 |
|---|---|---|
| 1 | **前置记账**：选一个同步源、在 `local.me` 里为自己创建标识符、**删掉所有已存在的数据库**以从干净状态开始 | `replSet initial sync pending` / `syncing to: server-1:27017` / `build index local.me { _id: 1 }` / **`replSet initial sync drop all databases`** / `dropAllDatabasesExceptLocal 1` |
| 2 | **Cloning（克隆）**：从同步源初拷所有记录。**通常是最耗时的部分** | `replSet initial sync clone all databases` / `cloning db: db1` / `allocating new datafile /data/db/db1.ns, filling with zeroes...` |
| 3 | **第一次应用 oplog**：应用在克隆期间发生的操作。**可能需要重新克隆某些被搬走、因而被 cloner 漏掉的文档** | **`oplog sync 1 of 3`** / `replication update of non-mod failed: {...}` / **`adding missing object`** / `missing object not found on source. presumably deleted later in oplog` |
| 4 | **第二次应用 oplog**：应用"第一次应用 oplog 期间"发生的操作 | **`oplog sync 2 of 3`** —— 一般波澜不惊地过去，**与第一次的区别是不应再有任何东西需要重新克隆** |
| 5 | **建索引**：此时数据应精确匹配 primary 上某个时刻的数据集 → 开始建索引。**集合大或索引多时相当耗时** | `replSet initial sync building indexes` / `cloning indexes for : db1` / `build index db.allObjects { someColl: 1 }` / `build index done. scanned 209844 total records. 1.96 secs` |
| 6 | **最后一次应用 oplog**：**唯一目的是防止成员在仍远远落后于同步源时就变成 secondary**，应用在索引构建期间发生的所有操作 | **`oplog sync 3 of 3`** |
| 7 | **完成，转入正常同步，成为 secondary** | `replSet initial sync done` / `replSet syncing to: server-1:27017` / **`replSet SECONDARY`** |

> [!warning] 三条运维警告（p188-p190）
> 1. **第 1 步会删除 mongod 数据目录里的所有现有数据** —— **只在"你不想要数据目录里的数据、或已把它挪到别处"时才做 initial sync**，**因为 mongod 的第一个动作就是全删**。
> 2. **从运维角度 initial sync 很简单**（起一个 mongod + 干净数据目录），但**通常更推荐从备份恢复（第 22 章）** —— **从备份恢复往往比通过 mongod 拷全部数据更快**。
> 3. **克隆会毁掉同步源的工作集**：**许多部署最终会有一批"频繁访问、常驻内存"的数据子集**；**做 initial sync 会强制成员把所有数据都换页进内存，把这些热数据挤出去** → **原本由 RAM 中的数据处理的请求突然被迫走磁盘，成员可能急剧变慢**。**但对小数据集、有余量的服务器，initial sync 是个又好又简单的选择。**

**最常见的问题（p190）**：**第 2 步（克隆）或第 5 步（建索引）耗时太久** → **新成员"掉出"同步源 oplog 的末尾**：**它落后太多，同步源的 oplog 已经覆盖了它需要用来继续复制的数据，再也追不上**。

> [!warning] 这个状态无法修复
> **除了"换个不那么忙的时间再试 initial sync"或"从备份恢复"，没有别的办法**。**一旦成员掉出同步源的 oplog，initial sync 就无法继续。**

##### Handling Staleness（p190-p191）

- **若 secondary 落后同步源上正在执行的操作太多，它就会变 stale（陈旧）**。**stale secondary 无法继续追赶**，**因为同步源 oplog 里的每个操作都太超前了 —— 若继续同步它就会跳过操作**。
- 成因：**该 secondary 有过停机、写压力超过它的处理能力、或它忙于处理读**。

**自救行为**：**stale 时它会依次尝试从集合的每个成员复制，看有没有谁的 oplog 更长、可以让它 bootstrap**。若没有任何成员的 oplog 足够长，**该成员的复制会停止，需要完全 resync 或从更新的备份恢复**。

> [!tip] 预防：oplog 要大（p191）
> **为避免 secondary 失步，重要的是让 oplog 足够大，使 primary 能存下很长的操作历史。**
> **更大的 oplog 显然会用更多磁盘空间，但这通常是个好买卖** —— **磁盘往往便宜，而且 oplog 通常只有一小部分在被使用，因此占不了多少 RAM**。
> oplog 容量规划详见 p220 "Resizing the Oplog"。

##### Heartbeats（p191）

- 成员需要知道其他成员的状态：**谁是 primary、可以从谁同步、谁挂了**。
- **每个成员每 2 秒向集合中其他每个成员发一次心跳请求（heartbeat request）** —— 一条**检查大家状态的短消息**。
- **最重要的功能之一：让 primary 知道它能否联系到多数派**。**若 primary 再也联系不到多数服务器，它会把自己降级为 secondary**。

##### Member States（p191-p192）

**正常状态**：

| 状态 | 含义 |
|---|---|
| **STARTUP** | **成员刚启动时的状态** —— MongoDB **正在尝试加载该成员的副本集配置**。**配置加载完成后转入 STARTUP2** |
| **STARTUP2** | **贯穿整个 initial sync 过程**；普通成员上**只应持续几秒**。它只是 fork 出几个线程处理复制和选举，然后转入 RECOVERING |
| **RECOVERING** | **成员运行正常但不可用于读**。**这个状态有点"重载"**：① **启动时所有成员都会短暂经过它**（要先做几项检查确认状态有效才接受读），之后成为 secondary；② **compact 等长时间运行的操作期间**；③ **响应 `replSetMaintenance` 命令时**（见 p213）；④ **落后太多追不上时**。⚠️ ④ **一般是需要 resync 的失败状态**；**成员此时不进入 error 状态，是因为它还怀着希望：某天会有成员带着足够长的 oplog 上线，让它 bootstrap 回非陈旧状态** |
| **ARBITER** | arbiter 有特殊状态，**正常运行时应始终处于 ARBITER** |

**异常/问题状态**：

| 状态 | 含义 |
|---|---|
| **DOWN** | **成员本来是 up，然后变成不可达**。⚠️ **被报为 "down" 的成员实际上可能仍然是 up，只是因网络问题不可达** |
| **UNKNOWN** | **某成员从未成功联系过另一个成员，所以它不知道对方处于什么状态**。一般表示**那个 unknown 成员已宕机，或两者之间有网络问题** |
| **REMOVED** | **已被从集合中移除的成员的状态**。**若被移除的成员又被加回集合，它会转回"正常"状态** |
| **ROLLBACK** | **成员正在回滚数据时**（见 p193）。**回滚过程结束后，服务器会先转回 RECOVERING，然后成为 secondary** |
| **FATAL** | **发生了无法纠正的错误，该成员已放弃正常运行**。应查看日志找原因（**`grep "replSet FATAL"` 找到它进入 FATAL 状态的那个点**）。**一般必须关掉服务器并 resync，或从备份恢复** |

##### Elections（p192-p193）

- **成员在联系不到 primary（且自身有资格成为 primary）时会发起选举** → **向它能联系到的所有成员发出通知**。
- **这些成员可能知道"该成员不适合当 primary"的理由**：**它复制落后了**，或**已存在一个它联系不到的 primary** → **此时其他成员不会允许选举进行**。
- **无异议则投票**。**获得多数派选票 → 选举成功，转入 primary 状态**；**未获多数 → 保持 secondary，稍后可能再试**。
- **primary 会一直当 primary，直到**：**联系不到多数成员**、**宕机**、**被 step down**、**集合被重配置**。

**选举耗时（p193，必背）**：

| 场景 | 耗时 |
|---|---|
| **网络健康 + 多数服务器在线（理想）** | **很快**：**成员最多 2 秒发现 primary 挂了**（心跳间隔），**然后立刻发起选举**，**选举本身只需几毫秒** |
| **非理想**（网络问题、服务器过载响应太慢） | **心跳最长要 20 秒才超时**；**若此时选举打成平局，所有人还要再等 30 秒才能尝试下一次选举** → **若一切都不顺，一次选举可能要几分钟** |

##### Rollbacks（p193-p196）

**问题根源**：**若 primary 做了一次写，但在 secondaries 有机会复制它之前就挂了，下一个被选出的 primary 可能没有这次写**。

> [!info] 建议复习原书图表：第 193-195 页 - 图 10-2 / 10-3 / 10-4 / 10-5
> 核心结论：**回滚（rollback）用于撤销"故障转移前未复制出去"的操作**——
> - 图 10-2：两个数据中心的布局（一侧 primary + 1 个 secondary，另一侧 3 个 secondary）；
> - 图 10-3：**跨数据中心复制比数据中心内慢** → 分区时一侧已到 op 126，另一侧还没收到；
> - 图 10-4：**另一侧仍能联系到多数派（5 个里的 3 个）→ 它们中会选出一个新 primary 并开始接受自己的写**；
> - 图 10-5：**A 显然在复制 op 126−128 之前就崩了，B 上没有这三个操作却有更新的操作 → A 必须先回滚这三个操作才能继续同步**。

**回滚过程（p195，必背）**：

1. 网络修复后，**第一数据中心的服务器会去找 op 126 以便从其他服务器开始同步，但找不到** → **A 和 B 开始 rollback 过程**。
2. **它们在另一侧数据中心的 oplog 里往回找共同点** → 找到 **op 125 是最近一个匹配的操作**。
3. **该服务器遍历它拥有的那些操作，把"每个受这些操作影响的文档"的**它自己的版本**写到数据目录下 rollback 目录里的 `.bson` 文件**（例如 op 126 是一次 update，它就把被 126 更新的文档写到 `collectionName.bson`）。
4. **然后从当前 primary 拷贝该文档的版本**。

**典型回滚日志（p195）**：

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
Fri Oct  7 06:30:35 [rsSync] replSet replSet rollback 3 fixup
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

**解读**：**服务器开始从 server-1 同步，发现同步源上找不到它最新的操作 → 进入 rollback 状态**（`replSet ROLLBACK`）。**第 2 步找到两个 oplog 的共同点（26 秒之前）** → 开始从自己的 oplog 里撤销最近 26 秒的操作。

**如何把被回滚的操作重新应用到当前 primary（p196，必背）**：

1. **用 `mongorestore` 把它们加载到一个临时集合**：

```bash
$ mongorestore --db stage --collection stuff \
> /data/db/rollback/important.stuff.2012-12-19T18-27-14.0.bson
```

2. **用 shell 检查这些文档**，**与它们原来所在集合的当前内容对比**。例如：若有人在回滚成员上建了"普通"索引、而在当前 primary 上建了唯一索引 → **你要确认回滚出来的数据里没有重复，有就先解决**。
3. **在 staging 集合里调整出你满意的版本**，再加载进主集合：

```javascript
> staging.stuff.find().forEach(function(doc) {
...     prod.stuff.insert(doc);
... })
```

- **若集合是纯插入（insert-only），可以直接把回滚文档加载进去**；**若集合上有更新，合并回滚数据时要更小心**。

> [!warning] 一个常被滥用的配置：票数（votes）
> **操纵每个成员的票数几乎都不是你想要的，而且会导致大量回滚**（正因如此，上一章的成员属性清单里没有收录它）。
> **除非你准备好应付频繁的回滚，否则不要改票数。**（防止回滚的更多信息见第 11 章。）

##### When Rollbacks Fail（p197）

> [!warning] 回滚失败的阈值（必背）
> **某些情况下 MongoDB 判定回滚规模太大而无法执行**：
> - **要回滚的数据超过 300 MB**，或
> - **要回滚约 30 分钟的操作**
>
> **此时你必须对这个卡在 rollback 状态的节点做 resync。**
> **最常见成因：secondaries 本来就 lag，这时 primary 挂了** → **若其中某个 secondary 成为 primary，它会缺失大量来自旧 primary 的操作**。
> **避免成员卡在 rollback 的最好办法：让 secondaries 尽可能保持最新。**

---

### 第 11 章 Connecting to a Replica Set from Your Application（p199）

> [!abstract] 本章主线
> 三件事：**连接与故障转移如何工作** → **如何在写操作上等待复制** → **如何把读路由到正确的成员**。

#### Client-to-Replica-Set Connection Behavior（p199-p200）

- **从应用的角度看，副本集的行为与独立服务器非常像**。**默认情况下客户端库会连到 primary 并把所有流量路由给它** —— **你可以像在对一台独立服务器读写，而副本集在后台悄悄维护着热备**。
- **连接副本集与连接单台服务器类似**：**用你 driver 里的 `MongoClient` 等价物，并提供一组 seed**（seed 就是副本集的成员）。**不必列出所有成员**（列了也行）：**driver 连上 seed 后会从它们那里发现其他成员**。
- 连接串形如：`"mongodb://server-1:27017,server-2:27017"`。

| 情形 | 行为 |
|---|---|
| primary 挂了 | **driver 会自动找到新 primary（一旦选出）并尽快把请求路由过去** |
| **没有可达的 primary** | **应用无法执行写**。**可能只持续很短时间（选举期间），也可能持续很长时间（没有可达成员能成为 primary）**。**默认 driver 在这期间不服务任何请求（读和写都不）**，但**可以可选地让 secondary 承担读请求** |

> [!note] 为什么 driver 不"隐藏"整个选举过程（p200，很有价值）
> 很多人希望 driver 把"primary 消失 + 选出新 primary"整个过程对用户隐藏起来。**但这在很多情况下既不可能也不可取，所以没有 driver 这么做**：
> 1. **driver 只能把"没有 primary"隐藏有限长的时间** —— **一个集合可能永远没有 primary**。
> 2. **driver 之所以发现 primary 挂了，往往是因为某个操作失败了** → **这意味着 driver 并不知道 primary 在挂掉之前是否处理了该操作**。
>
> → **driver 把这个决定留给用户**：**若很快选出了新 primary，你要在新 primary 上重试这个操作吗？假设它在旧 primary 上已经成功了？还是去检查新 primary 上有没有这个操作？** 哪种策略合理取决于你的应用。
> **没有通用办法能知道"服务器崩溃前某个操作是否成功"**，但**根据你的应用你可以设计定制方案**。例如：driver 刚插入 `{"_id" : 1}` 就收到"primary 崩溃"的错误 → **重连到新选出的 primary 后，它可以检查 `{"_id" : 1}` 是否存在**。

#### Waiting for Replication on Writes（p200-p201）

```javascript
> db.runCommand({"getLastError" : 1, "w" : "majority"})
{
    "n" : 0,
    "lastOp" : Timestamp(1346790783000, 1),
    "connectionId" : 2,
    "writtenTo" : [
        { "_id" : 0 , "host" : "server-0" },
        { "_id" : 1 , "host" : "server-1" },
        { "_id" : 3 , "host" : "server-3" }
    ],
    "wtime" : 76,
    "err" : null,
    "ok" : 1
}
```

| 要点 | 说明 |
|---|---|
| `"w"` 参数 | **强制 `getLastError` 一直等待，直到给定数量的成员拥有最后一次写** |
| **`"majority"` 关键字** | MongoDB 为 `"w"` 提供的特殊关键字，表示"多数派" |
| **`writtenTo`** | **`getLastError` 输出里的新字段**。**只有使用了 `"w"` 选项才会出现**，**是"上次操作被复制到"的服务器列表** |

> [!warning] 必须设 `wtimeout`（p201，必背）
> 设想：只有 primary 和一个 arbiter 在线 → **primary 无法把写复制到集合中的任何其他成员** → **`getLastError` 不知道该等多久，于是它会永远等下去**。
> → **应始终把 `wtimeout` 设为一个合理的值**。**`wtimeout` 是 `getLastError` 的另一个选项，以毫秒为单位指定命令在返回失败前应该等多久**（意为：MongoDB 没能在指定时间内复制到 `"w"` 个成员）。
> ```javascript
> > db.runCommand({"getLastError" : 1, "w" : "majority", "wtimeout" : 1000})   // 等 1 秒
> ```
> **超时可能由多种原因造成**：其他成员宕机、lag、或因网络问题不可用。
> ⚠️ **`getLastError` 超时并不意味着写失败了** —— **只表示它在指定时间内没能复制到足够远**。**该写在它已经到达的服务器上仍然存在，并会尽快继续传播到集合中的其他成员。**

> [!tip] `"w"` 的另一个常见用途：**给写做节流（throttle）**
> **MongoDB 允许你"写得太快"** —— 它会让你往 primary 写得飞快，快到 secondaries 跟不上。
> **常见防范手段：周期性地用 `"w"` 设为大于 1 的值调用 `getLastError`**，这会**强制该连接上的写等待复制**。
> ⚠️ **它只阻塞那条连接上的写** —— **其他连接上的写仍可继续**。
> **想让应用行为合理且健壮**：**定期用 `"majority"` 和一个合理的超时调用 `getLastError`**；**一旦它开始超时，就去查集合出了什么问题**。

##### What Can Go Wrong?（p201-p202）

**场景**：应用给 primary 发一次写 → 调用 `getLastError`（**不带** `"majority"`）→ 收到"写成功"的确认 → **但 primary 在任何 secondary 有机会复制该写之前就崩溃了**。

- 后果：**应用以为它能访问到那次写**（`getLastError` 确认成功了），**但副本集当前的成员都没有它的副本**。
- 之后某 secondary 被选为 primary 并开始接受新写。**旧 primary 恢复上线后，会发现自己有一些当前 primary 没有的写** → **它会撤销任何与当前 primary 操作序列不匹配的操作**。
- **这些操作并没有丢失**，但**它们被写进了特殊的 rollback 文件，必须由管理员手工应用到当前 primary**。
- **MongoDB 无法自动应用这些写，因为它们可能与崩溃之后发生的其他写冲突** → **在管理员应用回滚文件之前，这次写实质上消失了**。

> [!note] 写入多数派如何避免这种情况
> 若应用一开始用的是 **`"w" : "majority"`** 并得到成功确认 → **新 primary 必须拥有该写的副本才能被选上**（**成员必须是最新的才能被选为 primary**）。
> 若 `getLastError` 失败 → **应用会知道该重试**，因为**这次写在 primary 崩溃前没有传播到多数派**。

##### Other Options for "w"（p202）

```javascript
> db.runCommand({"getLastError" : 1, "w" : 2, "wtimeout" : 500})
```

| 要点 | 说明 |
|---|---|
| 数字含义 | **等待 write 到达 2 个成员（primary + 1 个 secondary）** |
| ⚠️ **"w" 的值包含 primary** | **若你想让写传播到 n 个 secondaries，应该把 `"w"` 设为 n+1** |
| **`"w" : 1`** | **与完全不传 `"w"` 相同** —— 它只检查写在 primary 上成功，而这正是 `getLastError` 本来就做的事 |
| 缺点 | **用字面数字的话，副本集配置一变你就得改应用** |

#### Custom Replication Guarantees（p202-p204）

**背景**：写多数派被认为是"安全的"，但有些集合有更复杂的需求 —— **你可能想确保写到达每个数据中心至少一台服务器**，或**非隐藏节点的多数派**。

##### Guaranteeing One Server per Data Center（p202-p203）

**动机**：**数据中心之间的网络问题比数据中心内部的常见得多**，**整个数据中心失联也比"等量服务器分散在多个数据中心各自出问题"更可能发生**。

**两步**：

**① 用 `tags` 给成员按数据中心分类**（`tags` 是对象，每个成员可以有多个 tag，例如 `{"dc": "us-east", "quality" : "high"}`）：

```javascript
> var config = rs.config()
> config.members[0].tags = {"dc" : "us-east"}
> config.members[1].tags = {"dc" : "us-east"}
> config.members[2].tags = {"dc" : "us-east"}
> config.members[3].tags = {"dc" : "us-east"}
> config.members[4].tags = {"dc" : "us-west"}
> config.members[5].tags = {"dc" : "us-west"}
> config.members[6].tags = {"dc" : "us-west"}
```

**② 在副本集配置里加 `getLastErrorModes` 规则**

```javascript
> config.settings = {}
> config.settings.getLastErrorModes = [{"eachDC" : {"dc" : 2}}]
> rs.reconfig(config)
> db.foo.insert({"x" : 1})
> db.runCommand({"getLastError" : 1, "w" : "eachDC", "wtimeout" : 1000})
```

| 规则构成 | 说明 |
|---|---|
| **`name`** | 规则名，**应描述规则做什么**（客户端调用 `getLastError` 时会用这个名字），如 `eachDC`，或更抽象的 `user-level safe` |
| **`key`** | **tags 里的 key 字段**（本例 `dc`） |
| **`number`** | **满足该规则所需的"组数"**（本例 2：us-east 至少一个 + us-west 至少一个）。⚠️ **number 永远表示"至少来自 number 个组各一台服务器"** |

- **`getLastErrorModes` 位于副本集配置的 `settings` 子对象里**（`settings` 含若干集合级可选设置）。

> [!note] 规则的好处：**与应用开发者解耦**
> 规则对应用开发者是**抽象的**：**他们不必知道 "eachDC" 里有哪些服务器**，**而且规则可以变，应用不必跟着改** —— **你可以加一个数据中心或换集合成员，应用无需知情**。

##### Guaranteeing a Majority of Nonhidden Members（p204）

- 场景：**hidden 成员有点像"二等公民"** —— **你永远不会 failover 到它们，它们也肯定不承担任何读** → **你可能只关心非隐藏成员收到了写，让 hidden 成员自己去慢慢追**。
- 例：5 个成员 host0~host4，host4 是 hidden。**要保证非隐藏成员的多数派有该写，即 host0~host3 中至少 3 个**：

```javascript
> var config = rs.config()
> config.members[0].tags = [{"normal" : "A"}]
> config.members[1].tags = [{"normal" : "B"}]
> config.members[2].tags = [{"normal" : "C"}]
> config.members[3].tags = [{"normal" : "D"}]
// hidden 成员 host4 不给 tag
> config.settings.getLastErrorModes = [{"visibleMajority" : {"normal" : 3}}]
> rs.reconfig(config)
> db.runCommand({"getLastError" : 1, "w" : "visibleMajority", "wtimeout": 1000})
```

##### Creating Other Guarantees（p204）

**两步通法**：

1. **用键值对给成员打 tag**。**key 描述分类**（如 `data_center`、`region`、`serverQuality`）；**value 决定该服务器在该分类下属于哪个组**（如 `data_center` 下有 `us-east`、`us-west`、`aust`）。
2. **基于这些分类创建规则**。规则形式永远是 **`{"name" : {"key" : number}}`**，**含义是"在 number 个组里，每组至少一台服务器拥有该写才算成功"**。例如 `{"twoDCs" : {"data_center" : 2}}` = 至少两个被 tag 的数据中心各有一台服务器确认该写。

> [!tip] 原文建议
> **规则是配置复制的极强大手段，但理解和配置起来也复杂。除非你有相当复杂的复制需求，用 `"w" : "majority"` 就足够安全了。**

#### Sending Reads to Secondaries（p205）

- **默认 driver 把所有请求路由到 primary**。**可以通过在 driver 里设置 read preference 来改**（读偏好让你指定查询应发给哪类服务器）。

> [!warning] 原文立场鲜明：**把读请求发给 secondary 通常是个坏主意**
> **有一些特定场景是合理的，但你一般应该把所有流量发给 primary。**
> **如果你在考虑把读发给 secondaries，务必非常仔细地权衡利弊再允许它。**

##### Consistency Considerations（p205-p206）

| 论点 | 说明 |
|---|---|
| **需要强一致读的应用不应从 secondary 读** | **secondaries 通常应在 primary 之后几毫秒内，但这没有保证** —— **由于负载、配置错误、网络错误或其他问题，它们可能落后几分钟、几小时甚至几天**。**客户端库无法判断一个 secondary 有多新**，**所以它们会愉快地把查询发给远远落后的 secondary**。**把 secondary 从客户端读中隐藏是可行的，但那是手工过程** |
| **需要"读自己的写"的应用** | **不应把读发给 secondary**（**除非该写用 `"w"` 等待复制到了所有 secondaries**）。否则应用可能**写成功了、然后去读这个值却找不到**（因为读被发到了还没复制到的 secondary）。**客户端发出请求的速度可以比复制拷贝操作的速度更快** |
| **总是发给 primary** | **把 read preference 设为 `Primary`**（或干脆不动，因为它就是默认值）。**若没有 primary，查询会报错** → **应用无法在 primary 宕机期间查询**。但如果**你的应用能容忍故障转移或网络分区期间的停机**，或**陈旧数据不可接受**，这当然是可接受的选项 |

##### Load Considerations（p206-p207）

- 很多人把读发给 secondaries 是为了**分摊负载**（例：服务器每秒只能撑 10,000 查询，而你需要 30,000）。

> [!warning] 这是危险的扩容方式（p206-p207，必背）
> **因为很容易意外把系统压垮，而且一旦压垮很难恢复。**
>
> **死亡螺旋（death spiral）推演**：
> 1. 30,000 读/秒 → 建一个 4 成员副本集，**每个 secondary 都远低于其最大负载，系统运行完美**。
> 2. **直到其中一个 secondary 崩溃。**
> 3. 现在**剩下的每个成员都在承担 100% 的极限负载**。若你要重建那个崩溃的成员，**它可能需要从其他服务器拷数据，把剩下的服务器压垮**。
> 4. **服务器过载通常会让它表现更慢**，**进一步降低集合的容量**，**迫使其他成员承担更多负载，导致它们也变慢** → **死亡螺旋**。
> 5. **过载还会让复制变慢**，让剩下的 secondaries 落后 → **突然之间你有一个成员宕机、一个成员 lag、一切都过载到没有任何回旋余地**。
>
> 即使你规划得更好（用 5 台而不是 4 台），**即使只损失了你预期的服务器数量，你仍然得在其他服务器压力比平时更大的情况下去修复局面**。
>
> **更好的选择：用分片来分摊负载**（第 13 章）。

##### Reasons to Read from Secondaries（p206-p207）

**合理的几种情况**：

| 场景 | 读偏好 | 说明 |
|---|---|---|
| **primary 挂了也想能读**（且能容忍读有些陈旧） | **`Primary preferred`** | **这是把读分发到 secondaries 最常见的用例**：**你想在集合失去 primary 时有一个临时的只读模式** |
| **低延迟读** | **`Nearest`** | **根据 driver 到成员的平均 ping 时间，把请求路由到延迟最低的成员**。**若你的应用需要在多个数据中心低延迟访问同一个文档，这是唯一办法** |
| **能在任意陈旧数据下正常运行** | **`Secondary`** | **总是把读发给 secondary**。**若没有可用 secondary 就报错，而不是发给 primary**。适合"完全不在意陈旧数据、只想让 primary 只干写"的应用。**若你对数据陈旧有任何顾虑，不推荐** |
| 同上但想有兜底 | **`Secondary preferred`** | **有 secondary 就发给 secondary；没有就发给 primary** |
| **读负载与写负载截然不同**（读的是与写完全不同的数据；想要几十个用于离线处理的索引却不想放 primary 上） | — | **可以搭一个索引与 primary 不同的 secondary**。此时**你大概应该从 driver 直接连到它，而不是用副本集连接** |

> [!note] 两条关键补充
> 1. **若你的文档更"基于位置"（这个数据中心的 app server 需要低延迟访问某些数据，另一个数据中心的 app server 需要低延迟访问另一些数据）→ 这应该用分片来做**。
> 2. ⚠️ **如果你的应用既要求低延迟读、又要求低延迟写，你必须使用分片** —— **副本集只允许在一个位置写（primary 在哪就在哪写）**。

- **从"可能还没复制完所有写"的成员读，你必须愿意牺牲一致性**；**或者你可以牺牲写速度**，等到写被复制到所有成员。
- **可以组合使用**：**某些读必须来自 primary → 用 `Primary`**；**另一些读可以不是最新 → 用 `Primary preferred`**；**某些请求要低延迟胜过一致性 → 用 `Nearest`**。

---

### 第 12 章 Administration（p209）

> [!abstract] 本章主线
> 五个议题：**对单个成员做维护的技巧** → **各种场景下配置集合** → **获取 oplog 信息并调整其大小** → **一些更" exotic"的集合配置** → **从 master-slave 转换到副本集**。

#### Starting Members in Standalone Mode（p209-p210）

**动机**：**很多维护任务无法在 secondary 上做**（因为涉及写）、**也不该在 primary 上做**。

```javascript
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

**以 standalone 模式启动**：

```bash
$ mongod --port 30000 --dbpath /var/lib/db
```

| 要点 | 说明 |
|---|---|
| 去掉什么 | **去掉 `replSet` 选项** → 变成普通的 standalone mongod，可读写 |
| **换端口** | **让它监听一个不同的端口**，**这样集合中的其他服务器找不到它**（我们不希望其他服务器能联系到它） |
| **保持 dbpath 不变** | 因为我们启动它的目的通常就是**要操作这台服务器的数据** |
| 其他成员的视角 | **其他成员会尝试在 27017 上连接它，并认为它已宕机** |
| 维护结束 | **关掉它，用原来的选项重启** → **它会与集合其余部分自动同步，复制它"离开期间"错过的所有操作** |

#### Replica Set Configuration（p210）

> [!warning] 副本集配置始终保存在 **`local.system.replset` 集合**里的一个文档中，**该文档在所有成员上相同**。
> **绝不要用 update 更新这个文档。始终使用 `rs` helper 或 `replSetReconfig` 命令。**

##### Creating a Replica Set（p210）

```javascript
> var config = {
... "_id" : setName,
... "members" : [
...     {"_id" : 0, "host" : host1},
...     {"_id" : 1, "host" : host2},
...     {"_id" : 2, "host" : host3}
... ]}
> rs.initiate(config)
```

- **应始终给 `rs.initiate` 传一个 config 对象**。**若不传，MongoDB 会尝试自动生成一个单成员副本集的配置** —— **它可能不会用你想要的 hostname，也可能配不好集合**。
- **只在一个成员上调用 `rs.initiate`** —— **收到 initiate 的那个成员会把配置传给其他成员**。

##### Changing Set Members（p211）

```javascript
> rs.add("spock:27017")
> rs.add({"_id" : 5, "host" : "spock:27017", "priority" : 0, "hidden" : true})
> rs.remove("spock:27017")
```

- **新成员的数据目录要么为空（会 initial sync），要么有来自另一个成员的数据副本**（备份/恢复见第 22 章）。
- **在 primary 上添加新成员**；**移除时按 `host` 字段移除**。

**改成员设置的限制（p211，必背）**：

| 不能做 | — |
|---|---|
| ❌ 不能改成员的 `_id` | — |
| ❌ 不能把你发送 reconfig 的那个成员（通常是 primary）的 priority 设为 0 | — |
| ❌ 不能把 arbiter 变成非 arbiter，反之亦然 | — |
| ❌ 不能把 `"buildIndexes" : false` 的成员改成 `true` | — |
| ✅ **可以改成员的 `host` 字段** | 所以**若你 host 填错了（比如用了公网 IP 而不是内网 IP），之后可以改回来** |

```javascript
> var config = rs.config()
> config.members[0].host = "spock:27017"
spock:27017
> rs.reconfig(config)
```

> 通用套路：**用 `rs.config()` 取配置 → 改你想改的部分 → 把新配置传给 `rs.reconfig()`**。

##### Creating Larger Sets（p211-p212）

> [!note] 上限（必背）
> **副本集最多 12 个成员，其中只有 7 个有投票权。**
> 目的是 **减少"每个人给其他每个人发心跳"所需的网络流量**，并**限制选举耗时**。
> **若你需要超过 11 个 secondaries，见 p225 "Master-Slave"。**

- **创建超过 7 个成员的副本集时，每多出来的成员都必须给 0 票**：

```javascript
> rs.add({"_id" : 7, "host" : "server-7:27017", "votes" : 0})
```

- **这些成员不能投赞成票，但仍然可以 veto（否决）**。

> [!warning] 尽量不要改 votes（p212，原文强调）
> **票数对选举和一致性保证有着奇怪的、非直觉的影响。**
> **只有在两种情况下才用 votes：① 创建超过 7 个成员的集合；② 你想阻止自动故障转移**（见 p226）。
> **常见误解：开发者错误地以为"某成员票数更多会让它更可能成为 primary"（并不会）。**
> **若你想让某成员优先被选为 primary，请用 priorities**（见 p183）。

##### Forcing Reconfiguration（p212）

- **场景**：**你永久失去了多数派，需要在没有 primary 的情况下重配置集合**。
- 通常 reconfig 要发给 primary；此时可以**把 reconfig 发给一个 secondary，并加 `"force"` 选项**：

```javascript
> rs.reconfig(config, {"force" : true})
```

| 要点 | 说明 |
|---|---|
| 规则 | **强制重配置遵循与正常重配置相同的规则**：**必须发送一个合法、格式正确、选项正确的配置**。**`force` 不允许非法配置，它只是允许 secondary 接受 reconfig** |
| version 跳变 | **强制重配置会把副本集的 `version` 号增加很大一截**（**你可能看到它跳了几千**）。**这是正常的**：**为了防止版本号冲突**（以防网络分区两侧都发生了 reconfig） |
| 传播限制 | **其他成员只有在"认得出发送服务器是自己当前配置中的成员"时，才会采纳配置变更** → **若部分成员改了 hostname，你应该从一个保留了旧 hostname 的成员上强制重配置** |
| 极端情况 | **若所有人都有新 hostname**：**逐个关掉每个成员 → 以 standalone 模式启动 → 手工改它的 `local.system.replset` 文档 → 重启该成员** |

#### Manipulating Member State（p213）

> [!note] 除了"正确配置集合"之外，**没有任何办法强制一个成员成为 primary**。

##### Turning Primaries into Secondaries（p213）

```javascript
> rs.stepDown()
> rs.stepDown(600) // 10 minutes
```

- **默认让 primary 降级为 secondary 60 秒**。**若这段时间内没有选出别的 primary，它可以尝试重新参选**。
- **可以自己指定秒数**。

##### Preventing Elections（p213）

```javascript
> rs.freeze(10000)   // 强制它在 10000 秒内保持 secondary
> rs.freeze(0)       // 解冻：允许该成员发起选举
```

- 场景：**你要在 primary 上做维护，但不想让其他有资格的成员在此期间成为 primary** → **在每一个成员上跑 `freeze`**。
- **`rs.freeze(0)` 也可以用来解冻已经 step down 的 primary**。

##### Using Maintenance Mode（p213-p214）

- **maintenance mode = 你在副本集成员上执行长时间运行的操作时，它把成员强制进入 `RECOVERING` 状态**。
- **有时成员会自动进入**（例如你在它上面跑 `compact`）→ **compact 开始时成员进入 RECOVERING，读不再发到它**，**客户端停止用它做读，它也不再被当作复制源**。
- **也可以手工强制**：

```javascript
> db.adminCommand({"replSetMaintenanceMode" : true})
> db.adminCommand({"replSetMaintenanceMode" : false});   // 退出
```

**示例脚本：落后超过 30 秒就进入 maintenance mode（p213-p214）**：

```javascript
function maybeMaintenanceMode() {
    var local = db.getSisterDB("local");
    // Return if this member isn't a secondary (it might be a primary
    // or already in recovering)
    if (!local.isMaster().secondary) {
        return;
    }
    // Find the last optime written on this member
    var last = local.oplog.rs.find().sort({"$natural" : -1}).next();
    var lastTime = last['ts']['t'];
    // If more than 30 seconds behind
    if (lastTime < (new Date()).getTime()-30) {
        db.adminCommand({"replSetMaintenanceMode" : true});
    }
};
```

#### Monitoring Replication（p214）

- **复制问题常常是瞬时的**（某服务器连不上另一台，现在又连上了）→ **最容易发现这类问题的方式是看日志**。**务必知道日志存在哪（以及确认它们真的在被保存）、并能访问它们**。
- MMS（见第 21 章）也保留一些有用的复制统计。

##### Getting the Status（p214-p216）

```javascript
> rs.status()
{
    "set" : "spock",
    "date" : ISODate("2012-10-17T18:17:52Z"),
    "myState" : 2,
    "syncingTo" : "server-1:27017",
    "members" : [
        { "_id" : 0, "name" : "server-1:27017", "health" : 1, "state" : 1, "stateStr" : "PRIMARY",
          "uptime" : 74824, "optime" : { "t" : 1350496621000, "i" : 1 },
          "optimeDate" : ISODate("2012-10-17T17:57:01Z"), "lastHeartbeat" : ISODate("2012-10-17T17:57:00Z"), "pingMs" : 3 },
        { "_id" : 1, "name" : "server-2:27017", "health" : 1, "state" : 2, "stateStr" : "SECONDARY",
          "uptime" : 161989, "optime" : { "t" : 1350377549000, "i" : 500 },
          "optimeDate" : ISODate("2012-10-17T17:57:00Z"), "self" : true },
        { "_id" : 2, "name" : "server-3:27017", "health" : 1, "state" : 3, "stateStr" : "RECOVERING",
          "uptime" : 24300, "optime" : { "t" : 1350411407000, "i" : 739 },
          "optimeDate" : ISODate("2012-10-16T18:16:47Z"), "lastHeartbeat" : ISODate("2012-10-17T17:57:01Z"), "pingMs" : 12,
          "errmsg" : "still syncing, not yet to minValid optime 507e9a30:851" }
    ],
    "ok" : 1
}
```

| 字段 | 含义 |
|---|---|
| **`self`** | **只出现在运行 `rs.status()` 的那个成员上**（本例 server-2） |
| **`stateStr`** | 描述服务器状态的字符串（各状态说明见 p191） |
| **`uptime`** | **成员已可达的秒数**（对 `self` 成员则是它自启动以来的时间）。本例 server-2 已运行 161,989 秒 ≈ 45 小时；server-1 已可用 21 小时；server-3 已可用 7 小时 |
| **`optimeDate`** | **每个成员 oplog 里的最后一个 optime（即它同步到哪了）**。⚠️ **这是各成员通过心跳上报的状态，所以这里的 optime 可能差几秒** |
| **`lastHeartbeat`** | **本服务器最后一次收到该成员心跳的时间**。**若有网络问题或服务器繁忙，这可能比 2 秒前更早** |
| **`pingMs`** | **到该服务器的心跳耗时的滚动平均值**。**用于决定从哪个成员同步** |
| **`errmsg`** | 成员在心跳请求里选择返回的任何状态消息。**常常只是信息性的，不是错误消息**。本例 server-3 的 errmsg 表示**它正在 initial sync 过程中**；**十六进制数 `507e9a30:851` 是"该成员需要同步到哪个时间戳"才能完成 initial sync** |

> [!note] 冗余字段说明（p216）
> - `state` 与 `stateStr` 是同一信息（前者是内部 id）；
> - `health` 只反映该服务器可达（1）还是不可达（0），`state`/`stateStr` 也会体现（不可达时是 `UNKNOWN` 或 `DOWN`）；
> - `optime` 与 `optimeDate` 是同一值的两种表示（前者是"自 epoch 起的毫秒"，后者是人类可读日期）。
>
> ⚠️ **这份报告是从"你运行它的那个成员"的视角出发的** —— **由于网络问题它可能不正确或过时**。

##### Visualizing the Replication Graph（p216-p217）

- **在 secondary 上跑 `rs.status()` 会有顶层字段 `syncingTo`**（它在从谁复制）。**对每个成员跑 `replSetGetStatus` 就能画出复制图**：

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

- → server0 是 server1 的源；server1 是 server2 和 server3 的源；server2 是 server4 的源。

**MongoDB 如何选同步源（p217）**：

- **基于 ping 时间**。**一个成员给另一个发心跳时会计时**，MongoDB **维护这些时间的滚动平均值**。
- **必须选同步源时，它找"离自己最近且复制进度领先于自己"的成员** → **因此不可能出现复制环**：**成员只会从 primary 或"严格更靠前"的 secondary 复制**。

> [!info] 建议复习原书图表：第 217-218 页 - 图 12-1 / 图 12-2
> 核心结论：**自动复制链（chaining）有好处也有坏处**——
> - 图 12-1：**在备用数据中心起一个新成员，它更可能从同数据中心的成员同步**，从而**最小化 WAN 流量**（好）；
> - 图 12-2：**复制链越长，写传播到所有成员就越慢** —— 链上每个 secondary 都要比它"前面"的那个落后一点（坏）。原文说这种"排成一条线"的情况**极不可能但并非不可能**，而且**大概是不理想的**。

**手工改同步源**：

```javascript
> secondary.adminCommand({"replSetSyncFrom" : "server0:27017"})
```

- **切换同步源可能要几秒**；之后再跑 `rs.status()`，`syncingTo` 应该已变成 `server0:27017`。
- 之后 server4 会继续从 server0 复制，**直到 server0 不可用，或（若它恰好是 secondary）明显落后于其他成员**。

##### Replication Loops（p218）

- **复制环 = 成员互相复制**（A 从 B 同步，B 从 C 同步，C 从 A 同步）。
- **环里的成员都不能成为 primary** → **不会收到任何新操作来复制，于是越落越后**。
- **好消息：成员自动选择同步源时，复制环应该是不可能发生的。**
- **但你可以用 `replSetSyncFrom` 强行制造复制环** → **手工改同步目标前请仔细检查 `rs.status()` 输出，小心别造出环**。**若你选的同步目标不是"严格领先"的成员，该命令会警告你，但仍允许。**

##### Disabling Chaining（p218-p219）

- **chaining = 一个 secondary 从另一个 secondary 同步（而不是从 primary）**。
- **可以关掉，强制所有人从 primary 同步**：

```javascript
> var config = rs.config()
> // create the settings subobject, if it does not already exist
> config.settings = config.settings || {}
> config.settings.allowChaining = false
> rs.reconfig(config)
```

- **`allowChaining` 未指定时默认为 `true`**。**设为 `false` 后所有成员都从 primary 同步**；**若 primary 不可用，它们会回退到从 secondaries 同步**。

##### Calculating Lag（p219-p220）

- **Lag = secondary 落后多远**，即 **primary 最后执行的操作的时间戳 与 secondary 最后应用的操作的时间戳 之差**。

```javascript
> db.printReplicationInfo();
    configured oplog size:   10.48576MB
    log length start to end: 34secs (0.01hrs)
    oplog first event time:  Tue Mar 30 2010 16:42:57 GMT-0400 (EDT)
    oplog last event time:   Tue Mar 30 2010 16:43:31 GMT-0400 (EDT)
    now:                     Tue Mar 30 2010 16:43:37 GMT-0400 (EDT)
> db.printSlaveReplicationInfo();
    source:   server-0:27017
    syncedTo: Tue Mar 30 2012 16:44:01 GMT-0400 (EDT)
    = 12secs ago (0hrs)
```

| 函数 | 用在哪 | 输出 |
|---|---|---|
| **`db.printReplicationInfo()`** | **primary 上** | **primary 的 oplog 摘要**：**大小 + 操作覆盖的日期范围**。本例 **oplog 约 10 MB，只能装下约 30 秒的操作** → **真实部署应该大得多** |
| **`db.printSlaveReplicationInfo()`** | **secondary 上** | **它从谁同步 + 落后多久**（本例落后 12 秒） |

> [!note] 两个函数都是 **`db` 的函数，不是 `rs` 的**。

> [!warning] 两个易错点（p219-p220）
> 1. **`log length` 的计算方式**：**取 oplog 填满后"第一个操作与最后一个操作之间的时间差"**。**若服务器刚启动、oplog 里还没东西，最早的操作就会相当"新"，此时 log length 会偏小 —— 尽管 oplog 很可能还有空闲空间**。**这个长度对"已经跑得足够久、至少写满过一遍 oplog"的服务器才更有用。**
> 2. **lag 是相对 primary 算的，不是相对"墙上时间"** —— **这在极低写入的系统上会造成"幽灵复制延迟尖峰"**：**假设你每小时写一次**，**就在那次写之后、它被复制之前，secondary 看起来落后了整整一小时**，**但它其实能在几毫秒内追上这"一小时"的操作**。
>
> **规划目标**：**我们希望 log length 至少与"做一次完整 resync 所需的时间"一样长**。这样就不会出现"secondary 在完成 initial sync 之前就掉出 oplog 末尾"的情况。

##### Resizing the Oplog（p220-p221）

> [!note] 核心心智模型（必背）
> **你的 primary 的 oplog 应该被看作你的"维护窗口（maintenance window）"。**
> **若 primary 的 oplog 只有 1 小时长，你就只有 1 小时来修复任何问题，之后 secondaries 就会落后太多、必须从零 resync。**
> → **一般希望 oplog 能装下几天到一周的数据**，出问题时给自己留点余地。
>
> ⚠️ **没有简单办法能预先知道你的 oplog 会有多长（填满之前），而且服务器运行时无法调整它的大小。**
> **但可以轮流把每台服务器下线、把它的 oplog 调大、再加回集合。**
> **记住：每台"可能成为 primary"的服务器都应该有足够大的 oplog，以提供合理的维护窗口。**

**调大 oplog 的 8 步（p220-p221，必背）**：

1. **若这是当前 primary，先 step down 它，等其它服务器追上来。**
2. **关掉这台服务器。**
3. **以 standalone 模式启动它。**
4. **把 oplog 里的最后一次 insert 临时存到另一个集合**：

```javascript
> use local
> // op: "i" finds the last insert
> var cursor = db.oplog.rs.find({"op" : "i"})
> var lastInsert = cursor.sort({"$natural" : -1}).limit(1).next()
> db.tempLastOp.save(lastInsert)
>
> // make sure it was saved! It's very important that you don't lose this op
> db.tempLastOp.findOne()
```

> ⚠️ **为什么必须是 insert**：**我们也可以用最后一次 update 或 delete，但 `$` 操作符无法被 insert 进一个集合。**

5. **删掉当前 oplog**：`> db.oplog.rs.drop()`
6. **创建新的 oplog**：`> db.createCollection("oplog.rs", {"capped" : true, "size" : 10000})`
7. **把最后一个 op 放回 oplog**：

```javascript
> var temp = db.tempLastOp.findOne()
> db.oplog.rs.insert(temp)
>
> // make sure that this was actually inserted
> db.oplog.rs.findOne()
```

> ⚠️ **务必确认最后一个 op 被插回了 oplog**。**如果没有，当你把它加回集合时，服务器会删掉它的全部数据并 resync。**

8. **最后把它作为副本集成员重启。** ⚠️ **它一开始只有一个 op，所以一段时间内你看不到它真实的 oplog 长度（时间意义上的长度）；而且若其他成员落后，它也不是一个好的同步源。**

> [!tip] 一般**不应该缩小** oplog：虽然它可能有几个月那么长，但**通常磁盘空间充裕**，而且**它不占用 RAM 或 CPU 这类宝贵资源**。

##### Restoring from a Delayed Secondary（p221-p222）

**场景**：有人误 drop 了一个数据库，但幸好你有一个 delayed secondary。现在你需要清掉其他成员上的数据，用这个 delayed slave 作为权威数据源。

**方法一（最简单）**：

1. **关掉所有其他成员。**
2. **删掉它们数据目录里的所有数据。** **确保除 delayed secondary 外的每个成员都有一个空的数据目录。**
3. **重启所有成员。它们会开始拷贝 delayed secondary 的数据。**

- 缺点：这期间**你的副本集实质上就是"一台严重过载的 secondary"**。

**方法二（取决于数据量，可能更好）**：

1. **关掉所有成员，包括 delayed secondary。**
2. **删掉非 delayed 服务器上的数据文件。**
3. **把 delayed secondary 的数据文件拷贝到其他服务器。**
4. **全部启动。**

- ⚠️ **这意味着所有服务器的 oplog 大小都会和 delayed secondary 一样**，这可能不是你想要的。

##### Building Indexes（p222-p223）

**问题**：**若在 primary 上发起建索引，primary 会正常建索引，然后 secondaries 在复制"build index"操作时各自建索引**。**这是最简单的做法，但建索引是资源密集型操作，会让成员不可用** —— **若所有 secondaries 同时开始建索引，几乎每个成员都会在建索引完成前处于离线状态**。

**一次只在一个成员上建的 5 步**：

1. **关掉一个 secondary。**
2. **以 standalone 模式重启它。**
3. **在这台 standalone 服务器上建索引。**
4. **建完后，把它作为副本集成员重启。**
5. **对副本集中的每个 secondary 重复 1-4 步。**

此时**除 primary 外每个成员都建好了索引**。剩下两个选项，选**对生产系统影响最小**的那个：

| 选项 | 说明 |
|---|---|
| **① 在 primary 上建索引** | **挑流量低的"空闲"时段**；也可以**临时调整读偏好，把更多负载推给 secondaries**。**primary 会把建索引操作复制给 secondaries，但它们已经有了 → 对它们来说是 no-op** |
| **② 先 step down primary，再对它执行 1-4 步** | **需要一次 failover**，但**旧 primary 建索引期间你有一个正常工作的 primary**。它建完后可以重新加回集合 |

> [!warning] 两条补充
> 1. **你也可以用这个技巧在 secondary 上建与集合其余部分不同的索引**（对离线处理有用），但**务必确保这个索引不同的成员永远不能成为 primary：它的 priority 应该始终为 0**。
> 2. **若你在建唯一索引**：**要确保 primary 不会插入重复值，或者先在 primary 上建索引**。否则 **primary 可能插入重复值，进而在 secondaries 上造成复制错误**。**一旦发生，该 secondary 会自行关闭** → **你必须把它以 standalone 启动、删掉那个唯一索引、再重启**。

##### Replication on a Budget（p223-p224）

**场景**：**很难搞到超过一台高质量服务器** → **买一台纯粹用于灾难恢复的 secondary**（更少的 RAM、更弱的 CPU、更慢的磁盘 IO 等）。**好服务器永远是 primary，便宜那台永远不处理任何客户端流量**（把客户端配置成所有读都发给 primary）。

**便宜那台机器上应设的所有选项**：

| 选项 | 理由 |
|---|---|
| **`"priority" : 0`** | **你绝不希望这台服务器成为 primary** |
| **`"hidden" : true`** | **你绝不希望客户端把读发给这台 secondary** |
| **`"buildIndexes" : false`**（可选） | **能大幅降低这台服务器要承担的负载**。**若你将来要从这台服务器恢复，就得重建索引** |
| **`"votes" : 0`** | **若你只有两台机器，把这台 secondary 的票数设为 0**，**这样它宕机时 primary 仍能保持 primary**。**若你有第三台服务器（哪怕只是你的应用服务器），就在那上面跑一个 arbiter，而不是把 votes 设成 0** |

- 收益：**获得了"有一个 secondary"的安全性，却不必投资两台高性能服务器**。

##### How the Primary Tracks Lag（p224-p225）

- **每个曾经当过同步源的成员都维护一个叫 `local.slaves` 的集合**，**记录哪些服务器在从它同步、以及它们有多新**。
- **当你用 `w` 跑查询时，MongoDB 会查这个信息来决定"是否有足够多的 secondaries 足够新"可以继续**。

```javascript
> db.slaves.find()
{ "_id" : ObjectId("4c1287178e00e93d1858567c"), "host" : "10.4.1.100",
  "ns" : "local.oplog.rs", "syncedTo" : { "t" : 1276282710000, "i" : 1 } }
{ "_id" : ObjectId("4c128730e6e5c3096f40e0de"), "host" : "10.4.1.101",
  "ns" : "local.oplog.rs", "syncedTo" : { "t" : 1276282710000, "i" : 1 } }
> db.me.findOne()
{ "_id" : ObjectId("50e6edb517c789e46695212f"), "host" : "server-1" }
```

| 要点 | 说明 |
|---|---|
| **`local.slaves` 是内存数据结构的"回声"** | **可能滞后几秒** |
| **`_id` 的重要性** | **它是同步成员的标识符**，可连接该成员查看 `local.me` 集合得到 |
| **重复的 `_id`（配置问题）** | 偶尔会由于配置问题出现多台服务器有相同 `_id` → **只有一台能向 primary 报告它复制到了哪** → 会给你的应用（若你依赖"一定数量的服务器报告收到了写"）和**分片（**migrate 在多数 secondaries 复制完之前无法进行**）带来问题。**修复：登录每台机器、删掉 `local.me` 集合、重启 mongod**（启动时会重新生成一个新 `_id`） |
| **服务器地址变了** | 可能报 **local 数据库里的重复键异常**（slave 的 `_id` 相同但 hostname 变了）→ **删掉 `local.slaves` 集合即可停止报错**（比上一种简单，因为你只需清掉旧数据，不用解决冲突数据） |
| **集合不会被清理** | **`local.slaves` 从不被 mongod 清理**，可能列出几个月没用它当同步源的服务器、甚至已经不属于集合的成员。**留着无害**，但觉得碍事可以直接 drop 整个集合 —— **几秒后会被当前正在从它同步的服务器重新填充** |
| **Ghost syncs** | **若你有 chained 的 secondaries，你会注意到 primary 对某台服务器有多个 `local.slaves` 文档** —— **因为每个 secondary 会把它收到的复制请求"转发"给自己的同步目标，好让 primary 知道每个 secondary 同步到哪了**。这些叫 **"ghost syncs"（幽灵同步）**，**因为它们并不真的要回任何 op，只是通知 primary** |

> [!note] 为什么用 local 数据库（p224 侧栏）
> **复制信息放在 local 数据库是因为它不被复制。因此，若你有想"只属于某台机器"的数据，可以把它放进 local 数据库里的集合。**

#### Master-Slave（p225-p226）

- **MongoDB 最初支持更传统的 master-slave（无自动故障转移，由你声明谁是 master、谁是 slaves）**。

> [!note] 只有两个理由考虑 master-slave 而不是副本集：**① 你需要超过 11 个 secondaries；② 你需要复制单个数据库。**
> **除非你的应用不可避免地需要它，否则用副本集** —— **副本集维护得好得多、功能也完整得多。master-slave 在某个时点会被弃用**（大概是在副本集支持无限成员之后）。

```bash
$ # server-0
$ mongod --master
$
$ # server-1
$ mongod --slave --source server-0:27017
```

| 选项 | 说明 |
|---|---|
| `--master` | 启动 master |
| `--slave` + **`--source master`** | 启动 slave；**`--source` 指定同步源（master 的 host 和 port）** |
| ⚠️ **不用 `--replSet`** | 你不是在搭副本集 |
| **`--only`** | **只复制单个数据库**：`mongod --slave --source server-1:27017 --only super-important-db` |

- **设置好之后无需进一步配置**，可以开始往 master 写，slave 会复制变更。
- ⚠️ **driver 不会因为你设了读偏好就自动把读分发到 slaves** —— **你必须显式连到某个 slave 才能从它读**。

##### Converting Master-Slave to a Replica Set（p226-p227）

**需要停机。9 步**：

1. **停止系统上所有写。这非常重要** —— **你原来的 slave 会短暂地没有 oplog，所以它无法追上升级期间错过的任何写**。
2. **关掉所有 mongod 服务器。**
3. **用 `--replSet` 选项（而不是 `--master`）重启 master。**
4. **用一个成员初始化集合：即原来的 master。它会成为 primary。**
5. **用 `--replSet` 和 `--fastsync` 选项启动 slaves。**
   - **通常，若你加一个没有 oplog 的成员，它会走完整的 initial sync 流程。**
   - **`fastsync` 选项告诉成员"别担心你没有 oplog，直接从 master 上的最新时间开始同步"。**
6. **用 `rs.add()` 把原来的 slave 加入集合。**
7. **对每个 slave 重复第 4、5 步**（原文如此，实际即对每个 slave 重复 5、6）。
8. **所有 slaves 都转成 secondaries 后，可以重新开启系统的写。**
9. **从你的配置文件、命令行别名和长期记忆中移除 `fastsync`。** —— **它是一个极其危险的选项，因为它让成员在重启时跳过操作。它唯一的用途就是从 master-slave 转换到副本集。转换完成后你就不再需要它了。**

##### Mimicking Master-Slave Behavior with Replica Sets（p226-p227）

- **通常你希望 primary 尽可能可用 → 应允许 primary 不可用时自动故障转移**。
- **但有些集合你可能希望必须由运维人员手工提升新 primary，且永远不允许自动故障转移** —— **这让副本集的行为与 master-slave 相同**（**而且比"为了获得这个行为而用 master-slave"更可取**）。

**做法：重配置集合，使除 primary 外的每个成员都是 `priority : 0` 且 `votes : 0`** → **primary 宕机时没有成员会发起选举**；**而且当前 primary 即使其他所有成员都宕机也能保持 primary（因为它是系统里唯一有票的）**。

```javascript
{
    "_id" : "spock",
    "members" : [
        {"_id" : 0, "host" : "server-0:27017"},
        {"_id" : 1, "host" : "server-1:27017", "priority" : 0, "votes" : 0},
        {"_id" : 2, "host" : "server-2:27017", "priority" : 0, "votes" : 0},
        {"_id" : 3, "host" : "server-3:27017", "priority" : 0, "votes" : 0},
        {"_id" : 4, "host" : "server-4:27017", "priority" : 0, "votes" : 0}
    ]
}
```

**手工提升新 primary**（例：server-0 宕机，想把 server-1 提为 primary）：

```javascript
> var config = rs.config()
> config.members[1].priority = 1
> config.members[1].votes = 1
> config.members[0].priority = 0
> config.members[0].votes = 0
> rs.reconfig(config, {"force" : true})
> rs.config()
{
    "_id" : "spock",
    "version" : 3,
    "members" : [
        {"_id" : 0, "host" : "server-0:27017", "priority" : 0, "votes" : 0},
        {"_id" : 1, "host" : "server-1:27017"},
        ...
    ]
}
```

- **若新 primary 也挂了，重复这个过程。**

---

## Part IV Sharding（分片，p229-p330）

> [!tip] 本部分定位
> Part III 解决的是「同一份数据多副本」；Part IV 解决的是「一份数据拆到多台机器」。
> 核心问题只有一个：**分片 键（shard key）怎么选** —— 一旦集群规模上去，片键几乎不可更改。
> 复习主线：**组件（**mongos** / config server / shard）→ 如何建集群 → 数据如何被切成 **chunk** → 片键的三种分布形态与四种策略**。

### 第 13 章 Introduction to Sharding（p231-p240）

#### Introduction to Sharding（p231）

- **分片（sharding / partitioning）**：**把数据拆分到多台机器上，每台机器只存一个子集** → **无需更大更强的机器，只要更多（更便宜）的机器**，就能存更多数据、扛更多负载。
- **手工分片（manual sharding）**：**应用自己维持到多个完全独立的数据库服务器的连接**，由应用决定「哪些数据放哪台、查哪台」。
  - **问题**：**加/减节点、数据分布变化、负载模式变化时极难维护**。
- **MongoDB 的 autosharding 同时解决两件事**：
  1. **对应用抽象掉架构**（应用"在某种程度上"可以以为自己连的是单机 mongod）；
  2. **对运维自动化**（**自动在 shard 间均衡数据、方便加减容量**）。

> [!warning] **分片是 MongoDB 最难、最复杂的配置方式** —— **无论从开发角度还是运维角度**。
> **有很多组件要配置和监控，而且数据会在集群里自动移动。**
> **在尝试部署或使用分片集群之前，你应该先对单机服务器和 **副本集** 驾轻就熟。**

#### Understanding the Components of a Cluster（p231-p232）

| 组件 | 作用 |
|---|---|
| **shard** | 实际存数据的 mongod（生产上应是一个 **副本集**）；**每个 shard 持有不同的数据子集** |
| **mongos** | 跑在 shards 前面的**路由进程**；**维护一张"目录表"（table of contents），记录哪块数据在哪个 shard** |
| **应用** | **连 mongos 并正常发请求**，由 mongos **转发到合适的 shard、收集并合并结果** |

> [!note] **复制 vs 分片** —— 最常被搞混的一对概念
> **复制：在多个服务器上创建数据的完整副本，每台服务器都是其他服务器的镜像。**
> **分片：每个 shard 只包含数据的一个不同子集。**
> 二者正交：生产分片集群里，**每个 shard 本身通常就是一个副本集**。

- **分片的目标之一**：**让 5 台、10 台或 1000 台机器组成的集群，在应用看来就像一台机器**。

> [!info] 建议复习原书图表：第 232 页 - 图 13-1（Sharded client connection）/ 图 13-2（Nonsharded client connection）
> **分片后应用连的是 mongos，mongos 再连各 shard；未分片时应用直连 mongod。对应用而言两者"看起来一样"。**

#### A One-Minute Test Setup（p232-p240）

**1 分钟本地实验集群**：

```bash
$ mongo --nodb
```

```javascript
> cluster = new ShardingTest({"shards" : 3, "chunksize" : 1})
```

- 建出 **3 个 shard（mongod 进程），端口 30000 / 30001 / 30002**；**默认 mongos 在 30999**。
- `chunksize` 见第 16 章，这里**先设为 1**。
- ⚠️ **整个集群的日志会喷到你当前的 shell 里** → **另开一个 shell 去连 mongos**：

```javascript
> db = (new Mongo("localhost:30999")).getDB("test")
```

**插入数据 —— 与单机完全一样**：

```javascript
> for (var i=0; i<100000; i++) {
...     db.users.insert({"username" : "user"+i, "created_at" : new Date()});
... }
> db.users.count()
100000
```

**查看集群全貌 `sh.status()`**：

```javascript
> sh.status()
--- Sharding Status ---
  sharding version: { "_id" : 1, "version" : 3 }
  shards:
        {  "_id" : "shard0000",  "host" : "localhost:30000" }
        {  "_id" : "shard0001",  "host" : "localhost:30001" }
        {  "_id" : "shard0002",  "host" : "localhost:30002" }
  databases:
        {  "_id" : "admin",  "partitioned" : false,  "primary" : "config" }
        {  "_id" : "test",  "partitioned" : false,  "primary" : "shard0001" }
```

- **`sh` 之于 **分片**，就像 `rs` 之于 副本集**：**一个定义了若干分片辅助函数的全局变量**；`sh.help()` 可查看。
- **`admin` 库是自动创建的**。

> [!warning] **primary shard ≠ replica set primary**（极易混淆）
> **primary shard 指的是组成某个 shard 的整个副本集**（它是每个数据库的"大本营"，**随机选出**，**未分片时该库所有数据都在这上面**）。
> **副本集的 primary 指的是集合里唯一能接收写的那台服务器。**

- **MongoDB 不会自动分发数据，因为它不知道你想怎么分** → **必须对每个 **集合** 显式声明如何分片**：

```javascript
> sh.enableSharding("test")
> db.users.ensureIndex({"username" : 1})
> sh.shardCollection("test.users", {"username" : 1})
```

> [!note] 片键（shard key）的本质
> **选片键 ≈ 给数据选一种"排序方式"**，与建索引是同一个概念 —— **因为片键会成为集合上最重要的索引，所以分片前该字段必须已建索引**（集合不存在时 mongos 会自动建）。

**分片后的 `sh.status()`**（节选）：

```
  databases:
    {  "_id" : "test",  "partitioned" : true,  "primary" : "shard0000" }
        test.users chunks:
            shard0001    4
            shard0002    4
            shard0000    5
        { "username" : { $minKey : 1 } } -->> { "username" : "user1704" } on : shard0001
        { "username" : "user1704" } -->> { "username" : "user24083" } on : shard0002
        ...
        { "username" : "user94518" } -->> { "username" : { $maxKey : 1 } } on : shard0000
```

> [!info] 建议复习原书图表：第 236-237 页 - 图 13-3 / 13-4 / 13-5
> **分片前集合可视为"一个 chunk"（$minKey→$maxKey）；分片按片键范围切成多个 chunk；这些 chunk 再被均匀分散到各 shard。**

- **`$minKey` = "负无穷"，比 MongoDB 中任何其他值都小；`$maxKey` = "正无穷"，比其他值都大** → **永远作为 chunk 范围两端的"帽子"**。
  - ⚠️ **它们其实是 BSON 类型，不要在应用里使用，仅供内部使用**；**在 shell 里引用请用 `MinKey` / `MaxKey` 常量**。

**分片集群上的 `explain()` 是"双层"的**：

```javascript
> db.users.find({username: "user12345"}}).explain()   // ⚠️ 原文此处多了一个右花括号，应为 find({username:"user12345"})
{
  "clusteredType" : "ParallelSort",
  "shards" : {
    "localhost:30001" : [
      {
        "cursor" : "BtreeCursor username_1",
        "nscanned" : 1,
        "nscannedObjects" : 1,
        "n" : 1,
        "millis" : 0,
        "nYields" : 0,
        "nChunkSkips" : 0,
        "isMultiKey" : false,
        "indexOnly" : false,
        "indexBounds" : { "username" : [["user12345","user12345"]] }
      }
    ]
  },
  "n" : 1,
  "nChunkSkips" : 0,
  "nYields" : 0,
  "nscanned" : 1,
  "nscannedObjects" : 1,
  "millisTotal" : 0,
  "millisAvg" : 0,
  "numQueries" : 1,
  "numShards" : 1
}
```

> [!note] 怎么读这个双层 explain
> **外层来自 mongos**（描述 mongos 为了处理这个查询做了什么：**`clusteredType` / `numShards` / `numQueries` / `millisTotal` / `millisAvg`**）；
> **内层 `shards` 来自被用到的每个 shard**（每个 shard 一份常规的 `explain()` 输出）。

**对比：不带片键的 `db.users.find().explain()`**（三台都遍历）：

| shard | cursor | nscanned | n | millis |
|---|---|---|---|---|
| localhost:30000 | `BasicCursor` | 37,393 | 37,393 | 38 |
| localhost:30001 | `BasicCursor` | 31,303 | 31,303 | 37 |
| localhost:30002 | `BasicCursor` | 31,304 | 31,304 | 36 |
| **合计** | — | **100,000** | **100,000** | `millisTotal: 111` / `millisAvg: 37` |

> [!note] 两类查询（分片最重要的性能判据）
> **targeted query（定向查询）**：**查询里含有片键，可以只发给单个 shard 或一部分 shard**。
> **scatter-gather query（分散-聚集查询）**：**必须发给所有 shard** —— **mongos 把查询散出去，再把结果收拢**。
> **一般规律：查询里没有片键 → mongos 只能把查询发给每一个 shard。**

**收尾**：

```javascript
> cluster.stop()
```

> [!tip] **拿不准某个操作会怎样时，用 `ShardingTest` 起一个本地集群试一下** —— 这是学习分片最高效的手段。

### 第 14 章 Configuring Sharding（p241-p256）

> [!tip] 本章三件事：**如何搭 config servers / shards / **mongos**；如何给集群加容量；数据如何存储与分发。**

#### When to Shard（p241-p242）

- **决定何时分片是一种平衡**：
  - **太早分片**：**增加运维复杂度**，并**迫使你做出日后难以更改的设计决策**；
  - **太晚分片**：**很难在无停机的情况下给一个已经过载的系统分片**。

**分片的四个目的**：

1. **增加可用 RAM**
2. **增加可用磁盘空间**
3. **降低单台服务器的负载**
4. **获得超过单个 mongod 的读/写吞吐**

> [!note] **良好的监控是判断何时该分片的前提** —— **认真测量上面每一项**。
> **通常你会远快于其他项地撞上其中一个瓶颈** → **先弄清楚你的部署会先撞上哪个，提前很久规划何时、如何把 **副本集** 转成分片集群。**

- **加 shard 后性能大致随 shard 数线性提升，可到几百个 shard**。
- ⚠️ **但从"不分片"到"只有几个 shard"通常会先经历一次性能下降**：**搬数据、维护元数据、路由都有开销** → **少量 shard 的延迟可能更高、吞吐甚至可能低于不分片**。
  - → **建议直接跳到 3 个或更多 shard**。

#### Starting the Servers（p242）

集群有三类进程：**mongos、shard、config server**（**第三种组件，关键部件**）。

> [!note] **config server 就是普通的 mongod，只存集群配置：有哪些 shard、哪些集合被分片、有哪些 **chunk**。**

##### Config Servers（p242-p243）

```bash
$ # server-config-1
$ mongod --configsvr --dbpath /var/lib/mongodb -f /var/lib/config/mongod.conf
$
$ # server-config-2
$ mongod --configsvr --dbpath /var/lib/mongodb -f /var/lib/config/mongod.conf
$
$ # server-config-3
$ mongod --configsvr --dbpath /var/lib/mongodb -f /var/lib/config/mongod.conf
```

- ⚠️ **启动 config server 时不要用 `--replSet`：config server 不是副本集成员。**
  - 原因：**mongos 会写全部三个 config server，并用类两阶段提交的操作保证三者数据一致** → **三者必须都可写**（**而副本集里只有 primary 可被客户端写**）。
- **config server 必须先于任何 mongos 启动**（mongos 要从它拉取配置）。

> [!note] 为什么是三个 config server？
> **一个不够（没有冗余）；太多也不行（每次动作都要跟所有节点确认，太耗时；而且只要有一个挂掉，集群元数据就变成只读）。**
> **三个是"够冗余 + 不过慢"的平衡点**（原文提到未来可能会更灵活）。

| `--configsvr` 的实际效果 | 说明 |
|---|---|
| **默认端口改为 27019** | 可用 `--port` 覆盖 |
| **默认数据目录改为 `/data/configdb`** | 可用 `--dbpath` 覆盖 |

- **它不是必需的**，但**建议加上**：**运维上更容易一眼看出这些服务器在干什么**。不加也没问题。

> [!warning] config server 的运维铁律
> 1. **必须开启 journaling，数据必须放在非临时（non-ephemeral）磁盘上**；
> 2. **每个 config server 应放在不同的物理机器上，最好地理分布**；
> 3. **容量需求极小**：**宽松估计是每 200 MB 实际数据约占 1 KB config 空间**（它们真的只是"目录表"）；资源占用也很小，**可以和 app server / shard mongod / mongos 混部**；
> 4. **如果所有 config server 都丢了，你只能去翻各 shard 上的数据来推断数据在哪** —— **可行但缓慢且痛苦**；
> 5. **频繁备份 config server 数据；做任何集群维护之前，务必先备份 config server。**

##### The mongos Processes（p243-p244）

```bash
$ mongos --configdb config-1:27019,config-2:27019,config-3:27019 \
> -f /var/lib/mongos.conf
```

| 要点 | 说明 |
|---|---|
| **`--configdb` 必填** | mongos 必须知道 config server 在哪 |
| **默认端口 27017** | — |
| **不需要数据目录** | **mongos 自己不存数据**，**启动时从 config server 加载集群配置** |
| **`logpath` 要设置好** | 把 mongos 日志保存到安全的地方 |
| **数量随意** | **常见做法：每台应用服务器跑一个 mongos（与应用同机）** |
| ⚠️ **每个 mongos 必须用完全相同的 config server 列表，连顺序都要一致** | — |

##### Adding a Shard from a Replica Set（p244-p245）

```javascript
> sh.addShard("spock/server-1:27017,server-2:27017,server-4:27017")
{
    "added" : "spock/server-1:27017,server-2:27017,server-4:27017",
    "ok" : true
}
```

- **可以列出全部成员，也可以只给 seed list** —— **mongos 会自动发现没被列进来的成员**（`sh.status()` 里会补全成 `spock/server-1:...,server-2:...,server-4:...,server-3:...,server-5:...`）。
- **副本集名（本例 `spock`）被当作这个 shard 的标识符** → **以后要移除 shard 或往它迁数据就用这个名字**。
  - **比用某台具体机器（如 server-1）好**，因为**副本集的成员和状态会随时间变化**。
- **加完之后，mongos 会把该副本集里的所有数据库都登记为"归这个 shard 所有"** → **所有查询都会透传给你的新 shard**；**mongos 也会像客户端驱动一样自动处理故障转移**（把错误透传给你）。

> [!warning] 加了 shard 之后
> **必须把所有客户端改成连 mongos，而不是直连副本集。**
> **只要有客户端还在直连副本集（不走 mongos），**分片** 就无法正确工作。**
> **加完 shard 立刻切换所有客户端，并配防火墙规则确保它们无法直连 shard。**
> **另外：在开发环境里测一次 shard primary 的故障转移，确认你的应用能正确处理从 mongos 收到的错误**（应与直连 primary 时收到的错误完全相同）。

- **`--shardsvr`**：类似 `--configsvr`，**实际作用很小（把默认端口改成 27018）**，但**运维上可读性更好**。
- **也可以用单机 mongod 做 shard（上一章的 `ShardingTest` 就是），但生产不推荐**：

```javascript
> sh.addShard("some-server:27017")
```

  - **单机 shard 默认命名为 `shard0000`、`shard0001`…**
  - ⚠️ **如果打算以后换成副本集，请从"单成员副本集"起步，不要用单机** —— **从单机 shard 换成副本集需要停机**。

##### Adding Capacity（p245）

1. **新建一个副本集**（⚠️ **名字必须与已有 shard 都不相同**）；
2. **初始化并确保它有 primary**；
3. **通过 mongos 执行 `addShard`，给出新副本集名 + 主机作 seed**。

> [!note] **已有的多个副本集（还不是 shard）也可以一次性全部加进来**，**只要它们之间没有重名数据库**。
> 例：**rs1 有 `blog`、rs2 有 `calendar`、rs3 有 `mail`/`tel`/`music`** → **可以组成 3 shard / 5 库的集群**；
> **但若再来一个也含 `tel` 库的副本集，mongos 会拒绝把它加入集群。**

#### Sharding Data（p245-p246）

```javascript
> db.enableSharding("music")
> sh.shardCollection("music.artists", {"name" : 1})
```

- **给数据库开分片是给其中集合分片的前提**。
- ⚠️ **分片一个已存在的集合时，片键字段上必须有 **索引**，否则 `shardCollection` 会报错**；
  - **报错信息里 mongos 会把它建议的索引一起返回** → **照着建索引后重试即可**。
- **若集合还不存在，mongos 会自动为你建片键索引**。
- **`shardCollection` 把集合切成 **chunk**，chunk 是 MongoDB 搬数据的单位**。
  - ⚠️ **命令成功返回 ≠ 均衡完成**；**大集合的初始均衡可能要花几个小时**。

#### How MongoDB Tracks Cluster Data（p246-p247）

- **理论上可以追踪每个 **文档** 在哪，但对百万/十亿级集合不现实** → **MongoDB 把文档分组为 chunk：处于片键某个范围内的文档集合**。
- **一个 chunk 永远只活在一个 shard 上** → **MongoDB 只需维护一张"chunk → shard"的小表**。

> [!warning] **chunk 里的数据在磁盘上并不是物理聚集的** —— **chunk 对 mongod 如何存储集合数据没有任何影响**（常见误解）。

- **chunk 会随写入增长而自动分裂**：如 `{age:1}` 片键下 `3-17` 块可能裂成 `3-11` 和 `12-17`。
- ⚠️ **chunk 范围不能重叠**（不能有 `3-15` 和 `12-17`）→ **否则查 14 岁要查两个块**。
- **一个文档永远只属于一个 chunk** → 推论：**不能用数组字段做片键**（**数组会生成多条索引条目**，`[5,26,83]` 的文档会同时属于最多 3 个 chunk）。

##### Chunk Ranges（p247-p249）

- **新分片的集合从一个 chunk 开始，范围是 $minKey → $maxKey**。
- **分裂后**：下块为 **[下界, split point)**，上块为 **[split point, 上界)** —— **split point 属于上块（下界含、上界不含）**。
  - 例：`3 ≤ age < 17` 裂成 `3 ≤ age < 12` 与 `12 ≤ age < 17`，**12 就是 split point**。

**`config.chunks` 里的样子**：

```javascript
> db.chunks.find(criteria, {"min" : 1, "max" : 1})
{ "_id" : "test.users-age_-100.0",  "min" : {"age" : -100}, "max" : {"age" : 23} }
{ "_id" : "test.users-age_23.0",    "min" : {"age" : 23},   "max" : {"age" : 100} }
{ "_id" : "test.users-age_100.0",   "min" : {"age" : 100},  "max" : {"age" : 1000} }
```

| 文档 | 落在哪个 chunk | 理由 |
|---|---|---|
| `{"_id":123, "age":50}` | 第 2 块 | 23 ≤ 50 < 100 |
| `{"_id":456, "age":100}` | 第 3 块 | **下界是包含的**，第 2 块不含 `age == 100` |
| `{"_id":789, "age":-101}` | 都不在 | 会在范围更低的某个 chunk 里 |

**复合片键的范围 = 按两个键排序的结果**，例：`{"username":1, "age":1}`

```javascript
{
    "_id" : "test.users-username_MinKeyage_MinKey",
    "min" : { "username" : { "$minKey" : 1 }, "age" : { "$minKey" : 1 } },
    "max" : { "username" : "user107487", "age" : 73 }
}
{
    "_id" : "test.users-username_\"user107487\"age_73.0",
    "min" : { "username" : "user107487", "age" : 73 },
    "max" : { "username" : "user114978", "age" : 119 }
}
```

> [!warning] 复合片键的"后半段"无法定向（高频易错点）
> 有 `{"username":1,"age":1}` 时，**给定 username（或 username+age）mongos 能直接定位到一个 chunk**；
> **但只给 age，mongos 必须查几乎全部 chunk**（**对片键后半段做范围查询会横切多个 chunk**）。
> **若你想按 age 做定向查询，必须用"相反"的片键 `{"age":1,"username":1}`。**

##### Splitting Chunks（p249-p253）

**流程**：mongos 记录它往每个 chunk 写了多少数据 → **达到阈值就询问 shard 是否要分裂** → **shard 粗算 chunk 大小、找出 split points 发回 mongos** → **mongos 更新 config server 上的 chunk 元数据**。

> [!note] **chunk 分裂只是元数据变更，不搬数据**：**在 config server 上新建 chunk 文档 + 修改旧 chunk 的 `max`**，然后**重置原 chunk 的计数器并为新 chunk 建新计数器**。

**split point 只能落在片键值变化的地方**（**相同片键的两个文档必须在同一 chunk**）：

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

- ⚠️ **若一个块里所有文档片键值都相同（如全是 `age:12`），它根本无法分裂** → **片键必须有足够多样的值**。

> [!warning] split storm（分裂风暴）
> **若某个 config server 挂了，mongos 无法更新元数据 → 只要还来写，它就会不断重试分裂并失败**；**每次写入都重走一遍流程，会拖慢 mongos 和相关 shard。**
> **唯一的预防办法是让 config server 尽可能一直健康可用**；**也可以重启 mongos 来重置它的写入计数器（使其不再处于分裂阈值）。**

> [!warning] mongos churn 导致 chunk 无限变大
> **没有全局的 chunk 大小计数器** —— **每个 mongos 只算"自己收到的写"是否达到阈值**。
> **若 mongos 频繁上下线，它可能永远收不到足够多的写就又被关掉** → **chunk 越来越大。**
> **对策**：① **减少 mongos churn（能一直开着就别按需启停）**；② **把 chunk size 设得比实际需求小一些，让分裂更早触发。**

- **可以用 `--nosplit` 启动每个 mongos 来关闭 chunk 分裂**。

> [!info] 建议复习原书图表：第 250-253 页 - 图 14-1 ~ 14-6
> 14-1/14-2：**客户端写入 → mongos 检查阈值 → 向 shard 请求 split points**；14-3：**shard 计算并返回**；14-4：**mongos 想通知 config server 但连不上 → 仍超阈值、下次写再来一遍**；14-5/14-6：**各 mongos 计数器各自累加 → 频繁重启则永远到不了阈值 → chunk 无界增长。**

##### The Balancer（p253-p256）

- **balancer 负责迁移数据**：**定期检查 shard 间是否失衡，失衡就开始迁移 chunk**。
- ⚠️ **虽然常被称为"一个"实体，实际上是：每隔几秒，某个 mongos 尝试成为 balancer；若没有其他活跃 balancer，它就从 config server 拿一个集群级锁，做一轮均衡。**
- **均衡不影响该 mongos 的正常路由**，客户端无感。

```javascript
> db.locks.findOne({"_id" : "balancer"})
{
    "_id" : "balancer",
    "process" : "router-23:27017:1355763351:1804289383",
    "state" : 0,
    "ts" : ObjectId("50cf939c051fcdb8139fc72c"),
    "when" : ISODate("2012-12-17T21:50:20.023Z"),
    "who" : "router-23:27017:1355763351:1804289383:Balancer:846930886",
    "why" : "doing balance round"
}
```

| 字段 | 含义 |
|---|---|
| **`_id: "balancer"`** | `config.locks` 里代表 balancer 的那把集群级锁 |
| **`who`** | **哪个 mongos 正在（或曾经）做均衡**（上例 `router-23:27017`） |
| **`state`** | **`0` = 不再活跃；`2` = 仍在均衡；`1` = 正在尝试取锁但还没拿到（一般看不到）** |

**均衡一轮做什么**：

1. **逐集合检查 chunks 表，看是否有 shard 达到 balancing threshold**（**某 shard 的 chunk 明显多于其他**；**阈值随集合变大而变宽松**）；
2. **没达到 → 该 mongos 卸任 balancer**；
3. **达到了 → 从过载 shard 挑一个 chunk，先问要不要分裂，必要时分裂后迁到 chunk 较少的机器**；
4. **一直迁到所有 shard 之间 chunk 数相差不超过 1**。

> [!note] 迁移对应用透明
> **迁移完成前，所有读写都路由到旧 chunk；元数据更新后，试图访问旧位置的 mongos 会报错（"unable to setShardVersion"）——但 mongos 会静默处理并到新 shard 重试，客户端看不到错误**（只会在 mongos 日志里留一条）。
> ⚠️ **若 mongos 因 config server 不可用而拿不到新位置，就会把错误返回给客户端** —— **这是 config server 必须一直健康的又一理由。**

### 第 15 章 Choosing a Shard Key（p257-p268，未完）

> [!tip] 本章目标：**使用 **分片** 时最重要也最困难的任务 —— 决定数据如何分布。**
> 覆盖：**如何在多个候选片键间取舍 / 若干用例的片键 / 什么不能当片键 / 想自定义分布时的替代策略 / 如何手工分片。**

#### Taking Stock of Your Usage（p257-p258）

- **一旦 shard 超过几个，片键几乎不可能更改** → **必须一开始就选对（或至少能快速发现问题）**。

**为每个要分片的 **集合** 先回答四个问题**：

| 问题 | 关键含义 |
|---|---|
| **你打算长到多少个 shard？** | **3 shard 的集群比 1000 shard 的集群灵活得多**；**集群越大，越不能发"会打到所有 shard"的查询 → 几乎所有查询都必须带片键** |
| **分片是为了降低读/写 latency 吗？**（latency = 一件事要多久，如写要 20ms，我们要 10ms） | **降写延迟通常靠把请求送到地理上更近或更强的机器** |
| **分片是为了提高读/写 throughput 吗？**（throughput = 同时能扛多少请求，如 20ms 内做 1000 次写，我们要 5000 次） | **提吞吐通常靠加并行度 + 让请求在集群间均匀分布** |
| **分片是为了增加系统资源吗？**（如每 GB 数据给 MongoDB 更多 RAM） | **那就尽量把 working set 压到最小** |

> [!note] 用这四个答案去评估候选片键：**它能不能给你需要的定向查询？有没有按你需要的方式改变吞吐/延迟？需要紧凑 working set 时它能不能做到？**
> **最好的办法是拿备份数据集 + 抽样流量真跑一遍** —— 图和讲解替代不了在你自己的数据集上试。

#### Picturing Distributions（p258-p263）

三种最常见的分布形态：**ascending（升序）**、**random（随机）**、**location-based（基于位置）**。

##### Ascending Shard Keys（p258-p261）

- **升序片键**：`date` 字段、**ObjectId**、自增主键等**随时间稳定增长的字段**。

> [!warning] 升序片键的致命问题（p259-p261）
> 以 `{"_id":1}`（ObjectId）为例：**每条新文档的 `_id` 都比上一条更接近"无穷大" → 所有插入都落进 max chunk（含 `$maxKey` 的那个块）**。
> 后果：① **所有写都路由到同一个 shard**；② **只有这一个块在增长和分裂，新块从它尾部不断"掉下来"**；③ **MongoDB 更难维持均衡** —— **所有块都由同一个 shard 产生，它只能不停往外迁块，而不是像分布均匀的系统那样修正小失衡。**

> [!info] 建议复习原书图表：第 259-261 页 - 图 15-1 / 15-2 / 15-3
> 15-1：**集合被切成 ObjectId 范围的 chunk**；15-2：**chunk 以随机顺序分散到各 shard**；15-3：**max chunk 持续长大并不断分裂出新块。**

##### Randomly Distributed Shard Keys（p261-p263）

- **随机片键**：**username、email、UUID、MD5 哈希等在数据集中无可辨识模式的键**。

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

- **1 万条插入的分布：2942 / 4332 / 2726** —— **并不完美均匀，但每个 shard 都在长** → **需要的迁移次数少**。
- ⚠️ **唯一缺点：一旦数据超出 RAM，MongoDB 随机访问数据效率不高**。**但如果你有足够容量或不在乎这点性能损失，随机键能很好地把负载摊到整个集群。**

##### Location-Based Shard Keys（p263-p264）

- **位置片键**：**用户的 IP、经纬度、地址**；**也可以是更抽象的"数据该怎么被归在一起"**。
  - 好处：**① 把数据放到离用户近的地方；② 把相关数据放在同一块（乃至同一台机器）上。**

**用 tag 把 chunk 范围钉到指定 shard**：

```javascript
> sh.addShardTag("shard0000", "USPS")
> sh.addShardTag("shard0000", "Apple")
> sh.addShardTag("shard0002", "Apple")
> sh.addTagRange("test.ips", {"ip" : "056.000.000.000"},
... {"ip" : "057.000.000.000"}, "USPS")
> sh.addTagRange("test.ips", {"ip" : "017.000.000.000"},
... {"ip" : "018.000.000.000"}, "Apple")
```

- 例：**`56.*.*.*`（美国邮政的 IP 段）钉到 shard0000；`17.*.*.*`（Apple 的 IP 段）钉到 shard0000 或 shard0002；其余 IP 随便放**。
- ⚠️ **这不是立即生效的**：**balancer 迁移时会"尝试"把这些范围移到对应 shard**；**未被 tag 范围覆盖的 chunk 照常均衡**。

#### Shard Key Strategies（p264-p268）

##### Hashed Shard Key（p264-p266）

- **目标：尽快把数据灌进去。哈希片键能把任何字段变成随机分布** —— **适合"查询里大量使用某个升序键、但又希望写入随机分布"的场景**。
- ⚠️ **代价：用哈希片键永远无法做定向的范围查询**。不做范围查询的话，它是好选择。

```javascript
> db.users.ensureIndex({"username" : "hashed"})
> sh.shardCollection("app.users", {"username" : "hashed"})
{ "collectionsharded" : "app.users", "ok" : 1 }
```

> [!warning] 原文此处前后不一致：索引建在 **`db.users`**（默认库）上，`shardCollection` 却作用于 **`app.users`**。实际使用时两者必须是同一个命名空间。

**对不存在的集合建哈希片键 → 自动"预分片"（priming）**：

```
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

> [!note] **mongos 会假设你想让 chunk 均匀分布，于是立刻创建一批空 chunk 并分到集群各处**（上例每 shard 各 2 个）。
> **好处：一开始写就能均匀打到所有 shard，不用等 chunk 长大、分裂、迁移。**

**哈希片键的三条限制**：

1. **不能用 `unique` 选项**；
2. **不能是数组字段**（与其他片键一样）；
3. ⚠️ **浮点值在哈希前会被取整** —— **`1` 和 `1.999999` 会哈希到同一个值**。

##### Hashed Shard Keys for GridFS（p266-p267）

> [!note] 术语提醒：本章里 "chunk" 一词被重载 —— **GridFS 把文件切成 chunk（GridFS chunk），**分片** 把集合切成 chunk（sharding chunk）**，原文分别称 "GridFS chunks" 与 "sharding chunks"。

- **GridFS 集合非常适合分片**（海量文件数据），**但 `fs.chunks` 上自动创建的两个索引都不是好片键**：
  - `{"_id":1}` → **升序键**；
  - `{"files_id":1,"n":1}` → **`files_id` 取自 `fs.files` 的 `_id`，也是升序键**。
- ✅ **正解：在 `files_id` 上建哈希索引** → **每个文件被随机分布到集群里，但一个文件始终只落在一个 chunk 里**：**写均匀打到所有 shard，读一个文件只需命中一个 shard（两全其美）**。

```javascript
> db.fs.chunks.ensureIndex({"files_id" : "hashed"})
> sh.shardCollection("test.fs.chunks", {"files_id" : "hashed"})
{ "collectionsharded" : "test.fs.chunks", "ok" : 1 }
```

- ⚠️ **截至本书写作时，mongos 不能使用复合索引的前缀子集作为片键**，所以要**单独新建** `{"files_id" : "hashed"}` 索引。
- **`fs.files` 通常小得多，可分片可不分片**。

##### The Firehose Strategy（p267-p268）

- **场景**：**少数机器比别的强很多**（如 1 个 SSD shard 能扛 10 倍负载，另有 10 个机械盘 shard）→ **让所有插入先打到 SSD，再由 balancer 把旧 chunk 迁走** → **写延迟更低**。

```javascript
> sh.addShardTag("shard-name", "ssd")
> sh.addTagRange("dbName.collName", {"_id" : ObjectId()},
... {"_id" : MaxKey}, "ssd")
```

- **把"当前升序值 → 无穷大"钉到 SSD** → **所有新写都进最后那个 chunk，它永远住在带 `ssd` tag 的 shard 上**。
- ⚠️ **但"从现在到无穷大"的范围会被困在这个 shard**，除非你修改 tag range → **用 cron 每天更新一次**：

```javascript
> use config
> var tag = db.tags.findOne({"ns" : "dbName.collName",
... "max" : {"shardKey" : MaxKey}})
> tag.min.shardKey = ObjectId()
> db.tags.save(tag)
```

  → **前一天产生的 chunk 就可以迁到别的 shard 了**。

> [!warning] firehose 的两个缺点
> ① **扩展需要改配置**：**SSD 扛不住写入量时，没有简单办法把负载分到另一台**；
> ② **如果你没有高性能机器可灌、也不打算用 tagging，就不要用升序键做片键** —— **否则所有写都会打到单个 shard。**

##### Multi-Hotspot（p268-）

- **矛盾**：**单机 mongod 做"升序写"效率最高，而 **分片** 在"写分散到整个集群"时效率最高**。
- **multi-hotspot 的做法**：**制造多个热点 —— 最好每个 shard 上都有几个** → **写在整个集群上均匀，但在单个 shard 内部是升序的**。
- **用复合片键实现**：
  - **第一部分：粗略的随机值，基数偏低（low-ish cardinality）** —— **可以把它想象成"每个值 ≈ 一个 chunk"**（图 15-6：每块含一个 state + 一段 `_id` 范围）；**数据足够多后，近似每个随机值一个 chunk**；**继续写入则出现多个 chunk 共享同一随机值** —— 这就引出第二部分。
  - **第二部分：升序键** → **同一个 chunk 内部的值始终递增**（图 15-7）。

> [!note] "每个 shard 上刚好一个 chunk" 是理想状态（图 15-8：每个 shard 上都是升序写），**但不可扩展** —— **加一个新 shard 时它没有热点块可放，就分不到写**。
> **所以每个 shard 要有几个热点块（留出成长空间），但不能太多**：**几个热点块能保住升序写的效率，而一个 shard 上有上千个"热点"就退化成随机写了。**

> [!info] 建议复习原书图表：第 269-270 页 - 图 15-7 / 15-8
> 15-7：**插入的文档序列，`_id` 始终递增**；15-8：**切成 chunk 后，每个 chunk 内部 `_id` 递增**。
> **可以把它想象成"一摞摞升序的文档"：每个 shard 上多摞，每摞升序直到该块分裂。分裂后只有其中一个新块还是热点块，另一个基本"死了"、不再增长。只要这些摞在 shard 间分布均匀，写就均匀。**

##### Shard Key Rules and Guidelines（p271-p274）

> [!tip] **选片键 ≈ 建 索引**：**确定按哪个键分片、创建片键，应该让你想起建索引，因为这两个概念很相似。**
> **事实上，你的片键往往就是（或近似于）你用得最多的那个索引。**

**Shard Key Limitations（p271）**

| 限制 | 说明 |
|---|---|
| **片键不能是数组** | **`sh.shardCollection()` 在任何一个键的值是数组时会失败**；**而且之后往该字段插入数组也是不允许的** |
| **片键值插入后不可修改** | **要改片键，必须删文档 → 改键 → 重新插入** → **应选一个不可变或极少变的字段** |
| **大多数特殊索引类型不能作片键** | **特别是不能按地理空间索引分片**；**哈希索引是允许的** |

**Shard Key Cardinality（p271）**

- **片键要有足够多样的值**：**和 **索引** 一样，**分片** 在高基数字段上表现更好**。
  - 例：`logLevel` 只有 `DEBUG` / `WARN` / `ERROR` 三个值 → **MongoDB 最多只能把它切成 3 个 chunk**。
- **补救**：**基数低的键 + 一个变化更多的键组成复合片键**（如 `{"logLevel":1,"timestamp":1}`）→ **关键是"组合"要有高基数**。

##### Controlling Data Distribution（p271-p274）

- **自动分布不一定满足需求**；**集群越大越忙，这些手工手段越不实用，但小集群上你可能想要更多控制权**。

**Using a Cluster for Multiple Databases and Collections（p272-p273）**

- **MongoDB 默认把每个 **集合** 均匀分散到所有 shard** —— 存同质数据时很好，但：
  - **低价值的 log 集合不想占用昂贵服务器的空间**；
  - **强悍的 shard 只想给 realtime 集合用**。

```javascript
> sh.addShardTag("shard0000", "high")
> // shard0001 - no tag
> // shard0002 - no tag
> // shard0003 - no tag
> sh.addShardTag("shard0004", "low")
> sh.addShardTag("shard0005", "low")

> sh.addTagRange("super.important", {"shardKey" : MinKey},
... {"shardKey" : MaxKey}, "high")
> sh.addTagRange("some.logs", {"shardKey" : MinKey},
... {"shardKey" : MaxKey}, "low")
```

- **`MinKey → MaxKey` 全覆盖 = "这个集合整个只能放在带该 tag 的 shard 上"**。
- ⚠️ **这不影响其他 **集合** 的分布**：**其他集合仍会在该 shard 与其他 shard 之间均匀分布**。
- **一个 shard 可以有任意多个 tag** → 想表达"除了 high 之外哪儿都行"，就给所有非 high 的 shard 再打一个共同 tag（如 `whatever`）：

```javascript
> sh.addShardTag("shard0001", "whatever")   // 依次 shard0001..shard0005
> sh.addTagRange("normal.coll", {"shardKey" : MinKey},
... {"shardKey" : MaxKey}, "whatever")
```

> [!warning] tag 的几条注意事项
> 1. **不能"动态"分配集合**（如"新建集合时随机 home 到某个 shard"）—— **但可以写个 cron 去做**；
> 2. **`sh.removeShardTag("shard0005", "whatever")` 可打错补救**；
> 3. ⚠️ **若你把某个 tag range 描述的所有 tag 都删了（比如把标 `high` 的 shard 摘掉 tag），balancer 就找不到任何合法目标 → 数据不会迁移**；**数据仍可读可写，只是无法迁移，直到你改 tag 或 tag range**；
> 4. **删除 tag range 没有 helper，要手工做**：**通过 mongos 操作 `config.tags` 命名空间**；**shard 的 tag 信息存在 `config.shards` 里每个 shard 文档的 `tags` 字段**（**没有 `tags` 字段 = 没有 tag**）。

**Manual Sharding（p273-p274）**

```javascript
> db.settings.update({"_id" : "balancer"}, {"enabled" : false}, true)   // 关掉 balancer（upsert）
> db.chunks.find()                                                      // 看看块都在哪
> sh.moveChunk("test.manual.stuff",
... {user_id: NumberLong("-1844674407370955160")}, "test-rs1")
{ "millis" : 4079, "ok" : 1 }
```

- ⚠️ **如果当前有迁移正在进行，这个设置要等迁移完才生效**；**一旦在途迁移结束，balancer 就不再搬数据**。
- ⚠️ **`moveChunk` 要给出"待迁移块的下界"和目标 shard 名**。

> [!warning] 除非处于特殊情况，否则应该用自动分片
> **如果有个你没预料到的热点 shard，最后可能大部分数据都堆在那一台上。**
> **尤其不要"手工搞非均匀分布"和"跑 balancer"混着来** —— **balancer 发现 chunk 数不均就会把你手工的成果重新打散。**
> **想要非均匀分布，请用上面的 shard tagging。**

### 第 16 章 Sharding Administration（p275-p295）

> [!tip] **分片集群是最难管理的部署形态。本章覆盖：查看集群状态（成员是谁 / 数据在哪 / 哪些连接开着）、如何增删和改换集群成员、管理数据移动与手工搬数据。**

#### Seeing the Current State（p275-p282）

##### Getting a Summary with sh.status（p275-p277）

```javascript
> sh.status()
--- Sharding Status ---
  sharding version: { "_id" : 1, "version" : 3 }
  shards:
    { "_id" : "shard0000", "host" : "localhost:30000",
      "tags" : [ "USPS" , "Apple" ] }
    {  "_id" : "shard0001",  "host" : "localhost:30001" }
    {  "_id" : "shard0002",  "host" : "localhost:30002",  "tags" : [ "Apple" ] }
  databases:
    {  "_id" : "admin",  "partitioned" : false,  "primary" : "config" }
    {  "_id" : "test",  "partitioned" : true,  "primary" : "shard0001" }
      test.foo
        shard key: { "x" : 1, "y" : 1 }
        chunks:
          shard0000    4
          shard0002    4
          shard0001    4
        { "x" : { $minKey : 1 }, "y" : { $minKey : 1 } } -->>
            { "x" : 0, "y" : 10000 } on : shard0000
        ...
      test.ips
        shard key: { "ip" : 1 }
        chunks:
          shard0000    2
          shard0002    3
          shard0001    3
        { "ip" : { $minKey : 1 } } -->> { "ip" : "002.075.101.096" }
          on : shard0000
        ...
          tag: Apple { "ip" : "017.000.000.000" } -->> { "ip" : "018.000.000.000" }
          tag: USPS { "ip" : "056.000.000.000" } -->> { "ip" : "057.000.000.000" }
    {  "_id" : "test2",  "partitioned" : false,  "primary" : "shard0002" }
```

- **chunk 少时逐一打印；chunk 多了就只给汇总**（片键 + 每 shard 多少块）。
- **`sh.status(true)` 强制 verbose（打印全部 chunk）**。
- ⚠️ **`sh.status()` 的所有信息都来自 config 数据库**，**且它跑的是一个 [[MapReduce]]** → **用了 `--noscripting` 时不能跑 `sh.status()`**。

##### Seeing Configuration Information（p277-p282）

> [!warning] **永远不要直接连 config server**（怕误改/误删 config 数据）。
> **应该连 mongos，然后 `use config`。**
> **通过 mongos 改 config 数据，mongos 会保证三个 config server 同步，并阻止诸如"误删 config 数据库"之类的危险操作。**
> **一般不要直接改 config 数据库里的任何数据**（例外见下文）；**改了通常要重启所有 mongos 才生效。**

**config.shards**

```javascript
> db.shards.findOne()
{
    "_id" : "spock",
    "host" : "spock/server-1:27017,server-2:27017,server-3:27017",
    "tags" : [ "us-east", "64gb mem", "cpu3" ]
}
```

- **`_id` 取自副本集名 → 集群里每个副本集必须有唯一名字**；
- **`host` 会在你改副本集配置（增删成员）时自动更新**（⚠️ **不要手工改 `config.shards`**）。

**config.databases**

```javascript
> db.databases.find()
{ "_id" : "admin", "partitioned" : false, "primary" : "config" }
{ "_id" : "test1", "partitioned" : true,  "primary" : "spock" }
{ "_id" : "test2", "partitioned" : false, "primary" : "bones" }
```

- **`partitioned: true` 表示该库跑过 `enableSharding`**；**`primary` 是该库的"大本营"** —— **默认情况下该库新建的集合都建在 primary shard 上**。

**config.collections**（**只记录已分片的集合**）

```javascript
> db.collections.findOne()
{
    "_id" : "test.foo",
    "lastmod" : ISODate("1970-01-16T17:53:52.934Z"),
    "dropped" : false,
    "key" : { "x" : 1, "y" : 1 },
    "unique" : true
}
```

| 字段 | 含义 |
|---|---|
| **`_id`** | **集合的命名空间** |
| **`key`** | **片键**（本例是 `x`+`y` 的复合键） |
| **`unique`** | **片键是否是唯一索引**；**仅当为 true 时才显示**（**默认片键不唯一**） |

**config.chunks**

```javascript
{
    "_id" : "test.hashy-user_id_-1034308116544453153",
    "lastmod" : { "t" : 5000, "i" : 50 },
    "lastmodEpoch" : ObjectId("50f5c648866900ccb6ed7c88"),
    "ns" : "test.hashy",
    "min" : { "user_id" : NumberLong("-1034308116544453153") },
    "max" : { "user_id" : NumberLong("-732765964052501510") },
    "shard" : "test-rs2"
}
```

| 字段 | 含义 |
|---|---|
| **`_id`** | **chunk 唯一标识，一般是"命名空间 + 片键 + 下界"** |
| **`ns`** | 该 chunk 属于哪个集合 |
| **`min`** | **块范围的最小值（包含）** |
| **`max`** | **块内所有值都小于它（不包含）** |
| **`shard`** | 该 chunk 在哪个 shard 上 |

> [!note] `lastmod` / `lastmodEpoch` 用于 chunk 版本控制
> **`t` = 主版本（chunk 迁移到新 shard 时变），`i` = 次版本（chunk 分裂时变）。**
> **这样才能把分裂后的"新小 chunk"和原来的同名 chunk 区分开。**
> **`sh.status()` 的大部分信息就是从 `config.chunks` 汇总来的。**

**config.changelog**（**记录所有 split 和 migrate**）

split 记录示例（**集合的第一次 chunk 分裂**）：

```javascript
{
    "_id" : "router1-2013-02-09T18:08:12-5116908cab10a03b0cd748c3",
    "server" : "spock-01",
    "clientAddr" : "10.3.1.71:62813",
    "time" : ISODate("2013-02-09T18:08:12.574Z"),
    "what" : "split",
    "ns" : "test.foo",
    "details" : {
        "before" : { "min" : {...$minKey...}, "max" : {...$maxKey...},
                     "lastmod" : Timestamp(1000, 0), "lastmodEpoch" : ObjectId("000...") },
        "left"   : { "min" : {...$minKey...}, "max" : { "x" : 0, "y" : 10000 },
                     "lastmod" : Timestamp(1000, 1), ... },
        "right"  : { "min" : { "x" : 0, "y" : 10000 }, "max" : {...$maxKey...},
                     "lastmod" : Timestamp(1000, 2), ... }
    }
}
```

- **每个新 chunk 的次版本递增**：`Timestamp(1000,1)` 与 `Timestamp(1000,2)`。
- ⚠️ **一次 migrate 会产生 4 条 changelog**：**开始 / from shard / to shard / commit**。**中间两条给出每一步耗时，可用来判断瓶颈是磁盘、网络还是别的。**

**"from" shard 的 5 步**（`moveChunk.to` 文档）：

```javascript
"step1 of 5" : 0, "step2 of 5" : 0, "step3 of 5" : 900, "step4 of 5" : 0, "step5 of 5" : 142
```

1. **检查命令参数**；
2. **向 config server 确认能否拿到迁移用的分布式锁**；
3. **尝试联系 "to" shard**；
4. **拷贝数据（"the critical section"）**；
5. **与 "to" shard 和 config server 协同确认迁移**。

**"to" shard 的 6 步**（`moveChunk.from` 文档）：

```javascript
"step1 of 6" : 0, "step2 of 6" : 2, "step3 of 6" : 33, "step4 of 6" : 1032, "step5 of 6" : 12, "step6 of 6" : 0
```

1. **迁移索引**（**若该 shard 从未持有过此集合的 chunk，需要知道哪些字段被索引了；否则是 no-op**）；
2. **删除该 chunk 范围内的残留数据**（**可能来自失败的迁移或 restore**）；
3. **把该 chunk 内所有文档拷到 "to" shard**；
4. **在 "to" shard 上重放拷贝期间发生在这些文档上的操作**；
5. **等待 "to" shard 把新迁来的数据复制到多数派**；
6. **提交迁移：改 chunk 元数据，声明它现在属于 "to" shard**。

> [!warning] **从 step4 开始，"to" 与 "from" 两个 shard 必须保持密切通信**（shard 之间直接对话 + 与 config server 对话）。
> **若 "from" 服务器在最后几步网络不稳定，可能陷入"既无法撤销也无法继续"的状态 —— 此时 mongod 会自行关闭。**

**config.tags / config.settings**

```javascript
> db.tags.find()
{
    "_id" : { "ns" : "test.ips", "min" : {"ip" : "056.000.000.000"} },
    "ns" : "test.ips",
    "min" : {"ip" : "056.000.000.000"},
    "max" : {"ip" : "057.000.000.000"},
    "tag" : "USPS"
}
```

- **`config.settings` 存 balancer 设置与 chunk size**；⚠️ **改它也要连 mongos，不要直连 config server**。

#### Tracking Network Connections（p282-p285）

##### Getting Connection Statistics（p282-p283）

```javascript
> db.adminCommand({"connPoolStats" : 1})
{
    "createdByType": { "sync": 857, "set": 4 },
    "numDBClientConnection": 35,
    "numAScopedConnection": 0,
    "hosts": {
        "config-01:10005,config-02:10005,config-03:10005": { "created": 857, "available": 2 },
        "spock/spock-01:10005,spock-02:10005,spock-03:10005": { "created": 4, "available": 1 }
    },
    "totalAvailable": 3,
    "totalCreated": 861,
    "ok": 1
}
```

| 形态 | 含义 |
|---|---|
| **`host1,host2,host3`** | **config server 连接，也叫 "sync" 连接** |
| **`name/host1,...,hostN`** | **到 shard 的连接** |
| **`available`** | **该实例连接池里当前可用的连接数** |

- ⚠️ **该命令只在 mongos 进程和作为 shard 成员的 mongod 上可用**。
- **shard 上也会看到到其他 shard 的连接**（**迁移时一个 shard 的 primary 会直连另一个 shard 的 primary 去"吸"数据**）。
- **迁移发生时，shard 会建立一个 `ReplicaSetMonitor` 来跟踪对端的健康状态**；**mongod 从不销毁这个 monitor** → **你会在一个副本集的日志里看到另一个副本集成员的消息，这完全正常，对应用无影响**。

##### Limiting the Number of Connections（p283-p285）

- **客户端连 mongos → mongos 至少建一条到 shard 的连接** → **每条客户端连接都会产出至少一条 mongos→shard 的出向连接**。
- ⚠️ **mongos 允许最多 20,000 连接（与 mongod 相同）** → **5 个 mongos × 各 10,000 客户端连接，可能试图往一个 shard 上建 50,000 条连接！**

**用 `maxConns` 限制单个 mongos 能建的连接数**：

```
maxConns = 20,000 − (numMongosProcesses × 3) − (numMembersPerReplicaSet × 3) − (other / numMongosProcesses)
```

| 项 | 说明 |
|---|---|
| **`numMongosProcesses × 3`** | **每个 mongos 对每个 mongod 建 3 条连接**：**转发客户端请求的连接 + 错误跟踪连接（writeback listener）+ 监控副本集状态的连接** |
| **`numMembersPerReplicaSet × 3`** | **primary 给每个 secondary 建一条，每个 secondary 给 primary 建两条，合计 3 条** |
| **`other / numMongosProcesses`** | **`other` = 各种杂项进程（MMS agent、运维直连 shell、到其它 shard 的迁移连接等）** |

- ⚠️ **`maxConns` 只是阻止 mongos 建更多连接** —— **连接耗尽时它并不会做什么特别有帮助的事，只会阻塞请求等待连接释放** → **必须由你的应用自己避免使用这么多连接，尤其是 mongos 变多时**。
- ⚠️ **reconnection storm**：**实例正常退出会先关连接，对端立刻收到 socket 错误并刷新；但若因断电、崩溃、网络问题突然离线，socket 不会干净关闭** → **其它服务器要等真正操作时才发现连接坏了再逐条刷新**。**几千条连接逐条刷新会刷出大量错误**；**除了重启陷在重连风暴里的进程，没有特别好的预防办法**。

#### Server Administration（p285-p289）

##### Adding Servers（p285）

- **mongos 可以随时加**：**只要 `--configdb` 指向正确的 config server 集合，客户端立刻可用**。
- **加新 shard 用 `addShard`**（见第 14 章）。

##### Changing Servers in a Shard（p285-p286）

- **改 shard 的成员构成**：**直连该 shard 的 primary（不要走 mongos）做副本集 reconfig** → **集群配置会自动感知并更新 `config.shards`**。⚠️ **不要手工改 `config.shards`**。
- **唯一例外：你当初是用单机服务器（而非副本集）作 shard 启动的集群。**

**把单机 shard 转成副本集（复杂、易错、不推荐，需停机）9 步**：

1. **停止对系统的请求**；
2. **关掉这台单机服务器（称 server-1）以及所有 mongos**；
3. **用 `--replSet` 重启 server-1**；
4. **连上 server-1，把它初始化为单成员副本集**；
5. **连到每个 config server，把该 shard 在 `config.shards` 里的条目改成 `setName/server-1:27017` 形式**；⚠️ **必须保证三个 config server 信息完全一致（手工编辑 config server 是有风险的！）** —— **校验办法：在每个 config server 上跑 `db.runCommand({"dbhash" : 1})`（给出每个集合的 MD5）；config 库里有些集合在不同 config server 上本就不同，但 `config.shards` 不应该不同**；
6. **重启所有 mongos**（**它们启动时会从 config server 读 shard 数据，并把这个副本集当作 shard**）；
7. **重启所有 shard 的 primary 以刷新配置数据**；
8. **重新放开请求**；
9. **给 server-1 的集合添加其它成员**。

> [!tip] **更省事的做法：加一个空的副本集 shard，然后把单机 shard 移除**（见下）。**让迁移去搬数据。**

##### Removing a Shard（p286-p288）

- ⚠️ **一般不应该移除 shard**；**频繁增删 shard 会给系统带来不必要的巨大压力**。**shard 加多了，正确做法是"等系统长进来"，而不是删掉以后再加回来。**

**先确保 balancer 是开着的**，然后：

```javascript
> db.adminCommand({"removeShard" : "test-rs3"})
{
    "msg" : "draining started successfully",
    "state" : "started",
    "shard" : "test-rs3",
    "note" : "you need to drop or movePrimary these databases",
    "dbsToMove" : [ "blog", "music", "prod" ],
    "ok" : 1
}
```

**重复执行可看进度**：

```javascript
> db.adminCommand({"removeShard" : "test-rs3"})
{ "msg" : "draining ongoing", "state" : "ongoing",
  "remaining" : { "chunks" : NumberLong(5), "dbs" : NumberLong(0) }, "ok" : 1 }
```

- ⚠️ **chunk 可能需要先分裂才能迁移** → **drain 期间系统里 chunk 总数可能变多**。
  - 例：**5 shard 集群 10/10/10/11/11 = 52 块；移除 `test-rs3` 后变成 15/15/15/15 = 60 块，其中 18 块来自 test-rs3（原有 11 块 + drain 分裂新增 7 块）**。

**chunk 搬完后，还要把"安家"在该 shard 上的数据库挪走**：

```javascript
> db.adminCommand({"removeShard" : "test-rs3"})
{ "msg" : "draining ongoing", "state" : "ongoing",
  "remaining" : { "chunks" : NumberLong(0), "dbs" : NumberLong(3) },
  "note" : "you need to drop or movePrimary these databases",
  "dbsToMove" : [ "blog", "music", "prod" ], "ok" : 1 }

> db.adminCommand({"movePrimary" : "blog", "to" : "test-rs4"})
{ "primary " : "test-rs4:test-rs4/ubuntu:31500,ubuntu:31501,ubuntu:31502", "ok" : 1 }

> db.adminCommand({"removeShard" : "test-rs3"})
{ "msg" : "removeshard completed successfully", "state" : "completed", "shard" : "test-rs3", "ok" : 1 }
```

> [!warning] **一旦开始 draining，没有内建的方法可以中止。**
> **另外：若有 jumbo chunk，可能必须临时调大 chunk size 才能让它被搬走。**

##### Changing Config Servers（p288）

- ⚠️ **改动 config server 的任何东西都是困难、危险且通常涉及停机的**。**做任何 config server 维护之前先备份。**
- **所有 mongos 运行时必须持有相同的 `--configdb` 值** → **要改就必须先停掉全部 mongos，确认它们都停了（不能有一个还带着旧的 `--configdb` 在跑），再用新的 `--configdb` 重启。**

**最常见的任务：从 1 个 config server 变 3 个**：

1. **停掉 mongos、config server、所有 shard**；
2. **把 config server 的数据目录拷到两台新 config server**（**三台数据目录完全一致**）；
3. **启动三台 config server 和各 shard**；
4. **用指向三台 config server 的 `--configdb` 启动每个 mongos**。

#### Balancing Data（p289-p295）

##### The Balancer（p289-p290）

```javascript
> sh.setBalancerState(false)
> db.locks.find({"_id" : "balancer"})["state"]
0
```

- ⚠️ **关掉 balancer 几乎是所有管理活动的前提**。**关掉后不会开始新一轮均衡，但也不会让正在进行的那一轮立刻停下**（**迁移一般无法说停就停**）→ **要查 `config.locks` 确认**（**`0` = 已停**）。
- ⚠️ **均衡会给系统加负载**：**目标 shard 要向源 shard 查询 chunk 内所有文档、插入，然后源 shard 再删掉**。**两种情况下迁移会造成性能问题**：
  1. **使用热点片键** → **持续不断的迁移（所有新块都在热点上产生）**，**系统必须有能力扛住从热点 shard 流出的数据**；
  2. **加新 shard** → **触发一波迁移去填充它**。

**给均衡开时间窗（只在 13:00-16:00 均衡）**：

```javascript
> db.settings.update({"_id" : "balancer"},
... {"$set" : {"activeWindow" : {"start" : "13:00", "stop" : "16:00"}}},
... true )
```

> [!warning] 手工均衡 + 自动 balancer 混用的陷阱
> **自动 balancer 只看"当前状态"做决策，不看历史**。
> 例：**shardA / shardB 各 500 块，shardA 写很多 → 你关掉 balancer，把 30 个最活跃的块搬到 shardB → 一开 balancer，它会立刻把 30 个块（可能是另外 30 个）从 shardB 搬回 shardA 以拉平计数。**
> **对策：先把 30 个"安静"的块从 shardB 搬到 shardA，让两边不失衡；或者在 shardA 上做 30 次 split 把 chunk 数拉平。**
> ⚠️ **balancer 的度量只是"chunk 数量"，不是"数据量"** → **少量大块的 shard 可能被当成迁移目标，接收来自"很多小块但总数据量更小"的 shard 的数据。**

##### Changing Chunk Size（p290-p291）

- **一个 chunk 里可以有 0 到数百万个文档**；**chunk 越大，迁移耗时越长**。
- **第 13 章用 1 MB（为了快速看到块移动），生产不现实**；**默认是 64 MB** —— **在"迁移容易"与"迁移抖动"之间的良好平衡**。

```javascript
> db.settings.findOne()
{ "_id" : "chunksize", "value" : 64 }
> db.settings.save({"_id" : "chunksize", "value" : 32})
```

- ⚠️ **已有 chunk 不会立刻变小，而是随着分裂逐步趋向新尺寸**；**mongos 会自动加载新值**。
- ⚠️ **这是集群级设置，影响所有集合和数据库** → **一个集合要小 chunk、另一个要大 chunk 时，只能折中，或者把它们放到不同集群**。
- **迁移太频繁或文档很大 → 调大 chunk size**。

##### Moving Chunks（p291-p292）

```javascript
> sh.moveChunk("test.users", {"user_id" : NumberLong("1844674407370955160")},
... "spock")
{ "millis" : 4079, "ok" : 1 }
```

- **必须用片键来定位要搬哪个块**；**最方便的写法是给下界**（**块内任意值也行，但上界不行 —— 上界并不真的属于这个块**）。
- ⚠️ **该命令会等搬完才返回，所以可能跑很久**；**跑得久时看日志最有用**。

**chunk 超过 max chunk size 时 mongos 拒绝搬**：

```javascript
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

**先用 `splitAt` 手工分裂**：

```javascript
> db.chunks.find({"ns" : "test.users",
... "min.user_id" : NumberLong("1844674407370955160")})
{
    "_id" : "test.users-user_id_NumberLong(\"1844674407370955160\")",
    "ns" : "test.users",
    "min" : { "user_id" : NumberLong("1844674407370955160") },
    "max" : { "user_id" : NumberLong("2103288923412120952") },
    "shard" : "test-rs2"
}
> sh.splitAt("test.ips", {"user_id" : NumberLong("2000000000000000000")})
{ "ok" : 1 }
```

> [!note] ⚠️ 原文此处 `splitAt` 的命名空间是 **`test.ips`**，与上下文的 **`test.users`** 不一致（应为 `test.users`）。

##### Jumbo Chunks（p292-p294）

- **成因**：**片键粒度太粗，导致一个块无法再分裂**。
  - 例：**片键是 `"date"` 字符串 `"year/month/day"` → 每天最多一个 chunk**；**某天流量暴涨 1000 倍** → **这一天的块远大于其他块，但因为所有文档片键值相同，它完全不可分裂**。
- ⚠️ **一旦 chunk 大于 `config.settings` 里的 max chunk size，balancer 就不允许搬它** → **这种"不可分裂、不可移动"的块叫 jumbo chunk**。

**后果（反直觉）**：**所有 shard 的 chunk 数量看起来完全均衡，但热点 shard 的磁盘会涨得快得多** —— 因为 **balancer 只能搬非 jumbo 块，于是把小块全从热点 shard 迁走了，热点 shard 上剩下的越来越多是 >64MB 的块**。

**识别**：

```javascript
> sh.status()
...
    { "x" : 5 } -->> { "x" : 6 } on : shard0001 jumbo
    { "x" : 6 } -->> { "x" : 7 } on : shard0001 jumbo
...
```

```javascript
> use config
> var chunks = db.chunks.find({"ns" : "acme.analytics"}).toArray()
> use dbName
> db.runCommand({"dataSize" : "dbName.collName",
... "keyPattern" : {"date" : 1}, // shard key
... "min" : chunks[0].min,
... "max" : chunks[0].max})
{ "size" : 11270888, "numObjects" : 128081, "millis" : 100, "ok" : 1 }
```

> [!warning] **`dataSize` 要扫描块内数据才能算出大小，本身有成本** → **尽量用你对数据的先验知识缩小范围**（如"11 月 1 日特别忙"就只查那天的块；**用 **GridFS** 且按 `files_id` 分片时，可以查 `fs.files` 得到文件大小**）。

**手工分散 jumbo chunk（复杂但无需停机，可能变慢）—— 6 步**：

1. **关 balancer**：`sh.setBalancerState(false)`；
2. **临时把 chunk size 调大（如 10,000 MB），并记下原值**：

```javascript
> use config
> db.settings.save({"_id" : "chunksize", "value" : 10000})
```

3. **用 `moveChunk` 把 jumbo chunk 从 "from" shard 搬走**；**担心影响性能就加 `secondaryThrottle`**：

```javascript
> db.adminCommand({"moveChunk" : "acme.analytics",
... "find" : {"date" : new Date("10/23/2012")},
... "to" : "shard0002",
... "secondaryThrottle" : true})
```

   - **`secondaryThrottle` 强制迁移周期性地等到多数派 secondaries 复制完成**；⚠️ **只在 shard 是副本集（而非单机）时才有效**；
4. **对 donor shard 上剩余的块跑 `splitChunk`，直到它的块数与其他 shard 大致相当**；
5. **把 chunk size 改回原值**：`db.settings.save({"_id" : "chunksize", "value" : 64})`；
6. **开 balancer**：`sh.setBalancerState(true)`。（**再开之后它也搬不动 jumbo 块了 —— 它们被自己的尺寸"钉死"在原地。**）

**预防 jumbo chunk**：**让片键粒度更细** —— **几乎每个文档都有唯一的片键值，或者至少"同一个片键值下的数据永远不超过 chunksize"**。
- **`year/month/day` → 加时、分、秒**；
- **粗粒度键（如 log level）→ 复合上一个高粒度字段（MD5 哈希或 UUID）**，**这样即使第一个字段大量重复也总能分裂**。

##### Refreshing Configurations（p295）

```javascript
> db.adminCommand({"flushRouterConfig" : 1})
```

- **mongos 有时不会正确从 config server 更新配置** —— **遇到"配置不是你预期的"、"mongos 看起来过时"、"找不到你确定存在的数据"时，用它手工清空所有缓存**。
- **还不灵，就重启所有 mongos / mongod 来清缓存。**

---

## Part V Application Administration（应用管理，p297-p322）

> [!tip] 本部分定位：从"把系统搭起来"转向"怎么看懂系统在干什么" —— **监控、性能调优、备份与恢复**。

### 第 17 章 Seeing What Your Application Is Doing（p299-p310）

> [!tip] 本章三件事：**如何找出慢操作并杀掉它们；如何获取并解读集合/数据库的统计信息；如何用命令行工具看清 MongoDB 在干什么。**

#### Seeing the Current Operations（p299-p300）

- **找慢操作最简单的办法就是看"正在跑什么"** —— **慢的东西更可能还在跑、跑得更久**。**不保证一定抓到，但是很好的第一步**。

```javascript
> db.currentOp()
{
    "inprog" : [
        {
            "opid" : 34820,
            "active" : true,
            "secs_running" : 0,
            "op" : "query",
            "ns" : "test.users",
            "query" : { "count" : "users",
                        "query" : { "username" : "user12345" },
                        "fields" : { } },
            "client" : "127.0.0.1:39931",
            "desc" : "conn3",
            "threadId" : "0x7f12d61c7700",
            "connectionId" : 3,
            "locks" : { "^" : "r", "^test" : "R" },
            "waitingForLock" : false,
            "numYields" : 0,
            "lockStats" : {
                "timeLockedMicros" : { },
                "timeAcquiringMicros" : { "r" : NumberLong(9), "w" : NumberLong(0) }
            }
        },
        ...
    ]
}
```

| 字段 | 含义 |
|---|---|
| **`opid`** | **操作的唯一标识** —— **可以用它 kill 掉这个操作** |
| **`active`** | **是否正在运行**；**`false` 表示它已 yield 或正在等锁** |
| **`secs_running`** | **已运行多久** —— **用来找耗时过长/吃资源的操作** |
| **`op`** | **操作类型**：**一般是 query / insert / update / remove**；⚠️ **数据库命令也被当作 query 处理** |
| **`ns`** | 操作所在的命名空间 |
| **`desc`** | **可与日志对应**：**该连接相关的每条日志都会带 `[conn3]` 前缀**，**可以用来 grep 日志** |
| **`locks`** | **该操作持有的锁类型**；**`"^"` 表示全局锁**（`"^test"` = test 库上的锁） |
| **`waitingForLock`** | **是否正在阻塞等锁** |
| **`numYields`** | **该操作 yield（释放锁让别人跑）的次数** |
| **`lockStats.timeAcquiringMicros`** | **获取锁花掉的微秒数**（分读 `r` / 写 `w`） |

> [!note] yield 的条件（重要）
> **一般任何"搜索文档"的操作（查询、更新、删除）都可以 yield。**
> **但只有在有其他操作排队等着拿它的锁时才会 yield** —— **如果 `waitingForLock` 里没有操作，当前操作就不会 yield。**

| **`lockStats.timeAcquiringMicros`** | **这个操作拿到它需要的锁花了多长时间** |

**过滤**：**给 `currentOp()` 传一个查询参数**，可以只筛出满足条件（某个命名空间、跑了多久等）的操作，**可以用所有常规查询操作符**：

```javascript
> db.currentOp({"ns" : "prod.users"})
```

##### Finding Problematic Operations（p301）

- **`db.currentOp()` 最常见的用途是找慢操作** —— **找出所有耗时超过某阈值的查询**，**可能暗示缺索引或字段过滤不当**。
- **有时你会发现"不该出现的查询"在跑**，**一般是某台 app server 跑着旧的/有 bug 的软件版本** → **用 `client` 字段追查这些意外操作来自哪里**。

##### Killing Operations（p301）

```javascript
> db.killOp(123)
```

- ⚠️ **不是所有操作都能被杀** —— **一般只有在 yield 的时候才能杀**，所以 **update / find / remove 都能杀**；**持有锁或正在等锁的操作通常杀不掉**。
- **发出 kill 后，该操作在 `db.currentOp()` 里会出现 `killed` 字段**；**但只有它从当前操作列表里消失才算真的死了**。

##### False Positives（p302）

> [!note] 找慢操作时会看到一些"看起来很慢"的**内部长跑操作**，属正常，**不要去杀**：
> - **复制线程**（**它会尽可能持续地从同步源拉取更多操作**）；
> - **分片 的 writeback listener**（**`writebacklistener` 命令**）；
> - **任何对 `local.oplog.rs` 的长查询**。
> **杀掉它们 MongoDB 会自动重启，但你不该这么做**：**杀复制线程会短暂中断复制，杀 writeback listener 可能让 mongos 漏掉真实的写错误。**

##### Preventing Phantom Operations（p302）

**"幽灵操作"现象**：**你停掉了灌数据的 job、也 kill 掉了当前所有 update，但仍然不断看到新的 update 冒出来！**

- **成因**：**如果用 unacknowledged writes，应用发写可能快于 MongoDB 处理能力**；**MongoDB 一积压，这些写就堆在操作系统的 socket 缓冲区里**。**你 kill 掉 MongoDB 正在处理的写，它就开始处理缓冲区里的写** —— **即使客户端已经停了，进了缓冲区的写也会被处理，因为它们"已经被接收"了（只是还没处理）**。
- ✅ **预防：用 acknowledged writes** —— **让每次写等到上一次写真正完成，而不只是等到它落在数据库服务器的缓冲区里。**

##### Using the System Profiler（p302-p304）

- **system profiler 把操作记录到特殊的 `system.profile` 集合**；**信息非常丰富，但有代价：会拖慢 mongod 整体性能** → **最好只周期性开启，抓一段流量切片**。**系统已经高负载时，改用本章其他手段**。

```javascript
> db.setProfilingLevel(2)
{ "was" : 0, "slowms" : 100, "ok" : 1 }
> db.setProfilingLevel(1, 500)   // 只记慢操作，阈值 500ms
{ "was" : 2, "slowms" : 100, "ok" : 1 }
> db.setProfilingLevel(0)        // 关闭
{ "was" : 1, "slowms" : 500, "ok" : 1 }
> db.getProfilingLevel()
```

| 级别 | 含义 |
|---|---|
| **`0`** | **关闭（默认，不记录任何东西）** |
| **`1`** | **只记慢操作**；**默认阈值 100 ms**，**第二个参数可自定义** |
| **`2`** | **记录所有读写** |

> [!warning] 级别 2 的代价
> **profiling 是按库启用的，性能惩罚很重**：**每次写都要额外写一次，每次读都必须拿写锁（因为它要往 `system.profile` 写一条记录）。**
> ⚠️ **`slowms` 即使关掉 profiling 也生效** —— **它决定了日志里打印慢操作的阈值**。**若你把 `slowms` 设成 2，那么即使 profiling 关闭，所有超过 2 ms 的操作也会刷进日志** → **调低 `slowms` 抓完问题后，记得在关 profiling 之前把它调回去。**

```javascript
> db.foo.insert({x:1})
> db.foo.update({},{$set:{x:2}})
> db.foo.remove()
> db.system.profile.find().pretty()
{
    "ts" : ISODate("2012-11-07T18:32:35.219Z"),
    "op" : "insert",
    "ns" : "test.foo",
    "millis" : 37,
    "client" : "127.0.0.1",
    "user" : ""
}
{
    "ts" : ISODate("2012-11-07T18:32:47.334Z"),
    "op" : "update",
    "ns" : "test.foo",
    "query" : { },
    "updateobj" : { "$set" : { "x" : 2 } },
    "nscanned" : 1,
    "fastmod" : true,
    "millis" : 3,
    "client" : "127.0.0.1",
    "user" : ""
}
```

- **`client` 可看是哪个客户端发的**；**开了认证时还能看到是哪个用户**。
- ⚠️ **profiling level 不是持久化的**：**重启数据库会清零**。命令行有 `--profile` 和 `--slowms`，**但调高 profiling 级别一般是临时调试手段，不适合长期写进配置**。
- ⚠️ **若开 profiling 时 `system.profile` 不存在，MongoDB 会为它创建一个几 MB 的小 capped collection** — **要长时间跑 profiler 可能不够**。
  - **做法**：**关 profiling → 删掉 `system.profile` → 手动新建一个你想要的尺寸的 capped collection → 再开 profiling**。

##### Calculating Sizes（p305-p307）

**文档**：

```javascript
> Object.bsonsize({_id:ObjectId()})
22
> // ""+ObjectId() converts the ObjectId to a string
> Object.bsonsize({_id:""+ObjectId()})
39
> Object.bsonsize(db.users.findOne())
```

> [!tip] **用 **ObjectId** 存 `_id` 比存字符串省空间：22 字节 vs 39 字节。**
> ⚠️ **`Object.bsonsize()` 不含 padding，也不含索引** —— **这两者在集合总大小里常常占比很大**。

**集合**：

```javascript
> db.boards.stats()
{
    "ns" : "brains.boards",
    "count" : 12,
    "size" : 32292,
    "avgObjSize" : 2691,
    "storageSize" : 270336,
    "numExtents" : 3,
    "nindexes" : 2,
    "lastExtentSize" : 212992,
    "paddingFactor" : 1.0099999999999825,
    "flags" : 1,
    "totalIndexSize" : 16352,
    "indexSizes" : { "_id_" : 8176, "username_1_slug_1" : 8176 },
    "ok" : 1
}
```

| 字段 | 含义 |
|---|---|
| **`size`** | **对每个文档调 `Object.bsonsize()` 再求和**；**等价于 `avgObjSize × count`** |
| **`storageSize`** | **除了文档字节，还包含每个文档的 padding、索引，以及已预留但尚未使用的空间**（**集合"末尾"总有空空间以便快速追加**） |
| **`nindexes`** | **索引数量**；⚠️ **索引建完才会计入，不在这个列表里就不能用** |
| **`indexSizes`** | 每个索引的大小 |
| **`paddingFactor`** | 当前 padding 因子 |

> [!note] 索引的空闲空间
> **索引通常比它存储的数据量大得多**（**有大量空闲空间以优化新增条目**）。
> **用 right-balanced **索引** 可以把空闲空间降到最小**；**随机分布的索引一般约 50% 空闲空间，而升序索引约 10%。**

- **`stats()` 可传缩放因子**：**1024 = KB，`1024*1024` = MB，以此类推**（如 `db.big.stats(1024*1024*1024*1024)` 得到 TB）。

**数据库**：

```javascript
> db.stats()
{
    "db" : "brains",
    "collections" : 11,
    "objects" : 1109,
    "avgObjSize" : 299.79440937781783,
    "dataSize" : 332472,
    "storageSize" : 1654784,
    "numExtents" : 15,
    "indexes" : 11,
    "indexSize" : 114464,
    "fileSize" : 201326592,
    "nsSizeMB" : 16,
    "ok" : 1
}
```

| 字段 | 含义 |
|---|---|
| **`objects`** | **该库所有集合的文档总数** |
| **`fileSize`** | ⭐ **应该是最大的** —— **分配给数据库文件的总量** ≈ **数据目录里所有 `brains.*` 文件大小之和** |
| **`storageSize`** | **一般是第二大的** —— **数据库实际在用空间**。与 `fileSize` 的差 = **预分配文件** |
| **`dataSize`** | **数据本身占的空间**（**不含 free list，但含文档 padding**）→ **`storageSize − dataSize` ≈ 已删除文档的空间** |

> [!note] 为什么总有空文件？
> **数据目录里 `brains.0`、`brains.1`、`brains.2`，其中 `brains.2` 全是 0**；**只要往 `brains.2` 写了任何东西，`brains.3` 就会被分配出来** —— **每个数据库应始终保有一个空（全 0）文件，这个空文件（加上前面文件里还没用到的部分）就是 `fileSize` 与 `storageSize` 的差额。**

- **`nsSizeMB` = `.ns` 文件大小**（**本质上是数据库的"目录表"**）；⚠️ **对一个不存在的库调 `db.stats()` 会得到 `nsSizeMB : 0`** —— **任何存在的库都需要 `.ns` 文件**。
- ⚠️ **在 lock percentage 很高的系统上列出数据库会很慢并阻塞其他操作，尽量避免**。

##### Using mongotop and mongostat（p307-p309）

- **`mongotop`**：**类似 UNIX 的 `top`，给出哪些集合最忙**；**`mongotop --locks` 给出每个库的锁统计**。
- **`mongostat`**：**服务器级信息**；**默认每秒打印一次**（可在命令行传秒数修改）；**每个字段是"自上次打印以来该活动发生了多少次"**。

| 字段 | 含义 |
|---|---|
| **`insert/query/update/delete/getmore/command`** | **各类操作的计数** |
| **`flushes`** | **mongod 把数据刷到磁盘的次数** |
| **`mapped`** | **mongod 映射的内存量**（**大致等于你的数据目录大小**） |
| **`vsize`** | **mongod 使用的虚拟内存**（**一般是数据目录的两倍：一次给映射文件，一次给 journal**） |
| **`res`** | **mongod 实际使用的内存**（**一般应尽可能接近机器上的全部内存**） |
| **`locked db`** | **上一个时间片里锁占用时间最长的库**；**报告的是"该库被锁的时间百分比" + "全局锁持有时长"** → ⚠️ **这个值可能超过 100%** |
| **`idx miss %`** | ⚠️ **mongostat 里最容易被误解的字段**：**它其实是"多少次索引访问发生了 page fault"** —— **索引条目（或正在搜索的索引片段）不在内存里，mongod 不得不去读盘** |
| **`qr\|qw`** | **读/写队列长度**：**有多少读写在阻塞等待处理** |
| **`ar\|aw`** | **活跃客户端数**：**当前正在执行读写的客户端** |
| **`netIn` / `netOut`** | **进出网络字节数**（**按 MongoDB 自己的统计，不一定等于 OS 的测量结果**） |
| **`conn`** | **该服务器打开的连接数（进 + 出）** |
| **`time`** | **这批统计的采样时刻** |

- **可以对副本集或分片集群跑 mongostat**；**加 `--discover` 会从初始连接的成员去发现集合/集群的所有成员，每个服务器每秒打一行** —— **大集群上很快会失控，但小集群或配合可视化工具很好用**。
- **`mongostat` 适合快速快照；长期监控首选 MMS 之类的工具**（见第 21 章）。

### 第 18 章 Data Administration（p311-p322）

> [!tip] 本章覆盖集合与数据库的管理：**搭建认证与用户账号、在运行中的系统上建 **索引**、"预热"新服务器、整理数据文件碎片、手工预分配数据文件。**
> **这些一般不是日常任务，但对应用性能可能至关重要。**

#### Setting Up Authentication（p311-p313）

- **MongoDB 最好的安全做法是在可信环境里运行**（**确保只有可信机器能连上服务器**）；**此外它支持按连接认证，权限粒度相当粗**。

##### Authentication Basics（p312-p313）

- **每个数据库可以有任意多个用户**；**开启安全后只有已认证用户才能读写**。
- **两个特殊数据库**：**`admin` 和 `local` 里的用户可以对任何数据库执行操作** —— **可以看作 superuser**。**admin 用户认证后能读写任何数据库，还能执行某些仅管理员可用的命令**（如 `listDatabases`、`shutdown`）。

```javascript
> use admin
> db.addUser("root", "abcd");
{ "user" : "root", "readOnly" : false, "pwd" : "1a0f1c3c3aa1d592f490a2addc559383" }
> use test
> db.addUser("test_user", "efgh");
{ "user" : "test_user", "readOnly" : false, "pwd" : "6076b96fc3fe6002c810268702646eec" }
> db.addUser("read_user", "ijkl", true);
{ "user" : "read_user", "readOnly" : true, "pwd" : "f497e180c9dc0655292fee5893c162f1" }
```

| 要点 | 说明 |
|---|---|
| **第三个参数 `true`** | **创建只读用户** |
| **`addUser` 也能改** | **用同一个用户名 + 新密码 / 新 readOnly 设置再调一次，就能改密码或读写状态** |
| ⚠️ **调用 `addUser` 需要该库的写权限** | 上例因为还没开安全所以能在任何库上建 |

**重启并加 `--auth` 后的行为**：

```javascript
> use test
> db.test.find();
error: { "$err" : "unauthorized for db [test] lock type: -1 " }
> db.auth("read_user", "ijkl");
1
> db.test.find();
{ "_id" : ObjectId("4bb007f53e8424663ea6848a"), "x" : 1 }
> db.test.insert({"x" : 2});
unauthorized
> db.auth("test_user", "efgh");
1
> db.test.insert({"x": 2});
> db.test.find();
{ "_id" : ObjectId("4bb007f53e8424663ea6848a"), "x" : 1 }
{ "_id" : ObjectId("4bb0088cbe17157d7b9cac07"), "x" : 2 }
> show dbs
assert: assert failed : listDatabases failed:{
    "assertion" : "unauthorized for db [admin] lock type: 1
",
    "errmsg" : "db assertion failure",
    "ok" : 0
}
> use admin
> db.auth("root", "abcd");
1
> show dbs
admin
local
test
```

> [!note] 三级权限对照
> **未认证 → 什么都做不了；`read_user`（只读）→ 能 `find` 不能 `insert`；`test_user`（非只读，但非 admin）→ 能读写但不能 `show dbs`；`admin` 用户 → 可对任何库操作，可 `show dbs`。**

##### Setting Up Authentication（p313，原书重复标题）

> [!warning] 原书 p311 与 p313 出现了两个同名小节标题 "Setting Up Authentication"（p313 的更像是"分片下的认证注意事项"）。此处按原文保留编号与标题。

- **认证开启后，客户端必须登录才能读写**。⚠️ **但有一个怪异之处：在 admin 数据库里创建用户之前，"本机"（local）客户端可以对数据库读写**。
  - **通常不是问题**（**建好 admin 用户再正常用认证即可**）。
  - ⚠️ **唯一的例外是 分片**：**开启 **分片** 时 admin 数据库保存在 config server 上，shard mongod 根本不知道它存在** → **在它们看来自己是"开了认证但没有 admin 用户"** → **因此 shard 会允许本机客户端免认证读写**。
  - **对策**：**如果担心有客户端跑在 shard 本机上直连 shard（而不是走 mongos），可以给各 shard 加 admin 用户** —— **直连每个 shard 的 primary 执行 `db.addUser("someUser", "theirPassword")`**。

> [!warning] 顺序很重要
> ⚠️ **不要在还不是集群 shard 的副本集上先创建 admin 用户** —— **若你先建了 admin 用户，再把 mongod 作为 shard 加入，`addShard` 会失败（因为集群已经有一个 admin 数据库了）。**
> **先让副本集成为 shard，再加这些"只给你自己用"的 admin 用户。**

##### How Authentication Works（p313-p314）

- **用户以文档形式存在对应库的 `system.users` 集合里**：`{"user" : username, "readOnly" : true, "pwd" : password hash}`，**密码哈希基于所选用户名和密码**。
- **删用户 = 删文档**：

```javascript
> db.auth("test_user", "efgh");
1
> db.system.users.remove({"user" : "test_user"});
> db.auth("test_user", "efgh");
0
```

- **认证是绑定到连接的** —— ⚠️ **若驱动用了连接池或故障转移到另一个节点，已认证的用户需要在新连接上重新认证**（**这应由驱动透明处理**）。

> [!note] 版本提示：本章的 `db.addUser()` + `readOnly` 是 **MongoDB 2.4 时代的 API**；现代版本用 `db.createUser()` + `roles`。复习时请按你实际使用的版本对应。

#### Creating and Deleting Indexes（p314-p316）

- ⚠️ **建索引是你能对数据库做的最耗资源的操作之一** —— **要精心排期。**
  **建索引需要 MongoDB 在集合的每个文档里找出该字段（或确认其缺失），然后把所有找到的值排序。**

##### Creating an Index on a Standalone Server（p314-p315）

```javascript
> db.foo.ensureIndex({"someField" : 1}, {"background" : true})
```

| 方式 | 特点 |
|---|---|
| **前台建索引** | **耗时更短，但整个过程锁库** —— **期间其他操作无法读写** |
| **后台建索引（`background: true`）** | **定期让出写锁，服务器能继续服务其它客户端**；**但耗时更长 —— 写密集的服务器上会显著更长** |

- **任何类型的索引都可以在后台建**。**单机上只能"挑业务低峰期在后台建"**。

##### Creating an Index on a Replica Set（p315-p316）

- **最简单：在 primary 上建，等它复制到 secondaries** —— **小集合影响很小**。
- ⚠️ **大集合上这么做会导致所有 secondary 同时开始建索引** → **突然全部不可用于客户端读，而且复制可能落后**。

**推荐做法（"隔离建索引"）**：

1. **关掉一个 secondary**；
2. **把它作为单机节点启动**（见第 6 章）；
3. **在那台机器上建索引**；
4. **把它加回 副本集**；
5. **对每个 secondary 重复以上步骤**。

> [!note] 剩下的 primary 怎么办？**两个选择**：
> ① **在 primary 上后台建索引**（**给 primary 加压**）；② **让 primary step down，然后按同样的 1-4 步给它建**（**涉及一次故障转移**）。**哪个更好取决于你能接受哪种代价。**
> **同样的"隔离-建索引"技巧也适用于配置了 `"buildIndexes" : false` 的成员**：**作为单机启动 → 建索引 → 加回集合。**
> **实在不能用轮换法，就安排在业务低峰（夜里、假期、周末）建。**

##### Creating an Index on a Sharded Cluster（p316）

1. **先关掉 balancer**；
2. **把每个 shard 当作独立的副本集，按上一节的步骤逐个建索引**；
3. **通过 mongos 跑一次 `ensureIndex`**；
4. **重新打开 balancer**。

- **这个流程只对"给已有 shard 加索引"是必需的** —— **新 shard 在从某个集合接收 chunk 时自然会获得索引**。

##### Removing Indexes（p316）

```javascript
> db.runCommand({"dropIndexes" : "foo", "index" : "alphabet"})
> db.runCommand({"dropIndexes" : "foo", "index" : "*"})
```

- ⚠️ **索引名即使是自动生成的，在不同驱动之间也略有差异** → **先查 `system.indexes` 确认名字**。
- **`"*"` 删掉除 `_id` 索引外的所有索引**；⚠️ **`_id` 索引只能通过 drop 整个集合去掉。**
- ⚠️ **`remove()` 清空文档不会影响索引** —— **插入新文档时它们会被重新填充。**

##### Beware of the OOM Killer（p316）

- **Linux 的 OOM killer 会杀掉占用大量内存的进程**。**由于 MongoDB 使用内存的方式，这通常不是问题，但建索引是唯一可能触发的场合**。
- **建索引时 mongod 突然消失 → 查 `/var/log/messages` 看是否有 OOM killer 的通知。**
- ✅ **预防：后台建索引，或加一些 swap 空间；有机器管理权限的话可以把 MongoDB 设为不可被杀。**

#### Preheating Data（p317-p319）

- **重启机器或上新服务器后，MongoDB 把正确的数据从磁盘读进内存要花一段时间**；**若你的性能约束要求数据在 RAM 里，直接上线让应用打它、边打边分页是灾难性的**。

> [!note] **重启 MongoDB 不会改变 RAM 里有什么** —— **RAM 由 OS 管理，OS 不会在需要空间之前把数据换出**。**所以 mongod 进程重启不应影响内存里的数据**（**但 mongod 在有机会向 OS 请求数据之前，会报告很低的 resident memory**）。

##### Moving Databases into RAM（p317）

```bash
$ for file in /data/db/brains.*
> do
> dd if=$file of=/dev/null
> done
```

- **把 `/data/db/brains.*` 换成 `/data/db/*` 可把整个数据目录（所有数据库）载入 RAM**（**前提是有足够空间**）。
- ⚠️ **若载入的数据超过你的内存，其中一部分会立刻被换出** → 这时改用下面更精细的方法。
- **这个技巧只在"整个数据库都能装进内存"时才有用。**

##### Moving Collections into RAM（p317-p318）

```javascript
> db.runCommand({"touch" : "logs", "data" : true, "index" : true})
```

- **可以只加载文档或只加载索引**；**`touch` 完成后再让应用访问 MongoDB**。
- **启动 mongod 时可以换个端口或用防火墙把应用挡在外面，预热完再放开**。

##### Custom-Preheating（p318-p319）

| 需求 | 做法 |
|---|---|
| **加载特定索引** | **用覆盖查询**：`db.users.find({}, {"_id" : 0, "friends" : 1, "date" : 1}).hint({"friends" : 1, "date" : 1}).explain()`。⚠️ **必须指定只返回索引字段，否则会把全部文档也加载进内存**；**对于无法覆盖的索引（如 multikey），这总会把索引和文档一起加载** |
| **加载最近更新的文档** | **在 date 字段上有索引时，查最近的日期即可**。⚠️ **date 上没索引的话这个查询会把整个集合加载进内存，那就别做了**；**没有 date 字段但主要关心最近插入，可以用 `_id`** |
| **加载最近创建的文档** | **ObjectId 的 `_id` 含时间戳** → **构造一个"小于最近一周所有 ObjectId"的 `_id` 再查** |
| **重放应用流量** | **diaglog**（见下） |

```javascript
> lastWeek = (new Date(year, month, day)).getTime()/1000
1348113600
> hexSecs = lastWeek.toString(16)
505a94c0
> minId = ObjectId(hexSecs+"0000000000000000")
ObjectId("505a94c00000000000000000")
> db.logs.find({"_id" : {"$gt" : minId}}).explain()
```

**diaglog（记录并重放流量）**：

```javascript
> db.adminCommand({"diagLogging" : 2})   // 2=只抓读；1=只抓写；3=都抓；0=关（默认）
> db.adminCommand({"diagLogging" : 0})
```

```bash
$ nc hostname 27017 < /data/db/diaglog* | hexdump -c
```

- ⚠️ **开 diaglog 有性能损耗，最好临时用它抓一段"代表性"流量**；**一般不要抓写**（**否则重放时会把额外的写应用到你的新成员上**）。
- ⚠️ **diaglog 会把它自己"开 diaglog"的那条命令也录进去** → **重放结束后要登录服务器把它关掉**（**并可能要删掉重放时生成的 diaglog 文件**）。

**并行预热（不受磁盘 IO 瓶颈限制时）**：

```javascript
> p1 = startParallelShell("db.find({}, {x:1}).hint({x:1}).explain()", port)
> p2 = startParallelShell("db.find({}, {y:1}).hint({y:1}).explain()", port)
> p3 = startParallelShell("db.find({}, {z:1}).hint({z:1}).explain()", port)
```

#### Compacting Data（p320-p321）

- **碎片化成因**：**大量删除或更新后，数据文件里有很多 MongoDB 无法复用的小空洞**。日志里会出现：

```
Fri Oct  7 06:15:03 [conn2] info DFM::findAll(): extent 0:3000 was empty,
    skipping ahead. ns:bar.foo
```

- **这条消息本身无害，但它意味着整个 extent 里没有任何文档** → **用 `compact` 去掉空 extent 并高效重排集合**：

```javascript
> db.runCommand({"compact" : "collName"})
> db.runCommand({"compact" : "collName", "paddingFactor" : 1.5})
```

> [!warning] compact 的几个关键点
> 1. ⚠️ **compaction 极其耗资源：不要在正在服务客户端的 mongod 上做** → **推荐流程同建索引：先在各 secondary 上 compact，再 step down primary 在它上面做最后一次**；
> 2. **在 secondary 上跑 compact 时它会进入 recovering 状态** —— **此时收到读请求会返回错误，且不能被当作同步源**；**compaction 结束后回到 secondary 状态**；
> 3. **compaction 会尽可能紧密地排布文档，相当于把 padding factor 当作 1**；**可以用 `paddingFactor` 参数（1 到 4）指定**，**但这不会永久改变 padding factor，只影响这一次重排**；
> 4. ⚠️ **compaction 不会减少集合占用的磁盘空间** —— **它只是把所有文档挪到集合"开头"，假设集合还会再长回去用掉这些空间**。**所以磁盘快满时 compact 只是短暂的喘息**。

**真的要回收磁盘空间 → 用 repair**：

```bash
$ mongod --dbpath /path/to/corrupt/data --repair
$ mongod --dbpath /path/to/corrupt/data \
>     --repair --repairpath /media/external-hd/data/db
```

- ⚠️ **repair 会做一份完整拷贝，因此需要与当前数据文件等量的空闲空间**（**可以挂一块盘并用 `--repairpath` 指定**）；
- ✅ **因为它写的是全新副本，你可以随时中断 repair 而不影响原始数据** —— **中途出问题可直接删掉临时文件**；
- **也可以在 shell 里对单个数据库跑 `db.repairDatabase()`**。

#### Moving Collections（p321-p322）

```javascript
> db.sourceColl.renameCollection("newName")
```

- ⚠️ **`renameCollection` 不能跨数据库移动集合，只能改名字**；**几乎瞬间完成，与集合大小无关**（**繁忙系统上可能要几秒，但可以在生产做且没有性能惩罚**）。
- **第二个可选参数**：**`newName` 已存在时怎么办** —— **`true` = 删掉它；`false`（默认）= 报错**。
- **要移到另一个数据库**：**只能 dump/restore，或手工拷文档（find 后遍历结果插到新库）**。
- **要移到另一个 mongod**：

```javascript
> db.runCommand({"cloneCollection" : "collName", "from" : "hostname:27017"})
```

  - ⚠️ **`cloneCollection` 不能在同一 mongod 内部移动集合，只能在服务器之间搬。**

#### Preallocating Data Files（p322）

```bash
#!/bin/bash
# Make sure db name was passed in
if test $# -lt 2 || test $# -gt 3
then
    echo "$0 <db> <number-of-files>"
fi
db=$1
num=$2
for i in {0..$num}
do
      echo "Preallocating $db.$i"
      head -c 2146435072 /dev/zero > $db.$i
done
```

```bash
$ # create test.0-test.100
$ preallocate test 100
$
$ # create local.0-local.4
$ preallocate local 4
```

- **特别适合 **oplog**（你知道它会是某个固定大小）以及任何你确定会达到一定规模的数据库**。
- ⚠️ **一旦启动数据库并首次访问这些数据文件，就不能再删除任何数据文件了** —— **比如你预分配了 `test.0` 到 `test.100`，后来发现只需要到 `test.20`，也不要删掉 `test.21`-`test.100`；MongoDB 已经知道它们的存在，它们消失会让它不高兴。**

### 第 19 章 Durability（p323-p329）

> [!tip] **Durability（持久性）= "一个已提交的操作会永久存活"的保证。**
> **MongoDB 的持久性设置高度可配，从"完全没有保证"到"完全持久"。本章覆盖：如何保证持久性 / 如何配置应用与服务器 / 关掉 **journal** 的后果 / MongoDB 不保证什么。**

> [!note] 关系型数据库通常用 durability 描述**事务**的持久性；**MongoDB 不支持事务，所以这里用法略有不同。**
> **假设磁盘和软件行为正常，MongoDB 能保证在崩溃和硬关机之后的数据完整性。**

#### What Journaling Does（p323-p324）

- **写操作时，MongoDB 会写一条 journal，记录该次写改动的确切磁盘位置和字节** → **服务器突然停止时，启动时可以用 journal 重放任何在关机前没来得及刷盘的写**。
- **数据文件每 60 秒刷一次盘（默认）** → **journal 只需容纳约 60 秒的写数据**。
- **journal 预分配几个空文件放在 `/data/db/journal`，名为 `_j.0`、`_j.1`……** **跑久了会看到 `_j.6217`、`_j.6218`、`_j.6219` 这样的当前文件，编号会一直增长。**
- **干净关机时 journal 文件会被删除**（干净关机后不再需要）。
- **崩溃（或 `kill -9`）后 mongod 启动时会重放 journal，吐出大量 checksumming 行** —— **这些行冗长且难懂，但恰恰说明一切正常**。**建议在开发环境里试一次 `kill -9`，这样生产真出事时你知道会看到什么。**

#### Planning Commit Batches（p324）

- **默认：MongoDB 每 100 ms 写一次 journal，或者积攒了几 MB 数据后写（哪个先到算哪个）** → **批量提交**，**默认情况下崩溃最多丢约 100 ms 的写**。

```javascript
> db.foo.insert({"x" : 1})
> db.runCommand({"getLastError" : 1, "j" : true})
> // The {"x" : 1} document is now safely on disk
```

- **`j: true` 让 `getLastError` 等上一次写被写进 journal**，**且 journaling 会把下一批写的等待时间从 100 ms 缩到 30 ms**。

> [!warning] `j: true` 的吞吐代价（一定要会算这个数）
> **如果每次写都用 `"j" : true`，你的写速度基本被限流到 33 写/秒**：
> **`(1 write / 30 ms) × (1000 ms / second) = 33.3 writes/second`**
> **实际刷盘通常没这么久，所以让 MongoDB 批量提交大多数写，性能会好很多；这个选项留给重要的写。**

> [!tip] **提交一次写会把它之前的所有写一起提交** —— **有 50 个重要写时，前 49 个用普通 `getLastError`，只在最后一个用 `j` 选项即可；若它成功，你就知道 50 个写都已安全落盘。**
> **写入连接很多时，可以让大量写并行发生来缓解 `j` 的速度惩罚 —— 吞吐能上去，尽管延迟很高。**

#### Setting Commit Intervals（p325）

```javascript
> db.adminCommand({"setParameter" : 1, "journalCommitInterval" : 10})
```

- **`journalCommitInterval` 可设在 2 ms 到 500 ms 之间**（也可用命令行选项 `--journalCommitInterval`）。
- ⚠️ **无论间隔设多少，调用 `getLastError` 加 `"j" : true` 会把时间缩短到设定值的 1/3。**
- ⚠️ **如果客户端写得比 journal 能刷的快，mongod 会阻塞写直到 journal 写完 —— 这是 mongod 唯一会限流写的时刻。**

#### Turning Off Journaling（p325-p327）

- **所有生产部署都推荐开 journaling**，但**若数据价值不值得这个速度惩罚，可以关**。
- ⚠️ **关掉 journaling 后 MongoDB 无法在崩溃后保证数据完整性** —— **崩溃后应假定数据已损坏，必须修复或替换。除非你不在乎数据库突然罢工，否则不要用崩溃后没开 journal 的数据。**

**崩溃后两条路**：

| 方案 | 做法 |
|---|---|
| ✅ **替换数据文件（最佳）** | **删掉数据目录里所有文件，换新的**：**从备份恢复 / 从一个已知干净的成员做快照 / 若是副本集成员就 initial sync**。**小数据量的副本集，resync 大概是最好的选择：停掉成员 → 删掉数据目录里所有东西 → 再启动** |
| ⚠️ **修复数据文件（无奈）** | **没有备份、没有副本、没有其它成员时**。**repair 其实是"损坏切除术"：它会移除损坏部分，但你可能剩不下多少干净数据** |

```bash
$ mongod --dbpath /path/to/corrupt/data --repair
$ mongod --dbpath /path/to/corrupt/data \
>     --repair --repairpath /media/external-hd/data/db
$ mongodump --repair
```

- **MongoDB 自带两个修复工具**：**mongod 内置的 repair** 和 **mongodump 里更硬核的 repair**。**mongodump 的可能找回更多数据，但耗时长（内置 repair 也不算快）**；**而且用 mongodump 的 repair 之后还得再 restore 才能起来。**
- ⚠️ **mongod 跑 repair 时不会监听 27017**，**通过看日志了解进度**；**80 GB 数据就需要 80 GB 空闲磁盘**；**可用 `--repairpath` 挂块"应急盘"**。
- ✅ **repair 被 kill 或出错（如磁盘满了）不会让你更糟** —— **它把输出写到新文件，直到最后才改原始文件**，**所以原始数据文件的状态不会比开始时更差**。

##### The mongod.lock File（p326）

- **数据目录里有个特殊文件 `mongod.lock`**（**开了 journaling 时它永远不该出现，只在关 journaling 时重要**）。
- **mongod 退出时会清空 `mongod.lock`，这样启动时就知道上次是干净关机**；**反之若锁文件没被清掉，mongod 就知道上次是非正常退出**。
- **检测到上次非正常退出时，mongod 不允许你再启动，好让你知道必须弄一份干净的数据副本。**

> [!warning] **请不要靠删除锁文件绕过这个检查。**
> **习惯性地在启动时删锁文件 = 你不知道也不在乎数据是否损坏。除非你真的不在乎，否则尊重这个锁文件：它拦住 mongod 启动时，去修数据，而不是删 `mongod.lock`。**

##### Sneaky Unclean Shutdowns（p326）

- **你可能根本没注意到发生了硬崩溃**：**为了例行维护重启机器时，init 脚本应先关掉 mongod；但 init 系统一般先温和关闭，几秒后还没关掉就硬杀。**
- ⚠️ **繁忙系统上 MongoDB 很容易要花 30 秒才能关掉，而很少有 init 脚本会等这么久** → **你的硬关机可能比你以为的多得多。**

#### What MongoDB Does Not Guarantee（p327）

- **硬件问题或文件系统 bug 时 MongoDB 无法保证持久性** —— **尤其硬盘损坏时，MongoDB 什么都做不了**。
- **不同硬件/软件的持久性保证不同**：**某些廉价或老旧硬盘在"写被排队待写"时就报告写成功，而不是真正写完时**。**MongoDB 防不住这个层面的谎报。**
- ✅ **基本上，MongoDB 只和底层系统一样安全 → 用复制来防系统问题：一台机器挂了，希望另一台还在正常工作。**

#### Checking for Corruption（p327-p329）

```javascript
> db.foo.validate()
{
    "ns" : "test.foo",
    "firstExtent" : "0:2000 ns:test.foo",
    "lastExtent" : "1:3eae000 ns:test.foo",
    "extentCount" : 11,
    "datasize" : 75960008,
    "nrecords" : 1000000,
    "lastExtentSize" : 37625856,
    "padding" : 1,
    "firstExtentDetails" : {
        "loc" : "0:2000",
        "xnext" : "0:f000",
        "xprev" : "null",
        "nsdiag" : "test.foo",
        "size" : 8192,
        "firstRecord" : "0:20b0",
        "lastRecord" : "0:3fa0"
    },
    "deletedCount" : 9,
    "deletedSize" : 31974824,
    "nIndexes" : 2,
    "keysPerIndex" : { "test.foo.$_id_" : 1000000, "test.foo.$str_1" : 1000000 },
    "valid" : true,
    "errors" : [ ],
    "warning" : "Some checks omitted for speed. use {full:true}
        option to do more thorough scan.",
    "ok" : 1
}
```

| 字段 | 含义 |
|---|---|
| ⭐ **`valid`** | **主要就看这个，希望是 `true`**；**不是的话 validate 会给出它发现的损坏细节** |
| **`firstExtent` / `lastExtent`** | **第一个 / 最后一个 extent 的磁盘偏移**（上例：第一个在 `test.0` 的 `0x2000` 字节处；最后一个在 `test.1` 的 `0x3eae000`） |
| **`extentCount`** | extent 数量 |
| **`lastExtentSize`** | **最近分配的 extent 大小（字节）**；**extent 随集合扩张变大，最大长到 2 GB** |
| **`firstExtentDetails`** | **第一个 extent 的子对象**：**指向前后 extent 的指针（`xnext` / `xprev`）、extent 大小（注意它比最后一个 extent 小得多 —— 第一个 extent 一般都很小）、以及指向该 extent 内第一条和最后一条 record 的指针**（**record 才是真正持有文档的结构**） |
| **`deletedCount`** | **该集合生命周期内被删除的文档数** |
| **`deletedSize`** | **该集合的 free list 大小** —— **不只是被删的文档，还包括所有已预分配的空间** |

> [!warning] validate 只能对集合跑，不能对索引跑
> **所以一般无法判断某个索引是否损坏，除非你"走"一遍它**：**用 `hint()` 强制走目标索引，查集合里的每个文档，再遍历所有结果。**
> **如果看到 `invalid BSONObj` 的 assertion，通常是损坏。最糟的错误是提到 `pdfile` 的那些** —— **`pdfile` 基本是 MongoDB 数据存储的核心，源自 pdfile 的 assertion 几乎可以断定你的数据文件损坏了。**

**日志里的损坏长这样**：

```
Tue Dec 20 01:12:09 [initandlisten] Assertion: 10334:
    Invalid BSONObj size: 285213831 (0x87040011)
    first element: _id: ObjectId('4e5efa454b4ae20fa6000013')
```

```javascript
> db.remove({_id: ObjectId('4e5efa454b4ae20fa6000013')})
```

- **若 first element 是乱码 → 基本没救；若 first element 可读（如上例的 ObjectId），可以尝试删掉这个损坏的文档**（**把 `_id` 换成你日志里 assertion 里的那个**）。⚠️ **若损坏不局限于该文档，这招可能不灵，你还是得 repair。**

#### Durability with Replication（p329）

- **由于第 10 章讨论的多数派问题，写副本集的操作在被写入多数派之前可能被回滚**。**把它和上面的 journaling 选项组合起来**：

```javascript
> db.runCommand({"getLastError" : 1, "j" : true, "w" : "majority"})
```

> [!warning] 截至本书写作时，这条命令只保证：**写已被持久地写到 primary，并已被写到 secondaries（不保证持久）**。
> **理论上，在"写完成"到"被 journal"之间的 100 ms 内，多数派服务器可能同时崩溃，此时该写会在当前 primary 上被回滚。这是边缘情况但显然不理想；修复并不简单，当时有几个未解决的 bug 在跟踪这个行为。**

---

## Part VI Server Administration（服务器管理，p331-p391）

> [!tip] 本部分定位：从"应用视角"转向"服务器视角" —— **启停与配置、监控、备份恢复、部署与运维实操。**

### 第 20 章 Starting and Stopping MongoDB（p333-p356）

> [!tip] 第 2 章讲过启动基础，本章深入**生产环境下哪些选项重要**：**常用选项、启动与关闭 MongoDB、安全相关选项、日志注意事项。**

#### Starting from the Command Line（p333-p334）

**MongoDB 服务器用 `mongod` 可执行文件启动**；**`mongod --help` 可查看所有可配启动选项**。几个广泛使用且重要的：

| 选项 | 说明 |
|---|---|
| **`--dbpath`** | **指定用作数据目录的其他目录；默认 `/data/db/`（Windows 上是 MongoDB 二进制所在卷的 `\data\db\`）**。**一台机器上的每个 mongod 进程都需要自己的数据目录** —— **跑三个实例就需要三个独立目录**。**mongod 启动时会在数据目录创建 `mongod.lock` 文件，阻止其他 mongod 进程使用该目录**；**若试图用同一目录再启一个，会报 `"Unable to acquire lock for lockfilepath: /data/db/mongod.lock."`** |
| **`--port`** | **指定监听端口；默认 27017**（**除了其他 mongod，不太可能被别的进程占用**）。**单机跑多个 mongod 必须各指定不同端口**；**端口已占用会报 `"Address already in use for socket: 0.0.0.0:27017"`** |
| **`--fork`** | **fork 服务器进程，把 MongoDB 当守护进程跑** |
| **`--logpath`** | **把所有输出发到指定文件而不是命令行**。**文件不存在则创建（前提是你对该目录有写权限）**；⚠️ **文件已存在则覆盖，抹掉旧日志** → **想保留旧日志请配合 `--logappend`（强烈推荐）** |
| **`--directoryperdb`** | **让每个数据库放在自己的目录里** → **可以把不同数据库挂到不同磁盘**：**常见用途是把 `local` 数据库（复制）放到独立磁盘、原盘满了把某个库挪走、把负载高的库放快盘、低的放慢盘**。**总之给了你日后腾挪的灵活性** |
| **`--config`** | **用配置文件提供命令行未指定的其他选项** —— **通常用来确保重启之间选项一致**（详见 p336 "File-Based Configuration"） |

```bash
$ ./mongod --port 5586 --fork --logpath mongodb.log --logappend
forked process: 45082
all output going to: mongodb.log
```

> [!warning] `--fork` 的两个坑
> 1. ⚠️ **首次启动 mongod（空数据目录）时，文件系统分配数据库文件可能要几分钟**；**父进程在预分配完成、mongod 准备好接受连接之前不会从 fork 返回** → **`fork` 看起来像卡住了**。可以 **`tail` 日志**看它在干什么。
> 2. ⚠️ **指定了 `--fork` 就必须用 `--logpath`。**
> 3. **mongod 也可能先预分配 journal 文件才认为自己"已启动"，此时 `fork` 同样不会返回到命令提示符。**

**首次安装启动时一定要看日志**（**尤其是用 init 脚本启动时容易忽略**），**日志里常含能预防后续错误的重要警告**；**启动横幅里没有警告就说明一切就绪**（**启动警告也会在 shell 启动时出现**）。

> [!note] MongoDB 会警告的典型问题
> **① 你跑在 32 位机器上（MongoDB 不是为它设计的）；② 你开了 NUMA（会让应用慢到爬）；③ 你的系统不允许足够多的打开文件描述符（MongoDB 要用很多 fd）。**
> **重启数据库时这段前言不会变**，**所以一旦你知道它说什么，就可以用 init 脚本跑并忽略日志**；**但每次安装、升级、崩溃恢复后都建议再看一次。**

```javascript
> db.startup_log.findOne()
{
    "_id" : "spock-1360621972547",
    "hostname" : "spock",
    "startTime" : ISODate("2013-02-11T22:32:52Z"),
    "startTimeLocal" : "Mon Feb 11 17:32:52.547",
    "cmdLine" : { },
    "pid" : 28243,
    "buildinfo" : {
        "version" : "2.4.0-rc1-pre-",
        "versionArray" : [ 2, 4, 0, -9 ],
        "javascriptEngine" : "V8",
        "bits" : 64,
        "debug" : false,
        "maxBsonObjectSize" : 16777216
    }
}
```

- **启动时 MongoDB 会往 `local.startup_log` 写一条文档，描述 MongoDB 版本、底层系统和所用 flags** → **这个集合对追踪升级和行为变化很有用。**

#### File-Based Configuration（p336）

```bash
$ mongod --config ~/.mongodb.conf     # -f 或 --config
```

```ini
# Start MongoDB as a daemon on port 5586
port = 5586
fork = true # daemonize it!
logpath = /var/log/mongodb.log
logappend = true
```

- **配置文件支持的选项与命令行完全相同**，三个语法要点：
  1. **一行里 `#` 之后的内容被当作注释忽略**；
  2. **语法是 `option = value`，option 区分大小写**；
  3. **像 `--fork` 这样的命令行开关，用值 `true`**。

#### Stopping MongoDB（p336-p337）

```javascript
> use admin
switched to db admin
> db.shutdownServer()
server should be down...
```

- **最干净的关机方式是 `{"shutdown" : 1}` 命令**（**它是 admin 命令，必须在 admin 数据库上跑**；**shell 有 `db.shutdownServer()` 这个 helper**）。
- ⚠️ **在 primary 上跑 shutdown 时，它会先让 primary step down，并等一个 secondary 追上后才关机** —— **这样把回滚的可能性降到最低**；**但这个关机不保证成功**：

```javascript
> db.shutdownServer()
{
    "closest" : NumberLong(1349465327),
    "difference" : NumberLong(20),
    "errmsg" : "no secondaries within 10 seconds of my optime",
    "ok" : 0
}
```

**强制关机**：

```javascript
> db.adminCommand({"shutdown" : 1, "force" : true})
```

| 等价方式 | 说明 |
|---|---|
| **`{"shutdown":1,"force":true}`** | 等价于发送 SIGINT 或 SIGTERM |
| **Ctrl-C** | mongod 作为终端前台进程运行时发 SIGINT |
| **`kill -2 10014`（SIGINT）/ `kill 10014`（SIGTERM）** | PID 为 10014 时 |

- ⚠️ **这三种方式都是"干净关机"，但可能有未复制的数据。**
- **收到 SIGINT/SIGTERM 后 mongod 会：等待正在运行的操作或文件预分配完成（可能要一会儿）→ 关闭所有打开的连接 → 把所有数据刷到磁盘 → 停机。**

#### Security（p337-p338）

> [!warning] **不要架设公网可访问的 MongoDB 服务器。对外应尽可能收紧访问；最好的办法是配防火墙，只允许 MongoDB 在内网地址上可达。**

| 选项 | 说明 |
|---|---|
| **`--bind_ip`** | **指定要监听的接口**。**一般应是一个内网 IP：应用服务器和集群其他成员能访问、外网不能访问**。**mongos 若与应用服务器同机，用 `localhost` 就行**；**config server 和 shard 必须能被其他机器寻址，所以要用非 localhost 地址** |
| **`--nohttpinterface`** | **默认情况下 MongoDB 会在"你的端口 +1000"上起一个微型 HTTP 服务器**。**它给的那点信息你在别处也能拿到，在一台你大概只用 SSH 访问的机器上基本没用，反而暴露了本不该外网可见的信息** → **除开发环境外都应关掉** |
| **`--nounixsocket`** | **不打算用文件系统 socket 连接就禁掉它**。**只有应用服务器跑在同一台机器上时才可能用文件系统 socket（必须本机）** |
| **`--noscripting`** | **完全禁止服务端 JavaScript 执行**。**已报告的 MongoDB 安全 issue 大多是 JavaScript 相关的，应用允许的话禁掉更安全** |

> [!warning] ⚠️ **`--noscripting` 下若干 shell helper 会报错**，**因为它们假设服务端 JS 可用** —— **最典型的就是 `sh.status()`。**
> **另外：不要启用 REST 接口。它默认关闭，允许在服务器上运行很多命令，不是给生产用的。**

**Data Encryption（p338）**：**截至本书写作时 MongoDB 没有内建的数据加密机制** → **需要加密就用文件系统加密，或手工加密某些字段**（**MongoDB 对加密值没有特殊查询能力**）。

**SSL Connections（p338）**：**默认连接不加密**；**有 SSL 支持，但因许可问题默认构建不含 SSL** → **可下载 subscriber build 或从源码编译开启**；**如何用某种语言建立 SSL 连接请查驱动文档**。

#### Logging（p338-p339）

- **默认 mongod 把日志发到 stdout**；**大多数 init 脚本用 `--logpath` 发到文件**。**一台机器上有多个 MongoDB 实例（如 mongod + mongos）时，确保它们的日志存在不同文件里。**
- ⚠️ **不要加 `--quiet`（它会抑制部分日志）**。**保持默认日志级别通常最合适**：**足够做基本调试（为什么慢、为什么起不来），又不会占太多空间。**

```javascript
> db.adminCommand({"setParameter" : 1, "logLevel" : 3})
```

- **日志级别可一直调到 5**（**届时 mongod 会打印它几乎每一个动作，包括每个被处理的请求的内容**）→ ⚠️ **会产生大量 IO，拖慢繁忙系统**；**要看到每个操作，开 profiling 是更好的选择**。⚠️ **记得把 log level 调回 0**。

```javascript
> // Only log queries that take longer than 500ms
> db.setProfilingLevel(1, 500)
{ "was" : 0, "slowms" : 100, "ok" : 1 }
> db.setProfilingLevel(0)
{ "was" : 1, "slowms" : 500, "ok" : 1 }
```

> [!tip] **第二行关掉了 profiling，但第一行给的毫秒值会继续作为所有数据库的日志阈值**。**也可以用 `--slowms` 重启 MongoDB 来设置。**
> **默认 MongoDB 记录运行超过 100 ms 的查询。**

**日志轮转**：

```bash
$ kill -USR1 <mongod pid>        # 只有用 --logpath 启动才行
```

```javascript
> db.adminCommand({"logRotate" : 1})
```

- **设一个 cron 每天或每周轮转日志**。⚠️ **没有用 `--logpath` 启动的 MongoDB 无法轮转日志。**

### 第 21 章 Monitoring MongoDB（p341-p356）

> [!tip] **部署之前一定要先设好某种监控**：**能追踪服务器在干什么，并在出问题时告警。**
> 本章覆盖：**如何追踪 MongoDB 的内存使用 / 如何追踪应用性能指标 / 如何诊断复制问题**。
> **示例用 MMS（Mongo Monitoring Service）的图表说明该看什么。不想用 MMS 也请用某种监控 —— 它能让你在问题造成后果之前就发现它。**

#### Monitoring Memory Usage（p341-p347）

- **访问内存快、访问磁盘慢**，**而内存贵、磁盘便宜** → **通常 MongoDB 会先于任何其他资源把内存用光**。

##### Introduction to Computer Memory（p341-p342）

- **请求一个还在磁盘上（尚未进内存）的数据页时，系统发生 page fault 并把该页从磁盘拷进内存**，之后访问就极快；**若你的程序不再常用该页且内存被别的页填满，它会被换出，重新只存在于磁盘上。**
- ✅ **MongoDB 越少从磁盘拷数据越好**；**如果它几乎能完全在内存里工作，访问数据会快得多** → **内存使用是最重要的统计之一。**

##### Tracking Memory Usage（p342）

| 内存类型 | 含义 |
|---|---|
| **resident memory（常驻）** | **MongoDB 在 RAM 里明确拥有的内存**。⭐ **唯一真正追踪"有多少数据在物理 RAM 里"的统计** |
| **mapped memory（映射）** | **MongoDB 持有地址的那些数据页的集合** —— **包括 MongoDB 曾经访问过的所有数据**，**通常约等于你的数据集大小**。⚠️ **它不是真实内存分配** |
| **virtual memory（虚拟）** | **MongoDB 为 **journal** 给每个映射页额外保留一个虚拟地址** → **总量约为 mapped 的两倍（或数据大小的两倍）**。⚠️ **不是内存里有两份数据，只是两个地址**。**关掉 journaling 时 mapped ≈ virtual** |

> [!warning] **mapped 和 virtual 都不是"真实"的内存分配，它们不告诉你用了多少 RAM，只是 MongoDB 持有的映射。**
> **理论上 MongoDB 可以映射 1 PB 而 RAM 里只有几 GB** → **mapped 或 virtual 超过 RAM 不用担心。**
> **MongoDB 给的是虚拟地址，不是页在 RAM 里的真实地址；内核可以换出该页，MongoDB 仍能凭地址访问 —— 内核再 page fault 把它拷回来。**

> [!info] 建议复习原书图表：第 342 页 - 图 21-1（virtual / mapped / resident memory）
> **从上到下三条线：virtual、mapped、resident。MongoDB 专用机上，resident 应略小于总内存（假设 working set 不小于内存）。**
> **若数据完全装得进内存，resident 应约等于你的数据大小。（我们说"数据在内存里"永远指"数据在 RAM 里"。）**
##### Tracking Page Faults（p343-p344）

- **数据集增长时 virtual 和 mapped 随之增长；resident 会涨到可用 RAM 大小然后稳住。**
- **`page faults` 数 = MongoDB 要找的数据不在 RAM 里的次数**。

> [!info] 建议复习原书图表：第 343 页 - 图 21-2 / 21-3（page faults over time）
> **图 21-2 每分钟 page fault 数百次，图 21-3 每分钟只有几次。**
> **但单看这个数字没什么用**：**若图 21-2 的磁盘扛得住这么多 fault、应用也扛得住磁盘寻道的延迟，那 fault 多本身不是问题**；**反之若应用扛不住从磁盘读带来的延迟增加，你别无选择 —— 只能把全部数据放内存，或者用 SSD。**

> [!warning] 磁盘过载才是真正的红线
> **无论应用多能忍，一旦磁盘过载 page fault 就成了问题**。**磁盘能扛的负载不是线性的：一旦开始过载，每个操作都要排队越来越久，形成连锁反应**；**通常存在一个"性能开始快速劣化"的拐点** → **要远离磁盘的最大负载。**
> ✅ **做法：长期追踪 page fault 数。应用表现良好时的那个数量就是你的"系统能扛多少"的基线；之后 fault 开始爬升且性能劣化，你就有了可以告警的阈值。**

```javascript
> db.adminCommand({"serverStatus" : 1})["recordStats"]
{
    "accessesNotInMemory": 200632,
    "test": { "accessesNotInMemory": 1, "pageFaultExceptionsThrown": 0 },
    "pageFaultExceptionsThrown": 6633,
    "admin": { "accessesNotInMemory": 1247, "pageFaultExceptionsThrown": 1 },
    "bat": { "accessesNotInMemory": 199373, "pageFaultExceptionsThrown": 6632 },
    "config": { "accessesNotInMemory": 0, "pageFaultExceptionsThrown": 0 },
    "local": { "accessesNotInMemory": 2, "pageFaultExceptionsThrown": 0 }
}
```

- **`accessesNotInMemory` = 自启动以来 MongoDB 不得不去读盘的次数**（**按库分别统计**）。

##### Minimizing Btree Misses（p345）

- **访问不在内存里的索引条目效率特别低**，**因为它常常引发两次 page fault**：**一次把索引条目载入内存，再一次把文档载入内存**。
- **索引查找引发 page fault 就叫 btree miss**；**不需要读盘的索引访问叫 btree hit**。

> [!info] 建议复习原书图表：第 345 页 - 图 21-4（btree stats）
> **上例里 `bat` 库：`accessesNotInMemory` 199,373 / `pageFaultExceptionsThrown` 6,632 —— 几乎全部不在内存的访问都来自这一个库，是排查的明确方向。**

- **索引被用得如此频繁，一般都在内存里**；**但如果内存太少、索引太多、或访问模式异常（如大量全表扫描），btree miss 就会偏高** → **应该保持很低，看到很多就去查原因。**

##### IO Wait（p346）

- **page fault 与"CPU 空转等磁盘"的时间（IO wait）紧密相关**。**一定量的 IO wait 是正常的**（**MongoDB 有时必须读盘，它尽量不阻塞但还是无法完全避免**）。
- ⚠️ **重要的是 IO wait 不要持续上升、也不要接近 100%** —— **这说明磁盘正在过载**。

> [!info] 建议复习原书图表：第 346 页 - 图 21-5（IO wait hovering around 100%）
> **MMS 装了 munin 插件后可以追踪 CPU 信息。**

##### Tracking Background Flush Averages（p346-p347）

- **`background flush average` = MongoDB 把脏页写到磁盘要花多久**，**是一个很好的"煤矿里的金丝雀"指标** —— **它开始爬升，你就知道磁盘跟不上请求了。**
- **MongoDB 至少每分钟（默认）把发生过的所有写刷到磁盘**；**取决于操作系统，脏页很多时它可能刷得更频繁**。**可以用 `--syncdelay`（传秒数）配置间隔**：**同步更频繁 → 每次要同步的数据更少，但效率也可能更低。**

> [!warning] **常见误解：`syncdelay` 与数据持久性毫无关系。要保证持久性请用 journaling；`syncdelay` 只用来调优磁盘性能。**

- ✅ **一般希望 background flush average 小于 1 秒**。⚠️ **磁盘慢或系统忙时会爬升，最终可能超过 60 秒 —— 这意味着 MongoDB 会不停地在刷盘，给磁盘更大压力。**
  - **偶发尖刺是正常的；你不希望看到的是"趋向几十秒"的趋势。**

> [!info] 建议复习原书图表：第 347 页 - 图 21-6（background flush averages）
> **示例系统的盘很吃力：写前一分钟的数据总要 5 秒以上，还常有近 20 秒的尖刺** → **可以把 `syncdelay` 调小（比如 40 秒），看看每次少写点数据是否有帮助。**
> ⚠️ **MongoDB 只需刷脏数据，所以 background flush average 一般反映写负载** —— **写负载低时它可能显示不出磁盘在挣扎**。**所以一定要同时追踪 IO wait 和 page faults。**

#### Calculating the Working Set（p348-p350）

**从最快到最慢，一个应用可能处于五种状态**：

| # | 状态 | 说明 |
|---|---|---|
| 1 | **整个数据集在内存里** | **可遇不可求，往往太贵或不可行；对响应时间极敏感的应用可能必要** |
| 2 | **working set 在内存里** | ⭐ **最常见也最合理的选择** |
| 3 | **索引在内存里** | — |
| 4 | **索引的 working set 在内存里** | **一般需要 right-balanced 索引（见第 5 章）** |
| 5 | **没有任何有用的数据子集在内存里** | ⚠️ **尽量避免，会很慢** |

> [!note] **working set = 你的应用实际使用的数据和索引。**
> **它可能是全部，但通常是某个核心数据集（例如 users 集合 + 最近一个月的活动），覆盖 90% 的请求。**
> **若 working set 装得进 RAM，MongoDB 一般就很快：只有少数"不寻常"的请求才需要读盘。**

**怎么估算**：**追踪常见操作，算出你的应用在读写多少数据**。
- 例：**应用每周产生 2 GB 新数据，其中 800 MB 会被经常访问**；**用户一般只访问近一个月的数据，更老的几乎不用** → **working set ≈ 3.2 GB（800 MB/周 × 4 周），再加上索引的余量，就叫它 5 GB**。

> [!info] 建议复习原书图表：第 349 页 - 图 21-7 / 21-8
> 21-7：**按数据"年龄"绘制的访问量图**；21-8：**取一个让 90% 请求落在其内的截断点，该时间段内产生的数据（和索引）就是你的 working set。**
> **注意这里用的是"时间"维度，但你的应用可能有更合适的其它访问模式（时间只是最常见的一种）。**

```javascript
> db.adminCommand({"serverStatus" : 1, "workingSet" : 1})
{
    "workingSet" : {
        "note" : "thisIsAnEstimate",
        "pagesInMemory" : 18,
        "computationTimeMicros" : 3685,
        "overSeconds" : 2363
    }
}
```

- **`pagesInMemory` = MongoDB 认为当前在内存里的页数**（**它其实并不知道，但应该接近**）。⚠️ **若返回值等于你的 RAM 大小，这个指标就没用了；若更小，它大概就是你的 working set 大小。**
- ⚠️ **`workingSet` 字段默认不包含在 `serverStatus` 输出里，要显式传 `"workingSet" : 1`。**

**两个对照例子**：

- **40 GB working set、500 GB 数据、50 GB RAM** → **working set 完全装得进 RAM**。预热之后它再也不用为 working set 读盘；**剩下 10 GB 给那 460 GB 不常访问的数据**（**几乎总要读盘**）。
- **同样 40 GB working set，但只有 35 GB RAM** → **working set 会占掉大部分 RAM**；**它因被访问更频繁而有更高概率留在 RAM 里，但不常访问的数据迟早要被换入，把 working set（或其它不常访问数据）挤出去** → **磁盘与内存之间持续来回抖动，访问 working set 的性能变得不可预测。**

#### Tracking Performance（p350-p352）

- **MongoDB 的 CPU 一般是 IO bound（IO wait 高，其它指标可忽略）**。
- ⚠️ **但如果 user 或 system time 接近 100%（或 100% × CPU 核数），最常见的原因是你某个高频查询缺 索引**；**另一个可能是你在跑大量 [[MapReduce]] 或其它服务端 JavaScript**。
- ✅ **追踪 CPU（尤其在部署了新版应用之后）能确保所有查询行为正常。**

> [!info] 建议复习原书图表：第 351 页 - 图 21-9（CPU with minimal IO wait）
> **上例中 page fault 很少，IO wait 被其它 CPU 活动盖住了 —— 这是没问题的。只有"其它活动开始爬升"时，坏索引才可能是元凶。**

**排队（queuing）**：**一个请求在等待它做读或写所需的锁时，就被视为排队**。**最好是没有队列（基本空图），但繁忙系统里偶尔等一下锁也正常。**

> [!info] 建议复习原书图表：第 351 页 - 图 21-10（Read and write queues over time）
> ✅ **队列长度一般应保持很低。持续存在的大队列 = mongod 跟不上负载 → 应尽快给这台服务器减负。**

**Lock percentage（锁百分比）**：

> [!warning] 高锁百分比的恶性循环
> **锁百分比升高 → 操作平均要等更久的锁 → 一切都变慢 → 请求堆积 → 系统负载更高 → 锁百分比更高。**
> **最常见的原因之一仍然是缺 **索引**。**
> **锁百分比常随流量尖刺而尖刺；但如果它在长时间尺度上呈上升趋势，就是系统在承压、需要改变的信号** → **应对"长时间的锁百分比"告警（这样突发的流量尖峰不会误触发）**。
> **另一方面，也值得在锁百分比突然比正常值高出 25% 时告警** —— **这可能说明你的系统扛不住负载尖峰、需要扩容。**
> **除了全局锁百分比，MongoDB 还按数据库分别统计锁，能看出哪个库争用严重。**

> [!info] 建议复习原书图表：第 352 页 - 图 21-11（锁百分比逼近 100%，应当尽快处理）

#### Tracking Free Space（p352）

- **基础但重要：追踪磁盘空闲空间**，**这样你能预测当前盘还能撑多久并提前规划**。

**空间快满时的四个选项**：

1. **用了 **分片** → 再加一个 shard**；
2. **逐个（一次一个）停掉副本集成员，把数据拷到更大的盘，挂载后重启该成员，再处理下一个**；
3. **用更大的盘的成员替换副本集成员**：**移除一个旧成员 → 加一个新成员 → 让它追上集合 → 对每个成员重复**；
4. **若用了 `--directoryperdb` 且有个增长特别快的数据库 → 把它挪到自己的盘上，然后把该卷挂载为数据目录下的一个目录** —— **这样其余数据都不用动**。

- ⚠️ **无论选哪种，都要提前规划以减小对应用的影响**：**你需要时间做备份、逐个改成员、到处拷数据。**

#### Monitoring Replication（p353-p356）

- **要追踪的两个东西：replication lag 和 oplog 长度。**

**Lag 的定义**：**secondary 最后应用的 op 的时间，与 primary 最后应用的 op 的时间之差**。
- 例：**secondary 刚应用了 3:26:00 p.m. 的 op，primary 刚应用了 3:29:45 p.m. 的 op → lag = 3 分 45 秒**。
- ✅ **希望 lag 尽可能接近 0，一般是毫秒级**。

> [!info] 建议复习原书图表：第 353 页 - 图 21-12（no lag，理想状态：基本一直是 0）

**复制卡死（stuck）**：**lag 会以"每秒 +1 秒"的速度增长，图上是一条陡峭的斜线**（图 21-13）。**原因可能是网络问题，或某个集合缺 `_id` 索引（复制功能要求每个集合都有）**。

> [!info] 建议复习原书图表：第 354 页 - 图 21-13（复制卡死后刚开始恢复）
> **若某集合缺 `_id` 索引：把该服务器移出副本集 → 作为单机启动 → 建 `_id` 索引**（⚠️ **必须建成唯一索引**；**一旦创建，`_id` 索引就不能被删除或更改，除非 drop 整个集合**）。

> [!note] **primary 不会为了让 secondaries 追上而限流自己的写** —— **所以过载系统上 secondaries 落后很常见**（**尤其 MongoDB 倾向优先写而非读，primary 上的复制可能被饿死**）。
> **缓解：① 用写关注的 `w` 在一定程度上强制 primary 限流；② 把 secondary 承担的读请求挪到别的成员上，给它减负。**

**"幽灵 lag"（phantom lag）**：**极低负载系统上会看到突然的 lag 尖刺**（图 21-14），**那其实不是 lag，而是采样造成的假象** —— **mongod 每几分钟才处理一次写，而 lag 是按"primary 与 secondary 时间戳之差"来算的，恰好在 primary 写入之前采样 secondary 的时间戳，看起来就像落后了几分钟**。**提高写速率，这些尖刺就会消失。**

**Oplog 长度**（另一个必须追踪的指标）：

| 成员角色 | oplog 应有多长 |
|---|---|
| **可能成为 primary 的成员** | **应长于 1 天** |
| **可能是别人同步源的成员** | **应长于一次 initial sync 完成所需的时间** |

> [!info] 建议复习原书图表：第 355-356 页 - 图 21-15 / 21-16
> 21-15：**标准 oplog 长度图，示例为 1,111 小时（一个多月），非常好**；21-16：**oplog 较短 + 流量有峰谷时的形态（6-11 小时维护窗口），仍然健康但偏短，管理员有空时应加长。**
> ✅ **一般原则：oplog 应在你负担得起的磁盘空间内尽可能长** —— **按它的使用方式，它基本不占内存；长 oplog 往往就是"痛苦的运维"与"轻松的运维"之间的差别。**

### 第 22 章 Making Backups（p357-p363）

> [!warning] **备份只有在你确信能在紧急情况下恢复时才有用。**
> **无论你选哪种备份方式，都要反复练习"做备份"和"从备份恢复"，直到你对恢复流程驾轻就熟。**

#### Backing Up a Server（p357-p361）

- ⚠️ **无论用什么方法，做备份都会给系统造成压力（一般要把全部数据读进内存）** → **备份应该在副本集 secondary 上做（而不是 primary），单机则挑业务低峰。**

##### Filesystem Snapshot（p357-p358）

- **最简单的备份方式**，**两个前提**：**① 文件系统支持快照；② mongod 开了 journaling**。
- **满足前提后无需任何准备，随时可以拍快照。**
- **恢复**：**确保 mongod 没在跑 → 恢复快照 → 启动 mongod**。
  - **因为在活动系统上拍的快照，本质上等价于"mongod 在那一刻被 `kill -9`"** → **启动时 mongod 会重放 journal 文件，然后正常运行。**

##### Copying Data Files（p358-p359）

```javascript
> db.fsyncLock()
```

```bash
$ cp -R /data/db/* /mnt/external-drive/backup
```

```javascript
> db.fsyncUnlock()
```

- **`fsyncLock()` 锁库禁止后续写，并把所有脏数据刷到磁盘（fsync）**，**确保数据目录里的文件是最新的、一致的、且不再变化**。
- ⚠️ **命令执行后 mongod 会把所有进来的写排队，直到解锁才处理**；**它停止的是所有数据库的写（不只是你当前连的那个库）**。
- ⚠️ **必须把数据目录里的每一个文件和文件夹都拷到备份位置** —— **漏掉任何文件或目录都可能让备份不可用或损坏**。

> [!warning] 认证 + fsyncLock 的坑
> **如果开了认证，在调用 `fsyncLock()` 和 `fsyncUnlock()` 之间不要关闭 shell** —— **一旦断开，你可能无法重连，只能重启 mongod。**
> **好消息：`fsyncLock()` 的设置不会在重启之间保持，mongod 启动时永远是解锁状态。**

- **替代方案：干脆关掉 mongod → 拷文件 → 再启动**（**关机本身就刷盘并阻止新写**）。
- **恢复**：**确保 mongod 没在跑且目标数据目录为空 → 把备份文件拷进数据目录 → 启动 mongod**。

```bash
$ cp -R /mnt/external-drive/backup/* /data/db/
$ mongod -f mongod.conf
```

- **也可以只备份单个数据库**：**拷贝所有 `myDB.*` 文件（含 `.ns` 文件）**；**用了 `--directoryperdb` 就拷整个 `myDB` 目录**。
  - ⚠️ **零散恢复（piecemeal）必须从干净关机开始** —— **若你是崩溃/硬关机，不要试图只从备份恢复单个数据库，应替换整个目录并启动 mongod 让 journal 重放。**

> [!warning] **永远不要把 `fsyncLock` 和 `mongodump` 一起用** —— **取决于数据库当时在做什么，库被锁住时 mongodump 可能永久挂起。**

##### Using mongodump（p359-p361）

- **`mongodump` 排在最后是因为它有缺点：更慢（备份和恢复都慢），且在副本集上有一些问题**。**但它也有好处：很适合备份单个数据库、单个集合，甚至集合的子集。**

```bash
$ mongodump -p 31000              # 备份所有数据库，在当前目录生成 dump/
$ mongodump --dbpath /data/db     # 不需要有服务器在跑；⚠️ mongod 在跑时不要用
$ mongorestore -p 31000 --oplogReplay dump/
```

- **`dump` 目录按数据库和集合组织成文件夹和子文件夹**；**实际数据是 `.bson` 文件**（**就是集合里每个文档的 BSON 直接拼接**），**可用 MongoDB 自带的 `bsondump` 工具查看**。
- ⚠️ **mongodump 不是瞬时快照**：**备份期间系统可能还在接收写** —— **比如 mongodump 正在导出 B 时有人 drop 了 A，而 A 已经被导出了 → 你会得到一个"原服务器上从未存在过"的状态快照。**
  - ✅ **如果 mongod 用 `--replSet` 跑，可以加 `--oplog` 选项**：**它会记录 dump 期间服务器上的所有操作，恢复时可以重放 → 得到一致的 point-in-time 快照。**
  - **给 mongodump 传副本集连接串（如 `setName/seed1,seed2,seed3`）时，它会在有 secondary 的情况下自动选一个 secondary 来 dump。**
- ⚠️ **用了 `--oplog` dump，就必须用 `--oplogReplay` 恢复，才能得到那个 point-in-time 快照。**
- **要替换运行中服务器上的数据时，可以考虑 `--drop`（恢复前先 drop 集合）。**
- ⚠️ **`mongodump` 和 `mongorestore` 的行为随版本变化过** → **尽量用同一版本的两个工具**（`mongodump --version` / `mongorestore --version` 可查看版本）。

**用 mongodump/mongorestore 移动集合和数据库**：

```bash
$ mongorestore --db newDb --collection someOtherColl dump/oldDB/oldColl.bson
```

- **可以恢复到与来源完全不同的数据库和集合** —— **适合不同环境用不同库名（如 dev / prod）但集合名相同的场景。**

> [!warning] 唯一索引带来的管理麻烦
> **如果集合上有（`_id` 以外的）唯一索引，应该考虑改用别的备份方式** —— **唯一索引要求数据在拷贝期间不发生会违反唯一约束的变化**；**最安全的做法是选一种能"冻结"数据的方法（前两节的文件系统快照或数据文件拷贝）。**
> **如果非要用 mongodump/mongorestore，恢复时可能需要对数据进行预处理。**

#### Backing Up a Replica Set（p361）

- ✅ **一般应从 secondary 备份**：**不给 primary 加压，而且你可以锁住一个 secondary 而不影响应用（只要应用没往它发读请求）**。
- **前三种方法都能用于副本集成员，但推荐文件系统快照或数据文件拷贝**（**这两种可以直接用在 secondary 上，无需改动**）。
- ⚠️ **mongodump 在开了复制时没那么简单**：
  1. **必须用 `--oplog` 才能得到 point-in-time 快照，否则备份的状态与集群里任何人的状态都对不上**；
  2. **从 mongodump 备份恢复时，还必须自己创建一个 oplog，否则恢复出来的成员不知道自己同步到哪了。**

**恢复一个副本集成员的完整流程**：

1. **把目标成员作为单机服务器启动，数据目录为空**；
2. **跑 `mongorestore` 并带 `--oplogReplay`**；
3. **创建 oplog**：

```javascript
> use local
> db.createCollection("oplog.rs", {"capped" : true, "size" : 10000000})
```

4. **填充 oplog（把 dump 期间的 oplog 操作恢复进去）**：

```bash
$ mongorestore -d local -c oplog.rs dump/oplog.bson
```

5. **重启该服务器并作为副本集成员加入。**

> [!warning] ⚠️ 第 4 步用的是 **`dump/oplog.bson`**（**dump 期间发生的操作**），**而不是 `dump/local/oplog.rs.bson`**（**那才是 oplog 本身的 dump**）。别搞混。
> **oplog 大小以字节为单位指定（上例 10,000,000），尺寸建议见第 220 页 "Resizing the Oplog"。**

#### Backing Up a Sharded Cluster（p362-p363）

> [!warning] **活跃的分片集群无法被"完美"备份：你拿不到整个集群在某一时刻的状态快照。**
> **不过这个限制通常无关紧要 —— 集群越大，你越不可能需要把整个集群从备份恢复。**
> **所以分片集群的备份思路是"分块备份"：config servers 与各副本集分别备份。**
> ⚠️ **对这些操作（备份或恢复）之前必须先关掉 balancer** —— **chunk 到处飞的时候你不可能得到一致的快照。**

##### Backing Up and Restoring an Entire Cluster（p362）

- **集群很小或在开发环境时，你可能真想 dump/restore 整个集群**：**关掉 balancer → 通过 mongos 跑 `mongodump`** → **这会在跑 mongodump 的机器上生成所有 shard 的备份**；**恢复时把 mongorestore 连到 mongos 上跑**。
- **也可以关掉 balancer 后对每个 shard 和 config server 分别做文件系统/数据目录备份**，⚠️ **但你拿到的必然是略有时间差的副本**；**而且一旦你打开 balancer 并发生迁移，你从某个 shard 备份的一部分数据就已经不在那了**。

##### Backing Up and Restoring a Single Shard（p362-p363）

- **最常见的情况是只需恢复集群里的一个 shard**；**不太挑剔的话，用前面任一单服务器方法做的该 shard 备份恢复即可**。

> [!warning] 单 shard 恢复的坑
> **假设你周一做了备份，周四盘挂了要恢复 —— 但这几天里可能有新的 chunk 被迁到了这个 shard 上，而你周一的备份里并没有它们。**
> **你可以用 config server 的备份去推断这些"消失的 chunk"周一住在哪，但这比单纯恢复 shard 难得多。**
> **多数情况下，"恢复该 shard、丢掉那些 chunk 里的数据"是更可取的路。**
> **恢复时可以直接连到 shard 上（不必走 mongos）。**

##### Creating Incremental Backups with mongooplog（p363）

- **前面所有方法都必须全量拷贝数据，即使自上次备份以来只变了一点点**。⚠️ **这个技术比前面复杂得多，除非确实必要，否则优先用前面的方法。**
- **需要两台跑 mongod 的机器：A 是主机器（大概是个 secondary），B 是备份机器**：

1. **记下 A 的 oplog 里最新的 optime**（**存好，后面要用**）：

```javascript
> op = db.oplog.rs.find().sort({$natural: -1}).limit(1).next();
> start = op['ts']['t']/1000
```

2. **用前面任一方法做一次 point-in-time 备份，并把它恢复到 B 的数据目录**；
3. **周期性地把 A 上发生的操作追加到 B 的数据副本上** —— **MongoDB 发行版自带一个专用工具 `mongooplog`（读作 mon-goop-log），它把一个服务器的 **oplog** 数据拷贝并应用到另一个服务器的数据集上。在 B 上跑**：

```bash
$ mongooplog --from A --seconds 1234567
```

  - **`--seconds` 传"第 1 步算出的 start 到当前时间之间的秒数"，然后再多加一点**（**宁可把操作重放两次，也不要漏掉**）。

- ✅ **这让你的备份与数据保持相对同步** —— **有点像手工维护一个 secondary，所以你也可以干脆用一个 slave-delayed secondary 来代替。**

### 第 23 章 Deploying MongoDB（p365-p373，未完）

> [!tip] 本章给出**把服务器投入生产的建议**：**该买什么硬件、怎么搭；虚拟化环境的使用；重要的内核与磁盘 IO 设置；网络设置（谁需要连到谁）。**

#### Designing the System（p365-p373）

- **总目标：为数据安全 + 你能负担得起的最快访问而优化。**

##### Choosing a Storage Medium（p365-p366）

**按偏好顺序**：**① RAM → ② SSD → ③ 机械盘**。

> [!note] RAM vs 磁盘的差距（一定要记住这个类比）
> **读 RAM 约 100 纳秒；读盘约 10 毫秒。** 把它们放大到好理解的量级：
> **`100 nanoseconds × 10,000,000 = 1 second`**
> **`10 milliseconds × 10,000,000 = 1.16 days`**
> **即：如果访问 RAM 花 1 秒，访问磁盘要花一天多！**
> **所以我们要尽可能少地访问磁盘。**

- ⚠️ **快的机械盘并不能把磁盘访问时间削掉多少 → 别在上面花大钱，把钱花在内存或 SSD 上更划算。**
- **典型部署**：**相对小的 RAM（相对于总数据量）+ 大量的机械盘空间** → **关键是你的 working set 要小于 RAM，并且准备好在 working set 变大时横向扩展。**

##### An example from the wild（p366-p368）

**真实案例**：某用户在 8 月 8 日中午上线一个新 shard，此前部署全是机械盘；**新 shard 用 SSD，于是他同时跑着一个 SSD shard 和一个机械盘 shard**。

> [!info] 建议复习原书图表：第 366-368 页 - 图 23-1 ~ 23-6（SSD vs 机械盘）
> **图 23-1（机械盘查询量）：峰值接近 5,000 QPS，但一般只有几百 QPS。**
> **图 23-2（SSD 查询量）：稳定 5,000 QPS，峰值冲到 30,000 QPS！这个新 shard 几乎可以独自扛下整个集群的负载。**
> **图 23-3（机械盘 CPU）：主线是 IO wait** —— **CPU 至少有 10% 的时间在等磁盘 IO，经常飙到 50% 以上 → 工作负载本质上是被磁盘限流的（这正是他加 SSD 的原因）。**
> **图 23-4（SSD CPU）：IO wait 根本没出现在图上** —— **两条可见的线分别是 system time（高）和 user time（低）；限制因素变成了 CPU 能跑多快，且数值 >100% 说明用上了多核**（**对比图 23-3：因为磁盘 IO 的拖累，连一个核都没能跑满**）。
> **图 23-5（机械盘锁百分比）：10%-25%，有时飙到 100%。**
> **图 23-6（SSD 锁百分比）：MongoDB 基本全程无锁**（**开头那个凸起来自他在上线 SSD 前做的一次数据加载**）。

- ✅ **能用 SSD 就用**；**即使整个集群都用不起，也尽量多部署一些，然后用第 15 章的 forced hot spot 模式去利用它们。**
- ⚠️ **一般不能把一台 SSD 机器加进一个全是机械盘的已有副本集** —— **若 SSD 机器成为 primary 并承担它能力范围内的负载，其他成员根本来不及从它复制，会落后** → **引入 SSD 时，最好给集群加一个新 shard。**
- 💡 **SSD 适合常规数据访问模式，但机械盘其实很适合放 journal** —— **把 journal 放机械盘、数据放 SSD，既省 SSD 空间又不影响性能。**

##### Recommended RAID Configurations（p368-p369）

| 级别 | 说明 |
|---|---|
| **RAID0** | **条带化以提升性能**（**每个盘存一部分数据，类似 MongoDB 的 分片**）。**多盘并行写 → 提升写吞吐**。⚠️ **盘挂了数据就没了，没有副本**；**也可能导致读变慢**（**在 Amazon EBS 上尤其明显**），**因为某些卷比别的慢** |
| **RAID1** | **镜像以提升可靠性**（**阵列每个成员都写一份完全相同的数据**）。**性能低于 RAID0**（**一个成员盘慢会拖慢所有写**）；**但盘挂了你还有一份** |
| **RAID5** | **条带化 + 额外保存一份校验信息，能扛一块盘挂掉并对用户隐藏故障**。⚠️ **比上面任何一种都慢，因为每次写都要计算这个额外信息 —— 对 MongoDB 尤其昂贵，因为典型负载是大量小写** |
| **RAID10** | **RAID0 + RAID1 的组合**：**条带化提速 + 镜像保可靠** |

- ✅ **推荐 RAID10**：**比 RAID0 安全，又能抹平 RAID1 可能出现的性能问题**。
- **有人认为"副本集之上再加 RAID1 是过度设计"，于是选 RAID0** —— **这是个人偏好问题：你愿意用多少风险去换性能。**
- ⚠️ **不要用 RAID5：它非常非常慢。**

##### CPU（p370）

- **MongoDB 一般很省 CPU**（**图 23-3 / 23-4 里，10,000 QPS 只用了大约两个 CPU 的处理能力**）。
- ✅ **在"投资内存"和"投资 CPU"之间选，永远选内存。**
- **CPU 在"建索引"和"[[MapReduce]]"上用得多**，**但截至本书写作时加更多核对此两者都没有帮助**。
- **在"主频"和"核数"之间选，选主频** —— **MongoDB 更善于利用单处理器上的更多周期，而不是更多并行度。**

##### Choosing an Operating System（p370-p371）

- ✅ **64 位 Linux 是 MongoDB 跑得最好的系统**；**CentOS 和 RHEL 大概是最流行的选择，但任何发行版都应该可以（Ubuntu 和 Amazon Linux 也常见）**。**用最新的稳定版操作系统**，**因为老的、有 bug 的包或内核有时会引发问题。**
- **64 位 Windows 也支持得很好**；**其它 Unix（Solaris、各种 BSD）支持没那么好，用之前请谨慎**（**这些系统的构建历史上问题很多**）。
- 💡 **跨系统兼容性**：**MongoDB 在所有系统上用同样的 wire protocol，数据文件布局也完全相同** → **可以混合部署**（**如 mongos 跑 Windows、shard mongod 跑 Linux**），**数据文件也能在 Windows 与 Linux 之间互相拷贝而无兼容问题。**

> [!warning] 两条硬性限制
> 1. ⚠️ **不要把任何承载数据的服务器部署在 32 位系统上** —— **这会把你限制在约 2 GB 数据（因为 MongoDB 用 memory-mapped files）**。**arbiter 和 mongos 进程可以跑在 32 位机器上；其他任何类型的 MongoDB 服务器都不行。**
> 2. ⚠️ **MongoDB 只在小端（little-endian）架构上工作**。**大多数驱动大小端都支持（客户端可以跑在任一种上），但服务器必须跑在小端机器上。**

##### Swap Space（p371）

- **应该分配少量 swap，以防内存达到上限时内核把 MongoDB 杀掉**；**但 MongoDB 通常不会用到 swap。**
- **MongoDB 使用的大部分内存是"滑溜的"（slippery）**：**系统一要空间给它用，它就会被刷到磁盘并被别的内存替换** → **所以数据库数据永远不该被写进 swap（它会先被刷回磁盘）**。
- ⚠️ **偶尔 MongoDB 会在"需要排序的操作"（建索引、排序）上用到 swap**；**它尽量不为这类操作用太多内存，但同时跑很多个就可能迫使换页**。
- **如果你的应用能让 MongoDB 用上 swap，就该考虑重新设计应用或给那台服务器减负。**

##### Filesystem（p371）

- **Linux 上推荐数据卷用 ext4 或 XFS**（**能做文件系统快照对备份很方便，但那是偏好问题**）。
- ⚠️ **不推荐 ext3**：**它预分配数据文件很慢 —— MongoDB 要定期分配并填零 2 GB 的数据文件，在 ext3 上可能一次冻结好几分钟**。
- **Windows 上 NTFS 或 FAT 都可以。**

> [!warning] **不要用直接挂载的 NFS 给 MongoDB 做存储。**
> **某些客户端版本会在 flush 上撒谎、随机重新挂载并刷掉 page cache、且不支持独占文件锁。使用 NFS 可能导致 journal 损坏，无论如何都要避免。**

##### Virtualization（p372-p373）

- **虚拟化是获得廉价硬件、快速扩容的好办法**，**但也有缺点，尤其是网络和磁盘 IO 不可预测**。

**Turn Off Memory Overcommitting（p372）**：

- **`vm.overcommit_memory` 控制"进程向操作系统请求过多内存"时发生什么**；**内核可能把并不真正可用的内存承诺给进程（overcommitting）** —— **这与 MongoDB 不合。**

| 值 | 含义 |
|---|---|
| **`0`** | **内核猜测该 overcommit 多少** |
| **`1`** | **内存分配永远成功** |
| **`2`** | **不承诺超过 swap 空间 + overcommit ratio 的一部分的虚拟地址空间**（**复杂，但是最好的选项**） |

```bash
$ echo 2 > /proc/sys/vm/overcommit_memory
```

- **改这个设置不需要重启 MongoDB。**

**Mystery Memory（p372）**：**有时虚拟化层的内存供给处理不正确** —— **你可能有一台声称 100 GB RAM 的虚拟机，但实际只能用 60 GB**；**也有人本该有 20 GB 内存，结果能把整个 100 GB 数据集塞进 RAM！**
- **不走运的话基本没什么办法**：**readahead 设置得当但虚拟机就是不肯用满内存，那可能只能换虚拟机。**

**Handling Network Disk IO Issues（p373）**：

- **虚拟化最大的问题之一是你要和别的租户共享磁盘**，**这加剧了前面提到的磁盘慢问题 —— 大家都在抢磁盘 IO** → **虚拟盘性能极不可预测：邻居不忙时好好的，别人一开始猛打磁盘就突然慢到爬。**
- **另一个问题是这些存储往往并不物理连接在跑 MongoDB 的机器上** → **即使独占一块盘，磁盘 IO 也比本地盘慢；**还有**小概率但你 MongoDB 服务器会失去与数据的网络连接。**
- **Amazon EBS 是最广泛使用的网络块存储**：**优点：备份极容易（从 secondary 拍快照 → 把 EBS 盘挂到另一个实例 → 启动 mongod）；缺点：性能可能非常不稳定。**
- **选项**：
  1. **不在云上托管 MongoDB**（**最直白的性能保证方式**）；
  2. **买一个保证一定 IOPS 的实例**；
  3. **hack 方案**：**持续监控 MongoDB 正在用的卷，一旦它变慢就立刻杀掉该实例，换一块不同的数据卷起一个新实例。**
  - **要盯的两个统计**：**① IO utilization 出现尖刺（MMS 里的 "IO wait"）；② page fault 速率出现尖刺**（⚠️ **注意应用行为变化也会导致它**）。

- **另外两个要盯的统计**：**② 丢失的 TCP 包数量上升**（**Amazon 在这方面特别糟：性能一开始下降就到处丢 TCP 包**）；**③ MongoDB 的读写队列出现尖刺**（**MMS 上或 mongostat 的 `qr`/`qw` 列可见**）。
- ⚠️ **如果你的负载在一天或一周内有起伏，确保脚本考虑到这一点** —— **别因为某个周一早上格外忙就让 cron 把你的实例全杀了**。
- ⚠️ **这个 hack 依赖你有最近的备份或相对快就能同步完的数据集**（**每个实例 TB 级数据就别这么干了**）；**而且它只是"可能奏效"** —— **若新卷也在被猛打，它一样慢。**

##### Using Non-Networked Disks（p374）

- **本节用的是 Amazon 的词汇，但也可能适用于其他供应商。**
- **Ephemeral drive（临时盘）是真正接在跑你的 VM 的物理机上的磁盘**，**所以没有网络存储的那些问题**。**本地盘仍可能被同机上的其他用户打满，但用大机型时你可以比较有把握地认为没跟太多人共享磁盘**；**即使小机型，只要其他租户没在做大量 IOPS，临时盘往往也比网络盘性能好。**
- ⚠️ **缺点就在名字里：这些盘是"临时的"** —— **EC2 实例挂了，重启时不保证还落在同一台机器上，那你的数据就没了。**

> [!warning] 用临时盘的铁律
> **确保不在这些盘上存放任何重要的或没有副本的数据。**
> **尤其：不要把 journal 放在临时盘上、也不要把数据库放在网络存储上。**
> **一般来说，把临时盘当成"慢速缓存"而不是"快速磁盘"来用。**

#### Configuring System Settings（p374-p382）

##### Turning Off NUMA（p375-p377）

> [!info] 建议复习原书图表：第 374-376 页 - 图 23-7 / 23-8 / 23-9
> 23-7：**统一内存架构（UMA）—— 所有内存对每个 CPU 的访问代价相同**；23-8：**NUMA —— 某些内存挂在某个 CPU 上，该 CPU 访问它更快，访问别的 CPU 的内存则更贵**；23-9：**NUMA 系统中的内存使用样例 —— 一个处理器用满 100% 本地内存，其他处理器只用了一小部分。**

- **NUMA（non-uniform memory architecture）对很多应用都很好**（**处理器常跑不同程序、需要不同数据**），**但对数据库、尤其是 MongoDB 极糟** —— **MongoDB 用海量内存，需要能访问"属于"其他 CPU 的内存，而许多系统的默认 NUMA 设置让这很困难。**
- ⚠️ **后果**：**CPU1 需要一些还不在内存里的数据 → 它得用本地内存装这些"还没有家"的数据，但它本地内存已满 → 它必须换出本地内存里的一些数据，尽管 CPU2 挂着的内存还空着一大片！**
  → **MongoDB 可用的内存只有它应有的一小部分，跑得比预期慢得多。**
  - 💡 **MongoDB 压倒性地偏好"半高效地访问更多数据"，而不是"极高效地访问更少数据"。**

> [!tip] **关掉 NUMA 是那种你一定要确认自己按下的"变快"按钮之一。就像用 SSD 一样，禁用 NUMA 只会让一切都更好。**

**两种关法**：

```bash
# ① BIOS / grub：在 grub.cfg 的内核行加 numa=off
kernel /boot/vmlinuz-2.6.38-8-generic root=/dev/sda ro quiet numa=off

# ② BIOS 关不掉时，用 numactl 启动 mongod（并加进你的 init 脚本）
$ numactl --interleave=all mongod [options]
```

**还要关掉 `zone_reclaim_mode`**（**可以理解为"超级 NUMA"**）：

```bash
$ echo 0 > /proc/sys/vm/zone_reclaim_mode
```

- ⚠️ **若它开着，一个内存页被某 CPU 访问时就会被搬到该 CPU 的本地内存** → **若 threadA 在 CPU1、threadB 在 CPU2 且都在打同一个页，那个页会在每次访问时被来回拷贝 —— 非常非常慢。**
- **改 `zone_reclaim_mode` 不需要重启 mongod。**
- **MMS 上开了 NUMA 的主机显示为黄色**（图 23-10），**具体警告在 "Last Ping" 标签页里看**（图 23-11）。**NUMA 关掉后主机会变回蓝色。**

##### Setting a Sane Readahead（p377-p378）

- **Readahead 是操作系统的一种优化：读比实际请求更多的数据进内存** —— **对顺序负载很有用**（**加载视频前 20 MB，你大概马上就要接下来的几 MB**）。
- ⚠️ **但 MongoDB 不是典型负载，readahead 是 MongoDB 系统上的常见问题** —— **MongoDB 倾向于从磁盘的随机位置读很多小片数据** → **readahead 高时，内存会逐渐被"MongoDB 没请求的数据"填满，迫使 MongoDB 更频繁地读盘**。
  - 例：**你只想读 1 个扇区（512 字节），磁盘控制器可能实际被指示读 256 个扇区**；**若你在磁盘上相当随机地访问数据，这些预取的扇区全被浪费了**。**如果内存本来装着你的 working set，就会有 255 个扇区的 working set 被换出来给这些用不上的扇区腾地方。**（**256 扇区其实还算小的，有些系统默认几千个扇区。**）

> [!tip] 一个相当简单的判断方法
> **比较 MongoDB 的 resident set size 与系统总 RAM。**
> **假设 RAM 小于数据大小，MongoDB 的 resident set size 应该略低于总 RAM（如 50 GB RAM → MongoDB 至少用 46 GB）。若低很多，说明你的 readahead 大概太高了。**
> **原理：被"read ahead"进内存的数据 MongoDB 并没有请求过，所以不计入 MongoDB 的 resident memory。**

```bash
$ sudo blockdev --report
RO    RA   SSZ   BSZ   StartSec            Size   Device
rw   256   512  4096          0     80026361856   /dev/sda
rw   256   512  4096       2048     80025223168   /dev/sda1
...
$ sudo blockdev --setra 16 /dev/sdb3
```

- **RA 列以 512 字节扇区为单位** → **上例 RA=256 即 128 KB（512 × 256）**。

| 建议 | 说明 |
|---|---|
| ✅ **推荐 16 到 256 之间** | — |
| **大文档（>1 MB）** | **考虑更高的 readahead** |
| **小文档** | **用低的，比如 32** |
| ⚠️ **不要低于 16** | **即使文档极小也别低于 16，否则取索引会变低效（索引 bucket 是 8 KB）** |
| ⚠️ **用 RAID 时** | **RAID 控制器和各个卷都要设** |
| ⚠️ **必须重启 MongoDB 才生效** | **反直觉：你以为设的是磁盘属性，应该对所有运行中的程序生效；但进程在启动时会拷一份 readahead 值并一直用到终止** |

##### Disabling Hugepages（p378-p379）

- **Hugepages 会造成与高 readahead 类似的问题**。**除非满足两个条件，否则不要用**：
  1. **你的全部数据都装得进内存**；
  2. **你不打算让它增长到超出内存**。

- **原理**：**系统在磁盘与内存之间按页搬运数据，页一般几千字节（x86 默认 4096 字节）**；**内存很大时，跟踪这些（相对极小的）页可能比跟踪少量大粒度页更慢** → **hugepages 允许页最大到 256 MB（ia64 架构）**。
  - ⚠️ **但这意味着你把"磁盘某一整段"的兆字节级数据留在内存里**。**若数据装不进 RAM，从磁盘换入更大的块只会迅速填满内存、随后又得换出**；**而且刷盘更慢，因为磁盘一次要写兆字节级的脏数据而不是几千字节。**

> [!note] **hugepages 本来是为数据库开发的，所以资深 DBA 可能会觉得意外** —— **但 MongoDB 的顺序磁盘访问比关系型数据库少得多，它需要换入大量极小的内存片，用 hugepages 反而会导致更多磁盘 IO。**
> **Windows 上这叫 Large Pages（大页）—— 有些 Windows 版本默认开启，有些不默认，请检查并确保关闭。**（**MongoDB 需要换入大量极小的内存片。**）

##### Choosing a Disk Scheduling Algorithm（p379）

- **磁盘控制器按调度算法决定的顺序处理来自操作系统的请求**；**换个算法有时能提升磁盘性能，对另一些硬件和负载则没区别** → **最好的办法是在你自己的负载上试。**
- ✅ **deadline 和 CFQ（completely fair queueing）一般都还不错。**
- ✅ **三种情况用 noop 最好**：
  1. **虚拟化环境** —— **noop 基本是把操作尽快透传给底层磁盘控制器，让真正的控制器去做重排，这样最快**；
  2. **SSD** —— **SSD 没有机械盘那样的局部性问题**；
  3. **带缓存的 RAID 控制器** —— **缓存表现得像 SSD，会自己高效地传播写**。

```bash
# 在启动配置里设置 --elevator 选项来改变调度算法
```

- 💡 **为什么叫 elevator（电梯）**：**调度器就像电梯，从不同楼层（进程/时刻）接上人（IO 请求），再以一种"可论证地最优"的方式把他们送到要去的地方。**
- **通常所有算法都工作得不错，你可能看不出它们之间有多大差别。**

##### Don't Track Access Time（p380）

- **默认系统会跟踪文件最后被访问的时间**；**MongoDB 的数据文件访问极其频繁，禁用这个跟踪能换来性能提升。**

```bash
# Linux：在 /etc/fstab 里把 atime 改成 noatime
/dev/sda7          /data          ext4          rw,noatime          1  2
```

```bat
C:\> fsutil behavior set disablelastaccess 1
```

- ⚠️ **Linux 上必须重新挂载设备才生效；Windows 上必须重启才生效。**
- ⚠️ **`atime` 在老内核（如 ext3）上问题更大，新内核默认用 `relatime`（更新不那么激进）**；**另外注意设 `noatime` 会影响同分区上的其它程序（如 mutt 或备份工具）**；**Windows 上设置它可能影响 Remote Storage 服务**（**但你大概本来也不该用会自动把数据挪到其它盘的那种服务**）。

##### Modifying Limits（p380-p381）

**MongoDB 容易撞破的两个限制**，**一般都应设为 unlimited**：

| 限制 | 说明 |
|---|---|
| **进程可派生的线程数** | **MongoDB 每接受一个连接就派生一个线程处理该连接上的全部活动** → **3,000 个连接 = 3,000 个线程（外加几个非客户端任务的线程）** |
| **进程可打开的文件描述符数** | **每个进/出连接都用一个文件描述符** |

> [!warning] 连接数会 how 爆炸式增长（一定要会算）
> 例：**20 台应用服务器 × 每台允许派生 100 个子进程 × 每个子进程派生 10 个连 MongoDB 的线程 = 峰值 20 × 100 × 10 = 20,000 个连接。**
> **MongoDB 大概不会乐意派生数万个线程；一旦超出每进程的线程数，它就会直接开始拒绝新连接。**
> **同理，20,000 个连接 = 20,000 个打开文件句柄（顺带一提，这也是 MongoDB 允许的上限）。**

- ⚠️ **mongos 尤其会建大量到各 shard 的连接**：**客户端连 mongos 发请求时，mongos 会为完成该请求所需的"所有"shard 各开一条连接** → **100 个 shard 的集群里，一次查全量数据的请求就要开 100 条连接**。
  - **再叠加：一个配置宽松的 app server 对 mongos 建了 100 条连接 → 100 条入站连接 × 100 个 shard = 10,000 条到 shard 的连接！**（**这假设每条连接上都是非定向查询，那是糟糕的设计，所以是个偏极端的例子**）

**两条对策**：

1. ✅ **用 `maxConns` 给 mongos 配置一个入站连接上限** —— **这是强制客户端守规矩的好办法**；
2. ✅ **调高文件描述符上限** —— **默认值（一般 1024）实在太低**。**设为 unlimited，或者你心里没底就设 20,000**。**每个系统改法不同，但务必同时改 hard limit（内核强制，只有管理员能改）和 soft limit（用户可配）。**

- ⚠️ **连接数若停在 1024，MMS 会把主机显示成黄色，"Last Ping" 标签页会给出类似图 23-12 的 ulimit 警告。**
- ✅ **即使是非分片部署、且应用只用少量连接，也把 hard 和 soft limit 提到至少 4096** —— **既能让 MongoDB 停止警告，也留点余量。**

##### Configuring Your Network（p382）

- **本节讲"哪些服务器应该能连到哪些服务器"**。**出于网络安全（和常识）考虑，你可能想限制 MongoDB 服务器的连通性。**
  - ⚠️ **多服务器 MongoDB 部署应该能扛住网络分区或中断，但不建议把"分区"当作常规部署策略。**

**基本规则**：

- **单机**：**客户端必须能连 mongod**；
- **副本集**：**成员之间必须能互相连接**；**客户端必须能连所有非 hidden、非 arbiter 的成员**；**取决于网络配置，成员也可能尝试连自己** → **应允许 mongod 连自己**；
- **分片（四个组件：mongos、shard、config server、客户端）**：
  1. **客户端必须能连 mongos**；
  2. **mongos 必须能连 shard 和 config server**；
  3. **shard 必须能连其它 shard 和 config server**。

**表 23-1 分片连通性矩阵**（行 = 发起方，列 = 目标方）：

| from ↓ / to → | mongos | Shard | Config server | Client |
|---|---|---|---|---|
| **mongos** | Not required | Not required | Not required | **Required** |
| **Shard** | **Required** | **Required** | Not required | Not recommended |
| **Config server** | **Required** | **Required** | Not required | Not recommended |
| **Client** | Not required | Not required | Not required | Not MongoDB-related |

| 取值 | 含义 |
|---|---|
| **Required** | **这两者之间的连通是分片按设计工作所必需的**。**因网络问题失去这些连接时 MongoDB 会尝试优雅降级，但你不该故意这么配** |
| **Not required** | **这两者在指定方向上从不通信，所以不需要连通** |
| **Not recommended** | **这两者从不通信，但由于用户错误它们"可能"通信**。例：**建议客户端只连 mongos 而不连 shard，以免无意中直接向 shard 发请求**；**同理客户端不应能直接访问 config server，以免误改配置数据** |

> [!note] 两个补充点
> **① mongos 和 shard 会跟 config server 通信，但 config server 不主动连接任何人，甚至彼此之间也不连。**
> **② shard 之间必须在迁移时通信：shard 直连另一个 shard 传输数据。**
> **组成 shard 的副本集成员也应该能连到自己。**

#### System Housekeeping（p383-p384）

##### Synchronizing Clocks（p383）

- ✅ **一般来说，最安全的做法是让各系统时钟彼此相差不超过 1 秒。**
- **副本集能应付几乎任意的时钟偏移**；**分片能应付一些偏移（超过几分钟就开始在日志里出现警告），但最好尽量减小偏移。** **时钟同步也让"从日志推断发生了什么"更容易。**
- **Windows 用 `w32tm` 工具，Linux 用 `ntp` 守护进程。**

##### The OOM Killer（p383-p384）

- **极偶尔 MongoDB 会分配到足以被 OOM killer 盯上的内存** —— **尤其容易发生在建索引时**（**那是 MongoDB 的常驻内存唯一会给系统压力的时刻之一**）。

```bash
kernel: Killed process 2771 (mongod)
kernel: init invoked oom-killer: gfp_mask=0x201d2, order=0, oomkilladj=0
```

- **若 MongoDB 进程突然死亡且日志里没有任何错误或退出信息 → 查 `/var/log/messages`（或你的内核日志所在处）看是否有终止 mongod 的消息。**
- ✅ **如果当时开着 journaling，直接重启 mongod 即可；如果没开，从备份恢复或从副本重新同步数据。**
- ✅ **OOM killer 在"没有 swap 且内存开始吃紧"时特别敏感 → 配一点适量 swap 是防止它发疯的好办法**（**MongoDB 永远不该用到它，但它能让 OOM killer 开心**）。
- **OOM killer 杀掉 mongos 的话，直接重启即可。**

##### Turn Off Periodic Tasks（p384）

- **检查有没有会周期性活过来抢资源的 cron job 或守护进程**。**我们见过的一个罪魁祸首是包管理器的自动更新** —— **这些程序会活过来、吃掉大量 RAM 和 CPU、然后消失**。**这不是你想在生产服务器上跑的东西。**

---

## 附录 A Installing MongoDB（p385-p388）

- **MongoDB 二进制可用于 Linux、Mac OS X、Windows 和 Solaris** → **大多数平台上就是从 http://www.mongodb.org/downloads 下载归档、解压、跑二进制。**
- **MongoDB 服务器需要一个能写数据库文件的目录和一个能监听连接的端口。**

### Choosing a Version（p385-p386）

> [!note] **版本号规则非常简单：偶数点版本是稳定版，奇数点版本是开发版。**
> **凡是 `2.4` 开头的都是稳定版（2.4.0、2.4.1、2.4.15）；`2.5` 开头的都是开发版（2.5.0、2.5.2、2.5.10）。**

**以 2.4 / 2.5 为例的版本时间线（8 步）**：

1. **发布 MongoDB 2.4.0 —— 一个 major release，会有很长的 changelog**；
2. **开发者开始做 2.6（下一个 stable major）的 milestone 后发布 2.5.0 —— 新的开发分支，与 2.4.0 相当相似，但大概多了一两个特性，也许还有些 bug**；
3. **继续加特性 → 发布 2.5.1、2.5.2……** ⚠️ **这些版本不该用于生产**；
4. **一些较小的 bug 修复会被 backport 到 2.4 分支 → 产生 2.4.1、2.4.2……** **开发者对 backport 很保守，稳定版几乎不加新特性，一般只移植 bug 修复**；
5. **2.6.0 的所有 major milestone 都达成后，2.5.7（或当时最新的开发版）会被转成 2.6.0-rc0**；
6. **对 2.6.0-rc0 大量测试后通常还剩几个小 bug → 修掉后发布 2.6.0-rc1**；
7. **重复第 6 步直到没有新 bug，然后 2.6.0-rc2（或当时最新的那个）被改名为 2.6.0**；
8. **回到第 1 步，所有版本号 +0.2。**

- **可以通过 MongoDB bug tracker 上的 core server roadmap 看某个生产版本离发布还有多远。**
- ⚠️ **生产环境应用稳定版；打算在生产用开发版，先到邮件列表或 IRC 上问一下开发者的意见。**
- **刚开始做项目时用开发版也许是更好的选择**（**等你部署到生产时，你用的那些特性大概已经有稳定版了 —— MongoDB 力图保持每六个月一个稳定版的规律周期**），**但要权衡"可能撞上服务器 bug"的风险（对新用户会挺打击）**。

### Windows Install（p386-p387）

1. **从下载页下载 Windows zip（按上一节建议选版本；Windows 有 32 位和 64 位两种发布，选你正在跑的那个）**；
2. **解压归档**；
3. **建一个 MongoDB 能写数据库文件的目录** —— **默认 MongoDB 会尝试用当前驱动器的 `\data\db`（如在 C: 上跑 mongod 就用 `C:\data\db`）**；**用别的目录就得在启动时指定**；
4. **打开 cmd.exe，导航到解压目录，运行**：

```bat
$ bin\mongod.exe
$ bin\mongod.exe --dbpath C:\Documents and Settings\Username\My Documents\db
```

**安装为服务**（**用完整路径、转义空格、加 `--install`**）：

```bat
$ C:\mongodb-windows-32bit-1.6.0\bin\mongod.exe
     --dbpath "\"C:\Documents and Settings\Username\My Documents\db\"" --install
```

- **之后可以从控制面板启停。**

### POSIX（Linux、Mac OS X、Solaris）Install（p387-p388）

```bash
$ mkdir -p /data/db
$ chown -R $USER:$USER /data/db
$ tar zxf mongodb-linux-i686-1.6.0.tar.gz
$ cd mongodb-linux-i686-1.6.0
$ bin/mongod
$ bin/mongod --dbpath ~/db
```

- **`mkdir -p` 会创建目录及其所有父目录**（**`/data` 不存在时会先建 `/data` 再建 `/data/db`**）；**`chown` 改属主让你的用户能写**；**也可以在 home 下建目录并在启动时指定，从而完全避开权限问题。**
- ⚠️ **Mac 上尤其挑剔：一定要选对 32 位 / 64 位构建，选错会拒绝启动并给出令人困惑的错误信息**（**点左上角苹果 → About This Mac 可查看**）。

**用包管理器安装**：**RedHat、Debian、Ubuntu 有官方包，其它很多系统有非官方包**；**用非官方版本请确保它装的是比较新的版本**。
- **OS X 上有 Homebrew 和 MacPorts 的非官方包**；⚠️ **MacPorts 版本要编译 Boost 库（MongoDB 的前置依赖），要花好几个小时 —— 开始下载后放着过夜吧。**
- ⚠️ **无论用哪个包管理器，最好在出问题之前就搞清楚它把 MongoDB 的日志文件放在哪了。**

> [!note] 原文笔误：p388 末尾写 "See section TODO for a summary of the most common options" —— **"TODO" 是未替换的编辑占位符**，实际应指第 20 章（p333-p336）的常用选项汇总。

---

## 附录 B MongoDB Internals（p389-p392）

> [!tip] **有效使用 MongoDB 并不需要理解它的内部机制**，**但对想做工具、想贡献代码、或只是想理解"引擎盖下发生了什么"的开发者会有意思。源码在 https://github.com/mongodb/mongo。**

### BSON（p389-p390）

- **MongoDB 里的 **文档** 是一个抽象概念 —— 具体表示随驱动/语言而变**。因为文档在 MongoDB 中被广泛用于通信，所以**需要一种被所有驱动、工具和进程共享的表示** → **Binary JSON，简称 BSON**（**没人知道那个 J 去哪了**）。
- **BSON 是一种轻量二进制格式，能把任何 MongoDB 文档表示成一串字节**；**数据库理解 BSON，且 BSON 就是文档保存到磁盘的格式。**
- **驱动拿到待插入/用作查询的文档时，会先把它编码成 BSON 再发给服务器**；**服务器返回给客户端的文档也是 BSON 串**，**由驱动解码回它的原生文档表示后再交给客户端。**

**BSON 的三个主要目标**：

| 目标 | 说明 |
|---|---|
| **Efficiency（高效表示）** | **不浪费太多额外空间**。**最坏情况下 BSON 比 JSON 略低效；最好情况下（如存二进制数据或大数值）则高效得多** |
| **Traversability（易遍历）** | **某些情况下 BSON 会牺牲空间效率换取更易遍历**。例：**字符串值用长度前缀，而不是靠终止符表示结尾** —— **这在 MongoDB 服务器需要内省文档时很有用** |
| **Performance（编解码快）** | **用 C 风格的类型表示，在大多数编程语言里都很快** |

- **完整的 BSON 规范见 http://www.bsonspec.org。**

### Wire Protocol（p390）

- **驱动通过一个轻量 TCP/IP wire protocol 访问 MongoDB 服务器**；**协议文档在 MongoDB wiki 上，基本上就是在 BSON 数据外面包一层薄壳**。
- 例：**一条 insert 消息 = 20 字节头部（**含"告诉服务器执行 insert"的代码和消息长度**）+ 要插入的集合名 + 一组待插入的 BSON 文档。**

### Data Files（p390）

- **MongoDB 数据目录（默认 `/data/db/`）里，每个数据库有各自的文件**：**一个 `.ns` 文件 + 若干数据文件，扩展名是单调递增的数字**。
  - 例：**`foo` 库存于 `foo.ns`、`foo.0`、`foo.1`、`foo.2`……**
- **一个数据库的数字数据文件每新增一个就翻倍，直到最大 2 GB** —— **这让小库不至于浪费太多磁盘空间，同时让大库在磁盘上保持大致连续的区域。**
- **MongoDB 还预分配数据文件以保证稳定的性能**（**可用 `--noprealloc` 关闭**）；**预分配在后台进行，每当一个数据文件被填满就触发** → **MongoDB 服务器总是试图为每个数据库保有一个额外的空数据文件，以避免在文件分配上阻塞。**

### Namespaces and Extents（p390-p391）

- **在数据文件内部，每个数据库被组织成若干 namespace，每个 namespace 存某个特定集合的数据**；**每个集合的文档有自己的 namespace，每个索引也有**；**namespace 的元数据存在数据库的 `.ns` 文件里。**
- **每个 namespace 的数据在磁盘上被分组为数据文件的若干区段，称为 extent。**

> [!info] 建议复习原书图表：第 390 页 - 图 B-1（Namespaces and extents）
> **示例中 `foo` 数据库有三个数据文件，第三个是预分配的空文件；前两个被切分成了属于若干不同 namespace 的 extent。**
> **几个要点：① 每个 namespace 可以有多个 extent，它们在磁盘上（不一定）连续；② 和数据库的数据文件一样，一个 namespace 的 extent 也随每次新分配而变大 —— 这是在"namespace 浪费的空间"与"让该 namespace 的数据在磁盘上大致连续"之间取平衡；③ 图里还有一个特殊的 `$freelist` namespace，它跟踪不再使用的 extent（如被 drop 的集合或索引留下的）—— namespace 分配新 extent 时会先去 freelist 里找尺寸合适的。**

### Memory-Mapped Storage Engine（p391-p392）

- **默认（也是本书写作时唯一支持的）存储引擎是 memory-mapped 引擎**；**服务器启动时把它的所有数据文件做内存映射，由操作系统负责刷盘和换页。**

> [!note] 这个存储引擎的几个重要性质
> 1. **MongoDB 管理内存的代码又小又干净，因为大部分工作被推给了操作系统**；
> 2. **MongoDB 服务器进程的虚拟大小往往非常大，会超过整个数据集的大小 —— 这没关系，操作系统会负责把常驻内存的数据量控制住**；
> 3. ⚠️ **32 位 MongoDB 服务器每个 mongod 总共只能有约 2 GB 数据** —— **因为所有数据都必须只用 32 位来寻址。**

> [!info] 原书说明：**自 p393 起为原书索引（Index），本笔记不再展开。**

---

## 复习检查清单

> [!question] 自测题（能答上来才算真的复习过）
> **A. 数据模型与 CRUD**
> 1. 一个 **ObjectId** 是几个字节？各段分别是什么？单进程单秒最多能生成多少个 `_id`？
> 2. `remove()` 和 `drop()` 在 100 万文档上的耗时差多少？为什么？
> 3. 整文档替换式 `update` 和修改器式 `update` 的区别？`$set` / `$inc` / `$push`+`$each`+`$slice` / `$addToSet` / `$pop` / `$pull` / 位置操作符 `$` / `$setOnInsert` 各自解决什么问题？
> 4. 什么是 padding factor？文档"搬家"是怎么发生的？`$inc` 10 万次和 `$push` 10 万次分别耗时多少？
> 5. 数组 + 范围查询为什么会"跨元素匹配"？怎么修（`$elemMatch` 或 `min()/max()`）？
> 6. 游标首批返回多少（两条上限规则）？为什么大 `skip` 要用"上一页最后一个值"？
>
> **B. 索引与查询**
> 7. `explain()` 里 `n` / `nscanned` / `nscannedObjects` / `scanAndOrder` / `indexOnly` / `nYields` / `indexBounds` 各说明什么？
> 8. 复合索引的"点查询 / 多值查询 / 多值+排序"三种形态怎么设计？`{sortKey:1, queryCriteria:1}` 模式是什么？
> 9. 为什么 `$ne` / `$not` / `$nin` / `$exists` 用不上索引（或者用得很差）？单查询单索引规则的例外是什么？
> 10. 查询优化器怎么挑索引（并行竞速、首个返回 100 条者胜、缓存、1000 次或 churn 重评）？30% 经验法则指什么？
> 11. unique 索引的 1024 字节索引项限制、缺失字段、`dropDups` 分别要注意什么？sparse 索引和关系型的 sparse 有什么不同？
>
> **C. 特殊类型与聚合**
> 12. capped collection 的三条硬限制是什么？tailable cursor 有什么坑？TTL 索引多久清扫一次？
> 13. **GridFS** 的两个集合、默认 chunkSize、md5 分别是什么？
> 14. 聚合管道里哪些阶段是 roadblock？16MB 结果与 20% 内存两条限制指什么？
> 15. [[MapReduce]] 的 reduce 必须满足什么约束？为什么？
>
> **D. 复制**
> 16. 多数派是怎么算的（表 9-1）？为什么两成员副本集不推荐？arbiter 最多几个、优先级如何？
> 17. initial sync 的七个步骤？什么情况下"掉出 oplog"导致无法继续？
> 18. 选举时 sanity check 是什么？否决票怎么记（10,000 / −9999 / −19999）？
> 19. 回滚的触发条件与 300MB / 30 分钟阈值？回滚下来的 `.bson` 怎么用？为什么不要改 votes？
> 20. `w:majority` + `wtimeout` 里 n 个 secondaries 要写几个？超时是不是意味着写失败了？
>
> **E. 分片**
> 21. 分片 vs 复制的根本区别？**mongos** 的"目录表"记的是什么？
> 22. `$minKey` / `$maxKey` 是什么？chunk 范围是左闭右开还是左开右闭？
> 23. 为什么不能用数组做片键？为什么复合片键的"后半段"无法定向？
> 24. targeted query 和 scatter-gather query 的区别？读分片集群的双层 `explain()` 怎么看？
> 25. config server 为什么是三个？挂一个会怎样（split storm）？为什么必须开 journaling？
> 26. 三种片键分布形态（升序 / 随机 / 位置）各自的利弊？哈希片键的三条限制？
> 27. 什么是 jumbo chunk？怎么识别、怎么手工分散、怎么预防？
> 28. 移除一个 shard 的完整流程？一旦开始 draining 能中止吗？
>
> **F. 持久性与运维**
> 29. `j:true` 为什么会把写限流到 33 次/秒？50 个重要写该怎么处理？
> 30. 为什么"不要删 `mongod.lock`"？`--fork` 看起来卡住是什么原因？
> 31. resident / mapped / virtual 三种内存分别是什么？哪个超过 RAM 不用担心？
> 32. working set 的五种状态是什么？怎么估算它的大小？
> 33. 备份三种方式的取舍？为什么 `fsyncLock` 不能和 `mongodump` 一起用？副本集成员从 mongodump 恢复时为什么要手工建 oplog？
> 34. 为什么推荐 RAID10、禁用 RAID5？为什么"投资内存"永远优先于"投资 CPU"？
> 35. 部署前必做的系统设置有哪些（NUMA / zone_reclaim_mode / readahead / hugepages / noatime / ulimit / 时钟 / swap）？各自的原理是什么？

> [!tip] 复习顺序建议
> **先啃"片键选择"（第 15 章）和"索引"（第 5 章）** —— 这两块决定了你的 MongoDB 用得顺不顺，也是面试和故障复盘最高频的考点。
> **其次"复制的选举与回滚"（第 9-10 章）与"持久性"（第 19 章）** —— 这是出事故时你唯一能靠的东西。
> **最后用第 23 章的部署清单对照自己的生产环境逐条检查。**

## 相关笔记

- [[MongoDB]] —— MongoDB 总览与知识地图
- [[MongoDB.md]] —— 同目录下已有的 MongoDB 主题笔记
- **文档** / **集合** —— 数据模型基础
- **索引** / **聚合框架** / [[MapReduce]] —— 查询与计算
- **副本集** / **oplog** / **选举** —— 高可用与复制
- **分片** / **mongos** / **chunk** —— 水平扩展
- **GridFS** / **ObjectId** —— 特殊存储与主键
- **WiredTiger** / **journal** —— 存储引擎与持久性（对照本书的 MMAPv1 时代背景）
- **PyMongo** —— 驱动层面
- 延伸主题：**数据库**、**NoSQL**、**备份与恢复**、**监控与告警**

> [!note] 本笔记状态
> **覆盖：前言 + 第 1-23 章 + 附录 A/B（语料第 0-16757 行）。原书 p393-p409 为索引（Index），p410 为 About the Author 与 Colophon，未展开。**
> **书中标出的原文笔误/不一致已在对应小节显式标注（p xvii、p20、p39-p40、p136、p181/p184、p265、p292、p313、p388）。**










