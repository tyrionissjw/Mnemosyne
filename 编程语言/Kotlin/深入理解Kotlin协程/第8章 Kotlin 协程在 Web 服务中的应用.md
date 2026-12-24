---
title: "第8章 Kotlin 协程在 Web 服务中的应用"
source: "深入理解Kotlin协程 (霍丙乾) (z-library.sk, 1lib.sk, z-lib.sk).pdf"
book: "深入理解Kotlin协程"
author: "霍丙乾"
tags:
  - 编程语言
  - Kotlin
  - 协程
  - 并发
  - 复习笔记
date: 2026-10-03
type: review-note
pages: "195-212"
status: 精读完成
rating: 核心必复习
source_chars: 17700
---

# 第8章 Kotlin 协程在 Web 服务中的应用

> [!abstract] 全章主线（一句话：协程的价值在于「异步的里子 + 同步的面子」）
> 本章回答一个问题：**Web 服务要扛住大量并发，线程模型怎么演进，协程插在哪一环？**
> 1. **8.1 服务模型** —— 从**阻塞 I/O（BIO）**出发：I/O 期间数据搬运由 [[DMA]] 完成、**CPU 几乎不参与**，但线程被 `read` 白白阻塞 → 线程利用率低；于是 JDK 1.4 引入 **NIO**，用 [[Selector]] 做 **I/O 多路复用**，一个阻塞的 `select` 复用多个 I/O 事件 → 线程数大幅下降；**事件驱动 + 异步 I/O** 的服务模型成型。JDK 1.7 又用 **NIO 2（AIO）** 的回调 API 简化写法，却带来 [[回调地狱]]。
> 2. **8.2 协程在多任务模型中的运用** —— 用 [[suspendCancellableCoroutine]] 把 NIO 2 的 `CompletionHandler` 回调批量转成 [[挂起函数]]（`connectAsync` / `readAsync`），**异步调用写起来像同步、异常还能用 `try...catch` 捕获**；同时冷静地辨析「协程 = 轻量级线程」这个流行说法：内存确实更省（协程几百字节 vs [[JVM]] 线程栈 64KB~1MB），但**二者能力域不同，脱离场景比"谁更轻"没有意义**；协程也不是"线程框架"，它更像 RxJava 那样的**异步框架**。
> 3. **8.3 常见 Web 应用框架的协程扩展** —— [[Spring]] WebFlux（注解 / `coRouter` 函数式 / [[R2DBC]] 异步数据库）、[[Vert]] `.x`（`CoroutineVerticle` + 事件循环调度器 + `xxxAwait` 扩展）、[[Ktor]]（Client / Server / 自研的 **CIO 协程 I/O 引擎**）三家逐个落地。
>
> **一句话记忆**：NIO 解决了「线程不够用」，回调把代码写乱了，**协程把回调重新捋直**——它是异步 I/O 时代的**语法层补丁**，不是线程替代品。

> [!tip] 复习路线建议
> - 先默画这条链路：**BIO 阻塞 → NIO Selector 多路复用 → 事件驱动模型 → 回调 → 协程**，能画出每一环"解决了上一环的什么问题"，本章就过关了。
> - 代码清单 8-2（NIO Selector）和 8-19 / 8-20（CIO 版 `SelectorManager.select` / `connect`）**对照着看**：同一件事，一个是阻塞循环，一个是挂起函数，这是本章最精华的对照。
> - 8.2.2 的「轻量级线程」辨析和「协程是不是线程框架」是**面试高频陷阱题**，务必能说出作者的论证链（内存开销 → 能力域不同 → 与 RxJava 类比 → 线程框架的严格定义）。
> - 版本信息要留个印象：本章写作时 Spring Boot `2.2.2.RELEASE`、Vert.x `3.8.5`、Ktor `1.2.6`，均为**当时的版本**，生产环境请以官方最新为准。

---

## 本章结构概览

| 小节 | 标题 | 页码 | 核心问题 |
|---|---|---|---|
| 8.1 | 服务模型 | p195 | 为什么阻塞 I/O 会浪费线程？NIO 怎么解决？ |
| 8.1 | 阻塞 I/O / 多线程服务模型 / 事件驱动与异步 I/O | p195-198 | BIO、NIO、NIO 2 三代 API 的差异？ |
| 8.2 | 协程在多任务模型中的运用 | p198 | 协程在多任务模型里到底扮演什么角色？ |
| 8.2.1 | 协程与异步 I/O | p199 | 回调 API 怎么转成挂起函数？ |
| 8.2.2 | 协程与"轻量级线程" | p200-201 | 协程真的比线程轻吗？协程是线程框架吗？ |
| 8.3 | 常见 Web 应用框架的协程扩展 | p201 | 主流框架怎么接协程？ |
| 8.3.1 | Spring 的响应式支持 | p201-204 | WebFlux 注解式 / 函数式 / R2DBC 怎么用？ |
| 8.3.2 | Vert.x | p204-207 | `CoroutineVerticle` 与事件循环调度器？ |
| 8.3.3 | Ktor | p207-211 | Ktor Client / Server / CIO 引擎？ |
| 8.4 | 本章小结 | p211 | 全章结论 |

---

## 正文

### 第 8 章 Kotlin 协程在 Web 服务中的应用（p195）

> [!warning] 语料起点说明（务必知悉）
> 语料从 **p195 正文中间**开始（首句为"……让服务的程序有运行的机会。运行的过程中不一定都需要 CPU 参与"），因此 **8.1 的开头部分（含"多线程服务模型"这一目的大部分论述，以及 8.1 下各子目的原始编号）位于 p194 及之前，不在本次语料范围内**。
> 本笔记按派单给出的三个主题（阻塞 I/O、多线程服务模型、事件驱动与异步 I/O）分列标题，**子目编号为派单主题名，非原书编号**；p194 及之前缺失内容不做补写。

> [!note] 全章的坐标：这一章是把前面七章的协程机制放到**真实工程场景**里检验
> 前七章讲的是"协程怎么实现"，第 8 章讲的是"协程在服务端为什么值钱"——**论据是 I/O 密集场景下线程利用率**，落点是三个主流 Web 框架的接入方式。

#### 8.1 服务模型（p195）

> [!abstract] 本节主线
> 服务模型演进的**驱动力只有一个**：**I/O 期间 CPU 是闲的，但线程被占着**。三代 API 依次是：
> **BIO（阻塞）→ NIO（多路复用，JDK 1.4）→ NIO 2 / AIO（异步回调，JDK 1.7）**，复杂度依次下降、能力依次增强，但**回调写法直到协程出现才真正被"捋直"**。

