---
title: "26-Future 模式：Proxy + Thread-Per-Message 的结合"
source: "b6d08ff799dbe564.txt"
tags:
  - 计算机基础
  - 设计模式
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 1380
---

# 26-Future 模式：Proxy + Thread-Per-Message 的结合

> [!abstract] 主线
> 原文第一句就给出了定义：**Future 模式可以简单地看成是 **代理模式**（Proxy）与 **Thread-Per-Message** 模式的结合。**
> 拆开看：
> - **Proxy 部分**：请求发生时**立刻**返回一个 `Future` 物件给客户端，它**扮演真正目标物件的替身**（像图片未加载完时先占位）
> - **Thread-Per-Message 部分**：同时**开一个新执行绪**在后台真正去生成目标物件（`RealSubject`），生成完**塞回 Future**
> - **取用时刻**：客户端真正需要时调 `getSubject()`，此时目标物件**往往已经准备好了**，直接拿走
>
> 一句话：**先给一张"提货单"（Future），后台并行生产，等你来提时货已经好了。**

> [!tip] 定位
> Future 模式属于**并发 + 创建**的交叉模式，是理解 Java `java.util.concurrent.Future` / `FutureTask` / **CompletableFuture** 的概念源头。
> 相关：**代理模式**、**Thread-Per-Message**、**Java并发**、**异步编程**。

## 本篇覆盖的原文结构

| 原文编号 | 主题 | 核心内容 |
| --- | --- | --- |
| 1 | Proxy 部分 | 用 Proxy 代替真正目标，目标生成可能费时（以内嵌图片文件为例） |
| 2 | 问题场景 | 用户快速翻页、图片很大 → 浏览到有图页会停顿 → 希望**后台持续载入** |
| 3 | Future 的完整机制 | 先给 Future 当 Proxy，同时新执行绪生成真实目标，生成后 set 进 Future，客户端需要时已就绪 |
| — | 时序图 | `Client / Server / Future / Thread / RealSubject` 五方交互 |
| — | Java 片段 | `public Future request()`：new Future → new Thread → set → return |

---

## 1. Proxy 部分：为什么需要"替身"

> [!note] 原文要点（编号 1）
> 在 Proxy 模式中，**用一个 Proxy 来代替真正的目标（Subject）生成**，因为**目标的生成可能是费时的**。

原文举的例子（记住它，它是本模式的经典类比）：

> 在**开启一个内嵌图片的文件**中，希望程式**尽快完成开启文件的动作**，并显示一个可接受的画面给使用者看；
> 在**还不需要看到图片的页面**中先使用 **Proxy 代替真正的图片载入**，
> **只有在真正需要看到图片时**，才由 **Subject 物件载入真正的图片**。

| 阶段 | 谁在工作 | 用户感受 |
| --- | --- | --- |
| 文件刚打开 | **Proxy**（占位） | 立刻看到画面，无等待 |
| 翻到有图片的页 | **RealSubject**（真图） | 才开始真正载入 |

> [!tip] 一句话总结 Proxy 部分
> **把"费时的加载"推迟到"不得不需要的那一刻"**——这就是虚拟代理（Virtual Proxy）的思路，也是 Future 的前半身。

---

## 2. 问题场景：光有 Proxy 还不够

> [!note] 原文要点（编号 2）
> 使用者可能**快速翻页浏览**文件，而**图片档案很大**，如此在**浏览到有图片的页数时**就会导致图片载入，因而造成使用者浏览文件时**有停顿的现象**。
> 所以我们希望：**在文件开启之后，仍有一个背景作业持续载入图片**，如此使用者在快速浏览页面时，所造成的停顿可以获得改善。

> [!warning] 这里暴露了"纯 Proxy"的短板
> 纯虚拟代理是**懒加载（lazy）**：你不翻到那页，它就不加载；你一翻到，**还是得现场等**。
> 对"大图 + 快速翻页"这种场景，懒加载只是把等待**挪了个位置**，并没有消除。
>
> **改进方向**：文件一打开就**启动后台作业持续载入**——这就是 **Thread-Per-Message**：**一个请求 = 一条新执行绪去干活。**
> Future 模式正是把"Proxy 立即返回"和"Thread 后台生成"**合在一起**。

---

## 3. Future 模式的完整机制

> [!abstract] 原文要点（编号 3）——本模式最核心的一段，建议逐句背
> Future 模式在**请求发生时**，会**先产生一个 Future 物件**给发出请求的客户，它的作用**就像是 Proxy 物件**；
> **而同时间**，真正的目标物件之生成，**由一个新的执行绪持续进行**（即 **Thread-Per-Message**）；
> 真正的目标物件**生成之后，将之设定至 Future 之中**；
> 而当客户端**真正需要目标物件时，目标物件也已经准备好**，可以让客户提取使用。

