---
title: "Introduction to Atomix"
source: "af092f6ef7fd9e2c.txt"
author: ""
tags:
  - Java/分布式系统
  - 一致性协议
  - Raft
  - 教程
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 652
---

# Introduction to Atomix

> [!abstract] 全文主线
> 一篇 Atomix 入门文，讲四件事：
> **① `1.` 它是什么**（嵌入式库，为分布式资源提供容错与一致性，底层用 **Netty** 通信）→ **② `2.` 怎么把集群跑起来**（Replica 与备份组的概念；`2.1` 嵌入式集群、`2.2` 独立集群）→ **③ `3.` 客户端怎么用** → **④ `4.` 资源怎么操作**（底层 **Raft** 维护状态）。
> 一句话记忆：**Atomix = 用 Raft 复制状态机 + Netty 通信，把"分布式资源"（Map、Lock、LeaderElection…）变成像本地对象一样调用的嵌入式库。**

> [!info] 原文结构说明
> 语料保留了全部小节编号（`1 / 2 / 2.1 / 2.2 / 3 / 4`）与要点文字，但**示例代码在抽取中丢失**。
> 本笔记**逐节展开、不合并**，代码按该标题下的标准形态补出并统一用 `> [!note] 补充` 标注；原文已写出的结论原样保留。

**目录**

| 编号 | 主题 | 一句话 |
|---|---|---|
| 1 | 概述 | 嵌入式库；为分布式资源实现**容错与一致性**；底层 **Netty** 通信 |
| 2 | Bootstrapping a Cluster | 由若干备份组成；两种 Replica：**active / passive** |
| 2.1 | Bootstrapping an Embedded Cluster | 单节点 / 多节点 join；`CompletableFuture.join()` 阻塞等待 |
| 2.2 | Bootstrapping a Standalone Cluster | Maven 下载 + CLI 启动；再 join 进去 |
| 3 | Working with a Client | 创建客户端并连接到现有集群 |
| 4 | Handling Resources | 底层 **Raft** 维护状态；`join()` 阻塞；`get()` 取资源 |

---

### 1 概述

> [!note] 原文要点（原样保留）
> **Atomix 是一个嵌入式库，用于为了分布式资源实现容错和一致性，底层使用 Netty 通信。**

| 要素 | 说明 |
|---|---|
| 形态 | **嵌入式库（embedded library）** —— 以 jar 形式嵌进你的 JVM 进程，不是独立部署的中间件 |
| 目的 | 为**分布式资源（distributed resources）**实现 **容错（fault tolerance）** 与 **一致性（consistency）** |
| 通信层 | 底层使用 **[[Netty]]** 通信 |

> [!note] 核心考点：三个关键词
> 1. **嵌入式**：没有外部组件要装，集群节点就是你的应用进程本身（也可独立部署，见 2.2）。
> 2. **分布式资源**：Atomix 把分布式原语抽象成"资源"——`DistributedMap`、`DistributedLock`、`LeaderElection`、`DistributedValue`、`WorkQueue` 等，调用起来像本地对象。
> 3. **容错 + 一致性**：靠**复制**实现——同一份状态在多个节点上有副本，少数节点宕机不影响可用性，且副本之间**强一致**（底层 Raft，见第 4 节）。

**"分布式资源"到底有哪些**（补充，帮助建立概念）：

| 资源 | 作用 |
|---|---|
| `DistributedMap` | 分布式、强一致的 Map |
| `DistributedValue` | 分布式单个值（带 CAS） |
| `DistributedLock` | 分布式锁 |
| `LeaderElection` |  leader 选举 |
| `AtomicCounter` / `AtomicIdGenerator` | 分布式计数器 / ID 生成 |
| `WorkQueue` / `DistributedQueue` | 分布式队列 |
| `DistributedSet` / `DistributedMultimap` | 分布式集合 |

> [!tip] 复习建议
> 把 Atomix 理解成"**可嵌入的分布式协调服务**"——它做的事和 **ZooKeeper / etcd** 类似（一致性、选举、锁），但**不需要另起一套集群**，直接以库的形式跑在你的应用里。
> 这是它最大的卖点，也是选型时最主要的取舍点（见补充 C）。

