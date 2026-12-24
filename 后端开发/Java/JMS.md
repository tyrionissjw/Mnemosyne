---
title: "JMS（Java Message Service）"
source: "568a850b92bd0dda.txt; eba0491b84cc61b6.txt; 5c9f06036c8beaac.txt; 39cad853c90eccef.txt; de39058129a1499f.txt; c4283e3840993a84.txt; 7cab400053464254.txt; 883d2d1d487c8069.txt; ce7070cb317e1b7d.txt"
author: ""
tags:
  - 后端开发
  - Java
  - JMS
  - 消息中间件
  - 消息队列
  - Spring
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 57313
---

# JMS（Java Message Service）

> [!abstract] 全文主线
> 本文是 **[[JMS]] 1.1** 的完整复习笔记，覆盖 9 个成员章节。主线是「**为什么需要消息传送 → 两种消息模型 → 消息本身长什么样 → 如何过滤 → 如何保证送达与事务 → 如何用 **Spring** 简化 → 如何做架构设计取舍**」。
> 核心 API 骨架只有 7 个接口：`ConnectionFactory`、`Destination`、`Connection`、`Session`、`Message`、`MessageProducer`、`MessageConsumer`——其中**只有 `ConnectionFactory` 和 `Destination` 必须用 **JNDI** 获取**，其余靠工厂方法层层创建。
> 读完应能：说出 P2P 与 Pub/Sub 在「拉取 vs 推送」「一对一 vs 一对多」「持久订阅」上的全部差异；列出 JMS 消息头字段与三种消息属性；手写消息选择器 SQL92 表达式；区分 `AUTO_ACKNOWLEDGE / CLIENT_ACKNOWLEDGE / DUPS_OK_ACKNOWLEDGE` 与事务性 Session；写出 `JmsTemplate` 发送/接收同步与异步（MDP + `MessageListenerContainer`）两种写法。

> [!note] 覆盖范围与缺失说明（重要）
> 本合集由 9 个成员文件合成，覆盖原目录：**第 1、2、3、4、5、6、7、9、11 章**。
> **原目录中不存在第 8 章与第 10 章**（语料中亦无对应文件），故本笔记**未纳入第 8、10 章内容**，此处如实标注，不做虚构补全。
> 各成员字符数：第1章 4141 / 第2章 5298 / 第3章 12479 / 第4章 5621 / 第5章 2296 / 第6章 3550 / 第7章 7205 / 第9章 13815 / 第11章 2908，合计 **57313**。

> [!info] 目录概览
> - 第1章 消息传送机制基础（1.1–1.4、1.6；**原文缺 1.5**）
> - 第2章 简单示例
> - 第3章 JMS 消息
> - 第4章 点对点消息传送模型
> - 第5章 发布订阅消息传送模型
> - 第6章 消息选择器
> - 第7章 保证消息传送和事务
> - 第9章 Spring 和 JMS
> - 第11章 消息传送设计注意事项

---

## 第1章 消息传送机制基础

> [!abstract] 本章主线
> 先讲「为什么要消息传送」（异构集成、缓解瓶颈、可伸缩性、用户效率、体系结构灵活性 5 个优点），再讲企业消息传送的**三种中间件体系结构**（集中式 / 分散式 / 混合式），然后给出 JMS 的**两种消息传送模型**（P2P / Pub/Sub），最后列出 **JMS API 的三大部分与 7 个核心接口**，并与**紧密耦合的 RPC** 做对比。

### 1.1 消息传送机制的优点

> [!tip] 本节定位
> 5 个优点，每个都要能举出具体场景，不要只背名词。

#### 1.1.1 异构集成

- **异构平台的通信和集成可能是消息传送机制最长（常）使用的情况**。
- 实现方式：消息中间件内部使用一种**集成消息桥（message bridge）**，它能使 **JMS 的一条消息转换为通用的内部格式**，以此实现 **Java 和其他语言/平台之间的无缝连接**；同时它**开发一个本机 API，供非 Java（如 C++ 等）客户端使用**。

> [!note] 异构系统集成的 4 种可选方案
> 1. 使用**数据库共享信息**
> 2. 远程调用（[[RPC]]）
> 3. Web Service
> 4. **消息传送机制**

#### 1.1.2 缓解系统瓶颈

- 瓶颈产生原因：**当某个进程跟不上对它请求的速度时**。
- 经典场景：**应用程序等待数据库连接可用或数据库锁释放，导致越来越慢**。
- 对比：
  - 同步组件处理众多请求 → 请求**一个接一个聚集阻塞**；
  - 消息传送机制 → **将请求分发给多个消息侦听组件**。

#### 1.1.3 提高可伸缩性

**两种方法：**

| 方法 | 做法 | 限制 |
|---|---|---|
| ① 增加并发消费者 | 随着队列增大，**向队列中添加多个并发消息侦听器**，用以并发处理更多请求 | — |
| ② 充分利用异步解耦 | 按异步方式解耦，**允许系统水平增长（即增加硬件）** | **消息中间件只能在系统的另一个主要瓶颈——数据库的实质限制之内进行水平扩展**。因为**即使有数千个消息侦听器，但数据库处理的并发量很低，依然导致响应慢** |

> [!warning] 反直觉结论（高频考点）
> 「加消息监听器就能无限扩容」是错的。**水平扩展的天花板在数据库**：消息层能堆几千个 listener，数据库并发上不去，整体响应依旧慢。

#### 1.1.4 提供用户效率

- 因为**异步**的方式，**许多前台交易系统在交易应用程序和后端系统之间使用这种消息传送策略**。
- 效果：**允许交易者无需等待系统响应**。
- **代价：增加了系统复杂性**。

#### 1.1.5 体系结构灵活性和敏捷性

- 消息传送机制由于使用**抽象和解耦**实现一些特性，因此**组件的替换不会影响整个系统**。

### 1.2 企业消息传送

> [!note] 关键概念（3 条）
> 1. 企业消息传送的关键：**消息通过网络从一个系统异步传送给其他系统**。异步让它**自由发送消息并持续进行处理**。
> 2. **异步消息可作为独立的自主单元**——**每条消息都是自包含的**，它**带有处理业务逻辑所需的所有数据和状态**，**包含所有必要的上下文**，以便允许接收者独立地完成它们的工作。
> 3. 基本工作模式：
> ```
> 应用程序 --------->                  ------------>
>              <--------- 消息中间件 <--------- 应用程序
> ```

**中间件体系结构分为三种：集中式、分散式、混合式。**

#### 1.2.1 集中式体系结构

- 依赖**一台消息服务器（message server）**，也称为**消息路由器（message router）**或**代理（broker）**。
- 职责：**从一个消息传送客户端向其他消息传送客户端传送消息**；**实现客户端之间的解耦**——**客户端只能看到服务器而看不到其他客户端**，允许**添加和删除客户端**。
- 拓扑：**星型拓扑结构**，适用于**小数量的网络连接**；**仍然允许系统的任何部分与其他部分进行通信**。
- 通信协议：一般使用 **TCP/IP** 在不同组件间通信。

#### 1.2.2 分散式体系结构（原文编号为 1.2.1，笔误）

> [!warning] 原文笔误标注
> 原文把本节也标为 `1.2.1`（与「集中式体系结构」重号）。按内容顺序此处应为 **1.2.2**，本笔记按 1.2.2 展开，并如实标注原文重号。

- **所有分散式体系结构都使用 IP 组播，没有设置服务器**。
- **一些服务器功能（持久性、事务和安全性）作为客户端的本地部分嵌入进来**；**消息路由通过 IP 组播委托给网络层**。
- 组播行为：**将接收到的消息重新分发（redistribute）给组内的所有成员**；所有成员是**加入 IP 组播的网络地址的客户端**。
- **每个客户端仍然要有类似服务器的功能**，如「一次而且仅仅一次」之类的消息传送语义。

#### 1.2.3 混合体系结构

- **客户端通过 TCP/IP 连接到一个守护进程，该守护进程使用 IP 组播依次和其他守护进程通信**。

> [!info] 三种体系结构一句话对比
> | 体系结构 | 服务器 | 客户端→接入 | 守护进程间 |
> |---|---|---|---|
> | 集中式 | 有（message server / router / broker） | TCP/IP | — |
> | 分散式 | **无** | IP 组播（服务器功能下沉到客户端） | — |
> | 混合式 | 有守护进程 | **TCP/IP 连守护进程** | **守护进程之间 IP 组播** |

### 1.3 消息传送模型

> [!note] 三条基本事实
> 1. JMS 支持**两种消息传送模型**：**点对点模型（P2P）** 和 **发布/订阅模型（Pub/Sub）**；这些模型又称为**消息传送域（domain）**。
> 2. **发布/订阅模型用于一对多消息广播，点对点模型用于一对一**。
> 3. 术语：消息传送客户端称为 **JMS 客户端**；消息传送系统称为 **JMS 提供者（JMS provider）**；一个 **JMS 应用程序 = 多个 JMS 客户端 + 一个 JMS 提供者** 组成的业务系统。生产消息的客户端称为**消息生产者（message producer）**，接收消息的称为**消息消费者（message consumer）**。

#### 1.3.1 点对点模型

| 特征 | 说明 |
|---|---|
| 通道 | **队列（Queue）** |
| 角色名 | 生产者 = **发送者（Sender）**，消费者 = **接收者（receiver）** |
| 收发方式 | 允许 JMS 客户端通过队列**同步和异步**发送、接收消息 |
| 拉取 vs 推送 | 传统上是**基于拉取（pull）或基于轮询（polling）**的模型——**从队列中请求消息，而不是自动将消息推送到客户端** |
| 投递语义 | **发送到队列的消息被一个且仅一个接收者所接收**，**即使可能有多个接收者在一个队列中侦听同一消息时，也是如此** |
| 支持模式 | 既支持**异步「即发即弃（fire and forget）」**，又支持**同步请求/应答** |
| 耦合性 | **比发布/订阅模型有更强的耦合性**——**发布者通常知道谁会接收消息** |
| 负载均衡 | **支持负载均衡**：允许**多个接收者侦听同一队列**并分配负载；**JMS 提供者负责管理消息只被唯一接收者消费一次** |

#### 1.3.2 发布/订阅模型

| 特征 | 说明 |
|---|---|
| 通道 | **主题（topic，虚拟通道）** |
| 角色名 | 生产者 = **发布者（publisher）**，消费者 = **订阅者（subscriber）** |
| 投递语义 | 发布到一个主题的消息**能由多个订阅者接收**；**每个订阅者都能接收每条消息的一个副本**（有时也称为**广播消息**） |
| 拉取 vs 推送 | **推送（push）模型**——消息**自动向消费者广播**，它们**无须请求或轮询主题**获得消息 |
| 耦合性 | **去耦合能力比 P2P 模型强** |

**两种订阅者（重点）：**

| 订阅者类型 | 行为 |
|---|---|
| **非持久订阅者（non-durable subscriber）** | **临时订阅类型**，**只是在主动侦听主题时才接收消息**（原文写作「接收类型」，应为「消息」） |
| **持久订阅者（durable subscriber）** | **将接收到发布的每条消息的一个副本**，**即便在发布消息时它们处于「离线」状态也是如此** |

> [!warning] 易错点
> 「持久订阅」保的是**订阅关系 + 离线期间的消息**，不是「消息永久保存」。非持久订阅者在离线期间发布的消息**永远收不到**。

### 1.4 JMS API

> [!note] API 的三大部分
> **公共 API、点对点 API、发布/订阅 API**。
> **在 JMS 1.1 中，公共 API 可被用于向一个队列或主题发送消息，或从其中接收消息**；点对点 API 专门用于**队列**，发布/订阅 API 专门用于**主题**。

**公共 API 中与发送和接收 JMS 消息相关的 7 个接口：**

| # | 接口 | 获取方式 |
|---|---|---|
| 1 | `ConnectionFactory` | **必须使用 **JNDI** 从提供者获得** |
| 2 | `Destination` | **必须使用 JNDI 从提供者获得** |
| 3 | `Connection` | 由 `ConnectionFactory` 创建 |
| 4 | `Session` | 由 `Connection` 创建 |
| 5 | `Message` | 由 `Session` 创建 |
| 6 | `MessageProducer` | 由 `Session` 创建 |
| 7 | `MessageConsumer` | 由 `Session` 创建 |

> [!warning] 高频考点（JMS 与 JDBC 的关键差异）
> **在 JMS 中，`Session` 对象保存用于消息传送的事务性工作单元，而不是 `Connection` 对象**（在 [[JDBC]] 中由 `Connection` 保存事务）。
> 这意味着：**一个应用程序通常只会有一个 `Connection` 对象，但它有一个 `Session` 对象池**。

#### 1.4.1 点对点 API

基于队列的接口：**`QueueConnectionFactory`、`Queue`、`QueueConnection`、`QueueSession`、`Message`、`QueueSender`、`QueueReceiver`**。
其中 **`QueueConnectionFactory` 和 `Queue` 同样必须从 JNDI 获取**。

#### 1.4.2 发布/订阅 API

基于主题的接口：**`TopicConnectionFactory`、`Topic`、`TopicConnection`、`TopicSession`、`Message`、`TopicPublisher`、`TopicSubscriber`**。

> [!info] 建议复习原书图表：JMS API 三大部分对照
> 核心结论：**公共 API 与两套域专用 API 是「JMS 1.1 统一后的通用层」与「JMS 1.0.2 遗留的域专用层」的关系**；7 个接口一一对应（`ConnectionFactory`/`QueueConnectionFactory`/`TopicConnectionFactory` 等），**只有 `Message` 在两套 API 中完全共用**。

### 1.6 RPC 和异步消息传送

> [!warning] 原文编号缺失
> 原文从 1.4.2 直接跳到 **1.6，缺 1.5**，此处如实标注。

#### 1.6.1 紧密耦合的 RPC

- **紧密耦合的 RPC 模型最为成功的一个领域就是构建 3 层或 n 层应用程序**：**表示层（第一层）使用 RPC 和中间层（第 2 层）的业务逻辑进行通信，访问位于后端的（第 3 层）的数据**。
- **J2EE 平台就是这种**模型。
- 行为特征：**RPC 视图模仿在一个进程中运行的某个系统的行为**。调用一个远程过程时，**调用者被阻塞，直到该过程完成并将控制权返回给调用者**。从开发角度看，**这种同步模型使得该系统就好像运行在一个进程当中**，工作依次完成，同时**确保以预定顺序完成**。
- **RPC 同步的本质特性将客户端和服务器二者紧密耦合**——因为客户端已经阻塞，直到服务器做出响应。
- 后果：**RPC 紧密耦合的本质特性导致出现了相互高度依赖的系统，一个系统失效会对其他系统产生影响**。在**系统对系统**的场景中，**RPC 的耦合是一个严重缺陷**。

#### 1.6.2 企业消息传送

| # | 结论 |
|---|---|
| 1 | 消息传送机制的一个基本思想：**应用程序之间的通信应该采用异步，不会出现阻塞现象**，消息客户端**在消息发出后可以做其他事** |
| 2 | **每个子系统不和其他系统耦合**；某个子系统出现故障，**并不妨碍其他系统运行**——JMS 提供的是一种**松散耦合的环境** |
| 3 | 如果一个系统宕机，可能导致内部系统的故障逐渐放大。考虑到这个因素，**JMS 提供保证传送方式**，它可以确保**即便发生局部故障，预定消费者也会接收这条消息**，因为**它有保存并转发（store-and-forward）机制** |

> [!note] 核心对比
> | 维度 | RPC | 消息传送 |
> |---|---|---|
> | 通信方式 | 同步阻塞 | **异步，不阻塞** |
> | 耦合度 | 紧密耦合（客户端阻塞等服务器） | **松散耦合** |
> | 时序保证 | 预定顺序完成 | 无全局顺序保证（按消息自主单元处理） |
> | 故障影响 | 一个系统失效影响其他系统 | **子系统故障不妨碍其他系统**；**有保存并转发保证送达** |

---

## 第2章 简单示例

> [!abstract] 本章主线
> 用一个 **Chat（聊天室）示例**走通 **发布/订阅模型** 的完整编码流程：`jndi.properties` 配置 → `InitialContext` 查找受管对象 → 建 `TopicConnection` → 建两个 `TopicSession` → 查 `Topic` → 建 `TopicPublisher` / `TopicSubscriber` → 注册 `MessageListener`。最后点出 **JMS 的线程限制**（一个 Session 不能同时跑在多个线程里）。
> 示例 JMS 提供者是 **ActiveMQ 5.2.0**（`activemq-all-5.2.0.jar`），JMS 规范包 `jms-11.jar`。

> [!warning] 原文结构标注
> 原文本章**直接从 `2.1.1` 开始**，未见 `2.1` 这一级标题；本笔记保留 `2.1.1 / 2.1.2 / 2.1.3` 三级编号。

### 2.1.1 从 Chat 示例开始（使用发布/订阅模型）

#### 2.1.1.1 使用 JNDI 构建 TopicConnectionFactory 和 Topic 对象

**① 在类路径上创建 `jndi.properties` 文件：**

```properties
java.naming.factory.initial = org.apache.activemq.jndi.ActiveMQInitialContextFactroy
java.naming.provider.url = tcp://localhost:61616
java.naming.security.principal = system
java.naming.security.credentials = manager

ConnectionFactoryNames = TopicCF
topic.topic1 = jms.topic1
```

| 属性 | 值 | 含义 |
|---|---|---|
| `java.naming.factory.initial` | `org.apache.activemq.jndi.ActiveMQInitialContextFactroy` | 初始化上下文工厂类 |
| `java.naming.provider.url` | `tcp://localhost:61616` | 提供者 URL（ActiveMQ 默认 61616） |
| `java.naming.security.principal` | `system` | 用户名 |
| `java.naming.security.credentials` | `manager` | 密码 |
| `ConnectionFactoryNames` | `TopicCF` | 连接工厂的 JNDI 名 |
| `topic.topic1` | `jms.topic1` | 把 JNDI 名 `topic1` 映射到物理主题 `jms.topic1` |

> [!warning] 原文笔误标注
> `ActiveMQInitialContextFactroy` 中的 `Factroy` 为原文拼写错误，**正确应为 `ActiveMQInitialContextFactory`**。此处照原文保留并标注。

- 该文件包含 **JMS 提供者的 JNDI 连接信息**：初始化上下文工厂类、提供者 URL、用户名及密码。
- **每个厂商有不同的上下文工厂类和 URL 名称**，用于连接服务器。

