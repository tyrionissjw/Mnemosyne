---
title: About Ehcache
source: "b359ab388dac3c67.txt"
author: "Software AG"
tags:
  - 后端开发
  - Java
  - 缓存
  - Ehcache
  - 复习笔记
date: 2026-09-24
type: review-note
pages: 20
status: 精读完成
rating: 重点复习
source_chars: 26405
---

# About Ehcache

> [!abstract] 全文主线
> Ehcache 2.10.4 概览从“缓存为什么有效”出发，用引用局部性、长尾分布和 Amdahl 定律量化收益，再比较 Standalone、Distributed、Replicated 三种拓扑，最后解释 `MemoryStore → OffHeapStore → DiskStore` 分层与 **Automatic Resource Control**。核心判断是：命中率、数据生命周期、集群节点数和被加速路径占比共同决定真实收益。

> [!note] 文档边界
> 原文是 **Innovation Release 2.10.4（2017-04）**，声明适用于 2.10.4 及后续发布，但具体能力可能随 release notes 变化。`OffHeapStore`、Distributed topology 等商业版边界必须按文档中的 BigMemory 产品说明理解。

---

## 第1章 Ehcache Overview（p5）

### What is Ehcache?（p6）

Ehcache 是开源、基于标准的 Java 缓存，目标是：

- 提升访问性能。
- 把重复读取从数据库卸载。
- 简化横向扩展。
- 既可作通用缓存，也可作 **Hibernate二级缓存**。
- 可与 ColdFusion、Google App Engine、**Spring** 集成。

它提供进程内缓存，并可跨多个节点复制；同时是 BigMemory Go/Max 的核心。BigMemory Max 搭配 Terracotta Server Array，可形成进程内/进程外混合架构并支持 TB 级缓存。

> [!warning] 产品边界
> 文档说明 BigMemory Max 有试用版和完整版；后文的分布式缓存与 OffHeapStore 并非 Ehcache 开源能力的无条件组成部分。

### Basic Terms（p6）

| 术语 | 精确定义 |
|---|---|
| Cache | 临时数据集合；数据可能是权威源副本，也可能是计算结果，重复访问成本很低 |
| Cache hit | 按 key 查询时元素已存在 |
| Cache miss | 按 key 查询时元素不存在 |
| **System of Record**（SOR） | 数据权威真源；缓存只是其本地副本 |

原文在 Ehcache 语境中假定 SOR 通常是数据库，但也可能是专用文件系统或其他可靠长期存储。

> [!note] 复习锚点
> 缓存不是真源。设计失效、回源与写入策略时，必须先明确 SOR 是谁。

---

## 第2章 Why Caching Works（p7）

### Locality of Reference（p8）

**引用局部性** 表示：最近使用的数据，或与已使用数据相邻的数据，更可能再次被访问。该规律不仅存在于 Java 对象缓存，也贯穿 CPU Cache、DNS 等系统。

### The Long Tail（p8）

长尾访问常呈幂律/Pareto 分布：约 **20% 对象贡献 80% 访问**。若降低这 20% 热点对象的获取成本，整体性能会显著提升。

> [!note] 缓存可行性的统计基础
> 容量不必覆盖全部数据；只要有限容量能捕获访问分布头部，就能获得远高于容量占比的命中率。

### Will an Application Benefit from Caching?（p8）

| 应用瓶颈 | 缓存价值 | 其他主要手段 |
|---|---|---|
| I/O-bound | 通常很高，可消除磁盘/网络访问与协议成本 | 连接复用、批处理、数据库优化 |
| CPU-bound | 可缓存昂贵计算结果，但不一定解决全部瓶颈 | 改算法、SMP/集群并行、升级 CPU |

### Speeding up CPU-bound Applications（p8-p9）

CPU 密集型应用的三个基础优化方向：

1. 改进算法复杂度与实现。
2. 把计算并行到多个 CPU（SMP）或多台机器（cluster）。
3. 提升 CPU 速度。

