---
title: "第7章 Kotlin 协程在 Android 上的应用"
source: "深入理解Kotlin协程 (霍丙乾) (z-library.sk, 1lib.sk, z-lib.sk).pdf"
author: "霍丙乾"
book: "深入理解Kotlin协程"
tags:
  - 编程语言
  - Kotlin
  - 协程
  - 并发
  - 复习笔记
date: 2026-10-03
type: review-note
pages: "179-194"
status: 精读完成
rating: 核心必复习
source_chars: 16195
---

# 第7章 Kotlin 协程在 Android 上的应用（p179）

> [!abstract] 全章主线
> 前面花了大量精力介绍 Kotlin 协程的特性和用法，本章解决的是**「结合真实开发场景运用协程」** —— 以 **Android 应用开发**为背景（书中说明：**本章所探讨的内容思路同样也适用于其他 UI 平台的应用开发**）。主线是三段：
> 1. **7.1 Android 上的异步问题** —— 先剖析 UI 系统「单线程死循环」的本质矛盾，看传统方案（线程池 + `Handler`）与 RxJava 方案（以「下载」为例，`Flowable` + `sealed class` 状态建模 + 背压 `LATEST` + `dispose` 取消）各自怎么做，再指出 RxJava 的现实困境；
> 2. **7.2 协程对 UI 的支持** —— 关键在于**把协程运行与 UI 渲染结合起来**：`Dispatchers.Main`（`-android` 模块提供）、`MainScope`（主从作用域，绑 Activity 生命周期）、协程版 **AutoDispose**（`AutoDisposableJob` + `OnAttachStateChangeListener`）、以及 **Lifecycle KTX** 提供的 `lifecycleScope` / `viewModelScope`；
> 3. **7.3 常见框架的协程扩展** —— 官方只能帮我们「创建协程」，真正落地要看生态：**RxJava 互转、`ListenableFuture.await()`、Room（挂起 DAO）、coil（挂起图片加载）、Retrofit（挂起接口 / `Call.await()`）、协程风格对话框**。
>
> **一句话记忆**：Android 上用协程 = **「`Main` 调度器保 UI」+「作用域绑生命周期防泄露」+「把一切回调式 API 转成挂起函数」**。

> [!tip] 复习建议
> - 本章**版本信息很重要**，建议连同依赖坐标一起记：`kotlinx-coroutines-android:1.3.3`、`lifecycle-runtime-ktx:2.2.0`、`lifecycle-viewmodel-ktx:2.2.0`、`concurrent-futures:1.0.0`、`concurrent-futures-ktx:1.1.0-alpha01`、`io.coil-kt:coil:0.9.1`。
> - 两条「世界观」结论必须记住：**「切换线程 ≠ 异步」的充分必要条件关系**（7.3.6），以及 **konverter 思路「我支持你 = 支持几乎所有回调」**（7.3.2）。
> - 本篇语料为扫描 PDF 抽取，OCR 丢字较多（`OkHttp` 被抽成 `OkHttp` 正常、`0` 被抽成 `©`、`->` 被抽成 `➔`、`AutoDisposable` 被抽成 `AutoOisposable`）。代码块已按语义**还原 OCR 乱码**，无法判定的地方显式标注。

---

## 本章结构概览

| 编号 | 小节 | 起始页 | 一句话要点 |
|---|---|---|---|
| 7.1 | Android 上的异步问题 | p175 | UI 单线程模型的矛盾 |
| 7.1.1 | 基于 UI 的异步问题分析 | p176 | 线程池 + Handler → RxJava → 协程 |
| 7.2 | 协程对 UI 的支持 | p181 | 协程如何与 UI 渲染结合 |
| 7.2.1 | UI 调度器 | p181 | `Dispatchers.Main` + `MainScope` |
| 7.2.2 | 协程版 AutoDispose | p182 | `AutoDisposableJob` 绑 View 生命周期 |
| 7.2.3 | Lifecycle 的协程支持 | p184 | `lifecycleScope` / `viewModelScope` |
| 7.3 | 常见框架的协程扩展 | p185 | 生态适配才是落地关键 |
| 7.3.1 | RxJava 的扩展 | p185 | Flowable ↔ Flow 互转 |
| 7.3.2 | 异步组件 `ListenableFuture` | p187 | 一个 `await()` 扩展通吃回调 |
| 7.3.3 | ORM 框架 Room | p188 | 挂起 DAO 自动生成后台切换 |
| 7.3.4 | 图片加载框架 coil | p189 | 挂起 `get` / `load().await()` |
| 7.3.5 | 网络框架 Retrofit | p190 | 挂起接口定义的前世今生 |
| 7.3.6 | 协程风格的对话框 | p191 | 异步不一定切换线程 |
| 7.4 | 本章小结 | p192 | 实践性较强，多动手 |

---

## 7.1 Android 上的异步问题（p175）

> [!abstract] 主线
> 在探讨 Kotlin 协程在 Android 开发中的实践之前，需要先剖析 Android 应用开发中**需要面临的异步问题及常见的解决方法**。

