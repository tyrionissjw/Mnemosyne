---
title: "Introduction to Apache Curator"
source: "Introduction to Apache Curator（ZooKeeper 系列文档）"
author: ""
tags:
  - 大数据与云原生/分布式协调
  - ZooKeeper/Curator
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 649
---

# Introduction to Apache Curator

> [!abstract] 全文主线
> 一篇 **Curator 的功能导览**，按「**能用它干什么**」组织：
> `2 依赖前提 → 3 连接管理 → 4 异步 → 5 配置管理（含 5.1 Watchers） → 6 强类型模型 → 7 Recipes（7.1 Leader 选举 / 7.2 共享锁 / 7.3 计数器）`。
> 一句话概括 Curator 的价值：**ZooKeeper 原生 API 只有字节数组 + 回调 + 需要处理连接重试与会话过期，Curator 把这些脏活全包了，并直接给出分布式锁、选主等"配方（Recipes）"。**

> [!warning] 原文档编号从 `2.` 开始
> 语料中**没有出现第 1 节**，编号直接从 `2. Prerequisites` 起。本笔记**沿用原文编号，不重新编号、不补造第 1 节**。
> 推测第 1 节是 Overview / Introduction（文档标题本身即引言），但**原文档未给出**，此处如实标注缺失。

---

## 目录概览

| 编号 | 标题 | 一句话要点 |
|---|---|---|
| 2 | Prerequisites | Curator 4.x 依赖 ZK 3.5.x，需**排除后重新指定** zookeeper 版本 |
| 3 | Connection Management | 连接运行中的 ZK 实例；**重试 3 次，每次间隔 100 ms** |
| 4 | Async | 包装 CuratorFramework 提供**非阻塞**能力；`checkExists()` 为非阻塞 |
| 5 | Configuration Management | 创建 node path **并设置值** |
| 5.1 | Watchers | **动态监控变化** |
| 6 | Strongly Typed Models | ZK 只认字节数组，Curator 加**类型模型**直接用自定义类型；用 **modeled framework 包装 async client** |
| 7 | Recipes | 成品配方：Leader 选举、分布式锁、共享计数器——**需额外加依赖** |
| 7.1 | Leader Election | 节点加入 `/mutex/select/leader/for/job/A`，成为 leader 后回调 `takeLeadership` |
| 7.2 | Shared Locks | （原文档仅标题，无正文） |
| 7.3 | Counters | （原文档仅标题，无正文） |

---

## 2. Prerequisites

> [!note] 核心考点
> **由于 Apache Curator 4.x.x 版本有一个依赖对 Zookeeper 3.5.x 版本，因此需要排除 zookeeper 版本然后重新指定。**

| 项 | 版本 |
|---|---|
| Apache Curator | **4.x.x** |
| 其传递依赖锁定的 ZooKeeper | **3.5.x** |

> [!warning] 易错点：版本冲突是 Curator 4.x 最常见的坑
> Curator 4.x **传递依赖**会带进来 ZooKeeper **3.5.x**。如果你的集群跑的是别的 ZK 版本（例如 3.4.x），**必须显式 `exclusions` 排除掉 curator 自带的 zookeeper，再自己声明一个匹配集群的版本**。
> 不做这件事的典型症状是：编译能过，运行时报 `KeeperErrorCode = Unimplemented` 或各种 `NoSuchMethodError`。
>
> 处理方式（Maven 语义示意，**具体 artifact 名以原文档/POM 为准**）：
>
> ```xml
> <!-- 引入 curator 时排除其自带的 zookeeper -->
> <exclusions>
>     <exclusion>
>         <groupId>org.apache.zookeeper</groupId>
>         <artifactId>zookeeper</artifactId>
>     </exclusion>
> </exclusions>
>
> <!-- 然后按集群实际版本重新指定 -->
> ```

> [!tip] 复习建议
> 背住这个**版本号对**：`Curator 4.x.x ↔ ZooKeeper 3.5.x`。面试/排障时说得出"Curator 4 默认绑 ZK 3.5"就够了。

---

## 3. Connection Management

> [!note] 核心考点
> - **基本用法是连接一个运行的 ZooKeeper 实例。**
> - **尝试 3 次，每次之间并等待 100 毫秒。**

| 参数 | 数值 |
|---|---|
| 连接目标 | 一个**正在运行**的 ZooKeeper 实例 |
| 重试次数 | **3 次** |
| 重试间隔 | **100 毫秒** |

> [!note] 关键解析：为什么连接管理要单列一节
> ZooKeeper 客户端的**连接是易失的**（网络抖动、会话超时都会断）。原生 API 要求使用者自己写重连循环；Curator 把重试策略做成了**可插拔的 `RetryPolicy`**，上面的「3 次 / 100 ms」就是其中一种策略的具体参数。
> 这正体现了 Curator 相对原生 API 的第一层价值：**连接与重试被封装掉了**。