##### 阻塞 I/O（p195）

**核心事实链条**（1→2→3）：

1. 程序运行**不一定都需要 CPU 参与**——I/O 操作时，数据读写过程由 **DMA（Direct Memory Access）** 完成，整个过程中 **CPU 消耗较少**。
2. 具体到实际程序：读写文件、Socket 时，如果使用**经典的 Java I/O**，程序会**同步阻塞**地执行（代码清单 8-1）。
3. `read` 调用**阻塞当前线程直到数据读取完毕**；这期间实际执行者是 DMA、CPU 不参与，读完之后再通过 CPU 调度该线程继续执行 → **I/O 期间被阻塞的线程实际被白白浪费，线程利用率不够高**。

```kotlin
代码清单8-1  阻塞地读取I/O数据
val byteArray = ByteArray(128)
val length = getinputStream().read(byteArray)
```

> [!info] 建议复习原书图表：第 195 页 - 图 8-3「阻塞式的数据读取流程」
> 核心结论：图中 `read socket` → `return data` → `process data` 三步串在**同一条线程时间线**上，`read` 之后线程**完全空转等待**——**阻塞成本不在 CPU 上，而在"线程这个资源被占着不能用"**。这是整章论证的起点。

> [!note] 关键考点：BIO 的命名
> 经典 I/O 是阻塞的，因此被称为 **Blocking I/O，即 BIO**；JDK 1.4 新增的 NIO 原名 **New I/O**，因"现在看来已经不新了"，开发者习惯按**实际效果**称它为 **Non-Blocking I/O**。

##### 多线程服务模型（p195）

> [!note] 本节要点（语料承接段）
> p195 首句是承接上文的结论式表述："……**让服务的程序有运行的机会**。运行的过程中不一定都需要 CPU 参与"。结合上下文可还原的论证是：
>
> | 维度 | 多线程（一请求一线程）模型 |
> |---|---|
> | 出发点 | 用**多线程**让多个服务程序**都有运行的机会**，提高并发 |
> | 失效点 | 遇到 I/O 时线程**阻塞空等**（DMA 在干活，CPU 闲，线程却被占） |
> | 后果 | **线程数量被迫随并发数线性增长**，而每个 [[JVM]] 线程都要预留调用栈（见 8.2.2 表 8-1：64 KB~1024 KB） |
> | 结论 | 线程成为**稀缺资源**，光靠加线程解决不了 I/O 密集型并发 |
>
> **核心矛盾**：**CPU 不是瓶颈，线程数才是瓶颈**——所以出路不是"更多线程"，而是"**别让线程在 I/O 上空等**"。

> [!warning] 语料缺失标注
> "多线程服务模型"这一目的**完整论述（含原文可能的图示与编号）位于 p194 或更早，本次语料未包含**，上表为基于 p195 承接句与 8.1 后续论述的**归纳，非原文照搬**，不做补写。

##### 事件驱动与异步 I/O（p196-198）

**NIO 的核心机制**：在调用 `read` **之前**先通过 NIO 提供的 **`Selector`**（注意：**不是协程的 `select`**）注册 I/O 事件；等到数据就绪时程序收到**读事件**，再调用 `read` **就不再阻塞**。

> [!info] 建议复习原书图表：第 197 页 - 图 8-4「I/O 多路复用」
> 核心结论：**一个线程 + 一个 Selector 同时照看多个 Channel**（图中体现为多个 `register OP_READ` 汇聚到一个循环），**用一次阻塞的 `select` 换掉 N 次阻塞的 `read`**——这是"多路复用"四个字的全部含义。

```kotlin
代码清单8-2  使用NIO读取网络数据
val selector = Selector.open()
val serverAddress = InetSocketAddress(SERVER_HOST, SERVER_PORT)
ServerSocketChannel.open().use { serverChannel ->
    serverChannel.bind(serverAddress)
    serverChannel.configureBlocking(false)
    serverChannel.register(selector, serverChannel.validOps(), null)
    while (true) {
        selector.select()
        selector.selectedKeys().let { keys ->
            keys.forEach { selectionKey ->
                when {
                    selectionKey.isAcceptable -> {
                        val clientChannel = serverChannel.accept()
                        clientChannel.configureBlocking(false)
                        clientChannel.register(
                            selector,
                            SelectionKey.DP_READ
                        )
                    }
                    selectionKey.isReadable -> {
                        val clientChannel =
                            selectionKey.channel() as SocketChannel
                        val buffer = ByteBuffer.allocate(256)
                        val length = clientChannel.read(buffer)
                    }
                }
            }
        }
        keys.clear()
    }
}
```

**代码清单 8-2 逐步拆解**：

| 步骤 | 调用 | 作用 |
|---|---|---|
| 1 | `Selector.open()` | 创建 **[[Selector]]**（多路复用器） |
| 2 | `serverChannel.bind(serverAddress)` | 绑定指定端口，**监听客户端接入** |
| 3 | `configureBlocking(false)` | 把当前 API 设为**非阻塞模式**（原文 OCR 作"非阻塞的栈式"，应为"非阻塞的模式"） |
| 4 | `register(selector, validOps(), null)` | **注册事件**；注册的事件类型由 `validOps()` 给出，对 `ServerSocketChannel` 而言就是 **`OP_ACCEPT`** |
| 5 | `selector.select()` | **阻塞**当前线程，**直到有已注册的事件到达** |
| 6 | 遍历 `selectedKeys()` | 按 `isAcceptable` / `isReadable` 分支处理 |
| 7 | `accept()` 拿到 `clientChannel` | 有新客户端接入（`OP_ACCEPT` 到达） |
| 8 | `clientChannel` 同样设非阻塞 + 注册 `OP_READ` | 后续读事件到达时 `read` **不再阻塞**（数据已部分或全部到达本地） |

> [!warning] 常见疑问：`select` 不也是阻塞吗？——作者的原话答案
> **是的，`select` 仍然阻塞。** 但关键区别在于：
>
> | | BIO（阻塞 I/O） | NIO（多路复用） |
> |---|---|---|
> | 阻塞位置 | **每一次 `read`** | **只有 `select`** |
> | 每 I/O 事件占用线程 | 1 个 I/O 事件阻塞 1 个线程 | **一个 `select` 复用多个 I/O 事件** |
> | 线程需求 | 随并发线性增长 | **可大幅度减少** |
> | 完全无阻塞的可选方案 | — | 调用 **`selectNow()`**：**立即返回就绪事件个数**，在适当的时机重复调用 |
>
> **结论**：不论有多少用户，I/O 操作本身都**基本不会阻塞线程**，对线程数量的需求大幅减少，**线程利用率才有机会提升**。

