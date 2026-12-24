---
title: "Hadoop硬实战（Hadoop in Practice, 2nd Edition）"
source: "b80112d6a1365b4d.txt; 653a1ecb4fdfdcce.txt; 5caa22dc94a5fd64.txt; 9b288d508731185b.txt; e16bbff2faa9427a.txt; 83ca10ceacf5f5fa.txt; 6a93e3c9d48f7d28.txt; 75909ccda5d8b3ea.txt; 8ea22ed36ecad104.txt"
author: "Alex Holmes"
tags:
  - 大数据与云原生/Hadoop
  - Hadoop/MapReduce
  - Hadoop/HDFS
  - Hadoop/数据导入导出
  - Hadoop/性能调优
  - Hadoop/Pig
  - Hadoop/Crunch
  - Hadoop/测试
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 289216
---

# Hadoop硬实战（Hadoop in Practice, 2nd Edition）

> [!abstract] 全书主线（本笔记覆盖 9 章）
> 这是一本**"问题 → 解决方案 → 代码"**体例的实战书：每一节都是一个真实生产问题，给出可直接抄用的 [[MapReduce]] 代码、**Pig** Latin 脚本、**Crunch** 管道或命令行。
> 主线可以概括成一条数据生命周期：**数据怎么进 HDFS（第 2 章）→ 进来之后怎么被切分解析（第 3 章）→ 用什么计算模式处理（第 4 章）→ HDFS 侧怎么存得高效（第 5 章）→ 跑得慢怎么诊断（第 6 章）→ 需要特殊数据结构/算法怎么落地（第 7 章）→ 用更高层 DSL 怎么写管道（第 11/12 章）→ 最后怎么保证它是对的（第 13 章）**。
> 三个贯穿全书的"反派"：**小文件问题**（第 3、5 章反复出现）、**数据倾斜**（第 4、6 章）、**shuffle 代价**（第 4、6 章）。

> [!tip] 怎么用这份笔记复习
> 1. 先默背"**InputFormat / RecordReader 选型表**"（第 3 章）和"**join 策略选型表**"（第 4 章）——这两张表覆盖了 80% 的日常决策。
> 2. 第 4、6、7 章的代码量大，**重点记"为什么"而不是"怎么写"**：为什么用 `MultipleInputs`、为什么 map-side join 要求排序、为什么 combiner 不能随便用。
> 3. 第 13 章（测试）最容易被跳，但它是把 MapReduce 当**工程**而非脚本的分水岭：**MRUnit 四类驱动 + LocalJobRunner 本地作业测试 + 集成/QA 测试**这条递进链必须记住（语料未涉及 MiniDFSCluster，故此处不写）。

---

## 目录概览

| 章节 | 主题 | 语料 | 一句话要点 |
|---|---|---|---|
| 第 2 章 | 将数据导入导出 Hadoop | `b80112d6a1365b4d.txt` | 打通 HDFS ↔ 关系库 / 日志文件 / HBase 的搬运链路 |
| 第 3 章 | 处理文本文件以及其他格式文件 | `653a1ecb4fdfdcce.txt` | **InputFormat** / **RecordReader** / **OutputFormat** 全景选型 |
| 第 4 章 | 处理大数据的 MapReduce 模式 | `5caa22dc94a5fd64.txt` | join 三策略 / 二次排序 / 全排序 / 蓄水池抽样 |
| 第 5 章 | 优化 HDFS 处理大数据的技术 | `9b288d508731185b.txt` | 小文件合并、压缩、平衡器、**HDFS** 读写调优 |
| 第 6 章 | 诊断和优化性能问题 | `e16bbff2faa9427a.txt` | 计数器、JVM/内存、shuffle、倾斜定位与修复 |
| 第 7 章 | 数据结构和算法的应用 | `83ca10ceacf5f5fa.txt` | 图算法（最短路径 / FoF / PageRank）+ Bloom filter 与 semi-join |
| 第 11 章 | Pig 流管道 | `6a93e3c9d48f7d28.txt` | **Pig** Latin + 流式管道 + 自定义 UDF |
| 第 12 章 | Crunch 及相关技术 | `75909ccda5d8b3ea.txt` | **Crunch** 的 `PCollection` / `DoFn` / 管道组合 |
| 第 13 章 | 测试 | `8ea22ed36ecad104.txt` | MRUnit 四类驱动 / LocalJobRunner / 集成测试 / 6 条反模式 |

> [!warning] 未纳入源文件
> 本次语料目录中**只有第 2、3、4、5、6、7、11、12、13 章**共 9 个成员文件，**原目录缺第 1 章、第 8 章、第 9 章、第 10 章**（语料未抽取或源文件缺失）。
> 因此本笔记对上述四章**不做任何内容补写**，相关知识点（如第 1 章 Hadoop 基础、第 8/9/10 章内容）需参考原书或其他笔记，**此处如实标注缺失**。

---

## 第 2 章 将数据导入导出 Hadoop

> [!abstract] 本章主线
> 数据不会自己长在 HDFS 上。本章回答的问题是：**数据怎么进来**（日志 / 文件 / 数据库）、**怎么保证进来得对**（幂等、汇总、校验）、**怎么定时自动跑**（Oozie 调度）。
> 一条清晰的选型线：**日志流 → Flume；任意半结构化/二进制文件 → HDFS File Slurper；关系库表 → Sqoop（首选）/ DBInputFormat（手写）**。

> [!tip] 复习抓手
> 2.1 的**七个设计要素**（幂等 / 汇总 / 格式转换 / 可回收 / 正确性 / 资源消耗 / 监控）是本章的"总纲"，后面每个技术点都是在回答其中几条。**先把这七条默写出来。**

### 2.1 导入导出的关键要素

数据存在于多种环境：OLTP 数据库、成千上万台生产服务器产生的日志、防火墙后的二进制数据。导入导出时必须先想清楚下面 **7 个设计要素**：

| 要素 | 含义与要点 | 反例 / 陷阱 |
|---|---|---|
| **① 幂等性** | 不管执行多少次，结果都相同。**"任何时候写数据都应保持幂等"** | 关系库 `insert` 通常**不是**幂等的（例外：带主键的 insert 是幂等的）；`update t set x=x+1` **不是**幂等的 |
| **② 汇总** | 必须把大量小文件**汇总**后再入 HDFS | 大量小文件 → 增加 **NameNode** 内存负担 + 延长 [[MapReduce]] 执行时间（即 **小文件问题**） |
| **③ 数据格式转换** | 源数据通常是未格式化的；用 MapReduce 预处理成**可分割（splittable）**格式 | XML/JSON 混合源 → 预处理为"**每行一个 JSON 或 XML 元素**" |
| **④ 可回收性** | 回收机制允许工具**重试失败操作** | 任何导入导出操作都**不可能 100% 成功** |
| **⑤ 正确性** | 传输过程中如何确保数据**没有损坏** | 见后文 HFS 的 `VERIFY=true` |
| **⑥ 资源消耗和性能** | 源是**生产数据库**时，**不要使用大量并发 map** | 成千上万并发读库会打垮 OLTP |
| **⑦ 监控** | 监控两件事：**(a) 导入导出进程是否还在运行；(b) 产出的目标数据是否正确** | 只监控进程存活是不够的 |

> [!note] 核心考点
> 幂等性是"能不能重跑"的前提，可回收性是"失败了能不能自动补"，正确性是"跑完敢不敢信"——三者叠加才是**生产级**管道，缺一个就是脚本级。

### 2.2 将数据导入 Hadoop

**两种获取数据的途径**（这是全章的顶层分叉）：

| 方式 | 含义 | 优势 | 局限 |
|---|---|---|---|
| **数据推送（push）** | 在 **HDFS** 层写入外部数据 | 对所有类型数据通用 | 需要外部写入程序 |
| **数据拉取（pull）** | 在 [[MapReduce]] 层读取外部数据 | **可并行读取 + 容错** | 并非所有数据都能被 MapReduce 读 |

> [!warning] 易错点
> **日志文件必须用"推送"方式**（HDFS 层写入），不能靠 MapReduce 去拉。因为 MapReduce 无法直接"尾随"正在被追加写入的日志文件。

#### 2.2.1 将日志导入 Hadoop

- 日志文件的特点：**文本形式、逐行存储**，容易处理。
- 三个候选框架：**Flume / Chukwa / Scribe**——都是**日志回收与分发框架**，都能把 HDFS 作为日志数据接收器（sink）。

| 框架 | 定位 | 与 HDFS 的关系 | 关键差异 |
|---|---|---|---|
| **Flume** | 收集流数据的**分布式系统**，高度可定制，**插件架构**，可加自定义 source/sink | Agent → Collector → HDFS / HBase / Flat files / Custom sinks | 自带**丰富的日志获取能力** |
| **Chukwa** | 收集并存储数据到 HDFS；写完 HDFS 后**再跑一个 MapReduce 作业把数据分解成独立流** | Agent → Collector → HDFS → MapReduce → mysql → **HICC**（系统性能可视化 Web 工具） / HBase | 多一步 **MapReduce 分流**，并提供 **HICC** 可视化 |
| **Scribe** | 日志流**分发服务**：每台节点跑一个 Scribe server → 汇总到**中心 Scribe server** → HDFS / 定期文件系统 / NFS | Scribe server → central server → HDFS | **没有任何获取日志的功能**，需用户自己把源数据流化传到本地 Scribe server（如传 Apache 日志要额外写程序） |

> [!info] 建议复习原书图表：图 2-1 / 2-2 / 2-3（Flume、Chukwa、Scribe 架构对比）
> 三张图的箭头走向一致（`log4j / tail-able logs / syslog TCP-UDP / custom sources → agent → collector → sink`），但**Chukwa 在 HDFS 之后多挂了 `MapReduce → mysql → hicc` 这条可视化支路**，Scribe 则在最前面**缺 source 层**。
> 核心结论：**选型的分水岭在于"框架是否自带日志获取（source）能力"**——Flume/Chukwa 自带，Scribe 不带。

##### 技术点 1 使用 Flume 将系统日志文件导入 HDFS

**问题**：需要把所有生产系统的日志文件导入 HDFS。**解决方案**：使用 Flume。

**Flume 的四个主要组件**：

| 组件 | 职责 |
|---|---|
| **Nodes** | Flume 数据路径，把数据从源传到 sink；**Agent 和 Collector 都是 Flume Node**，能高效、可靠处理大数据集 |
| **Agents** | 从**本地主机**收集流数据，导入 Collector |
| **Collectors** | **汇总**来自 Agent 的数据，传给 HDFS |
| **Master** | 执行**配置管理**任务 |

**数据源（source）**：Agent 和 Collector 节点都需要定义数据源。
- Agent 节点的数据源 = 要传往 HDFS 的应用/系统数据。
- Collector 节点的数据源 = **Agent 的数据接收器**（即上游 Agent 的 sink 就是下游 Collector 的 source）。

**Agent 数据接收器（AgentSink）的三级可靠性**：

| 可靠类型 | 说明 |
|---|---|
| **E2E（端到端）** | 一旦事件进入 Flume，就用自身机制保证它**一定**到达最终 sink |
| **DFO（磁盘故障转移）** | 传给下游出错时，事件**持久化到本地磁盘**；下游发回确认消息后，持久化数据才被删除 |
| **BE（尽力而为）** | 与下游通信出错，**事件直接丢弃** |

**三个可用性/故障转移模式**（书中称"Flume 提供三种级别的可用性"）：

| 故障转移模式 | 说明 |
|---|---|
| **None** | 每个 Agent 只写一个 Collector；该 Collector 挂了，Agent **等它恢复** |
| **手动指定故障转移** | 每个 Agent 配**多个** Collector，主 Collector 挂了写其他的 |
| **自动故障转移** | **Flume Master** 为 Agent 配置故障转移 Collector，可**均衡 Agent/Collector 事件**，保证单个 Collector 不过载，也便于 Collector 增删 |

> [!note] 核心考点（数字要记）
> 3 种可靠性 × 3 种可用性 = **9 种不同的 AgentSink 形式**。所有 AgentSink 都需要参数：**Collector 节点的主机和端口**，形如 `agentSink("localhost", 35853)`。

**Collector 数据接收器**：名为 `collectorSink`，可配置写本地磁盘或 HDFS，两个参数：**目录** + **写入该目录的文件名前缀**。

**实操：用 Flume 1.5 把日志文件上传至 Hadoop 1.2.1（伪分布式）**

```bash
# ① 解压 apache-flume-1.5.0-bin.tar.gz 到 /opt/modules/apache-flume-1.5.0-bin
# ② 环境变量
#flume env
export FLUME_HOME=/opt/modules/apache-flume-1.5.0-bin
export FLUME_CONF_DIR=$FLUME_HOME/conf
export PATH=$JAVA_HOME/bin:$HADOOP_HOME/bin:$FLUME_HOME/bin:$PATH

# ③ 复制 flume-env.sh.template 为 flume-env.sh 并修改
JAVA_HOME=/opt/modules/jdk1.6.0_45
JAVA_OPTS="-Xms100m -Xmx200m -Dcom.sun.management.jmxremote"
```

`hdfs.conf`（`vi hdfs.conf`）：

```properties
# agent 代表代理名称
agent1.sources=source1
agent1.sinks=sink1
agent1.channels=channel1

# 配置 source1（spooldir：监视目录新文件）
agent1.sources.source1.type=spooldir
agent1.sources.source1.spoolDir=/opt/data/input/flume_test
agent1.sources.source1.channels=channel1
agent1.sources.source1.fileHeader = false

# 配置 sink1（写 HDFS）
agent1.sinks.sink1.type=hdfs
agent1.sinks.sink1.hdfs.path=hdfs://hadoop-master:9000/wc/input
agent1.sinks.sink1.hdfs.fileType=DataStream
agent1.sinks.sink1.hdfs.writeFormat=TEXT
agent1.sinks.sink1.hdfs.rollInterval=4
agent1.sinks.sink1.channel=channel1

# 配置 channel1（file channel：落盘，可靠）
agent1.channels.channel1.type=file
agent1.channels.channel1.checkpointDir=/opt/data/output/flume_test_output1
agent1.channels.channel1.dataDirs=/opt/data/output/flume_test_output
```

> [!warning] 易错点
> 配置文件里出现的**所有目录都必须真实存在**，否则启动报错。三件套职责一句话：**source 搜集信息，channel 传递信息，sink 存储信息**。

运行：

```bash
# 在 $FLUME_HOME 下执行（前台滚屏 DEBUG 日志）
bin/flume-ng agent -n agent1 -c conf \
  -f /opt/modules/apache-flume-1.5.0-bin/conf/hdfs.conf \
  -Dflume.root.logger=DEBUG,console

# 把测试文件 xxx 放进 source 指定的 /opt/data/input/flume_test
# 验证
hadoop fs -lsr /
```

#### 2.2.2 导入导出半结构化和二进制文件

> [!note] 为什么 Flume 不够
> **Flume 不支持直接使用半结构化或二进制数据**。需要一种机制：自动把各种格式文件复制到 HDFS、**能压缩**写入的数据、并**动态决定目标分区目录**。
> 好处：分成不同目录分区后，MapReduce 作业可以对输入做**更细粒度的控制**，也更利于组织文件系统。

##### 技术点 2 自动复制文件到 HDFS

**问题**：需要**自动**把远程服务器上的文件复制到 HDFS。**解决方案**：**HDFS File Slurper（HFS）**。

**HFS 工作流程**（source 目录 → HFS → HDFS）：

1. **scan**：扫描源目录（Source Dir）发现文件。
2. **Determine HDFS destination**：可选地通过**脚本**决定文件在目标目录中的位置。
3. **Write**：把文件写入目标（先写 staging 临时目录）。
4. **Verify**：可选，**重新读取目标文件并与源文件比对**。
5. **Relocate file**：把源文件移入 Completed Dir。

> [!info] 建议复习原书图表：HFS 架构图（第 2 章 2.2.2）
> 图中三条向上的箭头标着 `①scan`、`②Relocate file`、`④Verify`，向下两条标着 `②Determine HDFS destination`、`③Write`。
> 核心结论：**"写 → 校验 → 才搬走源文件"这个顺序是幂等性的实现关键**——源文件只有在确认目标正确后才被移走/删除，失败则可重试。

| 特性 / 限制 | 说明 |
|---|---|
| 双向 | 支持本地目录 ↔ HDFS **双向**复制 |
| **不能并行写入部分文件** | 文件必须**原子地**导入源目录（原子移动**仅在源和目的在同一分区时可用**） |
| 覆盖风险 | 若被复制文件**不具全局唯一性**，Slurper 会**在 HDFS 中覆盖**该文件 |
| 动态目标 | 用 `slurper.conf` 的 **script 选项**（**与 `DEST_DIR` 互斥**）把源文件动态映射到目标文件 |

**压缩与验证配置**（追加到 `slurper.conf` 后**重启 Slurper**）：

```properties
COMPRESSION_CODEC = org.apache.hadoop.io.compress.SnappyCodec
VERIFY = true
```

**连续（守护进程）运行**：用脚本 `bin/slurper-inittab.sh`，被设计成由 **inittab 复位**；它**不生成 PID 文件、不执行 nohup**，并使用 `DATASOURCE_NAME` 配置创建日志文件名。

> [!tip] 什么时候用 Slurper
> 在 **(a) MapReduce 不能直接访问该文件系统**，且 **(b) 被传输文件不能被 Flume 这类工具处理** 时使用。它同时支持把数据**从 HDFS 导出**到本地文件系统。

**配置与运行**：

```bash
# ① 上传并解压 hdfs-slurper-0.1.8-package.tar.gz
#    注：maven 构建的包是在 Windows 下打的，shell 是 DOS 格式；
#    vim 里用 set ff 查看，dos 格式在 Linux 下无法运行，需 set ff=unix 转换
```

```bash
# ② conf/slurper-env.sh
# The location of the main hadoop script
export HADOOP_BIN=/opt/modules/hadoop-1.2.1/bin/hadoop
# java home
export JAVA_HOME=/opt/modules/jdk1.6.0_45
# hadoop home
export HADOOP_HOME=/opt/modules/hadoop-1.2.1
```

```properties
# ③ conf/slurper.conf
# 被传输数据的名称，这个名称将作为日志文件名
DATASOURCE_NAME = test
# 数据源目录：放入其中的任何文件会自动被复制到目标目录（中间文件先到临时目录）
SRC_DIR = file:/opt/data/input/slurper
# 工作目录：源文件复制到目标目录前先被移入这里
WORK_DIR = file:/opt/data/input/slurper/worker
# 复制完成后，文件从工作目录移入最终目录；
# 也可用 REMOVE_AFTER_COPY 删除源文件，此时不能再用 COMPLETE_DIR
COMPLETE_DIR = file:/opt/data/input/slurper/complete
# 复制中出错，源文件移入此目录
ERROR_DIR = file:/opt/data/input/slurper/error
# 源文件最终存放目录
DEST_DIR = hdfs:/wc/input/slurper/dest
# 临时目录：先复制到这里，完成后再由 Slurper 移入目标
DEST_STAGING_DIR = hdfs:/wc/input/slurper/stage
```

```bash
# 运行
sluper.sh --config-file conf/slurper.conf
```

> [!warning] 原文笔误标注
> 上述运行命令原文写作 `sluper.sh`，按上下文应为 **`slurper.sh`**（与 `bin/slurper-inittab.sh` 命名一致）。此处保留原文写法并标注。

##### 技术点 3 定期从 HTTP 服务器下载文件到 HDFS（Oozie）

数据导入流程分两步：**① 怎么从其他系统导入 Hadoop；② 怎么定期调度执行这个传输过程**。

**问题**：每天**自动**从 HTTP 服务器下载文件并传送到 HDFS。
**解决方案**：**Oozie**——它既能把数据导入 HDFS，还能执行导入后的操作（如启动一个 MapReduce 作业处理导入的数据）。Oozie 是 **Hadoop 工作流引擎**，有一个**协调引擎（coordinator）**，支持**基于数据和时间触发器**执行工作流。

> [!info] 建议复习原书图表：Oozie Daily coordinator job 图（第 2 章 2.2.2）
> 箭头顺序：`Oozie Daily coordinator job --①启动--> MapReduce --②下载文件--> Web Server`，然后 `MapReduce --③写文件--> HDFS`。
> 核心结论：**Oozie 本身不搬数据，它只是定时把"搬运作业"拉起来**——搬运逻辑仍然在 MapReduce 里。

**第 1 步：`coordinator.xml`（决定何时启动工作流，用 JSP 表达式语言做参数化）**

```xml
<coordinator-app name="http-download"
    frequency="${coord:days(1)}"              <!-- coord 字段限定访问定义 Oozie 函数的间隔时间，
                                                  如 days，最终转换为分钟数 -->
    start="2011-11-18T00:00Z"                 <!-- 作业开始日期，Oozie 时间格式 yyyy-MM-DDTHH:mmZ -->
    end="2016-11-29T00:00Z"                   <!-- 作业结束时间 -->
    timezone="UTC"
    xmlns="uri:oozie:coordinator:0.1">

  <controls>
    <concurrency>1</concurrency>              <!-- 同时可执行多少工作流 -->
  </controls>

  <action>
    <workflow>
      <app-path>${nameNode}/user/${coord:user()}/http-download</app-path>
      <configuration>
        <property>
          <name>jobTracker</name>
          <value>${jobTracker}</value>
        </property>
        <property>
          <name>nameNode</name>
          <value>${nameNode}</value>
        </property>
        <property>
          <name>queueName</name>
          <value>${queueName}</value>
        </property>
        <property>
          <name>inputData</name>              <!-- MapReduce 作业的输入文件名 -->
          <value>${nameNode}/user/${coord:user()}/http-download/input-urls.txt</value>
        </property>
        <property>
          <name>outputData</name>             <!-- MapReduce 作业输出目录 -->
          <value>${nameNode}/user/${coord:user()}/http-download/output/${coord:formatTime(coord:nominalTime(), "yyyy/MM/dd")}</value>
        </property>
      </configuration>
    </workflow>
  </action>
</coordinator-app>
```

> [!note] 核心考点：`nominalTime` vs 实际执行时间
> **Oozie 协调器的起始时间并不与作业实际执行时间绑定**，它们参考的是**工作流"名义上"应该执行的时间**。
> 意义：在"定期生产数据、希望回到某个时间点对数据进行操作"的场景非常有用。
> 本例不需要回溯，只想每 24h 跑一次——那么**把开始日期设成昨天、结束日期设成一个遥远的未来**，就不必等到第二天才首次触发。

**第 2 步：`workflow.xml`（定义实际工作流）**

```xml
<workflow-app xmlns="uri:oozie:workflow:0.1" name="download-http">
  <start to="download-http"/>
  <action name="download-http">
    <map-reduce>
      <job-tracker>${jobTracker}</job-tracker>
      <name-node>${nameNode}</name-node>
      <prepare>
        <delete path="${outputData}"/>        <!-- 运行 MapReduce 作业之前删除输出目录 -->
      </prepare>
      <configuration>
        <property>
          <name>mapred.job.queue.name</name>
          <value>${queueName}</value>
        </property>
        <property>
          <name>mapred.mapper.class</name>    <!-- Map 类 -->
          <value>com.manning.hip.ch2.HttpDownloadMap</value>
        </property>
        <property>
          <name>mapred.mapoutput.key.class</name>
          <value>org.apache.hadoop.io.Text</value>
        </property>
        <property>
          <name>mapred.mapoutput.value.class</name>
          <value>org.apache.hadoop.io.Text</value>
        </property>
        <property>
          <name>mapred.map.tasks</name>
          <value>1</value>
        </property>
        <property>
          <name>mapred.reduce.tasks</name>
          <value>0</value>                    <!-- 无 reduce -->
        </property>
        <property>
          <name>mapred.input.dir</name>       <!-- 作业的输入目录 -->
          <value>${inputData}</value>
        </property>
        <property>
          <name>mapred.output.dir</name>      <!-- 作业的输出目录 -->
          <value>${outputData}</value>
        </property>
      </configuration>
    </map-reduce>
    <ok to="end"/>
    <error to="fail"/>                        <!-- 作业失败时启动 fail action，输出错误日志 -->
  </action>
  <kill name="fail">
    <message>Map/Reduce failed, error
      message[${wf:errorMessage(wf:lastErrorNode())}]
    </message>
  </kill>
  <end name="end"/>
</workflow-app>
```

**第 3 步：`job.properties`（告诉 Oozie 去哪找 HDFS/MR 与两个 XML）**

```properties
nameNode=hdfs://localhost:8020
jobTracker=localhost:8021
queueName=default
oozie.coord.application.path=${nameNode}/user/${user.name}/http-download   # 两个 XML 文件存放的 HDFS 位置
```

**安装 Oozie（ Hadoop 1.2.1 环境）**：

```bash
# ① 解压 oozie-3.0.2-distro.tar.gz
#    （一般由 oozie-3.3.2.tar.gz 解压后 maven 构建生成，也可直接下载但版本有限）
# ② 环境变量
#Oozie
export OOZIE_HOME=/opt/modules/oozie-3.0.2
export PATH=$JAVA_HOME/bin:$HADOOP_HOME/bin:$FLUME_HOME/bin:$OOZIE_HOME/bin:$M2_HOME/bin:$PATH
```

`addtowar.sh` 中增加对应 Hadoop 版本的 jar 列表（在 `0.20.104` 分支后追加）：

```bash
elif [ "${version}" = "1.2.1" ]; then
#List is separated by ":"
hadoopJars="hadoop*core*.jar:jackson-core-asl-*.jar:jackson-mapper-asl-*.jar:commons-configuration-*.jar"
```

`conf/oozie-site.xml`（JPAService 数据库配置，不改则用自带 Derby）：

```xml
<property>
        <name>oozie.service.JPAService.create.db.schema</name>
        <value>true</value>
</property>
<property>
        <name>oozie.service.JPAService.jdbc.driver</name>
        <value>com.mysql.jdbc.Driver</value>
</property>
<property>
        <name>oozie.service.JPAService.jdbc.url</name>
        <value>jdbc:mysql://192.168.9.156:3306/oozie</value>
</property>
<property>
     <name>oozie.service.JPAService.jdbc.username</name>
     <value>oozie</value>
</property>
<property>
     <name>oozie.service.JPAService.jdbc.password</name>
     <value>oozie</value>
</property>
```

> [!warning] 必踩的坑：`hadoop is not allowed to impersonate hadoop`
> 报错含义：hadoop 不允许模仿 hadoop，即**没有代替 hadoop 提交任务的权限**。
> 根因：**Oozie 本身不执行任何任务，也不向 TaskTracker 分发任务；它与 Hadoop 集群唯一的交互是向 JobTracker 提交任务**，再通过回调 URL 或轮询获取执行情况——所以它需要代理权限。
> 模型：Hadoop 装在 **A 账户**下，Oozie 装在节点 **B 账户**下（属于 **C 用户组**）。代理设置含义 = **A 账户在该节点拥有代替 C 用户组提交任务的权限**。
> 在 `core-site.xml` 添加：

```xml
        <!-- OOZIE -->
        <property>
                <name>hadoop.proxyuser.Hadoop.hosts</name>
                <value>192.168.179.129</value> <!-- 不能使用 localhost -->
        </property>

        <property>
                <name>hadoop.proxyuser.Hadoop.groups</name>
                <value>hadoop</value>
        </property>
```

> 其中两个 `Hadoop`（`hadoop.proxyuser.<A>.hosts` / `<A>.groups`）是上文账户 A；`hosts` 填 **Oozie 安装节点的 IP**，`groups` 填上文用户组 C。
> **注意：该配置在 `core-site.xml`，修改后必须重启集群才生效。**

时区（东八区）设置，加入 `oozie-site.xml`：

```xml
    <property>
        <name>oozie.processing.timezone</name>
        <value>GMT+0800</value>
    </property>
```

其余步骤：

```bash
# ⑦ 在 oozie-3.3.2 下新建 libext，放入 mysql 驱动包
# ⑧ ./bin/oozie-setup.sh -hadoop 1.2.1 ${HADOOP_HOME} -extjs ../ext-2.2.zip
#    4.4.0 版本是把 hadoop、ext 包拷到 libext 下，再执行 ./bin/oozie-setup.sh prepare-war
# ⑨ 启动
oozie-run.sh
# 验证：http://192.168.179.129:11000/oozie/
```

**运行**：

```bash
$ hadoop fs -mkdir http-download
$ hadoop fs -put ..../*.* http-download        # coordinator.xml、workflow.xml、job.properties
$ hadoop fs -put input-urls.txt http-download/ # 输入：待下载 URL 列表
$ hadoop fs -mkdir http-download/lib
$ hadoop fs -put target/hadoop-book-1.0.0-SNAPSHOT-jar-with-dependencies.jar http-download/lib/

$ oozie-run.sh
$ oozie job -oozie http://localhost:11000/oozie -config job.properties -run

# 杀掉一直在跑的任务
$ oozie job -oozie http://localhost:11000/oozie -kill 0000000-150426204038381-oozie-Hado-C
# 用作业 ID 查信息
$ oozie job -info 000000-11111921435435-oozie-oozi-C
```

> [!note] `job.properties` 的 `-config` 是**通过本地目录解释**的（即读本地文件，不是 HDFS）。

**核心代码：`HttpDownloadMap`**（把 HTTP 输入流直接写进 HDFS 输出目录）

```java
public class HttpDownloadMap implements Mapper<LongWritable, Text, Text, Text> {
	private int file = 0;
	private Configuration conf;
	private String jobOutputDir;
	private String taskId;
	private int connTimeoutMillis = DEFAULT_CONNECTION_TIMEOUT_MILLIS;
	private int readTimeoutMillis = DEFAULT_READ_TIMEOUT_MILLIS;
	private final static int DEFAULT_CONNECTION_TIMEOUT_MILLIS = 5000;
	private final static int DEFAULT_READ_TIMEOUT_MILLIS = 5000;

	public static final String CONN_TIMEOUT = "httpdownload.connect.timeout.millis";
	public static final String READ_TIMEOUT = "httpdownload.read.timeout.millis";

	@Override
	public void configure(JobConf job) {
		conf = job;
		jobOutputDir = job.get("mapred.output.dir");
		taskId = conf.get("mapred.task.id");

		if (conf.get(CONN_TIMEOUT) != null) {
			connTimeoutMillis = Integer.valueOf(conf.get(CONN_TIMEOUT));
		}
		if (conf.get(READ_TIMEOUT) != null) {
			readTimeoutMillis = Integer.valueOf(conf.get(READ_TIMEOUT));
		}
	}

	@Override
	public void map(LongWritable key, Text value, OutputCollector<Text, Text> output, Reporter reporter) throws IOException {
		Path httpDest = new Path(jobOutputDir, taskId + "_http_" + (file++));
		InputStream is = null;
		OutputStream os = null;
		try {
			URLConnection connection = new URL(value.toString()).openConnection();
			connection.setConnectTimeout(connTimeoutMillis);
			connection.setReadTimeout(connTimeoutMillis);
			is = connection.getInputStream();
			/*
				这个代码在分布式环境可以运行：
				os = FileSystem.get(conf).create(httpDest);
				但在伪分布式环境，需要改成下面的代码获取FileSystem
			*/
			os = httpDest.getFileSystem(conf).create(httpDest);
		    IOUtils.copyBytes(is, os, conf, true);
		} finally {
		      IOUtils.closeStream(is);
		      IOUtils.closeStream(os);
		}
		output.collect(new Text(httpDest.toString()), value);
	}

	@Override
	public void close() throws IOException {
	}
}
```

```java
public class HttpDownloadMapReduce {
	public static void main(String[] args) throws Exception {
		runJob(args[0], args[1]);
	}

	public static void runJob(String src, String dest) throws Exception {
		JobConf job = new JobConf();
		job.setJarByClass(HttpDownloadMap.class);

		Path destination = new Path(dest);
		// 适应伪分布式代码获取HDFS的情况
		FileSystem fs  = destination.getFileSystem(job);
		fs.delete(destination, true);
		job.setMapperClass(HttpDownloadMap.class);
		job.setMapOutputKeyClass(Text.class);
		job.setMapOutputValueClass(Text.class);
		FileInputFormat.setInputPaths(job, src);
		FileOutputFormat.setOutputPath(job, destination);
		JobClient.runJob(job);
	}
}
```

> [!warning] 易错点：伪分布式下 `FileSystem` 的获取方式
> 分布式环境用 `FileSystem.get(conf).create(httpDest)` 即可；**伪分布式必须改成 `httpDest.getFileSystem(conf).create(httpDest)`**（用 `Path` 自己反查文件系统），否则会拿到 local FS 而非 HDFS。
> 另外在 Eclipse 里跑时，参数**只能用全路径不能用相对路径**，否则 eclipse 会去本机路径找：
> - 输入：`hdfs://192.168.179.129:9000/user/Hadoop/http-download`
> - 输出：`hdfs://192.168.179.129:9000/user/Hadoop/http-download/output`

**小结**：**HDFS File Slurper 和 Oozie 是两种自动化机制**——前者负责把数据导入 HDFS，后者负责**定时启动**"导入 HDFS 的作业"或"处理数据的 MapReduce 作业"。

#### 2.2.3 从数据库中拉数据

- 现实：大部分组织的关键数据在**多个 OLTP 数据库**中，分析时通常定期复制到 OLAP 数据仓库。
- Hadoop 的两种角色：**① 替换数据仓库；② 作为结构化与非结构化数据之间的桥梁**。
- 两种导入机制：**① 使用内置 MapReduce 类（`DBInputFormat`）；② 使用一个工具（Sqoop）**。

##### 技术点 4 使用 MapReduce 将数据导入数据库

**问题**：关系库里有用户信息，Web 服务器日志已放到 HDFS，现在要分析二者关系——**如何把关系数据导入 HDFS**？
**解决方案**：使用 **`DBInputFormat`** 类；它还**拥有防止过多并发连接关系型数据库的机制**。

> [!info] 建议复习原书图表：DBInputFormat 数据流图（第 2 章 2.2.3）
> `Client --jdbc--> RDBMS`（①确定提取行数）→ `②启动 MapReduce 作业` → 多个 `DBInputFormat → Map → AvroOutputFormat`（③从数据库拉数据）→ `④写入 HDFS`。
> 核心结论：**DBInputFormat 先跑一次 COUNT 查询确定总行数并据此切分 input split**，再用每个 split 的边界条件去库里拉数据——所以**COUNT 查询与后续查询之间表若发生变化，就会出现重复记录**。

**关键点**：MapReduce 提供 `DBInputFormat` / `DBOutputFormat`，通过 **JDBC** 读写数据库。

**第 1 步：值类（Writable）**——`StockPriceWritable`，实现 `WritableComparable` + `Cloneable`：

```java
public class StockPriceWritable implements WritableComparable<StockPriceWritable>, Cloneable {
	String symbol;
	String date;
	double open;
	double high;
	double low;
	double close;
	int volume;
	double adjClose;

	public StockPriceWritable() {
	}

	public StockPriceWritable(String symbol, String date, double open, double high, double low, double close, int volume, double adjClose) {
		this.symbol = symbol;
		this.date = date;
		this.open = open;
		this.high = high;
		this.low = low;
		this.close = close;
		this.volume = volume;
		this.adjClose = adjClose;
	}

	@Override
	public void write(DataOutput out) throws IOException {
		WritableUtils.writeString(out, symbol);
		WritableUtils.writeString(out, date);
		out.writeDouble(open);
		out.writeDouble(high);
		out.writeDouble(low);
		out.writeDouble(close);
		out.writeInt(volume);
		out.writeDouble(adjClose);
	}

	@Override
	public void readFields(DataInput in) throws IOException {
		symbol = WritableUtils.readString(in);
		date = WritableUtils.readString(in);
		open = in.readDouble();
		high = in.readDouble();
		low = in.readDouble();
		close = in.readDouble();
		volume = in.readInt();
		adjClose = in.readDouble();
	}

	@Override
	public int compareTo(StockPriceWritable passwd) {
		return CompareToBuilder.reflectionCompare(this, passwd);
	}

	@Override
	public String toString() {
		return ToStringBuilder.reflectionToString(this, ToStringStyle.SHORT_PREFIX_STYLE);
	}
	// getter & setter

	public static StockPriceWritable fromLine(String line) throws IOException {
		CSVParser parser = new CSVParser();
		String[] parts = parser.parseLine(line);

		StockPriceWritable stock = new StockPriceWritable(
				parts[0], parts[1], Double.valueOf(parts[2]), Double.valueOf(parts[3]), Double.valueOf(parts[4]), Double.valueOf(parts[5]),
				Integer.valueOf(parts[6]), Double.valueOf(parts[7]));
		return stock;
	}
}
```

**第 2 步：DB bean**——继承上面的类并**实现 `DBWritable`**：

```java
public class StockRecord extends StockPriceWritable implements Writable, DBWritable {

	private final static SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd");
	// 表的列名组成的数组
	public static String[] fields = { "symbol", "quote_date", "open_price", "high_price", "low_price", "close_price", "volume", "adj_close_price" };

	/*
	 * DBWritable的readFields方法的实现，它提供了一个JDBC ResultSet作为参数
	 * 这个方法负责从表中读取和设置bean的值
	 */
	@Override
	public void readFields(ResultSet resultSet) throws SQLException {
		int idx = 2;
		setSymbol(resultSet.getString(idx++));
		setDate(sdf.format(resultSet.getDate(idx++)));
		setOpen(resultSet.getDouble(idx++));
		setHigh(resultSet.getDouble(idx++));
		setLow(resultSet.getDouble(idx++));
		setClose(resultSet.getDouble(idx++));
		setVolume(resultSet.getInt(idx++));
		setAdjClose(resultSet.getDouble(idx));
	}

	/*
	 * DBWritable的write方法的实现，它提供了一个JDBC PreparedStatement。
	 * 这个方法负责将bean属性写入statement
	 */
	@Override
	public void write(PreparedStatement statement) throws SQLException {
		int idx = 1;
		statement.setString(idx++, getSymbol());
		try {
			statement.setDate(idx++, new Date(sdf.parse(getDate()).getTime()));
		} catch (ParseException e) {
			throw new SQLException("Failed to convert String to date", e);
		}
		statement.setDouble(idx++, getOpen());
		statement.setDouble(idx++, getHigh());
		statement.setDouble(idx++, getLow());
		statement.setDouble(idx++, getClose());
		statement.setInt(idx++, getVolume());
		statement.setDouble(idx, getAdjClose());
	}
}
```

> [!warning] 易错点：`readFields` 从 `idx = 2` 开始，`write` 从 `idx = 1` 开始
> `readFields(ResultSet)` 里 **`int idx = 2`**——意味着 SELECT 结果的**第 1 列被跳过**（通常是 `id` 主键）；而 `write(PreparedStatement)` 是 `idx = 1`。两者**不对称是有意为之**，不是笔误。

**第 3 步：作业驱动**：

```java
public class DBImportMapReduce {
	public static void main(String[] args) {
	}

	/*
	 * MapReduce作业使用DBInputFormat来从关系数据库中导出数据到HDFS中
	 */
	public static void runJob(String mysqlJar, String output) throws Exception {
		Configuration conf = new Configuration();
		/*
		 * 使用helper类添加Mysql jar到分布式缓存中，这样map和
		 * reduce任务就可以访问这个jar包
		 */
		JobHelper.addJarForJob(conf, mysqlJar);
		// 数据库配置步骤
		DBConfiguration.configureDB(conf, "com.mysql.jdbc.Driver", "jdbc:mysql://localhost/sqoop_test"+"?user=hip_sqoop_user&password=password");
		JobConf job = new JobConf(conf);
		job.setJarByClass(DBImportMapReduce.class);
		Path outputPath = new Path(output);
		outputPath.getFileSystem(job).delete(outputPath, true);

		// 指定作业的InputFormat为DBInputFormat
		job.setInputFormat(DBInputFormat.class);
		// 指定输出格式为Avro
		job.setOutputForamt(AvroOutputFormat.class);
		AvroJob.setOutputSchema(job, Stock.SCHEMA$);
		job.set(AvroJob.OUTPUT_CODEC, SnappyCodec.class.getName());
		job.setMapperClass(Map.class);
		job.setNumReduceTasks(0); // 该作业只有map，没有reduce

	    job.setMapOutputKeyClass(AvroWrapper.class);
	    job.setMapOutputValueClass(NullWritable.class);
	    job.setOutputKeyClass(AvroWrapper.class);
	    job.setOutputValueClass(NullWritable.class);

	    FileOutputFormat.setOutputPath(job, outputPath);

	    /*
	     * 指定实现类StockRecord.class和查询语句以及要提取的行数
	     */
	    DBInputFormat.setInput(
	        job,
	        StockRecord.class,
	        "select * from stocks",
	        "SELECT COUNT(id) FROM stocks");

	    JobClient.runJob(job);
	}

	/*
	 * 将stock从Writable格式转换成Avro格式，并把转好后的Stock传输给Map
	 */
	public static class Map implements Mapper<LongWritable, StockRecord, AvroMapper<Stock>, NullWritable> {
		public void map(LongWritable key, StockRecord value, OutputCollector<AvroMapper<Stock>,NullWritable> output, Reporter reporter) throws Excpetion {
			output.collect(new AvroMapper<Stock>(writableToAvro(value)), NullWritable.get());
		}

	    public void close() throws IOException {
	    }

	    public void configure(JobConf job) {
	    }
	}

	  public static Stock writableToAvro(StockPriceWritable writable) {
		    Stock avro = new Stock();
		    avro.symbol = writable.getSymbol();
		    avro.date = writable.getDate();
		    avro.open = writable.getOpen();
		    avro.high = writable.getHigh();
		    avro.low = writable.getLow();
		    avro.close = writable.getClose();
		    avro.volume = writable.getVolume();
		    avro.adjClose = writable.getAdjClose();
		    return avro;
		  }
}
```

> [!warning] 原文笔误标注（共 3 处，照抄时务必改）
> 1. `job.setOutputForamt(AvroOutputFormat.class);` → 应为 **`setOutputFormat`**（`Foramt` 拼写错误）。
> 2. `throws Excpetion` → 应为 **`throws Exception`**。
> 3. 前文 `sluper.sh` → 应为 **`slurper.sh`**。

> [!note] 两个必须考虑的约束
> 1. **不要跑太多 map 任务**——成千上万的并发读库会导致数据库性能问题（呼应 2.1 要素⑥）。
> 2. **导入查询和计数查询必须等价（幂等）**——从"作业提交时执行初始 COUNT 查询"到"map 任务后续查询"之间存在**时间差**；若该表在此期间被 insert/delete，会**出现重复记录及潜在副作用**。**必须保证导入期间表不变。**

##### 技术点 5 使用 Sqoop 从 MySQL 导入数据

**动机**：技术点 4 需要写大量代码。**问题**：需要把关系数据加载到集群中，并确保写操作**高效且幂等**。**解决方案**：**Sqoop**。

**Sqoop 是什么**：关系数据库**导入导出系统**。导入时可写入 **HDFS / Hive / HBase**；也能执行导出。
**导入分两个动作**：**① 连接数据源收集元数据（metadata）；② 启动一个 MapReduce 作业执行真正的导入**。

> [!info] 建议复习原书图表：Sqoop 导入架构图（第 2 章 2.2.3）
> `Client --①Run import--> Sqoop --②Pull metadata--> RDBMS`；`Sqoop --③Launch MapReduce Job--> Map(Sqoop)×N --④Pull data from database--> RDBMS`，`--⑤write to data sink--> Data Sink (HDFS、Hive、HBase)`。
> 核心结论：**Sqoop 客户端只拉元数据并"发射"作业，真正的数据搬运由 N 个并行的 Sqoop map 完成**——因此**并行度就是 map 数，直接决定对源库的压力**。

**两类连接器（connector）**：

| 连接器 | 机制 | 支持的 DB |
|---|---|---|
| **通用连接器** | 常规 JDBC 读写 | MySQL、PostgreSQL、Oracle、SQL Server、DB2 |
| **快速连接器** | 使用**数据库专有的批处理机制**进行高效导入 | **仅** MySQL、PostgreSQL |

**安装（需先启动 Hadoop）**：

```bash
#sqoop
export SQOOP_HOME=/opt/modules/sqoop-1.3.0
export PATH=$JAVA_HOME/bin:$HADOOP_HOME/bin:$FLUME_HOME/bin:$OOZIE_HOME/bin:$M2_HOME/bin:$SQOOP_HOME/bin:$PATH
```

**基本导入命令**：

```bash
$ sqoop import --username hip_sqoop_user --password password connect jdbc:mysql://localhost/sqoop_test --table stocks
```

> [!warning] 易错点：命令行带密码 = 泄密
> 把数据库密码作为脚本参数**不好**——脚本运行时通过 **`ps` 命令就能看到密码**，写在 shell 文件里同理（文件被读即泄密）。
> **正确做法**：写进 Sqoop **选项文件**，并 `chmod 700` 只让自己可读。

```bash
$ cat > ~/.sqoop_import_options.txt << EOF
import
--username
hip_sqoop_user
--password
password
EOF
$ chmod 700 ~/.sqoop_import_options.txt
```

```bash
# 默认 Sqoop 用表名决定 HDFS 目的地；重跑会因目录已存在而失败，先删
$ hadoop fs -rmr stocks
$ sqoop --options-file ~/.sqoop_import_options.txt  --connect jdbc:mysql://localhost/sqoop_test --table stocks
```

**导入数据格式选项**：

| 参数 | 说明 |
|---|---|
| `--as-avrodatafile` | 输出为 Avro 文件 |
| `--as-sequencefile` | 输出为 SequenceFile |
| `--as-textfile` | **默认**，输出为 CSV 文本文件 |

```bash
$ hadoop -fs -rmr stocks
$ sqoop --options-file ~/.sqoop_import_options.txt
   --as-avrodatafile
   --compress
   --compression-codec org.apache.hadoop.io.compress.SnappyCodec
  --connect jdbc:mysql://localhost/sqoop_test
   --table stocks
```

> [!warning] 两个坑
> 1. 命令行上的**压缩选项必须事先在配置文件和 `core-site.xml` 的 `io.compression.codecs` 中定义**；**Snappy 需要安装 Hadoop 本地库**（native libs）。
> 2. **不建议使用 SequenceFile**：没有通用方法访问其中的数据，需要**继承 `Writable` 写访问类**。可以用 Sqoop 代码生成器生成源码，但**升级 Sqoop 后代码生成器会变，旧版生成的类需要重写适配**。

**按查询导入子集**（把 2007 年 Apple 和 Google 的股票导入自定义 HDFS 目录）：

```bash
$ hadoop fs -rmr 2007-stocks
$ GLOBIGNORE=*      # 关闭 Bash 通配符 "*" 展开，下一行 SQL 才会正确
$ read -d '' query << "EOF"
select * from stocks
where symbol in ('AAPL', 'goog')
	and quote_date between '2007-01-01' AND '2007-12-31'
	AND $CONDITIONS
EOF
$ sqoop --options-file ~/.sqoop_import_options.txt
  --query "$query"
  --split-by id
  --target-dir /user/Hadoop/2007-stocks
  --connect jdbc:mysql://localhost/sqoop_test
```

> [!note] 核心考点：`$CONDITIONS` 宏
> Sqoop 的宏 **`$CONDITIONS` 必须放在 `where` 语句中使用**，Sqoop 会在运行时把它替换成 **`LIMIT` 和 `OFFSET`** 选项，从而实现多个 map 之间的数据切分。`--split-by id` 指定按哪一列切分。

> [!warning] 语料缺失提示
> 本章语料在**最后一条 Sqoop 命令处截断**（`--connect jdbc:mysql://localhost/sqoop_test` 之后内容缺失），**后续内容（如有 Sqoop 导出、增量导入等）原文未提供，此处不补写**。
> 另外原文示例中 SQL 有拼写错误：`select * from stocls`（应为 `stocks`）、`quote_datae`（应为 `quote_date`）、`between ''2007-01-01'`（多一个引号）——**已在上面代码块中修正并在此标注**。

> [!question] 第 2 章自测
> 1. 2.1 的七个设计要素，能不看书列全吗？其中哪一条直接导致了"必须做小文件汇总"？
> 2. 为什么日志必须用"推送"而不是 MapReduce "拉取"？
> 3. Flume 三级可靠性（E2E/DFO/BE）和三级可用性（None/手动/自动）分别是什么？组合出几种 AgentSink？
> 4. HFS 的"写 → 验证 → 才搬走源文件"顺序为什么是幂等性的关键？`COMPRESSION_CODEC` / `VERIFY` 怎么配？
> 5. Oozie 的 `nominalTime` 与实际执行时间有什么区别？为什么把 `start` 设成昨天？
> 6. `hadoop is not allowed to impersonate hadoop` 的根因和修复方式？改哪个文件？要不要重启？
> 7. `DBInputFormat` 的 `readFields` 为什么从 `idx=2` 开始？COUNT 查询与导入查询之间的时间差会带来什么问题？
> 8. Sqoop 为什么不该在命令行里写密码？`$CONDITIONS` 必须放在哪？为什么不建议用 SequenceFile？

---

## 第 3 章 处理文本文件以及其他格式文件

> [!abstract] 本章主线
> [[MapReduce]] 不只处理日志这种简单文本，也能处理 XML / JSON / 二进制序列化格式。本章的核心是**"谁来负责把字节流切成一条条记录"**——答案就是 **InputFormat** + **RecordReader**（输入侧）和 **OutputFormat** + `RecordWriter`（输出侧）。
> 全章围绕两个挑战展开：**① 需要能读写特殊序列化格式的类；② 这些类必须能把大文件**分割（splittable）**，否则 map 无法并行。**

> [!warning] 语料编号异常（如实标注，不替原文圆过去）
> 语料中 "**3.3 处理常见的序列化格式**"（含技术点 12 XML）出现在 **3.2.2 JSON 之前**；而后面又出现一个 "**3.3 大数据的序列化格式**"。
> 依据上下文（3.2.2 JSON 必定归属于 3.2），本笔记按**逻辑结构**编排为：**3.2 处理常见的序列化格式 → 3.2.1 XML → 3.2.2 JSON → 3.3 大数据的序列化格式**。语料原文的第一处 "3.3" 应为 "3.2" 之误，此处显式标注。

### 3.1 了解 MapReduce 中的输入和输出

**问题设定**：你的 XML 可能存放在多个 FTP 服务器上，文本日志可能在中央 Web 服务器或 HDFS 的 Lucene 索引中——MapReduce 如何透过**不同的存储机制**读取**不同序列化结构**的文件？
答案：靠 `InputFormat` / `RecordReader` / `OutputFormat` / `RecordWriter` 这四组**可插拔**的抽象。

> [!info] 建议复习原书图表：MapReduce 高层次数据流图（第 3 章 3.1）
> 一条主干：`InputFormat.getSplits → Create Split → Read Split (RecordReader.nextKeyValue) → Mapper.map (k,v) → Partitioner.getPartition → Reducer.reduce (k, list(v)) → RecordWriter.write → Output`。
> 核心结论：**Map 阶段由 InputFormat 决定并行度（split 数 = map 数），Reduce 阶段由 `mapred.reduce.tasks` 决定并行度**——这是两个完全不同的控制旋钮。中间那段（partition → shuffle → sort）被书中称为"数据漏斗"。

#### 3.1.1 数据输入

两个类的分工（必背）：

| 类 | 职责 |
|---|---|
| **InputFormat** | ① 为 map 的输入 key/value **定义数据类型**；② 指定**如何分割输入数据**（`getSplits`）；③ 指定 `RecordReader` 实例如何从源读取数据 |
| **RecordReader** | 从 **input split** 中读取数据，把每条记录转成 `key/value` 对传给 map |

```java
// Map输入的键和值类型
public interface InputFormat<K, V> {
	InputSplit[] getSplits(JobConf job, int numSplits) throws IOException;   // 分割输入数据，转换成InputSplit列表
	public abstract RecordReader<K, V> createRecordReader(InputSplit paramInputSplit, TaskAttemptContext paramTaskAttemptContext) throws IOException,
			InterruptedException;                                            // 创建RecordReader从作业输入中读取数据
}
```

> [!note] 核心考点：split 与并行度
> **每个 input split 由一个单一的 map 任务执行**。如果 `InputFormat` **不能创建多个 input split**，那么整个文件将**单线程处理**——这就是"不可分割格式（如 gzip、XML 整体）"性能灾难的根源。

```java
// <K,V>定义map输入键和值的类型
public abstract class RecordReader<KEYIN, VALUEIN> implements Closeable {
	// 初始化，这可能涉及需要在一个文件中定位，并确定下一个记录的逻辑起点
   public abstract void initialize(InputSplit split,TaskAttemptContext context) throws IOException, InterruptedException;
   // 读取下一个记录的文件，并返回一个标志确定是否已经达到分片结尾
   public abstract  boolean nextKeyValue() throws IOException, InterruptedException;
   // 返回当前记录的键
   public abstract KEYIN getCurrentKey() throws IOException, InterruptedException;
   // 返回当前记录的值
   public abstract VALUEIN getCurrentValue() throws IOException, InterruptedException;
   // 返回当前读的进度
   public abstract float getProgress() throws IOException, InterruptedException;
   // 关闭所有与数据源关联的资源
   public abstract void close() throws IOException;
}
```

- **每个 input split 通常创建一个任务，且每个任务都有一个独立的 RecordReader**。

#### 3.1.2 数据输出

| 类 | 职责 |
|---|---|
| **OutputFormat** | ① 检查与作业输出相关的信息（`checkOutputSpecs`）；② 提供 `RecordWriter`；③ 指定一个 **OutputCommitter** |
| **RecordWriter** | 把 reduce 的输出结果写入目标数据接收器（data sink） |
| **OutputCommitter** | 允许执行写操作，然后使**任务和/或作业持久化** |

```java
// <K,V>定义reduce的输入键和值的类型
public abstract class OutputFormat<K, V> {
	// 创建一个RecordWriter实例将数据写入到目标
	public abstract RecordWriter<K, V> getRecordWriter(TaskAttemptContext paramTaskAttemptContext) throws IOException, InterruptedException;
	// 验证与MapReduce作业相关联的输出信息是否正确
	public abstract void checkOutputSpecs(JobContext paramJobContext) throws IOException, InterruptedException;
	// 获取相关OutputCommitter。当所有任务成功和作业完成后，OutputCommitter负责在"最后"将结果输出
	public abstract OutputCommitter getOutputCommitter(TaskAttemptContext paramTaskAttemptContext) throws IOException, InterruptedException;
}
```

```java
// <k,v>定义reduce输出键和值的类型
public abstract class RecordWriter<K, V> {
	  // 将一个逻辑键/值对写到目标接收器
	  public abstract void write(K key, V value) throws IOException, InterruptedException;
	  // 清理任何与目标数据接收器相关的资源
	  public abstract void close(TaskAttemptContext context) throws IOException, InterruptedException;
}
```

> [!warning] 易错点：只有 map 的作业也要 OutputFormat
> **在只有 map、没有 reduce 的作业中，最终结果仍然使用 `OutputFormat` 和 `RecordWriter` 直接写入数据接收器**——不要以为没有 reduce 就不需要输出格式。

> [!note] reduce 个数的取值优先级
> reduce 任务个数由 **`mapred.reduce.tasks`** 决定：**客户端显式设置 > `mapred-site.xml` > `mapred-default.xml`**。
> 而 **map 端个数由 InputFormat 决定**（不由配置直接指定）。

### 3.2 处理常见的序列化格式

（对应语料中原标为 "3.3 处理常见的序列化格式" 的部分，见章首编号异常说明）

> [!tip] 两个挑战（章首原文）
> 1. MapReduce **没有**能读写 XML/JSON 这类特殊序列化格式的类。
> 2. 即使有，它也必须**能把大文件分割**，否则 map 无法并行读取。

#### 3.2.1 XML（技术点 12 MapReduce 和 XML）

**为什么难**：MapReduce 与处理文本的 InputFormat 绑定时**并不支持 XML**；**XML 格式中没有同步标记（sync marker）**，所以并行处理单个大 XML 文件很棘手。

**问题**：需要在 MapReduce 中处理大 XML 文件，能分割、能并行处理分片。
**解决方案**：**Mahout 的 `XmlInputFormat`** 结合 MapReduce 处理 HDFS 中的 XML；它读取**被特定开始/结束标签分割**的 XML。本技术还包含**如何输出 XML**。

**`XmlInputFormat` + `XmlRecordReader`**：

```java
public class XmlInputFormat extends TextInputFormat {
  public static final String START_TAG_KEY = "xmlinput.start";
  public static final String END_TAG_KEY = "xmlinput.end";

  @Override
  public RecordReader<LongWritable, Text> createRecordReader(
      InputSplit split, TaskAttemptContext context) {
    try {
      return new XmlRecordReader((FileSplit) split,
          HadoopCompat.getConfiguration(context));
    } catch (IOException ioe) {
      return null;
    }
  }

  public static class XmlRecordReader extends RecordReader<LongWritable, Text> {

    private final byte[] startTag;
    private final byte[] endTag;
    private final long start;
    private final long end;
    private final FSDataInputStream fsin;
    private final DataOutputBuffer buffer = new DataOutputBuffer();
    private LongWritable currentKey;
    private Text currentValue;

    public XmlRecordReader(FileSplit split, Configuration conf) throws IOException {
      startTag = conf.get(START_TAG_KEY).getBytes("UTF-8");
      endTag = conf.get(END_TAG_KEY).getBytes("UTF-8");
	  // 打开split并定位到开始位置
      start = split.getStart();
      end = start + split.getLength();
      Path file = split.getPath();
      FileSystem fs = file.getFileSystem(conf);
      fsin = fs.open(split.getPath());
      fsin.seek(start);
    }

    @Override
    public boolean nextKeyValue()
        throws IOException, InterruptedException {
      currentKey = new LongWritable();
      currentValue = new Text();
      return next(currentKey, currentValue);
    }

	// 告诉被搜索文件中的XML的开始和结束标签的正确顺序
    private boolean next(LongWritable key, Text value)
        throws IOException {
      if (fsin.getPos() < end && readUntilMatch(startTag, false)) {
        try {
          buffer.write(startTag);
          if (readUntilMatch(endTag, true)) {
            key.set(fsin.getPos());
            value.set(buffer.getData(), 0, buffer.getLength());
            return true;
          }
        } finally {
          buffer.reset();
        }
      }
      return false;
    }

    @Override
    public void close() throws IOException {
      fsin.close();
    }

    @Override
    public float getProgress() throws IOException {
      return (fsin.getPos() - start) / (float) (end - start);
    }

    private boolean readUntilMatch(byte[] match, boolean withinBlock)
        throws IOException {
      int i = 0;
      while (true) {
        int b = fsin.read();
        // end of file:
        if (b == -1) {
          return false;
        }
        // save to buffer:
        if (withinBlock) {
          buffer.write(b);
        }

        // check if we're matching:
        if (b == match[i]) {
          i++;
          if (i >= match.length) {
            return true;
          }
        } else {
          i = 0;
        }
        // see if we've passed the stop point:
        if (!withinBlock && i == 0 && fsin.getPos() >= end) {
          return false;
        }
      }
    }

    @Override
    public LongWritable getCurrentKey()
        throws IOException, InterruptedException {
      return currentKey;
    }

    @Override
    public Text getCurrentValue()
        throws IOException, InterruptedException {
      return currentValue;
    }

    @Override
    public void initialize(InputSplit split,
                           TaskAttemptContext context)
        throws IOException, InterruptedException {
    }

  }
}
```

> [!note] 核心考点：`readUntilMatch` 的 `withinBlock` 双语义
> - `readUntilMatch(startTag, false)`：**不缓存**字节（`withinBlock=false`），只往前扫直到遇到开始标签；并且**一旦越过 split 的 `end` 就放弃**（保证不越界读到下一个 split 的记录）。
> - `readUntilMatch(endTag, true)`：**缓存**字节到 buffer（`withinBlock=true`），并且**允许越过 split 边界**——这正是"记录被 split 切断时仍能读完整条 XML 元素"的关键。

**MapReduce 作业（解析 Hadoop 的 `*-site.xml` 风格 property）**：

```java
public class HadoopPropertyXMLMapReduce {
	public static class Map extends Mapper<LongWritable, Text, Text, Text> {

		/*
		 * Map接收一个实例，这个实例包含了开始与结束标签(在runJob中设置的)之间的数据字符串
		 * 使用XMLStreamReader解析器提取每个属性的key和value
		 */
		@Override
		protected void map(LongWritable key, Text value, Mapper.Context context) throws IOException {
			String document = value.toString();
			try {
				XMLStreamReader reader = XMLInputFactory.newFactory().createXMLStreamReader(new ByteArrayInputStream(document.getBytes()));
		        String propertyName = "";
		        String propertyValue = "";
		        String currentElement = "";
		        while (reader.hasNext()) {
		        	int code = reader.next();
		            switch (code) {
		            case START_ELEMENT:
		              currentElement = reader.getLocalName();
		              break;
		            case CHARACTERS:
		              if (currentElement.equalsIgnoreCase("name")) {
		                propertyName += reader.getText();
		              } else if (currentElement.equalsIgnoreCase("value")) {
		                propertyValue += reader.getText();
		              }
		              break;
		          }
		        }
		        reader.close();
		        context.write(propertyName.trim(), propertyValue.trim());
			} catch(Exception e) {
				;
			}
		}
	}

	public static void main(String[] args) throws Exception {
		runJob(args[0], args[1]);
	}

	public void runJob(String input, String output) throws Exception {
		Configuration conf = new Configuration();
	    conf.set("key.value.separator.in.input.line", " ");
	    conf.set("xmlinput.start", "<property>");
	    conf.set("xmlinput.end", "</property>");

	    Job job = new Job(conf);
	    job.setJarByClass(HadoopPropertyXMLMapReduce.class);
	    job.setOutputKeyClass(Text.class);
	    job.setOutputValueClass(Text.class);
	    job.setMapperClass(Map.class);
	    job.setInputFormatClass(XMLInputFormat.class);
	    job.setNumReduceTasks(0);
	    job.setOutputFormatClass(TextOutputFormat.class);

	    FileInputFormat.setInputPaths(job, new Path(input));
	    Path outPath = new Path(output);
	    FileOutputFormat.setOutputPath(job, outPath);
	    outPath.getFileSystem(conf).delete(outPath, true);

	    job.waitForCompletion(true);
	}
}
```

**写入 XML**：利用 reduce 的 **`setup` / `cleanup` 回调**输出根元素的开始/结束标记。

```java
// 使用reduce类输出开始和结束标记
public class SimpleXmlOutputMapReduce {
	public static class Reduce extends Reducer<Text, Text, Text, Text> {

		// 写入根元素开始标记
		@Override
		protected void setup(Context context) throws IOException, InterruptedException {
			context.write(new Text("<configuration>"), null);
		}

		// 写入根元素的结束标记
		@Override
		protected void cleanup(Context context) throws IOException, InterruptedException {
			context.write(new Text("</configuration>"), null);
		}

		private Text outputKey = new Text();

		public void reduce(Text key, Iterable<Text> values, Context context) throws IOException, InterruptedException {
			for (Text value : values) {
				// 在reduce方法里为每个键值对构造一个子XML元素
				outputKey.set(constructPropertyXml(key, value));
				// 写入xml
				context.write(outputKey, null);
			}
		}

		public static String constructPropertyXml(Text name, Text value) {
			StringBuilder sb = new StringBuilder();
			sb.append("<property><name>").append(name).append("</name><value>").append(value).append("</value></property>");
			return sb.toString();
		}
	}
}
```

> [!warning] 易错点：XML 输出的局限
> 用 `setup`/`cleanup` 写根标签的做法**只在单 reduce（或你接受每个 reduce 输出一个不完整 XML）时成立**。多个 reduce 会产生 N 份 `<configuration>` 包裹的片段——这是**手搓 XML 输出的内在限制**，不是 bug。

#### 3.2.2 JSON（技术点 13 MapReduce 和 JSON）

**两个问题**：① MapReduce 没有处理 JSON 的 InputFormat；② 如何分割 JSON。

> [!note] 核心考点：JSON 为什么比 XML 更难分割
> 要在文件中设置偏移量来确定下一个 JSON 元素的起点，但 **JSON 是一种分层数据格式，相同的元素名可以在很多层中出现**；与 XML 相比**没有开始和结束标记**，因此更难分割。

**问题**：需要处理 JSON 并确保**并发读取 + 输入可分割**。
**解决方案**：开源方案 **`LzoJsonInputFormat`**。

- `LzoJsonInputFormat` 可以读 JSON，但**要求输入文件必须是 LZOP 压缩文件**；可以客制化该代码，去掉 LZOP 压缩要求。
- 本书给出的简化方案：**假设每个 JSON 记录单独占一行**，自定义 `JsonInputFormat`：内部用**内置的 `LineRecordReader`** 读每行，再用 `decodeLineToJson` 把每行转成 `MapWritable`（key/value 都是 `Text` 的 map，对应 JSON 元素的 key/value）。

```java
public class JsonInputFormat extends FileInputFormat<LongWritable, MapWritable> {

	private static final Logger log = LoggerFactory.getLogger(JsonInputFormat.class);

	@Override
	public RecordReader<LongWritable, MapWritable> createRecordReader(InputSplit split, TaskAttemptContext context) {
		return new JsonRecordReader();
	}

	@Override
	protected boolean isSplitable(JobContext context, Path file) {
		CompressionCodec codec = new CompressionCodecFactory(HadoopCompat.getConfiguration(context)).getCodec(file);
		return codec == null;
	}

	public static class JsonRecordReader extends RecordReader<LongWritable, MapWritable> {
		private static final Logger LOG = LoggerFactory.getLogger(JsonRecordReader.class);

		private LineRecordReader reader = new LineRecordReader();

		private final Text currentLine_ = new Text();
		private final MapWritable value_ = new MapWritable();
		private final JSONParser jsonParser_ = new JSONParser();

		@Override
		public void initialize(InputSplit split, TaskAttemptContext context) throws IOException, InterruptedException {
			reader.initialize(split, context);
		}

		@Override
		public synchronized void close() throws IOException {
			reader.close();
		}

		@Override
		public LongWritable getCurrentKey() throws IOException, InterruptedException {
			return reader.getCurrentKey();
		}

		@Override
		public MapWritable getCurrentValue() throws IOException, InterruptedException {
			return value_;
		}

		@Override
		public float getProgress() throws IOException, InterruptedException {
			return reader.getProgress();
		}

		@Override
		public boolean nextKeyValue() throws IOException, InterruptedException {
			// 遍历所有key，并将key和value导入到MapWritable(value_)中
			while (reader.nextKeyValue()) {
				value_.clear();
				if (decodeLineToJson(jsonParser_, reader.getCurrentValue(), value_)) {
					return true;
				}
			}
			return false;
		}

		public static boolean decodeLineToJson(JSONParser parser, Text line, MapWritable value) {
			log.info("Got string '{}'", line);
			try {
				// 将每行解析成一个JSON对象
				JSONObject jsonObj = (JSONObject) parser.parse(line.toString());
				for (Object key : jsonObj.keySet()) {
					Text mapKey = new Text(key.toString());
					Text mapValue = new Text();
					if (jsonObj.get(key) != null) {
						mapValue.set(jsonObj.get(key).toString());
					}

					value.put(mapKey, mapValue);
				}
				return true;
			} catch (ParseException e) {
				LOG.warn("Could not json-decode string: " + line, e);
				return false;
			} catch (NumberFormatException e) {
				LOG.warn("Could not parse field into number: " + line, e);
				return false;
			}
		}
	}
}
```

```java
public final class JsonMapReduce {
	private static final Logger log = LoggerFactory.getLogger(JsonMapReduce.class);

	public static class Map extends Mapper<LongWritable, MapWritable, Text, Text> {

		@Override
		protected void map(LongWritable key, MapWritable value, Context context) throws IOException, InterruptedException {

			for (java.util.Map.Entry<Writable, Writable> entry : value.entrySet()) {
				context.write((Text) entry.getKey(), (Text) entry.getValue());
			}
		}
	}

	public static void main(String... args) throws Exception {
		runJob(args[0], args[1]);
	}

	public static void runJob(String input, String output) throws Exception {
		Configuration conf = new Configuration();
		Job job = new Job(conf);
		job.setJarByClass(JsonMapReduce.class);
		job.setOutputKeyClass(Text.class);
		job.setOutputValueClass(Text.class);
		job.setMapperClass(Map.class);
		job.setInputFormatClass(JsonInputFormat.class);
		job.setNumReduceTasks(0);
		job.setOutputFormatClass(TextOutputFormat.class);

		FileInputFormat.setInputPaths(job, new Path(input));
		Path outPath = new Path(output);
		FileOutputFormat.setOutputPath(job, outPath);
		outPath.getFileSystem(conf).delete(outPath, true);

		job.waitForCompletion(true);
	}
}
```

> [!warning] 易错点：`isSplitable` 与压缩
> 两个自定义 InputFormat（JSON 与后面 CSV）都写了 `return codec == null;`——**压缩文件不可分割**（LZOP 除外，但常规 InputFormat 处理不了可分割 LZOP，需要专门的 LZOP InputFormat）。**这一行是"能不能并行"的开关。**

### 3.3 大数据的序列化格式

**需求**：处理大数据集时需要**紧凑的序列化格式**，且**支持分割 + 模式演变（schema evolution）**。

#### 3.3.1 比较 SequenceFiles、Protocol Buffers、Thrift 和 Avro

| 格式 | 优势 | 缺点 / 在 Hadoop 中的地位 |
|---|---|---|
| **SequenceFile** | 在 [[MapReduce]] / **Pig** / Hive 中被很好集成 | **缺少代码生成器和版本控制**（不支持版本兼容） |
| **Protocol Buffers** | 支持**版本控制** + **紧凑的二进制格式** | **MapReduce 不支持**由 PB 序列化生成的文件（需 Elephant Bird 包装） |
| **Thrift** | 数据序列化 **+ RPC** 框架；支持 JSON 和二进制编码 | **在 MapReduce 中不支持本地数据序列化格式** |
| **Avro** | **最适合作为 Hadoop 的数据序列化框架** | — |

> [!note] 记忆锚点（一句话排序）
> **Avro 第一，SequenceFile 次之**，PB/Thrift 需要 Elephant Bird 桥接。判断标准是三件事：**能否分割、有无代码生成、能否 schema 演变**。

#### 3.3.2 SequenceFile

- **可分割的二进制文件格式**，以 key/value 对存储；**所有 SequenceFile 共享相同的 header 格式**：

```
Version
———
key class name
————
value class name
————
Is compressed
————
Is block compressed
————
Compression codec
————
Meatadata
————
Sync
```

**三种类型（按压缩方式区分，各有对应 Writer 类）**：

| 类型 | Writer 类 | 机制与评价 |
|---|---|---|
| **未压缩** | `SequenceFile.Writer` | 对压缩文件而言没有优势 |
| **Record 压缩** | `SequenceFile.RecordCompressWriter` | 一条记录加入时**即刻压缩并写入**；**压缩比例受限**。Record 压缩与未压缩的区别**只是值被压缩** |
| **Block 压缩** | `SequenceFile.BlockCompressWriter` | **默认块大小与 **HDFS** 块大小相同**；**高效**——**整个块被压缩**，而不是在记录层压缩；数据直到达到块大小才被压缩 |

- **只用一种 Reader 类 `SequenceFile.Reader`** 就能读这三种类型。Writer 是抽象的，通过 **`SequenceFile.createWriter`** 构造不同 Writer。

> [!note] 核心考点：为什么 SequenceFile 可分割
> 因为**基于记录的文件和基于块的文件中，大约每间隔 6KB 就会写入一个同步标记（sync marker）**。这个数字（**6KB**）值得记。

##### 技术点 14 处理 SequenceFile

**动机**：处理含复杂类型（list、dictionaries）的文本很棘手；直接处理大型文本文件还意味着**需要自己管理压缩**。
**问题**：需要处理**复杂数据结构的结构化文件格式**，并**支持压缩和分割**。
**解决方案**：使用 SequenceFile 文件格式（在 MapReduce 和独立应用中都用）。

**Step 1：Writable 值类**（此处为 `StockPriceWritable`，与第 2 章同名类一致）：

```java
public class StockPriceWritable implements WritableComparable<StockPriceWritable>, Cloneable {
	String symbol;
	String date;
	double open;
	double high;
	double low;
	double close;
	int volume;
	double adjClose;

	public StockPriceWritable() {
	}

	public StockPriceWritable(String symbol, String date, double open, double high, double low, double close, int volume, double adjClose) {
		this.symbol = symbol;
		this.date = date;
		this.open = open;
		this.high = high;
		this.low = low;
		this.close = close;
		this.volume = volume;
		this.adjClose = adjClose;
	}

	@Override
	public void write(DataOutput out) throws IOException {
		/*
		 * 这些字段以字节方式写入输出流
		 */
		WritableUtils.writeString(out, symbol);
		WritableUtils.writeString(out, date);
		out.writeDouble(open);
		out.writeDouble(high);
		out.writeDouble(low);
		out.writeDouble(close);
		out.writeInt(volume);
		out.writeDouble(adjClose);
	}

	@Override
	public void readFields(DataInput in) throws IOException {
		/*
		 * 以字节方式读取这些字段到Writable的类成员属性中。注：
		 * 该方法是以写入时的同样顺序进行读取的
		 */
		symbol = WritableUtils.readString(in);
		date = WritableUtils.readString(in);
		open = in.readDouble();
		high = in.readDouble();
		low = in.readDouble();
		close = in.readDouble();
		volume = in.readInt();
		adjClose = in.readDouble();
	}

	@Override
	public int compareTo(StockPriceWritable passwd) {
		return CompareToBuilder.reflectionCompare(this, passwd);
	}

	@Override
	public String toString() {
		return ToStringBuilder.reflectionToString(this, ToStringStyle.SHORT_PREFIX_STYLE);
	}

	/*
	 * 该方法对于CSV中每一行生成一个StockPriceWritable对象。这里采用开源
	 * OPENCSV项目来解析CSV格式
	 */
	public static StockPriceWritable fromLine(String line) throws IOException {
		CSVParser parser = new CSVParser();
		String[] parts = parser.parseLine(line);

		StockPriceWritable stock = new StockPriceWritable(
				parts[0], parts[1], Double.valueOf(parts[2]), Double.valueOf(parts[3]), Double.valueOf(parts[4]), Double.valueOf(parts[5]),
				Integer.valueOf(parts[6]), Double.valueOf(parts[7]));
		return stock;
	}

	// getter & setter
}
```

> [!warning] 易错点：`readFields` 的读取顺序
> 必须**与 `write` 完全相同的顺序**读取字段。这是手写 Writable 最常见的 bug 来源——顺序错一位，后面的字段全部错位且不报错。

**Step 2：写 SequenceFile**（块级压缩 + `DefaultCodec`）：

```java
public class SequenceFileStockWriter {

	public static void main(String... args) throws IOException {
		write(new File(args[0]), new Path(args[1]));
	}

	/*
	 * 用于创建SequenceFile代码。从本地磁盘读取股票代码，创建StockPriceWritable类 并将其写入SequenceFile
	 */
	public static void write(File inputFile, Path outputPath) throws IOException {
		Configuration conf = new Configuration();
		FileSystem fs = FileSystem.get(conf);
		/*
		 * 创建一个新的SequenceFile Writer，指定想要的块级压缩。还要设置你要写的键和值，本例中是Text和StockPriceWritable
		 * 任何Hadoop的压缩解码器都可以使用SequenceFile
		 */
		SequenceFile.Writer writer = SequenceFile.createWriter(fs, conf, outputPath, Text.class, StockPriceWritable.class,
				SequenceFile.CompressionType.BLOCK, new DefaultCodec());
		try {
			// 创建key
			Text key = new Text();
			for (String line: FileUtils.readLines(inputFile)) {
				// 创建StockPriceWritable实例
				StockPriceWritable stock = StockPriceWritable.fromLine(line);
				key.set(stock.getSymbol());
				// 追加记录到SequenceFile
				writer.append(key, stock);
			}
		} finally {
			writer.close();
		}
	}
}
```

**Step 3：读 SequenceFile**：

```java
public class SequenceFileStockReader {
	public static void main(String... args) throws IOException {
		read(new Path(args[0]));
	}

	public static void read(Path inputPath) throws IOException {
		Configuration conf = new Configuration();
		FileSystem fs = FileSystem.get(conf);
		/* 创建一个SequenceFile Reader，可以从SequenceFile中读取记录
		 * 注意，不需要在文件中指定使用的块级压缩或者是文件中的键值类型
		 */
		SequenceFile.Reader reader = new SequenceFile.Reader(fs, inputPath, conf);
		try {
			Text key = new Text();
			StockPriceWritable value = new StockPriceWritable();
			while (reader.next(key, value)) {
				// reader中的next方法直到文件结束前都会返回true，同时还会设置键和值
				System.out.println(key+", "+value);
			}
		} finally {
			reader.close();
		}
	}
}
```

**Step 4：MapReduce 处理 SequenceFile**（`SequenceFileInputFormat` / `SequenceFileOutputFormat`）：

```java
/*
 * 在MapReduce中处理这个SequenceFile文件，它读入该文件，并写出内容相同的文件
 * 使用SequenceFileInputFormat和SequenceFileOutputFormat即可。
 */
public class SequenceFileStockMapReduce {
	public static void main(String... args) throws Exception {
		runJob(args[0], args[1]);
	}

	public static void runJob(String input, String output) throws Exception {
		Configuration conf = new Configuration();
		Job job = new Job(conf);
		job.setJarByClass(SequenceFileStockMapReduce.class);
		job.setOutputKeyClass(Text.class);
		job.setOutputValueClass(StockPriceWritable.class);
		job.setInputFormatClass(SequenceFileInputFormat.class);
		job.setOutputFormatClass(SequenceFileOutputFormat.class);
		 // 表示要压缩输出
		SequenceFileOutputFormat.setCompressOutput(job, true);
		// 块级压缩(也可以设置为RECORD、BLOCK或NONE)
		SequenceFileOutputFormat.setOutputCompressionType(job, SequenceFile.CompressionType.BLOCK);
		/*
		 * 设置将要使用的压缩解码器，使用默认的编码器，它使用zip和gzip文件格式的DEFLATE压缩算法
		 */
		SequenceFileOutputFormat.setOutputCompressorClass(job, DefaultCodec.class);

		FileInputFormat.setInputPaths(job, new Path(input));
		Path outPath = new Path(output);
		FileOutputFormat.setOutputPath(job, outPath);
		outPath.getFileSystem(conf).delete(outPath, true);

		job.waitForCompletion(true);
	}
}
```

**运行与验证**：

```bash
bin/run.sh com.manning.hip.ch3.seqfile.SequenceFileStockMapReduce stocks.seqfile hdfs://hadoop-master:9000/output
# ① 需要在当前执行目录下建立 target 文件夹，放入 hadoop-book-1.0.0-SNAPSHOT-jar-with-dependencies.jar
# ② 使用全路径 hdfs://hadoop-master:9000/output

# 如何确认输出确实是 SequenceFile：前3个字节是 SEQ，第4个字节是版本号，随后是 key 和 value 类名
$ hadoop fs -cat output/part*
SEQorg.apache.hadoop.io.Text&com.maning.hip.ch3.StockPriceWritable...
```

> [!warning] 原文笔误
> 语料输出样例中的包名为 `com.maning.hip.ch3.StockPriceWritable`（少一个 `n`），代码里是 `com.manning.hip.ch3`。此处按原文保留并标注。

#### 3.3.3 Protocol Buffers

- 为半结构化数据提供**紧凑而快速的序列化格式**；需要在 **`.proto` 文件**中定义数据结构，并使用 PB 代码生成器生成访问类。

##### 技术点 15 整合 Protocol Buffers 和 MapReduce

**问题**：MapReduce **不存在**能直接处理 PB 序列化文件的 InputFormat；需要在 MR 中读写 PB 编码的数据。
**解决方案**：使用一种**能存储 PB 编码的文件格式**，且**支持压缩和分割**——即开源工具 **Elephant Bird**（它同时包含 LZOP 压缩应用程序）。

**Elephant Bird 提供两种 PB 编码机制**：

| 机制 | 布局 / 机制 | 可分割 |
|---|---|---|
| **基于行（B64）** | 每行一条记录：`B64 user Protocol Buffer N`——用 **Base64** 编码 PB 消息的字节形式按行写入 | ✅ |
| **基于块** | 在内存中逐步写入 PB 对象字节，**累积一定数量（默认 100）后**写入**逻辑块标记 + 块大小**，再用 PB 序列化把对象字节写入流；**块标记可分割** | ✅ |

```
Elephant Bird的文件格式       Sync marker  |  Block Size  |  Serialized block
Elephant Bird的SerializedBlock  Version  |  Classname  |  User Protocol Buffer1 | ... | User Protocol Buffer N
                                             ↑                        ↑
                                  用户的Protocol Buffers     用户的Protocol Buffers
                                  的类的名称                  消息的字节形式
```

`ElephantBird.proto` 中的 `SerializedBlock` 消息定义：

```protobuf
message SerializedBlock {
  optional int32 version=1;
  optional string proto_class_name=2;
};
```

**Schema 定义**（`stocks.proto`）：

```protobuf
package proto;

option java_package = "com.manning.hip.ch3.proto";
option java_outer_classname = "StockProtos";

message Stock {
  required string symbol = 1;
  required string date = 2;
  required double open = 3;
  required double high = 4;
  required double low = 5;
  required double close = 6;
  required int32 volume = 7;
  required double adjClose = 8;
}

message StockAvg {
  required string symbol = 1;
  required double avg = 2;
}
```

> [!note] 核心考点：PB 的版本兼容原理
> Protocol Buffers **使用特定编码识别字段，且永远不会改变一个给定字段的编号**——这是它能做版本控制的根本。

**代码生成**：

```bash
protoc --java_out=src/main/java/ src/main/java/com/manning/hip/ch3/proto/stocks.proto
```

**MapReduce（计算每家公司股票平均开盘价）**：

```java
public class StockProtocolBuffersMapReduce {
	/*
	 * 在map和reduce函数中传输的Protocol Buffers股票对象，要做到这一点，
	 * Protocol Buffers Stock对象在封装成ProtobufWritable对象后被传给map对象
	 * 任务。ProtobufWritable该对象是Elephant Bird中的对象
	 */
	public static class ProtobufStockWritable extends ProtobufWritable<Stock> {
		public ProtobufStockWritable() {
			super(new TypeRef<Stock>() {
			});
		}

		public ProtobufStockWritable(Stock m) {
			super(m, new TypeRef<Stock>() {
			});
		}
	}

	public static void main(String... args) throws Exception {
		File localStocksFile = new File(args[0]);
		Path input = new Path(args[1]);
		Path output = new Path(args[2]);

		if (!input.getName().endsWith(".lzo")) {
			throw new Exception("HDFS stock file must have a .lzo suffix");
		}

		Configuration conf = new Configuration();

		output.getFileSystem(conf).delete(output, true);

		generateInput(conf, localStocksFile, input);

		Job job = new Job(conf);
		job.setJobName(StockProtocolBuffersMapReduce.class.getName());

		job.setJarByClass(StockProtocolBuffersMapReduce.class);
		job.setMapperClass(PBMapper.class);
		job.setReducerClass(PBReducer.class);
		// map的输出键是股票代码
		job.setMapOutputKeyClass(Text.class);
		// map的输出值是股票Protocol Buffers的对象，
		job.setMapOutputValueClass(ProtobufStockWritable.class);
		// 表示输入格式类是Elephant Bird中基于块的Protocol Buffers编码
		job.setInputFormatClass(LzoProtobufBlockInputFormat.getInputFormatClass(Stock.class, job.getConfiguration()));
		// 表示输出格式类是Elephant Bird的基于块的Protocol Buffers编码
		job.setOutputFormatClass(LzoProtobufBlockOutputFormat.getOutputFormatClass(StockAvg.class, job.getConfiguration()));

		FileInputFormat.setInputPaths(job, input);
		FileOutputFormat.setOutputPath(job, output);

		job.waitForCompletion(true);
	}

	private static void generateInput(Configuration config, File inputFile, Path input) throws IOException {
		FileSystem hdfs = FileSystem.get(config);
		OutputStream os = hdfs.create(input);
		/*
		 * 创建LZOP编解码器，Elephant Bird的输入和输出格式要求使用LZOP的压缩方式
		 */
		LzopCodec codec = new LzopCodec();
		codec.setConf(config);
		// 创建LZOP压缩输出流
		OutputStream lzopOutputStream = codec.createOutputStream(os);

		// 使用Elephant Bird来创建一个使用LZOP流进行压缩块编码的Protocol Buffers Writer对象
		ProtobufBlockWriter<Stock> writer = new ProtobufBlockWriter<Stock>(lzopOutputStream, Stock.class);

		for (String line : FileUtils.readLines(inputFile)) {
			// 从每个输入行创建一个Protocol Buffers的Stock对象
			Stock stock = createStock(line);
			writer.write(stock);
		}
		writer.finish();
		writer.close();
		IOUtils.closeStream(os);
	}

	static CSVParser parser = new CSVParser();

	public static Stock createStock(String line) throws IOException {
		String parts[] = parser.parseLine(line);
		// Protocol Buffers对象是不可变的，需要通过Builder对象来创建
		return Stock.newBuilder().setSymbol(parts[0]).setDate(parts[1]).setOpen(Double.valueOf(parts[2])).setHigh(Double.valueOf(parts[3]))
				.setLow(Double.valueOf(parts[4])).setClose(Double.valueOf(parts[5])).setVolume(Integer.valueOf(parts[6]))
				.setAdjClose(Double.valueOf(parts[7])).build();
	}

	public static class PBMapper extends Mapper<LongWritable, ProtobufWritable<Stock>, Text, ProtobufStockWritable> {
		/*
		 * 输入map函数的是输入记录的字节偏移量和封装的股票对象
		 */
		@Override
		protected void map(LongWritable key, ProtobufWritable<Stock> value, Context context) throws IOException, InterruptedException {
			// key和value都重新封装
			context.write(new Text(value.get().getSymbol()), new ProtobufStockWritable(value.get()));
		}
	}

	public static class PBReducer extends Reducer<Text, ProtobufStockWritable, NullWritable, ProtobufWritable> {
		private ProtobufWritable<StockAvg> stockAvg = new ProtobufWritable<StockAvg>();

		/*
		 * reduce的输入是股票代码和所有对应的Stock对象
		 */
		@Override
		protected void reduce(Text symbol, Iterable<ProtobufStockWritable> values, Context context) throws IOException, InterruptedException {
			double total = 0.0;
			double count = 0;
			// 遍历所有的股票对象，统计股票开盘价
			for (ProtobufStockWritable d : values) {
				total += d.get().getOpen();
				count++;
			}
			// 使用Builder方法创建Protocol Buffers StockAvg对象(也是在.proto文件中定义)
			StockAvg avg = StockAvg.newBuilder().setSymbol(symbol.toString()).setAvg(total / count).build();
			stockAvg.set(avg);
			// 输出StockAvg对象。输出RecordWriter使用的是LzoProtobufBlockOutputFormat的格式
			context.write(NullWritable.get(), stockAvg);
		}
	}
}
```

```bash
# 运行
run.sh xxxx.StockProtocolBuffersMapReduce test-data/stocks.txt stocks.pb.lzo output-pb
```

> [!warning] 两个硬约束（必记）
> 1. **输入文件名必须以 `.lzo` 结尾**（代码里显式抛异常检查）。**忘记 `.lzo` 后缀，这个文件会被 MapReduce 作业直接忽略**，最终生成 `output-pb/part-r-00000.lzo`。
> 2. **Elephant Bird 中没有处理 PB 序列化文件的 InputFormat**——它的做法是**在序列化的 PB 对象外引入自己的文件格式**。**使用 Elephant Bird 就意味着要使用 LZOP。**

#### 3.3.4 Thrift

- **MapReduce 也不存在**能直接处理 Thrift 序列化文件的 InputFormat。
- **问题**：需要用 Thrift 序列化，并用它的代码生成器生成的 bean 处理 MR 数据。
- **解决方案**：**Elephant Bird** 的存储格式，支持**压缩和数据分割**；与 PB 类似，支持**基于行的 64 位编码**和**基于块**两种。

**Schema 定义**（`stock.thrift`）：

```thrift
namespace java com.manning.hip.ch3.thrift

struct Stock {
  1: string symbol,
  2: string date,
  3: double open,
  4: double high,
  5: double low,
  6: double close,
  7: i32 volume,
  8: double adjClose
}

struct StockAvg {
  1: string symbol,
  2: double avg
}
```

```bash
# 生成代码
$ thrift -o src/main/java --gen java:private-members=true src/main/java/com/manning/hip/ch3/thrift/stock.thrift
```

**MapReduce**（代码与 PB 版本几乎同构，只换三个类）：

```java
public class ThriftStockMapReduce {

	public static class StockWritable extends ThriftWritable<Stock> {
		public StockWritable() {
			super(new TypeRef<Stock>() {
			});
		}

		public StockWritable(Stock m) {
			super(m, new TypeRef<Stock>() {
			});
		}
	}

	public static void main(String... args) throws Exception {
		File localStocksFile = new File(args[0]);
		Path input = new Path(args[1]);
		Path output = new Path(args[2]);

		if (!input.getName().endsWith(".lzo")) {
			throw new Exception("HDFS stock file must have a .lzo suffix");
		}

		Configuration conf = new Configuration();

		output.getFileSystem(conf).delete(output, true);

		generateInput(conf, localStocksFile, input);

		Job job = new Job(conf);
		job.setJobName(ThriftStockMapReduce.class.getName());

		job.setJarByClass(ThriftStockMapReduce.class);
		job.setMapperClass(ThriftMapper.class);
		job.setReducerClass(ThriftReducer.class);

		job.setMapOutputKeyClass(Text.class);
		job.setMapOutputValueClass(StockWritable.class);

		job.setInputFormatClass(LzoThriftBlockInputFormat.getInputFormatClass(Stock.class, job.getConfiguration()));

		job.setOutputFormatClass(LzoThriftBlockOutputFormat.getOutputFormatClass(StockAvg.class, job.getConfiguration()));

		FileInputFormat.setInputPaths(job, input);
		FileOutputFormat.setOutputPath(job, output);

		job.waitForCompletion(true);
	}

	private static void generateInput(Configuration config, File inputFile, Path input) throws IOException {
		FileSystem hdfs = FileSystem.get(config);
		OutputStream os = hdfs.create(input);

		LzopCodec codec = new LzopCodec();
		codec.setConf(config);
		OutputStream lzopOutputStream = codec.createOutputStream(os);
		/*
		 * 该ThriftBlockWriter会将Thrift对象序列化后输出到Protocol Buffers普通对象中，在Elephant Bird中作为
		 * 一种通用二进制数据的存储机制
		 */
		ThriftBlockWriter<Stock> writer = new ThriftBlockWriter<Stock>(lzopOutputStream, Stock.class);

		for (String line : FileUtils.readLines(inputFile)) {
			Stock stock = createStock(line);
			writer.write(stock);
		}
		writer.finish();
		writer.close();
		IOUtils.closeStream(os);
	}

	static CSVParser parser = new CSVParser();

	public static Stock createStock(String line) throws IOException {
		String parts[] = parser.parseLine(line);
		// 不像Protocol Buffer使用独立的生成器创建实例，Thrift直接使用setter方法进行对象构造
		return new Stock().setSymbol(parts[0]).setDate(parts[1]).setOpen(Double.valueOf(parts[2])).setHigh(Double.valueOf(parts[3]))
				.setLow(Double.valueOf(parts[4])).setClose(Double.valueOf(parts[5])).setVolume(Integer.valueOf(parts[6]))
				.setAdjClose(Double.valueOf(parts[7]));
	}

	public static class ThriftMapper extends Mapper<LongWritable, ThriftWritable<Stock>, Text, StockWritable> {
		StockWritable tWritable = new StockWritable();

		@Override
		protected void map(LongWritable key, ThriftWritable<Stock> stock, Context context) throws IOException, InterruptedException {
			tWritable.set(stock.get());
			context.write(new Text(stock.get().getSymbol()), tWritable);
		}
	}

	public static class ThriftReducer extends Reducer<Text, StockWritable, NullWritable, ThriftWritable> {
		ThriftWritable<StockAvg> tWritable = ThriftWritable.newInstance(StockAvg.class);
		StockAvg avg = new StockAvg();

		@Override
		protected void reduce(Text symbol, Iterable<StockWritable> values, Context context) throws IOException, InterruptedException {
			double total = 0.0;
			double count = 0;
			for (ThriftWritable<Stock> d : values) {
				total += d.get().getOpen();
				count++;
			}
			avg.setSymbol(symbol.toString()).setAvg(total / count);
			tWritable.set(avg);
			context.write(NullWritable.get(), tWritable);
		}
	}
}
```

```bash
$ run.sh xxxx.ThriftStockMapReduce test-data/stocks.txt stocks.thrift.lzo output-thrift
# 生成 output-thrifty/part-r-00000.lzo
```

> [!note] PB vs Thrift 三点对照（必背）
> | 维度 | Protocol Buffers | Thrift |
> |---|---|---|
> | 包装类 | `ProtobufWritable<T>` | `ThriftWritable<T>` |
> | InputFormat | `LzoProtobufBlockInputFormat` | `LzoThriftBlockInputFormat` |
> | OutputFormat | `LzoProtobufBlockOutputFormat` | `LzoThriftBlockOutputFormat` |
> | Writer | `ProtobufBlockWriter<T>` | `ThriftBlockWriter<T>` |
> | **对象构造** | **不可变**，必须 `Stock.newBuilder()...build()` | **可变**，直接 `new Stock().setXxx()...` 链式 setter |

> [!warning] 语料缺失 / 笔误
> 1. 语料中 **Thrift 一节没有标"技术点 16"编号**（上一节是技术点 15，下一节是技术点 17），编号缺失，如实标注。
> 2. 运行输出目录原文写作 `output-thrifty/part-r-00000.lzo`，而命令中输出目录是 `output-thrift`——**原文前后不一致**，标注。

#### 3.3.5 Avro

- Avro = **序列化工具 + RPC 库**，用于改进 MapReduce 中的**数据交换效率、互操作性和版本控制**。
- 使用**压缩二进制数据格式**；可通过选项配置压缩以**提高序列化速度**。
- **Avro 可以由 MapReduce 直接处理**（这是它相对 PB/Thrift 的最大优势）。

> [!info] 建议复习原书图表：Avro 文件格式图（第 3 章 3.3.5）
> 文件布局：`magic | File metadata | sync marker` → `Header | Data block | Data block ...`；每个 Data block = `Count | size | Objects | sync marker`。
> 核心结论：**sync marker 是随机生成的同步标记，正因它才使 Avro 文件可分割**；metadata 中 `avro.schema` **是必须的**，`avro.codec` 等可选；Data block 里的 `size` 是**序列化对象的字节数**（对象是否压缩可选）。

##### 技术点 17 MapReduce 的下一代数据序列化技术

**问题**：希望使用**与 MapReduce 协作**、支持**复杂数据类型、代码生成和 schema 演变**的序列化库。
**解决方案**：**Avro**。

**两种使用方式**：**代码生成类** 或 **通用（generic）类**。本例用代码生成类，先定义 schema。

```json
// stock.avsc
{
  "name": "Stock",
  "type": "record",
  "namespace": "com.manning.hip.ch3.avro.gen",
  "fields": [
      {"name": "symbol",    "type": "string"},
      {"name": "date",      "type": "string"},
      {"name": "open",      "type": "double"},
      {"name": "high",      "type": "double"},
      {"name": "low",       "type": "double"},
      {"name": "close",     "type": "double"},
      {"name": "volume",    "type": "int"},
      {"name": "adjClose",  "type": "double"}
  ]
}
```

```json
// stockavg.avsc
{
  "name": "StockAvg",
  "type": "record",
  "namespace": "com.manning.hip.ch3.avro.gen",
  "fields": [
    {"name": "symbol",    "type": "string"},
    {"name": "avg",      "type": "double"}
  ]
}
```

**Avro 编译器两种形式**：可编译 **protocol 文件**（支持 RPC 消息 + schema 消息）或 **schema 文件**（支持单一类型）。用 schema 编译器：

```bash
$ java -cp target/.....jar org.apache.avro.tool.Main compile schema src/main/java/com/manning/hip/ch3/avro/stock.avsc src/main/java
$ java -cp target/.....jar org.apache.avro.tool.Main compile schema src/main/java/com/manning/hip/ch3/avro/stockavg.avsc src/main/java
```

**在 MapReduce 之外写 Avro 文件**：

```java
public class AvroStockFileWrite {

	static CSVParser parser = new CSVParser();

	public static Stock createStock(String line) throws IOException {

		String parts[] = parser.parseLine(line);
		Stock stock = new Stock();

		stock.setSymbol(parts[0]);
		stock.setDate(parts[1]);
		stock.setOpen(Double.valueOf(parts[2]));
		stock.setHigh(Double.valueOf(parts[3]));
		stock.setLow(Double.valueOf(parts[4]));
		stock.setClose(Double.valueOf(parts[5]));
		stock.setVolume(Integer.valueOf(parts[6]));
		stock.setAdjClose(Double.valueOf(parts[7]));

		return stock;
	}

	public static void writeToAvro(File inputFile, OutputStream outputStream) throws IOException {
		// 创建一个writer，可以输出avro格式的数据文件，将默认的16KB块大小修改为1MB
		DataFileWriter<Stock> writer = new DataFileWriter<Stock>(new SpecificDatumWriter<Stock>()).setSyncInterval(100);

		// 使用Snappy算法压缩数据
		writer.setCodec(CodecFactory.snappyCodec());
		// 指定需要使用的schema
		writer.create(Stock.SCHEMA$, outputStream);

		// 将每支股票写入avro文件
		for (String line : FileUtils.readLines(inputFile)) {
			writer.append(createStock(line));
		}

		IOUtils.closeStream(writer);
		IOUtils.closeStream(outputStream);
	}

	public static void main(String... args) throws Exception {
		Configuration config = new Configuration();
		FileSystem hdfs = FileSystem.get(config);

		File inputFile = new File(args[0]);
		Path destFile = new Path(args[1]);

		OutputStream os = hdfs.create(destFile);
		writeToAvro(inputFile, os);
	}
}
```

**在 MapReduce 之外读 Avro 文件**：

```java
public class AvroStockFileRead {
	public static void readFromAvro(InputStream is) throws IOException {
		// 使用Avro文件容器反序列化类读取输入流
		DataFileStream<Stock> reader = new DataFileStream<Stock>(is, new SpecificDatumReader<Stock>(Stock.class));
		// 循环遍历Stock对象打印
		for (Stock a : reader) {
			System.out.println(ToStringBuilder.reflectionToString(a, ToStringStyle.SIMPLE_STYLE));
		}
	}

	  public static void main(String... args) throws Exception {
		    Configuration config = new Configuration();
		    FileSystem hdfs = FileSystem.get(config);

		    Path destFile = new Path(args[0]);

		    InputStream is = hdfs.open(destFile);
		    readFromAvro(is);
		  }
}
```

```bash
# ①生成avro文件
$ run.sh AvroStockFileWriter test-data/stocks.txt stocks.avro
# ②读取生成的avro文件
$ run.sh AvroStockFileRead stocks.avro
```

> [!warning] 原文矛盾 / 笔误（显式标注，不替原文圆过去）
> 1. **注释与代码矛盾**：注释写"将默认的 16KB 块大小修改为 1MB"，但代码是 `setSyncInterval(100)`——**100 与 1MB 对不上**。
> 2. **类名与运行命令不一致**：类名是 `AvroStockFileWrite`，而运行命令写 `run.sh AvroStockFileWriter`（多一个 `r`）。
> 3. 后文 `AvroStockMapReduce3` 中 `job.setJarByClass(SmallFilesMapReduce.class);` 与所在类名不符，疑似复制粘贴残留。
> 4. 语料中"以高速后面的进程输出执行成功"应为"**告诉**后面的进程"（3.4.2）。

**Avro 与 MapReduce**：

```java
public class AvroStockMapReduce3 {
	public static void main(String[] args) throws Exception {
		JobConf job = new JobConf();
		job.setJarByClass(SmallFilesMapReduce.class);
		Path input = new Path(args[0]);
	    Path output = new Path(args[1]);

	    output.getFileSystem(job).delete(output, true);

	    // 设置输入文件以Avro schema方式处理
	    job.set(AvroJob.INPUT_SCHEMA, Stock.SCHEMA$.toString());
	    // 设置作业以Avro模式的输出文件
	    job.set(AvroJob.OUTPUT_SCHEMA, StockAvg.SCHEMA$.toString());
	    // 设置作业的压缩编解码器
	    job.set(AvroJob.OUTPUT_CODEC, SnappyCodec.class.getName());

	    // 指定输入数据是Avro格式
	    job.setInputFormat(AvroInputFormat.class);
	    // 输出数据也是Avro格式
	    job.setOutputFormat(AvroOutputFormat.class);

	    job.setMapperClass(Map.class);
	    job.setReducerClass(Reduce.class);

	    job.setMapOutputKeyClass(Text.class);
	    job.setMapOutputValueClass(DoubleWritable.class);

	    job.setOutputKeyClass(Text.class);
	    job.setOutputValueClass(DoubleWritable.class);

	    FileInputFormat.setInputPaths(job, input);
	    FileOutputFormat.setOutputPath(job, output);

	    JobClient.runJob(job);
	}

	public static class Map implements Mapper<AvroWrapper<Stock>, NullWritable, Text, DoubleWritable> {
		// 该Avro的InputFormat提供包装在一个AvroWrapper对象上的Avro的对象
		@Override
		public void map(AvroWrapper<Stock> key, NullWritable value, OutputCollector<Text, DoubleWritable> output, Reporter reporter)
				throws IOException {
			output.collect(new Text(key.datum().getSymbol().toString()), new DoubleWritable(key.datum().getOpen()));
		}

		@Override
		public void configure(JobConf paramJobConf) {
		}

		@Override
		public void close() throws IOException {
		}
	}

	public static class Reduce implements Reducer<Text, DoubleWritable, AvroWrapper<StockAvg>, NullWritable> {
		public void reduce(Text key, Iterator<DoubleWritable> values, OutputCollector<AvroWrapper<StockAvg>, NullWritable> output, Reporter reporter)
				throws IOException {
			double total = 0.0;
			double count = 0;
			while (values.hasNext()) {
				total += values.next().get();
				count++;
			}
			StockAvg avg = new StockAvg();
			avg.setSymbol(key.toString());
			avg.setAvg(total / count);
			// 用AvroWrapper包装StockAvg实例
			output.collect(new AvroWrapper<StockAvg>(avg), NullWritable.get());
		}

		@Override
		public void configure(JobConf paramJobConf) {
		}

		@Override
		public void close() throws IOException {
		}
	}

}
```

```bash
$ run.sh AvroStockMapReduce3 stocks.avro output
# 读取输出文件
$ run.sh AvroStockFileRead output/part-00000.avro
```

**Avro 版本控制（schema 演变）**——支持三种操作：**① 删除字段；② 重命名字段；③ 添加新字段**：

```json
{
  "name": "Stock",
  "type": "record",
  "namespace": "com.manning.hip.ch3.avro.gen",
  "fields": [
      {"name": "symbol",    "type": "string"},
      {"name": "date",      "type": "string"},
      {"name": "open",      "type": "double"},
      {"name": "high",      "type": "double"},
      {"name": "low",       "type": "double"},
      {"name": "close",     "type": "double"},
      {"name": "volume",    "type": "int"},
      // 重命名一个字段，使用Avro别名("aliases":["adjClose"])的方式保留旧名称实现向前向后兼容
      {"name": "adjustedClose",  "type": "double", "aliases":["adjClose"]},
      // 新添加一个字段，当读取老版本文件时使用默认值("default":0.0)
      {"name": "dailyAvg", "type":"double", "default":0.0}
  ]
}
```

> [!note] 核心考点：Avro 双向兼容的两个语法
> - **重命名字段** → 用 **`"aliases":["旧名"]`**，保留旧名称实现向前/向后兼容。
> - **新增字段** → 必须给 **`"default"`**，这样读老版本文件时用默认值填充。
> 效果：**原始版本生成的代码能读新版本的 Avro 文件（向前兼容），反之亦然（向后兼容）**。

### 3.4 自定义文件格式

**动机**：有些数据需要**自己编写输入输出格式类**来处理。

#### 3.4.1 输入输出格式类

输出和输出类需要：**把数据传给 map 函数**，然后**把输出结果传输给 reduce 函数**。

##### 技术点 18 输入和输出格式为 CSV 的文件

- 因为 CSV 是文本文件，最简单是用内置 `TextInputFormat` / `TextOutputFormat` 并在 MR 代码里解析 CSV。本技术则是**自定义 InputFormat/OutputFormat**。
- **问题**：需要编写一个可以处理 CSV 文件的输入输出格式。
- **讨论要点**：自定义 `InputFormat` + `RecordReader` 解析 CSV，以友好格式传给 map；**还要为无逗号分隔符的字段提供自定义字段分割器**。不想自己写分割器就用开源 **OpenCSV** 的 CSV 解析器。

**InputFormat 的两个职责**：① 验证输入设置、识别 input split；② 创建从源读取数据的 `RecordReader`。

```java
/*
 * 该类扩展FileInputFormat类，并通过HDFS块边界值计算了input split数量
 */
public class CSVInputFormat1 extends FileInputFormat<LongWritable, TextArrayWritable> {
	public static String CSV_TOKEN_SEPARATOR_CONFIG = "csvinputformat.token.delimiter";

	@Override
	public RecordReader<LongWritable, TextArrayWritable> createRecordReader(InputSplit split, TaskAttemptContext context) {
		// 为CSV格式读取自定分隔符
		String csvDelimiter = HadoopCompat.getConfiguration(context).get(CSV_TOKEN_SEPARATOR_CONFIG);
		Character separator = null;
		if (csvDelimiter != null && csvDelimiter.length() == 1) {
			separator = csvDelimiter.charAt(0);
		}
		// 创建CSVRecordReader并返回
		 return new CSVRecordReader(separator);
	}

	@Override
	public boolean isSplitable(JobContext context, Path file) {
		CompressionCodec codec = new CompressionCodecFactory(HadoopCompat.getConfiguration(context)).getCodec(file);
		/*
		 * ①如果该文件是压缩的，它不可分割；非压缩的可以分割。需要确定该FileInputFormat父类是否分片(通过检查HDFS块大小)
		 * ②InputFormat和压缩文件
		 * 当输入被压缩，一个flag被返回，以表示不能被分割。因为压缩编码器不能被分割，LZOP除外，但是常规的InputFormat类
		 * 不能处理可分割的LZOP，需要使用特殊的LZOP InputFormat类处理
		 */
		return codec == null;
	}

	/*
	 * 该类负责从输入文件中读取记录，它将文件中的偏移量作为键，将CSV行中的标记数组作为值。
	 * 它需要为map对象提供每条记录的key/value对，key是文件中的字节偏移量，value是含有CSV行标记的数组
	 */
	public static class CSVRecordReader extends RecordReader<LongWritable, TextArrayWritable> {
		private LineRecordReader reader;
		private TextArrayWritable value;
		private final CSVParser parser;

		public CSVRecordReader(Character csvDelimiter) {
			this.reader = new LineRecordReader();
			// 创建CSV解析器
			if (csvDelimiter == null) {
				parser = new CSVParser();
			} else {
				parser = new CSVParser(csvDelimiter);
			}
		}

		@Override
		public void initialize(InputSplit split, TaskAttemptContext context) throws IOException, InterruptedException {
			/*
			 * 利用LineRecordReader执行分片，它将打开InputSplit中指定的文件，然后开始寻找分片的起始点
			 */
			reader.initialize(split, context);
		}

		/*
		 * 读取下一记录的方法，并检索这条记录的key和value
		 */
		@Override
		public boolean nextKeyValue() throws IOException, InterruptedException {
			// 利用LineReader读取下一条记录，一旦达到分片结尾，LineRecordReader.nextKeyValue()返回null
			if (reader.nextKeyValue()) {
				// 如果nextKeyValue提供一个新的记录，就处理该行
				loadCSV();
				return true;
			} else {
				value = null;
				return false;
			}
		}

		private void loadCSV() throws IOException {
			// 使用分隔符拆分并存储标记数组，如果有transformer则提供转换功能
			String line = reader.getCurrentValue().toString();
			String[] tokens = parser.parseLine(line);
			value = new TextArrayWritable(convert(tokens));
		}

		private Text[] convert(String[] s) {
			Text[] t = new Text[s.length];
			for(int i=0; i < t.length; i++) {
				t[i] = new Text(s[i]);
			}
			return t;
		}

		// LineRecordReader通过这个代理获取键，然后返回这一行在文件中的偏移量作为键
	    @Override
	    public LongWritable getCurrentKey()
	        throws IOException, InterruptedException {
	      return reader.getCurrentKey();
	    }

	    // 返回的值，就是标记数组
	    @Override
	    public TextArrayWritable getCurrentValue()
	        throws IOException, InterruptedException {
	      return value;
	    }

	    @Override
	    public float getProgress()
	        throws IOException, InterruptedException {
	      return reader.getProgress();
	    }

	    @Override
	    public void close() throws IOException {
	      reader.close();
	    }
	}
}
```

**OutputFormat**：先创建输出流，再把流委托给 `RecordWriter`。`CSVOutputFormat` **间接扩展 `FileOutputFormat`**（先扩展 `TextOutputFormat`，后者扩展自 `FileOutputFormat`），主要负责：**创建输出文件名、创建压缩编码器实例（若允许压缩）、output committing**。

```java
/*
 * 使用TextArrayWritable作为键，NullWritable作为值
 */
public class CSVOutputFormat1 extends TextOutputFormat<TextArrayWritable, NullWritable> {
	public static String CSV_TOKEN_SEPARATOR_CONFIG = "csvoutputformat.token.delimiter";

	@Override
	public RecordWriter getRecordWriter(TaskAttemptContext job) throws IOException, InterruptedException {
		Configuration conf = HadoopCompat.getConfiguration(job);
		boolean isCompressed = getCompressOutput(job);
		// 从配置文件中读取自定义的分隔符，如果不存在则使用逗号作为默认分隔符
		String keyValueSeparator = conf.get(CSV_TOKEN_SEPARATOR_CONFIG, ",");
		CompressionCodec codec = null;
		String extension = "";
		if (isCompressed) {
			Class<? extends CompressionCodec> codecClass = getOutputCompressorClass(job, GzipCodec.class);
			codec = ReflectionUtils.newInstance(codecClass, conf);
			extension = codec.getDefaultExtension();
		}
		Path file = getDefaultWorkFile(job, extension);
		FileSystem fs = file.getFileSystem(conf);
		/*
		 * 未压缩。为reduce创建一个解压缩的输出流，同时构造一个CSVRecordWriter写reduce的输出
		 */
		if (!isCompressed) {
			FSDataOutputStream fileOut = fs.create(file, false);
			return new CSVRecordWriter(fileOut, keyValueSeparator);
		} else {
			FSDataOutputStream fileOut = fs.create(file, false);
			return new CSVRecordWriter(new DataOutputStream(codec.createOutputStream(fileOut)), keyValueSeparator);
		}
	}

	protected static class CSVRecordWriter extends RecordWriter<TextArrayWritable, NullWritable> {
		private static final String utf8 = "UTF-8";
		private static final byte[] newline;

		static {
			try {
				newline = "\n".getBytes(utf8);
			} catch (UnsupportedEncodingException uee) {
				throw new IllegalArgumentException("can't find " + utf8 + " encoding");
			}
		}

		protected DataOutputStream out;
		private final String csvSeparator;

		public CSVRecordWriter(DataOutputStream out, String csvSeparator) {
			this.out = out;
			this.csvSeparator = csvSeparator;
		}

		/*
		 * reduce输出的每条记录都将调用write方法，对数组中的所有字段进行迭代，并调用writeobject将字段写入
		 * 输出流。然后，将换行字符串写入输出流
		 */
		@Override
		public void write(TextArrayWritable key, NullWritable value) throws IOException, InterruptedException {
			if (key == null) {
				return;
			}
			boolean first = true;
			for (Writable field : key.get()) {
				writeObject(first, field);
				first = false;
			}
			out.write(newline);
		}

		/**
		 * Write the object to the byte stream, handling Text as a special case.
		 */
		private void writeObject(boolean first, Writable o) throws IOException {
			// 写入csv分隔符
			if (!first) {
				out.write(csvSeparator.getBytes(utf8));
			}

			boolean encloseQuotes = false;
			if (o.toString().contains(csvSeparator)) {
				encloseQuotes = true;
			}
			// 如果字段包含分隔符，就写入引号
			if (encloseQuotes) {
				out.write("\"".getBytes(utf8));
			}
			if (o instanceof Text) {
				Text to = (Text) o;
				// 写字段
				out.write(to.getBytes(), 0, to.getLength());
			} else {
				out.write(o.toString().getBytes(utf8));
			}
			if (encloseQuotes) {
				out.write("\"".getBytes(utf8));
			}
		}

		public synchronized void close(TaskAttemptContext context) throws IOException {
			out.close();
		}
	}
}
```

**MapReduce**（注意输入用 `,` 分隔、输出用 `:` 分隔——这一对配置是本节最值得记的细节）：

```java
public final class CSVMapReduce {

	// TextArrayWritable作为输入提供给map对象
	public static class Map extends Mapper<LongWritable, TextArrayWritable, LongWritable, TextArrayWritable> {

		@Override
		protected void map(LongWritable key, TextArrayWritable value, Context context) throws IOException, InterruptedException {
			context.write(key, value);
		}
	}

	// TextArrayWritable也用作输出
	public static class Reduce  extends Reducer<LongWritable, TextArrayWritable, TextArrayWritable, NullWritable> {

		public void reduce(LongWritable key, Iterable<TextArrayWritable> values, Context context) throws IOException, InterruptedException {
			for (TextArrayWritable val : values) {
				context.write(val, NullWritable.get());
			}
		}
	}

	public static void main(String... args) throws Exception {
		runJob(args[0], args[1]);
	}

	public static void runJob(String input, String output) throws Exception {
		Configuration conf = new Configuration();
		// 指示CSV输入的分隔符为,
		conf.set(CSVInputFormat.CSV_TOKEN_SEPARATOR_CONFIG, ",");
		// 指示CSV输出的分隔符为:
		conf.set(CSVOutputFormat.CSV_TOKEN_SEPARATOR_CONFIG, ":");

		Job job = new Job(conf);
		job.setJarByClass(CSVMapReduce.class);
		job.setMapperClass(Map.class);
		job.setReducerClass(Reduce.class);
		// 设置InputFormat
		job.setInputFormatClass(CSVInputFormat.class);
		// 设置OutputFormat
		job.setOutputFormatClass(CSVOutputFormat.class);

		job.setMapOutputKeyClass(LongWritable.class);
		job.setMapOutputValueClass(TextArrayWritable.class);

		job.setOutputKeyClass(TextArrayWritable.class);
		job.setOutputValueClass(NullWritable.class);

		FileInputFormat.setInputPaths(job, new Path(input));
		Path outPath = new Path(output);
		FileOutputFormat.setOutputPath(job, outPath);

		outPath.getFileSystem(conf).delete(outPath, true);

		job.waitForCompletion(true);
	}
}
```

```bash
$ hadoop fs -put test-data/stocks.txt stocks.txt
$ run.sh ...CSVMapReduce stocks.txt output
$ hadoop fs -cat otuput/part*     # 原文写作 otuput，应为 output，标注笔误
```

#### 3.4.2 output committing 的重要性

**为什么需要 OutputCommitter**：作业和任务执行时，某些时刻会开始写输出；**任务和作业都可能失败、可以被重新执行，还可以进行预测执行（speculative execution）**。为了让 `OutputFormat` 正确处理这些情况，MapReduce 引入了 **Output Committer**：在**单个任务**以及**整个作业**完成时，MapReduce 会回调一个函数。

**`FileOutputCommitter` 的三步流程（必背）**：

1. `FileOutputFormat` 最初输出文件的位置代表输出在 `FileOutputCommitter` 中的位置 → 然后指定输出应存入一个**临时目录**：**`<job-output>/_temporary/<task-attempt-id>`**。
2. **只有当所有任务完成时**，`FileOutputCommitter` 才被通知，此时**临时输出被转移到作业的输出目录**。
3. **整个作业完成后**，`FileOutputCommitter` 被通知，这时它把 **`_SUCCESS` 文件**存入作业的输出目录，以告诉后面的进程输出执行成功。

> [!warning] 易错点：为什么不能直接写最终目录
> 因为**预测执行**会让同一个 task 有多个 attempt 并发跑。**如果每个 attempt 都直接写最终目录，会出现重复/半截输出**。用 `_temporary/<task-attempt-id>` 隔离，只有成功 commit 的 attempt 才被 promote——这就是 OutputCommitter 存在的唯一理由。
> 这也是为什么**看到 `_SUCCESS` 文件**才是判断"作业输出完整可用"的标准，而不是看到 `part-r-00000` 就认为完成了。

> [!question] 第 3 章自测
> 1. `InputFormat` 的三个约定是什么？map 数由什么决定？reduce 数由什么决定（取值优先级）？
> 2. 只有 map 的作业需不需要 OutputFormat / RecordWriter？
> 3. XML 为什么难分割？`XmlRecordReader` 的 `readUntilMatch(startTag,false)` 与 `(endTag,true)` 差别在哪？
> 4. JSON 为什么比 XML 更难分割？`LzoJsonInputFormat` 有什么前置要求？`isSplitable` 那一行 `return codec == null` 是什么意思？
> 5. SequenceFile 三种压缩类型各自的 Writer 类？为什么它可分割（关键数字）？
> 6. 四种序列化格式的优劣排序与核心缺点？
> 7. Elephant Bird 的两种 PB 编码机制？为什么输入必须以 `.lzo` 结尾？PB 与 Thrift 在对象构造上的差别？
> 8. Avro 文件为什么可分割？schema 演变中"重命名字段"和"新增字段"各用什么语法？
> 9. `FileOutputCommitter` 的三步流程？`_SUCCESS` 是谁写的、什么时候写？

---

## 第 4 章 处理大数据的 MapReduce 模式

> [!abstract] 本章主线
> 本章是全书"模式库"性质最强的一章：**join（4.1）→ 排序（4.2）→ 抽样（4.3）** 三类高频操作，每类给出可复用的通用框架代码。
> 贯穿全章的一个判断标准是：**数据能不能放进内存？** 能 → 走 map-side（replicated / semi-join）；不能 → 只能走 reduce-side（repartition join）。

### 4.1 Join

**join 是什么**：一种关系型结构，用于把关系相互结合（类似 RDBMS 的 join）。在 [[MapReduce]] 中，join 适合把**多个数据集合并**——例如把用户信息（从 OLTP 抽取）与用户活动日志合并，用于：
- 根据用户统计数据做聚合；
- **给长时间未登录网站的用户发邮件**；
- 研究用户习惯后作出反馈、主动推荐其未使用过的功能。

**两种常见类型**：

| 类型 | 语义 |
|---|---|
| **内部合并（inner join）** | 对所有的 L 和 R 关系元组进行比较 |
| **外部合并（outer join：left / right / full）** | **不需要基于连接词做元组匹配**；在没有合适匹配时，**仍保留一条来自 L 或 R 的记录** |

**三种 join 策略**（利用 MapReduce 的 sort-merge 架构；在 map 端执行或在 reduce 端执行）：

| 策略 | 别名 | 适用场景 |
|---|---|---|
| **① repartition join** | **reduce-side join** | 合并**两个或更大型**数据集 |
| **② replication join** | **map-side join** | 数据集**小于缓存容量**（能放进内存） |
| **③ semi-join** | 另一种 **map-side join** | 数据集**太大不能导入内存**，但**经过过滤后可减小到适合内存** |

#### 4.1.1 Repartition Join

- 即 **reduce-side join**，利用 MapReduce 的 **sort-merge** 把记录合并在一起。
- 它是**一个单一的 MapReduce 作业**，**支持 N 路合并**（N = 需要合并的数据集数量）。

**流程**：

1. **map**：读取来自不同数据集的数据 → 为每条记录**确定合并值（join key）** → 把合并值作为**输出键**。
2. 一个**单一的 reduce 对象调用**接收所有被 map 输出的 join key 值，并把这些数据分配到 **N 个分区**中。
3. reduce 读取所有有关该合并值的输入记录后，**把它们分配到内存中 → 对所有分区执行笛卡尔积 → 输出每个合并结果**。

> [!info] 建议复习原书图表：repartition join 数据流图（第 4 章 4.1.1）
> Map 侧：`Map function --①--> Filter+Project`，`--②--> 输出键是合并字段的键值对`；Reduce 侧：`--①--> 基于源的分区值`，`--②--> 执行笛卡尔积`。
> 核心结论：**map 端的两个动作"过滤 + 投影"不是可选的优化，而是 reduce-side join 能否跑得动的决定性因素**——它们直接决定 map→reduce 之间要 shuffle 多少数据。

**过滤与投影（filter & project）**：

| 概念 | 含义 | 例子 |
|---|---|---|
| **过滤（filter）** | **丢弃**不需要包含在作业输出中的 map 输入记录 | — |
| **投影（project）** | **减少**发送到 reduce 任务的**字段** | 只用用户数据、只关心年龄 → map 只投影 `age` 字段，不管其他字段 |

> [!note] 核心考点
> **尽最大努力在 map 端做过滤和投影**，因为**通过网络在 map 与 reduce 两个阶段之间排序并传输数据的代价非常昂贵**。

##### 技术点 19 优化 repartition join

**背景**：Hadoop contrib 包 `org.apache.hadoop.contrib.utils.join` 实现了 repartition join，但它**不具有空间有效性**——在执行多路合并之前，它**需要将所有合并操作的输出值加载到内存中**。

**问题**：需要执行 repartition join，但希望**缓存在 reduce 对象中的所有记录不要过载**。
**解决方案**：实现一个**优化的 repartition join 通用框架**，**只需缓存两个数据集中较小的那个**。

**改进点**：① 只缓存小数据集 B，遍历大数据集 A 时执行合并；② 对 map 输出执行**二次排序**，使 **reducer 先收到小数据集的数据**。

> [!info] 建议复习原书图表：优化后的 repartition join（第 4 章 4.1.1）
> Reduce 侧变成：`① 缓存小的数据集B的值` → `② 将A中的每个数据集与B进行合并`。
> 核心结论：**内存占用从"所有数据集"降为"较小的一个数据集"**，代价是必须引入二次排序来保证到达顺序。

**通用框架类图**：

```
                 Mapper              Reducer
                    ↑                   ↑
                    ↑-------|--------↑
                             |
                        <<abstract>>
                   OptimizedJobBase
                    ↑                ↑
        <<abstract>>                  <<abstract>>
OptimizedDataJoinMapperBase        OptimizedDataJoinReducerBase
---------------------------------   ------------------------------------------
abstract Text generateInputTag(String inputFile)     abstract OutputValue combine(String key, OutputValue small, OutputValue large)
abstract OutputValue genMapOutputValue(Object o)     void reduce(Object key, Iterator values, ...)
abstract String genGroupKey(Object key, OutputValue ov)
void map(Object key, Object value, ...)
            ↑
        SampleMap                                     ↑ SampleReduce
```

**① 什么是二次排序（secondary sort / 辅助排序）**

- MapReduce 框架在记录到达 reducer 之前**会按键排序**；但对于任意一个特定的键，**值是不排序的**，甚至**两次执行中值的顺序都不一样**（因为它们来自不同 map，而不同 map 的结束先后顺序不确定）。
- 大多数 reduce 函数不依赖值的顺序；但可以通过**以特殊方式排序和分组键**来指定值的顺序。

**② 为什么 join 需要二次排序**：输入到一个 reduce 的 `value<list>` 来自两个表。若二次排序把**第一个表的放前面、第二个表的放后面**，那么**只需把表 1 存进 ArrayList，表 2 不需要**。

**③ 二次排序的经典应用（会话分析）**：

```
原始日志：
用户11111 的 1点00 访问页面 page1
用户11111 的 1点01 访问页面 page2
用户11111 的 1点05 访问页面 page3
用户22222 的 1点00 访问页面 page1
用户22222 的 1点05 访问页面 page3

期望结果：
用户11111 1:00 的入口是 page1，出口是 page3，访问 3 个页面，停留 5 分钟
用户22222 1:00 的入口是 page1，出口是 page3，访问 2 个页面，停留 5 分钟
```

**④ 二次排序在 MapReduce 中的完整流程（必背）**：

1. **map 阶段最后**：先调用 `job.setPartitionerClass` 对 List **分区**，每个分区映射到一个 reducer。
2. **每个分区内**：调用 `job.setSortComparatorClass` 设置的 key 比较函数类排序（**这本身就是"二次排序"**：第一次分区、第二次 key 比较）。若没设置，则使用 key 的 `compareTo` 方法。
3. **reduce 阶段**：reducer 收到所有映射到自己的 map 输出后，**同样**调用 `setSortComparatorClass` 的 key 比较函数类对所有数据对排序。
4. 然后构造一个 key 对应的 value 迭代器——这时用到**分组**：使用 `job.setGroupingComparatorClass` 设置的分组函数类。**只要这个比较器认为两个 key 相同，它们就属于同一组**，它们的 value 放在同一个 value 迭代器中，而**该迭代器的 key 取该组所有 key 中的第一个 key**。
5. 最后进入 `Reducer.reduce` 方法，输入是所有的（key + 它的 value 迭代器）。

**代码：`OptimizedJobBase`（计数与报告）**

```java
/*
	在Map和Reduce的任务中实现一些数据收集机制
*/
public abstract class OptimizedJobBase implements Mapper, Reducer {

  private SortedMap<Object, Long> longCounters = null;

  /* 用于计数 */
  protected Long addLongValue(Object name, long inc) {
    Long val = this.longCounters.get(name);
    Long retv;
    if (val == null) {
      retv = inc;
    } else {
      retv = val + inc;
    }
    this.longCounters.put(name, retv);
    return retv;
  }

  protected String getReport() {
    StringBuilder sb = new StringBuilder();

    for (Entry<Object, Long> e: this.longCounters.entrySet()) {
      sb.append(e.getKey().toString())
          .append("\t")
          .append(e.getValue())
          .append("\n");
    }
    return sb.toString();
  }

  public void configure(JobConf job) {
    this.longCounters = new TreeMap<Object, Long>();
  }
}
```

**`CompositeKey`（复合键 = join key + 小文件指示器）**

```java
public class CompositeKey implements WritableComparable<CompositeKey> {

	private String key = "";
	private long order = 0;

  public CompositeKey() {
  }

  public CompositeKey(String key, long order) {
    this.key = key;
    this.order = order;
  }

	public String getKey() {
		return this.key;
	}

	public long getOrder() {
		return this.order;
	}

  public void setKey(String key) {
    this.key = key;
  }

  public void setOrder(long order) {
    this.order = order;
  }

  @Override
	public void readFields(DataInput in) throws IOException {
		this.key = in.readUTF();
		this.order = in.readLong();
	}

	@Override
	public void write(DataOutput out) throws IOException {
		out.writeUTF(key);
		out.writeLong(this.order);
	}

	@Override
	public int compareTo(CompositeKey other) {
		if (this.key.compareTo(other.key) != 0) {
			return this.key.compareTo(other.key);
		} else if (this.order != other.order) {
			return order < other.order ? -1 : 1;
		} else {
			return 0;
		}
	}

	public static class CompositeKeyComparator extends WritableComparator {
		public CompositeKeyComparator() {
			super(CompositeKey.class);
		}

		public int compare(byte[] b1, int s1, int l1, byte[] b2, int s2, int l2) {
			return compareBytes(b1, s1, l1, b2, s2, l2);
		}
	}

  @Override
  public String toString() {
    return ToStringBuilder.reflectionToString(this);
  }

	static { // register this comparator
		WritableComparator.define(CompositeKey.class,
				new CompositeKeyComparator());
	}
}
```

**`OutputValue` 与 `TextTaggedOutputValue`**

```java
public abstract class OutputValue implements Writable {
  protected BooleanWritable smaller;

  public OutputValue() {
    this.smaller = new BooleanWritable(false);
  }

  public BooleanWritable isSmaller() {
    return smaller;
  }

  public void setSmaller(BooleanWritable smaller) {
    this.smaller = smaller;
  }

  public abstract Writable getData();

  public OutputValue clone(JobConf job) {
    return WritableUtils.clone(this, job);
  }

  @Override
  public String toString() {
    return ToStringBuilder.reflectionToString(this);
  }
}
```

```java
public class TextTaggedOutputValue extends OutputValue {

  private Text data;

  public TextTaggedOutputValue() {
    this.data = new Text("");
  }

  public TextTaggedOutputValue(Text data) {
    this.data = data;
  }

  public Writable getData() {
    return data;
  }

  public void setData(Text data) {
    this.data = data;
  }

  public void write(DataOutput out) throws IOException {
    this.smaller.write(out);
    this.data.write(out);
  }

  public void readFields(DataInput in) throws IOException {
    this.smaller.readFields(in);
    this.data.readFields(in);
  }
}
```

**`OptimizedDataJoinMapperBase`**

```java
/*
	这个类收集一个数据集作为小数据集，然后生成输出key和value。它的configure方法在
	mapper构造时被调用，主要用于标记每个数据集，这样reducer能区分这些数据集，也
	能用于确定处理的数据集是大的还是小的
*/
public abstract class OptimizedDataJoinMapperBase extends OptimizedJobBase {

	protected String inputFile = null;
	protected JobConf job = null;
	protected Text inputTag = null;
	protected Reporter reporter = null;
	// 上面定义
	protected CompositeKey outputKey = new CompositeKey();
	protected BooleanWritable smaller;

	public void configure(JobConf job) {
		super.configure(job);
		this.job = job;
		// 读取 input split的文件名
		this.inputFile = job.get("map.input.file");
		// 保存这个input split的逻辑标识符
		this.inputTag = generateInputTag(this.inputFile);
		// 保存有关这个数据集是否是最小的结果
		if (isInputSmaller(this.inputFile)) {
			smaller = new BooleanWritable(true);
			outputKey.setOrder(0);
		} else {
			smaller = new BooleanWritable(false);
			outputKey.setOrder(1);
		}
	}

	// 返回一个表示数据集的唯一标识符
	protected abstract Text generateInputTag(String inputFile);

	 /*
		OutputValue上面定义，生成一个OutputValue。如果用户需要
		执行过滤和投影，也可以在此方法中执行，并返回一个null
	 */
	protected abstract OutputValue genMapOutputValue(Object o);

	 // 创建map输出键，在合并中被用于将数据组合到一起
	protected abstract String genGroupKey(Object key, OutputValue aRecord);

	// 必须确定当前数据集是否为最小的
	protected abstract boolean isInputSmaller(String inputFile);

	public void map(Object key, Object value, OutputCollector output, Reporter reporter) throws IOException {
		if (this.reporter == null) {
			this.reporter = reporter;
		}
		addLongValue("totalCount", 1);
		// 创建map输出值
		OutputValue aRecord = genMapOutputValue(value);
		// 如果返回null，则需要丢弃这个记录
		if (aRecord == null) {
			addLongValue("discardedCount", 1);
			return;
		}
		// 更新输出值，显示它是否来自于最小的数据集
		aRecord.setSmaller(smaller);
		// 检索组键，这个是map的输出键
		String groupKey = genGroupKey(key, aRecord);
		// 如果返回NULL，则丢弃这个记录
		if (groupKey == null) {
			addLongValue("nullGroupKeyCount", 1);
			return;
		}
		outputKey.setKey(groupKey);
		// 输出键值对
		output.collect(outputKey, aRecord);
		addLongValue("collectedCount", 1);
	}

	public void close() throws IOException {
		if (this.reporter != null) {
			this.reporter.setStatus(super.getReport());
		}
	}

	public void reduce(Object arg0, Iterator arg1, OutputCollector arg2, Reporter arg3) throws IOException {
		// TODO Auto-generated method stub
	}
}
```

> [!note] 核心考点：`setOrder(0)` vs `setOrder(1)` 是二次排序的灵魂
> **小数据集的 `CompositeKey.order = 0`，大数据集的 `order = 1`**。排序按整个 CompositeKey 进行 → **同一 join key 下，小数据集的记录一定排在大数据集前面** → reducer 才能"先缓存小的，再流式处理大的"。
> map 输出的复合 key/value 布局：
> ```
> <<class>> CompositeKey                    <<class>> OutputValue
> Join Key  |  Small file indicator         Small file indicator  |  Custom value for joining
>    ↓
> partition key（分区只用 Join Key）
> ```

**`OptimizedDataJoinReducerBase`**

```java
public abstract class OptimizedDataJoinReducerBase extends OptimizedJobBase {

	protected Reporter reporter = null;

	private long maxNumOfValuesPerGroup = 100;

	protected long largestNumOfValues = 0;

	protected long numOfValues = 0;

	protected long collected = 0;

	protected JobConf job;

	public void close() throws IOException {
		if (this.reporter != null) {
			this.reporter.setStatus(super.getReport());
		}
	}

	public void configure(JobConf job) {
		super.configure(job);
		this.job = job;
		this.maxNumOfValuesPerGroup = job.getLong("datajoin.maxNumOfValuesPerGroup", 100);
	}

	/*
		因为可以保证小文件的值比大文件的值提前到达reducer，所以可以缓存所有的小数据集值，且当开始查看大数据集
		的值时，将每个值与缓存值进行合并
	*/
	public void reduce(Object key, Iterator values, OutputCollector output, Reporter reporter) throws IOException {
		if (this.reporter == null) {
			this.reporter = reporter;
		}

		CompositeKey k = (CompositeKey) key;

		System.out.println("K[" + k + "]");
		// 创建一个用于存储小数据集的缓存值
		List<OutputValue> smaller = new ArrayList<OutputValue>();
		this.numOfValues = 0;

		while (values.hasNext()) {
			numOfValues++;

			Object value = values.next();

			System.out.println("  V[" + value + "]");

			if (this.numOfValues % 100 == 0) {
				reporter.setStatus("key: " + key.toString() + " numOfValues: " + this.numOfValues);
			}

			if (this.numOfValues > this.maxNumOfValuesPerGroup) {
				continue;
			}

			OutputValue cloned = ((OutputValue) value).clone(job);
			// 如果它来自于小数据集，就缓存它
			if (cloned.isSmaller().get()) {
				smaller.add(cloned);
			} else {
				// 如果来自大数据集，就执行合并操作
				joinAndCollect(k, smaller, cloned, output, reporter);
			}
		}

		if (this.numOfValues > this.largestNumOfValues) {
			this.largestNumOfValues = numOfValues;
			LOG.info("key: " + key.toString() + " this.largestNumOfValues: " + this.largestNumOfValues);
		}

		addLongValue("groupCount", 1);
	}

	// 小数据集与大数据集合并操作
	private void joinAndCollect(CompositeKey key, List<OutputValue> smaller, OutputValue value, OutputCollector output, Reporter reporter)
			throws IOException {
		if (smaller.size() < 1) {
			// 调用实现外合并的合并方法
			OutputValue combined = combine(key.getKey(), null, value);
			collect(key, combined, output, reporter);
		} else {
			for (OutputValue small : smaller) {
				// 每个小数据集的值是否与大数据集的值进行合并
				OutputValue combined = combine(key.getKey(), small, value);
				// 调用collect方法，如果没有返回NULL，它将输出合并的数据集
				collect(key, combined, output, reporter);
			}
		}
	}

	private static Text outputKey = new Text();

	private void collect(CompositeKey key, OutputValue combined, OutputCollector output, Reporter reporter) throws IOException {
		this.collected += 1;
		addLongValue("collectedCount", 1);
		if (combined != null) {
			outputKey.set(key.getKey());
			output.collect(outputKey, combined.getData());
			reporter.setStatus("key: " + key.toString() + " collected: " + collected);
			addLongValue("actuallyCollectedCount", 1);
		}

	}

	// 必须事先合并数据集，并返回这个发送给reducer的值
	protected abstract OutputValue combine(String key, OutputValue smallValue, OutputValue largeValue);

	public void map(Object arg0, Object arg1, OutputCollector arg2, Reporter arg3) throws IOException {
		throw new IOException("Unsupported operation");
	}
}
```

> [!warning] 两个防炸内存的护栏（必记）
> 1. `maxNumOfValuesPerGroup`，默认 **100**，由配置 **`datajoin.maxNumOfValuesPerGroup`** 控制；**超过就 `continue` 丢弃**（不是报错）——这是防止单个 join key 爆炸（即 **数据倾斜**）的兜底。
> 2. `OutputValue.clone(job)` 是**必须的**：MapReduce 会**复用 value 对象**，直接把 `value` 塞进 `ArrayList` 会得到一堆指向同一对象的引用。**必须 clone。**

**实现类：`SampleMap` / `SampleReduce`**

```java
/*
 * 实现类主要负责创建map的输出key和value，以及负责告诉框架当前的输入
 * 是否是被合并的数据集中较小的那一个
 */
public class SampleMap extends OptimizedDataJoinMapperBase {

	private boolean smaller;

	@Override
	protected Text generateInputTag(String inputFile) {
		/* 设定user.txt文件是较小的一个
		 * 	因为每个Map任务对应一个input split，会有多个SampleMap被创建，因此将smaller设定为成员变量
		 */
		smaller = inputFile.contains("users.txt");
		return new Text(inputFile);
	}

	/*
	 * 这个作业使用KeyValueTextInputFormat，所以键包含用户名，且这个用户名是
	 * 可并字段。
	 * 对于这样的文本使用KeyValueTextInputFormat解析
			anne	22	NY
			joe	39	CO
			alison	35	NY
			...
			结果为：
			anne作为map函数输入的key，    22	NY作为map函数输入的value
	 */
	@Override
	protected String genGroupKey(Object key, OutputValue output) {
		return key.toString();
	}

	@Override
	protected boolean isInputSmaller(String inputFile) {
		// 表明这个input split是否来自较小的文件，smaller已经在generateInputTag生成过，因此直接使用作为返回值
		return smaller;
	}

	/*
	 * 生成发送给reduce端的输出。另外，由于这个作业将使用KeyValueTextInputFormat，
	 * 那么值将包含用户信息，且这个值需要返回给调用者
	 */
	@Override
	protected OutputValue genMapOutputValue(Object o) {
		return new TextTaggedOutputValue((Text) o);
	}
}
```

> [!note] `KeyValueTextInputFormat` 的解析规则（本例基础）
> 输入行 `anne\t22\tNY` → **key = `anne`（第一个分隔符前的部分），value = `22\tNY`（剩下的全部）**。所以它天然适合"第一列是 join key"的 KV 文本。

```java
public class SampleReduce extends OptimizedDataJoinReducerBase {

	private TextTaggedOutputValue output = new TextTaggedOutputValue();
	private Text textOutput = new Text();

	@Override
	protected OutputValue combine(String key, OutputValue smallValue, OutputValue largeValue) {
		// 因为正在执行inner join，只要两个值中任何一个包含NULL，就会导致无法join，因此不生成reduce端输出
		if (smallValue == null || largeValue == null) {
			return null;
		}
		// 合并同一键的值，并将其作为reduce端的输出
		Object[] values = { smallValue.getData(), largeValue.getData() };
		textOutput.set(StringUtils.join(values, "\t"));
		output.setData(textOutput);
		return output;
	}
}
```

> [!note] inner join vs outer join 在这个框架里的差别
> 就在这一个 `combine` 方法里：**`smallValue == null || largeValue == null` 时返回 `null` = inner join**；如果**只在一方为 null 时仍返回组合结果 = outer join**。

**分区器 / 排序比较器 / 分组比较器**

```java
public class CompositeKeyPartitioner implements Partitioner<CompositeKey, OutputValue> {

	@Override
	public int getPartition(CompositeKey key, OutputValue value,
			int numPartitions) {
		return Math.abs(key.getKey().hashCode() * 127) % numPartitions;
	}

  @Override
  public void configure(JobConf job) {
  }
}
```

```java
public class CompositeKeyOnlyComparator extends WritableComparator {

	protected CompositeKeyOnlyComparator() {
		super(CompositeKey.class, true);
	}

	@Override
	public int compare(WritableComparable o1, WritableComparable o2) {

		CompositeKey p1 = (CompositeKey) o1;
		CompositeKey p2 = (CompositeKey) o2;

		return p1.getKey().compareTo(p2.getKey());

	}
}
```

```java
public class SampleMain {
	public static void main(String... args) throws Exception {

		JobConf job = new JobConf();
		job.setJarByClass(SampleMain.class);

		String input = args[0];
		Path output = new Path(args[1]);

		output.getFileSystem(job).delete(output, true);

		job.setMapperClass(SampleMap.class);
		job.setReducerClass(SampleReduce.class);

		job.setInputFormat(KeyValueTextInputFormat.class);

		job.setMapOutputKeyClass(CompositeKey.class);
		job.setMapOutputValueClass(TextTaggedOutputValue.class);
		job.setOutputKeyClass(Text.class);
		job.setOutputValueClass(Text.class);

		// 设置分区函数
		job.setPartitionerClass(CompositeKeyPartitioner.class);
		// 设置key二次比较函数
		job.setOutputKeyComparatorClass(CompositeKeyComparator.class);
		// 设置reduce阶段的分组函数
		job.setOutputValueGroupingComparator(CompositeKeyOnlyComparator.class);

		FileInputFormat.setInputPaths(job, input);
		FileOutputFormat.setOutputPath(job, output);

		JobClient.runJob(job);
	}
}
```

> [!warning] 三个比较器各看复合键的哪一部分（必背表格）
> | 角色 | 配置 | 使用复合键的哪部分 |
> |---|---|---|
> | **Partitioner** | `setPartitionerClass` | **只用 natural key**（保证同 join key 进同一 reducer） |
> | **Sort Comparator** | `setOutputKeyComparatorClass` | **整个组合键**（先 join key，再 order） |
> | **Grouping Comparator** | `setOutputValueGroupingComparator` | **只用 natural key**，忽略 secondary key |

#### 4.1.2 Replicated Join

**动机**：如果想**减少网络排序和传输所有数据到 reduce 端的开销**，一方面可以在 repartition join 上支持过滤和投影；另一方面就是使用 **replicated join** 和 **semi-join** 这两个策略。

**机制**（map-side join）：**最小的数据集被复制到所有 map 主机上**。前提是**其中有一个小数据集小到足够缓存进内存**。

1. 用**分布式缓存**机制把最小数据集复制到运行 map 任务的节点上；
2. 用 **map 任务的初始化方法**把最小数据集加载到**哈希表**；
3. 处理大数据集的 map 函数**接收每条记录的主键并查小数据集的哈希表**；
4. 合并大数据集记录和所有匹配合并值的小数据集记录。

> [!info] 建议复习原书图表：replicated join 架构图（第 4 章 4.1.2）
> `分布式缓存 Users(小数据集) --①从分布式缓存中读取用户数据--> Map initialization --②创建缓存--> User hashtable --③查找并输入用户的map函数--> Map function --④输出合并的用户值-->`
> 核心结论：**整个过程没有 reduce（`setNumReduceTasks(0)`）**——shuffle/sort 的开销被完全消除，代价是每个 map 都要把小表加载一遍。

**通用框架（`GenericReplicatedJoin`）要点**：
- **动态确定分布式缓存内容是否比 input split 大**；如果反过来（input split 更小），就**缓存 map 输入数据**，并通过 mapper 的 **`cleanup` 方法**进行数据合并。
- **缺点**：**每个 map 任务在启动时都必须读取分布式缓存的数据**。
- Hadoop 自带包里有一个 map 端合并类，但它**要求输入文件的所有数据集被存储到不同分区中**，导致运行合并机制前需要大量前期处理。

**类关系**：

```
                         <<interface>>
                              Mapper
                                 ↑ extends
                     GenericReplicatedJoin              DistributedCacheFileReader
  ----------------------------------------------------------------              ↑ implements
  |--Pair readFromInputFormat(Object key, Object value)        TextDistributedCacheFileReader
  |--DistributedCacheFileReader getDistributedCacheReader()---->
  |--Pair join(Pair inputSplitPair, Pair distCachePair)
  |--@Override void setup(Context context)
  |--@Override void map(Object key, Object value, Context context)
  |--@Override void cleanup(Context context)
```

**`DistributedCacheFileReader` 与 `TextDistributedCacheFileReader`**

```java
public interface DistributedCacheFileReader<K, V> extends Iterable<Pair<K, V>> {
	public void init(File f) throws IOException;

	public void close();
}
```

```java
public class TextDistributedCacheFileReader implements DistributedCacheFileReader<String, String>, Iterator<Pair<String, String>> {
	LineIterator iter;

	@Override
	public void init(File f) throws IOException {
		iter = FileUtils.lineIterator(f);
	}

	@Override
	public void close() {
		iter.close();
	}

	@Override
	public Iterator<Pair<String, String>> iterator() {
		return this;
	}

	@Override
	public boolean hasNext() {
		return iter.hasNext();
	}

	@Override
	public Pair<String, String> next() {
		String line = iter.next();
		Pair<String, String> pair = new Pair<String, String>();
		String[] parts = StringUtils.split(line, "\t", 2);
		pair.setKey(parts[0]);
		if (parts.length > 1) {
			pair.setData(parts[1]);
		}
		return pair;
	}

	@Override
	public void remove() {
		throw new UnsupportedOperationException();
	}
}
```

```java
public class Pair<K, V> {
	private K key;
	private V data;

	public Pair() {
	}

	public Pair(K key, V data) {
		this.key = key;
		this.data = data;
	}

	public K getKey() {
		return key;
	}

	public void setKey(K key) {
		this.key = key;
	}

	public V getData() {
		return data;
	}

	public void setData(V data) {
		this.data = data;
	}
}
```

**`GenericReplicatedJoin`**

```java
/*
 * 它可以直接处理KeyValueTextInputFormat和TextOutputFormat，并假设每个文件
 * 中的第一个标签是join key，但是合并类可以被扩展成支持任意数据格式
 */
public class GenericReplicatedJoin extends Mapper<Object, Object, Object, Object> {

	private Map<Object, List<Pair>> cachedRecords = new HashMap<Object, List<Pair>>();
	private boolean distributedCacheIsSmaller;
	private Path[] distributedCacheFiles;

	/**
	 * 将一个input split中的记录转换为Pair对象，该方法可以被子类
	 * 扩展，用于处理任何InputFormat
	 */
	public Pair readFromInputFormat(Object key, Object value) {
		return new Pair<String, String>(key.toString(), value.toString());
	}

	/*
	 * 该方法可以被子类扩展，支持分布式缓存中的任何格式的文件
	 */
	public DistributedCacheFileReader getDistributedCacheReader() {
		return new TextDistributedCacheFileReader();
	}

	/*
	 * 用于决定分布式缓存中的文件是否比input split小，如果小，就将它们加载到HashMap中
	 */
	@Override
	protected void setup(Context context) throws IOException, InterruptedException {

		distributedCacheFiles = DistributedCache.getLocalCacheFiles(context.getConfiguration());

		int distCacheSizes = 0;
		// 列出分布式缓存中所有文件大小
		for (Path distFile : distributedCacheFiles) {
			File distributedCacheFile = new File(distFile.toString());
			distCacheSizes += distributedCacheFile.length();
		}

		if (context.getInputSplit() instanceof FileSplit) {
			FileSplit split = (FileSplit) context.getInputSplit();

			long inputSplitSize = split.getLength();

			// 如果input split来自于一个文件，需要确定分布式缓存文件是否比input split小
			distributedCacheIsSmaller = (distCacheSizes < inputSplitSize);
		} else {
			/*
			 * 如果input split不是来自于一个文件，那么假设分布式缓存更小，因为没有办
			 * 法知道input split的大小
			 */
			distributedCacheIsSmaller = true;
		}

		System.out.println("distributedCacheIsSmaller = " + distributedCacheIsSmaller);

		if (distributedCacheIsSmaller) {
			for (Path distFile : distributedCacheFiles) {
				File distributedCacheFile = new File(distFile.toString());
				DistributedCacheFileReader reader = getDistributedCacheReader();
				// 调用一个方法使用DistributedCacheFileReader读取分布式缓存文件中的记录
				reader.init(distributedCacheFile);
				// 将每个记录添加到本地HashMap中
				for (Pair p : (Iterable<Pair>) reader) {
					addToCache(p);
				}
				reader.close();
			}
		}
	}

	private void addToCache(Pair pair) {
		List<Pair> values = cachedRecords.get(pair.getKey());
		if (values == null) {
			values = new ArrayList<Pair>();
			cachedRecords.put(pair.getKey(), values);
		}
		values.add(pair);
	}

	/*
	 * map 函数用于行合并，要么缓存key/value对，这主要取决于setup方法是否缓存了
	 * 分布式缓存数据来决定
	 */
	@Override
	protected void map(Object key, Object value, Context context) throws IOException, InterruptedException {
		System.out.println("K[" + key + "]");

		Pair pair = readFromInputFormat(key, value);
		/*
		 * 如果分布式缓存数据被加载到内存，则将提供给map方法的元组与这个
		 * 缓存数据进行合并，否则，它缓存这个map元组供后面的cleanup方法使用
		 */
		if (distributedCacheIsSmaller) {
			joinAndCollect(pair, context);
		} else {
			addToCache(pair);
		}
	}

	/*
	 *	合并的方法：将字符串类型的值连接到一起
	 */
	public Pair join(Pair inputSplitPair, Pair distCachePair) {
		StringBuilder sb = new StringBuilder();
		if (inputSplitPair.getData() != null) {
			sb.append(inputSplitPair.getData());
		}
		sb.append("\t");
		if (distCachePair.getData() != null) {
			sb.append(distCachePair.getData());
		}
		return new Pair<Text, Text>(new Text(inputSplitPair.getKey().toString()), new Text(sb.toString()));
	}

	public void joinAndCollect(Pair p, Context context) throws IOException, InterruptedException {
		List<Pair> cached = cachedRecords.get(p.getKey());
		if (cached != null) {
			for (Pair cp : cached) {
				Pair result;
				/*
				 * 确保join方法调用时参数是按顺序给予的，来自于input split的记录在最前面，
				 * 分布式缓存记录在第二个参数上
				 */
				if (distributedCacheIsSmaller) {
					result = join(p, cp);
				} else {
					result = join(cp, p);
				}
				if (result != null) {
					context.write(result.getKey(), result.getData());
				}
			}
		}
	}

	/*
	 * 如果input split比分布式缓存数据小，map的cleanup方法将读取分布式缓存中的数据，并将
	 * 这些数据与map函数生成的缓存数据进行合并
	 */
	@Override
	protected void cleanup(Context context) throws IOException, InterruptedException {
		if (!distributedCacheIsSmaller) {
			System.out.println("Outputting in cleanup");

			for (Path distFile : distributedCacheFiles) {
				File distributedCacheFile = new File(distFile.toString());
				DistributedCacheFileReader reader = getDistributedCacheReader();
				reader.init(distributedCacheFile);
				for (Pair p : (Iterable<Pair>) reader) {
					joinAndCollect(p, context);
				}
				reader.close();
			}
		}
	}
}
```

**驱动 `Main`**

```java
public class Main {
	public static void main(String... args) throws Exception {
		runJob(new Path(args[0]), new Path(args[1]), new Path(args[2]));
	}

	public static void runJob(Path inputPath, Path smallFilePath, Path outputPath) throws Exception {

		Configuration conf = new Configuration();

		FileSystem fs = smallFilePath.getFileSystem(conf);

		FileStatus smallFilePathStatus = fs.getFileStatus(smallFilePath);
		// 将小的数据集加载到分布式缓存中
		if (smallFilePathStatus.isDir()) {
			for (FileStatus f : fs.listStatus(smallFilePath)) {
				if (f.getPath().getName().startsWith("part")) {
					DistributedCache.addCacheFile(f.getPath().toUri(), conf);
				}
			}
		} else {
			DistributedCache.addCacheFile(smallFilePath.toUri(), conf);
		}

		Job job = new Job(conf);

		job.setJarByClass(Main.class);
		job.setMapperClass(GenericReplicatedJoin.class);

		job.setInputFormatClass(KeyValueTextInputFormat.class);

		job.setNumReduceTasks(0);

		outputPath.getFileSystem(conf).delete(outputPath, true);

		FileInputFormat.setInputPaths(job, inputPath);
		FileOutputFormat.setOutputPath(job, outputPath);

		job.waitForCompletion(true);
	}
}
```

> [!note] 核心考点：`cleanup` 分支的意义
> 通常小表进缓存、大表流式过 map。但**当 input split 反而比分布式缓存文件还小时**，框架**反过来做**：map 阶段把 input split 缓存到 `HashMap`，**在 `cleanup` 里流式读分布式缓存文件并 join**。
> `joinAndCollect` 里 `result = join(cp, p)`（参数顺序调换）保证**输出永远是"input split 记录在前、分布式缓存记录在后"**。

#### 4.1.3 Semi-join

**决策逻辑**：当合并两个数据集时，**最好的选择通常是 repartition join**（利用整个 MapReduce 框架执行 reduce-side join）。**如果不能将数据集缩减到 map 端能缓存的大小，repartition join 是唯一的选择**；但如果**可以把其中一个数据集缩减到可处理大小**，就不必用 repartition join。

> [!note] 典型场景
> 合并**用户日志**和 **OLTP 用户数据**两个大型数据集——**两者都不可能缓存进 map 的内存** → 需要 reduce-side join。
> 但**如果可以缩减用户日志记录使其适合加载入内存**，这时 **semi-join** 就能解决问题。

##### 技术点 20 实现 semi-join

**问题**：需要合并大数据集，同时**避免 shuffle 和排序带来的开销**。
**解决方案**：使用**三个 MapReduce 作业**把两个数据集合并到一起，且**可以避免 reducer-side join**。适用场景：**其中一个大数据集过滤掉不匹配的记录后，大小刚好在内存能处理的范围之中**。

> [!info] 建议复习原书图表：semi-join 三作业流程图（第 4 章 4.1.3）
> Job1：`User logs --输出唯一的用户名--> Map --> 单个reduce --> 日志文件中的唯一用户名`
> Job2：分布式缓存放"日志中的唯一用户名"，`Users --> Map(replicated join) --> Users that exist in logs`
> Job3：分布式缓存放"Job2 的结果（过滤后的用户）"，`User logs --> Map(replicated join) --> 连接结果`
> 核心结论：**semi-join 的本质是"先用一次小代价的全量扫描把一侧的 key 集合抽出来做过滤器，把另一侧削小到能进内存，然后退化成两次 replicated join"**。

**作业 1：抽取日志中的唯一用户名**

- 第一个 MapReduce 作业产生一组存在于日志文件中的**唯一用户名称**。
- 用 **map 函数执行用户名称的投影**；为了减少 map 和 reduce 之间的数据传输量，**用 map 任务以 `HashSet` 形式缓存所有用户名称，并在 `cleanup` 方法中输出 `HashSet` 的值**。

```java
public class UniqueHashedKeyJob {
	public static void main(String... args) throws Exception {
		runJob(new Path(args[0]), new Path(args[1]));
	}

	public static void runJob(Path inputPath, Path outputPath) throws Exception {

		Configuration conf = new Configuration();

		Job job = new Job(conf);

		job.setJarByClass(UniqueHashedKeyJob.class);
		job.setMapperClass(Map.class);
		job.setReducerClass(Reduce.class);

		job.setInputFormatClass(KeyValueTextInputFormat.class);
		job.setMapOutputKeyClass(Text.class);
		job.setMapOutputValueClass(NullWritable.class);
		job.setOutputKeyClass(Text.class);
		job.setOutputValueClass(NullWritable.class);

		outputPath.getFileSystem(conf).delete(outputPath, true);

		FileInputFormat.setInputPaths(job, inputPath);
		FileOutputFormat.setOutputPath(job, outputPath);

		if (!job.waitForCompletion(true)) {
			throw new Exception("Job failed");
		}
	}

	public static class Map extends Mapper<Text, Text, Text, NullWritable> {
		// 创建HashSet以缓存用户名
		private Set<String> keys = new HashSet<String>();

		@Override
		protected void map(Text key, Text value, Context context) throws IOException, InterruptedException {
			System.out.println("K[" + key + "]");
			// 将用户名添加到缓存中
			keys.add(key.toString());
		}

		@Override
		protected void cleanup(Context context) throws IOException, InterruptedException {
			Text outputKey = new Text();
			for (String key : keys) {
				System.out.println("OutK[" + key + "]");
				outputKey.set(key);
				// 写出用户名称
				context.write(outputKey, NullWritable.get());
			}
		}
	}

	public static class Reduce extends Reducer<Text, NullWritable, Text, NullWritable> {
		@Override
		protected void reduce(Text key, Iterable<NullWritable> values, Context context) throws IOException, InterruptedException {
			// 写出用户名称
			context.write(key, NullWritable.get());
		}
	}
}
```

> [!warning] 易错点：这个 `HashSet` 缓存是**每个 map 任务一份**
> `keys` 是 mapper 的**实例成员**，所以**每个 map 任务各自去重**，不是全局去重——全局去重由后面的 **reduce** 完成（同 key 汇总后只输出一次）。
> 风险：如果单个 split 内唯一用户名极多，`HashSet` 会撑爆 map 内存。**这招只适用于 key 基数可控的场景。**

**作业 2：过滤掉日志中不存在于用户表的用户**

- 第二步是一个**复杂的过滤作业**，目的是**删除用户数据集中不存在于日志文件中的用户**。
- 它**只在 map 端运行**（`setNumReduceTasks(0)`），使用 replicated join 缓存"出现在日志文件中的用户名称"，再与用户数据集合并。
- **作业 1 输出的唯一用户信息将远远小于整个用户数据集**，这使得它自然可以被缓存到内存中。

```java
public class ReplicatedFilterJob extends GenericReplicatedJoin {
	public static void main(String... args) throws Exception {
		runJob(new Path(args[0]), new Path(args[1]), new Path(args[2]));
	}

	public static void runJob(Path usersPath, Path uniqueUsersPath, Path outputPath) throws Exception {

		Configuration conf = new Configuration();

		FileSystem fs = uniqueUsersPath.getFileSystem(conf);

		FileStatus uniqueUserStatus = fs.getFileStatus(uniqueUsersPath);

		if (uniqueUserStatus.isDir()) {
			for (FileStatus f : fs.listStatus(uniqueUsersPath)) {
				if (f.getPath().getName().startsWith("part")) {
					DistributedCache.addCacheFile(f.getPath().toUri(), conf);
				}
			}
		} else {
			DistributedCache.addCacheFile(uniqueUsersPath.toUri(), conf);
		}

		Job job = new Job(conf);

		job.setJarByClass(ReplicatedFilterJob.class);
		job.setMapperClass(ReplicatedFilterJob.class);

		job.setNumReduceTasks(0);

		job.setInputFormatClass(KeyValueTextInputFormat.class);

		outputPath.getFileSystem(conf).delete(outputPath, true);

		FileInputFormat.setInputPaths(job, usersPath);
		FileOutputFormat.setOutputPath(job, outputPath);

		if (!job.waitForCompletion(true)) {
			throw new Exception("Job failed");
		}
	}

	/*
	 * 覆盖父类的join方法，父类默认是对两个数据集inputSplitPair和distCachePair
	 * 进行合并最终生成一个输出值，如果想改变这个输出结果，只希望输出
	 * 用户表中的信息，则如下
	 */
	@Override
	public Pair join(Pair inputSplitPair, Pair distCachePair) {
		return inputSplitPair;
	}
}
```

> [!note] 核心考点：`join` 返回 `inputSplitPair` = 只做过滤不做合并
> 这一步的语义是**半连接（semi-join）**：我只要"**在日志里出现过的用户**"，**不需要把日志字段拼上来**。所以 `join` 直接把第一个参数原样返回即可。

**作业 3：过滤后的用户 × 原始用户日志**

- 最后一步：把作业 2 输出的**过滤用户**与**原始用户日志**合并。
- 过滤后的用户**小到足以被加载到内存中**，允许把它们加载到分布式缓存中。

```java
public class FinalJoinJob {
	public static void main(String... args) throws Exception {
		runJob(new Path(args[0]), new Path(args[1]), new Path(args[2]));
	}

	public static void runJob(Path userLogsPath, Path usersPath, Path outputPath) throws Exception {

		Configuration conf = new Configuration();

		FileSystem fs = usersPath.getFileSystem(conf);

		FileStatus usersStatus = fs.getFileStatus(usersPath);

		if (usersStatus.isDir()) {
			for (FileStatus f : fs.listStatus(usersPath)) {
				if (f.getPath().getName().startsWith("part")) {
					DistributedCache.addCacheFile(f.getPath().toUri(), conf);
				}
			}
		} else {
			DistributedCache.addCacheFile(usersPath.toUri(), conf);
		}

		Job job = new Job(conf);

		job.setJarByClass(FinalJoinJob.class);
		job.setMapperClass(GenericReplicatedJoin.class);

		job.setNumReduceTasks(0);

		job.setInputFormatClass(KeyValueTextInputFormat.class);

		outputPath.getFileSystem(conf).delete(outputPath, true);

		FileInputFormat.setInputPaths(job, userLogsPath);
		FileOutputFormat.setOutputPath(job, outputPath);

		if (!job.waitForCompletion(true)) {
			throw new Exception("Job failed");
		}
	}
}
```

> 作业 3 再次使用 replicated join，但**这次不覆盖 `join`，使用默认的 join 方法**对两个数据集中的数据进行合并。

#### 4.1.4 为你的数据挑选最优的合并策略

**决策树（必背）**：

```
                    是否有一个数据集可以被加载到内存？
                                  |
              -----------------------------------------------
              | No                                          | Yes
              |                                     在执行预处理步骤后，
              |                                     数据集可以被减小到
              |                                     内存能够加载的大小？
              |                                              |
              |                              -------------------------------
              |                              | No                      | Yes
    |---------------|---------------|   repartition join          semi-join
    |No                          |Yes
repartition join          replicated join
```

| 场景 | 选择的策略 |
|---|---|
| **没有任何**数据集能加载到内存 | **repartition join**（reduce-side） |
| **有一个**数据集能加载到内存 | **replicated join**（map-side） |
| 都不够小，但**预处理（过滤）后**有一个能进内存 | **semi-join**（三个作业） |

### 4.2 排序

**MapReduce 对数据进行排序的两个原因**：
1. **排序允许 MapReduce 对 map key 进行分组**，就可以对每个唯一的 map key 调用 reduce 任务；
2. **当有特定用户实例需要排序时**，允许用户对作业结果进行排序——例如**查看 N 个最活跃的用户或网页**。

**用到排序的两种情况**：

| 情况 | 含义 | 例子 |
|---|---|---|
| **① 二次排序** | 允许对 reduce 端 key 进行排序 | 希望通过**股票代码**排序，再通过**每个股票的报价时间**做二次排序 |
| **② 对所有 reduce 端输出排序** | 适用于需要从数据集提取**顶部或底部 N 个元素** | Top-N |

#### 4.2.1 二次排序

**定义**：二次排序让**一些记录比其他记录先到达 reduce 端**。

> [!info] 建议复习原书图表：二次排序在 MapReduce 中的三个作用点（第 4 章 4.2.1）
> 数据流：`map function → Collector → #partitioner# → Spill --#RawComparator#(sort)--> Local disk`，然后 `MapOutputServlet → Copy → sort --#RawComparator#(sort)--> Local disk → Reduce`，最后 `Reduce function` 前还有 `#RawComparator#(group)`。
> 核心结论：**排序比较器（RawComparator sort）在 map 端和 reduce 端都被使用，而分组比较器（RawComparator group）只在 reduce 端分组时用**——这就是"三处可插拔点"。

**影响排序的三个方面**：

| 方面 | 类 / 配置 | 作用 |
|---|---|---|
| **a. 分区** | `Partitioner` | **决定接收记录的 reducer**；在 map 输出收集过程中被调用，用于确定哪些 reduce 端应该接收 map 输出 |
| **b. 排序** | `RawComparator`（sort） | **决定如何排序记录**；用于对各自分区中的 map 输出排序，**map 端和 reduce 端都使用** |
| **c. 分组** | `RawComparator`（group） | **决定如何调用单个 reducer 函数对排序后的记录进行分组**；负责通过被排序的记录**确定分组边界** |

> [!warning] 默认行为
> MapReduce 的默认行为是**通过这三种函数计算 map 函数发送的整个输出 key**——即不区分 natural key 与 secondary key。

##### 技术点 21 二次排序的实现

**问题**：利用二次排序，通过 **natural key** 对发送到单个 reduce 端调用函数上的**值**进行排序。
**解决方案**：编写**分区器、排序比较器和分组比较器**——这三者都是二次排序必须的。

**例子**：对人名排序——**主排序（natural key）按姓氏，二次排序（secondary key）按名字**。

**复合输出 key 的两个部分**：

| 部分 | 用途 |
|---|---|
| **natural key** | 被用于**合并（join / 分组）** |
| **secondary key** | 被用于**通过 natural key 对传送到 reduce 端的所有值进行排序** |

```
                按整个组合键进行排序
                        ↓
                Composite key                        Composite value
        Last name      First name            Natural value       First name
```

**复合 key `Person`**

```java
/*
 * 复合key定义
 */
public class Person implements WritableComparable<Person> {

	private String firstName;
	private String lastName;

	public Person() {
	}

	public String getFirstName() {
		return firstName;
	}

	public void setFirstName(String firstName) {
		this.firstName = firstName;
	}

	public String getLastName() {
		return lastName;
	}

	public void setLastName(String lastName) {
		this.lastName = lastName;
	}

	@Override
	public void readFields(DataInput in) throws IOException {
		this.lastName = in.readUTF();
		this.firstName = in.readUTF();
	}

	@Override
	public void write(DataOutput out) throws IOException {
		out.writeUTF(lastName);
		out.writeUTF(firstName);
	}

	/*
	 * 先比较lastname，如果lastname相等，则比较firstname
	 */
	@Override
	public int compareTo(Person other) {
		int cmp = this.lastName.compareTo(other.lastName);
		if (cmp !=0)
			return cmp;
		return this.firstName.compareTo(other.firstName);
	}

	public void set(String lastName, String firstName) {
		this.lastName = lastName;
		this.firstName = firstName;
	}
}
```

**三个类的配置名与 API 对照表（必背）**：

| | **Partition** | **Sort** | **Group** |
|---|---|---|---|
| 基类 | `Partitioner` | `RawComparator` | `RawComparator` |
| 配置名 | `mapred.partitioner.class` | `mapred.output.key.comparator.class` | `mapred.output.value.groupfn.class` |
| API | `JobConf.setPartitionerClass` | `JobConf.setOutputKeyComparatorClass` | `JobConf.setOutputValueGroupingComparatorClass` |
| 使用复合键的哪部分 | **只用 natural key**（保证同 natural key 进同一 reduce） | **整个组合键**（natural + secondary） | **只用 natural key**，忽略 secondary key |

**分区器**（默认 HashPartitioner 用 entire key 会出错）

```java
public class PersonNamePartitioner extends Partitioner<Person, Text> {
	/*
	 * ①参数接收key、value和分区数量
	 * ②分区器将基于Person类中的姓计算hash值，并对分区数量(即reducer的数量)进行模运算
	 */
	@Override
	public int getPartition(Person key, Text value, int numPartitions) {
		return Math.abs(key.getLastName().hashCode()*127)%numPartitions;
	}
}
```

**排序比较器**（map 端与 reduce 端都用；按姓+名）

```java
public class PersonComparator extends WritableComparator {
	protected PersonComparator() {
		super(Person.class, true);
	}

	@Override
	public int compare(WritableComparable w1, WritableComparable w2) {

		Person p1 = (Person) w1;
		Person p2 = (Person) w2;

		int cmp = p1.getLastName().compareTo(p2.getLastName());
		if (cmp != 0) {
			return cmp;
		}

		return p1.getFirstName().compareTo(p2.getFirstName());
	}
}
```

**分组比较器**（只按姓）

```java
public class PersonNameComparator extends WritableComparator {

	protected PersonNameComparator() {
		super(Person.class, true);
	}

	@Override
	public int compare(WritableComparable o1, WritableComparable o2) {

		Person p1 = (Person) o1;
		Person p2 = (Person) o2;

		return p1.getLastName().compareTo(p2.getLastName());

	}
}
```

**作业装配**

```java
public final class SortMapReduce {
	public static void main(String... args) throws Exception {
		runSortJob(args[0], args[1]);
	}

	public static void runSortJob(String input, String output) throws Exception {
		Configuration conf = new Configuration();

		Job job = new Job(conf);
		job.setJarByClass(SortMapReduce.class);

		job.setMapperClass(Map.class);
		job.setReducerClass(Reduce.class);

		job.setInputFormatClass(KeyValueTextInputFormat.class);

		job.setMapOutputKeyClass(Person.class);
		job.setMapOutputValueClass(Text.class);

		job.setOutputKeyClass(Text.class);
		job.setOutputValueClass(Text.class);

		// 告诉MapReduce使用分区器、排序比较器和分组比较器
		job.setPartitionerClass(PersonNamePartitioner.class);
		job.setSortComparatorClass(PersonComparator.class);
		job.setGroupingComparatorClass(PersonNameComparator.class);

		Path outputPath = new Path(output);

		FileInputFormat.setInputPaths(job, input);
		FileOutputFormat.setOutputPath(job, outputPath);

		outputPath.getFileSystem(conf).delete(outputPath, true);

		job.waitForCompletion(true);
	}

	public static class Map extends Mapper<Text, Text, Person, Text> {

		private Person outputKey = new Person();

		@Override
		protected void map(Text lastName, Text firstName, Context context) throws IOException, InterruptedException {
			outputKey.set(lastName.toString(), firstName.toString());
			// map端创建复合key作为key，并将名字的值作为value
			context.write(outputKey, firstName);
		}
	}

	public static class Reduce extends Reducer<Person, Text, Text, Text> {

		Text lastName = new Text();

		@Override
		public void reduce(Person key, Iterable<Text> values, Context context) throws IOException, InterruptedException {
			lastName.set(key.getLastName());
			for (Text firstName : values) {
				context.write(lastName, firstName);
			}
		}
	}
}
```

> [!warning] 易错点：默认分区器为什么不能处理复合 key
> 默认 **HashPartitioner** 调用输出 key 的 `hashCode` 并对 reduce 个数取模——它使用 **entire key**。
> 用于复合 key 时，**拥有相同 natural key 但 secondary key 不同的记录可能被送到不同 reduce 对象**，分组就散了。**必须自己按 natural key 分区。**

> [!note] 另一个易错点：`reduce` 方法的 `key` 是**该组第一个 key**
> 因为分组比较器只按姓分组，传入 `reduce` 的 `Person key` 是**该组排序后的第一个 key**（即名字最小的那个）。所以上面 `Reduce` 只用 `key.getLastName()` 是对的——**不要试图从这个 key 里读 firstName**。

#### 4.2.2 整体并行排序

**场景**：希望作业的输出结果以**整体并行排序（total order）**的顺序输出。例如：
- 从 Web 图片提取最流行的 URL——在此之前已按某种标准（如页面排名）排序；
- 在网站上显示最活跃的用户——需要按某种标准（如用户编写的文章数）排序。

##### 技术点 22 通过多个 reducer 对 key 进行排序

**问题**：默认的 **HashPartitioner** 使用 map 输出 key 的 hash 进行分区，**确保所有具有相同 map 输出 key 的记录都进入同一 reduce 对象**，但 HashPartitioner **不对所有 reduce 对象做 map 输出 key 的总排序**。

**基本思路**：
1. 从 map 到 reduce 阶段，map 输出会按 key 的 hash 分配到各个 reduce，**在 reduce 中所有 key 都是有序的**。
2. **如果只用 1 个 reduce**，直接 output 就是全序——但**不能体现分布式的好处**，所以还是要用多个 reduce。
3. 举例：1000 个 1-10000 的数据，跑 10 个 reduce。**如果 partition 时能把 1-1000 分到第一个 reduce、1001-2000 分到第二个……即第 n 个 reduce 的数据全部大于第 n-1 个**——那么**每个 reduce 出来都是有序的，只要 `cat` 所有输出文件，拼起来的大文件就是全序的**。
4. **难点**：**数据的区间如何划分？** 在数据量大且不清楚数据分布时，**比较简单的方法是采样**——例如一亿条数据取 10000 条采样，然后对采样数据分区间。

> [!info] 建议复习原书图表：TotalOrderPartitioner 两部分流程图（第 4 章 4.2.2）
> 第 1 部分：`Names --> Sample(解析输入文件和提取有意义的数据子集)` → 对 sampler 的输出排序并提取 `num-reducers-1` 个键 → 创建分区文件（SequenceFile）→ 分布式缓存。
> 第 2 部分：`Names --> Map --> 加载 SequenceFile 分区文件，并基于分区级别将 map 输出键分到 reduce 中 --> Reduce`。
> 核心结论：**"采样 → 排序 → 取 N-1 个分割点 → 写进 SequenceFile → 放分布式缓存"这五步，就是全排序的全部秘密。**

**`TotalOrderPartitioner` 机制**：
- 它**根据分区文件将 key 分布到指定的 reducer**。
- **分区文件是一个预计算的 SequenceFile**，包含 **N-1 个 key**（**N 是 reducer 的个数**）。
- 分区文件中的 key **通过 map 输出 key 比较器进行排序**，其中**每个 key 代表 key 的一个逻辑范围**。
- 要确定哪个 reducer 接收输出记录：`TotalOrderPartitioner` 检查输出 key，确定它落入哪个区域，然后把该区域 map 到一个指定的 reduce 对象。

**采样器**：`RandomSampler`（从输入中随机采集记录）、`IntervalSampler`（每 R 个记录取一个实例）。一般样例被提取后就被排序，然后 **N-1 个 key 被写入分区文件**。
**`InputSampler` 不是 MapReduce 作业**——它从 `InputFormat` 读取数据，并在调用代码的过程中生成分区。

```java
public final class TotalSortMapReduce {
	public static void main(String... args) throws Exception {
		runSortJob(args);
	}

	public static void runSortJob(String... args) throws Exception {
		int numReducers = 2;
		Path input =new Path(args[0]);
	    Path partitionFile = new Path(args[1]);
	    Path output = new Path(args[2]);

	    /* 0.1：从输入中提取键的概率
	     * 10000：从输入中提取样本的数量
	     * 10：被用于采样的input split的最大数量
	     */
	    InputSampler.Sampler<Text, Text> sampler = new InputSampler.RandomSampler<Text, Text>(0.1, 10000, 10);

	    JobConf job = new JobConf();
	    // 设置reduce任务数量，这个数在创建分区时会被InputSampler用到
	    job.setNumReduceTasks(numReducers);
	    // 为作业设置InputFormat，InputSampler使用它来检索输入中的记录
	    job.setInputFormat(KeyValueTextInputFormat.class);
	    job.setOutputFormat(TextOutputFormat.class);
	    // 设置作为的分区器为TotalOrderPartitioner
	    job.setPartitionerClass(TotalOrderPartitioner.class);

	    job.setMapOutputKeyClass(Text.class);
	    job.setMapOutputValueClass(Text.class);

	    // 指定分区文件的位置
	    TotalOrderPartitioner.setPartitionFile(job, partitionFile);
	    FileInputFormat.setInputPaths(job, input);
	    FileOutputFormat.setOutputPath(job, output);

	    // 运行InputSampler去采样并在分布式缓存中创建分区文件
	    InputSampler.writePartitionFile(job, sampler);
	    job.setJarByClass(TotalSortMapReduce.class);

	    output.getFileSystem(job).delete(output, true);

	    /*
	     * 如果不想在MapReduce作业中执行任何进程，那么就不需要指定map或reduce类，
	     * 即不用调用job.setMapperClass(Map.class)和job.setReducerClass(Reduce.class)，
	     * 这意味着identity MapReduce类会被使用
	     */
	    JobClient.runJob(job);
	}
}
```

> [!note] 核心考点：`RandomSampler(0.1, 10000, 10)` 三个参数
> | 参数 | 值 | 含义 |
> |---|---|---|
> | `freq` | **0.1** | 从输入中**提取键的概率** |
> | `numSamples` | **10000** | **提取样本的最大数量** |
> | `maxSplitsSampled` | **10** | **被用于采样的 input split 的最大数量** |

> [!warning] 两个易错点
> 1. **`InputSampler.writePartitionFile(job, sampler)` 必须在 `JobClient.runJob` 之前调用**，且 `job.setNumReduceTasks()` 要先设好——因为**分区文件里的 key 数 = N-1**，N 就是 reducer 数。
> 2. 这个例子**没有设置 mapper 和 reducer**，用的是 **identity MapReduce**——排序完全由框架（分区 + 排序）完成。

### 4.3 抽样

**定义与价值**：通过对大数据集**提取数据子集的统计方法**即为抽样；它**不需要读取和处理整个数据集**，这样**极大提高了开发和调试代码的迭代速度**。

##### 技术点 23 蓄水池抽样（reservoir 抽样）

**问题**：在 MapReduce 作业中对一个大数据集进行迭代，处理整个数据集要花很长时间，因此需要抽样。
**解决方案**：编写一个**可以配置多个从封装的输入数据中提取的样本的输入格式**。

**算法**：蓄水池抽样**通过一个流随机产生一个样本**——从包含 **n 个对象**的列表 S 中随机选取 **k 个对象**，**n 是一个非常大或者未知的值**（大到无法一次性把所有对象放进内存）。

**算法步骤（必背）**：

1. 先选取 n 个元素中的**前 k 个元素**，保存在集合 A 中；
2. 从第 **j（k+1 <= j <= n）** 个元素开始，每次先以**概率 `p = k/j`** 选择是否让第 j 个元素留下。若第 j 个元素存活，则**从 A 中随机选择一个元素并用 j 替换它**；否则直接淘汰该元素；
3. 重复 1 和 2，直到结束。最后**集合 A 中剩下的就是保证随机抽取的 k 个元素**。

> [!note] 为什么适合 MapReduce
> 因为**输入记录从输入源流入**——蓄水池抽样是**单遍流式算法**，天然匹配 `RecordReader` 的 `nextKeyValue()` 模型。

**实现：封装式 `ReservoirSamplerInputFormat`**

```java
public class ReservoirSamplerInputFormat<K extends Writable, V extends Writable> extends InputFormat {

	public static final String INPUT_FORMAT_CLASS = "reservoir.inputformat.class";
	public static final String SAMPLES_NUMBER = "reservoir.samples.number";
	public static final String USE_SAMPLES_NUMBER_PER_INPUT_SPLIT = "reservoir.samples.useperinputsplit";
	public static final String MAXRECORDS_READ = "reservoir.samples.maxrecordsread";

	public static final int DEFAULT_NUM_SAMPLES = 1000;
	public static final boolean DEFAULT_USE_SAMPLES_PER_INPUT_SPLIT = false;
	public static final int DEFAULT_MAX_RECORDS_READ = 100000;

	private InputFormat<K, V> inputFormat;

	public static void setInputFormat(Job job, Class<? extends InputFormat> inputFormat) {
		job.getConfiguration().setClass(INPUT_FORMAT_CLASS, inputFormat, InputFormat.class);
		job.setInputFormatClass(ReservoirSamplerInputFormat.class);
	}

	public static void setNumSamples(Job job, int numSamples) {
		job.getConfiguration().setInt(SAMPLES_NUMBER, numSamples);
	}

	public static void setMaxRecordsToRead(Job job, int maxRecords) {
		job.getConfiguration().setInt(MAXRECORDS_READ, maxRecords);
	}

	public static void setUseSamplesNumberPerInputSplit(Job job, boolean usePerInputSplit) {
		job.getConfiguration().setBoolean(USE_SAMPLES_NUMBER_PER_INPUT_SPLIT, usePerInputSplit);
	}

	public static int getNumSamples(Configuration conf) {
		int numSamples = conf.getInt(SAMPLES_NUMBER, DEFAULT_NUM_SAMPLES);
		boolean usePerSample = conf.getBoolean(USE_SAMPLES_NUMBER_PER_INPUT_SPLIT, DEFAULT_USE_SAMPLES_PER_INPUT_SPLIT);
		if (usePerSample) {
			return numSamples;
		}
		int numMapTasks = conf.getInt("mapred.map.tasks", 1);

		return (int) Math.ceil(numSamples / numMapTasks);
	}

	public static int getMaxRecordsToRead(Configuration conf) {
		return conf.getInt(MAXRECORDS_READ, DEFAULT_MAX_RECORDS_READ);
	}

	@SuppressWarnings("unchecked")
	public InputFormat<K, V> getInputFormat(Configuration conf) throws IOException {
		if (inputFormat == null) {
			Class ifClass = conf.getClass(INPUT_FORMAT_CLASS, null);

			if (ifClass == null) {
				throw new IOException("Job must be configured with " + INPUT_FORMAT_CLASS);
			}
			inputFormat = (InputFormat<K, V>) ReflectionUtils.newInstance(ifClass, conf);
		}
		return inputFormat;
	}

	@Override
	public List<InputSplit> getSplits(JobContext context) throws IOException, InterruptedException {
		return getInputFormat(HadoopCompat.getConfiguration(context)).getSplits(context);
	}

	@Override
	@SuppressWarnings("unchecked")
	public RecordReader createRecordReader(InputSplit split, TaskAttemptContext context) throws IOException, InterruptedException {

		Configuration conf = HadoopCompat.getConfiguration(context);

		return new ReservoirSamplerRecordReader(context, getInputFormat(conf).createRecordReader(split, context), getNumSamples(conf),
				getMaxRecordsToRead(conf));
	}

	public static class ReservoirSamplerRecordReader<K extends Writable, V extends Writable> extends RecordReader {

		private final Configuration conf;
		// 使用封装的RecordReader从数据源读取记录
		private final RecordReader<K, V> rr;
		// 从数据源中提取的样本数量
		private final int numSamples;
		// 从数据源读取记录的上限数，避免读取整个数据源
		private final int maxRecords;

		private final ArrayList<K> keys;
		private final ArrayList<V> values;

		private int idx = 0;

		public ReservoirSamplerRecordReader(TaskAttemptContext context, RecordReader<K, V> rr, int numSamples, int maxRecords) {
			this.conf = HadoopCompat.getConfiguration(context);
			this.rr = rr;
			this.numSamples = numSamples;
			this.maxRecords = maxRecords;
			keys = new ArrayList<K>(numSamples);
			values = new ArrayList<V>(numSamples);
		}

		// 初始化创建样本
		@Override
		public void initialize(InputSplit split, TaskAttemptContext context) throws IOException, InterruptedException {
			rr.initialize(split, context);

			Random rand = new Random();
			for (int i = 0; i < maxRecords; i++) {
				if (!rr.nextKeyValue()) {
					break;
				}
				K key = rr.getCurrentKey();
				V val = rr.getCurrentValue();

				// 没有收集够样本的目标数量，那么就将当前记录添加到样本中
				if (keys.size() < numSamples) {
					keys.add(WritableUtils.clone(key, conf));
					values.add(WritableUtils.clone(val, conf));
				} else { // 当收集了样本的最小量，使用蓄水池算法确定是否需要用当前的记录更新现存的样本
					int r = rand.nextInt(i);
					if (r < numSamples) {
						keys.set(r, WritableUtils.clone(key, conf));
						values.set(r, WritableUtils.clone(val, conf));
					}
				}
			}
		}

		@Override
		public boolean nextKeyValue() throws IOException, InterruptedException {
			return idx++ < keys.size();
		}

		@Override
		public K getCurrentKey() throws IOException, InterruptedException {
			return keys.get(idx - 1);
		}

		@Override
		public Object getCurrentValue() throws IOException, InterruptedException {
			return values.get(idx - 1);
		}

		@Override
		public float getProgress() throws IOException, InterruptedException {
			return Math.min(idx, keys.size()) / keys.size();
		}

		@Override
		public void close() throws IOException {
			rr.close();
		}
	}
}
```

**使用（identity MapReduce）**

```java
public final class SamplerJob {
	public static void main(String... args) throws Exception {
		runSortJob(args[0], args[1]);
	}

	public static void runSortJob(String input, String output) throws Exception {
		Configuration conf = new Configuration();

		Job job = new Job(conf);
		job.setJarByClass(SamplerJob.class);

		// 唯一需要调用的方法，通过它设置InputFormat从数据源中读取记录
		ReservoirSamplerInputFormat.setInputFormat(job, TextInputFormat.class);
		/* 设置提取的样本数量N。N可以是所有input split的样本总数，也可以是
		 * 每个input split都取N个样本,通过该方法setUseSamplesNumberPerInputSplit(Job job, boolean usePerInputSplit)
		 * 区分上述行为
		 */
		ReservoirSamplerInputFormat.setNumSamples(job, 10);
		// 需要在每个input split中读取的用于创建样本的记录的最大量
		ReservoirSamplerInputFormat.setMaxRecordsToRead(job, 10000);
		// true表示从每个input split都取N个样本
		ReservoirSamplerInputFormat.setUseSamplesNumberPerInputSplit(job, true);

		Path outputPath = new Path(output);

		FileInputFormat.setInputPaths(job, input);
		FileOutputFormat.setOutputPath(job, outputPath);

		outputPath.getFileSystem(conf).delete(outputPath, true);

		job.waitForCompletion(true);
	}
}
```

**配置参数速查**：

| 配置项 | 默认值 | 含义 |
|---|---|---|
| `reservoir.inputformat.class` | 无（**必填**） | 被封装的真实 InputFormat 类名 |
| `reservoir.samples.number` | **1000** | 样本数量 N |
| `reservoir.samples.useperinputsplit` | **false** | `true` = 每个 split 各取 N 个；`false` = 全局共取 N 个（会按 `mapred.map.tasks` 平摊成 `ceil(N/mapTasks)`） |
| `reservoir.samples.maxrecordsread` | **100000** | 每个 split 最多读多少条记录来创建样本（**避免读整个数据源**） |

> [!warning] 易错点：`int r = rand.nextInt(i)` 的边界
> 标准蓄水池算法应是 **`rand.nextInt(j)`（j 从 1 开始计数）**。这里 `i` 是**从 0 开始的循环变量**，所以第 1 条记录（i=0）时若已进入 else 分支会触发 `nextInt(0)`（实际上 `keys.size() < numSamples` 一定成立，不会进 else）。**整体逻辑成立但索引语义与教科书描述有偏移**——照抄时注意 `numSamples >= 1`。此处如实标注该实现细节。

> [!warning] 语料范围说明
> 本章语料到 **4.3 抽样（技术点 23）** 结束，**未包含原书可能存在的 4.4 及后续小节**，此处不补写。

> [!question] 第 4 章自测
> 1. 三种 join 策略分别叫什么、各自适用什么数据规模？决策树怎么走？
> 2. reduce-side join 为什么必须在 map 端做过滤 + 投影？
> 3. 优化版 repartition join 是怎么把内存占用从"全部"降到"较小的一个"的？靠什么保证到达顺序？
> 4. `CompositeKey` 里小数据集 order=0 / 大数据集 order=1，意义是什么？分区、排序、分组三个比较器各看哪一部分？
> 5. 为什么 reduce 里必须 `OutputValue.clone(job)`？`maxNumOfValuesPerGroup` 默认值与配置名？
> 6. replicated join 为什么没有 reduce？`cleanup` 分支在什么条件下触发？
> 7. semi-join 的三个作业分别做什么？为什么作业 2 的 `join` 只返回 `inputSplitPair`？
> 8. 二次排序三件套的配置名与 API？为什么默认 HashPartitioner 不能用于复合 key？
> 9. 全排序为什么要采样？`RandomSampler(0.1, 10000, 10)` 三个参数含义？分区文件里有几个 key？
> 10. 蓄水池抽样的概率公式是什么？`setUseSamplesNumberPerInputSplit(true/false)` 的区别？

---

## 第 5 章 优化 HDFS 处理大数据的技术

> [!abstract] 本章主线
> 本章回答问题：**HDFS 侧怎么存得高效**。两条主线：**① 小文件（5.1）——打包成 Avro；② 压缩（5.2）——选编码器、在 MR 里启用、处理可分割 LZOP。**
> 章首定调：需要**通过压缩增强系统的存储能力，简化本地磁盘的读写操作，加强 map 和 reduce 任务之间的网络传输能力**；**对 HDFS 而言，压缩最好是透明的**。

### 5.1 处理小文件

**现实**：大数据通常也是**大量小文件的集合**。

##### 技术点 24 使用 Avro 存储大量小文件

**问题（**小文件问题** 的三宗罪，必背）**：

| # | 问题 |
|---|---|
| 1 | 存储大量小文件导致 **NameNode 内存耗尽** |
| 2 | **map 任务的数量与这些文件占据的块的数量相同**——如果作业被传入**成千上万**个文件，就要花更多时间创建和销毁需要运行的 map 任务 |
| 3 | 文件数量多导致 map 任务数量过多，而**调度机制对任务数量有限制**，因此**作业会被调度器拒绝** |

**解决方案**：**把小文件打包为一个大文件，将它们存储在单个 Avro 文件中**。

> [!info] 建议复习原书图表：小文件打包为 Avro 的流程图（第 5 章 5.1）
> `Local fileSystem 的 a/b/c(单个文件) --读小文件--> Multiplexer --写入单个Avro文件--> HDFS Avro file 中的 a/b/c(Avro 记录)`。
> 核心结论：**一条 Avro 记录 = 一个原始文件**，记录格式固定为两字段 **`filename: String` + `contents: byte[]`**；Multiplexer 也可以读 HDFS 或其他文件系统中的文件。

**写（打包）**

```java
/*
 * 读取包含小文件的目录，然后在HDFS中创建单个Avro文件
 */
public class SmallFilesWrite {

	public static final String FIELD_FILENAME = "filename";
	public static final String FIELD_CONTENTS = "contents";
	/*
	 * Avro使用JSON定义数据结构。在一条记录里定义两个字段，存储的文件名(name)和
	 * 文件的原始内容(fields)
	 */
	private static final String SCHEMA_JSON = "{\"type\": \"record\", \"name\": \"SmallFilesTest\", " + "\"fields\": [" + "{\"name\":\""
			+ FIELD_FILENAME + "\", \"type\":\"string\"}," + "{\"name\":\"" + FIELD_CONTENTS + "\", \"type\":\"bytes\"}]}";
	public static final Schema SCHEMA = Schema.parse(SCHEMA_JSON);

	public static void writeToAvro(File srcPath, OutputStream outputStream) throws IOException {
		// 创建一个Avro Writer，将默认的16KB块大小修改为1MB
		DataFileWriter<Object> writer = new DataFileWriter<Object>(new GenericDatumWriter<Object>()).setSyncInterval(100);
		// 使用Snappy编码器压缩Avro内容
		writer.setCodec(CodecFactory.snappyCodec());
		// 在writer中关联schema和输出流
		writer.create(SCHEMA, outputStream);

		/*
		 * ①对于每个文件输入目录，创建一条新的Avro记录，并指定
		 * schema。然后使用在schema中定义的名字将文件名和
		 * 内容写入记录
		 * ②FileUtils是hadoop中的类
		 */
		for (Object obj : FileUtils.listFiles(srcPath, null, false)) {
			File file = (File)obj;
			String filename = file.getAbsolutePath();
			byte[] content = FileUtils.readFileToByteArray(file);
			// GenericRecord是Avro通用包装类，使用Schema作为定义包装单条记录
			GenericRecord record = new GenericData.Record(SCHEMA);
			// 为记录设置文件名字段
			record.put(FIELD_FILENAME, filename);
			// 为记录设置原始文件字节
			record.put(FIELD_CONTENTS, ByteBuffer.wrap(content));
			// 记录写到writer中，将writer关联一个HDFS的输入流这样可以被写入HDFS
			writer.append(record);
			// 写文件的时候同时生成MD5 Hash码，以便后面可以计算读写是否正确
			System.out.println(file.getAbsolutePath()+": "+DigestUtils.md5Hex(content));
		}

		// IOUtils是hadoop中的类
	    IOUtils.cleanup(null, writer);
	    IOUtils.cleanup(null, outputStream);

	}

	public static void main(String... args) throws Exception {
		Configuration config = new Configuration();
		FileSystem hdfs = FileSystem.get(config);
		File sourceDir = new File(args[0]);
		Path destFile =new Path(args[1]);

		OutputStream os = hdfs.create(destFile);
		writeToAvro(sourceDir, os);
	}
}
```

**读（解包）**

```java
public class SmallFilesRead {

	private static final String FIELD_FILENAME = "filename";
	private static final String FIELD_CONTENTS = "contents";

	public static void readFromAvro(InputStream is) throws IOException {
		// 通过HDFS中的一个文件的输入流创建一个Avro Reader对象，不需要提供schema信息，因为该信息就在Avro文件中
		DataFileStream<Object> reader = new DataFileStream<Object>(is, new GenericDatumReader<Object>());

		// 遍历Avro文件中每条记录
		for (Object o : reader) {
			// 将每条记录转为GenericRecord
			GenericRecord r = (GenericRecord) o;
			// 从记录中读取文件名
			System.out.println(r.get(FIELD_FILENAME) + ": " + DigestUtils.md5Hex(((ByteBuffer) r.get(FIELD_CONTENTS)).array()));

		    IOUtils.cleanup(null, is);
		    IOUtils.cleanup(null, reader);
		}
	}

	public static void main(String... args) throws Exception {
		Configuration config = new Configuration();
		FileSystem hdfs = FileSystem.get(config);

		Path destFile = new Path(args[0]);

		InputStream is = hdfs.open(destFile);
		readFromAvro(is);
	}
}
```

**MapReduce 处理（只有 map）：读 Avro 记录，输出文件名 + 内容 MD5**

```
HDFS Avro file              MapReduce                              HDFS Text file
 a,b,c ---- input split 1 <--读取input split-- mapper 1 --> a  8e9591a43c... / b c000f7cd853... / c 84875f1eb3...
 d,e,f ---- input split 2 <--读取input split-- mapper 1 --> ...
```

```java
public class SmallFilesMapReduce {

	public static void main(String... args) throws Exception {
	  JobConf job = new JobConf();
	  job.setJarByClass(SmallFilesMapReduce.class);
	    Path input = new Path(args[0]);
	    Path output = new Path(args[1]);

	    output.getFileSystem(job).delete(output, true);
	    // Avro有一个方便的方法为Avro输入文件设置适当的配置信息
	    AvroJob.setInputSchema(job, SmallFilesWrite.SCHEMA);
	    // 为作业设置Avro专用的InputFormat
	    job.setInputFormat(AvroInputFormat.class);
	    job.setOutputFormat(TextOutputFormat.class);
	    job.setMapperClass(Map.class);

	    FileInputFormat.setInputPaths(job, input);
	    FileOutputFormat.setOutputPath(job, output);

	    job.setNumReduceTasks(0);
	    JobClient.runJob(job);
	}

	/*
	 * Avro文件使用GenericRecord构造对象，因此定义这种类型作为mapper的输入
	 */
	public static class Map implements Mapper<AvroWrapper<GenericRecord>, NullWritable, Text, Text> {
		private Text outKey = new Text();
		private Text outValue = new Text();

		public void map(AvroWrapper<GenericRecord> key, NullWritable value, OutputCollector<Text, Text> output, Reporter reporter) throws IOException {
			// GenericRecord通过get()方法获取数据
			outKey.set(key.datum().get(SmallFilesWrite.FIELD_FILENAME).toString());
		    outValue.set(DigestUtils.md5Hex(((ByteBuffer) key.datum().get(SmallFilesWrite.FIELD_CONTENTS)).array()));
		    output.collect(outValue, outValue);
		}
	    public void close() throws IOException {
	    }

	    public void configure(JobConf job) {
	    }
	}
}
```

> [!warning] 原文代码错误（显式标注）
> 1. `output.collect(outValue, outValue);` —— **应为 `output.collect(outKey, outValue)`**。照原样跑，输出的 key 会变成 MD5 而不是文件名。
> 2. `SmallFilesRead.readFromAvro` 中 `IOUtils.cleanup(null, is)` 与 `IOUtils.cleanup(null, reader)` **写在 for 循环内部**——第一轮迭代就把流关了。应移到循环外。
> 3. 注释"将默认的 16KB 块大小修改为 1MB"与代码 `setSyncInterval(100)` 不一致（与第 3 章 Avro 一节相同的问题）。

**三种替代方案对比（小结，必背）**：

| 方案 | 评价 |
|---|---|
| **Avro**（本技术点） | 首选；**丰富的互操作和版本语义** |
| **SequenceFile** | 也可以用，基于 Java 标准，但**没有 Avro 丰富的互操作和版本语义** |
| **zip** | 需要编写处理 zip 的**自定义 InputFormat**；且 **zip 文件不可被分割**（与 Avro / SequenceFile 不同）→ 需要创建大量 zip 文件，**每个大小和 HDFS 块大小相近** |
| **JVM 复用（辅助手段）** | 通过配置 **减少 JVM 的回收代价**：默认 **`mapred.job.reuse.jvm.num.tasks` = 1**（一个 JVM 执行一个任务）；可**设更大，或 `-1` 表示不限制**同一作业中运行的任务数量 |

**配置 LZOP 环境**

```bash
# ① 安装LZOP本地库
$ yum install lib lzo-devel
# ② 建立、安装和配置LZOP库
# a. 通过github获取lzo库的源码
wget https://github.com/kevinweil/hadoop-lzo
# b. 编译LZOP（进入解压后源码的主目录）
$ ant package
# c. 复制build好后的jar包到Hadoop目录相应的位置
$ cp hadoop-lzo-0.4.15.jar $HADOOP_HOME/lib/
$ cp -R hadoop-lzo-0.4.15/lib/native/* $HADOOP_HOME/lib/native
```

**配置 Snappy 环境**

```bash
# ① 安装Snappy本地库
$ yum install snappy snappy-devel
# ② 使得Snappy类库对Hadoop可用
$ ln -sf /usr/lib64/libsnappy.so /usr/lib/hadoop/lib/native/.
```

**在 `core-site.xml` 中同时配置 Snappy 和 LZOP**

```xml
   <property>
      <name>mapred.compress.map.output</name>
	  <value>true</value>
   </property>

   <property>
      <name>mapred.map.output.compression.codec</name>
	  <value>org.apache.hadoop.io.compress.SnappyCodec</value>
   </property>

   <property>
      <name>io.compression.codecs</name>
	  <value>org.apache.hadoop.io.compress.GzipCodec,
	  org.apache.hadoop.io.compress.DefaultCodec,
	  org.apache.hadoop.io.compress.BZipCodec,
	  com.hadoop.compression.lzo.LzoCodec,
	  com.hadoop.compression.lzo.LzopCodec,
	  org.apache.hadoop.io.compress.SnappyCodec
	  </value>
   </property>
   <property>
     <name>io.compression.codec.lzo.class</name>
	 <value>com.hadoop.compression.lzo.LzoCodec</value>
   </property>
```

> [!warning] 运行时的 `java.library.path`
> 用 `$HADOOP_HOME/bin/hadoop` 运行时，脚本会**自动把本地目录加进 JVM 的 `java.library.path`**。
> 如果**不通过这个脚本**调用客户端 Hadoop 代码，需要手动加：
> ```
> -Djava.library.path=/opt/modules/hadoop/lib/native/Linux-amd64-64:/user/lib64
> ```

```bash
# 运行：把 /opt/modules/hadoop-1.2.1/conf 中的文件作为记录写入 test.avro
$ bin/run.sh com.manning.hip.ch5.SmallFilesWrite /opt/modules/hadoop-1.2.1/conf test.avro
# 运行此代码时可以不启动Hadoop，此时 test.avro 在当前目录生成
```

### 5.2 通过压缩提高数据存储效率

**动机**：需要处理很大的文件、想快速存储这些数据 → 可以使用压缩。

##### 技术点 25 选择合适的压缩解码器

**背景**：在 **HDFS** 中处理压缩比普通文件系统更复杂，尤其当处理**可以被分割的压缩文件**时。像 **Avro 和 SequenceFile** 这样的文件格式有一个优势：**它们有内置压缩解码器，且压缩过程是透明的**。

**问题**：需要评估和选择合适且优化的压缩解码器。
**解决方案**：**Snappy 和 LZOP**。

**Hadoop 可用的压缩器**：

| 压缩器 | 说明 |
|---|---|
| **Deflate** | 与 zlib 相似，与 gzip 使用的压缩算法类似，**去掉了 gzip 头标签** |
| **gzip** / **bzip2** | 常规 |
| **LZO** | **基于块的压缩算法**，它允许**压缩数据被分割** |
| **LZOP** | **在 LZO 的基础上添加了一个头信息** |
| **Snappy** | **最主要的缺陷是不可被分割**；如果处理的文件比 HDFS 块小就不必担心，但**如果文件比块大，运行效率降低** |

**选择压缩器的三条标准**：

| 标准 | 含义 |
|---|---|
| **① 空间/时间权衡** | 通常情况下，**越密集（压缩时间越长），压缩比越优** |
| **② 可分割性** | 压缩文件能否被大量 mapper 分割？**不能分割 → 只有一个 mapper 能处理它**；能分割 → 文件跨多个块，**将无法本地处理数据**，因为 map 可能需要从远程 DataNode 读块，**出现网络传输过载** |
| **③ 支持本地压缩** | 是否存在**本地库**（本地库更高效） |

**性能比较（单个 1GB 文件的实验结论）**：

| 维度 | 结论 |
|---|---|
| **压缩率** | **Deflate 和 gzip 有较好表现；bzip2 压缩率最高；Snappy 压缩后的大小只比 LZOP 大一点** |
| **压缩/解压时间** | **解压时间差不多**；**压缩时间上 LZOP 和 Snappy 比其他更好** |

> [!note] 最终建议（一句话）
> **Snappy 是最佳选择，它能够有效减少 CPU 使用率**；**如果需要考虑可分割性，使用 LZOP**。
> 但书里也强调：**最好在自己的生产环境对数据实际测试。**

##### 技术点 26 在 HDFS、MapReduce 中使用数据压缩

**关键事实**：**HDFS 并不提供对压缩的内置支持**，需要**手动实现数据压缩**。
**解决方案**：在 MapReduce 中处理压缩文件需要**配置 `mapred-site.xml`，注册压缩解码器**，然后就可以把压缩文件直接作为输入文件。若需要输出压缩文件，需要配置 **`mapred.output.compression.codec`** 和 **`mapred.map.output.compression.codec`**。

- 除了 Snappy 和 LZOP，**其他编码器都由 Hadoop 提供**；需要用 Hadoop 未内置的编码器则必须手动下载并编译。

**压缩一个已在 HDFS 中的文件**

```java
public class CompressedFileWrite {
  public static void main(String... args) throws Exception {
	  Configuration config = new Configuration();
	  FileSystem hdfs = FileSystem.get(config);
	  // 从输入参数中读取压缩编码
	  Class<?> codecClass = Class.forName(args[2]);
	  // 通过Hadoop的ReflectionUtils构造编码器实例
	  CompressionCodec codec = (CompressionCodec)ReflectionUtils.newInstance(codecClass, config);
	  InputStream is = hdfs.open(new Path(args[0]));
	  // 每个编码器都有一个默认的扩展名，写入压缩文件时使用扩展名，这是一个最佳实践
	  OutputStream out = hdfs.create(new Path(args[0]+codec.getDefaultExtension()));
	  // 使用编码器创建一个输出流
	  OutputStream cos = codec.createOutputStream(out);
	  /*
	   * 可以使用任何标准的java输出流写入机制来写压缩流，
	   */
	    IOUtils.copyBytes(is, System.out, config, true);

	    IOUtils.closeStream(out);
	    IOUtils.closeStream(is);
  }
}
```

> [!warning] 易错点（两条）
> 1. **压缩编码器的创建成本很高**：用 `ReflectionUtils` 可缓存实例；**更好的选择是 `CompressionCodecFactory`，它提供了编码器的缓存功能**。
> 2. 上面这段代码里 `IOUtils.copyBytes(is, System.out, ...)` **把源文件内容打印到 stdout，并没有写进 `cos`**——`out`/`cos` 被创建了却没被写入。**这是示例代码的不一致之处，如实标注（正确做法应为 `copyBytes(is, cos, config)`）**。

**读取 HDFS 中的压缩文件**

```java
public class CompressedFileRead {
  public static void main(String... args) throws Exception {
    Configuration config = new Configuration();
    FileSystem hdfs = FileSystem.get(config);

    InputStream is = hdfs.open(new Path(args[0]));

    Class<?> codecClass = Class.forName(args[1]);
    CompressionCodec codec = (CompressionCodec)
        ReflectionUtils.newInstance(codecClass, config);

    InputStream cis = codec.createInputStream(is);

    IOUtils.copyBytes(cis, System.out, config, true);

    IOUtils.closeStream(is);
  }
}
```

**MapReduce 中使用压缩（关键配置）**

```java
public class CompressedMapReduce {

	public static void main(String[] args) throws Exception {
		Configuration conf = new Configuration();
		Path inputFile = new Path(args[0]);
		Path outputFile = new Path(args[1]);
		FileSystem hdfs = outputFile.getFileSystem(conf);
		hdfs.delete(outputFile, true);
		Class<?> codecClass = Class.forName(args[2]);
		// 压缩reducer输出
		conf.setBoolean("mapred.output.compress", true);
		// 压缩mapper输出
		conf.setBoolean("mapred.compress.map.output", true);
		// 使用压缩编码器压缩mapper输出
		conf.setClass("mapred.output.compression.codec", codecClass, CompressionCodec.class);
		conf.setClass("mapred.map.output.compression.codec", codecClass, CompressionCodec.class);

		Job job = new Job(conf);
	    job.setJarByClass(CompressedMapReduce.class);

	    job.setMapperClass(Mapper.class);
	    job.setReducerClass(Reducer.class);

	    job.setInputFormatClass(TextInputFormat.class);
	    job.setOutputFormatClass(TextOutputFormat.class);

	    FileInputFormat.addInputPath(job, inputFile);
	    FileOutputFormat.setOutputPath(job, outputFile);

	    job.waitForCompletion(true);
	}
}
```

> [!note] 核心考点：为什么**不为输入文件**指定压缩解码器？
> 因为**默认的 `FileInputFormat` 使用 `CompressionCodecFactory` 来确定输入文件的扩展名是否与注册的编码器匹配**——**如果找到与扩展名匹配的编码器，它会自动用该编码器解压输入**。
> 所以：**必须在 `mapred-site.xml` 里注册编码器**（否则不认识），而代码里只需管输出侧。
> **在注册编码器之前，除了 gzip、Deflate 和 bzip2，其他所有压缩编码器都需要构建并且在集群上可用。**

```xml
<!-- mapred-site.xml -->
<property>
<name>io.compression.codecs</name>
<value>
org.apache.hadoop.io.compress.GzipCodec,
org.apache.hadoop.io.compress.DefaultCodec,
org.apache.hadoop.io.compress.BZip2Codec,
com.hadoop.compression.lzo.LzoCodec,
com.hadoop.compression.lzo.LzopCodec,
org.apache.hadoop.io.compress.SnappyCodec
</value>
</property>
<property>
<name>
io.compression.codec.lzo.class
</name>
<value>
com.hadoop.compression.lzo.LzoCodec
</value>
</property>
```

> [!warning] 注意两处配置清单的不一致
> 5.1 的 `core-site.xml` 里写的是 **`org.apache.hadoop.io.compress.BZipCodec`**，而 5.2 的 `mapred-site.xml` 里写的是 **`BZip2Codec`**。Hadoop 实际类名是 **`BZip2Codec`**——**5.1 那处应为笔误**，此处如实标注。

##### 技术点 27 在 MapReduce 中处理可分割 LZOP

**场景**：假如处理的大文件**压缩后还是比 HDFS 的块大小大**，为了**避免用一个 map 任务执行整个压缩文件**，需要选择一个**可支持分割**的压缩编码器。
**问题**：选择的压缩编码器要允许 MapReduce **并行处理**一个压缩文件。
**解决方案**：需要使用 **`LzoInputFormat`**。

**后缀约定（必背）**：
- **`.LZO` 后缀**的文件 → Hadoop 编码器当作 **LZOP** 文件处理；
- **`.lzo_deflate` 后缀**的文件 → 当作 **LZO** 文件处理。

**在 HDFS 中读写 LZOP**

```java
public class LzopFileReadWrite {

	public static void main(String... args) throws Exception {
		Configuration config = new Configuration();

		LzopCodec codec = new LzopCodec();
		codec.setConf(config);

		Path srcFile = new Path(args[0]);
		Path restoredFile = new Path(args[0] + ".restored");

		Path destFile = compress(srcFile, config);
		decompress(destFile, restoredFile, config);
	}

	public static Path compress(Path src, Configuration config) throws IOException {
		// 使用压缩编码器的文件扩展名作为输出文件名
		Path destFile = new Path(src.toString() + new LzopCodec().getDefaultExtension());
		// 创建LZOP编码器实例
		LzopCodec codec = new LzopCodec();
		codec.setConf(config);

		FileSystem hdfs = FileSystem.get(config);
		InputStream is = null;
		OutputStream os = null;
		try {
			is = hdfs.open(src);
			// 使用编码器创建输出流
			os = codec.createOutputStream(hdfs.create(destFile));

			IOUtils.copyBytes(is, os, config);
		} finally {
			IOUtils.closeStream(os);
			IOUtils.closeStream(is);
		}
		return destFile;
	}

	public static void decompress(Path src, Path dest, Configuration config) throws IOException {
		LzopCodec codec = new LzopCodec();
		codec.setConf(config);

		FileSystem hdfs = FileSystem.get(config);
		InputStream is = null;
		OutputStream os = null;
		try {
			is = codec.createInputStream(hdfs.open(src));
			os = hdfs.create(dest);

			IOUtils.copyBytes(is, os, config);
		} finally {
			IOUtils.closeStream(os);
			IOUtils.closeStream(is);
		}
	}
}
```

**为 LZOP 文件创建索引（核心机制）**

> [!note] 核心考点：LZOP "可分割"是有条件的
> **LZOP 文件可以被分割，但它本身不是可分割的。** 因为 **LZOP 支持块，但不支持随机访问**——**LZOP 没有存储每个块的地址偏移量**。
> 所以需要**创建一个文件存储偏移量**：**遍历一次 LZOP 压缩文件，把每个块的地址偏移量保存在索引文件中**。
> **索引文件 = 一系列连续的 64 位数字**，每个数字是 LZOP 压缩文件每个块的地址偏移量。

**创建索引的三种方式**：

```bash
# ① 只为单个 LZOP 文件创建索引
$ bin/run.sh com.hadoop.compression.lzo.lzoIndexer xxx.lzo
# ② 批量处理 LZOP 文件生成索引
$ bin/run.sh com.hadoop.compression.lzo.DistributedLzoIndexer  /path/to/lzop
```

> 两种方式都会在 **LZOP 文件的同一个目录**生成一个索引文件，后缀为 **`.index`**，例如 `core-site.xml.lzo.index`。

```java
// ③ Java 端生成索引
LzoIndexer lzoIndexer = new LzoIndexer(new Configuration());
for (String arg : args) {
	lzoIndexer.index(new Path(arg));
}
```

> [!note] `DistributedLzoIndexer` 的实现方式
> 通过它，**MapReduce 作业将为每个 `.lzo` 文件调用一个 map 任务，不需要 reduce 任务**；map 任务通过**自定义的 `LzoSplitInputFormat` 和 `LzoIndexOutputFormat`** 直接生成索引文件。

**MapReduce 使用 LZOP + 索引**

- **Hadoop 中没有哪个输入格式直接支持 LZOP 及其索引文件格式**，需要为 LZOP **自定义输入格式类**；开源类 **`LzopTextInputFormat`** 可以生成面向行的 LZOP 压缩文本文件及其索引文件。

```java
public class LzopMapReduce {

	public static void main(String[] args) throws Exception {
		Configuration conf = new Configuration();

		Path inputFile = new Path(args[0]);
		Path compressedInputFile = compressAndIndex(inputFile, conf);
		Path outputFile = new Path(args[1]);

		FileSystem hdfs = outputFile.getFileSystem(conf);

		hdfs.delete(outputFile, true);
		// 压缩map的中间输出可以提高MapReduce作业的运行速度
		conf.setBoolean("mapred.compress.map.output", true);
		conf.setClass("mapred.map.output.compression.codec", LzopCodec.class, CompressionCodec.class);

		Job job = new Job(conf);
		job.setJarByClass(LzopMapReduce.class);

		job.setMapperClass(Mapper.class);
		job.setReducerClass(Reducer.class);

		job.setInputFormatClass(LzoTextInputFormat.class);
		job.setOutputFormatClass(TextOutputFormat.class);

		job.getConfiguration().setBoolean("mapred.output.compress", true);
		job.getConfiguration().setClass("mapred.output.compression.codec", LzopCodec.class, CompressionCodec.class);

		FileInputFormat.addInputPath(job, compressedInputFile);
		FileOutputFormat.setOutputPath(job, outputFile);

		job.waitForCompletion(true);
	}

	public static Path compressAndIndex(Path file, Configuration conf) throws IOException {

		Configuration tmpConfig = new Configuration(conf);
		tmpConfig.setLong("dfs.block.size", 512);
		tmpConfig.setInt(LzoCodec.LZO_BUFFER_SIZE_KEY, 512);

		Path compressedFile = LzopFileReadWrite.compress(file, tmpConfig);

		compressedFile.getFileSystem(tmpConfig).delete(new Path(compressedFile.toString() + LzoIndex.LZO_INDEX_SUFFIX), false);
		new LzoIndexer(tmpConfig).index(compressedFile);

		LzoIndex index = LzoIndex.readIndex(compressedFile.getFileSystem(tmpConfig), compressedFile);
		for (int i = 0; i < index.getNumberOfBlocks(); i++) {
			System.out.println("block[" + i + "] = " + index.getPosition(i));
		}

		Job job = new Job(conf);
		job.setInputFormatClass(LzoTextInputFormat.class);
		LzoTextInputFormat inputFormat = new LzoTextInputFormat();
		TextInputFormat.setInputPaths(job, compressedFile);

		List<InputSplit> is = inputFormat.getSplits(job);

		System.out.println("input splits = " + is.size());

		return compressedFile;
	}

}
```

**通过 `hdfs-site.xml` 一直压缩 map 输出**

```xml
<property>
<name>mapred.compress.map.output</name>
<value>true</value>
</property>
<property>
<name>mapred.map.output.compression.codec</name>
<value>com.hadoop.compression.lzo.LzopCodec</value>
</property>
```

> [!warning] 原文术语不一致（标注）
> 正文说需要 **`LzoInputFormat`** / **`LzopTextInputFormat`**，而示例代码中用的是 **`LzoTextInputFormat`**（`job.setInputFormatClass(LzoTextInputFormat.class)`）。三者名称在语料中混用，**照抄时需按所用 hadoop-lzo 版本的实际类名确认**。
> 另外 `compressAndIndex` 里把 `dfs.block.size` 和 `LzoCodec.LZO_BUFFER_SIZE_KEY` 都设成了 **512**（字节级），这是**为了让示例产生多个 block 以便观察 split**，不是生产值。

> [!question] 第 5 章自测
> 1. 小文件的三宗罪分别是什么？为什么"文件数 = map 数"会拖慢作业？
> 2. 用 Avro 打包小文件时，一条 Avro 记录的 schema 是哪两个字段？
> 3. 除了 Avro，还有哪些打包方案？为什么 zip 不行（除非怎么做）？
> 4. `mapred.job.reuse.jvm.num.tasks` 默认值是多少？设成 -1 是什么意思？
> 5. 五种压缩器的可分割性如何？选择压缩器的三条标准是什么？
> 6. 1GB 文件实验下，压缩率谁最高？压缩时间谁最快？最终推荐是什么、理由？
> 7. 为什么输入侧不需要在代码里指定 codec？靠什么机制？需要在哪个 xml 里注册？
> 8. LZOP 为什么说"可以被分割，但本身不是可分割的"？索引文件里存的是什么？
> 9. 创建 LZOP 索引的三种方式？索引文件名后缀是什么？

---

## 第 6 章 诊断和优化性能问题

> [!abstract] 本章主线
> 全章一张诊断漏斗：**先能度量（6.1）→ 再定位是 map 端、reduce 端还是硬件（6.2）→ 最后对症优化（6.4）**。
> 三个一定要记住的数字/动作：**`hadoop job -history <输出目录>` 看计数器**、**`Bytes Read / 运行时间` 算 map 吞吐**、**`Reduce shuffle bytes / 运行时间` 算 reduce 吞吐**。
> 本章和 **数据倾斜** 强相关：6.2.2/6.2.3 分别是 map/reduce 端倾斜的**定位**方法，6.4.4 是**缓解**方法。

> [!warning] 语料编号缺口（如实标注）
> 语料中 **6.2.4 缺失**（6.2.3 之后直接是 6.2.5）、**6.4.2 缺失**；技术点编号中 **36、38、44 未提供**（决策树里引用了技术点 38，但正文没有对应小节）。**此处不补写。**

### 6.1 衡量 MapReduce 和你的环境

#### 6.1.1 提取作业统计信息的工具

**三种途径**：
1. 使用 **JobTracker UI** 观察作业和任务的计数；
2. 使用 **Hadoop CLI** 观察作业和任务的计数，以及来自作业历史的其他指标；
3. 使用**自己的工具**。

**作业历史与 CLI**

```bash
# 假设作业输出放到了 HDFS 上名为 output 的目录中
$ hadoop job -history output
```

输出结构：

```
Hadoop job: job_201112081615_0181
=====================================
Job tracker host name: localhost
Submitted At: 23-Dec-2011 08:55:22
Launched At: 23-Dec-2011 08:55:22 (0sec)
Finished At: 23-Dec-2011 08:55:37 (15sec)
Status: SUCCESS
Counters:
|Group Name |Counter name |Map Value |Reduce Value|Total |
-------------------------------------------------------------------
|FileSystem |FILE_BYTES_READ |0 |961,831 |961,831
|FileSystem |HDFS_BYTES_READ |696,068 |0 |696,068
|FileSystem |FILE_BYTES_WRITTEN |1,071,837 |1,071,519 |2,143,356
|FileSystem |HDFS_BYTES_WRITTEN |0 |784,221 |784,221
...
Analysis
=========
Time taken by best performing map task 2sec
Average time taken by map tasks: 2sec
Worse performing map tasks:
TaskId Timetaken
task_201112081615_0181_m_000001 2sec
...
```

**作业历史文件存放在两个地方**：

```
MapReduce output in HDFS
mr-output                                    <----- MapReduce作业的输出目录
	_logs
		history
			localhost_1323378914104_job_201112081615_0569_conf.xml   <--- 作业的配置文件
			localhost_1323378914104_job_201112081615_0569_aholmes_hadoop-book-1.0.0-SNAPSHOT-jar-with-dependencies.jar
NameNode
	<Hadoop logs directory>
	history
		localhost_1323378914104_job_201112081615_0569_aholmes_hadoop-book-1.0.0-SNAPSHOT-jar-with-dependencies.jar
```

**作业历史文件名格式**（必背）：

```
[host]_[epoch-of-jobtracker-start-millis]_[job-id]_[user]_[jar-filename]
```

> [!note] 易错点
> 这些历史作业文件**以 `.jar` 为扩展名，但实际上它是文本文件**，由 **`JobHistory` 类**管理。别被扩展名骗了，直接 `cat` 就能读。

### 6.2 确定性能问题

#### 6.2.1 了解哪些因素会影响 MapReduce 作业的性能

**四类因素**：

| 类别 | 具体问题 |
|---|---|
| **① Hadoop 配置** | **大部分服务器使用默认配置会导致一个利用率低的集群** |
| **② map 任务** | 输入数据比寻常**大或小**很容易影响 map 性能；**低效的代码**也会影响 |
| **③ reduce 任务** | **数据倾斜**、**reduce 任务的数量**、**未优化的代码**导致变慢 |
| **④ 硬件** | — |

**诊断决策树（必背，这是本章的骨架）**：

```
节点是否被列入黑名单或灰名单？ --yes--> a. 将节点从集群配置中删除
        |                                b. 参见 6.2.5
        NO
        ↓
是否只有一个或一小部分 map 或 reduce 任务在运行？ --yes--> 参考技术点：29、32、34
        |
        NO
        ↓
这个作业是否以前运行得很快？ --yes--> 参考技术点：28
        |
        NO
        ↓
可能有其他作业在运行，或配置了调度器？ --yes--> 参考技术点：37
        |
        NO
        ↓
map 任务是否吞吐量低？ --yes--> 参考技术点：31、38；如果数据源不是 HDFS，则检查延迟
        |
        NO
        ↓
reduce 任务是否吞吐量低？ --yes--> 参考技术点：35、28；如果数据接收器不是 HDFS，则检查延迟
```

#### 6.2.2 map 端异常

> [!info] 建议复习原书图表：map 任务概念时间表（第 6 章 6.2.2）
> 时间轴：`等待调度器任务 | 读取输入 | 用户map函数（读取输入，并在同一线程中执行）| 溢出（运行在自己当前的线程）`。
> 各段下方标注的风险点：
> - **等待调度** → ①与其他作业争夺资源 ②调度约束并行任务的执行
> - **读取输入** → ①硬件和网络问题 ②输入文件大小 ③不可分割的输入 ④数据倾斜
> - **用户 map 函数** → 用户代码的问题
> - **溢出** → 本地硬件的问题
> 核心结论：**"等待调度"和"读取输入"这两段是大多数 map 慢的根因，而不是 map 函数本身**。

##### 技术点 28 发现输入数据中的坑

**问题**：快速评估你的 map 和 reduce 的**输入大小**是否正常。
**动机**：作业运行慢的一个可能原因是**作业要处理的数据量增长比预期大**。
**解决方案**：使用 **JobTracker 的 UI** 比较变慢作业的 map 输入/输出数据量与历史作业的大小。

**关键计数器对照**：

| Counter | 含义 |
|---|---|
| `FILE_BYTES_READ` | 本地文件系统读字节数 |
| `HDFS_BYTES_WRITTEN` | **被 reducer 写入 HDFS 的输出字节数** |
| `Reduce shuffle bytes` | **所有 reducer 的输入字节数** |
| `Map output bytes` / `Map input bytes` | **mapper 输入和输出字节数；理想情况下，输出字节比输入字节数小** |

> [!note] 核心考点
> **"Map output bytes < Map input bytes"是一个健康检查项**——如果 map 输出反而比输入大，说明你没在 map 端做过滤/投影（见技术点 47）。

##### 技术点 29 确定 map 端数据倾斜问题

**成因**：map 端数据倾斜通常是由于**一些大的不可切割的文件**或者**大量的小文件**导致。
**问题**：确定作业运行慢是否由于数据倾斜。
**解决方案**：使用 JobTracker UI **比较同一个作业不同 map 任务的输入大小**。

**表现**：**少量的任务比其他大部分任务运行时间长很多**。

**定位两步法**：

**a. 确定是否存在延时任务**（看 UI 的 Running 列）

| Kind | % Complete | Num Tasks | Pending | Running | Complete | Killed | Failed/Killed Task Attempts |
|---|---|---|---|---|---|---|---|
| map | 57.14% | 7 | 1 | **1** | **785** | 0 | 0 / 0 |
| reduce | 33.00% | 1 | 0 | 1 | 0 | 0 | 0 / 0 |

> map 行 Running=1、Complete=785 → **除一个 map 任务以外其他都执行完毕**，那个就是延时任务。

**b. 确认延时任务处理的输入数据是否比其他任务多**

| Task | Complete | Status | ... | Counters |
|---|---|---|---|---|
| `task_201505172007_0004_m_000002` | 0.00% | `hdfs://localhost/user/input/large-file.txt.lzo:0+100000325739` | | 11 |

> 任务列表显示**输入文件、起始字节偏移量和读取的字节数**（格式 `0+100000325739`）。显然仍在运行的这个任务有**大得多的输入**要处理。

##### 技术点 30 判定 map 任务的吞吐量

**问题**：想判定作业运行较慢是否因为 task 吞吐量低导致。
**解决方案**：通过 JobTracker UI 上的指标**计算 map 任务的吞吐量**。

**做法**：进入具体 task 的 Counters 页，读 `File Input Format Counters` 的 **`Bytes Read`**，除以上一视图 `Finish Time` 列的运行时间。

```
FileSystemCounters
FILE_BYTES_READ                  72,917,481
HDFS_BYTES_READ                  67,113,082
FILE_BYTES_WRITTEN               145,889,755

File Input Format Counters
Bytes Read                       67,112,960   <--- 每秒处理字节数 = Bytes Read / 运行时间

Map-Reduce Framework
Map output materialized bytes    72,917,463
Combine output records            1,936,176
Map input records                  968,088
Physical memory (bytes) snapshot 240,238,592
Spilled Records                   1,936,176
Map output bytes                 70,981,280
CPU time spent (ms)                   6,640
Total committed heap usage (bytes) 204,603,392
Virtual memory (bytes) snapshot  738,185,216
Combine input records            1,936,176
Map output records                 968,088
SPLIT_RAW_BYTES                        122
```

> [!note] 一个可以从这组数据里直接读出的判断
> `Map input records = 968,088`，`Combine output records = Spilled Records = 1,936,176` = **2 × 968,088**。说明 **combiner 几乎没有起到聚合作用**（输出记录数是输入的两倍，等于没合并），且**所有记录都溢写到了磁盘**。

**可能导致 map 任务吞吐量低的因素（6 条）**：

1. **源文件明显小于 HDFS 块大小** → 花更多时间启动和停止任务，没有足够时间读取和处理输入；
2. **要处理的文件是不可分割的** → 必须引入**网络 I/O** 从其他节点读文件块；
3. **一个节点的本地磁盘性能低**；
4. **MapReduce 输入数据不是 HDFS 上的文件** → Hadoop 节点和输入数据源之间存在**延时**；
5. **map 任务从其他 DataNode 读取输入** → **损失了数据本地性**。

##### 技术点 31 小文件

**问题**：想判断作业运行慢是否因为输入文件小导致的。
**成因**：在**上千的小文件**上运行作业非常低效，因为**会导致启动上千个 java 进程来处理小的输入数据集**。
**解决方案**：通过 JobTracker UI 或者作业历史元数据**检测 input split 的大小**。

```
hdfs://localhost/user/input/file-100.txt:0+1329
hdfs://localhost/user/input/file-101.txt:0+1329
hdfs://localhost/user/input/file-102.txt:0+1329
hdfs://localhost/user/input/file-103.txt:0+1329
hdfs://localhost/user/input/file-104.txt:0+1329
```

> 数据范围都是 **`0+1329`** → 每个文件只有 **1329 字节**，是很小的文件。
> **修复**：可以使用 **Avro 把小文件的内容转换为 Avro 文件的单个记录**（回看第 5 章技术点 24）。

##### 技术点 32 不可切割的文件

**问题**：想判断作业运行慢是否因为不可切割的文件导致的。
**成因**：如果作业要处理的输入文件不可切割，**会失去 HDFS 本地化以及你的数据并行化**。
**解决方案**：使用 JobTracker UI 或者作业历史的元数据**判断 input split 是否太大**。

```
hdfs://localhost/user/input/file-100.txt:0+73456344636
hdfs://localhost/user/input/file-101.txt:0+73456344636
hdfs://localhost/user/input/file-102.txt:0+73456344636
hdfs://localhost/user/input/file-103.txt:0+73456344636
hdfs://localhost/user/input/file-104.txt:0+73456344636
```

> **如果一个文件只在这个列表中出现一次，且这个文件比 HDFS 块大得多**，那么有可能**这个文件不能被分割，或者使用了错误的 InputFormat**。

> [!warning] 两个后果 + LZOP 的两个例外（必背）
> 后果：如果作业的输入文件明显比 HDFS 块大很多，很可能**集群中一些 slots 正在处理那些大文件，且大量可用 slots 因为输入文件不可切割而不能用来处理输入**。
> **如果没有使用 LZOP，则文件不能切割。如果使用 LZOP，下面两种情况也不能切割**：
> 1. **LZOP 文件没有对应的索引文件** → LZOP 的输入格式类不知道如何切割文件；
> 2. **没有使用 LZOP InputFormat 来处理文件** → 如果使用常规输入格式（如 `TextInputFormat`），它不知道如何切割 LZOP 文件，**会将整个文件看成一个切割**。

#### 6.2.3 reduce 端问题

> [!info] 建议复习原书图表：reduce 任务概念时间表（第 6 章 6.2.3）
> 时间轴：`等待调度器任务 | shuffle(读取所有输入) | 排序(对输入进行排序) | 用户的reduce函数 | 写入输出`。
> 风险点：**等待调度** → ①与其他作业争夺资源 ②调度约束；**shuffle** → ①硬件和网络问题 ②**数据倾斜**；**排序** → 本地硬件问题；**用户 reduce 函数** → 用户代码问题；**写入输出** → 本地硬件问题。
> 核心结论：**reduce 端的 shuffle 段是数据倾斜唯一的暴露点**（因为倾斜发生在 map→reduce 的分发过程中）。

##### 技术点 33 reduce 任务数过大或过小

**背景**：**在 map 端，任务数是自动设置的**（与输入文件及使用的 InputFormat 有关）；**但在 reduce 端，你对 reduce 的任务数有完全的控制权**。
**问题**：想判断作业运行慢是否因为 reduce 任务数导致的。
**解决方案**：通过 JobTracker UI 观察作业正在运行的 reduce 任务数。

```
Kind     % Complete  Num Tasks  Pending  Running  Complete  Killed  Failed/Killed
map      57.14%      7          1        1        785       0       0 / 0
reduce   33.00%      1020       6000     420       0         0       0 / 0

Map Task Capacity : 640
Reduce Task Capacity : 420     <-- 你的集群中的 map 和 reduce 任务的 slot 数量
```

**结论（必背）**：

| 准则 | 说明 |
|---|---|
| 基准 | **reduce 任务个数最好和集群的 reduce slot 个数减去少量 slot 后一致** |
| 为什么留余量 | 这样**即使一定比例的节点挂了，仍然可以并行运行所有的 reduce 任务** |
| **太少** | 如果 reduce 任务个数**明显少于 reduce slot**，**浪费资源** |
| **太多** | 如果**多于** slot 数，**有的作业执行实际会更长**，因为一部分 reduce 任务需要**等待第一批执行完后才运行** |
| 例外 | **有些情况下必须运行少量的 reduce 任务数**，比如**写数据到外部数据源（例如 DB）** |

##### 技术点 34 定位 reduce 端数据倾斜问题

**成因**：reduce 端数据倾斜是由于**少数键的记录的数量大得不成比例**，比其他大部分键的记录数量要多。
**问题**：判断是否因为数据倾斜导致作业运行缓慢。
**解决方案**：使用 JobTracker UI **比较作业中所有 reduce 实例的字节吞吐量**，确定是否存在部分 reduce 实例得到了过大的数据量。

**表现**：如果存在数据倾斜，**一小部分 reduce 任务的运行时间会不成比例地比其他大部分任务长得多**。

```
Kind     % Complete  Num Tasks  Pending  Running  Complete  Killed  Failed/Killed
map      57.14%      785        0        0        785       0       0 / 0
reduce   33.00%      45         0        1        44        0       0 / 0
```

> Running 的 Reduce 任务有 1 个且运行时间过长 → 倾斜。

**量化方法**：任务计数中的 **`reduce shuffle bytes`**（表示 **map 传输给 reducer 的输出字节**）**非常适用于识别 reduce 端倾斜问题**。
做法：**点击运行中的任务计数器以及已完成任务的计数器链接，比较这两组数据中的 `reduce shuffle bytes`，如果相差过大则是数据倾斜**。

##### 技术点 35 确定 reduce 任务是否整体吞吐量过低

**问题**：需要诊断是否吞吐量过低导致作业运行缓慢。
**公式**：

$$\text{reduce 吞吐量} = \frac{\text{Reduce shuffle bytes}}{\text{以秒为单位的任务执行时间}}$$

**reduce 吞吐量低的四个原因**：

1. **本地磁盘过慢**（需要从磁盘上读取数据作为 reduce 输入）；
2. **效率低下的代码**；
3. **网络问题**（当作业需要输出到 HDFS 上）；
4. **延迟或吞吐量问题**（在数据接收器不是 HDFS 的时候）。

##### 技术点 37 作业竞争和调度器限制

**问题**：如果 map 任务已经按上面的方式优化，大文件也可以被分割，reducer 数量也设置为与集群的 reduce slot 数量一样，**整个作业仍然运行缓慢**。
**解决方案**：**查看正在执行的 reduce 任务数，并与 Hadoop 集群的最大 reduce 任务数比较**。

```
Map Task Capacity : 640
Reduce Task Capacity : 420      # 集群配置了 420 个 reduce slot

Kind     % Complete  Num Tasks  Pending  Running  Complete  Killed  Failed/Killed
map      57.14%      785        0        0        785       0       0 / 0
reduce   33.00%      1020       1000     20       0         0       0 / 0
```

> **集群配置了 420 个 reduce slot，但目前作业只并发运行 20 个 reducer** → 说明**有其他作业在占用 slot，或调度器做了限制**（如 fair/capacity scheduler 的队列配额）。

#### 6.2.5 硬件性能问题

##### 技术点 39 查找硬件的失效

**问题**：确定是否由于硬件故障导致作业运行缓慢，并**查看节点的黑名单和灰名单**。
**解决方案**：使用 **JobTracker UI** 检查黑名单或灰名单。

```
Blacklisted Nodes | Graylisted Nodes | Excluded Nodes
        0         |        0         |       0
```

| 名单 | 含义 |
|---|---|
| **黑名单（Blacklisted）** | **黑名单中的节点没有执行任务**。节点被纳入黑名单是由于**硬件持久化问题**导致 |
| **灰名单（Graylisted）** | **被列入灰名单的节点中存在执行失败的任务**。**JobTracker 仍在灰名单中安排执行任务**，但是任务执行继续失败，那么这个节点就被纳入黑名单中 |
| **排除（Excluded）** | 在 **`mapred.hosts.exclude`** 中配置的节点（人工排除，不算硬件故障） |

> [!note] 运维建议
> 在**较小的集群**中，不希望看到有节点在黑名单或灰名单里——**这都会导致作业性能小于预期**。
> 可以用 **Nagios** 监视器监控黑名单/灰名单，原理是**通过 `curl` 从 `http://jobtrackerAddr:50030/machines.jsp?type=blacklisted` 下载黑名单网页**。

##### 技术点 40 CPU 竞争

**问题**：需要确定是否由于 CPU 被过度利用导致了作业运行缓慢。（原理：**节点过度利用 CPU → 大量时间消耗在上下文切换 → 减少作业获得的计算能力**）
**解决方案**：使用 Linux 工具 **`vmstat`** 观测 CPU 的上下文切换。

```bash
# -S M 表示显示单位为 MB、5 表示 5 秒的采样周期
$ vmstat -S M 5
procs -----------memory---------- ---swap-- -----io---- --system-- -----cpu-----
 r  b   swpd   free  buff  cache   si   so    bi    bo      in   cs     us sy id wa st
 7  0      0  2591    35    436    0    0   285    15     107  121     1  2 92  5  0
 2  0      0  2073    35    586    0    0 16919    56    2281 1770   77 19  1  4  0
 4  0      0  1888    35    806    0    0  5451 14678    2149 2039   52 37  0 11  0
 0  1      0  1678    35    957    0    0  7852 32604   1614 1389   38 28  7 27  0
 3  0      0  1525    35   1097    0    0  5325 17702 1  878 1113   37 40  5 18  0
```

| 字段 | 含义 / 判读 |
|---|---|
| **第一行** | **自上次主机重启后的平均值** |
| **后续行** | **每个采样周期的平均值** |
| **`r` 列** | **等待运行时（运行队列）的进程数量**。如果该数目**一直比进程数量（`ps -ef\|wc -l`）大，且 CPU 空闲时间很短**，那么主机是**计算密集型的，拥有高负载量** |
| **`us` / `sy` / `id` / `wa` / `st`** | 用户时间 / 系统时间 / 空闲时间 / 等待时间 / 实时 |
| **`in` 列** | **每秒中断的次数**——**中断次数高表明硬件出了问题** |
| **`cs` 列** | **每秒上下文切换次数**——**该值高，CPU 就需要在进程转换时花费大量时间保存和重新保存进程状态** |

> [!note] 核心结论
> **Linux 运行队列越长（r 列的值），内核的进程间上下文切换就越多。上下文切换是昂贵的**（需要 CPU 保存当前进程状态、读入下一个进程状态）。**只要观察到过度的上下文切换，很可能原因就是主机上运行的任务太多了。**

> [!tip] 配额经验值（必记）
> 两个配置项 **`mapred.tasktracker.map.tasks.maximum`** 与 **`mapred.tasktracker.reduce.tasks.maximum`**，**它们的总和应该大约为主机逻辑内核个数的 120% 左右**。

##### 技术点 41 内存交换

**问题**：判断是否由于内存交换导致作业运行缓慢。（原理：**内存使用量超出物理内存上限 → 根据内存溢出机制使用磁盘作为内存 → 磁盘读写速度慢 → 节点性能大大降低**）
**解决方案**：**`vmstat`** 查看内存和磁盘交换。

```
procs -----------memory---------- ---swap-- -----io---- --system-- -----cpu-----
 r  b   swpd   free  buff  cache      si   so    bi    bo      in   cs     us sy id wa st
 7  0   1044  2591    35    436      0    0   285    15     107  121     1  2 92  5  0
 2  0   1044  2073    35    586      0    0 16919    56    2281 1770   77 19  1  4  0
 4  0   1044  1888    35    806      0    0  5451 14678   2149 2039   52 37  0 11  0
 0  1   1044  1678    35    957      0    0  7852 32604   1614 1389   38 28  7 27  0
 3  0   1044  1525    35   1097      0    0  5325 17702 1  878 1113   37 40  5 18  0
```

| 字段 | 含义 |
|---|---|
| **`swpd`** | **被转换为内存的磁盘量** |
| **`free`** | **没有被 OS 或应用程序使用的物理内存** |
| **`buff`** | 系统缓冲区中**包含没有被刷新到磁盘中的数据** |
| **`cache`** | 系统缓存，**来自磁盘缓冲区中的数据** |
| **`si`** | 自上次采样后**从硬盘交换到内存**中的速率（MB/s） |
| **`so`** | 自上次采样后**从内存交换到硬盘**中的速率（MB/s） |

**判读规则**：

- **如果 swap 中的这些数字大于 0，则表示有数据在内存和磁盘之间传输，这样效率很低。**
- 如果**交换值比 0 大，且 `free`、`buff`、`cache` 很小** → **OS 没有足够的物理内存来执行应用程序**，需要从磁盘交换内存，**应该避免这点**。
- **`cache` 列（缓存容量）大比较好**——这样 OS 可以缓存先前从磁盘读取的数据；如果进程在开始时需要更多内存，OS 将**回收再利用**这些内存。

**修复方向**：如果存在内存交换，就需要**增加这个节点上的内存**，或**减少这个节点上的 map 和 reduce 任务的并发数**（`mapred.tasktracker.map.tasks.maximum` / `mapred.tasktracker.reduce.tasks.maximum`）。

##### 技术点 42 磁盘健康

**问题**：确定磁盘是否在降级运行或处于只读状态。
**解决方案**：**`iostat`** 得到磁盘的请求队列和 I/O 等待时间，**`dmesg`** 判断磁盘是否处于只读状态。

```bash
$ iostat -m -x -d 5
# -m：以每秒兆字节的形式显示统计信息
# -x：显示扩展的统计信息
# -d：显示硬盘和设备I/O的信息
# 5 ：统计频率
Device:         rrqm/s   wrqm/s     r/s     w/s    rMB/s    wMB/s avgrq-sz avgqu-sz   await  svctm  %util
sda               1.58     1.07    1.94    0.54     0.04     0.01    39.53     0.04   16.40   4.46   1.10
dm-0              0.00     0.00    3.24    1.60     0.04     0.01    19.32     0.11   23.19   2.24   1.09
dm-1              0.00     0.00    0.04    0.00     0.00     0.00     8.00     0.00    2.25   1.48   0.01
dm-2              0.00     0.00    0.10    0.00     0.00     0.00     8.02     0.00    8.40   1.37   0.01

Device:         rrqm/s   wrqm/s     r/s     w/s    rMB/s    wMB/s avgrq-sz avgqu-sz   await  svctm  %util
sda               0.40    82.80  122.40   12.20    14.88     0.38   232.08     1.27    9.44   4.07  54.74
dm-0              0.00     0.00  122.80   96.40    14.88     0.38   142.51     3.66   16.37   2.50  54.78

Device:         rrqm/s   wrqm/s     r/s     w/s    rMB/s    wMB/s avgrq-sz avgqu-sz   await  svctm  %util
sda               0.00  1051.36   28.02   27.63     3.18     4.21   272.00     1.51   27.05   6.62  36.81
dm-0              0.00     0.00   28.02 1078.99     3.18     4.21    13.67   104.99   94.80   0.37  40.93
```

| 字段 | 含义 |
|---|---|
| **第一个报告** | **自系统重启以来的时间分析**；每个后续报告包含**两个报告之间时间内**产生的统计信息 |
| **`rMB/s` / `wMB/s`** | 每秒从设备读写的字节数 |
| **`avgqu-sz`** | **发送给设备的请求的平均队列长度** |
| **`%util`** | 向设备发送 I/O 请求期间的 CPU 时间百分比（**设备的带宽利用率**）。**当这个值达到 100% 时，设备的利用率就饱和了** |
| **`await`** | **一个请求完成的平均时间（毫秒），其中包括等待的时间** |
| **`svctm`** | 被弹出磁盘请求队列后，处理一个请求所花费的平均时间 |

> [!info] 建议复习原书图表：await 与 svctm 的时间构成图（第 6 章 6.2.5）
> 时间轴：`设备请求的时间 = | 等待从请求队列中弹出的请求 | 已经被处理的请求(svctm) |`，整体是 `await`。
> 核心结论：**`await` 包含排队 + 服务两部分；只有 `svctm` 是设备真正干活的时间**。`await` 远大于 `svctm` = 队列堵了（看 `avgqu-sz`）；`svctm` 本身就大 = 设备慢。

**用 `hdparm` 测硬盘的顺序读取速率**：

```bash
$ cat /etc/fstab
...
/dev/md5     /usr    ext3    defaults   1   2
...
$ hdparm -t  /dev/md5
/dev/md5:
 Timing buffered disk reads:  256 MB in  3.10 seconds =  82.51 MB/sec
```

> **如果数据节点有 I/O 等待问题，可以通过在各个节点上加装硬盘，并配置 `dfs.data.dir` 来使用它们，来提高读写速率。**

##### 技术点 43 网络

**问题**：诊断是否由于网络原因导致作业运行缓慢。
**解决方案**：使用 Linux 工具 **`ethtool`** 和 **`sar`** 的输出诊断网络问题。

**① 检查以太网卡是否在正确的速度上以全双工模式运行**

```bash
$ ifconfig -a          # 查看所有网卡列表及名称
$ ethtool eth1
Settings for eth1:
        Supported ports: [ TP ]
        Supported link modes:   10baseT/Half 10baseT/Full
                                100baseT/Half 100baseT/Full
                                1000baseT/Full
        Supported pause frame use: No
        Supports auto-negotiation: Yes
        Advertised link modes:  10baseT/Half 10baseT/Full
                                100baseT/Half 100baseT/Full
                                1000baseT/Full
        Advertised pause frame use: No
        Advertised auto-negotiation: Yes
        Speed: 1000Mb/s   // 将这个值与交换机和网卡的传输速度进行比较，对于1个1GbE的设备，它应该被设置为1000Mb/s
        Duplex: Full      // 全双工已经打开
        Port: Twisted Pair
        PHYAD: 0
        Transceiver: internal
        Auto-negotiation: on
        MDI-X: Unknown
        Supports Wake-on: d
        Wake-on: d
        Current message level: 0x00000007 (7)
                               drv probe link
        Link detected: yes
```

**② 用 `sar` 比较网卡性能指标**

```bash
$ sar -n DEV 3 2
Linux 2.6.32-358.el6.x86_64 (hadoop-master)     2015年05月22日  _x86_64_        (2 CPU)

07时38分03秒     IFACE   rxpck/s   txpck/s    rxkB/s    txkB/s   rxcmp/s   txcmp/s  rxmcst/s
07时38分06秒        lo     37.28     37.28      5.78      5.78      0.00      0.00      0.00
07时38分06秒      eth1      2.15      2.51      0.16      0.37      0.00      0.00      0.00
07时38分06秒      pan0      0.00      0.00      0.00      0.00      0.00      0.00      0.00
```

| 参数 | 含义 |
|---|---|
| `-n` | 报告网络统计信息 |
| `DEV` | 网络设备的统计信息。也可改为：**`EDEV`**=网络设备**失败**的统计信息、**`NFS`**=NFS 客户端活动、**`NFSD`**=NFS 服务器活动、**`SOCK`**=socket 使用 |
| `3 2` | **每组之间暂停 3 秒，共生成 2 个统计集合** |
| `rxkB/s` / `txkB/s` | 每秒接收和发送的字节总数 |

**③ 看错误统计**

```bash
$ sar -n EDEV 3 2
07时44分25秒     IFACE   rxerr/s   txerr/s    coll/s  rxdrop/s  txdrop/s  txcarr/s  rxfram/s  rxfifo/s  txfifo/s
07时44分28秒        lo      0.00      0.00      0.00      0.00      0.00      0.00      0.00      0.00      0.00
07时44分28秒      eth1      0.00      0.00      0.00      0.00      0.00      0.00      0.00      0.00      0.00
07时44分28秒      pan0      0.00      0.00      0.00      0.00      0.00      0.00      0.00      0.00      0.00
```

| 字段 | 判读 |
|---|---|
| **`coll/s`** | 发送包过程中**每秒发生冲突的数量**——**冲突表明网络过度饱和** |
| **`rxdrop/s` / `txdrop/s`** | 由于 **Linux 缓冲中缺乏空间**而导致接收/发送的包丢失次数 |

### 6.4 优化

#### 6.4.1 剖析 MapReduce 的用户代码

##### 技术点 45 剖析 map 和 reduce 任务

**问题**：用户怀疑 map 和 reduce 代码中存在效率问题，需要定位。
**解决方案**：在运行作业时，结合使用 **HPROF** 与一些其他的 MapReduce 作业跟踪记录方法，例如设置 **`ProfileEnabled`** 参数对作业运行情况进行跟踪。

**Hadoop 内置 HPROF 支持**：只需 **`JobConf.setProfileEnable(true)`**，Hadoop 会自行按以下参数运行 HPROF：

```
-agentlib:hprof=cpu=samples, heap=sites, force=n, thread=y, verbose=n, file=%s
```

> [!warning] 默认参数不够用
> 以上参数产生的**对象分配栈的大小太小而不能产生有用的数据**，所以 HPROF 参数可以在用户程序中**动态设置**：

```java
job.setProfileEnable(true); // 启动分析
// 运行一个深度为8的堆栈
job.setProfileParams("-agentlib:hprof=depth=8, cpu=samples, heap=sites, force=n, thread=y,verbose=n,file=%s");
// 设置需要分析的任务的范围，它允许你对一个大型的作业中的一小部分任务进行分析
job.setProfileTaskRange(true, "0,1,5-10");
// 不需要分析任何任务，当作业使用同一个reducer
job.setProfileTaskRange(false, "");
```

**产物**：运行后产生分析文件，作业会**把分析文件从远程 TaskTrackers 复制到作业提交主机的本地文件系统中**：

```
attempt_201112081615_0365_m_000001_0.profile
attempt_201112081615_0365_m_000000_0.profile
```

文件包含栈追踪信息，**在文件底部包含使用内存和 CPU 的时间累积，并指出这些时间累积相应的栈追踪信息**。

```
CPU SAMPLES BEGIN（total=995）
rank  self    accum    count  trace    method
1     7.44%   7.44%    74     313153   java.lang.Object.<init>
2     4.42%   11.86%   44     313156   java.lang.Object.<init>
..
```

```
TRACE 313153: (thread=200001)   <-- 用 ID 313153 在文件中搜索堆栈；看起来是 String.split 处理较慢的正则表达式
java.lang.Object.<init>(Object.java:20)
java.lang.String.<init>(String.java:20)
...
java.util.regex.Pattern.split(Pattern.java:1002)
java.lang.String.split(String.java:2334)
..
```

> [!note] 剖析的典型产出
> 这个例子里定位到 **`String.split` 的正则开销**——正对应 6.4.5 里"尽量避免在 MapReduce 中使用正则表达式"的建议。

#### 6.4.3 优化 shuffle 和 sort 阶段

**背景**：**shuffle 阶段在 map 和 reduce 任务之间传输数据会占用很多的网络资源。排序和合并同样占用很大开销。**

##### 技术点 46 避免 reducer

**问题**：不希望使用 MapReduce 的 reduce 阶段，因为**它在传输数据时需要很高的网络开销**。
**解决方案**：在 MapReduce 配置中把 **`setNumReduceTasks` 设置为 0**，启动一个**只有 map** 的作业。

```java
job.setNumReduceTasks(0);
```

> [!note] 注意
> shuffle 和 sort 阶段通常是用来**合并数据的**，也可以在 **map 阶段合并数据**（在某些情况下）。只有 map 的作业**使用与 reduce 端同样的 `OutputFormat` 和 `RecordWriter`**（呼应第 3 章 3.1.2）。

##### 技术点 47 过滤和投影

**问题**：希望减少 **map 结束到 reduce 开始**这个阶段通过网络传输的大量数据的数据量。
**解决方案**：**减少 map 的输出数据量**。

| 概念 | 定义 |
|---|---|
| **过滤（filter）** | 从一个 map 需要传输的数据中**删除完整记录**的处理过程 |
| **投影（project）** | 通过**删除记录中的某些项**来**减少记录的大小** |

```java
Text outputKey = new Text();
Text outputValue = new Text();

@Override
public void map(LongWritable key, Text value, OutputCollector<Text, Text> output, Reporter reporter) throws IOException {
	String v = value.toString();
	// 过滤
	if (!v.startWith("10.")) {
		// 投影
		outputKey.set(parts[0]);
		outputKey.set(parts[1]);
		output.collect(outputKey, outputValue);
	}
}
```

> [!warning] 原文示例代码错误（标注）
> 1. `v.startWith("10.")` → 应为 **`startsWith`**。
> 2. `parts` 未定义（应是 `StringUtils.split(v, ...)` 的结果）。
> 3. 第二处 `outputKey.set(parts[1])` 应为 **`outputValue.set(parts[1])`**——否则 key 被覆盖两次、value 始终是空。
> 这段代码的意图很清楚（**先过滤掉 `10.` 开头的行，再只投影前两个字段**），照抄时按意图修正。

##### 技术点 48 使用 combiner

**问题**：用户已经使用了过滤和投影，但 shuffle 和 sort 阶段仍然超过预期时间，怎么继续减少这两个阶段的时间？
**解决方案**：**combiner**——**一个在 map 阶段通过合并数据减少向 reduce 传输数据的强大机制**，号称**本地的 Reducer**。

> [!info] 建议复习原书图表：combiner 在 map 端的位置（第 6 章 6.4.3）
> `map --> collector(①将输出写入缓冲区) --> map outputs <-- Spill+Sort(②排序缓冲) --> ③将缓冲写入新的Spill文件，在进程中调用combiner --> spill1...spillN --> ④合并所有的spill文件(Merge) --> Combiner --> ⑤写入新的单一输出文件中，在进程中合并 --> partition 1...partition M(一个partition给一个reducer) --> Final output`
> 核心结论：**combiner 被调用的时机至少有三处**（spill 时、merge 时），**所以它可能被同一个 key 调用 0 次、1 次或多次**。

**机制要点**：
- **map 端输出数据到磁盘的阶段会调用 combiner**；
- 在调用 combiner 前，会先调用**一个提前排序步骤**来帮助进行数据分组，以**最大化 combiner 的效率**；
- 它在 map 端**通过同样输出 key 的 map 输出记录上调用用户代码**进行优化。

> [!warning] 关键约束（必背）
> **combiner 函数是分布式的，它在同一个 key 上会被多次调用，并且对于输出值被传至 combiner 时是如何组织的没有任何保证。**
> 推论：**combiner 必须满足交换律和结合律**（如 sum、count、max、min 可以；**求平均值 `avg` 不行**——除非改成输出 (sum, count) 对）。

**示例（统计每个国家的专利数目）**

```java
public class CombineJob {

  public static class Map implements
      Mapper<LongWritable, Text, Text, IntWritable> {

    Text outputKey = new Text();
    IntWritable outputValue = new IntWritable();

    @Override
    public void configure(JobConf job) {
    }

    @Override
    public void map(LongWritable key, Text value,
                    OutputCollector<Text, IntWritable> output,
                    Reporter reporter) throws IOException {

      String v = value.toString();
      if (!v.startsWith("10.")) {
        String[] parts = StringUtils.split(v, ".", 3);
        outputKey.set(parts[0]);
        outputValue.set(parts[1]);
        output.collect(outputKey, outputValue);
      }
    }

    @Override
    public void close() throws IOException {
    }

  }

  /*
	Combiner的实现必须遵循reduce的实现方法，即继承Reducer类

	reduce的输入每个key所对应的value将是一大串1，但处理的文本很多时，这一串1已占用很大的带宽，如果我们在map的输出给于
	reduce之前做一下合并或计算，那么传给reduce的数据就会少很多，减轻了网络压力。此时Combiner就排上用场了。我们现在本地
	把Map的输出做一个合并计算，把具有相同key的1做一个计算，然后再把此输出作为reduce的输入，这样传给reduce的数据就少了很
	多。Combiner是用reducer来定义的，多数的情况下Combiner和reduce处理的是同一种逻辑
  */
  public static class Combine
      implements Reducer<Text, IntWritable, Text, IntWritable> {

    private JobConf job;

    @Override
    public void configure(JobConf job) {
      this.job = job;
    }

	/*
		与reduce类似，如果一组map输出包含相同的key，
		那么对于同一个key的多个值将要调用combiner。
	*/
    @Override
    public void reduce(Text key, Iterator<Text> values,
                       OutputCollector<Text,
                           Text> output,
                       Reporter reporter) throws IOException {
			int sum = 0;
			for (IntWritable num : arg1) {
                sum += num.get();
            }
            context.write(arg0, new IntWritable(sum));
    }

    @Override
    public void close() throws IOException {
    }

  }

  public static void main(String... args) throws Exception {

    JobConf job = new JobConf();
    job.setJarByClass(CombineJob.class);
    Path input = new Path(args[0]);
    Path output = new Path(args[1]);

    output.getFileSystem(job).delete(output, true);

    job.setMapperClass(Map.class);
	// 设置Combiner
    job.setCombinerClass(Combine.class);
    job.setMapOutputKeyClass(Text.class);

    FileInputFormat.setInputPaths(job, input);
    FileOutputFormat.setOutputPath(job, output);

    JobClient.runJob(job);
  }
}
```

> [!warning] 原文示例代码有多处不一致（显式标注，不要照抄）
> 1. `Combine.reduce` 的签名写成 `reduce(Text key, Iterator<Text> values, OutputCollector<Text, Text> output, ...)`，但类声明是 `Reducer<Text, IntWritable, Text, IntWritable>`——**泛型与签名不匹配**。
> 2. 循环体用的是 **`arg1`**、`context.write(arg0, ...)`——**`arg0`/`arg1`/`context` 在方法签名里都不存在**（应为 `values` / `output.collect(key, new IntWritable(sum))`）。
> 3. `outputValue.set(parts[1])` 中 `parts[1]` 是 `String`，而 `IntWritable.set` 需要 `int`。
> 4. `Combine` 实现了 `Reducer` 但用 `implements`（旧 API 下没问题），且**这个作业没有设置 `setReducerClass`**——如果不设 reducer，会用 identity reducer 直接输出 combiner 的结果。

##### 技术点 49 超炫的使用比较器的快速排序

**背景**：MapReduce 在执行**比较排序或合并**时使用 **`RawComparator`** 对 map 的输出 key 进行比较。**内置 Writable 类（如 `Text`、`IntWritable`）使用字节级的实现，速度快**，因为**它们不需要将字节形式反序列化到对象后再比较**。
**问题**：用户需要定制 Writable 类的实现并**减少作业排序所需的时间**。
**解决方案**：**实现一个字节级别的比较器**来优化排序阶段的比较行为。

**为什么需要**：为了便于 key 排序，**所有的输出 key 必须实现 `WritableComparable`**：

```java
public interface WritableComparable<T> extends Writable, Comparable<T>{
}

public class Person implements WritableComparable<Person> {
  @Override
  public int compareTo(Person other) {
    int cmp = this.lastName.compareTo(other.lastName);
    if (cmp != 0) {
      return cmp;
    }
    return this.firstName.compareTo(other.firstName);
  }
  ...
}
```

> [!warning] 问题所在
> **MapReduce 对于 map 的中间输出是以字节格式存储的**，每次需要排序时都要**反序列化成 Writable 格式**。这个转换过程**消耗很高**，因为**需要为了进行比较而重新创建对象**。

**`WritableComparator` 的默认实现**（就是把字节解组成对象再 compareTo）：

```java
public class  WritableComparator implements RawComparator {
	/*
		b1字段包含了一个字节数组，其中包括字节形式的WritableComparable
		s1字段是指WritableComparable对象起始字节的偏移量，l1是指WritableComparable
		在字节数组中占用的字节数，第二组参数对应比较的第二个对象
	*/
	@Override
	public int compare(byte[] b1, int s1, int l1, byte[] b2, int s2, int l2) {
		try {
			this.buffer.reset(b1, s1, l1);
			// 解组第一个对象为WritableComparable形式。
			this.key1.readFields(this.buffer);

			this.buffer.reset(b2, s2, l2);
			// 解组第二个对象为WritableComparable形式。
			this.key2.readFields(this.buffer);
		} catch (IOException e) {
			throw new RuntimeException(e);
		}

		return compare(this.key1, this.key2);
	}

	public int compare(WritableComparable a, WritableComparable b) {
		// 默认实现使用WritableComparable的比较函数
		return a.compareTo(b);
	}
	..
}
```

**`IntWritable` 的字节级实现（范式）**：

```java
public class IntWritable implements WritableComparable {
	static {
		/*
			注册WritableComparator，这将告诉MapReduce使用WritableComparator
			实现比较，而不是使用IntWritable的compareTo方法
		*/
		WritableComparator.define(IntWritable.class, new Comparator());
	}

	public static class Comparator extends WritableComparator {
		public Comparator() {
			super(IntWritable.class);
		}
		// 重写WritableComparator的compare方法，直接比较整数
		public int compare(byte[] b1, int s1, int l1, byte[] b2, int s2, int l2) {
			int thisValue = readInt(b1, s1);
			int thatValue = readInt(b2, s2);
			return ((thisValue == thatValue) ? 0 : (thisValue < thatValue) ? -1 : 1);
		}
	}
}
```

> [!note] 什么时候需要自己写
> **内置的 Writable 类中均实现了 `WritableComparator`**——所以如果作业**使用内置 Writable 类作为输出 key，就不需要考虑 Comparator 的优化**。**只有用户自定义的 Writable 类并将其作为输出 key，才需要考虑。**

**`Person` 的字节布局**（`writeUTF` 写**两个字节的字符串长度** + 字符串字节形式）：

```
|------------------姓氏--------------------|          |----------------------------名字--------------------|
0                  16 17                   17+L1 18+L1                            34+L1 35+L1              35+L1+L2
 String Length      String contents                  String length                        String content
      L1                                                     L2
```

**`PersonBinaryComparator`（字节级比较）**：

```java
public class PersonBinaryComparator extends WritableComparator {
  protected PersonBinaryComparator() {
    super(Person.class, true);
  }

  @Override
  public int compare(byte[] b1, int s1, int l1, byte[] b2, int s2,
                     int l2) {
	// 姓氏比较
    int lastNameResult = compare(b1, s1, b2, s2);

    if (lastNameResult != 0) {
      return lastNameResult;
    }
	// 从第一个字节数组中读取姓氏大小
    int b1l1 = readUnsignedShort(b1, s1);
	// 从第二个字节数组中读取姓氏大小
    int b2l1 = readUnsignedShort(b2, s2);
	// 返回第一个名字的比较结果
    return compare(b1, s1 + b1l1 + 2, b2, s2 + b2l1 + 2);
  }


  public static int compare(byte[] b1, int s1, byte[] b2, int s2) {
	// 读取字节数组b1的UTF-8字符串的大小
    int b1l1 = readUnsignedShort(b1, s1);
	// 读取字节数组b2的UTF-8字符串的大小
    int b2l1 = readUnsignedShort(b2, s2);
	// 使用WritableComparator的compareBytes方法，按字典字母顺序比较上面的UTF-8二进制数据
    return compareBytes(b1, s1 + 2, b1l1, b2, s2 + 2, b2l1);
  }

  public static int readUnsignedShort(byte[] b, int offset) {
    int ch1 = b[offset];
    int ch2 = b[offset + 1];
    return (ch1 << 8) + (ch2);
  }
}
```

> [!note] 两个关键偏移公式
> - 字符串内容起点 = `s + 2`（跳过 2 字节长度头）；
> - 名字字段起点 = `s1 + b1l1 + 2`（姓氏长度 + 2 字节长度头）。
> 注意 `compareBytes` 用的是**最小长度**语义：`compareBytes(b1, s1+2, b1l1, b2, s2+2, b2l1)` 会按两者中较短的长度比较。

#### 6.4.4 减轻倾斜

**倾斜的两种类型（必背）**：

| 类型 | 定义 |
|---|---|
| **① 数据频率倾斜** | **某一个区域的数据量要远远大于其他区域** |
| **② 数据大小倾斜** | **一部分记录的大小远远大于平均值** |

- 数据倾斜在 **map 和 reduce 端都会发生**：
  - **map 端**：倾斜会**加剧处理异质数据时产生的问题**；
  - **reduce 端**：**默认的 MapReduce 分区可以产生意料不到的数据倾斜**。
- **后果**：**倾斜导致任务完成时间比其他任务长，并且占用内存多**。

##### 技术点 50 收集倾斜数据

**问题**：当由于**大量的 value 对应特定的 map 输出 key** 造成 reduce 端数据倾斜时，**希望确定造成倾斜的 key**。
**解决方案**：**在 reduce 方法中增加机制来记录 map 输出 key 对应大量记录的情况**。

```java
public static final String MAX_VALUES = "skew.maxvalues";

private int maxValueThreshold;

@Override
public void configure(JobConf job) {
	maxValueThreshold = job.getInt(MAX_VALUES, 100);
}

@Override
public void reduce(Text key, Iterator<Text> values, OutputCollector<Text, Text> output, Reporter reporter) throws IOException {
	int i=0;
	while (values.hasNext()) {
		values.next();
		i++;
	}
	// 大于阀值记录
	if (++i > maxValueThreshold) {
		log.info("Received "+i+" values for key "+key);
	}
}
```

> 之后通过**读取日志**就可以知道哪些 key 是数据倾斜的。

> [!warning] 原文笔误 / 逻辑瑕疵（标注）
> 1. `job.getInt(MAX_VALUES， 100)` 中使用了**全角逗号"，"**，Java 源码里应为半角 `,`。
> 2. `if (++i > maxValueThreshold)` 在循环结束后**又自增了一次**——应写成 `if (i > maxValueThreshold)`，否则阈值实际是 `maxValueThreshold - 1`。
> 3. 配置名 **`skew.maxvalues`**，**默认值 100**。

##### 技术点 51 减轻 reduce 阶段倾斜

**成因**：reduce 阶段倾斜通常是由于 **map 输出 key 有不成比例的大量关联的输出 value** 造成的。
**解决方案**：使用例如**定制分区器**和**在 map 端合并**等技术减少数据倾斜。

**五种手段**：

| # | 手段 | 要点 |
|---|---|---|
| **1** | **抽样和范围分化** | 默认分区器基于 map 输出 key 的**哈希值**划分；**当输出 key 服从某种平均频率分布时可以很好工作**。然而**当用户数据 key 的出现频率发生倾斜时就不能很好工作** → 此时使用 **`TotalOrderPartitioner`**（回看 4.2.2） |
| **2** | **自定义分区** | 自己写 `Partitioner` 打散热点 key |
| **3** | **combiner** | 在 map 端先聚合（见技术点 48） |
| **4** | **map-side joins 和 semi-joins** | 从根上避免把大数据集 shuffle 到 reduce（回看 4.1.2 / 4.1.3） |
| **5** | **倾斜记录的大小** | 见下 |

> [!note] 手段 5 的具体做法
> 如果在缓存任何的 reduce 或 map 端时（上述第 4 点）**经常 `OutOfMemoryError`**，且使用的是 **`TextInputFormat` 和 `KeyValueInputFormat`**，可以使用 **`RecordReader` 通过设置 `mapred.Linerecordreader.maxlength` 忽略特定长度的数据**。

#### 6.4.5 在 MapReduce 中优化用户的代码

**前提**：在 MapReduce 中，**map 和 reduce 方法在短时间内被调用百万次**，因此可通过技术点 45 找到开销时间高的代码。

**原始（低效）代码**：

```java
public void map(LongWritable key, Text value,
				OutputCollector<LongWritable, Text> output,
				Reporter reporter) throws IOException {

  String[] parts = value.toString().split("\\.");
  Text outputValue = new Text(parts[0]);
  output.collect(key, outputValue);
}
```

**① 正则表达式**

> [!note] 规则
> **尽量避免在 MapReduce 中使用正则表达式，使用 Apache 的 `StringUtils.split()` 代替。**
> 理由正是技术点 45 的 HPROF 剖析结果：`String.split` 走 `java.util.regex.Pattern`，开销大。

**② 对象重用**

- 问题：`Text outputValue = new Text(parts[0]);` **每个被传送给 map 的键值对都要执行一次**。
- 改为**重用对象**（把 `Text` 提到成员变量，用 `set()` 复用）：

```java
Text outputValue = new Text();

public void map(LongWritable key, Text value,
				OutputCollector<LongWritable, Text> output,
				Reporter reporter) throws IOException {
  String[] parts = value.toString().split("\\.");
  outputValue.set(parts[0]);
  output.collect(key, outputValue);
}
```

> [!warning] 易错点：Hadoop 自己也重用对象 → reduce 里缓存必须 clone
> **Hadoop 同样在自身代码中重用了对象，造成 reduce 中一些问题。当 reducer 传送数据到 value 迭代器时，reducer 重用了对象。如果用户想在 reducer 中缓存数据，用户需要克隆对象。**

```java
public static class Reduce extends Reducer<Person, Text, Text, Text> {

	Text lastName = new Text();

	@Override
	public void reduce(Person key, Iterable<Text> values, Context context) throws IOException, InterruptedException {
		List<Text> cached = new ArrayList<Text>();
		for (Text value : values) {
			// WritableUtils是处理writable类的Helper类，使用Hadoop的序列化去复制Writable
			cached.add(WritableUtils.clone(value, context.getConfiguration()));
		}
	}
}
```

> [!note] 这条规则和 4.1.1 里 `OptimizedDataJoinReducerBase` 的 `OutputValue.clone(job)` 是**同一条规则**——MapReduce 的 value 对象复用是新手最常踩的坑（表现为"ArrayList 里全是最后一条记录"）。

> [!question] 第 6 章自测
> 1. 作业历史文件名格式是什么？历史文件存在哪两个地方？扩展名是什么、实际是什么格式？
> 2. 影响 MR 性能的四类因素？诊断决策树的六个判断节点分别指向哪些技术点？
> 3. map 任务时间轴分几段？每段的典型风险点是什么？
> 4. 怎么看 map 端是否存在数据倾斜（两步法）？`0+100000325739` 这个串是什么意思？
> 5. map 吞吐量的计算公式？吞吐量低的 5 个原因？
> 6. 小文件和不可分割文件在 UI 上的 input split 表现分别是什么样？
> 7. LZOP 已经用了却仍不能切割的两种情况是什么？
> 8. reduce 任务数设多少合适？太多/太少各有什么后果？什么场景必须少设？
> 9. 怎么定位 reduce 端倾斜（用哪个计数器）？reduce 吞吐量公式？
> 10. 黑名单 / 灰名单 / Excluded 三者的区别？Nagios 监控用的 URL？
> 11. `vmstat` 的 r / cs / in / swpd / si / so 各代表什么？tasktracker 的 map+reduce 最大任务数经验值？
> 12. `iostat` 的 await 与 svctm 区别？`%util` 到多少算饱和？
> 13. `ethtool` 要看哪两项？`sar -n DEV` 与 `sar -n EDEV` 的区别？`coll/s` 高说明什么？
> 14. HPROF 怎么开？默认参数有什么问题？怎么只剖析部分任务？
> 15. combiner 的调用时机有几处？它必须满足什么性质？为什么 avg 不能直接用 combiner？
> 16. 为什么要写字节级 `RawComparator`？内置 Writable 需要吗？
> 17. 数据倾斜分哪两类？减轻 reduce 倾斜的 5 种手段？`mapred.Linerecordreader.maxlength` 用来干什么？
> 18. reduce 里为什么必须 `WritableUtils.clone`？

---

## 第 7 章 数据结构和算法的应用

> [!abstract] 本章主线
> 把经典数据结构/算法"翻译"成 [[MapReduce]] 的形式。本章两大块：**图算法（7.1）** 与 **Bloom filter（7.2）**。
> 图算法部分有一个**统一的套路（迭代式 MapReduce）**，三个算法（最短路径 / FoF / PageRank）全靠它：
> **① map 必须原样输出一遍原始图结构**（否则下一轮迭代拿不到图）→ **② map 同时把"距离/权重"沿边传播给邻居** → **③ reduce 聚合 + 重建图** → **④ 用计数器判断是否收敛/命中，驱动 driver 循环**。
> 这个"**图结构自传递 + 计数器做循环终止条件**"的模式是本章最值得背下来的东西。

> [!warning] 语料编号缺口（如实标注）
> 语料**没有给出 7.1 / 7.1.1 / 7.1.2 的标题**，第一个内容是"技术点 52 找出两个用户间的最短距离"，之后直接出现 **`7.1.3 friends-of-friends`** 和 **`7.1.4 PageRank`**。
> 因此本笔记把技术点 52 归入 **7.1 图算法**，并**如实标注其小节编号未知**。语料中 `7.1.3` 原文写作 **`friedns-of-friends`**（`friends` 拼写错误），已在下文中标注。

### 7.1 图算法

##### 技术点 52 找出两个用户间的最短距离

**背景**：使用 Dijkstra 算法，它的**基本算法是顺序处理的，并且不能处理超出内存容量的图**——所以需要并行化。
**问题**：需要使用 MapReduce 查找**社交图中两个人之间的最短距离**。
**解决方案**：使用**邻接表**模拟图，并存储**每个节点到原始节点的距离**，还存储**指向原始节点的指针（backpointer）**。使用 **mapper 传输距离**到原始节点，并使用 **reducer 恢复图状态**，**迭代直达目标节点**。

> [!note] 本质
> 这是一个**并行的广度优先搜索（BFS）**——不是并行 Dijkstra。因为是无权图（边权都为 1），BFS 迭代轮数 = 最短跳数。

**示例图与目标**：查找 **Dee 和 Joe** 之间的最短路径

```
        |-----Kia-----|
Dee---|                |---Bob
       |               |      |-------Joe
       |-----Ali-----|-----|
```

**迭代过程三步**：

**① 初始化**：除起始节点外，其他所有节点都以**无穷大**作为起始值（表示没有被访问过），**起始节点的距离设为 0**。

```
              无穷大
0     |-----Kia-----|     无穷大
Dee---|              |---Bob     无穷大
       |             |      |-------Joe
       |-----Ali-----|-----|
              无穷大
```

**② 第一次迭代**：所有没有被访问的节点被迭代，从起始节点开始的距离值被传递给相邻节点中还没有被设置为无穷大的节点。

```
              1
0     |-----Kia-----|     无穷大
Dee---|              |---Bob     无穷大
       |             |      |-------Joe
       |-----Ali-----|-----|
              1
```

**③ 第二次迭代**：通过图再传递一步距离。

```
              1
0     |-----Kia-----|     2
Dee---|              |---Bob     2
       |             |      |-------Joe
       |-----Ali-----|-----|
              1
```

**数据格式演进（关键）**：

| 格式 | 布局 |
|---|---|
| **原有的朋友文件** | `NodeName \t 邻接点名称 \t 邻接点名称 \t ...` |
| **MapReduce 格式** | `NodeName \t Distance \t Backpointers \t 邻接点名称 \t ...` |
| 例子（第一次迭代后） | `Kia \t 1 \t dee \t ali \t` |

**原始输入文件 `friends-short-path.txt`**（注意：真正给 MapReduce 输入的不是这个，见后）：

```
dee	kia	ali
ali	dee	bob	joe
joe	bob	ali
kia	bob	dee
bob	kia	ali	joe
```

**`Node` 类**

```java
/*
 * 当map输出原始节点以及相邻节点和相邻节点到达该点的距离时，为了使reducer更容易读取数据，
 * map输出值的格式是相同的。要做到这点，就需要建立Node类，模拟上述三部分数据。它的toString
 * 方法将这些数据变成一个字符串，这个字符串被用作map的输出key
 * 它在Map类中实现序列化
 */
public class Node {
	private int distance = INFINITE;
	private String backpointer;
	private String[] adjacentNodeNames;

	public static int INFINITE = Integer.MAX_VALUE;
	public static final char fieldSeparator = '\t';

	public int getDistance() {
		return distance;
	}

	public Node setDistance(int distance) {
		this.distance = distance;
		return this;
	}

	public String getBackpointer() {
		return backpointer;
	}

	public Node setBackpointer(String backpointer) {
		this.backpointer = backpointer;
		return this;
	}

	public String constructBackpointer(String name) {
		StringBuilder backpointers = new StringBuilder();
		if (StringUtils.trimToNull(getBackpointer()) != null) {
			backpointers.append(getBackpointer()).append(":");
		}
		backpointers.append(name);
		return backpointers.toString();
	}

	public String[] getAdjacentNodeNames() {
		return adjacentNodeNames;
	}

	public Node setAdjacentNodeNames(String[] adjacentNodeNames) {
		this.adjacentNodeNames = adjacentNodeNames;
		return this;
	}

	public boolean containsAdjacentNodes() {
		return adjacentNodeNames != null;
	}

	public boolean isDistanceSet() {
		return distance != INFINITE;
	}

	@Override
	public String toString() {
		StringBuilder sb = new StringBuilder();
		sb.append(distance).append(fieldSeparator).append(backpointer);

		if (getAdjacentNodeNames() != null) {
			sb.append(fieldSeparator).append(StringUtils.join(getAdjacentNodeNames(), fieldSeparator));
		}
		return sb.toString();
	}

	public static Node fromMR(String value) throws IOException {
		String[] parts = StringUtils.splitPreserveAllTokens(value, fieldSeparator);
		if (parts.length < 2) {
			throw new IOException("Expected 2 or more parts but received " + parts.length);
		}
		Node node = new Node().setDistance(Integer.valueOf(parts[0])).setBackpointer(StringUtils.trimToNull(parts[1]));
		if (parts.length > 2) {
			node.setAdjacentNodeNames(Arrays.copyOfRange(parts, 2, parts.length));
		}
		return node;
	}
}
```

**Map（双输出）**

```java
public class Map extends Mapper<Text, Text, Text, Text> {

	private Text outKey = new Text();
	private Text outValue = new Text();

	/*
	 * 执行两个功能 ①输出所有节点数据并保存图的原始结构。因为reducer不能为下一个map阶段重新生成原始图结构
	 * ②对于所有相邻节点，将输出每个相邻节点的距离和反向指针，如果该节点具有非无限的距离。反向
	 * 指针将携带从开始节点到该节点的信息，所以当到达结束节点时，就知道两点间的正确路径
	 */
	@Override
	protected void map(Text key, Text value, Context context) throws IOException, InterruptedException {
		/*
		 * 从输入创建一个节点对象，该方法简单的划分字符串，并提取距离、反向指针和相邻节点
		 */
		Node node = Node.fromMR(value.toString());
		// 保存图的结构
		context.write(key, value);
		// 如果你设置了距离值，那么只需要输出相邻节点的信息
		if (node.isDistanceSet()) {
			// 计算相邻节点的距离
			int neighborDistance = node.getDistance() + 1;
			// 计算反向指针，如果存在节点反向指针，则将节点名简单拼接在本节点名后
			String backpointer = node.constructBackpointer(key.toString());
			// 遍历所有节点
			for (int i = 0; i < node.getAdjacentNodeNames().length; i++) {
				String neighbor = node.getAdjacentNodeNames()[i];
				outKey.set(neighbor);
				Node adjacentNode = new Node().setDistance(neighborDistance).setBackpointer(backpointer);
				outValue.set(adjacentNode.toString());
				// 输出相邻节点信息
				context.write(outKey, outValue);
			}
		}
	}
}
```

> [!note] 核心考点：为什么 map 要 `context.write(key, value)` 原样输出一遍
> 因为 **reducer 不能为下一个 map 阶段重新生成原始图结构**——如果 map 只输出"传播给邻居的距离"，那么下一轮迭代就拿不到邻接表了。**"结构自传递"是迭代式图算法在 MapReduce 里的标准做法。**
> 区分两种输出的办法：**带邻接表的那条就是原始节点**（`node.containsAdjacentNodes()`）。

**Reduce（取最小距离 + 计数器输出答案）**

```java
/*
 * 用于计算每个节点的最短距离，然后输出这个最短距离、反向指针
 * 和原始相邻节点
 */
public class Reduce extends Reducer<Text, Text, Text, Text> {
	// 使用计数枚举设置到达目标节点的跳数
	public static enum PathCounter {
		TARGET_NODE_DISTANCE_COMPUTED, PATH
	}

	private Text outValue = new Text();
	private String targetNode;

	protected void setup(Context context) throws IOException, InterruptedException {
		// 从配置文件中读取目标节点名称
		targetNode = context.getConfiguration().get(Main.TARGET_NODE);
	}

	public void reduce(Text key, Iterable<Text> values, Context context) throws IOException, InterruptedException {
		// 初始最小距离是无穷大
		int minDistance = Node.INFINITE;

		System.out.println("input -> K[" + key + "]");

		Node shortestAdjacentNode = null;
		Node originalNode = null;

		for (Text textValue : values) {
			System.out.println("  input -> V[" + textValue + "]");
			// 将输入值转换成节点
			Node node = Node.fromMR(textValue.toString());
			// 如果节点代表的是原始节点(和其相邻节点)，那么就保存它
			if (node.containsAdjacentNodes()) {
				originalNode = node;
			}
			// 如果从相邻节点到此节点的距离比最新距离短，保存它
			if (node.getDistance() < minDistance) {
				minDistance = node.getDistance();
				shortestAdjacentNode = node;
			}
		}
		// 保存最小距离和相邻节点的反向指针
		if (shortestAdjacentNode != null) {
			originalNode.setDistance(minDistance);
			originalNode.setBackpointer(shortestAdjacentNode.getBackpointer());
		}

		outValue.set(originalNode.toString());
		// 输出节点
		context.write(key, outValue);
		// 如果当前节点是目标节点，且有一个有效的距离值，通过在MapReduce计数器中设置距离和反向指针就可以了
		if (minDistance != Node.INFINITE && targetNode.equals(key.toString())) {
			Counter counter = context.getCounter(PathCounter.TARGET_NODE_DISTANCE_COMPUTED);
			counter.increment(minDistance);
			context.getCounter(PathCounter.PATH.toString(), shortestAdjacentNode.getBackpointer()).increment(1);
		}
	}
}
```

> [!note] 巧妙之处：用计数器当"返回值"
> - `TARGET_NODE_DISTANCE_COMPUTED` 计数器的值 **= 最短跳数**（`counter.increment(minDistance)`）。
> - `PATH` **组的计数器名 = backpointer 串**（即路径本身），值设为 1。
> 这样 driver 端只要 `job.getCounters()` 就能拿到答案，**不需要额外读输出文件**。

**Driver（迭代循环）**

```java
public final class Main {

	public static final String TARGET_NODE = "shortestpath.targetnode";

	public static void main(String... args) throws Exception {

		String startNode = args[0];
		String targetNode = args[1];
		String inputFile = args[2];
		String outputDir = args[3];

		iterate(startNode, targetNode, inputFile, outputDir);
	}

	public static void iterate(String startNode, String targetNode, String input, String output) throws Exception {

		Configuration conf = new Configuration();
		Path outputPath = new Path(output);
		outputPath.getFileSystem(conf).delete(outputPath, true);
		outputPath.getFileSystem(conf).mkdirs(outputPath);

		Path inputPath = new Path(outputPath, "input.txt");
		/*
			将原始的朋友文件friends-short-path.txt中的数据转换为其他格式，并保存在input.txt，如下：
			dee 		0					kia		ali
			ali	  2147483647		dee		kia		bob			joe
			joe 2147483647		bob 		ali
			kia  2147483647		ali			dee
			bob 2147483647		ali			joe
			这个形式的数据是真正提交给MapReduce程序的数据格式，2147483647(表示初始距离无穷大)
		*/
		createInputFile(new Path(input), inputPath, startNode);

		int iter = 1;

		while (true) {

			Path jobOutputPath = new Path(outputPath, String.valueOf(iter));

			System.out.println("======================================");
			System.out.println("=  Iteration:    " + iter);
			System.out.println("=  Input path:   " + inputPath);
			System.out.println("=  Output path:  " + jobOutputPath);
			System.out.println("======================================");

			if (findShortestPath(inputPath, jobOutputPath, startNode, targetNode)) {
				break;
			}
			inputPath = jobOutputPath;
			iter++;
		}
	}

	public static void createInputFile(Path file, Path targetFile, String startNode) throws IOException {
		Configuration conf = new Configuration();
		FileSystem fs = file.getFileSystem(conf);

		OutputStream os = fs.create(targetFile);
		LineIterator iter = org.apache.commons.io.IOUtils.lineIterator(fs.open(file), "UTF8");
		while (iter.hasNext()) {
			// 读取原始社交文件的每行
			String line = iter.nextLine();

			String[] parts = StringUtils.split(line);
			// 设置节点的默认距离为无穷大
			int distance = Node.INFINITE;
			// 如果当前节点是起始节点，就将其距离设置为0
			if (startNode.equals(parts[0])) {
				distance = 0;
			}
			// 输出距离和一个空的反向指针
			IOUtils.write(parts[0] + '\t' + String.valueOf(distance) + "\t\t", os);
			// 输出相邻的节点
			IOUtils.write(StringUtils.join(parts, '\t', 1, parts.length), os);
			IOUtils.write("\n", os);
		}

		os.close();
	}

	public static boolean findShortestPath(Path inputPath, Path outputPath, String startNode, String targetNode) throws Exception {
		Configuration conf = new Configuration();
		conf.set(TARGET_NODE, targetNode);

		Job job = new Job(conf);
		job.setJarByClass(Main.class);
		job.setMapperClass(Map.class);
		job.setReducerClass(Reduce.class);

		job.setInputFormatClass(KeyValueTextInputFormat.class);

		job.setMapOutputKeyClass(Text.class);
		job.setMapOutputValueClass(Text.class);

		FileInputFormat.setInputPaths(job, inputPath);
		FileOutputFormat.setOutputPath(job, outputPath);

		if (!job.waitForCompletion(true)) {
			throw new Exception("Job failed");
		}

		Counter counter = job.getCounters().findCounter(Reduce.PathCounter.TARGET_NODE_DISTANCE_COMPUTED);

		if (counter != null && counter.getValue() > 0) {
			CounterGroup group = job.getCounters().getGroup(Reduce.PathCounter.PATH.toString());
			Iterator<Counter> iter = group.iterator();
			iter.hasNext();
			String path = iter.next().getName();
			System.out.println("==========================================");
			System.out.println("= Shortest path found, details as follows.");
			System.out.println("= ");
			System.out.println("= Start node:  " + startNode);
			System.out.println("= End node:    " + targetNode);
			System.out.println("= Hops:        " + counter.getValue());
			System.out.println("= Path:        " + path);
			System.out.println("==========================================");
			return true;
		}
		return false;
	}

}
```

> [!warning] 易错点
> 1. **无穷大用 `Integer.MAX_VALUE` = `2147483647` 表示**，写进输入文件里就是字面量 `2147483647`。
> 2. `createInputFile` 里写的是 `parts[0] + '\t' + distance + "\t\t"`——**两个 `\t` 之间夹的是空 backpointer**，所以 `fromMR` 用 **`splitPreserveAllTokens`**（保留空 token）而不是 `split`，否则字段会错位。
> 3. 这个循环**没有最大迭代次数保护**，如果目标节点不可达会**无限循环**。

#### 7.1.3 friends-of-friends（技术点 53 计算 FoF）

> 原文小节名写作 **`friedns-of-friends`**（`friends` 拼写缺 `e`），此处标注。

**用途**：该算法为用户**推荐可能认识的朋友**。

```
        第1度网络      第2度网络       第3度网络
          |----Kia-------Joe------Ben
Jim---|
          |----Nacy---|
          |             |-Jon------Bill
          |----Ali------|
```

> **FoF 属于第二度网络**，即 **Jim 推荐的朋友是 Joe 和 Jon**。

**问题**：在 MapReduce 中实现 FoF 算法。
**解决方案**：**两个 MapReduce 作业**：
- **第一个作业**：计算每个用户的**共同朋友**并计算**共同朋友的个数**；
- **第二个作业**：通过**朋友的链接数量**对这些共同朋友进行排序（即**根据有相同朋友的个数对 FoF 进行排序**）。

> 上图中 **Jon 排第一、Joe 排第二**，因为 **Jon 和 Jim 的相同朋友（Nacy 和 Ali）的数量 > Joe 和 Jim 的相同朋友（Kia）**。

**代表社交图的文本文件**：

```
joe	jon	kia	bob	ali
kia	joe	jim	dee
dee	kia	ali
ali	dee	jim	bob	joe	jon
jon	joe	ali
bob	joe	ali	jim
jim	kia	bob	ali
```

**第一个作业的输出**（包含每个 FoF 的关系线，**包括已存在的朋友**）：

```
ali  kia  3
bob  dee  1
bob  jon  2
..
```

**第二个作业的输出**（每个用户对应的相同朋友列表，**按相同朋友数量排序**，即二次排序）：

```
ali    kia:3
bob    kia:2, jon:2, dee:1
dee    jim:2,joe:2, jon:p1, bob:1
...
```

> [!warning] 输出样例疑似笔误
> 第三行 `dee  jim:2,joe:2, jon:p1, bob:1` 中的 **`jon:p1`** 无法解释（前两行都是 `名字:数量`），疑为 `jon:1` 的 OCR/排版错误。**如实标注，不替原文改正。**

**作业 1：`CalcMapReduce`**

```java
public final class CalcMapReduce {

	public static class TextPair extends Text {
		public static char separator = '\t';

		public TextPair() {
			super();
		}

		public TextPair(String person1, String person2) {
			super(joinPersonsLexicographically(person1, person2));
		}

		public void set(String person1, String person2) {
			super.set(joinPersonsLexicographically(person1, person2));
		}

		public static String joinPersonsLexicographically(String person1, String person2) {
			if (person1.compareTo(person2) < 0) {
				return person1 + separator + person2;
			}
			return person2 + separator + person1;
		}
	}

	public static class Map extends Mapper<Text, Text, TextPair, IntWritable> {

		private TextPair pair = new TextPair();
		private IntWritable one = new IntWritable(1);
		private IntWritable two = new IntWritable(2);

		@Override
		protected void map(Text key, Text value, Context context) throws IOException, InterruptedException {
			String[] friends = StringUtils.split(value.toString());
			// 遍历图中所有相邻节点(用户的朋友)
			for (int i = 0; i < friends.length; i++) {
				/*
					对于每个朋友而言，事实上它们是朋友，所以这个关系
					在reduce可以被丢弃。TextPair将这两个名字按字母排序，
					所以一个给定的用户只有一个reducer键
				*/
				pair.set(key.toString(), friends[i]);
				context.write(pair, one);

				/*
					对于每个朋友，遍历剩余的并表明它们是FoF
				*/
				for (int j = i + 1; j < friends.length; j++) {
					pair.set(friends[i], friends[j]);
					context.write(pair, two);
				}
			}
		}
	}

	public static class Reduce extends Reducer<TextPair, IntWritable, TextPair, IntWritable> {

		private IntWritable friendsInCommon = new IntWritable();

		public void reduce(TextPair key, Iterable<IntWritable> values, Context context) throws IOException, InterruptedException {

			int commonFriends = 0;
			boolean alreadyFriends = false;
			for (IntWritable hops : values) {
				// 如果用户已经是朋友了，就忽略这个关系
				if (hops.get() == 1) {
					alreadyFriends = true;
					break;
				}

				commonFriends++;
			}
			if (!alreadyFriends) {
				friendsInCommon.set(commonFriends);
				context.write(key, friendsInCommon);
			}
		}
	}
}
```

> [!note] 核心考点：`TextPair` 的字典序拼接
> `joinPersonsLexicographically` 把**两个名字按字典序排序后再拼接**（如 `ali\tbob` 而不是 `bob\tali`）。
> 目的：**保证"同一对用户"无论从哪一侧产生，都映射到同一个 reducer key**——这是无向图去重的标准技巧。
> **值 1 = 已经是朋友**（真实边），**值 2 = FoF 候选**。reduce 里**只要出现过 1 就整对丢弃**（`break`），因为 FoF 的定义就是"不是直接朋友"。

**作业 2：`SortMapReduce`（带二次排序）**

```java
public final class SortMapReduce {
	public static class Map extends Mapper<Text, Text, Person, Person> {

		private Person outputKey = new Person();
		private Person outputValue = new Person();

		@Override
		protected void map(Text key, Text value, Context context) throws IOException, InterruptedException {
			String[] parts = StringUtils.split(value.toString());
			String name = parts[0];
			int commonFriends = Integer.valueOf(parts[1]);

			outputKey.set(name, commonFriends);
			outputValue.set(key.toString(), commonFriends);
			// 输出一半关系
			context.write(outputKey, outputValue);

			outputValue.set(name, commonFriends);
			// 输出另一半关系
			outputKey.set(key.toString(), commonFriends);
			context.write(outputKey, outputValue);
		}
	}

	public static class Reduce extends Reducer<Person, Person, Text, Text> {

		private Text name = new Text();
		private Text potentialFriends = new Text();

		@Override
		public void reduce(Person key, Iterable<Person> values, Context context) throws IOException, InterruptedException {

			StringBuilder sb = new StringBuilder();

			/*
				列表中的人是按共有朋友的多少进行排序的
			*/
			int count = 0;
			for (Person potentialFriend : values) {
				if (sb.length() > 0) {
					sb.append(",");
				}
				sb.append(potentialFriend.getName()).append(":").append(potentialFriend.getCommonFriends());
				// 只保留前10个
				if (++count == 10) {
					break;
				}
			}

			name.set(key.getName());
			potentialFriends.set(sb.toString());
			context.write(name, potentialFriends);
		}
	}
}
```

> [!note] 为什么要"输出两半关系"
> 作业 1 的一行 `ali \t kia \t 3` 是**双向的**（Kia 是 Ali 的 FoF，同时 Ali 也是 Kia 的 FoF）。所以 map 要**对称地输出两次**：`(name, key)` 和 `(key, name)`，这样**每个人自己的结果行里都能看到对方**。这是无向关系输出的标准处理。

**二次排序三件套（与 4.2.1 同构，注意排序方向相反）**

```java
public class PersonNamePartitioner extends Partitioner<Person, Person> {

	@Override
	public int getPartition(Person key, Person value, int numPartitions) {
		return Math.abs(key.getName().hashCode() * 127) % numPartitions;
	}
}
```

```java
public class PersonComparator extends WritableComparator {
	protected PersonComparator() {
		super(Person.class, true);
	}

	@Override
	public int compare(WritableComparable w1, WritableComparable w2) {

		Person p1 = (Person) w1;
		Person p2 = (Person) w2;

		int cmp = p1.getName().compareTo(p2.getName());
		if (cmp != 0) {
			return cmp;
		}

		return p1.getCommonFriends() == p2.getCommonFriends() ? 0 : (p1.getCommonFriends() > p2.getCommonFriends() ? -1 : 1);
	}
}
```

```java
public class Person implements WritableComparable<Person> {

	private String name = "";
	private long commonFriends = 0;

	public Person() {
	}

	public Person(String name, long commonFriends) {
		this.name = name;
		this.commonFriends = commonFriends;
	}

	public void set(String name, long commonFriends) {
		this.name = name;
		this.commonFriends = commonFriends;
	}

	public String getName() {
		return this.name;
	}

	public long getCommonFriends() {
		return this.commonFriends;
	}

	@Override
	public void readFields(DataInput in) throws IOException {
		this.name = in.readUTF();
		this.commonFriends = in.readLong();
	}

	@Override
	public void write(DataOutput out) throws IOException {
		out.writeUTF(name);
		out.writeLong(this.commonFriends);
	}

	@Override
	public int compareTo(Person other) {
		if (this.name.compareTo(other.name) != 0) {
			return this.name.compareTo(other.name);
		} else if (this.commonFriends != other.commonFriends) {
			return commonFriends < other.commonFriends ? -1 : 1;
		} else {
			return 0;
		}
	}

	public static class PersonKeyComparator extends WritableComparator {
		public PersonKeyComparator() {
			super(Person.class);
		}

		public int compare(byte[] b1, int s1, int l1, byte[] b2, int s2, int l2) {
			return compareBytes(b1, s1, l1, b2, s2, l2);
		}
	}

	static { // register this comparator
		WritableComparator.define(Person.class, new PersonKeyComparator());
	}
}
```

> [!warning] 关键差异：排序是**降序**
> `PersonComparator` 里 `p1.getCommonFriends() > p2.getCommonFriends() ? -1 : 1` → **共同朋友多的排前面（降序）**。
> 而 `Person.compareTo` 是**升序**。**两者不一致是有意的**：`compareTo` 在日常语义里用，`PersonComparator` 才是作业真正注册的排序比较器（通过 `job.setSortComparatorClass`）。
> 另外**分组比较器用的是 `PersonNameComparator`**（只按 name 分组）——这个类在第 4 章 4.2.1 有完整定义，此处语料未重复给出。

**Driver**

```java
public class Main {
	public static void main(String... args) throws Exception {

		String inputFile = args[0];
		String calcOutputDir = args[1];
		String sortOutputDir = args[2];

		if (runCalcJob(inputFile, calcOutputDir)) {
			runSortJob(calcOutputDir, sortOutputDir);
		}
	}

	public static boolean runCalcJob(String input, String output) throws Exception {
		Configuration conf = new Configuration();

		Job job = new Job(conf);
		job.setJarByClass(Main.class);
		job.setMapperClass(CalcMapReduce.Map.class);
		job.setReducerClass(CalcMapReduce.Reduce.class);

		job.setInputFormatClass(KeyValueTextInputFormat.class);

		job.setMapOutputKeyClass(CalcMapReduce.TextPair.class);
		job.setMapOutputValueClass(IntWritable.class);

		Path outputPath = new Path(output);

		FileInputFormat.setInputPaths(job, input);
		FileOutputFormat.setOutputPath(job, outputPath);

		outputPath.getFileSystem(conf).delete(outputPath, true);

		return job.waitForCompletion(true);
	}

	public static void runSortJob(String input, String output) throws Exception {
		Configuration conf = new Configuration();

		Job job = new Job(conf);
		job.setJarByClass(Main.class);
		job.setMapperClass(SortMapReduce.Map.class);
		job.setReducerClass(SortMapReduce.Reduce.class);

		job.setInputFormatClass(KeyValueTextInputFormat.class);

		job.setMapOutputKeyClass(Person.class);
		job.setMapOutputValueClass(Person.class);

		job.setOutputKeyClass(Text.class);
		job.setOutputValueClass(Text.class);

		job.setPartitionerClass(PersonNamePartitioner.class);
		job.setSortComparatorClass(PersonComparator.class);
		job.setGroupingComparatorClass(PersonNameComparator.class);

		Path outputPath = new Path(output);

		FileInputFormat.setInputPaths(job, input);
		FileOutputFormat.setOutputPath(job, outputPath);

		outputPath.getFileSystem(conf).delete(outputPath, true);

		job.waitForCompletion(true);
	}
}
```

> Reduce 里 **`只保留前 10 个`**（`if (++count == 10) break;`）——这就是"Top-10 推荐"的实现。

#### 7.1.4 PageRank（技术点 54 通过 Web 图计算 PageRank）

**原理一句话**：从根本上讲，**PageRank 给那些有很多入站链接的网页评分高，而给那些少量入站链接的评分低**。但是这将使那些**获得很高出站链接的个人入站链接**处于不利位置。

**问题**：在 MapReduce 中实现 PageRank。
**解决方案**：PageRank 可以通过**迭代 MapReduce 作业直至图聚合**来实现：**mapper 负责传输节点的 PageRank 值给相邻节点（出站节点）**，**reduce 负责计算每个节点的新 PageRank 值，并重新创建原始图并将新的 PageRank 保存在新的原始图中**。

**迭代与收敛**：
- 每个顶点由 **seed 值**开始，**新值是 `1 / 节点数`**；
- 每次迭代每个节点把它的值传递给它所有链接的网页，然后每个顶点将所有链接的顶点值**汇总成一个新的 seed 值**；
- 迭代**直到聚合（convergence）**。**聚合是衡量 seed 值在最后一次迭代时改变了多少**；**如果聚合值小于某一阈值，就意味着改变很少，就可以停止迭代**。

**输入数据 `webgraph.txt`**：

```
A B D
B C
C A B
D B C
```

```
    |------>B<---------|
A---|-------↑--------->d
    |       ↓         |
    |<------C<---------|
```

**`Node` 类**

```java
// 节点类
public class Node {
	private double pageRank = 0.25;
	private String[] adjacentNodeNames;

	public static final char fieldSeparator = '\t';

	public double getPageRank() {
		return pageRank;
	}

	public Node setPageRank(double pageRank) {
		this.pageRank = pageRank;
		return this;
	}

	public String[] getAdjacentNodeNames() {
		return adjacentNodeNames;
	}

	public Node setAdjacentNodeNames(String[] adjacentNodeNames) {
		this.adjacentNodeNames = adjacentNodeNames;
		return this;
	}

	public boolean containsAdjacentNodes() {
		return adjacentNodeNames != null;
	}

	@Override
	public String toString() {
		StringBuilder sb = new StringBuilder();
		sb.append(pageRank);

		if (getAdjacentNodeNames() != null) {
			sb.append(fieldSeparator).append(StringUtils.join(getAdjacentNodeNames(), fieldSeparator));
		}
		return sb.toString();
	}

	public static Node fromMR(String value) throws IOException {
		String[] parts = StringUtils.splitPreserveAllTokens(value, fieldSeparator);
		if (parts.length < 1) {
			throw new IOException("Expected 1 or more parts but received " + parts.length);
		}
		Node node = new Node().setPageRank(Double.valueOf(parts[0]));
		if (parts.length > 1) {
			node.setAdjacentNodeNames(Arrays.copyOfRange(parts, 1, parts.length));
		}
		return node;
	}
}
```

**Map（反转图结构）**

```java
/*
 * map过程反转图结构，那么reduce过程就可以计算PageRank值
 */
public class Map extends Mapper<Text, Text, Text, Text> {

	private Text outKey = new Text();
	private Text outValue = new Text();

	@Override
	protected void map(Text key, Text value, Context context) throws IOException, InterruptedException {
		// 传入输入数据并保存图结构
		context.write(key, value);

		Node node = Node.fromMR(value.toString());

		if (node.getAdjacentNodeNames() != null && node.getAdjacentNodeNames().length > 0) {
			// 出站PageRank等于节点的PageRank除以出站连接数
			double outboundPageRank = node.getPageRank() / (double) node.getAdjacentNodeNames().length;
			for (int i = 0; i < node.getAdjacentNodeNames().length; i++) {
				String neighbor = node.getAdjacentNodeNames()[i];
				outKey.set(neighbor);
				Node adjacentNode = new Node().setPageRank(outboundPageRank);
				outValue.set(adjacentNode.toString());
				// 对于每个出站节点，输出节点名称和PageRank
				context.write(outKey, outValue);
			}
		}
	}
}
```

> map 任务输出两端信息：**原始图** 和 **输出的 PageRank 值**。

**Reduce（算新值 + 收敛计数器）**

```java
// 计算新的PageRank值
public class Reduce extends Reducer<Text, Text, Text, Text> {

	public static final double CONVERGENCE_SCALING_FACTOR = 1000.0;
	public static final double DAMPING_FACTOR = 0.85;
	public static String CONF_NUM_NODES_GRAPH = "pagerank.numnodes";
	private int numberOfNodesInGraph;

	public static enum Counter {
		CONV_DELTAS
	}

	@Override
	protected void setup(Context context) throws IOException, InterruptedException {
		// 从配置中读取节点的数量
		numberOfNodesInGraph = context.getConfiguration().getInt(CONF_NUM_NODES_GRAPH, 0);
	}

	private Text outValue = new Text();

	public void reduce(Text key, Iterable<Text> values, Context context) throws IOException, InterruptedException {
		System.out.println("input -> K[" + key + "]");
		double summedPageRanks = 0;
		Node originalNode = new Node();
		for (Text textValue : values) {
			System.out.println("  input -> V[" + textValue + "]");
			Node node = Node.fromMR(textValue.toString());
		    // 如果当前节点是原始节点，就需要保存那些信息
			if (node.containsAdjacentNodes()) {
				originalNode = node;
			} else { // 这个节点代表的是出站节点和PageRank，所以需要将这个PageRank添加到总数中
				summedPageRanks += node.getPageRank();
			}
		}
		double dampingFactor = ((1.0 - DAMPING_FACTOR) / (double) numberOfNodesInGraph);
		// 计算新的PageRank并考虑阻尼因素
		double newPageRank = dampingFactor + (DAMPING_FACTOR * summedPageRanks);
		double delta = originalNode.getPageRank() - newPageRank;
		originalNode.setPageRank(newPageRank);
		outValue.set(originalNode.toString());
		System.out.println("  output -> K[" + key + "],V[" + outValue + "]");
		// 写入原始图信息和更新的PageRank信息
		context.write(key, outValue);
		int scaledDelta = Math.abs((int) (delta * CONVERGENCE_SCALING_FACTOR));
		System.out.println("Delta = " + scaledDelta);
		// 根据新旧PageRank之间的误差来更新计数器
		context.getCounter(Counter.CONV_DELTAS).increment(scaledDelta);
	}
}
```

**公式（由代码反推，必记）**：

$$\text{newPageRank} = \underbrace{\frac{1 - d}{N}}_{\text{dampingFactor}} + d \times \sum \text{outboundPageRank}$$

$$\text{outboundPageRank}_u = \frac{\text{pageRank}_u}{|\text{adjacentNodeNames}_u|}$$

其中 **$d$ = `DAMPING_FACTOR` = 0.85**，**$N$ = 图中节点总数**（通过配置 `pagerank.numnodes` 传入）。

> [!note] 收敛度怎么算（必记）
> 1. 每个节点算 `delta = oldPageRank - newPageRank`，取绝对值后**乘 1000（`CONVERGENCE_SCALING_FACTOR`）取整**，累加到计数器 `CONV_DELTAS`。
> 2. driver 端：$\text{convergence} = \frac{\text{summedConvergence} / 1000.0}{N}$。
> 3. **为什么要乘 1000？** 因为 **Hadoop 计数器是 long，无法累加小数**——**放大成整数再在 driver 端缩回**是标准做法。

**Driver（迭代到收敛）**

```java
public final class Main {

	public static void main(String... args) throws Exception {
		// args[0]是webgraph.txt，args[1]是一个hdfs上的输出目录
		String inputFile = args[0];
		String outputDir = args[1];

		iterate(inputFile, outputDir);
	}

	public static void iterate(String input, String output) throws Exception {

		Configuration conf = new Configuration();
		Path outputPath = new Path(output);
		outputPath.getFileSystem(conf).delete(outputPath, true);
		outputPath.getFileSystem(conf).mkdirs(outputPath);

		Path inputPath = new Path(outputPath, "input.txt");

		int numNodes = createInputFile(new Path(input), inputPath);

		int iter = 1;
		double desiredConvergence = 0.01;

		while (true) {

			Path jobOutputPath = new Path(outputPath, String.valueOf(iter));

			System.out.println("======================================");
			System.out.println("=  Iteration:    " + iter);
			System.out.println("=  Input path:   " + inputPath);
			System.out.println("=  Output path:  " + jobOutputPath);
			System.out.println("======================================");

			if (calcPageRank(inputPath, jobOutputPath, numNodes) < desiredConvergence) {
				System.out.println("Convergence is below " + desiredConvergence + ", we're done");
				break;
			}
			inputPath = jobOutputPath;
			iter++;
		}
	}

	public static int createInputFile(Path file, Path targetFile) throws IOException {
		Configuration conf = new Configuration();
		FileSystem fs = file.getFileSystem(conf);

		int numNodes = getNumNodes(file);
		double initialPageRank = 1.0 / (double) numNodes;

		OutputStream os = fs.create(targetFile);
		LineIterator iter = IOUtils.lineIterator(fs.open(file), "UTF8");

		while (iter.hasNext()) {
			String line = iter.nextLine();

			String[] parts = StringUtils.split(line);

			Node node = new Node().setPageRank(initialPageRank).setAdjacentNodeNames(Arrays.copyOfRange(parts, 1, parts.length));
			IOUtils.write(parts[0] + '\t' + node.toString() + '\n', os);
		}
		os.close();
		return numNodes;
	}

	public static int getNumNodes(Path file) throws IOException {
		Configuration conf = new Configuration();
		FileSystem fs = file.getFileSystem(conf);

		return IOUtils.readLines(fs.open(file), "UTF8").size();
	}

	public static double calcPageRank(Path inputPath, Path outputPath, int numNodes) throws Exception {
		Configuration conf = new Configuration();
		conf.setInt(Reduce.CONF_NUM_NODES_GRAPH, numNodes);

		Job job = new Job(conf);
		job.setJarByClass(Main.class);
		job.setMapperClass(Map.class);
		job.setReducerClass(Reduce.class);

		job.setInputFormatClass(KeyValueTextInputFormat.class);

		job.setMapOutputKeyClass(Text.class);
		job.setMapOutputValueClass(Text.class);

		FileInputFormat.setInputPaths(job, inputPath);
		FileOutputFormat.setOutputPath(job, outputPath);

		if (!job.waitForCompletion(true)) {
			throw new Exception("Job failed");
		}

		long summedConvergence = job.getCounters().findCounter(Reduce.Counter.CONV_DELTAS).getValue();
		double convergence = ((double) summedConvergence / Reduce.CONVERGENCE_SCALING_FACTOR) / (double) numNodes;

		System.out.println("======================================");
		System.out.println("=  Num nodes:           " + numNodes);
		System.out.println("=  Summed convergence:  " + summedConvergence);
		System.out.println("=  Convergence:         " + convergence);
		System.out.println("======================================");

		return convergence;
	}

}
```

**输出与解释**：

```
A 0.14289  B  D
B 0.28643 C
C 0.36935 A B D
D 0.201005 B C
```

> **节点 C 有最高的 PageRank**——拥有高 PageRank 值的节点 B **仅仅只有一条边链接到 C**，所以 **C 节点可以获取 B 的整个 PageRank 分值**；另外它还获取其他入站连接点 D 的 PageRank 分值，因此 **C 的 PageRank 始终高于 B 的**。

> [!warning] 原文自述的局限（必记）
> 语料最后一句明确写着：**"4、上述代码没有实现 PageRank 公式"**。
> 也就是说这份实现**只是结构演示**——**没有处理悬挂节点（dangling node，即无出站链接的节点）**，也没有完整的随机跳转项。**不要把它当成教科书公式的完整实现。**

### 7.2 Bloom Filter

**定义与性质（必背）**：它是一种提供**会员查询机制**的数据结构，查找结果是两个值：
- **如果检测结果为"是"，该元素不一定在集合中**；
- **但如果检测结果为"否"，该元素一定不在集合中**。

> [!note] 一句话记忆
> **Bloom filter 查找空间效率很高，但它可能产生误判**——**"宁可错放，不可错杀"：假阳性可能，假阴性不可能。**

**背景**：通常判断一个元素是否在集合中，是把所有元素保存下来再比较（链表、树都是这种思路）。**当集合内元素个数变大，需要的空间和时间都线性变大，检索速度越来越慢**。
**Bloom filter 的做法**：用哈希函数把**一个元素映射到长度为 m 的阵列上的一个点**——该点为 1 则元素在集合内，反之则不在。**缺点：当检测的元素很多时可能有冲突**。
**解决方法**：使用 **k 个哈希函数对应 k 个点**——**如果所有点都是 1 则认为元素在集合内，如果有 0 则元素不在集合内**。

**原理四步**（语料给出的位阵列演示）：

**① 初始（集合内没有元素）**

```
0   0   0   0   0   0   0
```

**② 来了元素 a，哈希函数有两个，计算出对应比特位为 0 → a 不在集合内，将 a 添加进去**

```
1   0   0   0   1   0   0
|----------|-----------|
            a
```

**③ 之后的元素同样判断——只有哈希后对应位置上都是 1 才认为在集合内（虽然可能会误判）**

```
1   0   0   0   1   0   0
|----------|-----------|       |
|           a                  |
|----------------|-----------------|
                b
```

**④ 随着元素插入，被修改的位变多，误判几率随之变大**。当新元素满足"所有对应位都是 1"时有两种可能：**一是元素就在集合内（没有误判）；二是发生了哈希碰撞，元素本不在集合内（误判）**。

##### 技术点 55 在 MapReduce 中并行创建 Bloom filter

**场景**：假设拥有很多用户，希望在**某个年龄段的用户子集**中创建 Bloom filter。
**问题**：MapReduce 中并行创建 Bloom filter。
**解决方案**：使用 **Hadoop 的内置 `BloomFilter` 类**编写创建和输出 Bloom Filter 的 MapReduce 作业——**mapper 负责建立中间阶段的 Bloom filter，reducer 负责将它们合并后输出一个组合 Bloom filter**。

> [!info] 建议复习原书图表：并行创建 Bloom filter 架构图（第 7 章 7.2）
> `Map --> BloomFilter --┐`
> `Map --> BloomFilter --┤--> Reduce --> BloomFilter --> hdfs（在Avro文件格式中序列化）`
> `Map --> BloomFilter --┘`
> 核心结论：**Bloom filter 的可合并性（`or` 是按位或）让它天生适合 MapReduce——每个 map 各建各的，reduce 用 `or` 一合就完事，不需要 shuffle 原始数据。**

**Hadoop 内置类**：`org.apache.hadoop.util.bloom.BloomFilter`，**它是一个 `Writable`，可以在 MapReduce 中传输**。
`key` 类用于表示元素，它是一个**简单的字节数组的 Writable 容器**。

> [!warning] 原文笔误
> 语料中类名写作 `org.apache.hadoop.util.b**lomm**.BloomFilter`（`bloom` 少一个 `o`），应为 **`org.apache.hadoop.util.bloom.BloomFilter`**。

**`BloomFilter` 的主要方法与变量**：

| 成员 | 说明 |
|---|---|
| `BitSet bits` | 存储字节数组 |
| `BloomFilter(int vectorSize, int nbHash, int hashType)` | 使用**特定大小**、**一定数量的哈希算法**和**哈希类型**创建 BloomFilter |
| `add(Key key)` | 添加一个元素——该元素**将被散列 nbHash 倍**，各自位数组上的位被翻转为 "on" |
| `boolean membershipTest(Key key)` | 查看 BloomFilter 是否可能包含一个元素。输入键被散列 nbHash 倍，**只有数组上每个相应的位都是 "on" 时结果才为 true** |
| `or(Key key)` | 被用于在**两个 BloomFilter 之间执行合并操作** |

**代码**

```java
public class BloomFilterCreator {

	public static void main(String... args) throws Exception {

		JobConf job = new JobConf();
		job.setJarByClass(BloomFilterCreator.class);
		Path input = new Path(args[0]);
		Path output = new Path(args[1]);

		output.getFileSystem(job).delete(output, true);

		job.set(AvroJob.OUTPUT_SCHEMA, AvroBytesRecord.SCHEMA.toString());
		job.set(AvroJob.OUTPUT_CODEC, SnappyCodec.class.getName());

		job.setInputFormat(KeyValueTextInputFormat.class);
		job.setOutputFormat(AvroOutputFormat.class);

		job.setMapperClass(Map.class);
		job.setReducerClass(Reduce.class);

		job.setMapOutputKeyClass(NullWritable.class);
		job.setMapOutputValueClass(BloomFilter.class);

		job.setOutputKeyClass(NullWritable.class);
		job.setOutputValueClass(BloomFilter.class);

		FileInputFormat.setInputPaths(job, input);
		FileOutputFormat.setOutputPath(job, output);

		JobClient.runJob(job);
	}

	public static class Map implements Mapper<Text, Text, NullWritable, BloomFilter> {
		// 使用1000和5个使用Murmur的散列函数创建BloomFilter
		private BloomFilter filter = new BloomFilter(1000, 5, Hash.MURMUR_HASH);
		OutputCollector<NullWritable, BloomFilter> collector;

		@Override
		public void configure(JobConf job) {
		}

		@Override
		public void map(Text key, Text value, OutputCollector<NullWritable, BloomFilter> output, Reporter reporter) throws IOException {

			System.out.println("K[" + key + "]");

			int age = Integer.valueOf(value.toString());
			if (age > 30) {
				// 如果用户的年龄大约是30岁，就将该用户名称添加到你的BloomFilter中
				filter.add(new Key(key.toString().getBytes()));
			}
			collector = output;
		}

		@Override
		public void close() throws IOException {
			// 当map函数处理完所有的输入数据，输出BloomFilter给reducer
			/*
				为什么在close方法中输出BloomFilter而不是map方法中执行每个记录时输出它，这样
				做是为了减少map和reducer之间的传输量：没有任何理由需要输出整个数据，如果你
				在map端合并它们，然后只需要通过每个map输出它的一个BloomFilter
			*/
			System.out.println(filter);
			collector.collect(NullWritable.get(), filter);
		}

	}

	// reduce用于将mapper输出的所有的Bloom Filter合并成单一的BloomFilter
	public static class Reduce implements Reducer<NullWritable, BloomFilter, AvroWrapper<GenericRecord>, NullWritable> {
		// 创建一个空的BloomFilter，所有的构造函数的字段与mapper中创建的字段一样
		private BloomFilter filter = new BloomFilter(1000, 5, Hash.MURMUR_HASH);
		OutputCollector<AvroWrapper<GenericRecord>, NullWritable> collector;

		@Override
		public void reduce(NullWritable key, Iterator<BloomFilter> values, OutputCollector<AvroWrapper<GenericRecord>, NullWritable> output,
				Reporter reporter) throws IOException {
			while (values.hasNext()) {
				// 从输入中提取BloomFilter
				BloomFilter bf = values.next();
				// 在BlooomFilter上执行合并操作
				filter.or(bf);
				System.out.println(filter);
			}
			collector = output;
		}

		@Override
		public void close() throws IOException {
			System.out.println(filter);
			// 以Avro的形式写BllomFilter
			collector.collect(new AvroWrapper<GenericRecord>(AvroBytesRecord.toGenericRecord(filter)), NullWritable.get());
		}

		@Override
		public void configure(JobConf job) {

		}
	}

}
```

> [!note] 三个关键设计点（必背）
> 1. **在 `close()` 里输出，不在 `map()` 里输出**——理由：**减少 map 和 reducer 之间的传输量**。每个 map **只输出一个 BloomFilter**，而不是 N 条原始记录。这跟第 4 章 semi-join 作业 1 用 `HashSet` + `cleanup` 是**同一个套路**。
> 2. **mapper 和 reducer 的构造参数必须完全一致**（`vectorSize=1000`、`nbHash=5`、`Hash.MURMUR_HASH`）——否则 `or` 合并语义不成立。
> 3. 输出用 **Avro**（`AvroBytesRecord` + Snappy 压缩）序列化。

**执行**

```bash
$ hadoop fs -put user-ages.txt
$ hadoop fs -cat user-ages.txt
anne	23
joe	45
alison	32
mike	18
marie	54
```

**读取与 dump**

```java
// 解析Avro文件中的BloomFilter，然后调用toString()方法，这个方法紧接着会调用BitSet.toString()方法
public class BloomFilterDumper {

	public static BloomFilter readFromAvro(InputStream is) throws IOException {
		DataFileStream<Object> reader = new DataFileStream<Object>(is, new GenericDatumReader<Object>());

		reader.hasNext();
		BloomFilter filter = new BloomFilter();
		AvroBytesRecord.fromGenericRecord((GenericRecord) reader.next(), filter);
		IOUtils.closeQuietly(is);
		IOUtils.closeQuietly(reader);

		return filter;
	}

	public static BloomFilter fromFile(File f) throws IOException {
		return readFromAvro(FileUtils.openInputStream(f));
	}

	public static BloomFilter fromPath(Configuration config, Path path) throws IOException {
		FileSystem hdfs = path.getFileSystem(config);

		return readFromAvro(hdfs.open(path));
	}

	public static void main(String... args) throws Exception {
		Configuration config = new Configuration();
		FileSystem hdfs = FileSystem.get(config);

		Path destFile = new Path(args[0]);

		InputStream is = hdfs.open(destFile);
		System.out.println(readFromAvro(is));
	}
}
```

```
输出：
{86,285,292,305,315...}
```

> `BloomFilterDumper` 只需要解析 Avro 文件中的 BloomFilter，然后调用 `toString()` 方法，这个方法紧接着会调用 **`BitSet.toString()`**，最后**输出每个 "on" 位的偏移量**。

##### 技术点 56 使用 Bloom filter 进行 semi-join

**动机**：semi-join 使用 **`HashMap` 缓存更小的数据集**。**如果你不关心被缓存的数据内容，而只是关心执行合并操作的数据是否存在（或是否不存在）于其他数据集中**，那么**可以在 semi-join 中用 Bloom filter 替代 HashMap**。

**问题**：需要在 MapReduce 中执行**高效的 semi-join**。
**解决方案**：使用 **mapper 从分布式缓存中加载 Bloom filter**，然后通过**执行成员查询过滤 MapReduce 数据源**，以确定哪些数据源记录应该被传送给 reducer 去执行 semi-join。

> [!info] 建议复习原书图表：Bloom filter semi-join 架构图（第 7 章 7.2）
> `分布式缓存 BloomFilter --从分布式缓存中读取--> Map task 内的 BloomFilter --↑通过过滤器来确定用户成员资格--> Map function --Filtered users--> Reducers`
> 核心结论：**Bloom filter 放在分布式缓存里当"过滤器"用，map 端一条一条做 `membershipTest`，过不了的直接丢掉**——这样进入 shuffle 的数据量被大幅削减。

> [!note] 前提
> 这个技术的关键点是在**一个合理大小的数据集**中创建 Bloom filter。例如：为**某个年龄段的所有用户**创建 Bloom filter，希望这些用户信息与他们的 **tweets** 信息合并（合并后是更大的数据集）。**在 mapper 中过滤数据，然后 MapReduce 中的合并操作运行在一个较小的数据集上**。

**代码**

```java
public class BloomJoin {
	public static void main(String... args) throws Exception {
		runJob(args[0], new Path(args[1]), new Path(args[2]));
	}

	public static void runJob(String inputPath, Path outputPath, Path bloomFilterPath) throws Exception {

		Configuration conf = new Configuration();
		// 将上一个技术点创建的Bloom Filter文件添加到分布式缓冲中
		DistributedCache.addCacheFile(bloomFilterPath.toUri(), conf);

		Job job = new Job(conf);

		job.setJarByClass(BloomJoin.class);
		job.setMapperClass(Map.class);

		job.setInputFormatClass(KeyValueTextInputFormat.class);

		job.setNumReduceTasks(0);

		outputPath.getFileSystem(conf).delete(outputPath, true);

		FileInputFormat.setInputPaths(job, inputPath);
		FileOutputFormat.setOutputPath(job, outputPath);

		job.waitForCompletion(true);
	}

	public static class Map extends Mapper<Text, Text, Text, Text> {
		BloomFilter filter;

		@Override
		protected void setup(Context context) throws IOException, InterruptedException {
			// 获取分布式缓存中的文件列表
			Path[] files = DistributedCache.getLocalCacheFiles(context.getConfiguration());
			// 从第一个文件中提取Bloom Filter(假设分布式缓存中只包含一个文件)
			filter = BloomFilterDumper.fromFile(new File(files[0].toString()));

			System.out.println("Filter = " + filter);
		}

		@Override
		protected void map(Text key, Text value, Context context) throws IOException, InterruptedException {
			System.out.println("K[" + key + "]");
			// 检查用户(key)是否是Bloom Filter成员之一，如果是，就将其输出到reducer中
			if (filter.membershipTest(new Key(key.toString().getBytes()))) {
				context.write(key, value);
			}
		}
	}

}
```

**运行**

```bash
$ hadoop fs -put user-tweets.txt          # 将tweets信息复制到HDFS
$ bin/run.sh ...BloomJoin user-ages.txt, user-tweents, output2   part-00000.avro
# 两个被合并的数据集：用户年龄 和 用户tweets；part-00000.avro 是之前创建的BloomFilter文件
$ hadoop fs -cat output2/part* | awk '{print $1}' | sort | uniq
alison
joe
marie
```

> 查看结果，**只包含了 BloomFilter 中出现的用户 joe、alison 和 marie**。

> [!warning] 语料笔误与语义提醒
> 1. 运行命令里的 `user-tweents`、`user-tweents.txt`、`twteets`、结果说明里的 `maire` 均为**拼写错误**（应为 `user-tweets` / `tweets` / `marie`）。
> 2. **Bloom filter 有假阳性**，所以结果里**可能混入少量本不该出现的用户**（本例没有，但语义上无法保证）。**如果业务要求精确，就不能用 Bloom filter 替代 HashMap**——这正是"你是否关心被缓存数据的内容"这个前提的含义。

> [!question] 第 7 章自测
> 1. 迭代式图算法的统一套路是什么？为什么 map 必须原样输出一遍原始图？
> 2. 最短路径：怎么区分"原始节点"和"传播来的距离节点"？无穷大用什么表示？距离和路径怎么通过计数器传出来？
> 3. 为什么 `fromMR` 必须用 `splitPreserveAllTokens` 而不是 `split`？
> 4. FoF 的 `TextPair` 为什么要把两个名字按字典序排序后拼接？值 1 和值 2 分别代表什么？reduce 为什么见到 1 就丢弃整对？
> 5. FoF 第二个作业为什么要"输出两半关系"？Top-N 是在哪里截断的？
> 6. FoF 的 `PersonComparator` 排序方向是升序还是降序？和 `compareTo` 一致吗？
> 7. PageRank 的新值公式？damping factor 是多少？初始 seed 值怎么算？
> 8. PageRank 的收敛度为什么要乘 1000？driver 端怎么算回真实收敛值？阈值是多少？
> 9. 为什么 C 的 PageRank 高于 B？
> 10. Bloom filter 的两条判定性质？为什么用 k 个哈希函数？
> 11. Hadoop 内置 BloomFilter 的包名和四个主要方法？为什么在 `close()` 里输出而不是 `map()` 里？
> 12. mapper 和 reducer 的 BloomFilter 构造参数为什么要一致？
> 13. 用 Bloom filter 替代 HashMap 做 semi-join 的前提是什么？有什么风险？

---

## 第 11 章 Pig 流管道

> [!abstract] 本章主线
> **Pig 是一个高级语言平台**，拥有丰富的分析能力，使得**可以很容易运用 [[MapReduce]] 的能力**。它使用自己的 **Pig Latin** 建模和操作数据，通过 **UDF** 扩展；在加载、处理和存储数据需要细粒度控制时，允许用户用 **Java** 处理。**外部程序（shell 脚本、二进制文件、其他编程语言）都可以与 Pig 交互。**

### 11.1 Pig 基础

#### 11.1.1 安装

1. **解压 `pig-0.12.1.tar.gz`，并配置环境变量即可**。
2. **测试安装**（Grunt shell 里的四步验证）：

```
grunt> copyFromLocal /etc/passwd /tmp/passwd        // 将本地文件passwd拷贝至hdfs的/tmp目录下
grunt> A = load '/tmp/passwd' using PigStorage(':');
grunt> B = foreach A generate $0 as id;
grunt> DUMP B;                                      // 执行转换后的MapReduce作业
```

> 输出每个用户。注意：**`DUMP` 会真正触发 MapReduce 作业的执行**（Pig 是延迟执行的）。

#### 11.1.2 架构

```
            Client  machine
|-----------------------------|
|            Shell       pig  |
|            PigLatin         |
|            Execution engine |
|-----------------------------|
      ↓                    ↓
      ↓                    ↓
  MapReduce              HDFS
```

> [!note] 核心考点
> Pig 包括：**允许执行交互命令的 Shell**、**PigLatin**、**自身的数据流语言**和**它的执行引擎**——**执行引擎将 PigLatin 转换为 MapReduce 执行计划并执行**。
> 两个落地点：**MapReduce（计算）** 与 **HDFS（存储）**。

#### 11.1.3 PigLatin

- **PigLatin 语言用来模拟 Pig 中的数据流**。
- 它有**许多函数和操作**用于支持 **Hive 中的关系型 SQL 结构**，如**合并、分组和排序**。

#### 11.1.4 数据类型

PigLatin 中包含**少量的标量、数组和复合数据类型**：

| 类别 | 具体类型 |
|---|---|
| **标量** | 整数、浮点数、双精度数 |
| **数组类型** | 字符串、字节数组 |
| **复合类型** | **元组**（有序字段列表）、**bag**（无序的元组集合）、**映射**（键/值对集合） |

**三条重要约定（必背）**：

1. **Pig 中交替使用 `relation` 和 `bag` 类型**——**relation 是 bag 或一组元组集合的代名词**。
2. Pig 中的**元组由一个有序的字段列表组成**，字段可以是**明确的类型**或**未定义类型**。
3. **默认情况下，Pig 把所有字段作为字节数组**，除非通过函数或用户指定每个字段的类型。

#### 11.1.5 操作符和函数

- **操作符**是用于**装载、操作和存储数据的语言结构**，大致分为**关系、算数**等类别。**Pig 的关系型操作符的执行动作与关系型数据库的 SQL 结构类似**。
- 在特定的操作符中能引用可被调用的 **Pig 函数**。Pig 有许多内置函数，还允许用户定义自己的 **UDF**。

**Pig 有 4 种（UDF）类型，每种类型对应一个特定的操作符（必背表格）**：

| 类型 | 配合的操作符 | 职责 | 必须实现的抽象类 |
|---|---|---|---|
| **① Load 函数** | `LOAD` | 将 **HDFS 或其他数据源解组成 Pig 元组**形式 | `org.apache.pig.LoadFunc` |
| **② Evaluation 函数** | `FOREACH` | 操作数据并产生修改后的输出。实例包含**数学函数、字符串函数、bag/tuple 函数** | `org.apache.pig.EvalFunc` |
| **③ Filter 函数** | `FILTER` | 过滤输入数据，生成一个**输出关系**（输入数据的子集）。**其中只有一个内置过滤函数 `IsEmpty`**（过滤掉不包含任何字段的 bag 或 map 元组） | `org.apache.pig.FilterFunc` |
| **④ Store 函数** | `STORE` | 存储不同格式的 Pig 元组数据到 **HDFS 或外部数据源** | `org.apache.pig.StoreFunc` |

#### 11.1.6 交互式和非交互式 Pig

**① 交互式 Pig shell（称为 Grunt）**：

```bash
$ pig
grunt> logs = LOAD 'log.txt';
grunt> DUMP logs;
..
```

**② 非交互式：执行包含 PigLatin 的脚本**

```bash
$ cat pig-script.pig
logs = LOAD 'log.txt'
DUMP logs;
$ pig -f pig-script.pig
```

**③ 另一个非交互式特征：`-e` 选项**（提供一个 Pig 命令作为参数）

```bash
$ pig -d ERROR -e "logs=LOAD 'log.txt'"; DUMP logs;"
# -d ERROR 关闭详细记录，只显示错误输出
```

> [!warning] 引号用法可疑
> 上面 `-e` 示例的引号位置（`"logs=LOAD 'log.txt'"; DUMP logs;"`）**分号在引号内、引号提前闭合**，按 shell 语义会被切成两条命令。**原文如此，如实标注**；正确写法应为 `pig -d ERROR -e "logs=LOAD 'log.txt'; DUMP logs;"`。

### 11.2 使用 Pig 在日志数据中发现恶意行为者

> [!info] 建议复习原书图表：Pig 管道图（第 11 章 11.2）
> `Logs` → `Load --> Filter --> Group --> Geolocate --> Streaming --> Joining --> Sort --> Store` → `Results`；其中 `Geolocate` 挂 **Distributed cache: Geolocate data file**，`Streaming` 挂 **Distributed cache: Python script**。
> 核心结论：**Pig 管道的两个"外挂点"是分布式缓存**——**Geolocate 用 UDF 读地理库、Streaming 用 Python 脚本做流式处理**。这正是章首所说"外部程序都可以与 Pig 交互"的落地。

#### 11.2.1 加载数据

- 为了处理 Pig 中的数据，**首先需要使用 Pig 的 `LOAD` 函数从数据源加载数据**。
- **当 Pig 加载器中不存在你需要的数据格式时**，或需要提供功能更强大的加载器（如**提供 schema 详细信息和自定义解析功能**），就需要**编写自定义的 Pig 加载器**。
- **如果将 schema 详细信息加入到加载器中，那么使用该加载器的用户将不用每次都定义 schema**。

##### 技术点 67 加载 Apache 日志文件

**问题**：日志加载器 **PiggyBank**（用户提交的 UDF 库）通过 `CommonLogLoader` 加载 Apache 的 Common Log format，但它：
- **不能进行解析**；
- **不可以定义 schema 信息**；
- **比一般的表达式运行慢**。

**解决方案**：**自定义加载器**。

**自定义加载器要做的四件事**：

1. 为了快速解析，**提供简单的字符串标记**；
2. **公开 Pig schema 给日志元组**——这意味着用户不需要定义字段名和字段类型；
3. **非规范化某些字段**，以有利于后续处理；
4. **将 Apache 中的空字符串标识符 `-` 替换为 NULL**。

**`LoadFunc` 抽象类（必背四个方法）**

```
        <<abstract>>
          LoadFunc
abstract void setLoacation(String location, Job job)              // 使加载器知道输入数据的位置
abstract InputFormat getInputFormat()                             // 检索用于读取输入数据的MapReduce InputFormat
abstract void prepareToRead(RecordReader reader, PigSplit split)  // 在调用getNext()之前调用该函数
// Implementor应该从RecordReader中获取下一个记录，然后它映射到Pig元组中，并返回该元组。
// 如果RecordReader没有可获取的记录就返回NULL值
abstract Tuple getNext()
```

> [!note] 核心考点：`LoadFunc` 与 `InputFormat` 的分工
> **`InputFormat` 用于读取数据，`LoadFunc` 用于将 InputFormat 的键/值格式转换成 Pig 元组格式。**
> Pig 提供了扩展 `LoadFunc` 的 **`FileInputLoadFunc`** 类，**大多数 Pig LoadFunc 是基于文件的**（包括你自己写的）。

> [!warning] 原文笔误
> 语料中方法名写作 **`setLoacation`**（应为 `setLocation`）与 **`Implemetor`**（应为 `Implementor`）。

**Step 1：`CommonLogEntry`（Writable 值类）**

```java
public class CommonLogEntry implements Writable {
  private String remoteAddress;
  private String remoteLogname;
  private String userId;
  private String time;
  private String requestLine;
  private Long statusCode;
  private Long objSize;
  private String method;
  private String resource;
  private String protocol;
  private Long epoch;

  @Override
  public void write(DataOutput out) throws IOException {
    WritableUtils.writeString(out, remoteAddress);
    WritableUtils.writeString(out, remoteLogname);
    WritableUtils.writeString(out, userId);
    WritableUtils.writeString(out, time);
    WritableUtils.writeString(out, requestLine);
    writeLong(out, statusCode);
    writeLong(out, objSize);
    WritableUtils.writeString(out, method);
    WritableUtils.writeString(out, resource);
    WritableUtils.writeString(out, protocol);
    writeLong(out, epoch);
  }

  @Override
  public void readFields(DataInput in) throws IOException {
    remoteAddress = WritableUtils.readString(in);
    remoteLogname = WritableUtils.readString(in);
    userId = WritableUtils.readString(in);
    time = WritableUtils.readString(in);
    requestLine = WritableUtils.readString(in);
    statusCode = readLong(in);
    objSize = readLong(in);
    method = WritableUtils.readString(in);
    resource = WritableUtils.readString(in);
    protocol = WritableUtils.readString(in);
    epoch = readLong(in);
  }
  // getter & setter
}
```

**Step 2：`ApacheCommonLogReader`（行 → 对象的解析器）**

```java
public class ApacheCommonLogReader {
	private final ApacheCommonLogParser parser = new ApacheCommonLogParser();
	private final SimpleDateFormat sdf = new SimpleDateFormat("dd/MMM/yyyy:hh:mm:ss Z");

	public CommonLogEntry decodeLine(Text line) throws IOException {
		if (line == null) {
			return null;
		}
		return decodeLine(line.toString());
	}

	public CommonLogEntry decodeLine(String line) throws IOException {
		CommonLogEntry e = new CommonLogEntry();

		String parts[] = parser.parseLine(line);

		if (parts == null || parts.length != 8) {
			return null;
		}

		e.setRemoteAddress(getAsString(parts[0]));
		e.setRemoteLogname(getAsString(parts[1]));
		e.setUserId(getAsString(parts[2]));
		e.setTime(getAsString(parts[3] + " " + parts[4]));
		e.setRequestLine(getAsString(parts[5]));
		e.setStatusCode(getAsLong(parts[6]));
		e.setObjSize(getAsLong(parts[7]));

		if (e.getRequestLine() != null) {
			String[] requestParts = e.getRequestLine().split(" ");
			e.setMethod(requestParts[0]);
			e.setResource(requestParts[1]);
			e.setProtocol(requestParts[2]);
		}

		// epoch
		String trimmedDate = e.getTime().substring(1, e.getTime().length() - 1);

		try {
			e.setEpoch(sdf.parse(trimmedDate).getTime());
		} catch (java.text.ParseException e1) {
		}
		return e;
	}

	public static boolean isNull(String part) {
		return StringUtils.isEmpty(part) || "-".equals(part);
	}

	public static String getAsString(String part) {
		if (isNull(part)) {
			return null;
		}
		return part;
	}

	public static Long getAsLong(String part) {
		if (isNull(part)) {
			return null;
		}
		return Long.valueOf(part);
	}

}
```

> [!note] 三个设计点
> 1. **行数不等于 8 就返回 null**（`parts.length != 8`）→ 坏行被静默跳过。
> 2. **`-` → null**：`isNull(part)` 把空串和 `-` 都判为 null，实现了"将 Apache 中的空字符串标识符 `-` 代替为 NULL"。
> 3. **非规范化**：`requestLine`（如 `GET /foo HTTP/1.1`）被**拆成 method / resource / protocol 三个字段**，并额外**解析出 `epoch`（时间戳）**——这正是"非规范化某些字段，以有利于后续处理"。

**Step 3：`CommonLogInputFormat` + `CommonLogRecordReader`**

```java
public class CommonLogInputFormat extends FileInputFormat<LongWritable, CommonLogEntry> {

	@Override
	public RecordReader<LongWritable, CommonLogEntry> createRecordReader(InputSplit split, TaskAttemptContext context) {
		return new CommonLogRecordReader();
	}

	@Override
	protected boolean isSplitable(JobContext context, Path file) {
		CompressionCodec codec = new CompressionCodecFactory(HadoopCompat.getConfiguration(context)).getCodec(file);
		return codec == null;
	}

	public static class CommonLogRecordReader extends RecordReader<LongWritable, CommonLogEntry> {

		private LineRecordReader reader = new LineRecordReader();
		private ApacheCommonLogReader logReader = new ApacheCommonLogReader();

		private CommonLogEntry value_ = new CommonLogEntry();

		@Override
		public void initialize(InputSplit split, TaskAttemptContext context) throws IOException, InterruptedException {
			reader.initialize(split, context);
		}

		@Override
		public synchronized void close() throws IOException {
			reader.close();
		}

		@Override
		public LongWritable getCurrentKey() throws IOException, InterruptedException {
			return reader.getCurrentKey();
		}

		@Override
		public CommonLogEntry getCurrentValue() throws IOException, InterruptedException {
			return value_;
		}

		@Override
		public float getProgress() throws IOException, InterruptedException {
			return reader.getProgress();
		}

		@Override
		public boolean nextKeyValue() throws IOException, InterruptedException {
			while (reader.nextKeyValue()) {
				if ((value_ = logReader.decodeLine(reader.getCurrentValue())) != null) {
					return true;
				}
			}
			return false;
		}

	}
}
```

> [!note] 与第 3 章 `JsonRecordReader` 完全同构
> **包装 `LineRecordReader` + 在 `nextKeyValue()` 里 while 跳过解析失败的行**——这是"逐行格式自定义 RecordReader"的通用写法（JSON 版见 3.2.2）。

**Step 4：`TypedCommonLogLoader`（LoadFunc + LoadMetadata）**

```java
/*
 * 实现LoadMetadata接口是希望加载器可以指定字段的类型信息，并提供字段名称和相关的类型信息有序列表
 */
public class TypedCommonLogLoader extends FileInputLoadFunc implements LoadMetadata, TypedCommonLogLoaderConstants {
	protected CommonLogInputFormat.CommonLogRecordReader in = null;
	private ArrayList<Object> tuple = null;
	private TupleFactory tupleFactory = TupleFactory.getInstance();

	@Override
	public void setLocation(String location, Job job) throws IOException {
		FileInputFormat.setInputPaths(job, location);
	}

	@Override
	public InputFormat getInputFormat() throws IOException {
		return new CommonLogInputFormat();
	}

	@Override
	public void prepareToRead(@SuppressWarnings("rawtypes") RecordReader reader, PigSplit split) throws IOException {
		in = (CommonLogInputFormat.CommonLogRecordReader) reader;
	}

	@Override
	public Tuple getNext() throws IOException {
		// 使用List设置各个字段
		tuple = new ArrayList<Object>(11);
		for (int i = 0; i < 11; i++) {
			tuple.add(null);
		}
		try {
			// 如果RecordReader读取到input split的末端，则返回NULL，以告知Pig数据源读取完毕
			if (!in.nextKeyValue()) {
				return null;
			}
			setTuple(in.getCurrentValue());
			// TupleFactory是一个可以生成各种形式元组的工厂，包括ArrayList
			return tupleFactory.newTupleNoCopy(tuple);
		} catch (InterruptedException e) {
			int errCode = 6018;
			String errMsg = "Error while reading input";
			throw new ExecException(errMsg, errCode, PigException.REMOTE_ENVIRONMENT, e);
		}
	}

	private void setTuple(CommonLogEntry entry) throws IOException {
		tuple.set(0, entry.getRemoteAddress());
		tuple.set(1, entry.getRemoteLogname());
		tuple.set(2, entry.getUserId());
		tuple.set(3, entry.getTime());
		tuple.set(4, entry.getRequestLine());
		tuple.set(5, entry.getStatusCode());
		tuple.set(6, entry.getObjSize());
		tuple.set(7, entry.getMethod());
		tuple.set(8, entry.getResource());
		tuple.set(9, entry.getProtocol());
		tuple.set(10, entry.getEpoch());
	}


	  @Override
	  public ResourceSchema getSchema(String location, Job job)
	    throws IOException {
	    return new ResourceSchema(new Schema(
	      Arrays.asList(
	        new Schema.FieldSchema(REMOTE_ADDR, DataType.CHARARRAY),
	        new Schema.FieldSchema(REMOTE_LOGNAME, DataType.CHARARRAY),
	        new Schema.FieldSchema(USERID, DataType.CHARARRAY),
	        new Schema.FieldSchema(TIME, DataType.CHARARRAY),
	        new Schema.FieldSchema(REQUEST_LINE, DataType.CHARARRAY),
	        new Schema.FieldSchema(STATUS_CODE, DataType.LONG),
	        new Schema.FieldSchema(OBJ_SIZE, DataType.LONG),
	        new Schema.FieldSchema(METHOD, DataType.CHARARRAY),
	        new Schema.FieldSchema(RESOURCE, DataType.CHARARRAY),
	        new Schema.FieldSchema(PROTOCOL, DataType.CHARARRAY),
	        new Schema.FieldSchema(EPOCH, DataType.LONG)
	      )));
	  }

	@Override
	public ResourceStatistics getStatistics(String location, Job job) throws IOException {
		return null;
	}

	@Override
	public String[] getPartitionKeys(String location, Job job) throws IOException {
		return null;
	}

	@Override
	public void setPartitionFilter(Expression partitionFilter) throws IOException {
	}

}
```

> [!note] 核心考点：`LoadMetadata` 接口的作用
> 只实现 `LoadFunc` 用户还得自己写 schema；**实现 `LoadMetadata.getSchema()` 后，Pig 就能自动知道字段名和类型**——这就是"公开 Pig schema 给日志元组，用户不需要定义字段名和字段类型"的实现方式。
> 11 个字段的类型分布：**8 个 `CHARARRAY` + 3 个 `LONG`**（`statusCode`、`objSize`、`epoch`）。

**运行**

```bash
$ hadoop fs -put apachelog.txt apachelog.txt
$ pig
grunt> REGISTER target/hadoop-book-1.0.0-SNAPSHOT-jar-with.jar    # 注册包含Pig的jar包
grunt> DEFINE LogLoader com.manning.hip.ch11.TypedCommonLogLoader();  # 指定别名
grunt> logs = LOAD 'apachelog.txt' USNING LogLoader;
grunt> describe logs;
logs: {remoteAddr: chararray,remoteLogname: chararray,userid: chararray,time: chararray,
requestLine: chararray,statusCode: long,objSize: long,method: chararray,resource: chararray,
protocol: chararray,epoch: long}
grunt> dump logs;
```

> 这样就已经加载了被自定义的 `LoadFunc` 定义的字段名和类型。

> [!warning] 原文笔误（两处）
> 1. `LOAD 'apachelog.txt' **USNING** LogLoader;` → 应为 **`USING`**。
> 2. `describe` 输出的第一个字段写作 **`remoteAddr`**，而 `getSchema()` 常量 `REMOTE_ADDR` 在 11.2.2 的投影语句里被写成 **`remoteAddre`**——**同一字段两处拼写不一致**，标注。

#### 11.2.2 过滤和投影

**定义**：**过滤器**提供了一种机制将数据**缩减成元组的一个子集**；**投影**是**减少正在处理的字段的数量**。

##### 技术点 68 通过投影和过滤减少数据处理量

**问题**：如何删除元组关系。
**解决方案**：
- 用 **`FOREACH` 操作符投影**减少需要处理的数据；
- 用 **`FILTER` 操作符**删除不需要的记录；
- 或**编写自己的 UDF** 来执行自定义过滤。

**① 投影**

> 场景：寻找**恶意的用户活动**，即找到那些**在你的 web 服务器上搜索不存在的 URL 的代理**。所以只需要保留**用户的 IP 地址、HTTP 响应代码和数据源**。

```pig
projected_logs = FOREACH logs GENERATE remoteAddre, statusCode, resource;
```

**② 过滤**

> 目标：**删除组织内部生成的日志条目**，并**只保留有关 404 HTTP 响应代码的日志条目**。假设所有内部 IP 地址是私有的。
> **Pig 支持正则表达式**，对于 **20 位的私有 IP 地址（`172.16.0.0` ~ `172.31.255.255`）**：

```pig
filtered_logs = FILTER projected_logs BY(NOT (remoteAddr MATCHES '10\\..*' OR remoteAddr MATCHES '192\\.168\\..*'
OR remoteAddr MATCHES '(172\\.1[6-9]\\..*')|(172\\.2[0-9]\\..*)|(172\\.3[0-1]\\..*)')) AND statusCode >= 400;
```

> [!warning] 两个问题（标注）
> 1. 正文说"**只保留有关 404**"，但代码写的是 **`statusCode >= 400`**（所有 4xx/5xx），**正文与代码不一致**。
> 2. 上面这条正则的**括号配对可疑**：`'(172\\.1[6-9]\\..*')` 的右括号在引号**内**，而 `|(172\\.2[0-9]\\..*)|(172\\.3[0-1]\\..*)` 的竖线在引号**外**——按 Pig Latin 语义会被解析成多次 `OR` 的字符串字面量。**原文如此，照抄时务必重写这条正则。**

**③ 用 UDF 做更复杂的过滤**

> 需要编写一个**扩展了 Pig `FilterFunc` 的自定义 Java UDF**。**UDF 将接收每个元组，你需要返回一个布尔值**，表示元组是否存在于结果关系中。

```java
public class Range<T extends Comparable> {

  private T from = null;
  private T to = null;

  public Range(T start, T end) {
    this.from = start;
    this.to = end;
  }

  public boolean contains(T value) {
    return
        from.compareTo(value) <= 0 &&
            to.compareTo(value) >= 0;
  }
}
```

```java
public class IsPrivateIP extends FilterFunc {

	protected List<Range<Long>> ipRanges;

	// 你的UDF构造器创建和填充一个私有IP范围的列表
	public IsPrivateIP() {
		ipRanges = new ArrayList<Range<Long>>();
		ipRanges.add(getRange("10.0.0.0", "10.255.255.255"));
		ipRanges.add(getRange("172.16.0.0", "172.31.255.255"));
		ipRanges.add(getRange("192.168.0.0", "192.168.255.255"));
	}

	// 这个方法用于指定UDF的预期输入类型，希望输入的是字符串
	@Override
	public List<FuncSpec> getArgToFuncMapping() throws FrontendException {
		List<FuncSpec> funcList = new ArrayList<FuncSpec>();
		funcList.add(new FuncSpec(this.getClass().getName(), new Schema(new Schema.FieldSchema(null, DataType.CHARARRAY))));

		return funcList;
	}

	/*
		每个元组都调用这个方法，这个方法返回一个Boolean值，以表示
		UDF代表的条件是否是真的。将IP地址转换成数字形式，然后讲它
		与IP范围进行比较
	*/
	@Override
	public Boolean exec(Tuple t) throws IOException {
		if (t == null || t.size() == 0)
			return false;

		String address = extractFieldAsString(t, 0);
		return address != null && matchesIp(ipToInt(address));
	}

	public static Range<Long> getRange(String startIp, String endIp) {
		return new Range<Long>(ipToInt(startIp), ipToInt(endIp));
	}

	public boolean matchesIp(long ip) {
		for (Range<Long> range : ipRanges) {
			if (range.contains(ip)) {
				return true;
			}
		}
		return false;
	}

	public String extractFieldAsString(Tuple t, int field) {
		String query;
		try {
			query = (String) t.get(field);
			if (query == null)
				return null;
			query = query.trim();
		} catch (Exception e) {
			System.err.println("PrivateIPFilter: failed to process input; error - " + e.getMessage());
			return null;
		}

		if (query.equals("")) {
			return null;
		}
		return query;
	}

	public static long ipToInt(String addr) {
		String[] octets = StringUtils.split(addr, ".");
		long ip = 0;
		for (String octet : octets) {
			ip = (ip << 8) + Integer.valueOf(octet);
		}
		return ip;
	}

}
```

> [!note] 核心考点：为什么把 IP 转成长整型再比较
> `ipToInt`：**`ip = (ip << 8) + Integer.valueOf(octet)`**，把点分十进制压成一个 `long`。
> **好处：IP 是否落在某个区间变成普通的整数区间比较**（`Range.contains` 用 `compareTo`），**比正则快得多**。这正呼应 6.4.5"避免在 MapReduce 中使用正则表达式"的建议。

**调用自定义过滤函数**（注册 JAR → 定义别名 → 与 `FILTER` 结合）：

```pig
REGISTER target/hadoop-book-1.0.0-SNAPSHOT-jar-with.jar    -- 注册包含Pig的jar包
DEFINE LogLoader com.manning.hip.ch11.TypedCommonLogLoader();
DEFINE IsPrivateIP com.manning.hip.ch11.IsPrivateIP();

logs = LOAD 'apachelog.txt' USING LogLoader;
filtered_logs = FILTER logs BY NOT IsPrivateIP(remoteAddr);
DUMP filtered_logs;
```

**④ 过滤器另一个常用功能：去除含 NULL 值的元组**

```pig
A = FILTER logs by userid is not null;   -- 删除所有没有用户ID的日志元组
```

> [!warning] 语料截断
> 本章语料在 **11.2.2 结束**（最后一行"删除私有IP地址"），**11.2.3 及之后的小节（Geolocate / Streaming / Join / Sort / Store 等对应小节）原文未提供**，此处不补写。

> [!question] 第 11 章自测
> 1. Pig 的架构由哪几部分组成？执行引擎做什么？
> 2. Pig 的三种数据类别？默认字段类型是什么？relation 和 bag 的关系？
> 3. Pig 的 4 种 UDF 类型分别配合哪个操作符、实现哪个抽象类？内置 Filter 函数有哪几个？
> 4. 交互式 / 非交互式分别怎么跑？`-d ERROR` 和 `-e` 是什么？
> 5. `LoadFunc` 的四个抽象方法？`LoadFunc` 与 `InputFormat` 的分工？
> 6. 自定义 Apache 日志加载器做了哪四件事？`getSchema()` 属于哪个接口？11 个字段里哪些是 LONG？
> 7. `ApacheCommonLogReader` 怎么把 `-` 变成 NULL？怎么非规范化 requestLine？
> 8. `FOREACH` 和 `FILTER` 分别对应什么操作？
> 9. `IsPrivateIP` 为什么要把 IP 转 long？

---

## 第 12 章 Crunch 及相关技术

> [!abstract] 本章主线
> **Crunch 是一个 Java 库**，用于**简化 [[MapReduce]] 作业的编写和执行**。它跟 **Pig 很像，但区别是：Pig 是一个基于管道的框架，而 Crunch 是一个 Java 库，提供比 Pig 更高级的灵活性**。两个亮点：**① 允许不使用 MapReduce 结构的情况下，用 Java 对 MapReduce 管道建模；② 不像 Pig 和 Hive 那样在编写 UDF 时强制使用自带数据类型**。章末顺带介绍同类框架 **Cascading**（元组 / 管道 / 水龙头模型）。

### 12.1 什么是 Crunch

#### 12.1.1 背景和概念

1. **Crunch 是基于 FlumeJava 实现的**，它是一个**基于 MapReduce 的数据管道库**。**FlumeJava 也是一个 Java 库，通过一种抽象的 MapReduce API 简化了 MapReduce 管道的创建**。
2. **Crunch 包含三个核心概念**：

| ① | **一个数据集合** | 数据**或者从某个数据源（如 **HDFS**）加载，或从 Crunch 操作派生** |
|---|---|---|
| ② | **一个类型映射系统** | 使**存储在 HDFS（或任何其他数据存储）的数据映射成为 Crunch 中使用的类型** |
| ③ | **一些操纵数据集的操作** | 在 Crunch 中**表示为一系列 MapReduce 作业** |

> [!note] 扩展性
> Crunch **内置了很多聚合和合并函数**，并且**是可扩展的**——可以**在 Crunch 管道中编写并构建一个可重用的自定义函数库**。

#### 12.1.2 基本原理

##### ① 数据管道

- **Crunch 管道由 `Pipeline` 接口和 `MRPipeline` 实现类组成**。

```java
                        <<interface>>
                            Pipeline
public abstract <T> PCollection<T> read(Source<T> paramSource);          // 将数据源读入集合类
public abstract <K, V> PTable<K, V> read(TableSource<K, V> paramTableSource);
public abstract PCollection<String> readTextFile(String paramString);

public abstract void write(PCollection<?> paramPCollection, Target paramTarget); // 将集合类写入某个目标(数据接收器)
public abstract <T> void writeTextFile(PCollection<T> paramPCollection, String paramString);
// 信号通知管道开始执行
void run();
void done();
                                ↑
                                ↑
                            <<concrete>>
                        MRPipeline <---------------- A MapReduce-specific pipeline
```

> [!abstract] 管道的定义（必背）
> **Pipeline 包含一些读写集合类的方法**；这些集合类**提供在其内容上执行操作并产生新结果集合类的方法**。因此管道包含以下定义：
> **① 一个或多个输入集合**；**② 在输入集合和中间集合上的一组操作**；**③ 将这些集合写入数据接收器的操作**。
> **所有的管道操作都会延迟到 `run()` 或 `done()` 被调用时才执行**——这时 **Crunch 将管道转换成一个或多个 MapReduce 作业并启动执行**。

##### ② 集合

- **在 Crunch 中，集合接口表示一组分散的元素**。集合有两种创建方式：**① 调用 `Pipeline` 的 `read` 方法；② 在其他集合类型上执行某种操作**。
- **Crunch 中有三种集合类型**：

```
分布式、无序的集合类型 S -------------> PCollection<S>   （原文此处写作 PSCollection<S>，疑为笔误）
                                            ↑
                                            ↑
                    |-----------------------------------------|
                    |                                         |
              <<interface>>                             <<interface>>
              PTable<K,V>                                PGroupedTable<K,V>
    分布式、无序的映射类型，                        分布式、有序的映射类型，
    其键类型为K，值为V                              其键类型为K，值为V
```

- **`PGroupedTable` 是一种特殊的集合，源自对 `PTable` 调用 `groupByKey`**，该操作**使得在 reduce 阶段执行分组**。
- **集合类中的操作在 map 或 reduce 阶段执行**：

| 接口 | 方法 | 含义 |
|---|---|---|
| `PCollection<S>` | `PCollection<S> union(PCollection<S>... collections)` | **将多个集合合并成单个集合** |
| `PCollection<S>` | `PCollection<T> parallelDo(DoFn<S,T> doFn, PType<T> type)` | **在该集合上执行一个无名操作** |
| `PCollection<S>` | `PCollection<T> parallelDo(String name, DoFn<S,T> doFn, PType<T> type)` | **在该集合上执行一个有名的操作** |
| `PCollection<S>` | `PTable<K,V> parallelDo(DoFn<S,Pair<K,V>> doFn, PTableType<K,V> type)` | **执行特定操作，产生一个多映射集合类** |
| `PCollection<S>` | `PCollection<S> write(Target target)` | **将该集合类写入数据接收器** |
| `PTable<K,V>` | `PTable<K,V> union(PTable<K,V> table)` | **将多个表合并** |
| `PTable<K,V>` | `PGroupedTable<K,V> groupByKey()` / `groupByKey(int)` / `groupByKey(GroupingOptions)` | **按关键字分组，在 MapReduce 中通过 reduce 阶段实现**（`int` 参数指定 reducer 数） |
| `PTable<K,V>` | `PTable<K,V> write(Target target)` | **将表写入数据接收器** |
| `PGroupedTable<K,V>` | `PTable<K,V> combineValues(CombineFn<K,V> fn)` | **将每个组中的所有值合并为单个值** |
| `PGroupedTable<K,V>` | `PTable<K,V> ungroup()` | **将组转换回多映射** |

> [!tip] `groupByKey` 是「有没有 reduce」的开关
> 见 12.1.3 的分词示例：**管道中没有用 `groupByKey`，也就是说这是一个 map-only 作业**（**`groupByKey` 触发管道中的 reduce 阶段**）。

##### ③ 数据函数

- **通过使用集合接口中的 `parallelDo` 方法，可以在集合上使用函数**。**所有 `parallelDo` 方法都有一个 `DoFn` 实现，它用 MapReduce 方式执行真正的集合操作**。

```java
DoFn实现中的所有成员都必须序列化，因为Crunch将函数实例
序列化到分布式缓存，然后在map和reduce阶段执行时将它们
反序列化                        ↓
                                ↓
                <<abstract>>    ↓
        DoFn<S, T> implements Serializable
void configure(Configuration conf)  ---> 客户端用于设置作业运行的配置
void initialize()                   ---> MapReduce在process方法之前调用
abstract void process(S input, Emitter<T> emitter) ---> MapReduce输入集合中的每个元素都调用一次
void cleanup(Emitter<T> emitter)    ---> MapReduce当所有集合元素都执行完process方法后，调用这个函数
```

> [!warning] 序列化红线（高频坑）
> **`DoFn` 实现中的所有成员都必须序列化**，因为 **Crunch 将函数实例序列化到分布式缓存**（**DistributedCache**），然后**在 map 和 reduce 阶段执行时反序列化**。
> 对**不可序列化的成员**（如 `ApacheCommonLogReader`、`Logger`）的**标准解法是声明为 `transient`，并在 `initialize()` 中初始化**——见 12.2 的 `PopularLinks`。

##### ④ 类型和序列化

- **`PCollection` 接口中的 `parallelDo` 方法根据返回结果是 `PCollection` 还是 `PTable`，输入参数将是 `PType` 或 `PTableType` 类型**。Crunch **通过这些接口将管道使用的数据类型和 HDFS 读写数据使用的序列化格式进行映射**。
- **`PType` 表示如何将类型 T 转换为 HDFS 输入和输出格式**。
- **有两种内置的 `PType` 实现**：**`WritableType`（`PType` 的 Writable 实现）** 与 **`AvroType`（`PType` 的 **Avro** 实现）**。另外还有**包含转换为内置 Java 类型的帮助类 `Writables` 和 `Avros`**。
- **Crunch 支持原始的 Hadoop Writable 类和 Avro 类型的序列化**。

| 帮助类 | 典型用法 | 说明 |
|---|---|---|
| `Writables.strings()` | 输出为 `Text` | **使用 Writable 的 `Text` 类完成序列化** |
| `tf.strings()` / `tf.records(Class)` / `tf.tableOf(k, v)` | 从 `lines.getTypeFamily()` 拿到 `PTypeFamily` 后派生 | **复用输入集合的类型族，避免手写类型** |

#### 12.1.3 简单示例

> [!warning] 原文编号异常
> 语料中本节标题写作 **「13.2 简单示例」**，与所在章节（第 12 章）不符，**疑为原书编号笔误**（应为 12.1.3 / 12.2 一级）。**此处按章节顺序归入 12.1.3，如实标注编号问题**。

##### ① 分词（map-only 示例）

**问题**：有一批文本文件，**每行包含多个单词**，想**对每行进行分词**，并将**每个单词作为单独一行输出**。

```
输入          文本文件
集合类        <<PCollection>>            ↑-----<<PCollection>>
              文本行                     ↑        单词
                 ↓                      ↑          ↓
操作           <<user-defined>>---------↑           ↓
               分词                                 ↓
输出                                           文本文件
```

```java
public class SimpleTokenize {
	public static void main(String[] args) throws IOException {
		Configuration conf = new Configuration();
		Path output = new Path(args[1]);
		output.getFileSystem(conf).delete(output,true);
		/*
		 * MRPipeline代表整个Crunch管道，由多个操作构成。MRPipeline类
		 * 知道如何将整个管道转换成一个或多个MapReduce作业
		 */
		Pipeline pipeline = new MRPipeline(SimpleTokenize.class, conf);
		/*
		 * 需要指定输入数据。在Crunch中输入数据可以表示为任何java类型。
		 * 并需要包含在PCollection或PTable类型中
		 */
		PCollection<String> lines = pipeline.readTextFile(args[0]);
		/*
		 *	①tokenize：管道操作的名字
		 * ②parallelDo方法可以将某个操作注射到Crunch数据管道中
		 */
		PCollection<String> words = lines.parallelDo("tokenize", new DoFn<String, String>() {
			/*
			 * ①输入集合类的每条记录都要调用一次process方法，这里输入集合包含来自输入文件的
			 * 数据行。根据管道的状态情况不同，该方法将在map或reduce端被调用
			 * ②Writables.strings():给出了输出集合类中的值如何被序列化的信息。使用Writable的Text
			 * 类完成序列化
			 */
			@Override
			public void process(String line, org.apache.crunch.Emitter<String> emitter) {
				for (String word : StringUtils.split(line)) {
					emitter.emit(word);
				}
			}
		}, Writables.strings());
		// 指定words集合的位置
		pipeline.writeTextFile(words, args[1]);
		// 开始执行Crunch管道。run和done方法触发MapReduce作业的创建和执行
		pipeline.done();
	}
}
```

> [!note] 核心考点
> ① `new MRPipeline(Class, conf)` 建管道；② `readTextFile` 读成 `PCollection<String>`；③ `parallelDo(名字, DoFn, PType)` 注入操作；④ `writeTextFile` 指定输出；⑤ `pipeline.done()` 才真正触发作业。**管道中没有 `groupBy`，因此是 map-only 作业**。

##### ② 完整 MapReduce 作业：反向索引（InvertedIndex）

**背景**：以第 1 章的反向索引为例实现 Crunch 版本。**输入是一组文本文件，输出是每行包含一个唯一的单词和一组包含这个单词的文件名**。

```java
public class InvertedIndex {
  public static void main(String[] args) throws IOException {
	    Configuration conf = new Configuration();
	    Path output = new Path(args[1]);
	    output.getFileSystem(conf).delete(output, true);
	    
	    Pipeline pipeline = new MRPipeline(InvertedIndex.class, conf);
	    PCollection<String> lines = pipeline.readTextFile(args[0]);
	    
	    /*
	     * 将集合中的行转换为一个多映射，其键为行中的单词，值为
	     * 包含该单词的文件名。 
	     */
	    PTable<String, String> wordDocs = extractWordFileTable(lines);
	    // 为每个单词产生一个唯一的文件集合
	    PTable<String, String> result = uniqueValues(wordDocs);
	    
	    pipeline.writeTextFile(result, args[1]);
	    pipeline.done();
	    
  }
  
  /*
   * 创建一个单词到包含它的文件名的映射。
   */
  public static PTable<String, String> extractWordFileTable(PCollection<String> lines) {
	  // 从lines集合中抽取类型信息
	    PTypeFamily tf = lines.getTypeFamily();
	    // parallelDo采用PTable版本，因为要在结果上执行与表相关的操作
	    return lines.parallelDo(
	        "inverted-index",
	        new DoFn<String, Pair<String, String>>() {
	          String filename;
	          
	          @Override
	          public void setContext(TaskInputOutputContext<?, ?, ?, ?> context) {
	            super.setContext(context);
	            // 抽取input split的文件名，然后缓存起来
	            filename = ((FileSplit)((MapContext) context).getInputSplit()).getPath().getName();
	          }

	          @Override
	          public void process(String line, org.apache.crunch.Emitter<Pair<String, String>> emitter) {
	            for (String word : StringUtils.split(line)) {
	              Pair<String, String> pair = Pair.of(word.toLowerCase(), filename);
	              // 将单词和文件名作为键/值对输出
	              emitter.emit(pair);
	            }
	          } // 指定序列化结果集合的类型信息，类型信息是从最初的lines集合类抽取的
	        }, tf.tableOf(tf.strings(), tf.strings()));
	  }
  
  public static <K> PTable<K, String> uniqueValues(PTable<K, String> collect) {
	    /*
	     * ①使用groupBy方法将集合中的所有键分组，Crunch通过作业中的reduce阶段来完成groupBy
	     * ②当分组中每一个唯一的键调用过process方法后，该键的所有值被串到一个Iterable中。这就是conmbine函数
	     */
	    return collect.groupByKey().combineValues(new CombineFn<K, String>() {

	      @Override
	      public void process(Pair<K, Iterable<String>> input,
	    		  org.apache.crunch.Emitter<Pair<K, String>> emitter) {
	    	 // 创建一个集合存储唯一的文件名
	        Set<String> filenames = new HashSet<String>();

	        for (String filename : input.second()) {
	          filenames.add(filename);
	        }
	        
	        Pair<K, String> pair = Pair.of(input.first(), StringUtils.join(filenames, ","));
	        // 产生输出，其中键为单词，值为所有文件名的连接串
	        emitter.emit(pair);
	      }
	    });
	  }  
}
```

> [!tip] 两个关键技巧
> ① **取当前 split 的文件名**：覆盖 `setContext(TaskInputOutputContext)`，把 `((FileSplit)((MapContext) context).getInputSplit()).getPath().getName()` 缓存到字段——这正是**第 3 章 `XmlInputFormat` / 第 4 章自定义 `InputFormat` 里拿文件名的同类手法**。
> ② **去重靠 `groupByKey().combineValues()`**：`CombineFn.process` 拿到 `(K, Iterable<V>)`，用 `HashSet` 去重后再 `emit`。

> [!warning] 原文笔误
> 注释中 **「这就是 conmbine 函数」** 应为 **combine**；「创建一个单词到包含它的文件名的映射」与代码一致。另 `Pair.of(word.toLowerCase(), filename)` 说明**单词统一转小写**。

### 12.2 发现日志中最热门的 URL

#### 技术点 77 使用 Crunch 进行日志解析和基本分析

**问题**：**通过 Crunch 处理日志**。

**解决方案**：**使用 Crunch**。

**讨论**：编写一个 **Crunch 管道，从 Apache 日志文件中读取数据、抽取资源，然后计算每个唯一 URL 的出现次数**，从而为网站提供简单的基本分析。

> [!info] 建议复习原书图表：第 12 章 12.2 管道图
> `日志文件` → `PCollection<String> 文本行` --解析--> `PCollection<CommonLogEntry> 日志` --抽取过滤器--> `PCollection<String> 资源` --内置计数--> `PTable<String, Long> 资源/计数` → `文本文件`。
> 核心结论：**三段操作里只有最后一段是 Crunch 内置的（`Aggregate.count`），前两段是 `<<user-defined>>` 的 `DoFn`**——**解析**与**抽取+过滤**。

```java
public class CommonLogEntry implements Writable {
  private String remoteAddress;
  private String remoteLogname;
  private String userId;
  private String time;
  private String requestLine;
  private Long statusCode;
  private Long objSize;
  private String method;
  private String resource;
  private String protocol;
  private Long epoch;
  ...
}  

public class PopularLinks {
	public static void main(String[] args) throws IOException {
		Configuration conf = new Configuration();
		Path output = new Path(args[1]);
		output.getFileSystem(conf).delete(output, true);

		Pipeline pipeline = new MRPipeline(PopularLinks.class, conf);
		PCollection<String> lines = pipeline.readTextFile(args[0]);

		// 创建一个CommonLogEntry类
		PCollection<CommonLogEntry> logs = logs(lines);
		// 过滤需要忽略的记录，并从每个日志条目中抽取资源
		PCollection<String> resources = extractFilterResources(logs);
		// 调用内置的Crunch聚集函数，统计集合中的元素个数
		PTable<String, Long> counts = Aggregate.count(resources);
		pipeline.writeTextFile(counts, args[1]);
		pipeline.done();
	}

	public static PCollection<CommonLogEntry> logs(PCollection<String> lines) {
		PTypeFamily tf = lines.getTypeFamily();

		return lines.parallelDo(new DoFn<String, CommonLogEntry>() {
			/*
			 * ①Curnch会序列化所有DoFn实例，所有非临时变量必须实现java.io.Serializable接口
			 * ②如果将该对象声明为transient，这样就不需要序列化它了，即不保存它的状态
			 * 但由于transient，因此不能直接初始化它，需要在initialize()方法 中初始化
			 */
			transient ApacheCommonLogReader logReader;
			transient Logger log;

			@Override
			public void initialize() {
				logReader = new ApacheCommonLogReader();
				log = LoggerFactory.getLogger(CrunchUtils.class);
			}

			@Override
			public void process(String input, Emitter<CommonLogEntry> emitter) {
				try {
					CommonLogEntry log = logReader.decodeLine(input);
					if (log != null) {
						emitter.emit(log);
					} else {
						processingError(input, null);
					}
				} catch (IOException e) {
					/*
					 * 如果某一行解析错误，不需要终止，而是更新计数器将错误信息
					 * 写入日志文件。Crunch并不支持在DoFn中抛出一个已检查的异常，
					 * 但必要时可以抛出一个未检查的i异常，使整个MapReduce作业失败
					 */
					processingError(input, e);
				}
			}

			void processingError(String line, @Nullable Throwable t) {
				super.getCounter(LogCounters.LOG_LINE_ERRORS).increment(1);
				log.error("Hit exception parsing line '" + line + "'", t);
			}
			// 对于复杂类型，可以使用records方法识别类型和序列化细节信息
		}, tf.records(CommonLogEntry.class));
	}
	
	public static PCollection<String> extractFilterResources(PCollection<CommonLogEntry> logs) {
		PTypeFamily tf = logs.getTypeFamily();
		return logs.parallelDo("resource-extract-filter", new DoFn<CommonLogEntry, String>() {
			 @Override
	          public void process(CommonLogEntry input, Emitter<String> emitter) {
				 // 不考虑来自本机的日志
	            if (!"127.0.0.1".equals(input.getRemoteAddress())) {
	              emitter.emit(input.getResource());
	            }
	          }
		}, tf.strings());
	}

}
```

> [!abstract] 三处必背细节
> ① **`transient` + `initialize()`**：`ApacheCommonLogReader`、`Logger` 不可序列化 → 声明 `transient` → 在 `initialize()` 里 new（**注意：`transient` 字段不能直接初始化**）。
> ② **容错策略**：**单行解析错误不终止作业**，而是 **`super.getCounter(LogCounters.LOG_LINE_ERRORS).increment(1)` + `log.error(...)`**。**Crunch 不支持在 `DoFn` 中抛出已检查异常**，但**必要时可抛未检查异常使整个 MapReduce 作业失败**（这是「脏数据 vs 快速失败」的开关）。
> ③ **复杂类型用 `tf.records(Class)`** 识别类型与序列化细节；**字符串用 `tf.strings()`**。

> [!warning] 原文笔误
> 注释中「①Curnch 会序列化」应为 **Crunch**；「可以抛出一个未检查的 i 异常」多出一个 **i** 字。**原文如此，如实标注**。另 `LoggerFactory.getLogger(CrunchUtils.class)` 用的是 `CrunchUtils` 而非当前类，疑为源码遗留。

### 12.3 合并

#### 技术点 78 Crunch 的 repartition join

**问题**：**希望将日志文件中的 IP 地址和另一个包含 IP 及用户信息的数据集合并起来**。

**解决方案**：**尝试用 `Join.join` 方法连接数据库**。

**讨论**：**Crunch 有一个 `Join` 类，提供 reduce 端的 repartition join**（与第 4 章的 repartition join 同族）。

```java
public class JoinLogsAndUsers {
	public static void main(String[] args) throws IOException {
		Configuration conf = new Configuration();
		Path output = new Path(args[2]);
		output.getFileSystem(conf).delete(output, true);

		Pipeline pipeline = new MRPipeline(JoinLogsAndUsers.class, conf);
		// 将日志表示为字符串类型的集合
		PCollection<String> rawLogs = pipeline.readTextFile(args[0]);

		// 将用户信息表示为字符串类型的集合
		PCollection<String> rawUsers = pipeline.readTextFile(args[1]);

		// 将日志字符串转换为表，其key为IP地址，value为CommonLogEntry
		PTable<String, CommonLogEntry> logs = logsAsIpTable(logs(rawLogs));
		// 将用户加载到列表汇总，其key为IP地址，值为用户名
		PTable<String, String> ipsAndUsers = ipsAndUsers(rawUsers);
		// 将日志和用户合并，join第一个参数应该是较小的数据集，这些数据将被缓存以执行合并
		PTable<String, Pair<String, CommonLogEntry>> joined = Join.join(ipsAndUsers, logs);
		// materialize()触发管道执行
		for (Pair<String, Pair<String, CommonLogEntry>> j : joined.materialize()) {
			System.out.println(j.first() + " " + j.second().first());
		}
	}

	public static PTable<String, CommonLogEntry> logsAsIpTable(PCollection<CommonLogEntry> logs) {
		PTypeFamily tf = logs.getTypeFamily();
		return logs.parallelDo("logs-to-ip-table", new DoFn<CommonLogEntry, Pair<String, CommonLogEntry>>() {
			@Override
			public void process(CommonLogEntry input, Emitter<Pair<String, CommonLogEntry>> emitter) {
				emitter.emit(Pair.of(input.getRemoteAddress(), input));
			}
		}, tf.tableOf(tf.strings(), tf.records(CommonLogEntry.class)));
	}

	public static PTable<String, String> ipsAndUsers(PCollection<String> ipUsers) {
		PTypeFamily tf = ipUsers.getTypeFamily();
		return ipUsers.parallelDo("extract-users", new DoFn<String, Pair<String, String>>() {
			@Override
			public void process(String input, Emitter<Pair<String, String>> emitter) {
				// first token is the IP address, and second is the username
				String[] parts = StringUtils.split(input);
				emitter.emit(Pair.of(parts[0], parts[1]));
			}
		}, tf.tableOf(tf.strings(), tf.strings()));
	}

	public static PCollection<CommonLogEntry> logs(PCollection<String> lines) {
		PTypeFamily tf = lines.getTypeFamily();
		return lines.parallelDo(new DoFn<String, CommonLogEntry>() {
			transient ApacheCommonLogReader logReader;
			transient Logger log;

			@Override
			public void initialize() {
				logReader = new ApacheCommonLogReader();
				log = LoggerFactory.getLogger(CrunchUtils.class);
			}

			@Override
			public void process(String input, Emitter<CommonLogEntry> emitter) {
				try {
					CommonLogEntry log = logReader.decodeLine(input);
					if (log != null) {
						emitter.emit(log);
					} else {
						processingError(input, null);
					}
				} catch (IOException e) {
					processingError(input, e);
				}
			}

			void processingError(String line, @Nullable Throwable t) {
				super.getCounter(LogCounters.LOG_LINE_ERRORS).increment(1);
				log.error("Hit exception parsing line '" + line + "'", t);
			}
		}, tf.records(CommonLogEntry.class));
	}
}
```

**运行**：

```bash
hadoop fs -put log-user.txt
hadoop fs -put apachelog.txt
bin/run.sh  ...JoinLogsAndUsers apachelog.txt log-user.txt output
```

> [!note] 核心考点
> ① **join 的两个输入都先转成 `PTable<K, V>`**（key 即 join key：这里是 IP）；② **`Join.join(小表, 大表)`——第一个参数应是较小的数据集，这些数据将被缓存以执行合并**；③ 返回值类型是 **`PTable<K, Pair<V1, V2>>`**，即 `(IP, (用户名, 日志条目))`；④ **`materialize()` 触发管道执行**并把结果拉回客户端（区别于 `pipeline.done()` 的写文件）。

> [!question] 与第 4 章 join 的对照
> 第 4 章的 **repartition join（reduce 端）** 需要手写 `CompositeKey` + 二次排序；**Crunch 把这段样板收敛成一行 `Join.join()`**。三策略（repartition / replicated / semi-join）中，**Crunch 的 `Join` 类提供的是 reduce 端 repartition**。

### 12.4 Cascading

- **Cascading 是一个类似 Crunch 的数据管道框架**。
- **Cascading 将 MapReduce 抽象成一个由元组（tuple）、管道（pipe）和水龙头（tap）组成的逻辑模型**：

| 概念 | 含义 |
|---|---|
| **元组（tuple）** | **表示管道中的数据** |
| **管道（pipe）** | **表示元组上的操作** |
| **水龙头（tap）** | **表示数据来源和数据接收器** |

```java
public class PopularLogResources {
	public static void main(String[] args) {
		String inputPath = args[0];
		String outputPath = args[1];

		/*
		 * TextLine表示一个元组流，其中每个元组代表一个文本行。
		 * 元组包含两个字段：含有标记为offset字段的数据行在文件
		 * 中的字节偏移量，以及包含字段line的数据行内容
		 */
		TextLine input = new TextLine(new Fields("offset", "line"));

		// 定义将元组添加到TextLine的数据源
		Tap logTap = new Hfs(input, inputPath);

		// 定义从日志行中抽取字段名。只想抽取resource字段，所以这里只有一个名为resource的字段		
		Fields apacheFields = new Fields("resource");

		// 正则用于解析日志文件中的数据行
		String apacheRegex = "^([^ ]*) +[^ ]* +[^ ]* +\\[([^]]*)\\] +\\\"([^ ]*) ([^ ]*) [^ ]*\\\" ([^ ]*) ([^ ]*).*$";
		// 对应apacheFields中定义的第4个字段
		int[] allGroups = { 4 };
		// 正则表达式解析器
		RegexParser parser = new RegexParser(apacheFields, apacheRegex, allGroups);
		// 创建一个以Each操作开始的新管道，其中Each是将要应用到输入元组数据流中每个元组的操作符
		Pipe pipeline = new Each("import", new Fields("line"), parser, Fields.RESULTS);

		// 定义管道的第二个操作符，即对所有资源进行分组
		pipeline = new GroupBy(pipeline, new Fields("resource"));

		// 聚合操作。被应用到分组数据上。指定执行count操作的字段
		Aggregator count = new Count(new Fields("resource"));
		pipeline = new Every(pipeline, count);

		// 创建数据接收器来写结果数据
		Tap remoteLogTap = new Hfs(new TextLine(), outputPath, SinkMode.REPLACE);
		
		Properties properties = new Properties();
		FlowConnector.setApplicationJarClass(properties, PopularLogResources.class);
		// FlowConnector将数据源、数据接收器和多个管道连接起来
		Flow parsedLogFlow = new FlowConnector(properties).connect(logTap, remoteLogTap, pipeline);

		// 开始执行管道
		parsedLogFlow.start();

		// 阻塞等待结束
		parsedLogFlow.complete();
	}
}
```

> [!note] Cascading 的五个构件
> ① `TextLine(new Fields("offset","line"))`——**元组流，两个字段：字节偏移量 `offset` 与行内容 `line`**；
> ② `Hfs(scheme, path)`——**Tap**，源用 `new Hfs(input, inputPath)`，汇用 `new Hfs(new TextLine(), outputPath, SinkMode.REPLACE)`；
> ③ `RegexParser(fields, regex, groups)` + `Each("import", new Fields("line"), parser, Fields.RESULTS)`——**对每个元组应用正则抽取**，`allGroups = {4}` 取第 4 个捕获组（resource）；
> ④ `GroupBy` + `Every(pipeline, new Count(...))`——**分组后聚合**；
> ⑤ `FlowConnector(properties).connect(源Tap, 汇Tap, 管道)` → `start()` + `complete()`——**连接并执行**。

> [!tip] 三个管道的横向对照
> **Crunch**：`MRPipeline` + `PCollection/PTable` + `parallelDo/groupByKey/combineValues`，Java 原生类型；
> **Pig**：Pig Latin 脚本 + `LOAD/FOREACH/FILTER/STORE` + UDF，语言级；
> **Cascading**：`Tuple/Pipe/Tap` + `Each/GroupBy/Every`，正则与字段声明驱动。

> [!question] 第 12 章自测
> 1. Crunch 和 Pig 的区别？（框架 vs 库；UDF 是否强制自带类型）
> 2. Crunch 的三个核心概念？
> 3. `Pipeline` / `MRPipeline` 的关系？管道操作什么时候真正执行？
> 4. 三种集合类型及其区别？`PGroupedTable` 从哪来？
> 5. `DoFn` 四个方法的调用时机？成员为什么必须序列化？`transient` 字段怎么办？
> 6. `PType` / `PTableType` 的作用？`Writables` / `Avros` / `WritableType` / `AvroType` 分别是什么？
> 7. 怎么判断一个 Crunch 管道是 map-only？
> 8. 反向索引里怎么拿到文件名？去重靠哪个组合方法？
> 9. `PopularLinks` 里解析失败怎么处理？为什么抛不出已检查异常？
> 10. `Join.join` 的两个参数顺序有什么讲究？返回类型是什么？`materialize()` 起什么作用？
> 11. Cascading 的 tuple / pipe / tap 分别是什么？`Each` / `GroupBy` / `Every` 各干什么？

---

## 第 13 章 测试

> [!abstract] 本章主线
> **测试 [[MapReduce]] 分三层**：**① 用 MRUnit 做 [[单元测试]]**（只测 map / 只测 reduce / map+reduce / 多作业管道）；**② 用 `LocalJobRunner` 做「重量级」作业测试**（能覆盖 `[[InputFormat]]` / `[[RecordReader]]` / `[[OutputFormat]]` / `RecordWriter`）；**③ 集成与 QA 测试**（单元测试全绿也可能因数据偏差、**数据倾斜**、环境差异而失败）。随后给出**调试用户空间问题的结构化决策树**与 **6 条 MapReduce 反模式**。

> [!warning] 语料缺失说明（不杜撰）
> 本章语料**直接从 13.1.2 开始**，**没有 13.1 / 13.1.1 标题**；**13.2 下的 13.2.1 只有决策树图、13.2.3 缺失**、**技术点 83 缺失**（技术点 81/82/84/85 齐全）。下方按语料实际内容编排，缺失处以 callout 标注。

### 13.1 单元测试与集成测试

#### 13.1.2 MRUnit

##### 技术点 79 MapReduce 函数、作业和管道的 [[单元测试]]

**问题**：**测试 map 和 reduce**。

**解决方案**：**MRUnit**。

**讨论**：**利用 MRUnit 提供的 4 种类型来编写单元测试**：

| ① | **只测试 map 函数的 map 测试** | `MapDriver` 类实现 |
|---|---|---|
| ② | **只测试 reduce 函数的 reduce 测试** | `ReduceDriver` 类实现 |
| ③ | **同时测试 map 和 reduce 函数的 map 和 reduce 测试** | `MapReduceDriver` 类实现 |
| ④ | **由一系列 MapReduce 函数组成的管道测试** | `PipelineMapReduceDriver` 类实现 |

**① map 测试（`MapDriver`）**

**需要提供的数据**：**mapper 类**、**输入键和值**、**期望输出（键/值对的列表）**。

```
                        |                           |-----------------------|
                        |                           |       MRUnit          |
            ①设置并执行测试           | |-------------------| |
Unit test-------------------------->  | |   MapDriver    |  |
            ②用键/值对调用map          | |                 |<----|
Mapper<----------------------------  | |    Mock        |  |    | ④比较期望输出和实际输出
        |---------------------------------| |--->  output     |-----|
            ③获取map的输出              | |    collector   |  |
                                        | |-------------------|  |
                                        |------------------------|
```

```java
/*
 * 1、MRUnit不依赖特定的单元测试框架，所以如果发现错误，它会记录错误日志并抛出无描述的异常。
 * 这里使用JUnit。
 * 2、MRUnit包含Common logging，默认使用log4j，因此需要在classpath中包含一个log4j.properteis
 * 3、如果想在测试失败时抛出有描述的异常信息，需要绕开MRUnit的代码使用：testIndentityMappzer1
 */
public class IndentityMapTest extends TestCase {
	private Mapper<Text, Text, Text, Text> mapper;
	private MapDriver<Text, Text, Text, Text> driver;

	/*
	 * 1、创建一个测试用的Map对象，这里使用的是Hadoop内置的 IndentifyMapper，对输入数据不做任何转换直接输出
	 * 2、使用MRUnit驱动类测试。这是MapDriver类型
	 */
	@Before
	public void setup() {
		mapper = new Mapper<Text, Text, Text, Text>();
		driver = new MapDriver<Text, Text, Text, Text>(mapper);
	}

	@Test
	public void testIndentityMapper() {
		/*
		 * 1、withInput方法用来指定输入key/value，该输入将提交给IndentityMapper
		 * 2、MapDriver不支持多个输入，多次调用withInput覆盖前面的
		 * 3、withOutput方法用来指定输出key/value，MRUnit要比较该输出和测试mapper产生的输出
		 */
		driver.withInput(new Text("foo"), new Text("bar")).withOutput(new Text("foo"), new Text("bar")).runTest();
	}

	@Test
	public void testIndentityMappzer1() throws IOException {
		// run方法执行map函数并返回一组输出记录。不需要调用withOutput方法，因为需要自己做校验
		List<Pair<Text, Text>> results = driver.withInput(new Text("foo"), new Text("bar")).run();

		assertEquals(1, results.size());
		assertEquals(new Text("foo"), results.get(0).getFirst());
		assertEquals(new Text("bar"), results.get(0).getSecond());
		

	}
	
	@Test
	  public void testIdentityMapper2() throws IOException {
		List<Pair<Text, Text>> results = driver
			.withInput(new Text("foo"), new Text("bar"))
			.withInput(new Text("foo2"), new Text("bar2"))
			.withOutput(new Text("foo"), new Text("bar"))
			.withOutput(new Text("foo2"), new Text("bar2"))
			.run();

			// 或者使用一个通用的方法断言，该方法可以放到一个工具类中作为通用方法
		assertOutputs(driver, results);
	  }
	}

	public static <K1, V1, K2, V2> void assertOutputs(TestDriver<K1, V1, K2, V2> driver, List<Pair<K2, V2>> actuals) {

		List<Pair<K2, V2>> expected = driver.getExpectedOutputs();

		assertEquals("Number of expected records don't match actual number", expected.size(), actuals.size());

		// make sure all actual outputs are in the expected set,
		// and at the proper position.
		for (int i = 0; i < expected.size(); i++) {
			Pair<K2, V2> actual = actuals.get(i);
			Pair<K2, V2> expect = expected.get(i);
			assertEquals("Records don't match at position " + i, expect, actual);
		}
	}
}
```

> [!note] 三种断言写法（必背）
> ① **`runTest()`**：配好 `withInput` + `withOutput` 后由 **MRUnit 自己比较**，**失败时只记录错误日志并抛出无描述的异常**；
> ② **`run()` + 手写 `assertEquals`**：**拿回 `List<Pair<K2,V2>>` 自己做校验**，**失败信息可读**；
> ③ **`run()` + 通用 `assertOutputs(driver, results)`**：**按位置逐条比对期望与实际**（`driver.getExpectedOutputs()`）。

> [!warning] 原文笔误与坑
> - 类名 `IndentityMapTest` / 方法 `testIndentityMappzer1` / `IndentifyMapper` 中的 **Indentity、Mappzer、Indentify 均为原文拼写错误**（应为 Identity / Mapper / Identity）。
> - `log4j.properteis` 应为 **`log4j.properties`**。
> - **`MapDriver` 不支持多个输入，多次调用 `withInput` 会覆盖前面的**（`testIdentityMapper2` 里连写两个 `withInput` 属于**原文示例与前述规则冲突**，此处如实保留）。
> - 示例中 `assertOutputs` 方法被写在类体外（大括号已闭合后），**原文结构存在问题**，如实标注。

**② reduce 测试（`ReduceDriver`）**

```java
public class IdentityReduceTest extends TestCase {

	private Reducer<Text, Text, Text, Text> reducer;
	private ReduceDriver<Text, Text, Text, Text> driver;

	@Before
	public void setUp() {
		reducer = new Reducer<Text, Text, Text, Text>();
		driver = new ReduceDriver<Text, Text, Text, Text>(reducer);
	}

	@Test
	public void testIdentityMapper() throws IOException {
		/* 
			①测试reducer时，需要指定一组值，有MRUnit发送给reducer。Arrays.asList(new Text("bar1"), new Text("bar2"))
			②ReduceDriver不支持多个输入，多次调用withInput覆盖前面的
		*/
		List<Pair<Text, Text>> results = driver.withInput(new Text("foo"), Arrays.asList(new Text("bar1"), new Text("bar2")))
				.withOutput(new Text("foo"), new Text("bar1")).withOutput(new Text("foo"), new Text("bar2")).run();

		MRUnitJUnitAsserts.assertOutputs(driver, results);
	}
}
```

> [!tip] reduce 测试的输入形态
> **key 是单个值，value 是一组值**（`Arrays.asList(...)`）——模拟 shuffle 后同一个 key 的值列表。**`ReduceDriver` 同样不支持多个输入**。

**③ MapReduce 测试（`MapReduceDriver`）**

**需要提供的数据**：**MapReduce 类**、**输入键和值**、**期望输出（键/值对的列表）**。

```
                                                   |---------------------------|
提供以下数据：                              |       MRUnit                 
MapReduce类                                 | |------------------------|
输入键和值                                   | |  MapReduceDriver  |
期望输出，为键/值对的列表            | |                       |
            ①设置，并执行测试            | |                        |
Unit Test------------------------------------------->| |                        |
            ②使用键/值对调用map方法    |  |                 
                                               |  |
Mapper<----------------------------------------------------MapDriver             
          ------------------------------------------------------>  |
                                                                |
                                                             Shuffle
                                                            MRUnit在内存中
                                                            执行自己的shuffle
                                                                |
                     ④调用reducer方法                      |
Reducer<------------------------------------------------------  ReduceDriver
             ------------------------------------------------------->
```

```java
public class IdentityMapReduceTest extends TestCase {

	private Reducer<Text, Text, Text, Text> reducer;
	private Mapper<Text, Text, Text, Text> mapper;
	private MapReduceDriver<Text, Text, Text, Text, Text, Text> driver;

	@Before
	public void setUp() {
		mapper = new Mapper<Text, Text, Text, Text>();
		reducer = new Reducer<Text, Text, Text, Text>();
		/*
		 * 使用MapReduceDriver需要指定6种类型，即map输入和输出的键/值类型，以及
		 * reducer的输出键/值类型
		 */
		driver = new MapReduceDriver<Text, Text, Text, Text, Text, Text>(mapper, reducer);
	}

	@Test
	public void testIdentityMapper() throws IOException {
		// 为map提供输入，与MapDriver和ReduceDriver不同，MapReduceDriver支持多输入
		List<Pair<Text, Text>> results = driver
				.withInput(new Text("foo"), new Text("bar"))
				.withInput(new Text("foo2"), new Text("bar2"))
				.withOutput(new Text("foo"), new Text("bar"))
				.withOutput(new Text("foo2"), new Text("bar2"))
				.run();

		MRUnitJUnitAsserts.assertOutputs(driver, results);
	}
}
```

> [!abstract] 三个必背差异
> ① **`MapReduceDriver` 需要 6 个泛型**（map 输入 K/V、map 输出 K/V、reduce 输出 K/V）；② **它支持多输入**（`MapDriver` / `ReduceDriver` 不支持）；③ **MRUnit 在内存中执行自己的 shuffle**，因此**不经过真实的分区与排序**（这也埋下了 13.1.3 的动机）。

**④ 管道测试（`PipelineMapReduceDriver`）**

- **MRUnit 支持一系列 map 和 reduce 函数，即管道测试**：向 MRUnit 输入**一个或多个 MapReduce 函数**、**第一个 map 函数的输入数据**、**最后一个 reduce 函数的期望输出**。

```java
public class PipelineTest extends TestCase {

	private Mapper<Text, Text, Text, Text> mapper1;
	private Reducer<Text, Text, Text, Text> reducer1;
	private Mapper<Text, Text, Text, Text> mapper2;
	private Reducer<Text, Text, Text, Text> reducer2;

	private PipelineMapReduceDriver<Text, Text, Text, Text> driver;

	@Before
	public void setUp() {
		mapper1 = new IdentityMapper<Text, Text>();
		reducer1 = new IdentityReducer<Text, Text>();
		mapper2 = new IdentityMapper<Text, Text>();
		reducer2 = new IdentityReducer<Text, Text>();
		driver = new PipelineMapReduceDriver<Text, Text, Text, Text>();
		// 向管道添加第一个map和reduce对
		driver.addMapReduce(new Pair<Mapper, Reducer>(mapper1, reducer1));
		driver.addMapReduce(new Pair<Mapper, Reducer>(mapper2, reducer2));
	}

	@Test
	public void testIdentityMapper() throws IOException {
		List<Pair<Text, Text>> results = driver
				.withInput(new Text("foo"), new Text("bar"))
				.withInput(new Text("foo2"), new Text("bar2"))
				.withOutput(new Text("foo"), new Text("bar"))
				.withOutput(new Text("foo2"), new Text("bar2"))
				.run();

		MRUnitJUnitAsserts.assertOutputs(driver, results);
	}
}
```

> [!warning] API 版本陷阱
> **`PipelineMapReduceDriver` 是 MRUnit 中唯一一个不同时支持老版本和新版本 API 的驱动类，它使用老版本 MapReduce API**（`mapred`）。

**MRUnit 的局限性（必背两条）**：

1. **`MapDriver` 和 `ReduceDriver` 只支持单个关键字作为输入**——**想测试多个关键字输入的 map 和 reduce，测试逻辑会更复杂**。
2. **不支持数据序列化的测试**，也**不支持 `[[InputFormat]]`、`[[RecordReader]]`、`[[OutputFormat]]` 以及 `RecordWriter` 类的测试**。

#### 13.1.3 LocalJobRunner

- **如果要测试 `InputFormat`、`RecordReader`、`OutputFormat` 以及 `RecordWriter`**，**Hadoop 捆绑了 `LocalJobRunner` 类**，它**可以测试 MapReduce 的各个部分**。

##### 技术点 80 用 LocalJobRunner 进行重量级的作业测试

**问题**：**想在单元测试中测试整个 Hadoop 堆栈**。

**解决方案**：**LocalJobRunner**。

**讨论**：**用 `LocalJobRunner` 类做单元测试更像是集成测试**，因为**需要在整个 Hadoop 架构层面测试代码的工作情况**。

```java
public class IdentityTest {

	@Test
	public void run() throws Exception {
		Path inputPath = new Path("/tmp/mrtest/input");
		Path outputPath = new Path("/tmp/mrtest/output");

		Configuration conf = new Configuration();
		/*
		 * 通过将mapred.job.tracker设置为local，强制使用
		 * LocalJobRunner
		 */
		conf.set("mapred.job.tracker", "local");
		// 将文件系统强制设置为local
		conf.set("fs.default.name", "file:///");
		
		/*
		 * 检索文件系统。默认情况下，这是一个本地文件系统。
		 * 后面几行代码删除其他测试残留数据所在的输出和输入
		 * 目录
		 */
		FileSystem fs = FileSystem.get(conf);
		if (fs.exists(outputPath)) {
			fs.delete(outputPath, true);
		}
		if (fs.exists(inputPath)) {
			fs.delete(inputPath, true);
		}
		fs.mkdirs(inputPath);

		String input = "foo\tbar";
		// 将作业的输入写入文件
		DataOutputStream file = fs.create(new Path(inputPath, "part-" + 0));
		file.writeBytes(input);
		file.close();
		
		// 运行该作业
		Job job = runJob(conf, inputPath, outputPath);
		// 断言作业成功运行
		assertTrue(job.isSuccessful());
		// 从文件系统中读取文件输出
		List<String> lines = IOUtils.readLines(fs.open(new Path(outputPath, "part-r-00000")));

		assertEquals(1, lines.size());
		String[] parts = StringUtils.split(lines.get(0), "\t");
		// 验证作业输出
		assertEquals("foo", parts[0]);
		assertEquals("bar", parts[1]);
	}

	public Job runJob(Configuration conf, Path inputPath, Path outputPath) throws ClassNotFoundException, IOException, InterruptedException {
		Job job = new Job(conf);

		job.setInputFormatClass(KeyValueTextInputFormat.class);

		job.setMapOutputKeyClass(Text.class);

		FileInputFormat.setInputPaths(job, inputPath);
		FileOutputFormat.setOutputPath(job, outputPath);

		job.waitForCompletion(false);
		return job;
	}
}
```

> [!abstract] 四步套路
> ① **强制本地**：`conf.set("mapred.job.tracker", "local")` + `conf.set("fs.default.name", "file:///")`；
> ② **清场**：删掉上一次测试残留的输入/输出目录，再 `mkdirs(inputPath)`；
> ③ **造数**：`fs.create(new Path(inputPath, "part-0"))` 写入 `"foo\tbar"`；
> ④ **断言**：`job.isSuccessful()` + 读 `part-r-00000` 比对内容。

**`LocalJobRunner` 的限制（必背两条）**：

1. **`LocalJobRunner` 只能用于单个 reduce 任务，所以不能用来测试分区器**（`Partitioner`）。
2. **不容易测试非文件形式的 `InputFormat` 和 `OutputFormat`**。

#### 13.1.4 集成和 QA 测试

**即使所有 [[单元测试]] 均通过，仍然可能会导致作业失败**，原因有四条：

1. **单元测试使用的数据并没有涵盖所有的数据偏差和不同的产品数据**；
2. **数据量或 **数据倾斜** 的问题可能带来副作用**；
3. **由于 Hadoop 和其他库有区别，如果在不同于构建环境的地方使用，产生的效果也不一样**；
4. **Hadoop 构建环境和产品线上的操作系统配置之间的区别，也会带来问题**。

> [!note] 结论
> **因此需要集成和 QA 测试**——**单元测试解决「逻辑对不对」，集成测试解决「在真实数据与真实环境上跑不跑得动」**。

### 13.2 调试用户空间的问题

#### 13.2.1 结构化调试决策树

**调试一个有问题的 MapReduce 作业需要一种结构化方法**：

```
确保足够的日志记录和异常处理，
13.2.4节中介绍的条款 -----否------> 开启详细的日志记录并返回作业 13.2.4
是否都通过了
    ↓ 否
日志显示的异常跟输入记录的解析是否有关？ --是--> 找到有问题的 input split（13.2.1）
                                              --> 使用问题输入编写单元测试
                                              --> 在开发环境重现并解决问题
    ↓ 否
日志是否表明map任务接收了输入记录？ --否--> 检查作业输入是否正确，
                                          同时确保InputFormat和RecordReader都按照预期工作
    ↓ 是
从map任务的日志看，是否正确的产生了map输出? --否--> map任务存在逻辑错误
    ↓ 是
日志中的reducer输入是否正确? --否--> 可能是map和reduce任务之间的分区器或序列化问题
    ↓ 是
从reducer任务的日志看，是否正确的产生了reduce输出? --否--> reduce逻辑有问题
    ↓ 是
输出文件的内容和reduce任务日志是否一致? --否--> 可能是RecordWriter的序列化问题
    ↓ 是
尝试远程调试，或者在开发或测试环境中重现
```

> [!info] 建议复习原书图表：第 13 章 13.2.1 调试决策树
> 六问依次排查：**日志规范 → 输入解析 → map 收到记录 → map 输出 → reducer 输入 → reducer 输出 → 输出文件内容**。
> 核心结论：**每一层的「否」都指向一个明确的嫌疑对象**——`[[InputFormat]]`/`[[RecordReader]]` → map 逻辑 → `Partitioner`/序列化 → reduce 逻辑 → `RecordWriter`。**为了发现 MapReduce 作业中的问题，第一步就是访问任务日志**。

> [!warning] 语料缺失
> 语料中**没有独立的 13.2.3 小节与技术点 83**（13.2.2 之后直接跳到 13.2.4），**此处不做杜撰**。

##### 技术点 81 检查任务日志

**问题**：**想通过日志定位问题**。

**解决方案**：**JobTracker UI**。

**讨论**：

1. **使用 JobTracker UI**。
2. **如果无法访问 UI，使用 job history 命令行界面**——**列出所有失效的 map 和 reduce 任务的输出结果以及每个任务抛出的异常**：

```bash
$ hadoop job -history all output
```

> **最后一个参数是作业的输出目录**，用来记录作业历史细节；**`all` 表示记录所有任务的详细输出**。输出的详细信息中有**失败任务的名称**，以及**失败任务所在运行的主机的 url**。

3. **可以在能访问 TaskTracker 的主机上运行 `curl <url>`**（上述信息中的 url）**查看更多**。**它的输出是一个 HTML，通过 `-o filename` 选项保存，然后复制到本地查看**。
4. **如果不能访问 JobTracker 或 TaskTracker UI**，**从 URL 中得到主机名直接 ssh 上去**——**每个任务的日志都保存在 Hadoop 对应日志目录下**：

```
/usr/lib/hadoop/logs/userlogs/job_201112081615_0548/attempt_201112081615_0548_m_000000_0
   Hadoop日志目录     mapreduce    特定作业的日志                     某次任务的日志
                                 作业日志
```

> [!note] 每个任务目录下至少三种文件
> **`stderr`、`stdout`、`stdlog`**。

#### 13.2.2 调试不可预期的输入

##### 技术点 82 定位 input split 问题

**背景**：**假设读入的输入文件有些格式不正确，就会导致输入文件中的数据解析失效。但是当作业的输入文件非常多且很大时，怎么定位这个输入文件是个问题**。

**问题**：**找出导致解析出错的 input split**。

**解决方案**：**使用 MapReduce 配置参数 `keep.failed.task.files` 阻止 Hadoop 清空任务元数据**，然后**用这个元数据得到关于失效任务的 input split 的信息**。

**讨论**：**按以下三个步骤解决问题**：

1. **识别错误的输入记录**；
2. **调整你的代码使其能够处理错误输入**；
3. **添加其他错误处理逻辑，方便以后调试**。

**操作链路**：

1. **把 `keep.failed.task.files` 设置为 `true`，然后重新运行失败的任务**。
2. **通过 `hadoop job -history` 命令查看主机以及作业或任务 ID**；**用 shell 登陆到运行失效的 TaskTracker 节点上，找到任务目录**——里面有关于 input split 的信息，**如 `attempt_201112081615_0548_m_000000_0` 目录下包含 input split 具体信息的二进制文件，包括 `split.info`**，**这个文件包含 input split 文件在 **HDFS** 中的位置，以及一个指示该任务使用哪些 input split 的偏移量**。

```bash
$ hadoop job -history all <job output dir>
// 下面是某个失败任务输出的一小部分
FAILED MAP task list for job_201112081615_0548  //job id
TaskId
attempt_201112081615_0550_m_000000_0  
...
http://cdh:50060/tasklog?attemptid=attempt_201112081615_0548_m_000000_0 //cdh主机，attempt_201112081615_0548_m_000000_0作业ID
```

3. **`split.info` 是二进制的，因此使用下面的代码读取它们**：

```java
public class TaskSplitReader {

	public static void main(String... args) throws IOException {

		String taskSplitFile = args[0];

		Configuration conf = new Configuration();

		DataInputStream is = new DataInputStream(new FileInputStream(taskSplitFile));

		JobSplit.TaskSplitIndex taskSplitIndex = new JobSplit.TaskSplitIndex();
		taskSplitIndex.readFields(is);
		is.close();

		Object split = getSplitDetails(conf, new Path(taskSplitIndex.getSplitLocation()), taskSplitIndex.getStartOffset());

		System.out.println("InputSplit instance class = " + split.getClass().getName());
		System.out.println("ToString on split = " + split);
		System.out.println("Reflection fields = " + ToStringBuilder.reflectionToString(split, ToStringStyle.SHORT_PREFIX_STYLE));
	}

	public static <T> T getSplitDetails(Configuration conf, Path file, long offset) throws IOException {
		FileSystem fs = file.getFileSystem(conf);
		FSDataInputStream inFile = fs.open(file);
		inFile.seek(offset);
		String className = Text.readString(inFile);
		Class<T> cls;
		try {
			cls = (Class<T>) conf.getClassByName(className);
		} catch (ClassNotFoundException ce) {
			IOException wrap = new IOException("Split class " + className + " not found");
			wrap.initCause(ce);
			throw wrap;
		}
		SerializationFactory factory = new SerializationFactory(conf);
		Deserializer<T> deserializer = factory.getDeserializer(cls);
		deserializer.open(inFile);
		T split = deserializer.deserialize(null);
		inFile.close();
		return split;
	}
}
```

```bash
$bin/run.sh  xxxx split.info
```

**输出**：

```
ToString on split=hdfs://localhost/user/aholmes/users.txt:0+110
Reflection fields=FileSplit[
file=hdfs://localhost/user/aholmes/users.txt,
start=0,
length=110,
hosts=<null>]
```

> [!tip] 拿到结果后做什么
> **可以将文件复制到本地，然后用这个文件写一个运行 MapReduce 作业的 [[单元测试]]**——即决策树里「**使用问题输入编写单元测试，在开发环境重现并解决问题**」。

> [!warning] 原文笔误
> 问题描述「**找粗**导致解析出错的 input split」应为**找出**；「使其**恩**能够处理错误输入」多一「恩」字。**原文如此，如实标注**。

#### 13.2.4 高效调试的编码准则

##### 技术点 84 调试和错误处理

**问题**：**MapReduce 编码最佳实践**。

**解决方案**：**查看计数器和日志如何用来有效调试和处理问题作业**。

**讨论**：**向代码中添加以下特性**：

1. **添加日志，收集输入和输出相关的数据，以隔离问题**；
2. **捕获异常，提供有用的日志输出**（根据错误的输入数据和逻辑）；
3. **考虑是否需要再次抛出异常**；
4. **使用计数器和任务状态，更好理解作业执行的过程**。

```java
public static class Map extends Mapper<Text, Text, Text, Text> {
	protected Text outputValue = new Text();
	protected int failedRecords;
	public static enum Counters {
		FAILED_RECORDS
	}
	
	/*
		任务开始，将input split信息写入日志，包括每个特定任务的输入文件，
		以及map输入记录在该输入文件中的字节偏移量
	*/
	@Override
	protected void setup(Context context) throws Exception {
		super.setup(context);
		log.info("Input split = {}", context.getInputSplit());
	}
	
	@Override
	public void map(Text key, Text value, Context context) throws Exception {
		// 排除输入数据或InputFormat和RecordReader潜在问题	
		if (log.isDebugEnabled()) {
			// 使用[]括起值的好处是，其中的值起始和后续的任何空白字符都可以被识别
			log.debug("Input k[{}], V[{}]", key, value);
		}
		try {
			String id = StringUtils.split(value.toString())[5];
			outputValue.set(id);
			/*
				记录map的输出键和值。将其根reducer的输入相比可以发现，map和reduce
				任务之间是否存在序列号或分区的问题
			*/
			if (log.isDebugEnabled()) {
				log.debug("Output K[{}], V[{}]", key, value);
			}
			context.write(key, outputValue);
		} catch(Exception t) {
			processError(contect, t, key , value);
		}
	}
	
    protected void processError(Context c, Throwable t, Text k, Text v) {
      log.error("Caught exception processing key[" + k + "], value[" + v + "]", t);
	  // 增加计数器，表示遇到一个错误
      c.getCounter(Counters.FAILED_RECORDS).increment(1);
	  // 设置任务状态表明记录出错，包括该任务遇到的失败记录的总数.
      c.setStatus("Records with failures = " + (++failedRecords));
    }		
}
```

**在 **JobTracker** UI 中查看**：**计数器统计的坏记录个数**，**在 Status 列可以看到那些有失败记录的任务个数**。

```
Task                Complete            Status          ...
task_...            100%            Records with failures = 10
```

> [!abstract] 「吞咽异常」的正确姿势（必背）
> **吞咽异常的正确方法是设置计数器**（如上）。**任务完成后驱动类会使用这个计数器的值，确保大多数输入数据都在可容忍的阈值内被成功处理**；**否则，正在处理的工作流可能会被关闭，并向操作层发出适时警告**。

> [!warning] 原文笔误
> `processError(contect, t, key , value)` 中的 **`contect` 应为 `context`**；注释「将其**根** reducer 的输入相比」应为「**跟**」；「是否存在**序列号**或分区的问题」应为「**序列化**」。**原文如此，如实标注**。

### 13.3 MapReduce 陷阱

##### 技术点 85 MapReduce 反模式

**① 缓存过多**

- **对很多操作来说，在 map 和 reduce 中缓存数据是必要的**（**比如数据连接操作**）。**但如果缓存太大，会导致 `OutOfMemoryError` 异常**。
- **如果用了某种缓存策略（比如设定可以缓存多少记录），要确保使用了计数器**，**最好是统计多少记录还没被缓存**，这样就可以**更好知道哪些数据被略过了**；**还可以保存记录的大小，以决定以后是否需要缓存它**。

**② 数据记录太大**

- **每个记录大小不一样，可能会遇到记录太大而无法放入内存的情况**。假设一个简单的作业从文本读取行、用到 `TextInputFormat`，**没有指定数据行的最大长度，所以如果某一行有上百万个字符的话，就可能不能放入内存**。
- **`TextInputFormat` 和 `KeyValueTextInputFormat` 都是用 `RecordReader` 类，它有一个配置选项可以指定行的最大长度，即 `mapred.linerecordreader.maxlength`**。另外，**它还可以记下哪一行超出了这个值，包括输入文件中的字节偏移量**。
- **对于自己编写的 `InputFormat`，需要添加支持限定 map 任务输入大小的机制**（呼应第 6 章 **数据倾斜** 里按记录大小倾斜的应对）。

**③ 大量的外部资源**

- **外部资源如数据库或其他任何 **HDFS** 以外的数据源**，**如果 MapReduce 从这些数据源读取数据，需要限定 map 和 reduce 任务数**——**因为这些资源可能无法支持成千上万的并发度写**。

**④ 推测执行竞态条件**

- **推测执行 是 MapReduce 中一种用于防止集群中出现过慢节点的机制**。**当作业的 map 和 reduce 阶段接近完成时，MapReduce 会启动一个重复的任务以同样的输入完成余下的工作**。
- **如果作业使用标准的 MapReduce 输出机制来写输出的话，没问题**；**但如果写入数据库或其他外部资源，或直接写入 HDFS，会导致写同样数据的若干个任务**，并不是我们想要的。
- **一个解决方法就是使用 Sqoop 或 distCp 工具，并且禁止推测执行**：

```java
conf.set("mapred.map.tasks.sepculative.execution", "false");
conf.set("mapred.reduce.tasks.sepculative.execution", "false");
```

- **如果使用 `FileOutputFormat` 向 HDFS 写其他的输出结果，最好的办法是写入任务的尝试目录**——**每个 reduce 都将写入一个临时的尝试目录，只有当任务完成的时候，这些文件才会被转移到作业的输出目录**（呼应第 2 章 `OutputCommitter` / `_temporary` 机制）：

```java
public final class SideEffectJob {
	private static final Logger log = LoggerFactory.getLogger(SideEffectJob.class);

	public static void main(String... args) throws Exception {
		runJob(args[0], args[1]);
	}

	public static void runJob(String input, String output) throws Exception {
		Configuration conf = new Configuration();

		Job job = new Job(conf);
		job.setJarByClass(SideEffectJob.class);
		job.setMapperClass(Map.class);
		// job.setReducerClass(Reduce.class);
		job.setNumReduceTasks(0);

		job.setInputFormatClass(KeyValueTextInputFormat.class);
		job.setMapOutputKeyClass(Text.class);
		job.setMapOutputValueClass(Text.class);

		Path outputPath = new Path(output);

		FileInputFormat.setInputPaths(job, input);
		FileOutputFormat.setOutputPath(job, outputPath);

		outputPath.getFileSystem(conf).delete(outputPath, true);

		job.waitForCompletion(true);
	}

	public static class Map extends Mapper<Text, Text, Text, Text> {
		// HDFS输出文件对应的OutputStream
		OutputStream sideEffectStream;

		@Override
		protected void setup(Context context) throws IOException, InterruptedException {
			// 从FileOutputFormat中获取此次尝试的HDFS工作目录
			Path attemptDir = FileOutputFormat.getWorkOutputPath(context);
			// 尝试获取ID，并作为文件名使用
			String filename = context.getTaskAttemptID().getTaskID().toString();

			Path sideEffectFile = new Path(attemptDir, filename);
			// 在HDFS的尝试工作目录下创建文件
			sideEffectStream = FileSystem.get(context.getConfiguration()).create(sideEffectFile);

			log.info("Opened file = {}", sideEffectFile);
		}

		@Override
		protected void map(Text key, Text value, Context context) throws IOException, InterruptedException {
			// 将输入键写入文件
			IOUtils.write(key.toString(), sideEffectStream);

			context.write(key, value);
		}

		@Override
		protected void cleanup(Context context) throws IOException, InterruptedException {
			// 任务完成关闭文件
			sideEffectStream.close();
		}
	}

	public static class Reduce extends Reducer<Text, Text, Text, Text> {

		public void reduce(Text key, Iterable<Text> values, Context context) throws IOException, InterruptedException {
			if (log.isDebugEnabled()) {
				log.debug("Input K[{}]", key);
			}
			for (Text val : values) {
				if (log.isDebugEnabled()) {
					log.debug("Input V[{}]", val);
					log.debug("Output K[{}],V[{}]", key, val);
				}
				context.write(key, val);
			}
		}
	}
}
```

```bash
$bin/run.sh   xxx output

$hadoop fs -ls output
/user/ahlomes/output/_SUCCESS
/user/ahlomes/output/_logs
/user/ahlomes/output/part-m-00000
/user/ahlomes/output/task_2011112081614_0558_m_00000
```

> [!note] 副作用文件（side-effect file）的正确写法
> **`FileOutputFormat.getWorkOutputPath(context)` 拿到本次 attempt 的工作目录** → **用 `context.getTaskAttemptID().getTaskID()` 作文件名** → **`setup` 里 open、`map` 里写、`cleanup` 里 close**。这样**每个 attempt 各写各的临时目录，任务成功才由 `OutputCommitter` 提交到输出目录**，天然规避推测执行的重复写。

> [!warning] 原文笔误
> **配置名 `mapred.map.tasks.sepculative.execution` / `mapred.reduce.tasks.sepculative.execution` 中的 `sepculative` 应为 `speculative`**（原文拼写错误，出现两次）。**如实标注，使用时请写 `speculative`**。

**⑤ 没有处理坏输入**

**可以使用 `SkipBadRecords` 类在不改变代码的情况下处理坏输入**：

```java
/*
	控制被跳过的记录数。框架会使用类似二分搜索的方式努力去减小被跳过
	的记录范围。被跳过的范围会分为2部分，并对其中的一部分执行。一旦失
	败了，框架可以知道这部分含有损坏的记录。任务将重新执行直到遇到可接
	受的数据或者所有尝试机会用完。如果要提高任务尝试次数，可以通过
	JobConf.setMaxMapAttampts(int)和JobConf.setMaxReduceAttempts(int)
	设置
	5表示被跳过的记录数
*/
SkipBadRecords.setMapperMaxSkipRecords(getConf(), 5);
SkipBadRecords.setAttemptsToStartSkipping(conf, 0);
// 被跳过的记录随后会以sequence file格式写入hdfs以便于后面可能的分析。路径可以通过
SkipBadRecords.setSkipOutputPath(conf, new Path("data/product/skip/")); 
JobConf jobConf = new JobConf(getConf(), getClass());
```

> [!abstract] `SkipBadRecords` 三点
> ① **跳过策略类似二分搜索**：范围一分为二，逐个执行以定位损坏记录；
> ② **提高尝试次数用 `JobConf.setMaxMapAttempts(int)` / `setMaxReduceAttempts(int)`**（原文写作 `setMaxMapAttampts`，**拼写错误**）；
> ③ **被跳过的记录会以 SequenceFile 格式写入 HDFS**，供后续分析，路径由 `setSkipOutputPath` 指定。

**⑥ 计数器太多**

- **如果对 map 任务的每个输入记录都动态创建一个计数器，会导致 **JobTracker** 变慢**——**每个计数器都会消耗 JobTracker 的内存**。

> [!question] 第 13 章自测
> 1. MRUnit 的 4 种 driver 分别测什么？
> 2. `MapDriver` / `ReduceDriver` 支持多输入吗？`MapReduceDriver` 呢？
> 3. `runTest()` 与 `run()` 的区别？为什么 `runTest()` 失败信息不可读？
> 4. `MapReduceDriver` 为什么要 6 个泛型？shuffle 是谁做的？
> 5. `PipelineMapReduceDriver` 的 API 版本陷阱是什么？
> 6. MRUnit 的两条局限性？（这就推出了 `LocalJobRunner`）
> 7. `LocalJobRunner` 怎么开启？它的两条限制？
> 8. 单元测试全绿为什么还会线上失败？（4 条）
> 9. 调试决策树的六问分别指向什么嫌疑对象？
> 10. 访问任务日志有哪三条路径？任务目录下至少哪三个文件？
> 11. 定位坏 input split 的三步 + 关键配置 + `split.info` 里有什么？
> 12. 高效调试的 4 条编码准则？「吞咽异常」的正确做法？
> 13. 6 条反模式分别是什么？「记录太大」对应哪个配置？推测执行怎么关？
> 14. 副作用文件为什么必须写到 `getWorkOutputPath()`？

---

## 复习检查清单

> [!tip] 用法
> 每章先看「本章主线」的 `[!abstract]`，再**遮住右栏自测题口述答案**，答不上来的回到对应 `####` 小节补。**能口述 ≠ 能写代码**，第 3、4、7、12 章建议照着笔记里的代码手敲一遍。

1. **第 2 章**：导入导出的 **7 个设计要素**——幂等 / 汇总 / 格式转换 / 可回收 / 正确性 / 资源消耗 / 监控，各自的反例是什么？"带主键的 insert 是幂等的"为什么成立？
2. **第 2 章**：Flume（`agent/source/channel/sink`）、HDFS File Slurper、Sqoop 三条链路各自的适用面？Oozie 在这条链路上负责什么？
3. **第 2 章**：`OutputCommitter` 的三步提交与 `_temporary/<attempt-id>`、`_SUCCESS` 的关系？为什么"直接写 HDFS 输出目录"是错的？
4. **第 3 章**：`InputFormat` / `[[RecordReader]]` 的分工？一次 `nextKeyValue()` 走到 `map()` 的完整调用链？
5. **第 3 章**：XML / JSON 各自用什么 `InputFormat`？Mahout `XmlInputFormat` 的起止标签配置、`LzoJsonInputFormat` 为什么要配 `.index`？
6. **第 3 章**：SequenceFile 的三种压缩类型与 ~6KB sync marker？Protocol Buffers / Thrift 为什么必须走 Elephant Bird + LZOP？Avro 靠什么做到**可切分**与**schema 演进**（`aliases` + `default`）？
7. **第 3 章**：自定义 CSV `InputFormat` / `OutputFormat` 各要重写什么？`output committing` 为什么是第 3 章的压轴？
8. **第 4 章**：**join 三策略**（repartition / replicated / semi-join）的适用场景与代价？优化 repartition join 为什么必须做**二次排序**？
9. **第 4 章**：二次排序的三件套——`Partitioner`（自然键）/ Sort Comparator（组合键）/ Grouping Comparator（自然键），对应的三个配置项名字？
10. **第 4 章**：全排序为什么需要 `TotalOrderPartitioner` + `InputSampler.RandomSampler`？分区文件里存的是什么？
11. **第 4 章**：蓄水池抽样的替换概率 `k/j`？四个配置项（`reservoir.*`）默认值是多少？
12. **第 5 章**：**小文件问题** 的解法为什么是"用 Avro 打包（filename:String + contents:byte[]）"？压缩编解码器的四条选型标准？
13. **第 5 章**：LZOP 可切分的三件套（`.index` / `LzoTextInputFormat` / `.lzo_deflate` 命名规则）？
14. **第 6 章**：`hadoop job -history` + JobTracker UI 计数器里，判断 map/reduce 端问题各看哪几个计数器？吞吐量的算法是什么？
15. **第 6 章**：`vmstat` / `iostat` / `sar -n DEV` / `hdparm` / `ethtool` 各自看什么指标（`r`/`cs`/`si`/`so`、`await`/`svctm`/`%util`）？
16. **第 6 章**：combiner 为什么要求**结合律 + 交换律**？`RawComparator` 为什么要在字节层比较？**数据倾斜** 两类（频率 / 大小）各自的缓解手段？
17. **第 7 章**：图算法在 MapReduce 里的**迭代模板**是什么（map 一边重发图结构一边传播状态、reduce 聚合重建、计数器驱动终止）？
18. **第 7 章**：最短路径里 `Node.INFINITE` 与 backpointer 怎么维护？FoF 里 value=1 / value=2 分别代表什么？PageRank 的 `d=0.85`、`CONVERGENCE_SCALING_FACTOR=1000.0` 各起什么作用？
19. **第 7 章**：Bloom filter 为什么**只可能假阳性、不可能假阴性**？为什么 `add`/`membershipTest` 要在 `close()` 里输出而不是 `map()` 里？
20. **第 11 章**：Pig 的 4 种 UDF 与对应操作符？`LoadMetadata.getSchema()` 解决什么问题？`IsPrivateIP` 为什么把 IP 转 long 再比较？
21. **第 12 章**：Crunch 的 `DoFn` 四个方法调用时机？成员为什么必须序列化、`transient` 字段在哪里初始化？`groupByKey()` 为什么是"有没有 reduce"的开关？
22. **第 12 章**：`Join.join` 两个参数谁小谁在前？返回类型？`materialize()` 与 `pipeline.done()` 的区别？Cascading 的 tuple / pipe / tap 各是什么？
23. **第 13 章**：MRUnit 四类 driver 的能力边界？为什么推出了 `LocalJobRunner`？`LocalJobRunner` 的两条限制？
24. **第 13 章**：调试决策树六问分别指向什么嫌疑对象？定位坏 split 的关键配置与 `split.info` 内容？6 条反模式（缓存过多 / 记录太大 / 外部资源 / **推测执行** / 坏输入 / 计数器太多）？

> [!warning] 全书的三个"反派"
> **小文件问题**（第 3、5、6 章）、**数据倾斜**（第 4、6 章）、**shuffle 代价**（第 4、6 章）——**每遇到一个新技术点，都问一句：它对这三个问题分别有什么影响？**

## 相关笔记

- **计算框架**：[[MapReduce]] · **Pig** · **Crunch** · **Cascading**
- **存储与格式**：**HDFS** · **NameNode** · **Avro** · **InputFormat** · **RecordReader** · **OutputFormat**
- **工程实践**：**小文件问题** · **数据倾斜** · **推测执行** · **DistributedCache** · [[单元测试]] · **JobTracker**
- **本笔记同目录**：`Hadoop硬实战/附录B.md`（原书附录，本轮未改动）
- **上游语料**：`corpus/` 下 9 个章节抽取文件（见 frontmatter `source`）

> [!info] 本笔记的边界
> 覆盖原书第 2、3、4、5、6、7、11、12、13 章共 9 章；**第 1、8、9、10 章语料缺失，未补写**。文中所有 `[!warning] 原文笔误` 均为**对原书/语料错误的如实标注**，复习时请以正确写法为准。
