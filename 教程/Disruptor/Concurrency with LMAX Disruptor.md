---
title: "Concurrency with LMAX Disruptor – An Introduction"
source: "01aa018368ac7d72.txt"
author: ""
tags:
  - Java/并发编程
  - 高性能
  - 无锁
  - 教程
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 952
---

# Concurrency with LMAX Disruptor – An Introduction

> [!abstract] 全文主线
> 一篇 LMAX Disruptor 入门文，按"是什么 → 原理 → 怎么用"展开：
> **① `1.` 用于实现低延迟高并发的应用** → **② `2.` 它是处理大量事务的并发编程框架**，性能优化**通过利用底层硬件的效率进行软件设计**来实现（`2.1` **Mechanical Sympathy** 与 CPU 缓存层次；`2.3` **工作原理**：**环形数组 ring buffer**、**无锁读写**、事件广播给所有 consumer、**依赖关系图**协调、**序列计数器**实现无锁协调）→ **③ `3.` 使用 Disruptor**（`3.1` 依赖 → `3.2` 定义事件（`EventFactory` **预分配**）→ `3.3` Consumer → `3.4` 构造 → `3.5` 启动 → `3.6` 生产与发布事件）。
> 一句话记忆：**Disruptor = 环形数组 + 序列计数器 + 无锁 CAS；用"预分配 + 缓存友好 + 无锁"把延迟压到极致。**

> [!info] 原文结构说明
> 语料保留了编号 `1 / 2 / 2.1 / 2.3 / 3 / 3.1 / 3.2 / 3.3 / 3.4 / 3.5 / 3.6`，**`2.2` 缺失**（从 `2.1` 跳到 `2.3`，疑为抽取丢失）。
> 本笔记**如实保留原编号、不擅自补 `2.2`**；各节代码在抽取中丢失，按该标题下的标准形态补出并统一用 `> [!note] 补充` 标注；原文已写出的原理阐述原样保留。

**目录**

| 编号 | 主题 | 一句话 |
|---|---|---|
| 1 | 概述 | 帮助实现**低延迟、高并发**的应用 |
| 2 | What is a Disruptor? | 处理大量事务的并发框架；靠**利用底层硬件效率**做设计 |
| 2.1 | Mechanical Sympathy | 了解硬件运作方式并按其最适配的方式编程；CPU 缓存层次 L1→L2→Main 延迟递增 |
| 2.3 | How the Disruptor Works | 环形数组 + 无锁读写 + 事件广播 + 依赖图 + 序列计数器 |
| 3 | Using the Disruptor Library | 六步用法 |
| 3.1 ~ 3.6 | 依赖 / 事件 / Consumer / 构造 / 启动 / 发布 | — |

---

### 1 概述

> [!note] 原文要点（原样保留）
> **LMAX Disruptor 用于帮助实现低延迟高并发的应用。**

| 要素 | 说明 |
|---|---|
| 目标 | **低延迟（low latency）+ 高并发（high concurrency）** |
| 出处 | **LMAX** —— 英国金融交易所；Disruptor 是它为实现**每秒数百万订单、微秒级延迟**的交易系统而开源的 |
| 影响 | 后来被 **Log4j 2**（异步日志）、**Apache Storm**、**Camel**、**JGroups** 等广泛采用 |

> [!note] 核心考点
> 理解 Disruptor 前先明确它**解决的问题**：传统 **`ArrayBlockingQueue`** 在极高吞吐下有三个致命问题——
> ① **锁竞争**（`put`/`take` 都要抢同一把锁）；
> ② **伪共享**（false sharing，head/tail 指针常在同一缓存行）；
> ③ **GC 压力**（队列节点频繁分配与回收）。
> Disruptor 逐一击破：**无锁、缓存行填充、预分配复用**。

---

### 2 What is a Disruptor?

> [!note] 原文要点（原样保留）
> **它是处理大量事务的并发编程框架，它的性能优化是通过利用底层硬件的效率进行软件设计来实现的。**

| 要素 | 说明 |
|---|---|
| 性质 | **并发编程框架（concurrent programming framework）** |
| 场景 | **处理大量事务（large number of transactions）** |
| **性能优化的来源** | **通过利用底层硬件的效率进行软件设计**（不是靠算法技巧，而是**顺应硬件**） |

> [!note] 核心考点
> 这句话是理解 Disruptor 的钥匙：**它的快不是因为"用了更聪明的锁"，而是因为"根本不用锁，并且让数据布局贴合 CPU 缓存的工作方式"**。

