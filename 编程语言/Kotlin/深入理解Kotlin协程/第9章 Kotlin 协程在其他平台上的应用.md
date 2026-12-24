---
title: "第9章 Kotlin 协程在其他平台上的应用"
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
pages: "213-232"
status: 精读完成
rating: 核心必复习
source_chars: 18618
---

# 第9章 Kotlin 协程在其他平台上的应用

> [!abstract] 全章主线（一句话：协程能跑多远，取决于平台的"线程/事件循环"长什么样）
> 本章把协程搬出 [[JVM]]，看它在**另外两个目标平台**上是什么形态：
> 1. **9.1 Kotlin-Js** —— Kotlin 编译成 JavaScript，跑在浏览器 / [[Node.js]]。要点有两个：① **外部声明**（`external` + `dynamic`，或用 **Dukat** 从 TypeScript `.d.ts` 自动生成 Kotlin 声明）解决"怎么调 JS 的 API"；② **Js 上的协程**：因为 JS 运行在**单线程 + 自带事件循环**环境，调度器实现**很简单**（`WindowDispatcher` / `NodeDispatcher` / `SetTimeoutDispatcher`），**`Dispatchers.Default` 与 `Dispatchers.Main` 没有任何实质区别**，且协程通过 `await()` / `asDeferred()` / `asPromise()` 与 [[Promise]] **无缝衔接**。
> 2. **9.2 Kotlin-Native** —— 经 **LLVM** 编译链直接生成**机器码**。核心是它**没有 JVM 那样的自由线程**：官方用 **Worker 模型**做并发，配套**对象图冻结（freeze）**与**"或不可变、或同一时刻只被一个线程访问"**的不变性规则；多平台靠 **`expect` / `actual`** 声明与实现分离。**协程在这里"并不怎么自在"**——线程切换要自动冻结对象，默认调度器**目前基于单个后台线程**。
>
> **一句话记忆**：**Js 上协程"简单但单线程"，Native 上协程"能切线程但被 Worker 的不变性规则绑住"**；二者的差距全部来自**运行环境的并发模型**，而不是协程本身。

> [!tip] 复习路线建议
> - 抓住本章的**唯一变量：运行环境的并发模型**。Js = 单线程事件循环；Native = Worker + 对象不变性；[[JVM]] = 自由内核线程。**所有差异都能从这一条推出来**。
> - 必背三张表：**① 三平台总览对比表**、**② Js 三种调度器对比表**、**③ Worker 模型与 JVM 线程对比表**。
> - 高频考点：`external` / `dynamic` / `definedExternally`、`expect` / `actual`、`TransferMode.SAFE`、`freeze()`、`InvalidMutabilityException`、`illegal transfer state`。
> - 版本锚点（均为**本书写作时**的版本，非当前最新）：`kotlinx-coroutines-core-js:1.3.3`、Ktor `1.2.6`、Dukat `0.0.26`、Kotlin `1.3.61`、协程 Native 分支 `1.3.3-native-mt`。

---

## 本章结构概览

| 小节 | 标题 | 页码 | 核心问题 |
|---|---|---|---|
| — | 章首：Kotlin 多平台（图 9-1） | p212 | 三个平台各自编译成什么？ |
| 9.1 | Kotlin-Js | p212 | Kotlin 怎么跑在 JS 环境？ |
| 9.1.1 | Kotlin-Js 概述 | p213 | 标准库 / 外部 API / Dukat / 源码映射 |
| 9.1.2 | Kotlin-Js 上的协程 | p217 | 调度器 / Promise / Ktor-JS |
| 9.2 | Kotlin-Native | p220 | Kotlin 怎么彻底摆脱虚拟机？ |
| 9.2.1 | Kotlin-Native 概述 | p220 | 多平台 / expect-actual / C 互调用 / Worker |
| 9.2.2 | Kotlin-Native 的协程支持 | p226 | 基本用法 / 调度 / Worker 的代价 |
| 9.3 | 本章小结 | p229 | 全章结论 |
| — | 推荐阅读 / 版权页 | p230-232 | （多为扫描残字，单独标注） |

---

## 正文

### 第 9 章 Kotlin 协程在其他平台上的应用（p212）

**章首要点**：Kotlin 除了运行在应用最广泛的 Java 平台之外，还可以运行在**浏览器、[[Node.js]] 及 Native 环境**中——这是 Kotlin **为突破 Java 的"光环"、扩大自身适用场景和受众范围**的一个重要特性。为行文方便，下文中用 **Kotlin-Jvm、Kotlin-Js、Kotlin-Native** 分别指代对应平台上的 Kotlin。

> [!info] 建议复习原书图表：第 212 页 - 图 9-1「Kotlin 多平台」
> 核心结论：**同一份 Kotlin 源码，三个目标产物**——**Java Bytecode**（JVM） / **Browser/Node.js**（Js） / **LLVM Bitcode**（Native）。**"多平台"指的是产物不同，而不是语法不同**——三个平台语法相同，差别全在**运行时**。