可缓存的昂贵计算结果包括：高渲染成本的大页面、需要密码学变换的认证状态。

### Speeding up I/O-bound Applications（p9）

磁盘与网络 I/O 的成本来自：

- 连接建立和拆除。
- 最小往返延迟（RTT）。
- 吞吐上限。
- marshalling/unmarshalling。

典型 Ehcache 用途：Hibernate DAO 缓存、数据库生成页面的整页缓存。

### Increased Application Scalability（p9）

假设数据库最多承担每秒 **100 次昂贵查询**；若缓存命中率为 **90%**，只有 10% 请求到数据库，则理论承载可提高约 **10 倍**：

$$\text{DB queries} = \text{requests} \times (1-\text{hit ratio})$$

$$100 = \text{requests} \times 0.1 \Rightarrow \text{requests}=1000/s$$

> [!warning] 模型假设
> 该 10 倍结论假设缓存自身不成为瓶颈、命中请求完全不访问数据库，且写入/失效成本未计入，属于容量估算而非 SLA 保证。

### How Much Will an Application Speed up with Caching?（p9）

数据只使用一次时没有缓存收益；重复利用比例越高，尤其 I/O 占响应时间越高，收益越大。

### Applying Amdahl's Law（p9）

设被加速部分占比为 $P$，该部分加速倍数为 $S$，系统总加速比：

$$\text{Speedup}_{total}=\frac{1}{(1-P)+\frac{P}{S}}$$

例如 $P=0.6$、$S=3$：

$$\frac{1}{0.4+0.6/3}=1.67$$

> [!note] 关键结论
> 某个局部即使加速 1000 倍，只要它只占总耗时的一小部分，系统加速仍受未优化部分限制。

### Persistent Object Relational Caching（p10）

原文假设 `Hibernate Session.load()` 从缓存加载单对象比数据库快约 **1000 倍**。一次查询返回 100 个 ID，再逐个加载对象：

- 初始查询占总操作时间 20%。
- 逐对象往返占 80%。
- 其中数据库查询占逐对象加载的 75%。
- 可加速比例：$P=0.8\times0.75=0.6$。

$$\text{Speedup}=\frac{1}{(1-0.6)+0.6/1000}=\frac{1}{0.4006}\approx2.5$$

即使局部快 1000 倍，总体也只约 2.5 倍，因为仍有 40% 不受影响。

### Web Page Caching（p10）

`SimplePageCachingFilter` 可在几毫秒内返回缓存页面。若整页渲染 100% 可被缓存，且局部加速 1000 倍：

$$\frac{1}{(1-1)+1/1000}=1000$$

> [!warning] 原文算式笔误
> 原文中间行写 `1 / (0 + .0001)`，但 $1/1000=0.001$；若是 `0.0001` 结果应为 10000。最终“1000 倍”与正确分母 `0.001` 一致。

### Web Page Fragment Caching（p10）

页面不同区域的新鲜度要求不同时，可用 `SimplePageFragmentCachingFilter`。若某片段占渲染时间 40%，片段加速 1000 倍：

$$\frac{1}{(1-0.4)+0.4/1000}
=\frac{1}{0.6004}\approx1.67$$

原文结果写 **1.6 倍**，属于一位小数近似。

### Cache Efficiency（p10-p11）

接近长期有效的内容包括静态页面/页脚、全球货币等数据库参考数据。影响缓存效率的四个因素：

| 因素 | 高收益条件 | 反例/代价 |
|---|---|---|
| Liveliness | 数据很少变化 | 高频变化会快速过期 |
| 可缓存数据比例 | 热点能装入资源预算 | 容量不足触发淘汰；大堆带来 GC |
| 使用分布形态 | 访问集中于少量热点 | 访问均匀时小缓存命中低 |
| Read/Write ratio | 多读少写 | 频繁写入带来失效/同步成本 |

