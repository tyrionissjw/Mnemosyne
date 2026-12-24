---
title: Ehcache Configuration Guide（Ehcache 配置指南）
source: "Ehcache_Configuration_Guide.pdf"
author: "Software AG"
tags:
  - 后端开发
  - 缓存
  - Ehcache
  - 配置
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 67410
---

# Ehcache Configuration Guide（Ehcache 配置指南）

> [!abstract] 全文主线
> 本文档是 **Ehcache** **2.10.4（Innovation Release，2017-04）官方配置指南**，全文围绕一个核心问题展开：**如何用 `ehcache.xml`（声明式 XML）把缓存"配"对**。
> 主线七章串成一条完整链路：
> 1. **第 1 章 Configuring Cache** —— 配置从哪来（XML / 编程式 / failsafe 兜底）、哪些属性能运行时改、`copyOnRead`/`copyOnWrite` 语义；
> 2. **第 2 章 Configuring Storage Tiers** —— 三级存储（**堆内存** Memory / **堆外内存** Off-heap / Disk）各自的容量来源、序列化要求与溢出方向；
> 3. **第 3 章 Sizing Storage Tiers** ——  sizing 属性（maxEntries*/maxBytes*）、**池化（pool）vs 单缓存配额**、`pinning`、内置 size-of 计算、CacheManager 层存储的驱逐顺序；
> 4. **第 4 章 Managing Data Life** ——  TTL/TTI/eternal 如何影响元素的**过期、flush（落盘）、eviction（驱逐）**三者关系，以及 Data Freshness；
> 5. **第 5 章 Restartability & Persistence** —— `localTempSwap` vs `localRestartable`，重启后能否恢复；
> 6. **第 6 章 Update Checker** —— 版本更新检查的开关与系统属性；
> 7. **第 7 章 System Properties** —— 少量特殊系统属性（如 `ehcache.disk.store.dir`）。
>
> 一句话记住全篇：**Ehcache 的配置本质上是在回答三件事——"数据存在哪一层"（storage tier）、"每层最多放多少"（sizing）、"数据活多久"（data life）**。

> [!note] 适用范围与版本
> - 原文首句：*This document applies to Ehcache Version 2.10.4 and to all subsequent releases.*（适用于 2.10.4 及之后所有版本）
> - Javadoc 引用地址为 `http://www.ehcache.org/apidocs/2.10.1/`（注意是 **2.10.1**，与文档版本 2.10.4 不一致——原文如此，非笔记笔误）。
> - 文档 ID：`EHC-CG-2104-20170419`。
> - 部分 `ehcache.xml` 元素**仅对 Terracotta BigMemory 商业产品有效**，开源版 Ehcache 上无效（原文在两处 Note 中强调）。

> [!tip] 复习路线建议
> 按「配置入口 → 存储层级 → 容量 → 生命周期 → 持久化 → 杂项」顺序背。
> 最容易记混的三组概念：**`maxEntriesLocalHeap`（按条数）vs `maxBytesLocalHeap`（按字节）**；**`localTempSwap`（临时）vs `localRestartable`（可重启恢复）**；**`timeToIdleSeconds`（空闲）vs `timeToLiveSeconds`（存活）**。

---

## 目录概览

| 章 | 标题 | 页码 | 核心问题 |
|---|---|---|---|
| 1 | Configuring Cache | p5 | 配置怎么来、能不能改、读出来是引用还是副本 |
| 2 | Configuring Storage Tiers | p11 | 数据放堆内 / 堆外 / 磁盘哪一层 |
| 3 | Sizing Storage Tiers | p17 | 每层放多少、池化还是单独配额 |
| 4 | Managing Data Life | p27 | 元素何时过期、何时落盘、何时被驱逐 |
| 5 | Configuring Restartability and Persistence | p33 | 重启后数据还在不在 |
| 6 | Configuring the Update Checker | p39 | 更新检查开关 |
| 7 | System Properties | p41 | 特殊系统属性 |

> [!info] 全文结构图（据目录整理）
> ```mermaid
> flowchart TD
>   A[ehcache.xml / 编程式配置] --> B[Storage Tiers 三级存储]
>   B --> B1[Memory Store 堆内]
>   B --> B2[Off-Heap Store 堆外]
>   B --> B3[Disk Store 磁盘]
>   B1 --> C[Sizing 容量]
>   B2 --> C
>   B3 --> C
>   C --> D[Data Life 生命周期]
>   D --> E[Restartability 持久化]
>   E --> F[Update Checker / System Properties]
> ```
> 核心结论：**配置是有向的**——先定层级，再定容量，容量满了才谈驱逐与过期，最后才谈持久化。

---

### 1 Configuring Cache（p5）

> [!tip] 本章定位
> 本章解决"配置从哪来"。四个小节依次是：**声明式 vs 编程式的取舍** → **`ehcache.xml` 的查找规则与 schema** → **运行时可动态修改的属性** → **get/put 传引用还是传副本**。
> 这是全篇唯一讲"配置文件本身"的一章，后面 2-5 章都是讲配置里的**具体参数**。

#### 1.1 About Ehcache Configuration（p6）

**两种配置方式：**

| 方式 | 说明 |
|---|---|
| Declarative（声明式） | 通过 XML 配置文件（`ehcache.xml`） |
| Programmatic（编程式） | 通过类构造器 API（class-constructor APIs） |

- 选哪种，可能是**偏好**，也可能是**硬性要求**——例如应用必须依赖运行时上下文才能决定配置项时，就只能编程式。
- 原文强调：*If your project permits the separation of configuration from run time use*（只要项目允许把配置与运行时使用分离），声明式有 4 个优势：

| # | 优势 | 解读 |
|---|---|---|
| 1 | Cache configuration can be changed more easily at deployment time | 部署期改配置，不用改代码重编译 |
| 2 | Configuration can be centrally organized for greater visibility | 集中管理，可见性高 |
| 3 | Configuration lifecycle can be separated from application-code lifecycle | 配置生命周期与代码生命周期解耦 |
| 4 | Configuration errors are checked at startup rather than causing an unexpected runtime error | **启动期就报错**，而不是运行期突然炸 |
- 兜底：*If the configuration file is not provided, a default configuration is always loaded at runtime.* —— **不提供配置文件时，运行时总会加载一份默认配置**（见 1.2 的 `ehcache-failsafe.xml`）。

> [!note] 核心考点
> 第 4 条是声明式最被低估的价值：**fail-fast**。XML 写错 → 启动失败并给出 schema 校验错误；而编程式写错 → 可能跑到一半才出 `InvalidConfigurationException`。

> [!warning] 易错点
> 本指南**聚焦 XML 声明式配置**；编程式只在个别示例中出现，完整文档在 Javadoc（`http://www.ehcache.org/apidocs/2.10.1/`）。所以本笔记中出现的编程式代码都是"对照示例"，不是主线。

#### 1.2 XML Configuration（p6）

**默认查找规则（背下来）：**

| 项 | 默认值 |
|---|---|
| 文件名 | `ehcache.xml` |
| 位置 | Java **classpath 顶层**（top level of the classpath） |
| 编码 | ASCII 或 UTF8 |

- 想换路径/文件名 → 用 `CacheManager` 的各种构造器指定（见 CacheManager Javadoc）。
- **一个 CacheManager 一份 XML 配置**：`directory paths and listener ports require unique values`（磁盘目录路径、监听器端口必须唯一）。
  - Ehcache 会**尝试自动解决冲突**；若发现冲突，会发出 warning 提醒用户为多个 CacheManager 使用各自独立的配置。

> [!warning] 易错点：多 CacheManager 共用一份 ehcache.xml
> 两个 `CacheManager` 都从同一份 `ehcache.xml` 创建时，磁盘路径和监听端口会撞车。Ehcache 只**警告**并尽力规避，**不会替你把逻辑隔离做对**。生产多 CacheManager 场景应显式准备多份配置。

**随发行版附带的样例文件：**

- Ehcache 发行包里带一个**带完整注释**的 `ehcache.xml` 样例，讲清每个元素怎么配；也可从 `http://ehcache.org/ehcache.xml` 下载。

> [!note] 编码演进（考点）
> - **ehcache-1.6 之前**：只支持 **ASCII** 的 `ehcache.xml`。
> - **ehcache-1.6 起**：支持 **UTF8**，配置里可以用 Unicode。
> - 因为 **UTF8 向后兼容 ASCII**，所以**不需要做任何转换**。

> [!warning] 易错点：BigMemory-only 元素
> 原文两次 Note 提醒：`ehcache.xml` 样例文件中**有些元素只属于 Terracotta BigMemory 产品**，对**开源版 Ehcache 无效**；`ehcache.xsd` 中同样存在这类元素。
> 也就是说：**schema 校验通过 ≠ 开源版生效**。配了不报错但也不起作用，这类"静默失效"最难排查。

**ehcache.xsd（配置文件的 schema）：**

- Ehcache 配置文件**必须符合** `ehcache.xsd`，可从 `http://ehcache.org/ehcache.xsd` 下载；Ehcache 发行包里也有一份副本。

**ehcache.xml 元素树（据全文整理，标注出处章节）：**

```
<ehcache>                                   <!-- 根元素；属性 dynamicConfig="false" 可禁用动态配置（1.3） -->
├── <diskStore path="..."/>                 <!-- CacheManager 级磁盘目录，唯一属性 path（2.3, p15） -->
├── <defaultCache ...>                      <!-- 未显式配置的 cache 的模板（1.2, p7） -->
│    ├── <persistence strategy="..."/>      <!-- localTempSwap | localRestartable（2.3/5.x） -->
│    └── <copyStrategy class="..."/>        <!-- 自定义拷贝策略（1.4, p9） -->
├── <cache name="..." ...>                  <!-- 具名缓存，属性见下表（1.2-4.x） -->
│    ├── <persistence strategy="..."/>
│    ├── <copyStrategy class="..."/>
│    └── <sizeOfPolicy .../>                <!-- size-of 计算策略（3.5, p23） -->
└── <terracottaConfig .../>, <cacheManagerPeerProviderFactory .../> ...
     <!-- 说明：分布式/RMI/JGroups/JMS 相关元素在本文档 TOC 中未列章节，
          原文未展开；本指南 7 章只覆盖单机配置。 -->
```

> [!warning] 如实标注：原文缺失
> 本文档（2.10.4 Configuration Guide）**并未逐条列出 `ehcache.xml` 的全部元素与属性全集**——原文只说"样例文件带完整注释，可下载"。上面这棵元素树是**据正文各处出现的元素归纳**的，不是原文的完整枚举。
> 同理，任务描述里提到的 **分布式缓存（RMI/JGroups/JMS 复制）、`CacheEventListener`、BootstrapCacheLoader、Spring 集成**在**本文档语料中并未出现**（它们属于 Ehcache 的其他文档，如 *Ehcache Replication Guide* / *Ehcache Spring Integration*）。本笔记**不编造**这些内容，缺失处在此显式标注。

**`<cache>` / `<defaultCache>` 核心属性（文档出现过的全集）：**

| 属性 | 含义 | 默认值 / 说明 |
|---|---|---|
| `name` | 缓存名 | `<cache>` 必填；`<defaultCache>` 无 |
| `maxEntriesLocalHeap` | 堆内**按条数**上限 | localTempSwap 默认缓存样例为 `10000` |
| `maxBytesLocalHeap` | 堆内**按字节**上限 | 与上一项二选一（3.1, p18） |
| `maxEntriesLocalDisk` | 磁盘**按条数**上限 | 样例 `10000000` |
| `maxBytesLocalDisk` | 磁盘**按字节**上限 | 同族（3.1, p18） |
| `eternal` | 永不过期 | `false`；**为 `true` 时覆盖 TTL 与 TTI**（1.3, p8） |
| `timeToIdleSeconds` | TTI：多久**没被访问**就过期 | 默认 `0` = 不限 |
| `timeToLiveSeconds` | TTL：元素**最长存活**秒数 | 默认 `0` = 不限 |
| `memoryStoreEvictionPolicy` | 堆内驱逐策略 | `LRU`（默认）/ `LFU` / `FIFO`（2.2, p13） |
| `diskExpiryThreadIntervalSeconds` | 磁盘过期线程运行间隔 | **120 秒**（2.3, p15） |
| `diskSpoolBufferSizeMB` | 磁盘 spool 缓冲区大小（MB） | 本文档 TOC/正文**未给出**该属性说明（见下方标注） |
| `overflowToDisk` | 是否溢出到磁盘（旧版属性） | 2.x 中该语义由 `<persistence strategy="localTempSwap">` 承接（2.2, p12 提到 overflow 选项为 `overflowToOffHeap` 与 `<persistence>`） |
| `overflowToOffHeap` | 溢出到堆外 | 堆外专用（2.2, p12） |
| `copyOnRead` | get 时返回副本 | `false`（1.4, p9） |
| `copyOnWrite` | put 时存副本 | `false`（1.4, p9） |
| `dynamicConfig`（在 `<ehcache>` 上） | 是否允许动态改配置 | `true`（1.3, p8） |