#### 2.1 Mechanical Sympathy

> [!note] 原文要点（原样保留，逐条）
> **mechanical sympathy 是一种概念，用于了解底层硬件的操作方式，并以最适合该硬件的方式进行编程。**
> **下面是 CPU 执行操作和缓存的关系：CPU 首先查看 L1 缓存是否有数据，如果有，则使用，否则依次查看 L2 → Main。随着深入，时间也逐渐增加。**

| 要素 | 说明 |
|---|---|
| 定义 | **一种概念：了解底层硬件的操作方式，并以最适合该硬件的方式进行编程** |
| 词源 | 借自赛车运动 —— 车手"理解机械（mechanical）并与之共情（sympathy）"才能开出最快圈速 |

**CPU 缓存层次（原文明确描述）**：

| 层级 | 查找顺序 | 耗时趋势 |
|---|---|---|
| **L1 缓存** | **CPU 首先查看** | **最快** |
| **L2 缓存** | L1 未命中 → 查 L2 | 变慢 |
| **Main（主存）** | L2 未命中 → 查主存 | **最慢** |

> [!note] 核心考点（原文结论）
> **随着（缓存层级的）深入，时间也逐渐增加。**
> 即：**命中 L1 ≪ 命中 L2 ≪ 访问主存**（量级上 L1 约 1ns 级、L2 约数 ns、主存约数十至上百 ns）。
> 因此"让数据待在 L1/L2"比"减少几条指令"重要得多。

> [!tip] 复习建议
> Disruptor 对 mechanical sympathy 的三个具体践行：
> 1. **环形数组连续内存** → 空间局部性好，易被预取进缓存（对比链表的指针跳跃）。
> 2. **缓存行填充（padding）** → 序列计数器各自独占一个缓存行，**消除伪共享**。
> 3. **对象预分配与复用** → 事件对象只创建一次、反复复用，**零 GC**。

> [!warning] 易错点
> "Mechanical Sympathy" 常被误写成 "Mechanical Empathy" 或理解成"硬件同情"——它指的是**软件设计要顺应硬件**（写软件时心里有硬件）。

#### 2.3 How the Disruptor Works

> [!warning] 编号说明
> 原文从 `2.1` 直接跳到 **`2.3`**，**缺少 `2.2`**（疑为抽取丢失）。本笔记如实保留，不补编号。

> [!note] 原文要点（原样保留，逐条）
> ① **Disruptor 有一个环形数组结构，它是一个数组，其中有一个指针指向下一个可用的 slot。Producer 和 Consumer 执行没有锁的读和写。**
> ② **在 Disruptor 中，所有事件都发布给所有 consumer，以便通过单独的下游队列并行使用。由于 consumer 并行处理，需要协调 consumer 之间的依赖关系（依赖关系图）。**
> ③ **生产者和消费者有一个序列计数器来指示当前正在处理的缓冲区中的哪个 slot。每个生产者/消费者可以写自己的序列计数器，但可以读取其他人的序列计数器。生产者和消费者读取他人的计数器以确保它想要写入的 slot 在没有任何锁的情况下可用。**

**① 环形数组（Ring Buffer）**

| 要素 | 说明 |
|---|---|
| 结构 | **环形数组（ring buffer）** —— **一个数组**，其中**有一个指针指向下一个可用的 slot** |
| 读写 | **Producer 和 Consumer 执行没有锁的读和写（lock-free）** |
| 为什么是数组 | 连续内存 → **缓存友好**；定长 → **不扩容、不 GC** |

> [!note] 核心考点：为什么环形数组比队列快
> | 对比 | `ArrayBlockingQueue` | **Disruptor RingBuffer** |
> |---|---|---|
> | 并发控制 | **锁**（`ReentrantLock`） | **无锁**（CAS + 序列屏障） |
> | 内存 | 数组 + 头尾指针（**易伪共享**） | 数组 + **缓存行填充的序列** |
> | 元素 | 每次入队 new/出队丢弃 → **GC** | **预分配、复用** → 无 GC |
> | 多消费者 | 竞争同一队列 | **广播 + 各自序列**，无竞争 |

**② 事件广播与依赖关系图**

> [!note] 核心考点（原文要点 ②）
> **在 Disruptor 中，所有事件都发布给所有 consumer**（**广播语义**，不是"竞争消费"）。
> 目的：**以便通过单独的下游队列并行使用**（各 consumer 拿到同一份事件，各自做不同的事）。
> 由于 consumer **并行处理**，需要**协调 consumer 之间的依赖关系** → 这就是**依赖关系图（dependency graph）**。

