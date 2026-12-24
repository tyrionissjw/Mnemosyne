---
title: "OpenTracing"
source: "18fcf9adf400a2e4.txt"
author: ""
tags:
  - 运维
  - 可观测性
  - 分布式追踪
  - 复习笔记
date: 2026-09-21
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 5243
---

# OpenTracing

> [!abstract] 全文主线
> 本文是 **OpenTracing 语义标准（版本 1.1）** 的正式规范，按"标准说明 → 数据模型 → API"三段展开：
> ① **综述**：OpenTracing 是**跨编程语言**的标准，刻意回避语言特性概念（用 `interface` 这种通用概念）；采用 `Major.Minor` 版本策略，**不含 Patch 版本**。
> ② **数据模型**：Trace 由 **Span** 隐性定义，是一条 **有向无环图（DAG）**，Span 之间通过 **References** 关联；Span 有 6 个状态、SpanContext 有 2 个状态；Span 间关系只有 **ChildOf** 与 **FollowsFrom** 两种。
> ③ **API**：三个相互关联的核心类型 **Tracer / Span / SpanContext**，外加 **NoopTracer** 与**可选 API 元素**。
> 一句话概括：**用 Tracer 创建 Span，用 SpanContext + Inject/Extract 跨进程传递，用 ChildOf/FollowsFrom 表达因果**。

> [!tip] 本篇定位与复习建议
> 这是**规范类**材料，价值在于精确的必填/可选参数与类型约束，复习时应按"接口方法签名"记忆，而不是按段落记忆。
> 三张必背表：**Span 的 6 个状态**、**ChildOf vs FollowsFrom**、**Tracer 的 4 项能力（创建 Span / Inject / Extract / format 必填）**。
> 三个必背坑：**`Finished` 的 Span 除获取 SpanContext 外不能再调用任何方法**、**Inject/Extract 的 format 是必填的**、**Baggage 开销巨大要慎用**。
> 注意：本语料为规范译文抽取，**无 `<<<PAGE n>>>` 页码标记**，标题不带页码。原文章节无编号，层级按原文的 H1→H4 四级展开。

## 目录概览

| 序号 | 主题 | 关键词 |
| --- | --- | --- |
| 1 | 综述 | 跨语言、`interface`、版本命名策略 |
| 2 | OpenTracing 数据模型 | **Trace**、**Span**、**DAG**、**SpanContext**、**Baggage** |
| 3 | Span 间关系 | **ChildOf**、**FollowsFrom** |
| 4 | OpenTracing API | **Tracer**、Span、SpanContext |
| 5 | NoopTracer | 无害注入、测试 |
| 6 | 可选 API 元素 | 活跃 Span 传递、context.Context |

---

## 正文

### OpenTracing语义标准

**版本号: 1.1**

#### 综述

**核心要点：**

- 这是**正式的 OpenTracing 语义标准**。
- OpenTracing 是一个**跨编程语言的标准**，此文档会**避免具有语言特性的概念**。
- 例如：文档中使用 "**interface**"，因为**所有的语言都包含 "interface" 这种概念**。

> [!note] 关键结论
> OpenTracing 的定位是**标准**而非**实现**。它只规定语义，不绑定语言，因此文档刻意使用各语言通有的概念（如 `interface`）来表述。

##### 版本命名策略

**核心要点：**

- OpenTracing 标准使用 **Major.Minor 版本命名策略**（即：**大版本.小版本**），但**不包含 .Patch 版本**（即：补丁版本）。
- 如果标准做出**不向前兼容的改变**，则使用"**主版本**"号提升。
- 如果是**向前兼容的改进**，则进行**小版本号提升**，例如**加入新的标准 tag、log 和 SpanContext 引用类型**。
- （如果你想知道更多关于制定此版本政策的原因，可参考 `specification#2`。）

> [!note] 关键结论（版本号判据表）

| 变更类型 | 提升哪一位 | 例子 |
| --- | --- | --- |
| 不向前兼容的改变 | **Major**（主版本） | — |
| 向前兼容的改进 | **Minor**（小版本） | 加入新的标准 tag、log、SpanContext 引用类型 |

