---
title: "Flume"
source: "第4章 Channel.txt; 第5章Sink.txt; 第6章 拦截器、Channel选择器、Sink组和Sink处理器.txt; 第7章 发送数据到Flume.txt"
author: ""
tags:
  - 大数据与云原生/数据采集
  - Flume/Channel
  - Flume/Sink
  - Flume/拦截器
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 33046
---

# Flume

> [!abstract] 本合集主线
> Flume 的核心是一个 **Agent = Source → Channel → Sink** 的三段式管道，而**保证数据不丢失的关键是 Channel**。
> 本合集覆盖 **第 4–7 章**：**Channel（缓冲区与事务）→ Sink（写出端与事务消费）→ 拦截器 / Channel 选择器 / Sink 组与 Sink 处理器（路由与容错）→ 发送数据到 Flume（客户端与 SDK）**。
> 一句话记住 Flume 的可靠性模型：**Source 把事件 `put` 进 Channel、Sink 从 Channel `take` 出来，两次操作都在事务里完成；事务提交前事件不会消失，提交后事件才会被移除 —— 这就是"至少一次"语义的来源。**

> [!tip] 复习路线建议
> 1. 先把 **Channel 的事务工作流**（4.1）背熟：`getTransaction → begin → take/put → commit/rollback`；
> 2. 再对比 **Memory Channel vs File Channel** 的全部参数与默认值（4.2）；
> 3. Sink 章要抓住**各 Sink 的独有参数**（HDFS 的 roll 三件套、 rolling file、Avro/Thrift 的负载均衡与故障转移）；
> 4. 第 6 章是**路由与容错**的核心：拦截器链 + Channel 选择器（replicating / multiplexing）+ Sink 组处理器（default / failover / load_balance）；
> 5. 第 7 章是**生产端接入**：`flume-ng client`、Avro/Thrift RPC、Embedded Agent、负载均衡 RPC client、以及各类 SDK 与日志框架 Appender。

## 目录概览

| 章 | 标题 | 核心考点 |
|---|---|---|
| 4 | Channel | 事务工作流、Memory Channel、File Channel（WAL + 队列 + 检查点） |
| 5 | Sink | Sink 生命周期与 `Status.READY/BACKOFF`、RPC Sink、Avro/Thrift Sink、ElasticSearch Sink、Null/Rolling File Sink、自定义 Sink |
| 6 | 拦截器、Channel 选择器、Sink 组和 Sink 处理器 | Timestamp/Host/Static/UUID/Regex 拦截器；replicating/multiplexing；failover/load_balance |
| 7 | 发送数据到 Flume | Event/EventBuilder、RPC Client 接口与公共参数、默认 / 负载均衡 / 故障转移 RPC 客户端、嵌入式 Agent |

---

## 第 4 章 Channel

> [!abstract] 本章主线
> Channel 是 **Source 与 Sink 之间的缓冲区** → 因为缓冲，两端可以**运作在不同速率**上 → 为了保证缓冲可靠，Channel 引入**事务语义** → Flume 自带两种实现：**Memory Channel（快、会丢）** 与 **File Channel（持久化、不丢）**。

### 4.1 Channel 概述

> [!note] 核心考点（Channel 的定位）
> 1. **Channel 位于 Source 和 Sink 之间的缓冲区**，因此 **Channel 允许 Source 和 Sink 运作在不同的速率上**。**Channel 是保证数据不丢失的关键。**
> 2. **Source 写入一个或多个 Channel，再由一个或多个 Sink 读取。**
>    - **Sink 只能从一个 Channel 读取数据**；
>    - 而**多个 Sink 可以从相同的 Channel 读取**数据以获得更好的性能。
> 3. **Channel 有事务语义。**

**缓冲的价值：**

- 由于 Channel 缓冲，**Flume Agent 能处理 Source "高峰小时"的负载**，**即使 Sink 无法立即读取 Channel**；
- **Channel 允许 Source 或 Sink 有各自的线程模型**；
- **大多数实时应用临时出现负载高峰是很常见的，Flume 就可以通过 Channel 应对。**

> [!note] Channel 容量的规划依据（必背）
> **每个 Agent 可以处理多少额外的数据取决于 Channel 的容量。**
> **分配 Channel 的容量应根据：① 预期的所有写入 Channel 的 Source 的最大峰值负载；② 所有 Sink 的读取速度的总和。**
> **这个逻辑还需要考虑失败**：对于失败，**Source 可以尝试再次写入 Channel**，**Sink 尝试再次读取**。

**事务语义（本节核心）：**

> [!note] 核心考点
> **Channel 本质上是事务性的：每次从 Channel 写入或读取数据，都在事务的上下文中发生。**
> - **只有当写事务被提交，事务中的事件才能被任意 Sink 读取**；
> - 同样，**如果一个 Sink 成功读取一个事件，该事件对其他 Sink 是不可用的，除非该 Sink 回滚事务。**

### 4.1 事务工作流

> [!note] 核心考点
> **事务本质上是原子性写入 Channel 的批量事件。事件要么全部存在于 Channel，要么全部不存在。**

| 要点 | 说明 |
|---|---|
| 失败回滚 | **当 Sink 写入失败时，事件会回滚到 Channel**，这样就可以**从这个 Sink 或另外一个 Sink 读取并重写** |
| 提交才移除 | **只有事务提交后事件才会被移除** |
| 批量建议 | **出于性能原因，推荐事务有大量事件，而不是一两个** |
| 持久 Channel | 对于**持久 Channel**（File Channel），**即使 Agent 或机器重启，也不会丢失数据**，所以它们必须**在事务提交期间刷新和同步所有缓冲事件的数据到磁盘**，**每批量发生一次** |

**谁来处理事务（重要区别）：**

> [!warning] 易错点
> **Source 不直接处理事务，而是由 Channel 处理器（ChannelProcessor）处理。但是 Sink 直接处理事务。**

**Sink 侧事务的完整流程（必背）：**

1. **Sink 用 Channel 发起事务：调用 Channel 的 `getTransaction` 方法**，该方法返回一个 **`Transaction` 实例**；
2. 然后 **Sink 开始调用事务对象**（`begin`）；
3. 事务一旦开始，**Sink 在 Channel 上调用 `take` 方法**（注意：**Channel 处理器调用的是 `put` 方法**），直到 Sink 准备提交事务；
4. 一旦完成批量任务，**Sink 就对事务调用 `commit` 方法**；
5. **一旦 sink-side 的事务（只进行读取的事务）提交，该事务中的事件被 Channel 标记为删除，也不能被其他 Sink 再次使用**；
6. **一旦 source-side 的事务提交，代表 Channel 中的事件就是安全的**（对 Sink 可见）。

```text
Source ──put──►  ChannelProcessor ──(source-side tx)──► Channel  ──take──► Sink
                                                          ▲
                                              getTransaction / begin / commit / rollback
```

> [!note] 去重设计（关键结论）
> **Sink 读取完事件后，该事件对于其他 Sink 不可用。这个设计专门用来处理当多个 Sink 操作相同的 Channel 实例时，避免重复。**
> **Channel 的每一个事件实际上只可以被读取和提交一次，之后事件从 Channel 中移除。**

> [!warning] 易错点：读写互斥
> **单个事务不能同时写入和读取事件** —— 这保证了 **Source 只能往 Channel 中放入事件，Sink 只能从 Channel 中取走事件**。

### 4.2 Flume 自带的 Channel

> [!note] 核心考点
> 两种：**Memory Channel** 和 **File Channel**。
> **两种 Channel 都是完全线程安全的，并且可以操作多个 Source 和 Sink。**

##### 4.2.1 Memory Channel

- **在内存中存储写入的事件**。本质上，它是**一个内存队列**：**Source 从它的尾部写入，Sink 从它的头部读取**。
- 由于在内存中保存所有数据，因此**支持很高的吞吐量**。
- **Memory Channel 是线程安全的**，可以**处理几个 Source 的写入操作和几个 Sink 的读取操作**。
- **Memory Channel 存在数据丢失的情况**（Agent 崩溃 / 重启时内存中的事件全丢）。

**Memory Channel 的队列机制：**

| 阶段 | 行为 |
|---|---|
| **source-side 事务提交前** | Memory Channel **为每个进行中的事务维护单独的队列** |
| **source-side 事务提交后** | **该事务队列中的事件被自动移入 Channel 的主队列中**；如果提交成功，**事务中的事件对 Sink 可用** |
| **source-side 事务失败** | **Source 将回滚，且事件被忽略** |
| **sink-side 读取** | **每当 Sink 完成一个读操作，事件就被移入到事务的队列中** —— 这保证 Sink 正确读取了事件 |
| **sink-side 事务提交** | **事务队列被丢弃，事件被废弃** |

> [!warning] 易错点：顺序保证的边界
> **如果事务失败，事件将以相反的顺序被重新插入到 Channel 的头部**，所以事件将**以相同的顺序再次被读取** —— 这就**保证事件以它们被写入的顺序进行读取**。
> **然而，当某些事务回滚，后写入的事件有可能更早写出到目的地。**（即：Flume **不保证端到端的全局有序**，只保证单条路径内的相对顺序。）

**参数（必背）：**

| 参数 | 说明 | 默认值 |
|---|---|---|
| **`type`** | 别名是 **`memory`**，全名是 **`org.apache.flume.channel.MemoryChannel`** | — |
| **`capacity`** | **Channel 能保存的提交事件的最大数量** | **100** |
| **`transactionCapacity`** | **可以在单个事务中被放入或取走的事件的最大数量** | **100** |
| **`byteCapacity`** | **Channel 允许使用的堆空间** | **默认为进程堆空间的 80%** |
| **`byteCapacityBufferPercentage`** | 百分比（缓冲比例） | — |
| **`keep-alive`** | **每次放入或取走等待完成的时间间隔（秒）** | **3 秒** |

> [!note] `keep-alive` 的确切语义
> **当事件被插入到 Channel 时，Channel 可能是满的，`keep-alive` 表示指定多长时间之后才会抛出异常。**
> 同样，**Channel 取走事件的线程也是可用的**（即取空时也会等待这么久）。

##### 4.2.2 File Channel

> [!note] 核心考点
> **持久化 Channel。不会存在丢失数据的情况，另外，Channel 的容量也可以非常大。**

**适用场景：**

> **当预计的 Sink 从 Channel 取走事件的速率无法跟上一个有限的高峰期时，File Channel 就很有用。**

**工作原理：**

1. **File Channel 通过将每个放入 Channel 的事件写出到磁盘上**；
2. **一旦提交一个事务，事务中的事件对于读取操作就是可用的**；
3. **当事件从 Channel 取走时，它们就从磁盘被读取并传递到 Sink**，一旦读取的事务被提交（即事件被移除）。

**多磁盘与检查点：**

- File Channel **通过把多个磁盘挂载到不同的挂载点，允许用户配置多个磁盘的使用**。**当配置多个磁盘时，Channel 性能更好**。
- **建议为 Channel 检查点使用一个单独的磁盘**：**检查点反映了 Channel 写出瞬间的确切状态**；**File Channel 无需读取所有文件就能使用检查点快速重启**。

