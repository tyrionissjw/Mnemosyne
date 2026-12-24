---
title: "Introduction to Apache Pulsar"
source: "b61ec1e07049becc.txt"
author: ""
tags:
  - 消息队列
  - 分布式系统
  - 流处理
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 1629
---

# Introduction to Apache Pulsar

> [!abstract] 全文主线
> 一篇 **Apache Pulsar** 入门教程，主线是**"是什么 → 架构 → 四个关键特性 → 单机起服务 → Java 客户端怎么用"**：
> **pub-sub 分布式消息平台 → broker + bookies + ZooKeeper 的三层架构 → Messaging Model / Deployment Modes / Geo-Replication / Permanence → standalone 安装 → Producer / Consumer / 三种订阅类型**。
> 一句话定位：Pulsar = **多租户、高性能**的 server-to-server 消息方案，**计算（broker）与存储（BookKeeper）分离**，这是它区别于 [[Kafka]] 的根本点。

> [!warning] 语料说明
> 语料为纯文本大纲，**除 4.1 的两条 `wget` 命令外，其余代码块（客户端代码、`pom.xml`）在抽取中丢失**。
> 补充的坐标 / 代码 / API 统一置于 `> [!note] 补充` 块中，不与原文混淆。

> [!warning] 原文口径注意
> 原文在 Permanence 一节把 bookie 的副本机制写为"复制到多个 **图书**（bookies 的音/形近笔误，应指多个 bookie 节点）"，保留原文并标注。

> [!tip] 复习建议
> 三件事必背：**① broker 无状态 + BookKeeper 负责存储 + ZooKeeper 管元数据；② 同一套 API 同时支持 pub-sub 与 p2p（靠订阅类型切换）；③ 三种订阅类型（Exclusive / Shared / Failover）的差异与典型场景**。

## 目录概览

| 编号 | 小节 | 关键词 |
|---|---|---|
| 1 | 概述 | pub-sub、分布式消息平台 |
| 2 | Architecture | 多租户、broker、bookies、ZooKeeper、BookKeeper |
| 3.1 | Messaging Model | 通用 API、topic、广播给所有订阅者 |
| 3.2 | Deployment Modes | on-premise / Kubernetes / GCP / AWS、内部署多组件同进程 |
| 3.3 | Geo-Replication | 跨地域实时复制、BookKeeper 兜底、持续重试 |
| 3.4 | Permanence | read + ack 后不丢、WAL、事务原则、多节点容错 |
| 4.1 | Installation | 两条 `wget`（主包 + connectors） |
| 4.2 | Starting an Instance | standalone |
| 5.1 | Setting up the Project | `pulsar-client` 依赖 |
| 5.2 | Producer | `PulsarClient`、多 producer/consumer 共享 client |
| 5.3 | Consumer | shared 订阅 |
| 5.4 | Subscription Types for Consumer | Exclusive / Failover / Shared |

---

## 1. 概述

- **Pulsar 是 pub-sub（发布-订阅）模式的分布式消息平台**。

> [!note] 关键结论
> "**分布式**"意味着它可以横向扩容；"**pub-sub**"是它的基本语义（生产者发到 topic，订阅者各自收到一份）。
> 但要记住 3.1 的那句重点：Pulsar **用同一套 API 同时支持 pub-sub 与点对点（p2p）**——这正是它比"纯 pub-sub 系统"灵活的地方。

## 2. Architecture

原文要点：

① **它是一个多租户、高性能的、用于服务端与服务端（server-to-server）通信的解决方案**。
   - **由多个 broker 和 bookies 组成**；
   - **并且使用 [[ZooKeeper]] 作为配置管理工具**；
   - **Bookies 来自 **Apache BookKeeper**，它提供"存储消息直到它被消费"的功能**。

② **在一个集群中：**（原文描述了集群构成）

③ 原文此处配有一张**集群架构图**（图片本身不在语料中，核心结论见下方图表索引）。

> [!info] 建议复习原图：Pulsar 集群架构图（第 2 节）
> 一句话概括：图中 Produer/Consumer 连接 **Broker**，Broker 背后挂 **BookKeeper（bookies）** 做存储，**ZooKeeper** 在旁边管元数据/配置；
> **核心结论是「计算与存储分离」** —— broker 可以随时扩容/替换而不用搬数据，这是 Pulsar 相比 Kafka（broker 既算又存）最重要的架构差异。

> [!note] 核心考点：三个组件的职责划分（必背）
> | 组件 | 角色 | 是否有状态 |
> |---|---|---|
> | **Broker** | 接收 producer 消息、分发给 consumer；负责协议处理与路由 | **无状态**（可随意扩缩） |
> | **Bookies（BookKeeper 实例）** | **存储消息，直到被消费**；负责持久化 | **有状态**（数据在这里） |
> | **[[ZooKeeper]]** | **配置管理 / 元数据协调** | 有状态（集群协调） |
>
> **多租户**：Pulsar 原生支持 tenant / namespace / topic 的多级隔离，适合一个集群给多个团队共用。