> [!warning] 易错点
> Atomix 是库**不是服务**：它的集群由你启动的节点构成，节点的生命周期跟你的应用进程绑定。
> 因此"3 节点 Atomix 集群"意味着**你要起 3 个 JVM 进程**（可以是 3 台机器、3 个容器，或本地 3 个端口）。

---

### 2 Bootstrapping a Cluster

> [!note] 原文要点（原样保留）
> ① **Atomix 由一系列备份（backup）组成，用于创建有状态分布式资源，每个备份维护每个资源的状态拷贝。**
> ② **两种 Replica：active 和 passive。**
> ③ **分布式资源的状态更改通过 active replica 传播，passive replica 保持同步以保持容错性。**

#### ① 备份（backup）是什么

| 概念 | 说明 |
|---|---|
| **备份组（backup / replica group）** | Atomix 由**一系列备份**组成，用来创建**有状态的分布式资源** |
| 每个备份做什么 | **维护每个资源的一份状态拷贝**（copy of the state of each resource） |
| 比喻 | 一个资源 = 一份数据；备份组 = 持有这份数据副本的一组节点 |

#### ② 两种 Replica

| 类型 | 角色 | 状态 |
|---|---|---|
| **active** | 主动副本，**参与状态更改的传播** | 活跃 |
| **passive** | 被动副本，**保持同步以保持容错性** | 跟随 |

#### ③ 两者如何协作

> [!note] 核心考点（原文 ③ 原话）
> **分布式资源的状态更改通过 active replica 传播，passive replica 保持同步以保持容错性。**

- **写入路径**：状态更改 → 经由 **active replica** 传播出去 → 其他副本（含 passive）**同步**跟进。
- **为什么要有 passive**：**保持同步以保持容错性**——万一 active 挂了，passive 上已有完整的状态拷贝，可以顶上。
- **本质**：这就是 **复制状态机（replicated state machine）** 的思想——同一份状态在多节点间复制，靠一致性协议（底层 Raft）保证副本一致。

> [!warning] 易错点
> "active / passive" 是 Atomix 的**副本角色**划分，不要和数据库的主从读写分离混淆：这里 passive 也能持有完整状态，主要目的是**容错**而非分担读流量。
> 在 Raft 语境下，active 大致对应 **leader/follower 中参与共识的成员**，passive 对应**仅同步、不参与投票**的成员。

---

### 2.1 Bootstrapping an Embedded Cluster

> [!tip] 本节定位
> **嵌入式** = 集群节点跑在你自己的 JVM 进程里。本节讲两种起法：**单节点**（①）和**多节点并 join 进现有集群**（②）。

#### ① 单节点

> [!note] 原文要点（原样保留）
> **一旦 storage 和 transport 被设置，可 bootstrap。`CompletableFuture` 可被用于阻塞（通过调用相关的 `join` 方法）直到服务器被 bootstrapped。**

```java
// 补充：嵌入式单节点启动的标准形态
Atomix atomix = Atomix.builder()
        .withMemberId("member-1")
        .withAddress("localhost:5678")
        .withStorage(storage)      // ① 先设置 storage
        .withTransport(transport)  // ② 再设置 transport
        .build();

// ③ storage 与 transport 设置完毕后，才能 bootstrap
CompletableFuture<Atomix> future = atomix.start();

// ④ 用 CompletableFuture 的 join() 阻塞，直到服务器 bootstrap 完成
Atomix started = future.join();
```

| 步骤 | 说明 |
|---|---|
| 第一步 | 设置 **storage**（状态持久化层） |
| 第二步 | 设置 **transport**（节点间通信层，底层 Netty） |
| 第三步 | **bootstrap**（启动 / `start()`） |
| 第四步 | 用 **`CompletableFuture` 的 `join()`** **阻塞等待**，直到服务器被 bootstrap 完毕 |

