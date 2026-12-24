---
type: review-note
tags:
  - RxJava
  - 响应式编程
  - ReactiveX
  - 背压
  - 复习笔记
rating: 4
source_chars: 5332
status: 精读完成
---

# RxJava 综合笔记：入门 / 背压 / 自定义操作符 / 工具操作符

> [!abstract] 主线
> 本笔记来自同一份语料中的 **4 篇 RxJava 教程**，覆盖 **入门概念 → 背压治理 → 自定义操作符 → 工具操作符** 的完整学习路径：
> ① **Introduction to RxJava**——Rx 类似 Java 8 Stream 但更灵活；核心是 `[[Observable]]`（数据源）+ `[[Observer]]`（消费者）+ `[[Operator]]`（变换）；讲清 `onNext/onError/onCompleted`、变换与条件操作符、`[[ConnectableObservable]]`、`[[Single]]`、资源管理 `using`；
> ② **Dealing with Backpressure**——**生产速率 > 消费速率**的治理（即**背压**）：先分清 **Cold（拉模式，不需背压）** 与 **Hot（推模式，必须治理）**，再给出 buffer / batching / sampling / `onBackpressureBuffer` / `onBackpressureDrop` 五种手段；
> ③ **Implementing Custom Operators**——用 `Operator`（面向 item，配 `lift`）与 `Transformer`（面向整个 Observable，配 `compose`）扩展；
> ④ **Observable Utility Operators**——`do` 系列副作用钩子、`observeOn` vs `subscribeOn`、`single/singleOrDefault`、`timestamp`、`delay`、`repeat`。
>
> 一句话记忆：**Observable 发，**Observer** 收，**Operator** 变，**Scheduler** 定线程，**背压**定生死。**

> [!info] 语料与编号说明
> - 本笔记对应的语料内部含 **4 篇**文档（`Introduction to RxJava` / `Dealing with Backpressure with RxJava` / `Implementing Custom Operators in RxJava` / `Observable Utility Operators in RxJava`），全部并入本篇。
> - 原文为**纯文本抽取**（无 `<<<PAGE n>>>` 页码标记），因此**不标注页码**。
> - 原文编号存在**跳跃与缺节**（篇一缺 8、篇三缺 1），本笔记**原样保留跳跃编号**并在对应位置给出 `> [!warning] 原文编号跳跃` 说明。

## 本文导航

| 篇 | 主题 | 核心考点 | 关键类型 |
|---|---|---|---|
| 篇一 | Introduction to RxJava | 响应式概念、Observable、操作符 | `Observable` `Observer` `Subscriber` `ConnectableObservable` `Single` |
| 篇二 | Dealing with Backpressure | 冷/热 Observable、五种治理手段 | `buffer` `sample` `throttleFirst` `onBackpressureBuffer` `onBackpressureDrop` |
| 篇三 | Custom Operators | 自定义操作符与转换器 | `Operator` + `lift` / `Transformer` + `compose` |
| 篇四 | Observable Utility Operators | 副作用、线程、单值、时间 | `doOnNext` `observeOn` `subscribeOn` `single` `timestamp` `delay` `repeat` |

---

# 篇一 Introduction to RxJava

> [!abstract] 篇一主线
> **Rx（Reactive Extensions）Java 类似 Java 8 Stream，不过更加灵活。** 全篇从函数式响应式概念切入，讲清 `Observable` 与观察者、操作符链、订阅回调三件套、变换与条件操作符、可连接 Observable、`Single` 与资源管理。

## 1. 概述

- **Rx（Reactive Extensions）Java 类似 Java 8 Stream，不过更加灵活。**

> [!tip] 与 Stream 的类比与差异
> | 维度 | Java 8 Stream | RxJava |
> |---|---|---|
> | 数据源 | 已有集合/数组（**拉**） | 任意异步事件流（**推**） |
> | 时间维度 | 一次性、同步 | **随时间**持续发射 |
> | 线程 | 靠 `parallelStream` | 靠 **`[[Scheduler]]`** 精确指定 |
> | 背压 | 无（集合有限） | **有**（见篇二） |
> | 复用 | 消费一次即失效 | 可**多次订阅** |

## 2. Setup

- 引入 RxJava 依赖（语料代码块在抽取中丢失）。

> [!warning] 原文信息缺失标注
> 本节 Maven 坐标未保留，不复原具体版本。

> [!note] 补充
> RxJava 1.x 的 artifact 为 `io.reactivex:rxjava`；**RxJava 2.x 起改为 `io.reactivex.rxjava2:rxjava`**，且 `[[Observable]]` 在 2.x 中**默认不支持背压**，需背压时用 `[[Flowable]]`。本笔记各篇所用 API（`[[Operator]]`、`[[Transformer]]`、`onBackpressureBuffer` 等）为 **RxJava 1.x** 形态。

## 3. Functional Reactive Concepts

- **面向方法（**函数式编程**）是将纯函数进行组合，避免共享数据状态、可变的数据以及函数副作用（side effect）。**
- **另一方面，**响应式编程**（reactive 编程）是一种异步编程范式，它关注数据流和变化的传播。**
- **综上，面向方法的 reactive 编程（**函数式响应式编程**）是将以上两者结合，可以表示一种优雅的**事件驱动**编程方法：其值随时间变化，并且当数据传入时，消费者在何处对数据做出反应。**

> [!info] 两个"半"合成一个"整"
> | 概念 | 关键词 | 关注点 |
> |---|---|---|
> | **函数式** | 纯函数组合、**无共享状态**、**无副作用** | 变换逻辑怎么写 |
> | **响应式** | 异步、数据流、**变化传播** | 数据怎么流动 |
> | **函数式响应式** | 两者结合 | **随时间变化的值 + 声明式的消费反应** |

### 3.1. Reactive Manifesto

- **Reactive 系统特点：**（原文条目在抽取中丢失）

