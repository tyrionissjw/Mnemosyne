---
title: "Hadoop硬实战 附录B/C：Hadoop FUSE 与 HDFS 读写原理"
source: "043b1f647019031d.txt"
author: ""
tags:
  - 大数据与云原生
  - Hadoop
  - HDFS
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 一般复习
source_chars: 5143
---

# Hadoop硬实战 附录B/C：Hadoop FUSE 与 HDFS 读写原理

> [!abstract] 全文主线
> 这两个附录回答三个问题：
> ① **能不能把 **HDFS** 当成本地磁盘挂载？** —— 能，靠 **FUSE / fuse-dfs**，但只适合玩，不适合生产；
> ② **写文件到 HDFS 时到底发生了什么？** —— 客户端 → **NameNode** 要块位置 → 流水线写三个 **DataNode** → 反向 ack → 块转正；
> ③ **读文件时到底发生了什么？** —— 客户端 → NameNode 批取 10 个块的元数据 → 按距离挑 DataNode → 直连 DataNode 流式读取，读满 10 块再要下一批。
> 核心考点是**「元数据走 NameNode，数据块永远走 DataNode」**这条分界线，以及 **HDFS** 为**顺序读、追加写**而优化的取向（大 block + 局部性 + 校验和）。

> [!tip] 复习建议
> 合上书能把「写流水线（图 C-2，①~⑧）」和「读流程（图 C-3，①~⑥）」两张图的编号顺序背出来，本附录就算过关。

> [!info] 语料说明
> 源文件为 OCR/docx 抽取，**无 `<<<PAGE n>>>` 页码标记**，故标题不带页码。另：语料**从 B.4 开始**，B.1~B.3 缺失（见文末「未纳入源文件」）。

---

## 附录 B 用户空间文件系统

### B.4 Hadoop FUSE

- Hadoop 中有一个名为 **FuseDFS（FUSE）** 的组件：它借助**用户空间（user space）文件系统**把 **HDFS** 当作一个 Linux 卷挂载出来。
- 归属关系：FUSE 属于**用户态**实现，底层通过 **libhdfs** 访问 HDFS。

> [!info] 建议复习原书图表：B.4 的 Client host ↔ Hadoop cluster 架构图
> 一句话概括：**数据流是 `Client application → FUSE（内核中转）→ fuse-dfs → libhdfs → NameNode / DataNodes`**；
> 核心结论是——因为每一层都要在**用户空间与内核空间之间来回穿越**，FUSE 天然比原生 HDFS 客户端慢，这是后面「不支持随机写 + 一致性比 HDFS 还差」的结构性根因。

#### B.4.1 挂载步骤（原书第 2 点）

```bash
# 1. 建挂载点
$ mkdir /app/hdfs-fuse
# 2. 挂载（-d 前台调试模式，日志直接打在终端）
$ hadoop-fuse-dfs dfs://localhost:9000 /app/hdfs-fuse -d
# 3. 之后即可用 ls/cp/cat 等常用文件系统工具与 HDFS 交互
# 4. 用完：先关掉 hadoop-fuse-dfs 应用，再卸载
$ umount /app/hdfs-fuse
```

> [!warning] 易错点（原文笔误）
> 原文卸载命令写作 `unmout /app/hdfs-fuse-d`，**两处都错**：命令应为 `umount`，路径应为挂载点 `/app/hdfs-fuse`（`-d` 是 `hadoop-fuse-dfs` 的参数，不属于路径）。按原文执行必然报错。

#### B.4.2 FUSE 的三个硬伤（原书第 3、4 点）

| 维度 | 问题 | 根因 |
|---|---|---|
| **性能** | 执行效率低 | FUSE 在**用户空间**执行，且客户端与实际 HDFS 操作之间**夹了很多层**；每次读写都要用户态↔内核态切换 |
| **功能** | **不支持随机写入**的应用和工具 | HDFS 本身只面向流式/追加语义 |
| **一致性** | **比 HDFS 还差**：写完立刻读可能读不到 | 存在缓存与多层缓冲，写后读（read-after-write）无保证 |

复现一致性问题的一段实验（原文示例）：