> [!warning] 如实标注：`diskSpoolBufferSizeMB` 与 `overflowToDisk`
> 复习清单里常见的这两个属性，**在 2.10.4 Configuration Guide 正文中并未作为配置项讲解**：
> - 文档只出现"spooling"这个**动词**（元素从堆内溢出到下一层叫 spool），以及 `overflowToOffHeap` / `<persistence>` 两个**溢出目标**。
> - 旧版（1.x）的 `overflowToDisk="true"` 在 2.x 被 `<persistence strategy="localTempSwap"/>` 取代。
> - 若需这两个属性的确切默认值，应查 *Ehcache 2.10 Javadoc* 或 1.x 文档，**本笔记不猜测**。

**ehcache-failsafe.xml（兜底配置）：**

- 触发顺序：调用 `CacheManager` **默认构造器或工厂方法** → 先在 classpath 顶层找 `ehcache.xml` → **找不到**再找 `ehcache-failsafe.xml`（打包在 Ehcache JAR 里，所以**永远能找到**）。
- 作用：让用户在写自己的 `ehcache.xml` 之前就能跑起来。
- **使用 failsafe 时 Ehcache 会发 warning**，提醒用户去配一份正经配置。
- 完整内容（原样保留）：

```xml
<ehcache> 
  <diskStore path="java.io.tmpdir"/> 
  <defaultCache 
     maxEntriesLocalHeap="10000" 
     eternal="false" 
     timeToIdleSeconds="120" 
     timeToLiveSeconds="120" 
     maxEntriesLocalDisk="10000000" 
     diskExpiryThreadIntervalSeconds="120" 
     memoryStoreEvictionPolicy="LRU"> 
     <persistence strategy="localTempSwap"/> 
  </defaultCache> 
</ehcache>
```

> [!note] 这张兜底配置是"最小可用模板"，务必背下它的 8 个数字/枚举
> `maxEntriesLocalHeap=10000`、`eternal=false`、`TTI=120`、`TTL=120`、`maxEntriesLocalDisk=10000000`、`diskExpiryThreadIntervalSeconds=120`、`memoryStoreEvictionPolicy=LRU`、`diskStore path=java.io.tmpdir`、`persistence strategy=localTempSwap`。
> 它同时是**第 2-5 章所有默认值的锚点**。

**About Default Cache（`defaultCache`）：**

| 规则 | 说明 |
|---|---|
| 作用对象 | 应用于**任何未显式配置**的 cache |
| 出现位置 | 默认出现在 `ehcache-failsafe.xml`；**也能手工加到任何配置文件** |
| 是否必需 | **不是必需的** |
| 但…… | *an error is generated if caches are created by name (programmatically) with no defaultCache loaded* —— 若**按名编程式创建缓存**（如 `manager.getCache("xxx")` 动态创建）而**没有加载 defaultCache**，会**报错** |

> [!warning] 易错点：`defaultCache` 不是必需 ≠ 可以永远不配
> 只要代码里有"按名字取缓存、取不到就创建"的用法（很常见），就必须有 `defaultCache`，否则运行期抛错。判断标准就是**有没有 `addCacheIfAbsent` / `getCache(name)` 这类动态创建路径**。

#### 1.3 Dynamically Changing Cache Configuration（p8）

- 前提：**自 Ehcache 2.0 起**，部分缓存配置参数可在运行时动态修改（此前绝大多数配置启动后不可变）。

**可动态修改的清单（背）：**

| 类别 | 具体项 |
|---|---|
| Expiration settings | `timeToLive`、`timeToIdle` |
| Local sizing attributes | `maxEntriesLocalHeap`、`maxBytesLocalHeap`、`maxEntriesLocalDisk`、`maxBytesLocalDisk` |
| Eviction policy | `memory-store eviction policy` |
| Listeners | `CacheEventListeners` 可**动态添加与移除** |

**两个过期属性的精确定义：**

| 属性 | 定义 | 默认值 |
|---|---|---|
| `timeToLive` | 元素在缓存中**无论是否被访问**都能存在的**最大秒数**；到点即过期，之后再也不从缓存返回 | `0` = 不做 TTL 驱逐（**无限寿命**） |
| `timeToIdle` | 元素在缓存中**未被访问**可存在的**最大秒数**；到点即过期 | `0` = 不做 TTI 驱逐（**无限寿命**） |

> [!note] 核心考点：`eternal="true"` 的优先级
> *the eternal attribute, when set to "true", overrides timeToLive and timeToIdle so that no expiration can take place.*
> 即 **`eternal` 是总开关**：`eternal=true` 时 TTL/TTI **全部失效**，元素永不过期（只能靠容量驱逐或手动移除）。

**动态改配置代码示例（原样保留）：**

```java
Cache cache = manager.getCache("sampleCache"); 
CacheConfiguration config = cache.getCacheConfiguration(); 
config.setTimeToIdleSeconds(60); 
config.setTimeToLiveSeconds(120); 
config.setmaxEntriesLocalHeap(10000); 
config.setmaxEntriesLocalDisk(1000000);
```

> [!warning] 原文笔误（显式标注，不要照抄）
> 上面代码里原文写作 `config.setmaxEntriesLocalHeap(10000)` —— **`setmax` 首字母小写**，这**不符合 JavaBean 命名**，真实 API 应为 `setMaxEntriesLocalHeap(int)`（对应 `maxEntriesLocalHeap`）。
> 第三、四行是 `setTimeToIdleSeconds` / `setTimeToLiveSeconds`（大写 `T`），唯独第五行小写，**可判定为原文排版/笔误**。写代码时请按 `setMaxEntriesLocalHeap` / `setMaxEntriesLocalDisk`。

**关闭动态配置（两种粒度）：**

```java
// 单个 cache 粒度
Cache cache = manager.getCache("sampleCache"); 
cache.disableDynamicFeatures();
```

```xml
<!-- 全局粒度：<ehcache> 元素的 dynamicConfig 属性 -->
<ehcache dynamicConfig="false"> ... </ehcache>
```

> [!tip] 什么时候该关掉动态配置？
> 生产环境若希望"配置即契约"——防止运维或其他模块在运行时偷偷把 TTL 改成 0（等于永不过期，堆会涨爆）——应在 `<ehcache>` 上直接 `dynamicConfig="false"` 锁死。

#### 1.4 Passing Copies Instead of References（p9）

**默认行为（重要）：**

- 默认 `get()` **返回引用**（a reference to the requested data）；
- 因此**对该对象的任何修改会立刻反映到 memory store 里**——即调用方改了返回值就"污染"了缓存。

**副本模式：**

- 用 `<cache>` / `<defaultCache>` 的 **`copyOnRead`** 和 **`copyOnWrite`** 属性（或编程式）开启；
- 效果：**可以随便改副本，不影响 memory store 里的原始数据**。

```java
CacheConfiguration config = new CacheConfiguration("copyCache", 1000) 
                                   .copyOnRead(true).copyOnWrite(true); 
Cache copyCache = new Cache(config);
```

- **两者默认都是 `false`。**

**CopyStrategy（拷贝策略）：**

- put 类 / get 类操作要拷贝时，用一个 **copy strategy**；
- **默认实现用序列化（serialization）来拷贝元素**；
- 可自定义实现 `net.sf.ehcache.store.compound.CopyStrategy`，用 `<copyStrategy>` 元素注入：

```xml
<cache name="copyCache" 
    maxEntriesLocalHeap="10" 
    eternal="false" 
    timeToIdleSeconds="5" 
    timeToLiveSeconds="10" 
    copyOnRead="true" 
    copyOnWrite="true"> 
  <copyStrategy class="com.company.ehcache.MyCopyStrategy"/> 
</cache>
```

**编程式添加 copy strategy：**

```java
CacheConfiguration cacheConfiguration = new CacheConfiguration("copyCache", 10); 
CopyStrategyConfiguration copyStrategyConfiguration = new CopyStrategyConfiguration(); 
copyStrategyConfiguration.setClass("com.company.ehcache.MyCopyStrategy"); 
cacheConfiguration.addCopyStrategy(copyStrategyConfiguration);
```

> [!warning] 易错点：CopyStrategy 实例的线程安全
> *A single instance of your CopyStrategy is used per cache.* —— **每个缓存只有一份 CopyStrategy 实例**，会被并发调用。
> 所以你实现的 `CopyStrategy.copy(T)` **必须自己保证线程安全**（不要在里面用共享可变状态）。这是自定义实现最常见的坑。

> [!question] 自测：什么时候必须开 copyOnRead/copyOnWrite？
> 当缓存对象是可变 POJO，且业务代码可能修改 `get()` 出来的对象时（典型：从缓存取一个 List 然后 `add`）。
> 代价：每次 get/put 都要序列化拷贝，**CPU 与临时对象开销明显上升**；不要为了"安全"全量开启。

---

### 2 Configuring Storage Tiers（p11）

> [!tip] 本章定位
> 讲数据"放在哪"。核心是**三层存储模型**：Memory（堆内）→ Off-heap（堆外）→ Disk（磁盘）。
> 下层是上层的**溢出目标（overflow capacity）**，不是并列关系。

#### 2.1 About Storage Tiers（p12）

**三层对比（必背表）：**

| Tier | 中文 | 容量来源 | 是否受 GC 影响 | 可存数据类型 | 角色 |
|---|---|---|---|---|---|
| **Memory store** | 堆内 | Java 堆 | **受 Java GC 约束** | **接受所有数据**（可序列化与否都行） | 保存 off-heap 中最热数据子集的**副本** |
| **Off-heap store** | 堆外 | **仅受可用 RAM 限制** | **不受 GC** | **只能存序列化数据** | 为 memory store 提供**溢出容量** |
| **Disk store** | 磁盘 | 磁盘空间 | — | **只能存序列化数据** | **备份**内存数据 + 为其他层提供溢出容量 |

> [!note] 核心考点：三层的"方向性"
> - Memory 是**最快**的顶层，Ehcache 自动把 **hotset（热数据集）**放这里；
> - Off-heap 的内存**不受 GC 管**，所以能做得很大（只受物理内存限），代价是**必须序列化**；
> - Disk 既能溢出又能**持久化到重启**（见第 5 章）。

> [!warning] 生产建议（原文明确）
> *Before running in production, it is strongly recommended that you test the tiers with the actual amount of data you expect to use in production.*
> 即：**上线前必须用生产量级的数据实测各层**，不能只跑小样本。sizing 方法见第 3 章（p17）。

> [!info] 建议复习原书图表：Storage Tiers 层次图（p12 附近）
> 该图表达三层自上而下的**包含与溢出关系**（Memory 最上、Disk 最下）；
> 核心结论是**下层容量 ≥ 上层、下层速度 < 上层，且下层只接受序列化数据**——这决定了"放不下的往哪去"。

#### 2.2 Configuring Memory Store（p12）

- **memory store 永远启用**，存在于堆内存中，**无需任何特殊配置**即可启用；
- 其总大小取自 **Java heap size**。

**调优原则（原文）：**

> 为了最佳性能，**在不触发 GC 停顿的前提下，尽可能多给堆内存**；放不进堆的数据交给 **off-heap store**（这样就不会引起 GC 停顿）。

**memory store 的三大特性：**

| 特性 | 说明 |
|---|---|
| 接受所有数据 | 无论是**可序列化还是不可序列化**都能放 |
| 最快 | 最快的存储选项 |
| 线程安全 | 可被多个并发线程使用 |

**Memory Use, Spooling, and Expiry Strategy（内存使用 / 溢出 / 过期策略）：**

1. 所有缓存**在配置期**就指定其最大内存大小（按元素条数）。
2. 当加入一个元素导致**超出最大内存大小**时：
   - **未启用 overflow** → 直接**删除**一个已有元素；
   - **启用 overflow** → 评估该元素是否**spool（溢出）到下一层**；
3. 溢出选项只有两个：**`overflowToOffHeap`** 与 **`<persistence>`（disk store）**。

```mermaid
flowchart TD
    A[put 新元素] --> B{超出 maxEntriesLocalHeap?}
    B -- 否 --> C[直接放入 memory store]
    B -- 是 --> D{是否启用 overflow?}
    D -- 未启用 --> E[按 eviction policy 删除一个已有元素]
    D -- 启用 --> F{该元素是否已过期?}
    F -- 已过期 --> G[删除]
    F -- 未过期 --> H[spool 到下一层: off-heap 或 disk]
```

> [!warning] 易错点：溢出前先查过期
> 原文：*If overflow is enabled, a check for expiry is carried out. If it is expired it is deleted; if not it is spooled.*
> 即**溢出路径上会先做一次过期检查**——已过期的元素**不会被写盘**，直接扔掉。这条能省掉大量无谓的磁盘 IO。

**MemoryStoreEvictionPolicy —— 三种驱逐策略（必背对比表）：**

| 策略 | 全称 | 是否默认 | 判定依据 | 更新时机 |
|---|---|---|---|---|
| **LRU** | Least Recently Used | ✅ **默认** | **最后使用时间戳**（last-used timestamp） | `put` 时更新；`get` 时**也更新** |
| **LFU** | Least Frequently Used | ❌ | **命中次数**（number of hits） | 每次 `get` 累加 hits；满时驱逐 **hits 最少**者 |
| **FIFO** | First In First Out | ❌ | **进入顺序** | 满时驱逐**最先进入**（First-In）者（First-Out） |

- 配置属性：`memoryStoreEvictionPolicy`，合法值 `LRU`（默认）/ `LFU` / `FIFO`。

> [!note] 三者语义差异一句话
> LRU 看"最近谁被用过"（时间局部性）；LFU 看"谁被用得最多"（频率）；FIFO 完全不看访问，只看"谁先来"。
> 典型选择：**有热点且热点稳定 → LFU**；**热点随时间漂移 → LRU**；**只想要最简单、可预测 → FIFO**。