**基于事件驱动 + 异步 I/O 的服务器模型**（由上述机制自然推出）：

1. 只需**很少的线程**专门处理 **I/O 事件**；
2. 再分配**相对较少的线程**处理用户请求中的**非 I/O 计算**；
3. 某请求处理中遇到 I/O → **转入专门的 I/O 线程**处理，**承载用户请求的线程立即释放**去处理其他用户的非阻塞计算任务；
4. 效果：在某些特定场景下，相比以往的多任务模型**有较大的性能提升**。

> [!warning] NIO 的现实代价（作者明确提醒）
> **基于 NIO 编写程序的复杂度太高。** 多数情况下**不应该直接使用 NIO API 编写应用**，而应使用基于 NIO 进一步封装的框架：
>
> | 框架 | 官网（原文） |
> |---|---|
> | **Apache MINA** | `https://mina.apache.org/` |
> | **[[Netty]]** | `https://netly.io/`（原文如此，实际官网为 `https://netty.io/`，疑为 OCR 丢字/笔误，**显式标注**） |
>
> 另外：**[[Vert]] `.x`、[[Ktor]] 的 CIO、[[Spring]] WebFlux（底层 Netty）本质上都属于这一层封装**。

**NIO 2（JDK 1.7，又称 AIO）**：通过提供**回调**进一步简化非阻塞 I/O 程序的编写。命名上，NIO 2 的类名前面都增加了 **`Asynchronous`**（如 `AsynchronousSocketChannel`）。

```kotlin
代码清单8-3  使用NIO2读取网络数据
AsynchronousSocketChannel.open().let { serverChannel ->
    serverChannel.connect(serverAddress, null,
        object : CompletionHandler<Void, Any?> {
            override fun completed(result: Void?, attachment: Any?) {
                val buffer = ByteBuffer.allocate(128)
                serverChannel.read(buffer, null,
                    object : CompletionHandler<Int, Any?> {
                        override fun completed(length: Int, attachment: Any?) {
                        }
                        override fun failed(exc: Throwable, attachment: Any?) {
                            println("Read error: $exc")
                        }
                    })
            }
            override fun failed(exc: Throwable, attachment: Any?) {
                println("Failed to connect to $SERVER_HOST: $SERVER_PORT.")
            }
        })
}
```

**回调版本 API 多出的两个参数**（必背）：

| 参数 | 说明 |
|---|---|
| **`attachment`** | 由**调用者自行指定**，回调时作为回调函数的**第二个参数**传入；示例中传 `null` 表示忽略 |
| **`handler`** | 类型为 **`CompletionHandler`**，有**两个泛型参数**：① 对应 API 的**同步版本返回值类型**（`read` 同步版返回 `Int` 类型的 `length`，故此处为 `Int`）；② **`attachment` 的类型** |

`CompletionHandler` 有两个回调：**`completed`**（成功）与 **`failed`**（失败）。

> [!warning] NIO 2 只是"离习惯更近了一步"，问题没解决
> 原文评价：NIO 2 的 API"总算是离我们的习惯更近了一步，不过**它同样难用**，我们甚至能够**轻易地想到回调地狱的产生**"。
> ——这就是 8.2 的入场理由。

#### 8.2 协程在多任务模型中的运用（p198）

> [!abstract] 本节主线
> **要想提高资源利用率，就要引入异步程序；而引入异步程序又会增加程序设计复杂度。**
> 如果有一门技术能令程序**同时实现「同步的形式」和「异步的效果」**，上述问题都将不是问题——**这门技术就是 [[协程]]**。

> [!note] 关键结论（全章题眼）
> 协程的价值公式：**同步的写法 + 异步的执行 = 既不浪费线程，又不折磨人**。

##### 8.2.1 协程与异步 I/O（p199）

**做法**：以"丰富的回调转协程的经验"，用 [[suspendCancellableCoroutine]] 把 NIO 2 的 `CompletionHandler` 回调包成 [[挂起函数]]。

```kotlin
代码清单8-4  NIO 2的回调API转协程
suspend fun AsynchronousSocketChannel.connectAsync(remote: SocketAddress) =
    suspendCancellableCoroutine<Unit> { continuation ->
        connect(remote, continuation,
            object : CompletionHandler<Void, Continuation<Unit>> {
                override fun completed(
                    result: Void?,
                    attachment: Continuation<Unit>?
                ) {
                    continuation.resume(Unit)
                }
                override fun failed(
                    exc: Throwable,
                    attachment: Continuation<Unit>?
                ) {
                    continuation.resumeWithException(exc)
                }
            })
        continuation.invokeOnCancel lation { close() }
    }
suspend fun AsynchronousSocketChanne1.readAsync(buffer: ByteBuffer) = ...
```

**代码清单 8-4 的三个关键动作**：

| 动作 | 代码 | 含义 |
|---|---|---|
| 桥接 | `suspendCancellableCoroutine<Unit> { continuation -> ... }` | 拿到 [[Continuation]]，把回调 API 挂到它上面 |
| 成功/失败 | `continuation.resume(Unit)` / `continuation.resumeWithException(exc)` | 回调的 `completed` / `failed` 分别对应**恢复**与**抛异常** |
| 取消 | `continuation.invokeOnCancellation { close() }` | 协程被取消时**关闭 channel**，避免资源泄漏 |

> [!info] 建议复习原书图表/代码：第 199 页 - 代码清单 8-5「使用协程版的 NIO 2 读取网络数据」
> 核心结论：改造后**异步逻辑被完全"捋直"**——`connectAsync` → `readAsync` 顺序书写，**没有嵌套回调**；并且**异步调用产生的异常可以直接通过 `try...catch` 捕获**（示例用 `runCatching` 只是把正常/异常结果整理进 `Result`）。**这就是"同步的形式 + 异步的效果"的实证。**

```kotlin
代码清单8-5  使用协程版的NIO2读取网络数据
AsynchronousSocketChannel.open().use { serverChannel ->
    runCatching {
        serverChannel.connectAsync(serverAddress)
        println("Connected to $SERVER_HOST: $SERVER_PORT...")
        val buffer = ByteBuffer.allocate(128)
        serverChannel.readAsync(buffer)
        buffer.flip()
        println("receiving: ${CHARSET.decode(buffer)}")
    }.onFailure {
        println("Error: $it")
    }
}
```

> [!note] 记忆点
> 原文金句：**"协程就是为了异步而生，一切异步问题在协程面前都变得不再复杂。"**
> 三个可直接复用的收益：① 回调→顺序书写；② 异常可用 `try...catch` / `runCatching`；③ `.use { }` 自动关闭资源，与 [[结构化并发]] 的取消链路天然契合。