- 32 位 Java 地址空间存在 **2 GB** 硬限制；64 位无此限制，但大堆 GC 可能使超大 heap 不实用。
- 示例：3000 个条目只能缓存 300 个，若访问满足热点分布，这 10% 容量仍可能承接大部分请求。
- 酒店空房数量频繁变化；房间床位数近似不可变，可能“一次写、数千次读”。
- Ehcache 对每个 Cache 和每个 Element 保存统计，可测量而非纯估计。

### Cluster Efficiency（p11-p12）

在 round-robin 负载均衡下，每台服务器拥有独立缓存；一个条目在每台节点首次访问都会 miss。设请求生命周期为 $L$，独立缓存节点数为 $N$：

$$E_{cluster}=\frac{L-N}{L}$$

该表达式在 $L\ge N$、且请求均匀轮转的示例前提下成立。

| 生命周期（请求数） | 1 节点 | 2 节点 | 3 节点 | 4 节点 |
|---:|---:|---:|---:|---:|
| 2 | 1/2 | 0/2 | 0/2 | 0/2 |
| 4 | 3/4 | 2/4 | 1/4 | 0/4 |
| 10 | 9/10 | 8/10 | 7/10 | 6/10 |
| 20 | 19/20 | 18/20 | 17/20 | 16/20 |
| 50 | 49/50 | 48/50 | 47/50 | 46/50 |

> [!warning] 原表分母错误
> 原文将“20 次生命周期、4 节点”写成 `16/10`，将“50 次生命周期、3 节点”写成 `47/20`；按同表规律及公式应分别为 `16/20`、`47/50`。

当生命周期远大于节点数，独立缓存集群损失较小；生命周期短时，每节点冷启动 miss 会显著拉低命中率。分布式缓存通过把本地写入传播到其他服务器缓解该问题。

### A Cache Version of Amdahl's Law（p12）

有效缓存效率同时受单缓存效率与集群效率影响：

$$E_{effective}=E_{cache}\times E_{cluster}$$

把有效效率纳入可加速比例：

$$\text{Speedup}_{cache}=\frac{1}{(1-P\times E_{effective})+\frac{P\times E_{effective}}{S}}$$

### Web Page Example（p12）

整页可加速，故 $P=1$；局部缓存加速 $S=1000$；生命周期 10、两台服务器时，原文按 $E_{cluster}=0.9$ 计算：

| 单缓存效率 | 有效效率 $E_{cache}\times0.9$ | 总加速 |
|---:|---:|---:|
| 35% | 31.5% | $1/(0.685+0.000315)\approx1.45$ |
| 70% | 63% | $1/(0.37+0.00063)\approx2.69$ |
| 90% | 81% | $1/(0.19+0.00081)\approx5.24$ |

> [!warning] 公式与节点数存在冲突
> 前文公式为 $(L-N)/L$，代入 $L=10,N=2$ 应得 `0.8`；本节却用 `(10-1)/10=0.9`。原文内部不一致，不能直接把示例的 1.45/2.69/5.24 当作“两节点”严格结果。

> [!note] Amdahl 敏感性
> 当 $P$ 接近 1 时，有效缓存效率从 31.5% 提升到 81%，总加速从 1.45 跃升到 5.24；命中率与集群共享能力往往比继续提高单次命中速度更重要。

---

## 第3章 Caching Topologies（p13）

### Topology Types（p14）

| 拓扑 | 数据位置 | 一致性 | 传播方式 | 产品/场景 |
|---|---|---|---|---|
| Standalone | 每个应用节点各自保存完整/局部数据 | 节点间 Weak Consistency | 无通信 | 单节点或容忍短期漂移 |
| Distributed | 远程服务器/阵列保存数据；应用节点保留近期子集 | 多种一致性选项 | 由分布式服务管理 | 集群/横向扩展推荐；原文限定 BigMemory Max |
| Replicated | 每个应用节点保存缓存数据集 | 仅 Weak Consistency | 无锁复制或失效；同步/异步 | 读密集、可接受弱一致 |