> [!warning] 易错点
> 别把 **broker** 和 **bookie** 混为一谈：
> - **broker = 中转/分发，不存数据**；
> - **bookie = 真正落盘的地方**。
> 丢失数据的排查方向在 **bookie 层**（WAL、副本），而吞吐瓶颈通常在 **broker 层**。

## 3. Key Features

### 3.1 Messaging Model

① **Pulsar 同时支持 pub-sub 与 p2p（点对点/队列）两种模式，在一个通用的 API 里面**。
   - **Producer 会将消息发布到不同的 topic**；
   - **这些消息会广播到所有订阅者**。

> [!note] 核心结论：**两种模式的区别不在 API，而在"订阅的组织方式"**
> | 语义 | 表现 | 在 Pulsar 里怎么实现 |
> |---|---|---|
> | **pub-sub（发布订阅）** | 一条消息**每个订阅者各拿一份** | **多个订阅（subscription）** 订阅同一 topic |
> | **p2p（点对点/队列）** | 一条消息**只被一个消费者处理** | **同一个订阅下挂多个 consumer**（如 Shared 类型，见 5.3） |
>
> **所以关键句话是**：同一 topic 上，不同 subscription 之间是"广播"，同一 subscription 内的多个 consumer 之间是"分摊"。**一份 API 覆盖两种模型**，靠订阅划分而不是换 client/换 topic 类型。

### 3.2 Deployment Modes

① **有多种内建的部署方式**，包括：
   - **部署在 on-premise（本地/自建机房）的机器上**；
   - **部署在 [[Kubernetes]] 集群上**；
   - **部署在 Google 和 AWS 上**（公有云）。

② **可将所有组件（broker、BookKeeper、ZooKeeper）部署在同一个进程上**。

> [!note] 关键结论
> 第 ② 条是**开发/测试形态**——单机把所有组件塞进一个进程，对应第 4 节的 **standalone** 模式。
> 生产形态则反过来：**broker / bookie / zk 各自独立成集群**（这也是为了发挥 2 节"计算存储分离"的优势）。

> [!note] 补充：部署形态对照
> | 形态 | 组件分布 | 适用 |
> |---|---|---|
> | **同进程（standalone）** | 全部合一 | 本地开发、功能验证 |
> | 集群（生产） | broker 集群 + bookie 集群 + zk 集群 | 正式环境 |
> | K8s | 各组件以 Pod 部署（常配 Helm chart） | 云原生环境 |

### 3.3 Geo-Replication

① **类库提供地理位置数据复制的功能**。
   - **数据总是"仅实时地"进行复制**（原文表述为实时复制）；
   - **如果跨集群发生网络故障，数据总是安全的，并存储在 BookKeeper 中**；
   - **复制系统会继续重试，直到复制成功**。

② **geo-replication 特性允许组织把 Pulsar 部署在不同的云环境中**。

> [!note] 核心结论：Geo-Replication 的**容错模型**
> ```
> 正常：集群A ──实时复制──> 集群B
> 网络中断：消息安全留在集群A的 BookKeeper → 恢复后自动继续复制（持续重试）→ 最终一致
> ```
> 关键点是**「断网不丢」**：因为数据先在本地 **BookKeeper** 持久化，复制只是异步搬运；断网期间数据不会消失，恢复后自动追平（**at-least-once 的最终一致**）。
> 业务价值：**跨地域容灾 + 就近读写**，并且允许**跨云部署**（多云/混合云）。

> [!warning] 易错点
> Geo-replication 是**异步**的，因此**跨地域读取可能读到旧数据**（不是强一致）。要求强一致的业务不要依赖它做同步校验。

### 3.4 Permanence

① **在 Pulsar read 和 acknowledges（确认）数据后，它保证没有数据丢失**；**数据持久性和配置的磁盘数量有关**。

② **它通过运行在存储节点的 bookies（BookKeeper 实例）保证持久性**：
   - **无论什么时候 bookie 收到一个消息，它会保存一个备份在内存中，并且将数据写到 WAL（Write-Ahead Log）中**；
   - **Bookies 根据数据库事务原则操作，确保即使在机器发生故障时数据也不会丢失**。

③ **除此之外，Pulsar 还可以承受多个节点的故障**：
   - **bookies 将数据复制到多个节点**（原文写作"多个图书"，为 bookies 笔误），**然后向生产者发送确认消息**；
   - **这种机制保证即使在多个硬件故障的情况下，数据也不会丢失**。