```bash
$ echo "aadssfs" > alex; cat alex     # 写入 HDFS 后立刻读：发现文件是空的
$ cat alex                             # 等一会再读：才读到
aadssfs
```

> [!note] 核心考点 —— 结论
> **Hadoop FUSE 不适合生产环境。** 它定位是「让 shell 工具临时方便地摸一下 HDFS」，不是 POSIX 级可靠挂载。要可靠 + 高性能，请用原生 **HDFS** API / `hadoop fs` 客户端。

---

## 附录 C HDFS 内部机制

> [!tip] 附录 C 定位
> 讲 **HDFS** 的三件事：**它是什么（C.1）**、**怎么写（C.2）**、**怎么读（C.3）**。面试与排障时最常问的就是 C.2/C.3 的流水线细节。

### C.1 什么是 HDFS

**第 1 点 —— HDFS 的设计取向**

| 设计手段 | 解决什么 | 具体取值 |
|---|---|---|
| **数据局部性**（读写离客户端最近的数据） | 避免网络 I/O 过载 | 优先本地 DataNode |
| **大块（block）** | 降低元数据量、减少 seeks、避免磁盘过载 | **每块通常 64 MB 或更大**（Hadoop 2.x 默认已演进到 128 MB） |
| **多副本复制** | 可用性 + 容错 | 块跨集群多台主机复制 |
| **校验和（checksum）** | 数据完整性 | **每个块有一个与之关联的校验和** |

- 文件被切成一个或多个 **block** 存储。
- **坏块修复闭环**：发现校验和与块内容不一致（如 bit rot，原文写作 *bir rot*）→ 差异信息上报 **HDFS master（NameNode）** → NameNode 协调**创建该块的新副本** → **删除损坏的块**。

> [!warning] 易错点
> 「先建新副本，再删坏块」——顺序不能倒。若先删，副本数会在短时间内低于预期，容错窗口被放大。

**第 2 点 —— Hadoop 2.x 的 **NameNode** 高可用与两类节点**

| 节点 | 与 SecondaryNameNode 的关系 | 能力 |
|---|---|---|
| **Checkpoint Node（检查点节点）** | SecondaryNameNode 的**替代品** | 执行与 SecondaryNameNode 相同的函数 |
| **Backup Node（备份节点）** | 是 Checkpoint Node 的**超集** | 除提供 checkpoint 机制外，**还像 NameNode 自己一样运行**（内存中持有最新的 namespace 映像 + journal） |

- Hadoop 2.x 支持 **NameNode HA（高可用）**。
- **Checkpoint 流程**：Checkpoint Node 从 NameNode **下载当前镜像文件（fsimage）** → 与 edits **合并生成新 fsimage** → **回传给 NameNode**。
- **Backup Node 的兜底价值**：NameNode 挂掉时**可以直接启动备份 NameNode**，因为它已近乎实时地持有元数据状态。

> [!note] 核心考点
> 三者能力递增：SecondaryNameNode ≈ Checkpoint Node **<** Backup Node **<** 真正的 HA（Standby NameNode + JournalNodes）。只有 Backup/HA 方案能「拉起来接着干」，纯 Checkpoint Node 只是缩短启动时的 edits 回放时长。

### C.2 HDFS 如何写入文件

**第 1 点 —— 两种等价写法：CLI 与 [[Java]] API**

```bash
$ hadoop -put xxx xxx
```

```java
public class StreamToHdfs {
  main(...) {
    /*
      初始化配置对象：默认通过 classpath 加载 core-default.xml 与 core-site.xml
    */
    Configuration conf = new Configuration();
    // 拿到一个用于访问文件系统的句柄
    FileSystem hdfs = FileSystem.get(conf);
    /*
      创建 HDFS 文件的输出流：其中包含一条与 NameNode 通信的通道，
      由它确定「HDFS 中第一个 block 写入哪一组 DataNode」
    */
    OutputStream os = hdfs.create(new Path(args[0]));
    // 把本地文件内容拷进 HDFS 文件；每填满一个 block，
    // 再通过连通 NameNode 决定下一个 block 的 DataNode 集合
    IOUtils.copyBytes(System.in, os, config, true);
    IOUtils.closeStream(os);
  }
}
```