> [!note] 三平台总览对比（全章最该先背的一张表）
>
> | 对比项 | **Kotlin-Jvm** | **Kotlin-Js** | **Kotlin-Native** |
> |---|---|---|---|
> | 编译产物 | **Java Bytecode** | **JavaScript** | **机器码**（经 **LLVM** 编译链） |
> | 运行环境 | [[JVM]] | **浏览器 / Node.js** | **macOS / Linux / Windows / iOS / Android NDK** |
> | 并发模型 | **自由的内核线程**（线程池） | **单线程 + 事件循环** | **Worker 模型**（受限并发） |
> | 协程依赖 | `kotlinx-coroutines-core` | `kotlinx-coroutines-core-js:1.3.3` | 需 **`-native-mt`** 分支（`1.3.3-native-mt`） |
> | 调度器 | `Default`（线程池）/ `Main`（UI 线程）/ `IO` | `WindowDispatcher` / `NodeDispatcher` / `SetTimeoutDispatcher`；**`Default` 代理 `Main`，二者无实质区别** | **有主事件循环**（macOS/iOS）→ 真 `Main`；**无**（Linux/Windows）→ `Main` 由 `Default` 代理 |
> | 默认调度器规模 | **线程池** | 事件循环（`setTimeout` / `process.nextTick`） | **目前基于单个后台线程**（后续有望线程池化） |
> | 与宿主异步机制互操作 | `CompletableFuture` 等 | **[[Promise]]**：`await()` / `asDeferred()` / `asPromise()` / `GlobalScope.promise {}` | 无宿主 Promise，走多线程调度 |
> | 跨线程对象规则 | 无限制（靠开发者自觉加锁） | 不涉及（单线程） | **或不可变、或同一时刻只被一个线程访问**；跨线程**自动冻结** |
> | 外部 API 接入 | Java 类库直接调用 | `external` + `dynamic` + **[[Dukat]]**（TS → Kotlin） | `cinterops` + `.def`（**C 头文件** → Kotlin）；**C 是"万能底座"** |
> | 平台差异代码组织 | — | — | **`expect` / `actual`** |
> | 典型失败 | 阻塞线程 / 竞态 | 误以为有多线程 | **`InvalidMutabilityException`**、**`illegal transfer state`** |
>
> **一句话总结差异的根源**：**不是协程不同，是"线程/事件循环"不同。**

#### 9.1 Kotlin-Js（p212）

> [!abstract] 本节主线
> **Kotlin 除可以编译成 Java 字节码以外还可以编译成 JavaScript 代码，这样所有 JavaScript 可以运行的环境都可以运行 Kotlin 了。**
> 但要真正用起来，先要解决**"Kotlin 怎么调 JS 的 API"**（9.1.1），再解决**"协程在单线程 JS 环境里怎么调度"**（9.1.2）。

##### 9.1.1 Kotlin-Js 概述（p213）

> [!warning] 时效声明（原文自述）
> "在本书撰写期间，**Kotlin-Js 的构建工具整体正在经历一轮重构和升级，变动比较大，文档也相对较少**"，因此本节只对几个重要问题做简要介绍。

###### 1. 标准库 API（p213）

| 要点 | 说明 |
|---|---|
| JS 的主场景 | 最常见的是作为**网页脚本在浏览器环境**中运行；后来 [[Node.js]] 流行，JS 也在 **Web 服务和桌面应用**开发中扮演重要角色 |
| 首要问题 | 要把 **JavaScript 对应环境的 API 转换成 Kotlin API** 以便调用 |
| 例子 | 可在 Kotlin 中直接调用 `console.log` |

```kotlin
fun hello() {
    console.log("Hello World")
}
```

编译之后生成的 JavaScript 代码：

```javascript
function hello() {
    console.log('Hello World');
}
```

> [!note] 标准库覆盖范围
> 除 `console` 之外，标准库还提供了**其他原生 JavaScript 的 API**，包括浏览器上的 **`window`** 和 **`document`** 等，以及 **Kotlin 自己的一些通用 API**，例如 **`println`**、**`maxOf`** 等。

###### 2. 任意 JavaScript API（p213-214）

> [!warning] 问题：`console` 能直接用，是因为它进了标准库；**不是所有 API 都这么幸运**
> 例如想用 **`setTimeout`**：只有在**浏览器**环境里才可以通过 `window` 对象调用，**可是在 Node.js 上没有 `window`**，怎么办？
> 解法：**其实 `setTimeout` 的实现已经有了**，只需**声明**它即可——这与 **C 程序开发中经常需要声明一个外部函数**的做法类似。

**先搞清楚 `setTimeout` 的签名**（以下是它在 **TypeScript** 中的类型声明；TypeScript 可简单理解为**附加了静态类型系统的 JavaScript**）：

```typescript
declare function setTimeout(
    handler: TimerHandler,
    timeout?: number, ...arguments: any[]
): number;
```

**签名逐项解释**：

| 项 | 说明 |
|---|---|
| 参数 `handler` | `TimerHandler` 类型；在 **Node.js 上就是函数类型**（在浏览器上**也可以是字符串类型**，内容为可执行的 JavaScript 代码） |
| 参数 `timeout` | **可选**，不提供则**默认为 0**，**单位为 ms** |
| 参数 `arguments` | **变长参数**，会作为 `handler` 的参数传入 |
| 返回值 | **定时任务的 ID**，可用它**取消该任务** |

```kotlin
代码清单9-1  setTimeout函数的Kotlin声明
external fun setTimeout(
    handler: dynamic,
    timeout: Int = definedExternally,
    vararg arguments: dynamic
): Int
```

> [!note] 两个关键字（必背）
> | 关键字 | 含义 |
> |---|---|
> | **`dynamic`** | 表示**动态类型**，**只能在 Kotlin-Js 中使用**；**Kotlin 编译器不会去检查以 `dynamic` 声明的变量的类型** |
> | **`definedExternally`** | 表示**默认值在外部已经定义** |
>
> 第一个参数用 `dynamic` 指代函数类型的原因：**Kotlin 中函数类型因参数和返回值类型的不同而不同**，用 `dynamic` 可以指定**任意**的函数类型。

**特化版本**（如果只传入特定类型的函数）：

```kotlin
代码清单9-2  setTimeout函数的一种特定的Kotlin声明
external fun setTimeout(
    handler: () -> Unit,
    timeout: Int = definedExternally
): Int
```

**使用**：

```kotlin
代码清单9-3  setTimeout函数在Kotlin当中的使用
setTimeout({
    console.log("Run after 1000ms.")
}, 1000)
```

###### 3. 自动生成外部的 JavaScript API（p214-215）