> [!note] 核心考点：一条消息真正"安全"的两个条件
> 1. **写入动作**：bookie 收到消息 → **内存缓存 + 写 WAL**（**预写日志**）。只要 WAL 落盘，掉电也能恢复。
> 2. **确认时机**：**要等多副本都写成功，才向 producer 发 ack**——这就是为什么"ack 之后保证不丢"。
>
> 注意 ① 的另一半：**持久性取决于你配置的磁盘数量/副本策略**。副本配得少，所谓"不丢"的保证就弱——**这是配置项，不是免费午餐**。

> [!warning] 原文笔误标注
> ③ 中"bookies 将数据复制到多个**图书**"应为"**多个 bookie 节点**"（英文原文为 multiple bookies）。保留原文写法不改动。

> [!question] 自测
> Producer 收到 ack 意味着什么？（意味着消息已被 BookKeeper **多副本持久化**，即使多个硬件故障也不丢。）反过来，**ack 之前**崩溃的消息处于什么状态？（可能已写但未确认，属于"可能重复"而非"丢失"——producer 重发即可。）

## 4. Single Node Setup

### 4.1 Installation

① **下载**（原始 wget 命令，原样保留）：
```bash
wget https://archive.apache.org/dist/incubator/pulsar/pulsar-2.1.1-incubating/apache-pulsar-2.1.1-incubating-bin.tar.gz
```

② **解压缩**该压缩包。

③ **下载 inbuilt connectors（内建连接器）**（原始 wget 命令，原样保留）：
```bash
wget https://archive.apache.org/dist/incubator/pulsar/pulsar-2.1.1-incubating/apache-pulsar-io-connectors-2.1.1-incubating-bin.tar.gz
```

> [!note] 关键结论：两个包的分工
> | 包 | 内容 | 是否必须 |
> |---|---|---|
> | `apache-pulsar-2.1.1-incubating-bin.tar.gz` | **Pulsar 本体**（broker / bookie / 命令行工具） | **必须** |
> | `apache-pulsar-io-connectors-2.1.1-incubating-bin.tar.gz` | **Pulsar IO connectors**（与外部系统对接的连接器） | 按需（做数据导入导出时需要） |
>
> 版本号带 `-incubating` 说明当时 **Pulsar 还在 Apache 孵化器（incubator）阶段**，下载路径含 `dist/incubator/`。这是个时代坐标：后续版本路径会是 `dist/pulsar/`，无 `-incubating` 后缀。

> [!warning] 易错点
> 版本号必须**主包与 connectors 包保持一致**（这里都是 `2.1.1-incubating`），混版本会导致连接器加载失败。

### 4.2 Starting an Instance

- **用 standalone 方式启动 Pulsar**。

> [!note] 补充：standalone 的含义与常用命令
> ```bash
> bin/pulsar standalone        # 单进程内含 broker + bookie + zk，即 3.2 的"同进程部署"
> ```
> 配套验证命令（复习用）：
> ```bash
> bin/pulsar-client consume my-topic -s sub1 -n 0   # 起一个消费者
> bin/pulsar-client produce my-topic -m "hello" -n 1 # 发一条消息
> ```
> standalone 的数据默认落在安装目录下，**删目录即重置**。

## 5. Java Client

### 5.1 Setting up the Project

- 依赖名为 **`pulsar-client`**（原文给出的库名，代码块丢失）。

> [!note] 补充：坐标（复习用）
> ```xml
> <dependency>
>     <groupId>org.apache.pulsar</groupId>
>     <artifactId>pulsar-client</artifactId>
>     <version>2.1.1-incubating</version>   <!-- 与服务端版本保持一致 -->
> </dependency>
> ```
> 若要使用新版 API（`PulsarClient.builder()...` + Schema），版本需在 2.x 后期/2.8+ 以上；老版本也有 `PulsarClient.create(url)` 的写法。

### 5.2 Producer

① **创建一个 `PulsarClient` 用于连接 Pulsar service**。
   - **许多 producer 和 consumer 可以 share（共享）同一个 client 对象**。

> [!note] 核心考点：Client 是重对象，Producer/Consumer 是轻对象
> - **`PulsarClient` 持有连接池与 IO 线程**，创建成本高 → **一个应用一个 client，多线程复用**；
> - **多个 producer / consumer 共享同一个 client**（原文明确说明，这是官方推荐用法）；
> - 关闭顺序：先关 producer/consumer，最后 `client.close()`。
>
> ```java
> PulsarClient client = PulsarClient.create("pulsar://localhost:6650");
> Producer producer = client.newProducer()
>         .topic("my-topic")
>         .create();
> producer.send("Hello Pulsar".getBytes());
> ```
> 地址协议：`pulsar://`（原生协议，默认端口 **6650**）；HTTP 服务端口默认 **8080**。