**参数（必背）：**

| 参数 | 说明 | 默认值 |
|---|---|---|
| **`type`** | 别名 **`file`** | — |
| **`capacity`** | **Channel 可以保存的提交事件的最大数量** | **1,000,000**（100 万） |
| **`transactionCapacity`** | **可以在单个事务中被放入或取走的事件的最大数量** | **1000** |
| **`checkpointDir`** | **检查点的目录** | — |
| **`dataDirs`** | **写入事件到的目录列表（以逗号分隔）**。**配置多个目录、每个挂载不同磁盘，通过并行写入磁盘提高性能** | — |
| **`useDualCheckpoints`** | 告诉 Channel **一旦它被完全写出，是否支持副检查点**。**如果为 `true`，下一个参数必须设置** | — |
| **`backupCheckpointDir`** | **副检查点的目录**。如果主检查点损坏或不完整，**Channel 可从备份中恢复，从而避免数据文件的完整回放**；**该目录必须不同于 `checkpointDir`** | — |
| **`checkpointInterval`** | **连续检查点之间的时间间隔** | — |
| **`maxFileSize`** | **每个数据文件的最大大小** | **1.6G**（**也是最大值**；**如果设置的值比默认的大，会被重置为默认值**） |
| **`minumRequiredSpace`** | **Channel 继续操作时每个卷所需的最少空间**。**如果任何一个挂载点数据目录的卷只有这么多空间剩余，Channel 将停止操作**，以防止损坏或数据丢失 | — |

> [!warning] 易错点：为什么需要双检查点
> **由于检查点磁盘的损坏，会导致 Channel 需要从所有的数据文件读取并重新回放。**
> 为避免该问题，**使用 `useDualCheckpoints` 和 `backupCheckpointDir` 的配置**，**将它挂载到一个不同的磁盘上**；**当检查点完成后，Flume 会尽快备份它到 `backupCheckpointDir`**。

> [!warning] 易错点：磁盘选型（必背）
> **File Channel 建议使用 RAID 磁盘，而不是 NFS 磁盘。**
> 原因：**NFS 不能提供像本地 RAID 磁盘一样的保证** —— **文件同步（`fsync`）系统调用不能保证数据持久化到物理磁盘上**，所以**如果机器或 Agent 宕机，File Channel 可能丢失数据**。

##### 4.2.3 File Channel 的设计和实现

> [!note] 核心考点
> **File Channel 不但持久化每个事件到磁盘，也持久化每个执行到磁盘的操作。**

**两个独立的数据结构（必背）：**

1. **Flume 事件队列（Flume Event Queue）**；
2. **Write-Ahead Log（WAL，预写日志）**。

**WAL 的记录机制：**

- **每次写入、读取、提交和回滚都表示为一个事务事件记录**，**记录的类型表示了操作 —— 写入、读取、提交和回滚**。
- **每个 File Channel 的操作在 WAL 中记录为一条记录**：
  - **每次一个事件写入 Channel，写入记录就会写入 WAL 中，即使该事务并未提交**；
  - 类似地，**对于读操作，会写出一条读取记录**。
- **每条记录有一个唯一的单调递增的 ID（写入 ID）**，记录了该条记录**是什么时候写入到 WAL 中的**。
- **每条记录也包含了事务的唯一 ID**（记录是事务的一部分）。因为**每条写入（或读取）记录包含事务 ID**，那么**可以通过映射事务对应的提交或回滚记录，得知哪些事务被提交、哪些被回滚**。

**状态重建：**

> [!note] 关键结论
> **通过读取 WAL 并以实际发生的顺序执行每条操作，可以在任何时候重新构建 Channel 的文件状态。**

**写入与提交的具体流程：**

1. **每次写入发生时，写记录写入到磁盘**；
2. **使用文件中记录的文件 ID 和偏移，Channel 为该记录构建一个唯一的 Flume 事件指针**；
3. **每次事件写入到 Channel，指针向事务指出了在本地内存队列存储的记录**；
4. **当事务被提交，本地队列的指针被复制到 File Channel 的主队列（Flume 事件队列）的尾部** —— **它代表任何时候 Channel 的实时状态**。

```text
事件写入 ──► WAL 追加「写入记录」(含 事务ID + 写入ID)
                │
                ▼ 构建 Flume 事件指针 (fileID + offset)
        事务的本地内存队列
                │  事务 commit
                ▼
        Flume 事件队列（主队列）尾部  ──► 对 Sink 可见
```

> [!tip] 设计要点总结
> File Channel 的可靠性来自"**先记日志、再改队列**"这一经典 WAL 模式：**操作日志（WAL）是真相来源**，主队列只是它的物化视图；崩溃后**重放 WAL 即可恢复**。
> 而 `checkpointDir` 存的是队列状态的**快照**，用于**避免每次重启都全量重放 WAL** —— 这就是为什么"检查点损坏 = 必须全量回放数据文件"、以及"要把检查点单独放一块盘"的原因。

## 第 5 章 Sink

> [!abstract] 本章主线
> Sink 是什么与它的**生命周期（5.1）** → 如何**优化性能（5.2）** → **RPC Sink（5.3）** → **Avro Sink（5.4）/ Thrift Sink（5.5）** → **ElasticSearch Sink（5.6）+ 自定义数据格式（5.7）** → **其他 Sink（5.8）** → **编写自定义 Sink（5.9）**。

### 5.0 Sink 概述

> [!note] 核心考点
> 1. **从 Flume Agent 移除并写入到另一个 Agent、或数据存储、或一些其他系统的组件被称为 Sink。**
> 2. **Sink 完全是事务性的**：**在从 Channel 批量移除数据之前，每个 Sink 用 Channel 启动一个事务**；**批量事件一旦成功写出，Sink 就利用 Channel 提交事务**；**事务一旦被提交，该 Channel 从自己的内部缓冲区删除事件**。

### 5.1 Sink 的生命周期

> [!note] 核心考点
> **每个 Agent 可以没有 Sink 或有多个 Sink；每个 Sink 只能从一个 Channel 读取数据。**
> **如果 Sink 没有配置 Channel，那么 Sink 就会从 Agent 被移除。**

**配置系统保证的三件事：**

| # | 保证 |
|---|---|
| ① | **每个 Sink 至少有一个正确配置的 Channel 连接它** |
| ② | **每个 Sink 有一个定义的 `type` 参数** |
| ③ | **Sink 是在 Agent 中 Sink 活跃列表中的** |

> **配置错误的 Sink 会从 Agent 中移除。**

**Sink 组（Sink Group）：**

- **每个 Sink 应该包含在一个或多个 Sink 组中**；
- **如果一个 Sink 没有定义 Sink 组，那么该 Sink 可以被认为是在一个组内，且该 Sink 是组内的唯一成员**；
- **为 Sink 定义 Sink 组不是强制的**。

**SinkRunner 与 `process()` 的返回状态（必背）：**

- **每个 Sink 运行器（SinkRunner）运行一个 Sink 组**。
- **Sink 运行器是一个针对 Sink 组循环调用 `process` 方法的线程**，依此**转发调用到组里其中一个 Sink 的 `process` 方法**。

| 返回值 | 触发条件 | 运行器行为 |
|---|---|---|
| **`Status.READY`** | **如果 Sink 可以立即处理更多事件**（**通常是当前调用至少处理了一个事件的时候**） | **再次立即调用 `process`** |
| **`Status.BACKOFF`** | **如果 Sink 不能处理任何事件** | **表明运行线程在再次尝试之前应该回退一段时间** |

**必须的配置参数：**

> **`type`、`channel`**

> [!warning] 易错点：Sink 不得缓冲事件
> **Sink 不应该缓冲任何已被读取和提交的事件而等待一段时间提交** —— 因为**提交事务表明 Channel 已经可以删除事务上下文中读取的事件**。
> **当 Agent 重启时，Sink 中缓冲的这些事件可能会造成数据丢失。**

### 5.2 优化 Sink 的性能

> [!note] 核心结论
> **通常一个线程运行一个 Sink**，因为**大多数 Sink 倾向于 I/O 密集** —— 可能当 Sink 等待 I/O 完成时，**Channel 中还有要完成的事件**。
> **当个别 Sink 比写入到指定 Channel 的速率要慢很多时，那就值得添加多个 Sink，用来写入到相同的目的地、并从相同 Channel 读取事件。**

> [!tip] 实践含义
> 这是 Flume 横向扩容的标准手段：**同一 Channel 上挂多个同类型 Sink，并发 `take`**。因为 Channel 是线程安全的，且"一个事件只被读取并提交一次"（4.1），所以**多 Sink 并发消费同一个 Channel 既提速又不会重复消费**。

### 5.3 RPC Sink

> [!note] 核心考点
> **从一个 Agent 发送数据到另一个 Agent，需要使用 RPC Sink。**
> **RPC Sink 和对应的 RPC Source 使用相同的 RPC 协议** → **可以实现几个 Flume Agent 发送数据到一个或多个使用对应 RPC Sink 的 Flume Agent**（即**多对一、一对多的 Agent 拓扑**）。

| 类型 | 可发送到的目标 |
|---|---|
| **Avro Sink** | **只能**发送数据给 **Flume Avro Source**（或**建立在 Avro 的 Netty RPC 格式上的 Java 服务器**） |
| **Thrift Sink** | 可以发送数据到 **Flume Thrift Source** 和**任何语言编写的服务器进程** |

### 5.4 Avro Sink

> [!note] 核心考点
> **Avro Sink 使用 Avro 的 Netty-based RPC 协议发送数据到 Avro Source。**

**配置参数（与 Avro Source 类似）：**

| 参数 | 说明 |
|---|---|
| **`type`** | **`avro`** |
| **`hostname`** | **连接到 Source 的机器** |
| **`port`** | **连接到 Source 的端口** |
| **`batch-size`** | **批量大小** |
| **`compression-type`** | **传入数据的压缩格式** |
| **`ssl`** | 是否启用 SSL |

### 5.5 Thrift Sink

> [!warning] 易错点
> **与 Avro Sink 不同，Thrift Sink 缺少压缩和 SSL 功能。**
> **推荐在 Flume Agent 之间使用 Avro RPC 进行通信。**

### 5.6 ElasticSearch Sink

> [!note] 核心考点
> **Flume 可以使用 ElasticSearch Sink 实时加载数据到 ES 来创建索引。**

> [!warning] 部署前置条件（必背）
> **ElasticSearch Sink 需要用户安装正确版本的 ElasticSearch 客户端 JAR，且在环境变量中安装依赖** —— 因为 **ElasticSearch 需要客户端 API 版本来匹配服务器版本**。

**配置参数：**

