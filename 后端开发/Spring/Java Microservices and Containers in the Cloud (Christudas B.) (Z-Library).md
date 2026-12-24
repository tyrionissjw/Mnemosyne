---
title: "Java Microservices and Containers in the Cloud (Christudas B.) (Z-Library)"
source: "Java Microservices and Containers in the Cloud (Christudas B.) (Z-Library).pdf"
author: "Binildas A. Christudas"
tags:
  - 后端开发
  - Spring
  - Java
  - 微服务
  - Spring Boot
  - Docker
  - Kubernetes
  - Kafka
  - Helm
  - Terraform
  - AWS
  - 复习笔记
date: 2026-09-24
type: review-note
pages: 857
status: 精读完成
rating: 核心必复习
source_chars: 959663
---

# Java Microservices and Containers in the Cloud

> [!abstract] 全文主线
> 本书（Apress，2024，Binildas A. Christudas，ISBN-13 pbk 979-8-8688-0554-7 / electronic 979-8-8688-0555-4，DOI https://doi.org/10.1007/979-8-8688-0555-4）是一条**从"服务怎么写"一路走到"服务怎么上云并自动化交付"**的完整链路，共 15 章 + 6 个附录。
> 全书主线可拆成五段：
> 1. **架构范式打底**（第 1 章）：集中式 → 分布式 → 去中心化三种计算范式，引出原子一致性 vs 最终一致性，再用"服务粒度"（Monolith / Macro / Mini / Micro）和**六边形架构**（Ports & Adapters）统一后面所有例子的骨架。
> 2. **动手写微服务**（第 2-6 章）：[[Spring Boot]] 起手 → **RestTemplate** / **Spring Cloud** / **HATEOAS**+**HAL** → **洋葱架构** + [[GraphQL]] → 消息驱动（[[Kafka]]）→ 生产级消息（**CRUD** over Kafka on [[MongoDB]] / **PostgreSQL**、Aggregator 集成模式、顺序处理与并行处理、分区与线程安全）。
> 3. **容器化**（第 7-9 章）：[[Docker]] 虚拟化原理 → 镜像分层、**Docker Registry**、**Jib** 无 Dockerfile 构建、**Dockerfile** 构建 → **Docker Compose** 编排多容器拓扑（网络 Links/Networks、日志、Volume 文件挂载、PostgreSQL/Kafka/MongoDB 组合）。
> 4. **编排与自动化交付**（第 10-13 章）：[[Kubernetes]] 架构（Control Plane / Node / Pod / ReplicaSet / Deployment / Service / Ingress / StatefulSet / PVC-PV）→ K8s 上的消息微服务（含压测、Ingress 路由）→ **Helm** / **Helmfile** 打包多微服务（含 release upgrade 与 rollback）→ **CI/CD** 与 **Skaffold**。
> 5. **上公有云**（第 14-15 章）：**AWS** **EC2**（**Terraform** **IaC** 建 VPC/子网/NAT/IGW，SSH 部署 fat jar）→ **AWS EKS**（Terraform 建 EKS 集群，kubectl 部署容器）。
> 附录 A-F 是工具速查：**cURL**/**Postman**、[[MongoDB]]、**PostgreSQL**、[[Kafka]]、容器工具、云工具。
>
> 读者读完应能独立完成：**写一个六边形/洋葱架构的消息驱动微服务 pairs（publisher + subscriber）→ 用 Jib 或 Dockerfile 打成镜像 → 用 Compose 在本地连数据库/消息中间件调通 → 写 K8s Deployment/Service/Ingress YAML 部署到集群 → 用 Helm 打包成 chart 并做 upgrade/rollback → 用 Skaffold 串起 CI/CD → 用 Terraform 在 AWS EC2/EKS 上落地**。

> [!note] 本书固定套路（几乎每章都一样，务必记住）
> 每章的每一个微服务实例都严格遵循同一个节奏：`Design the Microservice(s)` → `Code Organization`（树形目录） → `Understanding the Code`（逐个 `pom.xml` / Java 类 / `application.properties` / YAML 讲解） → `Build and Run the Microservice(s)`（`mvn clean install` + `java -jar`） → `Testing the Microservice(s)`（UI / cURL / K8s `kubectl`）。
> 复习时按这五步自查，缺哪一步就是没学会。

> [!tip] 版本与环境（原文使用的工具链）
> - Java / [[Spring Boot]]（`spring-boot-starter-web`、`spring-boot-starter-data-mongodb`、`spring-boot-starter-data-jpa`、`spring-kafka`、`spring-boot-starter-graphql`等）
> - 消息中间件：**Apache Kafka**（含 [[Zookeeper]]，书中使用 9092 / 2181 端口）
> - 数据库：[[MongoDB]]（27017）、**PostgreSQL**（5432）
> - 容器：[[Docker]]、**Docker Compose**、**Docker Hub**、**Jib** Maven 插件
> - 编排：[[Kubernetes]] / **Minikube**、**kubectl**、**Helm**、**Helmfile**
> - CI/CD：**Google Skaffold**
> - 云：**AWS** **EC2** / **EKS**、**Terraform**

---

## 目录概览

| 篇章 | 页码 | 一句话定位 |
|---|---|---|
| Introduction | p27 | 作者写作动机与全书地图 |
| Chapter 1 Microservices for the Enterprise | p1 | 计算范式、一致性、服务粒度、**六边形架构** |
| Chapter 2 More Hands-on Microservices | p45 | RestTemplate / **Spring Cloud** / **HATEOAS**+**HAL** |
| Chapter 3 Onion and Hexagonal Architecture in Practice | p81 | PostgreSQL+RestTemplate、MongoDB+CrudRepository、**洋葱架构**、[[GraphQL]] |
| Chapter 4 Message Oriented Microservices | p133 | 微服务特征、异步请求-应答、Sync over Async、**SEDA** |
| Chapter 5 Microservices Integration in Practice | p171 | 云上伸缩性、Pub/Sub 实例组合、顺序处理、并行处理与线程安全 |
| Chapter 6 Production Grade Message Oriented Microservices | p223 | 线级协议选型、Kafka 上的 CRUD、Aggregator 聚合模式 |
| Chapter 7 Introducing Docker | p281 | 虚拟化类型、容器原理、分层文件系统、**Docker Registry**、**Jib**、**Dockerfile** |
| Chapter 8 Microservice Containers | p345 | 容器网络（Links/Networks）、日志、Volume、与 MongoDB/PostgreSQL 的组合拓扑 |
| Chapter 9 Composing Multi-Service Containers | p405 | **Docker Compose** YAML 与四种组合拓扑（PG / Mongo / PG+Kafka / Mongo+Kafka） |
| Chapter 10 Microservices with Kubernetes | p455 | [[Kubernetes]] 架构、Deployment、Service、路由（ClusterIP/NodePort/LB/Ingress）、状态管理 |
| Chapter 11 Message Oriented Microservices in Kubernetes | p525 | K8s 上的 Kafka 微服务（PG / Mongo）、压测、**Ingress** 路由 |
| Chapter 12 Automating Kubernetes Deployment and Helm | p571 | Docker build/push 自动化、**Helm** 打包、release upgrade/rollback、**Helmfile** |
| Chapter 13 CI/CD for Microservice Containers | p643 | [[DevOps]]、CI/CD 定义、**Skaffold** 工作流与示例 |
| Chapter 14 Microservices in AWS Elastic Compute Cloud | p661 | 云计算模型、**AWS** VPC 组件、**Terraform** 建 EC2、SSH 部署 fat jar |
| Chapter 15 Microservices in AWS Elastic Kubernetes Service | p693 | **EKS** 控制面/工作节点、Terraform 建 EKS、部署容器并测试 |
| Appendix A Using cURL and Postman | p717 | HTTP 调试工具速查 |
| Appendix B Using MongoDB | p727 | Mongo shell / CRUD / 聚合 |
| Appendix C Using PostgreSQL | p741 | psql / DDL / DML |
| Appendix D Using Kafka | p777 | Kafka 命令行速查 |
| Appendix E Container Tools | p785 | Docker / Compose / kubectl 常用命令 |
| Appendix F Cloud Tools | p813 | AWS CLI / eksctl / Terraform 常用命令 |

> [!warning] 页码说明（重要，别看错）
> 语料里的 `<<<PAGE n>>>` 是 **PDF 物理页码**，笔记中标题的 `pX` 一律取这个值。
> 但**原书印刷页码 = PDF 页 − 25**（例如 `<<<PAGE 26>>>` 页脚印的是 `1`，即第 1 章正文第 1 页；`<<<PAGE 69>>>` 页脚印 `45`，即第 2 章起始页）。
> 所以在 Obsidian 里看到 `p112` 去 PDF 阅读器翻到**第 112 页**即可；若按印刷页码对照则需减 25。

> [!note] 关于本笔记的编号
> 原书正文标题**没有数字编号**（只有粗体/非粗体区分层级），层级关系要靠目录（TOC）判断。
> 本笔记的 `x.y.z` 编号是**按目录中的嵌套顺序推导**的，目的是保证"不折叠、不跳级"，不是原文自带的编号。

---

## 前置部分

### Introduction（p24）

> [!abstract] 作者提出的核心问题（原文开篇三问）
> 1. Microservices 承诺的"圣杯"是**并发发布（concurrent releases）**和**选择性伸缩（selective scalability）**——怎么用云原生方式做到？
> 2. 微服务能不能**干掉同步 RPC**，改用异步、基于消息的交互？
> 3. 一旦改成异步，**怎么还能保证终端用户感受到的仍是同步交互体验**？
>
> 本书的回答方式是：**每一层都用异步模式，但把并发用户的 request / response 关联到同一个（或指定的）实例上**——RPC 风格和 messaging 风格都要做到这一点。

**作者自述的"内含 Value"（p24-p25）：**

| 你会学到 | 落地形态 |
|---|---|
| 用 [[Spring Boot]] 做一个简单微服务 | 第 1 章 `02-ProductWeb`，纯内存 DB |
| **HATEOAS**、**六边形架构**、**洋葱架构** + 代码实例 | 第 1、2、3 章 |
| 多个微服务通过 RPC 与 messaging 交互 | 第 2、4、5、6 章 |
| 每层异步，却仍能关联并发请求到同一实例/不同实例 | 第 5 章（顺序/并行处理、分区分配） |
| **CI**/**CD** 与 **Helm** 打包 + 代码 | 第 12、13 章 |
| 构建 [[Docker]] 包并部署到 [[Kubernetes]] | 第 7-11 章 |
| 部署微服务到 **AWS** **EC2** / **EKS** | 第 14、15 章 |

> [!note] 作者资历（About the Author，p21）
> Binildas A. Christudas，印度 IBS Software 技术副总裁，25+ 年分布式系统经验，专注**跨分布式/去中心化系统的数据一致性**、跨公有云跨区域部署、conflict-free replicated eventually consistent 系统；机械工程本科 + 管理学硕士；另著有《Practical Microservices Architectural Patterns》（Apress）与《Service Oriented Java Business Integration》（Packt）；持有 USPTO 专利 "A Method and a System for Facilitating Multitenancy of Services"。
> 技术审校：Yogesh Sharma（印度 Pune，Nice Actimize）。

---

## 正文（第 1-15 章）

### Chapter 1 Microservices for the Enterprise（p26）

> [!abstract] 本章主线
> 作者刻意**不给出微服务的标准定义**（认为业界定义已经太多），而是从三个"不那么常见"的视角切入：
> 1. **计算范式视角**：微服务只是分布式计算的一种形态，但只有叠加"去中心化"能力才真正兑现价值；
> 2. **一致性视角**：去中心化 → 自治 → **最终一致性（eventual consistency）**，这正是微服务区别于"分布式但中心协调"系统的本质；
> 3. **边界视角**：服务粒度（Monolith / Macro / Mini / Micro）决定你能拿到多少收益。
> 最后用**六边形架构**（Ports & Adapters）把上面这些落到代码结构上，并以一个 `ProductWeb` 全套 CRUD 微服务收尾。

> [!tip] 本章自述覆盖的主题（p27）
> - Different computing architecture paradigms
> - Eventually consistent software systems
> - Service granularity
> - The hexagonal architecture metaphor
> - Your first Java microservice in code

#### 1.1 Computing Architecture Paradigms（p26）

> [!note] 为什么先讲范式
> 微服务架构天然是分布式的，必须先理解"它跟其他更熟悉的架构到底差在哪"，否则后面的一致性讨论没有落点。

##### 1.1.1 Centralized Computing（p27）

- 典型形态：中央大型机（mainframe）+ 单色显示器（monochrome monitor）终端。
- 业务这笔交易（transaction）**由中央计算机端到端地决定成功或失败**，交易处理 / 批处理以"服务"形式对外提供。
- 因此归类为**集中式计算范式**。

> [!info] 建议复习原书图表：第 28 页 - 图 1-1 Centralized computing
> 一台中心机挂若干哑终端；核心结论是**决策点唯一且集中**，端到端事务的成败由中心机一手裁决。
> 页 footnote 顺带科普了单色显示器的三种荧光粉：P1 绿、P3 琥珀、P4 白（"page white"）。

##### 1.1.2 Distributed Computing（p29）

- 定义：系统的各组件分布在不同联网计算机上，**通过互相传递消息**来通信和协调动作。
- 关键特征：**通常由某个节点充当 coordinator（协调者/编排者）**，由它决定整笔业务交易的成功或失败。

**分布式计算的五种主要变体（原文逐一列出）：**

| 变体 | 要点 | 代价 / 评价 |
|---|---|---|
| Client–server | 客户端向服务器请求数据并展示给用户；**绝大部分业务规则与校验跑在客户端** | 典型症状是**胖客户端（thick clients）**，客户端二进制分发是件麻烦事 |
| Three-tier | 把客户端智能上移到中间层，客户端变成**无状态瘦客户端** | 应用部署简化到单台中间件服务器，客户端二进制分发为零或极少；**大多数 Web 应用是三层** |
| n-tier | 又称 multi-tier；按**逻辑层（layer）与物理层（tier）**切分，每层有明确职责 | 层间用服务器/进程/网络等物理或逻辑边界隔开 |
| Peer-to-peer | **没有专门的机器提供服务或管理资源**，责任均分给所有 peer，每个 peer 既是 client 又是 server | 例子 BitTorrent；**比特币网络虽然也常被称作 P2P，但作者认为它更接近"去中心化架构"** |
| Microservices | **以功能单元作为分布依据** | 因此一笔业务交易常常需要**多于一个**微服务协作完成 |

> [!info] 建议复习原书图表：第 31 页 - 图 1-2 Distributed computing
> 展示多个参与者通过网络互联；核心结论是**协调者仍然存在**——这是分布式与去中心化的分水岭。

> [!note] 贯穿全书的业务样例：机票预订（p32）
> 原文把 airborne 场景拆成三个功能模块，后面所有一致性讨论都用这套模块：
> - **Availability**：输入日期与目的地，通过 IBE（Internet Booking Engine）列出多家航司可用航班，用户比价后决定。
> - **Booking**：下单并创建 **PNR（Passenger Name Record）**。
> - **Inventory**：订座成功后要在 Inventory 模块里**扣减座位库存**。

##### 1.1.3 Decentralized Computing（p32）

- 定义：应用服务由分布式网络上的**各个独立计算设备/节点**执行，**不存在中心机房/中心控制点**。
- 开发者的收益：不必建设中心控制点 → **灵活性 + 成本节省**。
- 采用该范式的典型协议：**Bitcoin、Ethereum、Uniswap**。

> [!info] 建议复习原书图表：第 33 页 - 图 1-3 Decentralized computing
> 节点之间网状互联无中心；核心结论是**没有任何单一节点对端到端流程负责**，成败由各参与者最终收敛。

> [!note] 微服务如何"也算"去中心化（p34）
> 上述机票三模块拆成微服务后具备三条性质，使其在某种意义下**就是一个去中心化应用（dApp）**：
> 1. **Distributed**：按功能切分并分布（shopping / booking / inventory）。
> 2. **Independent**：每个微服务都能独立于其他服务开发与部署——**前提是你保持了微服务间通信的 API 兼容性**。
> 3. **Availability**：某个微服务挂了，用户仍能从其他存活的微服务拿到功能（**Booking 挂了，用户照样能 shopping**）。
>
> 作者的保留意见：严格说 "decentralized" 这个叫法更适合区块链类应用。

#### 1.2 Eventually Consistent Software Systems（p34）

##### 1.2.1 Atomic Consistency（p34）

**ACID 场景（原子/本地事务）：**

1. 浏览器把用户交易发给业务层服务器；
2. （原文第 2 步在该页排版上缺失，紧接第 3 步）
3. **在先前开启的 ACID 事务上下文内**，Inventory 模块更新 inventory 数据库表；
4. 若库存更新成功，Booking 模块在**同一个事务上下文**里往 booking 表插入预订记录。

> [!warning] 原文缺失标注
> 第 35 页 Figure 1-4（ACID transactions）配图下方的步骤列表，语料中**只有步骤 1、3、4**，**第 2 步没有出现**（PDF 抽取时可能落在图注区域被吞掉）。此处如实标注"原文此处缺少第 2 步"，不作臆补。

> [!note] 什么情况下它是 local transaction
> 当 **booking 表与 inventory 表在同一个数据库**，且 **booking 与 inventory 两个组件是同一个中间层服务器里的两个模块**时，该事务是**本地事务**：两张表的更新要么一起成功，要么一起回滚，具备**原子（ACID）性**。

> [!info] 建议复习原书图表：第 35 页 - 图 1-4 ACID transactions
> 核心结论：**本地事务的原子性依赖于"同库 + 同进程"**；一旦拆成微服务、拆库，这张图的假设就失效了。
> 同页 footnote：ACID = Atomicity, Consistency, Isolation, Durability；具备这四性的数据库操作方可称为 ACID transaction，施加这些操作的存储系统称为 transactional system。

##### 1.2.2 Eventual Consistency（p36）

**微服务化后的同场景（Figure 1-5 Inter-microservice transactions）：**

1. Booking app 把用户交易发给业务层服务器；
2. 交易被 booking 微服务拦截；下单前，booking 微服务向 inventory 微服务发"扣库存"请求；**但此时无法开启全局事务把请求包进去**——因为扣库存请求通常是一次**同步 REST 调用**，而**跨微服务的分布式事务不被鼓励**；
3. 没有分布式事务上下文，booking 微服务只能收到对方返回的 success/failure；
4. Inventory 更新自己的表并返回成功/失败；若成功，booking 微服务往自己的表插入预订记录并向终端用户返回成功。

> [!warning] 核心易错点：不一致窗口从哪里来
> 若**第 3 步库存表更新成功，但第 4 步 booking 表创建预订失败**，两张表的数据一致性就破裂了。
> 原文明确：**此时需要人工介入（manual intervention）**来纠正，把两个微服务拉回 eventually consistent。
> 注意作者用词是 "bring these two microservices back to eventually consistent" —— 微服务语境下"最终一致"默认是**靠补偿/人工兜底**，不是靠数据库自动回滚。

> [!info] 建议复习原书图表：第 36 页 - 图 1-5 Inter-microservice transactions
> 核心结论：**同步 REST 调用无法传播事务上下文**，因此跨微服务的数据一致性必须由应用层自己负责。

##### 1.2.3 Eventually Consistent, Decentralized Systems（p38）

> [!question] 作者提出的新问题
> 反过来想：如果 **inventory 微服务压根没在运行**，booking 微服务连同步 REST 都发不通，那么预订也就整体失败了。怎么办？

**解法：用松耦合的 [[JMS]] 或 **AMQP** 风格消息协议替代同步 REST。改造后的机票预订流程：**

1. 浏览器把用户交易发给业务层服务器；
2. 交易被 booking 微服务拦截；下单前，Booking 模块**往消息通道（messaging channel）发一条 "flight booked" 消息**；
3. booking 微服务**立刻**往自己的库建预订记录，并**立刻给终端用户返回响应**；
4. "flight booked" 消息会被任意感兴趣的微服务取走——本例中是 inventory 微服务；
5. inventory 微服务更新库存表，并（可选地）往消息通道回送一条成功/失败消息。

> [!note] 关键结论
> - 可以把 **Step 2 与 Step 3 包在同一个事务范围内**来提高可靠性（本地事务 + 发消息）。
> - 设计上的本质变化：**业务交易横跨多个微服务，整笔交易是否完成由各微服务各自完成的子交易"最终"共同决定**；**没有一个微服务单独负责控制端到端流程** —— 这才叫真正的去中心化。
> - 副作用：即便 inventory 暂时不可用，booking 也能先落库并快速响应用户，可用性显著提升。

> [!warning] 适用范围限定（原文自述）
> 以上讨论**假设库存充足**。库存受限的更复杂场景不在本书范围内（"beyond the scope here"）。

> [!info] 建议复习原书图表：第 38 页 - 图 1-6 Decentralized microservices
> 核心结论：**引入消息通道后，调用链从"星型同步依赖"变成"事件广播 + 各自自治"**，单点不可用不再级联阻断整笔交易。

#### 1.3 Service Granularity（p40）

> [!tip] 为什么要讨论粒度
> 正确理解粒度层级，才能清楚不同形态的**可能性与局限**：收益不是"越细越好"，而是"拆到哪一层才拿得到想要的收益"。

##### 1.3.1 Monolith（p40）

- 单体架构经常**与另一节点上的数据库通信**，且**所有功能模块都紧耦合到这唯一的数据库**上。

> [!info] 建议复习原书图表：第 40 页 - 图 1-7 A monolith architecture
> 核心结论：**瓶颈在单一数据库**——模块虽多，但没有独立的数据所有权，因此谈不上独立部署与独立伸缩。

##### 1.3.2 Macroservice（p41）

- 各功能模块**分别打包进不同的 `.jar`（Java archive）**。
- 但**部署形态与单体一样**：所有 jar 被打进**单个 `.ear` 或 `.war`（web archive）**，再部署到**单个节点**。

> [!warning] 易混淆
> Macroservice 的"拆"只发生在**编译/打包单元**层面，**没有改变部署单元与运行节点**——所以它拿不到独立伸缩、独立发布这些微服务收益。这是面试常考点。

##### 1.3.3 Mini Service（p41）

> [!info] 建议复习原书图表：第 42 页 - 图 1-9 A mini service architecture
> 介于 macroservice 与 microservices 之间；核心结论是**部署单元开始变多，但仍未达到每个功能自治"数据 + 运行时"的程度**。
> ⚠️ 原文第 41 页只给出图注标题（图 1-9），**没有给出 mini service 的正文明确定性文字定义**，此处如实标注，不作补写。

##### 1.3.4 Microservices（p42）

> [!info] 建议复习原书图表：第 43 页 - 图 1-10 A microservice architecture
> 核心结论：**每个微服务拥有自己的服务边界与运行时**，因而可以**polyglot（多语言/多技术栈）**——每个微服务自选实现技术与架构，同时**仍然用标准协议**暴露接口并与 peer 微服务交互。
> 这是 microservices 相对于 monolith / macroservice 的**最大新增收益**（原文措辞 "One notable advantage ... promotes polyglot technologies"）。

**四种粒度对照表：**

| 粒度 | 打包单元 | 部署单元 | 数据 | 是否可 polyglot | 能否选择性伸缩 |
|---|---|---|---|---|---|
| Monolith | 1 | 1（单节点） | 单一库、所有模块紧耦合 | 否 | 否 |
| Macroservice | 多个 `.jar` | 1 个 `.ear`/`.war`（单节点） | 单库 | 否 | 否 |
| Mini Service | 多个（介于两者之间） | 多个 | 部分 | 有限 | 有限 |
| Microservices | 多个 | 多个，各自独立 | 各自 | **是** | **是** |

#### 1.4 The Hexagonal Architecture Metaphor（p43）

> [!abstract] 本节逻辑链
> 分层架构 →（把方向旋转 90°）→ 端口与适配器 →（成体系）→ **六边形架构**。作者用这个隐喻回答"如何让 loosely coupled 系统真的可测、可替换外部依赖"。

##### 1.4.1 Layered Architecture（p44）

> [!info] 建议复习原书图表：第 44 页 - 图 1-11 Layered architecture
> 典型自上而下的分层栈（UI → Business → Persistence/DB）；核心结论是**依赖方向是自上而下单向的，业务层不可避免地依赖下层基础设施**，这正是要被端口/适配器解决的问题。

##### 1.4.2 The Ports and Adapter Architecture（p44）

- 出处：**Alistair Cockburn，2005 年，在其博客上提出**。原文引述其原话：
  > "Allow an application to equally be driven by users, programs, automated test or batch scripts, and to be developed and tested in isolation from its eventual runtime devices and databases."
- 解读：把**应用（application）当作系统的中心工件**；**所有输入进入、所有输出离开，都要经过 port（端口）**，port 把应用与一切外部工具、技术、交付机制隔离开来。
- 应用**不应该知道**是谁/什么在发输入、谁在收输出。
- 目的：保护应用免受**技术演进与业务需求演进**的冲击——否则应用开发完不久就被淘汰。

**Port 与 Adapter 的严格定义：**

| 概念 | 定义 | 在 Java 中的形态 |
|---|---|---|
| **Ports** | 与消费者无关的（consumer-agnostic）**进入 / 离开应用的出入口** | 一个 **Java 接口**；更抽象地说，可以是 **HTTP REST 接口**、**JMS 或 AMQP 消息接口** |
| **Adapter** | 实现**客户端已知的接口**，同时提供对**客户端不知道的那个类**的访问 | 一个 adapter 对象，提供接口承诺的功能，**却不假定这个接口背后由哪个类实现** |

**Ports & Adapters 显式识别出的三块基础代码：**

1. **Interface**：让某种用户界面得以运行的代码，不管这个 UI 是哪种类型。
2. **Business**：业务逻辑代码，即**应用核心（application core）**，供 UI 调用来"让事情发生"。
3. **Infrastructure**：把 application core 接到**数据库、消息队列、第三方 API**等工具上的代码。

> [!note] Primary/Driving 与 Secondary/Driven 适配器（原文左右两侧之分，p46-p47）
> - **Primary / driving adapters**：**对外提供服务**（给用户界面）。左侧的 **port 及其具体实现（use case）都归属应用内部**。
> - **Secondary / driven adapters**：代表与后端资源的连接，**总是被动响应 primary adapter 的动作**，它们**消费服务**（来自基础设施）。右侧的 **port 归属应用内部，但其具体实现归属应用外部**，它包装的是某个供应商的外部基础设施。
>
> 一句话记：**左边"我提供服务 + 实现也在内"，右边"我定义接口在内、实现在外且被适配"**。

> [!info] 建议复习原书图表：第 45 页 - 图 1-12 The layered architecture, orientation changed
> 把图 1-11 的分层栈旋转方向；核心结论：**旋转后"外部"被推到应用的两侧（左侧 driving / 右侧 driven），中间的 application core 不再依赖任何一侧的具体技术**——这一步是 Ports & Adapters 到六边形的关键视觉转换。

##### 1.4.3 Hexagonal Architecture（p47）

> [!note] 结论
> Ports and adapters 通过一层**抽象（abstraction layer，实现为 port + adapter）**来**保护并复用内层（business layer）**，这就是六边形架构的实质。第 1 章鸟瞰，第 2 章继续给更多例子。

#### 1.5 Microservice Metamodel（p47）

> [!info] 建议复习原书图表：第 47 页 - 图 1-13 The microservices metamodel
> 核心结论：**一个微服务在本章语境下的标准"零件清单"是 8 个角色**，作者后面所有例子都按这张 metamodel 落代码。

| 元模型元素 | 说明 |
|---|---|
| **REST controller** | 基于 HTTP 的 REST 控制器类，标注 `@RestController` |
| **POJO service** | 核心业务逻辑；这个类要**屏蔽一切入口/出口变化**以便复用 |
| **ORM repository** | 处理数据库持久化逻辑的 ORM repository 类 |
| **Aggregate entity** | 基于领域模型的、**可复用的**领域实体 |
| **Data store** | 基础设施的持久化存储 |
| **Message listener** | 基于 **JMS 或 AMQP** 的控制器类 |
| **Client program** | 使用 ports 出口到其他类型基础设施的程序 |
| （第 8 项元模型条目在原文 p48-p49 排版中缺失） | ⚠️ 原文 bullet 列表在遍历到一半时被 `1-14` 图注打断，语料未见第 8 条，如实标注缺失 |

> [!info] 建议复习原书图表：第 50 页 - 图 1-14 Process vs. service relationship
> 核心结论（原文 bullet）：
> - **一个服务暴露一个服务接口**；
> - **一个服务可以是其他服务的聚合**；
> - **一个进程聚合并编排许多服务，甚至编排其他进程**；
> - **一个进程也暴露一个服务接口**。

#### 1.6 Your First Java Microservice（p50）

##### 1.6.1 Spring Boot（p51）

- [[Spring Boot]] 采用**对 Spring 平台及众多第三方 Java 库的"有主张（opinionated）"视角**，让你能方便地创建**独立的、生产级的、基于 Spring 的、可以"just run"**的应用。
- 它沿用开发者在使用 Spring 与第三方库时的惯例与用法模式 → **绝大多数 Spring Boot 应用只需极少的 Spring 配置**。
- 本书**不详细覆盖 Spring Boot**（超出范围）。

> [!tip] 构建方式说明（贯穿全书，p50-p51）
> 所有项目都是标准 Maven 结构，可以导入任意 IDE，**也可以完全不用 IDE**、仅在 Windows / Mac 终端里用命令构建运行。书中不讨论 IDE 用法。

##### 1.6.2 Design Your First Hexagonal Microservice（p51）

> [!info] 建议复习原书图表：第 52 页 - 图 1-15 Product web microservice / 第 53 页 - 图 1-16 Product web microservice core entities
> 核心结论：**`ProductRestController` 就是 primary / driver adapter**，它包着一个 **HTTP port**；职责是把交付机制（此处是浏览器请求）翻译**成 application core 里的一次方法调用**，业务核心完全不知道外面是浏览器。

##### 1.6.3 Code Organization（p53）

- 源码位置：书籍产品页 **www.apress.com/9798868805547**（见该书页面上的 GitHub 链接）。
- 本例在 `ch01\ch01-01` 目录，根目录有 `pom.xml`（标准 Maven 结构）。

```
ch01/ch01-01
├── 02-ProductWeb
│   ├── make.bat / make.sh / run.bat / run.sh
│   ├── pom.xml
│   └── src/main
│       ├── java/com/acme/ecom/product
│       │   ├── EcomProdMicroAppl.java
│       │   ├── InitComponent.java
│       │   ├── controller
│       │   │   ├── ProdRestContr.java
│       │   │   └── ProdRestConConfig.java
│       │   ├── db
│       │   │   └── InMemoryDB.java
│       │   └── model
│       │       ├── Product.java
│       │       └── ProductCategory.java
│       └── resources
│           ├── application.properties
│           ├── log4j2-spring.xml
│           └── static
│               ├── css/{app.css, bootstrap.css}
│               ├── js/{app.js, controller/product_controller.js, service/product_service.js}
│               └── product.html
├── README.txt
├── make.sh
├── makeandrun.bat
└── makeandrun.sh
├── pom.xml
```

> [!note] 目录职责（原文说明）
> - `.../02-ProductWeb/src/main/java` —— 微服务的 Java 源码。
> - `.../02-ProductWeb/src/main/resources` —— 微服务配置 + **Web 前端源码**（让用户能用浏览器与微服务交互）。
> - 最外层还有用于 build / run 的脚本。

##### 1.6.4 Understanding the Code（p55）

**领域模型（Listing 1-2，故意做得很简单）：** 电商站点上架的商品；多个商品归属一个商品品类，所以先展示品类，用户浏览品类看其下的商品。

```java
public class Product {
    @Id
    private String productId;
    private String name;
    private String code;;
    private String title;
    private Double price;
}
public class ProductCategory {
    @Id
    private String id;
    private String name;
    private String title;
    private String description;
    private String imgUrl;
}
```

> [!warning] 原文笔误标注
> Listing 1-2 里 `Product.code` 字段后面写了**两个分号 `code;;`**（原文如此）。Java 语法上合法（第二个 `;` 是空语句），但显然是**打字笔误**，照书敲代码时注意别以为是某种特殊写法。

**REST / HTTP Port —— `getAllProducts`（Listing 1-3）：**

```java
@RestController
public class ProductRestController{
    @Autowired
    private InMemoryDB inMemoryDB;
    @RequestMapping(value = "/productsweb",
        method = RequestMethod.GET,
        produces = {MediaType.APPLICATION_JSON_VALUE})
    public ResponseEntity<List<Product>> getAllProducts() {
        List<Product> products = inMemoryDB.getAllProducts();
        if(products.isEmpty()){
            return new ResponseEntity<List<Product>>(
            HttpStatus.NOT_FOUND);
        }
        List<Product> list = new ArrayList<Product> ();
        for(Product product:products){
            list.add(product);
        }
        return new ResponseEntity<List<Product>>(list,
            HttpStatus.OK);
    }
}
```

| 要点 | 说明 |
|---|---|
| 空集合处理 | `products.isEmpty()` 时返回 **`HttpStatus.NOT_FOUND`**（404），不是 200 + 空数组 |
| 正常返回 | 200 OK + `List<Product>` |
| 委派方向 | Controller → `InMemoryDB`（应用核心），Controller 只做协议翻译 |

**REST / HTTP Port —— 其余 CRUD（Listing 1-4）：**

```java
public class ProductRestController{
    @RequestMapping(value = "/productsweb/{productId}",
        method = RequestMethod.GET,
        produces = MediaType.APPLICATION_JSON_VALUE)
    public ResponseEntity<Product> getProduct(@PathVariable(
        "productId") String productId) {
        Product product = inMemoryDB.getProduct(productId);
        if (product == null) {
            return new ResponseEntity<Product>(
                HttpStatus.NOT_FOUND);
        }
        return new ResponseEntity<Product>(product,
            HttpStatus.OK);
    }
    @RequestMapping(value = "/productsweb",
        method = RequestMethod.POST,
        produces = MediaType.APPLICATION_JSON_VALUE)
    public ResponseEntity<Product> addProduct(
        @RequestBody Product product) {
        Product productFound = inMemoryDB.getProduct(
            product.getProductId());
        if (null != productFound) {
            return new ResponseEntity<Product>(
                HttpStatus.CONFLICT);
        }
        inMemoryDB.addProduct(product);
        return new ResponseEntity<Product>(product,
            HttpStatus.OK);
    }
    @RequestMapping(value = "/productsweb/{productId}",
        method = RequestMethod.DELETE,
        produces = MediaType.APPLICATION_JSON_VALUE)
    public ResponseEntity<Product> deleteProduct(
        @PathVariable("productId")String productId) {
        Product productFound = inMemoryDB.getProduct(
            productId);
        if (productFound == null) {
            return new ResponseEntity<Product>(
                HttpStatus.NOT_FOUND);
        }
        inMemoryDB.deleteProduct(productId);
        return new ResponseEntity<Product>(
            HttpStatus.NO_CONTENT);
    }
    @RequestMapping(value = "/productsweb/{productId}",
        method = RequestMethod.PUT,
        produces = MediaType.APPLICATION_JSON_VALUE)
    public ResponseEntity<Product> updateProduct(
        @PathVariable("productId")String productId,
        @RequestBody Product product) {
        Product currentProduct = inMemoryDB.getProduct(
            productId);
        if (currentProduct == null) {
            return new ResponseEntity<Product>(
                HttpStatus.NOT_FOUND);
        }
        currentProduct.setName(product.getName());
        currentProduct.setCode(product.getCode());
        currentProduct.setTitle(product.getTitle());
        currentProduct.setPrice(product.getPrice());
        Product newProduct = inMemoryDB.updateProduct(
            currentProduct);
        return new ResponseEntity<Product>(newProduct,
            HttpStatus.OK);
    }
}
```

**这张 Controller 的状态码契约表（务必背下来，后面各章反复沿用）：**

| 方法 | HTTP | 路径 | 前置失败 → 状态码 | 成功 → 状态码 |
|---|---|---|---|---|
| `getAllProducts` | GET | `/productsweb` | 列表为空 → **404 NOT_FOUND** | **200 OK** + List |
| `getProduct` | GET | `/productsweb/{productId}` | 查不到 → **404 NOT_FOUND** | **200 OK** + Product |
| `addProduct` | POST | `/productsweb` | 同 `productId` 已存在 → **409 CONFLICT** | **200 OK** + Product |
| `deleteProduct` | DELETE | `/productsweb/{productId}` | 查不到 → **404 NOT_FOUND** | **204 NO_CONTENT** |
| `updateProduct` | PUT | `/productsweb/{productId}` | 查不到 → **404 NOT_FOUND** | **200 OK** + 更新后的 Product |

> [!note] 更新语义
> `updateProduct` **不是整对象替换**：它先按 `productId` 取出 `currentProduct`，再只把 `name / code / title / price` **四个字段逐个 set 上去**，然后 `updateProduct(currentProduct)` 回写。所以请求体里漏字段**不会把原值抹成 null**。

> [!warning] 原文不一致标注（3 处）
> 1. **Listing 1-3 与 Listing 1-4 的标题完全一样**（都叫 "REST Based HTTP Port for getAllProducts ... ProductRestController.java"），但 Listing 1-4 实际内容是**其余 CRUD 方法**。这是原文 caption 复制粘贴造成的。
> 2. Listing 1-3 / 1-4 声称的文件路径是 `controller\ProductRestController.java`，而 Listing 1-1 目录树里写的是 `controller\ProdRestContr.java`。（第 2 章 p49 有注释说明：**部分 Java 类名因排版宽度被缩写**——这解释了差异，但两处同时出现确实容易卡住读者。）
> 3. Listing 1-4 的片段开头写的是 `public class ProductRestController{`，**没有重复 `@RestController` 注解**，因为它承接 Listing 1-3，并非独立类。

##### 1.6.5 Build and Run the Code（p60）

- 本例**没有任何外部资源依赖**（无数据库、无消息队列），是"任何人能想到的最简单的微服务"，但**仍具备完整 CRUD 功能**，所以构建启动非常轻松。
- 前置条件：本机装好 **Java 与 Maven**。

```bash
mvn -Dmaven.test.skip=true clean package
java -jar -Dserver.port=8080 ./02-ProductWeb/target/Ecom-Product-Web-Microservice-0.0.1-SNAPSHOT.jar
```

**也可用脚本一步到位（Mac 用 shell，Windows 用 bat）：**

```bash
(base) binildass-MacBook-Pro:ch01-01 binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/Code/ch01/ch01-01
binildass-MacBook-Pro:ch01-01 binil$ sh makeandrun.sh
```

**典型构建输出（Listing 1-6 摘录，含真实耗时）：**

```
[INFO] Scanning for projects...
[INFO] Reactor Build Order:
[INFO]
[INFO] Ecom-Product-Web-Microservice                  [jar]
[INFO] Ecom                                           [pom]
[INFO] --------<com.acme.ecom.product:Ecom-Product-Web-Micro
[INFO] Building Ecom-Product-Web-Mi 0.0.1-SNAPSHOT    [1/2]
[INFO] --------------------------------[ jar ]--------------
...
[INFO] Ecom-Product-Web-Microservice .... SUCCESS [  1.705 s]
[INFO] Ecom ............................. SUCCESS [  0.019 s]
[INFO] BUILD SUCCESS
[INFO] Total time:  1.902 s
[INFO] Finished at: 2023-12-13T11:32:38+05:30
```

**启动日志（Spring Boot banner + 关键行）：**

```
  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::                (v3.2.0)
2023-12-13 11:32:39 INFO  Startup…:50 - Starting EcomProd...
2023-12-13 11:32:39 DEBUG StartupInfoLogger.logStarting:51 -
Running with Spring Boot v3.2.0, Spring v6.1.1
2023-12-13 11:32:40 INFO  InMemoryDB.initDB:71 - Start
2023-12-13 11:32:40 INFO  InMemoryDB.initDB:92 - Ending.
2023-12-13 11:32:40 INFO  Initial...init:35 - Start
2023-12-13 11:32:40 DEBUG Initial...init:37 - Doing Nothing...
2023-12-13 11:32:41 INFO  Start…:56 - Started EcomProd...
2023-12-13 11:32:46 INFO  ProdRest...getAllProducts:64 - Start
2023-12-13 11:32:46 DEBUG ProductRest...lambda$getAll$0:74 -
Product [productId=1, ...
2023-12-13 11:32:46 INFO  ProdRest.getAllProducts:75 – Ending
```

> [!note] 真实版本信息（从日志可得）
> **Spring Boot v3.2.0 / Spring v6.1.1**，构建时间戳 `2023-12-13T11:32:38+05:30`；Reactor 顺序为 `Ecom-Product-Web-Microservice [jar]` → `Ecom [pom]`；`InMemoryDB.initDB` 在启动阶段就被调用（`Start` → `Ending.` 两行日志），说明**示例数据是在应用启动时灌入内存的**。

##### 1.6.6 Test the Microservice Using UI（p63）

按图中顺序走一遍完整 UI 流程（4 张截图）：

| 步骤 | 图 | 页面/PDF 页 |
|---|---|---|
| 用浏览器访问微服务首页 | 图 1-17 Accessing the microservice using a browser | p63 |
| 新增一个商品 | 图 1-18 Adding a new product | p64 |
| 列出刚新增的商品 | 图 1-19 Listing the newly added product | p65 |
| 修改商品 | 图 1-20 Update the product | p66 |
| 列出修改后的商品 | 图 1-21 Listing the updated product | p67 |
| 确认删除 | 图 1-22 Confirming Delete | p68 |

##### 1.6.7 Test the Microservice Using cURL（p68）

- 也可以用 **cURL** 或 **Postman** 测试本微服务实现的所有方法。
- 详细用法见 **Appendix A（p717）**。

#### 1.7 Summary（p68）

> [!note] 本章小结（作者的自我复盘）
> - 作者**刻意不给微服务下定义**（业界定义太多），而是从"它如何嵌入更大的计算范式"这个角度去看。
> - 重点看这些**区分性特征如何转化为执行业务交易的更强能力**。
> - 用例子展示了什么是**六边形架构**。
> - **第 2、3 章会继续给更多例子**，让你清楚看到：一旦采纳六边形架构原则，你的微服务会具备怎样的设计结构与质量属性。

---

### Chapter 2 More Hands-on Microservices（p69）

> [!abstract] 本章主线
> 第 1 章做了最简单的微服务（内存 DB）。本章**逐步加复杂度**，每个例子都比前一个难一点，一层一层往上垒。

> [!tip] 本章四个例子（p69 自述，顺序即难度递增）
> 1. 把第 1 章的例子增强成访问 **[[MongoDB]]**（MongoDB + RestTemplate）
> 2. 引入 **Spring Cloud**（Feign client）
> 3. 讨论 **HAL 与 HATEOAS**
> 4. 用 [[Spring Boot]] 实现一个 **HATEOAS 微服务**
>
> 本章"完全动手向"，但例子仍然简单：**不需要理解复杂业务或实体关系**，重点在学技术栈与架构变体。

#### 2.1 Microservices Using MongoDB and RestTemplate（p70）

- 会有**两个微服务**：**consumer（消费方）** 与 **provider（提供方）**，彼此用 REST 协议通信。
- provider 微服务还要与 NoSQL 数据库 **[[MongoDB]]** 交互。

##### 2.1.1 Design the Microservices（p70）

> [!info] 建议复习原书图表：第 70 页 - 图 2-1 Consumer and provider microservice design
> 核心结论：**浏览器只打 Product Web（consumer），Product Web 不做任何业务逻辑，直接把调用委派给 Product Server（provider）**。故意让 Web 侧保持简单，是为了把这个"微服务间通信怎么发起"的模板暴露出来，方便你在真实场景里复用扩展。

**本设计中三个 port 的分工：**

| Port | 所在微服务 | 作用 |
|---|---|---|
| HTTP REST Port（`@RestController`） | 两边都有 | driver port：把浏览器请求翻译成 core 的方法调用 |
| **RestTemplate** | Product Web | 另一个 port，"只不过是关于应用核心如何使用它的一份规格说明"；**具体实现（driven adapter）由 Spring 在需要处按类型提示注入** |
| **`ProductRepository`** | Product Server | 第三个 port：定义按实体 ID 做 CRUD 的持久化接口；Spring 运行时提供实现 |

> [!note] 刻意省略的层次
> Product Server 侧**没有典型的分层**（没有 service / component stereotype 类），Product entity 直接充当 application core —— 作者明说这是为了**降低示例整体复杂度**。

##### 2.1.2 Code Organization（p71）

```
ch02/ch02-01
├── 01-ProductServer            # provider
│   ├── pom.xml
│   └── src/main
│       ├── java/com/acme/ecom/product
│       │   ├── EcomProductMicroApp.java
│       │   ├── InitComponent.java
│       │   ├── controller/ProdRestControl.java
│       │   ├── model/Product.java
│       │   └── repository
│       │       ├── ProductRepository.java
│       │       └── ProdRepConfig.java
│       └── resources
│           ├── application.properties
│           └── log4j2-spring.xml
├── 02-ProductWeb               # consumer
│   ├── pom.xml
│   └── src/main
│       ├── java/com/acme/ecom/product
│       │   ├── EcomProdMicroApp.java
│       │   ├── InitComponent.java
│       │   ├── controller
│       │   │   ├── ProdRestControl.java
│       │   │   └── ProdRestConfig.java
│       │   └── model
│       │       ├── Product.java
│       │       └── ProductCategory.java
│       └── resources
│           ├── application.properties
│           ├── log4j2-spring.xml
│           └── static
│               ├── css/{app.css, bootstrap.css}
│               ├── js/{app.js, controller/product_controller.js, service/product_service.js}
│               └── product.html
└── pom.xml
```

> [!warning] 类名被缩写（原文 p49 Note 原话）
> "The names of a few of the Java classes in Listing 2-1 has been **shortened for formatting purposes**." —— 目录树里的 `ProdRestControl.java` 实际对应正文 Listing 里的 `ProductRestController.java`。看书时别以为是两个类。

##### 2.1.3 Understanding the Code（p74）

**provider（Product Server）的 HTTP Port（Listing 2-2）：**

```java
@RestController
public class ProductRestController {
    @Autowired
    private ProductRepository productRepository;
    @RequestMapping(value = "/products",
        method = RequestMethod.GET,
        produces = {MediaType.APPLICATION_JSON_VALUE})
    public ResponseEntity<List<Product>> getAllProducts() {
        List<Product> products = productRepository.findAll();
        if(products.isEmpty()){
            return new ResponseEntity<List<Product>>(
                HttpStatus.NOT_FOUND);
        }
        List<Product> list = new ArrayList<Product> ();
        for(Product product:products){
            list.add(product);
        }
        list.forEach(item->LOGGER.debug(item.toString()));
        return new ResponseEntity<List<Product>>(list,
            HttpStatus.OK);
    }
}
```

- 相比第 1 章：**把 `InMemoryDB` 换成了 `ProductRepository`**，其余结构一致，所以作者**不重复粘贴其余 CRUD 代码**（与 Listing 1-4 唯一差别就是数据源）。

**通往 MongoDB 的抽象 port（Listing 2-3）：**

```java
@RepositoryRestResource(collectionResourceRel = "productdata",
path = "productdata")
public interface ProductRepository extends
        MongoRepository<Product, String>  {
    public List<Product> findByCode(
        @Param("code") String  code);
}
```

> [!note] 关键点
> - 因为继承了 `MongoRepository`，**全部默认 CRUD 方法声明都被继承**，所以只需声明自定义方法（本例 `findByCode`）。
> - `@RepositoryRestResource` 的 `collectionResourceRel` / `path` 都设为 `productdata` → 该资源通过 **`/productdata`** 暴露（后面 HAL 浏览器就访问这个路径）。

**Product Server 主类（Listing 2-4）：**

```java
@SpringBootApplication
public class EcomProductMicroserviceApplication {
    public static void main(String[] args) {
        SpringApplication.run(
            EcomProductMicroserviceApplication.class, args);
    }
}
```

**Product Server 配置（Listing 2-5，`application.properties`）：**

```properties
spring.data.mongodb.uri=mongodb://localhost:27017/test
server.port=8081
spring.application.name = product-server
```

> [!warning] 原文不一致标注
> Listing 2-4 标注的路径是 `.../EcomProductMicroserviceApplication.java`，而 Listing 2-1 目录树里是 `EcomProductMicroApp.java`。同一章两种叫法，按之前的说明应视为"排版缩写"，但 Look up 代码时要注意。

**consumer（Product Web）的 HTTP Port（Listing 2-6）：**

```java
@RestController
public class ProductRestController{
    @Value("${acme.PRODUCT_SERVICE_URL}")
    private String PRODUCT_SERVICE_URL;
    @Autowired
    private RestTemplate restTemplate;
    @RequestMapping(value = "/productsweb",
        method = RequestMethod.GET,
        produces = {MediaType.APPLICATION_JSON_VALUE})
    public ResponseEntity<List<Product>> getAllProducts() {
        ParameterizedTypeReference<List<Product>>
            responseTypeRef = new ParameterizedTypeReference<
                List<Product>>() {};
        ResponseEntity<List<Product>> entity =
            restTemplate.exchange(PRODUCT_SERVICE_URL,
                HttpMethod.GET, (HttpEntity<Product>) null,
                responseTypeRef);
        List<Product> productList = entity.getBody();
        return new ResponseEntity<List<Product>>(productList,
            HttpStatus.OK);
    }
}
```

**对应配置项：**

```properties
acme.PRODUCT_SERVICE_URL = http://localhost:8081/products
```

> [!note] 为什么要 `ParameterizedTypeReference`
> 返回类型是**泛型 `List<Product>`**，Java 泛型擦除会让 Jackson 无法知道要反序列化成什么元素类型；用匿名子类 `new ParameterizedTypeReference<List<Product>>() {}` 把泛型类型信息**保留到运行时**传给 `exchange(...)`。这是 `RestTemplate` 处理泛型返回值最容易踩的坑。

**RestTemplate 适配器的 Bean 配置（Listing 2-7，`ProductRestControllerConfiguration.java`）：**

```java
@Bean
    RestTemplate restTemplate() {
        ObjectMapper mapper = new ObjectMapper();
        mapper.configure(
            DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES,
                false);
        MappingJackson2HttpMessageConverter converter =
            new MappingJackson2HttpMessageConverter();
        converter.setSupportedMediaTypes(
            MediaType.parseMediaTypes("application/json"));
        converter.setObjectMapper(mapper);
        return new RestTemplate(Arrays.asList(converter));
    }
}
```

> [!warning] 易错点：为什么关掉 `FAIL_ON_UNKNOWN_PROPERTIES`
> 默认是 **true**（遇到未知字段抛异常）。这里显式设为 **false**，意味着**服务端多返回几个字段不会炸**。跨微服务演进（provider 先加了字段、consumer 还没升级）时这是必需的容错手段。
> 另外这里只注册了 `application/json` 一种 media type 的 converter —— 别指望它能直接处理 `text/plain`。

> [!note] 注入时机
> 原文强调：此后 Product Web 只要需要跟 Product Server 的外部 API 通信，**你要的就是一个实现了该 RestTemplate 接口的对象，而 Spring 会把这个对象给你**。（严格说 `RestTemplate` 是类不是接口，原文此处措辞 "implements the RestTemplate interface" 略不严谨。）

**Product Web 其余 CRUD（Listing 2-8）：**

```java
public class ProductRestController{
    @RequestMapping(value = "/productsweb/{productId}",
        method = RequestMethod.GET,
        produces = MediaType.APPLICATION_JSON_VALUE)
    public ResponseEntity<Product> getProduct(@PathVariable(
            "productId") String productId) {
        String uri = PRODUCT_SERVICE_URL + "/" + productId;
        Product product = restTemplate.getForObject(uri,
            Product.class);
        return new ResponseEntity<Product>(product,
            HttpStatus.OK);
    }
    @RequestMapping(value = "/productsweb",
        method = RequestMethod.POST,
        produces = MediaType.APPLICATION_JSON_VALUE)
    public ResponseEntity<Product> addProduct(
            @RequestBody Product product) {
        Product productNew = restTemplate.postForObject(
            PRODUCT_SERVICE_URL,
            product, Product.class);
        return new ResponseEntity<Product>(product,
            HttpStatus.OK);
    }
    @RequestMapping(value = "/productsweb/{productId}",
        method = RequestMethod.DELETE,
        produces = MediaType.APPLICATION_JSON_VALUE)
    public ResponseEntity<Product> deleteProduct(
            @PathVariable("productId")String productId) {
        restTemplate.delete(PRODUCT_SERVICE_URL + "/" +
            productId);
        return new ResponseEntity<Product>(
            HttpStatus.NO_CONTENT);
    }
    @RequestMapping(value = "/productsweb/{productId}",
        method = RequestMethod.PUT,
        produces = MediaType.APPLICATION_JSON_VALUE)
    public ResponseEntity<Product> updateProduct(
            @PathVariable("productId")String productId,
            @RequestBody Product product) {
        String uri = PRODUCT_SERVICE_URL + "/" + productId;
        restTemplate.put(uri, product, Product.class);
        Product updatedProduct = restTemplate.getForObject(
            uri, Product.class);
        return new ResponseEntity<Product>(updatedProduct,
            HttpStatus.OK);
    }
}
```

| 方法 | consumer 侧调用 | RestTemplate API | 返回 |
|---|---|---|---|
| `getProduct` | `uri = URL + "/" + productId` | `getForObject(uri, Product.class)` | 200 + Product |
| `addProduct` | 直接打 `PRODUCT_SERVICE_URL` | `postForObject(URL, product, Product.class)` | **200 + 入参 `product`**（不是服务端返回值 `productNew`） |
| `deleteProduct` | `URL + "/" + productId` | `delete(...)` | **204 NO_CONTENT** |
| `updateProduct` | 先 PUT 再 GET | `put(uri, product, Product.class)` + `getForObject(uri, Product.class)` | 200 + **回查到的** Product |

> [!warning] 两处"多此一举 / 少此一举"的细节
> 1. `addProduct` 明明拿到了服务端返回值 `productNew`，却**返回的是入参 `product`** —— 服务端有没有改写 `productId` 无从体现。
> 2. `updateProduct` 因为 `RestTemplate.put(...)` 无返回值，被迫 **PUT 之后立刻再 GET 一次**读回实体才能返回给前端 —— 这是常用的 workaround，但也意味着**多一跳网络往返**。
> 3. 与第 1 章对照：consumer 侧**没有做 404/409 的判空**（第 1 章的内存版有 `getProduct` 判 null、add 判 CONFLICT），本例把这层处理交给了 provider。

##### 2.1.4 Build and Run the Microservice（p81）

**第一步：先把 MongoDB 拉起来（Listing 2-9，参见 Appendix B，p727）：**

```bash
(base) binildass-MBP:bin binil$ pwd
/Users/binil/Applns/mongodb/mongodb-macos-x86_64-4.2.8/bin
(base) binildass-MBP:bin binil$ mongod --dbpath /usr/local/var/
mongodb --logpath /usr/local/var/log/mongodb/mongo.log
```

**第二步（一次构建全部）：**

```bash
(base) binildass-MBP:ch02-01 binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-03/ch02/ch02-01
binildass-MacBook-Pro:ch02-01 binil$ sh make.sh
[INFO] Scanning for projects...
[INFO] Reactor Build Order:
[INFO]
[INFO] Ecom-Product-Server-Microservice              [jar]
[INFO] Ecom-Product-Web-Microservice                 [jar]
[INFO] Ecom                                          [pom]
...
[INFO] Ecom-Product-Server-Microservice  SUCCESS [  1.834 s]
[INFO] Ecom-Product-Web-Microservice ... SUCCESS [  0.425 s]
[INFO] Ecom ............................ SUCCESS [  0.040 s]
[INFO] BUILD SUCCESS
[INFO] Total time:  2.491 s
[INFO] Finished at: 2023-12-20T08:26:08+05:30
```

**第三步（可选，两个终端分别起）：**

```bash
# 终端 1：Product Server
(base) binildass-MacBook-Pro:01-ProductServer binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-03/ch02/ch02-01/01-ProductServer
binildass-MacBook-Pro:01-ProductServer binil$ sh make.sh
[INFO] Total time:  2.136 s
[INFO] Finished at: 2023-12-20T08:18:18+05:30
binildass-MacBook-Pro:01-ProductServer binil$ sh run.sh
 :: Spring Boot ::                (v3.2.0)
2023-12-20 08:21:18 INFO  Start.log:50 - Starting EcomProd...
2023-12-20 08:21:18 DEBUG Start.log:51 - Run with Boot v3.2.0
2023-12-20 08:21:19 INFO  InitComponent.init:45 - Start
2023-12-20 08:21:19 INFO  InitComponent.init:67 - End
2023-12-20 08:21:20 INFO  Start.log:56 - Started EcomProd...

# 终端 2：Product Web
(base) binildass-MacBook-Pro:02-ProductWeb binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-03/ch02/ch02-01/02-ProductWeb
binildass-MacBook-Pro:02-ProductWeb binil$ sh make.sh
binildass-MacBook-Pro:02-ProductWeb binil$ sh run.sh
2023-12-20 08:23:46 INFO  SpringApp.log:653 - No active ...
2023-12-20 08:23:47 INFO  InitComponent.init:37 - Start
2023-12-20 08:23:47 DEBUG InitComponent.init:39 - Do Nothing
2023-12-20 08:23:47 INFO  InitComponent.init:41 - End
2023-12-20 08:23:47 INFO  StartupInfoLogger.logStarted:56 - Started EcomProduct...
```

> [!tip] 启动顺序约定（全书通用）
> **provider 先起，consumer 后起**。Product Server 的 `InitComponent.init` 会往库里灌初始数据（"Start → End"），Product Web 的 `InitComponent.init` 打的是 "Start → Do Nothing → End"（它不持有数据）。

##### 2.1.5 Testing the Microservices（p84）

**用 mongo shell 确认初始数据（Listing 2-13，参见 Appendix B）：**

```
> show collections
product
> db.product.find()
{ "_id" : ObjectId("619e1a5b21b6e123a375641c"), "name" :
"Kamsung D3", "code" : "KAMSUNG-TRIOS", "title" : "Kamsung
Trios 12 inch , black , 12 px ....", "price" : 12000, "_class"
: "com.acme.ecom.product.model.Product" }
{ "_id" : ObjectId("619e1a5b21b6e123a375641d"), "name" : "Lokia
Pomia", "code" : "LOKIA-POMIA", "title" : "Lokia 12 inch ,
white , 14px ....", "price" : 9000, "_class" : "com.acme.ecom.
product.model.Product" }
>
```

> [!note] 注意 `_class` 字段
> Spring Data MongoDB 会往文档里写一个 `_class` 字段存全限定类名，用于反序列化时确定目标类型。这也是为什么 consumer 侧必须关闭 `FAIL_ON_UNKNOWN_PROPERTIES`——不过本例 consumer 用的是同一份 `Product` 类。

- 浏览器访问：**http://localhost:8080/product.html**
- CRUD 怎么点：照第 1 章 "Your First Java Microservice" 里的 **"Test the Microservices Using UI"** 小节做（p85 原文直接引用）。

#### 2.2 Microservices Using Spring Cloud（p85）

- **Spring Cloud** **构建在 [[Spring Boot]] 之上**，提供分布式微服务生态中的**许多通用模式**，帮你把核心服务集成为一组**松耦合**服务；同时也提供**许多强力工具**来增强 Spring Boot 应用以实现这些模式。
- 本节用**一个**这样的模式配合代码讲清楚收益。

##### 2.2.1 Design the Microservices（p85）

- 对上一个例子做**轻微修改**引入 Spring Cloud。

> [!info] 建议复习原书图表：第 85 页 - 图 2-2 Microservices design with Spring Cloud Feign client
> 核心结论：**用 `FeignClient` port 替换掉 `RestTemplate` port**；左侧 driver port、右侧 Product entity（application core）与 Product Server 上其余 ports/adapters **完全不变** ——这正好演示了"换一个 driven adapter，core 零改动"。

##### 2.2.2 Understanding the Code（p86）

- 源码在 `ch02\ch02-02`。
- Product Server 与上一例**相同**；只有 Product Web 变了：**用 FeignClient 取代 RestTemplate**。

**Step 1：定义服务契约接口（Listing 2-14，`api/ProductService.java`）：**

```java
public interface ProductService {
    @RequestMapping(value = "/products",
        method = RequestMethod.GET,
        produces = MediaType.APPLICATION_JSON_VALUE)
    public ResponseEntity<Resources<Resource<Product>>>
        getAllProducts();
    @RequestMapping(value = "/products/{productId}",
        method = RequestMethod.GET,
        produces = MediaType.APPLICATION_JSON_VALUE)
    public ResponseEntity<Resource<Product>> getProduct(
        @PathVariable("productId") String productId);
    @RequestMapping(value = "/products",
        method = RequestMethod.POST,
        produces = MediaType.APPLICATION_JSON_VALUE)
    public ResponseEntity<Resource<Product>> addProduct(
        @RequestBody Product product);
    @RequestMapping(value = "/products/{productId}",
        method = RequestMethod.DELETE,
        produces = MediaType.APPLICATION_JSON_VALUE)
    public ResponseEntity<Resource<Void>> deleteProduct(
        @PathVariable("productId") String productId);
    @RequestMapping(value = "/products/{productId}",
        method = RequestMethod.PUT,
        produces = MediaType.APPLICATION_JSON_VALUE)
    public ResponseEntity<Resource<Product>> updateProduct(
        @PathVariable("productId") String productId ,
        @RequestBody Product product);
}
```

**Step 2：基于契约声明抽象 FeignClient（Listing 2-15，`client/ProductServiceProxy.java`）：**

```java
@FeignClient(name="the-name", url = "http://localhost:8081")
public interface ProductServiceProxy extends ProductService{
}
```

> [!note] Feign 的价值
> 原文原话：**"the nice thing about using Feign is that you don't have to write any code for calling the service, other than an interface definition"** —— 除了接口定义之外，**你不需要为调用服务写任何代码**。
> 另一个硬约束：**所有 client 都必须指定 `name`**，它是服务名，**可以带可选的协议前缀**。

**Step 3：加依赖（Listing 2-16，`02-ProductWeb/pom.xml`）：**

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>
            spring-cloud-starter-openfeign
        </artifactId>
        <version>4.1.0</version>
    </dependency>
</dependencies>
```

**Step 4（可选）Feign 客户端配置（Listing 2-17）：**

```properties
feign:
    client:
        config:
            default:
                connectTimeout: 5000
                readTimeout: 5000
                loggerLevel: basic
```

> [!warning] 原文不一致标注（两处）
> 1. Listing 2-17 的标题写的是 **"The Ribbon Configuration"**，但内容分明是 **`feign.client.config.default` 的超时与日志级别配置**（`connectTimeout` / `readTimeout` / `loggerLevel`），**与 Ribbon 无关**。标题应为笔误/复制残留。
> 2. 该片段写的是 **YAML 缩进语法**（`feign:` 打头），但 Listing 标注的文件是 **`application.properties`**。`.properties` 文件里不能直接写 YAML —— 应该是写在 `application.yml` 里。照书抄会起不来/不生效。

##### 2.2.3 Build and Run the Microservice（p89）

```bash
# 1) 起 MongoDB
(base) binildass-MBP:bin binil$ pwd
/Users/binil/Applns/mongodb/mongodb-macos-x86_64-4.2.8/bin
(base) binildass-MBP:bin binil$ mongod --dbpath /usr/local/var/
mongodb --logpath /usr/local/var/log/mongodb/mongo.log

# 2) Product Server
(base) binildass-MacBook-Pro:01-ProductServer binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/Code/ch02/ch02-02/01-ProductServer
(base) binildass-MacBook-Pro:01-ProductServer binil$ sh make.sh
2023-12-20 09:28:00 INFO  InitializationComp.init:45 - Start
2023-12-20 09:28:01 INFO  InitializationComp.init:67 - End
2023-12-20 09:28:01 INFO  Start.log:56 - Started EcomProd...

# 3) Product Web
(base) binildass-MacBook-Pro:02-ProductWeb binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/Code/ch02/ch02-02/02-ProductWeb
(base) binildass-MacBook-Pro:02-ProductWeb binil$ sh make.sh
2023-12-20 09:32:00 INFO  InitComponent.init:37 - Start
2023-12-20 09:32:00 DEBUG InitComponent.init:39 - Do Nothing.
2023-12-2009:32:00 INFO Start.log:56 - Started EcomProduct...
```

> [!warning] 日志里的排版笔误（如实标注）
> Listing 2-20 最后一行原文为 `2023-12-2009:32:00 INFO Start.log:56 - Started EcomProduct...`，**日期与时间之间缺了一个空格**（应为 `2023-12-20 09:32:00`）。这是印刷/排版问题，不是真实日志格式。

##### 2.2.4 Testing the Microservices（p91）

- 浏览器访问 **http://localhost:8080/product.html**。
- CRUD 步骤同样照第 1 章 "Test the Microservices Using UI"。

#### 2.3 HATEOAS and HAL（p91）

- **HATEOAS = Hypermedia as the Engine of Application State**，是 REST 应用架构的**一条约束**，作用是**把 client 与 server 解耦**；有了这个解耦，**server 端功能才能独立演进**。

##### 2.3.1 HATEOAS Explained（p92）

**原理（原文要点重构）：**

1. user agent 通过**一个简单的 URL** 发起 HTTP 请求；
2. **一旦 bootstrap 完成，此后所有后续请求都能在每个响应里被"发现"**；
3. 表示所用的 media type 及其所含的 link relation **都是标准化的**；
4. client 通过在表示内部**选择 link**，或按其 media type 所提供的其他方式操作表示，来完成应用状态的迁移；
5. 换言之：**可用资源 + 这些资源上可施加的动作是被"发现"出来的**，后续流转据此处编排。
6. 结论：**RESTful 交互由 hypermedia 驱动，而不是由 out-of-band（带外）信息驱动**。

**示例响应（Listing 2-21）：**

```http
GET /productdata/61a7a51467964f330f6560fa HTTP/1.1
Host: ecom.acme.com
{
    "productId" : "61a7a51467964f330f6560fa",
    "name" : "Lokia Pomia",
    "code" : "LOKIA-POMIA",
    "title" : "Lokia 12 inch , white , 14px ....",
    "price" : 9000.0,
    "_links" : {
        "self" : {
            "href" : "http://localhost:8081/productdata/61"
        },
        "product" : {
            "href" : "http://localhost:8081/productdata/61"
        }
        "buy" : " http://localhost:8081/productdata/61/buy"
    }
}
```

> [!note] "Engine of Application State" 名字的由来
> 响应里带着 **`buy` 链接**。后来**这个 SKU 库存为零时，`buy` 链接就不再出现**——换言之**在当前状态下 Buy 动作不可用**。可用动作随资源状态变化而变化，所以叫"应用状态引擎"。

> [!warning] 原文 JSON 语法错误（照着抄之前务必知道）
> Listing 2-21 的 `_links` 对象里，**`"product" : {...}` 后面缺一个逗号**就直接跟了 `"buy"`。合法 JSON 必须写成 `},  "buy" : ...`。这是原书排版错误。
> 另一处不一致：请求路径用的是完整 ID `61a7a51467964f330f6560fa`，而 `_links` 里的 href 用的是缩短形式 `.../productdata/61`——示例为了排版宽行截断了 ID。

**HATEOAS 的收益**：用 **hypermedia control** 提供**上下文驱动的响应**，通过 link 的**存在与否**指示哪些操作可行或不可行 → **避免在 server 与 client 之间搬运状态相关字段**。

##### 2.3.2 HAL Explained（p93）

- **HAL = Hypertext Application Language**，是一个 Internet standard（**"work in progress"** 阶段）的约定，用于在 **JSON 或 XML** 数据里定义超媒体（如指向外部资源的链接）。
- HAL 围绕 **Resources（资源）与 Links（链接）** 两个概念组织。

| HAL 概念 | 组成 |
|---|---|
| **Resources** | ① 相关 URI 的 Links；② Embedded resources（内嵌资源）；③ State（状态） |
| **Links** | ① target URI（目标 URI）；② relation，即 **rel**（链接名）；③ 若干可选属性（用于处理 **deprecation**、**content negotiation** 等） |

> [!warning] 原文的拼写不一致（如实标注）
> 原文该段写的是 "designed to be mindful of **deprecation** and content negotiation"，但后面 bullet 里写成了 "A few other optional properties to help with **depreciation**"（折旧）。**`depreciation` 应为 `deprecation`**。

#### 2.4 Microservices Using HATEAOS and HAL（p94）

> [!warning] 原文标题拼写错误（TOC 与正文一致地错了）
> 本节标题原文是 **"Microservices Using HATEAOS and HAL"** —— 字母顺序写成了 HATE**AO**S，正确应为 **HATEOAS**。第 7 页 TOC 与此一致，属系统性笔误。本笔记仍按原标题记录并在此标注。

- 本节对上一个例子做改造，**同时演示 HATEOAS 与 HAL**。

##### 2.4.1 Design the Microservices（p94）

- **Product Web** 被增强以**展现 HATEOAS 能力**。
- **Product Server** 被增强以**演示 HAL**。
- 使用 **Spring HATEOAS 项目**来创建**超媒体驱动的 REST web service**；目标就是轻松创建遵循 HATEOAS 原则的 REST 表示，**让 API 能在每个响应里带上"下一步可能做什么"的相关信息，从而引导客户端穿越整个应用**。

##### 2.4.2 Code Organization（p95）

```
ch02/ch02-03
├── 01-ProductServer
│   ├── ...
├── 02-ProductWeb
│   ├── pom.xml
│   └── src/main
│       ├── java/com/acme/ecom/product
│       │   ├── EcomProdWebMicroApp.java
│       │   ├── InitComponent.java
│       │   ├── controller/ProdController.java
│       │   ├── hateoas
│       │   │   └── model/Product.java        ← 新增！
│       │   └── model/Product.java
│       └── resources
└── pom.xml
```

> [!note] 最大变化：多了一个 `hateoas/model/Product.java`
> 即**同一个 Product 实体有两份**：普通 `model.Product`（REST 传输用）与 `hateoas.model.Product`（带 link 的表示模型）。下面会讲为什么要有这两份。

##### 2.4.3 Understanding the Code（p96）

**先看 provider（Product Server）：**

- REST controller 大部**与 Listing 1-3 / 1-4 相同**，只是把内存 DB 换成 **`ProductRepository` 与 `ProductCategoryRepository`** 两个 port 去访问 MongoDB，作者**不重复整份代码**。
- 本例新增：**HAL browser**。

> [!note] HAL browser 是什么
> 由 **开发 HAL 的同一个人**创建，提供一个**浏览器内 GUI 来遍历你的 REST API**。集成只需加一个依赖（Listing 2-23）。

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.data</groupId>
        <artifactId>spring-data-rest-hal-explorer</artifactId>
    </dependency>
</dependencies>
```

**HATEOAS 版 Product 实体（Listing 2-24）：**

```java
public class Product extends RepresentationModel<Product> {
    private String productId;
    private String name;
    private String code;;
    private String title;
    private Double price;
}
```

> [!note] 为什么要继承 `RepresentationModel`
> 为了**继承 `add()` 方法**：一旦你创建了一个 link，就能直接把它 set 到资源表示上，**而不需要往实体里加任何新字段**。这就是 HATEOAS 版实体必须单开一份的原因。
>
> ⚠️ 原文笔误重现：`private String code;;` —— 又是那个**双分号**（与第 1 章 Listing 1-2 一模一样），说明这个生存代码在不同示例目录间被复制过。

**HATEOAS Controller（Listing 2-25）：**

```java
public class ProductRestController{
    private static final Logger LOGGER = LoggerFactory.
getLogger(ProductRestController.class);
    @Value("${acme.PRODUCT_SERVICE_URL}")
    private String PRODUCT_SERVICE_URL;
    @Autowired
    public RestTemplate restTemplate;
    @Autowired
    private ModelMapper modelMapper;
    @RequestMapping(value = "/productsweb/{productId}",
        method = RequestMethod.GET,
        produces = MediaType.APPLICATION_JSON_VALUE)
    public ResponseEntity<com.acme.ecom.product.hateoas.model.
Product>
            getProduct(@PathVariable("productId")
                String productId) {
        String uri = PRODUCT_SERVICE_URL + "/" + productId;
        com.acme.ecom.product.model.Product productRetreived =
            restTemplate.getForObject(uri,
                com.acme.ecom.product.model.Product.class);
        com.acme.ecom.product.hateoas.model.Product
            productHateoas = convertEntityToHateoasEntity(
                productRetreived);
        productHateoas.add(linkTo(methodOn(
                ProductRestController.class).getProduct(
            productHateoas.getProductId())).withSelfRel());
        return new ResponseEntity<
            com.acme.ecom.product.hateoas.model.Product>(
                productHateoas, HttpStatus.OK);
    }
    private com.acme.ecom.product.hateoas.model.Product
        convertEntityToHateoasEntity(
            com.acme.ecom.product.model.Product product){
                return  modelMapper.map(
                    product,
                    com.acme.ecom.product.hateoas.
                        model.Product.class);
    }
}
```

**核心三步链（务必记住）：**

1. `restTemplate.getForObject(uri, Product.class)` → 拿到**普通** `model.Product`；
2. `convertEntityToHateoasEntity(...)` → 用 **ModelMapper** 映射成 `hateoas.model.Product`；
3. `productHateoas.add(linkTo(methodOn(X.class).method(args)).withSelfRel())` → 挂上 **self link**。

> [!note] `WebMvcLinkBuilder` 的两个作用（原文 p99）
> 1. **`methodOn()`** —— 通过在**代理 controller 上做一次"哑调用（dummy invocation）"**来取得方法映射，并把 `productId` 作为 URI 的 path variable 设进去。
> 2. **`WebMvcLinkBuilder` 避免硬编码 URI** —— 直接写字符串拼 link 意味着 controller 改 `@RequestMapping` 时 link 就失效了。
>
> **ModelMapper 的作用**：把 HATEOAS `Product` 实例隐式映射到非 HATEOAS `Product` API 实例。调用 `map` 时**会分析源/目标类型以确定哪些属性隐式匹配**，然后按匹配结果搬数据；即使源/目标对象及属性不同，只要配了 matching strategy，ModelMapper 也会尽力找出"合理的匹配"。
>
> 其余方法作者因篇幅省略，请去代码仓库看。

##### 2.4.4 Build and Run the Microservice（p99）

```bash
# 1) 起 MongoDB
(base) binildass-MBP:bin binil$ pwd
/Users/binil/Applns/mongodb/mongodb-macos-x86_64-4.2.8/bin
(base) binildass-MBP:bin binil$ mongod --dbpath /usr/local/var/
mongodb --logpath /usr/local/var/log/mongodb/mongo.log

# 2) Product Server
(base) binildass-MBP:01-ProductServer binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-03/ch02/ch02-03/01-ProductServer
(base) binildass-MBP:01-ProductServer binil$ sh make.sh
2023-12-20 10:33:45 INFO  InitComponent.init:42 - Start
2023-12-20 10:33:45 INFO  InitComponent.init:62 - End
2023-12-20 10:33:45 INFO  Start.log:56 - Started EcomProd...

# 3) Product Web
(base) binildass-MBP:02-ProductWeb binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-03/ch02/ch02-03/02-ProductWeb
(base) binildass-MBP:02-ProductWeb binil$ sh make.sh
2023-12-20 10:36:29 INFO  InitComponent.init:37 - Start
2023-12-20 10:36:29 DEBUG InitComponent.init:39 - Do Nothing
2023-12-20 10:36:29 INFO  InitComponent.init:41 - End
2023-12-20 10:36:29 INFO  Start.log:56 - Started EcomProd...
```

##### 2.4.5 Testing the Microservice（p101）

- UI 测试：浏览器打开 **http://localhost:8080/product.html**，CRUD 照第 1 章 "Test the Microservices Using UI"。
- **HAL 浏览器**：访问 **http://localhost:8081/**

> [!info] 建议复习原书图表：第 102 页 - 图 2-3 The HAL browser
> 该图是 HAL Explorer 的界面；核心结论是**加了 `spring-data-rest-hal-explorer` 依赖后，Product Server 的根路径会直接提供一个可点击遍历 `/productdata` 的 GUI**，不用 curl 也能把 HAL 的 `_links` 走一遍。

#### 2.5 Summary（p102）

> [!note] 本章小结
> - 第 1 章给了**六边形架构**的例子，本章用**更复杂的微服务例子**继续讨论，给了更多 ports 与 adapters 的实例。
> - 现在你应该能把「**在边缘（edge）暴露服务**所用的那些接口」与「**从边缘调用其他服务**所用的那些接口」都对应到 ports/adapters 上。
> - 六边形架构这套 ports/adapters 的思维方式，**同样适用于思考微服务间如何松耦合地交互**。
> - **Feign client 用极少的应用专属代码就做到了这一点**。
> - 为了把"灵活性与松耦合"这个讨论讲完整，本章最后覆盖了 **HATEOAS**。
> - **下一章进入基于组件的架构（component-based architectures）中更有趣的部分**（**洋葱架构** + [[GraphQL]]）。

---

### Chapter 3 Onion and Hexagonal Architecture in Practice（p104）

> [!abstract] 本章主线
> 第 1 章引入**六边形架构**，第 1、2 章的例子演示了**Spring / Spring Boot 这类轻量级容器如何在运行时按需提供 adapter，从而实现抽象 port**。本章在此基础上引入**洋葱架构**，给出**更精确、更具体的例子**。

> [!tip] 本章自述覆盖的五个概念（p104）
> 1. 用 [[Spring Boot]] + **PostgreSQL** 扩展六边形架构的概念；
> 2. **把 MongoDB 插进来替换 PostgreSQL**，演示 port/adapter 的可插拔；
> 3. 引入**洋葱架构**；
> 4. 引入 [[GraphQL]] 作为演示洋葱架构的技术手段；
> 5. 用示例演示**六边形架构与洋葱架构的互补性**。

> [!warning] 原文笔误标注（开场第一句就有）
> 第 104 页正文开头写的是 "You also saw a few examples in **Chapter 1 and 3**" —— 此时尚未讲到第 3 章，应为 **"Chapter 1 and 2"**。属原文笔误。

#### 3.1 Microservices Using PostgreSQL and RestTemplate（p105）

- 把第 2 章的第一个例子改一改：**provider 改成连 **PostgreSQL** 而不是 MongoDB**。
- consumer / provider 两个微服务仍用 REST 通信；整体设计复用第 2 章的 **图 2-1**。

##### 3.1.1 Design the Microservice（p105）

> [!note] 与第 2 章图 2-1 相比的 5 处差异（原文 bullet 逐条）
> 1. **Product Server 连接 PostgreSQL 数据库**；
> 2. 用 **Liquibase** 初始化 PostgreSQL 数据库；
> 3. **Product entity 不再冗长**——因为用了 **Lombok** 库；
> 4. 用**两套独立实体模型**：**`ProductOR`**（供 Repository 交互用）与 **`Product`**（供 REST 接口用）；
> 5. 用 **MapStruct** 在 `ProductOR` 与 `Product` 之间做实体转换。

##### 3.1.2 Understanding the Code（p106）

> [!warning] 目录名不一致（全章通病）
> 正文 p106 说本例源码在 **`ch03\ch03-01`**，但 Listing 3-1 ~ 3-11 的标题路径几乎都写成 **`ch03\ch03-02\...`**（例如 Listing 3-1、3-2、3-4、3-5、3-6、3-7、3-8、3-9、3-11），只有 Listing 3-10 写的是 `ch03-01`。而 `ch03-02` 实际是下一节（MongoDB + CrudRepository）的目录。属原文路径笔误，下载代码时以**文件名 + ч03-01/ch03-02 的实际内容**为准。

**通往 PostgreSQL 的抽象 port（Listing 3-1）：**

```java
@RepositoryRestResource(collectionResourceRel = "productdata",
    path = "productdata")
public interface ProductRepository extends
        CrudRepository<ProductOR, Long> {
    public List<ProductOR> findByCode(@Param("code")
        String  code);
}
```

> [!note] 为什么这里用 `CrudRepository` 而不是 `MongoRepository`
> 原文明确解释：第 2 章所有例子都用 **`MongoRepository`**（绑死 MongoDB），而这里**刻意选了更通用的 `CrudRepository`**。目的是演示**一个通用 port（以 `CrudRepository` 表达的 driven port）如何被"用合适的适配器适配"到不同种类的数据库上**——本例适配 PostgreSQL，下一例适配 MongoDB。
> 这就是"plug and play"的具体落法。

**`pom.xml` 里的适配器提示（Listing 3-2）：**

```xml
<dependencies>
    <dependency>
        <groupId>org.postgresql</groupId>
        <artifactId>postgresql</artifactId>
        <version>42.2.19</version>
        <scope>runtime</scope>
    </dependency>
</dependencies>
```

> [!warning] 原文措辞标注
> 原文把这段称为 "This port (interface) provides for generic CRUD operations ... **Note that MongoRepository interacts with MongoDB for all the examples in Chapter 2. However, this example opts for a more generic type of **MongoRepository** in the way of CrudRepository**" —— 后半句把 `CrudRepository` 说成"更通用的 MongoRepository"，**措辞有误**，语义上应该是"用更通用的 `CrudRepository` 取代 `MongoRepository`"。

**Product Server 的 REST HTTP Port（Listing 3-3）：**

```java
@RestController
public class ProductRestController {
    @Autowired
    private ProductRepository productRepository;
    @Autowired
    private ProductMapper mapper;
    @ApiOperation(value="View a list of all products",
        response = Product.class,
        responseContainer = "List")
    @RequestMapping(value = "/products",
        method = RequestMethod.GET,
        produces = {MediaType.APPLICATION_JSON_VALUE})
    public ResponseEntity<List<Product>> getAllProducts() {
        Iterable<ProductOR> iterable =
            productRepository.findAll();
        List<Product> list = new ArrayList<Product> ();
        for(ProductOR productOR:iterable){
            list.add(mapper.entityToApi(productOR));
        }
        if(list.size() == 0){
            return new ResponseEntity<List<Product>>(
                HttpStatus.NOT_FOUND);
        }
        return new ResponseEntity<List<Product>>(list,
            HttpStatus.OK);
    }
}
```

> [!note] 与第 2 章版本的两点差异
> 1. `CrudRepository.findAll()` 返回的是 **`Iterable<ProductOR>`**，所以要自己 `for` 循环逐条 `mapper.entityToApi(...)`（第 2 章 `MongoRepository.findAll()` 直接返回 `List<Product>`）。
> 2. 新增了 **Swagger 注解 `@ApiOperation`**（`value` / `response` / `responseContainer = "List"`）——本例开始引入 **Swagger** 文档化。

**实体映射器（Listing 3-4，`ProductMapper.java`）：**

```java
@Mapper(componentModel = "spring")
public interface ProductMapper {
    Product entityToApi(ProductOR entity);
    ProductOR apiToEntity(Product api);
}
```

- 提供**两个 Java Bean 之间自动映射**的函数。
- 用 **MapStruct** **只需写接口**，库会在**编译期**根据 `pom.xml` 中的声明**自动生成具体实现**。

**MapStruct 依赖（Listing 3-5）：**

```xml
<dependencies>
    <dependency>
        <groupId>org.mapstruct</groupId>
        <artifactId>mapstruct</artifactId>
        <version>1.5.5.Final</version>
    </dependency>
</dependencies>
```

> [!note] 生成物位置
> 执行 `mvn clean install` 触发 MapStruct 处理后，实现类会生成在 **`/target/generated-sources/annotations/`** 下。

**Product 实体（对外 REST DTO）（Listing 3-6）：**

```java
@Builder
@Data
@NoArgsConstructor
@AllArgsConstructor
public class Product{
    @ApiModelProperty(position = 1)
    private String productId;
    @ApiModelProperty(position = 2)
    private String name;
    @ApiModelProperty(position = 3)
    private String code;;
    @ApiModelProperty(position = 4)
    private String title;
    @ApiModelProperty(position = 5)
    private Double price;
}
```

**Lombok 注解说明（原文 p111 要点）：**

| 注解 | 作用 |
|---|---|
| `@Builder` | 不用写模板代码就能用 Builder 模式；可作用于**类或方法** |
| `@Data` | 便捷组合注解，等价于 **`@ToString` + `@EqualsAndHashCode` + `@Getter`/`@Setter` + `@RequiredArgsConstructor`**；生成 POJO/bean 的全部样板：所有字段的 getter、所有非 final 字段的 setter、涉及这些字段的 `toString` / `equals` / `hashCode`，以及初始化所有 final 字段的构造器 |
| `@NoArgsConstructor` | 生成无参构造 |
| `@AllArgsConstructor` | 生成全参构造 |
| `@ApiModelProperty(position = n)` | 控制 Swagger 文档里字段的展示顺序 1..5 |

> [!warning] 又是那个双分号
> Listing 3-6 里依然是 `private String code;;`。这是第 3 次出现（第 1 章 Listing 1-2、第 2 章 Listing 2-24、本处 Listing 3-6），基本可以确定是作者模板代码的固定笔误。

**ProductOR 实体（持久化 ORM 实体）（Listing 3-7）：**

```java
import javax.persistence.Id;
@Data
@NoArgsConstructor
@Entity
@Table(name ="product")
public class ProductOR{
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Id
    @Column(name = "productid")
    private Long productId;
    @Column(name = "prodname")
    private String name;
    @Column(name = "code")
    private String code;;
    @Column(name = "title")
    private String title;
    @Column(name = "price")
    private Double price;
}
```

**JPA 要点（原文 p112-p113 系统梳理）：**

| 规则 | 说明 |
|---|---|
| Entity 是什么 | 用 `@Entity` 标注的、表示可持久化数据的 **POJO**；一个 entity 代表数据库中的一张表，一个 entity 实例代表表里的一行 |
| 强制要求 | `@Entity` 必须标在**类级别**；必须保证有 **`no-arg` 构造器**和**主键** |
| 名字默认值 | entity 名**默认为类名**，可用 `@Entity(name="product")` 改 |
| 表名不一致时 | 用 **`@Table`** 指定数据库中真实表名（本例 `@Table(name ="product")`） |
| 主键 | 每个 JPA entity 必须有唯一标识的主键，用 **`@Id`** 定义 |
| ID 生成策略 | 由 `@GeneratedValue` 指定，`strategy` 可取 **AUTO / TABLE / SEQUENCE / IDENTITY** 四种之一（本例用 `IDENTITY`） |
| 列细节 | 用 `@Column` 指定列的细节，其属性包括 **name、length、nullable、unique** 等 |

> [!note] ProductOR 存在的第二个理由（复用性论证）
> 原文 p112-p113 强调：引入 `ProductOR` 是为了演示**在 ports and adapters 架构下，你可以最大程度复用核心实体与核心业务服务**。
> 具体说：本例的 `Product` 实体会在**下一个例子中被原样保留复用**，以此印证"**运行时插拔不同 driven adapter 而 core 不变**"的能力；而 `ProductOR` 负责承担**所有 adapter（数据库）特有的细节**。

**JPA 依赖（Listing 3-8）：**

```xml
<dependencies>
    <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
</dependencies>
```

**Liquibase changeLog（Listing 3-9，`db/changelog/db.changelog-master.xml`）：**

```xml
<databaseChangeLog>
    <changeSet id="1" author="Binildas">
        <sqlFile path="01_init_product.sql"
            relativeToChangelogFile="true"
            splitStatements="true"
            stripComments="true"/>
        <comment>Create table with Product info</comment>
    </changeSet>
</databaseChangeLog>
```

- Liquibase 的**核心组件就是 changeLog 文件**，它是一个 **XML 文件，记录所有需要跑的数据变更**。
- 这里 `<changeSet id="1" author="Binildas">` 只是**调用 `01_init_product.sql`**，该 SQL 里包含"若 product 表不存在则创建"的脚本。

**主应用类（Listing 3-10）：**

```java
@SpringBootApplication
@EnableJpaRepositories("com.acme.ecom.product.repository")
public class EcomProductMicroserviceApplication {
    public static void main(String[] args) {
        SpringApplication.run(
            EcomProductMicroserviceApplication.class, args);
    }
}
```

- 为了**激活 Spring JPA repository 支持**，本例用了 **`@EnableJpaRepositories`** 并**指定包含 DAO 接口的包名**。

**Product Server 配置文件（Listing 3-11，`application.properties`）：**

```properties
spring.application.name = product-server
server.port=8081
spring.datasource.url=jdbc:postgresql://${DB_SERVER}/
${POSTGRES_DB}
spring.datasource.username=${POSTGRES_USER}
spring.datasource.password=${POSTGRES_PASSWORD}
spring.liquibase.change-log=classpath:/db/changelog/
db.changelog-master.xml
spring.jpa.properties.hibernate.jdbc.lob.non_contextual_
creation=true
spring.jpa.show-sql=true
```

| 配置 | 含义 |
|---|---|
| `spring.datasource.url` | `jdbc:postgresql://${DB_SERVER}/${POSTGRES_DB}`，**注意 yml/properties 换行会破坏值**，实际应为一行 `jdbc:postgresql://${DB_SERVER}/${POSTGRES_DB}` |
| `spring.datasource.username/password` | `${POSTGRES_USER}` / `${POSTGRES_PASSWORD}` |
| `spring.liquibase.change-log` | `classpath:/db/changelog/db.changelog-master.xml` |
| `spring.jpa.properties.hibernate.jdbc.lob.non_contextual_creation` | `true` |
| `spring.jpa.show-sql` | `true`（**这就是为什么后面终端里能看到 Hibernate 打印 SQL**） |

> [!warning] 原文 Listings 3-9 与 3-11 的标题都叫 "The Liquibase Change Log"
> Listing 3-11 的内容其实是 **`application.properties`**，标题张冠李戴（与 Listing 3-9 重名）。
> 另注意：**PostgreSQL 的库名/用户名/密码都通过环境变量注入**（`${DB_SERVER}`、`${POSTGRES_DB}`、`${POSTGRES_USER}`、`${POSTGRES_PASSWORD}`）——这在后面第 8/9 章做容器化时会再次成为关键配置点。

> [!note] Product Web 侧
> Product Web 微服务代码**与第 2 章的例子非常相似**，作者不重复，请你回看 **Listing 2-6 ~ 2-8**。

##### 3.1.3 Build and Run the Microservice（p115）

```bash
# 1) 起 PostgreSQL（参见 Appendix C，p741）
binildass-MacBook-Pro:~ binil$ pg_ctl -D /Library/
PostgreSQL/12/data start

# 2) Product Server
binildass-MacBook-Pro:01-ProductServer binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/Code/ch03/
ch03-01/01-ProductServer
binildass-MacBook-Pro:01-ProductServer binil$ sh make.sh
[INFO] Scanning for projects...
[INFO] -< com.acme.ecom.product:Ecom-Product-Server-Micro >-
[INFO] BUILD SUCCESS
[INFO] Total time:  3.026 s
[INFO] Finished at: 2024-01-03T12:36:02+05:30
binildass-MacBook-Pro:01-ProductServer binil$ sh run.sh
 :: Spring Boot ::                (v3.2.0)
2024-01-03 12:37:17 INFO  Start.log:50 - Starting EcomProdM…
2024-01-03 12:37:20 INFO  InitComponent.init:47 - Start...
2024-01-03 12:37:20 DEBUG InitComponent.init:51 - Delete...
Hibernate: select pco1_0.categoryid,pco1_0.description,pco1_0.
imgurl,pco1_0.name,pco1_0.title from productcategory pco1_0
Hibernate: select po1_0.productid,po1_0.category,po1_0.
code,po1_0.prodname,po1_0.price,po1_0.title from product po1_0
2024-01-03 12:37:20 DEBUG InitializationComponent.init:56 -
Creating initial data on start...
Hibernate: insert into productcategory
(description,imgurl,name,title) values (?,?,?,?)
Hibernate: insert into productcategory
(description,imgurl,name,title) values (?,?,?,?)
Hibernate: insert into product (category,code,prodname,price,ti
tle) values (?,?,?,?,?)
Hibernate: insert into product (category,code,prodname,price,ti
tle) values (?,?,?,?,?)
Hibernate: insert into product (category,code,prodname,price,ti
tle) values (?,?,?,?,?)
Hibernate: insert into product (category,code,prodname,price,ti
tle) values (?,?,?,?,?)
2024-01-03 12:37:20 INFO  InitComponent.init:105 - End
2024-01-03 12:37:21 INFO  Start.log:56 - Started EcomProd...
```

> [!note] 从 Hibernate 日志能读出什么
> - 启动流程：`Delete...`（先清库）→ `select` 两张表 → `Creating initial data on start...` → **2 条 `insert into productcategory` + 4 条 `insert into product`**。
> - 列映射确认：`product` 表列为 `(category, code, prodname, price, title)`，`productcategory` 为 `(description, imgurl, name, title)` —— 与 Listing 3-7 的 `@Column(name=...)` 一一对应。

```bash
# 3) Product Web
binildass-MacBook-Pro:02-ProductWeb binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/Code/ch03/
ch03-01/02-ProductWeb
binildass-MacBook-Pro:02-ProductWeb binil$ sh make.sh
binildass-MacBook-Pro:02-ProductWeb binil$ sh run.sh
2024-01-03 12:43:58 INFO  Startup.log:50 - Starting EcomProd
2024-01-03 12:43:59 INFO  InitComponent.init:36 - Start
2024-01-03 12:43:59 DEBUG InitComponent.init:38 - Do Nothing
2024-01-03 12:43:59 INFO  InitComponent.init:40 - End
2024-01-03 12:43:59 INFO  Startup.log:56 - Started EcomProd
```

##### 3.1.4 Testing the Microservice（p118）

**用 psql 确认 Product Server 在启动时灌了初始数据（Listing 3-15，参见 Appendix C）：**

```
postgres=# connect productdb
You are now connected to database "productdb" as user "postgres".
productdb=# select * from product;
 productid |  prodname   |  code   |  title        | price
-----------+-------------+---------+---------------+-----
         1 | Kamsung D3  | KAMSUNG | Kamsung Tr..  | 12000
         2 | Lokia Pomia | LOKIA   | Lokia 1.      |  9009
(2 rows)
productdb=#
```

> [!warning] 数据不一致标注（原文内部矛盾）
> 上面 psql 里只有 **2 行**（productid 1、2），价格分别是 **12000 / 9009**；但同一轮启动的 Hibernate 日志（Listing 3-13）显示**插入了 4 条 `insert into product`**；而且第 2 章 MongoDB 版里 Lokia Pomia 的价格是 **9000**，这里却是 **9009**。三处对不上，如实标注，不代为解释。

- 浏览器访问 **http://localhost:8080/product.html**，CRUD 照第 1 章 "Test the Microservices Using UI"。
- 原文过渡语：跑完本例测试用例后，就进入**下一个例子，它要演示六边形架构众多巨大灵活性之一——plug and play（即插即用）**。

#### 3.2 Microservices Using MongoDB and CrudRepository（p119）

- 把第 2 章第一个例子改造一下：**连 MongoDB，但用 `CrudRepository` 而不是 `MongoRepository`**。
- consumer / provider 两个微服务用 REST 通信；provider 与 MongoDB 交互；整体设计参见第 2 章**图 2-1**。

##### 3.2.1 Hexagonal Architecture Revisited（p120）

> [!note] 本节两个核心论点
> 1. 复用第 2 章图 2-1 的六边形视图，**唯一改动是把 `MongoRepository` 换成 `CrudRepository`**；目的是演示**通用 port（此处的 `CrudRepository` driven port）如何通过"合适的适配器"去连接不同种类的数据库**——本例连 MongoDB。
> 2. **`ProductOR` 是上一例引入的**：在 ports and adapters 架构下，你可以**最大程度复用核心实体与业务服务**。也就是说，本例会**保留并复用上一例的 `Product` 实体**，从而印证**运行时插拔不同 driven adapter** 的能力。

##### 3.2.2 Understanding the Code（p120）

- 源码目录：**`ch03\ch03-02`**（本节的这个目录名是对的）。

**通往 MongoDB 的抽象 port（Listing 3-16）：**

```java
@RepositoryRestResource(collectionResourceRel = "productdata",
path = "productdata")
public interface ProductRepository extends
        CrudRepository<ProductOR, String> {
    public List<ProductOR> findByCode(@Param("code")
        String  code);
    public List<ProductOR> findByCategory(@Param("category")
        String  category);
}
```

> [!warning] Listing 3-16 标题路径缺失右括号
> 原文标题写作 `...ProductRepository.java`（结尾没有闭合的 `)`），属排版遗漏。

> [!note] 与 3.1 的对比（这张表是本节精华）
> | | 3.1 PostgreSQL | 3.2 MongoDB |
> |---|---|---|
> | Port 接口 | `extends CrudRepository<ProductOR, **Long**>` | `extends CrudRepository<ProductOR, **String**>` |
> | 自定义方法 | `findByCode` | `findByCode` + **`findByCategory`**（新增） |
> | pom 依赖 | `spring-boot-starter-data-jpa` + `org.postgresql:postgresql` | `spring-boot-starter-data-mongodb` + `javax.persistence:javax.persistence-api` |
>
> **同一个 `CrudRepository` port，只改 `pom.xml` 就换了底层数据库** —— 这就是六边形架构的 plug and play。

**Product Server 的 `pom.xml`（Listing 3-17）：**

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-mongodb
</artifactId>
    </dependency>
    <dependency>
        <groupId>javax.persistence</groupId>
        <artifactId>javax.persistence-api</artifactId>
        <version>2.2</version>
    </dependency>
</dependencies>
```

> [!note] 为什么只留 `javax.persistence-api` 而没有 JPA 实现
> 原文："I also changed the persistence dependency to its **API alone**." —— 这里**只需要 `@Entity` / `@Column` 这些注解来标注 `ProductOR`**，不需要 Hibernate 之类的 JPA 实现，所以只保留 `javax.persistence-api:2.2`，**不带 starter-data-jpa**。

**ProductOR 实体的改动（Listing 3-18）：**

```java
import org.springframework.data.annotation.Id;
//import javax.persistence.Id;
    @Data
    @NoArgsConstructor
    @Entity
    @Table(name ="product")
    public class ProductOR{
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Id
    @Column(name = "productid")
    //private Long productId;
    private String productId;
    @Column(name = "prodname")
    private String name;
    @Column(name = "code")
    private String code;;
    @Column(name = "title")
    private String title;
    @Column(name = "price")
    private Double price;
    @Column(name = "category")
    private String category;
}
```

> [!note] 两处改动的真实原因（原文逐条解释）
> 1. **`Long productId` → `String productId`**：如果你让 MongoDB **为 Long 类型自动生成 ID，它会报错（complain）**，所以改成 String。
> 2. **`javax.persistence.Id` → `org.springframework.data.annotation.Id`**：换 import 是为了**让 ID 值能通过 API 方法暴露出来**。
>
> 结论：**`ProductOR` 把跨数据库的阻抗失配（impedance mismatch）屏蔽在 `Product` 实体之外**，因此 `Product` 得以复用。
>
> ⚠️ 注意 Listing 3-18 里既有被注释掉的旧代码（讲解用）又有新代码，是**教学用 diff 风格**，不是可直接编译的干净代码。

- REST controller 其余部分与 Listing 1-4 相似，不重复。
- `Product` 实体（**作为 API entity 保留**）与 Listing 3-6 相同。
- Product Server 其余类同上一例；**Product Web 微服务的代码相比上一例完全没变**，故不重复。

##### 3.2.3 Build and Run the Microservice（p123）

```bash
# 1) 起 MongoDB
(base) binildass-MBP:bin binil$ pwd
/Users/binil/Applns/mongodb/mongodb-macos-x86_64-4.2.8/bin
(base) binildass-MBP:bin binil$ mongod --dbpath /usr/local/var/
mongodb --logpath /usr/local/var/log/mongodb/mongo.log

# 2) Product Server
binildass-MacBook-Pro:01-ProductServer binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/Code/ch03/
ch03-02/01-ProductServer
binildass-MacBook-Pro:01-ProductServer binil$ sh make.sh
binildass-MacBook-Pro:01-ProductServer binil$ sh run.sh
2024-01-03 13:13:59 INFO  Startup.log:50 - Starting EcomProd
2024-01-03 13:14:01 INFO  InitComponent.init:47 - Start...
2024-01-03 13:14:01 DEBUG InitComponent.init:51 - Delete ...
2024-01-03 13:14:01 DEBUG InitComponent.init:56 - Create init
2024-01-03 13:14:01 INFO  InitComponent.init:105 - End
2024-01-03 13:14:01 INFO  Startup.log:56 - Started EcomProd

# 3) Product Web
binildass-MacBook-Pro:02-ProductWeb binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/Code/ch03/
ch03-02/02-ProductWeb
binildass-MacBook-Pro:02-ProductWeb binil$ sh make.sh
binildass-MacBook-Pro:01-ProductServer binil$ sh run.sh
2024-01-03 13:17:09 INFO  Startup.log:50 - Starting EcomProd
2024-01-03 13:17:10 INFO  InitComponent.init:37 - Start
2024-01-03 13:17:10 DEBUG InitComponent.init:39 - Do Nothing
2024-01-03 13:17:10 INFO  InitComponent.init:41 - End
2024-01-03 13:17:10 INFO  Startup.log:56 - Started EcomProd…
```

> [!warning] Listing 3-21 的提示符错误（如实标注）
> 第 3 步（Product Web）里，`pwd` 显示的是 `02-ProductWeb` 目录，但紧接着的 `sh run.sh` 那一行命令提示符却是 **`binildass-MacBook-Pro:01-ProductServer binil$`** —— 应为 `02-ProductWeb`。原文复制粘贴导致的提示符串错。

##### 3.2.4 Testing the Microservices（p125）

**mongo shell 检查（Listing 3-22）：**

```
> db.productOR.find()
{ "_id" : ObjectId("61a5e3bc80e0e72c72097305"), "name"
: "Kamsung Mobile", "code" : "KAMSUNG-TRIOS", "title" :
"Tablet Trios 12 inch , black , 12 px ....", "price" : 12000,
"category" : "Mobile", "_class" : "com.acme.ecom.product.model.
ProductOR" }
{ "_id" : ObjectId("61a5e3bc80e0e72c72097306"), "name" : "Lokia
Mobile", "code" : "LOKIA-POMIA", "title" : "Lokia 12 inch ,
white , 14px ....", "price" : 9000, "category" : "Mobile", "_
class" : "com.acme.ecom.product.model.ProductOR" }
{ "_id" : ObjectId("61a5e3bc80e0e72c72097307"), "name" :
"Mapple Mobile", "code" : "MAPPLE-EPHONE", "title" : "Mapple
7 inch, purple, 14px ....", "price" : 8000, "category" :
"Mobile", "_class" : "com.acme.ecom.product.model.ProductOR" }
{ "_id" : ObjectId("61a5e3bc80e0e72c72097308"), "name" :
"Mapple Tablet", "code" : "MAPPLE-PAD", "title" : "Mapple
11 inch , grey, 140px ....", "price" : 19000, "category" :
"Tablet", "_class" : "com.acme.ecom.product.model.ProductOR" }
>
```

> [!note] 观察点
> - 集合名是 **`productOR`**（不是 `product`）——第 2 章 ch02-01 时集合叫 `product`，这里因为 entity 类名是 `ProductOR` 所以集合变成 `productOR`。
> - 每条文档都多了 **`category`** 字段，值有 `"Mobile"` / `"Tablet"` —— 对应 Listing 3-18 新增的 `@Column(name = "category")`，也是 GraphQL 例子做依赖查询的基础数据。
> - `_class` 同样记录了全限定类名。

- 浏览器访问 **http://localhost:8080/product.html** 做 UI 测试。
- 原文过渡：是时候**巩固前面的学习并引入下一个概念——洋葱架构**。

#### 3.3 The Onion Architecture（p127）

- 分层原则让软件架构师能**分离关注点（separate concerns）**。几十年来架构师一直在成功构建分层软件架构；**随着微服务架构被广泛采纳，这些分层原则重新获得 traction（牵引力/关注度）**。本节看"分层"跟洋葱有什么关系。

##### 3.3.1 Onion Architecture Design（p127）

> [!info] 建议复习原书图表：第 128 页 - 图 3-1 Onion architecture
> 核心结论（原文仅两条 bullet，务必背下来）：
> - **Outer layers depend on inner layers**（外层依赖内层）
> - **Outer layers are transparent to inner layers**（外层对内层是透明的）

> [!note] Business Services 层为什么会出现（p129）
> 经常会遇到**涉及多个实体的逻辑，且这种领域逻辑不属于某一个具体实体**；这种逻辑也希望被复用，于是需要再加一层，叫做 **Business Services 层**。
> 这些 Business services（**又称 domain services**）的职责是：**接收一组实体并对其施加某种业务逻辑**。此类 domain service **还可以聚合更多的 domain service 与 business entity**（参见第 1 章**图 1-14**）。

##### 3.3.2 Onion vs. Hexagonal Architecture（p129）

> [!note] 两者的互补关系（原文核心段落）
> - 这些 **ports 与 adapters 通过一个叫做 application services（应用服务）的东西连接到内层**。
> - application services 是**处理协议与格式转换、优化的技术性服务**。举例：
>   - **一个 REST controller 就是一个 application service** —— 它通过 HTTP 传输把实体以 JSON 暴露出去；
>   - **针对特定类型数据库的持久化抽象（repository 接口）也是 application service 的一种** —— 正如本章前两个例子所示。
> - 因此，**洋葱的第二层就是"内部的、可复用的那些层"**。
> - 理论够了，回到本章前两个例子就能印证：**领域实体（`Product`）是如何跨 PostgreSQL 与 MongoDB 两种不同持久化抽象被复用的**，而这两者都是 driven interface。
> - 接下来进一步扩展同一例子：**演示如何定义 port 以允许多种 driver abstraction**。你已经看到 REST 接口提供了良好的 driver port 抽象；现在**再插一个基于 GraphQL 技术的 port，放在同一个洋葱的最外圈**，这样洋葱的内圈就能被复用。

#### 3.4 GraphQL（p130）

- [[GraphQL]] 是**用于 API 的开源数据查询与操作语言**，同时也是一个**用现有数据来满⾜查询的 runtime**。
- 发展史：**Facebook 于 2012 年内部开发**；后来该项目从 Facebook 转移到**新成立的 GraphQL Foundation**，由非营利组织 **Linux Foundation** 托管。

##### 3.4.1 GraphQL Explained（p130）

> [!note] GraphQL 的能力清单（原文要点重构）
> 1. 让客户端**精确请求它需要的、一点不多**，因此**更容易随时间演进 API**；
> 2. 客户端**定义所需数据的结构**，服务端**按同一结构返回**，从而避免返回过量数据；
> 3. 这在**低端设备（如手机、IoT）上非常可取**；
> 4. 允许客户端**在单个请求里导航到子资源**，即**一个请求里发起多个查询**；
> 5. 用 **named queries（具名查询）与 mutations（变更）** 取代"标准的强制动作集合"，从而把控制权放对位置：**由 API 开发者规定什么是可能的，由 API 消费者决定什么是想要的**。

**示例 Query（Listing 3-23）：**

```graphql
query {
    products(count: 10, offset: 0) {
        productId
        code
        productCategory {
            id
            name
            title
        }
    }
}
```

**这个查询想做的事（原文三条 bullet）：**
1. 请求**最近添加的 10 个商品**；
2. 对每个商品请求 **`productId` 与 `code`**；
3. 对每个商品再请求它的 **`productCategory`**，返回相应品类的 **id、name、title**。

> [!warning] 与 REST 的代价对比（原文 p131 原文提到的 "11 requests" 需谨慎理解）
> 原文说："In a traditional REST API, this either requires **11 requests**—one for the initial products query and **ten** for their corresponding productCategory—or it needs to include the productCategory details along with the post details, making the payload large."
> **N+1 请求的算术是 1 + 10 = 11**（一次列表 + 逐条查品类），另一种方案是把品类详情塞进商品里导致负载变大。
> ⚠️ 但注意这条 bullet 里原文把 "product details" 写成了 **"post details"**（"along with the post details"）——与 Product 的业务语境不符，属笔误。

#### 3.5 Onion Architecture Microservice Example（p131）

- 对上一例做 tweak。同样的 consumer / provider 两个微服务，用 REST 通信；provider 与 MongoDB 交互。**consumer 微服务额外暴露一个基于 GraphQL 的 port**。

##### 3.5.1 Onion Design for the Microservice（p132）

> [!info] 建议复习原书图表：第 132 页 - 图 3-2 Onion architecture for the Consumer and Provider microservices
> 核心结论：**GraphQL port 与 REST port 并列挂在洋葱最外圈**，两者都往下调用同一个 Business Services 层 / Domain Model；因此**换外圈的 driver port 不需要动内圈任何代码** —— 这就是"六边形（多个 port）+ 洋葱（分层依赖方向）"的互补点。

##### 3.5.2 Code Organization（p133）

```
./ch03-03/
├── 01-ProductServer
│   ├── ...
│   .
├── 02-ProductWeb
│   ├── pom.xml
│   └── src
│       └── main
│           ├── java/com/acme/ecom/product
│           │   ├── EcomProductApp.java
│           │   ├── InitComponent.java
│           │   ├── config
│           │   │   └── SwaggerConfig.java
│           │   ├── controller
│           │   │   ├─ GraphQLController.java
│           │   │   ├─ RestController.java
│           │   │   └── RestControlConf.java
│           │   ├── graphql                     ← 新增
│           │   │   ├── GraphqlConfig.java
│           │   │   ├── ProdCategoryDao.java
│           │   │   └── ProductDao.java
│           │   ├── model
│           │   │   ├── Product.java
│           │   │   └── ProductCategory.java
│           │   └── service                     ← 新增
│           │       └── ProdBusService.java
│           └── resources
│               ├── application.yml
│               ├── graphql
│               │   └── schema.graphqls          ← 新增
│               ├── log4j2-spring.xml
│               └── static
│                   ├── ...
│                   .
└── pom.xml
```

**作者明确点出的新增路径：**

```
ch03\ch03-03\02-ProductWeb\src\main\java\com\acme\ecom\product\graphql
ch03\ch03-03\02-ProductWeb\src\main\java\com\acme\ecom\product\service
ch03\ch03-03\02-ProductWeb\src\main\resources\graphql\schema.graphqls
```

> [!note] 注意资源文件变了
> 本例用 **`application.yml`**（YAML），而不是前几例的 `application.properties`。

##### 3.5.3 Understanding the Code（p134）

**先看 provider（Product Server）的两个新方法（Listing 3-25）：**

```java
@RestController
public class ProductRestController {
    @Autowired
    private ProductRepository productRepository;
    @Autowired
    private ProductCategoryRepository
        productCategoryRepository;
    @RequestMapping(value =
        "/productsbycat/{productcategoryname}",
        method = RequestMethod.GET,
        produces = {MediaType.APPLICATION_JSON_VALUE})
    public ResponseEntity<List<Product>>
            getProductsByCategory(
        @PathVariable("productcategoryname") String
            productCategoryName) {
        List<ProductOR> productORs =
            productRepository.findByCategory(
                productCategoryName);
        if(productORs.isEmpty()){
            return new ResponseEntity<
                List<Product>>(HttpStatus.NOT_FOUND);
        }
        List<Product> list = new ArrayList<Product> ();
        for(ProductOR productOR:productORs){
            list.add(productMapper.entityToApi(productOR));
        }
        return new ResponseEntity<
            List<Product>>(list, HttpStatus.OK);
    }
    @RequestMapping(value =
        "/category/{category}", method = RequestMethod.GET,
        produces = MediaType.APPLICATION_JSON_VALUE)
    public ResponseEntity<ProductCategory> getCategory(
        @PathVariable("category") String category) {
        List<ProductCategoryOR> productCategoryORs =
            productCategoryRepository.findByName(category);
        if(productCategoryORs.isEmpty()){
            return new ResponseEntity<ProductCategory>(
                HttpStatus.NOT_FOUND);
        }
        ProductCategoryOR firstProductCategoryOR =
            productCategoryORs.iterator().next();
        return new ResponseEntity<ProductCategory>(
            productCategoryMapper.entityToApi(
                firstProductCategoryOR), HttpStatus.OK);
    }
}
```

| 新增端点 | 路径变量 | 用到的 Repository | 空结果 → |
|---|---|---|---|
| `getProductsByCategory` | `{productcategoryname}` | `productRepository.findByCategory(...)` | **404** |
| `getCategory` | `{category}` | `productCategoryRepository.findByName(...)` | **404** |

> [!note] `getCategory` 的取值细节
> `findByName` 返回的是 **List**，即使只想要一个，也要 `productCategoryORs.iterator().next()` 取第一条。是为 GraphQL 的 `productCategory(...)` 解析做准备的。

**再看 consumer（Product Web）的 REST HTTP Port（Listing 3-26）：**

```java
@CrossOrigin
@RestController
public class ProductRestController{
    @Autowired
    private ProductBusinessService productBusinessService;
    @RequestMapping(value = "/productsweb",
        method = RequestMethod.GET,
        produces = {MediaType.APPLICATION_JSON_VALUE})
    public ResponseEntity<List<Product>> getAllProducts() {
        List<Product> productList =
            productBusinessService.getAllProducts();
        return new ResponseEntity<
            List<Product>>(productList, HttpStatus.OK);
    }
}
```

> [!note] 洋葱分层的代码体现（原文 p137 强调）
> - Product Web 微服务的**显著之处**是：**所有调用都委派给 `ProductBusinessService`**。
> - **`ProductRestController` 是 application service class（应用层服务类）**，而 **`ProductBusinessService` 是 business service class（业务服务类）**。
> - 另外新加了 **`@CrossOrigin`** —— 允许跨源请求（GraphiQL / 前端在不同端口时必需）。

**Business Service（Listing 3-27）：**

```java
@Service
public class ProductBusinessService{
    @Value("${acme.PRODUCT_SERVICE_BY_CAT_URL}")
    private String PRODUCT_SERVICE_BY_CAT_URL;
    @Value("${acme.PRODUCT_CATEGORY_URL}")
    private String PRODUCT_CATEGORY_URL;
    @Autowired
    private RestTemplate restTemplate;
    public List<Product> getProductsForCategory(String name) {
        ParameterizedTypeReference<List<Product>>
            responseTypeRef = new ParameterizedTypeReference<
                List<Product>>() {};
        ResponseEntity<List<Product>> entity =
            restTemplate.exchange(
                PRODUCT_SERVICE_BY_CAT_URL + "/" + name,
                HttpMethod.GET, (HttpEntity<Product>) null,
                responseTypeRef);
        List<Product> productList = entity.getBody();
        return productList;
    }
    public ProductCategory getProductCategory(
            String productCategoryName) {
        String uri = PRODUCT_CATEGORY_URL + "/" +
            productCategoryName;
        ProductCategory productCategory =
            restTemplate.getForObject(uri,
                ProductCategory.class);
        return productCategory;
    }
}
```

> [!note] `@Service` 的含义
> `@Service` 标注的是**服务层的类**，它是 **`@Component` 的特例**。用它标记 bean 是为了**表明这些 bean 持有业务逻辑**。
> 该类里的典型实现模式：把调用导向 Product Server 微服务的对应方法（用 `RestTemplate.exchange` + `ParameterizedTypeReference` 与 `getForObject`）。

**GraphQL Schema（Listing 3-28，`src/main/resources/graphql/schema.graphqls`）：**

```graphql
type Product {
    productId: ID!
    name: String!
    code: String!
    title: String!
    price: Float!
    productCategory: ProductCategory!
}
type ProductCategory {
    id: ID!
    name: String!
    title: String!
    description: String!
    imgUrl: String!
    products: [Product]!
}
# The Root Query for the application
type Query {
    products(count: Int, offset: Int): [Product]!
}
# The Root Mutation for the application
type Mutation {
    writeProduct(name: String!, code: String!, title: String!,
price: Float!, category: String!) : Product!
}
```

> [!note] Schema 规则（原文 p139-p140）
> - Schema 由 **type definitions** 构成；每个 type 有**一个或多个 field**，每个 field 接受**零个或多个 argument** 并返回特定类型。
> - 名字后面的 **`!`** 表示 **non-nullable（非空）类型**。
> - 必须有**恰好一个 root query**，以及**至多一个 root mutation**。
> - **root query 需要在 Spring context 里定义特殊的 bean** 来处理该 root query 的各个 field。
> - **放置位置很重要**：这些 `.graphqls` 或 `.gqls` schema 文件必须放在 **`src/main/resources/graphql/**`** 下，Spring Boot 才能自动拾取。

**Root Query Resolver（Listing 3-29，`ProductGraphQLController.java`）：**

```java
@Controller
public class ProductGraphQLController {
    private ProductDao productDao;
    private ProductCategoryDao productCategoryDao;
    public ProductGraphQLController(ProductDao productDao,
            ProductCategoryDao productCategoryDao) {
        this.productDao = productDao;
        this.productCategoryDao = productCategoryDao;
    }
    @QueryMapping
    public List<Product> products(@Argument int count,
            @Argument int offset) {
        return productDao.getProducts(count, offset);
    }
}
```

- 定义方法 `products` 来处理针对 schema 中 Products field 的**任何 GraphQL 查询**。
- **方法参数必须用 `@Argument` 标注**，且与 schema 里的参数对应。
- 方法**必须返回与 GraphQL schema 中对应类型匹配的返回类型**；`Int`、`String`、`List` 等简单类型会与等价 Java 类型**自动映射**。

**复杂类型的 DataFetcher（Listing 3-30）：**

```java
@Controller
public class ProductGraphQLController {
    @SchemaMapping
    public ProductCategory productCategory(Product product) {
        return productCategoryDao.getProductCategory(
            product.getCategory());
    }
    @SchemaMapping
    public List<Product> products(
            ProductCategory productCategory) {
        return productDao.getProductsForCategory(
            productCategory.getName());
    }
}
```

> [!note] `@SchemaMapping` 与懒加载（原文 p141-p143）
> - GraphQL server 里的**任何复杂类型都由一个对应的 Java bean 表示**；**同一个 Java class 永远代表同一个 GraphQL type**。
> - Java bean 上**没有映射到 GraphQL schema 的 field 或 method 会被静默忽略**，不会出错。
> - 本例中 `Product` 与 `ProductCategory` 都**不是轻易能加载的（non-trivial to load）**，所以用 **`@SchemaMapping`** 把 handler 方法映射到 schema 中**同名的 field** 上，并作为该 field 的 **DataFetcher**。
>
> **最重要的性能语义**：
> > **如果客户端没有显式请求某个 field，GraphQL Server 就不会去做取它的工作。**
> 具体到本例：**客户端取 product 但没要 `ProductCategory` field 时，`productCategory()` 方法根本不会执行，`productCategoryDao` 的调用也不会发生。**

**Data Fetcher 实现（Listing 3-31，`ProductDao.java`）：**

```java
public class ProductDao {
    @Autowired
    private ProductBusinessService productBusinessService;
    public List<Product> getProducts(int count, int offset) {
        List<Product> productList =
            productBusinessService.getAllProducts();
        return productList.stream().skip(offset).
            limit(count).collect(Collectors.toList());
    }
}
```

> [!note] 分页是在内存里做的
> `getProducts(count, offset)` **先把全部商品取回来**，再用 `stream().skip(offset).limit(count)` 截断。这是在 **consumer 侧**（Product Web）做的，并没有下沉到 Product Server / 数据库。小规模 demo 无所谓，生产环境必须下推分页。

**Maven 依赖（Listing 3-32）：**

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-graphql</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
</dependencies>
```

> [!note] 为什么两个依赖都要
> 原文：**"GraphQL is transport-agnostic"**（GraphQL 与传输层无关）。因此**必须额外包含 web starter**，才会**通过 Spring MVC 把 GraphQL API 暴露在默认的 `/graphql` 端点上**。

> [!info] 建议复习原书图表：第 145 页 - 图 3-3 GraphiQL query browser
> 核心结论：**开箱即用的 GraphiQL 页面让你可以直接在浏览器里写/测 GraphQL 查询**，免除手写 curl。

**Product Web 配置（Listing 3-33，`application.yml`）：**

```yaml
spring:
    application:
        name: product-web
    graphql:
        graphiql:
            enabled: true
server:
    port: 8080
acme:
    PRODUCT_SERVICE_URL: http://localhost:8081/products
    PRODUCT_CATEGORY_URL: http://localhost:8081/category
    PRODUCT_SERVICE_BY_CAT_URL: http://localhost:8081/
productsbycat
```

> [!note] 三个自定义 URL 与前面代码的对应
> | 配置项 | 值 | 被谁用 |
> |---|---|---|
> | `acme.PRODUCT_SERVICE_URL` | `http://localhost:8081/products` | Product Web 的 REST CRUD（沿用第 2 章） |
> | `acme.PRODUCT_CATEGORY_URL` | `http://localhost:8081/category` | `ProductBusinessService.getProductCategory` |
> | `acme.PRODUCT_SERVICE_BY_CAT_URL` | `http://localhost:8081/productsbycat` | `ProductBusinessService.getProductsForCategory` |
>
> ⚠️ `PRODUCT_SERVICE_BY_CAT_URL` 的值在 yml 里因排版折行成了 `http://localhost:8081/` + `productsbycat`，实际应为**连续一行** `http://localhost:8081/productsbycat`。

> [!warning] GraphiQL 默认是关的
> Spring GraphQL 自带的 GraphQL 页面暴露在 **`/graphiql`** 端点，**默认是 disabled**；必须显式设置 **`spring.graphql.graphiql.enabled=true`** 才打开。

##### 3.5.4 Build and Run the Microservice（p146）

```bash
# 1) 起 MongoDB
(base) binildass-MBP:bin binil$ pwd
/Users/binil/Applns/mongodb/mongodb-macos-x86_64-4.2.8/bin
(base) binildass-MBP:bin binil$ mongod --dbpath /usr/local/var/
mongodb --logpath /usr/local/var/log/mongodb/mongo.log

# 2) Product Server
(base) binildass-MacBook-Pro:01-ProductServer binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/Code/ch03/
ch03-03/01-ProductServer
(base) binildass-MacBook-Pro:01-ProductServer binil$ sh make.sh
(base) binildass-MacBook-Pro:01-ProductServer binil$ sh run.sh
2024-01-21 20:44:22 INFO  Startup.log:50 - Starting EcomProd
2024-01-21 20:44:23 INFO  InitComponent.init:47 - Start...
2024-01-21 20:44:23 DEBUG InitComponent.init:51 – Delete…
2024-01-21 20:44:23 DEBUG InitComponent.init:56 – Create…
2024-01-21 20:44:23 INFO  InitComponent.init:105 - End
2024-01-21 20:44:24 INFO  Startup.log:56 - Started EcomProd

# 3) Product Web
(base) binildass-MacBook-Pro:02-ProductWeb binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/Code/ch03/
ch03-03/02-ProductWeb
(base) binildass-MacBook-Pro:02-ProductWeb binil$ sh make.sh
(base) binildass-MacBook-Pro:02-ProductWeb binil$ sh run.sh
2024-01-21 20:46:04 INFO  Startup.log:50 - Starting EcomProd
2024-01-21 20:46:05 INFO  InitComponent.init:37 - Start
2024-01-21 20:46:05 DEBUG InitComponent.init:39 - Do Nothing
2024-01-21 20:46:05 INFO  InitComponent.init:41 - End
2024-01-21 20:46:06 INFO  Startup.log:56 - Started EcomProd….
```

##### 3.5.5 Testing the Microservice（p148）

**Step 1：mongo shell 确认初始数据（Listing 3-37）——两个集合：**

```
> db.productOR.find()
{ "_id" : ObjectId("61a71908b1690955cc51afff"), "name"
: "Kamsung Mobile", "code" : "KAMSUNG-TRIOS", "title" :
"Tablet Trios 12 inch , black , 12 px ....", "price" : 12000,
"category" : "Mobile", "_class" : "com.acme.ecom.product.model.
ProductOR" }
{ "_id" : ObjectId("61a71908b1690955cc51b000"), "name" : "Lokia
Mobile", "code" : "LOKIA-POMIA", "title" : "Lokia 12 inch ,
white , 14px ....", "price" : 9000, "category" : "Mobile", "_
class" : "com.acme.ecom.product.model.ProductOR" }
{ "_id" : ObjectId("61a71908b1690955cc51b001"), "name" :
"Mapple Mobile", "code" : "MAPPLE-EPHONE", "title" : "Mapple
7 inch, purple, 14px ....", "price" : 8000, "category" :
"Mobile", "_class" : "com.acme.ecom.product.model.ProductOR" }
{ "_id" : ObjectId("61a71908b1690955cc51b002"), "name" :
"Mapple Tablet", "code" : "MAPPLE-PAD", "title" : "Mapple
11 inch , grey, 140px ....", "price" : 19000, "category" :
"Tablet", "_class" : "com.acme.ecom.product.model.ProductOR" }
> db.productCategoryOR.find()
{ "_id" : ObjectId("61a71908b1690955cc51affd"), "name" :
"Mobile", "title" : "Mobiles and Tablet", "description" :
"Mobile phones", "imgUrl" : "mobile.jpg", "_class" : "com.acme.
ecom.product.model.ProductCategoryOR" }
{ "_id" : ObjectId("61a71908b1690955cc51affe"), "name" :
"Tablet", "title" : "Tablet like pads", "description" : "Tablet
pads", "imgUrl" : "tablet.jpg", "_class" : "com.acme.ecom.
product.model.ProductCategoryOR" }
>
```

**Step 2：浏览器访问 http://localhost:8080/product.html，同时盯住 Product Web 终端（Listing 3-38）：**

```
2024-01-21 20:47:47 INFO  ProductRestController.
getAllProducts:70 - Start
2024-01-21 20:47:47 INFO  ProductBusinessService.
getAllProducts:64 - Start. I am instance: com.acme.ecom.
product.service.ProductBusinessService@528729a9
2024-01-21 20:47:47 INFO  ProductBusinessService.
getAllProducts:69 - Ending...
2024-01-21 20:47:47 INFO  ProductRestController.
getAllProducts:74 - Ending...
```

> [!note] 记住这个实例哈希：`ProductBusinessService@528729a9` —— 下一步要用它证明"两种 port 复用同一个内层 bean"。

**Step 3：用 cURL 打 GraphQL port（Listing 3-39）：**

```bash
curl --request POST 'localhost:8080/graphql' --header
'Content-Type: application/json' --data-raw '{"query":"query
{products(count: 2, offset: 0) {productId name code}}"}'
```

**Step 4：再看 Product Web 终端（Listing 3-40）：**

```
2024-01-21 20:51:05 INFO  ProductGraphQLController.
products:54 - Start
2024-01-21 20:51:05 INFO  ProductDao.getProducts:54 - Start
2024-01-21 20:51:05 INFO  ProductBusinessService.
getAllProducts:64 - Start. I am instance: com.acme.ecom.
product.service.ProductBusinessService@528729a9
2024-01-21 20:51:05 INFO  ProductBusinessService.
getAllProducts:69 - Ending...
2024-01-21 20:51:05 INFO  ProductDao.getProducts:56 - Ending...
```

> [!note] ★ 洋葱架构的核心证据（原文结论）
> 对比 Listing 3-38 与 3-40：**无论客户端请求从哪个 port 进来，product business service 的实例是被池化 / 复用的** —— 两个日志里实例哈希都是 **`ProductBusinessService@528729a9`**。这就是 "(instance) is pooled or reused regardless of which port the client request is reaching the server"。

**Step 5：更多 GraphQL 查询变体（Listing 3-41）：**

```bash
curl --request POST 'localhost:8080/graphql' --header
'Content-Type: application/json' --data-raw '{"query":"query
{products(count: 2, offset: 0) {productId code productCategory
{id name title}}}"}'
curl --request POST 'localhost:8080/graphql' --header
'Content-Type: application/json' --data-raw '{"query":"query
{products(count: 2, offset: 0) {productId code productCategory
{id name products {productId}}}}"}'
```

**Step 6：用 GraphiQL UI —— http://localhost:8080/graphiql**

> [!info] 建议复习原书图表：第 152 页 - 图 3-4 GraphiQL top-level query / 第 153 页 - 图 3-5 GraphiQL first-level dependency query / 第 154 页 - 图 3-6 GraphiQL second-level dependency query
> 三张图对应的查询分别是：
> - 图 3-4：`{products(count: 2, offset: 0) {productId name code}}`（**只取顶层**）
> - 图 3-5：`{products(count: 2, offset: 0) {productId code productCategory {id name title}}}`（**下钻一层**）
> - 图 3-6：`{products(count: 2, offset: 0) {productId code productCategory {id name products {productId}}}}`（**下钻两层，反向从品类回到商品**）
>
> 核心结论：**观察服务端日志会发现，客户端的"单个查询"被映射成"多次内部服务端调用"**；而如果你**交替向 REST Controller 与 GraphQL Controller（洋葱外圈）发请求，还能从日志看出 Service 类及其所在的内圈实例是被复用的** —— "Here, you have the Onion architecture in action!"

#### 3.6 Summary（p155）

> [!note] 本章小结
> 1. 开篇展示了 ports 与 adapters 的可插拔性如何在企业应用中发挥作用：**把 MongoDB 插到 PostgreSQL 的位置上**。这种 **plug-in 正是六边形架构的关键特征**。
> 2. 接着看**六边形架构与洋葱架构的互补性**：再次演示了以一种灵活方式**增加更多 ports 而让应用核心不被打扰**。
> 3. 同样重要的是洋葱架构的**分层观念**：**外层依赖内层，越往内层走就越深入到业务领域的核心，而核心的可复用性正是所追求的目标**。
> 4. 现在你应该对微服务架构范式里可用的各种选项有扎实理解了 —— **下一章进入 Event 与 Messaging**。

---

### Chapter 4 Message Oriented Microservices（p156）

> [!abstract] 本章主线
> 前几章里，微服务之间、以及终端用户与边缘微服务之间都用**同步 REST / RPC** 交互。本章引入**消息驱动的微服务（message-oriented microservices）**：让微服务**通过消息主干（messaging backbone）通信**。

> [!tip] 本章自述覆盖的六个主题（p157）
> - Characteristics of microservices（微服务的特征）
> - REST-based request-response style inter-microservices communication
> - The need for a flexible schema for inter-microservices communication
> - Introduction to messaging channels（消息通道）
> - Inter-microservices communication using messaging channels
> - Bringing flexibility to the request-response style interaction of a web browser

> [!note] 本章的问题起点（p156-p157 要点重构）
> - 因为微服务本身很"微"，**单个微服务往往不足以完成端到端业务场景**，所以多个微服务必须互相通信；这种通信可以**在一个业务域内，也可以跨业务域**。
> - 微服务是应用的分布式组成部分，**跑在多个进程 / 服务上**，有时甚至跨**多台服务器/主机**，乃至**跨地域（multiple geographies）**。**每个服务实例通常就是一个计算机进程**。
> - 因此微服务间通信依赖 **IPC（inter-process communication）协议**，如 **HTTP 或 AMQP**，或者 **TCP 这类二进制协议**——取决于这些微服务的性质。
> - **用 REST 做微服务间通信简单直接**：REST 最简形态是**同步的**——客户端发请求然后**等待**服务端响应，所以**客户端代码/客户端线程只能在收到 HTTP 响应后才能继续干活**。
> - 这没问题，但**还有另外的范式可以达成同样的微服务间通信，而且更灵活、更可伸缩**。

#### 4.1 Characteristics of Microservices（p157）

##### 4.1.1 Microservices Are Autonomous（p157）

> [!note] 自治性的矛盾与权衡（原文核心）
> - 你知道微服务要互相通信，因为**单个微服务可能不足以完成端到端业务用例**。
> - 但同时，微服务架构的一个目标是：**每个微服务都是自治的（autonomous）**，并且**即使端到端流程中的其他微服务宕机或不健康，它仍然对客户端消费者可用**。
> - 这还是在**"微服务拥有并封装自己的数据"**这一基本原则之外的额外要求。

> [!info] 建议复习原书图表：第 158 页 - 图 4-1 Point-to-point communication
> 核心结论：**点对点 HTTP 调用把两个微服务强绑定在一起** —— 下游挂了上游也跟着失败，这与"自治 + 高可用"的目标直接冲突。

##### 4.1.2 Microservices Are Evolutionary（p158）

- 更好的替代是**在微服务之间采用松耦合（loose coupling）**。
- 做法：**用消息通道（messaging channel）替代 HTTP 通道**。
- 但要注意：**消息队列（message queue）仍然是点对点的**，所以需要用 **message topics** —— 它们是**一对多**的。
- **Topics 提供 Publish-Subscribe（发布-订阅）语义**：把某个事件的一份副本投递给**每一个订阅它的接收者**。

> [!info] 建议复习原书图表：第 159 页 - 图 4-2 Publish-subscribe channel
> 核心结论：**queue 是 1:1 竞争消费，topic 是 1:N 广播**，想要"一个事件触发多个自治微服务各自反应"，必须用 topic。

##### 4.1.3 The Honeycomb Analogy（p160）

> [!info] 建议复习原书图表：第 160 页 - 图 4-3 Microservices honeycomb analogy
> 核心结论：**微服务像蜂巢的每个巢室**——各自独立成形、可以独立增建/替换，靠共同的结构（消息主干）连成整体；这是对"自治 + 演化"最直观的空间隐喻。
> 原文此节只有一句过渡："The next section looks at the messaging infrastructure as a medium for inter-microservice communication."（**本节正文在图之外没有额外文字**，如实标注。）

#### 4.2 Async, Still Request-Reply（p160）

> [!question] 本节要解决的问题
> 上一节**故意漏掉了另一个重要方面**：**典型的微服务间通信是需要 Request-Reply（请求-应答）语义的**。而**消息通道是异步的、通常是单向的（one way / request alone）**。那么——**对应的 reply（应答）你要怎么拿回来？**

##### 4.2.1 Async Request（p160）

- **HTTP 通道不仅同步，还提供了让发送方收到 reply / response 的机制**。
- 但要兑现基于消息的架构的全部收益，**事件委派机制必须天生是异步的（inherently asynchronous）**。
- 然而**仍然有很多用例需要同步风格的 request-reply 语义**。
- 于是挑战变成：**如何在消息通道（本来是单向通道）之上模拟 request-reply 语义**。

##### 4.2.2 Async Request-Reply（p161）

> [!info] 建议复习原书图表：第 161 页 - 图 4-4 Request reply over async / 第 162 页 - 图 4-5 Return address pattern
> 核心结论：**在异步通道上做 request-reply 的标准解法是 Return Address（返回地址）模式** —— 请求方在请求里带上自己的回复通道地址，应答方只需从这个地方取答案即可。

**Return Address 模式的详细机制（原文 p162 逐条要点）：**

1. **把返回地址随请求一起附上**，这样 replier（应答方）**不需要知道也不必记住**该把回复发到哪里——它只需**检查请求并从中推断**。
2. 如果发给同一个 replier 的不同 message 需要回复到**不同的地方**，replier 可以为**每个请求分别推断**出该把对应的 reply 发到哪里。
3. 这就把"**该用哪些通道来发请求与回复**"的知识**封装在 requestor（请求方）内部**，从而**这些决策不必硬编码在 replier 里**。
4. **返回地址放在 message 的 header 里**，原因是：**它不是被传输的数据的一部分，而且消息传输基础设施不需要检查 payload（载荷）**。

> [!warning] 为什么是 header 而不是 body（易错点）
> 因为这样 **message transport infrastructure（消息传输基础设施）不必解析 payload** 就能拿到路由信息 —— 一旦塞进 body，broker / 中间层就必须理解业务数据结构了，会立刻退化成强耦合。

#### 4.3 Sync Over Async Microservices（p163）

- 本例对前面那套微服务做 tweak：**consumer 与 provider 通过消息通道通信**；为了保持例子简单，**provider 微服务把实体存在内存数据库里**。

##### 4.3.1 Design Microservices Over Async Channel（p163）

> [!info] 建议复习原书图表：第 163 页 - 图 4-6 Microservices communicate over async channel
> 核心结论：**浏览器请求先到 Product Web，Product Web 通过 message channel（而非 HTTP）委派给 Product Server**；回复靠 Return Address 找回。

> [!note] 为什么不能用"硬编码回复通道"（原文论证）
> Product Server 本来可以"自动知道"该往哪个通道回 Product Web，但**硬编码的假设会让软件更不灵活、更难维护**。原因很具体：
> **单个 Product Server 实例可能在处理来自多种不同 requestor 类型的调用，甚至来自同一种 requestor 的多个实例**，所以**回复通道对每条 message 并不相同**——它取决于**是哪台 requestor 发的这条请求消息**。
> → 因此本例采用 **Return Address 模式**。

> [!note] 六边形视角的意义（原文明确点出）
> **本例中 Product Server 使用的是 messaging port，与前面例子用的 HTTP port 形成对比**。这进一步印证了：**六边形架构中不同的 ports 与 adapters 可以按需轻松插拔**。

##### 4.3.2 Understanding the Code（p164）

- 源码目录：**`ch04\ch04-01`**。先看 consumer（Product Web）侧的改动。

> [!note] 核心组件
> **`ReplyingKafkaTemplate<K, V, R>`**（Spring 提供），它**扩展了 `KafkaTemplate` 的行为以提供 request-reply 语义**。
> 要把它搭起来，需要：**一个 producer（`ProducerFactory`）+ 一个 `KafkaMessageListenerContainer`**。

**Kafka Configure 类（Listing 4-1，`KafkaConfig.java`）：**

```java
@Configuration
public class KafkaConfig {
    @Bean
    public Map<String, Object> producerConfigs() {
        // config values goes here
    }
    @Bean
    public Map<String, Object> consumerConfigs() {
        // config values goes here
    }
    @Bean
    public ProducerFactory<String, String> producerFactory() {
        return new DefaultKafkaProducerFactory<>(
            producerConfigs());
    }
    @Bean
    public KafkaTemplate<String, String> kafkaTemplate() {
        return new KafkaTemplate<>(producerFactory());
    }
    @Bean
    public ReplyingKafkaTemplate<String, String, Products>
            replyKafkaTemplate(ProducerFactory<
            String, String> pf, KafkaMessageListenerContainer<
            String, Products> container){
        return new ReplyingKafkaTemplate<>(pf, container);
    }
    @Bean
    public KafkaMessageListenerContainer<String, Products>
            replyContainer(
            ConsumerFactory<String, Products> cf) {
        ContainerProperties containerProperties =
            new ContainerProperties(requestReplyTopic);
        return new KafkaMessageListenerContainer<>(cf,
            containerProperties);
    }
    @Bean
    public ConsumerFactory<String, Products>
            consumerFactory() {
        return new DefaultKafkaConsumerFactory<>(
            consumerConfigs(),
            new StringDeserializer(),new JsonDeserializer<>(
                Products.class));
    }
    @Bean
    public KafkaListenerContainerFactory<
            ConcurrentMessageListenerContainer<
            String, Products>>
                kafkaListenerContainerFactory() {
        ConcurrentKafkaListenerContainerFactory<String,
            Products> factory =
            new ConcurrentKafkaListenerContainerFactory<>();
        factory.setConsumerFactory(consumerFactory());
        factory.setReplyTemplate(kafkaTemplate());
        return factory;
    }
    @Bean
    public KafkaAdmin admin() {
        Map<String, Object> configs = new HashMap<>();
        configs.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG,
            bootstrapServers);
        return new KafkaAdmin(configs);
    }
    @Bean
    public NewTopic requestTopic() {
        Map<String, String> configs = new HashMap<>();
        configs.put("retention.ms", replyTimeout.toString());
        return new NewTopic(requestReplyTopic, 2, (short) 1).
            configs(configs);
    }
}
```

> [!note] `KafkaConfig` 的 Bean 依赖链（从这张图记住装配顺序）
> ```
> producerConfigs() ──► producerFactory() ──► kafkaTemplate()
>                                                   │
>                                                   ├─► kafkaListenerContainerFactory().setReplyTemplate(...)
>                                                   └─► replyKafkaTemplate(pf, container)
> consumerConfigs() ──► consumerFactory() ──► replyContainer(cf) ──┘
> admin()  ──► 向 broker 自动建 topic
> ```
> - **`KafkaAdmin`**：在 application context 里定义 `KafkaAdmin` bean，**它能自动向 broker 添加 topic**；做法是**为每个 topic 往 context 里加一个 `NewTopic` `@Bean`**。
> - **`NewTopic(requestReplyTopic, 2, (short) 1)`**：`requestReplyTopic` 建 **2 个分区、副本因子 1**；并且 **`retention.ms` = `replyTimeout`**（把保留期设成请求-应答超时时长）。
> - **`ContainerProperties`** 承载 listener container 的运行时属性；虽然这里用 `requestReplyTopic` 指定了 reply 地址，但**后面会看到该例在发消息时还会显式设置 return address**。它用 Java consumer 创建了**单线程** message listener container。

> [!warning] 原文笔误/不一致
> 1. Listing 4-1 最后一个 bean 方法名叫 **`requestTopic()`**，但它创建的却是 **`requestReplyTopic`**（正常情况下 "request topic" 与 "request-reply topic" 是两个不同 topic）。方法名与实参对不上。
> 2. `defaultTopic` 注释处原文写 "reply KafkaTemplate needs to be backed by a Request **ProducerFactory**, a Reply **ConsumerFactory**, and a MessageListenerContainer" —— 代码里对应的 bean 名是 `producerFactory()` / `consumerFactory()` / `replyContainer()`，术语与代码名不完全对齐。
> 3. `NewTopic(requestReplyTopic, 2, (short) 1)` 的分区数硬编码为 2，而第 4.4 节谈及 Kafka 分区是"主要并发机制"时没有回指此处的硬编码。

**理解 Kafka 的事件传输机制（原文给出的样例 event）：**

| 组成 | 样例值 |
|---|---|
| Event key | `"Ria"` |
| Event value | `"Made a payment of $300 to Ann"` |
| Event timestamp | `"Sep. 25, 2021 at 3:06 p.m."`（**可以是可选的 metadata header**） |

> [!note] Kafka 消息的三个关键语义（本书最重要的铺垫，第 5、6 章全靠它）
> 1. **`ReplyingKafkaTemplate<K, V, R>` 的三个类型参数**：**K = key type，V = outbound data type，R = reply data type**。当消息被 provider/producer 侧的 Kafka listener 消费后，它提供一个 return/reply 对象。
> 2. **Key 的作用**：**用来决定这条消息被追加到消息基础设施里哪个 log 的哪个 partition（分区）**。**Value 才是消息的真正 payload（载荷）**。
> 3. **顺序保证**：新事件发布到 topic 时被追加到该 topic 的某个 partition；**具有相同 event key（例如 Customer ID 或 Account ID）的事件会被写入同一个 partition**；**Kafka 保证：对于给定 topic-partition，任何 consumer 读取该分区事件的顺序永远与写入顺序一致**。
> 4. **Key 和/或 Value 都可以为 null**：
>    - **Key 为 null → 随机选一个 partition**；
>    - **Value 为 null → 如果你启用了 log-compaction（日志压缩）策略而非 log-retention 策略，它可能具有特殊的 "delete" 语义**（即 tombstone 墓碑消息）。
> 5. **最终由 producer 决定使用哪个 partition**：**如果你指定了 partition 参数，它会被采用，而 key 会被"忽略"**——尽管 key 仍然会被写进 topic。这让你可以**在有 key 的情况下仍做定制化分区**。
> 6. **关键推论（务必记住）**：**顺序保证并非来自 key，而是来自"消息在同一个 partition 里"**。重申：**消息到分区的路由不一定要基于 key**，你可以在创建 `ProducerRecord` 时**显式指定 partition**。

> [!info] Kafka consumer group 定义（原文 footnote，第 168 页）
> **一个 Kafka consumer group 是一组协同消费某些 topic 数据的 consumer**。所有 topic 的 partition 会在 group 内的 consumer 之间划分。

> [!note] 本例的实例化
> Bean 定义为 **`ReplyingKafkaTemplate<String, String, Products>`**：**发送 String 类型的 request 给 Kafka，然后拿到 `Products` 类型的对象作为 reply data type**。概括就是：**用 String key 发送请求消息、用 String key 接收回复消息**。
> 支撑它的三件套：**Request `ProducerFactory` + Reply `ConsumerFactory` + `MessageListenerContainer`**，以及对应的 consumer/producer configs —— 都在 Listing 4-1 的 `KafkaAdmin` 里完成。

**Product Web 的 REST Controller（Listing 4-2）：**

```java
@RestController
public class ProductRestController{
    @Autowired
    ReplyingKafkaTemplate<String, String,Products>
kafkaTemplate;
    @Value("${kafka.topic.request-topic}")
    private String requestTopic;
    @Value("${kafka.topic.requestreply-topic}")
    private String requestReplyTopic;
    @RequestMapping(value = "/productsweb",
        method = RequestMethod.GET,
        produces = {MediaType.APPLICATION_JSON_VALUE})
    public ResponseEntity<Resources<Resource<Product>>>
            getAllProducts() throws InterruptedException,
            ExecutionException {
        ProducerRecord<String, String> record =
            new ProducerRecord<String,
            String>(requestTopic, "All");
        record.headers().add(new RecordHeader(
            KafkaHeaders.REPLY_TOPIC,
            requestReplyTopic.getBytes()));
        RequestReplyFuture<String, String, Products>
            sendAndReceive =
                kafkaTemplate.sendAndReceive(record);
        ConsumerRecord<String, Products> consumerRecord =
            sendAndReceive.get();
        return new ResponseEntity(consumerRecord.value().
            getProducts(), HttpStatus.OK);
    }
}
```

> [!note] 三个必记细节
> 1. **`CorrelationId` 是自动生成的**：controller 内部，`requestReplyKafkaTemplate` 会**生成并设置 `KafkaHeaders.CORRELATION_ID` header**。这个 CorrelationId **必须被 provider 微服务消费，并在 header 里原样返回**。
> 2. **为什么还要显式设 REPLY_TOPIC**：你必须**显式在请求上设置 `KafkaHeaders.REPLY_TOPIC` header**，**即使同一个 reply topic 已经在前面 `KafkaConfig` 里冗余地配给了 `replyListenerContainer`**。（这是很容易漏的一步，漏了就收不到回复。）
> 3. **`sendAndReceive` 的语义**：该方法以**默认超时**发送请求并接收回复，返回一个 **`RequestReplyFuture`**，在其上调 **`get()`** 会**在必要时等待计算完成然后取回结果**（此处是 `Products`）。

> [!warning] 这个方法仍然是同步阻塞的！
> `sendAndReceive.get()` 会**阻塞当前 HTTP worker 线程**直到回复到达。本节标题 "Sync Over Async" 正是此意：**底层通道是异步消息，但 controller 的对外表现仍是同步的请求-等待**。真正把 HTTP 线程释放掉要到 **4.5 节用 `DeferredResult`**。

**Products 容器类（Listing 4-3）：**

```java
public class Products {
    private List<Product> products;
    public List<Product> getProducts() {
        return products;
    }
    public void setProducts(List<Product> products) {
        this.products = products;
    }
}
```

- `Products` **只是一个容器包装类**，用来持有一组 `Product` 实例。（Kafka 的消息体不能直接是泛型 List，所以必须包一层具体类型。）

**Product Web 配置（Listing 4-4，`application.properties`）：**

```properties
server.port=8080
spring.kafka.bootstrap-servers: localhost:9092
spring.kafka.consumer.auto-offset-reset: earliest
spring.kafka.consumer.group-id: product-web
kafka.topic.requestreply-topic: product-req-reply-topic
kafka.topic.request-topic=product-req-topic
kafka.request-reply.timeout-ms: 20000
```

| 配置 | 值 | 说明 |
|---|---|---|
| `spring.kafka.bootstrap-servers` | `localhost:9092` | Kafka 地址（注意这里用了 `:` 而非 `=`） |
| `spring.kafka.consumer.auto-offset-reset` | `earliest` | 无偏移量时从最早开始读 |
| `spring.kafka.consumer.group-id` | `product-web` | consumer group |
| `kafka.topic.requestreply-topic` | `product-req-reply-topic` | **provider 应把响应发往的 topic** |
| `kafka.topic.request-topic` | `product-req-topic` | 请求 topic |
| `kafka.request-reply.timeout-ms` | `20000` | 请求-应答超时 **20 秒** |

> [!warning] 语法混用
> Listing 4-4 里**同时混用了 `key: value` 与 `key=value` 两种写法**（前四行用冒号，后两行用等号）。Spring Boot 对 `.properties` 文件两种都容忍，但这是原文不严谨之处，照抄时注意别混用出歧义。

**Product Server 侧的 KafkaListener（Listing 4-5，`kafka/client/ProductListener.java`）：**

```java
@Component
public class ProductListener {
    @KafkaListener(topics = "${kafka.topic.request-topic}")
    @SendTo
    public Products listen(String request) {
        List<Product> productList = getAllTheProducts();
        Products products = new Products();
        products.setProducts(productList);
        return products;
    }
}
```

> [!note] `@SendTo` 就是 Return Address 的落地
> - `@KafkaListener(topics = "${kafka.topic.request-topic}")` 监听请求 topic。
> - **`@SendTo`**（不带参数）让 Spring Kafka **自动把返回值发往请求里 `KafkaHeaders.REPLY_TOPIC` 所指定的地址**，并带上相同的 `CORRELATION_ID`。这样 Product Server **完全不必知道**该往哪里回。
> - 原文说明：Product Server 也有 `KafkaConfig`，但**比 consumer 侧简单直接，所以不列出**。

> [!info] 建议复习原书图表：第 173 页 - 图 4-7 Replying Kafka template
> 核心结论：`ReplyingKafkaTemplate` 一侧把它包装成 ` sendAndReceive()` 同步语义，中间件靠 **`REPLY_TOPIC` header（返回地址）+ `CORRELATION_ID` header（关联 ID）** 两个 header 完成"异步通道上的同步请求-应答"。

##### 4.3.3 Build and Run the Microservice（p174）

```bash
# 1) 起 Kafka broker（参见 Appendix D，p777），在 Kafka 安装目录执行
bin/zookeeper-server-start.sh config/zookeeper.properties
bin/kafka-server-start.sh config/server.properties

# 2) Product Server
(base) binildass-MacBook-Pro:01-ProductServer binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/Code/ch04/
ch04-01/01-ProductServer
(base) binildass-MacBook-Pro:01-ProductServer binil$ sh make.sh
[INFO] Scanning for projects...
(base) binildass-MacBook-Pro:01-ProductServer binil$ sh run.sh
 :: Spring Boot ::                (v3.2.0)
2024-01-23 11:43:59 INFO  Startup.log:50 - Starting EcomProd
2024-01-23 11:44:00 INFO  InitComponent.init:43 - Start
2024-01-23 11:44:00 INFO  InitComponent.init:44 - Doing
Nothing...
2024-01-23 11:44:00 INFO  InitComponent.init:66 - End
2024-01-23 11:44:01 INFO  Startup.log:56 - Started EcomProd
2024-01-23 11:56:03 DEBUG ProductListener.
listenWithHeaders:58 - Received request : All

# 3) Product Web
(base) binildass-MacBook-Pro:02-ProductWeb binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/Code/ch04/
ch04-01/02-ProductWeb
(base) binildass-MacBook-Pro:02-ProductWeb binil$ sh make.sh
(base) binildass-MacBook-Pro:02-ProductWeb binil$ sh run.sh
2024-01-23 11:54:08 INFO  StartupInfoLogger.logStarting:50 -
Starting EcomProductWebMicro...
2024-01-23 11:54:10 INFO  StartupInfoLogger.logStarted:56 -
Started EcomProductWebMicro...
```

> [!warning] 注意两个时间戳
> Product Server 在 **11:43:59** 启动，Product Web 在 **11:54:08** 启动，但 Product Server 上那条 `Received request : All` 的时间是 **11:56:03** —— 说明这是**后面做 UI 测试时**才收到的请求，不是启动时收到的。日志是跨时段拼接的。

##### 4.3.4 Testing the Microservice（p176）

- 浏览器访问 **http://localhost:8080/product.html**。

> [!info] 建议复习原书图表：第 176 页 - 图 4-8 Testing the microservices
> 核心结论：**UI 上的表现与第 1 章的同步 REST 版本完全一样** —— 用户感知不到底层已经从 HTTP 调用换成了 Kafka 消息往返。这正是本章的落点。

**列出 broker 里创建的 request / response queue（Listing 4-9）：**

```bash
binildass-MacBook-Pro:kafka_2.13-2.5.0 binil$ sh ./bin/kafka-
topics.sh --zookeeper localhost:2181 --list
__consumer_offsets
product-req-reply-topic
product-req-topic
binildass-MacBook-Pro:kafka_2.13-2.5.0 binil$
```

> [!note] 真实环境信息
> Kafka 安装目录为 **`kafka_2.13-2.5.0`**（Scala 2.13 / Kafka 2.5.0），Zookeeper 端口 **2181**。列出的三个 topic 中 `__consumer_offsets` 是 Kafka 内部的位移 topic。

#### 4.4 SEDA and Microservices（p177）

> [!abstract] 过渡
> 前面已经讨论并执行了"如何在异步消息主干上做微服务间通信"的例子，现在是时候理解**你真正在瞄准的那幅更大的图景**：**SEDA**（Staged Event Driven Architecture）。

##### 4.4.1 SEDA Architecture（p177）

- **SEDA** 这个概念用于**让服务处于 well-conditioned（良好状态）以应对负载**，**防止在需求超出服务能力时资源被过度承诺（overcommitted）**。
- 具体手段：用 **resource controllers（资源控制器）** 让各个 stage **保持在自己的运行区间内，即使负载剧烈波动**。
- 出处：论文 **"SEDA: An Architecture for Well-Conditioned, Scalable Internet Services"**，作者 **Matt Welsh、David Culler、Eric Brewer**。图 4-9 改编自该论文。

> [!info] 建议复习原书图表：第 178 页 - 图 4-9 A SEDA stage
> 核心结论：**一个 stage = 一个 incoming event queue（入队事件队列）+ 一个 thread pool（线程池）+ 一个 application-supplied event handler（应用提供的事件处理器）**。
> stage 的运行由 **controller** 管理，**动态调整资源分配与调度**。**许多这样的 stage 可以串联起来**，构成一个**松耦合的端到端应用连续体（application continuum）**。

##### 4.4.2 Microservices Architecture as a Network of Stages（p179）

- **一个基于微服务的架构可以被设计成一个由 event queue 互连的 stage 网络**；**每个微服务都可以被看作一个 stage**。
- **这些 event queue 是有限（finite）的**：一次 enqueue（入队）操作**可能失败**——比如队列到达某个阈值需要拒绝新条目时。

**入队失败时 caller 微服务的三种应对：**

| 策略 | 做法 |
|---|---|
| **Backpressure（背压）** | caller **阻塞在满队列上** |
| **Load shedding（负载卸载）** | **直接丢弃事件** |
| **Service-specific action** | 采取服务特定的动作，例如**给用户返回错误**，或**执行一个备用功能，比如调用 Hystrix callback** |

> [!info] 建议复习原书图表：第 179 页 - 图 4-10 Async based microservices architecture as a network of stages
> 核心结论：**在两个微服务之间插队列能带来隔离性、模块化与独立负载管理，但代价是可能增加延迟**；而且**如果 provider 微服务没起来，consumer 微服务对终端用户的承诺就只能"稍后（或最终）"兑现** —— 这会导致**与传统用例执行方式不同的用户体验**。

> [!note] 引出下一节（原文 p180 论证）
> - 注意前面 **Product Web 微服务处理浏览器请求的方式是阻塞式的**。
> - **Apache Tomcat 这类应用服务器里的典型 container 通常为每个客户端请求使用一个服务器线程**。
> - **负载升高时，container 就需要很多线程来服务所有客户端请求** → 这限制了可伸缩性：**可能耗尽内存，或耗尽 container 线程池**。
> - **Java EE 从 Servlet 3.0 规范开始为 servlet 与 filter 增加了异步处理支持**。
> - 下一节就演示**如何用异步处理把资源从不当阻塞中隔离出来**。

#### 4.5 Async HTTP on Sync over Async Microservices（p180）

- 对本章前面那套微服务做 tweak：consumer / provider 通过消息通道通信；provider 用内存数据库存实体（保持简单）。
- **新增变化**：**当浏览器向第一个（consumer）微服务发请求时，本例使用 async HTTP 而不是 sync HTTP**。

##### 4.5.1 Understanding the Code（p180）

- 源码目录：**`ch04\ch04-02`**。

**Product Web 的 REST Controller（Listing 4-10）：**

```java
public class ProductRestController{
    @RequestMapping(value = "/productsweb", method =
RequestMethod.GET,
        produces = {MediaType.APPLICATION_JSON_VALUE})
    public DeferredResult<Products>  getAllProducts()
            throws InterruptedException, ExecutionException {
        LOGGER.info("Start");
        LOGGER.debug("Thread : " + Thread.currentThread());
        DeferredResult<Products> deferredResult =
            new DeferredResult<>();
        ProducerRecord<String, String> record =
            new ProducerRecord<String, String>(
                requestTopic, "All");
        record.headers().add(new RecordHeader(
            KafkaHeaders.REPLY_TOPIC,
            requestReplyTopic.getBytes()));
        record.headers().forEach(header ->
            LOGGER.debug(header.key() + ":" +
            header.value().toString()));
        RequestReplyFuture<String, String, Products>
            sendAndReceive =
            replyingKafkaTemplate.sendAndReceive(record);
        SendResult<String, String> sendResult =
            sendAndReceive.getSendFuture().get();
        LOGGER.debug("Request success -> " + sendResult);
        sendResult.getProducerRecord().headers().forEach(
            header -> LOGGER.debug(header.key() + " : " +
                new String(header.value())));
        sendAndReceive.addCallback(
            new ListenableFutureCallback<
                ConsumerRecord<String, Products>>() {
                @Override
                public void onFailure(Throwable ex) {
                    LOGGER.debug(Thread.currentThread().
                        toString());
                    LOGGER.error(ex.getMessage());
                }
                @Override
                public void onSuccess(ConsumerRecord<
                    String, Products> consumerRecord) {
                    long secondsToSleep = 2;
                    LOGGER.debug("Starting to Sleep Seconds :
                        " + secondsToSleep);
                    try{
                        Thread.sleep(1000 * secondsToSleep);
                    }
                    catch(Exception e) {
                        //Logger.error("Error : " + e);
                    }
                    LOGGER.debug("Awakening from Sleep...");
                    LOGGER.debug(Thread.currentThread().
                        toString());
                    deferredResult.setResult(
                        consumerRecord.value());
                }
            }
        );
        LOGGER.debug("Thread : " + Thread.currentThread());
        LOGGER.info("Ending...");
        return deferredResult;
    }
}
```

> [!note] 与 4.3 版本的关键差别
> | | 4.3 Sync over Async（Listing 4-2） | 4.5 Async HTTP（Listing 4-10） |
> |---|---|---|
> | 返回类型 | `ResponseEntity<Resources<Resource<Product>>>` | **`DeferredResult<Products>`** |
> | 等待方式 | `sendAndReceive.get()` **阻塞当前线程** | **不调 `.get()` 阻塞**，改挂 `addCallback(...)` |
> | 结果回填 | 直接 return | `deferredResult.setResult(consumerRecord.value())` |
> | 日志辅助 | 无 | 打印 `Thread : ...` 并 `sleep` 以便肉眼观察线程切换 |
>
> 原文结论：**`getAllProducts` 方法现在是异步的** —— **发起服务这个请求的 HTTP 主线程不必被阻塞到方法完成**。里面还有 **2 秒 sleep**，好让你在终端看清线程变化。

**Product Server 侧加了 6 秒 sleep（Listing 4-11）：**

```java
public class ProductListener {
    @KafkaListener(topics = "${kafka.topic.request-topic}")
    @SendTo
    public Products listenConsumerRecord(ConsumerRecord<
            String, String> record){
        long secondsToSleep = 6;
        LOGGER.info("Start");
        //print all headers
        record.headers().forEach(header ->
            LOGGER.debug(header.key() + ":" +
                new String(header.value())));
        String brand = record.key();
        String request = record.value();
        LOGGER.debug("Listen; brand : " + brand);
        LOGGER.debug("Listen; request : " + request);
        List<Product> productList = getAllTheProducts();
        Products products = new Products();
        products.setProducts(productList);
        LOGGER.debug("Starting to Sleep Seconds : " +
            secondsToSleep);
        try{
            Thread.sleep(1000 * secondsToSleep);
        }
        catch(Exception e) {
            LOGGER.error("Error : " + e);
        }
        LOGGER.debug("Awakening from Sleep...");
        LOGGER.info("Ending...");
        return products;
    }
}
```

> [!note] 两个 sleep 的用意
> - Product Server **sleep 6 秒**，让 caller（Product Web）**真真切切感受到延迟**。
> - 因此 Product Web 里发起 `getAllProducts` 的 HTTP 主线程 **`Thread[http-nio-8080-exec-5,5,main]` 会为这个请求而被让出（taken away from the service）**；之后由另一个线程 **`Thread[ForkJoinPool.commonPool-worker-1,5,main]`** 来完成这个请求。
> - 注意本例 Product Server 的 listener 方法签名改成接收 **`ConsumerRecord<String, String>`**（带 headers），而 4.3 版的 `listen(String request)` 只接收 value。这样才能打印 `kafka_replyTopic` / `kafka_correlationId` 等 header。

##### 4.5.2 Build and Run the Microservice（p185）

```bash
# 1) 起 Kafka
bin/zookeeper-server-start.sh config/zookeeper.properties
bin/kafka-server-start.sh config/server.properties

# 2) Product Server
binildass-MacBook-Pro:01-ProductServer binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/Code/ch04/
ch04-02/01-ProductServer
binildass-MacBook-Pro:01-ProductServer binil$ sh make.sh
binildass-MacBook-Pro:01-ProductServer binil$ sh run.sh
...
2024-02-20 19:14:19 INFO  ProductListener.
listenConsumerRecord:50 - Start
2024-02-20 19:14:19 DEBUG ProductListener.lambda$listenConsumer
Record$0:53 - kafka_replyTopic:product-req-reply-topic
2024-02-20 19:14:19 DEBUG ProductListener.lambda$listenConsumer
Record$0:53 - kafka_correlationId:
upI<JN
rI54
($
2024-02-20 19:14:19 DEBUG ProductListener.
listenConsumerRecord:57 - Listen; brand : null
2024-02-20 19:14:19 DEBUG ProductListener.
listenConsumerRecord:58 - Listen; request : All
2024-02-20 19:14:19 DEBUG ProductListener.
listenConsumerRecord:63 - Starting to Sleep Seconds : 6
2024-02-20 19:14:25 DEBUG ProductListener.
listenConsumerRecord:70 - Awakening from Sleep...
2024-02-20 19:14:25 INFO  ProductListener.
listenConsumerRecord:71 - Ending...
```

```bash
# 3) Product Web
binildass-MacBook-Pro:02-ProductWeb binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/Code/ch04/
ch04-02/02-ProductWeb
binildass-MacBook-Pro:02-ProductWeb binil$ sh make.sh
binildass-MacBook-Pro:02-ProductWeb binil$ sh run.sh
...
2024-02-20 19:14:19 INFO  ProductRestController.
getAllProducts:70 - Start
2024-02-20 19:14:19 DEBUG ProductRestController.
lambda$getAllProducts$0:74 - kafka_replyTopic:[B@47139a13
2024-02-20 19:14:19 DEBUG ProductRestController.
getAllProducts:76 - Thread : Thread[http-nio-8080-exec-5,5,main]
2024-02-20 19:14:19 DEBUG ProductRestController.
getAllProducts:78 - Request success -> SendResult [producerRe
cord=ProducerRecord(topic=product-req-topic, partition=null,
headers=RecordHeaders(headers = [RecordHeader(key = kafka_
replyTopic, value = [112, 114, ...
2024-02-20 19:14:19 DEBUG ProductRestController.
lambda$getAllProducts$1:79 - kafka_replyTopic : product-req-
reply-topic
2024-02-20 19:14:19 DEBUG ProductRestController.
lambda$getAllProducts$1:79 - kafka_correlationId :
upI<JN

rI54
($
2024-02-20 19:14:19 DEBUG ProductRestController.
lambda$getAllProducts$1:79 - __TypeId__ : java.lang.String
2024-02-20 19:14:19 DEBUG ProductRestController.
getAllProducts:80 - Thread : Thread[http-nio-8080-exec-5,5,main]
2024-02-20 19:14:19 DEBUG ProductRestController.
lambda$getAllProducts$2:86 - Thread[ForkJoinPool.commonPool-
worker- 1,5,main]
2024-02-20 19:14:19 DEBUG ProductRestController.
getAllProducts:142 - Thread : Thread[http-nio-8080-exec-5,5,main]
2024-02-20 19:14:19 INFO  ProductRestController.
getAllProducts:143 - Ending...
2024-02-20 19:14:25 DEBUG ProductRestController.
lambda$getAllProducts$2:88 - Thread[ForkJoinPool.commonPool-
worker- 1,5,main]
2024-02-20 19:14:25 DEBUG ProductRestController.
lambda$getAllProducts$3:98 - Starting to Sleep Seconds: 2
2024-02-20 19:14:27 DEBUG ProductRestController.
lambda$getAllProducts$3:105 - Awakening from Sleep...
2024-02-20 19:14:27 DEBUG ProductRestController.
lambda$getAllProducts$3:106 - Thread[ForkJoinPool.commonPool-
worker- 2,5,main]
```

> [!note] 从日志里能读到的关键 header
> | Header | 值 |
> |---|---|
> | `kafka_replyTopic` | `product-req-reply-topic`（打印 `value.toString()` 时是 `[B@47139a13` 这种字节数组默认 toString，**要用 `new String(header.value())` 才能看清**） |
> | `kafka_correlationId` | 一串二进制/Base64 似的乱码（`upI<JN rI54 ($`）——**是字节数组被当字符串打印的结果** |
> | `__TypeId__` | `java.lang.String`（Spring Kafka 的 JSON 序列化器写入的类型标识） |
>
> ⚠️ 另外注意 **`brand : null`** —— 虽然 `ProducerRecord(topic, "All")` 里第二个参数是 **value="All"**，而 **key 没有指定所以为 null**；但日志 labeled 里 "brand" 对应的是 `record.key()`，此处为 null 是符合预期的。

##### 4.5.3 Testing the Microservice（p187）

- 浏览器访问 **http://localhost:8080/product.html**。
- **你得等一会儿** —— 因为两个微服务里都塞了 sleep，浏览器**最终（eventually）才会渲染出数据**。

> [!info] 建议复习原书图表：第 189-190 页 - 表 4-1 Event Log for the Async HTTP on Sync Over Async Example
> 原表列：Sl. No. / Timestamp / Microservice / LOC(注释 2 说明 = **Line (Number) of Code**) / Thread / Event。
>
> | # | 时间 | 微服务 | LOC | 线程 | 事件 |
> |---|---|---|---|---|---|
> | 1 | 19:14:19 | Product Web | 76 | `http-nio-8080-exec-5` | Before Invoke Product Web |
> | 2 | 19:14:19 | Product Server | 50 | — | Product Server Invoked |
> | 3 | 19:14:19 | Product Server | 63 | — | Product Server Start 6s sleep |
> | 4 | 19:14:19 | Product Web | 80 | `http-nio-8080-exec-5` | Proceeds after Invocation |
> | 5 | 19:14:19 | Product Web | 86 | `ForkJoinPool.commonPool-worker-1` | New Pooled Thread Spun |
> | 6 | 19:14:19 | Product Web | 143 | `http-nio-8080-exec-5` | Exiting |
> | 7 | 19:14:25 | Product Server | 70 | — | Product Server finishes sleep, returns |
> | 8 | 19:14:25 | Product Web | 88 | `ForkJoinPool.commonPool-worker-1` | Received response from Product Server |
> | 9 | 19:14:25 | Product Web | 98 | `ForkJoinPool.commonPool-worker-1` | Product Web Start 2s sleep |
> | 10 | 19:14:27 | Product Web | 106 | `ForkJoinPool.commonPool-worker-1` | Product Web finishes sleep, Exits |
>
> 核心结论：**HTTP worker 线程（exec-5）在发出异步调用后立刻归还线程池（Step 4/6），耗时 6 秒的下游处理由独立的池化线程承担（Step 5/8）**，因此同样的线程池能服务远多于线程数的并发请求。

**原文明确列出的几个关键观察点（p190-p191）：**

1. 第一步（Sl. No. 1）：Product Web 的 worker 线程 **`http-nio-8080-exec-5`** 发起对 Product Server 的调用。
2. 因为这次调用是异步的（**`sendAndReceive.getSendFuture()` 是 async**），**worker 线程不会等待 Product Server 的响应**。
3. 在 Step 4 和 6 里，Product Web 的 worker 线程**退出了**。
4. 作为 Step 1 调用的结果，Product Server 微服务**几乎在同一时刻被打到**（Step 2）。
5. Product Server 随后 **sleep 六秒**。
6. 在 Product Server 睡眠期间，**Product Web 的发起方 worker 线程没有等待**，而是在 Step 4 和 6 中退出。
7. 与此同时（Step 5），**等待响应的 `sendAndReceive.get()` 是被阻塞的，但它阻塞在一个新建的池化线程里**（原文此处写的是 "the `sendAndReceive.get()` method for the response is blocked, but this is in a newly pooled thread"）。
8. 六秒睡眠后（Step 7）Product Server 完成睡眠；Product Web 的新池化线程在 Step 8 **收到响应**。
9. Step 9：这个池化线程**开始 2 秒睡眠**。其余步骤不重要，可忽略。

> [!warning] 原文微瑕（如实标注）
> 第 7 条说 "`sendAndReceive.get()` ... is blocked"，但 Listing 4-10 的代码其实**没有调用 `sendAndReceive.get()`**，而是用了 **`addCallback(...)`** —— 真正阻塞语义由 `ListenableFutureCallback` 回调完成。这里的描述更像是把 4.3 版的写法套到了 4.5 版上。结论（"由池化线程承担等待"）成立，但引用的 API 与本例代码不符。

> [!note] 最后一层收益（原文 p191 倒数第二段）
> 你可能已经耐心观察到：**浏览器最终才渲染出数据，延迟来自两个微服务里塞的 sleep**。
> **有趣的事实是：服务于浏览器 socket 连接的那个 HTTP worker 线程同样也没有等待** —— 当 Product Web 的响应在 HTTP 通道上可用时，**HTTP 服务器会从池里附加一个池化线程，把这个响应流回浏览器**。**这一切都是 `DeferredResult` 在底层替你完成的**。

#### 4.6 Summary（p191）

> [!note] 本章小结（原文要点）
> 1. 本章目标是**引入事件（events）以及通过消息通道做微服务间通信**，并让你学会如何有效做到。
> 2. 通过 **return address pattern（返回地址模式）**，你可以**把相关联的 request 与 response 交互编织在一起，从而在异步通道之上提供同步的用户体验**。
> 3. 你还学到了有效的编程实践：**避免把资源绑死，除非绝对必需**。
> 4. 通过**利用 Servlet 3 规范的 HTTP 层异步处理**，你还学会了更好地**从一个专用池里管理 HTTP worker 线程**（否则线程池会被耗尽）。
>    - **把 HTTP 线程池增大到超过最优值也会导致系统资源耗尽，反而损害可伸缩性**。
>    - **异步 servlet** 让你的应用以异步方式处理入站请求：**某个 HTTP worker 线程处理入站请求，但它不亲自处理实际工作负载，而是把请求交给另一个后台线程（池化线程）**，由后者负责处理工作负载并把响应发回客户端。**初始的 HTTP worker 线程一旦把工作负载交给后台线程，就可以立刻返回 HTTP 线程池**，从而可以去处理 socket 上的更多请求。
> 5. 所有这些概念都在代码里演示过了，但**你还不够装备齐全**：
>    > **当并发请求到达同一个 topic、要被同一种微服务的多个实例消费时，会发生什么？下一章打开这个潘多拉魔盒（Pandora's box）。**

---

### Chapter 5 Microservices Integration in Practice（p193）

> [!abstract] 本章定位（原文开场）
> - 你已经看到**消息中间件如何作为桥梁让微服务松耦合地互相通信**，也做了几个动手例子。
> - 但**一些工程师仍然怀疑**：比起同步 REST 风格，**事件与事件范式到底能不能用于微服务间通信**。本章就是为了**给这些问题一些光照**。
> - 本章**是动手的**。最好**先读第 4 章**再读本章，这样你才理解在事件基础设施上跑例子的基础。不过如果你就想从本章开始，**本章也提供了逐步指令**。

> [!tip] 本章自述覆盖的五个主题（p193）
> 1. Scalability schema in the context of microservices
> 2. The sync over async challenge
> 3. Types of microservices vs. **instances of the same types** of microservice
> 4. Sequential microservice consumers（顺序微服务消费者）
> 5. Parallel microservice consumers（并行微服务消费者）

#### 5.1 Microservices Scalability in the Cloud（p194）

- 在今天的生产运维中，**按生产质量与可伸缩性来思考在微服务架构里是不可或缺的**，尤其当**公有云成为常态（norm）**时。
- 当你**从单体迁移到微服务架构**，需要在思维模式上发生一次**范式转换（paradigm shift）**，即"如何伸缩服务"。

##### 5.1.1 Vertical Scalability（p194）

> [!info] 建议复习原书图表：第 194 页 - 图 5-1 Vertical scalability
> 核心结论：**垂直伸缩相对直接：不扰动现有部署拓扑，把现有进程"lift and shift"（直接搬迁）到一台算力更强的主机即可**。但**要突破那个上限就没用了** —— 因为你会被**芯片与内存技术相对缓慢的进步速度**所限制。

##### 5.1.2 Horizontal Scalability（p195）

> [!info] 建议复习原书图表：第 195 页 - 图 5-2 Horizontal scalability
> 核心结论：**水平伸缩靠加实例而不是加机器规格**。⚠️ 原文此节正文**只有图注，没有额外说明文字**（如实标注），与之对照的是紧随其后的 5.1.3 与三张图（5-3 / 5-4 / 5-5）。

##### 5.1.3 Microservices Scalability（p195）

- **通常一个微服务代表一个功能域，或功能域的一部分**。
- 就像任何应用一样，**微服务应用也会随时间增长**。
- 需要**在单个微服务的大小与微服务的数量之间取得平衡**，才能形成一种**高效的运维格局（efficient operational schema）**。

> [!info] 建议复习原书图表：第 196 页 - 图 5-3 Microservices vertical growth / 图 5-4 Microservices horizontal growth / 第 197 页 - 图 5-5 Microservices scale out
> 三张图递进：**① 单个微服务变胖（垂直增长）→ ② 微服务数量变多（水平增长）→ ③ 微服务实例scale out（同种微服务多副本）**。
> 核心结论：**微服务伸缩有两条轴 —— "拆得更细" 与 "同类加副本"**，运维效率取决于这两者的平衡。

> [!note] 引出下一节的关键转折（p197）
> **在典型的基于 HTTP 的传输里，把请求路由到不同类型的微服务、以及把负载分发给同种微服务的多个实例，都是直截了当的**；但是**在基于消息的基础设施之上，这事儿是非平凡的（non-trivial）**。下面就来研究它。

#### 5.2 Sync over Async Dynamics（p197）

- **消息风格的通信天生异步，而且消息通道是单向的**。这两条性质合起来，给开发者带来了一系列必须处理的复杂性——**尤其是当你不得不在异步的事件通道之上模仿同步风格的微服务间通信时**。

##### 5.2.1 Publisher Subscriber Combinations（p198）

> [!info] 建议复习原书图表：第 198 页 - 图 5-6 Different kinds of microservices communicating
> 核心结论（回指第 4 章**图 4-5 Return address pattern**）：**每个 publisher 微服务都可以有自己的 return address**，如此一来**响应消息就能被定向回对应的发送者**。

##### 5.2.2 Publisher Subscriber Instance Combinations（p198）

> [!question] 新问题（本节标题所指）
> 当你想 **scale out 微服务**时，如果你**还需要通过异步通道发送同步风格的通信**，这会引入更多复杂性。

- **如果你有多个同类微服务实例，你必须确保 reply 被发回到正确的那个微服务实例**。
- **Spring Kafka 文档建议：每个 consumer 使用一个唯一的 reply topic**，这样 reply 消息才不会被互相错拿（interchanged）。

> [!info] 建议复习原书图表：第 199 页 - 图 5-7 Different reply channels
> 核心结论：**方案一是"一实例一个 reply topic"** —— 简单但 topic 数量随实例数线性膨胀，而 topic 是受管理的对象（administered objects）。

**更好的方案：利用 topic 的 partition（分区），这是 Kafka 提供的特性。**

- **Spring Kafka 文档建议：每个 consumer 可以使用一个额外的 `KafkaHeaders.REPLY_PARTITION` header 值**，随请求一起发送。
- **它是一个四字节字段，内容是 partition 整数的 BIG-ENDIAN（大端）表示**。

> [!info] 建议复习原书图表：第 200 页 - 图 5-8 Different reply partitions
> 核心结论：**方案二是"共享一个 reply topic，但用不同 partition 区分不同 reply 通道"**。

> [!note] ★ Kafka 分区为什么能担此重任（原文 p200 要点）
> - **Kafka partitions 是 Kafka 中主要的并发机制（main concurrency mechanism）**。
> - **一个 topic 被分成一个或多个 partition**，从而让 **producer 与 consumer 的负载都可伸缩**。
> - **consumer 会被均匀地分摊到这些 partition 上**，因此**通过同时增加 consumer 与 partition，consumer 的负载可以线性伸缩**。
> - **这个特性可以被复用来做 reply address**。
>
> 原文结语："The next section illustrates these topics with code."

#### 5.3 Microservices Sequential Processing（p201）

> [!tip] 本例的任务
> 本章例子同样是 tweak 第 4 章那套：consumer / provider 通过消息通道通信；provider 用内存 DB；**浏览器向第一个（consumer）微服务发请求时使用 async HTTP**。
>
> **相比第 4 章例子，本例复杂度在于：使用了多个 consumer 实例与多个 provider 实例，测试时还会用多个客户端**。
> **当来自不同用户的同类请求到达（消息 consumer）微服务的单个实例时，这些请求会被一个接一个、按顺序地处理** —— 这就是 "Sequential Processing（顺序处理）"。

##### 5.3.1 Design Sequential Processing Microservices（p201）

> [!info] 建议复习原书图表：第 202 页 - 图 5-9 Microservice design over async channel using partitions
> 原文明确列出四条观察点：
> 1. **部署了多个 Product Web（Request Consumer）微服务实例**。如果这个格局（schema）能工作，那么它也应该适用于**不同类型的微服务**。
> 2. **部署了多个 Product Server（Request Provider）微服务实例**。因此**事件可以被任一实例以 round robin（轮转）的方式取走处理**。
> 3. **尽管从 Service Consumer / Service Provider 的视角看，Product Web 是 Request Consumer、Product Server 是 Request Provider，但在 Kafka topic 之上，它们两者同时扮演着 Message Sender 与 Message Consumer 的双重角色**。
> 4. 第 4 条 bullet 的内容在原文第 202 页末尾被 `5-9` 图注打断，**语料未见具体文字**，如实标注缺失。

##### 5.3.2 Understanding the Code（p203）

- 源码目录：**`ch05\ch05-01`**。先看 consumer（Product Web）侧的改动。

> [!note] 静态分区配置的思路（先给"不够优雅"的版本）
> 前文说过：**为不同 client 使用不同 topic 不是优雅的方案，应该显式利用 `REPLY_PARTITION`**。此时 consumer 微服务**需要知道自己被分配到了哪个 partition**。显式配置可以这么写：

```java
@Value("${kafka.topic.product.reply.partition}")
private int replyPartition;
```

```java
productRecord.headers().add(new RecordHeader(
    KafkaHeaders.REPLY_TOPIC, requestReplyTopic.getBytes()));
productRecord.headers().add(new RecordHeader(
    KafkaHeaders.REPLY_PARTITION,
    intToBytesBigEndian(replyPartition)));
RequestReplyFuture<String, RequestReply,
    RequestReply> sendAndReceive =
        requestReplyKafkaTemplate.sendAndReceive(
            productRecord);
...
```

> [!warning] 静态配置的致命缺点
> 这种**静态配置在动态水平伸缩（增加同类微服务的更多实例）的场景下帮不了你**，所以你需要一套 schema 来解决这个问题。

**解法：引入 Bjorn Beskow 的工具库。**

- **Callista Enterprise 的 Bjorn Beskow** 在网上写了一篇不错的博客并提供了一个工具库，本例就用它。
- 需求是：**动态地管理实现 Return Address 模式所需的 Reply topic 与 Reply partition** —— 这个库做的正是这件事。
- **Reply topic 需要被 wired 进 `RequestReplyTemplate`**，这样**发送 record 时就不需要通过 API 去处理它**。
- 至于 **Reply partition：你要取回 reply topic listener 被分配到的那个（些）partition，并把这个 partition 信息传过去**。
- 工具库位置：**`ch05\ch05-01\kafka-request-reply-util`**。
- **本书不讲解这个工具库的实现细节**（超出范围），请去看那篇博客；本节只讲**如何使用**它来实现功能。

**Kafka 配置（Listing 5-2，`KafkaConfig.java`）：**

```java
import se.callista.blog.synch_kafka.request_reply_util.
    CompletableFutureReplyingKafkaOperations;
import se.callista.blog.synch_kafka.request_reply_util.
    CompletableFutureReplyingKafkaTemplate;
@Configuration
public class KafkaConfig {
    @Value("${spring.kafka.bootstrap-servers}")
    private String bootstrapServers;
    @Value("${spring.kafka.consumer.group-id}")
    private String groupId;
    @Value("${kafka.topic.product.request}")
    private String requestTopic;
    @Value("${product.topic.request.numPartitions}")
    private int numPartitions;
    @Value("${kafka.topic.product.reply}")
    private String replyTopic;
    @Value("${kafka.request-reply.timeout-ms}")
    private Long replyTimeout;
    @Bean
    public CompletableFutureReplyingKafkaOperations<
            String, String, Products> replyKafkaTemplate() {
        CompletableFutureReplyingKafkaTemplate<String,
            String, Products> requestReplyKafkaTemplate =
                new CompletableFutureReplyingKafkaTemplate<>(
                    requestProducerFactory(),
                        replyListenerContainer());
        requestReplyKafkaTemplate.setDefaultTopic(
            requestTopic);
        requestReplyKafkaTemplate.setDefaultReplyTimeout(
            Duration.of(replyTimeout, ChronoUnit.MILLIS));
        return requestReplyKafkaTemplate;
    }
    @Bean
    public NewTopic replyTopic() {
        Map<String, String> configs = new HashMap<>();
        configs.put("retention.ms", replyTimeout.toString());
        return new NewTopic(replyTopic, numPartitions,
            (short) 1).configs(configs);
    }
}
```

> [!note] 复习：`ReplyingKafkaTemplate<K, V, R>` 的三个类型参数（本书第二次列出）
> - **K – Key type**
> - **V – Outbound data type**
> - **R – Reply data type**
>
> 它提供一个 Return / Reply 对象，一旦消息被 provider/producer 侧的 Kafka listener 消费掉就会返回。

> [!note] 多实例场景下 reply 路由的完整方案对比
> 当你有多个 sender 微服务实例时，**必须确保响应被发给正确的那个 sender 实例**。Spring Kafka 文档给出两条路径：
> 1. **每个 sender 微服务使用一个唯一的 topic**（缺点：topic 是 administered objects，多了管理成本高）；
> 2. **随请求额外发送一个 `KafkaHeaders.REPLY_PARTITION` header 值**（推荐）。
>
> **`REPLY_PARTITION` header 表示"要把回复发到哪个 partition 号"**。sender 微服务于是需要知道自己被分配到了哪个 partition；文档建议用**显式配置来选定特定 partition**（见 Listing 5-3）。

**显式指定 partition 的 Kafka Configure（Listing 5-3）：**

```java
@Configuration
public class KafkaConfig {
    @Value("${kafka.topic.product.reply}")
    private String replyTopic;
    @Value("${kafka.topic.product.reply.partition}")
    private int replyPartition;
    @Bean
    public KafkaMessageListenerContainer<String,
            RequestReply> replyListenerContainer() {
        ContainerProperties containerProperties =
            new ContainerProperties(replyTopic);
        TopicPartitionInitialOffset initialOffset =
            new TopicPartitionInitialOffset(replyTopic,
                replyPartition);
        return new KafkaMessageListenerContainer<>(
            replyConsumerFactory(),
            containerProperties, initialOffset);
}
```

> [!warning] Listing 5-3 代码缺闭合大括号
> 原文 Listing 5-3 的片段**在 `return new KafkaMessageListenerContainer<>(...);` 后直接结束，既没有闭合方法体也没有闭合类**（最后一行是 `}` 但没有缩进，看起来只闭合了 `replyListenerContainer()` 方法，缺了 `KafkaConfig` 类的 `}`）。照抄无法编译。

**随请求发送 REPLY_PARTITION header（Listing 5-4）：**

```java
record.headers().add(new RecordHeader(KafkaHeaders.REPLY_TOPIC,
    requestReplyTopic.getBytes()));
record.headers().add(new RecordHeader(KafkaHeaders.REPLY_
PARTITION, intToBytesBigEndian(replyPartition)));
RequestReplyFuture<String, RequestReply, RequestReply>
sendAndReceive =
    requestReplyKafkaTemplate.sendAndReceive(record);
```

> [!note] 为什么"一实例一个 reply topic"不灵活（原文 p208 总结式批评）
> - 为不同 sender 微服务**使用独立 topic 显然不够灵活**；
> - 所需的**配置与编程工作量很大**，而且 **API 很底层（low level）**；
> - 而且**当你需要动态伸缩 sender 微服务的数量时，这种静态配置方式并不是你想要的**。
>
> 于是引入工具库提供的模板类（继承链如下）：
> ```
> ReplyingKafkaTemplate<K, V, R>
>   └─ PartitionAwareReplyingKafkaTemplate<K, V, R>
>        （同时 implements PartitionAwareReplyingKafkaOperations<K, V, R>）
>          └─ CompletableFutureReplyingKafkaTemplate<K, V, R>
> ```

**工具库核心实现：`PartitionAwareReplyingKafkaTemplate`（Listing 5-5）：**

```java
public class PartitionAwareReplyingKafkaTemplate<K, V, R>
        extends ReplyingKafkaTemplate<K, V, R> {
    public PartitionAwareReplyingKafkaTemplate(
            ProducerFactory<K, V> producerFactory,
            GenericMessageListenerContainer<K, R>
            replyContainer) {
        super(producerFactory, replyContainer);
    }
    private TopicPartition
            getFirstAssignedReplyTopicPartition() {
        if (getAssignedReplyTopicPartitions() != null &&
                getAssignedReplyTopicPartitions().iterator().
                    hasNext()) {
            TopicPartition replyPartition =
                getAssignedReplyTopicPartitions().iterator().
                    next();
            if (this.logger.isDebugEnabled()) {
                this.logger.debug("Using partition " +
                    replyPartition.partition());
            }
            return replyPartition;
        } else {
            throw new KafkaException("Illegal state: No reply
                partition is assigned to this instance");
        }
    }
    protected RequestReplyFuture<K, V, R> doSendAndReceive(
            ProducerRecord<K, V> record) {
        TopicPartition replyPartition =
            getFirstAssignedReplyTopicPartition();
        record.headers()
            .add(new RecordHeader(KafkaHeaders.REPLY_TOPIC,
                replyPartition.topic().getBytes()))
                    .add(new RecordHeader(
                        KafkaHeaders.REPLY_PARTITION,
                        intToBytesBigEndian(
                            replyPartition.partition())));
        return super.sendAndReceive(record);
    }
}
```

> [!note] 这个类的价值（Return Address 模式的增强）
> **通过随 Reply topic 一起带上 partition，Return Address 模式被增强了**：
> - **Reply topic 被 wire 进 `RequestReplyTemplate`，所以 API 里不必出现它**；
> - **partition 信息则由本类自动取回（reply topic listener 被分配到哪些 partition）并自动传递**；
> - **这就免除了客户端去操心这些 header 的需要**。
>
> 边界情况：**如果一个 partition 都没分配到，会抛 `KafkaException("Illegal state: No reply partition is assigned to this instance")`** —— 这是排查"实例起不来/发不出去"时要先看的地方。

> [!info] 建议复习原书图表：第 210 页 - 图 5-10 CompletableFutureReplyingKafkaTemplate abstraction
> 核心结论：**三层模板类的继承关系就是一层一层往上加能力** —— `ReplyingKafkaTemplate`（基础 request-reply）→ `PartitionAware...`（自动填 REPLY_PARTITION）→ `CompletableFuture...`（把 Future 换成 `CompletableFuture` 便于链式编排）。

**Product Web 的 REST Controller（Listing 5-6）：**

```java
@CrossOrigin
@RestController
public class ProductRestController{
    private static final String REQUEST_PAYLOAD = "All";
        //Get All Data
    @Value("${spring.application.name:product-web}")
    private String appName;
    @Value("${kafka.topic.product.pinnedToPartition:false}")
    private boolean pinnedToPartition;
    @Value("${kafka.topic.product.request}")
    private String requestTopic;
    @Autowired
    private CompletableFutureReplyingKafkaOperations<String,
        String, Products> replyingKafkaTemplate;
    @RequestMapping(value = "/productsweb", method =
        RequestMethod.GET,
        produces = {MediaType.APPLICATION_JSON_VALUE})
    public DeferredResult<Products>  getAllProducts()
            throws InterruptedException, ExecutionException {
        DeferredResult<Products> deferredResult =
            new DeferredResult<>();
        CompletableFuture<Products> completableFuture =  null;
        if(pinnedToPartition){
            completableFuture =  replyingKafkaTemplate.
                requestReply(requestTopic,
                    appName, REQUEST_PAYLOAD);
        }
        else{
            completableFuture =  replyingKafkaTemplate.
                requestReply(requestTopic, REQUEST_PAYLOAD);
        }
        completableFuture.thenAccept(products ->
            deferredResult.setResult(products))
            .exceptionally(ex -> {
                LOGGER.error(ex.getMessage());
                return null;
            });
        return deferredResult;
    }
}
```

> [!note] `CompletableFutureReplyingKafkaOperations<K, V, R>` 的类型参数（与 `ReplyingKafkaTemplate` 完全相同）
> - **K – Key type**
> - **V – Outbound data type**
> - **R – Reply data type**
>
> 它同样在消息被 provider/producer 侧的 Kafka listener 消费后提供一个 Return / Reply 对象。

**核心开关 `pinnedToPartition`（Listing 5-7，`application.yml`）：**

```yaml
server:
    port: 8080
spring:
    application:
        name: product-web
    autoconfigure:
        exclude: org.springframework.boot.autoconfigure.kafka.
            KafkaAutoConfiguration
    kafka:
        bootstrap-servers: localhost:9092
        consumer:
            auto-offset-reset: earliest
            group-id: product-web
kafka:
    topic:
        product:
            request: product-req-topic
            pinnedToPartition: true
            reply: product-req-reply-topic
    request-reply:
        timeout-ms: 60000
product:
    topic:
        request:
            numPartitions: 2
```

> [!note] 这个 yml 里最容易被忽略的一行
> **`spring.autoconfigure.exclude: org.springframework.boot.autoconfigure.kafka.KafkaAutoConfiguration`** —— 把 Spring Boot 的 Kafka 自动配置整体排除掉，因为本例要**手工装配 `CompletableFutureReplyingKafkaTemplate`**。漏掉这行会和自动配置的 bean 打架。

**`pinnedToPartition` 两种模式的语义：**

| `pinnedToPartition` | 调用形式 | 语义 |
|---|---|---|
| **false** | `requestReply(requestTopic, REQUEST_PAYLOAD)` | sender 微服务以**随机的、负载均衡的**方式把请求消息发给 receiver 微服务 |
| **true** | `requestReply(requestTopic, appName, REQUEST_PAYLOAD)` | sender 微服务以**固定的、钉住（pinned）的**方式把请求消息发给 receiver 微服务 |

> [!note] 为什么 pinned 模式需要多传一个 key（回指第 4 章）
> 第 4 章讲过：**producer 决定使用哪个 partition；如果你指定了 partition 参数，它被采用而 key 被"忽略"（尽管 key 仍写进 topic）**；**消息到 partition 的路由不一定要基于 key**，也可以创建 `ProducerRecord` 时显式指定 partition。
> **当 `pinnedToPartition = true` 时，底层工具库使用 `requestReply(String topic, K key, V value)` 这个重载版本**，好让**你可以指定一个 key 值**（此处是 `appName`）—— 相同 key 会被路由到同一个 partition，这就是"钉住"的实现方式。

**工具库重载 API（Listing 5-8，`CompletableFutureReplyingKafkaTemplate.java`）：**

```java
package se.callista.blog.synch_kafka.request_reply_util;
public class CompletableFutureReplyingKafkaTemplate<K, V, R>
    extends PartitionAwareReplyingKafkaTemplate<K, V, R>
    implements CompletableFutureReplyingKafkaOperations<
    K, V, R> {
    @Override
    public CompletableFuture<R> requestReply(String topic,
            V value) {
        return adapt(sendAndReceive(topic, value));
    }
    @Override
    public CompletableFuture<R> requestReply(String topic,
            K key, V value) {
        return adapt(sendAndReceive(topic, key, value));
    }
    @Override
    public CompletableFuture<R> requestReply(String topic,
            Integer partition, K key, V value) {
        return adapt(sendAndReceive(topic, partition,
            key, value));
    }
}
```

> [!note] 三个重载 = 三种控制粒度
> `requestReply(topic, value)` → **随机分区**；`requestReply(topic, key, value)` → **按 key 分区（pinned）**；`requestReply(topic, partition, key, value)` → **显式指定分区（最强控制）**。

**如何给多个 Product Web 实例配相同的 key（原文给的办法）：**

```
-Dspring.application.name=product-web-1
-Dspring.application.name=product-web-1
```

> [!warning] 两条一模一样（原文如此，需谨慎理解）
> 原文在 p215 与 p227 两处都列出了**完全相同的两行** `-Dspring.application.name=product-web-1`。如果目的是"把多个 Product Web 实例钉到同一个 Topic partition"，那么这两个实例应该**用相同的 appName**（原文此处一致取值 `product-web-1` 也确实如此）。但 p227 的上下文是"**当你再起更多 Product Web 实例，如果你想确保它们都钉在同一个 Topic partition，你需要调整通过 run 脚本配置的 appName 默认值**"，此时列两行相同值容易让人误以为是笔误。**两种理解都成立，如实标注此处的歧义。**

> [!warning] ★ `numPartitions` 的硬约束（务必记住）
> Listing 5-7 里的 `numPartitions: 2` 中，**数字 2 是任意选的，但它必须大于 requester 微服务的（实例）数量**，否则**系统会抛错**。
> 而且：**共享的 partition 无法保证 requestor（的那个实例）微服务能收到对应的响应**。

**Product Server 的 `ProductListener`（Listing 5-9）：**

```java
@Component
public class ProductListener {
    @KafkaListener(topics = "${kafka.topic.product.request}",
        containerFactory =
            "requestReplyListenerContainerFactory")
    @SendTo
    public Products listenWithHeaders(
            @Payload String requestor,
            @Header(KafkaHeaders.REPLY_TOPIC)
                String replyTopic,
            @Header(KafkaHeaders.REPLY_PARTITION)
                int replyPartitionId,
            @Header(KafkaHeaders.RECEIVED_TOPIC)
                String receivedTopic,
            @Header(KafkaHeaders.RECEIVED_PARTITION_ID)
                int receivedPartitionId,
            @Header(KafkaHeaders.CORRELATION_ID)
                String correlationId,
            @Header(KafkaHeaders.OFFSET) String offset){
        LOGGER.info("Start");
        LOGGER.debug("Listen; Request from : " + requestor);
        LOGGER.debug("Listen; replyTopic : " + replyTopic);
        LOGGER.debug("Listen; replyPartitionId : " +
            replyPartitionId);
        LOGGER.debug("Listen; receivedTopic : " +
            receivedTopic);
        LOGGER.debug("Listen; receivedPartitionId : " +
            receivedPartitionId);
        LOGGER.debug("Listen; correlationId : " +
            correlationId);
        LOGGER.debug("Listen; offset : " + offset);
        List<Product> productList = getAllTheProducts();
        Products products=new Products();
        products.setProducts(productList);
        LOGGER.info("Ending...");
        return products;
    }
}
```

> [!note] 六个 @Header 参数就是 Return Address 的完整证据链
>
> | Header 参数 | 含义 |
> |---|---|
> | `@Payload String requestor` | 消息体（本例是 `"All"`） |
> | `KafkaHeaders.REPLY_TOPIC` | 回复该发往的 topic |
> | `KafkaHeaders.REPLY_PARTITION` | 回复该发往的 **partition** |
> | `KafkaHeaders.RECEIVED_TOPIC` | 请求实际到达的 topic |
> | `KafkaHeaders.RECEIVED_PARTITION_ID` | 请求实际到达的 partition |
> | `KafkaHeaders.CORRELATION_ID` | 关联 ID，用于配对请求/响应 |
> | `KafkaHeaders.OFFSET` | 消息位移 |
>
> **注意 `containerFactory = "requestReplyListenerContainerFactory"`** —— 显式指定支持 `@SendTo` 回复语义的那个 container factory。
>
> ProductListener 里这些日志是**专门为了方便你调试 header 与其他参数**；它同时**从内存 DB 取一组 Product 实体并返回到 Reply 通道**。
> 其余代码与第 4 章 Listing 4-11 非常相似，故不重复。

**Product Server 配置片段（Listing 5-10）：**

```yaml
product:
  topic:
    request:
      numPartitions: 3
```

> [!note] 本例规模
> **本例用 3 个 Product Server 微服务实例**来演示（`numPartitions: 3` 在 Product Server 侧）。注意 Product Web 侧是 `numPartitions: 2`，**两者不同**。

##### 5.3.3 Build and Run the Microservice Sequential Processing（p218）

```bash
# 1) 起 Kafka（参见 Appendix D）
bin/zookeeper-server-start.sh config/zookeeper.properties
bin/kafka-server-start.sh config/server.properties

# 2) 先构建并安装 Callista Enterprise 的工具库
(base) binildass-MacBook-Pro:kafka-request-reply-util
binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/Code/ch05/
ch05-01/kafka-request-reply-util
(base) binildass-MacBook-Pro:kafka-request-reply-util binil$
mvn clean install
[INFO] Scanning for projects...
[INFO] -< se.callista.blog.synch_kafka:kafka-req...-util >-
[INFO] Building Kafka Request Reply utility 0.0.1-SNAPSHOT
[INFO] --------------------------------[ jar ]-------------
[INFO] BUILD SUCCESS
[INFO] Total time:  1.335 s
[INFO] Finished at: 2024-02-27T12:35:54+05:30

# 3) 构建 Product Server
binildass-MacBook-Pro:01-ProductServer binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/Code/ch05/
ch05-01/01-ProductServer
binildass-MacBook-Pro:01-ProductServer binil$ sh make.sh

# 4) 构建 Product Web
binildass-MacBook-Pro:02-ProductWeb binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/Code/ch05/
ch05-01/02-ProductWeb
binildass-MacBook-Pro:02-ProductWeb binil$ sh make.sh
```

> [!tip] 终端数量：5 个
> **3 个给 Product Server**，**2 个给 Product Web**。

**起 3 个 Product Server 实例（`run1.sh` / `run2.sh` / `run3.sh`，Listings 5-15 ~ 5-17）：**

```bash
binildass-MacBook-Pro:01-ProductServer binil$ sh run1.sh
 :: Spring Boot ::                (v3.2.0)
2024-02-28 17:41:09 INFO  InitComponent.init:43 - Start
2024-02-28 17:41:09 INFO  InitComponent.init:44 - Do Nothing
2024-02-28 17:41:09 INFO  InitComponent.init:66 - End
2024-02-28 17:41:11 INFO  Logger.log:56 - Started EcomProd...

binildass-MacBook-Pro:01-ProductServer binil$ sh run2.sh
2024-02-28 17:41:11 INFO  Logger.log:56 - Started EcomProd...

binildass-MacBook-Pro:01-ProductServer binil$ sh run3.sh
2024-02-28 17:41:19 INFO  InitComponent.init:43 - Start
2024-02-28 17:41:19 INFO  InitComponent.init:44 - Do Nothing
2024-02-28 17:41:19 INFO  InitComponent.init:66 - End
2024-02-28 17:41:20 INFO  Logger.log:56 - Started EcomProd...
2024-02-28 17:52:23 INFO  ProductListener.
listenWithHeaders:57 - Start
2024-02-28 17:52:23 DEBUG  ProductListener.
listenWithHeaders:58 - Listen; Request from : All
2024-02-28 17:52:23 DEBUG ProductListener.
listenWithHeaders:59 - Listen; replyTopic : product-req-
reply-topic
2024-02-28 17:52:23 DEBUG ProductListener.
listenWithHeaders:60 - Listen; replyPartitionId : 0
2024-02-28 17:52:23 DEBUG ProductListener.
listenWithHeaders:61 - Listen; receivedTopic : product-
req- topic
2024-02-28 17:52:23 DEBUG ProductListener.
listenWithHeaders:62 - Listen; receivedPartitionId : 0
...
2024-02-28 17:52:29 INFO  ProductListener.
listenWithHeaders:80 - Ending...
2024-02-28 17:52:29 INFO  ProductListener.
listenWithHeaders:57 - Start
2024-02-28 17:52:29 DEBUG ProductListener.
listenWithHeaders:58 - Listen; Request from : All
2024-02-28 17:52:29 DEBUG ProductListener.
listenWithHeaders:59 - Listen; replyTopic : product-req-
reply-topic
2024-02-28 17:52:29 DEBUG ProductListener.
listenWithHeaders:60 - Listen; replyPartitionId : 1
2024-02-28 17:52:29 DEBUG ProductListener.
listenWithHeaders:61 - Listen; receivedTopic : product-
req- topic
2024-02-28 17:52:29 DEBUG ProductListener.
listenWithHeaders:62 - Listen; receivedPartitionId : 0
...
2024-02-28 17:52:35 INFO  ProductListener.
listenWithHeaders:80 - Ending...
```

> [!note] ★ 关键观察：`receivedPartitionId` 一直是 0，`replyPartitionId` 却是 0 然后 1
> **两个不同请求（可能来自两个不同的 Product Web 实例，它们各自占用 reply topic 的不同 partition）落在同一个 Product Server 实例、同一个请求分区（receivedPartitionId : 0）上** —— 这正是"钉到同一 partition 以保证顺序"的效果。

**起 2 个 Product Web 实例（Listings 5-18 / 5-19）：**

```bash
# 实例 1（端口 8080）
binildass-MacBook-Pro:02-ProductWeb binil$ sh run1.sh
2024-02-28 17:48:02 INFO  Logger.log:56 - Started EcomProd...
2024-02-28 17:52:23 INFO  ProductRestController.
getAllProducts:69 - Start
2024-02-28 17:52:23 DEBUG ProductRestController.
getAllProducts:70 - Application Name : product-web-1
2024-02-28 17:52:23 DEBUG ProductRestController.
getAllProducts:71 - PinnedToPartition? : true
2024-02-28 17:52:23 DEBUG ProductRestController.
getAllProducts:72 - Thread : Thread[http-nio-8080-
exec-1,5,main]
2024-02-28 17:52:23 DEBUG LogAccessor.debug:191 - Using Request
partition : null
2024-02-28 17:52:23 DEBUG LogAccessor.debug:191 - Using Request
key : product-web-1
2024-02-28 17:52:23 DEBUG LogAccessor.debug:191 - Using Reply
partition : 0
2024-02-28 17:52:23 DEBUG LogAccessor.debug:313 - Sending:
ProducerRecord(topic=product-req-topic...
...
2024-02-28 17:52:27 INFO  ProductRestController.
getAllProducts:98 - Ending
2024-02-28 17:52:29 DEBUG LogAccessor.debug:313 - Received:
product-req-reply-topic-0@0 with correlationId: ec3cceaa-
d7e4- 4544-add2-4b98ce5e3709

# 实例 2（端口 8081）
binildass-MacBook-Pro:02-ProductWeb binil$ sh run2.sh
2024-02-28 17:50:27 INFO  Logger.log:56 - Started EcomProd...
2024-02-28 17:52:23 INFO  ProductRestController.
getAllProducts:69 - Start
2024-02-28 17:52:23 DEBUG ProductRestController.
getAllProducts:70 - Application Name : product-web-1
2024-02-28 17:52:23 DEBUG ProductRestController.
getAllProducts:71 - PinnedToPartition? : true
2024-02-28 17:52:23 DEBUG ProductRestController.
getAllProducts:72 - Thread : Thread[http-nio-8081-
exec-1,5,main]
2024-02-28 17:52:23 DEBUG LogAccessor.debug:191 - Using Request
partition : null
2024-02-28 17:52:23 DEBUG LogAccessor.debug:191 - Using Request
key : product-web-1
2024-02-28 17:52:23 DEBUG LogAccessor.debug:191 - Using Reply
partition : 1
2024-02-28 17:52:23 DEBUG LogAccessor.debug:313 - Sending:
ProducerRecord(topic=product-req-topic...
...
2024-02-28 17:52:27 INFO  ProductRestController.
getAllProducts:98 - Ending
2024-02-28 17:52:35 DEBUG LogAccessor.debug:313 - Received:
product-req-reply-topic-1@0 with correlationId: 8403edb7-
e702- 4e05-8341-ed7a2b2bd3ba
```

> [!note] 两个实例的分工一目了然
> | | Product Web 实例 1 | Product Web 实例 2 |
> |---|---|---|
> | HTTP 端口 | 8080 | 8081 |
> | HTTP 线程 | `http-nio-8080-exec-1` | `http-nio-8081-exec-1` |
> | `Application Name` | `product-web-1` | `product-web-1`（**相同** → 钉到同一请求分区） |
> | `PinnedToPartition?` | `true` | `true` |
> | `Request partition` | `null` | `null` |
> | `Request key` | `product-web-1` | `product-web-1` |
> | **`Reply partition`** | **0** | **1** |
> | 收到的回复 | `product-req-reply-topic-0@0` | `product-req-reply-topic-1@0` |
> | correlationId | `ec3cceaa-d7e4-4544-add2-4b98ce5e3709` | `8403edb7-e702-4e05-8341-ed7a2b2bd3ba` |
>
> **即使请求 key 相同（钉在同一个请求分区），回复仍然通过不同的 reply partition 区分 —— 这就是 `PartitionAwareReplyingKafkaTemplate` 自动做的事。**

##### 5.3.4 Testing Sequential Request Processing（p224）

- 用 **cURL 客户端**访问 Web 应用。
- 为了测试**单个 partition 内的顺序处理**，需要把 **`pinnedToPartition` 配成 `true`**（见 Listing 5-7）。
- 测试意图：**并发地向 Product Web 微服务实例发起多于一个请求**。因为已经把 Product Web 的请求**钉到了同一个 partition**，所以你知道**这些请求消息会被 Product Server 微服务的同一个实例**取走。

```bash
# Client 1
binildass-MacBook-Pro:02-ProductWeb binil$ sh curlrun1.sh
Firing http://127.0.0.1:8080/productsweb and waiting...
------------------------------------------
Current date: Wed Feb 28 17:52:23 IST 2024
==========================================
{"products":[{"productId":"1","name":"Kamsung ...
------------------------------------------
Current date: Wed Feb 28 17:52:29 IST 2024
==========================================
Response from http://127.0.0.1:8080/productsweb received.

# Client 2
binildass-MacBook-Pro:02-ProductWeb binil$ sh curlrun2.sh
Firing http://127.0.0.1:8081/productsweb and waiting...
------------------------------------------
Current date: Wed Feb 28 17:52:23 IST 2024
==========================================
{"products":[{"productId":"1","name":"Kamsung ...
------------------------------------------
Current date: Wed Feb 28 17:52:35 IST 2024
==========================================
Response from http://127.0.0.1:8081/productsweb received.
```

> [!note] ★ 顺序处理的证据（原文论证链）
> - Listing 5-20 / 5-21：两个客户端**几乎同时（17:52:23）**发出请求。
> - Listing 5-18 / 5-19：Product Web 也**几乎同时**把请求中继到 Product Server（`17:52:23 Sending: ProducerRecord(...)` 两行）。
> - Listing 5-17：但仔细看 Product Server 的处理却是**顺序的**：
>   - `17:52:23 Start` → `17:52:29 Ending...`
>   - `17:52:29 Start` → `17:52:35 Ending...`
>
> **每个请求耗时约 6 秒，第二个必须等第一个结束才开始** —— 这就是"同一 partition 内单消费者顺序处理"。
> 客户端 1 在 **17:52:29** 拿到响应，客户端 2 在 **17:52:35** 拿到响应，**相差 6 秒**，与上面的处理顺序完全吻合。

> [!info] 建议复习原书图表：第 228 页 - 图 5-11 Microservice instances pinned to the same message topic partition / 第 229 页 - 图 5-12 Microservice processing requests in sequence
> 核心结论：**当多个微服务实例的请求都被钉到同一个 topic partition 时，它们只能被同一个 consumer 实例串行处理** —— 这是"顺序处理"的物理根因。

#### 5.4 Inspecting the Microservice Partition assignment（p228）

本小节检查 Listing 5-7 与 5-10 里配置的**分区分配情况**。

**先看微服务起来后自动创建的 topic（Listing 5-22）：**

```bash
binildass-MacBook-Pro:kafka_2.13-2.5.0 binil$ sh bin/kafka-
topics.sh --zookeeper localhost:2181 --list
__consumer_offsets
product-req-reply-topic
product-req-topic
binildass-MacBook-Pro:kafka_2.13-2.5.0 binil$
```

**Product Web 侧的分区分配（Listing 5-23，对应 `numPartitions: 2`）：**

```bash
binildass-MacBook-Pro:kafka_2.13-2.5.0 binil$ bin/kafka-
consumer-
groups.sh --bootstrap-server localhost:9092 --describe --group
product-web
GROUP           TOPIC                   PARTITION  CURRENT-
OFFSET  LOG-END-OFFSET  LAG             CONSUMER-ID
               HOST            CLIENT-ID
product-web     product-req-reply-topic 1          0
0               0               consumer- product-web-1-
c457cc3e-cf76-4788-9230-19c89f016333 /127.0.0.1      consumer-
product-web-1
product-web     product-req-reply-topic
0          0               0               0          consumer-
product-web-1-347b84e6-d51a-4561-b5d1-3ec54378a47c /127.0.0.1
consumer-product-web-1
binildass-MacBook-Pro:kafka_2.13-2.5.0 binil$
```

> [!note] 读得出来的信息
> - **两个 Product Web 实例分别占了 `product-req-reply-topic` 的 partition 1 与 partition 0** —— 印证了前面日志里的 `Reply partition : 0` / `Reply partition : 1`。
> - 两个 consumer 的 `CLIENT-ID` 都叫 **`consumer-product-web-1`**（因为 `spring.application.name` 都是 `product-web-1`），但 **CONSUMER-ID 不同**（`...-c457cc3e-cf76-4788-9230-19c89f016333` 与 `...-347b84e6-d51a-4561-b5d1-3ec54378a47c`）。
> - `CURRENT-OFFSET` / `LOG-END-OFFSET` / `LAG` 全为 0。

**Product Server 侧的分区分配（Listing 5-24，对应 `numPartitions: 3`）：**

```bash
binildass-MacBook-Pro:kafka_2.13-2.5.0 binil$ bin/
kafka- consumer- groups.sh --bootstrap-server localhost:
9092 --describe --group product-server
GROUP           TOPIC             PARTITION  CURRENT-
OFFSET  LOG-END-OFFSET  LAG             CONSUMER-
ID                HOST     CLIENT-ID
product-server  product-req-topic 2          0              0
0               consumer-product-server-1-f2ae14f5- 3964-4a6f-89
7e-954d3c447669 /127.0.0.1      consumer-product- server-1
product-server  product-req-topic 1          0              0
0               consumer-product-server-1-865f46aa-
a4fe-4031-830d-8c182f74cb42 /127.0.0.1      consumer-
product- server-1
product-server  product-req-topic 0          0              0
0               consumer-product-server-1-436a6f12- 2073-4c43-
a201-0981ed94f286 /127.0.0.1      consumer-product- server-1
binildass-MacBook-Pro:kafka_2.13-2.5.0 binil$
```

> [!note] 读得出来的信息
> - **`product-req-topic` 有 3 个 partition（0/1/2）**，**3 个 Product Server 实例各占一个** —— 这是"一 consumer 一 partition"的教科书情况（但注意：第 5.3 节实测中请求其实都落在 `receivedPartitionId : 0`，说明当时两个请求用的是同一个 key，被路由到同一分区）。
> - group-id 是 **`product-server`**。
> - 原文结语："This extra partition assignment information can help you if you need to explore with the demonstration code further."

#### 5.5 Microservices Parallel Processing（p231）

- 本例**略微改动**了第 4 章那套微服务（也就是刚刚演示顺序处理的那个例子）：consumer / provider 通过消息通道通信；provider 用内存 DB；**浏览器向 consumer 发请求时用 async HTTP**。
- **本例目标**：演示**当来自不同用户或不同微服务消费者的同类请求，到达"单一类型 provider 微服务"的实例集群时，这些请求也可以被并行地处理，从而提升系统可伸缩性**。

##### 5.5.1 Design Parallel Processing Microservices（p232）

> [!info] 建议复习原书图表：第 232 页 - 图 5-13 Microservice instances load balanced to many topic partitions
> 核心结论：**topic 的 partition 越多，你能达到的并发度越高，因而潜在吞吐越大**。
>
> **Kafka 的硬约束（务必背）**：
> - **在 Kafka 中，每个 partition 只能分配给一个 consumer**。因此**每个 partition 最多一个 consumer**。
> - 这意味着：**在一个 consumer group 里，consumer 的数量最多等于该 topic 的 partition 数，但可以少于它**。
> - **如果 consumer 数少于 partition 数，一个 consumer 可能要处理来自一个或多个 partition 的记录**。
> - **总结：当你做到"一 consumer 一 partition"，或者"consumer 数与 partition 数相等"时，达到最大吞吐。**

##### 5.5.2 Parallelism and Thread Safety（p233）

> [!info] 建议复习原书图表：第 233 页 - 图 5-14 Microservice consumers vs. partition assignment
> 核心结论：**提升并行度的唯一"直接"手段是同时增加 partition 数与 consumer 数** —— 因为单个 consumer 是单线程的。

> [!warning] ★ Kafka 生产者的线程安全性质（高频考点）
> - **Kafka producers 是线程安全的（thread-safe），可以在多个线程之间共享**。
> - **Kafka consumers 在设计上不是线程安全的（not thread-safe by design）**，因此**不能在多个线程之间共享同一个 consumer 实例**。
> - **默认的 Kafka consumer 是单线程的**，所以它**只能顺序地处理记录** —— 正是你在上一节的例子里看到的那样。

> [!question] 那怎么提升并行度？
> 因为**单线程 consumer 即使被分配到多个 partition，也无法并发处理**，所以**直接的解决方案就是同时增加 partition 与 consumer 的数量**（本节就是这么做的）。
>
> **但这个设计自身有坑（原文明确点出）**：**对于高并发交易系统，不可能撑得起太多 consumer —— 因为你需要与 consumer 数量相当多的 partition 来支持，可能是数百万个**。
> 在这种场景下，**你需要采用一种异构策略：把"消息的消费与确认"与"耗时的消息处理"解耦** —— **这一点不在本演示的范围内（not in the scope of this demonstration）**。

##### 5.5.3 Understanding the Code（p234）

- 源码目录：**`ch05\ch05-02`**。**代码与本章第一个例子相同，只是配置不同**。

**Product Web 配置（Listing 5-25，`application.yml`）：**

```yaml
server:
    port: 8080
spring:
    ...
    kafka:
        bootstrap-servers: localhost:9092
        consumer:
            auto-offset-reset: earliest
            group-id: product-web
kafka:
    topic:
        product:
            request: product-req-topic
            pinnedToPartition: false
            reply: product-req-reply-topic
    request-reply:
        timeout-ms: 60000
product:
    topic:
        request:
            numPartitions: 3
```

| 与 ch05-01 的差异 | ch05-01（顺序） | ch05-02（并行） |
|---|---|---|
| `pinnedToPartition` | **`true`** | **`false`** |
| `numPartitions` | **2** | **3** |
| Product Web 实例数 | 2 | **3** |
| Product Server 实例数 | 3 | 3 |

> [!note] 为什么 pinnedToPartition=false
> 原文："The pinnedToPartition is configured with **false**, since you **leave the assignment of Product Web microservice instances to the available partitions in the underlying library**." —— 把 Product Web 实例到可用 partition 的分配**交给底层库去决定**。

**通过 run 脚本给 appName 配不同值：**

```
-Dspring.application.name=product-web-1
-Dspring.application.name=product-web-2
-Dspring.application.name=product-web-3
```

> [!note] 这里配成什么都无所谓（原文明确）
> 因为 **`pinnedToPartition` 配成了 `false`，你没有拿 `appName` 去做任何 partition stickiness**，所以 **给 `spring.application.name` 配相同值还是不同值都不要紧**。

> [!note] `numPartitions: 3` 的约束（重申）
> 数字是任意的，但**必须大于 requester 微服务的（实例）数量**，否则**系统会抛错**。**Product Server 微服务的实例数也是 3**。

##### 5.5.4 Build and Run the Microservice Parallel Processing（p236）

```bash
# 1) 起 Kafka
# 2) 构建并安装 Callista Enterprise 工具库（同上例）
# 3) 开 6 个终端：3 个 Product Server + 3 个 Product Web

# 构建 Product Server
binildass-MacBook-Pro:01-ProductServer binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/Code/ch05/
ch05-02/01-ProductServer
binildass-MacBook-Pro:01-ProductServer binil$ sh make.sh

# 构建 Product Web
binildass-MacBook-Pro:02-ProductWeb binil$ sh make.sh
```

**依次起 3 个 Product Server（Listings 5-28 ~ 5-30）：**

```bash
# 实例 1
binildass-MacBook-Pro:01-ProductServer binil$ sh run1.sh
2024-02-29 19:52:16 INFO  ProductListener.
listenWithHeaders:57 - Start
...
2024-02-29 19:52:23 INFO  ProductListener.
listenWithHeaders:80 - Ending...

# 实例 2
binildass-MacBook-Pro:01-ProductServer binil$ sh run2.sh
2024-02-29 19:52:17 INFO  ProductListener.
listenWithHeaders:57 - Start
...
2024-02-29 19:52:23 INFO  ProductListener.
listenWithHeaders:80 - Ending...

# 实例 3
binildass-MacBook-Pro:01-ProductServer binil$ sh run3.sh
2024-02-29 19:52:16 INFO  ProductListener.
listenWithHeaders:57 - Start
...
2024-02-29 19:52:22 INFO  ProductListener.
listenWithHeaders:80 - Ending...
```

**依次起 3 个 Product Web（Listings 5-31 ~ 5-33）：**

```bash
# 实例 1（8080）
binildass-MacBook-Pro:02-ProductWeb binil$ sh run1.sh
2024-02-29 19:52:16 INFO  ProductRestController.
getAllProducts:69 – Start
2024-02-29 19:52:16 DEBUG LogAccessor.debug:313 - Sending:
ProducerRecord(topic=product-req-topic,...
2024-02-29 19:52:22 DEBUG LogAccessor.debug:313 - Received:
product-req-reply-topic-2@0 with correlationId:
c67dd6d1- 83ed- 479c-99b4-708f603b48dc

# 实例 2（8081）
binildass-MacBook-Pro:02-ProductWeb binil$ sh run2.sh
2024-02-29 19:52:16 INFO  ProductRestController.
getAllProducts:69 - Start
2024-02-29 19:52:16 DEBUG LogAccessor.debug:313 - Sending:
ProducerRecord(topic=product-req-topic,...
2024-02-29 19:52:23 DEBUG LogAccessor.debug:313 - Received:
product-req-reply-topic-0@0 with correlationId: 2045c904-
b6c8-4608-a21b-684943f4ab30

# 实例 3（8082）
binildass-MacBook-Pro:02-ProductWeb binil$ sh run3.sh
2024-02-29 19:52:17 INFO  ProductRestController.
getAllProducts:69 - Start
2024-02-29 19:52:17 DEBUG LogAccessor.debug:313 - Sending:
ProducerRecord(topic=product-req-topic,...
2024-02-29 19:52:23 DEBUG LogAccessor.debug:313 -
Received: product-req-reply-topic-1@0 with correlationId:
3bdb5077-8f14-46a0-ae7c-3585dc8a9fce
```

> [!note] 三个实例各自占用了不同的 reply partition
> `-2@0`、`-0@0`、`-1@0` —— **三个 Product Web 实例分别被分配到 reply topic 的 partition 2 / 0 / 1**，正好对应 3 个分区。

##### 5.5.5 Testing Parallel Request Processing（p240）

- 要测试**并行处理**，需要把 **`pinnedToPartition` 配成 `false`**（已由 Listing 5-25 完成）。
- 测试意图：**并发地向 Product Web 微服务发起多于一个请求**；用 **3 个独立终端**跑 cURL（Listings 5-34 ~ 5-36）。

```bash
# Client 1
binildass-MacBook-Pro:02-ProductWeb binil$ sh curlrun1.sh
Firing http://127.0.0.1:8080/productsweb and waiting...
------------------------------------------
Current date: Thu Feb 29 19:52:16 IST 2024
==========================================
{"products":[{"productId":"1","name":"Kamsung ...
------------------------------------------
Current date: Thu Feb 29 19:52:22 IST 2024
==========================================
Response from http://127.0.0.1:8080/productsweb received.

# Client 2
binildass-MacBook-Pro:02-ProductWeb binil$ sh curlrun2.sh
Firing http://127.0.0.1:8081/productsweb and waiting...
------------------------------------------
Current date: Thu Feb 29 19:52:16 IST 2024
==========================================
{"products":[{"productId":"1","name":"Kamsung...
------------------------------------------
Current date: Thu Feb 29 19:52:23 IST 2024
==========================================
Response from http://127.0.0.1:8081/productsweb received.

# Client 3
binildass-MacBook-Pro:02-ProductWeb binil$ sh curlrun3.sh
Firing http://127.0.0.1:8082/productsweb and waiting...
------------------------------------------
Current date: Thu Feb 29 19:52:17 IST 2024
==========================================
{"products":[{"productId":"1","name":"Kamsung...
------------------------------------------
Current date: Thu Feb 29 19:52:23 IST 2024
==========================================
Response from http://127.0.0.1:8082/productsweb received.
```

> [!note] ★ 并行 vs 顺序 —— 三组数据对比（本节最核心的结论）
>
> | | 顺序处理（ch05-01） | 并行处理（ch05-02） |
> |---|---|---|
> | `pinnedToPartition` | `true` | `false` |
> | 请求发出时刻 | 2 个客户端都在 **17:52:23** | 3 个客户端在 **19:52:16 / 16 / 17** |
> | Product Server 处理区间 | `17:52:23→29`，然后 `17:52:29→35`（**串行**） | 三个实例的 `Start` 分别是 **19:52:16 / 17 / 16**（**重叠**），`Ending...` 分别是 **19:52:23 / 23 / 22** |
> | 总耗时 | 两个请求合计约 **12 秒** | 三个请求几乎同时在 **~6-7 秒**内全部完成 |
>
> 原文论证原文吸收：
> - Listing 5-34~5-36 表明 cURL 客户端可以**几乎并发地**向 Product Web 实例发请求；
> - Listing 5-31~5-33 表明**不同的 Product Web 实例也能几乎同时把这些请求以负载均衡的方式中继给不同的 Product Server 实例**；
> - Listing 5-28~5-30 表明**消息处理在不同 Product Server 实例上是或多或少并发、负载均衡地发生的**。

> [!info] 建议复习原书图表：第 243 页 - 图 5-15 Microservice consumer vs. partition assignments
> 核心结论：** consumer 实例与 partition 一一对应时，每个 consumer 各处理一个 partition，处理过程互不阻塞 —— 这就是"并行"的物理根因**，与图 5-12（顺序）形成直接对照。

**浏览器验证（3 个实例各自端口）：**

```
http://localhost:8080/product.html
http://localhost:8081/product.html
http://localhost:8082/product.html
```

- 你可能**需要在浏览器控制台等一会儿** —— 因为**微服务里塞了 sleep，浏览器最终（eventually）才会渲染出数据**。

#### 5.6 Summary（p244）

> [!note] 本章小结（原文核心段落，含重要的"反直觉"建议）
> 1. **事件驱动架构 + 消息导向微服务的一大好处**：**把事件生产者微服务与事件消费者微服务解耦**，带来**更灵活、更易演化**的系统。
> 2. **依赖同步 Request-Reply 语义恰好相反** —— 生产者和消费者**紧耦合**。**这应该只在确实需要时才用**。
> 3. ★**重要建议（反直觉）**：**如果确实需要同步 Request-Reply，那么基于 HTTP 的协议要比 **Apache Kafka** 这类异步通道简单得多、直接得多、也高效得多。**
> 4. 但话说回来，**也确实存在一些场景，使用同步风格的 Request-Reply 是有意义的**。**你需要明智地从手头可用的各种选择组合中做取舍**。
> 5. 本章的例子演示了**通过消息通道检索一组 Product 实体**。
> 6. 现在你自然会想：**本章讲的这种微服务间交互风格，能不能在现实中用来覆盖完整的业务用例？** —— **这正是第 6 章要覆盖的内容**。

---

### Chapter 6 Production Grade Message Oriented Microservices（p245）

> [!abstract] 本章定位
> - 第 4 章讲了**消息中间件如何作为桥梁让微服务松耦合地通信**。**消息通道的典型特征是异步交互风格**，但第 4、5 章试图展示：**即使在异步消息通道之上，也能获得同步的用户体验** —— 这是建立信心的第一步。
> - 如第 5 章所述，**很多工程师仍然怀疑能否用事件与事件范式以同步方式实现微服务间通信，进而实现完整的数据管理范式**。**本章就是要正面解决这种怀疑**。
> - 本章**完全动手**。**需要有第 5 章例子的概览与实践经验**，才能快速理解本章增强后的例子。

> [!tip] 本章自述覆盖的四个主题（p246）
> 1. Protocols and message formats for message exchange（线级协议与消息格式）
> 2. **跨越微服务、中间隔着 Kafka 的完整 CRUD 功能**
> 3. **分别用 MongoDB 与 PostgreSQL 做 CRUD**
> 4. **快速看几个集成模式（integration patterns）**

#### 6.1 Inter-Microservices Wire Level Options（p246）

> [!note] 开场
> 讨论消息导向微服务时有 pros and cons（利弊）。**其中一个主要方面涉及微服务间通信的格式选项**，下面就来考察。

##### 6.1.1 XML-RPC and SOAP（p246）

- **XML-RPC 与 SOAP 十多年来一直是 Web Service 进行远程服务调用的基石（cornerstone）**。
- **一个 Web Service 由一份 WSDL（Web Services Description Language）文档来描述**，**WSDL 充当服务提供者与服务消费者之间的契约（contract）**。
- **WSDL 文档描述该 Web Service 如何绑定到一个消息协议** —— 对 Web Service 而言就是 **SOAP 协议**。
- **一个 WSDL SOAP binding 可以是 RPC-oriented（面向 RPC）的，也可以是 document-oriented（面向文档）的**。

| 绑定风格 | 驱动方式 | 请求形态 | 特点 |
|---|---|---|---|
| **RPC-oriented** | **接口驱动（interface-driven）** | 客户端应用通过**发送请求参数值、接收响应参数值**来调用一个 Web Service 方法（调用远程过程）。**SOAP 请求体包含一个包裹该方法用的 wrapper XML 元素**，**方法的参数作为子元素嵌在这个 wrapper 元素里** | 更像"调用函数" |
| **Document-oriented** | **文档（更确切地说 XML 文档）驱动** | 客户端应用**把参数作为 XML 文档**发给 Web Service，而**不是**作为分散的参数值集合。**SOAP 请求与响应体包含一个或多个 XML 文档** | **比 RPC 风格更扁平（flatter），不要求使用 wrapper 元素** |

##### 6.1.2 REST and JSON-RPC（p247）

**REST：**

- 在不久的过去，**只要有人想开始构建 HTTP API，他们几乎清一色地把 REST 当作事实上的架构风格**，而不是 XML-RPC / SOAP 这类替代方案。
- **REST 规定了一种 client-server 关系**：**服务端数据通过简单格式（通常是 JSON 与 XML）的数据表示暴露出来**。
- **这些针对单个资源或资源集合的表示，随后可能被修改** —— **通过 actions，更精确地说通过 HTTP actions**。
- **数据之间的关系通过一种叫 hypermedia 的方法变得可发现（discoverable）**。
- **Hypermedia 是 REST 的根本（fundamental）**，本质上就是**提供指向其他资源的链接**这一概念。（第 2 章 "HATEOAS and HAL" 小节已讲过。）

**JSON-RPC：**

- **JSON-RPC 是一个用 JSON 编码的远程过程调用协议**。
- **它类似 XML-RPC 协议，只定义了很少的数据类型与命令**。
- **JSON-RPC 支持 notification（通知）** —— **发往服务端、不需要响应的数据**；
- 也**支持向服务端一次发送多个调用**，**这些调用可以被异步应答**。

##### 6.1.3 RPC vs. Messaging（p248）

> [!note] ★ 两者的根本区别（原文定义）
> - **RPC 框架是同步的（synchronous）**：**你发起一个调用，在你收到响应之前你算没干完**。
> - **Messaging 是异步的（asynchronous）**：**你发出消息，要么你根本不期待响应，要么你不知道它什么时候会回来（如果会回来的话）！**

**选型规则（原文给出的明确判据）：**

| 情形 | 该用 | 理由 |
|---|---|---|
| **你的 caller 需要来自你请求/调用的那个（些）服务的响应信息** | **RPC** | **在从 provider 拿到所需信息之前，你无法返回给你的 caller** |
| **你的 caller 不需要来自下游服务的信息** | **Messaging** | **发出消息然后忘掉它（fire and forget）**，因为你不期待（更准确说是不能期待）收到响应 |

##### 6.1.4 RPC Style Messaging（p248）

- 如前所述，**消息范式试图推行一种 fire-and-forget 的消息风格**，**但可以用设计得当的消息队列来执行并模仿 RPC**（第 5 章已解释）。
- **第 5 章图 5-7 描绘了微服务通信的不同 reply channel；图 5-8 描绘了微服务互相通信时的不同 reply partition**。
- **在这两种场景中，你都可以跨越消息通道，在参与的微服务之间模拟同步风格的 request-response**。

> [!warning] 消息通道缺少什么（关键差异）
> **与 XML-RPC 或 SOAP 场景不同，当微服务通过纯粹的消息通道通信时，它们没有被硬绑定到一个严格的消息调用 schema 上** —— **缺少一种像 WSDL 那样充当服务提供者与消费者之间契约的机制**。
> 因此，**你需要另行引入一种机制来指明"要执行什么动作"**。
> 而 **HTTP 提供了标准动词（verbs）来为"正在采取的动作的意图"提供语义含义**。

##### 6.1.5 HTTP Methods for CRUD on Resources（p249）

> [!note] RPC vs REST 的适用面（一句话结论）
> **RPC 风格的 API 擅长"动作"（即过程或命令）**，而 **REST 风格的 API 擅长对你的领域（即资源或实体）建模**，**让 CRUD（创建、读取、更新、删除）对你所有的数据都可用**。
> **REST 使用 HTTP 方法，如 GET、POST、PUT、DELETE、OPTIONS，以及（但愿用的）PATCH，来为"正在采取的动作的意图"提供语义含义。**

**主要 HTTP 方法的语义（原文逐条，p249-p250）：**

| 方法 | 语义 | 关键性质 |
|---|---|---|
| **GET** | **最简单的 HTTP 操作，其意图是从服务器上检索（retrieve）一个资源** | **200 OK** 是操作成功的状态码。**所有 GET 操作都应该是幂等的（idempotent）** —— 意思是**无论你用相同参数重复多少次，资源的状态都不应发生任何变化** |
| **POST** | **给客户端提供一个向服务器发送信息的选项** | **推荐用于创建新资源**（**尽管它也可以更新已有资源**） |
| **PUT** | （见下方缺失说明） | （见下方缺失说明） |
| **DELETE** | **允许客户端从服务器上移除一个资源** | **URI 标识要被删除的那个资源**。**该资源不一定要被立刻移除**；**相反，可以由一个异步或长时间运行的操作在幕后完成** |

> [!warning] 原文缺失标注：PUT 条目的正文在语料中丢失了
> 第 249-250 页的 bullet 列表里，**GET、POST、DELETE 三条的正文都在，唯独 PUT 那一条只剩下一个上标脚注编号 `1`，正文完全没有出现**（PDF 抽取时应是落在拼写第二步整理区域被吞掉）。此处如实标注缺失，**不代为补写**。
> 但**脚注 1 的全文保留下来了**，讲的正是 POST 与 PUT 的区别，可以部分还原：
> > **按照严格的 HTTP 规范，POST 与 PUT 的区别在于服务器如何解释 URI**：
> > - 在 **POST** 中，URI 通常标识**服务器上一个能处理所附带数据的对象**；
> > - 在 **PUT** 中，**URI 标识的是服务器应当把数据放入其中的那个资源**。
> > 所以 **POST 的 URI 通常指示一个能做处理的程序或脚本；而 PUT 的 URI 通常是某个资源的路径与名字。**

> [!note] REST 与 CRUD 的关系 + RPC 的实际做法（原文 p250 要点）
> - **REST 不仅仅是 CRUD，但事情主要通过基于 CRUD 的操作来完成**。
> - **RPC 则不严格遵循标准 HTTP 动词**。**大多数 RPC 只用 GET 和 POST**：**GET 用于检索信息，POST 用于其他一切**。
> - **常见形态对比**（原文举例）：
>
> | 风格 | 写法 |
> |---|---|
> | **RPC** | `POST /deleteBar`，body 为 `{ "id": 10 }` |
> | **REST** | `DELETE /bars/10` |
>
> 这个对比是本小节最值得背下来的一句话。

**关于 JSON（原文 p251）：**

- **JSON（JavaScript Object Notation）是一种开放的标准文件格式与数据交换格式**，它**使用人类可读的文本来存储和传输由"属性-值"对与数组（或其他可序列化值）构成的数据对象**。
- **如果你想继续使用这种格式，但不想用同步风格的 HTTP 传输，就可以改用异步风格的消息传输**。
- **但一旦你不用标准 HTTP，你就错失了使用标准 HTTP 动词及其相关优势的机会**。

> [!note] 本章的技术取舍（原文明确表态）
> 下一节看两个例子来演示这些讨论项。**具体而言：**
> - **端点 API 我们会遵循 REST**；
> - **而 Kafka 之上的微服务间通信，我们尽量坚持用 JSON**。

#### 6.2 CRUD Microservices Over Kafka on MongoDB（p251）

- 本例对第 5 章那套微服务做 tweak：**consumer 与 provider 用 [[Kafka]] 作为消息通道通信**；**provider 把实体存到 MongoDB 数据库**；**浏览器向第一个（consumer）微服务发请求时用 async HTTP** —— **即便如此，本例在浏览器层面仍然模拟出同步风格的用户体验**。
- 与第 5 章一样，**本例也用多个 consumer 与 provider 实例**来演示，**测试时用多个客户端**。
- **本例引入一个新的功能特性**：**通过微服务交互、以 Kafka 作为消息通道，模拟完整的 CRUD（Create、Read、Update、Delete）功能**。

##### 6.2.1 Design CRUD Over Async Channel on MongoDB（p252）

> [!info] 建议复习原书图表：第 253 页 - 图 6-1 Microservice design over async channel using partitions
> 本例使用第 2 章**图 2-1**（六边形微服务视图，第 5 章也回访过）的**修改版**，好让**两个微服务通过 async channel 通信**。**Apache Kafka 用作消息通道，它天生异步**。

**本例的五个目标（原文 bullet，务必逐条对照）：**

1. **在基于 Kafka 的 async channel 之上发起同步风格的通信**；
2. 演示**多种 consumer 类型、或同一 consumer 类型的多个实例，可以连接到一个或多个 provider 微服务实例，并且仍然只收到与各自那次请求相对应的正确响应**；
3. 演示**完整的 CRUD 动作集合可以被编排（orchestrated）在 async channel 之上**；
4. **尽管本例用了 async HTTP，仍要在浏览器端给用户提供同步风格的体验**；
5. 演示**浏览器可以消费完全合规的 HATEOAS 接口**。

##### 6.2.2 Understanding the Source Code（p253）

- 源码目录：**`ch06\ch06-01`**。**本例源码大部分与 `ch05\ch05-01` 相似**（第 5 章已详述如何搭建通过消息通道互相通信的 consumer/provider 微服务），**本节只讲改动部分**。

**新增的核心：Product 实体的新容器类 `Products`（Listing 6-1）：**

```java
public class Products {
    public static final String CREATE = "Create";
    public static final String DELETE = "Delete";
    public static final String DELETE_ALL = "Delete_All";
    public static final String UPDATE = "Update";
    public static final String RETREIVE_ALL = "Retreive_All";
    public static final String RETREIVE_DETAILS =
        "Retreive_Details";
    public static final String SUCCESS = "Success";
    public static final String FAILURE = "Failure";
    private String operation;
    private List<Product> products;
    public String getOperation() {
        return operation;
    }
    public void setOperation(String operation) {
        this.operation = operation;
    }
    public List<Product> getProducts() {
        return products;
    }
    public void setProducts(List<Product> products) {
        this.products = products;
    }
}
```

> [!note] 这个类的两个职责（原文明确）
> 1. **充当在微服务之间运输资源集合的容器**；
> 2. **充当一份 schema 规格说明（schema specification）**。

> [!note] ★ `operation` 字段的双阶段语义（本例最关键的设计）
> **`Products` 类把 CRUD HTTP 动词的对应物以常量字面量的形式列了出来。**
>
> | 阶段 | `operation` 的含义 | `products` 集合的内容 |
> |---|---|---|
> | **请求阶段** | 指定**打算执行哪个动作**（`Create` / `Retreive_All` / `Retreive_Details` / `Update` / `Delete` / `Delete_All`） | **一个** `Product` 实体，其属性值对应**待执行操作的参数** |
> | **响应阶段** | 指定**请求处理的结果** —— **`Success` 或 `Failure`** | **一个或多个** `Product` 实体，对应已执行操作的返回值 |
>
> 一句话：**消息通道没有 HTTP 动词，所以作者把"动词"编码进了 payload 的一个字段里**（呼应 6.1.4 节"需要另行引入一种机制来指明'要执行什么动作'"）。

> [!warning] 作者对己方案的自我批评（原文原话）
> > "This method of piggybacking the request and response parameters and operations as payload **is not the best, most elegant way, but it does the job**."
> 即：**把请求/响应参数与操作作为 payload 捎带（piggybacking）过去的方式，不是最好、最优雅的做法，但它管用。**
> 另外注意常量名拼写：**`RETREIVE_ALL` / `RETREIVE_DETAILS` 是 "RETRIEVE" 的错拼**（少了一个 E，写成 RETREIVE）。这是原文笔误，代码里已被固化为常量名，改动会破坏兼容。

**Product Web 的 Kafka 配置（Listing 6-2）：**

```java
@Configuration
public class KafkaConfig {
    @Bean
    public CompletableFutureReplyingKafkaOperations<String,
            Products, Products> replyKafkaTemplate() {
        CompletableFutureReplyingKafkaTemplate<String,
                Products, Products>
            requestReplyKafkaTemplate = new
                CompletableFutureReplyingKafkaTemplate<>(
                    requestProducerFactory(),
                    replyListenerContainer());
        requestReplyKafkaTemplate.setDefaultTopic(
            requestTopic);
        requestReplyKafkaTemplate.setDefaultReplyTimeout(
            Duration.of(replyTimeout, ChronoUnit.MILLIS));
        return requestReplyKafkaTemplate;
    }
    @Bean
    public ConsumerFactory<String, Products>
            replyConsumerFactory() {
        JsonDeserializer<Products> jsonDeserializer =
            new JsonDeserializer<>();
        jsonDeserializer.addTrustedPackages(
            Products.class.getPackage().getName());
        return new DefaultKafkaConsumerFactory<>(
            consumerConfigs(), new StringDeserializer(),
            jsonDeserializer);
    }
    @Bean
    public KafkaMessageListenerContainer<String, Products>
            replyListenerContainer() {
        ContainerProperties containerProperties =
            new ContainerProperties(replyTopic);
        return new KafkaMessageListenerContainer<>(
            replyConsumerFactory(), containerProperties);
    }
}
```

> [!note] 关键配置变化（对比第 5 章 ch05-01）
> | | ch05-01（顺序） | ch06-01（CRUD on MongoDB） |
> |---|---|---|
> | 模板类型参数 | `<String, String, Products>` | **`<String, Products, Products>`** |
> | 请求体 | 一个 String（`"All"`） | **一个 `Products` 对象** |
> | 反序列化器 | `JsonDeserializer<>(Products.class)` | **`new JsonDeserializer<>()` + `addTrustedPackages(...)`** |
>
> 原文点睛：**"This code configures `CompletableFutureReplyingKafkaTemplate`, specifying that `Products` is sent as the request and `Products` is expected as the response."**（Products 作为请求发出，也期待 Products 作为响应。）

> [!warning] 为什么必须 `addTrustedPackages`
> `JsonDeserializer<>()`（无参构造）在 Spring Kafka 里**默认不信任任何包**，必须调用 **`addTrustedPackages(Products.class.getPackage().getName())`** 才能把 JSON 反序列化成 `Products`。漏掉这行的典型症状是 "The class ... is not in the trusted packages"。第 5 章用的是带 Class 参数的构造，所以不需要这一句。

**Product Web 的 REST Controller（Listing 6-3，仅列出 `getAllProducts`）：**

```java
@RestController
public class ProductRestController{
    @Autowired
    private CompletableFutureReplyingKafkaOperations<String,
            Products, Products> replyingKafkaTemplate;
    @RequestMapping(value = "/productsweb",
        method = RequestMethod.GET,
        produces = {MediaType.APPLICATION_JSON_VALUE})
    public DeferredResult<ResponseEntity<CollectionModel<
            com.acme.ecom.product.hateoas.model.Product>>>
            getAllProducts(){
        DeferredResult<ResponseEntity<CollectionModel<
            com.acme.ecom.product.hateoas.model.Product>>>
            deferredResult = new DeferredResult<>();
        Products productsRequest = new Products();
        productsRequest.setOperation(Products.RETREIVE_ALL);
        CompletableFuture<Products> completableFuture =
            replyingKafkaTemplate.requestReply(
                requestTopic, productsRequest);
        completableFuture.thenAccept(products -> {
            List<com.acme.ecom.product.model.Product>
                productList = products.getProducts();
        CollectionModel<com.acme.ecom.product.hateoas.
            model.Product> result = CollectionModel.of(
                list, links);
        deferredResult.setResult(new ResponseEntity<
            CollectionModel<com.acme.ecom.product.
                hateoas.model.Product>>(result,
                    HttpStatus.OK));
        return deferredResult;
    }
}
```

> [!note] 读代码要点
> 1. **向 Product Server 发消息取全部商品时，把 `operation` 指定为 `Products.RETREIVE_ALL`**。
> 2. **虽然你随请求发了一个空的 `Products` 集合（`productsRequest`），它在这里既无关也没被用上**；**但在其他几个方法里，你可以用同一个 `productsRequest` 集合来发送请求参数**。
> 3. 然后用 `CompletableFutureReplyingKafkaOperations`（上一步配置的）**以同步风格发送请求消息并接收对应响应消息** —— **尽管底层的请求与响应消息语义本来是两条各自独立的异步消息**。
> 4. 返回类型是 **`DeferredResult<ResponseEntity<CollectionModel<hateoas.model.Product>>>`** —— 用 **`CollectionModel.of(list, links)`** 把结果包装成 **HATEOAS 表示**，兑现 6.2.1 的第 5 个目标。
>
> 原文 Note：**`CompletableFutureReplyingKafkaOperations` 及其用法模式的详细解释出现在第 5 章。**

> [!warning] Listing 6-3 代码有缺失/不一致（照抄会编译不过）
> - `CollectionModel.of(list, links)` 里的 **`list` 变量没有被定义** —— 上一步拿到的是 `productList`，中间显然漏了把 `productList` 转成 HATEOAS `Product` 列表并组装 `links` 的代码。
> - `links` 变量同样未定义。
> - `return deferredResult;` 被写在 `thenAccept(...)` 的 lambda 体里（而不是方法末尾），且 lambda 缺少收尾的 `);` —— 片段不完整。

**Product Server 的 Kafka 配置（Listing 6-4）：**

```java
@Configuration
@EnableKafka
public class KafkaConfig {
    @Bean
    public ConsumerFactory<String, Products>
            requestConsumerFactory() {
        JsonDeserializer<Products> jsonDeserializer =
            new JsonDeserializer<>();
        jsonDeserializer.addTrustedPackages(Products.class.
            getPackage().getName());
        return new DefaultKafkaConsumerFactory<>(
            consumerConfigs(), new StringDeserializer(),
            jsonDeserializer);
    }
    @Bean
    public KafkaListenerContainerFactory<
            ConcurrentMessageListenerContainer<String,
            Products>> requestReplyListenerContainerFactory(){
        ConcurrentKafkaListenerContainerFactory<String,
            Products> factory =
            new ConcurrentKafkaListenerContainerFactory<>();
        factory.setConsumerFactory(requestConsumerFactory());
        factory.setReplyTemplate(replyTemplate());
        return factory;
    }
}
```

- **在 Product Server 微服务一侧，你也必须把 `Products` 容器类配置为"传入传出线上(wire)的数据类型"**。

**Product Server 的 `ProductListener`（Listing 6-5）：**

```java
@Component
public class ProductListener {
    @Autowired
    private ProductRepository productRepository;
    @KafkaListener(topics = "${kafka.topic.product.request}",
            containerFactory =
                "requestReplyListenerContainerFactory")
    @SendTo
    public Products listenWithHeaders(
        ConsumerRecord<String, Products> record){
        Products productsRequest = record.value();
        Products productsResponse = resolveAndExecute(
            productsRequest);
        return productsResponse;
    }
    private Products resolveAndExecute(Products products) {
        Products productsToReturn = null;
        if(products.getOperation().equals(
                Products.RETREIVE_DETAILS)){
            productsToReturn = getProduct(products);
        }
        else if(products.getOperation().equals(
                Products.RETREIVE_ALL)){
            productsToReturn = getAllProducts(products);
        }
        else if(products.getOperation().equals(
                Products.CREATE)){
            productsToReturn = createProduct(products);
        }
        else if(products.getOperation().equals(
                Products.UPDATE)){
            productsToReturn = updateProduct(products);
        }
        else if(products.getOperation().equals(
                Products.DELETE)){
            productsToReturn = deleteProduct(products);
        }
        else {
            LOGGER.debug("Inside else. Undefined Operation!");
        }
        return productsToReturn;
    }
    private Products getAllProducts(Products products) {
        Products productsToReturn = new Products();
        List<Product> productListToReturn =
            productRepository.findAll();
        productsToReturn.setOperation(Products.SUCCESS);
        productsToReturn.setProducts(productListToReturn);
        return productsToReturn;
    }
    //other code goes here
}
```

> [!note] ★ `resolveAndExecute` 就是"消息版 CRUD 路由"
> **`ProductListener` 先通过检查 `operation` 属性来决定执行哪个操作，然后调用对应的方法** —— 这就是 6.1.5 节说的"你需要另行引入一种机制来指明'要执行什么动作'"的具体实现：**一个 `if / else if` 的分派链**。
>
> 注意：`Products.DELETE_ALL` 定义在常量列表里，但 **Listing 6-5 的分派链里并没有 `DELETE_ALL` 分支**（只处理了 `RETREIVE_DETAILS` / `RETREIVE_ALL` / `CREATE` / `UPDATE` / `DELETE`）。未识别的操作会落到 `else` 里打一条 `"Inside else. Undefined Operation!"` 并**返回 null**。
>
> **成功响应的构造模式**：新建 `Products` → `setOperation(Products.SUCCESS)` → `setProducts(...)` → return。

> [!note] 交叉引用提示
> 作者建议你同时参考**第 3 章 "Microservices Using MongoDB and CrudRepository" 那一节的第二个例子**，那里解释了 **Product Server 微服务如何连接 MongoDB 并执行完整的 CRUD 操作集**。

##### 6.2.3 Build and Run the Microservice（p262）

```bash
# 1) 起 Kafka broker（参见 Appendix D）
bin/zookeeper-server-start.sh config/zookeeper.properties
bin/kafka-server-start.sh config/server.properties

# 2) 起 MongoDB（参见 Appendix B）
(base) binildass-MBP:bin binil$ pwd
/Users/binil/Applns/mongodb/mongodb-macos-x86_64-4.2.8/bin
(base) binildass-MBP:bin binil$ mongod --dbpath /usr/local/var/
mongodb --logpath /usr/local/var/log/mongodb/mongo.log

# 3) 构建并安装 Callista Enterprise 工具库（简介见第 5 章）
binildass-MacBook-Pro:kafka-request-reply-util binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/Code/ch06/
ch06-01/kafka-request-reply-util
(base) binildass-MacBook-Pro:kafka-request-reply-util binil$
mvn clean install
[INFO] Scanning for projects...
...

# 4) 构建 Product Server
binildass-MacBook-Pro:01-ProductServer binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/Code/ch06/
ch06-01/01-ProductServer
binildass-MacBook-Pro:01-ProductServer binil$ sh make.sh

# 5) 构建 Product Web
binildass-MacBook-Pro:02-ProductWeb binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/Code/ch06/
ch06-01/02-ProductWeb
binildass-MacBook-Pro:02-ProductWeb binil$ sh make.sh

# 6) 起 3 个 Product Server（run1.sh / run2.sh / run3.sh）
(base) binildass-MacBook-Pro:01-ProductServer binil$ sh run1.sh
(base) binildass-MacBook-Pro:01-ProductServer binil$ sh run2.sh
(base) binildass-MacBook-Pro:01-ProductServer binil$ sh run3.sh

# 7) 起 3 个 Product Web（run1.sh / run2.sh / run3.sh）
(base) binildass-MacBook-Pro:02-ProductWeb binil$ sh run1.sh
(base) binildass-MacBook-Pro:02-ProductWeb binil$ sh run2.sh
(base) binildass-MacBook-Pro:02-ProductWeb binil$ sh run3.sh
```

> [!warning] 原文引用错误
> p264 写第二个 Product Server 实例时说 "as shown in **Listing 6-11**"，但那实际是 **Listing 6-12**（Product Server 实例 2）。引用编号标错。

> [!info] 建议复习原书图表：第 267 页 - 图 6-2 Testing the microservices using multiple instances
> 核心结论：**3 个 Product Web 实例 × 3 个 Product Server 实例同时在线**，浏览器/客户端可以从任意 Product Web 端口打进去，请求会经 Kafka 落到某个 Product Server 实例，响应再按 reply partition 精确回到发起的那个 Product Web 实例。

##### 6.2.4 Testing the Microservices（p268）

> [!tip] 两种测试路径
> 原文说：测试这些微服务，**参见第 5 章 "Testing Parallel Request Processing" 小节**；或者按下面走。

**方式一：三个浏览器实例（Listing 6-17）：**

```
http://localhost:8080/product.html
http://localhost:8081/product.html
http://localhost:8082/product.html
```

- CRUD 怎么点：按第 1 章 **"Test the Microservice Using UI"** 小节的详细说明。

**方式二：三个（或更多）终端并发跑 cURL（Listing 6-18）：**

```bash
binildass-MacBook-Pro:~ binil$ curl http://localhost:8080/
productsweb
binildass-MacBook-Pro:~ binil$ curl http://localhost:8081/
productsweb
binildass-MacBook-Pro:~ binil$ curl ­http://localhost:8082/
productsweb
```

> [!warning] Listing 编号引用错误
> 原文 p268 写道："Alternatively, you can now take three (or even more) separate terminals to run cURL client commands concurrently. **Listing 6-17** shows cURL clients sending requests..." —— 但 Listing 6-17 是"Testing the Microservice Using Browsers"，真正的 cURL 清单是 **Listing 6-18**。引用编号标错。

**方式三：耐久测试（endurance test）—— 让 cURL 客户端持续不停地打（Listings 6-19 ~ 6-21）：**

```bash
(base) binildass-MacBook-Pro:02-ProductWeb binil$ sh
loopcurl1.sh
{"_embedded":{"products":[{"productId":"1","name":"
Kamsung D3","code":"KAMSUNG-TRIOS","title":"Kamsung
Trios 12 inch , black , 12 px ....","price":12000.0,"_
links":{"self":{"href":"/products/1"}}},{"productId":"2","name
":"Lokia Pomia","code":"LOKIA-POMIA","title":"Lokia 12 inch ,
white , 14px ....","price":9000.0,"_links":{"self":{"href":"/
products/2"}}}]},"_links":{"self":{"href":"/productsweb"},"get
AllProducts":{"href":"/productsweb"}}}
------------------------------------------
Current date: Mon Dec 13 13:37:04 IST 2021
==========================================
...
```

> [!note] 从这条响应 JSON 读 HATEOAS 落地情况
> - 外层是 **`_embedded.products`** 数组 + **`_links`** —— 标准 HAL 结构。
> - 每个商品的 `_links.self.href` 是 **`/products/1`**、**`/products/2`**。
> - 顶层 `_links` 有 **`self: /productsweb`** 和 **`getAllProducts: /productsweb`**。
> - 商品数据是：Kamsung D3 / KAMSUNG-TRIOS / 12000.0，Lokia Pomia / LOKIA-POMIA / 9000.0。
>
> ⚠️ **时间戳异常**：这条日志的时间是 **`Mon Dec 13 13:37:04 IST 2021`**，而本章其他日志是 2024 年（如 Listing 6-9 附近的 `2024-02-27`、`2024-03-04`）。这段输出很可能来自一次更早的录制。如实标注。

```bash
# 客户端 2、3
(base) binildass-MacBook-Pro:02-ProductWeb binil$ sh
loopcurl2.sh
(base) binildass-MacBook-Pro:02-ProductWeb binil$ sh
loopcurl3.sh
```

> [!note] 小结
> 原文：**"This completes the first example. This example has attempted to demonstrate many of the concepts covered in the book so far."** —— 本例试图演示到目前为止本书涵盖的**许多概念**。**为了讨论的完整性，下一节给出本例的 PostgreSQL 版本。**

#### 6.3 CRUD Microservices Over Kafka on PostgreSQL（p270）

- 对上一小节的同一套微服务做 tweak：**consumer 与 provider 用 Kafka 作为消息通道**；**provider 把实体存到 PostgreSQL 而不是 MongoDB**；**浏览器向第一个（consumer）微服务发请求时用 async HTTP** —— **即便代码用了 async HTTP，它在浏览器层面仍然模拟出同步风格的用户体验**。
- 与上一例一样，**目标是演示多个 consumer 与 provider 实例、并在测试时用多个客户端**。

##### 6.3.1 Design CRUD Over Async Channel on PostgreSQL（p271）

> [!info] 建议复习原书图表：第 271 页 - 图 6-3 Microservice design over async channel using partitions
> 同样基于第 2 章**图 2-1**的六边形视图（第 5 章回访过，上一小节略作 tweak），这里**两个微服务都通过 async channel 通信**，**用 Apache Kafka 作为天生异步的消息通道**。

##### 6.3.2 Understanding the Source Code（p271）

- 源码目录：**`ch06\ch06-02`**。
- **与上一例相比唯一的代码变更**：**provider 微服务把实体存到 PostgreSQL 而不是 MongoDB**。
- **provider 微服务在 PostgreSQL 中存储实体并执行完整 CRUD 操作所需的代码**，在**第 3 章第一个例子的 "Understanding the Code" 小节**里有详细描述 —— 原文请你回那里看。

##### 6.3.3 Build and Run the Microservice（p272）

```bash
# 1) 起 Kafka
bin/zookeeper-server-start.sh config/zookeeper.properties
bin/kafka-server-start.sh config/server.properties

# 2) 起 PostgreSQL（参见 Appendix C）
binildass-MacBook-Pro:~ binil$ pg_ctl -D /Library/
PostgreSQL/12/data start

# 3) 构建并安装 Callista Enterprise 工具库
binildass-MacBook-Pro:kafka-request-reply-util binil$ pwd
 /Users/binil/binil/code/mac/mybooks/docker-04/Code/ch06/
ch06-02/kafka-request-reply-util
(base) binildass-MacBook-Pro:kafka-request-reply-util binil$
mvn clean install

# 4) 构建 Product Server
binildass-MacBook-Pro:01-ProductServer binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/Code/ch06/
ch06-02/01-ProductServer
binildass-MacBook-Pro:01-ProductServer binil$ sh make.sh

# 5) 构建 Product Web
binildass-MacBook-Pro:02-ProductWeb binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/Code/ch06/
ch06-02/02-ProductWeb
binildass-MacBook-Pro:02-ProductWeb binil$ sh make.sh

# 6) 起 3 个 Product Web + 3 个 Product Server
```

**Product Server 实例 1（Listing 6-27，`run1.sh`）：**

```
 :: Spring Boot ::                (v3.2.0)
2023-05-16 22:02:45 INFO  StartupInfoLogger.logStarting:51
- Starting EcomProductServerMicroservice...
...
Running Changeset: db/changelog/initial-schema_inventory.
xml::product::Binildas
Running Changeset: db/changelog/initial-schema_inventory.
xml::addAutoIncrement...
Running Changeset: db/changelog/initial-schema_inventory.
xml::insert-product-01::Binildas
Running Changeset: db/changelog/initial-schema_inventory.
xml::insert-product-02::Binildas
UPDATE SUMMARY
Run:                            4
Previously run:                 0
Filtered out:                   0
-------------------------------
Total change sets:              4
Liquibase: Update has been successful.
2024-03-04 17:52:57 INFO  InitializationComponent.
init:42 - Start
2024-03-04 17:52:57 INFO  InitializationComponent.init:70 - End
2024-03-04 17:52:58 INFO  StartupInfoLogger.logStarted:56 -
Started EcomProductServerMicroserviceApplication in 4.665
seconds (process running for 5.577)
```

> [!note] Liquibase 输出解读
> - changeLog 文件路径是 **`db/changelog/initial-schema_inventory.xml`**（注意与第 3 章的 `db.changelog-master.xml` 命名风格不同）。
> - 跑了 **4 个 changeset**：`product`（建表）、`addAutoIncrement`、`insert-product-01`、`insert-product-02`。
> - **UPDATE SUMMARY**：`Run: 4` / `Previously run: 0` / `Filtered out: 0` / **`Total change sets: 4`** → `Liquibase: Update has been successful.`
> - 启动耗时：**4.665 秒**（进程运行 5.577 秒）。
>
> ⚠️ 时间戳小异常：banner 上方那行是 `2023-05-16 22:02:45`，而 Liquibase 之后的 InitializationComponent 是 `2024-03-04 17:52:57`。这条 listing 显然混合了两次不同时间的运行。如实标注。

**Product Server 实例 2（Listing 6-28，直接用 `java -jar` 传 `-D` 参数）：**

```bash
binildass-MacBook-Pro:01-ProductServer binil$
java -jar -Dserver.port=8084 -DDB_SERVER=127.0.0.1:
5432 -DPOSTGRES_DB=productdb -DPOSTGRES_USER=postgres -DPOSTGRES_
PASSWORD=postgre -Dspring.kafka.consumer.group-id=product-
server ./target/Ecom-Product-Server-
Microservice-0.0.1-SNAPSHOT.jar
```

**Product Server 实例 3（Listing 6-29）：**

```bash
binildass-MacBook-Pro:01-ProductServer binil$
java -jar -Dserver.port=8085 -DDB_SERVER=127.0.0.1:
5432 -DPOSTGRES_DB=productdb -DPOSTGRES_USER=postgres -DPOSTGRES_
PASSWORD=postgre ­-Dspring.kafka.consumer.group-id=product-server
./target/Ecom-Product-Server-Microservice-0.0.1-SNAPSHOT.jar
```

> [!note] 还原成真实可用的一行命令
> PDF 排版在行尾把 `-D` 参数腰斩了（`-DPOSTGRES_` + 换行 + `PASSWORD=...`）。**实际应为连续字符串**：
> ```bash
> java -jar -Dserver.port=8085 -DDB_SERVER=127.0.0.1:5432 \
>   -DPOSTGRES_DB=productdb -DPOSTGRES_USER=postgres \
>   -DPOSTGRES_PASSWORD=postgre \
>   -Dspring.kafka.consumer.group-id=product-server \
>   ./target/Ecom-Product-Server-Microservice-0.0.1-SNAPSHOT.jar
> ```
>
> 这正好把第 3 章 `application.properties` 里那些 `${DB_SERVER}` / `${POSTGRES_DB}` / `${POSTGRES_USER}` / `${POSTGRES_PASSWORD}` 占位符的运行期取值补齐了。
>
> ⚠️ Listing 6-29 里 `-Dspring.kafka...` 前面有一个看不见的**软连字符 U+00AD**（`­`），直接复制可能得到非 ASCII 字符导致命令失败。

**Product Web 实例 1（Listing 6-30，`run1.sh`）：**

```
 :: Spring Boot ::                (v3.2.0)
2024-03-04 17:54:06 INFO  StartupInfoLogger.logStarted:56 -
Started EcomProductWebMicroserviceApplication in 2.322 seconds
(process running for 2.981)
```

**Product Web 实例 2 / 3（Listings 6-31 / 6-32）：**

```bash
binildass-MacBook-Pro:02-ProductWeb binil$ java -jar target/
Ecom-Product-Microservice-0.0.1-SNAPSHOT.jar  -Dserver.
port=8081
binildass-MacBook-Pro:02-ProductWeb binil$ java -jar target/
Ecom-Product-Microservice-0.0.1-SNAPSHOT.jar  -Dserver.
port=8082
```

> [!warning] ★ 这里是真正的坑：`-D` 写在了 `-jar` 之后
> 原文写成 **`java -jar target/xxx.jar -Dserver.port=8081`** —— **`-Dserver.port=8081` 放在 jar 路径之后，会被 JVM 当作传给 `main(String[] args)` 的应用参数，而不是 JVM 系统属性**，因此 `server.port` **不会生效**，两个实例都会抢 8080。
> 正确写法必须是把 `-D` 放在 **`java` 之后、`-jar` 之前**：
> ```bash
> java -jar -Dserver.port=8081 target/Ecom-Product-Microservice-0.0.1-SNAPSHOT.jar
> ```
> 对比 Listing 6-28 / 6-29 的 Product Server 命令写法（`-D` 在 `-jar` 之后但在 jar 路径之前），那边是**对的**；这两条是**错的**。
>
> 另外 jar 名也不一致：Product Web 这里是 **`Ecom-Product-Microservice-0.0.1-SNAPSHOT.jar`**，而第 1 章的类似例子是 `Ecom-Product-Web-Microservice-...`。

##### 6.3.4 Testing the Microservice（p277）

- 原文指示参考第 5 章 **"Testing Parallel Request Processing"** 小节；或按下述方式。

**浏览器（Listing 6-33）：**

```
http://localhost:8080/product.html
http://localhost:8081/product.html
http://localhost:8082/product.html
```

- CRUD 打法见第 1 章 "Test the Microservice Using UI"。

**cURL（Listing 6-34）：**

```bash
binildass-MacBook-Pro:~ binil$ curl http://localhost:8080/
productsweb
binildass-MacBook-Pro:~ binil$ curl http://localhost:8081/
productsweb
binildass-MacBook-Pro:~ binil$ curl http://localhost:8082/
productsweb
```

**耐久测试（Listings 6-35 ~ 6-37）：**

```bash
(base) binildass-MacBook-Pro:02-ProductWeb binil$ sh
loopcurl1.sh
(base) binildass-MacBook-Pro:02-ProductWeb binil$ sh
loopcurl2.sh
(base) binildass-MacBook-Pro:02-ProductWeb binil$ sh
loopcurl3.sh
```

> [!warning] Listing 6-37 的路径写错了
> Listing 6-36（客户端 2）的 `pwd` 是 `.../Code/ch06/**ch06-02**/02-ProductWeb`，而 Listing 6-37（客户端 3）的 `pwd` 却是 `.../Code/ch06/**ch06-03**/02-ProductWeb` —— **ch06-03 是下一小节 Aggregator 的例子目录**。此处明显是复制粘贴遗留，应为 `ch06-02`。

> [!note] 过渡
> 原文："This completes the second example, using PostgreSQL. **Before I close this chapter, the next section quickly explains an important concept called integration patterns. They show how such standard and defined patterns provide value to architectures involving Message Oriented Middleware (MOM).**"

#### 6.4 Aggregating Responses from Multiple Microservices（p280）

> [!abstract] 过渡
> **贯穿前面各章与本章前面各节，你已经看到了不同的组合方式：你可以把微服务之间的传输连通性选项混搭（mix and match），来模拟不同的消息交换模式**。为了把这个讨论完整收尾，本节考察一个叫做 **aggregator（聚合器）** 的集成模式。**你可以用这个模式来聚合来自多个微服务的响应。**

##### 6.4.1 Aggregator Integration Pattern（p280）

> [!info] 建议复习原书图表：第 281 页 - 图 6-4 Aggregator integration pattern
> 核心结论（原文 p282 唯一一段说明）：
> **聚合器作为一个有状态的过滤器（stateful filter），可以等待多个回复直到超时**。然后**聚合器可以从各个响应消息合成，并向 Booking Order 微服务发布单条消息**。
>
> 一句话：**把一个请求扇出（fan-out）给多个下游，再把它们的响应合成一条，对外只发一条消息** —— 这就是 Aggregator 模式的价值。

##### 6.4.2 Design the Microservice Aggregator（p282）

> [!info] 建议复习原书图表：第 283 页 - 图 6-5 Microservices aggregator
> 核心结论：**微服务间通信通过消息通道发生**，聚合器插在两个微服务之间。

> [!warning] 刻意简化的地方（原文明确说明）
> **为了把例子的复杂度控制住，它并没有使用不同类型的 provider 微服务。相反，本例使用同类型微服务的不同实例。**
> **但请注意：并没有任何东西阻止你让不同类型的 provider 微服务去响应同一个请求消息** —— 那才是 Aggregator 模式更典型的应用场景。

##### 6.4.3 Understanding the Source Code（p283）

- 源码目录：**`ch06\ch06-03`**。
- 相对上一例，**额外的接线工作在两个微服务之间插入了一个 aggregator**，以及**把来自 Product Web 微服务的单个请求中继到多于一个（实例的）provider 微服务的机制**。

> [!note] `AggregatingReplyingKafkaTemplate` 是什么
> **Spring Kafka 提供 `AggregatingReplyingKafkaTemplate`** —— **一个把多个带有相同 correlation ID 的回复聚合起来的 replying template**。
> - **它是一个 listener，处理一批（batch）传入的 Kafka 消息**；**这批消息的列表由一次 poll 返回的 consumer records 对象创建**。
> - **`AggregatingReplyingKafkaTemplate` 扩展了 Spring 的 `ReplyingKafkaTemplate<K, V, R>` 的行为**，而后者又扩展了 `KafkaTemplate` 以提供 request-reply 语义（第 4 章已详述）。**所以这里只解释 `AggregatingReplyingKafkaTemplate` 的附加特性。**

**Product Web 的 Kafka 配置（Listing 6-38，`KafkaConfig.java`）：**

```java
import  org.springframework.kafka.requestreply.
AggregatingReplyingKafkaTemplate;
@Configuration
public class KafkaConfig {
    @Value("${product.topic.reply.numProviders}")
    private int numProviders;
    @Value("${product.topic.reply.aggregatingTimeout}")
    private long aggregatingTimeout;
    @Bean
    public AggregatingReplyingKafkaTemplate<String, String,
            Products> replyKafkaTemplate(ProducerFactory<
            String, String> pf,
            KafkaMessageListenerContainer<String,
            Collection<ConsumerRecord<String, Products>>>
            replyContainer){
        AggregatingReplyingKafkaTemplate<String, String,
            Products> replyTemplate =
            new AggregatingReplyingKafkaTemplate<>(pf,
                    replyContainer,(list, timeout) -> {
                LOGGER.debug("list.size() : {}; timeout : {}",
                    list.size(), timeout);
                return (list.size() == numProviders) ||
                    (timeout);
            });
        replyTemplate.setReturnPartialOnTimeout(true);
        replyTemplate.setSharedReplyTopic(true);
        replyTemplate.setDefaultReplyTimeout(
            java.time.Duration.ofSeconds(aggregatingTimeout));
        return replyTemplate;
    }
    @Bean
    public KafkaMessageListenerContainer<String, Collection<
            ConsumerRecord<String, Products>>>
            replyContainer(ConsumerFactory<String,
            Collection<ConsumerRecord<String, Products>>> cf){
        ContainerProperties containerProperties =
            new ContainerProperties(requestReplyTopic);
        containerProperties.setAckMode(AckMode.MANUAL);
        return new KafkaMessageListenerContainer<String,
            Collection<ConsumerRecord<
            String, Products>>>(cf, containerProperties);
    }
}
```

**逐条解读（原文 p285-p287 要点）：**

| 要点 | 说明 |
|---|---|
| `replyContainer` bean | 创建一个 container 的属性，**该 container 订阅指定 topic（本例 `requestReplyTopic`）**。**你可以配置这个 listener container 去消费多于一个 topic**。**回复必须包含 correlation ID header**（**用于聚合**）。**框架会创建一个订阅所有匹配指定 pattern 的 topic 的 container，以获得动态分配的分区** |
| `AggregatingReplyingKafkaTemplate` 的类型 | 期望收到**一个包含 `Products` 的 `ConsumerRecord` 集合** |
| `setReturnPartialOnTimeout(true)` | **意味着模板会在超时时去咨询释放策略（release strategy）**。**模板做这件事时会把 timeout 参数设为 true，用来告诉策略"这是一次超时而不是一次投递回调"。当它被设为 true 时，它会释放一个部分结果（partial result）**。你也可以做很多动作，查看（并且可能修改）这个列表，来决定你是要释放还是丢弃 |
| **释放策略本身** | `return (list.size() == numProviders) \|\| (timeout);` |
| `numProviders` | 本例新增的一个参数，**在 `application.properties` 里设为 3**。因为你有**三个 Product Server 微服务实例**。**一旦你收到三个 Product Server 实例各自的响应消息，你就不想再等更多响应了** |
| `setSharedReplyTopic(true)` | **表示多个模板正在使用同一个 topic 接收回复**。**它仅仅把"意外回复"的日志级别从 error 改成 debug** |
| `setDefaultReplyTimeout(...)` | 本例中设置一个超时来**检查这个释放策略** |
| `setAckMode(AckMode.MANUAL)` | 手动 ack（与批处理 reply container 配套） |

**Product Web 配置（Listing 6-39，`application.properties`）：**

```properties
product.topic.reply.numProviders: 3
product.topic.reply.aggregatingTimeout: 6
```

> [!note] 可调的参数
> **你可以通过修改 Product Web 微服务 `application.properties` 中的 `aggregatingTimeout` 值来测试不同的场景**（如故意让某些 provider 来不及响应，观察部分释放行为）。

**Product Web 的 REST Controller（Listing 6-40）：**

```java
@RestController
public class ProductRestController{
    @Autowired
    AggregatingReplyingKafkaTemplate<String, String, Products>
        kafkaTemplate;
    @Value("${kafka.topic.request-topic}")
    private String requestTopic;
    @Value("${kafka.topic.requestreply-topic}")
    private String requestReplyTopic;
    @RequestMapping(value = "/productsweb", method =
            RequestMethod.GET,
            produces = {MediaType.APPLICATION_JSON_VALUE})
    public ResponseEntity<List<Product>> getAllProducts()
            throws InterruptedException,
            ExecutionException, TimeoutException {
        ProducerRecord<String, String> record =
            new ProducerRecord<String, String>(
                requestTopic, "All");
        record.headers().add(new RecordHeader(
            KafkaHeaders.REPLY_TOPIC,
            requestReplyTopic.getBytes()));
        RequestReplyFuture<String, String, Collection<
                ConsumerRecord<String, Products>>>
            sendAndReceive =
                kafkaTemplate.sendAndReceive(record);
        SendResult<String, String> sendResult =
            sendAndReceive.getSendFuture().get();
        sendResult.getProducerRecord().headers().forEach(
            header -> LOGGER.trace(header.key() + ":" +
                header.value().toString()));
        sendAndReceive.getSendFuture().get(30,
            TimeUnit.SECONDS);
        ConsumerRecord<String, Collection<ConsumerRecord<
                String, Products>>>
            consumerRecords = sendAndReceive.get();
        Collection<ConsumerRecord<String,
                Products>> consumerRecord =
            consumerRecords.value();
        List<Product> products =new ArrayList<Product>();
        for(ConsumerRecord<String, Products>
                temp:consumerRecord) {
            products.addAll(temp.value().getProducts());
        }
    return new ResponseEntity(products, HttpStatus.OK);
    }
}
```

> [!note] ★ 三层嵌套的解包（本节最难的一段，务必看懂）
> **`sendAndReceive` 发出请求，`AggregatingReplyingKafkaTemplate` 收到的那个 `ConsumerRecord`，本身就是一个 `ConsumerRecord` 的 `Collection`，其中每个又含有从每个 Product Server 实例取回的 `Products` 的 `Collection`** —— 原文称之为 **"Collection of Collection"**！
>
> 解包链路：
> ```
> ConsumerRecord<String, Collection<ConsumerRecord<String, Products>>>   ← sendAndReceive.get()
>   └─ .value()  →  Collection<ConsumerRecord<String, Products>>
>        └─ for each temp:  temp.value().getProducts()  →  Collection<Product>
>             └─ products.addAll(...)   ← 全部摊平进一个 ArrayList<Product>
> ```
>
> **注意原文明确说：这里没有做任何过滤（filtering）、去重（de-duplication）或类似的转换**。但你可以按自己的需求自由做进一步处理。
>
> 另外注意：`getAllProducts` 现在**抛 `TimeoutException`**，并且 `getSendFuture().get(30, TimeUnit.SECONDS)` 带了 **30 秒超时**。

##### 6.4.4 Build and Run the Microservice（p289）

```bash
# 1) 起 Kafka（Appendix D）
bin/zookeeper-server-start.sh config/zookeeper.properties
bin/kafka-server-start.sh config/server.properties

# 2) 构建 Product Server
(base) binildass-MacBook-Pro:01-ProductServer binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/Code/ch06/
ch06-03/01-ProductServer
(base) binildass-MacBook-Pro:01-ProductServer binil$ sh make.sh

# 3) 构建 Product Web
(base) binildass-MacBook-Pro:02-ProductWeb binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/Code/ch06/
ch06-03/02-ProductWeb
(base) binildass-MacBook-Pro:02-ProductWeb binil$ sh make.sh
```

> [!tip] 本例规模：**3 个 Product Server 实例 + 1 个 Product Web 实例**（与前面 3+3 不同！）

**起 3 个 Product Server（Listings 6-44 ~ 6-46）：**

```bash
# 实例 1：端口 8081，group=product-server1，sleep 2s
(base) binildass-MacBook-Pro:01-ProductServer binil$
java -jar -Dserver.port=8081 -Dspring.kafka.consumer.group-
id=product-server1 -Dcom.acme.ecom.product.kafka.client
.productlistener.sleeptimeout=2 ./target/Ecom-Product-Server-
Microservice-0.0.1-SNAPSHOT.jar

# 实例 2：端口 8082，group=product-server2，sleep 10s
(base) binildass-MacBook-Pro:01-ProductServer binil$
java -jar -Dserver.port=8082 -Dspring.kafka.consumer.group-
id=product-server2 -Dcom.acme.ecom.product.kafka.client
.productlistener.sleeptimeout=10 ./target/Ecom-Product-Server-
Microservice-0.0.1-SNAPSHOT.jar

# 实例 3：端口 8083，group=product-server3，sleep 3s
(base) binildass-MacBook-Pro:01-ProductServer binil$
java -jar -Dserver.port=8083 -Dspring.kafka.consumer.group-
id=product-server3 -Dcom.acme.ecom.product.kafka.client.pr
oductlistener.sleeptimeout=3 ./target/Ecom-Product-Server-
Microservice-0.0.1-SNAPSHOT.jar
```

> [!note] ★★ 本段最关键的知识点：`group-id` 为什么要各不相同
> 原文明确（p292）：注意 Listings 6-44 到 6-46 里**传给 `spring.kafka.consumer.group-id` 环境变量的值**。
> **本例故意给三个实例配了不同的值**（`product-server1` / `product-server2` / `product-server3`），**目的是让这些消息消费者（即 provider 微服务）处在不同的 group（group.id）里**。
> - **如果它们都在同一个 group，那么只有其中一个会消费这条请求**（Kafka 的 consumer group 语义：一条消息在一个 group 内只被消费一次）。
> - **通过把三个 Product Server 实例指定在不同的 consumer group，它们全都会消费同一条请求消息** —— **这正是扇出（fan-out）到多个 provider 并汇聚结果的前提**。
>
> **另一个巧思：三个实例的 sleep 时间分别是 2s / 10s / 3s**（`-Dcom.acme.ecom.product.kafka.client.productlistener.sleeptimeout`）。**实例 2 睡 10 秒，而 `aggregatingTimeout` 是 6 秒** —— 所以实例 2 **必定超时**，可以用来观察 `setReturnPartialOnTimeout(true)` 的部分释放行为。

> [!warning] `-D` 参数被排版腰斩
> `-Dcom.acme.ecom.product.kafka.client` + 换行 + `.productlistener.sleeptimeout=2` —— 实际应为连续一行
> `-Dcom.acme.ecom.product.kafka.client.productlistener.sleeptimeout=2`。

**起 Product Web（聚合器）实例（Listing 6-47）：**

```bash
(base) binildass-MacBook-Pro:02-ProductWeb binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-03/ch06/ch06-03/02-
ProductWeb
(base) binildass-MacBook-Pro:02-ProductWeb binil$ sh run.sh
```

```
 :: Spring Boot ::                (v3.2.0)
2022-05-22 10:41:45 INFO  org.springframework.boot.
StartupInfoLogger.logStarting:55 - Starting EcomProductWeb...
2022-05-22 10:41:45 DEBUG org.springframework.boot.
StartupInfoLogger.logStarting:56 - Running with Spring Boot ...
2022-05-22 10:41:45 INFO  org.springframework.boot.
SpringApplication.logStartupProfileInfo:651 - No active ...
2022-05-22 10:41:47 INFO  org.springframework.boot.
StartupInfoLogger.logStarted:61 - Started EcomProductWeb...
```

> [!warning] 时间戳与目录的异常（如实标注）
> 1. 这里的日志时间是 **`2022-05-22`**，而本章其他 listing 都是 2023–2024 年。这段显然来自一次更早的录制。
> 2. Listing 6-47 的 `pwd` 是 **`.../docker-03/ch06/ch06-03/02-ProductWeb`**，而本节前面 Listing 6-43 的 `pwd` 是 **`.../docker-04/Code/ch06/ch06-03/02-ProductWeb`**。**同一个例子出现了两个不同的路径**（`docker-03` vs `docker-04/Code`），属原文不一致。

**聚合器超时实测（Listing 6-48 + p293-p294 的日志）：**

```
2022-05-22 10:41:57 INFO  com.acme.ecom.product.controller.
ProductRestController.getAllProducts:71 - Start
2022-05-22 10:41:57 INFO  com.acme.ecom.product.controller.
ProductRestController.getAllProducts:72 - Thread :
Thread[http-nio- 8080-exec-5,5,main]
2022-05-22 10:41:59 DEBUG com.acme.ecom.product.KafkaConfig.
lambda$replyKafkaTemplate$0:129 - list.size() : 1;
timeout : false
2022-05-22 10:42:00 DEBUG com.acme.ecom.product.KafkaConfig.
lambda$replyKafkaTemplate$0:129 - list.size() : 2;
timeout : false
2022-05-22 10:42:03 DEBUG com.acme.ecom.product.KafkaConfig.
lambda$replyKafkaTemplate$0:129 - list.size() : 2;
timeout : true
2022-05-22 10:42:03 DEBUG com.acme.ecom.product.controller.
ProductRestController.getAllProducts:83 - Reply success ...
2022-05-22 10:42:03 INFO  com.acme.ecom.product.controller.
ProductRestController.getAllProducts:84 - Thread :
Thread[http-nio- 8080-exec-5,5,main]
```

> [!note] 精确定量解读这条时间线
> | 时刻 | 事件 | 解读 |
> |---|---|---|
> | `10:41:57` | 请求进入 controller | HTTP 线程 `http-nio-8080-exec-5` |
> | `10:41:59`（+2s） | `list.size() : 1; timeout : false` | **实例 1（sleep 2s）** 到达 |
> | `10:42:00`（+3s） | `list.size() : 2; timeout : false` | **实例 3（sleep 3s）** 到达 |
> | `10:42:03`（+6s） | `list.size() : 2; timeout : true` | **超时（6s）触发**，`timeout=true` → 释放部分结果 |
> | `10:42:03` | `Reply success ...` | 只聚合到 **2 个** provider 的结果 |
>
> **实例 2（sleep 10s）永远不会在这个 6 秒的窗口里到达** —— 这正是作者故意设的局。

> [!note] 对照配置（原文 p294 明确回指）
> 三个 Product Server 实例的 sleeptimeout 分别为：
> ```
> -Dcom.acme.ecom.product.kafka.client.productlistener.sleeptimeout=2
> -Dcom.acme.ecom.product.kafka.client.productlistener.sleeptimeout=10
> -Dcom.acme.ecom.product.kafka.client.productlistener.sleeptimeout=3
> ```
> Product Web 侧配的是 `product.topic.reply.aggregatingTimeout: 6` → **它只会收到实例 1 与实例 3 的响应**。

> [!warning] 原文引用错误
> p294 说 "Now, referring to **Listing 6-30**, you have configured the following in the Product Web microservice so that it will time out in six seconds" —— **`product.topic.reply.aggregatingTimeout: 6` 实际出现在 Listing 6-39**（Listing 6-30 是 ch06-02 的 Product Web run1.sh）。Listings 6-39 与 6-46 之间的交叉引用编号在原文有多处错位。

##### 6.4.5 Testing the Microservice（p294）

- 访问 **http://localhost:8080/product.html**

> [!info] 建议复习原书图表：第 295 页 - 图 6-6 Testing the microservices, showing results from two of the three service providers
> 核心结论：**本例用三个同类型 Product Server 实例而不是三种不同微服务类型，所以它们全都回复相同内容**。**由于 Listing 6-45 里给其中一个实例设了 `sleeptimeout=10`，而 Product Web 的 `aggregatingTimeout: 6`，`AggregatingReplyingKafkaTemplate` 就不会等这个实例的响应**。
> **又因为代码没有做任何过滤、去重或类似转换，你会看到来自两个 Product Server 实例的响应里出现重复的行项（duplicated line items）。**

**改变测试条件：把聚合超时调大（Listing 6-49）：**

```properties
product.topic.reply.numProviders: 3
product.topic.reply.aggregatingTimeout: 15
```

- **你增大聚合超时，以确保能在超时前收到全部三个 Product Server 实例的响应**（三个实例的 sleep 分别是 2 / 10 / 3 秒，**15 秒足够**）。
- **Product Server 微服务没有做任何改动，所以你可以用正在运行的同一批实例重复测试**；**但你需要重新构建并重新运行 Product Web 微服务**（Listing 6-50）。

```bash
(base) binildass-MacBook-Pro:02-ProductWeb binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-03/ch06/ch06-03/02-
ProductWeb
(base) binildass-MacBook-Pro:02-ProductWeb binil$ sh make.sh
(base) binildass-MacBook-Pro:02-ProductWeb binil$ sh run.sh
 :: Spring Boot ::                (v3.2.0)
2022-05-22 10:53:48 INFO  org.springframework.boot.
StartupInfoLogger.logStarting:55 - Starting EcomProductWeb...
2022-05-22 10:53:48 DEBUG org.springframework.boot.
StartupInfoLogger.logStarting:56 - Running with Spring Boot ...
2022-05-22 10:53:48 INFO  org.springframework.boot.
SpringApplication.logStartupProfileInfo:651 - No active ...
2022-05-22 10:53:50 INFO  org.springframework.boot.
StartupInfoLogger.logStarted:61 - Started EcomProductWeb...
2022-05-22 10:54:02 INFO  com.acme.ecom.product.controller.
ProductRestController.getAllProducts:71 - Start
2022-05-22 10:54:02 INFO  com.acme.ecom.product.controller.
ProductRestController.getAllProducts:72 - Thread :
Thread[http-nio- 8080-exec-5,5,main]
2022-05-22 10:54:04 DEBUG com.acme.ecom.product.KafkaConfig.
lambda$replyKafkaTemplate$0:129 - list.size() : 1;
timeout : false
2022-05-22 10:54:05 DEBUG com.acme.ecom.product.KafkaConfig.
lambda$replyKafkaTemplate$0:129 - list.size() : 2;
timeout : false
2022-05-22 10:54:12 DEBUG com.acme.ecom.product.KafkaConfig.
lambda$replyKafkaTemplate$0:129 - list.size() : 3;
timeout : false
2022-05-22 10:54:12 DEBUG com.acme.ecom.product.controller.
ProductRestController.getAllProducts:83 - Reply success ...
2022-05-22 10:54:12 INFO  com.acme.ecom.product.controller.
ProductRestController.getAllProducts:84 - Thread :
Thread[http-nio- 8080-exec-5,5,main]
```

> [!info] 建议复习原书图表：第 300 页 - 图 6-8 Testing the microservices, showing results from all the service providers
> 核心结论：**15 秒超时下，三个 provider 的响应在 `10:54:04`（+2s）、`10:54:05`（+3s）、`10:54:12`（+10s）全部到齐，`list.size(): 3` 且 `timeout : false`** —— **因为收到了全部预期实例，你在第三次投递回调就终止了等待，根本没等到超时**（原文原话："you can terminate waiting at the **third delivery call**"）。
>
> **两种情形对照表：**
>
> | | `aggregatingTimeout: 6` | `aggregatingTimeout: 15` |
> |---|---|---|
> | 释放策略最后一次调用 | `list.size() : 2; timeout : **true**` | `list.size() : 3; timeout : **false**` |
> | 原因 | 超时被迫释放部分结果 | 收满 3 份（`== numProviders`）即释放 |
> | 结果 | **只有 2 个 provider 的数据（且有重复行项）** | **3 个 provider 的数据** |

> [!info] 建议复习原书图表：第 297 页 - 图 6-7 Booking aggregator connected to third-party inventory providers
> 核心结论：**这才是 Aggregator 模式的真实业务形态** —— 一个 Booking aggregator 同时连到多个**第三方库存提供方**（而非同种微服务的多个实例），把它们的报价/库存聚合后返回。这解释了 6.4.2 里"本例刻意用同种实例的简化"。

#### 6.5 Summary（p301）

> [!note] 本章小结（原文全部内容）
> - **从第 1 章最简单的那个微服务起步，你已经走了很长一段路，理解了微服务架构的多种变体**。
> - **你尝试并测试了许多并发模式与集成模式，搭配熟悉的 SQL 与 NoSQL 数据库**。
> - **这些章节里的例子可以被抽取出来当作模板，并按你的日常生产用例做修改**。
> - **舞台已经搭好，可以开始下一段旅程 —— Containers（容器），由下一章覆盖。**

---

### Chapter 7 Introducing Docker（p302）

> [!abstract] 本章开场（原文要点重构）
> - **资源与时间的共享并不新鲜，一般认为起源于 1960 年代末到 1970 年代初的 IBM 大型机时代**。
> - **虚拟化使得组织与个人无需拥有一台计算机就能使用计算资源**。**单台服务器的容量大到绝大多数通用工作负载根本无法有效利用它**，所以**在大量应用与用户之间共享使用是合理的**。目标是**提升用户效率与共享的昂贵计算资源的效率**，**这为虚拟化铺平了道路**。
> - **容器是一种操作系统虚拟化（operating system virtualization）**。**容器没有或只有精简的操作系统镜像，但大量复用宿主操作系统**。有一组特性让容器很有吸引力，**尤其在部署基于微服务的应用时** —— 本章就来探索它们。

> [!tip] 本章自述覆盖的五个主题（p302）
> 1. Virtualization in general
> 2. Introduction to containers
> 3. Docker in detail
> 4. **在没有本地 Java 安装的情况下编译、打包并运行一个 Java 应用**
> 5. 运行你的第一个 Java 容器

#### 7.1 Different Types of Virtualization（p303）

> [!note] 本节路线
> 讨论从**传统的应用部署模式**开始，然后转向**各种虚拟化方式**，好让你**体会到容器相比同类虚拟化方法所提供的一些优势**。

> [!info] 建议复习原书图表：第 303 页 - 图 7-1 Traditional vs. VMs vs. containers
> 核心结论：三张并排的架构栈 —— **传统物理机（App 直接跑在 OS 上，多台服务器）→ 虚拟机（Hypervisor 之上多个 Guest OS）→ 容器（Container Engine 之上直接跑 App，共享宿主 OS）**。**越往右，被"复制"的冗余层越少**。

##### 7.1.1 Traditional Deployment（p303）

- 在传统/经典的应用部署模式下，**组织使用物理服务器**。**每当业务需要一个新应用，IT 部门就买一台新服务器**。
- **很多时候没人知道新应用的性能需求**，而**为了给未来业务量增长留出足够余量（headroom），IT 部门会超额采购**。**他们靠猜（guesswork）来决定要买的服务器型号与规格**。

**典型的应用软件供给（provisioning）生命周期 7 步：**

1. 在数据中心里把物理服务器准备好
2. 安装或使用一个已有的操作系统
3. 安装你的应用软件所需的**任何额外工具**
4. 安装你的软件所需的**任何依赖**
5. 运行你的软件
6. 下线你的应用
7. 重新利用（repurpose）或回收服务器硬件

> [!note] 过渡到虚拟化
> **一个更好地利用资本支出（capital expenses）的方式是使用虚拟化** —— 下面接着讲。

##### 7.1.2 Virtualization（p304）

- **当 VMware, Inc. 带来虚拟机（VM）概念后，IT 部门不再需要在每次需要新应用时采购一台新的、超规格的服务器**。**相反，IT 可以在那些闲置有余量的现有服务器上跑新应用**。
- **虚拟化允许 IT 在单台物理服务器上运行多个 VM**。**每个 VM 都包含一个操作系统的完整副本、应用程序、必要的二进制文件与库**。
- **虚拟化栈中的核心组件是 hypervisor，也称 Virtual Machine Monitor (VMM)**。**它在宿主计算机上创建一个虚拟平台，多个 guest OS 在其之上被执行和监控**。这些操作系统**可以是同一 OS 的不同实例，也可以是不同的 OS**，它们**共享同一台宿主提供的硬件资源**。

**Hypervisor 的两类分类：**

| 类型 | 名称 | 运行位置 | 例子 |
|---|---|---|---|
| **Type 1** | native / bare metal（裸金属） | **直接运行在宿主的硬件上**来控制硬件并监控 guest OS；**guest OS 跑在 hypervisor 之上的另一层** | **Oracle VM、Microsoft Hyper-V、VMWare ESX、Xen** |
| **Type 2** | hosted（托管） | **运行在一个传统 OS 内部**；**在宿主 OS 之上增加一层独立的软件层，guest OS 变成硬件之上的第三层软件** | **Oracle VM VirtualBox、VMWare Server 与 Workstation、Microsoft Virtual PC、KVM、QEMU、Parallels** |

> [!warning] ★ 虚拟化的主要缺陷（原文 p305 明确列举）
> **每个 VM 都需要自己专用的操作系统，这是一个重大缺陷（major flaw）**：
> - **每个 OS 都消耗 CPU、RAM 及其他资源**；
> - **每个 OS 都需要授权（licensing）、打补丁与监控**。
>
> 其他挑战（原文列出四条）：
> 1. **操作系统镜像很重（heavyweight）—— 以 GB 计**；
> 2. **启动过程慢（slow-to-boot-up）**；
> 3. **应用不可移植（not portable）**；
> 4. **拉起一台虚拟机可能要 1–2 分钟**。
>
> **Docker Container 于 2013 年被引入，正是为了解决这些缺陷。**

##### 7.1.3 Containers（p306）

> [!note] 容器相对于 VM 的收益（原文要点）
> - **容器使用操作系统级虚拟化（OS level virtualization）**，**不需要自己完整的 OS**；**单台宿主上的所有容器共享宿主的 OS**。
> - 这**释放了大量系统资源（CPU、RAM、存储）**，**降低潜在的授权成本**，**减少 OS 打补丁与其他维护的开销**。
> - **OS 层的容器抽象把代码与依赖打包在一起**。
> - **容器启动快、极度可移植（ultra-portable）**；**非常轻量，可以在几秒或几毫秒内拉起**。
> - **容器工作负载可以从笔记本搬到云上，再搬到你数据中心的 VM 或裸金属上，快速而容易**。

#### 7.2 Containers in Detail（p306）

##### 7.2.1 History of Containers（p306）

> [!note] 容器技术年表（务必按时间线记住）
> | 时间 | 事件 |
> |---|---|
> | **约 2000 年** | **Jails** —— 容器技术的早期实现，被加入 **FreeBSD** |
> | **次年（约 2001）** | **Linux VServer 项目**让"在单个机器上运行多个通用 Linux 服务器"成为现实；把 userspace 环境切分成不同单元，称为 **Virtual Private Servers (VPS)**，**每个 VPS 对其中运行的进程来说看起来和感觉上都像一台真实的服务器** |
> | **2006 年** | 提出 **"Generic Process Containers"**，后**改名为 Cgroups（Control Groups）**；**允许把进程分组，并确保每组都分到内存、CPU 与磁盘 I/O 的份额，同时防止任何一个容器独占这些资源** |
> | **（同期）** | 引入 **Kernel namespaces** 的概念，**把它与 user namespaces 分开**。**User namespaces 允许一个进程拥有自己的一组用户，并允许进程在容器内拥有 root 权限但容器外没有** |
> | **2008 年** | **IBM 创建 Linux Containers Project (LXC)** |
> | **2014 年** | **LXC 1.0 发布** |
> | **2013 年** | **Docker Container 被引入**（见 7.1.2） |
> | **2015 年 6 月** | **Docker 公司把 Docker 开源给 OCI（Open Container Initiative）**，**由 Linux Foundation 主持** |

> [!note] 两个新特性（LXC 相关）
> | 特性 | 说明 |
> |---|---|
> | **Seccomp** | **一个用于限制某个 task 可以使用哪些系统调用（system calls）的 Linux 内核特性**。**这让一个未被充分利用的 CPU 可以被租给不受信任的 guest，而不用担心它们滥用其他资源** —— **非常适合容器用例** |
> | **SELinux** | **有一套访问控制 schema，用于"给进程、文件与设备打标签，并定义有标签的进程如何与有标签的进程、文件、设备交互"**。**Linux 容器作为一组进程，很适合用 SELinux 加固** —— 又一个映射到容器用例的想法 |

> [!note] Docker 与 LXC 的关系（原文原话）
> **Docker 在以上所有这些特性之上增量式地构建，并把 LXC userspace 工具包装起来，让开发者更容易使用。** **Docker 最初使用 LXC 驱动，后来迁移到 libcontainer，后者现已更名为 runc。**

##### 7.2.2 Container Internals（p307）

> [!note] namespace 是怎么做到隔离的（原文完整论证）
> - **namespace 是一个内核级特性**。**操作系统的这个功能允许在进程之间共享网络与磁盘等全局资源**。
> - **当全局资源被包进 namespace 之后，它们就只对那些运行在同一个 namespace 里的进程可见**。
> - 举例：**当你拿到一块磁盘并把它放进某个 namespace，运行在另一个 namespace 里的进程就看不到也访问不了它**。类似地，**一个 namespace 里的进程无法访问分配给另一个 namespace 的内存**，以此类推。
> - 当然，**namespace A 里的进程也看不到或与 namespace B 里的进程通信**。
> - **通过这种方式，全局资源得以被虚拟化与隔离**。
> - **Docker 就是这样工作的 —— 每个 Docker 容器运行在自己的 namespace 里，但与其他所有容器使用同一个内核**。
> - **隔离之所以发生，是因为内核知道该进程被分配到了哪个 namespace**；**在一次 API 调用期间，内核确保该进程只能访问它自己 namespace 内的资源**。

##### 7.2.3 Virtualization vs. Containerization（p308）

> [!info] 建议复习原书图表：第 308 页 - 图 7-2 VMs vs. containers
> 核心结论：**虚拟化里 VM manager 接管 CPU ring 0（较新的 CPU 里也叫 "root mode"），并拦截 guest OS 发出的所有特权调用，制造出"guest OS 拥有自己硬件"的假象**。**因此虚拟化允许你在同一套底层硬件上运行两个完全不同的 OS**。**每个 guest OS 都要经历 bootstrap、内核加载等过程**。**guest OS 无法完全访问宿主 OS 或其他 guest OS，因此搞不坏系统 —— 这提供了更紧密的安全性（tighter security）**。

> [!warning] ★ 容器 vs 虚拟化最关键的一条区别
> **你可以在虚拟化硬件上运行多个（不同的）OS，但你不能在容器里像虚拟化那样运行完全不同的 OS。**
> **不过，你可以运行不同的 Linux 发行版（distros），因为它们共享同一个内核。** 这意味着：**既然容器与宿主共享同一个内核，你就可以在 Ubuntu 宿主上运行一个 Arch 镜像。**

**为什么能这样 —— syscall 的视角（原文完整解释）：**

- **系统调用（system call，常缩写为 syscall）是一个程序向其所运行的操作系统的内核请求服务的编程化方式**。
- 这可能包括**与硬件相关的服务**（例如**访问硬盘驱动器**或**访问设备的 I/O 端口**）、**创建与执行新进程**、以及**与进程调度等内核整体服务的通信**。
- **syscall 提供了进程与操作系统之间的一个必要接口**。
- **容器可以访问宿主的内核。既然内核是唯一与硬件通信的部分，那么只要你的 OS 使用的是"好的 syscall"，你就可以在容器里运行任何 Linux 发行版。**
- **同理，你不能在容器里跑 Windows，因为它不使用相同的 syscall。**

#### 7.3 Docker Concepts（p310）

##### 7.3.1 Layered Filesystems（p310）

> [!note] 术语一条链（由下往上）
> | 概念 | 说明 |
> |---|---|
> | **aufs** | **advanced multi-layered unification filesystem 的缩写**，**实现了 Unionfs** —— **Linux 文件系统的一种 union mount** |
> | **Unionfs** | **面向 Linux、FreeBSD 与 NetBSD 的文件系统服务**，**为其他文件系统实现 union mount**。**它允许若干独立文件系统（称为 branch）的文件与目录被透明地叠加（overlaid），形成一个单一连贯的文件系统**。**若干 Linux 发行版已选择 aufs 作为 UnionFS 的替代品** |
> | **Union mount** | **一种允许同时挂载多个文件系统并让它们呈现为一个文件系统的挂载方式**。**union mount 把这些文件系统一个叠在另一个之上，结果文件系统可能包含底层任一或全部文件系统中的文件与子目录** |
> | **image（镜像）** | **在 Docker 词汇里，这些文件系统中的每一个都称为一个 image** |

##### 7.3.2 Docker Images（p310）

> [!info] 建议复习原书图表：第 311 页 - 图 7-3 Docker bootfs
> 核心结论：**镜像的底部是一个 boot filesystem（bootfs），它类似于典型的 Linux/UNIX 启动文件系统**。
> **当一个容器被 boot 起来时，它被移入内存，然后 boot 文件系统被卸载（unmounted），以释放 initrd 磁盘镜像所占用的 RAM**。
> **到目前为止这与典型的 Linux 虚拟化栈很像。而 Docker 用户可能永远不会与 boot filesystem 打交道。**

> [!info] 建议复习原书图表：第 312 页 - 图 7-4 Docker images / 第 313 页 - 图 7-5 Docker images sharing layers
> 核心结论（原文 p313）：
> - **在传统 Linux 启动中，根文件系统先以只读方式挂载，然后在启动完成并做完完整性检查之后切换为读写模式**。
> - **而在 Docker 世界里，根文件系统保持只读模式，Docker 利用 union mount 在根文件系统之上叠加更多的只读文件系统**。
> - **共享这些公共部分提供了存储与运行时效率。**
> - ★**算给你看**：**如果你有一个 1GB 的容器镜像并采用传统 VM 方式，你需要 1GB × 你想要的 VM 数量。由于 Docker 在所有容器之间共享这 1GB 的绝大部分，如果你有 1000 个容器，你可能仍然只需要略多于 1GB 的空间来容纳所有这 1000 个容器（假设它们都跑同一个 OS 镜像）。**

> [!info] 建议复习原书图表：第 314 页 - 图 7-6 Anatomy of a Docker image
> 核心结论：**镜像 = bootfs + 一串只读镜像层（rootfs 及其上叠加的只读层）**，这就是"解剖图"要展示的分层结构。

##### 7.3.3 Docker Images vs. Containers（p314）

> [!note] 一句话定义
> **Docker 镜像（images）是用来构建容器的只读模板。容器（containers）是由这些模板创建出来的已部署实例。镜像与容器紧密相关，并且是驱动 Docker 软件平台的 essentials（核心要素）。**

> [!info] 建议复习原书图表：第 315 页 - 图 7-7 Docker containers sharing image layers / 图 7-8 Docker container isolation / 第 316 页 - 图 7-9 Docker container write layer / 第 317 页 - 图 7-10 The process of a Docker container write、图 7-11 The process of a Docker container copy on write / 第 318 页 - 图 7-12 The process of a Docker container commit
> 核心结论（原文 p318 一段）：
> **Docker 从这堆镜像之上构建，并在顶部加上读写层。图 7-11 展示向容器中添加数据的过程。一旦你做了修改并用 Docker 提交（commit），Docker 就创建一个新镜像。这个镜像只包含与基础镜像的差异部分。当你想运行这个新镜像时，你可以对那个容器做修改（见图 7-12）。**
>
> 三个必须记住的机制：
> 1. **容器 = 镜像栈 + 顶部一个读写层（read-write layer）**
> 2. **Copy-on-write（写时复制）**：要改底层只读文件，先复制到读写层再改
> 3. **`docker commit` 生成的新镜像只包含与 base 的差异（differences）**

##### 7.3.4 Docker Registry（p318）

> [!note] Registry 的用途
> （原文 p318 页首承接上一页的开发环境话题）**一旦你构建好了镜像，你既可以在构建它的那台机器上运行它，也可以把镜像 push（上传）到一个 registry，随后 pull（下载）到同一台机器或另一台机器上再运行。**

> [!info] 建议复习原书图表：第 319 页 - 图 7-13 The Docker Registry
> 核心结论：**Registry 是镜像的集散地**；**Docker Hub 是公共 registry 的一个例子**。

| 概念 | 说明 |
|---|---|
| **私有 registry** | **可以用多种方式搭建，例如在 JFrog Bintray 上搭一个私有 Docker Registry** |
| **远端仓库（remote repositories）** | **充当一个缓存代理（caching proxies），代理位于远端站点的 Docker Registry（如 Docker Hub 或 JFrog Bintray）**。**镜像按各种控制缓存与代理行为的配置参数在远端 Docker Registry 中存储与更新** |
| **JFrog Artifactory（中介）** | **像 JFrog Artifactory 这样的开发环境工具可以充当开发者机器与远端 Docker Registry 之间的中介**。**因为它们完整实现了 Docker Registry API 规范，所以能代理任何公共或私有 Docker Registry（Docker Hub、JFrog Bintray 或其他私有 Registry）** |

> [!note] Artifactory 缓存机制（原文 p320 完整描述）
> 1. **当开发者机器首次请求某个镜像时，镜像被下载，在此过程中 Artifactory 可以把它存入本地缓存**；
> 2. **收到后续对该镜像的请求时，Artifactory 会对它执行一次智能校验和搜索（smart checksum search）**；
> 3. **如果该镜像已经被下载并且本地缓存里可用，就提供本地缓存的那份副本**；
> 4. 这样，**每个镜像只被下载一次，并对组织内所有其他开发者本地可用**；
> 5. 收益：**既减少网络流量，又有效地把你与网络及远端 Docker Registry 的问题隔离开，从而为你提供持续、可靠、一致的（远端）Docker 镜像访问能力。**

#### 7.4 Hello World Tomcat in Docker（p320）

> [!tip] 前置条件（原文明确）
> - 作者假设**你宿主上已经有一个运行中的 Docker Daemon**。
> - 若没有，**参见 Appendix E 在你的 Mac 机器上（不装 Docker Desktop）搭建 Docker Daemon**。**如果你机器上任一 OS 装了 Docker Desktop，那也可以。**
> - 本节通过"跑一个 Docker Hello World"来边做边学。

##### 7.4.1 Run Tomcat Container（p321）

**Step 1：启动单节点 Minikube 集群（Listing 7-1）：**

```bash
(base) binildass-MacBook-Pro:~ binil$ pwd
/Users/binil
(base) binildass-MacBook-Pro:~ binil$ minikube start
  minikube v1.25.2 on Darwin 12.4
...
  Done! kubectl is now configured to use "minikube" cluster and
"default" namespace by default
(base) binildass-MacBook-Pro:~ binil$
```

> [!note] 真实版本信息
> **minikube v1.25.2 on Darwin 12.4**。

**Step 2：把 Minikube 环境变量设进工作终端（Listing 7-2）：**

```bash
(base) binildass-MacBook-Pro:~ binil$ eval $(minikube
docker-env)
(base) binildass-MacBook-Pro:~ binil$
```

> [!note] ★ 这两行是全书 Docker 例子的基石（原文 p321-p322 完整解释）
> - **这把 Docker client 指向 Minikube 的 Docker 环境**，因为**你用的是 Minikube VM 里的 Docker Daemon**。**本书大多数 Docker 例子都使用这个设置。**
> - **`minikube docker-env` 命令返回一组 Bash 环境变量导出，用来配置你的本地宿主环境以复用 Minikube 实例内部的 Docker Daemon。**
> - **把这些输出通过 `eval` 传给 bash，会让 bash 求值这些被导出的变量并让它们生效。**
> - 效果链：**用 Minikube 的 Docker 实例构建 Docker 镜像 → 把镜像推到 Minikube 的 Docker Registry → Minikube 里的 deployment 使用这个镜像**。
> - **这些变量会帮助你的 Docker CLI（你写 Docker 命令的地方）连接到 Minikube 创建的那个 VM 里的 Docker Daemon。**
>
> **如果你用的是 Docker Desktop 或类似安装里的 Docker Daemon，就不需要做这个环境配置。**

**Step 3：列出容器（Listing 7-3）：**

```bash
(base) binildass-MacBook-Pro:~ binil$ docker ps
CONTAINER ID  IMAGE         COMMAND
CREATED        STATUS        PORTS   NAMES
24eea7cbd5b2  e1482a24335a  "/dashboard --insecu..."
5 minutes ago  Up 5 minutes          k8s_kubernetes-
c091fe0efebc  6e38f40d628d  "/storage-provisioner"
 5 minutes ago  Up 5 minutes          k8s_storage-
...
(base) binildass-MacBook-Pro:~ binil$ docker ps
```

> [!note] `docker ps` 列出的字段（原文逐项解释）
> **Docker client 会列出一张表，包含：容器 ID（一个唯一 ID，你可以在其他命令里用它来引用该容器）、创建日期、启动容器所用的命令、状态、暴露的端口、以及一个名字。**
> **名字可以由你指定，也可以由 Docker 挑一个任意名字。**

**Step 4：`docker run` 语法：**

```bash
docker run [OPTIONS] IMAGE [COMMAND] [ARG...]
```

**Step 5：拉起 Tomcat（Listing 7-4，先是下载中状态）：**

```bash
(base) binildass-MacBook-Pro:~ binil$ docker run -it -p
8080:8080 tomcat
Unable to find image 'tomcat:latest' locally
latest: Pulling from library/tomcat
67e8aa6c8bbc: Downloading
[========>                                          ]  9.653MB/54.95MB
627e6c1e1055: Download complete
0670968926f6: Downloading
[=====================================>     ]  8.059MB/10.88MB
5a8b0e20be4b: Downloading
[==>                                                ]  3.226MB/54.58MB
7a93fb438607: Waiting
400f1e54bef0: Waiting
f0b65b53f1a4: Waiting
dc9d1a029c69: Waiting
42a9874765c5: Waiting
52140cf8a5cf: Waiting
```

> [!note] 这张下载进度表本身就是"分层"的证据
> **tomcat:latest 由 10 个层（layer）组成**（`67e8aa6c8bbc` … `52140cf8a5cf`），每层独立下载，大小从 3.226MB 到 54.95MB 不等。

> [!note] 什么是 stdin / stdout / tty（原文 p323 科普）
> - **stdin 与 stdout 是一个进程的输入流与输出流**。
> - **伪终端（pseudo-terminal，又称 tty 或 pts）把用户的"终端"连接到 stdin 与 stdout 流**，通常（但不必然）**通过 bash 之类的 shell**。
> - **"终端"这个词加了引号，因为我们今天其实并不是在同一个意义上使用终端。**

> [!warning] `-it` 到底做了什么（易错点）
> - **`-i` / `--interactive`**：**保持 STDIN 流打开，即使没有 attach**；
> - **`-t` / `--tty`**：**attach 一个 pseudo-tty**。
> - 两者常一起写成 **`-it`**，**它会为容器里运行的进程分配一个 pseudo-tty 控制台**。
> - **`-it` 组合会在容器启动后把命令行 attach 到容器上** —— 这样**你可以在 shell 控制台里看到运行中容器里发生了什么，并在需要时与容器交互**。
> - 原文：**当你以交互模式运行进程时（比如启动一个 bash shell），你会经常把 `-t` 和 `-i` 一起用。就 shell 而言，你的意图是下发命令并读取输出。**

**Step 6：`docker run` 内部到底做了什么（原文 p324 逐步拆解）**

1. **Docker 判断该镜像在你的本地机器上是否可用**；**如果不可用，镜像会从远端仓库被 pull**；
2. **Docker 引擎使用该镜像，并在镜像的层栈之上添加一个可写层**；
3. **随后初始化镜像的名字、ID 与资源限制（如 CPU 与内存）**；
4. **在这个阶段，Docker 还会通过从一个 IP 池中寻找并挂接一个可用 IP 地址来设置容器的 IP 地址**；
5. **执行的最后一步是真正的命令，它作为 `docker run` 命令的最后一个参数传入。**

**Step 7：Tomcat 起来（Listing 7-5）：**

```bash
(base) binildass-MacBook-Pro:~ binil$ docker run -it -p
8080:8080 tomcat
Unable to find image 'tomcat:latest' locally
latest: Pulling from library/tomcat
67e8aa6c8bbc: Pull complete
627e6c1e1055: Pull complete
0670968926f6: Pull complete
5a8b0e20be4b: Pull complete
7a93fb438607: Pull complete
400f1e54bef0: Pull complete
f0b65b53f1a4: Pull complete
dc9d1a029c69: Pull complete
42a9874765c5: Pull complete
52140cf8a5cf: Pull complete
Digest: sha256:fe703c02e16ea7d3e8d7bdf5a0c03957f2d4a313cfa9
ae44878a3ad12e633ccf
Status: Downloaded newer image for tomcat:latest
Using CATALINA_BASE:   /usr/local/tomcat
Using CATALINA_HOME:   /usr/local/tomcat
Using CATALINA_TMPDIR: /usr/local/tomcat/temp
Using JRE_HOME:        /usr/local/openjdk-11
Using CLASSPATH:       /usr/local/tomcat/bin/bootstrap.jar:/
usr/local/tomcat/bin/tomcat-juli.jar
Using CATALINA_OPTS:
...
26-May-2022 14:33:47.952 INFO [main] org.apache.catalina.
startup.Catalina.start Server startup in [100] milliseconds
```

> [!note] 真实环境信息（从日志读出）
> - **Tomcat 镜像摘要**：`sha256:fe703c02e16ea7d3e8d7bdf5a0c03957f2d4a313cfa9ae44878a3ad12e633ccf`
> - **`CATALINA_BASE` / `CATALINA_HOME` = `/usr/local/tomcat`**；`CATALINA_TMPDIR = /usr/local/tomcat/temp`
> - **`JRE_HOME` = `/usr/local/openjdk-11`** → 官方 tomcat 镜像内置 **OpenJDK 11**
> - **启动耗时 `[100] milliseconds`**
>
> 原文补充：**Docker 会从 Docker Hub 上托管的 Tomcat 公共仓库安装 `tomcat:latest` 并运行该软件。Docker 安装并启动 Tomcat 之后，会有一行看起来随机的字符被写到终端 —— 这一串字符就是刚创建出来的那个运行 Tomcat 的容器的唯一标识符。每次你调用 `docker run` 创建一个新容器，这个新容器都会得到这样一个唯一标识符。**

**Step 8：再次列出容器（Listing 7-6）：**

```bash
(base) binildass-MacBook-Pro:~ binil$ docker ps
CONTAINER ID  IMAGE   COMMAND  CREATED  STATUS  PORTS   NAMES
5b621bcd9dd1  tomcat  "catalina.sh run"  About a minute
ago   Up About a minute   0.0.0.0:8080->8080/tcp
priceless_chebyshev
...
(base) binildass-MacBook-Pro:~ binil$
```

> [!note] 端口映射：**`0.0.0.0:8080->8080/tcp`**（宿主的 8080 映射到容器的 8080/tcp），容器被 Docker 自动命名为 **`priceless_chebyshev`**。

**Step 9：拿 Minikube IP（Listing 7-7）：**

```bash
(base) binildass-MacBook-Pro:ch07-01 binil$ minikube ip
192.168.64.5
(base) binildass-MacBook-Pro:ch07-01 binil$
```

**Step 10：用 cURL 访问（Listing 7-8）：**

```bash
(base) binildass-MacBook-Pro:ch07-01 binil$ curl
http://192.168.64.5:8080
HTTP Status 404 – Not Found...
(base) binildass-MacBook-Pro:ch07-01 binil$
```

> [!info] 建议复习原书图表：第 326 页 - 图 7-14 Accessing "No Web App" in a Tomcat container / 图 7-15 Docker Tomcat notice
> 核心结论：**404 是预期结果** —— 官方 tomcat 镜像的 `webapps` 目录里**没有部署任何应用**，所以访问根路径返回 **HTTP Status 404 – Not Found**。

**Step 11：停掉容器（Listing 7-9）：**

```bash
(base) binildass-MacBook-Pro:~ binil$ docker stop 5b62
5b62
(base) binildass-MacBook-Pro:~ binil$
```

> [!warning] `docker stop` 到底保留什么、丢掉什么（原文明确）
> **`5b62` 是 Listing 7-6 里容器 ID 的前四个字符**（Docker **支持用 ID 前缀指代容器**）。
> **这个容器被停掉后，会保留所有设置与文件系统变更（在顶部那个可写层里）。容器里正在运行的所有进程都会被停止，你会丢失内存中的一切。**

**Step 12：再访问会得到连接被拒（Listing 7-10）：**

```bash
(base) binildass-MacBook-Pro:~ binil$ curl
http://192.168.64.5:8080
curl: (7) Failed to connect to 192.168.64.5 port 8080:
Connection refused
(base) binildass-MacBook-Pro:~ binil$
```

#### 7.5 Build and Run Java App without Java（p328）

> [!abstract] 本节目标
> **本节的目的是在你的开发机器上没有 Java SDK 或 Java runtime 的情况下，编译、打包、部署并运行一个 Java 应用。** 怎么做？你已经猜到了 —— **用 Docker**。

##### 7.5.1 Using a Maven Container（p329）

- **你可以把官方 Maven Docker 镜像作为容器运行，并进一步编译、打包、部署 Java 应用。**
- 先按 Listing 7-2 在终端里设好 Minikube 环境变量，然后跑 Docker（Listing 7-11）：

```bash
(base) binildass-MacBook-Pro:~ binil$ docker run --rm -it maven
mvn --version
Unable to find image 'maven:latest' locally
latest: Pulling from library/maven
d5fd17ec1767: Pull complete
...
Status: Downloaded newer image for maven:latest
Apache Maven 3.8.5 (3599d3414f046de2324203b78ddcf9b5e4388aa0)
Maven home: /usr/share/maven
Java version: 17.0.3, vendor: Eclipse Adoptium, runtime:  /opt/
java/openjdk
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "4.19.202", arch: "amd64",
family: "unix"
(base) binildass-MacBook-Pro:~ binil$
```

> [!note] 真实版本 + `--rm` 的作用
> - **Apache Maven 3.8.5**，`Maven home: /usr/share/maven`；
> - **Java 17.0.3，vendor Eclipse Adoptium，runtime /opt/java/openjdk**；
> - **OS: linux 4.19.202, amd64**。
> - **`--rm` 参数会在命令执行完成后删除容器**（不留下 exited 状态的容器）。

##### 7.5.2 Creating a Maven Archetype（p329）

**用 maven 容器生成一个 `maven-archetype-webapp` 类型的 Web 应用项目 ProductWeb（Listing 7-12）：**

```bash
(base) binildass-MacBook-Pro:~ binil$ docker run --rm -it -v
$(pwd):/workfolder -w /workfolder maven mvn archetype:
generate -DgroupId=com.acme.ecom.product -DartifactId=
ProductWeb -DarchetypeArtifactId=maven-archetype-webapp -Dintera
ctiveMode=false
[INFO] Scanning for projects...
Downloaded from central: ...
...
[INFO] ---------------------------------------------------
[INFO] Using following parameters for creating project from Old
(1.x) Archetype: maven-archetype-webapp:1.0
[INFO] ---------------------------------------------------
[INFO] Parameter: basedir, Value: /workfolder
[INFO] Parameter: package, Value: com.acme.ecom.product
[INFO] Parameter: groupId, Value: com.acme.ecom.product
[INFO] Parameter: artifactId, Value: ProductWeb
[INFO] Parameter: packageName, Value: com.acme.ecom.product
[INFO] Parameter: version, Value: 1.0-SNAPSHOT
[INFO] project created from Old (1.x) Archetype in dir:
/workfolder/ProductWeb
[INFO] ---------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ----------------------------------------------------
[INFO] Total time:  02:02 min
[INFO] Finished at: 2022-05-26T14:53:54Z
[INFO] ---------------------------------------------------
(base) binildass-MacBook-Pro:~ binil$
```

> [!note] 两个挂载参数的含义（原文 p331 明确解释）
> - **`-v $(pwd):/workfolder`** —— **把当前目录挂载为容器里的 `/workfolder`**；
> - **`-w /workfolder`** —— **把容器的当前工作目录改为 `/workfolder`**。
> - **当你运行 `-DartifactId=ProductWeb` 命令时，你会得到一个名为 `ProductWeb` 的新目录项目，它被创建在那个已挂载的卷里**；**它在你销毁容器之后仍然保留**，**因为这个被挂载的目录并不在容器内，而是指向宿主机器上的一个文件夹**。

> [!warning] ★ 这里有个坑（原文明确点出，"There is a catch here"）
> **如果你用的是 Docker Desktop 或类似的 Docker Daemon，你会发现新项目创建在宿主机器的 `ProductWeb` 文件夹里。然而，本例用的是 Minikube 内部的 Docker Daemon，所以要看到这个新建的项目，你需要到托管 minikube 的那台虚拟机里面去看。**

**登录 Minikube VM 去找（Listing 7-13）：**

```bash
(base) binildass-MacBook-Pro:~ binil$ pwd
/Users/binil
(base) binildass-MacBook-Pro:~ binil$ minikube ssh
                         _             _
            _         _ ( )           ( )
  ___ ___  (_)  ___  (_)| |/')  _   _ | |_      __
/' _ ` _ `\| |/' _ `\| || , <  ( ) ( )| '_`\  /'__`\
| ( ) ( ) || || ( ) || || |\`\ | (_) || |_) )(  ___/
(_) (_) (_)(_)(_) (_)(_)(_) (_)`\___/'(_,__/'`\____)
$ cd /Users/binil/binil/code/mac/mybooks/docker-03/ch07/ch07-01
$ ls
ProductWeb
$ cd ProductWeb/
$ ls
pom.xml  src
$

(base) binildass-MacBook-Pro:~ binil$ tree ProductWeb/
ProductWeb/
├── pom.xml
└── src
    └── main
        ├── resources
        └── webapp
            ├── WEB-INF
            │   └── web.xml
            └── index.jsp
5 directories, 3 files
(base) binildass-MacBook-Pro:~ binil$
```

> [!note] 注意
> **在 Minikube 宿主机内部，它位于 `/Users/binil/binil/code/mac/mybooks/docker-03/ch07/ch07-01` 文件夹里，因为那是当前工作文件夹（假设那就是你的工作文件夹）。你可能需要按自己机器上的路径做调整，因为本例可以从任意文件夹构建和运行。**

##### 7.5.3 Build and Package Using Maven Container（p332）

```bash
(base) binildass-MacBook-Pro:~ binil$ docker run
--rm -it -v $(pwd)/ProductWeb:/DockerHostProductWeb -w /
DockerHostProductWeb maven:3.8.5-jdk-11 mvn clean package
[INFO] Scanning for projects...
[INFO]
[INFO] ---------< com.acme.ecom.product:ProductWeb01 >----
[INFO] Building ProductWeb Maven Webapp 1.0-SNAPSHOT
[INFO] --------------------------------[ war ]------------
Downloading from central: https://repo.maven.apache.org/
maven2/...
...
[INFO] Packaging webapp
[INFO] Assembling webapp [ProductWeb01] in [/DockerHost
ProductWeb/target/ProductWeb]
[INFO] Processing war project
[INFO] Copying webapp resources [/DockerHostProductWeb/src/
main/webapp]
[INFO] Webapp assembled in [13 msecs]
[INFO] Building war: /DockerHostProductWeb/target/
ProductWeb.war
[INFO] WEB-INF/web.xml already added, skipping
[INFO] ---------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] --------------------------------------------------
[INFO] Total time:  02:07 min
[INFO] Finished at: 2022-05-26T17:17:19Z
[INFO] --------------------------------------------------
(base) binildass-MacBook-Pro:~ binil$
```

> [!note] 参数解读
> - **`-v $(pwd)/ProductWeb:/DockerHostProductWeb`** —— **把 `.../ch07/ch07-01/ProductWeb` 路径挂载为容器的 `DockerHostProductWeb`**；
> - **`-w /DockerHostProductWeb`** —— **把 `DockerHostProductWeb` 设为当前工作目录，Maven 容器在该目录执行命令**；
> - **这次用的是 `maven:3.8.5-jdk-11`**（指定了版本，而不是前面的 `maven:latest`）。
> - **命令会在你的项目位置创建 `target` 目录，里面应包含你的构建产物。**

**构建后的目录树（Listing 7-15）：**

```
(base) binildass-MacBook-Pro:~ binil$ tree ProductWeb/
ProductWeb/
├── pom.xml
├── src
│   └── main
│       ├── resources
│       └── webapp
│           ├── WEB-INF
│           │   └── web.xml
│           └── index.jsp
└── target
    ├── ProductWeb
    │   ├── META-INF
    │   ├── WEB-INF
    │   │   ├── classes
    │   │   └── web.xml
    │   └── index.jsp
    ├── ProductWeb.war
    ├── classes
    └── maven-archiver
        └── pom.properties
12 directories, 7 files
(base) binildass-MacBook-Pro:~ binil$
```

> [!warning] artifactId 前后不一致
> Listing 7-14 的构建日志里写的是 **`---------< com.acme.ecom.product:ProductWeb01 >----`**、**`Assembling webapp [ProductWeb01]`**，而 Listing 7-12 创建项目时用的是 **`-DartifactId=ProductWeb`**，生成的 war 也是 **`ProductWeb.war`**。**`ProductWeb01` 与 `ProductWeb` 两个名字在原文里混用**，如实标注。

##### 7.5.4 Deploy Webapp Using Maven Container（p335）

> [!note] Tomcat 部署约定（重要）
> **你可以简单地把你的应用构建产物加到 Tomcat 的 `webapps` 目录里（对官方 Docker 镜像而言是 `/usr/local/tomcat/webapps`）来部署你的应用。**
> **Tomcat 会根据加到 `webapps` 目录里的构建名称，把这个应用映射到特定的路由**：
> - 如果你把 `ProductWeb.war` 作为 **`product-web.war`** 加进去，你可以通过 Tomcat URL 的 **`/product-web`** 路径访问它；
> - **如果你希望你的应用不带任何额外路径就被部署，你必须使用一个名为 `ROOT` 的制品。**

```bash
(base) binildass-MacBook-Pro:~ binil$ docker run -it -p
8080:8080 -v $(pwd)/ProductWeb/target/ProductWeb.war:/usr/
local/tomcat/webapps/productapp.war tomcat
Using CATALINA_BASE:   /usr/local/tomcat
Using CATALINA_HOME:   /usr/local/tomcat
Using CATALINA_TMPDIR: /usr/local/tomcat/temp
Using JRE_HOME:        /usr/local/openjdk-11
Using CLASSPATH:       /usr/local/tomcat/bin/bootstrap.jar:/
usr/local/tomcat/bin/tomcat-juli.jar
Using CATALINA_OPTS:
...
26-May-2022 17:41:34.052 INFO [main] org.apache.catalina.
startup.HostConfig.deployWAR Deploying web application archive
[/usr/local/tomcat/webapps/productapp.war]
26-May-2022 17:41:34.307 INFO [main] org.apache.catalina.
startup.HostConfig.deployWAR Deployment of web application
archive [/usr/local/tomcat/webapps/productapp.war] has finished
in [255] ms
26-May-2022 17:41:34.310 INFO [main] org.apache.coyote.
AbstractProtocol.start Starting ProtocolHandler ["http-nio- 8080"]
26-May-2022 17:41:34.329 INFO [main] org.apache.catalina.
startup.Catalina.start Server startup in [339] milliseconds
```

> [!info] 建议复习原书图表：第 336 页 - 图 7-16 Access a web app in the Tomcat container
> 核心结论：**通过 `-v` 把宿主上构建好的 war 挂进容器内的 `/usr/local/tomcat/webapps/productapp.war`，Tomcat 启动时自动 deployWAR** —— **不需要重新打镜像就能换应用**。
> 原文提醒：**注意 `192.168.64.5` 是 Minikube 的 IP。**

**用 cURL 验证（Listing 7-17）：**

```bash
(base) binildass-MacBook-Pro:~ binil$ curl
http://192.168.64.5:8080/productapp/
<html>
<body>
<h2>Hello World!</h2>
</body>
</html>
(base) binildass-MacBook-Pro:~ binil$
```

**停掉容器（Listing 7-18）：**

```bash
(base) binildass-MacBook-Pro:~ binil$ docker ps
CONTAINER
ID   IMAGE    COMMAND             CREATED         STATUS
PORTS                           NAMES
a198aabd9464   tomcat  "catalina.sh run"   8 minutes ago
Up 8 minutes   0.0.0.0:8080->8080/tcp   happy_gould
..
(base) binildass-MacBook-Pro:~ binil$ docker stop a198
a198
(base) binildass-MacBook-Pro:~ binil$
```

> [!note] 本节小结
> **这是一个简单的例子，用来演示你甚至可以在宿主机器上没有安装 Java 的情况下，构建、打包、部署并运行一个 Java 应用！** 下一节进入下一个概念 —— **Docker Compose**。

#### 7.6 Build and Run Java App with Docker Compose（p337）

> [!tip] 本节定位
> **目标是用 Docker Compose 来编译、打包、部署并运行一个 Java 应用。**（**Docker Compose 的更多细节与例子会放在后面的章节**；这里跑这个例子只是为了把讨论补齐。）

##### 7.6.1 Using Docker Compose（p338）

- 源码在 **`ch07\ch07-01`**。参见 **Appendix E** 确认你已安装 Docker Compose。

**docker-compose.yml（Listing 7-19）：**

```yaml
version: '2'
services:
    web:
        image: tomcat
        ports:
            - "8080:8080"
        volumes:
            - ./ProductWeb/target/ProductWeb.war:
                 /usr/local/tomcat/webapps/ROOT.war
            - ./ProductWeb/target/ProductWeb:
                 /usr/local/tomcat/webapps/ROOT
```

> [!note] 为什么挂两个卷 + 为什么叫 ROOT
> **如果你希望你的应用不带任何额外路径就被部署，你必须放置一个名为 `ROOT` 的制品。这正是 Listing 7-19 里通过目录挂载所做的事情。**
> 两个卷挂载分别是 **`ROOT.war`**（war 包）和 **`ROOT`**（已展开的目录）。

**一条命令把打包和 compose 都跑了（Listing 7-20）：**

```bash
(base) binildass-MacBook-Pro:ch07-01 binil$ docker
run --rm -it -v $(pwd)/ProductWeb:/ProductWebDockerHost -w /
ProductWebDockerHost maven:3.8.5-jdk-11 mvn package && docker-
compose up
[INFO] Scanning for projects...
[INFO]
[INFO] ------< com.acme.ecom.product:ProductWeb >--------
WARNING: All illegal access operations will be denied in a
future release
[INFO] Packaging webapp
[INFO] Assembling webapp [ProductWeb] in [/ProductWebDocker
Host/target/ProductWeb]
[INFO] Building war: /ProductWebDockerHost/target/
ProductWeb.war
[INFO] WEB-INF/web.xml already added, skipping
[INFO] BUILD SUCCESS
[INFO] Total time:  01:56 min
[INFO] Finished at: 2022-05-26T18:04:38Z
[+] Running 2/0
 ⠿ Network ch07-01_default  Created                0.1s
 ⠿ Container ch07-01-web-1  Created                 0.0s
Attaching to ch07-01-web-1
...
ch07-01-web-1  | 26-May-2022 18:04:40.683 INFO [main] org.
apache.catalina.startup.HostConfig.deployWAR Deploying web
application archive [/usr/local/tomcat/webapps/ROOT.war]
ch07-01-web-1  | 26-May-2022 18:04:41.016 INFO [main] org.
apache.catalina.startup.HostConfig.deployWAR Deployment of web
application archive [/usr/local/tomcat/webapps/ROOT.war] has
finished in [333] ms
ch07-01-web-1  | 26-May-2022 18:04:41.020 INFO [main] org.
apache.coyote.AbstractProtocol.start Starting ProtocolHandler
["http-nio-8080"]
ch07-01-web-1  | 26-May-2022 18:04:41.054 INFO [main] org.
apache.catalina.startup.Catalina.start Server startup in [465]
milliseconds
```

> [!note] Compose 自动创建了什么
> - **`Network ch07-01_default`** —— Compose 按**项目目录名 + `_default`** 自动创建网络；
> - **`Container ch07-01-web-1`** —— **容器名 = 项目目录名 + 服务名 + 实例序号**（这里服务名 `web`、序号 `1`）；
> - **`docker-compose` 会去取 `docker-compose.yml`**（原文原话）。

> [!info] 建议复习原书图表：第 340 页 - 图 7-17 Access the web app in a Tomcat container
> 核心结论：**Compose 启动后访问根路径 `/` 就能看到应用**（因为部署成了 `ROOT`），而不是前面手动 docker run 时的 `/productapp/`。

**用 cURL 验证（Listing 7-21）：**

```bash
(base) binildass-MacBook-Pro:ch07-01 binil$ curl
http://192.168.64.5:8080/
<html>
<body>
<h2>Hello World!</h2>
</body>
</html>
(base) binildass-MacBook-Pro:ch07-01 binil$
```

#### 7.7 Build the First Java Microservice with Docker（p341）

> [!tip] 本节定位
> 本节考察**用 Docker 部署一个更"正经"的微服务**。为此，**使用与第 1 章 "Your First Java Microservice" 一节中部署的同一个微服务**。

##### 7.7.1 Dockerizing the Microservice Using Jib（p341）

> [!note] Jib 是什么（原文要点）
> - **Jib 是一个由 Google 维护的开源 Java 工具，用于构建基于 Java 的应用的 Docker 镜像。**
> - **Jib 简化了容器化 —— 有了它，你不需要写 Dockerfile**（下一节会讲 Dockerfile 是什么）。
> - **而且你甚至不需要安装 Docker 就能创建并发布 Docker 镜像。**
> - **Google 把 Jib 同时发布为 Maven 插件与 Gradle 插件 —— 这里用 Maven。**

##### 7.7.2 Understanding the Source Code（p342）

- 源码在 **`ch07\ch07-02`**。**本例源码大部分与 `ch01\ch01-01` 相似**。
- **本节不讨论微服务的代码**（第 1 章已描述），**只看部署方面**。
- **Jib 会在你每次构建时捕获你对应用源码所做的任何变更** —— **这为你省去了单独的 Docker build/push 命令，并简化了把它加入 CI 流水线**，但作者不展开这些方面。
- **你还需要把自己本地设置成能与你要部署到的 Docker 仓库做认证** —— **这在 Maven 的 `settings.xml` 文件里完成**。

**Maven `settings.xml`（Listing 7-22）：**

```xml
<settings>
    </servers>
        <server>
            <id>registry.hub.docker.com</id>
            <username>binildas</username>
            <password>********</password>
        </server>
    </servers>
</settings>
```

> [!warning] Listing 7-22 的 XML 有问题（照抄会坏）
> 片段开头写的是 **`</servers>`**（闭合标签），而结尾也是 `</servers>` —— **开头那个应该是 `<servers>`**。正确结构应为：
> ```xml
> <settings>
>     <servers>
>         <server>
>             <id>registry.hub.docker.com</id>
>             <username>binildas</username>
>             <password>********</password>
>         </server>
>     </servers>
> </settings>
> ```
> 另外注意 **`<server>` 的 `<id>` 必须填 `registry.hub.docker.com`**（Docker Hub 的 registry 地址），不是随便起的名字 —— Jib 靠它匹配目标 registry。

**父 POM 里用 `pluginManagement` 统一管 Jib 版本（Listing 7-23，`ch07\ch07-02\pom.xml`）：**

```xml
            <plugins>
                <plugin>
                    <groupId>com.google.cloud.tools</groupId>
                    <artifactId>jib-maven-plugin</artifactId>
                    <version>3.4.1</version>
                </plugin>
            </plugins>
        </pluginManagement>
    </build>
</project>
```

> [!note] Jib 的「合理默认值」
> - `FROM`（基础镜像）和 `ENTRYPOINT` 都由 Jib 自己推断，不用你写。
> - [[Spring Boot]] 默认暴露 8080；想改成 8081 并在容器里暴露，需要**同时改 Boot 配置和 Jib 配置**。
> - 默认基础镜像是 **distro-less Java image**；想换成 `alpine-java` 之类可自行配置。
> - 本节只演示 Docker Hub 配置，不展开以上可选项。

**子模块 POM（Listing 7-24，`ch07\ch07-02\02-ProductWeb\pom.xml`）：**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project>
    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>
                   spring-boot-maven-plugin
                </artifactId>
            </plugin>
            <plugin>
                <groupId>com.google.cloud.tools</groupId>
                <artifactId>jib-maven-plugin</artifactId>
                <version>3.2.0</version>
                <configuration>
                    <to>
                        <image>
               registry.hub.docker.com/binildas/product-web
                        </image>
                    </to>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

> [!warning] 版本号对不上
> 父 POM 的 `pluginManagement` 声明的是 **3.4.1**，子模块实际用的是 **3.2.0**；后面 Listing 7-25 的构建日志也显示 `jib-maven-plugin:3.2.0:build`。也就是说父 POM 里那个 3.4.1 实际没生效（子模块显式覆盖了版本）。

#### 7.7.3 Build and Push Images to Docker Hub（p345）

`ch07\ch07-02` 目录里放着构建、容器化、推送三件事所需的 Maven 脚本。两条命令的区别：

| 命令 | 是否需要本地 Docker Daemon | 说明 |
|---|---|---|
| `mvn compile jib:dockerBuild` | 需要 | 用本地 Docker 实例构建镜像 |
| `mvn compile jib:build` | **不需要** | 直接构建并推送到远端 registry |

**Listing 7-25 构建推送日志要点（摘录）：**

```bash
(base) binildass-MacBook-Pro:ch07-02 binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/ch07/ch07-02
(base) binildass-MacBook-Pro:ch07-02 binil$ mvn compile jib:build
[INFO] Scanning for projects...
...
[INFO] Containerizing application to registry.hub.docker.com/binildas/product-web...
[WARNING] Base image 'eclipse-temurin:8-jre' does not use a specific image digest - build may not be reproducible
[INFO] Using credentials from Maven settings file for registry.hub.docker.com/binildas/product-web
[INFO] The base image requires auth. Trying again for eclipse-temurin:8-jre...
[WARNING] The system does not have docker-credential-desktop CLI
[WARNING]   Caused by: Cannot run program "docker-credential-desktop": error=20, Not a directory
...
[INFO] Using base image with digest: sha256:ca34c4ad9cb6b4fcbfb1ee24c94539901a6266fa585bef4ecfb57bc53468f6f9
[INFO]
[INFO] Container entrypoint set to [java, -cp, /app/resources:/app/classes:/app/libs/*, com.acme.ecom.product.EcomProductMicroserviceApplication]
[INFO]
[INFO] Built and pushed image as registry.hub.docker.com/binildas/product-web
...
[INFO] --- jib-maven-plugin:3.2.0:build (default-cli) @ Ecom-Product-Microservice ---
[INFO] Skipping containerization because packaging is 'pom'...
[INFO] Reactor Summary for Ecom 0.0.1-SNAPSHOT:
[INFO] Ecom-Product-Web-Microservice ...................... SUCCESS [01:52 min]
[INFO] Ecom ............................................... SUCCESS [  0.064 s]
[INFO] BUILD SUCCESS
[INFO] Total time:  01:52 min
[INFO] Finished at: 2022-05-27T10:30:39+05:30
```

> [!tip] 三点值得记住
> 1. 默认基础镜像是 **`eclipse-temurin:8-jre`**（不是 alpine，也不是 distro-less 名字本身）。
> 2. Jib 会把 classpath 拆成三段：`/app/resources:/app/classes:/app/libs/*`，主类是 `com.acme.ecom.product.EcomProductMicroserviceApplication`。
> 3. 父模块 `packaging` 是 `pom`，Jib 会**跳过**它（`Skipping containerization because packaging is 'pom'`）——多模块工程里这是正常的。

> [!warning] 原书日志的两处异常
> - `Built and pushed image as registry.hub.docker.com/binildas/product-webNFO]` —— 末尾 `NFO]` 是 `[INFO]` 被截断后粘连的乱码。
> - 日志时间 `2022-05-27T10:30:39+05:30`，但同一日志里的 Spring Boot 是 **v3.0.6**（2023 年才发布）。时间戳与版本对不上，原书多处日志都有这种「年份漂移」，不要拿它当真实时间线。

#### 7.7.4 Docker Hub Registry and Repository（p347）

> [!info] 建议复习原书图表：第 326 页 - 图 7-18
> **Docker Hub Registry**：展示 Docker Hub 上 registry 的顶层视图，用来确认 `binildas/product-web` 这个镜像已经真的被 push 上去了。

> [!info] 建议复习原书图表：第 327 页 - 图 7-19
> **Docker repository**：进入 `binildas/product-web` 仓库后的详情页，包含 tag、最后推送时间、拉取命令等信息。

> [!info] 建议复习原书图表：第 327 页 - 图 7-20
> **Deleting a Docker Repository**：在 Docker Hub 网页端删除仓库的操作入口（Settings → Delete Repository）。

#### 7.7.5 Pull Image and Run Container（p349）

先起 **Minikube** 拿到 Docker Daemon（Listing 7-26 / 7-27）：

```bash
(base) binildass-MacBook-Pro:ch07-02 binil$ minikube start
...
(base) binildass-MacBook-Pro:ch07-02 binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/ch07/ch07-02
(base) binildass-MacBook-Pro:ch07-02 binil$ eval $(minikube docker-env)
```

**Listing 7-28 运行容器（关键输出）：**

```bash
(base) binildass-MacBook-Pro:ch07-02 binil$ docker run -it -p 8080:8080 binildas/product-web
Unable to find image 'binildas/product-web:latest' locally
latest: Pulling from binildas/product-web
125a6e411906: Pull complete
42222acc001c: Pull complete
4da85a7c2f39: Pull complete
ebcc7b1a7ad2: Pull complete
4edc7728a946: Pull complete
9a2bc4698b49: Pull complete
68af01cc5861: Pull complete
f3636ebea575: Pull complete
Digest: sha256:56254d5a6e84cbe625013d245d8fa7dfe157722d0a6dd50d434f8e63dfc339ad
Status: Downloaded newer image for binildas/product-web:latest
  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::                (v3.0.6)
2022-05-27 05:12:40 INFO  StartupInfoLogger.logStarting:55 - Starting EcomProductMicroserviceA...
2022-05-27 05:12:41 INFO  InitializationComponent.init:37 - Start
2022-05-27 05:12:41 DEBUG InitializationComponent.init:39 - Doing Nothing...
2022-05-27 05:12:41 INFO  InitializationComponent.init:41 - End
2022-05-27 05:12:42 INFO  StartupInfoLogger.logStarted:61 - Started EcomProductMicroservice...
2022-05-27 05:16:03 INFO  ProductRestController.getAllProducts:63 - Start
2022-05-27 05:16:03 DEBUG ProductRestController.lambda$getAllProducts$0:73 - Product [productId=1, ...
2022-05-27 05:16:03 DEBUG ProductRestController.lambda$getAllProducts$0:73 - Product [productId=2, ...
```

> [!question] 明明是用 Jib 直接 push 到 Docker Hub 的，本地 registry 里没痕迹，为什么 `docker run` 又先 pull 了一遍？
> 因为 **Jib 的 `jib:build` 绕过了本地 Docker Daemon**，镜像只存在于 Docker Hub。等到要 `docker run` 时，本地 Daemon 发现本地没有 `binildas/product-web:latest`，就去 **Docker Hub** 拉取并写入**本地 registry**。可以用 `docker images` 验证。

**Listing 7-29 查看本地 registry：**

```bash
(base) binildass-MacBook-Pro:ch07-02 binil$ docker images
REPOSITORY            TAG     IMAGE ID       CREATED        SIZE
...
binildas/product-web  latest  b547edfdc0be   52 years ago   247MB
```

> [!warning] "52 years ago"
> 镜像创建时间显示成 **52 years ago**，作者自己说也不知道为什么。这是 Jib 为可复现构建把时间戳清零（epoch 附近）导致的常见现象，不是 bug。

**Listing 7-30 查看运行中的容器：**

```bash
(base) binildass-MacBook-Pro:ch07-02 binil$ docker ps
CONTAINER ID   IMAGE                  COMMAND                        CREATED        STATUS        PORTS                    NAMES
e95b2b5eb64e   binildas/product-web   "java -cp /app/resou..."       6 minutes ago  Up 6 minutes  0.0.0.0:8080->8080/tcp   loving_williams
```

**Listing 7-31 取 **Minikube** IP：**

```bash
(base) binildass-MacBook-Pro:ch07-02 binil$ minikube ip
192.168.64.5
```

> [!info] 建议复习原书图表：第 332 页 - 图 7-21
> **Testing Product Web microservice container**：用浏览器打开 `http://192.168.64.5:8080/product.html` 访问容器里的 Product Web 微服务，界面与第 1 章「Test the Microservice using UI」一致。

**收尾三步（Listings 7-32 ~ 7-34）：**

```bash
(base) binildass-MacBook-Pro:ch07-02 binil$ docker stop e95b
e95b
(base) binildass-MacBook-Pro:ch07-02 binil$ docker rm e95b
e95b
(base) binildass-MacBook-Pro:ch07-02 binil$ docker rmi b547
Untagged: binildas/product-web:latest
Untagged: binildas/product-web@sha256:56254d5a6e84cbe625013d245d8fa7dfe157722d0a6dd50d434f8e63dfc339ad
Deleted: sha256:b547edfdc0be94d5a44b168ff13f515aa916d63534a2d6075e000ab829a363e8
...
```

| 命令 | 作用 | 用的 ID 前缀来源 |
|---|---|---|
| `docker stop e95b` | 停容器 | Listing 7-30 的容器 ID `e95b2b5eb64e` 前 4 位 |
| `docker rm e95b` | 删容器 | 同上 |
| `docker rmi b547` | 删本地镜像 | Listing 7-29 的镜像 ID `b547edfdc0be` 前 4 位 |

> [!tip] 顺序不能反
> 必须先 `stop` → `rm` 容器，才能 `rmi` 删镜像；有容器在引用镜像时 `rmi` 会失败（必要时加 `-f`）。

#### 7.8 Build a Microservice Using a Dockerfile（p354）

本节改用 **Dockerfile** 部署——用的还是第 1 章「Your First Java Microservice」那同一个微服务。

##### 7.8.1 Dockerfiles（p355）

- **Dockerfile** 是**纯文本配方（recipe）**，用来构建 Docker 镜像。
- 每个 Dockerfile 指定一个 **base image**，Docker engine 在它之上逐条执行指令。
- `docker build` 在 **build context** 里运行：
  - `PATH`：本地文件系统目录（**递归处理，含子目录**）
  - `URL`：Git 仓库地址（**含仓库本身及其 submodules**）

##### 7.8.2 Understanding the Source Code（p355）

代码在 `ch07\ch07-03`，与 `ch01\ch01-01` 基本一致，所以只看部署部分。

**Listing 7-35 Dockerfile（`ch07\ch07-03\Dockerfile`）：**

```dockerfile
FROM openjdk:8-jdk-alpine
VOLUME /tmp
ARG JAR_FILE
COPY ${JAR_FILE} ecom.jar
ENTRYPOINT ["java","-jar","/ecom.jar"]
```

| 指令 | 作用 | 细节 |
|---|---|---|
| `FROM` | 指定基础镜像 | `openjdk:8-jdk-alpine`，openjdk 官方仓库提供的**带 Java 的 Alpine Linux** |
| `VOLUME` | 挂载 `/tmp` | Spring Boot 默认在 `/tmp` 建工作目录；会在宿主机 `/var/lib/docker` 下建临时文件并链到容器 `/tmp`，**以非 root 用户运行时必须** |
| `ARG` | 构建期变量 | 只在 Dockerfile 里 `ARG` 声明之后到镜像构建完成之间有效，**运行中的容器访问不到** |
| `COPY` | 拷贝 jar | `COPY ${JAR_FILE} ecom.jar` |
| `ENTRYPOINT` | 容器启动入口 | 写成 **JSON 数组**形式，方便与 `CMD` 组合传应用参数 |

**Listing 7-36 自动化脚本（`ch07\ch07-03\makeandrun.sh`）：**

```bash
mvn -Dmaven.test.skip=true clean package
docker build  --build-arg JAR_FILE=02-ProductWeb/target/*.jar -t binildas/product-web .
docker push binildas/product-web
sleep 10
docker rmi binildas/product-web
sleep 10
docker run -p 8080:8080  --name product-web binildas/product-web
```

> [!note] 脚本为什么要 `push` 完再 `rmi` 再 `run`？
> 这是作者故意做的**验证手法**：先把镜像推到 Docker Hub，再删掉本地镜像，然后 `docker run` —— 此时本地没有镜像，只能从 Hub 拉，从而**证明推送确实成功**。两个 `sleep 10` 是给 registry 同步留时间。

##### 7.8.3 Build and Run the Microservice Using a Dockerfile（p357）

**第 1 步** 起 **Minikube**（Listing 7-37），**第 2 步** 设环境变量（Listing 7-38）：

```bash
(base) binildass-MacBook-Pro:ch07-03 binil$ minikube start
(base) binildass-MacBook-Pro:ch07-03 binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/ch07/ch07-03
(base) binildass-MacBook-Pro:ch07-03 binil$ eval $(minikube docker-env)
```

**第 3 步** 在宿主机终端 `docker login`（Listing 7-39）—— **会失败**：

```bash
(base) binildass-MacBook-Pro:ch07-03 binil$ docker login
Username: binildas
Password:
Error saving credentials: error storing credentials - err: exec: "docker-credential-desktop": executable file not found in $PATH, out: ``
```

**第 4 步** 直接跑脚本里的 push（Listing 7-40）—— **也被拒绝**：

```bash
(base) binildass-MacBook-Pro:ch07-03 binil$ docker push binildas/product-web
Using default tag: latest
The push refers to repository [docker.io/binildas/product-web]
2c54cf7f9c27: Preparing
ceaf9e1ebef5: Preparing
9b9b7f3d56a0: Preparing
f1b5933fe4b5: Preparing
denied: requested access to the resource is denied
```

> [!warning] 踩坑根因：你操作的是 Minikube VM 的文件系统，不是宿主机
> `eval $(minikube docker-env)` 之后，docker CLI 指向的是 **Minikube 虚拟机里的 Docker Daemon**。宿主机的 `docker-credential-desktop` 凭据助手在 VM 里不存在，所以登录失败、push 被 deny。**解法：`minikube ssh` 进 VM，在 VM 内部 `docker login` 再 `docker push`。**

**手工分步执行（Listings 7-41 ~ 7-45）：**

```bash
# 1) 打包
(base) binildass-MacBook-Pro:ch07-03 binil$ mvn -Dmaven.test.skip=true clean package
[INFO] Ecom-Product-Web-Microservice ... SUCCESS [  1.622 s]
[INFO] Ecom ............................ SUCCESS [  0.017 s]
[INFO] BUILD SUCCESS
[INFO] Total time:  1.796 s
[INFO] Finished at: 2022-05-27T11:50:50+05:30

# 2) 构建镜像（build context 21.68MB）
(base) binildass-MacBook-Pro:ch07-03 binil$ docker build  --build-arg JAR_FILE=02-ProductWeb/target/*.jar -t binildas/product-web .
Sending build context to Docker daemon  21.68MB
Step 1/5 : FROM openjdk:8-jdk-alpine
 ---> a3562aa0b991
Step 2/5 : VOLUME /tmp
 ---> Running in b33ed0a15fb0
Removing intermediate container b33ed0a15fb0
 ---> 388ef9de0cd0
Step 3/5 : ARG JAR_FILE
 ---> Running in cdab850cc040
Removing intermediate container cdab850cc040
 ---> 9c06159a60bf
Step 4/5 : COPY ${JAR_FILE} ecom.jar
 ---> 9ed33fae3b42
Step 5/5 : ENTRYPOINT ["java","-jar","/ecom.jar"]
 ---> Running in 0949e3c49a48
Removing intermediate container 0949e3c49a48
 ---> 079251d7b3b0
Successfully built 079251d7b3b0
Successfully tagged binildas/product-web:latest
```

> [!tip] 5 个 Step 与中间容器
> 每条会**启动一个新容器执行**的指令（`RUN`/`ENTRYPOINT` 等）都会产生一个 "Running in xxx" + "Removing intermediate container xxx"。`FROM`/`COPY`/`ARG` 不产生运行态，所以没有中间容器。`Step 4/5` 的 `COPY` 直接落到 `9ed33fae3b42`。

**3) 进 VM 登录并推送（Listing 7-43）：**

```bash
(base) binildass-MacBook-Pro:ch07-03 binil$ minikube ssh
$ docker login
Username: binildas
Password:
WARNING! Your password will be stored unencrypted in /home/docker/.docker/config.json.
Configure a credential helper to remove this warning. See
https://docs.docker.com/engine/reference/commandline/login/#credentials-store
Login Succeeded
$ docker push binildas/product-web
Using default tag: latest
The push refers to repository [docker.io/binildas/product-web]
2c54cf7f9c27: Pushed
ceaf9e1ebef5: Layer already exists
9b9b7f3d56a0: Layer already exists
f1b5933fe4b5: Layer already exists
latest: digest: sha256:420cc888c575f695b5f2b84092b6bfa73d153bc0937cb846a28366ff14fa1f04 size: 1159
$ exit
logout
```

> [!warning] 明文存密码的警告
> VM 内没有 credential helper，Docker 会把密码**未加密**写进 `/home/docker/.docker/config.json`。生产环境请配 credentials store，别这么干。

**4) 删本地镜像 + 运行容器（Listings 7-44 / 7-45）：**

```bash
(base) binildass-MacBook-Pro:ch07-03 binil$ docker rmi binildas/product-web
Untagged: binildas/product-web:latest
Untagged: binildas/product-web@sha256:420cc888c575f695b5f2b84092b6bfa73d153bc0937cb846a28366ff14fa1f04
Deleted: sha256:079251d7b3b01df698620fc9648125c62b220de7f031e3610d06970d994ca2ed

(base) binildass-MacBook-Pro:ch07-03 binil$ docker run -p 8080:8080  --name product-web binildas/product-web
Unable to find image 'binildas/product-web:latest' locally
latest: Pulling from binildas/product-web
e7c96db7181b: Already exists
f910a506b6cb: Already exists
c2274a1a0e27: Already exists
fa880b6dd374: Pull complete
Digest: sha256:420cc888c575f695b5f2b84092b6bfa73d153bc0937cb846a28366ff14fa1f04
Status: Downloaded newer image for binildas/product-web:latest
 :: Spring Boot ::                (v3.0.6)
2022-05-27 06:40:32 INFO  StartupInfoLogger.logStarted:61 - Started EcomProductMicroser...
2022-05-27 06:42:49 DEBUG ProductRestController.lambda$getAllProducts$0:73 - Product [productId=1...
```

访问地址：`http://192.168.64.5:8080/product.html`

> [!note] "Already exists" 说明什么
> 重新 pull 时前三层 `Already exists`（基础镜像层还在本地），只有 `fa880b6dd374` 需要真正下载——这就是**分层镜像 + 层复用**的直接证据。

> [!warning] 原书文字错误
> 正文有一句 "the image is **crated** in the local registry"，应为 **created**。

#### 7.9 Summary（p364）

- 容器擅长 **package / ship / execute** 代码，目标机几乎不用装应用级依赖，可以把容器当**黑盒**。
- 本章用「**本机没有 Java SDK、只用容器里的 Maven**」就完成了 Java 代码的构建打包运行，来证明这一点。
- 下一章进入更真实的微服务场景，同样用容器。

---

### Chapter 8 Microservice Containers（p365）

> [!abstract] 本章主线
> 第 7 章只是「把单个应用塞进容器」；第 8 章要处理**多个微服务容器互相通信**，并且要连数据库。核心议题是 **容器网络（links / networks）** 和 **容器存储（volumes）**，覆盖 4 类场景：
> 1. 微服务容器互联
> 2. 微服务容器连**宿主机上的** PostgreSQL
> 3. 微服务容器连**容器里的** PostgreSQL
> 4. 微服务容器连**容器里的** MongoDB

多技术栈并存时，开发者要管理的环境会比单体时代更多；Docker 的价值是**用更少的计算资源换来隔离**，让异构技术并存。

#### 8.1 Container Networking（p366）

##### 8.1.1 Links（p366）

- 装好 Docker 后会自动创建一个默认的 **bridge network**；Docker 网络子系统是**可插拔（pluggable）**的，用 driver 实现。
- 在 Docker network 特性出现之前，靠 **Docker link** 让容器互相发现并安全传递信息。
- 现在 link 仍可用，但**行为与默认 bridge / 用户自定义网络不同**，且属于 **legacy 特性**，作者建议改用 network。

> [!warning] link 唯一还占优的一点
> 用户自定义网络**不支持** link 具备的「容器间共享环境变量」能力。但作者认为用 **volumes** 共享环境变量是更可控的方式。

##### 8.1.2 Networks（p367）

| 网络类型 | 适用场景 |
|---|---|
| **Bridge** | 同一 Docker 主机上的多个容器互相通信 |
| **Host** | 网络栈不跟 Docker 主机隔离，但容器其他方面仍然隔离 |
| **Overlay** | 运行在不同 Docker 主机上的容器互通，或用 swarm services 协同 |
| **Macvlan** | 从 VM 环境迁移，或需要容器在网络上**看起来像物理主机**（各自唯一 MAC 地址） |
| **Third-party plugins** | 与专用网络栈集成 |

> [!note] 作者只列不展开
> 原书明确说网络类型的详细解释超出本书范围，后续例子只用 **bridge**。

#### 8.2 Container Logs（p368）

Docker 是**操作系统级虚拟化**平台，同一主机上跑很多容器；应用与基础设施分离之后，出问题需要排障手段——**Docker Logs** 就是干这个的。

##### 8.2.1 Console Output Logging（p369）

| 方式 | 命令 | 特点 |
|---|---|---|
| 控制台直接看 | `docker run -it ...`（Listing 8-1） | 立即看到 STDOUT |
| 按容器 ID 看历史 | `docker logs e95b2b5eb64e`（Listing 8-2） | 输出流 + 时间戳，**不是持续的** |
| 持续跟踪 | `docker logs --follow e95b2b5eb64e`（Listing 8-3） | 等价于 Linux `tail -f`，可实时监控 |

```bash
(base) binildass-MacBook-Pro:~ binil$ eval $(minikube docker-env)
(base) binildass-MacBook-Pro:~ binil$ docker logs --follow e95b2b5eb64e
...
```

> [!tip] `--follow` 的类比
> Linux 里 `tail --follow (-f)` 默认跟踪**文件描述符**；`docker logs --follow` 同理，跟踪容器的输出流。

> [!warning] Listing 8-1 的 Spring Boot 版本号变了
> 第 7 章 Listing 7-28 同一条命令的 banner 是 **v3.0.6**，这里重印成 **v3.2.0**。同一份日志在不同章节被"刷新"过，版本号不一致。

#### 8.3 Microservice and MongoDB Containers Using Links（p370）

复用第 3 章「Microservices Using MongoDB and CrudRepository」的两个微服务（consumer + provider，REST 通信，provider 连 [[MongoDB]]），总体设计见第 2 章图 2-1。

##### 8.3.1 Designing the Container Topology（p370）

> [!info] 建议复习原书图表：第 351 页 - 图 8-1
> **Microservices container topology design**：Product Web（consumer）一个容器，Product Server（provider）一个容器，[[MongoDB]] 一个容器。前两个提供**业务服务（business services）**，Mongo 提供**应用服务（数据持久化）**。

两种与用户的交互方式：

| 交互 | 说明 |
|---|---|
| **CLI**（命令行） | 跑在 **userspace memory** 里，是部署管理界面；用户态程序**不能修改内核空间内存**，OS 是用户程序与硬件之间的接口 |
| **Browser**（浏览器） | 访问业务功能，来自业务服务 |

##### 8.3.2 Understanding the Source Code（p373）

代码在 `ch08\ch08-01`，与 `ch03\ch03-02` 相同，重点是**部署拓扑**而非业务代码。

##### 8.3.3 Run Containers Using Dockerfiles（p373）

> [!note] 本章所有例子都假设先执行这两步
> ```bash
> (base) binildass-MacBook-Pro:~ binil$ minikube start
> (base) binildass-MacBook-Pro:~ binil$ eval $(minikube docker-env)
> ```

**Listing 8-4 一键脚本（`ch08\ch08-01\makeandrun.sh`）：**

```bash
mvn -Dmaven.test.skip=true clean package
docker build  --build-arg JAR_FILE=02-ProductWeb/target/*.jar -t ecom/product-web .
docker build  --build-arg JAR_FILE=01-ProductServer/target/*.jar -t ecom/product-server .
docker run -d -it -p 27017:27017 --name mongo mongo:3.6
docker run -d -p 8081:8081  --link mongo:mongo --name product-server ecom/product-server
docker run -d -p 8080:8080  --link product-server:product-server --name product-web ecom/product-web
```

**Listing 8-5 Dockerfile（`ch08\ch08-01\Dockerfile`，与 7-35 相同）：**

```dockerfile
FROM openjdk:8-jdk-alpine
VOLUME /tmp
ARG JAR_FILE
COPY ${JAR_FILE} ecom.jar
ENTRYPOINT ["java","-jar","/ecom.jar"]
```

> [!tip] 一个 Dockerfile 构建两个镜像
> Dockerfile 是**模板化的**：`ARG JAR_FILE` 让 jar 路径成为构建参数，所以同一份 Dockerfile 通过不同的 `--build-arg` 就能产出 `ecom/product-web` 和 `ecom/product-server` 两个镜像。

**端口与 link 关系：**

| 容器 | 镜像 | 端口映射 | link |
|---|---|---|---|
| `mongo` | `mongo:3.6` | `27017:27017` | — |
| `product-server` | `ecom/product-server` | `8081:8081` | `--link mongo:mongo` |
| `product-web` | `ecom/product-web` | `8080:8080` | `--link product-server:product-server` |

**Listing 8-7 查看容器（整理成表格）：**

| CONTAINER ID | IMAGE | COMMAND | STATUS | PORTS | NAMES |
|---|---|---|---|---|---|
| `f19bb132fa30` | `ecom/product-web` | `java -jar /ecom.jar` | Up 59 seconds | `0.0.0.0:8080->8080/tcp` | `product-web` |
| `03c80c666627` | `ecom/product-server` | `java -jar /ecom.jar` | Up About a minute | `0.0.0.0:8081->8081/tcp` | `product-server` |
| `e0e9a00ce90d` | `mongo:3.6` | `docker-entrypoint.s...` | Up About a minute | `0.0.0.0:27017->27017/tcp` | `mongo` |

> [!note] `-d` 的作用
> `-d` 让容器作为**后台守护子进程**运行，这样你可以一边开着终端看日志、一边访问应用。日志用 `docker logs --follow <containerId>` 单独跟（Listings 8-8 / 8-9）。

**Product Server 日志关键行（Listing 8-8）：**

```
2022-05-30 04:44:31 INFO  InitComponent.init:68 - Start...
2022-05-30 04:44:31 DEBUG InitComponent.init:72 - Deleting all existing data on start...
2022-05-30 04:44:31 DEBUG InitComponent.init:77 - Creating initial data on start...
2022-05-30 04:44:31 INFO  InitComponent.init:126 - End
2022-05-30 04:44:36 INFO  Startup.log:61 - Started EcomProd...
```

> [!tip] 用日志区分两个微服务
> Product Server 的 `InitComponent` 会**启动时先删数据再灌初始数据**（`Deleting all existing data` → `Creating initial data`）；Product Web 的 `InitComponent` 则是 `Doing Nothing...`。看日志就能判断你跟的是哪个容器。

##### 8.3.4 Testing the Microservice Containers（p378）

```bash
(base) binildass-MacBook-Pro:ch07-02 binil$ minikube ip
192.168.64.5
```

访问：`http://192.168.64.5:8080/product.html`，测试方法同第 1 章「Test the Microservice Using UI」，测试时保持看日志窗口。

**Listing 8-11 清理脚本（`ch08\ch08-01\clean.sh`）：**

```bash
mvn -Dmaven.test.skip=true clean
docker stop product-web
docker stop product-server
docker stop mongo
docker rm product-web
docker rm product-server
docker rm mongo
docker rmi -f ecom/product-web
docker rmi -f ecom/product-server
```

> [!note] 清理顺序
> 反向拆除：`stop` 三个容器 → `rm` 三个容器 → `rmi -f` 两个镜像。注意**没有** `docker rmi mongo:3.6`，公共基础镜像留着复用。

#### 8.4 Microservice and MongoDB Containers Using a Network（p380）

把上一节的 `--link` 换成 **Docker 网络**（user-defined bridge network），其余不变。

##### 8.4.1 Designing the Container Topology（p381）

> [!info] 建议复习原书图表：第 361 页 - 图 8-1（复用）
> 拓扑与 8.3.1 完全相同（Product Web / Product Server / Mongo 三容器），只是连接方式从 link 改成 `ecom-network`。

##### 8.4.2 Understanding the Source Code（p381）

代码在 `ch08\ch08-02`，与 `ch03\ch03-02` 及上一节 `ch08-01` 基本一致，**只改脚本**。

##### 8.4.3 Run Containers Using Dockerfiles（p381）

**Listing 8-13 脚本（`ch08\ch08-02\makeandrun.sh`）：**

```bash
mvn -Dmaven.test.skip=true clean package
docker build  --build-arg JAR_FILE=02-ProductWeb/target/*.jar -t ecom/product-web .
docker build  --build-arg JAR_FILE=01-ProductServer/target/*.jar -t ecom/product-server .
docker network create ecom-network
docker pull mongo:3.6
docker run -d -it -p 27017:27017 --name mongo  --net=ecom-network  mongo:3.6
docker run -d -p 8081:8081  --net=ecom-network --name product-server ecom/product-server
docker run -d -p 8080:8080  --net=ecom-network --name product-web ecom/product-web
```

> [!tip] `docker network create` 的最简形态
> 不指定 `--driver` 时用的就是**默认的 bridge driver**。创建成功会返回一个**网络 ID**，之后连接容器、inspect 网络属性都可以用这个名字或 ID 引用。

**Listing 8-15 列出网络：**

```bash
(base) binildass-MacBook-Pro:ch08-02 binil$ docker network ls
NETWORK ID     NAME              DRIVER    SCOPE
435b063e810b   bridge            bridge    local
129e1b5f4de5   ecom-network      bridge    local
28731f4db9e0   host              host      local
2480825a3deb   none              null      local
```

**Listing 8-16 列出容器：**

| CONTAINER ID | IMAGE | COMMAND | PORTS | NAMES |
|---|---|---|---|---|
| `b51443e6a5d0` | `ecom/product-web` | `java -jar /ecom.jar` | `0.0.0.0:8080->8080/tcp` | `product-web` |
| `d762e59b315d` | `ecom/product-server` | `java -jar /ecom.jar` | `0.0.0.0:8081->8081/tcp` | `product-server` |
| `a9f5da94581b` | `mongo:3.6` | `docker-entrypoint.s...` | `0.0.0.0:27017->27017/tcp` | `mongo` |

> [!warning] Listing 8-16 的名字被截断了
> 原书输出里 NAMES 列打印成 `roduct-web` 和 `t-server`（少了前几个字符），是排版/换行截断导致的；真实容器名是 `product-web`、`product-server`（见 Listing 8-13 的 `--name`）。另外该 Listing 结尾的提示符还停留在 `ch08-01` 目录，属原书笔误。

**Listing 8-17 inspect 网络（关键字段整理）：**

| 字段 | 值 |
|---|---|
| `Name` | `ecom-network` |
| `Id` | `129e1b5f4de5a5c2bff188496f0148eed01204924d0c09c0be9be9d1f4e9557e` |
| `Created` | `2022-06-02T10:06:06.119442393Z` |
| `Scope` / `Driver` | `local` / `bridge` |
| `EnableIPv6` | `false` |
| `IPAM.Driver` | `default` |
| `Subnet` / `Gateway` | `172.20.0.0/16` / `172.20.0.1` |
| `Internal` / `Attachable` / `Ingress` / `ConfigOnly` | 全部 `false` |

**网络内的容器地址分配：**

| 容器名 | EndpointID | MacAddress | IPv4Address |
|---|---|---|---|
| `mongo` | `f2093e54a61c6580...6746321aba6` | `02:42:ac:14:00:02` | `172.20.0.2/16` |
| `product-server` | `3990604146f3bc7c...818c687a2f5a` | `02:42:ac:14:00:03` | `172.20.0.3/16` |
| `product-web` | `9ca35c49812d5adc...007948e53195` | `02:42:ac:14:00:04` | `172.20.0.4/16` |

> [!tip] 地址分配顺序暴露了启动顺序
> `.2` mongo → `.3` product-server → `.4` product-web，与脚本里 `docker run` 的先后完全一致：bridge 网络按**接入顺序**依次分配 IP。

**Listings 8-18 / 8-19 容器日志（启动耗时对比）：**

```bash
(base) binildass-MacBook-Pro:ch08-02 binil$ docker logs --follow d762e59b315d
...
2022-06-02 10:06:24 INFO  StartupInfoLogger.logStarted:61 - Started EcomProductMicroserviceApplication in 10.378 seconds (JVM running for 11.925)
...
(base) binildass-MacBook-Pro:ch08-02 binil$ docker logs --follow b51443e6a5d0
...
2022-06-02 10:06:23 INFO  StartupInfoLogger.logStarted:61 - Started EcomProductMicroserviceApplication in 9.058 seconds (JVM running for 10.648)
```

> [!note] 日志时间与网络创建时间能对上
> `ecom-network` 的 `Created` 是 `2022-06-02T10:06:06Z`，而容器启动完成在 `10:06:23~24`——先建网络、再起容器，顺序自洽。

##### 8.4.4 Testing the Microservice Containers（p387）

```bash
(base) binildass-MacBook-Pro:ch07-02 binil$ minikube ip
192.168.64.5
```

访问 `http://192.168.64.5:8080/product.html`，测试方法同第 1 章。

**Listing 8-21 清理脚本（`ch08\ch08-02\clean.sh`）—— 比 8-11 多一步：**

```bash
mvn -Dmaven.test.skip=true clean
docker stop product-web
docker stop product-server
docker stop mongo
docker rm product-web
docker rm product-server
docker rm mongo
docker rmi -f ecom/product-web
docker rmi -f ecom/product-server
docker network rm ecom-network
```

> [!tip] link 版 vs network 版的清理差异
> 用 network 的例子必须多一句 **`docker network rm ecom-network`**；用 link 的例子不需要（link 依附于默认 bridge）。这是两种方案的唯一运维差异。

#### 8.5 Microservice Container with PostgreSQL in Host（p389）

复用第 3 章「Microservices Using PostgreSQL and RestTemplate」的两个微服务，但这次 **PostgreSQL 跑在宿主机上，不容器化**。

##### 8.5.1 Designing the Container Topology（p389）

> [!info] 建议复习原书图表：第 369 页 - 图 8-2
> **Microservices container topology design**：Product Web 与 Product Server 走容器网络互通；Product Server 再跨出宿主机去连直接跑在 host OS 上的 PostgreSQL。

设计要点（原书编号）：

1. Product Web 通过**容器间 network** 连到 Product Server。
2. 连数据库**不能只靠容器网络**——必须显式告诉 Product Server 容器**宿主机的 IP**。
3. **PostgreSQL** **没有容器化**，不使用任何虚拟化，直接跑在宿主机 OS 上。
4. PostgreSQL **直接使用宿主机资源**，尤其是数据存储。
5. 图中的 "Product Server microservice" 不是物理实体，而是 **Product Server 容器 + 宿主机 PostgreSQL** 的**虚拟组合**。

> [!note] 为什么还要学这种"半容器化"部署
> 现实里数据库常在**公有云的 DBaaS**（Database as a Service）里，而不是本地宿主机——拓扑结构与本节完全同构。学会"容器如何连外部数据库"比"如何连容器数据库"更有普适性。

##### 8.5.2 Understanding the Source Code（p391）

代码在 `ch08\ch08-03`，与 `ch03\ch03-01` 基本一致；前两个例子已经讲过多微服务部署拓扑，**本例重点只在"连非容器化数据库"**。

##### 8.5.3 Container to PostgreSQL in Host Configuration（p391）

容器要连宿主上的 Postgres，需要**两边都配置**（前提是不想用 `--network host` 让容器共享宿主网络栈）：

- 参见 Appendix C 的两节：
  - Opening a PostgreSQL server for remote clients
  - Opening PostgreSQL on a host machine for Docker clients

> [!warning] `--network host` 是另一个选项
> 原书说的是「假设你**不想**用 `--network host`」。用了它容器就直接用宿主网络栈，连通性最简单，但**牺牲了网络隔离**，通常不推荐。

##### 8.5.4 Run Containers Using Dockerfiles（p392）

**Listing 8-23 启动宿主 PostgreSQL：**

```bash
binildass-MacBook-Pro:~ binil$ pg_ctl -D /Library/PostgreSQL/12/data start
```

**Listing 8-24 查宿主 IP：**

```bash
binildass-MacBook-Pro:~ binil$ ipconfig getifaddr en0
192.168.29.96
```

**Listing 8-25 脚本（`ch08\ch08-03\makeandrun.sh`）：**

```bash
mvn -Dmaven.test.skip=true clean package
docker build  --build-arg JAR_FILE=01-ProductServer/target/*.jar -t ecom/product-server .
docker build  --build-arg JAR_FILE=02-ProductWeb/target/*.jar -t ecom/product-web .
docker network create ecom-network
docker run -d -p 8081:8081 --net=ecom-network --add-host=host:192.168.29.96 --name product-server -e DB_SERVER=host:5432 -e POSTGRES_DB=productdb -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgre ecom/product-server
docker run -d -p 8080:8080 --net=ecom-network --name product-web -e acme.PRODUCT_SERVICE_URL=http://product-server:8081/products ecom/product-web
```

| 参数 | 作用 |
|---|---|
| `--add-host=host:192.168.29.96` | 把 `host` 这个域名写进容器的 **`/etc/hosts`**，容器里用 `host` 就能访问宿主 |
| `-e DB_SERVER=host:5432` | 告诉 Product Server 数据库地址是 `host:5432` |
| `-e POSTGRES_DB=productdb` | 库名 |
| `-e POSTGRES_USER=postgres` | 用户名 |
| `-e POSTGRES_PASSWORD=postgre` | 密码 |
| `-e acme.PRODUCT_SERVICE_URL=http://product-server:8081/products` | Product Web 通过**容器名** `product-server` 做服务发现（bridge 网络自带 DNS） |

> [!tip] 两个"发现"机制并存
> 微服务之间靠 **Docker 内置 DNS + 容器名**（`product-server`）互相发现；微服务到数据库靠 **`--add-host` 手工注入的 hosts 记录**（`host`）。这就是"容器网络 vs 外部系统"的边界。

**Listing 8-27 容器列表：**

| CONTAINER ID | IMAGE | PORTS | NAMES |
|---|---|---|---|
| `71e9c4b44227` | `ecom/product-web` | `0.0.0.0:8080->8080/tcp` | `product-web` |
| `c89e8b5749fe` | `ecom/product-server` | `0.0.0.0:8081->8081/tcp` | `product-server` |

> [!warning] Listing 8-27 的提示符笔误
> 输出结尾是 `(base) binildass-MacBook-Pro:ch08-01 binil$`，但本例目录是 `ch08-03`——原书复制粘贴时没改。

**Listings 8-28 / 8-29 日志（Product Server 侧能看到 Hibernate SQL）：**

```
Creating 2 new products in DB during initialization
Hibernate: insert into product (code, prodname, price, title) values (?, ?, ?, ?)
Hibernate: insert into product (code, prodname, price, title) values (?, ?, ?, ?)
2022-05-30 07:18:02 INFO  InitializationComponent.init:74 - End
2022-05-30 07:18:04 INFO  StartupInfoLogger.logStarted:61 - Started EcomProductMicroserviceApplication in 13.101 seconds (JVM running for 15.006)
2022-05-30 07:18:00 INFO  StartupInfoLogger.logStarted:61 - Started EcomProductMicroserviceApplication in 8.835 seconds (JVM running for 10.646)
```

> [!tip] 用 `Creating 2 new products in DB` 判断是否连上了宿主库
> 这条日志 + 两条 `Hibernate: insert` 说明 Liquibase 建表和初始化数据都成功了，是**数据库连通性的直接证据**。连不上时这里会直接抛连接异常。

##### 8.5.5 Testing the Microservice Containers（p396）

- `minikube ip` → `192.168.64.5`，访问 `http://192.168.64.5:8080/product.html`

> [!info] 建议复习原书图表：第 377 页 - 图 8-3
> **Accessing the microservices container using a browser**：浏览器打开 Product Web 页面，展示已有产品列表。

> [!info] 建议复习原书图表：第 378 页 - 图 8-4
> **Adding a new product to test the microservice**：在页面上新增一个产品（表单提交）。

> [!info] 建议复习原书图表：第 379 页 - 图 8-5
> **Refreshing the browser to view the newly added product**：刷新后新商品出现在列表中。

> [!info] 建议复习原书图表：第 380 页 - 图 8-6
> **Viewing the newly added product using pgAdmin**：用宿主机上的 pgAdmin 直接查库，确认新增记录**落到了宿主 PostgreSQL**，而不是容器里。

> [!warning] 语料中 URL 出现软连字符
> 原书该处 URL 被排版成 `http://192.16 8.64.5:8080/product.html`（`192.16` 与 `8.64.5` 之间插入了软 hyphen）。正确地址是 `192.168.64.5`。

**Listing 8-31 清理脚本（`ch08\ch08-03\clean.sh`）：** 与 8-21 相比**少了 `docker stop/rm mongo`**（本例没有 Mongo 容器）。

#### 8.6 Microservice and PostgreSQL in Container（p401）

上一节讲过为什么**有状态应用（含数据库）最好放容器外**——容器天生更适合无状态。但**快速测试**场景下把数据库也容器化很方便。

##### 8.6.1 Designing the Container Topology（p402）

> [!info] 建议复习原书图表：第 382 页 - 图 8-7
> **Container deployment topology for microservices**：Product Web / Product Server 提供业务服务，**PostgreSQL 容器**提供应用服务（持久化状态）——三个容器全在同一个网络里。

##### 8.6.2 Understanding the Source Code（p403）

代码在 `ch08\ch08-04`，与 `ch03\ch03-01` 基本一致，只关注"连容器化 PostgreSQL"。从容器化微服务连容器化 PostgreSQL **很直接**，只需改运行命令。

##### 8.6.3 Run Containers Using Dockerfiles（p403）

**Listing 8-33 脚本（`ch08\ch08-04\makeandrun.sh`）：**

```bash
mvn -Dmaven.test.skip=true clean package
docker build  --build-arg JAR_FILE=01-ProductServer/target/*.jar -t ecom/product-server .
docker build  --build-arg JAR_FILE=02-ProductWeb/target/*.jar -t ecom/product-web .
docker network create ecom-network
docker run -d --net=ecom-network --name postgres-docker -e POSTGRES_DB=productdb -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgre -p 5432:5432 -d postgres:15.3-alpine3.18
docker run -d -p 8081:8081 --net=ecom-network --name product-server -e DB_SERVER=postgres-docker:5432 -e POSTGRES_DB=productdb -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgre ecom/product-server
docker run -d -p 8080:8080 --net=ecom-network --name product-web -e acme.PRODUCT_SERVICE_URL=http://product-server:8081/products ecom/product-web
```

**Postgres 官方镜像的环境变量（原书逐条解释）：**

| 变量 | 是否必填 | 作用 |
|---|---|---|
| `POSTGRES_DB` | 可选 | 定义镜像启动时创建的**默认数据库名**；不指定则用 `POSTGRES_USER` 的值 |
| `POSTGRES_USER` | 可选 | 与 `POSTGRES_PASSWORD` 配合创建用户；该用户有 **superuser 权限**，并会创建同名数据库（可被 `POSTGRES_DB` 覆盖）；不指定则默认是 `postgres` |
| `POSTGRES_PASSWORD` | **必填** | **不能为空或未定义**；设置 superuser 密码 |
| `--name postgres-docker` | — | 容器名，其他容器用这个名字做 DNS 解析 |
| `-p 5432:5432` | — | 容器 5432 映射到宿主 5432，外部（pgAdmin/psql）可直接进 |
| `-d` | — | 后台运行 |

**原书单独解释的那条命令（注意镜像 tag 对不上）：**

```bash
docker run -d --net=ecom-network --name postgres-docker -e POSTGRES_DB=productdb -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgre -p 5432:5432 -d postgres:9.6-alpine
```

> [!warning] 严重不一致：镜像 tag 在同一节里出现两个版本
> - Listing 8-33 脚本里写的是 **`postgres:15.3-alpine3.18`**
> - 紧随其后的"逐条解释"以及 Listing 8-34 的实际输出、Listing 8-35 的 `docker ps` 全是 **`postgres:9.6-alpine`**
> 二者只能有一个是作者实际跑通的。看后续输出（`Unable to find image 'postgres:9.6-alpine' locally` / `psql (9.6.24)`），**实际运行的是 9.6-alpine**，脚本里的 15.3 很可能是后来"顺手升级"却没同步全书的残留。

> [!warning] Listing 8-33 里 `-d` 出现了两次
> `docker run -d ... -p 5432:5432 -d postgres:...` —— 重复 `-d` 不会报错（后者覆盖前者，都是后台运行），但属于笔误。

**Listing 8-34 / 8-35 输出要点：**

```
Sending build context to Docker daemon  82.32MB
Successfully tagged ecom/product-server:latest
Successfully tagged ecom/product-web:latest
Unable to find image 'postgres:9.6-alpine' locally
9.6-alpine: Pulling from library/postgres
59bf1c3509f3: Pull complete
Status: Downloaded newer image for postgres:9.6-alpine
```

| CONTAINER ID | IMAGE | PORTS | NAMES |
|---|---|---|---|
| `f624b4b3fd73` | `ecom/product-web` | `0.0.0.0:8080->8080/tcp` | `product-web` |
| `e309c7db0b1f` | `ecom/product-server` | `0.0.0.0:8081->8081/tcp` | `product-server` |
| `72d0bc450b90` | `postgres:9.6-alpine` | `0.0.0.0:5432->5432/tcp` | `postgres-docker` |

> [!warning] Listing 8-34 的提示符笔误
> `pwd` 显示 `/Users/binil/.../ch08-04` 但提示符写 `ch08-01`（应为 `ch08-04`）；Listing 8-35 里 product-server 的 COMMAND 还被打成了 `"java -jar ­/ecom.jar"`（多了个软连字符）。

**Listings 8-36 / 8-37 日志：**

```
Creating 2 new products in DB during initialization
Hibernate: insert into product (code, prodname, price, title) values (?, ?, ?, ?)
Hibernate: insert into product (code, prodname, price, title) values (?, ?, ?, ?)
2022-05-30 10:29:35 INFO  InitializationComponent.init:74 - End
2022-05-30 10:29:37 INFO  StartupInfoLogger.logStarted:61 - Started EcomProductMicroserviceApplication in 12.887 seconds (JVM running for 15.075)
2022-05-30 10:29:34 INFO  StartupInfoLogger.logStarted:61 - Started EcomProductMicroserviceApplication in 8.81 seconds (JVM running for 10.568)
```

##### 8.6.4 Testing the Microservice Containers（p408）

访问 `http://192.168.64.5:8080/product.html`。还可以**进到 Postgres 容器里用 psql 验证**：

**Listing 8-39：**

```bash
(base) binildass-MacBook-Pro:~ binil$ docker exec -it postgres-docker bash
bash-5.1# psql -U postgres
psql (9.6.24)
Type "help" for help.
postgres=# \list
                                 List of databases
   Name    |  Owner   | Encoding |  Collate   |   Ctype    |
-----------+----------+----------+------------+------------+-
 postgres  | postgres | UTF8     | en_US.utf8 | en_US.utf8 |
 productdb | postgres | UTF8     | en_US.utf8 | en_US.utf8 |
 template0 | postgres | UTF8     | en_US.utf8 | en_US.utf8 |
(4 rows)
postgres=# \conninfo
You are connected to database "postgres" as user "postgres" via socket in "/var/run/postgresql" at port "5432".
postgres=# \c productdb
You are now connected to database "productdb" as user "postgres".
productdb=# \conninfo
You are connected to database "productdb" as user "postgres" via socket in "/var/run/postgresql" at port "5432".
productdb=# select * from product;
 productid |  prodname   | code    |    title              | price
-----------+-------------+---------------+------------------
         1 | Kamsung D3  | KAMSUNG | Kamsung Trios 12 in..
         2 | Lokia Pomia | LOKIA   | Lokia 12 inch..
(2 rows)
```

> [!info] 建议复习原书图表：第 391 页 - 图 8-8
> **Adding a new product to test the microservice**：在页面新增商品后，回到 psql 终端重跑 `select * from product` 就能看到第 3 行。

**Listing 8-40 新增后再查：**

```bash
productdb=# select * from product;
 productid |  prodname   | code    |    title              | price
-----------+-------------+---------------+------------------
         1 | Kamsung D3  | KAMSUNG | Kamsung Trios 12 in..
         2 | Lokia Pomia | LOKIA   | Lokia 12 inch..
         3 | Fourth Prod | FOURTH  | Fourth Product for
(3 rows)
productdb=# \q
bash-5.1# exit
```

> [!tip] 这条链路是完整的端到端验证
> 浏览器 → Product Web 容器 → Product Server 容器 → PostgreSQL 容器 → 回 psql 查到 3 行。任何一环不通，第 3 行都不会出现。

> [!warning] Listing 8-39 输出有乱码
> `(4 rows)` 前面的提示符被识别成 `postgres=CTc/postgres`，正常应为 `postgres=#`。是 PDF 文本抽取把 `#` 号错位了。

**Listing 8-41 清理脚本**比 8.3 的多一组 `docker stop/rm postgres-docker`。

#### 8.7 Container Storage（p413）

> [!question] 为什么需要 volume？
> Docker 容器文件系统**主体是只读的、默认临时**。`docker run` 启动时会在只读层栈上加一层**读写层**，你可以增删改文件，但**只有 commit 回镜像才会持久化**。这对"必须非易失"的数据非常不方便。目标：**把容器生命周期与它管理的数据解耦**。

Volume 的好处：

- **不属于 union filesystem** → 写操作即时、最快，**不需要 commit**
- 以**宿主机上的普通目录/文件**形式存在
- 不增加容器体积，内容**独立于容器生命周期**，可复用

##### 8.7.1 Volumes（p414）

两种创建方式：

| 方式 | 说明 |
|---|---|
| `docker run` 时加 **`-v`** | 本节例子用的就是这种 |
| 先 `docker volume create`，再启动容器 | 另一种（原书未在本例使用） |

```bash
docker run  -d -it -p 27017:27017 --name mongo  --net=ecom-network -v /Users/binil/dockerbook/ch08-05/mongodata:/data/db  mongo:3.6
```

> [!tip] `-v` 的语法
> `-v 宿主机目录:容器内目录`。上面把宿主机 `/Users/binil/dockerbook/ch08-05/mongodata` 映射到 Mongo 容器的 `/data/db`（**Mongo 默认数据目录**）。

#### 8.8 Microservice and MongoDB Containers Using File Mount（p414）

复用第 3 章「Microservices using MongoDB and CrudRepository」的两个微服务；与前两个 MongoDB 例子的唯一区别是**用 volume 持久化 Mongo 数据**。

##### 8.8.1 Designing the Container Topology（p415）

> [!info] 建议复习原书图表：第 395 页 - 图 8-9
> **Container deployment topology for microservice**：Mongo 容器的持久化命令经由 `-v` 映射到宿主机文件系统抽象，最终落到磁盘/半导体存储设备上；**映射时宿主机目录里已有的文件不会被删除**。

三点分层说明：

1. 用 `-v` 映射后，Mongo 容器的持久化相关命令被**委派给文件系统抽象**。
2. 操作系统的文件系统抽象把 Mongo 数据组织成**文件、目录**等结构。
3. 硬件层由**存储设备**（磁盘、半导体等）保存数字数据。

> [!note] 本例必须额外验证一件事
> 既然持久化发生在容器之外，就要验证：**数据能否熬过容器生命周期**（后面 8.8.4 用"删掉 Mongo 容器再建一个"来证明）。

##### 8.8.2 Understanding the Source Code（p416）

代码在 `ch08\ch08-05`，与 `ch03\ch03-02` 以及本章第 2 个例子基本一致，**变化只有加了 `-v`**。

##### 8.8.3 Run Containers Using Dockerfiles（p417）

**Listing 8-43 脚本（`ch08\ch08-05\makeandrun.sh`）：**

```bash
mvn -Dmaven.test.skip=true clean package
docker build  --build-arg JAR_FILE=02-ProductWeb/target/*.jar -t ecom/product-web .
docker build  --build-arg JAR_FILE=01-ProductServer/target/*.jar -t ecom/product-server .
docker network create ecom-network
docker pull mongo:3.6
docker run  -d -it -p 27017:27017 --name mongo  --net=ecom-network -v /Users/binil/dockerbook/ch08-05/mongodata:/data/db  mongo:3.6
docker run -d -p 8081:8081  --net=ecom-network --name product-server ecom/product-server
docker run -d -p 8080:8080  --net=ecom-network --name product-web ecom/product-web
```

> [!warning] 这个目录建在 Minikube VM 里，不是你的 Mac/Windows 上
> 因为整个例子用的是 Minikube 里的 Docker，`/Users/binil/dockerbook/ch08-05/mongodata` 是**在 Minikube VM 中自动创建的**，不是宿主机路径。**停止 Minikube 后这些数据会全部丢失。** 如果你用的是宿主机 Docker，可以手工创建这个目录。

**Listing 8-45 容器列表：**

| CONTAINER ID | IMAGE | PORTS | NAMES |
|---|---|---|---|
| `5e4c172b0e83` | `ecom/product-web` | `0.0.0.0:8080->8080/tcp` | `product-web` |
| `24f369a0359d` | `ecom/product-server` | `0.0.0.0:8081->8081/tcp` | `product-server` |
| `bf4ccedcd7b4` | `mongo:3.6` | `0.0.0.0:27017->27017/tcp` | `mongo` |

**Listing 8-46 进 VM 看 volume 目录：**

```bash
(base) binildass-MacBook-Pro:~ binil$ minikube ssh
$ ls /Users/binil/dockerbook/ch08-05/mongodata
WiredTiger                                diagnostic.data
WiredTiger.lock                           index-1--7375842170208132306.wt
WiredTiger.turtle                         index-10--7375842170208132306.wt
WiredTiger.wt                             index-3--7375842170208132306.wt
WiredTigerLAS.wt                          index-5--7375842170208132306.wt
_mdb_catalog.wt                           index-6--7375842170208132306.wt
collection-0--7375842170208132306.wt  index-8--7375842170208132306.wt
collection-2--7375842170208132306.wt  journal
collection-4--7375842170208132306.wt  mongod.lock
collection-7--7375842170208132306.wt  sizeStorer.wt
collection-9--7375842170208132306.wt  storage.bson
$
```

> [!tip] 这些文件名说明什么
> `WiredTiger*`、`collection-*.wt`、`index-*.wt`、`_mdb_catalog.wt`、`journal` —— 都是 **WiredTiger 存储引擎**的文件。看到它们就意味着 Mongo 已经在**宿主机可见目录**里完成了初始化，volume 生效。

**Listings 8-47 / 8-48 日志：**

```
2022-05-30 13:55:07 INFO  InitializationComponent.init:47 - Start...
2022-05-30 13:55:07 DEBUG InitializationComponent.init:51 - Deleting all existing data on start...
2022-05-30 13:55:07 DEBUG InitializationComponent.init:56 - Creating initial data on start...
2022-05-30 13:55:08 INFO  InitializationComponent.init:105 - End
2022-05-30 13:55:12 INFO  StartupInfoLogger.logStarted:61 - Started EcomProductMicroserviceApplication in 9.964 seconds (JVM running for 11.603)
2022-05-30 13:55:11 INFO  StartupInfoLogger.logStarted:61 - Started EcomProductMicroserviceApplication in 8.539 seconds (JVM running for 10.306)
```

##### 8.8.4 Testing the Microservice Containers（p421）

访问 `http://192.168.64.5:8080/product.html` 完成基本功能后，**做持久化验证**：

**Listing 8-50 强制删掉 Mongo 容器：**

```bash
(base) binildass-MacBook-Pro:~ binil$ docker rm -f bf4ccedcd7b4
```

**Listing 8-51 用同一个 volume 起一个新 Mongo 容器：**

```bash
(base) binildass-MacBook-Pro:~ binil$ docker run -d -it -p 27017:27017 --name mongo  --net=ecom-network -v /Users/binil/dockerbook/ch08-05/mongodata:/data/db  mongo:3.6
```

**Listing 8-52 确认是新容器：**

| CONTAINER ID | IMAGE | CREATED | PORTS | NAMES |
|---|---|---|---|---|
| `a3b84961b0a7` | `mongo:3.6` | 11 seconds ago | `0.0.0.0:27017->27017/tcp` | `mongo` |

> [!tip] 这就是 volume 的意义
> 容器 ID 从 `bf4ccedcd7b4` 变成了 `a3b84961b0a7`（**全新容器**），但重新访问页面，之前创建的数据**依然在**。数据生命周期 ≠ 容器生命周期。

**Listing 8-53 清理（执行 `clean.sh`，含 `ecom-network` 的删除）。**

> [!warning] 原书笔误
> 正文 "verify that the **date** that has been originally created ... is still safe" —— 应为 **data**（数据），不是 date（日期）。

#### 8.9 Summary（p424）

- 从第 7 章启程，第 8 章覆盖了**微服务容器 × 数据库容器**的多种组合：links、network、宿主数据库、容器数据库、volume 持久化。
- 还剩一件事没做：**消息代理（message broker）的容器化**——下一章用 **Docker Compose** 演示 [[Kafka]] 容器。

---

### Chapter 9 Composing Multi-Service Containers（p425）

> [!abstract] 本章主线
> 微服务超过"一把"之后，需要一种方式声明服务间**依赖与互联**并统一管理它们。**Docker Compose** 用**一个 YAML + 一条命令**起停整套服务。本章四个递进场景：
> 1. 微服务 + PostgreSQL 容器
> 2. 微服务 + MongoDB 容器
> 3. 微服务 + PostgreSQL + [[Kafka]]
> 4. 微服务 + MongoDB + [[Kafka]]（完整 CRUD）

#### 9.1 Introducing Docker Compose（p426）

> [!note] 为什么需要 Compose
> 传统单体是**单个 .ear 或 .jar**；随便一个微服务应用都有十几个以上服务，手工管容器很快就失控。Compose 三步走：
> 1. 用 **Dockerfile** 定义应用环境 → 可 anywhere 复现
> 2. 在 `docker-compose.yml` 里定义组成应用的各个 **service** → 能在隔离环境里一起跑
> 3. `docker compose up` → 一条命令启动整个应用

#### 9.2 Docker Compose YAML（p427）

**Listing 9-1 通用格式：**

```yaml
version: "3"
services:
  ...
  ...
volumes:
  ...
networks:
  ...
```

| 顶层键 | 含义 |
|---|---|
| `version` | Compose 文件格式版本（这里是 `"3"`） |
| `services` | **至少声明一个**；服务的逻辑分组 |
| `volumes` | 宿主机磁盘上、宿主与容器（或容器之间）**共享的目录** |
| `networks` | 容器之间、容器与宿主之间的**通信路径与规则**；共享网络区让服务**互相可发现**，私有区则隔离成虚拟沙箱 |

**Listing 9-2 典型三层服务：**

```yaml
services:
    app:
        image: my-js-app
        ...
    backend:
        image: my-boot-app
        ...
    db:
        image: mongo
        ...
```

#### 9.3 Docker Compose Use Cases（p428）

| 场景 | 价值 |
|---|---|
| **Developer environment** | 把"多页的开发者上手指南"压缩成**一个机器可读的 Compose 文件 + 几条命令**；新人一键拉起全部依赖（数据库、消息队列、缓存、Web API、前端……） |
| **Automating test environments** | 为测试套件**定制**创建/销毁环境，是 **CI/CD**（Continuous Deployment / Continuous Integration）的关键一环 |

```bash
docker-compose up
./run_your tests
docker-compose down
```

#### 9.4 Composing Microservice with PostgreSQL Containers（p429）

第 8 章已经跑通了"微服务 + PostgreSQL 全容器化"，本节的改动只是**用 Docker Compose 来编排**。

##### 9.4.1 Composing the Container Topology（p430）

> [!info] 建议复习原书图表：第 410 页 - 图 9-1
> **Composing microservice containers**：Product Web / Product Server 提供业务服务，PostgreSQL 容器提供应用服务（持久化状态）——与图 8-7 同构，差别只是编排方式从一堆 `docker run` 变成一个 YAML。

##### 9.4.2 Understanding the Source Code（p431）

代码在 `ch09\ch09-01`，与 `ch03\ch03-01` 及第 8 章「Microservice and PostgreSQL in Container」基本一致，只关注**用 Compose 编排**这一点。

**Listing 9-3 目录结构（`ch09-01`）：**

```
ch09-01
├── 01-ProductServer
│   ├── Dockerfile
│   ├── pom.xml
│   └── src
│       └── ...
├── 02-ProductWeb
│   ├── Dockerfile
│   ├── pom.xml
│   └── src
│       └── ...
├── README.txt
├── clean.sh
├── docker-compose.yml
├── makeandrun.sh
└── pom.xml
```

> [!note] 关注点
> 关键是 `docker-compose.yml` **和**两个工程目录下的 `Dockerfile`——Compose 负责编排，Dockerfile 负责各自镜像构建。

**Listing 9-4 Compose 文件（`ch09\ch09-01\docker-compose.yml`）：**

```yaml
version: "3"
services:
    db:
        image: "postgres:9.6-alpine"
        container_name: postgres-docker
        volumes:
            - product-data:/var/lib/postgresql/data
        ports:
            - 5432:5432
        environment:
            - POSTGRES_DB=productdb
            - POSTGRES_USER=postgres
            - POSTGRES_PASSWORD=postgre
        networks:
            - ecom-network
    server:
        build: ./01-ProductServer
        image: ecom/product-server
        container_name: product-server
        ports:
            - "8081:8081"
        depends_on:
            - "db"
        environment:
            - DB_SERVER=postgres-docker:5432
            - POSTGRES_DB=productdb
            - POSTGRES_USER=postgres
            - POSTGRES_PASSWORD=postgre
        networks:
            - ecom-network
    web:
        build: ./02-ProductWeb
        image: ecom/product-web
        container_name: product-web
        depends_on:
            - "server"
        ports:
            - "8080:8080"
        environment:
            - acme.PRODUCT_SERVICE_URL=http://product-server:8081/products
        networks:
            - ecom-network
volumes:
    product-data:
networks:
    ecom-network:
```

| 关键字 | 含义 |
|---|---|
| `image:` | 直接用已发布到 **Docker Hub**/私有 registry 的镜像（`db` 用这个） |
| `build:` | 从源码构镜像；值是 Dockerfile 所在**相对目录**（`./01-ProductServer`） |
| `image:` + `build:` 同时存在 | **给构建产物命名**，让别的服务能引用它（`server`/`web` 就是这个套路） |
| `container_name:` | 指定容器名（否则用 Compose 自动生成的名字） |
| `ports:` | 声明式暴露端口，可把宿主端口映射成不同值 |
| `depends_on:` | 依赖顺序：`server` 等 `db`，`web` 等 `server` |
| `environment:` | 环境变量；支持静态值和 `${}` 动态写法 |
| `volumes:`（顶层） | 具名 volume；`product-data` 挂到容器 `/var/lib/postgresql/data` |
| `networks:`（顶层） | 声明网络；同一网络内的服务**用容器名 + 端口**互相访问（如 `product-server:8081`） |

> [!tip] 为什么 `db` 必须在 `server` 之前起来
> Product Server 里有**初始化脚本**，启动时会往库里插初始数据。`depends_on: db` 保证 db 先加载、后卸载。

> [!note] 具名 volume vs 匿名 volume
> Docker 同时管理**具名（named）**和**匿名（anonymous）** volume，都会自动挂到宿主上自动生成的目录里。这里 `product-data` 是具名 volume，只对 `db` 服务可见。

**Listing 9-5 Dockerfile（`ch09\ch09-01\01-ProductServer\Dockerfile`）—— 多阶段构建：**

```dockerfile
FROM maven:3.6.1-jdk-8-slim AS build
RUN mkdir -p /workspace
WORKDIR /workspace
COPY pom.xml /workspace
COPY src /workspace/src
RUN mvn -f pom.xml clean package
FROM openjdk:8-alpine
COPY --from=build /workspace/target/*.jar app.jar
EXPOSE 8081
ENTRYPOINT ["java","-jar","app.jar"]
```

> [!tip] 多阶段构建（multi-stage build）三要点
> 1. 可以有**多个 `FROM`**，每个 `FROM` 开启一个新的 stage，可以用不同基础镜像。
> 2. 用 `AS <NAME>` 给 stage 命名（这里是 `build`），第二阶段的 `COPY --from=build` 按名字引用——**即使以后 Dockerfile 里的指令被重排，`COPY` 也不会断**。
> 3. 只有最后一个 stage 的产物进入最终镜像，Maven/JDK 这些构建期依赖**不会**被打进运行时镜像。

##### 9.4.3 Run Containers Using Docker Compose（p436）

**Listing 9-6 起 **Minikube** + Listing 9-7 脚本：**

```bash
(base) binildass-MacBook-Pro:~ binil$ pwd
/Users/binil
(base) binildass-MacBook-Pro:~ binil$ minikube start
  minikube v1.25.2 on Darwin 12.4
...
  Done! kubectl is now configured to use "minikube" cluster and "default" namespace by default
```

```bash
docker-compose up
```

> [!note] 本章所有例子的前提
> 已执行 `minikube start` 和 `eval $(minikube docker-env)`。

**Listings 9-8 / 9-9 输出要点：**

```bash
[+] Running 0/2
 ⠿ web Error
 ⠿ server Error
[+] Building 58.4s (16/20)
 => [ecom/product-server internal] load build context
 => => transferring context: 5.06kB
 => [ecom/product-web internal] load build context
 => => transferring context: 4.92kB
 => CACHED [ecom/product-web build 2/6] RUN mkdir -p /workspace
 => CACHED [ecom/product-web build 3/6] WORKDIR /workspace
 => CACHED [ecom/product-server build 4/6] COPY pom.xml /workspace
 => [ecom/product-server build 5/6] COPY src /workspace/src
 => [ecom/product-server build 6/6] RUN mvn -f pom.xml clean package
 => [ecom/product-web build 6/6] RUN mvn -f pom.xml clean package         56.6s
...
[+] Building 381.2s (21/21) FINISHED
 => [ecom/product-web stage-1 2/2] COPY --from=build /workspace/target/*.
 => [ecom/product-server] exporting to image
 => => exporting layers
 => => writing image sha256:76407061fc0df84b795e7aa818e4eca8189ba2d4e76f6
 => => naming to docker.io/ecom/product-web
 => => writing image sha256:05dc3a6cbb0248e6353beac61240a7f81155c47264644
 => => naming to docker.io/ecom/product-server
[+] Running 4/2
 ⠿ Network ch09-01_ecom-network  Created
 ⠿ Container postgres-docker     Created
 ⠿ Container product-server      Created
 ⠿ Container product-web         Created
Attaching to postgres-docker, product-server, product-web
postgres-docker  | PostgreSQL Database directory appears to contain a database; Skipping initialization
product-server   |  :: Spring Boot ::                (v3.2.0)
product-server   | 2022-06-04 13:15:31 INFO  StartupInfoLogger.logStarting:55 - Starting EcomProductMicroserviceApplication v0.0.1-SNAPSHOT using Java 1.8.0_212 on 67bec9c678c1 with PID 1 (/app.jar started by root in /)
product-web      | 2022-06-04 13:15:50 INFO  StartupInfoLogger.logStarted:61 - Started EcomProductMicroserviceApplication in 20.779 seconds (JVM running for 24.665)
product-server   | 2022-06-04 13:15:52 INFO  InitializationComponent.init:45 - Start
product-server   | Hibernate: insert into product (code, prodname, price, title) values (?, ?, ?, ?)
product-server   | 2022-06-04 13:15:53 INFO  InitializationComponent.init:74 - End
product-server   | 2022-06-04 13:15:59 INFO  StartupInfoLogger.logStarted:61 - Started EcomProductMicroserviceApplication in 30.06 seconds (JVM running for 33.926)
```

> [!warning] 开头的 `web Error` / `server Error` 不是失败
> `[+] Running 0/2 ⠿ web Error ⠿ server Error` 是**镜像还没构建出来**时 Compose 尝试启动容器失败的输出；紧接着 `[+] Building` 完成构建后，`[+] Running 4/2` 里容器就都 Created 了。三个例子（9-8/9-16/9-24/9-34）开头都有这两行，**看到不要慌**。

> [!tip] 用日志确认依赖链真的生效
> `product-web` 在 `13:15:50` 启动完成（20.779s），`product-server` 的 `InitializationComponent Start` 在 `13:15:52`、`End` 在 `13:15:53`，server 自身 `Started` 在 `13:15:59`（30.06s）——**server 的初始化插库发生在 web 起来之后**，说明 `depends_on` 只保证启动顺序，不保证"服务就绪"。这是 Compose 的经典陷阱。

> [!warning] Minikube + Mac 上的凭据助手报错
> 作者第一次构建时遇到：`exec: "docker-credential-desktop.exe": executable file not found in $PATH, out:`。
> 解法：把 `~/.docker/config.json` 里的 **`credsStore` 改成 `credStore`**（`sudo nano ~/.docker/config.json`，Control+X → Y 保存），然后**新开一个终端**并重新 `eval $(minikube docker-env)`。

##### 9.4.4 Testing the Microservice Containers（p441）

```bash
(base) binildass-MacBook-Pro:ch07-02 binil$ minikube ip
192.168.64.5
```

访问 `http://192.168.64.5:8080/product.html`；查容器 ID / 看日志的方法见第 8 章。

**Listing 9-11 清理脚本（`ch09\ch09-01\clean.sh`）：**

```bash
docker-compose down
docker rmi -f ecom/product-web
docker rmi -f ecom/product-server
```

**Listing 9-12 清理输出（注意网络名带目录前缀）：**

```bash
[+] Running 4/4
 ⠿ Container product-web         Removed 0.3s
 ⠿ Container product-server      Removed 0.3s
 ⠿ Container postgres-docker     Removed 0.2s
 ⠿ Network ch09-01_ecom-network  Removed 0.0s
Untagged: ecom/product-web:latest
Deleted: sha256:76407061fc0df84b795e7aa818e4eca8189ba2d4e76f6cc9adbb1d34aa14a1c3
Untagged: ecom/product-server:latest
Deleted: sha256:05dc3a6cbb0248e6353beac61240a7f81155c4726464457eec808fa06f08bebd
```

> [!tip] Compose 的命名规则
> 网络名是 **`<目录名>_<网络名>`**：`ch09-01_ecom-network`。所以每个例子目录不同，网络互不冲突，可以同时跑。

**Listing 9-13 服务端退出码：**

```
product-web exited with code 143
product-web exited with code 0
product-server exited with code 143
product-server exited with code 0
postgres-docker  | LOG:  database system is shut down
postgres-docker exited with code 0
```

> [!note] 退出码 143 是什么
> **143 = 128 + 15**，即进程收到 **SIGTERM**（15）后退出——`docker-compose down` 先发 SIGTERM 让应用优雅关闭，随后容器正常退出（code 0）。这是**正常关停**的标志，不是崩溃。

#### 9.5 Composing Microservice with MongoDB Containers（p444）

复用第 3 章「Microservices Using MongoDB with CrudRepository」，把第 8 章的全容器化部署改成 **Compose 编排**。

##### 9.5.1 Composing the Container Topology（p444）

> [!info] 建议复习原书图表：第 425 页 - 图 9-2
> **Composing microservice containers**：Product Web / Product Server 提供业务服务，数据库容器提供应用服务（持久化状态）。

> [!warning] 图 9-2 的说明文字写错了数据库类型
> 正文说 "the **PostgreSQL** container provides application services"，但本节的数据库是 **MongoDB**（见 Listing 9-14 的 `image: mongo:3.6`）。原书从上一节复制说明时忘了改。

##### 9.5.2 Understanding the Source Code（p445）

代码在 `ch09\ch09-02`；`web` 服务段与 Listing 9-4 完全相同，不重复。**Listing 9-14 只列变化部分：**

```yaml
version: "3"
services:
    db:
        image: mongo:3.6
        container_name: mongo
        ports:
            - "27017:27017"
        volumes:
            - "db-data:/data/db"
        networks:
            - ecom-network
    server:
        build: ./01-ProductServer
        image: ecom/product-server
        container_name: product-server
        ports:
            - "8081:8081"
        depends_on:
            - "db"
        networks:
            - ecom-network
        environment:
            - spring.data.mongodb.uri=mongodb://192.168.64.5:27017/test
    web:
        ...
volumes:
    db-data:
        driver: local
        driver_opts:
            o: bind
            type: none
            device: /home/docker/binil/mongodata
networks:
    ecom-network:
```

> [!tip] 这是 bind mount 式的具名 volume
> `db-data` 虽然是具名 volume，但通过 `driver: local` + `driver_opts`（`o: bind` / `type: none` / `device: <宿主路径>`）实际是**把宿主目录 bind 进来**。等价于 `docker run -v /home/docker/binil/mongodata:/data/db`。

> [!warning] MongoDB URI 里写死了 Minikube IP
> `spring.data.mongodb.uri=mongodb://192.168.64.5:27017/test` —— 用的是 **Minikube 的 IP**（宿主侧端口映射 27017），而**不是**容器名 `mongo`。这和 9.4 里用 `postgres-docker:5432` 的做法不一致：一旦 Minikube IP 变了就断。生产写法应该用 `mongodb://mongo:27017/test`。

> [!note] 目录可以直接复用第 8 章建好的
> `/home/docker/binil/mongodata` 是在 **Minikube VM** 里自动创建的（第 8 章例子跑过就有了）。原书给的"取巧办法"：先跑第 8 章那个例子，**不要重启 Minikube**，再跑本例。同理，**停掉 Minikube 后数据全丢**。

##### 9.5.3 Run Containers Using Docker Compose（p447）

**Listing 9-15 在 VM 里手工建目录：**

```bash
(base) binildass-MacBook-Pro:mongodata binil$ minikube ssh
$ pwd
/home/docker
$ cd /home/docker
$ mkdir -p binil/mongodata
$ ls
binil
$ cd binil/mongodata/
$ ls
$ pwd
/home/docker/binil/mongodata
```

**Listing 9-16 构建并启动（关键输出）：**

```
[+] Building 324.8s (21/21) FINISHED
 => [ecom/product-server build 6/6] RUN mvn -f pom.xml clean package
 => [ecom/product-web build 6/6] RUN mvn -f pom.xml clean package
 => => writing image sha256:dc88e223b86907868d6e9ed2bd9837295b26afed551f3
 => => naming to docker.io/ecom/product-web
 => => writing image sha256:d1ec2ce63b03cb6df7eaeee522fe271c0ac24d76b8f47
 => => naming to docker.io/ecom/product-server
[+] Running 4/2
 ⠿ Network ch09-02_ecom-network  Created
 ⠿ Container mongo               Created
 ⠿ Container product-server      Created
 ⠿ Container product-web         Created
Attaching to mongo, product-server, product-web
mongo           | 2022-06-04T14:57:12.181+0000 I CONTROL  [initandlisten] MongoDB starting : pid=1 port=27017 dbpath=/data/db 64-bit host=872d52dbcb22
product-web     | 2022-06-04 14:57:24 INFO  StartupInfoLogger.logStarted:61 - Started EcomProductMicroserviceApplication in 9.386 seconds (JVM running for 11.156)
product-server  | 2022-06-04 14:57:25 INFO  StartupInfoLogger.logStarted:61 - Started EcomProductMicroserviceApplication in 10.909 seconds (JVM running for 12.848)
```

> [!tip] Mongo 启动日志里能看到 dbpath
> `dbpath=/data/db` —— 正是 volume 挂载点，可以用来确认 bind mount 生效。

##### 9.5.4 Testing the Microservice Containers（p450）

访问 `http://192.168.64.5:8080/product.html`；`clean.sh` 与 9-11 相同。

**Listing 9-19 清理输出：**

```
 ⠿ Container product-web         Removed
 ⠿ Container product-server      Removed
 ⠿ Container mongo               Removed
 ⠿ Network ch09-02_ecom-network  Removed
Untagged: ecom/product-web:latest
Deleted: sha256:dc88e223b86907868d6e9ed2bd9837295b26afed551f37f...
Untagged: ecom/product-server:latest
Deleted: sha256:d1ec2ce63b03cb6df7eaeee522fe271c0ac24d76b8f47be...
```

> [!warning] Listing 9-19 输出行粘连
> `[+] Running 3/3` 和 `[+] Running 4/4oduct-web         Removed` 两行混在一起了（后者前半截应该是 ` ⠿ Container pr`）。PDF 抽取/排版导致的拼接错误。

#### 9.6 Composing Microservice with PostgreSQL and Kafka（p452）

在第 8 章「Microservice and PostgreSQL in Container」基础上，让容器之间通过**消息中间件 [[Kafka]]** 通信，并全部用 Compose 编排。

##### 9.6.1 Composing the Container Topology（p452）

> [!info] 建议复习原书图表：第 433 页 - 图 9-3
> **Composing microservice containers**：Product Web / Product Server 提供业务服务，数据库容器提供应用服务；**Kafka 容器提供基础设施服务（infrastructure services）**，所以不画在任何具体业务微服务里。

> [!warning] 图 9-3 的说明文字又写错了数据库类型
> 正文说 "the **Mongo** container provides application services"，但本节是 PostgreSQL（Listing 9-21 里是 `postgres:9.6-alpine`）。与图 9-2 的错误正好反过来。

##### 9.6.2 Understanding the Source Code（p453）

**Listing 9-20 目录结构（`ch09-03`）：**

```
ch09-03
├── 01-ProductServer
│   ├── pom.xml
│   └── src
│       └── ...
├── 02-ProductWeb
│   ├── pom.xml
│   └── src
│       └── ...
├── kafka-request-reply-util
│   ├── pom.xml
│   └── src
│       └── ...
├── README.txt
├── clean.sh
├── docker-compose.yml
├── makeandrun.sh
├── pom.xml
├── server.Dockerfile
└── web.Dockerfile
```

> [!note] 与前两例的目录差异
> 前两例 Dockerfile 放在各自子目录下（`build: ./01-ProductServer`）；本例 Dockerfile 提到**父目录**并改名 `server.Dockerfile` / `web.Dockerfile`，因为要多引入 `kafka-request-reply-util` 这个**公共库**（第 4-5 章用过的 request-reply 工具库），构建上下文必须是父目录。

**Listing 9-21 Compose 文件（`ch09\ch09-03\docker-compose.yml`）：**

```yaml
version: "3"
services:
    zookeeper:
        image: bitnami/zookeeper:latest
        container_name: zookeeper
        ports:
            - '2181:2181'
        networks:
            - ecom-network
        environment:
            - ALLOW_ANONYMOUS_LOGIN=yes
    kafka:
        image: bitnami/kafka:latest
        container_name: kafka
        ports:
            - '9092:9092'
        networks:
            - ecom-network
        environment:
            - KAFKA_CFG_ZOOKEEPER_CONNECT=zookeeper:2181
            - ALLOW_PLAINTEXT_LISTENER=yes
        depends_on:
            - zookeeper
    db:
        image: "postgres:9.6-alpine"
        container_name: postgres-docker
        volumes:
            - product-data:/var/lib/postgresql/data
        ports:
            - 5432:5432
        environment:
            - POSTGRES_DB=productdb
            - POSTGRES_USER=postgres
            - POSTGRES_PASSWORD=postgre
        networks:
            - ecom-network
    server:
        build:
            context: .
            dockerfile: server.Dockerfile
        image: ecom/product-server
        container_name: product-server
        ports:
            - "8081:8081"
        depends_on:
            - "db"
        environment:
            - DB_SERVER=postgres-docker:5432
            - POSTGRES_DB=productdb
            - POSTGRES_USER=postgres
            - POSTGRES_PASSWORD=postgre
            - spring.kafka.bootstrap-servers=kafka:9092
        networks:
            - ecom-network
    web:
        build:
            context: .
            dockerfile: web.Dockerfile
        image: ecom/product-web
        container_name: product-web
        depends_on:
            - "server"
        ports:
            - "8080:8080"
        environment:
            - spring.kafka.bootstrap-servers=kafka:9092
        networks:
            - ecom-network
volumes:
    product-data:
networks:
    ecom-network:
```

| 新增服务 | 镜像 | 关键配置 |
|---|---|---|
| `zookeeper` | `bitnami/zookeeper:latest` | 端口 2181；`ALLOW_ANONYMOUS_LOGIN=yes` |
| `kafka` | `bitnami/kafka:latest` | 端口 9092；`KAFKA_CFG_ZOOKEEPER_CONNECT=zookeeper:2181`；`ALLOW_PLAINTEXT_LISTENER=yes`；`depends_on: zookeeper` |

> [!tip] `build:` 的两种写法
> - 简写：`build: ./01-ProductServer`（目录下找默认 Dockerfile）
> - 完整：`build: { context: ., dockerfile: server.Dockerfile }`（指定上下文 + 文件名）
> 本例用完整写法，因为 Dockerfile 在上下文根目录且文件名自定义。

> [!tip] Kafka 地址用的是容器名
> `spring.kafka.bootstrap-servers=kafka:9092` —— web 和 server 都通过 Compose 网络的 DNS 找到 `kafka` 容器。**注意**：9092 是**容器内部端口**，不是宿主映射端口。

**Listing 9-22 三阶段 Dockerfile（`ch09\ch09-03\server.Dockerfile`）：**

```dockerfile
FROM maven:3.6.1-jdk-8-slim AS prebuild
RUN mkdir -p /workspace
WORKDIR /workspace
COPY ./kafka-request-reply-util .
RUN mvn clean install
FROM maven:3.6.1-jdk-8-slim AS build
COPY --from=prebuild /root/.m2 /root/.m2
COPY ./01-ProductServer .
RUN mvn clean package
FROM openjdk:8-alpine
COPY --from=build ./target/*.jar app.jar
EXPOSE 8081
ENTRYPOINT ["java","-jar","app.jar"]
```

> [!tip] 三阶段各自干什么
> 1. **`prebuild`**：构建 `kafka-request-reply-util` 公共库并 `mvn clean install`。
> 2. **`build`**：`COPY --from=prebuild /root/.m2 /root/.m2` —— 把上一步装好的**本地 Maven 仓库**整体搬过来，这样构建 Product Server 时才能解析到那个私有依赖；然后 `mvn clean package`。
> 3. **最后一阶段**：`openjdk:8-alpine` 只装运行所需的 jar。
>
> 关键点：**`COPY --from` 不只拷 jar，也可以拷 `/root/.m2` 整个仓库**——这是多模块/私有依赖在容器构建里的通用技巧。

##### 9.6.3 Run Containers Using Docker Compose（p459）

`makeandrun.sh` 内容依然只有一行 `docker-compose up`。

**Listings 9-24 ~ 9-27（构建四个阶段 + 五个容器起来）：**

```
# 9-24 prebuild 阶段
[+] Building 145.4s (12/24)
 => CACHED [ecom/product-web prebuild 2/5] RUN mkdir -p /workspace
 => CACHED [ecom/product-web prebuild 3/5] WORKDIR /workspace
 => [ecom/product-web prebuild 4/5] COPY ./kafka-request-reply-util .
 => [ecom/product-web prebuild 5/5] RUN mvn clean install

# 9-25 build 阶段
 => CACHED [ecom/product-server build 2/4] COPY --from=prebuild /root/.m2
 => [ecom/product-server build 3/4] COPY ./01-ProductServer
 => [ecom/product-server build 4/4] RUN mvn clean package

# 9-26 打包收尾
 => [ecom/product-web build 4/4] RUN mvn clean package
 => [ecom/product-web stage-2 2/2] COPY --from=build ./target/*.jar app.j
 => [ecom/product-web] exporting to image
 => => writing image sha256:7c979090f142559b149b6b7f1518189fb33a85af0eadd
 => => naming to docker.io/ecom/product-web

# 9-27 完成
[+] Building 480.1s (24/25)
 ⠿ Network ch09-03_ecom-network  Created  0.1s
 ⠿ Container zookeeper           Created  0.1s
 ⠿ Container postgres-docker     Created  0.0s
 ⠿ Container product-server      Created  0.0s
 ⠿ Container kafka               Created  0.0s
 ⠿ Container product-web         Created  0.0s
Attaching to kafka, postgres-docker, product-server, product-web, zookeeper
postgres-docker  | PostgreSQL Database directory appears to contain a database; Skipping initialization
zookeeper        | zookeeper 12:40:10.68 Welcome to the Bitnami zookeeper container
kafka            | [2022-06-05 12:40:16,663] INFO Session establishment complete on server zookeeper/172.19.0.3:2181, session id = 0x1000008b2470000, negotiated timeout = 18000 (org.apache.zookeeper.ClientCnxn)
kafka            | [2022-06-05 12:40:16,667] INFO [ZooKeeperClient Kafka server] Connected. (kafka.zookeeper.ZooKeeperClient)
product-web      | 2022-06-05 12:40:26 INFO  StartupInfoLogger.logStarted:61 - Started EcomProductWebMicroserviceApplication in 10.874 seconds (JVM running for 14.179)
product-server   | 2022-06-05 12:40:33 INFO  StartupInfoLogger.logStarted:61 - Started EcomProductServerMicroserviceApplication in 17.581 seconds (JVM running for 21.825)
product-web      | 2022-06-05 12:40:42 INFO  ProductRestController.getAllProducts:77 - Start
product-web      | 2022-06-05 12:40:42 INFO  ProductRest Controller.getAllProducts:111 - Ending
```

> [!tip] 判断 Kafka 真的连上了看这两行
> `Session establishment complete on server zookeeper/172.19.0.3:2181` + `[ZooKeeperClient Kafka server] Connected.` —— 说明 [[Kafka]] 通过 Compose 网络找到了 [[Zookeeper]]（`172.19.0.3` 是它在 `ch09-03_ecom-network` 里的 IP）。

> [!note] 容器创建顺序 ≠ depends_on 顺序
> 输出里是 zookeeper → postgres-docker → product-server → kafka → product-web，但 `server` 依赖 `db`、`kafka` 依赖 `zookeeper`。Compose 创建容器的顺序与依赖图**不完全一致**（依赖只保证启动先后）。

##### 9.6.4 Testing the Microservice Containers（p464）

访问 `http://192.168.64.5:8080/product.html`。

**Listing 9-29 清理脚本**（同前，只 `docker-compose down` + 删两个镜像）。**Listing 9-30 / 9-31 输出：**

```
[+] Running 6/5
 ⠿ Container kafka               Removed   1.1s
 ⠿ Container product-web         Removed   0.3s
 ⠿ Container product-server      Removed   0.3s
 ⠿ Container postgres-docker     Removed   0.1s
 ⠿ Container zookeeper           Removed   0.5s
 ⠿ Network ch09-03_ecom-network  Removed   0.0s
```

```
product-web exited with code 143
product-server exited with code 143
kafka            | [2022-06-05 12:44:34,332] INFO [KafkaServer id=1001] shut down completed (kafka.server.KafkaServer)
postgres-docker  | LOG:  database system is shut down
kafka exited with code 143
zookeeper exited with code 143
```

> [!warning] Listing 9-30 的提示符笔误
> `pwd` 显示 `/Users/binil/.../ch09-03`，但提示符写 `ch09-01`；且 `postgres-docker exited with code 0` 在日志里**重复出现两次**。

#### 9.7 Composing Microservices with MongoDB and Kafka（p467）

复用第 3 章「Microservices Using MongoDB with CrudRepository」的两个微服务，但**改用 [[Kafka]] 消息通道通信**（不再用 REST）。

##### 9.7.1 Composing the Container Topology（p467）

> [!info] 建议复习原书图表：第 447 页 - 图 9-4
> **Composing microservice containers**：Product Web / Product Server 提供业务服务，**Mongo 容器**提供应用服务；**Kafka 容器**提供基础设施服务，不归属任何具体业务微服务。

##### 9.7.2 Understanding the Source Code（p468）

Compose 文件与 Listing 9-21 大部分相同，**Listing 9-32 只列变化**：

```yaml
version: "3"
services:
...
    db:
        image: mongo:3.6
        container_name: mongo
        ports:
            - "27017:27017"
        networks:
            - ecom-network
...
```

> [!note] Mongo 配置反而更简单了
> 原书明确说：这里的 MongoDB 配置比 9.5 那版**更简单**——没有 `volumes`（没有 `db-data` bind mount），也没有 `spring.data.mongodb.uri` 写死 IP 之类的环境变量。Dockerfile 与 Listing 9-22 一样是**三阶段构建**。

##### 9.7.3 Run Containers Using Docker Compose（p469）

**Listing 9-33 脚本仍是一行：**
```bash
docker-compose up
```

**Listing 9-34 输出要点：**

```
[+] Building 402.1s (24/25)
 => [ecom/product-server prebuild 4/5] COPY ./kafka-request-reply-util
 => [ecom/product-server prebuild 5/5] RUN mvn clean install
 => [ecom/product-server build 2/4] COPY --from=prebuild /root/.m2 /root/
 => [ecom/product-server build 3/4] COPY ./01-ProductServer.
 => [ecom/product-web build 4/4] RUN mvn clean package
 => [ecom/product-web stage-2 2/2] COPY --from=build ./target/*.jar app.j
 => [ecom/product-server] exporting to image
[+] Running 6/4
 ⠿ Network ch09-04_ecom-network  Created
 ⠿ Container mongo               Created
 ⠿ Container zookeeper           Created
 ⠿ Container kafka               Created
 ⠿ Container product-server      Created
 ⠿ Container product-web         Created
Attaching to kafka, mongo, product-server, product-web, zookeeper
zookeeper       | zookeeper 13:38:33.77 Welcome to the Bitnami zookeeper container
mongo           | 2022-06-05T13:38:34.066+0000 I CONTROL  [initandlisten] MongoDB starting : pid=1 port=27017 dbpath=/data/db 64-bit host=87f677f2efd6
kafka           | kafka 13:38:35.16 Welcome to the Bitnami kafka container
kafka           | kafka 13:38:35.60 INFO  ==> ** Starting Kafka **
kafka           | [2022-06-05 13:38:39,863] INFO [ZooKeeperClient Kafka server] Waiting until connected. (kafka.zookeeper.ZooKeeperClient)
product-server  | 2022-06-05 13:38:40 INFO  StartupInfoLogger.logStarting:55 - Starting EcomProductServerMicroserviceApplication v0.0.1-SNAPSHOT using Java 1.8.0_212 on 0ee4c7da5620 with PID 1 (/app.jar started by root in /)
```

##### 9.7.4 Testing the Microservice Containers（p472）

**Listing 9-35 取 IP + 访问：**

```bash
(base) binildass-MacBook-Pro:ch07-02 binil$ minikube ip
192.168.64.5
```

访问 `http://192.168.64.5:8080/product.html`。

**Listing 9-36 清理脚本（`ch09\ch09-04\clean.sh`）：**

```bash
docker-compose down
docker rmi -f ecom/product-server
docker rmi -f ecom/product-web
```

**Listing 9-37 清理输出：**

```
[+] Running 6/5
 ⠿ Container kafka               Removed      1.5s
 ⠿ Container product-web         Removed      0.4s
 ⠿ Container product-server      Removed      0.4s
 ⠿ Container mongo               Removed      0.3s
 ⠿ Container zookeeper           Removed      0.5s
 ⠿ Network ch09-04_ecom-network  Removed      0.0s
Untagged: ecom/product-server:latest
Deleted: sha256:d0cb4d2302a2891120ae3f5b28616ebaaa85a5f25177f2c...
Untagged: ecom/product-web:latest
Deleted: sha256:b54513d0dc3a3d5b791c988114aebb7c46dbfee106d6f0d...
```

> [!note] 本例 clean.sh 的删镜像顺序反了
> 9-11 / 9-29 先删 `product-web` 后删 `product-server`，本例（9-36）反过来。功能上无差别，属于原书不一致。

#### 9.8 Summary（p474）

- 第 7 章引入 Docker 容器，第 8 章用容器管微服务，**第 9 章用 **Docker Compose** 管"业务微服务 + 应用服务 + 基础设施服务"的依赖与生命周期**。
- 不必止步于 Docker，还可以用更完整的容器编排工具（不止 [[Kubernetes]]）——下一章就做这个。

---

### Chapter 10 Microservices with Kubernetes（p475）

> [!abstract] 本章主线
> 服务拆得越细，**活动部件（moving parts）越多、部件之间的连接越多，故障的爆炸半径（blast area）反而越大**。单体时代只要管 .jar；微服务时代还要管**静态形态（.jar + 镜像）**和**动态形态（容器）**。[[Kubernetes]] 就是管理这两类形态的工具集与生态。本章覆盖：
> 1. Kubernetes 架构
> 2. 若干部署要点
> 3. 流量与状态管理
> 4. 在 K8s 里编排微服务 + 数据库容器
> 5. 跨容器演示完整 CRUD

> [!note] 复杂度增长是非线性的
> 原书明确说：复杂度增长**超过**新增元素的比例（more than proportional）。单体扩容要么垂直扩（加硬件），要么水平扩（加副本）；微服务这些原则仍然适用，但复杂度成倍上升。

#### 10.1 The World of Kubernetes（p476）

把单体拆成可独立部署的微服务 → 打成容器镜像 → 实例化成容器：每个微服务是**独立进程**，通过**定义良好的接口（API）**互相通信。

> [!info] 建议复习原书图表：第 457 页 - 图 10-1
> **The Kubernetes ecosystem**：Kubernetes 生态全景图。

跑容器就像跑进程，需要一堆"家务活（housekeeping）"：启停容器化应用、滚动更新、维持服务水平、按负载伸缩、保护访问等。Kubernetes 就是帮你做这些的。

#### 10.2 Kubernetes Architecture（p477）

Kubernetes 是**容器编排器（container orchestrator）**。架构由多个 node 组成，分 **master node** 和 **worker node**：master 托管 **Control Plane**，worker 托管你真正的容器应用。

> [!info] 建议复习原书图表：第 458 页 - 图 10-2
> **The Kubernetes architecture**：master/Control Plane 与 worker node 的分工图。

##### 10.2.1 The Control Plane（p478）

| 组件 | 职责 |
|---|---|
| **Kubernetes API server** | 开发者和 Control Plane 其他组件都通过它与 Control Plane 通信 |
| **The Scheduler** | 把作业/工作负载调度到集群的 worker node 上 |
| **The Control Manager** | 集群级功能：复制实例、跟踪 worker node 等 |
| **etcd** | 可靠、分布式、持久的数据存储，保存集群配置 |

##### 10.2.2 The Node（p479）

worker node 跑你的容器化应用，主要组件：

| 组件 | 职责 |
|---|---|
| **Container runtime** | 真正跑容器的东西（Docker、rkt 等） |
| **The Kubelet** | 与 Control Plane 的 API server 对话，管理所在 node 上的容器 |
| **The kube-proxy** | 即 Kubernetes Service Proxy，在应用组件之间做**网络流量负载均衡** |

#### 10.3 Kubernetes Deployment（p479）

##### 10.3.1 Containers（p480）

容器是 Kubernetes 里**最基本的工作单元**；任何跑在 K8s 里的工作负载都必须跑在容器里（Docker / rkt / Virtlet 管的 VM 都算）。

Kubernetes 编排容器时需要额外信息——**重启策略（restart policy）、存活探针（liveness probe）**等。这些额外需求被抽象成了 **pod**。

##### 10.3.2 Pods（p480）

> [!info] 建议复习原书图表：第 461 页 - 图 10-3
> **Kubernetes deployment**：pod 作为容器的包装层。

- Pod 是 Kubernetes 里**最小的可部署单元**，是**一个或多个运行中容器的包装**。
- 什么时候把多个容器放同一个 pod？当它们**需要在同一主机上运行、需要高效通信、要保证数据局部性（data locality）**时。
- 好处：**进程隔离**；排障更容易——**不同进程的日志不会混在一起**。

> [!tip] sidecar 是典型的多容器 pod
> 原书举的例子：日志/数据变更的 watcher 可以和主容器放在同一个 pod 里——这就是 **sidecar 容器**。

##### 10.3.3 ReplicaSets（p481）

- 可以**命令式或声明式**定义和创建 ReplicaSet。
- ReplicaSet = **一组带版本历史（revision history）的 pod 副本**。
- 它的工作：持续监控运行中的 pod 列表，确保**符合某规格的 pod 数量始终等于期望数量**。
- ReplicaSet 定义：pod 内容器用哪些镜像、集群里跑多少个 pod 实例等。

##### 10.3.4 Deployment（p481）

> [!info] 建议复习原书图表：第 462 页 - 图 10-4
> **Kubernetes deployment across nodes**：Deployment 把 pod 副本分布到多个集群 node 上。

#### 10.4 Accessing Kubernetes Services（p482）

##### 10.4.1 Accessing Kubernetes Deployments（p482）

- Pod 是**临时资源**：为了匹配部署描述符里的期望状态，pod 会被不断创建和销毁。
- 用 Deployment 跑应用，pod 会被**动态创建和销毁**；每个 pod 创建时拿到**自己的 IP**。
- 某一时刻运行的一组 pod，和下一时刻运行同一应用的 pod 可能**完全不同**。

##### 10.4.2 Kubernetes Service（p483）

Pod IP 不能依赖，因为 pod 可以被杀死/扩缩容。Pod 有三个本质特征：

| 特征 | 说明 |
|---|---|
| **Pods are ephemeral**（短暂） | 像"**银行柜员**"——你不会每次都被同一个柜员服务；扩缩容或崩溃时 pod 会来来去去、可能被重建 |
| **Post create IP** | Kubernetes 是在 pod **被调度并启动之后**才分配 IP，客户端**无法预先知道** |
| **Dynamic IP list** | 扩容后同一服务有多个 pod，每个都有自己的 IP；客户端绑定一个**动态 IP 列表**不现实，应当通过**单一地址**访问 |

> [!info] 建议复习原书图表：第 465 页 - 图 10-5
> **Kubernetes services**：浏览器/客户端只需要知道**前端微服务（Product Web）的 service 名**；同理前端只需要知道**后端微服务（Product Server）的 service 名**——这就是 Service 屏蔽动态 pod IP 的价值。

#### 10.5 Traffic Routing to Kubernetes（p486）

##### 10.5.1 Cluster IP（p486）

只能在**集群内部**访问，没有外部访问。

**Listing 10-1：**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: product-web
spec:
  selector:
    app: product-web
  type: ClusterIP
  ports:
  - name: http
    port: 80
    targetPort: 80
    protocol: TCP
```

> [!info] 建议复习原书图表：第 467 页 - 图 10-6
> **Kubernetes proxy to ClusterIP**：通过 `kubectl proxy` 在 localhost 与 Kubernetes API server 之间建一个**应用级网关**，所有入站数据从一个端口进，转发到远端 K8s API server 端口。

```bash
(base) binildass-MacBook-Pro:ch10-01 binil$ kubectl proxy --port=8080
```

> [!warning] Listing 10-1 的端口号与本章实际例子不一致
> 这里写的是 `port: 80 / targetPort: 80`，但本章实际的 Product Web 用的都是 **8080**（见 Listing 10-6 / 10-7）。这段是通用示意片段，不要照抄到实际工程里。

##### 10.5.2 NodePorts（p487）

每个集群 node **在自己身上开一个端口**（名字由来），把收到的流量重定向到对应 service。服务既可以通过集群内部 IP+端口访问，也可以通过**所有 node/VM 上的专用端口**访问。NodePort 是**最原始（most primitive）**的把外部流量直接引入服务的方式。

**Listing 10-2：**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: product-server-nodeport
spec:
  selector:
    app: product-server
  ports:
    - nodePort: 30002
      port: 8081
      targetPort: 8081
  type: NodePort
```

> [!warning] nodePort 取值范围
> 只能用 **30000 ~ 32767**；不指定则由系统**随机分配**。

> [!info] 建议复习原书图表：第 469 页 - 图 10-7
> **Node port in Kubernetes**：外部流量 → node 的 30002 → service → pod 的 8081。

##### 10.5.3 Load Balancer（p489）

用负载均衡器把服务**暴露到 Internet**，由 K8s 所运行的云基础设施提供一个**专用 LB**。

**Listing 10-3：**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: product-web
spec:
  selector:
    app: product-web
  type: LoadBalancer
  ports:
    - port: 8765
      targetPort: 80
```

> [!warning] LoadBalancer 的缺点
> 你暴露的**每个服务都会拿到自己的 IP 地址**，而且**每个暴露的服务都要为各自的 LB 付费**。

> [!info] 建议复习原书图表：第 470 页 - 图 10-8
> **Load balancer in Kubernetes**：云厂商 LB → service → pods。

##### 10.5.4 Ingress（p490）

**Listing 10-4 定义带两条规则的 Ingress：**

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ingress-service
  annotations:
    kubernetes.io/ingress.class: nginx
spec:
  rules:
    - host: "adminer.acme.test"
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: adminer
                port:
                  number: 8080
    - host: "products.acme.test"
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: product-web
                port:
                  number: 8080
```

> [!tip] 规则语义
> 请求 host 为 `products.acme.test` 的 HTTP 请求 → 转发到 `product-web` 服务的 8080 端口；host 为 `adminer.acme.test` → 转发到 `adminer` 服务的 8080 端口。**一个 Ingress 按 host 分发到多个 service**，这正是它比 LoadBalancer 省钱的原因。

> [!info] 建议复习原书图表：第 471 页 - 图 10-9
> **Ingress in Kubernetes**：Ingress controller 统一入口，按 host/path 路由到后端 service。

> [!note] 四种暴露方式对比
> | 方式 | 访问范围 | 成本/特点 |
> |---|---|---|
> | ClusterIP | 仅集群内 | 默认，最省 |
> | NodePort | 集群外（node IP:30000+） | 最原始，端口范围受限 |
> | LoadBalancer | Internet | 每个服务一个 LB，要付费 |
> | Ingress | Internet（按 host/path 复用） | 一个入口服务多 service |

#### 10.6 State Management（p492）

##### 10.6.1 Scale Out vs. State Management（p492）

弹性扩容架构是理想的，但**状态管理**带来麻烦。真正无状态的组件就像"**银行柜员**"——每次不一定由同一个人服务你，后续任何一笔交易都可以由同类组件的**任意实例**处理。

> [!note] 推论
> 除了**客户端设备**和**持久化存储**，中间每一层组件都必须是无状态的。
> - 客户端层不能避免状态（否则无法做个性化，用户体验受损）。
> - 非平凡应用总得管某种状态，通常放在**数据库**里。

##### 10.6.2 StatefulSets（p493）

> [!info] 建议复习原书图表：第 474 页 - 图 10-10
> **Kubernetes stateful sets**：有状态工作负载（如数据库）用 StatefulSet 而非 Deployment 来部署。

##### 10.6.3 Persistent Volume Claim（p495）

**PVC 是 pod 对存储的"需求声明"**——在 pod 生命周期的某个时刻这个需求会得到满足。PVC 承诺它终将"翻译"成某个**平台特定的存储卷**，并带有所定义的特征：**class（类）、size（大小）、access mode（访问模式）**。

| 访问模式 | 含义 |
|---|---|
| **ROX** | ReadOnlyMany |
| **RWO** | ReadWriteOnce |
| **RWX** | ReadWriteMany |

> [!tip] PVC 的价值是解耦
> 应用只说"我需要默认 class、大小为 Y 的持久存储"；到运行时再链接 **EBS 设备**或 **EFS 存储**等具体实现——**两种情况下核心 manifest 完全一样**。

##### 10.6.4 Persistent Volume（p495）

PV 是集群里**由 server/storage/cluster 管理员预置**、或用 **storage class 动态预置**的一块存储。它是集群里的一种**资源，就像 node 一样**。PV 就是你请求后 K8s 实际给你的东西；如果 K8s 没有你要的，它会**尝试即时创建**。

#### 10.7 Kubernetes Clusters（p496）

Kubernetes 集群是一组运行容器化应用的 node，可以跨**虚拟机、物理机、云、本地**多种环境。从零建集群**并不轻松**，且可选工具和方案众多。

##### 10.7.1 Minikube（p496）

- **Minikube** 是 **local Kubernetes**，容易搭出**单节点本地集群**。
- 价值：加快开发者机器上 **code → test → deploy → debug** 的循环；让开发者能在 **Windows 和 Mac**（应用开发者最偏好的开发机系统）上开发测试容器化应用。
- 安装与启动详见 Appendix E。

#### 10.8 Microservices and MongoDB in Kubernetes（p496）

复用第 3 章「Microservices Using MongoDB and CrudRepository」，Product Web / Product Server 用 REST 通信，provider 连 [[MongoDB]]，**用 volumes 持久化 Mongo 数据**。

##### 10.8.1 Design Microservices Deployment Topology（p497）

> [!info] 建议复习原书图表：第 477 页 - 图 10-11
> **Kubernetes-based deployment topology for microservices**：拓扑沿用第 9 章图 9-2，唯一变化是改用 Kubernetes。Product Web / Product Server 提供业务服务，Mongo 提供应用服务（持久化状态）。

##### 10.8.2 Understanding the Source Code（p498）

代码在 `ch10\ch10-01`；业务逻辑与 `ch03\ch03-02` 相同，Docker 部署见第 8 章图 8-9，Compose 部署见第 9 章图 9-2，所以本节只看 K8s 特有部分。

**Listing 10-5 目录结构：**

```
./ch10-01/
├── 01-ProductServer
│   ├── pom.xml
│   └── src
│       └── ...
├── 02-ProductWeb
│   ├── pom.xml
│   └── src
│       └── ...
├── Dockerfile
├── README.txt
├── clean.sh
├── makeandrun.sh
├── mongo-deployment.yml
├── mongo-service.yml
├── mongo-volume-claim.yml
├── mongo-volume.yml
├── pom.xml
├── product-server-deployment.yml
├── product-server-service.yml
├── product-web-deployment.yml
└── product-web-service.yml
```

> [!note] K8s 资源通过 manifest 创建
> 把 JSON/YAML manifest **POST 到 Kubernetes 的 REST endpoint** 来创建资源——好处是这些定义可以**纳入版本控制**。

> [!tip] 为什么每一层用独立 pod
> 虽然可以把 ProductWeb 和 ProductServer 塞进同一个 pod，**推荐做法是每层独立 pod**：这样可以**独立扩缩容各层**，并把它们分布到集群各处。

**Listing 10-6 Product Web 的 Deployment（`product-web-deployment.yml`）：**

```yaml
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: product-web
  labels:
    app: product-web
    group: frontend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: product-web
  template:
    metadata:
      labels:
        app: product-web
    spec:
      containers:
      - name: product-web
        image: ecom/product-web
        ports:
        - containerPort: 8080
        imagePullPolicy: Never
        env:
          - name: acme.PRODUCT_SERVICE_URL
            value: http://product-server:8081/products
```

> [!tip] `---` 与 `containerPort` 的两个细节
> - 第一行 `---` 是**分隔符，可选**；只有在**一个文件里定义多个结构**时才必需。
> - `containerPort: 8080` 即使不写，客户端也能连；**但显式写出来有两个好处**：集群里所有人一眼能看出这个 pod 暴露哪些端口；而且**可以给端口命名**（便于引用）。
> - 如果应用 bind 到 `127.0.0.1`，会**有效阻止**流量进 pod；bind `0.0.0.0` 则允许所有接口。

**Listing 10-7 Product Web 的 Service（`product-web-service.yml`）：**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: product-web
spec:
  selector:
    app: product-web
  ports:
    - protocol: TCP
      port: 8080
      targetPort: 8080
  type: LoadBalancer
```

> [!warning] Listing 10-7 的说明文字与 YAML 自相矛盾
> 正文说 "a service called product-web, which will **accept requests on port 80** and route each request to **port 8080**"，但 YAML 里明明是 `port: 8080 / targetPort: 8080`。按 YAML 为准：**服务在 8080 上接收，转发到 pod 的 8080**。
> 术语记牢：**`port` = 服务对外暴露的端口，`targetPort` = 请求被转发到的容器端口**。

**Listing 10-8 Product Server 的 Deployment（`product-server-deployment.yml`）：**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: product-server
  labels:
    app: product-server
    group: backend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: product-server
  template:
    metadata:
      labels:
        app: product-server
    spec:
      containers:
      - name: product-server
        image: ecom/product-server
        ports:
        - containerPort: 8081
        imagePullPolicy: Never
        env:
          - name: spring.data.mongodb.uri
          value: mongodb://mongo:27017/test
```

> [!tip] 这里用的是 service 名，不是 IP
> `mongodb://mongo:27017/test` 通过 K8s 集群 DNS 解析到 `mongo` service。对比第 9 章 9.5 里写死 `mongodb://192.168.64.5:27017/test`——**这是 K8s 写法更正确的地方**。

> [!warning] Listing 10-8 的 env 缩进疑似有误
> `- name: spring.data.mongodb.uri` 之后，下一行 `value:` 的缩进看起来与 `- name` 的短横线对齐（而不是与 `name` 对齐），与 Listing 10-6 的写法不一致。正确 YAML 应该是：
> ```yaml
>        env:
>          - name: spring.data.mongodb.uri
>            value: mongodb://mongo:27017/test
> ```

**Listing 10-9 Product Server 的 Service（ClusterIP + 额外 NodePort）：**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: product-server
spec:
  selector:
     app: product-server
  ports:
    - protocol: TCP
      port: 8081
      targetPort: 8081
---
apiVersion: v1
kind: Service
metadata:
  name: product-server-nodeport
spec:
  selector:
    app: product-server
  ports:
    - nodePort: 30002
      port: 8081
      targetPort: 8081
  type: NodePort
```

> [!note] 为什么 Product Server 不用 LoadBalancer
> 它**不需要被外部客户端访问**，所以省掉了 Listing 10-7 那种 LoadBalancer。**ClusterIP 就够**，但作者额外定义了一个 **NodePort（30002）**，好处在"Test the Microservices"一节体现（方便从集群外直接调试）。

**Listing 10-10 MongoDB 的部署（`mongo-deployment.yml`）—— 注意是 StatefulSet：**

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mongo-cluster
  labels:
    app: mongo
spec:
  replicas: 1
  serviceName: "mongo"
  selector:
    matchLabels:
      app: mongo
  template:
    metadata:
      labels:
        app: mongo
      annotations:
        sidecar.istio.io/inject: "false"
    spec:
      volumes:
        - name: data-db
          persistentVolumeClaim:
            claimName: mongo-data-db
      terminationGracePeriodSeconds: 10
      containers:
        - name: mongo
          image: mongo:4.2.24
          volumeMounts:
            - mountPath: /data/db
              name: data-db
              readOnly: false
          ports:
            - containerPort: 27017
```

> [!tip] 数据库为什么用 StatefulSet
> Mongo pod 要管理数据/状态，所以必须是 **StatefulSet**（而不是 Deployment）。另外还挂了 `persistentVolumeClaim: mongo-data-db`，并把卷挂到 `/data/db`，`readOnly: false`。

> [!warning] Listing 标题叫 "Pod Definition"，实际 kind 是 StatefulSet
> 标题写的是 "The Pod Definition YAML File for MongoDB Server"，但 `kind: StatefulSet`。与前面 10-6 / 10-8（kind: Deployment）标题也写 "Pod Definition YAML File" 是同一个毛病——**原书把"pod 描述符"当成了 Deployment/StatefulSet 的统称**。

**Listing 10-11 PVC（`mongo-volume-claim.yml`）：**

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mongo-data-db
spec:
  storageClassName: manual
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 3Gi
```

**Listing 10-12 查 PVC（注意容量比申请的大）：**

```bash
(base) binildass-MacBook-Pro:~ binil$ kubectl get pvc mongo-data-db
NAME            STATUS   VOLUME          CAPACITY   ACCESS MODES   STORAGECLASS   AGE
mongo-data-db   Bound    mongo-data-db   10Gi       RWO            manual         2m32s
```

> [!question] 申请的是 3Gi，为什么 Bound 到 10Gi？
> PVC 只声明"**至少** 3Gi"。创建 PVC 后，Control Plane 去找**能满足该声明**的 PV——找到的是 10Gi 的那个，于是绑定。**声明是下限，不是精确值**。

**Listing 10-13 PV（`mongo-volume.yml`）：**

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mongo-data-db
  labels:
    type: local
spec:
  storageClassName: manual
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: "/home/docker/binil/mongodata"
```

**Listing 10-14 查 PV：**

```bash
(base) binildass-MacBook-Pro:~ binil$ kubectl get pv mongo-data-db
NAME          CAPACITY ACCESS MODES RECLAIM STATUS CLAIM          STORAGECLASS   AGE
mongo-data-db 10Gi     RWO          Retain  Bound  mongo-data-db  manual         44s
```

> [!tip] PV 生命周期独立于 pod
> 对 K8s 来说 PV 只是"某处的一块存储"，**生命周期独立于使用它的 pod**。即使 pod 崩溃、OOM 被杀，存储还在，pod 重建后能继续用。本例 RECLAIM 策略是 **Retain**，所以 PVC 被删除时 K8s 会按该策略处理 PV（保留）。

**Listing 10-15 MongoDB Service（ClusterIP + NodePort 30001）：**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mongo
spec:
  selector:
    app: mongo
  ports:
    - protocol: TCP
      port: 27017
      targetPort: 27017
---
apiVersion: v1
kind: Service
metadata:
  name: mongo-nodeport
spec:
  selector:
     app: mongo
  ports:
    - nodePort: 30001
      port: 27017
      targetPort: 27017
  type: NodePort
```

##### 10.8.3 Run Microservices in Kubernetes（p509）

**Listing 10-16 起 **Minikube**：**

```bash
(base) binildass-MacBook-Pro:~ binil$ minikube start
  minikube v1.25.2 on Darwin 12.4
...
  Done! kubectl is now configured to use "minikube" cluster and "default" namespace by default
```

**Listing 10-17 在 VM 里创建 hostPath 目录：**

```bash
(base) binildass-MacBook-Pro:mongodata binil$ minikube ssh
$ pwd
/home/docker
$ cd /home/docker
$ mkdir -p binil/mongodata
$ ls
binil
$ cd binil/mongodata/
$ ls
$ pwd
/home/docker/binil/mongodata
$ ls
$
```

**Listing 10-18 一键脚本（`ch10\ch10-01\makeandrun.sh`）：**

```bash
mvn -Dmaven.test.skip=true clean package
docker build  --build-arg JAR_FILE=02-ProductWeb/target/*.jar -t ecom/product-web .
docker build  --build-arg JAR_FILE=01-ProductServer/target/*.jar -t ecom/product-server .
# docker network create ecom-network
# docker pull mongo:4.2.24
kubectl create -f mongo-volume.yml
kubectl create -f mongo-volume-claim.yml
kubectl create -f mongo-deployment.yml
kubectl create -f mongo-service.yml
kubectl create -f product-server-deployment.yml
kubectl create -f product-server-service.yml
kubectl create -f product-web-deployment.yml
kubectl create -f product-web-service.yml
minikube service product-web --url
sleep 3
kubectl get pods
kubectl get services
```

> [!warning] 资源创建顺序有讲究
> 顺序是 **PV → PVC → StatefulSet → Service → 两个微服务 Deployment/Service**，颠倒会导致 PVC 绑不上或 pod 起不来。

> [!note] 两行被注释掉的遗留命令
> `# docker network create ecom-network` 和 `# docker pull mongo:4.2.24` 是从第 8/9 章脚本复制过来的残留；K8s 里网络由 CNI 管理、镜像由 kubelet 拉取，这两行**不需要**。

> [!tip] `kubectl create` vs `kubectl apply`
> | 命令 | 管理方式 | 含义 |
> |---|---|---|
> | `kubectl apply -f <file>` | **声明式（declarative）** | 你只指定**期望结果**，不说达成步骤 |
> | `kubectl create -f <file>` | **命令式（imperative）** | 你给出**一系列指令/步骤**；既说 what 也说 how |
> 两者都接受 JSON 和 YAML。本书这里（Listing 10-18）用的是 `create`。

**Listing 10-19 执行输出（关键部分）：**

```bash
(base) binildass-MacBook-Pro:ch10-01 binil$ eval $(minikube docker-env)
(base) binildass-MacBook-Pro:ch10-01 binil$ sh makeandrun.sh
[INFO] Ecom-Product-Server-Microservice .. SUCCESS [  3.687 s]
[INFO] Ecom-Product-Web-Microservice ..... SUCCESS [  0.842 s]
[INFO] Ecom .............................. SUCCESS [  0.043 s]
[INFO] BUILD SUCCESS
[INFO] Total time:  4.836 s
[INFO] Finished at: 2023-05-25T19:18:03+05:30
...
persistentvolume/mongo-data-db created
persistentvolumeclaim/mongo-data-db created
statefulset.apps/mongo-cluster created
service/mongo created
service/mongo-nodeport created
deployment.apps/product-server created
service/product-server-nodeport created
deployment.apps/product-web created
service/product-web created
http://192.168.64.6:30503
```

> [!note] Minikube IP 变了
> 本章输出是 **`192.168.64.6:30503`**，而第 7-9 章一直是 `192.168.64.5`。Minikube 重建后 IP 会变，**别把 IP 写死在配置里**（10.8.2 用 service 名 `mongo` 的做法才是正确的）。

> [!tip] `minikube service product-web --url`
> 这条命令直接打出 LoadBalancer 类型服务的**可访问 URL**，省去手工拼 IP+NodePort。

**Listing 10-20 确认数据目录已初始化：**

```bash
(base) binildass-MacBook-Pro:~ binil$ minikube ssh
$ cd /home/docker/binil/mongodata
$ ls
WiredTiger                           diagnostic.data
WiredTiger.lock                      index-1-840414156336134639.wt
WiredTiger.turtle                    index-11-840414156336134639.wt
WiredTiger.wt                        index-3-840414156336134639.wt
WiredTigerLAS.wt                     index-5-840414156336134639.wt
_mdb_catalog.wt                      index-6-840414156336134639.wt
collection-0-840414156336134639.wt   index-9-840414156336134639.wt
collection-10-840414156336134639.wt  journal
collection-2-840414156336134639.wt   mongod.lock
collection-4-840414156336134639.wt   sizeStorer.wt
collection-8-840414156336134639.wt   storage.bson
```

> [!tip] 目录有内容 = PV/hostPath 生效
> 这些 WiredTiger 文件是 Product Server 的 `InitializationComponent` 往 Mongo 里灌初始数据时产生的——**证明 hostPath PV 真的挂进去了**。

**Listing 10-21 查看 pod 状态：**

```bash
(base) binildass-MacBook-Pro:~ binil$ kubectl get pods
NAME                                READY STATUS    RESTARTS AGE
mongo-cluster-0                     1/1   Running   0        3m53s
product-server-6fb88b6849-q2pfx     1/1   Running   0        3m52s
product-web-5dfc886d6d-8cl7t        1/1   Running   0        3m52s
```

**Listing 10-22 进 pod 看环境变量：**

```bash
(base) binildass-MacBook-Pro:~ binil$ kubectl exec product-web-5dfc886d6d-8cl7t env
...
acme.PRODUCT_SERVICE_URL=http://product-server:8081/products
```

> [!note] `kubectl exec` 的用途
> 在 pod 的已有容器里**远程执行任意命令**，用来检查容器的内容、状态、环境。这里验证了 Listing 10-6 配进去的环境变量确实生效。

**Listing 10-23 查看所有 service：**

| NAME | TYPE | CLUSTER-IP | PORT(S) |
|---|---|---|---|
| `kubernetes` | ClusterIP | `10.96.0.1` | `443/TCP` |
| `mongo` | ClusterIP | `10.98.30.13` | `27017/TCP` |
| `mongo-nodeport` | NodePort | `10.110.211.153` | `27017:30001/TCP` |
| `product-server` | ClusterIP | `10.102.46.205` | `8081/TCP` |
| `product-server-np` | NodePort | `10.109.197.184` | `8081:30002/TCP` |
| `product-web` | LoadBalancer | `10.98.43.63` | `8080:30503/TCP` |

> [!warning] `product-server-np` 是缩写
> 作者为了排版方便，把 `product-server-nodeport` **缩写**成了 `product-server-np`。真实服务名见 Listing 10-9。

**Listing 10-24 查看 service 详情：**

```bash
(base) binildass-MacBook-Pro:~ binil$ kubectl describe svc product-web
Name:                     product-web
Namespace:                default
Labels:                   <none>
Annotations:              <none>
Selector:                 app=product-web
Type:                     LoadBalancer
IP Family Policy:         SingleStack
IP Families:              IPv4
IP:                       10.98.43.63
IPs:                      10.98.43.63
Port:                     <unset>  8080/TCP
TargetPort:               8080/TCP
NodePort:                 <unset>  30503/TCP
Endpoints:                10.244.1.104:8080
Session Affinity:         None
External Traffic Policy:  Cluster
Events:                   <none>
```

> [!tip] Service 靠 Endpoints 资源连到 pod
> `Endpoints: 10.244.1.104:8080` —— 这是一个**暴露服务的 IP:端口逗号分隔列表**。它是普通的 K8s 资源，可以直接 `kubectl get endpoints` 查看（见 Listing 10-25）。Service 的 ClusterIP 稳定不变，背后的 Endpoints 随 pod 生灭动态更新。

**Listing 10-25 查看 Endpoints：**

```bash
(base) binildass-MacBook-Pro:~ binil$ kubectl get endpoints product-web
NAME          ENDPOINTS          AGE
product-web   10.244.1.104:8080  13m
```

**Listings 10-26 / 10-27 跟踪两个微服务的日志：**

```bash
(base) binildass-MacBook-Pro:~ binil$ kubectl --tail 15 logs -f product-server-6fb88b6849-q2pfx
 :: Spring Boot ::                (v3.2.0)
2023-05-25 13:48:21 INFO  InitializationComponent.init:47 - Start...
2023-05-25 13:48:21 DEBUG InitializationComponent.init:51 - Deleting all existing data...
2023-05-25 13:48:22 DEBUG InitializationComponent.init:56 - Creating initial data...
2023-05-25 13:48:22 INFO  InitializationComponent.init:105 - End
2023-05-25 13:48:23 INFO  StartupInfoLogger.logStarted:57 - Started EcomProductMicroservice...

(base) binildass-MacBook-Pro:~ binil$ kubectl --tail 15 logs -f product-web-5dfc886d6d-8cl7t
2023-05-25 13:48:20 INFO  InitializationComponent.init:37 - Start
2023-05-25 13:48:20 DEBUG InitializationComponent.init:39 - Doing Nothing...
2023-05-25 13:48:20 INFO  InitializationComponent.init:41 - End
2023-05-25 13:48:21 INFO  StartupInfoLogger.logStarted:57 - Started EcomProductMicroservice...
```

> [!tip] `kubectl logs` 的常用参数
> `--tail 15` 只看最后 15 行；`-f` 持续跟随。等价 Docker 的 `docker logs --tail 15 --follow`。
> 区分两个微服务仍看 `InitializationComponent`：**Server 会删数据+灌初始数据，Web 是 `Doing Nothing...`**。

##### 10.8.4 Testing the Microservice Pods（p519）

```bash
(base) binildass-MacBook-Pro:ch07-02 binil$ minikube ip
192.168.64.5
```

访问 `http://192.168.64.5:8080/product.html`（测试方法同第 1 章）。

##### 10.8.5 Accessing Kubernetes Deployments（p520）

**① 用 Minikube IP + NodePort（成功）：**

```bash
(base) binildass-MacBook-Pro:~ binil$ curl http://192.168.64.6:30503/productsweb
[{"productId":"646ef0a55a32df351bf88d09","name":"Kamsung ...
```

**② 用 Cluster IP 从宿主机访问（失败）：**

```bash
(base) binildass-MacBook-Pro:~ binil$ curl http://10.98.43.63:30503/productsweb
curl: (7) Failed to connect to 10.109.140.135 port 30012: Connection refused
(base) binildass-MacBook-Pro:~ binil$ curl http://10.98.43.63:8080/productsweb
curl: (7) Failed to connect to 10.109.140.135 port 30012: Connection refused
```

**③ 用 Cluster IP 从 Minikube 内部访问（8080 成功，30503 失败）：**

```bash
(base) binildass-MacBook-Pro:~ binil$ minikube ssh
$ curl http://10.98.43.63:30503/productsweb
curl: (7) Failed to connect to 10.109.140.135 port 30012 after 10 ms: Connection refused
$ curl http://10.98.43.63:8080/productsweb
[{"productId":"646ef0a55a32df351bf88d09","name":"Kamsung ...
```

> [!tip] 这张对照表是本节的核心实验
> | 访问方式 | 从宿主机 | 从 Minikube VM 内 |
> |---|---|---|
> | Minikube IP + NodePort `192.168.64.6:30503` | ✅ | — |
> | ClusterIP + NodePort 端口 `10.98.43.63:30503` | ❌ | ❌ |
> | ClusterIP + service 端口 `10.98.43.63:8080` | ❌ | ✅ |
>
> 结论：**ClusterIP 只在集群内部可达**，而且要用 **service 端口（8080）**而不是 NodePort 端口。外面访问必须走 NodePort / LoadBalancer / Ingress。

**④ 用 NodePort 访问 Product Server（成功）：**

```bash
(base) binildass-MacBook-Pro:~ binil$ curl http://192.168.64.6:30002/products
[{"productId":"646ef0a55a32df351bf88d09","name":"Kamsung ...
```

> [!warning] 两处对不上的地方
> 1. Listing 10-28 的 `minikube ip` 输出是 `192.168.64.5`，但紧接着 Listing 10-29/10-32 用的是 `192.168.64.6`（与 Listing 10-19 一致）。同一章内 IP 不一致。
> 2. 报错信息里的 `10.109.140.135 port 30012` 与命令里请求的 `10.98.43.63:30503` / `:8080` **完全不是同一个地址**。这是 Minikube 网络转发层的报错文案错位，原书未解释。

**⑤ 删除 pod 看自愈（Deployment vs StatefulSet）：**

```bash
(base) binildass-MacBook-Pro:~ binil$ kubectl delete po product-web-5dfc886d6d-8cl7t
pod "product-web-5dfc886d6d-8cl7t" deleted

(base) binildass-MacBook-Pro:~ binil$ kubectl get pods
NAME                                READY STATUS    RESTARTS AGE
mongo-cluster-0                     1/1   Running   0        28m
product-server-6fb88b6849-q2pfx     1/1   Running   0        28m
product-web-5dfc886d6d-c2cps        1/1   Running   0        42s

(base) binildass-MacBook-Pro:~ binil$ kubectl delete po mongo-cluster-0
pod "mongo-cluster-0" deleted

(base) binildass-MacBook-Pro:~ binil$ kubectl get pods
NAME                                READY STATUS    RESTARTS AGE
mongo-cluster-0                     1/1   Running   0        3s
product-server-6fb88b6849-q2pfx     1/1   Running   0        29m
product-web-5dfc886d6d-c2cps        1/1   Running   0        116s
```

> [!tip] Deployment 与 StatefulSet 重建行为的唯一差别：名字
> | 类型 | 删除后 | 新 pod 名字 |
> |---|---|---|
> | **Deployment**（product-web） | 立即重建（`replicas: 1` 生效） | **新名字**：`...-8cl7t` → `...-c2cps` |
> | **StatefulSet**（mongo-cluster） | 立即重建（`replicas: 1` 生效） | **名字不变**：仍叫 `mongo-cluster-0` |
>
> StatefulSet 保持固定标识，正因为它要承载**有状态**工作负载。

**⑥ 在容器里执行命令（Listings 10-37 / 10-38）：**

```bash
(base) binildass-MacBook-Pro:ch10-01 binil$ kubectl exec -it product-web-5dfc886d6d-c2cps -- ps
PID   USER     TIME  COMMAND
    1 root      0:17 java -jar /ecom.jar
  125 root      0:00 ps

(base) binildass-MacBook-Pro:ch10-01 binil$ kubectl exec -it product-web-5dfc886d6d-c2cps -- ls
bin       etc       media     proc      sbin      tmp
dev       home      mnt       root      srv       usr
ecom.jar  lib       opt       run       sys       var

(base) binildass-MacBook-Pro:ch10-01 binil$ kubectl exec -it product-web-5dfc886d6d-c2cps -- sh
/ # ps -e
PID   USER     TIME  COMMAND
    1 root      0:17 java -jar /ecom.jar
  144 root      0:00 sh
  151 root      0:00 ps -e
/ # exit
```

> [!note] 注意 PID 1 是应用本身
> 容器里 `java -jar /ecom.jar` 的 PID 是 **1**，说明容器里**没有 init 进程**，应用就是 1 号进程——这也是为什么 `docker-compose down` 时应用会直接收到 SIGTERM（退出码 143）。

**Listing 10-39 清理脚本（顺序与创建相反）：**

```bash
mvn -Dmaven.test.skip=true clean
kubectl delete -f product-web-service.yml
kubectl delete -f product-web-deployment.yml
kubectl delete -f product-server-service.yml
kubectl delete -f product-server-deployment.yml
kubectl delete -f mongo-service.yml
kubectl delete -f mongo-deployment.yml
kubectl delete -f mongo-volume-claim.yml
kubectl delete -f mongo-volume.yml
docker rmi -f ecom/product-web
docker rmi -f ecom/product-server
```

**Listing 10-40 清理输出：**

```
service "product-web" deleted
deployment.apps "product-web" deleted
service "product-server" deleted
service "product-server-nodeport" deleted
deployment.apps "product-server" deleted
service "mongo" deleted
service "mongo-nodeport" deleted
statefulset.apps "mongo-cluster" deleted
persistentvolumeclaim "mongo-data-db" deleted
persistentvolume "mongo-data-db" deleted
Untagged: ecom/product-web:latest
Untagged: ecom/product-server:latest
```

> [!note] 一个文件里两个资源会一起删
> `kubectl delete -f mongo-service.yml` 一次删掉了 `mongo` 和 `mongo-nodeport` 两个 service（因为文件里用 `---` 分隔定义了两个 Service）。`kubectl delete` 可以按文件名、stdin、资源名、资源+标签选择器来删。

#### 10.9 Microservices and PostgreSQL in Kubernetes（p527）

##### 10.9.1 Design Microservices Deployment Topology（p527）

> [!info] 建议复习原书图表：第 508 页 - 图 10-12
> **Kubernetes based deployment topology for microservices**：Product Web / Product Server 提供业务服务，**PostgreSQL 容器**提供应用服务（持久化状态）。

##### 10.9.2 Understanding the Source Code（p528）

代码在 `ch10\ch10-02`，业务逻辑同 `ch03\ch03-01`；Docker 部署见第 8 章图 8-7，Compose 部署见第 9 章图 9-1。

**Listing 10-41 目录结构：**

```
./ch10-02/
├── 01-ProductServer
│   ├── pom.xml
│   └── src
│       └── ...
├── 02-ProductWeb
│   ├── pom.xml
│   └── src
│       └── ...
├── Dockerfile
├── README.txt
├── clean.sh
├── makeandrun.sh
├── pom.xml
├── postgres-config.yml
├── postgres-deployment.yml
├── postgres-pvc.yml
├── postgres-svc.yml
├── product-server-deployment.yml
├── product-server-service.yml
├── product-web-deployment.yml
└── product-web-service.yml
32 directories, 43 files
```

> [!note] 相比 Mongo 例子的两个新文件
> `postgres-config.yml`（ConfigMap）和 `postgres-pvc.yml` 是本例新增；其余与上一例类似。

**Listing 10-42 Product Server Deployment（新在 `envFrom`）：**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: product-server
  ...
spec:
  ...
  template:
    ...
    spec:
      containers:
      - name: product-server
        ...
        envFrom:
          - configMapRef:
              name: postgres-config
        env:
          - name: DB_SERVER
            value: postgres
```

> [!tip] `envFrom` vs `env`
> - **`env`**：一个个显式声明环境变量（前面所有例子都这样），这里仍用它来引用数据库地址 `DB_SERVER=postgres`。
> - **`envFrom` + `configMapRef`**：把 **ConfigMap 里的所有条目一次性全部暴露成环境变量**。当环境变量条目比较多时不必逐条写。

**Listing 10-43 ConfigMap（`postgres-config.yml`）：**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: postgres-config
  labels:
    group: db
data:
  POSTGRES_DB: productdb
  POSTGRES_USER: postgres
  POSTGRES_PASSWORD: postgre
```

**Listing 10-44 PostgreSQL Deployment：**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
  labels:
    app: postgres
    group: db
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
        type: db
    spec:
      volumes:
        - name: postgres-storage
          persistentVolumeClaim:
            claimName: postgres-persistent-volume-claim
      containers:
        - name: postgres
          image: postgres:15.3-alpine3.18
          ports:
            - containerPort: 5432
          envFrom:
            - configMapRef:
                name: postgres-config
          volumeMounts:
            - name: postgres-storage
              mountPath: /var/lib/postgresql/data
```

> [!tip] 同一个 ConfigMap 被两处引用是本节的关键设计
> Product Server 和 PostgreSQL **引用同一个 `postgres-config`**。这样 Product Server 拿到的凭据，正是 PostgreSQL 容器启动时用的那套凭据——**连接自然就能成功**。这是 K8s 里共享配置的推荐做法。

**Listing 10-45 PVC（`postgres-pvc.yml`）：**

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-persistent-volume-claim
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 4Gi
```

> [!note] 这里**没有**写 `storageClassName`
> 与上一例（`storageClassName: manual`）不同，本例省略了。下一节会看到：Minikube 的 **默认 StorageClass** 会自动补上并动态创建 PV。

**Listing 10-46 PostgreSQL Service：**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres
  labels:
    group: db
spec:
  type: ClusterIP
  selector:
    app: postgres
  ports:
    - port: 5432
      targetPort: 5432
```

> [!note] 为什么只要 ClusterIP
> 只有 Product Server 会在 Kubernetes VM 内部访问 PostgreSQL，**不需要外部访问**，所以 ClusterIP 足够。

##### 10.9.3 Run Microservices in Kubernetes（p534）

**Listing 10-47 脚本（`ch10\ch10-02\makeandrun.sh`）：**

```bash
mvn -Dmaven.test.skip=true clean package
docker build  --build-arg JAR_FILE=02-ProductWeb/target/*.jar -t ecom/product-web .
docker build  --build-arg JAR_FILE=01-ProductServer/target/*.jar -t ecom/product-server .
kubectl create -f postgres-config.yml
kubectl create -f postgres-pvc.yml
kubectl create -f postgres-deployment.yml
kubectl create -f postgres-svc.yml
kubectl create -f product-server-deployment.yml
kubectl create -f product-server-service.yml
kubectl create -f product-web-deployment.yml
kubectl create -f product-web-service.yml
minikube service product-web --url
sleep 3
kubectl get pods
kubectl get services
```

**Listing 10-48 输出：**

```
configmap/postgres-config created
persistentvolumeclaim/postgres-persistent-volume-claim created
deployment.apps/postgres created
service/postgres created
deployment.apps/product-server created
service/product-server created
service/product-server-nodeport created
deployment.apps/product-web created
service/product-web created
http://192.168.64.6:30263
```

> [!warning] Listing 10-48 的提示符笔误
> `pwd` 显示在 `ch10-02`，但 `eval $(minikube docker-env)` 那一行的提示符是 `ch10-01`。

##### 10.9.4 Testing the Microservice Pods（p536）

**Listing 10-49 取 IP：**

```bash
(base) binildass-MacBook-Pro:ch07-02 binil$ minikube ip
192.168.64.6
```

> [!warning] URL 与 IP 又对不上
> `minikube ip` 输出 `192.168.64.6`，但正文给的 URL 写的是 `http://192.168.64.5:8080/product.html`。而且本例 Product Web 是 LoadBalancer 类型，实际访问地址应该是 Listing 10-48 打出的 `http://192.168.64.6:30263`。原书这段是从上一节复制的。

**Listing 10-50 查 PVC：**

```bash
(base) binildass-MacBook-Pro:~ binil$ kubectl get persistentvolumeclaims
NAME                               STATUS   VOLUME                                  CAPACITY  ACCESS MODES  STORAGECLASS  AGE
postgres-persistent-volume-claim   Bound    pvc-2c90c05e-c233-44d4-8adb-5595da8edc3e  4Gi      RWO           standard      71s
```

> [!question] 明明没写 storageClassName，为什么变成了 `standard`？
> 由集群里运行的 **AdmissionController** 干的——它**拦截你对 Kubernetes API server 的请求并修改传入的对象**。如果你自己指定了 storage class，admission controller 就不会注入。

**Listing 10-51 查看默认 StorageClass：**

```bash
(base) binildass-MacBook-Pro:~ binil$ kubectl describe storageclass standard
Name:                  standard
IsDefaultClass:        Yes
...
Provisioner:           k8s.io/minikube-hostpath
Parameters:            <none>
AllowVolumeExpansion:  <unset>
MountOptions:          <none>
ReclaimPolicy:         Delete
VolumeBindingMode:     Immediate
Events:                <none>
```

> [!tip] 有了默认 StorageClass 就不用手写 PV 了
> 启动 Minikube 时它会**自动 bootstrap** 一个 StorageClass（provisioner 是 `k8s.io/minikube-hostpath`）。因为有默认 class + provisioner，**你不用显式创建 PersistentVolume**，provisioner 会根据 PVC 自动创建——这正是本例与上一例（手动写 `mongo-volume.yml`）的差别。可以用 `kubectl edit sc standard` 修改它。

**Listing 10-52 查 PV：**

```bash
(base) binildass-MacBook-Pro:~ binil$ kubectl get persistentvolumes
NAME                                       CAPACITY  ACCESS MODES  RECLAIM POLICY  STATUS  CLAIM                                    STORAGECLASS  REASON  AGE
pvc-2c90c05e-c233-44d4-8adb-5595da8edc3e   4Gi       RWO           Delete          Bound   default/postgres-persistent-volume-claim  standard              2m33s
```

> [!note] PV 反向指向 PVC
> PV 的 `CLAIM` 列指向 `default/postgres-persistent-volume-claim`——**PV 指向认领它的 PVC，PVC 也指向它认领的 PV**，是双向的一对一映射（ClaimRef）。

#### 10.10 Resiliency of Kubernetes Pods（p539）

- 第一个例子里已经看到：pod 被杀后**默认会重新拉起**；StatefulSet 重建时**保留 pod 名字**。
- 本节拿 PostgreSQL pod 再做几个实验。

##### 10.10.1 State Retention（p539）

**Listing 10-53 ~ 10-55 删除 PostgreSQL pod：**

```bash
(base) binildass-MacBook-Pro:~ binil$ kubectl get pods
NAME                            READY STATUS  RESTARTS AGE
postgres-89dbf9fd9-f5bmc        1/1   Running 0        37m
product-server-85d84cf89-kxvfw  1/1   Running 0        37m
product-web-69b5948fb9-brdnf    1/1   Running 0        37m

(base) binildass-MacBook-Pro:~ binil$ kubectl delete po postgres-89dbf9fd9-f5bmc
pod "postgres-89dbf9fd9-f5bmc" deleted

(base) binildass-MacBook-Pro:~ binil$ kubectl get pods
NAME                            READY STATUS  RESTARTS AGE
postgres-89dbf9fd9-4r5wk        1/1   Running 0        9s
product-server-85d84cf89-kxvfw  1/1   Running 0        38m
product-web-69b5948fb9-brdnf    1/1   Running 0        38m
```

> [!note] PostgreSQL 用的是 Deployment 不是 StatefulSet
> Listing 10-44 里 `kind: Deployment`，所以重建后**名字变了**（`-f5bmc` → `-4r5wk`）。

**关键结论：状态还在！** 用同一个 URL `http://192.168.64.6:30263/product.html` 访问，之前 Product Server 初始化时插入的数据库行**依然保留**。

**Listing 10-56 查 pod → PVC 关联（用 `jq`）：**

```bash
(base) binildass-MacBook-Pro:~ binil$ kubectl get pods --all-namespaces -o=json | jq -c '.items[] | {name: .metadata.name, namespace: .metadata.namespace, claimName: .spec |  select( has ("volumes") ).volumes[] | select( has ("persistentVolumeClaim") ).persistentVolumeClaim.claimName }'
{"name":"postgres-89dbf9fd9-4r5wk","namespace":"default","claimName":"postgres-persistent-volume-claim"}
```

**Listing 10-57 查 PVC → PV 关联：**

```bash
(base) binildass-MacBook-Pro:~ binil$ kubectl get pvc --all-namespaces -o json | jq -j '.items[] | "\(.metadata.namespace), \(.metadata.name), \(.spec.volumeName)\n"'
default, postgres-persistent-volume-claim, pvc-2c90c05e-c233-44d4-8adb-5595da8edc3e
```

> [!quote] 官方解释（原书引用 Kubernetes 文档）
> 用户创建（或动态预置）一个带**特定存储量和访问模式**的 PVC；master 里的**控制循环**监视新的 PVC，找到匹配的 PV 并**绑定**它们。如果 PV 是为某个新 PVC 动态预置的，该循环**总是**把那个 PV 绑给该 PVC。否则，用户**至少**能得到所请求的量，但卷可能**超出**请求量。一旦绑定，**PVC 绑定是排他的**，无论怎么绑的。**PVC 到 PV 的绑定是一对一映射**，通过 **ClaimRef** 实现 PV 与 PVC 之间的双向绑定。

> [!tip] 为什么 pod 重建后数据还在
> pod（即使是新的）挂的还是**同一个 PVC** → 同一个 **PV** → 同一块底层存储。所以**状态保留与 pod 名字无关，只与卷绑定有关**。

**Listing 10-58 清理脚本 + Listing 10-59 执行：**

```bash
mvn -Dmaven.test.skip=true clean
kubectl delete -f product-web-service.yml
kubectl delete -f product-web-deployment.yml
kubectl delete -f product-server-service.yml
kubectl delete -f product-server-deployment.yml
kubectl delete -f postgres-svc.yml
kubectl delete -f postgres-deployment.yml
kubectl delete -f postgres-pvc.yml
kubectl delete -f postgres-config.yml
docker rmi -f ecom/product-web
docker rmi -f ecom/product-server
```

> [!warning] Listing 10-59 的提示符多了一个左括号
> 开头写成了 `((base) binildass-MacBook-Pro:ch10-02 binil$`，多了一个 `(`。

#### 10.11 Summary（p543）

- 第 7-8 章进入容器，第 9 章用 **Docker Compose** 编排多容器，第 10 章用 [[Kubernetes]] 应对"活动部件变多导致复杂度上升"的问题。
- 本章速览了 K8s，并把熟悉的微服务例子分别接到 **SQL（PostgreSQL）和 NoSQL（MongoDB）** 数据库上。
- 还没完：**消息代理如何接入 Kubernetes 生态**是第 11 章的内容。

---

### Chapter 11 Message Oriented Microservices in Kubernetes（p545）

> [!abstract] 本章主线
> **可伸缩性（scalability）与韧性（resiliency）**是生产级应用的两大质量属性，但提升它们会让运行环境更"混乱"——微服务架构下要管**更多类型的服务 × 每种类型更多的实例**。第 6 章用 [[Kafka]] 做消息通道，第 9 章把它容器化，本章把它搬进 [[Kubernetes]]。三个场景：
> 1. 微服务通过 Kafka 通信 + PostgreSQL
> 2. 微服务通过 Kafka 通信 + MongoDB
> 3. 用 **Ingress** 访问协同的微服务

#### 11.1 Microservices Over Kafka with PostgreSQL in k8s（p546）

consumer 与 provider 通过 Kafka 通信，provider 把实体存进 PostgreSQL。浏览器请求打到 consumer 微服务时用的是 **async HTTP**，但在客户端（浏览器）层面**模拟出同步式的用户体验**。本例还包含 **consumer 和 provider 的多实例**，测试时用**多个客户端**并发。

##### 11.1.1 Design the Microservices Orchestration Topology（p546）

> [!info] 建议复习原书图表：第 527 页 - 图 11-1
> **Kubernetes orchestration topology for microservices**：Product Web / Product Server 提供业务服务，数据库容器提供应用服务；**Kafka 容器提供基础设施服务**，不画在任何具体业务微服务里。

> [!warning] 图 11-1 的说明文字又说错了数据库
> 正文写 "the **Mongo** container provides application services"，但本节是 **PostgreSQL**（见 Listing 11-6 的 `DB_SERVER=postgres`）。这是本书第三次出现同类错误（图 9-2 / 图 9-3 / 图 11-1）。

##### 11.1.2 Understanding the Source Code（p547）

代码在 `ch11\ch11-01`，与 `ch09\ch09-03` 基本一致（第 9 章是 Compose 版），与第 10 章 `ch10\ch10-02`（K8s + PostgreSQL）也一致——**剩下的只是 Kafka 的 K8s 部署**。

**Listing 11-1 目录结构：**

```
./ch11-01/
├── 01-ProductServer
│   ├── pom.xml
│   └── src
│       └── ...
├── 02-ProductWeb
│   ├── pingrun1.sh
│   ├── pingrun2.sh
│   ├── pingrun3.sh
│   ├── pom.xml
│   └── src
│       └── ...
├── Dockerfile
├── README.txt
├── clean.sh
├── kafka-deployment.yml
├── kafka-request-reply-util
│   ├── pom.xml
│   └── src
│       └── ...
├── kafka-svc.yml
├── makeandrun.sh
├── pom.xml
├── postgres-config.yml
├── postgres-deployment.yml
├── postgres-pvc.yml
├── postgres-svc.yml
├── product-server-deployment.yml
├── product-server-service.yml
├── product-web-deployment.yml
└── product-web-service.yml
42 directories, 53 files
```

> [!note] 新增的东西
> `kafka-deployment.yml` / `kafka-svc.yml` 是新描述符；`02-ProductWeb` 下多了 **`pingrun1.sh` / `pingrun2.sh` / `pingrun3.sh`**——三个脚本对应后面"多客户端并发测试"。

**Listing 11-2 Zookeeper Deployment（与 Kafka 写在同一个 `kafka-deployment.yml`）：**

```yaml
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: zookeeper-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      component: zookeeper
  template:
    metadata:
      labels:
        component: zookeeper
    spec:
      containers:
      - name: zookeeper
        image: digitalwonderland/zookeeper
        ports:
          - containerPort: 2181
```

**Listing 11-3 Kafka Deployment：**

```yaml
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: kafka-1-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      component: kafka-1
  template:
    metadata:
      labels:
        component: kafka-1
    spec:
      containers:
      - name: kafka-1
        image: pharosproduction/kafka_k8s:v1
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        ports:
          - containerPort: 9092
        env:
          - name: MY_POD_IP
            valueFrom:
              fieldRef:
                fieldPath: status.podIP
          - name: KAFKA_ADVERTISED_PORT
            value: "9092"
          - name: KAFKA_ZOOKEEPER_CONNECT
            value: zookeeper-ip-service:2181
          - name: KAFKA_ADVERTISED_HOST_NAME
            value: $(MY_POD_IP)
          - name: KAFKA_BROKER_ID
            value: "1"
```

| 环境变量 | 取值 | 说明 |
|---|---|---|
| `MY_POD_IP` | `valueFrom.fieldRef.fieldPath: status.podIP` | **下行 API（downward API）**：把 pod 自己的 IP 注入成环境变量 |
| `KAFKA_ADVERTISED_PORT` | `9092` | 对外通告的端口 |
| `KAFKA_ZOOKEEPER_CONNECT` | `zookeeper-ip-service:2181` | 通过 **service 名**连 Zookeeper |
| `KAFKA_ADVERTISED_HOST_NAME` | `$(MY_POD_IP)` | 引用上一步注入的变量，把 pod IP 作为通告主机名 |
| `KAFKA_BROKER_ID` | `1` | broker 编号 |

> [!tip] 为什么必须注入 pod IP
> Kafka 的 `advertised.host.name` 决定了客户端拿到 broker 后**真正去连的地址**。在 K8s 里 pod IP 是动态的，只能通过 downward API 在启动时注入——这是"在 K8s 上跑 Kafka"最容易踩的坑。

**资源限制：** requests `256Mi` / `250m`，limits `512Mi` / `500m`。

**Listing 11-4 Zookeeper Service：**

```yaml
---
apiVersion: v1
kind: Service
metadata:
  name: zookeeper-ip-service
spec:
  type: ClusterIP
  selector:
    component: zookeeper
  ports:
  - name: zookeeper
    port: 2181
    targetPort: 2181
  type: NodePort
```

> [!warning] Listing 11-4 里 `type` 出现了两次
> 先写 `type: ClusterIP`，结尾又写 `type: NodePort`——**同一个 YAML 映射里重复键，后者生效**（实际是 NodePort，这也与 Listing 11-9 里 `zookeeper-ip-service NodePort 2181:30059/TCP` 吻合）。想从集群外做基础队列管理（见 Listings 11-17 / 11-18）就靠这个 NodePort。

> [!warning] 文件名笔误
> Listing 11-4 标题写的是 `kafka-svct.yml`（多一个 t），实际文件是 **`kafka-svc.yml`**（见 Listing 11-1）。Listing 11-5 也有同样的笔误。

**Listing 11-5 Kafka Service：**

```yaml
---
apiVersion: v1
kind: Service
metadata:
  name: kafka-1-ip-service
spec:
  type: ClusterIP
  selector:
    component: kafka-1
  ports:
  - name: kafka
    port: 9092
    targetPort: 9092
```

**Listing 11-6 Product Server Deployment（3 副本）：**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: product-server
  ...
spec:
  replicas: 3
  ...
  template:
    ...
    spec:
      containers:
      - name: product-server
        ...
        env:
          - name: DB_SERVER
            value: postgres
          - name: spring.kafka.bootstrap-servers
            value: kafka-1-ip-service:9092
```

**Listing 11-7 Product Web Deployment（也是 3 副本）：**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: product-web
  ...
spec:
  replicas: 3
  ...
  template:
    ...
    spec:
      containers:
      ...
        env:
          - name: spring.kafka.bootstrap-servers
            value: kafka-1-ip-service:9092
```

> [!tip] 两边都指向同一个 Kafka service
> Product Web（发消息）和 Product Server（收消息）都配 `kafka-1-ip-service:9092`。配合第 5 章学的 **consumer group / 分区**语义，3 个 Product Server 副本会分摊消费。

##### 11.1.3 Run Microservices in Kubernetes（p554）

**Listing 11-8 起 Minikube（`minikube v1.25.2 on Darwin 12.4`）。**

**Listing 11-9 执行 `makeandrun.sh`：**

```bash
(base) binildass-MacBook-Pro:ch11-01 binil$ eval $(minikube docker-env)
(base) binildass-MacBook-Pro:ch11-01 binil$ sh makeandrun.sh
[INFO] Building Kafka Request Reply utility 0.0.1-SNAPSHOT
[INFO] Kafka Request Reply utility ...... SUCCESS [  1.119 s]
[INFO] Ecom-Product-Server-Microservice . SUCCESS [  2.534 s]
[INFO] Ecom-Product-Web-Microservice .... SUCCESS [  0.499 s]
[INFO] Ecom ............................. SUCCESS [  0.002 s]
[INFO] BUILD SUCCESS
...
http://192.168.64.6:32535
NAME                                 READY STATUS  RESTART AGE
kafka-1-deployment-7bcc6dd87f-rxhkd  1/1   Running 0        8s
postgres-89dbf9fd9-g9jx8             1/1   Running 0        7s
product-server-5bb6569674-9dflb      1/1   Running 0        5s
product-server-5bb6569674-g2488      1/1   Running 0        5s
product-server-5bb6569674-nzlv2      1/1   Running 0        5s
product-web-787d9ddf75-9m5c6         1/1   Running 0        4s
product-web-787d9ddf75-g82vm         1/1   Running 0        4s
product-web-787d9ddf75-tn8lk         1/1   Running 0        4s
zookeeper-deployment-886ff5f87-qmnl6 1/1   Running 0        8s
NAME                 TYPE      CLUSTER-IP      PORT(S)
kafka-1-ip-service   ClusterIP 10.98.44.163    9092/TCP
kubernetes           ClusterIP 10.96.0.1       443/TCP
postgres             ClusterIP 10.97.76.252    5432/TCP
product-server       ClusterIP 10.106.100.232  8081/TCP
product-web          LoadBalan 10.110.112.90   8080:32535/TCP
zookeeper-ip-service NodePort  10.111.204.18   2181:30059/TCP
```

> [!note] 8 个 pod 全 Running 才算就绪
> 1 kafka + 1 postgres + **3** product-server + **3** product-web + 1 zookeeper = 8。
> `kafka-request-reply-util` 库会**先**被 Maven 构建（这是它的 jar 是其他模块的依赖）。

> [!warning] `LoadBalan` 是截断
> `product-web` 的 TYPE 显示成 `LoadBalan`，是 `LoadBalancer` 被表格宽度截断，不是真的类型名。

##### 11.1.4 Testing the Microservice Pods（p557）

打开**所有 Product Server 和 Product Web 实例**的终端窗口（各 3 个副本）：

```bash
(base) binildass-MacBook-Pro:~ binil$ kubectl --tail 30 logs -f product-server-5bb6569674-9dflb
...
(base) binildass-MacBook-Pro:~ binil$ kubectl --tail 30 logs -f product-server-5bb6569674-g2488
...
```

**Listings 11-12 ~ 11-15 其余五个终端：**

```bash
(base) binildass-MacBook-Pro:~ binil$ kubectl --tail 30 logs -f product-server-5bb6569674-nzlv2
 :: Spring Boot ::                (v3.2.0)
2023-05-19 13:49:12 INFO  StartupInfoLogger.logStarting:51 - Starting EcomProductServerMicroservice...
Running Changeset: db/changelog/initial-schema_inventory.xml::product::Binildas
Running Changeset: db/changelog/initial-schema_inventory.xml::addAutoIncrement-product::Binildas
Running Changeset: db/changelog/initial-schema_inventory.xml::insert-product-01::Binildas
Running Changeset: db/changelog/initial-schema_inventory.xml::insert-product-02::Binildas
Liquibase: Update has been successful.
2023-05-19 13:49:53 INFO  InitializationComponent.init:42 - Start
2023-05-19 13:49:53 INFO  InitializationComponent.init:67 - End
2023-05-19 13:50:04 INFO  StartupInfoLogger.logStarted:57 - Started EcomProductServerMicroserviceApplication in 57.979 seconds (process running for 69.734)

(base) binildass-MacBook-Pro:~ binil$ kubectl --tail 30 logs -f product-web-787d9ddf75-tn8lk
2023-05-19 13:49:11 INFO  StartupInfoLogger.logStarting:51 - Starting EcomProductWebMicroservice...
2023-05-19 13:49:43 INFO  StartupInfoLogger.logStarted:57 - Started EcomProductWebMicroservice...
```

> [!note] Liquibase changeset 顺序
> `product` → `addAutoIncrement-product` → `insert-product-01` → `insert-product-02`：先建表、加自增、再插两条初始数据。看到 `Liquibase: Update has been successful.` 就说明数据库迁移完成。

**Listing 11-16 / 11-17 从宿主机连 Kafka（用 Zookeeper 的 NodePort）：**

```bash
(base) binildass-MacBook-Pro:ch07-02 binil$ minikube ip
192.168.64.6

(base) binildass-MacBook-Pro:bin binil$ pwd
/Users/binil/Applns/apache/kafka/kafka_2.13-2.5.0/bin
(base) binildass-MacBook-Pro:bin binil$ sh ./kafka-topics.sh --zookeeper 192.168.64.6:30059 --list
(base) binildass-MacBook-Pro:bin binil$
```

> [!tip] 这就是 Listing 11-4 里那第二个 `type: NodePort` 的用途
> 端口 **30059** 来自 Listing 11-9 里 `zookeeper-ip-service NodePort 2181:30059/TCP`。用宿主机上的 `kafka-topics.sh` 直接连，就能从集群外查看 topic。

> [!warning] URL 与 IP 又不一致
> `minikube ip` 是 `192.168.64.6`，但正文给的浏览器地址是 `http://192.168.64.5:8080/product.html`。而且本例 Product Web 是 LoadBalancer，实际地址应为 Listing 11-9 打出的 `http://192.168.64.6:32535`。

**Listing 11-18 测试后再查 topic（topic 被动态创建出来了）：**

```bash
(base) binildass-MacBook-Pro:bin binil$ sh ./kafka-topics.sh --zookeeper 192.168.64.6:30059 --list
__consumer_offsets
product-req-reply-topic
product-req-topic
```

> [!tip] 三个 topic 分别对应什么
> - `__consumer_offsets`：Kafka 内置的**消费者位移** topic
> - `product-req-topic`：Product Web → Product Server 的**请求** topic
> - `product-req-reply-topic`：Product Server → Product Web 的**应答** topic（对应第 4 章的 Return Address 模式）
>
> 这两个业务 topic 是**测试时动态创建**的，与第 4 章 Listing 4-9 的描述一致。

##### 11.1.5 Load Testing the Microservice Pods（p561）

**Listing 11-19 压测脚本：**

```
./02-ProductWeb/
├── pingrun1.sh
├── pingrun2.sh
├── pingrun3.sh
├── pom.xml
└── src
    └── ...
```

**Listings 11-20 ~ 11-22 三个终端并发执行：**

```bash
(base) binildass-MacBook-Pro:02-ProductWeb binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/ch11/ch11-01/02-ProductWeb
(base) binildass-MacBook-Pro:02-ProductWeb binil$ sh pingrun1.sh
...
(base) binildass-MacBook-Pro:02-ProductWeb binil$ sh pingrun2.sh
...
(base) binildass-MacBook-Pro:02-ProductWeb binil$ sh pingrun3.sh
...
```

> [!tip] 压测要看什么
> 先改脚本里的 URL 指向 Product Web；然后**三个终端同时发 cURL**。观察 6 个日志窗口（3 个 Web + 3 个 Server），能看到**负载通过 Kafka 通道从 Product Web 均匀分摊到 Product Server**——这是第 5 章并行处理语义在 K8s 里的复现。
> 三个脚本内容相同，也可以在三个终端里跑**同一个脚本**。

**Listing 11-23 清理（注意提示符笔误是 `ch10-03`）：**

```
service "product-web" deleted
deployment.apps "product-web" deleted
service "product-server" deleted
service "product-server-nodeport" deleted
deployment.apps "product-server" deleted
service "postgres" deleted
deployment.apps "postgres" deleted
persistentvolumeclaim "postgres-persistent-volume-claim" deleted
configmap "postgres-config" deleted
service "zookeeper-ip-service" deleted
service "kafka-1-ip-service" deleted
deployment.apps "zookeeper-deployment" deleted
deployment.apps "kafka-1-deployment" deleted
Untagged: ecom/product-web:latest
Untagged: ecom/product-server:latest
```

#### 11.2 Microservices Over Kafka with MongoDB in k8s（p564）

与上一例结构相同，只是数据库换成 [[MongoDB]]（源自第 6 章「CRUD Microservices over Kafka on MongoDB」+ 第 9 章「Composing Microservice with MongoDB Containers」）。同样用 async HTTP，但浏览器层面是同步体验；同样有**多实例 + 多客户端**。

##### 11.2.1 Design the Microservices Orchestration Topology（p564）

> [!info] 建议复习原书图表：第 545 页 - 图 11-2
> **Kubernetes orchestration topology for microservice**：与图 11-1 几乎一致，唯一差别是把数据库容器换成 **MongoDB**。

##### 11.2.2 Understanding the Source Code（p565）

代码在 `ch11\ch11-02`，与 `ch09\ch09-04` 类似（第 9 章是 Compose 版）。

**Listing 11-24 目录结构：**

```
ch11-02/
├── 01-ProductServer
│   ├── pom.xml
│   └── src
│       └── ...
├── 02-ProductWeb
│   ├── pingrun1.sh
│   ├── pingrun2.sh
│   ├── pingrun3.sh
│   ├── pom.xml
│   └── src
│       └── ...
├── Dockerfile
├── README.txt
├── clean.sh
├── kafka-deployment.yml
├── kafka-request-reply-util
│   ├── pom.xml
│   └── src
│       └── ...
├── kafka-svc.yml
├── makeandrun.sh
├── mongo-deployment.yml
├── mongo-service.yml
├── mongo-volume-claim.yml
├── mongo-volume.yml
├── pom.xml
├── product-server-deployment.yml
├── product-server-service.yml
├── product-web-deployment.yml
└── product-web-service.yml
```

> [!note] 相比 ch11-01 的差异
> `postgres-config.yml` / `postgres-deployment.yml` / `postgres-pvc.yml` / `postgres-svc.yml` → 换成 `mongo-deployment.yml` / `mongo-service.yml` / `mongo-volume-claim.yml` / `mongo-volume.yml`（沿用第 10 章 Mongo 那套：StatefulSet + PV/PVC）。

##### 11.2.3 Run Microservices in Kubernetes（p567）

先起 Minikube，**然后在 Minikube VM 里创建 `mongo-volume.yml` 里配置的 Mongo 数据目录**（同第 10 章 Listing 10-17）。

**Listing 11-25 执行输出：**

```
[INFO] Kafka Request Reply utility ...... SUCCESS [  1.129 s]
[INFO] Ecom-Product-Server-Microservice . SUCCESS [  1.242 s]
[INFO] Ecom-Product-Web-Microservice .... SUCCESS [  0.481 s]
[INFO] Ecom ............................. SUCCESS [  0.002 s]
[INFO] BUILD SUCCESS
[INFO] Total time:  3.023 s
[INFO] Finished at: 2023-05-19T20:17:30+05:30
...
http://192.168.64.6:32627
NAME                                 READY STATUS  RESTART AGE
kafka-1-deployment-7bcc6dd87f-jrdjx  1/1   Running 0       9s
mongo-cluster-0                      1/1   Running 0       8s
product-server-5cc8967574-6p249      1/1   Running 0       6s
product-server-5cc8967574-7gnz9      1/1   Running 0       6s
product-server-5cc8967574-jr2lv      1/1   Running 0       6s
product-web-ff4f65986-9plf7          1/1   Running 0       5s
product-web-ff4f65986-qd9bs          1/1   Running 0       5s
product-web-ff4f65986-s8hm4          1/1   Running 0       5s
zookeeper-deployment-886ff5f87-nv5xn 1/1   Running 0       9s
NAME                 TYPE      CLUSTER-IP     PORT(S)
kafka-1-ip-service   ClusterIP 10.108.5.80    9092/TCP
kubernetes           ClusterIP 10.96.0.1      443/TCP
mongo                ClusterIP 10.103.88.174  27017/TCP
mongo-nodeport       NodePort  10.108.6.234   27017:30001/TCP
product-server       ClusterIP 10.103.49.104  8081/TCP
product-server-np    NodePort  10.109.23.86   8081:30002/TCP
product-web          LoadBalan 10.99.185.187  8080:32627/TCP
zookeeper-ip-service ClusterIP 10.107.235.56  2181/TCP
```

> [!warning] `zookeeper-ip-service` 的类型在两例之间不一致
> 上一例（Listing 11-9）它是 **NodePort `2181:30059/TCP`**，本例却是 **ClusterIP `2181/TCP`**。但两个例子用的是同一份 `kafka-svc.yml`。既然 Listing 11-4 里 `type` 写了两次（ClusterIP 后 NodePort），实际行为取决于集群解析结果——**这是原书配置与实测输出对不上的地方**。
> 另外 `product-server-np` 同样是作者为排版做的缩写（真名 `product-server-nodeport`）。

##### 11.2.4 Testing the Microservice Pods（p569）

访问 `http://192.168.64.6:32627/product.html`；数据目录的检查方式同第 10 章第一个例子。

##### 11.2.5 Load Testing the Microservice Pods（p569）

**Listing 11-26 压测脚本（同前）：**

```
./02-ProductWeb/
├── pingrun1.sh
├── pingrun2.sh
├── pingrun3.sh
├── pom.xml
└── src
    └── ...
```

##### 11.2.6 Connect to the MongoDB Pod Using kubectl（p570）

**Listings 11-27 ~ 11-29 进 Mongo pod 并查数据：**

```bash
(base) binildass-MacBook-Pro:bin binil$ kubectl exec -it mongo-cluster-0 -- sh
#
# mongo
MongoDB shell version v4.2.24
connecting to: mongodb://127.0.0.1:27017/?compressors=disabled&gssapiServiceName=mongodb
...
---
>
> show dbs
admin   0.000GB
config  0.000GB
local   0.000GB
test    0.000GB
> db.getName()
test
> show collections
product
> db.product.find()
{ "_id" : ObjectId("64733f182a010c0eaeda6e30"), ...
{ "_id" : ObjectId("64733f182a010c0eaeda6e31"), ...
```

> [!tip] 一条命令进 Mongo shell
> `kubectl exec -it <pod> -- sh` 进容器，再敲 `mongo` 进 shell。Mongo 版本 **v4.2.24**（与 Listing 10-10 的 `mongo:4.2.24` 一致）。连的是 `127.0.0.1:27017`——**从 pod 内部连自己**。

**Listing 11-30 清理输出**（多了 `mongo` / `mongo-nodeport` / `mongo-cluster` / `mongo-data-db` PVC+PV 的删除）。

#### 11.3 Ingress Routing of Microservices（p573）

在第 10 章第二个例子（ch10-02，PostgreSQL）基础上，**在最前面插一个 Ingress** 来路由外部请求。Ingress 可以用**单个 IP 暴露多个服务**。

> [!note] 本例故意去掉了消息中间件
> 作者明确说：为了让例子**更轻**，以便引入 Ingress 和 Adminer 两个新组件并把复杂度控制在可理解范围内，本例**去掉了微服务之间的消息桥接**（不再用 Kafka）。

##### 11.3.1 Design Ingress Routing Topology（p574）

> [!info] 建议复习原书图表：第 554 页 - 图 11-3
> **Ingress routing topology for microservices**：浏览器请求先被 Ingress 拦截，再按 host 路由到 Product Web（业务服务）或 Adminer（数据库 UI）。

##### 11.3.2 Environment Configurations（p574）

要让 `http://products.acme.test` 和 `http://adminer.acme.test` 能访问，需要**改宿主机的 hosts 文件**。

> [!note] DNS 是怎么工作的（原书的铺垫）
> 每个联网网站都有唯一的 **TCP/IP 地址**；**DNS** 把数字地址翻译成人能记住的名字（如 `www.acme.com`）。首次输入网址时，机器会 ping **DNS 服务器**（通常由 ISP 自动配置）来解析地址；浏览器还会建**隐藏缓存文件**记住这些结果。

**Listing 11-31 改 `/etc/hosts`：**

```bash
(base) binildass-MacBook-Pro:ch11-03 binil$ minikube ip
192.168.64.5
(base) binildass-MacBook-Pro:~ binil$ sudo nano /etc/hosts
192.168.64.5  adminer.acme.com
192.168.64.5  products.acme.com
(base) binildass-MacBook-Pro:~ binil$ ^O (To Save)
(base) binildass-MacBook-Pro:~ binil$ ^X (To Exit)
(base) binildass-MacBook-Pro:~ sudo killall -HUP mDNSResponder
```

| 步骤 | 操作 |
|---|---|
| 1 | `minikube ip` 拿到 IP（这里是 `192.168.64.5`） |
| 2 | `sudo nano /etc/hosts` 加两行，把 IP 映射到两个主机名 |
| 3 | **Ctrl+O** 保存，**Ctrl+X** 退出 |
| 4 | `sudo killall -HUP mDNSResponder` **刷新 DNS 缓存**，否则改动不生效 |

> [!warning] hosts 里的域名与 Ingress 规则里的不一致
> hosts 文件写的是 **`adminer.acme.com` / `products.acme.com`（.com）**，而 Listing 11-33 的 Ingress 规则里 host 是 **`adminer.acme.test` / `products.acme.test`（.test）**。两者对不上，按原书照抄**路由不会命中**。实际操作时必须统一（要么都 .test，要么都 .com）。

> [!info] 建议复习原书图表：第 555 页 - 图 11-4 / 第 556 页 - 图 11-5
> **Editing the host files** / **Adding hostnames**：`nano` 编辑 hosts 文件的截图。

##### 11.3.3 Understanding the Source Code（p576）

代码在 `ch11\ch11-03`，与 `ch10\ch10-01` 类似，新增两个组件：**Ingress** 和 **Adminer**。

两个 presentation / UI 服务：

| URL | 作用 |
|---|---|
| `http://products.acme.test` | 用户与 **Product Web** 微服务交互 |
| `http://adminer.acme.test` | 用户与 **PostgreSQL 数据库**交互（Adminer UI） |

**Listing 11-32 目录结构（`.yaml`/`.yml` 混用）：**

```
./ch11-03/
├── 01-ProductServer
│   ├── make.sh
│   ├── pom.xml
│   └── src
│       └── main
├── 02-ProductWeb
│   ├── make.sh
│   ├── pom.xml
│   └── src
│       └── main
├── Dockerfile
├── README.txt
├── adminer-deployment.yaml
├── adminer-svc.yaml
├── clean.sh
├── ingress-controller.yaml
├── makeandrun.sh
├── pom.xml
├── postgres-config.yml
├── postgres-deployment.yml
├── postgres-pvc.yml
├── postgres-svc.yml
├── product-server-deployment.yml
├── product-server-service.yml
├── product-web-deployment.yml
└── product-web-service.yml
```

**Listing 11-33 Ingress 定义：**

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ingress-service
  annotations:
    kubernetes.io/ingress.class: nginx
spec:
  rules:
    - host: "adminer.acme.test"
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: adminer
                port:
                  number: 8080
    - host: "products.acme.test"
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: product-web
                port:
                  number: 8080
```

> [!note] 三段结构
> `kind`（Ingress）→ `metadata`（名字 + **`annotations`**，用来配置 Ingress 行为，这里用最简单的 `kubernetes.io/ingress.class: nginx`）→ `spec.rules`（按 host 路由到指定 ClusterIP service + 端口）。

> [!warning] 文件名后缀不一致
> 目录树里是 **`ingress-controller.yaml`**，Listing 11-33 标题写的是 **`ingress-controller.yml`**。功能上等价（K8s 两者都认），但原书不统一。

**Listing 11-34 Adminer Deployment：**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: adminer
  labels:
    app: adminer
    group: db
spec:
  replicas: 1
  selector:
    matchLabels:
      app: adminer
  template:
    metadata:
      labels:
        app: adminer
        group: db
    spec:
      containers:
        - name: adminer
          image: adminer:4.8.1-standalone
          ports:
          - containerPort: 8080
          imagePullPolicy: IfNotPresent
          env:
            - name: ADMINER_DESIGN
              value: pepa-linha
            - name: ADMINER_DEFAULT_SERVER
              value: postgres
```

| 配置 | 值 | 说明 |
|---|---|---|
| 镜像 | `adminer:4.8.1-standalone` | Adminer 数据库管理 UI，**standalone** 版自带 PHP 服务 |
| 端口 | `8080` | 与 Ingress 后端端口一致 |
| `imagePullPolicy` | `IfNotPresent` | 本地有就不拉（对比前面微服务用的 `Never`） |
| `ADMINER_DESIGN` | `pepa-linha` | UI 主题 |
| `ADMINER_DEFAULT_SERVER` | `postgres` | **默认连接的数据库服务器** = `postgres` service 名 |

> [!tip] `ADMINER_DEFAULT_SERVER=postgres` 是点睛之笔
> 它直接指向 K8s 里的 `postgres` **service 名**，所以打开 Adminer UI 时就已预填好数据库地址——和第 10 章"Product Server 与 PostgreSQL 共用同一个 ConfigMap"是同一思路：**用 service 名屏蔽动态 IP**。

**Listing 11-35 Adminer Service：**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: adminer
  labels:
    group: db
spec:
  type: ClusterIP
  selector:
    app: adminer
  ports:
    - port: 8080
      targetPort: 8080
```

> [!warning] 文件名后缀又不一致
> 目录树是 `adminer-svc.yaml`，Listing 标题写 `adminer-svc.yml`。

##### 11.3.4 Run Ingress and Microservices in Kubernetes（p581）

前提：Minikube 已启动，且**已启用 Ingress add-on**（见 Appendix E）。

**Listing 11-36 执行输出：**

```
[INFO] Ecom-Product-Server-Microservice . SUCCESS [  2.975 s]
[INFO] Ecom-Product-Web-Microservice .... SUCCESS [  0.660 s]
[INFO] Ecom ............................. SUCCESS [  0.020 s]
[INFO] BUILD SUCCESS
[INFO] Total time:  3.850 s
[INFO] Finished at: 2023-05-28T22:17:15+05:30
...
Successfully tagged ecom/product-web:latest
Successfully tagged ecom/product-server:latest
configmap/postgres-config created
persistentvolumeclaim/postgres-persistent-volume-claim created
deployment.apps/postgres created
service/postgres created
deployment.apps/adminer created
service/adminer created
deployment.apps/product-server created
service/product-server created
deployment.apps/product-web created
service/product-web created
ingress.networking.k8s.io/ingress-service created
http://192.168.64.6:31858
NAME                              READY   STATUS    RESTART
adminer-847f44cbd4-hg4gf          1/1     Running   0
postgres-89dbf9fd9-vr8k2          0/1     Pending   0
product-server-5bf9db77dc-v9jl7   1/1     Running   0
product-web-7496dc46f9-fqfkq      1/1     Running   0
NAME           TYPE      CLUSTER-IP      PORT(S)          AGE
adminer        ClusterIP 10.104.83.51    8080/TCP         4s
kubernetes     ClusterIP 10.96.0.1       443/TCP          11d
postgres       ClusterIP 10.104.112.235  5432/TCP         5s
product-server ClusterIP 10.104.42.20    8081/TCP         4s
product-web    NodePort  10.106.179.41   8080:31858/TCP   4s
```

> [!warning] `postgres` pod 是 `0/1 Pending`
> 这条输出是**刚创建完立刻** `kubectl get pods` 的结果，PostgreSQL 还在拉镜像/调度中（Pending）。原书没说明，容易被误读成故障——实际上等一会儿会变 Running（`sleep 3` 显然不够）。

> [!note] Product Web 这次是 NodePort
> 本例 `product-web` service 类型是 **NodePort**（`8080:31858/TCP`），而不是前几例的 LoadBalancer——因为外部流量改由 **Ingress** 统一入口。

> [!warning] Listing 11-36 里 `eval $(minikube docker-env)` 执行了两次
> 脚本输出开头连续出现两行 `eval $(minikube docker-env)`（且 `pwd` 夹在中间），是原书排版重复。

##### 11.3.5 Describing Ingress（p583）

**Listing 11-37：**

```bash
(base) binildass-MacBook-Pro:~ binil$ kubectl describe ingress
Name:             ingress-service
Labels:           <none>
Namespace:        default
Address:          192.168.64.6
Ingress Class:    <none>
Default backend:  <default>
Rules:
  Host                Path  Backends
  ----                ----  --------
  adminer.acme.test
                      /   adminer:8080 (10.244.1.234:8080)
  products.acme.test
                      /   product-web:8080 (10.244.1.233:8080)
Annotations:          kubernetes.io/ingress.class: nginx
Events:
  Type    Reason  Age                    From                      Message
  ----    ------  ---------------------  ------------------------  --------
  Normal  Sync    7m15s (x2 over 7m44s)  nginx-ingress-controller  Scheduled for sync
```

> [!tip] `describe ingress` 能看出三件事
> 1. **Address**：Ingress 对外地址 `192.168.64.6`（就是 Minikube IP）。
> 2. **Rules**：两条 host 规则各自映射到哪个 service 的哪个端口，括号里是**当前后端 pod 的实际 IP:端口**（`10.244.1.234:8080`、`10.244.1.233:8080`）。
> 3. **Events**：`nginx-ingress-controller` 的 `Scheduled for sync` —— 说明 nginx ingress controller 已经接管并同步了规则。

##### 11.3.6 Testing the Microservice Pods（p584）

- 访问 `http://products.acme.test/product.html`

> [!info] 建议复习原书图表：第 565 页 - 图 11-6
> **Accessing the Product Web microservice using the hostname**：直接用**主机名**（而非 IP:端口）访问 Product Web——这就是 Ingress + hosts 配置的效果。

> [!info] 建议复习原书图表：第 566 页 - 图 11-7
> **Accessing the PostgreSQL database using the Adminer UI**：访问 `http://adminer.acme.test` 打开 Adminer 登录页（服务器已预填 `postgres`）。

> [!info] 建议复习原书图表：第 567 页 - 图 11-8
> **Adminer UI displaying the new tables**：登录后能看到 Product 表及数据。

**Listing 11-38 清理**（多了 `adminer` service/deployment 和 `ingress.networking.k8s.io "ingress-service"` 的删除）。

#### 11.4 Summary（p589）

- 第 10 章讲 K8s + SQL/NoSQL；第 11 章把 **[[Kafka]] 搬进 K8s**，并验证「consumer/provider **多实例**之间的关联关系」在 K8s 工具集里同样成立。
- 最后学了 **Ingress**：**单个 IP 暴露多个服务**，是向外部暴露多服务的实用且经济的方式。
- 下一步：当微服务超过十几个时，用什么工具进一步降低和管理复杂度——第 12 章。

---

### Chapter 12 Automating Kubernetes Deployment and Helm（p591）

> [!abstract] 本章主线
> 从单体到微服务的旅程带来了**选择性扩容、并行发布**等好处，但服务一多就难以管理。Kubernetes 把多个微服务归到一个部署里简化了流程，但在**整个开发生命周期**中管理 K8s 应用仍有挑战：**版本管理、环境变量配置、资源分配、更新、回滚**。**Helm** 正是为此而生，让部署更**一致、可重复、可靠**。
> 教学策略：先把例子**剥到最小**（Hello World），专注自动化步骤；引入 Helm 后再把多微服务例子搬回来，展示 Helm 在复杂度上升时的价值。

本章覆盖：

1. Reintroducing the Hello World Spring Boot microservices
2. Automating Docker interactions
3. Automating Kubernetes interactions
4. Introducing Helm
5. Using Helm to deploy a multi-microservice
6. Using **Helmfile** to deploy a multi-microservice

#### 12.1 Introducing a Simple Java Microservice（p592）

##### 12.1.1 Designing Your Simple Microservices（p592）

> [!info] 建议复习原书图表：第 573 页 - 图 12-1
> **A simple microservice**：单个 Spring Boot REST 服务，浏览器直接访问——全章后续所有自动化都围绕它展开。

##### 12.1.2 Code Organization（p593）

**Listing 12-1（`ch12\ch12-01`）：**

```
./ch12-01/
├── README.txt
├── clean.sh
├── make.sh
├── pom.xml
├── run.sh
└── src
    └── main
        ├── java
        │   └── com
        │       └── acme
        │           └── ecom
        │               └── product
        │                   └── Application.java
        └── resources
            ├── application.yml
            └── log4j2-spring.xml
```

> [!note] 只有一个 Java 类
> 标准 Maven 结构，`pom.xml` 在根目录。**`make.sh`**（构建）+ **`run.sh`**（运行）+ **`clean.sh`**（清理）三个脚本是后续自动化例子的骨架。

##### 12.1.3 Understanding the Source Code（p594）

**Listing 12-2 `Application.java`：**

```java
@SpringBootApplication
@RestController
public class Application {
    private static final Logger LOGGER =
        LoggerFactory.getLogger(Application.class);
    private static volatile long times = 0L;

    @RequestMapping("/")
    public String home() {
        LOGGER.info("Start");
        ++times;
        LOGGER.debug("Inside hello.Application.home() : {}",
            times);
        LOGGER.info("Returning...");
        return "Hello Docker World : " + times;
    }
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
        LOGGER.info("Started...");
    }
}
```

> [!tip] `times` 是本例的"状态探针"
> 一个 `static volatile long` 计数器，每访问一次 `/` 就 `++`。后面做**扩缩容、多实例**测试时，看返回的 `Hello Docker World : N` 里的数字就能判断请求落在哪个实例上。

##### 12.1.4 Build and Run the Microservice（p595）

**Listing 12-3 构建 / Listing 12-4 运行：**

```bash
(base) binildass-MacBook-Pro:ch12-01 binil$ sh make.sh
[INFO] BUILD SUCCESS
[INFO] Total time:  1.569 s
[INFO] Finished at: 2023-05-20T11:17:49+05:30

(base) binildass-MacBook-Pro:ch12-01 binil$ sh run.sh
  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::                (v3.2.0)
2023-05-20 11:19:04 INFO  StartupInfoLogger.logStarting:51 - Starting Application v0.0.1-SNAPSHOT ...
2023-05-20 11:19:04 DEBUG StartupInfoLogger.logStarting:52 - Running with Spring Boot v3.0.6...
2023-05-20 11:19:04 INFO  SpringApplication.logStartupProfileInfo:632 - No active profile set...
2023-05-20 11:19:05 INFO  StartupInfoLogger.logStarted:57 - Started Application ...
2023-05-20 11:19:05 INFO  Application.main:50 - Started...
2023-05-20 11:19:10 INFO  Application.home:40 - Start
2023-05-20 11:19:10 DEBUG Application.home:42 - Inside hello.Application.home() : 1
2023-05-20 11:19:10 INFO  Application.home:43 - Returning...
```

> [!warning] banner 与日志里的 Spring Boot 版本不一致
> banner 显示 **`v3.2.0`**，紧接着的 DEBUG 日志却写 **`Running with Spring Boot v3.0.6...`**。这是本书反复出现的版本漂移（banner 被统一刷新过，但依赖实际版本没同步）。

##### 12.1.5 Testing the Microservice（p597）

```bash
(base) binildass-MacBook-Pro:~ binil$ curl http://127.0.0.1:8080/
Hello Docker World : 1
```

也可以直接用浏览器访问 `http://127.0.0.1:8080/`。

> [!note] 后续三例的递进
> 接下来三个例子会**逐级提升这个微服务的构建/打包自动化程度**（Docker 构建 → Docker 推送 → K8s 部署），之后才引入 Helm。

#### 12.2 Automating the Docker Build（p597）

本节用 **`dockerfile-maven-plugin`** 把 Maven 与 Docker 集成起来。

##### 12.2.1 Understanding the Source Code（p597）

代码在 `ch12\ch12-02`；应用组件还是那个 `Application.java`，**增加的是让 Maven 使用 dockerfile-maven-plugin 的配置**。

**Listing 12-6 pom.xml 片段：**

```xml
    <build>
        <plugins>
            ...
            <plugin>
                <groupId>com.spotify</groupId>
                <artifactId>
                    dockerfile-maven-plugin
                </artifactId>
                <version>1.4.13</version>
                <configuration>
                    <repository>
                        ${docker.image.prefix}/
                            ${project.artifactId}
                    </repository>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

> [!note] Spotify 插件的定位
> 它**替你在命令行跑 Docker 命令**，用的是你自己的 Dockerfile。好处：**Docker 相关知识仍然集中在 Dockerfile 里**，很多人更喜欢这种方式。

> [!warning] Listing 12-6 的 XML 片段不完整
> 片段**以 `</project>` 开头**（闭合标签在前），这是原书摘录时的排版错误，直接照抄不是合法 XML。真实位置应是在 `<build><plugins>` 里加这个 `<plugin>`。另外镜像名由 `${docker.image.prefix}/${project.artifactId}` 拼成。

##### 12.2.2 Build and Run the Microservice（p599）

**Listing 12-7 起 Minikube（这次版本较新）：**

```bash
(base) binildass-MacBook-Pro:~ binil$ minikube start
  minikube v1.30.1 on Darwin 13.3
  Using the hyperkit driver based on existing profile
  Starting control plane node minikube in cluster minikube
  Restarting existing hyperkit VM for "minikube" ...
  Preparing Kubernetes v1.26.3 on Docker 20.10.23 ...
...
  Verifying ingress addon...
  Enabled addons: ingress-dns, storage-provisioner, default-storageclass, ingress
  Done! kubectl is now configured to use "minikube" cluster and "default" namespace by default
```

> [!note] 环境版本（本章与前面不同）
> minikube **v1.30.1** / Darwin 13.3 / **hyperkit** driver / Kubernetes **v1.26.3** / Docker **20.10.23**；已启用 addons：**ingress-dns、storage-provisioner、default-storageclass、ingress**。

**Listing 12-8 构建镜像（用 `mvn dockerfile:build`）：**

```bash
(base) binildass-MacBook-Pro:ch12-02 binil$ sh make.sh
[INFO] -< com.acme.ecom.product:spring-boot-docker-k8s-helm >-
[INFO] Building Spring Boot μS 0.0.1-SNAPSHOT
[INFO] ---------------------- [ jar ]---------------------
...
[INFO] Successfully built 0c23b3413de1
[INFO] Successfully tagged binildas/spring-boot-docker-k8s-helm:latest
[INFO] -------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] Total time:  13.935 s
[INFO] Finished at: 2023-05-20T11:54:39+05:30
```

**Listing 12-9 查看镜像：**

```bash
(base) binildass-MacBook-Pro:~ binil$ docker images
REPOSITORY                           TAG    IMAGE ID
binildas/spring-boot-docker-k8s-helm latest 0c23b3413de1
...
```

> [!warning] Listing 12-8 的提示符笔误
> `pwd` 显示 `ch12-02`，但 `eval $(minikube docker-env)` 那一行的提示符是 **`ch12-04`**。

**推送到 Docker 公共 registry 前的准备（Listings 12-10 / 12-11）：**

```bash
(base) binildass-MacBook-Pro:~ binil$ HUB_TOKEN=$(curl -s -H "Content-Type: application/json" -X POST -d '{"username": "binildas" , "password": "********" }' https://hub.docker.com/v2/users/login/ | jq -r .token)
(base) binildass-MacBook-Pro:~ binil$ echo $HUB_TOKEN
eyJ4NWMiOlsiTUlJQytUQ0NBc...

(base) binildass-MacBook-Pro:~ binil$ curl -i -X DELETE -H "Accept: application/json" -H "Authorization: JWT $HUB_TOKEN" https://hub.docker.com/v2/repositories/binildas/spring-boot-docker-k8s-helm/tags/latest/
HTTP/1.1 204 No Content
```

> [!tip] 用 Docker Hub API 拿 token 再删 tag
> 1. `POST https://hub.docker.com/v2/users/login/` 带 `username`/`password`，用 `jq -r .token` 取出 JWT。
> 2. `DELETE .../repositories/<namespace>/<repo>/tags/latest/` 带 `Authorization: JWT $HUB_TOKEN`。
> 3. 成功返回 **204 No Content**。
> 作者先删掉远端已有的同名 tag，是为了后面能**干净地验证推送确实成功**。

**Listings 12-12 ~ 12-15 手工登录、推送、删本地镜像、再拉起：**

```bash
(base) binildass-MacBook-Pro:~ binil$ eval $(minikube docker-env)
(base) binildass-MacBook-Pro:~ binil$ docker login
Authenticating with existing credentials...
WARNING! Your password will be stored unencrypted in /Users/binil/.docker/config.json.
Configure a credential helper to remove this warning. See
https://docs.docker.com/engine/reference/commandline/login/#credentials-store
Login Succeeded

(base) binildass-MacBook-Pro:~ binil$ docker push binildas/spring-boot-docker-k8s-helm:latest
The push refers to repository [docker.io/binildas/spring-boot-docker-k8s-helm]
250c3b6ce2b0: Pushed
1bc0685fedc8: Pushed
cc66d1dae976: Pushed
ceaf9e1ebef5: Pushed
9b9b7f3d56a0: Pushed
f1b5933fe4b5: Pushed
latest: digest: sha256:083ad89fa86e9852ba783eadb5f9c174e746ba1e0cc8404f24cc6d76fdcd9345 size: 1575

(base) binildass-MacBook-Pro:~ binil$ docker rmi binildas/spring-boot-docker-k8s-helm
Untagged: binildas/spring-boot-docker-k8s-helm:latest
Untagged: binildas/spring-boot-docker-k8s-helm@sha256:083ad...
Deleted: sha256:9889cb2fe045eb9f5b7b3811796377440f5f6890fda...

(base) binildass-MacBook-Pro:ch12-02 binil$ sh run.sh
Unable to find image 'binildas/spring-boot-docker-k8s-helm:latest' locally
latest: Pulling from binildas/spring-boot-docker-k8s-helm
5843afab3874: Already exists
53c9466125e4: Already exists
d8d715783b80: Already exists
af78a462dd1f: Pull complete
71d05ae2a767: Pull complete
04170f3d7f6b: Pull complete
Digest: sha256:275170154dd952be90cffdff0b585d28975a47070d75f59e5f782862bb36a864
Status: Downloaded newer image for binildas/spring-boot-docker-k8s-helm:latest
 :: Spring Boot ::                (v3.2.0)
2023-05-20 07:07:33 INFO  StartupInfoLogger.logStarting:51 - Starting Application using Java...
2023-05-20 07:07:33 DEBUG StartupInfoLogger.logStarting:52 - Running with Spring Boot v3.0.6...
2023-05-20 07:07:35 INFO  StartupInfoLogger.logStarted:57 - Started Application ...
```

> [!tip] 推送后再 `rmi` 再 `run` 是"证明推送成功"的手法
> 与第 7 章 Listing 7-36 完全一样的套路：push → 删本地 → run 时只能从 Hub 拉。
> 注意**推送的 digest（`083ad89...`）与拉取的 digest（`275170154...`）不一样**——因为 push 的是**本地构建的层**，pull 的是 **registry 重新压缩/规范化的层摘要**。这是正常现象，不是错误。

> [!warning] Listing 12-13 的命令里有软连字符
> 原书 `docker push ­binildas/spring-boot-docker-k8s-helm:latest`（镜像名前有不可见的软 hyphen），照抄会报镜像名无效。

##### 12.2.3 Testing the Microservice（p605）

```bash
(base) binildass-MacBook-Pro:~ binil$ minikube ip
192.168.64.6
```

访问 `http://192.168.64.6:8080/` 或用 cURL。

**Listing 12-17 查看容器：**

```bash
(base) binildass-MacBook-Pro:~ binil$ docker ps -a
CONTAINER ID   IMAGE                                        COMMAND                  CREATED          STATUS         PORTS                    NAMES
f39c79e72b6f   binildas/spring-boot-docker-k8s-helm:latest  "java -cp app:app/li..." 18 minutes ago   Up 18 minutes  0.0.0.0:8080->8080/tcp   sad_chandrasekhar
```

> [!warning] 两处文本瑕疵
> 1. 正文说 "as shown in **Listing 12-5**"，但 Listing 12-5 是 ch12-01 的 cURL 示例；本节应该用新的 Listing 编号。
> 2. Listing 12-17 结尾出现一行孤立的 `(base) binildass-MacBook-Pro:~ binil$ eval $`（命令没写完）。

#### 12.3 Automating Docker Push（p606）

比上一例**多自动化一步**：连 push 也自动化。本节改用 Google 的 **Jib** 插件。

##### 12.3.1 Understanding the Source Code（p606）

代码在 `ch12\ch12-03`；应用类还是 `Application.java`。这一级自动化在第 7 章第二个例子已见过，这里为了完整性再做一遍，**但 jib 插件配置更多**。

**Listing 12-18 `ch12/ch12-03/pom.xml`：**

```xml
<project>
    ...
    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>
                    spring-boot-maven-plugin
                </artifactId>
            </plugin>
            <plugin>
                <groupId>com.google.cloud.tools</groupId>
                <artifactId>
                    jib-maven-plugin
                </artifactId>
                <version>3.3.2</version>
                <configuration>
                    <to>
                        <image>
                            binildas/${project.artifactId}
                        </image>
                    </to>
                    <container>
                        <creationTime>
                            USE_CURRENT_TIMESTAMP
                        </creationTime>
                        <ports>
                            <port>8080</port>
                        </ports>
                    </container>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

| 配置项 | 作用 |
|---|---|
| `<to><image>binildas/${project.artifactId}</image>` | 目标镜像名，用 Maven 属性拼出来 |
| `<container><creationTime>USE_CURRENT_TIMESTAMP</creationTime>` | **用当前时间作为镜像创建时间**（而不是清零）—— 这正好解决第 7 章里 `52 years ago` 的问题 |
| `<container><ports><port>8080</port>` | 声明容器暴露端口 8080 |

> [!note] Docker Hub 凭据
> 见第 7 章 Listing 7-22 的 Maven `settings.xml` 配置；本章直接进入构建和推送。

##### 12.3.2 Build and Run the Microservice（p608）

**Listing 12-19 `mvn clean compile jib:build` 输出要点：**

```
[INFO] Using credentials from Docker config (/Users/binil/.docker/config.json) for ...
[INFO] The base image requires auth. Trying again for eclipse-temurin:17-jre...
[INFO] Using credentials from Docker config (/Users/binil/.docker/config.json) for ...
[INFO] Using base image with digest: sha256:620beab172aa...
[INFO] Container entrypoint set to [java, -cp, @/app/jib-classpath-file, com.acme.ecom.product.Application]
[INFO] Built and pushed image as binildas/spring-boot-docker-k8s-helm
[INFO] Executing tasks:
[INFO] [==============================] 100.0% complete
[INFO] BUILD SUCCESS
[INFO] Total time:  27.088 s
[INFO] Finished at: 2023-05-20T13:09:48+05:30
```

> [!tip] 与第 7 章 Jib 输出的两点差异
> 1. 基础镜像是 **`eclipse-temurin:17-jre`**（第 7 章是 `8-jre`）——本例跑在 **Java 17** 上。
> 2. 凭据来源是 **`Docker config (/Users/binil/.docker/config.json)`**（第 7 章是 `Maven settings file`）。Jib 会依次尝试多种凭据来源。
> 3. classpath 写法变成 **`@/app/jib-classpath-file`**（Java 的 `@argfile` 语法），避免命令行过长。

**Listing 12-20 运行：**

```
 :: Spring Boot ::                (v3.2.0)
2023-05-20 07:45:25 INFO  StartupInfoLogger.logStarting:51 - Starting Application using Java 17-ea ...
2023-05-20 07:45:25 DEBUG StartupInfoLogger.logStarting:52 - Running with Spring Boot v3.0.6...
2023-05-20 07:45:27 INFO  StartupInfoLogger.logStarted:57 - Started Application in 2.809 seconds ...
2023-05-20 07:46:08 INFO  Application.home:40 - Start
2023-05-20 07:46:08 DEBUG Application.home:42 - Inside hello.Application.home() : 1
```

##### 12.3.3 Testing the Microservice（p611）

访问 `http://192.168.64.6:8080/`。

> [!warning] 交叉引用编号错误
> 正文说 "find the Minikube IP first, as shown in **Listing 12-6**"，但 Listing 12-6 是 ch12-02 的 pom.xml 片段；应该是 **Listing 12-16**（取 Minikube IP）。

#### 12.4 Automating Kubernetes Deployment（p611）

再进一步：把 **Kubernetes 部署**也自动化（第 10-11 章其实一直在做，所以本节不再逐条解释，只讲怎么构建和运行）。用的还是 **Spotify Maven 插件**。

##### 12.4.1 Code Organization（p611）

**Listing 12-21（`ch12\ch12-04`）：**

```
./ch12-04/
├── Dockerfile
├── README.txt
├── clean.sh
├── k8s
│   ├── deployment.yml
│   └── service.yml
├── make.sh
├── pom.xml
├── run.sh
└── src
    └── main
        ├── java
        │   └── com
        │       └── acme
        │           └── ecom
        │               └── product
        │                   └── Application.java
        └── resources
            ├── application.yml
            └── log4j2-spring.xml
```

> [!note] 新东西只有 `k8s/` 目录
> `k8s/deployment.yml` + `k8s/service.yml` 两个描述符，其余与 ch12-01 一致。

##### 12.4.2 Build and Run the Microservice（p613）

**构建命令：** `mvn clean package dockerfile:build`（Listing 12-22）。

**Listing 12-23 `run.sh` 把所有命令 consolidated：**

```bash
eval $(minikube docker-env)
kubectl create -f ./k8s/deployment.yml
kubectl create -f ./k8s/service.yml
minikube service springboothelm --url
sleep 3
kubectl get pods
kubectl get services
```

**Listing 12-24 执行输出：**

```
deployment.apps/springboothelm created
service/springboothelm created
http://192.168.64.6:30048
```

> [!warning] Listing 12-22 / 12-24 的命令尾部粘了 `clear`
> 原书写作 `eval $(minikube docker-env)clear` —— `clear` 是另一条命令被粘连到同一行了，实际是两条：`eval $(minikube docker-env)` 和 `clear`。

##### 12.4.3 Testing the Microservice（p614）

> [!warning] 测试 URL 与实际服务类型不匹配
> 正文给的是 `http://192.168.64.6:8080/`，但 Listing 12-24 里 `minikube service springboothelm --url` 打出的是 **`http://192.168.64.6:30048`**（NodePort）。应该访问后者，或改用 LoadBalancer。

#### 12.5 Helm（p614）

> [!question] 为什么需要 Helm？
> 前面大量例子都用 YAML 部署 K8s。**当微服务数量增加、部署环境（Development / Testing / Staging …）增加，YAML 文件就会爆炸**。
> 作者的真实场景：公司卖航空客运/货运预订的 SaaS，需要达到 **Level 4 SaaS 成熟度**（同一实例按租户功能适配多家航空公司），同时要部署到多套环境。Helm 用**带版本信息的单一部署 YAML** 解决这个问题，**几条命令就能管理非常大的 K8s 集群**。

##### 12.5.1 What Is Helm?（p615）

- Helm 是 **Kubernetes 的包管理器**：安装、升级、卸载、**回滚**集群里的工作负载。
- 类比 Linux 上的 **yum / apt**：Helm 把部署当作"安装在 K8s 平台上的应用"。
- Helm 要求把 manifest 放在**特定的目录结构**里，这个目录结构被视为**一个包**，叫做 **chart**。
- **Chart 可以嵌套**（nested），用一个层次化目录结构一次安装多个应用。
- 为了方便管理 chart 及**同一 chart 的多个版本**，这些文件夹可以被**归档并存放在 repository 里**。

##### 12.5.2 Helm Nomenclature（p615）

| 概念 | 含义 |
|---|---|
| **Chart** | 包含 K8s 部署所需的一切（deployment / service / secrets / config maps 的 YAML）+ 若干 Helm 专有文件，按固定目录结构组织 |
| **Config** | 一个或多个 YAML 文件，包含部署 K8s 应用所需的**配置信息**；集群里的资源就是按这些值来部署的 |
| **Release** | **chart 的一个运行实例**。执行 `helm install` 时，Helm 取 config、与 chart 文件合并、部署全部 K8s 资源。**一个 chart 可以有多个 release** |

##### 12.5.3 Client-Server Helm Architecture（p616）

> [!info] 建议复习原书图表：第 596 页 - 图 12-2
> **Helm architecture**：Client(CLI) 在本地工作站，Tiller 在 K8s 集群内。

| 组件 | 位置 | 职责 |
|---|---|---|
| **Tiller** | K8s 集群内的服务端 | Helm 通过它管理 K8s 应用；它与 **Kubernetes API server** 交互完成 install / upgrade / query / remove。快速开发时也可本地运行并连接远程集群 |
| **Client（CLI）** | 用户本地工作站 | 类似 C/S 模型：CLI 用来"推"你需要的资源；Tiller 在集群内负责**创建/更新/删除** chart 的资源 |

> [!warning] Tiller 已被废弃
> **Helm 2 之后（Helm v2.16.7）Tiller 服务端已 deprecated**。作者说这不影响本书例子（Helm 3 起直接由客户端与 API server 通信）。

##### 12.5.4 How Helm Works（p617）

回到第 11 章第一个例子：Product Server 的 `replicas: 3`（Listing 12-25）。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: product-server
  ...
spec:
  replicas: 3
  ...
  template:
    ...
    spec:
      containers:
      - name: product-server
        ...
        env:
          - name: DB_SERVER
            value: postgres
          - name: spring.kafka.bootstrap-servers
            value: kafka-1-ip-service:9092
```

> [!tip] Helm 的核心价值就在这一个问题上
> 假设 **staging 只需要 1 个实例**：不修改描述符的话，你得改 YAML 再重新部署。更好的做法是**用 Helm 把字段按环境参数化**——把 `replicas` 的静态值换成从 **`values.yaml`** 里取的值。
> 这样 Helm 帮你**把"可配置的字段值"与"实际 YAML 描述符"分离**。

#### 12.6 Helm Package Microservice（p619）

本节把上一例（ch12-04）**Helm 化**。假设你已按 Appendix E 装好 Helm。

##### 12.6.1 Code Organization（p619）

**Listing 12-26（`ch12\ch12-05`）：**

```
./ch12-05/
├── README.txt
├── clean.sh
├── make.sh
├── pom.xml
├── springboothelm
│   ├── Chart.yaml
│   ├── charts
│   ├── templates
│   │   ├── NOTES.txt
│   │   ├── _helpers.tpl
│   │   ├── deployment.yaml
│   │   ├── ingress.yaml
│   │   ├── service.yaml
│   │   ├── serviceaccount.yaml
│   │   └── tests
│   │       └── test-connection.yaml
│   └── values.yaml
└── src
    └── main
        ├── java
        │   └── com
        │       └── acme
        │           └── ecom
        │               └── product
        │                   └── Application.java
        └── resources
            ├── application.yml
            └── log4j2-spring.xml
```

> [!note] 不用手写这些文件
> 原书明确说：**别慌，你不需要手工创建这些文件**，很多可以自动生成（见 12.6.2）。
> 对比 Listing 12-27 自动生成的版本，这里少了 `hpa.yaml`（作者手工删掉了）。

> [!warning] Listing 编号重复
> 正文说代码组织见 "**Listing 12-25**"，但 Listing 12-25 已经被 12.5.4 节的 Product Server YAML 占用了。实际应为 **Listing 12-26**。

##### 12.6.2 Creating Your First Helm Chart（p620）

**步骤：** 确保 Minikube 已运行 → 删掉下载代码里的 `springboothelm` 文件夹 → 在项目根目录执行 `helm create`。

**Listing 12-27：**

```bash
(base) binildass-MacBook-Pro:ch12-05 binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/Code/ch12/ch12-05
(base) binildass-MacBook-Pro:ch12-05 binil$ helm create springboothelm
Creating springboothelm
(base) binildass-MacBook-Pro:ch12-05 binil$ tree ./springboothelm/
./springboothelm/
├── Chart.yaml
├── charts
├── templates
│   ├── NOTES.txt
│   ├── _helpers.tpl
│   ├── deployment.yaml
│   ├── hpa.yaml
│   ├── ingress.yaml
│   ├── service.yaml
│   ├── serviceaccount.yaml
│   └── tests
│       └── test-connection.yaml
└── values.yaml
3 directories, 10 files
```

**Listing 12-28 `Chart.yaml`：**

```yaml
apiVersion: v2
name: springboothelm
description: A Helm chart for Kubernetes
type: application
version: 0.1.0
appVersion: "1.16.0"
```

> [!note] 字段规则
> **`apiVersion`、`name`、`version` 是必填**；`apiVersion` 没有严格规则。每个 chart 应有自己的版本号，并遵循 **Semantic Versioning 2.0**。

**Listing 12-29 `values.yaml`（节选）：**

```yaml
# Default values for springboothelm.
# This is a YAML-formatted file.
# Declare variables to be passed into your templates.
replicaCount: 1
image:
  repository: binildas/spring-boot-docker-k8s-helm
  pullPolicy: IfNotPresent
imagePullSecrets: []
nameOverride: ""
fullnameOverride: ""
...
```

> [!tip] 这个文件很冗长，但你只需要改两行
> - `repository: binildas/spring-boot-docker-k8s-helm`
> - `port: 8080`

**Listing 12-30 `templates/deployment.yaml`（节选）：**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "springboothelm.fullname" . }}
  labels:
    {{- include "springboothelm.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      {{- include "springboothelm.selectorLabels" . | nindent 6 }}
...
```

> [!tip] 这个文件也很冗长，你只需要改一行
> `containerPort: 8080`（因为 Spring Boot 应用跑在 8080）。
> 注意 `replicas: {{ .Values.replicaCount }}` 已经是模板化的——这就是 12.5.4 说的"参数化"。
> `service.yaml` **不需要任何改动**。

##### 12.6.3 Confirming Helm Chart Accuracy（p623）

**Listing 12-31 渲染模板（在项目根目录，不要进到 springboothelm 目录里）：**

```bash
(base) binildass-MacBook-Pro:ch12-05 binil$ helm template springboothelm
```

> [!note] `helm template` 的作用
> 返回 `service.yaml`、`deployment.yaml`、`test-connection.yaml` **填入真实值后的结果**，用来肉眼确认是否都对了。

**Listing 12-32 `helm lint`（可选但推荐）：**

```bash
(base) binildass-MacBook-Pro:ch12-05 binil$ helm lint springboothelm
==> Linting springboothelm
[INFO] Chart.yaml: icon is recommended
1 chart(s) linted, 0 chart(s) failed
```

**Listing 12-33 dry-run：**

```bash
(base) binildass-MacBook-Pro:ch12-05 binil$ helm install springboothelm --debug --dry-run springboothelm
...
```

> [!tip] 三级校验
> `helm template`（看渲染结果）→ `helm lint`（静态检查，这里只报了个"建议加 icon"的 INFO）→ `helm install --dry-run`（模拟安装）。配置有问题会**立刻**提示。

##### 12.6.4 Build and Run the Microservice（p625）

**Listing 12-34 构建并推镜像（`mvn clean compile jib:build`）：**

```
[INFO] Built and pushed image as binildas/spring-boot-docker-k8s-helm
[INFO] Executing tasks:
[INFO] [===========================   ] 91.7% complete
[INFO] > launching layer pushers
[INFO] BUILD SUCCESS
[INFO] Total time:  13.205 s
[INFO] Finished at: 2023-05-20T16:06:58+05:30
```

**Listing 12-35 安装 release：**

```bash
(base) binildass-MacBook-Pro:ch12-05 binil$ helm install myfirstspringboot springboothelm
NAME: myfirstspringboot
LAST DEPLOYED: Mon May 29 23:32:19 2023
NAMESPACE: default
STATUS: deployed
REVISION: 1
NOTES:
1. Get the application URL by running these commands:
     NOTE: It may take a few minutes for the LoadBalancer IP to be available.
           You can watch the status of by running 'kubectl get --namespace default svc -w myfirstspringboot-springboothelm'
  export SERVICE_IP=$(kubectl get svc --namespace default myfirstspringboot-springboothelm --template "{{ range (index .status.loadBalancer.ingress 0) }}{{.}}{{ end }}")
  echo http://$SERVICE_IP:8080
```

> [!note] 命令里的两个名字
> - **`myfirstspringboot`** = **release 名**（你不给的话 Helm 会自己生成一个）
> - **`springboothelm`** = **chart 名**（前面 `helm create` 创建的那个）

**Listing 12-36 查 release：**

```bash
(base) binildass-MacBook-Pro:ch12-05 binil$ helm list -a
NAME               NAMESPACE  REVISION  UPDATED                                STATUS    CHART                 APP VERSION
myfirstspringboot  default    1         2023-05-29 23:32:19.571111 +0530 IST   deployed  springboothelm-0.1.0  latest
```

**Listing 12-37 在 K8s 里验证：**

```bash
(base) binildass-MacBook-Pro:~ binil$ kubectl get all
NAME                                                    READY   STATUS    RESTARTS   AGE
pod/myfirstspringboot-springboothelm-5575ff4d84-pvgzv   1/1     Running   0          88s
NAME                                     TYPE          CLUSTER-IP    EXTERNAL-IP  PORT(S)         AGE
service/kubernetes                       ClusterIP     10.96.0.1     <none>       443/TCP         12d
service/myfirstspringboot-springboothelm LoadBalancer  10.103.65.93  <pending>    8080:31530/TCP  88s
NAME                                               READY   UP-TO-DATE  AVAILABLE  AGE
deployment.apps/myfirstspringboot-springboothelm   1/1     1           1          88s
NAME                                                     DESIRED  CURRENT  READY  AGE
replicaset.apps/myfirstspringboot-springboothelm-5575ff4d84  1        1        1      88s
```

> [!tip] 资源命名规律
> 所有资源名都是 **`<release名>-<chart名>`**（`myfirstspringboot-springboothelm`）。这正是"一个 chart 可以有多个 release"在集群里的体现——不同 release 不会撞名。

##### 12.6.5 Testing the Microservice（p628）

**Listing 12-38 取访问 URL：**

```bash
(base) binildass-MacBook-Pro:~ binil$ minikube service myfirstspringboot-springboothelm
|-----------|----------------------------------|-------------|---------------------------|
| NAMESPACE |              NAME                | TARGET PORT |            URL            |
|-----------|----------------------------------|-------------|---------------------------|
| default   | myfirstspringboot-springboothelm | http/8080   | http://192.168.64.6:31530 |
|-----------|----------------------------------|-------------|---------------------------|
  Opening service default/myfirstspringboot-springboothelm in default browser...
(base) binildass-MacBook-Pro:~ binil$ minikube service myfirstspringboot-springboothelm --url
http://192.168.64.6:31530
```

> [!note] `minikube service` 的两种用法
> 不带 `--url` 会**直接打开浏览器**并打印一张表格；带 `--url` 只打印地址，适合脚本里用。

##### 12.6.6 Helm Release Upgrades（p629）

**改动两步：**

1. `Chart.yaml` 的 `version`：`0.1.0` → **`0.1.1`**
2. `values.yaml` 的 `replicaCount`：`1` → **`2`**

**Listing 12-39 升级：**

```bash
(base) binildass-MacBook-Pro:ch12-05 binil$ helm upgrade myfirstspringboot .
Error: Chart.yaml file is missing
(base) binildass-MacBook-Pro:ch12-05 binil$ helm upgrade myfirstspringboot .
Error: Chart.yaml file is missing
(base) binildass-MacBook-Pro:ch12-05 binil$ helm upgrade myfirstspringboot springboothelm
Release "myfirstspringboot" has been upgraded. Happy Helming!
NAME: myfirstspringboot
LAST DEPLOYED: Mon May 29 23:39:52 2023
NAMESPACE: default
STATUS: deployed
REVISION: 2
```

> [!warning] `helm upgrade <release> .` 会失败
> 用 **`.`（当前目录）** 时，Helm 期望当前目录里直接有 `Chart.yaml`；而 chart 在 **`springboothelm/` 子目录**里，所以报 `Error: Chart.yaml file is missing`。正确写法是 **`helm upgrade myfirstspringboot springboothelm`**（给 chart 目录名）。原书把两次失败也打印出来了，是有意的踩坑演示。

**Listing 12-40 确认 REVISION 变成 2：**

```bash
(base) binildass-MacBook-Pro:ch12-05 binil$ helm list -a
NAME               NAMESPACE  REVISION  UPDATED                                STATUS    CHART                 APP VERSION
myfirstspringboot  default    2         2023-05-29 23:39:52.906387 +0530 IST   deployed  springboothelm-0.1.1  latest
```

**Listing 12-41 集群里确认副本数变 2：**

```bash
(base) binildass-MacBook-Pro:~ binil$ kubectl get all
NAME                                                    READY   STATUS    RESTARTS   AGE
pod/myfirstspringboot-springboothelm-5575ff4d84-pvgzv   1/1     Running   0          8m2s
pod/myfirstspringboot-springboothelm-5575ff4d84-zqhq4   1/1     Running   0          29s
...
deployment.apps/myfirstspringboot-springboothelm        2/2     2         2          8m2s
replicaset.apps/myfirstspringboot-springboothelm-5575ff4d84  2    2         2        8m2s
```

> [!tip] 这就是 Helm 想解决的问题
> 只改 `values.yaml` 里一个数字 → `helm upgrade` → 副本从 1 变 2。旧 pod（`pvgzv`，8m2s）保留、新 pod（`zqhq4`，29s）被创建。

##### 12.6.7 Helm Release Rollback（p632）

**Listing 12-42 回滚到 REVISION 1：**

```bash
(base) binildass-MacBook-Pro:ch12-05 binil$ helm rollback myfirstspringboot 1
Rollback was a success! Happy Helming!
```

**Listing 12-43 确认：**

```bash
(base) binildass-MacBook-Pro:ch12-05 binil$ helm list -a
NAME               NAMESPACE  REVISION  UPDATED                                STATUS    CHART                 APP VERSION
myfirstspringboot  default    3         2023-05-29 23:42:25.252089 +0530 IST   deployed  springboothelm-0.1.0  latest
```

> [!tip] 回滚后 REVISION **不是**回到 1，而是变成 3
> Helm 把回滚本身也记为一次新的 release 操作，所以 **REVISION 递增到 3**，但 CHART 版本回到 **`springboothelm-0.1.0`**。这是 Helm 的重要语义：**revision 单调递增，永不复用**。

**Listing 12-44 集群里确认副本回到 1**（只有 `pvgzv` 一个 pod，`1/1`）。

**Listings 12-45 ~ 12-47 删除 release 并验证：**

```bash
(base) binildass-MacBook-Pro:ch12-05 binil$ helm delete myfirstspringboot
release "myfirstspringboot" uninstalled

(base) binildass-MacBook-Pro:ch12-05 binil$ helm list -a
NAME  NAMESPACE  REVISION  UPDATED  STATUS  CHART  APP VERSION

(base) binildass-MacBook-Pro:~ binil$ kubectl get all
NAME                 TYPE       CLUSTER-IP  EXTERNAL-IP  PORT(S)  AGE
service/kubernetes   ClusterIP  10.96.0.1   <none>       443/TCP  12d
```

> [!note] 一条命令清干净
> `helm delete <release>` 会删掉该 release 创建的**全部** K8s 资源（pod / service / deployment / replicaset），`kubectl get all` 只剩 `kubernetes` 这个默认 service。

#### 12.7 Helm-Packaging Multi-Microservices（p634）

> [!question] 单服务例子还不够体现 Helm 的价值
> 原书明说：前面的例子**不够复杂**，体现不出 Helm 的真正好处。本节用 **多微服务**项目再来一遍。

##### 12.7.1 Designing Helm-Based Deployment Topology（p635）

> [!info] 建议复习原书图表：第 615 页 - 图 12-3
> **Deployment topology for microservices**：与第 11 章图 11-3 同构（Ingress + Product Web + Product Server + PostgreSQL + Adminer），但改用 Helm 部署。

##### 12.7.2 Code Organization（p635）

**Listing 12-48 先看 ch11-03 的老结构（两个业务服务就要这么多 YAML）：**

```
./ch11-03/
├── 01-ProductServer
├── 02-ProductWeb
├── Dockerfile
├── README.txt
├── adminer-deployment.yaml
├── adminer-svc.yaml
├── clean.sh
├── ingress-controller.yaml
├── makeandrun.sh
├── pom.xml
├── postgres-config.yml
├── postgres-deployment.yml
├── postgres-pvc.yml
├── postgres-svc.yml
├── product-server-deployment.yml
├── product-server-service.yml
├── product-web-deployment.yml
└── product-web-service.yml
```

> [!note] 两大痛点
> 1. **文件太多**：两个业务服务就要这么多 YAML。可以把 Product Server 的 deployment+service 合并成一个文件缓解，但**解决不了第二个问题**。
> 2. **重复（duplication）**：为了改几个值就要**整段复制粘贴**。理想做法是**为两个业务对象（Product Server / Product Web）定义同一个模板，然后往特定字段注入不同的值**——这正是 Helm 的强项。

**Listing 12-49 `ch12\ch12-06` 的新结构：**

```
./ch12-06/
├── 01-ProductServer
│   ├── Dockerfile
│   ├── pom.xml
│   └── src
│       └── ...
├── 02-ProductWeb
│   ├── Dockerfile
│   ├── pom.xml
│   └── src
│       └── ...
├── Dockerfile
├── README.txt
├── acme-postgres.yaml
├── acme-product-server.yaml
├── acme-product-web.yaml
├── adminer.yaml
├── app
│   ├── Chart.yaml
│   ├── charts
│   ├── templates
│   │   ├── deployment.yaml
│   │   └── service.yaml
│   └── values.yaml
├── clean.sh
├── ingress
│   ├── Chart.lock
│   ├── Chart.yaml
│   ├── charts
│   │   └── nginx-ingress-1.36.0.tgz
│   ├── templates
│   │   └── ingress.yaml
│   └── values.yaml
├── ingress.yaml
├── make.sh
├── pom.xml
├── postgres
│   ├── Chart.yaml
│   ├── charts
│   ├── templates
│   │   ├── config.yaml
│   │   ├── deployment.yaml
│   │   ├── pcv.yaml
│   │   └── service.yaml
│   └── values.yaml
└── run.sh
```

> [!tip] 顶层 YAML 变少了，换来了三个 chart 目录
> - **`app/`**：**通用 chart**（deployment.yaml + service.yaml），Product Web 和 Product Server **共用**，靠 `values.yaml` 注入差异 → 直接解决"重复"痛点。
> - **`postgres/`**：数据库 chart，含 config / deployment / pcv / service 四个模板。
> - **`ingress/`**：Ingress chart，还带 **`Chart.lock`** 和 **`charts/nginx-ingress-1.36.0.tgz`**（依赖的第三方 chart 被打包进来）。
> - 顶层 `acme-product-server.yaml` / `acme-product-web.yaml` / `acme-postgres.yaml`：Helmfile 风格的**release 声明**（见后续章节）。

> [!warning] `pcv.yaml` 疑似拼写错误
> `postgres/templates/pcv.yaml` 应该是 **pvc**（PersistentVolumeClaim）——在 Listing 12-50 的 `touch ./postgres/templates/pcv.yaml` 里也是 `pcv`。文件名拼错不影响功能（K8s 不看文件名），但与常规命名不符。

##### 12.7.3 Understanding the Source Code（p639）

前提：Minikube 已启用 Ingress、hosts 文件已按第 11 章第三个例子配置好。

**步骤：** 从只有 `README.txt` 的空目录开始，**一个一个创建 chart**；过程中会看到"被多个组件共用的 chart"有多有用。

**Listing 12-50 创建 PostgreSQL chart：**

```bash
(base) binildass-MacBook-Pro:ch12-06 binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/ch12/ch12-06
(base) binildass-MacBook-Pro:ch12-06 binil$ ls
README.txt
(base) binildass-MacBook-Pro:ch12-06 binil$ helm create postgres
Creating postgres
(base) binildass-MacBook-Pro:ch12-06 binil$ ls
README.txt      postgres
(base) binildass-MacBook-Pro:ch12-06 binil$ rm -r ./postgres/templates/*
(base) binildass-MacBook-Pro:ch12-06 binil$ touch ./postgres/templates/deployment.yaml
(base) binildass-MacBook-Pro:ch12-06 binil$ touch ./postgres/templates/pcv.yaml
(base) binildass-MacBook-Pro:ch12-06 binil$ touch ./postgres/templates/service.yaml
(base) binildass-MacBook-Pro:ch12-06 binil$ touch ./postgres/templates/config.yaml
```

> [!tip] 标准做法：先 `helm create` 生成骨架，再删掉不需要的模板
> `rm -r ./postgres/templates/*` 清空后，用 `touch` 建四个自己的文件：`deployment.yaml`、`pcv.yaml`、`service.yaml`、`config.yaml`。

**Listing 12-51 `postgres/templates/deployment.yaml`：**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Values.postgres.name }}
  labels:
    app: {{ .Values.postgres.name }}
    group: {{ .Values.postgres.group }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Values.postgres.name }}
...
```

**Listing 12-52 `postgres/values.yaml`：**

```yaml
replicaCount: 1
postgres:
  name: postgres
```

> [!tip] Go template 占位符的解析规则
> `{{ .Values.postgres.name }}` 会去 chart 根目录下的 **`values.yaml`** 里找 `postgres.name`，得到 `postgres`。
> 这样同一个 `deployment.yaml` 模板，换一份 `values.yaml` 就能描述完全不同的实例——**这就是 Helm 消除 YAML 重复的核心机制**。

> [!warning] Listing 编号与路径都有错
> 1. values.yaml 那一段被标成了 **"Listing 12-51"**（与 deployment.yaml 那段重号），实际第二个应是 **Listing 12-52**。
> 2. Listing 12-52 标题里的路径写成 **`ch12/ch12-06/postgre/values.yaml`**，少了一个 `s`（应为 `postgres`）。

**完整的 `postgres/values.yaml`（接 Listing 12-52 之后）：**

```yaml
replicaCount: 1
postgres:
  name: postgres
  group: db
  container:
    image: postgres:9.6-alpine
    port: 5432
  service:
    type: ClusterIP
    port: 5432
  volume:
    name: postgres-storage
    kind: PersistentVolumeClaim
    mountPath: /var/lib/postgresql/data
    pvc:
      name: postgres-persistent-volume-claim
      accessMode: ReadWriteOnce
      storage: 4Gi
  config:
    name: postgres-config
    data:
      - key: key
        value: value
```

> [!tip] values.yaml 就是 chart 的"参数面板"
> 镜像、端口、service 类型、PVC 名称/访问模式/容量、ConfigMap 名与数据——**全部**从模板里抽出来放到这里。改一份 values 就是另一个实例。

**Listing 12-53 `postgres/templates/service.yaml`：**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ .Values.postgres.name }}
  labels:
    group: {{ .Values.postgres.group }}
spec:
  type: {{ .Values.postgres.service.type }}
  selector:
    app: {{ .Values.postgres.name }}
  ports:
    - port: {{ .Values.postgres.service.port }}
      targetPort: {{ .Values.postgres.container.port }}
```

> [!note] 占位符路径与 values.yaml 的叶子一一对应
> `{{ .Values.postgres.service.port }}` → 取 `postgres.service.port` → `5432`。
> `pcv.yaml` 和 `config.yaml` 遵循同样的模式。

**最后一步：** 在 **postgres chart 目录之外**再建一个文件，放 acme 特有的 Postgres 值：

```bash
(base) binildass-MacBook-Pro:ch12-06 binil$ touch ./acme-postgres.yaml
```

**Listing 12-54 三个健全性检查命令：**

```bash
/Users/binil/binil/code/mac/mybooks/docker-04/ch12/ch12-06
(base) binildass-MacBook-Pro:ch12-06 binil$ helm template postgres
(base) binildass-MacBook-Pro:ch12-06 binil$ helm lint postgres
(base) binildass-MacBook-Pro:ch12-06 binil$ helm install postgres --debug --dry-run postgres
```

##### Common Chart for Microservices and Adminer（p624）

> [!tip] Helm 的第二个好处：公共 chart（template chart）
> 一个 chart 可以被**多个 release 复用**。本例把 `app` chart 同时用作 **Product Web、Product Server、Adminer** 三个 release 的模板。

**Listing 12-55 创建 `app` chart（步骤与 postgres 相同）：**

```bash
(base) binildass-MBP:ch12-06 binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/ch12/ch12-06
(base) binildass-MBP:ch12-06 binil$ ls
01-ProductServer README.txt            make.sh
02-ProductWeb           acme-postgres.yaml      postgres
(base) binildass-MBP:ch12-06 binil$ eval $(minikube docker-env)
(base) binildass-MBP:ch12-06 binil$ helm create app
Creating app
(base) binildass-MBP:ch12-06 binil$ rm -r ./app/templates/*
(base) binildass-MBP:ch12-06 binil$ touch ./app/templates/deployment.yaml
(base) binildass-MBP:ch12-06 binil$ touch ./app/templates/service.yaml
```

然后在项目根目录建三个值文件：

```bash
(base) binildass-MBP:ch12-06 binil$ touch ./adminer.yaml
(base) binildass-MBP:ch12-06 binil$ touch ./acme-product-server.yaml
(base) binildass-MBP:ch12-06 binil$ touch ./acme-product-web.yaml
```

> [!note] 三个值文件 × 一个模板 = 三个不同 release
> `app` chart 只有 `deployment.yaml` + `service.yaml` 两个模板；`adminer.yaml` / `acme-product-server.yaml` / `acme-product-web.yaml` 各注入不同的镜像、端口、环境变量。

> [!warning] 原书文字里的两处笔误
> - "To create templates for the **Postgre** Kubernetes objects" —— 这里讲的是 **app** chart，不是 PostgreSQL。
> - "Update the metadata in `./app/Charts.yaml`" —— 实际文件名是 **`Chart.yaml`**。

##### Helm Chart for Ingress（p625）

**Listing 12-56 创建 `ingress` chart 并拉依赖：**

```bash
(base) binildass-MBP:ch12-06 binil$ helm create ingress
Creating ingress
(base) binildass-MBP:ch12-06 binil$ rm -r ./ingress/templates/*
(base) binildass-MBP:ch12-06 binil$ helm dependency update ./ingress/
Saving 1 charts
Downloading nginx-ingress from repo https://charts.helm.sh/stable
Deleting outdated charts
(base) binildass-MBP:ch12-06 binil$ touch ./ingress/templates/ingress.yaml
(base) binildass-MBP:ch12-06 binil$ touch ./ingress.yaml
```

**Listing 12-57 `ingress/Chart.yaml`（比其他 chart 多了 `dependencies`）：**

```yaml
apiVersion: v2
name: ingress
description: A Helm chart for Kubernetes
type: application
version: 1.1.0
appVersion: 1.17.0
keywords:
  - ingress
  - nginx
  - api-gateway
home: https://github.com/no-account/k8s-helm-helmfile/tree/master/helm
maintainers:
  - name: Binildas
    url: https://github.com/no-account
dependencies:
  - name: nginx-ingress
    version: 1.36.0
    repository: https://charts.helm.sh/stable
```

> [!tip] `dependencies` 只声明、不下载
> `dependencies` 段用来**创建 Ingress controller 的默认 backend service**，启用其特性。
> 但它**只声明依赖，安装时不会自动下载**——必须显式执行 **`helm dependency update ./ingress/`**，之后 `./ingress/charts/` 里才会出现 **`nginx-ingress-1.36.0.tgz`**。

##### 12.7.4 Build and Run the Microservice（p647）

**Listing 12-58 `ch12/ch12-06/run.sh`：**

```bash
mvn -Dmaven.test.skip=true clean package
eval $(minikube docker-env)
docker build  --build-arg JAR_FILE=02-ProductWeb/target/*.jar -t ecom/product-web .
docker build  --build-arg JAR_FILE=01-ProductServer/target/*.jar -t ecom/product-server .
helm install -f acme-postgres.yaml postgres ./postgres
helm install -f adminer.yaml adminer ./app
helm install -f acme-product-server.yaml product-server ./app
helm install -f acme-product-web.yaml product-web ./app
helm install -f ingress.yaml ingress ./ingress
minikube service product-web --url
sleep 3
helm list
kubectl get deployments
```

> [!tip] 这一组命令就是"一个模板多次复用"的落地
> | release 名 | 用的 chart | 注入的 values |
> |---|---|---|
> | `postgres` | `./postgres` | `acme-postgres.yaml` |
> | `adminer` | `./app` | `adminer.yaml` |
> | `product-server` | `./app` | `acme-product-server.yaml` |
> | `product-web` | `./app` | `acme-product-web.yaml` |
> | `ingress` | `./ingress` | `ingress.yaml` |
>
> **`helm install -f <values文件> <release名> <chart目录>`** —— 这个 `-f` 是关键。

**Listing 12-59 执行输出（5 个 release 全部 deployed，REVISION 1）：**

```
Successfully tagged ecom/product-web:latest
Successfully tagged ecom/product-server:latest
NAME: postgres
LAST DEPLOYED: Mon May 22 23:32:05 2023
NAMESPACE: default
STATUS: deployed
REVISION: 1
TEST SUITE: None
NAME: adminer
LAST DEPLOYED: Mon May 22 23:32:06 2023
...
NAME: product-server
LAST DEPLOYED: Mon May 22 23:32:06 2023
...
NAME: product-web
LAST DEPLOYED: Mon May 22 23:32:06 2023
...
NAME: ingress
LAST DEPLOYED: Mon May 22 23:32:06 2023
...
http://192.168.64.6:32216
```

##### 12.7.5 Testing the Microservice（p649）

- Product Web：`http://products.acme.test/product.html`
- Adminer：`http://adminer.acme.test`

看日志的方法见第 11 章 Listings 11-10 ~ 11-15。

**Listing 12-60 `clean.sh`：**

```bash
eval $(minikube docker-env)
helm delete adminer
helm delete product-web
helm delete product-server
helm delete postgres
helm delete ingress-backend
helm delete ingress-controller
mvn -Dmaven.test.skip=true clean
docker rmi -f ecom/product-web
docker rmi -f ecom/product-server
```

> [!warning] clean.sh 里的 release 名与 run.sh 对不上
> `run.sh` 装的 Ingress release 名是 **`ingress`**，但 `clean.sh` 删的是 **`ingress-backend`** 和 **`ingress-controller`**。后者是下一节 Helmfile 例子的命名（那里把 backend 和 controller 拆成了两个 release）。**删掉 `ingress` 的那条命令缺失了**——照原书跑会残留 Ingress release。

#### 12.8 Helmfile Packaging Multi-Microservices（p651）

> [!question] Helm 还差什么？
> 上一例虽然定义了通用 chart 并靠注入值复用，但**安装/更新一个 chart 仍要为某个具体部署跑一条命令式命令**。换句话说：**Helm 没有"一条命令安装/更新/回滚整个集群所有应用"的能力**。
> **Helmfile** 补上这一点：它让你**在单个 YAML 文件里声明整个 Kubernetes 集群的定义**，打包多个 Helm release，并按 **develop / test / production** 环境类型来决定发布什么。

##### 12.8.1 Code Organization（p652）

**Listing 12-62（`ch12\ch12-07`）：**

```
./ch12-07/
├── 01-ProductServer
│   ├── Dockerfile
│   ├── pom.xml
│   └── src
│       └── ...
├── 02-ProductWeb
│   ├── Dockerfile
│   ├── pom.xml
│   └── src
│       └── ...
├── Dockerfile
├── README.txt
├── charts
│   ├── app
│   │   ├── Chart.yaml
│   │   ├── charts
│   │   ├── templates
│   │   │   ├── deployment.yaml
│   │   │   └── service.yaml
│   │   └── values.yaml
│   ├── ingress
│   │   ├── Chart.yaml
│   │   ├── charts
│   │   │   └── nginx-ingress-1.36.0.tgz
│   │   ├── templates
│   │   │   └── ingress.yaml
│   │   └── values.yaml
│   └── postgres
│       ├── Chart.yaml
│       ├── charts
│       ├── templates
│       │   ├── config.yaml
│       │   ├── deployment.yaml
│       │   ├── pcv.yaml
│       │   └── service.yaml
│       └── values.yaml
├── clean.sh
├── helmfile.yaml
├── make.sh
├── pom.xml
├── run.sh
└── values
    ├── acme-postgres.yaml
    ├── acme-product-server.yaml
    ├── acme-product-web.yaml
    ├── adminer.yaml
    └── ingress.yaml
```

> [!note] 相比 ch12-06 的变化
> 三个 chart 从顶层移进 **`charts/`**；五个值文件移进 **`values/`**；根目录新增 **`helmfile.yaml`**。

##### 12.8.2 Understanding the Source Code（p654）

**Listing 12-63 重组步骤：**

```bash
(base) binildass-MacBook-Pro:ch12 binil$ mkdir ch12-07
(base) binildass-MacBook-Pro:ch12 binil$ cp -r BookCode/ch12/ch12-06/* /Users/binil/binil/code/mac/mybooks/docker-04/ch12/ch12-07/
(base) binildass-MacBook-Pro:ch12-07 binil$ mkdir charts
(base) binildass-MacBook-Pro:ch12-07 binil$ mv ./app ./charts/
(base) binildass-MacBook-Pro:ch12-07 binil$ mv ./ingress ./charts/
(base) binildass-MacBook-Pro:ch12-07 binil$ mv ./postgres ./charts/
(base) binildass-MacBook-Pro:ch12-07 binil$ mkdir values
(base) binildass-MacBook-Pro:ch12-07 binil$ mv ./acme*.yaml ./values/
(base) binildass-MacBook-Pro:ch12-07 binil$ mv ./adminer.yaml ./values/
(base) binildass-MacBook-Pro:ch12-07 binil$ mv ./ingress.yaml ./values/
(base) binildass-MacBook-Pro:ch12-07 binil$ touch helmfile.yaml
```

| 元素 | 说明 |
|---|---|
| `helmfile.yaml` | Helmfile 的配置文件，此刻**还是空的** |
| `./charts` | 三个 Helm chart，是各 release 的模板：`app`（给 adminer / product-web / product-server 用）、`postgres`、`ingress` |
| `./values` | 存放**每个待发布应用特有值**的文件夹 |

> [!tip] 关键改动：把 Ingress backend 从 chart 依赖里拿出来
> 上一例在 `ch12-06/ingress/Chart.yaml` 里用 `dependencies` 拉 `nginx-ingress 1.36.0` 并显式安装；本例**把这段从 `ch12-07/charts/ingress/Chart.yaml` 里删掉**，改在 `helmfile.yaml` 里把 nginx-ingress chart 声明成**独立的 Helm release**。
> 可以删掉 `./charts/ingress/Chart.lock`（在这里是无用的中间命令，原书把 `mv ./charts/ ./app` 也列错了方向）。

**Listing 12-64 `helmfile.yaml`：**

```yaml
repositories:
  - name: stable
    url: https://charts.helm.sh/stable
releases:
  - name: postgres
    chart: ./charts/postgres
    values:
      - ./values/acme-postgres.yaml
  - name: adminer
    chart: ./charts/app
    values:
      - ./values/adminer.yaml
  - name: product-server
    chart: ./charts/app
    values:
      - ./values/acme-product-server.yaml
  - name: product-web
    chart: ./charts/app
    values:
      - ./values/acme-product-web.yaml
  - name: ingress-backend
    chart: stable/nginx-ingress
    version: 1.36.0
  - name: ingress-controller
    chart: ./charts/ingress
    values:
      - ./values/ingress.yaml
```

> [!tip] Helmfile 的核心思想
> - **`repositories`**：声明从哪些 Helm 仓库下载 chart。
> - **`releases`**：把**所有 release 列在一处**，每个指定 `chart`（本地目录或远端仓库 chart）+ `values`（值文件）。
> - 结果：**Ingress controller 与 Ingress backend 被拆开了**——`charts/ingress` 只定义 controller，backend 变成 `helmfile.yaml` 里的一条 release（`stable/nginx-ingress` 1.36.0）。

##### 12.8.3 Build and Run the Microservice（p657）

```bash
helmfile repos        # 只需做一次，把仓库加到你的 Helm 实例里
helmfile sync         # 一条命令安装所有 chart
```

**Listing 12-65 `ch12/ch12-07/run.sh`：**

```bash
mvn -Dmaven.test.skip=true clean package
eval $(minikube docker-env)
docker build  --build-arg JAR_FILE=02-ProductWeb/target/*.jar -t ecom/product-web .
docker build  --build-arg JAR_FILE=01-ProductServer/target/*.jar -t ecom/product-server .
helmfile repos
helmfile sync
minikube service product-web --url
sleep 3
helm list
kubectl get deployments
```

**Listing 12-66 执行输出要点：**

```
[INFO] Ecom-Product-Server-Microservice  SUCCESS [  3.604 s]
[INFO] Ecom-Product-Web-Microservice ... SUCCESS [  0.655 s]
[INFO] Ecom ............................ SUCCESS [  0.037 s]
[INFO] BUILD SUCCESS
[INFO] Total time:  4.502 s
[INFO] Finished at: 2023-05-23T11:35:18+05:30
...
Successfully tagged ecom/product-web:latest
Successfully tagged ecom/product-server:latest
Adding repo stable https://charts.helm.sh/stable
"stable" has been added to your repositories
Adding repo stable https://charts.helm.sh/stable
"stable" has been added to your repositories
Building dependency release=postgres, chart=charts/postgres
Building dependency release=adminer, chart=charts/app
Building dependency release=product-web, chart=charts/app
Building dependency release=ingress-controller, chart=charts/ingress
Building dependency release=product-server, chart=charts/app
Upgrading release=product-server, chart=charts/app
Upgrading release=product-web, chart=charts/app
Upgrading release=ingress-controller, chart=charts/ingress
Upgrading release=adminer, chart=charts/app
Upgrading release=ingress-backend, chart=stable/nginx-ingress
Upgrading release=postgres, chart=charts/postgres
Release "product-web" does not exist. Installing it now.
NAME: product-web
LAST DEPLOYED: Tue May 23 11:35:27 2023
NAMESPACE: default
STATUS: deployed
REVISION: 1
TEST SUITE: None
```

> [!note] `helmfile sync` 的行为
> 先 `Building dependency`（建依赖），再 `Upgrading release`；**release 不存在时会自动改成 Installing**（`Release "product-web" does not exist. Installing it now.`）。所以 sync 是**幂等**的——这就是"一条命令管整个集群"的实现方式。
> 另外 `Adding repo stable ...` 出现了两次（`helmfile repos` 被调用了两次：脚本里一行 + `helmfile sync` 内部）。

**Listing 12-67 `helm list` 结果：**

| NAME | CHART | VERSION | DURATION |
|---|---|---|---|
| `product-web` | `./charts/app` | 0.1.0 | 1s |
| `adminer` | `./charts/app` | 0.1.0 | 1s |
| `product-server` | `./charts/app` | 0.1.0 | 1s |
| `postgres` | `./charts/postgres` | 0.1.0 | 1s |
| `ingress-controller` | `./charts/ingress` | 1.1.0 | 1s |
| `ingress-backend` | `stable/nginx-ingress` | 1.36.0 | 2s |

##### 12.8.4 Testing the Microservice（p660）

- Product Web：`http://products.acme.test/product.html`
- Adminer：`http://adminer.acme.test`

清理用 `clean.sh`（与 Listing 12-60 类似）。

> [!warning] Listing 12-68 的提示符笔误
> `pwd` 显示 `ch12-07`，但提示符写的是 `ch12-02`。

#### 12.9 Summary（p661）

- **Helm** 通过 **Helm chart** 这种打包格式，简化了 Kubernetes 应用的**分发自动化**。
- **Helmfile** 让你**在单个 YAML 里声明整个 K8s 集群的定义**，并把多个 Helm release 捆在一起。
- 在微服务环境里要安装/管理/更新**成百上千份配置**，这两个工具非常顺手。
- 下一步：容器与微服务语境下的 **CI（持续集成）与 CD（持续部署）**。

---

### Chapter 13 CI/CD for Microservice Containers（p663）

> [!abstract] 本章主线
> 微服务和部署环境一多，YAML 就多 → 第 12 章用 Helm 收敛。但还有第二个问题：**想要真正的并行开发来加快发布速度，团队数可能和微服务数一样多**。一个 app 是多个微服务的聚合，代码变更必须**经常构建、测试、合并到共享仓库**。
> - **单仓库（single repo）**：分支多了，构建周期里会**合并冲突**。
> - **多仓库（每个微服务一个 repo）**：集成阶段会冲突。
> 无论哪种仓库策略，都需要流程来最小化冲突、实现持续无摩擦的发布——**CI 与 CD** 就是为此。

本章覆盖：① CI/CD 简介 ② 一个简单 CI/CD 流水线的示例。

#### 13.1 CI and CD（p664）

现代软件发布自动化以及若干标准 [[DevOps]] 实践（自动化构建与测试、CI、CD）的动机，**起源于软件工程里的 Agile 世界**。

##### 13.1.1 DevOps（p664）

> [!info] 建议复习原书图表：第 645 页 - 图 13-1
> **CI and CD**：CI 与 CD 的关系图。

CI/CD = **Continuous Integration + Continuous Delivery（或 Continuous Deployment）**。本章逐个考察。

##### 13.1.2 Continuous Integration (CI)（p665）

持续集成定义了开发者如何**借助自动化、一天多次**通过共享仓库来集成代码：**新的代码变更被定期地构建、测试并合并到共享仓库**。

##### 13.1.3 Continuous Delivery (CD)（p666）

持续交付是关于**自动把软件发布到测试或生产环境**。通常意味着：开发者的变更被**自动做 bug 测试并上传到仓库**（如 GitHub 或容器 registry 如 **Docker Hub**），之后**由运维团队**部署到生产环境。

##### 13.1.4 Continuous Deployment (CD)（p666）

原书在这里只给了图和一句过渡（"下面在 Skaffold 这个工具的语境下考察这些方面"），**没有给出持续部署的独立定义文字**。

> [!warning] 原书对 Continuous Deployment 的定义缺失
> 目录里列了 "Continuous Deployment (CD)" 这一节，但正文只有一张图 13-1 的引用和一句引子，**没有实际解释 Continuous Delivery 与 Continuous Deployment 的区别**（通常区别是：Delivery 需要人工批准才上生产，Deployment 全自动上生产）。这里按"缺失"如实标注，不臆造。

#### 13.2 Google Skaffold（p666）

**Skaffold** 是一个开源命令行工具，通过编排 **Continuous Development、CI、CD** 来提升开发者生产力。它处理**构建、推送、部署**的工作流，还能轻松配置本地开发工作区。因为**搭建非常简单**，本章用它来演示微服务的若干 CI/CD 方面。

##### 13.2.1 Skaffold Workflow（p667）

执行 `skaffold dev` 时的典型工作流（9 步）：

1. **Collects and watches** your source code for changes —— 收集并监听源码变化
2. **Syncs files** directly to pods（如果用户标记了可同步的文件）
3. **Builds artifacts** from the source
4. **Tests** the built artifacts（用 container-structure-tests 或自定义脚本）
5. **Tags** the artifacts
6. **Pushes** the artifacts
7. **Deploys** the artifacts
8. **Monitors** the deployed artifacts
9. **Cleans up** the deployed artifacts on exit（Ctrl+C）

> [!tip] Skaffold 的灵活性：本地 vs 生产
> - **本地开发**：用本地 Docker daemon 构建制品，用 `kubectl` 部署到 **Minikube**（本例的做法）。
> - **生产**：切到 production profile，用不同 profile 构建，然后**用 Helm 部署**。

#### 13.3 CI and CD Example for Microservices（p668）

用 Skaffold 给上一章的例子加上 CI/CD。假设已装好 Skaffold（Mac 上 `brew skaffold`）。

##### 13.3.1 Code Organization（p668）

**Listing 13-1（`ch13\ch13-01`）：**

```
./ch13-01/
├── README.txt
├── build.sh
├── clean.sh
├── k8s
│   ├── deployment.yml
│   └── service.yml
├── make.sh
├── pom.xml
├── run.sh
├── skaffold.yaml
└── src
    └── main
        ├── java
        │   └── com
        │       └── acme
        │           └── ecom
        │               └── product
        │                   └── Application.java
        └── resources
            ├── application.yml
            └── log4j2-spring.xml
9 directories, 12 files
```

> [!note] 为什么没有 Dockerfile
> 因为用的是 Google **jib-maven-plugin** 自动创建 Docker 镜像——**本地机器不需要运行 Docker daemon，Spring Boot 应用也不需要 Dockerfile**。

##### 13.3.2 Understanding the Source Code（p669）

**Listing 13-2 `pom.xml`（jib 3.3.2）：**

```xml
<project>
    ...
    <build>
        <plugins>
            <plugin>
                <groupId>com.google.cloud.tools</groupId>
                <artifactId>jib-maven-plugin</artifactId>
                <version>3.3.2</version>
                <configuration>
                    <to>
                        <image>
                            binildas/${project.artifactId}
                        </image>
                    </to>
                    <container>
                        <creationTime>
                            USE_CURRENT_TIMESTAMP
                        </creationTime>
                        <ports>
                            <port>8080</port>
                        </ports>
                    </container>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

> [!note] 与第 12 章 ch12-03 的配置几乎一样
> 差别只在原书说"主要就是在配容器端口"（`<port>8080</port>`）。

**Listing 13-3 `Application.java`（新增 `appVersion` 字段）：**

```java
@SpringBootApplication
@RestController
public class Application {
    private static final Logger LOGGER =
        LoggerFactory.getLogger(Application.class);
    private static volatile long times = 0L;
    private static String appVersion = "1";
    @RequestMapping("/")
    public String home() {
        LOGGER.info("Start");
        ++times;
        LOGGER.debug("Inside hello.Application.home() :
            Counted {} times by App Version: {}", times,
                appVersion);
        LOGGER.info("Returning...");
        return "Hello Docker World : Counted " + times +
            " times by App Version: " + appVersion;
    }
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
        LOGGER.info("Started...");
    }
}
```

> [!tip] `appVersion` 是专门为了演示 CI/CD 加的
> 改这个字段的值（"1" → "2"）就能触发 Skaffold 重建，并在返回值里**肉眼看到新版本生效**。

**Listing 13-4 `skaffold.yaml`：**

```yaml
apiVersion: skaffold/v1beta4
kind: Config
build:
  local:
    push: false
  artifacts:
    - image: binildas/spring-boot-docker-k8s-helm
      # jibGradle: {}
      jibMaven: {}
deploy:
  kubectl:
    manifests:
      - k8s/*.yml
```

| 字段 | 含义 |
|---|---|
| `build.local.push: false` | 强制 Skaffold 使用 **jibDockerBuild**（不推远端） |
| `build.artifacts` | 你要构建的镜像列表 |
| `build.artifacts.jibMaven` | 让 Skaffold 在构建镜像阶段用 **jib**，且类型是 **maven**（因为构建工具是 Maven）。Gradle 的话用 `jibGradle: {}`（示例里被注释掉了） |
| `deploy.kubectl.manifests` | K8s manifest 所在目录。**如果省略这个属性，默认目录名就是 `k8s`** |

##### 13.3.3 Build and Run the Microservice（p673）

**Listing 13-5 构建并推送（`mvn clean compile jib:build`）：**

```
[INFO] Built and pushed image as binildas/spring-boot-docker-k8s-helm
[INFO] Executing tasks:
[INFO] [============================  ] 91.7% complete
[INFO] > launching layer pushers
[INFO] BUILD SUCCESS
[INFO] Total time:  33.855 s
[INFO] Finished at: 2023-05-23T15:43:14+05:30
```

**Listing 13-6 用 Skaffold 跑（dev 模式）：**

```bash
(base) binildass-MacBook-Pro:ch13-01 binil$ eval $(minikube docker-env)
(base) binildass-MacBook-Pro:ch13-01 binil$ skaffold dev --trigger notify -v debug
DEBU[0000] skaffold API not starting as it's not requested  subtask=-1 task=DevLoop
...
[INFO] Built image to Docker daemon as binildas/spring-boot-docker-k8s-helm
[INFO] BUILD SUCCESS
...
Press Ctrl+C to exit
DEBU[0017] Change detected<nil>      subtask=-1 task=DevLoop
Watching for changes...
...
[springboothelm]  :: Spring Boot ::                (v3.2.0)
[springboothelm] 2023-06-01 12:55:42 INFO  StartupInfoLogger.logStarted:57 - Started Application ...
[springboothelm] 2023-06-01 12:55:42 INFO  Application.main:51 - Started...
```

> [!tip] `skaffold dev` 的三个关键行为
> 1. 先构建应用、创建镜像、部署到本地集群。
> 2. 然后**持续监听源码**；一有变化就**重复整条流程**，给你一份全新部署用于测试和调试。
> 3. 日志前缀 `[springboothelm]` 是 Skaffold 给 pod 日志打的标记。
> 参数：`--trigger notify` 用文件系统通知触发重建，`-v debug` 打开调试日志。

##### 13.3.4 Testing the Microservices（p675）

**Listing 13-7 取服务 URL / Listing 13-8 测试：**

```bash
(base) binildass-MacBook-Pro:~ binil$ minikube service springboothelm --url
http://192.168.64.6:31831

(base) binildass-MacBook-Pro:~ binil$ curl http://192.168.64.6:31831
Hello Docker World : Counted 1 times by App Version: 1
```

**Listing 13-9 终端日志：**

```
[springboothelm] 2023-06-01 12:59:50 INFO  Application.home:41 - Start
[springboothelm] 2023-06-01 12:59:50 DEBUG Application.home:43 - Inside hello.Application.home() : Counted 1 times by App Version: 1
[springboothelm] 2023-06-01 12:59:50 INFO  Application.home:44 - Returning...
```

**改代码触发自动重新部署（Listings 13-10 ~ 13-12）：**

```java
private static String appVersion = "2";
```

```
[springboothelm]  :: Spring Boot ::                (v3.0.6)
[springboothelm] 2023-06-01 13:01:23 INFO  Application.main:51 - Started...
```

```bash
(base) binildass-MacBook-Pro:~ binil$ curl http://192.168.64.6:31831
Hello Docker World : Counted 1 times by App Version: 2
```

> [!tip] 这个实验证明了什么
> 1. **任何微小改动都会被捕获**，Skaffold 自动触发**新的 Docker 镜像构建 → 新建 pod → 重新部署**。
> 2. 返回值从 `App Version: 1` 变成 `App Version: 2`。
> 3. **计数器 `times` 被重置回 1** —— 因为新容器重新加载了类字节码，`static volatile long times` 从 0 重新开始。这是"状态随容器生命周期重置"的又一个直观例证。

> [!warning] 重新部署后的 banner 版本变成了 v3.0.6
> 首次启动（Listing 13-9）banner 是 **v3.2.0**，改代码重新部署后（Listings 13-10 / 13-12）变成 **v3.0.6**。同一章同样代码，两次构建产出的 Spring Boot 版本不同——原书未解释，按"版本漂移"记录。

**Listing 13-13 用 Ctrl+C 终止（Skaffold 自动清理）：**

```
^CCleaning up...
...
DEBU[0972] Running command: [kubectl --context minikube delete --ignore-not-found=true -f -]
 - deployment.apps "springboothelm" deleted
 - service "springboothelm" deleted
INFO[0972] Cleanup complete in 273.772602ms
```

> [!note] 退出即清理
> 这对应 13.2.1 工作流的第 9 步：Ctrl+C 后 Skaffold 执行 `kubectl delete --ignore-not-found=true`，把 deployment 和 service 一起删掉，`Cleanup complete in 273.772602ms`。

#### 13.4 Summary（p679）

- **更快的发布周期**是微服务架构的主要承诺之一；但**没有好的 CI/CD 流程，就得不到微服务承诺的敏捷性**。
- 当"多团队各自在自己的微服务仓库里工作"成为常态时，强大的 CI/CD 流程就更重要。
- 本章的例子和流水线虽然简单，但足以引入概念。

> [!quote] Bezos 的"两个披萨团队"规则
> "We try to create teams that are no larger than can be fed by two pizzas. We call that the two-pizza team rule."
> —— Bezos

- 下一步：进入**公有云**（第 14 章）。

---

### Chapter 14 Microservices in AWS Elastic Compute Cloud（p681）

> [!abstract] 本章主线
> 制造业里 **dead stock**（滞销库存）指卖不动、已停产但仍占着货架的产品；**obsolete stock**（陈旧库存）指已停售、通常无法再使用或出售的产品。**IT 行业同样无法幸免**——计算、网络、存储设备会过时，过去的投资失去保护。**云计算的目标之一就是缓解这种过时性**。
> 本章引入公有云的概念，并讲解如何在公有云上部署微服务。

本章覆盖：

1. Introduction to cloud computing
2. Introduction to Amazon Web Services (**AWS**)
3. Introduction to **Terraform**
4. Provisioning an **EC2** in AWS Cloud
5. Deploying a microservice example in AWS Cloud

#### 14.1 Cloud Computing（p682）

云计算是**按需可用的计算机系统资源**，以**网络可访问的服务**形式提供——尤其是**计算能力、存储、网络资源**——**无需用户企业直接主动管理**。云通常把这些功能**分布在多个地理位置**，每个位置是一个数据中心。云计算依赖**资源共享**来实现一致性，并通常采用 **按使用付费（pay-per-usage）** 模型，可以帮助用户企业**降低资本支出**。

##### 14.1.1 Public Clouds（p682）

大约在 **2000 年**，Amazon 成立了子公司 **Amazon Web Services (AWS)**，不久后推出了 **Simple Storage Service (S3)** 和 **Elastic Compute Cloud (EC2)**。有了它，企业**不再需要购买、拥有和维护物理数据中心与服务器**，而是可以**按需**从 AWS 获取计算能力、存储、数据库等技术服务。

> [!info] 建议复习原书图表：第 663 页 - 图 14-1
> **Major cloud service providers**：主要云服务提供商一览。

**云计算的三个优势：**

| 优势 | 说明 |
|---|---|
| **Agility（敏捷性）** | 硬件/软件采购的长周期 + 之后的配置与测试延迟，被云计算大幅缩短——企业甚至单个开发者**在需要的那一刻**就能拉起资源 |
| **Elasticity（弹性）** | 不必为一年中只有几小时/几天的季节性峰值而**过度配置**；可以随伸缩需求**随时增加或减少**资源——就像货架上**零"死库存"** |
| **Cost savings（成本节省）** | IT 基础设施和中间件的**前期投入更少，Capex 大幅降低**；云厂商以**巨大体量**运营取得**规模经济**，其中一部分可以传导给云用户 |

#### 14.1.2 Cloud Deployment Models（p681）

按「谁拥有云计算服务」以及「服务以什么方式提供给客户」划分，云部署模型分为三类或更多。

> [!info] 建议复习原书图表：第 664 页 - 图 14-2 **Public vs. private vs. hybrid vs. multi-cloud**
> 四模型对比图：公有云由第三方拥有并对 Internet 开放订阅；私有云为单一组织独占；混合云是私有 + 公有/社区的组合，跨云扩展即 cloud bursting；多朵云在单一异构架构内同时用多家提供商。

| 模型 | 原书定义要点 | 适用动机 |
| --- | --- | --- |
| **Public Cloud** | 服务通过 Internet 提供，任何消费者都可以订阅 | 免自建、按需付费 |
| **Private Cloud** | 仅为**单一组织**运营的基础设施；可由组织自有 IT 或第三方管理；可托管在内部或外部 | 合规、独占、可控 |
| **Hybrid Cloud** | 由**不同服务提供商**提供的私有、公有、社区云服务的某种组合 | 用公有云资源补私有云扛不住的**临时大容量需求**，即 **cloud bursting** |
| **Multi-Cloud** | 在**单一但异构**的架构中同时利用多家提供商的计算服务 | 降低单一厂商依赖、用选择换灵活性、抵御灾难 |

> [!warning] 原书明示的代价（不要只看收益）
> 1. **数据一致性（data consistency）与同步（synchronization）** 是混合云/多朵云必须额外处理的两个维度。
> 2. 相比纯私有或纯公有模式，管理混合/多朵云的**复杂度更高**。
> 3. 原书直言：即便是单一提供商，把这些方面做到"无错（errorless）"也非平凡任务；这个话题足以单独写一本书。

#### 14.1.3 Distributed Computing（p682）

> [!info] 建议复习原书图表：第 666 页 - 图 14-3 **Cloud service models**（改编自 *Practical Microservices Architectural Patterns*，ISBN-13: 978-1484245002）
> 责任边界对比图：传统服务模型里用户/企业自管整栈（硬件、数据中心设施、软件、数据）；云服务模型里责任按 IaaS → PaaS → SaaS 逐层下沉给 CSP。

| 模型 | 用户（企业）仍要负责 | 已交给 CSP |
| --- | --- | --- |
| 传统服务模型 | **整栈**：硬件 + 数据中心设施 + 软件 + 数据 | 无 |
| **IaaS** | 只申请计算能力、存储、网络及其关联资源，**按实际用量付费** | 物理机、机房、虚拟化层 |
| **PaaS** | 用受支持的编程语言与相关工具开发应用；自行开发、安装、管理、运维**软件应用本身及其数据** | CPU / 网络 / 存储被平台抽象掉；多数情况下**应用运行时与中间件**也由 CSP 提供 |

> [!note] PaaS 的入口形态
> 应用开发平台托管在云上，主要通过**浏览器界面**访问。

> [!warning] 语料缺口：SaaS 条目缺失（不臆造）
> 本段只列出了 IaaS 与 PaaS 两个条目，**SaaS 的定义条目在语料中缺失**。语料仅在页脚注释中出现 SaaS：作者所在的 **IBS Software** 向航空客运、货运与酒店业提供 SaaS 服务，并代表公司从 **USPTO** 就内部多租户框架取得专利。因此此处不给 SaaS 下定义。
> 同页另一条页脚明确：**本书示例同时覆盖了 IaaS 与 PaaS**。
> 补充证据：书末索引确实列有 "**Software as a Service (SaaS), 667**"（印刷页码 667 = 本文 `#### 14.2 Amazon Web Services (AWS)（p684）` 所在页），而那一页**正文中只有上述脚注提到 SaaS** —— 说明索引指向的就是这条脚注，正文确实没有 SaaS 的定义条目。

#### 14.2 Amazon Web Services (AWS)（p684）

> [!info] 建议复习原书图表：第 668 页 - 图 14-4 **AWS data center locations**（来源 https://aws.amazon.com/about-aws/global-infrastructure/）
> AWS 全球数据中心/区域（Region）分布图 —— 它解释了为什么后续所有 Terraform 示例都必须显式指定 `region`（如 `ap-southeast-1` 新加坡）。

访问 AWS 的两条通路：
- 机器通过 **HTTP 协议**调用服务
- 用户通过 **AWS 命令终端（CLI）** 或 **Web UI** 访问

后续示例用到的几项服务逐个说明如下。

##### 14.2.1 VPC（p685）

**Virtual Private Cloud**：专属于你的 AWS 账号的虚拟网络，与 AWS Cloud 中其他虚拟网络**逻辑隔离**。你可以为 VPC 指定 IP 地址范围、添加子网、添加网关、关联安全组。

##### 14.2.2 Subnet（p685）

子网是 VPC 中的一段 IP 地址范围；你可以在**指定子网**中创建 EC2 实例等 AWS 资源，创建时按 VPC 配置指定其 IP。

按地址族分类：

| 子网类型 | CIDR 情况 |
| --- | --- |
| IPv4 subnet | 有 IPv4 CIDR block，**没有** IPv6 CIDR block |
| IPv6 subnet | 有 IPv6 CIDR block，**没有** IPv4 CIDR block |
| Dual stack subnet | 两种 CIDR block 都有 |

按可达性分类：

| 类型 | 是否有到 Internet Gateway 的直连路由 | 能否直接访问公网 |
| --- | --- | --- |
| **Public subnet** | 有 | 可以 |
| **Private subnet** | 没有 | 不可以，必须经 **NAT 设备** |

##### 14.2.3 Public Proxy Subnet（p686）

若子网中的 EC2 实例需要**被 Internet 反向访问到**，建一个代理子网，三步：

1. 创建一个子网，占用 VPC 已分配 IP 范围的某个子区间
2. 创建一个路由表并把它挂到该子网
3. 往路由表加 `0.0.0.0/0` 路由，指向 Internet Gateway

##### 14.2.4 NAT Gateway（p686）

NAT（Network Address Translation）网关：让私有子网中的实例能主动连接 VPC 外部的服务，但**外部服务无法主动发起连接**到这些实例（单向出站）。

##### 14.2.5 EC2（p687）

Amazon **EC2** 是提供安全、可弹性伸缩计算能力的 Web 服务。示例统一使用 **T2 实例**：

- 低成本、**通用型**实例族
- 提供**基线 CPU 性能**，需要时可 **burst（突发）** 到基线之上
- 是最便宜的 EC2 实例选项之一，适合微服务这类通用型应用

##### 14.2.6 Route Tables（p687）

路由表包含一组称为 **route** 的规则，决定来自子网或网关的网络流量去向。

- **Main route table**：随 VPC 自动创建，是**隐式**路由表；控制所有未显式关联其它路由表的子网
- 每个子网都必须关联一个路由表（subnet route table）

##### 14.2.7 Internet Gateway（p687）

IGW 让实例能通过 Amazon EC2 网络边缘连到 Internet：

- 用 **NAT** 把虚拟机的**公网 IP 翻译成私有 IP**
- VPC 中使用的**所有公网 IP 都由这个 IGW 控制**

> [!note] 原书免责声明
> 以上服务只是**代表性**的，并非 AWS 全集；更深入或更广的服务讨论超出本书范围。

#### 14.3 Infrastructure as Code (IaC)（p688）

**IaC = 用写代码的方式来定义、部署、更新和销毁基础设施。**

| 对比项 | 临时脚本（ad hoc `.sh` bash） | 专用 IaC 工具 |
| --- | --- | --- |
| 定位 | 通用工具式方案，每个任务都要写完整自定义代码 | 目的导向构建，提供**精炼 API** 完成复杂任务 |
| 结构约束 | 无 | **强制**代码具备特定结构 |
| 适用规模 | 小型、一次性任务很合适 | 多活动部件的基础设施、尤其要照顾大量微服务时 |

> [!tip] 原书那句扎心的类比
> 面对多微服务基础设施，bash 脚本会变成「**一团无法维护的意大利面（a mess of unmaintainable spaghetti）**」。这正是 IaC 工具登场的理由。

两个核心收益：

1. **Self-service（自助）**
   你的日常角色大概率是**应用开发者**而非系统管理员。现实中常常是少数几个系统管理员服务整个大团队/整个组织，开发者很难及时拿到环境。**把基础设施定义成代码 → 部署过程可自动化 → 开发者可以自己按需一键拉起基础设施。**
2. **Version control（版本控制）**
   IaC 存进版本库后，**基础设施的全部历史都落在 commit log 里**。出问题时若怀疑是基础设施变更导致，直接**回滚到上一个已知良好的 provisioning 代码版本**即可。

#### 14.4 Terraform（p689）

**Terraform** 是 **HashiCorp** 创建的开源 IaC 工具，用 **Go 语言**编写。

工作流与特性：

| 要点 | 说明 |
| --- | --- |
| 认证 | 直接复用你已有的云厂商认证机制（AWS / Azure / Google Cloud …），然后发起 API 调用 |
| 配置形态 | **Terraform configurations** —— 描述你想要的基础设施的**文本文件** |
| 覆盖范围 | Internet 网关、负载均衡器、VPC、子网、服务器……整套基础设施 |
| 落地流程 | 写配置 → 提交版本库 → `terraform apply` 在目标云上创建 |
| 变更流程 | 改配置文件 → **code review + 测试**验证 → 提交版本库 → 再 `terraform apply` |

> [!warning] 原书明确指出的 Terraform 局限
> **没有直接办法把同一套 Terraform 配置部署到另一家云厂商**并得到相同基础设施 —— 因为各家云厂商提供的**基础设施类型本身就不一样**。所谓"多云可移植"在 IaC 层并不成立。

#### 14.5 Setting Up AWS EC2 Using Terraform（p690）

用 Terraform 在 AWS 创建 EC2 计算基础设施。**前置条件（开发机）**：

| # | 前置项 |
| --- | --- |
| 1 | 一个你会用 AWS Web Console 管理的 **AWS 账号** |
| 2 | **AWS CLI** + 终端已配置好访问该账号的 secret keys（原书标注为 *optional*） |
| 3 | 用于访问 EC2 实例的**密钥对（key pair）** |
| 4 | 已安装 **Terraform** |

##### 14.5.1 Design a Mini Data Center in the Cloud（p690）

> [!info] 建议复习原书图表：第 674 页 - 图 14-5 **A mini data center in AWS Cloud**
> 本章要建的"迷你数据中心"拓扑：一个自建 VPC（10.0.0.0/16）内含 1 个子网，配 Internet Gateway + 路由表（`0.0.0.0/0` → IGW），安全组放行 22/8080，子网里跑一台 `t2.micro` EC2 并绑一个 Elastic IP；外部通过 SSH / HTTP 8080 进入。

> [!note] 原书推荐延伸阅读
> 页脚引用：*Programming Amazon EC2*, O'Reilly Media; ISBN-13: 978-1449393687。

##### 14.5.2 Code Organization（p691）

源码位于 `ch14/ch14-01/`（GitHub：本书产品页 www.apress.com/9798868805547）。

```text
Listing 14-1. Terraform EC2 Project Source Code Organization
./ch14-01/
├── README.txt
├── connections.tf
├── gateways.tf
├── network.tf
├── security.tf
├── servers.tf
├── subnets.tf
└── variables.tf
```

> [!tip] 按文件名即可猜出职责
> `connections` = provider/region、`network` = VPC + EIP、`subnets` = 子网 + 路由表、`gateways` = IGW、`security` = 安全组、`servers` = EC2 实例、`variables` = 输入变量。

##### 14.5.3 Understanding the Source Code（p692）

**第 1 步：选云厂商 + 地域**

```hcl
# Listing 14-2. AWS Region Configuration (ch14/ch14-01/connections.tf)
provider "aws" {
  region = "ap-southeast-1"
}
```

Terraform 可管理多种公有云（AWS、Microsoft Azure、DigitalOcean）与私有云/虚拟化平台（OpenStack、VMware）。本例用 `aws`，region 取 `ap-southeast-1`（新加坡），可自行替换。

**第 2 步：定义 VPC**

```hcl
# Listing 14-3. AWS VPC Configuration (ch14/ch14-01/network.tf)
resource "aws_vpc" "test-env" {
  cidr_block = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support = true
  tags = {
    Name = "bdca-Instance-03"
  }
}
resource "aws_eip" "ip-test-env" {
  instance = "${aws_instance.test-ec2-instance.id}"
  domain   = "vpc"
}
```

- 每个 AWS region 的账号自带 **default VPC**，但本例**自建**名为 `test-env` 的 VPC。
- **CIDR block** 决定网络范围：`10.0.0.0/16` 中 `/` 后的 `16` 表示该 CIDR 内任何 IP 的前 16 位必须完全一致。

> [!tip] CIDR 容量换算（原书给出的算法）
> ```
> Remaining bits = 32 - the number after the / in the cidr prefix
>                = 32 - 16
>                = 16
> The total number of IP addresses in the cidr block:
>                = 2 ^ remaining bits
>                = 2 ^ 16
>                = 65536
> ```
> 原书注明这只是给你做参考，深入讨论超出本书范围。

- `Name = "bdca-Instance-03"` 这个 tag 仅用于**识别**该 VPC。
- **Elastic IP 是静态公网 IPv4，不是免费的**；这里把它关联到 `aws_instance.test-ec2-instance.id`。

**第 3 步：子网 + 路由表**

```hcl
# Listing 14-4. AWS Subnet Configuration (ch14/ch14-01/subnets.tf)
resource "aws_subnet" "subnet-uno" {
  cidr_block = "${cidrsubnet(aws_vpc.test-env.cidr_block, 3, 1)}"
  vpc_id = "${aws_vpc.test-env.id}"
  availability_zone = "ap-southeast-1a"
}
resource "aws_route_table" "route-table-test-env" {
  vpc_id = "${aws_vpc.test-env.id}"
route {
    cidr_block = "0.0.0.0/0"
    gateway_id = "${aws_internet_gateway.test-env-gw.id}"
  }
tags = {
    Name = "test-env-route-table"
  }
}
resource "aws_route_table_association" "subnet-association" {
  subnet_id      = "${aws_subnet.subnet-uno.id}"
  route_table_id = "${aws_route_table.route-table-test-env.id}"
}
```

这里演示了 Terraform 的**资源引用**：`vpc_id` 直接用上一步定义的资源全名 `aws_vpc.test-env.id`。

> [!note] `cidrsubnet` 函数的三个参数
> | 参数 | 含义 |
> | --- | --- |
> | **CIDR prefix** | CIDR 记法（RFC 4632 Section 3.1），此处引用目标 VPC 的 CIDR |
> | **newbits** | 前缀再扩展多少位。若前缀是 `/16`、newbits = 4，则扩展到 `/20` |
> | **netnum** | 用来填充新增位的整数；其值不能包含大于 newbits 的位 |

可用 `terraform console` 直接验算：

```text
Listing 14-5. Terraform cidrsubnet Function
(base) binildass-MacBook-Pro:~ binil$ terraform console
> cidrsubnet("10.0.0.0/16", 3, 1)
"10.0.32.0/19"
>
```

> [!warning] 路由定义二选一，不能混用
> Terraform 同时提供**独立的 route 资源**（`aws_route`）和**内联定义 route 的 route table 资源**（`aws_route_table`）。**同一张表不能两种方法都用** —— 若已在 `aws_route_table` 里写了 route，就不能再关联用 `aws_route` 创建的 route。

**第 4 步：Internet Gateway**

```hcl
# Listing 14-6. AWS Internet Gateway Configuration (ch14/ch14-01/gateways.tf)
resource "aws_internet_gateway" "test-env-gw" {
  vpc_id = "${aws_vpc.test-env.id}"
tags = {
    Name = "test-env-gw"
  }
}
```

挂上这个 IGW 之后，**公网流量才能进到子网**。

> [!warning] Terraform 与 AWS 默认行为的差异（易踩坑）
> AWS **默认允许所有出站流量**，但**用 Terraform 创建时这一默认被禁用**，必须显式声明放行。

**第 5 步：安全组**

```hcl
# Listing 14-7. AWS Security Group Configuration (ch14/ch14-01/security.tf)
resource "aws_security_group" "ingress-all-test" {
name = "allow-all-sg"
vpc_id = "${aws_vpc.test-env.id}"
ingress {
    cidr_blocks = [
      "0.0.0.0/0"
    ]
    from_port = 22
    to_port = 22
    protocol = "tcp"
  }
ingress {
    cidr_blocks = [
      "0.0.0.0/0"
    ]
    from_port = 8080
    to_port = 8080
    protocol = "tcp"
  }
  egress {
   from_port = 0
   to_port = 0
   protocol = "-1"
   cidr_blocks = ["0.0.0.0/0"]
 }
}
```

要点：

- 创建 VPC 时会自动带一个 **default security group**；启动实例时若未指定其它安全组，就自动关联它。
- 安全组是实例级别的**虚拟防火墙**，**作用于实例而非子网** —— 同一子网内不同实例可以属于不同的安全组集合。
- 入站（ingress）与出站（egress）规则是**两套独立**的规则。
- `0.0.0.0/0` 即 IPv4 的 **quad-zero route**（默认路由），子网掩码 `/0` 表示所有网络；`::/0` 是 IPv6 对应写法。即"来源可以是任意 IP、任意系统"。
- 本例 `ingress-all-test` 的效果：**任何人都能连 22 端口**（SSH），且**转发全部流量不做限制**；`egress` 允许全部出站。

> [!warning] 这是教学配置，不是生产配置
> `0.0.0.0/0` 放行 22 端口意味着 SSH 对全世界开放。生产环境必须收窄到办公网/跳板机 CIDR。

**第 6 步：EC2 实例**

```hcl
# Listing 14-8. AWS EC2 Configuration (ch14/ch14-01/servers.tf)
resource "aws_instance" "test-ec2-instance" {
  ami = "${var.ami_id}"
  instance_type = "t2.micro"
  key_name = "${var.ami_key_pair_name}"
  security_groups = ["${aws_security_group.ingress-all-test.id}"]
tags = {
    Name = "${var.ami_name}"
  }
subnet_id = "${aws_subnet.subnet-uno.id}"
}
```

```hcl
# Listing 14-9. Terraform Variables Configuration (ch14/ch14-01/variables.tf)
variable "ami_name" {}
variable "ami_id" {}
variable "ami_key_pair_name" {}
```

- 申请的是 `t2.micro` 实例，然后做安全组与子网关联。
- 三处用了变量：`ami_id`、`ami_key_pair_name`、`ami_name`。
- 变量**留空** → Terraform 在 plan 执行时会在**终端提示你输入**。
- 目的：让整份 Terraform plan 成为一个**模板**，靠给变量不同值来拉起多个实例。
- `ami_name` 用作 tag，`ami_id` 用于定位要启动的镜像。

##### 14.5.4 Build and Spin EC2 Server in the Cloud（p700）

**① `terraform init`**

```text
Listing 14-10. Terraform init
(base) binildass-MacBook-Pro:ch14-01 binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/Code/ch14/ch14-01
(base) binildass-MacBook-Pro:ch14-01-temp binil$ terraform init
Initializing the backend...
Initializing provider plugins...
- Finding latest version of hashicorp/aws...
- Installing hashicorp/aws v5.1.0...
- Installed hashicorp/aws v5.1.0 (signed by HashiCorp)
Terraform has created a lock file .terraform.lock.hcl to record the provider
selections it made above. Include this file in your version control repository
so that Terraform can guarantee to make the same selections by default when
you run "terraform init" in the future.
Terraform has been successfully initialized!
```

> [!note] 为什么必须先 init
> Terraform 二进制**只含基础功能，不含任何 provider 的代码**（AWS / Azure / GCP provider 都没有）。首次使用必须 `terraform init`：让 Terraform 扫描代码、判断用到哪些 provider 并下载其代码 —— provider 代码落到 `terraform` 这个 **scratch 目录**，下载记录写进 **`.terraform.lock.hcl`**。
> 若日后改动 modules 或 backend 配置，需要**重新 init**；忘了也没关系，其它命令会检测并提醒。

**② `terraform validate`（语法/配置自检）**

```text
Listing 14-11. Validate Terraform Scripts
(base) binildass-MacBook-Pro:ch14-01 binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/Code/ch14/ch14-01
(base) binildass-MacBook-Pro:ch14-01-temp binil$ terraform validate
Success! The configuration is valid.
(base) binildass-MacBook-Pro:ch14-01-temp binil$
```

**③ `terraform plan`（干跑，看将要发生什么）**

```text
Listing 14-12. Terraform Plan
(base) binildass-MacBook-Pro:ch14-01-temp binil$ terraform plan
var.ami_id
  Enter a value: ami-061058b2c8f7fb264
var.ami_key_pair_name
  Enter a value: bdca-key-01
var.ami_name
  Enter a value: bdca-Instance-03
...
```

变量留空 → 终端逐个提示输入（与 14.5.3 第 6 步的说明对应）。

**④ `terraform apply`（真正创建）**

```text
Listing 14-13. Terraform Apply
(base) binildass-MacBook-Pro:005-aws-ec2-ssh binil$ terraform apply
var.ami_id
  Enter a value: ami-061058b2c8f7fb264
var.ami_key_pair_name
  Enter a value: bdca-key-01
var.ami_name
  Enter a value: bdca-Instance-03
...
Apply complete! Resources: 8 added, 0 changed, 0 destroyed.
(base) binildass-MacBook-Pro:005-aws-ec2-ssh binil$
```

> [!tip] `apply` 与 `plan` 的关系
> `apply` 会**先展示同样的 plan 输出，然后要求你确认**是否按此计划执行 —— 即"干跑结果 + 一次人工确认"，这是 Terraform 的安全阀。本例净新增 **8 个资源**。

> [!warning] 语料中的路径不一致
> Listing 14-10 / 14-11 的 prompt 是 `ch14-01` / `ch14-01-temp`，而 `pwd` 显示 `ch14/ch14-01`；Listing 14-13 的 prompt 又变成 `005-aws-ec2-ssh`。这是原书复制终端输出时未统一目录名所致，非 Terraform 行为差异。

##### 14.5.5 Accessing Your EC2 in AWS Cloud Using SSH（p703）

基础设施建好后，登录 AWS Console 查看新建的 EC2 实例并拿到它的**公网 IP**。前提：已在 Amazon EC2 console 中、在你打算接收数据的 region 创建了**密钥对**。

```bash
# Listing 14-14. Accessing AWS Cloud EC2 Using SSH
(base) binildass-MacBook-Pro:AWS binil$ ls
BDCA-01.pem    bdca-key-01.pem
(base) binildass-MacBook-Pro:AWS binil$ chmod 600 ./bdca-key-01.pem
(base) binildass-MacBook-Pro:001-aws-ec2-ssh-http binil$ ssh -i "/Users/binil/AWS/bdca-key-01.pem" ubuntu@ec2-13-228-93-93.ap-southeast-1.compute.amazonaws.com
The authenticity of host 'ec2-13-228-93-93.ap-southeast-1.compute.amazonaws.com (13.228.93.93)' can't be established.
ECDSA key fingerprint is SHA256:TK4sg3Pw8w1crRgI/KebZJ///AavY8uSnKwZmFzqTJw.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added 'ec2-13-228-93-93.ap-southeast-1.compute.amazonaws.com,13.228.93.93' (ECDSA) to the list of known hosts.
Welcome to Ubuntu 16.04.4 LTS (GNU/Linux 4.4.0-1114-aws x86_64)
...
ubuntu@ip-10-0-53-123:~$
```

> [!warning] 私钥权限必须收紧
> `chmod 600 ./bdca-key-01.pem` —— 否则 OpenSSH 会因私钥权限过松而**拒绝使用该密钥**。这是 macOS/Linux 上最常见的新手报错。

先确认实例里有没有 Java 运行时：

```bash
# Listing 14-15. Verifying Java Runtime in Your AWS Cloud EC2
ubuntu@ip-10-0-53-123:~$ java -version
java version "1.8.0_161"
Java(TM) SE Runtime Environment (build 1.8.0_161-b12)
Java HotSpot(TM) 64-Bit Server VM (build 25.161-b12, mixed mode)
ubuntu@ip-10-0-53-123:~$ pwd
/home/ubuntu
ubuntu@ip-10-0-53-123:~$ ls
Nessus-7.0.2-ubuntu1110_amd64.deb
ubuntu@ip-10-0-53-123:~$
```

##### 14.5.6 Installing JRE in AWS EC2（p704）

若默认没有 Java，先更新软件包索引：

```bash
# Listing 14-16. Updating AWS Cloud EC2 packages
ubuntu@ip-10-0-53-123:~$ sudo apt update
...
```

> [!note] `sudo apt update` 做什么
> Debian/Ubuntu 系统管理命令：更新系统包索引中**可用软件包及其版本的列表**（只更新索引，不升级软件）。

再安装 Java：

```bash
# Listing 14-17. Installing JRE in AWS Cloud EC2
ubuntu@ip-10-0-53-123:~$ java -version
Command 'Java' not found, but can be installed with:
sudo apt install openjdk-11-jre-headless
sudo apt install default-jre
sudo apt install openjdk-17-jre-headless
sudo apt install openjdk-18-jre-headless
sudo apt install openjdk-19-jre-headless
sudo apt install openjdk-8-jre-headless
ubuntu@ip-10-0-53-123:~$ sudo apt install openjdk-17-jre-headless
...
```

> [!warning] 原书内部的 Java 版本矛盾
> 同一台机器上：Listing 14-15 显示已有 `java version "1.8.0_161"`（Java 8），而 Listing 14-17 又以「`Command 'Java' not found`」为前提去装 **OpenJDK 17**。两段清单描述的显然不是同一台机器/同一时刻的状态。此外本书主线是 **Spring Boot 3.2.0 / Spring 6.1.1**，官方要求是 **Java 17+**；后续 Listing 14-20 的启动日志却又显示 `using Java 1.8.0_161` 且 `Spring Boot v2.4.4, Spring v5.3.5` —— 与全书版本声明不一致。

#### 14.6 Deploying Microservice in AWS EC2（p705）

本例使用全书最简单的微服务 —— `ch01/ch01-01/`。构建命令（沿用 Listing 1-5）：

```bash
# Listing 14-18. Commands to Build the Microservice (from Listing 1-5)
mvn -Dmaven.test.skip=true clean package
java -jar -Dserver.port=8080 ./02-ProductWeb/target/Ecom-Product-Web-Microservice-0.0.1-SNAPSHOT.jar
```

假定 `Ecom-Product-Web-Microservice-0.0.1-SNAPSHOT.jar` 已在 `ch01/ch01-01/target` 下，下一步就是把它**上传**到云上的 EC2。

##### 14.6.1 Copy the Microservice Executable to the Cloud（p706）

```bash
# Listing 14-19. Upload Microservice Jar File to the Cloud EC2 Using scp
(base) binildass-MacBook-Pro:target binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-03/ch01/ch01-01/target
(base) binildass-MacBook-Pro:target binil$ scp -i "/Users/binil/AWS/bdca-key-01.pem" /Users/binil/binil/code/mac/mybooks/docker-03/ch01/ch01-01/02-ProductWeb/target/Ecom-Product-Web-Microservice-0.0.1-SNAPSHOT.jar ubuntu@ec2-13-228-93-93.ap-southeast-1.compute.amazonaws.com:/home/ubuntu/Ecom-Product-Web-Microservice-0.0.1-SNAPSHOT.jar
Ecom-Product-Web-Microservice-0.0.1-SNAPSHOT.jar             100%   20MB   1.6MB/s   00:12
(base) binildass-MacBook-Pro:target binil$
```

> [!tip] 三个可复用细节
> 1. `scp -i <pem>` 复用同一把 SSH 私钥，无需额外配置
> 2. 产物约 **20MB**，速率约 **1.6MB/s**，耗时 **00:12** —— 这就是"胖 jar 直传"的典型成本
> 3. 目标路径放在 `/home/ubuntu/`（ubuntu 用户的 home 目录）

> [!question] 为什么这一步在云原生语境下是"反面教材"？
> `scp` 上传 jar 是**手工运维**，不可重复、不可审计、无回滚。对比第 12/13 章的 **Jib** + **Helm** + **Skaffold** 流水线：镜像构建、推送、声明式部署全自动。本节的 EC2 部署只是"把东西跑起来"的**起点**。

##### 14.6.2 Run the Microservice（p706）

```bash
# Listing 14-20. Run the Microservice in EC2 in AWS
ubuntu@ip-10-0-53-123:~$ pwd
/home/ubuntu
ubuntu@ip-10-0-53-123:~$ ls
Ecom-Product-Web-Microservice-0.0.1-SNAPSHOT.jar  Nessus-7.0.2-ubuntu1110_amd64.deb
ubuntu@ip-10-0-53-123:~$ java -jar -Dserver.port=8080 ./Ecom-Product-Web-Microservice-0.0.1-SNAPSHOT.jar
  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::                (v3.2.0)
2021-07-03 00:38:41 INFO  StartupInfoLogger.logStarting:55 - Starting EcomProductMicroserviceApplication v0.0.1-SNAPSHOT using Java 1.8.0_161 on ip-10-0-53-123 with PID 4892 (/home/ubuntu/Ecom-Product-Web-Microservice-0.0.1-SNAPSHOT.jar started by ubuntu in /home/ubuntu)
2021-07-03 00:38:41 DEBUG StartupInfoLogger.logStarting:56 - Running with Spring Boot v2.4.4, Spring v5.3.5
2021-07-03 00:38:41 INFO  SpringApplication.logStartupProfileInfo:662 - No active profile set, falling back to default profiles: default
2021-07-03 00:38:46 INFO  InitializationComponent.init:58 - Start
2021-07-03 00:38:46 DEBUG InitializationComponent.init:60 - Doing Nothing...
2021-07-03 00:38:46 INFO  InitializationComponent.init:62 - End
2021-07-03 00:38:49 INFO  StartupInfoLogger.logStarted:61 - Started EcomProductMicroserviceApplication in 9.914 seconds (JVM running for 12.273)
2021-07-03 00:41:09 INFO  ProductRestController.getAllProducts:84 - Start
2021-07-03 00:41:09 DEBUG ProductRestController.lambda$getAllProducts$0:94 - Product [productId=1, name=Kamsung D3, code=KAMSUNG-TRIOS, title=Kamsung Trios 12 inch , black , 12 px ...., description=, imgUrl=, price=12000.0, productCategoryName=]
2021-07-03 00:41:09 DEBUG ProductRestController.lambda$getAllProducts$0:94 - Product [productId=2, name=Lokia Pomia, code=LOKIA-POMIA, title=Lokia 12 inch , white , 14px ...., description=, imgUrl=, price=9000.0, productCategoryName=]
2021-07-03 00:41:09 INFO  ProductRestController.getAllProducts:95 – Ending
...
```

> [!warning] 这条日志里至少 3 处版本自相矛盾
> 1. banner 写 `:: Spring Boot :: (v3.2.0)`，紧随其后的 DEBUG 行却说 `Running with Spring Boot v2.4.4, Spring v5.3.5`。
> 2. 全书声明栈为 **Spring Boot 3.2.0 / Spring 6.1.1（需 Java 17）**，日志却是 `using Java 1.8.0_161`。
> 3. 日志时间戳是 **2021-07-03**，与本书 2024 年出版时间明显不符 —— 这段应是从作者旧版书稿/旧实验直接搬运的。
> 另：结尾行写的是 `getAllProducts:95 – Ending`，用的是短横句号，与前面 INFO 行的 `-` 不一致。

##### 14.6.3 Test the Microservice Using UI（p708）

微服务起来后，用浏览器访问 EC2 的公网 URL：

```text
http://ec2-13-228-93-93.ap-southeast-1.compute.amazonaws.com:8080/product.html
```

测试步骤参见第 1 章同名小节 "Test the Microservice Using UI"。

> [!tip] 为什么 8080 能通？
> 回溯 14.5.3 的 Listing 14-7：安全组 ingress 显式放行了 **8080/tcp**（`0.0.0.0/0`），且 Listing 14-4 的路由表把 `0.0.0.0/0` 指给了 IGW，Listing 14-3 又给了 Elastic IP。三者缺一不可。

测完记得**销毁云基础设施**：

```bash
# Listing 14-21. Releasing AWS Resources
(base) binildass-MacBook-Pro:ch14-01 binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/Code/ch14/ch14-01
(base) binildass-MacBook-Pro:ch14-01-temp binil$ terraform destroy
...
```

> [!warning] 不 destroy 就一直计费
> EC2 实例 + **Elastic IP（原书已注明不是免费）** 都会持续产生费用。`terraform destroy` 是 IaC 相比手工运维最大的优势之一：**一键、完整、可重复地回收**。

#### 14.7 Summary（p709）

从本书第 1 章到上一章，路径是：**最简单的微服务 → Docker 容器 → Kubernetes**，途中见过多个非平凡的设计模式（含 NoSQL 与消息代理）。本章完成的事：

1. 用 **IaC**（Terraform）在 AWS Cloud 里开通 **EC2** 计算基础设施
2. 把**第 1 章**的微服务示例部署到该 EC2 上
3. 从本地主机**经 Internet** 访问到它

剩下的是云上的**容器与编排**，即下一章（第 15 章 EKS）。

> [!abstract] 本章与第 15 章的分工
> 第 14 章 = **IaaS 层**（自己管 EC2、装 JRE、scp 上传 jar、`java -jar` 启动）；第 15 章 = **容器编排层**（EKS 托管 [[Kubernetes]] 控制面，只需提交 Deployment/Service YAML）。这条递进线正好呼应 14.1.3 的 IaaS / PaaS 责任划分图。

---

### Chapter 15 Microservices in AWS Elastic Kubernetes Service（p710）

> [!abstract] 本章主线
> 上一章用 **Terraform** 在 AWS 建了**最小化计算基础设施**；本章用**同一套工具**搭建 **Kubernetes** 基础设施。此前全书所有示例都跑在基于 **Minikube 的单节点 Kubernetes** 上，本章要把那些微服务部署到 AWS 云上的**多节点 Kubernetes** 中 —— 从"单机玩具"走向"真实集群"。

本章覆盖的概念：

| # | 概念 |
| --- | --- |
| 1 | **Elastic Kubernetes Service (EKS)** |
| 2 | Setting up an AWS EKS using Terraform |
| 3 | Running microservice containers in AWS EKS |

#### 15.1 The Amazon Elastic Kubernetes Service（p711）

Amazon **EKS** 跨 **Availability Zones（可用区）**运行 Kubernetes 管理基础设施。

> [!tip] 兼容性保证（可迁移性的关键）
> 任何**标准 Kubernetes 环境**上运行的应用都**完全兼容**并可以迁移到 Amazon EKS。这正是本章能把 Minikube 上验证过的微服务原样搬到 EKS 的前提。

一个 Amazon EKS 集群由两个主要组件构成：**EKS control plane** 与 **EKS worker nodes**。

##### 15.1.1 EKS Control Plane（p711）

控制面由运行 Kubernetes 软件的节点组成，例如 **etcd** 与 **Kubernetes API server**（参见第 10 章的组件总览）。

关键事实：

| 事实 | 说明 |
| --- | --- |
| 归属 | 控制面运行在 **AWS 管理的账号**里，用户不接触 |
| API 暴露 | Kubernetes API 通过与你的集群关联的 **Amazon EKS endpoint** 暴露 |
| 实例 | 每个 EKS 集群的控制面跑在**它自己专属的一套 Amazon EC2 实例**上 |
| 高可用 | 这些控制面节点**跨多个 Availability Zones** 部署 |
| 前端 | 由 **Elastic Load Balancing Network Load Balancer** 前置 |
| 网络连通 | EKS 还在**你的 VPC 子网中预置弹性网络接口（ENI）**，用于提供控制面实例到节点的连通性 |

##### 15.1.2 EKS Worker Nodes（p711）

工作节点是 Kubernetes 集群的一部分，**用户的 workload 在这里被处理**。

- 在**你的 AWS 账号**中创建（与控制面所在的 AWS 托管账号不同）
- 与运行在 AWS 托管账号中的集群控制面实例**建立连接**
- 向控制面**注册**

> [!note] 原书对 EKS Blueprints 的时点说明
> 原书写道：截至写作时，已经引入了一个相关方案叫 **Amazon EKS Blueprints**，但 **Amazon EKS 本身依然可用**。

#### 15.2 Setting Up AWS EKS Using Terraform（p712）

> [!note] 阅读建议（原书自述）
> 本章建立在第 14 章的 AWS Cloud 基础之上，**建议先读第 14 章**；同时会复用 Terraform。若你已熟悉 AWS Cloud 与 Terraform，可直接读本章。

前置条件（开发机）：

| # | 前置项 | 与第 14 章的差异 |
| --- | --- | --- |
| 1 | 会用 AWS Web Console 管理的 **AWS 账号** | 同 |
| 2 | **AWS CLI 已安装**，终端已配置访问账号的 secret keys | 第 14 章标注 *optional*，本章**变为必需** |
| 3 | 访问 EC2 实例的**密钥对** | 同 |
| 4 | 已安装 **Terraform** | 同 |

##### 15.2.1 Designing an EKS Topology in an AWS Cloud（p712）

> [!info] 建议复习原书图表：第 696 页 - 图 15-1 **EKS cluster in an AWS cloud**
> EKS 集群拓扑：一个 VPC（10.0.0.0/16）跨两个 AZ 建两个子网，IGW + 路由表提供公网出口；AWS 托管账号里的 EKS 控制面（跨 AZ、NLB 前置、通过 ENI 接入你的 VPC 子网），你的账号里的 worker nodes 注册到控制面。

> [!tip] 为什么这里必须强调"非平凡"
> 原书直言：手工搭建这样一套基础设施是 **nontrivial（非平凡）** 的；正是 Terraform 让这种非平凡任务对普通开发者变得可及 —— 这是第 14 章 IaC 论证的延续。

##### 15.2.2 Code Organization（p714）

源码位于 `ch15/ch15-01/`（GitHub：www.apress.com/9798868805547）。

```text
Listing 15-1. Terraform EKS Project Source Code Organization
./ch15-01/
├── README.txt
├── eks-cluster.tf
├── eks-worker-nodes.tf
├── outputs.tf
├── product-deployment.yaml
├── product-service.yaml
├── providers.tf
├── variables.tf
├── vpc.tf
└── workstation-external-ip.tf
```

> [!note] 与第 14 章的关系
> 其中一部分文件内容第 14 章已经讲过；此外本例从 **Terraform 官网提供的 EKS 示例**改编了几个新文件（本节只讲解**新**的部分）。
> 注意目录里混入了 **Kubernetes 原生 YAML**（`product-deployment.yaml` / `product-service.yaml`）与 Terraform 的 `.tf` —— 这是典型的"**Terraform 管集群，YAML 管应用**"分工。

##### 15.2.3 Understanding the Source Code（p714）

**第 1 步：provider 与版本约束**

```hcl
# Listing 15-2. AWS Region Configuration (ch15/ch15-01/providers.tf)
terraform {
  required_version = ">= 0.12"
}
provider "aws" {
  region = var.aws_region
}
data "aws_availability_zones" "available" {}
provider "http" {}
```

| 块 | 作用 |
| --- | --- |
| `terraform { required_version = ">= 0.12" }` | 声明 Terraform 最低版本 |
| `provider "aws"` | 选 AWS 作为云厂商；region 取变量 `var.aws_region`（本例实际值 `ap-southeast-1` 新加坡） |
| `data "aws_availability_zones" "available"` | Availability Zones **数据源**，可访问当前 region 下本账号可用的 AZ 列表 |
| `provider "http"` | 用于与**通用 HTTP 服务器**交互：提供一个 data source，发出 HTTP 请求并把响应 header 与 body 暴露给 Terraform 使用 |

> [!tip] HTTP provider 在这里的用途
> 用 `provider "http"` **探测你自己的外网 IP 网关地址**，从而把该地址配进 EC2 安全组的入站规则，只允许你自己的工作站访问 Kubernetes 集群。见下一步。

**第 2 步：探测工作站外网 IP**

```hcl
# Listing 15-3. Discover External IP Gateway Address (ch15/ch15-01/workstation-external-ip.tf)
data "http" "workstation-external-ip" {
  url = "http://ipv4.icanhazip.com"
}
locals {
  workstation-external-cidr = "${chomp(data.http.workstation-external-ip.body)}/32"
}
```

两种使用 `icanhazip.com` 的方式：

| 方式 | 写法 |
| --- | --- |
| 配置文件 | 指向 `http://ipv4.icanhazip.com`（要 IPv6 就用 ipv6） |
| 脚本 | `echo This external IP address is $(curl -s http://ipv4.icanhazip.com)` |

> [!note] `chomp()` 与 `/32` 的必要性
> HTTP 响应 body 末尾带换行符，直接拼 CIDR 会得到非法值，所以必须 `chomp()` 去掉尾部空白；再加 `/32` 把它变成**单主机 CIDR** —— 于是后续安全组只会放行你这一台机器。

**第 3 步：变量**

```hcl
# Listing 15-4. Terraform Variables Configuration (ch15/ch15-01/variables.tf)
variable "aws_region" {
  default = "ap-southeast-1"
}
variable "cluster-name" {
  default = "bdca-tf-eks-01"
  type    = string
}
```

> [!tip] 与第 14 章变量写法的对比
> 第 14 章 `variables.tf` 里变量**全部留空**（`variable "ami_id" {}`），靠终端交互输入；本章改为**给 default 值 + 显式 `type`**，不再交互 —— 更适合自动化。

**第 4 步：网络基础设施（VPC / 子网 / IGW / 路由表）**

```hcl
# Listing 15-5. Terraform EKS Network Infrastructure Configuration (ch15/ch15-01/vpc.tf)
resource "aws_vpc" "demo" {
  cidr_block = "10.0.0.0/16"
  tags = tomap(
    {"Name" = "terraform-eks-demo-node",
    "kubernetes.io/cluster/${var.cluster-name}" = "shared"}
  )
}
resource "aws_subnet" "demo" {
  count = 2
  availability_zone       = data.aws_availability_zones.available.names[count.index]
  cidr_block              = "10.0.${count.index}.0/24"
  map_public_ip_on_launch = true
  vpc_id                  = aws_vpc.demo.id
  tags = tomap(
    {"Name" = "terraform-eks-demo-node",
    "kubernetes.io/cluster/${var.cluster-name}" = "shared"}
  )
}
resource "aws_internet_gateway" "demo" {
  vpc_id = aws_vpc.demo.id
  tags = {
    Name = "terraform-eks-demo"
  }
}
resource "aws_route_table" "demo" {
  vpc_id = aws_vpc.demo.id
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.demo.id
  }
}
resource "aws_route_table_association" "demo" {
  count = 2
  subnet_id      = aws_subnet.demo.*.id[count.index]
  route_table_id = aws_route_table.demo.id
}
```

本段整体效果（原书原文概括）：创建 **10.0.0.0/16 VPC**、**两个 10.0.X.0/24 子网**、一个 **Internet Gateway**，并把子网路由设置成**外部流量经 IGW 出去**。多数配置详见第 14 章。

> [!tip] `count` 元参数（本章新知识点）
> `count` 是 Terraform 的 **meta-argument**，可用于 modules 和**所有** resource 类型。它接受一个整数，创建那么多份 resource/module 实例；每个实例关联各自的独立基础设施对象，apply 时**分别创建、更新、销毁**。本例 `count = 2` 的意图就是建**两个子网**。
> 在设了 `count` 的块内，表达式里额外可用一个 `count` 对象，它只有一个属性：
> - **`count.index`**：本实例对应的**从 0 开始**的索引号。
>
> 本例两处用到：`aws_subnet.demo` 里用 `count.index` 拼 `cidr_block`（→ `10.0.0.0/24` 与 `10.0.1.0/24`）；`aws_route_table_association.demo` 里用 `count.index` 取 `subnet_id`。
> 另外两个 EKS 关键点：`map_public_ip_on_launch = true`（子网内实例自动获得公网 IP）；tag `kubernetes.io/cluster/${var.cluster-name} = shared` 是 **EKS 识别子网归属**的约定标签。

**第 5 步：集群与 IAM / 安全组**

```hcl
# Listing 15-6. Terraform EKS Cluster Configuration (ch15/ch15-01/eks-cluster.tf)
resource "aws_iam_role" "demo-cluster" {
  name = "terraform-eks-demo-cluster"
  assume_role_policy = <<POLICY
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "eks.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
POLICY
}
resource "aws_iam_role_policy_attachment" "demo-cluster-AmazonEKSClusterPolicy" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSClusterPolicy"
  role       = aws_iam_role.demo-cluster.name
}
resource "aws_iam_role_policy_attachment" "demo-cluster-AmazonEKSVPCResourceController" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSVPCResourceController"
  role       = aws_iam_role.demo-cluster.name
}
resource "aws_security_group" "demo-cluster" {
  name        = "terraform-eks-demo-cluster"
  description = "Cluster communication with worker nodes"
  vpc_id      = aws_vpc.demo.id
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
  tags = {
    Name = "terraform-eks-demo"
  }
}
resource "aws_security_group_rule" "demo-cluster-ingress-workstation-https" {
  cidr_blocks       = [local.workstation-external-cidr]
  description       = "Allow workstation to communicate with cluster API Server"
  from_port         = 443
  protocol          = "tcp"
  security_group_id = aws_security_group.demo-cluster.id
  to_port           = 443
  type              = "ingress"
}
resource "aws_eks_cluster" "demo" {
  name     = var.cluster-name
  role_arn = aws_iam_role.demo-cluster.arn
  vpc_config {
    security_group_ids = [aws_security_group.demo-cluster.id]
    subnet_ids         = aws_subnet.demo[*].id
  }
  depends_on = [
    aws_iam_role_policy_attachment.demo-cluster-AmazonEKSClusterPolicy,
    aws_iam_role_policy_attachment.demo-cluster-AmazonEKSVPCResourceController,
  ]
}
```

各块的职责（原书归纳）：

| 资源 | 职责 |
| --- | --- |
| `aws_iam_role` + `aws_iam_role_policy_attachment` | 允许 **EKS 服务管理或从其它 AWS 服务取数**（必需） |
| `aws_security_group` | 控制到 **Kubernetes masters** 的网络访问；再配 ingress 规则允许来自 worker nodes 的流量 |
| `aws_security_group_rule` | 允许 **worker nodes** 访问 EKS master 集群；本例限制为**你的工作站 CIDR** 的 443 端口 |

> [!note] 安全设计意图（原书原话）
> worker nodes 的安全组与"处理 worker nodes 与控制面通信"的安全组，被构造成**避免经由 worker nodes 上的特权端口通信**。

> [!tip] `protocol = "-1"` 的端口语义（易错点）
> 协议可写名字（`tcp` / `udp` / `icmp`）或协议号。规则是：
> - 写 **`-1`**，或写 `tcp`/`udp`/`icmp`/`58`(ICMPv6) 之外的协议号 → **所有端口**都放行，你写的端口范围无效
> - `tcp` / `udp` / `icmp` → **必须**指定端口范围
> - `58`（ICMPv6）→ 端口范围可选；不写则放行所有类型与 code

> [!warning] 原书对 EKS worker nodes 的一处"过时"表述
> 原书写 "**AWS EKS does not currently provide managed resources for running worker nodes**"，因此需要创建若干 operator-managed 资源。这句话在 EKS **托管节点组（Managed Node Groups）** 已普及的今天已不准确；但本例确实走的是**自建资源**路线，故下文仍需手写 IAM / 安全组 / 节点配置。

**第 6 步：Worker 节点配置**

```hcl
# Listing 15-7. Terraform EKS Worker Configuration (ch15/ch15-01/eks-worker-nodes.tf)
resource "aws_iam_role" "demo-node" {
  name = "terraform-eks-demo-node"
  assume_role_policy = <<POLICY
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
POLICY
}
resource "aws_iam_role_policy_attachment" "demo-node-AmazonEKSWorkerNodePolicy" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSWorkerNodePolicy"
  role       = aws_iam_role.demo-node.name
}
resource "aws_iam_role_policy_attachment" "demo-node-AmazonEKS_CNI_Policy" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKS_CNI_Policy"
  role       = aws_iam_role.demo-node.name
}
resource "aws_iam_role_policy_attachment" "demo-node-AmazonEC2ContainerRegistryReadOnly" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly"
  role       = aws_iam_role.demo-node.name
}
resource "aws_eks_node_group" "demo" {
  cluster_name    = aws_eks_cluster.demo.name
  node_group_name = "demo"
  node_role_arn   = aws_iam_role.demo-node.arn
  subnet_ids      = aws_subnet.demo[*].id
  scaling_config {
    desired_size = 1
    max_size     = 1
    min_size     = 1
  }
  depends_on = [
    aws_iam_role_policy_attachment.demo-node-AmazonEKSWorkerNodePolicy,
    aws_iam_role_policy_attachment.demo-node-AmazonEKS_CNI_Policy,
    aws_iam_role_policy_attachment.demo-node-AmazonEC2ContainerRegistryReadOnly,
  ]
}
```

> [!warning] `scaling_config` 只给了 1 —— 原书明确这是"最小化"而非生产配置
> 原书写道：这里用的是**最小节点数**，而**生产部署你可能想要三个或更多节点以实现高可用**。本例 `desired_size = max_size = min_size = 1`，即单节点、无弹性。

`aws_eks_node_group` 这个 resource 管理一个 **EKS node group**，可以 provision 并可选地更新一个**与 EKS 兼容的 Kubernetes worker 节点自动伸缩组**。

> [!tip] 三个 IAM policy 各自的用途
> | Policy ARN | 用途 |
> | --- | --- |
> | `AmazonEKSWorkerNodePolicy` | Worker 节点基本权限 |
> | `AmazonEKS_CNI_Policy` | **CNI（容器网络接口）**所需权限，节点才能分配 ENI / Pod IP |
> | `AmazonEC2ContainerRegistryReadOnly` | 允许节点从 **ECR** 只读拉取镜像 |
>
> 整体的 `aws_iam_role` + policy 让 worker 节点能管理/检索其它 AWS 服务的数据，并被 **Kubernetes 用来让 worker 节点加入集群**。
> 注意 `assume_role_policy` 里的 Principal 是 **`ec2.amazonaws.com`**（与集群角色的 `eks.amazonaws.com` 不同）。

##### 15.2.4 Setups Required to Operate an EKS Cluster（p725）

管理/运维 EKS 有几项必备 setup（详见 Appendix F）：

| 步骤 | 内容 |
| --- | --- |
| 1 | Install **AWS CLI** |
| 2 | Install **AWS IAM Authenticator** |
| 3 | **Configure kubectl for EKS** |
| 4 | **Join the worker nodes** to the Kubernetes cluster |

> [!tip] 执行顺序（原书明确给出）
> 先完成第 1、2 步 → 再做下一小节「Build and Spin Your EKS Cluster in AWS」→ **等 EKS 集群成形后**，才执行第 3、4 步。

> [!warning] 语料中的拼写错误
> 原文第 3 步写作 "Configure **kunectl** for EKS"，应为 **kubectl**。这是原书笔误。

##### 15.2.5 Build and Spin Your EKS Cluster in AWS（p725）

① `terraform init`

```text
Listing 15-8. Terraform init
(base) binildass-MacBook-Pro:ch15-01 binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/Code/ch15/ch15-01
(base) binildass-MacBook-Pro:ch15-01 binil$ terraform init
Initializing the backend...
...
(base) binildass-MacBook-Pro:ch15-01 binil$
```

② `terraform validate`

```text
Listing 15-9. Terraform validate
(base) binildass-MacBook-Pro:ch15-01 binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/Code/ch15/ch15-01
(base) binildass-MacBook-Pro:ch15-01 binil$ terraform validate
Success! The configuration is valid.
(base) binildass-MacBook-Pro:ch15-01 binil$
```

③ `terraform plan`

```text
Listing 15-10. Terraform plan
(base) binildass-MacBook-Pro:ch15-01 binil$ terraform plan
```

> [!note] Listing 15-10 无输出
> 原书 Listing 15-10 只给了 `terraform plan` 这一行命令，**没有粘贴任何输出**，与第 14 章 Listing 14-12 给出了变量提示输出不同。原因是本章变量都有 `default`（见 Listing 15-4），不再需要交互输入。

④ `terraform apply`

```text
Listing 15-11. Terraform apply
(base) binildass-MacBook-Pro:001-aws-eks-tf binil$ terraform apply
aws_eks_node_group.demo: Creation complete after 2m12s [id=bdca-tf-eks-01:demo]
Apply complete! Resources: 18 added, 0 changed, 0 destroyed.
Outputs:
config_map_aws_auth = <<EOT
apiVersion: v1
kind: ConfigMap
...
EOT
(base) binildass-MacBook-Pro:001-aws-eks-tf binil$
```

> [!tip] 关键数据点
> - EKS node group 创建耗时 **2m12s**，id 形如 `<cluster-name>:<node-group-name>` = `bdca-tf-eks-01:demo`
> - 本次 apply 净新增 **18 个资源**（对比第 14 章 EC2 示例只有 8 个 —— 可见 EKS 的网络 + IAM + 控制面复杂度）
> - apply 结束后 **输出了一个 `config_map_aws_auth` ConfigMap**（`apiVersion: v1` / `kind: ConfigMap`），这正是用于把 worker 节点加入集群的 `aws-auth` ConfigMap

集群成形后，回到 15.2.4 的**第 3、4 步**（配置 kubectl、把 worker 节点加入集群），然后观察节点状态，等它们变为 **Ready**。详见 Appendix F。

#### 15.3 Deploying Containers in AWS EKS（p727）

本例使用 `ch01/ch01-01/` 里那个相对简单的微服务。前提：**已执行第 7 章 Listing 7-41 至 7-43 的命令**，且 **`binildas/product-web` 镜像已在公共 **Docker Hub** 上**。就拿着这个 Docker Hub 镜像部署到 AWS EKS。

> [!note] 原书前置声明
> 本例假定 **kubectl 已针对该 EKS 集群配置好**。

你可能已经注意到，`product-deployment.yaml` 与 `product-service.yaml` 已经放在 EKS terraform 工程根目录 `ch15/ch15-01/` 下了。

```yaml
# Listing 15-12. Product Web Microservice Deployment Description (ch15/ch15-01/product-deployment.yaml)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: product-deployment
  labels:
    app: product
spec:
  replicas: 1
  selector:
    matchLabels:
      app: product
  template:
    metadata:
      labels:
        app: product
    spec:
      containers:
      - name: product
        image: binildas/product-web
        ports:
        - containerPort: 8080
```

```yaml
# Listing 15-13. Product Web Microservice Service Description (ch15/ch15-01/product-service.yaml)
apiVersion: v1
kind: Service
metadata:
  name: product-service-loadbalancer
spec:
  type: LoadBalancer
  selector:
    app: product
  ports:
    - protocol: TCP
      port: 8080
      targetPort: 8080
```

> [!tip] 与第 10 章 Minikube 部署的对比
> 几乎**同一份 YAML**，唯一实质差别是 Service 类型：Minikube 里常用 NodePort（30000-32767 端口段），而云上用 **`type: LoadBalancer`** 让 AWS 直接给你分配一个 **ELB 域名**（见下）。这正是 15.1 所说"标准 Kubernetes 应用完全兼容、可迁移"的实证。

部署 Deployment：

```bash
# Listing 15-14. Deploying a Product Web Microservice Image into EKS (ch15/ch15-01/product-deployment.yaml)
(base) binildass-MBP:ch15-01 binil$ kubectl get pods -l 'app=nginx' -o wide | awk {'print $1" " $3 " " $6'} | column -t
No resources found in default namespace.
(base) binildass-MBP:ch15-01 binil$ kubectl get pods -l 'app=product' -o wide | awk {'print $1" " $3 " " $6'} | column -t
No resources found in default namespace.
(base) binildass-MBP:ch15-01 binil$ kubectl apply -f product-deployment.yaml
deployment.apps/product-deployment created
(base) binildass-MBP:ch15-01 binil$ kubectl get pods -l 'app=product' -o wide | awk {'print $1" " $3 " " $6'} | column -t
NAME                                STATUS             IP
product-deployment-84b9777c5-9kpz8  ContainerCreating  <none>
(base) binildass-MBP:ch15-01 binil$ kubectl get pods -l 'app=product' -o wide | awk {'print $1" " $3 " " $6'} | column -t
NAME                                STATUS   IP
product-deployment-84b9777c5-9kpz8  Running  10.0.0.180
(base) binildass-MBP:ch15-01 binil$
```

> [!note] 这段命令里可复用的技巧
> - `kubectl get pods -l '<label>' -o wide` 按标签过滤
> - 管道 `| awk {'print $1" " $3 " " $6'} | column -t` 只抽出 **NAME / STATUS / IP** 三列并**对齐成表格**，避免 `-o wide` 输出过宽
> - 先**断言**新集群里没有有效 deployment（查 `app=nginx` 与 `app=product` 都是 `No resources found`），再部署 —— 这是很好的"零假设"验证习惯
> - Pod IP `10.0.0.180` 正好落在 Listing 15-5 建的 `10.0.0.0/24` 子网内

Deployment ready 后，再部署 Service 定义：

```bash
# Listing 15-15. Exposing Product Web Microservice Service in EKS (ch15/ch15-01/product-service.yaml)
(base) binildass-MBP:ch15-01 binil$ kubectl get svc
NAME         TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
kubernetes   ClusterIP   172.20.0.1   <none>        443/TCP   11m
(base) binildass-MBP:ch15-01 binil$ kubectl create -f product-service.yaml
service/product-service-loadbalancer created
(base) binildass-MBP:ch15-01 binil$ kubectl get svc
NAME                           TYPE           CLUSTER-IP      EXTERNAL-IP                                                      PORT(S)          AGE
kubernetes                     ClusterIP      172.20.0.1      <none>                                                           443/TCP          12m
product-service-loadbalancer   LoadBalancer   172.20.15.199   a2473f05176a6444bb676cf3927fd363-1434093128.ap-southeast-1.elb.amazonaws.com     8080:32087/TCP   49s
(base) binildass-MBP:ch15-01 binil$
```

> [!tip] 读这张表要抓住的三件事
> 1. `kubernetes` 这个默认 Service 的 ClusterIP 是 `172.20.0.1` —— **EKS 的 Service CIDR 是 172.20.0.0/16**，与 Minikube 常见的 10.96.0.0/12 不同
> 2. `product-service-loadbalancer` 拿到 ClusterIP `172.20.15.199`，**EXTERNAL-IP 是一个 ELB 域名**（AWS 自动创建 ELB 并挂上）
> 3. `8080:32087/TCP` = Service 端口 8080 → 节点上的 **NodePort 32087**（在第 10 章讲的 30000-32767 范围内）

就绪后也可以通过 EKS console 查看（原书作者的地址格式）：

```text
https://ap-southeast-1.console.aws.amazon.com/eks/home?region=ap-southeast-1#/clusters
```

#### 15.4 Testing the Microservice in EKS（p730）

微服务在 AWS Cloud 的 EKS 集群里起来后，用浏览器访问应用 URL（URL 可从 AWS UI console 得到）。

**浏览器测试：**

```text
Listing 15-16. Testing the Service in EKS Using a Browser
http://a2473f05176a6444bb676cf3927fd363-1434093128.ap-southeast-1.elb.amazonaws.com:8080/product.html
```

**cURL 测试：**

```bash
# Listing 15-17. Testing the Service in EKS Using cURL
(base) binildass-MBP:ch15-01 binil$ curl -silent http://a2473f05176a6444bb676cf3927fd363-1434093128.ap-southeast-1.elb.amazonaws.com:8080/product.html | grep title
<title>Bootstrap CRUD Data Table for Database with Modal Form</title>
    .table-title {
    .table-title h2 {
    .table-title .btn-group {
    .table-title .btn {
    .table-title .btn i {
    .table-title .btn span {
    .modal .modal-title {
            <div class="table-title">
                                <td><span ng-bind="p.title"></span></td>
                                            data-toggle="tooltip" title="Edit">&#xE254;</i></a> <a
                                            class="material-icons" data-toggle="tooltip" title="Delete" ng-click="openDeleteForm(p)">&#xE872;</i></a>
                            <h4 class="modal-title">Product Details</h4>
                                <textarea class="form-control" ng-model="product.title" required></textarea>
                            <h4 class="modal-title">Delete Product</h4>
(base) binildass-MBP:ch15-01 binil$
```

> [!note] 这个 grep 结果暴露的前端技术栈
> 命中 `title` 的行里能看到 `ng-bind="p.title"`、`ng-click="openDeleteForm(p)"`、`ng-model="product.title"` —— 说明 `product.html` 用的是 **AngularJS**；UI 皮肤是 **Bootstrap**（`Bootstrap CRUD Data Table ... with Modal Form`）。

> [!warning] 原书的重要提醒（原话）
> "**Do not forget to release the AWS resources once your testing is finished, because unreleased resources might drain your credit card!**"
> 忘记释放 AWS 资源会**刷爆你的信用卡** —— EKS 控制面按小时计费 + 节点 + ELB + EIP，成本远高于第 14 章的单台 t2.micro。

销毁：

```bash
# Listing 15-18. Releasing AWS Resources
(base) binildass-MacBook-Pro:ch15-01 binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/Code/ch15/ch15-01
(base) binildass-MacBook-Pro:ch15-01 binil$ terraform destroy
...
```

#### 15.5 Summary（p732）

> [!abstract] 全书收尾（原书基调）
> "**Every end is a new beginning.**" 你已读到本书末尾，但微服务与云的旅程才刚开始。作者试图**拆解若干架构选择上的两难**，并深挖了许多细节。你从**第 1 章最简单的微服务**出发，到**第 15 章**已经把这个微服务**以容器形式部署到了云上的 EKS**。
> 作者还强调了自己的方法论：**在理论与代码之间取得平衡**，让几乎每个讲到的概念都有动手体验；并指出"框架来了又走、规范持续演进，因为**变化才是唯一不变的**"，但本书讨论的**架构根基**依然有效 —— 这是他 25+ 年 IT 生涯的体会。

---

## Appendix A Using cURL and Postman（p734）

> [!abstract] 附录定位
> **cURL** = 用 URL 语法**收发文件**的命令行工具，支持 HTTP、HTTPS、FTP、FTPS、SCP、SFTP、TFTP、LDAP，本书只关心 **HTTP**。
> **Postman** = 用于构建和使用 API 的 **API 平台**，简化 API 生命周期的每一步。
> 前置：把第 1 章 "Build Your First Java Microservice" 那个 Spring Boot 示例**构建并跑起来**（Spring Data REST 基于内存数据库仓储生成实现，Spring Boot 指挥 Spring MVC 在 `/productsweb` 创建 RESTful 端点）。

覆盖两个概念：① 如何用 cURL 做 HTTP 操作；② 如何用 Postman 做 HTTP 操作。

### A.1 cURL Operations for HTTP（p735）

基本用法就是 `curl` + URL，输出默认打到标准输出（终端）。例：

```bash
curl https://www.apple.com/
```

### A.2 Using HTTP GET to Retrieve an Entity（p735）

```bash
# Listing A-1. cURL HTTP GET
binildass-MacBook-Pro:~ binil$ curl http://localhost:8080/productsweb
[{"productId":"1","name":"Kamsung D3","code":"KAMSUNG-TRIOS","title":"Kamsung Trios 12 inch , black , 12 px ....","price":12000.0},{"productId":"2","name":"Lokia Pomia","code":"LOKIA-POMIA","title":"Lokia 12 inch , white , 14px ....","price":9000.0}]
binildass-MacBook-Pro:~ binil$
```

### A.3 Using HTTP POST to Create an Entity（p736）

```bash
# Listing A-2. cURL HTTP POST
binildass-MacBook-Pro:~ binil$ curl -i -X POST -H "Content-Type:application/json" -d '{"productId":"3","name":"Mapple J-Phone","code":"MAPPLE-J-PHONE","title":"Mapple Smart Phone, black , 20 px ....","price":30000.0}' http://localhost:8080/productsweb
HTTP/1.1 200
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json
Transfer-Encoding: chunked
Date: Wed, 13 Dec 2023 09:02:34 GMT
{"productId":"3","name":"Mapple J-Phone","code":"MAPPLE-J-PHONE","title":"Mapple Smart Phone, black , 20 px ....","price":30000.0}
binildass-MacBook-Pro:~ binil$
```

选项释义：

| 选项 | 含义 |
| --- | --- |
| `-i` | 需要看到**含 header 的响应消息**；新建实体的 URI 也会显示出来 |
| `-X POST` | 表明这是用于**创建新条目**的 POST |
| `-H "Content-Type:application/json"` | 提示内容类型，让应用**期待 payload 是 JSON 对象** |
| `-d '{...}'` | 要发送的数据，本例为 JSON 格式 |

> [!warning] 跨平台复制命令的坑（原书提示）
> 若从 Windows 复制到 Linux/Mac 等平台执行出问题，**直接在终端用键盘敲一遍** —— 智能引号、换行符差异是元凶。

> [!warning] 原书文案口径不一致
> 选项说明里写的是 "The URI of the newly created **person** is also shown." —— 用了 **person（人）**，但本例实体明明是 **product（商品）**。这是从作者另一本 REST 示例（person 实体）沿袭下来的文案残留。

### A.4 Using HTTP PUT to Replace an Entity（p737）

若要**替换整个 group**，用 PUT。服务端可以选择新建一个 group 并丢弃旧的，所以 **ID 可能保持不变**；但客户端应当**依据服务端响应，假定会拿到一个全新的 item**。

> [!note] PUT 的语义要求
> PUT 请求中，客户端**必须总是发送完整资源**，即携带创建新 item 所需的全部数据。

```bash
# Listing A-3. cURL HTTP PUT
binildass-MacBook-Pro:~ binil$ curl -i -X PUT -H "Content-Type:application/json" -d '{"productId":"3", "name":"Giomi-New", "code":"GIOME-KL-NEW", "title":"Giome New 10 inch gold", "price":33000.0}' http://localhost:8080/productsweb/3
HTTP/1.1 200
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json
Transfer-Encoding: chunked
Date: Wed, 13 Dec 2023 09:07:14 GMT
{"productId":"3","name":"Giomi-New","code":"GIOME-KL-NEW","title":"Giome New 10 inch gold","price":33000.0}
binildass-MacBook-Pro:~
```

用 GET 回查（Listing A-4）：

```bash
# Listing A-4. cURL HTTP GET
binildass-MacBook-Pro:~ binil$ curl http://localhost:8080/productsweb
[{"productId":"1","name":"Kamsung D3","code":"KAMSUNG-TRIOS","title":"Kamsung Trios 12 inch , black , 12 px ....","price":12000.0},{"productId":"2","name":"Lokia Pomia","code":"LOKIA-POMIA","title":"Lokia 12 inch , white , 14px ....","price":9000.0},{"productId":"3","name":"Giomi-New","code":"GIOME-KL-NEW","title":"Giome New 10 inch gold","price":33000.0}]
binildass-MacBook-Pro:~ binil$
```

### A.5 Using HTTP PATCH to Modify an Entity（p738）

只想更新**某个属性**（如 price）时用 **PATCH**。像 status 这类属性通常是**适合用白名单限制取值**的好候选；但 Listing A-5 演示的是对 **price** 做 PATCH。

```bash
# Listing A-5. cURL HTTP PATCH
binildass-MacBook-Pro:~ binil$ curl -i -X PATCH -H "Content-Type:application/json" -d '{"productId":"3", "price":33300.0}' http://localhost:8080/productsweb/3
HTTP/1.1 200
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json
Transfer-Encoding: chunked
Date: Wed, 13 Dec 2023 10:32:06 GMT
{"productId":"3","name":"Giomi-New","code":"GIOME-KL-NEW","title":"Giome New 10 inch gold","price":33300.0}
binildass-MacBook-Pro:~ binil$
```

回查（Listing A-6，注意这里查的是**单个实体** `/productsweb/3`）：

```bash
# Listing A-6. cURL HTTP GET
binildass-MacBook-Pro:~ binil$ curl http://localhost:8080/productsweb/3
{"productId":"3","name":"Giomi-New","code":"GIOME-KL-NEW","title":"Giome New 10 inch gold","price":33300.0}
binildass-MacBook-Pro:~ binil$
```

> [!tip] PUT 与 PATCH 的分工（本附录的核心）
> | 动词 | 语义 | 请求体 | 本例效果 |
> | --- | --- | --- | --- |
> | **PUT** | 替换整个资源 | 必须**完整**实体 | name/code/title/price 全部改成新值（Giomi-New / GIOME-KL-NEW / 33000.0） |
> | **PATCH** | 修改单个属性 | **只发要改的字段**（`{"productId":"3","price":33300.0}`） | 只有 price 变为 33300.0，name/title 原样保留 |
>
> 两者的共同点是 **ID 保持不变**，这正是原书所谓 "modifying an entity"。

### A.6 Using HTTP DELETE to Delete an Entity（p740）

```bash
# Listing A-7. cURL HTTP DELETE
binildass-MacBook-Pro:~ binil$ curl -i -X DELETE http://localhost:8080/productsweb/3
HTTP/1.1 204
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Date: Wed, 13 Dec 2023 10:36:07 GMT
binildass-MacBook-Pro:~ binil$
```

> [!tip] 状态码速记
> | 操作 | 本例返回码 |
> | --- | --- |
> | GET / POST / PUT / PATCH | **HTTP/1.1 200**（带 `Content-Type: application/json` + `Transfer-Encoding: chunked`） |
> | DELETE | **HTTP/1.1 204**（无响应体，符合 No Content 语义） |

### A.7 Postman for HTTP Operations（p740）

Postman 是一个用于与 HTTP API 交互的 **Google Chrome app**，提供**友好 GUI** 来构造请求与读取响应，可从 www.getpostman.com/ 获取；截至原书写作时支持 **Mac / Windows / Linux**。

##### A.7.1 Using HTTP GET to Retrieve an Entity with Postman（p740）

> [!info] 建议复习原书图表：第 724 页 - 图 A-1 **HTTP GET using Postman**
> Postman GUI 截图：填入实体资源所在的 URL，方法选择 **GET**，发送请求后在下方看到响应体（产品 JSON 数组）。

##### A.7.2 Using HTTP POST to Create an Entity with Postman（p741）

> [!info] 建议复习原书图表：第 725 页 - 图 A-2 **HTTP POST using Postman**
> Postman GUI 截图：方法选 **POST**，Body 选项卡中指定 **raw** + **JSON** 两种选项承载 payload。

> [!note] 其余动词
> 前面用 cURL 演示的其余 HTTP 操作（PUT / PATCH / DELETE）在 Postman 中**做法类似**，原书不再重复给出。

### A.8 Summary（p743）

cURL 与 Postman 都是**快速与 REST 端点交互、执行基本 HTTP 操作**的优秀且趁手的工具；本书执行示例时会大量使用它们。

---

## Appendix B Using MongoDB（p744）

> [!abstract] 附录定位
> MongoDB **Community 版本**提供灵活的**文档数据模型** + 支持 **ad hoc 查询**，提供强有力的数据访问与分析方式。本附录讲**安装与运行 MongoDB**。
> 覆盖：① 在 macOS 安装 MongoDB；② 在 Windows OS 安装 MongoDB；③ 对 MongoDB server 执行命令。

### B.1 Install MongoDB on the macOS（p744）

##### B.1.1 Downloading and Extracting the MongoDB Tarball（p744）

Community 版 tarball（`.tgz`）下载地址：

```text
https://www.mongodb.com/try/download/community?tck=docs_server
```

在下载页三个下拉框的选择：**Version** = 目标 MongoDB 版本；**Platform** = macOS；**Package** = **tgz**。

> [!info] 建议复习原书图表：第 728 页 - 图 B-1 **Downloading the MongoDB tarball**
> MongoDB 下载页截图，展示 Version / Platform / Package 三个下拉框的取值位置。

```bash
# Listing B-1. Extracting the MongoDB Tarball
binildass-MacBook-Pro:~ binil$ tar -xzf ~/Downloads/mongodb-macos-x86_64-4.2.8.tar -C ~/Applns/mongodb/
binildass-MacBook-Pro:~ binil$ cd ~/Applns/mongodb/
binildass-MacBook-Pro:mongodb binil$ ls
mongodb-macos-x86_64-4.2.8
binildass-MacBook-Pro:mongodb binil$ cd mongodb-macos-x86_64-4.2.8/
binildass-MacBook-Pro:mongodb-macos-x86_64-4.2.8 binil$ ls
LICENSE-Community.txt        THIRD-PARTY-NOTICES
MPL-2                THIRD-PARTY-NOTICES.gotools
README                bin
binildass-MacBook-Pro:mongodb-macos-x86_64-4.2.8 binil$ cd bin/
binildass-MacBook-Pro:bin binil$ ls
```

`bin/` 下的可执行文件清单：

```text
bsondump    mongod      mongofiles    mongorestore    mongotop
install_compass    mongodump    mongoimport    mongos
mongo        mongoexport    mongoreplay    mongostat
```

> [!note] 浏览器自动解压的情况
> 若浏览器在下载时自动解压了，文件会以 **`.tar`** 而非 `.tgz` 结尾。

##### B.1.2 Installing the Tarball（p746）

在 PATH 中的目录（如 `/usr/local/bin`）为这些二进制创建**符号链接**：

```bash
# Listing B-2. Creating Links to MongoDB
binildass-MacBook-Pro:bin binil$ sudo ln -s /Users/binil/Applns/mongodb/mongodb-macos-x86_64-4.2.8/bin/* /usr/local/bin/
Password:
binildass-MacBook-Pro:bin binil$
```

创建数据库与日志目录：

```bash
# Listing B-3. Creating Folders for MongoDB
binildass-MacBook-Pro:bin binil$ mkdir -p /usr/local/var/mongodb
binildass-MacBook-Pro:bin binil$ mkdir -p /usr/local/var/log/mongodb
```

确保运行 `mongod` 的用户账号对这两个目录有**读写权限**。若你就是用当前账号跑 `mongod` 且刚创建这两个目录，通常已经可访问；否则要用 **`chown`** 改属主/属组。

```bash
# Listing B-4. Finding the Current User
binildass-MacBook-Pro:var binil$ whoami
binil
binildass-MacBook-Pro:var binil$

# Listing B-5. Granting Permissions for the MongoDB Folder
binildass-MacBook-Pro:bin binil$ sudo chown binil /usr/local/var/mongodb
Password:
binildass-MacBook-Pro:bin binil$ sudo chown binil /usr/local/var/log/mongodb
binildass-MacBook-Pro:bin binil$
```

##### B.1.3 Running the MongoDB Server（p747）

直接在命令行给两个必需参数启动 `mongod`：

```bash
# Listing B-6. Starting the MongoDB Server
binildass-MacBook-Pro:bin binil$ pwd
/Users/binil/Applns/mongodb/mongodb-macos-x86_64-4.2.8/bin
binildass-MacBook-Pro:bin binil$ mongod --dbpath /usr/local/var/mongodb --logpath /usr/local/var/log/mongodb/mongo.log
```

或者写成脚本复用：

```bash
# Listing B-7. Creating a Shell Script
binildass-MacBook-Pro:mongodb-macos-x86_64-4.2.8 binil$ touch startmongodb.sh
binildass-MacBook-Pro:mongodb-macos-x86_64-4.2.8 binil$ ls
LICENSE-Community.txt        THIRD-PARTY-NOTICES        startmongodb.sh
MPL-2                THIRD-PARTY-NOTICES.gotools
README                bin
binildass-MacBook-Pro:mongodb-macos-x86_64-4.2.8 binil$
```

```bash
# Listing B-8. Editing the Shell Script
mongod --dbpath /usr/local/var/mongodb --logpath /usr/local/var/log/mongodb/mongo.log

# Listing B-9. Starting MongoDB Server Using the Script
binildass-MacBook-Pro:mongodb-macos-x86_64-4.2.8 binil$ sh startmongodb.sh
binildass-MacBook-Pro:var binil$
```

验证是否启动成功：

```bash
# Listing B-10. Verifying the MongoDB Server Running
binildass-MacBook-Pro:var binil$ ps aux | grep -v grep | grep mongod
binil      1091   0.0  0.3  5563288  42432 s001  S+   11:45AM   0:00.75 mongod --dbpath /usr/local/var/mongodb --logpath /usr/local/var/log/mongodb/mongo.log
binil      1090   0.0  0.0  4268636   1124 s001  S+   11:45AM   0:00.01 sh startmongodb.sh
binildass-MacBook-Pro:var binil$
```

> [!tip] `grep -v grep` 的作用
> `ps aux | grep mongod` 会把 **grep 进程自己**也列出来；加一段 `grep -v grep` 先过滤掉含 "grep" 的行，输出才干净。这是命令行查进程的标准写法。

> [!warning] 看不到 mongod 进程怎么办
> 原书提示：**去查 logfile 里的错误信息**。

##### B.1.4 Opening the MongoDB Terminal（p749）

```bash
# Listing B-11. Bringing Up the MongoDB Terminal
binildass-MacBook-Pro:bin binil$ pwd
/Users/binil/Applns/mongodb/mongodb-macos-x86_64-4.2.8/bin
binildass-MacBook-Pro:~ binil$ mongo
MongoDB shell version v4.2.8
connecting to: mongodb://127.0.0.1:27017/?compressors=disabled&gssapiServiceName=mongodb
Implicit session: session { "id" : UUID("08f3204a-ac4e-4cec-8f51-bc0ebc767704") }
MongoDB server version: 4.2.8
...
>
```

### B.2 Install MongoDB on Windows（p750）

MongoDB **5.0 Community Edition** 支持 x86_64 架构上的 **64 位 Windows**。

##### B.2.1 Downloading and Extracting the MongoDB Archive（p750）

ZIP 包下载地址同上；下拉框选择：**Version** = 目标版本；**Platform** = **Windows**；**Package** = **ZIP**。

> [!info] 建议复习原书图表：第 733 页 - 图 B-2 **Downloading the MongoDB ZIP archive**
> MongoDB 下载页截图（Windows 平台 + ZIP 包）。

##### B.2.2 Installing the ZIP Archive（p751）

> [!warning] 原书的路径经验：避开带空格的路径
> 作者**刻意避开**路径中的空格（例如 `Program Files` 里的那个空格），在 Windows 上解到：
> `D:\Applns\mongodb\mongodb-win32-x86_64-windows-5.0.4`

MongoDB server 需要一个 **data 目录**存数据，可从任意目录启动。默认数据目录是**启动 MongoDB 所在驱动器的绝对路径 `\data\db`**：

```bat
REM Listing B-12. Creating Folders for MongoDB
Microsoft Windows [Version 10.0.19041.1348]
(c) Microsoft Corporation. All rights reserved.
C:\Users\A-####.TRV_IBS_INDIA>cd D:\Applns\mongodb\mongodb-win32-x86_64-windows-5.0.4
C:\Users\A-####.TRV_IBS_INDIA>d:
D:\Applns\mongodb\mongodb-win32-x86_64-windows-5.0.4>md data\db
D:\Applns\mongodb\mongodb-win32-x86_64-windows-5.0.4>md data\log
D:\Applns\mongodb\mongodb-win32-x86_64-windows-5.0.4>
```

##### B.2.3 Running the MongoDB Server（p751）

```bat
REM Listing B-13. Starting the MongoDB Server
C:\Users\A-####.TRV_IBS_INDIA>D:\Applns\mongodb\mongodb-win32-x86_64-windows-5.0.4\bin\mongod --dbpath D:\Applns\mongodb\mongodb-win32-x86_64-windows-5.0.4\data\db --logpath D:\Applns\mongodb\mongodb-win32-x86_64-windows-5.0.4\data\log\mongo.log
{"t":{"$date":"2021-11-24T07:13:08.532Z"},"s":"I",  "c":"CONTROL",  "id":20697,   "ctx":"-","msg":"Renamed existing log file","attr":{"oldLogPath":"D:\\Applns\\mongodb\\mongodb-win32-x86_64-windows-5.0.4\\data\\log\\mongo.log","newLogPath":"D:\\Applns\\mongodb\\mongodb-win32-x86_64-windows-5.0.4\\data\\log\\mongo.log.2021-11-24T07-13-08"}}
```

> [!tip] 两个可复用点
> 1. 原书建议把这段代码存成 **`.bat` 脚本**，下次一键启动。
> 2. 日志里 `msg: "Renamed existing log file"` + `newLogPath: mongo.log.2021-11-24T07-13-08` 说明 **mongod 重启时会自动按时间戳轮转旧日志**。

##### B.2.4 Opening the MongoDB Terminal（p752）

```bat
REM Listing B-14. Bringing Up the MongoDB Terminal
C:\Users\A-####.TRV_IBS_INDIA>D:\Applns\mongodb\mongodb-win32-x86_64-windows-5.0.4\bin\mongo
MongoDB shell version v5.0.4
connecting to: mongodb://127.0.0.1:27017/?compressors=disabled&gssapiServiceName=mongodb
Implicit session: session { "id" : UUID("c8f686ba-f644-4a47-a043-ec2489081f79") }
MongoDB server version: 5.0.4
...
>
```

> [!warning] 版本不一致（macOS 4.2.8 vs Windows 5.0.4）
> 本附录 macOS 部分用的是 **MongoDB 4.2.8**，Windows 部分用的是 **5.0.4** —— 两个平台示例版本不同，原书未说明原因。另外 `mongo` shell 在 MongoDB 6.0+ 已被 `mongosh` 取代，本附录写法属于旧版。

### B.3 Run Commands Against the MongoDB Server（p753）

##### B.3.1 Listing Database Names and Collections（p753）

```javascript
// Listing B-15. Listing Database Names and Collections
> show dbs
admin   0.000GB
config  0.000GB
local   0.000GBsee
> db.getName()
test
> show collections
>
```

> [!warning] 语料疑似粘连
> 输出行 `local   0.000GBsee` 中 `0.000GB` 与后面的 `see` 粘连在一起（应为 `local 0.000GB` + 后续文本），属 PDF 抽取/排版问题。
> 另外默认库是 `test`，且 `show collections` 返回空 —— 说明该库下尚无集合。

##### B.3.2 Creating a New Document（p753）

```javascript
// Listing B-16. Creating a New Document in Existing Collection
> db.students.insert({name: "bob", class: 2})
WriteResult({ "nInserted" : 1 })
>
```

> [!note] `_id` 自动生成 + 集合自动创建
> 若文档未指定 `_id` 字段，MongoDB 会**自动加上 `_id`，值为 ObjectId**。同时 `students` 集合**不存在也会被自动创建**（这正是后面 B.3.6 说 "collection that was auto-created earlier" 的原因）。

##### B.3.3 Reading a Document（p754）

```javascript
// Listing B-17. Querying Documents from an Existing Collection
> db.students.find()
{ "_id" : ObjectId("5efedd82e5c023296c347cd0"), "name" : "bob", "class" : 2 }
>
```

对应的 SQL：`SELECT * FROM students`

##### B.3.4 Updating a Document（p754）

```javascript
// Listing B-18. Updating an Existing Document
> db.students.update({"name":"bob"}, {$set:{"class":3}})
WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 1 })
> db.students.find()
{ "_id" : ObjectId("5efedd82e5c023296c347cd0"), "name" : "bob", "class" : 3 }
>
```

> [!tip] `$set` + WriteResult 三字段
> 必须用 **`$set`** 操作符做局部更新（否则在旧版 shell 里会整体替换文档）。
> `WriteResult` 三个字段含义：`nMatched` = 匹配到 1 条；`nUpserted` = 未插入新文档；`nModified` = 实际修改了 1 条。

##### B.3.5 Deleting a Document（p755）

```javascript
// Listing B-19. Deleting an Existing Document
> db.students.remove({"name":"bob"})
WriteResult({ "nRemoved" : 1 })
> db.students.find()
>

// Listing B-20. Deleting All Documents from an Existing Collection
> db.students.remove( { } )
WriteResult({ "nRemoved" : 1 })
> db.students.find()
>
```

> [!warning] Listing B-20 的 `nRemoved` 数值存疑
> Listing B-19 已经把 bob 这条删掉了（`nRemoved : 1`），紧接着 Listing B-20 再 `remove({})` 清空集合，返回的却是 `nRemoved : 1`。此时集合里应当已无文档，期望值更可能是 `0`。这是原书复制终端输出时的不一致（也可能是作者重新插入过文档但未在文中体现）。

##### B.3.6 Dropping a Collection（p755）

```javascript
// Listing B-21. Dropping a Collection
> show collections
students
> db.students.drop()
true
> show collections
>
```

##### B.3.7 Exiting the Mongo Terminal（p756）

```javascript
// Listing B-22. Exiting the Mongo Terminal
> exit
bye
binildass-MacBook-Pro:~ binil$
```

### B.4 Summary（p756）

MongoDB 是**生产级的 NoSQL 数据库**；本附录学会了如何安装、运行并与它交互。本书许多示例会大量使用 [[MongoDB]]。

> [!question] 自测：把 MongoDB 命令映射回 SQL
> | Mongo shell | SQL |
> | --- | --- |
> | `db.students.insert({...})` | `INSERT INTO students ...` |
> | `db.students.find()` | `SELECT * FROM students` |
> | `db.students.update({"name":"bob"}, {$set:{"class":3}})` | `UPDATE students SET class=3 WHERE name='bob'` |
> | `db.students.remove({"name":"bob"})` | `DELETE FROM students WHERE name='bob'` |
> | `db.students.remove({})` | `DELETE FROM students`（清空表，保留集合本身） |
> | `db.students.drop()` | `DROP TABLE students` |

---

## Appendix C Using PostgreSQL（p757）

> [!abstract] 附录定位
> **PostgreSQL** 是**免费开源的关系型数据库管理系统（RDBMS）**，运行于所有主流操作系统，**自 2001 年起就符合 ACID**。本附录讲安装与运行 PostgreSQL。

### C.1 Install PostgreSQL on macOS（p757）

#### C.1.1 Downloading and Extracting the Image（p757）

Community 版可挂载磁盘镜像（`.dmg`）下载地址：

```text
https://www.enterprisedb.com/downloads/postgres-postgresql-downloads
```

> [!info] 建议复习原书图表：第 742 页 - 图 C-1 **Downloading the PostgreSQL image for the Mac**
> EnterpriseDB 下载页截图，选择版本与 macOS 平台。

#### C.1.2 Installing the Image（p759）

安装向导流程（原书给出 11 张截图，依次为）：

| 图号 | 页面 | 说明 |
| --- | --- | --- |
| C-2 | p759（印 743） | Install Wizard 起始页 |
| C-3 | p760（印 744） | 指定**安装路径** |
| C-4 | p761（印 745） | 选择要安装的 **PostgreSQL 组件** |
| C-5 | p762（印 746） | 指定 **data 文件夹**路径 |
| C-6 | p763（印 747） | 设置**数据库管理员密码** |
| C-7 | p764（印 748） | 配置**监听端口** |
| C-8 | p765（印 749） | 配置 **locale** |
| C-9 | p766（印 750） | 安装**汇总确认** |
| C-10 | p767（印 751） | 最终确认（final go ahead） |
| C-11 | p768（印 752） | 安装**进行中** |
| C-12 | p769（印 753） | 安装**完成** |

> [!tip] 双击 dmg 后的交互顺序（原书步骤）
> 导航到 dmg 下载位置 → 双击安装文件 → 得到另一个含两个文件的文件夹 → 双击其中的文件 → 提示选 **Cancel 或 Open**，点 **Open** 继续 → 输入 macOS 密码 → **OK** → 进入安装向导。

最后把 PostgreSQL 的 bin 目录加入 PATH：

```bash
# Listing C-1. Editing the Path Variables
binildass-MacBook-Pro:nginx binil$ sudo nano /etc/paths
```

在文件底部加入 `/Library/PostgreSQL/12/bin`，`Control+X` 退出，按 `Y` 保存。

```bash
# Listing C-2. Viewing the Path Variables
Last login: Fri Aug  7 13:19:35 on ttys003
binildass-MacBook-Pro:~ binil$ echo $PATH
/Users/binil/Library/Python/2.7/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Users/mike/Applns/apache/maven/apache-maven-3.6.2/bin:/usr/local/nginx/sbin:/Library/PostgreSQL/12/bin
binildass-MacBook-Pro:~ binil$
```

> [!warning] 语料中 PATH 的怪异之处
> 这条 `echo $PATH` 输出里出现了 **`/Users/mike/...`**（mike），而终端提示符是 **binil**。显然是作者从别处（或他人机器）复制的输出，与上下文不一致。

接着用 `chown` 改目录属主：

```bash
# Listing C-3. Finding the Current User
binildass-MacBook-Pro:var binil$ whoami
binil
binildass-MacBook-Pro:var binil$

# Listing C-4. Granting Permissions for the PostgreSQL Folder
binildass-MacBook-Pro:local binil$ sudo chown -R binil /Library/PostgreSQL/12/data
Password:
binildass-MacBook-Pro:~ binil$
```

> [!note] `-R` 递归
> 与附录 B 的 MongoDB（`chown` 不带 `-R`）不同，这里对 `/Library/PostgreSQL/12/data` 用了 **`-R`**，因为 PostgreSQL 数据目录层级更深。

#### C.1.3 Starting and Stopping PostgreSQL Server（p771）

```bash
# Listing C-5. Starting the PostgreSQL Server
binildass-MacBook-Pro:~ binil$ pg_ctl -D /Library/PostgreSQL/12/data start
waiting for server to start....2020-08-07 16:41:53.401 IST [1220] LOG:  starting PostgreSQL 12.3 on x86_64-apple-darwin, compiled by Apple LLVM version 6.0 (clang-600.0.54) (based on LLVM 3.5svn), 64-bit
2020-08-07 16:41:53.401 IST [1220] LOG:  listening on IPv6 address "::", port 5432
2020-08-07 16:41:53.401 IST [1220] LOG:  listening on IPv4 address "0.0.0.0", port 5432
2020-08-07 16:41:53.401 IST [1220] LOG:  listening on Unix socket "/tmp/.s.PGSQL.5432"
2020-08-07 16:41:53.408 IST [1220] LOG:  redirecting log output to logging collector process
2020-08-07 16:41:53.408 IST [1220] HINT:  Future log output will appear in directory "log".
 done
server started
binildass-MacBook-Pro:~ binil$
```

```bash
# Listing C-6. Stopping the PostgreSQL Server
binildass-MacBook-Pro:~ binil$ pg_ctl -D /Library/PostgreSQL/12/data stop
waiting for server to shut down.... done
server stopped
binildass-MacBook-Pro:~ binil$
```

> [!tip] 启动日志里值得记住的三行
> - `listening on IPv6 address "::", port 5432` / `listening on IPv4 address "0.0.0.0", port 5432` —— 默认**监听所有地址的 5432**
> - `listening on Unix socket "/tmp/.s.PGSQL.5432"` —— **Unix domain socket** 路径
> - `redirecting log output to logging collector process` + HINT 指向 `log` 目录

#### C.1.4 Interacting Using psql Terminal（p772）

```bash
# Listing C-7. Connecting to the PostgreSQL Server Using psql
Last login: Tue Aug  4 20:28:16 on ttys000
binildass-MBP:~ binil$ /Library/PostgreSQL/12/scripts/runpsql.sh
Server [localhost]:
Database [postgres]:
Port [5432]:
Username [postgres]:
Password for user postgres:
psql (12.3)
Type "help" for help.
postgres=#
```

> [!note] `runpsql.sh` 会逐个交互式询问
> Server / Database / Port / Username 四项都有**默认取值**（localhost / postgres / 5432 / postgres），直接回车即可。登录成功后提示符变为 `postgres=#`。

#### C.1.5 Opening the PostgreSQL Server for Remote Clients（p772）

让 PostgreSQL 接受**远程主机**连接，需做两件事：

① 改 `postgresql.conf`：

```conf
# Listing C-8. Opening the PostgreSQL Server
listen_addresses = 'localhost'
to
listen_addresses = '*'
```

② 在 `pg_hba.conf` 加一行：

```conf
# Listing C-9. More Config for Opening the PostgreSQL Server
host   all    all    192.168.0.0/16    md5
```

两个文件在作者的 Mac 上位于 `/Library/PostgreSQL/12/data/`。作者的客户端与服务器机器 IP 都是 `192.168.x.y` 模式，处于同一网络。

```bash
# Listing C-10. Finding an IP Address on a Mac
(base) binildass-MacBook-Pro:~ binil$ ipconfig getifaddr en0
192.168.8.104
(base) binildass-MacBook-Pro:~ binil$
```

> [!warning] md5 认证方式已过时
> `md5` 是 PostgreSQL 早期的口令认证方式；现代版本推荐 **`scram-sha-256`**（见本附录 Windows 部分 Listing C-12 正是用 `-A scram-sha-256`）。原书 macOS 部分沿用旧写法。

#### C.1.6 Opening PostgreSQL on the Host Machine for Docker Clients（p773）

让**宿主机**上的 PostgreSQL 接受来自**同一宿主上 Docker 容器**的连接，需要在 `pg_hba.conf` 加：

```conf
# Listing C-11. Config for Opening the PostgreSQL Server for Docker Clients
host   all    all    172.17.0.1/16    md5
```

这会允许来自 `172.17.0.1/16` 地址段的连接 —— 该段属于 Docker，运行容器时 Docker 会从这个范围给容器分配 IP。

> [!warning] 这行配置有问题：这不是一个网络地址
> `172.17.0.1/16` 中的 `/16` 掩码对应的**网络号应是 `172.17.0.0`**，写成 `172.17.0.1/16` 属于主机位非零的非法/不规范写法。正确写法应为 **`172.17.0.0/16`**（这也正是 Docker 默认 `docker0` 网桥的网段）。原书此处应为笔误。

### C.2 Install PostgreSQL in Windows OS（p774）

#### C.2.1 Downloading and Extracting the ZIP Archive（p774）

可以下载安装器，也可以下载 ZIP 包**手动安装** —— 原书演示手动安装。下载地址：

```text
https://www.enterprisedb.com/download-postgresql-binaries
```

下拉框选择：Version = 目标版本；Windows 64 位选 **Win x86-64**。

> [!info] 建议复习原书图表：第 759 页 - 图 C-13 **ZIP archive for PostgreSQL installation for Windows**
> EnterpriseDB 二进制下载页截图（Windows x86-64）。

#### C.2.2 Installing the ZIP Archive（p775）

同样**避开路径中含空格**的目录（如 `Program Files`），作者解压到：

```text
D:\Applns\postgresql
```

解压出 `D:\Applns\postgresql\pgsql`，作者将其重命名为（便于用 ZIP 文件名追踪版本）：

```text
D:\Applns\postgresql\postgresql-14.1-1-windows-x64-binaries
```

再创建存放服务器配置（data、user 等）的目录：

```text
D:\Applns\postgresql\postgresql-14.1-1-windows-x64-binaries\pgsql_data
```

用 `initdb.exe` 建立用户、带加密类型的口令与数据库编码。主要参数：

| 参数 | 含义 |
| --- | --- |
| `-U` | 创建名为 **postgres** 的超级用户 |
| `-W` | **提示输入**超级用户口令 |
| `-E` | 以 **UTF-8** 编码创建数据库 |
| `-A` | 启用**口令认证** |

作者输入的口令是 `postgre`。

```bat
REM Listing C-12. Configuring PostgreSQL in Windows
D:\Applns\postgresql\postgresql-14.1-1-windows-x64-binaries\bin>D:\Applns\postgresql\postgresql-14.1-1-windows-x64-binaries\bin\initdb.exe -D D:\Applns\postgresql\postgresql-14.1-1-windows-x64-binaries\pgsql_data -U postgres -W -E UTF8 -A scram-sha-256
The files belonging to this database system will be owned by user "A-4345".
This user must also own the server process.
The database cluster will be initialized with locale "English_Indonesia.1252".
The default text search configuration will be set to "english".
Data page checksums are disabled.
Enter new superuser password:
Enter it again:
fixing permissions on existing directory D:/Applns/postgresql/postgresql-14.1-1-windows-x64-binaries/pgsql_data ... ok
creating subdirectories ... ok
selecting dynamic shared memory implementation ... windows
selecting default max_connections ... 100
selecting default shared_buffers ... 128MB
selecting default time zone ... Asia/Calcutta
creating configuration files ... ok
running bootstrap script ... ok
performing post-bootstrap initialization ... ok
syncing to data to disk ... ok
Success. You can now start the database server using:
"D:\Applns\postgresql\postgresql-14.1-1-windows-x64-binaries\bin\pg_ctl" -D "D:\Applns\postgresql\postgresql-14.1-1-windows-x64-binaries\pgsql_data" -l logfile start
```

> [!tip] initdb 输出里的默认参数值得记
> `max_connections = 100`、`shared_buffers = 128MB`、动态共享内存实现 = **windows**、时区 `Asia/Calcutta`、locale `English_Indonesia.1252`、**Data page checksums are disabled**（生产建议开启）。

#### C.2.3 Starting and Stopping PostgreSQL Server（p777）

```bat
REM Listing C-13. Starting the PostgreSQL Server
D:\Applns\postgresql\postgresql-14.1-1-windows-x64-binaries\bin>D:\Applns\postgresql\postgresql-14.1-1-windows-x64-binaries\bin\pg_ctl.exe -D D:\Applns\postgresql\postgresql-14.1-1-windows-x64-binaries\pgsql-data -l D:\Applns\postgresql\postgresql-14.1-1-windows-x64-binaries\pgsql-log\logfile start
waiting for server to start..... done
server started
D:\Applns\postgresql\postgresql-14.1-1-windows-x64-binaries\bin>
```

```bat
REM Listing C-14. Stopping the PostgreSQL Server
D:\Applns\postgresql\postgresql-14.1-1-windows-x64-binaries\bin>D:\Applns\postgresql\postgresql-14.1-1-windows-x64-binaries\bin\pg_ctl.exe -D D:\Applns\postgresql\postgresql-14.1-1-windows-x64-binaries\pgsql-data stop
waiting for server to shut down.... done
server stopped
D:\Applns\postgresql\postgresql-14.1-1-windows-x64-binaries\bin>
```

> [!warning] 目录名前后不一致（原书笔误）
> 前面用 `initdb.exe -D ...\pgsql_data`（**下划线**）创建数据目录，但这里 `pg_ctl -D` 用的却是 **`pgsql-data`（连字符）**。两者不是同一个目录，照抄会失败。
> 另外 `-l ...\pgsql-log\logfile` 指向的 `pgsql-log` 目录在文中**从未创建过**。

#### C.2.4 Interacting Using the psql Terminal（p778）

```bat
REM Listing C-15. Connecting to the PostgreSQL Server Using psql
C:\Users\USER>D:\Applns\postgresql\postgresql-14.1-1-windows-x64-binaries\bin\psql -U postgres
Password for user postgres:
psql (14.1)
WARNING: Console code page (437) differs from Windows code page (1252)
         8-bit characters might not work correctly. See psql reference
         page "Notes for Windows users" for details.
Type "help" for help.
postgres=#
```

> [!note] Windows 上常见的代码页告警
> `Console code page (437) differs from Windows code page (1252)` 是 psql 在 Windows 上的经典提示，意味着**8 位字符可能显示不正确**。处理办法通常是先执行 `chcp 1252` 再连接。

### C.3 Create a Database Using pgAdmin（p779）

pgAdmin 是一个**基于 Web 的 GUI 工具**，可用于与本地及远程的 Postgres 数据库会话交互。本节用 pgAdmin 创建新数据库。

| 图号 | 页面 | 内容 |
| --- | --- | --- |
| C-14 | p779（印 763） | pgAdmin 主界面 |
| C-15 | p780（印 764） | 输入登录凭据 |
| C-16 | p780（印 764） | 创建数据库 |
| C-17 | p781（印 765） | 创建 **productdb** 数据库 |
| C-18 | p782（印 766） | 在 productdb 中查找表 |
| C-19 | p783（印 767） | Query Table 界面 |
| C-20 | p784（印 768） | 查看表中数据 |

> [!info] 建议复习原书图表：第 765 页 - 图 C-17 **Creating a productdb database using the pgAdmin screen**
> 在 pgAdmin 的 Create-Database 对话框里填数据库名（`productdb`），其余选项保持默认，点 **Save** 即可 —— 这是全书示例使用的库名。

> [!note] 原书提示的替代路径
> 也可以用下一节讲的**终端命令**来创建新表；建好表后即可插入数据。

### C.4 Run Command Against PostgreSQL Using psql（p784）

#### C.4.1 Help and Listing Databases（p785）

```sql
-- Listing C-16. Connecting to the PostgreSQL Server Using psql
postgres=# help
You are using psql, the command-line interface to PostgreSQL.
Type:  \copyright for distribution terms
       \h for help with SQL commands
       \? for help with psql commands
       \g or terminate with semicolon to execute query
       \q to quit
To list all databases use command: \list or \l
postgres=# \list
                             List of databases
   Name    | Owner   |Encod |Collate |Ctype |Access privilege
-----------+---------+------+--------+------+----------------
 postgres  |postgres |UTF8  |C       |C     |
 template0 |postgres |UTF8  |C       |C     | =c/postgres +
 template1 |postgres |UTF8  |C       |C     | =c/postgres +
(3 rows)
To know which database you are currently connected:
postgres=# SELECT current_database();
 current_database
------------------
 postgres
(1 row)
postgres=# \connect productdb
To connect to a different database:
postgres=# \connect productdb
You are now connected to database "productdb" as user "postgres".
productdb=# SELECT current_database();
 current_database
------------------
 productdb
(1 row)
productdb=#
```

> [!warning] Listing C-16 里 `\connect productdb` 被重复了一遍
> 输出中 `postgres=# \connect productdb` 连续出现两次（中间夹着一句说明文字 "To connect to a different database:"），明显是作者把"说明 + 命令 + 输出"复制重复了。实际只需执行一次 `\connect productdb`。

> [!tip] psql 元命令速查（从上表提取）
> | 元命令 | 作用 |
> | --- | --- |
> | `\copyright` | 发行条款 |
> | `\h` | SQL 命令帮助 |
> | `\?` | psql 命令帮助 |
> | `\g` / `;` | 执行查询 |
> | `\q` | 退出 |
> | `\list` / `\l` | 列出所有数据库 |
> | `\connect <db>` | 切换数据库 |
> | `\dt` | 列出当前库的表 |
> | `\d <table>` | 描述表结构 |

#### C.4.2 Creating a New Table（p786）

```sql
-- Listing C-17. Creating a Table Using psql
postgres=# DROP TABLE IF EXISTS links;
DROP TABLE
postgres=# CREATE TABLE links (id SERIAL PRIMARY KEY, url VARCHAR(255) NOT NULL,                name VARCHAR(255) NOT NULL, description VARCHAR (255),       last_update DATE);
CREATE TABLE
postgres=#
```

> [!tip] `SERIAL PRIMARY KEY`
> `id SERIAL PRIMARY KEY` 会自动创建序列并用 `nextval()` 作为默认值 —— 这与 C.4.4 里 `product` 表 `\d` 显示的 `nextval('pr...` 是同一个机制。

#### C.4.3 Listing Existing Tables（p786）

```sql
-- Listing C-18. List Existing Tables Using psql
postgres=# \dt
        List of relations
 Schema | Name  | Type  |  Owner
--------+-------+-------+----------
 public | links | table | postgres
(1 row)
postgres=#
```

#### C.4.4 Describing the Structure of an Existing Table（p787）

```sql
-- Listing C-19. Describing Table Schema Using psql
productdb-# \d product
                  Table "public.product"
  Column  |         Type          |Nullable | Default
----------+---------------------+---------+------------
 productid|bigint                 |not null | nextval('pr
 prodname |character varying(30)|         |
 code     |character varying(30)|         |
 title    |character varying(60)|         |
 price    |double precision     |         |
Indexes:
    "product_pk" PRIMARY KEY, btree (productid)
productdb=#
```

> [!warning] 提示符异常 + 输出被截断
> 1. 提示符是 **`productdb-#`**（中间是 `-`），在 psql 中 `-` 表示**命令未结束、处于续行状态**；正常的空闲提示符应是 `productdb=#`。这里显然是作者复制时的瑕疵。
> 2. `nextval('pr` 后面的序列名被**截断**了（应为类似 `nextval('product_productid_seq'::regclass)`）。
> 3. 列名 `productid` / `prodname` 全小写无下划线，与全书 Java 侧的 `productId` / `prodName` 命名风格不同 —— 这是 PostgreSQL 默认把未加引号的标识符**折叠为小写**所致。

#### C.4.5 Inserting a Row into a Table（p788）

```sql
-- Listing C-20. Inserting a Row into a Table Using psql
postgres=# INSERT INTO links (url, name)               VALUES('https://www.test.com',Test');
INSERT 0 1
postgres=# select * from links;
id |         url           |name | description |last_update
---+----------------------+-------------------+-----------
 1 | https://www.test.com |Test |             |
(1 row)
postgres=#
```

> [!warning] SQL 语法错误：缺少左单引号
> `VALUES('https://www.test.com',Test')` 中 `Test` **少了开头的单引号**，正确应为 `VALUES('https://www.test.com','Test')`。这是原书录入错误。

#### C.4.6 Reading Data from the Table（p788）

```sql
-- Listing C-21. Reading Full Data from Tables Using psql
productdb=# select * from product;
 productid |  prodname   | code    |    title           | price
-----------+-------------+---------------+------------------
         1 | Kamsung D3  | KAMSUNG | Kamsung Trios 12 in..
         2 | Lokia Pomia | LOKIA   | Lokia 12 inch..
(2 rows)

-- Listing C-22. Reading Select Column Data from Tables Using psql
productdb=# select productid, prodname, code from product;
 productid |  prodname   |     code
-----------+-------------+---------------
         1 | Kamsung D3  | KAMSUNG-TRIOS
         2 | Lokia Pomia | LOKIA-POMIA
(2 rows)
productdb=#
```

> [!note] 两张表的 code 值不同
> Listing C-21 里 `code` 显示的是 **`KAMSUNG` / `LOKIA`**（列宽被截断），而 Listing C-22 只选三列时显示完整值 **`KAMSUNG-TRIOS` / `LOKIA-POMIA`**。这不是数据变了，而是 psql 按列宽截断显示。

#### C.4.7 Updating a Table（p789）

```sql
-- Listing C-23. Updating Select Column Data in Tables Using psql
productdb=# update product set price=9009 where productid=2;
UPDATE 1
productdb=# select * from product;
 productid |  prodname   |  code   |  title        | price
-----------+-------------+---------+---------------+-----
         1 | Kamsung D3  | KAMSUNG | Kamsung Tr..  | 12000
         2 | Lokia Pomia | LOKIA   | Lokia 1.      |  9009
(2 rows)
productdb=#
```

#### C.4.8 Deleting Rows from a Table（p789）

```sql
-- Listing C-24. Updating Select Row Data from Tables Using psql
productdb=# delete from product where productid=2;
DELETE 1
 productid |  prodname   |  code   |  title        | price
-----------+-------------+---------+---------------+-----
        1  | Kamsung D3  | KAMSUNG | Kamsung Tr..  | 12000
(1 row)
postgres=#
```

> [!warning] Listing C-24 的标题写错了
> 标题是 "**Updating** Select Row Data"，但命令是 **`delete from product where productid=2`**，返回 `DELETE 1` —— 应为 "**Deleting** Rows from a Table"。另外这段输出在 `DELETE 1` 之后直接跟了结果表格（正常情况下 psql 不会自动回显表内容），且结尾提示符变回 `postgres=#`，与开头的 `productdb=#` 不一致。

#### C.4.9 Dropping a Table（p790）

```sql
-- Listing C-25. Drop an Existing Table Using psql
postgres=# DROP TABLE IF EXISTS links;
DROP TABLE
postgres=#
```

#### C.4.10 Exiting the psql Terminal（p790）

```sql
-- Listing C-26. Drop an Existing Table Using psql
postgres=# \q
logout
Saving session...
...copying shared history...
...saving history...truncating history files...
...completed.
Deleting expired sessions...342 completed.
[Process completed]
```

> [!warning] Listing C-26 的标题沿用了上一条
> 标题写成 "Drop an Existing Table Using psql"，与 Listing C-25 完全重复，但内容其实是 **`\q` 退出 psql**。正确标题应是 "Exiting the psql Terminal"。

### C.5 Summary（p791）

PostgreSQL 是**生产级 SQL 数据库**；本附录学会了安装、运行并与 PostgreSQL 数据库交互。本书许多示例会大量使用 **PostgreSQL**。

---

## Appendix D Using Kafka（p792）

> [!abstract] 附录定位
> Apache [[Kafka]] 是一个**分布式消息系统**，由服务器与客户端组成，通过**高性能 TCP 网络协议**通信。可部署于**裸金属硬件、虚拟机、容器**，以及**本地与云环境**。本附录讲解如何安装 Kafka 并在笔记本电脑上操作，还包含**在容器环境中操作 Kafka** 的示例。

覆盖四个概念：① 下载并安装 Kafka；② 启动与停止 Kafka Broker；③ 创建 Kafka Topic；④ 对 Kafka Topic 做各种操作。

### D.1 Installing Kafka（p792）

在 Mac 与 Windows 上安装**大体相似**。

#### D.1.1 Downloading and Extracting the Image（p792）

下载页：

```text
https://kafka.apache.org/downloads
```

当前归档包地址：

```text
https://downloads.apache.org/kafka/3.6.1/kafka_2.12-3.6.1.tgz
```

> [!info] 建议复习原书图表：第 778 页 - 图 D-1 **Downloading Kafka**
> Kafka 官方下载页截图，展示 Binary downloads 各版本与 Scala 版本组合（如 `kafka_2.12-3.6.1.tgz` / `kafka_2.13-3.6.1.tgz`）。

```bash
# Listing D-1. Extracting the Kafka Tar File
binildass-MacBook-Pro:~ binil$ tar -xzf kafka_2.13-3.0.0.tgz
binildass-MacBook-Pro:~ binil$ cd kafka_2.13-3.0.0
```

> [!warning] 本附录的版本号前后不一致（至少三处）
> 1. 下载 URL 给的是 **3.6.1**（Scala 2.12）
> 2. Listing D-1 解压的是 **kafka_2.13-3.0.0.tgz**（Kafka 3.0.0 / Scala 2.13）
> 3. 后续所有启停与运维命令的路径却是 **kafka_2.13-2.5.0**（Kafka 2.5.0）
> 三者互不相同，原书未加说明。复习时请以"命令形态"为准，版本号忽略。
> 另外：**Kafka 2.5.0 / 3.0.0 依赖 [[Zookeeper]]**，而 3.6.1 已支持 **KRaft 模式**（可不依赖 Zookeeper）。本附录的启停流程（先起 Zookeeper 再起 Broker）属于旧模式。

### D.2 Starting and Stopping Kafka Broker（p794）

**第 1 步：启动 Zookeeper**

```bash
# Listing D-2. Starting zookeeper
binildass-MacBook-Pro:~ binil$ cd /Users/binil/Applns/apache/kafka/kafka_2.13-2.5.0/bin
binildass-MacBook-Pro:bin binil$ pwd
/Users/binil/Applns/apache/kafka/kafka_2.13-2.5.0/bin
binildass-MacBook-Pro:bin binil$ sh ./zookeeper-server-start.sh /Users/binil/Applns/apache/kafka/kafka_2.13-2.5.0/config/zookeeper.properties
```

**第 2 步：另开一个命令提示符，启动 Kafka Broker**

```bash
# Listing D-3. Starting Kafka Broker
binildass-MacBook-Pro:bin binil$ sh ./kafka-server-start.sh /Users/binil/Applns/apache/kafka/kafka_2.13-2.5.0/config/server.properties
```

**停止顺序**：先终止 Kafka server，再停止 Zookeeper。

```bash
# Listing D-4. Stopping Kafka Broker and Zookeeper
binildass-MacBook-Pro:~ binil$ cd /Users/binil/Applns/apache/kafka/kafka_2.13-2.5.0/bin
binildass-MacBook-Pro:bin binil$ pwd
/Users/binil/Applns/apache/kafka/kafka_2.13-2.5.0/bin
binildass-MacBook-Pro:bin binil$ sh ./kafka-server-stop.sh
binildass-MacBook-Pro:bin binil$ sh ./zookeeper-server-stop.sh
```

> [!tip] 启动与停止顺序相反
> 启动：**Zookeeper → Kafka Broker**；停止：**Kafka Broker → Zookeeper**。这与"依赖先起、依赖后停"的通用原则一致。

### D.3 Run Commands Against Kafka Broker（p795）

#### D.3.1 Creating a Topic（p795）

Kafka 让你跨多台机器**读、写、存储和处理 event**（文档中也称 record 或 message）。**写 event 之前必须先创建 topic**。

另开一个终端会话，进入 kafka bin 目录后执行：

```bash
# Listing D-5. Creating a Kafka Topic
binildass-MacBook-Pro:bin binil$ sh ./kafka-topics.sh --create --bootstrap-server localhost:9092 --replication-factor 1 --partitions 1 --topic test
```

> [!tip] 原书的类比
> 可以把 **topic 看成文件系统里的一个文件夹**，把 **event 看成该文件夹里的文件**。

#### D.3.2 Viewing a Topic（p796）

```bash
# Listing D-6. View All Kafka Topics
binildass-MacBook-Pro:bin binil$ sh ./kafka-topics.sh --zookeeper localhost:2181 --list
__consumer_offsets
test
binildass-MacBook-Pro:bin binil$
```

```bash
# Listing D-7. View a Particular Kafka Topic
binildass-MacBook-Pro:bin binil$ sh ./kafka-topics.sh --zookeeper localhost:2181 --describe --topic test
Topic: test      PartitionCount: 1      ReplicationFactor: 1      Configs:
Topic: test      Partition: 0 Leader: 0 Replicas: 0           Isr: 0
binildass-MacBook-Pro:bin binil$
```

> [!tip] `--describe` 输出怎么读
> - `PartitionCount: 1` —— 该 topic 只有 **1 个分区**
> - `ReplicationFactor: 1` —— **副本因子 1**（无冗余，broker 挂了就没了）
> - `Partition: 0  Leader: 0  Replicas: 0  Isr: 0` —— 分区 0 的 leader 在 broker 0，副本在 broker 0，**ISR（In-Sync Replicas）** 也是 0
>
> 这恰好呼应第 5/6 章关于**分区数与消费者数关系**的讨论：分区数为 1 时，同一消费者组内**只能有 1 个消费者有效消费**。

> [!warning] 同一命令用了两套不同的连接参数
> Listing D-5（创建 topic）用 **`--bootstrap-server localhost:9092`**，而 Listing D-6 / D-7 / D-10 却用 **`--zookeeper localhost:2181`**。`--zookeeper` 是**已废弃**的旧用法，现代 Kafka CLI 统一用 `--bootstrap-server`。原书混用了两种方式。

#### D.3.3 Reading Events from a Topic（p796）

```bash
# Listing D-8. Reading Events from a Kafka Topic
binildass-MacBook-Pro:bin binil$ sh ./kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic test --from-beginning
binildass-MacBook-Pro:bin binil$
```

> [!note] `--from-beginning` 的作用
> 加上它可消费该 topic 中**所有历史消息以及未来消息**；不加则只消费**启动之后**到达的消息。

#### D.3.4 Publishing Events to a Topic（p797）

生产者通过网络与 broker 通信来写 event。event 一旦被接收，broker 会以**持久且容错**的方式保存，保存多久由你决定 —— **甚至可以永久保存**。

```bash
# Listing D-9. Publishing Events to a Kafka Topic
binildass-MacBook-Pro:bin binil$ sh ./kafka-console-producer.sh --bootstrap-server localhost:9092 --topic test
binildass-MacBook-Pro:bin binil$ Type Message Here and hit Enter
```

> [!tip] 交互式用法
> 生产者启动后，直接在控制台**打字并按回车**即可把消息发往 Kafka 集群；消息进入 `test` topic 后，任何正在监听的消费者都能拿到。

#### D.3.5 Deleting a Topic（p798）

```bash
# Listing D-10. Deleting a Kafka Topic
binildass-MacBook-Pro:bin binil$ sh ./kafka-topics.sh --zookeeper localhost:2181 --topic test --delete
Topic test is marked for deletion.
Note: This will have no impact if delete.topic.enable is not set to true.
binildass-MacBook-Pro:bin binil$
```

> [!warning] 删除是否真的生效取决于 Broker 配置
> 输出明确提示：**若 `delete.topic.enable` 未设为 `true`，删除将没有任何效果**（只是"标记为删除"）。这是运维中常见的"删了但还在"的根源。

### D.4 Summary（p798）

Kafka 以**分布式、高可扩展、弹性、容错且安全**的方式提供 **发布-订阅、事件存储、流处理** 三大能力；可部署在裸金属、虚拟机、容器，以及本地与云端。你可以用**本地 Kafka Broker 安装**来运行本书许多示例。

> [!question] 自测：本附录 5 条脚本分别对应什么？
> | 脚本 | 作用 | 关键参数 |
> | --- | --- | --- |
> | `zookeeper-server-start.sh` | 启 Zookeeper | `config/zookeeper.properties` |
> | `kafka-server-start.sh` | 启 Broker | `config/server.properties` |
> | `kafka-topics.sh` | 建/查/删 topic | `--create` / `--list` / `--describe` / `--delete` |
> | `kafka-console-consumer.sh` | 消费 | `--topic` + `--from-beginning` |
> | `kafka-console-producer.sh` | 生产 | `--topic`，然后交互输入 |

---

## Appendix E Container Tools（p799）

> [!abstract] 附录定位与作者的"反 Docker Desktop"立场
> 作者原本一直用 **Docker Desktop**（提供容器环境 + UI 管理工具）。**当 Docker 改变了 Docker Desktop 的授权（licensing）后，他卸载了 Docker Desktop**，改用一套轻量方案在本机跑 Docker。本附录就是这套方案。
> 覆盖五个概念：① Intel Mac 上装 Docker；② Apple Silicon Mac 上装 Docker；③ 安装 **Minikube**；④ 用 **kubectl** 做各种操作；⑤ 安装 **Helm**。
> 说明：本附录以 **Mac** 为例，其它 OS 可参照相应步骤。

### E.1 Docker Env for Intel based Mac（p799）

假设你用 **homebrew** 作为 Mac 的包管理器。

#### E.1.1 Uninstalling the Existing Docker Desktop（p800）

```bash
# Listing E-1. Uninstalling Docker
(base) binildass-MacBook-Pro:~ binil$ pwd
/Users/binil
(base) binildass-MacBook-Pro:~ binil$ brew uninstall docker
Warning: Treating docker as a formula. For the cask, use homebrew/cask/docker
Uninstalling /usr/local/Cellar/docker/20.10.10... (12 files, 56.8MB)
(base) binildass-MacBook-Pro:~ binil$
```

> [!note] 这条命令会一并清掉什么
> **HyperKit**、**Docker Daemon**（用于构建镜像）、**Docker CLI**（与 Daemon 交互）、以及任何 Kubernetes 集群与 kubectl 二进制（除非你是单独部署的 kubectl）。

#### E.1.2 Installing HyperKit（p800）

HyperKit 是 macOS 上的**开源 hypervisor**，针对**轻量虚拟机与容器部署**做了优化。若装过 Docker Desktop 就已有 HyperKit；若刚卸载了，则需用 brew 重装。

```bash
# Listing E-2. Installing HyperKit
(base) binildass-MacBook-Pro:~ binil$ brew install hyperkit
Running 'brew update --preinstall'...
==> Auto-updated Homebrew!
Updated 4 taps (hashicorp/tap, homebrew/core, homebrew/cask and aws/tap).
==> New Formulae
...
Warning: hyperkit 0.20200908 is already installed and up-to-date.
To reinstall 0.20200908, run:
  brew reinstall hyperkit
(base) binildass-MacBook-Pro:~ binil$
```

```bash
# Listing E-3. Verifying HyperKit Installation
(base) binildass-MacBook-Pro:~ binil$ hyperkit -v
hyperkit: 0.20200908
Homepage: https://github.com/docker/hyperkit
License: BSD
(base) binildass-MacBook-Pro:~ binil$
```

#### E.1.3 Installing Docker CLI（p802）

> [!tip] 卸载的是 Docker Desktop，不是 Docker 本身
> Docker 本身仍是**开源容器管理工具**；只要你还有一堆 Dockerfile 要处理，就需要 **Docker CLI** 来与 Docker Daemon 交互。

```bash
# Listing E-4. Installing Docker CLI
(base) binildass-MacBook-Pro:~ binil$ brew install docker
Warning: Treating docker as a formula. For the cask, use homebrew/cask/docker
...
==> Downloading https://storage.googleapis.com/golang/go1.16.darwin-amd64.tar.gz
Already downloaded: /Users/binil/Library/Caches/Homebrew/downloads/c50278859eacb3397c41a3baef31fd7b40fa2c5f08912812051bb36f777c3b7c--go1.16.darwin-amd64.tar.gz
==> Downloading https://go.dev/dl/go1.18.2.src.tar.gz
==> Downloading from https://dl.google.com/go/go1.18.2.src.tar.gz
...
==> Installing docker
==> go build -ldflags=-X "github.com/docker/cli/cli/version.BuildTime=2022-05-11T16:22:17Z" -X github.com/doc
...
==> Caveats
Bash completion has been installed to:
  /usr/local/etc/bash_completion.d
==> Summary
  /usr/local/Cellar/docker/20.10.16: 12 files, 55.9MB, built in 35 seconds
==> 'brew cleanup' has not been run in the last 30 days, running now...
Disable this behaviour by setting HOMEBREW_NO_INSTALL_CLEANUP.
Hide these hints with HOMEBREW_NO_ENV_HINTS (see 'man brew').
Removing: /Users/binil/Library/Caches/Homebrew/docker-compose--2.3.3.tar.gz... (263.8KB)
Removing: /usr/local/Cellar/go/1.17.8... (10,831 files, 566MB)
Removing: /Users/binil/Library/Caches/Homebrew/go--1.17.8.tar.gz... (21.2MB)
Removing: /usr/local/Cellar/go-md2man/2.0.1... (6 files, 2.2MB)
Removing: /usr/local/Caches/Homebrew/go_mod_cache... (72 files, 552.8KB)
Removing: /usr/local/Caches/Homebrew/go_cache... (4,310 files, 510.1MB)
Removing: /Users/binil/Library/Logs/Homebrew/docker-compose... (2 files, 7.0KB)
Error: Permission denied @ apply2files - /usr/local/lib/docker/cli-plugins
(base) binildass-MacBook-Pro:~ binil$
```

> [!warning] 千万不要执行这条
> ```bash
> brew install --cask docker
> ```
> 它会**装回 Docker Desktop**，让你回到起点。

Listing E-4 只装 **Docker CLI**，**不装 Docker Daemon（dockerd）** —— Daemon 稍后由 Minikube 提供。此刻先验证一下：

```bash
# Listing E-5. Verifying Docker
(base) binildass-MacBook-Pro:~ binil$ docker info
Client:
 Context:    default
 Debug Mode: false
Server:
ERROR: Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?
errors pretty printing info
(base) binildass-MacBook-Pro:~ binil$
```

> [!note] 这个报错是**预期内**的
> 此时只有 CLI、没有 Daemon，所以 `Server:` 段报 `Cannot connect to the Docker daemon at unix:///var/run/docker.sock`。这正是"CLI 与 Daemon 分离"的直观体现。

> [!warning] brew 输出末尾的 `Error: Permission denied @ apply2files - /usr/local/lib/docker/cli-plugins`
> 这个错误在 Listing E-4 / E-6 / E-7 / E-12 的 brew 输出中**反复出现**，说明作者机器上 `/usr/local/lib/docker/cli-plugins` 目录权限有问题（典型原因是残留的 Docker Desktop 目录属主不对）。它不影响主体安装，但会导致 **docker CLI 插件（如 compose 插件）装不上**。

#### E.1.4 Container Orchestration（p804）

容器编排帮助你 **provision、deploy、scale 和管理**容器化应用（包括部署进 Docker Container 的那些），而无需操心底层基础设施。只要哪里有容器，编排就能帮你**自动化容器的生命周期管理**。本节覆盖运行本书示例所需的最小编排工具集。

### E.2 Installing kubectl（p805）

kubectl 是 **Kubernetes 命令行工具**，可对 Kubernetes 集群执行命令：部署应用、检查与管理集群资源、查看日志。

```bash
# Listing E-6. Installing kubectl
(base) binildass-MacBook-Pro:~ binil$ brew install kubectl
kubernetes-cli 1.22.3 is already installed but outdated (so it will be upgraded).
==> Downloading https://ftp.gnu.org/gnu/bash/bash-5.1-patches/bash51-001
...
HEAD is now at 4ce5a895401 Release commit for Kubernetes v1.24.0
==> Upgrading kubectl
  1.22.3 -> 1.24.0
...
  /usr/local/Cellar/coreutils/9.1: 566 files, 19.6MB, built in 1 minute 55 seconds
==> Installing kubernetes-cli
==> make WHAT=cmd/kubectl
==> hack/update-generated-docs.sh
==> Caveats
Bash completion has been installed to:
  /usr/local/etc/bash_completion.d
==> Summary
  /usr/local/Cellar/kubernetes-cli/1.24.0: 228 files, 56.3MB, built in 4 minutes 7 seconds
...
(base) binildass-MacBook-Pro:~ binil$
```

> [!note] 版本升级路径
> `kubernetes-cli 1.22.3 → 1.24.0`。注意 brew 是从**源码编译**（`make WHAT=cmd/kubectl`），所以耗时较长（4 分 7 秒）。

### E.3 Installing Minikube（p806）

**Minikube** 让你在本地运行 Kubernetes —— 在你的个人电脑（Windows / macOS / Linux）上跑一个**单节点 Kubernetes 集群**，可用于试用 Kubernetes 或日常开发。

> [!tip] 关键洞见：Minikube 顺带给了你 Docker Daemon
> 在上一步部署好 HyperKit 之后，就可以部署 Minikube。**在搭建 Minikube 的过程中，你会同时得到一个 Docker Daemon**，而这个 Daemon 对**所有本地测试用途已经足够**。这就是"卸载 Docker Desktop 后仍能构建镜像"的答案。

```bash
# Listing E-7. Installing Minikube
(base) binildass-MacBook-Pro:~ binil$ brew install minikube
Running 'brew update --preinstall'...
minikube 1.24.0 is already installed but outdated (so it will be upgraded).
...
==> Cloning https://github.com/kubernetes/minikube.git
Cloning into '/Users/binil/Library/Caches/Homebrew/minikube--git'...
==> Checking out tag v1.25.2
HEAD is now at 362d5fdc0 Merge pull request #13668 from sharifelgamal/v1.25.2
...
==> Installing minikube
==> make
==> Caveats
Bash completion has been installed to:
  /usr/local/etc/bash_completion.d
==> Summary
  /usr/local/Cellar/minikube/1.25.2: 9 files, 70.2MB, built in 1 minute 50 seconds
...
(base) binildass-MacBook-Pro:~ binil$
```

### E.4 Configuring Minikube（p808）

Kubernetes 可以部署在 **VM、容器或直接裸机**上。本例在 Mac（作者机器为 2.8 GHz Quad-Core Intel Core i7）上用 **HyperKit driver**；若你用的是 **M1 处理器**，则可能需要改用 **Podman driver**。

| 配置项 | 写法 | 说明 |
| --- | --- | --- |
| driver | `--driver=hyperkit` | Mac 上用 HyperKit；M1 可用 Podman |
| container runtime | `--container-runtime=docker` | 可选 docker / containerd / cri-o；**想让 Docker Daemon 能构建镜像就选 docker** |
| 全局 CPU / 内存 | `minikube config set cpus 6` / `minikube config set memory 12g` | 持久化配置 |
| 启动时指定 | `--cpus 4` / `--memory 8192` | 一次性参数 |

> [!tip] 为什么强调 CPU / 内存
> 原书特别提示：以前这些是在 Docker Desktop 里设的；现在**建议显式设置正确的 CPU 与内存上限，尤其当你打算跑很多 pod 时**。

### E.5 Starting Minikube（p809）

```bash
minikube start --kubernetes-version=v1.25.2 --driver=hyperkit --container-runtime=docker
```

`--kubernetes-version` 用于部署**特定 Kubernetes 版本**；省略则部署最新版。

```bash
# Listing E-8. Starting Minikube
(base) binildass-MacBook-Pro:~ binil$ minikube start
  minikube v1.25.2 on Darwin 12.4
  Automatically selected the hyperkit driver. Other choices: virtualbox, ssh
  Downloading driver docker-machine-driver-hyperkit:
    > docker-machine-driver-hyper...: 65 B / 65 B [----------] 100.00% ? p/s 0s
    > docker-machine-driver-hyper...: 8.35 MiB / 8.35 MiB  100.00% 2.37 MiB p/s
  The 'hyperkit' driver requires elevated permissions. The following commands will be executed:
    $ sudo chown root:wheel /Users/binil/.minikube/bin/docker-machine-driver-hyperkit
    $ sudo chmod u+s /Users/binil/.minikube/bin/docker-machine-driver-hyperkit
  Downloading VM boot image ...
    > minikube-v1.25.2.iso.sha256: 65 B / 65 B [-------------] 100.00% ? p/s 0s
    > minikube-v1.25.2.iso: 237.06 MiB / 237.06 MiB  100.00% 2.14 MiB p/s 1m51s
  Starting control plane node minikube in cluster minikube
  Downloading Kubernetes v1.23.3 preload ...
    > preloaded-images-k8s-v17-v1...: 505.68 MiB / 505.68 MiB  100.00% 2.05 MiB
  Creating hyperkit VM (CPUs=2, Memory=4000MB, Disk=20000MB) ...
  Preparing Kubernetes v1.23.3 on Docker 20.10.12 ...
    ▪ kubelet.housekeeping-interval=5m
    ▪ Generating certificates and keys ...
    ▪ Booting up control plane ...
    ▪ Configuring RBAC rules ...
  Verifying Kubernetes components...
    ▪ Using image gcr.io/k8s-minikube/storage-provisioner:v5
  Enabled addons: storage-provisioner, default-storageclass
  Done! kubectl is now configured to use "minikube" cluster and "default" namespace by default
(base) binildass-MacBook-Pro:~ binil$
```

> [!warning] 参数与实际结果不一致
> 前面示例命令写的是 `--kubernetes-version=v1.25.2`，但 Listing E-8 实际执行的是**不带该参数的 `minikube start`**，于是部署出来的是 **Kubernetes v1.23.3**（不是 v1.25.2）。阅读时别把两者对应错。
> 另：VM 规格为 **CPUs=2, Memory=4000MB, Disk=20000MB**，比 E.4 建议的 6 CPU / 12g 小得多 —— 说明作者此处用的是默认规格。

> [!note] HyperKit driver 需要提权
> 启动过程会自动执行两条 sudo：
> ```
> $ sudo chown root:wheel /Users/binil/.minikube/bin/docker-machine-driver-hyperkit
> $ sudo chmod u+s /Users/binil/.minikube/bin/docker-machine-driver-hyperkit
> ```
> 即把 driver 二进制改为 **root:wheel 属主**并加 **setuid 位**。

> [!warning] dnsmasq 会导致集群内 DNS 解析失败
> 若本机跑着 **dnsmasq**，集群内 DNS 可能失败。解决办法：卸载它，或在 `dnsmasq.conf` 中加 **`listen-address=192.168.64.1`**。详见 https://minikube.sigs.k8s.io/docs/drivers/hyperkit/

```bash
# Listing E-9. Verifying Minikube Kubernetes
(base) binildass-MacBook-Pro:~ binil$ minikube kubectl get nodes
    > kubectl.sha256: 64 B / 64 B [--------------------------] 100.00% ? p/s 0s
    > kubectl: 50.65 MiB / 50.65 MiB [---------------] 100.00% 2.04 MiB p/s 25s
NAME       STATUS   ROLES                  AGE   VERSION
minikube   Ready    control-plane,master   55s   v1.23.3
(base) binildass-MacBook-Pro:~ binil$
```

### E.6 Starting Docker env in the Terminal（p811）

Minikube 起来了，就有了 Kubernetes 集群，**Docker Daemon 也随之运行**。在使用 Daemon 之前，需要在**你要工作的那个终端**里设置环境变量：

```bash
# Listing E-10. Setting the Terminal to Work with Kubernetes
(base) binildass-MacBook-Pro:~ binil$ eval $(minikube docker-env)
(base) binildass-MacBook-Pro:~ binil$
```

> [!warning] 这个环境变量只对**当前终端**生效
> `eval $(minikube docker-env)` 把 `DOCKER_HOST` 等指向 **Minikube VM 内的 Docker Daemon**。新开一个终端就失效，必须重新 eval —— 这是最常见的"为什么 docker 又连不上"的原因。

### E.7 Accessing Docker from the Terminal（p811）

```bash
# Listing E-11. Verifying Docker Access
(base) binildass-MacBook-Pro:~ binil$ docker info
Client:
 Context:    default
 Debug Mode: false
Server:
 Containers: 15
  Running: 14
  Paused: 0
  Stopped: 1
 Images: 10
 Server Version: 20.10.12
...
 Product License: Community Engine
WARNING: No blkio throttle.read_bps_device support
WARNING: No blkio throttle.write_bps_device support
WARNING: No blkio throttle.read_iops_device support
WARNING: No blkio throttle.write_iops_device support
(base) binildass-MacBook-Pro:~ binil$
```

> [!tip] 对比 Listing E-5
> 同一条 `docker info`：E-5 时 `Server:` 段是 **ERROR: Cannot connect**；执行 `eval $(minikube docker-env)` 之后，这里能看到 **Containers 15 / Running 14 / Stopped 1 / Images 10 / Server Version 20.10.12 / Product License: Community Engine**。这证明 Daemon 来自 Minikube VM。
> 四条 `blkio throttle.*` WARNING 是 HyperKit VM 内核不支持块设备 IO 限速所致，属正常现象。

### E.8 Installing Docker Compose（p812）

> [!info] Docker Compose 回顾
> 定义并运行**多容器 Docker 应用**：用 YAML 文件配置应用的各个 service，然后**一条命令**创建并启动所有 service（呼应第 9 章）。

```bash
# Listing E-12. Installing Docker Compose
(base) binildass-MacBook-Pro:~ binil$ brew install docker-compose
docker-compose 2.3.3 is already installed but outdated (so it will be upgraded).
...
==> Downloading https://github.com/docker/compose/archive/v2.5.1.tar.gz
==> Downloading from https://codeload.github.com/docker/compose/tar.gz/refs/tags/v2.5.1
######################################################## 100.0%
==> Upgrading docker-compose
  2.3.3 -> 2.5.1
...
/usr/local/Cellar/docker-compose/2.5.1: 6 files, 27.7MB, built in 1 minute 4 seconds
...
(base) binildass-MacBook-Pro:~ binil$
```

> [!warning] 首次用 Compose 构建时遇到的凭据错误（作者实录）
> ```
> exec: "docker-credential-desktop.exe": executable file not found in $PATH, out:
> ```
> 这是**卸载 Docker Desktop 后残留的凭据助手配置**所致。解决办法：编辑 `~/.docker/config.json`，把 **`credsStore` 改成 `credStore`**。

```bash
# Listing E-13. Correcting the Docker Compose Error
(base) binildass-MacBook-Pro:~ binil$ sudo nano ~/.docker/config.json
```

> [!note] 改完必须**新开终端**才生效
> 原书明确：做完这些改动后需要打开一个新终端。
> 另：`docker-credential-desktop.exe` 带 `.exe` 后缀说明这份 config.json 是当初 Docker Desktop（Windows 风格凭据助手）留下的，在 Mac 上自然找不到。

### E.9 Stopping Minikube（p814）

```bash
# Listing E-14. Stopping Minikube
(base) binildass-MacBook-Pro:~ binil$ minikube stop
  Stopping node "minikube"  ...
1 node stopped.
(base) binildass-MacBook-Pro:~ binil$
```

### E.10 Deleting Minikube（p814）

```bash
# Listing E-15. Deleting Minikube
(base) binildass-MacBook-Pro:~ binil$ minikube delete
Deleting "minikube" in hyperkit ...
Removed all traces of the "minikube" cluster.
(base) binildass-MacBook-Pro:~ binil$ rm -rf ~/.kube
(base) binildass-MacBook-Pro:~ binil$ rm -rf ~/.minikube
(base) binildass-MacBook-Pro:~ binil$ sudo rm -rf /var/lib/minikube
Password:
(base) binildass-MacBook-Pro:~ binil$ sudo rm /var/lib/kubeadm.yaml
rm: /var/lib/kubeadm.yaml: No such file or directory
(base) binildass-MacBook-Pro:~ binil$ sudo rm -rf /etc/kubernetes
(base) binildass-MacBook-Pro:~ binil$
```

> [!note] 清理清单（按路径）
> `minikube delete` → 再手工删 `~/.kube`、`~/.minikube`、`/var/lib/minikube`（需 sudo）、`/var/lib/kubeadm.yaml`、`/etc/kubernetes`。其中 `kubeadm.yaml` 报 **No such file or directory** 属正常（该文件不一定存在）。

### E.11 Troubleshooting Minikube（p815）

集群起不来的情形：

```bash
# Listing E-16. Troubleshooting Minikube
(base) binildass-MacBook-Pro:~ binil$ minikube start --kubernetes-version=v1.26.3 --driver=hyperkit --container-runtime=docker
  minikube v1.30.1 on Darwin 13.3
  Using the hyperkit driver based on existing profile
  Starting control plane node minikube in cluster minikube
  Restarting existing hyperkit VM for "minikube" ...
  Exiting due to RUNTIME_ENABLE: Failed to enable container runtime: sudo systemctl restart docker: Process exited with status 1
stdout:
stderr:
Job for docker.service failed because the control process exited with error code.
See "systemctl status docker.service" and "journalctl -xe" for details.
  If the above advice does not help, please let us know:
  https://github.com/kubernetes/minikube/issues/new/choose
Please run 'minikube logs --file=logs.txt' and attach logs.txt to the GitHub    │
(base) binildass-MacBook-Pro:~ binil$
```

> [!tip] 解决办法（原书给出）
> 遇到这种情况，**按上一节步骤删除已有的 Minikube，然后重新尝试启动**。

```bash
# Listing E-17. Troubleshooting and Restarting Minikube
(base) binildass-MacBook-Pro:~ binil$ minikube start --kubernetes-version=v1.26.3 --driver=hyperkit --container-runtime=docker
  minikube v1.30.1 on Darwin 13.3
  Using the hyperkit driver based on user configuration
  Starting control plane node minikube in cluster minikube
  Creating hyperkit VM (CPUs=2, Memory=4000MB, Disk=20000MB) ...
  Preparing Kubernetes v1.26.3 on Docker 20.10.23 ...
    ▪ Generating certificates and keys ...
    ▪ Booting up control plane ...
    ▪ Configuring RBAC rules ...
  Configuring bridge CNI (Container Networking Interface) ...
    ▪ Using image gcr.io/k8s-minikube/storage-provisioner:v5
  Verifying Kubernetes components...
  Enabled addons: storage-provisioner, default-storageclass
  Done! kubectl is now configured to use "minikube" cluster and "default" namespace by default
(base) binildass-MacBook-Pro:~ binil$
```

> [!warning] 两次会话的版本不同
> Listing E-8/E-9 是 **minikube v1.25.2 / Darwin 12.4 / K8s v1.23.3**；Listing E-16/E-17 是 **minikube v1.30.1 / Darwin 13.3 / K8s v1.26.3 / Docker 20.10.23**。原书把不同时期的两次实验记录放在了一起，且 E-17 相比 E-8 多了一步 `Configuring bridge CNI`。

### E.12 Expose Minikube Services（p817）

本地开发测试时，能通过笔记本/台式机用浏览器或 CLI 访问服务会很方便。本节给出几个趁手的办法。

#### E.12.1 Enabling the Ingress Addon（p817）

访问 Kubernetes 服务**永远可以选端口转发**；但也可以启用 ingress：

```bash
# Listing E-18. Enabling the Ingress Addon
(base) binildass-MacBook-Pro:~ binil$ minikube addons enable ingress
    ▪ Using image k8s.gcr.io/ingress-nginx/controller:v1.1.1
    ▪ Using image k8s.gcr.io/ingress-nginx/kube-webhook-certgen:v1.1.1
    ▪ Using image k8s.gcr.io/ingress-nginx/kube-webhook-certgen:v1.1.1
Verifying ingress addon...
The 'ingress' addon is enabled
(base) binildass-MacBook-Pro:~ binil$
```

> [!note] 启用后发生了什么
> 这段命令会部署 **Nginx Ingress Controller**。同时 **Nginx service 以 NodePort 方式部署**，且 **MINIKUBE IP 被直接指向 ingress**。

```bash
# Listing E-19. Showing the Minikube IP
(base) binildass-MacBook-Pro:~ binil$ minikube ip
192.168.64.5
(base) binildass-MacBook-Pro:~ binil$

# Listing E-20. Accessing nginx in Minikube
(base) binildass-MacBook-Pro:~ binil$ curl http://192.168.64.5
<html>
<head><title>404 Not Found</title></head>
<body>
<center><h1>404 Not Found</h1></center>
<hr><center>nginx</center>
</body>
</html>
(base) binildass-MacBook-Pro:~ binil$
```

> [!tip] 404 是正常的
> 原书明确：**这个 404 Not Found 消息是正常且符合预期的**。因为此时 ingress 上还没有配置任何路由规则，Nginx 只能返回 404 —— 但它证明 **ingress controller 已经在监听**。

#### E.12.2 Enabling the Ingress DNS Addon（p819）

```bash
# Listing E-21. Enabling the Ingress DNS Addon
(base) binildass-MacBook-Pro:~ binil$ minikube addons enable ingress-dns
    ▪ Using image gcr.io/k8s-minikube/minikube-ingress-dns:0.0.2
The 'ingress-dns' addon is enabled
(base) binildass-MacBook-Pro:~ binil$
```

> [!note] 为什么还需要 ingress-dns
> 启用 ingress 后它是**基于 DNS 工作**的，且该 DNS 应解析到 Minikube IP。但如果**某个后端服务去调用那个 DNS**，除非显式配置，否则会失败 —— ingress-dns 就是为了解决这个"集群内解析"问题。

> [!warning] macOS 上的已知问题
> 有一个已知问题（**Issue #7332**）会导致 ingress 无法在 macOS 上暴露：**Ingress addon 目前在 macOS 的 Docker Driver 上不受支持**，原因是 **Mac 上 Docker Bridge 的限制**。

### E.13 Manage Kubernetes Applications（p819）

#### E.13.1 Deploying Kubernetes Applications（p819）

最简单的部署方式之一：直接用 **manifest 的 URL** 部署。

```bash
# Listing E-22. Deploying a Kubernetes Application
(base)binildass-MacBook-Pro:~binil$kubectl apply -f https://raw.githubusercontent.com/scriptcamp/minikube/main/nginx.yaml
configmap/index-html-configmap created
deployment.apps/nginx-deployment created
service/nginx-service created
(base) binildass-MacBook-Pro:~ binil$
```

> [!tip] 一条命令创建三种对象
> 同一个 YAML 里含 **ConfigMap**（index-html-configmap）、**Deployment**（nginx-deployment）、**Service**（nginx-service），`kubectl apply -f` 一次性全部创建。

#### E.13.2 Inspecting the Kubernetes Deployment（p820）

```bash
# Listing E-23. Listing Kubernetes Deployment
(base) binildass-MacBook-Pro:~ binil$ kubectl get deployments
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   0/2     2            0           40s
(base) binildass-MacBook-Pro:~ binil$

# Listing E-24. Inspecting Kubernetes Service
(base) binildass-MacBook-Pro:~ binil$ kubectl get service
NAME            TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
kubernetes      ClusterIP   10.96.0.1       <none>        443/TCP        22m
nginx-service   NodePort    10.111.23.105   <none>        80:32000/TCP   49s
(base) binildass-MacBook-Pro:~ binil$
```

> [!note] 两个值得记住的数值
> - 默认 `kubernetes` Service 的 ClusterIP 是 **10.96.0.1**（Minikube 的 Service CIDR；对比第 15 章 EKS 里是 **172.20.0.1**）
> - `nginx-service` 是 **NodePort**，`80:32000/TCP` —— 端口 **32000** 落在第 10 章讲的 **30000-32767** 区间内

```bash
# Listing E-25. Listing Minikube Services
(base) binildass-MacBook-Pro:~ binil$ minikube service list
|---------------|-----------------------|--------------|
|NAMESPACE      | NAME                  | TARGET PORT  |
|---------------|-----------------------|--------------|
|default        |kubernetes             |No node port  |
|default        |nginx-service.         |80            |
|ingress-nginx  |ingress-nginx-contr... |http/80       |
|...                                                   |
|---------------|-----------------------|--------------|
(base) binildass-MacBook-Pro:~ binil$
```

#### E.13.3 Accessing the Kubernetes Application（p821）

```bash
# Listing E-26. Getting Minikube Service URL
(base) binildass-MacBook-Pro:~ binil$ minikube service --url nginx-service
http://192.168.64.5:32000
(base) binildass-MacBook-Pro:~ binil$
```

浏览器打开：`http://192.168.64.5:32000`

> [!tip] `minikube service --url` 的价值
> 它把"Minikube IP + NodePort"拼好直接给你，省去手工 `minikube ip` + 查 NodePort 两步。这正是第 10/11 章反复用到的命令。

### E.14 Docker Env for Apple Silicon-Based Mac（p822）

最新的 Mac 使用基于 **ARM64** 的 Apple M1 处理器。**HyperKit 在 M1 上不工作**，因此需要改用 **Podman** 来创建虚拟机。

#### E.14.1 Installing Podman（p822）

Podman 是一个**无守护进程（daemon-less）的容器引擎**，用于在 Linux 系统上开发、管理和运行 **OCI 容器**。早期版本只支持 Intel 架构的 Apple 机器；**从 Podman 3.4 起开始支持 Apple silicon 硬件**。

```bash
brew install podman
```

#### E.14.2 Creating and Starting a VM（p822）

```bash
# Listing E-27. Initializing Podman
(base) binildass-MacBook-Pro:~ binil$ podman machine init --cpus 6 --memory 12288 --disk-size 50 --image-path next
Downloading VM image: fedora-coreos-35.20220131.1.0-qemu.aarch64.qcow2.xz: done
Extracting compressed file
...
(base) binildass-MacBook-Pro:~ binil$
```

> [!warning] `--image-path next` 参数疑为残缺
> 该参数的实际**镜像路径值缺失**（`next` 看起来像是下一个参数的开头被截断/误粘）。原书未给出正确值，此处如实标注，不臆造。

```bash
# Listing E-28. Listing Podman VMs
(base) binildass-MacBook-Pro:~ binil$ podman machine list
NAME                     VM TYPE  CREATED         LAST UP
podman-machine-default*  qemu     6 days ago      Currently running
vm2                      qemu     11 minutes ago  11 minutes ago
(base) binildass-MacBook-Pro:~ binil$

# Listing E-29. Starting Podman VM
(base) binildass-MacBook-Pro:~ binil$ podman machine start
INFO[0000] waiting for clients...
INFO[0000] listening tcp://127.0.0.1:7777
INFO[0000] new connection from  to /var/folders/2x/wz0vrff903q0p3lpn959b8zw0000gn/T/podman/qemu_podman-machine-default.sock
Waiting for VM ...
Machine "podman-machine-default" started successfully
(base) binildass-MacBook-Pro:~ binil$
```

```bash
# Listing E-30. Configuring Podman for Minikube
(base) binildass-MacBook-Pro:~ binil$ podman system connection default podman-machine-default-root
(base) binildass-MacBook-Pro:~ binil$ podman system connection list
Name                     Identity                            URI
podman-machine-default   /Users/x/.ssh/podman-machine-default  ssh://core@localhost:57623/run/user/1000/podman/podman.sock
podman-machine-default-root*  /Users/x/.ssh/podman-machine-default  ssh://root@localhost:57623/run/podman/podman.sock
(base) binildass-MacBook-Pro:~ binil$
```

> [!tip] 为什么要用 root 连接
> 要让 Podman **与 Minikube 协同工作**，必须使用 Podman 服务的 **root destination**。对比两条 URI：
> - 普通连接：`ssh://core@localhost:57623/run/user/1000/podman/podman.sock`（用户级 socket）
> - root 连接：`ssh://root@localhost:57623/run/podman/podman.sock`（**系统级 socket**，被标记为默认 `*`）

#### E.14.3 Starting Minikube（with Podman driver）（p824）

用 Podman driver 启动 Minikube 集群，需要对 Minikube 做**小改动并本地编译**（因为存在一个**未暴露的 listener endpoint**）。详见 https://github.com/kubernetes/minikube/issues/12658#issuecomment-999840079

```bash
# Listing E-31. Building Minikube
(base) binildass-MacBook-Pro:~ binil$ git clone https://github.com/kubernetes/minikube.git
(base) binildass-MacBook-Pro:~ binil$ cd minikube
(base) binildass-MacBook-Pro:~ binil$ sed -i.bak 's/fmt.Sprintf("--publish=%s::%d", pm.ListenAddress, pm.ContainerPort)/fmt.Sprintf("--publish=%d", pm.ContainerPort)/g' pkg/drivers/kic/oci/oci.go && rm pkg/drivers/kic/oci/oci.go.bak
(base) binildass-MacBook-Pro:~ binil$ make minikube-darwin-arm64
```

> [!note] 这个 sed 改了什么
> 把 `pkg/drivers/kic/oci/oci.go` 中的 `--publish=%s::%d`（带 `ListenAddress`）替换为 **`--publish=%d`（只带端口）** —— 即**去掉绑定地址**，让端口能对外暴露。改完立即删除 `.bak` 备份。

```bash
# Listing E-32. Starting Minikube
(base) binildass-MacBook-Pro:~ binil$ ./out/minikube-darwin-arm64 start --kubernetes-version=v1.22.5 --driver=podman --container-runtime=cri-o -p minipod
[minipod] minikube v1.25.1 on Darwin 12.2 (arm64)
  Using the podman (experimental) driver based on user configuration
Starting control plane node minipod in cluster minipod
Pulling base image ...
E0205 23:11:56.616067   71622 cache.go:203] Error downloading kic artifacts:  not yet implemented, see issue #8426
Creating podman container (CPUs=6, Memory=11264MB) ...
Preparing Kubernetes v1.22.5 on CRI-O 1.22.1 ...
E0205 23:13:05.499833   71622 start.go:126] Unable to get host IP: RoutableHostIPFromInside is currently only implemented for linux
    ▪ kubelet.housekeeping-interval=5m
    ▪ Generating certificates and keys ...
    ▪ Booting up control plane ...
    ▪ Configuring RBAC rules ...
Configuring CNI (Container Networking Interface) ...
Verifying Kubernetes components...
    ▪ Using image gcr.io/k8s-minikube/storage-provisioner:v5
Enabled addons: storage-provisioner, default-storageclass
Done! kubectl is now configured to use "minipod" cluster and "default" namespace by default
(base) binildass-MacBook-Pro:~ binil$
```

> [!warning] 两条 ERROR 不影响最终成功，但要读懂
> 1. `Error downloading kic artifacts: not yet implemented, see issue #8426` —— Podman driver 尚不支持下载 kic 预加载制品
> 2. `Unable to get host IP: RoutableHostIPFromInside is currently only implemented for linux` —— 在 **arm64/Darwin** 上获取宿主 IP 的函数未实现
>
> 尽管有这两条 ERROR，集群最终仍 **Done!** 并可用。另外注意这里用的是 **cri-o** 运行时（**不是 docker**），因此**这个集群里的容器运行时无法用于构建 Docker 镜像**。

### E.15 Installing Helm on the Mac（p826）

**Helm** 是 Kubernetes 的**包管理器**。

```bash
brew install helm
```

> [!warning] Listing E-33 缺失了主命令
> Listing E-33 的标题是 "Installing Helm"，正文却只有一句 "To verify the installation use the following command" 加上验证输出，**`brew install helm` 这条命令本身没有出现在清单里**（只在前面的正文段落中出现）。

```bash
# Listing E-33. Installing Helm
To verify the installation use the following command
(base) binildass-MacBook-Pro:~ binil$ which helm
/usr/local/bin/helm
(base) binildass-MacBook-Pro:~ binil$
```

### E.16 Summary（p826）

**Minikube** 是**快速且简便**地搭建 Kubernetes 环境的方式，可用于开发和测试容器应用。Minikube **同时提供容器运行时与容器编排服务**；本书许多示例都用到它们。

---

## Appendix F Cloud Tools（p827）

> [!abstract] 附录定位
> 本附录讲如何配备若干**必需的云工具**。本书示例以 **Amazon Web Services (AWS)** 作为云厂商，因此所列工具都面向 AWS。
> 覆盖四个概念：① 安装与配置 **AWS CLI**；② 下载与配置 **AWS IAM**；③ 为 **AWS EKS** 配置 **kubectl**；④ 搭建 **Terraform**。

### F.1 AWS CLI（p827）

可以在 macOS 上按本节步骤安装 AWS Command Line Interface (AWS CLI) 及其依赖。最新信息参考：

```text
https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html
```

#### F.1.1 Downloading AWS CLI（p828）

```bash
# Listing F-1. Downloading the AWS CLI .pkg
binildass-MacBook-Pro:biniltemp binil$ curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"
  % Total    % Received % Xferd  Average Speed   Time     Time     Time   Current
                                 Dload   Upload  Total   Spent    Left   Speed
100 37.5M  100 37.5M    0     0  4460k      0  0:00:08  0:00:08 --:--:-- 6240k
binildass-MacBook-Pro:biniltemp binil$
```

> [!note] 下载量参考
> **37.5M**，耗时 8 秒，平均速度约 4460k ~ 6240k。

#### F.1.2 Installing AWS CLI（p828）

双击下载的 `AWSCLIV2.pkg` 启动安装器，按屏幕提示安装。

```bash
# Listing F-2. Verifying AWS CLI Installation
(base) binildass-MacBook-Pro:001-Init-EC2 binil$ which aws
/usr/local/bin/aws
(base) binildass-MacBook-Pro:001-Init-EC2 binil$ aws --version
aws-cli/2.2.3 Python/3.8.8 Darwin/18.7.0 exe/x86_64 prompt/off
Last login: Wed May 12 22:25:12 on ttys001
(base) binildass-MBP:001-Init-EC2 binil$
```

> [!note] `aws --version` 输出的信息量
> 一行里能读出：**aws-cli 2.2.3** / **Python 3.8.8** / **Darwin 18.7.0** / **exe/x86_64** / **prompt/off**。

#### F.1.3 Configuring AWS CLI（p829）

```bash
# Listing F-3. Configuring AWS CLI Installation
(base) binildass-MBP:001-Init-EC2 binil$ aws configure
AWS Access Key ID [None]: XYZ
AWS Secret Access Key [None]: xyzzy
Default region name [None]: ap-southeast-1
Default output format [None]:
(base) binildass-MBP:001-Init-EC2 binil$
```

> [!tip] 四项配置
> `aws configure` 依次询问 **Access Key ID**、**Secret Access Key**、**Default region name**（本例 `ap-southeast-1`，与第 14/15 章一致）、**Default output format**（留空取默认）。

### F.2 AWS IAM（p829）

AWS **Identity and Access Management (IAM)** principal（role 或 user）是一种**可以访问你的 Amazon EKS 集群**的身份。当用户使用该身份时，IAM 可以：

1. 授予用户 **Kubernetes 权限**，使其能在集群上操作 Kubernetes 对象
2. 授予用户 **IAM 权限**，使其能通过 **Amazon EKS API、AWS CLI、AWS CloudFormation、AWS Management Console 或 eksctl** 操作你的 EKS 集群及其资源

#### F.2.1 Downloading AWS IAM（p829）

```bash
# Listing F-4. Downloading AWS IAM
(base) binildass-MacBook-Pro:001-Init-EC2 binil$ curl -o aws-iam-authenticator https://amazon-eks.s3-us-west-2.amazonaws.com/1.13.7/2019-06-11/bin/linux/amd64/aws-iam-authenticator
```

> [!warning] 下载的是 linux/amd64 二进制，但机器是 macOS
> URL 里的平台段是 **`bin/linux/amd64`**，而所有终端提示符都是 Mac（`MacBook-Pro`、`Darwin`）。按此 URL 下载的二进制在 macOS 上**无法执行**。正确平台段应为 **`bin/darwin/amd64`**。这是原书的明显错误。
> 另外 IAM Authenticator 版本是 **1.13.7 / 2019-06-11**，属于相当旧的版本。

#### F.2.2 Configuring AWS IAM（p830）

```bash
# Listing F-5. Providing Permissions to AWS IAM
(base) binildass-MacBook-Pro:001-Init-EC2 binil$ chmod +x ./aws-iam-authenticator
```

```bash
# Listing F-6. Configuring the Path
binildass-MacBook-Pro:nginx binil$ sudo nano /etc/paths
```

在文件底部加入：`/Users/binil/Applns/AWS/IAM/aws-iam-authenticator`，`Control+X` 退出，`Y` 保存。

> [!info] 建议复习原书图表：第 817 页 - 图 F-1 **Configuring the path**
> `/etc/paths` 文件编辑界面截图，展示在文件末尾追加 aws-iam-authenticator 所在路径。

```bash
# Listing F-7. Verifying the Path
Last login: Fri Jul 17 12:07:55 on ttys002
binildass-MacBook-Pro:~ binil$ echo $PATH
/Users/binil/Library/Python/2.7/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Users/mike/Applns/apache/maven/apache-maven-3.6.2/bin:/usr/local/nginx/sbin:/Users/binil/Applns/AWS/IAM/aws-iam-authenticator
binildass-MacBook-Pro:~ binil$
```

> [!warning] 又出现了 `/Users/mike`
> 与附录 C 的 Listing C-2 一样，这条 PATH 里出现 **`/Users/mike/Applns/apache/maven/apache-maven-3.6.2/bin`**，而提示符是 **binil**。同一处复制残留问题再次出现。
> 另外：此处把**二进制文件的完整路径**（而非其所在目录）加入了 PATH —— 追加的是 `.../IAM/aws-iam-authenticator`（文件路径），严格来说 PATH 应是**目录**路径 `.../IAM`。原书 Listing F-6 还多写了一个前导冒号 `:`。

### F.3 kubectl for EKS（p818 → 印 818；语料 p832）

要让本地 kubectl 指向 AWS 中的 EKS，必须先完成前两小节的两个前置条件：

| 前置 | 说明 |
| --- | --- |
| 已安装并配置 **AWS CLI** | 取得 Production EKS Cluster 用户的 **access key 与 secret access key**，运行 `aws configure` 配置 |
| 已下载并配置 **AWS IAM** | Amazon EKS 通过 **AWS IAM Authenticator for Kubernetes** 用 IAM 为你的 Kubernetes 集群提供**认证** |

> [!note] 原书时序提示（重复强调两次）
> 本节应在**你在 AWS 中创建完 EKS 基础设施之后**再执行。

创建所需的 kubeconfig 文件，格式为：

```bash
aws eks --region region update-kubeconfig --name cluster_name
```

```bash
# Listing F-8. Configuring kubectl for EKS
Last login: Sat Jul  3 10:01:11 on ttys000
(base) binildass-MBP:ch15-01 binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/ch15/ch15-01
(base) binildass-MBP:ch15-01 binil$ aws eks --region ap-southeast-1 update-kubeconfig --name bdca-tf-eks-01
Updated context arn:aws:eks:ap-southeast-1:023577096755:cluster/bdca-tf-eks-01 in /Users/binil/.kube/config
```

> [!tip] 这一条命令做了什么
> 它把 EKS 集群的连接信息**写入（更新）** `~/.kube/config` 中的 context。输出的 context 名是一个 **ARN**：
> `arn:aws:eks:ap-southeast-1:023577096755:cluster/bdca-tf-eks-01`
> 其中 `023577096755` 是 AWS 账号 ID，`bdca-tf-eks-01` 与第 15 章 `variables.tf` 里的 `cluster-name` 默认值**完全对上**。

### F.4 Joining Worker Nodes to EKS（p833）

这是 AWS EKS 集群**必需**的一步，但**必须等**你先 apply 了 AWS EKS Terraform 脚本（或以其它方式创建了 EKS 集群）之后才执行。

> [!warning] 时序要求（原书再次强调）
> 本节同样应在**创建完 EKS 基础设施之后**才应用。

**第 1 步：下载 AWS IAM Authenticator configuration map**

```bash
# Listing F-9. Downloading the AWS IAM Authenticator Configuration Map
(base) binildass-MacBook-Pro:001-Init-EC2 binil$ curl -o aws-auth-cm.yaml https://amazon-eks.s3-us-west-2.amazonaws.com/cloudformation/2019-02-11/aws-auth-cm.yaml
```

**第 2 步：编辑该文件，替换 instance role 的 ARN**

> [!note] 必须是 **instance role** 的 ARN，**不是 instance profile** 的 ARN。除此之外**不要做任何其它改动**。
> **ARN（Amazon Resource Names）** 唯一标识 AWS 资源；当你要在**整个 AWS 范围内无歧义地**指定一个资源时（如 IAM policy、Amazon RDS tag、API 调用），就需要 ARN。

```yaml
# Listing F-10. Configuration for EKS Cluster vs Worker Sync
apiVersion: v1
kind: ConfigMap
metadata:
  name: aws-auth
  namespace: kube-system
data:
  mapRoles: |
    - rolearn: <ARN of instance role (not instance profile)>
      username: system:node:{{EC2PrivateDNSName}}
      groups:
        - system:bootstrappers
        - system:nodes
```

> [!tip] 这份 ConfigMap 的语义
> | 字段 | 含义 |
> | --- | --- |
> | `name: aws-auth` + `namespace: kube-system` | 这是 EKS 约定的**固定名称与命名空间**，Kubernetes 靠它做节点授权 |
> | `mapRoles[].rolearn` | 允许加入集群的 **IAM role ARN** |
> | `username: system:node:{{EC2PrivateDNSName}}` | 把节点映射成 Kubernetes 用户，`{{EC2PrivateDNSName}}` 是 EKS 支持的**模板变量** |
> | `groups: system:bootstrappers, system:nodes` | 加入两个内置组，节点才拥有 bootstrap 与注册所需的权限 |
>
> 这也正好解释了第 15 章 Listing 15-11 中 `terraform apply` **输出的那段 `config_map_aws_auth`** —— 两者是同一件事。

**第 3 步：应用配置并观察节点**

```bash
# Listing F-11. Applying Configuration for EKS Cluster vs Worker Sync
kubectl apply -f aws-auth-cm.yaml
```

```bash
kubectl get nodes — watch
```

> [!warning] 命令被写错了
> 原书写的是 `kubectl get nodes — watch`，中间是一个**长破折号（em dash）**，而不是两个短横线。正确命令应为 **`kubectl get nodes --watch`**（或 `-w`）。照抄原书会报参数错误。

> [!note] 生效需要时间
> 原书提示：`kubectl apply` 这条命令**可能需要几分钟**才完成；之后你可以观察节点状态，等待它们变为 **Ready**。

### F.5 Terraform（p834）

Terraform 是一个 **infrastructure as code (IaC)** 工具，帮助你**构建、变更和版本化**基础设施。

> [!warning] 原书把 IaC 误写成 IaS
> 本页正文写的是 "Terraform is an infrastructure as **code (IaS)** tool" —— **IaS** 应为 **IaC**（Infrastructure as **Code**）。同一错误也出现在书末索引中（列为 "Infrastructure as code (IaS), 820"）。第 14 章正文里的写法是正确的 **IaC**。

在 macOS 上安装 Terraform 及其依赖的步骤见下文；最新信息参考：

```text
https://developer.hashicorp.com/terraform/tutorials/aws-get-started/install-cli
```

#### F.5.1 Installing Terraform（p835）

前提：已安装 **homebrew**（macOS X 上的免费开源包管理系统）。

**第 1 步：安装 HashiCorp tap**（所有 Terraform homebrew 包的仓库）：

```bash
# Listing F-12. Installing Hashicorp Tap
(base) binildass-MacBook-Pro:~ binil$ brew tap hashicorp/tap
...
```

**第 2 步：安装 Terraform：**

```bash
# Listing F-13. Installing Hashicorp Terraform
(base) binildass-MacBook-Pro:~ binil$ brew install hashicorp/tap/terraform
...
```

#### F.5.2 Upgrading Terraform（p835）

先更新 homebrew：

```bash
# Listing F-14. Updating Homebrew
(base) binildass-MacBook-Pro:~ binil$ brew upgrade hashicorp/tap/terraform
...
```

再运行 upgrade 命令下载并使用最新 Terraform 版本：

```bash
# Listing F-15. Upgrading Terraform
(base) binildass-MacBook-Pro:~ binil$ brew upgrade hashicorp/tap/terraform
...
```

> [!warning] Listing F-14 与 F-15 的命令完全相同
> 两条清单都是 `brew upgrade hashicorp/tap/terraform`。F-14 的标题是 "Updating Homebrew"，按其描述本应先执行 **`brew update`**（更新 homebrew 自身），但清单里给的命令却是 upgrade terraform —— 标题与命令不匹配。

#### F.5.3 Verifying Terraform（p836）

最简单的验证方式：列出 Terraform 可用的子命令。

```bash
# Listing F-16. Verifying Terraform
binildass-MacBook-Pro:biniltemp binil$ terraform -help
Usage: terraform [global options] <subcommand> [args]
The available commands for execution are listed below.
The primary workflow commands are given first, followed by
less common or more advanced commands.
Main commands:
  init       Prepare your working directory for other commands
  validate   Check whether the configuration is valid
...
binildass-MacBook-Pro:biniltemp binil$
```

> [!tip] 与第 14/15 章的流程闭环
> `terraform -help` 列出的 `init`（准备工作目录）与 `validate`（检查配置是否有效），正是第 14 章 14.5.4 与第 15 章 15.2.5 使用的前两条命令；其后是 `plan` → `apply` → `destroy`。

### F.6 Summary（p836）

云计算已是基础设施供给的**事实标准（de facto）**；本附录带你走过了若干有助于与 AWS Cloud 交互的工具。这些工具会在**本书最后两章**中用到。

---

## 索引（Index）（p837–857）

> [!note] 语料最后 21 页是书末索引，无新增知识点
> PDF 第 837–857 页（印 823–843）为 **Index**，按 A–Z 排列全书术语与页码。此处不逐条转录，仅记录**对复习有用的几点**：

1. **索引页码是「印刷页码」**，与本文标题里的 PDF 物理页码**不是同一个数**。例如索引中 "Platform as a Service (PaaS), 666" 对应本文 `#### 14.1.3 Distributed Computing（p683）` 所在页；"Software as a Service (SaaS), 667" 对应 `#### 14.2 Amazon Web Services (AWS)（p684）` 所在页。

> [!tip] 用索引反查几个高频概念（印刷页码）
> | 术语 | 印刷页码 | 大致对应本文位置 |
> | --- | --- | --- |
> | Hexagonal architecture | 2, 18–25 | Introduction / Chapter 1 |
> | Service granularities | 15–18 | Chapter 1 |
> | HATEOAS and HAL | 67–78 | Chapter 2 |
> | Onion architecture | 104–132 | Chapter 3 |
> | SEDA | 154–157 | Chapter 4 |
> | Scalability schema | 172–175 | Chapter 5 |
> | Request-reply semantics / Return address pattern | 138–139 | Chapter 4 / 6 |
> | Aggregating responses | 258–278 | Chapter 6 |
> | Virtualization | 281–288 | Chapter 7 |
> | Jib / Docker Hub | 320–333 | Chapter 7 |
> | Docker Compose | 405–454 | Chapter 9 |
> | Kubernetes architecture | 456–475 | Chapter 10 |
> | Ingress routing | 553–566 | Chapter 11 |
> | Helm / Helmfile | 595–640 | Chapter 12 |
> | CI/CD / Skaffold | 641–659 | Chapter 13 |
> | Cloud Deployment models | 664–665 | Chapter 14 |
> | Terraform EC2 / EKS | 673–710 | Chapter 14 / 15 |

> [!warning] 索引本身也沿用了正文的笔误
> 索引里把 Terraform 写成 "**Ias**, 820"（应为 **IaC**），与附录 F 正文的 "infrastructure as code (IaS)" 错误呼应。另 "PostgreSQL/RestTemplate / **CURD**" 也把 CRUD 拼成了 CURD。

---

## 复习检查清单

> [!question] 第 1 层：架构范式与一致性（Introduction / Chapter 1）
> 1. 集中式 → 分布式 → 去中心化，三种计算范式各自的代表架构是什么？（client-server / n-tier / three-tier / P2P / microservices）
> 2. **原子一致性（atomic）** 与 **最终一致性（eventually consistent）** 的取舍：为什么跨微服务事务必须放弃 ACID？原书用哪个模块举例？
> 3. 服务粒度四档 **Monolith / Macroservice / Mini Service / Microservices** 的划分依据是什么？
> 4. **六边形架构** 的 **primary/driving adapter** 与 **secondary/driven adapter** 分别指什么？举出本书中的具体类。
> 5. 微服务 metamodel 讲了几条？（提示：语料中第 8 条缺失，需回原书核对）

> [!question] 第 2 层：暴露与集成（Chapter 2–4）
> 6. **HATEOAS** 与 **HAL** 的关系是什么？`RepresentationModel` / `WebMvcLinkBuilder` 各起什么作用？
> 7. [[GraphQL]] 相比 REST 的关键差异：`schema.graphqls`、root Query/Mutation、`@QueryMapping` / `@SchemaMapping` / `DataFetcher` 各自职责？
> 8. 为什么 [[Kafka]] 的 **producer 是线程安全的、consumer 不是**？consumer 必须单线程意味着什么？
> 9. **Return Address 模式**靠哪三个 header 实现请求-响应？（`REPLY_TOPIC` / `REPLY_PARTITION` / `CORRELATION_ID`）
> 10. `ReplyingKafkaTemplate` 家族里 4 个模板各自解决什么问题？`pinnedToPartition=true/false` 分别对应顺序处理还是并行处理？

> [!question] 第 3 层：可靠性与扩展（Chapter 4–6）
> 11. `DeferredResult` 是怎么把 Servlet 线程释放出去的？日志里 `http-nio-exec` 与 `ForkJoinPool.commonPool-worker` 分别代表什么？
> 12. **SEDA** 的 4 个组成部分？backpressure 与 load shedding 的区别？
> 13. 垂直扩展与水平扩展的差异；为什么**分区数 ≥ 消费者实例数**才有意义？
> 14. Aggregator 集成模式里的 **release strategy** 是什么？`setReturnPartialOnTimeout` / `setSharedReplyTopic` 各解决什么问题？

> [!question] 第 4 层：容器化（Chapter 7–9）
> 15. 容器与虚拟机的本质差异（namespace / cgroups / 共享内核）；Type 1 与 Type 2 hypervisor 的区别。
> 16. 分层文件系统：**bootfs / rootfs / image layers / copy-on-write / union mount** 各自是什么？
> 17. **Jib** 相比 `Dockerfile` 构建的三点优势？为什么它**不需要本地 Docker Daemon**？`jib:build` 与 `jib:dockerBuild` 的区别？
> 18. `docker network create` 之后容器 IP 如何分配？`--add-host=host:x.x.x.x` 解决什么问题？
> 19. `docker-compose.yml` 里 `depends_on` 保证的是**启动顺序**还是**就绪**？多阶段 Dockerfile 里 `COPY --from=prebuild /root/.m2 /root/.m2` 的用意？

> [!question] 第 5 层：编排与部署（Chapter 10–13）
> 20. K8s Control Plane 四组件（API server / Scheduler / Control Manager / etcd）与 Node 三组件（runtime / Kubelet / kube-proxy）？
> 21. 四种 Service 类型的可达性差异：**ClusterIP / NodePort(30000–32767) / LoadBalancer / Ingress**。
> 22. PVC 的三种访问模式 **ROX / RWO / RWX** 分别是什么？PV 与 PVC 是如何**双向绑定**的？
> 23. **Helm** 的 chart / config / release 三件套；`helm template` / `helm lint` / `--dry-run` / `helm rollback` 的用途？
> 24. **Helmfile** 相比 Helm 多解决了什么问题？`helmfile sync` 为什么是幂等的？
> 25. **Skaffold** 的 9 步 dev 循环是什么？`skaffold dev --trigger notify` 中改代码后发生了什么？

> [!question] 第 6 层：云与 IaC（Chapter 14–15 / Appendix E–F）
> 26. 四种云部署模型的定义与动机；**cloud bursting** 属于哪一种？
> 27. IaaS / PaaS 的责任边界差异（SaaS 条目原书缺失，仅以脚注出现）。
> 28. Terraform 工作流 `init → validate → plan → apply → destroy` 每步做什么？`init` 为什么必须最先跑？
> 29. `cidrsubnet(prefix, newbits, netnum)` 三参数含义；`cidrsubnet("10.0.0.0/16", 3, 1)` 的结果是什么？
> 30. EKS 的 **control plane** 与 **worker nodes** 分别运行在谁的账号里？worker 节点靠什么 ConfigMap 加入集群？
> 31. 为什么 EKS 示例要用 `provider "http"` 探测 `ipv4.icanhazip.com`？`chomp()` 与 `/32` 的作用？
> 32. Minikube 为什么能替代 Docker Desktop 提供 Docker Daemon？`eval $(minikube docker-env)` 的作用域是什么？

> [!question] 第 7 层：动手复现
> 33. 能否不看书，写出 `ch14/ch14-01` 的 7 个 `.tf` 文件各自负责什么？
> 34. 能否写出把 Spring Boot jar 部署到 EC2 的完整命令链（build → scp → java -jar → curl 验证 → terraform destroy）？
> 35. 能否写出 `product-deployment.yaml` + `product-service.yaml`（`type: LoadBalancer`）并用 `kubectl apply` / `kubectl create` 部署？

---

## 相关笔记

**架构与范式**
- [[微服务]] · **六边形架构** · **洋葱架构** · **服务粒度** · **最终一致性** · **SEDA** · **服务注册与发现**

**Spring 生态**
- [[Spring Boot]] · **Spring Cloud** · **Spring Data** · **Spring Data REST** · **RestTemplate** · **HATEOAS** · **HAL** · [[GraphQL]] · **Lombok** · **MapStruct** · **Liquibase** · **Swagger**

**消息与集成**
- **Apache Kafka** · [[Kafka]] · [[Zookeeper]] · **Return Address 模式** · **Aggregator 模式** · **DeferredResult** · [[RPC]] · **CRUD**

**数据存储**
- [[MongoDB]] · **PostgreSQL** · **pgAdmin** · **psql**

**容器与镜像**
- [[Docker]] · **Dockerfile** · **Docker Compose** · **Docker Hub** · **Docker Registry** · **Docker 网络** · **Jib** · **Podman** · **HyperKit** · **OCI**

**编排与部署**
- [[Kubernetes]] · **Minikube** · **kubectl** · **Helm** · **Helmfile** · **Skaffold** · **Ingress** · **StatefulSet** · **PersistentVolume** · **PersistentVolumeClaim** · **ConfigMap** · **downward API**

**工程与云**
- **CI/CD** · [[DevOps]] · **AWS** · **EC2** · **EKS** · **VPC** · **IAM** · **Terraform** · **IaC** · **云计算** · **SSH**

**工具**
- **cURL** · **Postman**