##### 8.2.2 协程与"轻量级线程"（p200-201）

**争议起点**：Kotlin 官方曾用"**创建 10 万个协程** vs **创建 10 万个线程**"的例子说明协程"更轻量"，但作者认为**这个例子不足以充分证明**。

> [!note] 作者的分层结论（三层递进，务必按序复述）
> 1. **不否认内存优势**：协程内存开销**大约几百字节**，远小于 [[JVM]] 上线程的内存开销（表 8-1：64 KB~1024 KB）。
> 2. **但比较本身有问题**：协程和线程**能够提供的能力不同**，脱离场景简单说"谁更轻量"**难以令人信服**。
> 3. **真正的可比场景是"多任务承载能力"**：用一个协程承载一个任务/用户请求，自然比线程省资源——体现在**内存占用**和 **CPU 上下文切换次数减少**带来的**资源利用率提升**；**但对 I/O 密集型程序，要发挥这种优势还必须有异步 I/O 的支持**。

> [!info] 建议复习原书图表：第 200 页 - 表 8-1「默认线程调用栈大小」
> 核心结论：**线程栈的默认尺寸按平台从 64 KB 一路到 1024 KB**（Windows IA32 最小 64 KB，Linux IA64 最大 1 MB），**"10 万线程"在物理上就不成立**，而**协程几百字节**的量级使之成为可能——**差距是 2~3 个数量级**。

**表 8-1 默认线程调用栈大小（原书数据，逐条保留）**：

| 平台 | 默认值 |
|---|---|
| Windows IA32 | **64 KB** |
| Linux IA32 | **128 KB** |
| Windows x86_64 | **128 KB** |
| Linux x86_64 | **256 KB** |
| Windows IA64 | **320 KB** |
| Linux IA64 | **1024 KB** |
| Solaris Sparc | **512 KB** |

**协程 vs 线程：能力域对照（本节最该记住的表）**：

| 维度 | 协程 | 线程 |
|---|---|---|
| 内存开销 | **约几百字节** | 调用栈 **64 KB~1024 KB**（表 8-1） |
| 承载单位 | 一个任务 / 一个用户请求 | 一个任务 / 一个用户请求 |
| 调度 | 用户态，由 [[Dispatchers]] / 框架调度 | 操作系统内核调度 |
| 上下文切换 | **次数少**（用户态切换，成本低） | 内核态切换，成本相对高 |
| 最重要的应用场景 | **程序异步逻辑的同步化** | **专注解决并发问题**，合理创建可**充分利用 CPU 多核多处理器** |
| 发挥优势的前提 | **I/O 密集型 + 异步 I/O 支持** | — |

> [!warning] 易错点：别把"更轻"当成"更强"
> 协程省的是**内存与切换开销**，**并不提供并行计算能力**；要吃满多核，仍然要靠**线程**。
> 一句话：**协程负责"别让线程空等"，线程负责"把多核用满"**。

**延伸辨析：协程是不是"线程框架"？**

| 观点 / 论据 | 内容 |
|---|---|
| 流行观点 | "Kotlin 协程是线程框架" |
| 持有者的理由 | 协程**运行在线程之上**，并**提供了线程切换的能力** |
| 作者的类比 | 这个论点**非常适合与 [[RxJava]] 类比**：RxJava **也提供线程切换功能，但那只是它功能中的冰山一角** |
| RxJava 官方自我介绍（原文照录） | "Reactive Extensions for the JVM — a library for composing asynchronous and event-based programs using observable sequences for the Java VM."（响应式编程在 Java 虚拟机上的实现，用**可观察的序列**来组合**异步调用与事件驱动**程序的 Java 框架） |
| 作者的判定 | 称 RxJava 为**"异步"框架**似乎更加贴切，**这同样适用于 Kotlin 协程** |
| "线程框架"的严格定义（作者自拟） | 目前**尚未查证到准确定义**，姑且按字面理解为：**以对线程特性的抽象和封装为核心功能的框架** |
| 谁更像线程框架？ | **Java 的线程 API** —— [[JVM]] 主流实现中，线程 API 实际上是对**内核线程 API 的封装**，为开发者构建多线程程序提供基础与便利 |

> [!question] 自测小问（本节）
> 1. "10 万协程 vs 10 万线程"这个官方例子，作者为什么认为**证明力不足**？
> 2. 协程省资源，具体省在哪**两项**上？发挥优势的**前提条件**是什么？
> 3. 为什么说协程更像 [[RxJava]] 那样的**异步框架**而不是线程框架？

#### 8.3 常见 Web 应用框架的协程扩展（p201）

> [!abstract] 本节主线
> 要把协程用于 Web 应用开发，**框架本身对协程的支持至关重要**。幸运的是，这些框架**多数已认识到协程的优势并积极提供了协程扩展**。
> 本节三家：**[[Spring]]（WebFlux）→ [[Vert]] `.x` → [[Ktor]]（官方自研）**，接入力度依次增强（Ktor 中"**协程就是核心功能**"）。

> [!note] 三框架横向对比（复习时先背这张表）
>
> | 对比项 | Spring WebFlux | Vert.x | Ktor |
> |---|---|---|---|
> | 出身 | Spring 官方（生态最庞大） | Eclipse 基金会（原 Node.js 风格） | **Kotlin 官方** |
> | 底层引擎 | **Netty**（默认） | 自有 **事件循环**（单线程 event loop，类似 Node.js） | 可插拔：**Netty / Jetty / Tomcat / CIO** |
> | 协程地位 | **外挂式支持**（响应式类型 + 协程扩展） | **外挂式支持**（`vertx-lang-kotlin-coroutines`） | **核心功能**（协程即底座） |
> | 接口定义风格 | 注解（`@GetMapping suspend fun`）+ 函数式（`router{}` / `coRouter{}`） | 函数式（`Router.router(vertx)` + `coroutineHandler`） | 函数式（`routing { get { ... } }`） |
> | 协程调度落点 | 响应式运行时 | **Vert.x 事件循环**（`context.dispatcher()`） | **Netty 事件循环** |
> | 异步数据库 | **[[R2DBC]]**（`ReactiveCrudRepository`） | `JDBCClient` + `xxxAwait` 扩展 | 自行集成 |
> | 本章写作时版本 | Spring Boot `2.2.2.RELEASE` | Vert.x `3.8.5` | Ktor `1.2.6` |

##### 8.3.1 Spring 的响应式支持（p201）