> [!warning] 易错点
> 标准版本**没有 Patch 位**，只有 `Major.Minor` 两段。看到 `1.1` 不要以为省略了补丁号，是规范本身不含。

#### OpenTracing数据模型

**核心要点：**

- OpenTracing 中的 **Trace（调用链）**通过**归属于此调用链的 Span** 来**隐性的定义**。
- 特别说明，一条 **Trace（调用链）可以被认为是一个由多个 Span 组成的有向无环图（DAG 图）**，**Span 与 Span 的关系被命名为 References**。
- 例如：下面的示例 Trace 就是由 **8 个 Span** 组成（原文指向示例图）。
- 有些时候，使用**基于时间轴的时序图**可以更好的展现 Trace（调用链）。

> [!note] 译者注（术语约定，必记）
> **Span** 可以被翻译为跨度，可以被理解为**一次方法调用、一个程序块的调用，或者一次 RPC / 数据库访问**。只要是一个**具有完整时间周期的程序访问**，都可以被认为是一个 span。
> 在此译本中，为了便于理解，**Span 和其他标准内声明的词汇，全部不做名词翻译**。

> [!info] 建议复习原书图表：Trace 由 8 个 Span 组成的示例图
> 核心结论：一条 Trace 不是线性链表，而是**多个 Span 构成的 DAG**；结合文中的**时间轴时序图**可以看出，Span 之间存在嵌套与并行，因此阅读调用链时不能只按"调用顺序"理解，要按**父子因果关系 + 时间区间**理解。

**每个 Span 包含以下状态（6 项，原文逐项列举）：**

| # | 状态 | 说明 |
| --- | --- | --- |
| 1 | **An operation name**（操作名称） | 操作名称 |
| 2 | **A start timestamp**（起始时间） | 起始时间 |
| 3 | **A finish timestamp**（结束时间） | 结束时间 |
| 4 | **Span Tag** | 一组键值对构成的 Span 标签集合。键值对中，**键必须为 string**，值可以是**字符串、布尔，或者数字类型** |
| 5 | **Span Log** | 一组 span 的日志集合。每次 log 操作包含**一个键值对，以及一个时间戳**。键值对中，**键必须为 string，值可以是任意类型**。但需注意，**不是所有支持 OpenTracing 的 Tracer 都需要支持所有的值类型** |
| 6 | **SpanContext** | Span 上下文对象（下面会详细说明） |
| 7 | **References（Span 间关系）** | 相关的**零个或者多个** Span（Span 间通过 SpanContext 建立这种关系） |

> [!warning] 易错点：Tag 与 Log 的类型约束不同
> - **Tag**：键必须 string，值**只能是字符串 / 布尔 / 数字**（三种）。
> - **Log**：键必须 string，值**可以是任意类型**；且每次 log **必须带一个时间戳**。
> 二者键的类型要求相同，但**值的类型约束不同**，极易记混。
> 另外，Log 的值类型支持是**实现相关的**——"不是所有的 Tracer 都需要支持所有的值类型"。

**每一个 SpanContext 包含以下状态：**

| # | 状态 | 说明 |
| --- | --- | --- |
| 1 | 跨进程传输的调用链状态 | 任何一个 OpenTracing 的实现，都需要将当前调用链的状态（例如：**trace 和 span 的 id**），**依赖一个独特的 Span 去跨进程边界传输** |
| 2 | **Baggage Items** | Trace 的**随行数据**，是一个**键值对集合**，它**存在于 trace 中**，也需要**跨进程边界传输** |

> [!note] 关键结论
> SpanContext 的两项职责可以概括为：**携带身份（trace id / span id）+ 携带行李（Baggage）**，二者的共同点是**都要跨进程边界传输**。

##### Span间关系

**核心要点：**