**Standalone：**多个节点互不通信。不可变数据天然一致；可变数据通常要等 TTL 到期回源后才重新趋同。

**Distributed：**远端保存权威缓存数据，节点保留热子集。原文认为其在集群环境提供最高性能、可用性与扩展性。

**Replicated：**更新在节点间复制或使对端条目失效；同步复制会阻塞写线程直至传播，异步复制不阻塞但窗口更大。

集群中只用独立本地缓存会产生：

- **Cache Drift**：一个节点更新不出现在其他节点，Web Session 数据同样可能漂移。
- **Database Bottlenecks**：每个实例独立加载、刷新缓存；扩容节点反而线性增加数据库回源压力。

> [!note] 选择原则
> 不通信的本地缓存成本最低但会漂移；复制缓存用每节点副本换读性能；分布式缓存集中协调数据，面向横向扩展和更多一致性选择。

---

## 第4章 Storage Options（p15）

### Storage Tiers（p16）

Ehcache 可把数据分到三层：

| 层 | 位置 | GC 影响 | 数据要求 | 主要职责 |
|---|---|---|---|---|
| `MemoryStore` | JVM on-heap | 受 GC 影响 | 可接收可序列化或不可序列化对象 | 最热、最快数据 |
| `OffHeapStore` | JVM heap 外 RAM | 不受 GC 扫描 | 必须 `Serializable` | MemoryStore 溢出容量；BigMemory 产品限定 |
| `DiskStore` | 磁盘 | 不直接占 heap 数据容量 | 必须 `Serializable` | 溢出与跨重启持久化；仅本地缓存 |

数据大致沿层级移动：

```text
put → MemoryStore 达上限
        ├─ 未启用 overflow：淘汰已有元素
        └─ 启用 overflow：检查 expiry
             ├─ 已过期：删除
             └─ 未过期：spool 到下一层
```

### MemoryStore（p16）

- 永远启用，位于 Java heap。
- 所有数据都可接收，不要求序列化。
- 三层中最快。
- 多线程并发使用是线程安全的。
- 使用 OffHeapStore 时，heap 保存 off-heap 中最热数据的副本。
- 每个缓存配置最大内存元素数；超过上限后淘汰或下沉。

> [!warning] 大堆不是免费容量
> 64 位进程虽无 2 GB 地址空间硬限制，但扩大 heap 会增加 GC 停顿风险。配置 MemoryStore 应以“不触发不可接受 GC pause 的最大 heap”为边界。

### OffHeapStore（p16-p17）

- 位于 Java heap 外，容量主要受可用 RAM 限制，不由 GC 扫描。
- 仅 Terracotta BigMemory 产品提供。
- 数据以字节形式保存，因此必须可序列化。
- 不可序列化对象溢出到 OffHeapStore 时会被移除，并记录 `WARNING` 日志。
- put/get 发生序列化/反序列化，理论上慢于 MemoryStore；但减少大堆 GC 后，系统层面的实际延迟可能更优。

推荐分配逻辑：

1. 给 heap 尽可能多的内存，但不得引发不可接受的 GC pause。
2. 其余数据放 OffHeapStore。
3. 用命中率、序列化耗时与 GC 指标共同调优，而非只追求最大 heap。

### DiskStore（p17）

- 线程安全，既可作为额外容量，也可持久化数据跨重启。
- 仅用于本地（standalone）Cache；Distributed Cache 用 Terracotta Server Array 代替磁盘层。
- 使用 `ObjectInputStream` 和 Java Serialization，元素必须 `Serializable`。
- 不可序列化数据溢出到磁盘时被移除并抛 `NotSerializableException`。

原文性能样本：

| 对象 | 序列化大小 | 时间 |
|---|---:|---:|
| 含大量 String 数组的 Map | 349,225 bytes | 126 ms |
| `byte[]` | 310,232 bytes | 7 ms |

按样本 $126/7=18$ 倍；原文概括为 byte array **20 倍更快**，是近似表达。对象大小与类型都会影响序列化速度。