> [!note] 背景脉络（一句话记住为什么会有 WebFlux）
> **SSH（Struts + Spring + Hibernate）→ Struts 因配置烦琐、安全漏洞被冷落 → Spring MVC + Hibernate / MyBatis 成主流 → Spring 配置仍烦琐 → Spring Boot 自动管理组件与版本 → 但 Boot 默认栈是阻塞 I/O（Tomcat），协程发挥不了 → 改用 WebFlux。**

###### 1. 注解风格的 API（p201-202）

**默认（阻塞）栈**——只需一行依赖即可构建基于**阻塞 I/O** 的 Web 服务，服务器**默认为 Tomcat**：

```
org.springframework.boot:spring-boot-starter-web
```

> [!warning] 关键抉择：这行依赖一加，协程就"废"了
> 原文原话："**但在这种情况下，协程就无法发挥它的威力了**"，所以必须改为依赖 **WebFlux**：
>
> ```
> org.springframework.boot:spring-boot-starter-webflux
> ```
>
> 自动管理依赖版本的能力由 Spring 的**依赖管理插件**提供：
>
> ```groovy
> plugins {
>     id "org.springframework.boot" version "2.2.2.RELEASE"
>     id "io.spring.dependency-management" version "1.0.8.RELEASE"
> }
> ```
>
> **使用 WebFlux 构建的 Web 应用是基于 Netty 的**——[[Netty]] 是著名的 NIO 框架，提供丰富易用的**非阻塞 I/O** 特性，因此**所有 Web 接口都可以直接定义为挂起函数**。

```kotlin
代码清单8-6  注解风格的Web接口定义
@RestController
@RequestMapping("/rest/students")
class SimpleApi(val repository: StudentRepository) {
    @GetMapping("/")
    suspend fun listStudent() = repository.findAll().as Flow()
}
```

| 要点 | 说明 |
|---|---|
| `suspend fun` | 接口函数**直接声明为挂起函数**，由 WebFlux 的 Kotlin 扩展支持 |
| 返回值类型 | `listStudent` 的返回值就是 **`Flow<Student>`** |
| 想转成 `List` | 追加 `.toList()`：`repository.findAll().asFlow().toList()` |

> [!note] 结论
> 原文评价："**可见 WebFlux 对于 Kotlin 协程提供了内在的支持。**"

###### 2. 函数式风格的 API（p202-203）

WebFlux 提供**两套路由函数**：

| 路由函数 | 用于 |
|---|---|
| `router { }` | 使用**普通函数**实现业务逻辑 |
| **`coRouter { }`** | 使用**挂起函数**实现业务逻辑（协程版） |

```kotlin
代码清单8-7  使用路由函数定义Web接口
@Configuration
class SimpleRoute(val repository: StudentRepository) {
    @Bean
    fun studentsCoroutine() = coRouter {
        "/co-route/students".nest {
            GET("/") { request ->
                repository.findAll().asFlow().let {
                    ServerResponse.ok().bodyAndAwait(it)
                }
            }
        }
    }
}
```

> [!info] 建议复习原书图表/代码：第 202-203 页 - 代码清单 8-7
> 核心结论：`coRouter` 内部可以用 `ServerResponse.ok().**bodyAndAwait**(it)` 直接把 **[[Flow]] 作为响应体**——**`xxxAwait` 命名模式第一次出现**（后文 Vert.x 大量沿用），它意味着"这个操作是挂起的、不阻塞线程"。

> [!note] 趋势判断
> 原文：这种函数式方式"**现在也逐渐流行**"，后面要介绍的 **[[Ktor]]、[[Vert]] `.x` 也提供了这样的函数方式**来创建 Web 接口——**即"函数式 DSL 路由"是三家的共同走向**。

###### 3. 异步数据库访问（p203-204）

> [!warning] 痛点（这是响应式改造最容易翻车的一环）
> **经典的 JDBC 都是阻塞式 API**，它会成为我们使用**异步 I/O** 设计程序的**障碍**。
> 解法：**[[R2DBC]]**（`https://r2dbc.io/`）——一套**响应式的数据库 API**。

**接入步骤（1→2→3）**：

1. 添加依赖：
   ```
   org.springframework.boot.experimental:spring-boot-starter-data-r2dbc
   ```
2. 为了让 Spring 自动选择合适的版本，在 Gradle 中加：
   ```groovy
   dependencyManagement {
       imports {
           mavenBom(
               "org.springframework.boot.experimental:spring-boot-bom-r2dbc:0.1.0.M3"
           )
       }
   }
   ```
3. 创建 Repository 时**继承 `ReactiveCrudRepository`**（而不是以往的 `CrudRepository`）：

```kotlin
代码清单8-8  响应式的数据库API
interface StudentRepository: ReactiveCrudRepository<Student, Long> {
    @Query("select * from student where name= :name")
    fun findByName(name: String): Mono<Student>
}
```

**响应式类型 ↔ 协程 的互操作（必背对照表）**：

| 响应式类型 | 类比 [[RxJava]] | 与协程的转换 |
|---|---|---|
| **`Mono<Student>`** | 类似于 **`Single`** | ① 是 `Publisher` 的子接口，**可直接与 [[Flow]] 互相转换**；② 用 `awaitXXX` 扩展取值：`awaitSingle()`、`awaitFirst()`、`awaitFirstOrNull()` |
| **`Flux`** | 与 **`Flowable`** 如出一辙 | 转为 `Flow`（正如 `listStudent` 实现中的做法） |

```kotlin
代码清单8-9  使用响应式的数据库API实现Web接口
@GetMapping("/name/{name}")
suspend fun getByName(@PathVariable("name") name: String) =
    repository.findByName(name).awaitSingle()
```

| 取值扩展 | 语义 | 适用场景 |
|---|---|---|
| **`awaitSingle()`** | 取**唯一**值 | 设计上确定结果不重复（如示例中 `name` 唯一，故 `findByName` 返回 `Mono`） |
| **`awaitFirst()`** | 只取**第一个**值 | 结果有多个但只关心首个 |
| **`awaitFirstOrNull()`** | 取第一个；**一个值都没有时返回 `null`** | 可能为空的结果 |

> [!warning] 易错点
> 返回值"**不止一个**"时用 `Mono` **不合适**，应当使用 **`Flux`**；用错类型的后果是响应体语义与数据不匹配，而不是编译报错——**这是要靠设计约定兜住的坑**。

##### 8.3.2 Vert.x（p204）

> [!abstract] 本小节定位
> **Eclipse Vert.x**（`https://vertx.io/`）是一个**事件驱动的应用程序框架**，有**单线程的事件循环**处理用户请求，**高并发能力极度依赖非阻塞操作，这一点与 Node.js 非常类似**；也因此**提供了丰富的异步 API**。