**② 在 `ACTIVEMQ_HOME/conf` 目录下修改 `activemq.xml`，添加 `destinations` 元素：**

```xml
<destinations>
    <topic name="topic1" physicalName="jms.topic1" />
</destinations>
```

- 表示使用的主题是 `topic1`（其物理名为 `jms.topic1`）。

**③ 编译前置条件**：在配置并启动 JMS 服务器之后，编译程序时需在类路径中加入 **`jms-11.jar`** 和 **JMS 提供者所需的 JAR**（本例是 ActiveMQ 的 **`activemq-all-5.2.0.jar`**）。

### 2.1.2 源码分析

#### 2.1.2.1 获得一个 JNDI 连接

- **JNDI 是一个与具体实现无关的 API，用于目录和命名服务系统**。
- JMS 中使用**一个目录服务**访问 `ConnectionFactory` 和 `Destination`（主题或队列，它们是 JMS 中的虚拟通道）对象——**这两个对象是使用 JMS API 无法获得的对象**。
- JNDI 为获得这两个对象提供了一种**方便、位置透明、可配置且可移植**的机制；**这些对象也称为 JMS 受管（JMS-administered）对象**。

```java
// 获得一个 JNDI 连接使用 jndi.properties 文件
InitialContext ctx = new  InitialContext();
TopicConnectionFactory connFactory = (TopicConnectionFactory)ctx.lookup(topicFactory);
TopicConnection connection = connFactory.createTopicConnection();
TopicSession pubSession = connection.createTopicSession(false, Session.AUTO_ACKNOWLEGE);
TopicSession subSession = connection.createTopicSession(false, Session.AUTO_ACKNOWLEGE);
Topic chatTopic = (Topic)ctx.lookup(topicName);
TopicPublisher publisher = pubSession.createPublisher(chatTopic);
TopicPublisher subscriber = pubSession.createSubscriber(chatTopic, null, true);
```

> [!warning] 原文笔误标注（本段共 3 处，务必留意）
> 1. `Session.AUTO_ACKNOWLEGE` 拼写漏了一个 `D`，**正确常量是 `Session.AUTO_ACKNOWLEDGE`**。
> 2. 最后一行 `TopicPublisher subscriber = pubSession.createSubscriber(...)`：**`createSubscriber()` 返回的是 `TopicSubscriber`，却被声明成 `TopicPublisher`**，且**用的是 `pubSession` 而不是 `subSession`**——与前文「创建两个会话」的设计意图矛盾。**原文此处类型与会话均不一致，如实标注。**
> 3. 后文 `Topic chatTopic = (topic)jndi.lookup(topicName);` 中 `(topic)` 小写，应为 `(Topic)`。

#### 2.1.2.2 解读 JNDI

| # | 要点 |
|---|---|
| ① | **JNDI 是一个标准的 Java 扩展**，提供统一 API 访问多种目录和命名服务。**类似 JDBC 可以访问多种不同数据库** |
| ② | **命名服务**将名称和受管对象、分布式对象、文件和设施关联起来，可用简单名称访问它们；允许打印机、分布式对象、**JMS 受管对象**按**类似文件系统的层次**组织。**目录服务是一种更为复杂的命名服务** |
| ③ | **JNDI 的优点**是提供一个**隐藏了命名服务细节的抽象**，使得**客户端高度可移植** |
| ④ | **JNDI 既是虚拟的，又是动态的** |

**「虚拟」的含义**：允许**一个命名服务和另一个命名服务相互连接**；可以使用 JNDI，通过文件、打印机、JMS 受管对象的目录，以及命名服务虚拟连接之后的其他资源目录，**实现向下钻取**；**用户并不知道或不关心该目录的实际位置**，管理员可以**创建多个物理位置不同的虚拟目录**。

**「动态」的含义**：允许特定类型的命名和目录服务所使用的 **JNDI 服务提供者在运行时动态加载**；JNDI 将**一个特定类型的命名服务或目录服务映射为标准的 JNDI 接口**。

> [!warning] 原文笔误标注
> 本段原文多处把 JNDI 写成 **`JDNI`**（如「JDNI 既是虚拟的」「JDNI 将一个特定类型……」），为原文拼写错误，本笔记统一写作 JNDI。

**`InitialContext`**：
- **所有 JNDI 查找的起始点**，类似文件目录的根目录。
- 提供一个**到目录服务的网络连接**。
- 其属性可以**直接使用 `Properties` 对象配置**，或**在类路径中的一个 `jndi.properties` 中配置**。

#### 2.1.2.3 TopicConnectionFactory

- 它是一个**受管对象**，**配置因每家厂商不同而不同**。一个系统管理员可能选择**部署几个不同的 `TopicConnectionFactory` 对象，每个对象有自己的配置和 JNDI 命名**。
- **两个重载版本的 `createTopicConnection()`：**

```java
public interface TopicConnectionFactory extends  ConnectionFactory {
    public TopicConnection createTopicConnection() throws JMSException, JMSSecurityException;
    public TopicConnection createTopicConnection(String name, String passwd)
            throws JMSException, JMSSecurityException;
}
```

> [!warning] 易错点
> **无参数方法的行为取决于 JMS 提供者**：一些提供者假定 JMS 客户端在**匿名安全性上下文**之内连接，其他提供者则可能假定**凭证从 JNDI 或当前线程获得**。不要假定它一定等价于匿名连接。

#### 2.1.2.4 TopicConnection

- `TopicConnection` 表示**和消息服务器的一个连接**。从 `TopicConnectionFactory` 中创建的每个 `TopicConnection` 就是**和服务器的唯一连接**（**实际的物理连接可能唯一也可能不唯一，逻辑上唯一**）。
- 一个 JMS 客户端**可能**从同一连接工厂创建多个连接，但**这种情况不常用，因为连接开销过大**；**一般从同一连接创建多个 `Session` 对象更高效**。

```java
public interface Connection {
    public void start() throws JMSException;
    public void stop() throws JMSException;
    public void close() throws JMSException;
    ...
}
public interface TopicConnection extends Connection {
    public TopicSession createTopicSession(boolean transacted, int acknowledgeMode)
    throws JMSException;
}
```

| 方法 | 行为 |
|---|---|
| `start()` | 将**到达的消息流变为 "on" 状态**，**允许这些消息被客户端接收**。**必须在建立订阅者之后再 `start()`**，因为一旦 `start()` 被调用，消息就能从主题流入 |
| `stop()` | **阻塞到达的消息流**，直到再次调用 `start()` 为止 |
| `close()` | 关闭连接消息服务器的 `TopicConnection`；**关闭 `TopicConnection` 将关闭和该连接有关的所有对象，包括 `TopicSession`、`TopicPublisher` 和 `TopicSubscriber` 等** |

> [!warning] 易错点
> **`start()` 的时机**：先建订阅者、再 `start()`，否则可能漏掉先到的消息。这是 Pub/Sub 示例代码里最容易搞错的顺序。

#### 2.1.2.5 TopicSession

聊天室程序创建了**两个会话对象**：

```java
TopicSession pubSession = connection.createTopicSession(false, Session.AUTO_ACKNOWLEDGE);
TopicSession subSession = ...
```

| 参数 | 含义 |
|---|---|
| `boolean transacted` | 表明 **Session 对象是不是事务性的** |
| `int acknowledgeMode` | 客户端使用的**确认模式**。`Session.AUTO_ACKNOWLEDGE` 表示**自动确认** |

> [!note] 什么是「确认」
> **确认就是通知消息服务器：客户端已经接收到消息。**

- **一个客户端可以创建多个 `TopicSession` 对象**，对**发布者、订阅者及其相关事务提供细粒度控制**。

#### 2.1.2.6 Topic

`Topic` 是**类似 `TopicConnectionFactory` 一样的受管对象**：

```java
InitialContext jndi = new InitialContext(env);
...
Topic chatTopic = (Topic)jndi.lookup(topicName);
```

- `Topic` 对象是**消息服务器上一个实际主题的句柄或标识符**，该主题称为**物理主题**。一个**物理主题就是多个客户端订阅和发布消息的一条电子通道**。
- 类比：**一个主题类似一个新闻组服务器**——当一条消息被发送到一个新闻组服务器时，它就会**传送给所有订阅者**。
- `Topic` 对象**封装了一个厂商指定的名称**，用来在消息传送服务器中标识一个物理主题；通过 **`getTopicName()`** 可以得到。

#### 2.1.2.7 TopicPublisher

```java
Topic chatTopic = (Topic)jndi.lookup(topicName);
TopicPublisher publisher = pubSession.createPublisher(chatTopic);
TextMessage msg = pubSession.createTextMessage();
msg.setText("aaa");
publisher.publish(msg);
```

- 用途：**将消息传送给一个消息服务器上的特定主题**。
- **`publish()` 方法是异步传送消息给主题**——**`TopicPublisher` 不会一直阻塞或等到所有订阅者都接收消息**。

> [!warning] 原文笔误标注
> 原文写作 `meg.setText("aaa");`（`meg` 少了一个 `s`），正确应为 `msg.setText("aaa")`。

#### 2.1.2.8 TopicSubscriber

```java
Topic chatTopic = (Topic)jndi.lookup(topicName);
TopicSubscriber subscriber = subSession.createSubscriber(chatTopic, null, true);
```

| 参数位置 | 含义 |
|---|---|
| 第 1 个 | 目标 `Topic` |
| 第 2 个 | **消息选择器**，用于**过滤特定消息**（此处传 `null` 表示不过滤） |
| 第 3 个 | **是否接收自己的消息**（`true` = 接收本地发布的消息；传 `true` 时自己发的消息自己也能收到） |

**异步接收：进程内 Java 事件模型**

- JMS 的发布/订阅模型包括一个**用于处理输入消息的进程内（in-process）Java 事件模型**，类似**事件驱动模型**。
- **不必轮询服务器**，使用**侦听器接口 `MessageListener`** 向 `TopicSubscriber` 注册。

```java
public interface MessageListener {
    public void onMessage(Message message);
}
subscriber.setMessageListener(listener);
```

> [!warning] 两条限制 + 一处笔误
> 1. **`TopicSubscriber` 只能有唯一一个 `MessageListener` 对象**（`setMessageListener` 是覆盖式设置，不是追加）。
> 2. 原文「不必轮休服务器」中的「轮休」应为「**轮询**」，为原文笔误。
> 3. 原文 `MessageLisnter` 为拼写错误，正确为 `MessageListener`。

### 2.1.3 会话和线程

> [!note] 核心结论（必背）
> 上面的例子设置**两个单独会话 `pubSession` 和 `subSession`**，是因为 **JMS 强制实行线程限制**：**按照 JMS 规定，一个会话不能同时在一个以上的线程中运行**，因为 **`Session` 不具备线程安全性**。

> [!warning] 易错点
> **`Connection` 可跨线程共享，`Session` 不可以。** 多线程并发收发要**为每个线程开独立 Session**（这也是「一个 Connection + 一个 Session 池」模式的由来）。

---

## 第3章 JMS 消息

> [!abstract] 本章主线
> JMS 消息的**三段结构**：**消息头（Header）** + **消息属性（Properties）** + **消息体（有效负载 / Payload）**。
> 消息头分**自动分配**（7 个：`JMSDestination`、`JMSDeliveryMode`、`JMSMessageID`、`JMSTimestamp`、`JMSExpiration`、`JMSRedelivered`、`JMSPriority`）与**开发者分配**（3 个：`JMSReplyTo`、`JMSCorrelationID`、`JMSType`）；属性分**应用程序特定 / JMS 定义 / 提供者特定**三类；消息体有 **6 种类型**（`Message`、`TextMessage`、`StreamMessage`、`MapMessage`、`ObjectMessage`、`BytesMessage`）。
> 最后讲**只读消息**与**3 种客户端确认模式**。

> [!note] JMS 消息 vs RPC（开场 4 条定性）
> 1. 一条 JMS 消息**携带有应用程序数据，并能够提供事件通知**。
> 2. 在基于 RPC 的系统（如 RMI）中，一条消息就是**执行一个方法或过程的一个命令**，它将**阻塞发送者直到一个应答被接收**。
> 3. **一个 JMS 消息并不是一个命令**——它**传输数据并告诉接收者，它并不指示接收者做什么，发送者也不会等待响应**。
> 4. **`Message` 对象有 3 个部分：消息头、消息属性、消息自身（称为有效负载或消息体）**。有效负载可能**非常结构化**（`StreamMessage`、`BytesMessage`），也可能**相当非结构化**（`TextMessage`、`ObjectMessage`）。消息可以**携带数据 + 事件**，或**仅仅作为系统的事件通知**。
>
> **消息头的作用**：提供与消息有关的**元数据**——描述**消息由谁创建、何时创建、数据的有效长度**等，还包括**目的地（队列或主题）的路由信息、消息如何被确认**等。**JMS 消费者还可以使用一种称为消息选择器的特殊过滤机制，基于特定的消息头和属性值来接收消息。**

### 3.1 消息头

- **每条 JMS 消息都有一组标准的消息头，每个消息头都由一组 getter 和 setter**，形如 **`setJMS<HEADER>()` 和 `getJMS<HEADER>()`**。
- **JMS 消息头分为两大类：自动分配的消息头 和 开发者分配的消息头。**

#### 3.1.1 自动分配的消息头

> [!warning] 核心考点（极易考）
> 1. 自动分配的消息头**由 JMS 提供者设置，使用 set 函数是没有意义的**。
> 2. 但**并非无法控制**——一些自动分配的消息头可以**在创建 `Session` 和 `MessageProducer` 时由开发者通过编程方式设置**。
> 3. **除了 `JMSReplyTo`、`JMSCorrelationID` 和 `JMSType` 之外，JMS 提供者会重写每个消息头**。因此：**当你通过 set 方法直接设置消息头属性使消息过期时，该消息实际上永远不会失效**（因为会被提供者重写覆盖）。

##### 3.1.1.1 JMSDestination

- 使用一个 **`Topic` 或 `Queue` 对象来标识目的地**，二者都是 `Destination` 类型。

```java
Topic destination = (Topic)message.getJMSDestination();
```

**为什么重要**：对于**从一个以上的主题或队列中消费消息**的 JMS 客户端，识别消息的目的地非常重要——例如 `MessageListener` 对象可能侦听多个消费者，从一个以上主题或队列接收消息，此时用 `JMSDestination` 标识消息来自哪一个主题：

```java
public void onMessage(Message msg) {
    TextMessage textMsg = (TextMessage)msg;
    String text = textMsg.getText();
    Topic topic = (Topic)textMsg.getJMSDestination();
}
```

**何时设置**：由 JMS 提供者在**消息传送时自动设置**，通常**在创建发布者（生产者）时指定**：

```java
Queue queue = (Queue)ctx.lookup(queueName);
QueueSender queueSender = session.createSender(queue);
...
Topic topic = (Topic)ctx.lookup(topicName);
TopicPublisher topicPublisher = session.createPublisher(topic);
```

> [!warning] 易错点
> **如果创建生产者时不带 `Destination`，那么在每个 `send()` 操作时必须带上**：
> ```java
> Queue queue = (Queue)ctx.lookup(queueName);
> QueueSender queueSender = session.createSender();
> queueSender.send(queue, message);
> ```

##### 3.1.1.2 JMSDeliveryMode

**两种传送模式：**

| 模式 | 语义 | 故障时 |
|---|---|---|
| **持久性（PERSISTENT）** | 一条持久消息应该被传送「**一次且仅一次**」 | **如果 JMS 提供者出现故障，该消息并不丢失，它会在服务器恢复后再次传送** |
| **非持久性（NON_PERSISTENT）** | 一条非持久消息**最多只会传送一次** | **如果 JMS 提供者出现故障，消息可能丢失** |

```java
int deliverymode = message.getJMSDeliveryMode();
if (deliverymode == javax.jms.DeliveryMode.PERSISTENT) {
    ...
} else if (deliverymode == javax.jms.DeliveryMode.NON_PERSISTENT) {
    ...
}
```

- 传送模式可以使用**生产者（`TopicPublisher` 或 `QueueSender`）上的 `setJMSDeliveryMode()`** 方法设定。
- **一旦为 `MessageProducer` 设置了传送模式，它会应用到该生产者发出的所有消息。默认是 `PERSISTENT`。**

```java
TopicPublisher tp = TopicSession.createTopicPublisher();
tp.setDeliveryMode(javax.jms.DeliveryMode.PERSISTENT);
```

> [!note] 单条消息可覆盖
> 在消息发送期间，**可以为单条消息重写消息生产者的传送模式**，因此**消息生产者可以向同一目的地传送持久性和非持久性消息的混合体**：
> ```java
> Message msg = topicSession.createMessage();
> topicPublisher.publish(message, DeliveryMode.PERSISTENT, 5, 0);
> ```
> `publish(message, deliveryMode, priority, timeToLive)` 四个参数依次是：消息、传送模式、优先级、生存时间。

> [!warning] 易错点
> 原文明确：**在持久化或非持久化这两种传送模式中，消息服务器都不会将一条消息向同一消费者发送一次以上**（不过可以通过技术绕开）。

##### 3.1.1.3 JMSMessageID

- 类型：**`String`**；作用：**唯一标识一条消息**；**唯一 ID 由不同厂商不同实现**。

```java
String messageid = message.getJMSMessageID();
```

- **`JMSMessageID` 必须以 `ID` 开头**，其余部分可以是任意字符。
- **性能优化**：如果 JMS 应用程序不需要唯一 ID，可在客户端设置 **`setDisableMessageID(true)`**（在 `topicPublisher` / `queueSender` 上）：
  - JMS 提供者**不需要为每条消息生成唯一 ID**，可**缩短消息处理时间**；
  - 此时调用 **`getJMSMessageID()` 返回 `null`**。

##### 3.1.1.4 JMSTimestamp

- 由 **`MessageProducer` 在调用 `send()` 操作时自动设置**。
- **是调用发送操作时的大致时间**——因为**有时消息不会立即传送给消息服务器，而 `JMSTimestamp` 在 `send()` 操作时就已填充**，因此**有误差**。

```java
// 1. 得到发送时间
long timestamp = message.getJMSTimestamp();
// 2. 得到系统现有时间
long current = System.currentTimeMillis();
// 3. 相减
current - timestamp
```

- 可通过 **`setDisableMessageTimestamp`** 禁用，**使消息大小减小至少 8 个字节（一个 long 值大小）**，从而**减少网络流量**。
- **不过这是一个可选项，有可能无论是否调用，厂商都会设置。**

##### 3.1.1.5 JMSExpiration

- 作用：**防止把过期的消息传送给消费者**。