- 一个 Span 可以与**一个或者多个 SpanContexts** 存在因果关系。
- OpenTracing **目前定义了两种关系**：**ChildOf（父子）** 和 **FollowsFrom（跟随）**。这两种关系**明确给出了两个父子关系的 Span 的因果模型**。
- 将来，OpenTracing 可能提供**非因果关系的 span 间关系**（例如：**span 被批量处理、span 被阻塞在同一个队列中**等）。

> [!note] 关键结论（两种关系的本质区别）
> 判据是**父 span 是否依赖子 span 的执行结果**：依赖 → ChildOf；不依赖 → FollowsFrom。

###### ChildOf 引用

**定义**：一个 span 可能是一个父级 span 的孩子，即 "ChildOf" 关系。在 "ChildOf" 引用关系下，**父级 span 某种程度上取决于子 span**。

**构成 ChildOf 关系的三种情况：**

| 场景 | 说明 |
| --- | --- |
| RPC 服务端 / 客户端 | 一个 RPC 调用的**服务端**的 span，和 RPC 服务**客户端**的 span 构成 ChildOf 关系 |
| SQL / ORM | 一个 **sql insert** 操作的 span，和 **ORM 的 save 方法**的 span 构成 ChildOf 关系 |
| 并行聚合 | 很多 span 可以**并行工作（或者分布式工作）**都可能是一个父级的 span 的子项，他会**合并所有子 span 的执行结果**，并在**指定期限内返回** |

> [!warning] 易错点
> 第三种情况容易被忽略：**并行/分布式的多个子 span 同时挂在一个父 span 下**，父 span 负责合并结果并在期限内返回。这说明 ChildOf 不是"一对一"，而是**一对多**。

###### FollowsFrom 引用

**定义**：一些**父级节点不以任何方式依赖他们子节点的执行结果**，这种情况下，我们说这些子 span 和父 span 之间是 "FollowsFrom" 的因果关系。

**补充说明**："FollowsFrom" 关系**可以被分为很多不同的子类型**，**未来版本的 OpenTracing 中将正式的区分这些类型**。

**ChildOf vs FollowsFrom 对比（必考）：**

| 维度 | ChildOf | FollowsFrom |
| --- | --- | --- |
| 因果强度 | 父**某种程度上取决于**子 span | 父**不以任何方式依赖**子节点的执行结果 |
| 典型场景 | RPC 客户端/服务端、SQL insert/ORM save、并行子任务聚合 | 不依赖结果的后续/异步关系 |
| 数量关系 | 可为一对多（多个并行子 span 合并结果） | 原文未限定 |
| 子类型 | 无 | **可分为很多子类型**，未来版本将正式区分 |

> [!info] 建议复习原书图表：ChildOf 与 FollowsFrom 的时序图
> 核心结论：两组时序图分别展示了**"父等待子结果"**与**"父不等待子结果"**的时间关系。看图时要抓的是**父子区间是否重叠/嵌套**，而不是调用先后——FollowsFrom 的子 span 可以在父结束后才开始。

#### OpenTracing API

**核心要点：**

- OpenTracing 标准中有**三个重要的相互关联的类型**，分别是 **Tracer、Span 和 SpanContext**。
- 下面分别描述每种类型的行为；一般来说，**每个行为都会在各语言实现层面上演变成一个方法**，而实际上由于**方法重载**，很可能演变成**一系列相似的方法**。

> [!note] 关于"可选"参数的说明
> 当我们讨论"**可选**"参数时，需要强调的是，**不同的语言针对可选参数有不同理解、概念和实现方式**。
> 例如：在 **Go** 中，我们习惯使用 "**functional Options**"；而在 **Java** 中，我们可能使用 **builder 模式**。

##### Tracer

**核心要点：**

- **Tracer 接口**用来**创建 Span**，以及处理如何 **Inject（serialize）** 和 **Extract（deserialize）**，用于**跨进程边界传递**。
- 它具有如下官方能力（4 项，见下）。

> [!note] 关键结论
> Tracer 的三项核心职责一句话记忆：**造 Span（创建）+ 打包发出去（Inject）+ 解包取出来（Extract）**，其中后两者服务于跨进程传递。

