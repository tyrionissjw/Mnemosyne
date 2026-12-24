---
title: "Elasticsearch in Action, Second Edition"
source: "c9f28a00a9530bbb.txt"
author: "Madhusudhan Konda"
tags:
  - 大数据/搜索引擎
  - Elasticsearch
  - Elastic Stack
  - 检索与聚合分析
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成（附录 C 因语料截断仅到导语）
rating: 核心必复习
source_chars: 1091000
---

# Elasticsearch in Action, Second Edition

> [!abstract] 全书主线（一图流）
> 本书按「**认识搜索引擎 → 上手存取 → 搞懂架构 → 定义 schema → 文档操作 → 索引机制 → 文本分析 → 搜索 → 词项级搜索 → 高级搜索 → 聚合 → 可视化 → 机器学习 → 时序 → 调优 → 运维**」的顺序推进，共 **16 章 + 4 个附录**。
> 三条贯穿全书的暗线：
> 1. **倒排索引**（inverted index）——搜索引擎的心脏，决定了「快」从哪来；
> 2. **分析器**（analyzer，字符过滤器 → 分词器 → 词元过滤器）——决定了「能不能搜到」；
> 3. **映射**（mapping）+ **分片**（shard）——决定了「搜得准不准」和「撑不撑得住规模」。
>
> 全书所有交互都在 **Kibana DevTools** 里用 **Query DSL** 完成，语料基于 **Elasticsearch 7.x（MEAP Version 7，2022）**。

> [!tip] 阅读/复习建议
> - 本书是 MEAP 早期版本（Version 7），部分章节标题里出现 `Chapter X` 占位符（如 p9「Chapter X Advanced Search」）——**这是原稿未完成，不是笔误**，笔记中遇到会显式标注。
> - 语料带 `<<<PAGE n>>>` 页码标记，笔记标题均已带上页码，方便回原书定位。
> - 语言版本：**Elasticsearch 7.x**。注意 7.x 已移除 mapping types（`<index>/<type>/<id>` → `<index>/_doc/<id>`）。

---

## 目录概览（Brief Contents，p4）

> [!warning] ⚠️ Brief Contents（p4）与语料实际内容**不一致**（如实标注）
> p4 的目录把第 10-16 章列为 Advanced search / Aggregations / Kibana visualisations / Machine learning / Time series analytics / Performance tuning / Administration 共 16 章，附录列为 A Installation、B Native clients、C Hosting、E Elasticsearch vs Solr。
> **但语料（PDF 共 569 页）实际只有 15 章 + 附录 A/B/C**，且第 10-15 章的标题与 p4 目录**对不上**。
> 推测：**p4 目录是早期规划版（或 MEAP 未定稿），正式稿大幅调整了章节**。下表**以语料实际内容为准**。

| 章 | 标题（语料实际） | PDF 页 | 状态 |
|---|---|---|---|
| 1 | Overview | p5 | ✅ 已处理 |
| 2 | Getting started | p21 | ✅ 已处理 |
| 3 | Architecture | p66 | ✅ 已处理 |
| 4 | Mapping | p108 | ✅ 已处理 |
| 5 | Working with documents | p159 | ✅ 已处理 |
| 6 | Indexing operations | p207 | ✅ 已处理 |
| 7 | Text analysis | p255 | ✅ 已处理 |
| 8 | Introducing search | p306 | ✅ 已处理 |
| 9 | Term-level search | p341 | ✅ 已处理 |
| 10 | **Full-text searches** | p373 | ✅ 已处理 |
| 11 | **Compound queries** | p400 | ✅ 已处理 |
| 12 | **Advanced search**（geo / shape / span / 专用查询） | p436 | ✅ 已处理 |
| 13 | **Aggregations** | p473 | ✅ 已处理 |
| 14 | **Administration** | p506 | ✅ 已处理 |
| 15 | **Performance and troubleshooting** | p536 | ✅ 已处理 |
| 16 | —— **语料中不存在第 16 章** | — | ⚠️ 无 |
| A | Installation（**语料出现两次：p364-372 与 p554-561**） | p364 / p554 | ✅ 已处理 |
| B | **Ingest pipelines** | p562 | ✅ 已处理 |
| C | **Clients** | p569 | ⚠️ **语料在此截断**（仅导语 + C.1 开头） |
| E | Elasticsearch vs Solr | — | ⚠️ 语料中不存在（原书 brief contents 从 D 直接跳到 E，疑为漏印 D 附录） |

---

## 第一篇 总览与上手（第 1-2 章）

### 第 1 章 Overview（p5）

> [!abstract] 本章主线
> 第 1 章不写一行代码，回答四个问题：**什么样的搜索引擎算"好"？为什么传统数据库撑不住？现代搜索引擎要具备什么？Elasticsearch 凭什么？**
> 一句话结论：**搜索已经从"加分项"变成"标配"**，而支撑它的关键不是 SQL 的 `where/like`，而是**先分析、再入 倒排索引** 这套完全不同的数据组织方式。

> [!tip] 本章考点
> ① 结构化 vs 全文（非结构化）搜索的区别 —— **有没有相关性评分**；② Elasticsearch 的三个核心领域（Search / Observability / Security）；③ Elastic Stack 四件套各自职责；④ 「schema-free」的真实含义与代价。

#### 1.1 什么是一个好的搜索引擎？（p6）

作者用自己给小狗 Milly 买狗粮的真实经历做反面教材，对比三家搜索体验：

| 对比项 | 超市 A（图 1-1，p6） | 超市 B（图 1-2，p7） | Amazon（图 1-3 / 1-4，p7-8） |
|---|---|---|---|
| 结果相关性 | 差 —— 搜 dog food 结果里 **poop bags 排第一** | 差 —— 出现 **宠物背带、婴儿饭盒** | 好 —— 默认按 `Sort by Featured` 排序 |
| 输入提示（type-ahead） | 无 | 无 | 有，敲 `dog` 就出下拉建议 |
| 拼写纠错（did-you-mean） | 无 | 无 | 有 —— 输入 `dig food` 会问「你是不是要找 dog food？」 |
| 分面过滤（facet） | 无过滤器、无下拉、无价格滑块 | 无 | 有：部门 / 平均评分 / 价格区间 |
| 结果量 | — | **2400 条**（灾难级） | 可控 |

> [!note] 由此得出的"好搜索"标准
> 用户预期已经被 Google/Amazon 训练过了：**自动补全 + 拼写纠错 + did-you-mean + 相关性排序 + 分面下钻**，缺一项都会被感知为"这个站的搜索很烂"。
> 书里还有一个行为学数据：**80% 的人根本不会翻到搜索结果第二页** —— 这意味着**排序质量直接等于业务转化**。

#### 1.2 Search is the new normal（p8）

- 数据规模从 **TB → PB → EB** 演进，"大海捞针"式的检索需求成为刚需。
- 今天几乎没有不带搜索框的网站/应用；**提供完整搜索能力 = 竞争优势**。
- 早期搜索由"朴素的老数据库"支撑，现代引擎则要提供完整的高级功能。

##### 1.2.1 结构化 vs 非结构化（全文）搜索（p8）

这是全书第一组、也是最重要的一组概念对立：

| 维度 | 结构化数据 / 结构化搜索 | 非结构化数据 / 全文搜索 |
|---|---|---|
| 典型数据 | 日期、数字、布尔 | 博客、社交媒体、音视频、文章 |
| 是否有明确模型 | 有，**符合预定义数据类型** | **没有合适的模型** |
| 匹配语义 | **精确匹配（binary）**：要么命中要么没有 | **相关匹配**：找出"最贴合查询"的文档 |
| 是否算分 | ❌ **不附加相关性评分**（只关心匹不匹配，不关心匹配得多好） | ✅ 用相似度算法生成 **正浮点数的 `_score`** |
| 类比 | 传统数据库搜索 | Elasticsearch 的主场 |
| 例子 | 查上月被取消的航班、本周畅销书、某登录用户的活动 | 搜 `vaccine` → 同时召回 **inoculations / jabs** 等相关文档 |
| ES 中的叫法 | **term-level queries（词项级查询）** | **full-text queries（全文查询）** |

> [!note] 核心考点
> **"是否打分"是区分两类搜索的分水岭。** 结构化查询关心 `yes/no`，全文查询关心 `how well`。
> 书里原话：结构化查询的结果是 **binary** 的 —— *either you have a result or none*。
> 例：搜 `vaccine`，ES 不只返回含 vaccine 的文档，还会把 **inoculations（接种）、jabs（打针）** 这类语义相关的也带出来。

> [!warning] 易错点：非结构化 ≠ 不重要
> 恰恰相反 —— **超过 3/4 的数据被假定为非结构化**（p10），它是现代搜索引擎的"bread and butter"（饭碗）。

##### 1.2.2 数据库支撑的搜索（p9）

| 要点 | 说明 |
|---|---|
| 老式搜索的做法 | 基于传统关系数据库，多层架构，`where` + `like` 子句构成搜索基础 |
| 数据库的短板 | 即使支持全文检索（Oracle / MySQL 都支持），也**难以在高负载下近实时地高效检索** |
| 搜索引擎的优势 | **分布式特性带来即时的横向扩展能力**，这是大多数数据库在设计时就没考虑的 |
| 不带全文能力的数据库搜索 | 不仅给不出相关性结果，更扛不住数据量的增长，也无法实时返回 |

> [!info] 原文的务实建议（Database Full-Text 侧栏，p9）
> **什么时候可以先用数据库的全文检索？** 三条同时满足时可以考虑：
> 1. schema 不打算再变；2. 数据量/负载低；3. 你手头已经有具备全文能力的数据库引擎。
> 但书里也强调：二者在**存储和检索数据的方式上根本不同**，务必先做原型验证（prototype）再二选一。

##### 1.2.3 全文搜索引擎（p9）

**核心机制差异（必背）**：搜索引擎在**存储之前**会对数据走一遍 **分析（analysis）阶段**，这个"前置分析"是后续能轻松应答查询的原因。

**Elasticsearch 的家谱（时间线，p9-10）**：

| 时间 | 事件 |
|---|---|
| — | **Apache Lucene**：Doug Cutting 用 Java 写的全文检索**库**（library）。因为是库，必须靠 API 集成进自己的应用 |
| 2000 年代初 | Shay Banon 基于 Lucene 做出搜索产品 **Compass**（http://www.compass-project.org） |
| — | Shay 最终**放弃 Compass**，转而专注 **ElasticSearch**，因为他认为后者潜力更大 |
| 2004 | **Apache Solr** 诞生，同样构建在 Lucene 之上 |
| 2021 初 | Elastic 把许可证从 **Apache** 换成 **Elastic Licence + SSPL** |
| 2021 年 7 月 | **OpenSearch** 1.0 GA 发布（从 ES/Kibana **7.10.2** 开源版分叉而来） |

> [!note] Elasticsearch vs Solr（原书侧栏，p10 —— 详见附录 E）
> - 两者**几乎在所有功能上正面竞争**，都擅长全文检索。
> - **Elasticsearch 在 analytics（分析）上可能略胜一筹**；**Solr 一直是大数据生态中处理大型静态数据集的宠儿**。
> - 首次集成搜索引擎的项目，通常倾向选 ES，因为**起步成本低、几乎没有门槛**。
> - 书里也直说 Solr"**closer to opensource than Elasticsearch**"（比 ES 更接近真正的开源）。

> [!warning] 许可证变更是重要考点（OpenSearch 侧栏，p10）
> - 变更**适用于 Elasticsearch 7.11 及以上版本**；改为 **Elastic Licence 与 SSPL 双许可**。
> - 普通社区用户**仍可免费使用**；但**托管服务提供商（MSP）不能再把产品作为服务提供**。
> - 由此引发 Elastic 与 AWS 的争端，AWS 分叉出 **Open Distro for Elasticsearch**，后演化为 **OpenSearch**（https://opensearch.org）。

#### 1.3 现代搜索引擎（p11）

**一个"好"的现代搜索引擎应当提供的 8 项能力（原文清单，建议背下来）**：

1. 对**全文（非结构化）与结构化数据的一等公民级支持**
2. **type-ahead 建议、自动纠错、did-you-mean 推荐**
3. **对用户拼写错误的宽容（forgiveness）**
4. 基于**地理位置 / GeoPoint** 的搜索能力
5. **易扩展**：能根据波动的需求**向上或向下**伸缩
6. **极致性能**：索引和搜索都要快
7. 架构上是**高可用、容错的分布式系统**
8. **机器学习**功能支持

##### 1.3.1 功能特性（p11）

不只是"取回匹配结果"，而是产出**准确且相关的**结果；并且这一切**都要在运行时完成**：拼写检查（fuzzy search）、type-ahead 建议、自动补全、did-you-mean 推荐，还有精确响应的地理查询。

##### 1.3.2 技术特性（p11）

| 技术特性 | 具体要求 |
|---|---|
| 性能 | 消费数据（写）与检索数据（读）**两端都要极佳** |
| 弹性伸缩 | 应对突发需求要能 **autoscale elastically**；最朴素的形式就是往现有服务器集群里**加一台** |
| 可用性 | 数据必须在系统崩溃后存活，**完全分布式 + 有弹性（resilient）** |
| 冗余 | **默认就把数据冗余考虑进去（built redundancy by default）** |
| 运维自动化 | 复制与备份应当是**自动化任务，无需（或极少）人工干预** |

> [!info] 横向 vs 纵向扩展（原书 NOTE，p11 —— 第 16 章 Administration 会展开）
> | 方式 | 别名 | 做法 |
> |---|---|---|
> | **横向扩展** | scaling **out** | 往现有服务器集群里**加机器**，由底层机制自动做数据再平衡与分发 |
> | **纵向扩展** | scaling **up** | 给现有机器**加内存和 CPU**，把单机"堆胖" |
> 两者各有优劣，本书在 Administration 一章结合 ES 专门讨论。

##### 1.3.3 搜索是给所有人的（p11）

搜索不只是给终端客户的。**内部应用、IT 支持、分析师、产品负责人、管理者**都会用搜索和分析工具去探索数据。组织常年累积的海量数据，**若不拿来分析和提炼情报，就一文不值**。

##### 1.3.4 分析（Analytics，p12）

**搜索与分析的对照（原文比喻：同一枚硬币的两面）**：

| | 搜索（Search） | 分析（Analytics） |
|---|---|---|
| 目标 | 从数据宇宙里**找出那一点点**（find the miniscule） | 把数据**分桶（bucket）**，可视化、提炼情报、做统计观察 |
| 回答的问题 | "哪条记录符合？" | "系统**峰值负载**是多少？"、"抢最后一分钟优惠的用户**平均年龄**？"、"**热门**新闻/话题？" |
| ES 支持度 | 强 | 强（**big on both search and analytics**） |

##### 1.3.5 集成机器学习（p12）

- 搜索引擎**手里握着数据**，于是可以拿来"学习"并**预测未来事件**。
- 例：持续采集服务器负载 → 模型预测**峰值或异常（abnormalities）** → 告诉组织何时扩容、按趋势**预测错误率**。
- 数据来源可以是**回溯的历史数据**和/或**实时数据**。

#### 1.4 认识 Elasticsearch（p12）

| 属性 | 说明 |
|---|---|
| 定位 | **开源的搜索与分析引擎**（search and analytics engine） |
| 语言 | **Java** 开发的服务端应用 |
| 底座 | 构建在 **Apache Lucene** 之上 |
| 本质 | 用**分布式系统 + RESTful 接口**把 Lucene 的强大功能"包起来" |
| 关系 | **Lucene 是 ES 的动力核心（powerhouse）**；**Kibana 是管理 UI** |
| 本书工具 | 全程用 **Kibana 的 DevTools** 代码编辑器 |

**能力清单（p12-13）**：

- 全文检索（主场）、精确词项检索（keyword / 日期 / 数值或日期区间）
- **相关性（relevancy）、did-you-mean 建议、自动补全、fuzzy 与地理空间搜索、高亮（highlighting）**
- **近实时**搜索能力 + 大数据上的**统计聚合**
- 开箱即用的进阶能力：**应用性能监控（APM）、预测分析与离群点检测、安全威胁监控与探测**
- 统计计算：average / sum / mean / mode，以及**直方图（histogram）等分桶分析**
- **有监督 & 无监督**机器学习：异常检测（anomaly detection）、离群点发现（outlier）、事件预测（forecast）
  - 有监督模式下，**提供训练集**让模型学习并做预测
- 可观测性（非核心但自带）：监控网络中 web server 的**内存、CPU 周期**等指标；**在数百万条 web 日志中筛错排障**
- 安全方向投入：**安全威胁告警、IP 过滤、端点防护（endpoint prevention）**

> [!warning] 作者的清醒提醒（p12）
> "**not all the features show the merit of performance at scale**" —— 并非所有特性在大规模下都依然有性能优势。**务必先考虑用例，再决定是否拥抱这个产品。**

##### 1.4.1 三大核心领域（p13，图 1-5）

> [!info] 建议复习原书图表：第 13 页 - 图 1.5（Elastic 的核心应用领域）
> 一句话概括：Elastic 公司把自己定位在**三个同心业务域**上 —— **Enterprise Search / Observability / Security**；
> 核心结论是 **Elasticsearch 不只是"搜索"，它同时是可观测性与安全（SIEM）平台的数据底座**，这决定了后续章节会覆盖日志、指标、告警、威胁检测等场景。

| 核心领域 | 内容 | 本书对应章节（原文为占位符） |
|---|---|---|
| **Elastic Enterprise Search** | 跨内容源（**Slack / Confluence / Google Drive** 等）搜索；或为自有应用、App、网站提供搜索能力 | 原文写 "**Chapter X Advanced Search**"（⚠️ MEAP 未完成稿占位符，应为第 10 章 Advanced search） |
| **Elastic Observability** | 监控、记录、追踪、告警应用/服务器/机架/模块的状态；大规模的应用管理与监控 | 原文写 "**Chapter X: Management and Monitoring**"（⚠️ 同上，应为第 16 章 Administration） |
| **Elastic Security** | 威胁检测与防护；**源头上清除恶意软件（removing malware at the source）、静态加密（encryption at rest）**；作为 **SIEM** 工具定位 | — |

##### 1.4.2 Elastic Stack（p14）

- 组成：**Beats + Logstash + Elasticsearch + Kibana**。
- 旧称 **ELK Stack**，加入 Beats 后更名为 **Elastic Stack**。
- 四件套协作（图 1-6，p14）：**Beats / Logstash 把数据送进 Elasticsearch，Kibana 是在这些数据上工作的可视化 UI**。
- 整体价值：帮企业**集成、消费、处理、分析、搜索、存储**来自异构数据源的各类数据集。

| 组件 | 角色 | 关键细节 |
|---|---|---|
| **Beats** | **数据搬运工（data shippers）** | 从外部系统加载数据并"泵"进 ES。开箱即有多种：**Filebeat**（文件传输）、**Metricbeat**（机器与操作系统的内存/CPU 生命体征）、**Heartbeat** 等。**单一用途组件**；**agent 安装在服务器上**，从数据源消费后发往目的地 |
| **Logstash** | 开源**数据处理引擎** | 从多源抽取 → 处理 → 发往多种目的地；处理过程中**转换（transform）与富化（enrich）**数据。支持 **file / HTTP / JMS / Kafka / Amazon S3 / Twitter** 等数十种源和目的。采用**管道（pipeline）架构**，每个流经管道的事件按预配置规则解析，形成**实时数据摄取管道** |
| **Elasticsearch** | 核心：存储 + 检索 + 分析 | — |
| **Kibana** | **多用途 Web 控制台** | 执行查询、开发 dashboard、图形图表可视化、下钻与聚合 |

> [!note] 重要澄清（p15）
> **不必须用 Kibana**。任何 REST 客户端都能调 ES 的 API —— **cURL、Postman，或各语言的原生客户端**均可。Kibana 只是本书的偏好选择。

##### 1.4.3 采用案例（p15-16）

| 组织 | 用法 |
|---|---|
| **Uber** | 存储**数百万事件**并近实时检索分析，**按位置、时间、星期等变量 + 历史数据预测需求**，从而更快派单 |
| **Netflix** | 为内部团队提供客户洞察；**日志事件分析**（调试、告警、内部服务管理）；**邮件营销与客服运营**背后也是 ES —— 你收到"新片上线"邮件的**营销分析**就是 ES 支撑的 |
| **PayPal** | 交易搜索（store and search transactions），面向**商户、终端客户、开发者**提供搜索 + 分析 |
| **eBay** | 面向终端用户的全文搜索；同时用 Elastic Stack 做**分析、日志监控、事务数据的文档存储** |
| **Walmart** | 分析**客户购买模式、趋势、性能指标**；**假日销售预测与分析** |
| **Tinder** | **地理搜索、画像匹配、事件预测、分析**（左滑右滑背后就是 ES） |
| **Pfizer** | 索引科研数据、审计报告、近实时指标；**科学数据云 / 科学数据湖**项目 |
| **GitHub** | 索引 **800 万个（还在增长）代码仓库、超 20 亿篇文档** |
| **Stack Overflow** | 给开发者提供快速且相关的答案 |
| **Medium** | 近实时服务读者查询 |
| 其他 | LinkedIn、Facebook，以及 **Goldman Sachs / Barclays / Credit Suisse** 等投行 |

##### 1.4.4 Elasticsearch 使用场景（p16-17）

**AS A SEARCH ENGINE —— 客户使用的三个域**：

| 域 | 说明 |
|---|---|
| **App Search（应用搜索）** | ES 作为应用搜索与分析能力的**骨干**。可设计为**一个微服务**，专门服务应用的搜索需求（找客户、订单、发票、邮件等） |
| **Enterprise Search（企业搜索）** | 组织内数据散落在 **Confluence、内网空间、Slack、邮件、数据库、云盘（iCloud / Google Drive）** 等各处 —— ES 负责**汇总 + 跨异构数据源检索** |
| **Site Search（站点搜索）** | Elastic 的 **SaaS 产品**：启用后**爬取站点页面**取数并建索引；完成后站点即可轻松集成搜索。还能**生成搜索条及对应代码片段**，管理员把片段拷到首页即可立刻拥有搜索框 |

| 其他主要场景 | 说明 |
|---|---|
| **业务分析（Business analytics）** | 从数据中**提取趋势、统计、指标**，让组织掌握运营、销售、周转、利润等状况 |
| **安全分析 / 威胁与欺诈检测** | 分析**应用、网络、端点、云**的每一比特信息 → 洞察威胁与漏洞 → **猎杀恶意软件与勒索软件** |
| **日志与应用监控** | 云与微服务时代日志散落各处，集中分析很痛苦；ES 最流行的用例之一就是**索引日志并分析应用错误与排障** |

> [!warning] 作者提醒（p17）
> 拥抱 Elasticsearch 很容易，但**它并非对每个用例都是正确选择**。选之前一定要过一遍"它不适合什么"。

#### 1.5 Elasticsearch 的突出特性（p17）

##### 1.5.1 多面向的文本搜索（p17-18）

| 数据/搜索类型 | 要点 |
|---|---|
| **非结构化** | 法律文档、研究论文、新闻、邮件、Confluence 页面、Word、PDF 等**无显式 mapping / 元数据 / 形状**。例：媒体机构每天产出数千篇文章，多年累积成**数百万文档**；银行为合规搜员工邮件。ES 基于 **NoSQL 模型**，能高效检索，**数据量大不是约束** |
| **结构化** | 时间戳、日期、数量、区间等精确数据。**用查询条件与数据里的词项做比较**，条件全满足才返回。例：3 月 1 日—3 月 5 日的航班；销量过百万的书。**结果只有"在区间内/不在"，没有"可能是"**。ES 支持**近十几种 term-level queries** |
| **fuzzy（模糊）** | 搜 `Kava Book`，引擎**宽容地**问你是不是要找 `Java Book` —— 对拼写错误的原谅。对**收集大量非结构化数据的组织**尤其有用 |
| **地理（geo）** | 找附近餐厅时，向 ES 发起 **geo-queries**，返回**半径 5 公里内**的餐厅，并带微调过滤条件 |
| **日志排障** | 凌晨两点被告警叫醒 → 因为系统已接入 ES 生态，**分析实时累积的数百万条日志事件**定位到导致崩溃的错误，并配合可视化工具与 API 边查边修 |

##### 1.5.2 分析与聚合（p18-19）

> [!info] 三类聚合（第 11 章会展开，这里先建立骨架）
> | 聚合类型 | 作用对象 | 产物 | 例子 |
> |---|---|---|---|
> | **Metrics aggregations（指标聚合）** | 文档数据 | **单值**度量 | 博客文章数、某类书的"畅销"标签、员工薪资带的 min/max |
> | **Bucket aggregations（分桶聚合）** | 文档数据 | 把数据**切分成若干桶 / 区间** | 过去一周**每天**的 "access denied" 错误、周末**咖啡 vs 茶**的销量、学生平均分 |
> | **Pipeline aggregations（管道聚合）** | **其他聚合的输出** | 产出新的聚合 | **移动平均（moving averages）、导数（derivatives）** |
>
> Bucket 聚合的结果可以用 **Kibana 的 dashboard** 画成直方图、柱状图等可视化。

##### 1.5.3 RESTful over HTTP（p19）

- ES 暴露**丰富、一致且自洽的 API**，形式为 **HTTP 上的 RESTful 端点**。
- **任何能说 REST 的客户端都能直接访问**，无需额外考虑。
- 官方客户端覆盖 **Java / .Net / JavaScript / Python / Ruby / Go / Perl** 等。
- 价值：这种标准化访问让 ES 能**无缝集成 legacy、n 层、微服务架构，而不必重构现有应用**。

##### 1.5.4 无 schema 引擎（p19）

| 要点 | 说明 |
|---|---|
| 存储格式 | **JSON 文档**，序列化后存储待检索 |
| schema-free | **建索引不需要预先定义 schema**，这是个很吸引人的特性 |
| 动态映射 | ES 会**根据输入文档的数据"猜"schema** |
| **代价** | 多数情况下猜得对，但**有可能把数据类型解释错，从而导致搜索和排序出问题** |

> [!warning] 易错点（也是本书反复强调的实践原则）
> **开发时图快用动态映射没问题，生产环境必须提前创建自己的 schema（mapping）。**
> 理由原文：既然我们**自己知道数据的形状**，就该提前建 schema，省得到时候搜索结果不对再回头浪费时间排查。

#### 1.6 小结（p20）

- 搜索已成新常态，是组织最渴求的功能，**是竞争优势的赋能者**。
- 用关系数据库做后端的搜索引擎从来没能提供现代搜索引擎那种完备的功能。
- 现代搜索引擎要提供多面向的全文检索，从基础搜索到高级搜索 + 分析，**且都要在瞬间完成**；还要能处理 **TB→PB** 数据并按需扩展。
- Elasticsearch 是**构建在 Apache Lucene 之上**的开源搜索与分析引擎，**Java 编写、高可用的服务端应用**。
- 由于被设计为**编程语言无关**，通信方式是 **HTTP + 丰富的 RESTful API**，收发数据用 **JSON**。
- Elastic Stack = **Beats（单一用途数据搬运工）+ Logstash（ETL 数据处理引擎）+ Kibana（管理 UI）+ Elasticsearch（这套栈的心脏与灵魂）**。
- Elastic Stack 让组织在**搜索、可观测性、安全**三个核心领域占位。
- ES 流行起来的原因：**结构化/非结构化搜索 + 分析能力、丰富的 RESTful API、无 schema 特性，以及性能、高可用、可扩展**。

> [!question] 第 1 章自测
> 1. 结构化搜索与全文搜索最本质的区别是什么？（提示：不是"数据类型不同"）
> 2. Lucene、Compass、Elasticsearch、Solr、OpenSearch 之间的演化关系是怎样的？许可证变更发生在哪个版本？
> 3. Elastic Stack 四件套各自的职责？为什么从 ELK 改名 Elastic Stack？
> 4. 三类聚合（metrics / bucket / pipeline）分别作用在什么之上？
> 5. 为什么说"schema-free"在生产上是把双刃剑？

---

### 第 2 章 Getting started（p21）

> [!abstract] 本章主线
> 全书的"Hello World + 全景体验"章：**装好 ES/Kibana → 灌数据 → 取数据 → 搜数据 → 聚合数据**。
> 示例数据是一个**虚构的在线书店（books index）**，只有 `title / author / release_date / amazon_rating / best_seller / prices` 六个字段。
> 读完这一章应该能独立完成：**`_doc` 增删改查、`_count`、`ids` 查询、各类基础搜索、两类聚合**。

> [!tip] 上手前提
> - 需要 **Elasticsearch 与 Kibana 同时运行**；安装见**附录 A**（可选：二进制解压 / 包管理器 / docker / cloud 多种方式）。
> - 本书所有代码可从仓库复制：`ch1_getting_started.txt`，位于仓库根目录的 **`kibana_scripts`** 文件夹下。
> - 配套 GitHub：https://github.com/madhusudhankonda/elasticsearch-in-action/wiki
> - Kibana 地址：**http://localhost:5601**

#### 2.1 灌入数据（Priming with data，p22）

> 本章覆盖的能力：索引示例文档 → 检索/删除/更新文档 → 从基础到高级的搜索 → 在数据上跑聚合。

##### 2.1.1 一个在线书店（p22）

**Table 2.1 —— book 的数据模型（p23，原样保留）**

| Field | Explanation | Example |
|---|---|---|
| `title` | The title of a book | `"Effective Java"` |
| `author` | The author of the book | `"Joshua Bloch"` |
| `release_date` | Data of release（⚠️ 原文此处疑为笔误，应为 Date of release） | `01-06-2001` |
| `amazon_rating` | Average rating on Amazon | `4.7` |
| `best_seller` | Flag that qualifies the book as a best seller | `true` |
| `prices` | Inner object with individual prices in three currencies | `"prices":{ "usd":9.95, "gbp":7.95, "eur":8.95 }` |

> [!note] JSON 文档形态（图 2.1，p24）
> JSON 用简单的 **name-value 对**表示数据：`title`(name) → `Effective Java`(value)，`author` → `Joshua Bloch`。
> 可以加任意多的字段，**包括嵌套对象**（如 `prices`）。
> ES 是**文档数据存储**，期望文档以 **JSON** 呈现。

##### 2.1.2 索引文档（p24）

**把数据送进 ES 的几种来源**：关系数据库的适配器、从文件系统抽取、从实时源流式摄取。
**但无论数据源是什么，统一用 RESTful API 装载。**

可选的 REST 客户端：**cURL、Postman、Advanced REST client、JavaScript/NodeJS 的 HTTP 模块**等。
本书首选 **Kibana**（富 UI 的 web 应用，可索引、查询、可视化、处理数据）。

> [!info] 为什么设计成 JSON RESTful（原书 NOTE，p24）
> 当今几乎找不到不支持访问 RESTful 服务的编程语言 —— **把 API 暴露成 JSON 的 RESTful 端点，是推动"语言无关"采用的明智之选**。

##### 2.1.3 Document APIs（p25）

用文档 API 做**创建、删除、更新、检索**。索引一个文档 = 对一个端点发 **HTTP PUT 或 POST**。

**URL 的 6 个组成部分（图 2.2，p25）**：

1. HTTP 动作（**PUT / GET / POST**）
2. 服务器 **hostname 与 port**
3. **索引名**（index name）
4. 文档 API 的端点（**`_doc`**）
5. **文档 ID**
6. **请求体**（request body）

**Listing 2.1：把一本书索引进 books 索引（p26，原样保留）**

```json
PUT books/_doc/1 #A The books is the index and document’s ID is 1
{  #B The body of the request consists of JSON data
  "title":"Effective Java",
  "author":"Joshua Bloch",
  "release_date":"2001-06-01",
  "amazon_rating":4.7,
  "best_seller":true,
  "prices": {
    "usd":9.95,
    "gbp":7.95,
    "eur":8.95
  }
}
```

> [!warning] 原书自相矛盾（如实标注）
> Listing 2.1 的**标题文字**说 "index a book document with an **ID 99** to a books index"，但**代码本身**用的是 `PUT books/_doc/1`（注释也明确写 "document's ID is 1"）。
> **正文与代码不一致**，以代码为准（ID = 1）。这不是理解问题，是原稿笔误。

##### 2.1.4 使用 cURL（p26-27）

- 也可以用 cURL 操作 ES，但本书偏好 Kibana。
- cURL 需要自己提供**请求参数（content type、文档等）**；因为它是**终端命令**，构造请求**繁琐且容易出错**。
- Kibana 让我们**丢掉服务器细节、content type 等参数**（图 2.3 → 图 2.4 的转变）。

##### 2.1.5 索引我们的第一个文档（p27-31）

**操作路径**：打开 http://localhost:5601 → 左上角主菜单 → **Management → Dev Tools**（图 2.5，p28）。

**DevTools 编辑器布局（图 2.6，p29）**：

| 区域 | 作用 |
|---|---|
| 左窗格 | 用 ES 的特殊语法写代码 |
| 中间的绿色三角（Execute） | 点击执行光标所在的请求 |
| 右窗格 | 显示服务端返回的响应 |

**执行流程（图 2.8，p31 —— 高层请求/响应流）**：

1. **Kibana** 带着必要的输入参数把请求 POST 给 ES 服务器。
2. **服务器**收到请求后：
   - **分析**文档数据，为了更快的访问把它存进 **倒排索引**（高性能数据结构，**搜索引擎的心脏与灵魂**）；
   - **创建新索引**（我们并没有提前创建）+ 存储文档；同时**创建需要的 mappings 和数据 schema**；
   - **把响应发回客户端**。
3. **Kibana** 收到响应，在右侧面板展示。

> [!note] 响应长什么样（图 2.7，p30）
> 响应是 JSON 文档。其中 **`result`** 属性表明文档创建成功；此外还有 `index`、`id`、**文档 version** 等元数据。
> 类比：这一步**等同于往关系数据库的表里 insert 一条记录**。

##### 2.1.6 请求的组成（Constituents of the request，p32）

对 `PUT books/_doc/1` 逐段拆解（**五部分，必背**）：

| 组成部分 | 说明 |
|---|---|
| **PUT 方法** | HTTP 动词，表示**请求服务器创建一个资源**（这里是一本图书文档）。ES 用 HTTP 协议做 REST 调用，所以会见到 **PUT / POST / GET / DELETE** 等标准方法 |
| **`books` 索引** | **索引 = 装所有图书文档的桶**，类似关系数据库中的**表**。books 索引里只存图书文档 |
| **`_doc` 端点** | URL 里的常量路径，与所执行的操作关联。**在 7.0 之前，这个位置填的是文档的 mapping type**。mapping types 被废弃后，`_doc` 作为**通用常量端点**取而代之 |
| **文档 ID** | URL 里的 `1`，类似数据库记录的**主键**，用于检索该文档 |
| **请求体** | 图书数据的 JSON 表示。ES 支持 JSON 嵌套对象格式的**嵌套对象** |

> [!warning] 高频考点：为什么是 `_doc`？（原书 NOTE，p32）
> **7.x 之前**，一个索引可以容纳**多种实体类型**（比如 books 索引里不仅有 books，还有 `book_reviews`、`book_sales`、`bookshops`）。
> 这带来两个问题：**字段 mapping 被多个类型共享 → 报错 + 数据稀疏（data sparsity）**。
> 于是 Elastic **彻底移除 types**：
> - 旧 URL：`<index_name>/<type>/<id>`，例如 `books/book/1`
> - 新 URL：`<index_name>/_doc/<id>`，例如 `books/_doc/1`
> - types 在 **7.x 被废弃（deprecated）**；现在**一个索引只应承载一种类型**。详见第 5 章（文档操作）。

> [!note] 无 schema 的实际表现（p32）
> 索引第一个文档时**我们根本没创建 schema** —— ES 不要求预建（**schema-less**），它很乐意**从第一个被索引的文档推导出 schema**，并且**顺手把索引也创建了**（books 索引）。
> 但书里立刻补一句：**生产环境必须遵循"提前创建自己的 schema"这条最佳实践。**

##### 2.1.7 索引更多文档（p33）

后续示例需要更多文档：往 Kibana 编辑器里再写两条（**文档 ID 2 与 ID 3**，图 2.9）并**逐条执行**。
完整代码在书的 GitHub 仓库。

#### 2.2 检索数据（Retrieving Data，p33）

先解决一个最基本的需求：**库存里一共有多少本书** → 用 **`_count` API**。

##### 2.2.1 统计全部文档（p33-34）

**Listing 2.2：用 `_count` API 统计（p34）**

```json
GET books/_count #A Counting the number of books
```

响应里的 **`count`** 变量即为 books 索引中的文档总数（图 2.10，p34）。

**Listing 2.3：一次统计多个索引（p34）**

```json
GET books,movies/_count
```

> [!warning] 实操坑（原书明确提示）
> 上面的调用会返回 books 与 movies 两个索引的文档总数。但**如果你还没创建 movies 索引**，系统会抛 **`index_not_found_exception`**。
> 所以要先创建 movies 索引并索引一些文档（代码在 GitHub 仓库）。
> 另外：**`GET _count`**（不带索引名）会统计**所有索引**的文档数，**包括系统索引和隐藏索引**。

**三种计数粒度对比**：

| 调用 | 统计范围 |
|---|---|
| `GET books/_count` | 单个索引 books |
| `GET books,movies/_count` | 多个指定索引（逗号分隔） |
| `GET _count` | **全部索引（含系统索引与隐藏索引）** |

##### 2.2.2 检索文档（p34-37）

> 类比（原文）：索引文档 = **往银行账户存钱**；检索文档 = **从账户取钱**。

**前提**：每个被索引的文档都有**唯一标识符** —— 有的是我们给的，有的是服务器生成的。**检索操作依赖文档 ID。**

**本节要掌握的三种取数方式**：

1. 给定 **一个 ID** 取单个文档 → `GET <index>/_doc/<id>`
2. 给定**一组 ID** 取多个文档 → **`ids` query**（走 `_search`）
3. **一次性取全部文档**（无 ID、无搜索条件）→ `_search` API（match_all）

###### RETRIEVING A SINGLE DOCUMENT（p35）

**通用格式**：

```json
GET <index>/_doc/<id>
```

**Listing 2.4：按 ID 检索单个文档（p35）**

```json
GET books/_doc/1
```

**响应结构（图 2.11，p36）** —— 两部分信息：

| 部分 | 内容 |
|---|---|
| **`_source`** | **原始文档**（我们索引进去的那份 JSON） |
| **元数据** | `index`、`id`、`found`、`version` 等 |

> [!tip] 只要原文不要元数据
> 把 `_doc` 换成 `_source` 端点即可：`GET books/_source/1`。

###### RETRIEVING MULTIPLE DOCUMENTS BY IDS（p36-37）

- 给定一组 ID 时，用 **`ids` query** 一次性把它们取回来。
- **关键差异**：其它用文档 API 取数的方式不同，**`ids` query 用的是搜索 API，具体是 `_search` 端点**。

> [!note] Query DSL（原书 NOTE，p36，全书基石）
> Elasticsearch 提供一门用于编写查询的**领域特定语言（DSL）**，通常称为 **Query DSL**。
> 它是**基于 JSON 的简单查询编写语言**，在 Kibana 中被广泛使用。**本章以及全书其余部分看到的所有查询，都基于 Query DSL。**

**Listing 2.5：用 ids query 取多个文档（p37，原样保留）**

```json
GET books/_search
{
  "query": {
    "ids": {
      "values": [1,2,3]
    }
  }
}
```

结构说明：请求体由一个 **`query` 对象**构成，其内部有一个名为 **`ids`** 的对象，文档 ID 以**数组**形式放在 `values` 里。

**响应（图 2.12，p38）**：`hits` 里返回这三个 ID 对应的**全部三篇文档**。

> [!tip] 抑制 `_source`（原书 NOTE，p37）
> 有时原始文档有 **200 个字段**，全量回传既堵塞网络又浪费带宽。两种控制手段：
> - 用 **`_source` 过滤**指定要回传哪些字段；
> - 在请求里设 **`"_source": false`** —— **完全禁止在响应中回传源数据**。

> [!warning] 作者的自嘲（p37）
> "**this way of retrieving the documents is cumbersome**" —— 想象一下要取 **1000 个 ID** 的文档！
> 所以实际上不必死磕 `ids` query，后面会用更合适的搜索特性替代。

###### RETRIEVING ALL DOCUMENTS（p38）

**Listing 2.6：一次性取回 books 索引的全部文档（p38）**

```json
GET books/_search
```

响应（图 2.13，p38）返回 books 索引里的三篇文档。

> [!note] 裸搜 = `match_all` 的简写（原书 NOTE，p38）
> `GET books/_search` 是名为 **`match_all`** 的特殊查询的**简写形式**。完整写法是给 URL 加上带 query 子句的请求体：
> ```json
> GET books/_search
> {
>   "query": {
>     "match_all": { }
>   }
> }
> ```

##### 2.2.3 全文查询（Full text queries，p39）

> 真实需求举例：*"找出某位作者的、且总评分高于 4.5 的书"* —— 这类带条件的查询才是 ES 真正的威力所在。

###### 搜索某位作者写的书（match query，p39）

**Listing 2.7：按作者查询（p39，原样保留）**

```json
GET books/_search
{
  "query": {
    "match": {
      "author": "Joshua"
    }
  }
}
```

**执行链路（服务端视角，p39）**：
服务器**分析查询** → 与其内部数据结构（**倒排索引 inverted indexes**）匹配 → **从文件存储中取出文档** → 返回给客户端。
本例中服务器找到唯一一本 Joshua 写的书并返回（图 2.14，p40）。

> [!note] 读法提示
> Query DSL 的 JSON 结构**可以像读英语散文一样读**："query → match → author = Joshua"。

###### PREFIX QUERY（前缀查询，p40）

对 `author` 字段，下列写法**都能成功**：

```json
"author":"JoShUa"        // 混合大小写 ✅
"author":"joshua"        // 全小写 ✅（"JOSHUA" 全大写也 ✅）
"author":"Bloch"         // 姓 ✅
"author":"josh"          // ❌ 查询失败：截断的名字搜不到
```

要搜**截短的名字**必须改用 **`prefix` query**：

```json
GET books/_search
{
  "query": {
    "prefix": {
      "author": "josh"
    }
  }
}
```

> [!warning] 高频易错点（原书明确加粗）
> **`prefix` 查询的值必须是小写**，因为 **prefix 查询属于 term-level（词项级）查询** —— 它**不走分析器**，直接拿词项去倒排索引里精确比对，而倒排索引里的词项是分词器归一化后的小写形式。
> 这就是为什么 `"JoShUa"`（走 match，被分析）能成功，而 prefix 必须用 `"josh"`。

###### 搜索精确的作者（operator = AND，p41）

**Listing 2.8：搜一个虚构作者（p41）**

```json
GET books/_search
{
  "query": {
   "match": {
     "author": "Joshua Schildt" #A Searching for a fictitious author
   }
  }
}
```

**实际结果**：返回**两本书** —— 一本 Joshua Bloch 的，一本 Herbert Schildt 的。这**并不符合预期**。

> [!warning] 核心机制：match 默认用 OR
> 用多个词构造 match 查询时，引擎**隐式地在词之间插入 OR 运算符**：
> `"Joshua Schildt"` → 实际语义是 **"Joshua" OR "Schildt"**。
> 这解释了为什么查 "Joshua Doe" 也会返回 Joshua Bloch 的书 —— 因为 `Joshua` 命中了。

**Listing 2.9：显式改成 AND（p41，原样保留）**

```json
GET books/_search
{
  "query": {
    "match": {
      "author": { #A The author field is now having inner properties defined
        "query": "Joshua Schildt", #B provide your query here
        "operator": "AND" #C The AND operator (default is OR)
      }
    }
  }
}
```

> [!note] 结构变化（对比 Listing 2.7 与 2.9）
> | | Listing 2.7（简写） | Listing 2.9（完整） |
> |---|---|---|
> | author 的值 | 直接是字符串 `"Joshua"` | 变成**对象**，内含 `query` 与 `operator` |
> | 可用参数 | 无 | `operator`（默认 **OR**）、还可加 `fuzziness`、`slop` 等 |
>
> 加上 AND 后执行 → **无结果**（确实没有 "Joshua Schildt" 这位作者）。
> 同理，精确匹配标题 `"Effective Java"` 也要加 AND（图 2.15，p42）；否则会返回标题里含 **Effective 或 Java 任一**的所有书。

##### 2.2.4 用 `_bulk` API 批量索引（p42-44）

> 动机：只有 3 篇文档做不出有意义的查询；一篇篇灌太累 → 用 **`_bulk` API 一次性索引**。
> （第 5 章 Document Operations 会详细展开 `_bulk`。）

**数据来源**：书里的 GitHub 仓库，**`books-kibana-dataset.txt`** 文件，整段粘进 Kibana DevTools（图 2.16，p43）。

> [!warning] bulk 会覆盖已有数据（原书 NOTE，p42）
> `_bulk` 操作会把 **10 本书**灌进本章开头建的 `books` 索引。新文档**带有额外字段**（`price`、`rating` 等），**对象结构被富化，与之前不同**。
> 若不想覆盖已有索引，两种做法：
> 1. **改 bulk 数据文件里的索引名**（新索引叫 `books_new`）：
>    ```json
>    {"index":{"_index":"books_new","_id":"1"}}
>    ```
> 2. **完全去掉 `_index` 字段**，把索引名放到 URL 上：
>    ```json
>    POST books_new/_bulk
>    {"index":{"_id":"1"}}
>    ```

> [!note] 奇怪但重要的 bulk 数据格式（原书 NOTE，p44）
> **每两行对应一篇文档**：
> - **第一行 = 元数据行**（action/metadata）：即将执行的操作（**index / delete / update**）、文档 ID、目标索引；
> - **第二行 = 真正的文档本身**（source）。
>
> 例：
> ```json
> {"index":{"_index":"books","_id":"1"}}
> {"title":"Effective Java", ...}
> ```

##### 2.2.5 跨多个字段搜索（multi_match，p44）

**场景**：搜索框里的词不该只匹配一个字段 —— 搜 `Java` 应该同时看 `title`、`synopsis`、`tags`。

**Listing 2.10：multi_match（p44，原样保留）**

```json
GET books/_search
{
  "query": {
    "multi_match": { #A Multi match query that searches across multiple fields
      "query": "Java", #B The search words
      "fields": ["title","synopsis"] #C Searching across two fields
    }
  }
}
```

结果返回**全部 10 本书**（数据集此时已有 10 本）。

###### 相关性评分（Relevancy scores，p45）

> [!note] `_score` 与 **BM25**（必背定义）
> - **`_score` 是一个正浮点数**，附加在每个结果上，表示**该文档与查询的相关程度**。
> - ES 使用的算法叫 **Okapi Best Match 25（**BM25**）** —— 它是 **TF/IDF（Term Frequency / Inverse Document Frequency）相似度算法的增强版**。
> - 引擎为每个结果算分并**按分值排序**后呈现给客户端。
> - **返回的第一个文档分数最高，最后一个最低。**

> [!info] 建议复习原书图表：第 45 页 - Listing 2.x 的 `_score` 输出
> 一句话概括：作者让读者**记住 boost 之前每个结果的 `_score`**，随后加 boost 再对比；
> 核心结论是 **`_score` 会随字段权重（boost）实时变化，是调优排序的第一抓手**。

###### BOOSTING RESULTS（提升字段权重，p45-46）

- 需求：如果 `Java` 出现在 **title** 里，希望这条结果**优先级翻倍/更高**。
- 语法：**字段名 + 插入符号 `^` + 提升因子**，例如 `title^3`（把 title 权重提到 3 倍）。

**Listing 2.11（p46，原样保留）**

```json
GET books/_search
{
  "query": {
    "multi_match": { #A We are searching through multiple fields
      "query": "Java",
      "fields": ["title^3","synopsis"]#B Caret followed by the boost number
    }
  }
}
```

**Listing 2.12：boost 后的结果（p46，分值变化）**

```json
{
  ...
  "hits" : [{
    ...
    "_score" : 1.0061301,#A the score was boosted by a factor of three
    "_source" : { "title" : "Effective Java", ... }
   },{
    ...
    "_score" : 0.90180784,
    "_source" : { "title" : "Head First Java", ... }
   }]
}
```

> [!note] boost 前后的分数对比（真实数值，务必记住）
> | 文档 | boost 前 | `title^3` boost 后 |
> |---|---|---|
> | Effective Java | **0.33537668** | **1.0061301** |
> | Head First Java | — | 0.90180784 |
>
> 结论：**加权提升了文档的分值 → 把它顶到列表更靠前的位置。**

##### 2.2.6 短语搜索（Search on a phrase，p46）

###### match_phrase（p46-47）

**Listing 2.13（p47，原样保留）**

```json
GET books/_search
{
  "query": {
    "match_phrase": {#A The match_phrase query expects a sequence of words
      "synopsis": "must-have book for every Java programmer"#B Our phrase
    }
  }
}
```

响应：命中《Effective Java》，`_score` = **7.300332**，其 `synopsis` 为 `"A must-have book for every Java programmer and Java ..."`。

###### HIGHLIGHTING THE RESULTS（结果高亮，p47-48）

- 场景：博客搜索时命中的词会被**着色/加阴影**显示（图 2.17，p47：在 ES 文档站搜 "match phrase" 的效果）。
- 做法：在请求体里加一个 **`highlight` 对象**，与 `query` 对象**同级**。

**Listing 2.14（p48，原样保留）**

```json
GET books/_search
{
  "query": {
    "match_phrase": {
      "synopsis": "must-have book for every Java programmer"
    }
  },
  "highlight": {#A The highlight object at the same level as query object
    "fields": {# B mention which fields we wish to have highlights
      "synopsis": {}
    }
  }
}
```

**高亮后的输出**（命中词被 **`<em>` HTML 标签**包裹）：

```json
"highlight" : {
  "synopsis" : [
  "A <em>must</em>-<em>have</em> <em>book</em> <em>for</em> <em>every</em> <em>Java</em>
<em>programmer</em> and Java aspirant.."]
}
```

###### PHRASES WITH MISSING WORDS（slop，p48-49）

- `match_phrase` 要求**完整短语、中间不缺词**。
- 但用户常会漏词：想搜 `"Elasticsearch in action"`，却输入 `"Elasticsearch action"`。
- 解法：给 `match_phrase` 加 **`slop`** 参数 —— **一个正整数，表示短语允许缺/错多少个词的位置**。

**Listing 2.15（p49，原样保留）**

```json
GET books/_search
{
  "query": {
    "match_phrase": {
      "synopsis": {
        "query": "must-have book every Java programmer",#A missing “for” word
        "slop": 1 #B The slop is set to 1, indicating one word is missing
      }
    }
  }
}
```

> [!warning] 原书笔误（如实标注）
> 本小节多处把 `match_phrase` 写成 **`match_prefix`**（如 p48 "we can rely on `match_prefix` for exact phrase search"、"The `match_prefix` query expects a full phrase"）。
> ES **并没有 `match_prefix` 这个查询**；结合上下文（讨论 slop、完整短语），**应为 `match_phrase`**。后文 "Let's come back to our match prefix query" 亦同。

###### MATCHING PHRASES WITH A PREFIX（match_phrase_prefix，p49）

- `match_phrase_prefix` 是 `match_phrase` 的变体：**除了按短语匹配，还把搜索词的最后一个词当作前缀来匹配**。
- 例：搜 `"Java co"` → 命中 **Java concurrency、Java collections、Java computing** 等（第二个词 `co` 是通配前缀）。

**Listing 2.16（p49，原样保留）**

```json
GET books/_search
{
  "query": {
    "match_phrase_prefix": {
      "title": "Java co"
    }
  }
}
```

> [!note] 补数据才能验证（原书 NOTE，p50）
> bulk 灌进去的数据集里**没有 Java Collections / Java Computing 这两本**，所以上面的查询只会返回《Java Concurrency in Practice》。
> 想验证就临时插两条只有 title 的文档：
> ```json
> PUT books/_doc/99
> { "title":"Java Collections Deep Dive" }
> PUT books/_doc/100
> { "title":"Java Computing World" }
> ```
> 作者也把这两条临时文档加进了 `kibana_scripts/ch1_getting_started.txt`。

##### 2.2.7 模糊查询（Fuzzy queries，p50-51）

- `fuzzy` query 用来纠正**一定程度的拼写错误**。
- 底层算法 = **Levenshtein 编辑距离**（后续章节详述）。

**Listing 2.17（p50，原样保留）**

```json
GET books/_search
{
  "query": {
    "fuzzy": {#A Fuzzy query to support spelling mistakes
      "title": {
        "value": "kava",#B The incorrectly spelt criteria
        "fuzziness": 1 #C Fuzziness 1 indicates one letter forgiveness
      }
    }
  }
}
```

- 设 `fuzziness=1`，因为我们预期**只需改一个字母（k → j）**即可匹配。
- 结果：返回 **8 本书**（这些书的 title 里都有 Java）：

```json
"hits" : {
  "total" : {
    "value" : 8,
    "relation" : "eq"
  }
  ...
}
```

> [!note] Fuzziness 与 Levenshtein 编辑距离（p51）
> **编辑距离** = 通过**单字符改动**把一个词变成另一个词的机制。
> 不只是**替换**，**插入（insert）和删除（delete）字符**也属于模糊匹配的范畴。
> 例：`kava` → `java` 只需替换一个字母，编辑距离 = 1。

##### 2.2.8 词项级查询（Term-level queries，p51）

> [!abstract] 结构化 vs 非结构化在 ES 内部的处理差异（必背）
> | | 非结构化（全文）字段 | 结构化字段（数字/日期/IP 等） |
> |---|---|---|
> | 是否被分析 | ✅ **会被 analyzed** | ❌ **原样存储（stored as is）** |
> | 是否分词 + 归一化 | ✅ 分词、加同义词、词根还原等 | ❌ **不分词、不归一化** |
> | 是否算分 | ✅ 有 `_score` | ❌ **输出是二元的**，**不产出相关性评分** |

**Listing 2.18：一篇示例书籍文档（p51，原样保留）**

```json
{
  "title" : "Effective Java",
  "author" : "Joshua Bloch",
  "synopsis" : "A must-have book for every Java programmer and Java, ...",
  "edition" : 3,
  "amazon_rating" : 4.7,
  "release_date" : "2017-12-27",
  ...
}
```

**动态类型推导（dynamic mapping）实例，p51-52**：

| 字段 | 值特征 | 被推导的类型 |
|---|---|---|
| `edition` | `3`（数值，非文本） | **`long`** |
| `amazon_rating` | `4.7`（有小数） | **`float`** |
| `release_date` | `"2017-12-27"`（**ISO8601 格式 yyyy-MM-dd**） | **`date`** |

###### FETCHING A PARTICULAR EDITION BOOK（term query，p52）

**Listing 2.19：取所有第 3 版的书（p52，原样保留）**

```json
GET books/_search
{
  "_source": ["title","edition"], #A Only two fields are returned
  "query": {
    "term": { #B Declare the query as a term level query
      "edition": { #C Provide the field and the value as search criteria
        "value": 3
      }
    }
  }
}
```

响应（只命中《Effective Java》）：

```json
"hits" : [{
  ...
  "_score" : 1.0,
  "_source" : { "title" : "Effective Java", "edition" : 3, ... }
}]
```

> [!note] 为什么 `_score` 恒为 **1.0**？
> 因为 **term-level 查询不关心相关性** —— 命中就是命中。所以统一给 1.0。
> 顺带注意本例还用了 **`"_source": ["title","edition"]`** 做**字段裁剪**（只回传两个字段）。

###### THE RANGE QUERY（范围查询，p52-53）

- 适用：**日期、数值**等其它属性 → 是搜索区间数据的利器。
- 例：凌晨 1 点到下午 1 点之间的航班；14-19 岁的青少年。

**Listing 2.20：评分在 4.5 到 5 星之间的书（p53，原样保留）**

```json
GET books/_search
{
  "query": {
    "range": { #A Range query declaration
      "amazon_rating": {#B Mention the range to match
        "gte": 4.5,#C gte - greater than or equal to
        "lte": 5 #D lte - less than or equal to
      }
    }
  }
}
```

| 范围参数 | 含义 |
|---|---|
| `gte` | **greater than or equal to**（≥） |
| `lte` | **less than or equal to**（≤） |
| `gt` | greater than（>） |
| `lt` | less than（<） |

结果：返回 3 本书（数据集中有 3 本评分 > 4.5）。

> [!tip] 词项级查询全家福（p53 提及，第 9 章展开）
> ES 提供一批 term-level 查询：**`terms`、`ids`、`exists`、`prefix`、`range`、`term`** 等。

#### 2.3 复合查询（Compound queries，p53）

> [!abstract] 概念
> **复合查询（compound query）** = 把若干**叶子查询（leaf query）**（即前面见过的 match / term / range 这类）组合起来，构造复杂而健壮的检索逻辑。

**五大复合查询（p53 清单）**：

1. **Boolean（`bool`）查询** ← **最常用**，本节主角
2. Constant score（`constant_score`）查询
3. Function score（`function_score`）
4. Boosting（`boosting`）查询
5. Disjunction max（`dis_max`）查询

##### 2.3.1 Boolean（bool）查询（p53-54）

**Listing 2.21：bool 查询的四种子句骨架（p54，原样保留）**

```json
GET books/_search
{
  "query": {
    "bool": {#A A bool query is a combination of conditional boolean clauses
      "must": [{ }],#B The criteria must match with the documents
      "must_not": [{ }],#C The criteria must-not match (no score contribution)
      "should": [{ }],#D The query should match
      "filter": [{ }]#E The query must match (no score contribution)
    }
  }
}
```

**Table 2.2：bool 子句对照表（p54，必背）**

| 子句 | 语义 | 是否贡献分数 |
|---|---|---|
| **`must`** | 条件**必须**匹配文档；**正向命中会拉高相关性分数**。可以塞进任意多个叶子查询 | ✅ **贡献** |
| **`must_not`** | 条件**必须不**匹配。运行在 **filter context** 下 | ❌ **不贡献** |
| **`should`** | **不强制**匹配；但**一旦匹配，就拉高分数** | ✅ **匹配时贡献** |
| **`filter`** | 与 must 一样**必须匹配**，唯一区别是**分数无关**。运行在 **filter context** 下 | ❌ **不贡献** |

> [!warning] 本书最重要的一张对比表：`must` vs `filter`
> 两者**语义上都是"必须匹配"**，区别只有一个：**`must` 参与算分，`filter` 不参与（走 filter context，可被缓存）**。
> 凡是"只用于收窄结果集、不关心相关性"的条件（如日期区间、版本、状态位），**一律放 `filter`** —— 这是 ES 性能优化的第一原则。

**本章要构造的复合需求（p54-55）**：

1. 作者是 **Joshua**
2. 评分 **> 4.7**
3. **2015 年之后**出版

作者采取**逐步叠加**的方式演示：先 must → 再 must_not → 再 should → 最后 filter。

##### 2.3.2 must 子句（p55-56）

**Listing 2.22（p55，原样保留）**

```json
GET books/_search
{
  "query": {
    "bool": { #A A boolean query
      "must": [{# A must clause - the documents must match to the criteria
          "match": {#A One of the queries - a match query
            "author": "Joshua Bloch"
          }
        }]
      }
   }
}
```

结果：返回**两本书** —— **《Effective Java》和《Java Concurrency in Practice》**（数据集中只有这两本是 Joshua Bloch 写的）。

> [!note] must 接受**数组**的意义
> `must` 的值是**数组**，意味着可以塞进**多个叶子查询**以构造更复杂的条件。

**Listing 2.23：must 里放两个叶子查询（p56，原样保留）**

```json
GET books/_search
{
  "query": {
    "bool": {
      "must": [{ #A Must query with two leaf queries
          "match": {#B A match query finding books authored by Joshua
            "author": "Joshua Bloch"
          }
        },
        {
          "match_phrase": {#C A second query searching for a phrase
            "synopsis": "best Java programming books"
          }
        }]
      }
  }
}
```

##### 2.3.3 must_not 子句（p56-57）

**需求**：Joshua Bloch 的书，**评分低于 4.7 的不要**（用 `must_not` + `range` 的 `lt`）。

**Listing 2.24（p56，原样保留）**

```json
GET books/_search
{
  "query": {
    "bool": {
      "must": [{ "match": { "author": "Joshua" } }],#A Must clause
      "must_not": [{ "range": { "amazon_rating": { "lt": 4.7}}}] #B A must_not clause with a range query
    }
  }
}
```

结果只剩 **《Effective Java》**（`_score` = **1.9459882**）；
《Java Concurrency in Practice》被剔除，因为**它的评分是 4.3 < 4.7**。

> [!warning] 原书提示
> "The scores you see here in this section are **indicative purposes only**"（本节分数仅作示意）—— 实际分数会随数据集、分片数、ES 版本变化。

##### 2.3.4 should 子句（p57）

**语义**：`should` 行为像 **OR**；匹配上就**加分**，**匹配不上也不会导致查询失败**。
一句话：**should 只影响分数，不影响结果集的有无。**

**Listing 2.25（p57，原样保留）**

```json
GET books/_search
{
  "query": {
    "bool": {
      "must": [{"match": {"author": "Joshua"}}],
      "must_not":[{"range":{"amazon_rating":{"lt":4.7}}}],
      "should": [{"match": {"tags": "Software"}}]
    }
}
```

| 阶段 | `_score` |
|---|---|
| 加 should 之前（Listing 2.24） | **1.9459882** |
| 加 should（tags = Software）之后 | **2.267993** |

> [!tip] 验证方法
> 把 `tags` 换成一个**匹配不到**的词（如 `"movies"`）再跑：
> **查询不会失败，但分数会退回原值** —— 这就证明了 should 只作用于打分。

##### 2.3.5 filter 子句（p57-58）

**需求**：排除 2015 年之前出版的书 → 加 `filter`。

**Listing 2.26（p58，原样保留）**

```json
GET books/_search
{
  "query": {
    "bool": {
      "must": [{"match": {"author": "Joshua"}}],
      "must_not":[{"range":{"amazon_rating":{"lt":4.7}}}],
      "should": [{"match": {"tags": "Software"}}],
      "filter":[{"range":{"release_date":{"gte": "2015-01-01"}}}]}
   }
}
```

> [!note] 关键观察
> 加了 filter 之后 **`_score` 仍然是 2.267993，一点没变** —— 因为 **filter 运行在 filter context 下，不影响分数**。
> 结果仅剩《Effective Java》（数据集中唯一满足全部三条子句的书）。

**Listing 2.27：filter 里再加一个 term 条件（第 3 版，p58，原样保留）**

```json
GET books/_search
{
  "query": {
    "bool": {
      "must": [{"match": {"author": "Joshua"}}],
      "must_not":[{"range":{"amazon_rating":{"lt":4.7}}}],
      "should": [{"match": {"tags": "Software"}}],
      "filter":[
        {"range":{"release_date":{"gte": "2015-01-01"}}},
        {"term": {"edition": 3}}
      ]}
   }
}
```

> [!tip] bool 的定位
> 原话：**"The bool query is a Swiss army knife search tool."**（bool 查询是搜索界的瑞士军刀。）
> 高级搜索章节（第 10 章）会大量展开。

#### 2.4 聚合（Aggregations，p58）

> [!abstract] 搜索 vs 聚合
> **搜索 = 在干草堆里找针**；**聚合 = 拉远视角，给数据做总结**（近一小时的服务端错误总数、第三季度的平均图书销量、按票房给电影分类……）。

**三类聚合（p58-59）**：

| 类别 | 说明 |
|---|---|
| **Metric aggregations** | `sum`、`min`、`max`、`average` 等**简单聚合**，对一组文档数据**产出单个聚合值** |
| **Bucket aggregations** | 把数据**按区间收进桶里**（按天、按年龄段……），用于构建**直方图、饼图等可视化** |
| **Pipeline aggregations** | **作用在其他聚合的输出之上** |

> [!note] 语法要点（p59）
> 1. 聚合**同样用 `_search` 端点**（和搜索一个端点）。
> 2. 请求体里用 **`aggs`**（`aggregations` 的缩写）对象**替代** `query` 对象。
> 3. **可以在一个查询里同时使用 `query` 和 `aggs`** —— 这才是 ES 真正的威力（先筛选再聚合）。

**切换数据集：COVID 数据（p59）**

新增一个 **covid 索引**，收录 **top 10 国家**的新冠数据。数据文件：**`covid-26march2021.txt`**（GitHub 仓库）。

**Listing 2.28（p59，原样保留）**

```json
POST covid/_bulk
{"index":{}}
{"country":"USA","date":"2021-03-26","deaths":561142,"recovered":23275268}
{"index":{}}
{"country":"Brazil","date":"2021-03-26","deaths":307326,"recovered":10824095}
...
```

> [!note] `{"index":{}}` 的含义
> 因为**我们不关心每篇文档的 ID**，所以让系统**自动生成随机 ID** —— index action 里的索引名和 ID 都留空。

##### 2.4.1 Metrics（指标聚合，p59）

> [!info] 建议复习原书图表：第 60 页 - 图 2.18（Query DSL 聚合语法）
> 一句话概括：该图展示 **聚合查询与搜索查询用的是同一套 Query DSL 语法**，唯一区别是根节点从 `query` 换成 **`aggs`**，`aggs` 下再挂用户自定义的报表名与具体指标（如 `avg` 作用于 `amazon_rating`）；
> 核心结论是**聚合不是另一套语言，就是 Query DSL 的另一种用法**，可以和学习搜索的成本复用。

###### FINDING OUT THE TOTAL NUMBER OF CRITICAL PATIENTS（sum metric，p60）

**Listing 2.29（p60，原样保留）**

```json
GET covid/_search
{
  "aggs": { #A Writing an aggregation query
    "critical_patients": { #B User defined query output name
      "sum": {#C The sum metric - sum of all the critical patients
        "field": "critical" #D The field on which the aggregation is applied
      }
    }
  }
}
```

响应：

```json
"aggregations" : {
  "critical_patients" : {
    "value" : 88090.0
  }
}
```

> [!warning] 必须记住的实操细节：用 `size: 0` 压制文档
> **如果没显式要求，响应里会带上全部命中的文档**（白白浪费带宽）。
> 在**根级别**加 **`"size": 0`** 即可让响应不再包含文档：
> ```json
> GET covid/_search
> {
>   "size": 0,
>   "aggs": { ... }
> }
> ```

###### USING OTHER METRICS（max / min / avg / stats / extended_stats，p61-62）

**Listing 2.30：max metric（p61，原样保留）**

```json
GET covid/_search
{
  "size": 0,
  "aggs": {
    "max_deaths": {
      "max": {
        "field": "deaths"
      }
    }
  }
}
```

响应：`"max_deaths" : { "value" : 561142.0 }`（即美国的死亡数，10 国中最高）。

**Listing 2.31：stats 一次拿到全部核心统计量（p62，原样保留）**

```json
GET covid/_search
{
  "size": 0,
  "aggs": {
    "all_stats": {
      "stats": { #A stats query returns all five core metrics in one go
        "field": "deaths"
      }
    }
  }
}
```

响应：

```json
"aggregations" : {
  "all_stats" : {
    "count" : 20,
    "min" : 30772.0,
    "max" : 561142.0,
    "avg" : 163689.1,
    "sum" : 3273782.0
  }
}
```

| 指标 | 什么时候用 |
|---|---|
| `sum` / `min` / `max` / `avg` | 单一统计量 |
| **`stats`** | **一次返回 count / min / max / avg / sum 五项核心指标** |
| **`extended_stats`** | 在 stats 之上再给 **variance（方差）、std deviation（标准差）** 等更多统计量（书里留作练习） |

> [!warning] 原书数据自相矛盾（如实标注）
> - p59 说 `_bulk` 会往 covid 索引灌 **10 个文档**（"index 10 documents"，数据文件也叫 "top 10 countries"）；
> - 但 p62 的 stats 响应里 **`"count" : 20`**。
> **两处数字对不上**（10 vs 20），原稿未作说明。笔记照抄原始数值，不代为圆场。

##### 2.4.2 Bucketing（分桶聚合，p62）

- 分桶 = **把数据按组/桶切开**：成年人按年龄档（20-、31-40、41-50）、电影按评分、每月新建房屋数……
- ES **开箱提供至少两打（two dozen）聚合**，每种都有自己的分桶策略；**并且支持在主桶下嵌套子聚合**。

###### HISTOGRAM BUCKETS（直方图分桶，p62-63）

**Listing 2.32：按每 2500 个重症患者一档对国家分桶（p63，原样保留）**

```json
GET covid/_search
{
  "size": 0,
  "aggs": {
    "critical_patients_as_histogram": {#A The user-defined name of the report
      "histogram": {#B The type of the bucketing aggregation - histogram
        "field": "critical",#C The field the aggregation applied on
        "interval": 2500#D The bucket interval
      }
    }
  }
}
```

响应：

```json
"aggregations" : {
  "critical_patients_as_histogram" : {
    "buckets" : [{
       "key" : 0.0,
       "doc_count" : 8
     },
     {
       "key" : 2500.0,
       "doc_count" : 6
     },
     {
       "key" : 5000.0,
       "doc_count" : 0
     },
     {
       "key" : 7500.0,
       "doc_count" : 6
      }]
  }
}
```

> [!warning] 原书正文与数据不符（如实标注）
> 正文 p63 写："The first bucket has **four** documents (countries)... The second bucket has **three** countries..."
> 但**同一页的响应 JSON 里 `doc_count` 分别是 8 和 6**。
> **正文描述与代码块数字不一致**，此处以代码块为准。

> [!note] histogram 要点
> - `interval` 决定**桶宽**（本例 2500）；
> - **空桶也会返回**（`key: 5000.0, doc_count: 0`）—— 这是 histogram 与 range 行为上的显著差异，画图时要注意。

###### RANGE BUCKETS（自定义区间分桶，p63-64）

**Listing 2.33：按自定义区间统计死亡人数（p64，原样保留）**

```json
GET covid/_search
{
  "size": 0,
  "aggs": {
    "range_countries": {
      "range": { #A The range bucketing aggregation
        "field": "deaths", #B Field on which we apply the agg
        "ranges": [#C Define the custom ranges
          {"to": 60000},
          {"from": 60000,"to": 70000},
          {"from": 70000,"to": 80000},
          {"from": 80000,"to": 120000}
        ]
      }
    }
  }
}
```

响应：

```json
"aggregations" : {
  "range_countries" : {
    "buckets" : [{
      "key" : "*-60000.0",
      "to" : 60000.0,
      "doc_count" : 2
    },{
      "key" : "60000.0-70000.0",
      "from" : 60000.0,
      "to" : 70000.0,
      "doc_count" : 0
    },{
      "key" : "70000.0-80000.0",
      "from" : 70000.0,
      "to" : 80000.0,
      "doc_count" : 4
    },{
      "key" : "80000.0-120000.0",
      "from" : 80000.0,
      "to" : 120000.0,
      "doc_count" : 6
    }]
  }
}
```

| 对比项 | `histogram` | `range` |
|---|---|---|
| 分桶依据 | **固定 `interval` 步长**，自动生成等宽桶 | **手动 `ranges` 数组**，区间可不等宽 |
| 区间边界 | 隐含（由 interval 推导） | 显式 `from` / `to`（**左闭右开**语义，`from` 含、`to` 不含） |
| 空桶 | **会返回** `doc_count: 0` 的桶 | 也会返回（本例 `60000-70000` = 0） |
| 适用场景 | 数值分布均匀、想看分布形状 | 业务上有明确分段（如"低/中/高危"） |

> [!note] 过渡到下一章（p65）
> 本章只是**浅尝辄止（barely scratched the surface）**。下一章讲 **Elasticsearch 的架构、搜索的机理、以及它的各个活动部件**。

#### 2.5 小结（p65）

- ES 提供一组**文档 API** 用于索引数据；**Kibana 的 DevTools 控制台**帮我们编写这些索引请求并持久化。
- 用单文档 API 检索文档：**对索引 + ID 发 GET**（`GET <index_name>/_doc/<ID>`）。
- 已知文档 ID 想一次取多篇 → 用 **`ids` query**。
- ES 暴露**广泛的搜索 API**，从基础到高级：
  - **全文查询（full-text queries）**：在**非结构化数据**中找**相关**文档；
  - **词项查询（term queries）**：在**数字、日期等结构化数据**中筛出匹配项。

> [!question] 第 2 章自测
> 1. `PUT books/_doc/1` 这个请求由哪五部分组成？`_doc` 为什么取代了原来的 type？
> 2. 取单文档、取多文档（按 ID）、取全部文档分别用什么 API/查询？只想拿 `_source` 不要元数据怎么改？
> 3. `match` 查询默认在多词之间插的是什么运算符？如何改成精确匹配？
> 4. 为什么 `prefix` 查询的值必须小写，而 `match` 不用？
> 5. `title^3` 是什么意思？《Effective Java》在 boost 前后的 `_score` 各是多少？
> 6. `fuzziness: 1` 背后的算法叫什么？它支持哪三种字符操作？
> 7. 结构化字段与非结构化字段在 ES 内部处理上的根本差异是什么？term 查询的 `_score` 为什么是 1.0？
> 8. bool 的四个子句中，哪两个**不参与算分**？`must` 与 `filter` 的区别是什么？
> 9. 三类聚合分别作用在什么之上？为什么聚合查询常要加 `"size": 0`？
> 10. `histogram` 与 `range` 分桶的差别？

---

## 第二篇 架构与数据组织（第 3 章）

### 第 3 章 Architecture（p66）

> [!abstract] 本章主线
> 为什么要学架构？作者给了四个真实动机：**① 排查"为什么搜出来的结果不对"；② 排查数据指数增长后的性能退化/内存问题；③ 为接入另一国语言做自定义 analyzer；④ 微调查询或搭建多集群农场。**
> 本章覆盖五大主题：**高层架构与构建块 → 搜索与索引机制 → **倒排索引**如何工作 → **相关性评分**与相似度算法 → 路由算法**。
> 本章代码仓库：https://github.com/madhusudhankonda/elasticsearch-in-action/wiki/Ch-3:-Architecture

#### 3.1 万英尺高空概览（A 10,000 foot overview，p67）

| 属性 | 说明 |
|---|---|
| 形态 | **服务端应用**，可跑在个人 PC 到服务器农场，服务 GB 到 PB 级数据 |
| 语言 | **Java** |
| 底座 | **Apache Lucene**（高性能 Java 全文检索库） |
| Lucene 的局限 | 它是**库不是应用** —— 不能下载安装即用，必须通过编程接口自行集成 |
| ES 做了什么 | **把 Lucene 包成核心全文检索库，构建出一个分布式、可扩展的服务端应用**，且**语言无关** |
| 不止全文检索 | 已成长为带**聚合与分析**的流行引擎，服务应用监控、日志分析、web 搜索、安全事件采集、机器学习等用例 |
| 首要目标 | **性能、可扩展、可分布式（distributability）、速度** |

> [!tip] 一句话定位
> **Elasticsearch = Lucene（检索能力）+ 分布式/RESTful（工程封装）+ 聚合分析（扩展能力）。**

##### 3.1.1 Data in（数据进来，p67-68）

> [!info] 建议复习原书图表：第 68 页 - 图 3.1（Priming Elasticsearch with data）
> 一句话概括：数据从**数据库、文件存储、事件源**三类来源汇入 ES；
> 核心结论是 **ES 几乎从不作为"权威记录系统（system of record）"，它的数据总要由外部源通过 ETL/Beats/流式管道灌进来**。

**三类数据源**：

| 来源 | 说明 | 工具 |
|---|---|---|
| **Database** | 应用通常把数据存在数据库里作为**权威记录系统**。可以**批量或近实时**地把数据取出来灌给 ES。<br>⚠️ **数据库里的数据形状往往不是 ES 期望的形状**，所以需要 **ETL 工具（如 Logstash）** 先**转换并富化**再索引 | Logstash 等 ETL |
| **Filestore** | 应用周期性吐出大量日志，常存在 **AWS S3** 等云上位置 | **Filebeat** 或 **Logstash** |
| **Applications** | Twitter、报价/行情引擎这类**直接发出事件流**的应用 | **Logstash**，或自建**实时流库**把数据发布到 ES |

- 典型做法：组织用 **ETL 工具**把数据运进 ES。
- 期望：**数据一旦进入 ES 存储，就能很快被检索到**。

##### 3.1.2 Processing the data（数据处理，p69）

**Listing 3.1：一篇新闻文章的 JSON 文档（p69，原样保留）**

```json
{
  "title":"Is Remote Working the New Norm?",
  "author":"John Doe",
  "synopsis":"Covid changed lives. It changed the way we work..",
  "publish_date":"2021-01-01",
  "number_of_words":3500
}
```

###### COLLECTING THE DATA（p69）

- ES 按**数据类型**创建一组"桶"来收纳数据：新闻文章进名为 **`news`** 的桶 —— 在 ES 行话里，这个桶叫 **索引（index）**。
- 某一类型（cars、trades、students）的**所有文档都进各自的索引**。
- **索引 = 文档的逻辑集合（logical collection of documents）**。

> [!note] 索引 ≈ 数据库中的表（原书 NOTE，p69）
> | 关系数据库 | Elasticsearch |
> |---|---|
> | **table（表）** | **index（索引）** |
> | 物理的、真实的表结构 | **逻辑的**文档集合，**由 shards（分片）支撑** |

###### **映射**（Mapping）与类型推导（p69）

**Mapping = schema 定义**：告诉 ES 该如何处理我们的数据字段。通过 mapping 这个过程，**JSON 数据类型被转换成 ES 相应的数据类型**。

| 字段（Listing 3.1） | 类型 |
|---|---|
| `title`、`synopsis` | **text（文本）** |
| `publish_date` | **date** |
| `number_of_words` | **numeric** |

**索引期处理流程（p69）**：
ES **逐字段（field-by-field）分析**进入的数据 → 按 mapping 定义用高级算法分析每个字段 → 存进高效的数据结构，使数据处于"可被搜索和分析"的形态。
其中**全文字段**还要额外走一个叫 **文本分析（text analysis）** 的过程 —— **这是 Elasticsearch 这类现代搜索引擎的心脏与灵魂**。

###### ANALYZING THE DATA（文本分析，p69-71）

**两个基本过程：分词（tokenization）+ 归一化（normalization）**。

**Table 3.1：分词前后对比（p70，原样保留）**

| | 内容 |
|---|---|
| **Untokenized String（分词前）** | `Covid changed our lives. It changed the way we work..` |
| **Tokenized String（分词后）** | `[Covid,changed,our,lives,it,changed,the,way,we,work]` |

> [!note] 为什么要分词？
> 如果文本被**原样（as is）塞进去**，根本没法匹配搜索条件。只有切成词元，搜 `Covid` 和 `work` 才能命中这篇文档。

**分词器不止按空格切**（p70）：还可以按**数字、非字母、停用词**等规则提取词元。

**为什么要归一化（normalization）**：

- 分词阶段 **ES 只是把词元存下来，并不增强它们**。
- 用户可能输入各种变体：
  - `How did Corona changed our way of working`
  - `How did Covid effect work`
  - `Covid effects on working lives`
- 用户敲 `Corona` 时，我们应当**推断**他想搜的是 `Covid` —— **没有经过富化的词元做不到这一点**。

**归一化做什么**：把词元**还原成词根（stemming）**或**生成同义词（synonyms）**，围绕词元构建额外数据：

| 例子 | 归一化产出 |
|---|---|
| `lives` | 词干化 → `life` |
| `covid` | 词干化 → `corona`、`coronavirus`、`sars` |
| `work` | 同义词 → `working`、`office work`、`employment`、`job` |

> [!info] 建议复习原书图表：第 71 页 - 图 3.2（Google 搜 "where can I get immunization for covid" 的返回）
> 一句话概括：搜 `immunization` 结果大量返回 **vaccine** 相关内容；
> 核心结论是 **词元、词根、同义词会被一并存进 **倒排索引**，因此"搜 A 出 B"是数据结构层面被设计出来的能力，而不是玄学**。
> 书里举例：`vaccine` 会被分析并存成 `vaccination / vaccinated / immunization / immune / inoculation / booster jab` 等一系列词根与同义词。

**时间承诺（p71）**：文本分析、持久化、数据复制等动作**通常在几分之一秒内完成**，所以**数据被索引后不到 1 秒即可消费** —— 这是 ES 承诺的 **SLA**。

##### 3.1.3 Data out（数据出去，p71-72）

- 搜索（search）**取回匹配查询的数据**；分析（analytics）**汇总数据形成统计摘要**。
- 另外，如果**手头有文档 ID**，也可以直接取单篇文档 —— 这不属于搜索。

> [!warning] 极重要：查询也要过分析器（p71-72）
> 当字段是**全文字段**时，**查询本身也要经历与索引时相同的分析阶段**（tokenize + normalize），且**用的是与该字段关联的同一个 analyzer**。
> 例：**某字段配了法语 analyzer，那么搜索阶段也会用这个法语 analyzer**。
> **这保证了"索引时写进倒排索引的词"与"搜索时拿来匹配的词"是同一套形式** —— 这是"能搜到"的前提。
> 反过来说：**查询与索引用了不同的 analyzer，是"明明有这个词却搜不到"的头号原因。**

#### 3.2 构建块（The building blocks，p72）

四大构建块：**documents（文档）、indices（索引）、shards（分片）、replicas（副本）**。

##### 3.2.1 Document（p72）

- **文档 = ES 索引并存储的基本信息单元**；文档的每个字段都会被单独分析，以便快速搜索和分析。
- ES 期望 **JSON 格式**；JSON 是**人类可读**、**key-value 对**的简单格式。
- 我们通过 **RESTful API** 把查询作为 **JSON 对象**发给 ES；ES **序列化**这些 JSON 文档，分析后存进它的**分布式文档存储**。

###### PARSING THE DOCUMENT DATA（p72-73，图 3.3：student 的 JSON 文档）

| 要点 | 说明 |
|---|---|
| 结构 | **name 字段永远是带引号的字符串**；**值遵循 JSON 数据类型**（int、string、boolean 等） |
| 嵌套 | 内层对象可以用 JSON 支持的**嵌套对象**表示（如 student 文档里的 `address` 字段） |
| **日期** | ⚠️ **JSON 没有日期类型**。行业惯例是**用字符串表示日期时间，最好用 ISO 8601 格式**：`yyyy-MM-dd`，带时间则 `yyyy-MM-ddThh:mm:ss`。ES 再按 schema 定义去解析这个字符串化的日期 |

- ES 用 **JSON parser** 把数据**反序列化（unmarshall）**成合适的类型，依据是该索引上的 **mapping 规则**。
- **每个索引都有一套 mapping 规则**，在文档被索引或查询被执行时应用。
- ES **支持嵌套数据结构**（顶层对象包下一层对象，再包一层……）。

###### RELATIONAL DATABASE ANALOGY（与关系数据库类比，p73-74，图 3.4）

| 关系数据库 | Elasticsearch |
|---|---|
| STUDENT 表 + ADDRESS 表，通过外键 `ADDRESS_ID` **关联** | **ES 没有关系（relationships）的概念** —— 整个 student 文档**存进单个索引**，内层对象 `address` 与主干字段**在同一个索引里** |
| 数据被**规范化（normalized）**成多张表 | 数据被**反规范化（denormalized）**，以换取**快速的搜索与检索** |

> [!warning] 选型红线（原书 NOTE，p74）
> 虽然 ES **可以在一定程度上创建 parent-child（父子）关系**，但**会带来潜在瓶颈与性能退化**。
> **如果你的数据本质上是关系型的，也许 Elasticsearch 并不是正确的解决方案。**

- 与关系数据库**必须先建表 schema**相反，ES（像其它 NoSQL 一样）**允许不预定义 schema 就插入文档** —— **测试和开发时很顺手，生产环境可能是个真问题**。

###### DOCUMENT OPERATION APIS（p74-75）

| API 类别 | 说明 |
|---|---|
| **Single document APIs** | 逐个对单篇文档执行动作，类似 **CRUD**（create/read/update/delete）：get、index、delete、update |
| **Multiple document APIs** | 一次操作多篇：用**单条查询**删除/更新多篇、**批量索引（bulk index）**、以及**从源索引 reindex 到目标索引** |

（详见第 5 章 Working with Documents。）

##### 3.2.2 Removal of types（类型的移除，p75-76）

> 为什么单独讲 types？作者原话：**types 虽已在 8.x 被彻底移除，但迟早会撞上并让人困惑**，尤其是接触 **5.x 及更早**版本时。

**背景**：我们持久化的数据有特定形状 —— movie 文档有 movie 的属性，car 文档有 car 的属性。本质上就是"把 Movie 类型的文档索引进 movies 索引"。

| 版本 | 行为 |
|---|---|
| **5.x 之前** | **允许在一个索引里放多种类型的文档**。例：cars 索引里可以有 `Cars`、`PerformanceCars`、`CarItems`、`CarSales`、`DealerShowRooms`、`UsedCars`，甚至 `Customers`、`Orders` |
| **6.0 起** | **每个索引只能有一个类型**。索引 car 文档时仍需"索引名 + 类型"，如 `PUT cars/car/1` |
| **7.0.0 起** | API 升级：**建议改用 `_doc` 作为端点**。文档类型被**默认文档类型 `_doc`** 取代，后来 `_doc` 作为**永久端点固定进 URL** → `PUT cars/_doc/1` |
| **8.x** | 类型**被彻底移除**（图 3.5，p76：仍用 type 会**抛出 warning**，提示使用 typeless 端点） |

> [!warning] 为什么必须移除 types？（核心机制，必背）
> 在数据库里，**表中的列彼此独立**；但**在 ES 里不是这样** —— 不同 type 的字段**都存在于同一个索引中**。
> 后果：**某个 type 里是 `text` 的字段，在另一个 type 里就不能是 `date`**。
> 根因：**Lucene 是在索引级别（index level）管理字段类型的**，所以**同一个索引里不可能声明两个同名但数据类型不同的字段**。

> [!tip] 建模原则（p76）
> 除非有强理由，**始终让每个索引只承载一种数据形状** —— **索引文档时，文档与索引是一对一映射**。本书全程遵循此原则。

##### 3.2.3 Index（p76-78）

- **索引 = 文档的逻辑集合**，是存放文档的"容器/文件柜"，**但它不是物理存储位置，只是逻辑分组**。
- 索引**由 shards（分片）组成/支撑**。
- 技术上**一个索引可以容纳任意数量的文档**（但**只有一种文档类型**）→ 所以**最好找到适合自身需求的最优大小**。
- 每个索引**可以存在于单个节点，也可以分布在集群的多个节点上**。

> [!info] 建议复习原书图表：第 77 页 - 图 3.6（cars 索引跨三个节点的分片/副本分布）
> 一句话概括：cars 索引由 **3 个分片**组成（每节点一个），**每个分片 2 个副本**，副本分布在另外两个节点上；
> 核心结论是 **索引是逻辑的，分片才是物理的 —— 一份文档会被存成"1 主 + N 副"的多份拷贝**，容量规划必须按副本倍数算。

> [!warning] 原书图注与正文不一致（如实标注）
> - p76-77 正文：`cars` 索引由 **three shards** 组成，且**每分片 2 个副本**，因此**每篇文档存 3 份**；
> - 但 p77 图 3.6 的**图注**写的是 "An index designed with **one shard and one replica** distributed across three nodes"。
> **正文（3 shards + 2 replicas）与图注（1 shard + 1 replica）矛盾**，笔记以正文为准并保留两种表述。

**Shard（分片）的定义（p76-77）**：

- **分片是 Apache Lucene 的物理实例**，是幕后把数据搬进/搬出存储的"苦力（workhorses）"。
- 换句话说：**分片负责数据的物理存储与检索**。
- **默认新建的索引 = 1 个分片 + 1 个副本**；分片数与副本数**都可以按数据规模需要配置与定制**。

**主分片 vs 副本分片（p77）**：

| | Primary shard（主分片） | Replica shard（副本） |
|---|---|---|
| 内容 | 持有**原始文档** | **主分片的拷贝** |
| 数量 | 由索引设置决定（**创建后不可改**） | **每个分片可以有 1 个或多个副本，也可以没有** |
| 作用 | 承载数据 | **冗余 + 加速搜索查询**（还能分担读负载） |
| 生产建议 | — | **生产环境一定建多个副本；0 副本的设计不适合生产** |

**索引的三大属性（p78）**：

| 属性 | 作用 | 可否动态修改 |
|---|---|---|
| **mappings** | 定义 schema | — |
| **settings** | 配置**分片与副本** | **副本数可以动态改**；**分片数在索引运行期间不可改** |
| **aliases** | 给单个或一组索引起**别名** | — |

> [!tip] 最佳实践（p78）
> **应当为索引创建模板（templates）**，这样任何新建索引都会**从模板继承配置**。
> 索引相关 API（创建/删除、改设置、关闭/打开、reindex 等）在第 6 章 Indexing Operations 展开。

##### 3.2.4 Data streams（数据流，p78-80）

**问题背景**：普通索引（movies、movie_reviews 等）长期累积数据，数据量大了就加索引来容纳 —— 这类数据**不需要按小时/天/月周期性滚动**。
但**时序数据（time series data）**不一样。

**图 3.7（p78）：apache web server 日志文件** —— 日志持续写入当天的日志文件，每条日志带**时间戳**；**午夜**时文件按日期戳**备份**，并为新的一天**创建新文件**；日志框架在日切时**自动发起 rollover**。

**三个难题**：
1. 需要**周期性滚动索引**（每天午夜）；
2. 不能让客户端去查一堆滚动索引，而要**指向一个"母索引"**；
3. 解决方案 = **别名（alias）**。

> [!note] ALIAS 定义（原书侧栏，p79）
> **别名 = 针对单个或多个索引设置的替代名称。**
> 对多个索引做搜索的理想方式就是**建一个指向多个索引的别名**（第 6 章 Indexing Operations 详述）。
> **搜别名 = 搜这个别名背后的所有索引。**

###### TIME SERIES DATA（p79）

| 要点 | 说明 |
|---|---|
| **data stream 是什么** | 让 ES **把数据放在多个索引里，但对外作为单一资源**提供搜索与分析访问 |
| 适用数据 | **绑定在日期/时间轴上**的数据：**日志、自动驾驶汽车事件、城市污染水平**等 |
| 内部实现 | 每个 data stream 背后**每个时间点都有一组索引**；这些索引**由 ES 自动生成且是隐藏的** |
| **本质** | **data stream 无非就是背后那组时序滚动隐藏索引的一个 alias** |
| **读 vs 写** | **搜索/读请求会横跨 data stream 的所有后备隐藏索引**；**索引（写）请求只会定向到"当前的新索引"** |
| 创建方式 | **通过一个匹配的索引模板（indexing template）创建**。模板是创建索引等资源的**蓝图（blueprint）**，含 settings 与配置值；**从模板创建的索引会继承模板里的设置** |

> [!info] 建议复习原书图表：第 79 页 - 图 3.8（电商订单日志的 data stream）
> 一句话概括：订单 data stream 每天自动生成一个隐藏的备份索引；
> 核心结论是 **data stream 把"写只写当前索引、读扫全部历史索引"这件事封装成了对一个名字的操作** —— 这正是 **索引生命周期**（ILM）与时间分片策略的基础。

##### 3.2.5 Shards and replicas（p80-87）

**分片的职责（p80）**：持有数据、**创建支持性数据结构（如 **倒排索引**）**、管理查询、分析数据。
它们是 **Apache Lucene 的实例**，**在索引创建时分配给索引**。

**Lucene 的索引机制（图 3.9，p80）**：

```
文档 → shard 上的 in-memory buffer（内存缓冲）
     → writable segments（可写段）
     → merge（合并）
     → finalize 到底层文件系统存储
```

- 分片**创建不可变的文件段（immutable file segments）**来把文档落到**持久化文件系统**上。
- 分片**跨集群分布**以保证**可用性与故障转移（failover）**。

> [!warning] 硬约束（p80）
> **索引一旦投入运行，就不能再做分片的重新分配（reallocation）**，因为这**会让索引里的现有数据失效**。

**副本的价值（p81）**：
- 提供**冗余与高可用**；
- **通过服务读请求**，在高峰期**分摊读负载**；
- ⚠️ **副本绝不能与主分片放在同一个节点上** —— 否则节点一崩，主分片和副本一起丢，**冗余就失去意义了**。

> [!note] Cluster 与 Node（原书 NOTE，p81）
> **Cluster = 节点的集合**；**Node = 一个 Elasticsearch 服务器实例**。
> 在本机启动一个 ES 服务器 = 创建一个 node；这个 node **默认会加入一个集群**；因为集群只有它一个节点，所以叫 **single node cluster（单节点集群）**。
> 再启动更多服务器实例，**只要设置正确，它们就会加入这个集群**。

###### DISTRIBUTION OF SHARDS AND REPLICAS（分片如何分布，p81-84）

以索引 **`virus_mutations`**（存冠状病毒变异数据）配置为 **3 个分片**为例：

| 阶段 | 发生了什么 | 集群状态 |
|---|---|---|
| ① 刚启动 Node A | 索引的分片**还没全部创建出来**（服务器刚起来的瞬态） | 🔴 **RED**（系统不健康）图 3.10 |
| ② Node A 就绪 | 按设置**在这个节点上创建 3 个分片**；Node A 默认加入一个**新建的单节点集群**。**索引和搜索可以立刻开始**。**还没有副本** | 🟡 **YELLOW**（图 3.11） |
| ③ 启动 Node B 并加入集群 | **shard 2 与 shard 3 从 Node A 移除并移到 Node B**，数据跨集群重新分布 | 🟡 **YELLOW**（图 3.12：分片已均衡，副本未分配） |
| ④ 副本实例化 | 为每个分片创建克隆并复制数据。**replica 1 是 shard 1 的拷贝，但创建在 Node B 上**；replica 2 / replica 3 分别对应 shard 2 / shard 3（在 Node B），**其副本建在 Node A** | 🟢 **GREEN**（图 3.13） |

> [!tip] 集群健康端点（p83）
> **`GET _cluster/health`** —— 拉取集群详情：**集群名、集群状态、分片数与副本数**等。

###### HEALTH STATUS OF A CLUSTER（三色健康状态，p84-85）

> [!info] 建议复习原书图表：第 84 页 - 图 3.14（红绿灯式健康指示板）
> 一句话概括：ES 用**红/黄/绿三色信号灯**表示任意时刻的集群健康；
> 核心结论是 **红色=数据不可用（分片未分配）、黄色=数据可用但无冗余（副本未分配）、绿色=主副全部分配** —— 排障时先看这个颜色。

| 颜色 | 含义 | 典型场景 |
|---|---|---|
| 🔴 **Red** | **分片尚未分配**，因此**并非所有数据都可用于查询** | 集群**启动过程中**，分片处于瞬态 |
| 🟡 **Yellow** | **副本尚未分配**，但**所有主分片都已分配并在工作** | 承载副本的节点**崩了或刚起来** |
| 🟢 **Green** | **所有分片与副本都已分配并按预期服务** | 正常状态 |

###### REBALANCING SHARDS（再平衡，p85-86，图 3.16）

**Node A 崩溃会发生什么**：
1. ES **重新调整分片**：把 **replica 1 提升（promote）为 shard 1**（因为 replica 1 就是 shard 1 的拷贝）；
2. 此时 **Node B 成为集群里唯一节点，持有 3 个分片**；
3. 因为**副本不在了，集群状态变为 🟡 YELLOW**；
4. 运维把 Node A 拉起来后，**分片会重新平衡与重分配，副本重新实例化**，系统**努力回到 GREEN**。

> [!note] 结论（p86）
> **ES 会自己管理这类灾难**，必要时**以最小资源维持运行以避免停机**，这一切**都在幕后发生，我们不必操心运维头疼事**。

###### SHARD SIZING（分片容量规划，p86-87）

| 建议来源 | 具体数值 |
|---|---|
| **业界最佳实践** | **单个分片不超过 50 GB** |
| 作者见过的极端 | 分片大到 **400 GB** |
| **GitHub 的实例** | 索引分布在 **128 个分片**上，**每个 120 GB** |
| **作者个人建议** | **保持在 25 GB ~ 40 GB**（同时**把节点的 heap 内存记在心里**） |
| 例子 | 若 movies 索引将来会到 **500 GB**，建议**分散到 10 ~ 20 个分片** |

**第二个参数：heap 内存**
- 每个 ES 实例都可以根据可用内存**调整 heap**。
- **作者建议：每 1 GB heap 内存最多承载 20 个分片**。
- **ES 默认以 1 GB 内存实例化**；可编辑安装目录 **`config` 目录下的 `jvm.options` 文件**修改。
- 具体是调 JVM 的 **`Xms` 和 `Xmx`** 两个属性。

> [!warning] 分片数不可修改 + 路由公式（原书侧栏，p86-87，必背）
> **索引创建并投入运行后，分片数就不能改了。**
> - 新建索引时 **ES 默认分配 1 分片 + 1 副本**（**7 版本之前默认是 5 分片 + 1 副本**）。
> - **分片数如同刻在石头上**；但**副本数可以在索引生命周期中通过 index settings API 改**。
> - 原因：**文档落在哪个分片由路由算法决定**：
>   ```
>   shard_number = hash(document_id) % number_of_primary_shards
>   ```
> - **因为该算法直接依赖分片数量**，运行中改分片数会**改变现有文档的位置并破坏它**，进而**危及倒排索引与检索过程**。
> - **唯一出路：re-index（重建索引）** —— 通过 reindex 才能改分片设置。

##### 3.2.6 Nodes and clusters（p87-94）

- 启动 ES = 启动一个 **node（节点）**；每个节点**承载一组分片与副本**（即 Lucene 实例）。
- **索引（逻辑集合）就创建在这些分片和副本之上**（图 3.17，p88：单节点集群）。

###### SINGLE NODE CLUSTER（p87-88）

- 首次启动一个节点 → ES 组建一个新集群，通常叫 **single-node cluster**。
- **开发用单节点集群够用，但远不是生产级配置**。
- 在生产环境里，常见**数据节点农场构成（一个或多个）集群**。
- **在同一网络里再启动一个节点，只要 `cluster.name` 属性指向该单节点集群，新节点就会加入已有集群**。

> [!note] `cluster.name`（原书 NOTE，p88）
> 配置文件 **`<INSTALL_DIR>/config/elasticsearch.yml`** 里的 **`cluster.name`** 属性**决定集群名**。
> 这是**极其重要的属性** —— **所有同名节点会聚到一起形成集群**。例如想要 **100 节点的集群，这 100 个节点的 `cluster.name` 必须相同**。
> 开箱默认集群名是 **`elasticsearch`**；**最佳实践是配置一个唯一的集群名**。

> [!warning] 原书自相矛盾（如实标注，p88）
> p88 原文："The cluster can be ramped up by **scaling up (horizontal scaling)** or **scaling out (vertical scaling)**."
> 这与本书 p11 的定义**正好相反**（p11：horizontal scaling = scaling **out**；vertical scaling = scaling **up**）。
> 两处必有一处笔误，**以 p11 的定义为准**：横向 = scale out（加机器），纵向 = scale up（堆配置）。

###### 加节点的好处（p88-89，图 3.18）

- 加更多节点 → **带来冗余、让系统容错**，同时**带来巨大的性能收益**，并且**为副本腾出更多空间**。
- 但**分片数在运行期不能改**，那加节点对分片有什么好处？答：**数据会从现有索引 reindex 到一个新索引**，而**这个新索引可以配置新的分片数（把新增节点考虑进去）**。

> [!info] 磁盘空间必须精打细算（原书计算示例，p90，⚠️ 内部数字不一致）
> 例子：**3 分片 + 每分片 15 副本**，每分片 **50 GB**：
> ```
> Shards memory: 3 ✕ 50 GB/shard = 150 GB
> Replicas memory/per shard: 15 ✕ 50 GB/replica = 750 GB/per shard
> (Replicas memory for 3 shards = 3 x 750 GB = 2250 GB)
> Total memory for both shards and replicas on a given node =  150GB + 750GB = 900 GB
> (Grand total for 20 nodes = 18 TB)
> ```
> **结论：一个"3 分片 + 每分片 15 副本"策略的索引，就需要高达 18 TB。** 此外还需要额外磁盘空间保证服务器平稳运行。
>
> ⚠️ **原书算式自相矛盾**：中间行算出"3 个分片的副本共 2250 GB"，但总计却写 `150 + 750 = 900 GB`（漏乘 3）；而 `900 GB × 20 节点 = 18 TB` 又恰好自洽。
> **按"每分片 15 副本"的字面语义，总量应为 150 + 2250 = 2400 GB/节点，20 节点 = 48 TB。** 笔记保留原文算式，不代为修正。

###### MULTI-NODE MULTI CLUSTERS（p90-91，图 3.19）

- 可以按需创建**任意节点数的集群**，也可以创建**多集群**。
- **把所有种类的数据塞进一个集群并不罕见，但可能不是最佳实践**。
- 更好的策略：**为不同数据形状创建多个集群，每个集群用定制化配置**。
  - 例：**业务关键数据集群**跑在**本地（on-premise）**，配更高内存与磁盘；
  - **应用监控数据集群**则是另一套配置。

> [!tip] 在本机起第二个节点（原书 NOTE，p91，实操可用）
> ```bash
> $>cd <INSTALL_DIR>bin
> $>./elasticsearch -Epath.data=../data2 -Epath.logs=../log2
> ```
> 这个命令会用指定的 data 与 logs 目录**再起一个节点**。
> 之后执行 **`GET _cat/nodes`**，应该能看到**第二个节点出现在列表里**。

###### NODE ROLES（节点角色，p91-93）

**Table 3.2：节点角色与职责（p92，原样保留）**

| Role | Description |
|---|---|
| **Master node** | Its primary responsibility is **cluster management** |
| **Data node** | Responsible for **document persistence and retrieval** |
| **Ingest node** | Responsible for the **transformation of data via pipeline ingestion** before indexing |
| **Machine learning node** | Handles **machine learning jobs and requests** |
| **Transform node** | Handles **transformations requests** |
| **Coordination node** | **This role is the default role.** It takes care of **incoming client's requests** |

| 角色 | 详解 |
|---|---|
| **Master node** | 负责**高层操作**：**创建/删除索引、节点操作**以及其它集群管理的 admin 类工作。<br>这些 admin 操作**是轻量级进程**，所以**整个集群一个 master 就够**。<br>**master 崩了，集群会从其它节点里选出一个当 master**，接力棒继续传。<br>**master 不参与文档的 CRUD 操作**，但**仍然知道文档的位置** |
| **Data node** | **真正的索引、搜索、删除及其它文档操作都在这里发生**；**承载已索引的文档**。<br>收到索引请求后，它们**调用 Lucene segment 上的 writer** 把文档存进索引。<br>CRUD 期间**频繁与磁盘打交道** → **是磁盘 I/O 和内存密集型操作** |
| **Ingest node** | 在**索引开始之前**处理**摄取操作，如转换与富化**。通过 pipeline 操作摄取的文档（例如处理 **Word 或 PDF** 文档）可以在被索引前**做额外处理** |
| **Machine learning node** | 执行 **ML 算法、检测异常**。⚠️ **属于商业许可，必须购买 X-Pack licence 才能启用机器学习能力** |
| **Transform node** | **最近才加入列表**的角色。用于**数据的聚合摘要**；执行 **transform API** 调用必需此节点 —— transform 会**基于现有索引做 pivot，创建（转换出）新索引** |
| **Coordinating node** | ⚠️ **这是一个特殊角色：无论用户是否干预，所有节点都承担此角色**。<br>它**端到端照看客户端请求**：某个节点接下请求 → **戴上协调者的帽子** → 让集群里其它节点处理 → **等待响应** → **收集并汇总（collect and collate）结果** → 发回客户端。<br>本质上是**工作管理器（work manager）** |

> [!note] DATA NODE 的变体（原书 NOTE，p92）
> 部署**多层（multi-tiered）架构**时会用到 data 节点的若干变体角色：**`data_hot`、`data_cold`、`data_warm`、`data_frozen`**。第 16 章 Administration 会讲。
> （这正是 **hot-warm-cold-frozen** 架构，与 **索引生命周期** ILM 强相关。）

###### CONFIGURING ROLES（p93-94）

- **开发模式**启动 ES 时，**节点默认被赋予 `master`、`data`、`ingest` 三种角色**（当然**每个节点默认还是 coordinator —— coordinator 没有专门的开关**）。
- 可按需要配置：例如 **10 节点的集群里，1 个 master、6 个 data、2 个 ingest**。
- 配置方法：改 **`elasticsearch.yml`** 里的 **`node.roles`** 设置，它接受**角色列表**。

```yaml
# This node dons four roles: master, data, ingest, and machine learning
node.roles: [master, data, ingest, ml]
```

> [!note] 关键点
> 上例设了 4 个角色，但**这个节点仍然继承 coordinator 角色**。

**只想让它当纯协调节点**：**把 `node.roles` 的值整个省略（置空数组）**即可 —— 该节点**除了协调请求之外不参与任何其它活动**：

```yaml
# Leaving the roles array empty sets the node as a coordinator
nodes.roles : [ ]
```

> [!warning] 原书键名不一致（如实标注）
> 前一处用的是 **`node.roles`**，紧接着这处写成了 **`nodes.roles`**（多了个 s）。**ES 实际配置项的键名是 `node.roles`**，后者应为笔误。

> [!tip] 专用协调节点的取舍（p94）
> 好处：它们**就像负载均衡器**，只负责处理请求与汇总结果集。
> 代价：**如果把太多节点都设成纯协调者，坏处会盖过好处**。利弊在第 16 章讨论。

#### 3.3 **倒排索引**（Inverted indexes，p94）

> [!abstract] 类比（p94，最好记的一句）
> **随便翻开一本书，书后面的"索引"把关键词映射到它们出现的页码** —— **这其实就是倒排索引的物理形态**。
> ES 就像你按页码翻到对应页一样，**去倒排索引里查搜索词与文档的关联**，拿到文档 ID 后再**取回完整文档**返回给客户端。
> **ES 在索引阶段为每个全文字段都建立一个倒排索引**（图 3.20，p94）。

- 本质上：**倒排索引是一个像字典一样的数据结构，但记录的是"词 → 词出现在哪些文档里"**。
- **它是全文检索阶段能快速取回文档的关键。**
- 它由**一组唯一词（unique words）**以及**这些词在整个索引所有文档中的出现频次**构成。

> [!note] BKD TREES（原书 NOTE，p94）
> **BKD（block k-dimensional）树**是**用来存放非文本字段（如数值、geo shapes 地理形状）**的特殊数据结构。
> → **倒排索引管文本，BKD 树管数值与地理** —— 这是 ES 数据结构的"双引擎"。

##### 3.3.1 Example（p94-97）

**两篇文档，各有一个 text 字段 `greeting`：**

```json
//Document 1
{ "greeting":"Hello, World" }
//Document 2
{ "greeting":"Hello, Mate" }
```

**分析器模块（analyzer module）的组成（p95）**：

```
analyzer = character filters（字符过滤器）
         + tokenizer（分词器）
         + token filters（词元过滤器）
```

> [!info] 建议复习原书图表：第 95 页 - 图 3.21（文本分析全过程）
> 一句话概括：输入 `<h2>Hello WORLD</h2>` → ① **剥离 HTML 标记等无用字符** → ② **按空格切成词元** `Hello WORLD` → ③ **词元过滤器转换**成 `hello, world`；
> 核心结论是 **默认使用 standard analyzer，它会把词元小写化，并且顺手把标点（逗号）也去掉**。
> ⚠️ 注意术语：这一步整体叫 **text analysis**，由 **分析器** 完成。

**Table 3.3：文档 1 "Hello, World" 索引后的倒排索引（p96，原样保留）**

| Word | Frequency | Document ID |
|---|---|---|
| hello | 1 | 1 |
| world | 1 | 1 |

**Table 3.4：文档 2 "Hello, Mate" 也入库后（p96，原样保留）**

| Word | Frequency | Document ID |
|---|---|---|
| hello | **2** | **1,2** |
| world | 1 | 1 |
| mate | 1 | 2 |

**更新规则（p96）**：
- 更新 `hello` 这个词条时 → **追加文档 ID 2**，同时**频次 +1**；
- 新文档的所有词元都会**先与倒排索引里已有的 key 做匹配**，只有**第一次出现的词元（如 `mate`）才作为新记录追加**。

**检索过程（p96）**：搜 `hello` → ES **先查倒排索引** → 发现它出现在文档 1 和 2 → 取回相关文档返回客户端。

> [!note] 排序的由来（p96）
> 搜 `hello mate` 时**两篇文档都会返回**，但**文档 2 的相关性评分很可能高于文档 1**，因为它的内容更贴合查询。

**倒排索引的代价（p96）**：
- 它为**快速检索**做了优化，但**引入了额外的分析复杂度与空间开销**；
- **随着索引活动增加，倒排索引会不断变大**，消耗**计算资源与 heap 空间**。
- 幸运的是我们**不会直接操作这个数据结构**，但**理解其基础很有帮助**。

> [!note] 承上启下（p97）
> **倒排索引还帮助推导相关性分数** —— 它提供了**词频（term frequency）**，而这是"相关性配方"的原料之一。

#### 3.4 **相关性评分**（Relevancy，p97）

- 现代搜索引擎不只按条件返回结果，还会**分析并返回最相关的结果**。
- **相关性（relevancy）是一个正浮点数，决定搜索结果的排名。**
- **ES 默认使用 **BM25**（Best Match）相关性算法**为返回结果打分。

##### 3.4.1 Relevancy algorithms（p97-98）

> [!info] 建议复习原书图表：第 98 页 - 图 3.22（在 title 里搜 Java 的相关性结果）
> 一句话概括：三个标题都含 Java，但**第一个结果 `_score` = 0.33537668 高于第二、第三个**；
> 核心结论是 **在词频相同的情况下，起决定作用的是字段长度（field norm length）** —— 两词的《Effective Java》比三词的《Head First Java》更相关。
> 另注：**`max_score` 是所有分数中的最高分，通常就是第一篇文档的分数。**

- **ES 把全文查询的结果按 `_score` 排序后返回。**
- 打分由**相似度算法（similarity algorithms）**生成；ES 默认应用 **BM25**。
- BM25 依赖三个因素：**term frequency（词频）、inverse document frequency（逆文档频率）、field length（字段长度）**。
- 这些算法被打包在一个叫 **similarity（相似度）** 的模块里，该模块**负责对匹配文档排名**。

##### 3.4.2 Relevancy (similarity) algorithms（p98-99）

- **相似度算法是按字段（per field）应用的**，通过 **mapping APIs** 设置。
- ES 也**允许自定义算法**（这属于高级特性，**本书不作展开**）。

**Table 3.5：ES 开箱可用的相似度算法（p99，原样保留）**

| Similarity algorithm | Type | Description |
|---|---|---|
| **Okapi BM25 (default)** | BM25 | An enhanced TF/IDF algorithm that considers **field length** in addition to term and document frequencies |
| Divergence from Randomness (**DFR**) | DFR | Uses the DFR framework developed by its authors **Amati and Rijsbergen** |
| Divergence from Independence (**DFI**) | DFI | — |
| **LM Dirichlet** | LMDirichlet | — |
| **LM Jelinek-Mercer** | LMJelinekMercer | — |
| **Manual scripting** | — | Creates a manual script |
| **Boolean similarity** | boolean | Does not consider ranking factors unless the query criteria is satisfied or not |

###### THE OKAPI BM25 ALGORITHM（p99）

**三个决定相关性分数的因子**：

1. **Term frequency（TF，词频）**
2. **Inverse document frequency（IDF，逆文档频率）**
3. **Field length norm（字段长度归一化）**

**① Term frequency（TF）（p99-100）**
= **搜索词在当前文档字段中出现的次数**。**频率越高 → 分数越高**。

**Table 3.6：TF 示例（p100，原样保留）**

| Title | Frequency | Doc ID |
|---|---|---|
| Mastering Java: Learning Core Java and Enterprise Java With Examples | **3** | 25 |
| Effective Java | 1 | 13 |
| Head First Java | 1 | 39 |

→ Java 在文档 25 中出现 3 次，另两篇各 1 次 → **文档 25 是我们最看好的**。

**② Inverse document frequency（IDF）（p100-101）**

- **文档频率（document frequency）** = 搜索词在**整个文档集合（整个索引）**中出现的次数。
- **文档频率越高 → 说明这个词在整个索引里很常见 → 也就没那么相关。**
- 像 `a`、`an`、`the`、`it` 这类**自然语言里极常见**的词**不具区分度，可以忽略**。
- **IDF（文档频率的倒数）给整个索引里不常见的词更高的显著性。**

**Table 3.7：词频与相关性的关系（p100，原样保留，必背）**

| Word frequency | Relevancy |
|---|---|
| **Higher term frequency**（词在当前文档里出现越多） | **Higher relevancy** |
| **Higher document frequency**（词在整个索引里出现越多） | **Lower relevancy** |

> [!note] STOP WORDS（原书 NOTE，p101，含完整可运行的 analyzer 定义）
> `the`、`a`、`it`、`an`、`but`、`if`、`for`、`and` 这类词叫**停用词**，通过 **stop filter 插件**移除。
> ⚠️ **默认的 standard analyzer 并没有启用停用词**（`stopwords` 过滤器**默认设为 `_none_`**），所以你会看到这些词也被分析进去了。
> 启用方法 —— 加 `stopwords: "_english_"` 参数：
> ```json
> PUT index_with_stopwords
> {
>   "settings": {
>     "analysis": {
>       "analyzer": {
>         "standard_with_stopwords_enabled": {
>           "type": "standard",
>           "stopwords": "_english_"
>         }
>       }
>     }
>   }
> }
> ```

**③ Field length norm（p101-102）**

> [!warning] 为什么需要第三个因子？（BM25 存在的根本理由）
> **5.0 版本之前，ES 用 TF-IDF 计算分数与排名。但 TF-IDF 没有把字段长度考虑进去。**
> 考虑这两个文档，哪个更相关？
> - 一个 **100 词**的字段，搜索词出现 **5 次**
> - 一个 **10 词**的字段，搜索词出现 **3 次**
>
> 按常理**第二个更相关** —— 因为**更短的字段里有更高密度的搜索词**。这个因子就叫 **field-length norm**。
> **ES 通过给 TF-IDF 增加"字段长度"这个参数来改进算法 —— 这正是 BM25 的由来。**

- **字段长度 norm 依据字段长度给分：搜索词在短字段中多次出现 → 更相关。**
- 例：`Java` 在**很长的 synopsis 里只出现一次** → 这本书可能并不真的是讲 Java 的；反之，**在词数很少的 title 字段里出现两次以上** → 说明这本书**确实就是讲 Java 语言的**。

**Table 3.8：比较不同字段以衡量相似度（p102，原样保留）**

| Word | Field length | Frequency | Relevant? |
|---|---|---|---|
| Java | Synopsis field with length of 100 words | 1 | **No** |
| Java | Title field with length of 5 words | 2 | **Yes** |

###### CONFIGURING SIMILARITY ALGORITHMS（p102-104）

> [!tip] 原书提示
> "**ADVANCED TOPIC: SKIP IT IF YOU WANT TO**" —— 配置相似度算法是高级话题，**初学者可以先跳过，之后再回来看**。

- **开箱即用、无需额外定制的相似度算法只有两个：BM25 与 boolean。**
- **可以在创建 schema 定义时用 index setting APIs 为单个字段设置相似度算法**（图 3.23，p102：给两个字段分别设不同的 similarity）。

**BM25 的可调参数（Table 3.9，p103，原样保留）**

| Property | Default Value | Description |
|---|---|---|
| **`k1`** | **1.2** | Nonlinear term frequency saturation variable（**词频非线性饱和变量**） |
| **`b`** | **0.75** | TF normalization factor based on the document's length（**基于文档长度的 TF 归一化因子**） |

> [!info] 建议复习原书图表：第 103-104 页 - 图 3.24 / 图 3.25
> 一句话概括：先用 index settings API 定义一个**改过 `k1`/`b` 的自定义相似度（如 `custom_BM25`）**，再在 mapping 里把 `synopsis` 字段的 `similarity` 指向它；
> 核心结论是 **相似度函数是"先定义、后按字段引用"的两段式配置，且可以复用**。

> [!warning] 作者警告（p104）
> **信息检索是一门庞大而复杂的学科**，打分与排名的算法相当高级与复杂。
> **一旦你调了这些打分函数的配置参数，务必把每种可能的组合都测试一遍。**

#### 3.5 Routing Algorithm（路由算法，p104）

> [!abstract] 为什么需要路由
> **每篇文档都有一个永久的家** —— 它必须属于某个特定的主分片。
> ES 用**路由算法**在索引时把文档分派到底层分片；**每篇文档被存进且仅存进一个主分片**。
> **检索时用同一个路由函数**就能立刻定位文档所在的分片 —— 这正是"为什么 ES 能在几分之一秒内取回文档"的答案。

**路由公式（p104，必背）**：

```
shard_number = hash(id) % number_of_shards
```

- 计算方式：**对文档 id 做哈希**，再把哈希值**对分片数取模（modulo）**，余数就是分片号。
- 哈希函数**需要一个唯一 id** —— 通常是**文档 ID**，也可以是**用户提供的自定义 ID**。
- **文档被均匀分布**，所以**不会出现某个分片过载**的情况。

> [!warning] 分片数为什么不可改（p105）
> 公式**直接依赖 `number_of_shards` 变量**。索引一旦创建就不能改分片数 ——
> 假设允许从 **2 个分片改成 4 个**，那么**对已有记录的路由函数就失效了，数据会找不到**。这就是 ES 不允许改分片数的原因。
> **如果当初没预估好数据增长、分片被撑爆了怎么办？ → 出路是 reindex**：**reindex 会创建一个设置合理的新索引，并把旧索引的数据拷过去**。

> [!note] 副本数可以改（原书 NOTE，p105）
> **索引运行期间不能改分片数，但可以改副本数** —— 因为**路由函数是主分片数的函数，与副本数无关**。
> 若确实必须改分片数：**必须先关闭索引（closed indices 会阻断所有读写）→ 改分片数 → 再重新打开索引**。

#### 3.6 Scaling（扩展，p105-106）

> Shay Banon 从零重写 Elasticsearch 时的目标之一：**让服务器能毫不费力地扩展** —— 数据变多或查询负载上升时，**加节点就能解决问题**。

##### 3.6.1 Scaling up（vertical scaling，纵向扩展，p105-106）

| 要点 | 说明 |
|---|---|
| 做法 | **不去买额外的虚拟机**，而是**给现有机器加计算资源**：**内存、CPU、I/O**（增加 CPU 核数、内存翻倍等） |
| 另一种玩法 | 机器上有了余量后，**可以在同一台机器上装更多节点**，在单台（胖）机器里创建多节点 |
| **代价 1** | ⚠️ **纵向扩展需要把集群关掉**，所以**应用可能有停机时间**，除非你依赖传统的**灾备（DR）模型**（主系统维护时由备用/备份系统提供服务） |
| **代价 2** | ⚠️ **有风险** —— 万一整台机器因紧急情况或硬件故障崩溃，**数据可能丢失，因为承载数据的所有节点都在同一台机器上**。虽然有备份、恢复虽然痛苦但仍可行 |
| 本质问题 | **副本与主分片虽在不同节点，却在同一台机器上** —— 这是在自找麻烦 |

##### 3.6.2 Scaling out（horizontal scaling，横向扩展，p106）

| 要点 | 说明 |
|---|---|
| 做法 | 不往现有机器上堆 RAM，**而是投入一批新机器**（通常是**资源能力不如纵向扩展那种胖机器的 VM**），组成**横向扩展的农场** |
| 加入方式 | 这些新 VM **作为新节点启动，加入已有 ES 集群** |
| 效果 | **一加入集群，作为分布式架构引擎的 ES 就立刻开始把数据分发到新节点上** |
| 为什么流行 | **创建 VM 很容易**，尤其是用了 **IaC（基础设施即代码）工具：Terraform、Ansible、Chef** 等 |

> [!note] 纵向 vs 横向（本章口径，与 p11 一致）
> | | 别名 | 做法 | 是否需停机 |
> |---|---|---|---|
> | **Scale up** | **vertical scaling**（纵向） | 给现有机器加内存/CPU/IO | ⚠️ **需要关闭集群** |
> | **Scale out** | **horizontal scaling**（横向） | 新增 VM 作为新节点加入集群 | ✅ 不需要 |

#### 3.7 小结（p107）

- ES **期望数据被送进来才能索引**；数据源可以是**简单文件、数据库、实时流、甚至 Twitter**。
- **索引过程中数据要经历严格的分析阶段**，其间会创建**倒排索引**等高级数据结构。
- 数据通过 **search APIs** 检索/搜索（单文档取回则用 **document APIs**）。
- **进来的数据必须包装成 JSON 文档**；JSON 文档是**基本的数据承载实体**，被持久化到**分片与副本**。
- **分片和副本是 Apache Lucene 实例**，职责是**持久化、检索、分发文档**。
- 启动 ES 应用时，它**以一个孤节点、单集群应用的形态启动**；再加节点就把它扩展成**多节点集群**。
- 为了快速检索与持久化，ES 构造高级数据结构：**文本这类结构化信息用倒排索引；日期、数字这类非结构化数据用 BKD 树**。
  > ⚠️ **注意**：这里原文把"文本"称作 *structural data*、把"日期/数字"称作 *non-structural data*，**用词与全书其他处相反**（p8-9 处把日期/数字称为 structured）。此处如实标注为**原文术语使用不一致**。
- **相关性是附加在检索结果文档上的正浮点分数**，定义**文档与搜索条件的匹配程度**。
- ES 使用 **Okapi Best Match 25（**BM25**）** 相关性/相似度算法 —— 它是 **TF/IDF 相似度算法的增强版**。
- 可以按需 **scale up 或 scale out**：**scale up 是把现有机器堆胖**（加内存、CPU、RAM 等）；**scale out 是起更多 VM** 让它们加入集群并分担负载。

> [!question] 第 3 章自测
> 1. ES 为什么必须"查询时也用同一个 analyzer"？用错 analyzer 会导致什么现象？
> 2. 分词（tokenization）与归一化（normalization）分别解决什么问题？`lives`→`life` 属于哪一种？
> 3. 为什么 ES 要移除 mapping types？根因在哪一层（Lucene 还是 ES）？
> 4. 索引是逻辑的还是物理的？它由什么组成？主分片与副本的分工？
> 5. data stream 的本质是什么？读请求与写请求分别落到哪里？
> 6. 集群三色健康状态分别代表什么？"黄色"最常见的诱因是什么？
> 7. 分片容量规划的两个维度是什么？作者建议的分片大小与"每 GB heap 承载多少分片"分别是多少？
> 8. 路由公式是什么？为什么改分片数会破坏已有数据？
> 9. TF、IDF、field-length norm 三个因子各自如何影响分数？BM25 相对 TF-IDF 多了哪个因子？
> 10. 五种节点角色中，哪一种**是所有节点默认都有的**？如何配置一个纯协调节点？
> 11. scale up 与 scale out 的代价分别是什么？

---

## 第三篇 Schema 与数据类型（第 4 章）

### 第 4 章 **映射** Mapping（p108）

> [!abstract] 本章主线
> 一句话：**映射（mapping）= 告诉 ES 数据长什么样（schema 定义）**。
> 本章五个话题：**字段数据类型 → 隐式与显式映射 → 核心数据类型 → 高级数据类型 → 创建/访问 mapping 的 API**。
> 核心张力：**动态映射（dynamic mapping）方便但会猜错** vs **显式映射（explicit mapping）麻烦但可控**。本书立场：**生产环境必须自己定 schema。**

> [!tip] 章节代码
> - `ch4_mapping.txt`，在仓库根目录的 **`kibana_scripts`** 文件夹下，整段复制到 Kibana 即可。
> - 官方数据类型文档：https://www.elastic.co/guide/en/elasticsearch/reference/current/mapping-types.html

> [!warning] 原书标题笔误
> 本章 "This chapter covers" 第一条写作 **"Filed data types"**，应为 **"Field data types"**。

> [!tip] 阅读路线（原书建议，p109）
> 作者用跑步打比方：**只想跑 100 米** → 读到 **4.4 节核心数据类型**就可以跳到下一章；
> **想跑 400 米跨栏** → 再啃 **4.6 节高级数据类型**。

#### 4.1 Overview of mapping（p108）

**Mapping = 定义并开发代表文档数据字段及其关联数据类型的 schema 定义** —— 告诉引擎**被索引数据的形状与形态**。

- ES 是**面向文档的数据库**，**每个索引期望一个 mapping 定义**；**每个字段都按 mapping 规则被对待**。
- 例：**string 字段当 text 处理、number 字段存成 integer、date 字段索引成 date（以支持日期相关操作）**。
- **准确且无错的 mapping** 能让 ES **无误地分析数据**，从而助力**搜索、排序、过滤、聚合**。

> [!note] 结构化字段的特殊待遇（p109）
> 结构化字段（又称**精确值 exact values**，如数字或日期）有**一套独立的指令**，使它们**除可用于一般搜索外，还能参与聚合、排序与过滤**。
> 而全文字段则走 **mapping 规则手册里的全文规则**。

##### 4.1.1 Mapping definition（p109-110）

- 每个文档 = 一组代表业务数据的字段；**每个字段都有（一个或多个）特定数据类型**。
- **mapping definition 就是这些字段及其数据类型的 schema**。
- **基于数据类型，每个字段以特定方式被存储和索引** → 这让 ES 能支持**全文、模糊、词项、地理**等多种查询。

**存储结构的分流（p110，重要）**：
ES 在索引文档时识别字段类型，并**相应地存进合适的数据结构**：

| 字段类型 | 数据结构 |
|---|---|
| **text（文本）** | **倒排索引（inverted index）** |
| **numericals（数值）** | **BKD trees** |

> [!info] 建议复习原书图表：第 110 页 - 图 4.1（student 文档及其数据类型）
> 一句话概括：一张 JSON student 文档，旁边标出每个字段对应的数据类型；
> 核心结论是 **"精确成型的数据类型"是准确搜索结果 + 可排序可聚合的前提**。

##### 4.1.2 Indexing a document for the first time（p110-112）

**Listing 4.1：把 ID 为 1 的文档索引进 movies 索引（p110，原样保留）**

```json
PUT movies/_doc/1
{
  "title":"Godfather",#A The title of the movie
  "rating":4.9,#B The rating given to the movie
  "release_year":"1972/08/01" #C Movie’s release year(note the date format)
}
```

> [!warning] 原文命名不当（如实标注）
> 字段名是 **`release_year`**（字面意思是"发行年份"），但值却是**完整的日期 `1972/08/01`**。字段命名与内容不符，笔记按原文保留。

**首次索引时 ES 自动完成的 4 步（p111）**：

1. **自动创建一个新索引**（`movies`），**使用默认设置**；
2. **为 movies 索引创建新 schema**，类型**从该文档的字段推导**出来：`title` → **text（外加 keyword）**、`rating` → **float**、`release_year` → **date**；
3. **文档被索引并存储进 ES 数据存储**；
4. **后续文档直接沿用新建的 schema** 被索引，**不再重复前三步**。

> [!note] 拿回 ES 自动生成的 schema
> 对 **`_mapping` 端点**发 **GET** 命令即可取回动态创建的 schema 定义（图 4.2，p111）。

**动态映射的双类型魔法（p111-112）**：

- ES 用 **dynamic mapping** 在文档首次索引时**通过查看字段值推导数据类型**。
- 例：根据字符串值 `"John Doe"`，**推导出 `name` 字段为 `text` 类型** → 于是**所有全文相关查询都能在这个字段上做**（可搜 `john`、`doe`、`John Doe` 等）。
- **此外 ES 还多做了一件事**：通过 **`fields` 对象**为 `name` 字段**额外创建一个 `keyword` 类型** → 使 `name` 成为**多类型字段（multi-typed field）**。

**text vs keyword（默认双类型的意义）**：

| | `text` | `keyword` |
|---|---|---|
| 是否被分析 | ✅ **被分析**（分词、同义词、词干化） | ❌ **原样不动（untouched）** —— **既不分词、也不做同义词、也不词干化** |
| 用途 | **全文检索** | **精确值检索（exact value searches）**、**聚合、排序** |

> [!note] keyword 字段的分析器（原书侧栏，p112）
> **`keyword` 类型的字段使用一个叫 `noop`（no-operation analyzer，无操作分析器）的特殊分析器** —— 索引过程中**完全不碰 keyword 数据**。
> **这个 keyword 分析器把整个字段作为一个大词元（one big token）吐出来。**
> **默认情况下 keyword 字段不会被归一化**，因为 **keyword 类型上的 `normalizer` 属性默认为 `null`**。
> 但**可以定制启用 normalizer**，例如设置 **`german_normalizer` 或 `uppercase`** 等过滤器 —— **设了 normalizer，就表示你期望 keyword 字段在索引前先经过归一化**。

> [!warning] 动态映射的代价（p112）
> "**be aware that it can get the schema definitions wrong too**" —— ES 只能根据字段值"尽力猜"，
> **可能做出错误假设，导致错误的索引 schema，进而产生不正确的搜索结果**。

#### 4.2 Dynamic mapping（p112）

- 首次索引文档时，**mapping 和 index 都会被自动创建**；**ES 不会因为你不提供 schema 而给你找麻烦**。
- 因为**不是显式创建 mapping、而是让 ES 动态推导**，所以叫 **dynamic mapping**。
- **这个特性在应用开发期间非常顺手。**

> [!info] 建议复习原书图表：第 113 页 - 图 4.3（动态推导索引 schema）
> 一句话概括：读文档里的字段与值，ES 自动推断类型；
> 核心结论是 **`title`(字符串) → text；`release_date`(字符串但符合 ISO 8601) → date；`running_time`(数字) → long**。

##### 4.2.1 The deducing types mechanism（类型推导机制，p113-114）

**基本规则（p113）**：ES **分析值并基于值猜测等价的数据类型**。

| 字段值 | 推导结果 | 依据 |
|---|---|---|
| `rating: 4.9` | **float** | 解析 JSON 对象时，`4.9` 像编程语言里的**浮点整数** |
| `release_year`（值匹配两种默认日期格式之一） | **date** | 值被与两种默认日期格式比对：`yyyy/MM/dd` 或 `yyyy-MM-dd`，**匹配上就赋为 date** |

> [!warning] 日期格式的重要限制（原书 NOTE，p114，必背）
> **动态映射时**，ES 能推导出 date 类型的格式是 **`yyyy-MM-dd` 或 `yyyy/MM/dd`** —— **注意后者并不是 ISO 日期格式**。
> **但这份灵活性只在动态映射场景下有效。**
> 如果**显式把字段声明为 date 类型**（explicit mapping），**除非你提供自定义 format，否则默认严格遵循 `strict_date_optional_time` 格式** —— 它符合 ISO 日期格式，即 **`yyyy-MM-dd` 或 `yyyy-MM-ddTHH:mm:ss`**。

**推导失败的两种典型情况（p114）**：

| 场景 | 我们的意图 | ES 的实际推导 | 后果 |
|---|---|---|---|
| `release_year` 的值写成 **`ddMMyyyy` 或 `dd/MM/yyyy`** | date | **text** | 动态映射规则失效 |
| `rating` 的值写成 **`4`**（整数） | **float**（本来打算放小数） | **long** | 类型错误 |

> [!warning] 后果（p114）
> 两种情况都会得到**类型错误的 schema**。
> **类型不正确会让字段失去参与排序、过滤、聚合的资格**，从而给应用带来潜在问题。
> **这已经是 ES 动态映射能做到的最好程度了。**

> [!tip] "Your data - your schema"（原书侧栏，p114，作者立场）
> 虽然 ES 足够聪明能基于文档推导 mapping，但**事情也有可能变糟，最终得到错误的 schema 定义**。
> **我们对自己领域和数据模型的理解远好于 ES**，所以作者的建议是：**不要让 ES 来创建我们的 schema，尤其是在生产环境**。
> 替代方案：**提前创建 schema，最好是用 mapping templates 在组织层面建立一套 mapping 策略。**

##### 4.2.2 Limitations of dynamic mapping（p114-116）

**核心风险**：ES **可能误读字段值并推导出错误的 mapping**，从而**使字段丧失应有的搜索、排序、聚合能力**。

###### DEDUCING INCORRECT MAPPING（p114-115）

- 场景：**本意是数字，但被当成字符串包起来**（例如 `"3.14"`）→ **ES 会认为它是 text，而不是 float/double**。

**Listing 4.2：给 student 文档加一个"字符串化的"age 字段（p115，原样保留）**

```json
PUT students_temp/_doc/1 #A This is the first document
{
  "name":"John",
  "age":"12" # B The age variable’s value set as a string (in quotes)
}
PUT students_temp/_doc/2 #C This is the second document
{
  "name":"William",
  "age":"14"
}
```

> [!warning] 后果（图 4.4，p115）
> 因为 `age` 的值**被引号包起来**，ES 把它当成 **text 字段**。
> 随后**按 age 排序会报错（operation is not allowed）** —— **在 text 字段上排序是不允许的（Sorting functionality is not available on text fields）**。

###### FIXING THE SORTING USING KEYWORD TYPES（p115-116）

- **并非无解**：因为 ES **默认把任何字段都创建成带 `keyword` 第二类型的 multi-field**，所以 `age` 字段**实际上也生成了 `age.keyword`**（keyword 类型）。
- **只需把字段名从 `age` 换成 `age.keyword`** 即可排序。

**Listing 4.3：改在 `age.keyword` 上排序（p116，原样保留）**

```json
GET students_temp/_search #A Using _search API to fetch all docs
{
  "sort": [ #B The sorting function
    {
      "age.keyword": { #C The age.keyword is the name of the field
        "order": "asc" #D Sorting the data in ascending order
      }
    }
  ]
}
```

> [!note] 两点补充（p116）
> - **`age.keyword` 这个名字是动态映射期间由 ES 默认提供的**；**在显式定义 mapping schema 时，字段名和类型完全由我们掌控**。
> - ⚠️ **把字段当成 text 而非 keyword 会不必要地拖累引擎** —— 因为数据会被分析并拆成词元。

###### DERIVING INCORRECT DATE FORMATS（p116）

- 如果日期**没按 ES 的默认格式（`yyyy-MM-dd` 或 `yyyy/MM/yyyy`）提供**，**日期格式也可能被推导错**。
- 例：用**英国格式 `dd-MM-yyyy`** 或**美国格式 `MM-dd-yyyy`** 提交 → **该字段会被当成 text 类型**。
- **后果**：**无法对非 date 类型的字段做 date math**；这类字段**也不能排序、过滤、聚合**。

> [!note] CALLOUT（p116）
> **JSON 里没有日期类型**，所以**是否把它当日期，完全取决于消费方应用去解码并推断**。
> 与 ES 打交道时，日期字段**以字符串形式提供**，例如：`"release_date" : "2021-07-28"`。

**结论**：**动态映射有推导出错误 mapping 的空间**；**基于字段值来准备 schema 有时并不合用**。
→ **一般建议：按你的数据模型需求自行开发 schema，而不是把命运交给引擎。**

#### 4.3 Explicit mapping（p117）

**两种创建（或更新）schema 的显式方式（图 4.5，p117）**：

| 方式 | API | 适用场景 |
|---|---|---|
| **Indexing APIs** | **create index API**（**注意不是 mapping API**） | **在创建索引的同时带上 schema 定义**。请求体是一个含所需 schema 定义的 JSON 文档。**新索引与其 mapping 定义一次搞定** |
| **Mapping APIs** | **`_mapping` 端点** | 数据模型成熟后**需要给 schema 追加新属性**时 —— **添加额外的字段及其数据类型** |

##### 4.3.1 Mapping using the indexing API（p118-119）

做法：**发一个 PUT 命令 + 索引名**，请求体里带上 **`mappings` 对象**，内含所有必需字段及细节（图 4.6，p118）。

**示例：为 employee 模型建 schema（name / age / email / address）**

**Listing 4.4：提前创建 schema（p119，原样保留）**

```json
PUT employees
{
  "mappings": {
    "properties": {
      "name":{ "type": "text"},#A The name field is a text data type
      "age": {"type": "integer"},#B The age field is a number type
      "mmail": {"type": "keyword"},#C keyword type (email is structured data)
      "address":{#D Address object in an inner object with further fields
        "properties": { #E Inner object properties
          "street":{ "type":"text" },
          "country":{ "type":"text" }
        }
      }
    }
  }
}
```

> [!warning] 原书笔误（如实标注）
> Listing 4.4 里的字段名是 **`"mmail"`**（双 m），**应为 `email`** —— 正文明确说员工信息包含 *name, age, email and an address*，且注释 #C 写的是 "email is structured data"。

> [!note] `address` 为什么没写 `"type": "object"`？（p119）
> **任何内层对象（inner object）的数据类型都由 ES 默认推导为 `object`**，所以**不必显式声明**。
> 用 **`properties` 子对象**包裹，即可继续定义内层对象的属性。

##### 4.3.2 Updating schema using the mapping API（p119-120）

**新需求**：给 employee 模型加 `joining_date` 和 `phone_number`。

```json
{
  "name":"John Smith",
  "joining_date":"01-05-2021", #A adding joining date
  "phone_number":"01234567899" #B adding phone number
  ...
}
```

- **`joining_date` 应为 date 类型**（想按入职日期排序）；**`phone_number` 期望原样存储 → 适合 keyword**。

**Listing 4.5：用新字段更新已有索引（p120，原样保留）**

```json
PUT employees/_mapping #A The mapping endpoint to update the existing index
{
  "properties":{
    "joining_date":{ #A The joining date field as date type
      "type":"date",
      "format":"dd-mm-yyyy" #C The expected date format
    },
    "phone_number":{
      "type":"keyword" #D Phone numbers are stored as-is
    }
  }
}
```

> [!note] 结构差异（对比 Listing 4.4 与 4.5）
> | | 创建时用 indexing API（4.4） | 更新时用 mapping API（4.5） |
> |---|---|---|
> | 端点 | `PUT employees` | `PUT employees/_mapping` |
> | `properties` 的位置 | **包在根级 `mappings` 对象里** | **直接放在根级** |

**UPDATING AN EMPTY INDEX（p120）**

- **空索引 = 创建时没带任何 schema mapping 的索引**（例如执行 `PUT books` 就创建一个空的 books 索引）。
- 同样可以用 `_mapping` 端点给它补 schema。

**Listing 4.6：给空索引补 mapping（p120，原样保留）**

```json
PUT departments/_mapping #A Using the mapping API to update an empty index
{
  "properties":{
    "name":{
      "type":"text" #B The name field declared as text type
    }
  }
}
```

##### 4.3.3 Modifying the existing fields is not allowed（p121）

> [!warning] 硬规则
> **索引一旦上线（live，即已带数据字段并在运行），禁止修改已有字段。**
> 例：某字段**已定义为 keyword 并被索引，就不能再改成 text**。

**原因（p121）**：数据**是按已有 schema 定义索引并存储进索引的**；**若数据类型被改，在该字段上的搜索就会失败**，导致错误的搜索体验。**为避免搜索失败，ES 不允许修改已有字段。**

**替代方案 = re-index（重建索引），四步（p121）**：

1. **用更新后的 schema 定义创建一个新索引**；
2. **用 re-indexing APIs 把旧索引的数据拷进新索引**。拷完后**带新 schema 的新索引即可使用**，**对新索引的读写都是开放的**；
3. **新索引就绪后，应用切换到新索引**；
4. **确认新索引工作正常后，把旧索引下架（shelf）**。

**Listing 4.7：在索引之间迁移数据（p121，原样保留）**

```json
POST _reindex
{
  "source": {"index": "orders"},
  "dest": {"index": "orders_new"}
}
```

> [!tip] 零停机切换（原书 NOTE，p121）
> 如果应用**与现有索引名强绑定**，迁移到新索引可能**需要改代码或改配置**。
> **理想做法是使用别名（aliases）** —— **别名是给索引起的替代名，借助它能无缝切换索引、实现零停机**。第 6 章 Indexing Operations 详述。

##### 4.3.4 Type coercion（类型强制转换，p121-122）

- 有时 **JSON 文档里的值与 schema 定义不符**（例如**定义为 integer 的字段被用字符串值索引**）。
- **ES 会尝试转换这些不一致的类型，从而避免索引出错** —— 这个过程叫 **type coercion**。
- **前提**：**转换只在"字段的解析结果与期望数据类型匹配"时才生效**。

**示例**：定义车的 `age` 为 `"age":{"type":"short"}`，但索引时给了字符串：

```json
PUT cars/_doc/1
{
  "make":"BMW",
  "model":"X3",
  "age":"23"
}
```

> [!note] 结果（p122）
> **ES 会无错地把这篇文档索引进去** —— 虽然 `age` 本应是整数，**ES 为我们做了类型强制转换以避免报错**。
> 上例中解析 `"23"` 得到 `23`（是数字），所以转换成立。
> 同理：`rating` 字段类型是 float，却收到 `"rating": "4.9"`（字符串）时，ES 也会**宽容地抽出值并按原数据类型存储**。

#### 4.4 Data types（p122）

- 类比**编程语言里变量的数据类型**：文档里的字段也有特定数据类型。
- ES 提供**从简单到复杂到专用的**丰富数据类型列表，且**这个列表还在增长**。

##### 4.4.1 Data type classifications（p122-124）

**ES 提供超过两打（over two dozen）不同的数据类型**，大致分三类：

| 类别 | 说明 | 例子 |
|---|---|---|
| **Simple types** | 常见数据类型，表示**字符串（文本信息）、日期、数字**及其它基本变体 | `text`、`boolean`、`long`、`date`、`double`、`binary` |
| **Complex types** | 由**组合其它类型**构成，类似编程语言里"对象里套对象"。**complex 类型可以被扁平化（flattened）或嵌套（nested）**以构造更复杂结构 | `object`、`nested`、`flattened`、`join` |
| **Specialized types** | 主要用于**专门场景**，如**地理位置和 IP 地址** | `geo_shape`、`geo_point`、`ip`，以及 range 类型如 `date_range`、`ip_range` |

**Table 4.2：常见数据类型及示例（p124，原样保留）**

| Type | Description | Examples |
|---|---|---|
| **text** | Represents textual information (such as string values); **unstructured text** | Movie title, blog post, book review, log message |
| **integer/long/short/byte** | Represents a number | Number of infectious cases, flights canceled, products sold |
| **float/double** | Represents a floating-point number | Student's grade point, moving average of sales, reviewer ratings |
| **boolean** | Represents a binary choice, true or false | Is the movie a blockbuster? Are COVID cases on the rise? Has the student passed the exam? |
| **keyword** | Represents **structured text, text that must not be broken down or analyzed** | Error codes, email addresses, phone numbers, Social Security numbers |
| **object** | Represents a JSON object | (In JSON format) employee details, tweets, movie objects |
| **nested** | Represents **an array of objects** | An employee's address, email's routing data, a movie's technical crew |

**数量与细分（p124）**：
- **本书写作时（version 8.x），ES 定义了约 29 种数据类型**。
- **某些情况下 ES 会把类型定义得极其精细（microscopically），以优化查询**。例：**text 类型进一步细分为 `search_as_you_type`、`match_only_text`、`completion`、`token_count` 等**。
- ES 还会**把数据类型归成"族（family）"以优化空间与性能**。例：**keyword 族**包含 **`keyword`、`wildcard`、`constant_keyword`**。**这是目前唯一创建的族**，未来预计会增加。

> [!note] 单字段多类型（原书侧栏，p125）
> 在 **Java / C#** 这类编程语言里，**一个变量不能有两种类型**；
> 但**在 ES 里没有这种限制** —— **同一个字段可以有多个数据类型**。
> 例：书的 `author` 可以**同时是 text 类型和 keyword 类型**。
> **keyword 那份不会被分析，字段原样存储。**

##### 4.4.2 Developing mapping schemas（p125-126）

- 前面索引 movie 文档（Listing 4.1）时，ES **动态创建**了 schema（图 4.2）。现在我们想**自己创建 schema 定义** → 用 **indexing API**。
- 例：创建 `students` 索引，`name` 为 **text**、`age` 为 **byte**。

> [!info] 建议复习原书图表：第 126 页 - 图 4.7（创建 mapping 定义 vs 取回 schema）
> 一句话概括：**左边**用带 `mappings` 对象（内含字段 `properties`）的请求创建索引；**右边**对索引调 **`_mapping` 端点**取回 schema 定义；
> 核心结论是 **"建"用 create index API、"查"用 `GET <index>/_mapping`**，这两条命令是日常排查 schema 的标配。

#### 4.5 Core Data Types（p126）

> 核心数据类型：`text`、`keyword`、`date`、`long`、`boolean` 等。**必须先掌握核心类型，再进高级类型。**

##### 4.5.1 The text data type（p126）

- **如果说有一种数据类型是搜索引擎必须做好的，那就是全文本（full-text）数据类型** —— **人类可读文本（= 全文 / 非结构化文本）是现代搜索引擎的饭碗（bread and butter）**。
- ES 定义了专门的数据类型 **`text`** 来处理这类文本信息字段。
- **核心机制**：**任何被标为 `text` 类型的字段，在被持久化之前都会被分析（analyzed）**。分析过程中，分析器把文本**揉成各种形态**并**存进内部数据结构以便快速访问**。
- 语法：`"field_name":{ "type": "text" }`

###### ANALYZING TEXT FIELDS（p127-128）

**ES 支持两类文本数据**：
- **structured text（结构化文本）**
- **unstructured text（非结构化文本）** = **全文数据**，通常是**人类可读语言（英语、中文、葡萄牙语等）**。

**全文分析做哪些事（p127）**：把数据**切成词元 → 过滤掉字符 → 词还原为词根（stemming）→ 加同义词 → 应用其它 NLP 规则**。

**实例：一条用户影评（p127）**

```
"The movie was sick!!! Hilarious :) :) and WITTY ;) a KiLLer  "
```

**用默认 Standard Analyzer 处理的三步（图 4.8，p128，原样保留每步结果）**：

| 步骤 | 由谁做 | 结果 |
|---|---|---|
| 1. 剥离标签、标点与特殊字符 | **character filters（字符过滤器）** | `The movie was sick Hilarious and WITTY a KiLLer` |
| 2. 切分成词元 | **tokenizer（分词器）** | `[the, movie, was, sick, Hilarious, and, WITTY, a, KiLLer,  ]` |
| 3. 词元转小写 | **token filters（词元过滤器）** | `[the, movie, was, sick, hilarious, and, witty, a, killer,  ]` |

> [!note] 换分析器会改变结果（p127-128）
> 如果选 **English analyzer**，词元会被**还原成词根（stemming）**：
> `[movi, sick, hilari, witti, killer, ]`
> **注意 `movi`、`hilari`、`witti` 这些"词"其实不是真正的单词** —— 但**拼写是否正确并不重要，只要所有派生形式都能匹配到这些词干即可**。

> [!tip] `_analyze` API（原书 NOTE，p128）
> **可以用 ES 暴露的 `_analyze` API 来测试文本会被怎么分析**。
> 这个 API 帮我们**理解分析器的内部工作机制**，并**支持为各种语言需求构建复杂和自定义的分析器模块**。

**Stemming（词干提取）定义（p128）**：**把单词还原为词根的过程**。例：**fighter、fight、fought 都可能归到 `fight` 一个词**。
**stemmer 依赖语言**（文档是法语就用 french stemmer）。**stemmer 是在文本分析阶段组合分析器模块时，通过 token filters 声明的**。

> [!note] 检索时重复同一过程（p129）
> **在相同字段上执行搜索查询时，同样的分析过程会被重新触发** —— 这与第 3 章"查询也要过 analyzer"是同一件事。

###### TOKEN COUNT（`token_count`）DATA TYPE（p129-131）

- **text 类型的专用变体：定义一个字段来捕获该字段里的词元数量。**
- 例：把书的 `title` 定义为 `token_count`，就能**按标题的词数检索书**。

**Listing 4.9：创建 `tech_books` 索引，title 为 token_count（p129，原样保留）**

```json
PUT tech_books
{
  "mappings": {
    "properties": {
      "title": { #A The field’s name
        "type": "token_count", #B The title’s data type is token_count
        "analyzer": "standard" #C The analyzer is expected to be provided
      }
    }
  }
}
```

> [!warning] 必填项
> **`analyzer` 是必须提供的**（上例设为 `standard`）。

**Listing 4.10：索引三本书（p129）**

```json
PUT tech_books/_doc/1
{ "title":"Elasticsearch in Action" }

PUT tech_books/_doc/2
{ "title":"Elasticsearch for Java Developers" }

PUT tech_books/_doc/3
{ "title":"Elastic Stack in Action" }
```

**Listing 4.11：按标题词数范围查书（p130，原样保留）**

```json
GET tech_books/_search
{
  "query": {
   "range": {
     "title": {
       "gt": 3,
       "lte": 5
     }
   }
  }
}
```

| 书名 | 词元数 | 是否命中 `gt:3, lte:5` |
|---|---|---|
| Elasticsearch in Action | 3 | ❌ 被排除 |
| Elasticsearch for Java Developers | 4 | ✅ |
| Elastic Stack in Action | 4 | ✅ |

**Listing 4.12：让 title 同时是 text + token_count（多字段，p130，原样保留）**

```json
PUT tech_books
{
  "mappings": {
    "properties": {
      "title": {#A The title field is defined as text data type
        "type": "text",
        "fields": { #B The title field is declared to have multiple data types
          "word_count": { #C The word_count is the additional field
            "type": "token_count", #D The type of word_count
            "analyzer": "standard"#E mandatory to provide the analyzer
          }
        }
      }
    }
  }
}
```

**Listing 4.13：查标题超过 4 个词的书（p131，原样保留）**

```json
GET tech_books/_search
{
  "query": {
    "term": {#A We are using a term query
     "title.word_count": {#B The name of the field
       "value": 4
     }
    }
  }
}
```

> [!note] 访问语法
> 用 **`<outer_field>.<inner_field>`** 访问多字段的内部属性。
> ⚠️ **原书笔误**：正文写的是 `title.word_cound`（cound），**应为 `title.word_count`** —— Listing 4.12 与 4.13 的代码里都是 `word_count`。
>
> 其它 text 派生类型（`search_as_you_type`、`completion`）放在后面"高级类型"章节讲解，样例代码在 GitHub。

##### 4.5.2 The keywords data types（p131）

**keyword 家族 = `keyword` + `constant_keyword` + `wildcard`**。

###### THE KEYWORD TYPE（p131-132）

| 要点 | 说明 |
|---|---|
| 适用数据 | **结构化数据**，如 **pincodes（邮编）、银行账号、电话号码** —— **不需要做部分匹配、也不需要产出相关性结果** |
| 结果形态 | **二元输出**：**匹配就返回，不匹配就不返回**；**不关心匹配得多好，所以没有相关性评分** |
| 是否分析 | **字段原样保留（untouched）：不分词、不分析** |
| **优势** | **可用于数据聚合、range 查询、过滤与排序** |
| 语法 | `"field_name":{ "type": "keyword" }` |

**Listing 4.14：把 faculty 的 email 定义为 keyword（p131，原样保留）**

```json
PUT faculty
{
  "mappings": {
    "properties": {
      "email": { #A Define the email property
        "type": "keyword" #B Declaring email as keyword type
      }
    }
  }
}
```

> [!tip] 一个反直觉的性能建议（p132）
> **数值也可以声明为 keyword**。例：**`credit_card_number`（信用卡号）声明为 keyword 比声明为 `long` 访问更高效**。
> 代价：**这样的字段上没法做 range 查询**。
> **经验法则（rule of thumb）：如果数值字段不用于 range 查询，就建议声明成 keyword，检索更快。**

###### THE CONSTANT_KEYWORD TYPE（p132-133）

- 适用场景：**整个文档集合里某个字段的值都相同（irrespective of any number）**。
- 例子（书里原例）：**英国 2031 年人口普查**，每个公民的 `country` 字段**默认都应该是 "United Kingdom"**。
- **理想情况下，每篇文档索引时根本不必传 `country` 字段** —— 这正是 `constant_keyword` 的用武之地。

**Listing 4.15：census 索引，country 为 constant_keyword（p132，原样保留）**

```json
PUT census
{
  "mappings": {
    "properties": {
      "country":{
        "type": "constant_keyword",
        "value":"United Kingdom"
      }
    }
  }
}
```

**只索引名字、不带 country 字段的文档：**

```json
PUT census/_doc/1
{ "name":"John Doe" }
```

**照样能搜到：**

```json
GET census/_search
{
  "query": {
    "term": {
      "country": {
        "value": "United Kingdom"
      }
    }
  }
}
```

> [!note] 关键性质
> **`constant_keyword` 字段在该索引的每一篇文档里都持有完全相同的值**（在 mapping 里用 `value` 一次性声明）。

###### THE WILDCARD DATA TYPE（p133）

- **keyword 家族的另一个特殊类型，支持用通配符和正则表达式搜索数据**。
- 定义方式：mapping 里声明 **`"type": "wildcard"`**。
- 查询方式：发 **`wildcard` 查询**。

**Listing 4.16：通配符查询（p133，原样保留）**
（前提：已索引一篇含 `"description":"Null Pointer exception as object is null"` 的文档）

```json
GET errors/_search
{
  "query": {
    "wildcard": {#A Use a wildcard query
      "description": {
        "value": "*obj*" #B Search using wildcards
      }
    }
  }
}
```

> [!tip] 性能总结（p133）
> **keyword 字段高效且高性能，恰当使用能提升索引与搜索查询性能。**

##### 4.5.3 The date data type（p133-134）

- ES 提供 **date 类型**以支持**基于日期的索引与搜索操作**。
- **date 字段被视为结构化数据** → **可用于排序、过滤、聚合**。
- ES **解析字符串值并在其符合 ISO 8601 日期标准时推断为日期**：格式为 **`yyyy-MM-dd`**，带时间则 **`yyyy-MM-ddTHH:mm:ss`**。
- **JSON 没有日期类型** → 传入文档里的日期**以字符串表达**，由 ES 解析并恰当索引。
  例：`"article_date":"2021-05-01"` 或 `"article_date":"2021-05-01T15:45:50"` **都会被认为是 date 并按 date 类型索引**。

**Listing 4.17：创建带 date 类型的索引（p134，原样保留）**

```json
PUT flights
{
  "mappings": {
    "properties": {
      "departure_date_time":{
        "type": "date"
      }
    }
  }
}
```

索引航班文档时，写 `"departure_date_time" :"2021-08-06"`（或带时间 `"2021-08-06T05:30:00"`）都会按日期正常索引。

> [!warning] 动态映射 vs 已有 mapping 的日期处理差异（原书 NOTE，p134，必背）
> - **索引里没有 date 字段的 mapping 定义时**：ES 能成功解析 **`yyyy-MM-dd`（ISO）或 `yyyy/MM/dd`（非 ISO）** 两种格式。
> - **一旦我们创建了 date 的 mapping 定义**：**传入文档的日期格式必须符合 mapping 定义时指定的格式**。

**自定义日期格式（p134）**：

```json
"departure_date_time":{ #A Customizing the date format
  "type": "date",
  "format": "dd-MM-yyyy||dd-MM-yy" #B Date is set in any of these two values
}
```
→ 之后文档可以写 `"departure_date_time" :"06-08-2021"` 或 `"06-08-21"`。

**epoch 数字格式（p134，原样保留）**：

```json
{
  ...
  "string_date":{ "type": "date", "format": "dd-MM-yyyy" },
  "millis_date":{ "type": "date", "format": "epoch_millis" },
  "seconds_date":{ "type": "date", "format": "epoch_second"}
}
```

> [!note] 内部表示
> **给定的日期在内部都会被转换成 long 值，即"自 epoch（1970 年 1 月 1 日）以来的毫秒数"**，等价于 `epoch_millis`。
> ⚠️ 原文此处将格式名写作 **`epoc_milis`**（拼写错误），正确应为 **`epoch_millis`**。

**日期范围查询（p135，原样保留）**：

```json
"range": {#A A range query fetching documents between two dates
  "departure_date_time": {
    "gte": "2021-08-06T05:00:00",#B In between 5 and 5.30am
    "lte": "2021-08-06T05:30:00"
    }
}
```

**单字段接受多种日期格式（p135，用 `||` 分隔，原样保留）**：

```json
"departure_date_time":{
  "type": "date",
  "format": "dd-MM-yyyy||dd/MM/yyyy||yyyy-MM-dd||yyyy/MM/dd" #A Setting four different formats on the field
}
```

##### 4.5.4 Numeric data types（p135-136）

**Table 4.3：数值数据类型（p136，原样保留）**

| 类别 | 类型 | 说明 |
|---|---|---|
| **Integer types** | `byte` | Signed 8 bit integer |
| | `short` | Signed 16 bit integer |
| | `integer` | Singed 32 bit integer（⚠️ 原文 "Singed" 应为 Signed） |
| | `long` | Signed 64 bit integer |
| | `unsigned_long` | 64 bit unsigned integer |
| **Floating Point types** | `float` | 32 bit single precision floating-point number |
| | `double` | 64 bit double precision floating-point number |
| | `half_float` | 16 bit half precision floating-point number |
| | `scaled_float` | Floating-point number **backed by long** |

**语法**：`"field_name":{ "type": "short"}`

```json
"age":{
  "type": "short"
},
"grade":{
  "type": "half_float"
},
"roll_number":{
  "type": "long"
}
```

##### 4.5.5 The boolean data type（p136-137）

**mapping 定义（原样保留）**：

```json
PUT blockbusters
{
  "mappings": {
    "properties": {
       "blockbuster":{
        "type": "boolean"
      }
    }
  }
}
```

**索引两部电影（原样保留）**：

```json
PUT blockbusters/_doc/2
{
  "title":"Avatar",
  "blockbuster":true
}

PUT blockbusters/_doc/2
{
  "title":"Mulan",
  "blockbuster":"false"
}
```

> [!warning] 原书笔误（如实标注）
> 上面两个请求**都用了 `_doc/2`**（同一个 ID）——《Mulan》会把《Avatar》覆盖掉。按正文语境应为 **`_doc/1`（Avatar）与 `_doc/2`（Mulan）**。

| 要点 | 说明 |
|---|---|
| 接受 JSON boolean | `true` / `false` |
| **也接受"字符串化"的布尔值** | `"true"` / `"false"`（见 Mulan 的例子） |
| **空字符串 = false** | **`"blockbuster":""` 表示 false** |
| 查询方式 | **term 查询**（**boolean 属于结构化数据**） |

```json
GET blockbusters/_search
{
  "query": {
    "term": {
      "blockbuster": {
        "value": "true"
      }
    }
  }
}
```
→ 该查询会取回 Avatar（作为 blockbuster）。

##### 4.5.6 The range data type（p137-139）

**用途**：**表示字段的上界与下界**。例：为疫苗试验筛选志愿者，可按**年龄 25–50、51–70**、**收入水平**、**是否城市居民**等分群。

**边界操作符**：

| 方向 | 操作符 |
|---|---|
| 上界 | **`lte`**（≤）、**`lt`**（<） |
| 下界 | **`gte`**（≥）、**`gt`**（>） |

**可用的 range 类型**：**`date_range`、`integer_range`、`float_range`、`ip_range`**，以及 **`double_range`** 等。

###### THE DATE_RANGE TYPE EXAMPLE（p138-139）

**场景**：Venkat Subramaniam 的培训课程及其日期。

**Listing 4.18（p138，原样保留）**

```json
PUT trainings
{
  "mappings": {
    "properties": {
      "name":{ #A: The name of the training session
        "type": "text"
      },
      "training_dates":{ #B The training_dates is declared as date_range type
        "type": "date_range"
      }
    }
  }
}
```

**索引三门课（原样保留）**：

```json
PUT trainings/_doc/1 #A First document
{
  "name":"Functional Programming in Java",
  "training_dates":{ #B Set of training dates
    "gte":"2021-08-07",
    "lte":"2021-08-10"
  }
}
PUT trainings/_doc/2 #C First document
{
  "name":"Programming Kotlin",
  "training_dates":{#D Set of training dates
    "gte":"2021-08-09",
    "lte":"2021-08-12"
  }
}

PUT trainings/_doc/3 #E First document
{
  "name":"Reactive Programming",
  "training_dates":{ #F Set of training dates
    "gte":"2021-08-17",
    "lte":"2021-08-20"
  }
}
```

**Listing 4.19：查两个日期之间的课程（p139，原样保留）**

```json
GET trainings/_search
{
  "query": {
    "range": { #A We use a range query to search
      "training_dates": {# Search for course between these two dates
        "gt": "2021-08-10",
        "lt": "2021-08-12"
      }
    }
  }
}
```

→ 命中 **《Programming Kotlin》**（第二篇文档，其 2021-08-09 ~ 2021-08-12 与该区间重叠）。

> [!note] 要点
> **`date_range` 类型字段期望两个值：一个上界和一个下界**，通常用 `gte` / `lt` 等缩写表示。

##### 4.5.7 The IP (`ip`) address data type（p140）

- ES 提供专门的 **`ip` 类型**支持**网际协议地址**，**同时支持 IPv4 与 IPv6**。
- 定义：`"field":{"type": "ip"}`

```json
PUT networks
{
  "mappings": {
    "properties": {
      "router_ip":{ "type": "ip" } #A Type of the field is ip
    }
  }
}
```

```json
PUT networks/_doc/1
{
  "router_ip":"35.177.57.111" #A Indexing a document with an ip address
}
```

**用 term 查询按 CIDR 网段搜（原样保留）**：

```json
GET networks/_search
{
  "query":{
    "term": { #A Term level search for IP addresses
      "router_ip": { "value": "35.177.0.0/16" }#B Search for IPs in this range
    }
  }
}
```

#### 4.6 Advanced data types（p140）

> [!note] 原书取舍（p140）
> 覆盖全部数据类型会让书臃肿，作者**有选择地只讲最重要、最可能有用的高级类型**；其余类型的示例放在 GitHub。

##### 4.6.1 The Geopoint (`geo_point`) data type（p141-144）

- 位置数据用 **`geo_point`** 类型表示 —— **代表经度（longitude）和纬度（latitude）**，可用于**定位餐厅、学校、高尔夫球场**等。

**Listing 4.20：restaurants 索引，address 为 geo_point（p141，原样保留）**

```json
PUT restaurants
{
  "mappings": {
    "properties": {
      "name":{
        "type": "text"
      },
      "address":{
        "type": "geo_point"
      }
    }
  }
}
```

**Listing 4.21：索引一家餐厅（p141，原样保留）**

```json
PUT restaurants/_doc/1
{
  "name":"Sticky Fingers",
  "address":{ #A The address is provided as a pair of longitude and latitude
    "lon":"0.1278",
    "lat":"51.5074"
  }
}
```

**用 `geo_bounding_box` 查询取回周长范围内的餐厅（p141-143，图 4.9：伦敦市中心的地理包围盒）**

> [!info] 建议复习原书图表：第 142 页 - 图 4.9（伦敦市中心某位置的地理包围盒）
> 一句话概括：用 **`top_left` 与 `bottom_right` 两个经纬度点**在兴趣点周围**框出一个矩形区域**；
> 核心结论是 **geo 查询的本质是"用两个 geo_point 定义一个矩形，落进矩形的文档才命中"**，而**这两个点填错是最常见的错误**。

**Listing 4.22（p143，原样保留）**

```json
GET restaurants/_search
{
  "query": {
    "geo_bounding_box":{
      "address":{#A The top_left part of the box
        "top_left":{
          "lon":"0",
          "lat":"52"
        },
        "bottom_right":{#B The bottom_right part of the box
          "lon":"1",
          "lat":"50"
        }
      }
    }
  }
}
```

> [!warning] 常见错误（原书 NOTE，p143）
> 用 `geo_bounding_box` 搜地址时，常见错误是**给 `top_left` 与 `bottom_right` 填了错误的输入**。
> **务必确认这两个输入的经纬度真的能构成一个包围盒**。

**geo_point 的四种输入格式（p143，原样保留）**

| Format | Explanation | Example |
|---|---|---|
| **Array** | Geo-point represented as an array. Note the order of geo-point inputs - **it takes lon and lat** (not the other easy as string format considers). | `"address":[0.12,51.5]` |
| **String** | Geo-point as string data with **lat and lon** data. | `"address":"51.5,0.12"` |
| **Geohash** | Geohash is an **encoded string formed from hashing the longitude and latitude coordinates**. The alphanumeric string points to a place on the earth | `u10j4` |
| **Point** | Known as a **well-known-text (KWT)**, the POINT represents a precise location on a map. The **WKT is a standard mechanism to represent the geometrical data**. | `POINT(51.5,-0.12)` |

> [!warning] 顺序陷阱 + 原书笔误
> - **数组格式是 `[lon, lat]`，字符串格式是 `"lat,lon"`** —— **两者顺序正好相反**，这是最易踩的坑。
> - 原文把 well-known-text 缩写写作 **KWT**，标准写法应为 **WKT**（表中后半句也写作 WKT）；另 "not the other easy" 疑为 "not the other way" 之误。

##### 4.6.2 The object data type（p144-148）

**动机**：数据常呈**层级结构** —— 例：一封 email，顶层有 `subject`，内层对象放 `attachments`，attachments 里又有 `filename`、`filetype` 等。
**JSON 允许这种层级嵌套，ES 用 `object` 类型来表示对象层级。**

**Listing 4.23：emails 模型的 schema（p144，原样保留）**

```json
PUT emails
{
  "mappings": {
    "properties":{#A The top level properties for the emails index
      "to":{
        "type": "text"
      },
      "subject":{
        "type": "text"
      },
      "attachments":{#B The inner object consisting of second level properties
        "properties": {
          "filename":{
            "type":"text"
          },
          "filetype":{
            "type":"text"
          }
        }
      }
    }
  }
}
```

**Listing 4.24：`GET emails/_mapping` 的响应（p145，原样保留）**

```json
{
  "emails" : {
    "mappings" : {
      "properties" : {#A Attachments is an inner object with other fields
        "attachments" : {#B The type is hidden here but it’s object by default
          "properties" : {
            "filename" : {
              "type" : "text",#C Field’s type shown as expected
              ...
}
```

> [!note] 观察点（p145）
> **`attachments` 的 `object` 类型是"藏起来"的** —— 取 mapping 时，其它字段都会显示数据类型，**但 `attachments` 不会显示**，因为**内层对象的 object 类型由 ES 默认推断**。

**Listing 4.25 / 4.26：索引并搜索内层对象字段（p145，原样保留）**

```json
PUT emails/_doc/1
{
  "to:":"johndoe@johndoe.com",
  "subject":"Testing Object Type",
  "attachments":{
    "filename":"file1.txt",
    "filetype":"confidential"
  }
}
```

```json
GET emails/_search
{
  "query": {
    "term": {
      "attachments.filename.keyword": "file1.txt"
    }
  }
}
```

> [!note] 为什么用 `term` + `.keyword`
> 因为要**精确匹配字段值**（`file1.txt`），所以用 **term 查询打在 keyword 子字段**上。

###### LIMITATION OF AN OBJECT TYPE（p145-148，本章最重要的坑）

**Listing 4.27：索引带多个附件的文档（p146，原样保留）**

```json
PUT emails/_doc/2
{
  "to:":"mrs.doe@johndoe.com",
  "subject":"Multi attachments test",
  "attachments":[{
    "filename":"file2.txt",
    "filetype":"confidential"
  },{
    "filename":"file3.txt",
  "filetype":"private"
  }]
}
```

**Table 4.x：附件名与密级（p146）**

| Attachment Name | File Type |
|---|---|
| file2.txt | **confidential** |
| file3.txt | **private** |

**需求**：搜 `filename = file2.txt` **且** `filetype = private`。**按数据应该没有结果**（file2.txt 的密级是 confidential）。

**Listing 4.28：bool + 两个 term（p147，原样保留）**

```json
GET myemails/_search #A Bool query search for a match with a filename and filetype
{
  "query": {
    "bool": {#B The query is defined as a bool query
      "must": [ #C The must clause defining the mandatory clauses
        {"term": { "attachments.filename.keyword": "file2.txt"}},
        {"term": { "attachments.filetype.keyword": "private" }}
      ]
    }
  }
}
```

> [!warning] 实际返回了（错误的）结果
> ES **愉快地匹配了条件并返回了该文档** —— 而按数据这不该命中。
> **这就是 object 数据类型失效的地方：它无法维护内层对象之间的关系。**
>
> **根因（p147-148）**：**内层对象没有被存成独立文档，而是被扁平化（flattened）**了：
> ```json
> {
>   ...
>   "attachments.filename" :["file1.txt","file2.txt","file3.txt"]
>   "attachments.filetype":["private","confidential"]
> }
> ```
> 文件名被收集成数组存在 `attachments.filename`，密级同理。**由于这种存储方式，二者之间的关系丢失了** —— 我们无法判断 `file1.txt` 到底是 private 还是 confidential。
>
> ⚠️ **原书索引名不一致**：Listing 4.28 查的是 **`myemails`**，而前面创建/索引的是 **`emails`**。应视为笔误。

##### 4.6.3 The nested data type（p148-150）

**定义**：**`nested` 类型是 `object` 类型的专用形式**，它**维护文档中对象数组之间的关系**。
**当 nested 类型表示内层对象数组时，每个独立对象被作为隐藏文档（hidden document）存储和索引。**

**Listing 4.29：nested 类型的 mapping（p148，原样保留）**

```json
PUT emails_nested
{
  "mappings": {
    "properties": {
      "attachments": {
        "type": "nested",#A The attachments field is declared as nested type
        "properties": {
          "filename": {#B The field is declared as keyword to avoid tokenizing
            "type": "keyword"
          },
          "filetype": {
            "type": "text" #C We can leave this field as text
          }
        }
      }
    }
  }
}
```

> [!note] 为什么 `filename` 要设成 keyword？（p148）
> 值 `file1.txt` 会被**分词**成 `file1` 和 `txt`。结果：搜 `file1.txt + private` 可能**因为两条记录都有 `txt` 这个共同词元而误匹配**。
> **为了避免这个，干脆把 `filename` 设为 keyword 字段。**
> （这也解释了前面 Listing 4.28 为什么用 `attachments.filename.keyword`。）

**Listing 4.30：索引一个 nested 文档（p149，原样保留）**

```json
PUT emails_nested/_doc/1
{
  "attachments" : [#A Provide a couple of objects as attachments
    {
      "filename" : "file1.txt",
      "filetype" :  "confidential"
    },
    {
      "filename" : "file2.txt",
      "filetype" :  "private"
    }
  ]
}
```

**Listing 4.31：nested 查询（p149，原样保留）**

```json
GET emails_nested/_search
{
  "query": {
    "nested": { #A Formulating a nested query to fetch data from nested fields
      "path": "attachments",#B Path points to the name of the nested field
      "query": {
        "bool": {
          "must": [#C Search clauses: must match with file1.txt and private
            { "match": { "attachments.filename": "file1.txt" }},
            { "match": { "attachments.filetype":  "private" }}
          ]
        }
      }
    }
  }
}
```

| 对比 | `object` | `nested` |
|---|---|---|
| 存储 | **内层对象被扁平化**，不存成独立文档 | **每个内层对象作为隐藏文档独立存储与索引** |
| 是否保持关系 | ❌ **关系丢失**，产生**假阳性** | ✅ **维护对象之间的关联** |
| 查询 | 普通 `term` / `bool` | 必须用 **`nested` 查询**，靠 **`path`** 指向 nested 字段 |
| 本例结果 | **错误地返回文档** | **正确地返回空结果** |

> [!warning] 原书正文与代码不符（如实标注，p149）
> 正文说查询条件是 `file1.txt` + `private`，并称"this combination doesn't exist"（file1.txt 的密级是 confidential）；
> 但 **Listing 4.30 索引的数据里 file1.txt 是 `confidential`、file2.txt 是 `private`** —— 结论（无结果）是一致的，只是正文中 "4.30" 的引用与数据描述略有出入。笔记保留原样。

> [!note] 关于数组（原书侧栏，p150，必记三点）
> 1. **ES 里没有数组数据类型**。但**可以给任意字段塞多个值**，从而把该字段表示成数组：`"name": "John Doe"` → `"name": ["John Smith", "John Doe"]`。
> 2. **动态映射时数组的类型如何推导？** → **由数组中第一个元素的类型决定**。例：`"John Smith"` 是字符串，所以 `name` 是 **text** 类型，**尽管它表现为数组**。
> 3. ⚠️ **数组里不能混类型**：`"name": ["John Smith", 13, "Neverland"]` 是**非法的（illegal）**，不被允许。

##### 4.6.4 Flattened (`flattened`) data type（p150-152）

**动机**：一般情况下每个字段都被当成独立字段分析存储。但有时**不需要把所有子字段都当独立字段索引** —— 例如**聊天系统的消息流、足球比赛的实时文字评论、医生给病人做的随诊笔记**。这类数据**可以作为一个大 blob 装载**，而不必显式声明每个字段。

**机制**：**`flattened` 类型以"一个或多个子字段"的形式持有信息，每个子字段的值都作为 keyword 索引** —— **没有值被当成 text 字段，因此不经历文本分析过程**。

**Listing 4.32（p150，原样保留）**

```json
PUT consultations
{
  "mappings": {
    "properties": {
      "patient_name":{
        "type": "text"
      },
      "doctor_notes":{# A This field composes of any number of fields
        "type": "flattened" #B Field is declared as flattened
      }
    }
  }
}
```

**索引一篇会诊记录（原样保留）**

```json
PUT consultations/_doc/1
{
  "patient_name":"John Doe",
  "doctor_notes":{# The flattened field can hold any number fields
    "temperature":103,# All these fields are indexed as keywords
    "symptoms":["chills","fever","headache"],
    "history":"none",
    "medication":["Antibiotics","Paracetamol"]
  }
}
```

> [!note] 关键点
> **`doctor_notes` 里的这些内部字段（temperature / symptoms / history / medication）我们在 mapping 里并没有声明** —— 因为它是 flattened 类型，**所有值都按 keyword 索引，分析器在数据索引时被"挡在门外（at bay）"**。

**搜索（原样保留）**

```json
GET consultations/_search
{
  "query": {
    "match": {
      "doctor_notes": "Paracetamol" # Searching for patient’s medication
    }
  }
}
```

**Listing 4.34：flattened 上的复合查询（p151，原样保留）**

```json
GET consultations/_search
{
  "query": {
    "bool": {
      "must": [{"match": {"doctor_notes": "headache"}},
       {"match": {"doctor_notes": "Antibiotics"}}],
      "must_not": [{"term": {"doctor_notes": {"value": "diabetics"}}}]
    }
  }
}
```
→ 命中 John Doe：他有头痛、在吃抗生素，且**不是**糖尿病患者。

> [!tip] 适用与代价（p152）
> **适用场景**：**预期会随性地出现大量字段、且不可能提前为它们全都定义 mapping** 的场景。
> ⚠️ **代价：flattened 字段的子字段永远是 keyword 类型**（不能做全文分析）。

##### 4.6.5 The Join (`join`) data type（p152-154）

> [!warning] 前置立场（p152，呼应第 1、3 章）
> **每篇被索引的文档都是独立的，与该索引里任何其它文档都没有关系** —— **ES 通过反规范化（de-normalize）数据来换取索引与搜索的速度与性能**。
> **在 ES 里维护关系要谨慎使用（advised under caution）**；若确实需要父子关系，才用 `join` 类型。

**示例：医生 - 病人（一对多）** —— 一个医生有多个病人，每个病人归属一个医生。

**Listing 4.36：doctors 索引的 schema（p152，原样保留）**
（⚠️ 正文称 "The query 4.35 here is preparing the doctors index"，但代码标号是 **Listing 4.36** —— 原书编号不一致）

```json
PUT doctors
{
  "mappings": {
    "properties": {
      "relationship":{#A declare a property as join type
        "type": "join",
        "relations":{
          "doctor":"patient" #B Names of the relations
        }
      }
    }
  }
}
```

**两个要点**：
1. 声明一个 **type 为 `join`** 的 `relationship` 属性；
2. 声明 **`relations`** 属性并写明关系名（`doctor:patient`、`teacher:students`、`parent:children` 等）。

**Listing 4.37：索引医生（父）文档（p153，原样保留）**

```json
PUT doctors/_doc/1
{
  "name":"Dr Mary Montgomery",
  "relationship":{
    "name":"doctor" #A The relationship attribute must be one of the relations
  }
}
```

**Listing 4.38：为这位医生创建两个病人（p153，原样保留）**

```json
PUT doctors/_doc/2?routing=mary #A Documents must have the routing flag set
{
  "name":"John Doe",
  "relationship":{#B Define the type of relationship in this object
    "name":"patient",#C The document is a patient
    "parent":1#D Patient’s patent (doctor) is document with ID 1
  }
}

PUT doctors/_doc/3?routing=mary
{
  "name":"Mrs Doe",
  "relationship":{
    "name":"patient",
    "parent":1
  }
}
```

> [!warning] 必考：`?routing=` 为什么必须带？（p153）
> **父文档与关联的子文档会被索引到同一个分片**，**以避免跨分片搜索的开销**。
> 因为**文档必须共存（co-exist）**，所以**URL 里必须带 routing 参数** —— **routing 是决定文档落在哪个分片的函数**。
> （本书前面第 3.5 节已讲过路由算法；此处正文误写为 "Chapter 4 on Working with Documents"，路由算法实际在第 3 章，且"Working with Documents"是第 5 章。）

**Listing 4.39：查某医生的所有病人（p154，原样保留）**

```json
GET doctors/_search
{
  "query": {
    "parent_id":{
      "type":"patient",
      "id":1
    }
  }
}
```

> [!note] `parent_id` 查询
> 需要两个参数：**子类型（`patient`）** 与 **父的 ID（Dr Montgomery 的文档 ID = 1）**。
> 结果返回 Dr Montgomery 的病人 —— **Mr 和 Mrs Doe**。

> [!warning] 性能红线（原书 NOTE，p154）
> **在 ES 里实现父子关系会有性能影响。**
> 正如第 1 章所说，**如果你在考虑文档间的关系，ES 可能并不是正确的工具** —— **请审慎（judiciously）使用这个特性**。

##### 4.6.6 Search as you type data type（p154-156）

- 这个功能有**几个名字**：**search as you type / typeahead / autocomplete / suggestions**。
- ES 提供 **`search_as_you_type`** 类型支持它。**幕后，ES 会很努力地把标为 `search_as_you_type` 的字段索引成 n-grams。**

**Listing 4.40（p154，原样保留）**

```json
PUT tech_books
{
  "mappings": {
    "properties": {
      "title": {
        "type": "search_as_you_type"#A The title supports typeahead feature
        }
      }
    }
  }
}
```

**Listing 4.41：索引几本书（p155，原样保留）**

```json
PUT tech_books4/_doc/1
{ "title":"Elasticsearch in Action" }

PUT tech_books4/_doc/2
{ "title":"Elasticsearch for Java Developers" }

PUT tech_books4/_doc/3
{ "title":"Elastic Stack in Action" }
```

> [!warning] 原书不一致（如实标注）
> - **Listing 4.40 创建的索引叫 `tech_books`，但 Listing 4.41 索引文档时用的是 `tech_books4`**（后面的搜索也用 `tech_books4`）。
> - 正文还有一句 "The notable point from the **listing 4.41**"，但对应内容其实是 Listing 4.40 的 mapping。
> 两处均为原稿编号/命名不一致，笔记保留原文。

**Table 4.x：引擎自动创建的子字段（p155，原样保留）**

| Fields | 说明 | 例子 |
|---|---|---|
| **`title._index_prefix`** | The analyser of `title_3gram` will be wrapped with an **edge n-gram token filter** | Generates edge ngrams for the field `title._3grams` |
| **`title._2gram`** | The analyser of `title` will be wrapped up with the **shingle token filter of shingle size 2** | Generates two tokens for the given text. For example, the 2grams for "action" word ar: `["ac","ct","ti","io","on"]` |
| **`title._3gram`** | The analyser of `title` will be wrapped up with the **shingle token filter of shingle size 3** | Generates three tokens for the given text. For example, the 3grams for "action" word ar: `["act", "cti","tio","ion"]` |
| **`title`** | The **default analyser** will be applied if no configured analyser is found | If a standard analyzer is used, the title gets tokenized and normalized based on the standard analyzer's rules |

**Listing 4.42：在 search_as_you_type 字段及其子字段上搜索（p156，原样保留）**

```json
GET tech_books4/_search
{
  "query": {
    "multi_match": {
      "query": "in",
      "type": "bool_prefix",
      "fields": ["title","title._2gram","title._3gram"]
    }
  }
}
```

→ 返回 **《Elasticsearch in Action》和《Elastic Stack in Action》**。
用 **`multi_match`** 是因为要**跨多个字段搜同一个值** —— `title`、`title._2gram`、`title._3gram`、`title._index_prefix`。

> [!note] Ngrams / Edge ngrams / Shingles（原书侧栏，p156，第 7 章 Text Analysis 会展开）
> | 概念 | 定义 | 以 `action` 为例 |
> |---|---|---|
> | **n-grams** | **给定大小的一串字符序列**，可有 2-ngrams、3-ngrams 等 | 3-gram：`["act", "cti","tio","ion"]`；bi-gram(2)：`["ac", "ct","ti","io","on"]` |
> | **edge n-grams** | n-grams 的变体，**n-gram 的起点被锚定在单词开头** | `["a", "ac","act","acti","actio","action"]` |
> | **shingles** | **词级别的 n-grams（word n-grams）** | 句子 "Elasticsearch in Action" → `["Elasticsearch", "Elasticsearch in", "Elasticsearch in Action", "in", "in Action", "Action"]` |

#### 4.7 Multiple data types（p156-157）

**语法（原样保留）**：

```json
 "my_field1":{
   "type": "text",#A Declare the type of my_field1
   "fields": {#B Define a fields object to enclose more types
     "kw":{ "type":"keyword" }#C Declare additional field with a label "kw"
   }
 }
```

- `my_field1` **既被索引为 text，也被索引为 keyword**。
- **当 text 用 → 查询里就写 `my_field1`**；**当 keyword 用 → 写 `my_field1.kw`（点号记法）**。

**Listing 4.43：一个字段三种类型（p157，原样保留）**

```json
PUT emails
{
  "mappings": {
    "properties": {
      "subject":{
        "type": "text",#A The text type
        "fields": {
          "kw":{ "type":"keyword" },#B The subject is also a keyword
          "comp":{ "type":"completion" }#C Subject is completion type too
        }
      }
    }
  }
}
```

| 想用的类型 | 访问字段名 |
|---|---|
| text | `subject` |
| keyword | **`subject.kw`** |
| completion | **`subject.comp`** |

#### 4.8 小结（p158）

- 每个文档由**带值的字段**组成，**每个字段都有一个数据类型**；ES 提供**丰富的数据类型**来表示这些值。
- **ES 在索引和搜索数据时遵循一套规则** —— 这些规则叫 **mapping rules**，让 ES 知道如何处理各种数据形状。
- **mapping rules 由动态映射或显式映射两种过程形成。**
- **Mapping 是一种提前创建字段 schema 定义的机制**；ES **在索引文档时查阅这些 schema 定义**，从而让数据被分析并存储，以便更快检索。
- ES 也有**默认映射（dynamic mapping）特性** —— 可以让 ES **在第一次见到某个字段时**推导 mapping。
- **虽然动态映射很顺手（尤其在开发期），但如果我们更了解自己的数据模型，最好提前创建 mapping。**
- ES 提供广泛的数据类型：**text、boolean、数值、date** 等，并延伸到复杂字段：**join、completion、geopoints、nested** 等。

> [!question] 第 4 章自测
> 1. 动态映射下，`release_year` 的值为 `dd/MM/yyyy` 会推导成什么类型？显式声明 date 时的默认格式又是什么？
> 2. 为什么 ES 不允许修改已有字段的类型？出路是什么？reindex 的四步是什么？
> 3. 什么是 type coercion？`"age":"23"` 索引进 `short` 字段会怎样？
> 4. text 与 keyword 的根本区别？为什么动态映射会给字符串字段默认加一个 `.keyword`？
> 5. `constant_keyword` 解决什么问题？`wildcard` 属于哪个家族？
> 6. date 类型内部以什么形式存储？如何在一个字段上接受四种日期格式？
> 7. **object 类型的致命缺陷是什么？** 扁平化后的数据结构长什么样？`nested` 怎么解决？查询语法有何不同？
> 8. 数组在动态映射时类型如何推导？数组能不能混类型？
> 9. `flattened` 类型的子字段是什么类型？适合什么场景？
> 10. join 类型为什么必须带 `routing`？查某父的所有子用什么查询？
> 11. `search_as_you_type` 自动生成哪几个子字段？n-gram 与 edge n-gram 的区别？

---

### 第 5 章 Working with documents（p159）

> [!abstract] 本章主线
> 文档级 CRUD 全览：**索引 → 读取 → 更新 → 删除 → 批量 → 重建索引**。
> 本章五个话题：**索引/读取/reindex 文档 → 操纵与调整响应 → 用 API 与查询方式更新/删除 → 脚本化更新 → 批量索引**。
> 本章代码：GitHub 上的 *Kibana Script for Ch5. Working with Documents*。

**ES 暴露的四类文档 API（p159）**：

| API | 作用 |
|---|---|
| **document indexing APIs** | 把文档索引进 ES |
| **read and search APIs** | 让客户端从 ES 取文档 |
| **update APIs** | 修改文档的字段 |
| **delete APIs** | 从存储中移除文档 |

**按粒度分为两类（p159-160）**：

| 类别 | 说明 | 典型场景 |
|---|---|---|
| **Single document APIs** | 用合适的端点，**逐篇**执行索引、取回、修改、删除 | 处理**事件型**数据：电商应用产生的**订单**、一组 Twitter 账号的**推文**等 |
| **Multi-document APIs** | **批量**处理文档 | 把**含数百万条记录的产品目录**从数据库导入 ES → 用 **`_bulk` 端点**分批导入 |

- 此外 ES 还暴露**基于查询的高级 API**：可以**用复杂查询删/改一批符合条件的文档**。
- 最后可以用 **re-indexing APIs** 把数据从一个索引搬到另一个索引 —— **reindex 帮助我们在生产环境不停机迁移数据**（但要考虑性能影响）。

> [!note] 术语澄清
> 就像往关系数据库**插入记录**一样，我们把数据（文档）加进 ES。**这些文档位于一个叫 index（索引）的逻辑桶里。把文档持久化到这些索引的动作就叫 indexing（索引）。**
> 所以**听到 indexing 时，它无非就是"把文档存储/持久化进 Elasticsearch"**。
>
> **文本分析（text analysis）**：**文档在被存储之前会经历文本分析过程**。该过程**把数据准备好，使之适用于各种搜索与分析特性**。**正是这个分析赋予了搜索引擎提供相关性与全文检索的能力。**

##### 5.1.1 Document APIs（p160）

- 通过 **HTTP 上的 RESTful API** 与 ES 通信；**单文档 API 可完成基本 CRUD**。
- 也有**面向多文档**的 API。
- 学习索引前必须先理解一个概念：**文档标识符（document identifiers）**。

###### DOCUMENT IDENTIFIERS（p161）

| 场景 | 谁提供 ID |
|---|---|
| **业务上有明确身份**的文档 | **用户提供**。例：《The Godfather》给 id=1，《Shawshank Redemption》给 id=2。**这些标识符类似关系数据库的主键，在文档生命周期内与之绑定**（除非刻意改动） |
| **事件流型**文档 | **系统生成随机标识符（UUID）**。例：**自动驾驶汽车**向服务器发**成千上万条告警和心跳** —— 每条消息不需要有序列化的 ID，**有唯一随机 ID 即可** |

> [!warning] PUT vs POST 的硬性约定（必背）
> | 情况 | HTTP 动词 |
> |---|---|
> | **客户端提供了标识符** | **PUT** |
> | **客户端没有提供标识符** | **POST**（文档索引后**继承系统生成的标识符**） |
>
> 两种方法都能完成"索引一篇新文档"。

###### INDEXING A DOCUMENT WITH AN IDENTIFIER（PUT，p161）

**语法**：`PUT <index_name>/_doc/<identifier>`

**Listing 5.1：索引一篇新文档进 movies 索引（p161，原样保留）**

```json
PUT movies/_doc/1 #A Document indexing url
{ #B Body of the request
  "title":"The Godfather", 
  "synopsis":"The aging patriarch of an organized crime dynasty transfers control of his clandestine empire to his reluctant son"
}
```

**Table 5.1：PUT URL 的各组成部分（p162，原样保留）**

| 部分 | 说明 |
|---|---|
| **PUT** | The HTTP verb indicates that we are asking the server to create a new resource. The usual convention for a PUT action is to send some data to the resource URL so the server will create the new resource in its store. |
| **movies** | The name of the index where we want our movie document to persist. |
| **_doc** | The endpoint of the service call. In the earlier Elasticsearch versions (before 5.x), the URL had a type associated with it (something like `movies/movie/1`). The type of the document was deprecated and, hence, a generic endpoint `_doc` was amended to the URL (making it `movies/_doc/1`). |
| **1** | The path parameter to indicate the resource's identifier (the movie document's identifier). |

> [!tip] 从 Kibana 导出 cURL（p163）
> Kibana 把 URL 缩短了好看，**幕后它会把服务器细节补进请求**（因为每个 Kibana 实例都**隐式连接到 ES 服务器**，连接信息在 **`kibana.yml`** 配置文件里定义）。
> cURL 形式：
> ```bash
> curl -XPUT "http://localhost:9200/movies/_doc/1" -H 'Content-Type: application/json' -d'{ "title":"The Godfather", "synopsis":"The aging patriarch .."}')
> ```
> 在 Kibana DevTools 里点**扳手图标（spanner icon）→ "Copy as cURL"** 即可复制（图 5.2，p163）。
> 同处还可以点 **Auto indent** 链接把代码按 JSON 方式缩进。

**响应剖析（图 5.3，p164）**：

| 属性 | 含义 |
|---|---|
| **`result`** | 表明操作动作。**`created`** 表示成功索引了一篇新文档 |
| **`_index` / `_type` / `_id`** | 从传入请求派生并赋给文档 |
| **`_version`** | **该文档的当前版本**；这里的 `1` 表示第一版。**如果我们修改并重新索引文档，这个数字会递增** |
| `_shards` | 表明文档到存储的旅程已完成 |

> [!warning] 重复执行同一个 PUT 会怎样（p164）
> **`result` 会变成 `updated`，version 会递增。每执行一次查询，版本就会更新。**
> ⚠️ 也就是说 **PUT `_doc/<id>` 是"存在即整篇替换"** —— 要防覆盖请用下面的 `_create`。

**顺带发生的两件事（p164）**：
1. **movies 索引原本并不存在** —— 服务器发现索引不存在，**自作主张为我们创建了 movies 索引**；
2. **该索引的 schema 也不存在** —— **服务器通过分析传入的第一篇文档推导出了 schema**（参见第 4 章 4.1.2 节）。

###### INDEXING A DOCUMENT WITHOUT AN IDENTIFIER（POST，p164-165）

**Listing 5.2（p165，原样保留）**

```json
POST myindex/_doc #A The URL has no identifier attached to it
{ 
  "title":"Elasticsearch in Action" #B The request body is a JSON document
}
```

**Listing 5.3：索引一条不指定 ID 的影评（p165，原样保留）**

```json
POST movies_reviews/_doc
{
  "movie":"The Godfather",
  "user":"Peter Piper",
  "rating":4.5,
  "remarks":"The movie started with a ..."
}
```

> [!note] 结果（图 5.4，p165）
> 响应里 **`_id` 是随机生成的数据**，其余信息与之前的 PUT 请求相同。

###### When to use PUT and/or POST（p167）

| 用 PUT | 用 POST |
|---|---|
| **想掌控标识符，或已经知道这些文档的 ID** | **文档没有业务身份** |
| 你的**领域对象**可能有**预定义的身份策略（如主键）**，你想沿用 | 典型：**流数据或时序事件** —— 行情服务器的**报价**、**股价波动**、云服务的**系统告警**、**推文**、自动驾驶汽车的**心跳** |
| **已知 ID → 可以用文档 API 按 ID 取回** | ID 随机 → **要取回通常得写搜索查询** |

> [!warning] 原书示例与结论不一致（如实标注，p167）
> 正文说"如果想掌控标识符就用 PUT"，但紧接着给的示例代码写的是 **`POST movies/_doc/1`**（带 ID 却用 POST）。
> **文字结论与代码示例矛盾**。按正文结论（也是 ES 惯例），**带 ID 应用 PUT**。

###### USING `_create` TO AVOID OVERRIDING A DOCUMENT（p167-168）

**问题**：文档索引 API **不关心文档是否已存在**。第一次索引就创建；再次索引同一文档，**即使内容与之前完全不同也会被保存**。**ES 不阻止覆盖操作，责任被下放给应用或用户。**

**Listing 5.4（p167，原样保留）** —— 把一条 tweet 索引进 movies 的 ID 1：

```json
PUT movies/_doc/1 
{
  "tweet":"Elasticsearch in Action 2e is here!" #A Not a movie but a tweet
}
```
→ 原来 ID=1 的《The Godfather》**被整篇覆盖**。

**解法：用 `_create` 端点替代 `_doc`**

**Listing 5.5（p168，原样保留）**

```json
PUT movies/_create/100
{
  "title":"Mission Impossible",
  "director":"James Cameron"
}
```

**Listing 5.6：试图再覆盖（p168，原样保留）**

```json
PUT movies/_create/100 #A Index a tweet in place of an existing movie
{
  "tweet":"A movie with popcorn is so cool!" #B Not a movie but a tweet
}
```

**抛出的错误**：

```json
{
"type" : "version_conflict_engine_exception",
"reason":"[100]:version conflict,document already exists(current version[1])"
 }
```

> [!note] `_create` vs `_doc` 的区别（一句话）
> **`_create` 不允许用同一个 ID 再次索引；`_doc` 毫不在意。**
> 如果**你的本意就是要更新**，把 `_create` 换回 `_doc` 即可。
> **想保护文档不被意外覆盖 → 用 `_create` API。**

###### Disabling index autocreation（p169）

**ES 默认会在索引不存在时自动创建它。要限制这个特性，需要把 `action.auto_create_index` 设为 `false`**，两种方式：

1. 在 **`elasticsearch.yml`** 配置文件里把该开关设为 false；
2. 通过 **`_cluster/settings`** 端点显式设置。

**Listing 5.7（p169，原样保留）**

```json
PUT _cluster/settings
{
  "persistent": {
    "action.auto_create_index": "false" 
  }
}
```

> [!note] 用途
> 设了之后，`PUT my_new_index/_doc/1` 会**失败**。
> 适用场景：**你已经手工创建好了索引（多半带预定义的 settings 和 mapping schema），不想再允许按需创建索引**。
> ⚠️ 正文此处写 "Chapter 5: Index Management"，但索引操作实际在第 6 章 Indexing Operations（原书编号不一致）。

##### 5.1.2 Mechanics of indexing（索引机制，p169-171）

> [!info] 建议复习原书图表：第 170 页 - 图 5.5（Mechanics of indexing documents）
> 一句话概括：文档先按**路由算法**落到某个分片 → 进**分片内存缓冲区** → 每 **1 秒 refresh** 一次生成**新段（segment）**（含文档数据与 **倒排索引**）→ 先写**文件系统缓存**再**提交到物理磁盘**；
> 核心结论是 **ES 的"近实时"来源于 refresh：文档只有在 refresh 成段之后才对搜索可见**，I/O 昂贵所以 Lucene 靠攒批来避免频繁写盘。

**完整流程（p169-171）**：

1. 引擎**根据路由算法**（见 3.5 节）**决定文档住进哪个分片**；
2. **每个分片都有 heap 内存**，文档被索引时**先被推进分片的 in-memory buffer**，**一直待在那里直到 refresh 发生**；
3. **Lucene 的调度器每 1 秒发出一次 refresh**，收集内存缓冲区里所有文档，**用这些文档创建一个新段（segment）**；
4. **段由文档数据和倒排索引构成**；**数据先写到文件系统缓存，然后提交到物理磁盘**；
5. **文档一旦被移进段，就对搜索可见了。**

**段合并策略（图 5.6，p171）**：

- push 完文档到新段之后，Lucene **等到三个段形成**，然后用 **three-segments-merge pattern（三段合并模式）**合并它们 —— **每凑够三个段就合并出一个新段**，然后再等下三个，如此往复。

> [!note] 段的不可变性（p171，必背）
> - 在 **1 秒 refresh 间隔**里，**一个新段被创建来容纳内存缓冲区里收集到的所有文档**；
> - **分片（Lucene 实例）的 heap 内存决定了在 flush 到文件存储之前，内存缓冲区能装多少文档**；
> - **Lucene 把段当作不可变资源（immutable resources）**：
>   - **段一旦创建，新文档不会进这个已有段**，而是**被移进一个全新的段**；
>   - **删除也不是在段内物理执行**，而是**先打标记、稍后再移除**。
> - **Lucene 采用这套策略来提供高吞吐与高性能。**

##### 5.1.3 Customizing the refresh（p171-173）

- **refresh 是昂贵的操作**，尤其在引擎要承接大量索引请求时。
- **可以配置 refresh** —— 通过 **`_settings`** 端点在索引级别调整。

**Listing 5.8：把 refresh 间隔改成 60 秒（p172，原样保留）**

```json
PUT movies/_settings
{
  "index":{
    "refresh_interval":"60s"
  }
}
```

| 操作 | 做法 |
|---|---|
| 改成 60s | `"refresh_interval":"60s"`（**这是动态设置，可以在 live 索引上随时改**） |
| **完全关闭 refresh** | 设为 **`-1`**。内存缓冲区会持续累积进来的文档 |
| 关闭的典型场景 | **正在从数据库往 ES 迁移海量文档，希望迁移完成前数据不可被搜索** |
| **手动触发一次 refresh** | **`POST <index>/_refresh`** |

**客户端侧也能控制 refresh（p172-173）**：文档 API（**index、delete、update、`_bulk`**）都接受 **`refresh` 查询参数**。

```json
PUT movies/_doc/1?refresh
```

**`refresh` 参数的三个取值（p173，原样保留要点）**：

| 取值 | 行为 | 示例 |
|---|---|---|
| **`refresh=false`（默认）** | **不强制 refresh**，沿用默认设置（1 秒）。**引擎只在预定义间隔的 refresh 之后才让文档可被搜索**。**不提供该参数效果相同** | `PUT movies/_doc/1?refresh=false` 或 `PUT movies/_doc/1` |
| **`refresh=true`（或空字符串）** | **强制 refresh，文档立刻对搜索可见**。若 refresh 间隔设为 60s，用 `refresh=true` 索引一千篇文档，**这一千篇都会被立刻搜索到，不必等 60s** | `PUT movies/_doc/1?refresh=true` |
| **`refresh=wait_for`** | **阻塞式请求**：**强制客户端一直等到 refresh 操作发生并完成，请求才返回**。若 `refresh_interval` 是 60 秒，**请求会被阻塞 60 秒**；也可手动调用 **`POST <index>/_refresh`** 提前触发 | `PUT movies/_doc/1?refresh=wait_for` |

> [!warning] 原书笔误
> 正文在 `refresh=wait_for` 一条里写作 **`POST <index>/_refesh`**（少一个 r），正确为 **`_refresh`**。
> 另：`refresh=false` 的说明里同时列了 `?refresh=false` 与 `?refresh` 两个示例，语义上**后者等价于 true**，属原稿含混。

#### 5.2 Retrieving documents（p173）

两类读取 API：

| API | 说明 |
|---|---|
| **single document API** | 给定 **一个 ID** 返回一篇文档 |
| **multi-document API** | 给定 **一组 ID** 返回多篇文档 |

**若文档不存在** → 会收到**表明 document is not found 的 JSON 响应**。

##### 5.2.1 Using the single document API（p173-175）

**API 定义**：`GET <index_name>/_doc/<id>`

> [!note] 优雅之处（p174）
> **索引文档与取回文档的 URL 完全一样，差别只在 HTTP 动词（PUT/POST → GET）** —— 这是 **RESTful 服务最佳实践**。

**响应结构（图 5.7，p174）** —— 两部分：

| 部分 | 内容 |
|---|---|
| **metadata（元数据）** | `_id`、`_type`、`_version` 等 |
| **原文档** | 包在 **`_source`** 属性里 |

**文档不存在时**（找 ID 999）：

```json
{
  "_index" : "movies",
  "_type" : "_doc",
  "_id" : "999",
  "found" : false
}
```

**Listing 5.9：先查文档是否存在（p175，原样保留）**

```json
HEAD movies/_doc/1
```

- **存在 → 返回 `200 - OK`**；**不存在 → 返回 `404 Not Found`**（图 5.8，p175）。

> [!tip] HEAD 还是直接 GET？（p175）
> **HEAD 会多一次到服务器的往返（round trip）** —— 基于 HEAD 的响应，你可能还得再发一次请求去取真正的对象。
> **不如一开始就发 GET** —— **存在就返回文档，不存在就返回 Not Found**。选择权在你。

##### 5.2.2 Retrieving multiple documents（p175-178）

**两类需求**：
1. 给定文档 ID，**从一个索引**取一批文档；
2. 给定文档 ID，**从多个索引**取一批文档。

**Listing 5.10：一次取多篇（p176，原样保留）**
（⚠️ 原书把标号写成 "Login 5.10"，应为 Listing）

```json
GET movies/_mget
{
  "ids" : ["1", "12", "19", "34"]
}
```

**Listing 5.11：从三个不同索引取（p177，原样保留）**

```json
GET _mget #A A _mget call with no index mentioned in the url
{
  "docs":[
   {
     "_index":"classic_movies", #B The index is provided here 
     "_id":11
   },
   {
     "_index":"international_movies", #C index 2
     "_id":22
   },
   {
     "_index":"top100_movies",  #D index 3
     "_id":33
   }
  ]
}
```

> [!warning] `_mget` 的短板（p177）
> **必须为每一个标识符单独构造一个 `_index`/`_id` 对。**
> **ES 目前还不允许 `_id` 属性接受标识符数组**（`#A` 数组形式只在单索引的 `ids` 里可用）。

###### The ids query（p178）

**另一条取多文档的路：`ids` query（identifiers 的缩写）** —— 它属于 **search APIs**。

**Listing 5.12（p178，原样保留）**

```json
GET classic_movies/_search
{
  "query": {
    "ids": {
      "values": [1,2,3,4]
    }
  }
}
```

**跨多个索引**：把索引名加到 URL 上即可：

```json
GET classic_movies,international_movies/_search 
{ 
  # body
}
```

#### 5.3 Manipulating responses（p178）

**动机**：响应可能包含大量客户端并不关心的信息；**有时源文档里有敏感信息不能暴露**；**源有 500 个属性时全量回传是带宽浪费**。

##### 5.3.1 Removing metadata from the response（p179）

**只取源（不要元数据）**：把 `_doc` 端点换成 **`_source`**，其余不变。

```
GET <index_name>/_source/<id>
```

**Listing 5.13（p179，原样保留）**

```json
GET movies/_source/1
```

> [!note] 响应（图 5.10，p179）
> **没有 `_version`、`_id`、`_index` 这类元数据字段，只有原始源文档。**

##### 5.3.2 Suppressing the source document（p179-180）

- **场景**：文档有几百个字段 —— 例如**一条完整的推文（来自 Twitter API）**远不止推文本身，还有**作者、时间戳、会话、附件等几十个属性**。
- 有时**我们根本不想看源数据** —— 只想**完全屏蔽源、只返回与响应关联的元数据**。

**Listing 5.14（p180，原样保留）**

```json
GET movies/_doc/1?_source=false.
```

> [!note] 效果（图 5.11，p180）
> **只返回元数据，不返回整个源文档。不取原始文档也解放了带宽。**
> ⚠️ 原文示例末尾多了一个句点（`?_source=false.`），系排版残留。

##### 5.3.3 Including and excluding fields（p180-183）

- 用 **`_source_includes`** 和 **`_source_excludes`** 参数，**接受逗号分隔的字段列表**。

**先给电影文档加几个字段（Listing 5.15，p181，原样保留）**

```json
PUT movies/_doc/3 #A Indexing a new document
{
  "title":"The Shawshank Redemption",
  "synopsis":"Two imprisoned men bond ..",
  "rating":9.3, #B rating attribute - new field
  "certificate":"15", #C certificate attribute - new field
  "genre":"drama",
  "actors":["Morgan Freeman","Tim Robbins"]
}
```

###### Include fields（`_source_includes`，p181-182）

**Listing 5.16（p181，原样保留）**

```json
GET movies/_doc/3?_source_includes=title,rating,genre
```

响应：

```json
{
  ...
  "_source" : {
    "rating" : 9.3,
    "genre" : "drama",
    "title" : "The Shawshank Redemption"
  }
}
```

> [!note] 该响应**既有原文档信息（在 `_source` 对象下），也有相关元数据。**
> **想去掉元数据，把 `_doc` 换成 `_source` 端点**：

**Listing 5.17（p181，原样保留）**

```json
GET movies/_source/3?_source_includes=title,rating,genre
```

###### Exclude fields（`_source_excludes`，p182）

**Listing 5.18（p182，原样保留）**
（⚠️ 原书把标号写成 "Lodging 5.18"，应为 Listing）

```json
GET movies/_source/3?_source_excludes=actors,synopsis
```
→ `actors` 和 `synopsis` 被排除。

###### Include and exclude fields（组合使用，p182-183）

**先给文档加多个评分字段（Listing 5.19，p182，原样保留）**

```json
PUT movies/_doc/3
{
  ...
  "rating":9.3,
  "rating_amazon":4.5,
  "rating_rotten_tomatoes":80,
  "rating_metacritic":90
}
```

**需求：返回所有 rating 系列字段，但排除 amazon 的。**

**Listing 5.20（p182，原样保留）**

```json
GET movies/_source/3?_source_includes=rating*&_source_excludes=rating_amazon
```

> [!info] 建议复习原书图表：第 183 页 - 图 5.12（精细调整返回属性）
> 一句话概括：用**通配符 `_source_includes=rating*`** 抓出所有以 `rating` 为前缀的字段，再用 **`_source_excludes=rating_amazon`** 单独剔除一个；
> 核心结论是 **`_source_includes` 支持通配符，且 include 与 exclude 可以叠加使用** —— 这是裁剪响应、省带宽与脱敏的主要手段。

#### 5.4 Updating documents（p183）

ES 提供两类更新查询：

| API | 作用 |
|---|---|
| **`_update`** | 更新**单篇**文档 |
| **`_update_by_query`** | **一次修改多篇**文档 |

`_update` 覆盖三种场景：**① 给已有文档加字段 ② 修改已有字段的值 ③ 替换整个文档**。

##### 5.4.1 Document update mechanics（p183-184）

> [!info] 建议复习原书图表：第 184 页 - 图 5.13（更新文档是三步过程）
> 一句话概括：**先取文档 → 修改 → 再重新索引**，本质上是**用新文档替换旧文档**；
> 核心结论是 **ES 并不"原地改"**：**它为更新创建一个新文档、递增版本号，并把旧版本标记为删除**。

**关键洞察（p184）**：

- 你完全可以自己依次调 **GET → UPDATE → POST** 来做同样的事 —— **实际上 ES 内部就是这么做的**。
- 但那样是**三次不同的服务器调用，每次都要客户端与服务器之间往返一趟**。
- **ES 通过 `_update` API 在同一个分片上执行这一组操作，从而避免客户端与服务器之间的网络流量** —— **省网络调用、省带宽、也少写代码出错。**

##### 5.4.2 The `_update` API（p184-186）

**格式（必须用 POST）**：

```
POST <index_name>/_update/<id>
```

> [!note] 端点选择（原书 NOTE，p185）
> 也可以用 `POST <index_name>/_doc/<id>/_update`，但**因为 types 已被废弃、并预计在版本 8 被移除，更新文档时应避免使用 `_doc` 端点**。

###### ADDING NEW FIELDS（p185）

**新字段必须包在 `doc` 对象里**（API 要求的格式）。

**Listing 5.21（p185，原样保留）**

```json
POST movies/_update/1
{
  "doc": {
    "actors":["Marldon Brando","Al Pacino","James Cann"],
    "director":"Frances Ford Coppola"   
  }
}
```
（⚠️ 原书 "Marldon Brando" 应为 **Marlon Brando**；"James Cann" 应为 **James Caan** —— 拼写笔误，笔记保留原文）

> [!note] 前提：**这里隐式假设 `dynamic=true`**（动态映射开启，新字段才能被自动加进 schema）。

###### MODIFYING THE EXISTING FIELDS（p185-186）

**Listing 5.22：改标题（p186，原样保留）**

```json
POST movies/_update/1
{
  "doc": {
    "title":"The Godfather (Original)"
  }
}
```

**更新数组元素 —— 必须新旧值一起给（Listing 5.23，p186，原样保留）**

```json
POST movies/_update/1 #A Updating the document ID 1
{
  "doc": { #B the updates must be enclosed in the doc object
    "actors":["Marldon Brando",
              "Al Pacino",
              "James Cann", 
              "Robert Duvall"] #C Old and new values together
  }
}
```

> [!warning] 数组更新的陷阱（p186）
> **要往数组里加一个元素，必须把已有元素和新元素一起提交。**
> **如果只在 actors 数组里写 Robert Duvall，ES 会用"只有 Robert Duvall"把整个列表替换掉。**
> （这正是不方便之处 —— 用下面的**脚本化更新**可以只追加。）

##### 5.4.3 Scripted updates（p186-191）

**脚本化更新的价值**：**可以按条件更新文档** —— 例如"**票房超过某个阈值就把这部电影标为 blockbuster**"。

**脚本的写法（p186）**：请求体里用 **`script` 对象**，内部以 **`source`** 为键；**用上下文变量 `ctx`** 通过 **`ctx._source.<field>`** 取原文档的属性。

###### UPDATE ACTORS USING A SCRIPT（p186-187）

**Listing 5.24（p187，原样保留）**

```json
POST movies/_update/1
{
  "script": {
   "source": "ctx._source.actors.add('Diane Keaton')"#A Additional actor
  }
}
```
→ **`ctx._source.actors` 取出 actors 数组，在其上调用 `add` 方法**插入新值。

###### REMOVING AN ACTOR（p187）

**Listing 5.25（p187，原样保留）**

```json
POST movies/_update/1
{"script":{"source":
 "ctx._source.actors.remove(ctx._source.actors.indexOf('Diane Keaton'))"}} 
#A the remove expects the integer position of the actor
```

> [!note] 要点
> **`remove` 需要一个指向待删元素下标的整数**，所以先用 **`indexOf`** 拿到下标。

###### ADDING A NEW FIELD（p187）

**Listing 5.26（p187，原样保留）**

```json
POST movies/_update/1
{
  "script": {
    "source": "ctx._source.imdb_user_rating = 9.2"
  }
}
```

> [!note] 数组追加的通用写法（原书 NOTE，p187）
> ```java
> ctx._source.<array_object>.add('value')
> ```

###### REMOVING A FIELD（p188）

**Listing 5.27（p188，原样保留）**

```json
POST movies/_update/1
{
  "script": {
    "source": "ctx._source.remove('metacritic_rating')"
  }
}
```

> [!warning] 假阳性（作者原话，p188）
> **如果试图移除一个并不存在的字段，你不会收到错误提示。**
> 实际上**你会收到一个"文档已更新"的响应，字段也被"递增"了**（作者认为这算一种 false positive）。

###### ADDING MULTIPLE FIELDS（p188）

**Listing 5.28（p188，原样保留）**

```json
POST movies/_update/1
{
  "script": {
    "source": """
    ctx._source.runtime_in_minutes = 175; 
    ctx._source.metacritic_rating= 100; 
    ctx._source.tomatometer = 97; 
    ctx._source.boxoffice_gross_in_millions = 134.8; 
    """
  }
}
```

> [!note] 语法要点
> **多行更新放在三引号块（triple-quote block）里，每个键值对用分号 `;` 分隔。**

###### ADDING A CONDITIONAL UPDATE SCRIPT（p188-189）

**需求**：**票房超过 1.25 亿美元就把电影标记为 blockbuster。**

**Listing 5.29（p189，原样保留）**

```json
POST movies/_update/1
{
  "script": {
    "source": """
    if(ctx._source.boxoffice_gross_in_millions > 125) 
      {ctx._source.blockbuster = true} 
     else 
      {ctx._source.blockbuster = false}
    """
  }
}
```

→ **if 子句检查 `boxoffice_gross_in_millions` 的值，然后自动创建 `blockbuster` 字段**（schema 里本来没有）并据条件设为 true/false。

```json
"_source" : {
    "title" : "The Godfather",
    ...
    "blockbuster" : true
  }
```

###### ANATOMY OF A SCRIPT（p189-190）

> [!info] 建议复习原书图表：第 190 页 - 图 5.14（脚本的结构）
> 一句话概括：脚本由 **source（逻辑）+ params（参数）+ language（语言）** 三部分组成；
> 核心结论是 **把会变的数值放进 `params`，脚本本身只编译一次 —— 这是 ES 脚本性能优化的关键**。

| 组成部分 | 说明 |
|---|---|
| **source** | **提供逻辑的地方** |
| **params** | **脚本期望的参数** |
| **lang** | 脚本语言，可选 **`painless`、`expression`、`moustache`、`java`**，**默认是 `painless`** |

###### PASSING DATA TO THE SCRIPTS（p190-191）

**问题**：Listing 5.29 里**把阈值（1.25 亿）硬编码进了脚本**。改用 **`params`** 属性传入。

**Listing 5.30（p190，原样保留）**

```json
POST movies/_update/1
{
  "script": { #A Business logic goes here
    "source": """ #B checking the value against params
 if(ctx._source.boxoffice_gross_in_millions > params.gross_earnings_threshold) 
   {ctx._source.blockbuster = true} 
 else
   {ctx._source.blockbuster = false}
 """,
    "params": {#C provide the parameter values
      "gross_earnings_threshold":150
    }
  }
}
```

> [!note] 相对 Listing 5.29 的两处变化
> 1. **if 子句改为与 `params.gross_earnings_threshold` 比较**；
> 2. **`gross_earnings_threshold` 通过 params 块设为 150**。

> [!warning] 为什么必须用 params？—— 脚本编译成本（p191，重要）
> - **脚本在第一次被执行时会被编译。编译带来性能成本，在 ES 里被认为是昂贵操作。**
> - **但如果脚本与"动态变化的参数"（`params` 对象）关联，就能避免这个编译成本** —— **脚本只在第一次编译，之后每次调用只用新的 param 值替换即可。**
> - **这是一项显著的收益，所以通用实践是：把动态变量通过 `params` 对象传给脚本。**

###### Scripting languages（p191）

- 本章开发的脚本用的是 ES 专用脚本语言 **Painless**（前文没显式指定语言，因为**默认就是 Painless**）。
- 也可用 **`lang` 参数**换成 **Mustache、expression、甚至 Java**。
- **无论用哪种语言，都要遵循这个固定模式**：

```json
"script": {
    "lang": "painless|mustache|expression|java",
    "source": "...",
    "params": { ... }
  }
```

##### 5.4.4 Replacing documents（p191-192）

**替换 = 用同一个 ID 再发一次 PUT（和我们前面索引新文档时用的请求一样）。**

**Listing 5.31（p192，原样保留）**

```json
PUT movies/_doc/1
{
  "title":”Avatar”
}
```

→ **执行后，原有的《The Godfather》被新数据（Avatar）替换。**

> [!note] 端点选择（原书 NOTE，p192）
> **如果本意就是用别的内容替换现有内容 → 直接对同一个 ID 用 `_doc` API 带新请求体。**
> **如果不希望文档被替换 → 必须用 `_create` 端点**（见 5.1.1 节）。

##### 5.4.5 Upsert（p192-194）

**Upsert = update + insert**：**文档存在就更新，不存在就用提供的数据索引一篇新文档**（图 5.15，p193）。

**场景**：想更新《Top Gun》的 `gross_earnings` —— **但我们的库里还没有这部电影**。

**Listing 5.32（p192，原样保留）**

```json
POST movies/_update/5
{
  "script": {
    "source": "ctx._source.gross_earnings = '357.1m'"
  },
  "upsert": {
    "title":"Top Gun",
    "gross_earnings":"357.5m"
  }
}
```

**upsert 请求的两部分**：

| 部分 | 作用 |
|---|---|
| **`script`** | **在已有文档上更新字段**（本例把 `gross_earnings` 设为 `357.1m`） |
| **`upsert`** | **由构成一个"新文档"的字段组成**。因为库里没有该 ID 的文档，**upsert 块就用这些字段创建一篇新文档** |

> [!note] 再次执行的差异（p193-194）
> **第二次跑同一个查询时，脚本部分开始生效** —— 因为文档已存在，`gross_earnings` 被改成 **$357.1m**（原文档里是 **$357.5m**）。

###### UPDATES AS UPSERT（p194）

**Listing 5.33：更新一个不存在的文档会报错（p194，原样保留）**

```json
POST movies/_update/11
{
  "doc": {
    "runtime_in_minutes":110   
  }
}
```

> [!note] 想避免报错（**文档不存在就创建它**）→ 用 **`doc_as_upsert`** 标志，设为 **true**。
> （⚠️ 原书此处引用 "section 5.5.2" 与 "listing 5.xx" —— 章节/清单编号未定稿，如实标注。）

**Listing 5.34：字段/文档不存在就创建（p194-195，原样保留）**

```json
POST movies/_update/11
{
  "doc": {
    "runtime_in_minutes":110   
  },
  "doc_as_upsert":true
}
```

> [!note] 行为
> **若库里没有 ID=11 的文档，引擎不再抛错**，而是**创建一个 ID=11 的新文档，字段取自 `doc` 对象**（本例即 `runtime_in_minutes`）。

##### 5.4.6 Updating by a query（p195）

**场景**：**更新一批符合搜索条件的文档** —— 例如"把所有评分 4 星以上的电影标为热门"。用 **`_update_by_query`** 端点。

**Listing 5.35：把所有 "Al Pacino" 改成 "Oscar Winner Al Pacino"（p195，原样保留）**

```json
POST movies/_update_by_query #A We search for the docs and update the set
{
  "query": { #B Search query - search all movies of Pacino
    "match": {
      "actors": "Al Pacino"
    }
  },
  "script": { #C Apply the following script logic for the matching documents
    "source": """
    ctx._source.actors.add('Oscar Winner Al Pacino');
    ctx._source.actors.remove(ctx._source.actors.indexOf('Al Pacino'))
    """,
    "lang": "painless"
  }
}
```

**执行顺序**：① **match 查询先执行**，取回所有 actor 是 Al Pacino 的电影 → ② **脚本执行**：**先 add 新名字，再 remove 旧名字**（因为要删掉旧名字）。

> [!tip] 定位
> `_update_by_query` 是**按条件批量更新大量文档的便利机制**；**但幕后发生了很多事**（见 5.7 节）。

#### 5.5 Deleting documents（p195）

**两种删除方式**：

| 方式 | 粒度 |
|---|---|
| **按 ID** | 删**单篇**文档 |
| **按查询** | **一次删多篇**，可设过滤条件（如"删除 status 为 unpublished 的文档"、"删除上个月的文档"） |

> [!note] 原书提示（p196）
> 删除操作幕后有很多事情发生 —— 涉及**版本机制（versioning mechanics）与乐观并发控制（optimistic concurrency control）**，详见 "Chapter X: Dealing with Data"（⚠️ 未定稿章节号）。

##### 5.5.1 Deleting with an ID（p196）

```
DELETE <index_name>/_doc/<id>
```

**URL 与索引/检索时完全相同** —— 只是 HTTP 动词换成 DELETE。

**Listing 5.36（p196，原样保留）**

```json
DELETE movies/_doc/1
```

**响应**：

```json
{
  ...
  "_id" : "1",
  "_version" : 2,
  "result" : "deleted"
}
```

| 情况 | `result` 值 |
|---|---|
| 删除成功 | **`deleted`** |
| 文档不存在（未被删除） | **`not_found`** |

> [!note] 反直觉点
> **删除操作成功时，ES 也会递增 `_version` 标志。**

##### 5.5.2 Deleting by query（`_delete_by_query`，p196-197）

**Listing 5.37：删除所有 James Cameron 执导的电影（p197，原样保留）**

```json
POST movies/_delete_by_query
{
  "query":{
    "match":{
      "director":"James Cameron"
    }
  }
}
```

> [!note] Query DSL（p197）
> 这个 POST 的**请求体使用一种叫 Query DSL（domain-specific language，领域特定语言）的特殊语法**，可以在其中传入 **`term`、`range`、`match`** 等各种属性，与基础搜索查询类似。
> **`_delete_by_query` 是一个支持复杂删除条件的强大端点。**

##### 5.5.3 Delete by range query（p197）

**Listing 5.38：删除票房在 3.5 亿到 4 亿美元之间的电影（p197，原样保留）**

```json
POST movies/_delete_by_query
{
  "query": {
    "range": {
      "gross_earnings_in_millions": {
        "gt": 350,
        "lt": 400
      }
    }
  }
}
```

**Listing 5.39：用 bool 构造复杂删除条件（p198，原样保留）**
（需求：删除 Steven Spielberg 执导、**评分在 9~9.5 之外**、且**票房低于 1 亿美元**的电影）

```json
POST movies/_delete_by_query
{
  "query": {
    "bool": {
      "must": [{ #A match movies directed by Spielberg
          "match": {
            "director": "Steven Spielberg"
          }
        }
      ],
      "must_not": [{ #B The ratings shouldn’t be less than 9
          "range": {
            "imdb_rating": {
              "gte": 9,
              "lte": 9.5
            }
          }
        }
      ],
      "filter": [{  #B Earning shouldn’t fall below 100mil
          "range": {
            "gross_earnings_in_millions": {
              "lt": 100
            }
          }
        }
      ]
    }
  }
}
```

> [!warning] 原书逻辑与注释不符（如实标注）
> 正文说需求是"**rated between 9 and 9.5**"，但代码把该 range 放在了 **`must_not`** 里 —— **实际语义是"排除评分在 9~9.5 之间的电影"**。
> **正文描述与代码实现矛盾**，笔记保留原样并以代码为准。
> 另：`must_not` 与 `filter` 两处注释都被标成 `#B`（应为 #B/#C），属原稿编号瑕疵。

##### 5.5.4 Deleting all documents（p198-199）

> [!warning] 原书警告（原文为 WARNING 框）
> **Delete operations are irreversible!（删除操作不可逆！）向 ES 发删除查询前务必谨慎。**

**Listing 5.40：一次性删除全部文档（p199，原样保留）**

```json
POST movies/_delete_by_query
{
  "query":{
    "match":{
      "match_all":{} 
    }
  }
}
```

- **也可以直接删掉整个索引：`DELETE movies`** —— **同样不可逆**。
- **跨多个索引删除**：在 URL 里给**逗号分隔的索引列表**：

```
POST <index_1>,<index_2>,<index_3>/_delete_by_query
```

**Listing 5.41（p199，原样保留）**

```json
POST old_movies,classics,movie_reviews/_delete_by_query
{
  "query":{
    "match":{
       "match_all":{} 
    }
  }
}
```

> [!warning] 原书语法瑕疵（如实标注）
> Listing 5.40 / 5.41 把 `match_all` **嵌套在 `match` 对象里**（`"match":{"match_all":{}}`），这不是标准的 Query DSL 写法。
> 标准写法应为 **`"query": {"match_all": {}}`**。笔记保留原文，但实操请用标准写法。

#### 5.6 Working with documents in bulk（p199）

**动机**：现实世界里总有**一次性索引大批文档**的需求 —— 从 CSV 读 **10 万部电影**、或从第三方服务取 **50 万条汇率**。虽然通常用 **ETL 工具（如 Logstash）**来抽取、富化、发布数据，但 **ES 也提供 `_bulk` API 来批量索引消息**。

**`_bulk` API 的能力**：接受 **POST 请求**，可**一次性执行 index、create、delete、update 四种动作** —— **省带宽，因为避免了多次往返服务器**。

##### 5.6.1 Format of the `_bulk` API（p200-201）

**每篇要存储的文档占两行**（图 5.16，p200）：

| 行 | 内容 |
|---|---|
| **第一行（action/metadata 行）** | 指明要对该文档执行的动作之一：**`index`、`create`、`delete`、`update`**。<br>并给这个动作键一个**带元数据的值** —— 元数据通常是**文档所在索引名**与**文档 ID**。<br>例：`"_index":"movies","_id":"100"` |
| **第二行（source 行）** | **文档源本身**（JSON 格式） |

> [!warning] NDJSON 硬性要求（原书 NOTE，p201，必背）
> **附加到 bulk API 的请求必须严格遵循 NDJSON 格式，否则文档不会被批量索引。**
> **每一行都必须以换行符结尾 —— bulk 请求是换行敏感（newline-sensitive）的。**
> **NDJSON = newline-delimited JSON**（http://ndjson.org），是一种便于逐条消费记录的格式。

##### 5.6.2 Bulk indexing documents（p201-202）

**Listing 5.42（p201，原样保留）**

```json
POST _bulk #A the bulk API URL
{"index":{"_index":"movies","_id":"100"}} #B We want to "index" this document
{"title": "Mission Impossible","release_date": "1996-07-05"} #C Document
```

> [!note] 核心规则
> **两行构成一个请求** —— 每一篇要被操作的文档都要写两行。

**Listing 5.43：把索引名挪到 URL 上（p202，原样保留）**

```json
POST movies/_bulk #A The URL has the index
{"index":{"_id":"100"}} #B The _index field was removed
{"title": "Mission Impossible","release_date": "1996-07-05"}
```

**Listing 5.44：连 ID 也省掉，让系统生成（p202，原样保留）**

```json
POST movies/_bulk
{"index":{}} #A Both the _index and _id were removed
{"title": "Mission Impossible","release_date": "1996-07-05"}
```
→ **该文档的 ID 由系统分配，是一个随机 UUID。**

**Listing 5.45：一次批量索引 Tom Cruise 的四部电影（p202，原样保留）**

```json
POST movies/_bulk
{"index":{}} 
{"title": "Mission Impossible","release_date": "1996-07-05"}
{"index":{}} 
{"title": "Mission Impossible II","release_date": "2000-05-24"}
{"index":{}} 
{"title": "Mission Impossible III","release_date": "2006-05-03"}
{"index":{}} 
{"title": "Mission Impossible - Ghost Protocol","release_date": "2011-12-26"}
```

##### 5.6.3 Independent entities and multiple actions（p202-203）

**bulk 可以把多个互不相关的实体打包进同一个请求** —— 不只是 movies，也可以是 **books、flights、logs** 等任意类型。

**Listing 5.46：混合动作的大杂烩（p203，原样保留）**

```json
POST _bulk
{"index":{"_index":"books"}}  #A Indexing the book
{"title": "Elasticsearch in Action"}
{"create":{"_index":"flights", "_id":"101"}} #B Creating a flight
{"title": "London to Bucharest"}
{"index":{"_index":"pets"}} #C Indexing a pet into a pets index
{"name": "Milly","age_months": 18}
{"delete":{"_index":"movies", "_id":"101"}} #D Deleting a movie
{ "update" : {"_index":"movies", "_id":"1"} }#E Updating the title of a movie 
{ "doc" : {"title" : "The Godfather (Original)"} }
```

###### CREATE ACTION（p203）

**把 `index` 换成 `create`**，从而**在文档已存在时不替换它**（避免意外覆盖）。

**Listing 5.47（p203，原样保留）**

```json
POST _bulk
{"create":{"_index":"movies","_id":"101"}} #A avoids accidental overrides
{"title": "Mission Impossible II","release_date": "2000-05-24"}
```

> [!warning] 原书引用有误
> 正文说 "see section 5.1.3"，但 `_create` 端点实际在 **5.1.1 节**讲解（5.1.3 是 Customizing the refresh）。

###### UPDATE ACTION（p203）

**更新遵循同样的模式**，但**待更新字段必须包在 `doc` 对象里**。

**Listing 5.48：批量更新《Rush Hour》（p203，原样保留）**

```json
POST _bulk
{"update":{"_index":"movies","_id":"200"}}
{"doc": {"director":"Brett Ratner", "actors":["Jackie Chan","Chris Tucker"]}}
```

###### DELETE ACTION（p203）

**Listing 5.49（p203，原样保留）**

```json
POST _bulk
{"delete":{"_index":"movie_reviews","_id":"111"}}
```

> [!note] 格式差异
> **delete 操作不需要第二行**（只有元数据行）。该查询从 `movie_reviews` 索引删除 ID 111 的影评。

##### 5.6.4 Bulk requests using cURL（p204）

**处理大批记录时，cURL 可能是更受青睐的方式。**

**做法**：把所有数据放进一个 JSON 文件，用 **`--data-binary`** 标志把文件传给 cURL。

**Listing 5.50（p204，原样保留）**

```bash
curl -H "Content-Type: application/x-ndjson" 
  -XPOST localhost:9200/_bulk 
  --data-binary "@movie_bulk_data"
```

> [!note] 注意（原书 NOTE）
> **给 `--data-binary` 传的是文件名（不带扩展名）并以 `@` 为前缀。**
> 示例文件 `movie_bulk_data.json` 在 GitHub 上提供。

#### 5.7 Reindexing documents（p204-205）

**动机**：**因 mapping schema 或 settings 变更，需要把旧索引迁移到新索引**。

**通用格式**：

```json
POST _reindex
{
  "source": {"index": "<source_index>"},
  "dest": {"index": "<destination_index>"}
}
```

**场景（p204）**：想给 movies 索引做 **schema 修改，但直接改会破坏现有索引** → **创建一个带更新后 settings 的新索引（如 `movies_new`）**，**把旧 movies 的数据搬过去**。

**Listing 5.51（p205，原样保留）**

```json
POST _reindex
{
  "source": {"index": "movies"},
  "dest": {"index": "movies_new"}
}
```

> [!note] 核心特性（p205）
> - 该查询**抓取 movies 索引的一个快照（snapshot）**，并把记录推进新索引。
> - **reindexing 最重要的用例之一：配合别名实现生产环境的零停机迁移**（下一章展开）。

#### 5.8 小结（p206）

- ES 提供一组作用于文档的 API，可用它们在**单篇文档**上执行 **CRUD**。
- **我们的文档先被放在分片的 in-memory buffer 里，在 refresh 过程中被推进段（segment）。** Lucene 的策略是：**refresh 时用这些文档创建一个新段，然后累积地把三个段合并成一个新段，如此往复。**
- **带标识符（ID）的文档索引用 PUT**（`PUT <index>/_doc/<ID>`）；**无 ID 的文档用 POST**。
- **ES 生成随机唯一标识符（UUID）并在索引过程中赋给文档。**
- **为避免覆盖文档**可用：
  - **`_create`** —— 文档已存在就**抛错**；
  - **`_mget`** —— 给一组标识符**一次取回多篇文档**；
  - **`_bulk`** —— **一次调用里对多篇文档执行索引、删除、更新**。
- 我们可以**调整查询调用返回的 source 与 metadata**，并用 **`_source_includes` / `_source_excludes`** 定制返回字段。
- **`_update` API** 让我们**修改已有文档的字段以及添加新字段**；**更新内容包在 `doc` 对象里作为请求体**。
- **多篇文档的修改**可通过构造 **`_update_by_query`** 查询完成。
- **脚本化更新**允许**按条件修改文档**：**请求体里的条件子句被求值，若为 true，脚本就被执行。**
- 删除可以**用 HTTP DELETE 对单篇文档调用**，也可以**对多篇文档跑 `_delete_by_query`**。
- **索引之间迁移数据用 reindexing API** —— **`_reindex` 调用需要提供源索引与目的索引**。

> [!question] 第 5 章自测
> 1. PUT 与 POST 在索引文档时的选择规则是什么？
> 2. `_create` 与 `_doc` 的区别？覆盖时会报什么错？
> 3. 如何关闭索引自动创建？写出命令和两种配置途径。
> 4. 描述文档从进入分片到可被搜索的完整链路（buffer → refresh → segment → merge）。
> 5. refresh_interval 如何改？`-1` 意味着什么？`refresh` 参数的三个取值分别是什么行为？
> 6. 只取 `_source`、屏蔽 `_source`、裁剪字段分别用什么语法？支持通配符吗？
> 7. ES 更新文档的内部三步是什么？为什么不自己 GET→改→PUT？
> 8. 往数组字段追加一个元素，用 `doc` 方式必须怎么做？用脚本呢？（写出两种脚本）
> 9. 为什么脚本要用 `params` 传变量？
> 10. upsert 的两部分各是什么？`doc_as_upsert` 解决什么？
> 11. `_bulk` 的格式要求？delete 动作与其他动作的格式差异？cURL 方式的 Content-Type 是什么？
> 12. `_reindex` 的 `source`/`dest` 结构？

---

### 第 6 章 Indexing operations（p207）

> [!abstract] 本章主线
> 从"用索引"升级到"管索引"。本章四个话题：**基本索引操作 → 索引模板（index templating）→ 状态管理与监控 → **索引生命周期**管理（ILM）**。
> 核心论点：**用合适的 settings 配置索引，不仅能让搜索引擎高效运行，还能构建相称的基础设施，从而提高弹性、降低成本。一个健全的组织级索引策略 = 面向未来的搜索引擎。**

> [!note] 索引的三类配置（p207）
> | 配置 | 作用 |
> |---|---|
> | **settings** | **创建分片与副本数量**，以及索引的其它属性。**分片与副本支撑数据的扩展与高可用** |
> | **mappings** | **为数据定义有效的 schema**，以便高效索引与查询 |
> | **aliases** | **索引的替代名**，使**跨多索引查询**变简单，并支持**零停机 reindex** |

- **索引会随时间与数据一起增长，放任不管会导致系统失去响应** → ES 提供**生命周期策略定义（life-cycle policy definitions）**来管理与监控索引。
- **索引"上了年纪"或超过某个尺寸时，可以 rollover 到新索引**，从而避免不可避免的异常；**为预期更多数据而建的大索引也能在设定的时间后自动退役（retired）**。
- 本章前半部分覆盖：**创建、读取、删除、关闭（closing）、收缩（shrinking）、拆分（splitting）** 等主要操作。

#### 6.1 Indexing operations（p207-208）

> [!tip] 快速回顾：什么是索引
> **索引 = 由分片（主分片 + 副本）支撑的数据的逻辑集合。**
> 用 JSON 表示、具有相似属性的文档（**employees、orders、登录审计数据、按地区划分的新闻**等）**各自存放在各自的索引里**。
> **任何由分片构成的索引都分布在集群的多个节点上。新建的索引默认关联一定数量的分片与副本等属性。**

**可执行的索引操作一览**：**创建（creating）、关闭（closing）、收缩（shrinking）、克隆（cloning）、冻结（freezing）、删除（deleting）** 等。

#### 6.2 Creating indices（p208）

**两种创建方式**：

| 方式 | 说明 |
|---|---|
| **Implicit（自动）创建** | **首次索引文档时**，若索引不存在，ES **自作主张用默认设置隐式创建它。**<br>开发期通常够用，但**生产环境要小心 —— 不正确或未优化的索引会给运行中的系统带来意想不到的后果。**<br>⚠️ **此方式用动态映射推导字段，结果并不保险**：例如**非 ISO 日期格式（`dd-MM-yyyy` 或 `MM-dd-yyyy`）的数据会被推导成 text 而非 date** |
| **Explicit（手动）创建** | **可控**：可以**用数据架构师定制的 mapping schema** 配置索引，或**按当前及预测的容量预期分配分片**等 |

> [!note] 关闭自动创建（原书 NOTE，p208）
> 通过 **cluster settings API** 或 **`config/elasticsearch.yml`** 把 **`action.auto_create_index`** 设为 **false**；**默认为 true**。

##### 6.2.1 Creating indices implicitly（p208-210）

**Listing 6.1（p209，原样保留）**

```json
PUT cars/_doc/1 #A
{
  "make":"Maserati",
  "model":"GranTurismo Sport",
  "speed_mph":186
}
#A Until this document gets through, the index doesn’t exist 
```

- ES **立刻创建一个叫 cars 的索引**（因为它不存在），**使用默认设置**，文档 ID 为 1。
- **用 `GET cars` 命令可以取回新建索引的详情**（图 6.1，p210）。

**从响应中可以观察到（p210）**：

| 观察点 | 说明 |
|---|---|
| 索引由三部分构成 | **mappings、settings、aliases** |
| mapping 自动生成 | ES **从字段的值推导字段的数据类型**。例：`make`、`model` 看起来是文本信息 → 被创建为 **text 字段** |
| 默认分片/副本 | ES **自行分配 1 个主分片 + 1 个副本分片** |

> [!warning] 静态设置不能在运行中的索引上改（原书 NOTE，p210）
> **并非所有默认设置都能在运行中的索引上修改。**
> - **`number_of_replicas`：可以在 live 索引上修改**；
> - **`number_of_shards`：不能** —— **必须让该分片下线（take that shard offline）才能改主分片数及其它静态设置。**

###### DISABLING AUTO CREATION FOR AN INDEX FEATURE（p210-211）

**Listing 6.2（p211，原样保留）**

```json
PUT _cluster/settings #A 
{ 
  "persistent": {   #B  
    "action.auto_create_index":false #C  
  } 
} 
#A Updates the settings across the whole cluster
#B The changes can be persistent or transient.
#C Shuts down autocreation
```

| 属性 | 含义 |
|---|---|
| **`persistent`** | 设置**永久生效** |
| **`transient`** | 设置**只保存到 ES 服务器下次重启为止** |

> [!warning] 作者建议：不要一刀切关掉（p211）
> 虽然"禁止自动创建"听起来很酷，**实际上并不建议这么做** ——
> **可能有某个应用或 Kibana 需要为管理目的创建索引；Kibana 就经常创建隐藏索引。**
> （**索引名前带一个点 `.` 就被当作隐藏索引**，例如 **`.user_profiles`、`.admin`**。）

**更精细的控制：用逗号分隔的正则表达式**：

```
action.auto_create_index: .admin*, cars*, *books*, -x*,-y*,+z*
```

| 片段 | 效果 |
|---|---|
| `.admin*` | **允许**自动创建以 admin 为前缀的**隐藏索引** |
| `cars*`、`*books*` | **允许**以 cars / books 为前缀的索引 |
| `-x*`、`-y*` | **禁止**以 x 或 y 开头的索引（**破折号 `-` 表示禁止**） |
| `+z*` | **允许**（跟在 `+` 号后的） |

> [!note] 不匹配即失败
> **任何不匹配该模式的索引都不会被自动实例化。** 例如往 `flights` 索引写文档会失败：
> ```
> no such index [flights] and [action.auto_create_index] ([.admin*, cars*, *books*, -x*,-y*,+z*]) doesn't match 
> ```

> [!tip] 为什么要显式建索引（p211）
> 让服务器建索引**有利于快速开发**，但**几乎不可能不做属性调整就上生产**：
> - 例：我们可能决定采用 **10 主分片 + 每分片 2 副本** 的策略 → **必须改设置**（**只用 1 个主分片来设计搜索服务是灾难性的**）；
> - 另外如第 4 章所学，**ES 未必能根据字段值正确推导数据类型**，**错误的类型会在搜索时造成挫折**。

###### INDEX CONFIGURATIONS（p212-213）

**每个索引都由 mappings / settings / aliases 三类配置构成**，无论它是自动还是显式创建的。

**① Mappings —— 创建 schema 定义的过程（p212）**

```json
PUT cars_index_with_sample_mapping
{
  "mappings": {
    "properties": {
      "make":{
        "type": "text"
      }
    }
  }
}
```
→ **`GET cars_index_with_sample_mapping/_mapping`** 取回 schema。

**② Settings —— 每个索引都带一组配置设置（p212）**
包括：**分片数与副本数、refresh 速率、压缩 codec** 等。
- **dynamic settings**：**可以在 live 索引上运行时调整**；
- **static settings**：**只能应用于非运行状态的索引**。

**Listing 6.3（p212，原样保留）**

```json
PUT cars_index_with_sample_settings #A 
{ 
  "settings": {    #B  
    "number_of_replicas": 3, 
    "codec": "best_compression" 
  } 
} 
#A Creates the index
#B Applies the settings
```
→ **`GET cars_index_with_sample_settings/_settings`** 取回设置。

**③ Aliases —— 索引的替代名（p212-213）**
**一个别名可以指向单个或多个索引。** 例：名为 `my_cars_aliases` 的别名可指向所有 car 索引。
**可以在别名上执行查询，就像在单个索引上跑一样。**

**Listing 6.4（p213，原样保留）**

```json
PUT cars_index_with_sample_alias #A 
{ 
  "aliases": { # B  
    "alias_for_cars_index_with_sample_alias": {} #C  
  } 
} 
#A Creates the index
#B Declares the aliases object to configure the alias
#C The alias itself
```
→ **`GET cars_index_with_sample_alias/_alias`** 取回别名。

##### 6.2.2 Creating indices explicitly（p213）

- **隐式创建的索引很少能直接满足生产配置要求。**
- **创建索引本身很简单：`PUT <index_name>`**（例：`PUT cars` 创建 cars 索引，`GET cars` 返回它）—— **但这带的是默认配置**。

##### 6.2.3 Index with custom settings（p213）

**索引设置有两种形态：static（静态）与 dynamic（动态）。**

###### STATIC SETTINGS（p214）

- **只能在索引创建过程中应用，索引运行期间不能改。**
- 例子：**分片数（number of shards）、压缩 codec、启动时的数据检查**等。
- **若要改 live 索引的静态设置，必须先关闭索引再重新应用，或者干脆用新设置重建索引。**

> [!tip] 建议
> **最好在建索引时就把所需的静态设置配好** —— 事后想改就得**停机（shutdown）**。
> 不过**索引升级（re-indexing 是升级的一种形式）可以做到零停机**。

###### DYNAMIC SETTINGS（p214）

- **可以在 live（运行中的）索引上修改**。
- 例子：**副本数、允许/禁止写入、refresh 间隔**等。

**Listing 6.5：创建一个带自定义设置的索引（p214，原样保留）**

```json
PUT cars_with_custom_settings #A 
{ 
  "settings":{#B  
    "number_of_shards":3, #C  
    "number_of_replicas":5, #D  
    "codec": "best_compression",#E  
    "max_script_fields":128,#F  
    "refresh_interval": "60s"#G  
  } 
} 
#A Creates an index with custom settings
#B The settings object encloses the required properties.
#C Sets the number of shards to 3
#D Sets the number of replicas to 5
#E Changes the compression from its default value
#F Increases the maximum number of script fields from its default of 32
#G Changes the refresh interval from its default of 1 second
```

> [!note] 五个设置的默认值对照
> | 设置 | 默认值 | 本例值 | 类型 |
> |---|---|---|---|
> | `number_of_shards` | 1 | **3** | **静态** |
> | `number_of_replicas` | 1 | **5** | **动态** |
> | `codec` | （默认压缩） | **`best_compression`** | 静态 |
> | `max_script_fields` | **32** | **128** | — |
> | `refresh_interval` | **1s** | **60s** | **动态** |

> [!warning] 改静态属性会报错（p215）
> **如果试图在 live 索引上改任何静态属性（例如 `number_of_shards`），ES 会抛出异常，说它无法更新非动态设置（can't update non dynamic settings）。**

**Listing 6.6：在运行中的索引上更新动态属性（p214-215，原样保留）**

```json
PUT cars_with_custom_settings/_settings
{
  "settings": {
    "number_of_replicas": 2
  }
}
```
→ **`number_of_replicas` 是动态属性，索引 live 也无妨，属性会被立即应用。**

> [!note] 官方文档（p215）
> https://www.elastic.co/guide/en/elasticsearch/reference/7.15/index-modules.html#index-modules-settings

**为什么不能改分片数（原书 NOTE，p215，第三次强调）**：
```
shard_home = hash(doc_ID) % number_of_shards
```
**文档被索引时，它的"家分片"是分片数量的函数。修改分片数会破坏路由函数，已有文档可能被放错位置或被错误地分配到分片。**

**想用新设置重构索引的四步（p215）**：

1. **关闭当前索引**（该索引不能支持读写操作）；
2. **用新设置创建一个新索引**；
3. **把数据从旧索引迁移到新索引**（reindexing 操作）；
4. **把别名重新指向新索引**（假设该索引已有一个别名）。

**读取设置（p215-216）**：

**Listing 6.7 / 6.8 / 6.9（原样保留）**

```json
GET cars_with_custom_settings/_settings
```

```json
GET cars1,cars2,cars3/_settings #A 
GET cars*/_settings #B 
#A Fetches multiple index settings
#B Fetches the settings for the index identified with a wildcard (*)
```

```json
GET cars_with_custom_settings/_settings/index.number_of_shards
```

> [!note] 单属性取值的路径规则
> **属性被包在内层对象 `index` 里**，所以**必须用顶层对象作为前缀**：**`index.<attribute_name>`**。

##### 6.2.4 Index with mappings（p216）

**Listing 6.10（p216，原样保留）**

```json
PUT cars_with_mappings
{
  "mappings": { #A 
    "properties": { #B 
      "make":{
        "type": "text" #C 
      },
      "model":{
        "type": "text"
      },
      "registration_year":{#D 
        "type": "date",
        "format": "dd-MM-yyyy" #E 
      }
    }
  }
}
#A The mappings object encloses the properties.
#B The fields with data types of the car are declared here.
#C Declaring the make as a text type
#D Declaring the registration_year as a date type
#E The field’s custom format
```

**Listing 6.11：settings + mappings 组合（p217，原样保留）**

```json
PUT cars_with_settings_and_mappings #A
{
  "settings": { #B
    "number_of_replicas": 3
  }, 
  "mappings": {#C 
    "properties": { 
      ..
    }
  }
}
#A Index with both settings and mappings
#B Settings on the index
#C Mappings schema definition
```

##### 6.2.5 Index with aliases（p217）

**别名的两大用途**：

1. **从多个索引（作为单一别名）搜索或聚合数据**；
2. **在 re-indexing 期间实现零停机**。

> [!note] 一旦创建别名，就可以**像使用索引一样**用它做索引、查询等所有操作。
> **可以把多个索引归组并赋予一个别名**，于是**只需对一个别名写查询，而不是对十几个索引写**。

**方式一：建索引时用 `aliases` 对象（Listing 6.12，p217，原样保留）**

```json
PUT cars_for_aliases #A
{
  "aliases": {
    "my_new_cars_alias": {}#B 
  }
}
#A Creates an index with an alias
#B Points the alias to the index
```

**方式二：用 alias API（p217-218）**

```
PUT|POST <index_name>/_alias/<alias_name>
```

**Listing 6.13（p218，原样保留）**

```json
PUT cars_for_aliases/_alias/my_cars_alias
```

**单个别名指向多个索引（图 6.3，p219）**

**Listing 6.14（p219，原样保留）**

```json
PUT cars1,cars2,cars3/_alias/multi_cars_alias #A 
#A Comma-separated indices list
```

**Listing 6.15：用通配符（p219，原样保留）**

```json
PUT cars*/_alias/wildcard_cars_alias #A
#A All indices prefixed with cars
```

**Listing 6.16：`GET cars` 返回该索引的全部配置（p219-220，原样保留）**

```json
{
  "cars" : {
    "aliases" : { #A
      "all_cars_alias" : { },
      "my_cars_alias" : { },
      "wildcard_cars_alias" : { }
    },
    "mappings" : { ... }, #B
    "settings" : { ... }  #C 
  }
}
#A Shows all aliases created on this index
#B Shows the field mappings
#C Shows the settings
```

**取回别名详情（p220）**

```json
GET my_cars_alias/_alias
```

```json
GET all_cars_alias,my_cars_alias/_alias
```

###### MIGRATING DATA WITH ZERO DOWNTIME USING ALIASES（p220-221，图 6.4）

**问题**：生产环境索引的配置有时必须更新（新业务需求、技术增强、或修 bug）。**新属性可能与索引里的现有数据不兼容** → 那就**用新设置建一个新索引，把数据从旧索引迁过去**。
**但麻烦在于**：针对旧索引写的查询（`GET cars/_search { .. }`）**现在得改成跑在新索引（`cars_new`）上**。**如果这些查询被硬编码在应用代码里，你可能得为生产环境出一个 hotfix 版本。**

**零停机迁移五步（p220-221）**：

1. **创建一个别名 `vintage_cars_alias`，指向当前索引 `vintage_cars`；**
2. 因为新属性与现有索引不兼容，**创建一个带新设置的新索引 `vintage_cars_new`；**
3. **把数据从旧索引 reindex 到新索引；**
4. **重建已有的别名 `vintage_cars_alias`，让它指向新索引** —— 于是它现在指向 `vintage_cars_new`；
5. **所有针对 `vintage_cars_alias` 执行的查询，就都跑在新索引上了。**

> [!note] 结论
> **跑在别名上的查询现在从新索引取数据，而应用没有被重启（bounced）。你就这样实现了零停机。**

###### MULTIPLE ALIASING OPERATIONS USING THE `_aliases` API（p221-222）

- **`_alias` API 用于创建别名；`_aliases` API 用于在一个请求里执行多个别名相关动作** —— **添加、移除别名，甚至删除索引，一次搞定。**

**Listing 6.19：一次完成"摘旧指新"（p222，原样保留）**

```json
POST _aliases #A
{
  "actions": [#B 
    {
      "remove": {#C
        "index": "vintage_cars",
        "alias": "vintage_cars_alias"
      }
    },
    {
      "add": { #D
        "index": "vintage_cars_new",
        "alias": "vintage_cars_alias"
      }
    }
  ]  
}
#A Uses the _aliases API to execute multiple actions
#B Lists the individual actions
#C Removes the alias that points to an old index
#D Adds an alias that points to a new index
```

**Listing 6.20：一个别名指向多个索引（p222，原样保留）**

```json
POST _aliases
{
  "actions": [
    {
      "add": {
        "indices": ["vintage_cars","power_cars","rare_cars","luxury_cars"],
        "alias": "high_end_cars_alais"
      }
    }
  ]
}
```

> [!warning] 原书笔误（如实标注）
> Listing 6.20 里别名写成了 **`high_end_cars_alais`**（alais），但正文描述用的是 **`high_end_cars_alias`**。
> 另：正文说 "The code in listing 6.14 performs two distinct aliasing operations"，但对应的代码标号是 **Listing 6.19**（6.14 是"单别名指向多索引"）。

#### 6.3 Reading indices（p223）

**索引分两类**：**public indices（公共索引，通常由用户或应用创建来存数据）** 与 **hidden indices（隐藏索引）**。

##### 6.3.1 Reading public indices（p223-224）

**Listing 6.21 / 6.22 / 6.23（原样保留）**

```json
GET cars1,cars2,cars3  #A
#A Retrieves details of three indices
```

```json
GET ca*  #A
#A Returns all indices prefixed with ca
```

```json
GET mov*,stu*
```

> [!warning] Kibana 的空格陷阱（原书 NOTE，p223，实操必记）
> **Kibana 会在多索引 URL 的索引之间有空格时报错** —— `GET cars1, cars2` **会失败**，因为逗号后面有个空格。
> **务必确保多个索引之间只用逗号分隔，不要带空格。**

**Listing 6.24：分别取各类配置（p224，原样保留）**

```json
GET cars/_settings #A 
GET cars/_mapping  #B
GET cars/_alias    #C 
#A Gets the settings from the _settings endpoint
#B Gets the mappings from the _mapping endpoint
#C Gets the aliases from the _alias endpoint
```

> [!tip] 判断索引是否存在（原书 NOTE，p224）
> **`HEAD <index_name>`** —— 例：**`HEAD cars`**：
> **索引存在 → 返回 `200 - OK`**；**不存在 → 返回 `404 - Not Found`**。

##### 6.3.2 Reading hidden indices（p224）

- **隐藏索引类似计算机文件系统里的隐藏文件夹**（以点开头，如 `.etc`、`.git`、`.bash`），**通常保留给系统管理使用**（Kibana 或应用健康等）。
- **创建隐藏索引：索引名前加点** —— **`PUT .old_cars`**。
- **`GET _all` 或 `GET *` 会取回所有索引，包括隐藏索引。**

> [!warning] 原书建议（NOTE，p224）
> **虽然在版本 8 及更早，因为 ES 没有检查与制衡机制，我们可以把隐藏索引当公共索引用，但这在未来版本会改变** —— **所有隐藏索引都会被保留给系统相关工作。**
> **建议：不要为业务数据创建隐藏索引。**

> [!info] 建议复习原书图表：第 225 页 - 图 6.5（`GET _all` 的结果）
> 一句话概括：该图列出**全部索引，公共的与隐藏的都在内**（隐藏索引的特征是**名字前面带一个点**）；
> 核心结论是 **`GET _all` / `GET *` 是看清集群里到底有哪些索引（含 Kibana 系统索引）的唯一入口**，排障容量问题时先看这里。

#### 6.4 Deleting indices（p225-226）

**删除已有索引很直接：对索引执行 DELETE 动作（`DELETE <index_name>`）就会永久删除它。**
例：**`DELETE cars`** —— 命令一发出，cars 索引就没了，**该索引里的所有文档也永远消失了**。

**Listing 6.25：一次删多个索引（p225，原样保留）**

```json
DELETE cars,movies,order 
```

| 删除范围 | 命令 |
|---|---|
| 多个（逗号分隔） | `DELETE cars,movies,order` |
| 通配符 | **`DELETE *`** |
| **连隐藏索引一起删** | 必须用 **`DELETE _all`** |

> [!warning] 原书警告（WARNING 框，p226）
> **意外删除索引会导致永久数据丢失。使用 DELETE API 时必须极度谨慎，因为意外的调用会让系统不稳定。**

**只删别名（不删索引）（p226）**

**Listing 6.26（p226，原样保留）**

```json
DELETE cars/_alias/cars_alias  #A 
#A Delete the cars_alias 
```

> [!note] 区别
> **删除整个索引**会**一并删掉 mappings、settings、aliases 和数据**；而 `_alias` API **只删别名**。

#### 6.5 Closing and opening indices（p226）

##### 6.5.1 Closing indices（p226-228）

**关闭索引 = 停止营业**：**对该索引的任何操作都会停止** —— **不再有文档索引，也不再有搜索与分析查询。**

> [!warning] 关闭前必须谨慎（原书 NOTE，p226）
> **因为关闭的索引不能用于业务操作**，如果**索引被关闭却仍被你的代码引用，有可能破坏系统**。
> **这正是"应该依赖别名而不是真实索引"的一个好理由！**

**close index API（`_close`）语法**：`POST <index_name>/_close`

**Listing 6.27（p226，原样保留）**

```json
POST cars/_close?wait_for_active_shards=index-setting
```

> [!note] `wait_for_active_shards` 的版本差异（p226-227）
> - 它是**一个正整数**，**指示服务器在把响应返回给客户端之前，等待请求处理完所有必需的活动分片**。
> - **到版本 7 为止，默认值是 `0`**；**从版本 8 起改为 `index-setting`**。
> - 直接执行不带该参数会在 Kibana 响应面板弹出一条信息提示（说明该属性默认值已变）。

**Listing 6.28 / 6.29：关闭多个/全部（p227，原样保留）**

```json
POST cars1,*mov*,students*/_close?wait_for_active_shards=index-setting
```

```json
POST */_close?wait_for_active_shards=index-setting #A 
#A Closes all indices in the cluster
```

> [!warning] 别把系统搞崩（p227）
> **关闭（或打开）所有索引可能让系统不稳定** —— 这是那种"**不加考虑就执行会导致灾难性后果，包括把系统搞挂或搞到不可修复**"的超级管理员能力。
> **只有管理员才应该关掉这个特性（尤其在生产）** —— 把 **`action.destructive_requires_name`** 设为 **`true`**（写在 **`elasticsearch.yml`** 里，或用 cluster settings API 更新）。

**Listing 6.30（p227，原样保留）**

```json
PUT _cluster/settings
{
  "persistent": {
    "action.destructive_requires_name":true
  }
}
```
→ **一旦禁用该特性，执行 close 动作时必须提供具体的索引名**，**不能再用 `_all` 或 `*`**。

**关闭索引的收益（p227）**：**关闭索引会阻断读写操作**，从而**最小化了在集群中维护这些分片的开销** —— **资源被释放、内存被回收**。

**彻底禁止关闭索引（p227-228）**：把 **`cluster.indices.close.enable`** 设为 **`false`**（**默认为 `true`**）。

**Listing 6.31（p228，原样保留）**

```json
PUT _cluster/settings
{
  "persistent": {
    "cluster.indices.close.enable":false
  }
}
```

##### 6.5.2 Opening indices（p228）

**打开索引 = 把分片重新踢回业务状态** —— 就绪后即可索引与搜索。

**Listing 6.32（p228，原样保留）**

```json
POST cars/_open
```

> [!note] 与 `_close` 一样，**`_open` API 也可以作用于多个索引，包括用通配符指定**。

#### 6.6 Index templates（p228）

**动机**：**在不同索引之间逐个复制同样的 settings 既乏味又容易出错。**
**如果我们预先定义一个带 schema 的索引模板，那么当索引名匹配该模板时，新建的索引就会隐式地按这个 schema 成型** —— **任何新索引都遵循同样的设置，从而在组织内保持同质（homogenous）**；**DevOps 也不必一遍遍向各个团队宣讲最优设置。**

**典型用例（p229）**：**按环境建模式** —— **开发环境索引 3 分片 + 2 副本；生产环境索引 10 分片 + 每分片 5 副本。**

- 模板可以**把 mappings、settings、aliases 与一个索引名打包在一起**；**新建索引时若名字匹配模式，模板就被应用**。
- **也可以基于 glob 模式创建模板**（通配符、前缀等）。
  > **glob 模式**：计算机软件中常用于表示文件名扩展（如 `*.txt`、`*.cmd`、`*.bat`）。
- ⚠️ **ES 从 7.8 版本起升级了模板功能** —— 新版本更抽象、更可复用。**旧版索引模板参见附录 3。**

##### 6.6.1 Creating index templates（p229）

**自 ES 7.8 起，索引模板分两类**：

| 类别 | 说明 |
|---|---|
| **Composable index templates（可组合索引模板，简称 index templates）** | **由零个或多个 component templates 组合而成。** 也可以**独立存在**（不关联任何 component template），此时**所有模板特性（mappings、settings、aliases）都包含在自身内部** |
| **Component templates（组件模板）** | **本身也是一个模板，但不与 index template 关联就没什么用**。可以**被多个 index template 关联**。通常做法：**开发一个 component template（如为开发环境指定 codecs），再通过 composable index templates 同时挂到多个索引上** |

> [!info] 建议复习原书图表：第 230 页 - 图 6.6（可组合模板由组件模板构成）
> 一句话概括：indexing template A / C / D **共享** component templates（例如 component template 2 被三个索引模板共用），而 **indexing template 2 是独立的、不含任何组件模板**；
> 核心结论是 **组件模板的价值在于"一份配置多处复用"，索引模板负责"按模式匹配并组合"**。

**两条规则（p229-230）**：

1. **带显式配置创建的索引，其配置优先级高于 index template 或 component template 里定义的配置** —— **如果你用显式设置创建索引，就别指望它们会被模板覆盖。**
2. **Legacy templates（旧版模板）的优先级低于 composable templates。**

###### CREATING COMPOSABLE (INDEX) TEMPLATES（p230-231）

**用 `_index_template` 端点创建**，提供所需的 mappings、settings、aliases 以及 **index pattern**。

**Listing 6.33：为 cars 建模板（p231，原样保留）**

```json
POST _index_template/cars_template
{
  "index_patterns": ["*cars*"],
  "priority": 1, 
  "template": {
    "mappings": {
      "properties":{
        "created_at":{
          "type":"date"
        },
        "created_by":{
          "type":"text"
        }
      }
    }
  }
}
```

> [!note] 效果
> 模板创建后带索引模式 **`*cars*`**。**新建索引时若名字匹配（如 `vintage_cars`），该索引就带着模板里定义的配置被创建** —— **`new_cars`、`sports_cars`、`vintage_cars` 都会获得 `created_by` 与 `created_at` 属性**。
> （若模板里定义了 shards=1、replicas=3，它们也会被一并继承。）
> 执行时**可能会收到一条 deprecation warning，暂时忽略即可**。

###### TEMPLATE PRIORITY（p232）

- **索引模板带一个 priority（优先级，创建时定义的正数）：数字越大，优先级越高。**
- **当一个索引匹配到多个 index template 时，用优先级更高的那个。**
- **多个模板匹配时，ES 会应用所有匹配模板的设置，但被更高优先级的覆盖。**

```json
POST _index_template/cars_template_mar21 
{ 
  "index_patterns": ["*cars*"], 
  "priority": 20, #A 
  "template": { ... } 
} 
POST _index_template/cars_template_feb21 
{ 
  "index_patterns": ["*cars*"], 
  "priority": 30, #B 
   "template": { ... } 
} 
#A The lower priority index template
#B Same matching template but with a higher priority
```

> [!warning] 反直觉示例（作者原话："though the names suggest the other way!"）
> **名字叫 `cars_template_mar21`（3 月）的优先级是 20，名字叫 `cars_template_feb21`（2 月）的优先级是 30** ——
> **最终生效的是 feb21（较旧的那份），因为它的 priority 更高。**
> 例：若 mar21 里定义了 `codec: best_compression`，**它会被 feb21 里的 `default` 覆盖**。

###### CREATING COMPONENT TEMPLATES（p232-234）

**动机（DevOps 视角）**：**为每个环境创建带预设配置的索引** —— 与其手工一遍遍应用配置，**不如为每个环境创建一个 component template**。

**A component template 就是一个可复用的配置块**，用来拼装更多的 index template。**它本身没有价值，除非与 index template 结合**；通过 **`_component_template`** 端点暴露。

**Listing 6.34：开发环境的 settings 组件模板（p233，原样保留）**

```json
POST _component_template/dev_settings_component_template
{
  "template":{
    "settings":{
      "number_of_shards":3,
      "number_of_replicas":3
    }
  }
}
```

**Listing 6.35：带 mapping schema 的组件模板（p233，原样保留）**

```json
POST _component_template/dev_mapping_component_template
{
  "template": {
    "mappings": {
      "properties": {
        "created_by": {
          "type": "text"
        },
        "version": {
          "type": "float"
        }
      }
    }
  }
}
```

**Listing 6.36：把组件模板组合进索引模板（p233，原样保留）**

```json
POST _index_template/composed_cars_template
{
  "index_patterns": ["*cars*"], 
  "priority": 200, 
  "composed_of": ["dev_settings_component_template",
                  "dev_mapping_component_template"]
}
```

> [!note] 要点
> - **`composed_of` 标签是你想应用的全部 component template 的集合** —— 本例选了 settings 与 mappings 两个组件模板。
> - **组件模板不定义任何 index pattern**，它**只是一段为我们配置若干属性的代码块**。
> - 一旦脚本执行，**任何名字里含 cars 的新建索引（`vintage_cars`、`my_cars_old`、`cars_sold_in_feb` 等）都会带上由两个组件模板推导出的配置**。
> - **生产环境可照此做一个 `prod_*` 版本的组件模板。**

#### 6.7 Monitoring and managing indices（p234）

ES **对流入索引的数据以及被取出的数据提供详细统计**，并提供 API 生成报告：**索引持有了多少文档、被删除的文档数、merge 与 flush 统计**等。

##### 6.7.1 Index statistics（p234-236）

**每个索引都会生成统计信息**：**文档总数、被删除文档数、分片的内存、get 与 search 请求数据**等。
**`_stats` API 帮我们取回索引的统计信息，主分片与副本分片都有。**

**Listing 6.37（p235，原样保留）**

```json
GET cars/_stats
```

> [!info] 建议复习原书图表：第 235-236 页 - 图 6.7 / 图 6.8（`GET cars/_stats` 的响应）
> 一句话概括：响应里有 **`_all` 块（所有索引的聚合统计）** 与 **`indices` 块（每个索引各自的统计）**，而**每个块里又分 `primaries` 桶（仅主分片）与 `total` 桶（主+副本）**；
> 核心结论是 **看统计时先分清"主分片 vs 全部"和"单索引 vs 全集群"，否则 doc 数、store 大小会差一倍。**

**响应结构（p235）**：

| 层级 | 内容 |
|---|---|
| **`_all` 块** | **所有索引合并后的聚合统计** |
| **`indices` 块** | **各个索引（集群中每个索引）的统计** |
| 每个块内的两个桶 | **`primaries`** = 仅主分片的统计；**`total`** = 主分片 + 副本分片的统计 |

**Table 6.1：`_stats` 端点返回的索引统计（p236，原样保留）**

| Stat | Description |
|---|---|
| **`docs`** | The number of documents that exists in the index as well as the number of documents that were deleted |
| **`store`** | The size of the index (in bytes) |
| **`get`** | The number of GET operations on the index |
| **`search`** | Search operations including query, scroll, and suggest times. |
| **`refresh`** | The number of refresh operations |

> [!note] 还有更多统计：**indexing、merge、completion、field data、segments** 等（因篇幅从表中略去）。
> 完整列表：https://www.elastic.co/guide/en/elasticsearch/reference/current/indices.html#monitoring
> **ES 返回的统计超过一打（over a dozen）。**

##### 6.7.2 Multiple indices and statistics（p237）

**Listing 6.38 / 6.39 / 6.40（原样保留）**

```json
GET cars1,cars2,cars3/_stats
```

```json
GET cars*/_stats
```

```json
GET */_stats
```
（⚠️ Listing 6.40 正文说"包括隐藏索引"）

**只要 segments 相关的统计（Listing 6.41，p237，原样保留）**

```json
GET cars/_stats/segments
```

响应片段（原样保留，真实数值）：

```json
"segments" : {
        "count" : 1,
        "memory_in_bytes" : 1564,
        "terms_memory_in_bytes" : 736,
        "stored_fields_memory_in_bytes" : 488,
        "term_vectors_memory_in_bytes" : 0,
        "norms_memory_in_bytes" : 64,
        "points_memory_in_bytes" : 0,
        "doc_values_memory_in_bytes" : 276,
        "index_writer_memory_in_bytes" : 0,
        "version_map_memory_in_bytes" : 0,
        "fixed_bit_set_memory_in_bytes" : 0,
        "max_unsafe_auto_id_timestamp" : -1,
        "file_sizes" : { }
      }
```

> [!tip] 更底层的段视图（p237-238）
> ES 另提供 **index segments API**：**`GET cars/_segments`** 可以**窥视段的底层细节**（图 6.9，p238）。
> **也可以用 `GET _segments` 拿到整个索引范围的段信息。**

#### 6.8 Advanced operations（p238）

**除了创建/读取/删除这类基础操作，还能做高级操作**：**拆分（splitting）索引以增加分片**、**收缩（shrinking）索引以缩小**、以及**按周期（如每天）rollover**。

##### 6.8.1 Splitting an index（p238-240）

**动机**：**索引可能需要承载过载的数据，于是需要增加分片来管理内存并均匀分布。**
例：**一个有 5 个主分片的 cars 索引过载了 → 可以把它拆成一个有 15 个主分片的新索引。**
**这种把索引从小尺寸扩展到更大尺寸的操作就叫 splitting（拆分）。拆分无非就是"创建一个有更多分片的新索引，并把旧索引的数据拷进去"。**

**前置步骤：先把索引设为只读（Listing 6.42，p239，原样保留）**

```json
PUT all_cars/_settings #A 
{ 
  "settings":{ 
    "index.blocks.write":"true" #B 
  } 
} 
#A Uses the settings API
#B Closes the index for writing operations
```

**split API 格式**：`POST <source_index>/_split/<target_index>`

**Listing 6.43：把 all_cars 拆成 12 分片（p239，原样保留）**

```json
POST all_cars/_split/all_cars_new #A 
{ 
  "settings": { 
    "index.number_of_shards": 12 #B  
  } 
} 
#A _split expects a target index
#B Sets the number of shards on the new index
```

> [!note] 同步性
> **拆分操作是同步操作** —— **客户端的请求会一直等待响应，直到该过程完成。**

**拆分的四条规则（p240）**：

1. **目标索引在此操作前必须不存在**（除了你在拆分请求对象里提供的配置，**源索引的一份精确拷贝会被转移到目标索引**）；
2. **目标索引的分片数必须是源索引分片数的倍数**。源索引 3 个主分片 → 目标可以是 **3、6、9……**；
3. **目标索引的主分片数永远不能少于源的主分片数**（拆分是为了给索引更多空间）；
4. **目标索引的节点必须有足够的空间**。

**违规示例（p240）** —— 源 3 分片却要求拆成 14：

```json
POST all_cars/_split/all_cars_new 

{ 
  "settings": { 
    "index.number_of_shards": 14 
  } 
} 
```

```
"reason" : "the number of source shards [3] must be a factor of [14]" 
```

> [!note] 拆分期间发生了什么（p240）
> 1. **所有配置（settings、mappings、aliases）从源索引拷进新建的目标索引**；
> 2. **ES 把源段的硬链接（hard links）移到目标索引**；
> 3. **所有文档被重新哈希（rehashed）**，因为文档的"家"变了。
>
> ⚠️ **split API 不能改目标索引的任何设置（除了增加分片）** —— 配置是原样拷贝的。

##### 6.8.2 Shrinking an index（p241-242）

**拆分是"加分片扩容"，收缩是它的反面：减少分片数。** 收缩**把散落在各分片里的文档合并到更少的分片中**。ES 提供 **`_shrink` API**。

**例（p241）**：一个分布在 **50 个分片**上的 `all_cars` 索引，想缩到 **5 个分片**。

**Listing 6.44：收缩前的准备（p241，原样保留）**

```json
PUT all_cars/_settings
{
  "settings": {
    "index.blocks.write": true,
    "index.routing.allocation.require._name": "node1"
  }
}
```

**shrink 格式**：`PUT <source_index>/_shrink/<target_index>`

**Listing 6.45（p241，原样保留）**

```json
PUT all_cars/_shrink/all_cars_new2 #A 
{ 
  "settings":{ 
    "index.blocks.write":null,#B  
    "index.routing.allocation.require._name":null,#C  
    "index.number_of_shards":1,#D  
    "index.number_of_replicas":5 
  } 
} 
#A Shrinks the source index
#B Removes the read-only instruction 
#C Sets the node name to null
#D Reduces the number of shards
```

> [!warning] 为什么要把两个属性置为 null？（p241）
> 源索引被设了**只读**和**分配节点名**两个属性。**如果不重置，这些设置会被带到新的目标索引上。**
> 所以在脚本里**把它们置空（nullify），使目标索引在创建时不受这些限制**。
> 另外**为目标索引创建指向源索引文件段的硬链接**。

**收缩的五条前置/约束（p242）**：

1. **源索引必须被关闭写入（设为只读）**。虽非强制，但**建议在开始收缩前也把副本关掉**（`index.number_of_replicas` 设为 0 —— 它是动态属性，live 索引上可改）；
2. **目标索引在收缩前必须不存在**；
3. **目标索引的所有分片必须驻留在同一个节点上** —— 通过设置 **`index.routing.allocation.require.<node_name>`** 实现；
4. **目标索引的分片数只能是源索引分片数的因子** —— **50 分片的 all_cars 只能缩到 25、10、5 或 1**；
5. **目标索引的节点满足内存要求。**

> [!tip] 适用场景
> **分片很多但数据稀疏分布时使用收缩** —— 顾名思义，目的就是**减少分片数**。

##### 6.8.3 Rolling over an index alias（p242-245）

**与 splitting 的区别（关键）**：
- **splitting 只是把数据重新调整到更多分片里**；
- **rollover 则是把当前索引滚动到一个新的空白索引上** —— **文档不会被拷到新索引**；**旧索引变成只读，之后任何新文档都索引进这个滚动出来的新索引**。

**例**：有索引 `app-000001` → rollover 创建 `app-000002` → 再来一次 → `app-000003`，依此类推。

> [!note] 典型场景：时序数据（p242）
> **时序数据（通常按每天/每周/每月这样的特定周期产生）通常存放在为某个时间段创建的索引里。**
> 例：应用日志按日期建索引 —— **`logs-18-sept-21`、`logs-19-sept-21`** 等。

**rollover 的两个步骤（p243）**：

1. **ES 创建一个指向该索引的别名**（如 `cars_2021-000001`）。**在创建别名之前，必须把 `is_write_index` 设为 true 以确保索引可写** —— **目的是让别名至少有一个可写的后备索引**。
2. **ES 用 `_rollover` API 在该别名上调用 rollover 命令** → 创建新的滚动索引（如 `cars_2021-000002`）。
   （⚠️ 原文此处写作 **`_roller` API**，应为 **`_rollover`** —— 笔误。）

> [!note] 后缀规则（原书 NOTE，p243）
> **尾缀（如 `000001`）是一个正数，ES 期望索引以此创建。ES 只能从正数开始递增，起始数字是多少并不重要。**
> **只要是正整数，ES 就会递增并往前走。** 例：给 `my-index-04` 或 `my-index-0004` → **下一个滚动索引会是 `my-index-000005`** —— **ES 会自动用零填充后缀**。

###### CREATING AN ALIAS FOR ROLLOVER OPERATIONS（p243-244）

**Listing 6.46（p243，原样保留）**

```json
POST _aliases #A 
{ 
  "actions": [ #B  
    { 
      "add": { #C  
        "index": "cars_2021-000001", #D  
        "alias": "latest_cars_a",#E  
        "is_write_index": true #F  
      } 
    } 
  ] 
} 
#A Uses the _aliases API to invoke an add action
#B The set of actions
#C The add action
#D The index
#E Creates the alias
#F Makes the index writable
```

> [!warning] 硬要求
> **别名必须指向一个可写索引** —— 这就是为什么要设 **`is_write_index: true`**。
> **若别名指向多个索引，至少有一个必须是可写索引。**

###### ISSUING A ROLLOVER OPERATION（p244）

**Listing 6.47（p244，原样保留）**

```json
POST latest_cars_a/_rollover
```

> [!note] 关键观察
> **`_rollover` 端点是在别名上调用的，而不是在索引上。**

**Listing 6.48：响应（p244，原样保留）**

```json
{
  "acknowledged" : true,
  "shards_acknowledged" : true,
  "old_index" : "latest_cars-000001", #A Old index name
  "new_index" : "latest_cars-000002", #B New index name
  "rolled_over" : true,
  "dry_run" : false,
  "conditions" : { }
}
```

**幕后发生的四件事（p244-245）**：

1. **用与旧的相同的配置创建一个新索引**（`cars_2021-000002`）—— **名字前缀不变，破折号后的后缀递增**；
2. **把别名重新映射（remap）到刚生成的新索引**；
3. **我们的查询不受影响** —— 因为**所有查询本来就是针对别名写的，而不是物理索引**；
4. **删除当前索引上的别名，并把它重新指向新建的滚动索引。**

**rollover 命令执行的动作集合（p245）**：
- **把当前索引设为只读**（只能执行查询）；
- **用合适的命名约定创建一个新索引**；
- **把别名重新指向这个新索引。**

> [!note] 再次调用 → 创建 `cars_2021-000003`，**别名被重新指派到这个新索引，而不是旧的 `cars_2021-000002`。**

###### Naming conventions（p245）

**`_rollover` API 有两种格式**：

```
POST <index_alias>/_rollover 
or 
POST <index_alias>/_rollover/<target_index_name> 
```

- **第二种**：显式给目标索引名 → rollover 用给定参数作为目标索引名创建索引。
- **第一种（不给索引名）有特殊的命名约定**：**`<index_name>-00000N`** —— **破折号后的数字总是由 6 位数字组成，不足补零。**
  **若你的索引遵循这个格式，rollover 会用相同前缀创建一个新索引，后缀自动递增到下一个数字**：`<index_name>-00000N + 1`。
  **递增从你原始索引号所在处开始** —— 例：**`my_cars-000034` 会递增为 `my_cars-000035`**。

> [!question] 承上启下（p245）
> - **能否在分片大小超过某个阈值时自动 rollover？**
> - **能否为每天的日志自动实例化一个新索引？**
> → 这两个问题由 **索引生命周期管理（ILM）** 来回答。

#### 6.9 Index life-cycle management（ILM，p246）

> [!warning] 原书章节编号缺失（如实标注）
> 语料中 p246 是一段 NOTE 与引入文字，**`6.9` 这个编号标题本身缺失**，直接出现了 `6.9.1 About the index life cycle`。笔记按惯例补上 `#### 6.9` 标题。

> [!tip] 原书建议（NOTE，p246）
> **ILM 是高级话题，刚起步时很可能用不到，可以先跳过**，等需要处理时序数据、需要"按策略自动 rollover / freeze / delete"时再回来看。

**为什么需要 ILM（p246）**：
- **索引会随时间与数据涌入而变大**：**有时索引写得太频繁导致底层分片内存耗尽；有时大部分分片却填充得很稀疏** —— **前者自动 rollover、后者自动 shrink，岂不美哉？**
- **时序数据**需要**跨日时让对应索引也跟着滚动** —— 例：**`my-app-2021-10-24.log` → `my-app-2021-10-25.log`**（图 6.10，p246）。
- 当然可以**写一个定时任务来做**，但 Elastic 已发布了 **ILM** 特性。

> [!abstract] ILM 是什么
> **ILM 就是基于生命周期策略（life-cycle policy）来管理索引**。
> **策略（policy）是一份定义，声明若干规则；当规则的条件被满足时，引擎就执行这些规则。**
> 可定义的触发条件举例：**索引达到某个大小（如 40 GB）**、**文档数超过 10,000**、**日期翻篇**。

##### 6.9.1 About the index life cycle（p247-248）

**一个索引有五个生命周期阶段：hot、warm、cold、frozen、delete**（图 6.11，p247）。

| 阶段 | 说明 |
|---|---|
| **Hot** | **索引处于完全运行模式。读写都可用**，因此**既能索引也能查询** |
| **Warm** | **索引处于只读模式。索引（写入）被关闭，但查询仍然开放**，所以**搜索与聚合查询仍由该索引提供服务** |
| **Cold** | **只读模式**。与 warm 类似（**写入关闭、查询开放**），但**查询被预期为不频繁（infrequent）**。此阶段**搜索查询的响应时间可能变慢** |
| **Frozen** | 与 cold 类似（**写入关闭、查询允许**），但**查询更不频繁甚至罕见**。此阶段**用户可能会察觉到查询响应时间更长** |
| **Delete** | **索引的最终阶段 —— 索引被永久删除**。**数据被擦除，资源被释放。**<br>⚠️ **通常期望在删除前先对该索引做一个快照（snapshot）**，以便将来可以从快照恢复数据 |

> [!note] 重要性质（p248）
> **从 hot 阶段到其它各阶段的转换都是可选的** —— **索引在 hot 阶段创建后，可以一直停留在 hot，也可以转换到其余四个阶段中的任意一个。**

##### 6.9.2 Managing life cycle manually（p248-249）

**ILM API 格式**：**`_ilm/policy/<index_policy_name>`**

**整个过程分两步**：**① 定义生命周期策略 ② 把策略关联到索引以执行**。

###### STEP 1: DEFINING A LIFE-CYCLE POLICY（p248-249）

**Listing 6.49（p248，原样保留）**

```json
PUT _ilm/policy/hot_delete_policy #A 
{ 
  "policy": { #B  
    "phases": { 
      "hot": { #C  
        "min_age": "1d", #D  
        "actions": {    #E  
          "set_priority": {  #F  
            "priority": 250 
          } 
        } 
      },  
      "delete": {  #G 
        "actions": { 
          "delete" : { } 
        } 
      } 
    } 
  } 
} 
#A The ILM API
#B Defines the policy and its phases
#C Defines the first phase (the hot phase)
#D Sets the minimum age before other actions are carried out
#E Defines the actions that must be carried out
#F Sets the priority 
#G Defines the delete phase
```

| 阶段 | 定义 |
|---|---|
| **Hot** | **索引预期至少存活一天（min_age = 1d），之后才执行动作。** actions 块设置了一个**优先级（本例 250）** —— **优先级更高的索引在节点恢复时会被优先处理** |
| **Delete** | **hot 阶段的所有动作完成后，索引被删除。因为 delete 阶段没有 min_age，所以 hot 阶段一结束，delete 动作立刻生效** |

###### STEP 2: ASSOCIATING THE POLICY WITH AN INDEX（p249）

**Listing 6.50（p249，原样保留）**

```json
PUT hot_delete_policy_index
{
  "settings": { #A We use settings object to set the property
    "index.lifecycle.name":"hot_delete_policy" # Name of the policy
  }
}
```

> [!note] 效果
> 索引创建后**首先进入 hot 阶段，并在该阶段停留一天（min_age=1d）**，之后**应用若干动作（本例是给索引设一个优先级）**。
> **hot 阶段一完成（精确说是一天后），索引就转换到下一阶段 —— 本例是 delete 阶段，索引被自动删除。**

> [!warning] 生产警示（原书 NOTE，p249）
> **该策略会在一天后删除索引。如果在生产里用它，删除阶段之后你会发现索引已不存在（delete 阶段会清除一切）。**

> [!tip] 可以定义更精细的策略（p249）
> 例：**hot 阶段 45 天 → warm 阶段存活一个月 → cold 阶段一年 → 一年后删除**。

##### 6.9.3 Life cycle with rollover（p250-252）

**需求（p250）**：让时序索引在满足以下任一条件时自动滚动：

- **每到一个新的一天**；
- **文档数达到 10,000**；
- **索引大小达到 10 GB**。

**Listing 6.51（p250，原样保留）**

```json
PUT _ilm/policy/hot_simple_policy
{
  "policy": {
    "phases": {
      "hot": {   #A 
        "min_age": "0ms", #B 
        "actions": {
          "rollover": {   #C 
            "max_age": "1d",
            "max_docs": 10000,
            "max_size": "10gb"
          }
        }
      }
    }
  }
}
#A Declares a hot phase 
#B Index enters this phase instantly.
#C Index rolls over if any of the conditions are met.
```

**第二步：创建索引模板，把策略挂上去（Listing 6.52，p251，原样保留）**

```json
PUT _index_template/mysql_logs_template
{
  "index_patterns": ["mysql-*"], #A
  "template":{
    "settings":{
      "index.lifecycle.name":"hot_simple_policy", #B
      "index.lifecycle.rollover_alias":"mysql-logs-alias" #C
    }
  }
}
#A The index pattern for all mysql indices
#B Attaching the policy
#C Attaching an alias
```

> [!warning] 两个必须设置项
> 1. **必须设置 `index.lifecycle.name`** 把策略与该索引模板关联；
> 2. **因为策略定义里 hot 阶段带 rollover，所以还必须提供 `index.lifecycle.rollover_alias` 的名字。**

**第三步：创建一个匹配模式的索引，且带数字后缀（Listing 6.53，p251，原样保留）**

```json
PUT mysql-index-000001   #A 
{ 
  "aliases": { 
    "mysql-logs-alias": {   #B  
      "is_write_index":true #C  
    } 
  } 
} 
#A Creates an index with the appropriate format
#B Enables the alias
#C The backing index must be writable.
```

**执行链路（p251）**：
索引创建 → **因为 min_age = 0ms，索引立刻进入 hot 阶段** → 进入该阶段的 rollover 动作 → **索引停留于此，直到任一条件（age / size / docs）被满足** → **条件成立即执行 rollover，创建 `mysql-index-000002`** → **别名自动重新映射指向新索引** → 如此循环。

###### POLICY SCAN INTERVAL（p252，排障必记）

> [!warning] 默认 10 分钟轮询（极高频踩坑）
> **策略默认每 10 分钟被扫描一次。**
> 开发期常见现象：**明明把 min_age / max_age 设成了毫秒级，却发现没有任何阶段被执行** ——
> **不是生命周期策略没被调用，而是策略还在等下一次扫描。**

**修改轮询周期（原样保留）**

```json
PUT _cluster/settings
{
  "persistent": {
     "indices.lifecycle.poll_interval":"10ms"
  }
}
```

**Listing 6.54：多阶段的高级策略（p253，原样保留）**

```json
PUT _ilm/policy/hot_warm_delete_policy
{
  "policy": {
    "phases": {
      "hot": { 
        "min_age": "1d", #A 
        "actions": {
          "rollover": {  #B 
            "max_size": "40gb",
            "max_age": "6d"
          },
          "set_priority": { #C 
            "priority": 50
          }
        }
      },
      "warm": { 
        "min_age": "7d", #D 
        "actions": {
          "shrink": {    #E 
            "number_of_shards": 1
          }
        }
      },
      "delete": {      #F 
        "min_age": "30d", #G 
        "actions": {
          "delete": {}
        }
      }
    }
  }
}
#A The index waits for one day before becoming hot.
#B Rolls over when one of the conditions is met
#C Sets the priority (an additional action)
#D Wait for 7 days before carrying out the actions
#E Shrinks the index 
#F Deletes the index, but ...
#G ... before deleting, stay in this phase for 30 days
```

**三阶段解读（p253-254）**：

| 阶段 | 行为 |
|---|---|
| **Hot** | **因为 min_age = 1d，索引在一天后进入此阶段。** 之后**进入 roll-over 阶段并等待条件被满足**：**最大 40 GB（`max_size`）或年龄超过 6 天（`max_age`）**。**任一条件满足 → 从 hot 转换到 warm** |
| **Warm** | **进入 warm 后要停留约一周（min_age = 7d）才执行动作。** **第七天之后，索引被收缩到一个节点（`number_of_shards: 1`）** |
| **Delete** | **索引在此阶段停留 30 天（min_age = 30d）。时间一到，索引被永久删除。**<br>⚠️ **删除不可逆！建议先备份再永久删除。** |

#### 6.10 小结（p254）

- **ES 暴露索引 API 用于创建、读取、删除、更新索引。**
- **每个索引有三组配置：aliases、settings、mappings。**
- **索引可以隐式或显式创建**：
  - **隐式创建在"索引不存在 + 首次索引文档"时触发**；**隐式创建的索引会应用默认配置（如 1 副本 + 1 分片）**；

  - **显式创建**发生在**用 index API 以自定义配置集实例化索引**时。
- **索引模板（index template）**让我们用**预定义配置**创建索引：这些配置**按名称匹配，在创建索引时自动套用**。
- **索引可以用 shrink 或 split 机制调整大小（resize）**：**shrinking 缩小分片**，**splitting 增加主分片数**。
- **索引可以按需条件性 rollover**。
- **索引生命周期 ILM** 负责让索引在生命周期阶段之间迁移：**hot、warm、cold、delete**。
  - **hot 阶段**：索引**完全可运作**，**对搜索和索引都开放**；
  - **warm / cold 阶段**：索引**只读**。

> [!warning] ⚠️ 原书前后不一致（如实标注）
> 本小结（p254）列的 ILM 阶段是 **hot / warm / cold / delete**（四阶段，**没有 frozen**）；而本章 6.9（p246 起）正文明确写了 **hot / warm / cold / frozen / delete** 五阶段。笔记两处均按原书保留，复习时以官方 ILM 定义为准。

---

## 第四篇 文本分析与搜索（第 7-9 章左右）

### 第 7 章 Text analysis（p255）

> [!abstract] 本章主线
> **Elasticsearch** 在**幕后对 incoming 文本做大量"脏活累活（ground and grunt work）"**：**清洗文本 → 切分成 tokens → 富化 tokens → 存入 倒排索引**。
> 检索时，**查询串也要走同样的处理流程**，再与存储的 tokens 比对、召回并打分。
> 这个过程叫 **text analysis（文本分析）**，通常**期望对所有 text 字段执行**。
> 目标不只是"快"，而是**召回相关结果**：搜 "K8s" 应该能搜出 Kubernetes 的书；搜 "emojis" 应该能搜出含 emoji 的内容。
> 执行这套流程的软件组件叫 **分析器 analyzer**。

**本章覆盖（This chapter covers，p255，原文六项列表）**：

1. Overview of text analysis
2. Anatomy of an **分析器**（analyzer 的内部构造）
3. Built-in analyzers（内置分析器）
4. Developing custom analyzers（自定义分析器）
5. Understanding tokenizers
6. Learning about character and token filters

> [!note] 为什么要学这一章？
> 1. 有时**搜索结果不符合预期，根因就在输入被索引的方式**；
> 2. 理解文本如何被 **tokenized / synonymized / stemmed / stored**，才能**排查搜索相关问题**；
> 3. 掌握分析器及其构件的机制后，才能**为各种语言自建分析器**。
>
> ⚠️ 原文笔误：p256 出现 "**Elastistcsearch**"（拼写错误）、"results would be what we were expecting"（疑缺 "not"），笔记照实标注、不擅自改写。

> [!tip] 内置分析器速记（p256）
> 开箱即用的分析器中最值得记住的：**standard（默认）**、**keyword**、**simple**、**stop**、**whitespace**、**pattern**、**language**，以及若干其他。
> 还有**语言专用分析器**：English、German、Spanish、French、Hindi 等。
> 分析过程虽高度可定制，但**开箱即用的分析器在大多数场景已够用**；不够用时再**混搭 tokenizer + character filter + token filter** 自建。

#### 7.1 Overview（p256）

**结构化 vs 非结构化数据的检索差别**：

| 数据类型 | 检索特点 | 举例 |
|---|---|---|
| **结构化数据** | **直截了当**：**匹配就返回，不匹配就不返回**，结果是**确定性的（definitive）** | 按 email 查客户信息、查某个日期区间内被取消的航班、查上季度销售额、查某医生某天被分配的病人列表 |
| **非结构化数据** | 不仅要判断**是否匹配**，还要判断**有多相关 / 匹配得多好** | 在书名里搜 "K8s" 应召回 *Kubernetes in Action*；搜 "chasing red october" 应召回 *The Hunt for Red October* |

> [!note] Analyzers during the search（p256，原书 NOTE 框）
> **文本在"索引时"和"查询时"都会被分析**。就像字段在索引时会被分析一样，**搜索查询也会走同样的流程**。
> **多数情况下搜索时用与索引时相同的分析器**，但**也可能需要在搜索时用不同的分析器** —— 见 **7.5 节**详解。

##### 7.1.1 Querying unstructured data（p257）

**非结构化数据 = 人类日常语言**：自由文本（电影简介、研究论文、邮件正文、博客文章等）。**精确匹配（exact matches）往往召回不到结果**。

**例子**：把爱因斯坦名言索引进搜索引擎 ——

```
"Imagination is more important than knowledge"
```

**Table 7.1（p257）：能查到的查询**

| Search keywords | Results | Notes |
|---|---|---|
| `imagination`, `knowledge` | **Yes** | **单个关键词是精确匹配**，返回正向结果 |
| `imagination knowledge`, `knowledge important` | **Yes** | **组合关键词也匹配文档**，返回结果 |

**Table 7.2（p257）：查不到的查询**

| Search keywords | Results | Notes |
|---|---|---|
| `imagine`, `passion`, `curious`, `importance`, `cognizance`, `wisdom`, `passionate wisdom`, `extra importance` | **No** | **同义词 / 别称不会产生正向结果**（"passion"、"cognizance" 是 "knowledge" 的同义词） |
| `impartant`, `knowlege`, `imaginaton` | **No** | **拼写错误会导致匹配很差或匹配不到** |
| `Imp`, `KNWL`, `IMGN` | **No** | **缩写不会返回任何正向结果** |

> [!question] 自测（p257）
> 用户会用**同义词、缩写、首字母缩略词、emoji、行话**等无数种组合来查询。什么样的搜索引擎才算赢？
> **答：能针对各种各样的检索条件都召回相关答案的引擎。**（这也是文本分析存在的意义。）

##### 7.1.2 Analyzers to the rescue（p258）

- 为了构建**智能且从不让人失望**的搜索引擎，在**数据索引阶段**就给引擎额外助力 —— 这就是**文本分析**，由名为 **analyzer** 的软件模块执行。
- **必须在索引阶段就帮搜索引擎准备好它正在消费的数据**，才能服务海量查询变体。

> [!warning] Only text fields are analyzed, the rest are not!（p258，原书 NOTE 框）
> **ES 只分析 text 字段**，然后才把它们存进各自的 **倒排索引**。**任何其他数据类型都不会经历文本分析。**
> 执行搜索查询时，ES **对查询中的 text 字段也遵循同样的分析原则**。

#### 7.2 Analyzer module（p258）

> [!abstract] analyzer 的两大职责
> 1. **Tokenization（分词）**
> 2. **Normalization（规范化）**
>
> ES 通过这两步让 text 字段**被彻底分析**并存入 inverted indexes，以支持高级查询匹配。

##### 7.2.1 Tokenization（p258）

- 定义：**把句子切分成独立单词**的过程，**遵循一定规则**（按 whitespace、字母、pattern 或其他条件作为分隔符）。
- 执行者：**tokenizer** —— 唯一职责就是**按规则把句子剁成叫 tokens 的独立单词**。
- **whitespace tokenizer** 最常用：**按空格切分**，**去掉标点和其他非字符**。
- 也可以按**非字母、冒号或自定义分隔符**切分。

| 原始输入 | tokenization 结果 |
|---|---|
| `The movie was sick!!! Hilarious :) :)` | `The`、`movie`、`was`、`sick`、`Hilarious`、…（**注意此时还没有被小写化**） |
| `pickled-peppers` | `pickled`、`peppers` |
| `K8s` | `K`、`s` |

> [!note] tokenization 的局限
> 分词只帮你**搜单词（单个或组合）**，**无法解决同义词、复数等查询** —— 这些交给 **normalization** 救场。

##### 7.2.2 Normalization（p258-259）

**定义**：对 tokens（单词）进行**按摩、转换、修改、富化**，形式包括 **stemming、synonyms、stop words** 等。

| 手段 | 说明 | 例子 |
|---|---|---|
| **Stemming（词干提取）** | 把单词**还原（stemmed）成词根** | `authors` / `authoring` / `authored` → 词根 **`author`** |
| **Synonyms（同义词）** | 在**写入 **倒排索引** 之前**找到合适的同义词并加入 | `author` 的同义词：`wordsmith`、`novelist`、`writer` |
| **Stop words（停用词）** | 每篇文档里大量存在、但对找相关文档**没有意义**的词 | `a`、`an`、`and`、`is`、`but`、`the` |

> [!tip] 一句话串起来
> **tokenization + normalization 都由 analyzer module 完成**，而 analyzer 是通过**组合 filters 和一个 tokenizer** 来做到这一点的。

##### 7.2.3 Anatomy of an analyzer（p259）

> [!info] 建议复习原书图表：第 259 页 - 图 7-1「Anatomy of an analyzer module」
> 核心结论：**所有 text 字段都走同一条管道（pipe）** —— 原始文本先由 **character filters 清洗**，再交给 **tokenizer 切成 tokens**，tokens 再经过 **token filters 修改/富化/增强**，最后**落地到对应的 倒排索引**。
> **搜索查询也以完全相同的方式被分析。**

> [!info] 建议复习原书图表：第 260 页 - 图 7-2「An example of text analysis in action」
> 核心结论：一个具体文本经过 char filter → tokenizer → token filter 的**逐阶段产物变化**（建议对照此图记忆三段管道的输入输出）。

**分析器的三个低层构件（building blocks）**：

| 构件 | 作用 | 数量约束 | 备注 |
|---|---|---|---|
| **Character filters（字符过滤器）** | **作用在字符级别**，文本中**每个字符**都要过一遍；**移除不需要的字符** | **0 个或多个（可选）** | 可**剥离 HTML 标签**（`<h1>`、`<href>`、`<src>`）；可**替换文本**（希腊字母 → 对应英文单词）；可**按 regex 匹配并替换**（如按邮箱正则提取组织域名）。<br>ES 开箱提供 **3 个**：**`html_strip`**、**`mapping`**、**`pattern_replace`**。 |
| **Tokenizers（分词器）** | **按分隔符**（whitespace、标点或某种词边界）**把句子切成单词** | **有且只能有 1 个** | 之后 tokens 交给 token filters 做进一步规范化。<br>**默认使用 standard analyzer，它按语法和标点切词**。 |
| **Token filters（词元过滤器）** | 对 tokenizer 产出的 tokens **做进一步处理** | **0 个或多个（可选）** | 可**改大小写**、**造同义词**、**取词根（stemming）**、**生成 n-grams 和 shingles** 等。<br>ES 提供了**很长的 token filter 清单**。 |

##### 7.2.4 Testing analyzers（p261）

> [!tip] `_analyze` 端点
> ES 专门暴露 **`_analyze`** 端点用于**测试**文本分析过程 —— **在把分析器放进生产之前，先用它验证**。
> 用途：理解引擎**如何处理并索引文本**，以及**为什么某次搜索没有产生期望结果**。

**Listing 7.1（p261，原样保留）：用 `_analyze` 端点测试分析器**

```json
GET _analyze
{
  "text": "James Bond 007"
}
```

**输出（图 7.3，p262）**：文本被切成 **3 个 token**：`"james"`、`"bond"`、`"007"`，**全部小写**。

- 因为**没有指定分析器**，默认使用 **standard analyzer**。
- 每个 token 还带 **`type`**：字符串是 **`ALPHANUM`**、数字 token 是 **`NUM`** 等。
- **token 的 position（位置）也被保存**。

> [!info] 建议复习原书图表：第 262 页 - 图 7-3「The tokens produced by invoking _analyze endpoint」
> 核心结论：`_analyze` 的输出不仅给出 token 文本，还给出 **`start_offset` / `end_offset` / `type` / `position`** —— 这四项是排查"短语搜不到"的关键线索。

**EXPLICIT ANALYZER TESTS（显式指定分析器测试，p262）**

**Listing 7.2（p262，原样保留）：显式启用 simple 分析器**

```json
GET _analyze
{
  "text": "James Bond 007",
  "analyzer": "simple"
}
```

| 分析器 | 行为 | 上例输出 |
|---|---|---|
| **standard**（默认） | 按语法/标点/空格切词 | `"james"`、`"bond"`、`"007"`（3 个） |
| **simple** | **遇到非字母字符就截断（truncate）** | `"james"`、`"bond"`（**只有 2 个，`007` 被截掉**） |
| **english** | 在切词基础上**做 stemming** | `"jame"`、`"bond"`、`"007"`（**`james` 被词干化为 `jame`**） |

**CONFIGURING ANALYZERS ON THE FLY（临时拼装分析器测试，p263）**

> [!tip] 不必真的"新建"分析器
> 用 `_analyze` API 可以**把若干 filter 和一个 tokenizer 临时凑在一起**（就像在飞行中创建一个自定义分析器），**只是测试用，并没有真正把分析器建到索引上**。

**Listing 7.3（p263，原样保留）：用 `_analyze` 端点临时创建自定义分析器**

```json
GET _analyze
{
  "tokenizer": "path_hierarchy",
  "filter": ["uppercase"],
  "text": "/Volumes/FILES/Dev"
}
```

**输出 3 个 token**：`"/VOLUMES"`、`"/VOLUMES/FILES"`、`"/VOLUMES/FILES/DEV"`

> [!note] `path_hierarchy` tokenizer
> **按路径分隔符切分文本**，所以输出 3 个 token，正好对应**三层目录层级**。

> [!note] The `_analyze` endpoint（p263，原书 NOTE 框）
> 这个端点在**理解文本被如何处理和索引**、以及**某查询为何没产出期望结果**两方面帮助极大。
> **在把代码推进生产之前，先用它拿期望的分析器测一遍文本。**
>
> ⚠️ 原书笔误：p261 Listing 7.3 的标题写的是 "using the **_analyzer** endpoint"（应为 `_analyze`）。

#### 7.3 Built-in analyzers（p263）

ES 提供**半打以上（over half a dozen）**开箱即用的分析器；若不够用，可以**用所需构件实例化一个新的分析器模块**来自建。

**Table 7.3（p264）：内置分析器一览**

| Analyzer | Description |
|---|---|
| **Standard analyzer** | **默认分析器**，基于**语法、标点、空格**切分输入文本；**输出 token 小写化**。 |
| **Simple analyzer** | 用 **simple tokenizer** 在**任何非字母**处切分（空格、连字符、数字等）；**输出 token 也小写化**。 |
| **Stop analyzer** | **simple analyzer + 默认启用英文停用词**。 |
| **Whitespace analyzer** | **按空格分隔符**切分输入文本。 |
| **Keyword analyzer** | **不改变输入文本**，字段值**原样（as is）存储**。 |
| **Language analyzer** | 面向**人类语言**；ES 提供**数十种**：English、Spanish、French、Russian、Hindi 等。 |
| **Pattern analyzer** | **基于正则表达式（regex）切分 token**；**默认所有非单词字符**都用来把句子切成 tokens。 |
| **Fingerprint analyzer** | **排序 + 去重**，把 tokens 拼成**单个连接起来的 token**。 |

> [!note] 原书提示（p264 NOTE 框）
> ES 既提供了一批内置分析器，又允许通过 **filters 与 tokenizers 混搭**创造出**大量**分析器。**逐一讲完太啰嗦也不现实**，本章会给出尽可能多的例子；**具体构件与集成方式请参考官方文档**。

##### 7.3.1 Standard analyzer（p265）

**职责**：基于 **whitespaces、punctuation、grammar** 切分句子。

**例子：索引一段"咖啡 + 爆米花"的奇怪组合（p265，原样保留）**

```json
POST weird_combos/_doc
{
  "text": "Hot cup of ☕ and a 🍿🍿is a Weird Combo :(!!"
}
```

**切词结果（精简形式）**：

```
["hot", "cup", "of", "☕", "and","""🍿🍿""", "is", "a", "weird", "combo"]
```

> [!info] 建议复习原书图表：第 266 页 - 图 7-4「The standard (default) analyzer in action」
> 核心结论：**末尾的笑脸 `:(` 和感叹号 `!!` 被 standard tokenizer 去掉了**，但 **emoji（☕、🍿🍿）被当作文本信息原样保留**。

**用 `_analyze` 先验证再索引（p266，原样保留；未指定 analyzer → 默认 standard）**：

```json
GET _analyze
{
  "text": "Hot cup of ☕ and a 🍿🍿is a Weird Combo :(!!"
}
```

**输出（p267，除第一个 token 外其余已精简，原样保留）**：

```json
{
  "tokens" : [
    {
      "token" : "hot", #A
      "start_offset" : 0,
      "end_offset" : 3,
      "type" : "<ALPHANUM>",
      "position" : 0
    },
    { "token" : "cup", ... },
    { "token" : "of", ... }, #B
    { "token" : "☕", ... }, #C
    { "token" : "and", ... },
    { "token" : "a", ... },
    { "token" : """🍿🍿""", ... },
    { "token" : "is", ... },
    { "token" : "a", ... },
    { "token" : "weird", ... },
    { "token" : "combo", ... }#D
  ]
}
```

| 注释 | 含义 |
|---|---|
| **#A** | **lowercase token filter 把单词小写化** |
| **#B** | **停用词没有被移除** —— 因为 **stop filter 默认禁用** |
| **#C** | **咖啡杯（☕）和爆米花（🍿🍿）被原样索引** |
| **#D** | **笑脸和感叹号被 standard tokenizer 移除** |

> [!info] 建议复习原书图表：第 268 页 - 图 7-5「The output tokens from a standard analyzer」
> 核心结论：DevTools 里的精简输出显示 —— **"coffee" 和 "popcorn" 的 token 原样存储**，而 `:(`、`!!` 这类**非字母字符被移除**。

> [!note] Components of a built-in analyzer（p267，原书 NOTE 框）
> 每个内置分析器都**预定义了一组构件**（character filters / tokenizers / token filters）。
> 例：**fingerprint 分析器 = standard tokenizer + 一组 token filters（fingerprint、lowercase、asciifolding、stop），但没有任何 character filter**。
> **想靠记忆背下每个分析器的内部构造并不现实** —— 需要抠细节时请**查官方文档中该分析器的定义**。

**TESTING THE STANDARD ANALYZER（p268）**

**Listing 7.4（p268，原样保留）：显式调用测试 standard 分析器**

```json
GET _analyze
{
  "analyzer": "standard",
  "text": "Hot cup of ☕ and a 🍿🍿is a Weird Combo :(!!"
}
```

> `#A Specifying the analyzer (though specifying standard is not needed as it is the default analyzer)`
> 想测别的分析器就把值换掉，例如 `"analyzer": "whitespace"`。

> [!info] 建议复习原书图表：第 269 页 - 图 7-6「Anatomy of a standard analyzer」
> 核心结论：**standard analyzer = 1 个 standard tokenizer + 2 个 token filters（lowercase、stop）**，**没有 character filter**。
> 再次提醒通式：**analyzer = 0+ 个 character filter + 恰好 1 个 tokenizer + 0+ 个 token filter**。

> [!warning] 反直觉点（p269）
> standard analyzer **虽然捆绑了 stop words token filter，但它是默认禁用的**。可以通过**配置其属性把它打开**。

**CONFIGURING THE STANDARD ANALYZER（p269）**

可配置参数：**stop words filter、stop words path、maximum token length**。配置途径是**索引的 settings 组件**（建索引时配置）：

```json
PUT <my_index>
{
  "settings": {
    "analysis": { #A
      "analyzer": { #B
        ...
      }
    }
  }
}
```

`#A The analysis object sets the analyzer.` / `#B The analyzer that this index is associated with`

**STOP WORDS CONFIGURATION（p269）**

**Listing 7.5（p270，原样保留）：创建启用了停用词过滤器的 standard 分析器索引**

```json
PUT my_index_with_stopwords
{
  "settings": {
    "analysis": {
      "analyzer": {#A
        "standard_with_stopwords":{ #B
          "type":"standard", #C
          "stopwords":"_english_" #D
        }
      }
    }
  }
}
```

| 注释 | 含义 |
|---|---|
| #A | Sets the analyzer for the index（为索引设置分析器） |
| #B | Names the analyzer（给分析器命名） |
| #C | The standard analyzer type（类型为 standard） |
| #D | **Enables the English stop words filter**（启用英文停用词过滤器） |

**Listing 7.6（p270，原样保留）：用带停用词的 standard 分析器分析文本**

```json
POST my_index_with_stopwords/_analyze #A
{
  "text": ["Hot cup of ☕ and a 🍿🍿is a Weird Combo :(!!"],
  "analyzer": "standard_with_stopwords" #B
}
```

`#A Invokes the _analyze API on the index` / `#B The analyzer we had created in listing 7.5`

**输出**：常见英文停用词 **`of`、`a`、`is` 被移除** ——

```
["hot", "cup", "☕" "🍿🍿","weird", "combo"]
```

**Listing 7.7（p271，原样保留）：启用印地文（Hindi）停用词的 standard 分析器**

```json
PUT my_index_with_stopwords_hindi
{
  "settings": {
    "analysis": {
      "analyzer": {
        "standard_with_stopwords_hindi":{
          "type":"standard",
          "stopwords":"_hindi_"
        }
      }
    }
  }
}
```

```json
POST my_index_with_stopwords_hindi/_analyze
{
  "text": ["<印地文：你 在 做 什么？>"],
  "analyzer": "standard_with_stopwords_hindi"
}
```

> [!warning] ⚠️ 语料缺失说明（如实标注）
> 原书 p271 的印地文句子在**抽取语料中为乱码方框（部分辅音保留、元音缺失）**，笔记无法还原原文，故以占位描述代替。
> 原书说明：该句等价于英文 **"what are you doing?"**。

**输出（p271，原样保留结构）**：

```json
"tokens" : [{
  "token" : "<印地文：第二个词>",
  "start_offset" : 3,
  "end_offset" : 7,
  "type" : "<ALPHANUM>",
  "position" : 1
}]
```

> 只有**第二个词**被输出，因为**其余词都是停用词**（在印地语中很常见）。

**FILE-BASED STOPWORDS（基于文件的停用词，p271）**

- 若**内置停用词过滤器满足不了需求**，可以**通过显式文件提供停用词**。
- 例：不想让用户在应用里输入**脏话（swear words）** → 建一个**黑名单脏词文件**，把**文件路径作为参数**传给 standard analyzer。
- **文件必须位于 Elasticsearch home 的 `config` 文件夹（相对位置）下。**

**Listing 7.8（p272，原样保留）：用文件指定自定义停用词的索引**

```json
PUT index_with_swear_stopwords
{
  "settings": {
    "analysis": {
      "analyzer": {
        "swearwords_analyzer":{#A
          "type":"standard", #B
          "stopwords_path":"swearwords.txt" #C
        }
      }
    }
  }
}
```

| 注释 | 含义 |
|---|---|
| #A | 给分析器命名，便于**索引/测试时引用** |
| #B | 使用 standard 分析器 |
| #C | **文件必须存在于 config 文件夹（相对位置）** |

**Listing 7.9（p272，原样保留）：黑名单脏词文本文件（注意每个词占一行）**

```
file:swearwords.txt
damn
bugger
bloody hell
what the hell
sucks
```

**Listing 7.10（p272，原样保留）：让自定义脏词生效**

```json
POST index_with_swear_stopwords/_analyze
{
  "text": ["Damn, that sucks!"],
  "analyzer": "swearwords_analyzer"
}
```

> `Damn`（第一个词）和 `sucks`（最后一个词）**不会进入索引过程**，因为它们在黑名单里。

**CONFIGURING TOKEN LENGTH（配置 token 长度，p272）**

- 可配置 **maximum token length**：**token 会按要求的长度被切分**。
- 例：`max_token_length: 7`，输入 **13 个字符**的单词 → 被切成 **7 + 6**（**`Elasticsearch` → `Elastic`、`search`**）。

**Listing 7.11（p273，原样保留）：自定义 token 长度的分析器**

```json
PUT my_index_with_max_token_length
{
  "settings": {
    "analysis": {
      "analyzer": {
        "standard_max_token_length":{
          "type":"standard",
          "max_token_length":7
        }
      }
    }
  }
}
```

> [!warning] ⚠️ 原书编号笔误（如实标注）
> p272 正文说 "the **listing 7.10** creates an index with a standard analyzer"，但**该 listing 实际编号为 7.11**（7.10 已被"Putting the custom swear words to work"占用）。笔记按实际编号 7.11 记录。

##### 7.3.2 Simple analyzer（p273）

- **切分时机**：standard 在**空格或标点**处切；**simple 在遇到非字母（数字、空格、撇号、连字符）时切**。
- **实现**：使用 **lowercase tokenizer**，**不关联任何 character filter 或 token filter**。

> [!info] 建议复习原书图表：第 273 页 - 图 7-7「Anatomy of a simple analyzer」
> 核心结论：**simple analyzer 只有一个 lowercase tokenizer，零 character filter、零 token filter**。

**Listing 7.12（p274，原样保留）：用 simple 分析器分析文本**

```json
POST _analyze
{
  "text": ["Lukša's K8s in Action"],
  "analyzer": "simple"
}
```

**输出**：

```
["lukša","s","k","s","in","action"]
```

| 原文片段 | 切分触发 | 结果 |
|---|---|---|
| `Lukša's` | **撇号（apostrophe）** | `lukša`、`s` |
| `K8s` | **数字** | `k`、`s` |

> [!tip] 想给 simple 加 filter 怎么办？
> simple analyzer **本身几乎没什么可配置的**；要**加 character / token filter，最省事的做法是自建一个 custom analyzer**，用 **lowercase tokenizer + 所需 filters**（见 7.4 节）。

##### 7.3.3 Whitespace analyzer（p274）

> [!info] 建议复习原书图表：第 274 页 - 图 7-8「Anatomy of the whitespace analyzer」
> 核心结论：只有 **1 个 whitespace tokenizer**，**没有 character filter、没有 token filter**。

**Listing 7.13（p274-275，原样保留）：whitespace tokenizer 实战**

```json
POST _analyze
{
  "text":"Peter_Piper picked a peck of PICKLED-peppers!!",
  "analyzer": "whitespace"
}
```

**输出**：

```
["Peter_Piper", "picked", "a", "peck", "of", "PICKLED-peppers!!"]
```

| 观察点 | 结论 |
|---|---|
| 只在**空格**处切分 | **没有在连字符、下划线、标点处切分** |
| **大小写被保留（case is preserved）** | 单词和字符的**大写形式原样保留** |

> [!note] whitespace / simple analyzer 都**没有暴露可配置参数**。要改行为 → **自建 modified custom 版本**。

##### 7.3.4 Keyword analyzer（p275）

- **原样（as is）存储文本**，**不做任何修改与分词**。
- 不经过任何 filter 或 tokenizer 的进一步分析，**作为一个代表 keyword 类型的字符串存储**。

> [!info] 建议复习原书图表：第 275 页 - 图 7-9「Anatomy of the keyword analyzer」
> 核心结论：**keyword analyzer = 一个 noop（no-operation，空操作）tokenizer**，**零 character filter、零 token filter**。

**Listing 7.14（p276，原样保留）：keyword analyzer 用法**

```json
POST _analyze
{
  "text":"Elasticsearch in Action",
  "analyzer": "keyword"
}
```

**输出**：

```json
"tokens" : [{
  "token" : "Elasticsearch in Action",
  "start_offset" : 0,
  "end_offset" : 23,
  "type" : "word",
  "position" : 0
}]
```

> [!warning] 检索语义变化（p276）
> 只有 **1 个 token**，**没有小写化**。
> 用 keyword analyzer 处理后，**搜单个词匹配不到**这串文本 —— **必须提供精确匹配（exact match）**，即**与原句完全一致的词组**：`Elasticsearch in Action`。

##### 7.3.5 Fingerprint analyzer（p276）

**行为**：**去除重复词、去除扩展字符（extended characters）、按字母序排序**，最后**生成单个 token**。
**构成**：**standard tokenizer + 4 个 token filters**：**fingerprint、lowercase、stop words、ASCII folding**。

> [!info] 建议复习原书图表：第 276 页 - 图 7-10「Anatomy of the fingerprint analyzer」
> 核心结论： fingerprint 分析器的价值在于**把一段文本归一成"指纹"**，用于**去重 / 聚类 / 一致性比对**类场景。

**Listing 7.15（p277，原样保留）：用 fingerprint 分析器分析文本（南印度食物 dosa 的定义）**

```json
POST _analyze
{
  "text": "A dosa is a thin pancake or crepe originating from South India. It is made from a fermented batter consisting of lentils and rice.",
  "analyzer": "fingerprint"
}
```

**输出**：

```json
"tokens" : [{
  "token" : "a and batter consisting crepe dosa fermented from india is it lentils made of or originating pancake rice south thin",
  "start_offset" : 0,
  "end_offset" : 130,
  "type" : "fingerprint",
  "position" : 0
  }]
```

| 处理步骤 | 效果 |
|---|---|
| 小写化 | 全小写 |
| 排序 | 按字母序 |
| 去重 | `a`、`of`、`from` 等重复词被移除 |
| 拼接 | 变成**单个 token** |

##### 7.3.6 Pattern analyzer（p277）

- **用途**：**按某种 pattern（正则）切分和分析文本**。例：去掉电话号码前 n 位、**按每四位数字去掉卡号里的短横线**等。
- **默认 pattern analyzer**：按**非单词字符**切分句子，内部表示为 **`\W+`**。
- **构成**：**pattern tokenizer + lowercase filter + stop filter**。

> [!info] 建议复习原书图表：第 277 页 - 图 7-11「Anatomy of the pattern analyzer」
> 核心结论：**默认（standard）分析器只在非字母分隔符上工作**，其他 pattern 必须**显式配置**。

> [!note] Pattern 语法（p278）
> pattern 是**以字符串形式提供的正则表达式**，**使用 Java 正则表达式**语法。
> 参考：https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/regex/Pattern.html

**场景**：电商支付授权应用收到 `1234-5678-9000-0000` 这种 16 位卡号，**希望按短横线 `-` 切出 4 个 token**。

**Listing 7.16（p278，原样保留）：按短横线切分 token 的 pattern**

```json
PUT index_with_dash_pattern_analyzer #A
{
  "settings": {
    "analysis": {
      "analyzer": {
        "pattern_analyzer": { #B
          "type": "pattern", #C
          "pattern": "[-]", #D
          "lowercase": true #E
        }
      }
    }
  }
}
```

| 注释 | 含义 |
|---|---|
| #A | 创建带 analyzer settings 的索引 |
| #B | 在 settings 的 analysis 对象中定义分析器 |
| #C | 分析器类型为 `pattern` |
| #D | 表示短横线的 regex |
| #E | 附上 lowercase token filter |

**Listing 7.17（p278，原样保留）：测试 pattern 分析器**

```json
POST index_with_dash_pattern_analyzer/_analyze
{
  "text": "1234-5678-9000-0000",
  "analyzer": "pattern_analyzer"
}
```

**输出 4 个 token**（p279）：

```
["1234","5678","9000","0000"]
```

> [!tip] 原书建议
> 文本可以基于**极多的 pattern** 来切分，**多拿 regex 做实验**才能吃透 pattern analyzer。

##### 7.3.7 Language analyzers（p279）

- ES 提供**很长的语言分析器清单**，并且**可以配置停用词过滤器**以排除该语言中不必要的（常见）词。
- **完整清单（p279，原样保留）**：Arabic、Armenian、Basque、Bengali、Bulgarian、Catalan、Czech、Dutch、English、Finnish、French、Galician、German、Hindi、Hungarian、Indonesian、Irish、Italian、Latvian、Lithuanian、Norwegian、Portuguese、Romanian、Russian、Sorani、Spanish、Swedish、Turkish。

**Listing 7.18（p279，原样保留）：English / German / Hindi 三种语言分析器**

```json
POST _analyze
{
  "text": "She sells sea shells",
  "analyzer": "english"
}

# German Language Analyzer
POST _analyze
{
  "text": "Guten Morgen",
  "analyzer": "german"
}

# English Language Analyzer
POST _analyze
{
  "text": "<印地文：早上好 之类>",
  "analyzer": "hindi"
}
```

> [!warning] ⚠️ 原书两处瑕疵（如实标注）
> 1. 第三个代码块上方的注释写的是 "**# English Language Analyzer**"，但用的分析器是 **`hindi`** —— 应为 "# Hindi Language Analyzer"。
> 2. 该段印地文在**抽取语料中为乱码方框**，无法还原原文。

**覆盖内置停用词清单（p279）**

English analyzer 使用的 stop token filter 已把一批词归类为停用词，我们可以**按自己需要覆盖这个清单**。例：只想覆盖 `a`、`an`、`the`、`and`、`but`。

**Listing 7.19（p280，原样保留）：在 english 分析器上自定义停用词**

```json
PUT index_with_custom_english_analyzer #A
{
  "settings": {
    "analysis": {
      "analyzer": {
        "index_with_custom_english_analyzer":{ #B
          "type":"english", #C
          "stopwords":["a","an","is","and","for"] #D
        }
      }
    }
  }
}
```

`#A Creates an index with analyzer settings` / `#B Provides a custom name` / `#C The type of the analyzer here is english.` / `#D Provides our own set of stop words`

**Listing 7.20（p280，原样保留）：测试 english 分析器的自定义停用词**

```json
POST index_with_custom_english_analyzer/_analyze
{
  "text":"A dog is for a life",
  "analyzer":"index_with_custom_english_analyzer"
}
```

**输出**只有两个 token：**`dog`**、**`life`**；`a`、`is`、`for` 被移除。

**Stemming（词干提取，p280）**

> [!abstract] stemming 定义
> **把单词还原成词根形式**的机制。例：`author` 的任何形式（`authors`、`authoring`、`authored`）都被归约到 **`author`**。

**Listing 7.21（p280，原样保留）：把 author 的所有形式归约到 author**

```json
POST index_with_custom_english_analyzer/_analyze
{
  "text":"author authors authoring authored",
  "analyzer":"english"
}
```

**输出 4 个 token，全部是 `author`**（基于 whitespace tokenizer 切分）。

> [!warning] stemming 有时会"走过头"（p280-281）
> 如果再加 **`authorization`** 或 **`authority`**，**它们也会被词干化并索引成 `author`**！
> 后果：搜 `authority` / `authorization` 时**找不到贴切答案** —— 因为**这两个词根本没进 倒排索引**。

**解法：`stem_exclusion`**

**Listing 7.22（p281，原样保留）：创建带自定义 stem-exclusion 词的索引**

```json
PUT index_with_stem_exclusion_english_analyzer
{
  "settings": {
    "analysis": {
      "analyzer": {
        "stem_exclusion_english_analyzer":{
          "type":"english",
          "stem_exclusion":["authority","authorization"]
        }
      }
    }
  }
}
```

**Listing 7.23（p281，原样保留）：stem exclusion 实战**

```json
POST index_with_stem_exclusion_english_analyzer/_analyze
{
  "text": "No one can challenge my authority without my authorization",
  "analyzer": "stem_exclusion_english_analyzer"
}
```

**输出**：token 中包含 **`authority`** 和 **`authorization`** 两个词 —— 说明**它们都没有被词干化，完好无损**。

> [!warning] ⚠️ 原书编号笔误（如实标注）
> p281 正文写 "The code in the **listing 7.20** does this exactly"，但**实际应为 Listing 7.22**（创建 stem_exclusion 索引的那段）。笔记按实际编号 7.22 记录。

> [!tip] 为什么需要自定义分析器？（p281）
> 多数分析器在多数场景够用，但有时需要额外能力，例如**去掉 HTML 标签这类特殊字符**、**避免停用词**。
> 去 HTML 标签的活由 **`html_strip` character filter** 承担，**但并非所有分析器都自带它**。
> → 这时就**给对应分析器配上所需功能来自定义**（加 html_strip character filter、启用 stop token filter 等）。

#### 7.4 Custom analyzers（p282）

> [!abstract] 自定义分析器的做法
> **在新建索引时，于 `settings` 中定义 custom analyzer**，指定**所需的 filters 和一个 tokenizer**。
> **character filter 和 token filter 可以任意多个，但 tokenizer 只能有一个**（图 7.12）。

> [!info] 建议复习原书图表：第 282 页 - 图 7-12「Anatomy of a custom analyzer」
> 核心结论：自定义分析器 **`type` 设为 `custom`**，用 **`char_filter` 对象**（数组）表示 character filters，用 **`filter` 属性**（数组）表示 token filters。

> [!note] 原书吐槽（p282 NOTE 框）
> ES 官方**应该把 `filter` 命名为 `token_filter`** 才对，因为 **`char_filter` 才表示 character filter**；
> 而且既然它们**都期待一个字符串数组**，用**复数 `char_filters` / `token_filters`** 更合理。（作者观点，笔记照录。）

**例子（p282）**：一个自定义分析器由以下构成

- 一个 **character filter（`html_strip`）** —— 从输入字段剥离 HTML 字符；
- 一个 **standard tokenizer** —— 按空格和标点切分；
- 一个 **token filter（`uppercase`）** —— 把单词转成大写。

**Listing 7.24（p283，原样保留）：用 filters + tokenizer 创建自定义分析器**

```json
PUT index_with_custom_analyzer
{
  "settings": {
    "analysis": {
      "analyzer": {
        "custom_analyzer":{#A
          "type":"custom", #B
          "char_filter":["html_strip"],#C
          "tokenizer":"standard",#D
          "filter":["uppercase"]#E
        }
      }
    }
  }
}
```

| 注释 | 含义 |
|---|---|
| #A | 指定自定义分析器 |
| #B | **type 必须是 `custom`**，让 ES 知道这是自定义分析器 |
| #C | character filters 数组 |
| #D | 声明**单一 tokenizer**（此处为 standard） |
| #E | 把 incoming tokens 转成大写的 token filter |

**测试（p283，原样保留）**：

```json
POST index_with_custom_analyzer/_analyze
{
  "text": "<H1>HELLO, WoRLD</H1>",
  "analyzer": "custom_analyzer"
}
```

**输出两个 token**：`["HELLO", "WORLD"]`

| 阶段 | 发生了什么 |
|---|---|
| 1. `html_strip` | **去掉了 H1 标签** |
| 2. standard tokenizer | **按空格把字段切成两个 token** |
| 3. `uppercase` filter | **token 被转成大写** |

> [!warning] ⚠️ 原书编号笔误（如实标注）
> p282-283 正文说 "Listing **7.22** demonstrates the script for developing a custom analyzer"，但**该 listing 实际编号为 7.24**（7.22 已被 stem_exclusion 占用）。笔记按实际编号 7.24 记录。

##### 7.4.1 Advanced customization（p283）

**需求**：组件默认配置不够用时，需要**用非默认配置的组件来构建分析器**。
例：用 **mapping character filter** 把 `&` 映射成 `and`、把 `<` / `>` 映射成 `less than` / `greater than` 等。

**例子：解析希腊字母的自定义分析器**

**Listing 7.25（p284，原样保留）：解析文本提取希腊字母的自定义分析器**

```json
PUT index_with_parse_greek_letters_custom_analyzer
{
  "settings": {
    "analysis": {
      "analyzer": {
        "greek_letter_custom_analyzer":{ #A
          "type":"custom",
          "char_filter":["greek_symbol_mapper"], #B
          "tokenizer":"standard", #C
          "filter":["lowercase", "greek_keep_words"] #D
        }
      },
      "char_filter": { #E
        "greek_symbol_mapper":{
          "type":"mapping",
          "mappings":[ #F
            "α => alpha",
            "β => Beta",
            "γ => Gamma"
          ]
        }
      },
      "filter": {
        "greek_keep_words":{ #G
          "type":"keep",
          "keep_words":["alpha", "beta", "gamma"] #H
        }
      }
    }
  }
}
```

| 注释 | 含义 |
|---|---|
| #A | 创建一个希腊字母解析器式的自定义分析器 |
| #B | 分析器由自定义 char_filter 构成（见 #E） |
| #C | 一个**再普通不过的 standard tokenizer** |
| #D | 提供两个 token filters；`greek_keep_words` 在 #G 定义 |
| #E | 定义希腊字母并**映射到英文单词** |
| #F | 真正的 mappings：一组 **symbol → value** |
| #G | 我们**不想索引所有字段值，只保留匹配 keep words 的词** |
| #H | keep words；**其他词全部丢弃** |

> [!tip] 两段式写法（p284）
> **第一部分**定义自定义分析器本体（列出 filters + tokenizer），可以把它想象成**分析器定义的入口点**。
> **第二部分**再**逐一定义前面声明过的那些 filter**（`char_filter` 段定义 `greek_symbol_mapper`，`filter` 段定义 `keep_words`）。
> **`keep_words` filter 会把不在 keep 列表里的词全部移除。**

**Listing 7.26（p285，原样保留）：从普通文本中解析希腊字母**

```json
POST index_with_parse_greek_letters_custom_analyzer/_analyze
{
  "text": "α and β are roots of a quadratic equation. γ isn't",
  "analyzer": "greek_letter_custom_analyzer"
}
```

**输出**：`"alpha"`,`"beta"`,`"gamma"`

> `roots`、`quadratic equation` 等其余词**都被移除了**。

#### 7.5 Specifying analyzers（p285）

> [!abstract] 分析器可以在三个层级指定
> | 层级 | 作用 |
> |---|---|
> | **Index level（索引级）** | 提供**索引范围的默认 catch-all 分析器**，作用于**所有 text 字段** |
> | **Field level（字段级）** | 需要进一步定制时，**在某个字段上启用不同的分析器** |
> | **Query level（查询级）** | **检索时可以指定一个与索引时不同的分析器** |

##### 7.5.1 Analyzers for indexing（p285）

**需求来源**：不同字段需要不同分析器 —— 例如 **`name` 字段用 simple analyzer**，而**信用卡号字段用 pattern analyzer**。
ES 允许**在单个字段上设置不同分析器**；同时也允许**给每个索引设置一个默认分析器**，这样**在 **映射** mapping 过程中没有显式关联分析器的字段就会继承索引级分析器**。

**FIELD LEVEL ANALYZER（字段级分析器，p285）**

在创建索引的 **mapping definition** 时就可以为字段指定所需分析器 —— 见 **Listing 7.27**（原文在本段末被截断，详见下一轮续写的 7.5.1 字段级示例）。

**Listing 7.27（p286，原样保留）：建索引时在字段级设置分析器**

```json
PUT authors_with_field_level_analyzers
{
  "mappings": {
    "properties": {
      "name":{
        "type": "text" #A Standard analyzer is being used here
      },
      "about":{
        "type": "text",
        "analyzer": "english" #B Set explicitly with an english analyzer
      },
      "description":{
        "type": "text",
        "fields": {
          "my":{
            "type": "text",
            "analyzer": "fingerprint" #C Fingerprint analyzer on a multi-field
          }
        }
      }
    }
  }
}
```

| 注释 | 含义 |
|---|---|
| #A | `name` 字段**隐式继承 standard 分析器** |
| #B | `about` 字段**显式设置 english 分析器** |
| #C | `description.my`（**multi-field**）上挂 **fingerprint 分析器** |

> [!tip] multi-field 也能单独指定分析器
> `description.my` 是 `description` 的**多字段（multi-field）**，可以**拥有与主字段完全不同的分析器** —— 这是"同一份数据多种检索语义"的常用手法（参见 **映射**）。

**INDEX LEVEL ANALYZER（索引级分析器，p286）**

**Listing 7.28（p286，原样保留）：创建带默认分析器的索引**

```json
PUT authors_with_default_analyzer
{
  "settings": {
    "analysis": {
      "analyzer": {
        "default":{ #A Setting this property sets index’s default analyzer
          "type":"keyword"
        }
      }
    }
  }
}
```

> `#A` 设置 **`default`** 这个属性，就能设定索引的默认分析器。
> 这段代码的实际效果是：**把默认的 standard 分析器替换成 keyword 分析器。**

**Listing 7.29（p287，原样保留）：测试默认分析器**

```json
PUT authors_with_default_analyzer/_analyze
{
  "name":"John Doe"
}
```

- 输出**单个 token `"John Doe"`**，**没有小写化、没有切词** —— 说明它已被我们的 **keyword 分析器**处理。
- 换成 standard 分析器再跑一遍，就能看出差别。

> [!warning] ⚠️ 原书两处笔误（如实标注）
> 1. Listing 7.29 用的是 **`PUT`** 动词调 `_analyze`，标准写法应为 **`POST`**（或 `GET`）。
> 2. 请求体写的是 `"name":"John Doe"`，而 `_analyze` 期望的字段名是 **`text`**；结合上下文（输出为 `John Doe` 单个 token）应为 `text`。
> 笔记**原样保留原书代码**，仅作标注。

> [!note] 索引级 / 字段级分析器**作用于索引过程**。检索过程可以用**不同的分析器** —— 见下一节。

##### 7.5.2 Analyzers for searching（p287）

> [!abstract] 三种指定检索期分析器的方式
> 1. **查询里显式指定** `analyzer`；
> 2. 字段上设置 **`search_analyzer`** 属性；
> 3. 索引级设置 **`default_search`**。
>
> ES 还规定了**多层级同时存在时的选取优先级**（见文末 ORDER OF PRECEDENCE）。

**ANALYZER IN A QUERY（在查询中指定，p287）**

**Listing 7.30（p287，原样保留）：在搜索查询中同时指定分析器**

```json
GET authors_index_for_search_analyzer/_search
{
  "query": {
    "match": { #A
      "author_name": {
        "query": "M Konda",
        "analyzer": "simple" #B
      }
    }
  }
}
```

`#A Query to search all the authors with the given criteria` / `#B The analyzer is specified explicitly, most likely different to the one that field was indexed with`

> [!note] 原书提示（p287）
> 这里**显式指定的分析器很可能与该字段索引时用的分析器不同**。
> 此时还没讲搜索部分，**看不懂这段代码也不用慌**（后续章节会讲）。

**SETTING THE ANALYZER AT A FIELD LEVEL（字段级指定检索分析器，p288）**

**Listing 7.31（p288，原样保留）：字段级设置 search analyzer**

```json
PUT authors_index_with_both_analyzers_field_level
{
  "mappings": {
    "properties": {
      "author_name":{
        "type": "text",
        "analyzer": "stop",
        "search_analyzer": "simple"
      }
    }
  }
}
```

> `author_name`：**索引时用 stop 分析器，检索时用 simple 分析器。**

> [!warning] ⚠️ 原书笔误：p288 正文把该属性写成 **`search_analzyer`**（拼写错误），正确为 **`search_analyzer`**（代码清单中是对的）。

**DEFAULT ANALYZER AT INDEX LEVEL（索引级默认检索分析器，p288）**

**Listing 7.32（p288，原样保留）：同时设置默认检索分析器与默认索引分析器**

```json
PUT authors_index_with_default_analyzer
{
  "settings": {
    "analysis": {
      "analyzer": {
        "default_search":{ #A
          "type":"simple"
        },
        "default":{ #B
          "type":"standard"
        }
      }
    }
  }
}
```

`#A Setting the default search analyzer per index by using the default_search property` / `#B The default analyser for the index`

**Listing 7.33（p289，原样保留）：建索引时就把索引/检索两个分析器都定好**

```json
PUT authors_index_with_both_analyzers_field_level
{
  "mappings": {
    "properties": {
      "author_name":{
        "type": "text",
        "analyzer": "standard",
        "search_analyzer": "simple"
      }
    }
  }
}
```

> `author_name`：**索引用 standard，检索用 simple。**
> （⚠️ 原书 Listing 7.31 与 7.33 用了**同一个索引名** `authors_index_with_both_analyzers_field_level`，但字段分析器配置不同 —— 属原稿重复命名。）

**ORDER OF PRECEDENCE（分析器选取优先级，p289）**

> [!note] 引擎按以下优先级从高到低挑选分析器
> 1. **查询级（query level）定义的分析器 —— 优先级最高**；
> 2. 在**定义索引 mappings 时，通过字段的 `search_analyzer` 属性**定义的分析器；
> 3. **索引级（index level）**定义的分析器；
> 4. 以上都没设置 → **ES 引擎退回到字段或索引上设的索引期分析器（indexing analyzer）**。

> [!tip] 一句话记忆
> **查询里写的 > 字段上的 `search_analyzer` > 索引级 `default_search` > 索引期分析器。**

#### 7.6 Character filters（p289）

> [!abstract] 为什么需要 character filter
> 用户搜索时的期望是：**不会带标点或特殊字符去搜**。
> | 用户实际会搜的 | 不会搜的 |
> |---|---|
> | `cant find my keys`（无标点） | `can’t find my keys !!!` |
> | `Where is my cheese?` | `<h1>Where is my cheese?</h1>`（带 HTML 标签） |
> | 普通词 | XML 标签 `<operation>callMe</operation>` |
> | `alpha` / `beta` | 符号 `α` / `β` |
>
> **检索条件不该被无用的字符污染** → 用 character filter **在入库前清洗 incoming 文本**。

- character filter **是可选的**；**一旦使用，它就是 analyzer 模块的第一个组件**。
- 一个 analyzer **可以由 0 个或多个 character filter 组成**。

**character filter 的两项具体职能（p290）**：

1. **从输入流中移除不需要的字符** —— 例：输入含 HTML 标记 `<h1>Where is my cheese?</h1>`，要求**把 `<h1>` 标签丢掉**。
2. **向现有流中添加或替换字符** —— 例：输入字段是一串 `0` 和 `1`，也许想把它们分别替换成 `false` 和 `true`；输入流里有 `β`，可映射成 `beta` 再索引。

> ES 提供 **3 个** character filter，下面逐一实战。

##### 7.6.1 Types of character filters（p290）

**三种 character filter**：**HTML strip（`html_strip`）**、**mapping**、**pattern replace（`pattern_replace`）**。

**HTML STRIP (HMTL_STRIP) FILTER（p290）**

- 作用：**剥离输入字段中不需要的 HTML 标签**。
- 例：`<h1>Where is my cheese?</h1>` → 经 html_strip 后 `<h1>` 被清除，留下 `Where is my cheese?`。
- **注意：这个 filter 不碰标点和单词大小写。**

**Listing 7.34（p290，原样保留）：html_strip character filter 实战**

```json
POST _analyze
{
  "text":"<h1>Where is my cheese?</h1>",
  "tokenizer": "standard",
  "char_filter": ["html_strip"]
}
```

> 该 character filter 把 `<h1>` 标签剥离，产出 `Where`、`is`、`my`、`Cheese` 等 token。

**保留某些标签：`escaped_tags`（p290）**

> [!question] 业务需求
> **剥离 `<h1>` 标签，但要保留预格式化标签 `<pre>`。**
> 例如输入：
> ```
> <h1>Where is my cheese?</h1>
> <pre>We are human beings that lookout for cheese constantly!</pre>
> ```

**解法**：给 html_strip 配置一个 **`escaped_tags` 数组**，列出**不需要被解析的标签**。

**Listing 7.35（p291，原样保留）：带额外 filter 配置的自定义分析器**

```json
PUT index_with_html_strip_filter
{
  "settings": {
    "analysis": {
      "analyzer": {
        "custom_html_strip_filter_analyzer":{
          "tokenizer":"keyword",
          "char_filter":["my_html_strip_filter"] #A
        }
      },
      "char_filter": {
        "my_html_strip_filter":{
          "type":"html_strip",
          "escaped_tags":["h1"] #B
        }
      }
    }
  }
}
```

`#A Declares a custom character filter` / `#B The escaped_tags attribute ignores parsing h1 tags present in the input field.`

**Listing 7.36（p291，原样保留）：测试该自定义分析器**

```json
POST index_with_html_strip_filter/_analyze
{
  "text": "<h1>Hello,</h1> <h2>World!</h2>",
  "analyzer": "custom_html_strip_filter_analyzer"
}
```

**输出**：`"<h1>Hello,</h1> World!"` —— **`<h1>` 原样保留，`<h2>` 被剥离**。

**MAPPING CHARACTER FILTER（p291）**

- 唯一职责：**匹配一个 key，并用 value 替换它**。
- 前面希腊字母 → 英文单词的例子就是它：`α` → `alpha`、`β` → `beta`。

**Listing 7.37（p292，原样保留）：mapping character filter 实战（UK → United Kingdom）**

```json
POST _analyze
{
  "text": "I am from UK",
  "char_filter": [
    {
      "type": "mapping",
      "mappings": [
        "UK => United Kingdom"
      ]
    }
  ]
}
```

**Listing 7.38（p292，原样保留）：给 keyword 分析器挂自定义 mapping character filter**

```json
PUT index_with_mapping_char_filter
{
  "settings": {
    "analysis": {
      "analyzer": {
        "my_social_abbreviations_analyzer": { #A
          "tokenizer": "keyword",
          "char_filter": [
            "my_social_abbreviations" #B
          ]
        }
      },
      "char_filter": {
        "my_social_abbreviations": { #C
          "type": "mapping",#D
          "mappings": [ #E
            "LOL => laughing out loud",
            "BRB => be right back",
            "OMG => oh my god"
          ]
        }
      }
    }
  }
}
```

| 注释 | 含义 |
|---|---|
| #A | 带 mapping character filter 的自定义分析器 |
| #B | 声明一个 character filter |
| #C | 用 mappings 展开前面定义的 character filter |
| #D | 指定 filter 名称（此处为 mapping filter） |
| #E | 在 mappings 对象中提供一组 **name-value 对** |

**Listing 7.39（p293，原样保留）：测试该自定义分析器**

```json
POST index_with_mapping_char_filter/_analyze
{
  "text": "LOL",
  "analyzer": "my_social_abbreviations_analyzer"
}
```

**输出**：`"token" : "laughing out loud"` —— `LOL` 被替换成了完整形式。

> [!warning] ⚠️ 原书笔误：p292 正文说 "shown in the **liting 7.32** below"，应为 **Listing 7.39**（且 "liting" 是拼写错误）。

**MAPPINGS VIA A FILE（从文件加载 mappings，p293）**

**Listing 7.40（p293，原样保留）：从外部文件加载 mappings**

```json
POST _analyze
{
  "text": "FBI and CIA are USA's security organizations",
  "char_filter": [
    {
      "type": "mapping",
      "mappings_path": "secret_organizations.txt"
    }
  ]
}
```

> 文件 **`secret_organizations.txt`** 必须存在于 **ES 的 config 目录**（`<INSTALL_DIR>/elasticsearch/config`），或**以绝对路径给出所在位置**。

**PATTERN REPLACE CHARACTER FILTER（p293）**

- 作用：**当字段匹配某个 regex 时，把字符替换成新字符**。

**Listing 7.41（p294，原样保留）：pattern replace character filter 示例**

```json
PUT index_with_pattern_replace_filter
{
  "settings": {
    "analysis": {
      "analyzer": {
        "my_pattern_replace_analyzer":{ #A
          "tokenizer":"keyword",
          "char_filter":["pattern_replace_filter"] #B
        }
      },
      "char_filter": {
        "pattern_replace_filter":{ #C
          "type":"pattern_replace", #D
          "pattern":"_", #E
          "replacement":"-" #F
        }
      }
    }
  }
}
```

| 注释 | 含义 |
|---|---|
| #A | 带 pattern_replace character filter 的自定义分析器 |
| #B | 声明 pattern_replace filter |
| #C | 用 options 展开前面定义的 pattern_replace filter |
| #D | filter 类型（`pattern_replace`） |
| #E | 要搜索并替换的 pattern |
| #F | 替换值 |

**测试（p294，原样保留）**：

```json
POST index_with_pattern_replace_filter/_analyze
{
  "text": "Apple_Boy_Cat",
  "analyzer": "my_pattern_replace_analyzer"
}
```

**输出**：`"Apple-Boy-Cat"` —— **所有下划线被替换成短横线**。

> [!warning] ⚠️ 原书编号重复：创建索引和测试两段 listing **都被标为 7.41**（p294）。笔记照录，实际应为 7.41 / 7.42 连续编号（后续 7.42 亦因此与本节冲突）。

> [!tip] 管道推进（p294）
> 句子被清洗掉无用字符之后，**还剩下"按分隔符 / pattern / 其他条件把句子切成独立 tokens"的活** —— 由 **tokenizer** 承担。

#### 7.7 Tokenizers（p294）

> [!abstract] tokenizer 职责
> **按一定条件创建 tokens**，把 incoming 输入字段**切分成 tokens（多半就是句子里的独立单词）**。
> ES 有 **十几个（over a dozen）** tokenizer，各按其定义切分字段。

> [!note] 原书说明（p295 NOTE 框）
> 在纸质书里把所有 tokenizer 都过一遍**既不现实也枯燥**（内容基本相似，只有微小差异）。作者**挑了几个重要且常用的**来讲清概念与机制。
> **大部分 tokenizer 的代码都在作者的 GitHub**：https://github.com/madhusudhankonda/elasticsearch-in-action

##### 7.7.1 Standard tokenizer（p295）

- **按词边界和标点切分单词**：既按 whitespace，也按**逗号、连字符、冒号、分号**等标点。

```json
POST _analyze
{
  "text": "Hello,cruel world!",
  "tokenizer": "standard"
}
```

**输出 3 个 token**：`Hello`、`cruel`、`world`（**逗号和空格都充当分隔符**）。

- **standard tokenizer 只有一个可定制属性：`max_token_length`**（**默认 255**）。
- 想改它 → **建一个带自定义 tokenizer 的自定义分析器**。

**Listing 7.42（p295，原样保留）：带自定义 tokenizer 的索引**

```json
PUT index_with_custom_standard_tokenizer
{
  "settings": {
    "analysis": {
      "analyzer": {
        "custom_token_length_analyzer": { #A
          "tokenizer": "custom_token_length_tokenizer"
        }
      },
      "tokenizer": {
        "custom_token_length_tokenizer": {
          "type": "standard",
          "max_token_length": 2 #B
        }
      }
    }
  }
}
```

`#A Creates a custom analyzer with a pointer to the custom tokenizer` / `#B The custom tokenizer with max_token_length set to 2 characters`

**Listing 7.43（p296，原样保留）：测试 tokenizer 的 token 长度**

```json
POST index_with_custom_standard_tokenizer/_analyze
{
  "text": "Bond",
  "analyzer": "custom_token_length_analyzer"
}
```

**输出两个 token**：`"Bo"`、`"nd"` —— 满足了 **2 个字符**的 token 长度要求。

> [!warning] ⚠️ 原书笔误：p295 正文把 `tokenzier` 拼错；p296 正文说 "the following listing **7.42** shows" 来指测试代码，实际测试清单是 **7.43**。

##### 7.7.2 N-gram and edge_ngram tokenizers（p296）

> [!abstract] 概念复习（p296）
> | 概念 | 定义 | 以 `coffee` 为例 |
> |---|---|---|
> | **n-grams** | 从一个给定单词按**给定大小**生成的**字母序列**，通过**滑动字母窗口**得到 | **bi-grams（2 字母）**：`co`、`of`、`ff`、`fe`、`ee`；<br>**tri-grams（3 字母）**：`cof`、`off`、`ffe`、`fee` |
> | **edge_ngrams** | 生成的词**字母锚定在单词开头（anchored at the beginning）** | `c`、`co`、`cof`、`coff`、`coffe`、`coffee` |
> | **shingles** | **词级别（token level）**的 n-grams（与字母级的 n-gram / edge_ngram 不同） | 见 7.8.2 |

> [!info] 建议复习原书图表：第 297 页 - 图 7-13「Pictorial representation of n-grams and edge_ngrams」
> 核心结论：**n-gram 是滑动窗口切出的字母片段；edge_ngram 是从首字母开始逐步加长的前缀片段** —— 后者是 **search-as-you-type / 自动补全**的主力。

**THE N-GRAM TOKENIZER（p296）**

- **用途**：**纠正拼写、拆分单词**。
- **默认**：输出 **min size = 1、max size = 2** 的 n-grams。

```json
POST _analyze
{
  "text": "Bond",
  "tokenizer": "ngram"
}
```

**输出**：`[B, Bo, o, on, n, nd, d]`（**每个 n-gram 由 1 或 2 个字母组成 —— 这是默认行为**）

**Listing 7.44（p298，原样保留）：n_gram tokenizer 配置**

```json
PUT index_with_ngram_tokenizer
{
  "settings": {
    "analysis": {
      "analyzer": {
        "ngram_analyzer":{
          "tokenizer":"ngram_tokenizer"
        }
      },
      "tokenizer": {
        "ngram_tokenizer":{
          "type":"ngram",
          "min_gram":2,
          "max_gram":3,
          "token_chars":[
            "letter"
          ]
        }
      }
    }
  }
}
```

**Listing 7.45（p298，原样保留）：测试 n_gram tokenizer**

```json
POST index_with_ngram_tokenizer/_analyze
{
  "text": "bond",
  "analyzer": "ngram_analyzer"
}
```

**输出**：`bo`、`bon`、`on`、`ond`、`nd`（**2 字符和 3 字符的 n-grams**）

**THE EDGE_NGRAM TOKENIZER（p298）**

**分析器中的 tokenizer 片段（p299，原样保留）**：

```json
"tokenizer": {
  "my_edge_ngram_tokenizer":{
    "type":"edge_ngram",
     "min_gram":2,
     "max_gram":6,
     "token_chars":["letter","digit"]
   }
}
```

```json
POST index_with_edge_ngram/_analyze
{
  "text": "bond",
  "analyzer": "edge_ngram_analyzer"
}
```

**输出 edge grams**：`b`、`bo`、`bon`、`bond`（**所有词都锚定在首字母上**）

> [!warning] ⚠️ 原书自相矛盾（如实标注）
> 配置里写的是 **`min_gram":2`**，但输出里**包含了 1 个字符的 `b`** —— 与 min_gram=2 矛盾。
> 同时输出**没有 5 字符形式**（`bond` 只有 4 个字母，故 max_gram=6 未触顶），这点与配置一致。笔记照录原书结果。

##### 7.7.3 Other tokenizers（p299）

> [!note] 原书说明
> 还有其他若干 tokenizer，**逐一罗列既重复又不现实**；作者把代码示例放在 GitHub（https://github.com/madhusudhankonda/elasticsearch-in-action），建议去那里过一遍其他 tokenizer 示例。

**Table 7.4（p300）：Out-of-the-box tokenizers**

| Tokenizer | Description |
|---|---|
| **Pattern** | **在 regex 匹配处把字段切成 tokens**；**默认 pattern 是遇到非单词字母就切分** |
| **URL and email** | `uax_url_email` tokenizer 解析字段并**保留 URL 和 email**；文本里的 URL 和 email **原样吐出，不做任何切分** |
| **Whitespace** | **遇到空格就把文本切成 tokens** |
| **Keyword** | **不碰 tokens，原样吐出文本** |
| **Lowercase** | **遇到非字母就切分文本，并把 tokens 小写化** |
| **Path hierarchy** | `path_hierarchy` tokenizer 把**层级文本**（如文件系统目录）**按路径分隔符切成 tokens** |

> [!warning] ⚠️ 原书笔误（如实标注）
> 1. p299 正文出现 "**TTable 7.4**"（多了一个 T）。
> 2. Table 7.4 中 Path hierarchy 的描述把类型名写成 **`path_hieararchy`**（拼写错误，正确为 `path_hierarchy`）。

> [!tip] 管道最后一环
> analyzer 的**最后一个组件是 token filter**，它的工作是**处理 tokenizer 吐出来的 tokens**。

#### 7.8 Token filters（p300）

> [!abstract] token filter 职责
> tokenizer 产出的 tokens 可能还需要**进一步富化或增强**：**小写化 / 大写化**、**提供同义词**、**生成词干**、**去掉撇号或标点**等。
> **ES 提供接近 50 个 token filter**，这里只挑几个讲，其余参考官方文档。

**Listing 7.46（p300，原样保留）：把 token filter 挂到 tokenizer 上测试**

```json
GET _analyze
{
  "tokenizer" : "standard",
  "filter" : ["uppercase","reverse"],
  "text" : "bond"
}
```

- `filter` **接受一个 token filter 数组**（本例给了 `uppercase` 和 `reverse`）。
- **输出 `DNOB`**（`bond` 先大写再反转）。

**Listing 7.47（p301，原样保留）：把 filters 挂到自定义分析器**

```json
PUT index_with_token_filters
{
  "settings": {
    "analysis": {
      "analyzer": {
        "token_filter_analyzer": {#A
          "tokenizer": "standard",
          "filter": [ "uppercase","reverse"]#B
        }
      }
    }
  }
}
```

`#A Defines a custom analyzer` / `#B Provides token filters as an array of filters`

##### 7.8.1 Stemmer filter（p301）

**Stemming**：**把单词还原成词根**的机制（例：`barking` 的词根是 `bark`）。ES 提供**开箱的 stemmer** 来做这件事。

**Listing 7.48（p301，原样保留）：用 stemmer 作为 token filter**

```json
POST _analyze
{
  "tokenizer": "standard",
  "filter": ["stemmer"],
  "text": "barking is my life"
}
```

**输出 tokens**：`bark`、`is`、`my`、`life`（**`barking` 被转换成 `bark`**）

##### 7.8.2 Shingle filter（p301）

> [!abstract] shingles 定义
> **在 token 级别（word level）生成的词 n-grams** —— 与**字母级**的 n-grams / edge_ngrams 不同。
> 例：`james bond` → 产出 `james`、`james bond`。

```json
POST _analyze
{
  "tokenizer": "standard",
  "filter": ["shingle"],
  "text": "java python go"
}
```

**输出**：`[java, java python, python, python go, go]`

> [!note] 默认行为：**同时输出 unigrams（单词）和 two-word n-grams（双词组合）**。

**Listing 7.49（p302，原样保留）：为 shingles 创建自定义分析器**

```json
PUT index_with_shingle
{
  "settings": {
    "analysis": {
      "analyzer": {
        "shingles_analyzer":{
          "tokenizer":"standard",
          "filter":["shingles_filter"] #A
        }
      },
      "filter": {
        "shingles_filter":{ #B
          "type":"shingle",
          "min_shingle_size":2,
          "max_shingle_size":3,
          "uutput_unigrams":false #C
        }
      }
    }
  }
}
```

`#A Creates a custom analyzer attached with a shingles filter` / `#B Provides the attributes of the shingle filter` / `#C Turns off the output of single words`

**Listing 7.50（p302，原样保留）：用 shingles 分析器跑文本**

```json
POST index_with_shingle/_analyze
{
  "text": "java python go",
  "analyzer": "shingles_analyzer"
}
```

**输出**：`[java python, java python go, python go]`

> 因为 filter 被配置成**只产出 2 词和 3 词 shingles**；**单词的 unigram（`java`、`python` 等）被关掉后不再出现在输出里。**

> [!warning] ⚠️ 原书笔误：属性名写成 **`uutput_unigrams`**，正确应为 **`output_unigrams`**（官方 DSL 名）。笔记原样保留并标注。

##### 7.8.3 Synonym filter（p303）

> [!abstract] synonyms 定义
> **赋予单词的替代含义（alternate meanings）**。
> 例：**football 与 soccer**（后者是美式叫法）**都应指向同一场足球比赛**。
> synonyms filter 帮我们**创建一组词，在检索时提供更丰富的用户体验**。

**用法**：ES 期望我们**通过在 analyzer 上配置 synonym token filter** 来提供**单词及其同义词的集合**；在**索引的 settings** 中创建。

**Listing 7.51（p303，原样保留）：创建带 synonym filter 的索引**

```json
PUT index_with_synonyms
{
  "settings": {
    "analysis": {
      "filter": {
        "synonyms_filter":{
          "type":"synonym",
          "synonyms":[ "soccer => football"]
        }
      }
    }
  }
}
```

**测试（p303，原样保留）**：

```json
POST index_with_synonyms/_analyze
{
  "text": "What's soccer?",
  "tokenizer": "standard",
  "filter": ["synonyms_filter"]
}
```

**输出 2 个 token**：`What’s`、`football`（**`soccer` 被替换成了 `football`**）

**SYNONYMS FROM A FILE（从文件加载同义词，p303）**

**Listing 7.52（p304，原样保留）：从文件加载 synonyms**

```json
PUT index_with_synonyms_from_file_analyzer
{
  "settings": {
    "analysis": {
      "analyzer": {
        "synonyms_analyzer":{
          "type":"standard",
          "filter":["synonyms_from_file_filter"]
        }
      }
      ,"filter": {
        "synonyms_from_file_filter":{
          "type":"synonym",
          "synonyms_path":"synonyms.txt" #A Relative path of the synonyms file
        }
      }
    }
  }
}
```

> `#A` synonyms 文件的**相对路径**。
> 可以用**相对路径或绝对路径**；**相对路径指向 ES 安装目录下的 config 目录**。

#### 7.9 小结（p304-305）

- **ES 通过文本分析过程来分析 text 字段。文本分析由内置或自定义 **分析器**执行。非 text 字段不会被分析。**
- **文本分析由两个阶段组成：tokenization 和 normalization。**
  - **tokenization**：把输入字段**切分成独立的单词或 tokens**；
  - **normalization**：**增强单词**（例如**同义化、词干化，或移除**）。
- **ES 用一个叫 analyzer 的软件模块来做文本分析。analyzer 无非就是一个由 character filters、token filters 和 tokenizers 打包而成的包。**
- **如果索引和检索时没有显式指定分析器，ES 默认使用 standard 分析器。standard 分析器不含 character filter，含一个 standard tokenizer 和两个 token filters（lowercase 和 stop），其中 stop filter 默认是关闭的。**
- **每个分析器必须有且只有一个 tokenizer，但可以有 0 个或多个 character filter / token filter。**
- **character filter 负责从输入字段剥离无用字符。tokenizer 作用在经 character filter 处理过的字段上（也可以直接作用在原字段上，因为 character filter 是可选的）。token filter 则作用于 tokenizer 吐出的 tokens。**
- **ES 提供了一批开箱即用的分析器。我们也可以把现有 tokenizer 与 character / token filter 混搭，做出符合需求的自定义分析器。**

> [!note] 原书过渡语（p304）
> "That's it, it's a wrap! **这一课是下一章讨论搜索的基础。** 我们已经完成了深入学习搜索功能所需的全部旅程，现在直接进入下一章，学习**搜索的基础（fundamentals of searching）**。"

---

### 第 8 章 Introducing search（p306）

> [!abstract] 本章主线
> 前面几章一直在**给 ES 灌数据**；上一章讲了**text 字段如何被分析、非 text 字段不被分析**。
> 虽然已经尝过用几组查询搜数据，但**还没有真正探索搜索的机制和搜索的各种变体** —— **本章及之后几章专门讲搜索**。
> **搜索是 ES 的核心功能**：高效且有效地回答用户查询。数据一旦索引并可搜，用户就会提出各种问题。

**This chapter covers（p306，原文四项列表）**：

1. Fundamentals of search
2. Types of search methods
3. Introduction to Query DSL
4. Common search features

> [!note] 查询复杂度跨度（p306）
> 假设虚构的 **ElasticBooks 在线书店**网站搜索由 ES 驱动，客户端会发出**形形色色的查询**：
> - **简单查询**：按标题里的一个搜索词找一本书；
> - **复杂查询**：匹配**多个条件**的书 —— **特定版本 + 出版日期在某区间 + 精装 + 评分高于 4.5/5 + 价格低于某金额**等。
> - **UI 还会提供下拉框、滑块、复选框**等 widget 进一步过滤。

**本章路线（p306-307）**：

1. 先学**搜索机制**：**一个搜索请求如何被处理、响应如何被创建并回送给客户端**；
2. 再学**搜索基础**：**search API** 与**执行搜索查询的上下文（contexts）**；并**拆解一个 request 与 response** 的各个组成部分；
3. 然后详细讲**搜索的类型**：**URI request** 与 **Query DSL**，以及**为什么更推荐 Query DSL**；
4. 最后讲**横切性的搜索特性（crosscutting search features）**：**highlighting（高亮）、pagination（分页）、explanation（评分解释）、操作响应字段**等。

#### 8.1 Overview（p307）

> [!abstract] 两大类搜索
> | 类型 | 支撑查询 | 是否有 **相关性评分** | 语义 | 例子 |
> |---|---|---|---|---|
> | **Structured search（结构化搜索）** | **term-level search**（词项级查询） | **无相关性评分** | **精确匹配就取回文档，不关心"是否接近匹配 / 匹配得多好"** | 查某日期区间内的航班、查某次促销期间的最畅销书 |
> | **Unstructured search（非结构化搜索）** | **full text search**（全文检索） | **有评分** | **召回与查询密切相关（closely related）的结果**；**越相关得分越高、排得越靠前** | 在 text 字段上搜索 |

- ES **用 RESTful API** 与引擎通信执行查询。查询可以用 **Query DSL（domain specific language）** 或 **URL 标准的 query requests** 编写。
- 查询发出后，**集群中任意可用节点**接收请求并处理。**响应以 JSON 对象返回，其中含一个由各文档组成的数组作为结果。**
- **如果对 text 字段执行查询，每个结果都会带上相关性评分。评分为正数，分数越高相关性越高。结果按降序排序，最高分排在最上面。**

> [!warning] 并非每个结果都准确（p307）
> 就像在 Google 上搜索有时会得到不正确或不相关的结果一样，**ES 也不能保证返回 100% 相关的结果**。
> 原因是 ES 采用 **precision（精确率）与 recall（召回率）** 两种策略，它们会影响返回结果的相关性：
> - **precision** = **检索出的相关文档数 / 索引中可用文档总数**（的百分比）；
> - **recall** = **检索出的相关文档数 / 所有应当被检出的相关文档数**（的百分比）。
>
> ⚠️ 原书把 recall 写成 `_recall_`（斜体标记），并在 p307 说明 "**We will go over precision and recall in the next chapter**（下一章会讲）"。
> ⚠️ 原文笔误：p307 出现 "**Elastiseach**"（拼写错误）、"fall in that data **rate**"（疑应为 date range）。

> [!note] 本章定位（p307-308）
> 本章覆盖**搜索的基础与 fundamentals**，为**接下来几章处理 full-text 与 term-level 查询**打地基。
> 先讲 **search API、search types**，以及 **analyzed vs non-analyzed 查询**的概念；然后**走通 URI request 与 Query DSL 两种调用方式**（带例子）；
> 最后讲**与查询类型无关的通用搜索特性**（full-text / term-level / geospatial 皆适用）。

#### 8.2 How does search work?（p308）

> [!info] 建议复习原书图表：第 308 页 - 图 8-1「A typical search request and the mechanics of how a search works」
> 核心结论：**客户端请求 → 协调节点（coordinator）→ 各数据节点在各自分片上并行搜索 → 各节点回传 top 结果 → 协调节点归并 + 排序 → 回送客户端**。这是 **scatter-gather（分散-收集）** 模型。

**搜索机制逐步拆解（p308-309）**：

| 步骤 | 发生了什么 |
|---|---|
| 1 | 用户/客户端发出搜索请求，引擎把请求**转发给集群中某个可用节点** |
| 2 | **集群中每个节点默认都被赋予 coordinator（协调）角色**，因此**每个节点都有资格以 round-robin 方式接客户端请求** |
| 3 | 请求到达**协调节点**后，由它**判断相关文档所在的分片位于哪些节点上** |
| 4 | 协调节点**创建一个 replication group**，由集群中承载数据的各节点上的**一组 shards 和 replicas** 组成 |
| 5 | 协调节点**把查询请求 formulate 好发给其他节点**，要求它们执行搜索 |
| 6 | **各节点在自己的 shard 上执行搜索**，**抽取 top 结果集**，回送给 active coordinator |
| 7 | **active coordinator 归并数据并排序**，作为最终结果发给客户端 |

> [!note] 图 8-1 的具体设定（p308-309）
> **Node A 是协调节点**（只是出于演示目的被选中，**没有特殊原因**）。
> 索引由 **4 个分片**组成：**shard 1~4 分别位于 Node A~D**。

> [!tip] 两个"不一定"（p309）
> - **如果协调节点同时是 data node 角色**，它**也会挖自己的存储**取结果；
> - **并非每个收到请求的节点一定是 data node**；**也并非每个节点都必须是本次查询 replication group 的成员**。

#### 8.3 Search fundamentals（p308）

> ES 暴露一个 **search 端点**用于通信执行搜索查询。

##### 8.3.1 Search endpoint（p308-310）

- **用 GET / POST 调用该端点**，可以**随请求传 query parameters**，也可以**带请求体**。
  - 前者叫 **URI request 方法**；
  - 后者是 ES 的专用领域查询语言 **Query DSL**。
- **两者各有用途，但 Query DSL 更强大、特性更丰富。**

> [!abstract] Query DSL 要点
> - **通过 RESTful API + 请求体通信**，请求体由 **query** 以及**构成或补充该 query 的其他属性**组成；
> - 允许把**包在 JSON body 里的搜索条件**随请求 URL 一起发给服务端；**结果同样包在 JSON 对象里**；
> - **可以只给一条查询，也可以按需求组合多条查询**；
> - **Query DSL 也是向引擎发送 **聚合** 查询的机制**。

> [!note] 构造什么查询取决于搜什么类型的数据（结构化 vs 非结构化），见下一节。

**访问 search 端点有两种方式（p309）**：

| 方式 | 说明 | 示例（找 title 含 Godfather 的电影） |
|---|---|---|
| **URI request** | **把搜索查询作为参数附在端点后面** | `GET movies/_search?q=title:Godfather` —— 取回所有 title 匹配 Godfather 的电影（**确实是《教父》三部曲**） |
| **Query DSL** | ES 实现的**领域特定语言**，**条件以 JSON 对象放在 payload 里** | 见下方代码块 |

```json
GET movies/_search
{
  "query": {
    "match": {
      "title": "Godfather"
    }
  }
}
```

> [!tip] 跨多索引搜索
> 可以用**逗号分隔的索引名**：`GET <index1>,<index2>,<index3>/_search`，**还支持通配符**。

> [!note] Query DSL 是首选（p310 NOTE 框，原文照译）
> **Query DSL 相当于与 ES 对话时的瑞士军刀，是首选方案。** ES 围绕自己的引擎**大力发展了这门领域特定语言**。
> **我们想问 ES 的任何问题，都能用 Query DSL 取回答案。**
>
> 原书安慰语：**现在看不懂这些搜索查询及写法也不用担心**，本章稍后会过几个例子，**后面几章会详细展开**。

##### 8.3.2 Query vs filter context（p310）

> [!abstract] 执行上下文（execution context）
> **ES 内部运行搜索时使用一个执行上下文**，它**要么是 filter context，要么是 query context**。
> **发给 ES 的所有查询都在其中之一中执行。**
> **我们无法直接要求 ES 应用某种上下文 —— 是我们的查询本身让 ES 决定应用哪种上下文。**

**QUERY CONTEXT（p311）**

**Listing 8.1（p311，原样保留）：match 查询 —— 默认就是 query context，hits 带评分**

```json
GET movies/_search
{
  "query": {
    "match": {
      "title": "Godfather"
    }
  }
}
```

**响应（p311，原样保留真实数值）**：

```json
"hits" : [{
 ...
 "_score" : 2.879596
 "_source" : {
   "title" : "The Godfather"
   ...
 }
},
{
   ...
   "_score" : 2.261362
   "_source" : {
     "title" : "The Godfather: Part II"
     ...
   }
 }]
```

| 命中 | `_score` | 为什么分低一点 |
|---|---|---|
| `The Godfather` | **2.879596** | 标题只有 **2 个词**（`the`、`godfather`） |
| `The Godfather: Part II` | **2.261362** | 标题有 **4 个词**（`the`、`godfather`、`part`、`III`） |

> [!tip] 为什么短标题得分更高？
> **相关性算法在两个词的标题里找到 Godfather，排名高于在四个词的标题里找到它** —— 这正是 **field-length norm**（字段长度归一）在起作用，参见 **相关性评分** / **BM25**。

> [!note] 原书 NOTE 框（p311）
> **输出带评分说明该查询是在 query context 中执行的** —— 因为查询**不仅要判断是否匹配文档，还要判断文档匹配得多好**。
> **对全文（full-text）字段的查询运行在 query context 中**，因为它们**期望每个匹配文档都有关联的评分**。

**FILTER CONTEXT（p312）**

**Listing 8.2（p312，原样保留）：bool + filter —— 不返回评分**

```json
GET movies/_search
{
  "query": {
    "bool": {
      "filter": [{
          "match": {
            "title": "Godfather"
          }
        }
      ]
    }
  }
}
```

- 结果**没有评分（`score` 为 `0.0`）**，因为 **ES 从我们的查询里得到线索：必须在 filter context 中运行**。
- 也就是说：**如果我们不关心给文档打分，就把查询包在 filter 子句里**，让 ES 在 filter context 中跑。

> [!abstract] filter context 的两大好处
> 1. **不需要为返回结果计算分数 → ES 可以省下一些计算周期（computing cycles）**；
> 2. **filter 查询更具幂等性（idempotent）→ ES 会尝试缓存这些查询，以获得更好的性能。**

**COMPOUND QUERIES（复合查询，p312）**

> [!tip] 哪些子句跑在 filter context？
> - **`bool` 查询是复合查询**，用 **must / must_not / should / filter** 四个子句包裹 leaf 查询；
> - 除了 **filter 子句**，**`must_not` 子句也在 filter context 中执行**；
> - **`must_not` 的意图与 `must` 完全相反**。

**`constant_score` 查询（p312-313，原样保留）**：

```json
GET movies/_search
{
  "query": {
    "constant_score": {
      "filter": {
        "match": {
          "title": "Godfather"
        }
      }
    }
  }
}
```

> `constant_score`（**名字已经把意图泄露了**）是**另一个复合查询**，可以在其中 **filter 子句里挂一个查询**。
> 原书说明：**复合查询会在本书后面的专门章节讲解。**

> [!note] 理解执行上下文的价值（p313）
> 它让你**离理解 ES 引擎的内部运作更近一步**，并**帮你写出高性能查询** —— 因为**省去了运行相关性算法的额外开销**。
> **后续章节会用更多例子演示这两种上下文。**

> [!question] 自测（p313 前）
> 1. query context 与 filter context 分别由哪些查询 / 子句触发？
> 2. 为什么 filter context 更快？（提示：**不打分 + 可缓存**）
> 3. 想"不打分但仍要匹配"，除了 `bool.filter`，还能用什么？（答：**`constant_score`**）

#### 8.4 Movie sample data（p313）

> [!note] 为什么要显式 mapping
> **不想让 ES 自己推断字段类型**，所以建索引时就为各字段提供数据类型，**尤其是 `release_date` 和 `duration` 字段（它们不能是 text 字段）**。

**Listing 8.3（p313-314，原样保留）：movies 领域的 mapping schema**

```json
PUT movies #A Movies index
{
  "mappings": { #B Mappings schema
    "properties": { #C Fields and their types
      "title": {
        "type": "text",
        "fields": { #D Multi-field construct
          "original": {
            "type": "keyword"
          }
        }
      },
      "synopsis": {
        "type": "text"
      },
      "actors": {
        "type": "text"
      },
      "director": {
        "type": "text"
      },
      "rating": {
        "type": "half_float"
      },
      "release_date": {
        "type": "date",
        "format": "dd-MM-yyyy"
      },
      "certificate": {
        "type": "keyword"
      },
      "genre": {
        "type": "text"
      }
    }
  }
}
```

`#A Movies index` / `#B Mappings schema` / `#C Fields and their types` / `#D Multi-field construct`

**Table 8.1（p314）：部分字段及其数据类型**

| Field | Declared data types |
|---|---|
| `title` | **text 和 keyword**（`title.original` 是 keyword multi-field） |
| `release_date` | **date，format 为 `dd-MM-yyyy`** |
| `certificate` | **keyword** |

> [!tip] 其余属性自解释（self-explanatory）。注意这里用的是 **`dd-MM-yyyy`**（日-月-年），与常见的 ISO `yyyy-MM-dd` 不同。

**Listing 8.4（p314，原样保留）：用 `_bulk` API 灌入示例电影数据**

```json
PUT _bulk #A
{"index":{"_index":"movies","_id":"1"}} #B
{"title":"The Shawshank Redemption","genre":"Drama",..} #C
{"index":{"_index":"movies","_id":"2"}} #D
{"title":"The Godfather","genre":"Crime, Drama","...}
{"index":{"_index":"movies","_id":"3"}}
```

`#A The _bulk API in action` / `#B The second document with an ID of 1 for indexing` / `#C The document itself` / `#D The second document with an ID of 2 for indexing`

> [!warning] ⚠️ 原书注释笔误（如实标注）
> `#B` 写的是 "The **second** document with an ID of 1"，**ID 为 1 的其实是第一个文档**；`#D` 同理措辞混乱。笔记原样保留。

- **完整脚本见作者 GitHub**：https://github.com/madhusudhankonda/elasticsearch-in-action/blob/main/datasets/top-movies-kibana.json
- **NOTE（p314）**：为了避免搞太多领域模型、折腾示例数据，**本章和下一章（term-level queries）共用同一份 movies 数据**。

#### 8.5 Anatomy of a request and response（p315）

> [!abstract] 为什么要解剖 request / response
> 前几章只是"匆匆一瞥"，没管属性的细节与解释。**同样重要的是理解 request 与 response 对象本身** —— 这能帮我们**构造不出错的 query 对象**，并**理解响应中各属性的含义**。

##### 8.5.1 Search request（p315）

> [!info] 建议复习原书图表：第 315 页 - 图 8-2「Components of a search request」
> 核心结论：一个搜索请求 = **HTTP 动作（GET/POST） + 搜索范围（index / alias） + 请求体（payload JSON）**，请求体的**主体是 `query`**，此外还可挂 **`size`/`from`（分页）、`_source` 字段列表、`sort`、`highlight`** 等。

**关于 GET 带 body 的争论（p315）**

| 观点 | 内容 |
|---|---|
| 一派 | **RESTful 架构里 GET 方法不应该用请求体发送参数**；要查询服务端就应该用 **POST** |
| ES 的做法 | **实现了接受 body 的 GET 请求**，这有助于构造查询参数 |
| 实操结论 | **GET 与 POST 对资源的作用方式完全一样，可以互换** |

> [!note] 原书 NOTE 框（p315）
> 网上关于 "GET with/without payload" 的争论很多（可搜 "HTTP get with body"）。
> **本书对搜索和聚合查询统一使用 GET + payload**；**如果你不习惯，换成 POST 即可。**

**搜索范围（search scope，p316）**

| 写法 | 含义 |
|---|---|
| `GET <index>/_search` | 在**该索引**上搜 |
| `GET <alias>/_search` | 在**该别名**上搜 |
| `GET <index1>,<index2>/_search` | **多个索引 / 多个别名**，**逗号分隔** |
| `GET _search {...}`（**不指定索引**） | **跨集群中所有索引搜索** —— 例如集群有 10 个索引，就会对这 10 个索引都搜一遍 |

**请求体（payload，p316）**

- 是一个 **JSON 对象**，内含请求详情；
- 请求详情**由 query 组件构成**，还可包含**其他组件**：**分页相关的 `size` 和 `from`**、**指示响应中返回哪些 source 字段的列表**、**sort 标准**、**highlighting** 等。

> [!abstract] query 是请求的主体
> **query 的职责是"把需要回答的问题组合出来"** —— 做法是**创建一个 query 对象，定义查询类型及其所需输入**。
> 可选**众多查询类型**以服务各种检索条件（后续几章详解）。
> 从 **match、term-level 查询**，到 **geo shapes 这类特殊查询**，都能构造。
> 查询类型**既可以构造针对单一需求的简单 leaf query**，**也可以用带逻辑子句的 compound query 构造复杂需求**。

##### 8.5.2 Search response（p316）

> [!info] 建议复习原书图表：第 317 页 - 图 8-3「Different constituents of a search response」
> 核心结论：一个典型响应由 **`took` / `timed_out` / `_shards` / `hits`（外层）** 四大部分组成，其中 **外层 `hits` 里还嵌着内层 `hits`（真正的文档数组）**。

| 属性 | 含义 |
|---|---|
| **`took`** | **以毫秒计**，表示**搜索请求完成所花的时间**。计时区间是：**从协调节点收到请求 → 到它聚合好响应、准备回送客户端**。**不含任何客户端与服务端之间的 marshaling/unmarshalling 时间** |
| **`timed_out`** | **布尔标志**，表示**响应是否为部分结果（partial results）**，即**是否有分片没能在时限内响应**。<br>例：**3 个分片中 1 个没能返回结果** → 响应**只含另 2 个分片的结果**，并在接下来的 **`_shards` 属性**中标出失败分片的状态 |
| **`_shards`** | 提供**成功执行查询并返回结果的分片数**，以及**失败的分片数**。<br>**`total`** = 预期要搜索的分片总数；**`successful`** = 已返回数据的分片数；**`failed`** = 查询执行期间失败的分片数 |
| **`hits`（外层 outer hits）** | 关于结果的信息容器：包含**返回的结果**、**最大分数**、**总结果数**。<br>**`max_score`** = 返回文档中**得分最高的那个的分数** |
| **`hits`（内层 inner hits）** | **真正的结果（实际文档）**：一个**按相关性排序的所有独立文档组成的数组**。若查询在 **query context** 中执行，**每个结果文档都会带上 `_score` 属性** |

> [!warning] ⚠️ 原书表述瑕疵（如实标注）
> p317-318 说内层 hits "sorted by relevancy in **ascending** order"，但 p307 与全书其他地方都明确 **结果按降序（descending）排序、最高分排最前**。此处应为 **descending**，笔记照录并标注。

#### 8.6 URI request search（p318）

> [!abstract] URI request 方法
> **搜索简单查询的便捷方式**：调用 search 端点并**传入所需参数**。
> 语法：`GET|POST <your_index_name>/_search?q=<name:value> AND|OR <name:value>`
> **查询以 `q=<name:value>` 的形式，用问号（`?`）分隔符追加在 `_search` 端点之后。**

##### 8.6.1 Search movies by title（p318）

**Listing 8.5（p318，原样保留）：取回所有匹配 Godfather 的电影**

```
GET movies/_search?q=title:Godfather
```

> URL 由 `_search` 端点 + 以字母 `q` 表示的查询组成。
> **返回所有标题匹配 Godfather 的电影（应得到两部：The Godfather Part I 和 Part II）。**

**Listing 8.6（p318-319，原样保留）：按多个标题词搜索**

```
GET movies/_search?q=title:Godfather Knight Shawshank
```

**返回 4 部电影**：`The Shawshank Redemption`、`The Dark Knight`、`The Godfather Part I`、`The Godfather Part II`

> [!tip] 默认是 OR
> **ES 默认在查询输入之间使用 OR 操作符**，所以**不需要显式写出**（它被**隐式假定存在**）。

**分数观察（p319）**：`The Shawshank Redemption` 与 `The Dark Knight` 得分**相同（3.085904）**；`The Godfather Part I` 比 Part II **略高**。

**加 `explain` 标志看打分过程**：

```
GET movies/_search?q=title:Godfather Knight Shawshank&explain=true
```

（详见 **8.8.3**）

**CURL 格式（p319，原样保留）**

```
curl -XGET "http://localhost:9200/movies/_search?q=title:Godfather Knight Shawshank"
```

> [!tip] DevTools 自动生成 cURL
> 点击 DevTools UI 中**绿色 Play 按钮旁边的扳手（Spanner）图标**，就能**自动生成 cURL 命令**。

##### 8.6.2 Search a specific movie（p319）

**Listing 8.7（p319，原样保留）：用 AND 组合 title 与 actor 精确定位一部电影**

```
GET movies/_search?q=title:Knight AND actors:Bale
```

> **AND 操作符帮助收窄结果。** 返回**单部电影 The Dark Knight**（同时匹配 title 与 actors 字段）。

**Listing 8.8（p320，原样保留）：省略 AND（即默认 OR）**

```
GET movies/_search?q=title:Godfather actors:Bale
```

> 会**多返回两部电影**（除 The Dark Knight 外还有**两部 Godfather**）—— 因为语义变成了"**匹配 Godfather 的电影 OR 匹配 Christian Bale 演员的电影**"。

**Listing 8.9（p320，原样保留）：用 `default_operator` 指定 AND**

```
GET movies/_search?q=title:Godfather actors:Bale&default_operator=AND
```

> **不返回任何结果** —— 因为**不存在由 Christian Bale 主演的 Godfather 电影**（至少到目前为止没有）。

> [!warning] 两个格式坑（p320）
> 1. **`default_operator` 参数必须以 `&` 前缀**；
> 2. **`&` 后面不能有空格** —— Kibana 不喜欢 `&` 与 `default_operator` 之间有空格。
>
> ⚠️ 原书笔误：p319 "The Dark Knight**,**"（多一个逗号）、p320 "**Chritian** Bale"（拼写错误）、p319 "assumed to be present **implicity**"（应为 implicitly）。

##### 8.6.3 Additional parameters（p320）

**Listing 8.10（p320，原样保留）：叠加多个额外参数**

```
GET movies/_search?q=title:Godfather actors:
(Brando OR Pacino) rating:(>=9.0 AND <=9.5)&from=0&size=10
&explain=true&sort=rating&default_operator=AND
```

**需求拆解（p320）**：

| 片段 | 含义 |
|---|---|
| `title:Godfather` | 搜 **Godfather** 系列电影 |
| `actors:(Brando OR Pacino)` | 主演是 **Brando 或 Pacino** |
| `rating:(>=9.0 AND <=9.5)` | 评分**在 9 到 9.5 之间** |
| `&from=0&size=10` | **分页** |
| `&explain=true` | **请求打分解释** |
| `&sort=rating` | **按 rating 排序** |
| `&default_operator=AND` | 把默认操作符设为 AND |

> **本应检索到两部电影（两部 Godfather）**，尽管 **Brando 并没有出演 The Godfather Part II** ——
> **之所以两部都返回，是因为 actors 字段用了 `Brando OR Pacino`。**

> [!warning] 原书结论（p320）
> **用 URL 写查询这种方式是"粗糙且易错的（crude and error prone）"。理想情况下应该用 Query DSL 写查询。**
> 好在**可以把 URL 请求包进 Query DSL**，兼得两者之长。

##### 8.6.4 Query DSL supports URI requests（p320）

- Query DSL 提供 **`query_string` 方法**，允许**把 URI 请求调用包进来**。

**Listing 8.11（p321，原样保留）：把 URI 方法包进 Query DSL**

```json
GET movies/_search
{
  "query": {
    "query_string": {
      "default_field": "title",
      "query": "Knight Redemption Lord Pulp",
      "default_operator": "OR"
    }
  }
}
```

> **`query_string` 等价于 URI 搜索方法里的 `q` 参数。**

> [!warning] 对 `query_string` 的忠告（p321）
> 虽然**比 URI request 方法好得多**，但 **`query_string` 对语法要求严格，有些特性"不留情面（unforgiving）"**。
> **除非有强烈理由，否则应该用 Query DSL 查询而不是 `query_string`。**
> **`query_string` 可用于快速测试；但把它用于复杂、深入的查询，可能是在自找麻烦。**

> [!note] 原书 NOTE 框（p321）
> **全书都用 QueryDSL 编写执行搜索查询**；只有本章前面几节出现过 URI request 写法。
> **如果非要用 URI request 方式，作者的建议是：用 Query DSL 里的 `query_string` 作为首选查询机制。**

#### 8.7 Query DSL（p321）

> [!abstract] **Query DSL** 是什么
> ES 自研的**面向搜索的通用语言与语法**，全称 **Query DSL（domain-specific language）**。
> **精密、强大且富有表达力**：能创建**从基础到复杂**的众多查询，**还支持嵌套及更复杂的查询**；**也能扩展用于分析型查询（analytical queries）**。
> **基于 JSON**，可同时构造**搜索查询与分析查询**。

**通用格式（p321，原样保留）**：

```json
GET books/_search #A
{
  "query": { #B
    "match": { #C
      ... #D
    }
  }
}
```

`#A Invokes the _search endpoint on the books index` / `#B All your queries are wrapped in this object.` / `#C The type of a query` / `#D The query criteria is enclosed here.`

> 用 **query 对象作为请求体**调用 `_search` 端点；**query 对象承载构造所需条件的逻辑**。

##### 8.7.1 Sample query（p322）

**Listing 8.12（p322，原样保留）：Query DSL 示例（multi_match 跨 synopsis 与 title 搜 Lord）**

```json
GET movies/_search
{
  "query": {
    "multi_match": {
      "query": "Lord",
      "fields": ["synopsis","title"]
    }
  }
}
```

- `GET movies/_search` 是**客户端发给 ES 服务端的简写请求**；
- **完整请求**形如 `GET http://localhost:9200/movies/_search`（作者的 ES 跑在本地）；
- 该请求**期待一个 JSON 格式的 body**，其中含查询。

##### 8.7.2 Query DSL for cURL（p322）

**Listing 8.13（p322，原样保留）：用 cURL 调用 Query DSL**

```
curl -XGET "http://localhost:9200/movies/_search" -H 'Content-Type: application/json' -d'
{
  "query": {
    "multi_match": {
      "query": "Lord",
      "fields": ["synopsis","title"]
    }
  }
}'
```

> 查询作为 **`-d` 参数**的值传入；注意**整个查询（从 `Content-Type` 开始）在 cURL 中用单引号包裹**。

##### 8.7.3 Query DSL for aggregations（p322）

> [!tip] 聚合的写法
> 用 Query DSL 写**聚合（analytics）**时格式类似，**只是把 `query` 对象换成 `aggs`（aggregations 的缩写）对象**。

**Listing 8.14（p323，原样保留）：Query DSL 格式的平均值聚合**

```json
GET movies/_search
{
  "size": 0,
  "aggs": {
    "average_movie_rating": {
      "avg": {
        "field": "rating"
      }
    }
  }
}
```

> 用名为 **`avg`**（average 的缩写）的 **metric 聚合** 取所有电影的平均评分。

##### 8.7.4 Leaf and compound queries（p323）

> [!abstract] 两类查询
> | 类型 | 定义 | 适用 |
> |---|---|---|
> | **Leaf query（叶子查询）** | **直截了当、不带子句（no clauses）**的查询 | **针对特定字段按某条件取结果**：取**评分最高的电影**、取**某一年上映的电影**、取**某部电影的总票房**等 |
> | **Compound query（复合查询）** | **用逻辑操作符把 leaf query（甚至其他 compound query）组合起来** | **复杂需求**：例如"匹配某 title **但必须不**匹配某 actor **且**在某年上映 **且**评分不低于某值" |

**Listing 8.15（p323，原样保留）：匹配短语的 leaf query**

```json
GET movies/_search
{
  "query": {
    "match_phrase": {
      "synopsis": "A meek hobbit from the shire and eight companions"
    }
  }
}
```

> [!warning] leaf query 的硬限制（p323）
> **leaf query 无法承载多个查询子句** —— 上面那类"多个条件用逻辑组合"的进阶需求**用 leaf query 做不到**，这就引出了 compound query。

**Listing 8.16（p324，原样保留）：复合查询示例**

```json
GET movies/_search
{
  "query": {
    "bool": {
      "must": [{"match": {"title": "Godfather"}}],
      "must_not": [{"range": {"rating": {"lt": 9.0}}}],
      "should": [{"match": {"actors": "Pacino"}}],
      "filter": [{"term": {"actors": "Brando"}}]
    }
  }
}
```

**语义拆解（p324）**：

| 子句 | 语义 |
|---|---|
| `must` | **必须匹配 title 为 Godfather** |
| `must_not` | **评分不得小于 9**（`rating < 9.0` 的排除） |
| `should` | **应当考虑演员含 Pacino 的电影** |
| `filter` | **过滤掉一切，只保留演员为 Brando 的电影** |

> [!note] 原书感叹："Well, that's a mouthful... **如果觉得太难消化，那确实是**。" 后续章节会深入讲 compound query 的高级用法。
> **leaf query（以及高级查询）都包在搜索请求的 `query` 对象里。除了要实现高级查询的逻辑（有时确实很复杂），写 compound query 时并没有显著差异。**

#### 8.8 Search features（p324）

> [!abstract] 横切性搜索特性一览（p324-325）
> - **操纵返回的 source 文档**：让 ES 返回**完整文档**或**只返回特定字段**；
> - **排序**：**按一个或多个字段排序**，此外还能**按文档相关性分数排序**；
> - **分页**：ES 默认返回 **10 条**，可改成**每页 100 条**等；
> - **高亮（highlighting）**：把**结果中的匹配词高亮**出来；
> - **分片路由（shard routing）**：**只从一组特定分片抓取结果**。
>
> 这些特性**与查询类型无关**（term-level / full-text / geospatial 都支持）；**少数特性对特定查询类型无意义**（例如**在 text 字段上排序不可取，因此排序局限于 term-level 查询**）。

##### 8.8.1 Pagination（p325）

> [!warning] 为什么不能一次返回全部
> 查询经常产出**成百上千条结果**。**一次性把所有结果发出去是自找麻烦** —— **服务端和客户端都需要更多内存与处理能力**来应对额外的数据负载。

**Listing 8.17（p325，原样保留）：指定返回结果条数**

```json
GET movies/_search
{
  "size": 20,
  "query": {
    "match_all": {}
  }
}
```

- **ES 默认发送 top-ten（前 10 条）结果**，可通过 **`size`** 参数改变，**上限为 10,000**。
- `size: 20` → 一次返回 **top 20**。
- 若索引有 **100 万**文档，把 `size` 设为 **10,000** 就会取回那么多文档（**先别管性能**）。

**RESETTING THE 10 K SIZE LIMIT（p325）**

把 `size` 设为 **10001** 会抛异常（p325，原样保留错误信息）：

```
Result window is too large, from + size must be less than or equal to: [10000] but was
[10001]...
```

**解法**：重置索引上的 **`max_result_window`** 设置。它是**索引上的动态设置**，可以在**运行中的索引（live index）**上直接改：

```json
PUT movies/_settings
{
  # Setting the size to 20000
  "max_result_window":20000
}
```

> [!warning] 原书忠告（p326）
> **10 K 对多数搜索已足够**，但**取大数据集时不建议用这种搜索方式** —— 应该改用 **`search_after`** 特性。
> **ES 也提供 scroll API 来取大数据集，但作者建议优先用 `search_after` 而不是 scroll API**（`search_after` 在**下一章**讲）。

**用 `from` 做分页（p326）**

> [!abstract] `from` 是什么
> **`from` 是一个 offset（偏移量），表示"一组页面中的某一页"。**
> 例：**`from` 设为 2 → 前两页被忽略，返回第三页**。
> **索引从 0 开始**：**index 0 = 第一页**，**index 1 = 第二页**，**index 2 = 第三页**（本例中即 `from` 的值）。

**Listing 8.18（p326，原样保留）：用 `size` + `from` 分页**

```json
GET movies/_search
{
  "size": 100, #A
  "from": 3, #B
  "query": {
    "match_all": {}
  }
}
```

`#A Fetches every page with 100 results` / `#B Fetches from the third page, ignoring the first two pages`

> 每页 **100 条**，**从第三页开始取** —— 即**忽略前两页共 200 条结果**。
> **结果集超过 10 K 时，不要用 `size`+`from` 分页，改用 `search_after`（深度分页，下一章讲）。**

##### 8.8.2 Highlighting（p326）

> [!info] 建议复习原书图表：第 327 页 - 图 8-4「An example of highlighted text」
> 核心结论：**就像浏览器里 Ctrl-F 搜索会把结果高亮出来一样**，在给客户端的结果里**高亮关键词既吸引人又好看**。

**写法**：在 Query DSL 中，**`highlight` 对象与顶层 `query` 对象同级**。

```json
GET books/_search
{
  "query": { ... },
  "highlight": { ... }
}
```

`highlight` 对象**期待一个 `fields` 块**，可在其中放**多个想要强调的字段**：

```json
GET books/_search
{
  "query": { ... },
  "highlight": {
    "fields": {
      "field1": {},
      "field2": {}
    }
  }
}
```

**Listing 8.19（p328，原样保留）：命中时高亮结果**

```json
GET movies/_search
{
  "_source": false, #A
  "query": {
    "term": {
      "title": {
        "value": "godfather"
      }
    }
  },"highlight": { #B
    "fields": {
      "title": {} #C
    }
  }
}
```

`#A: Suppresses the source to be returned` / `#B Includes a highlight object along with the fields on which highlights are expected` / `#C The field on which we require the highlight`

**默认高亮效果（p328，原样保留）**：ES 用 **`<em>`（emphasis）标签**把匹配文本包起来。

```json
{
  ...
  "highlight" : { "title" : ["The <em>Godfather</em>"] }
},
{
  ...
  "highlight" : { "title" : ["The <em>Godfather</em> II"]}
}
```

> 因为查询里把 `_source` 设为 `false`，所以**结果中的 source 被抑制**了。

**自定义高亮标签（p328，原样保留）**：

```json
"highlight": {
    "pre_tags": "{{",
    "post_tags": "}}",
    "fields": {
      "title": {}
    }
  }
```

> 结果变成 **`"The {{Godfather}}"`**（用花括号作为高亮标记）。

##### 8.8.3 Explanation（p329）

> [!abstract] 为什么要 explain
> ES 提供了**理解相关性分数构成**的机制，**精确告诉你引擎是怎么算出这个分数的**。
> 通过 **search 端点上的 `explain` 标志**，或 **explain API** 实现。
> **explain API 还能用来查明"某文档为什么匹配（或不匹配）某个查询"。**

**EXPLAIN FLAG（p329）**

**Listing 8.20（p329，原样保留）：让引擎解释分数**

```json
GET movies/_search
{
  "explain": true,
  "_source": false,
  "query": {
    "match": {
      "title": "Lord"
    }
  }
}
```

> **`explain` 属性与 `query` 对象同级。** 设 **`explain: true`** 后，ES 返回结果时**附带它如何得出该分数的细节**。

> [!info] 建议复习原书图表：第 330 页 - 图 8-5「The explanation for how Elasticsearch calculates the relevancy scoring」
> 核心结论：**相关性分数 = idf × tf × boost 三个分量相乘**。

**两个核心公式（p330，原样保留）**

**IDF（inverse document frequency，逆文档频率）**：

```
log(1 + (N - n + 0.5) / (n + 0.5))
```

| 变量 | 含义 | 图 8-5 中的实际值 |
|---|---|---|
| **n** | **包含该 term 的文档总数** | **3**（含 "lord" 的文档有 3 篇） |
| **N** | **文档总数** | **25**（索引中有 25 篇文档） |

**TF（term frequency，词频）**：

```
freq / (freq + k1 * (1 - b + b * dl / avgdl))
```

> 各变量如何计算，在结果的 **details 部分**都有解释。**建议去看这一节，检查引擎是如何套用公式算出分数的。**
> 参见 **相关性评分** / **BM25**（`k1`、`b`、`dl`、`avgdl` 即 BM25 参数）。

**EXPLAIN API（p331）**

**Listing 8.21（p331，原样保留）：用 `_explain` 端点解释分数**

```json
GET movies/_explain/14
{
  "query":{
    "match": {
      "title": "Lord"
    }
  }
}
```

> 与 Listing 8.20 相同的查询，**只是改为调用 `_explain` 端点并传入文档 ID 作为参数**，而不是在 `_search` 端点上设 `explain` 标志。

**把 "Lord" 拼错成 "Lords" 再跑一次（p331，原样保留响应）**：

```json
{
  "_index" : "movies",
  "_type" : "_doc",
  "_id" : "14",
  "matched" : false,
  "explanation" : {
    "value" : 0.0,
    "description" : "no matching term",
    "details" : [ ]
  }
}
```

> **`explanation` 的 `description` 说明 `Lords` 与已索引数据不匹配。**
> **理解匹配（或不匹配）的原因，有助于排查查询状态**（上例中我们就知道"该匹配 term 在索引里根本不存在"）。
> **如果改用 `explain` 标志重跑 Listing 8.21 的查询，除了一个空的 hits 数组，不会得到任何信息。**

> [!tip] 原书建议（p331）
> **在 `_search` API 上用 `explain` 标志会产出海量结果 —— 为所有文档请求分数解释纯属浪费计算资源。**
> **正确做法：挑一篇文档，用 `_explain` API 请求解释。**

##### 8.8.4 Sorting（p332）

- **默认**：引擎返回的结果**按相关性分数 `_score` 排序 —— 分数越高排得越靠前**。
- ES **不仅允许管理 `_score` 的排序方向（升序 ↔ 降序）**，**还可以按其他字段排序，包括多字段排序**。

**SORTING THE RESULTS（按字段排序，p332，原样保留）**

```json
GET movies/_search
{
  "query": {
    "match": {
      "genre": "crime"
    }
  },
  "sort": [
     { "rating" :{ "order": "desc" } }
  ]
}
```

> **`sort` 对象与 `query` 同级**，由**一个字段数组**组成，**每个字段可带若干"可调（tweakable）"参数**。
> 上例：先按 `genre: crime` 做 match 查询，**再按电影 rating 降序排序**。

**SORTING ON THE RELEVANCY SCORE（p332）**

**Listing 8.22（p332，原样保留）：未指定排序 → 默认按 `_score` 降序**

```json
GET movies/_search
{
  "size": 10,
  "query": {
    "match": {
      "title": "Godfather"
    }
  }
}
```

**Listing 8.23（p333，原样保留）：显式按 `_score` 排序（与上例等价）**

```json
GET movies/_search
{
  "size": 10,
  "query": {
    "match": {
      "title": "Godfather"
    }
  },
  "sort": [ #A
    "_score" #B
  ]
}
```

`#A Enables sort by setting the sort block at the same level as the query block` / `#B Without specifying the order, the results are descending by default`

**Listing 8.24（p333，原样保留）：按分数升序（低分排最前）**

```json
GET movies/_search
{
  "size": 10,
  "query": {
    "match": {
      "title": "Godfather"
    }
  },
  "sort": [
    {"_score":{"order":"asc"}}
  ]
}
```

**Listing 8.25（p333，原样保留）：按普通字段（rating）降序**

```json
GET movies/_search
{
  "size": 10,
  "query": {
    "match": {
      "genre": "crime"
    }
  },
  "sort": [
    {"rating":{"order":"desc"}}
  ]
}
```

> [!warning] 关键副作用（p334）
> 跑完 Listing 8.25 后，结果**按最高评分的电影排在最前**。
> **仔细观察会发现：`_score` 被设成了 `null`。**
> **原因：一旦用任意字段排序，ES 就不会计算分数了。**

**Listing 8.26（p334，原样保留）：用 `track_scores` 强制计算分数**

```json
GET movies/_search
{
  "track_scores":true,
  "size": 10,
  "query": {
    "match": {
      "genre": "crime"
    }
  },
  "sort": [
    {"rating":{"order":"asc"}}
  ]
}
```

> **`track_scores` 给引擎一个"请计算文档相关性分数"的提示。**
> 但**结果仍不会按 `_score` 排序** —— 因为**排序用的是自定义字段**。

**Listing 8.27（p334，原样保留）：多字段排序**

```json
GET movies/_search
{
  "size": 10,
  "query": {
    "match": {
      "genre": "crime"
    }
  },
  "sort": [
    {"rating":{"order":"asc"}},
    {"release_date":{"order":"asc"}}
  ]
}
```

> [!tip] 多字段排序时**顺序很重要**
> **先按 `rating` 升序排**；**若有电影 rating 相同，则用第二个字段 `release_date` 打破平局（tie-break）** —— 相同 rating 的结果再按 `release_date` 升序排。

> [!note] p335 NOTE：geo 排序留到后面章节（geo 查询与 geopoint 排序值得单独一章）。

##### 8.8.5 Manipulating the results（p335）

> ES 允许**操纵响应**：**只取部分字段**，或**把整个文档都抑制掉**。

**SUPPRESS THE FULL DOCUMENT（p335）**

**Listing 8.28（p335，原样保留）：抑制 source 文档**

```json
GET movies/_search
{
  "_source": false, #A
  "query": {
    "match": {
      "certificate": "R"
    }
  }
}
```

`#A Setting the _source flag to false removes the source document from the result.`

**响应（p335-336，原样保留）**：只剩元数据，**完全不见原始文档**：

```json
"hits" : [
      {
        "_index" : "movies",
        "_type" : "_doc",
        "_id" : "1",
        "_score" : 0.58394784
      },
      {
        "_index" : "movies",
        "_type" : "_doc",
        "_id" : "2",
        "_score" : 0.58394784
      },
      ...
]
```

**FETCHING SELECTED FIELDS（p336）**

**用 `fields` 对象指定要返回哪些字段（p336，原样保留）**：

```json
GET movies/_search
{
  "_source": false,
  "query": {
    "match": {
      "certificate": "R"
    }
  },
  "fields": [
    "title",
    "rating"
  ]
}
```

**响应（p336，原样保留）**：

```json
{
  "_index" : "movies",
  "_type" : "_doc",
  "_id" : "1",
  "_score" : 0.58394784,
  "fields" : {
    "rating" : [
      9.296875
    ],
    "title" : [
      "The Shawshank Redemption"
    ]
  }
}
```

> [!note] 为什么是数组？
> **每个字段都以数组形式返回，而不是单个字段。**
> **因为 ES 没有数组类型，它预期多值（multiple values），所以每个字段都被包进数组。**

> [!tip] 通配符（p336）
> 字段名映射里**可以用通配符**：设 **`title*`** 会取回 **`title`、`title.original`、`title_long_descripion`、`title_code`** 等**所有以 title 为前缀的字段**。
> （示例 mapping 里只有 `title` 和 `title.original`，其余字段可自行加进 mapping 做实验。）

**SCRIPTED FIELDS（p336）**

> [!abstract] 用途
> 有时需要**即时计算一个字段并加进响应**。
> 例：**把落在最高评分区间（比如 rating > 9）的电影标为 "top rated"** —— 用 **scripting 特性**按需添加这类临时字段。

**Listing 8.29（p337，原样保留）：用 script field 做 source filtering**

```json
GET movies/_search
{
  "_source": ["title*","synopsis", "rating"],
  "query": {
    "match": {
      "certificate": "R"
    }
  },
  "script_fields": {
    "top_rated_movie": {
      "script": {
        "lang": "painless",
        "source": "if (doc['rating'].value > 9.0) 'true'; else 'false'"
      }
    }
  }
}
```

> **`script_fields` 对象与 query 同级**，里面给出**新动态字段的名称**和**填充它的逻辑**。
> 脚本由 **`source` 元素**组成，定义填充新字段（`top_rated_movie`）的逻辑：**rating > 9 就标为 top rated**。

**输出（p337，原样保留，已精简）**：

```json
"hits" : [{
  ...
  "_source" : {
    "rating" : "9.3",
   "synopsis" : "Two imprisoned men bond ...",
   "title" : "The Shawshank Redemption"
  },
  "fields" : {
    "top_rated_movie" : ["true"]
  }
}
...
```

> [!warning] ⚠️ 原书数据不一致（如实标注）
> mapping 里 `rating` 声明为 **`half_float`**，而这里 `_source` 里的 `"rating" : "9.3"` 是**字符串**形式；前面 `fields` 示例里则是 **`9.296875`**（half_float 精度导致）。笔记照实保留。

> [!note] ES 对自建脚本有广泛支持，**本书后面有专门一章讲 scripting 机制、用例与实现细节**。

**SOURCE FILTERING（p337）**

**Listing 8.30（p338，原样保留）：用 `_source` 取自定义字段集**

```json
GET movies/_search
{
  "_source": ["title*","synopsis", "rating"],
  "query": {
    "match": {
      "certificate": "R"
    }
  }
}
```

**Listing 8.31（p338，原样保留）：用 includes / excludes 进一步控制**

```json
GET movies/_search
{
  "_source": {
    "includes": ["title*","synopsis","genre"],
    "excludes": ["title.original"]
  },
  "query": {
    "match": {
      "certificate": "R"
    }
  }
}
```

> [!abstract] `_source` 对象期待两个数组
> - **`includes`** —— **期望在结果中返回的所有字段**；
> - **`excludes`** —— **必须从 includes 结果中排除的字段列表**。
>
> Listing 8.31 中：期望返回**所有 title 字段（`title` 和 `title.original`）**以及 **`synopsis`、`genre`**；
> 但通过把 **`title.original`** 放进 `excludes`，**把它抑制掉**。
> **如果只给 `excludes`（例如 `["synopsis","actors"]`）而省略 includes，则除这两个字段外的所有字段都会被返回。**

##### 8.8.6 Searching across indices and data streams（p338）

- **数据很可能分散在多个索引和 data streams 上**；ES 允许**在搜索请求里直接追加所需索引**来跨它们搜索。
- **省略索引名**就是给引擎"跨所有索引搜索"的线索（p339，原样保留）：

```json
GET _search
{
  "query": {
    "match": {
      "actors": "Pacino"
    }
  }
}
```

> [!tip] 等价写法（p339）
> **`GET */_search`** 或 **`GET _all/_search`** 与上面等价 —— **都是跨集群中所有索引搜索**。

**BOOSTING INDICES（p339）**

> [!question] 需求
> 跨多索引搜索时，**希望在某索引里找到的文档优先于在另一索引里找到的同一文档** —— 即**给某些索引加权（boost）**。

- 做法：**在与 `query` 同级处挂一个 `indices_boost` 对象**，在其中**放入多个索引及相应的 boost 权重**。
- 演示设定（p339）：作者新建了两个索引 **`index_top`** 和 **`index_new`**（⚠️ 正文如此，但代码里用的是 **`movies_top` / `movies_new`**），并把 **The Shawshank Redemption** 也索引进这两个新索引 —— **现在同一部电影跨三个索引存在**。

**Listing 8.32（p339，原样保留）：提升来自指定索引的文档分数**

```json
GET movies*/_search
{
  "indices_boost": [
    { "movies": 0.1},#A
    { "movies_new": 0}, #B
    { "movies_top": 2.0} #C
  ],
  "query": {
    "match": {
      "title": "Redemption"
    }
  }
}
```

`#A Lowers indices_boost to 0.1` / `#B Lowers indices_boost to 0` / `#C Raises indices_boost to 2.0`

| 索引 | boost | 效果 |
|---|---|---|
| `movies` | **0.1** | 分数被**压低** |
| `movies_new` | **0** | 分数被**归零** |
| `movies_top` | **2.0** | 分数**翻倍**，使其成为**最靠前的结果** |

**数值演算（p339-340）**：若 `movies_top` 中文档的原始分数是 **0.2876821**，则**新分数为 0.5753642（2 × 0.2876821）**；其余文档按 `indices_boost` 中的设置计算。

> [!warning] ⚠️ 原书前后不一致（如实标注）
> p339 正文说新建的是 **`index_top` 和 `index_new`**，但 Listing 8.32 用的是 **`movies_top` / `movies_new` / `movies`**，且注释 #C 中文案写作 "the Query DSL's movies_top"（语句不通）。笔记以**代码为准**并标注。

> [!note] 原书收尾（p340）
> "And that's a wrap!" —— **还有一些进阶概念：跨多个集群搜索（cross-cluster search）、用模板搜索（search templates）、把搜索路由到特定分片**等，**会在后面专门的"高级搜索"章节讨论**。
> **下一章讨论 term-level queries。**

#### 8.9 小结（p340）

- **搜索可以分为结构化（structured）与非结构化（unstructured）两类。**
- **结构化数据作用于非 text 字段，例如数值和日期字段，或那些在索引期未被分析的字段，产生二元结果（要么存在，要么不存在）。**
- **非结构化数据处理的是 text 字段，这些字段预期带有相关性（relevancy）评分。引擎根据结果文档与条件的匹配程度来打分。**
- **结构化查询用 term-level search；非结构化数据用 full text search。**
- **每个搜索请求都由某个协调节点（coordinator node）处理。协调节点的职责是：要求其他节点执行查询、回传部分数据、聚合这些数据，并最终响应客户端。**
- **ES 暴露 `_search` 端点用于查询与聚合。可以用带参数的 URI request 调用它，也可以用一种叫 Query DSL 的特殊语法构造完整请求。**
- **Query DSL 是创建搜索查询的首选。用它既能构造海量查询，也能构造高级查询。**
- **Query DSL 允许创建 leaf 与 compound 查询：leaf 查询是带单一条件的简单搜索查询；compound 查询用于把条件子句（conditional clauses）组合起来的高级查询。**
- **大多数查询类型都有横切性特性可用，例如分页、高亮、评分解释、操纵结果等。**

---

## 第五篇 搜索深入（第 9 章起）

### 第 9 章 Term-level search（p341）

> [!abstract] 本章主线
> **Term-level search 是为结构化数据设计的**：**数字、日期、IP 地址、枚举、keyword 类型**等。
> **用 term-level 查询来找精确匹配（exact match）。**
> 本章很短，**只专注于深入理解 term-level search，并用示例走通各种查询类型**。
> 本章源码：https://github.com/madhusudhankonda/elasticsearch-in-action/blob/main/kibana_scripts/ch9_term_level_queries.txt

**This chapter covers（p341，原文两项）**：

1. Overview of term-level queries
2. Term-level queries in action

#### 9.1 Overview of term-level search（p341）

> [!abstract] term-level search 的本质
> - 是一种**结构化搜索**，**查询返回精确匹配的结果**；搜的是**日期、数字、区间**这类结构化数据。
> - **不关心"结果匹配得多好"** —— 只关心**匹配就返回数据，不匹配就不返回**。
> - 因此**不期望 term-level 搜索的结果带 相关性评分**。
> - **产生的是 Yes / No 的二元选项，类似数据库的 `WHERE` 子句。**
> - 基本思想：**条件满足就取出结果，条件不满足就什么都不返回。**

> [!note] 分数其实存在，但无意义（p341）
> **虽然文档确实带有 score，但这些分数真的不重要** —— 文档是因为匹配查询而被返回，**而不是因为相关性**。
> 事实上，**可以用 constant score 来运行 term-level 查询**；**它们可以被服务端缓存**，**重跑同一查询时获得性能收益**。
> **传统数据库的搜索就是这一类。**

##### 9.1.1 Term-level queries are not analyzed（p342）

> [!warning] 核心特性：term-level 查询**不进行分析**
> 与 full-text 查询不同，**term-level 查询不会被分析**。
> **terms 直接与 **倒排索引**中存储的词比对，无需套用分析器去匹配索引期的模式。**
> 这意味着：**搜索词必须与倒排索引中已索引的字段完全一致。**

**经典例子（p342）**

| 场景 | 结果 |
|---|---|
| 用 term-level 查询在 `title` 字段搜 **`Java`** | **很可能匹配不到文档** |
| 原因 | 索引期（假设 standard analyzer 生效）**`Java` 被转成小写 `java`** 后插入倒排索引；**term-level 查询不分析**，引擎拿 **`Java`** 去比对倒排索引里的 **`java`** → **匹配失败** |
| 解法 | 改用 **keyword 类型**字段（同样的 `Java` 大写查询就能返回结果） |

> [!tip] 结论（p342）
> **term-level 查询适用于 keyword 搜索，而不是 text 字段搜索** —— 因为**被标识为 keyword 的字段在索引过程中不会被分析**，字段是**不经分析直接加进倒排索引**的。
> **同理，numerics、Booleans、ranges 等也都不被分析，直接加进各自的倒排索引。**

> [!info] 建议复习原书图表：第 343 页 - 图 9-1「Indexing and term-level searching for the movie, 'The Godfather'」
> 核心结论：图中有**两个过程** —— **索引文档**与**搜索文档**。
> - **索引期**：`title` 是 text 字段，standard analyzer 把它**切成两个 token 并小写化**：**`["the", "godfather"]`** 存入倒排索引。
> - **检索期**：**term-level 的搜索词原样传入，不做任何文本分析**。若搜 `"The Godfather"`，引擎会**试图在倒排索引里找精确字符串 `"The Godfather"`** → **找不到**。
> - 同理，**只搜 `Godfather`（首字母大写）也返回不了结果** —— 因为**倒排索引里存的是小写 `godfather`**。

**什么时候仍可在 text 字段上跑 term-level 查询？（p343）**

- **不建议在长文本字段上跑**。
- **若文本是"枚举式"的**（**星期几、电影分级、性别**等），**可以用**。
  - 例：索引 `Male` / `Female` 这类 gender 值时，**term-level 查询必须用 `male` / `female`** 才能返回结果 —— **因为索引期 standard analyzer 把它们小写化了**。
- **要点：term-level 查询搜索的是精确的词（exact words）。**

> [!abstract] ES 暴露的 term-level 查询清单（p343，原样保留）
> **`term`、`terms`、`IDs`、`fuzzy`、`exists`、`range`** 等。
>
> ⚠️ 原书把 "**IDs**"（`ids`）写成了复数大写 IDs；ES 中实际查询名是 **`ids`**。

> [!note] 本章数据（p343 NOTE 框）
> **上一章已经索引了 movies 示例数据，本章所有查询都基于那份数据。** 本章源码也提供了索引 movies mapping 与示例数据的步骤。

#### 9.2 Term queries（p344）

> **term 查询取回与给定字段精确匹配的文档。该字段不被分析，而是直接与索引期原样存入倒排索引的值比对。**

**Listing 9.1（p344，原样保留）：按分级取电影**

```json
GET movies/_search
{
  "query": {
    "term": { #A
      "certificate": "R"
    }
  }
}
```

`#A: The term query declaration`

- **查询名（`term`）标识我们将执行 term-level 搜索**；该对象**期待字段（此处为 `certificate`）与搜索值**。
- **`certificate` 是 keyword 数据类型** → 索引期**值 `R` 没有被任何分析器处理**（实际上是 keyword analyzer，它不改大小写）→ **原样存储**。
- **运行结果：取回所有 R 级电影（示例数据集中有 14 部是 R 级）。**

##### 9.2.1 Term queries on text fields（p344）

> [!question] 自测：把 `"certificate": "R"` 改成小写 `"r"`，会怎样？
> **查询没有任何结果。** 原因是什么？

| 环节 | 发生了什么 |
|---|---|
| **索引** | `certificate` 是 **keyword 类型** → **从不经过分析过程** → 值 `R` **既不被 tokenize 也不过 filter** → **原样插入倒排索引** |
| **检索** | **term 查询同样不被分析** —— 不像 standard tokenizer 会把查询字段切成多个 token 并小写化，**查询字段保持原样** |
| **结论** | 用 **`R`** 就是 **`R`**（没有幕后的小写转换）；**搜小写的 `r` 时，倒排索引里是 `R` 不是 `r`，所以没有匹配、没有结果** |

> [!warning] 重要结论（p344-345）
> **term 查询不适合用于 text 字段。** 虽然没人拦着你用，**但它们本意是给 keyword、数值、日期这类非 text 字段用的。**
> **如果非要在 text 字段上用 term 查询，请确保该 text 字段存的是枚举式或常量式数据。**
> 例：**订单状态字段**取值为 **`CREATED`、`CANCELLED`、`FULFILLED`** —— 即使它是 text 字段，**也是 term 查询的好候选**。
> **反之，若 text 字段填的是非枚举式的非结构化文本，跑 term 查询就拿不到预期结果。**

##### 9.2.2 Example: Applying a term query on a movie's title（p345）

**Listing 9.2（p345，原样保留）：在 text 字段上跑 term-level 查询**

```json
GET movies/_search
{
  "query": {
    "term": {
      "title": "The Godfather"
    }
  }
}
```

**结果：没有任何结果**（对照图 9-1）。

| 尝试的搜索词 | 结果 | 原因 |
|---|---|---|
| **`"The Godfather"`** | **无结果** | 索引期被切成 `["the", "godfather"]` 两个小写 token，倒排索引里**不存在 `"The Godfather"` 这个整体** |
| **`"the godfather"`** | **无结果** | term 查询要匹配**精确值 `"the godfather"`**，但倒排索引里它是**被切分成 `the` 和 `godfather` 两个词存的** |
| **`"godfather"`** | **有结果** | 单词 `godfather` 在索引期被分析并插入了倒排索引 → **匹配成功** |

> [!tip] 要点复述（p345）
> **我们需要在非 text 字段上运行 term 查询。**
> **若要用 term 查询搜 text 字段，请确保该 text 字段的数据是枚举或常量形式。**

##### 9.2.3 Shortened term-level queries（p346）

> Listing 9.1 / 9.2 是 **term 查询的简写版本（shortened version）**。写起来方便，但值得看一眼**完整的原始版本**：

**Listing 9.3（p346，原样保留）：查询的完整版语法**

```json
GET movies/_search
{
  "query": {
    "term": {
      "certificate": {#A
        "value": "R",#B
        "boost": 2 #C
      }
    }
  }
}
```

`#A: The certificate field has values enclosed in an object` / `#B: The certificate’s search criteria` / `#C: In addition to the value, we can also provide other parameters like boost`

> [!note] 简写 vs 完整
> - 完整版：`certificate` **期待一个对象**，里面有 **`value`** 及其他参数；`value` 比字段**再往下多一层**。
> - 这个**被包起来的对象还能承载其他属性，例如 `boost`**。
> - **完整版有更多可加特性；简写版则非常直白，在查询简单、无需额外调参时被广泛使用。**
> - **全书基本都用简写版，除非要调其他参数。**

#### 9.3 Terms queries（p346）

> [!abstract] terms（注意是复数）查询
> **针对单个字段搜索多个条件** —— 可以把想搜的字段所有可能取值一股脑儿丢进去。
> 例：想搜**分级为 PG-13、15、18、R 的所有电影**。

**Listing 9.4（p347，原样保留）：在单字段上搜索多个条件**

```json
GET movies/_search
{
  "query": {
    "terms": { #A
      "certificate": ["PG-13","R"] #B
    }
  }
}
```

`#A: The terms query expects an array of search criteria.` / `#B: Multiple search criteria against a single field`

- **数组里的每个词都是精确匹配**；数组值会**逐个去已有文档中比对取回结果**。
- 上例结果 = **所有 PG-13 电影 + 所有 R 电影的组合**。

> [!warning] terms 数组有上限
> **可以在该数组里设置的 term 数量有上限 —— 多达 65,536 个 terms。**
> 想改这个上限（增大或减小），可以用**索引的动态属性设置 `index.max_terms_count`**：

**Listing 9.5（p347，原样保留）：重设最大 terms 数**

```json
PUT movies/_settings
{
  "index":{
    "max_terms_count":10
  }
}
```

> 该设置**限制用户不能在 terms 数组里放超过 10 个值**。
> **这是索引上的动态设置，可以在 live index 上随时改。**

##### 9.3.1 Terms lookup（p347）

> [!abstract] terms lookup 的核心想法
> **terms 数组不是由我们显式写死，而是从一篇已存在文档的字段值里读出来。**

**准备数据（p348）**

**Listing 9.6（p348，原样保留）：新建索引**

```json
PUT classic_movies
{
  "mappings": {
    "properties": {
      "title": { #A
        "type": "text"
      },
      "director": { #B
        "type": "keyword"
      }
    }
  }
}
```

`#A: The title field is a text field` / `#B: Declaring director field as keyword type`

> 这个索引没什么特别，**唯一值得注意的是把 `director` 声明为 keyword 类型 —— 没有更好的理由，只是为了避开复杂性。**

**Listing 9.7（p348，原样保留）：灌入几部电影（含两部 Steven Spielberg 的作品）**

```json
PUT classic_movies/_doc/1
{
  "title":"Jaws",
  "director":"Steven Spielberg"
}

PUT classic_movies/_doc/2
{
  "title":"Jaws II",
  "director":"Jeannot Szwarc"
}

PUT classic_movies/_doc/3
{
  "title":"Ready Player One",
  "director":"Steven Spielberg"
}
```

**Listing 9.8（p349，原样保留）：terms lookup 搜索**

```json
GET classic_movies/_search
{
  "query": {
    "terms": { #A
      "director": { #B
        "index":"classic_movies", #C
        "id":"3", #D
        "path":"director" #E
      }
    }
  }
}
```

| 注释 | 含义 |
|---|---|
| #A | terms 查询（**带个花样！**） |
| #B | **我们想针对其搜索的字段** |
| #C | **index** 表示文档所在索引名 |
| #D | 构成查询 terms 的**文档 ID** |
| #E | **path**：当前文档中要取值的字段 |

**解读（p349）**：

- 我们创建了一个 terms 查询，`director` 是"多个搜索词所针对的字段"。
- 通常我们会直接给一个含所有名字的数组；**但这里我们让查询去另一篇文档（id = 3）里查 `director` 的值**。
- **该 ID 为 3 的文档会从 `classic_movies` 索引中取出**（由 query 里的 `index` 字段指定）；**要取值的字段叫 `director`**，在代码中记为 **`path`**。
- **运行该查询会取回 Spielberg 执导的两部文档。**

> [!tip] terms lookup 的价值（p349）
> **它让查询基于"从另一篇文档取得的值"来构建，而不是基于查询里写死的一组值**，构造查询 terms 时**灵活性大得多**：**可以轻松把 index 换成任何其他索引去取文档**。
>
> **例**：有一个叫 **`movie_search_terms_index`** 的索引，里面有几篇"搜索词"文档（**文档 1 是 director 词表、文档 2 是 actors 词表**等）。
> **主查询可以引用 `movie_search_terms_index` 里那篇 director 词表文档** —— 这样**主查询可以是恒定的，而 lookup 文档可以随时更换**。

#### 9.4 IDs queries（p349）

> [!warning] ⚠️ 原书编号错误（如实标注）
> 原书把本节标题写成 **"9.1 IDs queries"**（与 9.1 Overview 重复），**按章节顺序应为 9.4**（9.3 之后）。笔记按 **9.4** 编号。
> 另：ES 中该查询的实际名称是 **`ids`**（原书写作 "IDs query"）。

> [!abstract] ids 查询
> **给定一组文档 ID，取回匹配的文档。** 是**一次性取多篇文档的更简单方式**。

**Listing 9.9（p350，原样保留）：用 ids 查询取多文档**

```json
GET movies/_search
{
  "query": {
    "ids": { #A
      "values": [10,4,6,8] #B
    }
  }
}
```

`#A The name of the query` / `#B Provides the document IDs as an array`

> **该查询返回对应 4 个 ID 的 4 篇文档。每个被索引的文档都有一个强制的 `_id` 字段。**

> [!note] 元数据字段不能出现在 mapping schema 里（p350 NOTE 框）
> **元数据字段（如 `_id`）不允许成为 schema 定义的一部分。**
> **`_id` 连同其他元数据字段如 `_source`、`_size`、`_routing` 等都属于"元数据字段包"，因此不允许出现在索引 mapping 的练习/定义中。**

**等价写法：用 terms 查询 + `_id` 字段（p350）**

**Listing 9.10（p350，原样保留）**

```json
GET movies/_search
{
  "query": {
    "terms": {
      "_id":[10,4,6,8]
    }
  }
}
```

#### 9.5 Exists queries（p350）

> [!abstract] 用途
> 有些项目里文档有**上百个字段**。**在响应里取回所有字段是浪费带宽**；**更好的做法是先预检该字段是否存在**。
> **`exists` 查询：若某字段存在，就取回这些文档。**

**Listing 9.11（p351，原样保留）：用 exists 查询检查字段是否存在**

```json
GET movies/_search
{
  "query": {
    "exists": {#A
      "field": "title" #B
    }
  }
}
```

`#A Defines the query type as exists` / `#B Provides the field that we want to check in the document`

> **若字段不存在，结果返回一个空的 hits 数组（`hits[]`）。**（可以拿一个不存在的字段如 `title2` 试试。）

##### 9.5.1 Non existent field check（p351）

> [!abstract] 反向用法
> **取回所有"没有某个字段"的文档。**
> 例：**取回所有未被归类为 confidential 的文档**（假设机密文档会多一个字段 `confidential: true`）。

**Listing 9.12（p351-352，原样保留）：查找非机密文档**

```json
PUT top_secret_files/_doc/1 #A
{
  "code":"Flying Bird",
  "confidential":true
}

PUT top_secret_files/_doc/2 #A
{
  "code":"Cold Rock"
}
GET top_secret_files/_search #B
{
  "query": {
    "bool": {
      "must_not": [{
          "exists": {
            "field": "confidential"
          }
        }
      ]
    }
  }
}
```

`#A Adds two documents, one with a flag that says confidential` / `#B Writes a compound query, fetching documents without a confidential field`

> 往 `top_secret_files` 索引加两篇文档，**其中一篇多一个 `confidential` 字段**；
> 然后**在 bool 查询的 `must_not` 子句里写一个 exists 查询**，取回**所有未被归类为 confidential 的文档**。
> **复合查询将在 Chapter 11: Advanced search 讲解。**

#### 9.6 Range queries（p352）

> [!abstract] 用途
> 经常需要**落在某个区间内的一组数据**：**在某些日期之间延误的航班、某天的利润销售额、班上平均身高的学生**等 → 用 **range 查询**。
> **range 查询返回字段落在某区间内的文档，接受该字段的下界与上界。**

**Listing 9.13（p352，原样保留）：取回评分在 9.0~9.5 之间的电影**

```json
GET movies/_search
{
  "query": {
    "range": {
      "rating": {
        "gte": 9.0,
        "lte": 9.5
      }
    }
  }
}
```

**Table 9.1（p352）：range 查询中的操作符**

| Operator | Meaning |
|---|---|
| **`gt`** | Greater than（大于） |
| **`gte`** | Greater than or equal to（大于等于） |
| **`lt`** | Less than（小于） |
| **`lte`** | Less than or equal to（小于等于） |

**Listing 9.14（p353，原样保留）：取 1970 年之后的所有电影（并按上映日期升序排序）**

```json
GET movies/_search
{
  "query": {
    "range": {
      "release_date": {
        "gte": "01-01-1970"
      }
    }
  },
  "sort": [
    {
      "release_date": {
        "order": "asc"
      }
    }
  ]
}
```

- `release_date` 用 **`gte`** 操作符给出搜索需求（此例是 1970 年）。
- 同时用 **`sort`** 属性**按上映日期升序排序** → **结果从最老到最新**。
- ⚠️ 日期格式 **`01-01-1970`** 与第 8 章 mapping 中声明的 **`dd-MM-yyyy`** 一致。

##### 9.6.1 Range queries with date math（p353）

> [!warning] ⚠️ 原书笔误：本节标题与正文多处写的是 "**data math**"（数据的数学），正确应为 **date math（日期运算）**。笔记按 **date math** 理解并标注。

**可以问引擎的问题（p353，原文三例）**：

- 取**两天前**的图书销量（当前日期减两天）；
- 查**最近 10 分钟**内的 access denied 错误（当前时间减 10 分钟）；
- 取**去年**某个搜索条件的推文。

> [!abstract] date math 表达式规则（p353）
> **表达式 = 锚定日期（anchor date） + `||` + 要加/减的时间量**
> - **第一部分 `01-01-2022` 叫 anchor date（锚定日期）**；
> - **`||` 表示锚定日期将被加/减若干时间单位（分钟、秒、年、日等）**。
>
> 例：**`01-01-2022||+2d`** = 取 2022 年 1 月 1 日之后两天的电影。

**Listing 9.15（p354，原样保留）：取两天前上映的电影**

```json
GET movies/_search
{
  "query": {
    "range": {
      "release_date": {
        "lte": "01-03-2022||-2d" #A
      }
    }
  }
}
```

`#A The anchor date followed by || minus two days`

> 作者写作时的"今天"是 **01-03-2022**（即 2022 年 3 月 1 日，符合 `dd-MM-yyyy`）。

**Listing 9.16（p354，原样保留）：用 `now` 取去年的电影**

```json
GET movies/_search
{
  "query": {
    "range": {
      "release_date": {
        "lte": "now-1y" #A
      }
    }
  }
}
```

`#A Fetches all the movies from last year: the current date (represented as now) minus one year`

> [!tip] 时间单位字典（p354）
> ES 提供了一套字母表示时间单位：**`y` 年、`M` 月、`w` 周、`d` 天、`h` 小时、`m` 分钟、`s` 秒**等。
> **操作日期的选项非常多，建议查阅官方文档。**
> ⚠️ 原书笔误：`M for **moths**`（应为 months）。

#### 9.7 Wildcard queries（p354）

> [!abstract] 用途
> **让你搜索带缺失字符、后缀、前缀的词。**
> 例：**所有以 `father` 或 `god` 结尾的电影标题**，甚至**缺一个字符的 `god?ather`**。

**通配符字符表（p355）**

| Character | Description |
|---|---|
| **`*`（asterisk，星号）** | **匹配零个或多个字符** |
| **`?`（question mark，问号）** | **匹配单个字符** |

**Listing 9.17（p355，原样保留）：wildcard 搜索实战**

```json
GET movies/_search
{
  "query": {
    "wildcard": { #A
      "title": {
        "value": "god*" #B
      }
    }
  }
}
```

`#A The wildcard query type` / `#B Searches the value with a wildcard`

> **应看到 3 部电影返回（Godfather、Godfather II、City of God）。**
> 当然，**任何以 god 为前缀的标题（Godzilla、God's Waiting List 等）都可能被取回。**

> [!note] Wildcard queries on text fields（p355 NOTE 框）
> Listing 9.17 是在 **`title`（text 类型）**字段上跑的。**因为 term-level 查询不被分析，所以用小写的 `god`。**
> `title` 是用 standard analyzer 索引的，**默认已把单词小写化**。
> **若想在 keyword 字段上跑，把 `title` 换成 `title.original`（在 movies schema 里定义为 keyword），并用值 `"The God*"`。**
> **但如果把 `"The God*"` 里的 "The" 去掉再跑，就找不到任何结果** —— 因为 **`title.original` 是 keyword 类型，值在索引期原样持久化，未经任何文本分析**。
>
> ⚠️ 原书笔误：NOTE 里说 "We run the query in **listing 9.15**"，实际应为 **Listing 9.17**。

**Listing 9.18（p356，原样保留）：在词中间放通配符 + 高亮**

```json
GET movies/_search
{
  "_source": false,
  "query": {
    "wildcard": {
      "title": {
        "value": "g*d" #A
      }
    }
  },
  "highlight": { #B
    "fields": {
      "title": {}
    }
  }
}
```

`#A The wildcard in between the letters of a word` / `#B The highlight block to let us visualize the results`

**输出（p356，原样保留）**：

```
"title": [ "The <em>Good</em>, the Bad and the Ugly" ]
"title": [ "City of <em>God</em>"]
```

> **`g*d` 从我们的片库里取出 2 部电影**：*The Good, the Bad and the Ugly* 与 *City of God*。
> **想在返回文档里看清匹配位置，可以用高亮（上一章讲过）。**

> [!tip] `?` 的用法（p356）
> **`?` 只在想匹配一个字符时用**：`"go?ather"` 搜所有第三个字符为通配符位置的词。
> **也可以连用多个 `?`**，例如 **`"g???ather"`**。

##### 9.7.1 Expensive queries（p356）

> [!warning] 昂贵查询清单（p356，原样保留）
> **有一些查询由于实现方式的原因，引擎跑起来可能很昂贵。wildcard 查询是其中之一。**
> **其他的还有：range、prefix、fuzzy、regex、join 查询，以及其他一些。**
> **偶尔用一次可能不影响服务端性能，但过度使用这些昂贵查询可能会动摇集群稳定性，导致糟糕的用户体验。**

**开关（p356-357）**：ES 默认**允许**执行这些昂贵查询（**把斟酌权留给我们**）；若要**彻底禁止**在集群上执行，**可以关掉一个设置：把 `allow_expensive_queries` 属性设为 `false`**，且要**设在集群设置（cluster settings）上**：

**Listing 9.19（p357，原样保留）：关闭昂贵查询设置**

```json
PUT _cluster/settings
{
  "transient": {
    "search.allow_expensive_queries": "false"
  }
}
```

> **关掉 `allow_expensive_queries` 就是在保护集群免于过载。**
> **但注意：一旦设为 false，被列为昂贵查询的 wildcard 查询就不会被执行**，尝试执行会得到如下错误（p357，原样保留）：

```
"reason" : "[wildcard] queries cannot be executed when 'search.allow_expensive_queries' is
set to false."
```

#### 9.8 Prefix queries（p357）

> [!abstract] 用途
> **用前缀查词**：**`Leo` → Leonardo**；**`Mar` → Marlon Brando / Mark Hamill / Martin Balsam**。
> **prefix 查询取回匹配单词开头部分（前缀）的记录。**

**Listing 9.20（p357，原样保留）：使用 prefix 查询**

```json
GET movies/_search
{
  "query": {
    "prefix": { #A
      "actors.original": {
        "value": "Mar" #B
      }
    }
  }
}
```

`#A Specifies the prefix type query` / `#B Queries for the words that start with Mar`

> **该查询取回 3 部电影（Marlon、Mark、Martin）。**
> **注意：我们是在 `actors.original` 字段上跑的，它是 keyword 数据类型。**

> [!note] Prefix query is an expensive query（p357 NOTE 框）
> **prefix 查询也是一种昂贵查询，有时会动摇集群稳定性。**
> **防止集群过载的措施见 9.7.1；给 prefix 查询加速见 9.8.2**（⚠️ 原书此处引用 "section 9.8.2"，但**实际加速小节编号是 9.8.1**）。

**Listing 9.21（p358，原样保留）：prefix 查询的简写版**

```json
GET movies/_search
{
  "query": {
    "prefix": {
      "actors.original":  "Leo"
    }
  }
}
```

> **不必在字段块层级写含 `value` 的对象**，可以像上面这样写简写版以求简洁。

**Listing 9.22（p358，原样保留）：带高亮的 prefix 搜索**

```json
GET movies/_search
{
  "_source": false,
  "query": {
    "prefix": {
      "actors.original": {
        "value": "Mar"
      }
    }
  },
  "highlight": { #A
    "fields": {
      "actors.original": {}
    }
  }
}
```

`#A Highlights the matched actors in the results`

**输出（p359，原样保留）**：

```json
"hits" : [{
   ..
   "highlight" : {
     "actors.original" : ["<em>Marlon Brando</em>"]
   }
 },
 {
   ..
   "highlight" : {
     "actors.original" : ["<em>Martin Balsam</em>"]
   }
 },
 {
   ..
   "highlight" : {
     "actors.original" : ["<em>Mark Hamill</em>"]
   }
 }]
```

##### 9.8.1 Speeding up prefix queries（p358）

> [!question] 为什么 prefix 查询慢？
> **因为引擎必须基于前缀（任意字母词）推导结果**，所以 **prefix 查询跑起来慢**。

**加速机制：字段上的 `index_prefixes` 参数**

**Listing 9.23（p359，原样保留）：带 `index_prefixes` 参数的新索引**

```json
PUT boxoffice_hit_movies #A
{
  "mappings": {
    "properties": {
      "title":{
        "type": "text",
        "index_prefixes":{} #B
      }
    }
  }
}
```

`#A: Creates a new index with just one property, title` / `#B: Sets the index_prefixes parameter on the title field`

> **`index_prefixes` 告诉引擎：索引过程中就该创建该字段的预建前缀（prebuilt prefixes）并存储这些值。**

```json
PUT boxoffice_hit_movies/_doc/1
{
  "title":"Gladiator"
}
```

> [!note] 默认前缀长度（p360）
> 因为 Listing 9.23 在 `title` 上设了 `index_prefixes`，**ES 会索引最小 2 个字符、最大 5 个字符的前缀（默认）**。
> 这样再跑 prefix 查询时，**不需要临时计算前缀，直接从存储里取**。

**Listing 9.24（p360，原样保留）：自定义 `index_prefixes` 字符长度**

```json
PUT boxoffice_hit_movies_custom_prefix_sizes
{
  "mappings": {
    "properties": {
      "title":{
        "type": "text",
        "index_prefixes":{
          "min_chars":4,  #A
          "max_chars":10  #B
        }
      }
    }
  }
}
```

`#A: Sets the minimum number of characters for the prefix` / `#B: Sets the maximum number of characters for the prefix`

> [!warning] 取值约束（p360，原样保留）
> **`min_chars` 必须大于 0；`max_chars` 应小于 20 个字符。**

#### 9.9 Fuzzy queries（p360）

> [!abstract] fuzziness（模糊性）
> **搜索时拼写错误很常见** —— 例：想搜 **drama** 却输成 **rama**。
> **搜索可以纠正这个查询并返回 drama 电影，而不是失败。**
> 这类查询背后的原理叫 **fuzziness**，ES 用 **fuzzy 查询来宽恕拼写错误**。

> [!abstract] Levenshtein 编辑距离
> **Fuzziness 是基于 Levenshtein distance 算法（又称 edit distance，编辑距离）搜索相似 term 的过程。**
> **Levenshtein 距离 = 为取回相似词需要替换（swapped）的字符数。**
> 例：**fuzziness（编辑距离）设为 1 时，搜 `cake` 能取回 `take`、`bake`、`lake`、`make` 等。**

**Listing 9.25（p361，原样保留）：fuzzy 查询实战（rama → drama）**

```json
GET movies/
_search
{
  "query": {
    "fuzzy": {
      "genre": {
        "value": "rama",
        "fuzziness": 1
      }
    }
  },
  "highlight": {
    "fields": {
      "genre": {}
    }
  }
}
```

> **本例用编辑距离 1（一个字符）取回相似词。**
> **也可以试从词中间去掉一个字符，如 `dama` 或 `dram`** —— **在 fuzziness=1 时都能正向返回。**

**Listing 9.26（p361，原样保留）：缺两个字母时用 fuzziness=2**

```json
GET movies/_search
{
  "query": {
    "fuzzy": {
      "genre": {
        "value": "ama", #A
        "fuzziness": 2 #B
      }
    }
  }
}
```

`#A: A word with missing letters` / `#B: Setting fuzziness to 2 is to forgive two letter substitutions/modifications`

> ⚠️ 原书说明：**若只掉一个字母（如 `"ama"` 配 fuzziness=1），Listing 9.25 不返回任何结果** —— 因为**缺两个字母，需要把编辑距离设为 2**。

> [!warning] 手写 fuzziness 的尴尬（p361）
> **有时你并不知道用户是打错了一个字母还是几个字母**，手写 fuzziness 很笨拙。
> 因此 **ES 提供了 fuzziness 的默认设置：`AUTO`** —— **若未提供 `fuzziness` 属性，就假定为 `AUTO`**。
> **`AUTO` 会依据单词长度推导编辑距离**：

**Table 9.2（p362）：Using the AUTO fuzziness setting**

| Word length in characters | Fuzziness (edit distance) | Explanation |
|---|---|---|
| **0 to 2** | **0** | **单词短于两个字符时不应用 fuzziness** —— 意味着**拼错的词无法被纠正** |
| **3 to 5** | **1** | **单词长度在 3~5 个字符之间时，应用编辑距离 1** |
| **More than 5** | **2** | **单词长度超过 5 个字符时，应用编辑距离 2** |

> [!tip] 建议（p362）
> **除非你确切知道手头的用例，否则 fuzziness 属性最好保持默认的 `AUTO`。**

> [!note] Fuzzy vs wildcard query（p362 NOTE 框）
> **与 wildcard 查询使用 `*`、`?` 这类通配符操作符不同，fuzzy 查询不使用操作符，而是用 Levenshtein 编辑距离算法去取回相似词。**

> [!note] 章节收尾（p362）
> **term-level 搜索帮我们在结构化数据里找答案；但搜索引擎的真正威力在于搜索非结构化数据。**
> **在 ES 中，非结构化数据关联的是 full-text searching —— 搜索 text 字段并产出带相关性分数的结果。下一章详解 full-text 查询。**

#### 9.10 小结（p362-363）

- **Term-level 搜索作用于更严格的数据上，例如数字、keyword、Boolean 和日期。**
- **Term-level 搜索产生二元结果：要么有结果，要么没有。不存在"可能匹配"的场景。**
- **Term-level 查询不被分析 —— 这意味着当它们作用在"索引期经历过文本分析的 text 字段"上时，可能产出错误结果或没有结果。**
- **term-level 搜索查询有很多种：`term`、`terms`、`prefix`、`range`、`fuzzy` 以及其他几种。**
- **`term` 查询针对单个字段搜索单个 term；`terms`（复数）查询针对单个字段搜索多个值。**
- **Range 查询帮你在设定的上下界内搜索数据，例如"搜索上个月发生在伦敦的犯罪案件"。**
- **Wildcard 查询使用 `*` 或 `?` 操作符取回结果。**
- **Fuzziness 是运用 Levenshtein 编辑距离来取回外形相似的词（即宽恕拼写错误）的机制。ES 用 fuzzy 查询来支持用户拼写的不一致。**
- **Prefix 查询帮你根据前缀取回结果（无需指定通配符操作符）。由于 prefix 操作在 live index 上执行代价高昂，我们可以让 ES 在索引期就预生成（pro-create）这些前缀，避免在运行期查询阶段再去现找。**

---

##### A.1.5 Installing via Docker（p369）

Docker 路线有两条：**直接用镜像** 与 **docker compose**。

**USING THE DOCKER IMAGE**（⚠️ 原书小标题写作 "USING THE DOCKER **MAGE**"，缺 I，属笔误）

```bash
docker pull docker.elastic.co/elasticsearch/elasticsearch:7.14.0
docker run -p 9200:9200 -p 9300:9300 -e "discovery.type=single-node" \
  docker.elastic.co/elasticsearch/elasticsearch:7.14.0
```

| 步骤 | 说明 |
|---|---|
| 1. pull | 从 `docker.elastic.co` 拉取镜像（**基于 centOS**）到本地 |
| 2. run | `-p 9200` 暴露 REST 端口、`-p 9300` 暴露节点间通信端口；`-e "discovery.type=single-node"` 让节点**不再走集群发现流程直接单点启动** |
| 3. 验证 | 浏览器访问 `http://localhost:9200` 或 `curl` |

**USING THE DOCKER COMPOSE**：书中仓库的 `docker` 目录下有若干 docker 文件，按其步骤一次拉起 ES + Kibana。

##### A.1.6 Testing the Server（p369）

> [!abstract] `_cat` API 是什么
> **`_cat`（compact and aligned text）API**：JSON 对机器友好、对人**不友好**，`_cat` 就是为此设计的——**输出列对齐的表格（tabular / columnar）格式**，**不是给程序消费的，是给人看的**。

```bash
curl 'localhost:9200/_cat'
```

- 返回**三打以上（over three dozen）**端点，原书节选：

```
/_cat/shards
/_cat/shards/{index}
/_cat/nodes
/_cat/indices
/_cat/indices/{index}
/_cat/count
/_cat/count/{index}
/_cat/health
/_cat/aliases
...
```

**查集群健康度**：`curl 'localhost:9200/_cat/health'`

```
1615669944 21:12:24 elasticsearch yellow 1 1 1 1 0 0 1 0 - 50.0%
```

> [!warning] 没有表头就别猜列顺序
> 默认输出**没有列标题**。必须加 **`?v`（verbose）** 才有表头：
> `curl 'localhost:9200/_cat/health?v'`
> ```
> epoch  timestamp cluster  status node.total node.data shards pri relo init unassign pending_tasks max_task_wait_time active_shards_percent
> 1615669875 21:11:15  elasticsearch yellow  1  1  1   1    0 0  1 0  -  50.0%
> ```
> 核心两列：**第 3 列 = 集群名**（默认 `elasticsearch`）、**第 4 列 = 集群状态**（此处 `yellow`）。
> ⚠️ 原书笔误：`the rsponse on the browser`（response 拼错）。

> [!note] 为什么单节点集群是 yellow
> `active_shards_percent = 50.0%` —— 默认副本数 `number_of_replicas = 1`，**单节点上副本分片无法分配**（不能和主分片同一节点），所以一半分片未分配 → **yellow（主分片全在，副本不全）**。这是新手最常见的"我的集群不健康"来源。

##### A.2 Working with Kibana（p370）

Kibana 安装路径与 ES 完全一致。⚠️ 原书笔误：`Elaticsearch`。

##### A.2.1 Installing the Binary for Windows（p370）

1. 访问 **https://elastic.co/downloads/kibana** 下载对应 OS 的二进制（**写作时最新版 7.14**）；
2. 解压到安装目录。

##### A.2.2 Kibana on Windows OS（p371）

```bat
# Change to the bin directory of the installation
cmd:>cd <KIBANA_INSTALL_DIR>\bin
# Start the Kibana dashboard by executing the script:
cmd:>kibana.bat
```

**启动日志（原样保留）**：

```
log [23:17:16.853] [info][status][plugin:elasticsearch@7.14.0] Status changed from yellow to green - Ready
log [23:17:16.980] [info][listening] Server running at http://localhost:5601
log  [23:17:16.987] [info][server][Kibana][http] http server running at http://localhost:5601
```

> [!warning] 启动顺序不能反
> **Kibana 启动时会去找一个 Elasticsearch 实例来连接** —— 所以**必须保持前面启动的 ES 窗口继续运行**。日志里 `Status changed from yellow to green - Ready` 正是指"与 ES 的连接就绪"。
> 默认端口 **5601**，浏览器访问 `http://localhost:5601`。

##### A.2.3 Installing on MacOS（p371）

```bash
# Change to the bin directory of the installation
$>cd <KIBANA_INSTALL_DIR>/bin
# Start the Kibana dashboard by executing the script:
$>./kibana
```

- 下载 macOS 的 Kibana 归档并 `unzip`/解 tar 到安装目录，执行 shell 脚本即启动，默认端口 **5601**，日志与 Windows 完全一致。
- ⚠️ 原书此处引用 **"Figure XX: Kibana Home Page"** —— **图号未定稿**（占位符），与 p368 的 "Figure X" 同类问题。

##### A.2.4 Installing via Docker（p372）

```bash
docker pull docker.elastic.co/elasticsearch/elasticsearch:7.14.0
docker run --name es01-test --net elastic -p 9200:9200 -p 9300:9300 -e "discovery.type=single-node" docker.elastic.co/elasticsearch/elasticsearch:7.14.0
```

> [!warning] ⚠️ 原文此处存在明显笔误/矛盾（如实标注，未替原书圆场）
> 1. 小标题写作 "USING THE DOCKER **MAGE**"（应为 IMAGE）。
> 2. 正文说 "we pull the **Kibana's** image"，但给出的两条命令**拉取/运行的都是 `elasticsearch:7.14.0` 镜像** —— **应为 `kibana` 镜像**。
> 3. 命令映射的是 **9200/9300**，正文却说 "This command will start the Webserver on port **5601**" —— **端口描述与实际命令不符**（Kibana 应为 `-p 5601:5601`）。
> 4. 紧接着访问 `http://localhost:5601` 看 Web 应用。
> **结论：这一小节的命令需以官方 Kibana Docker 文档为准，不可直接照抄。**

> [!info] 至此环境就绪
> **"Beautiful, we have both Elasticsearch and Kibana up and running, so all the required setup is ready."**
> 附录 A 结束，正文从第 10 章（p373）继续。

---

## 第六篇 全文搜索与复合查询（第 10-12 章）

### 第 10 章 Full-text searches（p373）

> [!abstract] 本章主线
> 第 9 章讲的是 **term-level 搜索**（面向**结构化数据**、**不分析**、**不评分**）；第 10 章转向 **full-text 搜索**（面向**非结构化文本**、**要分析**、**要算 相关性评分**）。
> 一句话定位：**全文搜索的全部意义在于相关性（relevancy）** —— 搜 "Java" 时，你不应该拿到印尼的爪哇岛，也不应该拿到爪哇咖啡。

> [!tip] 本章考点
> ① **precision / recall** 的定义与公式，以及为什么二者**此消彼长**；② `match_all` / `match_none` / `match` / `match_phrase` / `match_phrase_prefix` / `multi_match` 六兄弟的区别与参数（`operator`、`minimum_should_match`、`fuzziness`、`slop`、`tie_breaker`、`boost`）；③ `multi_match` 在底层被**重写成 `dis_max`**；④ `query_string`（严格）vs `simple_query_string`（宽松）。

#### 10.1 Overview（p374）

相关性由两个度量决定：**precision（精确率）** 与 **recall（召回率）**。

##### 10.1.1 Precision（p374）

**定义**：返回结果中**相关文档占全部返回文档的百分比**。

| 概念 | 含义 |
|---|---|
| **true positive** | 返回了、且确实相关（例子里搜出来的是真电视） |
| **false positive** | 返回了、但不相关（例子里的 **4K 相机、投影仪** —— LG 也产这些） |

例子：搜「LG 的 4K 电视」返回 **10 条**，其中 **6 条是电视**：

$$\text{precision} = \frac{6}{10} \times 100\% = 60\%$$

> [!info] 建议复习原书图表：第 374 页 - 图 10-1「A precision example in action」
> 一句话概括：结果集里**混进了相机和投影仪这类 false positive**；核心结论是 **precision 只关心"返回的那批里有多少是对的"**，公式分母是 **TVs + 其他产品**。

##### 10.1.2 Recall（p375）

**定义**：**被检索出来的相关文档** 占 **语料中全部相关文档** 的百分比。

| 概念 | 含义 |
|---|---|
| **true positive** | 返回了、且相关 |
| **false negative** | **应该返回却被漏掉的相关文档**（那 3 台没被返回的电视） |
| **true negative** | 确实不相关、也没被返回（相机、投影仪） |

$$\text{recall} = \frac{6}{6+3} \times 100\% = 66.6\%$$

> [!info] 建议复习原书图表：第 375 页 - 图 10-2「The recall measure in action」/ 第 376 页 - 图 10-3、图 10-4
> - 图 10-2：三台电视"掉进了搜索桶却没被返回" → **false negative**。
> - 图 10-3：**precision 越高，返回结果越少；牺牲 precision 则 recall 捞回更多文档** —— 二者**始终互相拉扯（inversely proportional）**。
> - 图 10-4：公式汇总 —— $\text{precision}=\frac{\text{相关且已检索}}{\text{结果集中的文档}}$，$\text{recall}=\frac{\text{相关且已检索}}{\text{语料中的相关文档}}$。

> [!note] 关键结论
> 理想是 precision 与 recall 都完美（不漏不杂），但**几乎不可能**，因为二者**反相关**。
> 调节手段：**match 查询 + filter + boost** 可以微调二者的平衡。本章不直接调这些参数，而是通过**换查询类型**观察结果如何变化。
> 延伸阅读（原书给出）：Google for Developers 的 precision/recall 文章 http://mng.bz/a1eo

#### 10.2 Sample data（p377）

- 本章数据：一个虚构书店，**50 本技术书**，索引名 **`books`**，用 **`_bulk` API** 灌入；
- **不改动 mapping**（用动态映射直接索引）；
- 数据地址 http://mng.bz/zX2g ，索引脚本 http://mng.bz/0KzW 。

#### 10.3 The match_all query（p377）

##### 10.3.1 Building the match_all query（p377）

```json
GET books/_search
{
  "query": {
    "match_all": { }
  }
}
```

- 返回索引中**全部**文档；**每本书默认得分 `_score = 1.0`**（响应里 `max_score : 1.0`）。
- 因为是"全返回"，**它是 100% recall 的完美搭档**。

**加 boost**（Listing 10.2）：

```json
GET books/_search
{
  "query": {
    "match_all": {
      "boost": 2
    }
  }
}
```

##### 10.3.2 Short form of a match_all query（p378）

```json
GET books/_search
```

> [!note] 不写 body 就是 match_all
> 请求体是**冗余的**。**不提供 body 时，ES 在幕后执行一个默认 boost = 1 的 `match_all`**。除非你要改 boost，否则直接 `GET <index>/_search` 即可。

#### 10.4 The match_none query（p378）

```json
GET books/_search
{
  "query": {
    "match_none": {}
  }
}
```

| 用途 | 说明 |
|---|---|
| 语义 | `match_all` 的反面 —— **一条结果都不返回** |
| 真实场景 | **按外部逻辑条件性屏蔽全部文档**。例如管理员在维护/升级期间"锁库"，希望所有搜索**返回空结果**而不是返回错数据 |

```json
{
  "query": {
    "bool": {
      "must": [{
          "match_none": {}
        }
      ]
    }
  }
}
```

> [!tip] 设计启示
> 把 `match_none` 塞进 `bool.must`，等于给应用加了一个**"一键静默"开关**：业务代码里满足条件就插入，无需改动其它查询逻辑。

#### 10.5 The match query（p379）

> [!note] 地位
> **`match` 是最常用、最强大的全文查询**；本章大部分篇幅都给它。日常用的查询"**以某种形式看基本都是 match 查询**"。

##### 10.5.1 Format of a match query（p379）

**短形式**：

```json
GET books/_search
{
  "query": {
    "match": {
      "FIELD": "SEARCH TEXT"
    }
  }
}
```

**全形式**（`FIELD` 展开为对象，可带参数）：

```json
GET books/_search
{
  "query": {
    "match": {
      "FIELD": {
        "query":"<SEARCH TEXT>",
        "<parameter>":"<MY_PARAM>",
     }
    }
  }
}
```

- 可选参数包括 **`analyzer`、`operator`、`prefix_length`、`fuzziness`** 等。
- **跨索引搜索**：URL 里逗号分隔，支持通配符：

```json
GET new_books,classics,top_sellers, crime* /_search
{
  ...
}
```

> [!warning] 漏写索引 = 搜全集群
> **如果请求里省略索引，`GET _search { ... }` 会搜索集群里的所有索引**。生产环境务必带上索引名或索引模式。

##### 10.5.2 Searching using a match query（p380）

```json
GET books/_search
{
  "query": {
    "match": {
      "title": "Java"
    }
  }
}
```

##### 10.5.3 Analyzing match queries（p381）

| 对比 | term-level 查询（第 9 章） | `match` 查询（本章） |
|---|---|---|
| 是否被分析 | **不分析** | **分析** |
| 用的分析器 | — | **与索引期相同的分析器**（除非查询里显式指定别的 analyzer） |
| 大小写 | 原样匹配 | **standard analyzer 的 lowercase token filter 同样作用于搜索词** |

- 因此 `"title": "JAVA"` / `"java"` / `"jaVA"` 与 `"Java"` **返回结果完全相同** —— 索引期与查询期走同一套分析，才能对上 **倒排索引** 里的词项。

##### 10.5.4 Searching for multiple words（p381）

```json
GET books/_search
{
  "query": {
    "match": {
      "title": {
        "query": "Java Complete Guide"
      }
    }
  },
  "highlight": {
    "fields": {
      "title": {}
    }
  }
}
```

> [!warning] 反直觉：多词默认 OR，不是 AND
> ES 对多词 match **默认采用 OR 运算符**，把每个词**单独**匹配：先搜 "Java" 拿到一批，再搜 "Complete" 追加一批，再搜 "Guide"…… 结果里 **"Java" / "Complete" / "Guide" 及其任意组合**都会出现。
> 所以想精确找《Java Complete Guide》这本书时，**返回会比你预期的多**。

**显式 OR**（冗余写法）：

```json
"title": {
  "query": "Java Complete Guide",
  "operator": "OR"
}
```

**改成 AND**（必须三个词都命中）：

```json
"title": {
  "query": "Java Complete Guide",
  "operator": "AND"
}
```

本数据集中没有《Java Complete Guide》这本书 → **AND 版本返回 0 条**。

##### 10.5.5 Matching at least a few words（p382）

OR 太松、AND 太严 —— 用 **`minimum_should_match`** 折中：

```json
GET books/_search
{
  "query": {
    "match": {
      "title": {
        "query": "Java Complete Guide",
        "operator": "OR",
        "minimum_should_match": 2
      }
    }
  }
}
```

- 含义：**三个词里至少匹配 2 个**（Java+Guide 这类组合都能命中）。
- 此处的 `operator: OR` 是冗余的（默认就是 OR）。

> [!note] 等价关系（原书 NOTE）
> 把 `minimum_should_match` 设成 **3**（等于词数）**就等价于把 operator 改成 AND**。

##### 10.5.6 Fixing typos using the fuzziness keyword（p383）

- **fuzziness** 对输入串做字符级变换去"凑"索引中可能存在的串，底层用 **Levenshtein 距离（编辑距离）**算法纠错。
- 取值：**`0` / `1` / `2`** —— 分别表示允许 **0 / 1 / 2 次字符变更**（插入、删除、替换）；也可用 **`AUTO`** 让引擎自己决定。

```json
GET books/_search
{
  "query": {
    "match": {
      "title": {
        "query": "Kava",
        "fuzziness": 1
      }
    }
  }
}
```

- `fuzziness: 1` 会把一个字母替换成其它组合 → **"Kava" 能搜到 "Java"**。
- 详见 **10.12**（原书注：fuzziness 在 10.12 节展开）。

#### 10.6 The match_phrase query（p384）

**语义**：**精确匹配给定短语**，要求词**按给定顺序**出现。

```json
GET books/_search
{
  "query": {
    "match_phrase": {
      "synopsis": "book for every Java programmer"
    }
  }
}
```

- 本例只返回 **1 篇**文档（books 索引里只有一本书的 synopsis 含这个短语）。

> [!warning] 少一个词就 0 结果
> `match_phrase` 要求**逐词精确**。把 "book **for** every Java programmer" 里的 `for`（或 `every`）去掉再查，**一条都搜不到** —— "book Java programmer" 返回空。

**`slop` 参数救场**：允许忽略短语中间缺失的若干个词。

| slop | 含义 |
|---|---|
| **0（默认）** | 一个词都不放过 |
| 1 | 允许缺 1 个词 |
| 2 | 允许缺 2 个词 |

```json
GET books/_search
{
  "query": {
    "match_phrase": {
      "synopsis": {
       "query": "book every Java programmer",
       "slop": 1
      }
    }
  }
}
```

> [!note] 用 slop 必须写成"长形式"
> 一旦要用 `slop`，字段必须展开成对象，**同时提供 `query` 和 `slop`** 两个键。

#### 10.7 The match_phrase_prefix query（p385）

= `match_phrase` + **把短语最后一个词当前缀**匹配。

```json
GET books/_search
{
  "query": {
    "match_phrase_prefix": {
      "tags": {
        "query": "concepts and found"
      }
    }
  },
  "highlight": {
    "fields": {
      "tags": {}
    }
  }
}
```

- 前缀 `found` 可以匹配 **`foundation` / `founded`** …… 本例命中了 tags 里的 **"foundational"**。

```json
# Match phrase prefix
GET books/_search
{
  "query": {
    "match_phrase_prefix": {
      "tags": {
        "query": "concepts found",
        "slop":1
      }
    }
  }
}
```

- 词序依然重要；`slop: 1` 忽略掉中间那个 `and` → 命中 tags 为 **"Kotlin concepts and foundational APIs"** 的《Kotlin Programming》。

#### 10.8 The multi_match query（p386）

**语义**：跨**多个字段**搜同一个条件。

```json
GET books/_search
{
  "_source": false,
  "query": {
    "multi_match": {
      "query": "Java",
      "fields": [
        "title",
        "synopsis",
        "tags"
      ]
    }
  },
  "highlight": {
    "fields": {
      "title": {},
      "tags": {}
    }
  }
}
```

- `_source: false` **不在结果里回显源文档**，只留 highlight。
- 结果是各字段结果的**聚合**。

##### 10.8.1 Best fields（p387）

- **匹配到更多搜索词的字段得分更高**（搜 "Java Collections" 时，synopsis 里两个词都命中的文档 > 只命中一个的）。
- 命中全部条件的字段叫 **best fields**。
- **`multi_match` 默认类型就是 `best_fields`**（底层默认走它）。其它类型还有 `cross_fields`、`most_fields`、`phrase`、`phrase_prefix`。

```json
GET books/_search
{
  "_source": false,
  "query": {
    "multi_match": {
      "query": "Design Patterns",
      "type": "best_fields",
      "fields": ["title","synopsis"]
    }
  },
  "highlight": {
    "fields": {
      "tags": {},
      "title": {}
    }
  }
}
```

**真实得分对比（原样保留）**：

| 文档 | `_id` | `_score` | highlight |
|---|---|---|---|
| Head First **Design Patterns** | 10 | **6.9938974** | `Head First <em>Design</em> <em>Patterns</em>` |
| Head First Object-Oriented Analysis **Design** | 8 | **2.9220228** | `Head First Object-Oriented Analysis <em>Design</em>` |

> [!note] 结论
> `best_fields` 算法**给命中词最多的字段更高排名**，所以完整命中两个词的《Head First Design Patterns》分数是另一个的 **2.4 倍左右**。

##### 10.8.2 The dis_max query（p389）

> [!note] 核心机制
> **`multi_match` 在底层被 ES 重写（rewrite）成 disjunction max（`dis_max`）查询** —— 把每个字段拆成一个独立的 `match` 查询。

```json
GET books/_search
{
  "_source": false,
  "query": {
    "dis_max": {
      "queries": [
        {"match": {"title": "Design Patterns"}},
        {"match": {"synopsis": "Design Patterns"}}]
    }
  }
}
```

- `dis_max` 属于 **compound query（复合查询，包装其它查询）**，第 11 章详述。

##### 10.8.3 Tiebreakers（p389）

**问题**：各字段得分可能打平（tie）。**解法**：`tie_breaker`。

```json
GET books/_search
{
  "query": {
    "multi_match": {
      "query": "Design Patterns",
      "type": "best_fields",
      "fields": ["title","tags"],
      "tie_breaker": 0.9
    }
  }
}
```

**打分公式（原样保留）**：

```
Overall score = score of the best match field +
score of the other matching fields * tie_breaker
```

等价的 `dis_max` 写法（这就是 ES 幕后做的事）：

```json
GET books/_search
{
  "_source": false,
  "query": {
    "dis_max": {
      "queries": [
        {"match": {"title": "Design Patterns"}},
        {"match": {"synopsis": "Design Patterns"}}],
        "tie_breaker": 0.5
    }
  },
  "highlight": {
    "fields": {
      "title": {},
      "synopsis": {},
      "tags": {}
    }
  }
}
```

##### 10.8.4 Boosting individual fields（p390）

**场景**：用户只在搜索框里敲几个词，并**没有指定搜哪个字段**（就像在 Amazon 搜 "C# book"）。这时由我们决定**哪个字段更重要**。

```json
GET books/_search
{
  "query": {
    "multi_match": {
      "query": "C# Guide",
      "fields": ["title^2", "tags"]
    }
  }
}
```

- **`^` + 数字 = 字段加权**：`title^2` 表示 title 的重要性**翻倍**。
- 于是 "C# Guide" 出现在 **title** 里的文档，分数高于出现在 **tags** 里的。

> [!tip] 复习要点：字段名加权的写法
> 语法是 **字段名紧跟 `^` 再跟数字**（`title^2`），写在 `fields` 数组的字符串里，不是单独的参数对象。

**插叙：Query strings and KQL（p391）**

| 方式 | 形式 | 评价 |
|---|---|---|
| **URI search**（第 8 章） | 查询与参数拼在 **URL** 上 | 简单，但**条件一复杂就极易出错** |
| **KQL**（Kibana Discover 搜索框） | `title:Java and author :Bert and edition:2 and release_date>=2000-01-01` | 支持字段级搜索、逻辑运算、通配符、**自动补全与语法高亮**；底层原理就是 **URI request API** |
| **`query_string`** | 把同样逻辑**写进 Query DSL 的 request body** | **两全其美**：既像 URI 那样用逻辑运算符，又享受 Query DSL 的结构化 |

#### 10.9 The query_string query（p392）

**语义**：用 **AND / OR / NOT** 等逻辑运算符，以及 `>`、`<=`、`*` 等操作符构造查询 —— **把 URI search 的能力搬进 Query DSL 的 request body**。

```json
GET books/_search
{
  "query": {
    "query_string": {
      "query": "author:Bert AND edition:2 AND release_date>=2000-01-01"
    }
  }
}
```

| 特征 | 说明 |
|---|---|
| 语法 | **Query DSL**，GET 请求**带 body** |
| 条件写法 | **名值对**：`author` 是字段，`Bert` 是值；用运算符把字段串起来 |
| 等价 KQL | `title:Java and author :Bert and edition:2 and release_date>=2000-01-01` |

##### 10.9.1 Fields in a query_string query（p393）

**不指定字段 → 搜所有字段**：

```json
GET books/_search
{
  "query": {
    "query_string": {
      "query": "Patterns"
    }
  },
  "highlight": {
    "fields": {
      "title": {},
      "synopsis": {},
      "tags": {}
    }
  }
}
```

响应里**不同文档命中的字段不一样**（原样保留）：

```json
"highlight" : {
   "synopsis" : ["Head First Design <em>Patterns</em> is one of ..."],
     "title" : ["Head First Design <em>Patterns</em>"]
},
...
"highlight" : {
 "synopsis" : [ "create .. using modern application <em>patterns</em>"]
},
```

**显式指定 fields 数组**（帮引擎收窄范围）：

```json
GET books/_search
{
  "query": {
    "query_string": {
      "query": "Patterns",
      "fields": ["title","synopsis","tags"]
    }
  }
}
```

**不确定字段时用 `default_field`**（Listing 10.23）：

```json
GET books/_search
{
  "query": {
    "query_string": {
      "query": "Patterns",
      "default_field": "title"
    }
  }
}
```

> [!note] `fields` vs `default_field`
> **`fields` = 数组，搜多个字段**；**`default_field` = 单值，查询里没写字段时兜底用哪个字段**。两者不冲突，按需二选一。

##### 10.9.2 Default operators（p394）

- **默认是 OR**：搜 "Design Patterns"（两个词）会返回**两本**书（因为 `Design` **或** `Patterns` 命中即可），而不是唯一正确的《Head First Design Patterns》。
- 想要求两个词都出现 → 加 **`default_operator`**（Listing 10.24）：

```json
GET books/_search
{
  "query": {
    "query_string": {
      "query": "Design Patterns",
      "default_field": "title",
      "default_operator": "AND"
    }
  }
}
```

> [!warning] 参数名是 `default_operator`，不是 `operator`
> `match` 查询里叫 **`operator`**（10.5.4），`query_string` 里叫 **`default_operator`**（10.9.2）。两个名字别混。

##### 10.9.3 The query_string query with a phrase（p395）

**短语必须加引号，且 JSON 里引号要转义**。

```json
GET books/_search
{
  "query": {
    "query_string": {
      "query": "\"making the code better\"",
      "default_field": "synopsis"
    }
  }
}
```

- 命中《Effective Java》。

**缺词用 `phrase_slop`**（注意：这里是 `phrase_slop`，不是 `slop`）：

```json
GET books/_search
{
  "query": {
    "query_string": {
      "query": "\"making code better\"",
      "default_field": "synopsis",
      "phrase_slop": 1
    }
  }
}
```

- 短语少了 `the`，`phrase_slop: 1` 予以宽恕，仍然命中。

> [!warning] ⚠️ 原书章节引用前后不一致（如实标注）
> 1. **10.5.6** 说 fuzziness "we look at fuzziness further in **section 10.12**" —— 但 **10.12 实际是 `simple_query_string`**，fuzzy 查询在 **10.10**。
> 2. **10.9.3** 说 slop "discussed earlier in this chapter in **section 10.5.2**" —— 但 **10.5.2 是 "Searching using a match query"**，slop 实际在 **10.6（match_phrase）**。
> 3. **p396 页眉**写 "**10.11** Simple string queries"，**正文标题**却是 "**10.12** The simple_query_string query"。
> 均为原稿编号未对齐，**不要当成两个不同的知识点**。

#### 10.10 Fuzzy queries（p396）

**用法**：在查询条件后**加波浪号 `~` 后缀**即可开启模糊。

```json
GET books/_search
{
  "query": {
    "query_string": {
      "query": "Pattenrs~",
      "default_field": "title"
    }
  }
}
```

| 要点 | 说明 |
|---|---|
| **默认编辑距离** | **2** |
| 改距离 | 波浪号后跟数字：**`"Pattenrs~1"`** |
| **编辑距离定义** | 把一个字符串变换成另一个所需的**变更次数**（`cat` → `cap` 差一个字母 → 距离 **1**） |

**两种编辑距离算法（重点对比）**：

| 算法 | 支持的操作 | 用在哪 |
|---|---|---|
| **Levenshtein** | 插入、删除、替换（substitution） | **第 9 章 term-level 的 fuzzy 查询** |
| **Damerau–Levenshtein** | 上述全部 + **相邻字符换位（transposition）**，最大 2 个字符 | **全文上下文的 fuzzy 查询** |

> [!note] 记忆锚点（原书 NOTE）
> **Damerau–Levenshtein = Levenshtein + 相邻字符转置**。例子：`TB > BT > BAT`。
> 转置之所以重要，是因为**人类最常见的打字错误就是字母顺序打反**（`Pattenrs` 这种）。

#### 10.11 Simple string queries（p396）

- **`query_string` 对语法很严格（strict on syntax），输入出错不宽恕**。

```json
GET books/_search
{
  "query": {
    "query_string": {
      "query": "title:Java\""
    }
  }
}
```

**报错原文（原样保留）**：

```
"reason": "Cannot parse 'title:Java\"': Lexical error at line 1,
column 12. Encountered: <EOF> after : \"\""
```

> [!warning] query_string 会把解析异常直接抛给用户
> 这意味着**任何来自用户输入的非法字符都会变成 400 错误**。所以面向终端用户的搜索框**不该直接用 `query_string`**。

#### 10.12 The simple_query_string query（p397）

**语义**：`query_string` 的简化变体 —— **语法受限**，且**出错不报错**（静默返回空）。

```json
GET books/_search
{
  "query": {
    "simple_query_string": {
      "query": "Java + Cay"
    }
  }
}
```

- `+` 在这里是 **AND**：跨**所有**字段搜 "Java" 和 "Cay"。可用 `fields` 数组限定字段。

**Table 10.1：simple_query_string 支持的运算符（p397-398，原样保留）**

| Operator | Description |
|---|---|
| `\|` | OR |
| `+` | AND |
| `-` | NOT |
| `~` | Fuzzy query |
| `*` | Prefix query |
| `"` | Phrase query |

**同样的非法输入，simple_query_string 不报错**：

```json
GET books/_search
{
  "query": {
    "simple_query_string": {
      "query": "title:Java\""
    }
  }
}
```

- 结果：**不抛异常，只是没有文档返回**。

> [!note] 选型结论
> **内部/运维场景（语法可控）→ `query_string`**（报错能帮你发现语法问题）；
> **面向终端用户的搜索框（输入不可控）→ `simple_query_string`**（语法错误被引擎静默吞掉）。

#### Summary（p398-399）

> [!note] 第 10 章 8 条结论（原书 Summary，原样要点化）
> 1. **全文查询产出相关性** —— 命中并返回的文档都带有**正的相关性得分**。
> 2. ES 提供 **`_search` API** 用于查询。
> 3. 针对全文 + 相关性有多种 match 查询，**最常用的是 `match`**。
> 4. `match` 在 **text 字段**上搜，并用相关性算法打分。
> 5. **`match_all` 跨所有索引搜索，且不需要 body**。
> 6. 搜短语用 **`match_phrase`** 或其变体 **`match_phrase_prefix`**；二者都要求**按定义的词序**匹配；缺词时用 **`phrase_slop`**。
> 7. 跨多字段搜用 **`multi_match`**。
> 8. **`query_string`** 支持 AND/OR/NOT，**语法严格，出错抛异常**；想宽松就换 **`simple_query_string`** —— **所有语法错误都被引擎抑制**。

---

### 第 11 章 Compound queries（p400）

> [!abstract] 本章主线
> 第 9、10 章的 **leaf queries（叶子查询）**只能表达"单字段 / 简单条件"。真实需求往往是"**某作者写的 + 某时间段出版的 + 畅销书 + 4.5 分以上 + 特定页数**"这种**复合条件**。
> **compound queries（复合查询）= 把若干 leaf 查询包进条件子句与其它构造里**，从而支持：自定义打分、正向加权同时负向抑制、用脚本算分等。

> [!tip] 本章考点
> ① 五种复合查询的**分工**（表 11.1）；② `bool` 的**四个子句**（`must` / `must_not` / `should` / `filter`）中，**哪些算分、哪些不算分**；③ `constant_score` / `boosting`（`negative_boost`）/ `dis_max`（`tie_breaker`）/ `function_score`（`weight` / `random_score` / `field_value_factor` / `script_score`）各自的参数。

#### 11.1 Sample product data（p401）

本章数据集：**电器/电子产品**（电视 TV、笔记本、手机、冰箱 fridge 等）。数据地址 http://mng.bz/Rxwa 。

##### 11.1.1 The products schema（p401）

```json
PUT products
{
  "mappings": {
    "properties": {
      "brand": {
        "type": "text"
      },
      "colour": {
        "type": "text"
      },
      "energy_rating": {
        "type": "text"
      },
      ...
      "user_ratings": {
        "type": "double"
      },
      "price": {
        "type": "double"
      }
    }
  }
}
```

> [!note] Schema 设计要点
> - 只有 **`price` 与 `user_ratings`** 定义为 **`double`**，其余多为 **`text`**。
> - **大多数字段同时声明多种类型**（如 `text` + `keyword`），为的是**能对这些字段跑 term-level 查询**（例如按能效等级、颜色精确过滤）。这就是第 4 章 **映射** 里 **multi-field** 的典型用法。

##### 11.1.2 Indexing products（p402）

用 **`_bulk` API** 灌数据（把 `products.txt` 内容粘进 Kibana）：

```json
PUT _bulk
{"index":{"_index":"products","_id":"1"}}
{"product": "TV", "brand": "Samsung", "model": "UE75TU7020", "size": "75",
"resolution": "4k", "type": "smart tv", "price": 799, "colour": "silver",
"energy_rating": "A+", "overview": "Settle in for an epic..",
"user_ratings": 4.5, "images": ""}
{"index":{"_index":"products","_id":"2"}}
{"product": "TV", "brand": "Samsung", "model": "QE65Q700TA", "size": "65",
"resolution": "8k", "type": "QLED", "price": 1799, "colour": "black",
"energy_rating": "A+", "overview": "This outstanding 65-inch ..",
"user_ratings": 5, "images": ""}
{"index":{"_index":"products","_id":"3"}}
...
```

#### 11.2 Compound queries（p403）

| 对比 | leaf query（第 9、10 章） | compound query（本章） |
|---|---|---|
| 作用范围 | **单个/个别字段** | **包装一个或多个 leaf query** |
| 条件能力 | 无**条件子句**支持 | 有 **`must` / `must_not` / `should` / `filter`** 等子句 |
| 适用 | "找出某时间段的畅销书"这类**简单问题** | "某作者 + 某时间段 + 某版本 + 按地区分类但排除某国 + 按票房排序"这类**复合问题** |

**通用语法（图 11-1，p403，原样保留）**：

```json
GET <index>/_search
{
 "query": {
   "bool|constant_score|boosting|dis_max|function_score": {
      // search_query
   }
 }
}
```

> [!info] 建议复习原书图表：第 403 页 - 图 11-1「Compound query syntax」
> 一句话概括：复合查询的**外壳语法和其它查询没区别** —— 差别只在 `query` 对象里那**一个类型键**；核心结论是**五种类型（bool / constant_score / boosting / dis_max / function_score）共用同一套 `_search` 入口**，按需求挑键名即可。

**Table 11.1：五种复合查询（p404，原样保留）**

| Compound query | Description |
|---|---|
| **Boolean (`bool`) query** | 条件子句的组合，包装各 leaf（term 与 full-text）查询，工作方式类似 **AND、OR、NOT**。<br>例：`products= TV AND color = silver NOT rating < 4.5 AND brand = Samsung OR LG` |
| **Constant score (`constant_score`) query** | 包装一个 filter 查询，给结果**设固定分数**，也能用来 boost。<br>例：搜所有 user ratings > 5 的电视，但**无论引擎算出多少，统一给 5 分** |
| **Function score (`function_score`) query** | 用**用户自定义函数**给结果文档赋自定义分数。<br>例：搜商品，若来自 LG 且是电视，则**分数 ×3**（通过 script 或 weight 函数） |
| **Boosting (`boosting`) query** | **正向匹配加权**，同时**降低未匹配（负向）的分数**。<br>例：取所有电视，但**压低那些价格昂贵的** |
| **Disjunction max (`dis_max`) query** | 包装多个查询，在多个字段里搜多个词（类似 `multi_match`）。<br>例：在两个字段（`overview` 与 `description`）里搜 "smart TVs"，返回最佳匹配 |

#### 11.3 The Boolean (bool) query（p404）

**Table 11.2：bool 的四个子句（p404-406，原样保留）**

| Clause | Description |
|---|---|
| **`must`** | **AND** 查询 —— **所有文档都必须匹配**条件。<br>例：取 TV（product = TV）且价格落在特定区间 |
| **`must_not`** | **NOT** 查询 —— **所有文档都必须不匹配**条件。<br>例：取特定价格区间的 TV，但**排除某种颜色** |
| **`should`** | **OR** 查询 —— **文档之一匹配**即可。<br>例：搜**无霜**的冰箱，**或**能效高于 C 级的冰箱 |
| **`filter`** | **filter 查询** —— 文档必须匹配（与 `must` 相同），**但 filter 子句不给匹配打分**。<br>例：取特定价格区间的 TV（**但返回文档的分数为 0**） |

**bool 的骨架（图 11-2，p405，原样保留）**：

```json
GET <index>/_search
{
  "query": {
    "bool": {
      "must": [{}],
      "must_not": [{}],
      "should": [{}],
      "filter": [{}]
    }
  }
}
```

**子句里可以放什么（p406，原样保留）**：

```json
"must": [
   { "match": {"FIELD": "TEXT"}},
   { "term": {"FIELD": {"value": "VALUE"}}}
],
"must_not": [
  {"bool": { "must": [{}]}}}
]
"should": [
   { "range": { "FIELD": {"gte": 10,"lte": 20}}},
   { "terms": { "FIELD": [ "VALUE1", "VALUE2" ]}}
]
```

> [!note] 关键机制
> 每个子句**接收一个 leaf 查询数组**，且**可以再嵌套 compound 查询**（如上例 `must_not` 里套了一个 `bool`）。**leaf + compound 任意组合** → 复杂条件由此而来。
> ⚠️ 原书该代码片段 JSON 有**括号/逗号不严谨**之处（`"must": [ ... ],` 后缺逗号、`must_not` 多一个 `}`），**照抄会解析失败**，实际写查询请以合法 JSON 为准。

##### 11.3.2 The must clause（p406）

```json
GET products/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "match": {
            "product": "TV"
          }
        }
      ]
    }
  }
}
```

> [!info] 建议复习原书图表：第 405 页 - 图 11-2「Syntax of a sample Boolean (bool) query with four conditional clauses」
> 一句话概括：bool 就是四个数组槽位（`must` / `must_not` / `should` / `filter`）；核心结论是 **bool 至少接受其中一个子句**，而**每个子句又能装一串 leaf 或 compound 查询**。

**插叙：A match query is a bool query（p407）**

```json
GET books/_search
{
  "query": {
    "match": {
      "author": "Joshua"
    }
  }
}
```

- 单条件的 `match` **本身就是一种 Boolean 查询**，与 Listing 11.2 的 `bool + must + match` **结果等价**。
- 但**现实条件不会这么简单**，所以还是要靠 `bool`。

##### 11.3.3 Enhancing the must clause（p407）

**must + 两个 leaf（match + range）**：

```json
GET products/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "match": {
            "product": "TV"
          }
        },
        {
          "range": {
            "price": {
              "gte": 700,
              "lte": 800
            }
          }
        }
      ]
    }
  }
}
```

- 结果：**1 台**（数据集中只有一台价格落在该区间：**$799**）。

**must + 三个 leaf（match + term + terms）**：

```json
GET products/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "match": { "product": "TV" }
        },
        {
          "term": { "resolution": "4k" }
        },
        {
          "terms": {
            "colour": [
              "silver",
              "black"
            ]
          }
        }
      ]
    }
  }
}
```

> [!note] 组合模式记忆
> `must` 数组里**不同类型 leaf 可以混搭**：`match`（全文）+ `term`（精确单值）+ `terms`（精确多值）+ `range`（区间）。这就是 **Query DSL** 的表达力所在。

##### 11.3.4 The must_not clause（p409）

**语义**：`must` 的反面 —— **过滤掉**匹配条件的文档。

```json
GET products/_search
{
 "query": {
   "bool": {
     "must_not": [
       {
         "terms": {
           "brand.keyword": [
             "Samsung",
             "Philips"
           ]
         }
       }
     ]
   }
 }
}
```

> [!info] 建议复习原书图表：第 409 页 - 图 11-3「Hiding out-of-stock items during search」
> 一句话概括：英国零售商 John Lewis 的搜索页有一个 **"Toggle to remove out-of-stock products"**（隐藏缺货商品）开关；核心结论是 **"搜索结果里先剔除缺货商品"这类需求正是 `must_not` 的典型用途**。

**问题**：上面这条查询会返回**所有品类**（TV、冰箱、显示器……）。要"只要电视"，必须**再加一个 `must`**：

```json
GET products/_search
{
 "query": {
   "bool": {
     "must_not": [
       {
         "terms": {
           "brand.keyword": [
             "Philips",
             "Samsung"
           ]
         }
       }
     ],
     "must": [
       {
         "match": {
           "product": "TV"
         }
       }
     ]
   }
 }
}
```

> [!note] 注意字段用的是 `brand.keyword`
> 品牌精确过滤要走 **`.keyword` 多字段**（multi-field），而不是 `brand`（text 会被分词）。这与 11.1.1 里"多数字段同时声明 text 和 keyword"的设计**正好呼应**。

##### 11.3.5 Enhancing the must_not clause（p410）

`must_not` 里也可以放多个 leaf —— 例如**同时**排除 Philips/Samsung **且**排除评分 ≤ 4.0 的：

```json
GET products/_search
{
 "query": {
   "bool": {
     "must_not": [
       {
         "terms": {
           "brand.keyword": [
             "Philips",
             "Samsung"
           ]
         }
       },
       {
         "range": {
           "user_ratings": {
             "lte": 4.0
           }
         }
       }
     ],
     "must": [
       {
         "match": {
           "product": "TV"
         }
       },
       {
         "term": {
           "resolution": {
             "value": "4k"
           }
         }
       },
       {
         "range": {
           "price": {
             "gte": 500,
             "lte": 700
           }
         }
       }
     ]
   }
 }
}
```

**执行顺序（原书明确描述）**：先由 `must` 产出"500–700 美元的 4K 电视"清单 → 交给 `must_not`，**先用 `terms` 剔除 Philips/Samsung**，**再用 `range` 剔除评分 < 4.0 的**。

> [!warning] 必考：`must_not` 不影响得分
> **`must_not` 子句不会影响返回结果的相关性分数** —— 因为它**在 filter context 中执行**，**不产生分数，只给二元结果（yes/no）**。
> 因此 `must` 和 `should` 算出的分数**不会被 `must_not` 修改**。

##### 11.3.6 The should clause（p411）

**语义**：**OR 子句**（`must` 是 AND，`should` 是 OR）。

```json
GET products/_search
{
  "_source": ["product","brand", "overview","price"],
  "query": {
    "bool": {
      "should": [
        {
          "range": {
            "price": {
              "gte": 500,
              "lte": 1000
            }
          }
        },
        {
          "match_phrase_prefix": {
            "overview": "4K Ultra HD"
          }
        }
      ]
    }
  }
}
```

**真实结果（原样保留）**：

| `_score` | overview | product | price | brand |
|---|---|---|---|---|
| **12.059638** | `.. 4K Ultra HD display ...` | TV | 799 | Samsung |
| **11.199882** | `.. 4K Ultra HD ...` | TV | 639 | Panasonic |
| **10.471219** | `.. 4K Ultra HD screen.. ` | TV | **1599** | LG |

> [!warning] 反直觉：第 3 条价格 $1599 超出了 500–1000 区间，却仍然返回
> 因为它是靠**第二个条件**（overview 含 "4K Ultra HD"）命中的 —— 这正说明 **`should` 走的是 OR**：**满足任一 leaf 即可**。

**BOOSTING THE SCORE WITH A SHOULD CLAUSE（p413）**

先只跑 `must`（搜 LG 电视）：

```json
GET products/_search
{
  "_source": ["product","brand"],
  "query": {
    "bool": {
      "must": [
        {
          "match": { "product": "TV" }
        },
        {
          "match": { "brand": "LG" }
        }
      ]
    }
  }
}
```

结果（原样保留）：

```json
"hits" : [
  {
    "_index" : "products",
    "_id" : "5",
    "_score" : 4.4325914,
    "_ignored" : [ "overview.keyword" ],
    "_source" : { "product" : "TV", "brand" : "LG" }
  }
]
```

**再加一个 `should` 子句**：

```json
GET products/_search
{
  "_source": ["product","brand"],
  "query": {
    "bool": {
      "must": [
        { "match": { "product": "TV" } },
        { "match": { "brand": "LG" } }
      ],
      "should": [
       {
          "range": { "price": { "gte": 500, "lte": 1000 } }
        },
        {
          "match_phrase_prefix": { "overview": "4K Ultra HD" }
        }
      ]
    }
  }
}
```

结果（原样保留）：

```json
"_score" : 14.9038105,
"_ignored" : [ "overview.keyword" ]
```

> [!note] 分值变化（必记）
> 同一个文档 `_id: 5`：**只有 must → `4.4325914`**；**must + should 都命中 → `14.9038105`**。
> **结论：`should` 中的查询若命中（在 `must` 已命中的基础上），分数会被加权提升。**
> 附带知识点：`_ignored: ["overview.keyword"]` 表示 **`overview.keyword` 字段因超过 `ignore_above` 限制而被忽略、未索引**。

**THE MINIMUM_SHOULD_MATCH SETTING（p416）**

**`must` + `should` 同时存在时的两条隐式规则**：

1. **所有结果都必须匹配 `must` 子句里的条件**（任一 must 查询不匹配就不返回）；
2. **不要求任何结果匹配 `should` 子句** —— 匹配了就**加分**，不匹配**也不影响**。

**想强制"至少命中一个 should"→ 用 `minimum_should_match`**：

```json
GET products/_search
{
  "_source": ["product","brand","overview", "price","colour"],
  "query": {
    "bool": {
      "must": [{
          "match": { "product": "TV" }
        },
        {
          "match": { "brand": "LG" }
        }],
      "should": [{
          "range": { "price": { "gte": 500, "lte": 2000 } }
        },
        {
          "match": { "colour": "silver" }
        },
        {
          "match_phrase_prefix": { "overview": "4K Ultra HD" }
        }],
      "minimum_should_match": 1
    }
  }
}
```

- 含义：**银色** 或 **4K Ultra HD** 或 **价格 500–2000**，**三者至少命中一个**才返回结果（且带加权分）；**一个都不命中则查询失败**。
- ⚠️ 原书笔误：`minumum_should_match`（拼写错误）。

**Table 11.3：`minimum_should_match` 的默认值（p417，原样保留）**

| Clauses | Default value of `minimum_should_match` |
|---|---|
| **should clause only（无 must）** | **1** |
| **should with a must clause** | **0** |

> [!warning] 这张表是高频考点，也是高频踩坑点
> **单独使用 `should` 时默认值是 1**（等价于 OR，至少命中一个）；
> **一旦和 `must` 一起用，默认值变成 0**（`should` 退化成"纯加分项"，不命中也能返回）。
> 很多人以为"加了 should 就是 OR 过滤"，**在有 must 的情况下是错的** —— 必须显式写 `minimum_should_match`。

**query context vs filter context（p417 回顾）**

| 上下文 | 谁在里面 | 是否算分 | 性能 |
|---|---|---|---|
| **query context** | `must`、`should` | **算分**（执行相关性算法） | 相对慢 |
| **filter context** | `must_not`、`filter` | **不算分**（二元 yes/no） | **快，结果可缓存** |

##### 11.3.7 The filter clause（p417）

```json
GET products/_search
{
  "query": {
    "bool": {
      "filter": [{
          "term": {
            "product.keyword": "TV"
          },
          {
            "range": {
              "price": {
                "gte": 500,
                "lte": 1000
              }
            }
          }
        }
      ]
    }
  }
}
```

**结果（原样保留）**：所有命中文档 **`"_score" : 0.0`**（Samsung 银色 TV、Samsung 黑色 TV……）。

> [!note] 为什么 filter 快
> **不需要算分 → ES 可以缓存查询/结果** → 应用性能受益。
> ⚠️ 原书 Listing 11.12 的 JSON 结构有问题：`filter` 数组里**只写了一个对象，却把 `term` 和 `range` 两个查询并列塞进同一对象**（少了数组第二项的花括号）。**照抄会解析失败**，正确写法应为 `"filter": [ { "term": {...} }, { "range": {...} } ]`。

**filter + must 组合（p419）**：

```json
GET products/_search
{
  "_source": ["brand","product","colour","price"],
  "query": {
    "bool": {
      "must": [{
          "match": {
            "brand": "LG"
          }
        }
      ],
      "filter": [{
          "range": {
            "price": {
              "gte": 500,
              "lte": 1000
            }
          }
        }
      ]
    }
  }
}
```

- 过程：先取**全部 LG 产品**（数据里有 **1 台电视 + 3 台冰箱**）→ 再按价格过滤，**只剩 2 台冰箱**（都是 **$900**）。
- 结果（原样保留）：两条文档 **`"_score" : 2.6820748`**（Fridge / Matte Black / 900 / LG）。

> [!note] 分数来自哪里
> 此时文档**有分数**（2.6820748），说明**查询运行在 query context** —— 分数是 **`must` 里的 `match` 算出来的**；**加 filter 不影响文档打分**（它只做筛选）。

##### 11.3.8 Combining all the clauses（p420）

**需求**：找出 **LG 制造**、**非银色**、**是冰箱冷柜（fridge freezer）或能效 A++**、且**价格在指定区间**的产品。

```json
GET products/_search
{
  "query": {
    "bool": {
      "must": [{
          "match": { "brand": "LG" }
        }],
      "must_not": [{
          "term": { "colour": "silver" }
        }],
      "should": [{
          "match": { "energy_rating": "A++" }
        },
        {
          "term": { "type": "Fridge Freezer" }
        }],
      "filter": [{
          "range": { "price": { "gte": 500, "lte": 1000 } }
        }
      ]
    }
  }
}
```

| 子句 | 承担的语义 |
|---|---|
| `must` | 必须 LG（`match` 全文匹配 brand） |
| `must_not` | 排除银色 |
| `should` | **能效 A++ 或 类型是 Fridge Freezer** —— 命中更好（加分） |
| `filter` | 价格 500–1000（**不算分**） |

- **子句里能放多少查询没有限制**，完全由需求决定。

##### 11.3.9 Named queries（p421）

**动机**：复杂查询里可能有几十条 leaf 查询，**我们并不知道最终是哪几条真正命中了**。给每条查询起名字，ES 会在结果里回显。

```json
GET products/_search
{
  "_source": ["product", "brand"],
  "query": {
    "bool": {
      "must": [
        {
          "match": {
            "brand": {
              "query": "LG",
              "_name": "must_match_brand_query"
            }
          }
        }
      ],
      "must_not": [
        {
          "match": {
            "colour.keyword": {
              "query":"black",
              "_name":"must_not_colour_query"
            }
          }
        }
      ],
      "should": [
        {
          "term": {
            "type.keyword": {
              "value": "Frost Free Fridge Freezer",
              "_name":"should_term_type_query"
            }
          }
        },
        {
          "match": {
            "energy_rating": {
              "query": "A++",
              "_name":"should_match_energy_rating_query"
            }
          }
        }
      ],
      "filter": [
        {
          "range": {
            "price": {
              "gte": 500,
              "lte": 1000,
              "_name":"filter_range_price_query"
            }
          }
        }
      ]
    }
  }
}
```

**响应里多出 `matched_queries`（原样保留）**：

```json
"_source" : { "product" : "Fridge", "brand" : "LG" },
"matched_queries" : [
  "filter_range_price_query",
  "should_match_energy_rating_query",
  "must_match_brand_query",
  "should_term_type_query"
]
```

> [!tip] 命名查询的实战价值
> ① **定位到底哪条查询起了作用**；② **删掉与结果无关（从未出现在 `matched_queries` 里）的冗余查询**，缩小查询体积；③ 集中精力调那些真正参与打分的查询。
> 写法：在 leaf 查询的参数对象里加 **`_name`**（任意字符串）。

#### 11.4 Constant scores（p423）

**问题起点**：`bool.filter` 里的查询跑在 filter context → **分数恒为 0**。但有时我们希望**给一个非零的固定分**（尤其是要加权某个条件时）。

```json
GET products/_search
{
  "query": {
    "bool": {
      "filter": [
        {
          "range": {
            "user_ratings": {
              "gte": 4,
              "lte": 5
            }
          }
        }
      ]
    }
  }
}
```

**`constant_score`：包装一个 filter 查询，产出预定义的（boosted）分数**：

```json
GET products/_search
{
  "query": {
    "constant_score": {
      "filter": {
          "range": {
            "user_ratings": {
              "gte": 4,
              "lte": 5
            }
          }
        },
      "boost": 5.0
    }
  }
}
```

- 所有命中文档被打上 **5 分**（而不是 0）。

**把 `constant_score` 嵌进 `bool.must`（p424）**：

```json
GET products/_search
{
  "query": {
    "bool": {
      "must": [{
          "match": {
            "product": "TV"
          }
        },
        {
          "constant_score": {
            "filter": {
              "term": {
                "colour": "black"
              }
            },
            "boost": 3.5
          }
        }
      ]
    }
  }
}
```

> [!note] 语义
> `match` 负责"找电视"并算分；`constant_score` 负责"**如果是黑色，就加 3.5 分**"。
> 这就是**把用户意愿注入打分**的手段：**在 filter 查询外面套 `constant_score`，用 `boost` 指定权重**。

#### 11.5 The boosting query（p425）

**语义**：**加权正向匹配，同时压制负向匹配**（让负向命中的文档沉底）。

```json
GET products/_search
{
  "size": 50,
  "_source": ["product", "price","colour"],
  "query": {
    "boosting": {
      "positive": {
        "term": {
          "product":"tv"
        }
      },
      "negative": {
        "range": {
          "price": {
            "gte": 2500
          }
        }
      },
      "negative_boost": 0.5
    }
  }
}
```

| 组成部分 | 说明 |
|---|---|
| **`positive`** | 正向部分 —— 任意数量的查询产出正向匹配（本例 `term` 查 product = tv） |
| **`negative`** | 负向部分 —— 命中的文档分数被**打折**（本例价格 ≥ 2500） |
| **`negative_boost`** | 负向衰减系数（本例 **0.5**）—— 用它**重算** negative 部分命中文档的分数，把它们**压到列表底部** |

> [!warning] `negative_boost` 必须小于 1
> 它是**乘数**：`0.5` 表示负向命中的文档分数**减半**。若设 > 1 反而会**提升**负向文档 —— 与 `boosting` 的意图相反。
> 另：与 `must_not` 不同，**`boosting` 的 negative 是降分而不是剔除** —— 文档**仍然返回**，只是排到后面。这是"软排除"，`must_not` 是"硬排除"。

**boosting 的正/负部分可以是复合查询（p426）**：

```json
GET products/_search
{
  "size": 40,
  "_source": ["product", "price","colour","brand"],
  "query": {
    "boosting": {
      "positive": {
        "bool": {
          "must": [
            {
              "match": {
                "product": "TV"
              }
            }
          ]
        }
      },
      "negative": {
        "bool": {
          "must": [
            {
              "match": {
                "brand": "Sony"
              }
            }
          ]
        }
      },
      "negative_boost": 0.5
    }
  }
}
```

- 语义：**搜所有电视**；**若品牌是 Sony，分数乘 0.5** → Sony 电视虽然可能很优秀，但**被压到结果集底部**。
- ⚠️ 原书 Listing 编号有误：p426 的代码标注为 "Listing 11.20 **A bool query with a constant score**"，但**实际内容是一个 embedding bool 的 boosting 查询**（标题与内容不匹配）。

> [!note] boosting vs must_not 的选择
> 想**彻底剔除** → `must_not`；想**保留但沉底**（软压制）→ `boosting` + `negative_boost`。

#### 11.6 The disjunction max (dis_max) query（p427）

回顾第 10 章的 `multi_match`（在 `type` 与 `overview` 两个字段搜 "smart tv"）：

```json
GET products/_search
{
  "query": {
    "multi_match": {
      "query": "smart tv",
      "fields": ["type","overview"]
    }
  }
}
```

**`multi_match` 底层用的就是 `dis_max`**。等价的显式写法：

```json
GET products/_search
{
  "_source": ["type","overview"],
  "query": {
    "dis_max": {
      "queries": [{
        "match": {
          "type": "smart tv"
        }
      },
      {
        "match": {
          "overview": "smart tv"
        }
      }]
    }
  }
}
```

| 要点 | 说明 |
|---|---|
| 语义 | **`dis_max` 包装若干查询，要求至少一个匹配**；若多个都匹配，**返回相关性得分最高的那个文档** |
| best-fields 策略 | 多词多字段搜索时，**所有词都出现在同一字段**的文档 > "smart 在 overview、TV 在 type"的文档 |

**加 `tie_breaker` 把其它字段的分数也算进来（p428）**：

```json
GET products/_search
{
  "_source": ["type","overview"],
  "query": {
    "dis_max": {
      "queries": [{
        "match": { "type": "smart tv" }
      },
      {
        "match": { "overview": "smart TV" }
      },
      {
        "match": { "product": "smart TV" }
      }],"tie_breaker": 0.5
    }
  }
}
```

> [!note] tie_breaker 取值范围
> **`0.0 ~ 1.0` 之间的正浮点数，默认 `0.0`**。
> 计算方式：**把非最佳字段的分数乘以 tiebreaker，再加到总分上**。默认 0.0 = 完全忽略其它字段，只看最佳字段。

#### 11.7 The function_score query（p428）

**动机**：有时我们**不想要 ES 的 **BM25**（Best Match 25）算出来的分**，而要按**自己的业务规则**打分 —— 例如给某字段加权、给赞助广告随机分。

**基线对比（原样保留）**：

| 查询 | 最高分文档的 `_score` |
|---|---|
| 普通 `term` 查 product = TV | **1.6376086** |

```json
GET products/_search
{
  "query": {
    "term": {
      "product": {
        "value": "TV"
      }
    }
  }
}
```

**包进 `function_score`（骨架）**：

```json
GET products/_search
{
  "query": {
    "function_score": {
      "query": {
        "term": {
          "product": "tv"
        }
      }
    }
  }
}
```

> [!note] function_score 的可插拔函数
> 支持 **random（随机）、script-based（脚本）、decay（衰减：Gauss / linear 等）** 等用户自定义函数。

##### 11.7.1 The random_score function（p430）

```json
GET products/_search
{
  "query": {
    "function_score": {
      "query": {
        "term": {
          "product": "TV"
        }
       },
       "random_score": {}
    }
  }
}
```

- **每次执行同一查询，同一文档的分数都不同** —— 随机且**不可复现**。

**要可复现 → 加 `seed` + `field`**：

```json
GET products/_search
{
  "query": {
    "function_score": {
      "query": {
        "term": {
          "product": "TV"
        }
       },
       "random_score": {
         "seed": 10,
         "field":"user_ratings"
       }
    }
  }
}
```

> [!tip] 记忆点
> `random_score` **无参数 = 每次不同**；**带 `seed` + `field` = 可复现的伪随机**（同 seed 同字段值 → 同分数）。

##### 11.7.2 The script_score function（p431）

**需求**：基于文档某字段（如 `user_ratings`）把分数 **×3**。

```json
GET products/_search
{
  "query": {
    "function_score": {
      "query": {
        "term": {
          "product": "tv"
        }
      },
      "script_score": {
        "script": { #B
          "source":"_score * doc['user_ratings'].value * params['factor']",
          "params": {
            "factor":3
          }
        }
      }
    }
  }
}
```

| 组成 | 说明 |
|---|---|
| `script.source` | 计分逻辑本体：`_score * doc['user_ratings'].value * params['factor']` |
| `script.params` | 外部传入参数（本例 `factor: 3`），**避免把魔法数字写死在脚本里** |

- 可以构造**任意复杂**的脚本（例如"平均评分开平方 × 加权因子"）。

##### 11.7.3 The field_value_factor function（p432）

**不想写脚本、只想用字段值 → `field_value_factor`**。

```json
GET products/_search
{
  "query": {
    "function_score": {
      "query": {
        "term": {
          "product": "tv"
        }
      },
      "field_value_factor": {
        "field": "user_ratings"
      }
    }
  }
}
```

**加 `factor` + `modifier`（p432-433）**：

```json
GET products/_search
{
  "query": {
    "function_score": {
      "query": {
        "term": {
          "product": "tv"
        }
      },
      "field_value_factor": {
        "field": "user_ratings",
        "factor": 2,
        "modifier": "square"
      }
    }
  }
}
```

- 计算过程：**取文档的 `user_ratings` 值 → 乘以 factor = 2 → 再平方（square）**。

> [!note] 三个参数
> **`field`**（取哪个字段）+ **`factor`**（乘数）+ **`modifier`**（数学变换，如 `square`、对数等）。

##### 11.7.4 Combining function scores（p433）

`functions` 是**数组**，可以组合多个函数；再配合 `score_mode` / `boost_mode` 决定如何合成。

```json
GET products/_search
{
  "query": {
    "function_score": {
      "query": {
        "term": {
          "product": "TV"
        }
      },
      "functions": [
        {
          "filter": {
            "term": {
              "brand": "LG"
            }
          },
          "weight": 3
        },
        {
          "filter": {
            "range": {
              "user_ratings": {
                "gte": 4.5,
                "lte": 5
              }
            }
          },
          "field_value_factor": {
            "field": "user_ratings",
            "factor": 5,
            "modifier": "square"
          }
        }
      ],
      "score_mode": "avg",
      "boost_mode": "sum"
    }
  }
}
```

**规则分解（原书表述）**：

1. 原分来自 `term` 查 TV；
2. **若品牌是 LG → 用 weight = 3 加权**；
3. **若 user_ratings 在 4.5–5 之间 → 取该字段值，乘 factor = 5 再平方**；
4. **匹配到的函数越多，最终分数越高** → 文档越可能排在顶部。

**Function scoring modes（p434，必背）**

| 参数 | 作用 | 可选值 |
|---|---|---|
| **`score_mode`** | **多个 function 各自产出的分数之间怎么合成** | `multiply`（**默认**）、`sum`、`avg`、`max`、`min`、`first` |
| **`boost_mode`** | **函数合成分与"原始查询分"之间怎么合成** | `multiply`（**默认**）、`min`、`max`、`replace`、`avg`、`sum` |

> [!warning] 默认都是 multiply，不是 sum
> 原书明确：**默认情况下这些函数产生的分数是全部相乘（multiplied）**得到最终分。想要相加必须显式设 `score_mode: sum`；想把函数分加到原始分上要设 `boost_mode: sum`。
> 上例用的是 **`score_mode: avg`（各函数分取平均）+ `boost_mode: sum`（再与原始分相加）**。

#### Summary（p434-435）

> [!note] 第 11 章 6 条结论（原书 Summary）
> 1. **复合查询把 leaf 查询组合起来**，满足多条件的高级查询。
> 2. **`bool` 是最流行的复合查询**，含四个子句：`must`、`must_not`、`should`、`filter`。
> 3. **`must_not` 与 `filter` 里的查询不计入总相关性分**；**`must` 与 `should` 里的查询总是提升分数**。
> 4. **`constant_score`** 包装 filter 查询，产出**用户设定的固定分**。
> 5. **`boosting`** 提升 positive 子句分数，同时**压制 negative（未匹配）子句的分数**。
> 6. **`dis_max`**（`multi_match` 底层用它）包装查询并**逐个独立执行**；**`function_score`** 基于用户自定义函数（字段值 / weight / 随机值）设自定义分。

---

### 第 12 章 Advanced search（p436）

> [!abstract] 本章主线
> 前两章的 term-level 与 full-text 查询解决不了三类需求，本章补齐：**① 地理位置搜索**（geo）；**② 词元位置级搜索**（span）；**③ 一批专用查询**（`distance_feature` / `percolate` / `more_like_this` / `pinned`）。

> [!tip] 本章考点
> ① `geo_point` / `geo_shape` 两种数据类型；② `geo_bounding_box` / `geo_distance` / `geo_shape` 三种地理查询；③ 为什么需要 **span 查询**（词序、位置、词间距）；④ `percolate`（反查：存查询、喂文档）与 `pinned`（赞助位）的反向思维。

> [!warning] 本章数据集会跳（原书 NOTE）
> 与别章不同，本章**横跨地理、shape、span、专用查询四类**，作者准备了**多个数据集**，**示例会在不同索引之间来回切换**。复习时注意每个示例跑在哪个索引上。
> 本章代码：http://mng.bz/2D6w

#### 12.1 Introducing location search（p437）

| 数据类型 | 用途 |
|---|---|
| **`geo_point`** | 经纬度**点**（餐厅、学校、房源） |
| **`geo_shape`** | 二维**形状**（区域、多边形） |

| 查询 | 用途 |
|---|---|
| **`geo_bounding_box`** | 矩形（georectangle）范围内 |
| **`geo_distance`** | 距某点一定半径内 |
| **`geo_shape`** | 与某个 2D 形状相交/包含 |

##### 12.1.1 The bounding_box query（p437）

- 用**左上角 + 右下角**两个坐标（各为一对经度/纬度）构造一个 **georectangle（地理矩形）**；
- 落在矩形内的兴趣点（POI）被返回。

> [!info] 建议复习原书图表：第 438 页 - 图 12-1「A georectangle constructed with a set of longitude and latitude coordinates」
> 一句话概括：图中把**伦敦市中心的一片地址框进一个地理矩形**；核心结论是 **bounding_box 只做"矩形内/外"的几何判断**，与矩形**相交**的地址即为命中。

##### 12.1.2 The geo_distance query（p438）

- **`geo_distance`** 取**圆形区域**内的地址：由**中心点（经度 + 纬度）+ 半径**定义。
- 类比：好莱坞电影里 FBI 探员在地图上以某个焦点画圈圈定嫌疑犯范围。

> [!info] 建议复习原书图表：第 439 页 - 图 12-2「Addresses enclosed in a circular area constructed by a geo_distance query」
> 一句话概括：图上一个 **dropped pin（图钉）** 作为焦点，外面画一个圆；核心结论是 **geo_distance = 中心点 + 半径** 的圆形检索，适合"附近 1 km 内的 ATM"这类需求。

##### 12.1.3 The geo_shape query（p439）

- 在**几何构造的 geo-envelope（地理信封/外壳）**内取地理点；外壳可以是**三角形**或**多边形**（**但不能是开放未闭合的**）。
- 图 12-3：由 **6 对经纬度坐标**构成的**六边形**信封。

> [!info] 建议复习原书图表：第 439 页 - 图 12-3「Finding addresses in a polygonal shape with a geo_shape query」
> 一句话概括：六边形信封由 6 个 geopoint 顶点围成；核心结论是 **geo_shape 让我们能搜任意多边形区域内的地址**，不再局限于矩形和圆。

#### 12.2 Geospatial data types（p440）

| 数据类型 | 表达 | 支持的查询 |
|---|---|---|
| **`geo_point`** | 一个**经纬度点** | 基于位置的查询 |
| **`geo_shape`** | **点 / 多点 / 线 / 多边形**等形状 | shape 查询 |

##### 12.2.1 The geo_point data type（p440）

```json
PUT bus_stops
{
  "mappings": {
    "properties": {
      "name":{
        "type": "text"
      },
      "location":{
        "type": "geo_point"
      }
    }
  }
}
```

**索引一个公交站（字符串格式）**：

```json
POST bus_stops/_doc
{
  "name":"London Bridge Station",
  "location":"51.07, 0.08"
}
```

**geo_point 的 5 种输入格式（p441，原样保留）**：

| 格式 | 示例 |
|---|---|
| **字符串**（**纬度在前，经度在后**，逗号分隔） | `"location":"51.07, 0.08"` |
| **WKT POINT** | `"location" : "POINT (51.49 0.14)"` |
| **对象**（显式 `lon` / `lat`） | `"location" : { "lon":-0.12, "lat":51.50 }` |
| **数组** | `"location" : [51.54, 0.23]` |
| **geohash** | `"location" : "gcpvh2bg7sff"` |

```json
POST bus_stops/_doc
{
  "text": "London Victoria Station",
  "location" : "POINT (51.49 0.14)"
}
POST bus_stops/_doc
{
  "text": "Leicester Square Station",
  "location" : {
    "lon":-0.12,
    "lat":51.50
  }
}
POST bus_stops/_doc
{
  "text": "Westminster Station",
  "location" : [51.54, 0.23]
}
POST bus_stops/_doc
{
  "text": "Hyde Park Station",
  "location" : "gcpvh2bg7sff"
}
```

> [!warning] ⚠️ 原书此处字段名前后不一致（如实标注）
> 建 mapping 时字段叫 **`name`**（Listing 12.1），但 Listing 12.3 的几条文档却用 **`text`** 字段（London Victoria Station 等）。**`text` 字段在 mapping 里并未定义**（动态映射会补上），实为原稿笔误。

##### 12.2.2 The geo_shape data type（p441）

- 形状用开放标准 **GeoJSON**（http://geojson.org）或 **WKT** 表示，映射到 `geo_shape` 类型。

```json
PUT cafes
{
  "mappings": {
    "properties": {
      "name":{
        "type": "text"
      },
      "address": {
        "type": "geo_shape"
      }
    }
  }
}
```

```json
PUT cafes/_doc/1
{
  "name":"Costa Coffee",
  "address" : {
    "type" : "Point",
    "coordinates" : [0.17, 51.57]
  }
}
PUT /cafes/_doc/2
{
  "address" : "POINT (0.17 51.57)"
}
```

> [!warning] 必考：坐标顺序陷阱（原书 NOTE，p442-443）
> **字符串格式是「纬度, 经度」**：`"(51.57, 0.17)"`；
> **GeoJSON 与 WKT 是「经度, 纬度」**：`"POINT (0.17 51.57)"` / `"coordinates":[0.17, 51.57]`。
> 二者**正好相反**。数组格式同样是 **`[lon, lat]`**。
> 延伸阅读（原书给出）：Tom MacWright 谈地理软件里 lon-lat 顺序不一致的历史成因 https://macwright.com/lonlat

**Table 12.1：geo_shape 支持的形状（p443，原样保留）**

| Shape | Description | GeoJSON representation | WKT representation |
|---|---|---|---|
| **Point** | 由纬度和经度表示的点 | `Point` | `POINT` |
| **Multipoint** | 点的数组 | `MultiPoint` | `MULTIPOINT` |
| **Polygon** | 多边形状 | `Polygon` | `POLYGON` |
| **Multipolygon** | 多个多边形的列表 | `MultiPolygon` | `MULTIPOLYGON` |
| **Line string** | 两点之间的线 | `LineString` | `LINESTRING` |
| **Multiline string** | 多条线串的列表 | `MultiLineString` | `MULTILINESTRING` |

#### 12.3 Geospatial queries（p443）

本节数据：**伦敦餐厅数据**，在 GitHub 的 datasets 目录 http://mng.bz/1q5R 。

| 查询 | 语义 | 例子 |
|---|---|---|
| **`geo_bounding_box`** | 落在**矩形**内 | 某 georectangle 里的所有餐厅 |
| **`geo_distance`** | 距某点**一定距离内** | London Bridge 周边 1 km 内的所有 ATM |
| **`geo_shape`** | 表示为**形状**的地址，落在由坐标构成的形状内 | 绿化带里的农场（农场与绿化带**都**用 shape 表示） |

#### 12.4 The geo_bounding_box query（p444）

```json
GET restaurants/_search
{
  "query": {
    "geo_bounding_box": {
      "location": {
        "top_left": {
          "lat": 52,
          "lon": 0.2
        },
        "bottom_right": {
          "lat": 49,
          "lon": 0.1
        }
      }
    }
  }
}
```

> [!info] 建议复习原书图表：第 444-445 页 - 图 12-4「Georectangle from latitude and longitude coordinates」
> 一句话概括：`top_left` = (x1, y1)、`bottom_right` = (x2, y2) 两点定矩形；核心结论是 **geo_bounding_box 只做矩形相交判断**，矩形内的 POI（例如帝国理工学院）即为命中。

**顶点写法有 4 种（原书 NOTE，p445）**：

| 写法 | 顶点名 |
|---|---|
| 1 | `top_left` + `bottom_right` |
| 2 | `top_right` + `bottom_left` |
| 3 | 拆成 `top` / `left` / `bottom` / `right` 四个 |

**同一个查询也能跑在 `geo_shape` 字段上（p445）** —— 只需换索引 URL：

```json
GET cafes/_search
{
  "query": {
    "geo_bounding_box": {
      "address": {
        "top_left": {
          "lat": 52,
          "lon": 0.04
        },
        "bottom_right": {
          "lat": 49,
          "lon": 0.2
        }
      }
    }
  }
}
```

- ⚠️ 原书此处正文引用写的是 "We learned in **section 12.3.3** that geospatial data can also be represented using a geo_shape" —— 但 **12.3 并没有 12.3.3 小节**（12.3 是 Geospatial queries，无子节），**实际应为 12.2.2**。属原稿交叉引用错误。

**用数组表示坐标（注意顺序反转！）**：

```json
GET restaurants/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "match_all": {}
        }
      ],
      "filter": [
        {
          "geo_bounding_box": {
            "location": {
              "top_left": [0, 52.00],
              "bottom_right": [0.10, 49]
            }
          }
        }
      ]
    }
  }
}
```

> [!warning] 数组顺序是 **[lon, lat]**，与对象的 `lat`/`lon` 写法相反
> 对象写法：`{"lat": 52.00, "lon": 0.20}`；数组写法：**`[0.20, 52.00]`**（**经度在前**）。

**用 WKT 的 `BBOX`（p447）**：

```json
GET restaurants/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "match_all": {}
        }
      ],
      "filter": [
        {
          "geo_bounding_box": {
            "location": {
              "wkt":"BBOX(0.08, 0.04, 52.00, 49.00)"
            }
          }
        }
      ]
    }
  }
}
```

- **`BBOX`** 用一组经纬度值构造出矩形的左上/右下点。
- **WKT 与数组格式无功能差异**，选哪个取决于你的应用是否采用 WKT 标准。

#### 12.5 The geo_distance query（p448）

```json
GET restaurants/_search
{
  "query": {
    "geo_distance": {
      "distance": "175 km",
      "location": {
        "lat": 50.00,
        "lon": 0.10
      }
    }
  }
}
```

| 属性 | 说明 |
|---|---|
| **`distance`** | 圆的**半径** |
| **`location`** | 圆的**中心点** |

> [!info] 建议复习原书图表：第 449 页 - 图 12-5「Returning schools with a geo_distance query」
> 一句话概括：以某点为圆心、**R = 10 km** 画圆取学校；核心结论是 **geo_distance 的语义就是"半径内的地址"**，与 bounding box 的矩形互补。

> [!note] distance 单位写法（原书 NOTE）
> 支持 **`km`** 与 **`mi`**。ES 同时接受 **`"350 mi"`** 和 **`"350mi"`**（**带不带空格都行**）。

#### 12.6 The geo_shape query（p449）

**场景**：并非所有位置都是点。常常要判断**形状是否在另一个形状的边界内 / 外、或是否相交**。

```json
GET cafes/_search
{
  "query": {
    "geo_shape": {
      "address": {
        "shape": {
          "type": "envelope",
          "coordinates": [
            [0.1,55],
            [1,45]
          ]
        },
        "relation": "within"
      }
    }
  }
}
```

- 用 **`envelope`（信封）** 类型 + 两对经纬度坐标构造形状，命中其中的 **Costa Coffee**。

> [!info] 建议复习原书图表：第 449-450 页 - 图 12-6「Plots of farmland in an area of London」
> 一句话概括：六边形 geoshape 内，**地块 A、B 在边界内，地块 C 与六边形相交，地块 D 在边界外**；核心结论是 **`relation` 参数决定要"内部"、"相交"还是"外部"的结果** —— **默认值是 `intersects`**。

**Table 12.2：`relation` 的取值（p450-451，原样保留）**

| Value of `relation` | Description |
|---|---|
| **`intersects`（默认）** | 返回与给定几何形状**相交**的文档 |
| **`within`** | 文档**存在于**给定几何形状**边界之内**才匹配 |
| **`contains`** | 文档**包含**该几何形状时返回 |
| **`disjoint`** | 返回**不在**给定几何形状内的文档 |

**对照图 12-6 的四种结果**：

| 设置 | 命中的地块 |
|---|---|
| `relation=intersects` | **A、B、C**（C 与信封相交） |
| `relation=within` | **A、B**（在信封边界内） |
| `relation=contains` | **A、B**（被信封包含） |
| `relation=disjoint` | **D**（在信封之外） |

#### 12.7 The shape query（p451）

**与 `geo_shape` 的区别**：`geo_shape` 处理**地理坐标（经纬度）**；**`shape`** 处理 **2D 笛卡尔坐标 (x, y)** —— 适合**土木工程的蓝图、CAD 设计图**等。

```json
PUT myshapes
{
  "mappings": {
    "properties": {
      "name":{
        "type": "text"
      },
      "myshape":{
        "type": "shape"
      }
    }
  }
}
```

```json
PUT myshapes/_doc/1
{
  "name":"A point shape",
  "myshape":{
    "type":"point",
    "coordinates":[12,14]
  }
}
PUT myshapes/_doc/2
{
  "name":"A multipoint shape",
  "myshape":{
    "type":"multipoint",
    "coordinates":[[10,13],[13,16]]
  }
}
```

**搜索落在 envelope 内的形状（p453）**：

```json
GET myshapes/_search
{
  "query": {
    "shape":{
      "myshape": {
        "shape": {
          "type":"envelope",
          "coordinates":[[10,16],[14,10]]
        }
      }
    }
  }
}
```

> [!info] 建议复习原书图表：第 452 页 - 图 12-7「Searching for 2D shapes in a bounded envelope」
> 一句话概括：一个 **line shape** 与一个 **point** 落在由 `[10,16],[14,10]` 围成的 envelope 里；核心结论是 **shape 查询就是"2D 版的 geo_shape"**，同一套 envelope + relation 思维，只是坐标系换成笛卡尔。

> [!warning] 多边形必须闭合
> **开放（未闭合）的多边形 ES 不支持** —— 构造 polygon 时**首尾坐标必须重合**。
> ⚠️ 原书此处正文混淆：图 12-7 的说明文字说是 "the **line** and the point"，但索引的两条文档是 **point** 与 **multipoint**。

#### 12.8 The span query（p453）

**动机**：term-level 与 full-text 查询**只关心词本身，不关心词的位置与顺序**。

**Newton 名言示例**：`Plato is my friend. Aristotle is my friend. But my greatest friend is truth.`

- 需求：找出 **Plato 在前、Aristotle 在后**，且 **Aristotle 距离 Plato 至少 4 个位置**的名言 → **普通的 full-text / term-level 查询做不到**。

> [!info] 建议复习原书图表：第 454 页 - 图 12-8「Finding a quote using a positional query」
> 一句话概括：**Plato 在位置 1、Aristotle 在位置 5，span = 5**；核心结论是 **span 查询是"低层级（low-level）"查询**，直接按**词元位置**检索，适合法律文书、研究论文、技术书籍这类**对词序与位置有硬性要求**的场景。

> [!note] span 查询家族
> `span_first`、`span_within`、`span_near`、`span_or`、`span_not`、`span_containing`、`span_multi_term` 等。文档：http://mng.bz/QPa4

##### 12.8.1 Sample data（p454）

```json
PUT quotes
{
  "mappings": {
    "properties": {
      "author":{
        "type": "text"
      },
      "quote":{
        "type": "text"
      }
    }
  }
}
PUT quotes/_doc/1
{
  "author":"Isaac Newton",
  "quote":"Plato is my friend. Aristotle is my friend. But my greatest friend is the truth."
}
```

##### 12.8.2 The span_first query（p455）

**语义**：某个词是否出现在**开头 n 个位置之内**。

```json
GET quotes/_search
{
  "query": {
    "span_first": {
      "match": {
        "span_term": {
          "quote": "aristotle"
        }
      },
      "end": 5
    }
  }
}
```

| 组成 | 说明 |
|---|---|
| `match` | 里面放**其它 span 查询**（本例是 `span_term`） |
| `span_term` | 等价于 `term` 查询，但**通常被包在其它 span 查询块里** |
| **`end`** | 允许的**最大位置数**（本例 5） |

> [!warning] `end` 这个名字很容易误解（原书 NOTE 作者自嘲）
> 它指的是**从字段开头算起，允许匹配词出现的最远位置**。作者吐槽："我觉得叫 **`n_position_from_beginning`** 更合适。"
> 行为边界：Aristotle 在第 5 位 → `end = 5` 命中；**`end < 5` 不命中**；**`end ≥ 5`（6、7、10…）都命中**。

> [!info] 建议复习原书图表：第 455 页 - 图 12-9「Searching for a document with a term in the first n number of tokens」
> 一句话概括：Aristotle 位于第 5 位，因此落在"前 5 个位置"窗口内；核心结论是 **span_first 只看"从头数 n 个位置"这个窗口**，窗口外的词一律不算。

##### 12.8.3 The span_near query（p456）

**语义**：两个词**彼此靠近**（相隔不超过若干位置），并可要求**保持顺序**。

```json
GET quotes/_search
{
  "query": {
    "span_near": {
      "clauses": [
        {
          "span_term": {
            "quote": "plato"
          }
        },
        {
          "span_term": {
            "quote":  "aristotle"
          }
        }
      ],
      "slop": 3,
      "in_order": true
    }
  }
}
```

| 参数 | 说明 |
|---|---|
| `clauses` | **多个** `span_term`（要靠近的词） |
| **`slop`** | 允许的**最大位置差**（本例 3） |
| **`in_order`** | `true` = **必须保持索引中的先后顺序**（Plato 在前、Aristotle 在后） |

> [!note] slop 调大的代价
> `slop: 10` 会**放宽约束、提高命中概率**，但 **span 查询的价值就在于"精确的词 + 精确的位置"** —— 原书提醒**要谨慎地（judiciously）调大 slop**。
> `in_order: false` 时，反过来搜 `Aristotle → Plato` 也能命中。

> [!info] 建议复习原书图表：第 456 页 - 图 12-10「Words expected to be at a specified distance apart」
> 一句话概括：Plato（位置 1）与 Aristotle（位置 5）之间隔了 `is my friend` 三个词，**位置差 = 3**；核心结论是 **span_near 的 slop 度量的是"两词之间的位置差"，而不是字符数**。

##### 12.8.4 The span_within query（p457）

**语义**：**小（little）块要被大（big）块包住** —— "某词是否夹在另外两个词之间"。

```json
GET quotes/_search
{
  "query": {
    "span_within": {
      "little": {
        "span_term": {
          "quote": "aristotle"
        }
      },
      "big": {
        "span_near": {
          "clauses": [
            {
              "span_term": {
                "quote": "friend"
              }
            },
            {
              "span_term": {
                "quote": "friend"
              }
            }
          ],
          "slop": 4,
          "in_order": true
        }
      }
    }
  }
}
```

- **`big` 块就是一个 `span_near` 查询**；**clause 数量没有限制**。下面这个版本用 **3 个 `friend`**，并把 `slop` 提到 **10**：

```json
GET quotes/_search
{
  "query": {
    "span_within": {
      "little": {
        "span_term": {
          "quote": "aristotle"
        }
      },
      "big": {
        "span_near": {
          "clauses": [
            { "span_term": { "quote": "friend" } },
            { "span_term": { "quote": "friend" } },
            { "span_term": { "quote": "friend" } }
          ],
          "slop": 10,
          "in_order": true
        }
      }
    }
  }
}
```

> [!info] 建议复习原书图表：第 457 页 - 图 12-11「Finding a word if it exists between other words」
> 一句话概括：Aristotle 被两个 `friend` 夹在中间；核心结论是 **span_within = "在一个查询里找另一个查询"**（little ⊂ big）。

##### 12.8.5 The span_or query（p458）

**语义**：**OR** —— 命中 `clauses` 里**一个或多个**即可。

```json
GET quotes/_search
{
  "query": {
    "span_or": {
      "clauses": [
        {
          "span_term": {
            "quote": "plato"
          }
        },
        {
          "span_term": {
            "quote": "friends"
          }
        },
        {
          "span_term": {
            "quote": "aristotle"
          }
        }
      ]
    }
  }
}
```

- 结果：**命中 Newton 那条名言**（Plato 与 Aristotle 都命中）。
- ⚠️ 注意：**`friends`（复数）不匹配** —— 文档里是 `friend`。但因为 **span_or 是 OR**，只要有一个命中就不失败。

#### 12.9 Specialized queries（p459）

| 专用查询 | 典型用途 |
|---|---|
| **`distance_feature`** | 给**靠近某个地点/日期**的结果**加分置顶** |
| **`percolate`** | **反向查询** —— 商品到货时提醒用户 |
| **`more_like_this`** | 找**相似文档** |
| **`pinned`** | 把指定文档**钉在结果顶部**（赞助位） |

##### 12.9.1 The distance_feature query（p460）

**语义**：结果**离给定原点（日期或地点）越近，相关性分越高**。

- **日期场景**：搜古典文学时，希望 **1813 年出版的书**（如《傲慢与偏见》）**排在前面** → 用 `distance_feature` 按**距 1813 这个日期的远近**加分。
- **地点场景**：搜炸鱼薯条餐厅，但希望**靠近 London Bridge 的 Borough Market** 的排前面。

> [!note] 字段类型要求
> 日期字段必须是 **`date`（或 `date_nanos`）**；位置字段必须是 **`geo_point`**。

**BOOSTING SCORES FOR NEARBY UNIVERSITIES USING GEOLOCATIONS（p461）**

需求：搜英国大学，但**给 London Bridge 周边 10 km 内的大学加分置顶**。

```json
PUT universities
{
  "mappings": {
    "properties": {
      "name":{
        "type": "text"
      },
      "location":{
        "type": "geo_point"
      }
    }
  }
}
PUT universities/_doc/1
{
  "name":"London School of Economics (LSE)",
  "location":[0.1165, 51.5144]
}
PUT universities/_doc/2
{
  "name":"Imperial College London",
  "location":[0.1749, 51.4988]
}
PUT universities/_doc/3
{
  "name":"University of Oxford",
  "location":[1.2544, 51.7548]
}
PUT universities/_doc/4
{
  "name":"University of Cambridge",
  "location":[0.1132, 52.2054]
}
```

> [!note] 坐标仍遵循 [lon, lat]
> 数组格式在 `geo_point` 里也是 **`[经度, 纬度]`**：LSE = `[0.1165, 51.5144]`（伦敦经度约 0.11，纬度约 51.5）。

```json
GET universities/_search
{
  "query": {
    "distance_feature": {
      "field": "location",
      "origin": [-0.0860, 51.5048],
      "pivot": "10 km"
    }
  }
}
```

| 属性 | 说明 |
|---|---|
| **`field`** | 文档里的 **`geo_point`** 字段（本例 `location`） |
| **`origin`** | **焦点**（经纬度）—— 本例 `[-0.0860, 51.5048]` = **London Bridge** |
| **`pivot`** | 距焦点的**距离**（本例 `10 km`） |

- 结果：返回 **LSE 与 Imperial College London** 两所；**离 London Bridge 更近的 LSE 得分更高、排在最前**。

> [!info] 建议复习原书图表：第 462 页 - 图 12-12「Map of London showing universities near London Bridge」
> 一句话概括：地图标出 London Bridge（与 Knightsbridge）以及 LSE、Imperial College 的大致距离；核心结论是 **`distance_feature` 不剔除结果，只是按"离原点多近"重新加权** —— 它是**加分器**而不是过滤器。

**BOOSTING THE SCORE USING DATES（p463）**

```json
PUT iphones
{
  "mappings": {
    "properties": {
      "name":{
        "type": "text"
      },
      "release_date":{
        "type": "date",
        "format": "dd-MM-yyyy"
      }
    }
  }
}
PUT iphones/_doc/1
{
  "name":"iPhone",
  "release_date":"29-06-2007"
}
PUT iphones/_doc/2
{
  "name":"iPhone 12",
  "release_date":"23-10-2020"
}
PUT iphones/_doc/3
{
  "name":"iPhone 13",
  "release_date":"24-09-2021"
}
PUT iphones/_doc/4
{
  "name":"iPhone 12 Mini",
  "release_date":"13-11-2020"
}
```

```json
GET iphones/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "match": {
            "name": "12"
          }
        }
      ],
      "should": [
        {
          "distance_feature": {
            "field": "release_date",
            "origin": "1-12-2020",
            "pivot": "30 d"
          }
        }
      ]
    }
  }
}
```

**结果（原样保留）**：

| `_id` | name | release_date | `_score` |
|---|---|---|---|
| **4** | **iPhone 12 Mini** | 13-11-2020 | **1.1876879** |
| 2 | iPhone 12 | 23-10-2020 | **1.1217185** |

> [!note] 为什么 Mini 赢
> `must`（name 含 12）产出 iPhone 12 与 iPhone 12 Mini；`should` 里的 `distance_feature` 以 **2020-12-01 ± 30 天**为锚加分。
> **iPhone 12 Mini 距锚点 17 天**，**iPhone 12 早了将近 5 周** → Mini 分更高。
> 注意 **pivot 的单位写法：`"30 d"`**（天）。

##### 12.9.2 The pinned query（p465）

**语义**：把指定文档**钉到结果集顶部** —— 也就是电商站常见的**赞助结果 / 广告位**。

```json
GET iphones/_search
{
  "query": {
    "pinned":{
      "ids":["1","3"],
      "organic":{
        "match":{
          "name":"iPhone 12"
        }
      }
    }
  }
}
```

| 组成 | 说明 |
|---|---|
| **`organic`** | **正常搜索部分**（本例 `match` 搜 iPhone 12，本应返回 iPhone 12 与 iPhone 12 Mini） |
| **`ids`** | **要额外附加并置顶的文档 ID 列表**（本例 `["1","3"]` = iPhone 与 iPhone 13） |

- 最终输出**多出两条**（iPhone、iPhone 13）—— 它们**并非 organic 查询的命中**，而是被**人为附加并合成（synthetically）了更高的相关性分**。

> [!warning] pinned 文档之间没有优先级
> 原书明确：**无法在多个 pinned 结果之间再排序** —— 它们**按查询里传入的 ID 顺序呈现**（`"ids":["1","3"]` 就是 1 在前、3 在后）。

##### 12.9.3 The more_like_this query（p466）

**场景**：Netflix / Amazon Prime Video 的 "**More Like This**"（相似推荐）。

```json
PUT profiles/_doc/1
{
  "name":"John Smith",
  "profile":"John Smith is a capable carpenter"
}
PUT profiles/_doc/2
{
  "name":"John Smith Patterson",
  "profile":"John Smith Patterson is a pretty plumber"
}
PUT profiles/_doc/3
{
  "name":"Smith Sotherby",
  "profile":"Smith Sotherby is a gentle painter"
}
PUT profiles/_doc/4
{
  "name":"Frances Sotherby",
  "profile":"Frances Sotherby is a gentleman"
}
```

```json
GET profiles/_search
{
  "query": {
    "more_like_this": {
      "fields": ["name", "profile"],
      "like": "Sotherby",
      "min_term_freq": 1,
      "max_query_terms": 12,
      "min_doc_freq":1
    }
  }
}
```

| 参数 | 说明 |
|---|---|
| **`like`** | 输入的**样本文本**（本例 "Sotherby"） |
| **`fields`** | 用样本文本去比对的字段 |
| **`min_term_freq`** | 词项最小频率（**默认 2**，此处改 1） |
| **`max_query_terms`** | 查询选取的**最大词项数**（本例 12） |
| **`min_doc_freq`** | 最小文档频率（本例 1） |

> [!info] 建议复习原书图表：第 466 页 - 图 12-13「Viewing More Like This movies」
> 一句话概括：浏览《Paddington 2》时下方出现的 More Like This 影片列表；核心结论是 **`more_like_this` 的输入是"一段文本/一个文档"，输出是"与之相似的文档"**，典型用途包括相似名言、相似论文（COVID ↔ SARS）、相似电影。

##### 12.9.4 The percolate query（p467）

> [!abstract] 反向查询（本章最难的概念）
> **普通查询**：索引里存**文档** → 发一个**查询**进去 → 得到文档。
> **percolate 查询**：索引里存**查询** → 发一个**文档**进去 → 得到**哪些查询命中了这个文档**。
> 用途：用户搜"Python in Action"没货 → **把这条失败的查询存进 percolator 索引** → 将来 Python 书到货时，把这本书（文档）发给 percolator → **命中 → 通知用户到货**。

> [!info] 建议复习原书图表：第 468 页 - 图 12-14「Normal vs. percolate queries」
> 一句话概括：左半边是 **employees 索引**（存文档 → 发查询搜文档），右半边是 **employees_percolator 索引**（存查询 → 发文档搜查询）；核心结论是 **percolator 就是把"文档与查询"的主客关系颠倒过来**。

**第 1 步：正常索引里先没有这本书**

```json
PUT tech_books/_doc/1
{
  "name":"Effective Java",
  "tags":["Java","Software engineering", "Programming"]
}
PUT tech_books/_doc/2
{
  "name":"Elasticsearch crash course",
  "tags":["Elasticsearch","Software engineering", "Programming"]
}
PUT tech_books/_doc/3
{
  "name":"Java Core Fundamentals",
  "tags":["Java","Software"]
}
GET tech_books/_search
{
  "query": {
    "match": {
      "name": "Python"
    }
  }
}
```

→ 搜 Python **无结果**，用户失望离开。

**第 2 步：建一个 percolator 索引存"查询"**

```json
PUT tech_books_percolator
{
  "mappings": {
    "properties": {
      "query": {
        "type": "percolator"
      },
      "name": {
        "type": "text"
      },
      "tags": {
        "type": "text"
      }
    }
  }
}
```

| 设计要点 | 说明 |
|---|---|
| `query` 字段 | **存放用户（失败的）查询**，其**数据类型必须是 `percolator`** |
| `name` / `tags` | **照抄原 `tech_books` 索引的字段定义** —— 因为将来要用这些字段做匹配 |

**第 3 步：把失败查询"当文档"存进去**

```json
PUT tech_books_percolator/_doc/1
{
  "query" : {
    "match":{
      "name":"Python"
    }
  }
}
```

- 这**不是普通文档**，而是**一条 match 查询**被索引进 percolator（文档 ID 1）。现实中**所有无结果的查询都会不断沉淀到这个索引里**。

**第 4 步：到货 → 把新书索引进 `tech_books`**

```json
PUT tech_books/_doc/4
{
  "name":"Python in Action",
  "tags":["Python","Software Programming"]
}
```

**第 5 步：拿这本书去 percolator 索引里"反查"**

```json
GET tech_books_percolator/_search
{
  "query": {
    "percolate": {
      "field": "query",
      "document": {
        "name":"Python in Action",
        "tags":["Python","Software Programming"]
      }
    }
  }
}
```

| 输入 | 说明 |
|---|---|
| **`field`** | 值为 `"query"` —— 对应 percolator mapping 里那个 `percolator` 类型的字段 |
| **`document`** | **刚刚索引进 `tech_books` 的那篇文档** |

→ 命中之前存的那条 "Python" 查询 → **可以通知用户：你要的书到货了！**

> [!tip] 工程落点
> 可以在 percolator 索引里**给每条查询带上 user ID**，命中后就能精确定位要通知谁。
> 原书提醒：**必须有自动/半自动/手动的流程来保证"用户行为"与"percolator 索引里的数据"同步** —— 这是 percolator 落地最容易忽略的一环。

#### Summary（p471-472）

> [!note] 第 12 章 9 条结论（原书 Summary）
> 1. ES 支持 **`geo_point`** 与 **`geo_shape`** 两种地理数据类型。
> 2. 地理查询用**经纬度坐标**取地点与地址。
> 3. **`geo_bounding_box`** 取**地理矩形**内的地址（左上 + 右下两点）。
> 4. **`geo_distance`** 取以某点为**圆心、给定半径**的圆形区域内的地点。
> 5. **`geo_shape`** 取落在给定 **envelope**（由坐标围成）内的地点。
> 6. **`geo_shape`** 也能搜索**直角坐标系（笛卡尔平面）下的 2D 形状**。
> 7. **span 查询**是处理**词元/单词位置**的高级查询：`span_first`、`span_within`、`span_near` 等。
> 8. **`distance_feature`**：离给定焦点（日期/地点）越近 → 分越高 → 优先级越高。
> 9. **`pinned`**：把额外的（**甚至不匹配的**）文档绑进结果集 → 制造**赞助搜索结果**；**`more_like_this`** 找相似结果；**`percolate`** 让用户在未来收到"之前没结果"的通知。

---

## 第七篇 聚合分析与运维调优（第 13-15 章）

### 第 13 章 Aggregations（p473）

> [!abstract] 本章主线
> **搜索（search）与 分析（analytics）是一枚硬币的两面**：搜索是"按条件找文档"，分析是"**退一步、从高处看数据，得出统计与结论**"。
> ES 把 **聚合** 分成三类：**metric（指标）**、**bucket（分桶）**、**pipeline（管道）**。

> [!tip] 本章考点
> ① metric / bucket / pipeline 三类聚合的分工；② metric：`sum`、`min`、`max`、`avg`、`cardinality`、`stats`、`percentiles`；③ bucket：`terms`、`range`、`date_range`、`histogram`、`date_histogram`；④ **pipeline 聚合吃的是"其它聚合的输出"**；⑤ `size: 0` 只要聚合不要文档。

**三类聚合（原书定义）**

| 类别 | 语义 | 例子 |
|---|---|---|
| **Metric aggregations** | 产出**指标**：sum、average、minimum、maximum、top hits、mode 等。**多为单值** | "上月所有商品销售额之和？"、"API 错误的最小值？"、"Top 搜索命中？" |
| **Bucket aggregations** | **分桶**：把数据切成给定集合 | 按注册年份分车、按年级分学生；`histogram`、`range`、`terms`、`filters` 都属此类 |
| **Pipeline aggregations** | **吃其它聚合的输出**，再做复杂统计 | 移动平均（moving averages）、导数（derivatives）等 |

- 本章代码：http://mng.bz/wvZg

#### 13.1 Overview（p474）

##### 13.1.1 The endpoint and syntax（p474）

> [!note] 聚合复用 `_search` 端点
> 请求体里用 **`aggregations`（简写 `aggs`）** 对象取代 `query` 对象即可。

```json
GET <index_name>/_search
{
  "aggregations|aggs": {
    "NAME": {
      "AGG_TYPE": {}
    }
  }
}
```

| 组成 | 说明 |
|---|---|
| `aggs` | 告诉 ES 这是一次**聚合调用** |
| **`NAME`** | **用户自定义**的聚合名（响应里作为结果键出现） |
| **`AGG_TYPE`** | 聚合类型：`sum`、`min`、`max`、`range`、`terms`、`histogram`…… |

##### 13.1.2 Combining searches and aggregations（p475）

```json
GET <index_name>/_search
{
  "query": {
    "QUERY_TYPE": {
      "FIELD": "TEXT"
    }
  },
  "aggs": {
    "NAME": {
      "AGG_TYPE": {}
    }
  }
}
```

> [!note] scoped aggregation（带作用域的聚合）
> **聚合的作用域 = query 的输出**。
> **不写 query → 聚合作用于请求 URL 里索引的**全部文档**。**

##### 13.1.3 Multiple and nested aggregations（p475）

- 可以**同时跑多个聚合**（例如"iPhone 14 每日销量的 histogram" + "整月销量的 sum"）。
- 也可以**嵌套聚合**：histogram 分出的桶**再按日期分桶**，或**对每个桶求 min/max**。
- 机制：**上层桶的聚合结果 → 喂给下一层桶继续聚合**。

##### 13.1.4 Ignoring results（p476）

```json
GET tv_sales/_search
{
  size = 0
  "aggs": {
        <<your query goes here>>
      }
    }
  }
}
```

> [!warning] 跑聚合一定记得 `size: 0`
> **默认情况下源文档会跟着聚合结果一起返回**。跑聚合时我们**只关心聚合值**，所以设 **`size = 0`** 抑制源文档。本章后续示例**全部使用这个参数**。
> ⚠️ 原书这段代码是伪代码（`size = 0` 不是合法 JSON，且花括号层数不对）；**正确写法是 `"size": 0,`**。

#### 13.2 Metric aggregations（p476）

**单值 vs 多值**：

| 类型 | 输出 | 例子 |
|---|---|---|
| **单值 metric** | 一个值 | `min`、`max`、`avg`、`sum` |
| **多值 metric** | 多个值 | **`stats`**、**`extended_stats`** |

##### 13.2.1 Sample data（p477）

```json
PUT tv_sales/_bulk
{"index":{"_id":"1"}}
{"brand": "Samsung","name":"UHD TV","size_inches":65,"price_gbp":1400, "sales":17}
{"index":{"_id":"2"}}
{"brand":"Samsung","name":"UHD TV","size_inches":45,"price_gbp":1000, "sales":11}
{"index":{"_id":"3"}}
{"brand":"Samsung","name":"UHD TV","size_inches":23,"price_gbp":999, "sales":14}
{"index":{"_id":"4"}}
{"brand":"LG","name":"8K TV","size_inches":65,"price_gbp":1499,"sales":13}
{"index":{"_id":"5"}}
{ "brand":"LG","name":"4K TV","size_inches":55,"price_gbp":1100,"sales":31}
{"index":{"_id":"6"}}
{"brand":"Philips","name":"8K TV","size_inches":65,"price_gbp":1800, "sales":23}
{"index":{"_id":"7"}}
{"name":"8K TV","size_inches":65,"price_gbp":2000,"sales":23}
{"index":{"_id":"9"}}
{"name":"8K TV","size_inches":65,"price_gbp":2000,"sales":23, "best_seller":true}
{"index":{"_id":"10"}}
{"name":"4K TV","size_inches":75,"price_gbp":2200,"sales":14, "best_seller":false}
```

> [!note] 数据集细节（后面多次用到）
> - 共 **10 条**；**`best_seller` 只在最后两条上有值**；
> - 注意 **ID 从 7 直接跳到 9**（**没有 _id 8**）；
> - 数据下载地址 http://mng.bz/7DQ4 。

##### 13.2.2 The value_count metric（p477）

```json
GET tv_sales/_search
{
  size = 0
  "aggs": {
    "total–number-of-values": {
      "value_count": {
        "field": "best_seller"
      }
    }
  }
}
```

```json
"aggregations" : {
    "total-values" : {
      "value" : 2
    }
  }
```

- 含义：**`best_seller` 字段有 2 个值（2 篇文档）**。
- ⚠️ 原书前后不一致：请求里聚合名是 **`total–number-of-values`**，响应里却是 **`total-values`**。

> [!warning] value_count 不去重
> `value_count` **不挑唯一值、不去重** —— 它统计的是"该字段在文档集里出现了多少次值"。要唯一值请用 **`cardinality`**（13.2.8）。

**Aggregations on text fields are not optimized（p478，必考）**

> [!note] 报错原文（原样保留）
> ```
> "type" : "illegal_argument_exception",
> "reason" : "Text fields are not optimised for operations that require
>   per-document field data like aggregations and sorting, so these
>   operations are disabled by default. Please use a keyword field
>   instead. Alternatively, set fielddata=true on [name] in order to
>   load field data by uninverting the inverted index. Note that this
>   can use significant memory."
> ```

| 方案 | 做法 | 评价 |
|---|---|---|
| **① 开 fielddata** | `"name":{"type":"text","fielddata": true}` | **不推荐** —— 数据要**通过反转倒排索引加载到节点内存**，**可能引发性能问题** |
| **② 用 multi-field 加 keyword**（推荐） | 字段同时声明 `text` + `keyword`，聚合走 `.keyword` | **推荐** —— keyword 类型天然支持聚合 |

```json
PUT tv_sales_with_field_data
{
  "mappings": {
    "properties": {
      "name":{
        "type": "text",
        "fielddata": true
      }
    }
  }
}
```

> [!warning] 结论
> **聚合、排序、scripting 都不要在 `text` 字段上做** —— 默认被 ES 禁止。**正解是 keyword 多字段**（呼应第 4 章 **映射** 与第 11 章 11.1.1 的设计）。

##### 13.2.3 The avg metric（p479）

```json
GET tv_sales/_search
{
  "size": 0,
  "aggs": {
    "tv_average_price": {
      "avg": {
        "field": "price_gbp"
      }
    }
  }
}
```

```json
"aggregations" : {
  "tv_average_price" : {
    "value" : 1555.3333333333333
  }
}
```

- 全部电视均价约 **£1555**。

##### 13.2.4 The sum metric（p480）

```json
GET tv_sales/_search
{
  "size": 0,
  "aggs": {
    "tv_total_price": {
      "sum": {
        "field": "price_gbp"
      }
    }
  }
}
```

- 结果：**£13,998**（全部电视价格之和）。

##### 13.2.5 The min and max metrics（p480）

```json
GET tv_sales/_search
{
  "size": 0,
  "aggs": {
    "cheapest_tv_price": {
      "min": {
        "field": "price_gbp"
      }
    }
  }
}
```

- 最便宜的电视：**£999**。

```json
GET tv_sales/_search
{
  "size": 0,
  "aggs": {
    "best_seller_tv_by_sales": {
      "max": {
        "field": "sales"
      }
    }
  }
}
```

- 销量最好的电视：**LG 的 8K TV，48 次销售**。

> [!warning] ⚠️ 原文数据自相矛盾（如实标注）
> 13.2.4 说总价 **£13,998**，但 13.2.6 的 `stats` 在同一字段 `price_gbp` 上给出 **`sum = 7798.0`、`count = 6`**；而 13.2.3 的 avg 又是 **1555.33**。
> 手工核算：1400+1000+999+1499+1100+1800+2000+2000+2200 = **13,998**（**9 条有价格**）。
> **7798 / 6 与 13,998 / 9 无法同时成立**，`stats` 的 `count=6` 也与 13.2.8 说"有 4 个唯一品牌（Samsung、LG、Philips、**Panasonic**）"对不上（数据里根本没有 Panasonic）。
> **原稿示例数据与结果多处不一致，复习时以"理解聚合语义"为主，不要背具体数字。**

##### 13.2.6 The stats metric（p481）

```json
GET tv_sales/_search
{
  "size": 0,
  "aggs": {
    "common_stats":{
      "stats": {
        "field": "price_gbp"
      }
    }
  }
}
```

```json
"aggregations" : {
  "common_stats" : {
    "count" : 6,
    "min" : 999.0,
    "max" : 1800.0,
    "avg" : 1299.6666666666667,
    "sum" : 7798.0
  }
}
```

> [!note] stats = 一次拿五个
> **`count` / `min` / `max` / `avg` / `sum`** 同时返回 —— 想"一屏看基础统计"就用它。

##### 13.2.7 The extended_stats metric（p482）

```json
GET tv_sales/_search
{
  "size": 0,
  "aggs": {
    "additional_stats":{
      "extended_stats": {
        "field": "price_gbp"
      }
    }
  }
}
```

- **`extended_stats` = `stats` + 三个高级统计量**：**`sum_of_squares`（平方和）、`variance`（方差）、`standard_deviation`（标准差）**。

> [!info] 建议复习原书图表：第 483 页 - 图 13-1「The extended statistics on the price_gbp field」
> 一句话概括：响应里除常规 avg/min/max 外还给出方差、标准差、平方和等；核心结论是 **`extended_stats` 用于需要离散程度（而不只是集中趋势）的分析场景**。

##### 13.2.8 The cardinality metric（p483）

```json
GET tv_sales/_search
{
  "size": 0,
  "aggs": {
    "unique_tvs": {
      "cardinality": {
        "field": "brand.keyword"
      }
    }
  }
}
```

```json
"aggregations" : {
  "unique_tvs" : {
    "value" : 4
  }
}
```

- 唯一品牌数：**4**（原书说 Samsung、LG、Philips、Panasonic）。

> [!warning] cardinality 是近似值
> ES 的数据是**分布式**的，**精确去重计数**需要把数据取回内存哈希集，**代价高昂** → 所以 **`cardinality` 走近似算法**。
> **唯一值计数可能不精确，但很接近。**

#### 13.3 Bucket aggregations（p484）

**语义**：**分组（grouping）**操作 —— 把数据**归类到桶（bucket）**里。

| 例子 | 分桶方式 |
|---|---|
| 马拉松选手按年龄分组 | 21–30、31–40、41–50 |
| 学校按督导评级分 | good / outstanding / exceptional |
| 每月/每年新建住房数 | 时间区间 |

- 本节数据复用**图书数据**（http://mng.bz/mVZ0），`books` 索引：

```json
POST _bulk
{"index":{"_index":"books","_id":"1"}}
{"title": "Core Java Volume I – Fundamentals","author": "Cay S. Horstmann",
 "edition": 11, "synopsis": "Java reference book that offers a detailed
 explanation of various features of Core Java, including exception
 handling, interfaces, and lambda expressions. Significant highlights
 of the book include simple language, conciseness, and detailed
 examples.","amazon_rating": 4.6,"release_date": "2018-08-27",
 "tags": ["Programming Languages, Java Programming"]}
{"index":{"_index":"books","_id":"2"}}
{"title": "Effective Java","author": "Joshua Bloch", "edition": 3,"synopsis":
  "A must-have book for every Java programmer and Java aspirant,
 Effective Java makes up for an excellent complementary read with other
 Java books or learning material. The book offers 78 best practices to
 follow for making the code better.", "amazon_rating": 4.7,
 "release_date": "2017-12-27", "tags": ["Object Oriented Software Design"]}
```

> [!note] 原书自述
> 开箱即用的分桶聚合**至少有两打（two dozen）**，全部罗列会很无聊重复；**理解概念 + 跟文档**即可。

##### 13.3.1 Histograms（p484）

**语义**：**按固定间隔（interval）**把文档切成一串桶 —— 就是柱状图背后的数据结构。

```json
GET books/_search
{
  "size": 0,
  "aggs": {
    "ratings_histogram": {
      "histogram": {
        "field": "amazon_rating",
        "interval": 1
      }
    }
  }
}
```

| 响应字段 | 含义 |
|---|---|
| **`key`** | **桶的分类值**（区间起点） |
| **`doc_count`** | 落进该桶的**文档数** |

- 本例结果：**评分 2–3 的书 2 本**、**评分 3–4 的书 35 本**……

> [!info] 建议复习原书图表：第 485 页 - 图 13-2（histogram 响应）
> 一句话概括：响应是一串 `{key, doc_count}` 桶；核心结论是 **histogram 用 `interval` 自动生成等距桶** —— 想按"每 1 分一段"看评分分布就用它。

**THE DATE HISTOGRAM（p486）**

```json
GET books/_search
{
  "size":0,
  "aggs": {
    "release_year_histogram": {
      "date_histogram": {
        "field": "release_date",
        "calendar_interval": "year"
      }
    }
  }
}
```

**响应（原样保留）**：

```json
{
  "key_as_string" : "2020-01-01T00:00:00.000Z",
  "key" : 1577836800000,
  "doc_count" : 5
},
{
  "key_as_string" : "2021-01-01T00:00:00.000Z",
  "key" : 1609459200000,
  "doc_count" : 6
},
{
  "key_as_string" : "2022-01-01T00:00:00.000Z",
  "key" : 1640995200000,
  "doc_count" : 3
}
```

- **2020 年 5 本、2021 年 6 本、2022 年 3 本**。

> [!info] 建议复习原书图表：第 486 页（Kibana Dashboard 中的 histogram）
> 一句话概括：同一份聚合数据在 Kibana Dashboard 里用 **interval = 0.5** 画成柱状图；核心结论是 **ES 只返回 JSON 桶数据，"把它画成图"是客户端（Kibana）的职责** —— 这正是 **聚合** 与可视化的分工边界。

**两种 interval（重点对比，p487-488）**

| 类型 | 是否日历感知 | 可用单位 | 能否用倍数 |
|---|---|---|---|
| **`calendar_interval`** | ✅ **日历感知**（考虑夏令时、每月天数） | `year`、`quarter`、`month`、`week`、`day`、`hour`、`minute`、`second`、`millisecond`；也能写 `1y`、`1q`、`1M`、`1w`、`1d`、`1h`、`1m` | ❌ **不能**用 `5y`、`4q` 这类倍数 |
| **`fixed_interval`** | ❌ 不感知日历 | `d`、`h`、`m`、`s`、`ms`（如 `365d`、`12h`） | ✅ 可以写任意固定值 |

> [!warning] calendar_interval 写倍数会解析失败（原书给出报错原文）
> `"calendar_interval": "4q"` → **`"The supplied interval [4q] can not be parsed as a calendar interval"`**。
> 因为 **`fixed_interval` 没有"月/年/季度"这类单位**（它们依赖日历）。

```json
GET books/_search
{
  "size":0,
  "aggs": {
    "release_date_histogram": {
      "date_histogram": {
        "field": "release_date",
        "fixed_interval": "730d"
      }
    }
  }
}
```

**响应（原样保留）**：

```json
{ "key_as_string" : "2017-12-20T00:00:00.000Z", "key" : 1513728000000, "doc_count" : 11 },
{ "key_as_string" : "2019-12-20T00:00:00.000Z", "key" : 1576800000000, "doc_count" : 11 },
{ "key_as_string" : "2021-12-19T00:00:00.000Z", "key" : 1639872000000, "doc_count" : 3 }
```

> [!note] fixed_interval 的起点规则（原书 NOTE，必记）
> **`fixed_interval` 的区间从"第一篇文档的日期"开始**，之后不断累加该间隔。
> 例：若 `publish_date = 25-12-2020`、interval = month，则区间是 **25-12-2020 → 25-01-2021 → 25-02-2021**……
> 原书对比：`calendar_interval: 1y` 的 key 从 **2005-01-01** 开始；`fixed_interval: 365d` 的 key 从**第一条发布日期 2004-12-23** 开始，第二个桶是 **2005-12-23**。

##### 13.3.2 Child-level aggregations（p489）

**语义**：桶内再做聚合（sub-aggregation）。例：**按年分桶 + 每个桶算平均评分**。

```json
GET books/_search
{
  "size":0,
  "aggs": {
    "release_date_histogram": {
      "date_histogram": {
        "field": "release_date",
        "calendar_interval": "1y"
      },
      "aggs": {
        "avg_rating_per_bucket": {
          "avg": {
            "field": "amazon_rating"
          }
        }
      }
    }
  }
}
```

| 层级 | 角色 |
|---|---|
| 外层 `release_date_histogram` | 按 `calendar_interval: 1y` 产出年度桶 |
| 内层 `avg_rating_per_bucket` | **以每个桶为作用域**，跑 `avg` |

> [!info] 建议复习原书图表：第 490 页 - 图 13-3「Finding the average rating per bucket (sub-aggregation)」
> 一句话概括：每个年度桶里多出一个 `avg_rating_per_bucket` 对象；核心结论是 **子聚合的作用域 = 父聚合产出的单个桶**，这是"嵌套聚合"的基本单位。

##### 13.3.3 Custom range aggregations（p490）

**语义**：**用户自定义区间**（histogram 只能等距，range 可以不等距）。例：年龄分 **18–21 / 22–49 / 50+** 三段。

```json
GET books/_search
{
  "size": 0,
  "aggs": {
    "book_ratings_range": {
      "range": {
        "field": "amazon_rating",
        "ranges": [
          {
            "from": 1,
            "to": 4
          },
          {
            "from": 4,
            "to": 5
          }
        ]
      }
    }
  }
}
```

**响应（原样保留）**：

```json
"aggregations" : {
  "book_ratings_range" : {
    "buckets" : [
    {
      "key" : "1.0-4.0",
      "from" : 1.0,
      "to" : 4.0,
      "doc_count" : 2
    },
    {
      "key" : "4.0-5.0",
      "from" : 4.0,
      "to" : 5.0,
      "doc_count" : 35
    }
  ]
 }
}
```

> [!warning] 区间是**左闭右开**（原书 NOTE）
> **`from` 包含，`to` 不包含**。所以 4.0 分的书落在 `4.0-5.0` 桶，不在 `1.0-4.0` 桶。

**IP 专用版本 `ip_range`（p491）**：

```json
GET networks/_search
{
  "aggs": {
    "my_ip_addresses_custom_range": {
      "ip_range": {
        "field": "localhost_ip_address",
        "ranges": [
          {
            "to": "192.168.0.10",
            "from": "192.168.0.20"
          },
          {
            "to": "192.168.0.20",
            "from": "192.168.0.100"
          }
        ]
      }
    }
  }
}
```

- 字段类型必须是 **`ip`**。⚠️ 原书注明：**这段代码只是演示，作者并没有准备 `networks` 索引与 `localhost_ip_address` 字段**。
- ⚠️ 另注：原书这两条 range 的 **from/to 写反了**（前一条 `from` 是 .20、`to` 是 .10），正文却说"第一条包含 192.168.0.10 到 192.168.0.20"。**属原稿笔误**。

##### 13.3.4 The terms aggregation（p492）

**语义**：**按词项分桶** —— 例如"每个作者写了几本书"。

```json
GET books/_search?size=0
{
  "aggs": {
    "author_book_count": {
      "terms": {
        "field": "author.keyword"
      }
    }
  }
}
```

**响应（原样保留）**：

```json
"buckets" : [
  { "key" : "Herbert Schildt", "doc_count" : 2 },
  { "key" : "Mike McGrath",    "doc_count" : 2 },
  { "key" : "Terry Norton",    "doc_count" : 2 },
  { "key" : "Adam Scott",      "doc_count" : 1 }
..
]
```

> [!warning] terms 默认只返回 top 10
> 要更多结果必须显式设 **`size`**：

```json
GET books/_search?size=0
{
  "aggs": {
    "author_book_count": {
      "terms": {
        "field": "author.keyword",
        "size": 25
      }
    }
  }
}
```

- `size: 25` → 取 25 个作者及其著作数。
- 再次印证 13.2.2：**聚合字段要用 `.keyword`**，不能用 `text`。

##### 13.3.5 The multi-terms aggregation（p493）

**语义**：**按多个键组合分桶**（`terms` 只能单键）。

```json
GET books/_search?size=0
{
  "aggs": {
    "author_title_map": {
      "multi_terms": {
        "terms": [
          {
            "field": "author.keyword"
          },
          {
            "field": "title.keyword"
          }
        ]
      }
    }
  }
}
```

**响应（原样保留）**：

```json
{
  "key" : [ "Adam Scott", "JavaScript Everywhere" ],
  "key_as_string" : "Adam Scott|JavaScript Everywhere",
  "doc_count" : 1
},
{
  "key" : [ "Al Sweigart", "Automate The Boring Stuff With Python" ],
  "key_as_string" : "Al Sweigart|Automate The Boring Stuff With Python",
  "doc_count" : 1
}
```

> [!note] key 的两种表示
> **`key`** = 字段数组；**`key_as_string`** = 用 **管道符 `|`** 拼接的字符串。二者等价，后者便于展示/分组。
> 原书建议动手：把 terms 换成 `tags` + `title`，可以看到**同一 tag 下挂着多本书**。

#### 13.4 Parent and sibling aggregations（p494）

> [!abstract] 为什么要先讲 parent / sibling
> 因为 **pipeline 聚合（13.5）建立在它们之上**。

| 类型 | 定义 | 结果去哪了 |
|---|---|---|
| **Parent aggregation** | 有**子聚合**，父聚合吃子聚合的输入产出**新桶** | **新桶被塞进已有桶内部** |
| **Sibling aggregation** | **同一层级**定义的多个聚合 | **新聚合/新桶产生在根聚合层级** |

##### 13.4.1 Parent aggregations（p495）

```json
GET coffee_sales/_search
{
  "size": 0,
  "aggs": {
    "coffee_sales_by_day": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "1d"
      },
      "aggs": {
        "cappuccino_sales": {
          "sum": {
            "field": "sales.cappuccino"
          }
        }
      }
    }
  }
}
```

- **`coffee_sales_by_day`（父）** = 按天分桶；**`cappuccino_sales`（子）** = 在每个日桶里对 `sales.cappuccino` 求和。
- 结构特征：**子聚合 `aggs` 与父聚合的 `date_histogram` 处于同一缩进层**。

> [!info] 建议复习原书图表：第 495-496 页 - 图 13-4「Parent aggregations visualized」与 图 13-5「New buckets created inside existing buckets」
> 一句话概括：子聚合产出的桶**被"塞进"（tucked under）父级 date_histogram 的桶里**；核心结论是 **parent = 纵向加深**（桶里再长桶）。

##### 13.4.2 Sibling aggregations（p496）

```json
GET coffee_sales/_search
{
  "size": 0,
  "aggs": {
    "coffee_date_histogram": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "1d"
      }
    },
    "total_sale_of_americanos":{
      "sum": {
        "field": "sales.americano"
      }
    }
  }
}
```

- 两个聚合**定义在同一个 `aggs` 层里**（`coffee_date_histogram` 与 `total_sale_of_americanos` 并列）→ **sibling**。

> [!info] 建议复习原书图表：第 497 页 - 图 13-6「Sibling aggregations on the query side」与 图 13-7
> 一句话概括：与 parent 不同，**sibling 的新桶创建在"根聚合层级"**，不会塞进别的桶里；核心结论是 **sibling = 横向并列**（各自独立输出）。

#### 13.5 Pipeline aggregations（p497）

**语义**：把多个聚合**串起来**，产出**新的指标或新的桶**。例如**在所有桶里再找最大/最小值**。

- metric 与 bucket 聚合**无法把聚合串起来**（例如"网络星期一大促期间的每小时**移动平均**销量"）。
- **pipeline 聚合**工作在**其它聚合的输出**上，**而不是文档或字段**上。

##### 13.5.1 Pipeline aggregation types（p498）

| 类型 | 定义 |
|---|---|
| **Parent pipeline** | 吃**子聚合**的输入 → 产出**新桶/新聚合** → **加到已有桶里** |
| **Sibling pipeline** | 在**同一层级**产出**新聚合** |

##### 13.5.2 Sample data（p498）

```json
PUT coffee_sales/_bulk
{"index":{"_id":"1"}}
{"date":"2022-09-01","sales":{"cappuccino":23,"latte":12,"americano":9,
 "tea":7},"price":{"cappuccino":2.50,"latte":2.40,"americano":2.10,
 "tea":1.50}}
{"index":{"_id":"2"}}
{ "date":"2022-09-02","sales":{"cappuccino":40,"latte":16,"americano":19,
 "tea":15},"price":{"cappuccino":2.50,"latte":2.40,"americano":2.10,
 "tea":1.50}}
```

- 数据地址 http://mng.bz/6D45

##### 13.5.3 Syntax for pipeline aggregations（p498）

> [!note] 核心机制：`buckets_path`
> pipeline 聚合必须**引用其它聚合**，引用方式就是 **`buckets_path`**（由聚合名 + 分隔符组成）。
> **`buckets_path` 就是"告诉 pipeline 从哪儿取输入"的指针。**

| 场景 | 写法 | 例子 |
|---|---|---|
| **Parent pipeline** | **直接写父级聚合名** | `"buckets_path": "cappuccino_sales"` |
| **Sibling pipeline** | 用 **`>`**（聚合分隔符）串联多层 | `"buckets_path": "sales_by_coffee>cappuccino_sales"` |

> [!info] 建议复习原书图表：第 499 页 - 图 13-8「Parent pipeline aggregation buckets_path setting」与 图 13-9「Sibling pipeline aggregation buckets_path setting」
> - 图 13-8：`total_cappuccinos` 这个 `cumulative_sum` 通过 `buckets_path: cappuccino_sales` 引用父聚合。
> - 图 13-9：`max_bucket`（sibling）通过 **`sales_by_coffee>cappuccino_sales`** 引用嵌在兄弟聚合里的指标。
> 核心结论：**`>` 是聚合分隔符，用来跨层级定位"路径"** —— 这是 pipeline 聚合唯一的难点。

##### 13.5.4 Available pipeline aggregations（p500）

**Table 13.1：Parent pipeline aggregations（原样保留）**

| Name | Description |
|---|---|
| Buckets script (`buckets_script`) | 在多桶聚合上**执行脚本** |
| Bucket selector (`bucket_selector`) | 执行脚本**挑选**当前桶 |
| Bucket sort (`bucket_sort`) | **排序**桶 |
| Cumulative cardinality (`cumulative_cardinality`) | 检查**新增的唯一值**（累计基数） |
| Cumulative sum (`cumulative_sum`) | 求某指标的**累计和** |
| Derivative (`derivative`) | 求 histogram / date_histogram 中某指标的**导数** |
| Inference (`inference`) | 用**预训练模型**做推理 |
| Moving function (`moving_function`) | 在**滑动窗口**上执行自定义脚本 |
| Moving percentiles (`moving_percentiles`) | 类似 moving_function，但按**百分位**计算 |
| Normalize (`normalize`) | 计算给定桶的**归一化值** |
| Serial difference (`serial_diff`) | 计算指标的**串行差分** |

**Table 13.2：Sibling pipeline aggregations（原样保留）**

| Name | Description |
|---|---|
| Average (`avg_bucket`) | 计算兄弟指标的**平均值** |
| Bucket count (`bucket_count_ks_test`) | 在分布上计算 **Kolmogorov–Smirnov 统计量** |
| Bucket correlation (`bucket_correlation`) | 执行**相关函数** |
| Change point (`change_point`) | 检测指标中的**骤降与变化点** |
| Extended stats (`extended_stats`) | 计算**多个统计函数** |
| **Max bucket (`max_bucket`)** | 找出**值最大的桶** |
| **Min bucket (`min_bucket`)** | 找出**值最小的桶** |
| Percentiles bucket (`percentiles_bucket`) | 计算指标的**百分位** |
| Stats bucket (`stats_bucket`) | 计算指标的**常用统计** |
| Sum bucket (`sum_bucket`) | 计算指标的**总和** |

##### 13.5.5 The cumulative_sum parent aggregation（p501）

**需求**：不是"每天的销量"，而是"**从开业第一天起、逐日累计**的卡布奇诺总数"。

```json
GET coffee_sales/_search
{
  "size": 0,
  "aggs": {
    "sales_by_coffee": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "1d"
      },
      "aggs": {
        "cappuccino_sales": {
          "sum": {
            "field": "sales.cappuccino"
          }
        },
        "total_cappuccinos": {
          "cumulative_sum": {
            "buckets_path": "cappuccino_sales"
          }
        }
      }
    }
  }
}
```

**响应（原样保留）**：

```json
"aggregations" : {
    "sales_by_coffee" : {
      "buckets" : [
        {
          "key_as_string" : "2022-09-01T00:00:00.000Z",
          "key" : 1661990400000,
          "doc_count" : 1,
          "cappuccino_sales" : { "value" : 23.0 },
          "total_cappuccinos" : { "value" : 23.0 }
        },
        {
          "key_as_string" : "2022-09-02T00:00:00.000Z",
          "key" : 1662076800000,
          "doc_count" : 1,
          "cappuccino_sales" : { "value" : 40.0 },
          "total_cappuccinos" : { "value" : 63.0 }
        }
      ]
    }
  }
```

> [!note] 为什么它叫 parent pipeline
> 因为它**作用在父聚合 `cappuccino_sales` 的作用域内**。
> **第 2 天 total = 63 = 第 1 天 23 + 第 2 天 40** —— 累计和被**加进已有桶里**。

##### 13.5.6 The max_bucket and min_bucket sibling pipeline aggregations（p502）

```json
GET coffee_sales/_search
{
  "size": 0,
  "aggs": {
    "sales_by_coffee": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "1d"
      },
      "aggs": {
        "cappuccino_sales": {
          "sum": {
            "field": "sales.cappuccino"
          }
        }
      }
    },
    "highest_cappuccino_sales_bucket":{
      "max_bucket": {
        "buckets_path": "sales_by_coffee>cappuccino_sales"
      }
    }
  }
}
```

**响应（原样保留）**：

```json
"highest_cappuccino_sales_bucket" : {
    "value" : 40.0,
    "keys" : [
      "2022-09-02T00:00:00.000Z"
    ]
  }
```

- **卖得最多的一天 = 2022-09-02（40 杯）**。
- 之所以叫 **sibling**：`highest_cappuccino_sales_bucket` 与 `sales_by_coffee` **声明在同一层级**。

**换成 `min_bucket`**：

```json
"lowest_cappuccino_sales_bucket":{
  "min_bucket": {
    "buckets_path": "sales_by_coffee>cappuccino_sales"
  }
}
```

```json
"lowest_cappuccino_sales_bucket" : {
  "value" : 23.0,
  "keys" : [
    "2022-09-01T00:00:00.000Z"
  ]
}
```

- **卖得最少的一天 = 2022-09-01（23 杯）**。
- pipeline 聚合官方文档：http://mng.bz/XNzE

#### Summary（p505）

> [!note] 第 13 章 6 条结论（原书 Summary）
> 1. **搜索**是按条件在数据中找答案；**聚合**则是为数据**提炼模式、洞察与信息**。
> 2. ES 支持**嵌套（nested）聚合**与**兄弟（sibling）聚合**。
> 3. 聚合分三类：**metrics、buckets、pipelines**。
> 4. **Metric 聚合**取单值指标：`avg`、`min`、`max`、`sum` 等。
> 5. **Bucket 聚合**按分桶策略分类数据 —— 既可以**按 interval 让 ES 自动分桶**（年龄按 10 岁一档），也可以**自定义 range**（10–30、30–100）。
> 6. **Pipeline 聚合**工作在**其它 metric / bucket 聚合的输出**之上，产出新的聚合或新的桶。

---

### 第 14 章 Administration（p506）

> [!abstract] 本章主线（运维六件事）
> ① **集群水平扩展**；② **节点间通信**；③ **分片与副本容量规划**；④ **快照与恢复**；⑤ **高级配置**（`elasticsearch.yml`、网络、堆内存、日志级别）；⑥ **master 角色与 quorum（法定人数）**。
> 一句话动机：**ES 能扩展到 PB 级数据，而设置上唯一要做的事就是"加节点"** —— 但**加多少、怎么配、怎么备份、谁来当 master**，才是本章要解决的。

> [!tip] 本章考点
> ① 单节点集群为什么是 YELLOW（`same_shard` decider）；② `_cluster/allocation/explain` 怎么看未分配原因；③ 三种健康色；④ 节点角色（`node.roles`）；⑤ heap 的 `-Xms` / `-Xmx` 与**不超过 RAM 50%** 的经验法则；⑥ **至少 3 个 master-eligible 节点**以避免 split-brain。

#### 14.1 Scaling the cluster（p507）

| 方向 | 触发原因 |
|---|---|
| **扩容（加节点）** | 提升**读取吞吐**或**索引性能** |
| **缩容（减节点）** | 索引/读取需求**下降** |

> [!note] 原书提醒
> 选集群规模是组织级 IT 战略。虽然可以随时加内存/加节点，但**预测这类需求很重要**。

##### 14.1.1 Adding nodes to the cluster（p508）

- 集群里每个节点**本质上是在一台专用服务器上跑一个 ES 实例**。
- 技术上可以在一台服务器上起多个节点，但**这违背了数据弹性的初衷** —— 那台服务器一挂，上面所有节点全没。

> [!warning] 部署建议（原书 NOTE）
> **建议把 ES 部署在专用服务器上**，按需求给足算力，**不要和其它应用（尤其是吃资源的应用）捆绑部署**。

```json
PUT chats
{
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 1
  }
}
```

- 创建 `chats` 索引：**1 个主分片 + 1 个副本**。

> [!info] 建议复习原书图表：第 508-509 页 - 图 14-1「Single-node cluster」与 图 14-2「Single-node cluster with no replica created」
> 一句话概括：单节点上**只有 Shard 1 被创建，Replica 1 没有**；核心结论是 **ES 不会把副本建在主分片所在的同一节点上** —— "把备份盘放在主盘旁边没有意义"。

##### 14.1.2 Cluster health（p509）

**三种健康色（红绿灯，第 3 章 3.2.5 已讲）**：

| 颜色 | 含义 |
|---|---|
| **GREEN** | **分片和副本全部已分配且就绪** |
| **YELLOW** | **分片已分配就绪，但副本没有** |
| **RED** | **并非所有分片都已分配就绪**（集群正在准备中） |

> [!note] 单节点为什么是 YELLOW
> 新建索引时副本未分配 → **YELLOW**。除非**故意把所有索引的副本设为 0** —— 原书称这是 **anti-pattern（反模式）**。

**用 `_cluster/allocation/explain` 问"为什么分片没分配"**：

```json
GET _cluster/allocation/explain
{
  "index": "chats",
  "shard": 0,
  "primary": false
}
```

**响应节选（原样保留）**：

```json
{
  "index" : "chats",
  "shard" : 0,
  "primary" : false,
  "current_state" : "unassigned",
  "allocate_explanation" : "cannot allocate because allocation is not permitted to any of the nodes",
  "node_allocation_decisions" : [{
    ...
    "deciders" : [{
      "decider" : "same_shard",
       "explanation" : "a copy of this shard is already allocated to this node ..]"
      }
      ]
...
}
```

> [!note] 关键定位信息
> **`current_state: unassigned`** + **`decider: same_shard`** + 解释 **"a copy of this shard is already allocated to this node"** —— 这就是单节点集群副本无法分配的确凿证据。
> 顺带：**`GET _cluster/health`** 能拿到集群状态、节点数、数据节点数、未分配分片数等总览。

**节点角色（p510）**

- 集群中的节点默认承担多种角色：**master、ingest、data、ml、transform** 等。
- 可以通过在 **`elasticsearch.yml`** 里设置 **`node.roles`** 来**显式指定节点角色**。

**加节点的方法**：在**同一网络的另一台机器**上启动 ES，并**保证 `elasticsearch.yml` 里的 `cluster.name` 相同**（且安全功能已关闭）。

> [!warning] 8.0 起默认开启安全（原书 WARNING，原样要点）
> **自 8.0 版本起，ES 安装默认启用安全（`xpack.security.enabled = true`）**。
> 首次启动会**生成所需的 key 与 token**，并提示完成 Kibana 连通的步骤。
> 在本机试验时可以关掉安全，但**强烈不建议**用 `xpack.security.enabled: false` 直接进生产 —— **不安全的配置非常危险，等于自找麻烦**。

> [!info] 建议复习原书图表：第 511-512 页 - 图 14-4「The replica shard is created on a second node」与 图 14-5「A newly joined node gets new shards moved from the single-node cluster」
> - 图 14-4：第二个节点启动加入集群后，ES **立刻创建 Replica 1**（Shard 1 的完整副本），**内容立即同步**，之后 Shard 1 的写操作持续复制到 Replica 1。
> - 图 14-5：新节点加入后，**Shard 2 被从 Node A 迁移到 Node B**，同时副本被创建。
> 核心结论：**ES 在幕后透明地自动重平衡分片与副本**，管理员不必操心节点通信与数据分布的细节。

**节点崩溃时会发生什么**：**若 Node A 崩溃，Node B 上的 Replica 1 立即被提升为 Shard 1** → 集群退回单节点状态，直到第二个节点恢复上线。

##### 14.1.3 Increasing read throughput（p512）

> [!note] 加副本 = 加读吞吐
> **读（查询）可以由副本承担，主分片负责索引操作**。
> 客户端查询进来时，**协调节点（coordinator node）把请求转发到"读节点"**上。
> **读密集型应用**（典型如电商：搜索量 >> 索引量）**增加副本数能显著缓解负载**。

**动态调整副本数（live index 上也能改）**：

```json
PUT chats/_settings
{
  "number_of_replicas": 10
}
```

- `number_of_replicas` 是**动态设置**，**索引在线/在生产也能改**。
- 例子场景：5 节点集群 + 5 分片遇到读性能瓶颈 → 加 10 个节点 → 把副本数提到 10。

> [!warning] 主分片数 vs 副本数：一个静态一个动态（原书 NOTE，必考）
> - **`number_of_shards` 是索引的静态属性** —— 索引一旦创建并上线**就不能改**。
> - 真要改，必须：**关闭索引 → 用新分片数新建索引 → 把数据从旧索引 reindex 到新索引**。
> - **`number_of_replicas` 可以随时动态调**。

> [!warning] 副本的成本
> **每个副本消耗的磁盘/内存与主分片完全相同** —— 加副本**会挤压集群的内存与磁盘空间**，必须据此规划集群容量（见 14.3）。

#### 14.2 Node communication（p513）

**两套通信接口**：

| 接口 | 用途 | 默认端口 | 配置项 |
|---|---|---|---|
| **HTTP interface** | **客户端 ↔ 节点** 的 RESTful 交互 | **9200**（HTTP/HTTPS） | `network.port`（在 `network` 属性下） |
| **Transport layer** | **节点 ↔ 节点** 通信 | **9300** | **`transport.port`** |

- 默认 ES 启动时**绑定到 localhost**；改 **network.host** / **network.port** 可改绑定。

**`network.host` 的特殊值（p514）**：

| 特殊值 | 含义 |
|---|---|
| **`_local_`** | 自动设为**回环地址 127.0.0.1**；**这是 `network.host` 的默认值**，原书建议**别动它** |
| **`_site_`** | 设为 **site-local 地址**（如 192.168.0.1） |
| 组合写法 | `network.host: [_local_, _site_]` |

> [!tip] 多节点配置管理（原书建议）
> 上百个节点逐台改配置是折磨。做法：**把配置集中放在一个目录，用 `ES_PATH_CONF` 环境变量指向它**；也可以用 **Ansible / Azure Pipelines / GitOps** 等工具。

#### 14.3 Shard sizing（p514）

##### 14.3.1 Setting up a single index（p514）

**设定**：5 节点集群，1 个索引，**10 个主分片 + 每个分片 2 个副本** → **总分片数 = 30**（10 主 + 20 副本）。

**内存测算（图 14-7，p515，原样保留计算）**：

| 项目 | 计算 |
|---|---|
| Number of indexes | = 1 index |
| Shards per index | = 10 shards |
| Memory of a shard | = 50 GB |
| **Total shard memory** | = 10 × 50 GB = **500 GB** |
| Number of replicas | = 2 replicas/shard |
| Total replicas | = **20** |
| **Total replica memory** | = 20 × 50 GB = **1000 GB** |
| **Total memory per node** | = 500 GB + 1000 GB = **1.5 TB** |

> [!info] 建议复习原书图表：第 514-515 页 - 图 14-6「Shards and replicas spread across a multi-node cluster」与 图 14-7「Memory sizing of a single index with 10 shards and 2 replicas」
> - 图 14-6：10 个主分片 + 20 个副本（Replica 1_1 / 1_2 … Replica 10_1 / 10_2）散布在 Node A–E 五个节点上。
> - 图 14-7：单索引内存测算链 —— **500 GB（主）+ 1000 GB（副本）= 1.5 TB**。
> 核心结论：**副本必须按与主分片相同的内存规格来配**（因为是完整拷贝）—— 这是容量规划里最容易低估的一项。

> [!warning] 别忘了"运营内存"
> 节点**还需要额外内存**用于**系统索引、内存数据结构和其它操作**。原书建议：**在分片测算之外再留余量**。本例 5 节点、**每节点 400 GB → 集群 2000 GB**，才够cover 1.5 TB 的需求。
> ⚠️ 原文此处数字有瑕疵：正文说"300 GB 数据分到 10 个分片，每个分片约 30 GB"，但紧接着又说"每个分片分配约 50 GB"，随后所有计算都用 **50 GB**。**两处口径不一致**（30 GB vs 50 GB），计算以 50 GB 为准。

##### 14.3.2 Setting up multiple indexes（p515）

**5 个索引、每个 10 分片、每个分片 2 副本（图 14-8，p516，原样保留）**：

| 项目 | 计算 |
|---|---|
| Number of indexes | = 5 indices |
| Total indexes | = 5 × 10 = **50 shards** |
| Memory of a shard | = 50 GB |
| **Total shard memory** | = 50 × 50 GB = **2.5 TB** |
| Number of replicas | = 2 replicas/shard |
| Total replicas | = 2 × 50 = **100 replicas** |
| **Total replica memory** | = 100 × 50 GB = **5 TB** |
| **Total memory per node** | = 2.5 TB + 5 TB = **7.5 TB** |

**两种扩容路线**：

| 路线 | 做法 | 评价 |
|---|---|---|
| **垂直扩容（vertical scaling）** | 把现有 5 台每台升到 2 TB（5 × 2 TB = 10 TB） | 技术上行得通，但**可能需要停机升级** |
| **水平扩容（horizontal scaling）**（**更推荐**） | **再加 20 个节点** → 共 25 节点，每节点 400 GB → 总量 10 TB | 原书称其为 "**probably preferred**" |

> [!note] 原书结论
> **没有放之四海皆准的方案**；**有前瞻性的策略 + 经过验证的做法**对大多数组织最有效。
> **分片容量规划很繁琐（tedious），必须极其谨慎地 sizing。**

#### 14.4 Snapshots（p516）

> [!abstract] 快照三步走
> ① **注册快照仓库**（repository）→ ② **快照数据** → ③ **从仓库恢复**。
> 仓库介质：**本地文件系统、HDFS、云存储（Amazon S3 桶等）**。

> [!info] 建议复习原书图表：第 517 页 - 图 14-9「Mechanics of snapshot and restore on a cluster」
> 一句话概括：集群（Node A/B/C）**定时快照**到持久磁盘（云存储或文件系统），**按需恢复**；核心结论是 **快照应存在"集群之外"的持久存储上**，且**定期快照应是自动化的管理工作**。

##### 14.4.1 Getting started（p517）

- 快照内容：**所有索引、所有 data stream、整个集群状态**。
- **第一次快照之后，后续都是增量（incremental updates），不是全量拷贝**。
- 两种操作方式：**① snapshot/restore RESTful APIs；② Kibana 的 snapshot and restore 功能**。

##### 14.4.2 Registering a snapshot repository（p518）

**第 1 步：在所有 master 与 data 节点上挂载共享文件系统**，然后在 **`elasticsearch.yml`** 里配置 **`path.repo`**：

```
path.repo: /volumes/es_snapshots
```

- ⚠️ **改完必须重启相应节点**，挂载才对节点可见。

**第 2 步：调 `_snapshot` API 注册仓库**：

```json
PUT _snapshot/es_cluster_snapshot_repository
{
  "type": "fs",
  "settings": {
    "location": "/volumes/es_snapshots"
  }
}
```

**验证（原样保留）**：

```json
GET _snapshot
{
  "es_cluster_snapshot_repository" : {
    "type" : "fs",
    "settings" : {
      "location" : "/volumes/es_snapshots"
    }
  }
}
```

> [!tip] 本机试验时（原书 NOTE）
> 可以用临时目录当仓库位置：**`*nix` 用 `/tmp/es_snapshots`，Windows 用 `c:/temp/es_snapshots`**。

**Kibana 方式注册（p519）**：左上角菜单 → **Management** → **Stack Management** → **Data > Snapshot and Restore** → 第二个标签页 **Repositories** → **Register a Repository** → 命名 → 选类型（Shared File System / AWS S3 / Azure blob storage …）→ 填文件系统位置及其它属性（**快照与恢复的最大/最小字节每秒、chunk size** 等）→ **Register**。

> [!info] 建议复习原书图表：第 519-520 页 - 图 14-10「Accessing the Stack Management page」与 图 14-11「Naming the repository and choosing its type」
> 一句话概括：快照功能**藏在 Stack Management 链接下面**（与 Dev Tools 并列）；核心结论是 **Kibana 提供了与 API 等价的完整快照生命周期管理**，不写代码也能做备份恢复。

##### 14.4.3 Creating snapshots（p520）

**全量手动快照**：

```json
PUT _snapshot/es_cluster_snapshot_repository/prod_snapshot_oct22
```

- 备份**全部数据**（索引、data stream、集群信息）到仓库文件系统。

**只备份指定索引（glob 模式）**：

```json
PUT _snapshot/es_cluster_snapshot_repository/custom_prod_snapshots
{
  "indices": ["*movies*","*reviews*"]
}
```

- **不指定 `indices` 时默认包含所有索引与 data stream（`[*]`）**。
- **排除用减号（dash）前缀**：`"-*.old"` 表示**排除所有以 `.old` 结尾的索引**。

**附带自定义 metadata**：

```json
PUT _snapshot/es_cluster_snapshot_repository/prod_snapshots_with_metadata
{
  "indices": ["*movies*","*reviews*", "-*.old"],
  "metadata":{
    "reason":"user request",
    "incident_id":"ID12345",
    "user":"mkonda"
  }
}
```

##### 14.4.4 Restoring snapshots（p521）

```json
PUT _snapshot/es_cluster_snapshot_repository/custom_prod_snapshots/_restore
```

**只恢复部分索引**：

```json
POST _snapshot/es_cluster_snapshot_repository/custom_prod_snapshots/_restore
{
  "indices":["new_movies"]
}
```

- **`_restore` 端点把数据从仓库拷回集群**。

##### 14.4.5 Deleting snapshots（p522）

> [!tip] 快照的经典用法：改 mapping / 改主分片数
> **索引处于 live 状态时无法改 mapping 或主分片数**。标准做法：
> 1. **用新的分片数与 mapping 创建新索引**；
> 2. **给当前索引做快照**；
> 3. **把快照恢复到新建的索引**；
> 4. **删除该快照**。

> [!info] 建议复习原书图表：第 522 页 - 图 14-12（快照迁移流程）
> 一句话概括：旧索引 → 快照 → 恢复到新索引 → 删快照；核心结论是 **快照不只是"备份"，更是"索引结构变更（改分片数/改 mapping）"的官方迁移通道**。

**删除快照**：

```json
DELETE _snapshot/es_cluster_snapshot_repository/custom_prod_snapshots
```

> [!note] 删除会中断进行中的快照
> **如果在快照进行中发 DELETE，ES 会立即中止该活动、删除快照，并把内容从仓库移除。**

##### 14.4.6 Automating snapshots（p522）

**SLM（snapshot lifecycle management，**索引生命周期** 的兄弟功能）**：用 **`_slm` API** 创建**按预定义调度执行**的生命周期策略。

```json
PUT _slm/policy/prod_cluster_daily_backups
{
  "name":"<prod_daily_backups-{now/d}>",
  "schedule": "0 0 0 * * ?",
  "repository": "es_cluster_snapshot_repository",
  "config": {
    "indices":["*movies*", "*reviews*"],
    "include_global_state": false
  },
  "retention":{
    "Expire_after":"7d"
  }
}
```

| 字段 | 说明 |
|---|---|
| **`name`** | 快照唯一名，**支持 date math**：`<prod_daily_backups-{now/d}>` 在 2022-10-05 执行时解析为 **`prod_daily_backups-5.10.2022`**。<br>**用了 date math 就必须用尖括号 `< >` 包起来** |
| **`schedule`** | **cron 表达式**：`0 0 0 * * ?` = **每天午夜整点**执行 |
| **`repository`** | 之前注册的仓库名（**前置条件**） |
| **`config.indices`** | 要备份的索引；**省略则默认包含所有索引与 data stream（`[*]`）** |
| **`config.include_global_state`** | 是否把**集群状态**纳入快照；本例 `false`（不备份集群状态） |
| **`retention.expire_after`** | 保留时长，本例 **7d（一周）** |

- date math 文档：http://mng.bz/QPwe

> [!tip] 手动立即执行 SLM 策略（不必等调度）
> ```json
> POST _slm/policy/prod_cluster_daily_backups/_execute
> ```
> 场景：策略是**每周**备份，但生产要上 hotfix 需要立刻备份 → 用 **`_execute` 端点**立即触发。

**Kibana 里建 SLM 策略（p524-525，6 步）**：

1. **Management > Snapshot and Restore**；
2. 切到 **Policies** 标签页 → **Create Policy**；
3. 填 **policy 名 / 快照唯一 ID / 仓库 / cron 表达式**；
4. **Next** → 填 config 细节（**指定索引还是全部**、**是否包含集群状态**）；
5. **Next** → 填 retention：**`expire_after`（多少天后删除）**、**`minimum_count`（最少保留几份，本例 3，永不被删）**、**`maximum_count`（最多保留几份，本例 6）**；
6. Review → 创建。

> [!info] 建议复习原书图表：第 524-526 页 - 图 14-13 / 14-14 / 14-15（Kibana SLM 配置三连页）
> 一句话概括：三页分别配「策略名+仓库+cron」「快照设置（索引范围 + 集群状态）」与「保留策略（expire_after / min / max count）」；核心结论是 **`minimum_count` 保证"永远至少留 N 份"、`maximum_count` 保证"最多不超 N 份"**，二者与 `expire_after` 共同决定清理行为。

**Searchable snapshots（企业版，p526）**

| 要点 | 说明 |
|---|---|
| 引入版本 | **7.12** |
| 能力 | **直接对快照跑搜索查询** —— 用 **`_mount` API** 把快照挂载成可搜索的索引 |
| 价值 | 快照可写到**低成本归档存储**；挂载后**替代副本承担读** → **成本几乎减半** |
| 授权 | **仅 Enterprise 许可证**，基础版不免费（本书不讲） |
| 文档 | http://mng.bz/XN7M |

#### 14.5 Advanced configurations（p527）

**三个配置文件**：

| 文件 | 用途 |
|---|---|
| **`elasticsearch.yml`** | **最常改**：集群名、节点信息、data/log 路径、网络与安全设置 |
| **`log4j2.properties`** | 节点**日志级别** |
| **`jvm.options`** | 节点**堆内存** |

| 安装方式 | config 目录默认位置 |
|---|---|
| 二进制（zip / tar.gz） | **`$ES_HOME/config`** |
| 包管理器（Debian / RPM） | **`/etc/elasticsearch/config`** |
| 自定义 | 设置并导出 **`ES_PATH_CONF`** 指向新位置 |

##### 14.5.1 The main configuration file（p528）

- 网络属性以 **`network.*`** 暴露。例：把 HTTP 端口从 9200 改成 9900 → **`http.port :9900`**；节点间通信端口用 **`transport.port`**。
- 官方文档：http://mng.bz/yQNE

##### 14.5.2 Logging options（p528）

- ES 用 **Log4j 2**；默认在 **INFO 级别**输出到 console 与文件（分别用 Kibana Console appender 与 rolling file appender）。
- `log4j2.properties` 里用**系统变量**（`sys:es.logs.base_path`、`sys:es.logs.cluster_name` 等）在运行时解析；例如 `sys:es.logs.base_path` 解析为 **`$ES_HOME/logs`**。

**改单个包的日志级别（编辑文件方式）**：

```properties
logger.index.name =  org.elasticsearch.index
logger.index.level =  DEBUG
```

**集群级动态设置（不用逐节点改 + 重启）**：

```json
PUT _cluster/settings
{
  "transient": {
    "logger.org.elasticsearch.index":"DEBUG"
  }
}
```

| 块 | 含义 |
|---|---|
| **`transient`** | **非持久** —— 只在集群运行期间有效，**重启或崩溃后丢失** |
| **`persistent`** | **持久化** —— 写入磁盘，**集群重启/崩溃后仍然保留** |

```json
PUT _cluster/settings
{
  "persistent": {
    "logger.org.elasticsearch.index":"DEBUG",
    "logger.org.elasticsearch.http":"TRACE"
  }
}
```

> [!warning] 别把 DEBUG/TRACE 永久开着（原书明确提醒）
> **只在排障/调试期间开 DEBUG 或 TRACE**；**处理完立刻重置回 INFO**，否则会**往磁盘写海量请求日志**。

##### 14.5.3 Java virtual machine options（p529）

> [!warning] 千万别编辑 `jvm.options`（原书 WARNING，原样要点）
> **`/config/jvm.options` 仅供参考**（例如查看节点内存设置），**绝不能编辑** —— **可能破坏 ES 内部工作**。
> 堆内存**由 ES 根据节点可用内存自动设置**。

**正确做法**：新建一个 **`.options` 扩展名**的文件放进 **`jvm.options.d`** 目录。

| 安装方式 | 自定义 options 文件应放在 |
|---|---|
| **归档安装（tar / zip）** | `<config>/jvm.options.d/` |
| **RPM / Debian 包** | **`/etc/elasticsearch/jvm.options.d/`** |
| **Docker** | **`/usr/share/elasticsearch/config/`** |

**`jvm_custom.options` 内容示例**：

```
-Xms4g
-Xmx8g
```

> [!warning] 50% RAM 铁律（原书 Summary 亦强调）
> **`-Xms` / `-Xmx` 不得超过节点总 RAM 的 50%** —— 因为**底层的 Apache Lucene 要用另外一半内存做分段（segmentation）、缓存等**。
> ⚠️ **原书此处写反了**：Summary（p535）说 "`-Xms` sets the **maximum** heap and `-Xmx` sets the **minimum** heap size"，而 14.5.3 正文（p530）说 "**`-Xms` flag sets the initial heap memory, and the `-Xmx` adjusts the maximum heap memory**"。**后者才是 JVM 的标准语义**（`-Xms` = initial/min，`-Xmx` = max）。**属原稿笔误，务必以 `-Xms`=初始、`-Xmx`=最大 为准。**

#### 14.6 Cluster masters（p530）

##### 14.6.1 Master nodes（p530）

| 概念 | 说明 |
|---|---|
| **节点角色** | master、data、ingest、ml 等；**分配了 master 角色的节点 = master-eligible（候选主）节点** |
| **master 节点职责** | **集群级操作**：把分片分配到节点、索引管理等**轻量级操作**；**保持集群状态与节点社区完整** |
| **数量** | **一个集群只有一个 master**，其唯一职责就是操心集群操作 |
| **master-eligible ≠ master** | 挂上 master 角色**只是"离成为 master 更近一步"**；现任 master 崩溃时才有机会上位 |
| **投票权** | **每个 master-eligible 节点都行使投票权来选举 master** |

##### 14.6.2 Master elections（p531）

- **选举时机**：① **集群首次组建**；② **现任 master 死亡**。
- master-eligible 节点**持续与 master 通信确认其存活**；一旦 master 不在，立即发起选举。

| 属性 | 说明 | 默认值 |
|---|---|---|
| **`cluster.election.duration`** | 选举相关时长配置 | — |
| **`cluster.election.initial_timeout`** | master-eligible 节点**发起选举前等待的时间** | **500 ms** |

- 例：节点 A **500 ms 内没收到 master 的心跳** → 认为 master 已崩溃 → **发起选举**。

##### 14.6.3 Cluster state（p531）

**集群状态包含**：分片、副本、schema、mapping、字段信息等**全部元数据**，作为 **global state** 存于集群，并**写入每个节点**。**只有 master 能提交集群状态**。

**提交流程（两阶段提交式，5 步）**：

1. **master 计算集群变更 → 发布给各节点 → 等待确认**；
2. **各节点收到更新，但先不应用到本地状态**，收到后立即向 master 回 **ack**；
3. **master 收到来自 master-eligible 节点的 quorum（法定人数）确认后，提交变更**（**不需要等所有节点，只需 master-eligible 节点**）；
4. 提交成功后，**master 广播最终消息**，指示各节点提交之前收到的变更；
5. **各节点提交集群更新**。

| 超时属性 | 默认值 | 含义 |
|---|---|---|
| **`cluster.publish.timeout`** | **30 s** | 一批集群更新从发布到提交成功的时间上限。**超时未完成 → 可能 master 已死 → 开始新选举** |
| **`cluster.follower_lag.timeout`** | **90 s** | 对**未返回 ack 的节点**的宽限期。**90 s 内仍不应答 → 标记为失败节点 → master 将其移出集群** |

##### 14.6.4 A quorum（p532）

**定义**：master 为**有效运转集群**所必需的、**精心挑选的 master-eligible 节点子集**（多数派），用于**集群状态更新**与**master 选举**时达成共识。

$$\text{最少 master-eligible 节点数} = \frac{\text{master-eligible 节点总数}}{2} + 1$$

- 例：**20 节点集群，其中 8 个是 master-eligible** → quorum = **8 / 2 + 1 = 5**。

> [!note] 好消息
> **quorum 由集群根据可用的 master-eligible 节点自动组建** —— 管理员**不必操心怎么组**。

> [!warning] 经验法则：至少 3 个 master-eligible 节点
> **推荐任何集群最少 3 个 master-eligible 成员** —— 这是**避免 split-brain（脑裂）**的可靠做法。

##### 14.6.5 The split-brain problem（p532）

**场景（图 14-16 / 14-17）**：

1. 两节点集群，Node A 当选 master，Node B 是 master-eligible，运行正常；
2. **Node B 因硬件故障挂掉** → 集群只剩 Node A（master）继续服务；
3. **Node B 重启期间网络中断，看不到 Node A** → **Node B 以为集群没有 master，自己也竞选为 master**；
4. 结果：**两个 master 各自服务客户端**，**两边数据互不可见** → **数据不一致（data discrepancies）**。

> [!info] 建议复习原书图表：第 533 页 - 图 14-16「A two-node cluster with one master」与 图 14-17「Split-brain cluster: a cluster with two masters」
> 一句话概括：图 14-16 是"一个 master + 一个候选"的健康态，图 14-17 是网络断开后**两个节点各自称王**；核心结论是 **两节点集群在网络分区时必然脑裂，所以需要至少 3 个 master-eligible 节点**。

##### 14.6.6 Dedicated master nodes（p533）

| 问题 | 说明 |
|---|---|
| 全角色集群 | 20 个节点每个都承担所有角色 —— **无害，但只适合轻量级集群需求** |
| 数据量/检索量指数增长时 | **包括 master 在内的每个节点性能都会受损**；**master 变慢会导致集群操作变慢甚至停滞（stall）** |

**解法：专用 master 节点**：

```yaml
node.roles: [ master ]
```

- **至少 3 个专用 master-eligible 节点**；
- 专用 master **不被数据/ingest 操作拖累，全职管理集群** → **集群运行更顺畅，减少数据丢失与应用停机**。

#### Summary（p534-535）

> [!note] 第 14 章结论（原书 Summary 要点化）
> 1. **加节点即水平扩展** —— 新节点只要**同名集群 + 相同网络设置**即可加入。
> 2. **加副本提升读吞吐** —— 副本承担读请求，快速返回数据。
> 3. **节点间用 transport port 通信，默认 9300**（`transport.port` 可调）。
> 4. **HTTP 客户端用 `http.port`（默认 9200）通过 RESTful 端点通信**。
> 5. **分片理想大小不超过 50 GB**。
> 6. 分片与副本都占空间 → **容量策略须兼顾当前需求与未来使用**。
> 7. 加副本虽提升读性能但有成本 —— **必须先做充分试验、观察峰值**再定标准分片大小。
> 8. **快照/恢复**用于备份与还原；仓库可以是**本地文件系统**或**云对象存储（AWS S3 等）**。
> 9. 快照可包含**索引、data stream、集群状态（persistent/transient）、索引模板、**索引生命周期**（ILM）策略**等。
> 10. **`_slm` 端点创建 SLM 策略**，定义快照及其调度。
> 11. **`_restore` API 手动触发恢复**；Kibana 的 **Stack Management** 下也能管理快照与策略。
> 12. 三个配置文件：**`elasticsearch.yml` / `jvm.options` / `log4j2.properties`**；**`jvm.options` 绝不能编辑**，自定义请放 **`jvm.options.d/*.options`**。
> 13. **堆内存 `-Xms` / `-Xmx` 不超过可用 RAM 的 50%**。
> 14. master 是**关键节点**，负责集群运维与**分布式集群状态更新**；**依赖 quorum 提交状态或选举新 master**；**至少 3 个 master-eligible 节点以避免脑裂**。

---

### 第 15 章 Performance and troubleshooting（p536）

> [!abstract] 本章主线
> 集群上生产后可能出问题：**慢搜索、节点不稳定、网络故障、过度分片（over-sharding）、内存问题**等。
> **把集群健康维持在 GREEN 是头等大事**；**持续盯住集群健康与性能是管理员的首要工作之一**。

> [!tip] 本章考点
> ① 慢查询/慢索引的**成因**；② 调优手段；③ **不稳定集群的排障**（需要理解 ES 内部机制、网络、节点通信、内存设置，以及 node/cluster/allocation 各类 API）；④ 文档模型与**合适的 refresh 时间**对性能的影响。

> [!warning] 调优前必读（原书 NOTE）
> 性能调优与运维一样是**高级话题，需要专家上手**。**动手前：咨询专家、读文档、在实验环境做试验**。本章只给**性能全景的"直升机视角"**。

#### 15.1 Search and speed problems（p537）

**最常见的两类问题**：**① 搜索查询慢；② 索引速度慢**。

> [!note] 根因
> ES **近实时（near-real-time）**，但如果**没有为未来的数据需求做好架构设计、也没有持续维护**，性能会**随时间退化** —— 而**性能退化反过来损害整个集群健康**，进而影响搜索与索引性能。
> 常见误区：**ES 常常被错误地配置到实际搜索场景上** —— 有的应用搜索密集，有的只是低频搜索。

##### 15.1.1 Modern hardware（p537）

| 建议 | 理由 |
|---|---|
| **用 SSD 而不是 HDD** | Lucene 底层把数据存在文件系统上，虽然高效，但**更快的介质帮助很大** |
| **充足的内存** | ES 是 Java 写的；**堆是新生代（young generation）存放新对象的空间**，填满后存活对象经 minor GC 移到老年代（old generation）。**更大的堆 → 新生代不那么快填满 → 少跑 GC** |
| **本地磁盘优于网络文件系统** | 写本地盘比写网络文件系统/网络盘性能更好；**给每个节点配本地卷是更好的策略** |

> [!note] 堆内存经验值
> **至少把机器内存的一半作为堆**。例：**16 GB RAM → 堆至少 8 GB**，通过 `.options` 文件的 **`-Xmx`** 设置（见 14.5.3）。
> ⚠️ 注意与 14.5.3 的"不超过 50% RAM"**结合看**：**一半左右是合理区间**。

> [!warning] 分片数不是越多越好
> **分片数增长 → 节点间通信增长** → **性能依赖网络容量与带宽**。
> **加副本提升读吞吐，但副本过多会迅速吃内存且难以管理**。
> 目标：**避免"过多小分片"（too many small shards）**。

##### 15.1.2 Document modeling（p538）

> [!abstract] 反范式化（denormalize）
> ES 是 **NoSQL**，数据应该**反范式化**（关系型数据库才是范式化）。**每个文档自包含（self-contained），不做 join**。
> 如果数据** predominantly 是父子结构**，**也许该重新考虑是否用 ES** —— **nested 与 parent-child 操作很慢，从一开始就会拖累性能**。

**优化手段：`copy_to` 合并字段**

**问题写法（跨多字段 multi_match，昂贵）**：

```json
PUT programming_books1/_doc/1
{
  "title":"Elasticsearch in Action",
  "synopsis":"A straightforward, hands-on, example driven, action book"
}
GET programming_books1/_search
{
  "query": {
    "multi_match": {
      "query": "Elasticsearch hands-on example driven",
      "fields": ["title","synopsis"]
    }
  }
}
```

**优化写法：建一个合并字段 `title_synopsis`**：

```json
PUT programming_books2
{
  "mappings": {
    "properties": {
      "title":{
        "type": "text",
        "copy_to": "title_synopsis"
      },
      "synopsis":{
        "type": "text",
        "copy_to": "title_synopsis"
      },
      "title_synopsis":{
        "type": "text"
      }
    }
  }
}
```

```json
PUT programming_books2/_doc/1
{
  "title":"Elasticsearch in Action",
  "synopsis":"A straightforward, hands-on, example-driven, action book"
}
```

**查询退化为单字段 match（便宜）**：

```json
GET programming_books2/_search
{
  "query": {
    "match": {
      "title_synopsis": {
        "query": "Elasticsearch hands-on example driven",
        "operator": "OR"
      }
    }
  }
}
```

> [!note] 为什么快
> **`copy_to` 在索引期就把 title + synopsis 拷进 `title_synopsis`** —— 查询期只查一个"已经拼好的字段"，**把昂贵的 multi_match / query_string 换成了简单的 match**。
> **代价前移到索引期，查询期白赚。**

##### 15.1.3 Choosing keyword types over text types（p540）

**原理**：**全文搜索要走文本分析**（归一化 + 分词），这是**计算密集型**操作；**keyword 字段不做文本分析** → 省时省力。

```json
PUT programming_books3
{
  "mappings": {
    "properties": {
      "title":{
        "type": "text",
        "fields": {
          "raw":{
            "type":"keyword"
          }
        }
      }
    }
  }
}
PUT programming_books3/_doc/1
{
  "title":"Elasticsearch in Action"
}
GET programming_books3/_search
{
  "query": {
    "match": {
      "title.raw": "Elasticsearch in Action"
    }
  }
}
```

- 用 **multi-field** 让 `title` 同时是 `text`（走分析）和 **`title.raw`（keyword，不走分析）**。

> [!warning] keyword 匹配必须**完全一致**
> 原书让你亲手试：把查询改成小写 **`"elasticsearch"`** → **一条结果都没有**。
> **keyword 不做 lowercase 归一化**，所以**大小写、拼写必须和索引时一模一样**。

**其它通用建议（原书列出）**：**使用搜索 filter、预索引（pre-indexing）数据、避免通配符查询**等。文档：http://mng.bz/MBwm

#### 15.2 Index speed problems（p542）

##### 15.2.1 System-generated identifiers（p542）

| 方式 | 代价 |
|---|---|
| **用户自定义 ID** | ES **必须先检查该 ID 是否已存在于索引中** —— 这是一次**额外的网络调用**，在成千上百万文档时开销显著 |
| **让 ES 自动生成随机 ID** | 收到索引请求的节点**立刻生成全局唯一 ID 并赋值**，**无额外检查** |

> [!tip] 权衡
> **能用随机 ID 就用** —— 性能更好。**代价：没有主键 → 容易产生重复文档**。

##### 15.2.2 Bulk requests（p542）

- **逐条用单文档 API 索引是自找麻烦**（尤其文档量大）→ 用 **`_bulk` API** 批量索引（第 5 章讲过）。
- **没有"写死的"批次大小** —— 原书建议：**在集群上实测找出最优大小**。
- 配合手段：**夜间大批量灌数据时，调大 refresh 间隔**（见 15.2.3）。

##### 15.2.3 Adjusting the refresh rate（p542）

**索引背后的流程**：文档先进入**内存 buffer** → 移入 **segments** → 存入**文件系统缓存** → 最终 **flush 到磁盘**。**索引上的所有操作在 refresh 被调用时提交**。

```json
PUT programming_books3/_settings
{
  "index":{
    "refresh_interval":"1m"
  }
}
```

**彻底关闭 refresh**：

```json
PUT programming_books3/_settings
{
  "index":{
    "refresh_interval":-1
  }
}
```

**副作用演示（原书让你亲手试）**：

```json
PUT programming_books3/_doc/10
{
  "title":"Elasticsearch for Java Developers",
  "synopsis":"Elasticsearch meets Java"
}
GET programming_books3/_search
{
  "query": {
    "match": {
      "title": "Elasticsearch Java"
    }
  }
}
```

→ **搜不到任何结果**（因为 refresh 已关闭）。

**索引完成后务必恢复**：

```json
POST programming_books3/_refresh
```

> [!note] 收益与代价（原书算给你听）
> **暂停 refresh 1 分钟 ≈ 少做 60 轮磁盘同步** —— 省下的是**磁盘 I/O 这种资源密集型操作**。
> **代价**：这 1 分钟内新索引的文档**搜不到**。
> 这是**近实时（near-real-time）与写入吞吐之间最直接的旋钮**。

**写线程池（p544）**：

```yaml
thread_pool:
  write:
    size: 50
    queue_size: 5000
```

- **`size: 50`** = 50 个线程并发写；**`queue_size`** = 线程忙时请求排队的队长。

**查看当前线程池**：

```json
# GET _nodes/thread_pool
"thread_pool": {
  ....
  "search": {
    "type": "fixed",
    "size": 7,
    "queue_size": 1000
  },
  "write": {
    "type": "fixed",
    "size": 4,
    "queue_size": 10000
  },
..
}
```

- 这些值是 ES **根据机器可用处理器数自动分配**的（作者的机器上 search = 7、write = 4）。
- ⚠️ **线程池设置是静态的** —— 必须**改配置文件并重启服务器**才生效。

**其它索引提速建议（原书列出）**：**增大 indexing buffer、索引期间关掉副本、禁用 swapping** 等。文档：http://mng.bz/a19Y

#### 15.3 Unstable clusters（p545）

##### 15.3.1 Cluster is not GREEN（p545）

| 状态 | 含义 | 处置 |
|---|---|---|
| **RED** | **部分集群不工作或已宕机** —— 硬件故障、网络中断、文件系统损坏等导致**节点丢失** | **必须不惜代价立即处理**，DevOps 会**停下手头一切**来修 |
| **YELLOW** | **不健康但可带可控风险运行** —— 丢了几个节点、有未分配的分片/副本等。**业务仍可用** | 不修**可能很快转 RED**；**YELLOW = 麻烦在等着发生（trouble is waiting to happen）** |
| **GREEN** | 健康 | 管理员的**首要工作就是让它始终 GREEN** |

**心跳机制**：**master ↔ 节点之间定期互发 heartbeat** —— master 到各节点的心跳用于发现断连/无响应的节点；**所有节点也定期 ping master** 确认其存活。
**节点被判定为"不适合"时，master 会把它移出集群**，并做**集群数据再分配、跨集群复制、索引管理、分片重排**等动作。

- 若**任一 ping 返回否定响应**（master 可能挂了），节点**不再等待下一次定时调用，而是立即发起选举** → 从 master-eligible 列表中**立刻选出新 master**。

##### 15.3.2 Unassigned shards（p546）

**正常情况**：5 节点 + 10 分片的索引 → **每节点 2 个分片**以均衡；**副本同样均衡，但永不与主分片同节点**。

**未分配的影响**：

| 场景 | 后果 |
|---|---|
| 已有索引（节点宕机后再平衡阶段分片未分配） | **读操作（搜索）停止**（该分片那部分文档可能消失）；**写操作也停止** |
| 新建索引（fresh index）分片未分配 | **写操作暂停**，直到分片分配修好 |

**诊断 API**：

```json
GET _cluster/allocation/explain
```

- **不指定分片时，ES 随机挑一个未分配的分片并解释为何分配失败**。

**真实输出的 deciders（p547，原样保留）**：

```json
"deciders": [{
  "decider": "same_shard",
  "decision": "NO",
  "explanation": "a copy of this shard is already allocated to this node [[programming_books2][0], node[x2rSvN03Sfm6mSUMaltTrA], [P], s[STARTED], a[id=eu1qh4I5THKRmD_7OcmWYw]]"
},
{
  "decider": "disk_threshold",
  "decision": "NO",
  "explanation": "the node is above the low watermark cluster setting [cluster.routing.allocation.disk.watermark.low=85%], having less than the minimum required [35gb] free space, actual free: [24.9gb], actual used: [89.3%]"
}]
```

**指定某个分片查看**：

```json
GET _cluster/allocation/explain
{
  "index": "programming_books2",
  "shard": 0,
  "primary": true,
  "current_node": "mkmac.local"
}
```

> [!info] 建议复习原书图表：第 547 页 - 图 15-1「Reasons for unassigned shards」
> 一句话概括：输出里 **`current_state`（未分配的索引）、`allocate_explanation`（原因）、`node_allocation_decisions.deciders`（精确解释）** 三段最关键；核心结论是 **两个高频 decider：`same_shard`（副本不能与主分片同节点）与 `disk_threshold`（磁盘水位超限）**。

##### 15.3.3 Disk-usage thresholds（p548）

**三道磁盘水位线（watermark）**：

| 水位线 | 默认值 | 触发后果 |
|---|---|---|
| **low-disk watermark** | **85%** | **该节点上不再分配新分片**，直到用量降到该值以下 |
| **high-disk watermark** | **90%** | ES **尽力把分片从该节点迁移（relocate）到内存充足的其它节点** |
| **flood-stage-disk watermark** | **95%** | 进入 **panic mode**：**该节点上所有索引变为不可写**；该节点上的分片**变成只读** |

- 例：节点 1 TB，已用 850 GB → **触发 low watermark 告警**。
- 水位线**也可以写成绝对值**（如 `200 GB`）而不只是百分比。
- **磁盘空间恢复、不再触碰水位线后，flood-stage 会自动复位**。

**动态修改（三档各一例）**：

```json
PUT _cluster/settings
{
  "transient": {
    "cluster.routing.allocation.disk.watermark.low":"80%"
  }
}
```

```json
PUT _cluster/settings
{
  "transient": {
    "cluster.routing.allocation.disk.watermark.high":"0.85"
  }
}
```

> [!note] 两种百分比写法都可以
> **`"80%"`** 与 **`"0.85"`**（小数形式）**ES 都接受** —— 上面的 low 用了百分号、high 用了小数。

```json
PUT _cluster/settings
{
  "transient": {
    "cluster.routing.allocation.disk.watermark.flood_stage":"90%"
  }
}
```

**验证（原样保留）**：

```json
# GET _cluster/settings
"transient": {
    "cluster": {
      "routing": {
        "allocation": {
          "disk": {
            "watermark": {
              "low": "80%",
              "flood_stage": "90%",
              "high": "85%"
            }
          }
        }
      }
    }
  }
```

- 也可以**一次性同时设置三档**（原书把答案留在随书文件里，让你自己试）。

#### 15.4 Circuit breakers（p550）

**动机**：分布式系统里**客户端等了很久才发现调用失败**是常见痛点。**circuit breaker（熔断器）**就是一种 **fallback 机制**：**响应超过阈值时间**（服务端 OOM、资源锁等）**时触发**，**立刻向客户端抛有意义的错误**，不用继续干等。
- 作者的类比：**排队很久买新 iPhone，结果店里卖完了 —— 但至少给了你一张礼品券**。

**查看各熔断器的内存上限**：

```json
GET _nodes/stats/breaker
```

**Table 15.1：六种熔断器（p551，原样保留）**

| Circuit breaker | Description and minimum memory limit | Property |
|---|---|---|
| **Parent** | 其它所有熔断器可用的**总内存**。若启用实时内存统计（`indices.breaker.total.use_real_memory=true`）**默认 = JVM 堆的 70%**；否则 **95%** | `indices.breaker.total.limit` |
| **Inflight requests** | 所有**在途（inflight）请求**的内存总和上限。**默认 = JVM 堆的 100%**，但实际百分比**从 parent 继承** | `network.breaker.inflight_requests.limit` |
| **Request** | 防止**单个请求**耗尽堆内存。**默认 = JVM 堆的 60%** | `indices.breaker.request.limit` |
| **Field data** | 防止把字段加载进 field cache 时超限。**默认 = 堆的 40%** | `indices.breaker.fielddata.limit` |
| **Accounting requests** | 避免**请求处理完之后还累积内存**。**默认 100%，即从 parent 继承** | `indices.breaker.accounting.limit` |
| **Script compilation** | 其它熔断器管**内存**，这个管**数量**：限制固定时间窗内的**内联脚本编译次数**。**默认 150/5min（5 分钟内 150 次）** | `script.max_compilations_rate` |

> [!note] 两条关键机制
> 1. **命中熔断器 → 客户端立刻拿到 "Out of Memory" 错误**，而不是干等超时。
> 2. **子熔断器从父熔断器继承内存阈值**（`inherits the memory thresholds from a parent circuit breaker`）。
> 3. 熔断器的价值：**避免少数高频操作吃掉过量内存 → 维持集群稳定**。

#### 15.5 Final words（p551）

> [!tip] 原书给的两条建议
> 1. **遇到问题：保持冷静、方法化（stay calm and be methodical）** —— 多数问题需要**详细调查、应用 profiling、翻日志、反复试错**。
> 2. **"把你的集群开出去溜一圈"** —— **在非功能性环境里用更大（面向未来）的数据集做实验**，才能真正吃透基础设施、搜索性能与文件 I/O 指标。

- 原书自述：性能和排障问题**不可能在一章里覆盖完**，本章只是**勉强触及表面（barely scratch the surface）**。
- 求助渠道：**官方文档、讨论区（Stack Overflow）、工程师博客**。

#### Summary（p552-553）

> [!note] 第 15 章结论（原书 Summary 要点化）
> 1. **ES 是复杂的搜索引擎，维护健康集群需要专业能力**。
> 2. **搜索变慢是最常见的投诉** —— 对策：**现代化硬件 + 合理的内存/算力分配**、**选用 keyword 类型**、**调整文档数据模型**。
> 3. **索引速度同样是问题**（尤其重摄入场景）—— 对策：**用系统生成 ID**、**用 `_bulk` API 而非单文档 API**。
> 4. **索引期间可关闭或调大 refresh，索引完成后再打开** —— 代价是**文档不能立刻被搜到**，收益是**减少 I/O 命中、提升索引性能**。
> 5. 分布式特性意味着**从集群到文件系统、节点通信、内存处处可能出问题** —— **必须坚持红绿灯式集群健康管理，维持 GREEN**。
> 6. **分片偶尔会处于未分配状态** —— 需**排查确切原因**后重新挂节点或采取相应措施。
> 7. **三道磁盘水位线（low / high / flood-stage）**：low 与 high 让 ES 管理分片再分配并提前告警；**flood-stage 是"磁盘即将耗尽"的严重警告** —— 此时 ES **把该节点所有分片设为只读，禁止任何索引操作**。
> 8. **ES 很吃内存** —— 用 **circuit-breaker 模式**让错误**立刻传播到客户端**；**每个熔断器在某个动作占用超出预期的内存时触发**；**子熔断器继承父熔断器的阈值**。

> [!abstract] 全书主干收尾
> 原书在此收束："**This chapter concludes our journey through learning, understanding, and working with Elasticsearch.**"
> 作者提醒：**ES 是一头复杂的野兽（a complex beast）**，维持生产集群需要**专门的知识与投入**；好在 Elastic 官方多年积累了**丰富的文档**（"虽然有时有点枯燥且让人不知所措"）。

### 附录 A（完整版，PDF p554-561 / 印刷页 515-522）

> [!warning] ⚠️ 语料结构异常：附录 A 在 PDF 中出现**两次**
> - **第一次**：PDF **p364-372**（印刷页 364-368），即上文已整理的 `A.1.1`–`A.2.4`（版本号 **7.14.0**）。
> - **第二次**：PDF **p554-561**（印刷页 515-522），即本节（版本号 **8.6.2**）。
> 两版**内容大体相同但细节有差异**：第二版**补全了 Table A.1 中 plugins / modules 的描述**、**改用 `docker-compose` 启动**、**图号定稿为 A.1 / A.2 / A.3**。
> **推测原因**：Manning MEAP 早期把附录 A（安装）作为"上手必备"提前放出，正式版再放一次。**两份都保留，复习时以本节（8.6.2）为准。**

> [!note] 8.x 的安全默认值（p554）
> **8.x 版本默认开启安全**。为便于学习，本附录**关闭**它 —— 但**生产环境绝不要关**。
> 在 `config/elasticsearch.yml` 末尾添加：
> ```yaml
> xpack.security.enabled: false
> ```

#### A.1 Installing Elasticsearch（p554）

安装方式任选：**二进制、包管理器、Docker、云**。本书偏好**下载二进制**。

##### A.1.1 Downloading the Elasticsearch binary（p554）

- 下载地址 **https://elastic.co/downloads/elasticsearch**；几乎覆盖所有操作系统，也含 Docker。
- 作者习惯下载到 **`<my_home>/DEV/platform`**。
- **写作时当前版本 8.6** —— ES 发版很快，注意版本差异。

> [!note] 现实中的安装分工（原书 NOTE）
> 真实世界里安装配置通常由**独立团队（可能是 DevOps）**负责，开发者拿到的是**预配置好的实例**。软件可以在本地也可以在云上；**AWS、Azure 等多数云厂商提供托管服务**，**Elastic 自己也有托管云**（部署在 AWS / Azure / Google Cloud 上）。

**ES 二进制捆绑了 Java JDK（p555 NOTE）**

- **即使没装 Java（或版本不兼容），ES 也不会抱怨**，直接引用打包好的 JDK 继续干活。
- 想用非捆绑版本：去下载页点 **"non-JDK binary"** 的链接，并**确保 `JAVA_HOME` 已设置并指向本地安装**。

##### A.1.2 Starting up on Windows（p555）

**Table A.1：Elasticsearch folder structure（p555-556，原样保留 —— 这是第二版补全后的完整表格）**

| Folder name | Details |
|---|---|
| **`bin`** | 二进制文件夹，存放启动服务器所需的所有脚本以及许多其它工具。通常我们不需要碰其它可执行文件，**除了启动服务器那个：`elasticsearch.bat`（或依 OS 为 `.sh`）** |
| **`config`** | 服务器配置的所在地，尤其是 **`elasticsearch.yml`** 文件。**大多数属性已为我们设好，因此服务器以合理的默认值启动** |
| **`plugins`** | 承载插件的目录 —— 插件是**可用来引入新 ES 特性的附加软件模块**，例如**创建一个新的文本分析器** |
| **`modules`** | Contains modules（原书仅此一句） |
| **`logs`** | 运行中的 ES 实例**输出日志数据**的目录，**包括 server 日志与垃圾回收（gc）日志** |
| **`data`** | 数据写入的文件夹，**就像一个持久化存储**。我们所有的文档都存这里（计算机的文件系统上） |

```bat
cmd>cd <INSTALL_DIR>\elasticsearch\bin
cmd> elasticsearch.bat
```

1. 解压 zip 到安装文件夹；
2. **以管理员权限启动命令提示符**；
3. `cd` 进 ES 的 **bin** 文件夹；
4. 执行 **`elasticsearch.bat`** 启动服务器；
5. 控制台打印 **`Server Started`** 即成功。

> [!note] 单节点启动（p556）
> **一旦启动，它会自动加入一个只有一个节点（它自己）的集群。**
> 服务器默认可通过 **`https://localhost:9200`** 访问（默认设置）。
> ⚠️ 注意：此处写的是 **`https`**（8.x 默认开启 TLS），而第一版（7.14）写的是 `http` —— **这正是 8.x 安全默认开启带来的差异**。

**浏览器访问后返回 JSON，关注两个属性（p557）**：

| 属性 | 含义 |
|---|---|
| **`name`** | 实例名，**默认为计算机名**，可通过配置修改 |
| **`cluster_name`** | 该节点所加入集群的名称，ES 提供默认值 **`elasticsearch`** |

> [!info] 建议复习原书图表：第 556 页 - 图 A-1「The Elasticsearch server's home page」
> 一句话概括：这是 ES 发回的一条简单 "**success**" 消息；核心结论是**看到这段 JSON 就说明服务器活着并在运行**。

##### A.1.3 Starting up on macOS（p557）

```bash
$>cd ~/DEV/platform/elasticsearch/bin
$>./elasticsearch
```

- 下载 macOS 二进制（**tar.gz**）解压到 `/Users/<username>/DEV/platform`；
- 控制台出现 **`Server Started`** 即成功；
- 浏览器访问 **`http://localhost:9200`** 应看到图 A.2 的响应。

**Accessing the server using cURL（p557）**

```bash
$>curl http://localhost:9200
```

- **cURL** = 通过 HTTP 与服务器对话的命令行工具，**非常流行且有用**；**大多数 Unix 系统默认已装**（也可在线下载）；**Windows 可从 https://curl.se/windows 下载**。
- 响应中最重要的属性是 **`cluster_name`**，默认 `"elasticsearch"`。**新节点想加入这个集群，只要把自己 properties 文件里的 `cluster_name` 设成一样即可。**

> [!info] 建议复习原书图表：第 557 页 - 图 A-2「Server response using cURL on macOS」
> 一句话概括：cURL 得到的响应与浏览器一致（**只是版本号会不同**）；核心结论是 **curl 是验证服务器存活最轻量的方式**，也是排查 `cluster_name` 是否正确的第一步。

##### A.1.4 Installing via Docker（p558）

```bash
docker pull docker.elastic.co/elasticsearch/elasticsearch:8.6.2
docker run -p 9200:9200 -p 9300:9300 -e "discovery.type=single-node" docker.elastic.co/elasticsearch/elasticsearch:8.6.2
```

- 镜像**基于 CentOS**；`-e "discovery.type=single-node"` 让服务器以**单节点模式**启动，在 localhost 的 **9200** 暴露服务。

**USING DOCKER-COMPOSE（p558）**

```bash
docker-compose up -f elasticsearch-docker-8-6-2.yml
```

- 书中文件 `docker` 目录下有 Docker 文件（http://mng.bz/5wvD）；把 **`elasticsearch-docker-8-6-2.yml`** 拷到本地后执行上面这条命令，**一次拉起 ES + Kibana 两个服务**。

##### A.1.5 Testing the server with the _cat API（p558）

- **`_cat`（compact and aligned text）**：JSON 对机器友好但人读着别扭 → `_cat` 专为**人眼**设计，**输出列对齐的表格格式**，**不是给程序消费的**。
- 列出全部端点：**`curl 'localhost:9200/_cat'`** → 返回**三打以上**端点（节选见上文 A.1.6 的列表，两份副本一致）。

```bash
curl 'localhost:9200/_cat/health'
1615669944 21:12:24 elasticsearch yellow 1 1 1 1 0 0 1 0 - 50.0%
```

```bash
curl 'localhost:9200/_cat/health?v'
epoch      timestamp cluster       status node.total node.data shards pri relo init unassign pending_tasks max_task_wait_time active_shards_percent
1615669875 21:11:15  elasticsearch yellow          1         1      1   1    0    0        1             0                  -                 50.0%
```

> [!note] 与第一次副本的差异
> 第一次副本里 `_cat` 编号为 **A.1.6 "Testing the Server"**，第二次副本为 **A.1.5 "Testing the server with the _cat API"**；
> 第一次副本里 Docker 是 **A.1.5**，第二次为 **A.1.4** —— 因为第二版把 A.1.2/A.1.3 拆成 Win/macOS 两节后**少了 Kibana 一节的分流**。**编号以本节（A.1.1–A.1.5）为准。**

#### A.2 Installing Kibana（p559）

##### A.2.1 Downloading the Kibana binary（p560）

- 下载地址 **https://elastic.co/downloads/kibana**；**写作时最新版 8.6.2**；下载后解压到安装文件夹。

##### A.2.2 Kibana on Windows（p560）

```bat
cmd:>cd <KIBANA_INSTALL_DIR>\bin
cmd:>kibana.bat
```

- Kibana 运行在 **端口 5601**。

> [!warning] 必须保持 ES 仍在运行（原书强调）
> **Kibana 启动时会寻找一个 Elasticsearch 实例来连接** —— 所以**前面启动的 ES 必须继续跑着**。

**启动日志（原样保留）**：

```
Status changed from yellow to green - Ready
log [23:17:16.980] [info][listening] Server running at http://localhost:5601
log  [23:17:16.987] [info][server][Kibana][http] http server running at http://localhost:5601
```

- 浏览器访问 **`http://localhost:5601`** 看到 Web 应用。

> [!info] 建议复习原书图表：第 560 页 - 图 A-3「Kibana web application running on localhost」
> 一句话概括：Kibana 的 Web 应用首页；核心结论是 **日志里 "Status changed from yellow to green - Ready" 表示与 ES 的连接已就绪**（第一版副本此处图号还是 `Figure XX` 占位符，**第二版定稿为 A-3**）。

##### A.2.3 Kibana on macOS（p561）

```bash
$>cd <KIBANA_INSTALL_DIR>/bin
$>./kibana
```

- 启动在默认端口 **5601**，日志与 Windows 一致；访问 `http://localhost:5601` 落到 Kibana 首页（图 A.3）。

##### A.2.4 Installing via Docker（p561）

```bash
docker pull docker.elastic.co/elasticsearch/elasticsearch:8.6.2
docker network create elastic
docker run --name es01-test --net elastic -p 9200:9200 -p 9300:9300 -e "discovery.type=single-node" docker.elastic.co/elasticsearch/elasticsearch:7.14.0
```

**USING DOCKER-COMPOSE**：

```bash
docker-compose up -f elasticsearch-docker-8-6-2.yml
```

> [!warning] ⚠️ 原书此处仍有明显笔误（第二版未修正，如实标注）
> 1. 正文说"拉取 **Kibana 的**镜像"，但命令仍是 **`elasticsearch:8.6.2`**（应为 kibana）。
> 2. **`docker run` 用的是 `7.14.0` 版本**，与前面的 `8.6.2` **版本不一致**。
> 3. 命令映射 **9200/9300**，正文却说 "starts the web server on port **5601**"。
> 4. 新增的 **`docker network create elastic`** 是这一版才有的正确步骤（供 ES 与 Kibana 互通）。
> **实战请以官方 Kibana Docker 文档为准；想一次拉起两者，直接用上面的 `docker-compose` 更靠谱。**

---

### 附录 B Ingest pipelines（p562）

> [!abstract] 为什么需要 ingest pipeline
> **进入 ES 的数据往往不干净** —— 需要**转换（transformation）、富化（enrichment）、格式化（formatting）**。
> 传统做法：写自定义 transformer 或用 **ETL 工具**（如 **Logstash**）。但 Logstash **不够轻量，且需要较繁复的搭建，最好还放在另一台机器上**。
> **ingest pipeline** 就是 ES 内置的轻量替代：**用与 Query DSL 相同的语法，用 processors 组装出管道，在文档被索引之前就地处理**。

#### B.1 Overview（p562）

**标准工作流（3 步）**：

1. **创建**一条或多条 pipeline（按业务需求写入转换/增强/富化逻辑）；
2. **把 pipeline 应用到进入的数据上** —— 数据依次流过管道里的一系列 processor，**每一级都被加工**；
3. **索引处理后的数据**。

| 概念 | 定义 |
|---|---|
| **Processor（处理器）** | **对进入的数据执行"一个"转换动作的软件组件**；按自己的逻辑处理输入，把处理完的数据吐给下一级 |
| **Pipeline（管道）** | **一串 processor 组成的链**；**可以按需串任意多个** |
| **Ingest node** | pipeline **托管/创建在 ingest 节点上**（第 14 章讲过：集群节点可分配 master / data / **ingest** / ml 等角色） |
| 调用时机 | **bulk 加载时**调用，或**索引单个文档时**调用 |
| 开箱即用 | ES 提供**三打以上（over three dozen）** processor |

> [!info] 建议复习原书图表：第 563 页 - 图 B-1「Two independent pipelines processing data」
> 一句话概括：两条**互相独立**的管道（各自有不同的 processor 集合，图中示例有 `attachment` / `grok` / `set` / `csv` / `enrich` / `drop`）**托管在同一个 ingest 节点上**，文档流经时被加工后再索引；核心结论是 **pipeline 之间彼此独立、可按需组合不同 processor**。

#### B.2 Mechanics of ingest pipelines（p563）

**示例场景**：MI5 的绝密行动数据从数据库导入 ES 以支持搜索，导入前要给每条数据**打上 `category = "confidential"` 的标记**。

**创建 pipeline（用 `_ingest/pipeline/<pipeline_name>`）**：

```json
PUT _ingest/pipeline/confidential_files_pipeline
{
  "description": "Stamp confidential on the file (document)",
  "processors": [
    {
      "set": {
        "field": "category",
        "value": "confidential"
      }
    }
  ]
}
```

- **`set` processor** 的职责：**新建 `category` 字段并赋值为 `"confidential"`** —— 文档流过管道时被**即时（on the fly）**加上该字段。
- 执行后，**pipeline 定义被存进集群状态（cluster state）**，随时可用。

**先 `_simulate` 干跑（不索引文档，只测逻辑）**：

```json
POST _ingest/pipeline/confidential_files_pipeline/_simulate
{
  "docs": [{
      "_source": {
        "op_name": "Operation Cobra"
      }
    }
  ]
}
```

**响应（原样保留）**：

```json
{
  "docs": [
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_version": "-3",
        "_source": {
          "category": "confidential",
          "op_name": "Operation Cobra"
        },
        "_ingest": {
          "timestamp": "2022-11-03T23:42:33.379569Z"
        }
      }
    }
  ]
}
```

**串联第二个 processor（`uppercase`）**：

```json
PUT _ingest/pipeline/confidential_files_pipeline
{
  "description": "Stamp confidential on the file (document)",
  "processors": [
    {
      "set": {
        "field": "category",
        "value": "confidential"
      },
      "uppercase": {
        "field": "category"
      }
    }
  ]
}
```

```json
"_source": {
  "category": "CONFIDENTIAL",
  "op_name": "Operation Cobra"
}
```

> [!note] 串联语义
> **第一个 processor 的输出 = 第二个 processor 的输入**。`set` 建字段 → `uppercase` 转大写 → 最终得到 **`CONFIDENTIAL`**。
> ⚠️ 注意原书这段 JSON 把 `set` 和 `uppercase` **写进了同一个对象里**（`processors` 数组只有一个元素，内含两个键）。**严格的写法应是数组里两个独立对象**；实际使用请以 ES 官方语法为准。

#### B.3 Loading PDFs into Elasticsearch（p566）

**场景**：把**法律文书、医学期刊等 PDF** 灌进 ES 供客户搜索。

| 要点 | 说明 |
|---|---|
| 专用 processor | **`attachment`** —— 用于加载附件：**PDF、Word 文档、邮件**等 |
| 底层库 | **Apache Tika**（https://tika.apache.org）负责抽取文件内容 |
| 前置处理 | **源数据必须先转成 Base64** 再喂进管道 |

**三步流程**：

1. **定义带 `attachment` processor 的 pipeline**，文件的 Base64 内容索引进一个字段（本例为 **`secret_file_data`**）；
2. **把 PDF 内容转成字节 → 用 Base64 编码工具编码**；
3. **对进入的数据调用该 pipeline**，让 `attachment` processor 处理。

```json
PUT _ingest/pipeline/confidential_pdf_files_pipeline
{
  "description": "Pipeline to load PDF documents",
  "processors": [
    {
      "set": {
        "field": "category",
        "value": "confidential"
      },
      "attachment": {
        "field": "secret_file_data"
      }
    }
  ]
}
```

**测试（Base64 串原样保留：**`U3VuZGF5IEx1bmNoIGF0IEtvbmRhJ3M=`** = "Sunday Lunch at Konda's"）**：

```json
POST _ingest/pipeline/confidential_pdf_files_pipeline/_simulate
{
  "docs": [
    {
      "_source": {
        "op_name": "Op Konda",
        "secret_file_data":"U3VuZGF5IEx1bmNoIGF0IEtvbmRhJ3M="
      }
    }
  ]
}
```

**响应（原样保留）**：

```json
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_version": "-3",
        "_source": {
          "op_name": "Op Konda",
          "category": "confidential",
          "attachment": {
            "content_type": "text/plain; charset=ISO-8859-1",
            "language": "et",
            "content": "Sunday Lunch at Konda's",
            "content_length": 24
          },
          "secret_file_data": "U3VuZGF5IEx1bmNoIGF0IEtvbmRhJ3M="
        },
        "_ingest": {
          "timestamp": "2022-11-04T23:19:05.772094Z"
        }
      }
```

> [!note] `attachment` 产出的字段
> 多出一个 **`attachment` 对象**：**`content`（解码后的正文）**、**`content_length`、`language`、`content_type`** 等元数据；**原始编码数据仍留在 `secret_file_data`**。
> **可以只保留需要的字段**（下面这段只留 `content`）：

```json
PUT _ingest/pipeline/only_content_pdf_files_pipeline
{
  "description": "Pipeline to load PDF documents",
  "processors": [
    {
      "set": {
        "field": "category",
        "value": "confidential"
      },
      "attachment": {
        "field": "secret_file_data",
        "properties":["content"]
      }
    }
  ]
}
```

**Base64 encoding（侧栏，p567）**

- **Java：`java.util.Base64`** 编码器类；**Python：`base64` 模块** —— 基本上你用的语言都有 Base64 支持。
- ⚠️ **必须先转成字节（bytes）再编码**。
- 可以用任意语言/脚本框架去**定位文件 → 加载 → 转字节 → 喂给 processor**。Listing B.5 给出 Java 与 Python 片段；完整代码：**Python http://mng.bz/6D46**、**Java http://mng.bz/o1Zv**。

> [!tip] 原书结语
> ES 提供了**非常多** ingest processor，本附录不可能全讲。**建议看文档（http://mng.bz/nWZ4）并动手实验**。

---

### 附录 C Clients（p569）

> [!abstract] 为什么有这个附录
> ES 的一大优势是**为众多客户端提供开箱即用的丰富对接机制**来做搜索与聚合。
> **把 API 暴露在 RESTful 接口上是现代架构决策**，使产品**与语言无关**；Elastic 走这条路，就是为了能被多语言环境集成。

**官方支持的客户端**：**Java、Python、.NET、Ruby、Go、JavaScript、Perl、PHP**；
**社区贡献的客户端**：**C++、Kotlin、Scala、Swift、Rust、Haskell、Erlang** 等。
想加新客户端？**给团队提 pull request 即可**。

> [!warning] ⚠️ 语料在此截断（如实标注）
> 全部作者坦言：**逐个讲这些客户端不现实**（他本人也只对 Java、Kotlin、Scala、Python、Go、JavaScript 等少数语言有足够经验），所以本附录只提供 **Java、JavaScript、Python** 三种客户端的高层查询机制。
> **但本语料（PDF p569）在 `C.1 Java client` 的开头就结束了** —— 即 **附录 C 只有导语 + C.1 的两句开场**，后续的 Maven/Gradle 集成、Spring 集成、JavaScript / Python 客户端内容**均不在语料中**。
> 这一附录在笔记里只能记到导语为止，**不要误以为原书内容就这么点**。

#### C.1 Java client（p569）

| 要点 | 说明 |
|---|---|
| 原生支持 | ES 本身用 Java 编写，因此提供**原生的 Java Client 库**来调用 ES API |
| API 风格 | **fluent API builder patterns**（流式构造器） |
| 调用模式 | 同时支持**同步与异步**（blocking 与 nonblocking） |
| Java 版本 | **最低要求 Java 8** —— 应用至少要在 Java 8 上 |
| 后续内容 | 原书声明接下来看 **Maven/Gradle Java 应用**与 **Spring Java 应用**两种集成方式 —— **⚠️ 语料在此结束，以下内容缺失** |

## 补充说明：语料前半部分中的附录 A 早期副本（PDF p364-372）

> [!note] 为何这一节放在最后
> 上一轮处理时，按语料顺序先写到了 PDF p364-372 的附录 A（版本号 **7.14.0**）。本轮读到末尾才发现 **PDF p554-561 还有一份定稿版附录 A（版本号 8.6.2）**，已作为「附录 A（完整版）」写在前面。
> **下面这份是早期副本，保留它只为忠实于语料顺序与上一轮已生成的内容；复习请以「附录 A（完整版）」为准。**

### 附录 A Installation（p364，早期副本）

> [!abstract] 附录主旨
> **和任何产品一样，使用该产品的第一步是下载并安装它。本附录中，我们下载、安装、配置并运行 Elasticsearch 与 Kibana。**
> **安装说明也发布在本书的 GitHub 仓库上。**
> ⚠️ 原书笔误：开头写 "**TIn** this appendix"（多了一个 T）。

#### A.1 Installing **Elasticsearch**（p364）

> **安装 **Elasticsearch** 轻而易举。Elastic 的人花了很大功夫，让产品能以你想要的任何方式安装 —— 二进制、包管理器、docker，甚至在云上。**
> **本书当前的首选是下载二进制安装**，但没理由不去试其他方式。**Elastic 官网的说明相当详尽**，本书没讨论到的安装方式可以去官网查。

##### A.1.1 Download the Elasticsearch Binary（p364）

- **在电脑上搭建 ES 服务器最简单的方式**：**下载压缩包 → 解压 → 执行运行脚本**。
- 下载地址：**elastic.co/downloads/elasticsearch**（页面上几乎有所有操作系统的可下载构件）。
- **本附录演示 Windows 与 MacOS**，其他操作系统**遵循同样的模式，相当直白**。

> [!note] 现实世界的安装（p365）
> 虽然我们选了"下载二进制、跑在本地"这条简单路径，**现实世界通常由不同方式处理**：
> **可能由一个独立团队（也许是 DevOps）负责安装与配置所需环境，并把预配置好的实例提供给开发人员。**
> **软件可以在本地（on-prem）也可以在云上**，取决于组织的 IT 基础设施策略。
> **大多数云厂商（如 AWS、Azure）都提供托管服务**；**Elastic 自己也有托管云产品，可部署在 AWS、Azure 或 Google Cloud 上。**

> [!tip] 版本信息（p365，原样保留）
> **本书写作时 ES 的当前版本是 7.14**（**本书配套代码在 7.8 以上版本测试过**）。
> 作者习惯把软件下载到 **`<my_home>/DEV/platform`** 这个 platform 文件夹。

> [!note] ELASTICSEARCH AND JAVA（p365 NOTE 框）
> **ES 二进制中捆绑了 Java JDK** —— 这样**即使你没装 Java（或版本不兼容），ES 也不会抱怨**，它**直接引用打包好的 Java JDK 继续干活**。
> **如果想装非捆绑版本，去下载页点击标着 "non-JDK binary" 的相应链接**，并**确保 `JAVA_HOME` 已设置并指向你的本地安装**。

##### A.1.2 Starting up on Windows OS（p365）

**步骤（p366，原样保留）**：

```
cmd>cd <INSTALL_DIR>\elasticsearch\bin
cmd> elasticsearch.bat
```

1. 下载成功后，**把 zip 文件解压到安装文件夹**；
2. **以管理员权限启动命令提示符**；
3. 用 `cd` 进入 ES 的 **bin** 文件夹；
4. 执行 **`elasticsearch.bat`** 启动服务器；
5. 一切顺利的话，控制台会打印类似 **`Server Started`** 的输出。

> [!note] 单节点启动（p366）
> **这里我们是以单节点实例启动服务器的。一旦启动，它会自动加入一个只有一个节点（它自己）的集群。**
> **服务器默认可通过 `http://localhost:9200` 访问（默认设置）。**

**Table 2.1（p366）：Elasticsearch Folder Structure（⚠️ 原书表号写作 "Table 2.1"，在附录 A 中应为 Table A.1）**

| Folder Name | Folder Details |
|---|---|
| **`bin`** | **存放启动服务器所需所有脚本以及其他许多工具的二进制文件夹。我们通常不需要碰其他可执行文件，除了最重要的那个用于启动服务器的：`elasticsearh.bat`（或依 OS 而定为 `.sh`）** |
| **`config`** | **服务器配置的所在地，尤其是 `elasticsearch.yml` 文件。大多数属性已为我们设好默认值，因此服务器以合理的默认配置启动** |
| `plugins` | （原书表格未给出描述） |
| `modules` | （原书表格未给出描述） |
| **`logs`** | **运行中的 ES 实例输出日志数据的目录，包括 server 日志与 gc 日志** |
| **`data`** | **数据写入的文件夹，就像一个持久化存储。也就是说，我们所有的文档都存在这里（计算机的文件系统上）** |

> [!warning] ⚠️ 原书遗留编辑备注（如实标注，非正文）
> 表格之后原书有一段显然是**作者留给自己的编辑备注**，未删干净：**"NOTE TO SELF: Maybe I should introduce the folder structure once the hands-on is done?"**
> 另：表格中 `bin` 描述把脚本名写成 **`elasticsearh.bat`**（拼写错误，正确为 `elasticsearch.bat`）。

##### A.1.3 Checking the server's health（p366）

- **打开浏览器访问 `http://localhost:9200`。若服务器运行正常，会看到服务端返回的 JSON 响应**（见图 A.1）。

> [!info] 建议复习原书图表：第 367 页 - 图 A-1「Elasticsearch Server's Home Page」
> 核心结论：这是 ES 发回的一条简单 "**success**" 消息，**表明服务器活着并在运行**。

**两个值得关注的返回属性（p367）**：

| 属性 | 含义 |
|---|---|
| **`name`** | **实例名，默认取我们计算机的名称。可以通过调整配置来修改（稍后会看到）** |
| **`cluster_name`** | **指示该节点所加入集群的名称。ES 为我们提供了默认值，因此当前集群名为 `elasticsearch`（默认设置）** |

##### A.1.4 Starting up on Mac OS（p367）

**步骤（p367，原样保留）**：

```
$>cd /Users/mkonda/DEV/platform/elasticsearch/bin
$>./elasticsearch
```

1. **下载 MacOS 二进制（tar.gz）并解压到期望位置**，例如 **`/Users/<username>/DEV/platform`**；
2. **打开终端，进入安装目录下的 bin 目录**；
3. **执行 `elasticsearch` 运行脚本**；
4. 这会在**单节点集群**中启动 ES 服务器；**控制台输出 "Server Started" 消息即表示启动成功**；
5. 与 Windows 一样，服务器启动后**在浏览器里访问 `http://localhost:9200`**，**应收到相同的 JSON 消息**（⚠️ 原书此处写作 "as shown in the figure **Figure X**: Elasticsearch Server's Home Page" —— **图号未定稿**）。

**Accessing the server using cURL（p368）**

> [!abstract] cURL
> **cURL 是一个非常流行且有用的命令行工具，用于通过 HTTP 与服务器对话。**
> **大多数基于 Unix 的系统默认已安装该工具（或可轻松从网上下载）。Windows 也可以从 https://curl.se/windows 下载二进制。**
> **Unix 用户喜欢用 cURL** —— 一个用于访问 HTTP URL 的命令行工具。
> ⚠️ 原书笔误："**cRUL**"（拼写错误）、"**Elastisearch's**"（拼写错误）。

```
$>curl http://localhost:9200
```

> [!info] 建议复习原书图表：第 368 页 - 图 A-2「Server Response using curl on MacOS」
> 核心结论：用 cURL 访问 `http://localhost:9200` 会得到与浏览器相同的 JSON 响应 —— **这是验证服务器存活最轻量的方式**。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. **precision 与 recall 的公式**分别是什么？为什么二者**此消彼长**？（10.1）
> 2. `match_all` 不写 body 时 ES 幕后做什么？它的默认 boost 是多少？`match_none` 的典型用法是什么？（10.3-10.4）
> 3. 多词 `match` 的**默认运算符是 OR 还是 AND**？如何改成"至少匹配 2 个词"？等价于 AND 的写法是什么？（10.5.4-10.5.5）
> 4. `fuzziness` 的取值含义是什么？**Levenshtein** 与 **Damerau–Levenshtein** 的差别在哪？分别用在哪类查询里？（10.5.6 / 10.10）
> 5. `match_phrase` 少一个词就 0 结果，怎么救？**`slop` 与 `phrase_slop`** 分别用在哪个查询上？（10.6 / 10.9.3）
> 6. `multi_match` 默认类型是什么？它在底层被**重写成什么查询**？`tie_breaker` 的取值区间、默认值与合成公式？（10.8）
> 7. `query_string` 与 `simple_query_string` 的**关键区别**是什么？`simple_query_string` 支持哪些运算符？（10.11-10.12）
> 8. `bool` 的四个子句中，**哪些算分、哪些不算分**？为什么 `must_not` 不影响得分？（11.3）
> 9. **`minimum_should_match` 的默认值**：只有 `should` 时是多少？`should` + `must` 时是多少？（表 11.3）
> 10. `constant_score`、`boosting`（`negative_boost`）、`dis_max`（`tie_breaker`）、`function_score`（`score_mode` / `boost_mode`）各自的用途与默认值？（11.4-11.7）
> 11. `function_score` 里 **`random_score` 怎么做到可复现**？`field_value_factor` 的 `factor` + `modifier` 怎么算？（11.7.1-11.7.3）
> 12. `geo_point` 的 5 种输入格式是什么？**字符串格式与 GeoJSON/WKT 的坐标顺序有什么陷阱**？（12.2.1-12.2.2）
> 13. `geo_bounding_box` / `geo_distance` / `geo_shape` 分别解决什么形状？`geo_shape` 的 `relation` 四个取值与默认值？（12.4-12.6）
> 14. **span 查询解决什么问题**？`span_first` 的 `end`、`span_near` 的 `slop` + `in_order`、`span_within` 的 `little`/`big` 各是什么语义？（12.8）
> 15. **percolate 与普通查询的主客关系**是怎么颠倒的？落地时最容易忽略的工程环节是什么？（12.9.4）
> 16. 跑聚合时为什么要 **`size: 0`**？为什么**不能对 `text` 字段做聚合**，正确做法是什么？（13.1.4 / 13.2.2）
> 17. `stats` 与 `extended_stats` 分别多给出哪些统计量？`cardinality` 为什么是**近似值**？（13.2.6-13.2.8）
> 18. **`calendar_interval` 与 `fixed_interval`** 的区别？为什么 `4q` 会解析失败？`fixed_interval` 的区间起点怎么定？（13.3.1）
> 19. **parent 聚合与 sibling 聚合**的结果分别去哪了？`buckets_path` 在两种情况下分别怎么写？（13.4 / 13.5.3）
> 20. 单节点集群为什么是 YELLOW？用哪个 API 问"为什么分片没分配"？关键 decider 叫什么？（14.1.2）
> 21. **`number_of_shards` 与 `number_of_replicas`** 哪个能动态改、哪个不能？不能改的话怎么办？（14.1.3）
> 22. **heap 内存的经验法则**是多少？为什么？`-Xms` / `-Xmx` 各自是什么？`jvm.options` 能不能编辑？（14.5.3）
> 23. **quorum 公式**是什么？为什么**至少需要 3 个 master-eligible 节点**？split-brain 是怎么发生的？（14.6.4-14.6.5）
> 24. **三道磁盘水位线**的默认值与触发后果分别是什么？flood-stage 之后会怎样？（15.3.3）
> 25. 索引提速的四个旋钮：**随机 ID、`_bulk`、`refresh_interval`、写线程池** —— 各自的收益与代价？（15.2）
> 26. **`copy_to`** 是怎么把查询代价前移的？**keyword 多字段**为什么能省掉分析开销？（15.1.2-15.1.3）
> 27. **六种熔断器**各自的默认值与配置项？子熔断器的阈值从哪继承？（表 15.1）

> [!tip] 全书一句话串讲
> 定义 schema（**映射**）→ 文本经 **分析器** 进 **倒排索引** → 用 **Query DSL** 组装 leaf / compound / 全文 / 地理 / span / 专用查询算 **相关性评分**（**BM25**）→ 用 **聚合** 做分析 → 靠分片副本与 master/quorum 撑起规模（**集群运维**）→ 用水位线、熔断器、`_cat` / `_cluster` API 做 **索引生命周期** 与日常排障。

## 相关笔记

- **映射**
- **分析器**
- **倒排索引**
- **Query DSL**
- **相关性评分**
- **BM25**
- **聚合**
- **高亮**
- **suggest**
- **分片**
- **集群运维**
- **索引生命周期**