### 7.1.1 基于 UI 的异步问题分析（p176）

> [!info] 「前一片段」补充（本篇语料自 p179 起，7.1.1 开篇见 p176-178）
> 书中开篇要点（据上一段语料）：Android 中大多数逻辑围绕 UI 展开，它代表了**一类 UI 应用**（包括 JavaFX、Swing 等）。**UI 系统通常是一个单线程的「死循环」，这个线程就是 UI 线程 / 主线程**。单线程的优势是**程序设计相对简单、纯计算程序对单核 CPU 使用效率高**；劣势是**耗时的 I/O 操作会导致 UI 迟滞甚至卡死**。注意书中一个关键论断：**切换线程并不是异步的必要条件** —— 常用的 `handler.post { }` **也是异步调用**，虽然没有切换线程，但因为**调用栈的切换**同样在一定程度上影响我们对逻辑执行的把控。
> 最早主要依靠**线程池**把 I/O 切到后台（**代码清单 7-1**），再在跑完之后用 **`handler.post { }`** 切回 UI 线程完成展示（**代码清单 7-2**，流程见图 7-1）：

```kotlin
// 代码清单 7-1 使用线程池切换线程
val executor = BackgroundManager.getExecutor()
executor.submit {
    ...  // IO 操作
}

// 代码清单 7-2 使用 Handler 切换到 UI 线程
executor.submit {
    val user = ...
    handler.post {
        textView.text = user.description
    }
}
```

#### RxJava 方案：以「下载」为例（p179）

> [!tip] 技术栈定位
> 本节先用 [[RxJava]] 的 `Flowable` 给出完整实现，再迁移到 [[Flow]]；而在此之前的最原始做法则是「线程池 + [[Handler]]」（见上文清单 7-1 / 7-2）。对比三者的写法是本章的核心练习。

下载这类任务的难点在于**过程是持续的、状态是多样的**。书里用 `sealed class` 给下载状态建模，**代码清单 7-6 下载状态**：

```kotlin
sealed class DownloadStatus {
    object None : DownloadStatus()
    class Progress(val value: Int) : DownloadStatus()
    class Error(val throwable: Throwable) : DownloadStatus()
    class Done(val file: File) : DownloadStatus()
}
```

> [!note] 建模要点
> **下载过程中会不断有 `Progress` 状态发送出来，下载过程的最终结果只有 `Done` 或者 `Error`。**（`None` 表示尚无下载。）

完整实现，**代码清单 7-7 RxJava 版下载函数的完整实现**：

```kotlin
fun download(url: String, fileName: String): Flowable<DownloadStatus> {
    val file = File(downloadDirectory, fileName)
    return Flowable.create<DownloadStatus>({
        val request = Request.Builder().url(url).get().build()
        val response = okHttpClient.newCall(request).execute()
        if (response.isSuccessful) {
            response.body()!!.let { body ->
                val total = body.contentLength()
                file.outputStream().use { output ->
                    val input = body.byteStream()
                    var emittedProgress = 0L
                    input.copyTo(output) { bytesCopied ->
                        val progress = bytesCopied * 100 / total
                        if (progress - emittedProgress > 5) {
                            it.onNext(DownloadStatus.Progress(progress.toInt()))
                            emittedProgress = progress
                        }
                    }
                    input.close()
                }
                it.onNext(DownloadStatus.Done(file))
            }
        } else {
            throw HttpException(response)
        }
        it.onComplete()
    }, BackpressureStrategy.LATEST).onErrorReturn {
        file.delete()
        DownloadStatus.Error(it)
    }
}
```

> [!info] 建议复习原书图表：第 180 页 - 图 7-2 RxJava 实现的下载函数的运行效果
> 核心结论：用 `Flowable` 承载下载全过程，**发送的状态采用 `LATEST` 的背压策略，因为「新状态总是会令旧状态失效」**（进度值只要最新的那个，中间进度丢掉无所谓）；下载过程中通过 `copyTo` 复制数据流并顺便算出下载进度（书中提示：**`copyTo` 的具体实现不复杂，读者可尝试自行完成**）。

RxJava 方案的三大便利：

| 能力 | 写法（清单） | 代码 |
|---|---|---|
| **取消任务** | 7-8 | `val disposable = download(...).subscribe { ... }` → **`disposable.dispose()`** |
| **切换线程** | 7-9 | `.subscribeOn(Schedulers.io())`（下载切后台）+ `.observeOn(AndroidSchedulers.mainThread())`（消费切 UI） |
| **数据流变幻** | — | **`map` / `flatMap` 做映射、`retryWhen` 做重试、`delay` 做延时** |

```kotlin
// 代码清单 7-8 下载任务的取消
val disposable = download(...).subscribe {
    ...
}
// 取消下载任务
disposable.dispose()

// 代码清单 7-9 任务执行线程的切换
download(...)
    // 下载任务切换到后台线程
    .subscribeOn(Schedulers.io())
    // 事件消费切换到 UI 线程
    .observeOn(AndroidSchedulers.mainThread())
    .subscribe {
        ...
    }
```

