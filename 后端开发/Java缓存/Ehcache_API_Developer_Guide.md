---
title: Ehcache API Developer Guide
source: "Ehcache_API_Developer_Guide.pdf"
author: ""
tags:
  - 后端开发
  - 缓存
  - Ehcache
  - API
  - 复习笔记
date: 2026-09-24
type: review-note
pages: 103
status: 精读完成
rating: 核心必复习
source_chars: 176636
---

# Ehcache API Developer Guide

> [!abstract] 全文主线
> 本文档是 **Ehcache 2.10.4（Innovation Release，2017-04，Document ID: EHC-DG-2104-20170419）** 的官方开发者指南，**只讲 API 怎么用、扩展点怎么写**，不讲安装与运维（那些在 Installation / Operations / Configuration Guide 里）。
> 主线是一条「由内向外」的能力链：
> 1. **核心三件套**：**CacheManager** → [[Cache]] → **Element**（第 1 章），一切 API 的入口与载体；
> 2. **基础用法**：创建 CacheManager、装载配置、增删缓存、put/get/remove、关闭（第 2 章）；
> 3. **六种使用模式**：cache-aside / cache-as-sor / read-through / write-through / write-behind / copy cache（第 3 章），决定了「谁来负责读写 SOR」；
> 4. **四大高级能力**：**搜索API**（第 4 章）、**显式锁**（第 5 章）、**BlockingCache** 与 **SelfPopulatingCache**（第 6 章）、[[事务]]（第 7 章）；
> 5. **六大扩展点（SPI）**：**写穿**/write-behind 的 **CacheWriter**（第 8 章）、读穿的 **CacheLoader**（第 9 章）、CacheManagerEventListener（第 10 章）、**CacheEventListener**（第 11 章）、CacheExceptionHandler（第 12 章）、CacheDecorator（第 13 章）、CacheExtension（第 14 章）；
> 6. **底层机制收尾**：**缓存驱逐** 算法（第 15 章）、类加载（第 16 章）。
> 读完应能独立回答：**同一 JVM 里能不能建两个同名 CacheManager？** `put()` 一个已存在的 key 算不算 update？write-behind 的写操作在不在事务里？如何给缓存加一个可搜索属性并做范围查询？

> [!note] 适用范围
> 文档首页明确：适用于 **Ehcache Version 2.10.4 及所有后续版本**。所有 Javadoc 链接指向 `ehcache.org/apidocs/2.10.1/`，源码链接指向 `fisheye.terracotta.org` 的 `ehcache-2.10.1` 分支 —— 即**文档版本与链接版本存在 2.10.4 / 2.10.1 的小版本错位**（原文如此，非本文笔误）。

> [!info] 本篇「没有」覆盖的内容（如实标注，避免误以为遗漏）
> 用户常问的这几项**不在本 Developer Guide 的范围内**，原文未涉及，请勿在此查找：
> - `Statistics` / `SampledCacheStatistics` 的**完整属性表**（命中率、命中/未命中数、逐出数、平均 get 时间）—— 本篇仅在 8.8 出现 **`net.sf.ehcache.statistics.LiveCacheStatistics#getWriterQueueLength()`** 这一个统计方法；
> - **`getAll()`** —— 本篇只出现 **`getAllWithLoader()`**（9.1）与 `loadAll()`；
> - **JMX 管理与暴露的 MBean 属性** —— 属于 Operations Guide（第 2 章）的内容；
> - **存储分层的具体配置**（MemoryStore / DiskStore / 堆外 BigMemory 的容量与溢出规则）—— 本篇只在 1.3、15.1 从 API/驱逐角度提及，配置细节在 Configuration Guide 的 "Configuring Storage Tiers" / "Sizing Storage Tiers"。