###### 1. Vert.x 的常规用法介绍（p204-205）

```kotlin
代码清单8-10  常规的Web接口创建
class MainVerticle : AbstractVerticle() {
    override fun start(startFuture: Future<Void>) {
        val router = Router.router(vertx).apply {
            get("/Hello").handler { event ->
                event.response().end("Hello Vert.x ! ! !")
            }
        }
        vertx.createHttpServer()
            .requestHandler(router)
            .listen(8088) { result -> ... }
    }
}
```

| 概念 | 说明 |
|---|---|
| **Verticle** | 可根据业务需要**把相关业务内聚到一起**定义的单元；示例中定义了 `MainVerticle`，并在其 `start` 函数中**创建路由** |
| 入口类 | **`io.vertx.core.Launcher`** |
| 运行参数 | 运行时需通过参数**指定运行的 Verticle 实例**：`run com.bennyhuo.kotlin.coroutine.vertx.MainVerticle` |
| 效果 | 程序运行后**监听本机 8080 端口**，提供 `/Hello` 接口 |

> [!warning] 原文矛盾标注（不要替它圆过去）
> 代码清单 8-10 中调用的是 `.listen(8088)`，但紧随其后的正文写的是"程序运行起来之后就会**监听本机的 8080 端口**"。**端口号 8088 与 8080 前后不一致**，此处如实保留原文，未做统一。

###### 2. Vert.x 对协程的支持（p205-207）

**依赖**：在 Vert.x 必要依赖之外，再添加：

```
io.vertx:vertx-lang-kotlin:3.8.5
io.vertx:vertx-lang-kotlin-coroutines:3.8.5
```

> [!note] 两个依赖的分工
> 二者分别对应于 **Kotlin 语言的支持**（`vertx-lang-kotlin`）和 **Kotlin 协程的支持**（`vertx-lang-kotlin-coroutines`）。
> （原文此处 Kotlin 被 OCR 抽成 "Katlin"，属扫描识别错误，**如实标注，不改写原意**。）

**① 协程版 Verticle**：定义协程版本的 Verticle 需要**继承 `CoroutineVerticle`**，它的 `start` / `stop` 函数**都提供了可挂起的版本**。

```kotlin
代码清单8-11  创建协程版的Verticle
class MainCoroutineVerticle : CoroutineVerticle() {
    override suspend fun start() {
        ...
    }
}
```

**② 调度器**：可挂起的 `start` **会被调度到 Vert.x 的事件循环上执行**。若希望自己启动的协程也调度到该事件循环，指定调度器为 **`coroutineContext`**（它实际上是 `CoroutineVerticle` 的属性）。

```kotlin
代码清单8-12  基于Vert.x事件循环的协程上下文
abstract class CoroutineVerticle : Verticle, CoroutineScope {
    override val coroutineContext: CoroutineContext by lazy {
        context.dispatcher()
    }
}
```

> [!note] 关键机制（一句话）
> `CoroutineVerticle` **实现了 [[CoroutineScope]]**，其 `coroutineContext` 由 `context.dispatcher()` 惰性提供 → **在这个作用域内启动的协程天然跑在 Vert.x 事件循环上**，这就是 [[结构化并发]] 与框架事件循环对接的标准套路。

**③ 启动协程**：

```kotlin
代码清单8-13  在Vert.x中创建协程
class MainCoroutineVerticle : CoroutineVerticle() {
    override suspend fun start() {
        launch(coroutineContext) {
            ...
        }
    }
}
```

因为 `CoroutineVerticle` **本身已经集成了 Vert.x 的事件循环调度器**，所以也可以**省略调度器**直接写 `launch { ... }`。

**④ 协程版 API（`xxxAwait` 命名规律）**：

| 原异步 API | 协程扩展版 | 说明 |
|---|---|---|
| `listen(callback)` | **`listenAwait(...)`** | 挂起函数，调用时挂起，**等待服务启动之后再恢复执行** |
| `JDBCClient.getConnection` | **`getConnectionAwait`** | 回调转协程 |
| `execute` | **`executeAwait`** | 同上 |
| `queryWithParams` | **`queryWithParamsAwait`** | 同上 |

```kotlin
代码清单8-14  协程版本的服务启动函数
vertx.createHttpServer()
    .requestHandler(router)
    .listenAwait(config.getinteger("http.port", 8081))
```

> [!note] 命名规律（很好用）
> 这些扩展函数的命名**有章可循**，统一是 **`xxxAwait`** 的样式——**看到 `Await` 后缀就知道它是挂起函数**。

**⑤ 自定义协程路由函数**：仿照 Spring 的做法，添加一个**提供协程运行环境**的路由函数。

```kotlin
代码清单8-15  使用协程创建Web接口的路由函数实现
fun Route.coroutineHandler(fn: suspend (RoutingContext) -> Unit) {
    handler { ctx ->
        launch(coroutineContext) {
            try {
                fn(ctx)
            } catch (e: Exception) {
                ctx.fail(e)
            }
        }
    }
}
```

```kotlin
代码清单8-16  创建协程版的Web接口
val router = Router.router(vertx)
router.get("/id/:id").coroutineHand1.er { routingContext ->
    val id = routingContext.pathParara("id")
    val result = c1.ient.queryWithParamsAwait("...", json { array(id) })
    ...
}
```

> [!warning] 代码清单 8-15 的异常处理是**必考点**
> `try { fn(ctx) } catch (e: Exception) { ctx.fail(e) }` —— **协程内的异常必须显式接住并交给 `ctx.fail`**，否则异常会在 [[CoroutineScope]] 内传播而**无法映射成 HTTP 错误响应**。这是"框架 + 协程"集成时最常见的漏点。

> [!warning] OCR 识别错误标注（原样保留，不脑补）
> 代码清单 8-16 中 `coroutineHand1.er`（应为 `coroutineHandler`）、`pathParara`（应为 `pathParam`）、`c1.ient`（应为 `client`）、代码清单 8-2 中 `SelectionKey.DP_READ`（应为 `OP_READ`）、8-14 中 `getinteger`（应为 `getInteger`）、8-4 中 `invokeOnCancel lation`（应为 `invokeOnCancellation`）、8-1 中 `getinputStream`（应为 `getInputStream`）等，均为扫描 OCR 所致，**此处如实标注，未改写代码**。

> [!note] 本小节结论
> 原文："**Vert.x 通过事件驱动模型提供了极大的程序规模的可扩展性，伴随着事件驱动而产生的异步问题则在 Kotlin 协程的支持下有效地得到解决。**"

##### 8.3.3 Ktor（p207）