| 参数 | 说明 | 默认值 |
|---|---|---|
| **`type`** | **`elasticsearch`** | — |
| **`hostNames`** | **ES 主机：以逗号分隔的主机名和端口列表** | — |
| **`batchSize`** | **每个事务中事件的大小** | — |
| **`ttl`** | **在索引文件上设置的日期，文件删除的时间周期**，**以天为单位** | — |
| **`indexName`** | **索引名字的前缀** | **`flume`** |
| **`indexType`** | **ES 上的索引类型** | **`log`** |
| **`clusterName`** | **ES 集群名字** | — |
| **`serializer`** | **自定义数据格式的完整类名** | — |
| **`serializer.*`** | **传递给序列化器的参数** | — |

> [!note] 序列化器的职责
> **序列化器负责决定每个事件该去往哪个索引。**
> **当使用默认的序列化器，Sink 就每天创建一个新的索引，使用 `indexName` 为前缀、日期为后缀。**

> [!warning] 部署要求
> **用户必须在 Agent 环境变量中部署库和 ES 客户端库以及它们的所有依赖，以使得 Sink 能写数据。**

### 5.7 自定义数据格式（写入 ES）

> [!note] 核心考点：两种扩展方式
> 1. **实现 `ElasticSearchIndexRequestBuilderFactory` 接口**（推荐）的插件类，**为 ES 创建一个 `IndexRequest`**，从而自定义写出到 ES 的数据格式；
> 2. **实现 `ElasticSearchEventSerializer` 类**（**将被弃用**）。

```java
public interface ElasticSearchIndexRequestBuilderFactory
        extends Configurable, ConfigurableComponent {
    IndexRequestBuilder createIndexRequest(Client client, String indexPrefix,
                                           String indexType, Event event) throws IOException;
}
```

- 也可以**继承 `AbstractElasticSearchIndexRequestBuilderFactory` 这个抽象类**，它提供了一个简单的实现。

> [!info] 原书示例（`HeaderAndBodyIndexRequestBuilderFactory`）
> 语义：**如果配置了写报头（headers），那么报头插入它们各自的键和体**（这个序列化器**假设报头没有 `body` 键**）；**如果没有配置写 header，只是简单写入体**。

```java
public class HeaderAndBodyIndexRequestBuilderFactory
        extends AbstractElasticSearchIndexRequestBuilderFactory {
    private String CONFIG_WRITE_HEADERS = "writeHeaders";
    private boolean DEFAULT_WRITE_HEADERS = false;
    private boolean writeHeaders = false;
    private static final String BODY_HEADER = "body";

    public AbstractElasticSearchIndexRequestBuilderFactory() {
        this(FastDateFormat.getDateInstance(FastDateFormat.FULL));
    }

    public AbstractElasticSearchIndexRequestBuilderFactory(
            org.apache.commons.lang.time.FastDateFormat fastDateFormat) {
        super(dataFormat);
    }

    @Override
    public void configure(Context context) {
        writeHeaders = context.getBoolean(CONFIG_WRITE_HEADERS, DEFAULT_WRITE_HEADERS);
    }

    // 用于创建 ES 的 IndexRequestBuilder 实例
    @Override
    protected void prepareIndexRequest(IndexRequestBuilder irb, String indexName,
                                       String indexType, Event event) {
        irb.setIndex(indexName).setType(indexType);
        if (writeHeaders) {
            ...
        } else {
            irb.setSource(event.getBody());
        }
    }
}
```

> [!warning] 原文标注（示例代码笔误）
> 示例中构造函数写作 `public AbstractElasticSearchIndexRequestBuilderFactory()`（**用了父类名做构造器名**），而类名是 `HeaderAndBodyIndexRequestBuilderFactory`；且 `super(dataFormat)` 与形参 `fastDateFormat` 名称不一致。
> **这是原书示例代码的笔误，实际编译应为 `HeaderAndBodyIndexRequestBuilderFactory(...)` 且 `super(fastDateFormat)`。** 此处按原文照录并显式标注。

### 5.8 其他 Sink：Null Sink、Rolling File Sink 和 Logger Sink

##### 5.8.1 Null Sink

> [!note] 用途
> **Null Sink 用于从 Channel 读取事件并删除它们 —— 这类 Sink 的目的是检测其余 Agent 的功能和性能**（压测 / 调试用）。

- **Null Sink 批量从 Channel 移除事件，每次批处理的大小被 `batchSize` 参数控制**；
- **该 Sink 也能在每次删除一定数量文件后更新日志文件**：**`logEveryEvents` 参数控制了 Sink 记录到日志文件后的事件数量**。

| 参数 | 说明 |
|---|---|
| **`type`** | **`null`** |
| **`batchSize`** | **在事务提交之前 Sink 从 Channel 移除的事件数量** |
| **`logEventNEvents`** | **Sink 记录到日志文件之后的事件数量** |

##### 5.8.2 Rolling File Sink

> [!note] 用途
> **Rolling File Sink 写事件到本地文件系统的文件上。**

| 参数 | 说明 | 默认值 |
|---|---|---|
| **`type`** | **`file_roll`** | — |
| **`sink.batchSize`** | **在事务提交之前 Sink 从 Channel 移除的事件数量** | **100** |
| **`sink.directory`** | **Sink 应该写入事件的目录** | — |
| **`sink.rollInterval`** | **文件应该关闭的时间间隔，以秒为单位** | **30** |
| **`sink.serializer`** | **用来写事件的序列化器**；该值可以是**内置序列化器的别名**，或者**自定义的全名** | — |
| **`sink.serializer.*`** | **序列化器的参数** | — |

> [!note] 关键语义
> **`sink.rollInterval`：该 Sink 基于一个时间间隔关闭文件**（默认 **30 秒**关闭并滚动一次）。

##### 5.8.3 Logger Sink

> [!warning] 原文缺失标注
> 语料在 5.8 节标题中列出了 **Logger Sink**，但**正文只展开了 Null Sink 与 Rolling File Sink，未给出 Logger Sink 的参数说明**。此处如实标注"语料缺失"，不代为补写。

### 5.9 编写自定义 Sink

> [!note] 背景
> **用户可能需要编写自定义的 Sink，用于写入专有的数据存储或自定义格式。**

**实现要求：**

- **自定义 Sink 必须实现 `Sink` 接口**（通常继承 **`AbstractSink`**）；
- **如果 Sink 需要接受来自配置系统的配置，那么可以选择实现 `Configurable` 接口**。

**Sink 与 Flume 的交互过程（五步，必背）：**

| # | 阶段 | 行为 |
|---|---|---|
| ① | **Agent 启动时的校验与实例化** | 框架检查确保**每个 Sink 有一个指定的 `type`**，且**有一个 `channel` 参数的值代表了 Agent 中已经存在的配置合适的 Channel**。然后 **Sink 被实例化，且配置传递给它的 `configure` 方法**。**如果 `configure` 方法失败且抛出异常，那么 Sink 从 Agent 移除并删除它的实例**。一旦 Sink 成功配置，**它就连接到应该从其中读取事件的 Channel** |
| ② | **启动** | 从那时起，**Sink 由一个 Sink 运行器管理**。Sink 运行器**只是负责一个运行该 Sink 的线程**。**框架通过调用 `start` 方法启动 Sink**；**如果 `start` 方法失败，该框架就反复重试启动 Sink** |
| ③ | **循环处理** | 一旦 Sink 启动，**Sink 运行器就循环调用 `process` 方法**。该方法**负责从 Channel 读取数据并写到下一阶段或最终目的地** |
| ④ | **异常处理** | **当从 Channel 读取数据或写入到目的地时，如果遇到一些异常，Sink 必须返回 `Status.BACKOFF` 状态或抛出异常以报告失败** |
| ⑤ | **线程安全** | **`process` 方法必须是线程安全的** |

**`process` 方法的事务契约（必背）：**

> **每个 `process` 调用必须处理整个事务：启动事务 → 从 Channel 读取事件 → 提交或回滚事务 → 并最终关闭事务。**

- **如果 Channel 不包含任何 Sink 可以移除的事件，`process` 方法返回 `Status.BACKOFF`** → 这使得 **Sink 运行器只在一个时间间隔后重试**；**增加每个连续时间 Sink 返回 `Status.BACKOFF` 时的（退避）间隔**，**这种机制减缓了 Sink 在没有足够数据时的空转**。
- **如果 Sink 成功，必须返回 `Status.READY`，且运行器会再次调用 `process`。**

```java
public class S3Sink extends AbstractSink implements Configurable {
    @Override
    public void configure(Context context) {
        ...
    }

    @Override
    public void start() {
        ...
        super.start();
    }

    @Override
    public synchronized void stop() {
        super.stop();
    }

    @Override
    public Status process() throws EventDeliveryException {
        Transaction tx = getChannel().getTransaction();
        try {
            tx.begin();
            ...                 // 从 Channel take 事件并写出
            tx.commit();
        } catch (Exception e) {
            tx.rollback();
        }
    }
}
```

> [!warning] 易错点：三个必须遵守的约定
> 1. **一个 `process()` 调用 = 一个完整事务**（begin → take → commit/rollback → close），**不要把事务跨 `process` 调用持有**；
> 2. **`process()` 必须线程安全**（原书明确要求），实践中用 `synchronized` 或确保无共享可变状态；
> 3. **失败时必须 `rollback` 并返回 `Status.BACKOFF`**（或抛异常），否则事件会被误认为已成功写出而丢失。
> 另注：示例代码的 `process()` 在 `rollback` 分支后**未显式 `tx.close()` 也未 return Status**，是原书为突出重点做的简化 —— 生产实现应补上 `finally { tx.close(); }` 与返回值。

## 第 6 章 拦截器、Channel 选择器、Sink 组和 Sink 处理器

> [!abstract] 本章主线
> 事件从 Source 到 Channel 之前要过**拦截器链**（6.1–6.7）→ 然后由 **Channel 选择器**决定写哪些 Channel（6.8–6.11）→ 事件出 Channel 时由 **Sink 组 + Sink 处理器**决定用哪个 Sink（6.12–6.14）。
> 一句话：**拦截器改事件内容、选择器定写入路由、处理器定消费路由**。三者合起来实现 Flume 的**分流、过滤、负载均衡与故障转移**。

### 6.1 拦截器

> [!note] 核心考点（定位与位置）
> 1. **拦截器（Interceptor）是简单插件式组件，设置在 Source 和 Source 写入数据的 Channel 之间。**
>    **Source 接收到的事件在写入到对应的 Channel 之前，拦截器可以转换或删除这些事件。**
> 2. **每一个拦截器实例只处理同一个 Source 接收到的事件。**

**拦截器链的工作方式：**

- **可以添加任意数量的拦截器**去转换从单个 Source 中来的事件；
- **Source 将同一个事务的所有事件传递给 Channel 处理器，进而传给拦截器链条**，然后事件被传递给链条中的**第一个拦截器**；
- **通过拦截器转换事件产生的一系列事件，传递到链条的下一个拦截器，以此类推**。

```text
Source (一个事务的事件)
   └─► ChannelProcessor ─► Interceptor#1 ─► Interceptor#2 ─► … ─► Channel(s)
```