> [!tip] 复习建议
> 本篇是 Ehcache 家族笔记里**最该反复看的一篇**（`About_Ehcache.md` 讲概念、`Ehcache_Configuration_Guide.md` 讲 XML 配置、`Ehcache_Operations_Guide.md` 讲运维，本篇讲「代码怎么写」）。
> 复习顺序建议：先背第 1-2 章的 API 骨架 → 第 3 章的模式选择 → 第 8-9 章的 **CacheWriter**/**CacheLoader** → 第 11 章事件 → 第 15 章驱逐。

---

## 目录概览

| 章 | 标题 | 页码 | 核心问题 |
|---|---|---|---|
| 1 | Key Classes and Methods | p7 | Ehcache 的核心类是哪三个？各自职责？ |
| 2 | Basic Caching | p11 | 怎么创建/装载/增删/关闭？ |
| 3 | Cache Usage Patterns | p17 | 六种使用模式如何选？ |
| 4 | Searching a Cache | p23 | 怎么让缓存可搜索、写 Query、拿结果？ |
| 5 | Using Explicit Locking | p37 | 怎么显式加锁保证一致性？ |
| 6 | Blocking and Self Populating Caches | p41 | 怎么防止 **惊群效应**（thundering herd）？ |
| 7 | Transaction Support | p45 | 全局/本地事务怎么配？失败如何恢复？ |
| 8 | Write-Through and Write-Behind Caches | p57 | CacheWriter 的 API/SPI/配置/队列监控？ |
| 9 | Cache Loaders | p67 | CacheLoader 怎么声明式/编程式配置？ |
| 10 | Cache Manager Event Listeners | p73 | CacheManager 级别事件怎么监听？ |
| 11 | Cache Event Listeners | p77 | Cache 级别事件、同步/异步、作用域？ |
| 12 | Cache Exception Handlers | p83 | 异常如何兜底？ |
| 13 | Cache Decorators | p87 | 内置装饰器有哪些？怎么创建？ |
| 14 | Cache Extensions | p93 | 扩展与装饰器/监听器有何区别？ |
| 15 | Cache Eviction Algorithms | p97 | LRU/LFU/FIFO 怎么选、怎么换？ |
| 16 | Class Loading | p101 | 插件类与 ehcache.xml 由谁加载？ |

---

### 1 Key Classes and Methods（p7）

> [!tip] 本章定位
> 全篇的「词汇表」。Ehcache 的 API 面很大，但**只有三个类是必须刻进肌肉记忆的**：**CacheManager**、[[Cache]]、**Element**。其余所有能力（搜索、事务、写穿、事件）都是挂在这三个类上的。

#### 1.1 About the Key Classes（p8）

**核心模型（一句话）**：`CacheManager` 管理若干 `Cache`，每个 `Cache` 是一个逻辑数据集（logical data set），里面装的是 `Element`——**本质就是名值对（name-value pair）**。

```
CacheManager  ──管理──▶  Cache  ──包含──▶  Element(key, value, 访问记录)
     │                     │
     │                     └─ 物理实现：in-memory(堆内/堆外) 或 on disk
     └─ 通过「名字」控制缓存的创建/访问/移除
```

| 层次 | 类 | 角色 |
|---|---|---|
| 管理器 | `CacheManager` | 缓存的容器与生命周期管理者 |
| 逻辑数据集 | `Cache` | 线程安全的一组数据元素，类比其他缓存系统里的 **cache region** |
| 原子条目 | `Element` | key + value + 访问记录（record of accesses） |

> [!note] 核心考点
> `Cache` 不只是「缓存」——原文明确说：**你可以用 Cache 对象持有任何想放在内存里的数据，而不只是"你想缓存的数据"**（`not just data that you want to cache`）。这是 Ehcache 常被当作通用内存数据结构使用的依据。
> 物理实现（in-memory / on disk）是**可插拔的存储层（stores）**，逻辑层不关心。存储层的配置细节在 Configuration Guide 的 "Configuring Storage Tiers" 一节（不在本篇）。

#### 1.2 CacheManager（p8）

##### 1.2.1 两种创建模式（p8）

**CacheManager** 支持两种创建模式：**singleton（单例）** 与 **instance（实例）**。

| 约束 | 说明 |
|---|---|
| 两种模式**可以共存于同一个 JVM** | singleton 与 instance 不互斥 |
| **同名的多个 CacheManager 不允许**共存于同一 JVM | 这是硬性规则 |
| 违反规则的后果 | `CacheManager()` 构造方法创建非单例时可能违反上述规则，**导致 `NullPointerException`** |

> [!warning] 易错点：同名 CacheManager 与 NPE
> 文档原文说得很直白：用**构造方法** `new CacheManager(...)` 创建非单例 CacheManager **可以违反「同名不得共存」这条规则**，进而抛 `NullPointerException`。
> **规避方式**：如果代码可能在同一 JVM 里创建多个同名 CacheManager，**改用静态方法 `CacheManager.create()`** —— 它在该 JVM 中若已存在同名（或默认无名）CacheManager 就直接返回它，不存在才创建。

##### 1.2.2 四种创建方法的语义对照（p8-p9）

| 方法 | 语义 |
|---|---|
| `CacheManager.newInstance(Configuration configuration)` | **解析传入的配置**：若配置里指定的名字已存在 → 返回该已存在的 CacheManager；否则创建。 |
| `CacheManager.create()` | 用**默认配置**创建**单例** CacheManager，或返回已存在的单例。**等价于 `CacheManager.getInstance()`**。 |
| `CacheManager.create(Configuration configuration)` | 用**传入配置**创建**单例** CacheManager，或返回已存在的单例。 |
| `new CacheManager(Configuration configuration)` | **创建一个新 CacheManager**；若配置中指定的名字已存在 → **抛异常**；若 `configuration` 参数为 **null** → **抛异常**。 |

对 singleton 而言：`CacheManager.create(...)` 返回**带配置名的已存在单例**（若存在），否则按传入配置创建该单例。

> [!note] 记忆口诀
> - **`newInstance` = 按配置名寻址**（有就复用，没有就建）——最安全、最常用；
> - **`create` = 单例语义**（`create()` ≡ `getInstance()`）；
> - **`new CacheManager(...)` = 强制新建**（撞名或 null 就抛异常）——最"刚"，也最容易踩坑。

##### 1.2.3 instance 模式下的两条硬约束（p9）

1. **每个 CacheManager 必须有自己的 configuration**：instance 模式下同一 JVM 可并发创建并使用多个 CacheManager，但**各自需要独立配置**。
2. **磁盘路径冲突**：若被管理的 Cache 使用 disk store，则**每个 CacheManager 配置里指定的 disk-store path 必须唯一**。
   - 原因：创建新 CacheManager 时会**检查**是否已有别的 CacheManager 占用了同一个 disk-store path。
   - 结果分两种：**取决于持久化策略**——Ehcache 会**自动解决**冲突，或者**明确告知你必须显式配置 disk-store path**。
3. **只用 memory store 的缓存没有任何特殊注意事项**。

> [!warning] 多 CacheManager + 磁盘存储 = 必查项
> 生产里若起多个 CacheManager（例如多租户、多配置隔离），**只要任何一个 Cache 开了磁盘持久化，就必须给每个 CacheManager 配不同的 `diskStore path`**。否则轻则被自动改路径（数据位置不可预期），重则启动失败要求你显式配置。

#### 1.3 Cache（p9）

[[Cache]] 是**线程安全**的、一组数据元素的逻辑表示，**类比许多缓存系统中的 cache region**。

**关键分层**：拿到 `Cache` 引用（经 CacheManager）后，执行的是**逻辑动作**；这些动作的**物理实现被下放（relegated）到 stores**（MemoryStore / DiskStore / 堆外）。存储分层配置见 Configuration Guide 的 "Configuring Storage Tiers"。

**Cache 的实例化方式与限制**：

| 方式 | 说明 |
|---|---|
| 由配置实例化 | `ehcache.xml` 或编程式 `Configuration` |
| 用 `Cache()` 构造方法 | 编程式创建 |
| **必须靠配置设置的特性** | **Automatic Resource Control (ARC) 相关的 sizing**、**pinning（钉住）** —— 这两类特性**只能用配置设置**，不能靠构造方法 |

> [!warning] 易错点
> 想调「按资源（字节数）自动 sizing」或「把某些元素钉在内存里不被驱逐」？**只能用配置**，别指望 `new Cache(...)` 的构造参数能配。

**Cache 方法分三类（按用途记）**：

| 类别 | 典型方法 | 作用 |
|---|---|---|
| 获取缓存自身信息 | `getCacheManager()`、`isNodeBulkLoadEnabled()`、`isSearchable()` | 反问缓存的归属/批量加载开关/是否可搜索 |
| **缓存级**操作 | `flush`、`load`、`initialize`、`dispose` | 对整个缓存生效，不针对单条数据 |
| **元素级**操作 | `get`、`set`、`remove`、`replace` | 读写删改单条数据 |
| 获取元素信息 | `isExpired`、`isPinned` | 判断某元素是否过期/被钉住 |

> [!note] 核心考点
> `isSearchable()` 与 `isNodeBulkLoadEnabled()` 是**判断当前缓存能力开关**的入口——写通用代码（比如"能搜就搜，不能搜就全量遍历"）前先问这两个方法。

#### 1.4 Element（p10）

**Element** 是缓存中的**原子条目（atomic entry）**，包含：**key、value、访问记录（a record of accesses）**。

- Element 被 put 进缓存、从缓存 remove；
- 也可以**根据缓存设置而过期（expire）并被移除**。

##### 1.4.1 两套 API：Serializable 与 Object（p10）

| 维度 | Serializable API | Object API |
|---|---|---|
| 取值方法 | `getKey()` / `getValue()` | **`getKeyValue()` / `getObjectValue()`** |
| 存储限制 | 可存可持久化 | **非 Serializable 的 Object 只能存在堆内（heap）** |
| 越界行为 | 正常持久化 | 若尝试**持久化**非序列化对象 → **被丢弃**，只写一条 **DEBUG 级日志**，**不报错** |

> [!warning] 反直觉结论（高频考点）
> 往一个开了磁盘持久化的缓存里 `put` 一个**不可序列化**的对象：**不会抛异常、不会报错**，只会默默丢弃，并在 **DEBUG 级别**记一条日志。
> 这意味着：如果日志级别设为 INFO，**这个数据丢失是静默的**。排查"数据莫名消失"时务必先把 Ehcache 日志开到 DEBUG，并确认 value 实现了 `Serializable`。

> [!note] 记忆点
> **两套 API 除「返回方法」外完全相同**——`getKeyValue()`/`getObjectValue()` 对应替换 `getKey()`/`getValue()`。

---

### 2 Basic Caching（p11）

> [!tip] 本章定位
> 「Hello World + 生命周期」。Ehcache **所有 API 用法都从创建 CacheManager 开始**（原文第一句：`All usages of the Ehcache API start with the creation of a CacheManager.`）。本章覆盖：创建 → 装载配置 → 增删缓存 → 基本操作 → 关闭 → 参考测试。

#### 2.1 Creating a CacheManager（p12）

##### 2.1.1 Singleton versus Instance（p12）

**① 单例 + 默认配置，然后列出缓存名：**

```java
// 用默认配置创建单例 CacheManager（无返回值使用）
CacheManager.create();
// 通过 getInstance() 拿回该单例，列出它管理的所有缓存名
String[] cacheNames = CacheManager.getInstance().getCacheNames();
```

**② 实例 + 默认配置，然后列出缓存名：**

```java
// newInstance() 返回新建（或已存在）的 CacheManager 引用
CacheManager.newInstance();
String[] cacheNames = manager.getCacheNames();   // 原文此处 manager 未声明
```

> [!warning] 原文瑕疵（如实标注）
> 上面第 ② 段示例代码里直接使用了 `manager.getCacheNames()`，但**前文并未声明 `manager` 变量**（应为 `CacheManager manager = CacheManager.newInstance();`）。这是官方原文的笔误，实际编码请自行补全声明。

**③ 两个 CacheManager、各用不同配置：**

```java
// 分别用两份不同配置文件创建两个 CacheManager（instance 模式的典型用法）
CacheManager manager1 = CacheManager.newInstance("src/config/ehcache1.xml");
CacheManager manager2 = CacheManager.newInstance("src/config/ehcache2.xml");
String[] cacheNamesForManager1 = manager1.getCacheNames();
String[] cacheNamesForManager2 = manager2.getCacheNames();
```

> [!note] 与 1.2.3 呼应
> 这段代码正是「instance 模式下每个 CacheManager 需要自己的 configuration」的落地示例。若 `ehcache1.xml` / `ehcache2.xml` 里有 disk store，**两者的 disk-store path 必须不同**。

#### 2.2 Loading a Configuration（p12）

**原则：CacheManager 被创建时，会按提供的配置创建其中声明的缓存。**

| 配置来源 | 代码 |
|---|---|
| **classpath 中的 `ehcache.xml`**（默认） | `CacheManager manager = CacheManager.newInstance();` |
| **指定的配置文件路径** | `CacheManager manager = CacheManager.newInstance("src/config/ehcache.xml");` |
| **classpath 中的配置资源（URL）** | `URL url = getClass().getResource("/anotherconfigurationname.xml");`<br>`CacheManager manager = CacheManager.newInstance(url);` |
| **InputStream** | 见下（**必须自己关流**） |

```java
// 从 InputStream 装载配置：注意流要自己关，原文用 try/finally 而非 try-with-resources
InputStream fis = new FileInputStream(
    new File("src/config/ehcache.xml").getAbsolutePath());
try {
  CacheManager manager = CacheManager.newInstance(fis);
} finally {
  fis.close();
}
```

> [!warning] 作用域陷阱
> 上面这段里 `manager` 声明在 `try` 块内，**出了 try 就用不了**。真实代码要把声明提到 try 外，或用 try-with-resources。原文的 `finally { fis.close(); }` 只是演示「流必须关闭」这一点。

#### 2.3 Adding and Removing Caches Programmatically（p13）

##### 2.3.1 Adding Caches Programmatically（p13）

> [!note] 核心前提
> **你不受限于配置里预先声明的那些缓存**——可以运行时往 CacheManager 里加。

**方式一：按名添加，配置取自 `defaultCache`**

```java
// 用 CacheManager 配置中的 defaultCache 作为模板，添加一个新缓存
manager.addCache(cacheName);
```

```java
// 完整示例：给单例 CacheManager 加一个名为 testCache 的缓存，然后再取回引用
CacheManager singletonManager = CacheManager.create();
singletonManager.addCache("testCache");
Cache test = singletonManager.getCache("testCache");
```

> [!warning] 易错点：新建的 Cache 在加入 CacheManager 之前不可用
> 原文明确：**新建的 cache 在 `addCache` 到某个 CacheManager 之前是不可用的**（`it is not usable until it has been added to a CacheManager`）。不要 `new Cache(...)` 完就直接 `put`。

**方式二：用「老式全参构造方法」创建指定配置的 Cache**

```java
CacheManager singletonManager = CacheManager.create();
// 老式构造：name, maxElementsInMemory, overflowToDisk, eternal, TTL(秒), TTI(秒)
Cache memoryOnlyCache = new Cache("testCache", 5000, false, false, 5, 2);
singletonManager.addCache(memoryOnlyCache);
Cache test = singletonManager.getCache("testCache");
```

| 位置 | 参数 | 本例取值 | 含义 |
|---|---|---|---|
| 1 | name | `"testCache"` | 缓存名 |
| 2 | maxElementsInMemory | `5000` | 堆内最大元素数 |
| 3 | overflowToDisk | `false` | 不溢出到磁盘 |
| 4 | eternal | `false` | 非永生 → 过期设置生效 |
| 5 | timeToLiveSeconds | `5` | **TTL** = 5 秒 |
| 6 | timeToIdleSeconds | `2` | **TTI** = 2 秒 |

**方式三：用 `CacheConfiguration` 流式构造（推荐）**

```java
// 创建单例 CacheManager（默认配置）
CacheManager manager = CacheManager.create();
// 用 CacheConfiguration 链式构造缓存配置
Cache testCache = new Cache(
  new CacheConfiguration("testCache", maxEntriesLocalHeap)
    .memoryStoreEvictionPolicy(MemoryStoreEvictionPolicy.LFU)   // 内存驱逐策略用 LFU
    .eternal(false)                                             // 非永生
    .timeToLiveSeconds(60)                                      // TTL 60 秒
    .timeToIdleSeconds(30)                                      // TTI 30 秒
    .diskExpiryThreadIntervalSeconds(0)                         // 磁盘过期线程间隔
    .persistence(new PersistenceConfiguration()
                   .strategy(Strategy.LOCALTEMPSWAP)));         // 持久化策略：本地临时交换
manager.addCache(testCache);
```

> [!note] 核心考点：eternal 与 TTL/TTI 的交互
> `eternal(false)` 是 TTL/TTI **生效的前提**。上面这份配置里 TTL=60s、TTI=30s，意味着：**元素自创建起 60 秒后过期，或自最后一次访问起 30 秒未再被访问而过期，两者取先到者**。若把 `eternal` 设为 `true`，TTL/TTI 会被忽略（永不过期）。

> [!info] 扩展阅读
> 全量构造参数见 Javadoc：`http://ehcache.org/apidocs/2.10.1/net/sf/ehcache/Cache.html`（原文给出的链接）。

##### 2.3.2 Removing Caches Programmatically（p13）

```java
// 移除名为 sampleCache1 的缓存
CacheManager singletonManager = CacheManager.create();
singletonManager.removeCache("sampleCache1");
```

> [!warning] 注意
> `removeCache(name)` 是**按名移除**，不需要先 `getCache`。移除后该缓存的引用即失效，再次使用需重新 `addCache` 或 `getCache`。

#### 2.4 Performing Basic Cache Operations（p14）

以下示例中的 `manager` 是一个包含名为 `sampleCache1` 缓存的 CacheManager 引用。

##### 2.4.1 Obtaining a reference to a Cache（p14）

```java
// 取出配置中已预定义好的缓存 sampleCache1
Cache cache = manager.getCache("sampleCache1");
```

##### 2.4.2 Putting an Element in Cache（p14）

```java
Cache cache = manager.getCache("sampleCache1");
// Element 就是 (key, value) 对
Element element = new Element("key1", "value1");
cache.put(element);
```

##### 2.4.3 Updating an Element in Cache（p14）

```java
Cache cache = manager.getCache("sampleCache1");
cache.put(new Element("key1", "value1"));
// 再次 put 同一个 key —— 这被视为一次"更新（update）"，用于通知缓存监听器
cache.put(new Element("key1", "value2"));   // 更新 "key1" 的条目
```

> [!warning] 高频考点：put 已存在 key = update
> 原文明确：**即使调用的是 `cache.put()`，Ehcache 也知道已存在该元素，并把这次 put 当作一次 update 来处理，目的就是为了通知缓存监听器（cache listeners）**。
> 这直接影响你在 `CacheEventListener` 里收到的是 `notifyElementPut` 还是 `notifyElementUpdated`（详见第 11 章）。
> **注意**：这里没有 `putIfAbsent` 语义 —— 本篇 `Basic Caching` 章节只演示 `put`，CAS 类方法（`putIfAbsent` / `replace` / `remove(Element)` 带值版本）在 1.3 节的方法清单里以 `replace` 出现，具体契约见 Javadoc（原文未在本章展开）。

##### 2.4.4 Getting an Element from Cache（p14）

```java
// 取 Serializable 值：用 getValue()
Cache cache = manager.getCache("sampleCache1");
Element element = cache.get("key1");
Serializable value = element.getValue();

// 取非 Serializable 值：用 getObjectValue()
Cache cache = manager.getCache("sampleCache1");
Element element = cache.get("key1");
Object value = element.getObjectValue();
```

| 取值场景 | 方法 | 返回类型 |
|---|---|---|
| value 实现了 `Serializable` | `element.getValue()` | `Serializable` |
| value 是普通 Object（可能不可序列化） | `element.getObjectValue()` | `Object` |

##### 2.4.5 Removing an Element from Cache（p14）

```java
// 按 key 移除
Cache cache = manager.getCache("sampleCache1");
cache.remove("key1");
```

##### 2.4.6 Obtaining Cache Sizes（p14-p15）

| 需求 | 代码 | 返回类型 |
|---|---|---|
| 当前缓存中**元素总数** | `int elementsInMemory = cache.getSize();` | `int` |
| 当前 **MemoryStore** 中的元素数 | `long elementsInMemory = cache.getMemoryStoreSize();` | `long` |
| 当前 **DiskStore** 中的元素数 | `long elementsInMemory = cache.getDiskStoreSize();` | `long` |

```java
Cache cache = manager.getCache("sampleCache1");
int  elementsInMemory = cache.getSize();             // 缓存内元素总数
long inMemory         = cache.getMemoryStoreSize();  // 堆内（MemoryStore）元素数
long onDisk           = cache.getDiskStoreSize();    // 磁盘（DiskStore）元素数
```

> [!warning] 原文瑕疵（如实标注）
> 原文第三段示例代码写作 `long elementsInMemory = cache.getDiskStoreSize();` —— **变量名沿用 `elementsInMemory` 但实际取的是 DiskStore 数量**，属于原文笔误。本文上表与代码已按语义纠正变量名。

> [!note] 核心考点：getSize() 与分层 size 的关系
> 三个方法粒度不同：`getSize()` 是**缓存整体**元素数；`getMemoryStoreSize()` / `getDiskStoreSize()` 分别看**存储层**。开了溢出到磁盘的缓存，`getSize()` 应约等于两者之和（取决于是否同 key 双层驻留），排查"数据是不是被溢出到磁盘了"就靠对比这两个值。

#### 2.5 Shut down the CacheManager（p15）

> [!note] 核心考点
> 用完 CacheManager **应当关闭**。它**自带 shutdown hook**，但**在你的代码里显式关闭是最佳实践**（best practice）。

```java
// 关闭单例 CacheManager
CacheManager.getInstance().shutdown();

// 关闭某个 CacheManager 实例（假设引用名为 manager）
manager.shutdown();
```

| 场景 | 调用 |
|---|---|
| 单例 | `CacheManager.getInstance().shutdown()` |
| 实例 | `manager.shutdown()` |

> [!warning] 为什么要显式 shutdown（结合 Operations Guide）
> 虽然有 shutdown hook，但依赖 JVM 退出钩子意味着**磁盘存储的索引/数据可能来不及干净落盘（dirty shutdown）**。生产代码请在 `ServletContextListener.contextDestroyed`、Spring `destroy-method` 等确定点显式调用 `shutdown()`。

#### 2.6 JUnit Tests（p15）

> [!tip] 复习资源
> Ehcache **自带一套完整的 JUnit 测试套件**，它**不只是测试代码，更是 API 用法的最佳示例**（`not only tests the code, but shows you how to use the Ehcache API`）。

| 资源 | 位置 |
|---|---|
| 搜索相关单测 | `https://fisheye.terracotta.org/browse/Ehcache/branches/ehcache-2.10.1/ehcache-core/src/test/java/net/sf/ehcache/search` |
| `CacheManagerTest.java` 等 | `https://fisheye.terracotta.org/browse/Ehcache/branches/ehcache-2.10.1/ehcache-core/src/test/java/net/sf/ehcache/` |
| 离线获取 | Ehcache **tarball 里的 `src.zip`** 内含全部单测源码 |

> [!note] 复习方法
> 想看某个 API 的真实用法，最快的路径不是翻文档，而是**在 `src.zip` 里搜对应的 `*Test.java`**。本文第 4 章搜索 API 的很多细节，原文就直接指向 search 包下的单测。

---

### 3 Cache Usage Patterns（p17）

> [!tip] 本章定位
> 决定**架构**的一章：谁来负责读写 SOR（System-Of-Record，记录系统/权威数据源，通常是 DB）。选错模式，后面所有代码都会别扭。
> 六种模式：**cache-aside、cache-as-sor、read-through、write-through、write-behind、copy cache**。

#### 3.1 Supported Usage Patterns（p18）

| 模式 | 一句话定义 | 页码 |
|---|---|---|
| **cache-aside**（direct manipulation） | 应用代码**直接使用**缓存，自己查缓存、自己查 SOR、自己写回 | p18 |
| **cache-as-sor** | 把缓存**当作主 SOR 用**，读写 SOR 的职责**委托给缓存** | p19 |
| **read-through** | 读缺失时由缓存**自动**去 SOR 加载（实现 `CacheEntryFactory`） | p20 |
| **write-through** | 写数据时**同线程同步**写入 SOR（实现 `CacheWriter`） | p20 |
| **write-behind**（write-back） | 写数据时**先入队，稍后异步**写入 SOR | p21 |
| **copy cache** | 通过 `copyOnRead` / `copyOnWrite` **传副本而非引用** | p21 |

> [!note] 组合关系（关键结构认知）
> `cache-as-sor` **不是第七种独立机制**，而是 **read-through + (write-through 或 write-behind)** 的**组合**。理解这层关系，六个模式就收敛成三个基本构件：**读穿（CacheEntryFactory/SelfPopulatingCache）**、**写穿/写后（CacheWriter）**、**副本（copyOnRead/copyOnWrite）**。

##### 3.1.1 cache-aside（p18）

**语义**：应用代码直接使用缓存（uses the cache directly）。

**读流程**：
1. 访问 SOR 的应用代码**先查缓存**；
2. 缓存命中 → **直接返回，绕过 SOR**（bypassing the SOR）；
3. 未命中 → 应用代码**自己去 SOR 取** → **放进缓存** → 返回。

**写流程**：数据写入时，**缓存必须与 SOR 一起被更新**（the cache must be updated with the system-of-record）。

```java
public class MyDataAccessClass
{
  private final Ehcache cache;
  public MyDataAccessClass(Ehcache cache)
  {
    this.cache = cache;
  }

  /* 读数据：先查缓存，否则从 SOR 读 */
  public V readSomeData(K key)
  {
     Element element;
     if ((element = cache.get(key)) != null) {   // 1. 缓存命中直接返回
         return element.getValue();
     }
     // 2. 注意：这里你需要自己决定缓存是否缓存 'null'
     if (value = readDataFromDataStore(key)) != null) {
         cache.put(new Element(key, value));     // 3. 回填缓存
     }
     return value;
  }

  /* 写数据：先写 SOR，再更新缓存 */
  public void writeSomeData(K key, V value)
  {
     writeDataToDataStore(key, value);           // 1. 写 SOR
     cache.put(new Element(key, value);          // 2. 更新缓存（原文缺右括号）
  }
}
```

> [!warning] 原文代码瑕疵（如实标注，共 2 处）
> 1. `if (value = readDataFromDataStore(key)) != null)` —— **括号不匹配**，且用的是赋值 `=` 而非比较（伪代码性质）；
> 2. `cache.put(new Element(key, value);` —— **缺少一个右括号**。
> 官方示例是**伪代码**，不可直接编译。语义上要记住的是「读：命中返回 / 未命中读 SOR 并回填；写：写 SOR + 更新缓存」。

> [!question] 自测
> cache-aside 模式下"是否缓存 null"由谁决定？—— **由应用代码决定**（原注释 `note here you should decide whether your cache will cache 'nulls' or not`）。这是 cache-aside 相比 read-through 最需要自己做决策的地方，也是**缓存穿透**问题的源头。

##### 3.1.2 cache-as-sor（p19）

**语义**：把缓存**当作主 SOR 一样使用**（using the cache as though it were the primary system-of-record）。该模式把 **SOR 的读写活动委托给缓存**，从而**免除了应用代码的责任**。

**实现方式**：组合下列读写模式——
- **read-through**
- **write-through 或 write-behind**

**优缺点对比**：

| 优点 | 说明 |
|---|---|
| 应用代码更清爽 | Less cluttered application code → 可维护性提升 |
| 写策略可按缓存选择 | 可**按缓存**选择 write-through 或 write-behind，**只靠配置**（use only configuration）就能切换 |
| 解决惊群 | Allows the cache to solve the **"thundering-herd" problem** |

| 缺点 | 说明 |
|---|---|
| 代码路径不直观 | Less directly visible code-path —— 读写 SOR 的动作藏在缓存里，排查问题时链路更长 |

```java
public class MyDataAccessClass
{
  private final Ehcache cache;
  public MyDataAccessClass(Ehcache cache)
  {
     cache.registerCacheWriter(new MyCacheWriter());      // 注册写穿/写后 Writer
     this.cache = new SelfPopulatingCache(cache);          // 用自填充装饰器包装 → 读穿
  }

  /* 读数据：把缓存当 SOR，应用代码假定 key 一定可用 */
  public V readSomeData(K key)
  {
     return cache.get(key);
  }

  /* 写数据：把缓存当 SOR，由缓存负责把数据写到 SOR */
  public void writeSomeData(K key, V value)
  {
     cache.put(new Element(key, value);   // 原文缺右括号
  }

  /** 实现 CacheEntryFactory，为缓存提供 read-through 策略 */
  private class MyCacheEntryFactory implements CacheEntryFactory
  {
     public Object createEntry(Object key) throws Exception
     {
         return readDataFromDataStore(key);       // 缓存未命中时由它去 SOR 取
     }
  }

  /** 实现 CacheWriter，为缓存提供 write-through 或 write-behind 策略 */
  private class MyCacheWriter implements CacheWriter
     public CacheWriter clone(Ehcache cache) throws CloneNotSupportedException;
     {
         throw new CloneNotSupportedException();
     }
      public void init() { }
     void dispose() throws CacheException { }
      void write(Element element) throws CacheException;
     {
         writeDataToDataStore(element.getKey(), element.getValue());
     }
      void writeAll(Collection<Element> elements) throws CacheException
     {
         for (Element element : elements) {
             write(element);
         }
     }
      void delete(CacheEntry entry) throws CacheException
     {
         deleteDataFromDataStore(element.getKey());   // 原文：element 未定义，应为 entry.getKey()
     }
      void deleteAll(Collection<CacheEntry> entries) throws CacheException
     {
         for (Element element : elements) {           // 原文：elements 未定义，应为 entries
             delete(element);
         }
     }
  }
}
```

> [!warning] 原文示例代码有多处语法/变量名错误（如实标注，不可直接编译）
> | 位置 | 问题 |
> |---|---|
> | `private class MyCacheWriter implements CacheWriter` | **缺少 `{`** |
> | `public CacheWriter clone(Ehcache cache) throws ...;` | 分号位置怪异（应为 `{`） |
> | `void write(Element element) throws CacheException;` | 同上 |
> | `cache.put(new Element(key, value);` | 缺右括号（readSomeData/writeSomeData 两处） |
> | `delete(CacheEntry entry)` 方法体 | 用了 **未定义的 `element`**，应为 `entry.getKey()` |
> | `deleteAll(Collection<CacheEntry> entries)` | 遍历了 **未定义的 `elements`**，应为 `entries`，且元素类型是 `CacheEntry` 不是 `Element` |
>
> 结论：**这段示例只能当伪代码读**，真实签名以第 8 章的 `CacheWriter` API（p63）与 Javadoc 为准。

> [!note] 核心考点：`this.cache` 被替换成装饰器
> 注意构造函数里 `this.cache = new SelfPopulatingCache(cache);` —— **字段类型仍是 `Ehcache`，但实际对象已被装饰器包装**。这正是第 13 章「Cache Decorators」的典型用法：**装饰器实现 `Ehcache` 接口，因此对调用方透明**。

##### 3.1.3 read-through（p20）

**语义**：读数据时**结构上模仿 cache-aside**，区别在于两件事——

| 要求 | 说明 |
|---|---|
| ① 实现 `CacheEntryFactory` 接口 | 用来**告诉缓存：在 cache miss 时如何读取对象** |
| ② 用 `SelfPopulatingCache` 包装 Cache 实例 | 由装饰器在 miss 时自动调用 factory 填充 |

```java
private class MyCacheEntryFactory implements CacheEntryFactory
{
   // 缓存未命中时被调用，返回值会被自动放进缓存
   public Object createEntry(Object key) throws Exception
   {
       return readDataFromDataStore(key);
   }
}
```

> [!tip] 与 cache-aside 的对比记忆
> - cache-aside：miss 后**应用代码** `readDataFromDataStore` + `put`；
> - read-through：miss 后**缓存自己**调 `createEntry`（你的实现里调 `readDataFromDataStore`）+ 自动 put。
> 差别只有「**谁写那两行代码**」，但带来的好处是：应用代码里**再也看不到缓存逻辑**，且配合 `BlockingCache` 可天然解决 **惊群效应**（详见第 6 章）。

##### 3.1.4 write-through（p20）

**语义**：写数据时模仿 cache-aside 的写结构，区别在于——必须**实现 `CacheWriter` 接口**并**把缓存配置为 write-through 模式**。

> [!note] 核心考点（事务语义，高频）
> **write-through 缓存在同一个执行线程里把数据写到 SOR**（writes data to the system-of-record in the same thread of execution）。
> 因此，在「线程上下文里有数据库事务」这一常见场景下，**这次写数据库被该事务覆盖（covered by the transaction in scope）**。

| 维度 | write-through |
|---|---|
| 写 SOR 的时机 | **同步**，与 put 同线程 |
| 事务关系 | **在调用方事务范围内** |
| 配置的模式 | write-through |

> [!info] 延伸
> 完整配置见第 8 章 "Write-Through and Write-Behind Caches"（p57）。

##### 3.1.5 write-behind（p21）

**语义**：**改变写 SOR 的时机**——不是同线程写，而是**把数据排队（queues the data），稍后再写**（write at a later time）。

> [!warning] 核心考点：write-behind 会脱离事务（这是与 write-through 最本质的区别）
> 从 write-through 改为 write-behind 的后果是：**用 write-behind 写的数据发生在事务范围之外**（the data write using write-behind will occur outside of the scope of the transaction）。
> 这通常意味着：**必须创建一个新事务**来把数据提交到 SOR，**该事务与主线程事务相互独立**（separate from the main transaction）。

| 维度 | write-through | write-behind |
|---|---|---|
| 别名 | — | write-back |
| 写 SOR 线程 | **调用线程（同步）** | **后台队列（异步，稍后）** |
| 是否在调用方事务内 | **是** | **否，需另起事务** |
| 延迟 | 写延迟体现在请求耗时里 | 请求快，但存在**数据落后窗口** |
| 风险 | 请求耗时受 SOR 影响 | 宕机可能丢队列里未落盘的数据 |

> [!question] 自测
> 业务要求"缓存写入成功就必须保证 DB 已落库（强一致）"，选哪个？—— **write-through**（同线程、同事务）。能接受"短暂不一致换高吞吐"则选 **write-behind**。

##### 3.1.6 Copy Cache（p21）

**两种行为**（由两个开关分别控制）：

| 开关 | 行为 | 适用场景 |
|---|---|---|
| `copyOnRead = true` | 缓存**返回 Element 时返回副本** | 不能让多个线程并发访问同一个 Element 实例（及其 value）时；编程模型不允许共享，或希望**隔离并发修改** |
| `copyOnWrite = true` | 缓存**存储 Element 时先复制** | 想**精确控制"什么进了缓存、什么时候进的"**：即缓存里存的是 put 那一刻的值快照 |

> [!note] copyOnWrite 的确切语义
> 原文：copy on write 让你**确定到底什么进了缓存、什么时候进的**（即：那个值进入缓存时的状态，就是它真正被 put 时的状态）。**put 操作之后对该 value 或该 element 的所有修改都不会反映到缓存里**（`All mutations to the value, or the element, after the put operation will not be reflected in the cache`）。

**典型实例：XA 缓存**

> [!warning] 核心考点
> **一个配置为 XA 的 Cache 永远是 `copyOnRead=true` 且 `copyOnWrite=true`** —— 目的是提供**正确的事务隔离（transaction isolation）**与**清晰的事务边界**（提交时对象处于什么状态，进缓存的就是什么状态）。这在第 7 章事务支持里是硬约束。

**拷贝实现方式**

| 方式 | 说明 |
|---|---|
| **默认** | 用**标准 Java 对象序列化（standard Java object serialization）**执行拷贝 |
| **自定义** | 可配置自己的 **`CopyStrategy`** 来执行这些拷贝操作。例如可以很容易地实现**用 clone 而非序列化**（性能更好） |

> [!note] 为什么默认序列化"可能不够好"
> 原文：对某些应用而言，序列化 **might not be good (or fast) enough**。序列化拷贝的两个代价：**慢**（反射 + IO 语义）与**要求 Serializable**（不可序列化对象拷不动）。因此自定义 `CopyStrategy`（如基于 clone）是常见优化手段。

> [!info] 延伸阅读
> 更多 copy cache 内容见 Configuration Guide 的 "Passing Copies Instead of References"（不在本篇）。

---

### 4 Searching a Cache（p23）

> [!tip] 本章定位
> Ehcache 里**最像数据库的一块能力**：给缓存建索引、写 **DSL** 查询、拿聚合结果。八节顺序就是落地顺序：**能不能搜 → 怎么变可搜 → 定义属性 → 写查询 → 拿结果 → 怎么优化 → 并发下的坑 → 怎么处理 null**。

#### 4.1 About Searching（p24）

**核心能力**：**搜索API**（Search API）允许对缓存执行**任意复杂的查询（arbitrarily complex queries）**。

- 关键机制：在 **value 上建立替代索引（alternative indexes on values）**，从而**让数据能基于多个条件（multiple criteria）被查找，而不只是按 key 查**。
- 可搜索属性（searchable attributes）**既能从 key 提取，也能从 value 提取**。
- 可返回的内容：**key、value、或汇总值（summary values，即 Aggregators）**。

```java
// 示例：搜索 32 岁男性，并返回缓存中的 value
Results results = cache.createQuery().includeValues()
  .addCriteria(age.eq(32).and(gender.eq("male"))).execute();
```

```java
// BigMemory Search API 写法（注意它是从 cache 上取 Attribute 再构造查询）
Attribute<Integer> age = cache.getSearchAttribute("age");
Person.createQuery().addCriteria(age.gt(30)).includeValues().execute();
```

> [!note] 核心考点：开源版与商业版走的是两套实现
> 原文 Note 明确：
> - **Terracotta BigMemory Go / BigMemory Max** 产品使用 **indexing（索引）**；
> - **开源 Ehcache 的 Search API 使用 direct search method（直接搜索方式）**。
> 索引相关的更多内容见 4.6「Best Practices for Optimizing Searches」（p34）。

> [!warning] 前置条件
> 创建查询之前，**缓存配置必须先按 4.2「Making a Cache Searchable」（p24）准备好**。否则 `createQuery()` 无从下手。

##### What is Searchable?（p24）

| 要点 | 说明 |
|---|---|
| 搜索对象 | 可以对 **Element 的 key 和 value** 做搜索 |
| 但 | 它们**必须被当作 attributes（属性）来对待** |
| 直接可搜索 | 某些 Element key / value 本身就可搜索，可直接作为 attribute 加入搜索索引 |
| 需提取 | 某些 key / value 必须**从 key/value 中提取出「受支持的搜索类型」**才能变成可搜索 |
| 结论 | **可搜索的是 attribute 本身**（It is the attributes themselves that are searchable） |

#### 4.2 Making a Cache Searchable（p24）

**粒度**：**按缓存逐个（on a per cache basis）**开启；**可通过配置，也可编程式**。

##### 4.2.1 By Configuration（p24）

**最简形式**：在 `ehcache.xml` 的 cache 定义里加一个 `<searchable/>` 标签。

```xml
<cache name="cache2" maxBytesLocalHeap="16M" eternal="true"
       maxBytesLocalOffHeap="256M">
    <persistence strategy="localRestartable"/>
    <searchable/>
</cache>
```

**自动索引行为**：上述配置会**扫描 key 和 value，若它们是受支持的搜索类型，就分别以 `"key"` 和 `"value"` 为名添加为 attribute**。

**关闭自动索引**：

```xml
<cache name="cacheName" ...>
    <searchable keys="false" values="false">
       ...
    </searchable>
</cache>
```

> [!warning] 什么时候必须关掉自动索引
> 原文：如果你的 **key 或 value 类型混杂（a mix of types）**，就可能需要关闭——因为**自动索引在类型混杂时会抛异常**（`The automatic indexing will throw an exception if types are mixed.`）。

**开启动态索引**（若想在缓存初始化之后再添加搜索属性）：

```xml
<cache name="cacheName" ...>
    <searchable allowDynamicIndexing="true">
       ...
    </searchable>
</cache>
```

> [!note] 这里的 `allowDynamicIndexing="true"` 用于启用 **Dynamic Attributes extractor**（见 4.3）。

**更典型的例子（带属性提取器 + 表达式）**：

```xml
<cache name="cache3" maxEntriesLocalHeap="10000" eternal="true"
       maxBytesLocalOffHeap="10G">
    <persistence strategy="localRestartable"/>
    <searchable>
        <!-- 用自定义提取器类 -->
        <searchAttribute name="age" class="net.sf.ehcache.search.TestAttributeExtractor"/>
        <!-- 用表达式从 value 上取 -->
        <searchAttribute name="gender" expression="value.getGender()"/>
    </searchable>
</cache>
```

##### 4.2.2 Programmatically（p25）

```java
// 1. 建 CacheManager 配置与 Cache 配置
Configuration cacheManagerConfig = new Configuration();
CacheConfiguration cacheConfig = new CacheConfiguration("myCache", 0).eternal(true);
Searchable searchable = new Searchable();
cacheConfig.addSearchable(searchable);

// 2. 定义用于查询的 attributes
searchable.addSearchAttribute(new SearchAttribute().name("age"));           // 同名 JavaBean 属性
searchable.addSearchAttribute(new SearchAttribute()                          // 表达式取 firstName
    .name("first_name")
    .expression("value.getFirstName()"));
searchable.addSearchAttribute(new SearchAttribute()
     .name("last_name")
     .expression("value.getLastName()"));
searchable.addSearchAttribute(new SearchAttribute()                          // 自定义提取器类
     .name("zip_code")
     .className("net.sf.ehcache.search.TestAttributeExtractor"));

// 3. 组装并创建
cacheManager = new CacheManager(cacheManagerConfig);
cacheManager.addCache(new Cache(cacheConfig));
Ehcache myCache = cacheManager.getEhcache("myCache");

// 4. 现在可以创建 attributes 与 query 并执行
...
```

> [!note] 三种 `SearchAttribute` 定义方式对照
> | 方式 | API / 配置 | 适用 |
> |---|---|---|
> | 同名 JavaBean 属性 | `.name("age")`（靠 `ReflectionAttributeExtractor`） | value 有 `getAge()` |
> | 表达式 | `.expression("value.getFirstName()")` | 需要链式取值 |
> | 自定义提取器类 | `.className("...TestAttributeExtractor")` | 逻辑复杂，需编码 |
>
> 注意：编程式用 `.className(...)`，XML 里用 `class="..."` —— **同一件事两种属性名**，别写错。

> [!info] Javadoc 索引
> 完整的 Search API 见 `net.sf.ehcache.search*` 包：`http://www.ehcache.org/apidocs/2.10.1/`。

#### 4.3 Defining Attributes（p26）

**前提**：把缓存配成 searchable **还不够**，还必须**定义用于搜索的 attributes**。

- attributes 在搜索时通过 **AttributeExtractors（属性提取器）** 从 key 或 value 中**提取**。

**受支持的 attribute 类型（12 种，闭列表）**：

| # | 类型 | # | 类型 |
|---|---|---|---|
| 1 | `Boolean` | 7 | `Long` |
| 2 | `Byte` | 8 | `Short` |
| 3 | `Character` | 9 | `String` |
| 4 | `Double` | 10 | `java.util.Date` |
| 5 | `Float` | 11 | `java.sql.Date` |
| 6 | `Integer` | 12 | `Enum` |

- 这些类型对应 Ehcache Javadoc 中的 **`AttributeType` enum**。

```xml
<searchable>
  <searchAttribute name="age" type="Integer"/>
</searchable>
```

> [!warning] 两个高频坑（p26-p27）
> 1. **类型名匹配大小写敏感**：`Double` 解析为 **`java.lang.Double` 类类型**，而 `double` 被解释为 **基本类型 double**。写错大小写就是另一种类型。
> 2. **属性类型一旦确定就不可更改**：首次使用某 attribute 时，类型会被**检测、对照受支持类型校验、并自动保存**。之后**不能改**。原文举例：若提取器最初为名为 "Age" 的 attribute 返回了 integer，那么**之后为该 attribute 返回 float 就是错误**。

**异常处理**：如果某个 attribute **找不到**，或**类型不对**，则在**搜索执行时**抛出 **`AttributeExtractorException`**。

###### Well-known Attributes（p27）

| Well-known Attribute Name | Attribute Constant |
|---|---|
| `key` | `Query.KEY` |
| `value` | `Query.VALUE` |

- 若 key 和/或 value 属于受支持的搜索类型，会被**自动添加为名为 `"key"` / `"value"` 的 attribute**。
- 这些 well-known attributes 的便利之处在于：**它们是 `Query` 类里现成的常量 attribute**。例如 "key" 可在查询里用 `Query.KEY` 引用。
- 为可读性，**可以静态导入**（`import static ...Query.KEY`），直接用 `KEY`。

```java
Results results = cache.createQuery().addCriteria(Query.KEY.eq(35)).execute();
Results results = cache.createQuery().addCriteria(Query.VALUE.lt(10)).execute();
```

###### Reflection Attribute Extractor（p27）

`ReflectionAttributeExtractor` 是**内置**的搜索属性提取器，特点是：

1. 使用 **JavaBean 约定**；
2. 也理解一种**简单形式的表达式**。

```xml
<!-- JavaBean 属性可用且类型可搜索时，直接声明名字即可 -->
<cache>
  <searchable>
    <searchAttribute name="age"/>
  </searchable>
</cache>
```

**表达式语言规则**：

| 规则 | 说明 |
|---|---|
| 形式 | method/value **点号表达式链**（dotted expression chains） |
| **起点** | 必须以 **`"key"`、`"value"` 或 `"element"`** 三者之一开头 |
| 后续 | 从起始对象开始，跟一串**方法调用**或**字段名** |
| 混用 | **方法调用与字段名可在链中自由混合** |
| 大小写 | **表达式中的方法与字段名部分大小写敏感** |

```xml
<!-- 链式方法调用 -->
<cache>
  <searchable>
    <searchAttribute name="age" expression="value.person.getAge()"/>
  </searchable>
</cache>
<!-- 以 element 为起点调用方法 -->
<cache>
  <searchable>
     <searchAttribute name="name" expression="element.toString()"/>
  </searchable>
</cache>
```

###### Custom Attribute Extractor（p28）

**做法**：实现 `AttributeExtractor` 接口。该接口的 **`attributeFor()`** 方法**为你指定的 element 与 attribute 名返回属性值**。

```xml
<cache name="cache2" maxEntriesLocalHeap="0" eternal="true">
  <persistence strategy="none"/>
  <searchable>
     <searchAttribute name="age" class="net.sf.ehcache.search.TestAttributeExtractor"/>
  </searchable>
</cache>
```

- 自定义提取器可以接收一个 `Employee` 对象，从中提取特定属性，例如：`returnVal = employee.getdept();`

**给提取器传状态**：

```xml
<cache>
  <searchable>
    <searchAttribute name="age"
    class="net.sf.ehcache.search.TestAttributeExtractor"
    properties="foo=this,bar=that,etc=12" />
  </searchable>
</cache>
```

> [!warning] 硬约束
> **如果提供了 `properties`，则该 attribute extractor 实现必须有一个 public 构造器，且只接受单个 `java.util.Properties` 实例**（`a public constructor that accepts a single java.util.Properties instance`）。否则初始化失败。

###### Dynamic Attributes Extractor（p28）

**价值**：`DynamicAttributesExtractor` 提供灵活性——**允许在缓存初始化之后改变搜索配置**。

- 实现方式：**一次方法调用**，发生在**元素插入缓存的时刻**。
- 该方法返回一个 **attribute name → value 的 map**（要索引哪些属性及其值）。
- **该方法在每个 `Ehcache.put()` 和 `replace()` 调用时都会被调用**。

```java
Configuration config = new Configuration();
config.setName("default");
CacheConfiguration cacheCfg = new CacheConfiguration("PersonCache");
cacheCfg.setEternal(true);
cacheCfg.terracotta(new TerracottaConfiguration().clustered(true));   // 集群化（Terracotta）
Searchable searchable = new Searchable().allowDynamicIndexing(true);  // 开启动态索引
cacheCfg.addSearchable(searchable);
config.addCache(cacheCfg);
CacheManager cm = new CacheManager(config);
Ehcache cache = cm.getCache("PersonCache");
final String attrNames[] = {"first_name", "age"};

// 注册动态属性提取器，用「已知字段的一个子集」为缓存元素建索引
cache.registerDynamicAttributesExtractor(new DynamicAttributesExtractor() {
    Map<String, Object> attributesFor(Element element) {
        Map<String, Object> attrs = new HashMap<String, Object>();
        Person value = (Person)element.getObjectValue();
        // 例：只提取 first name（按空白切分取第一段）
        String fName = value.getName() == null ? null : value.getName().split("\\s+")[0];
        attrs.put(attrNames[0], fName);
        attrs.put(attrNames[1], value.getAge());
        return attrs;
    }
});

// 现在往缓存里加数据
cache.put(new Element(10, new Person("John Doe", 34, Person.Gender.MALE)));
```

> [!note] 结论
> 上面这段代码之后，新 put 的元素会**按 name 与 age 字段的值被索引，但 gender 不会被索引**。若日后想开始索引 gender，**必须创建一个新的 `DynamicAttributesExtractor` 实例**来提取该字段。

###### Dynamic Search Rules（p29）

| # | 规则 |
|---|---|
| 1 | 使用 `DynamicAttributesExtractor` 的前提：缓存**必须已配置为 searchable 且 dynamically indexable** |
| 2 | 动态可搜索缓存**必须在数据加入之前注册 dynamic extractor**（为防止 extractor 注册与 cache loading 之间的竞态，否则索引数据不完整 → 搜索结果错误） |
| 3 | **每次调用 `DynamicAttributesExtractor` 方法都会替换掉之前注册的 extractor** —— 因为每个这样的缓存**最多只能配置一个 extractor 实例** |
| 4 | 若动态可搜索缓存**最初就配置了一组预定义的 search attributes**，那么**这组属性总是会被查询（queried）以提取值**，**无论是否配置了动态 extractor** |
| 5 | **初始搜索配置优先于动态属性**：若动态 extractor 返回了一个已在初始 searchable 配置中使用过的属性名 → **抛异常** |

> [!warning] 规则 4 极易被误解
> 规则 4 原文：*"this set of attributes is always be queried for extracted values, regardless of whether or not a dynamic search attribute extractor has been configured."*
> 含义是：**预定义属性不会因为注册了动态提取器就失效**，它照样参与提取。所以「动态」只是**追加**，不是**替换**。

#### 4.4 Creating a Query（p29）

**风格**：Ehcache 使用 **fluent、面向对象的查询 API**，遵循 **DSL（Domain-Specific Language，领域特定语言）**原则。

```java
// 典型写法：createQuery → 加条件 → 声明要什么 → end() → execute()
Query query = cache.createQuery().addCriteria(age.eq(35)).includeKeys().end();
Results results = query.execute();
```

##### Using Attributes in Queries（p30）

```java
// well-known 属性：用常量
Results results = cache.createQuery().addCriteria(Query.KEY.eq(35)).execute();
Results results = cache.createQuery().addCriteria(Query.VALUE.lt(10)).execute();

// 其他属性：按配置中的名字取 Attribute 对象
Attribute<Integer> age    = cache.getSearchAttribute("age");
Attribute<String>  gender = cache.getSearchAttribute("gender");
Attribute<String>  name   = cache.getSearchAttribute("name");
```

##### Expressions（p30）

- Query 由 **Expressions** 构建。
- 表达式可包含**逻辑运算符**（`and`、`or`）与**比较运算符**（`ge`(>=)、`between`、`like`）。
- **`addCriteria(...)`** 用于向查询添加一个子句。
- **再添加一个子句会自动把子句 "and" 起来**（`Adding a further clause automatically "<and>s" the clauses`）。

```java
query = cache.createQuery().includeKeys()
             .addCriteria(age.le(65))
     .add(gender.eq("male"))       // 原文此处用 .add(...) 而非 .addCriteria(...)
     .end();
```

> [!warning] 原文不一致（如实标注）
> 上例中第二个条件原文写作 `.add(gender.eq("male"))`，而前后文与 4.4 开头示例均使用 **`addCriteria(...)`**。就 API 一致性而言应为 `addCriteria`；此处按原文保留，实际编码请以 Javadoc 为准。

**换用不同逻辑运算符 → 显式嵌套到新的逻辑 Criteria 对象**：

```java
// 例：age = 35 或 gender = female
query.addCriteria(new Or(age.eq(35),
             gender.eq(Gender.FEMALE))
            );
```

> [!note] 核心结构点
> **逻辑运算符和比较运算符都实现 `Criteria` 接口** —— 所以它们可以自由嵌套，更复杂的复合表达式通过**额外嵌套**构造。完整表达式列表见 `net/sf/ehcache/search/expression/package-summary.html`。

##### List of Operators（p30-p31）

运算符作为 **attribute 上的方法**使用，用 "." 连起来。例如 `lt` 意为 "less than"，写作 `age.lt(10)`，是 `age LessThan(10)` 的简写。

| Shorthand（简写） | Criteria Class | 说明 |
|---|---|---|
| `and` | `And` | 布尔 AND 逻辑运算符 |
| `between` | `Between` | 比较：在两个值之间 |
| `eq` | `EqualTo` | 比较：Java "equals to" 条件 |
| `gt` | `GreaterThan` | 比较：大于 |
| `ge` | `GreaterThanOrEqual` | 比较：大于或等于 |
| `in` | `InCollection` | 比较：在作为参数的集合内 |
| `lt` | `LessThan` | 比较：小于 |
| `le` | `LessThanOrEqual` | 比较：小于或等于 |
| `ilike` | `ILike` | **正则匹配器**；可用 `?` 与 `*`；**把通配符放在表达式前面会导致全表扫描**；**ILike 总是大小写不敏感** |
| `isNull` | `IsNull` | 测试指定名的属性值**是否**为 null |
| `notNull` | `NotNull` | 测试指定名的属性值**是否不为** null |
| `not` | `Not` | 布尔 NOT 逻辑运算符 |
| `ne` | `NotEqualTo` | 比较：非 Java "equals to" 条件 |
| `or` | `Or` | 布尔 OR 逻辑运算符 |

> [!note] 补充规则
> 原文 Note：**对 String 而言，这些运算符是大小写不敏感的**（`For Strings, the operators are case-insensitive`）。

> [!info] 建议复习原书表格：List of Operators（p30-p31）
> 该表把 14 个简写运算符一一映射到 `Criteria` 实现类；核心结论是**比较与逻辑运算符统一实现 `Criteria` 接口，因此可以任意嵌套组合成复合表达式**，且 `ilike` 的前置通配符会退化成全表扫描。

##### Making Queries Immutable（p31）

- **默认**：一个 query 可以**执行、修改、再执行**。
- **调用 `end()` 后，query 变为不可变（immutable）**。

#### 4.5 Obtaining and Organizing Query Results（p32）

**结果结构**：

- 查询返回 **`Results`** 对象，其中包含 **`Result`** 对象的列表。
- **缓存中被查询找到的每个元素，表示为一个 `Result` 对象**。例：查到 350 个元素 → 350 个 `Result`。
- **例外**：**若没有包含 keys 或 attributes，但包含了 aggregators，则恰好只有一个 `Result`**。

**`Result` 可包含的内容**：

| 内容 | 触发方式 | 取值方式 |
|---|---|---|
| Element 的 **key** | 加 `includeKeys()` | `result.getKey()` |
| Element 的 **value** | 加 `includeValues()` | `result.getValue()` |
| 从 Element value 提取的**预定义属性** | 加 `includeAttribute(...)` | `result.getAttribute(Attribute<T> attribute)` |
| **Aggregator 结果** | 加 `includeAggregator(...)` | `Result.getAggregatorResults()` —— 返回 **Aggregator 列表，顺序与在查询中被使用的顺序一致** |

##### Aggregators（p32）

```java
// 求 age 属性之和
query.includeAggregator(age.sum());
```

> [!info] 延伸
> 完整 aggregator 列表见 Javadoc 的 `net.sf.ehcache.search.aggregator` 包。

##### Ordering Results（p32）

```java
// 按 age 升序排列结果
query.addOrderBy(age, Direction.ASCENDING);
```

- `addOrderBy` 子句参数：**排序依据的 attribute + 排序方向**。

##### Grouping Results（p32）

`GroupBy` 提供**按指定属性对结果分组**的能力，类似 **SQL 的 GROUP BY**。

```java
Query q = cache.createQuery();
Attribute<String> dept = cache.getSearchAttribute("dept");
Attribute<String> loc  = cache.getSearchAttribute("location");
q.includeAttribute(dept);
q.includeAttribute(loc);
q.addCriteria(cache.getSearchAttribute("salary").gt(100000));   // 先筛选
q.includeAggregator(Aggregators.count());                        // 计数聚合
q.addGroupBy(dept, loc);                                         // 按部门 + 地点分组
```

```java
// 从结果中取回与聚合结果关联的属性
String dept = singleResult.getAttribute(dept);
String loc  = singleResult.getAttribute(loc);
```

##### GroupBy Rules（p33）

| # | 规则 |
|---|---|
| 1 | 带 GroupBy 的查询会用 `includeAttribute()` 指定的属性，也**应当被包含进 GroupBy 子句** |
| 2 | **特殊的 KEY / VALUE 属性不能用于 GroupBy 子句** → 即 `includeKeys()` 与 `includeValues()` **不能用在带 GroupBy 的查询里** |
| 3 | 加 GroupBy 子句会**改变所有传入 aggregator 的语义**，使其**只在每个分组内生效** |
| 4 | 只要查询中指定了**至少一个聚合函数**，**被分组的属性就不要求必须包含在结果集中**（但通常会照样请求，便于处理结果） |
| 5 | **`addCriteria` 子句在分组之前作用于所有结果** |
| 6 | 若 OrderBy 与 GroupBy 同时使用，**排序属性被限制为 GroupBy 子句中列出的那些** |

> [!warning] 执行顺序（记住这条链路）
> **addCriteria（筛选）→ 返回结果 → 分组 → 组内聚合 → 排序**。规则 5 明确了 criteria 先于 grouping 生效。

##### Limiting the Size of Results（p33）

- **默认：查询可返回无限数量的结果**。
- 下面这个查询会返回缓存中的**所有 key**：

```java
Query query = cache.createQuery();
query.includeKeys();
query.execute();
```

- **风险**：返回结果过多**可能导致 `OutOfMemoryError`**。
- 用 **`maxResults`** 子句限制结果大小：

```java
Query query = cache.createQuery();
query.includeKeys();
query.maxResults(100);     // 只取找到的前 100 个元素
query.execute();
```

> [!warning] 两条使用注意
> 1. **`maxResults` 与 GroupBy 一起使用时，限制的是「组数」**（limits the number of groups），不是元素数。
> 2. **用完结果后调用 `discard()` 方法释放资源**。大结果集的分页处理见 4.6。

##### Interrogating Results（p34）

用 `Results` 上的 interrogation 方法判断查询返回了什么：

| 方法 | 判断内容 |
|---|---|
| `hasKeys()` | 是否包含 keys |
| `hasValues()` | 是否包含 values |
| `hasAttributes()` | 是否包含 attributes |
| `hasAggregators()` | 是否包含 aggregators |

#### 4.6 Best Practices for Optimizing Searches（p34）

**① 只构造真正需要的数据**

- 只有当应用逻辑确实需要时，才用 `includeKeys()` 和/或 `includeAttribute()`。
- **如果不需要 value，别给查询增加无谓负担**：例如搜索结果里没调用 `result.getValue()`，就**不要**在查询里用 `includeValues()`。
- **考虑按需（on demand）取 attributes 或 keys**：与其 `includeValues()` + `result.getValue()`，**不如只查 keys，然后对每个 key 调 `cache.get()`**。

> [!note] 懒反序列化（重要性能特性）
> 原文 Note：**`includeKeys()` 与 `includeValues()` 具有懒反序列化（lazy deserialization）**——即 **key 和 value 只在 `result.getKey()` / `result.getValue()` 被调用时才反序列化**。
> 但**调用 `includeKeys()` / `includeValues()` 本身也是要花时间的**，所以构造查询时仍要仔细权衡。

**② 关闭不需要的自动索引**

```xml
<cache name="cacheName" ...>
  <searchable keys="false" values="false"/>
  ...
  </searchable>       <!-- 原文此处 </searchable> 位置有误，见下方警告 -->
</cache>
```

> [!warning] 原文 XML 瑕疵（如实标注）
> p34 这段示例写成 `<searchable keys="false" values="false"/>`（**自闭合**）之后又出现一个 `</searchable>` 结束标签，**标签不匹配**。正确写法参照 p25 的形式：`<searchable keys="false" values="false"> ... </searchable>` 或直接自闭合。语义不变：**默认会对可搜索的 key/value 自动建索引，若查询里用不到就关掉**。

**③ 限制结果集大小**（视场景选 `maxResults` / Aggregator / 分页）

- 若「**快速拿到一部分结果**」比「拿到全部结果」更重要 → 用 `query.maxResults(int number_of_results)`。
- 有时 `maxResults` 在**结果集有序、且你最想要的项恰好排在前面**时特别有用。

**④ 只要汇总统计 → 用内置 Aggregator**（如 `count()`），见 `net.sf.ehcache.search.aggregator` 包。

**⑤ 让搜索尽可能具体（make your search as specific as possible）**

| 建议 | 说明 |
|---|---|
| 慎用 `iLike` / 模糊（通配符）搜索 | 带 `iLike` 条件与模糊搜索的查询**可能比更具体的查询耗时更长** |
| **通配符放尾部** | 用 **`"321*"` 而不是 `"*123"`** |
| Tip：需要前置通配符时 | **创建一个 `<searchAttribute>`，把字符串值反转存进去**，这样查询就能用尾部通配符 |
| 优先 `Between` | 尽可能用 **`Between`** 代替 `LessThan` + `GreaterThan`，或 `LessThanOrEqual` + `GreaterThanOrEqual` |
| 日期索引为整数 | **把日期索引成整数** —— 省时间，且后续若要做转换也更快 |

> [!warning] 原文逻辑存疑（显式标注，不代为圆场）
> p35 原文举例：*"instead of using `le(startDate)` and `ge(endDate)`, try `not(between(startDate,endDate))`"*。
> 二者**并非等价**：`le(startDate) AND ge(endDate)` 表示 `值 ≤ startDate 且 值 ≥ endDate`（在 startDate < endDate 时是空集），而 `not(between(startDate,endDate))` 表示 `值 < startDate 或 值 > endDate`（是区间外的全集）。**这是原文示例的逻辑错误**，复习时记住「优先用 `Between` 这一个范围条件代替两个单边条件」这一原则即可，不要照抄这条示例。

#### 4.7 Concurrency Considerations（p35）

> [!warning] 本章最重要的反直觉结论
> 与缓存操作（**可选并发控制或事务**）不同，**查询是异步的（asynchronous），搜索结果与缓存之间是「最终一致（eventually consistent）」**。

##### Index Updating（p35）

- **索引是同步更新的，但其状态略微落后于缓存状态**。
- **唯一例外**：**执行搜索的那个更新线程本身**（`The only exception is when the updating thread performs a search`）—— 它能看到自己的最新改动。
- 对**带并发控制**的缓存，索引**在下列情况之前不会反映缓存的新状态**：
  - **该变更已被应用到集群**（cluster）；
  - 对**事务型缓存**，**`commit` 被调用**之后。

##### Query Results（可能发生的意外）（p35-p36）

| 意外 | 说明 |
|---|---|
| Element 引用已消失 | 搜索返回一个**已不存在的 Element 引用** |
| Element 已被更新 | 搜索条件选中了某 Element，但该 Element **已被更新** |
| 聚合对不上 | 如 `sum()` 的结果，与你**自己按每个 key 重新访问缓存重算**的结果不一致 |

> [!warning] null 值歧义（p36，最难的一条）
> 若某个 value 引用指向的 value **已被从缓存移除，但缓存尚未重新索引**，则 **value 为 null，而 key 与由「过期索引」提供的 attributes 非 null**。
> 由于**缓存中的 value 本身也允许为 null**，因此**你无法区分**这个 null 到底是因为「索引上次更新之后被移除」，还是「它本来就是个 null 值」。

##### Recommendations（p36）

1. **一次性把想要的所有 aggregators 加进同一个查询** —— 这样返回的聚合结果之间才是一致的。
2. **用 null 守卫（null guards）** 去访问「由搜索返回的 key」所对应的缓存。

#### 4.8 Options for Working with Nulls（p36）

Search API **支持把「是否存在 null」作为搜索条件**：

```java
// 条件：middle_name 为 null
myQuery.addCriteria(cache.getAttribute("middle_name").isNull());

// 条件：middle_name 不为 null
myQuery.addCriteria(cache.getAttribute("middle_name").notNull());

// 与之等价的写法
myQuery.addCriteria(cache.getAttribute("middle_name").isNull().not());
```

**或者直接用构造器建立等价逻辑**：

```java
Criteria isNull  = new IsNull("middle_name");
Criteria notNull = new NotNull("middle_name");
```

> [!note] 与 4.7 的呼应
> 正因为缓存**允许 value 为 null**，才需要有 `isNull` / `notNull` 这对条件；也正因为如此，4.7 里「搜索拿到的 null 到底代表什么」才无法判定。

---

### 5 Using Explicit Locking（p37）

> [!tip] 本章定位
> 不用 XA、不用本地事务，也能拿到原子性的第三条路。核心是 `Cache` 上那套 **按 key 加读/写锁** 的 API。

#### 5.1 About Explicit Locking（p38）

- Ehcache 提供了一个**显式锁（explicit locking）**的实现，使用 **read lock 与 write lock**。
- **价值**：通过显式锁，可以**更好地控制 Ehcache 的锁行为**，让**业务逻辑**能够对**一个或多个缓存中的一个或多个 key** 施加**原子变更并保证顺序（guaranteed ordering）**。
- **定位**：因此它可以作为 **XA Transactions 或 Local transactions 的自定义替代方案**。

> [!warning] 权力的代价
> 原文原话：**"With that power comes a caution."** —— 使用这套 API **有可能在你自己的业务逻辑里造出死锁（deadlocks）**。锁必须成对释放、且顺序一致。

#### 5.2 Code Sample for Explicit Locking（p38）

```java
// —— 写场景 ——
String key = "123";
Foo val = new Foo();
cache.acquireWriteLockOnKey(key);          // 1. 拿写锁
try {
    cache.put(new Element(key, val));      // 2. 改数据
} finally {
    cache.releaseWriteLockOnKey(key);      // 3. finally 里释放
}

// —— 之后的「读-改-写」场景 ——
String key = "123";
cache.acquireWriteLockOnKey(key);          // 注意：读改写要用写锁
try {
    Object cachedVal = cache.get(key).getValue();
    cachedVal.setSomething("abc");
    cache.put(new Element(key, cachedVal));
 } finally {
    cache.releaseWriteLockOnKey(key);
 }
```

> [!note] 核心考点
> 「读-改-写」这三步必须整体在 **WRITE 锁** 内完成（不能先拿 READ 锁再升级）。示例里第二段的读操作用的是 `acquireWriteLockOnKey`，正是这个原因。

#### 5.3 How Locking Works（p38）

| 场景 | 行为 |
|---|---|
| 已有 READ 锁，另一个线程要 READ 锁 | **READ 锁不阻止其他 reader 也拿 READ 锁并读** → 允许并发读 |
| 已有 **WRITE** 锁，另一个线程要 READ 锁 | **不能获得**，会 **queue（排队）** |
| 已有 **READ** 锁，另一个线程要 WRITE 锁 | **不能获得**，会 **queue（排队）** |

- **每种情况下，锁都应在使用后释放，以避免锁问题**。
- **锁释放必须放在 `finally` 块里**。

> [!note] 隔离级别（高频考点）
> 原文结论：**如果每次读之前都获取 READ 锁、每次写之前都获取 WRITE 锁，那么就达到了类似 `READ_COMMITTED` 的隔离级别**（`an isolation level akin to READ_COMMITTED is achieved`）。

#### 5.4 The Locking API（p39）

以下方法在 **`Cache` 和 `Ehcache`** 上都可用：

| 方法 | 作用 |
|---|---|
| `public void acquireReadLockOnKey(Object key)` | 为给定 key 获取**读锁**（内部 `acquireLockOnKey(key, LockType.READ)`） |
| `public void acquireWriteLockOnKey(Object key)` | 为给定 key 获取**写锁**（内部 `acquireLockOnKey(key, LockType.WRITE)`） |
| `public boolean tryReadLockOnKey(Object key, long timeout) throws InterruptedException` | **尝试**获取读锁，**timeout 毫秒**内拿不到就返回 `false` |
| `public boolean tryWriteLockOnKey(Object key, long timeout) throws InterruptedException` | **尝试**获取写锁，**timeout 毫秒**内拿不到就返回 `false` |
| `public void releaseReadLockOnKey(Object key)` | 释放持有的**读锁** |
| `public void releaseWriteLockOnKey(Object key)` | 释放持有的**写锁** |
| `boolean isReadLockedByCurrentThread(Object key)` | 判断**当前线程**是否持有该 key 的读锁 |
| `boolean isWriteLockedByCurrentThread(Object key)` | 判断**当前线程**是否持有该 key 的写锁 |

```java
/** 为给定缓存 key 获取合适的读锁 */
public void acquireReadLockOnKey(Object key) {
   this.acquireLockOnKey(key, LockType.READ);
}
/** 为给定缓存 key 获取合适的写锁 */
public void acquireWriteLockOnKey(Object key) {
   this.acquireLockOnKey(key, LockType.WRITE);
}
/** 尝试在 timeout 毫秒内拿到读锁；拿不到返回 false 表示未获得 */
public boolean tryReadLockOnKey(Object key, long timeout) throws InterruptedException {
   Sync s = getLockForKey(key);
   return s.tryLock(LockType.READ, timeout);
}
/** 尝试在 timeout 毫秒内拿到写锁；拿不到返回 false 表示未获得 */
public boolean tryWriteLockOnKey(Object key, long timeout) throws InterruptedException {
   Sync s = getLockForKey(key);
   return s.tryLock(LockType.WRITE, timeout);
}
/** 释放传入 key 上持有的读锁 */
public void releaseReadLockOnKey(Object key) {
   releaseLockOnKey(key, LockType.READ);
}
/** 释放传入 key 上持有的写锁 */
public void releaseWriteLockOnKey(Object key) {
   releaseLockOnKey(key, LockType.WRITE);
}
```

> [!tip] tryXxx 与 acquireXxx 的选型
> - `acquire*`：拿不到就**一直排队**（无超时），适合必须完成的写；
> - `try*`：带 **timeout（毫秒）**，返回 **boolean** 告诉你拿到没有，且**抛 `InterruptedException`** —— 适合「拿不到就降级」的场景，也是**避免死锁**的常用手段。

#### 5.5 Supported Topologies（p40）

| 拓扑 | 是否支持显式锁 API |
|---|---|
| **standalone（独立）** | ✅ 支持 |
| **distributed（分布式）** | ✅ 支持 |
| **replicated（复制）** | ❌ **不支持** |

> [!warning] 原文措辞
> 原文：*"Except as noted in 'The Locking API' on page 39, the locking API supports the standalone and distributed cache topologies. It does not support the replicated topology."*
> 即：**除锁定 API 一节中另有说明的部分外**，支持 standalone 与 distributed，**明确不支持 replicated**。用 RMI 复制集群时不要指望显式锁生效。

---

### 6 Blocking and Self Populating Caches（p41）

> [!tip] 本章定位
> 解决 **惊群效应**（thundering herd）的现成构件，都在 **`net.sf.ehcache.constructs`** 包里。篇幅虽短（p41-p42），但**面试与生产都高频**。

#### 6.1 About Blocking and Self-Populating Caches（p42）

- **`net.sf.ehcache.constructs` 包**包含一批**应用级缓存类（applied caching classes）**，它们**用核心类来解决日常缓存问题**。
- 其中两个就是 **`BlockingCache`** 与 **`SelfPopulatingCache`**。

#### 6.2 Blocking Cache（p42）

**问题场景（原文描述）**：

1. 一个非常繁忙的网站，成千上万并发用户；
2. 用户行为**不是均匀分布的**，而是**集中涌向热门页面**；
3. 这些页面不是静态的，数据**几分钟就过期**；
4. 或者你有一些**几分钟就过期**的数据集合；
5. 每种情况下，**数据的计算成本都极其昂贵（extremely expensive to calculate）**。

**朴素加缓存的失败**：让每个线程先查缓存，没有就去取并放进去 → **在第一个用户取数据并放入缓存的这段时间内，另外十个用户也做了同样的事** → 上游系统（JSP / velocity 页面、服务层、数据库）**做了十倍于实际需要的工作**。

**BlockingCache 的解法**：

| 要点 | 说明 |
|---|---|
| 为什么叫 blocking | **所有请求同一个 key 的线程都等待第一个线程完成**（all threads requesting the same key wait for the first thread to complete） |
| 之后 | 第一个线程完成后，**其他线程直接拿到缓存条目并返回** |
| 扩展性 | **可以扩展到非常繁忙的系统** |
| 等待策略 | **每个线程可以无限期等待，或者你可以通过构造方法参数 `timeoutMillis` 指定一个超时** |

> [!note] 核心考点
> BlockingCache 的语义是：**同一个 key 的并发 miss 只放一个线程去加载**，其余线程阻塞等待。这是**以「阻塞」换「上游只被打一次」**。

#### 6.3 SelfPopulatingCache（p42）

**动机**：有时你想用 BlockingCache，但**「总是要记得释放锁」的要求会让代码变得复杂**；而且你希望**思考业务本身，而不是思考缓存**。

| 要点 | 说明 |
|---|---|
| 别称 | `SelfPopulatingCache` **等同于 pull-through cache**（一个常见缓存术语） |
| **关键约束** | `SelfPopulatingCache` **总是在 BlockingCache 之外叠加使用**（always used in addition to a BlockingCache） |
| 填充机制 | 使用一个 **`CacheEntryFactory`**，它**给定 key 就知道如何填充该条目** |

> [!note] 与第 3 章的关系
> `SelfPopulatingCache` + `CacheEntryFactory` 正是 3.1.3 **read-through** 模式的实现载体；而 `cache-as-sor` 之所以能 "solve the thundering-herd problem"（3.1.2 优点之一），靠的就是它内建的 BlockingCache 行为。

> [!info] 替代方案（原文 Note，p42）
> **JCache 启发的 `getWithLoader` 和 `getAllWithLoader`** 已直接内置于 Ehcache，它们**与 `CacheLoader` 配合使用，可以作为 `SelfPopulatingCache` 的替代品**。
> 这是 Ehcache 里两条读穿路线：**A. `SelfPopulatingCache`（装饰器 + `CacheEntryFactory`）** vs **B. `getWithLoader` / `getAllWithLoader`（Cache API + `CacheLoader`）**。详见第 9 章 **CacheLoader**。

---

### 7 Transaction Support（p45）

> [!tip] 本章定位
> 全篇**最"贵"的一章**：事务性能最差的模式要慢 **20 倍**。复习重点是三个模式的**语义差别 + 性能代价 + 与 Spring/应用服务器的集成坑**。

#### 7.1 About Transaction Support（p46）

**版本演进**：

| 版本 | 事务能力 |
|---|---|
| **Ehcache 2.0 及更高** | 支持事务 |
| **2.3.x 或更低** | **只支持 XA** |
| **自 Ehcache 2.4 起** | 支持 **Global Transactions（`xa_strict` 与 `xa` 模式）** 与 **Local Transactions（`local` 模式）** |

##### All or Nothing（p46）

> [!warning] 硬规则
> **如果一个缓存启用了事务，那么它上面的所有操作都必须发生在事务上下文内，否则会抛出 `TransactionException`**（`all operations on it must happen within a transaction context otherwise a TransactionException will be thrown`）。

##### Change Visibility（p46）

- **Ehcache 提供的隔离级别是 `READ_COMMITTED`**。
- Ehcache **可以充当 `XAResource`**，此时**支持完整两阶段提交（full two-phase commit）**。

具体规则：

| 规则 | 说明 |
|---|---|
| 事务性变更操作 | **所有会修改的变更都是事务性的**，包括 **`put()`、`remove()`、`putWithWriter()`、`removeWithWriter()`、`removeAll()`** |
| 可见性 | 变更**在 `COMMIT` 被调用之前，对本地 JVM 或跨集群的其他事务都不可见** |
| 读到的内容 | 提交前，其他事务的 `cache.get(...)` **返回旧副本** |
| **读是否阻塞** | **`Reads do not block`（读不阻塞）** |

> [!note] 核心考点
> 上面这张表就是 `READ_COMMITTED` 在 Ehcache 里的具体兑现方式：**写要排队、读不阻塞、未提交读旧值**。注意 `putWithWriter()` / `removeWithWriter()` 也在事务性变更之列——它们与第 8 章的 `CacheWriter` 直接相关。

##### Transactional Modes（p46）

| 模式 | 用途与取舍 |
|---|---|
| **`local`** | 当你希望**跨多个缓存**的变更**原子地**执行时用。可用简单 API 让**所有变更一起 commit 或 rollback**。**最适用于某个缓存里的数据是由其他缓存数据计算出来的场景**。 |
| **`xa`** | 当你缓存的是**来自其他数据存储（如 DBMS 或 JMS）的数据**，并希望在 **JTA API 控制下**原子地做这些事，**但不想承担完整两阶段提交的开销**时用。此模式下**发生崩溃时，缓存数据可能与其他参与事务的资源不同步**。因此**只有在你能容忍短暂脏数据（stale data）时才用**。 |
| **`xa_strict`** | 类似 `xa`，**但只在需要严格的 XA 灾难恢复保证时用**。此模式下**即使崩溃，缓存数据也绝不会与其他资源不同步**；代价是**性能显著下降**。 |

> [!warning] 三模式决策树
> 1. 只涉及缓存之间的原子性 → `local`；
> 2. 缓存 + DB/JMS，且能容忍崩溃后短暂不一致 → `xa`；
> 3. 缓存 + DB/JMS，且**绝不允许不一致** → `xa_strict`（接受 20 倍性能损失）。

#### 7.2 Requirements for Transactional Caches（p47）

放入事务型缓存的对象**必须**满足两条：

| 要求 | 原因 |
|---|---|
| **实现 `java.io.Serializable`** | ① 缓存在 **Terracotta 集群中分布式存储**对象时需要；② **实现隔离所用的 copy-on-read / copy-on-write 机制**也需要 |
| **重写 `equals` 和 `hashcode`** | 因为**事务性 store 依赖元素值的比较（element value comparison）**。参见 `ElementValueComparator` 与 **`elementValueComparator` 配置项** |

> [!note] 与第 3 章呼应
> 3.1.6 说 XA 缓存**永远是 copyOnRead + copyOnWrite**；这里解释了原因——**隔离就是靠这两次拷贝实现的**，而拷贝默认走 Java 序列化（所以必须 `Serializable`）。

#### 7.3 Configuring Transactional Cache（p47）

事务**按缓存逐个开启**，用 **`transactionalMode`** 属性。

| 允许值 | 含义 |
|---|---|
| `xa_strict` | 严格 XA |
| `xa` | XA |
| `local` | 本地事务 |
| `off` | **关闭（默认值）** |

```xml
<cache name="xaCache"
   maxEntriesLocalHeap="500"
   eternal="false"
   timeToIdleSeconds="300"
   timeToLiveSeconds="600"
   diskExpiryThreadIntervalSeconds="1"
   transactionalMode="xa_strict">
 </cache>
```

##### Transactional Caches with Spring（p47-p48）

使用 Spring 时注意：

| # | 注意点 |
|---|---|
| 1 | 若从 **`@Transactional` 标注的 Spring 方法**访问缓存，**应用代码里不需要 begin/commit/rollback 语句**，因为它们由 Spring 发出（emitted by Spring） |
| 2 | **Spring 和 Ehcache 都需要在内部访问 transaction manager**，因此你必须**把你选的 transaction manager 注入 Spring 的 `PlatformTransactionManager`**，同时**为 Ehcache 使用合适的查找策略（lookup strategy）** |
| 3 | **Ehcache 的默认查找策略可能无法检测到你选的 transaction manager**（例如**它检测不到 WebSphere transaction manager**）。详见 7.7 |

> [!warning] 额外坑（p48）
> 原文补充：**用某些 transaction manager（如 WebSphere）时，配置 `<tx:method>` 并设 `read-only=true` 可能有问题（could be problematic）**。

#### 7.4 Working with Global Transactions（p48）

- Ehcache **支持全局事务**。Ehcache 可以充当 **XAResource**，在 **Transaction Manager 控制下参与 JTA 事务**。
- TM 通常由**应用服务器**提供；也可以使用**第三方事务管理器**，例如 **Bitronix**。
- **使用全局事务 → 选择 `xa_strict` 或 `xa` 模式**。

##### Implementation（p48）

**实现层次：在 Store 层实现**，通过两个类：

| 类 | 作用 |
|---|---|
| **`XATransactionStore`** | **装饰底层的 `MemoryStore` 实现**，通过一个 `<XAResource>` 实现为其**增强事务隔离与两阶段提交支持** |
| **`JtaLocalTransactionStore`** | **装饰一个已被 `LocalTransactionStore` 装饰过的 cache**，使其**由标准 JTA API 控制，而不是由专有的 `TransactionController` API 控制** |

**初始化流程（3 步）**：

1. 缓存初始化时，用**提供的 `TransactionManagerLookup` 实现**查找 Transaction Manager；
2. 然后用 **`TransactionManagerLookup.register(XAResource)`** **注册新创建的 XAResource**；
3. **store 被自动配置为「对从缓存读出的、或写入缓存的每个 element 都做拷贝」→ 缓存是 copy-on-read 且 copy-on-write**。

> [!note] 核心考点
> 第 3 步解释了为什么 XA 缓存必须 `copyOnRead` + `copyOnWrite`：**这是 store 层自动配的，不是你选的**。由此也推出 7.2 的 `Serializable` 要求。

#### 7.5 Failure Recovery（p48）

**前提**：为支持 JTA 规范，**只有 prepared 事务数据是可恢复的**。
- **Prepared data 被持久化到集群上，并且内存上的锁被持有**。
- 这意味着：**非集群缓存无法持久化事务数据** → **崩溃后的恢复错误可能会由 transaction manager 报告出来**。

##### Recovery（p48）

- 出错之后的任何时刻，都可能要求一个 `XAResource` 执行 recover。
- **已 prepared 的数据在恢复期间可能被 commit，也可能被 rollback**。
- **尚未 prepared 的 XA 数据被丢弃**。
- **恢复保证随 XA 模式不同而不同**。

##### xa Mode（p48-p49）

- 在 `xa` 模式下，**缓存并不作为 XAResource 注册到 Transaction Manager**，而**仅仅是注册一个 JTA `Synchronization` 来跟随 JTA 事务的流程**。
- 后果：**如果在发生变更的节点上出现 JVM 崩溃，缓存最终可能与其他资源不一致**。
- 但：**缓存数据本身保持一致性**，因为**事务在缓存自身上仍然是完全原子的**。

##### xa_strict Mode（p49）

- 在 `xa_strict` 模式下，**缓存总是用「失败事务的 prepared XIDs 列表」来响应 Transaction Manager 的 recover 调用**。
- 那些事务分支随后**可由 Transaction Manager commit 或 rollback**。
- 此模式**支持 JTA 标准的基本 XA 机制**。

> [!note] 一句话对比
> `xa`：**只挂 Synchronization**，崩溃后缓存可能与 DB 不一致（但缓存自身原子）；
> `xa_strict`：**真注册 XAResource**，TM 可凭 prepared XIDs 做恢复，崩溃后也不会不一致。

#### 7.6 Sample Applications（p49）

##### 7.6.1 XA Sample Application（p49）

- 使用 **JBoss 应用服务器**，演示 **User managed transactions（用户管理的事务）**。
- 原文说明：虽然大多数人是在 Spring 或 EJB 容器里用 JTA 而非自己管理，但这个示例**作为演示很有用**。
- 下面这段代码（来自 `SimpleTX` servlet）展示了一个完整事务：

```java
Ehcache cache = cacheManager.getEhcache("xaCache");
UserTransaction ut = getUserTransaction();
printLine(servletResponse, "Hello...");
try {
   ut.begin();                                            // 1. 开始
   int index = serviceWithinTx(servletResponse, cache);   // 2. 事务内业务
   printLine(servletResponse, "Bye #" + index);
   ut.commit();                                           // 3. 提交
} catch(Exception e) {
   printLine(servletResponse,
       "Caught a " + e.getClass() + "! Rolling Tx back");
   if(!printStackTrace) {
       PrintWriter s = servletResponse.getWriter();
       e.printStackTrace(s);
       s.flush();
   }
   rollbackTransaction(ut);                               // 4. 异常则回滚
}
```

- 源码可从 **"Terracotta Forge"** 下载，readme 说明如何搭建。

##### 7.6.2 XA Banking Application（p49-p50）

**真实场景**：一个 Web 应用从队列里读 `<account transfer>`（账户转账）消息并尝试执行转账。
**效果**：**启用事务模式后，失败会被回滚，从而「缓存里的账户余额」始终等于「从数据库汇总出的真实余额」**。

**技术栈**：Spring Web 应用，运行在 **Jetty** 容器中，（内嵌）包含以下组件：

| 组件 | 说明 |
|---|---|
| 一个 message broker | **ActiveMQ** |
| 2 个数据库 | **embedded Derby XA instances** |
| 2 个缓存 | **transactional Ehcache** |
| 事务管理器 | 全部 XA Resource 由 **Atomikos Transaction Manager** 管理 |
| 事务划分 | 用 **Spring AOP 的 `@Transactional` 注解** |

**运行方式**：

```bash
mvn clean jetty:run                 # 启用 XA
# 然后浏览器访问： http://localhost:9080

mvn clean jetty:run -Dxa=no         # 对比：不用 XA 事务会发生什么
```

> [!tip] 复习价值
> 这个示例是**理解"缓存与 DB 一致性"最好的实验材料**：同一份代码，`-Dxa=no` 就能看到余额错乱。

#### 7.7 Transaction Managers（p50）

##### Automatically Detected Transaction Managers（p50）

Ehcache **自动检测并按下列顺序**使用这些事务管理器：

| 顺序 | TM | 备注 |
|---|---|---|
| 1 | **GenericJNDI** | 例如 GlassFish、JBoss、JTOM，以及**任何其他把自己注册到标准 JNDI 位置 `java:/TransactionManager` 的 TM** |
| 2 | **WebLogic** | since 2.4.0 |
| 3 | **Bitronix** | — |
| 4 | **Atomikos** | — |

- **不需要任何配置，开箱即用**。
- **找到的第一个被使用**（The first found is used）。

> [!warning] 顺序即优先级
> 若 classpath 里同时有多个 TM，**顺序靠前的胜出**（JNDI 里的 > WebLogic > Bitronix > Atomikos）。想改优先级必须自定义 lookup（见下）。

##### Configuring a Transaction Manager（p50）

**方式一：自定义 lookup 类**

- 若你的 TM 不在上述列表中，**或你想改变优先级** → 提供你自己的 lookup 类，基于 **`net.sf.ehcache.transaction.manager.TransactionManagerLookup`** 的实现，并在 `ehcache.xml` 中**指定它来替代 `DefaultTransactionManagerLookup`**：

```xml
<transactionManagerLookup
  class= "com.mycompany.transaction.manager.MyTransactionManagerLookupClass"
  properties="" propertySeparator=":"/>
```

**方式二：改 JNDI 查找位置**

- 给 `DefaultTransactionManagerLookup` **传 `jndiName` 属性**。下面示例给出 **GlassFish v3** 中 TM 的正确位置：

```xml
<transactionManagerLookup
  class="net.sf.ehcache.transaction.manager.DefaultTransactionManagerLookup"
  properties="jndiName=java:appserver/TransactionManager" propertySeparator=";"/>
```

| 属性 | 作用 | 示例值 |
|---|---|---|
| `class` | lookup 实现类 | `net.sf.ehcache.transaction.manager.DefaultTransactionManagerLookup` |
| `properties` | 传给 lookup 的属性串 | `jndiName=java:appserver/TransactionManager` |
| `propertySeparator` | 属性分隔符 | `;` 或 `:`（两个示例用了不同值） |

#### 7.8 Working with Local Transactions（p51）

**能力范围**：本地事务允许**单阶段提交（single-phase commit）**，作用于：
- **跨多个缓存操作**；
- **跨一个或多个缓存**；
- **且在同一 `CacheManager` 内**。

> [!note] 与全局事务的分工
> 本地事务**让你把自己对 CacheManager 的多个变更放进自己的事务里**。如果你还**想对其他资源（如数据库）做变更**，那就**对它们开一个事务并手动处理 commit / rollback 来保证一致性**——本地事务**不管**这些资源。

**控制方式**：本地事务**不由 transaction manager 控制**，而是有一套**显式 API**：
- 通过 **`cacheManager.getTransactionController()`** 取得该 CacheManager 的 **`TransactionController`** 引用；
- 然后**显式调用**事务的各个步骤。

##### 本地事务的三个步骤（p51）

| 步骤 | 语义 |
|---|---|
| **`transactionController.begin()`** | 标记**当前线程**上的本地事务开始。**变更对其他线程、其他事务不可见** |
| **`transactionController.commit()`** | 提交**调用线程上**当前事务所做的工作 |
| **`transactionController.rollback()`** | 回滚**调用线程上**当前事务所做的工作。**自 begin 以来做的变更不会被应用到缓存** |

> [!warning] 编码规范
> 原文明确：**这些步骤应放在 `try-catch` 块里并捕获 `TransactionException`；若抛出任何异常，应调用 `rollback()`**。

##### 本地事务的异常体系（p51）

本地事务有自己的异常，**全部是 `CacheException` 的子类**：

| 异常 | 触发条件 |
|---|---|
| **`TransactionException`** | 通用异常 |
| **`TransactionInterruptedException`** | 缓存处理事务期间 **`Thread.interrupt()` 被调用** |
| **`TransactionTimeoutException`** | **事务超时之后**才调用缓存操作或 commit |

##### Introductory Video（p51）

本地事务的主要作者 **Ludovic Orban** 录制了一个介绍视频（"introductory video"）。

##### Configuration（p51）

```xml
<cache name="sampleCache"
   ...
   transactionalMode="local"
 </cache>
```

##### Isolation Level（p51）

与其他事务模式一样，隔离级别是 **`READ_COMMITTED`**。

##### Transaction Timeouts（p52）

- 若事务**无法在超时期限内完成** → 抛 **`TransactionTimeoutException`**。
- 要让缓存回到一致状态 → 调用 **`transactionController.rollback()`**。
- 因为 **`TransactionController` 处于 CacheManager 级别**，所以**可以设置一个默认超时，作用于该 CacheManager 下所有缓存的所有事务**。
- **默认值是 15 秒**。修改方式：

```java
transactionController.setDefaultTransactionTimeout(int defaultTransactionTimeoutSeconds)
```

- **倒计时从 `begin()` 被调用时开始**。
- 若你估计某个事务可能超过 15 秒，可以在 begin 时覆盖默认值：

```java
transactionController.begin(int transactionTimeoutSeconds) {   // 原文结尾是 { 而非 )
```

> [!warning] 原文代码瑕疵（如实标注）
> p52 这行原文写作 `transactionController.begin(int transactionTimeoutSeconds) {` —— **方法签名以 `{` 结尾**，缺少右括号 `)`。语义上就是「带超时参数的 `begin(int)` 重载」。

##### Sample Code（p52）

```java
// 一个事务跨两个缓存执行多个操作的示例
CacheManager cacheManager = CacheManager.getInstance();
try {
   cacheManager.getTransactionController().begin();          // 1. 开始
    cache1.put(new Element(1, "one"));                       // 2. 操作 cache1
   cache2.put(new Element(2, "two"));                        // 3. 操作 cache2
   cache1.remove(4);                                         // 4. 删除
    cacheManager.getTransactionController().commit();        // 5. 提交
} catch (CacheException e) {
   cacheManager.getTransactionController().rollback()        // 6. 异常回滚
}
```

> [!note] 这就是 `local` 模式的价值
> `cache1.put` + `cache2.put` + `cache1.remove` **要么全成功要么全回滚**，且**不需要任何 TM**。前提是**两个 cache 属于同一个 CacheManager**。

#### 7.9 Performance Considerations（p52）

##### Managing Contention（p52）

若**两个事务**尝试对**同一个 element** 执行缓存操作，规则如下：

| 规则 | 说明 |
|---|---|
| 第一个事务 | **获得访问**（gets access） |
| 后续事务 | **阻塞在该缓存操作上**，直到**第一个事务完成**或**事务超时** |

> [!note] 锁的实现（p52）
> 原文 Note：**当一个 element 卷入事务时，它会被替换为一个「带 marker 的新 element」，该 marker 是 locked 的，并带有事务 ID**（`it is replaced with a new element with a marker that is locked, along with the transaction ID`）。

##### What Granularity of Locking is Used?（p52）

> [!note] 核心考点
> **Ehcache 使用存储在 Element 自身中的 soft locks（软锁），并且是基于 key 的**（`Ehcache uses soft locks stored in the Element itself and is on a key basis`）。
> 即：**锁粒度 = key 级别**，不是缓存级别，也不是全局。

##### Performance Comparisons（p53）

**前提**：任何事务型缓存都会带来开销，**对写很显著，对读几乎可忽略**。与 `transactionalMode="off"` 相比，指定 `xa` 或 `local` 后**写耗时会明显变慢**，**`xa_strict` 最慢**。

**写性能（以 `off` = 1 为基准的相对耗时）**：

| 模式 | 相对写耗时 |
|---|---|
| `off` | 无开销（基准） |
| **`xa_strict`** | **慢 20 倍** |
| `xa` | 慢 3 倍 |
| `local` | 慢 3 倍 |

**读性能（相对）**：

| 模式 | 相对读性能 |
|---|---|
| `off` | 无开销（基准） |
| **`xa_strict`** | **慢 20 倍** |
| `xa` | 慢 30% |
| `local` | 慢 30% |

> [!warning] 反直觉（高频考点）
> **`xa_strict` 的读也慢 20 倍**，而 `xa` / `local` 的读只慢 30%。原因是 `xa_strict` 需要维护可恢复的 prepared 数据（持久化到集群 + 持锁），读路径也被拖累。
> 原文结论：**只在需要完全保证时才用 `xa_strict`，否则用其他模式之一**。

#### 7.10 Potential Timeouts in a Transactional Cache（p53）

**问题**：为什么有些线程**经常超时并抛异常**？

**答案**：在事务型缓存中，**每当 element 被更新、删除或添加，写锁就生效**。在并发访问下，**这些锁导致一些线程阻塞并表现为死锁**。最终，**死锁的线程会超时（并抛异常），以避免卡在死锁状态中**。

> [!note] 这是"故意的"
> 超时不是 bug，而是**用超时打破潜在死锁**的设计：宁可抛 `TransactionTimeoutException`，也不让线程永久挂住。若频繁出现，应检查是否有两个事务**以不同顺序访问同一批 key**。

#### 7.11 Transactions in Write-Behind and Write-Through Caches（p53）

| 组合 | 结论 |
|---|---|
| 事务缓存 + writer（通用） | **写操作会排队，直到事务提交时**才执行（write operations are queued until transaction commit time） |
| **纯 write-through** | 其潜在的 **`XAResource` 会参与到同一个事务里** |
| **write-behind** | **支持，但可能不应与 XA 事务缓存一起使用** —— 因为那些操作**永远不会成为同一事务的一部分**；**你的 writer 还要自己负责获取一个新的事务** |
| write-through + **非 XA 资源** | 也可行，但**无法保证这些写操作执行之后事务一定会成功** |
| 写操作中**抛异常** | **任何在这些写操作期间抛出的异常都会导致事务被回滚** —— 通过让 **`UserTransaction.commit()` 抛出 `RollbackException`** |

> [!warning] 核心结论
> **write-behind 与 XA 事务缓存是"能配但不该配"的组合**。原因与 3.1.5 完全一致：**write-behind 的写发生在事务范围之外**，因此无法被纳入 XA 事务；恢复一致性成为 writer 自己的责任。

#### 7.12 Support for Other Transaction Systems（p54）

##### Is IBM WebSphere Transaction Manager supported?（p54）

**Mostly（基本支持）**。

| 模式 | WebSphere 支持情况 |
|---|---|
| **`xa_strict`** | ❌ **不支持** —— 因为**每个 WebSphere 版本都是一种定制实现**，即**没有稳定的接口可供实现** |
| **`xa`** | ✅ 支持（它使用 **TransactionManager callbacks**） |
| **`local`** | ✅ 支持 |

- 使用 Spring 时，**确保配置在 `PlatformTransactionManager` 与 WebSphere TM 方面设置正确**。
- **验证 Ehcache 是否会成功的方法**（原文给出的自检步骤）：
  1. 尝试手动注册一个 `com.ibm.websphere.jtaextensions.SynchronizationCallback` 到 `ExtendedJTATransaction`；
  2. 从 JNDI 获取 **`java:comp/websphere/ExtendedJTATransaction`**；
  3. 将其**强转为 `com.ibm.websphere.jtaextensions.ExtendedJTATransaction`**；
  4. 调用 **`registerSynchronizationCallbackForCurrentTran`** 方法。
  5. **如果你成功了，Ehcache 也应该会成功**。

##### Are Hibernate Transactions Supported?（p54）

- Ehcache **对 Hibernate 而言是一个 "transactional" 缓存**。
- **`net.sf.ehcache.hibernate.EhCacheRegionFactory`** 支持**配置了 `<cache usage="transactional"/>` 的 Hibernate 实体**。

##### How Do I Make WebLogic 10 Work with a Transactional Cache?（p54）

**问题**：WebLogic 使用了一项 **Ehcache 实现不支持的优化** —— **默认情况下 WebLogic 10 会派生线程，并行地在每个 XAResource 上启动事务**。

**为什么不行**：因为 **Ehcache 需要事务工作在同一个 Thread 上执行**。

**解法**：在你的 **domain 配置**里**把 `parallel-xa-enabled` 选项设为 `false` 以关闭该优化**：

```xml
 <jta>
    ...
    <checkpoint-interval-seconds>300</checkpoint-interval-seconds>
    <parallel-xa-enabled>false</parallel-xa-enabled>
    <unregister-resource-grace-period>30</unregister-resource-grace-period>
    ...
 </jta></p>
```

> [!warning] 原文 XML 瑕疵（如实标注）
> 上面这段原文末尾带了一个多余的 `</p>`（HTML 标签残留，PDF 转换遗留）。有效内容就是 `<jta>` 块，关键是 `<parallel-xa-enabled>false</parallel-xa-enabled>`。

##### How Do I Make Atomikos Work with a Cache in "xa" Mode?（p54-p55）

- **原因**：Atomikos 有 **"一个 bug"**，它使 `xa` 模式的**正常事务终止机制不可靠**。
- **内置替代方案**：该事务模式内置了**替代的终止机制（alternative termination mechanism）**，在以下两种情况下**自动启用**：
  - 系统属性 **`net.sf.ehcache.transaction.xa.alternativeTerminationMode` 设为 `true`**；**或**
  - **检测到 Atomikos 是控制性的 transaction manager**。
- **附加要求**：该替代终止模式**对 transaction manager 使用线程的方式有严格要求**，**Atomikos 的默认设置不行**，必须配置：

```properties
com.atomikos.icatch.threaded_2pc=false
```

> [!note] 记忆点
> Atomikos + `xa` 模式 = 必然走 alternative termination mode → 必须 `threaded_2pc=false`。同样呼应 WebLogic 那条：**线程不能被 TM 换来换去**。

---

### 8 Write-Through and Write-Behind Caches（p57）

> [!tip] 本章定位
> 第 3 章讲了「模式是什么」，本章讲「**CacheWriter** 怎么配、怎么写、出问题怎么办」。九节 = **概念与收益/代价 → 组合用法 → 示例 → 配置（XML + Java）→ 全部属性 → API → SPI → 队列监控 → 异常处理**。

#### 8.1 About Write-Through and Write-Behind Caches（p58）

**定义**：**写穿**（write-through caching）是一种缓存模式，**对缓存的写会引发对底层资源的写**。此时**缓存充当底层资源的一个门面（facade）**。在这种模式下，**通常也顺便做 read-through 是有意义的**。

**write-behind 与它的关系**：**使用相同的客户端 API**，区别在于——**写是异步发生的（the write happens asynchronously）**。

> [!note] 底层资源是什么
> 虽然**文件系统或 web-service 客户端**也可以作为 write-through 缓存门面之下的资源，但**最常见的底层资源是数据库**。原文为简化讨论，**一律以数据库为例**。

##### Potential Benefits of Write-Behind（p58）

**主要收益：数据库卸载（database offload）**。可通过三种方式实现：

| 手段 | 机制 | 原文例子 |
|---|---|---|
| **Time shifting（时间平移）** | **把写移到某个特定时刻或时间段** | 把写攒起来**在夜间**执行，或**在每小时过 5 分**时执行，以避开争用高峰 |
| **Rate limiting（限流）** | **把写摊开以削平峰值** | POS（销售终端）网络的日结流程：同一时区的**所有 POS 节点会同时写**，形成巨大峰值。**用限流把写限制在 100 TPS，用几个小时把写队列消化掉** |
| **Conflation（合并）** | **合并写以减少事务数** | 数据库某行的值被 **5 次写**更新：10 → 20 → 31 → 40 → 45。**用合并后，5 个事务被 1 个「从 10 更新到 45」的事务取代** |

> [!note] 权衡原则
> 原文：**这些收益必须与所带来的限制与约束相权衡**（`These benefits must be weighed against the limitations and constraints imposed`）。

##### Limitations & Constraints of Write-Behind（p58）

###### Transaction Boundaries（p58）

| 场景 | 事务边界在哪 |
|---|---|
| 缓存参与 JTA 事务（即为 **XAResource**） | 缓存**可以与数据库保持一致**；**对数据库的写、commit 或 rollback 都发生在事务边界上** |
| **write-behind** | **对资源的写发生在「对缓存的写」之后**。**事务边界是「写进待处理队列」，而不是 write behind 本身** |
| **write-through** | **commit 可以被调用，缓存与底层资源可以同时被提交** |

> [!warning] 核心考点
> **因为数据库是在事务之外被写的，所以最终那次写总有失败的风险**。虽然**可以用重试次数与延迟来缓解**，但**可能仍需要补偿动作（compensating actions）**。

###### Time Delay（p59）

- 异步写的**直接推论**：**缓存被更新** 与 **数据库被更新** 之间存在**延迟**。
- 这引入了**缓存与数据库之间的不一致**：**缓存持有正确的值，数据库最终会与缓存一致（eventually consistent）**。
- **传入 `CacheWriter` 方法的数据，是「写操作发生时」缓存条目的一个快照**。
- 后果：**对数据库的读会导致加载到不正确的数据**。

###### Applications Tolerant of Inconsistency（p59）

**应用必须能容忍不一致的数据**。原文给出两个可容忍的例子：

| 例子 | 为什么可容忍 |
|---|---|
| 数据库只做**日志型事务且只有 append（追加）** | 没有覆盖写，数据不会被破坏 |
| 读操作由应用中**不做写的部分**完成 | **数据不可能被破坏**；且应用能容忍延迟。例如**新闻应用**：读者看到的文章正是被写入的那些 |

> [!warning] 补充注意
> 原文：**如果有其他应用在写数据库，那么缓存经常会与数据库不一致**。

###### Time Synchronization Across Nodes（p59）

- **理想情况下各节点时间应同步**。
- **write-behind 队列一般按「缓存操作的时间戳」顺序写入底层资源**，但**没有保证的顺序**。
- **如果所有节点使用相同的时间，顺序会更加一致**。
- 实现方式：**配置系统时钟，用 NTP（Network Time Protocol）与时间权威同步**。

###### No Ordering Guarantees（p59）

- **write-behind 队列里的项通常是有序的，但这没有保证**。在某些情况下，项**可能被乱序处理**。
- 另外，**使用批处理时，write 集合与 delete 集合是分别聚合的**，并且**在 CacheWriter 内部可能以不同于队列所用顺序的顺序被处理**。
- **你的应用必须容忍项被重排，或者需要在你的 CacheWriter 实现里对此做补偿**。可行做法举例：

| 补偿做法 | 说明 |
|---|---|
| **在缓存元素里使用版本控制（versioning）** | 你可能需要**显式地给元素加版本** |
| **与底层资源做校验（Verifications）** | 检查这个已排定的 write-behind 操作**是否仍然有意义** |

> [!warning] 自动版本化的限制（重要）
> 原文：**自动版本化默认是关闭的**，且**只对「非集群的 MemoryStore 缓存」有效**。
> **分布式缓存，或使用 off-heap / disk store 的缓存，不能使用自动版本化**。
> 开启方式：设置系统属性 **`net.sf.ehcache.element.version.auto`**（**默认 false**）。
> **注意：如果对上述不合格的缓存类型打开该属性，自动版本化会「静默失败」（silently fail）** —— 不报错，但也不生效。

###### Introductory Video（p60）

Write Behind 的主要作者 **Alex Snaps** 录制了一个介绍视频。

#### 8.2 Using a Combined Read-Through and Write-Behind Cache（p60）

**对不能容忍不一致的应用**，原文给出的**最简单解法**：

> [!note] 核心结论
> **应用总是通过「它写入时所用的同一个缓存」去读**。只要**所有数据库写都经由缓存完成，一致性就有保证**。

**使用 read-through + write-behind 时需要考虑的三个方面**：

| 方面 | 要点 |
|---|---|
| **Lazy Loading（懒加载）** | **启动时不需要把整个数据集加载进缓存**。read-through 缓存使用一个 **`CacheLoader`，按需把数据加载进缓存** → 缓存可以**被懒填充** |
| **Caching of a Partial Dataset（部分数据集）** | 若**整个数据集放不进缓存**，则**有些读会 miss 并落到 `CacheLoader`，进而打到数据库**。此时**若某次写已发生但尚未因 write-behind 落到数据库，数据库就是不一致的**。最简单解法：**确保整个数据集都在缓存里** → 这对缓存在**过期与驱逐**两方面的配置提出了要求 |
| **Eviction（驱逐）** | **当缓存达到最大元素数时，会发生元素驱逐或 flush**。务必**把缓存大小配得合适以避免驱逐或 flush**。参见 Configuration Guide 的 "Sizing Storage Tiers" |
| **Expiry（过期）** | **即使整个数据集放得进缓存，元素也可能因过期而被驱逐**。因此**应把 `timeToLive` 与 `timeToIdle` 都设为 eternal（"0"）来防止这种情况** |

> [!warning] 实践要点（本章最容易漏的一条）
> 想用「read-through + write-behind」且要求一致，必须做到：**整个数据集常驻缓存** → 于是 **TTL 和 TTI 都要设为 eternal（0）**，**缓存容量要足够大避免驱逐**。否则一旦 miss 打到 DB，就会读到尚未落库的旧值。

#### 8.3 Write-Behind Sample Application（p60）

- 有一个 **raffle（抽奖）示例 Web 应用**，**完整演示如何使用 write behind**。
- 也可以从 **github.com** "check out" 出 **Ehcache Raffle application**，它演示了 **Cache Writers 与 Cache Loaders**。

#### 8.4 Configuring a Cache Writer（p61）

配置选项很多，完整属性列表见 **`CacheWriterConfiguration`** 类的 Javadoc。

##### XML 配置示例（p61）

```xml
<!-- 示例 1：write-behind，带完整属性 + 自定义工厂 -->
<cache name="writeThroughCache1" ... >
<cacheWriter writeMode="write-behind" maxWriteDelay="8" rateLimitPerSecond="5"
        writeCoalescing="true" writeBatching="true" writeBatchSize="20"
        retryAttempts="2" retryAttemptDelaySeconds="2">
   <cacheWriterFactory class="com.company.MyCacheWriterFactory"
                   properties="just.some.property=test; another.property=test2"
           propertySeparator=";"/>
</cacheWriter>
</cache>

<!-- 示例 2：最简形式（全部默认） -->
<cache name="writeThroughCache2" ... >
 <cacheWriter/>
</cache>

<!-- 示例 3：write-through + 异常通知监听器 -->
<cache name="writeThroughCache3" ... >
 <cacheWriter writeMode="write-through" notifyListenersOnException="true"
      maxWriteDelay="30" rateLimitPerSecond="10" writeCoalescing="true"
      writeBatching="true" writeBatchSize="8" retryAttempts="20"
      retryAttemptDelaySeconds="60"/>
</cache>

<!-- 示例 4：write-through，所有可调项置零/关闭 -->
<cache name="writeThroughCache4" ... >
 <cacheWriter writeMode="write-through" notifyListenersOnException="false"
      maxWriteDelay="0" rateLimitPerSecond="0" writeCoalescing="false"
      writeBatching="false" writeBatchSize="1" retryAttempts="0"
      retryAttemptDelaySeconds="0">
 <cacheWriterFactory class="net.sf.ehcache.writer.WriteThroughTestCacheWriterFactory"/>
 </cacheWriter>
</cache>

<!-- 示例 5：write-behind，关闭批处理 -->
<cache name="writeBehindCache5" ... >
 <cacheWriter writeMode="write-behind" notifyListenersOnException="true"
      maxWriteDelay="8" rateLimitPerSecond="5" writeCoalescing="true"
      writeBatching="false" writeBatchSize="20"
      retryAttempts="2" retryAttemptDelaySeconds="2">
 <cacheWriterFactory class="net.sf.ehcache.writer.WriteThroughTestCacheWriterFactory"
                 properties="just.some.property=test; another.property=test2"
         propertySeparator=";"/>
 </cacheWriter>
</cache>
```

##### Java 编程式配置（p61-p62）

```java
Cache cache = new Cache(
  new CacheConfiguration("cacheName", 10)
   .cacheWriter(new CacheWriterConfiguration()
     .writeMode(CacheWriterConfiguration.WriteMode.WRITE-BEHIND)  // 原文写成连字符，应为 WRITE_BEHIND
     .maxWriteDelay(8)
     .rateLimitPerSecond(5)
     .writeCoalescing(true)
     .writeBatching(true)
     .writeBatchSize(20)
     .retryAttempts(2)
     .retryAttemptDelaySeconds(2)
     .cacheWriterFactory(new CacheWriterConfiguration.CacheWriterFactoryConfiguration()
        .className("com.company.MyCacheWriterFactory")
        .properties("just.some.property=test; another.property=test2")
        .propertySeparator(";"))));
```

> [!warning] 原文代码瑕疵（如实标注）
> 上面第 4 行原文写作 `CacheWriterConfiguration.WriteMode.WRITE-BEHIND` —— **Java 枚举常量不能用连字符**，应为 **`WRITE_BEHIND`**。这是 PDF/文档排版的笔误。

##### 直接注册 CacheWriter 实例（p62）

**不只是靠 `CacheWriterFactoryConfiguration` 来创建 writer**，也可以**从 Java 代码里显式注册一个 `CacheWriter` 实例**。

> [!note] 为什么需要这种方式
> 原文：**这让你可以引用本地资源，例如数据库连接或文件句柄**（`This allows you to refer to local resources like database connections or file handles`）—— 工厂方式靠字符串 properties 传参，拿不到活对象。

```java
Cache cache = manager.getCache("cacheName");
MyCacheWriter writer = new MyCacheWriter(jdbcConnection);   // 直接把连接传进去
cache.registerCacheWriter(writer);
```

#### 8.5 CacheWriterFactory Attributes（p62）

`CacheWriterFactory` 支持以下属性：

##### All modes（p62）

| 属性 | 说明 |
|---|---|
| **`write-mode [write-through \| write-behind]`** | 以 write-behind 还是 write-through 模式运行。**默认是 `write-through`** |

##### write-through mode only（p62）

| 属性 | 说明 |
|---|---|
| **`notifyListenersOnException`** | 当**一次 store 操作发生异常时，是否通知监听器**。**默认 `false`**。**若使用了缓存复制（cache replication），应把该属性设为 `true`，以确保对底层存储的变更被复制出去** |

> [!warning] 原文内部矛盾（显式标注）
> 8.5 明确把 `notifyListenersOnException` 归在 **"write-through mode only"** 之下；但 8.4 的 **示例 5 `writeBehindCache5`** 却在 **`writeMode="write-behind"`** 上同时写了 `notifyListenersOnException="true"`。
> **两处互相矛盾**，本文原样保留两者，不做调和。复习时以「该属性控制『写失败时是否通知监听器』」这一语义为准。

##### write-behind mode only（p62-p63）

| 属性 | 默认值 | 说明 |
|---|---|---|
| **`writeBehindMaxQueueSize`** | **`0`（表示无界 unbounded）** | **每个队列（或每个 bucket，若队列有多个 bucket）允许的最大元素数**。当尝试添加元素时**会检查队列（或 bucket）大小，若已满则该操作被阻塞，直到大小减少 1**。**注意：正在处理中的元素或批（以及被合并的元素）不计入该 size 值**。编程式设置：`net.sf.ehcache.config.CacheWriterConfiguration.setWriteBehindMaxQueueSize()` |
| **`writeBehindConcurrency`** | **`1`** | **节点上该缓存的「线程-bucket 对」的数量**。**每个线程使用为 write-behind 配置的那些设置**。例：若 `rateLimitPerSecond=100`，**每个线程-bucket 对每秒最多执行 100 次操作**；此时设 `writeBehindConcurrency="4"` 意味着**该节点上该缓存每秒最多 400 次操作**。编程式：`...setWriteBehindConcurrency()` |
| **`maxWriteDelaySeconds`** | **`0`** | **write behind 之前等待的最大秒数**。**若设为大于 0 的值，则允许操作在队列中堆积，从而实现有效的合并与批处理优化** |
| **`rateLimitPerSecond`** | — | **每秒允许的 store 操作最大数** |
| **`writeCoalescing`** | **`false`** | **是否使用写合并**。设为 `true` 时，**若 write-behind 队列中存在对同一 key 的多个操作，则只执行最近的那次写（其余是冗余的）**。**这可以极大降低底层资源的负载** |
| **`writeBatching`** | **`false`** | **是否批处理写操作**。设为 `true` 时，**会调用 `storeAll` 和 `deleteAll`，而不是对每个 key 调用 `store` 和 `delete`**。**数据库之类的资源在更新被批处理后可以更高效地执行，从而降低负载** |
| **`writeBatchSize`** | **`1`** | **每个批次包含的操作数**。**若 write-behind 队列里的条目少于批大小，则使用队列长度**。注意：**批处理是跨操作类型拆分的** —— 例如批大小为 10，若队列里有 **5 个 put 和 5 个 delete，CacheWriter 就会被调用**；**它不会等到凑够 10 个 put 或 10 个 delete** |
| **`retryAttempts`** | **`1`** | **从队列尝试写的次数** |
| **`retryAttemptDelaySeconds`** | — | **重试前等待的秒数** |

> [!note] 命名不一致（原文如此）
> 属性说明里叫 **`maxWriteDelaySeconds`**，而 XML 示例里写作 **`maxWriteDelay`**（如 `maxWriteDelay="8"`），Java Builder 里是 **`.maxWriteDelay(8)`**。三个地方三种写法，指同一个东西。

> [!question] 自测
> 想让「同一 key 的连续写只落库最后一次」→ 开 `writeCoalescing=true`。
> 想把「峰值削平到每秒 N 次写」→ 设 `rateLimitPerSecond=N`。
> 想「攒一批再提交」→ `writeBatching=true` + `writeBatchSize=N` + `maxWriteDelaySeconds>0`。

#### 8.6 API（p63）

> [!note] 原文结构提示
> p63 的 "API" 一节**第一句先讲的是 CacheLoader 的 API 入口**（`cache.getWithLoader(...)`），然后才讲 CacheWriter。这与本章标题（Write-Through/Write-Behind）略有交叉，原文如此。

| 组件 | API 入口 |
|---|---|
| **`CacheLoader`** | 通过 **`cache.getWithLoader(...)`** 方法暴露给 API 使用 |
| **`CacheWriter`** | 通过 **`cache.putWithWriter(...)`** 与 **`cache.removeWithWriter(...)`** 方法暴露 |

**`putWithWriter` 的 Javadoc 语义（重要，逐条记）**：

```java
/**
* Put an element in the cache writing through a CacheWriter. If no CacheWriter
* has been set for the cache, then this method has the same effect as
* cache.put().
*
* Resets the access statistics on the element, which would be the case if
* it has previously been gotten from a cache, and is now being put back.
*
* Also notifies the CacheEventListener, if the writer operation succeeds, that:
*
* - the element was put, but only if the Element was actually put.
* - if the element exists in the cache, that an update has occurred, even if
* the element would be expired if it was requested
*
* @param element An object. If Serializable it can fully participate in
* replication and the DiskStore.
* @throws IllegalStateException    if the cache is not
*    {@link net.sf.ehcache.Status#STATUS_ALIVE}
* @throws IllegalArgumentException if the element is null
* @throws CacheException
*/
void putWithWriter(Element element) throws IllegalArgumentException,
IllegalStateException, CacheException;
```

| 要点 | 说明 |
|---|---|
| 无 writer 时 | **若缓存没设过 `CacheWriter`，该方法效果等同 `cache.put()`** |
| **访问统计** | **会重置该 element 的访问统计**（适用于「之前从缓存 get 出来、现在又 put 回去」的情形） |
| **事件通知前提** | **只有当 writer 操作成功时**，才会通知 `CacheEventListener` |
| 通知内容 ① | **该元素被 put** —— **但仅当该 Element 确实被 put 了** |
| 通知内容 ② | **若该元素已存在于缓存中，则通知发生了 update** —— **即使该元素在被请求时本会过期** |
| 可序列化 | element **若 `Serializable`，就能完整参与复制与 DiskStore** |
| 异常 | `IllegalStateException`（**缓存不是 `STATUS_ALIVE`**）、`IllegalArgumentException`（**element 为 null**）、`CacheException` |

> [!note] 完整 API 见 `Cache` Javadoc（`http://www.ehcache.org/apidocs/2.10.1/`）。

#### 8.7 SPI（p64）

**write-through 的 SPI 就是 `CacheWriter` 接口** —— **实现者在其实现里执行对底层资源的写**。

**接口 Javadoc 中的关键说明（原文，信息密度极高）**：

| 主题 | 原文要点 |
|---|---|
| 基本职责 | `CacheWriter` 是用于**对底层资源做 write-through 与 write-behind 缓存**的接口。**若为一个缓存配置了它，缓存操作就会调用它的方法**：**cache put 导致 writer 的 write；cache remove 导致 writer 的 delete** |
| **Write-Through** | 在 write-through 模式下，**缓存操作会发生，且 writer 操作会在 `CacheEventListener` 被通知之前发生**。**若写操作失败会抛异常**。**这可能导致缓存与底层资源不一致**。为避免这一点，**缓存与底层资源应被配置为参与同一个事务**，失败时**用 rollback 把各组件恢复到一致状态** |
| **Write-Behind** | 在 write-behind 模式下，**写被写入一个 write-behind 队列**，由**一个独立的执行线程**以**可配置的方式**写出。**与 Terracotta Server Array 一起使用时，该队列是高可用的**；此外，**集群中的任何节点都可以执行 write-behind 操作** |
| 创建与配置 | `CacheWriter` **可以用 `CacheWriterFactory` 创建**；**writer 实际被调用的方式由为该缓存设置的 `CacheWriterConfiguration` 决定** |

> [!info] 作者信息（原文）
> `CacheWriter` 接口的 Javadoc 署名：**@author Greg Luck**、**@author Geert Bevin**。

##### CacheWriter 接口全部方法（p64-p66）

```java
public interface CacheWriter {
  /**
   * 创建该 writer 的副本（clone）。
   * 该方法只会被 ehcache 在「缓存初始化之前」调用。
   * 实现若不支持 clone，应抛 CloneNotSupportedException ——
   * 但那样它们就不能与 defaultCache 一起使用了。
   */
  public CacheWriter clone(Ehcache cache) throws CloneNotSupportedException;

  /**
   * 通知 writer 自行初始化。
   * 该方法在 Cache 的 initialise 方法期间、且状态已改为 alive 之后被调用。
   * 此方法中执行缓存操作是合法的。
   */
  void init();

  /**
   * 实现方可能在做各种特殊的事，需要在 dispose 时清理。
   * 注意：该方法被调用时，缓存操作是非法的 —— 缓存本身已部分销毁。
   */
  void dispose() throws CacheException;

  /**
   * 把指定 value 以指定 key 写入底层存储。
   * 该方法同时支持「某 key 的创建」与「某 key 的值更新」。
   */
  void write(Element element) throws CacheException;

  /**
   * 把指定的 Elements 写入底层存储（同时支持 insert 与 update）。
   * 若该操作在「部分成功之后」失败（抛异常），约定是：
   *   已成功写入的条目要从传入的 mapEntries 中移除，
   *   以此表明「留在 map 里的那些条目」的写操作失败了或尚未尝试。
   */
  void writeAll(Collection<Element> elements) throws CacheException;

  /**
   * 从存储中删除该缓存条目。
   */
  void delete(CacheEntry entry) throws CacheException;

  /**
   * 对给定集合中的 key（若存在）从底层存储移除数据与 key。
   * 若在部分成功之后失败，约定同上：已成功擦除的 key 要从集合中移除。
   */
  void deleteAll(Collection<CacheEntry> entries) throws CacheException;

  /**
   * 每当某个 Element 无法被 writer 处理、且所有 retryAttempts 都已尝试过，
   * 就会调用本方法。
   * 启用批处理时，失败批次中的所有元素都会被传给本方法。
   * 尽量不要从本方法抛 RuntimeException；若发生 Exception，会被记日志，
   * 但那个元素仍然会丢失。
   * @param element       触发失败的 Element，或失败批次中的某一个元素
   * @param operationType 我们试图执行的操作类型
   * @param e             最后一次重试时 Writer 抛出的 RuntimeException
   */
  void throwAway(Element element, SingleOperationType operationType, RuntimeException e);
}
```

| 方法 | 调用时机 / 语义 | 关键约束 |
|---|---|---|
| `clone(Ehcache cache)` | **只在缓存初始化之前由 ehcache 调用** | **不支持 clone 要抛 `CloneNotSupportedException`，但那样就不能与 `defaultCache` 一起用** |
| `init()` | **Cache 的 `initialise` 期间、状态已置为 alive 之后** | **此方法中执行缓存操作是合法的** |
| `dispose()` | 清理时 | **该方法被调用时缓存操作是非法的（缓存已部分销毁）** |
| `write(Element)` | 单条写 | 同时支持创建与更新 |
| `writeAll(Collection<Element>)` | 批量写 | **部分成功后失败 → 把已成功的条目从集合里移除** |
| `delete(CacheEntry)` | 单条删 | 参数是 **`CacheEntry`** 而非 `Element` |
| `deleteAll(Collection<CacheEntry>)` | 批量删 | 约定同 `writeAll` |
| `throwAway(...)` | **所有重试都失败后** | **开启批处理后，失败批次里的所有元素都会被传入**；**尽量别抛 RuntimeException；抛了也只是记日志，元素照样丢** |

> [!warning] 高频考点：`init()` vs `dispose()` 的"合法性"相反
> - `init()`：**缓存操作合法**（此时缓存已 alive）；
> - `dispose()`：**缓存操作非法**（缓存已被部分销毁）。
> 在 `dispose()` 里调 `cache.get()` 是错的。

#### 8.8 Monitoring the Size of Write-Behind Queue（p66）

```java
// 获取队列长度
net.sf.ehcache.statistics.LiveCacheStatistics#getWriterQueueLength()
```

| 返回值 | 含义 |
|---|---|
| **≥ 0** | **本地队列（所有本地 bucket）中等待被处理的元素数量** |
| **`-1`** | **不存在 write-behind 队列** |

> [!warning] 统计口径（易错）
> **正在被处理中的元素或批（以及被合并/coalesced 的元素）不计入返回值** —— 与 8.5 里 `writeBehindMaxQueueSize` 的口径一致。因此这个值**不代表"未落库的数据总量"**，只是"排队中的量"。

#### 8.9 Handling Exceptions that Occur After a Writer is Called（p66）

**流程**：

1. **所有重试次数都执行完之后**，一旦发生异常，**该元素（或该批的所有元素）会被传给 `net.sf.ehcache.writer.CacheWriter#throwAway()`**；
2. **用户可以对这个写失败的元素做最后一次处理**；
3. 在该方法里你会收到：**最后一次抛出的 `RuntimeException` 的引用** + **对该元素执行失败的操作类型**；
4. **从该方法抛出的任何 Exception 都只会被记日志并忽略** —— **该元素将永远丢失**。

> [!warning] 硬性提醒
> 原文：**实现者在该最后方法里务必做好恰当的异常处理（it is important that implementers are careful about proper Exception handling in that last method）**。这是**数据丢失的最后一道关口**，错过就没有了。

**推荐模式（原文 "A handy pattern"）**：

> [!tip] 死信缓存（Dead-Letter Cache）
> **用一个 eternal 缓存（可能也配了 writer，因此是持久化的）来存储失败的操作及其元素**。
> **用户可以监控那个缓存，并在之后手动介入处理这些错误**。
> 这是把「异步写失败 → 数据永久丢失」变成「失败可观测、可补偿」的标准做法。

---

### 9 Cache Loaders（p67）

> [!tip] 本章定位
> 读穿（**read-through**）的**第二种实现路线**。第 3 章的 `SelfPopulatingCache` + `CacheEntryFactory` 是**装饰器路线**；本章的 **CacheLoader** 是**内建进核心 Cache 类**的路线，支持**同步 get** 与**异步预热**两种用法，还能**串成链**。

#### 9.1 About Cache Loaders（p68）

**定义**：`CacheLoader` 是一个接口，**规定了带多种参数的 `load()` 与 `loadAll()` 方法**。

- `CacheLoader` **被内建（incorporated）到核心 Ehcache 类中**，并且**可以在 `ehcache.xml` 里配置**。

**触发它的 Cache 方法（4 个，同步/异步各 2 个）**：

| 方法 | 同步性 | 用途 |
|---|---|---|
| **`getWithLoader`** | **同步（synchronous）** | 读穿取单条 |
| **`getAllWithLoader`** | **同步（synchronous）** | 读穿取多条 |
| **`load`** | **异步（asynchronous）** | **缓存预热（cache warmers）** |
| **`loadAll`** | **异步（asynchronous）** | **缓存预热（cache warmers）** |

> [!note] 核心考点（两条）
> 1. **这些方法会在「所请求的 key 或 keys 没有条目」时才去调用 `CacheLoader`**（即有值就不调）。
> 2. **`get...` 方法遵循 pull-through cache 模式；`load...` 方法用作缓存预热器（cache warmers）**。

**与 `CacheEntryFactory` / `SelfPopulatingCache` 的关系**：

| 对比项 | `CacheLoader` | `CacheEntryFactory` |
|---|---|---|
| 相似度 | 二者**相似** | 二者**相似** |
| 形态 | **内建在 Cache 里** | **`SelfPopulatingCache` 是 Ehcache 的装饰器（decorator）** |

**配置方式与链式行为**：

- `CacheLoader` **既可以声明式配置在 `ehcache.xml`，也可以编程式配置**。
- **若设置了某个 `CacheLoader`，它就成为默认的 `CacheLoader`**。
- **某些调用 loader 的方法允许传入一个「覆盖用的」`CacheLoader` 作为参数**（override）。
- **可以注册多个 `CacheLoader`，此时这些 loader 形成一条链（chain），按顺序执行**。
- **若某个 loader 返回 `null`，则调用链中的下一个**。

> [!note] 记忆点：责任链模式
> 多 loader = **责任链**，**返回 null = 交给下一个**。这让你能组合「先查本地文件 → 再查 DB → 最后查远程服务」这样的多级加载策略。

#### 9.2 Declarative Configuration（p68）

**`cacheLoaderFactory` 元素**用于指定一个 `CacheLoader`，该 loader **既可用于异步也可用于同步**地把对象加载进缓存。

```xml
<cache ...>
 <cacheLoaderFactory class="com.example.ExampleCacheLoaderFactory"
                             properties="type=int,startCounter=10"/>
</cache>
```

- **可以添加多个 `cacheLoaderFactory` 元素**，此时 **loader 形成链并按顺序执行**；**若某个 loader 返回 null，则调用链中的下一个**。

#### 9.3 Implementing a CacheLoaderFactory and CacheLoader（p68）

##### CacheLoaderFactory（p68-p69）

`CacheLoaderFactory` 是**用于创建 `CacheLoader` 的抽象工厂**。实现者应提供**自己的具体工厂，继承这个抽象工厂**，然后**在 `ehcache.xml` 里配置**。

> [!note] 三个 `createCacheLoader` 重载（对应三条创建路径）
> 原文：「**有一个用于 JSR107 Cache Loaders 的工厂方法，和一个用于 Ehcache 的**。**Ehcache loader 是 JSR107 Cache Loader 的子接口**。」
> 并且：**JCache 与 Ehcache 的 API 都允许以编程方式设置 `CacheLoader`**。

```java
/**
* 用于创建 cache loaders 的抽象工厂。实现者应提供自己的具体工厂继承本工厂。
*
* 有一个工厂方法用于 JSR107 Cache Loaders，一个用于 Ehcache 的。
* Ehcache loader 是 JSR107 Cache Loader 的子接口。
*
* 注意：JCache 与 Ehcache 的 API 也允许以编程方式设置 CacheLoader。
* @author Greg Luck
*/
public abstract class CacheLoaderFactory {
  /** 用 JSR107 的创建机制创建 CacheLoader。
   *  本方法由 net.sf.ehcache.jcache.JCacheFactory 调用。
   *  environment 与传入 JCacheFactory 的相同，工厂可从中提取所需属性。 */
  public abstract net.sf.jsr107cache.CacheLoader createCacheLoader(Map environment);

  /** 用 Ehcache 配置机制创建 CacheLoader，在关联缓存被创建时调用。
   *  properties 是「实现相关的属性」，在 ehcache.xml 中以逗号分隔的名值对配置。 */
  public abstract net.sf.ehcache.loader.CacheLoader createCacheLoader(Properties properties);

  /** @param cache 该扩展应持有的缓存引用，其生命周期应与之绑定
   *  @param properties 以分隔符分隔的名值对属性（在 ehcache.xml 中配置） */
  public abstract CacheLoader createCacheLoader(Ehcache cache, Properties properties);
}
```

##### CacheLoader 接口（p69-p70）

**该工厂创建 `CacheLoader` 接口的具体实现**。**`CacheLoader` 被绑定到缓存的生命周期**：**`init()` 在缓存初始化期间被调用，`dispose()` 在缓存销毁时被调用**。

```java
/**
* 扩展 JCache CacheLoader，增加了「除 key 之外还带一个 argument」的 load 方法
* @author Greg Luck
*/
public interface CacheLoader extends net.sf.jsr107cache.CacheLoader {
  /** 同时使用 key 与 argument 加载。
   *  注意：当 argument 为 null 时，JCache 会转而调用 load(key)，而不是本方法。 */
  Object load(Object key, Object argument) throws CacheException;

  /** 同时使用 keys 与 argument 加载。
   *  注意：当 argument 为 null 时，JCache 会使用 loadAll(key) 方法。
   *  @return 以传入的 keys 集合为键的 Object map */
  Map loadAll(Collection keys, Object argument) throws CacheException;

  /** 获取该 CacheLoader 的名字 */
  String getName();

  /** 创建本扩展的副本。该方法只会在「缓存初始化之前」被 Ehcache 调用。
   *  实现若不支持 clone 应抛 CloneNotSupportedException，
   *  但那样它们就不能与 defaultCache 一起使用了。 */
  public CacheLoader clone(Ehcache cache) throws CloneNotSupportedException;

  /** 通知实现方自行初始化。
   *  该方法在 Cache 的 initialise 方法期间、状态已改为 alive 之后被调用。
   *  此方法中执行缓存操作是合法的。 */
  void init();

  /** 实现方可能在做各种特殊的事，需要在 dispose 时清理。
   *  该方法被调用时缓存操作是非法的 —— 缓存本身已部分销毁。 */
  void dispose() throws net.sf.ehcache.CacheException;

  /** @return 该扩展的状态 */
  public Status getStatus();
}
```

| 方法 | 要点 |
|---|---|
| `load(Object key, Object argument)` | **argument 为 null 时，JCache 会走 `load(key)` 而非本方法** |
| `loadAll(Collection keys, Object argument)` | **argument 为 null 时，JCache 会用 `loadAll(key)`**；返回以 keys 为键的 map |
| `getName()` | 返回该 loader 的名字 |
| `clone(Ehcache cache)` | **只在缓存初始化前被调用**；不支持要抛 `CloneNotSupportedException`，但**那样就不能与 `defaultCache` 一起用** |
| `init()` | **缓存已 alive 之后调用，此时缓存操作合法** |
| `dispose()` | **此时缓存操作非法（缓存已部分销毁）** |
| `getStatus()` | 返回扩展状态（`Status`） |

> [!warning] 与 `CacheWriter` 的一致性
> `CacheLoader` 与第 8 章 `CacheWriter` 在 `clone` / `init` / `dispose` 三方法上的**语义与措辞完全一致**（clone 只初始化前调用、init 里操作合法、dispose 里操作非法）。可合并记忆。

> [!info] 类加载
> **实现必须放在 Ehcache 可访问的 classpath 中**。这些类如何被加载的细节见第 16 章「Class Loading」（p101）。

#### 9.4 Programmatic Configuration（p71）

`Cache` 上的下列方法支持**运行时的查询、注册与注销** loader：

```java
/**
* 向缓存注册一个 CacheLoader。之后它会与缓存生命周期绑定。
* 若该 CacheLoader 尚未初始化，则初始化它。
*/
public void registerCacheLoader(CacheLoader cacheLoader) {
  registeredCacheLoaders.add(cacheLoader);
}

/** 注销一个 CacheLoader。之后它会与缓存生命周期解绑。 */
public void unregisterCacheLoader(CacheLoader cacheLoader) {
  registeredCacheLoaders.remove(cacheLoader);
}

/** @return 已注册的 cache loaders，返回的是「活列表（live list）」 */
public List<CacheLoader> getRegisteredCacheLoaders() {
  return registeredCacheLoaders;
}
```

| 方法 | 说明 |
|---|---|
| `registerCacheLoader(CacheLoader)` | 注册；**与缓存生命周期绑定**；**若未初始化则自动初始化** |
| `unregisterCacheLoader(CacheLoader)` | 注销；**与缓存生命周期解绑** |
| `getRegisteredCacheLoaders()` | **返回「活列表（live list）」** —— 即**直接返回内部集合，对它做增删会直接影响缓存的注册状态** |

> [!warning] 易错点：live list
> 原文用词是 **"the cache loaders as a live list"**。`getRegisteredCacheLoaders()` **返回的不是副本**，而是内部 `registeredCacheLoaders` 本身。虽然提供了 `register/unregister` 方法，**但直接改这个 list 也会生效**——这在并发下不安全，务必用 API 而非直接改集合。

---

### 10 Cache Manager Event Listeners（p73）

> [!tip] 本章定位
> 三节、两页半，但**死锁警告密度全篇最高**。`CacheManagerEventListener` 只有 2 个回调（加缓存 / 删缓存），两个回调**都在 CacheManager 的同步方法里被调用**。

#### 10.1 About CacheManager Event Listeners（p74）

- CacheManager 事件监听器**允许实现者注册回调方法**，这些方法**在 CacheManager 事件发生时被执行**。
- CacheManager 监听器实现 **`CacheManagerEventListener`** 接口。

**事件只有两种**：

| 事件 | 说明 |
|---|---|
| **Adding a Cache** | 添加一个缓存 |
| **Removing a Cache** | 移除一个缓存 |

> [!warning] 核心警告（本章反复出现三次）
> **对这些方法的回调是同步的、且未加同步保护（synchronous and unsynchronized）**。
> **实现者有责任根据其监听器所做的事，安全地处理潜在的性能与线程安全问题。**

#### 10.2 Configuring a Cache Manager Event Listener（p74）

**数量限制**：**每个 CacheManager 实例只能指定一个 `CacheManagerEventListenerFactory`，因此也只能有一个 `CacheManagerEventListener`**。

```xml
<cacheManagerEventListenerFactory class="" properties=""/>
```

- 该条目指定一个 **`CacheManagerEventListenerFactory`**，用于创建一个 **`CacheManagerEventListener`**，**当缓存被加入或从 CacheManager 移除时**收到通知。

| 属性 | 说明 |
|---|---|
| **`class`** | **工厂类的全限定名** |
| **`properties`** | **逗号分隔的属性**，**其含义只对工厂本身有意义** |

> [!note] 默认值
> **回调是同步且未同步化的**；**若没有指定 `class`，或者根本没有 `cacheManagerEventListenerFactory` 元素，就不会创建任何监听器**。**没有默认值（There is no default）**。

#### 10.3 Implementing a CacheManager Event Listener Factory and CacheManager Event Listener（p74）

##### CacheManagerEventListenerFactory（p74-p75）

`CacheManagerEventListenerFactory` 是**用于创建 `CacheManager` 监听器的抽象工厂**。实现者应提供**自己的具体工厂继承这个抽象工厂**，然后**在 `ehcache.xml` 里配置**。

```java
/**
* 用于创建 CacheManagerEventListener 的抽象工厂。
* 实现者应提供自己的具体工厂继承本工厂，然后即可在 ehcache.xml 中配置。
*
* @param properties 实现相关的属性。
*        这些属性在 ehcache.xml 中以逗号分隔的名值对配置。
*        Properties 可能为 null。
* @return 一个构造好的 CacheManagerEventListener
*/
public abstract class CacheManagerEventListenerFactory {
  public abstract CacheManagerEventListener
         createCacheManagerEventListener(Properties properties);
}
```

> [!note] 注意
> `properties` **可能为 null**（原文明确 `Properties may be null`），实现里要做空值处理。

##### CacheManagerEventListener 接口（p75-p76）

```java
/**
* 允许实现者注册回调方法，这些方法将在 CacheManager 事件发生时执行。
* 事件包括：
*   adding a Cache（添加缓存）
*   removing a Cache（移除缓存）
*
* 对这些方法的回调是同步的、且未同步化的。实现者有责任根据其监听器
* 所做的事，安全地处理潜在的性能与线程安全问题。
*/
public interface CacheManagerEventListener {

  /** 在一个缓存被添加并激活之后立即调用。
   *
   * 注意：CacheManager 是从一个 synchronized 方法里调用本方法的。
   *      任何「从本方法去调用 CacheManager 上的 synchronized 方法」的尝试都会导致死锁。
   *
   * 注意：激活还会引发一次 CacheEventListener 的状态变更通知：
   *      net.sf.ehcache.Status#STATUS_UNINITIALISED -> STATUS_ALIVE。
   *      处理该通知时要小心，因为：
   *      - 该缓存此时还不能从 CacheManager 访问到。
   *      - 引发该通知的 addCaches 方法是在 CacheManager 上同步的。
   *        尝试调用 CacheManager#getCache(String) 会导致死锁。
   *
   * 调用方方法会阻塞，直到本方法返回。
   */
  void notifyCacheAdded(String cacheName);

  /** 在一个缓存被 dispose 并移除之后立即调用。调用方方法会阻塞直到本方法返回。
   *
   * 注意：CacheManager 是从一个 synchronized 方法里调用本方法的。
   *      任何「从本方法去调用 CacheManager 上的 synchronized 方法」的尝试都会导致死锁。
   *
   * 注意：一个 CacheEventListener 的 status changed 也会被触发。
   *      从那个通知里尝试访问 CacheManager 同样会导致死锁。
   */
  void notifyCacheRemoved(String cacheName);
}
```

| 回调 | 触发时机 | 参数 |
|---|---|---|
| **`notifyCacheAdded(String cacheName)`** | **缓存被添加并激活之后立即** | 缓存名 |
| **`notifyCacheRemoved(String cacheName)`** | **缓存被 dispose 并移除之后立即** | 缓存名 |

> [!warning] 死锁三连（本章最硬的考点）
> 1. **两个回调都是 CacheManager 从 `synchronized` 方法里调用的** → **在回调里调 CacheManager 的任何 `synchronized` 方法会死锁**；
> 2. **`notifyCacheAdded` 期间，缓存还不能从 CacheManager 访问到**；且**引发该通知的 `addCaches` 方法是在 CacheManager 上同步的** → **在回调里调 `CacheManager#getCache(String)` 会死锁**；
> 3. **`notifyCacheRemoved` 期间同样会触发 `CacheEventListener` 的 status changed 通知** → **从那个通知里访问 CacheManager 也会死锁**。
>
> 另：**两个回调都是「调用方方法会阻塞直到本方法返回」**（The calling method will block until this method returns）→ **回调里做慢操作会拖慢 CacheManager 本身**。

> [!info] 连带知识点
> `notifyCacheAdded` 还会引发 **`CacheEventListener` 的状态变更通知**：`STATUS_UNINITIALISED` → **`STATUS_ALIVE`**（见第 11 章）。

> [!warning] 原文拼写瑕疵（如实标注）
> Javadoc 原文中有一处拼写错误：**"the addCaches methods whih cause this notification"**（`whih` 应为 `which`）。本文在引用时按原文保留，不影响语义。

##### 类加载（p76）

**实现必须放在 Ehcache 可访问的 classpath 中**。

> [!note] 核心考点
> **Ehcache 使用 `Thread.currentThread().getContextClassLoader()` 返回的 `ClassLoader` 来加载类。**
> 这一条与第 16 章（Class Loading，p101）直接呼应——插件类的加载**依赖线程上下文类加载器**，在 Web 容器/OSGi 等复杂类加载环境里要特别注意。

---

### 11 Cache Event Listeners（p77）

> [!tip] 本章定位
> **CacheEventListener** 是 Ehcache **最常用的扩展点**。本章四节 = **有哪些事件 → 怎么配（含 `listenFor` 作用域）→ 接口全貌（含驱逐/批量删除/死锁警告）→ 怎么编程式注册**。
> 与第 10 章的区别：**第 10 章是 CacheManager 级（加/删缓存），本章是 Cache 级（元素 put/update/remove/expire/evict）**。

#### 11.1 About Cache Event Listeners（p78）

- 缓存监听器**允许实现者注册回调方法**，这些方法**在缓存事件发生时被执行**。缓存监听器实现 **`CacheEventListener`** 接口。

**四类事件**：

| 事件 | 原文定义 |
|---|---|
| **An Element has been put** | 一个元素被 put |
| **An Element has been updated** | 一个元素被更新。**Updated 的含义是：缓存中已存在与被 put 的元素「同 key」的元素** |
| **An Element has been removed** | 一个元素被移除 |
| **An Element expires** | 一个元素过期，**原因可能是达到了 `timeToLive` 或 `timeToIdle`** |

> [!warning] 同步性警告（与第 10 章一致）
> 原文 Note：**对这些方法的回调是同步的、且未同步化的**。实现者**有责任**根据其监听器所做的事，**安全地处理潜在的性能与线程安全问题**。

**两条重要保证 / 例外**：

| 要点 | 说明 |
|---|---|
| **顺序保证** | **监听器被保证按事件发生的顺序收到通知**（`Listeners are guaranteed to be notified of events in the order in which they occurred`） |
| **静默操作** | **使用 `putQuiet()` 和 `removeQuiet()` 方法，可以在不通知监听器的情况下 put 或 remove 元素** |

> [!note] `putQuiet` / `removeQuiet` 的典型用途
> 在监听器内部做「修正性写入」时避免递归通知；或做缓存复制/同步时避免回环。结合上面「回调是同步的」这一点：**监听器里若再触发一次普通 `put`，会同步再进一次监听器**。

#### 11.2 Configuring a Cache Event Listener（p78）

- **缓存事件监听器是按缓存配置的**；**每个缓存可以有多个监听器**。
- 每个监听器通过添加一个 **`cacheEventListenerFactory`** 元素来配置：

```xml
<cache ...>
  <cacheEventListenerFactory class="" properties="" listenFor=""/>
  ...
</cache>
```

**`CacheEventListenerFactory` 的属性**：

| 属性 | 说明 |
|---|---|
| **`class`** | **工厂类的全限定名** |
| **`properties`** | **可选的、逗号分隔的属性**，其含义只对工厂有意义 |
| **`listenFor`** | **描述在集群环境（clustered environment）中将投递哪些事件**，**默认为 `"all"`** |

**`listenFor` 的三个取值**：

| 取值 | 含义 |
|---|---|
| **`"all"`** | **默认值。投递所有本地和远程事件**（all local and remote events） |
| **`"local"`** | **只投递源自当前节点（current node）的事件** |
| **`"remote"`** | **只投递源自其他节点（other nodes）的事件** —— **仅 BigMemory Max 可用**（for BigMemory Max only） |

> [!warning] 易错点
> `listenFor="remote"` **不是开源版能用的**（仅限 BigMemory Max）。在开源 Ehcache 集群里配这个值拿不到事件。
> 另外：**`"all"` = local + remote**，与第 8 章 `notifyListenersOnException` 的复制语义配合使用时要小心事件风暴。

> [!note] 与第 10 章对比
> | 维度 | CacheManagerEventListener | CacheEventListener |
> |---|---|---|
> | 配置粒度 | **每个 CacheManager 一个** | **每个缓存可配多个** |
> | 事件 | 加/删缓存（2 种） | put / update / remove / expire / evict / removeAll（6 种） |
> | 作用域属性 | 无 | **有 `listenFor`（all/local/remote）** |

#### 11.3 Implementing a Cache Event Listener Factory and Cache Event Listener（p79）

##### CacheEventListenerFactory（p79）

`CacheEventListenerFactory` 是**用于创建缓存事件监听器的抽象工厂**。实现者应提供**自己的具体工厂继承此抽象工厂**，然后**在 `ehcache.xml` 中配置**。

```java
/**
* 用于创建监听器的抽象工厂。实现者应提供自己的具体工厂继承本工厂，
* 然后即可在 ehcache.xml 中配置。
*/
public abstract class CacheEventListenerFactory {
  /** 创建一个 CacheEventListener
   *  @param properties 实现相关的属性，在 ehcache.xml 中以逗号分隔的名值对配置
   *  @return 一个构造好的 CacheEventListener */
  public abstract CacheEventListener createCacheEventListener(Properties properties);
}
```

##### CacheEventListener 接口（p79-p81）

```java
/**
* 允许实现者注册回调方法，这些方法将在缓存事件发生时执行。
* 事件包括：
*   1. put Element
*   2. update Element
*   3. remove Element
*   4. 一个 Element 过期（因为达到了 timeToLive 或 timeToIdle）
*
* 对这些方法的回调是同步的、且未同步化的。实现者有责任根据其监听器
* 所做的事，安全地处理潜在的性能与线程安全问题。
*
* 事件被保证按其发生的顺序被通知。
*
* Cache 还有 putQuiet 与 removeQuiet 方法，它们不通知监听器。
*/
public interface CacheEventListener extends Cloneable {

  /** 在一个元素被移除之后立即调用。remove 方法会阻塞直到本方法返回。
   *
   * Ehcache does not check for        ← 原文句子在此处截断，语义缺失
   *
   * 由于 Element 已被移除，只有「该元素的 key」是已知的。 */
  void notifyElementRemoved(final Ehcache cache, final Element element) throws CacheException;

  /** 在一个元素被放入缓存之后立即调用。Cache#put(Element) 会阻塞直到本方法返回。
   *  实现者可能想访问 Element 的字段（包括 value），所以 element 被提供了。
   *  实现者应小心不要修改该 element —— 任何修改的效果是未定义的（undefined）。 */
  void notifyElementPut(final Ehcache cache, final Element element) throws CacheException;

  /** 在一个元素被放入缓存、且该元素此前已存在于缓存中之后立即调用。
   *  因此这是一次 update。Cache#put(Element) 会阻塞直到本方法返回。
   *  同样：不要修改 element，修改的效果未定义。 */
  void notifyElementUpdated(final Ehcache cache, final Element element) throws CacheException;

  /** 在一个元素被发现过期之后立即调用。Cache#remove(Object) 会阻塞直到本方法返回。
   *  由于 Element 已过期，只有「该元素的 key」是已知的。
   *
   *  Ehcache 在以下时机检查元素是否过期：
   *   - 发起 get 请求时
   *   - 元素按 MemoryStore 驱逐策略被 spool 到 DiskStore 时
   *   - DiskStore 中过期线程运行时，默认为
   *     Cache#DEFAULT_EXPIRY_THREAD_INTERVAL_SECONDS
   *  若发现某元素过期，它被删除并通知本方法。
   *
   *  Deadlock Warning: 过期通常来自 DiskStore 的过期线程。
   *  它在发送通知时正持有 DiskStore 的锁。
   *  如果本方法的实现调用了某个 synchronized 的 Cache 方法，
   *  而后者又进而调用 DiskStore，就会产生死锁。
   *  因此，本方法的实现者不应回调（call back into）Cache。 */
  void notifyElementExpired(final Ehcache cache, final Element element);

  /** 给 replicator 一个机会，在不再需要时清理并释放资源 */
  void dispose();

  /** 创建本监听器的副本。该方法只会在「缓存初始化之前」被 Ehcache 调用。
   *  在监听器被初始化之后，clone 可能就不可能了。
   *  实现若不支持 clone，应抛 CloneNotSupportedException。 */
  public Object clone() throws CloneNotSupportedException;
}
```

**六个方法逐一解析**：

| 方法 | 触发时机 | 阻塞的方法 | 关键约束 |
|---|---|---|---|
| `notifyElementRemoved(cache, element)` | 元素被移除后立即 | **`remove` 方法会阻塞到本方法返回** | **元素已被移除，只知道 key** |
| `notifyElementPut(cache, element)` | 元素被 put 后立即 | **`Cache#put(Element)` 会阻塞** | **提供 element 是为了让你访问 value；但不要修改它，修改效果未定义** |
| `notifyElementUpdated(cache, element)` | put 且**该 key 已存在** → 即 update | **`Cache#put(Element)` 会阻塞** | 同上，不要修改 element |
| `notifyElementExpired(cache, element)` | 发现元素过期后立即 | **`Cache#remove(Object)` 会阻塞** | **只知 key**；**有死锁警告，不应回调 Cache** |
| `dispose()` | 不再需要时 | — | 给 replicator 清理/释放资源的机会 |
| `clone()` | **只在缓存初始化之前**由 Ehcache 调用 | — | 不支持就抛 `CloneNotSupportedException` |

> [!note] put vs update 的判定（与 2.4.3 呼应）
> `notifyElementUpdated` 的判定条件原文写得很清楚：**缓存中已存在「与被 put 元素同 key」的元素**。这就是 2.4.3 里「即使调用 put，Ehcache 也知道有已存在元素并当作 update 来通知监听器」的实现依据。

##### 过期检查的三个时机（p80-p81）

| # | 时机 |
|---|---|
| 1 | **发起 get 请求时**（When a get request is made） |
| 2 | **元素按 MemoryStore 驱逐策略被 spool 到 DiskStore 时** |
| 3 | **DiskStore 中过期线程运行时**，默认间隔为 **`Cache#DEFAULT_EXPIRY_THREAD_INTERVAL_SECONDS`** |

> [!warning] 死锁警告（本章最严重的一条，原文用 Deadlock Warning 显式标出）
> **过期通常来自 DiskStore 的过期线程。该线程在发送通知时正持有 DiskStore 的锁。**
> **如果 `notifyElementExpired` 的实现调用了某个 synchronized 的 Cache 方法，而该方法又进而调用 DiskStore，就会产生死锁。**
> **因此本方法的实现者不应回调 Cache。**
>
> 实践建议：`notifyElementExpired` 里**只做轻量、无缓存访问的事**（记日志、发 MQ、累加计数器），**绝不要在里面 `cache.get/put/remove`**。

> [!warning] 原文缺失（如实标注）
> `notifyElementRemoved` 的 Javadoc 中有一句 **"Ehcache does not check for"** —— **该句在原文中被截断，后面内容缺失**，语义无法还原。本文原样保留该残句，不做推测补全。

##### 另外两个可用方法（p81）

原文在此之外单独列出两个方法：

**① `void notifyElementEvicted(Ehcache cache, Element element)`**

- **在一个元素被从缓存驱逐（evicted）之后立即调用**。
- **概念区分（高频考点）**：
  - **Eviction（驱逐）**：**当一个缓存条目从某个 store 中被删除时**发生；
  - **Removal（移除）**：**调用 `Cache.removeElement(Element)` 的结果**。
  - 原文：**不要把二者混淆**（should not be confused with）。

**② `void notifyRemoveAll(Ehcache cache)`**

- **在 `Ehcache.removeAll()` 期间被调用**，表示**所有元素在一次批量操作中被从缓存移除**。
- **通常的 `notifyElementRemoved(Ehcache, Element)` 不会被调用**。
- **只发出一个通知** —— 原因：**性能考虑不允许在「可能有数百万元素被批量删除」时串行处理通知**（performance considerations do not allow for serially processing notifications where potentially millions of elements have been bulk deleted）。

| 方法 | 触发 | 是否逐个通知 |
|---|---|---|
| `notifyElementEvicted` | 元素被**驱逐** | 逐个 |
| `notifyRemoveAll` | `removeAll()` 批量清空 | **只发一个，不逐个发 `notifyElementRemoved`** |

> [!question] 自测
> 追查「元素没了」有三条路径：`notifyElementRemoved`（主动删）、`notifyElementExpired`（过期）、`notifyElementEvicted`（被驱逐）。**三者语义完全不同**，排查时先看收到的是哪一个：
> - `remove()` → Removed；
> - TTL/TTI 到了 → Expired；
> - 容量满了被挤出 → Evicted；
> - `removeAll()` → **只有 RemoveAll**。

> [!info] 补充（非本文档内容，谨标注）
> 本指南（Ehcache Developer Guide 2.10.4）**未出现 `CacheEventListenerAdapter`**。在实际的 Ehcache 2.x API 中，`net.sf.ehcache.event.CacheEventListenerAdapter` 提供**所有回调方法的空实现**，便于只覆写关心的那一两个方法（避免为 6 个方法都写空实现）。**此项为本文补充，原文未提及**，使用时请以对应版本 Javadoc 为准。

##### 类加载（p81）

**实现必须放在 Ehcache 可访问的 classpath 中**。类加载方式详见第 16 章「Class Loading」（p101）。

#### 11.4 Adding a Listener Programmatically（p81）

```java
// 编程式注册监听器（无需 ehcache.xml 里的 cacheEventListenerFactory）
cache.getCacheEventNotificationService().registerListener(myListener);
```

> [!note] 入口
> 编程式注册的入口是 **`cache.getCacheEventNotificationService()`**，它返回一个通知服务对象，再调 **`registerListener(...)`**。
> 与之对称的 XML 方式就是 11.2 的 `<cacheEventListenerFactory>` —— **两条路最终都注册到同一个 `CacheEventNotificationService`**。

---

### 12 Cache Exception Handlers（p83）

> [!tip] 本章定位
> 把「缓存操作抛异常」变成「可拦截、可兜底」。实现机制是**动态代理（dynamic proxy）**，因此**必须用 `getEhcache()` 取缓存**才能拿到被代理的对象——这是本章最容易踩的坑。

#### 12.1 About Exception Handlers（p84）

| 要点 | 说明 |
|---|---|
| **默认行为** | **大多数缓存操作在失败时会传播一个 runtime `CacheException`** |
| **拦截机制** | 可以配置一个 **interceptor（拦截器），使用动态代理（dynamic proxy）**，使得 **`CacheExceptionHandler` 能被配置来拦截 Exceptions** |
| **不拦截什么** | **`Errors` 不被拦截**（`Errors are not intercepted`） |

> [!warning] 核心考点：`getEhcache()` vs `getCache()`
> **配置了 ExceptionHandling 的缓存是 `Ehcache` 类型**。
> **要获得异常处理行为，必须用 `CacheManager.getEhcache()` 来引用它们，而不是 `CacheManager.getCache()`** —— **后者返回的是底层的、未经装饰的缓存（the underlying undecorated cache）**。
> 即：**用 `getCache()` 拿到的缓存，异常处理器完全不生效**。

| 其余约束 | 说明 |
|---|---|
| 配置粒度 | **按缓存配置** |
| 数量 | **每个缓存最多只能有一个 exception handler** |
| 配置方式 | **声明式（`ehcache.xml`）或编程式** |

#### 12.2 Declarative Configuration（p84）

```xml
<cache ...>
 <cacheExceptionHandlerFactory
   class="net.sf.ehcache.exceptionhandler.CountingExceptionHandlerFactory"
   properties="logLevel=FINE"/>
</cache>
```

> [!note] 内置示例
> 原文使用的示例工厂是 **`net.sf.ehcache.exceptionhandler.CountingExceptionHandlerFactory`**，属性 **`logLevel=FINE`**。从名字可判断它的行为是**计数 + 按级别记日志**，是「先记下来、不打断业务」的典型兜底实现。

#### 12.3 Implementing a Cache Exception Handler Factory and Cache Exception Handler（p84）

##### CacheExceptionHandlerFactory（p84-p85）

`CacheExceptionHandlerFactory` 是**用于创建缓存异常处理器的抽象工厂**。实现者应提供**自己的具体工厂继承此抽象工厂**，然后**在 `ehcache.xml` 中配置**。

> [!note] 类加载
> 原文 Note：**你的实现必须放在 Ehcache 可访问的 classpath 中**。类加载方式见第 16 章「Class Loading」（p101）。

```java
/**
* 用于在配置期（ehcache.xml 中）创建 CacheExceptionHandler 的抽象工厂。
* 继承它以创建具体工厂。
*/
public abstract class CacheExceptionHandlerFactory {
  /** 创建一个 CacheExceptionHandler
   *  @param properties 实现相关的属性，在 ehcache.xml 中以逗号分隔的名值对配置
   *  @return 一个构造好的 CacheExceptionHandler */
  public abstract CacheExceptionHandler createExceptionHandler(Properties properties);
}
```

##### CacheExceptionHandler 接口（p85）

```java
/**
* 一个可以注册到 Ehcache 上的处理器，用于处理 Cache 操作上的异常。
*
* Handler 可以在配置期用 CacheExceptionHandlerFactory 在 ehcache.xml 中注册，
* 也可以在运行时设置（一种 strategy）。
*
* 若注册了 exception handler，则「抛出异常」的默认行为不会发生，
* 而是会调用 handler 的 onException 方法。
* 当然，如果 handler 决定抛出该异常，它会沿调用栈向上传播；
* 如果 handler 不抛，它就不会传播。
*
* 下面是一些常见的被抛出的异常，实现本类时应予以考虑：
*  - IllegalStateException                   —— 缓存不是 net.sf.ehcache.Status#STATUS_ALIVE
*  - IllegalArgumentException                —— 试图把一个 null element 放进缓存
*  - net.sf.ehcache.distribution.RemoteCacheException —— 远程同步复制出现问题
*  - （原文此处两个 <li> 为空，内容缺失）
*/
public interface CacheExceptionHandler {
  /** 当某个 Cache 方法中发生 Exception 时被调用。
   *  若发生的是 Error，则本方法不会被调用。
   *
   *  @param Ehcache   发生该 Exception 的缓存
   *  @param key       操作中使用的 key；若该操作不使用 key、或 key 为 null，则为 null
   *  @param exception 被捕获的异常 */
  void onException(Ehcache ehcache, Object key, Exception exception);
}
```

> [!note] 核心考点：handler 决定异常是否继续上抛
> | handler 行为 | 结果 |
> |---|---|
> | **注册了 handler** | **默认的「抛异常」行为不再发生**，改为调用 `onException` |
> | **handler 里再抛出该异常** | 异常**继续沿调用栈向上传播** |
> | **handler 不抛** | 异常**不会传播**（被"吞掉"，通常转为记日志/计数） |
>
> 这就是「缓存异常兜底」的本质：**把 fail-fast 改成 fail-silent（或 fail-logged）**。

**原文列出的常见异常（实现时需要考虑）**：

| 异常 | 触发场景 |
|---|---|
| **`IllegalStateException`** | 缓存**不是 `STATUS_ALIVE`** |
| **`IllegalArgumentException`** | **试图把一个 null element 放进缓存** |
| **`RemoteCacheException`**（`net.sf.ehcache.distribution.RemoteCacheException`） | **远程同步复制（remote synchronous replication）中出现问题** |

> [!warning] 原文缺失（如实标注）
> 该 Javadoc 的异常列表里**有两个空的 `<li>` 项**，原文内容缺失（可能是排版时被吞掉的异常条目）。本文原样标注，不代为补全。

> [!note] `onException` 的 key 参数语义
> **key 是「操作中使用的 key」；若该操作不使用 key、或 key 本身就是 null，则传入 null**。因此 handler 里**必须对 key 做 null 判断**。

#### 12.4 Programmatic Configuration（p85-p86）

原文示例展示了**如何给缓存加异常处理，然后把缓存放回 cache manager，使所有客户端都拿到带异常处理的装饰**：

```java
CacheManager cacheManager = ...
Ehcache cache = cacheManger.getCache("exampleCache");              // 原文：cacheManger 拼写错误
ExceptionHandler handler = new ExampleExceptionHandler(...);
cache.setCacheLoader(handler);                                      // 原文：方法名与 handler 类型不匹配
Ehcache proxiedCache = ExceptionHandlingDynamicCacheProxy.createProxy(cache);
cacheManager.replaceCacheWithDecoratedCache(cache, proxiedCache);
```

> [!warning] 原文代码有 3 处明显错误（如实标注，不可直接抄用）
> | 行 | 问题 |
> |---|---|
> | `Ehcache cache = cacheManger.getCache("exampleCache");` | **变量名拼写错误**：`cacheManger` 应为 `cacheManager` |
> | `cache.setCacheLoader(handler);` | **方法名与语义不符**：本章讲的是**异常处理器**，`handler` 是 `ExceptionHandler` 却调用了 **`setCacheLoader`**。按语义应为设置 exception handler 的方法（第 9 章 `CacheLoader` 用的是 `registerCacheLoader`），此处原文笔误 |
> | 取缓存用了 `getCache()` | 与 12.1 的警告**自相矛盾** —— 12.1 明确要求用 `getEhcache()` 才能拿到装饰后的缓存 |
>
> **真正的关键两行**（这两行是本章的精髓，可放心使用）：
> ```java
> Ehcache proxiedCache = ExceptionHandlingDynamicCacheProxy.createProxy(cache);  // 1. 用动态代理包一层
> cacheManager.replaceCacheWithDecoratedCache(cache, proxiedCache);              // 2. 用代理替换原缓存
> ```

> [!note] 正确的三步法（按本章语义整理）
> 1. 用 **`ExceptionHandlingDynamicCacheProxy.createProxy(cache)`** 创建代理缓存；
> 2. 用 **`cacheManager.replaceCacheWithDecoratedCache(cache, proxiedCache)`** 把 CacheManager 里的原缓存替换掉；
> 3. 之后**所有客户端**从 CacheManager 取到的就是**带异常处理装饰的缓存**。

---

### 13 Cache Decorators（p87）

> [!tip] 本章定位
> Ehcache 扩展性的**总纲章节**。理解了装饰器，第 6 章（BlockingCache / SelfPopulatingCache）和第 12 章（异常处理装饰）就都串起来了。
> 一句话：**Ehcache 面向的是 `Ehcache` 接口，`Cache` 只是它的一个实现 → 所以可以随意"套娃"**。

#### 13.1 About Cache Decorators（p88）

- **Ehcache 使用的是 `Ehcache` 接口，`Cache` 是该接口的一个实现**。
- **可以（并且被鼓励）创建「由一个 `Cache` 实例支撑（backed by）」的 `Ehcache` 装饰器**：**实现 `Ehcache` 接口**并**提供额外功能**。
- **Decorator（装饰器）模式**是著名的 **Gang of Four（GoF，四人组）模式之一**。

> [!warning] 核心考点：`getEhcache()` 才能拿到装饰后的缓存
> **装饰过的缓存通过 `CacheManager.getEhcache(String name)` 访问**。
> 注意：**为向后兼容保留了 `CacheManager.getCache(String name)`**，但**只有 `CacheManager.getEhcache(String name)` 返回装饰后的缓存**。
>
> 这是本篇**第二次**出现这条规则（第一次在第 12 章异常处理）——记忆口诀：**只要用了装饰器/代理，取缓存一律用 `getEhcache()`**。

#### 13.2 Built-in Decorators（p88）

| 内置装饰器 | 说明 |
|---|---|
| **`BlockingCache`** | 见下 |
| **`SelfPopulatingCache`** | 见下 |
| **Caches with Exception Handling** | **带异常处理器的缓存是被装饰的**。如何给缓存加异常处理器见第 12 章（p83） |

##### BlockingCache（p88）

- 这是一个**用于 Ehcache 的 Blocking 装饰器**，**允许对「已在缓存中的元素」进行并发读访问**。
- **若元素为 null，其他读会阻塞，直到一个具有相同 key 的元素被放进缓存**。
- **该装饰器用于构造 read-through 或 self-populating 缓存**。
- **`BlockingCache` 被 `CachingFilter` 使用**。

##### SelfPopulatingCache（p88）

| 要点 | 说明 |
|---|---|
| 类型 | **一个自填充（self-populating）装饰器，按需创建条目** |
| 客户端视角 | **客户端直接调用它，无需知道该条目是否已存在于缓存中** |
| 行为 | **若为 null，则创建该条目** |
| **刷新设计** | **该缓存被设计为可刷新（refreshed）**；**刷新操作作用于支撑缓存（backing cache），且不会降低 get 调用的性能** |
| **继承关系** | **`SelfPopulatingCache extends BlockingCache`** |
| **并发行为** | **多个线程访问一个 null 元素时会阻塞，直到第一个线程完成** |
| **刷新时的并发行为** | **若正在调用 refresh，线程不会阻塞 —— 它们返回陈旧数据（stale data）** |
| 价值 | **这对构建高可扩展系统非常有用**（very useful for engineering highly scalable systems） |

> [!note] 关键细节：refresh 不阻塞
> 普通 miss：**阻塞**（等第一个线程加载完）。
> 正在 refresh：**不阻塞，直接返回旧值**。
> 这是「高可扩展」的关键——**刷新期间不产生请求堆积**。结合 8.2 的 write-behind 一致性讨论，「返回 stale data」正是 cache-as-sor 能容忍的那一类取舍。

#### 13.3 Creating a Decorator（p88）

**可以声明式地在 `ehcache.xml` 里添加装饰器，也可以编程式添加**。

##### 13.3.1 Declarative Creation（p89）

- **可以直接在 `ehcache.xml` 里配置装饰器**，**装饰器会被创建并添加到 CacheManager**。
- 它接受**一个具体类的名字**，该类**继承 `net.sf.ehcache.constructs.CacheDecoratorFactory`**。
- **properties 会按分隔符解析（默认是逗号 `","`），并连同「所属缓存的引用」一起，传给具体工厂的 `createDecoratedEhcache(Ehcache cache, Properties properties)` 方法**。

```xml
   <cacheDecoratorFactory
        class="com.company.SomethingCacheDecoratorFactory"
        properties="property1=36 ..." />
```

| 要素 | 说明 |
|---|---|
| 工厂基类 | **`net.sf.ehcache.constructs.CacheDecoratorFactory`** |
| 工厂方法 | **`createDecoratedEhcache(Ehcache cache, Properties properties)`** |
| properties 分隔符 | **默认逗号 `","`** |
| 额外入参 | **所属缓存（owning cache）的引用** |

> [!note] 重要提示（p89）
> **装饰器可以针对 `defaultCache` 配置**。
> **这对像 Hibernate 这样「基于 `defaultCache` 的配置来添加缓存」的框架非常有用** —— 因为 Hibernate 添加的缓存名是运行时才知道的，只能靠 `defaultCache` 统一装饰。

##### 13.3.2 Programmatic Creation（p89）

```java
// 把一个已有 cache 用 BlockingCache 包一层
BlockingCache newBlockingCache = new BlockingCache(cache);
```

> [!warning] 硬约束
> **该类必须实现 `Ehcache`**（`The class must implement Ehcache`）。只有实现了 `Ehcache` 接口，才能被放进 CacheManager 并被 `getEhcache()` 返回。

#### 13.4 Adding Decorated Caches to a CacheManager（p89）

> [!note] 前提
> **编程式创建装饰器之后，通常需要把它放到一个「多线程都能访问到」的地方**。
> 而**通过 `ehcache.xml` 配置创建的装饰器，已经被添加到 CacheManager 了**（无需这一步）。

##### 13.4.1 Using `CacheManager.replaceCacheWithDecoratedCache()`（p89）

**内置方式：用装饰后的缓存替换掉 CacheManager 里的原 Cache**。

```java
cacheManager.replaceCacheWithDecoratedCache(cache, newBlockingCache);
```

| 约束 / 行为 | 说明 |
|---|---|
| **前置条件** | **该方法要求「被装饰的缓存」是从「同名的底层缓存」构建的** |
| **覆写方法** | **任何被覆写的 `Ehcache` 方法都会「无需转型」即展现新行为**（按 Java 的常规规则） |
| **新增方法** | **只有「装饰器引入的新方法」才需要转型（casting）** |
| **后续取用** | **任何从 CacheManager 取该缓存的调用，现在都返回装饰后的那个** |

> [!warning] 并发安全警告（p90，原文 "A word of caution"）
> **该方法应在「多线程尝试使用它之前」，在一个 appropriately synchronized 的 init 风格方法里被调用**。
> **所有线程必须引用同一个装饰后的缓存**。
> 否则会出现「有的线程拿到装饰后的、有的线程拿到原始的」这种不一致。

**`CachingFilter` 中的示例 init 方法（可直接照抄的范式）**：

```java
/** 持有 web 页面的缓存。确保对给定 cache name，所有线程使用的都是同一个实例。 */
private BlockingCache blockingCache;

/**
 * 初始化要使用的 blockingCache
 * @throws CacheException 最常见的原因是：ehcache.xml 里没有为这个 filter 名字配置缓存
 */
public void doInit() throws CacheException {
  synchronized (this.getClass()) {                                    // 1. 类级别加锁
    if (blockingCache == null) {                                      // 2. 双重检查
      final String cacheName = getCacheName();
      Ehcache cache = getCacheManager().getEhcache(cacheName);        // 3. 用 getEhcache() 取
      if (!(cache instanceof BlockingCache)) {                        // 4. 还没装饰过才装饰
        //decorate and substitute
        BlockingCache newBlockingCache = new BlockingCache(cache);
        getCacheManager().replaceCacheWithDecoratedCache(cache, newBlockingCache);
      }
      blockingCache = (BlockingCache) getCacheManager().getEhcache(getCacheName());
    }
  }
}
```

```java
// 之后这样取，拿到的就是带装饰的缓存
Ehcache blockingCache = singletonManager.getEhcache("sampleCache1");
```

> [!note] 这段代码的四个可复用要点
> 1. **`synchronized (this.getClass())`** + **`null` 检查** → 保证只装饰一次；
> 2. 用 **`getEhcache()`** 而非 `getCache()`；
> 3. 用 **`instanceof` 判断**是否已装饰过（幂等）；
> 4. 装饰后再**重新从 CacheManager 取一次**，确保所有线程拿到同一实例。

##### 13.4.2 Using `CacheManager.addDecoratedCache()`（p90）

**适用场景**：**有时你想添加一个装饰缓存，但还想保留对底层缓存的访问**。

**做法**：创建一个装饰缓存 → 调用 **`cache.setName(new_name)`** → 用 **`CacheManager.addDecoratedCache()`** 加入。

**`addDecoratedCache` 的 Javadoc 要点**：

```java
/**
* 把一个装饰过的 Ehcache 添加到 CacheManager。
* 该方法既不创建 memory/disk store，也不初始化缓存。
* 它只是把缓存引用加到该 cacheManager 持有的缓存 map 里。
*
* 通常要求：装饰缓存一旦构造好，就应对其他执行线程可见。
* 最简单的做法有两种：
*   ① 用一个不同的名字把它加进 cacheManager；
*   ② 用装饰后的缓存替换原缓存。
*
* 本方法「假定该装饰缓存具有一个不同的名字」。
* 若已存在同名缓存（装饰过或没装饰过），会抛 ObjectExistsException。
* 要用「同名的装饰缓存」替换现有缓存，请使用
*   replaceCacheWithDecoratedCache(Ehcache, Ehcache)
*
* 注意：被装饰器覆写的 Ehcache 方法，无需转型即展现新行为；
*       只有装饰器引入的新方法才需要转型。
*       详见著名的 GoF Decorator 模式。
*
* @param decoratedCache
* @throws ObjectExistsException 若已存在同名缓存
*/
public void addDecoratedCache(Ehcache decoratedCache) throws ObjectExistsException;
```

| 维度 | `replaceCacheWithDecoratedCache` | `addDecoratedCache` |
|---|---|---|
| 名字 | **要求同名**（装饰缓存由同名底层缓存构建） | **假定不同的名字** |
| 结果 | **替换**原缓存，底层缓存不再单独可见 | **新增**一个条目，底层缓存仍可访问 |
| 重名冲突 | 不存在（就是替换） | **抛 `ObjectExistsException`** |
| 是否创建 store / 初始化 | 装饰已有缓存 | **既不创建 memory/disk store，也不初始化缓存**，只加引用 |

> [!warning] 易错点
> `addDecoratedCache()` **只把引用放进 CacheManager 的 map**，**不会创建存储、不会初始化缓存**。缓存本身必须是已经建好/初始化好的。

---

### 14 Cache Extensions（p93）

> [!tip] 本章定位
> 与第 13 章的**装饰器**并列，是 Ehcache 提供的**另一种**扩展方式。四节结构与第 9/12 章一致：**概念 → 声明式配置 → 实现工厂与接口 → 编程式配置**。
> 与装饰器的本质区别：**装饰器「改变调用方看到的缓存行为」；扩展「挂一个能回调缓存的生命周期组件」**。

#### 14.1 About Cache Extensions（p94）

| 要点 | 说明 |
|---|---|
| 定位 | **Cache extensions 是一个「通用目的机制（general-purpose mechanism）」，用于对缓存做通用扩展** |
| 生命周期 | **Cache extensions 被绑定到缓存生命周期（tied into the cache lifecycle）** —— 因此**该接口带有生命周期方法** |
| 创建方式 | 用 **`CacheExtensionFactory`** 创建，它有 **`createCacheCacheExtension()`** 方法（**原文方法名疑似多写了一个 Cache**），**参数是一个 Cache 和 properties** |
| **能力** | **因此它可以回调（call back into）Cache 上的任何 public 方法，当然也包括 load 方法** |
| **典型用途** | **Cache extensions 适合用于「定时服务（timing services）」** —— 即**你想创建一个 timer 来执行缓存操作** |
| 替代方案 | **另一种添加 Cache 行为的方式是「装饰一个缓存」**。例子见第 6 章 "Blocking and Self Populating Caches"（p41） |

> [!note] 关键结构点（原文强调）
> **因为一个 `CacheExtension` 持有对一个 `Cache` 的引用，所以 `CacheExtension` 可以做这些事：注册一个 `CacheEventListener`，甚至注册一个 `CacheManagerEventListener`** —— **全都可以在一个 `CacheExtension` 内部完成**，从而**创造出更多定制机会**。
> 这解释了为什么第 10、11 章的监听器可以由第 14 章的扩展来驱动：**扩展是"宿主"，监听器是"挂载物"**。

#### 14.2 Declarative Configuration（p94）

- **Cache extensions 按缓存配置**；**每个缓存可以有零个或多个（zero or more）**。

```xml
<cache ...>
    <cacheExtensionFactory
     class="com.example.FileWatchingCacheRefresherExtensionFactory"
    properties="refreshIntervalMillis=18000, loaderTimeout=3000,
     flushPeriod=whatever, someOtherProperty=someValue ..."/>
</cache>
```

| 属性 | 说明 |
|---|---|
| **`class`** | 具体 `CacheExtensionFactory` 全限定名（示例：`com.example.FileWatchingCacheRefresherExtensionFactory`） |
| **`properties`** | 传给工厂的属性串（示例：`refreshIntervalMillis=18000`、`loaderTimeout=3000`、`flushPeriod`、`someOtherProperty`） |

> [!warning] 原文措辞错误（如实标注）
> p94 正文写的是：*"You configure a cache extension by adding a **cacheExceptionHandlerFactory** element"* —— 这里**写成了第 12 章的 `cacheExceptionHandlerFactory`**，但**紧随其后的示例用的却是 `<cacheExtensionFactory>`**。
> 显然**正确元素名是 `<cacheExtensionFactory>`**（与元素名、与 14.3 的 `CacheExtensionFactory` 一致）。本文按示例为准，正文那句是原文笔误。

#### 14.3 Implementing a Cache Extension Factory and Cache Extension（p94）

##### CacheExtensionFactory（p94-p95）

`CacheExtensionFactory` 是**用于创建 cache extension 的抽象工厂**。实现者应提供**自己的具体工厂继承此抽象工厂**，然后**在 `ehcache.xml` 中配置**。

```java
/**
* 用于创建 CacheExtensions 的抽象工厂。实现者应提供自己的具体工厂继承本工厂。
* 然后即可在 ehcache.xml 中配置。
*/
public abstract class CacheExtensionFactory {
  /** @param cache      该扩展应持有的缓存引用，其生命周期应与之绑定
   *  @param properties 实现相关的属性，在 ehcache.xml 中以分隔符分隔的名值对配置 */
  public abstract CacheExtension createCacheExtension(Ehcache cache, Properties properties);
}
```

> [!note] 与 `CacheLoaderFactory` 对比
> `CacheExtensionFactory.createCacheExtension(Ehcache cache, Properties properties)` 与第 9 章 `CacheLoaderFactory.createCacheLoader(Ehcache cache, Properties properties)` **签名形态完全一致** —— 都是「**绑定生命周期的缓存引用 + 配置属性**」这两个入参。可合并记忆。

##### CacheExtension 接口（p95-p96）

```java
/**
* 这是一个通用目的机制，用于对 Cache 做通用扩展。
*
* CacheExtensions 被绑定到 Cache 生命周期。因此本接口带有生命周期方法。
*
* CacheExtensions 用 CacheExtensionFactory 创建，后者有一个
* createCacheCacheExtension() 方法，参数是 Cache 与 properties。
* 因此它可以回调 Cache 上的任何 public 方法，当然也包括 load 方法。
*
* CacheExtensions 适用于定时服务（timing services）——你想创建一个 timer
* 来执行缓存操作。另一种添加 Cache 行为的方式是装饰一个缓存。
* 参见 net.sf.ehcache.constructs.blocking.BlockingCache 的例子。
*
* 由于 CacheExtension 持有 Cache 的引用，它可以做诸如注册 CacheEventListener
* 甚至 CacheManagerEventListener 之类的事，全都在一个 CacheExtension 内部完成，
* 从而创造更多定制机会。
*/
public interface CacheExtension {
  /** 通知实现方自行初始化。
   *  该方法在 Cache 的 initialise 方法期间、状态已改为 alive 之后被调用。
   *  此方法中执行缓存操作是合法的。 */
  void init();

  /** 实现方可能在做各种特殊的事，需要在 dispose 时清理。
   *  该方法被调用时缓存操作是非法的 —— 缓存本身已部分销毁。 */
  void dispose() throws CacheException;

  /** 创建本扩展的副本。该方法只会在「缓存初始化之前」被 Ehcache 调用。
   *  实现若不支持 clone 应抛 CloneNotSupportedException，
   *  但那样它们就不能与 defaultCache 一起使用了。 */
  public CacheExtension clone(Ehcache cache) throws CloneNotSupportedException;

  /** @return 该扩展的状态 */
  public Status getStatus();
}
```

| 方法 | 语义 |
|---|---|
| `init()` | **缓存已 alive 之后调用；此方法中缓存操作合法** |
| `dispose() throws CacheException` | **此时缓存操作非法（缓存已部分销毁）** |
| `clone(Ehcache cache)` | **只在缓存初始化前调用**；不支持就抛 `CloneNotSupportedException`，**但那样就不能与 `defaultCache` 一起用** |
| `getStatus()` | 返回该扩展的 `Status` |

> [!note] 三个扩展点的生命周期方法完全一致
> `CacheWriter`（8.7）、`CacheLoader`（9.3）、`CacheExtension`（14.3）**三者的 `init()` / `dispose()` / `clone()` Javadoc 措辞几乎一字不差**：
> - `clone` → 只在初始化前调用、不 clone 就不能配合 `defaultCache`；
> - `init` → 已 alive，操作合法；
> - `dispose` → 已部分销毁，操作**非法**。
>
> `CacheEventListener`（11.3）也有同样的 `clone()` + `dispose()` 约定。**这一组是 Ehcache 所有 SPI 的统一契约**。

**类加载**：实现需放在 Ehcache 可访问的 classpath，细节见第 16 章「Class Loading」（p101）。

#### 14.4 Programmatic Configuration（p96）

```java
// 1. 构造扩展（传入 cache 引用）
TestCacheExtension testCacheExtension = new TestCacheExtension(cache, ...);
// 2. 手动调用 init()
testCacheExtension.init();
// 3. 注册到缓存
cache.registerCacheExtension(testCacheExtension);
```

> [!warning] 注意
> 编程式方式下，**`init()` 需要你自己显式调用**（声明式配置时由 Ehcache 在缓存初始化时调用）。这与第 9 章 `registerCacheLoader`「若未初始化则自动初始化」的行为**不同** —— `registerCacheExtension` 的 Javadoc 未承诺自动 init。

---

### 15 Cache Eviction Algorithms（p97）

> [!tip] 本章定位
> 全篇**理论性最强**的一章，也是面试高频。三个内置算法 + 一个可插拔 `Policy` 接口 + 一条「磁盘驱逐不可配」的硬规则。

#### 15.1 About Cache Eviction Algorithms（p98）

**定义**：缓存驱逐算法是一种**决定「当缓存满时驱逐哪个元素」的方式**。

| 要点 | 说明 |
|---|---|
| 哪些 store 会满 | **在 Ehcache 中，memory store 与 off-heap store 的大小可能是受限的**。当这些 store 变满时，**元素被驱逐** |
| 算法的作用 | **驱逐算法决定哪些元素被驱逐** |
| **默认算法** | **Least Recently Used（LRU）** |
| **驱逐后发生什么** | **取决于缓存配置**：**若配置了 disk store，被驱逐的元素被 flush 到磁盘；否则它被移除（removed）** |
| **磁盘 store 容量** | **磁盘 store 大小默认是无界的（unbounded）**；但可以设置最大值，见 Configuration Guide 的 "Sizing the Storage Tiers" |
| **磁盘满了之后** | **若 disk store 满了，那么添加一个元素会导致一个已有元素被驱逐** |

> [!note] 核心考点
> 原文 Note：**磁盘 store 的驱逐算法是不可配置的。它使用 LFU。**
> 即：**内存层可配（LRU/LFU/FIFO），磁盘层固定 LFU，且不可改**。这一条在 15.4 再次强调。

#### 15.2 Built-in Memory Store Eviction Algorithms（p98）

**问题本质**：**给定「可缓存条目数」的上限，如何选择要驱逐的那个，以得到最好的结果**。

##### 理论基础：Belady 算法（p98）

> [!note] 核心考点（1966 年的理论结果）
> **1966 年，Laszlo Belady 证明了：最高效的缓存算法是「总是丢弃那些在未来最长时间内不会被需要的信息」**（always discard the information that will not be needed for the longest time in the future）。
> **这是一个理论结果 —— 没有领域知识就无法实现**（unimplementable without domain knowledge）。
> **LRU 算法常被用作它的代理（proxy）**。
> **总体上 LRU 工作良好，原因是「引用局部性（locality of reference）」现象**，并且**它是大多数缓存的默认算法**。
> **Ehcache 的默认驱逐算法就是 LRU 的一个变体**。

**Ehcache 为 memory store 提供三种驱逐算法**：LRU、LFU、FIFO。

##### ① Least Recently Used（LRU）（p98）

| 要点 | 原文 |
|---|---|
| 地位 | **这是默认算法**，且**是 Least Frequently Used 算法的一个变体**（**原文如此，见下方警告**） |
| "最老"的定义 | **最老的元素就是「最近最少使用（Less Recently Used）」的元素** |
| 时间戳更新时机 | **last-used 时间戳在 ① 元素被 put 进缓存 时、或 ② 元素通过 get 调用被从缓存取出 时更新** |
| **采样驱逐机制** | **该算法对 Elements 取一个随机样本，并驱逐其中「最小的」那个** |
| **经验数据** | **使用样本大小 15 个元素时，经验测试表明：处于「使用量最低四分位（lowest quartile）」的元素，有 99% 的时间会被驱逐** |
| **确定性版本** | **若概率性驱逐不适合你的应用，可以通过设置 `-Dnet.sf.ehcache.use.classic.lru=true` 来获得一个真正的、确定性的 LRU 算法** |

> [!warning] 原文自相矛盾（显式标注）
> p98 上方说：**"A variation of LRU is the default eviction algorithm in Ehcache"（Ehcache 的默认驱逐算法是 LRU 的一个变体）**；
> p98 下方 LRU 小节却说：**"This is the default and is a variation on the Least Frequently Used algorithm."（这是默认算法，是 LFU 的一个变体）**。
> **同一页内对「默认算法到底是 LRU 的变体还是 LFU 的变体」给出了两种说法**，互相冲突。本文原样保留两者，不做调和。
> 可以确定的是：**默认算法名就叫 LRU**，且**它采用的是随机采样 + 概率性驱逐**（不是严格 LRU）。

##### ② Least Frequently Used（LFU）（p99）

| 要点 | 原文 |
|---|---|
| 计数更新 | **每次对该元素调用 `get()`，命中数（the number of hits）被更新** |
| 驱逐时机 | **当对一个新元素调用 `put()` 时（且假设已达最大限制），命中数最少的那个元素（最不经常使用的元素）被驱逐** |
| **何时优于 LRU** | **若缓存元素的使用遵循 Pareto 分布（帕累托分布），该算法可能给出比 LRU 更好的结果** |
| **独特性** | **LFU 是 Ehcache API 独有的算法**（an algorithm unique to the Ehcache API） |
| 采样机制 | 同样：**对 Elements 取随机样本并驱逐最小的**；**样本大小 15**，**最低四分位元素 99% 的时间被驱逐** |

##### ③ First In First Out（FIFO）（p99）

| 要点 | 原文 |
|---|---|
| 顺序 | **元素按它们进来的顺序被驱逐** |
| 驱逐时机 | **当对一个新元素调用 put、且 memory store 已达最大限制时，「最先被放进 store 的那个元素（first-in）」就是第一个被驱逐的候选（first-out）** |
| **适用场景** | **该算法适用于「使用一个元素会使它在未来被使用的可能性降低」的情况** |
| **典型例子** | **一个认证缓存（authentication cache）** —— 用一次之后就不太可能再用 |
| 采样机制 | 同样：**随机采样并驱逐最小的**；**样本大小 15**，**最低四分位 99%** |

##### 三种算法对比总表

| 算法 | 判据 | 更新时间点 | 默认? | 适用 |
|---|---|---|---|---|
| **LRU** | 最近使用时间 | **put 时 + get 时** | ✅ **默认** | 通用（依赖引用局部性） |
| **LFU** | 命中次数 | **get 时** | ❌ | **Pareto 分布**的访问模式；Ehcache 独有 |
| **FIFO** | 进入顺序 | put 时（入队） | ❌ | **用过就不太再用**（如认证缓存） |

> [!note] 三个算法共有的实现细节（重要）
> **三者都是「随机采样 15 个元素 → 驱逐其中最小者」的概率性算法**，而不是维护严格的有序结构。
> **经验结论：使用样本大小 15，处于最低四分位使用量的元素有 99% 的概率被驱逐。**
> 想拿确定性 LRU → **`-Dnet.sf.ehcache.use.classic.lru=true`**。

#### 15.3 Plugging in Your own Eviction Algorithm（p99）

**入口**：**`Cache.setMemoryStoreEvictionPolicy(Policy policy)`**。

> [!note] 自由度
> **你可以利用任何 Element 元数据**，这使得**一些非常有趣的做法成为可能**。例如：**你可以驱逐一个「被命中超过十次」的元素**（原文举例）。

```java
/**
* 设置驱逐策略。Cache 在启动时会使用一个 policy。
* 有三个可配置的 policy：LRU、LFU 和 FIFO。但许多其他 policy 也是可能的。
* policy 能够访问整个 element，这使得「基于 key、value、metadata、statistics，
* 或上述任意组合」的 policy 成为可能。
*
* 在任何时候改变一个 store 的 policy 都是安全的。新 policy 立即生效。
*
* @param policy the new policy
*/
public void setMemoryStoreEvictionPolicy(Policy policy) {
  memoryStore.setEvictionPolicy(policy);
}
```

| Javadoc 要点 | 说明 |
|---|---|
| 内置 policy | **LRU、LFU、FIFO** 三个可配置 |
| 扩展性 | **policy 能访问整个 element** → 可基于 **key、value、metadata、statistics 或其组合**做决策 |
| **可热切换** | **在任何时候改变一个 store 的 policy 都是安全的，新 policy 立即生效**（It is safe to change the policy of a store at any time. The new policy takes effect immediately） |

##### Policy 接口（p99-p100）

```java
public interface Policy {
  /** @return 该 Policy 的名字。内置的示例有 LRU、LFU 和 FIFO。 */
  String getName();

  /** 基于被采样的元素找出最佳的驱逐候选。
   *  与「经典数据结构方法」的区别在于：一个 Element 包含元数据（例如使用统计），
   *  可以用来做策略决策，而通用的数据结构则没有。
   *  期望实现会利用这些元数据。
   *
   *  @param sampledElements 这应当是「总体（population）」的一个随机子集
   *  @param justAdded       我们大概永远不想选中「刚加入的那个元素」。
   *                         提供它是为了：万一被选中，可以忽略它。可能为 null。
   *  @return 被选中的 Element */
  Element selectedBasedOnPolicy(Element[] sampledElements, Element justAdded);

  /** 比较两个元素「被驱逐的可取程度（desirableness for eviction）」
   *  @return true 表示：在该 policy 下，第二个元素比第一个元素更适合被驱逐 */
  boolean compare(Element element1, Element element2);
}
```

| 方法 | 语义 | 注意 |
|---|---|---|
| `getName()` | 返回 policy 名（内置示例：LRU / LFU / FIFO） | — |
| `selectedBasedOnPolicy(Element[] sampledElements, Element justAdded)` | **从随机样本中挑最佳驱逐候选** | **`sampledElements` 应是总体的一个随机子集**；**`justAdded` 可能为 null，且通常不应被选中** |
| `compare(Element element1, Element element2)` | **返回 true = 第二个元素比第一个更适合被驱逐** | 注意方向：**"preferable for eviction"** |

> [!warning] 原文拼写瑕疵（如实标注）
> `compare` 的 Javadoc 原文写作 **"under ths policy"**（`ths` 应为 `this`）。另 14.1 的方法名 **`createCacheCacheExtension()`** 疑似多写了一个 `Cache`（应为 `createCacheExtension()`，与 14.3 的抽象方法名一致）。两处均为原文笔误。

#### 15.4 Disk Store Eviction Algorithm（p100）

> [!note] 结论
> **磁盘 store 使用 Least Frequently Used（LFU）算法，在 store 满时驱逐一个元素**。

| 层 | 算法 | 可配置? |
|---|---|---|
| **Memory store** | LRU（默认）/ LFU / FIFO / 自定义 `Policy` | ✅ 可配（还可运行时切换） |
| **Off-heap store** | 会满、会被驱逐（见 15.1） | 详见 Configuration Guide |
| **Disk store** | **LFU** | ❌ **不可配置** |

> [!warning] 高频考点
> **磁盘驱逐算法不可配置，且固定为 LFU**（15.1 Note 与 15.4 两次强调）。面试/排查时不要说"磁盘也能配 LRU"。

---

### 16 Class Loading（p101）

> [!tip] 本章定位
> 三页收尾章，但**解释了前面所有「插件类要放 classpath」的具体机制**，以及**默认配置文件是怎么被找到的**。排查 `Unable to load class ...` 与「配置没生效」时必看。

#### 16.1 About Class Loading（p102）

- **Ehcache 可能运行在众多（a plethora of）环境中，类加载可能会很复杂**。
- 但在 Ehcache 中，**所有类加载都以一种标准方式在一个工具类里完成：`ClassLoaderUtil`**。

> [!note] 核心结论
> **统一的类加载入口 = `ClassLoaderUtil`**。所有插件（事件、分发、扩展、writer、loader…）的加载都走它。

#### 16.2 Plugin Class Loading（p102）

**Ehcache 允许用于 events（事件）和 distribution（分发）的插件**。它们按如下方式被加载和创建：

```java
/**
 * 创建一个新的类实例。沿途记录错误。类使用「Ehcache 标准类加载器」加载。
 *
 * @param className 全限定类名
 * @return 若实例无法被加载，返回 null（注：Javadoc 写 return null，实际失败时抛 CacheException）
 */
public static Object createNewInstance(String className) throws CacheException {
    Class clazz;
    Object newInstance;
    try {
      // ① 先用标准类加载器（线程上下文类加载器）
      clazz = Class.forName(className, true, getStandardClassLoader());
    } catch (ClassNotFoundException e) {
      // ② 失败则用回退类加载器再试一次
      try {
        clazz = Class.forName(className, true, getFallbackClassLoader());
      } catch (ClassNotFoundException ex) {
        throw new CacheException("Unable to load class " + className +
                     ". Initial cause was " + e.getMessage(), e);
      }
    }
    try {
      newInstance = clazz.newInstance();
    } catch (IllegalAccessException e) {
      throw new CacheException("Unable to load class " + className +
                   ". Initial cause was " + e.getMessage(), e);
    } catch (InstantiationException e) {
      throw new CacheException("Unable to load class " + className +
                   ". Initial cause was " + e.getMessage(), e);
    }
    return newInstance;
}

/**
 * 获取 ehcache 中所有类、以及扩展，都应使用的 ClassLoader。
 * Ehcache 中所有的 ClassLoading 都应使用这一个。
 * 这是在「野外遇到的所有类加载场景」中唯一有效的做法。
 * @return 线程上下文类加载器
 */
public static ClassLoader getStandardClassLoader() {
    return Thread.currentThread().getContextClassLoader();
}

/** 获取一个回退的 ClassLoader……当上下文类加载器不工作（找不到类）时使用。 */
public static ClassLoader getFallbackClassLoader() {
    return ClassLoaderUtil.class.getClassLoader();
}
```

**加载流程（两级 fallback）**：

| 步骤 | 动作 | 失败后 |
|---|---|---|
| ① | `Class.forName(className, true, getStandardClassLoader())` —— **线程上下文类加载器** | → ② |
| ② | `Class.forName(className, true, getFallbackClassLoader())` —— **`ClassLoaderUtil` 自己的类加载器** | → **抛 `CacheException`** |
| ③ | `clazz.newInstance()` | **`IllegalAccessException` / `InstantiationException` → 抛 `CacheException`** |

> [!note] 核心考点：标准类加载器 = 线程上下文类加载器
> **`getStandardClassLoader()` 直接返回 `Thread.currentThread().getContextClassLoader()`。**
> Javadoc 说得很重：**"This is the only thing that seems to work for all of the class loading situations found in the wild."**（这是在野外遇到的所有类加载场景中唯一有效的做法）。
> 这与第 10 章 p76 的说法完全一致（那里也明确 Ehcache 使用 `Thread.currentThread().getContextClassLoader()` 加载监听器类）。

> [!warning] 实践含义
> 在 **Web 容器 / OSGi / 复杂 ClassLoader 隔离**环境中，若插件类放在「加载 Ehcache 的那个 ClassLoader 可见、但线程上下文 ClassLoader 不可见」的位置，就会走到 fallback；两级都失败则抛 **`CacheException: Unable to load class ...`**。
> 另：`newInstance()` 要求插件类有 **public 无参构造器**（否则 `InstantiationException`）——这也解释了为什么第 4 章自定义提取器**带 `properties` 时必须有「接受单个 `Properties`」的 public 构造器**（那是另一条路径的约定）。

**最终失败**：**若因某种原因都不工作，会抛出一个带详细错误信息的 `CacheException`**。

> [!warning] Javadoc 与实现不一致（如实标注）
> `createNewInstance` 的 Javadoc 写 **"@return null if the instance cannot be loaded"**，但**实现里失败路径全部是 `throw new CacheException(...)`，没有 `return null`**。以实现为准：**加载失败抛异常，不返回 null**。

#### 16.3 Loading of ehcache.xml Resources（p103）

**若配置未另行指定（unspecified），Ehcache 按下列顺序查找配置**：

| 顺序 | 查找方式 |
|---|---|
| **1** | `Thread.currentThread().getContextClassLoader().getResource("/ehcache.xml")` |
| **2** | `ConfigurationFactory.class.getResource("/ehcache.xml")` |
| **3** | `ConfigurationFactory.class.getResource("/ehcache-failsafe.xml")` |

**规则**：

- **Ehcache 使用「找到的第一个」配置**。
- **注意 `"/ehcache.xml"` 这个写法** —— 它**要求 `ehcache.xml` 被放置在 classpath 的根目录下（即不在任何 package 里）**。

> [!warning] 高频踩坑
> 把 `ehcache.xml` 放在 `src/main/java/com/xxx/ehcache.xml` 或 `src/main/resources/config/ehcache.xml` → **默认查找路径找不到**（因为查找的是 `/ehcache.xml`，即 classpath 根）。
> **必须放成 `src/main/resources/ehcache.xml`**（打包后位于 classpath 根），或者**显式指定配置**（见 2.2：文件路径 / URL / InputStream）。
> 另外注意顺序：**线程上下文 ClassLoader 优先**，其次才是 `ConfigurationFactory` 自己的 ClassLoader，最后还有一个 **failsafe** 兜底配置。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. `CacheManager.newInstance(config)`、`CacheManager.create()`、`CacheManager.create(config)`、`new CacheManager(config)` 四者的语义差别是什么？同名 CacheManager 冲突会怎样？
> 2. 为什么用 `new CacheManager(...)` 可能抛 `NullPointerException`？正确规避方式是什么？
> 3. instance 模式下，多个 CacheManager 各用磁盘存储时有什么硬约束？Ehcache 会怎么处理冲突？
> 4. `Element` 的非 Serializable 对象被尝试持久化时会发生什么？日志级别是什么？
> 5. `cache.put()` 一个已存在的 key，监听器收到的是 `notifyElementPut` 还是 `notifyElementUpdated`？判定条件是什么？
> 6. `getSize()` / `getMemoryStoreSize()` / `getDiskStoreSize()` 三者的粒度差别？
> 7. 六种使用模式中，`cache-as-sor` 是由哪两个基本构件组合而成的？它解决什么问题、代价是什么？
> 8. write-through 与 write-behind 在**事务**上最本质的区别是什么？各自的写发生在哪个线程/事务里？
> 9. XA 缓存为什么一定是 `copyOnRead` + `copyOnWrite`？默认拷贝方式是什么？如何改为 clone？
> 10. 让缓存可搜索需要几步？`<searchable/>` 默认会自动索引什么？类型混杂时会怎样？
> 11. Search API 支持哪些 attribute 类型？类型名大小写敏感吗？类型确定后能改吗？
> 12. `DynamicAttributesExtractor` 的 5 条规则是什么？为什么必须在加数据之前注册？
> 13. 写出 `between / ge / le / ilike / isNull / notNull / ne` 对应的 Criteria 类名；哪个通配符用法会导致全表扫描？
> 14. GroupBy 的 7 条规则中，哪两条是硬禁止？（KEY/VALUE 不能用于 GroupBy；`maxResults` 与 GroupBy 一起限制的是什么）
> 15. 为什么搜索结果与缓存只是「最终一致」？搜索返回 null 值时的歧义是什么？如何规避？
> 16. 显式锁的 READ/WRITE 互斥规则是什么？怎样的加锁模式能达到 `READ_COMMITTED`？显式锁支持哪些拓扑？
> 17. `BlockingCache` 与 `SelfPopulatingCache` 的关系是什么？`SelfPopulatingCache` 的替代方案是什么？
> 18. 事务四模式（`off` / `local` / `xa` / `xa_strict`）的读写性能相对倍数分别是多少？
> 19. 事务型缓存的两个硬性要求是什么？`CacheLoader`/`CacheWriter`/`CacheExtension` 里 `dispose()` 时缓存操作是否合法？
> 20. `write-behind` 的三个收益（time shifting / rate limiting / conflation）与"无顺序保证"如何权衡？自动版本化（auto-versioning）在哪些缓存上会静默失败？
> 21. `CacheWriter` 的 8 个方法各是什么？`throwAway()` 何时被调用？推荐的兜底模式是什么？
> 22. `CacheWriterFactory` 属性中，`writeCoalescing` / `writeBatching` / `rateLimitPerSecond` / `writeBehindConcurrency` 各起什么作用？
> 23. `CacheLoader` 的同步方法（2 个）与异步方法（2 个）分别是什么？多个 loader 如何协作？
> 24. `notifyElementExpired` 为什么不能回调 Cache？（死锁链路是什么）
> 25. `notifyElementRemoved` / `notifyElementExpired` / `notifyElementEvicted` / `notifyRemoveAll` 的语义差别？
> 26. 为什么异常处理器必须用 `CacheManager.getEhcache()` 而不是 `getCache()` 获取？
> 27. `replaceCacheWithDecoratedCache()` 与 `addDecoratedCache()` 的区别是什么？后者重名会抛什么？
> 28. 三个内置内存驱逐算法的判据、更新时间点、适用场景分别是什么？采样大小与 99% 结论是什么？
> 29. 磁盘 store 的驱逐算法是什么？可配置吗？如何拿到确定性 LRU？
> 30. Ehcache 插件类加载的两级 fallback 是什么？默认 `ehcache.xml` 的三个查找顺序是什么？为什么必须放 classpath 根？

## 相关笔记

- **Ehcache**
- **CacheManager**
- [[Cache]]
- **Element**
- **缓存驱逐**
- **TTL**
- **TTI**
- **写穿**
- **read-through**
- **CacheWriter**
- **CacheLoader**
- **CacheEventListener**
- **缓存统计**
- **搜索API**
- **显式锁**
- **BlockingCache**
- **SelfPopulatingCache**
- [[事务]]
- **惊群效应**
- **JMX**
- [[About_Ehcache]]
- [[Ehcache_Configuration_Guide]]
- [[Ehcache_Operations_Guide]]