> [!note] 补充 · Reactive Manifesto 四要素（语料仅给标题）
> | 特性 | 含义 |
> |---|---|
> | **Responsive（即时响应）** | 系统在合理时间内响应 |
> | **Resilient（回弹性）** | 出错时仍能保持响应，靠**隔离与恢复** |
> | **Elastic（弹性）** | 负载变化时可伸缩，不出现瓶颈 |
> | **Message Driven（消息驱动）** | 以**异步消息**为基础 ⇒ 带来松耦合、隔离、位置透明 |
>
> 四者的因果链：**消息驱动 → 弹性 + 回弹性 → 即时响应**。

## 4. Observables

- **有两个重要的概念：**

> [!info] 两个核心角色
> | 角色 | 定义（原文） | 一句话 |
> |---|---|---|
> | **`Observable`** | 代表任何对象，它可以从数据源获取数据，并且其状态可能对其他对象注册兴趣的方式感兴趣 | **数据/事件的生产方** |
> | **`Observer`（观察者）** | 希望在另一个对象的状态更改时得到通知的任何对象 | **数据/事件的消费方** |

- **观察者订阅一个可观察的序列。**
- **序列一次向观察者发送一个 item。观察者依次处理每个 item。**
- **如果许多事件是异步进入的，则必须将它们存储在队列中或删除。**

> [!warning] 这一句是全篇的伏笔
> "如果许多事件是异步进入的，则必须将它们**存储在队列中或删除**"——这正是**篇二背压**要解决的问题。异步事件来得比消费快时，只有**排队**或**丢弃**两条路，没有第三条。

### 4.1. Types of Observable

- **两种类型：**

> [!info] 两类 Observable
> | 类型 | 执行方式 | 能否中途取消订阅 |
> |---|---|---|
> | **Non-Blocking** | 支持**异步**执行 | **允许在事件流的任何位置取消订阅** |
> | **Blocking** | 所有观察者调用都是**同步**的 | **不可能在事件流中间取消订阅** |

- **可以将一个 Non-Blocking 的 Observable 转换为 Blocking Observable。**

> [!tip] 转换方向
> Non-Blocking **→** Blocking 可以（通过 `toBlocking()`）；反过来不成立。做**测试**时常转 Blocking，以便直接断言结果。

### 4.2. Operators

- **An operator is a function that takes one `Observable`（the source）as its first argument and returns another `Observable`（the destination）。**
- **任何在源 observable 中发生的 item，都会经过一个函数处理，并且发射结果到目标 Observable。**
- **Operator 可以链式使用去创建复杂的数据流并通过特定条件过滤一些事件。**
- **多个 Operator 可运用于一个相同的 observable。**

> [!info] 操作符的本质（原文定义需记住）
> ```
> Observable(source) --operator--> Observable(destination)
> ```
> **入参是 Observable，出参还是 Observable** ⇒ 天然可**链式**；也因为返回的是新 Observable，**原 Observable 不被修改**（不可变语义）。

> [!tip] 与 Stream 中间操作的对应
> `map` / `filter` / `flatMap` 在 Stream 里叫"中间操作"，在 RxJava 里叫"操作符"——**同一思想，不同名字**。

### 4.3. Create Observable

- **基础的操作符 `just()`，它生成一个 Observable 用于发射一个 string。**
- **`subscribe()` 方法参数是一个 observer 接口实现。**

> [!note] 补充
> ```java
> Observable<String> o = Observable.just("hello");
> o.subscribe(new Observer<String>() { ... });
> ```

> [!note] 补充 · 其他常见创建方式
> | 方法 | 用途 |
> |---|---|
> | `just(T...)` | 发射**固定的少量**元素 |
> | `from(Iterable)` | 从集合逐个发射 |
> | `create(OnSubscribe)` | 完全自定义发射逻辑 |
> | `interval(...)` | 按**时间间隔**周期性发射 |
> | `empty()` / `error()` / `never()` | 特殊的可观察对象 |

### 4.4. OnNext, OnError, and OnCompleted

- **以下三种 observer 中的方法：**

> [!info] 订阅回调三件套
> | 回调 | 触发时机 | 次数 |
> |---|---|---|
> | **`onNext(T)`** | 每收到**一个 item** | 0..N 次 |
> | **`onError(Throwable)`** | 流**出错** | 0 或 1 次（**终结**） |
> | **`onCompleted()`** | 流**正常结束** | 0 或 1 次（**终结**） |

> [!warning] 终结语义
> `onError` 与 `onCompleted` 都是**终结通知**：一旦发出，流就结束，不会再有 `onNext`。二者**互斥**（一个流要么正常结束要么出错）。
> **必须实现 `onError`**——漏掉它会导致异常被吞或冒泡成 `OnErrorNotImplementedException`。

## 5. Observable Transformations and Conditional Operators

### 5.1. Map

- **`Map` 操作符将 Observable 发射的 item 转化，通过一个应用到每个 item 的函数。**
- **eg：将字符串转化为大写。**
- **`flatMap` 用于展平 Observable。**

> [!info] `map` vs `flatMap`
> | 操作符 | 变换函数返回 | 结果 |
> |---|---|---|
> | `map` | 一个**值** `R` | `Observable<R>`（一对一） |
> | `flatMap` | 一个 **`Observable<R>`** | 展平成 `Observable<R>`（一对多 → 合并） |
>
> `flatMap` 解决的是"变换后又是 Observable"导致的**嵌套**问题。

> [!warning] flatMap 不保序
> `flatMap` 合并的是**异步**结果，**不保证输出顺序**与输入一致。需要保序时用 `concatMap`。

### 5.2. Scan

- **`Scan` 操作符对可观察到的每个 item 按顺序应用一个函数，并发送每个连续值。**
- **它允许我们将状态从一个事件转移到另一个事件。**