**四个时间点的状态变化：**

| 时刻 | 发生了什么 | Future 的内部状态 |
| --- | --- | --- |
| T0 请求发生 | Server 创建 `Future` 并**立刻返回**给 Client | 空的（真实物件还没到） |
| T0 同时 | Server 启动**新执行绪**去生成 `RealSubject` | 仍是空的 |
| T1 后台完成 | 执行绪把 `RealSubject` **set 进 Future** | 已填充 |
| T2 客户端取用 | Client 调 `getSubject()` | 通常已就绪，直接返回；未就绪则**阻塞等待** |

> [!note] 三个角色
> | 角色 | 对应物 | 职责 |
> | --- | --- | --- |
> | 客户端 | `Client` | 发请求、拿 Future、事后取真实物件 |
> | 服务端 | `Server` | 立即返回 Future，并派一条执行绪去生产 |
> | 提货单 | `Future` | 持有一开始为空、后被填充的 `RealSubject` 引用 |
> | 真实目标 | `RealSubject` | 真正费时生成的物件 |
> | 生产线程 | `Thread` | 后台执行"生成真实目标"这件事 |

---

## 4. 时序图（原文原样保留）

> [!info] 图表索引：Client / Server / Future / Thread / RealSubject 时序图
> **核心结论**：Client 在 `1.request()` 之后**立刻**拿到 `Future`（即 `1.1 create()`），**不必等待** `RealSubject`；`RealSubject` 的创建（`2.create`）发生在新起的 `Thread` 上，完成后通过 `3.getRealObject` 回写 Future；最后 Client 才 `4:getSubject()` 取货。
> **这条图要读出的关键**：**请求线程与生产线程是两条线**，Client 的返回路径（`|<---Future---------|`）在生产线程还没开工时就已完成。

```text
Client					Server
	|---1.request()----->|
	|							|---1.1 create()--->Future
	|							|							  |
	|<---Future---------|---1.2 create()------|-------------------------------Thread
	|							|							  |										|
								|							  |										|-------2.create----->RealSubject
								|							  |										|<---------------------------|
								|							  |<---3.getRealObject------------|
								|							 |----------------------------------->|
					   4:getSubject()																|
```

**逐步拆解：**

| 步骤 | 图中标记 | 含义 |
| --- | --- | --- |
| 1 | `Client ---1.request()---> Server` | 客户端发起请求 |
| 1.1 | `Server ---1.1 create()---> Future` | Server **先造出 Future** |
| 1.2 | `Server ---1.2 create()---> Thread` | Server **再造一条执行绪**（Thread-Per-Message） |
| 返回 | `Client <---Future---------` | **Future 立刻返回给客户端**（注意这条箭头在 1.2 之前就完成了） |
| 2 | `Thread ---2.create-----> RealSubject` | 新执行绪**生成真实目标**（耗时动作） |
| 3 | `Thread ---3.getRealObject---> Future` | 生成完毕，**回设到 Future** |
| 4 | `4:getSubject()` | 客户端**提取真实物件** |

> [!warning] 图中第 4 步的隐藏语义
> 图里画的是"目标物件也已经准备好"的理想情况。
> 但如果客户端**提前来取**（`RealSubject` 还没 set 进 Future），`getSubject()` **必须阻塞等待**直到生产线程完成——这是 Future 语义中不可省略的一环，原文此处未展开，复习时要自己补上。

---

## 5. Java 程式片段（原文原样保留）

> 原文：*"一个简单的 Java 程式片段示范可能像是这样："*

```java
 public Future request() {
    final Future future = new Future();

    new Thread() {
        public void run() {
            // 下面这个动作可能是耗时的
            RealSubject subject = new RealSubject();
            future.setRealSubject(subject);
        }
    }.start();

    return future;
 }
```

### 要点解读

| 行 | 代码 | 作用 |
| --- | --- | --- |
| 1 | `public Future request()` | 服务端方法：**返回类型是 Future，不是 RealSubject** |
| 2 | `final Future future = new Future();` | **立刻**造一个空的 Future |
| 4-10 | `new Thread() { public void run() {...} }.start();` | **匿名 Thread 子类 + 就地启动**（Thread-Per-Message） |
| 6-7 | `RealSubject subject = new RealSubject();` | 注释明说"**下面这个动作可能是耗时的**" |
| 8 | `future.setRealSubject(subject);` | 生产完成，**回设到 Future** |
| 12 | `return future;` | **立即返回 Future**，不等 `RealSubject` |