> [!warning] 作者对 RxJava 的**两条清醒判断**（值得复习时反复体会）
> 1. **可惜的是，想要理解它的变换并不是一件轻松的事** —— 随着了解加深你会发现它实际上是**让人闻风丧胆的函数式编程思想（Functional Programming）的应用，我们熟知的 `Observable` 其实就是一个 `Monad`**。基于此有理由相信**不少人并没有真正掌握 RxJava**。
> 2. 于是令人咋舌的事情发生了：**RxJava 在火了一段时间之后，彻底沦为一个线程切换的工具**，很多人甚至以为它只是一个线程框架，以至于有同行发文建议大家不要用它（参见**「我为什么不再推荐 RxJava」**：`https://juejin.im/post/scd04b6e5l882550e53fdfa2`）。
>
> 但作者随后给出了公允的结论：**RxJava 非常优秀，它解决了不少简单回调无法直接解决的问题；合理运用它可以减少回调的层次，并在一定程度上降低程序的复杂度。如果项目中存在客观原因而无法使用 Kotlin 协程，我个人仍然是推荐使用 RxJava 来解决异步问题的。**
> 补充：**RxJava 无法彻底消除回调，但这也本不应该是一个框架能够做到的。**

---

## 7.2 协程对 UI 的支持（p181）

> [!abstract] 主线
> 想要用协程解决 Android 开发中的异步问题，**关键在于如何将协程的运行与 UI 的渲染结合起来**。

### 7.2.1 UI 调度器（p181）

在 Android 中使用协程框架，**除核心模块外还需要引入**：

```text
org.jetbrains.kotlinx:kotlinx-coroutines-android:1.3.3
```

> [!note] 它提供了 **`Dispatchers.Main` 在 Android 上的实现**（呼应 6.1.3：**`Main` 会根据平台被初始化为对应 UI 线程的调度器**）。**代码清单 7-10 启动调度到 UI 线程上的协程**：

```kotlin
// 代码清单 7-10
button.setOnClickListener {
    GlobalScope.launch(Dispatchers.Main) {
        ...  // 调度到 UI 线程上
    }
}
```

> [!warning] 只解决了一半问题
> 「调度到 UI」的问题解决了，但**还需要把协程与 UI 的生命周期关联起来，避免内存泄露**。

框架还提供了一个函数 **`MainScope`**，**它可以创建一个基于 UI 调度器的主从作用域**（呼应 5.7.8 的 `supervisorScope` 思路：单个子协程失败不影响其他协程），用法如**代码清单 7-11 将协程作用域与 UI 的生命周期绑定到一起**：

```kotlin
class ScopedActivity : AppCompatActivity() {
    private val mainScope by lazy { MainScope() }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_scoped)
        button.setOnClickListener {
            mainScope.launch {
                ... // 调度到 UI 线程
            }
        }
    }

    override fun onDestroy() {
        super.onDestroy()
        // 用完销毁
        mainScope.cancel()
    }
}
```

> [!note] 作用域的收益（一句话）
> **作用域的好处就是可以方便地绑定到 UI 组件的生命周期上，在 Activity 销毁的时候直接取消，所有该作用域启动的协程就会被取消。**

### 7.2.2 协程版 AutoDispose（p182）

> [!abstract] 问题
> 尽管有了作用域就能实现协程与 UI 的关联，**不过在每个 Activity 或 Fragment 中手动创建一个 `MainScope` 似乎并不是什么好办法**。

RxJava 也面临同样的问题：最初不少开发者的做法是**用一个 List 持有所有任务，在 UI 销毁时遍历该 List 并取消任务** —— **这个做法虽然有效，但是实在笨拙**。于是 Uber 的开发者给出了更高明的方案 **AutoDispose**（`https://github.com/uber/AutoDispose`）：**使用该框架可以方便地将异步任务绑定到 View 上，当 View 从窗口上被移除的时候立即取消对应的任务**。

按同样的思路优化协程，希望**创建协程后调用 `asAutoDisposable` 即可**，改造后的效果见**代码清单 7-12 自动取消的协程**：

```kotlin
// 代码清单 7-12
button.setOnClickListener {
    GlobalScope.launch(Dispatchers.Main) {
        ... // 调度到 UI 线程上
    }.asAutoDisposable(it)
}
```

> [!note] 注意：**我们把创建的协程绑定到了 `OnClickListener` 的 `onClick` 参数 `it`（也就是 `button`）上。**

`asAutoDisposable` 实际上**创建了一个新的 Job**，这一点与 Uber 的 AutoDispose 做法类似。真正的实现类是 **`AutoDisposableJob`**，**代码清单 7-13 通过监听 View 的事件实现自动取消**：