> [!tip] scan = 带中间结果的 reduce
> | 操作符 | 输出 |
> |---|---|
> | `reduce` | 只发**最终**聚合值（1 个） |
> | **`scan`** | 发**每一步**的累计值（N 个） |
>
> 例：输入 `1,2,3`，`scan((a,b)->a+b)` 发射 `1,3,6`。

### 5.3. GroupBy

- **`groupBy` 操作符用于分类输入的 Observable 并且输出到不同的类别中。**

> [!note] 补充
> `groupBy` 把一个 `Observable<T>` 拆成**若干个 `GroupedObservable<K,T>`**（每组一个 key）。常用于按类别统计。注意每组都要被订阅，否则会堆积。

### 5.4. Filter

- **`Filter` 操作符发射那些从 Observable 中得到的满足 predicate 条件的 item。**

> [!warning] 原文笔误标注
> 原文"**发生**那些…满足 predicate 条件的 item"应为"**发射**（emit）"。

### 5.5. Conditional Operators

- **`defaultIfEmpty` 表示如果 Observable 为空，则使用其中内容发射。**
- **`takeWhile` 操作符销毁由 Observable 发生的 item 当条件为 false 时。**
- **其他类似操作符：`SkipWhile`, `SkipUntil`, `TakeUntil`。**

> [!info] 条件类操作符对照
> | 操作符 | 语义 |
> |---|---|
> | `defaultIfEmpty(v)` | 源为空时**补发**一个默认值 |
> | `takeWhile(p)` | 条件为 **true 时**一直取，**第一次为 false 即终止** |
> | `skipWhile(p)` | 条件为 true 时**跳过**，第一次为 false 后开始取 |
> | `takeUntil(x)` | 一直取，**直到**另一个条件/Observable 触发 |
> | `skipUntil(x)` | 先跳过，**直到**另一个条件/Observable 触发后才开始取 |

> [!tip] 记忆法
> **take = 取到为止，skip = 跳到为止**；**\*While 看谓词，\*Until 看事件**。

## 6. Connectable Observables

- **`ConnectableObservable` 数据并不是当观察者订阅时就发送数据，只有当调用了 `connect()` 方法，才开始发送数据。**

> [!info] 普通 vs Connectable
> | 类型 | 何时开始发射 |
> |---|---|
> | 普通 `Observable` | **每个订阅者订阅时**各自开始（ cold，各自一份） |
> | **`ConnectableObservable`** | **显式调 `connect()` 后**才开始，所有订阅者**共享**同一份数据 |
>
> 转换方式：`publish()` / `replay()`；触发：`connect()`；自动触发：`refCount()`。

> [!tip] 典型用途
> **"热"化一个冷流**：多个订阅者想看到**同一份**实时数据（如行情推送），而不是各自从头拉一遍。

## 7. Single

- **只发射一条单一的数据，或者一条异常通知。**
- **不能发射完成通知。**
- **其中数据与通知只能发射一个。**
- **可使用如下两种方法订阅**（原文示例代码在抽取中丢失）。

> [!warning] Single 的三条约束（考点）
> 1. 只发射**一个**数据，**或**一条异常通知；
> 2. **不能**发射 `onCompleted`（完成通知）；
> 3. 数据与通知**只能发一个**（二选一）。
>
> 适用场景：**"有且仅有一个结果"** 的请求（如按主键查一条记录），语义比 `Observable` 精确得多。

> [!note] 补充
> `Single` 的回调是 `onSuccess(T)` / `onError(Throwable)`，与 `Observable` 的 `onNext/onError/onCompleted` 三件套不同。

## 9. Resource Management

> [!warning] 原文编号跳跃
> 原文 `7.` 之后直接是 `9.`，**缺第 8 节**。本笔记保留原编号。

- **`using` 操作符可以关联一些资源，如 JDBC 连接等。**
- **`using` 创建一个资源用于发射，当取消订阅时也释放资源。**
- **第一个参数提供了一个集合资源；第二个参数是 Observable，发射资源；第三个参数用于最后释放第一个参数的资源调用。**

> [!info] `using` 三参数拆解
> | 位置 | 作用 |
> |---|---|
> | 第 1 个参数 | **资源工厂**：创建资源（如 JDBC 连接） |
> | 第 2 个参数 | **Observable 工厂**：拿到资源后生成发射数据的 Observable |
> | 第 3 个参数 | **释放函数**：订阅结束/取消时**释放**第 1 个参数创建的资源 |

> [!tip] 价值
> `using` 相当于**响应式版的 try-with-resources**：把"获取 → 使用 → 释放"绑定在订阅生命周期上，**取消订阅即自动释放**，不会漏关连接。

> [!question] 自测
> 1. 函数式编程与响应式编程各自关注什么？合起来是什么？
> 2. Non-Blocking 与 Blocking Observable 在"取消订阅"上的差别？
> 3. Operator 的入参与出参分别是什么？因此可以怎样？
> 4. `onNext` / `onError` / `onCompleted` 的触发与终结语义？
> 5. `map` 与 `flatMap` 的返回值差别？`scan` 与 `reduce` 的差别？
> 6. `ConnectableObservable` 何时开始发射？
> 7. `Single` 的三条约束？
> 8. `using` 的三个参数分别做什么？

---

# 篇二 Dealing with Backpressure with RxJava

> [!abstract] 篇二主线
> **Backpressure 表示 Observable 生产的数据速率远大于其订阅者 Observer 的处理速率。** 先分清 **Cold（拉、无需背压）** 与 **Hot（推、必须治理）**，再按场景选 buffer / batching / sampling / `onBackpressureBuffer` / `onBackpressureDrop` 五种手段。

## 1. 概述

- **Backpressure：表示 Observable 生产的数据速率远大于其订阅者 Observer 的处理速率。**

> [!tip] 一句话定义
> **生产快、消费慢 ⇒ 数据堆积 ⇒ 内存撑爆 / 抛 `MissingBackpressureException`。**