> [!warning] 易错点：拦截器是同步阻塞的，别做重活
> **因为拦截器必须在事件写入 Channel 之前完成转换操作，只有当拦截器已成功转换事件后，RPC Source（和任何其他可能产生超时的 Source）才会响应发送事件的客户端或 Sink。**
> **因此，在拦截器中进行大量重量级的处理并不是一个好主意**；**如果需要处理重量级的处理，需要调整超时时间属性**。

**配置规则：**

| 规则 | 说明 |
|---|---|
| **唯一通用参数** | **所有拦截器通用的唯一配置参数是 `type` 参数** —— 该参数必须是**拦截器的别名**或 **Builder 类的完全限定名**（该 Builder 类用于创建拦截器） |
| **命名与列举** | **每个拦截器的实例必须有一个唯一的名字，配置时需要列出拦截器链上的所有拦截器的名字** |

```properties
agent.sources.avroSrc.interceptors = hostInterceptor timestampInterceptor
agent.sources.avroSrc.interceptors.hostInterceptor.type = host
agent.sources.avroSrc.interceptors.hostInterceptor.preserveExisting = true
agent.sources.avroSrc.interceptors.timestampInterceptor.type = timestamp
agent.sources.avroSrc.interceptors.timestampInterceptor.preserveExisting = false
```

> [!note] 关键结论
> 拦截器链的**顺序 = 配置中名字列出的顺序**（`hostInterceptor timestampInterceptor` 即 host 先执行）。

### 6.2 时间戳拦截器（Timestamp Interceptor）

> [!note] 核心考点
> **最常用的拦截器。该拦截器将时间戳插入到事件的报头**，**附带的键 `timestamp` 是 HDFS Sink 用来分桶的报头**。
> **除非 `preserveExisting` 设置为 `false`，否则如果时间戳报头已经存在，拦截器会替换掉该时间戳报头。**
> **该拦截器别名是 `timestamp`。**

**典型用法：** **该拦截器常用在第一层 Agent，用于从客户端接收数据**（因为第一层才最接近事件产生的真实时间）。

| 参数 | 说明 | 默认值 |
|---|---|---|
| **`type`** | **`timestamp`** | — |
| **`preserveExisting`** | **设置为 `true`，则不会更新时间戳** | **`false`** |

```properties
agent.sources.avroSrc.interceptors = timestampInterceptor
agent.sources.avroSrc.interceptors.timestampInterceptor.type = timestamp
agent.sources.avroSrc.interceptors.timestampInterceptor.preserveExisting = false
```

> [!warning] 易错点：`preserveExisting` 的语义易记反
> **`preserveExisting = true` → 保留已存在的报头（不更新）；`= false`（默认）→ 覆盖已存在的报头。**
> 想让"上游带过来的时间戳优先"就设 `true`；想让"本层重新打时间戳"就保持默认 `false`。

### 6.3 主机拦截器（Host Interceptor）

> [!note] 核心考点
> **将服务器的 IP 地址插入到事件报头**；**事件报头中的键用 `hostHeader` 配置，默认是 `host`**。
> **`useIp` 设置为 `false`，插入的主机名会替换 IP 地址。**

| 参数 | 说明 | 默认值 |
|---|---|---|
| **`type`** | **`host`** | — |
| **`hostHeader`** | **事件头的键，用于插入 IP 地址或主机名** | **`host`** |
| **`useIp`** | **如果设置为 `true`，`host` 键插入的值是 IP 地址** | **`false`**（即默认插主机名） |
| **`preserveExisting`** | **设置为 `true`，则不会更新主机名** | **`false`** |

```properties
agent.sources.avroSrc.interceptors = hostInterceptor
agent.sources.avroSrc.interceptors.hostInterceptor.type = host
agent.sources.avroSrc.interceptors.hostInterceptor.preserveExisting = true
```

> [!warning] 易错点
> 注意 `useIp` 默认 **`false`** → **默认写入的是主机名而非 IP**。想要 IP 必须显式设 `useIp = true`。

### 6.4 静态拦截器（Static Interceptor）

> [!note] 核心考点
> **它简单地将固定报头的键和值插入到每个事件中。报头的键和值是可配置的。**

| 参数 | 说明 | 默认值 |
|---|---|---|
| **`type`** | **`static`** | — |
| **`key`** | **报头的键** | **`key`** |
| **`value`** | **报头的值** | **`value`** |
| **`preserveExisting`** | — | **`true`** |

> [!tip] 典型用法
> 给一批事件**打上固定的数据来源/环境标签**（如 `key=datacenter, value=shanghai`），后续用**多路复用 Channel 选择器**按该标签分流。

### 6.5 正则过滤拦截器（Regex Filtering Interceptor）

> [!note] 核心考点
> **基于正则过滤事件。过滤操作基于配置文件中提供的正则表达式**：
> 1. **每个正则过滤拦截器将事件体转换为 UTF-8 字符串**；
> 2. **并根据正则匹配该字符串**；
> 3. **一旦匹配成功，则允许或丢弃事件**。

| 参数 | 说明 | 默认值 |
|---|---|---|
| **`type`** | **`regex_filter`** | — |
| **`regex`** | **匹配事件体的正则表达式** | **`.*`**（匹配一切） |
| **`excludeEvents`** | **如果设置为 `true`，匹配正则的事件会被丢弃**；**否则，匹配上正则的事件才会通过** | **`false`** |

> [!info] 原书示例
> 目标：**消息中出现单词 "flume"、并且没有出现单词 "DEBUG" 的事件允许通过。**
> 做法：**串两个正则过滤拦截器**（第一个放行"含 flume"的，第二个丢弃"含 DEBUG"的）：

```properties
agent.sources.avroSrc.interceptors = include exclude
agent.sources.avroSrc.interceptors.include.type = regex_filter
agent.sources.avroSrc.interceptors.regex = .*flume.*
agent.sources.avroSrc.interceptors.include.excludeEvents = false
agent.sources.avroSrc.interceptors.include.type = regex_filter
agent.sources.avroSrc.interceptors.regex = .*DEBUG.*
agent.sources.avroSrc.interceptors.include.excludeEvents = true
```

> [!warning] 原文标注（配置示例笔误）
> 上述示例第 4–6 行的前缀应为 **`exclude`**（对应 `interceptors = include exclude` 里声明的第二个拦截器名），原文却写作 **`include`**；且 `regex` 也应挂在各自拦截器名下（`interceptors.include.regex` / `interceptors.exclude.regex`）。
> **这是原书配置示例的笔误**，正确写法应为：

```properties
agent.sources.avroSrc.interceptors = include exclude
agent.sources.avroSrc.interceptors.include.type = regex_filter
agent.sources.avroSrc.interceptors.include.regex = .*flume.*
agent.sources.avroSrc.interceptors.include.excludeEvents = false
agent.sources.avroSrc.interceptors.exclude.type = regex_filter
agent.sources.avroSrc.interceptors.exclude.regex = .*DEBUG.*
agent.sources.avroSrc.interceptors.exclude.excludeEvents = true
```

### 6.6 UUID 拦截器

> [!note] 核心考点
> **需要每个文档写入时都带有唯一 ID。UUID 拦截器可以为每个事件生成这样的唯一标识符**，**生成的 UUID 可以设置为可配置参数的值**。

| 参数 | 说明 | 默认值 |
|---|---|---|
| **`type`** | **`org.apache.flume.sink.solr.morphline.UUIDInterceptor$Builder`**（**没有短别名，必须写全限定 Builder 名**） | — |
| **`headerName`** | **需要插入 UUID 作为值的事件报头的键** | **`id`** |
| **`prefix`** | **添加到 UUID 的前缀** | — |
| **`preserveExisting`** | — | **`true`** |

> [!warning] 易错点
> UUID 拦截器**唯一的 `type` 写法是 Builder 全限定类名**（它来自 `flume-solr-sink` / morphline 模块，不在核心包），**没有 `uuid` 这样的别名**。写 `type = uuid` 会报找不到类。

### 6.7 编写拦截器

> [!note] 实现要求（必背）
> 1. **需要实现 `Interceptor` 接口**；
> 2. **Flume 要求每个拦截器必须有一个实现了 `Interceptor$Builder` 接口的 Builder 类**；
> 3. **所有的 Builder 类必须有一个公共的无参构造方法**，**Flume 使用该方法来进行实例化**；
> 4. 该方法**传递一个 `Context` 对象到拦截器的 Builder 类用于配置**。

```java
package org.apache.flume.interceptors;

public interface Interceptor {
    public void initialize();
    public Event interceptor(Event event);
    public List<Event> interceptor(List<Event> events);
    public void close();

    public interface Builder extends Configurable {
        public Interceptor build();
    }
}
```

**两条实现约定（必背）：**

| 约定 | 说明 |
|---|---|
| **线程安全** | **两个 `intercept` 方法都伴随着 Channel 的一个事务，并且它们都必须是线程安全的** |
| **列表处理的推荐实现** | **建议处理事件列表的 `intercept` 方法循环调用处理单个事件的 `intercept` 方法** —— 这样处理**不会新建事件列表，而是使用参数给出的列表** |

> [!warning] 易错点：单个拦截器不能"增产"
> **由于单个拦截器不允许返回比原先传递给它的更多的事件，但它可以返回较少的事件**（这就是"过滤/删除"的实现方式）。
> **因此如果有新的事件需要在拦截器中加入，那么在处理列表的 `intercept` 方法中就只能新建列表，然后向其中加入事件。**

> [!tip] 拦截器的下游价值
> **拦截器插入的事件报头可以用于：① 在复杂 Channel 处理器中将流分为多个流分支；② 或者给予优先级将事件发送到不同的 Sink** —— **这些事件报头是拦截器分析的内容**。
> 即：**拦截器写 header → 多路复用选择器读 header 分流**，这是 Flume 里最经典的组合技（6.2/6.3/6.4 打的 header 就是给 6.10 用的）。

### 6.8 Channel 选择器

> [!note] 核心考点（定位）
> **Channel 选择器是决定 Source 接收的事件要写入哪些 Channel 的组件。它告诉 Channel 处理器，然后由其将事件写入每个 Channel。**

**故障与重复语义（重要）：**

> [!warning] 易错点：多 Channel 写入会产生重复
> **如果写入一个 Channel 时出现故障，可能已经发生在其他 Channel 的相同事件的写入之后。**
> 当这样的故障发生后，**Channel 处理器抛出 `ChannelException` 并且事务失败**。
> **如果 Source 试图再次写入相同的事件**（在大多数情况下，它会；**只有类似 Syslog、Exec 等 Source 不能重试，因为没有办法再次生成相同的数据**），**重复的事件将写入到 Channel，而先前的提交实际上成功的**。
> → 即：**多路复用/复制场景下可能出现重复事件**，这是"至少一次"语义的代价。

**配置方式：**