> [!warning] 手动声明"理论上可行，实际缺乏可操作性"
> 需要声明的 API **太多了**。例如要在 JS 环境中发网络请求需用 **Axios** 框架，总不至于把它的 API **全部手动用 Kotlin 声明一遍**。

**解法：官方提供类型声明生成工具 [[Dukat]]**（`https://github.com/kotlin/dukat`）。

| 要点 | 说明 |
|---|---|
| 本质 | **代码转换工具**：可将各框架 API 的 **TypeScript 声明转换成 Kotlin 声明** |
| 安装 | `npm install -g dukat` |
| 使用 | `dukat [<options>] <d.ts files>` |
| Gradle 插件集成 | 在 `gradle.properties` 中添加 `kotlin.js.experimental.generateKotlinExternals=true` 即可启用 |
| 现状 | **处于非常早期的阶段**，截至本书写作时最新版本 **0.0.26**，**各方面功能还不太完善**；生成的 Kotlin 声明**有些情况下需要手动修改以通过编译**（这也是目前比较推荐的使用方式） |
| 意义 | 对于**衔接 Kotlin 与 JavaScript 的生态**有重要意义 |

```bash
代码清单9-4  Dukat的安装和使用方法
npm install -g dukat
dukat [<options>] <d.ts files>
```

```kotlin
代码清单9-5  使用Axios请求网络
Axios.get<User, AxiosResponse<User>>(...)
    .then {
        console.log(it.status)
        console.log(it.data)
        console.log(it.data.avatar_url)
    }.catch {
        console.error(it)
    }
```

> [!note] 好消息
> "幸运的是，**目前的版本已经可以直接正确生成 Axios 的声明**，因此我们可以直接在 Kotlin 中调用它。"

###### 4. 调试信息与源文件映射（p215-217）

**背景**：JS 和 CSS 作为**需要下发到浏览器客户端**的脚本文件，**发布之前都会经历压缩和混淆**（类似 Java 的混淆）→ **源码映射（source map）** 文件的作用就是**将编译后的文件与源文件关联起来，方便问题定位**。该技术后来也被 **TypeScript** 使用，Kotlin 自然也不例外。

```json
代码清单9-6  Kotlin-Js的源码映射文件
{
  "version": 3,
  "file": "CoroutineJavaScript.js",
  "sources": [
      "../../../../../src/main/kotlin/Main.kt"
  ],
  "sourcescontent": [
      null,
      null,
      null
  ],
  "names": [],
  "mappings": "..."
}
```

> [!info] 建议复习原书图表：第 216 页 - 图 9-2「单步调试 Kotlin-Js」
> 核心结论：**有了 source map，就可以在 IDE 中直接对 Kotlin 源码打断点、单步调试运行在 Node.js 上的 Kotlin-Js 程序**（图中断点停在 `Main.kt`，调试器同时显示 JS 调用栈与 Node.js 运行时信息）。**即"写 Kotlin、调 Kotlin"，不是"写 Kotlin、调 JS"。**

> [!note] 类比：Java 字节码里也有类似信息
> Java 字节码中同样包含**行号、源文件名**等信息（代码清单 9-7），"只是我们平时很少注意到罢了"：
>
> ```
> 代码清单9-7  Java字节码中的行信息
> L62
> LINENUMBER 19 L62
> L63
> ICONST_0
> ISTORE 3
> @Lkotlin/coroutines/jvm/internal/DebugMetadata;(f="HttpClientMain.kt",...)
> ```
>
> ——即 **[[JVM]] 侧由 `DebugMetadata` 注解 + `LINENUMBER` 承担源码映射，Js 侧由 source map 文件承担**，目的一致。

##### 9.1.2 Kotlin-Js 上的协程（p217）

> [!abstract] 本节主线
> Js 环境**通常运行在单线程**中，运行环境**都有自己的事件循环**，因而 **Kotlin-Js 上的协程调度器实现也相对简单**，本质上与 Android 的 `HandlerDispatcher` 比较类似。

###### 1. 协程的基本使用（p217-218）

**依赖**：

```
org.jetbrains.kotlinx:kotlinx-coroutines-core-js:1.3.3
```

```kotlin
代码清单9-8  Kotlin-Js上的协程使用
suspend fun simpleCoroutine() {
    val job = GlobalScope.launch {
        println("1")
        delay(1000)
        println("2")
    }
    job.join()
}
```

**Js 上的三种调度器**（对比表，必背）：

| 调度器 | 使用环境 | 实现方式 |
|---|---|---|
| **`WindowDispatcher`** | **浏览器环境** | 可通过 `window.asCoroutineDispatcher()` 获取，**通过 `setTimeout` 函数进行调度** |
| **`NodeDispatcher`** | **[[Node.js]] 环境** | 延时事件用 **`setTimeout`** 实现，**最终通过 `process.nextTick` 函数进行调度** |
| **`SetTimeoutDispatcher`** | **`process` 属性未定义时**，例如 **NativeScript** 环境 | 基于 `setTimeout` |

> [!warning] 关键结论（Js 平台最大的"反直觉"点）
> 1. 实际使用中**不需要考虑这么多**，**直接使用 `Dispatchers.Default` 即可**——**Kotlin-Js 运行时会根据实际运行的环境选择合适的调度器**。
> 2. **在 Kotlin-Js 上，`Dispatchers.Default` 也代理了 `Dispatchers.Main`，因而二者没有任何实质性的区别。**
> ——这与 Android（Main = 主线程 UI 调度器，Default = 线程池）**完全不同**，是跨平台时最容易踩的坑。

###### 2. 协程对 Promise 的支持（p218-219）

**前提**：JavaScript 本身**已经支持了 async/await**，本质上就是 [[Promise]] 的简化写法（参见原书 1.3.3 节）。与在 Kotlin-Jvm 上支持 `CompletableFuture` 一样，**Kotlin 协程同样对 Promise 提供了支持**。