## 2. Hot Observables Versus Cold Observables

- **定义一个 consumer 函数，`sleep(1000)` 模拟 consumer 处理时间过长。**

> [!note] 补充
> 语料用 `sleep(1000)` 人为把消费端变慢，从而**复现**背压问题。这是调试背压的通用手法：**先把消费端拖慢，观察系统行为**。

### 2.1. Cold Observables

- **Cold Observable 提供一种 Lazy 模式，它按照特定顺序发射数据。**
- **Observer 只有在它准备好的时候才去从 Observable 拉取数据。**
- **数据无需缓存在 Observable 中，因为它们是通过拉取模式获取。**
- **Observable 基于一组静态元素按顺序发射数据。当程序启动，Observer 会以懒惰模式计算每个数据并拉取新数据。**
- **`Schedulers.computation()` 表示在一个计算线程池中运行 Observer。**
- **Cold Observables 不需要任何形式的 backpressure 处理，因为它工作于拉模式。**
- **Cold Observables 常用于包含一个数据库查询、文件获取或者 web request。**

> [!warning] 原文笔误标注
> 原文"Cold Observable 提供一种 **Laxy** 模式"应为 **Lazy**（惰性）。

> [!info] 冷流三要点
> | 要点 | 说明 |
> |---|---|
> | 模式 | **拉（pull）**：Observer 准备好了才要下一个 |
> | 缓存 | **不需要**缓存（要多少给多少） |
> | 背压 | **天然免疫** |

> [!tip] 冷流的典型场景
> **数据库查询、读取文件、单次 web request**——这些都是"数据已经在那儿，你要多少我给多少"的**有限、可重放**数据源，因此不需要背压处理。

### 2.2. Hot Observables

- **Hot Observables 会生成 item 并且立刻发射它们当它们创建后。**
- **Hot Observables 根据自己的节奏发射数据，因此它需要 Observer 去保存发射的数据。**
- **当 Observer 不能和发射速率一样快去处理 item 时，需要将其缓存或者以其他方式处理，因为它们会占满内存导致 `OutOfMemoryException`。**
- **程序会以 `MissingBackpressureException` 失败，因为它没有定义处理过剩生产者的情况。**
- **hot Observable 可能包括鼠标&键盘事件、系统事件、股票价格等。**

> [!info] 热流三要点
> | 要点 | 说明 |
> |---|---|
> | 模式 | **推（push）**：不管你要不要，生成了就发 |
> | 缓存 | **必须**缓存或丢弃（消费端扛不住） |
> | 背压 | **必须治理**，否则 `MissingBackpressureException` / OOM |

> [!info] 冷 / 热对照表（本篇核心）
> | 维度 | **Cold** | **Hot** |
> |---|---|---|
> | 模式 | **拉（pull）** | **推（push）** |
> | 谁主导节奏 | **Observer** | **Observable** |
> | 需要缓存 | 否 | **是** |
> | 背压处理 | **不需要** | **必须** |
> | 失败表现 | — | `MissingBackpressureException`、`OutOfMemoryException` |
> | 典型源 | DB 查询、读文件、单次请求 | **鼠标/键盘事件、系统事件、股票价格** |
> | 订阅语义 | 每个订阅者**各自**拿到完整序列 | 订阅者只拿到**订阅之后**的数据 |

## 3. Buffering Overproducing Observable

- **第一种方式处理 Observable 生成过剩是定义一个 buffer 去容纳那些无法被 Observer 处理的元素。**
- **调用 `buffer(1024)` 方法，表示该 buffer 可容纳还没有被处理的 1024 个元素。**
- **然而，这也只是一种临时解决方案，内存溢出还是会出现如果产生了多于缓存的数据。**

> [!warning] 关键判断
> `buffer(1024)` **只是把问题推后**：把"立刻崩"变成"攒够 1024 个再崩"。**数据持续过剩时，缓冲区再大也会被填满。** 因此它是**缓解**而非**根治**。

> [!note] 补充
> 注意 `buffer(n)` 在 RxJava 中还有"**按数量打包成 List 再发射**"的语义（见第 4 节 batching）。语料此处强调的是"**缓冲容量**"这一面。

## 4. Batching Emitted Items

- **当 Observable 生产的元素速率远快于 Observer 消费的速率，可将多出的元素分组在一起发射给 Observer 处理，以代替一个接一个处理元素。**
- **当观察者能够比逐个处理元素更快地处理一批元素时，这种技术可以减少可观察到的生产过剩问题。**

> [!tip] 为什么批处理有效
> 逐条处理的**固定开销**（函数调用、上下文切换、事务边界）在批量处理时被**摊薄**了。典型例子：**逐条 insert → 批量 insert**，吞吐可以数量级提升。

> [!warning] 前提
> 批处理只在"**观察者处理一批比处理 N 个单个更快**"时才有效。如果处理逻辑本身是线性的（每批 = N×单个），批处理**只降低发射频率、不降低总工作量**，问题依然存在。

## 5. Skipping Elements

- **如果可以安全地忽略由可观测值产生的某些值，我们可以在特定时间内使用采样和节流运算符（`sample()` and `throttleFirst()`）。**
- **`sample()` 方法阶段性查询元素序列，发射在特定阶段中的最后一个元素，其余元素被忽略。相当于采样。**
- **`throttleFirst()` 发射特定阶段中第一个元素。**
- **然而，这些运算符只降低下游观察者接收值的速率，因此它们仍然可能导致 `MissingBackpressureException`。**

> [!info] 采样 vs 节流
> | 操作符 | 每个时间窗口发射 | 类比 |
> |---|---|---|
> | **`sample()`** | **最后一个**元素 | 每隔一段时间"拍一张快照"，取**最新** |
> | **`throttleFirst()`** | **第一个**元素 | 窗口内只响应**第一次**（防连点） |