- **虽然配置看起来像 Source 子组件的配置，但 Channel 选择器的配置是通过 Channel 处理器完成的**；
- **传递到 Channel 选择器的所有参数，作为 Source 的上下文中的参数使用 `selector` 后缀传递**；
- **对于每个 Source，选择器通过使用一个配置参数 `type` 指定**；
- **Channel 选择器可以指定一组 Channel 是必须的（required），另一组是可选的（optional）**。

**Flume 内置的两种 Channel 选择器：**

| 选择器 | `type` | 说明 |
|---|---|---|
| **复制 Channel 选择器** | **`replicating`** | **如果 Source 的配置中没有指定选择器，那么会自动使用复制 Channel 选择器**（即默认） |
| **多路复用 Channel 选择器** | **`multiplexing`** | 按报头值动态路由 |

```properties
agent.sources.avroSrc.selector.type = multiplexing
agent.sources.avroSrc.selector.header = priority
agent.sources.avroSrc.selector.mapping.1 = channel1
agent.sources.avroSrc.selector.mapping.2 = channel2
agent.sources.avroSrc.selector.default = channel2
```

### 6.9 复制 Channel 选择器（Replicating）

> [!note] 核心考点
> **如果 Source 没有指定 Channel 选择器，则该 Source 使用复制 Channel 选择器。**
> **它复制每个事件到通过 Source 的 `channels` 参数所指定的所有 Channel 中。**

- 复制选择器**有一个额外的配置参数 `optional`**，**使用空格分隔 channel**，表示**指定的 Channel 都是可选的**；
- **所以如果当事件写入这些 Channel 时有失败发生，则仅仅忽略这些失败**；
- **其他正常的 Channel 如果失败，会要求 Source 重试**。

> [!warning] 易错点：可选 Channel 也要列在 `channels` 里
> **可选的 Channel 也必须和正常的 Channel 一样，罗列在 Source 的 `channels` 参数中**：

```properties
agent.sources.avroSrc.type = avro
agent.sources.avroSrc.channels = c1 c2 c3
```

（再由 `selector.optional` 指定其中哪些是可选的。）

### 6.10 多路复用 Channel 选择器（Multiplexing）

> [!note] 核心考点
> **它用于动态路由事件，基于一个特定的事件头的值进行路由，选择事件应该写入的 Channel。**
> 工作方式：
> 1. **它寻找一个特定的报头，该报头通过选择器的配置指定**；
> 2. **基于该报头的值，选择器返回事件写入的 Channel 的一个子集**，**被写入的 Channel 列表由配置中的每个报头的值指定**；
> 3. **如果配置未指定一个特定事件中报头的值，则该事件写入到默认 Channel**。

| 参数 | 说明 | 默认值 |
|---|---|---|
| **`type`** | **`multiplexing`** | — |
| **`header`** | **值必须被检查且用于路由事件的报头** | **`flume.selector.header`** |
| **`mapping.<hdr-value>`** | **报头映射列表**。每个映射是**事件写入的 Channel 列表**；**如果报头的值匹配该参数的值**（就写入） | — |
| **`optional.<hdr-value>`** | **与上述配置一样，但是这个 Channel 写失败会被忽略** | — |
| **`default`** | **事件必须写入的 Channel 列表**，**如果报头不存在或报头的值没有指定映射列表** | — |

> [!tip] 组合技
> **时间戳/主机/静态/UUID 拦截器负责写 header → 多路复用选择器 `selector.header = <那个 key>` 负责读 header 分流**。
> 例如按 `host` 分流到不同 Channel，或按 `priority` 把高优事件单独送一条通道。

### 6.11 自定义 Channel 选择器

> [!note] 实现要求
> 1. **需要继承（实现）`ChannelSelector` 接口，或继承 `AbstractChannelSelector` 类**。
> 2. **对于每个事件，Channel 处理器调用 Channel 选择器的 `getRequiredChannels` 和 `getOptionalChannels` 方法**，**返回必需的和可选的将要写入事件的 Channel 列表**。
>    - **如果写入到任何所需的（required）Channel 失败，Channel 处理器将会抛出 `ChannelException` 异常，并使 Source 重试**；
>    - **可选的（optional）Channel 失败不重试**。
> 3. **`AbstractChannelSelector` 类有一些其他的方法**：
>    - **`setChannels` 方法**：**传递给所有的 Channel，即选择器必须为每个事件选择的 Channel**；
>    - **`List<Channel> getAllChannels()` 方法**：**必须返回创建期间 Channel 处理器设置的所有 Channel**；
>    - **`Map<String, Channel> getChannelNameMap()` 方法**：**返回 Channel 的列表和名字**。

### 6.12 Sink 组合和 Sink 处理器

> [!note] 核心考点
> 1. **Flume 框架为每个 Sink 组实例化一个 Sink 运行器**；**每个 Sink 组可以包含任意数量的 Sink**；**Sink 运行器持续请求 Sink 组，要求其中的一个 Sink 从自己的 Channel 中读取事件**。
> 2. **Sink 组通常用于 RPC Sink，在层之间以负载均衡或故障转移方式发送数据。**

> [!warning] 易错点（高频考点）：Sink 组不是为了加速
> **Sink 组中的 Sink 是不会同时被激活的，任何时候只有它们中的一个用来发送数据。**
> **所以 Sink 组不是用来更快地清除 Channel 数据的。如果需要更快清除，就不要使用 Sink 组，而是配置多个 Sink 从一个 Channel 读取数据**（呼应 5.2）。

**Sink 组的声明：**

```properties
agent.sinkgroups = sg1 sg2
agent.sinkgroups.sg1.sinks = s1 s2
agent.sinkgroups.sg2.sinks = s3 s4
```

> **Sink 组中的 Sink 需要单独配置。**

> [!note] Sink 运行器 vs Sink 处理器（必背区分）
> **Sink 处理器不同于 Sink 运行器**：
> - **Sink 运行器用于运行 Sink**（线程）；
> - **Sink 处理器决定了哪个 Sink 应该从自己的 Channel 中拉取数据**。
>
> **Sink 自带两个处理器：`load-balancing` Sink 处理器和 `failover` Sink 处理器。**（另有默认处理器）

```properties
agnet.sink = s1 s2
agent.sinkgroups = sg1
agent.sinkgroups.sg1.sinks = s1 s2
agent.sinkgroups.sg1.processor.type = load_balance
agent.sinkgroups.sg1.processor.backoff = false
```

> [!warning] 原文标注（配置示例笔误）
> 示例第一行写作 **`agnet.sink = s1 s2`** —— **`agnet` 是 `agent` 的拼写错误**。此处按原文照录并标注。

### 6.13 Load-Balancing Sink 处理器

> [!info] 原书拓扑示例
> 一个 Channel 后面挂 **4 个 Avro Sink**，分别发往 **4 个第二层 Flume Agent**，最终写入 **HDFS**：

```text
                    |--- Avro Sink ----> Flume Agent ---|
                    |--- Avro Sink ----> Flume Agent ---|
Channel ------------|                                    |--- HDFS
                    |--- Avro Sink ----> Flume Agent ---|
                    |--- Avro Sink ----> Flume Agent ---|
```

> [!warning] 问题场景（为什么要负载均衡）
> **假设第二层的一个 Flume Agent 失败，此时发送数据的 Sink 将不会发送任何数据，除非该 Flume Agent 重新上线。**
> 但**该 Sink 消耗资源**；并且**如果 Flume Agent 重新上线，Channel 会回滚事务，造成 Channel 压力**；**对于 File Channel，会浪费额外的 I/O 写文件**。

**工作方式：**

- **使用 Load-Balancing Sink 处理器，它将从 Sink 组中（按策略）选择一个 Sink，处理来自 Channel 的事件**；
- **Sink 选择顺序可以是 `random` 或 `round-robin`**：
  - **`random`：随机挑选一个 Sink**；
  - **`round-robin`：循环挑选 Sink** —— **每个 process 循环调用定义 Sink 组中指定顺序 Sink 的 `process` 方法**；
- **如果 Sink 写入到一个失败的 Agent 或速度太慢的 Agent，会导致超时，Sink 处理器会选择另一个 Sink**；
- **Sink 处理器将失败的 Sink 加入黑名单，回退时间以指数方式增长直到达到上限值** —— **这确保相同的 Sink 不会循环重复尝试而且不浪费时间，直到回退时间过期**。

| 参数 | 说明 | 默认值 |
|---|---|---|
| **`type`** | **`load_balance`** | — |
| **`selector`** | **`random` 或 `round_robin`**，**或实现了 `LoadBalancingSinkProcessor$SinkSelector` 接口的类** | **`round_robin`** |
| **`backoff`** | **是否将失败的 Sink 加入黑名单** | **`false`** |
| **`selector.maxTimeout`** | **该时间之后黑名单时间周期不再增长** | — |

> [!warning] 易错点
> **`backoff` 默认 `false`** → **默认不会把失败 Sink 加入黑名单**，也就不会指数退避。想要"失败 Sink 冷却"必须显式 `backoff = true`。

**并发度问题：**

> [!note] 关键结论
> **这种配置意味着每个时刻只有一个 Sink 写数据。**
> **可以通过添加多个有相似配置的 load-balancing Sink 处理器的 Sink 组来进行修改** —— **可能会有多个 Agent 尝试写入数据到第二层每个 Agent**。

**编写 Sink 选择器（自定义负载均衡策略）：**

```java
public interface SinkSelector extends Configurable, LifecycleAware {
    void setSinks(List<Sink> sinks);
    Iterator<Sink> createSinkIterator();
    void informSinkFailed(Sink failedSink);
}
```

| 方法 | 调用时机与作用 |
|---|---|
| **`setSinks(List<Sink>)`** | **当 Sink 处理器启动时**，用传递过来的 Sink 列表初始化 Sink 选择器**并调用 `setSinks`**；**在配置文件中，该列表以相同的顺序指定** |
| **`createSinkIterator()`** | **每次 Sink 处理事件时调用**，**返回一个迭代器，这个迭代器以顺序存储 Sink**。**一旦 Sink 成功处理事件并返回，当前的迭代器就要废弃，再次调用该方法指定新的迭代器** —— **这可能会返回不同顺序的迭代器** |
| **`informSinkFailed(Sink)`** | **Sink 发送事件失败时调用**，**可以用来将该 Sink 暂时加入黑名单** |

### 6.14 Failover Sink 处理器

> [!note] 核心考点（工作方式）
> 1. **Failover Sink 处理器从 Sink 组中以优先级的顺序选择 Sink**；
> 2. **拥有最高优先级的 Sink 先写数据直到它失败，然后选择组中其他 Sink 中拥有最高优先级的 Sink**；
> 3. **只有当前 Sink 写入数据失败时，才会选择另一个不同的 Sink 写数据**。

> [!info] 设计收益
> **这确保当没有失败时，每台机器只有一个 Sink 写入到第二层的所有 Agent**；**只有当失败时，某些机器才会看到更多传入的数据。**