> [!warning] 易错点：`putQuiet()` / `getQuiet()` 不更新时间戳
> *For all the eviction policies there are also putQuiet() and getQuiet() methods which do not update the last used timestamp.*
> 即这两个"安静版"方法**不会刷新 last-used**，因此对 **LRU** 而言等于"这次访问不算数"；**对 LFU 而言 getQuiet 也不累加 hits**（按原文"for all the eviction policies"理解）。
> 内部批量加载/迁移数据时用 `putQuiet` 可以避免污染 LRU 顺序——这是它的设计目的。

> [!warning] 易错点：`get()` 时才判过期 → 缓存里常有已过期元素
> *When there is a get() or a getQuiet() on an element, it is checked for expiry. If expired, it is removed and null is returned.*
> 关键推论：**任何时刻缓存里通常都躺着一些已过期但还没被访问的元素**（惰性过期）。
> 所以 **"内存占用"必须按每个缓存的 max size 来估**，不能按"活跃元素数"估。

**`calculateInMemorySize()` 与 expiry thread（原文 Tip，两条都要记）：**

| 方法 | 说明 | 注意 |
|---|---|---|
| `calculateInMemorySize()` | 估算 memory store 的**字节大小**，返回缓存的**序列化后大小**（rough estimate） | **不要在生产用**——原文明确：*it is has a negative effect on performance*（对性能有负面影响） |

- **关于 expiry thread（过期线程）**：
  - 另一种清理过期元素的方式是起一个**过期线程**；
  - 这是一个 **trade-off（权衡）**：**更低的内存占用** ↔ **更短的加锁时间与更低的 CPU 占用**；
  - **Ehcache 的设计选择是后者**（*The design is in favor of the latter*）——即**默认不靠强过期线程换内存，宁可多占点内存换低锁竞争/低 CPU**；
  - 如果你更在意内存占用 → **直接把 tier 调小**（*simply reduce the tier size*），详见第 3 章。

> [!question] 自测
> 为什么 Ehcache 不做积极的过期扫描线程？因为积极扫描需要**加锁遍历**，会与业务 get/put 竞争锁，抬高延迟并吃 CPU；Ehcache 选择"惰性过期 + 有界容量 + 驱逐"，把内存成本交给容量配置去控制。

#### 2.3 Configuring Disk Store（p13）

- disk store 提供**线程安全的磁盘 spooling 能力**；
- 用途二选一：**额外存储** 或 **跨系统重启持久化数据**；
- 本节只讲**本地磁盘**用法；更多见第 5 章"Configuring Restartability and Persistence"（p33）。

**Serialization（序列化要求）：**

- **只有 Serializable 的数据才能放进 disk store**；
- 磁盘读写用 `ObjectInputStream` 与 **Java 序列化机制**；
- 任何**不可序列化**的数据溢出到磁盘时 → **被移除**并抛出 `NotSerializableException`。

> [!warning] 易错点：不可序列化 + 溢出 = 运行时异常
> 堆内能放不可序列化对象，但一旦溢出到磁盘就炸 `NotSerializableException`，且**元素已被移除**（数据丢失）。
> 排查口诀：*heap 能放 ≠ 能落盘*。开启 `<persistence strategy="localTempSwap"/>` 前，先确认所有 value 都 implements Serializable。

**序列化性能实测数据（原文给出，背下来）：**

| 被测对象 | 序列化耗时 | 序列化后大小 |
|---|---|---|
| 由**大型 Map of String arrays** 构成的 Java 对象 | **126 ms** | **349,225 bytes** |
| `byte[]` | **7 ms** | **310,232 bytes** |

> [!note] 核心结论
> 两者大小相近（349 KB vs 310 KB，差约 11%），但**耗时差 18 倍**（126ms vs 7ms）。
> 原文结论：**byte 数组的序列化快约 20 倍**（*Byte arrays are 20 times faster to serialize*），是提升 disk store 性能的更好选择。
> 工程含义：**缓存大对象时，直接缓存 `byte[]`（或已序列化的字节）比缓存复杂对象图快一个数量级。**

> [!info] 建议复习原书表格：序列化耗时对比（p14）
> 该表对比"复杂对象"与"字节数组"两组实测；核心结论是**序列化成本主要取决于对象图的复杂度，而不是字节数**——349KB 的对象要 126ms，310KB 的 byte[] 只要 7ms。

**Configuring the Disk Store（磁盘存储的配置规则）：**

| 规则 | 说明 |
|---|---|
| 粒度 | **per CacheManager**（一个 CacheManager 一份磁盘存储配置） |
| 缺省行为 | 若**一个或多个 cache 需要 disk store 但没配** → 使用**默认目录** + 打一条 **warning** 督促显式配置 |
| 可选性 | **配置 disk store 是可选的** |
| 全内存的好处 | 若所有 cache 只用内存 → 无需配 disk store：**配置更简单 + 线程更少**（*uses fewer threads*），且多 CacheManager 时**不必配多个磁盘路径** |

**两种磁盘存储选项：**

| 选项 | 类型 | 语义 |
|---|---|---|
| **`localTempSwap`** | Temporary store（临时） | memory store 满了就溢出到磁盘；**溢出数据不跨重启/故障存活**；节点重启时**磁盘上已有数据被清空**（设计上就不打算重载） |
| **`localRestartable`** | Persistent store（持久） | 为**所有内存数据**实现可重启存储；**任何重启后数据集自动从磁盘重新加载**回内存 |

- `localTempSwap` 的**数据文件命名**：启动时为每个 cache 创建一个名为 `"<cache_name>.data"` 的数据文件。
  > [!warning] 原文笔误（显式标注）
  > 原文写作 `"<cache_name> .data"` —— `<cache_name>` 与 `.data` 之间**有一个空格**，应为 `<cache_name>.data`。这是 PDF 排版断字导致的，按无空格理解。
- `localTempSwap` **未指定路径**时用默认路径；**与其他 CacheManager 冲突时默认路径会被自动解析（auto-resolved）**。
- `localRestartable` **必须显式指定且唯一的路径**（*a unique and explicitly specified path is required*）。