> [!warning] 原文的清醒判断
> 原文明确指出：**sample / throttleFirst 只降低下游接收速率，仍可能抛 `MissingBackpressureException`。** 因为它们作用在**下游**，并没有改变上游的**生产**速率，也没有对上游做真正的流量控制。

> [!tip] 适用前提
> 采样/节流**只有在"丢数据是可接受的"时才可用**。鼠标轨迹、GPS 位置这类"最新值更有价值"的数据正合适；订单、交易流水**绝对不能**用。

## 6. Handling a Filling Observable Buffer

- **实现一种处理 buffer 满的策略。**
- **使用 `onBackpressureBuffer()` 避免 `BufferOverflowException` 异常。**
- **`onBackpressureBuffer()` 有三个元素：第一是 Observable buffer 的容量，第二是当 buffer 被填满时的回调函数，第三是一个策略用于处理需要从 buffer 中移除的元素。**
- **有如下几种策略：**（原文策略清单在抽取中丢失）

> [!info] 三参数拆解
> | 位置 | 作用 |
> |---|---|
> | 第 1 个 | **缓冲区容量** |
> | 第 2 个 | **buffer 填满时的回调**（告警、降级通知） |
> | 第 3 个 | **溢出策略**：决定移除（丢弃）哪些元素 |

> [!note] 补充 · 常见溢出策略（语料仅说"有如下几种策略"，未列条目）
> | 策略 | 语义 |
> |---|---|
> | `ON_OVERFLOW_DROP_OLDEST` | 丢**最旧**的，保 newest（保新鲜度） |
> | `ON_OVERFLOW_DROP_LATEST` | 丢**最新**的，保 oldest（保顺序/不丢历史） |

> [!warning] 与第 3 节 `buffer(1024)` 的区别
> `buffer(n)` 只是**设容量**，满了照样溢出；`onBackpressureBuffer(capacity, callback, strategy)` **额外给了溢出策略**，因此能**避免 `BufferOverflowException`**。这是从"缓解"到"治理"的跨越。

## 7. Dropping All Overproduced Elements

- **当 Observer 没有准备好读取数据时，可使用 `onBackpressureDrop()` 丢弃从序列中得到的元素。**
- **可以将该方法认为是缓存容量为 0 并且策略为 `ON_OVERFLOW_DROP_LATEST` 的 `onBackpressureBuffer()`。**
- **该运算符适用于 Observable 是鼠标移动或者当前 GPS 信号，因为稍后将有更多最新值。**

> [!info] 五种背压手段对照（本篇骨架）
> | 手段 | 做法 | 是否丢数据 | 能否根治 |
> |---|---|---|---|
> | **buffer**（3） | 设缓冲容量 | 否（先存着） | **否**（满了仍 OOM） |
> | **batching**（4） | 打包成批发射 | 否 | 部分（降频率） |
> | **sample / throttleFirst**（5） | 采样 / 节流 | **是** | **否**（只降下游） |
> | **`onBackpressureBuffer`**（6） | 容量 + 回调 + **溢出策略** | 按策略丢 | **是** |
> | **`onBackpressureDrop`**（7） | 消费不过来就丢 | **是** | **是** |

> [!tip] 等价关系（原文给的形象说法）
> **`onBackpressureDrop()` ≈ `onBackpressureBuffer(0, …, ON_OVERFLOW_DROP_LATEST)`**
> 即："容量为 0 的缓冲 + 丢最新"——根本没有缓冲，消费不过来就直接扔。

> [!note] 决策树
> ```
> 是 Cold 吗？ ──是──> 无需背压
>      │否（Hot）
>      ▼
> 能丢数据吗？ ──能──> sample/throttleFirst（要最新）或 onBackpressureDrop
>      │不能
>      ▼
> 消费端能批量处理吗？ ──能──> batching
>      │否
>      ▼
> onBackpressureBuffer(容量, 回调, 溢出策略)
> ```

> [!question] 自测
> 1. 背压的定义？Cold 与 Hot 在"谁主导节奏"上的差别？
> 2. 为什么 Cold 不需要背压处理？
> 3. `buffer(1024)` 为什么只是"临时解决方案"？
> 4. `sample()` 与 `throttleFirst()` 各发射窗口内的哪个元素？为什么仍可能抛异常？
> 5. `onBackpressureBuffer()` 的三个参数是什么？相比 `buffer()` 多了什么？
> 6. `onBackpressureDrop()` 等价于什么配置？

---

# 篇三 Implementing Custom Operators in RxJava

> [!abstract] 篇三主线
> 自定义操作符有两条路：**`Operator`（面向 item，用 `lift` 挂载）** 与 **`Transformer`（面向整个 Observable，用 `compose` 挂载）**。核心判据：**要改的是"发出的每个 item"，还是"整条流"。**

> [!warning] 原文编号跳跃
> 原文**直接从 `2.` 开始，缺第 1 节**。本笔记保留原编号。

## 2. Maven Configuration

- 引入 RxJava 依赖（语料代码块在抽取中丢失）。

> [!warning] 原文信息缺失标注
> 本节依赖坐标未保留，不复原。

## 3. Custom Operator

- **通过实现 `Operator` 接口。Eg：该操作符移除非字母字符。**
- **需要在每个方法中通过 `subscriber.isUnsbscribed()` 检查 subscriber 是否被订阅。**
- **同样将创建实例的方法定义为一个静态工厂方法，并隐藏构造方法。这样实现一个更友好的方式：可以使用静态导入，并且链式调用不同 operator。**
- **Eg：使用 `lift` operator 链式调用自定义 operator。**

> [!warning] 原文笔误标注
> 原文 `subscriber.isUnsbscribed()` 应为 **`isUnsubscribed()`**（漏了一个 `b`）。