**三个必须注意的语法/设计细节：**

1. **`final Future future` 为什么要 `final`？**
   因为它在**匿名内部类 `Thread` 的 `run()` 里被访问**。Java 7 及以前要求：被局部内部类捕获的**局部变量必须是 `final`**（Java 8 起只要是"事实上的 final"即可）。
   这是 Java 匿名内部类的硬约束，不是设计选择。

2. **`new Thread(){...}.start()` 是"匿名内部类 + 立即启动"**
   匿名子类覆写 `run()`，然后 `.start()` 启动新线程。注意是 **`start()` 不是 `run()`**——直接调 `run()` 不会开新线程，会在当前线程同步执行，**Thread-Per-Message 就失效了**。

3. **`return future` 在 `start()` 之后、不等待**
   启动线程后立刻返回，`RealSubject` 的生成在后台继续。这就是"**请求立即返回 + 后台生产**"的全部实现。

> [!note] 角色 → 代码映射
> | 概念 | 代码 |
> | --- | --- |
> | Server | `request()` 方法所在的对象（图中 Server） |
> | Future（Proxy 替身） | `new Future()` |
> | Thread（Thread-Per-Message） | `new Thread(){...}.start()` |
> | RealSubject（真实目标） | `new RealSubject()` |
> | 回设 | `future.setRealSubject(subject)` |
> | 取用 | 客户端拿到 `future` 后调 `getSubject()`（图中第 4 步） |

> [!warning] 本片段是**示意代码**，不是可直接编译的完整实现
> `Future`、`RealSubject`、`setRealSubject`、`getSubject` 都**未在语料中给出定义**，本笔记不作伪造。
> 它与 JDK 的对应：`java.util.concurrent.FutureTask` + `Callable` + `ExecutorService.submit()` 是这套思想的标准实现——`submit()` 立即返回 `Future`，任务在线程池里跑，需要结果时调 `get()`（**未完成时阻塞**）。

> [!question] 自测
> 如果 `RealSubject` 的生成耗时 5 秒，客户端在 `request()` 返回后**立刻**调用 `getSubject()`，会发生什么？
> → **阻塞等待约 5 秒**，直到后台线程 `setRealSubject` 完成后才返回。Future 模式省掉的不是"总等待时间"，而是**"从发请求到拿到返回值（提货单）之间的那段时间"**——客户端可以趁这段时间干别的事。

> [!tip] 什么时候用 / 不用 Future
> **用**：目标物件生成费时、且客户端**拿到提货单后还有别的事可做**（如继续渲染其他页面、发下一个请求）。
> **不用**：拿到结果**马上就要用**、中间无事可做——那 Future 只会把代码变复杂，直接同步调用即可。

## 复习检查清单

1. Future 模式被原文定义为哪两个模式的结合？
2. Proxy 部分在这个模式里起什么作用？举原文的图片例子说明。
3. 为什么"纯懒加载 Proxy"在快速翻页场景下不够用？
4. Thread-Per-Message 在这里负责什么？
5. 请求发生时，Server 先做什么、同时做什么？
6. 真实目标生成完之后，被 set 到哪里？
7. 客户端什么时候才提取真实物件？
8. 时序图里有哪五个参与者？
9. 图中 `1.1 create()` 与 `1.2 create()` 分别创建了什么？
10. 图中 `2.create` 发生在哪条线上（哪个线程）？
11. 图中第 3 步 `getRealObject` 的方向是从谁到谁？
12. 图中第 4 步 `getSubject()` 由谁发起？
13. 如果客户端提前来取，`getSubject()` 会怎样？原文是否展开？
14. Java 片段中 `final` 关键字为什么必须加？
15. `new Thread(){...}` 后面应该调 `start()` 还是 `run()`？调错会怎样？
16. `RealSubject subject = new RealSubject();` 这行的注释原文是什么？
17. `request()` 的返回类型是什么？为什么不直接返回 `RealSubject`？
18. Future 模式真正节省的是哪一段时间？
19. JDK 中对应这套思想的标准实现是什么？
20. 什么情况下使用 Future 反而没有收益？

## 相关笔记

- [[设计模式]]
- **Future模式**
- **代理模式**
- **Thread-Per-Message**
- **Java并发**
- **CompletableFuture**
- **异步编程**
- **FutureTask**
- **并发设计模式**
- **计算机基础**