```kotlin
fun Job.asAutoDisposable(view: View) = AutoDisposableJob(view, this)

class AutoDisposableJob(
    private val view: View,
    private val wrapped: Job
) : Job by wrapped, OnAttachStateChangeListener {

    override fun onViewAttachedToWindow(v: View?) = Unit

    override fun onViewDetachedFromWindow(v: View?) {
        cancel()
        view.removeOnAttachStateChangeListener(this)
    }

    private fun isViewAttached() =
        (Build.VERSION.SDK_INT >= Build.VERSION_CODES.KITKAT
            && view.isAttachedToWindow) || view.windowToken != null

    init {
        if (isViewAttached()) {
            view.addOnAttachStateChangeListener(this)
        } else {
            cancel()
        }
        invokeOnCompletion {
            view.post {
                view.removeOnAttachStateChangeListener(this)
            }
        }
    }
}
```

> [!note] 机制拆解
> - **自动取消的关键就是 `OnAttachStateChangeListener`** —— **当 View 被移除时，这个 View 的生命周期通常也就结束了，因此就可以将所有有关的协程都取消掉**；
> - 通过 **`Job by wrapped`（接口代理）** 实现对原 Job 的静态代理：外部拿到的仍是一个功能完整的 Job，但额外附带了自动取消能力（呼应第 5 章 `CancellableContinuation` 用的 `by continuation` 技巧）；
> - `init` 里做一次检查：**View 已 attach → 注册监听；否则直接 `cancel()`**；
> - `invokeOnCompletion` 里通过 **`view.post { remove... }`** 把监听器摘掉，避免泄漏。
> - ** ROM 兼容判断**：`isViewAttached()` 用 `SDK_INT >= KITKAT` 决定是否用 `view.isAttachedToWindow`，低版本退化为 `view.windowToken != null`。

> [!info] 开源信息
> 这个小功能在项目 **kotlin-coroutines-android**（`https://github.com/enbandari/kotlin-coroutines-android`）中开源，可添加依赖使用：
> ```text
> com.bennyhuo.kotlin:coroutines-android-autodisposable:1.0
> ```

### 7.2.3 Lifecycle 的协程支持（p184）

> [!abstract] 主线
> **Android 官方对于协程的支持也是非常积极的** —— **KTX 已经为 Jetpack 的 [[Lifecycle]] 相关组件提供了绑定了 UI 生命周期的作用域（[[ViewModel]] 同样适用）供我们直接使用**。

添加 Lifecycle 基础组件后，再添加：

```text
androidx.lifecycle:lifecycle-runtime-ktx:2.2.0
```

`lifecycle-runtime-ktx` 提供了 **`LifecycleCoroutineScope`** 类及其获取方式 —— **可以直接在 `MainActivity` 中使用 `lifecycleScope` 获取该实例**，见**代码清单 7-14 使用 lifecycleScope 来创建协程**：

```kotlin
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        button.setOnClickListener {
            lifecycleScope.launch {
                ... // 执行协程体
            }
        }
    }
}
```

> [!note] 为什么 MainActivity 能直接写 `lifecycleScope`？ —— 因为 **MainActivity 的父类实现了 `LifecycleOwner` 接口**，而 **`lifecycleScope` 正是它的扩展成员**。

想在 **ViewModel** 中使用作用域，需要另外添加：

```text
androidx.lifecycle:lifecycle-viewmodel-ktx:2.2.0
```

**代码清单 7-15 使用 viewModelScope 创建协程**：

```kotlin
class MainViewModel : ViewModel() {
    fun fetchData() {
        viewModelScope.launch {
            ... // 执行协程体
        }
    }
}
```

> [!note] 取消时机（必记）
> **`ViewModel` 的作用域会在它的 `clear` 函数调用时取消**（对比：Activity 的作用域在 `onDestroy` 级别随 Lifecycle 销毁）。

| 作用域 | 提供依赖 | 绑定到谁 | 取消时机 |
|---|---|---|---|
| `MainScope()` | `kotlinx-coroutines-android` | 自己维护的 UI 作用域 | **手动 `cancel()`**（通常在 `onDestroy`） |
| `lifecycleScope` | `lifecycle-runtime-ktx:2.2.0` | Activity / Fragment（`LifecycleOwner`） | 随 **Lifecycle 销毁**自动取消 |
| `viewModelScope` | `lifecycle-viewmodel-ktx:2.2.0` | ViewModel | **`ViewModel.clear()` 时**取消 |
| `AutoDisposableJob` | `coroutines-android-autodisposable:1.0` | 任意 View | **View detach 时**取消 |

---

## 7.3 常见框架的协程扩展（p185）

> [!abstract] 主线
> 如果想用协程改造程序，**除了官方的支持还是不够的 —— 官方只能帮我们创建协程，而问题的关键在于如何用协程来实现我们的需求**。所以要看生态各自的协程扩展。

### 7.3.1 RxJava 的扩展（p185）

> [!note] 迁移前提
> **如果大家的程序已经用 RxJava 改造过了，那么想要引入协程并不是什么难事。**

`Flowable` 与 `Flow` 可以直接互转，只需添加：

```text
org.jetbrains.kotlinx:kotlinx-coroutines-reactive:1.3.3
```

**代码清单 7-16 RxJava 的 Flowable 转换为协程的 Flow**：