> [!info] 实现 `Operator` 的三条要点
> | 要点 | 说明 |
> |---|---|
> | ① 实现 `Operator` 接口 | 在 `call(subscriber)` 里包装/转换 item |
> | ② **每处都检查 `isUnsubscribed()`** | 已取消订阅就**停止发射**，避免做无用功 |
> | ③ **静态工厂 + 私有构造** | 便于**静态导入**与**链式调用** |

> [!note] 补充 · 骨架示意（原文代码块丢失，按描述还原）
> ```java
> public class RemoveNonAlpha implements Operator<String, String> {
>     private RemoveNonAlpha() {}                       // ③ 隐藏构造
>     public static RemoveNonAlpha instance() {          // ③ 静态工厂
>         return new RemoveNonAlpha();
>     }
>     @Override
>     public Subscriber<? super String> call(Subscriber<? super String> sub) {
>         return new Subscriber<String>(sub) {
>             @Override public void onNext(String s) {
>                 if (isUnsubscribed()) return;          // ② 检查订阅状态
>                 sub.onNext(s.replaceAll("[^a-zA-Z]", ""));
>             }
>             @Override public void onError(Throwable e) { sub.onError(e); }
>             @Override public void onCompleted()        { sub.onCompleted(); }
>         };
>     }
> }
> // 使用（③ 静态导入 + 链式）
> Observable.just("a1b2c3").lift(RemoveNonAlpha.instance());
> ```

> [!tip] 为什么必须检查 `isUnsubscribed()`
> 订阅可能**在流进行中被取消**。若不检查就继续 `onNext`，轻则浪费 CPU，重则在已释放的资源上操作。这是自定义操作符**最容易漏**的一步。

## 4. Transformer

- **将 Observable 从 String 转换为它的 length，即 integer。**
- **`lift` 操作符用于 subscriber，而 `compose` 操作符用于 observable。**
- **如果我们想对整个 observable 数据进行操作，我们应该选择 `Transformer`；如果我们想对 observable 数据发出的 item 进行操作，我们应该选择 `Operator`。**

> [!warning] 本篇最核心的判据（原文原话，务必记住）
> | 想操作的对象 | 选 | 用哪个挂载 |
> |---|---|---|
> | **整个 Observable 的数据** | **`Transformer`** | **`compose`** |
> | **Observable 发出的 item** | **`Operator`** | **`lift`** |

> [!note] 补充
> ```java
> Observable<Integer> lengths =
>     Observable.just("ab", "cde")
>               .compose(strings -> strings.map(String::length));
> ```

> [!tip] 记忆法
> **`compose` 作用于 Observable（整条流水线），`lift` 作用于 Subscriber（流水线上的单个工位）。**
> 类比：`compose` = 改造整条生产线；`lift` = 换一个工位上的机器。

> [!note] 补充 · `Transformer` 的典型用途
> 把**一组常用操作打包复用**——例如"订阅在 IO 线程、观察在主线程"这种样板：
> ```java
> <T> Transformer<T, T> applySchedulers() {
>     return o -> o.subscribeOn(Schedulers.io())
>                  .observeOn(AndroidSchedulers.mainThread());
> }
> observable.compose(applySchedulers());   // 一行复用
> ```
> 上例为补充示意。

## 5. Custom Operator As a Function

- **可以通过函数实现自定义操作符而不是实现一个类。**

> [!note] 补充
> 即：用 `Observable.Transformer` / `Func1` 形式的 **lambda** 表达变换，省去一个类的样板代码。适合**逻辑简单、无需复用**的一次性操作；需要复用与可测试性时仍用类实现（第 3 节）。

> [!warning] 原文信息缺失标注
> 本节示例代码在抽取中丢失，不复原。

> [!question] 自测
> 1. `Operator` 与 `Transformer` 分别操作什么？各用哪个操作符挂载？
> 2. 自定义 `Operator` 时为什么要在每个方法检查 `isUnsubscribed()`？
> 3. 为什么推荐"静态工厂 + 隐藏构造"？
> 4. 什么场景下用函数式（lambda）实现就够了？

---

# 篇四 Observable Utility Operators in RxJava

> [!abstract] 篇四主线
> 一组"不参与数据变换、但改变流行为"的**工具操作符**：`do` 系列（生命周期副作用钩子）、`observeOn` / `subscribeOn`（线程调度）、`single` / `singleOrDefault`（单值）、`timestamp` / `delay` / `repeat`（时间相关）。

## 1. 概述

- **一个 Operator 就是一个函数，它获取并且更改上游 `Observable<T>` 的行为，并且返回一个下游的 `Observable<R>` 或者一个 `Subscriber`。**
- **`T` 和 `R` 可能不相等。**

> [!tip] 两点补充理解
> 1. **T 与 R 可以不同**——这正是 `map` 能把 `Observable<String>` 变成 `Observable<Integer>` 的原因；
> 2. 返回值有两种可能：**`Observable<R>`**（继续链式）或 **`Subscriber`**（如 `lift` 的 Operator，见篇三）。

## 2. Do

- **有许多可以更改 Observable 生命周期事件的动作。**

> [!info] `do` 系列钩子清单（原文条目）
> | 操作符 | 触发时机 |
> |---|---|
> | **`doOnNext`** | 调用 `onNext` 时（每收到一个 item） |
> | **`doOnCompleted`** | Observable **正常结束**（调用 `onComplete`）时 |
> | **`doOnEach`** | **每次发生一个 item** 时（比 `doOnNext` 更宽，含通知） |
> | **`doOnSubscribe`** | 被**订阅**时 |
> | **`doOnError`** | Observable **因错误而结束**时 |
> | **`doOnTerminate`** | Observable **成功完成或结束**时（正常/异常都会） |

> [!tip] 用途与定位
> `do*` 是**副作用钩子**（side-effect hook）：用于**打日志、埋点、开关 loading**，**不改变**流中的数据。
> 类比：Java Stream 的 **`peek()`**。