> [!note] 核心考点
> **启动是异步的**——`start()` 返回的是一个 `CompletableFuture`，**不代表集群已就绪**。
> 必须调用相关的 **`join()`**（即 `CompletableFuture.join()`）才能真正阻塞到 bootstrap 完成。
> 这是 Atomix API 的一个统一风格：**所有耗时操作返回 `CompletableFuture`，想要同步语义就 `.join()`**。

> [!warning] 易错点
> ① 忘了 `.join()` 就开始用资源 → 资源尚未创建，抛异常或超时。
> ② `CompletableFuture.join()` 抛出的是**非受检异常**（包装成 `CompletionException`），与 `get()` 的 `ExecutionException` 不同，捕获时要注意。
> ③ **顺序**：必须 **先 storage、transport，再 bootstrap**——顺序颠倒会启动失败。

#### ② 创建多节点，并且 join 它们到现有集群

> [!note] 原文要点（原样保留）
> **创建多节点，并且 join 它们到现有集群。**
> **另一种方式，通过传递一个地址 `List` 去 bootstrap cluster。**
> **以上对 `join()` 加入集群方法的调用需要在单独线程完成。**

**方式 A：逐个节点创建并 join**

```java
// 补充：多节点各自启动并 join 到现有集群
List<CompletableFuture<Atomix>> futures = new ArrayList<>();

for (int i = 1; i <= 3; i++) {
    Atomix node = Atomix.builder()
            .withMemberId("member-" + i)
            .withAddress("localhost:" + (5677 + i))
            .withStorage(storage)
            .withTransport(transport)
            .withMembers(                                 // 现有集群的成员列表
                    Member.builder("member-1").withAddress("localhost:5678").build(),
                    Member.builder("member-2").withAddress("localhost:5679").build(),
                    Member.builder("member-3").withAddress("localhost:5680").build())
            .build();
    futures.add(node.start());     // 每个节点都要 start()
}
```

**方式 B：传一个地址 List 去 bootstrap（原文明确提到的"另一种方式"）**

```java
// 补充：通过传地址列表的方式 bootstrap 集群
List<String> addresses = List.of(
        "localhost:5678",
        "localhost:5679",
        "localhost:5680");

// 典型做法：对每个地址起一个节点，并把它 join 进集群
```

| 两种方式的差别 | 说明 |
|---|---|
| 方式 A（逐节点 + `withMembers`） | 显式构造 `Member` 对象，信息最完整（含 memberId） |
| 方式 B（地址 `List`） | 只给地址字符串，**更简洁**，适合快速起测试集群 |

> [!warning] 易错点（原文特别强调）
> **以上对 `join()` 加入集群方法的调用需要在单独线程完成。**
> 原因：`join()` 是**阻塞**的；如果在主线程里对 3 个节点依次 `join()`，第一个就会把线程卡住，后面两个**根本没机会启动** → 集群永远凑不齐。
> 正确做法：**先在循环里把所有节点 `start()`（拿到 Future），再统一 `join()`**；或每个节点的 join 放在**独立线程**里执行。

```java
// 补充：正确姿势——先全部 start，再统一 join
for (int i = 1; i <= 3; i++) {
    // 每个节点的 bootstrap 放到单独线程/任务里
    new Thread(() -> buildNode(i).start().join()).start();
}
// 或者：先收集 Future，最后一起 join
CompletableFuture.allOf(futures.toArray(new CompletableFuture[0])).join();
```

---

### 2.2 Bootstrapping a Standalone Cluster

> [!note] 原文要点（原样保留）
> **使用 Maven 下载，并且使用 CLI 启动。**
> **可通过如下方式加入以上集群。**

| 步骤 | 做法 |
|---|---|
| ① 获取发行包 | **使用 Maven 下载**（把 Atomix 的发行 artifact 拉到本地） |
| ② 启动 | **使用 CLI 启动**（命令行启动一个独立节点进程） |
| ③ 加入集群 | **可通过如下方式加入以上集群**（启动参数里指定已有集群成员地址，或用客户端 join） |

**嵌入式 vs 独立式对照**：