```java
long timeToLive = message.getJMSExpiration();
```

- 消息的有效期**以毫秒为单位**，使用 **`setTimeToLive()`** 在生产者上定义：

```java
TopicPublisher topic = topicSession.createTopicPublisher();
topic.setTimeToLive(3600000); // 1000*60*60 = 1h（只能用该方法设置，而不是 setJMSExpiration）
```

| 要点 | 说明 |
|---|---|
| 默认值 | **`timeToLive` 设为 `0` 表示消息永远不过期** |
| 单条覆盖 | 可用 `publish()` / `send()` 设置：`topicPublisher.publish(message, DeliveryMode.PERSISTENT, 5, 3600000);` |
| 时钟问题 | **有可能客户端和服务器的时间不同步**，时间戳**能否跨客户端同步取决于厂商** |

> [!warning] 易错点
> 设置有效期**必须用 `setTimeToLive()`，不能用 `setJMSExpiration()`**——后者会被 JMS 提供者重写（见 3.1.1 开头的规则）。

##### 3.1.1.6 JMSRedelivered

- 含义：**表示该消息会被重新传送给消费者**。
- 触发条件：**如果消费者未能确认先前传送的消息，或者 JMS 提供者并不确定消费者是否已经接收到该消息时**，就可将这条消息标记为**重新传送 `true`**；否则没有重新传送，就是 **`false`**。
- 行为：**如果消费者没有确认消息，那么消息服务器可以尝试重新传送该消息。**
- **一般都为 `false`。**

##### 3.1.1.7 JMSPriority

| 优先级范围 | 类别 |
|---|---|
| **0–4** | **普通优先级** |
| **5–9** | **加急优先级** |

- **消息服务器按照优先级传送**；**默认值是 `4`**。
- 在 JMS 客户端上使用 **`setPriority()`** 设置：

```java
TopicPublisher tp = TopicSession.createTopicPublisher();
tp.setPriority(9);
```

- 也可以在消息发送时重新设置每条消息的优先级（**不使用生产者的设置**）：

```java
// 将优先级设置为 5
topicPublisher.publish(message, DeliveryMode.PERSISTENT, 5, 3600000);
```

#### 3.1.2 开发者分配的消息头

> [!note] 设置时机
> 这些消息头**必须在生产者传送该消息之前，在 `Message` 对象上显式设置**。

##### 3.1.2.1 JMSReplyTo

- 场景：**有些情况下，一个 JMS 消息生产者可能要求消费者对一条消息作出应答**。
- 内容：**包含一个 `javax.jms.Destination`，标明了 JMS 消费者应该应答的地址**。

```java
message.setJMSReplyTo(topic);
```

- 有时，**JMS 客户端想要消费者对 JMS 客户端建立的一个临时主题作出应答**。
- **路由选择用途**：通常可用于**工作流程序**——一条消息代表若干个 JMS 客户端同时处理的某些任务，如一个订单消息可能由**销售客户端**处理，接着是**存货客户端**等；**每个客户端完成订单数据时，使用 `JMSReplyTo` 地址向下一个环节传送消息**。

##### 3.1.2.2 JMSCorrelationID

- 用途：**将当前消息和先前某些消息或应用程序特定的 ID 关联起来**。
- **大多数情况，`JMSCorrelationID` 用于将一条消息标记为「`JMSMessageID` 标识的上一条消息」的应答**；**通常与 `JMSReplyTo`、`JMSMessageID` 结合使用**。

```java
public void onMessage(Message message) {
    TextMessage textMessage = (TextMessage)message;
     Queue replyQueue = (Queue)textMessage.getJMSReplyTo();

     Message replyMessage = session.createMessage();
     replyMessage.setJMSCorrelationID(message.getJMSMessageID());
     sender.send(replyQueue, replyMessage);
}
```

- **应答匹配机制**：在客户端接收应答时，JMS 客户端会把**新消息的 `JMSCorrelationID`** 与**它以前发送的消息的对应 `JMSMessageID`** 匹配，以便了解哪条消息接收到了应答。
- **`setJMSCorrelationID` 可以是任何值，而不仅限于 `JMSMessageID`**。
- 可用 **`setJMSCorrelationIDAsBytes(byte[] arg)`** 用于 **JMS 提供者和遗留系统消息交互**，**但该方法不一定得到支持**。

> [!warning] 原文笔误标注
> 原代码写作 `textMessage.getJMSRelyTo()`（漏了 `p`）与 `Message relpyMessage`（`relpy` 拼写倒置），正确分别为 `getJMSReplyTo()` 与 `replyMessage`。本笔记已还原。

##### 3.1.2.3 JMSType

- **由 JMS 客户端设置的一个可选消息头**。
- 主要作用：**标识消息结构和有效负载的类型**。
- **这个消息头并未指明正在发送的消息类型（`MapMessage`、`TextMessage` 等）**。
- **一些消息提供者需要对每条消息定义一个消息定义，该方法就是设置消息定义。**

### 3.2 消息属性

> [!note] 三条定性
> 1. 消息的属性**就像可以分配给一条消息的附加消息头一样**；允许开发者**添加有关消息的不透明附加信息**；还**用于暴露消息选择器在消息过滤时使用的数据**。
> 2. `Message` 接口为读取和写入属性提供了若干 getter/setter。**消息的属性值类型只能是：`String`、`boolean`、`byte`、`double`、`int`、`long` 或 `float`**。
> 3. **消息属性有 3 种基本类型：应用程序特定的属性、JMS 定义的属性、提供者特定的属性。** 前一类由开发者添加，**JMS 扩展和提供者特定的属性大多数由 JMS 提供者自动添加到附加消息头**。

#### 3.2.1 应用程序特定的属性

- **在消息传送之前手动设置**；**不存在预定义的应用程序属性**。

```java
TextMessage message = pubSession.createTextMessage();
message.setText(text);
message.setStringProperty("username", username);
pubSession.publish(message);
```

**`Message` 上的属性相关方法：**

| 方法 | 说明 |
|---|---|
| `void setObjectProperty(String name, Object value) throws JMSException`<br>`Object getObjectProperty(String name) throws JMSException` | **要求 `Object` 的数据类型为：基本类型的包装类型或 `String`，不能是其他 Java 对象** |
| `clearProperties()` | **删除一条消息的所有属性**，之后可以重新添加属性 |
| `Enumeration getPropertyNames() throws JMSException` | 获取该消息**所有属性的名称枚举** |
| `boolean propertyExists(String name) throws JMSException` | 判断属性是否存在 |

> [!warning] 只读规则（高频考点）
> 1. **一旦消息发送以后，它就变成只读属性**——**消费者和生产者都无法修改它的属性**。
> 2. 如果消费者试图设置某个属性，**该方法抛出 `javax.jms.MessageNotWriteableException`**。
> 3. **破解办法**：调用 **`clearProperties()`** 方法删除一条消息的所有属性，以便能够添加新的属性。

> [!warning] 原文笔误标注
> 原文方法名写作 `propertiesExists(...)`，JMS 实际方法名为 **`propertyExists(...)`**（单数 property），此处已还原并标注。

#### 3.2.2 JMS 定义的属性

- **通过与应用程序一样的设置方法设置**，如 `setStringProperty` 等。
- **只有部分属性需要 JMS 提供者提供支持**：用于**聚合消息**的两个属性。

```java
message.setStringProperty("JMSXGroupID", "ERF-001");
```

> [!warning] 原文笔误标注
> 原文写作 **`JMXGroupID` 和 `JMXGroupSeq`**（字母 `X` 前是 `JM` 后接 `X`），JMS 规范中实际前缀为 **`JMSX`**（`JMSXGroupID` / `JMSXGroupSeq`）。原文写成 `JMX`（少了 `S`），此处如实标注。

#### 3.2.3 提供者特定的属性

- **格式：`JMS` + 属性名称**（即 **`JMS_<name>`** 形式，由具体厂商自行定义）。

### 3.3 消息类型

> [!note] 规范强制项
> **Java 消息服务定义了 6 种提供者必须支持的 `Message` 接口类型**：**`Message`、`TextMessage`、`StreamMessage`、`MapMessage`、`ObjectMessage`、`BytesMessage`**。

> [!info] 6 种类型速查表
> | 类型 | 有效负载 | 结构化程度 | 典型用途 |
> |---|---|---|---|
> | `Message` | **无**（仅头 + 属性） | — | 纯事件通知 |
> | `TextMessage` | `String` | 非结构化 | 文本/XML/JSON |
> | `ObjectMessage` | **`Serializable` Java 对象** | 非结构化 | Java 间对象交换 |
> | `BytesMessage` | **原始类型字节流** | 结构化 | 跨语言/遗留系统、路由 |
> | `StreamMessage` | **Java 原始类型数据流**（带类型信息） | 结构化 | 需类型安全的流 |
> | `MapMessage` | **名/值对** | 结构化 | 类似 `Properties` 的键值负载 |

#### 3.3.1 Message

- **最简单的类型 `javax.jms.Message`，它担当了其他消息类型基础接口的角色**。

```java
// 创建并发送
Message msg = Session.createMessage();
publisher.publish(message);
..
// 消费者接收消息
public void onMessage(Message messg) {
    // 无有效负载，仅用于事件通知
}
```

- **这种类型的消息仅仅包含 JMS 消息头和消息属性，仅用于事件通知。**
- 示例：**广播通知某个特定类中的一个异常（不含有负载的异常文本）**：

```java
// 发送异常
try  {
    ...
} catch(Exception up) {
    Message message = Session.createMessage();
    message.setProperty("Exception", up.getMessage());
    publisher.publish(message);
    throw up;
}
// 接收异常
..
public void onMessage(Message message) {
    String except = message.getStringProperty("Exception");
}
```

> [!warning] 原文笔误标注
> 第一段代码声明 `Message msg = ...` 却 `publisher.publish(message)`，且 `onMessage(Message messg)` 参数拼作 `messg`；**原文变量命名不一致，如实标注**。

#### 3.3.2 TextMessage

```java
public interface TextMessage extends Message {
    public String getText() throws JMSException;
    public void setText(String payload) throws JMSException, MessageNotWriteableException;
}
```

- **携带 `String` 类型作为有效负载。**
- 创建方式（两种）：
  - `createTextMessage()` 创建空的 `TextMessage`，之后用 `message.setText("xxx")` 设值；
  - `createTextMessage(String msg)` 直接带内容创建。
- **消费者接收时用 `getText()` 提取。如果传送的 `TextMessage` 没有负载，返回 `null`。**

#### 3.3.3 ObjectMessage

```java
public interface ObjectMessage extends Message {
    public Serializable getObject() throws JMSException;
    public void setObject(Serializable payload) throws JMSException, MessageNotWriteableException;
}
```

- **携带一个可序列化 Java 对象作为有效负载**，用于 **Java 对象交换**。
- 创建方式同样有**带参数与不带参数**两个工厂方法。

```java
Order order = new Order();
ObjectMessage objmsg = Session.createObjectMessage();
objmsg.setObject(order);
queueSender.send(objmsg);
```

```java
public void onMessage(Message message) {
    try {
        ObjectMessage objmsg = (ObjectMessage)message;
        Order order = (Order)objmsg.getObject();
        ...
    } catch(JMSException jmes) {
        ...
    }
}
```

> [!warning] 两条硬性要求（必背）
> 1. **使用 `ObjectMessage` 要求消息生产者和消费者必须都是 JMS 兼容的**（即为 Java 平台而编写的）。
> 2. **负载类定义必须对 JMS 生产者和消费者的虚拟机都可用，即该类必须在 JMS 的类路径上。**

> [!warning] 原文笔误标注
> 原文发送处写作 `queueSender.send(objMessage);`，而声明变量名为 `objmsg`（`ObjectMessage objmsg = ...`），**前后不一致**，本笔记统一为 `objmsg`。

#### 3.3.4 BytesMessage

- **携带一组原始类型的字节流作为有效负载**，使用**二进制格式**交换数据（因为这种格式无法使用其他 `Message` 类型）。
- 方法以 **`writeXxx` / `readXxx`** 为标准，类似 **`java.io.DataInputStream` / `DataOutputStream`**；调用写入方法时，**将原始类型数据转换为它的字节表示，并添加到该字节流上**。

```java
BytesMessage bytesMessage = Session.createBytesMessage();
bytesMessage.writeChar('R');
bytesMessage.writeInt(10);
bytesMessage.writeUTF("OReilly");
queueSender.send(bytesMessage);
```

```java
public void onMessage(Message msg) {
    try {
        BytesMessage bytesMessage = (BytesMessage)msg;
        char c = bytesMessage.readChar();
        int i = bytesMessage.readInt();
        String s = bytesMessage.readUTF();
    } catch(JMSException ex) {
        ..
    }
}
```

**7 条要点：**

| # | 要点 |
|---|---|
| 1 | 负载是**原始类型字节流** |
| 2 | 方法形如 `writeXxx` / `readXxx`，语义类似 `DataInputStream` / `DataOutputStream` |
| 3 | **读取时可以使用任意类型来读取，但可能导致数据错误**——**最好使用与写入时相同的数据类型，并以同样的顺序读取** |
| 4 | 读取 `String` 值时，使用**基于 UTF-8 格式**的方法——它是**有效传输和存储 Unicode 文本数据的标准格式** |
| 6 | 除原始类型方法外，还有一个**单独的 `writeObject()`** 方法，用于 **`String` 对象和原始包装器**（`Byte`、`Boolean`、`Character`、`Short` 等）；**这些值写入时会被转换为它们原始数据类型的字节格式**；**如果到运行时还不清楚要写入的数据类型，可以使用 `writeObject()`** |
| 7 | **`reset()`** 方法：**将流指针返回到字节流的起始位置，并将 `BytesMessage` 设为只读模式**，使其字节流内容无法进一步修改；**在 `BytesMessage` 传送时始终被隐式设置，也可以显式设置** |
| 8 | **`BytesMessage` 是可移植性最好的 `Message`**；**它与非 JMS 消息传送客户端通信非常有用**。有时 JMS 客户端可以是一类**路由器**——消费来自某个消息源的消息并传送到目的地，**路由选择应用程序不需要知道消息内容** |

> [!warning] 原文编号缺失
> 本小节原文编号为 1、2、3、4 后**直接跳到 6、7、8，缺 5**，如实标注。

#### 3.3.5 StreamMessage

- **携带一个 Java 原始类型数据流作为有效负载**；**从 `Message` 中读取原始数据类型的顺序必须和写入时一致**。
- **与 `BytesMessage` 的关键区别**：
  - `StreamMessage` **保持了写入流时的顺序和原始数据类型**，因此**适用于（强制）形式转换规则**；
  - **当试图将一个 `long` 值读作 `short` 时，`StreamMessage` 会抛出异常，但 `BytesMessage` 可以完成此工作**——因为 **`BytesMessage` 将 `long` 写作 64 位（8 个字节）原始数据，可以使用 `short` 类型读取其中仅仅是前 16 位的数据**；而 **`StreamMessage` 写入的是原始类型 `long` 的类型信息和值，并强制执行一组转换规则，防止将 `long` 读取成 `short` 型**。

**转换规则表（必背）：**

| `write<Type>` | 合法的 `read<Type>` |
|---|---|
| `boolean` | `boolean`, `String` |
| `byte` | `byte`, `short`, `int`, `long`, `String` |
| `short` | `short`, `int`, `long`, `String` |
| `char` | `char` |
| `long` | `long`, `String` |
| `int` | `int`, `long`, `String` |
| `float` | `float`, `double`, `String` |
| `double` | `double`, `String` |
| `String` | **所有类型** |
| `byte[]` | `byte[]` |

> [!warning] 例外
> **`char` 值和 `byte[]` 不能使用 `readString()` 读取。**

**null 值规则：**

- **`StreamMessage` 还允许写入 `null` 值**，可用 **`readObject()`** 读取返回 `null`。
- 其余原始取值方法会**试图使用 `valueOf()` 操作将 `null` 值转换为要求的类型**：
  - **`readBoolean()` 将 `null` 值返回 `false`**；
  - **其他基本属性方法则抛出 `NumberFormatException`**；
  - **`readString()` 根据具体实现返回 `null` 或 `""`**。

**`reset()` 的使用场景：**

```java
if (strMsg.getJMSRedelivered())
    strMsg.reset();
```

- **当需要重新传送一条消息时，客户端需要调用 `reset()`**（把流指针拨回起点，便于重新读取）。

#### 3.3.6 MapMessage

- **携带一组名/值对作为有效负载**；**有效负载类似一个 `java.util.Properties` 对象**；**有效负载必须是 Java 原始数据类型或 `String`**。
- 每种类型有对应的 `setInt(String name, int value)` / `setString(...)` 与 `getInt(String name)` / `getString(...)`。
- **为 `StreamMessage` 定义的转换规则也适用于 `MapMessage`。**

**读取不存在键时的行为（必背）：**

| 方法 | 键不存在时的行为 |
|---|---|
| `getObject()` | **返回 `null`** |
| 大多数原始数据类型方法 | **抛出 `NumberFormatException`** |
| `getBoolean()` | **为 `null` 返回 `false`** |
| `getString()` | **根据具体实现返回 `null`，也可能返回 `""`** |
| `getChar()` | **返回 `NullPointerException`** |

**避免读到不存在键的两个方法：**
- **`boolean itemExists(String name)`** —— 检查；
- **`Enumeration getMapNames()`** —— 枚举名称。

#### 3.3.7 只读消息

> [!note] 两条规则
> 1. **在传送消息时，会将消息设置为只读模式。** 只读模式下，**任何试图修改消息的尝试都将抛出 `javax.jms.MessageNotWriteableException`**。消息体传送之后，**修改消息体的唯一方式是调用 `Message` 接口定义的 `clearBody()` 方法清空消息有效负载**。
> 2. **一条消息被传送后，不仅消息体被设为只读，消息属性也被设为只读。**

#### 3.3.8 客户端确认的消息

**创建 JMS 消费者时有 3 种确认模式可选：**

| 模式 | 说明 |
|---|---|
| `AUTO_ACKNOWLEDGE` | **自动确认** |
| `DUPS_OK_ACKNOWLEDGE` | **允许重复确认**（延迟/批量确认，可能重复投递） |
| `CLIENT_ACKNOWLEDGE` | **客户端显式确认** |

```java
TopicSession topic = topicConnection.createTopicSession(false, Session.CLIENT_ACKNOWLEDGE);
```