**① `await()` 扩展**：前面 Axios 示例中，`Axios.get` 的返回值类型就是 `Promise`，可用 `await()` 转成协程风格。

```kotlin
代码清单9-9  Promise的await扩展函数
val response = Axios.get<User, AxiosResponse<User>>(...).await()
console.log(response.status)
// response.data 是 User 类型
console.log(response.data)
```

**② Promise ↔ [[Deferred]] 互转**：

```kotlin
代码清单9-10  Promise与Deferred的互相转换
// Promise 转 Deferred
val responseDeferred = Axios.get<...>(...).asDeferred()

// Deferred 转 Promise
GlobalScope.async { ... }
    .asPromise()
    .then { ... }
    .catch { ... }
```

**③ 用协程创建 Promise 的构造器**：

```kotlin
代码清单9-11  使用协程创建Promise
GlobalScope.promise { 1 }
    .then { ... }
    .catch { ... }
```

**Js 协程互操作能力总表**：

| 方向 | API | 说明 |
|---|---|---|
| Promise → 协程值 | **`Promise.await()`** | 挂起函数，直接拿到结果（`response.data` 已是 `User` 类型） |
| Promise → [[Deferred]] | **`Promise.asDeferred()`** | 转成 `Deferred` 供结构化并发使用 |
| [[Deferred]] → Promise | **`Deferred.asPromise()`** | 交给 JS 侧的 `.then {}` / `.catch {}` 消费 |
| 协程 → Promise | **`GlobalScope.promise { }`** | 协程构造器，直接产出 Promise |

> [!note] 结论
> "因此 **Kotlin 协程可以与 JavaScript 自身的 Promise 机制无缝衔接**，**为直接调用 JavaScript 的各类框架提供了基础**。"

###### 3. Ktor 对 JavaScript 的支持（p219-220）

| 要点 | 说明 |
|---|---|
| 定位 | Ktor 作为 **Kotlin I/O 的示范性项目**，在 Kotlin-Js 中提供了**客户端**支持 |
| 依赖 | `io.ktor:ktor-client-js:1.2.6` |
| Node.js 上的实现 | 使用 **`node-fetch`** 发送请求 |
| **已知坑** | **目前 Kotlin-Js 的 Gradle 插件无法自动引入 Maven 组件的 npm 依赖**——需**在工程根目录手动创建 `package.json`** 规避 |
| 序列化 | 需使用 **Kotlinx.Serialization** |

**手动 `package.json`（规避 npm 依赖问题）**：

```json
{
  "dependencies": {
    "node-fetch": "*",
    "abort-controller": "*",
    "ws": "*"
  }
}
```

之后运行 **`npm i`** 安装这些依赖到工程根目录的 **`node_modules`** 目录即可。

```groovy
代码清单9-12  为Ktor添加Kotlinx.Serialization的JSON支持
plugins {
    id "org.jetbrains.kotlin.plugin.serialization" version "1.3.61"
}
dependencies {
    implementation("io.ktor:ktor-client-json-js:1.2.6")
    implementation("io.ktor:ktor-client-serialization-js:1.2.6")
}
```

```kotlin
代码清单9-13  Kotlin-Js中的Ktor Client的使用
val client = HttpClient {
    install(JsonFeature) {
        serializer = KotlinxSerializer(Json.nonstrict)
    }
}
val user = client.get<User>("https://api.github.com/users/bennyhuo")
console.log(user)
client.close()
```

```kotlin
// User 的定义
@Serializable
data class User(
    val login: String,
    val avatar_url: String,
    val location: String
)
```

> [!note] 为什么要 `Json.nonstrict`
> "由于 `User` **只使用了接口响应体中的部分字段**，因此在初始化时选择了 **`Json.nonstrict`**，即**非严格的序列化模式**。"
> ——**响应体字段多于数据类字段时，严格模式会报错**，非严格模式忽略多余字段。

> [!info] 横向对照：与 8.3.3 的 Ktor Client 比较
> 第 8 章（p208）JVM 上的写法是 `HttpClient { install(JsonFeature) }` + `client.get<GitUser>(...)`；Js 上**仅多出 `serializer = KotlinxSerializer(Json.nonstrict)` 与 `-js` 后缀依赖**——**业务代码几乎不用改**，这正是 [[Ktor]] 多平台设计的价值所在。

#### 9.2 Kotlin-Native（p220）

> [!abstract] 本节主线
> **背景**：较早阶段 Kotlin 被称为"**一个更好的 Java（A Better Java）**"；随着 Kotlin-Jvm 逐渐"风生水起"，它也开始打跨平台的主意。光靠 Kotlin-Jvm 甚至 Kotlin-Js 显然不够，于是**能够彻底令 Kotlin 摆脱虚拟机或者特定运行时的 Kotlin-Native 便应运而生**。

##### 9.2.1 Kotlin-Native 概述（p220）

###### 1. Kotlin-Native 与多平台特性（p220-221）

| 要点 | 说明 |
|---|---|
| 语法 | **与其他二者相同** |
| 编译链 | 代码通过 **LLVM** 编译链**最终编译成机器码，生成可执行程序** |
| 支持平台 | **macOS、Linux、Windows、iOS、Android Native** 等大部分常见平台 |
| 共享方式 | **平台不相关的通用逻辑**用 Kotlin 编写，再与**特定平台的逻辑**相结合，实现**代码跨平台共享** |
| 衍生 | Kotlin-Native 的跨平台要求**催生了 Kotlin 多平台特性**：允许**同一份平台无关的 Kotlin 代码在任意 Kotlin 支持的平台上运行**（当然也包括 JVM 与 JavaScript 环境） |