| 维度 | Embedded（2.1） | Standalone（2.2） |
|---|---|---|
| 节点形态 | 跑在你的 JVM 应用进程内 | **独立进程**（CLI 启动） |
| 获取方式 | 项目加 Maven 依赖 | **Maven 下载发行包 + CLI 启动** |
| 生命周期 | 跟随应用启停 | 独立启停，应用只是客户端 |
| 适用场景 | 集群即应用，部署简单 | 集群与应用解耦，便于独立扩缩容 |
| 本文对应小节 | 2.1 | 2.2 |

```bash
# 补充：CLI 启动的典型形态
# 用 Maven 把 Atomix 发行包拉下来后，用 java -jar / 启动脚本起节点
java -jar atomix-standalone.jar --member-id member-1 --address localhost:5678 \
     --members member-1@localhost:5678,member-2@localhost:5679,member-3@localhost:5680
```

> [!warning] 易错点
> 独立集群节点之间必须**两两互通**（Netty 端口可达）；只开一个方向的防火墙会导致节点反复重连、无法形成多数派。

---

### 3 Working with a Client

> [!note] 原文要点（原样保留）
> **创建客户端。**
> **连接到现有集群。**

```java
// 补充：创建客户端并连接已有集群
Atomix client = Atomix.builder()
        .withMemberId("client-1")
        .withAddress("localhost:5679")
        .withTransport(transport)                 // 客户端也需要 transport
        .withMembers(                             // 指向现有集群的成员
                Member.builder("member-1").withAddress("localhost:5678").build(),
                Member.builder("member-2").withAddress("localhost:5679").build(),
                Member.builder("member-3").withAddress("localhost:5680").build())
        .withMulticastEnabled()                   // 可选：启用组播发现
        .build();

client.start().join();   // 同样要 join 才算连上
```

| 步骤 | 说明 |
|---|---|
| ① **创建客户端** | 用 `Atomix.builder()` 构造，指定自己的 memberId 与地址 |
| ② **连接到现有集群** | 通过成员列表 / 发现机制指向**已存在的集群** |
| ③ 启动 | `start().join()` |

**客户端 vs 服务端节点的区别**：

| 维度 | 集群节点（2.1/2.2） | 客户端（3） |
|---|---|---|
| 是否持有资源状态副本 | ✅ 是（参与 Raft 复制） | ❌ 否 |
| 是否参与共识投票 | ✅ 是 | ❌ 否 |
| 作用 | 存储与协调 | **发起操作**、读写资源 |
| 数量影响 | 决定容错能力（多数派） | 可随应用实例数自由增减 |

> [!note] 核心考点
> 客户端**不存状态**，它是"遥控器"：通过 Netty 连到集群，把操作发给持有状态的节点执行。
> 因此**客户端数量不影响集群的容错能力**（容错由 Raft 成员数决定），这点常被误解。

---

### 4 Handling Resources

> [!note] 原文要点（原样保留）
> **底层使用 Raft 协议维护状态。**
> **`join()` 方法会阻塞直到资源创建完毕。**
> **在客户端，可使用 `get()` 获取资源。**

```java
// 补充：资源的创建与获取
// ① 在集群侧定义一个资源（底层 Raft 会为其建立复制状态机）
atomix.<DistributedMap<String, String>>atomicMapBuilder("my-map")
        .withProtocol(MultiRaftProtocol.builder()
                .withDataGrid("default")
                .build())
        .build();                    // 返回 CompletableFuture

// ② join() 会阻塞，直到资源创建完毕
DistributedMap<String, String> map = atomix.<DistributedMap<String,String>>getAtomicMap("my-map");

// ③ 在客户端用 get() 获取资源
DistributedMap<String, String> clientMap = client.getAtomicMap("my-map");
clientMap.put("k", "v");
String v = clientMap.get("k").join();
```