- **在 `CLIENT_ACKNOWLEDGE` 模式中，JMS 消费者（客户端）在收到每条消息时都会显式确认消息**——靠的就是 **`Message` 接口的 `acknowledge()` 方法**：

```java
public void onMessage(Message message) {
    // 用于消息确认
    message.acknowledge();
    ...
}
```

> [!warning] 原文笔误标注
> 原文写作 `AUTO_ACKNOWLEGDE` 与 `DUPS_OK_ACKOWLEGDE`，**两个常量均漏字母 `D`**；JMS 规范正确拼写为 **`AUTO_ACKNOWLEDGE`** 与 **`DUPS_OK_ACKNOWLEDGE`**。此处如实标注。

> [!question] 自测
> 为什么 `publish(message, DeliveryMode.PERSISTENT, 5, 3600000)` 这行里，四个参数分别是什么含义？（答：消息、传送模式=持久、优先级=5加急、生存时间=3600000ms=1小时）

---

## 第4章 点对点消息传送模型

> [!abstract] 本章主线
> P2P 的 5 条特性 → **何时使用** → 用 **QBorrower / QLender（抵押贷款申请）** 这个**请求/应答**示例走通编码 → **消息关联**（`JMSCorrelationID` / UUID）→ **多接收者负载均衡** → **`QueueBrowser`**。
> 本章的可运行知识是：**`createSender(queue)` / `createReceiver(queue, selector)` / `receive(timeout)` / `setMessageListener` / `createBrowser(queue)`** 这组 API，以及「**消息必须由 Session 创建，`new` 出来无效**」这条铁律。

### 4.1 点对点模型概览

**在 P2P 模型中，生产者称为发送者（sender），消费者称为接收者（receiver）。4 条主要特性：**

| # | 特性 |
|---|---|
| ① | **消息通过称为队列的虚拟通道来进行交换**。队列是**生产者发送消息的目的地**和**接收者消费消息的信息源** |
| ② | **每条消息仅会传送给一个接收者**——**虽然可能会有多个消费者在队列中侦听同一消息，但只有一个消费者线程会接收到该消息** |
| ③ | **消息存在先后顺序**。队列会**按照将消息放入队列的顺序**把它们传送给消费者；**当消息已被消费时，就会从队列头将它们删除** |
| ④ | **生产者和消费者之间没有耦合**。接收者和发送者**可以在运行时动态添加**，使系统复杂性随时间增长或降低 |

**其余 4 条补充事实：**

| # | 事实 |
|---|---|
| 1 | **点对点的消息目的地真实网络地址对发送者来说是透明的**——P2P 客户端工作时使用的是**从 JNDI 得到的一个 `Queue` 标识符** |
| 2 | 由于有多个消费者侦听同一队列，**JMS 提供者如何发给多个消费者中的一个，取决于 JMS 提供者的策略**——**可能使用负载均衡，也可能随机** |
| 3 | **与 Pub/Sub 的一个区别：P2P 消息会被一直传送，它不会考虑接收者当前的连接状态**。一旦某条消息被传送给一个队列，**它就会保存在该队列中，即使当前没有消费者连接** |
| 4 | P2P 有两种处理方式（见下） |

**两种处理类型：**

| 类型 | 说明 |
|---|---|
| ① **异步即发即弃（fire-and-forget）** | 生产者向某个队列发送一条消息，**并不期望接收到响应**（至少不是立刻）。用于**触发一个事件**，或**向接收者发出请求来执行一个并不需要响应的特定活动** |
| ② **异步请求/应答** | 生产者向队列发送消息，**然后阻塞等待应答队列**，该应答队列正在等待来自接收者的响应。**实现了生产者和消费者之间的高度去耦，允许组件采用不同的语言或平台** |

**公共 API ↔ 点对点 API 对照（必背）：**

| 公共 API | 点对点 API |
|---|---|
| `ConnectionFactory` | `QueueConnectionFactory` |
| `Destination` | `Queue` |
| `Connection` | `QueueConnection` |
| `Session` | `QueueSession` |
| `MessageConsumer` | `QueueReceiver` |
| `MessageProducer` | `QueueSender` |

#### 4.1.1 何时使用点对点消息传送模型

**4 个理由：**

| # | 理由 |
|---|---|
| 1 | **当你想让接收者对某个指定的消息进行一次且仅仅一次处理时**，就需要使用 P2P 模型 |
| 2 | **需要在组件之间进行同步通信，而组件是由不同语言编写** |
| 3 | **使用基于消息的负载均衡，可以让服务器端组件实现更大吞吐量**（**特别对于同构组件（java 到 java）更是如此**）。引入 P2P 模型，**可以在体系结构中自动加入某种程度的并发处理，而不需要处理线程或 Java 并发问题** |
| 4 | **它提供 `QueueBrowser`，允许 JMS 客户端对队列进行快照**，以查看正在被等待消费的消息 |

### 4.2 QBorrower 和 QLender 应用程序

- 该程序是一个**请求/应答模型**。
- **`QBorrower` 向 `QLender` 类发出一个简单的抵押贷款申请**：
  - `QBorrower` 使用 **`LoanRequest` 队列**发申请；
  - `QLender` 使用 **`LoanResponseQ` 队列**向 `QBorrower` 发回一个响应，表明**贷款是批准还是拒绝**；
  - **`QBorrower` 会一直阻塞等到 `QLender` 的响应**。

#### 4.2.1 配置并运行应用程序

- `QBorrower` 有 `main` 方法，启动时**接收 3 个参数**：**队列连接工厂的 JNDI 名称、贷款申请队列的 JNDI 名称、贷款响应队列的 JNDI 名称**。
- **这些 JNDI 资源被配置在 JMS 提供者的 XML 配置文件中。**

> [!warning] 原文笔误标注
> 原文把申请队列写作 **`LoanReuqest`**（`Reuqest` 拼写倒置），应为 **`LoanRequest`**；另后文多处把响应方写作 `Qlender`（小写 `l`），与 `QLender` 不一致。本笔记统一为 `LoanRequest` / `QLender`，并如实标注原文差异。

##### 4.2.1.1 JMS 初始化

**第 1 步：创建 `InitialContext`，建立到 JMS 提供者的连接**

```java
Context ctx = new InitialContext();
```

- 在类路径的 **`jndi.properties`** 中给出**连接 JMS 提供者所需的连接信息**。

**第 2 步：用运行时传入的 JNDI 连接工厂名得到 `QueueConnectionFactory`，再创建 `QueueConnection`**

```java
QueueConnectionFactory qFactory = (QueueConnectionFactory)ctx.lookup(queuecf);
QueueConnection qConnect = qFactory.createQueueConnection();
```

- 也可以**传入用户名和密码进行基本连接认证**，**认证失败抛出 `JMSSecurityException`**：

```java
QueueConnection qConnect = qFactory.createQueueConnection("system", "manager");
```

> [!warning] 易错点（连接初态）
> **该连接最初处于停止模式**，这意味着**虽然您可以将消息发送给队列，但是没有消息消费者能够从这个连接接收到消息，直到它被启动**（调用 `start()`）。
>
> 原文此处 `createQueueConnetion` 拼写漏 `c`，正确为 `createQueueConnection`，本笔记已还原。

**第 3 步：创建 `QueueSession`**

```java
QueueSession qSession = qConnection.createQueueSession(false, Session.AUTO_ACKNOWLEDGE);
```

| 参数 | 含义 |
|---|---|
| 第 1 个 `false` | **非事务性**。若为 `true`，则意味着**在 `QueueSession` 预期使用期内发送到队列的消息，将不会传送给接收者，直到在 `QueueSession` 上调用 `commit()` 方法为止** |
| 第 2 个确认模式 | **`Session.AUTO_ACKNOWLEDGE`**。**如果该会话是事务性的，就会忽略确认模式** |

> [!note] 架构原则
> **应用程序使用一个单独的 JMS `Connection`，并维护一个 `Session` 对象池**，供生产者或消费者使用——**因为事务工作保存在 `Session` 中**。

**第 4 步：通过 JNDI 查找两个目的地**

```java
Queue requestQ = (Queue)ctx.lookup(requestQueue);
Queue responseQ = (Queue)ctx.lookup(responseQueue);
```

> [!warning] 原文笔误标注
> 原文写作 `Queue requetQ`（`requet` 拼写倒置），应为 `requestQ`。

**第 5 步：启动连接**

```java
qConnection.start();
```

- 之后**允许消费者在该连接上接收消息**。**一般在启动连接前执行所有初始化逻辑。**

**第 6 步：用完关闭**

```java
qConnection.close();
```

- **关闭连接还会关闭所有打开的、和该连接有关的 `Session` 对象。**

##### 4.2.1.2 发送消息和接收响应

**第 1 步：用 `MapMessage` 构造请求**

```java
MapMessage msg = qSession.createMapMessage();
msg.setDouble("Salary", 5000);
msg.setDouble("LoanAmt", 6000);
msg.setJMSReplyTo(responseQ);
```

> [!warning] 铁律（必背）
> **JMS 消息必须从 `Session` 中创建，使用 `new` 关键字创建消息不起效。**

> [!note] 为何在生产者侧设 `JMSReplyTo`
> **为响应队列设置 `JMSReplyTo` 消息头属性，会进一步解除生产者和消费者之间的耦合。** 使用请求/应答模型时，**在消息生产者中设置该消息头而不是在消息消费者中指定应答队列，这是通用做法**。

**第 2 步：创建 `QueueSender` 发送消息**

```java
QueueSender qSender = qSession.createSender(requestQ);
qSender.send(msg);
```

- 也**可以在 `send()` 方法中指定 `Queue`、传送模式、消息优先级及消息有效期**。
- **默认值：优先级 = `4`，传送模式 = 持久消息（`PERSISTENT`），生存期 = `0`（永不过期）。**

> [!warning] 原文笔误标注
> 原文写作 `QueueSender sender = qSession.createSender(requesetQ);` 而后 `qSender.send(msg)` —— **变量名 `sender` 与 `qSender` 不一致、`requesetQ` 拼写倒置**，本笔记统一还原为 `qSender` / `requestQ`。

**第 3 步：创建消息选择器做响应关联**

```java
String filter = "JMSCorrelationID = '" + msg.getJMSMessageID() + "'";
QueueReceiver qReceiver = qSession.createReceiver(responseQ, filter);
```

- **为什么必须关联**：**当使用点对点消息传送的请求/应答模型时，由于该模型队列中由多个生产者和消费者共享，因此需要将消息关联起来**。
- 语义：**只有在 `JMSCorrelationID` 和原始的 `JMSMessageID` 相等时才会接收消息**。

**第 4 步：用 `QueueReceiver` 接收消息**

```java
TextMessage tmsg = (TextMessage)qReceiver.receive(3000);
```

> [!warning] 易错点
> 1. **必须为 `receive` 指定一个延迟时间，否则 `receive()` 方法会一直阻塞。**
> 2. **如果超时，那么 `tmsg` 为 `null`。**
> 3. **如果不确定消息类型，就让它返回 `Message` 对象，再用 `instanceof` 判断消息类型。**

#### 4.2.3 QLender 类

> [!warning] 原文编号缺失
> 原文从 `4.2.1` 直接跳到 **`4.2.3`，缺 4.2.2**，如实标注。

- **`QLender` 类实现 `MessageListener` 接口**，作为一种**消息监听器**。
- 它是**异步消息监听器**——与 `QBorrower` 不同，**它在等待消息时不会阻塞**。
- `QLender` 中构造 JMS 部件的方式同 `QBorrower`，**但在它能够接收消息前（即 `qConn.start()` 之前），必须由 `QueueReceiver` 注册为一个消息侦听器**：

```java
QueueReceiver qReceiver = qSession.createReceiver(requestQ);
qReceiver.setMessageListener(this);
```

- 这**就启动了一个单独的侦听线程**；该线程**一直等待，直到接收到一条消息为止**，接收到消息后**调用 `onMessage()` 方法**。
- **在 `onMessage()` 中，一般使用 `instanceof` 判断消息类型，对于不符合类型的消息不予处理并抛出异常。**

**响应消息的两步设置：**

```java
// 1. 设置关联 ID
tmsg.setJMSCorrelationID(message.getJMSMessageID());
// 2. 发送给由 JMSReplyTo 消息头指定的响应队列
QueueSender qSender = qSession.createSender((Queue)message.getJMSReplyTo());
qSender.send(tmsg);
```

> [!warning] 原文笔误标注
> 原文写作「实现 `MessagListener` 接口」，**正确接口名为 `MessageListener`**（原文漏 `e`）。

### 4.3 消息关联

> [!note] 核心结论
> **无论何时使用请求/应答模型，都必须确认：接收的响应和发送的原始消息相互关联。** **消息关联就是确保接收正确消息的一项技术。**
> **最常用的消息关联方法是将 `JMSCorrelationID` 消息头属性和 `JMSMessageID` 消息头属性结合在一起使用**——`JMSCorrelationID` 包含了**一个发送者和接收者都知道的唯一 `String` 值**，**一般使用 `JMSMessageID` 作为该 String**。

**另一种方案：使用 Java `UUID` 类生成唯一 ID**

```java
// QBorrower
msg.setJMSReplyTo(responseQ);
UUID uuid = UUID.randomUUID();
String uniqueId = uuid.toString();
msg.setStringProperty("UUID", uniqueId);
```

> [!info] 两种关联方式对比
> | 方式 | 做法 | 特点 |
> |---|---|---|
> | `JMSCorrelationID` + `JMSMessageID` | 应答方 `setJMSCorrelationID(原消息.getJMSMessageID())`；请求方用选择器过滤 | **JMS 标准头，最常用**；依赖 `JMSMessageID`（可被 `setDisableMessageID(true)` 禁用 → 变 null，需留意） |
> | 自定义 UUID 属性 | 请求方 `setStringProperty("UUID", uuid)` | **不依赖 JMSMessageID**，可规避 ID 被禁用的情况 |

### 4.5 使用多个接收者实现负载均衡

> [!warning] 原文编号缺失
> 原文从 `4.3` 直接到 **`4.5`，缺 4.4**，如实标注。

- 场景：**多个 `QLender` 和一个 `QBorrower`**。
- **消息传送给两个接收者其中一个**。
- **消息的绝对顺序无法保证**——因为**一个消息接收者可能比另一个处理更快**。
- **从接收者角度看，它所消费的消息应该采用相对顺序：早传送给队列的消息应该早消费。**
- **例外**：**如果一条消息由于失败需要重新传送，它就可能被传送给另一个接收者**，而这个接收者可能正在处理新的消息，**并将重新传送的消息放在原来顺序的后面**。

> [!note] 一句话总结
> **多接收者 ⇒ 有负载均衡 ⇒ 吞吐上去，但丢掉全局顺序；只保证单接收者视角的相对顺序，且重传会打乱顺序。**

### 4.6 分析一个队列

**`QueueBrowser` 的三条性质：**

| # | 性质 |
|---|---|
| 1 | **`QueueBrowser` 用于提前浏览 `Queue` 上的排队消息，而实际上并没有真正消费这些消息。这是点对点模型独有的** |
| 2 | **从 `QueueBrowser` 获得的消息是该消息的副本**，但它**不能保证提供的是队列中消息的准确清单**——它**仅仅是创建 `QueueBrowser` 时队列的一个快照**，**队列的内容可能在浏览时发生变化** |
| 3 | 创建与遍历方式见下 |

```java
QueueBrowser browser = session.createBrowser(queue);
Enumeration e = browser.getEnumeration();
while (e.hasMoreElements()) {
    TextMessage msg = (TextMessage)e.nextElement();
    ...
}
browser.close();
```

> [!warning] 易错点
> 遍历完必须 **`browser.close()`**；且**不要指望快照是实时的**——它是创建时刻的静态视图。

---

## 第5章 发布订阅消息传送模型

> [!abstract] 本章主线
> Pub/Sub 的 6 条特性 → **何时使用** → **TBorrower / TLender（抵押利率发布）** 示例 → **持久订阅 vs 非持久订阅** → **动态订阅 vs 受管订阅** → **如何取消持久订阅**。
> 本章最关键的 API 差异只有一行：**非持久 `createSubscriber(topic)` vs 持久 `createDurableSubscriber(topic, name)`**，以及取消时 **`close()` vs `unsubscribe(name)`**。

### 5.1 发布/订阅模型概览

- 发布/订阅通常写为 **pub/sub** 模型。**消息生产者称为发布者（publisher），消息消费者称为订阅者（subscriber）**，**将消息发布给一个主题（topic）**。

**6 条最重要特性：**

| # | 特性 |
|---|---|
| ① | **信息通过一个称为主题的虚拟通道进行交换**，主题是**生产者和订阅者消费消息的目的地** |
| ② | **每条消息都会传送给称为订阅者的多个消息消费者**。**订阅者有许多类型，包括持久型、非持久型和动态型** |
| ③ | **发布者不会知道哪一个订阅者正在接收主题消息** |
| ④ | **消息被推送给消费者**——这意味着**消息会传送给消费者，而无须请求**。**传送给一个主题的消息被自动推送给所有合格消费者** |
| ⑤ | **订阅者和发布者可以动态添加，不耦合** |
| ⑥ | **发布者生产的单条消息可以复制并分发给成百上千订阅者** |

**与点对点的两个深层差异：**

| # | 差异 |
|---|---|
| 1 | **订阅者不通过「扫描主题」来寻找属于它们的消息**；相反，**JMS 提供者将消息的一个副本传送给各个订阅者** |
| 2 | **发布/订阅模型是在「把消息复制给每个订阅者」时使用消息选择器**；**而点对点模型则是「已将消息添加到队列之后」再使用消息选择器** |

> [!info] 建议复习原文图表：公共 API ↔ 发布/订阅 API 对照表
> 原文给出的对照为：`ConnectionFactory`→`TopicConnectionFactory`、`Destination`→`Topic`、`Connection`→`TopicConnection`、`Session`→`TopicSession`、**`MessageConsumer`→`TopicReceiver`**、**`MessageProducer`→`TopicSender`**。
>
> > [!warning] 原文矛盾标注（重要）
> > 本表把 `MessageConsumer` 对应成 **`TopicReceiver`**、把 `MessageProducer` 对应成 **`TopicPublisher`** 的位置写成了 **`TopicSender`**，与**第1章 1.4.2 节**（`TopicPublisher` / `TopicSubscriber`）以及**第2章示例代码**（`pubSession.createPublisher(...)`、`createSubscriber(...)`）**互相矛盾**。
> > JMS 规范中正确的映射是：**`MessageConsumer` → `TopicSubscriber`，`MessageProducer` → `TopicPublisher`**。此处如实标注原文不一致，**不做调和**。