> [!info] 建议复习原书图表：第 220-221 页 - 图 9-3「Kotlin 跨平台共享代码（Native 以 Linux 为例）」
> 核心结论：**一份 common 代码 + 各平台实现 = 全平台覆盖**；Kotlin-Native 与多平台特性"**为 Kotlin 扩展自身的应用场景打通了'任督二脉'**，使得 Kotlin **不再单纯是 Java 的'替补'**"。

> [!note] 移动端落地路径（重要现实背景）
> Kotlin 的主要开发者群体来自移动端，多平台特性很自然地成了移动开发者实现 **Android ↔ iOS 跨平台**的一套备选方案：
>
> | 平台 | 采用的技术 |
> |---|---|
> | **Android** | 主要采用 **Kotlin-Jvm** |
> | **iOS** | 采用 **Kotlin-Native** |
>
> 这也是 Kotlin-Native 切入市场的重要方向——**从 Kotlin-Native 项目组在 2019 年高优先级支持和完善对 Objective-C 的互调用就可见一斑**。

###### 2. 平台相关的接口声明与实现（p221-222）

**痛点**：多平台共享代码的**一大痛点就是通用代码对平台代码的依赖问题**。

**传统做法（Java / Retrofit）——反射检查特定平台的类是否存在**：

```java
代码清单9-14  Retrofit中使用反射实现运行平台的判断逻辑
private static Platform findPlatform() {
    try {
        Class.forName("android.os.Build");
        if (Build.VERSION.SDK_INT != 0) {
            return new Android();
        }
    } catch (ClassNotFoundException ignored) {
        return new Platform(true);
    }
    ...
}
```

> [!warning] 这种判断"一般不有什么问题，但**判断条件是不充分的**"
> 存在 `android.os.Build` 类就认为自己运行在 Android 上——**反射探测是运行时启发式，不是契约**。

**Kotlin 的做法：`expect` / `actual` 契约式声明**：

```kotlin
代码清单9-15  在公共模块中声明平台相关函数
expect fun platform(): String
```

`platform` 函数声明在**通用代码**中，被标记为 **`expect`**，意味着**所有平台都必须提供一份对应的实现**。

```kotlin
代码清单9-16  在Android平台中给出具体的实现
actual fun platform() = "Android"
```

> [!note] 关键机制（必背）
> | 关键字 | 含义 |
> |---|---|
> | **`expect`** | 在**通用（common）代码**中声明**待实现的类或函数**，**所有平台都必须提供一份实现** |
> | **`actual`** | 表示这是个**多平台函数的实现**；需在**所有需要支持的平台**（如 Linux、macOS）上都提供 |
> | 好处 | **通用代码中总是能够得到来自特定平台的正确实现的结果** |
> | 也修饰类 | **`expect` 和 `actual` 也可以被用来修饰类**；这使得**通用代码反过来可以依赖平台的特定代码** |
>
> **一句话**：`expect` 是**契约**，`actual` 是**履约**；相比反射探测，它把"平台判断"从**运行时**提前到了**编译期**。

> [!info] 建议复习原书图表：第 222 页 - 图 9-4「平台间实现逻辑共享」
> 核心结论：图中有两条依赖关系——**① 正常的平台源码对 common 源码的依赖**（图中标记为 ①），**② common 声明与平台实现的关系（`expect` ↔ `actual`）**（图中标记为 ②）。因为 `isAndroid`（Android 平台源码）与 `isJvm`（JVM 源码）**实现逻辑几乎一致**，它们的逻辑**可以共享到 common 中**。

###### 3. 与其他语言的互调用（p222-224）

| 要点 | 说明 |
|---|---|
| 目前支持的语言 | **C、Objective-C（Swift）**（图 9-5） |
| 与 C 互调用的意义 | **支持与 C 语言互调用就在某种程度上为与其他语言互调用提供了基础**——可通过 C 接口实现与 **Java**、**Python** 的互调用，**唯一前提就是目标语言支持导出 C 接口** |

> [!info] 建议复习原书图表：第 222-223 页 - 图 9-5「Kotlin-Native 与其他语言的互调用」
> 核心结论：**C 互操作是 Kotlin-Native 对外连接的"万能底座"**——只要目标语言能导出 C 接口，就能接上。

**与 Kotlin-Js 的声明问题对比（重要对照表）**：

| | Kotlin-Js | Kotlin-Native（对 C） |
|---|---|---|
| 目标语言类型系统 | JavaScript 是**动态类型** | C 语言是**静态类型** |
| 声明来源 | **不得已**只能通过 **TypeScript 的接口声明**转换（Dukat） | **可以直接使用头文件（.h）进行转换** |
| 工具 | [[Dukat]] | `cinterops` + `.def` 配置文件 |

**完整接入步骤（1→5，Windows / mingw 为例）**：

1. **在 C 中定义函数**：

```c
代码清单9-17  定义用于外部调用的C函数
// Hello.h
void hello();

// Hello.c
#include "Hello.h"
#include <stdio.h>

void hello() {
    printf("Hello, World!\n");
}
```

2. **编译成静态库 `libHello.a`**，将库和头文件放到工程目录（`libs/include/Hello.h`、`libs/lib/libHello.a`，图 9-6）：

> [!info] 建议复习原书图表：第 223 页 - 图 9-6「使用 C 语言编写的头文件与编译生成的库」
> 核心结论：**约定俗成的目录布局是 `libs/include` 放头文件、`libs/lib` 放编译产物（`.a`）**，后续的 `.def` 配置就是指向这两个路径。

3. **定义配置文件 `hello.def`**：

```
代码清单9-18  Kotlin-Native与C互调用的配置文件
headers = Hello.h
compilerOpts.mingw = -Ilibs/include
linkerOpts.mingw = -Llibs/lib -lHello
```

4. **在 Gradle 中引用该配置文件**：

```groovy
代码清单9-19  添加配置文件
mingwX64 {
    binaries { ... }
    val hello by compilations.getByName("main").cinterops.creating {
        defFile(rootProject.file(".../hello.def"))
    }
}
```