> [!tip] 偷懒写法
> `org.apache.hadoop.fs.FileUtil` 可以替换上面整段代码——该工具类提供了 `copy` 等方法。**注意原书中的 `IOUtils.closeStream(os)` 在读取版本里被误写成关闭 `os`（见 C.3 的矛盾标注）。**

**第 2 点 —— 没有 Hadoop 配置目录在 classpath 上会怎样**

- Hadoop 会退回默认设置：`fs.default.name` 默认为 **`file:///`**，指向**本地文件系统**。
- 后果：**文件被写到了本地磁盘，而不是 HDFS**，但程序不报错。

> [!warning] 易错点（高频踩坑）
> 「`FileSystem.get(conf)` 成功返回」**不代表连上了 HDFS**。要确认底层 FS，必须核对 `fs.default.name`（Hadoop 2.x 起规范名是 `fs.defaultFS`）的 schema。

**第 3 点 —— 写入过程中各组件如何交互**

> [!info] 建议复习原书图表：HDFS 写文件组件交互图（编号 ①~⑧）
> 一句话概括：**`Application → HDFS Client →（①机架选择的协商）NameNode`，随后 Block bytes 按 ②→③→④ 依次流经三个 DataNode，ack 按 ⑤→⑥ 反向回流，⑦ 是对写请求的响应，⑧ 是 DataNode 完成后对 NameNode 的异步通知**。
> 核心结论：**写是单向流水线（Pipeline），确认是反向流水线**；只要本地 DataNode 位于链路首站，网络跳数就被压到最低。

按序号展开：

| 编号 | 动作 |
|---|---|
| ① | HDFS Client 向 NameNode 发起创建请求（含 block 放置协商） |
| ② | Client → 首个 DataNode：开始流式推送 block bytes |
| ③ | 首个 DataNode → 第二个 DataNode：接力推送 |
| ④ | 第二个 DataNode → 第三个 DataNode：接力推送（默认副本数 3） |
| ⑤ | 第三个 DataNode → 第二个：ack 回传 |
| ⑥ | 第二个 → 首个：ack 回传 |
| ⑦ | 首个 DataNode → Client：整个写操作完成确认 |
| ⑧ | 每个 DataNode 完成本地块写入后，**异步通知**保存该块的 NameNode |

中间分步 timing（易考细节）：

- 每当 DataNode **完成本地块写入**，这些块会**从临时存储转换为永久存储**；
- 同时每个 DataNode **异步通知**存有该块的 NameNode。

**第 4 点 —— 如何确定底层文件系统（写之前的第一步）**

文件系统是抽象的，Hadoop 的第一个动作是找出真正干活的实现，分两步解析：

1. 读配置项 **`fs.default.name`**（形如 `hdfs://namenode:9000`），**提取其 schema**（此处是 `hdfs`）；
2. 用 schema 拼出 **`fs.[schema].impl`** 来实例化具体文件系统；例如 HDFS 对应 **`fs.dfs.impl`**（在 `core-default.xml` 中配置）。

> [!note] 核心考点
> schema 决定实现类的机制，正是上面第 2 点「配错就静默落到 `file:///`」的原理出处。

**第 5 点 —— 连接 NameNode 以确定块放置位置**

- Hadoop 的 **DistributedFileSystem** 创建一个 **DFSClient** 实例，用于管理与 NameNode / 所有 DataNode 之间的通信。
- 由 NameNode 找出**最接近客户端的 DataNode** 并返回。
- **如果客户端本身就跑在某个 DataNode 上，它将优先写入本地 DataNode**（其次同机，最后才轮到其他机器）。

**机架感知（topology / rack awareness）的两种启用方式：**

```java
// 方式一：用 Java 实现 —— 实现 DNSToSwitchMapping 接口
@InterfaceAudience.Public
@InterfaceStability.Evolving
public abstract interface DNSToSwitchMapping {
  public abstract List<String> resolve(List<String> paramList);
}
```

```xml
<!-- 方式二：用配置 + 脚本 -->
<!-- 让 Hadoop 使用你的实现类 -->
<property><name>topology.node.swtich.mapping.impl</name><value>...</value></property>
<!-- 或用脚本，topology.script.file.name 指定脚本位置 -->
<property><name>topology.script.file.name</name><value>/path/to/script</value></property>
```