```kotlin
Flowable.create<Int>({ emitter ->
    ...
}, BackpressureStrategy.LATEST)
    .asFlow()
```

> [!note] **`asFlow` 是 `Publisher` 接口的扩展**（`Flowable` 本身实现了 `Publisher` 接口，所以能直接转）；类似地，**`Flow` 也可以通过 `asPublisher` 转成 `Publisher`**。


要想获得更多功能，可以直接添加：

```text
org.jetbrains.kotlinx:kotlinx-coroutines-rx2:1.3.3
```

> [!note] 它提供了：
> 1. **将 Flow 直接转换为 `Flowable` 或 `Observable` 的扩展函数**；
> 2. **用协程的方式构造 RxJava 对象的 API**，如**代码清单 7-17 通过协程创建 RxJava 的 Flowable**：

```kotlin
rxFlowable {
    repeat(10) {
        send(it)
    }
}.subscribe {
    println(it)
}
```

> 其中 **`rxFlowable` 创建了一个 `Flowable` 对象，但它的参数却是一个「Receiver 为 `ProducerScope` 的协程体」** —— 因此**它与我们调用 `CoroutineScope.produce { ... }` 一样，可在其中直接通过 `send` 这个挂起函数来发送数据**（呼应 6.2.4 的 `produce`）。类似的还有 **`rxObservable`、`rxSingle`** 等。
> 更多内容参见：`https://github.com/Kotlin/kotlinx.coroutines/blob/master/reactive/kotlinx-coroutines-rx2/readme.md`。

> [!tip] 迁移结论
> **从 RxJava 迁移到协程的过程中，以上相互转换的能力会让整个过程比较平滑。** 不难发现，从某些角度来看**二者的设计也极为相似**，可以轻松地用协程的 Flow **基于类似的思路**重写 RxJava 编写的逻辑。

同一个「下载」例子用 Flow 重写，**代码清单 7-18 协程的 Flow 版本下载函数的完整实现**：

```kotlin
fun download(url: String, fileName: String): Flow<DownloadStatus> {
    val file = File(downloadDirectory, fileName)
    return flow {
        val request = Request.Builder().url(url).get().build()
        val response = okHttpClient.newCall(request).execute()
        if (response.isSuccessful) {
            response.body()!!.let { body ->
                val total = body.contentLength()
                file.outputStream().use { output ->
                    val input = body.byteStream()
                    var emittedProgress = 0L
                    input.copyTo(output) { bytesCopied ->
                        val progress = bytesCopied * 100 / total
                        if (progress - emittedProgress > 5) {
                            emit(DownloadStatus.Progress(progress.toInt()))
                            emittedProgress = progress
                        }
                    }
                    input.close()
                }
                emit(DownloadStatus.Done(file))
            }
        } else {
            throw HttpException(response)
        }
    }.catch {
        file.delete()
        emit(DownloadStatus.Error(it))
    }.conflate()
}
```

| RxJava（清单 7-7） | 协程 Flow（清单 7-18） | 备注 |
|---|---|---|
| `Flowable.create(..., BackpressureStrategy.LATEST)` | `flow { ... }` + **`.conflate()`** | **背压策略 `LATEST` 等价地用 `conflate` 代替** |
| `it.onNext(...)` | **`emit(...)`** | 逐个替换 |
| `it.onComplete()` | **不需要**（Flow 体结束即完成） | — |
| `onErrorReturn { ... }` | **`catch { ... }`** | 注意 Flow 里是 `catch` 而非「返回某个值的 onErrorReturn」，要实现同效果需在其中 `emit(DownloadStatus.Error(it))` |
| `disposable.dispose()` 取消 | **取消所在协程即可**（呼应 6.3.7） | Flow 本身没有取消 API |
| `subscribeOn` / `observeOn` | **`flowOn` / collect 所在协程的调度器**（呼应 6.3.2） | — |

> [!note] 作者的总结
> **我们发现只需要将 `it.onNext` 替换为 `emit`、`onErrorReturn` 替换为 `catch`、背压策略 `LATEST` 等价地用 `conflate` 来代替，逻辑的主体并未发生实质性的变化。可以说，在熟悉了协程的工作机制之后，从 RxJava 向协程迁移是非常容易的。**

### 7.3.2 异步组件 ListenableFuture（p187）

> [!abstract] 主线
> 过去用回调设计 API 时，**不同业务需求场景差异较大，因此回调的设计也是层出不穷**。为了**统一回调的 API 设计**，Jetpack 提供了从 Guava 移植出来的组件 **`concurrent-futures`**：

```text
androidx.concurrent:concurrent-futures:1.0.0
```

它提供 **`ListenableFuture`**，可以用 **`CallbackToFutureAdapter.getFuture`** 把任意类型的回调转换成一个 `ListenableFuture` 实例，**方便统一 API 的设计风格**。**代码清单 7-19 将任意回调转换为 ListenableFuture**（把 Retrofit 的 Callback 风格转过去）：

