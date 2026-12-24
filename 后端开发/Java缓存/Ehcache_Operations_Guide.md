---
title: Ehcache Operations Guide
source: "Ehcache_Operations_Guide.docx"
author: ""
tags:
  - 后端开发
  - Java
  - 缓存
  - Ehcache
  - 复习笔记
date: 2026-09-21
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 26049
---

# Ehcache Operations Guide

> [!abstract] 全文主线
> Ehcache 2.10.4（Innovation Release，2017-04）官方**运维指南**，不讲 API 用法，专讲生产运维四件事：**JVM 大堆下的 GC 调优**、**用 **JMX** 监控管理缓存**、**SLF4J 日志配置**、**CacheManager 的正确关闭**，外加**复制 [[缓存]] 的远程调试**。
> 读者读完应能在生产环境完成：大堆场景 GC 参数调优、用 **JConsole** 看 [[缓存]] 统计、按级别配日志、避免 dirty shutdown 损坏磁盘、用远程调试器排查 **RMI** **集群** 复制问题。

> [!note] 适用范围
> 文档明确：适用于 **Ehcache 2.10.4 及之后所有发布版本**。若使用 **Terracotta** 服务端集群，JMX 端口默认关闭，需手动开启（见第 2 章）。

---

### 1 Tuning Garbage Collection（p5）

> [!tip] 本章定位
> 大堆（>6 GB）场景下，**Ehcache** 长时间持有的缓存对象会给默认 **GC**（垃圾回收）带来压力。本章给出「如何发现 GC 问题」+「推荐 JVM 参数」两步法。

#### 1.1 About Garbage Collection and Ehcache（p6）

- Ehcache 应用普遍使用**大堆**：部分生产应用堆超过 **6 GB**，Ehcache 在此规模下表现良好。
- 痛点：大堆 / 长生命周期对象（缓存本质就是长驻对象）会**压垮默认 GC**。
- 根本解法（2.3+）：用 **BigMemory Go**——堆外（off-heap）内存存储产品，把数据放到堆外，缓解堆内 GC 压力（详见 BigMemory Go 文档）。

**Detecting Garbage Collection Problems（如何发现 GC 问题）**

- **Full GC 会暂停 JVM 所有线程**：暂停期间什么都不执行；若暂停超过几秒就会被业务感知。
- 最直观的发现方式：跑 `jstat` 持续观察。

```bash
jstat -gcutil <pid> 10 1000000
```

- 重点看 **Full GC Time（Full 垃圾回收时间）**：每次采样读数的「总时间差值」= 系统被暂停的时长。
- 判定标准：任何一次跳变超过**几秒**，在大多数应用上下文里都**不可接受**。

> [!warning] 易错点
> `jstat -gcutil <pid> 10 1000000` 中第三个参数 `1000000` 是**采样次数**（每 10ms 一次、共 100 万次 ≈ 持续约 2.78 小时），不是毫秒时长。真正的时间间隔是中间的 `10`（每 10 ms 采样一次）。别把这两个数字搞反。

#### 1.2 Tuning the Garbage Collector（p6）

**大堆 + 缓存场景的推荐 JVM 参数：**

```bash
java ... -XX:+DisableExplicitGC -XX:+UseConcMarkSweepGC \
-XX:NewSize=<1/4 of total heap size> -XX:SurvivorRatio=16
```

| 参数 | 作用 | 说明 |
|---|---|---|
| `-XX:+DisableExplicitGC` | 禁用 `System.gc()` | 比在代码里调 `System.gc()` 更好，避免应用主动触发 Full GC |
| `-XX:+UseConcMarkSweepGC` | 启用 **CMS 低停顿收集器** | 降低停顿，适合缓存长驻对象场景 |
| `-XX:NewSize=<堆的 1/4>` | 新生代大小 | 设为总堆的 1/4 |
| `-XX:SurvivorRatio=16` | Survivor 区比例 | eden : survivor = 16 : 1 |