> [!warning] 易错点（原文拼写）
> 原文配置项写作 **`topology.node.swtich.mapping.impl`**，其中 `swtich` 是 `switch` 的拼写错误。另外注意这里的 Java 代码写的是 `public abstract interface`（`abstract` 修饰 interface 虽然合法但冗余），与常见写法不同，**按原文照录**。

### C.3 HDFS 如何读取数据

**第 1 点 —— 两种等价写法：CLI 与 Java API**

```bash
$ hadoop fs -cat hdfs-site.xml
```

```java
public class StreamToHdfs {
  main(...) {
    /* 同样：默认加载 core-default.xml 与 core-site.xml */
    Configuration conf = new Configuration();
    FileSystem hdfs = FileSystem.get(conf);
    /*
      打开 HDFS 文件的数据流：其中包含对 NameNode 的一个请求，
      把「文件的前 10 个 block 的详情」发给客户端
    */
    InputStream is = hdfs.open(new Path(args[0]));
    /*
      读取内容并写 stdout；在前 10 个 block 读完之后，
      NameNode 会返回接下来的 10 个 block 的详情
    */
    IOUtils.copyBytes(is, System.out, config, true);
    IOUtils.closeStream(os);   // ← 原书此处写的是 os
  }
}
```

> [!warning] 原文矛盾 / 笔误（显式标注，不替它圆）
> C.3 的读示例 Java 代码与 C.2 的写示例几乎逐行相同，差异只在 `create` → `open`、`OutputStream` → `InputStream`、**最后一行的 `IOUtils.closeStream(os)`**：本例从未声明过变量 `os`，正确应为 `IOUtils.closeStream(is)`。**这是套用 C.2 代码时未改干净的复制残留。**

**第 2 点 —— 读流程总览图**

> [!info] 建议复习原书图表：HDFS 读文件流程图（编号 ①~⑥）
> 一句话概括：**① 先连 NameNode 问块位置 → ② 直连最近的 DataNode 读第一块 → ③④⑤ 依次与 DataNode 之间往返 block data，一个块读完就断连去下一个 DataNode → ⑥ 回头再向 NameNode 要下一批**。
> 核心结论：**NameNode 只出现在「要块元数据」的时刻，真实字节流完全不经过 NameNode**，因此 HDFS 不会因为 NameNode 单点而形成数据吞吐瓶颈。

**第 3 点 —— 连接 NameNode 以确认块的位置**

- **DFSClient 创建一个 `DFSInputStream`**，由它向 NameNode **获取文件前 10 个 block 的元数据**。
- 对每个 block，NameNode **按 DataNode 距客户端的远近排序**返回：
  - **本地 DataNode（同物理主机）** > 同机架 > 远端 DataNode。

**第 4 点 —— 从 DataNode 读取数据**

逐个 block 推进的循环：

1. 客户端拿到 NameNode 返回的块列表后，**为每个块挑一个 DataNode**，并为该 DataNode **开通一条数据流**；
2. 客户端向数据流请求字节，`DFSInputStream` **从该 DataNode 一直读到块结束**（图中 ③）；
3. 到块尾后**关闭与该 DataNode 的连接**，在**后面的 DataNode 上重复刚才的动作**（图中 ④⑤）——排在最前面的 DataNode 就是最"近"的那个；
4. **文件超过 10 个 block** 时，向 NameNode **再要下 10 个 block 的信息**，循环继续。

> [!note] 核心考点：读 vs 写 对照
> | 维度 | 写（C.2） | 读（C.3） |
> |---|---|---|
> | NameNode 角色 | 决定每个 block 的 DataNode 集合 | 只返回 block→DataNode 列表（**分批，每批 10 个**） |
> | 数据路径 | Client → DN1 → DN2 → DN3（**流水线**） | Client ↔ **某一个** DataNode（按需逐个切换） |
> | 确认方向 | ack **反向**回流 | 不涉及副本间 ack |
> | 本地性利用 | 客户端是 DN 则**首写本地 DN** | NameNode 已按远近**排序**，客户端选最近的 DN |

---

## 术语速查