> [!warning] 两个"终止"钩子别混
> | 操作符 | 触发条件 |
> |---|---|
> | `doOnCompleted` | **仅正常**结束 |
> | `doOnError` | **仅异常**结束 |
> | **`doOnTerminate`** | **两者都会**（只要流终结） |

> [!note] 补充
> 原文提到"**`onNext` 和 `onComplete` 都是 `subscribe()` 中的回调方法**"——即 `doOnNext` 等钩子是**插入在 subscribe 回调之前**执行的额外动作。

## 3. ObserveOn vs SubscribeOn

- **默认，Observable 和操作符链将在调用其 `subscribe` 方法的同一线程上操作。**
- **`observeOn` 指定一个 Observer 在哪个调度器上观察这个 Observable。**
- **`subscribeOn` 指定 Observable 自身在哪个调度器上执行。**

> [!warning] 两条关键差异（原文强调，必考）
> | 维度 | **`subscribeOn`** | **`observeOn`** |
> |---|---|---|
> | 作用对象 | **Observable 自身**在哪执行 | **Observer** 在哪观察 |
> | 与调用位置关系 | **无关**（写哪都一样） | **有关**（写在它之后的操作生效） |
> | 多次调用 | **只有第一次起作用** | **每次调用都生效**（可多次切换） |

> [!info] 原文的两个示例结论
> | 场景 | 结果 |
> |---|---|
> | `subscribeOn` **多次调用** | **只有第一次起作用**，map-2、map-3 和 subscribe 线程都没切换 |
> | `observeOn` **多次调用** | **每次都生效**，map-2、map-3 线程被切换；subscribe 又切回主线程 |

> [!warning] 原文笔误标注
> 原文多处把 `observeOn` 写作 `ObservableOn`，应为 **`observeOn`**。

> [!tip] 心智模型
> - `subscribeOn` 管的是**"数据从哪产生"** ⇒ 定一次就够，且只能定一次；
> - `observeOn` 管的是**"下游在哪消费"** ⇒ 是流水线上的**切换开关**，可以反复切。
>
> 典型组合：`subscribeOn(Schedulers.io())`（IO 线程取数据） + `observeOn(mainThread())`（主线程更新 UI）。

## 4. Single and SingleOrDefault

- **`single()` 会返回一个 Observable，该 Observable 只能发射单独的 item。**
- **如果 `single()` 的源 Observable 是一个空的（0 个元素）或多于 1 个元素，会抛出异常。**
- **`singleOrDefault()` 类似 `single()` 但是可指定默认值。**
- **同样也会因为 Observable 源发射多于一个元素报错。**

> [!warning] 严格性对比（考点）
> | 操作符 | 0 个元素 | 1 个元素 | >1 个元素 |
> |---|---|---|---|
> | **`single()`** | **抛异常** | 正常发射 | **抛异常** |
> | **`singleOrDefault(v)`** | **发射默认值 v** | 正常发射 | **抛异常** |
>
> 结论：`singleOrDefault` **只解决了"空"的情况**，**没有**解决"多于一个"的情况。

> [!tip] 语义价值
> `single()` 是**断言式**操作符：它表达"我**预期**有且仅有一个"。若实际不是，快速失败比悄悄取第一个更安全。

## 5. Timestamp

- **`Timestamp` operator 对每个发射的 item 增加一个时间戳，它记录发射的时间。**

> [!note] 补充
> 发射类型从 `T` 变为 `Timestamped<T>`（可 `.getTimestampMillis()` / `.getValue()`）。用于**延迟分析、性能排查、时序验证**。

## 6. Delay

- **该操作符暂停发射 item 一段时间。**

> [!note] 补充
> ```java
> observable.delay(1, TimeUnit.SECONDS);   // 整体延后 1 秒再发射
> ```
> 注意 `delay` **不改变顺序、不丢数据**，只是把发射时间后移（在指定 Scheduler 上完成）。

## 7. Repeat

- 重复发射（语料本节无展开内容）。

> [!warning] 原文信息缺失标注
> 篇四第 7 节（Repeat）**仅有标题，无正文**，不复原内容。

> [!note] 补充
> `repeat()` / `repeat(n)` 会在源 Observable 正常结束后**重新订阅**它，实现周期性轮询。与 `interval`（按时间间隔产生递增数）不同，`repeat` 重复的是**同一个源序列**。

> [!question] 自测
> 1. Operator 的返回值有哪两种可能？T 与 R 一定相等吗？
> 2. `doOnCompleted`、`doOnError`、`doOnTerminate` 的触发条件差别？
> 3. `subscribeOn` 多次调用会怎样？`observeOn` 呢？
> 4. `single()` 与 `singleOrDefault()` 在 0 个 / 1 个 / 多个元素时分别表现如何？
> 5. `timestamp` 记录的是什么时间？

---

## 核心 API 速查表（跨篇汇总）

> [!note] 补充（汇总自本笔记 4 篇内容，便于横向复习）
> | 类别 | 操作符 | 作用 |
> |---|---|---|
> | 创建 | `just` / `from` / `create` / `interval` | 构造 Observable |
> | 变换 | `map`（一对一）/ `flatMap`（展平，不保序）/ `scan`（逐步累计）/ `groupBy`（分组） | 改 item |
> | 过滤 | `filter` / `takeWhile` / `skipWhile` / `takeUntil` / `skipUntil` / `defaultIfEmpty` | 选 item |
> | 连接 | `publish` + `connect` / `refCount` | 冷流转热流，共享同一序列 |
> | 单值 | `Single` / `single()` / `singleOrDefault()` | 有且仅有一个结果 |
> | 资源 | `using(资源工厂, Observable工厂, 释放函数)` | 订阅生命周期内自动释放资源 |
> | 背压 | `buffer(n)` / 批处理 / `sample()` / `throttleFirst()` / `onBackpressureBuffer(cap, cb, strategy)` / `onBackpressureDrop()` | 治理生产过剩 |
> | 扩展 | `Operator` + `lift`（改 item） / `Transformer` + `compose`（改整条流） | 自定义 |
> | 副作用 | `doOnNext` / `doOnEach` / `doOnSubscribe` / `doOnError` / `doOnCompleted` / `doOnTerminate` | 打日志埋点 |
> | 线程 | `subscribeOn`（只第一次生效） / `observeOn`（可多次切换） | 调度 |
> | 时间 | `timestamp` / `delay` / `repeat` | 时间戳、延后、重复 |