| 概念 | 说明 |
|---|---|
| **广播** | 一条事件**给所有** consumer（不是"谁抢到算谁的"） |
| 并行使用 | 各 consumer 有**单独的下游队列**，各干各的 |
| **依赖关系图** | 用 DSL 表达 consumer 之间的先后/并行关系（如 `A、B 并行 → C`） |

```java
// 补充：依赖关系图的 DSL 表达
disruptor.handleEventsWith(journalHandler, replicationHandler)  // ① 两个并行
         .then(replayHandler);                                   // ② 它们都完成后才执行
```

**③ 序列计数器（无锁协调的核心）**

> [!note] 核心考点（原文要点 ③，最重要的一段）
> - **生产者和消费者都有一个序列计数器（sequence counter）**，用来**指示当前正在处理的缓冲区中的哪个 slot**。
> - **每个生产者/消费者可以写自己的序列计数器，但可以读取其他人的序列计数器。**
> - **生产者和消费者读取他人的计数器，以确保它想要写入的 slot 在没有任何锁的情况下可用。**

| 规则 | 说明 |
|---|---|
| 写权限 | **只能写自己的**序列计数器 |
| 读权限 | **可以读所有人的** |
| 如何协调 | 写之前**先读别人的计数器**，判断目标 slot 是否空闲 → **不需要锁** |
| 本质 | **通过"只读对方的进度 + CAS 更新自己的进度"来达成共识** |

```mermaid
flowchart LR
    P["Producer<br/>写自己的 sequence<br/>读 Consumer 的 sequence"] --> RB["RingBuffer<br/>（环形数组）"]
    RB --> C1["Consumer 1<br/>读 Producer 的 sequence"]
    RB --> C2["Consumer 2<br/>读 Producer 的 sequence"]
```

> [!note] 核心结论
> **无锁 ≠ 不需要协调，而是把协调从"互斥锁"换成"读进度 + CAS"。**
> 生产者要写 slot N 时，先读**最慢的消费者**的序列，确认 N 已被消费完（没有覆盖风险），然后才写——这就是**"绕圈不能超过最慢者"**。

> [!warning] 易错点
> 环形数组是**定长**的：若消费者太慢，生产者追上一圈后**必须等待**（否则会覆盖未消费数据）。
> 这不是 bug，而是**背压（backpressure）**——Disruptor 用它换取零 GC 与低延迟。容量设置不当会直接决定吞吐上限。

---

### 3 Using the Disruptor Library

> [!tip] 本节定位
> 六步走：**加依赖（3.1）→ 定义事件（3.2）→ 写 Consumer（3.3）→ 构造（3.4）→ 启动（3.5）→ 发布（3.6）**。

#### 3.1 Maven Dependency

```xml
<!-- 补充：Maven 坐标 -->
<dependency>
    <groupId>com.lmax</groupId>
    <artifactId>disruptor</artifactId>
    <version>3.4.4</version>
</dependency>
```

| 要素 | 值 |
|---|---|
| groupId | **`com.lmax`** |
| artifactId | **`disruptor`** |
| 特点 | **零第三方依赖** |
| JDK 要求 | 3.x 需 Java 8+ |

#### 3.2 Defining an Event

> [!note] 原文要点（原样保留）
> **`EventFactory` 用于提前分配 event。**

```java
// 补充：定义事件
public class LongEvent {
    private long value;
    public void setValue(long value) { this.value = value; }
    public long getValue() { return value; }
}
```

```java
// 补充：EventFactory —— 用于提前分配 event
EventFactory<LongEvent> factory = LongEvent::new;     // 预分配：ring buffer 初始化时全部创建好
```

| 要点 | 说明 |
|---|---|
| **`EventFactory`** | **用于提前分配 event** |
| 含义 | RingBuffer 初始化时，按容量**一次性创建好所有事件对象**并填入各 slot |
| 效果 | 运行期**只改对象字段、不 new 对象** → **零 GC**（呼应 2.1 的 mechanical sympathy） |

> [!warning] 易错点
> 事件对象**必须是可变的**（有 setter）——它是被**复用**的载体，不是不可变消息。
> 消费完后**不能**把引用带出去（下一圈会被覆写）；需要保留就**拷贝**出来。

#### 3.3 Consumer

> [!note] 原文要点（原样保留）
> **Consumer 从 ring buffer 读取数据。**