> [!note] 核心考点：两者唯一区别就是"重启后还要不要"
> - 只想**扩容**、不在乎重启丢失 → `localTempSwap`
> - 想**重启后热数据立刻回来**（避免**缓存冷启动**/**缓存击穿**）→ `localRestartable`，且**必须配唯一路径**

**The diskStore Configuration Element（`<diskStore>`）：**

```xml
<diskStore path="/path/to/store/data"/>
```

- `<diskStore>` 是 Ehcache 配置的**子元素**，只有**一个属性 `path`**；
- 合法值 = **合法的文件系统路径**，Unix 例如 `/home/application/cache`；
- 也接受以下**系统属性**（会被翻译/展开）：

| 系统属性 | 含义 |
|---|---|
| `user.home` | 用户 home 目录 |
| `user.dir` | 用户当前工作目录 |
| `java.io.tmpdir` | 默认临时文件路径（**failsafe 配置用的就是它**） |
| `ehcache.disk.store.dir` | 自定义系统属性，通常命令行指定，如 `java -Dehcache.disk.store.dir=/u01/myapp/diskdir` |

- **可以在系统属性下再指定子目录**，例如：`user.dir/one`。

**编程式设置磁盘路径：**

```java
DiskStoreConfiguration diskStoreConfiguration = new DiskStoreConfiguration(); 
diskStoreConfiguration.setPath("/my/path/dir"); 
// Already created a configuration object ... 
configuration.addDiskStore(diskStoreConfiguration); 
CacheManager mgr = new CacheManager(configuration);
```

> [!warning] 易错点：磁盘路径不可热改
> *A CacheManager's disk store path cannot be changed once it is set in configuration. If the disk store path is changed, the CacheManager must be recycled for the new path to take effect.*
> 即：改 `diskStore path` **必须回收（recycle，即 shutdown 后重建）CacheManager** 才生效。不能靠动态配置（1.3 的可动态修改清单里**没有** diskStore path）。

**Disk Store Expiry and Eviction（磁盘过期与驱逐）：**

| 机制 | 说明 |
|---|---|
| 过期清理 | 过期元素**最终**被驱逐以释放磁盘空间；同时从**内存中的元素索引**里移除 |
| 线程模型 | **每个 cache 一个线程**负责移除过期元素 |
| 间隔配置 | 可选属性 **`diskExpiryThreadIntervalSeconds`**，默认值 **120 秒** |

> [!warning] 易错点（原文 Important 级）
> *Setting diskExpiryThreadIntervalSeconds to a low value can cause excessive disk-store locking and high CPU utilization.*
> 把这个值**调小会导致过度的磁盘锁竞争与高 CPU 占用**。默认 **120 秒**是经过权衡的，不要为了"及时清理"调到个位数。

- **磁盘容量满时的驱逐算法**：若 cache 的 disk store **有大小限制**，超限后元素会被驱逐；**使用 LFU 算法，且不可配置、不可更改**（*It is not configurable or changeable*）。

> [!note] 核心考点：三层驱逐算法是"两套"
> | 层 | 驱逐算法 | 可否配置 |
> |---|---|---|
> | Memory store | LRU（默认）/ LFU / FIFO | ✅ 通过 `memoryStoreEvictionPolicy` |
> | Disk store | **LFU** | ❌ **写死，不可改** |
>
> 这是高频面试题点：**磁盘层永远用 LFU，你配的 `memoryStoreEvictionPolicy` 只管堆内。**

> [!note] localTempSwap 下的磁盘容量控制
> 用 **localTempSwap** 策略时，可以在 **Cache 级或 CacheManager 级**用 `maxEntriesLocalDisk` 或 `maxBytesLocalDisk` 控制磁盘层大小。

**Turning off Disk Stores（关闭磁盘存储）：**

1. 要关闭磁盘路径创建 → 在 `ehcache.xml` 里**把 `<diskStore>` 元素注释掉**；
2. 默认配置 `ehcache-failsafe.xml` **是**使用磁盘存储的；若想完全不用磁盘 → **提供自定义 `ehcache.xml`，其中 `<diskStore>` 被注释掉**。

> [!tip] 复习串联
> "注释掉 `<diskStore>`" 与前面"全内存可少用线程、不必配多路径"呼应：**纯堆内缓存 = 零磁盘线程、零序列化、零路径冲突**，代价是容量受限且重启即失。

---

### 3 Sizing Storage Tiers（p17）

> [!tip] 本章定位
> 第 2 章回答"数据放哪层"，本章回答"**每层放多少**"。
> 全章一个核心矛盾：**单独给每个 cache 定配额** vs **在 CacheManager 上建资源池（pool）统一分配**。
> 六个小节：sizing 属性全集 → 池化 vs 单缓存配额 → 五种配置示例 → pinning 与容量上限的冲突 → **size-of 引擎如何量出对象占多少字节** → 池耗尽时**选哪个 cache 来驱逐**（minimal eviction cost 算法）。

#### 3.1 The Sizing Attributes（p18）

- 调优 Ehcache **通常就是给各存储层定合适的大小**；可以用一组**简单的 sizing 属性**来给不同层定容；这些属性同时影响**内存**和**磁盘**资源。

**Sizing 属性总表（p18 表，重构）：**

| Tier | 属性 | 说明 | 能否在 CacheManager 层做池 |
|---|---|---|---|
| **Memory Store (Heap)** | `maxEntriesLocalHeap`<br>`maxBytesLocalHeap` | 单个数据集在本地堆内存里可用的**最大条数或字节数**；设在 CacheManager 层时（**仅 `maxBytesLocalHeap`**）表示该 CacheManager 下**所有数据集共享的池** | ✅ **仅 `maxBytesLocalHeap`** |
| **Off-heap Store** | `maxBytesLocalOffHeap` | 单个数据集在堆外内存可用的**最大字节数**；设在 CacheManager 层时作为池 | ✅（字节制） |
| **Disk Store** | `maxEntriesLocalDisk`<br>`maxBytesLocalDisk` | 单个数据集在本地磁盘可用的**最大条数或字节数**；设在 CacheManager 层时（**仅 `maxBytesLocalDisk`**）作为池 | ✅ **仅 `maxBytesLocalDisk`** |

> [!note] 核心考点：堆的 sizing **是必填的**
> 原文对 Memory Store 一行明确写：*This setting is required for every cache or at the CacheManager level.*
> 即**每个 cache 必须有一个堆的 size 配置**（自己配或在 CacheManager 层配池），否则抛 `InvalidConfigurationException`（见 3.2.1）。

> [!warning] 易错点：磁盘 sizing 只管"临时磁盘"
> 原文 Note：*these settings apply to temporary disk usage (localTempSwap); these settings do not apply to disk persistence.*
> 即 `maxEntriesLocalDisk` / `maxBytesLocalDisk` **只约束 localTempSwap（临时溢出）**，**对 disk persistence（localRestartable 持久化）无效**。
> 推论：**用 localRestartable 时磁盘大小不受这两个属性限制，只能靠外部监控磁盘空间**。

> [!warning] 易错点：堆外只能按字节，不能按条数
> Off-heap 只有 `maxBytesLocalOffHeap`，**没有** `maxEntriesLocalOffHeap`。
> 因为堆外存的是**序列化后的字节**，天然按字节计。

**单位与写法（p19）：**

| 属性类型 | 取值写法 | 示例 |
|---|---|---|
| entries/elements 数 | **整数** | `maxEntriesLocalHeap="10000"` |
| 内存大小（bytes） | **Java `-Xmx` 语法** 或 **百分比** | `"500k"`、`"200m"`、`"2g"`；百分比如 `"20%"` |

> [!warning] 易错点：百分比的适用条件
> *Percentages, however, can be used only in the case where a CacheManager-level pool has been configured.*
> **只有在 CacheManager 层已经配置了池的情况下，才能用百分比**——因为百分比是"占池的比例"。没有池时用 `20%` 是无意义的。

> [!info] 建议复习原书图表：Tiers and their effective sizing attributes（p19）
> 该图把三层存储与各自**生效的 sizing 属性**对应起来（heap 两条、off-heap 一条、disk 两条）；
> 核心结论是**只有"字节制"属性才能参与 CacheManager 层池化，"条数制"属性（maxEntries*）只能在单 cache 上独立配置**——这是理解 3.2 的关键。

#### 3.2 Pooling Resources Versus Sizing Individual Caches（p19）

**两种约束方式：**

| 方式 | 做法 |
|---|---|
| 单缓存约束 | 在**该 cache 自己的配置**里约束它在某一层的大小 |
| CacheManager 池化 | 在 **CacheManager 层**配置一个总量，约束其**所有 cache** 在该层的总大小 |

**分配规则（背）：**

1. **某层没有 CacheManager 级池** → 单个 cache 就占用其配置里声明的那一份；
2. **某层有 CacheManager 级池** → 单个 cache 从**池里**认领它声明的那一份；
3. 此时，**该层没有配 size 的 cache 平分池的剩余部分**（在显式声明的 cache 认领完之后）。

**原文算例（p19，必背）：**

> CacheManager 有 **8 个 cache**，堆池 **1 GB**；其中 **2 个 cache 各显式声明 200MB**，其余不声明。
> → 剩余 **600MB** 由其余 cache **均分**。

> [!warning] 易错点：池 + 条数制属性 = 不允许
> *caches must use bytes-based attributes to claim a portion of a pool; entries-based attributes such as maxEntriesLocal cannot be used with a pool*
> 想从池里"切一块"，**必须用字节制**（`maxBytesLocalHeap` 等）；`maxEntriesLocalHeap` 这类条数制**不能用来切池**。
> 原因：池是按字节管理的，条数无法换算成确定字节数。

**启动期校验（两条）：**

| 情形 | 行为 |
|---|---|
| 各 cache 声明的 size 之和 **超过** CacheManager 池（over-allocation） | 抛 **`InvalidConfigurationException`** |
| 各 cache 声明的 size **恰好等于** CacheManager 池 | **只打 warning**（不报错）；但**未声明 size 的 cache 将完全用不上该层**（没有剩余） |

> [!warning] 易错点：percentages 也不能加起来超过 100%
> 原文：*percentages should not add up to more than 100% of a single pool.* 超过即视为 over-allocation → 抛 `InvalidConfigurationException`。

##### 3.2.1 Memory Store (Heap)（p20）

| 规则 | 说明 |
|---|---|
| 必须给堆一个 size | **要么**在 CacheManager 层（`maxBytesLocalHeap`），**要么**在每个 cache 上（`maxBytesLocalHeap` 或 `maxEntriesLocalHeap`） |
| 不做会怎样 | 抛 **`InvalidConfigurationException`** |
| 池 + 单缓存可组合 | 配了池之后，单个 cache 仍可声明一个堆 size，用来**从池中认领指定份额** |
| 但…… | 这种情况下 cache 侧**必须用 `maxBytesLocalHeap`**（与 CacheManager 一致，同为字节制） |
| 总结论 | **无论如何，每个 cache 都必须有堆配置**——显式配置，或从 CacheManager 的池中取 |

> [!note] 核心考点（一句话）
> 堆是**唯一强制要求配置容量**的层；磁盘和堆外都可以完全不配（不配即不限/不用）。

##### 3.2.2 Local Disk Store（p20）

- 本地磁盘可作为数据层，用于**临时存储** 或 **磁盘持久化**，但**不能同时用于两者**（*but not both at once*）。

| 用途 | 配置方式 |
|---|---|
| 作为**临时层**（BigMemory 运行期溢出） | `persistenceStrategy="localTempSwap"` + 用 **`maxBytesLocalDisk`** 配置该层大小（详见第 2 章 p13 "Configuring Disk Store"） |
| 作为**持久化** | 详见第 5 章 p34 "Cache Persistence Implementation" |

> [!warning] 易错点：临时 vs 持久，二选一
> 同一个 cache 的磁盘**不能既是溢出区又是持久区**。想要"重启可恢复 + 有容量上限"在 2.x 里是**做不到**的（持久化层不受 maxBytes/maxEntries 约束，见 3.1 的 Note）。

#### 3.3 Sizing Examples（p20）

> [!note] 原文 Note（重要前提）
> *Some of the following examples include allocations for off-heap storage. Off-heap data storage (i.e., the off-heap tier) is only available with the Terracotta BigMemory products.*
> 下面示例中出现的**堆外（off-heap）分配只对 Terracotta BigMemory 商业产品有效**，开源版 Ehcache 不可用。

##### 3.3.1 Pooled Resources（p20）

```xml
<ehcache xmlns... 
        Name="CM1" 
        maxBytesLocalHeap="100M" 
        maxBytesLocalOffHeap="10G" 
        maxBytesLocalDisk="50G"> 
... 
<cache name="Cache1" ... </cache> 
<cache name="Cache2" ... </cache> 
<cache name="Cache3" ... </cache> 
</ehcache>
```

- CacheManager `CM1` 把三个池**在 3 个 cache 间均分**：每个 cache 各得 heap / off-heap / local disk 的 **1/3**。
- **CacheManager 层只能用字节分配**（*at the CacheManager level, resources can be allocated in bytes only*）。

##### 3.3.2 Explicitly Sizing Caches（p21）

```xml
<ehcache xmlns... 
        Name="CM1" 
        maxBytesLocalHeap="100M" 
        maxBytesLocalOffHeap="10G" 
        maxBytesLocalDisk="60G"> 
... 
<cache name="Cache1" ... 
        maxBytesLocalHeap="50M" 
        ... 
  </cache> 
<cache name="Cache2" ... 
       maxBytesLocalOffHeap="5G" 
       ... 
  </cache> 
<cache name="Cache3" ... </cache> 
</ehcache>
```

**分配结果（原文给出的精确数字，务必会算）：**

| Cache | 显式声明 | 实际得到 |
|---|---|---|
| Cache1 | heap 50M | heap **50Mb**（占 100Mb 池的一半）；其余两个 cache 平分剩余 heap |
| Cache2 | off-heap 5G | off-heap **5G**（占 10G 池的一半）；其余平分剩余 |
| Cache3 | 无 | heap **25Mb**、off-heap **2.5Gb**、disk **20Gb** |

验算：heap (100-50)/2 = 25M ✅；off-heap (10-5)/2 = 2.5G ✅；disk 60/3 = 20G ✅。

> [!note] 核心考点：认领 ≠ 必须占满
> *Caches that reserve a portion of a pool are not required to use that portion.*
> Cache1 认领了 heap 的 50Mb，但**实际可以有 0 ~ 50Mb 任意数量的数据**——这是**预留额度（reservation）**，不是预分配内存。
> 好处：Cache1 不会被 Cache2/Cache3 挤掉；代价：Cache2/Cache3 最多只能分到剩余部分。

> [!warning] 易错点：切池必须用与池相同的属性
> *Cache1, for example, cannot use maxEntriesLocalHeap to reserve a portion of the pool.*
> 池是 `maxBytesLocalHeap` 建的 → cache 侧切分也**必须**用 `maxBytesLocalHeap`，不能用 `maxEntriesLocalHeap`。

##### 3.3.3 Mixed Sizing Configurations（p21）

```xml
<ehcache xmlns... 
        Name="CM2" 
        maxBytesLocalHeap="100M"> 
... 
<cache name="Cache4" ... 
        maxBytesLocalHeap="50M" 
        maxEntriesLocalDisk="100000" 
        ... 
  </cache> 
<cache name="Cache5" ... 
       maxBytesLocalOffHeap="10G" 
       ... 
  </cache> 
<cache name="Cache6" ... </cache> 
</ehcache>
```

- CacheManager `CM2` **只建了一个池（local heap）**，所以它的 cache 都在堆上且受该池约束；
- **但没被池化的资源，仍可在 cache 配置里自由分配**：
  - `Cache4` 用 `maxEntriesLocalDisk="100000"` 给自己分配磁盘（磁盘没池 → 用条数制完全没问题）；
  - `Cache5` 用 `maxBytesLocalOffHeap="10G"` 分配堆外；
  - `Cache6` 只得到 heap **25Mb**。

> [!note] 核心结论：池化是**按层（per-tier）独立**的
> 堆池化 ≠ 磁盘池化。某一层没池 → 该层退回"各 cache 自己声明"模式，且**条数制/字节制随你选**。

##### 3.3.4 Using Percents（p22）

```xml
<ehcache xmlns... 
        Name="CM1" 
        maxBytesLocalHeap="1G" 
        maxBytesLocalOffHeap="10G" 
        maxBytesLocalDisk="50G"> 
... 
<!-- Cache1 gets 400Mb of heap, 2.5Gb of off-heap, and 5Gb of disk. --> 
<cache name="Cache1" ... 
maxBytesLocalHeap="40%"> 
</cache> 
<!-- Cache2 gets 300Mb of heap, 5Gb of off-heap, and 5Gb of disk. --> 
<cache name="Cache2" ... 
maxBytesLocalOffHeap="50%"> 
</cache> 
<!-- Cache2 gets 300Mb of heap, 2.5Gb of off-heap, and 40Gb of disk. --> 
<cache name="Cache3" ... 
maxBytesLocalDisk="80%"> 
</cache> 
</ehcache>
```

| Cache | 声明 | heap（池 1G） | off-heap（池 10G） | disk（池 50G） |
|---|---|---|---|---|
| Cache1 | heap `40%` | **400Mb** | 2.5Gb（剩余 7.5G 两家平分…见下） | 5Gb |
| Cache2 | off-heap `50%` | 300Mb | **5Gb** | 5Gb |
| Cache3 | disk `80%` | 300Mb | 2.5Gb | **40Gb** |

> [!warning] 原文笔误（显式标注）
> 第三个 XML 注释写的是 `<!-- Cache2 gets ... -->`，但按上下文应为 **Cache3**（上一行才是 Cache2，且 80% disk = 40Gb 对应的是 Cache3）。原文注释标签串行，属**原文笔误**；数值本身（300Mb / 2.5Gb / 40Gb）与 80% 相符，按 Cache3 理解。

**百分比的两级含义（原文 Note，必背）：**

- CacheManager 的 `maxBytesLocalHeap` **可以用总 JVM 堆的百分比**；
- 于是形成两级：**CacheManager 百分比 = 占总 JVM 堆的比例；Cache 百分比 = 占该 CacheManager 池的比例**。

> [!note] 核心考点：百分比是"相对池"而不是"相对 JVM"
> `maxBytesLocalDisk="80%"` 指的是**占 CacheManager 磁盘池的 80%**（50G × 80% = 40G），**不是占整个磁盘的 80%**。

##### 3.3.5 Sizing Without a Pool（p22）

```xml
<ehcache xmlns... 
        Name="CM3" 
       ... > 
... 
<cache name="Cache7" ... 
        maxBytesLocalHeap="50M" 
        maxEntriesLocalDisk="100000" 
        ... 
  </cache> 
<cache name="Cache8" ... 
       maxEntriesLocalHeap="1000" 
       maxBytesLocalOffHeap="10G" 
       ... 
  </cache> 
<cache name="Cache9" ... 
       maxBytesLocalHeap="50M" 
... 
</cache> 
</ehcache>
```

- CacheManager `CM3` **不池化任何资源**；
- 各 cache 按需自行配置；
- **但每个 cache 都必须为 local heap 声明一个值** —— 因为没有堆池，所以**必须显式（cache 配置）或隐式（CacheManager 配置）给出堆分配**；
- 注意 `Cache8` 用的是 **`maxEntriesLocalHeap="1000"`**（条数制）——**没有池时才允许**。

> [!note] 五种配置模式一句话总结
> | 模式 | 何时用 |
> |---|---|
> | Pooled Resources | 想让所有 cache 均分，配置最省事 |
> | Explicitly Sizing | 想给关键 cache 保底份额 |
> | Mixed Sizing | 只想池化某几层，其他层各自配 |
> | Using Percents | 想按比例分配，且池大小可能随环境变化 |
> | Sizing Without a Pool | 完全按 cache 独立管理，可用条数制 |

#### 3.4 Pinning and Size Limitations（p23）

- **Pinned caches 可以越过** cache 配置里 sizing 属性设下的限制，**潜在地导致 `OutOfMemoryError`**；
- 原因：**pinning 阻止了缓存条目 flush（下沉）到更低层**，于是数据只能堆在上层不断累积；
- 详见 4.3 "Pinning Data"（p29）。

> [!warning] 易错点：pinning 与 sizing 是**对抗关系**
> `maxEntriesLocalHeap` 这类限制之所以能生效，靠的就是"满了就把元素下沉/驱逐"；一旦 pinning 禁止下沉，**容量限制就形同虚设** → 堆被撑爆。
> 判断口诀：**pinned 的 cache，其大小必须由"数据量本身"保证，而不是由配置属性保证。**

#### 3.5 Built-In Sizing Computation and Enforcement（p23）

- Ehcache **内部机制**负责**跟踪数据元素的大小**并**强制执行** CacheManager sizing pools 设定的限额。

##### 3.5.1 Sizing of Elements（p23）

- 放进**内存受限缓存**的元素，其内存大小**会被测量**。

**测量范围（精确定义）：**

| 被测对象 | 说明 |
|---|---|
| 整个 `Element` 实例 | 包括 **key 和 value** |
| 内部数据结构的开销 | 把该实例加进内部数据结构所需的内存足迹（memory footprint）也算进去 |

- **key 与 value 按对象图（object graph）测量**：**每一条引用都会被跟踪（follow），被引用的对象也一并测量，递归进行**。

> [!warning] 易错点：共享引用会被重复计算 → 高估
> *Shared references will be measured by each class that references it. This will result in an overstatement. Shared references should therefore be ignored.*
> 同一个共享对象被 N 个缓存条目引用 → 被算 N 次 → **size 被高估** → 缓存"看起来满了"，实际远没到。
> 对策：把共享引用标记为忽略（见 3.5.2）。

##### 3.5.2 Ignoring for Size Calculations（p23）

**用什么忽略：`@IgnoreSizeOf` 注解。** 可声明在三个层级：

| 声明位置 | 效果 |
|---|---|
| **类** 上 | 该类的实例不计入 size |
| **字段** 上 | 该字段不计入 size |
| **包** 上（`package-info.java`） | 整个包不计入 size |

- **也可以用一个文件**列出要忽略的**类、字段、包的完全限定名**。

> [!warning] 易错点：`@IgnoreSizeOf` **不可继承**
> *This annotation is not inherited, and must be added to any subclasses that should also be excluded from sizing.*
> 父类标了注解，**子类不会自动生效**，必须**逐个子类再加一次**。这是最容易漏的一条。

**示例 1：忽略整个 `Dog` 类**

```java
@IgnoreSizeOf 
public class Dog { 
  private Gender gender; 
  private String name; 
}
```

**示例 2：忽略 `MyCacheEntry` 的 `sharedInstance` 字段**

```java
public class MyCacheEntry { 
  @IgnoreSizeOf 
  private final SharedClass sharedInstance; 
    ... 
}
```

**示例 3：忽略整个包（`com.pany.ignore` 包的 `package-info.java`）**

```java
@IgnoreSizeOf 
package com.pany.ignore; 
import net.sf.ehcache.pool.sizeof.filter.IgnoreSizeOf;
```

**示例 4：外部文件 + 系统属性（原样保留，含注释）**

```properties
# That field references a common graph between all cached entries 
com.pany.domain.cache.MyCacheEntry.sharedInstance 
# This will ignore all instances of that type 
com.pany.domain.SharedState 
# This ignores a package 
com.pany.example
```

- 启用方式：用系统属性 **`net.sf.ehcache.sizeof.filter`** 指向该文件。

| 文件中一行写什么 | 效果 |
|---|---|
| `类.字段` 全限定名 | 忽略**该字段** |
| 类名 | 忽略**该类型的所有实例** |
| 包名 | 忽略**该包** |

> [!note] 核心考点：两种忽略机制的分工
> - **注解**：侵入式，要改业务代码；适合自己的领域类；
> - **外部文件 + `net.sf.ehcache.sizeof.filter`**：**零侵入**，适合第三方类 / 无法改源码的共享对象（如 Spring 上下文引用、日志对象）。

> [!warning] 易错点：size 测量只管**堆内**
> *these measurements and configurations apply only to on-heap storage. Once Elements are moved to disk, they are serialized as byte arrays. The serialized size is then used as the basis for measurement.*
> 一旦元素落到磁盘，就按**序列化后的字节数组大小**计量，对象图遍历那套**不再适用**。

##### 3.5.3 Configuration for Limiting the Traversed Object Graph（p24）

- 上面说过：sizing 需要**遍历对象图**，这个过程可以用注解限定；也可以在 **CacheManager 级**和 **cache 级**控制。

###### 3.5.3.1 Size-Of Limitation at the CacheManager Level（p24）

```xml
<sizeOfPolicy maxDepth="100" maxDepthExceededBehavior="abort"/>
```

| 属性 | 含义 | 默认值 |
|---|---|---|
| `maxDepth` | size-of 引擎在采取动作前**最多可以访问多少个相连对象**（图遍历深度上限） | **必填**（required） |
| `maxDepthExceededBehavior` | 超深度时的行为 | **`continue`** |

`maxDepthExceededBehavior` 两个取值：

| 取值 | 行为 |
|---|---|
| `"continue"`（**默认**） | 引擎**打一条 warning 并继续**测量；未指定该属性时即用此行为 |
| `"abort"` | 引擎**中止**测量、打 warning，并**把该缓存标记为"未正确跟踪内存使用"**；此时 **`Ehcache.hasAbortedSizeOf()` 返回 `true`** |

- `<sizeOfPolicy>` 可配在 **CacheManager 级**（直接放在 `<ehcache>` 下）或 **cache 级**（放在 `<cache>` / `<defaultCache>` 下）；
- **cache 级策略总是覆盖 CacheManager 级**（两者都配时）。

###### 3.5.3.2 Size-Of Limitation at the Cache level（p25）

- 把 `<sizeOfPolicy>` 作为**子元素**放进任意 `<cache>` 块，即可控制该 cache 堆内元素的 size-of 遍历深度；
- **该 cache 级设置覆盖 CacheManager 级设置**。

> [!tip] 实践建议
> 典型用法：CacheManager 级给一个保守的 `maxDepth`（如 100）+ `continue`；对**已知对象图很深**的那个 cache 单独配 `abort`，用 `hasAbortedSizeOf()` 做监控告警。

###### 3.5.3.3 Debugging of Size-Of Related Errors（p25）

出现疑似 size-of 引起的 warning/error（通常由**引擎遍历对象图**造成）时，两步打开详细日志：

1. 把系统属性 **`net.sf.ehcache.sizeof.verboseDebugLogging`** 设为 `true`；
2. 在你选用的 **SLF4J 实现**里，开启 **`net.sf.ehcache.pool.sizeof`** 的 debug 日志。

> [!note] 核心考点：三个 size-of 相关的名字要分清
> | 名字 | 类型 | 作用 |
> |---|---|---|
> | `@IgnoreSizeOf`（`net.sf.ehcache.pool.sizeof.filter.IgnoreSizeOf`） | 注解 | 声明忽略类/字段/包 |
> | `net.sf.ehcache.sizeof.filter` | 系统属性 | 指向忽略清单文件 |
> | `net.sf.ehcache.sizeof.verboseDebugLogging` | 系统属性 | 打开 size-of 详细日志 |

#### 3.6 Eviction When Using CacheManager-Level Storage（p25）

- 触发条件：**CacheManager 级存储池被耗尽（exhausted）**；
- 动作：**选出一个 cache**，在它上面执行驱逐以回收池空间；
- 该 cache 内部的驱逐**用它自己配置的驱逐算法**（LRU / LFU 等）；
- 而"**选哪个 cache**"由 **minimal eviction cost（最小驱逐代价）** 算法决定。

**代价定义（原文）：**

> `eviction-cost = mean-entry-size * drop-in-hit-rate`
>
> Eviction cost is defined as **从缓存中驱逐指定字节数后，单位时间内向底层 SOR（System of Record，如数据库）额外请求的字节数的增量**。

**推导（原文完整给出，用 LaTeX 重写）：**

命中分布建模为幂律（power-law）：

$$P(\text{hit } n\text{'th element}) \sim \frac{1}{n^{\alpha}}$$

连续极限下，总命中率正比于该分布函数在缓存元素上的积分；驱逐引起的命中率变化 = 从初始大小到最终大小的积分。假设驱逐量相对缓存总量很小：

$$\text{drop} \sim \text{access} \cdot \frac{1}{x^{\alpha}} \cdot \Delta(x)$$

其中 $\text{access}$ 为总访问率（hits + misses），$x$ 是缓存"填充水平"的无量纲度量。用**命中率/访问率**近似填充水平并代入：

$$\text{eviction-cost} = \text{mean-entry-size} \cdot \text{access} \cdot \frac{1}{(\text{hits}/\text{access})^{\alpha}} \cdot \left(\frac{\text{eviction}}{\text{byteSize}/(\text{hits}/\text{access})}\right)$$

化简（$\text{mean-entry-size} = \text{byteSize}/\text{countSize}$，记 $h=\text{hits}$、$A=\text{access}$）：

$$\text{eviction-cost} = \frac{\text{byteSize}}{\text{countSize}} \cdot \text{access} \cdot \frac{1}{(h/A)^{\alpha}} \cdot \frac{\text{eviction} \cdot \text{hits}}{\text{access} \cdot \text{byteSize}}$$

$$\text{eviction-cost} = \frac{\text{eviction} \cdot \text{hits}}{\text{countSize} \cdot (\text{hits}/\text{access})^{\alpha}}$$

去掉对所有 cache 都相同的公因子 `eviction`，最终**选择使下式最小的 cache**：

$$\text{eviction-cost} = \frac{(\text{hits} / \text{countSize})}{(\text{hits}/\text{access})^{\alpha}}$$

**零命中率的特例（重要）：**

> *When a cache has a zero hit-rate (it is in a pure loading phase), we deviate from this algorithm and allow the cache to occupy 1/nth of the pool space, where "n" is the number of caches using the pool. Once the cache starts to be accessed, we re-adjust to match the actual usage pattern of that cache.*

- 命中率为 0（**纯加载阶段**，还没人读到）时，**不走上述算法**，而是允许该 cache 占用池的 **$1/n$**（$n$ = 使用该池的 cache 数）；
- 一旦开始被访问，就**重新调整**为按实际使用模式分配。

> [!note] 核心考点：minimal eviction cost 的直觉
> 分子 $\text{hits}/\text{countSize}$ = **每条元素的平均命中数**（驱逐一条损失多少命中）；
> 分母 $(\text{hits}/\text{access})^{\alpha}$ = **命中率的热度加权**；
> 结论：**驱逐"命中率低、元素又大"的 cache 最划算**；反之，命中率高且元素小的 cache 最"不该动"。
> 这本质上是**全局命中率最大化**的贪心策略，配合 **缓存命中率** 一起理解。

> [!warning] 易错点：这个算法只在**池模式**下生效
> 每个 cache 独立配额（无池）时，各自用自己的 `memoryStoreEvictionPolicy` 独立驱逐，**不存在"跨 cache 选一个来驱逐"**。minimal eviction cost 是**池化专属**行为。

---

### 4 Managing Data Life（p27）

> [!tip] 本章定位
> 讲元素在缓存里的**一生**：它什么时候被下沉（flush）、什么时候被上浮（fault）、什么时候被驱逐（eviction）、什么时候过期（expiration）、什么时候被钉死（pinning）。
> 五个小节：**五个术语定义** → **过期属性怎么配** → **pinning** → **配置如何决定 flush/eviction 行为** → **与外部数据源（SOR）保持新鲜度的三种策略**。

#### 4.1 Configuration Options that Affect Data Life（p28）

- 本节主题：管理**各存储层内数据的生命周期**，包括 **Automatic Resource Control（ARC）** 的 pinning 特性。

**五个动作/状态（必背定义表）：**

| 术语 | 中文 | 定义 | 关键区别 |
|---|---|---|---|
| **Flush** | 下沉/刷出 | **把条目移动到更低的一层**（move an entry to a lower tier）；用于**释放资源但数据仍留在 Ehcache 里** | 数据**没丢**，只是换层 |
| **Fault** | 上浮/缺页调入 | **把条目从较低层复制到较高层**；发生在"更高层需要该数据但它不在那里"时；**上浮后不会从低层删除** | 是**复制**不是移动，低层仍有副本 |
| **Eviction** | 驱逐 | **把条目从 Ehcache 中移除**；条目被**删除**，只能从外部数据源重新加载；目的是释放资源 | 数据**没了** |
| **Expiration** | 过期（状态） | 基于 **TTL 与 TTI** 设置的一种**状态**；为保性能，**过期条目可能不会被立即 flush 或 evict** | 是**状态**，不立即触发动作 |
| **Pinning** | 钉住 | **把数据无限期地保留在内存中** | 禁止下沉/驱逐 |

```mermaid
flowchart LR
    SOR[(SOR 数据库)] -->|加载| H[Heap 高层]
    H -->|Flush 下沉| L[Disk 低层]
    L -->|Fault 上浮 复制| H
    H -->|Eviction 删除| X((移除))
    L -->|Eviction 删除| X
    H -.Expiration 状态标记.-> X
    P[Pinning] -.禁止下沉.-> H
```

> [!warning] 易错点：Flush 与 Eviction 的本质区别
> 两者都"腾空间"，但 **Flush 后数据还在 Ehcache（只是变慢），Eviction 后数据没了（要回源）**。
> 判断标准：**是否需要回源（reload from an outside source）**。

> [!note] 核心考点：Expiration 是"惰性状态"
> *To maintain performance, expired entries may not be immediately flushed or evicted.*
> 过期**不等于**立即被移除（呼应 2.2 里"get 时才检查过期"）。所以**过期配置主要是为了在驱逐时"过期元素优先被移除"**，而不是为了精确控内存。

#### 4.2 Setting Expiration（p28）

- 条目**基于可配置参数过期**；
- **驱逐发生时，过期元素最先被移除**（*When eviction occurs, expired elements are the first to be removed*）；
- 一个**有效的过期配置**对"优化堆等资源使用、维持整体性能"至关重要。

**四个相关属性（p28-29）：**

| 属性 | 定义 | 默认值 |
|---|---|---|
| `timeToIdleSeconds` | 元素**未被访问**可存在的最大秒数；到限即过期，不再从 Ehcache 返回 | **0** = 不做 TTI 驱逐（无限寿命） |
| `timeToLiveSeconds` | 元素**无论是否被使用**可存在的最大秒数；到限即过期 | **0** = 不做 TTL 驱逐（无限寿命） |
| `maxEntriesLocalDisk` | 磁盘层允许的**元素总数上限**；超出则驱逐以回到目标 | **0** = 不驱逐（**允许无限大小**） |
| `eternal` | 若缓存的 eternal 标志置位，**覆盖任何已设置的有限 TTI/TTL 值** | — |

> [!warning] 易错点：`maxEntriesLocalDisk="0"` 会把磁盘撑爆
> 原文：*A setting of 0 means that no eviction of the cache's entries takes place, and consequently can cause the node to run out of disk space.*
> 这是**唯一一个原文明确点名灾难后果的默认值**：磁盘条数上限默认 0 = **不限**，节点可能**磁盘耗尽**。
> 用 `localTempSwap` 时**一定要显式设** `maxEntriesLocalDisk` 或 `maxBytesLocalDisk`。

> [!note] 核心考点：eternal 的粒度是"两级"
> *Individual cache elements may also be set to eternal.*
> - **缓存级**：`<cache eternal="true">`
> - **元素级**：单个 `Element` 也能设为 eternal
>
> 但无论哪级：**eternal 元素/缓存不会过期，但仍可能被驱逐**（*they may be evicted*）。
> 即 **eternal 只免疫"过期"，不免疫"容量驱逐"**。

> [!question] 自测
> `eternal="true"` 且 `maxEntriesLocalHeap="1000"`，放第 1001 个元素会怎样？
> → 没有过期可言，但**容量限制仍然生效**，会按 `memoryStoreEvictionPolicy` 驱逐一个元素。**不会**报错，也不会无限增长。

#### 4.3 Pinning Data（p29）

**为什么需要 pinning：**

- 没有 pinning 时：**过期条目可以被 flush 并最终被驱逐**；而且**即使没过期，只要触及资源限制，大多数元素也会被 flush/evict**。
- Pinning 提供**按 cache 粒度**的控制权，决定"该 cache 的数据能否被驱逐出 Ehcache"。

> [!warning] 易错点：pinning 的粒度是 **cache，不是 entry**
> *You cannot pin individual entries, only an entire cache.*
> **不能钉单个条目**——只能把**整个缓存**钉住。想"只钉几条热点"是做不到的（那是 **热点key** 场景，需要别的方案）。

##### 4.3.1 Configuring Pinning（p29）

- 用配置中的 **`<pinning>` 元素**钉住整个 cache；
- 该元素有**一个必需属性 `store`**，指定钉在哪里：

| `store` 取值 | 语义 | 驱逐行为 |
|---|---|---|
| **`inCache`** | 数据**钉在缓存里**（缓存在哪层就钉哪层），层的选择由**性能提升的效率算法**决定 | **未过期的条目永不被驱逐**（*Unexpired entries can never be evicted*） |
| **`localMemory`** | 数据**钉在 memory store** | **仅当该 store 超过配置大小时才驱逐** |

```xml
<!-- 钉在缓存（任意层） -->
<cache name="Cache1" ... > 
     <pinning store="inCache" /> 
</cache>
```

```xml
<!-- 只钉在堆内 -->
<cache name="Cache2" ... > 
     <pinning store="localMemory" /> 
</cache>
```

##### 4.3.2 Pinning and Cache Sizing（p29）

**两种 pinning 与容量配置的优先级完全相反（必背）：**

| pinning 类型 | 谁优先 | 后果 | 该不该配 size |
|---|---|---|---|
| **`inCache`** | **pinning > 配置的 cache size** | 未过期元素**不可驱逐**；该 cache **完全不参与驱逐** | **`maxEntriesInCache` 不应该配置** |
| **`localMemory`** | **配置的 cache size > pinning** | 用于**优化**：把数据留在堆里，**直到该层太满**；条目数超过配置大小时**仍会驱逐** | 应正常配置 |

```xml
<cache name="myCache" 
     maxEntriesLocalHeap="10000" 
     maxBytesLocalOffHeap="8g" 
     ... > 
    <pinning store="localMemory" /> 
</cache>
```

> 上例中 `maxEntriesLocalHeap` 与 `maxBytesLocalOffHeap` **覆盖（override）** 了 pinning 配置。
> （原文 Note：**堆外存储仅在 Terracotta BigMemory 产品中可用**。）

> [!warning] 易错点（原文 Important 级，Level 最高）
> *Potentially, pinned caches could grow to an unlimited size. Caches should never be pinned unless they are designed to hold a limited amount of data (such as reference data) or their usage and expiration characteristics are understood well enough to conclude that they cannot cause errors.*
> 翻译：**pinned cache 可能无上限增长**。**除非**该 cache 天生只装有限数据（如**参考数据 / 字典表**），或者你对它的使用与过期特征足够了解、确信不会出错，否则**绝不要 pin**。
> 危害回顾（3.4）：pinning 阻止 flush 到低层 → 撑爆上层 → **OutOfMemoryError**。

> [!note] 核心考点：两种 pinning 的选型
> - `inCache`：**强保证**（永不被驱逐），用于**必须常驻**的数据，代价是可能 OOM；
> - `localMemory`：**弱保证/优化**（优先留堆内，满了照常驱逐），用于**想减少 Fault 开销**的场景，安全得多。
>
> 生产上**优先 `localMemory`**，`inCache` 只给"总量确定可控"的参考数据。

##### 4.3.3 Scope of Pinning（p30）

> *Pinning achieved programmatically will not be persisted — after a restart the pinned entries are no longer pinned.*

- **编程方式实现的 pinning 不会被持久化** —— 重启后，被钉住的条目**不再被钉住**。

> [!warning] 易错点：编程式 vs 配置式 pinning 的持久性不同
> 原文**只说**编程式 pinning 不持久。言下之意：**XML 里配置的 `<pinning>` 重启后依然有效**（因为配置本身被重新加载）。
> 所以想要"重启后仍常驻"，必须写在 `ehcache.xml` 里，不能在代码里 `setPinned(true)`。

##### 4.3.4 Explicitly Removing Data from a Pinned Cache（p30）

| 目标 | 方法 |
|---|---|
| **解除该 cache 所有条目的 pinning** | **clear 该 cache** |
| 移除**特定条目** | `Cache.remove()` |
| **清空**缓存 | `Cache.removeAll()` |
| 移除**缓存本身** | `Cache.dispose()` 或 `CacheManager.removeCache()` —— 留在缓存里的数据也会在本地被移除 |

> [!warning] 易错点：移除缓存 ≠ 磁盘数据被清
> *However, that remaining data is not removed from disk (if localRestartable).*
> 用 `dispose()` / `removeCache()` 移除缓存时，**本地内存中**的数据被清了，但**磁盘上的数据不会被删除**（**当使用 `localRestartable` 时**）。
> 后果：下次以同名缓存启动，`localRestartable` 会把磁盘上的旧数据**重新加载回内存** —— 看起来像"幽灵数据复活"。
> 排查：删除缓存后若想彻底清干净，还要**手工删磁盘目录**下的 `.data` 文件。

#### 4.4 How Configuration Affects Element Flushing and Eviction（p30）

**示例配置：**

```xml
<cache name="myCache" 
      eternal="false" timeToIdleSeconds="3600" 
      timeToLiveSeconds="0" memoryStoreEvictionPolicy="LFU"> 
</cache>
```

**原文对该配置的三条解读：**

| # | 条件 | 行为 |
|---|---|---|
| 1 | 客户端访问一个**已空闲超过 1 小时**（`timeToIdleSeconds="3600"`）的条目 | 该元素**被驱逐**（evicted） |
| 2 | 条目**已过期但没被访问**，且**没有资源限制强制驱逐** | 该过期条目**留在原地**，直到**周期性 evictor** 把它移除 |
| 3 | 只要在 **60 分钟内至少被访问一次**，myCache 中的条目**可以永久存活** | 但**未过期的条目仍可能因其他限制被 flush**（见第 3 章 Sizing） |

> [!warning] 原文笔误（显式标注，不要被误导）
> 第 3 条原文写作：*"...can live forever if accessed at least once per 60 minutes **(timeToLiveSeconds)**"*
> 但该示例里 **`timeToLiveSeconds="0"`**（= 无限），**`timeToIdleSeconds=3600`** 才是"60 分钟"的来源。
> 所以括号里**应为 `timeToIdleSeconds`**，原文标注错误。理解时按"每 60 分钟至少访问一次 → 永不过期（因为 TTI 不断被刷新，而 TTL=0 无限）"即可。

> [!note] 核心考点：把三条串起来 = Ehcache 过期的完整心智模型
> 1. **读时判过期**（get/getQuiet）→ 过期就删并返回 null；
> 2. **不读就不判** → 过期条目能长期滞留（第 2 条）；
> 3. **资源压力才是真正的清理驱动力** → 驱逐时**过期元素优先**；
> 4. **周期性 evictor**（磁盘上是 `diskExpiryThreadIntervalSeconds`，默认 120s）兜底清理。
>
> 一句话：**Ehcache 的过期是"惰性 + 压力驱动 + 周期兜底"，不是定时器精确删除。** 这与 [[Redis]] 的过期策略对比着记效果最好。

#### 4.5 Data Freshness and Expiration（p31）

**问题背景：**

- 数据库等 **SOR（System of Record）** 通常**不是为外部缓存而建的**，因此**默认没有任何机制**在数据被更新/修改时通知外部进程。

**三种保持同步的策略（必背对比表）：**

| 策略 | 做法 | 优点 | 缺点 / 注意 |
|---|---|---|---|
| **1. Data Expiration** | 用 Ehcache 自带的驱逐算法 + `timeToIdleSeconds` / `timeToLiveSeconds`，强制元素在缓存中的最长存活时间，从而**强制从数据库/SOR 重新加载** | **最简单直接**；对同步**控制力最强**；**不需要任何外部系统配合** | 要在"新鲜度"和"数据库负载"之间权衡 |
| **2. Message Bus** | 用一个应用**统一做所有数据库更新**；更新时往**消息队列**发一条带**更新项 key** 的消息；所有应用实例**订阅该消息总线**，收到后同步本地副本（例如**失效（invalidate）**对应缓存条目） | 可做到准实时失效 | 要求**所有更新必须经由这个特殊应用**，侵入业务架构 |
| **3. Triggers** | 用**数据库触发器**执行代码，把消息发布到消息总线（效果类似方案 2） | **不要求更新必须走特定应用**（任意途径改库都能触发） | **不是所有数据库的触发器都支持完整执行环境**；而且在触发器里做**发布消息这类重操作通常是不明智的** |

> [!note] 核心考点：推荐默认走 Data Expiration
> *The Data Expiration method is the simplest and most straightforward. It gives you the most control over the data synchronization, and doesn't require cooperation from any external systems.*
> 做法就是：**设一个过期策略，让 Ehcache 把数据过期掉，后续的新读取会重新填充并重新同步缓存。**

**最重要的权衡（原文强调）：**

> *The most important consideration when using the expiration method is balancing data freshness with database load. The shorter you make the expiration settings - meaning the more "fresh" you try to make the data - the more load you will place on the database.*

- 过期时间**越短 → 越新鲜 → 数据库压力越大**；
- 建议：**试几组数字，看应用实际产生多少负载**；
- 关键量化结论：***即使是 5 分钟或 10 分钟这种"适度短"的值，也能带来显著的负载下降（significant load reductions）***。

> [!tip] 数值直觉（原文给的锚点）
> 不必把 TTL 设到秒级去追新鲜度：**5~10 分钟**的 TTL 已经能拿到大部分收益。把 TTL 从 10 分钟压到 10 秒，收益增长有限但数据库压力可能翻几十倍。

> [!warning] 原文笔误（显式标注）
> 本页两处把属性写成 **`timetoLiveSeconds`**（`to` 的 t 小写），正确拼写为 **`timeToLiveSeconds`**。属原文排版笔误。
> 另：本节提到的 "Cache Eviction Algorithms"（Developer Guide）与 "Setting Expiration" 是**本文档外的交叉引用**，本笔记不展开。

> [!question] 自测：**缓存一致性** 三种方案的选型
> - 能接受分钟级延迟、想最小改动 → **Data Expiration**
> - 已有 MQ、能收敛写入口 → **Message Bus（Cache-Aside + 失效消息）**
> - 遗留系统写库入口散乱、DB 触发器能力够 → **Triggers**
>
> 注意：这三种都是**缓存与数据库一致性**的"最终一致"方案，Ehcache 本身**不提供强一致保证**。

---

### 5 Configuring Restartability and Persistence（p33）

> [!tip] 本章定位
> 讲"重启后数据还在不在"，也就是 **持久化**。
> 主线：`<persistence>` 子元素的 **`strategy`** 三选一（`localRestartable` / `localTempSwap` / `none`）与 **`synchronousWrites`** 二选一，外加**从 2.5 及更早版本升级时的兼容处理**。
> 一句话：**开源版只有"临时磁盘"，真正可重启的 Fast Restart 是商业版（BigMemory Go/Max）特性。**

#### 5.1 About Restartability and Persistence（p34）

- Ehcache 提供**用本地磁盘作为缓存存储层**的持久化；
- 虽然磁盘用法有多种选择，但**自 2.6 版起，推荐的持久化选项是 Fast Restart store**；
- Fast Restart store **仅在 BigMemory Go 和 BigMemory Max 中可用**；
- **开源版 Ehcache 只提供"有限版本"的持久化**（*Open-source Ehcache offers a limited version of persistence*）。

> [!warning] 核心事实（开源用户必须知道）
> 本章讲的大多数能力（Fast Restart、localRestartable 的完整形态）**开源版用不上**。
> 开源版能用的持久化基本只有 **localTempSwap（临时磁盘，重启即清）** 和 **none（纯内存）**，以及 2.5 遗留的 `overflowToDisk` + `diskPersistent` 组合。

**Fast Restart 特性是什么：**

- 提供**企业级崩溃恢复能力（crash resilience）**，可选"**始终在磁盘上保存缓存的完全一致的副本**"；
- 磁盘上的持久存储意味着：**无论计划内还是计划外关机**（*after any kind of shutdown — planned or unplanned*），下次应用启动时，**之前缓存的全部数据依然可用且能非常快地访问**。

**Fast Restart store 的三大优势（原文逐条）：**

| # | 优势 | 要点 |
|---|---|---|
| 1 | **崩溃后可存活，重启最快** | 崩溃后缓存数据**不必从数据源重新加载**，而是**从本地磁盘加载** → 应用重启后**立刻全速运行**；即使 **TB 级数据**的恢复也很快，**停机时间最小化** |
| 2 | **磁盘上始终有实时副本 → 真正的容错** | 即便用 BigMemory 在内存里放了 TB 级数据，**同步备份到磁盘相当于在应用/服务器节点本地放了一面热镜像（hot mirror）** |
| 3 | **本地磁盘上的一致副本带来业务可能性** | 例如按时间维度使用不同数据集、把数据集迁移到不同位置；可当作**简单的 KV 持久化机制（读性能快）**，也可当作**运行期读写都达到内存速度的运营存储（operational store）** |

> [!note] 核心考点：Fast Restart 解决的是 **缓存冷启动** 问题
> 传统缓存重启后是"空缓存" → 所有请求打到 DB → **缓存雪崩** / 慢查询风暴。
> Fast Restart 让缓存**重启即热**，把"从 DB 回源"换成"从本地磁盘加载"，这是它最有价值的卖点。

#### 5.2 Cache Persistence Implementation（p34）

**RestartStore：**

- Ehcache 有一个 **`RestartStore`**，提供快速重启能力与缓存持久化选项；
- `RestartStore` 实现的是**内存缓存的磁盘镜像（on-disk mirror of the in-memory cache）**；
- **任何重启之后**，最后在缓存中的数据会**自动从磁盘加载进 RestartStore**，再从那里供缓存使用。

**配置入口：`<persistence>` 子元素**

- 在 cache 配置中添加 **`<persistence>` 子元素**来配置数据持久化；
- 该子元素有**两个属性**：**`strategy`** 与 **`synchronousWrites`**。

##### 5.2.1 Strategy Options（p34）

| `strategy` 取值 | 语义 | 可用性 |
|---|---|---|
| **`"localRestartable"`** | **启用 RestartStore**，把**所有缓存条目**（堆内和/或堆外）**复制到磁盘**；提供快速重启能力 + **容错的磁盘持久化** | **仅 BigMemory Go**（BigMemory Go only） |
| **`"localTempSwap"`** | **启用临时本地磁盘使用**；为缓存运行期提供**额外的存储层**，但**该磁盘存储不被持久化**；**重启后磁盘层上的缓存数据被清空** | 通用 |
| **`"none"`** | **不把数据卸载（offload）到磁盘**；所有工作数据**只保存在内存中** | **默认模式**（*This is the default mode*） |

> [!warning] 易错点：默认策略是 `none`，不是 `localTempSwap`
> 第 2 章的 `ehcache-failsafe.xml` 里默认写的是 `<persistence strategy="localTempSwap"/>`，而本节明确说 **`"none"` 是默认模式**。
> 两者**并不矛盾但要分清语境**：**显式不写 `<persistence>` 时**按 `none`（纯内存）处理；**failsafe 兜底配置**则显式写了 `localTempSwap`。
> 复习时记住两条：**不配 = none；failsafe = localTempSwap。**

> [!note] 三个策略与第 2 章的对应关系
> | 第 2 章说法 | 第 5 章 `strategy` | 重启后 |
> |---|---|---|
> | Temporary store | `localTempSwap` | 磁盘数据**被清空** |
> | Persistent store | `localRestartable` | 数据**自动重载**回内存 |
> | （第 2 章未提） | `none` | 无磁盘 |

##### 5.2.2 Synchronous Writes Options（p35）

- 前置条件：**只有当 `strategy="localRestartable"` 时**，才能配置 `synchronousWrites` 属性。

| `synchronousWrites` | 语义 | 性能 | 崩溃后 |
|---|---|---|---|
| **`false`（默认）** | 磁盘上始终保存**最终一致（eventually consistent）**的数据记录；**在合适的时候才写盘**（*Writes to disk happen when efficient*），缓存操作**不等待磁盘写确认**就返回 | **更快** | 恢复到**上次同步时**的状态；**崩溃前最后 2-3 秒写入的数据可能丢失** |
| **`true`** | 磁盘上始终保存**完全一致（fully consistent）**的数据记录；数据变更**同步落盘**，**写盘完成后才返回调用方**（*The write to disk happens before a return to the caller*） | **更慢** | 恢复到**关机前完全一致**的状态，**提供完全的数据一致性** |

- **未指定时，`synchronousWrites` 默认为 `false`。**

> [!note] 核心考点：这是经典的 **持久化** 权衡
> `false` = **异步写、最终一致、快、可能丢 2-3 秒**；`true` = **同步写、强一致、慢、不丢**。
> 与数据库 `innodb_flush_log_at_trx_commit` 的 1/2 档、Redis AOF 的 `always/everysec` 是同一个权衡，横向对比记忆效果好。

> [!note] 事务缓存下的软锁（soft locks）
> *For transaction caching with synchronousWrites, soft locks are used to protect access. If there is a crash in the middle of a transaction, then upon recovery the soft locks are cleared on next access.*
> 即：事务型缓存 + 同步写时，用**软锁**保护访问；**事务中途崩溃** → 恢复后**在下次访问时清除这些软锁**（不会永久卡死）。

##### 5.2.3 DiskStore Path（p35）

- 磁盘文件目录由 Ehcache 配置的 **`<diskStore>` 子元素**指定；
- 对 **`localTempSwap`**：**若未指定 DiskStore 路径**，则使用**默认路径**；**与其他 CacheManager 冲突时默认路径会被自动解析（auto-resolved）**。

> [!warning] 易错点：本节**只说明了 localTempSwap 的路径缺省行为**
> 原文在 5.2.3 只讲了 `localTempSwap`。而 2.3（p15）明确说过 **`localRestartable` 需要唯一且显式指定的路径**。
> 两处合起来才是完整规则：**`localRestartable` 必须显式唯一路径；`localTempSwap` 可缺省并自动解析冲突。**

#### 5.3 Configuration Examples（p35）

> [!note] 原文范围说明
> 本节给出的是 **开源版 Ehcache 2.6 及以上**可用的磁盘用法配置。

##### 5.3.1 Temporary Disk Storage（p36）

```xml
<ehcache> 
  <diskStore path="/auto/default/path"/> 
  <cache> 
    <persistence strategy="localTempSwap"/> 
  </cache> 
</ehcache>
```

- `localTempSwap` 让缓存在运行期使用本地磁盘；磁盘存储是**临时的**，**重启后被清空**。
- 再次强调：可用 **`maxEntriesLocalDisk`** 或 **`maxBytesLocalDisk`**（**Cache 级或 CacheManager 级均可**）控制磁盘层大小。

##### 5.3.2 In-memory Only Cache（p36）

```xml
<cache> 
  <persistence strategy="none"/> 
</cache>
```

- `strategy="none"`：**所有缓存都留在内存**，**既不溢出到磁盘，也不在磁盘上持久化**。

##### 5.3.3 Programmatic Configuration Example（p36）

```java
Configuration cacheManagerConfig = new Configuration() 
    .diskStore(new DiskStoreConfiguration() 
    .path("/path/to/store/data")); 
CacheConfiguration cacheConfig = new CacheConfiguration() 
    .name("my-cache") 
    .maxBytesLocalHeap(16, MemoryUnit.MEGABYTES) 
     .persistence(new PersistenceConfiguration() 
          .strategy(Strategy.LOCALTEMPSWAP)); 
cacheManagerConfig.addCache(cacheConfig); 
CacheManager cacheManager = new CacheManager(cacheManagerConfig); 
Ehcache myCache = cacheManager.getEhcache("my-cache");
```

**要点拆解：**

| 代码 | 说明 |
|---|---|
| `.diskStore(new DiskStoreConfiguration().path("..."))` | CacheManager 级设置磁盘路径（对应 2.3 的 `<diskStore>`） |
| `.maxBytesLocalHeap(16, MemoryUnit.MEGABYTES)` | **字节制**堆容量，用枚举 `MemoryUnit` 表达单位（`16 MB`） |
| `.persistence(new PersistenceConfiguration().strategy(Strategy.LOCALTEMPSWAP))` | 对应 `<persistence strategy="localTempSwap"/>`；枚举常量写作 **`Strategy.LOCALTEMPSWAP`**（全大写） |
| `cacheManager.getEhcache("my-cache")` | 注意返回类型是 `Ehcache`（接口），不是 `Cache` |

#### 5.4 Compatibility with Previous Versions（p36）

##### 5.4.1 Comparison of Disk Usage Options（p36）

下表总结 **Ehcache 2.6 及更高版本** 与 **2.5 及更早版本** 的磁盘用法配置对应关系（原文表，重构）：

| 磁盘用法 | Ehcache 2.6（及更高） | Ehcache 2.5 及更早 |
|---|---|---|
| **Fast Restartability（with Strong Consistency）** | `persistence strategy="localRestartable"` + `synchronousWrites="true"` | **Not available（不可用）** |
| **Fast Restartability with Eventual Consistency** | `persistence strategy="localRestartable"` + `synchronousWrites="false"` **（Enterprise only，仅企业版）** | **Not available** |
| **Persistence for Clustered Caches（**分布式缓存** 持久化）** | `persistence strategy="distributed"` | *Remove or edit out any disk persistence configuration elements*（移除或改掉所有磁盘持久化配置元素） |
| **Non-Fault-Tolerant Persistence（非容错持久化）** | *Use one of the fault-tolerant options above\** （建议改用上面的容错选项） | `overflowToDisk="true"` + `diskPersistent="true"` ** |
| **Temporary Storage Tier（临时存储层）** | `persistence strategy="localTempSwap"` | `overflowToDisk="true"` + `diskPersistent="false"` |
| **In-memory Only（不用磁盘）** | `persistence strategy="none"` | （空） |

> [!note] 映射规律（一眼记住）
> **2.5 时代是两个布尔属性**（`overflowToDisk` + `diskPersistent`）；**2.6 起合并成一个 `strategy` 枚举**：
> - `overflowToDisk=true, diskPersistent=false` → **`localTempSwap`**
> - `overflowToDisk=true, diskPersistent=true` → **非容错持久化**（2.6 建议升级为 `localRestartable`）
> - 两者都 false → **`none`**

**脚注 \*（原文）：**

> *It is recommended to use one of the fault-tolerant options, however non-fault-tolerant persistence is still available. If `<persistence>` has not been specified, you can still use `overflowToDisk="true" diskPersistent="true"`.*
> 即：**推荐改用容错选项，但非容错持久化仍然可用**；只要**没有指定 `<persistence>`**，老的 `overflowToDisk="true" diskPersistent="true"` 依然有效。

**脚注 \*\*（原文，2.5 及更早的持久化语义）：**

- 单机 Ehcache 的磁盘持久化用 **`overflowToDisk`** 与 **`diskPersistent`** 两个属性配置；
- **两者都为 `true`** → 缓存数据**异步保存到磁盘**，可在**干净关机（clean shutdown）或计划性 flush** 之后恢复；
- **防损坏机制**：重启时会做**校验检查（checking measures）**，**一旦发现任何不一致 → 磁盘上存的那个缓存被清空**，必须**从数据源重新加载**。

> [!warning] 易错点：2.5 的持久化**不是崩溃安全**的
> 只能保证"**干净关机**或**计划性 flush**"后可恢复；**崩溃/强杀**后数据可能不一致 → **整个缓存被清空**重来。
> 这正是 2.6 引入 `localRestartable`（Fast Restart）要解决的问题。

##### 5.4.2 Upgrading from Ehcache 2.5 and Earlier（p37）

**强烈建议（原文 strongly recommended）的升级动作：**

1. 在 cache 配置中**添加 `<persistence>` 子元素**；
2. **删除、禁用或改掉**旧版本的磁盘持久化配置元素，包括：

| 需清理的旧元素/属性 |
|---|
| `overflowToDisk` |
| `diskPersistence` |
| `DiskStoreBootstrapCacheLoaderFactory` |

> [!warning] 易错点：新旧元素**不能共存**（原文 Note）
> *If any of the elements above are specified in the same configuration with either the `<persistence>` sub-element or the `<terracotta>` sub-element, it will cause an Invalid Configuration Exception.*
> 上面三个旧元素**只要与 `<persistence>` 或 `<terracotta>` 出现在同一份配置中**，就会抛 **`Invalid Configuration Exception`**。
> 这是升级时最常见的启动失败原因：**只加了 `<persistence>` 却忘了删旧的 `overflowToDisk`。**

> [!warning] 原文笔误（显式标注）
> 上表与本节正文里旧属性名写作 **`diskPersistence`**（末尾 `-ce`，名词形式），而 5.4.1 表格与脚注中写作 **`diskPersistent`**（形容词形式，即真实属性名）。
> 原文同一页两处拼写不一致；**真实 XML 属性名是 `diskPersistent`**，此处按原文照录并标注。

**但升级后"不强制"添加 `<persistence>`：**

- **并非必须**添加 `<persistence>` 子元素；
- 在 **Ehcache 2.6 或更高**版本中，只要**没有指定 `<persistence>` 子元素**，旧版本的磁盘持久化配置元素会**继续以相同功能可用**；
- 若要用磁盘持久化，**继续用 `overflowToDisk` 和 `diskPersistent` 属性**即可，详见 Ehcache 2.5 文档的 "Persistence" 章节。

> [!tip] 升级决策树
> ```
> 是否已在用 overflowToDisk/diskPersistent？
> ├── 否 → 直接加 <persistence strategy="..."/>（推荐 localTempSwap 或 none）
> └── 是 → 二选一（不能共存！）
>       ├── A：升级写法 → 删掉 overflowToDisk/diskPersistent/DiskStoreBootstrapCacheLoaderFactory，加 <persistence>
>       └── B：保持旧写法 → 不加 <persistence>，旧属性继续生效（但失去容错能力）
> ```

---

### 6 Configuring the Update Checker（p39）

> [!tip] 本章定位
> 最短的一章：**更新检查器（update checker）** 的用途与**两种关闭方式**。生产环境通常要关掉它（避免外网请求）。

#### 6.1 Configuring the Update Checker（p40）

**update checker 的两个用途：**

1. 检查你是否在使用**最新版本的 Ehcache**；
2. 收集**非识别性（non-identifying）的反馈**，统计**使用 Ehcache 的操作系统架构**。

**关闭方式（两种，任选其一）：**

| 方式 | 具体做法 |
|---|---|
| **系统属性** | `-Dnet.sf.ehcache.skipUpdateCheck=true` |
| **XML 属性** | 在 `ehcache.xml` 的**外层 `<ehcache>` 元素**上设置 **`updateCheck`** 属性 |

```xml
<ehcache xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"   
  xsi:noNamespaceSchemaLocation="ehcache.xsd"    
  updateCheck="false" 
  monitoring="autodetect" 
  dynamicConfig="true">
```

> [!warning] 原文笔误与矛盾（两处，显式标注）
> 1. **笔误**：原文写作 *"the outer **echace**> element"* —— 少了一个 `h`，应为 `<ehcache>` 元素。
> 2. **矛盾**：原文说 *"To disable the check, do one of the following... Set the updateCheck attribute... **This attribute is false, by default.**"*
>    —— 如果默认就是 `false`（已禁用），那"为了禁用而设为 false"这句话就自相矛盾。
>    按 Ehcache 实际行为，`updateCheck` **默认为 `true`**（会联网检查）。**此处以"原文存在矛盾"如实标注，不做调和**；生产环境的稳妥做法是**显式写 `updateCheck="false"` 并同时加 `-Dnet.sf.ehcache.skipUpdateCheck=true`**。

> [!note] 顺带记住样例里的另外两个 `<ehcache>` 属性
> 这段代码同时给出了外层 `<ehcache>` 元素的两个常用属性：
> | 属性 | 值 | 含义（据前文） |
> |---|---|---|
> | `monitoring` | `autodetect` | 监控模式自动探测（本章未展开说明；原文仅出现在示例中） |
> | `dynamicConfig` | `true` | 允许运行时动态改配置（见 1.3；设为 `false` 即全局禁用动态配置） |
>
> 另有 `xsi:noNamespaceSchemaLocation="ehcache.xsd"` —— 指向 schema（见 1.2 的 `ehcache.xsd`）。

> [!tip] 生产建议
> 容器化/内网部署时**务必关掉 update checker**：它会向外网发起请求，在**无外网**环境下可能造成**启动变慢或超时日志**。两道保险一起加最稳。

---

### 附录 A System Properties（p41）

> [!tip] 本章定位
> 原文把它标为 **A（附录）**，目录里排在 System Properties（p41）。内容只有两个**特殊系统属性**，但都很实用。
> 注意：前面章节还散落着另外几个系统属性，本附录一并汇总。

#### A.1 Special System Properties（p42）

| 系统属性 | 设为 `true` 的效果 | 命令行写法 |
|---|---|---|
| **`net.sf.ehcache.disabled`** | **禁用 Ehcache 缓存**：一旦禁用，**无法向缓存添加任何元素**，`put` 会被**静默丢弃**（*puts are silently discarded*） | `java -Dnet.sf.ehcache.disabled=true` |
| **`net.sf.ehcache.use.classic.lru`** | 当驱逐策略选 **LRU** 时，设为 true 可**改用旧的 `LruMemoryStore` 实现**；**为便于迁移（ease of migration）而提供** | `java -Dnet.sf.ehcache.use.classic.lru=true` |

> [!warning] 易错点：`net.sf.ehcache.disabled=true` 是**静默**丢弃
> *puts are silently discarded* —— **不报错、不告警**，`put()` 正常返回但数据没进去。
> 用途：**排查"是不是缓存导致的问题"时的一键开关**（关掉缓存看现象是否消失）；
> 风险：**千万别在生产误开**——所有缓存写入静默失效，压力全部打到数据库，而且**日志里看不出来**。

> [!note] 核心考点：classic LRU 是**迁移兼容开关**
> 新 LRU 实现与旧的 `LruMemoryStore` 行为有差异（并发/精度上的实现不同）。升级后若发现**驱逐行为变化导致命中率下降**，可用该属性**回退**到旧实现，作为过渡方案。

#### A.2 全文出现过的系统属性汇总（跨章归纳）

| 系统属性 | 出现章节 | 作用 |
|---|---|---|
| `ehcache.disk.store.dir` | 2.3（p15） | `<diskStore path>` 可用的自定义目录，命令行指定，如 `-Dehcache.disk.store.dir=/u01/myapp/diskdir` |
| `user.home` / `user.dir` / `java.io.tmpdir` | 2.3（p15） | `<diskStore path>` 可用的标准 JVM 系统属性（会被翻译展开） |
| `net.sf.ehcache.sizeof.filter` | 3.5.2（p24） | 指向"忽略 size 计算"的清单文件 |
| `net.sf.ehcache.sizeof.verboseDebugLogging` | 3.5.3.3（p25） | 设为 `true` 打开 size-of 详细日志 |
| `net.sf.ehcache.skipUpdateCheck` | 6.1（p40） | 设为 `true` 关闭更新检查 |
| `net.sf.ehcache.disabled` | A.1（p42） | 设为 `true` 全局禁用缓存（put 静默丢弃） |
| `net.sf.ehcache.use.classic.lru` | A.1（p42） | 设为 `true` 回退到旧 `LruMemoryStore` 实现 |

> [!info] 建议复习原书图表：目录后的章节页（p5 / p11 / p17 / p27 / p33 / p39 / p41）
> 每章首页都有一张"本章小节 + 页码"的导航块；核心结论是**本文档严格按"配置 → 层级 → 容量 → 生命周期 → 持久化 → 杂项"六段式递进**，复习时可按这七张导航块做**定位检索**。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. `ehcache.xml` 默认放在哪、叫什么名字、支持什么编码？**ehcache-1.6 前后**编码支持有何变化？
> 2. 为什么**一个 CacheManager 必须配一份独立的 XML**？Ehcache 发现冲突时的行为是什么（报错还是警告）？
> 3. `ehcache-failsafe.xml` 何时被加载？它里面的 8 个默认值分别是什么（`maxEntriesLocalHeap` / `TTI` / `TTL` / `maxEntriesLocalDisk` / `diskExpiryThreadIntervalSeconds` / `memoryStoreEvictionPolicy` / `diskStore path` / `persistence strategy`）？
> 4. `defaultCache` 是必需的吗？什么情况下**没有**它会导致报错？
> 5. 自 Ehcache 2.0 起哪些配置可以**运行时动态修改**？（至少说出 4 类）如何全局禁用动态配置？
> 6. `eternal="true"` 对 `timeToLive` / `timeToIdle` 的影响是什么？eternal 的元素还会被**驱逐**吗？
> 7. `copyOnRead` / `copyOnWrite` 默认值是什么？默认的 copy strategy 用什么实现？自定义 `CopyStrategy` 的**线程安全**要求是什么？
> 8. 三层存储（Memory / Off-heap / Disk）分别：容量来源？是否受 GC？能存什么类型的数据？
> 9. 堆内驱逐策略 **LRU / LFU / FIFO** 的判定依据各是什么？哪个是默认？`putQuiet()` / `getQuiet()` 对它们有什么影响？
> 10. **磁盘层**的驱逐算法是什么？能否配置？（提示：与堆内不同）
> 11. 原文给出的序列化实测：大型 Map of String arrays 与 `byte[]` 的**耗时与字节数**分别是多少？结论是什么？
> 12. `localTempSwap` 与 `localRestartable` 在数据文件命名、重启后行为、路径要求上有哪三点不同？
> 13. `<diskStore>` 有哪几种合法 path 值？`java.io.tmpdir` 与 `ehcache.disk.store.dir` 分别是什么？磁盘路径能否运行时修改？
> 14. `diskExpiryThreadIntervalSeconds` 默认值是多少？把它**调小**会有什么后果？
> 15. sizing 属性中，**哪几个能在 CacheManager 层做池化**？堆外为什么只有字节制没有条数制？磁盘 sizing 属性**不适用**于哪种场景？
> 16. 字节制大小用什么语法？百分比的使用**前提条件**是什么？
> 17. 8 个 cache 共享 1GB 堆池，2 个各声明 200MB，其余 6 个各得多少？`Cache1` 声明 `maxBytesLocalHeap="50M"` 但**实际只用了 10M**，剩下 40M 会被别人抢走吗？
> 18. 各 cache 声明**超过**池容量会怎样？**恰好等于**池容量会怎样？
> 19. `@IgnoreSizeOf` 可以标注在哪些位置？它**是否可继承**？共享引用为什么必须忽略？
> 20. `<sizeOfPolicy>` 的 `maxDepth`（是否必填）与 `maxDepthExceededBehavior` 两档（`continue` / `abort`）分别什么行为？`abort` 时哪个方法返回 `true`？cache 级与 CacheManager 级谁优先？
> 21. **Flush / Fault / Eviction / Expiration / Pinning** 五个术语的精确定义与区别（尤其 Flush 与 Eviction、Fault 与 Flush）。
> 22. `maxEntriesLocalDisk` 默认值 0 意味着什么？原文点名的后果是什么？
> 23. `<pinning store="inCache">` 与 `store="localMemory"` 在**与容量配置的优先级**上有何相反之处？哪种会 risk OOM？原文对"何时才能 pin"给出了什么忠告？
> 24. **编程式 pinning** 重启后还有效吗？`Cache.dispose()` / `removeCache()` 会删除**磁盘**上的数据吗？
> 25. `<persistence>` 的三个 `strategy` 取值分别是什么？**哪个是默认**？`localRestartable` 在哪类产品可用？
> 26. `synchronousWrites` 为 `false` / `true` 时的**一致性、性能、崩溃后数据丢失量**分别是多少？默认值？
> 27. 升级到 2.6+ 时，哪些旧元素**不能**与 `<persistence>` 或 `<terracotta>` 共存？后果是什么？
> 28. 关闭 update checker 的两种方式是什么？原文对 `updateCheck` 默认值的说法有什么**矛盾**？
> 29. `net.sf.ehcache.disabled=true` 的效果是什么？为什么它**危险**？
> 30. CacheManager 级**池耗尽**时，"选哪个 cache 驱逐"用的是什么算法？命中率为 0 的 cache 走什么特殊规则？

---

## 相关笔记

- **Ehcache**
- [[Ehcache_Operations_Guide]]（**JMX** 监控、**GC** 调优、CacheManager 关闭，本文档的姊妹篇）
- **缓存驱逐**
- **LRU**
- **LFU**
- **FIFO**
- **堆外内存**
- **堆内存**
- **Java序列化**
- **缓存生命周期**
- **缓存一致性**
- **缓存命中率**
- **缓存穿透**
- **缓存击穿**
- **缓存雪崩**
- **缓存冷启动**
- **分布式缓存**
- **持久化**
- **JMX**
- [[Redis]]（过期策略对比）