> [!abstract] 本小节定位
> 在 Kotlin 协程正式发布之后，**各大框架相继给出了自己的支持方案**；作为示范，**Kotlin 官方也推出了自己的异步框架 [[Ktor]]**。Ktor 可用来构建**客户端和服务端程序**；作为官方框架，**它自然不会存在对协程的支持问题——确切地讲，协程就是 Ktor 的核心功能**。

###### 1. Ktor Client（p207-209）

| 要点 | 说明 |
|---|---|
| 本质 | 基于**协程 API 封装的 HTTP 客户端组件** |
| 底层引擎 | **可配置**，包括 **Apache、CIO、Jetty** 等（图 8-5） |
| Android 上的引擎 | **Android**（基于原生 `HttpURLConnection` 实现）与 **OkHttp**（基于 OkHttp 框架实现） |
| 依赖（核心） | `io.ktor:ktor-client-core:1.2.6` |
| 依赖（OkHttp 引擎） | `io.ktor:ktor-client-okhttp:1.2.6` |
| 依赖（JSON / Gson） | `io.ktor:ktor-client-gson:1.2.6` |
| 其他 JSON 方案 | 也支持 **Jackson** 或 **Kotlinx.Serialization**，**替换相应依赖即可** |

> [!info] 建议复习原书图表：第 207 页 - 图 8-5「Ktor Client 在不同平台上支持的引擎」
> 核心结论：**同一套 Ktor Client API，在不同平台（JVM / Android / Native / Js）下可切换不同底层 HTTP 引擎**——这是 Ktor **多平台（KMP）** 设计的直接体现，也是它相对 Spring / Vert.x 的结构性优势。

```kotlin
代码清单8-17  为Ktor Client添加JSON支持
val client = HttpClient() {
    install(JsonFeature)
}
```

**发起请求（一行搞定）**：

```kotlin
// 默认引擎
val client = HttpClient()
// 指定 OkHttp 引擎
val client = HttpClient(OkHttp)

// 结果类型
data class GitUser(
    val login: String,
    val avatar_url: String,
    val location: String
)

// 一行代码完成请求发送
val user = client.get<GitUser>("https://api.github.com/users/bennyhuo")
```

| 要点 | 说明 |
|---|---|
| `get` 是**挂起函数** | 调用时**挂起**，请求结束后**恢复执行**并返回 `user` |
| `get` 同时指代 **HTTP GET** | 类似地，POST 请求函数名就是 **`post`** |
| 泛型参数 `GitUser` | **结果类型**；Ktor 据此通过**配置好的 JSON 序列化框架**完成**反序列化** |

> [!note] 本目结论
> 原文："**Ktor 的客户端组件通过对常见的 HTTP 引擎进行封装，并添加对协程的支持，将原本异步的 API 改造成基于协程的同步 API，使得 HTTP 请求的逻辑更加简洁。**"

###### 2. Ktor Server（p209-210）

| 要点 | 说明 |
|---|---|
| 内置引擎 | **Netty、Jetty、Tomcat、CIO**（图 8-6），**开发者也可自行定制** |
| 依赖（核心） | `io.ktor:ktor-server-core:1.2.6` |
| 依赖（Netty 引擎） | `io.ktor:ktor-server-netty:1.2.6` |

> [!info] 建议复习原书图表：第 209 页 - 图 8-6「Ktor Server 支持的引擎」
> 核心结论：**服务端与客户端共用"可插拔引擎"的设计**——业务代码只写 `routing { }` DSL，**底层换引擎不改业务代码**。

```kotlin
代码清单8-18  快速启动一个Ktor服务
embeddedServer(Netty, 8080) {
    routing {
        get("/HeHo ") {
            call.respond("Hello Ktor!!")
        }
    }
}.start(true)
```

| 要素 | 值 / 说明 |
|---|---|
| 引擎 | **Netty** |
| 端口 | **8080** |
| 路由 | `/Hello`（原文代码中 OCR 作 `/HeHo `，正文表述为 `/Hello`） |
| 响应 | `"Hello Ktor!!"` |
| 启动 | `embeddedServer(...).start(true)`，`true` 表示**阻塞等待** |

> [!note] 运行环境（这才是重点）
> 原文强调："**Ktor 服务如何编写不是我们的重点，我们更应该关注的是它的运行环境。**"
>
> | 问题 | 答案 |
> |---|---|
> | 路由处理函数跑在哪？ | **协程环境中**，其**调度器会将函数体调度到 Netty 的事件循环上** |
> | `call.respond` 是什么？ | **挂起函数** |
> | 它的"兄弟函数" | `call.respondFile`、`call.respondBytes` 等 |
> | 意义 | 这些**耗时的异步调用流程通过协程支持可以同步使用，却又不阻塞主调用流程**，**大大降低了异步应用的设计复杂度** |

> [!tip] 生产环境提示（原文夹注）
> "生产环境中**推荐通过配置文件配置 Ktor 服务**，示例中**硬编码**的方式更适合学习研究。"

###### 3. 基于协程的 CIO（p210-211）

| 要点 | 说明 |
|---|---|
| 全称 | **CIO = Coroutine-based I/O**（**基于协程的 I/O**） |
| JVM 上实现 | **直接基于 NIO 实现** |
| 与 Netty 的关系 | 提供**功能上类似** Netty 的封装，但**封装思路各有千秋** |
| CIO 的做法 | 几乎是**基于 JDK 1.4 引进的 NIO 对 Socket 相关 API 做了一次量身定制**；该版 NIO **只对 Socket 提供非阻塞 I/O 支持**，CIO 中主要就是把 **`Socket`、`Selector` 等异步 API 改造成协程 API** |

**对照：NIO 的 `Selector` ↔ CIO 的 `SelectorManager`**：

```kotlin
代码清单8-19  CIO版的Selector
interfa:e SelectorManager {
    suspe1d fun select(selectable: Selectable, interest: Selectrnterest)
}
```

> [!note] 核心差异（一句话）
> **`SelectorManager` 提供的 `select` 是一个挂起函数**——调用时**挂起，直到 I/O 事件到达**；比起 NIO 中 `Selector` 的**同步阻塞循环**逻辑，**更易于理解也更方便使用**。

```kotlin
代码清单8-20  CIO版的Socket连接
internal suspend fun connect(target: SocketAddress): Socket {
    if (channel.connect(target)) return this
    wantConnect(true)
    selector.select(this, Selectinterest.CONNECT)
    wantConnect(false)
    return this
}
```

**执行流程（1→2→3）**：