#### 5.1.1 何时使用发布/订阅消息传送模型

- **消息可供多个消费者消费**时使用。
- **发布/订阅模型的设计原理是：将消息的副本推送给多个订阅者。**

### 5.2 TBorrower 和 TLender 应用程序

- 场景：**一个抵押信贷提供方发布抵押利率，而对最新利率感兴趣的借方则订阅了这个主题**。
- **使用 `TLender` 实现贷方，`TBorrower` 实现借方。**

**三条代码要点：**

| # | 要点 |
|---|---|
| 1 | 与点对点一样，**在 `jndi.properties` 中定义**连接信息 |
| 2 | **同 P2P 不同，一旦消息发布以后，`TLender` 类将不再等待响应**——这是因为**发布/订阅模型的去耦本质特性**。事实上，**可以向一个主题发布消息，也可以在一个单独队列上侦听贷款申请** |
| 3 | **`TBorrower` 与 P2P 类似，需要实现 `MessageListener` 接口** |

> [!warning] 原文笔误标注
> 原文「而对最新利率感**情趣**的借方」应为「感**兴趣**」，为原文笔误。

### 5.3 持久订阅者和非持久订阅者

**非持久订阅者（默认）：**

```java
TopicSubscriber sub = tSession.createSubscriber(topic);
```

- 之后**终止订阅者**，发布者在其终止期间发布一些新消息，然后重启 `TBorrower` 类——**就不会获得未运行期间发布到该主题的消息**。
- 原因：上述代码创建的是**非持久订阅者**，**非持久订阅者只有主动侦听消息时，才会接收到消息**。

> [!note] 关键认知（反直觉）
> **在发布/订阅模型中，不存在保存所有消息的「主题」这样一个真实概念。确切地说，当 JMS 提供者接收一条消息时，提供者将为每个订阅者制作该消息的一个副本。**
> 也就是说：**主题不是「存消息的容器」，而是「复制分发的中转点」。**

**持久订阅者：**

```java
TopicSubscriber subscriber = tSession.createDurableSubscriber(topic, "Borrower1");
```

- **`Borrower1` 是订阅名称**。
- 行为：**持久订阅者会接收到发送到主题的所有消息（依靠该订阅者使用的消息选择器），无论该订阅者是否活动**。
- 这称为「**保存并转发（store-and-forward）**」消息传送。

> [!warning] 代价（选型必考）
> **如果持久订阅者长期处于非活动状态，那么这种模型就会为该订阅者存储数以千计的无用消息，浪费 JMS 数据仓库。在选择持久和非持久时，需要考虑这一点。**

| 维度 | 非持久订阅 | 持久订阅 |
|---|---|---|
| 创建 | `createSubscriber(topic)` | **`createDurableSubscriber(topic, name)`** |
| 离线期间发布的消息 | **收不到** | **能收到**（保存并转发） |
| 是否需要订阅名称 | 否 | **是** |
| 资源代价 | 低 | **高**（长期离线会堆积无用消息） |

### 5.4 动态订阅者和受管订阅者

| 类型 | 定义方式 |
|---|---|
| **受管订阅者** | **静态定义的订阅者**，**通过配置文件定义** |
| **动态订阅者** | **在运行时定义**（用代码创建） |

```java
TopicSubscriber subscriber = tSession.createDurableSubscriber(topic, "Borrower1");
```

> [!warning] 代价
> **这种特性有代价**——因为**每个订阅者，无论是受管的还是动态的，都会接收发布到该主题的一个消息副本**。

### 5.5 取消订阅状态持久订阅者

**显式取消一个持久订阅者：**

```java
subscriber.close();
tSession.unsubscribe("Borrower1");
```

| 订阅者类型 | 取消方式 |
|---|---|
| **非持久订阅者** | 调用 **`TopicSubscriber` 类的 `close()`** 方法即可 |
| **持久订阅者** | 应当使用 **`TopicSession` 的 `unsubscribe(String name)`**——它**通知 JMS 提供者，不要再为这个客户端存储信息** |

> [!warning] 顺序强制（必背）
> **如果没有关闭订阅者，调用 `unsubscribe` 会抛异常。** 必须**先 `close()` 再 `unsubscribe()`**。

> [!warning] 原文笔误标注（本小节 2 处）
> 1. 原文写作 `tSession.unsubscriber("BorrowA")` —— **JMS 规范中的方法名是 `unsubscribe(String name)`**，原文多了 `r`，为笔误。
> 2. 示例中订阅名用的是 **`"BorrowA"`**，而 5.3/5.4 节创建时用的订阅名是 **`"Borrower1"`** —— **原文前后订阅名不一致**；持久订阅靠名称标识，名称不一致将导致无法正确退订。本笔记统一写作 `"Borrower1"` 并如实标注。

---

## 第6章 消息选择器

> [!abstract] 本章主线
> 消息选择器 = **基于消息头 + 消息属性**的过滤表达式（**SQL92 条件表达式语法**），**不能参考消息体**。组成三要素：**标识符、常量、比较运算符**。声明方式：`createReceiver/createBrowser/createSubscriber/createDurableSubscriber/createConsumer` 里传入 `messageSelector` 字符串。
> 本章还讲**未传送语义**（被过滤掉的消息去哪了）与**两种过滤设计方式**（消息过滤 vs 多目的地）。
> 引入语必记：**当 JMS 消费者为一个特定的目的地声明一个消息选择器时，这个选择器只会被应用于传送给该消费者的那些消息。每一个客户端可以为它的每个消费者指定不同的选择器。**

### 6.1 消息选择器

| # | 要点 |
|---|---|
| 1 | **在创建 `QueueReceiver`、`QueueBrowser` 或 `TopicSubscriber` 时，可将消息选择器应用于这些消费者** |
| 2 | 消息选择器**使用消息属性和消息头作为条件表达式**，这些条件表达式**使用 boolean 逻辑**来声明应该将哪一条消息传送给 JMS 消费者 |
| 3 | **消息选择器无法参考消息体内的数据**（这是硬限制） |
| 4 | **消息选择器由三个元素组成：标识符、常量和比较运算符** |

**贯穿本章的股票消息示例（3 个属性）：**

| 属性 | 类型 | 含义 |
|---|---|---|
| `Symbol` | `String` | 股票代码 |
| `Side` | `String` | 购买或出售订单 |
| `Shares` | `double` | 采购或销售股票数量 |

#### 6.1.1 标识符

- **标识符就是表达式中被比较的那一部分。**

```
Symbol = 'ABC' AND Side = 'BUY' AND Shares<=1000.0 AND JMSPriority > 4
```

- 上例中：**前三个（`Symbol`、`Side`、`Shares`）是应用程序属性，最后一个（`JMSPriority`）是消息头**。
- **标识符可以是任何程序定义的属性、JMS 定义的属性或者提供者特定的属性，也可以是若干 JMS 消息头之一。**
- **标识符是区分大小写的。**
- **在发送之前，`MessageProducer` 必须设置 `Symbol`、`Side`、`Shares` 属性**：

```java
ObjectMessage msg = session.createObjectMessage(tradeOrder);
msg.setStringProperty("Symbol", tradeOrder.getSymbol());
msg.setStringProperty("Side", tradeOrder.getSide());
msg.setDoubleProperty("Shares", tradeOrder.getShares());
```

**可以用作标识符的 JMS 消息头（7 个）：**

```
JMSDeliveryMode
JMSPriority
JMSMessageID
JMSTimestamp
JMSCorrelationID
JMSType
```

> [!warning] 不可用作标识符的消息头（4 个，必背）
> | 消息头 | 不可用作标识符的原因 |
> |---|---|
> | **`JMSDestination`** | 它对应的值是 **`Destination` 对象**，这些对象**实际值是私有的，因而也是未定义的** |
> | **`JMSReplyTo`** | 同上（值也是 `Destination` 对象） |
> | **`JMSRedelivered`** | **值可以在传送期间修改**。例如：消费者用选择器 `JMSRedelivered=false`，而有一条消息传送失败，那么 `JMSRedelivered` 标记就可能被设置为 `true` |
> | **`JMSExpiration`** | **这个值因 JMS 提供者不同而不同** |

> [!warning] 原文笔误标注
> 原文写「`JMSDestination` 和 `JMSReplyTo` 消息头无法用作标识符，因为它们对应的值是 **`Detination` 对象**」——`Detination` 少了一个 `s`，应为 `Destination`。另「因此**也不许**作为选择器中使用」应为「也**不允许**」。

#### 6.1.2 常量

- **等号右边的就是常量**。
- **`String` 用单引号 `''` 括起来**。
- **`String` 中含有单引号的，使用两个单引号代替**（转义方式：`'It''s'`）。

#### 6.1.3 比较运算符

**运算符全集：**

| 类别 | 运算符 |
|---|---|
| 比较 / 算术 | `=`、`>`、`>=`、`<`、`<=`、`<>`（不等于） |
| 其他 | `LIKE`、`BETWEEN`、`IN`、`NOT`、`IS NULL` |

**4 条规则：**

| # | 规则 |
|---|---|
| 1 | 比较运算符对标识符和表达式中常量进行比较，**比较结果是 `true` 或 `false`** |
| 2 | **`Boolean` 和 `String` 类型的属性限定使用 `=` 或 `<>` 运算符，使用其他运算符会报错** |
| 3 | **`LIKE` 的通配符是下划线 `_` 和百分号 `%`**：**`_` 代表单个字符，`%` 代表任意长度的字符串**；**其他所有字符代表自身，并且区分大小写** |
| 4 | **如果没有消息头或属性与消息选择器中的标识符匹配，那么该标识符就被赋值为 `null`** |

**三值逻辑（Unknown）真值表（必背）：**

| 表达式 | 结果 |
|---|---|
| `True AND Unknown` | **Unknown** |
| `False AND Unknown` | **False** |
| `Unknown AND Unknown` | **Unknown** |
| `True OR Unknown` | **True** |
| `False OR Unknown` | **Unknown** |
| `Unknown OR Unknown` | **Unknown** |

> [!note] 规避办法
> 为了避免 Unknown 参与求值，**使用 `IS NULL` 或 `IS NOT NULL` 检查一个属性是否存在**。

> [!warning] 易错点
> 原文对 `_` 的描述写作「下划线代表**单个所有字符**」，语义含混；按 SQL 语义应为「**单个任意字符**」，此处已按语义还原并标注。

### 6.2 声明一个消息选择器

**各 Session 接口上带选择器的创建方法：**

```java
// QueueSession 接口
public QueueBrowser createBrowser(Queue queue, String messageSelector)
public QueueReceiver createReceiver(Queue queue, String messageSelector)

// TopicSession 接口
public TopicSubscriber createSubscriber(Topic topic, String messageSelector, boolean noLocal)
public TopicSubscriber createDurableSubscriber(Topic topic, String name, String messageSelector, boolean noLocal)

// 公共 Session 接口
public MessageConsumer createConsumer(Destination dest, String messageSelector)
public MessageConsumer createConsumer(Destination dest, String messageSelector, boolean noLocal)
```

**5 条要点：**

| # | 要点 |
|---|---|
| 1 | **创建使用消息选择器的消费者时，必须确认该选择器的语法正确，否则抛出异常** |
| 2 | **在发布/订阅模型中创建订阅者的消息选择器时，还需要加入 `noLocal` 参数**指定一个 boolean 值 |
| 3 | **`noLocal` 参数仅仅适用于主题**，指明了**消息生产者发布的消息是否传送给这个生产者**——**`true` 将禁止传送**（即自己发的自己收不到） |
| 4 | **如果 `messageSelector` 参数的值是 `null` 或 `""`，表示没有消息选择器供使用** |
| 5 | **消息选择器可以通过 `String getMessageSelector()` 方法获得** |

> [!warning] 不可变（必背）
> **一旦创建了消息选择器后，该消息消费者在活动时就无法修改这个选择器。为了修改选择器，必须首先关闭活动的消息消费者，然后使用新的消息选择器重新创建。**

> [!note] 为什么公共 `Session` 也能用
> **由于公共 `Session` 接口可以应用于点对点和发布/订阅模型**，可以使用该接口中的 **`createConsumer`** 方法通过 `Session` 接口创建一个普通的消息消费者。

> [!warning] 原文笔误标注
> 6.1 节开头原文写作「`QueueReceiver`、`QueueBorrwoser` 或 `TopicSubscriber`」——`QueueBorrwoser` 为 `QueueBrowser` 的拼写错误，本笔记已还原。

### 6.4 未传送语义

> [!warning] 原文编号缺失
> 原文从 `6.2` 直接到 **`6.4`，缺 6.3**，如实标注。

| 模型 | 被选择器过滤掉的消息 |
|---|---|
| **发布/订阅** | **它们被传送给其他订阅者** |
| **点对点** | **未被消费者选择的消息对该消费者是不可见的，它们对已选择的其他消费者是可见的** |

> [!warning] 严重后果（必背）
> **默认情况下消息的生存时间是永不过期，但如果消息被过滤而没有发送给任何一个消费者，它就会在队列中永远驻留，因此需要设置生存时间（`timeToLive`）。**

### 6.5 设计事项

> [!note] 两种消息过滤方式
> 在设计基于消息的解决方案时，主要有**两种消息过滤方式**：

| 方式 | 做法 | 过滤发生在 | 谁掌握控制权 |
|---|---|---|---|
| **① 消息过滤方式** | **向单个 JMS 目的地发送所有相关的消息**，并对**消息消费者**使用消息过滤来选择特定消息 | **消费者端**（接收时） | **消息消费者控制了消息过滤**，决定它要接收什么消息；**为消息生产者和消费者提供了更高的去耦** |
| **② 多目的地方式** | 使用**包含预过滤消息的多个 JMS 目的地** | **生产者端**（发送前） | **消息生产者通常使用 Java 代码应用过滤逻辑，判断消息发送到哪一个目的地** |

**多目的地方式的优点：**
- **由于每个队列或主题包含了一个特殊类型的预过滤消息，消息消费者不必使用过滤来接收它所感兴趣的消息**。
- **这种方式把消息生产者和消息消费者去耦的能力更加增强，因为消息生产者不了解消息消费者。**

**其余 2 条：**

| # | 要点 |
|---|---|
| 4 | **可以使用上述两种方式的混合方式** |
| 5 | **在点对点模型中，创建一个「未传送」消息消费者是有用的**——即**过滤后没有其他消费者接收的消息，由该消费者接收**，这样**至少会有一个消息消费者接收那些被消息过滤排除掉的消息** |

> [!note] 「未传送消费者」的选择器定义
> **未传送消息的消息选择器，和「该队列所有消费者的全部消息选择器的并集」恰好相反**（即对并集取反），专门兜底接收无人认领的消息。

> [!warning] 原文笔误标注
> 原文「使用包含**欲过预过滤**消息息的多个 JMS 目的地」与「消息发送到目的地之前使用**效率过滤**」两处用词不通（`欲过预过滤` / `效率过滤`），语义应为「**预过滤**」。如实标注。

---

## 第7章 保证消息传送和事务

> [!abstract] 本章主线
> 「保证送达」由三块拼成：**消息自主性**（消息是自包含的自主实体）→ **消息确认**（`AUTO_ACKNOWLEDGE` / `DUPS_OK_ACKNOWLEDGE` / `CLIENT_ACKNOWLEDGE` 三种模式 + 消息组批量确认 + `JMSXGroupID` 编组）→ **事务性消息**（本地 JMS 事务 + **JTA**/XA 分布式事务）。最后补 **连接丢失检测**（`ExceptionListener`）。
> 本章最值钱的结论：**`acknowledge()` 会确认「当前消息 + 此前所有未确认的消息」**，这是消息组能整体提交的根本原因。

### 7.1 保证消息传送

#### 7.1.1 消息自主性

> [!note] 头条法则
> **消息是自包含的自主实体。** 当设计分布式消息应用程序时，要将这个事实作为**头条法则**。
> **一旦消息被发送出去，消息服务器确保其他地方可以接收到这些消息，而且不再受客户端的控制。**

#### 7.1.3 消息确认和故障情况

> [!warning] 原文编号缺失
> 原文从 `7.1.1` 直接到 **`7.1.3`，缺 7.1.2**，如实标注。

- **JMS 规定了多种确认模式，这些确认是保证消息传送的关键部分之一。**
- **双向确认**：
  - **服务器确认从 JMS 生产者接收消息**；
  - **JMS 消费者则确认从服务器接收消息**。

### 7.2 消息确认

#### 7.2.1 AUTO_ACKNOWLEDGE

**从消息生产者角度看：**

- **`TopicPublisher.publish()` 或 `QueueSender.send()` 方法是同步的**——这些方法负责发送消息，**同时进行阻塞，直到从消息服务器接收到一个确认为止**；接收到确认后，执行线程恢复并返回方法。
- **底层对客户端不可见。**
- **如果操作期间出现一个故障，会抛出异常，同时认为消息未被传送。**

**从消息服务器角度看：**

- **确认消息从服务器发送到生产者，意味着服务器已经接收到该消息，并已经承担了传送它的责任。**
- **消息的发送和接收操作相互独立。**

**重新传送（4 条）：**

| # | 情形 |
|---|---|
| 1 | **在将一条消息传送给非持久订阅的消费者时，如果提供者出现故障，这条消息可能丢失** |
| 2 | **如果一个持久订阅者接收到一条消息，并向提供者返回确认前出现故障，那么 JMS 提供者会认为消息未被传送，会重新传送** |
| 3 | **重新传送的消息会被设置 `JMSRedelivered` 标记** |
| 4 | **在 `AUTO_ACKNOWLEDGE` 模式中，为了预防消息重复，应用程序必须检查重新传送的消息是否已经被处理** |

> [!note] 幂等去重技术（必背）
> **常用的技术是使用一个保存 `JMSMessageID` 的表来处理**——**所有消息都只有一个 `JMSMessageID`，重新传送的消息和先前的有同样的 ID**。

**其余 2 条：**

| # | 事实 |
|---|---|
| 4（原文序号） | **对于点对点或发布/订阅模式，如果消费者不可用，消息会一直在队列的内存中，直到消费者可用**；**但如果消息是非持久性的，此时提供者出现故障，那么消息就会丢失** |
| 5 | **确认总是隐式地在 `onMessage()` 处理器返回后发生** |

> [!warning] 原文笔误标注
> 原文写「在 **`AUOT_AUTO_ACKNOWLEDGE`** 模式中」——正确模式名为 **`AUTO_ACKNOWLEDGE`**，原文拼写错误，本笔记已还原。