```java
// 补充：Consumer（事件处理器）
public class LongEventHandler implements EventHandler<LongEvent> {
    @Override
    public void onEvent(LongEvent event, long sequence, boolean endOfBatch) {
        System.out.println("Event: " + event.getValue() + ", seq=" + sequence);
        // 注意：event 对象会被复用，不要把它存起来
    }
}
```

| 要点 | 说明 |
|---|---|
| 接口 | **`EventHandler<T>`**（或 `WorkHandler<T>` 用于竞争消费模式） |
| 回调参数 | `event`（数据）、`sequence`（槽位序号）、`endOfBatch`（是否本批最后一条，**批量优化用**） |
| 数据来源 | **从 ring buffer 读取** |

> [!warning] 易错点
> `endOfBatch=true` 时适合做**批量刷盘/批量提交**（减少 I/O 次数），这是 Disruptor 提升吞吐的重要技巧。

#### 3.4 Constructing the Disruptor

> [!note] 原文要点（原样保留，逐条）
> **创建 Disruptor。**
> **上述定义。**
> **连接 consumer 的 handler，可以提供多个 consumer 去处理 producer 产生的 data，下面的例子只提供了一个。**

```java
// 补充：构造 Disruptor
int bufferSize = 1024;                       // 必须是 2 的幂（便于用位运算取模）

Disruptor<LongEvent> disruptor = new Disruptor<>(
        factory,                             // ① EventFactory（上述定义）
        bufferSize,                          // ② 容量（2 的幂）
        DaemonThreadFactory.INSTANCE         // ③ 线程工厂
);

// ④ 连接 consumer 的 handler
disruptor.handleEventsWith(new LongEventHandler());
// 可提供多个：disruptor.handleEventsWith(h1, h2, h3);
```

| 要素 | 原文表述 | 说明 |
|---|---|---|
| 创建 | **创建 Disruptor** | `new Disruptor<>(...)` |
| 参数 | **上述定义** | `EventFactory` + 容量 + 线程工厂 |
| 连接 handler | **连接 consumer 的 handler** | `handleEventsWith(...)` |
| 多个 consumer | **可以提供多个 consumer 去处理 producer 产生的 data** | 传多个 handler 即可（**本文示例只提供了一个**） |

**容量为什么通常是 2 的幂**（补充）：

| 原因 | 说明 |
|---|---|
| 快速取模 | `sequence & (size - 1)` 代替 `sequence % size`，**省一次除法** |
| 性能 | 位运算远快于取模（mechanical sympathy 的又一体现） |

> [!warning] 易错点
> **bufferSize 必须是 2 的幂**，否则新版 Disruptor 会抛 `IllegalArgumentException`。

#### 3.5 Starting the Disruptor

> [!note] 原文要点（原样保留）
> **启动 Disruptor。**

```java
// 补充：启动
RingBuffer<LongEvent> ringBuffer = disruptor.start();   // 启动并返回 RingBuffer
// 或 disruptor.start(); 之后 disruptor.getRingBuffer();
```

| 要点 | 说明 |
|---|---|
| 动作 | **`disruptor.start()`** |
| 返回 | **`RingBuffer`** 实例（后续发布事件要用它） |
| 含义 | 启动消费者线程、完成 ring buffer 的预分配 |

> [!warning] 易错点
> **必须先 `start()` 再发布**；未启动时发布事件会抛异常或事件无人消费。

#### 3.6 Producing and Publishing Events

> [!note] 原文要点（原样保留）
> **Producing and Publishing Events**（代码在抽取中丢失）

```java
// 补充：发布事件（底层 API 两步式）
RingBuffer<LongEvent> ringBuffer = disruptor.getRingBuffer();

long sequence = ringBuffer.next();          // ① 申请下一个可用 slot（无锁）
try {
    LongEvent event = ringBuffer.get(sequence);   // ② 取出预分配的对象
    event.setValue(12345L);                        // ③ 填充数据
} finally {
    ringBuffer.publish(sequence);                  // ④ 发布（消费者此刻才可见）
}
```

```java
// 补充：更简洁的写法（lambda）
disruptor.publishEvent((event, sequence) -> event.setValue(12345L));
```

| 步骤 | 说明 |
|---|---|
| ① `next()` | **申请**下一个序号（**无锁**：读消费者序列 + CAS 推进生产者序列） |
| ② `get(sequence)` | 拿到该 slot 上**预分配好的对象** |
| ③ 填充 | 写入业务数据（**不 new 对象**） |
| ④ `publish(sequence)` | **发布**——更新序列屏障，消费者可见 |