1. `connect` 调用时，**网络连接请求发出**；
2. `selector.select` 通过 **NIO 机制**实现异步 I/O 事件的**等待并挂起**；
3. 结果：**既不会阻塞程序执行所在的线程，也不会因为使用了 NIO 而将程序搞得一团糟**——这让人"进一步见识了协程在解决**异步逻辑同步化**问题上的威力"。

> [!info] 建议复习原书图表/代码：第 210-211 页 - 代码清单 8-19 / 8-20
> 核心结论：**把"阻塞式事件循环"改写成"挂起函数"是协程封装异步 I/O 的通用范式**——对外是 `select()` / `connect()` 这种看起来会阻塞的同步签名，对内是**挂起 + 事件循环驱动**。这一范式同样适用于把任意回调/事件 API 协程化（回看 8.2.1 代码清单 8-4）。

> [!note] CIO 的现状与规划
> - **目前几乎没有关于 CIO 的文档**，CIO **仍然主要为 Ktor 生态服务**；
> - 但这**不排除将来 CIO 作为一个独立框架**为更多应用场景提供支撑；
> - 按 Ktor 版本规划，**后续将逐步提供 CIO 对 Native 的支持，并最终作为 Ktor Client 的默认引擎**。

> [!warning] 补充考点：文件（FileChannel）为什么没有非阻塞？
> 原文夹注：**JDK 1.4 推出的 NIO 中没有提供针对本地文件的 API `FileChannel` 的非阻塞调用**，原因**可能是部分操作系统不支持文件的非阻塞读写，例如 Linux**。
> 不过，**JDK 1.7 推出的 NIO 2（或称 AIO）中又提供了对文件的异步回调 API 的支持**。
> ——即：**网络 I/O 与文件 I/O 在非阻塞支持上并不对称**，设计异步程序时不要想当然。

#### 8.4 本章小结（p211）

> [!note] 原文小结（要点化重写）
> 1. 本章**探讨了 Web 服务在应对多任务并发时的模型演进过程**；
> 2. 着重分析了**基于事件驱动和异步 I/O 的多任务模型与协程的结合点**；
> 3. 介绍了 **[[JVM]] 上常见的 Web 服务框架对 Kotlin 协程的支持情况**；
> 4. 结论：不难发现，**在异步编程日益流行的形势下，协程有着更加广阔的应用场景和发挥空间**。

> [!warning] 语料尾页说明
> p212 为**第 9 章的扉页**（含乱码扫描残字与第 9 章标题起始），**不属于第 8 章内容**，已在笔记 2（第 9 章）中处理。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 为什么 I/O 期间"被阻塞的线程实际上被白白浪费了"？真正干活的是谁？（答：[[DMA]]，CPU 消耗较少）
> 2. BIO 与 NIO 的全称分别是什么？NIO 为什么又被叫做 Non-Blocking I/O？
> 3. `select()` 本身也是阻塞的，那 NIO 到底"省"在哪？（答：**一个 `select` 复用多个 I/O 事件**，而不是每个事件阻塞一个线程）
> 4. 想要**完全不阻塞**，NIO 提供了哪个函数？它的返回值是什么？（答：**`selectNow()`**，**立即返回就绪的事件个数**）
> 5. 代码清单 8-2 中，`configureBlocking(false)` 和 `register(selector, validOps(), null)` 各自的作用？`ServerSocketChannel` 的 `validOps()` 是哪个事件？
> 6. NIO 2 回调 API 比同步版多出的两个参数是什么？`CompletionHandler` 的两个泛型参数分别代表什么？
> 7. 用 [[suspendCancellableCoroutine]] 把回调转协程时，成功 / 失败 / 取消分别对应哪三个调用？
> 8. 协程版 NIO 2 写法（代码清单 8-5）相比回调版，最大的两个收益是什么？（答：顺序书写无嵌套；**异常可用 `try...catch` 捕获**）
> 9. 协程的内存开销大约是多少？[[JVM]] 线程栈默认 64 KB~1024 KB，最大的是哪个平台？（答：**Linux IA64，1024 KB**）
> 10. 作者为什么认为"10 万协程 vs 10 万线程"这个官方例子证明力不足？
> 11. 协程省资源具体体现在哪两项？发挥优势的前提是什么？（答：内存占用 + **CPU 上下文切换次数减少**；前提：**I/O 密集型 + 异步 I/O 支持**）
> 12. 协程和线程各自的"最重要的应用场景"分别是什么？
> 13. "协程是线程框架"这一观点，作者用什么类比反驳？RxJava 的官方自我介绍原文怎么说？
> 14. 按作者的定义，"线程框架"指什么？他举的更合适的例子是谁？
> 15. Spring Boot 默认依赖 `spring-boot-starter-web` 时服务器是什么？为什么它对协程不友好？换成什么？
> 16. WebFlux 构建的应用底层是什么框架？WebFlux 提供哪两套路由函数，分别用于什么？
> 17. `Mono` / `Flux` 分别类比 [[RxJava]] 的什么类型？取值扩展有哪三个，语义差异是什么？
> 18. 为什么经典 JDBC 会阻碍异步 I/O 设计？替代方案是什么？Repository 要继承哪个接口？
> 19. Vert.x 的两个 Kotlin 协程相关依赖分别负责什么？`CoroutineVerticle` 的 `coroutineContext` 是怎么来的？
> 20. Vert.x 协程扩展函数的命名规律是什么？举出 3 个例子。
> 21. 代码清单 8-15 的 `coroutineHandler` 里，`try...catch` + `ctx.fail(e)` 为什么不能省？
> 22. Ktor Client 支持哪些引擎？Android 上两个引擎各自基于什么实现？
> 23. Ktor Server 内置哪四个引擎？`call.respond` 是什么函数？它的兄弟函数有哪些？
> 24. CIO 的全称是什么？它在 JVM 上基于什么实现？`SelectorManager.select` 与 NIO `Selector.select` 的本质区别？
> 25. 为什么 JDK 1.4 的 NIO 没有为 `FileChannel` 提供非阻塞调用？（答：**部分操作系统不支持文件的非阻塞读写，例如 Linux**）

---

## 相关笔记

- [[Kotlin]]
- [[协程]]
- [[挂起函数]]
- [[结构化并发]]
- [[CoroutineScope]]
- [[CoroutineContext]]
- [[Dispatchers]]
- [[Continuation]]
- [[suspendCancellableCoroutine]]
- [[Flow]]
- [[Channel]]
- [[JVM]]
- [[NIO]]
- [[Netty]]
- [[Spring]]
- [[Vert]]
- [[Ktor]]
- [[R2DBC]]
- [[RxJava]]
- [[响应式编程]]
- [[回调地狱]]
- [[第9章 Kotlin 协程在其他平台上的应用]]