> [!warning] 配置取舍
> 所有 Cache 若只用 heap/off-heap，就无需配置 DiskStore，可简化配置并减少线程。需要磁盘前应先确认本地拓扑、对象可序列化和延迟预算。

---

## 第5章 Automatic Resource Control（p19）

### Automatic Resource Control（p20）

**Automatic Resource Control**（ARC）用于在吞吐、延迟和数据访问之间做细粒度权衡：

- 限制内存缓存尺寸，避免 `OutOfMemoryError`。
- pooled sizing：资源池化，不要求逐个 Cache 手工定容。
- 各层独立、差异化 sizing。
- 支持按 bytes、entries 或 percentage 配额。
- 可把 hot 或 eternal 数据 pin 在更有效的层。

### Dynamically Sizing Stores（p20）

调优核心是为不同存储层设置合适容量。Ehcache 提供 sizing 属性支持动态内存分配与自动平衡；本概览未列具体 XML 属性，需结合 Configuration Guide 的 “Sizing Storage Tiers” 章节。

> [!warning] 语料边界
> 原文只列 ARC 能力，没有给出配置代码、属性名或动态调整算法；不能从本材料推导具体 XML。

### Pinning Data（p20）

数据生命周期管理由三类机制共同决定：

| 机制 | 决定什么 |
|---|---|
| Pinning | 指定数据固定保留在哪一层 |
| Expiration | 数据何时因 TTL/有效期失效 |
| Eviction | 容量不足时淘汰哪个条目 |

Pinning 适用于必须驻留的热点或 eternal 数据，但会压缩可淘汰空间；应与每层 sizing 联合设计。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. Cache hit、Cache miss 与 SOR 分别是什么？为什么缓存不能替代 SOR？
> 2. 引用局部性和 80/20 长尾分布怎样解释“小容量也可获得高命中率”？
> 3. I/O-bound 与 CPU-bound 应用分别通过缓存什么获得收益？
> 4. 数据库上限 100 次查询/秒、命中率 90% 时，10 倍扩展结论依赖哪些假设？
> 5. Amdahl 定律的 $P$ 与 $S$ 分别代表什么？为何局部 1000 倍不等于系统 1000 倍？
> 6. Hibernate 示例为何可加速部分为 $0.8\times0.75=0.6$，最终只约 2.5 倍？
> 7. 整页缓存公式中的 `.0001` 为什么是原文笔误？
> 8. Liveliness、可缓存比例、访问分布和读写比分别如何影响缓存效率？
> 9. 独立缓存集群效率公式是什么？原表哪两个分母有误？
> 10. 原文“两节点、生命周期 10”为什么与集群效率公式冲突？
> 11. Standalone、Distributed、Replicated 的数据位置与一致性差异是什么？
> 12. Cache Drift 与 Database Bottleneck 如何随应用节点增加而放大？
> 13. MemoryStore、OffHeapStore、DiskStore 分别位于哪里、受不受 GC、要求不要求序列化？
> 14. MemoryStore 超过上限且启用 overflow 时，expiry 检查如何决定删除或下沉？
> 15. 为什么 OffHeapStore 单次访问理论更慢，却可能改善总体延迟？
> 16. DiskStore 遇到不可序列化对象时发生什么？原文两组序列化数据说明了什么？
> 17. ARC 支持哪几种 sizing 单位与资源控制方式？
> 18. Pinning、Expiration、Eviction 分别控制数据生命周期的哪个维度？

## 相关笔记

- **Ehcache**
- [[缓存]]
- **缓存命中率**
- **引用局部性**
- **Amdahl定律**
- **System of Record**
- **Hibernate二级缓存**
- **缓存一致性**
- **分布式缓存**
- **复制缓存**
- **MemoryStore**
- **OffHeapStore**
- **DiskStore**
- **Java序列化**
- **垃圾回收**
- **Automatic Resource Control**