> [!warning] 易错点：Failover 不会自动"切回来"
> **除非现有的 Sink 失败，failover 机制不会选择一个新的 Sink。**
> **即使最高优先级的 Agent 重新上线，Failover Sink 处理器也不会让写入该 Agent 的 Sink 激活，直到目前活跃的 Sink 遇到一个错误。**
> （即：**没有抢占（no preemption）** —— 高优先级恢复后不会立刻夺回写入权。）

| 参数 | 说明 | 默认值 |
|---|---|---|
| **`type`** | **必须设置为 `failover`** | — |
| **`priority.<sink_name>`** | **Sink 组中每个 Sink 的优先级列表** | — |
| **`maxpenalty`** | **失败 Sink 的最大回退时间** | **30000**（毫秒） |

> [!tip] Failover vs Load-Balancing 选择指引
> | 场景 | 选择 |
> |---|---|
> | 要求"所有流量都走主节点，主挂了才切备" | **`failover`**（带优先级） |
> | 要求"流量均摊到多个下游" | **`load_balance`**（`round_robin` / `random`） |
> | 只想要一个 Sink、无需策略 | 默认处理器（不配 `processor.type`） |

## 第 7 章 发送数据到 Flume

> [!abstract] 本章主线
> 先认识**事件（Event）怎么构造（7.1）** → 发送数据最推荐的方式是 **Flume 客户端 SDK + RPC（7.2）** → 怎么**创建 RPC 客户端（7.3）**、**接口语义（7.3 接口）**、**公共配置参数（7.4）** → 三种具体客户端：**默认（7.5）/ 负载均衡（7.6）/ 故障转移（7.7）** → 最后是不走 RPC 的方案：**嵌入式 Agent（7.8、7.9）**。

> [!warning] 原文编号标注
> 语料中 **"7.3" 出现了两次**：先是 **"7.3 创建Flume RPC客户端"**，后是 **"7.3 RPC客户端接口"**（后者应为 7.4，导致后续小节整体前移一位）。
> 此处**按原文编号照录**，并显式说明这一重复，不做擅自重编号。

### 7.1 构建 Flume 事件

> [!note] 核心考点
> **事件是 Flume 中数据的基本表现形式。**
> **每个 Flume 事件包含：header 的一个 `Map` 集合 + body 的一个字节数组。**

```java
public interface Event {
    public Map<String, String> getHeaders();
    public void setHeaders(...);
    public byte[] getBody();
    public void setBody(..);
}
```

**推荐用 `EventBuilder` API 创建事件（它提供了几个静态方法）：**

```java
public class EventBuilder {
    public static Event (byte[] body, Map<String, String> headers);
    public static Event withBody(byte[] body);
    public static Event withBody(String body, Charset charset, Map<String, String> headers);
    public static Event withBody(String body, Charset charset);
}
```

| 要点 | 说明 |
|---|---|
| **API 不做修改** | **在所有情况下，API 本身对提交的实际事件数据不做修改** |
| **依赖** | **为了确保能使用客户端 Event 和 EventBuilder API，确保在程序中包含了 Flume client SDK 组件** |

> [!warning] 原文标注
> 上述 `EventBuilder` 第一个方法签名 `public static Event (byte[] body, Map<String, String> headers);` **缺少方法名**（原书排版漏字，实际应为 `withBody(byte[] body, Map<String,String> headers)`）。此处按原文照录并标注。

### 7.2 Flume 客户端 SDK

> [!note] 核心结论
> **因为 Flume 事件的格式是固定的，发送数据到 Flume 的最好方式是通过 Flume 支持的 RPC 格式之一的 RPC 调用：Avro 和 Thrift。**
> **通常使用 Avro。**

### 7.3 创建 Flume RPC 客户端

> [!note] 核心考点
> **通过 `RpcClientFactory` 类创建 RPC 客户端实例。** 该类提供了创建不同种类 RPC 客户端的方法，**所有用来创建 RPC 客户端的类接收一个 `Properties` 实例用于配置客户端**。

```java
public static RpcClient getInstance(Properties prop);
public static RpcClient getInstance(File prop);
```

| 要点 | 说明 |
|---|---|
| **必需参数** | **`properties` 必须包含的参数是 `client.type`**，指明创建 RPC 客户端的类型 |
| **四种类型** | **`default`、`default_failover`、`default_loadbalance` 或 `thrift`** |
| **创建后即完成** | **RPC 客户端通过 `RpcClientFactory` 创建出来后是完全配置好的** |

### 7.3 RPC 客户端接口

```java
public interface RpcClient {
    public int getBatchSize();
    public void append(Event event) throws EventDeliveryException;
    public void appendBatch(List<Event> events) throws EventDeliveryException;
    public boolean isActive();
    public void close() throws FlumeException;
}
```

**使用要点（必背）：**

| # | 要点 |
|---|---|
| ① | **发送数据调用 `append` 或 `appendBatch`**。**如果将事件写入到目的地 Agent 失败，抛出异常 `EventDeliveryException`** —— **由使用的客户端决定如何处理**：**应用程序可以回滚或重试，或者根据它们自己的内部逻辑删除事件** |
| ② | **如果 `appendBatch` 的参数列表的大小比批量大小大，RPC 将列表分为多个批量将其写出**。**只有当所有事件都成功写出，RPC 客户端才会返回**；**只要有一个批量操作失败，就抛出异常** |
| ③ | **每个 RPC 调用之前，通过 `isActive` 检查 RPC 客户端是否仍然活跃和是否为执行做好准备是一个好主意** |
| ④ | **一旦不需要客户端或 `isActive` 返回 `false`，必须通过调用 `close` 方法关闭 RPC 客户端** |

> [!warning] 易错点：批量大小与重复
> **如果一些批量操作成功而另一些失败，则应用程序重试会导致最终目的地的事件重复。**
> **因此，传递和批量大小一样多或更少的事件通常比较好**（即**一次 `appendBatch` 不超过 `batch-size`**，让"一次调用 = 一个批量"，从而**失败时不会部分成功**）。

### 7.4 RPC 客户端的公共配置参数

> [!note] 适用于所有 RPC 客户端的参数

| 参数 | 说明 | 默认值 |
|---|---|---|
| **`client.type`** | **`default`、`default_failover`、`default_loadbalance` 或 `thrift`** | — |
| **`batch-size`** | **每个批量发送事件的大小** | **100** |
| **`hosts`** | **可以用来指定主机参数的名字列表**（即主机别名列表） | — |
| **`hosts.<hostalias>`** | **以 `hostname:port` 格式的主机的配置** | — |

> [!note] `hosts` 机制说明
> **`hosts` 参数列出了一些别名，这些别名将用于识别主机**（主机与客户端必须连接）。
> **该主机名信息必须通过列表中第一个主机的 `hosts.<hostname>` 参数传递，使用 `hostname:port` 格式。**

```properties
hosts = h1 h2 h3
hosts.h1 = usingflume1.oreilly.com:5545
hosts.h2 = usingflume1.oreilly.com:5545
hosts.h3 = usingflume1.oreilly.com:5545
```

**示例应用 `UsingFlumeRPCApp`（抽象基类，所有示例都继承它）：**

```java
public abstract class UsingFlumeRPCApp {
  private static final Logger LOGGER = LoggerFactory.getLogger(UsingFlumeRPCApp.class);
  private RpcClient client;
  private final Properties config = new Properties();
  private final ExecutorService executor = Executors.newFixedThreadPool(5);
  private int batchSize = 100;

  protected void parseCommandLine(String args[]) throws ParseException {
    setClientTypeInConfig(config);
    Options opts = new Options();
    // -r/--remote 必填；-h/-b/-c/-l/-s/-k/-d/-t/-i/-o 可选
    ...
    parseHostsAndPort(commandLine, config);
    if (commandLine.hasOption("b")) {
      String batchSizeStr = commandLine.getOptionValue("b", "100");
      config.setProperty(CONFIG_BATCH_SIZE, batchSizeStr);
      batchSize = Integer.parseInt(batchSizeStr);
    }
    if (commandLine.hasOption("c")) {
      config.setProperty(CONFIG_COMPRESSION_TYPE, "deflate");
      ...
    }
    if (commandLine.hasOption("s") && commandLine.hasOption("k") && commandLine.hasOption("d")) {
      config.setProperty(CONFIG_SSL, "true");
      ...
    }
    backoffConfig(commandLine, config);
  }

  protected abstract void setClientTypeInConfig(Properties p);
  protected abstract void parseHostsAndPort(CommandLine commandLine, Properties config);
  protected abstract void backoffConfig(CommandLine commandLine, Properties config);

  private synchronized void reconnectIfRequired() {
    if (client != null && !client.isActive()) {
      closeClient();
    }
    if (client == null) {
      try {
        client = RpcClientFactory.getInstance(config);
      } catch (Exception e) {
        LOGGER.warn("Client creation failed. Source may not have been started yet");
      }
    }
  }

  protected void generateAndSend() {
    reconnectIfRequired();
    List<Event> events = new ArrayList<Event>(100);
    for (int i = 0; i < batchSize; i++) {
      events.add(EventBuilder.withBody(
        RandomStringUtils.randomAlphanumeric(100).getBytes()));
    }
    try {
      client.appendBatch(events);
    } catch (Throwable e) {
      LOGGER.error("Error while attempting to write data to remote host. Events will be dropped!");
      reconnectIfRequired();
    }
  }
}
```

**该示例类的五个关键说明（必背）：**

| # | 说明 |
|---|---|
| ① | **该类是抽象类，后面的类（默认 / LB / Failover 三种客户端示例）都继承它** |
| ② | **`setClientTypeInConfig` 方法是抽象方法，用于根据参数设置实例化 RPC 客户端的类型**；抽象方法 **`parseHostsAndPort` 将主机名参数转换为每个 RPC 客户端所需的格式** |
| ③ | **`parseCommandLine` 读取几个命令行参数，这些参数被映射到 RPC 客户端配置参数，通过 `getInstance` 的参数 `Properties` 传入来创建客户端** |
| ④ | **RPC 客户端的方法是线程安全的，但多线程应用会自己实现一些线程同步**，**确保当一个线程尝试写数据时，另一个线程不会关闭客户端或将其设置为 `null`**。**通过 `reconnectIfRequired` 方法，只有当客户端不再活跃或为 `null` 时才重新创建客户端** —— **保证一旦新的 RPC 客户端创建且可用，其他的线程将不会创建新的连接** |
| ⑤ | **在 `generateAndSend()` 方法中，如果写数据时出现异常，会在 `catch` 块中调用 `reconnectIfRequired()`** —— **客户端会立即关闭并强制再次连接**；**如果此时有其他线程使用该客户端，它们也会遇到异常**，**多个线程中的一个必须使用 `reconnectIfRequired` 创建一个新的连接** |