> [!note] 核心考点
> 调优关键词是 **低停顿（low pause）**——用 CMS 收集器 + 禁止显式 GC，目标就是把 Full GC 的「停止一切」停顿压到业务无感。

---

### 2 Monitoring and Management Using JMX（p7）

> [!tip] 本章定位
> 用 **JMX** 把 **Ehcache** 的 [[缓存]] 指标暴露成标准 MBean，可用 **JConsole** 等工具监控管理。是生产可观测性的核心手段。

#### 2.1 About Using JMX（p8）

- **JMX** 提供一套**标准化方式**来"仪表化（instrument）"类并暴露给监控/管理基础设施。
- 相关实现在独立包 `net.sf.ehcache.management`：
  - 含 **MBeans** 与一个 **ManagementService**。
  - 故意拆成独立包 → **只有想用 JMX 时才需要引入 JMX 依赖**，**核心 Ehcache 包不泄漏 JMX 依赖**。
- 注册入口：`net.sf.ehcache.management.ManagementService.registerMBeans(...)` 静态方法，把选中的 MBean 注册到传入的 `MBeanServer`。
- 不想用 JMX 也能监控：直接用 `Cache` / `CacheStatistics` 上已有的 public 方法读统计。

> [!info] 建议复习原书图表：The Management package 架构图（p8）
> 该图展示 `management` 包的类结构（MBeans + ManagementService）如何挂载到核心 Cache/CacheManager 之上；核心结论是**监控能力通过独立包解耦，核心包零 JMX 依赖，按需启用**。

- 替代方案： standalone Ehcache 可用 **Terracotta Management Console（TMC）** 监控管理，TMC 已取代老的 Ehcache Monitor。

#### 2.2 MBeans（p9）

Ehcache 支持 **Standard MBeans**，提供以下四类 MBean：

| MBean | 说明 |
|---|---|
| `CacheManager` | 缓存管理器 MBean，可遍历到其下所有 `Cache` MBean |
| `Cache` | 单个缓存 MBean，可遍历到自己的 `CacheConfiguration` 与 `CacheStatistics` MBean |
| `CacheConfiguration` | 缓存配置 MBean |
| `CacheStatistics` | 缓存统计 MBean |

- 所有 MBean 属性对**本地** `MBeanServer` 可见。
- 层级关系：`CacheManager` →（遍历）→ `Cache` →（遍历）→ `CacheConfiguration` / `CacheStatistics`。

#### 2.3 JMX Remoting（p9）

- Remote API 允许**远程** JMX Agent 通过 `MBeanServerConnection` 连到 `MBeanServer`。
- 远程**只能看到 Serializable 属性**。

| 远程可见 | 远程不可见（非 Serializable） |
|---|---|
| Limited CacheManager 属性 | CacheManager 本体（不可序列化） |
| Limited Cache 属性 | Cache 本体（不可序列化） |
| 全部 CacheConfiguration 属性 | — |
| 全部 CacheStatistics 属性 | — |

- 要访问全部属性（含非内置类型），需把 `ehcache.jar` 加入**远程** JMX 客户端的 classpath：

```bash
jconsole -J-Djava.class.path=ehcache.jar
```

> [!warning] 易错点
> `CacheManager` 和 `Cache` 这两个 MBean **本身不可序列化**，所以**远程监控无法访问它们**；远程能拿到的只有 `CacheConfiguration` 和 `CacheStatistics`。做远程监控时别指望能遍历到 CacheManager/Cache 本体。

#### 2.4 ObjectName Naming Scheme（p9）

四类 MBean 的 `ObjectName` 命名规则（JMX 里用这个名字定位 MBean）：

```text
CacheManager
"net.sf.ehcache:type=CacheManager,name=<CacheManager>"

Cache
"net.sf.ehcache:type=Cache,CacheManager=<cacheManagerName>,name=<cacheName>"

CacheConfiguration
"net.sf.ehcache:type=CacheConfiguration,CacheManager=<cacheManagerName>,name=<cacheName>"

CacheStatistics
"net.sf.ehcache:type=CacheStatistics,CacheManager=<cacheManagerName>,name=<cacheName>"
```