#### 7.2.2 DUPS_OK_ACKNOWLEDGE

> [!note] 定义
> **它指示 JMS 提供者可以将一条消息向同一目的地发送两次以上。**
> 原因：**因为 `AUTO_ACKNOWLEDGE` 确保「一次仅一次」，会导致提供者增加额外开销处理，影响系统吞吐量**；使用 `DUPS_OK_ACKNOWLEDGE` 可以**避免此开销**。

> [!warning] 反直觉结论（高频考点，必背）
> **实际上，`DUPS_OK_ACKNOWLEDGE` 可能并不能改善性能，使用 `AUTO_ACKNOWLEDGE` 反而更好。**
> 理由链：
> 1. `AUTO_ACKNOWLEDGE` **会更早接收到确认，而不是更晚**；
> 2. 这样它**就能快速清理资源、降低内存队列容量大小**；
> 3. **乍看起来，确认越少，网络流量越小**；但**在大量客户端的重载条件下，系统的瓶颈可能不是网络**；
> 4. 因此**使用该模式不一定得到性能优势**。

#### 7.2.3 CLIENT_ACKNOWLEDGE

- **`AUTO_ACKNOWLEDGE` 模式中，确认总是在 `onMessage()` 处理器返回后隐式发生**。
- **通过在消费会话上指定 `CLIENT_ACKNOWLEDGE` 模式，接收消息的客户端能够实现对「保证消息传送」更细粒度的控制**——**可以控制何时发送确认**。
- 好处：**应用程序可以确认一条消息（从而减轻 JMS 提供者的负担），并对该消息表示的数据做进一步处理**。

```java
public void onMessage(Message message) {
    try {
        ...
        message.acknowledge();
        // 使用消息执行更多业务逻辑
        ...
    } catch(JMSException jmse) {
        // 捕获异常并取消局部处理的结果
        ...
    }
}
```

**3 条关键说明：**

| # | 说明 |
|---|---|
| 1 | **如果在确认处理期间提供者出现故障，这种方法会向客户端抛出一个异常**；并且**提供者出现故障会导致服务器保存该消息以便重新传送** |
| 2 | 因此，**异常处理代码应该取消为重新接收消息做准备的所有局部处理业务逻辑结果**；**或者应该将消息记录为已处理，以便忽略重新传送的消息** |
| 3 | **`acknowledge()` 只能用于该模式（`CLIENT_ACKNOWLEDGE`），其他两种模式使用会被忽略** |

### 7.3 消息组和确认

> [!warning] 原文编号缺失
> 原文从 `7.2.3` 直接到 **`7.3.2`，缺 7.3.1**，如实标注。

#### 7.3.2 消息组示例

**场景**：**使用 `CLIENT_ACKNOWLEDGE` 模式，消息生产者发送多条消息，但这些消息需要由消息消费者作为单个工作单元来「分批」处理。**

**生产者做法**：使用**某些自定义的序列标记**，表示这些消息**开始和结束**的时间序列。**结束序列标记告诉消息消费者：消息组中的所有消息都已被发送出去，可以进行处理。**

**实现方式：使用包含自定义序列标记消息属性的空有效负载消息。**

```java
// 发送一条空有效负载消息启动消息组
BytesMessage msg = session.createBytesMessage();
msg.setStringProperty("SequenceMarker", "START_SEQUENCE");
sender.send(msg);

// 现在发送消息
....

// 发送一条空有效负载消息结束消息组
BytesMessage msg = session.createBytesMessage();
msg.setStringProperty("SequenceMarker", "END_SEQUENCE");
sender.send(msg);
```

**消费者做法**：**累积消息，直到接收到 `END_SEQUENCE` 消息，接着一起处理这些消息。一旦完成，就使用 `Message` 对象的 `acknowledge()` 方法确认所有消息。**

```java
private List<String> messageBuffer = new ArrayList<String>();
public void onMessage(Message msg) {
    try {
        if (msg.propertyExists("SequenceMarker")) {
            String marker = msg.getStringProperty("SequenceMarker");
            // 如果正在启动一个消息组，清除消息缓冲器
            if (marker.equals("START_SEQUENCE")) {
                /**
                    任何故障会导致第一个序列消息被标记为重新传送，不关心其他消息
                **/
                if (msg.getJMSRedelivered()) {
                    // 对前面的消息设置进行反向处理
                    messageBuffer.clear();
                }
                messageBuffer.clear();
            }
             // 如果正在结束消息组，应处理消息并确认所有消息以被传送
            if (marker.equals("END_SEQUENCE")) {
                ...
                /**
                    会确认当前消息和此前未确认的所有消息。如果使用自动确认，那么消息
                    组中每条消息会被分开确认，如果第一条消息处理完毕后，在第二条消息
                    处理前消费者出现故障，那么第一条消息被提供者认为已经处理，则重新
                    传送就不会传送它，就会丢失它。
                **/
                msg.acknowledge();
            }
            // 如果某条消息是一个非标记消息，则保存该消息内容
            if (msg instanceof TextMessage) {
                TextMessage message = (TextMessage)msg;
                // 现实场景一般将消息插入中间数据库或复杂高速缓存
                messageBuffer.add(message);
            }
        }
    } catch(Exception ex) {
        /**
            如果出现异常或未能在最后的 END_SEQUENCE 消息之后调用 acknowledge 方法，此前传送给
            消费者的消息会标记为未被传送，而且消息组中的所有消息（包括序列标记）都会重新传送
            给消费者。假设传送 3 条消息，在第 3 条接收后出现异常。那么 JMS 提供者会将 START_SEQUENCE、
            Message1、Message2、Message3 的 JMSRedelivered 标记为 true，而 END_SEQUENCE 标记
            为 false。由于至少会设置第一条的 JMSRedelivered，因此检查是否重新传送放在 START_SEQUENCE 中。
        **/
        ..
    }
}
```

> [!note] 核心机制（必背）
> **`acknowledge()` 会确认「当前消息 + 此前未确认的所有消息」**——这就是消息组能作为一个整体提交的原因。
> **若用自动确认，组内每条消息会被分开确认**：一旦第一条处理完、第二条处理前消费者故障，**第一条已被提供者认为处理过，重传时不会重传它 → 消息丢失**。

> [!warning] 原文笔误标注
> 本段原文多处拼写有误：`JMSRedilivered`（应为 `JMSRedelivered`）、`END_SEQENCE`（应为 `END_SEQUENCE`）、`素所有消息`（应为「所有消息」）。本笔记已还原并标注。

#### 7.3.3 消息编组和多个接收者

> [!warning] 严重问题
> **对于点对点消息模型而言，消息编组会带来一个严重问题：一个接收者可能获得最初的几条消息，而另一个接收者可能会以获得「包含消息组终止符的消息」而结束。这导致消息留在队列中，而没有经过确认。**

**解决办法：使用 `JMSXGroupID` 消息属性。**

- **只要使用消息编组，就应该使用 `JMSXGroupID` 消息属性**——**它可以保证组中所有消息都被发送给同一个消费者**。

```java
// 发送含有序列标记的空有效负载消息
BytesMessage msg = session.createBytesMessage();
msg.setStringProperty("SequenceMarker", marker);
msg.setStringProperty("JMSXGroupID", "GROUP1");
// 发送普通消息
msg.setStringProperty("JMSXGroupID", "GROUP1");
```

- **`GROUP1` 完全是任意的**（自定义组名）。

**`JMSXGroupID` 的分配机制（3 步）：**

1. **设置了 `JMSXGroupID` 属性时，JMS 提供者会寻找一个分配有该消息组 ID 的消费者**；
2. **如果没有找到该消息组的消费者，JMS 提供者会根据它的负载均衡模式，选取一个消费者，并将消息组 ID 分配给这个消费者**；
3. **从此，只有这个消费者才能接收与该消息组相关的消息。**

**`JMSXGroupSeq`：**

- **这个消息头是以 `JMSX` 开头，表示是 JMS 扩展**——**即它不会有 `setJMSXGroupID()` 这样的方法**（只能通过通用的 `setStringProperty("JMSXGroupID", ...)` 设置）。
- **还有一个和 `JMSXGroupID` 相关的属性是 `JMSXGroupSeq` 消息属性**——这个 **`int` 属性是可选的**，**可以使用该属性在消息组内指定一个序列**：

```java
msg.setIntProperty("JMSXGroupSeq", 2);
```

- **它用于关闭消息组。如果已经处理完某个消息组，并要为另一个消息组释放消费者，就可以将 `JMSXGroupID` 值设置为 `-1`，从而将这个消息组关闭。**

> [!warning] 原文笔误标注（本节共 3 处）
> 1. 原文写作 `ByteMessage msg = session.createByteMessage();` —— 正确类型/方法为 **`BytesMessage` / `createBytesMessage()`**，本笔记已还原。
> 2. 原文属性写作 **`JMXGroupID`**（缺 `S`），规范中为 **`JMSXGroupID`**，本笔记已还原。
> 3. 原文「这个消息头是以 **`JMXS`** 开头」——应为 **`JMSX`** 开头，为原文笔误。

### 7.4 事务性消息

> [!note] 设计前提
> **JMS 事务遵从「发送操作和接收操作相互分离」的约定，而不是让所有生产者和消费者都参与全局事务**（那会破坏使用松耦合的异步消息传送环境的作用）。

**5 条要点：**

| # | 要点 |
|---|---|
| 1 | **从生产者角度看**：在一个事务中传送给消息服务器的一组消息，**要么全部成功要么全部失败**。**只有生产者在会话上调用 `commit()` 后，消息服务器才会将消息转发给消费者**；**在这之前，消息服务器不会开始向它的消费者传送消息，即使它已经从发送者处接收到所有消息**。**JMS 事务的范围能够包含任意条消息，它是由 JMS 提供者管理** |
| 2 | **从接收者角度看**：消费者**要么全部接收，要么一条也不接收**。**直到接收者在会话对象上发布 `commit()` 后，消息会传送给消费者**。**如果发生了故障，或者发布 `rollback()`，提供者会试图重新传送这些消息**，**在这种情况下，这些消息就会设置重新传送标记** |
| 3 | **发送消息时**：如果发送完毕后**没调用 `session.commit()`**，**JMS 提供者会从队列中删除这些消息，而这些消息并没有传送给消费者** |
| 4 | **接收消息时**：如果接收完毕后**没有调用 `session.commit()`**，**消息就会被标记为未被传送**；**JMS 提供者会试图重新传送这些消息，并将 `JMSRedelivered` 消息头属性设置为 `true`** |
| 5 | **除非使用的是同步请求/应答方式，否则就应该避免将发送和随后的异步接收编组在同一个事务中**。**一般来说，事务生存期应该尽可能短** |

> [!warning] 最危险的坑（必背）
> 第 3 条是**丢消息的经典场景**：**发送侧忘了 `commit()` → 消息被从队列删除 → 从未到达消费者**。发送侧务必 `commit()`。

#### 7.4.1 创建并使用一个 JMS 事务

```java
TopicSession session = connect.createTopicSession(true, Session.AUTO_ACKNOWLEDGE);
```

| 要点 | 说明 |
|---|---|
| `true` | **表示事务性会话** |
| 事务边界 | **事务没有显式的 `begin`**——**使用该会话接收或发送的所有消息都自动组合在一个事务中，直到调用 `session.rollback()` 或 `session.commit()`**，**此时会启动一个新事务** |
| 查询 | **通过 `session` 的 `getTransacted()` 表示当前会话是否为事务性会话** |
| 确认模式参数 | 事务性会话下，**第二个参数（确认模式）会被忽略**（呼应 4.2.1 与第2章说明） |

#### 7.4.2 事务性会话示例

```java
public void sendMessages() {
    try {
        sendMessage("1");
        sendMessage("2");
        session.commit();
        connection.close();
    } catch(Exception ex) {
        try {
            session.rollback();
        } catch(JMSException jmse) {
            ..
        }
    }
}
```

#### 7.4.3 分布式事务

**4 条要点：**

| # | 要点 |
|---|---|
| 1 | **分布式系统通常使用两阶段提交（two-phase commit, **2PC**）处理**，它**允许多个分布式资源参与到一个事务之中**。2PC 协议用于帮助处理**全局事务**（包括跨若干不同资源的事务）——例如**数据库修改和处理 JMS 消息必须在一个工作单元中，所有任务一起成功或失败** |
| 2 | **如果某个资源支持 2PC 协议，那它就只能参与一个全局事务**。在 Java 中，**2PC 协议由 **JTA** 和 XA 接口（`javax.transaction` 和 `javax.transaction.xa`）实现**。**实现这些接口的资源，可以由支持这些接口的事务管理者在一个全局事务中注册** |
| 3 | **实现 JTA XA 的 JMS 提供者能够作为一种资源参与到 2PC 中来**。JMS 规范提供了下列 JMS 对象的 XA 版本：**`XAConnectionFactory`、`XAQueueConnectionFactory`、`XAQueueConnection`、`XAQueueSession`、`XASession`、`XATopicConnection`、`XATopicConnectionFactory`、`XATopicSession`**。**它们的用法和非 XA 对象一样**——**应用服务器的事务管理者可以直接使用这些 XA 接口，而 JMS 客户端则只能使用非事务性版本** |
| 4 | **所有 XA 兼容的资源（JDBC 或 JMS）都提供一个 `XAResource` 对象**，这是**一个连接底层资源（JMS 就是 JMS 提供者）的接口**。**事务管理器使用 `XAResource` 来协调 2PC 提交** |

> [!note] 8 个 XA 版本 JMS 对象（记忆技巧）
> `XASession` 是基础，其余按域分：Queue 侧 3 个（`XAQueueConnectionFactory` / `XAQueueConnection` / `XAQueueSession`）、Topic 侧 3 个（`XATopicConnectionFactory` / `XATopicConnection` / `XATopicSession`），再加公共的 `XAConnectionFactory`，共 **8 个**。

### 7.5 丢失连接

**4 条要点：**

| # | 要点 |
|---|---|
| 1 | **当客户端和服务器端网络连接丢失时，当客户端调用能够引起某种网络流量的方法时，提供者会抛出一个异常向客户端通知这个异常。** **但如果客户端只是接收消息，不调用任何 `publish()` 或 `send()` 方法，因此可能监测不到中断的连接** |
| 2 | **JMS 提供了 `ExceptionListener` 接口，用于捕获丢失的连接，并向客户端通知这个情况** |
| 3 | **JMS 提供者是通过驻留在客户端中的一些功能（客户端运行时环境）监测丢失的连接并调用该接口** |
| 4 | **可以在 `onException()` 中先关闭资源，再重新打开资源** |

```java
public interface ExceptionListener {
    void onException(JMSException exception);
}
```

> [!warning] 易错点
> **只消费不生产的客户端不会触发网络流量**，因此**收不到连接断开的异常**——**必须注册 `ExceptionListener`** 才能感知。这是纯消费者应用的必备写法。

---

## 第9章 Spring 和 JMS

> [!abstract] 本章主线
> Spring 把 JMS 抽象成两块：**`JmsTemplate`（同步收发）** + **消息侦听容器（异步 MDP 接收）**。
> 发送：`send(MessageCreator)` / `convertAndSend(Object)` / `convertAndSend(obj, MessagePostProcessor)`；接收：`receive()` / `receiveSelected(selector)` / `receiveAndConvert()` / `receiveSelectedAndConvert()`。
> 异步三种写法：`MessageListener` / `SessionAwareMessageListener` / `MessageListenerAdapter`（纯 POJO）；容器两种：`DefaultMessageListenerContainer`（可调线程 + XA）与 `SimpleMessageListenerContainer`。
> 最后讲 **`<jms:listener-container>` 命名空间**的 6 个属性。

### 9.1 Spring 消息传送体系结构

> [!note] 三大组件关系
> 1. 在 Spring 中，**JMS 模板和消息侦听容器是用于 JMS 消息传送的两个主要组件**。
> 2. **Spring 的 JMS 模板用于同步发送或接收消息**；**消息侦听容器则用于使用 MDP 异步接收消息**。
> 3. **Spring 自身并不提供一个 JMS 提供者，因此还需要一个外部 JMS 提供者。**
> 4. **JMS 模板和消息侦听容器的作用是将开发者与「连接 JMS 提供者、建立 JMS 连接、创建 JMS 会话」等细节隔离开。**

### 9.2 JmsTemplate 概览

- **`JmsTemplate` 是用于发送消息和接收消息的主要对象。**
- **使用它不必担心 JMS 连接、会话的创建，也不需要创建消息——它自动将 `String`、`Byte[]` 转换为合适的消息。**

```java
ApplicationContext ctx = new ClassPathXmlApplicationContext("app.xml");
JmsTemplate jmsTemplate = (JmsTemplate)ctx.getBean("jmsTemplate");
jmsTemplate.convertAndSend("AAA");
// 会自动创建 TextMessage 发送
```

**最小配置：**

```xml
<bean id="jmsTemplate" class="...">
    <property name="connectionFactory" ref="queueConnectionFactory" />
    <property name="destinationResolver" ref="destinationResolver" />
    <property name="defaultDestinationName" value="queue1" />
</bean>
```

> [!warning] 原文笔误标注
> 原文配置中写作 `destinationResovler`（`Resovler` 字母顺序错误），正确属性名为 **`destinationResolver`**。原文在 9.2 / 9.3.1 / 9.5 中反复出现该拼写，本笔记统一还原为 `destinationResolver` 并标注一次。

#### 9.2.1 send 方法

- 使用该方法，**需要创建一个 Spring 的 `MessageCreator` 类的实例**。
- **这个类通常被指定为 send 方法参数列表内的一个匿名内部类**，它**用于创建并运行一个 JMS `Message` 对象**，send 方法使用该 JMS `Message` 对象发送消息。

```java
// 向默认目的地发送消息
public void send(MessageCreator mc) throws JmsException
// 向指定 JNDI 名称的目的地发送消息
public void send(String destinationName, MessageCreator mc) throws JmsException
// 向 Destination 发送消息
public void send(Destination dest, MessageCreator mc) throws JmsException
```

#### 9.2.2 convertAndSend 方法

- **它调用一个默认的消息转换器**，自动完成：

| 入参 Java 类型 | 转换出的 JMS 消息类型 |
|---|---|
| `String` | **`TextMessage`** |
| Java 对象 | **`ObjectMessage`** |
| `Byte[]` 数组 | **`BytesMessage`** |
| `Map` | **`MapMessage`** |