| 术语 | 一句话 |
|---|---|
| **HDFS** | 为流式读写优化的分布式文件系统：大块 + 副本 + 校验和 |
| **NameNode** | 元数据 master；管 block 放置、坏块重制、接收 DataNode 完成通知 |
| **DataNode** | 存真实 block 字节；写完本地块后由「临时 → 永久」并异步上报 |
| **SecondaryNameNode** | 老版 checkpoint 角色，已被 **Checkpoint Node** 替代 |
| Checkpoint Node | 下载 fsimage + edits → 合并 → 回传 NameNode |
| Backup Node | Checkpoint Node 的超集，还能"像 NameNode 一样运行" |
| **DFSClient** / `DFSInputStream` | 客户端侧的通信/读取流；前者管 NN+DN 通信，后者向 NN 批取 10 块元数据 |
| **DistributedFileSystem** | `FileSystem` 的 HDFS 实现，由 `fs.[schema].impl` 反射创建 |
| 机架感知 | `DNSToSwitchMapping` 接口 或 `topology.script.file.name` 脚本 |
| **FUSE** / fuse-dfs | 用户态挂载 HDFS 的组件，**非生产可用** |

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 挂载 HDFS 到本地目录的具体两条命令是什么？卸载时原文写错了哪两个字？
> 2. Hadoop FUSE 为什么不适用于生产？它的**三个**硬伤分别是什么，根因是什么？
> 3. 复现 FUSE 一致性问题的 `echo ... > alex; cat alex` 实验，第一次读的结果是什么？为什么会这样？
> 4. HDFS 的 block 通常多大？为什么要"大"？
> 5. 发现坏块（校验和不匹配，bit rot）后的完整处理闭环是什么？哪一步必须在删坏块之前？
> 6. Checkpoint Node 与 Backup Node 的关系是什么？各自相比 SecondaryNameNode 多了什么能力？
> 7. 把 fsimage + edits 合并成新 fsimage 并回传，这是哪个节点的职责？
> 8. 写文件时 Hadoop 如何决定用哪个 `FileSystem` 实现？`fs.default.name` 为 `hdfs://namenode:9000` 时，它去读哪个 key？
> 9. **不配 Hadoop 配置文件时**，`fs.default.name` 的默认值是什么？会导致什么静默后果？
> 10. 写流水线的 ①~⑧ 八个编号，能按序说出各自含义吗？ack 的回流方向是顺流还是逆流？
> 11. DataNode 完成本地块写入后做哪两件事（一块的状态变化 + 一个通知）？
> 12. 客户端本身跑在 DataNode 上时，写优先落哪里？NameNode 挑 DataNode 的第一准则是什么？
> 13. 启用机架感知的两种方式各是什么？写出接口名与两个配置项名（含原文拼写错误那个）。
> 14. 读流程里 NameNode 一次返回几个 block 的元数据？读完这批之后怎么办？
> 15. 读数据时 NameNode 是否中转真实字节？为什么这决定了 NameNode 不会成为吞吐瓶颈？
> 16. NameNode 返回的 DataNode 列表是按什么排序的？本地 DataNode 有什么优势？
> 17. C.3 的 Java 示例代码里存在什么笔误？正确写法应该是什么？
> 18. `org.apache.hadoop.fs.FileUtil` 的作用是什么？

## 相关笔记

- **HDFS**
- **NameNode**
- **DataNode**
- **SecondaryNameNode**
- **DFSClient**
- **DistributedFileSystem**
- **机架感知**
- **FUSE**
- **libhdfs**

---

## 未纳入源文件

> [!warning] 语料覆盖范围说明
> 本条目仅依据 `corpus/043b1f647019031d.txt`（5143 字符）生成，**该语料起始于 `B.4 Hadoop FUSE`**，因此：
> - **附录 B 的 B.1~B.3**：语料中不存在，未生成。
> - **附录 C 只包含 C.1 / C.2 / C.3**；附录 A 与后续章节不在本语料内。
> - 语料为 docx/OCR 抽取，**无页码标记**，故所有标题均未标注页码。
> - 文中若干明显 OCR 错误（`bir rot`、`swtich`、`unmout`、C.3 示例代码复制残留）已在对应位置**显式标注**，未做静默修正。