| 要点 | 说明 |
|---|---|
| **底层协议** | **Raft 协议维护状态** —— 每个分布式资源背后是一个 Raft 复制状态机 |
| **`join()` 的语义** | **`join()` 方法会阻塞直到资源创建完毕**（不是"加入集群"那个 join，而是等待异步操作完成） |
| **客户端获取资源** | 在客户端使用 **`get()`** 获取资源（如 `getAtomicMap("name")`） |

> [!note] 核心考点：为什么用 Raft
> Raft 提供**强一致（线性一致）的复制状态机**：对资源的所有修改都被**排序、复制、多数派提交**后才生效。
> 于是 "分布式 Map" 就能像本地 Map 一样用，但具备**容错**（少数节点挂了照常工作）与**一致性**（不会读到旧值/分叉值）。
> 代价：**每次写都要走一次多数派往返** → 延迟高于本地操作，吞吐量受 leader 限制。

> [!warning] 易错点：两个 `join()` 不是一个意思
> - `CompletableFuture.join()`：**等待异步结果**（本文 2.1 的"直到服务器被 bootstrapped"、本节"直到资源创建完毕"）。
> - 集群的 **join 到集群**（2.1 ②）：**加入一个已有集群**这个动作。
> 两者原文都用了 `join` 这个词，复习时要按上下文区分：一个是**等待**，一个是**加入**。

> [!question] 自测
> 1. Atomix 是什么形态的库？底层通信用什么？
> 2. active 与 passive replica 的分工？
> 3. 状态更改通过哪类 replica 传播？
> 4. bootstrap 之前必须先设置哪两样东西？
> 5. 如何阻塞等待 bootstrap 完成？
> 6. 多节点 join 时为什么要在单独线程里做？
> 7. 独立集群怎么启动？
> 8. 客户端是否持有资源状态副本？
> 9. 资源底层用什么协议维护状态？
> 10. 客户端如何获取一个已存在的资源？

---

### 补充 A 核心 API 速查表

> [!note] 补充
> 语料未给出完整 API 清单，此处为复习用结构化补全。

| API | 作用 | 备注 |
|---|---|---|
| `Atomix.builder()` | 构造 Atomix 实例（节点或客户端）的入口 | 统一入口 |
| `.withMemberId(id)` | 设置本节点唯一标识 | 集群内不可重复 |
| `.withAddress(host:port)` | 本节点监听地址 | Netty 使用 |
| `.withStorage(Storage)` | 状态持久化层 | **bootstrap 前的必需项** |
| `.withTransport(Transport)` | 通信层（Netty） | **bootstrap 前的必需项** |
| `.withMembers(Member...)` | 指向现有集群成员 | 客户端/加入集群时使用 |
| `.withMulticastEnabled()` | 启用组播发现 | 测试环境方便，生产少用 |
| `.build()` | 构建实例（尚未启动） | |
| `.start()` | 启动，返回 `CompletableFuture<Atomix>` | **异步** |
| `future.join()` | 阻塞等待启动完成 | 本文反复强调 |
| `atomix.getAtomicMap(name)` | 获取分布式 Map | 客户端用 `get()` 系列 |
| `atomix.getAtomicValue(name)` | 分布式值 | |
| `atomix.getLock(name)` | 分布式锁 | |
| `atomix.getLeaderElection(name)` | leader 选举 | |
| `atomix.getWorkQueue(name)` | 工作队列 | |

---

### 补充 B Raft 在 Atomix 中的角色

> [!note] 补充
> 语料只说"底层使用 Raft 协议维护状态"，此处展开其含义。

**B.1 Raft 三要素**

| 要素 | 说明 |
|---|---|
| **Leader 选举** | 集群选出一个 leader，所有写走 leader |
| **日志复制** | 写请求被追加成日志条目，复制到多数派后**提交** |
| **安全性** | 已提交的条目不会丢失；只有含最新日志的节点能当选 leader |

**B.2 Atomix 里的对应**

| Atomix 概念 | Raft 对应物 |
|---|---|
| 分布式资源的每次修改 | 一条 **Raft 日志条目** |
| 资源的当前值 | 日志**重放**得到的状态机状态 |
| active replica | 参与共识的成员（leader / follower） |
| passive replica | 同步状态但不参与投票的成员 |
| 备份组 | 一个 Raft 组（Raft group / partition） |