```java
public void convertAndSend(Object message) throws JmsException
// 向指定 JNDI 名称的目的地发送消息
public void convertAndSend(String destinationName, Object message) throws JmsException
// 向 Destination 发送消息
public void convertAndSend(Destination dest, Object message) throws JmsException
```

> [!note] `MessagePostProcessor`
> **还可以为这三个方法分别都加入 `MessagePostProcessor`**——它用于**在消息上设置消息属性或消息头，或者在消息发送前执行其他逻辑**。

#### 9.2.3 receive 和 receiveSelected 方法

- **`receive` 用于从指定的队列或主题阻塞并等待一条消息。**
- 超时设置：**可以在 `jmsTemplate` bean 上设置 `receiveTimeout` 属性，或直接调用 `setReceiveTimeout` 方法设置接收延时。**

```java
public Message receive() throws JmsException
public Message receive(String destinationName) throws JmsException
public Message receive(Destination dest) throws JmsException
```

- **`receiveSelected` 使用 `String` 对象作为消息选择器：**

```java
public Message receiveSelected(String messageSelector) throws JmsException
```

> [!warning] 原文笔误标注
> 原文写作 `receiveSelected(Stirng messageSelector)`（`Stirng` 拼写倒置），正确为 `String`。

#### 9.2.4 receiveAndConvert 方法

- **使用该方法，在接收消息后将 JMS `Message` 对象转换为对应的 Java 对象类型。**

```java
public Object receiveAndConvert() throws JmsException
public Object receiveAndConvert(String destinationName) throws JmsException
public Object receiveAndConvert(Destination dest) throws JmsException
```

- **它们使用默认的消息转换器，或者使用 `jmsTemplate` bean 上设置的 `messageConverter` 属性指定的自定义消息转换器。**
- **有对应的方法 `receiveSelectedAndConvert`。**

### 9.3 连接工厂和 JMS 目的地

> [!note] 两种连接方式
> **`JmsTemplate` 使用两种方式与 JMS 提供者建立连接：① JNDI；② JMS 提供者支持的本地连接工厂和目的地类。**

#### 9.3.1 使用 JNDI

**1. 好处**：**使用 JNDI 的好处是进一步实现了应用程序和 JMS 提供者之间的去耦合。**

**2. 定义 `JndiTemplate` bean**（指定初始上下文工厂、提供者 URL 和安全凭证）：

```xml
<bean id="jndiTemplate" class="org.springframework.jndi.JndiTemplate">
    <property name="environment">
        <props>
            <prop key="java.naming.factory.initial">org.apache.activemq.jndi.ActiveMQInitialContextFactory</prop>
            <prop key="java.naming.provider.url">tcp://localhost:61616</prop>
            <prop key="java.naming.security.principal">system</prop>
            <prop key="java.naming.security.credentials">manager</prop>
       </props>
   </property>
</bean>
```

> [!warning] 原文笔误标注
> 原文写作 `<property name="enviroment">`（缺 `n`），正确为 **`environment`**；另第 74 行 `<prop key="java.naming.factory.initial" org.apache...Factory></props>` 缺 `>` 与值闭合，XML 形式有误。本笔记已还原为合法 XML 并标注。

**3. 定义 JMS 连接工厂 bean**（通常通过 JNDI 访问）：

- 通常使用 **`JndiObjectFactoryBean` 与 `CachingConnectionFactory`（或者 `SingleConnectionFactory`）结合起来使用**。

```xml
<bean id="jndiQueueConnectionFactory" class="...JndiObjectFactoryBean">
    <property name="jndiTemplate" ref="jndiTemplate"/>
    <!-- 连接工厂的 JNDI 名称 -->
    <property name="jndiName" value="QueueCF"/>
</bean>
<bean id="queueConnectionFactory"   class="...CachingConnectionFactory">
    <!-- 使用 jndiQueueConnectionFactory 定义的 ConnectionFactory 的一个引用 -->
    <property name="targetConnectionFactory"  ref="jndiQueueConnectionFactory"/>
    <!-- JMS Session 高速缓存大小 -->
    <property name="sessionCacheSize" value="1"/>
</bean>
```

**4. 定义 `JndiDestinationResolver` bean：**

- 作用：**允许使用 JNDI 名称指定 JMS 队列和主题目的地**；**`jmsTemplate` bean 使用 `JndiDestinationResolver`，从 JNDI 名称来创建 JMS `Destination`**；**同时这个 bean 引用 `jndiTemplate`，而且具有「在解析 JNDI 名称时修改行为」的属性**。

```xml
<bean id="destinationResolver" class="...JndiDestinationResolver">
    <property name="jndiTemplate" ref="jndiTemplate"/>
    <!-- true 表示会高速缓存已解析的目的地名称。JndiDestinationResolver 是根据名称
         高速缓存各个动态队列和主题，因此，如果使用动态队列和主题，就应该确认该
         名称在所有的队列和主题中唯一 -->
    <property name="cache" value="true"/>
    <!-- 如果为 true 表示会在没有找到 JNDI 名称的情况下，动态创建一个目的地 -->
    <property name="fallbackToDynamicDestination" value="false"/>
</bean>
```

| 属性 | 值 | 含义 / 注意事项 |
|---|---|---|
| `cache` | `true` | **高速缓存已解析的目的地名称**。**`JndiDestinationResolver` 根据名称高速缓存各个动态队列和主题**，因此**如果使用动态队列和主题，就应该确认该名称在所有的队列和主题中唯一** |
| `fallbackToDynamicDestination` | `false` | **为 `true` 时，会在没有找到 JNDI 名称的情况下动态创建一个目的地** |

**5. 最后定义 `JmsTemplate` bean：**

```xml
<bean id="jmsTemplate" class="...">
    <property name="connectionFactory" ref="queueConnectionFactory" />
    <property name="destinationResolver" ref="destinationResolver" />
    <property name="defaultDestinationName" value="queue1" />
</bean>
```

### 9.4 发送消息

- **在发送时，指定默认目的地既可以使用 `defaultDestination` 属性，也可以使用 `defaultDestinationName` 属性**——**`defaultDestination` 引用一个 JMS 目的地**。

#### 9.4.1 使用 send 方法

**使用该方法必须使用 `MessageCreator` 类创建要发送的 JMS `Message` 对象：**

```java
JmsTemplate jmsTemplate = (JmsTemplate)ctx.getBean("jmsTemplate");
jmsTemplate.send(new MessageCreator() {
    public Message createMessage(Session session) throws JMSException {
        TextMessage msg = session.createTextMessage();
        ...
    }
});
```

#### 9.4.2 使用 convertAndSend

> [!question] 问题
> **因为使用 `convertAndSend` 时，`Message` 对象不可访问，那么如何设置消息属性和应用程序属性？**

> [!note] 答案
> **使用 `MessagePostProcessor` 对象，通过它访问 `convertAndSend` 方法创建的 JMS `Message` 对象。**

```java
jmsTemplate.convertAndSend("aaaa", new MessagePostProcessor() {
    public Message postProcessMessage(Message message) {
        message.setJMSPriority(9);
        return message;
    }
});
```

#### 9.4.3 使用非默认 JMS 目的地

**两种方式：① 使用 JNDI 目的地名称；② 定义一个 JMS 目的地对象，并在 send 方法中使用该引用。**

**方式①：JNDI 目的地名称**

- 前提：**`JmsTemplate` 必须引用在 `destinationResolver` 属性中指定的 `JndiDestinationResolver`**。
- **使用 JNDI 名称只不过是在 send 方法中设置 JNDI 目的地名称的 `String` 值**，由 `JndiDestinationResolver` 解析名称对应的目的地。

```java
jmsTemplate.send("queue1", new MessageCreator() {
    public Message createMessage(Session session) throws JMSException {
        TextMessage msg = session.createTextMessage();
        ...
    }
});
// queue1 是 JNDI 目的地名称
```

**方式②：`javax.jms.Destination` 对象**

- 使用 **`JndiObjectFactoryBean`** 创建一个包含 JNDI 目的地的 Spring bean：

```xml
<bean id="queue1" class="..JndiObjectFactoryBean">
    <property name="jndiTemplate" ref="jndiTemplate"/>
    <property name="jndiName" value="queue1"/>
</bean>
```

```java
Destination queue = (Destination)ctx.getBean("queue1");
jmsTemplate.send(queue, new MessageCreator() {
    public Message createMessage(Session session) throws JMSException {
        TextMessage msg = session.createTextMessage();
        ...
    }
});
```

> [!warning] 两种方式的关键区别（必背）
> | 方式 | 解析时机 |
> |---|---|
> | **JNDI 名称** | **在 send 时不会解析该名称，直到 send 方法可以发送消息为止**（延迟解析） |
> | **JMS 目的地引用** | **当 JMS 目的地 bean 处于 Spring 上下文初始加载期间时，就会解析该名称**（启动即解析） |

### 9.5 同步接收消息

- **同步接收消息同发送消息一样，也使用 `JmsTemplate` 类。**
- **在配置 `JmsTemplate` 时，可以增加一个额外的属性 `receiveTimeout` 指定接收延时时间**——**这个属性使用 `long` 值，其中包含以毫秒为单位的接收延时值**。
- **当不指定该延迟值时，默认为 `0`，表示接收者应该阻塞并一直等待。**

```xml
<bean id="jmsTemplate" class="...">
    <property name="connectionFactory" ref="queueConnectionFactory" />
    <property name="destinationResolver" ref="destinationResolver" />
    <property name="defaultDestinationName" value="queue1" />
    <property name="receiveTimeout" value="3000" />
</bean>
```

**其余两条：**
- **也可以使用 `receiveAndConvert()` 方法接收消息并转换为相关对象。**
- **还可以使用带有消息过滤的接收方法：`receiveSelected()` 和 `receiveSelectedAndConvert()`。**

### 9.6 消息驱动 POJO

> [!note] 三种配置方式
> 在 Spring 中，有 **3 种不同方式配置异步消息侦听器**：
> 1. **实现 `javax.jms.MessageListener` 接口**；
> 2. **实现 Spring 的 `SessionAwareMessageListener`**；
> 3. **在 Spring 的 `MessageListenerAdapter` 类中包装一个 POJO**。
>
> **所有这些方法都使用一个消息侦听容器。**

#### 9.6.1 Spring 消息侦听容器

- **消息驱动 POJO 创建在一个消息侦听容器的上下文内。消息侦听容器绑定了：连接器工厂、JMS 目的地、JNDI 目的地解析器，以及消息侦听 bean。**
- **Spring 提供两类消息侦听容器：`DefaultMessageListenerContainer` 和 `SimpleMessageListenerContainer`。**

| 能力 | `DefaultMessageListenerContainer` | `SimpleMessageListenerContainer` |
|---|---|---|
| 指定并发侦听器线程数 | **都允许** | **都允许** |
| **运行时动态调整侦听器线程数** | ✅ **能** | ❌ 不能 |
| **与 XA 事务集成** | ✅ **能** | ❌ **不行** |

> [!note] 选型结论（必背）
> - **对于使用本地事务管理，而且无须根据负载条件变化而调整线程、会话或连接的简单消息应用程序，应使用 `SimpleMessageListenerContainer`。**
> - **对于使用外部事务管理或者可能要调整的 XA 事务的消息应用程序，应使用 `DefaultMessageListenerContainer`。**

**配置示例：**

```xml
<!-- 前面配置一样 -->
...
<bean id="messageListener" class="SimpleJMSReceiver"/>
<bean id="jmsContainer" class="...DefaultMessageListenerContainer">
    <property name="connectionFactory"  ref="queueConnectionFactory" />
    <property name="destinationResolver"  ref="destinationResolver" />
    <property name="concurrentConsumers"  value="3" />
    <property name="destinationName"  value="queue1" />
    <property name="messageListener"  ref="messageListener" />
</bean>
```

> [!warning] 原文笔误标注
> 原文属性写作 `concurrentConsumer`（单数）与 `destinaionName`（`destinaion` 拼写倒置）；Spring 中实际属性名为 **`concurrentConsumers`**（复数）与 **`destinationName`**。本笔记已还原并标注。

#### 9.6.2 使用 MessageListener 接口

- **最简单的消息驱动 POJO 形式，就是实现 `javax.jms.MessageListener` 接口的异步接收者。**
- POJO 接收者（`SimpleJMSReceiver`）实现了 `javax.jms.MessageListener` 接口，**该接口的实现者又连接到 `DefaultMessageListenerContainer`**。
- **使用方法就是重写该接口的 `onMessage` 方法即可。**

> [!warning] 原文笔误标注
> 原文写作 `javax.JMS.MessageListener`（`JMS` 大写），正确包名是全小写的 **`javax.jms.MessageListener`**。

#### 9.6.3 使用 SessionAwareMessageListener 接口

- **Spring 框架提供一个名为 `SessionAwareMessageListener` 的 `javax.jms.MessageListener` 接口的扩展**，**它也必须重写 `onMessage` 方法**。
- **与 `MessageListener` 不同的是：除了访问 `Message` 对象，该接口还可以访问 `Session` 对象。**

```java
void onMessage(Message message, Session session) throws JMSException
```

> [!note] 何时需要它
> **使用到这种接口的情况是要向发送者发回一条响应消息，此时需要使用 `Session` 构建 `MessageProducer`。**

```java
public void onMessage (Message message, Session session) throws JMSException {
    if (message instanceof TextMessage) {
        String text = ((TextMessage)message).getText();
        // 发送响应
        MessageProducer sender = session.createProducer(message.getJMSReplyTo());
        msg.setJMSCorrelationID(message.getJMSMessageID());
        msg.setText("response");
    } else {
        throw new IllegalStateException(...);
    }
}
```

> [!warning] 原文代码不完整标注
> 上段原文中 **`msg` 变量未定义**（未见创建语句，应为 `session.createTextMessage()` 的返回值），原文此处代码不完整，如实标注。

#### 9.6.4 使用 MessageListenerAdapter

**该对象包装一个标准的 POJO 接收者类（由开发者完成）。构建 POJO 类有好几种方式：**

| # | 方式 |
|---|---|
| ① | **默认的处理方式，实现 `handleMessage` 方法** |
| ② | **将侦听器类上自定义的方法指定为侦听器方法** |
| ③ | **直接消费 JMS `Message` 对象** |

**① 默认消息处理方法**

- **默认情况下，`MessageListenerAdapter` 根据正在接收的 JMS 消息类型，在 POJO 中寻找对应的 `handleMessage` 方法：**

```java
public void handleMessage(String message) {....}
public void handleMessage(byte[] message) {....}
public void handleMessage(Map message) {....}
public void handleMessage(Object message) {....}
```

```xml
<bean id="messageListener" class="...MessageListenerAdapter">
    <constructor-arg>
        <bean class="SimpleJMSReceiver"/>
    </constructor-arg>
</bean>
<bean id="jmsContainer" class="...DefaultMessageListenerContainer">
    <property name="connectionFactory"  ref="queueConnectionFactory" />
    <property name="destinationResolver"  ref="destinationResolver" />
    <property name="concurrentConsumers"  value="3" />
    <property name="destinationName"  value="queue1" />
    <property name="messageListener"  ref="messageListener" />
</bean>
```

- **如果要使用默认的消息侦听器处理方法，只要通过 `constructor-arg` 属性将消息驱动 POJO 连接到 `MessageListenerAdapter`。**
- **定义自己的消息驱动 POJO，只要为待消费的每种 JMS 消息类型定义一个 `handleMessage` 方法。**

```java
public class SimpleJMSReceiver {
    public void handleMessage(String message) {
        ...
    }
}
```

> [!note] 价值所在（必背）
> **`SimpleJMSReceiver` 不引用任何 JMS API 接口。唯一要做的就是写入必要的、与正在接收的 JMS 消息类型对应的 POJO `handleMessage` 方法。**

**② 自定义消息处理方法**

- **必须将 `MessageListenerAdapter` 的 `defaultListenerMethod` 属性设置为用作消息处理器的方法名称**；
- **还必须指明 `MessageListenerAdapter` 是否应该转换消息体，或将标准 JMS `Message` 类型传送给消息处理方法。**

```xml
<bean id="messageListener" class="...MessageListenerAdapter">
    <constructor-arg>
        <bean class="TradeOrderManager" />
    </constructor-arg>
    <property name="defaultListenerMethod" value="createTradeOrder" />
</bean>
```

```java
public class TradeOrderManager {
    public void createTradeOrder(String xml) {
        ..
    }
}
```

**③ 使用 `MessageListenerAdapter` 的终极价值：**
- **POJO 根本没有意识到消息传送。**
- **这是真正的价值：从 POJO 中抽象出消息传送和通信逻辑的能力，这样 POJO 就会专注于业务逻辑，而不是消息传送基础设施。**

> [!warning] 原文笔误标注
> 本节 XML 中原文写作 `<construct-arg>` 与 `</contruct-arg>`，正确标签为 **`<constructor-arg>` / `</constructor-arg>`**，本笔记已还原。

#### 9.6.5 消息转换限制

- 上一节的 `TradeOrderManager` **还可以替换为直接消费 JMS 类型的方法**：

```java
public class TradeOrderManager {
    public void createTradeOrder(TextMessage xml) {
        ..
    }
}
```

> [!warning] 代价
> **但这样就很难在 JMS 环境外测试**（POJO 又被 JMS API 绑死了，失去 9.6.4 强调的解耦价值）。

### 9.7 Spring JMS 命名空间

**命名空间配置 `<beans>` 元素：**

```xml
<beans xmlns="..."
            xmlns:xsi="..."
            xmlns:jms="http://www.springframework.org/schema/jms"
            xsi:schemaLocation="....
            http://www.springframework.org/schema/jms
            http://www.springframework.org/schema/jms/spring-jms-2.5.xsd">
```

> [!warning] 原文笔误标注
> 原文 `xsi:schemaLocation` 中的两处 URL 写作 **`http://www.springframework/schema/jms`**（缺 `.org`），正确为 **`http://www.springframework.org/schema/jms`**，本笔记已还原。

**对比：不用命名空间 vs 用命名空间**

> [!note] 痛点
> **如果没有使用 JMS 命名空间，就必须为每条消息侦听器定义单独的 `DefaultMessageListenerContainer` bean。**

**不用命名空间（每个 listener 一个容器，配置大量重复）：**