## 与同类方案对比

> [!note] 补充（用于建立知识坐标）
> | 维度 | RxJava | Java 8 Stream | CompletableFuture | Reactor |
> |---|---|---|---|
> | 数据形态 | **持续事件流**（0..N） | 有限集合（拉） | **单个**异步结果 | 持续事件流 |
> | 时间维度 | 有 | 无 | 无 | 有 |
> | 线程控制 | `Scheduler` + `subscribeOn/observeOn` | `parallelStream` | `Executor` | `Scheduler` |
> | **背压** | **有**（本篇主题） | 无 | 无 | **有**（原生支持） |
> | 组合能力 | 极强（操作符链） | 强 | 中 | 极强 |

> [!tip] 选型提示
> - 只处理**已有集合** → **Stream**；
> - 只要**一个**异步结果 → **CompletableFuture**；
> - 要**持续、可组合、需要背压**的事件流 → **RxJava**（或 Reactor）。

## 复习检查清单

> [!tip] 自检清单
> - [ ] 能说出函数式编程与响应式编程各自的关注点，以及两者结合的效果
> - [ ] 能区分 Non-Blocking 与 Blocking Observable（是否可中途取消订阅）
> - [ ] 知道 Operator 的定义：入参 Observable、出参 Observable ⇒ 可链式、不可变
> - [ ] 知道 `onNext` / `onError` / `onCompleted` 的触发时机与终结语义
> - [ ] 能区分 `map` 与 `flatMap`、`scan` 与 `reduce`
> - [ ] 知道 `defaultIfEmpty`、`takeWhile`、`skipWhile`、`takeUntil`、`skipUntil` 的语义
> - [ ] 知道 `ConnectableObservable` 需 `connect()` 才开始发射
> - [ ] 知道 `Single` 的三条约束
> - [ ] 知道 `using` 三个参数的作用
> - [ ] 能解释背压的定义
> - [ ] 能完整对比 Cold（拉、无需背压）与 Hot（推、必须治理）
> - [ ] 知道 `buffer(1024)` 只是缓解而非根治的原因
> - [ ] 知道批处理有效的前提
> - [ ] 能区分 `sample()`（窗口内最后一个）与 `throttleFirst()`（第一个）
> - [ ] 知道采样/节流只降下游速率，仍可能抛 `MissingBackpressureException`
> - [ ] 知道 `onBackpressureBuffer(cap, callback, strategy)` 三参数及常见溢出策略
> - [ ] 知道 `onBackpressureDrop()` 等价于什么配置、适用于什么场景
> - [ ] 能区分 `Operator`+`lift`（改 item）与 `Transformer`+`compose`（改整条流）
> - [ ] 知道自定义 Operator 必须检查 `isUnsubscribed()` 的原因
> - [ ] 能列出 `do` 系列六个钩子及 `doOnCompleted` / `doOnError` / `doOnTerminate` 的差别
> - [ ] 知道 `subscribeOn` 只有第一次生效、`observeOn` 每次都生效
> - [ ] 知道 `single()` 与 `singleOrDefault()` 在 0 / 1 / 多个元素下的行为
> - [ ] 知道 `timestamp`、`delay`、`repeat` 各自的作用

> [!warning] 本篇原文编号异常总表（保留未改）
> | 篇 | 异常 | 处理 |
> |---|---|---|
> | 篇一 | `7.` 后直接 `9.`，**缺第 8 节** | 保留并标注 |
> | 篇二 | 编号完整（1 → 7） | 正常 |
> | 篇三 | 从 `2.` 开始，**缺第 1 节** | 保留并标注 |
> | 篇四 | 编号完整（1 → 7），但第 7 节仅有标题 | 标注内容缺失 |

> [!warning] 本篇原文笔误总表（原样保留并在正文标注）
> 篇一 "**发生**那些满足 predicate 条件的 item"（发射）；篇二 "**Laxy** 模式"（Lazy）；篇三 "**isUnsbscribed**"（isUnsubscribed）；篇四多处 "**ObservableOn**"（observeOn）。

> [!warning] 语料抽取缺失标注
> 篇一 2（Maven 坐标）、3.1（Reactive Manifesto 条目）、4.3、7（示例代码）；篇二 2 / 2.1 / 2.2 / 3~7（示例代码与策略清单）；篇三 2、3、4、5（依赖与代码示例）；篇四 2~7（示例代码）——以上**代码块/条目在语料抽取中丢失**，本笔记只按描述给出**补充示意图**并统一标注，不作原文复原。

## 相关笔记

- [[ASM]] —— 响应式框架之外，另一种"运行时增强"技术
- [[javaee7]] —— Java EE 侧的批处理与调度，与响应式流形成对照
- **Hystrix** —— 同样是"过载保护"话题：熔断 vs 背压
- **Apache Pulsar** —— 消息队列层面的流与背压
- [[A Guide to JUnit 5]] —— 响应式流的测试（Blocking 转换、虚拟时间）
- [[Cache]] —— 缓解下游压力的另一类手段
- **Observable**
- **Observer**
- **背压**
- **响应式编程**
- **函数式编程**
- [[消息队列]]
- [[Kafka权威指南（第2版）]]
- [[RabbitMQ]]