> [!note] 核心考点
> 命名格式固定为 `net.sf.ehcache:type=...,CacheManager=<管理器名>,name=<缓存名>`。在 **JConsole** / 远程 agent 里按此 ObjectName 精确找到目标 MBean。

#### 2.5 The Management Service（p10）

- `ManagementService` 是 JMX 注册的 **API 入口**，只提供一个方法 `registerMBeans`，用于启动某个 `CacheManager` 的 MBean 注册。
- 它本身是 `CacheManagerEventListener`：监听新增 / 销毁的 Cache，自动更新 `MBeanServer`。
- 生命周期：**注册的 MBean 一直保留到 CacheManager 关闭**，关闭时统一 deregister → 保证应用服务器里「部署/卸载」时行为正确。

```java
/**
 * 把选中的监控项注册到给定 CacheManager 对应的 MBeanServer。
 * 注册 CacheManager 可遍历到其他项，但需要编程遍历；
 * 其他选项提供离目标更近的入口，对 JConsole 之类更友好。
 * 注意：CacheManager 和 Cache 不可序列化 → 远程无法监控二者，
 *       而 CacheStatistics / CacheConfiguration 可以。
 * 最后，CacheManager 和 Cache 可执行管理操作。
 *
 * @param cacheManager 要监听的 CacheManager
 * @param mBeanServer  注册目标 MBeanServer
 * @param registerCacheManager      是否注册 CacheManager MBean
 * @param registerCaches           是否注册 Cache MBeans
 * @param registerCacheConfigurations 是否注册 CacheConfiguration MBeans
 * @param registerCacheStatistics  是否注册 CacheStatistics MBeans
 */
public static void registerMBeans(
   net.sf.ehcache.CacheManager cacheManager,
   MBeanServer mBeanServer,
   boolean registerCacheManager,
   boolean registerCaches,
   boolean registerCacheConfigurations,
   boolean registerCacheStatistics) throws CacheException {
```

> [!note] 核心考点
> `registerMBeans` 的 4 个 boolean 开关决定暴露哪些 MBean。开启监控后，**Cache 的增删会自动同步到 MBeanServer**；CacheManager 关闭时全部反注册。

#### 2.6 JConsole Example（p11）

把 `CacheStatistics` 注册进 JDK 平台 `MBeanServer`（与 **JConsole** 管理 agent 协同）：

```java
CacheManager manager = new CacheManager();
MBeanServer mBeanServer = ManagementFactory.getPlatformMBeanServer();
ManagementService.registerMBeans(manager, mBeanServer, false, false, false, true);
```

- 这里 4 个 boolean 只有最后一个 `registerCacheStatistics=true` → 仅注册 **CacheStatistics** MBean。
- 注册后即可在 **JConsole** 里看到 CacheStatistics MBean。

> [!info] 建议复习原书图表：JConsole 中 CacheStatistics MBean 截图（p12）
> 截图展示在 JConsole 的 MBeans 树里定位 `net.sf.ehcache:type=CacheStatistics,...` 并查看命中率、元素数等运行时指标；核心结论是**平台 MBeanServer + 仅开 statistics 即可零成本接入 JConsole 监控**。

#### 2.7 Performance Considerations（p12）

- 收集 [[缓存]] 统计**并非零开销**，但统计 API 会**随使用自动开关**：用得少 → 开销小；用得多 → 开销大。
- **Statistics 默认是关闭的（off by default）**。

> [!warning] 易错点
> 统计默认关闭！不显式开启 `registerCacheStatistics` / 不调用统计相关方法，就**拿不到任何统计数据**。生产环境若要看指标，必须主动开启。

---

### 3 Logging（p13）

> [!tip] 本章定位
> **Ehcache** 1.7.1 起用 **SLF4J** 门面，日志实现部署时再选。本章讲怎么接具体实现 + 推荐的日志级别。

#### 3.1 SLFJ Logging（p14）