```kotlin
val listenableFuture = CallbackToFutureAdapter.getFuture<GitUser> { completer ->
    val call = gitHubServiceApi.getUserCallback(userLogin)
    completer.addCancellationListener(
        Runnable { call.cancel() }, DirectExecutor.INSTANCE
    )
    call.enqueue(object : Callback<GitUser> {
        override fun onFailure(call: Call<GitUser>, t: Throwable) {
            completer.setException(t)
        }
        override fun onResponse(
            call: Call<GitUser>,
            response: Response<GitUser>
        ) {
            if (!response.isSuccessful) {
                completer.setException(HttpException(response))
            } else {
                response.body()?.let(completer::set)
                    ?: completer.setException(NullPointerException())
            }
        }
    })
}
```

> [!note] 两条要点
> - 这是一个**将 Retrofit 的 Callback 风格 API 转换成 `ListenableFuture`** 的例子，**它的写法与我们熟悉的「回调转协程」的写法如出一辙**（`setException` ↔ 抛异常、`completer::set` ↔ `resume`）；
> - **`ListenableFuture` 比 `Future` 优越的地方主要体现在它支持注册完成回调**，而**无须像 `Future` 那样直接调用 `get` 然后只能阻塞等待**。

> [!warning] 必须理解的推理（本章最漂亮的一段）
> 当然，**从碎片化的回调设计到统一的回调设计并不是重点**。重点是：
> **「你既然可以转换别人，我自然也就可以转换你 —— 你可以转换任意回调，所以只要我支持你，就等同于支持了几乎所有的回调。」**
> KTX 的设计者们想必正是洞察了这一点，**他们为 `ListenableFuture` 添加了一个 `await()` 扩展，就完成了回调向协程 API 的转换**：

```kotlin
val gitUser = listenableFuture.await()
```

> 需要引入：`androidx.concurrent:concurrent-futures-ktx:1.1.0-alpha01`。

### 7.3.3 ORM 框架 Room（p188）

> [!tip] 关联
> ORM 框架 [[Room]] 的挂起 DAO 是「第三方库自带协程适配」的样板案例，可与 [[Retrofit]]、coil 的写法横向对比。

Room 是 Jetpack 中的 ORM 框架，**提供对事务的支持及 DAO 的生成机制等能力，主要用于简化 Android 中对 SQLite 的访问**。

**代码清单 7-20 user 表的实体类**：

```kotlin
@Entity(tableName = "user", primaryKeys = ["id"])
data class User(
    @ColumnInfo(name = "id") val id: Long,
    @ColumnInfo(name = "name") val name: String,
    @ColumnInfo(name = "age") val age: Int
)
```

**代码清单 7-21 user 表的访问类**：

```kotlin
@Dao
interface UserDao {
    @Insert
    suspend fun insert(user: User)

    @Query("SELECT * from user")
    fun listUsers(): List<User>
}
```

> [!note] 两条要点
> - **`UserDao` 的实现类不需要开发者自己定义，编译时 Room 会使用注解处理器自动生成**；
> - 由于**数据库读写是 I/O 操作，可能会阻塞**，因此 **`UserDao` 的函数不能在 UI 线程上运行**。

> [!warning] 关键对比：`insert` vs `listUsers`
> 请注意这两个接口函数**声明的不同**：**`insert` 是挂起函数，`listUsers` 则不是** —— 这自然就表明**前者是非阻塞 API，后者是阻塞 API**。

Room 支持挂起函数，**对于可挂起的接口函数，生成的实现与普通函数是不同的**：

```java
// 代码清单 7-22 可挂起的 insert 函数的实现
@Override
public Object insert(final User user, final Continuation<? super Unit> p1) {
    return CoroutinesRoom.execute(_db, true, new Callable<Unit>() {
        @Override
        public Unit call() throws Exception {
            ... // 真正的插入逻辑
            return Unit.INSTANCE;
        }
    }, p1);
}

// 代码清单 7-23 listUsers 函数的实现（节选，原文此处有 OCR 缺行）
@Override
public List<User> listUsers() {
    final String _sql = "SELECT * from user";
    final Cursor _cursor = DBUtil.query(_db, _statement, false, null);
    try {
        final List<User> _result = new ArrayList<User>(_cursor.getCount());
        while (_cursor.moveToNext()) {
            ...
            _result.add(_item);
        }
        return _result;
    } finally {
        _cursor.close();
        _statement.release();
    }
}
```

> [!note] 结论（复习重点）
> **`insert` 的实现中，Room 已经帮我们切换到了后台线程，避免了阻塞调用时所在的线程**；**`listUsers` 则直接调用，因此需要调用者自行处理线程切换，避免阻塞当前线程。**
> 也正因为如此：**Room 生成的挂起函数会在 I/O（或指定）线程池上执行查询/事务，调用方可以安全地放在 `Dispatchers.Main` 上调用。**

> [!warning] 原文此处缺失标注
> 代码清单 7-22 / 7-23 中间的若干行（插入逻辑体、`while` 循环体内构造 `_item` 的代码）在语料中被 OCR 乱码/缺行覆盖，**以上代码块保留可辨识的骨架结构，缺失部分不做补写**。