###### 创建一个新Span

**必填参数：**

| 参数 | 说明 |
| --- | --- |
| **operation name**（操作名） | 一个**具有可读性的字符串**，代表这个 span 所做的工作（例如：RPC 方法名，方法名，或者一个大型计算中的某个阶段或子任务）。操作名应该是一个**抽象、通用、明确、具有统计意义的名称**。 |

> [!note] 操作名命名的黄金规则（原文原话）
> 操作名应该是**抽象、通用、明确、具有统计意义**的名称。因此，**`"get_user"` 作为操作名，比 `"get_user/314159"` 更好**。
> 原因：带具体 ID 的名称会让**基数爆炸**，无法聚合统计。

> [!info] 示例：获取账户信息的 span 的可能名称
> 原文在此处列举了一个"获取账户信息"的 span 的若干可能名称（示例列表在抽取语料中未展开具体条目），核心判据就是上面的"抽象、通用、明确、具有统计意义"。命名时优先选择**不含具体参数值**的通用名。

**可选参数：**

| 参数 | 说明 |
| --- | --- |
| **零个或者多个关联的 SpanContext**（references） | 如果可能，**同时快速指定关系类型**，ChildOf 还是 FollowsFrom |
| **一个可选的显性传递的开始时间** | **如果忽略，当前时间被用作开始时间** |
| **零个或者多个 tag** | — |

**返回值：** 返回一个**已经启动**的 Span 实例（**已启动，但未结束**）。

> [!warning] 易错点（译者特意标注）
> 英语上 **started 和 finished** 理解容易混淆：返回值是"**已启动（started），但未结束（not finished）**"的 Span。

###### 将SpanContext上下文Inject（注入）到carrier

**必填参数：**

| 参数 | 说明 |
| --- | --- |
| **SpanContext 实例** | 要注入的上下文对象 |
| **format（格式化）描述** | 一般会是一个**字符串常量**，但**不做强制要求**。通过此描述，**通知 Tracer 实现如何对 SpanContext 进行编码放入到 carrier 中** |
| **carrier** | 根据 format 确定。Tracer 实现根据 format 声明的格式，**将 SpanContext 序列化到 carrier 对象中** |

###### 将SpanContext上下文从carrier中Extract（提取）

**必填参数：**

| 参数 | 说明 |
| --- | --- |
| **format（格式化）描述** | 一般会是一个字符串常量，但不做强制要求。通过此描述，**通知 Tracer 实现如何从 carrier 中解码 SpanContext** |
| **carrier** | 根据 format 确定。Tracer 实现根据 format 声明的格式，**从 carrier 中解码 SpanContext** |

**返回值：** 返回一个 **SpanContext 实例**，可以使用这个 SpanContext 实例，**通过 Tracer 创建新的 Span**。

> [!note] Inject / Extract 参数对照

| 操作 | 必填参数 | 返回值 |
| --- | --- | --- |
| Inject（注入） | SpanContext 实例、format、carrier | （无返回值说明） |
| Extract（提取） | format、carrier | SpanContext 实例 |

> 差异：Inject **多一个 SpanContext 实例**入参；Extract **多一个 SpanContext 返回值**。

###### 注意，对于Inject（注入）和Extract（提取），format是必须的。

**核心要点：**

- Inject（注入）和 Extract（提取）**依赖于可扩展的 format 参数**。
- format 参数规定了另一个参数 "**carrier**" 的**类型**，同时约束了 "carrier" 中 **SpanContext 是如何编码的**。
- **所有的 Tracer 实现，都必须支持下面的 format（3 种）：**

| format | 说明 |
| --- | --- |
| **Text Map** | 基于字符串：**字符串的 map**，对于 **key 和 value 不约束字符集** |
| **HTTP Headers** | 适合作为 HTTP 头信息的、基于字符串的**字符串 map**（**RFC 7230**。工程实践中，如何处理 HTTP 头具有多样性，**强烈建议 tracer 的使用者谨慎使用 HTTP 头的键值空间和转义符**） |
| **Binary** | 一个简单的**二进制大对象**，记录 SpanContext 的信息 |