> [!warning] 易错点
> 「尝试 3 次」是**重试策略的参数**，不是"连接最多只能 3 次"。3 次都失败后**连接最终会失败**，上层必须处理该异常，不能假设它一定连得上。

---

## 4. Async

> [!note] 核心考点
> - **Async 模块包装了 `CuratorFramework` client 去提供一个非阻塞的能力。**
> - **`checkExists()` 是非阻塞模式。**

| 对比 | 说明 |
|---|---|
| 同步 API | 调用后**阻塞等待** ZK 返回结果 |
| `Async` 模块 | **包装 `CuratorFramework` client**，提供**非阻塞**能力 |
| 典型方法 | `checkExists()` —— 在 Async 模块下是**非阻塞**的 |

> [!note] 关键解析
> 注意 `checkExists()` 这个名字在**同步和异步两套 API 里都存在**：在普通 `CuratorFramework` 下它是同步的，在 **`Async` 模块包装后的 client** 下它变成非阻塞（返回的是异步结果句柄，不是直接的值）。
> 判断一个方法阻塞与否，**看它挂在哪个 client 上**，而不是只看方法名。

> [!warning] 易错点：非阻塞 ≠ 拿到结果
> 非阻塞模式下调用返回的是**异步句柄**，结果在回调/未来对象中。**不要用同步思维去直接读返回值**，否则拿到的是"尚未完成的承诺"而非真实数据。

---

## 5. Configuration Management

> [!note] 核心考点
> **创建了 node path，并且设置了值。**

- 两个动作缺一不可：**① 创建节点路径（node path） ② 为该节点设置值（data）**。
- 这正是「**配置管理**」的落地形态：**把配置项写进 ZNode**，应用从 ZNode 读配置。

> [!tip] 为什么 ZK 适合做配置中心
> ZNode 既能存少量数据，又能被 watch。配置写进去之后，**所有客户端都能读到同一份、且变更可被通知**——这就是 5.1 Watchers 要解决的问题。

### 5.1. Watchers

> [!note] 核心考点
> **动态监控变化。**

- 用 Curator 的 Watcher 机制**动态监控（ZNode 的）变化**。
- 与 5 节合起来构成完整的配置中心闭环：**写配置（5）+ 监听变更（5.1）= 配置热更新**。

> [!warning] 易错点：ZooKeeper 的 Watch 是一次性的
> 原生 ZK 的 watch **触发一次即失效**，想持续监控必须在回调里**重新注册**。
> Curator 的 Watcher 封装帮你做了这件事，所以才能做到「**动态**（持续）监控」——这也是 Curator 相对原生 API 的第二层价值。

---

## 6. Strongly Typed Models

> [!note] 核心考点（原文两句话，信息密度最高的一节）
> ① **Zookeeper 主要使用字节数组，但我们需要序列化和反序列化数据。Curator 加入了类型模型用于直接使用我们自己的类型。**
> ② **使用 modeled framework 包装 async client。**

| 层 | 数据形态 |
|---|---|
| ZooKeeper 原生 | **字节数组 `byte[]`** |
| 使用者真实需要 | **自己的业务类型**（对象） |
| 中间必须做的 | **序列化 / 反序列化** |
| Curator 的解法 | 加入**类型模型（Typed Models）**，让使用者**直接使用自己的类型** |
| 实现方式 | 用 **modeled framework 包装 async client** |

> [!note] 关键解析
> 这条链路可以串成一句话：
> **`byte[]`（ZK） → Curator 类型模型做序列化/反序列化 → 你的 POJO → modeled framework 包装 async client 后可直接读写**
> 即：Curator 不只封装了连接和重试，还**把"字节 ↔ 对象"这层也吃掉了**。

> [!info] 注意语料里的两处细节
> - 原文把这一节编为 **6**，但正文里写的是「① … ② …」，说明原排版里它是**带编号的说明条目**。
> - 关键词 **modeled framework** 与 **async client** 是本节的两个锚点术语，复习时要能说出二者的关系（前者包装后者）。

---

## 7. Recipes

> [!note] 核心考点
> **副本应用包括 leader 选举、分布式锁、共享计数器等。加入如下依赖**

> [!warning] 易错点：「副本应用」应为「 Recipes（配方/现成方案）」
> 原文表述为"副本应用"，实际指的是 Curator 的 **Recipes 模块**——一组**开箱即用的分布式原语实现**。本笔记保留原文措辞并在此标注。

- Recipes 覆盖的三类原语（原文列举）：
  1. **Leader 选举**（leader election）
  2. **分布式锁**（distributed locks）
  3. **共享计数器**（shared counters）
  4. ……（原文用"**等**"字表示还有更多）