> [!warning] 易错点（发布的两阶段语义）
> **`publish()` 之前消费者看不到数据**——`next()` 只是占位。
> 因此 `publish` 必须放在 **`finally`** 里：否则中途抛异常会导致**序列永久占用**，消费者被卡住（**整个系统静默停摆**）。
> 这是 Disruptor 使用中最危险的错误。

> [!question] 自测
> 1. Disruptor 解决什么问题？由谁开发？
> 2. mechanical sympathy 的定义？CPU 缓存查找顺序与耗时趋势？
> 3. 环形数组相比队列的三个优势？
> 4. 事件是"竞争消费"还是"广播"？
> 5. 什么是依赖关系图？
> 6. 序列计数器的读写权限规则？如何实现无锁？
> 7. `EventFactory` 的作用？为什么这样设计？
> 8. 容量为什么是 2 的幂？
> 9. 发布事件的两步是什么？为什么 `publish` 要放 finally？
> 10. 事件对象能否被消费端长期持有？

---

### 补充 A 核心 API 速查表

> [!note] 补充
> 语料未给出完整 API，此处为复习用结构化补全。

| API | 作用 |
|---|---|
| `new Disruptor<>(eventFactory, ringBufferSize, threadFactory)` | 构造 |
| `disruptor.handleEventsWith(handler...)` | 注册**并行**消费者 |
| `.then(handler...)` | 注册**后继**消费者（依赖前者完成） |
| `disruptor.start()` | 启动，返回 `RingBuffer` |
| `disruptor.getRingBuffer()` | 取 ring buffer |
| `disruptor.publishEvent(EventTranslator)` | 简洁发布 |
| `disruptor.shutdown()` | 停止（可带超时） |
| `ringBuffer.next()` | **申请**下一个序号 |
| `ringBuffer.get(sequence)` | 取预分配对象 |
| `ringBuffer.publish(sequence)` | **发布**（消费者可见） |
| `EventHandler<T>#onEvent(event, sequence, endOfBatch)` | 消费者回调 |
| `WorkHandler<T>#onEvent(event)` | 竞争消费模式回调 |
| `EventFactory<T>#newInstance()` | **预分配**事件对象 |
| `SequenceBarrier` | 序列屏障（底层等待策略） |

**等待策略（WaitStrategy）**（补充）：

| 策略 | 特点 | 适用 |
|---|---|---|
| `BlockingWaitStrategy` | 用锁+条件变量，**最省 CPU** | 吞吐优先、延迟不敏感 |
| `BusySpinWaitStrategy` | **忙等自旋**，延迟最低 | **极致低延迟**（会吃满一个核） |
| `YieldingWaitStrategy` | 自旋 + `yield` | 低延迟且允许多线程 |
| `SleepingWaitStrategy` | 自旋 → yield → sleep | 折中，对生产者影响小 |
| `TimeoutBlockingWaitStrategy` | 带超时的阻塞 | 需要超时退出 |

```java
// 补充：指定等待策略
Disruptor<LongEvent> disruptor = new Disruptor<>(
        factory, 1024, DaemonThreadFactory.INSTANCE,
        ProducerType.SINGLE,                 // 单生产者（更快）；MULTI 为多生产者
        new BusySpinWaitStrategy());         // 极致低延迟
```

---

### 补充 B 无锁协调的完整机制

> [!note] 补充
> 展开 2.3 ③ 的"序列计数器"机制。

| 参与者 | 自己写的序列 | 需要读谁的 |
|---|---|---|
| **生产者** | 当前已写到的位置 | **所有消费者**（取最小值，确认不会覆盖未消费数据） |
| **消费者** | 当前已消费到的位置 | **生产者**（确认有新数据可读）+ **前驱消费者**（依赖图） |

```mermaid
flowchart TD
    A["生产者 next()"] --> B{"最慢消费者<br/>已消费到 N-1 ?"}
    B -->|否| C["等待（背压）"]
    B -->|是| D["写入 slot N"]
    D --> E["publish(N)<br/>推进生产者序列"]
    E --> F["消费者读到 N 可用"]
    F --> G["消费者处理完<br/>推进自己的序列"]
```

> [!note] 核心结论
> **锁被"读序列 + CAS"取代**：没有任何一方需要阻塞另一方；只有在**追尾**（生产者绕圈追上最慢消费者）时才等待——这就是**背压**。
> 这也是为什么 Disruptor 在低延迟场景能吊 blocking queue：**常态下完全无锁、无系统调用、无上下文切换**。