> [!warning] 易错点（本节标题即考点）
> **对于 Inject 和 Extract，format 是必须的**（原文用整个小节标题强调）。三个必支持 format 中，**HTTP Headers 有额外注意事项**：RFC 7230 + 谨慎处理键值空间与转义符。

##### Span

> [!warning] 最容易被考的约束（原文第一句话）
> **当 Span 结束后（`span.finish()`），除了通过 Span 获取 SpanContext 外，下列其他所有方法都不允许被调用。**

###### 获取Span的SpanContext

- **参数**：不需要任何参数。
- **返回值**：Span 构建时传入的 SpanContext。
- **注意**：这个返回值**在 Span 结束后（`span.finish()`）依然可以使用**。

###### 复写操作名（operation name）

- **必填参数**：新的操作名 **operation name**，覆盖构建 Span 时传入的操作名。

###### 结束Span

- **可选参数**：一个**明确的完成时间**；**如果省略此参数，使用当前时间作为完成时间**。

###### 为Span设置tag

- **必填参数**：
  - **tag key**，必须是 **string** 类型；
  - **tag value**，类型为**字符串、布尔或者数字**。
- **注意**：OpenTracing 标准包含 "**standard tags，标准 Tag**"，此文档中定义了 Tag 的标准含义。

###### Log结构化数据

- **必填参数**：**一个或者多个键值对**，其中**键必须是字符串类型，值可以是任意类型**。某些 OpenTracing 实现，可能支持更多的 log 值类型。
- **可选参数**：一个**明确的时间戳**。**如果指定时间戳，那么它必须在 span 的开始和结束时间之内**。

> [!warning] 易错点
> Log 的可选时间戳**必须在 span 的开始和结束时间之内**——超出区间是非法的。
> 另外，OpenTracing 标准包含 "**standard log keys，标准 log 的键**"，此文档中定义了这些键的标准含义。

###### 设置一个baggage（随行数据）元素

**机制说明：**

- Baggage 元素是一个**键值对集合**，将这些值设置给给定的 **Span**、**Span 的 SpanContext**，以及**所有和此 Span 有直接或者间接关系的本地 Span**。
- 也就是说，**baggage 元素随 trace 一起保持在带内传递**。
- （译者注：**带内传递**，在这里指，**随应用程序调用过程一起传递**。）

> [!warning] 双重强调的成本警告（原文两次强调）
> Baggage 元素具有**强大的功能**，使得 OpenTracing 能够实现**全栈集成**（例如：任意的应用程序数据，可以在**移动端**创建它，显然的，它会一直传递了系统**最底层的存储系统**），**同时他也会产生巨大的开销，请小心使用此特性**。
> **再次强调，请谨慎使用此特性。每一个键值都会被拷贝到每一个本地和远程的下级相关的 span 中，因此，总体上，他会有明显的网络和 CPU 开销。**

- **必填参数**：
  - **baggage key**，字符串类型；
  - **baggage value**，字符串类型。

> [!note] 关键结论
> Baggage 的代价是**随 span 数量线性放大**：每个键值都会**拷贝到每一个本地和远程的下级相关 span**，因此总体上有明显的**网络 + CPU** 开销。这正是它与 Span Tag 的关键区别——Tag 只在本 span，Baggage 会沿调用链扩散。

###### 获取一个baggage元素

- **必填参数**：**baggage key**，字符串类型。
- **返回值**：相应的 **baggage value**，或者可以**标识元素值不存在**的返回值（译者注：如 Null）。

##### SpanContext

**核心要点：**