### 7.3.4 图片加载框架 coil（p189）

> [!abstract] 主线
> 图片加载**既涉及本地文件的读写，也涉及远程服务的请求**，因此**支持可挂起的图片加载也是必要的**。

**coil** 框架（`https://github.com/coil-kt/coil`）提供了丰富的图片加载能力，同时**提供了完善的可挂起的图片加载 API**。先添加依赖：

```text
io.coil-kt:coil:0.9.1
```

**代码清单 7-24 使用 coil 下载图片**：

```kotlin
lifecycleScope.launch {
    val drawable = Coil.get("https://some_url.com/image.png")
    ... // 使用这张图片
}
```

> [!note] **`get` 是一个挂起函数，它为我们隐藏了后台加载的细节。**

想直接把一张图片加载到一个 `ImageView` 中，可以用 `ImageView` 的扩展函数 **`load`**，**它的返回值的 `await` 函数是一个挂起函数**。**代码清单 7-25 ImageView 加载图片的扩展函数**：

```kotlin
lifecycleScope.launch {
    imageView.load("...").await()
}
```

### 7.3.5 网络框架 Retrofit（p190）

> [!abstract] 主线
> **Retrofit**（`https://github.com/square/retrofit`）是**最早一批开始支持 Kotlin 协程的框架**，这与它的主要贡献者 **Jake Wharton** 有很大关系（他是最早的 Kotlin 开发者和社区贡献者之一，当时在 Google 从事 Android 系统框架的 Kotlin 相关开发工作）。

> [!warning] 一段值得记住的历史（失败的方案）
> Jake Wharton 最早试图通过编写 **`retrofit2-kotlin-coroutines-adapter`**（`https://github.com/JakeWharton/retrofit2-kotlin-coroutines-adapter`）来提供**网络请求结果类型对 `Deferred` 类型的支持**。
> 但失败原因是：**`Deferred` 在创建时无法获取到外部的作用域，导致自身被迫成为根协程，从而无法响应外部协程的取消**。
> 详情参见 **Issue #32: Cancelling a Job doesn't cancel the call**（`https://github.com/JakeWharton/retrofit2-kotlin-coroutines-adapter/issues/32`）。
> → **这道题的本质就是 5.7 的「结构化并发」：没有父子关系，取消就无法传播。**

后来随着协程逐步成熟，Retrofit 提供了**内置的协程方案，主要有两种方式**：

| 方式 | 说明 | 代码清单 |
|---|---|---|
| **① 直接支持挂起函数** | 接口方法直接声明为 `suspend fun` | 7-26 |
| **② 为原有的 `Call` 类型添加 `await` 等扩展** | **这个思路也是大多数框架的选择** | 7-27 |

**代码清单 7-26 挂起函数的接口定义**：

```kotlin
interface GitHubServiceApi {
    @GET("users/{login}")
    suspend fun getUserSuspend(@Path("login") login: String): GitUser
}
```

**代码清单 7-27 常规的接口函数定义**：

```kotlin
interface GitHubServiceApi {
    @GET("users/{login}")
    fun getUserCallback(@Path("login") login: String): Call<GitUser>
}
```

使用时再调用 `await` 转换成协程即可：

```kotlin
val gitUser = gitHubServiceApi.getUserCallback("bennyhuo").await()
```

### 7.3.6 协程风格的对话框（p191）

> [!abstract] 主线
> 前面探讨的主要是**以切换到后台线程为目的**的异步操作，但我们要清楚：**异步不一定要切换线程，关键是要切换函数调用栈**。**对话框就是这样一个例子** —— 作为 UI 组件它**必须运行在 UI 线程上**，却因为需要等待用户操作而提供了诸如取消、确认等回调，**这些同样可以用协程来简化**。

**代码清单 7-28 协程版的对话框**：

```kotlin
suspend fun Context.alert(title: String, message: String): Boolean =
    suspendCancellableCoroutine { continuation ->
        AlertDialog.Builder(this)
            .setNegativeButton("No") { dialog, which ->
                dialog.dismiss()
                continuation.resume(false)
            }
            .setPositiveButton("Yes") { dialog, which ->
                dialog.dismiss()
                continuation.resume(true)
            }
            .setTitle(title)
            .setMessage(message)
            .setOnCancelListener {
                continuation.resume(false)
            }
            .create()
            .also { dialog ->
                continuation.invokeOnCancellation {
                    dialog.dismiss()
                }
            }
            .show()
    }
```

> [!note] 设计拆解
> - 定义一个 **`alert` 函数**创建对话框，**在对话框被确认、取消、否决等情况下返回一个 `Boolean` 类型作为返回值**（Yes → `true`，No / 取消 → `false`）；
> - 用的是 **`suspendCancellableCoroutine`**（呼应 5.5.3），并在 **`invokeOnCancellation`** 里 **`dialog.dismiss()`** —— **协程取消时对话框跟着消失**，这是「回调转协程」的标准收尾动作。

**代码清单 7-29 协程版的对话框的使用**：