> [!tip] 命令行参数速查
> `-r/--remote`（必填，远程主机）｜`-b/--batchSize`（默认 100）｜`-c/--compression`（启用则设 `deflate`）｜`-l/--compression-level`｜`-s/--ssl`｜`-k/--keystore`（truststore）｜`-d/--keystore-password`｜`-t/--keystore-type`｜`-i/--maxIoWorkers`｜`-o/--backoff`（是否回退失败客户端）｜`-h/--help`
> 另：示例用 **`Executors.newFixedThreadPool(5)`** 起 5 个线程，每线程发 **100** 条（`total = 100`），并注册了 **shutdown hook**（等待 60 秒后强制关闭 executor）。

### 7.5 默认 RPC 客户端

> [!note] 核心考点
> **默认 RPC 客户端使用 Avro RPC 协议，且只能连接到一个 Avro Source。这是为 Java 程序推荐的客户端。**

**两种创建方式：**

```java
public static RpcClient getDefaultInstance(String hostname, Integer port);
public static RpcClient getDefaultInstance(String hostname, Integer port, Integer batchSize);
```

> [!warning] 易错点
> **这两个方法创建的客户端没有高级特性**；**带高级特性的默认 RPC 客户端需要使用 `Properties` 创建，并且指定 `client.type` 为 `default`**。

**高级特性配置参数：**

| 参数 | 说明 | 默认值 |
|---|---|---|
| **`connect-timeout`** | **等待初始连接完成的超时时间，以秒为单位** | **20** |
| **`request-timeout`** | **等待一个批量成功完成写该批量事件的超时时间，以秒为单位** | **20** |
| **`compression-type`** | **使用的压缩算法**。**该值可以为 `deflate` 或不用设置**。**接收事件的 Avro Source 的压缩类型必须和这个匹配** | — |
| **`compression-level`** | **压缩级别**。**合法值是 1–9，数值越高，压缩越好** | — |
| **`ssl`** | **如果设置为 `true`，则启用 SSL** | **`false`** |
| **`trust-all-certs`** | **如果设置为 `true`，所有 SSL 证书都是可信任的** | — |
| **`maxIoWorkers`**（原文亦写作 `maxIoWorks`） | **和远程机器通信使用的线程最大数量** | — |

> [!warning] 易错点：压缩必须两端匹配
> **`compression-type` 与接收端的 Avro Source 的压缩类型必须匹配**，否则对端无法解压。这是接入时最常见的"发了但收不到"的故障原因。

**配置 `UsingFlumeRPCApp` 使用默认 RPC 客户端（重写三个抽象方法）：**

```java
public class UsingFlumeDefaultRPCApp extends UsingFlumeRPCApp {
  private String remote;

  @Override
  protected void setClientTypeInConfig(Properties p) {
    p.setProperty(CONFIG_CLIENT_TYPE, DEFAULT_CLIENT_TYPE);   // default
  }

  @Override
  protected void parseHostsAndPort(CommandLine commandLine, Properties config) {
    config.setProperty(CONFIG_HOSTS, "h1");
    remote = commandLine.getOptionValue("r").trim();
    Preconditions.checkNotNull(remote, "Remote cannot be null.");
    config.setProperty(CONFIG_HOSTS_PREFIX + "h1", remote);   // 变成 hosts.h1
  }

  @Override
  protected void backoffConfig(CommandLine commandLine, Properties config) {
    // No op —— 默认客户端不支持回退
  }

  public static void main(String args[]) throws Exception {
    final UsingFlumeDefaultRPCApp app = new UsingFlumeDefaultRPCApp();
    app.run(args);
  }
}
```

> [!note] 结论
> 默认客户端 **`backoffConfig` 是 No op**（空实现）—— **默认 RPC 客户端不支持失败主机回退/黑名单**，因为它只连一个主机。

### 7.6 Load-Balancing RPC 客户端

> [!note] 核心考点
> **Load-Balancing RPC 客户端可以设置发送事件到多个主机。**
> **对于每个 `append` 或 `appendBatch` 调用，Load-Balancing RPC 客户端基于配置，以 `random` 或 `round-robin` 的顺序，选择配置要发送数据的多个 Agent 的其中一个。**

**失败行为（必背）：**

- **如果发送时其中一个远程 Agent 失败，RPC 客户端会尝试另一个**；
- **应用程序将不会知道失败，直到所有的主机都试过且都失败**；
- **如果所有远程 Agent 都失败，那么 `append` 和 `appendBatch` 将抛出 `EventDeliveryException` 异常**。

> [!note] 参数继承
> **所有传递到默认 RPC 客户端的参数也适用于 Load-Balancing RPC 客户端。**

**Load-Balancing RPC 客户端特有的参数：**

| 参数 | 说明 | 默认值 |
|---|---|---|
| **`backoff`** | **如果设置为 `true`，一个失败的主机将不再以指数增长的回退周期重连** | — |
| **`maxBackoff`** | **回退一个失败 Agent 的最长时间** | — |
| **`host-selector`** | **选择发送数据到达主机的顺序** | **`round_robin`** |

**回退机制（指数退避）：**

> [!note] 完整流程
> **当写数据失败，则将该 Agent 所在主机加入黑名单以获得成倍增加的回退时间**；
> **如果回退时间到期，Load-Balancing RPC 客户端尝试写事件到该主机**；
> - **如果再次失败，则回退时间翻倍**；
> - **否则，回退时间设置为 0，且该主机被认为是活跃的**；
> **一旦回退时间到达上限 `maxBackoff`，则每次失败就不再增加回退时间。**

**`host-selector` 的两种内置实现：**

| 取值 | 行为 |
|---|---|
| **`random`** | **随机选择一个没在回退时间的主机** |
| **`round_robin`** | **基于顺序选择主机**（默认） |
| 自定义 | **也可设置自己的实现类** |

**示例：**

```java
public class UsingFlumeLBRPCApp extends UsingFlumeRPCApp {
  private String host;
  private String port;

  @Override
  protected void setClientTypeInConfig(Properties p) {
    p.setProperty(CONFIG_CLIENT_TYPE, "default_loadbalance");
  }

  protected void parseHostsAndPort(CommandLine commandLine, Properties config) {
    host = commandLine.getOptionValue("r").trim();
    Preconditions.checkNotNull(host, "Remote host cannot be null.");
    StringBuilder hostBuilder = new StringBuilder("");

    String[] hostnames = host.split(",");
    int hostCount = hostnames.length;

    for (int i = 1; i <= hostCount; i++) {
      hostBuilder.append("h").append(i).append(" ");
    }
    config.setProperty(CONFIG_HOSTS, hostBuilder.toString());     // "h1 h2 h3 "

    for (int i = 1; i <= hostCount; i++) {
      config.setProperty(CONFIG_HOSTS_PREFIX + "h" + String.valueOf(i), hostnames[i - 1]);
    }
  }

  @Override
  protected void backoffConfig(CommandLine commandLine, Properties config) {
    if (commandLine.hasOption("o")) {
      config.setProperty(CONFIG_BACKOFF, "true");
    }
  }

  public static void main(String args[]) throws Exception {
    final UsingFlumeLBRPCApp app = new UsingFlumeLBRPCApp();
    app.run(args);
  }
}
```

> [!tip] 用法要点
> `-r` 参数传**逗号分隔的多个 `host:port`**（如 `h1:5545,h2:5545,h3:5545`），代码按逗号切分后**生成 `h1 h2 h3` 别名列表并逐个映射为 `hosts.hN`**。

**编写主机选择器（自定义负载均衡策略）：**

> **`round-robin` 和 `random` 选择器满足大部分选择 Sink 用于从 Channel 拉取数据的用例。但如果要自定义选择器，可以实现 `LoadBalancingRpcClient$HostSelector` 接口。**

```java
public interface HostSelector {
    void setHosts(List<HostInfo> hosts);
    Iterator<HostInfo> createHostIterator();
    void InformFailure(HostInfo failedHost);
}
```

| 方法 | 调用时机与作用 |
|---|---|
| **`setHosts(List<HostInfo>)`** | **当 Flume 启动 Sink 处理器的时候，创建了主机选择器并调用 `setHosts` 方法**。**`HostInfo` 实例包含该发送事件到哪个主机的信息** |
| **`createHostIterator()`** | **对于来自客户端的每个 `append` 或 `appendBatch` 调用，load-balancing RPC 客户端调用 `createHostIterator` 方法**，**该方法必须返回一个 `HostInfo` 实例的迭代器**。**当事件被成功发送到一个主机，该迭代器被丢弃，且再次调用 `createHostIterator` 方法** |
| **`informFailure(HostInfo)`** | **如果一个主机已经失败、或发送数据到主机时失败，那么 RPC 客户端调用 `informFailure` 方法，传递描述该主机的 `HostInfo` 实例**。**可以暂时拉黑主机** |

> [!warning] 原文标注
> 接口方法名在原文中为 **`InformFailure`**（首字母大写），与同一接口另两个方法的命名风格不一致；**实际 Flume 源码中为 `informFailure`**。此处按原文照录并标注。

### 7.7 Failover RPC 客户端

> [!note] 核心考点
> **基于优先级连接 Agent。该 RPC 客户端首先连接优先级最高的 Agent；如果这个 Agent 失败，该客户端就连接下一个最高优先级的 Agent。**

> [!note] 优先级的来源（必背）
> **Failover 客户端不需要显式设置优先级** —— **优先级是基于 `hosts` 参数中主机的顺序，第一个主机优先级最高。**

| 参数 | 说明 | 默认值 |
|---|---|---|
| **`client.type`** | **`default_failover`** | — |
| **`max-connections`** | **在抛出异常时试图连接主机的最大次数** | **5** |

> 说明：**最后一个参数表示故障转移的次数 —— 如果失败，则尝试连接更多的主机 5 次。**

### 7.8 嵌入式 Agent（Embedded Agent）

> [!note] 为什么要嵌入式 Agent（RPC 客户端的痛点）
> **Flume RPC 客户端有一个问题：如果应用程序不能承受数据丢失，则必须自己缓冲数据以备失败重试，这有很大的性能问题。**

**嵌入式 Agent 是什么：**

- **为了解决该问题，Flume 提供了嵌入式 Agent**；
- 它是**一类受限制的 Flume Agent**，**可以部署在第三方应用程序中**；
- **比起 RPC 客户端，使用嵌入式 Agent 的优点是：该 Agent 有一个 Channel —— 一个应用程序不需要管理的缓冲区，也可以在磁盘上。**

```text
应用 ── 事件生产者 ── 嵌入式Agent ──┐
应用 ── 事件生产者 ── 嵌入式Agent ──┼──► 第一层 Flume Agent
应用 ── 事件生产者 ── 嵌入式Agent ──┘
```

> [!warning] 代价（必背）
> **嵌入式 Agent 被应用程序配置且启动，因为是嵌入的，所以它存在于应用程序的进程地址空间，在应用程序中创建和运行线程。**
> **因此，比起 RPC 客户端，应用程序将消耗更多的资源 —— 这就是嵌入式 Agent 提供额外缓冲的代价。**

**编程模型（`EmbeddedAgent` 类）：**