> [!warning] 易错点
> **每条消息都 new 一个 client** 是典型性能灾难（连接爆炸）；反过来**用完后不 close** 会泄漏连接。

### 5.3 Consumer

- 原文在此**创建了一个 shared 订阅类型的 consumer**，它**允许多个 consumer 去 attach 到相同的订阅上以获取数据**。

> [!note] 核心结论
> ```java
> Consumer consumer = client.newConsumer()
>         .topic("my-topic")
>         .subscriptionName("my-sub")
>         .subscriptionType(SubscriptionType.Shared)
>         .subscribe();
> while (true) {
>     Message msg = consumer.receive();
>     // 处理
>     consumer.acknowledge(msg);       // 必须 ack，否则消息不会被删除
> }
> ```
> **Shared 订阅 = 队列语义（p2p）**：一个订阅下挂 N 个 consumer，**每条消息只给其中一个**，从而实现负载均衡。这正是 3.1 所说"p2p 模式"的落地方式。

> [!warning] 易错点
> 消费完**不 ack**，消息会一直被保留（对应 3.4：Pulsar 保留消息"直到它被消费并确认"），最终导致**磁盘被占满**。处理失败时应走 `negativeAcknowledge()` 触发重投。

### 5.4 Subscription Types for Consumer

原文要点：

1. **上述代码创建了 shared 类型的订阅，也可创建 exclusive 和 failover 类型**。
2. **Exclusive 类型只允许一个 consumer 去订阅**。
3. **Failover 订阅允许用户定义一个 fallback consumer，以防 consumer 失败**。

> [!note] 核心考点：三种订阅类型对比表（必背）
> | 类型 | 一个订阅允许几个 consumer | 消息如何分发 | 典型场景 |
> |---|---|---|---|
> | **Exclusive（独占）** | **仅 1 个** | 全部给它 | 要求**严格顺序**消费的场景 |
> | **Failover（灾备）** | 多个，但**同一时刻只有 1 个（master）工作**，其余 standby | 全部给 active consumer；active 挂了自动切到下一个 | **高可用 + 保序** |
> | **Shared（共享）** | **多个**，均可消费 | **轮询/分摊**，每条给其中一个 | **提高消费吞吐**（队列/负载均衡） |
>
> 注：新版本还有第四种 **Key_Shared**（按 key 哈希分发给不同 consumer，兼顾顺序与并行），原文未提及，此处仅作扩展提示。

> [!note] 关键结论：选型逻辑
> - **要严格顺序** → Exclusive 或 Failover；
> - **要吞吐** → Shared（代价：**不保证全局顺序**）；
> - **既要顺序又要高可用** → Failover（主备切换，只有一个在消费）。
> 一句话：**Shared 是"并行"，Failover 是"主备"，Exclusive 是"独苗"。**

> [!question] 自测
> 同一个 topic 上，`subA`（Shared，2 个 consumer）与 `subB`（Exclusive）同时订阅，一条消息最终被消费几次？（**2 次**——subA 内分摊给 1 个 consumer，subB 那一个 consumer 也拿一份。**订阅之间是广播关系**，见 3.1。）

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> 1. Pulsar 的基本形态是什么？（pub-sub 的分布式消息平台）
> 2. 它由哪三类组件构成？各自职责是什么？
> 3. 谁负责存储消息？这个功能源自哪个项目？
> 4. ZooKeeper 在 Pulsar 中做什么？
> 5. Pulsar 如何在同一套 API 里同时支持 pub-sub 与 p2p？
> 6. 消息会广播到谁？（所有订阅者/所有订阅）
> 7. 有哪几种内建部署方式？单进程部署包含哪些组件？
> 8. Geo-replication 遇到跨集群网络故障时会怎样？为什么数据不丢？
> 9. 什么时候保证数据不丢失？（read 且 acknowledge 之后）
> 10. bookie 收到消息后做哪两件事？写到哪里？
> 11. 何种情况下才向生产者返回 ack？
> 12. 单机安装需要下载哪两个包？版本号如何？
> 13. 如何以 standalone 方式启动？
> 14. Java 客户端依赖的 artifact 名是什么？
> 15. 多个 producer/consumer 能否共享 client？
> 16. 三种订阅类型各自允许多少 consumer？消息如何分发？
> 17. 哪种订阅会破坏全局顺序？哪种适合主备高可用？

## 相关笔记

- **Apache Pulsar**
- [[消息队列]]
- **Apache BookKeeper**
- [[ZooKeeper]]
- **发布订阅**
- **消息可靠性**
- **预写日志**
- [[Kafka]]
- [[Kubernetes]]
- **跨地域复制**
- **多租户**