**伪共享的消除**（2.1 的落地）：

| 问题 | 对策 |
|---|---|
| 多个序列变量挤在同一缓存行 → 一个更新导致其他核的缓存行失效 | **缓存行填充（padding）**：Disruptor 的 `Sequence` 对象在字段前后填充无用字节，独占 64 字节缓存行 |

> [!warning] 易错点
> 消费者**处理过慢 → 生产者追尾 → 整体吞吐被最慢者限制**。
> 排查 Disruptor 性能问题，第一件事是**找最慢的 consumer**（它就是瓶颈）。

---

### 补充 C 与同类并发结构对比

> [!note] 补充
> 语料未涉及对比，此处为选型复习补全。

| 结构 | 是否有锁 | GC | 多消费者语义 | 适用 |
|---|---|---|---|---|
| **Disruptor** | **无锁（CAS）** | **零 GC**（预分配） | **广播**（或 WorkPool 竞争） | **极致低延迟、高吞吐** |
| `ArrayBlockingQueue` | **有锁** | 有（节点） | **竞争消费** | 通用、简单 |
| `LinkedBlockingQueue` | 有锁（双锁） | **有**（每个节点 new） | 竞争消费 | 通用 |
| `ConcurrentLinkedQueue` | 无锁 | **有**（节点） | 竞争消费 | 无界、高吞吐但 GC 大 |
| `SynchronousQueue` | 有锁/CAS | 无 | 直接移交 | 线程池任务传递 |
| Kafka（跨进程） | — | — | 消费者组 | 分布式、持久化 |

**选型结论**：

1. **需要极致低延迟**（金融交易、行情、高频日志）→ **Disruptor**。
2. 普通生产者-消费者、要简单可靠 → **`BlockingQueue`**（JDK 自带，够了）。
3. 需要跨进程、持久化、重放 → **Kafka**。
4. 只做异步日志 → 直接上 **Log4j2 的 AsyncAppender**（内部就是 Disruptor），不必自己用。

> [!warning] Disruptor 的适用边界
> 它**只在"单机、极高吞吐、延迟敏感"场景才有明显优势**。
> 普通业务系统（每秒几千请求）用 `BlockingQueue` 完全够，引入 Disruptor 反而增加复杂度（**预分配、事件复用、publish 语义**都有学习成本与踩坑风险）。

> [!info] 记忆锚点
> 建议自己画一张"Disruptor 三要素图"：
> `环形数组（定长、2 的幂、预分配）` + `序列计数器（只写自己、读别人、无锁协调）` + `依赖关系图（广播 + .then 编排）`。
> 核心结论：**Disruptor 的快来自三个"不"——不抢锁、不 new 对象、不让数据离开缓存。而它的代价是定长缓冲带来的背压，以及 publish 语义的严格要求。**

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. Disruptor 的目标场景？出自哪家公司？
> 2. 性能优化的根本思路是什么？
> 3. mechanical sympathy 的定义？
> 4. CPU 缓存的查找顺序？耗时如何变化？
> 5. Disruptor 践行 mechanical sympathy 的三个具体做法？
> 6. 环形数组的结构与"指针指向下一个可用 slot"的含义？
> 7. 相对 `ArrayBlockingQueue` 的三个优势？
> 8. 事件是广播还是竞争消费？
> 9. 为什么需要依赖关系图？如何表达？
> 10. **序列计数器"只写自己、可读他人"的规则？如何做到无锁？**
> 11. 生产者何时必须等待？这叫什么？
> 12. `EventFactory` 的作用与设计目的？
> 13. 事件对象能否长期持有？为什么？
> 14. 容量为什么要求是 2 的幂？
> 15. 消费回调的三个参数分别是什么？`endOfBatch` 的用途？
> 16. 发布事件的四步？**为什么 `publish` 必须在 finally 里？**
> 17. 忘记 `publish` 会导致什么后果？
> 18. 常见 `WaitStrategy` 及适用场景？
> 19. 排查 Disruptor 性能问题的第一件事是什么？
> 20. 什么场景不该用 Disruptor？

## 相关笔记

- **Disruptor**
- **并发编程**
- **无锁编程**
- **CAS**
- **环形缓冲**
- **伪共享**
- **CPU缓存**
- **背压**
- **生产者消费者**
- **低延迟**
- **BlockingQueue**
- **内存屏障**