> [!warning] 注意
> "**这里要替换成配置文件的真实路径。**"
> （语料中 `det=ile(...)` / `cinterops.c reating` 为 OCR 断字，实际应为 `defFile(...)` / `cinterops.creating`，**如实标注**。）

5. **编译时生成的 Kotlin 声明**（可直接调用）：

```kotlin
代码清单9-20  C函数生成的Kotlin声明
package hello
@CCall("knifunptr_hello9_hello")
external fun hello(): Unit
```

> [!note] 补充
> Kotlin-Native 也对 **Objective-C** 做了更丰富的互调用支持，目的是方便实现 **Android 与 iOS 的代码共享**；**篇幅所限**，原文建议读者自行参阅相关官方文档。

###### 4. 并发模型（p224-226）

> [!warning] 首先：不要用 pthread
> "既然我们可以直接使用 C 语言的库，那么自然也就可以使用 **pthread** 库来添加并发能力了，**不过我们不建议这样做**。"
> **Kotlin-Native 使用其精心设计的 [[Worker]] 模型来实现并发。**

```kotlin
代码清单9-21  Worker模型的基本使用
val worker = Worker.start(name = "myWorker")
val future = worker.execute(TransferMode.SAFE, { Counter() }) { counter ->
    println("counter: ${counter.num}")
    counter.num++
    counter
}
```

```kotlin
// Counter 的定义
class Counter {
    var num = 0
}
```

**`Worker.execute` 的参数含义（三个，必背）**：

| 参数 | 说明 |
|---|---|
| **① 参数传递模式** | 分为 **`SAFE`** 和 **`UNSAFE`** 两种；**开发者通常应当使用 `SAFE` 模式以确保并发安全** |
| **② 任务参数生成器** | 该函数的**结果会作为任务执行体的参数传入**，该函数**在任务添加时执行**；示例中新创建的 `Counter` 实例即为任务执行体的参数 |
| **③ 任务执行体** | 在**任务被调度时执行**，参数由前面的生成器给出；**在 SAFE 模式下不能捕获外部任何状态，否则无法通过编译** |

**返回值**：`execute` 返回 **`Future<T>`** 类型的实例（**注意不是 Java 中的 Future 类**）：

```kotlin
future.consume { counter ->
    ...
}
```

> [!warning] 易错点：`Future` 的"回调"其实是阻塞的
> "**既然是 Future，那它的结果获取过程自然就被设计成了阻塞的**；`consume` 函数的调用**看似设置了一个回调进去，其实与直接读取 `result` 的效果几乎一致**。"

**并发安全靠什么保证？——不变性 + 纯函数 + 冻结**

| 规则 | 内容 |
|---|---|
| ① | **一个对象要么是不变的，要么就不能在并发环境中被访问** |
| ② | **用于并发的函数体不得捕获外部状态** |
| （呼应前文） | "我们在前面提到**协程体最好是纯函数，不要捕获外部的状态，尽可能使用不可变的对象**，这就是**函数的纯粹性**和**对象的不变性**。这一点在 SAFE 模式下**几乎被强制执行**。" |

```kotlin
代码清单9-22  任务执行体非法捕获外部变量（无法通过编译）
val a = 100
val future = worker.execute(TransferMode.SAFE, { Counter() }) { counter ->
    println("捕获外部变量：$a")
}
```

**对象图（Object Graph）与冻结（freeze）**：

> [!note] 定义
> 在 Kotlin-Native 中，**以某一个对象为根节点，它所引用的对象递归地构成一个有向图，称为对象图（Object Graph）**。对象图可以被**冻结（freeze）**，**冻结之后对象图中的对象都不可被修改**。

```kotlin
val counter = Counter()
counter.freeze()  // 冻结对象图
```

| 要点 | 说明 |
|---|---|
| 不可逆性 | **冻结的过程不可逆**，因此冻结之后的对象**就是并发安全的** |
| 用途 | 冻结之后的对象**可以作为 Worker 任务的参数传入**（代码清单 9-23） |
| **未冻结的后果** | 如果 `counter` **没有冻结**就作为任务参数传入，会在**运行时抛出不合法的对象图转移（`illegal transfer state`）异常** |
| 解绑/绑定 | 也可以**将一个对象图从当前线程解绑，并在后续合适的时机绑定到其他线程** |
| **总原则** | **一个对象或不可变，或同一时刻只能被一个线程访问** |

```kotlin
代码清单9-23  冻结后的对象作为任务的参数
worker.execute(TransferMode.SAFE, { counter }) {
    ...
}
```

##### 9.2.2 Kotlin-Native 的协程支持（p226）

> [!warning] 本节题眼（一句话）
> "**Kotlin-Native 上的协程因为 Worker 模型的存在显得并不怎么'自在'**"——毕竟**协程的调度通常也离不开线程的切换**，而 **Worker 模型下的对象访问限制**则成了协程实现的一个**必须妥善解决**的问题。

###### 1. 协程的基本运用（p226-227）

```kotlin
代码清单9-24  Kotlin-Native上协程的基本使用
GlobalScope.launch {
    println("1")
    delay(1000)
    println("2")
}.join()
```

**也支持 [[Ktor]] Client + Kotlinx.Serialization**：

```kotlin
代码清单9-25  Ktor Client在Kotlin-Native上的应用
val client = HttpClient {
    install(JsonFeature) {
        serializer = KotlinxSerializer(Json.nonstrict)
    }
}
val user = client.get<User>("...")
println(user)
client.close()
```

> [!note] 两个重要判断
> 1. "**实际上我们完全可以将这段代码放到任意一个 Kotlin 支持的平台上运行。**"（平台无关代码的威力）
> 2. "相比 Kotlin-Js，**Kotlin-Native 需要面临的运行环境更为复杂**，通常也需要**类似 Kotlin-Jvm 那样的多线程的运行环境**，因此**不能像 Kotlin-Js 那样只是简单地提供对 Promise 的扩展**。"