- 相对于 OpenTracing 中其他的功能，**SpanContext 更多的是一个"概念"**。也就是说，OpenTracing 实现中，需要**重点考虑，并提供一套自己的 API**。
- OpenTracing 的**使用者**仅仅需要，在**创建 span、向传输协议 Inject（注入）和从传输协议中 Extract（提取）**时，使用 SpanContext 和 references。
- **OpenTracing 要求，SpanContext 是不可变的**，目的是**防止由于 Span 的结束和相互关系，造成的复杂生命周期问题**。

> [!note] 关键结论
> SpanContext **不可变（immutable）** 是硬性要求，理由是解决**生命周期问题**——因为 Span 会结束、Span 之间有关系，可变上下文会让生命周期判断变得复杂。

###### 遍历所有的baggage元素

- 遍历模型**依赖于语言**，实现方式可能不一致。
- 在**语义上**，要求调用者可以**通过给定的 SpanContext 实例，高效地遍历所有的 baggage 元素**。

##### NoopTracer

**核心要点：**

- **所有的 OpenTracing API 实现，必须提供某种方式的 NoopTracer 实现**。
- NoopTracer 可以被用作**控制或者测试**时，进行**无害的 inject 注入**（等等）。
- 例如，在 **OpenTracing-Java** 实现中，**NoopTracer 在他自己的模块中**。

> [!warning] 易错点
> NoopTracer 是**必须提供**的（"所有的 OpenTracing API 实现，必须提供"），不是可选增强。它的用途是控制/测试场景下的无害注入。

##### 可选 API 元素

**核心要点：**

- 有些语言的 OpenTracing 实现，为了在**串行处理中传递活跃的 Span 或 SpanContext**，提供了一些**工具类**。
- 例如，**opentracing-go** 中，通过 **context.Context 机制**，可以**设置和获取活跃的 Span**。

> [!note] 关键结论
> 活跃 Span 的传递机制属于**语言相关的可选能力**，不在核心语义标准内。Go 的做法是借用 `context.Context`。

---

## 复习检查清单

> [!question] 自测题（18 条）
> 1. OpenTracing 是什么类型的标准？为什么文档刻意使用 `interface` 这样的概念？
> 2. 标准的版本命名策略是什么？什么情况下升 Major，什么情况下升 Minor？是否含 Patch 位？
> 3. Trace 是如何被定义的？它在图论上是什么结构？Span 之间的关系叫什么？
> 4. Span 包含哪 6 个状态？其中 References 的取值范围是什么？
> 5. Span Tag 与 Span Log 的键值类型约束分别是什么？有何不同？
> 6. SpanContext 包含哪两项状态？共同点是什么？
> 7. OpenTracing 定义了哪两种 Span 间关系？本质区别是什么？
> 8. 举出构成 ChildOf 关系的三个场景。
> 9. FollowsFrom 的定义是什么？标准对其子类型有何说明？
> 10. OpenTracing API 有哪三个相互关联的核心类型？Tracer 接口负责什么？
> 11. 创建新 Span 的必填参数是什么？操作名的命名原则是什么？`get_user` 与 `get_user/314159` 哪个更好，为什么？
> 12. 创建新 Span 有哪些可选参数？省略开始时间会怎样？返回值处于什么状态？
> 13. Inject 与 Extract 的必填参数各是什么？返回值有何差异？
> 14. 对于 Inject 和 Extract，什么是必须的？所有 Tracer 实现必须支持哪三种 format？HTTP Headers 有何注意事项？
> 15. Span 结束后，哪些方法还能调用？哪些不能？
> 16. 设置 tag 与 Log 结构化数据的参数要求分别是什么？Log 的时间戳有何约束？
> 17. Baggage 元素会传播到哪些对象？它带来什么开销？标准给出什么使用建议？
> 18. SpanContext 是否可变？为什么？NoopTracer 是否必须提供？用在什么场景？

## 相关笔记

- [[OpenTracing]]
- **Trace**
- **Span**
- **SpanContext**
- **Tracer**
- **Baggage**
- **ChildOf**
- **FollowsFrom**
- **DAG**
- [[可观测性]]
- **分布式追踪**
- [[监控]]
- [[RPC]]
- **Inject**
- **Extract**
- **NoopTracer**