```xml
<bean id="messageListener1" class="SimpleJMSReceiver"/>
<bean id="messageListener2" class="SimpleJMSReceiver"/>

<bean id="jmsContainer1" class="...DefaultMessageListenerContainer">
    <property name="connectionFactory"  ref="queueConnectionFactory" />
    <property name="destinationResolver"  ref="destinationResolver" />
    <property name="concurrentConsumers"  value="3" />
    <property name="destinationName"  value="queue1" />
    <property name="messageListener"  ref="messageListener1" />
</bean>
<bean id="jmsContainer2" class="...DefaultMessageListenerContainer">
    <property name="connectionFactory"  ref="queueConnectionFactory" />
    <property name="destinationResolver"  ref="destinationResolver" />
    <property name="concurrentConsumers"  value="3" />
    <property name="destinationName"  value="queue2" />
    <property name="messageListener"  ref="messageListener2" />
</bean>
```

**使用 JMS 命名空间：**

```xml
<jms:listener-container connection-factory="queueConnectionFactory"
                                       destination-resolver="destinationResolver"
                                       concurrency="3">
    <jms:listener destination="queue1"  ref="messageListener1" />
    <jms:listener destination="queue2"  ref="messageListener2" />
</jms:listener-container>
```

> [!warning] 原文笔误标注
> 原文闭合标签写作 **`<jms:listener-container>`**（未加 `/`），正确应为 **`</jms:listener-container>`**，本笔记已还原。

**`<jms:listener-container>` 的 6 个属性：**

| # | 属性 | 说明 |
|---|---|---|
| ① | `container-type` | **可选**，表示消息侦听容器的类型：**`default`（默认）** 和 **`simple`**，分别对应 **`DefaultMessageListenerContainer`** 和 **`SimpleMessageListenerContainer`** |
| ② | `message-converter` | **可选**，用于**将 JMS `Message` 对象转化为对应 Java 对象的消息转换器引用**。**没有指定则默认使用 `SimpleMessageConverter`**；**如果不想让消息侦听容器转换消息，那么将这个属性设置为 `null`** |
| ③ | `concurrency` | **规定消息侦听容器应该为每个侦听器启动的并发侦听线程数**。**如果必须保持队列中的消息顺序，那么使用默认属性 `1`** |
| ④ | `destination-type` | 可能取值：**`queue`、`topic` 和 `durableTopic`**。**默认取值是 `queue`**，**只有发布/订阅模型才需要指定这个属性** |
| ⑤ | `acknowledge` | **确认模式** |
| ⑥ | `client-id` | **用于持久订阅者**，表示消息侦听容器使用的是 **JMS 客户端 ID** |

> [!note] 两条实用结论
> 1. **保序 ⇒ `concurrency="1"`**（多线程并发消费必然打破队列顺序）。
> 2. **持久订阅 ⇒ 必须配 `client-id` + `destination-type="durableTopic"`**。

> [!warning] 原文笔误标注
> 原文属性名写作 `concurrentConsumer` 与 `SimpleMessageConvert`（缺 `er`），本笔记按命名空间写法统一为 `concurrency` 与 `SimpleMessageConverter` 并标注。

---

## 第11章 消息传送设计注意事项

> [!abstract] 本章主线
> 三个架构级议题：**① 内部目的地 vs 外部目的地拓扑**；**② 请求/应答的两种实现**（手工 `JMSCorrelationID` + 选择器 vs `QueueRequestor` 临时队列）；**③ 三种设计反模式**（单用途队列、过度使用消息优先级、滥用消息头）。
> 本章的价值在于：**它把前面所有章节的 API 知识转成「什么时候不该这么用」的判断力**。

### 11.1 内部目的地与外部目的地

> [!note] 两种拓扑
> **JMS 提供者两种主要的拓扑结构：内部目的地和外部目的地。**
> - **内部目的地拓扑结构**：指**由应用服务器管理的队列和主题**，该应用服务器**还驻留基于 Web 或基于服务器的应用程序**。
> - **外部目的地拓扑结构**：指**在基于 Web 或基于服务器的应用程序上下文之外的专用系统上管理的队列和主题**。

#### 11.1.1 内部目的地拓扑结构

| # | 要点 |
|---|---|
| 1 | **队列和主题是由应用服务器管理的**，该服务器**同时驻留了 war、jar 等文件**。**外部消息消费者或接收者必须连接应用服务器（通常通过 TCP/IP）来发送和接收消息** |
| 2 | **使用 J2EE 应用服务器作为 JMS 提供者，会将消息生产者和消费者限制在 Java 平台（即 JMS）上**。**再次（再者），应用服务器同时起到「应用程序驻留」和「消息提供者」的双重作用，会导致性能问题** |
| 3 | **这种方式不是最好的**。**一般用于基于 Java 的自包含应用程序**——它**利用消息传送来对内部组件解耦，进而降低系统瓶颈** |

#### 11.1.2 外部目的地拓扑结构

> [!note] 优势（一句话）
> **解决上述问题，支持异构集成，为应用程序和 JMS 提供者提供高度分离。**

> [!warning] 原文笔误标注
> 原文本节标题写作「**外部目的拓扑结构**」（缺「地」字），应为「外部**目的地**拓扑结构」，本笔记已补全并标注。

### 11.2 请求/应答消息传送设计

#### 11.2.1 手工方式（第4章做法的回顾）

**① 消息接收者（应答方）：**

```java
// 设置关联 ID，并向指定响应队列发送响应
tmsg.setJMSCorrelationID(message.getJMSMessageID());
QueueSender qSender = qSession.createSender((Queue)message.getJMSReplyTo());
qSender.send(tmsg);
```

**② 消息发送者（请求方）：使用消息过滤接收响应**

```java
String filter = "JMSCorrelationID= '" + msg.getJMSMessageID() + "'";
qSession.createReceiver(responseQ, filter);
```

> [!warning] 原文笔误标注
> 原文写作 `setCorrelationID(message.geJMSMessageID())`（`ge` 漏 `t`）与 `String filer`（应为 `filter`），本笔记已还原。

#### 11.2.2 使用 `QueueRequestor` 改造

> [!note] 价值
> **可以使用 `javax.jms.QueueRequestor` 类进行改造**——**发送者和接收者不必担心设置 `JMSCorrelationID` 头属性，也不必创建对应的 `QueueReceiver` 来接收应答**。
> **机制：`QueueRequestor` 创建唯一的临时队列，它的引用通过 `JMSReplyTo` 消息头属性传给了消息接收者。**
> **使用临时队列，可以向接收响应者确保：该队列下一条可用消息就是对前面发送的贷款请求消息的响应**（因为该临时队列只服务这一次请求）。

**QBorrower（请求方）：**

```java
QueueRequestor requestor = new QueueRequestor(qSession, requestQ);
// 返回的响应消息，阻塞等待响应
TextMessage tmsg = (TextMessage)requestor.request(msg);
```

- **该类不需要在 JNDI 上查找一个队列发送消息**。
- **`QueueRequestor` 类为贷款响应消息创建一个临时队列**——**您既不需要指定一个受管队列来处理响应，也不需要在 JMS 提供者中单独管理一个队列**。

**QLender（应答方）：无需设置 `JMSCorrelationID`，只需要：**

```java
QueueSender qSender = qSession.createSender((Queue)message.getJMSReplyTo());
qSender.send(msg);
```

> [!warning] `QueueRequestor` 的 3 个致命限制（必背）
> 1. **无法设置延时值**——**消息消费者未作出响应，消息生产者就会挂起，还可能要重启服务**。
> 2. **`QueueRequestor` 不是事务性的**。
> 3. **无法设置 `CLIENT_ACKNOWLEDGE` 确认模式**。

> [!info] 两种请求/应答实现对比
> | 维度 | 手工（`JMSCorrelationID` + 选择器） | `QueueRequestor` |
> |---|---|---|
> | 响应队列 | **受管队列**（需 JNDI 配置） | **临时队列**（自动创建，无需管理） |
> | 关联 | 请求方要用选择器过滤 `JMSCorrelationID` | **自动**（临时队列独占，下一条即是响应） |
> | 应答方 | 必须 `setJMSCorrelationID(...)` | **无需设置** |
> | 超时 | **可设 `receive(timeout)`** | **无法设置延时值 → 可能永久挂起** |
> | 事务 | 支持 | **不支持** |
> | 确认模式 | 支持 `CLIENT_ACKNOWLEDGE` | **不支持** |

### 11.3 消息传送设计反模式

#### 11.3.1 单用途队列

> [!note] 反模式定义
> **这种反模式就是使用一个单用途队列来设计系统**——**使用单独队列处理不同的消息类型**（如**图书订单、订单状态请求和订单取消**）。
> **但是，使用单用途队列处理同一消息类型（图书订单）时，也可能会出现这个问题。**

**典型症状：**
- **使用单用途队列的系统，常常会拥有用作「队列路由器」的单个消息侦听器类。**
- **路由器侦听接收队列的下一条消息，确定消息类型，并将处理流程重定向至其他消息处理类来处理该消息。**
- **路由规则基于：JMS 消息类型（`TextMessage`、`StreamMessage` 等）、自定义消息属性，甚至是 `JMSType` 消息头（但该消息头可能被 JMS 提供者使用）。**

**路由器代码示例：**

```java
public void onMessage(Message message) {
    String xml = ((TextMessage)message).getText();
    int type = message.getIntProperty("type");
    if (type == NEW_BOOK_ORDER) {
        orderProcessor.placeOrder(xml);
    } else if (type == ORDER_STATUS) {
        statusProcessor.checkOrderStatus(xml);
    }
   ...
   else {
        throw new Exception("Invalid Order type");
   }
}
```

**缺点①：无法按消息类型平衡负载（不同消息类型场景）**

> [!warning] 核心问题
> **由于所有消息使用同一队列，所以不可能根据消息类型平衡系统负载。**
> 例子：**如果队列包含 100 个新图书的订单，此时再发送一条消息取消某个订单，那么 `CANCEL_ORDER` 消息就会排在第 101 位，直到前面的 100 个图书订单处理完之后才能被接收。**
> 根因：**该类的问题只是获取队列下一条消息，没有考虑类型。使用这种方式，要为不同类型的消息提供最优吞吐量是不可能的。**
> **改进方式：使用多个队列。**

**缺点②：同一消息类型 ≠ 同一处理优先级（同源不同渠道场景）**

- 场景：**处理同一消息类型时，假设这些消息来自不同渠道（一个是在线，一个是成批）**；**来自在线渠道需要立即对图书订单反馈，而来自成批订单则不需要响应**。
- 问题：**仅仅是消息类型相同，并非意味着消息自身也是相同的**。这个场景会和「使用多个消息类型」遇到的问题一样——**如果订单队列深度是 400，在接收成批消息后，立即接收 `NEW_BOOK_ORDER` 的在线请求，也无法及时处理**。
- **改进方式（临时方案）：使用消息优先级为在线消息分配一个更高的优先级，从而有效地将在线消息移动到队列前面。**
- **但这引入另一个反模式：过度使用消息优先级。**

> [!warning] 原文笔误标注
> 原文「将处理流程**冲定向**至其他消息处理类」应为「**重定向**」；`CANCEL_ODER` 应为 `CANCEL_ORDER`（原文漏 `R`）。本笔记已还原。

#### 11.3.2 过度使用消息优先级

> [!warning] 核心问题
> **使用消息优先级的问题是：所有可用于处理更高优先级消息的侦听器线程，可能会被低优先级消息处理占用。因此，优先消息的处理速度要慢于它们原来可以达到的速度。**

**通用规则（必背）：**
- **设置消息优先级有时候很必要**；
- **不过，通用的规则是：使用消息优先级时，始终要问自己「使用单一队列是否更有意义」**；
- **过多消息优先级也无法掩盖更深层次的问题。**

> [!warning] 原文编号缺失
> 本小节原文编号为 1 后直接到 **3，缺 2**，如实标注。

#### 11.3.3 滥用消息头

> [!warning] 语料缺失标注
> 原文 `11.3.3 滥用消息头` **只有小节标题，正文内容在语料中缺失**（无后续文字）。**不对此做虚构补充**，如实标注为「原文此处缺失」。
> 结合 11.3.1 的上下文可推断其指向：**用 `JMSType` 等消息头承载业务路由语义**（而 `JMSType` 可能被 JMS 提供者占用），但**原文并未展开**，笔记不做推断性扩写。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 消息传送机制的 5 个优点分别是什么？其中「缓解系统瓶颈」的经典场景是什么？
> 2. 提高可伸缩性的两种方法？为什么说水平扩展的天花板在数据库？
> 3. 企业消息传送的三种中间件体系结构是什么？集中式/分散式/混合式各自的通信方式与拓扑？
> 4. 为什么异步消息是「独立的自主单元」？自包含意味着什么？
> 5. P2P 与 Pub/Sub 在「拉取 vs 推送」「一对一 vs 一对多」「持久订阅」上的差异？
> 6. JMS API 的 7 个核心接口是哪些？哪些必须用 JNDI 获取？其余靠什么创建？
> 7. **JMS 与 JDBC 在事务承载对象上的关键差异是什么？**（Session vs Connection）
> 8. RPC 与消息传送在耦合度、阻塞性、故障影响上的对比？
> 9. `jndi.properties` 里那 6 个属性各是什么含义？ActiveMQ 默认端口是多少？
> 10. `Connection.start()` 应该在什么时候调用？为什么？
> 11. `createTopicSession(boolean, int)` 两个参数各是什么含义？事务性会话下确认模式会怎样？
> 12. `TopicSubscriber` 能注册几个 `MessageListener`？会话的线程限制是什么？
> 13. JMS 消息的 3 个组成部分？哪些自动分配的消息头会被提供者重写（哪 3 个例外）？
> 14. 7 个自动分配的消息头 + 3 个开发者分配的消息头分别是哪些？
> 15. `JMSDeliveryMode` 两种模式的语义与故障表现？默认值是什么？
> 16. 怎么关闭 `JMSMessageID` / `JMSTimestamp` 的生成？各自收益是什么（时间戳能省几个字节）？
> 17. 设置消息有效期用哪个方法？为什么不能用 `setJMSExpiration()`？默认值 0 意味着什么？
> 18. `JMSPriority` 的范围与普通/加急分界？默认值多少？
> 19. 消息属性值的合法类型有哪些？消息发送后属性变成什么状态？怎样破解？
> 20. 6 种消息类型各自的有效负载是什么？哪种可移植性最好？哪种只能 Java 之间用？
> 21. `StreamMessage` 与 `BytesMessage` 的本质区别？把 `long` 当 `short` 读，两者分别怎样？
> 22. `StreamMessage` 的转换规则表：写 `byte` 能读成哪些？写 `String` 能读成哪些？
> 23. 3 种确认模式的名称与语义？`acknowledge()` 只在哪种模式生效？
> 24. P2P 的 4 条特性？队列里消息何时被删除？消费者不在线时消息怎样？
> 25. 为什么「消息必须由 Session 创建，`new` 无效」？
> 26. `receive()` 不指定超时会怎样？超时返回什么？不确定类型时怎么办？
> 27. 消息关联的两种做法？`UUID` 方案解决什么问题？
> 28. 多接收者负载均衡对消息顺序的影响？重传会怎样？
> 29. `QueueBrowser` 的三条性质？遍历完要做什么？
> 30. Pub/Sub 的 6 条特性？为什么「主题不是存消息的容器」？
> 31. 持久订阅怎么创建？长期离线的代价是什么？怎么正确退订（顺序）？
> 32. 动态订阅者 vs 受管订阅者的定义方式？
> 33. 消息选择器由哪三要素组成？**能不能参考消息体？**
> 34. 哪些 JMS 消息头**不能**用作选择器标识符？各自原因是什么？
> 35. 三值逻辑真值表：`False AND Unknown`、`True OR Unknown` 各是什么？怎么规避 Unknown？
> 36. `LIKE` 的两个通配符？`String` 常量里的单引号怎么转义？
> 37. `noLocal` 参数的含义？`messageSelector` 传 `null` 或 `""` 意味着什么？
> 38. 选择器创建后能否修改？要修改怎么办？
> 39. 被选择器过滤掉的消息在 P2P 与 Pub/Sub 中分别去哪了？由此引出的队列驻留风险是什么？
> 40. 两种消息过滤设计方式（消息过滤 vs 多目的地）各自过滤发生在哪一端？
> 41. 三种确认模式中，为什么说 `DUPS_OK_ACKNOWLEDGE` 不一定更快？
> 42. `AUTO_ACKNOWLEDGE` 下去重的常用技术是什么？依据是什么？
> 43. `acknowledge()` 确认的范围是什么？消息组为什么必须用 `CLIENT_ACKNOWLEDGE`？
> 44. 消息编组在 P2P 下会遇到什么问题？`JMSXGroupID` 怎么解决？怎么关闭一个消息组（设成几）？
> 45. 事务性会话中，发送侧忘了 `commit()` 会发生什么（最危险）？接收侧忘了呢？
> 46. 事务有显式 `begin` 吗？`getTransacted()` 干什么用？
> 47. 2PC 由哪两个 Java 包实现？8 个 XA 版 JMS 对象有哪些？`XAResource` 谁用？
> 48. 为什么纯消费者应用必须注册 `ExceptionListener`？
> 49. Spring JMS 的两大组件是什么？Spring 自己提供 JMS 提供者吗？
> 50. `convertAndSend` 的 4 种类型转换映射（`String`/对象/`Byte[]`/`Map`）？
> 51. 用 `convertAndSend` 时怎么设置消息头/属性？（`MessagePostProcessor`）
> 52. `receiveTimeout` 默认值是多少？代表什么行为？
> 53. 异步 MDP 的 3 种配置方式？两种容器的能力差异（动态线程、XA）与选型结论？
> 54. `SessionAwareMessageListener` 比 `MessageListener` 多拿到什么？什么时候需要它？
> 55. `MessageListenerAdapter` 默认的 `handleMessage` 有哪几种重载？自定义方法名配哪个属性？它的核心价值是什么？
> 56. `<jms:listener-container>` 的 6 个属性？`destination-type` 的 3 个取值？保序时 `concurrency` 应设几？持久订阅要配什么？
> 57. 内部目的地 vs 外部目的地拓扑的差异与各自适用场景？
> 58. `QueueRequestor` 的机制（临时队列 + `JMSReplyTo`）与 3 个限制？
> 59. 单用途队列反模式的两个缺点与各自改进方式？
> 60. 过度使用消息优先级的根因问题是什么？通用规则是什么？

## 相关笔记

- [[JMS]]
- [[消息队列]]
- **消息中间件**
- **ActiveMQ**
- **Spring**
- **JmsTemplate**
- **JNDI**
- [[RPC]]
- **2PC**
- **JTA**
- [[JDBC]]
- **UUID**
- **SQL92**
- **消息选择器**
- **持久订阅**
- [[事务]]