###### 2. 协程的调度（p227-228）

**主调度器（`Dispatchers.Main`）的两种实现**：

| 平台类型 | 是否有自己的主事件循环 | `Dispatchers.Main` 的实现 |
|---|---|---|
| **macOS、iOS** 等 | **有** | 协程为它们**提供了单独的主调度器实现**，**`Dispatchers.Main` 会将协程调度到主事件循环对应的线程上执行** |
| **Linux、Windows** 等 | **没有** | 主调度器**采用以默认调度器作为代理的实现** |

> [!warning] 与 Kotlin-Js 的关键差异（必背）
> **默认调度器目前基于单个后台线程实现**（Js 上是按环境选 `setTimeout` / `process.nextTick` 系列）；
> **"预计后续有望实现类似于 Kotlin-Jvm 上基于线程池的调度。"**
> ——即：**Native 目前"能切线程，但线程池还没到位"**。

**版本与线程切换**：官方协程框架在 **`1.3.3-native-mt`** 版本（**Native 上协程实现的一个单独的分支版本**）中**已经支持基本的线程切换**。

```kotlin
代码清单9-26（辅助）带线程信息的log函数
fun log(vararg msg: Any?) {
    println("[Thread-${pthread_self()}] ${msg.joinToString(" ")}")
}
```

其中 **`pthread_self`** 函数返回**线程的 id**。

```kotlin
代码清单9-26  Kotlin-Native上协程在不同线程上的调度器切换
GlobalScope.launch(Dispatchers.Default) {
    log(1)
    val job = launch(newSingleThreadContext("MyDispatcher")) {
        log(2)
        delay(1000)
        log(3)
    }
    log(4)
    job.join()
    log(5)
}.join()
```

**在 Windows 上运行的实际输出**：

```
[Thread-2] 1
[Thread-2] 4
[Thread-3] 2
[Thread-3] 3
[Thread-2] 5
```

| 线程 | 身份 |
|---|---|
| **Thread-1** | 程序启动时创建的**主线程** |
| **Thread-2** | **默认调度器**所在的线程 |
| **Thread-3** | 通过 **`newSingleThreadContext`** 创建的调度器所在线程 |

> [!note] 输出解读
> `1`、`4`、`5` 在 Thread-2（默认调度器），`2`、`3` 在 Thread-3（自建单线程调度器）——**`delay` 前后协程正确地回到原线程继续执行**，这段程序"在 Kotlin-Jvm 上我们早已司空见惯，**不过在 Kotlin-Native 上得以支持则是令人期盼已久了**"。
> 原文另注：**"这段程序在不同平台上运行，结果可能有细微的差异。"**

**代价：跨线程切换会【自动冻结】对象**：

```kotlin
代码清单9-27  不同线程上的调度器切换引发的对象自动冻结
val result = withContext(newSingleThreadContext("MyDispatcher")) {
    Counter()
}
// true
println(result.isFrozen)
// InvalidMutabilityException
println(++result.num)
```

> [!warning] 这是 Native 协程最容易踩的坑
> "示例中的 `result` **从 MyDispatcher 对应的线程中切换回来时就已经被冻结**，因此后续对它的**修改操作是非法的**（抛 **`InvalidMutabilityException`**）。"
> ——即：**`withContext` 切线程带回来的对象默认是"只读"的**，想改就不要跨线程传可变对象（改用不可变数据 / 值传递）。

###### 3. 都是 Worker 惹的祸（p228-229）

> [!abstract] 本目主线：为 Worker 模型辩护
> "**现有的 Worker 模型似乎为协程的支持带来了不少的'麻烦'。**"由于实现难度较大，**官方也迟迟没有给出像 Kotlin-Jvm 上那样基于多线程的灵活的协程实现**，以至于**有人甚至建议是否可以重新设计 Worker 模型**。
> 但作者认为这个"麻烦"是**有意为之**：

| 立场 | 论证 |
|---|---|
| **问题根源** | "**Worker 模型的出现就是为了解决过去我们过分自由地使用内核线程的问题。**" |
| **自由使用的代价** | 由于可以自由使用内核线程，"**我们很难清楚地认识到在并发程序编写过程中充满的危险和陷阱，甚至有不少开发者连并发安全究竟是什么也无法分辨**"——**不加限制地使用内核线程是存在很大隐患的** |
| **定位** | "**Worker 模型就是自由使用和安全使用二者之间的平衡点。**" |
| **与协程实践的一致性** | 前文剖析协程调度实现时曾建议"**尽可能避免在协程体中捕获外部状态，尽可能使用纯函数**"，"**这些建议其实与 Worker 模型不谋而合**" |
| **结论** | "可以很确定的是，**基于 Worker 模型实现的协程 API 会比 Kotlin-Jvm 上的协程版本更加安全。**" |

> [!note] 记忆锚点
> **Worker 的不变性规则不是给协程"添堵"，而是把"协程体应该是纯函数"这条【建议】升级成了【编译期强制】。**

#### 9.3 本章小结（p229）

> [!note] 原文小结（要点化）
> 1. 本章对 **Kotlin-Js** 和 **Kotlin-Native** 做了简单介绍，也探讨了 **Kotlin 协程在这些平台上提供的支持情况**；
> 2. "**尽管与 Kotlin-Jvm 相比，其他平台的支持情况仍然有较多需要完善的地方，不过我们基本上也能大致看清楚其未来的发展方向。**"
> 3. **Kotlin 项目组目前也正在多平台支持方面大量投入，快速迭代**；相信不久的将来，在其他平台上运用 Kotlin 共享代码也能够**像 Kotlin-Jvm 那样给开发者带来开发体验和开发效率上的全方位提升**。
> 4. 结尾四字：**"未来可期。"**