- 自 **1.7.1** 起，**Ehcache** 使用 **SLF4J** 日志门面，可插入自己的日志框架。
- SLF4J 要求**部署时**选定一个具体日志实现。两种接入方式：Maven 或下载包（download kit）。

**Concrete Logging Implementation use in Maven（Maven 接入）**

在 POM 里任选其一加依赖（版本 `1.5.8`）：

```xml
<dependency>
    <groupId>org.slf4j</groupId>
    <artifactId>slf4j-jdk14</artifactId>
    <version>1.5.8</version>
</dependency>
<dependency>
    <groupId>org.slf4j</groupId>
    <artifactId>slf4j-log4j12</artifactId>
    <version>1.5.8</version>
</dependency>
<dependency>
    <groupId>org.slf4j</groupId>
    <artifactId>slf4j-simple</artifactId>
    <version>1.5.8</version>
</dependency>
```

|  artifactId | 对应实现 |
|---|---|
| `slf4j-jdk14` | JDK 自带日志（java.util.logging） |
| `slf4j-log4j12` | Log4j 1.2 |
| `slf4j-simple` | SLF4J 自带最简实现 |

**Concrete Logging Implementation use in the Download Kit（下载包接入）**

- 下载包里已含 `slf4j-api.jar` 与 Ehcache jar，应用原未用 SLF4J 也能直接跑。
- 其他具体实现可从 SLF4J 官网另行下载。

#### 3.2 Recommended Logging Levels（p14）

| 级别 | 含义 / 处理建议 |
|---|---|
| **ERROR** | 正常生产环境**不应出现**；出现即代表需采取行动 |
| **WARN** | 通常表示**应改配置**，或发生了异常事件 |
| **DEBUG** | 开发用；所有 DEBUG 语句都有 guard 包裹，**不设级别零性能损耗** |
| **TRACE** | 开发用，最细粒度 |

- 设计取舍：在生产里既要把重要消息告知支撑人员，又要避免刷屏。
- DEBUG/TRACE 为开发用途；DEBUG 级别语句**全部有 guard 包裹**，未开启日志级别时不产生性能开销。
- 设成 DEBUG 可拿到问题来源更多信息；很多日志系统支持**不重启应用**改级别。

---

### 4 Shutting Down Ehcache（p15）

> [!tip] 本章定位
> 正确关闭 **Ehcache**，避免数据丢失 / 磁盘损坏。三种手段：API 调用、[[Servlet]] 监听器、JVM shutdown hook（兜底，不推荐首选）。

#### 4.1 About Shutdown（p16）

- **Ehcache** 通过 **Ehcache API** 关闭；注意 **Hibernate 会自动关闭其 Ehcache CacheManager**。
- 推荐关闭顺序：
  1. 调用 `CacheManager.shutdown()`
  2. Web 应用里注册 **Ehcache ShutdownListener**
  3. （不推荐）注册 JVM shutdown hook 兜底

#### 4.2 ServletContextListener（p16）

- Ehcache 提供 `ServletContextListener`，在 **Web 应用关闭时自动关闭 CacheManager**。
- 需在 Web 应用部署描述符 `web.xml` 里配置该 listener 才能收到通知事件：

```xml
<listener>
  <listener-class>
       net.sf.ehcache.constructs.web.ShutdownListener</listener-class>
</listener>
```

#### 4.3 The Shutdown Hook（p16）

- CacheManager 可**可选**注册 shutdown hook：设系统属性 `net.sf.ehcache.enableShutdownHook=true`。
- 作用：检测到 JVM 关闭且 CacheManager 尚未关闭时，自动关闭它。
- 适用场景：CacheManager 既未被所用框架、也未被应用代码关闭时，才用 hook。

> [!warning] 易错点：shutdown hook 是最后选项
> 文档明确：shutdown hook **天生有问题**——JVM 正在关闭，平时永远不会为 null 的东西可能变 null。Ehcache 已尽量防御，但 **hook 应作为最后手段**，优先用 API 调用或 ShutdownListener。

**shutdown 的调用顺序（hook 触发时）：**