**B.3 由此推出的工程结论**

| 结论 | 说明 |
|---|---|
| 成员数取奇数 | 3 节点容忍 1 故障，5 节点容忍 2 故障；**偶数不提升容错** |
| 写延迟 | 至少一次**多数派往返**（leader → follower 确认） |
| 读一致性 | 默认走 leader 才能线性一致；放宽则需显式配置 |
| 网络分区 | 少数派**不可用**（保证一致性，牺牲可用性）→ 属 **CP** 系统 |

> [!warning] 易错点
> Atomix 提供的是 **CP**（强一致）保证，遇到网络分区时**少数派会拒绝服务**。若业务需要"分区时仍可写"（AP），Atomix 不是合适选择。

---

### 补充 C 与同类系统对比

> [!note] 补充
> 语料未涉及对比，此处为选型复习补全。

| 系统 | 形态 | 协议 | 与 Atomix 的关键差异 |
|---|---|---|---|
| **Atomix** | **嵌入式库**（也可独立部署） | Raft（多 Raft 组） | 无需外部集群，API 面向"分布式资源" |
| ZooKeeper | 独立服务 | Zab | 需独立部署运维；模型是 znode + watch，原语需自己实现 |
| etcd | 独立服务 | Raft | 需独立部署；HTTP/gRPC API，K8s 生态标配 |
| Consul | 独立服务 | Raft | 附带服务发现与健康检查 |
| Hazelcast | 嵌入式/独立 | 自研（AP 倾向） | 更偏缓存，一致性弱于 Atomix |
| Redis（Redlock） | 独立服务 | 非共识算法 | 锁的正确性有争议，不建议用于强一致场景 |

**选型结论**：

1. 想**不引入外部中间件**又需要强一致协调（锁、选举、一致 Map）→ **Atomix**。
2. 已有 K8s / 需要跨语言访问 → **etcd**。
3. 需要成熟的 watch 机制与服务发现 → **ZooKeeper / Consul**。
4. 只要缓存、能容忍最终一致 → **Hazelcast / Redis**。

> [!info] 记忆锚点
> 建议自己画一张图：`应用进程（内嵌 Atomix 节点） ×3 ←Netty→ Raft 组（leader + followers）`，资源 `DistributedMap` 挂在 Raft 状态机上。
> 核心结论：**Atomix 把 Raft 的复杂性藏在"分布式资源"这个抽象背后；你调用 `map.put()`，它替你完成了一次多数派共识。**

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. Atomix 的形态是什么？底层通信用什么框架？
> 2. "分布式资源"举三个例子。
> 3. 什么是 backup？每个 backup 维护什么？
> 4. active 与 passive replica 的分工？状态更改通过哪类传播？
> 5. bootstrap 之前必须先设置哪两个组件？
> 6. 如何阻塞等待 bootstrap 完成？原理是什么？
> 7. 多节点 join 为什么必须在单独线程完成？
> 8. 传地址 List 的 bootstrap 方式相对逐个 Member 有什么优劣？
> 9. 独立集群如何获取与启动？
> 10. 客户端是否参与 Raft 投票？是否持有状态副本？
> 11. 客户端数量会影响集群容错能力吗？
> 12. 资源底层用什么协议维护状态？含义是什么？
> 13. `join()` 在本文中出现过哪两种语义？
> 14. 客户端获取资源用什么方法？
> 15. Raft 组成员数为什么取奇数？3 节点容忍几次故障？
> 16. Atomix 是 CP 还是 AP？网络分区时少数派会怎样？
> 17. Atomix 相对 ZooKeeper / etcd 的最大优势与最大劣势？

## 相关笔记

- **Atomix**
- **Raft**
- **分布式一致性**
- **复制状态机**
- [[Netty]]
- **分布式锁**
- **Leader选举**
- **CAP定理**
- [[ZooKeeper]]
- [[etcd]]
- **CompletableFuture**
- **共识算法**