---

## 附：语料尾页说明（p230-232）

> [!warning] 语料缺失 / 无法有效提取标注
> - **p230「推荐阅读」**：为**图书推荐页**，含《深入理解 Java 虚拟机》《Java 并发编程的艺术》《Spring 技术内幕》《深入理解 Android：Java 虚拟机 ART》《Spring Cloud 微服务入门、实战与进阶》《重定义 Spring Cloud 实战》等书目的**封面图**，**PDF 抽取后基本为乱码与残字**，无法还原完整书名与简介，**此处不做补写**。
> - **p231「推荐阅读」**：可读出《**Kotlin 核心编程**》——**书号 978-7-111-62431-8**，作者**水滴技术团队**，**定价 89.00 元**；简介："水滴技术团队出品，开源项目 **Qlull**（疑为 OCR 误识，原文如此）核心贡献者章建良亲自执笔。围绕 Kotlin 设计理念，深入阐述 Kotlin 设计哲学、基础语法、语言特性、设计模式、函数式编程、异步开发和工程实战等核心内容。"
> - **p232**：为**本书封底推荐语与版权页**。可读出推荐人 **邓凡平**（资深 Android 技术专家／"深入理解 Android" 系列丛书作者）、**Jllen**（疑为 OCR 误识，《Kotlin 核心编程》作者／水滴技术团队）、**范圣佑**（JetBrains 技术布道师）、**贾彦伟**（Kotlin 中文站负责人）；出版信息含**定价 79.00 元**、华章网站 `www.hzbook.com` 等。**其余文字为扫描残字，原文此处缺失，不做补写。**
> - 以上三页**均不含第 9 章正文内容**。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. Kotlin 三个目标平台的**编译产物**分别是什么？（Java Bytecode / JavaScript / **LLVM** → 机器码）
> 2. Kotlin-Js 标准库除了 `console`，还提供哪些原生 API 和 Kotlin 通用 API？
> 3. 为什么 `setTimeout` 在 Node.js 上不能像浏览器那样通过 `window` 调用？解决办法是什么？
> 4. `external fun` 声明中 **`dynamic`** 和 **`definedExternally`** 各表示什么？`dynamic` 的使用限制是什么？
> 5. 为什么第一个参数用 `dynamic` 而不是具体函数类型？特化版本怎么声明？
> 6. **[[Dukat]]** 是什么？它的输入、输出、安装命令、Gradle 启用配置、当时的版本号分别是？
> 7. Kotlin-Js 的 **source map** 解决什么问题？它与 Java 字节码中哪类信息（及哪个注解）作用相同？
> 8. Js 上协程依赖坐标是什么？三种调度器各自的适用环境与实现方式？
> 9. **Js 上 `Dispatchers.Default` 与 `Dispatchers.Main` 的关系**是什么？实际开发应该直接用哪个？
> 10. Promise → 协程值、Promise → `Deferred`、`Deferred` → Promise、协程 → Promise 分别用哪个 API？
> 11. Ktor Client 在 Js 上用什么发请求（Node.js）？Gradle 插件的已知缺陷与规避手段是什么？
> 12. 为什么示例中用 **`Json.nonstrict`**？
> 13. Kotlin-Native 通过什么编译链生成什么？支持哪些平台？移动端 Android / iOS 各用什么技术？
> 14. **`expect` / `actual`** 分别是什么语义？相比 Retrofit 的**反射判断平台**，它的本质改进是什么？
> 15. `expect` / `actual` 除了函数还能修饰什么？
> 16. Kotlin-Native 目前支持与哪些语言互调用？为什么**支持 C 就等于给其他语言留了口子**？前提是什么？
> 17. Js 靠 **TypeScript 声明**转换、Native 靠 **C 头文件**转换，根本原因是什么？（动态类型 vs 静态类型）
> 18. C 互调用的 5 个步骤？`.def` 文件里 `headers` / `compilerOpts.mingw` / `linkerOpts.mingw` 各写什么？生成的 Kotlin 声明长什么样？
> 19. 为什么**不建议**在 Kotlin-Native 里直接用 **pthread**？官方给的并发方案是什么？
> 20. `Worker.execute` 的**三个参数**分别是什么？`SAFE` 与 `UNSAFE` 该怎么选？SAFE 模式下任务执行体的红线是什么？
> 21. 返回值 `Future<T>` 是 Java 的 `Future` 吗？`consume { }` 看起来像回调，实际效果如何？
> 22. 什么叫**对象图（Object Graph）**？`freeze()` 有什么性质（可逆吗）？**未冻结就传入**会抛什么异常？
> 23. Kotlin-Native 并发的总原则（一句话）是什么？
> 24. `Dispatchers.Main` 在 macOS/iOS 与 Linux/Windows 上的实现差异？默认调度器目前基于什么？
> 25. Native 协程支持基本线程切换的**分支版本**是哪个？代码清单 9-26 的输出中 Thread-1/2/3 分别是什么？
> 26. 代码清单 9-27 中，`withContext` 切回来之后 `result.isFrozen` 为 **true**，再 `++result.num` 会怎样？
> 27. 作者如何为 Worker 模型辩护？为什么认为"基于 Worker 模型实现的协程 API **会更安全**"？

---

## 相关笔记

- [[Kotlin]]
- [[协程]]
- [[挂起函数]]
- [[结构化并发]]
- [[CoroutineScope]]
- [[GlobalScope]]
- [[Deferred]]
- [[Dispatchers]]
- [[Flow]]
- [[Channel]]
- [[JVM]]
- [[Ktor]]
- [[Promise]]
- [[Dukat]]
- [[Worker]]
- [[Kotlin 多平台]]
- [[expect/actual]]
- [[第8章 Kotlin 协程在 Web 服务中的应用]]