1. 对每个已注册的 `CacheManager` event listener 调 `dispose`。
2. 对每个 `Cache` 调 `dispose`。每个 Cache 会：
   - 关闭 **MemoryStore** → MemoryStore **flush 到 DiskStore**
   - 关闭 **DiskStore**：若是持久化（`localRestartable`），把条目和索引写盘
   - 关闭每个已注册的 `CacheEventListener`
   - 把 Cache 状态置为 shutdown，禁止后续操作
3. 把 CacheManager 状态置为 shutdown，禁止后续操作。

**shutdown hook 会运行的情况：**

| 会运行 | 不会运行 |
|---|---|
| 程序正常退出（如 `System.exit()` / 最后一个非守护线程退出） | JVM 崩溃 abort |
| JVM 被终止，如 `CTRL-C`（对应 Unix `kill -SIGTERM` / `kill -15`） | Unix `kill -SIGKILL` / `kill -9` |
| — | Windows `TerminateProcess` |

> [!warning] 易错点
> `kill -9`（SIGKILL）和 Windows `TerminateProcess` **不会触发 shutdown hook** → 不会 flush、不会写盘。这类强杀等同于下面的 dirty shutdown。

#### 4.4 Dirty Shutdown（p17）

- **Dirty shutdown（脏关闭）**：若配置了可重启（restartability），内存数据会被保留（依赖 **持久化**）。
- 若用 **开源版磁盘持久化** 且脏关闭 → **持久化磁盘存储会损坏**，下次启动时被**删除**（有日志提示）。

> [!warning] 易错点
> 开源磁盘持久化遇到 dirty shutdown = **磁盘存储损坏并被删除**！要保证可恢复，需配置 `localRestartable`（restartability）持久化，否则强杀/`kill -9` 后磁盘缓存直接没。详见 Ehcache Configuration Guide 的「Configuring Restartability and Persistence」。

---

### 5 Debugging and Monitoring Replicated Caches（p19）

> [!tip] 本章定位
> 用官方 **Remote Debugger**（独立 jar）加入 **RMI** **集群**，实时打印复制事件，排查复制 [[缓存]] 问题。仅测试过默认 RMI 复制。

#### 5.1 About the Remote Debugger（p20）

- `ehcache-1.x-remote-debugger.jar` 用于调试**复制缓存**操作。
- 用**与集群相同的配置**启动 → 它加入集群，上报目标缓存的集群事件，相当于给集群开了个"窗口"定位问题。

**Packaging（打包）**

- 自 1.5 起，自带独立分发 tarball + maven module；作为可执行 jar 提供在 Ehcache 下载页。

**Limitations（局限）**

- 此版本**仅测试过默认的 **RMI** 复制**。

#### 5.2 Using the Debugger（p20）

调用方式：

```bash
java -jar ehcache-debugger-1.5.0.jar ehcache.xml sampleCache1 path_to_ehcache.xml [cacheToMonitor]
```

| 参数 | 必填 | 说明 |
|---|---|---|
| 第 1 个：Ehcache 配置文件（如 `app/config/ehcache.xml`） | 是 | 配置需允许 Ehcache 加入集群；直接复用其他节点的 `ehcache.xml` 通常即可 |
| 第 2 个：缓存名（如 `distributedCache1`） | 否 | 指定要监控的缓存 |

- 只传第 1 个参数 → 打印配置里**所有配置了复制的缓存列表**（供选择监控）。
- 两个参数都传 → 监控该缓存收到的操作（内部注册 `CacheEventListener` 打印每次操作）。

> [!note] 核心考点
> 调试器本质是「用一个节点身份加入集群 + 注册监听器打印事件」。复用其他节点的 `ehcache.xml` 即可让它成功入网。

> [!info] 建议复习原书图表：RemoteDebugger 输出样例（p21）
> 样例展示监控 `sampleCache1` 时依次打印 `put / update / remove / removeAll` 通知及累计事件数与元素数；核心结论是**调试器按事件实时输出，可据此判断某个 key 的复制是否真的到达了该节点**。