```kotlin
lifecycleScope.launch {
    val myChoice = alert("Warning!", "Do you want this?")
    toast("My choice is: $myChoice")
}
```

> [!note] 直接在协程中调用该函数**就可以挂起当前的调用流程**；当用户操作时，**把用户的行为转换为 Boolean 类型的结果返回** —— **如果用户点击确认按钮，`myChoice` 的值就是 `true`**。

> [!warning] 全章最需要背诵的一句（世界观级结论）
> 这个例子主要是为了进一步说明**异步与切换线程的关系**：
> **一旦线程发生切换，那么函数调用栈必然切换，自然就产生了异步操作；而异步不一定需要切换线程。因此「切换线程」是「异步」的充分不必要条件。这一点一定不能混淆。**

> [!info] 生态补充
> 类似的功能在 **Splitties**（`https://github.com/LouisCAD/Splitties`）这个项目里也有提供。**Splitties 框架由社区开发者维护，官方框架 Anko 中绝大多数的功能都可以在其中找到，因而也被开发者当作 Anko 停止维护之后的替代框架**（呼应 5.7.5 中「Anko 已停止维护」的说明）。

---

## 7.4 本章小结（p192）

> [!abstract] 小结要点
> - 本章主要**以 Android 应用开发为背景**，介绍了**实践过程中常见的异步逻辑的实现方法**，以及**如何在 Android 开发中逐步将协程投入生产的思路和方法**；
> - **本章内容实践性较强，请读者多动手实践以加深对协程的认识**。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 为什么说 UI 系统是一个「单线程死循环」？单线程模型的优势与劣势各是什么？
> 2. `handler.post { }` **没有切换线程**，为什么它也产生异步？（这是判断「线程 vs 异步」关系的关键例子）
> 3. `DownloadStatus` 这个 `sealed class` 有哪几个成员？为什么最终结果只有 `Done` / `Error`？
> 4. RxJava 版下载为什么用 **`BackpressureStrategy.LATEST`**？用协程 Flow 重写时用什么替代？
> 5. RxJava 方案里「取消任务」「切线程」「做映射/重试/延时」分别对应什么 API？
> 6. 作者怎样评价 RxJava？（既要说出它的门槛与「沦为线程切换工具」的现象，也要说出作者的公允结论）
> 7. Android 上要用 `Dispatchers.Main` 需要引入哪个模块？
> 8. `MainScope()` 创建的是什么类型的**作用域**？为什么 Activity 销毁时要 `cancel()`？
> 9. AutoDispose 的原始思路是什么（Uber 的方案解决了什么痛点）？协程版 `AutoDisposableJob` 是怎么做到的？
> 10. `AutoDisposableJob` 为什么用 `Job by wrapped`？`isViewAttached()` 为什么要做 `SDK_INT >= KITKAT` 的判断？
> 11. `lifecycleScope` 依赖哪个 artifact？为什么 `MainActivity` 里能直接调用它？
> 12. `viewModelScope` 依赖哪个 artifact？什么时候被取消？
> 13. 把 `MainScope` / `lifecycleScope` / `viewModelScope` / `AutoDisposableJob` 的「绑定对象 + 取消时机」列成表格。
> 14. RxJava 与协程互转需要哪些依赖？`Flowable → Flow` 用什么扩展？`Flow → Publisher` 呢？
> 15. `rxFlowable { ... }` 的协程体 Receiver 是什么？在其中怎么发送数据？类似的还有哪些构造器？
> 16. 把清单 7-7（RxJava）改写成清单 7-18（Flow），逐个 API 的对应关系是什么？
> 17. `ListenableFuture` 比 `Future` 优越在哪里？为什么「支持它就等于支持几乎所有回调」？
> 18. 用 `ListenableFuture.await()` 需要哪个依赖？
> 19. Room 的 `insert` 声明为 `suspend`、`listUsers` 不是，两者语义差别是什么？生成的实现分别是怎么处理线程的？
> 20. coil 加载图片的两个挂起 API 分别怎么写？
> 21. Retrofit 历史上那个失败适配器（`retrofit2-kotlin-coroutines-adapter`）失败的根本原因是什么？它和第 5 章哪个概念直接对应？
> 22. Retrofit 现在支持协程的两种方式分别怎么写（给出接口定义代码）？哪种是大多数框架的选择？
> 23. 协程版对话框为什么能用 `suspendCancellableCoroutine` 实现？`invokeOnCancellation` 里做了什么？
> 24. 「切换线程」与「异步」的充分必要关系到底怎么说？（必背）
> 25. Anko 停止维护之后，社区推荐用什么替代？

## 相关笔记

- [[Kotlin]]
- [[协程]]
- [[挂起函数]]
- [[Android]]
- [[Dispatchers]]
- [[CoroutineScope]]
- [[结构化并发]]
- [[Flow]]
- [[Channel]]
- [[CancellableContinuation]]
- [[Job]]
- [[Deferred]]
- [[第5章 Kotlin 协程框架开发初探]]
- [[第6章 Kotlin 协程的官方框架]]