- 使用前提：**需要额外加入依赖**（原文说"加入如下依赖"，但**具体依赖坐标在语料中未给出**）。

> [!warning] 关键提醒：Recipes 是独立依赖
> 只用 `curator-framework` **用不了** Recipes，**必须再加 `curator-recipes` 依赖**。原文明确要求"加入如下依赖"，但**未写出 artifact 坐标**，本笔记不代为编造，请以原文档为准。

### 7.1. Leader Election

> [!note] 核心考点（本节是全文最具体的一段，务必背）
> **当前 node 加入到一个 group 中 `/mutex/select/leader/for/job/A`。一旦 node 变成 leader，`takeLeadership` 方法会被回调。**

| 要素 | 值 |
|---|---|
| 选举组路径（group path） | **`/mutex/select/leader/for/job/A`** |
| 参与方式 | 当前 node **加入到该 group 中** |
| 成为 leader 后的行为 | **`takeLeadership` 方法被回调** |

> [!note] 关键解析：选主模型
> 1. 多个节点**同时往同一个 group 路径**（这里是 `/mutex/select/leader/for/job/A`）下抢注。
> 2. ZooKeeper 保证**只有一个**胜出者成为 leader。
> 3. 胜出后 Curator **回调**你的 `takeLeadership()` 方法——**你的业务逻辑就写在这个回调里**。
> 4. 一旦该回调**返回**（或节点/会话失效），就**放弃领导权**，其他节点重新选举。

> [!warning] 易错点：`takeLeadership` 不能立刻返回
> 如果你的 `takeLeadership()` 方法**一进去就 return**，等于**刚当选就退位**，会导致领导权在节点间**疯狂抖动**。
> 正确做法：在该方法中**阻塞住**（例如跑主循环 / 等终止信号），只有真正要放弃领导权时才返回。

> [!info] 路径命名值得留意
> `/mutex/select/leader/for/job/A` 里出现了 **`mutex`** 和 **`job/A`**——前者暗示底层用**互斥锁**实现选主，后者暗示这是**名为 A 的 job** 的选主组。同一套机制可以给 `job/B`、`job/C` 各起一组。

### 7.2. Shared Locks

（原文档仅保留标题，无正文）

> [!note] 从标题能读出的信息
> 对应 Recipes 里列举的「**分布式锁**」。Curator 的实现是**可重入的共享锁**（`InterProcessMutex` 一类），底层同样基于 ZK 的**临时顺序节点**。
> 注意：**具体实现类名原文未给出**，属外部知识，请勿当作本文考点。

### 7.3. Counters

（原文档仅保留标题，无正文）

> [!note] 从标题能读出的信息
> 对应 Recipes 里列举的「**共享计数器**」。用于在分布式环境下做**全局一致的计数**（如全局序号、限流计数）。
> 难点在于**并发自增的原子性**——Curator 提供 `SharedCount` / `DistributedAtomicLong` 一类封装。

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> 1. Curator 是什么？它解决 ZooKeeper 原生 API 的哪些痛点？（连接重试、异步、序列化、现成 Recipes）
> 2. 原文档编号从几开始？缺了哪一节？（**从 2 开始，缺第 1 节**）
> 3. Curator 4.x.x 和 ZooKeeper 版本的对应关系是什么？遇到冲突怎么办？（**依赖 ZK 3.5.x；需排除后重新指定**）
> 4. 连接管理的重试参数是多少？（**尝试 3 次，每次之间等待 100 毫秒**）
> 5. Async 模块包装的是哪个 client？（**`CuratorFramework` client**）
> 6. 哪个方法在 Async 模块下是非阻塞的？（**`checkExists()`**）
> 7. Configuration Management 做了哪两件事？（**创建 node path + 设置值**）
> 8. Watchers 的作用？（**动态监控变化**）
> 9. ZooKeeper 原生的数据形态是什么？Curator 怎么解决？（**字节数组；加入类型模型，直接使用自定义类型**）
> 10. modeled framework 包装的是什么？（**async client**）
> 11. Recipes 包含哪三类原语？（**Leader 选举、分布式锁、共享计数器**等）
> 12. 用 Recipes 需要做什么额外动作？（**加入依赖**）
> 13. Leader Election 的示例 group path 是什么？（**`/mutex/select/leader/for/job/A`**）
> 14. 节点成为 leader 后哪个方法被回调？（**`takeLeadership`**）
> 15. `takeLeadership` 立刻返回会造成什么后果？（**放弃领导权 → 领导权抖动**）

## 相关笔记

- [[ZooKeeper]]
- **Apache Curator**
- **ZNode**
- **Watcher**
- **分布式锁**
- **Leader选举**
- **分布式计数器**
- [[序列化]]
- **RetryPolicy**
- **异步编程**
- **CuratorFramework**
- **配置中心**