**Output（输出）**

- 监控缓存时：打印「配置了复制的缓存列表」→ 实时打印通知 → 周期性打印缓存名 / 大小 / 累计收到事件数。
- 样例输出片段（`RemoteDebuggerTest` 运行时产生）：

```text
Caches with replication configured which are available for monitoring are:
  sampleCache19 sampleCache20 ... sampleCache1
  Monitoring cache: sampleCache1
  Cache: sampleCache1 Notifications received: 0 Elements in cache: 0
  Received put notification for element [ key = this is an id, value=this is a value, version=1, hitCount=0, CreationTime = 1210656023456, LastAccessTime = 0 ]
  Received update notification for element [ key = this is an id, value=this is a value, version=1210656025351, ... ]
  Cache: sampleCache1 Notifications received: 2 Elements in cache: 1
  Received remove notification for element this is an id
  Received removeAll notification.
```

**Providing more Detailed Logging（更详细日志）**

- 若"啥都没发生但本该有操作" → 在调试器用的日志配置里，对 `net.sf.ehcache.distribution` 开 **trace（LOG4J）/ finest（JDK）** 级别，会冒出大量日志。
- 最常见问题：**CacheManager 没加入集群** → 看「cache peers 列表」有没有出来。

**Yes, but I still have a cluster problem（仍解决不了）**

- 查 FAQ（常见错误及解法汇总）；再不行去论坛 / 邮件列表，或联系 Ehcache 支持。

> [!tip] 排查顺序
> 1) 用调试器看目标缓存是否收到 put/update/remove 事件；2) 没事件就开 `net.sf.ehcache.distribution` 的 trace/finest 日志；3) 确认 CacheManager 已加入集群（看 peers 列表）；4) 查 FAQ / 社区。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. Ehcache 大堆（>6 GB）下 GC 压力的根因是什么？2.3+ 用什么产品把数据移出堆来缓解？
> 2. `jstat -gcutil <pid> 10 1000000` 三个参数各是什么意思？判断 GC 问题的关键看哪个指标、阈值多少？
> 3. 大堆缓存场景推荐的 4 个 JVM 参数分别起什么作用？为什么强调 `-XX:+DisableExplicitGC` 优于调 `System.gc()`？
> 4. Ehcache 的 JMX MBean 有哪 4 类？它们之间的遍历关系是什么？
> 5. 远程 JMX 监控时，哪两类 MBean 不可见？为什么？
> 6. `CacheStatistics` 的 ObjectName 命名格式是什么样的？
> 7. `registerMBeans` 的 4 个 boolean 开关分别控制注册什么？监控默认是开还是关？
> 8. 用 JConsole 监控 Ehcache，最小需要把哪几个 boolean 设为 true？注册到哪个 MBeanServer？
> 9. Ehcache 1.7.1 起用哪个日志门面？Maven 下可选的具体实现 artifactId 有哪三个？
> 10. 推荐的 ERROR / WARN / DEBUG 级别各代表什么？DEBUG 语句为什么"不设级别零开销"？
> 11. 关闭 Ehcache 的三种手段是什么？shutdown hook 为什么是最后选项？
> 12. shutdown 时 MemoryStore 和 DiskStore 各会发生什么？`localRestartable` 与开源磁盘持久化在脏关闭时结果有何不同？
> 13. 哪些信号（kill -9 / SIGKILL / TerminateProcess）不会触发 shutdown hook？
> 14. Remote Debugger 如何加入集群？它的两个启动参数分别是什么、哪个可选？仅测试过哪种复制方式？
> 15. 调试器"啥都没打印"时，首先该排查什么（含日志包名与级别）？

## 相关笔记

- **Ehcache**
- [[缓存]]
- **JMX**
- **MBean**
- **JConsole**
- **垃圾回收**
- **BigMemory**
- **Terracotta**
- **RMI**
- **集群**
- **复制缓存**
- **SLF4J**
- [[Servlet]]
- **DiskStore**
- **持久化**