| 步骤 | 说明 |
|---|---|
| ① **创建** | 嵌入式 Agent 使用一个叫做 **`EmbeddedAgent`** 的类表示，**需要指定名字**以区分（**如果一个应用程序部署了多个嵌入式 Agent**） |
| ② **配置** | 一旦被创建，**就会调用 `configure` 方法配置参数** |
| ③ **启动** | 然后**使用 `start` 方法启动 Agent**；**启动失败将导致该方法抛出 `FlumeException` 异常**。**该方法初始化所有配置的组件并启动它们** |
| ④ **写入** | **事件使用 `put` 或 `putAll` 写入 Agent**；**如果不能写入（比如 Channel 已满），则抛出异常** |
| ⑤ **关闭** | **使用 `stop` 关闭 Agent** |

> [!tip] 对比记忆
> | 维度 | RPC 客户端 | 嵌入式 Agent |
> |---|---|---|
> | 缓冲 | **无**，应用自己缓冲（或丢数据） | **有 Channel**（可在磁盘），应用不用管 |
> | 位置 | 独立客户端，连远端 Agent | **在应用进程内**，创建并运行线程 |
> | 资源 | 轻 | **重**（占用应用进程资源） |
> | 写入 API | `append` / `appendBatch` | **`put` / `putAll`** |

### 7.9 配置嵌入式 Agent

> [!note] 结构限制（必背）
> **一个嵌入式 Agent 只能有一个 Source、一个 Channel 和一个 Sink 组** —— **但是 Sink 组可以包含多个 Sink。**

| 参数 | 说明 |
|---|---|
| **`source.type`** | **必须为 `embedded`** |
| **`channel.type`** | **Channel 的类型** |
| **`channel.*`** | **Channel 的配置参数** |
| **`sinks`** | **该 Agent 中 Sink 的名字** |
| **`sinkname.type`** | **嵌入式 Agent 只能包含 Avro Sink，所以该值必须是 `avro`** |
| **`sinkname.*`** | **Sink 的配置参数** |
| **`processor.type`** | **如果定义多个 Sink，由 Sink 处理器来选择活跃的 Sink** |
| **`processor.*`** | **传递给 Sink 处理器的配置参数** |

```properties
source.type = embedded
channel.type = file
channel.checkpointDir = /data/flume/checkpoint
channel.dataDirs = /data/flume/data
sinks = s1 s2
s1.type = avro
s1.hostname = agent2.example.com
s1.port = 4545
s2.type = avro
s2.hostname = agent3.example.com
s2.port = 4545
processor.type = load_balance
processor.selector = round_robin
```

> [!warning] 易错点
> 嵌入式 Agent 的 **Sink 只能是 `avro`**（`sinkname.type` 必须是 `avro`）—— 它没有别的选择。这是 7.9 明确给出的限制。

---

## 未纳入源文件

> [!info] 本合集的语料覆盖范围
> 本笔记由源目录 `Big Data&Cloud\Flume\` 下的 **4 个成员文件**合并而成，**全部成员均已覆盖**：

| # | 源文件 | 字符数 | 对应章节 |
|---|---|---|---|
| 1 | `第4章 Channel.txt` | 4115 | 第 4 章 Channel |
| 2 | `第5章Sink.txt` | 5516 | 第 5 章 Sink |
| 3 | `第6章 拦截器、Channel选择器、Sink组和Sink处理器.txt` | 8383 | 第 6 章 拦截器、Channel 选择器、Sink 组和 Sink 处理器 |
| 4 | `第7章 发送数据到Flume.txt` | 15032 | 第 7 章 发送数据到 Flume |
| — | **合计** | **33046** | — |

> [!warning] 以下章节**未纳入**本笔记（本轮任务清单只派发了第 4/5/6/7 章，第 1–3 章**没有对应的抽取语料**）
> - **第 1 章** —— **源目录中不存在该文件**；
> - **第 2 章 用Flume处理数据流** —— **源文件存在**（`Big Data&Cloud\Flume\第2章 用Flume处理数据流`，约 16 KB），但**本轮未抽取为语料**（`groups.json` 中无对应成员），故**内容未纳入**；
> - **第 3 章 源(Source)** —— **源文件存在**（`第3章 源(Source)`，约 29 KB），同样**本轮未抽取为语料**，故**内容未纳入**。
>
> **因此本笔记不含 Flume 的入门概念、Agent 启动与配置命令（如 `flume-ng agent -c <conf-dir> -f <conf-file> -n <agent-name>`）、以及 Source 各类型（Avro / Thrift / Exec / Spooling Directory / Syslog / Kafka 等）的详细参数 —— 这些内容位于未抽取的第 1–3 章。**
> **如需补齐，需先对第 2、3 章执行文本抽取并重新派发。**

> [!warning] 语料内部缺失（已在前文对应位置标注）
> 1. **5.8.3 Logger Sink** —— 标题列出但**正文未展开**；
> 2. **5.2.2 / 6.x 中的若干原文笔误**（`agnet.sink`、`InformFailure`、`EventBuilder` 缺方法名、6.5 配置示例前缀写错、5.7 构造器名写错）—— 均已**按原文照录并显式标注**，未擅自改写。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. Channel 在 Flume Agent 中处于什么位置？为什么说它是"保证数据不丢失的关键"？
> 2. Source 与 Sink 对 Channel 的连接关系有何不同（一个 Sink 能读几个 Channel？多个 Sink 能否读同一 Channel）？
> 3. Channel 容量应按什么来规划？
> 4. 事务的原子性含义？为什么"推荐事务有大量事件"？持久 Channel 在提交期间必须做什么？
> 5. **谁来处理事务？**（Source 还是 Channel 处理器？Sink 呢？）Sink 侧事务的完整调用序列是什么？
> 6. Sink 提交后事件对其他 Sink 还可见吗？单个事务能否同时读写？
> 7. Memory Channel 的 `capacity` / `transactionCapacity` / `byteCapacity` / `keep-alive` 默认值分别是多少？
> 8. Memory Channel 回滚时事件如何重新插入？它保证全局有序吗？
> 9. File Channel 的 `capacity` / `transactionCapacity` / `maxFileSize` 默认值？`maxFileSize` 超配会怎样？
> 10. 为什么建议检查点单独用一块盘？`useDualCheckpoints` + `backupCheckpointDir` 解决什么问题？
> 11. 为什么 File Channel 不建议用 NFS？
> 12. File Channel 维护哪两个数据结构？WAL 里每条记录包含哪些 ID？如何重建状态？
> 13. Sink 必须配置哪两个参数？配置系统保证的三件事是什么？
> 14. `Status.READY` 与 `Status.BACKOFF` 分别在什么情况下返回？运行器如何响应？
> 15. 为什么 Sink 不能缓冲已读取并提交的事件？
> 16. 想加快 Channel 清空，应该加 Sink 组还是加多个 Sink？为什么？
> 17. Avro Sink 与 Thrift Sink 的目标端有何区别？为什么推荐 Avro？
> 18. ElasticSearch Sink 的 `indexName` / `indexType` 默认值？默认序列化器的索引命名规则？
> 19. 自定义 ES 数据格式推荐实现哪个接口？哪个即将被弃用？
> 20. Null Sink 的用途？Rolling File Sink 的 `type` 与 `sink.rollInterval` 默认值？
> 21. 自定义 Sink 的 `process()` 必须遵守的事务契约？`process()` 必须满足什么并发要求？
> 22. 拦截器位于哪两个组件之间？为什么不能在拦截器里做重量级处理？
> 23. 拦截器链的顺序由什么决定？配置时必须做什么（名字）？
> 24. `preserveExisting` 的语义？时间戳拦截器、主机拦截器的默认值分别是多少？
> 25. 主机拦截器默认插的是 IP 还是主机名？要插 IP 需怎么配？
> 26. 正则过滤拦截器 `excludeEvents=true/false` 分别是什么意思？默认匹配正则是什么？
> 27. UUID 拦截器的 `type` 该怎么写？默认 header 键是什么？
> 28. 自定义拦截器必须实现什么接口？Builder 类有什么硬性要求？单个拦截器能否"增产"事件？
> 29. Channel 选择器的配置前缀是什么？默认选择器是哪一个？
> 30. 复制选择器中 `optional` 的作用？可选 Channel 要不要列进 `channels`？
> 31. 多路复用选择器按什么路由？`header` 的默认值？没有匹配时写哪里？
> 32. 多 Channel 写入失败会造成什么后果？哪些 Source 无法重试？
> 33. 自定义 Channel 选择器要调用哪两个方法？required 失败与 optional 失败的处理差异？
> 34. **Sink 组中的 Sink 会同时激活吗？** 想提速该怎么做？
> 35. Sink 运行器与 Sink 处理器的区别？
> 36. Load-Balancing Sink 处理器的 `selector` 有哪两种？默认值？`backoff` 默认值？黑名单退避如何增长？
> 37. Failover Sink 处理器按什么选 Sink？高优先级 Agent 恢复后会立刻切回去吗？`maxpenalty` 默认值？
> 38. Flume 事件由哪两部分组成？`EventBuilder` 提供哪些静态方法？
> 39. 发送数据到 Flume 最推荐的方式是什么？`client.type` 有哪四种？
> 40. `RpcClient` 接口的五个方法？为什么 `appendBatch` 的列表不宜超过 `batch-size`？
> 41. `batch-size` / `connect-timeout` / `request-timeout` 的默认值？压缩级别合法范围？
> 42. 默认 RPC 客户端能连几个 Avro Source？它支持 backoff 吗？
> 43. Load-Balancing RPC 客户端的 `host-selector` 默认值？失败到什么程度才抛 `EventDeliveryException`？
> 44. Failover RPC 客户端的优先级从哪来？`max-connections` 默认值？
> 45. 嵌入式 Agent 相对 RPC 客户端的**优点**与**代价**各是什么？写入 API 是什么？
> 46. 嵌入式 Agent 只能有几个 Source / Channel / Sink 组？Sink 的 `type` 必须是什么？

> [!tip] 高频陷阱速记
> - **Sink 只能读一个 Channel；多个 Sink 可读同一 Channel**；
> - **`keep-alive` 默认 3 秒；`capacity`/`transactionCapacity` Memory=100/100，File=1000000/1000**；
> - **File Channel `maxFileSize` 最大就是 1.6G，配大了会被重置**；
> - **Sink 组 ≠ 提速**（同一时刻只有一个 Sink 激活）；
> - **`backoff` 默认 false**（LB Sink 处理器与 LB RPC 客户端都要显式开）；
> - **Failover 无抢占**（高优先级恢复不会自动切回）；
> - **拦截器 `preserveExisting=true` = 保留已有（不覆盖）**；
> - **`appendBatch` 不要超过 `batch-size`**，否则部分成功会导致重试重复。

## 相关笔记

- **Apache Flume**
- **Channel**
- **Memory Channel**
- **File Channel**
- **WAL**
- **Sink**
- **Avro**
- **Thrift**
- [[RPC]]
- **拦截器**
- [[负载均衡]]
- **故障转移**
- **ElasticSearch**
- [[事务]]
- [[GraphQL]]
- [[Data Mining]]



