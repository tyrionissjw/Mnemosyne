---
title: "Hadoop MapReduce（Hadoop技术内幕：深入解析MapReduce架构设计与实现原理）"
source: "d02f078147f9db65.txt; 3bb69b7146c1f89b.txt; 00e654387d281bfe.txt; 3a98f230c9e6e84e.txt; d9a38050a5635b6a.txt; 4ddfd56c66ce2425.txt; 2d0b45b0e5a1d54f.txt; 05b4b152b7c6f164.txt; 92a1a5a4515b83b4.txt; eeb261048efdd8f2.txt; 64a4ffbf4538e979.txt"
author: "董西成"
tags:
  - 大数据/ Hadoop
  - 大数据/MapReduce
  - 分布式系统/源码剖析
  - 分布式系统/RPC
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 173935
---

# Hadoop MapReduce（Hadoop技术内幕：深入解析MapReduce架构设计与实现原理）

> [!abstract] 全书主线
> 一本书回答三个递进的问题：**怎么跑起来**（第 1 章环境搭建）→ **它是什么、怎么写**（第 2-3 章[[MapReduce]]设计原理 + 编程模型）→ **它内部到底怎么跑**（第 4-8 章 [[RPC]] → 作业提交 → **JobTracker** → **TaskTracker** → Task 运行，这是全书最硬的部分）→ **怎么跑得更好/更公平/更安全**（第 9-11 章性能调优、**作业调度**、**Kerberos**安全）。
> 全书的"隐藏主角"是两个**贯穿所有章节的抽象**：
> 1. **作业的两级拆解**：`Job` → `Task`（[[MapReduce]] 的 `map`/`reduce` 任务）→ `TaskAttempt`（一次运行尝试）。所有容错、推测执行、调度都是围绕 **Task / TaskAttempt 两级**做的。
> 2. **三层通信骨架**：[[RPC]]（Hadoop 自己实现的 IPC）是 JobTracker↔TaskTracker 的心跳与命令通道，**Shuffle** 是 map 端输出到 reduce 端输入的数据通道，两者性质完全不同，别混。
>
> 版本坐标：全书基于 **Hadoop 1.x（书中实操用 hadoop-1.2.1）**，即经典的 **JobTracker / TaskTracker 架构**（不是 YARN）。书中出现的 `mapred.job.tracker`、**JobTracker**、**TaskTracker**、`JobInProgress`、`TaskInProgress` 都是 1.x 的类名。

> [!tip] 复习路线建议
> - **第一轮**：第 2、3 章（概念 + 编程模型）——能手写 WordCount 并说清 `InputSplit` → `RecordReader` → `map` → `[[Shuffle]]` → `reduce` 的数据流。
> - **第二轮**：第 5-8 章（源码）——能口述一次作业从 `JobClient.submitJob()` 到 Task 跑完的完整调用链，这是面试与排障的核心。
> - **第三轮**：第 9-11 章（调参 / 调度器 / 安全）——需要时能直接翻到具体配置项的默认值与副作用。
> - 第 1 章当成"环境操作手册"，动手搭一遍比背诵有用。

---

## 目录概览

| 章 | 主题 | 一句话要点 |
|---|---|---|
| 第 1 章 | 环境搭建 | 三种部署模式 + 5 个守护进程 + 起停顺序 + WordCount 验证 |
| 第 2 章 | MapReduce 设计原理和基本架构 | 分而治之 + 抽象成 `map`/`reduce` + 1.x 的 Client/JobTracker/TaskTracker/Task 四件套 |
| 第 3 章 | MapReduce 编程模型 | `InputFormat`→`InputSplit`→`RecordReader`→`Mapper`→`Partitioner`→`Shuffle`/`Sort`→`Reducer`→`OutputFormat` 全链路 |
| 第 4 章 | Hadoop [[RPC]] 框架解析 | 动态代理 + `VersionedProtocol` + `Client`/`Server` + 序列化 `Writable` |
| 第 5 章 | 作业提交与初始化过程分析 | `JobClient.submitJob` 上传资源到 HDFS → `JobTracker` 建 `JobInProgress` → 创建 `TaskInProgress` |
| 第 6 章 | **JobTracker** 内部实现剖析 | 作业/任务两级管理、心跳驱动调度、作业状态机、容错与恢复 |
| 第 7 章 | **TaskTracker** 内部实现剖析 | 心跳上报资源、拉取命令、启动 JVM、资源隔离、健康检测 |
| 第 8 章 | Task 运行过程分析 | `MapTask`/`ReduceTask` 的 `run()`、**Shuffle** 三阶段、任务容错与推测执行 |
| 第 9 章 | Hadoop 性能调优 | 从"硬件/操作系统/参数/应用层"几层调，重点在 map/reduce 端缓冲与 **Shuffle** 参数 |
| 第 10 章 | Hadoop 多用户**作业调度**器 | FIFO → Capacity Scheduler → Fair Scheduler 的演进与对比 |
| 第 11 章 | Hadoop 安全机制 | 从"无安全"到 **Kerberos** + Delegation Token + 任务隔离的完整方案 |

---

## 第一部分 环境搭建

### 第 1 章 环境搭建

> [!tip] 本章定位
> 操作章。目标只有一个：**把一套能跑 WordCount 的 Hadoop 1.x 集群搭起来，并知道每个守护进程是谁、在哪、怎么启停、日志在哪**。
> 本章全部基于 **hadoop-1.2.1**（`/opt/modules/hadoop-1.2.1`），主机名示例 `hadoop-master`，IP 示例 `192.168.88.145`。

#### 1.1 三种部署模式

| 模式 | 守护进程 | JVM | 文件系统 | 用途 |
|---|---|---|---|---|
| **本地模式**（local） | **没有守护进程** | 只有 **1 个 JVM** | **不使用 HDFS**，用本地文件系统 | 调试 |
| **伪分布式模式**（pseudo-distributed） | 5 个守护进程全在**一台机器**上 | 每个守护进程**各自一个独立 JVM** | 使用 **HDFS**，但集群只有一个节点，所以 **块只有 1 个副本** | 调试 |
| **完全分布式模式** | 分布在多台机器 | 每台机器各自 JVM | HDFS | 真实生产环境 |

> [!warning] 易错点：本地模式是 Hadoop 的默认配置
> **Hadoop 默认就是本地模式**——三个配置文件（`core-site.xml` / `hdfs-site.xml` / `mapred-site.xml`）**均为空**时即为本地模式。此时：
> - 使用**本地文件系统**而非 HDFS；
> - **Map 和 Reduce 任务作为同一进程的不同部分执行**（不是跨进程，更不是跨节点）。
>
> 排查"为什么我的 MR 程序没走 HDFS / 没在集群上跑"时，**第一个要看的就是这三个配置文件是不是空的**。

> [!note] 伪分布式的关键特征
> 虽然只有一台机器，但 **jobs 仍由 JobTracker 服务管理**，是**独立进程**。这正是伪分布式能用来调试集群行为（而不是本地模式那种单进程）的原因。

#### 1.2 本地模式部署步骤

| 步骤 | 操作 | 命令 / 内容 |
|---|---|---|
| ① 设置 Hadoop 用户无密码 Root | 放开 sudoers 写权限 → 首行追加 → 收回写权限 | `chmod u+w /etc/sudoers`<br>`vim /etc/sudoers` 首行加 `Hadoop ALL=(root)NOPASSWD:ALL`<br>`chmod u-w /etc/sudoers` |
| ② 验证 | 不提示密码即为成功 | `sudo service iptables status` |
| ③ 设置 `HADOOP_HOME` | 改 `/etc/profile` | `export HADOOP_HOME=/opt/modules/hadoop-1.2.1`<br>`export PATH=$JAVA_HOME/bin:$HADOOP_HOME/bin:$PATH` |
| ④ 验证 | 键入 `hadoop` 看是否有反应 | `hadoop` |
| ⑤ 指定 JAVA_HOME | 改 `Hadoop/conf/hadoop-env.sh` 中的 `JAVA_HOME` | — |
| ⑥ 跑示例程序验证 | 准备输入 → 执行 grep → 看输出 | 见下 |

**本地模式的验证程序（grep 示例）**：

```bash
# 准备输入：把 conf 下所有 xml 拷进 /opt/data/input
mkdir -p /opt/data/input
cp $HADOOP_HOME/conf/*.xml /opt/data/input

# 运行：统计命名为 dfs*.xml 的 xml 文件有几个
hadoop jar hadoop-examples-1.2.1.jar grep /opt/data/input /opt/data/output 'dfs[a-z.]+'

# 查看结果
cd /opt/data/output && more part-00000
# 输出：1    dfsadmin   → 即 dfs 开头的 xml 有 1 个
```

> [!note] 这个 grep 示例说明了什么
> `hadoop jar` 后面的三个参数依次是：**输入路径 / 输出路径 / 要匹配的正则表达式**。它统计的是"**有多少个文件**匹配到这个正则"（注意不是词频），所以输出是 `1  dfsadmin` 这种"计数 + 关键词"的形式。

#### 1.3 伪分布式部署：前置系统配置

| # | 项目 | 检查 / 命令 | 要点 |
|---|---|---|---|
| 1 | 关闭防火墙 | `service iptables status` 查；`service iptables stop`（**即时生效**）+ `chkconfig iptables off`（**永久生效**） | 两个都要做，只 stop 重启后会复活 |
| | 禁用 SELinux | `more /etc/sysconfig/selinux` 看 `SELINUX=enforcing` → 改为 `SELINUX=disabled` | `enforcing` 表示**没有禁用** |
| 2 | 静态 IP | `more /etc/sysconfig/network-scripts/ifcfg-eth0` 看 `IPADDR=192.168.88.145` | 必须是静态 IP，DHCP 会导致集群漂移 |
| 3 | 主机名 | `hostname` 查看；改则 `vi /etc/sysconfig/network` | 示例主机名 `hadoop-master` |
| 4 | IP 与 HOST 绑定 | `more /etc/hosts` 中应有 `192.168.88.145 hadoop-master` | **没绑定会导致守护进程互相连不上** |
| 5 | SSH 无密钥登录 | 见 1.4 | **Hadoop 管理层与应用层通信使用 SSH** |

#### 1.4 配置 SSH 无密钥登录通道

> [!note] 为什么要配 SSH 免密
> 因为 **Hadoop 的管理层和应用层通信时使用 SSH**。不配的话，**每次通信都要输入密码**，脚本化的 `start-dfs.sh` / `start-mapred.sh` 根本跑不起来。

```bash
# ① 生成密钥对（提示全部回车忽略）
ssh-keygen -t rsa
# 生成 ~/.ssh/id_rsa（私钥）与 ~/.ssh/id_rsa.pub（公钥）

# ② 把公钥追加进授权文件
cp ~/.ssh/id_rsa.pub ~/.ssh/authorized_keys
# 注意：生成的 authorized_keys 权限必须是 644

# ③ 验证
ssh localhost        # 第一次会提示输入 yes；成功后提示符变为 Hadoop@hadoop-master
exit                 # 退出后 ~/.ssh 下会多出 known_hosts
```

- `known_hosts` 的作用：**记录哪些主机已经连入过 localhost**，下次再连就不需要输入密码。
- 依次把 `hadoop-master` 等各主机用 `ssh xx` 加进 `known_hosts`。

> [!warning] 易错点：`authorized_keys` 权限必须是 644
> 权限不对 SSH 会**静默退回密码认证**，表现为"明明配了免密还是要输密码"。

#### 1.5 伪分布式部署：配置文件

> [!info] 建议复习原书图表：第 1 章 — 配置文件与守护进程对应关系
> 一句话概括：`masters` 文件配置 **SecondaryNameNode** 的位置，`slaves` 文件配置 **DataNode 和 TaskTracker** 的位置；
> 核心结论是**四个配置文件 + 两个主机列表文件 = 5 个守护进程全部就位**，缺一个文件对应的进程就起不来。

**① `core-site.xml`**

```xml
<configuration>
  <!-- Namenode 的主机名和端口号 -->
  <property>
    <name>fs.default.name</name>
    <value>hdfs://hadoop-master:9000</value>
  </property>
  <!-- 临时目录 -->
  <property>
    <name>hadoop.tmp.dir</name>
    <value>/opt/data/tmp</value>
  </property>
</configuration>
```

**② `mapred-site.xml`**

```xml
<configuration>
  <!-- JobTracker 的主机名和端口号 -->
  <property>
    <name>mapred.job.tracker</name>
    <value>hadoop-master:9001</value>
  </property>
</configuration>
```

**③ `hdfs-site.xml`**

```xml
<configuration>
  <property>
    <name>dfs.replication</name>
    <value>1</value>          <!-- 伪分布式只有 1 个节点，副本只能是 1 -->
  </property>
  <property>
    <name>dfs.permissions</name>
    <value>false</value>      <!-- 关闭权限检查，方便调试 -->
  </property>
</configuration>
```

**④ `masters`**：`hadoop-master` —— 配置 **SecondaryNameNode** 的位置。
**⑤ `slaves`**：`hadoop-master` —— 配置 **DataNode 和 TaskTracker** 的位置。

> [!warning] 原文笔误标注
> 语料中 `mapred-site.xml` 的 `value` 闭合标签写成了 `<value>`（应为 `</value>`），即 `<value>hadoop-master:9001<value>`。此处按正确 XML 记。另外语料中 `/etc/profie`、`hadoop-evn.sh` 均为拼写笔误（应为 `/etc/profile`、`hadoop-env.sh`）。

| 端口 | 服务 | 用途 |
|---|---|---|
| **9000** | NameNode（`fs.default.name`） | HDFS RPC |
| **9001** | JobTracker（`mapred.job.tracker`） | MapReduce RPC |
| **50070** | NameNode Web UI | 浏览 HDFS 文件系统 |
| **50030** | JobTracker Web UI | 监控作业运行进度 |

#### 1.6 格式化 NameNode 与启动

```bash
# 格式化（注意：不是 ./hadoop namenode -format）
hadoop namenode -format        # 无报错即成功

# 启动 HDFS
start-dfs.sh
# 输出顺序：starting namenode → starting datanode → starting secondarynamenode

# 启动 MapReduce
start-mapred.sh
# 输出顺序：starting jobtracker → starting tasktracker
```

**验证三板斧**：

```bash
jps      # 查看 java 进程
```

期望看到（PID 只是示例）：

```
5552 Jps
5480 SecondaryNameNode
5340 DataNode
5222 NameNode
```

- 浏览器访问 `http://hadoop-master:50070/` —— 能打开说明 **HDFS 启动成功**。
- 浏览器访问 `http://hadoop-master:50030/` —— 能打开说明 **MapReduce（JobTracker）启动成功**。

> [!warning] 关闭顺序与启动顺序
> 语料明确：**`start-dfs.sh` 的关闭顺序与启动顺序相同**（namenode→datanode→secondarynamenode），`start-mapred.sh` 同理（jobtracker→tasktracker）。
> 但 **`stop-all.sh` 的整体顺序是相反的**：`jobtracker → tasktracker → namenode → datanode → secondarynamenode`（先停计算层，再停存储层）。这一点和"dfs 单独停止时顺序同启动"并不矛盾，注意区分"整个集群"和"单个子系统"两个层面。

#### 1.7 日志体系

| 类型 | 文件后缀 | 内容 | 配置位置 | 保留 |
|---|---|---|---|---|
| log4j 日志 | `.log` | **内容比较全面** | `conf/log4j.properties` | — |
| 标准输出/错误 | `.out` | **内容比较少**，只记录标识输出和标准错误 | `hadoop-env.sh` | **默认保留最新的 5 个** |

**文件名解析**（以 `hadoop-Hadoop-datanode-hadoop-master.log` 为例）：

| 片段 | 含义 |
|---|---|
| `hadoop-` | 框架名称 |
| `Hadoop-` | **启动守护进程的用户名** |
| `datanode-` | **守护进程的名称** |
| `hadoop-master` | **运行守护进程的主机名称** |

> [!tip] 排障提示
> 先看 `.out`（短，能快速定位启动期崩溃，如端口占用、JAVA_HOME 未设），再看 `.log`（全，定位运行期异常）。

#### 1.8 Hadoop 启动和停止的三种方式

| 方式 | 命令 | 说明 |
|---|---|---|
| ① 分别启动 HDFS 和 MapReduce | `start-dfs.sh` / `start-mapred.sh`<br>`stop-dfs.sh` / `stop-mapred.sh` | **最推荐**；`start-dfs.sh` **必须在 dfs 主节点上执行**；可用 `--config $HADOOP_CONF_DIR` 指定 conf 目录 |
| ② 全部启动 / 停止 | `start-all.sh` / `stop-all.sh` | **仅能在主节点上运行**；顺序 `namenode→datanode→secondarynamenode→jobtracker→tasktracker` |
| ③ 逐一启动各守护进程 | 见下 | 顺序**不能改变** |

**方式③ 的逐一启动命令（启动顺序不可变）**：

```bash
hadoop-daemon.sh  start namenode                              # 启动 namenode
hadoop-daemons.sh start datanode                              # 启动 datanode
hadoop-daemons.sh start secondarynamenode --host masters      # 启动 secondarynamenode
hadoop-daemon.sh  start jobtracker                            # 启动 jobtracker
hadoop-daemons.sh start tasktracker                           # 启动 tasktracker
```

- 关闭：`hadoop-daemon.sh stop ...`，顺序反向（`jobtracker→tasktracker→namenode→datanode→secondarynamenode`）。
- **`hadoop-daemon.sh` vs `hadoop-daemons.sh`**：
  - `hadoop-daemon.sh`（**单数**）：启动**单个**守护进程，用于 namenode / jobtracker。
  - `hadoop-daemons.sh`（**复数**）：启动**多个**守护进程，**仅用于 tasktracker、datanode、secondarynamenode**；**在从节点上运行**；分布式环境下用它。
  - `secondarynamenode` 通过 `--host masters` 指定在哪些机器上运行 —— 这正是 **`masters` 文件**的意义所在。

> [!info] `start-dfs.sh` 源码片段揭示的启动顺序（原文保留）
> ```bash
> # start dfs daemons
> # start namenode after datanodes, to minimize time namenode is up w/o data
> # note: datanodes will log connection errors until namenode starts
> "$bin"/hadoop-daemon.sh  --config $HADOOP_CONF_DIR start namenode $nameStartOpt
> "$bin"/hadoop-daemons.sh --config $HADOOP_CONF_DIR start datanode $dataStartOpt
> "$bin"/hadoop-daemons.sh --config $HADOOP_CONF_DIR --hosts masters start secondarynamenode
> ```
> 核心结论：**脚本里先写 namenode 再写 datanode**，所以"先起 DataNode 会导致其日志一直刷连接 NameNode 失败"是**预期内的正常现象**，不是故障。

#### 1.9 环境测试：HDFS 与 MapReduce

**① HDFS 测试**

```bash
hadoop --config /opt/modules/hadoop-1.2.1/conf fs -lsr /    # 显示根目录下所有文件夹及文件
# --config 后面是 conf 目录路径，一般可以不加该选项
```

**② MapReduce 测试（WordCount）—— 标准四步**

```bash
# a. 在 Hadoop 数据目录 /opt/data 下创建 /wc、/wc/input
hadoop fs -mkdir /wc/input

# b. 上传输入文件（Hadoop 配置文件）
hadoop fs -put /opt/modules/hadoop-1.2.1/conf/*.xml /wc/input

# c. 执行 WordCount
hadoop jar hadoop-examples-1.2.1.jar wordcount \
  hdfs://hadoop-master:9000/opt/data/wc/input \
  hdfs://hadoop-master:9000/opt/data/wc/output/

# d. 查看结果
hadoop fs -text /wc/output/part-xxx
```

> [!warning] 易错点：输出目录必须不存在
> `/wc/output/` 这个文件夹**不能预先存在，否则报错**（`Output directory already exists`）。这是 [[MapReduce]] 防止覆盖已有结果的保护机制，也是初学时最高频的报错。

> [!info] 两个 Web UI 的分工
> - **50030（JobTracker）**：**监控运行进度**（作业/任务的百分比、成功失败）。
> - **50070（NameNode）**：**查看运行结果**（Browse the filesystem → 找到输出目录 → 打开 `part-r-xxxxx`）。

#### 1.10 杀死一个正在运行的作业

```bash
# 列出任务列表
$ hadoop job -list
10 jobs currently running
JobId                    State  StartTime       UserName  Priority  SchedulingInfo
job_201212111628_11166   1      1375083632268   dbs       NORMAL    NA

# 杀掉指定作业
$ hadoop job -kill job_201212111628_11166
```

> [!note] JobId 格式速记
> `job_201212111628_11166` = `job_` + **JobTracker 启动时间**（2012-12-11 16:28）+ **该 JobTracker 生命周期内的作业序号**（11166）。
> 这个 ID 结构是 1.x 的约定，**从 JobId 就能反推出作业是在哪一代 JobTracker 上提交的**——JobTracker 重启后序号会重新从 1 开始，而时间戳前缀会变。

> [!question] 第 1 章自测
> 1. 三种部署模式各自的守护进程数、JVM 数、文件系统分别是什么？默认模式是哪个？
> 2. `masters` 和 `slaves` 两个文件各决定哪些守护进程的位置？
> 3. 50030 与 50070 分别看什么？
> 4. `hadoop-daemon.sh` 与 `hadoop-daemons.sh` 的区别与各自适用对象？
> 5. WordCount 报"输出目录已存在"怎么办？

## 第二部分 原理与架构

### 第 2 章 MapReduce 设计原理和基本架构

> [!tip] 本章定位
> 承上启下的**框架章**。三个核心产出：
> 1. 记住 [[MapReduce]] 的**定义**：**分布式计算框架 = 编程模型 + 运行时环境**。
> 2. 记住 **5 个可编程组件**：`InputFormat`、`Mapper`、`Partitioner`、`Reducer`、`OutputFormat`。
> 3. 记住 **1.x 四件套架构**：Client / JobTracker / TaskScheduler / TaskTracker / Task，以及 `slot`、`split` 两个核心资源概念。

> [!abstract] 章主线
> **MapReduce 是一个分布式计算框架，主要由两部分组成：编程模型和运行时环境。**
> - **编程模型**：为用户提供**非常易用的编程接口**，用户**只需像编写串行程序一样实现几个简单函数**即可实现分布式程序，其余（并行化、容错、数据分发、负载均衡）由框架完成。
> - **运行时环境**：负责把上述函数真正跑在集群上。

#### 2.1 Hadoop 发展史

##### 2.1.1 Apache 的版本发布方式

| 概念 | 含义 |
|---|---|
| **trunk** | 主代码线，**所有基础特性均被添加到 trunk** |
| **candidate release**（候选发布版本） | 需要开发某个重要特性时，**专门从主代码线延伸出的分支**；该分支**专注开发该特性，不再加入其他特性** |
| **release version**（发布版） | 待**基本 bug 修复后，投票决定**是否对外公布；通过后**将该特性合并到主代码** |

> [!note] 关键结论
> Apache **以特性为准延伸新的分支**——这解释了为什么 Hadoop 会有那么多"独立产生的新版本"，以及为什么不同版本间特性差异大（每个分支只带一个主特性）。

##### 2.1.2 Apache Hadoop 新版本特性

| 特性 | 内容 | 解决什么问题 |
|---|---|---|
| **Append** | HDFS 追加文件内容 | HDFS 最初只为 [[MapReduce]] 设计，**只需写一次、之后只读**；后来有了追加需求 |
| **HDFS RAID** | 在 HDFS 上构建新的分布式文件系统 **DRFS（Distributed Raid FileSystem）**，采用 **Erasure Codes（纠删码）** | **减少副本数并保持同样可用性**，从而**节省大量空间** |
| **Symlink** | 让 HDFS 支持符号链接 | 目录组织灵活性 |
| **Security** | 基于 **Kerberos 和 Deletion Token** 的安全认证与授权机制 | 见第 11 章 |
| **MRv1** | **第一代 MapReduce 计算框架** = 编程模型 + 运行时环境（JobTracker + TaskTracker） | — |
| **MRv2 / YARN** | 全新资源管理框架，把 JobTracker 的**资源管理**与**作业控制**拆开：`ResourceManager`（所有应用程序的资源分配）+ `ApplicationMaster`（**仅负责管理一个应用程序**） | 解决 MRv1 的不足（JobTracker 单点、职责耦合） |
| **NameNode Federation** | 把 NameNode **横向扩展为多个**，**每个 NameNode 负责管理一部分目录** | 解决 **NameNode 内存约束限制扩展性**的问题 |
| **NameNode HA** | 高可用 | 解决 NameNode **单点故障** |

> [!note] MRv1 的定义（原话，必背）
> 基本编程模型：将问题抽象为 **Map 和 Reduce 两个阶段**。
> - **Map 阶段**：将输入数据解析成 key/value，**迭代调用 `map()` 函数**处理，再以 key/value 形式**输出到本地磁盘**。
> - **Reduce 阶段**：将 **key 相同的 value 进行规约**处理，并将**最终结果写到 HDFS**。
> - 运行时环境由两类服务组成：**JobTracker**（资源管理和所有作业控制）+ **TaskTracker**（接收 JobTracker 命令并执行）。

> [!warning] 易错点：Map 输出写本地磁盘，Reduce 输出写 HDFS
> 这是 1.x 最容易记混的一条：**map 的中间结果落在本地磁盘（不是 HDFS）**，只有 **reduce 的最终结果才写 HDFS**。
> 后果：map 输出**不享受 HDFS 的副本保护**，一旦所在节点磁盘故障，只能靠**重跑该 map task**恢复。

##### 2.1.3 Hadoop 版本脉络

| 系列 | 版本 | 说明 |
|---|---|---|
| **经典版本** | `0.20.2` → `1.0.0`（**第一个正式版本**）→ `1.0.3` / `1.0.4`（**应用最多版本**） | 即 MRv1 主线，本书所用分支 |
| **分支版本** | `0.23.0`（**YARN 框架**）→ `0.23.1`（最新） | **与 2.x 的区别：没有 HDFS 的 HA 和 Federation 特性** |
| **2.x 版本** | `2.0.x`（**alpha**）、`2.1.x`（**beta**）、`2.2.0` / `2.3.0` / `2.3.4`（**正式版，可用于实际生产环境**） | **1.x 版本与 0.23.0 版本系列的合并** |

#### 2.2 Hadoop MapReduce 设计目标

| 目标 | 具体含义 |
|---|---|
| **① 易于编程** | 传统分布式程序（**MPI**）非常复杂，用户需要关注大量细节。Hadoop 把**所有并行程序均需关注的细节抽象成公共模块并由系统实现**，用户只需关注自己的逻辑 |
| **② 良好扩展性** | 可**横向扩展**（加机器） |
| **③ 高容错性** | 失败自动转移（详见 2.5、第 6 章） |
| **④ 移动计算而非移动数据** | **尽可能把计算移到数据端，而不是把数据移到计算端** |
| **⑤ 批处理定位** | MapReduce 是**基于批处理的架构** |

> [!warning] 易错点：MapReduce 不适合什么
> - **不适合需要实时访问数据的场景**（批处理 → 高延迟）。
> - **不适合需要全局同步或共享变量的任务** —— 因为 **MapReduce 是无共享（share-nothing）结构**。
>
> 这条"无共享"是理解很多限制的钥匙：**task 之间不能通信、没有全局状态**，所以迭代式算法（每层依赖上一层输出）只能靠**串联多个作业 + 用 HDFS 当交换介质**来凑。

> [!info] 建议复习原书图表：第 2 章 - MapReduce 设计目标示意（语料无页码标记）
> 一句话概括：把"易于编程 / 扩展性 / 容错 / 计算向数据靠拢"四项目标放在同一张图里；
> 核心结论是**④"移动计算比移动数据更划算"是 Hadoop 一切数据本地性优化的出发点**（调度选 task 时优先选数据在本节点的，见 2.5、6.x）。

#### 2.3 MapReduce 编程模型概述

##### 2.3.1 MapReduce 编程模型简介

**两阶段模型**：

| 阶段 | 输入 | 处理 | 输出 | 落地位置 |
|---|---|---|---|---|
| **Map** | key/value | 迭代调用 `map()` | **另外一些 key/value**（中间输出） | **本地磁盘** |
| **框架自动聚集** | — | 按 key 聚集，**默认对 key 哈希取模**（**用户可设定聚集策略**） | key 相同的数据统一交给同一个 `reduce()` | — |
| **Reduce** | `key` + 对应的 value 集合 | 合并相同 key 的 value | 最终 key/value | **HDFS** |

**WordCount 伪代码（原书形式，必背）**：

```java
// Map 部分
// key: 字符串偏移量   value: 一行字符串内容
map(String key, String value):
    words = SplitIntoTokens(value);      // 将字符串分割成单词
    for each word w in words:
        EmitIntermediate(w, "1");

// Reduce 部分
// key: 一个单词   values：该单词出现次数（迭代器）
reduce(String key, Iterator values):
    int result = 0
    for each v in values:
        result += StringToInt(v);
    Emit(key, IntToString(result));
```

**作业执行过程（口述版）**：

1. Hadoop 把输入数据**切分成若干输入分片（split）**，**每个 split 交给一个 Map Task** 处理。
2. MapTask 不断从对应 split 中**解析出一个个 key/value**，调用 `map()` 处理。
3. 处理完后，**根据 Reduce Task 个数将结果分为若干分片（partition）**写到本地磁盘。
4. 每个 **Reduce Task 从每个 Map Task 上读取属于自己的那个 partition**。
5. 使用**基于排序的方法将 key 相同的数据聚集在一起**，调用 `reduce()` 处理，结果输出到文件。

> [!warning] 易错点：伪代码"少了三步"
> 上面的伪代码只是**逻辑骨架**，真实作业还需要三步，由 **3 个可配置组件**完成（WordCount 用默认实现）：
> | 缺失步骤 | 对应组件 |
> |---|---|
> | a. 指定输入文件格式：把输入切分成若干 split，并把 split 中数据解析成 `map()` 要求的 key/value（**map 输入前的工作**） | `InputFormat` |
> | b. 决定 `map()` 产生的每个 key/value **发给哪个 Reduce Task** | `Partitioner` |
> | c. 指定输出格式：每个 key/value **以何种形式保存到输出文件** | `OutputFormat` |
>
> 加上 `Mapper` 和 `Reducer`，即 **MapReduce 对外提供的 5 个可编程组件**：**`InputFormat`、`Mapper`、`Partitioner`、`Reducer`、`OutputFormat`**。

##### 2.3.2 MapReduce 编程实例

> [!note] 语料编号说明
> 语料此处标题写作「2.3 MapReduce编程实例」，与 2.3 重号；按原书目录应为 **2.3.2**。这里按 2.3.2 编排，未折叠内容。

**MapReduce 能解决的问题的共同特点**：**任务可以被分解成多个子问题，且这些子问题相对独立、彼此之间不会有牵制**，并行处理完子问题后任务即被解决。

**三个典型复杂应用**：

| 应用 | 分解方式 |
|---|---|
| **Top K 问题**（统计出现频率最高的前 K 个） | 拆成**两个作业**：① 词频统计（典型 WordCount）；② 找出频率最高的 K 个。**第二个作业依赖第一个作业的输出**。第二个作业的做法：`map()` 输出**本分片的前 K 个高频词**，`reduce()` **汇总每个 Map 任务得到的前 K 个**，再输出全局的前 K 个 |
| **K-means 聚类** | 基于距离的聚类算法，**距离越近相似性越大**。输入正整数 K 和 N 个对象 → 随机选 K 个初始中心点 → 迭代至终止（**达到迭代次数上限** 或 **数据点到中心点距离的平方和最小**）。第 1 轮：`map()` 计算每个对象到各中心点距离，选最近的 `center_point`，输出 `<center_point, object>`；`reduce()` 计算每个聚类中对象的距离均值，**把 K 个均值作为下一轮初始中心点** |
| **贝叶斯分类** | 两阶段：**训练样本**（3 个作业）+ **分类**（1 个作业）。见下表 |

**贝叶斯分类的 4 个作业拆解**（原书数据流图，建议默写）：

| 作业 | 作用 | 备注 |
|---|---|---|
| `ExtractJob` | **抽取文档特征** | **只需 map 任务**（无 reduce） |
| `ClassPriorJob` | 计算**类别的先验概率**：统计每个类别中文档数目 → 算类别概率 | 类似 WordCount |
| `ConditionalProbilityJob` | 计算**单词的条件概率**：统计 `<label, word>` 在所有文档出现的次数 | 类似 WordCount |
| `PredictJob` | **分类**：`map()` 计算待分类文档属于每个类别的概率；`reduce()` 找出概率最高的类别，输出 `<docid, label>` | 依赖前 3 个作业的输出 |

数据流：`Training Document → ExtractJob → {ClassPriorJob, ConditionalProbilityJob}`，再与 `New Doc` 一起进 `PredictJob → labeled Doc`。

**MapReduce 难以解决的问题**：

| 问题 | 为什么难 |
|---|---|
| **Fibonacci 数值问题** | **下一个结果依赖上一个计算结果**，无法划分为若干不相干的子问题（**串行依赖**） |
| **层次聚类法** | 同样存在层次间的强依赖 |

> [!note] 判断口诀
> 能并行 ⟺ **子问题之间无牵制**。凡是"下一步要等上一步的结果"的（Fibonacci、层次聚类、迭代式图算法），MapReduce 就要靠**多个作业串联**硬凑，代价是每轮都要读写 HDFS。

##### 2.3.3 map 与 reduce 的函数签名（补充，原书"补充"小节）

```text
map(key1, value1) ────────────> list(key2, value2)
      ↑                                  ↑
 输入的键/值对代表"逻辑记录"       对于每个输入的键/值对，map 输出 0 个或多个键/值对
 （文件 → 一行；数据库表 → 一行）   （如过滤函数只输出符合条件的；
                                    或"多行化"：一个输入对应多个输出）

reduce(key2, list(value2)) ────> list(key3, value3)
        ↑                                   ↑
 所有 map 输出键为 key2 的值，       与 map 类似，可输出 0 到多个键/值对；
 放在同一个 list 中；                reduce 的输出被写到文件、数据库中
 reduce 函数被每个独特的 map 输出键调用一次
```

> [!info] 建议复习原书图表：第 2 章 - shuffle 与 sort 全流程示意（语料无页码标记）
> 原图示例：`mapper1` 输出 `cat,doc1 / dog,doc1 / hamster,doc1`，`mapper2` 输出 `cat,doc2 / dog,doc2 / chipmunk,doc2 / hamster,doc2` → 经 shuffle+sort → `Reducer1: cat,list(doc1,doc2)`、`Reducer2: chipmunk,list(doc2) + dog,list(doc1,doc2)`、`Reducer3: hamster,list(doc1,doc2)`。
> 核心结论：**shuffle 和 sort 阶段只负责两件事 —— ① 决定哪个 reducer 接收 map 输出的键/值对；② 确保送给 reducer 的键/值对是按键排序的。**

##### 2.3.4 完整实例：用 MapReduce 创建倒排索引（Inverted Index）

| 项目 | 内容 |
|---|---|
| **为什么适合 MapReduce** | 可以**并行创建索引**；输入是文本文件，输出是元组列表，每个元组 = **一个数据 + 包含该数据的文件列表** |
| **常规方法的缺陷** | 需要在**内存中执行连接（join）**操作，**数据量大时会耗尽内存** |
| **MapReduce 的做法** | **标记每行 → 生成每行只含一个数据的中间文件 → 对中间文件排序 → 打开所有已排序中间文件 → 对每个单独的数据调用一次函数** |

数据流（原书示例）：

```text
doc1.txt: "cat sat mat"  → mappers → cat,doc1.txt / sat,doc1.txt / mat,doc1.txt
doc2.txt: "cat sat dog"  → mappers → cat,doc2.txt / sat,doc2.txt / dog,doc2.txt
                                        ↓ shuffle + sort（按 key 排序、同 key 归同一 reducer）
part-r-00000 : cat: doc1.txt, doc2.txt
part-r-00001 : sat: doc1.txt, doc2.txt
part-r-00002 : dog: doc2.txt / mat: doc1.txt
```

**核心代码（原书，保留）**：

```java
/*
 ① reducer 需要把每个单词单独显示一行 → map 的输出 key 是"单词"，value 是"文件名（文档ID）"
 ② 扩展 Mapper 时要确定输入/输出键值类型。使用默认 InputFormat：
    它以"输入文件中的字节偏移量"为键，"每行的数据"为值
*/
public static class Map extends Mapper<LongWritable, Text, Text, Text> {
    private Text documentId;          // 文件ID（文件名），以 Text 形式存储
    private Text word = new Text();   // 复用单一 Text 对象，减少对象创建

    // 该方法在 map 方法前调用
    @Override
    protected void setup(Context context) {
        String filename = ((FileSplit) context.getInputSplit()).getPath().getName();
        docuemntId = new Text(filename);   // 注：原书此处拼写为 docuemntId，见下方笔误标注
    }

    // 每行输入调用一次 map
    @Override
    protected void map(LongWritable key, Text value, Context context) {
        for (String token : StringUtils.split(value.toString())) {
            word.set(token);
            context.write(word, documentId);   // 输出：word 为键，文件ID 为值
        }
    }
}

/*
 ① reducer 为每个单词创建单独输出行，并列出包含该单词的文件ID
 ② 与 Map 类一样，定义 reducer 时就要指定输入/输出的键/值类型
*/
public static class Reduce extends Reducer<Text, Text, Text, Text> {
    private Text docIds = new Text();

    // 每个独立的 map 输出键调用一次 reduce；Iterable 允许对同一键的所有值迭代
    public void reduce(Text key, Iterable<Text> values, Context context) {
        HashSet<Text> uniqueDocIds = new HashSet<Text>();
        for (Text docId : values) {
            // 必须 new Text(docId)：MapReduce 在迭代 values 时会复用同一个 Text 对象
            uniqueDocIds.add(new Text(docId));
        }
        docIds.set(new Text(StringUtils.join(uniqueDocIds, ",")));
        context.write(key, docIds);
    }
}
```

**作业驱动（main）**：

```java
Configuration conf = new Configuration();
Job job = new Job(conf);
// 定义哪些 JAR 包需要同步到集群，并在任务中通过 classpath 引入，使 MapReduce 能调用到这些类
job.setJarByClass(InvertedIndexMapReduce.class);
job.setMapperClass(Map.class);
job.setReducerClass(Reduce.class);
// map 输出类型与 reduce 输出类型不同时，必须显式告诉 Hadoop
job.setMapOutputKeyClass(Text.class);
job.setMapOutputValueClass(Text.class);
// 输入：Hadoop 可接收多个输入文件，文件名用逗号隔开
String[] input = {"file1.txt", "file2.txt", ...};
FileInputFormat.setInputPaths(job, StringUtils.join(input, ","));
// 输出目录
Path outputPath = new Path(output);
FileOutputFormat.setOutputPath(job, outputPath);
// 若 HDFS 上已存在该目录则删除，否则这个已存在的目录会导致作业失败
outputPath.getFileSystem(conf).delete(outputPath, true);
job.waitForCompletion(true);
```

**运行与查看**：

```bash
# a. 上传输入到 HDFS
$ hadoop fs -put test-data/ch1/file*.txt /
$ hadoop fs -cat /file1.txt        # cat sat mat
$ hadoop fs -cat /file2.txt        # cat sat dog

# b. 运行
$ bin/run.sh com.xxxx.InvertedIndexMapReduce /file1.txt /file2.txt output

# c. 查看输出
$ hadoop fs -ls output/
output/_SUCCESS
output/_logs
output/part-r-00000
$ hadoop fs -cat output/part-r-00000
cat file2.txt, file1.txt
dog file2.txt
...

# d. 查日志：先从控制台输出找作业 ID
INFO mapred.JobClient: Running job: job_201110271152_0001
```

> [!warning] 原书笔误标注（3 处，均为语料/原书印刷问题，不是我改写的）
> 1. `docuemntId = new Text(filename);` —— 字段名应为 `documentId`（声明处是正确的 `documentId`）。
> 2. `public stati class Reduce` —— 应为 `public static class Reduce`。
> 3. `public void reduce(Text, key, ...)` —— 应为 `reduce(Text key, ...)`；`job.watiForCompletion(true)` 应为 `job.waitForCompletion(true)`；`FileInputFormat.setOutputPath` 应为 `FileOutputFormat.setOutputPath`；`outputPath.getFileSystem(conf).delete(outputPath, ture)` 中 `ture` 应为 `true`。
>
> 另外语料中类名写作 `ConditionalProbilityJob`（少一个 a），与标准拼写 `ConditionalProbabilityJob` 不同，**此处保留语料原文写法**。

> [!warning] 高频易错点：`Iterable` 复用对象
> `for (Text docId : values)` 中，**Hadoop 会在迭代时复用同一个 `Text` 对象**。所以直接 `set.add(docId)` 会全部变成最后一个值，**必须 `new Text(docId)` 拷贝一份**。这是 MapReduce 编程经典的"值复用"陷阱。

> [!note] 输出目录三件套
> 作业成功后输出目录下固定有三个东西：`_SUCCESS`（**成功标志文件**）、`_logs`（**作业日志**）、`part-r-00000`（**结果分片**，其中 `r` 表示 reduce 输出；若只有 map 阶段则是 `part-m-00000`）。**判断作业是否真的成功，看有没有 `_SUCCESS`。**

#### 2.4 Hadoop 基本架构

##### 2.4.1 Hadoop 的两大组成

- Hadoop 由**两部分**组成：**分布式文件系统** + **分布式计算框架 [[MapReduce]]**，且 **MapReduce 构建在分布式文件系统之上**。
- **文件系统是可替换的**：在 Hadoop 中，MapReduce 底层的分布式文件系统是**独立模块**，用户**按规定的一套接口实现自己的分布式文件系统**，再经**简单配置**，存储在该文件系统上的数据**就可以被 MapReduce 处理**。
- **Hadoop 默认使用的分布式文件系统是 HDFS**。

##### 2.4.2 Hadoop MapReduce 架构

> [!info] 建议复习原书图表：第 2 章 - Hadoop MapReduce 基本架构图（语料无页码标记）
> 原图结构：多个 `Client` 并列 → `JobTracker`（旁挂 `TaskScheduler`）→ 通过 **HeartBeat** 连接若干 `TaskTracker`。
> 核心结论两点：**① JobTracker 与 TaskScheduler 是分离的，调度器是可插拔模块；② JobTracker 与 TaskTracker 之间是"心跳"单向驱动的 —— TaskTracker 主动上报，JobTracker 被动在心跳响应里下发命令。**这个"拉（pull）"模型是 1.x 架构的灵魂。

| 组件 | 职责 | 关键细节 |
|---|---|---|
| **Client** | ① 用户编写的 MapReduce 程序**通过 Client 提交到 JobTracker 端**；② 用户通过 Client 提供的接口**查看作业运行状态** | Hadoop 内部用"**作业（Job）**"表示 MapReduce 程序。**一个 MapReduce 程序可以对应若干作业**，而**每个作业会被分解成若干个 Map/Reduce 任务（Task）** |
| **JobTracker** | **主要负责资源监控和作业调度** | ① **监控所有 TaskTracker 与作业的健康状况**，一旦发现失败**将相应任务转移到其他节点**；② **跟踪任务执行进度、资源使用量**，并告诉调度器，调度器在资源空闲时**选择合适的任务使用这些资源**；③ **调度器是可插拔模块**，用户可自己设计 |
| **TaskTracker** | **是一个守护进程** | ① **派生出子进程去执行实际的 map 或 reduce 任务**；② **周期性通过 HeartBeat 汇报**节点资源使用情况与任务运行进度，**同时接收 JobTracker 发来的命令并执行**（启动新任务、杀死任务等）；③ 用 **slot** 划分资源 |
| **Task** | 分 **Map Task** 和 **Reduce Task**，**均由 TaskTracker 启动** | map 任务通常**从 HDFS 读输入，输出写到本地磁盘**；reduce 任务**通过网络读 map 输出，写入 HDFS** |

> [!note] slot 机制（1.x 资源模型的核心，必背）
> - TaskTracker 用 **"slot"** 等量划分本节点上的资源量，**slot 代表计算资源（CPU、内存等）**。
> - **一个 Task 获取到一个 slot 后才有机会运行**；Hadoop 调度器的工作就是**把各 TaskTracker 上的空闲 slot 分配给 Task 使用**。
> - slot 分为 **Map slot** 和 **Reduce slot** 两种，**分别供 Map Task 和 Reduce Task 使用**（**两者不通用**！）。
> - **TaskTracker 通过 slot 数目限定 Task 并发度**。
>
> 局限（理解 YARN 的动机）：**Map slot 和 Reduce slot 互不通用**，会出现"map slot 全满、reduce slot 全空（或反之）"的**资源碎片/饿死**现象。

> [!warning] 易错点：split 与 block 不是一回事
> - **HDFS 以固定大小的 block 为基本单位存储数据**（物理切分）。
> - **MapReduce 的处理单位是 split**（逻辑切分）。
> - **split 是一个逻辑概念，只包含元数据信息**：**数据起始位置、数据长度、数据所在节点**等。
> - **split 的划分方法完全由用户自己决定**（由 `InputFormat` 决定）。
> - **split 决定了 Map Task 的个数** —— 因为**每个 split 交由一个 Map Task 处理**。
>
> 原书图示：一个 HDFS 文件被切成 block1/block2/block3（分布在不同 DataNode 上），而 split1 / split2 是**跨 block 逻辑边界的另一套划分**——二者**不必对齐**。默认 `TextInputFormat` 下通常 1 split ≈ 1 block，但**这是默认行为，不是必然**。

> [!info] 建议复习原书图表：第 2 章 - Map Task 执行过程图 / Reduce Task 执行过程图（语料无页码标记）
> Map 侧：`Input blocks(HDFS) → InputFormat → map() → partition() → Local Storage`。
> Reduce 侧分 **3 个阶段**：**① Shuffle**（从远程节点读 Map Task 中间结果）→ **② Sort**（按 key 对 key/value 排序）→ **③ Reduce**（依次读 `<key, value list>`，调用 `reduce()`，结果存 HDFS）。
> 核心结论：**"Shuffle → Sort → Reduce" 这三段划分是第 8 章 ReduceTask.run() 的主干，务必先记住。**

#### 2.5 MapReduce 作业生命周期

作业运行过程分为 **5 个步骤**（这是第 5-8 章的总纲，必须背）：

| # | 步骤 | 主体 | 要点 |
|---|---|---|---|
| **1** | **作业提交与初始化** | JobClient → JobTracker | JobClient 把**程序 jar 包、作业配置文件**等上传到分布式文件系统（**分片信息文件记录每个输入分片的逻辑位置信息**）→ **通过 [[RPC]] 通知 JobTracker** → JobTracker 由**作业调度模块**初始化：**为作业建一个 `JobInProgress` 对象**跟踪运行情况，**该对象为每个 Task 创建一个 `TaskInProgress` 对象**跟踪每个任务 |
| **2** | **任务调度与监控** | JobTracker / TaskScheduler | 调度器是**可插拔模块**，且为**双层结构：先选作业，再从该作业选任务**；选择任务**重点考虑数据本地性**。此外：① **TaskTracker 或 Task 失败 → 转移计算任务**；② **某个 task 进度远落后于同作业其他 Task → 为之启动一个相同的 Task（推测执行），并选取计算快的那个的结果作为最终结果** |
| **3** | **任务运行环境准备** | TaskTracker | 包括 **JVM 启动和资源隔离**，均由 TaskTracker 实现：**为每个 Task 启动一个独立的 JVM** 以避免不同 Task 相互影响；**使用操作系统进程实现资源隔离**以防止 Task 滥用资源 |
| **4** | **任务执行** | Task → TaskTracker → JobTracker | TaskTracker 准备好环境后启动 Task。**每个 Task 使用 [[RPC]] 汇报给 TaskTracker，再由 TaskTracker 汇报给 JobTracker**（**两级上报，不是 Task 直连 JobTracker**） |
| **5** | **作业完成** | — | **待所有 Task 执行完毕，整个作业执行成功** |

> [!note] 三个对象名要分清（全书高频）
> - `JobInProgress`（**JIP**）：JobTracker 端**作业**的运行时表示，一个作业一个。
> - `TaskInProgress`（**TIP**）：JobTracker 端**任务**的运行时表示，由 JIP 创建，一个 Task 一个。
> - **`TaskAttempt`：同一 Task 的多次运行尝试**（推测执行、失败重试会产生新的 attempt）。第 6-8 章的容错逻辑几乎都围绕"TIP 下挂多个 attempt"展开。

> [!warning] 易错点：双层调度 & 推测执行的"取快者"
> - 调度是**先选作业、再选任务**，不是直接在全局任务池里选。这是 **作业调度**（第 10 章）的基础结构。
> - 推测执行**不是"杀慢的留快的"**，而是**同时跑，谁先完成用谁的结果**（另一个会被 kill）。判据是"**进度远落后于同一作业的其他 Task**"。

> [!question] 第 2 章自测
> 1. "分布式计算框架 = 编程模型 + 运行时环境"，运行时环境在 1.x 里由哪两类服务组成？
> 2. MapReduce 对外提供哪 5 个可编程组件？分别解决伪代码缺的哪一步？
> 3. map 的输出写哪里？reduce 的输出写哪里？
> 4. split 和 block 的区别是什么？谁决定 Map Task 个数？
> 5. slot 是什么？Map slot 和 Reduce slot 能混用吗？
> 6. 作业生命周期 5 个步骤按顺序说出来（含 `JobInProgress` / `TaskInProgress` 出现的时机）。
> 7. 为什么说 MapReduce 不适合需要全局同步/共享变量的任务？

### 第 3 章 MapReduce 编程模型

> [!tip] 本章定位
> **API 章**，也是全书"最实用"的一章。主线是**5 个可编程组件的接口设计与默认实现**，外加**两套 API（新旧）的对比**与**非 Java API（Streaming / Pipes）**。
> 复习目标：给你一个业务问题，能立刻说出**该改哪个组件、默认实现是什么、关键配置参数叫什么**。

#### 3.1 MapReduce 编程模型概述

**适用场景的共同特点**：**任务可被分解成相互独立的子问题**。基于该特点，MapReduce 给出**分布式编程方法的 5 个步骤**：

| # | 步骤 | 说明 |
|---|---|---|
| ① | **迭代（iteration）** | 遍历输入数据，并将之**解析成 key/value 对** |
| ② | **映射（map）** | 将输入 key/value 对**映射成另一些 key/value 对** |
| ③ | **分组（grouping）** | **依据 key 对中间数据进行分组** |
| ④ | **规约（reduce）** | **以组为单位对数据进行规约** |
| ⑤ | **迭代** | 最终产生的 key/value 对**保存到输出文件中** |

> [!note] 为什么是 5 步
> 把计算过程分解成这 5 步的**最大好处是组件化与并行化**：每一步都能独立替换成不同实现（组件化），且 ② 和 ④ 天然可在多节点上并行（并行化）。

##### 3.1.1 MapReduce 编程接口体系结构

> [!info] 建议复习原书图表：第 3 章 - MapReduce 编程接口体系结构图（语料无页码标记）
> 原图分层：`用户应用程序` → `工具层（JobControl / ChainMapper+ChainReducer / Hadoop Streaming / Hadoop Pipes）` → `编程接口层（InputFormat / Mapper / Partitioner / Reducer / OutputFormat）` → `MapReduce Runtime`。
> 核心结论：**整个编程模型位于应用程序层和 MapReduce 执行器之间，分两层**；下层只有 5 个组件，上层 4 个工具**全部是用下层 5 个组件拼出来的**。

| 层 | 成员 | 说明 |
|---|---|---|
| **第一层：基本 Java API** | 5 个可编程组件：`InputFormat`、`Mapper`、`Partitioner`、`Reducer`、`OutputFormat` | Hadoop **自带很多可直接使用的** `InputFormat`、`Partitioner`、`OutputFormat`，**大部分情况下用户只需编写 `Mapper` 和 `Reducer`** |
| **第二层：工具层** | 4 个工具包 | 目的是**方便编写复杂程序** + **利用其他编程语言增加平台兼容性** |

**工具层 4 个工具包**：

| 工具 | 用途 | 细节 |
|---|---|---|
| **JobControl** | 编写**有依赖关系的作业**，这些作业构成一个**有向图（DAG）** | 贝叶斯分类算法就是 **4 个有依赖关系的作业构成的 DAG** |
| **ChainMapper / ChainReducer** | 编写**链式作业**：Map 或 Reduce 阶段存在多个 Mapper | 形式：`[Mapper+ Reducer Mapper*]` |
| **Hadoop Streaming** | **非 Java 语言**编写作业 | 允许用户**指定可执行文件或者脚本**作为 Mapper/Reducer（Python、PHP 等） |
| **Hadoop Pipes** | **C/C++** 专用 | — |

##### 3.1.2 新旧 MapReduce API 比较

> [!note] 版本分界
> **0.20.0 之后**，Hadoop **同时提供新旧两套 API**。新 API 是在旧 API 基础上的**封装**，**扩展性和易用性更好**。

| 对比项 | 旧 API | 新 API |
|---|---|---|
| **存放位置** | `org.apache.hadoop.mapred` | `org.apache.hadoop.mapreduce` |
| **接口 vs 抽象类** | 5 个组件是**接口（interface）** | **接口变为抽象类（abstract class）** |
| **上下文** | 参数列表长，变量/函数散在参数里 | **封装成各种 `Context` 类** |
| **配置/提交** | `JobConf` + `JobClient` | **一个 `Job` 类搞定** |

**① 为什么要把接口改成抽象类（这是道设计题）**：

| | 接口 | 抽象类 |
|---|---|---|
| 性质 | **严格的"协议约束"**：只有方法声明、没有实现；要求所有实现类（不含抽象类）**必须实现每一个方法** | **较宽松的"协议约束"**：**可为某些方法提供默认实现**，继承类可选择是否重写 |
| 最大优点 | 允许一个类实现多个接口 | **类衍化方面更有优势 —— 良好的向后兼容性** |
| 加新方法的代价 | 所有实现类都要改 | **只要新加的方法提供了默认实现，用户之前的代码就不必修改** |

**② 上下文（Context）封装的好处**：

```text
JobContext ──> TaskAttemptContext ──> TaskInputOutputContext ──┬──> MapContext
                                                              └──> ReduceContext
```

- **函数参数列表经封装后变短** → 更易用。
- 需要修改/添加变量或函数时，**只需改 Context 类，用户代码无需修改** → 向后兼容。
- 各 Context 的分工：

| Context | 封装内容 |
|---|---|
| `JobContext` | **Job** 的基本信息 |
| `TaskAttemptContext` | **Task** 的基本信息 |
| `TaskInputOutputContext` | Task 的**各种输入输出操作** |
| `MapContext` / `ReduceContext` | 分别是 **Mapper / Reducer 对外的公共接口** |

#### 3.2 MapReduce API 基本概念

##### 3.2.1 序列化

| 要点 | 说明 |
|---|---|
| 序列化的**两个主要作用** | **永久存储** 和 **进程间通信** |
| 基本要求 | MapReduce 要求**输入和输出数据中的 key 和 value 是可序列化的**：实现 **`Writable`** 接口 |
| **key 的额外要求** | 因为 **key 是数据排序的关键字**，还需要**提供比较两个 key 对象的方法** → key 对应类需实现 **`WritableComparable`** 接口 |

> [!warning] 易错点：`Writable` vs `WritableComparable`
> **value 只需 `Writable`；key 必须 `WritableComparable`**（= `Writable` + `Comparable`）。原因：**Shuffle** 阶段要按 key 排序和分组，**没有比较器就没法排序**。
> 内置类型速记：`IntWritable` / `LongWritable` / `Text` / `FloatWritable` / `BooleanWritable` / `NullWritable`。

##### 3.2.2 Reporter 参数

| Reporter 方法 | 作用 |
|---|---|
| `progress` | **报告完成进度** |
| `setStatus` | **设定状态消息** |
| `incrCounter` | **更新计数器** |

- `Reporter` 是 MapReduce 提供给**应用程序的工具**。
- 它是一个**基础参数**：MapReduce 对提供的大部分组件（`InputFormat`、`Mapper`、`Reducer` 等），**均在主要方法中添加了该参数**。

##### 3.2.3 回调机制

- **定义**：将工作流内的某个功能**按照约定的接口暴露给外部使用者**，为外部使用者提供数据，或要求外部使用者提供数据。
- **在 MapReduce 中的体现**：对外提供的 5 个组件（`InputFormat`、`OutputFormat`、`Mapper`、`Reducer`、`Partitioner`）**实际上全部属于回调接口** —— **用户按约定实现这几个接口后，MapReduce 运行时环境会自动调用它们**。

> [!note] 理解"回调"是关键
> 用户**从不主动调用** `map()` / `reduce()`；是**框架调用用户的代码**（控制反转）。这决定了：
> 1. `map()` 必须是**无状态、可重入**的（因为可能被推测执行重复调用、也可能失败重跑）。
> 2. 用户的 `main` 只是**配置 + 提交**，真正的执行发生在集群上。

#### 3.3 Java API 解析

##### 3.3.1 作业配置和提交

###### 3.3.1.1 Hadoop 配置文件介绍

| 模块 | 系统默认配置文件 | 管理员自定义配置文件 |
|---|---|---|
| **Common** | `core-default.xml` | `core-site.xml` |
| **HDFS** | `hdfs-default.xml` | `hdfs-site.xml` |
| **MapReduce** | `mapred-default.xml` | `mapred-site.xml` |

- 系统默认配置文件**包含所有可配置属性的默认值**；管理员可在 `xxx-site.xml` 中**定义新的配置属性或覆盖默认属性**。
- `core-default.xml` 和 `core-site.xml` 属于**公共基础库**的配置文件，**默认情况下 Hadoop 总是优先加载它们**。

> [!warning] 易错点：配置改完要重启
> 这些配置**一旦确定，就不能修改，修改后需要重启 Hadoop**（对作业级参数，可在 `JobConf` 里覆盖，那是另一回事）。

- **`final` 参数**：管理员一般在 `xxx-site.xml` 中为某些属性添加 `final` 参数，**以防止用户在应用程序中修改这些属性的值**。
- **变量扩展**：使用 `${user.name}` 方式定义值时，**先在其已经定义的属性中查找**；**如果没找到，会在 Java 的 `System.getProperties()` 中获取**。

###### 3.3.1.2 MapReduce 作业配置与提交

**每个作业由两部分组成**：**应用程序** + **作业配置**。作业配置又分两部分：

| 组成 | 来源 | 例子 |
|---|---|---|
| **环境配置** | **由 Hadoop 自动添加**，主要由 `mapred-default.xml` + `mapred-site.xml` 组合而成 | — |
| **用户自定义配置** | 用户按作业特定设置 | 作业名称、`Mapper`/`Reducer` 类、**Reduce Task 个数**等 |

**旧 API 配置实例**：

```java
JobConf job = new JobConf(new Configuration(), MyJob.class);
job.setJobName("myJob");
job.setMapperClass(MyJob.MyMapper.class);
job.setReducerClass(MyJob.MyReducer.class);
JobClient.runJob(job);
```

**新 API 配置实例**：

```java
Configuration conf = new Configuration();
Job job = new Job(conf, "my job");
job.setJarByClass(MyJob.class);
job.setMapperClass(MyJob.MyMapper.class);
job.setReducerClass(MyJob.MyReducer.class);
System.exit(job.waitForCompletion(true) ? 0 : 1);
```

> [!note] 新旧 API 在"配置/提交"上的差异
> **新版 API 用 `Job` 类代替了 `JobConf` 和 `JobClient` 两个类**，**仅用一个类就能完成作业配置和提交**，简化了作业编写方式。

###### 3.3.1.3 旧 API 中的作业配置（JobConf）

- `JobConf` **继承自 `Configuration` 类** → **拥有序列化功能（`Writable` 接口）和迭代功能**。
- `JobConf` 描述了**一个 MapReduce 作业运行时需要的所有信息**，**MapReduce 运行时环境根据 `JobConf` 提供的信息运行作业**。
- `JobConf` 添加的 set/get 方法**均是对 `Configuration` 类函数的再次封装**。
- **默认情况下，`JobConf` 会自动加载 `mapred-default.xml` 和 `mapred-site.xml`**。

###### 3.3.1.4 新 API 中的作业配置（Job）

- `Job` 类**继承自 `JobContext` 类**，而 Context 类**有成员变量 `JobConf`**，由它提供 Job 类的作业配置功能。
- **`JobContext` 类仅提供 getter 方法；`Job` 类才提供 setter 方法**（读写分离）。

##### 3.3.2 InputFormat 接口的设计与实现

**InputFormat 的两个功能**：

| 功能 | 说明 |
|---|---|
| **① 数据切分** | 按照某个策略**将输入数据切分成若干个 split**，以**确定 Map Task 个数以及对应的 split** |
| **② 为 Mapper 提供输入数据** | 给定某个 split，**能将其解析成一个个 key/value 对** |

###### 3.3.2.1 旧版 API 的 InputFormat 解析

```java
public interface InputFormat<K, V> {
    InputSplit[] getSplits(JobConf job, int numSplits) throws IOException;
    RecordReader<K,V> getRecordReader(InputSplit split, JobConf job, Reporter reporter) throws IOException;
}
```

**`getSplits` 的两个特点**（原书写作 `geSplits`，笔误）：

| 特点 | 说明 |
|---|---|
| **逻辑分片** | **只是在逻辑上对输入数据分片，并不会在磁盘上将其切分成分片进行存储**。**InputSplit** **只记录分片的元数据信息**：起始位置、长度、所在的节点列表等 |
| **可序列化** | 此处 `InputSplit` 支持序列化**主要是为了进程间通信**：**作业被提交到 JobTracker 之前，Client 会调用 `getSplits`，并将得到的 `InputSplit` 序列化到文件中**；这样 JobTracker 初始化作业时**可直接读该文件，解析出所有 `InputSplit`，并创建对应的 Map Task** |

**`getRecordReader` 与迭代读取骨架代码**（原书保留）：

```java
// 调用 InputSplit 的 getRecordReader 获取 RecordReader<K1, V1> input
K1 key = input.createKey();
V1 value = input.createValue();
while (input.next(key, value)) {
    // 调用用户编写的 map()
}
input.close();
```

**基于文件的 InputFormat 体系**：

```text
InputFormat
   └── FileInputFormat（所有"基于文件"的 InputFormat 实现的基类）
          ├── TextInputFormat            （文本格式）
          ├── KeyValueTextInputFormat    （文本格式）
          ├── NLineInputFormat           （文本格式）
          └── SequenceFileInputFormat    （二进制文件格式）
```

> [!note] 设计思路（模板方法模式，必背）
> **公共基类 `FileInputFormat` 采用统一的方法对各输入文件进行切分**（如按固定大小等分），**由各个派生 InputFormat 自己提供机制进一步解析 InputSplit**。
> 对应到实现：**基类 `FileInputFormat` 提供 `getSplits` 实现，派生类提供 `getRecordReader` 实现**。
> 另：Hadoop 也有**针对数据库**的 InputFormat 实现（如 `DBInputFormat`）。

**`FileInputFormat.getSplits` 最核心的两个算法**：

**a. 文件切分算法**

三个属性值共同决定 `InputSplit` 的最终大小：

| 参数 | 含义 | 默认 |
|---|---|---|
| `goalSize` | 根据用户期望的 InputSplit 数目算出 = **`totalSize / numSplit`** | `numSplit`（用户设定的 Map Task 个数）**默认是 1** |
| `minSize` | InputSplit 最小值，由配置参数 **`mapred.min.split.size`** 确定 | **默认是 1** |
| `blockSize` | 文件在 HDFS 中存储的 block 大小，**不同文件可能不同** | **默认 64MB** |

$$\text{splitSize} = \max\{\text{minSize},\ \min\{\text{goalSize},\ \text{blockSize}\}\}$$

- 一旦确定 `splitSize`，`FileInputFormat` 就把文件**依次切成大小为 splitSize 的 InputSplit**，**最后剩下不足 splitSize 的数据块单独成一个 InputSplit**。
- **想让 InputSplit 尺寸大于 block 尺寸，直接增大 `mapred.min.split.size` 即可**。

**b. host 选择算法**

`InputSplit` 的元数据通常由**四部分组成**：`<file, start, length, hosts>`（所在的文件、起始位置、长度、所在的 host 节点列表）。**前三项很容易确定，难点在 host 列表的选择**。

**数据本地性的三个等级**（按代价划分）：

| 等级 | 含义 | 优先级 |
|---|---|---|
| **node locality** | 空闲资源处理**本节点上的数据** | 最高 |
| **rack locality** | 处理**同一个机架**上的数据 | 次之 |
| **data center locality** | 处理**其他机架**上的数据（**必须位于同一数据中心**） | 最差（原书标注：**还未实现**） |

**启发式算法（原书描述）**：

1. 一个 InputSplit 对应的 block 可能位于多个节点，但**考虑到任务调度效率，不会把所有节点都放进 host 列表**。
2. **按照 rack 包含的数据量对 rack 排序** → **在 rack 内部按每个 node 包含的数据量对 node 排序** → **取前 N 个 node 的 host 作为 InputSplit 的 host 列表**，**这里 N 为 block 的副本数**。
3. **限制最多 10 个，多于的过滤掉**。
4. 调度时，**只要把 Task 调度给位于 host 列表的节点，就认为该 Task 满足本地性**。

> [!warning] 重要结论（原书明确，必背）
> **当 InputSplit 尺寸大于 block 尺寸时，Map Task 并不能实现完全数据本地性** —— 总有部分数据要从远程节点读取。
> 因此：**使用基于 `FileInputFormat` 实现的 InputFormat 时，为提高 Map Task 的数据本地性，应尽量使 InputSplit 大小与 block 大小相同。**

> [!note] 语料笔误标注
> 语料此处写"为此 **FileInputStream** 设置了一个简单有效的启发式算法" —— 应为 **`FileInputFormat`**（`FileInputStream` 是 JDK 的字节流类，与此无关）。

**c. 派生类实现 `getRecordReader`（`RecordReader` 的两大考虑）**

| 考虑 | 说明 |
|---|---|
| **① 定位记录边界** | 为识别一条完整记录，记录之间要**加同步标识**：`TextInputFormat` 用**换行符**；`SequenceFileInputFormat` **每若干条记录添加固定长度的同步字符串** |
| **② 解析 key/value** | 定位到记录后拆成 key 和 value |

- **跨 split 的记录怎么处理**：`FileInputFormat` 仅仅**按数据量多少**切分文件，所以 **InputSplit 的第一条记录和最后一条记录可能被从中间切开**。解决办法（原书明确）：**`RecordReader` 规定每个 InputSplit 的第一条不完整记录划给前一个 InputSplit 处理**。
- `TextInputFormat`：**每行的内容为 value，该行在整个文件中的偏移量为 key**。
- `SequenceFileInputFormat` 的记录格式：

```text
[record length] [key length] [key] [value]
 └─4 字节──┘   └─4 字节─┘
```

前两个字段是**整条记录的长度**和 **key 的长度**，**均为 4 字节**；后两个是 key 和 value 的内容。

###### 3.3.2.2 新版本 API 的 InputFormat 解析

- 新版本**是对旧版本的封装**，增强易用性和扩展性。类关系：

```text
InputSplit ─┐
            ├─> InputFormat
JobContext ─┴─> TaskAttemptContext ──> ...（Progressable）
```

- **关键变化**：新版 `getSplits` **没有了 `numSplits` 参数**，即**不再考虑用户设定的 Map Task 个数**，而用 **`mapred.max.split.size`（`maxSize`）** 代替：

$$\text{splitSize} = \max\{\text{minSize},\ \min\{\text{maxSize},\ \text{blockSize}\}\}$$

> [!warning] 易错点：新旧 splitSize 公式别混
> - 旧 API：`splitSize = max{minSize, min{goalSize, blockSize}}`，`goalSize = totalSize / numSplits`（**受期望 Map Task 数影响**）。
> - 新 API：`splitSize = max{minSize, min{maxSize, blockSize}}`（**用 `mapred.max.split.size` 直接封顶，不再看 numSplits**）。
> 面试/排障时"**为什么我设了 map 数却不生效**"的根源常在这里。

##### 3.3.3 OutputFormat 接口的设计与实现

**作用**：描述输出数据的格式，**能将用户提供的 key/value 对写入特定格式的文件中**。

###### 3.3.3.1 旧版 OutputFormat 的 API 解析

```java
public interface OutputFormat<K, V> {
    RecordWriter<K, V> getRecordWriter(FileSystem ignored, JobConf job,
                                       String name, Progressable progress) throws IOException;
    void checkOutputSpecs(FileSystem ignored, JobConf conf) throws IOException;
}
```

| 方法 | 作用 |
|---|---|
| **`checkOutputSpecs`** | **在作业被提交到 JobTracker 之前，由 JobClient 自动调用**，**检查输出目录是否合法** |
| **`getRecordWriter`** | 返回 `RecordWriter`，其 `write` 接收一个 key/value 并写入文件 |

**写入链路**（原书代码）：

```java
public void map(K1 key, V1 value, OutputCollector<K2, V2> output, Reporter reporter)
        throws IOException {
    ...
    output.collect(key, newValue);
}
// output.collect() 内部执行：
RecordWriter<K, V> out = job.getOutputFormat().getRecordWriter(...);
out.write(key, newValue);
```

- Hadoop 自带的 OutputFormat 与 InputFormat **相对应**；**所有基于文件的 OutputFormat 实现的基类为 `FileOutputFormat`**，并派生出基于**文本格式、二进制格式或多输出**的实现。

**基类 `FileOutputFormat` 提供的两个公共功能**：

**a. 实现 `checkOutputSpecs` 接口**：**在作业运行之前被调用**，默认功能是**检查用户配置的输出目录是否存在，如果存在则抛出异常，以防止数据被覆盖**。

> [!tip] 这解释了第 1 章那个坑
> 第 1 章 WordCount 报"输出目录已存在"的错，就是 **`FileOutputFormat.checkOutputSpecs` 抛的**。

**b. 处理 side-effect file**

- **定义**：任务的 **side-effect file 并不是任务的最终输出文件**，而是**具有特殊用途的任务专属文件**。
- **典型应用：执行推测式任务**。因硬件老化、网络故障，**同一个作业某些任务执行速度明显慢于其他任务**，会拖慢整个作业。**Hadoop 会为之在另一个节点上启动一个相同的任务（推测式任务）**，**最先完成的任务的计算结果即为这块数据对应的处理结果**。
- **防写冲突机制**：为防止两个任务（原任务 + 推测任务）**同时往一个输出文件写数据**，`FileOutputFormat` 会**为每个 Task 的数据创建一个 side-effect file**，**把产生的数据临时写入该文件，待 Task 完成后再移动到最终输出目录**。
- 这些文件的**创建、删除、移动等操作均由 `OutputCommitter` 完成**。它是一个接口，**Hadoop 提供默认实现 `FileOutputCommitter`**，用户可自己编写实现并通过参数 **`mapred.output.committer.class`** 指定。
- **默认情况下，作业完成后会在最终结果目录 `${mapred.out.dir}` 下生成空文件 `_SUCCESS`**，为高层应用提供**作业运行完成的标识**。

###### 3.3.3.2 新版 OutputFormat 的 API 解析

- 新版 **`OutputFormat` 增加了一个 `getOutputCommitter`**，**允许用户自己定制合适的 `OutputCommitter` 实现**。

##### 3.3.4 Mapper 与 Reducer 解析

###### 3.3.4.1 旧版的 Mapper / Reducer 解析

- **统一抽象**：为了简化接口，MapReduce 要求**所有存储在底层分布式文件系统上的数据均要解释成 key/value 形式**，交给 `Mapper`/`Reducer` 中的 `map`/`reduce` 函数处理，**产生另一些 key/value**。
- 旧版 `Mapper` 继承结构：`Mapper<K1,V1,K2,V2>` **extends `JobConfigurable` + `Closeable`**（`java.io.Closeable`）。
- **三段生命周期**：

| 阶段 | 机制 | 说明 |
|---|---|---|
| **① 初始化** | 继承 `JobConfigurable` 接口，实现 **`configure`** 方法 | 允许通过 **`JobConf` 参数对 Mapper 进行初始化** |
| **② Map 操作** | `void map(K1 key, V1 value, OutputCollector<K2,V2> output, Reporter reporter) throws IOException;` | 通过 `InputFormat` 的 `RecordReader` 从 InputSplit 获取 key/value，交给 `map()`；**除 key/value 外还有 `OutputCollector`（输出结果）和 `Reporter`（修改 Counter 值）** |
| **③ 清理** | 继承 `Closeable` 接口获得 **`close`** 方法 | 对 Mapper 进行清理 |

**Hadoop 自带的 Mapper / Reducer 实现**：

| 实现 | 作用 |
|---|---|
| `ChainMapper` / `ChainReducer` | 支持**链式作业** |
| `IdentityMapper` / `IdentityReducer` | **对输入 key/value 不做任何处理，直接输出** |
| `InvertMapper` | **交换 key/value 位置** |
| `RegexMapper` | **正则表达式字符串匹配** |
| `TokenMapper` | 将字符串**分割成若干 token（单词）**，**可用作 WordCount 的 Mapper** |
| `LongSumReducer` | **以 key 为组，对 long 类型的 value 累加** |

**`MapRunnable`：比 Mapper 更通用的接口**

```java
public interface MapRunnable<K1, V1, K2, V2> extends JobConfigurable {
    void run(RecordReader<K1, V1> input, OutputCollector<K2, V2> output,
             Reporter reporter) throws IOException;
}
```

- **一个 MapReduce 程序不一定非要存在 Mapper**。用户可实现 `MapRunnable` 以**定制 Mapper 的调用方式**或**自己实现 key/value 的处理逻辑**。
  - 例：**Hadoop Pipes 自行实现了 `MapRunnable`，直接把数据通过 Socket 发送给其他进程处理**。
- **另一个好处：允许用户实现多线程 Mapper**。
- **两个实现**：**`MapRunner`（默认实现）** 和 **`MultithreadedMapRunner`**（多线程）。
- **默认情况下，每个 Mapper 启动 10 个线程，通常用于非 CPU 类型的作业以提供吞吐率**。

###### 3.3.4.2 新版 API 的 Mapper / Reducer 解析

新版类图：

```text
JobContext + Progressable ──> TaskInputOutputContext<KEYIN,VALUEIN,KEYOUT,VALUEOUT>
                                    ├──> MapContext    ──> Mapper.Context  ──> Mapper
                                    └──> ReduceContext ──> Reducer.Context ──> Reducer
```

**四个变化**：

| # | 变化 |
|---|---|
| ① | **`Mapper` 由接口变为抽象类**，且**不再继承 `JobConfigurable` 和 `Closeable`**，而是**直接在类中添加 `setup` 和 `cleanup` 两个方法**做初始化和清理 |
| ② | **把参数封装到 `Context` 对象中** → 接口扩展性良好 |
| ③ | **去掉 `MapRunnable` 接口**，在 `Mapper` 中**添加 `run` 方法**，方便用户定制 `map()` 的调用方式；**`run` 默认实现与旧版 `MapRunner` 的 `run` 实现一样** |
| ④ | **新 API 中 Reducer 遍历 value 的迭代器类型变为 `java.lang.Iterable`**，用户可用 **foreach** 遍历 |

```java
protected void reduce(KEYIN key, Iterable<VALUEIN> values, Context context)
        throws IOException, InterruptedException {
    for (VALUEIN value : values) {
        context.write((KEYOUT) key, (VALUEOUT) value);
    }
}
```

> [!note] 生命周期方法对照
> 旧 API：`configure(JobConf)` → `map(...)` → `close()`
> 新 API：**`setup(Context)` → `map(...)` / `reduce(...)` → `cleanup(Context)`**
> 另：可通过**重写 `run()`** 接管整个调用流程（第 2 章倒排索引里用 `setup` 取文件名就是典型用法）。

##### 3.3.5 Partitioner 接口的设计与实现

**作用**：对 **Mapper 产生的中间结果分片**，以便**将同一分组的数据交给同一个 Reducer 处理**，**它直接影响 Reduce 阶段的负载均衡**。

```java
public interface Partitioner<K2, V2> extends JobConfigurable {
    int getPartition(K2 key, V2 value, int numPartitions);
}
```

- 继承 `JobConfigurable`，可通过 `configure` 方法初始化。
- `getPartition` 三个参数**均由框架自动传入**：前两个是 key/value，**第三个表示每个 Mapper 的分片数，即 Reducer 个数**。

###### 3.3.5.1 HashPartitioner（默认实现）

```java
public int getPartition(K2 key, V2 value, int numReduceTasks) {
    return (key.hashCode() & Integer.MAX_VALUE) % numReduceTasks;
}
```

> [!warning] 易错点：`& Integer.MAX_VALUE` 的作用
> `key.hashCode()` **可能为负数**，`& Integer.MAX_VALUE`（`0x7FFFFFFF`）**把符号位清零**，保证结果为非负，取模后得到合法的 `[0, numReduceTasks-1]` 分区号。**漏掉这一步会得到负的下标 → 数组越界。**
> （语料中原书方法名写作 `getParition`，应为 `getPartition`，笔误。）

###### 3.3.5.2 TotalOrderPartitioner（基于区间的分片，用于全排序）

**朴素方案的瓶颈**：MapReduce 里最容易想到的全排序是**归并排序** —— Map 阶段每个 Map Task **局部排序**，Reduce 阶段**启动 1 个 Reduce Task 做全局排序**。**由于作业只能有一个 Reduce Task，Reduce 阶段成为作业瓶颈**。

**改进思路**：`TotalOrderPartitioner` **按大小把数据分成若干区间（分片）**，并**保证后一个区间的所有数据均大于前一个区间的数据**，这样全排序分三步：

| 步骤 | 位置 | 做法 |
|---|---|---|
| **① 数据采样** | **Client 端** | 通过采样获取分片的**分割点**。Hadoop 自带 `RandomSampler`、`SplitSampler` 等采样算法 |
| **② Map 阶段** | Mapper + Partitioner | Mapper 用 **`IdentityMapper`（直接输出）**，**Partitioner 必须用 `TotalOrderPartitioner`** |
| **③ Reduce 阶段** | Reducer | **每个 Reduce 对分配到区间的数据局部排序**，最终得到全排序 |

**采样示例（原书，建议记住这个算法）**：

```text
采样数据：b, abc, abd, bcd, abcd, efg, hii, afd, rrr, mnk
排序后：  abc, abcd, abd, afd, b, bcd, efg, hii, mnk, rrr
若 Reduce Task 个数 = 4，则四等分点为：abd、bcd、mnk
→ 这 3 个字符串作为分割点（4 个区间需要 3 个分割点）
```

**trie 树加速区间定位**（原书图示）：

```text
                 Root
                   |
        ___________|_____________
        |          |             |
        a          b             m     ← 第一阶段：每个等分点的第一个字母
        |          |             |
 <------b<--------c<------------n------->
    p0         p1          p2        p3

输入 "abg" → 落到 p1（第 2 个 Reduce Task）
输入 "mnz" → 落到 p3（第 4 个 Reduce Task）
```

- `TotalOrderPartitioner` **把步骤 ① 获取的分割点保存到 trie 树中**，以便快速定位任意记录所在区间；**每个 Map Task 产生 R（Reduce Task 个数）个区间，且区间之间有序**。
- 上例 trie 树**深度为 2**。

> [!note] 效率结论（原书明确）
> **基于 `TotalOrderPartitioner` 的全排序，效率与 key 分布规律和采样算法直接相关**：**key 值分布越均匀、采样越具代表性 → Reduce Task 负载越均衡 → 全排序效率越高**。
> 反过来：**key 严重倾斜时，全排序会退化成"某个 Reduce 拖后腿"**。

#### 3.4 非 Java API 解析

##### 3.4.1 Hadoop Streaming 的实现原理

**定位**：Hadoop 为方便**非 Java 用户**编写 MapReduce 程序而设计的工具包。**允许将任何可执行脚本或文件作为 Mapper/Reducer**。要求用户编写的 Mapper/Reducer **从标准输入读取数据、将结果写到标准输出**，**类似 Linux 的管道**。

###### 3.4.1.1 Hadoop Streaming 实现原理分析

| 要点 | 说明 |
|---|---|
| 本质 | **Hadoop Streaming 工具包实际上是一个用 Java 编写的 MapReduce 作业** |
| wrapper 角色 | 用户用可执行脚本/文件充当 Mapper 或 Reducer 时，**Java 端的 Mapper/Reducer 充当 wrapper**：把输入文件的 key 和 value **直接传递给可执行文件或脚本处理**，**并把结果写入 HDFS** |
| **关键技术点** | **如何使用标准输入输出实现 Java 与其他可执行文件或脚本之间的通信** → 使用了 JDK 的 **`java.lang.ProcessBuilder`** 类（提供创建、启动与停止等一整套管理操作系统进程的方法） |

**启动外部进程并建立三条流（原书代码保留）**：

```java
// 将 wc_mapper（一个 C++ 可执行程序）封装成一个进程
ProcessBuilder builder = new ProcessBuilder("wc_mapper");
// 设置环境变量
builder.environment().putAll(childEnv.toMap());   // 语料原书写作 enviroment()，笔误
sim = builder.start();
// 创建标准输出流（Java 写 → 子进程 stdin）
clientOut_ = new DataOutputStream(new BufferedOutputStream(sim.getOutputStream(), BUFFER_SIZE));
// 创建标准输入流（子进程 stdout → Java 读）
clientIn_   = new DataInputStream(new BufferedInputStream(sim.getInputStream(), BUFFER_SIZE));
// 创建标准错误流
clientErr_  = new DataInputStream(new BufferedInputStream(sim.getErrorStream()));
```

**数据通路**（原书工作图）：

```text
  InputSplit → TextInputFormat → PipeMapper ──clientOut_──> [ wcMapper 进程 ] ──clientIn_──> MROutputThread → OutputCollector → OS文件
```

**`PipeMapper`（默认提供的 wrapper）**：

```java
public void map(Object key, Object value, OutputCollector output, Reporter reporter) {
    ...
    clientOut_.write(key, 0, keySize);
    clientOut_.write(mapInputFieldSeparator);   // 分隔符
    clientOut_.write(value, 0, valueSize);
    clientOut_.write("\n");
}
```

**`MROutputThread`（从子进程读回结果）**：

```java
public void run() {
    lineReader = new LineReader((InputStream) clientIn_, job_);
    while (lineReader.readLine(line) > 0) {
        splitKeyVal(line, line.getLength(), key, val);   // 按分隔符切出 key/value
        output.collect(key, val);
    }
}
```

> [!warning] 根本限制：Streaming 默认只支持文本
> 由于 Streaming **使用分隔符定位一个完整的 key 或 value**，因而**只能支持文本格式数据，不支持二进制格式数据**。

###### 3.4.1.2 二进制支持（0.21.0 / 0.22.X 新增）

新增两种二进制文件格式：**`RawBytes`** 和 **`TypedBytes`**。它们**采用长度而不是分隔符**来界定 key/value，因而支持二进制。

| 格式 | 定义 | 编码格式 |
|---|---|---|
| **RawBytes** | key 和 value 都是**原始字节序列** | `<4 byte length><key raw bytes><4 byte length><value raw bytes>` |
| **TypedBytes** | key 和 value **可以拥有数据类型**（boolean、list、map 等） | 固定长度基本类型（byte/bool/int/long 等）：`<1 byte type code><key bytes><1 byte type code><value bytes>`<br>长度不固定类型（byte array/string 等）：`<1 byte type code><4 byte length><key raw bytes><1 byte type code><4 byte length><value raw bytes>` |

> [!tip] 选型结论
> **当 key 和 value 大部分情况下是固定长度的基本类型时，`TypedBytes` 比 `RawBytes` 更节省空间**（省掉了 4 字节长度字段）。

##### 3.4.2 Hadoop Pipes 的实现原理

| 要点 | 说明 |
|---|---|
| **定位** | 为方便 **C/C++ 用户**编写 MapReduce 而设计 |
| **设计思想** | **将应用逻辑相关的 C++ 代码放在单独的进程中**，然后**通过 Socket 让 Java 代码与 C++ 代码通信**完成数据计算 |
| **测试限制** | 由于 **C++ 端代码的输入数据是 Java 通过 Socket 传递的**，所以**用户不能单独对 C++ 部分代码进行测试，需要连同 Java 端代码一起启动** |

###### 3.4.2.1 实现原理分析

**与 Streaming 的异同**：

| | Hadoop Streaming | Hadoop Pipes |
|---|---|---|
| 启动方式 | **都用 `ProcessBuilder` 以单独进程方式启动可执行文件** | 同左 |
| **通信方式** | **标准输入输出** | **Socket** |

- Pipes 由 **Java 端 + C++ 端**两部分组成。**Java 端实际上实现了一个 MapReduce 作业**，Java 端的 Mapper/Reducer **实际上是 C++ 端 Mapper/Reducer 的包装器**，它们**通过 socket 把输入的 key 和 value 直接传递给可执行文件执行**。

**Java 端与 C++ 端的 socket 交互 4 步**：

1. 用户提交 Pipes 作业后，**Java 端启动一个 Socket server（等待 C++ 端接入）**，同时**以独立进程方式运行 C++ 端代码**。
2. **C++ 端以 Client 身份连接 Java 端的 Socket server**；连接成功后，**Java 端依次发送一系列指令**让 C++ 端进行各项准备工作。
3. **Java 端通过 `mapItem()` 函数不断向 C++ 端传送 key/value 对**，C++ 端把计算结果返回 Java 端，Java 端保存结果。
4. 所有数据处理完毕后，**Java 端通知 C++ 端终止计算，并关闭 C++ 端进程**。

**内部协议类**：

- Java 端用 **`PipesMapRunner`** 实现了 `MapRunner`；在 MapRunner 内部借助两个协议类 **`DownwardProtocol`（下发）**和 **`UpwardProtocol`（上收）**与 C++ 端通信。
- C++ 端有对应的两个类：**`Protocol`** 和 **`UpwardProtocol`**。
- 数据流：`Protocol` 把收到的数据传给用户编写的 Mapper → 经 **Mapper、Combiner 和 Partitioner** 处理后 → 由 `UpwardProtocol` 返回给 Java 端的 `UpwardProtocol` → **由它写到本地磁盘**。

#### 3.5 Hadoop 工作流

**定义**：**当作业之间存在依赖关系，称之为工作流**。

##### 3.5.1 JobControl 的实现原理

###### 3.5.1.1 JobControl 编程实例

**传统做法（串行提交，低效）**：

```java
JobConf extractJobConf            = new JobConf(ExtractJob.class);
JobConf classPriorJobConf         = new JobConf(ClassPriorJob.class);
JobConf conditionalProbilityJobConf = new JobConf(ConditionalProbilityJob.class);
JobConf predictJobConf            = new JobConf(PredictJob.class);
// 按依赖关系依次提交（串行阻塞）
JobClient.runJob(extractJobConf);
JobClient.runJob(classPriorJobConf);
JobClient.runJob(conditionalProbilityJobConf);
JobClient.runJob(predictJobConf);
```

**用 JobControl（声明依赖，自动调度）**：

```java
Configuration extractJobConf = new Configuration();
Configuration classPriorJobConf = new Configuration();
Configuration conditionalProbilityJobConf = new Configuration();
Configuration predictJobConf = new Configuration();
... // 设置各个 Configuration

// 注意：JobControl 要求作业必须封装成 Job 对象
Job extractJob            = new Job(extractJobConf);
Job classPriorJob         = new Job(classPriorJobConf);
Job conditionalProbilityJob = new Job(conditionalProbilityJobConf);
Job predictJob            = new Job(predictJobConf);

// 设置依赖关系，构造一个 DAG 作业
classPriorJob.addDepending(extractJob);
conditionalProbilityJob.addDepending(classPriorJob);
predictJob.addDepending(conditionalProbilityJob);

JobControl JC = new JobControl("Native bytes");
JC.addJob(extractJob);
JC.addJob(classPriorJob);
JC.addJob(conditionalProbilityJob);
JC.addJob(predictJob);
JC.run();   // 提交 DAG 作业
```

> [!note] 执行顺序（原书明确）
> **不依赖任何其他作业的 `extractJob` 会优先执行**；一旦它运行完成，**`classPriorJob` 和 `conditionalProbilityJob` 两个作业同时被调度**（并行！）；**待它们全部完成后，`predictJob` 才被调度**。
> **使用 JobControl 可以使多个无依赖关系的作业并行运行** —— 这是它相对"串行 `runJob`"的核心价值。

###### 3.5.1.2 JobControl 设计原理分析

**两个类**：`Job`（**封装一个 MapReduce 作业及其依赖关系**，负责监控依赖作业状态并更新自己的状态）+ `JobControl`。

**`Job` 状态转移图**：

```text
        O
        |
   WAITING (waitingJobs)
        |
   READY (readyJobs)
        |
   RUNNING (runningJobs) ──────> FAILED (failedJobs)
        |                             |
   SUCCESS (successfulJobs)           |
        |                             |
        |<────────────────────────────|
        |
        O
```

| 状态 | 含义 / 转移条件 |
|---|---|
| **WAITING** | 初始状态 |
| **READY** | **没有依赖作业，或所有依赖作业均已运行完成** |
| **RUNNING** | 进入 READY 后**作业可被提交到 Hadoop 集群上运行** |
| **SUCCESS / FAILED** | RUNNING 下按运行情况进入二者之一 |
| **级联失败** | **如果一个作业的依赖作业失败，该作业也失败，后续作业均失败** |

- `JobControl` **把处于不同状态的作业放入不同的哈希表中**，并按上图转移作业状态，**直到所有作业运行完成**。
- **实现上，`JobControl` 包含一个线程**，用于**周期性地监控和更新各个作业的运行状态、调度依赖作业、运行完成的作业、提交处于 READY 状态的作业**等；同时提供 API 用于**挂起、恢复和暂停该线程**。

##### 3.5.2 ChainMapper / ChainReducer 的实现原理

**用途**：**解决线性链式 Mapper** —— 在 Map 或 Reduce 阶段存在多个 Mapper，**这些 Mapper 像 Linux 管道一样，前一个 Mapper 的输出直接重定向到下一个 Mapper 的输入**。

**典型应用场景（原书图示）**：

```text
    Map Task                          Reduce Task
|--------------------------|      |-------------------------------|
| Mapper1 -----> Mapper2   | ---> | Reducer -------> Mapper3      |
|--------------------------|      |-------------------------------|
```

数据经 Mapper1 和 Mapper2 处理；在 Reduce 阶段，数据 **shuffle 和 sort 后交由 Reducer**，**但 Reducer 处理后不直接写 HDFS，而是交给另一个 Mapper 处理**，它产生的结果**写到最终的 HDFS 输出目录**。

> [!warning] 数量约束（原书明确）
> **对于任意一个 MapReduce 作业，Map 和 Reduce 阶段可以有无限个 Mapper，但 Reducer 只能有一个。**

###### 3.5.2.1 编程实例

```java
conf.setJobName("chain");
conf.setInputFormat(TextInputFormat.class);
conf.setOutputFormat(TextOutputFormat.class);
JobConf mapper1Conf = new JobConf(false);
JobConf mapper2Conf = new JobConf(false);
JobConf reduce1Conf = new JobConf(false);
JobConf mapper3Conf = new JobConf(false);
...
ChainMapper.addMapper(conf, Mapper1.class, LongWritable.class, Text.class, Text.class, Text.class, true,  mapper1Conf);
ChainMapper.addMapper(conf, Mapper2.class, Text.class, Text.class, LongWritable.class, Text.class, false, mapper2Conf);
ChainReducer.setReducer(conf, Reducer.class, LongWritable.class, Text.class, Text.class, Text.class, true, reduce1Conf);
ChainReducer.addMapper(conf, Mapper3.class, Text.class, Text.class, LongWritable.class, Text.class, false, null);
jobClient.runJob(conf);
```

**`addMapper` 的 8 个输入参数**：

| # | 参数 |
|---|---|
| 1 | 作业的配置 |
| 2 | Mapper 类 |
| 3-4 | Mapper 的**输入 key 类型 / 输入 value 类型** |
| 5-6 | Mapper 的**输出 key 类型 / 输出 value 类型** |
| 7 | **key/value 是否按值传递** |
| 8 | Mapper 的配置 |

**"是否按值传递"（第 7 个参数）的由来（重要考点）**：

- MapReduce 有一个约定：**`OutputCollector.collect(key, value)` 执行期间不应改变 key 和 value 的值**。
- 原因：**`Mapper.map()` 调用完 `collect(key, value)` 之后，可能会再次使用 key 和 value 值**；如果被改变，会造成潜在错误。
- 为防止 `OutputCollector` 直接修改 key/value，ChainMapper 允许用户指定传递方式：
  - **按引用传递**：**避免对象拷贝，提高处理效率**，但**需确保 key/value 不会被改变**。
  - **按值传递**：安全，有拷贝开销。

###### 3.5.2.2 实现原理

**① 关键技术点**：**修改 Mapper 和 Reducer 的输出流**，把本来要写入文件的输出结果**重定向到另一个 Mapper**。结果的输出由 `OutputCollector` 管理，因此 **ChainMapper/ChainReducer 需要重新实现一个 `OutputCollector`** 完成数据重定向。

**② JobConf 的保存**：尽管链式作业在 Map/Reduce 阶段添加多个 Mapper，但**仍然只是一个 MapReduce 作业，因而只能有一个与之对应的 `JobConf` 对象**。用户调用 `addMapper` 时可为每个 Mapper 指定特有的 JobConf，**ChainMapper/ChainReducer 将这些 JobConf 序列化后统一保存到作业的 JobConf 中**：

| 配置参数 | 参数值 |
|---|---|
| `chain.mapper.mapper.config.0` | Mapper1Conf 序列化后的字符串 |
| `chain.mapper.mapper.config.1` | Mapper2Conf 序列化后的字符串 |
| `chain.reducer.reducer.config.0` | Reducer1Conf 序列化后的字符串 |
| `chain.mapper.mapper.config.2` | Mapper3Conf 序列化后的字符串 |

**③ 执行时**：先把各 Mapper 的 JobConf **反序列化**，构造对应的 Mapper/Reducer 对象，添加到 **`mappers`（`List<Mapper>`）** 和 **`reducer`** 中。

```java
// ChainMapper.map()：调用第一个 Mapper，是后续 Mapper 的"导火索"
public void map(Object key, Object value, OutputCollector output, Reporter reporter) {
    Mapper mapper = chain.getFirstMap();
    if (mapper != null) {
        mapper.map(key, value, chain.getMapperCollector(0, output, reporter), reporter);
    }
}

// ChainOutputCollector.collect()
public void collect(K key, V value) throws IOException {
    if (nextMapperIndex < mappers.size()) {
        // 调用下一个 Mapper（把当前输出当它的输入）
        nextMapper.map(key, value, new ChainOutputCollector(nextMapperIndex,
                nextKeySerialization, nextValueSerialization, output, reporter), reporter);
    } else {
        // 如果是最后一个 Mapper，则直接调用真正的 OutputCollector
        output.collect(key, value);
    }
}
```

> [!note] 一句话总结链式作业
> **ChainMapper/ChainReducer = 用一个"递归包装的 OutputCollector"把多个 Mapper 串成管道**，中间结果**完全不落盘**，所以比"多个作业串联（每次都读写 HDFS）"快得多。

##### 3.5.3 Hadoop 工作流引擎

- `JobControl` 和 `ChainMapper/ChainReducer` **仅可看成运行工作流的工具**，只具备**简单的工作流引擎功能**（工作流描述、简单作业调度）。为增强 Hadoop 支持工作流的能力，**在 Hadoop 之上出现了很多开源工作流引擎**，分两类：

| 类型 | 思路 | 分层（自顶向下） | 典型 |
|---|---|---|---|
| **隐式工作流引擎** | **在 MapReduce 上添加一个语言抽象层**，用户用简单方式（SQL、脚本语言）写程序，**无需关注 MapReduce 细节** | ① **功能描述层**：Hive 用 **SQL**、Pig 用 **Pig Latin** 脚本<br>② **作业生成器**：把上层程序**转换成一批有依赖关系的 MapReduce 作业**<br>③ **调度引擎**：构建在 MapReduce 环境之上，把 DAG **按依赖关系提交运行** | **Hive、Pig、Cascading** |
| **显式工作流引擎** | **直接面向 MapReduce 开发** | ① **工作流描述语言**：Oozie 用 **XML**，Azkaban 用 **key/value 格式的文本文件**；**这里的作业不仅仅是 MapReduce 作业，还包括 shell 命令、pig 脚本等**（即一个 MapReduce 可能依赖一个 Pig 脚本或 shell 命令）<br>② **调度引擎**：同隐式引擎，按依赖关系完成调度 | **Oozie、Azkaban** |

> [!question] 第 3 章自测
> 1. 新旧 API 的包名分别是什么？为什么要把接口改成抽象类？
> 2. 写出旧 API 与新 API 的 `splitSize` 计算公式，并说明差异。
> 3. `FileInputFormat` 的 host 选择算法是怎样的？为什么 split 大于 block 会破坏本地性？
> 4. side-effect file 是干什么的？和推测执行有什么关系？`OutputCommitter` 由哪个参数指定？
> 5. `HashPartitioner` 里 `& Integer.MAX_VALUE` 的作用是什么？
> 6. `TotalOrderPartitioner` 全排序的三步是什么？效率取决于什么？
> 7. Streaming 与 Pipes 的通信方式各是什么？Streaming 为什么默认不支持二进制？
> 8. `ChainMapper.addMapper` 的 8 个参数是什么？第 7 个参数（按值/按引用传递）为何存在？

### 第 4 章 Hadoop RPC 框架解析

> [!tip] 本章定位
> **全书的地基章**。[[RPC]] 是 Hadoop 自己实现的 IPC 模块，**是上层多个分布式子系统（MapReduce、HDFS、HBase 等）公用的网络通信模块**。
> 后面第 5-8 章所有的"JobTracker 通知 …""TaskTracker 汇报 …""Task 上报 …"，**底层全是本章这几个协议**。学完本章应该能回答：**一次 RPC 从发出到拿到结果，经过了哪些线程**。

> [!note] 语料编号说明
> 语料中编号从 **4.1 直接跳到 4.3**，**4.2 节缺失**（未见于语料）。此处如实标注，不补写内容。

#### 4.1 Hadoop RPC 框架概述

- **网络通信模块是分布式系统中最底层的模块**，直接支撑上层分布式环境下复杂的**进程间通信（Inter-Process Communication, IPC）**逻辑。
- **远程过程调用（Remote Procedure Call, RPC）**是一种常见的分布式网络通信协议，**允许运行于一台 PC 的程序调用另一台 PC 的子程序，同时隐藏细节**。

##### 4.1.1 Hadoop RPC 的三个特点

| 特点 | 说明 |
|---|---|
| **① 透明性** | **这是所有 RPC 框架的最根本特征**（远程调用看起来像本地调用） |
| **② 高性能** | Hadoop 各子系统（MapReduce、HDFS）**均采用 Master/Slave 架构**，**Master 实际上是一个 RPC server**，负责处理**集群中所有 Slave 发送的请求**。为保证 Master 的并发处理能力，**RPC Server 应是高性能服务器**，能高效处理来自多个 Client 的并发请求 |
| **③ 可控性** | JDK 自带一个 RPC 框架 —— **RMI**，但 Hadoop **不使用 RMI**。原因：**RPC 是 Hadoop 最底层、最核心的模块之一，保证其轻量级、高性能和可控性尤为重要**，而 **RMI 过于重量级，且用户可控之处太少**（如**网络连接、超时和缓冲等难以定制**） |

##### 4.1.2 Hadoop RPC 的四个组成部分

| 层 | 作用 | 实现机制 |
|---|---|---|
| **① 序列化层** | 将**结构化对象转换为字节流**以通过网络传输或持久化存储；在 RPC 框架中**主要用于函数参数和应答的传输** | **实现 Hadoop 自己的序列化框架接口 `Writable`** 即可 |
| **② 函数调用层** | **定位要调用的函数并执行该函数** | **Java 反射机制 + 动态代理** |
| **③ 网络传输层** | 数据传输 | **基于 TCP/IP 的 Socket 机制** |
| **④ 服务器端处理框架** | 可抽象为**网络 I/O 模型**，描述客户端与服务器端信息交互的方式，**其设计直接决定服务器端的并发能力** | 常见模型有**阻塞 I/O、非阻塞 I/O、事件驱动 I/O**；**Hadoop RPC 采用基于 Reactor 设计模式的事件驱动 I/O 模型** |

> [!info] 建议复习原书图表：第 4 章 - Hadoop RPC 总体架构图（语料无页码标记）
> 原图分层：`RPC / serialize-deserialize` → `client / Server` → `Java NIO / Java Reflection / Java Net`。
> 核心结论：**Hadoop RPC 站在三个 JDK 能力之上 —— NIO（网络传输）、Reflection（函数调用）、Java Net（Socket）**，自己只实现"序列化 + 服务端处理框架"两层。

##### 4.1.3 （缺失）4.2 节

> [!warning] 语料缺失标注
> 语料中 **4.2 节内容缺失**（4.1 之后直接是 4.3）。原书该节内容未在语料中出现，**此处不伪造**。

#### 4.3 Hadoop RPC 基本框架分析

##### 4.3.1 RPC 基本概念

- **RPC 协议假定某些传输协议已经存在**（如 TCP 或 UDP），并通过这些传输协议在通信程序之间传递访问请求或应答信息。**在 OSI 网络模型中，RPC 跨越了传输层和应用层**，使开发分布式程序更容易。

**一个典型 RPC 框架的组成部分**：

| 组成 | 说明 |
|---|---|
| **① 通信模块** | 两个相互协作的通信模块实现**请求-应答协议**，在客户机和服务器之间传递请求和应答消息，**一般不对数据包进行任何处理** |
| **② Stub 程序** | 客户端和服务端均包含 Stub，**视为代理**，**使远程调用和本地调用表现一样**。服务端 Stub 依次做三件事：**解码请求消息中的参数 → 调用相应的服务过程 → 编码应答结果的返回值** |
| **③ 调度程序** | 接收来自通信模块的请求消息，**根据其中标识选择一个 Stub 处理**。**通常客户端并发请求量比较大时，会采用线程池提高处理效率** |
| **④ 客户程序 / 服务过程** | 请求的发出者与处理者。单机环境下客户程序可直接函数调用访问服务过程；**分布式环境下需要通信模块和 Stub 程序** |

**请求-应答的两种实现方式**：

| 方式 | 行为 | 适用 |
|---|---|---|
| **同步** | **客户端一直阻塞到服务端发送的应答到达本地** | 简单场景 |
| **异步** | 客户端发送请求后**不必等待应答返回，可以做其他事情**，服务端处理完后**主动通知客户端** | **高并发场景：降低访问延迟、提高带宽利用率** |

**一个 RPC 请求从发送到获取结果的 5 个步骤（必背）**：

1. 客户程序**以本地方式调用系统产生的 stub**。
2. 该 stub 把**函数调用信息按网络通信模块的要求封装成消息包**，交给通信模块**发送到服务端**。
3. 远程服务端接收此消息后，**将此消息发送给相应的 Stub 程序**。
4. 被调用函数**按获取的参数执行，并将结果返回给 Stub**。
5. Stub **将结果封装成消息，通过网络通信模块逐级传送给客户端**。

##### 4.3.2 Hadoop RPC 基本框架

###### 4.3.2.1 Hadoop RPC 使用

**主要对外提供两种接口**：

| 接口 | 作用 |
|---|---|
| `public static VersionedProtocol getProxy() / waitForProxy()` | **构造一个客户端代理对象**（该对象实现了某个协议），用于向服务器端发送 RPC 请求 |
| `public static Server getServer()` | **为某个协议（即 java 接口）实例构造一个服务器对象**，用于处理客户端发送的请求 |

**使用四步（原书示例，保留）**：

```java
// ① 定义 RPC 协议。RPC 协议是客户端和服务端之间的通信接口，定义服务端对外提供的服务接口
interface ClientProtocol extends VersionedProtocol {
    // 版本号。默认情况下，不同版本号的 RPC client 和 server 不能通信
    public static final long versionID = 1L;
    String echo(String value) throws IOException;
    int add(int v1, int v2) throws IOException;
}

// ② 实现 RPC 协议：定义 ClientProtocol 的实现类 ClientProtocolImpl

// ③ 构造并启动 RPC Server（numHandlers 表示服务端处理请求的线程数目）
server = RPC.getServer(new ClientProtocolImpl(), host, port, numHandlers, false, conf);
server.start();

// ④ 构造 RPC Client，并发送 RPC 请求
proxy = (ClientProtocol) RPC.getProxy(ClientProtocol.class, ClientProtocol.versionID, addr, conf);
int result = proxy.add(5, 6);
```

> [!note] `versionID` 的意义
> **默认情况下，不同版本号的 RPC Client 和 Server 不能通信**。这是 Hadoop 做滚动升级时的核心约束：**协议版本不匹配会直接拒绝连接**，不是"部分功能不可用"。

###### 4.3.2.2 RPC 类分析

```text
  Server                Client
    | extends             | extends
  RPC.Server            RPC.ClientCache
    | use                | use
    └────────┬───────────┘
             |
            RPC
```

| 内部类 / 成员 | 说明 |
|---|---|
| **`RPC.Server`** | 继承自 `Server` 抽象类，**用 Java 反射机制实现了 `call`**：**根据客户端请求中的调用方法名和对应参数完成方法调用** |
| **`RPC.ClientCache`** | **根据用户提供的 `SocketFactory` 缓存 `Client` 对象，以达到 Client 对象重用的目的** |
| **`Invocation` 对象** | **把函数调度信息（函数名、函数参数列表）封装**，通过网络发送给服务器端。服务端利用**反射机制 `Invoker` 类**，使用传递过来的 `Invocation` 对象调用函数 |

###### 4.3.2.3 ipc.Server 类（Reactor 模式，本章最硬的部分）

**Reactor 设计模式的两个特点**：

1. **通过派发/分离 I/O 操作事件提高系统并发性能**。
2. **提供粗粒度并发控制，使用单线程实现，避免复杂同步处理**。

**Reactor 的典型角色**：

| 角色 | 职责 |
|---|---|
| **Reactor** | **I/O 事件派发者** |
| **Acceptor** | **接受来自 Client 的连接**，**建立 Client 对应的 Handler**，**并向 Reactor 注册 Handler** |
| **Handler** | **与一个 Client 通信的实体**，按一定过程实现业务处理。内部进一步划分为 **read、decode、compute、encode、send** 等过程。**由于业务逻辑被分散的 I/O 事件打破，Handler 需要适当机制在信息不全（读到一半）时保存上下文，并在下一次 I/O 事件到来时能继续上次中断的处理** |
| **Reader / Sender** | Reactor 构建**存放数据处理的线程池**，**数据读出后立即扔到线程池等待后续处理**。为此 **Reactor 一般分离 Handler 中的读和写两个过程，分别注册单独的读事件和写事件**，由对应的 Reader 和 Sender 线程处理 |

**实现细节：三个阶段的线程模型（必背）**

**① 接收请求**

```text
Client ──(OP_ACCEPT)──> Listener（全 Server 只有 1 个）
                            │ 轮询分配连接
                            ▼
                        Reader 线程（可多个，各管一部分客户端连接）──(OP_READ)──> 封装成 Call
                            │
                            ▼
                        共享队列 callQueue
```

- 接收来自各个客户端的 RPC 请求，**封装成 `Call` 类放到一个共享队列（`callQueue`）**中。
- 该阶段分两个子阶段：**建立连接**（**Listener** 线程）和**接收请求**（**Reader** 线程）。
- **整个 Server 只有一个 Listener 线程**，统一监听连接请求；**一旦有新请求到达，采用轮询方式从线程池中选择一个 Reader 线程处理**。
- **Reader 线程可同时存在多个**，分别负责接收一部分客户端连接的 RPC 请求；**哪个 Reader 负责哪些客户端由 Listener 决定，采用简单轮询机制分配**。
- **Listener 和 Reader 各自包含一个 Selector 对象**，分别监听 **`SelectionKey.OP_ACCEPT`** 和 **`SelectionKey.OP_READ`** 事件。

**② 处理请求**

- 主要**从共享队列 `callQueue` 中获取 `Call` 对象，执行对应函数调用，并将结果返回给客户端**，**全部由 Handler 线程完成**。
- **Server 中存在多个 Handler 线程**，并行从共享队列读取 Call 并执行。
- **考虑到某些函数调用结果很大或网速慢，很难一次将结果发送回客户端**，此时 **Handler 将尝试把后续发送任务交给 Responder 线程**。

**③ 返回结果**

- **Server 仅存在一个 Responder 线程**，包含一个 Selector 对象，用于监听 **`SelectionKey.OP_WRITE`** 事件。
- 当 Handler 没能一次把结果返回给客户端时，**会向 Selector 注册 `OP_WRITE` 事件**，进而由 **Responder 采用异步方式继续发送未完成的结果**。

> [!note] 线程数量速记表
> | 线程 | 数量 | 监听事件 | 职责 |
> |---|---|---|---|
> | **Listener** | **1 个** | `OP_ACCEPT` | 接受连接，轮询分给 Reader |
> | **Reader** | **多个**（`ipc.server.read.threadpool.size`，默认 1） | `OP_READ` | 读请求 → 封装 `Call` → 入 `callQueue` |
> | **Handler** | **多个**（见 4.3.2.4） | — | 从 `callQueue` 取 `Call`，反射调用，回结果 |
> | **Responder** | **1 个** | `OP_WRITE` | 异步续发未发完的结果 |

###### 4.3.2.4 Hadoop RPC 参数调优

| 参数 | 含义 | 默认值 | 备注 |
|---|---|---|---|
| **`ipc.server.read.threadpool.size`** | **Reader 线程数目** | **1** | — |
| **`ipc.server.handler.queue.size`** | **每个 Handler 线程对应的最大 Call 数目**（即每个 Handler 的 Call 队列长度） | **100** | 见下方"原文笔误标注" |
| **`mapred.job.tracker.handler.count`** | **JobTracker（MapReduce 的 RPC Server）的 Handler 数目** | **10** | — |
| **`dfs.namenode.service.handler.count`** | **NameNode（HDFS 的 RPC Server）的 Handler 数目** | **10** | — |
| **`ipc.client.connect.max.retries`** | **客户端最大重试次数** | **10** | **连续尝试 10 次，每两次之间相隔 1 秒钟** |

> [!warning] 原文笔误标注（算术错误，非我推断）
> 语料原文："`ipc.server.handler.queue.size` 默认是 100。默认情况下，每个 Handler 线程对应的 Call 队列长度为 100。**如果 Handler 数目为 10，整个 Call 队列为 10*100=100**"。
> 显然应为 **10 × 100 = 1000**。原文此处计算错误，如实标注。
>
> 另注：语料中 "JobTracker 和 NameNode 分别是 MapReduce 和 HDFS 两个子系统的 RPC Server，**当集群规模较大时，这两个参数值会大大影响系统性能**" —— 大集群调大 Handler 数是标准调优动作。

#### 4.4 MapReduce 通信协议

##### 4.4.1 MapReduce 通信协议概述

> [!note] 版本坐标
> 在 **Hadoop 1.0.0** 中，MapReduce **共有 6 个主要通信协议**。
> **所有使用 Hadoop RPC 的协议基类均为 `VersionedProtocol`**，该类**主要用于描述协议版本号，以防止不同版本号的客户端与服务端之间通信**。

**直接面向 Client（用户）的 4 个协议**：

| 协议 | 使用者 | 用途 |
|---|---|---|
| **`JobSubmissionProtocol`** | **Client（一般为普通用户）↔ JobTracker** | **用户通过该协议提交作业、查看作业运行情况**等 |
| **`RefreshUserMappingProtocol`** | Client（**一般为管理员**） | **更新 MapReduce 用户-用户组映射关系** |
| **`RefreshAuthorizationPolicyProtocol`** | Client（一般为管理员） | **更新 MapReduce 服务级别访问控制列表** |
| **`AdminOperationsProtocol`** | Client（一般为管理员） | **查看/更新队列（存在于 JobTracker 和 Scheduler 中）访问控制列表和节点列表** |

**位于 MapReduce 框架内部的 2 个协议**：

| 协议 | 双方 | 用途 |
|---|---|---|
| **`InterTrackerProtocol`** | **TaskTracker ↔ JobTracker** | TaskTracker **汇报本节点的资源使用情况和任务运行状态**，并**执行 JobTracker 发送的命令** |
| **`TaskUmbilicalProtocol`** | **Task ↔ TaskTracker** | **每个 Task 实际上是同节点 TaskTracker 的子进程**，它们通过该协议**汇报 Task 运行状态、运行进度**等信息 |

> [!warning] 语料笔误标注
> 4.4.1 正文中该协议写作 **`TaskUmblilicalProtocol`**（多了一个 l），而 4.4.4 小节标题写作正确的 **`TaskUmbilicalProtocol`**。此处统一用正确拼写。
> 另外 4.4.1 中协议列表编号出现**两个"②"**（应为 ② ③），属原书排版错误。

##### 4.4.2 JobSubmissionProtocol 通信协议

**接口方法分 3 类**：

**① 作业提交**

```java
public JobStatus submitJob(JobID jobName, String jobSubmitDir, Credentials ts) throws IOException;
```

| 参数 | 含义 |
|---|---|
| `jobName` | **该作业 ID**，Client 可通过 **`getNewJobId()`** 函数为作业获取一个唯一 ID |
| `jobSubmitDir` | **作业文件（如 jar 包、xml 文件等）所在的目录**，**一般为 HDFS 上的一个目录** |
| `ts` | **作业分配到的密钥或者安全令牌**（见第 11 章） |

**② 作业控制**：用户提交作业后可进一步控制，主要有三个操作：

| 操作 | 方法 |
|---|---|
| 修改作业优先级 | `setJobPriority` |
| 杀死一个作业 | `killJob` |
| 杀死一个任务 | `killTask` |

**③ 查看系统状态和作业运行状态（典型函数）**：

```java
// 获取集群当前状态，如 slot 总数、所有正在运行的 Task 数目等
public ClusterStatus getClusterStatus(boolean detailed) throws IOException;
// 获取某个作业的运行状态
public JobStatus getJobStatus(JobID jobid) throws IOException;
// 获取所有作业的运行状态
public JobStatus[] getAllJobs() throws IOException;
```

##### 4.4.3 InterTrackerProtocol 通信协议

**最重要的方法是 `heartbeat`** —— **它周期性被调用，进而形成 TaskTracker 和 JobTracker 之间的心跳**。

```java
HeartbeatResponse heartbeat(TaskTrackerStatus status,
                            boolean restarted,
                            boolean initialContact,
                            boolean acceptNewTasks,
                            short responseId) throws IOException;
```

| 元素 | 说明 |
|---|---|
| 参数 `TaskTrackerStatus status` | 封装了**所在节点的资源使用情况**（**物理内存和虚拟内存总量和使用量、CPU 个数以及利用率**等）和**任务运行情况**（**每个任务运行进度、状态以及所处的阶段**等） |
| 返回值 `HeartbeatResponse` | 包含一个 **`TaskTrackerAction` 类型的数组**，该数组包含 **JobTracker 向 TaskTracker 传达的各种命令** |

**`TaskTrackerAction` 的 4 种命令类型（必背）**：

| 命令 | 含义 |
|---|---|
| **`CommitTaskAction`** | **Task 运行完成，提交其产生的结果** |
| **`ReinitTrackerAction`** | **重新对自己（TaskTracker）初始化** |
| **`KillJobAction`** | **杀死某个作业，并清理其使用的资源** |
| **`LaunchTaskAction`** | **启动一个新任务** |

> [!note] 心跳的本质
> **心跳 = 状态上行 + 命令下行**。TaskTracker 主动上报，JobTracker **不在心跳之外主动推命令**，全部命令**搭心跳响应的顺风车**返回。这决定了 1.x 的调度延迟**至少是一个心跳周期**（见第 7 章）。
> 该协议的**其他方法都是 get 方法**，用于从 JobTracker 获取信息。

##### 4.4.4 TaskUmbilicalProtocol 通信协议

**按频率分两类方法**：

**第一类：周期性调用的方法（2 个）**

```java
// Task 向 TaskTracker 汇报自己的当前状态，状态信息封装在 TaskStatus 中
boolean statusUpdate(TaskAttemptID taskId, TaskStatus taskStatus,
                     JvmContext jvmContext) throws IOException, InterruptedException;
// Task 周期性探测 TaskTracker 是否活着
boolean ping(TaskAttemptID taskid, JvmContext jvmContext) throws IOException;
```

> [!note] `statusUpdate` 与 `ping` 的协作（重要细节）
> **这两个方法并不是相互独立的，它们相互合作，共同完成 Task 状态汇报**。
> **一般情况下，Task 每隔 3s 会调用一次 `statusUpdate` 汇报最新进度**；**但如果 Task 在 3s 内没有处理任何数据**（比如当前记录处理速度太慢），**则不再汇报进度，而是直接调用 `ping` 探测 TaskTracker 是否存活**。
> 意义：**避免"任务没进度"被误判为"任务挂了"** —— 用 ping 维持存活信号。

**第二类：按需调用的方法（按 Task 运行阶段依次）**

| 阶段 | 方法 | 说明 |
|---|---|---|
| **① Task 初始化** | `getTask` | TaskTracker 从 JobTracker 收到启动新 Task 的命令（`LaunchTaskAction`）后，**首先创建一个子进程，并由该子进程调用 `getTask` 领取对应的 Task** |
| **② Task 运行中** | `reportDiagnosticInfo` / `fsError` / `fatalError` | **分别汇报 `Exception` / `FSError` / `Throwable` 异常和错误** |
| | `shuffleError` | **仅 Reduce Task 提供**，汇报 **Shuffle 阶段出现的错误** |
| | `reportNextRecordRange` | **汇报将要处理的记录范围**。目的：**Hadoop 可通过跳过坏记录提高程序容错性**，为便于定位坏记录位置，Task 需不断上报记录范围 |
| | `getMapCompletionEvent` | **专为 Reduce Task 提供**，**从 TaskTracker 获取已经完成的 Map Task 列表**，进而**获取 Map Task 产生的临时数据存放位置并远程读取** |
| **③ Task 运行完成** | **`commitPending` → `canCommit` → `done`** | **当 Task 处理完最后一条记录后，依次调用这三个方法完成最后工作** |

> [!note] 为什么 Reduce Task 需要 `getMapCompletionEvent`
> **Reduce Task 与 Map Task 之间存在数据依赖关系** —— reduce 必须等 map 产出后才能拉数据。这个方法是 **Shuffle** 开始前"拿地图"的动作（详见第 8 章）。
> 而 `commitPending → canCommit → done` 三段式正是第 3 章 **side-effect file + `OutputCommitter`** 在协议层的体现：**先挂起待提交 → 问能不能提交 → 提交完成**（用于防止推测执行的两个 attempt 同时提交）。

##### 4.4.5 其他通信协议

> [!abstract] 三个协议的共同点
> `RefreshUserMappingProtocol`、`RefreshAuthorizationPolicyProtocol`、`AdminOperationsProtocol` **均用于动态更新 Hadoop MapReduce 相关配置文件**。这些配置文件**涉及对 Hadoop 某些模块的访问权限**，因而**往往只把使用权限授予级别比较高的用户（如 Hadoop 管理员）**。
> 共同价值：**改权限/映射不用重启集群**（对比 3.3.1.1：普通配置项改完要重启）。

###### 4.4.5.1 RefreshUserMappingProtocol 协议

**两个作用**：

```java
public void refreshUserToGroupsMappings() throws IOException;        // 更新用户-用户组映射关系
public void refreshSuperUserGroupsConfiguration() throws IOException; // 更新超级用户代理列表
```

- **默认情况下，Hadoop 使用 UNIX/Linux 系统中自带的用户-用户组映射关系，且对其进行了缓存**。管理员在 UNIX 中修改了映射关系后，用 shell 更新到 MapReduce 缓存中：

```bash
./hadoop mradmin -refreshUserToGroupsMappings
```

**代理机制（superuser proxy）**：Hadoop 提供代理机制，**允许某些用户伪装成其他用户执行某些操作**。在 `core-site.xml` 中配置：

```xml
<property>
    <name>hadoop.proxyuser.oozie.groups</name>
    <value>group1, group2</value>
    <description>超级用户 oozie 可伪装成组 group1 和 group2 中任何用户</description>
</property>
<property>
    <name>hadoop.proxyuser.oozie.hosts</name>
    <value>host1, host2</value>
    <description>超级用户 oozie 只能在 host1 和 host2 两个节点上进行伪装</description>
</property>
```

配置后，**只要用户 oozie 拥有 Hadoop **Kerberos** key，则 host1 和 host2 两个节点上 group1 和 group2 两个组中所有用户可统一以用户 oozie 的身份提交作业**。

管理员动态修改超级用户代理列表：

```bash
./hadoop mradmin -refreshSuperUserGroupConfiguration
```

###### 4.4.5.2 RefreshAuthorizationPolicyProtocol 协议

- 用于**更新 MapReduce 服务级别访问控制列表**。**"服务级别访问控制表"实际上是每个通信协议的访问控制表** —— **每种通信协议均对应一定的访问权限**（例如：拥有 `JobSubmissionProtocol` 协议访问权限的用户可以提交作业、查看作业运行情况）。
- **每个协议的访问控制列表可在配置文件 `hadoop-policy.xml` 中配置**：

```xml
<property>
    <name>security.job.submission.protocol.acl</name>
    <value>user1,user2,group1,group2</value>
</property>
<!-- 用户 user1、组 group1 等拥有了 JobSubmissionProtocol 访问权限 -->
```

```bash
./hadoop mradmin -refreshServiceAcl       # 动态更新 hadoop-policy.xml
# 最终调用 RefreshAuthorizationPolicyProtocol 的 refreshServiceAcl 方法完成更新
```

###### 4.4.5.3 AdminOperationsProtocol 协议

**两个方法**：**更新队列访问控制列表（`refreshQueues`）** 和 **更新节点列表（`refreshNodes`）**。

**① 更新队列访问控制列表**

- **Hadoop 以队列为单位管理用户**，管理员可配置**队列与操作系统用户和用户组之间的映射关系**，**每个队列对应的用户或用户组称为该队列的访问控制列表**。
- 队列访问控制信息**可能存在于配置文件 `mapred-queue-acls.xml` 和调度器配置文件中**。在 `mapred-queue-acls.xml` 中，**管理员可为每个队列配置两种权限**：

| 权限 | 配置项 | 含义 |
|---|---|---|
| **提交作业权限** | `mapred.queue.<queue>.acl-submit-job` | **意味着该用户可向该队列提交作业并使用该队列中的计算资源** |
| **管理作业权限** | `mapred.queue.<queue>.acl-administer-job` | **意味着该用户可以改变任何作业的优先级、杀死任何作业等** |

```xml
<property>
    <name>mapred.queue.myqueue.acl-submit-job</name>
    <value>user1,user2,group1</value>
    <description>用户 user1、user2 和用户组 group1 可向队列 myqueue 中提交作业</description>
</property>
<property>
    <name>mapred.queue.myqueue.acl-administer-job</name>
    <value>user1</value>
</property>
```

```bash
./hadoop mradmin -refreshQueues
```

**② 更新节点列表（黑/白名单）**

| 名单 | 含义 | 配置项（均在 `mapred-site.xml`） |
|---|---|---|
| **白名单** | **完全可信赖的节点列表** | **`mapred.hosts`** |
| **黑名单** | **不允许加入 Hadoop 集群的节点列表** | **`mapred.hosts.exclude`** |

```bash
./hadoop mradmin -refreshNodes      # 动态更新这两个名单
```

> [!warning] 语料笔误标注
> 4.4.5.2 的命令在语料中写作 `./haddoop mradmin -refreshServiceAcl`（多了一个 d），应为 `./hadoop mradmin -refreshServiceAcl`。

> [!question] 第 4 章自测
> 1. Hadoop 为什么不用 RMI 而自己实现 RPC？（3 个理由）
> 2. Hadoop RPC 的四个组成层及各层实现机制？
> 3. Reactor 模式下 Listener / Reader / Handler / Responder 各几个线程、各监听什么事件？
> 4. 一次 RPC 从发出到拿到结果的 5 个步骤？
> 5. MapReduce 的 6 个通信协议分别是什么？哪 2 个是框架内部的？
> 6. `InterTrackerProtocol.heartbeat` 的返回值里 4 种 `TaskTrackerAction` 是什么？
> 7. Task 每隔多久 `statusUpdate` 一次？什么情况下改用 `ping`？
> 8. Task 完成时的三段式协议调用顺序是什么？
> 9. 白名单 / 黑名单的配置项分别叫什么？

### 第 5 章 作业提交与初始化过程分析

> [!tip] 本章定位
> **全书的第一条完整调用链**。涉及 **`JobClient`（准备运行环境）→ `JobTracker`（接收作业）→ `TaskScheduler`（初始化作业）** 三个组件。
> 复习目标：**能从头到尾口述"敲下 `hadoop jar` 之后发生了什么"**，包括 shell 脚本、`RunJar`、上传哪些文件到 HDFS 的哪个目录、生成哪两个 split 文件、JobTracker 侧建了什么对象。

#### 5.1 作业提交与初始化概述

**两个过程的区分**：

| 过程 | 主要工作 |
|---|---|
| **作业提交** | 主要涉及**创建目录、上传文件**等 |
| **作业初始化** | 用户提交作业后由 JobTracker 端完成，**主要是根据输入数据量和作业配置参数，将作业分解成若干个 Map Task 以及 Reduce Task，并添加到相关数据结构中，以等待后续被调度执行** |

**四步流程（原书图示）**：

```text
MapReduce App
     │ ① bin/hadoop jar xx.jar
     ▼
 JobClient ──② upload──> HDFS
     │
     └────────③ submitJob (RPC)────> JobTracker ④
                                        ├─ add(jobId, job) ──notify──> TaskScheduler(Listener)
                                        └─ initJob(job) <────invoke────┘
```

| 步骤 | 说明 |
|---|---|
| **步骤 1** | 用户**使用 Hadoop 提供的 shell 命令提交作业** |
| **步骤 2** | **`JobClient` 按作业配置信息（`JobConf`）将作业运行需要的全部文件上传到 JobTracker 文件系统（通常为 HDFS）的某个目录下** |
| **步骤 3** | **`JobClient` 调用 [[RPC]] 接口向 JobTracker 提交作业** |
| **步骤 4** | **JobTracker 接收到作业后，将其告知 `TaskScheduler`，由 `TaskScheduler` 对作业进行初始化** |

> [!note] 为什么作业文件一定要传 HDFS（原书两点理由）
> 1. **HDFS 是一个分布式文件系统，Hadoop 集群任何一个节点可直接从该系统下载文件** —— 即 **HDFS 上所有文件都是节点间共享的**（不考虑文件权限）。
> 2. **作业文件是运行 Task 必须的**。一旦上传到 HDFS，**任何一个 Task 只需知道存放路径就可下载到自己的工作目录中** —— 可看成**一个简便的文件共享方式**。
>
> 这一步是"**作业提交 = 把代码和配置变成集群可见**"的关键，也是为什么 Task 能在任意节点上跑起来。

#### 5.2 作业提交过程详解

##### 5.2.1 执行 `hadoop jar` 脚本与 RunJar

**提交命令示例（原书保留）**：

```bash
./hadoop jar xxx.jar \
    -D mapred.job.name="xxx" \
    -D mapred.reduce.tasks=2 \
    -files=blacklist.txt, whitelist.txt \
    -libjars=third-party.jar \
    -archives=dictionary.zip \
    -input /test/input \
    -output /test/output
```

###### 5.2.1.1 `bin/hadoop` 脚本做了什么

因为是 Java 程序，脚本**最终都要调用 Java 运行**，所以**最重要的就是添加前置参数（如 CLASSPATH）**。直接看脚本最后一行：

```bash
exec "$JAVA" $JAVA_HEAP_MAX $HADOOP_OPTS -classpath "$CLASSPATH" $CLASS "$@"
```

**（a）`JAVA_HEAP_MAX` 的设置**：

```bash
JAVA_HEAP_MAX=-Xmx1000m
# check envvars which might override default args
if [ "$HADOOP_HEAPSIZE" != "" ]; then
  JAVA_HEAP_MAX="-Xmx""$HADOOP_HEAPSIZE""m"
fi
```

- 先赋予**默认值 `-Xmx1000m`**，然后**检查 `hadoop-env.sh` 中是否设置并导出了 `HADOOP_HEAPSIZE`**，如果有就覆盖。

**（b）CLASSPATH 的构造**：主要把依赖库和配置文件加进去。

```bash
CLASSPATH="${HADOOP_CONF_DIR}"                 # ① 先用 Hadoop 配置文件目录初始化
if [ -d "$HADOOP_HOME/webapps" ]; then         # ② Hadoop 核心 Jar 包和 webapps
  CLASSPATH=${CLASSPATH}:$HADOOP_HOME
fi
for f in $HADOOP_HOME/hadoop-*-core.jar; do CLASSPATH=${CLASSPATH}:$f; done
for f in $HADOOP_HOME/lib/*.jar; do CLASSPATH=${CLASSPATH}:$f; done
for f in $HADOOP_HOME/lib/jsp-2.1/*.jar; do CLASSPATH=${CLASSPATH}:$f; done
for f in $HADOOP_HOME/hadoop-*-tools.jar; do TOOL_PATH=${TOOL_PATH}:$f; done   # 仅 archive 命令才加入
for f in $HADOOP_HOME/build/hadoop-*-tools.jar; do TOOL_PATH=${TOOL_PATH}:$f; done
if [ "$HADOOP_CLASSPATH" != "" ]; then CLASSPATH=${CLASSPATH}:${HADOOP_CLASSPATH}; done  # ③ 用户自定义
```

**（c）CLASS 的选择**：Shell 脚本**根据输入的命令参数来设置 `CLASS` 和 `HADOOP_OPTS`**，**`CLASS` 所指向的类才是最终真正执行命令的实体**：

| COMMAND | CLASS |
|---|---|
| `namenode` | `org.apache.hadoop.hdfs.server.namenode.NameNode` |
| `fs` | `org.apache.hadoop.fs.FsShell` |
| **`jar`** | **`org.apache.hadoop.util.RunJar`** |
| `archive` | `org.apache.hadoop.tools.HadoopArchives` |
| 其他 | `CLASS=$COMMAND` |

> [!tip] 想绕开 `hadoop` 脚本自己提交作业？
> 至少要**把 Hadoop 依赖的库和配置文件目录加到 CLASSPATH**（`JAVA_HEAP_MAX` 和 `HADOOP_OPTS` 不是必须的），然后**调用 `org.apache.hadoop.util.RunJar`**。

###### 5.2.1.2 RunJar 类（只有 main 和 unJar 两个方法）

| 步骤 | 动作 |
|---|---|
| ① | **检查传递参数是否符合要求**；**从第一个参数获取 jar 包名**，**试图从 jar 包中获取 manifest 信息以查找 mainclass name**；**如果查找不到，则把第二个参数设为 mainclass name** |
| ② | **在 `hadoop.tmp.dir` 下创建一个临时文件夹，并挂载关闭删除线程**，用于放置解压后的 jar 内容。解压由 **`unJar`** 完成：**通过 `JarEntry` 逐个获取 jar 包内的内容（文件夹和文件），释放到临时文件夹** |
| ③ | **添加 classpath**：依次加入**解压临时文件夹、传进来的 jar 包、临时文件夹内的 classes 文件夹、lib 里的所有 jar 包**；然后**以这个 classpath 为搜索 URL 新建一个 `URLClassLoader`**（**注意它的 parent 包括了刚才 `bin/hadoop` 脚本给的 classpath**），**并设置为当前线程的上下文类加载器** |
| ④ | **利用 `Class.forName`**（以上述 `URLClassLoader` 为类加载器）**动态生成 mainclass 的 Class 对象，获取其 main 方法**，以剩余参数调用之 |

**不依赖 `hadoop.sh` 和 `RunJar` 实现运行 Hadoop 程序的两步**：
a. **添加 Hadoop 的依赖库和配置文件**；
b. **解压 jar 包，添加 classpath，动态调用相应方法**。最偷懒的方法：**直接用 `RunJar` 类**。

> [!note] 关键结论
> 前面分析的都只是"前奏"，**真正的作业提交代码是在 MR 程序的 main 里，`RunJar` 最后会动态调用这个 main**。

###### 5.2.1.3 WordCount 的 main（作业提交代码模板）

```java
Configuration conf = new Configuration();
String[] otherArgs = new GenericOptionsParser(conf, args).getRemainingArgs();
if (otherArgs.length != 2) {
    System.err.println("Usage: wordcount <in> <out>");
    System.exit(2);
}
Job job = new Job(conf, "word count");
job.setJarByClass(WordCount.class);
job.setMapperClass(TokenizerMapper.class);
job.setCombinerClass(IntSumReducer.class);
job.setReducerClass(IntSumReducer.class);
job.setOutputKeyClass(Text.class);
job.setOutputValueClass(IntWritable.class);
FileInputFormat.addInputPath(job, new Path(otherArgs[0]));
FileOutputFormat.setOutputPath(job, new Path(otherArgs[1]));
System.exit(job.waitForCompletion(true) ? 0 : 1);
```

> [!warning] 高频现象解释：为什么 Eclipse 里 Run as Java Application 会跑本地？
> 因为**如果在 conf 中没有设置属性 `mapred.job.tracker`，默认使用 `LocalJobRunner` 运行作业**。
> 而 `Configuration` 是**通过当前线程上下文的类加载器来加载类和资源文件的**，所以**要想 Run on Hadoop，第一步必须让 conf 文件夹进入 `Configuration` 类加载器的搜索路径**（即当前线程上下文类加载器）——这正是 5.2.1.1(b) 里 `CLASSPATH="${HADOOP_CONF_DIR}"` 的意义。

**提交调用链（原书图示）**：

```text
JobClient 类
  runJob(job)
      │ invoke
      ▼
  submitJob(job)
      │ invoke
      ▼
  submitJobInternal(job) ────────── RPC ──────────> JobTracker.submitJob()
```

- 用户的 MR 程序已配置好运行时需要的各种信息（Mapper 类、Reducer 类、ReduceTask 个数等），**最终在 main 中调用 `JobClient.runJob`（新 API 是 `job.waitForCompletion(true)`）提交作业**。

##### 5.2.2 作业文件上传

`JobClient` 提交前的初始化工作包括：**获取作业 ID、创建 HDFS 目录、上传文件、生成 Split 文件**，**均由 `JobClient.submitJobInternal(job)` 实现**。

**文件上传/下载由 `DistributedCache` 工具完成**：它是一种**数据分发工具**，**整个流程对用户透明** —— **用户只需在提交作业时指定文件位置**，**至于这些文件的分发（需广播到各个 TaskTracker 上运行 Task）完全由 `DistributedCache` 完成**。

**一个典型 MapReduce 作业包含的 5 类资源**：

| 资源 | 说明 | 指定方式 |
|---|---|---|
| ① 程序 jar 包 | MapReduce 程序 jar 包 | 提交命令的主参数 |
| ② 作业配置文件 | 描述 MR 程序的配置信息（**根据 `JobConf` 对象生成的 xml 文件**） | 自动生成 |
| ③ 依赖的第三方 jar 包 | — | **`-libjars`** |
| ④ 依赖的归档文件 | 应用中用到的多个文件可打包成归档文件 | **`-archives`** |
| ⑤ 依赖的普通文件 | 如文本格式字典文件 | **`-files`** |

> [!note] 本地文件 vs HDFS 文件
> 应用程序依赖的文件**可放在本地磁盘，也可放在 HDFS 上，默认情况下存放在本地磁盘**。
> 例：`-libjars=third-party.jar` 的 `third-party.jar` 存在于本地目录；**如果文件已事先上传到 HDFS（如 `/data/`），可用 `-libjars=hdfs:///data/third-party.jar` 指定，则 MapReduce 不会再上传它们**。

**HDFS 上的目录结构（两个关键属性）**：

| 作业属性 | 属性值 | 说明 |
|---|---|---|
| **`mapreduce.jobtracker.staging.root.dir`** | **`${hadoop.tmp.dir}/mapred/staging`** | **HDFS 上作业文件的上传目录，由管理员配置** |
| **`mapreduce.job.dir`** | **`${mapreduce.jobtracker.staging.root.dir}/${user}/.staging/${jobId}`** | **用户 `${user}` 的作业 `${jobId}` 相关文件存放目录** |

**`${mapreduce.job.dir}/` 下的目录组织（原书图示，必背）**：

```text
${mapreduce.job.dir}/ ──┬──> archives/ ──> dictionary.zip
                        ├──> files/  ──┬──> whitelist.txt
                        │              └──> blacklist.txt
                        ├──> job.jar
                        ├──> job.split
                        ├──> job.splitmetainfo
                        ├──> job.xml
                        └──> libjars/ ──> third-party.jar
```

- 由于 `-libjars`、`-archives`、`-files` 指定的文件**均为本地文件**，JobClient 会把它们上传到 HDFS；**如果这些文件已存在于 HDFS 上，则不需要上传**。
- **作业文件上传完毕后，会将这些目录信息保存到作业配置对象 `JobConf` 中**。

**`DistributedCache` 的两种可见级别**：

| 级别 | 含义 | 代价 |
|---|---|---|
| **private** | **只会被用户自己使用，不能与其他用户共享** | 每个作业一份 |
| **public** | **在每个节点上保存一份，可被本节点上的所有作业和用户共享** | **大大降低文件复制代价，提高作业运行效率** |

**一个文件/目录要成为 public 级别，需同时满足两个条件**：
1. **该文件/目录对所有用户/用户组均有读权限**；
2. **该文件/目录的父目录、父目录的父目录……所有（上级）目录对所有用户/用户组有可执行权限**。

> [!warning] 易错点：副本数被悄悄调高
> 作业文件上传 HDFS 后，**可能有大量节点同时下载这些文件，产生"文件访问热点"造成性能瓶颈**。
> 为此 **JobClient 上传时会调高这些文件的副本数**，由参数 **`mapred.submit.replication`** 指定，**默认为 10**。
> 现象：**提交作业后 HDFS 上会出现副本数为 10 的 job.jar / job.xml 等文件**，这是设计如此（分摊负载），不要当成配置错误。

##### 5.2.3 产生 InputSplit 文件

- 用户提交作业后，**`JobClient` 会调用 `InputFormat` 的 `getSplits` 方法生成 InputSplit 相关信息**。**该信息包括两部分**，分别存到两个文件：

| 部分 | 使用者 | 用途 | 文件 |
|---|---|---|---|
| **① InputSplit 元数据信息** | **JobTracker** | **用以生成 Task 本地性（Task Locality）相关的数据结构** | **`job.splitmetainfo`** |
| **② 原始 InputSplit 信息** | **Map Task 初始化时** | **用以获取自己要处理的数据** | **`job.split`** |

两个文件都在 `${mapreduce.jobtracker.staging.root.dir}/${user}/.staging/${jobId}` 下。

**相关类在包 `org.apache.hadoop.mapreduce.split` 中**，主要有三个：**`JobSplit`、`JobSplitWriter`、`SplitMetaInfoReader`**。

**`JobSplit` 封装的三个基础类**：

**① `JobSplit.SplitMetaInfo`** —— 描述一个 **InputSplit** 的元数据：

```java
private long startOffset;        // 该 InputSplit 元信息在 job.split 文件中的偏移量
private long inputDataLength;    // 该 InputSplit 的数据长度
private String[] locations;      // 该 InputSplit 所在的 host 列表
```

`job.splitmetainfo` 的内容组织：

```text
META-SP | splitVersion | length
------------------------------------------
            SplitMetaInfo
------------------------------------------
            SplitMetaInfo
------------------------------------------
                ....
```

依次是：**头部标识字符串 `"META-SP"`**、**文件版本号 `splitVersion`**、**作业对应的 InputSplit 数目 `length`**，最后是 **length 个 `SplitMetaInfo`**。
**作业在 JobTracker 端初始化时，需读取 `job.splitmetainfo` 文件创建 Map Task**。

**② `JobSplit.TaskSplitMetaInfo`** —— 保存 InputSplit 元信息的数据结构：

```java
private TaskSplitIndex splitIndex;   // Split 元信息在 job.split 文件中的位置
private long inputDataLength;        // InputSplit 的数据长度
private String[] locations;          // InputSplit 所在的 host 列表
```

**`splitIndex` 保存了新任务需处理的数据位置信息在 `job.split` 文件中的索引**；**TaskTracker（从 JobTracker 端）收到该信息后，便可从 `job.split` 文件读取 InputSplit 信息，进而运行一个新任务**。

**③ `JobSplit.TaskSplitIndex`** —— **JobTracker 向 TaskTracker 分配新任务时，用于指定新任务待处理数据位置信息在 `job.split` 文件中的索引**。

> [!note] 一句话串起来
> `job.split` 存"数据本体描述"，`job.splitmetainfo` 存"每张数据的目录（偏移量 + 长度 + host）"。**JobTracker 只看 metainfo 就能做本地性调度**，不必读全部 split；**TaskTracker 拿到 `TaskSplitIndex` 后再去 `job.split` 里精确取自己那一份**。

> [!warning] 语料笔误标注
> 语料中 `private Stirng[] locations;` 应为 `private String[] locations;`；`localArchvies` 应为 `localArchives`；`-files=blacklist.txt, whilelist.txt` 中 `whilelist` 应为 `whitelist`；`thrid-party.jar` 应为 `third-party.jar`；`-D mapred.create.symlink=yess` 应为 `yes`；`_temopary` 应为 `_temporary`；`sumbitJob` 应为 `submitJob`。均为原书/语料印刷错误。

##### 5.2.4 作业提交到 JobTracker

**`JobClient` 最终调用 RPC 方法 `submitJob` 将作业提交到 JobTracker 端**。**在 `JobTracker.submitJob` 中依次执行以下 4 个操作**：

| # | 操作 | 说明 |
|---|---|---|
| **①** | **为作业创建 `JobInProgress` 对象** | **JobTracker 为每个作业创建一个 `JobInProgress` 对象，它维护作业的运行时信息，在作业运行过程中一直存在**，主要用于**跟踪正在运行作业的运行状态和进度** |
| **②** | **检查用户是否具有指定队列的作业提交权限** | **Hadoop 以队列为单位管理作业和资源，每个队列分配一定的资源，每个用户属于一个或多个队列且只能使用所属队列的资源** |
| **③** | **检查作业配置的内存使用量是否合理** | 见下表 |
| **④** | **通知 `TaskScheduler` 初始化作业** | 见下 |

**③ 内存检查的两组参数**：

| 侧 | 参数 | 作用 |
|---|---|---|
| **用户侧**（提交作业时指定） | **`mapred.job.map.memory.mb`** / **`mapred.job.reduce.memory.mb`** | 指定 **Map Task / Reduce Task 占用的内存量** |
| **管理员侧**（限制） | **`mapred.cluster.max.map.memory.mb`** / **`mapred.cluster.max.reduce.memory.mb`** | 限制**用户可配置的任务最大内存使用量** |

> **一旦用户配置的内存使用量超过系统限制，则作业提交失败。**

**④ 为什么由 TaskScheduler 初始化而不是 JobTracker（原书两点理由）**：

| # | 理由 |
|---|---|
| **a** | **作业一旦初始化便会占用一定量内存资源**。为**防止大量已初始化的作业排队等待调度而占用大量不必要的内存**，Hadoop **按一定策略选择性初始化作业以节省内存** |
| **b** | **任务调度器的职责是根据每个节点的资源使用情况为其分配最合适的任务**，而**只有经过初始化的作业才有可能得到调度**，因而**把作业初始化策略嵌到调度器中是一种比较合理的设计** |

**观察者模式（发布-订阅）的实现**：

```java
private synchronized JobStatus addJob(JobID jobId, JobInProgress job) throws IOException {
    ...
    synchronized (jobs) {
        synchronized (taskScheduler) {
            jobs.put(job.getProfile().getJobID(), job);
            for (JobInProgressListener listener : jobInProgressListeners) {
                listener.jobAdded(job);
            }
        }
    }
    ...
}
```

- **JobTracker 启动时会根据配置参数 `mapred.jobtracker.taskScheduler` 构造相应的任务调度器，并调用其 `start()` 方法初始化**。在该方法中，**调度器会向 JobTracker 注册 `JobInProgressListener` 对象以监听作业的添加/删除/更新事件**。
- **默认调度器是 `JobQueueTaskScheduler`，采用的调度策略是 FIFO**。

**`JobQueueTaskScheduler.start()`**：

```java
public synchronized void start() throws IOException {
    super.start();
    // taskTrackerManager 实际就是 JobTracker 对象（对 JobTracker 的封装）
    taskTrackerManager.addJobInProgressListener(jobQueueJobInProgressListener);
    eagerTaskInitializationListener.setTaskTrackerManager(taskTrackerManager);
    eagerTaskInitializationListener.start();
    taskTrackerManager.addJobInProgressListener(eagerTaskInitializationListener);
}
```

**注册了两个 `JobInProgressListener`，分工如下**：

| Listener | 用途 |
|---|---|
| **`EagerTaskInitializationListener`** | **作业初始化** |
| **`JobQueueJobInProgressListener`** | **作业排序** |

> [!note] 调度器可插拔
> **Hadoop 的调度器是一个可插拔模块**，用户**通过实现 `TaskScheduler` 接口**即可设计自己的调度器；通过 **`mapred.jobtracker.taskScheduler`** 指定使用哪个（第 10 章展开）。

#### 5.3 作业初始化过程详解

- **调度器调用 `JobTracker.initJob()` 函数对新作业进行初始化**。**作业初始化主要是构造 Map Task 和 Reduce Task 并对它们初始化**。
- **Hadoop 将每个作业分解成 4 种类型的任务**：**Setup Task、Map Task、Reduce Task、Cleanup Task**。
- **它们的运行时信息由 `TaskInProgress` 维护**，因此**创建这些任务实际上是创建 `TaskInProgress` 对象**。

##### 5.3.1 四种任务的创建过程

**① Setup Task（作业初始化标识任务）**

- 作用：**进行一些非常简单的作业初始化工作**，如**将运行状态设置为 "setup"**、**调用 `OutputCommitter.setupJob()`** 等。
- **该任务运行完成后，作业由 `PREP` 状态变为 `RUNNING` 状态，并开始运行 Map Task**。
- **分为 Map Setup Task 和 Reduce Setup Task 两种，每个作业各有一个**，**运行时分别占用一个 Map slot 和 Reduce slot**。
- **由于这两种任务功能相同，因此有且只有一个可以获得运行机会** —— **只要有一个开始运行，另一个马上被杀掉；哪个能运行取决于当时存在的空闲 slot 以及调度策略**。

```java
// 创建两个 TIP，Map 和 Reduce 各一个
setup = new TaskInProgress[2];
// 这个 Map 不会使用任何 split，只赋予它一个空 split
setup[0] = new TaskInProgress(jobId, jobFile, emptySplit, jobtracker, conf, this, numMapTasks + 1, 1);
setup[0].setJobSetupTask();
setup[1] = new TaskInProgress(jobId, jobFile, numMapTasks, numReduceTasks + 1, jobtracker, conf, this, 1);
setup[1].setJobSetupTask();
```

**② Map Task**

- **其数目以及对应的处理数据分片由应用程序中的 `InputFormat` 组件确定**。

```java
TaskSplitMetaInfo[] splits = createSplits(jobId);
numMapTasks = splits.length;
...
maps = new TaskInProgress[numMapTasks];
for (int i = 0; i < numMapTasks; ++i) {
    inputLength += splits[i].getInputDataLength();
    maps[i] = new TaskInProgress(jobId, jobFile, splits[i], jobtracker, conf, this, i, numSlotsPerMap);
}
```

**③ Reduce Task**

- **其数目由用户通过参数 `mapred.reduce.tasks` 指定（默认 1）**。
- **考虑到 Reduce Task 能否运行依赖于 Map Task 的输出结果，Hadoop 刚开始只会调度 Map Task**，**直到 Map Task 完成数目达到一定比例**（由 **`mapred.reduce.slowstart.completed.maps`** 指定，**默认是 0.05，即 5% 后才开始执行**）。

```java
this.reduces = new TaskInProgress[numReduceTasks];
for (int i = 0; i < numReduceTasks; i++) {
    reduces[i] = new TaskInProgress(jobId, jobFile, numMapTasks, i, jobtracker, conf, this, numSlotsPerReduce);
    nonRunningReduces.add(reduces[i]);
}
```

**④ Cleanup Task（作业结束标识性任务）**

- **主要完成一些作业清理工作**，如**删除作业运行过程中用到的一些临时目录（比如 `_temporary` 目录）**。
- **一旦该任务运行成功后，作业由 `RUNNING` 状态变为 `SUCCEEDED` 状态**。

> [!info] 建议复习原书图表：第 5 章 - 作业状态与 4 类任务关系图（语料无页码标记）
> 核心结论：**`Setup Task` 是 PREP→RUNNING 的开关，`Cleanup Task` 是 RUNNING→SUCCEEDED 的开关**，Map/Reduce Task 夹在中间。
> 这解释了为什么 JobTracker 里除了真正的 map/reduce 还有"两个看起来什么都没干的任务"。

> [!warning] 反直觉点：Setup/Cleanup 可以被关掉
> 由于 **setup/cleanup Task 可能会拖慢作业执行进度且降低作业的可靠性**（因为 MapReduce 需要保证这两个任务的成功），**0.21.0 版本后可通过配置选项 `mapred.committer.job.setup.cleanup.needed` 配置是否为作业创建 Setup/Cleanup Task**。
> 小作业关掉它能明显缩短端到端时间。

> [!question] 四种任务速查表
> | 任务 | 数量 | 谁决定 | 特殊点 |
> |---|---|---|---|
> | Setup Task | **2 个（Map/Reduce 各 1），实际只跑 1 个** | 固定 | PREP→RUNNING |
> | Map Task | **`splits.length`** | `InputFormat` | — |
> | Reduce Task | **`mapred.reduce.tasks`，默认 1** | 用户 | **等 map 完成 5% 才启动** |
> | Cleanup Task | — | 固定 | RUNNING→SUCCEEDED |

#### 5.4 Hadoop DistributedCache 原理分析

| 要点 | 说明 |
|---|---|
| **定位** | Hadoop 为方便用户进行应用程序开发而设计的**文件分发工具**，**能将只读的外部文件自动分发到各个节点上进行本地缓存，以便 Task 运行时加载** |
| **大体流程** | 用户提交作业后，Hadoop 把 **`-files` 和 `-archives` 选项指定的文件复制到 JobTracker 文件系统（一般为 HDFS）**；之后，**当某个 TaskTracker 收到该作业的第一个 Task 后，该任务负责从 JobTracker 文件系统下载到本地磁盘进行缓存**，**这样后续的 Task 就可以直接访问本地文件** |
| **额外用途** | **还可用于软件自动安装部署**。例：**用它将 JRE 的升级包分发到各个节点，每次运行程序 `DistributedCache` 检查是否有新的升级包，有则下载** |

##### 5.4.1 使用方法介绍

**两种使用方法**：**调用相关 API** 和 **设置命令行参数**。

###### 5.4.1.1 调用相关 API

**支持的 API**（可分发**归档文件**，后缀为 `.zip`、`.jar`、`.tar`、`.tgz` 或 `.tar.gz`，以及**普通文件**）：

```java
// 添加归档文件
public static void addCacheArchive(URI uri, Configuration conf)
// 添加普通文件
public static void addCacheFile(URI uri, Configuration conf)
// 将第三方 jar 包或者动态库添加到 classpath 中
public static void addFileToClassPath(Path file, Configuration conf, FileSystem fs)
// 在任务工作目录下建立文件软链接
public static void createSymlink(Configuration conf)
```

**使用分 3 步**（以 4 个文件为例）：

```bash
# 步骤1：准备文件，上传到 HDFS，并按可见级别设置访问权限
./hadoop fs -copyFromLocal dictionary.zip  /data/private/
./hadoop fs -copyFromLocal third-party.jar /data/private/
./hadoop fs -copyFromLocal blacklist.txt   /data/public/     # 后两个为 public 可见级别
./hadoop fs -copyFromLocal whitelist.txt   /data/public/
```

```java
// 步骤2：配置 JobConf
JobConf job = new JobConf();
DistributedCache.addCacheFile(new URI("/data/public/blacklist.txt#blacklist"), job);
DistributedCache.addCacheFile(new URI("/data/public/whitelist.txt#whitelist"), job);
DistributedCache.addFileToClassPath(new URI("/data/private/third-party.jar"), job);
DistributedCache.addCacheArchive(new URI("/data/private/dictionary.zip"), job);
DistributedCache.createSymlink(job);
```

```java
// 步骤3：在 Mapper 或 Reducer 中使用文件（运行前文件已下载到本地工作目录）
public static class MapClass extends MapReduceBase implements Mapper<K,V,K,V> {
    private Path[] localArchives;
    private Path[] localFiles;

    public void configure(JobConf job) {
        localArchives = DistributedCache.getLocalCacheArchives(job);
        localFiles    = DistributedCache.getLocalCacheFiles(job);
        // 调用 API 读取内容，保存到相关变量
    }
}
```

> [!tip] `#` 锚点语法
> `/data/public/blacklist.txt#blacklist` 中的 **`#blacklist` 是软链接名**，配合 `createSymlink` 后可在工作目录下直接用 `blacklist` 这个名字访问文件，不必关心真实文件名。

###### 5.4.1.2 设置命令行参数

**前提**：**用户编写 MapReduce 时实现 `Tool` 接口支持常规选项**，才可使用该方法。

- **第一个步骤**与"调用相关 API"的步骤 1 相同（把文件放到 HDFS 并设置权限）。
- **第二个步骤**用下面两种 shell 之一提交作业：

**shell 1（`-files` / `-libjars` / `-archives`）**：

```bash
./hadoop jar xxx.jar \
    -files=hdfs:///data/public/blacklist.txt#blacklist, \
           hdfs:///data/public/whitelist.txt#whitelist \
    -libjars=hdfs:///data/private/third-party.jar \
    -archives=hdfs:///data/private/dictionary.zip \
    ...
```

**shell 2（`-D` 直接设属性）**：

```bash
./hadoop jar xx.jar \
    -D mapred.cache.files=/data/public/blacklist.txt#blacklist, \
                          /data/public/whitelist.txt#whitelist \
    -D mapred.cache.archives=/data/private/dictionary.zip \
    -D mapred.job.classpath.files=/data/private/third-party.jar \
    -D mapred.create.symlink=yes \
    ...
```

| 命令行参数 | 对应配置属性 | 对应 API |
|---|---|---|
| `-files` | **`mapred.cache.files`** | `addCacheFile` |
| `-archives` | **`mapred.cache.archives`** | `addCacheArchive` |
| `-libjars` | **`mapred.job.classpath.files`** | `addFileToClassPath` |
| — | **`mapred.create.symlink`** | `createSymlink` |

> [!question] 第 5 章自测
> 1. 作业提交与初始化的 4 个步骤分别是什么？各自由谁完成？
> 2. 为什么作业文件必须上传到 HDFS？（两点理由）
> 3. `bin/hadoop jar` 最终执行的是哪个类？`RunJar` 做了哪几件事？
> 4. 为什么没配 `mapred.job.tracker` 时作业会跑本地？
> 5. `${mapreduce.job.dir}` 下有哪些文件？`job.split` 与 `job.splitmetainfo` 分别给谁用？
> 6. public / private 可见级别的区别与成为 public 的两个条件？`mapred.submit.replication` 默认多少？
> 7. `JobTracker.submitJob` 里依次做了哪 4 件事？为什么初始化交给 TaskScheduler 而不是 JobTracker？
> 8. 作业被分解成哪 4 种任务？各自的触发条件与数量？`mapred.reduce.slowstart.completed.maps` 默认多少？

### 第 6 章 JobTracker 内部实现剖析

> [!tip] 本章定位
> **全书篇幅最大、最硬的一章**。**JobTracker** 是整个 MapReduce 计算框架的**主服务**，相当于集群的"管理者"。
> 拆成三块复习：**① 它是怎么启动的（6.2）→ ② 它怎么通过心跳驱动一切（6.3）→ ③ 它怎么管状态、容错、推测执行和资源（6.4-6.7）**。
> 目标是能回答：**一个 Task 到底是怎么被选中、被分配、失败后怎么恢复的**。

#### 6.1 JobTracker 概述

| 要点 | 说明 |
|---|---|
| **定位** | 整个 MapReduce 计算框架中的**主服务**，相当于集群的"管理者"，**负责整个集群的作业控制和资源管理** |
| **进程形态** | **一个后台服务进程**，启动后**一直监听来自各个 TaskTracker 发送的心跳信息**（信息包含**节点资源使用情况和任务运行情况**），**将这些信息统一保存，并根据需要为 TaskTracker 分配新任务** |

##### 6.1.1 作业控制

- **JobTracker 在其内部使用"三层多叉树"方式描述和跟踪每个作业的运行状态**，作业被抽象成三层（**从上往下：作业监控层 → 任务监控层 → 任务执行层**）：

| 层 | 对象 | 职责 |
|---|---|---|
| **作业监控层** | **`JobInProgress`（JIP）** | **描述和跟踪整个作业的运行状态以及每个任务的运行情况** |
| **任务监控层** | **`TaskInProgress`（TIP）** | **描述和跟踪单个任务的运行状态** |
| **任务执行层** | **Task Attempt（TA）** | **考虑到任务可能失败，每个任务可能尝试多次直到成功**。**JobTracker 将每次尝试运行一次任务称为"任务运行尝试"，对应的任务运行实例称为 Task Attempt** |

> [!note] 成功判定规则（两层）
> **当任何一个 TA 运行成功后**，其上层对应的 **`TaskInProgress` 会标注该任务运行成功**；**当所有的 `TaskInProgress` 运行成功后，`JobInProgress` 会标注整个作业运行成功**。
> 这是"**任一 attempt 成功即 task 成功，所有 task 成功即 job 成功**"的两级收敛规则。

- **状态监控的价值**：**最重要的状态监控为容错和任务调度提供决策依据，并且通过监控信息可以推测出"拖后腿"的任务，并启动备份任务加快处理**。

##### 6.1.2 数据结构

- 为方便查找各种对象（TaskTracker、作业、任务等），**JobTracker 将相关信息封装成各种对象后，以 key/value 保存到 Map 中**，例如 **`jobID/JobInProgress`、`taskID/TaskInProgress`**。
- **JobTracker 将 `trackerID` 与 `TaskID` 集合的映射关系保存到 Map 数据结构 `trackerToTaskMap` 中**。
- **JobTracker 的各种操作（监控、更新等），实际上就是修改这些数据结构的映射关系**。

> [!warning] JobTracker 存在单点故障问题
> 为能在故障后尽可能快地恢复各个作业，**Hadoop 在作业运行的各个阶段记录日志，帮助恢复**（见 6.2.4 / 6.5.1）。

##### 6.1.3 资源管理

- **资源管理模块的作用是通过一定的策略将各个节点上的计算资源分配给集群中的任务**，**由可插拔的任务调度器完成**。
- **JobTracker 不断接收各个 TaskTracker 周期性发送的资源量和任务状态信息**，并**综合考虑 TaskTracker（所在 DataNode）的数据分布、资源剩余量、作业优先级、作业提交时间等因素**，为 TaskTracker 分配最合适的任务。

#### 6.2 JobTracker 启动过程分析

##### 6.2.1 JobTracker 启动过程概述

JobTracker 是后台进程，因此有一个 main 函数，通过代码启动：

```java
JobTracker tracker = startTracker(new JobConf());   // 创建 JobTracker 对象
tracker.offerService();                             // 启动各个服务
```

##### 6.2.2 重要对象初始化

`startTracker()` 最终创建一个 `JobTracker` 对象，该对象对以下对象初始化：

| 对象名 | 对应类名 | 解释 |
|---|---|---|
| **`secretManager`** | `DelegationTokenSecretManager` | **MapReduce 安全管理类** |
| **`aclsManager`** | `ACLsManager` | **作业级别和队列级别的管理和访问权限控制**。作业级别包括 **`VIEW_JOB` 和 `MODIFY_JOB`**；队列级别包括 **`ADMINISTER_JOBS` 和 `SUBMIT_JOB`** |
| **`taskScheduler`** | `TaskScheduler` | **调度器对象** |
| **`interTrackerServer`** | `Server` | **[[RPC]] Server** |
| **`infoServer`** | `HttpServer` | **将 Job、Task 和 TaskTracker 相关信息显示到 Web 前端** |
| **`recoveryManager`** | `RecoveryManager` | **作业恢复管理**：JobTracker 启动时**恢复上次停止时正在运行的作业，并恢复各个作业状态** |
| **`JobHistoryServer`** | `JobHistoryServer` | **查看历史信息** |
| **`dnsToSwitchMapping`** | `DNSToSwitchMapping` | **用于构造集群的网络拓扑结构**，能**将节点地址（IP 或 host）映射成网络位置** |

###### 6.2.2.1 ACLsManager 类

- 它是**权限管理类**，提供 **`checkAccess`** 方法对用户各种操作进行权限检查。例如 `JobTracker.submitJob` 中：

```java
try {
    aclsManager.checkAccess(job, ugi, Operation.SUBMIT_JOB);
} catch (IOException ioe) {
    LOG.warn("Access denied for user " + job.getJobConf().getUser()
             + ". Ignoring job " + jobId, ioe);
    job.fail();
    throw ioe;
}
```

- 涉及**两种权限**：**队列权限**（由 `QueueManager` 管理）和**作业权限**（由 `JobACLsManager` 管理）。

| 类 | 权限 | 参数 | 配置文件 |
|---|---|---|---|
| **`QueueManager`** | **作业提交权限**、**作业管理权限**（哪些用户可以管理该队列中的作业） | **`mapred.queue.<queue-name>.acl-submit-job`**<br>**`mapred.queue.<queue-name>.acl-administer-job`** | **`mapred-queue-acls.xml`** |
| **`JobACLsManager`** | **查看权限**、**修改权限** | **`mapred.job.acl-view-job`**<br>**`mapred.job.acl-modify-job`** | 作业提交时设定 |

**作业查看权限（VIEW_JOB）主要限制访问作业的敏感信息**：
- 作业级别的 Counter；
- 任务级别的 Counter；
- **任务的诊断信息**；
- **TaskTracker 的 Web UI 上显示的 log 信息**；
- **JobTracker 的 Web UI 上显示的 `job.xml` 文件**。

**作业修改权限（MODIFY_JOB）主要用于防止其他用户修改自己作业的信息**，包括：**杀掉作业、杀掉任务、修改作业优先级**。

###### 6.2.2.2 HttpServer 类

- **它封装了轻量的 Jetty**。

###### 6.2.2.3 DNSToSwitchMapping

- 该接口**定义了将 DNS 名称或者节点 IP 地址转成网络位置的规则**。**Hadoop 以层次树的形式定义网络位置，并依据该位置存取数据或者调度任务**。例：节点 `nodeX` 在数据中心 `dcX` 的机架 `rackX`，物理位置表示为 **`/dcX/rackX/nodeX`**。
- **默认实现是 `ScriptBasedMapping`**，允许**通过编写一个脚本定义转换规则**（由参数 **`topology.script.file.name`** 指定）。

**配置三步**：

```bash
# 步骤1：把节点与网络位置的映射写到 ${HADOOP_HOME}/conf/topology.data
node1 /dc1/rack1
node2 /dc1/rack1
node3 /dc1/rack1
node4 /dc2/rack2
```

```bash
# 步骤2：编写 shell 脚本 node2rack.sh
#!/bin/bash
HADOOP_CONF=${HADOOP_HOME}/conf
while [ $# -gt 0 ] ; do
    nodeArg=$1
    exec < ${HADOOP_HOME}/topology.data
    result=""
    while read line ; do
        ar=( $line )
        if [ "${ar[0]}" = "$nodeArg" ]; then
            result="${ar[1]}"
        fi
    done
    shift
    if [ -z "$result" ] ; then
        echo -n "/default/rack"
    else
        echo -n "$result"
    fi
done
```

```xml
<!-- 步骤3：在 core-site.xml 中添加 -->
<property>
    <name>topology.script.file.name</name>
    <value>/opt/scripts/node2rack.sh</value>
</property>
```

> [!warning] 语料笔误标注
> 语料中示例路径写作 `/opt/scirpts/node2rack.sh`（`scirpts`），应为 `/opt/scripts/...`；脚本中 `exec < ${HADOOP_HOME}/topology.data` 与步骤 1 说的 `${HADOOP_HOME}/conf/topology.data` 路径不一致，原书此处前后不一致，如实标注。

##### 6.2.3 各种线程功能

`offerService()` 还启动 JobTracker 内部几个比较重要的**后台服务线程**：**`expireTrackersThread`、`retireJobsThread`、`expireLaunchingTaskThread`、`completedJobStoreThread`**。

| 线程 | 功能 |
|---|---|
| **`expireTrackersThread`** | **发现和清理死掉的 TaskTracker** |
| **`retireJobsThread`** | **清理长时间驻留在内存中的已完成作业信息** |
| **`expireLaunchingTaskThread`** | **发现已被分配给某个 TaskTracker 但一直未汇报信息的任务** |
| **`completedJobStoreThread`** | **将已完成的作业信息保存到 HDFS** |

###### 6.2.3.1 expireTrackersThread

- 每个 TaskTracker 周期通过心跳汇报，**JobTracker 会记录每个 TaskTracker 最近的汇报心跳时间**。
- **如果某个 TaskTracker 在 10 分钟内未汇报心跳，则 JobTracker 认为它死掉**，并将相关信息从数据结构 **`trackerToJobsToCleanup`、`trackerToTasksToCleanup`、`trackerToTaskMap`、`trackerToMarkedTaskMap`** 中清除，**同时将正在运行的任务状态标注为 `KILLED_UNCLEAN`**。

###### 6.2.3.2 retireJobsThread

- JobTracker 会把已完成的作业信息放在内存中以便外部查询，但**随着完成的作业越来越多会占用太多内存**，因此需要清理。
- **满足条件（1 且 2）或（1 且 3）时，作业从数据结构 `jobs` 转移到过期作业队列中**：

| 条件 | 内容 |
|---|---|
| **条件 1** | **作业已运行完成**，即运行状态为 **`SUCCEEDED`、`FAILED`、`KILLED`** |
| **条件 2** | **作业完成时间距现在超过 24 小时**（由 **`mapred.jobtracker.retirejob.interval`** 配置） |
| **条件 3** | **作业拥有者已完成作业总数超过 100**（由 **`mapred.jobtracker.completeusersjobs.maximum`** 配置） |

- **过期作业统一保存到过期队列中；当过期作业超过 1000 个**（由 **`mapred.job.tracker.retiredjobs.cache.size`** 配置）**时，将从内存中彻底删除**。

###### 6.2.3.3 expireLaunchingTaskThread

- **用于发现已经被分配给某个 TaskTracker 但一直未汇报信息的任务**。
- **当 JobTracker 将某个任务分配给 TaskTracker 后，如果该任务 10 分钟内未汇报进度，则 JobTracker 认为该任务分配失败，将其标注为 `FAILED`**。

> [!warning] 两个"10 分钟"别搞混
> - `expireTrackersThread`：**TaskTracker 10 分钟未汇报心跳** → 判 TaskTracker 死。
> - `expireLaunchingTaskThread`：**任务 10 分钟未汇报进度** → 判任务分配失败。
> 原文特别注明："**未汇报进度和（前者）未汇报心跳不一样**"。

###### 6.2.3.4 completedJobStoreThread

**解决两个问题**：
1. **用户无法获取很久之前作业的运行信息**（因为会被从内存清除）；
2. **JobTracker 重启后作业运行信息丢失**。

- 该线程**通过保存作业运行日志的方式，使用户可以查询任意时间提交的作业和还原作业的运行信息**。
- **默认情况下，该线程不启用。**

##### 6.2.4 作业恢复

- **因为 JobTracker 存在单点故障问题，如果没有作业恢复机制，则所有作业需要重新提交，且已经计算完成的作业需要重新计算，浪费资源**。
- **机制**：**作业提交到运行结束的整个过程，JobTracker 会为一些关键事件记录日志（由 `JobHistory` 完成）**。

| 对象 | 关键事件 |
|---|---|
| **作业** | 作业提交、作业创建、作业开始运行、作业运行完成、作业运行失败、作业被杀死 |
| **任务** | 任务创建、任务开始运行、任务运行结束、任务运行失败、任务被杀死 |

- **当 JobTracker 因故障重启后，如果管理员启用了作业恢复功能（`mapred.jobtracker.restart.recover` 置为 true），则 JobTracker 会检查是否存在需要恢复运行状态的作业；如果有，通过 `RecoveryManager` 类完成，并重新调度未完成的任务（包括产生部分结果的任务）**。

#### 6.3 心跳接收与应答

> [!abstract] 心跳的三个作用（必背）
> **心跳是沟通 TaskTracker 与 JobTracker 的桥梁，它实际上是一个 [[RPC]] 函数。** TaskTracker 周期性调用该函数汇报节点和任务状态信息，从而形成心跳。三个作用：
> 1. **判断 TaskTracker 是否活着**；
> 2. **及时让 JobTracker 获取各节点上的资源使用情况和任务运行状态**；
> 3. **为 TaskTracker 分配任务**。

**`heartbeat` 函数签名与参数**（位于 JobTracker 类）：

```java
public synchronized HeartbeatResponse heartbeat(TaskTrackerStatus status,
                                                boolean restarted,
                                                boolean initialContact,
                                                boolean acceptNewTasks,
                                                short responseId)
```

| 参数 | 含义 |
|---|---|
| **`status`** | 封装 TaskTracker 上的各种状态信息（见下表） |
| **`restarted`** | 表示 **TaskTracker 是否刚刚重新启动** |
| **`initialContact`** | 表示 **TaskTracker 是否初次连接 JobTracker** |
| **`acceptNewTasks`** | 表示 **TaskTracker 是否可接受新任务**，**通常取决于 slot 是否有剩余和节点健康状况** |
| **`responseId`** | **心跳响应编号，用于防止重复发送心跳。每接受一次心跳后，该值加 1** |

**`TaskTrackerStatus` 封装的字段**：

```java
String trackerName;   // TaskTracker 名称，形如 tracker_mymachine:localhost.localdomain/127.0.0.1:34195
String host;          // TaskTracker 主机名
int httpPort;         // TaskTracker 对外的 HTTP 端口号
int failures;         // 该 TaskTracker 上已经失败的任务总数
List<TaskStatus> taskReports;   // 正在运行的各个任务状态
volatile long lastSeen;         // 上次汇报心跳的时间
private int maxMapTasks;        // Map slot 总数（允许同时运行的 Map Task 总数），由 mapred.tasktracker.map.tasks.maximum 设定
private int maxReduceTasks;     // Reduce slot 总数
private TaskTrackerHealthStatus healthStatus;  // TaskTracker 健康状况
private ResourceStatus resStatus;              // TaskTracker 资源（内存、CPU）信息
```

**返回值 `HeartbeatResponse`**：

```java
class HeartbeatResponse implements Writable, Configurable {
    short responseId;            // 心跳响应编号
    int heartbeatInterval;       // 下次心跳的发送间隔
    TaskTrackerAction[] actions; // 来自 JobTracker 的命令：杀死作业、杀死任务、提交任务、运行任务等
    Set<JobID> recoveredJobs = new HashSet<JobID>();  // 恢复完成的作业列表
}
```

> [!note] heartbeat 内部逻辑的两大步
> **更新状态 + 下达命令** —— JobTracker **先将 TaskTracker 汇报的最新任务运行状态保存到相应数据结构中**，然后**根据这些状态信息和外界需求（比如杀死一个作业）为其下达相应的命令**。

##### 6.3.1 更新状态

```java
/*
  检查是否允许该 TaskTracker 连接 JobTracker。
  当一个 TaskTracker 在 host list（由参数 mapred.hosts 指定）中，
  但不在 exclude list（由参数 mapred.hosts.exclude 指定）中时，可接入 JobTracker
*/
if (!acceptTaskTracker(status)) {
    throw new DisallowedTaskTrackerException(status);
}
/*
  如果该 TaskTracker 被重启了，则将之标注为健康的 TaskTracker，
  并从黑名单或者灰名单中清除；否则，启动 TaskTracker 容错机制以检查它是否处于健康状态
*/
if (restarted) {
    faultyTrackers.markTrackerHealthy(status.getHost());
} else {
    faultyTrackers.checkTrackerFaultTimeout(status.getHost(), now);
}
...
short newResponseId = (short)(responseId + 1);   // 响应编号 +1
/*
  记录心跳发送时间，以发现在一定时间内未发送心跳的 TaskTracker，
  并将之标注为死亡的 TaskTracker，此后不再向其分配新任务
*/
status.setLastSeen(now);
// 处理心跳
if (!processHeartbeat(status, initialContact, now)) {
...
```

**`processHeartbeat` 内部**先进行一系列异常情况检查，然后调用以下两个函数更新状态：

```java
updateTaskStatuses(trackerStatus);        // 更新 Task 状态
updateNodeHealthStatus(trackerStatus, timeStamp);  // 更新节点健康状态
```

##### 6.3.2 下达命令

更新完状态信息后，**JobTracker 为 TaskTracker 构造一个 `HeartbeatResponse` 对象作为心跳应答**。该对象主要有两个内容：**下达给 TaskTracker 的命令** 和 **下次汇报心跳的时间间隔**。

###### 6.3.2.1 下达命令

命令封装成 **`TaskTrackerAction`** 类，主要包括 **5 种**：**`ReinitTrackerAction`（重新初始化）、`LaunchTaskAction`（运行新任务）、`KillTaskAction`（杀死任务）、`KillJobAction`（杀死作业）和 `CommitTaskAction`（提交任务）**。

> [!note] 与 4.4.3 的差异提醒
> 第 4 章 `InterTrackerProtocol` 里列举了 4 种（`CommitTaskAction`、`ReinitTrackerAction`、`KillJobAction`、`LaunchTaskAction`），**本章补上了 `KillTaskAction`，共 5 种**。以本章为准。

**① `ReinitTrackerAction`**

JobTracker 收到心跳后**首先要进行一致性检查，如果发现异常情况，则要求 TaskTracker 重新初始化自己以恢复到一致状态**。**两种不一致情形**：

| 情形 | 描述 |
|---|---|
| **① 丢失上次心跳应答信息** | JobTracker 会保存向每个 TaskTracker 发送的**最近心跳应答**；如果 **JobTracker 刚刚重启且一个 TaskTracker 并非初次连接（`initialContact != true`），而最近的心跳应答信息丢失了** → 不一致 |
| **② 丢失 TaskTracker 状态信息** | JobTracker 接收到心跳后会将 TaskTracker 状态信息保存；**如果一个 TaskTracker 非初次连接但状态信息不存在** → 不一致 |

**② `LaunchTaskAction`**

- 封装了 TaskTracker 新分配的任务，**TaskTracker 接收到该命令后会启动一个子进程运行该任务**。
- **Hadoop 将作业分解后的任务分成两大类**：

| 类别 | 说明 | 成员 | 调度者 |
|---|---|---|---|
| **计算型任务** | **实际处理数据** | **Map Task 和 Reduce Task** | **由专门的任务调度器调度** |
| **辅助型任务** | **不处理实际数据**，通常用于**同步计算型任务**或者**清理磁盘上无用的目录** | **job-setup task、job-cleanup task、task-cleanup task** | **由 JobTracker 负责调度，且运行优先级高于计算型任务** |

其中 **job-setup task 和 job-cleanup task 分别用作计算型任务开始运行同步标识和结束运行同步标识**；**task-cleanup task 用于清理失败的计算型任务已经写到磁盘上的部分结果**。

```java
/*
  优先选择辅助型任务，优先级从高到低依次为：job-cleanup task、task-cleanup task 和 job-setup task
  这样可以让运行完成的作业快速结束，新提交的作业立刻进入运行状态
*/
List<Task> tasks = getSetupAndCleanupTasks(taskTrackerStatus);
// 如果没有辅助型任务，则选择计算型任务
if (tasks == null) {
    // 由调度器选择一个或多个计算型任务
    tasks = taskScheduler.assignTasks(taskTrackers.get(trackerName));
}
if (tasks != null) {
    for (Task task : tasks) {
        expireLaunchingTasks.addNewTask(task.getTaskID());
        // 将分配的任务封装成 LaunchTaskAction 对象
        actions.add(new LaunchTaskAction(task));
    }
}
```

> [!note] 分配顺序（必背）
> **如果一个正常的（不在 exclude list 黑名单中）TaskTracker 有空闲 slot（即 `acceptNewTasks=true`），JobTracker 会为它分配新任务。**
> **任务选择顺序：先辅助型任务，再计算型任务。**
> **辅助型任务内部顺序：`job-cleanup task` → `task-cleanup task` → `job-setup task`。**

**③ `KillTaskAction`**

封装 TaskTracker 需要杀死的任务。**TaskTracker 收到该命令后会杀掉对应任务、清理工作目录和释放 slot**。导致该命令的 4 类原因：

| # | 原因 |
|---|---|
| ① | 用户使用命令 **`./hadoop job -kill -task`** 或 **`./hadoop job -fail -task`** 杀死一个任务或使一个任务失败 |
| ② | **启用推测执行机制后**，同一份数据可能同时由两个 Task Attempt 处理，**当其中一个 Task Attempt 执行成功后，另一个将被杀掉** |
| ③ | **某个作业运行失败，它的所有任务将被杀掉** |
| ④ | **TaskTracker 在一定时间内未汇报心跳，JobTracker 认为其死掉，它上面所有 Task 均被标注为死亡** |

**④ `CommitTaskAction`（任务提交）**

- **为防止同一个 `TaskInProgress` 的两个同时运行的 Task Attempt（比如开启推测执行）同时打开一个文件或者往一个文件写数据**，**Hadoop 让每个 Task Attempt 写到单独一个文件中**（**以 `TaskAttemptID` 命名**，如 `attempt_201208071705_0008_r_00000_0`）。
- **通常 Hadoop 让每个 Task Attempt 将计算结果写到临时目录 `${mapred.output.dir}/_temporary/_${taskid}` 中，当某个 Task Attempt 成功运行后，再将计算结果最终转移到 `${mapred.output.dir}` 中**。
- **Hadoop 将一个成功运行完成的 Task Attempt 结果文件从临时目录"提升"至最终目录的过程，称之为"任务提交"。**
- **当 `TaskInProgress` 中一个任务被提交后，其他任务被杀死，同时意味着该 `TaskInProgress` 运行完成。**

> [!note] 与第 3 章呼应
> 这正是第 3 章 **side-effect file + `OutputCommitter`** 在 JobTracker 侧的落地：**每个 attempt 写自己的临时文件 → 成功后才"提升"到最终目录 → 同一 TIP 的其他 attempt 被杀**。

###### 6.3.2.2 调整心跳间隔

| 要点 | 说明 |
|---|---|
| **为什么不能太小** | **如果太小，JobTracker 需要处理高并发的心跳连接请求** |
| **为什么不能太大** | **如果太大，空闲的资源不能及时汇报给 JobTracker（进而为之分配新的 Task），造成资源空闲，进而降低系统吞吐率** |
| **谁来算** | **心跳间隔并不是一成不变的，它随集群规模动态调整**。**只有 JobTracker 知道某一时刻集群的规模**，因此**由 JobTracker 为每个 TaskTracker 计算下一次汇报心跳的时间间隔，并通过心跳机制告诉 TaskTracker** |

**两个参数**：

| 参数 | 含义 | 默认 | 最小 |
|---|---|---|---|
| **`mapred.heartbeats.in.second`** | **每增加多少个节点** | **100** | 1 |
| **`mapred.jobtracker.heartbeats.scaling.factor`** | **心跳时间间隔增加多少秒** | **1** | 0.01 |

即：**每增加 `mapred.heartbeats.in.second` 个节点，心跳间隔增加 `mapred.jobtracker.heartbeats.scaling.factor` 秒**。

> [!warning] 硬性下限
> **为防止用户参数设置不合理而对 JobTracker 产生较大负载，JobTracker 要求心跳时间间隔至少 3 秒。**

#### 6.4 Job 和 Task 运行时信息维护

- **`JobTracker` 的另一个功能是状态监控**，包括 **TaskTracker、作业和任务**等运行时状态的监控。
- 其中 **TaskTracker 状态监控比较简单**：**只需记录其最近心跳汇报时间和健康状况**（健康状况**由 TaskTracker 端的监控脚本检测，并通过心跳将结果发送给 JobTracker**）。

##### 6.4.1 作业描述模型

- **JobTracker 为每个作业创建一个 `JobInProgress` 对象以跟踪和监控其运行状态**。该对象**存在于作业的整个运行过程中：在作业提交时创建、作业运行完成时销毁**。
- **ID 体系（三层继承，必背）**：

| ID | 组成 | 示例 |
|---|---|---|
| **作业 ID** | **作业前缀字符串 + JobTracker 启动时间 + 作业提交顺序**，各部分用 `_` 连接 | `job_201208081824_0009`（`009` 表示该 JobTracker 运行以来的第 9 个作业） |
| **任务 ID** | **继承了作业 ID** 并扩展：**作业 ID（前缀字符串变为 `task`）+ 任务类型（map/reduce）+ 任务编号（从 000000 到 999999）** | `task_201208071706_0009_m_000000`（作业 `task_201208071706_0009`，类型 map，编号 000000） |
| **Task Attempt ID** | **继承了任务 ID**：**任务 ID（前缀为 `attempt`）+ 运行尝试次数（从 0 开始）** | `attempt_201208071706_0009_m_000000_0`（`0` 表示第 0 次尝试） |

> [!warning] 语料示例的内部不一致
> 语料中"作业 ID"示例写作 `job_201208081824_009`，而在解释任务 ID 时又说"**它的作业 ID 是 `task_201208071706_0009`**"（前缀变成了 `task`）。按原文，任务 ID 的"前缀字符串变为 task"，所以**任务 ID 中的作业部分确实以 `task` 开头**。此处如实保留原文表述，注意作业 ID 本身的示例位数（009 vs 0009）在语料中前后也不完全一致。

##### 6.4.2 JobInProgress

**用于监控和跟踪作业运行状态，并为调度器提供最底层的调度接口。**

**维护两种作业信息**：**静态信息**（作业提交时已确定好的）+ **动态信息**（随着作业运行而动态变化）。

###### 6.4.2.1 作业静态信息

```java
TaskInProgress maps[]    = new TaskInProgress[0];
TaskInProgress reduces[] = new TaskInProgress[0];
TaskInProgress cleanup[] = new TaskInProgress[0];
TaskInProgress setup[]   = new TaskInProgress[0];
int numMapTasks = 0;        // Map Task 的个数
int numReduceTasks = 0;     // Reduce Task 的个数
final long memoryPerMap;    // 每个 Map Task 需要的内存量
final long memoryPerReduce; // 每个 Reduce Task 需要的内存量
volatile int numSlotsPerMap = 1;     // 每个 Map Task 需要的 slot
volatile int numSlotsPerReduce = 1;  // 每个 Reduce Task 需要的 slot
/*
  允许每个 TaskTracker 上失败的 Task 个数，默认是 4；通过 mapred.max.tracker.failures 设置。
  当该作业在某个 TaskTracker 上失败的个数超过该值时，会将该节点添加到该作业的黑名单中，
  调度器不再为该节点分配该作业任务。
*/
final int maxTaskFailuresPerTracker;
...
private static float DEFAULT_COMPLETED_MAPS_PERCENT_FOR_REDUCE_SLOWSTART = 0.05f;
// 当有 5% 的 Map Task 完成后，才可以调度 reduce task
int completedMapsForReduceSlowstart = 0;
...
// 允许的 Map Task 失败比例的上限，通过参数 mapred.max.map.failures.percent 设置
final int mapFailuresPercent;
// 允许的 Reduce Task 失败比例的上限，通过参数 mapred.max.reduce.failures.percent 设置
final int reduceFailuresPercent;
...
// 作业优先级
JobPriority priority = JobPriority.NORMAL;
```

###### 6.4.2.2 动态作业信息

- **是指在作业运行期间会更新的信息**。
- 价值：**这些信息对于发现 TaskTracker / Job / Task 故障非常有用，也可以为调度器提供调度决策依据**。

##### 6.4.3 TaskInProgress

- **维护了一个 Task 运行过程中的全部信息**。
- **由于一个任务可能推测执行或重新执行，所以会存在多个 Task Attempt，且同一时刻可能有多个处理相同数据的任务尝试同时在执行**，**这些任务被同一个 `TaskInProgress` 对象管理和跟踪**。
- **只要任何一个任务尝试运行成功，`TaskInProgress` 就会标注该任务执行成功**。

##### 6.4.4 作业和任务状态转换图

###### 6.4.4.1 作业状态转换图

```text
              O
              ↓
FAILED <--------- PREP --------> KILLED
  |   ↑            ↓              ↑  |
  |   ↑            ↓              ↑  |
  |   ↑ <-------- RUNNING ------> ↑  |
  |                ↓                 |
  |            SUCCEEDED             |
  |                ↓                 |
  |----------------↓-----------------|
                   ↓
                   O
```

| 转换 | 触发事件 |
|---|---|
| **PREP → RUNNING** | **作业的 Setup Task（job-setup Task）成功执行完成** |
| **RUNNING → SUCCEEDED** | **作业的 Cleanup Task（job-cleanup Task）成功执行完成** |
| **PREP → FAILED/KILLED** | **人为 shell 命令杀死作业**：`./hadoop job [-kill|-fail] <jobid>` |
| **RUNNING → FAILED** | 多种情况：**人为 shell 杀死作业**（`./hadoop job -fail <jobid>`）、**作业的 cleanup/setup task 运行失败**、**作业失败的任务数超过一定比例** |
| **RUNNING → KILLED** | **人为使用 shell 命令杀死作业**：`./hadoop job -kill <jobid>` |

> [!warning] 语料笔误标注
> 语料中状态写作 **`FAIKLED`**，应为 **`FAILED`**。

###### 6.4.4.2 任务状态转移图

**一个任务的状态变化可能发生在 JobTracker 端或 TaskTracker 端。**

| # | 转换 | 说明 |
|---|---|---|
| ① | **UNASSIGNED → RUNNING** | 任务初始化状态为 `UNASSIGNED`；**当 JobTracker 将任务分配给某个 TaskTracker 后，该 TaskTracker 会为它准备运行环境并启动它**，之后进入 `RUNNING` |
| ② | **RUNNING → COMMIT_PENDING** | **只存在于产生最终结果的任务（Reduce Task 或 map-only 类型作业的 Map Task）中**。当任务**提交完最后一条记录**进入 `COMMIT_PENDING` 状态，**以等待 JobTracker 批准其提交任务** |
| ③ | **RUNNING → SUCCEEDED** | **只存在于 Map Task（且这些 Map Task 的结果将被 Reduce Task 进一步处理）中**，**当 Map Task 处理完最后一条记录后便意味着任务运行成功** |
| ④ | **RUNNING/COMMIT_PENDING → KILLED_UNCLEAN** | **TaskScheduler 收到来自 JobTracker 的 `KillTaskAction` 命令后**转换。原因：**人为杀死任务**、**同一 TIP 的多个并发 Task Attempt 中有一个成功而杀死其他**、**TaskTracker 超时导致其上所有任务变为 `KILLED_UNCLEAN`** |
| ⑤ | **RUNNING/COMMIT_PENDING → FAILED_UNCLEAN** | 多种情况：**本地文件读写错误**、**shuffle 阶段错误**、**任务在一定时间内未汇报进度（从而被 TaskTracker 杀掉）**、**内存使用量超过期望值**、**其他运行过程中的错误** |
| ⑥ | **UNASSIGNED → FAILED/KILLED** | **人为杀死任务** |
| ⑦ | **KILLED_UNCLEAN/FAILED_UNCLEAN → FAILED/KILLED** | **一旦进入 KILLED_UNCLEAN/FAILED_UNCLEAN，接下来必进入 FAILED/KILLED 状态，以清理已经写入 HDFS 上的部分结果** |
| ⑧ | **SUCCEEDED → KILLED** | **一个 TIP 已有一个 Task Attempt 运行完成，而备份任务也汇报成功，则备份任务将被杀掉**；或**用户人为杀死某个 Task，而 TaskTracker 刚好汇报对应 Task 成功** |
| ⑨ | **SUCCEEDED/COMMIT_PENDING → FAILED** | **Reduce Task 从 Map Task 端远程读取数据时，发现数据损坏或者丢失，则将对应 Map Task 状态标注为 `FAILED` 以便得到新调度** |

> [!note] 三个关键区分
> 1. **`UNASSIGNED`**：还没被分配出去。
> 2. **`*_UNCLEAN`**：已挂掉但**磁盘上还有部分结果没清理** → 必须再转 `FAILED`/`KILLED` 做清理（转换 ⑦）。
> 3. **Map Task 直接 `SUCCEEDED`，Reduce Task 要先 `COMMIT_PENDING`** —— 因为 reduce 的输出就是最终输出，需要 JobTracker 批准才能提交（对应第 4 章 `commitPending → canCommit → done`）。

#### 6.5 容错机制

##### 6.5.1 JobTracker 容错

- **JobTracker 掌握着整个集群的运行时信息**（节点健康状况、资源分布情况、所有作业运行时信息等）。
- **如果 JobTracker 因故障重启，部分信息很容易通过心跳机制重新构造**（如节点健康状况和资源分布情况），**但作业的运行时信息可能将全部丢失**。
- **因此 JobTracker 容错的关键点是如何保存和恢复作业的运行时信息**。

**三种恢复粒度（级别由低到高）**：

| 级别 | 说明 | 特点 |
|---|---|---|
| **作业级别** | **以作业为单位恢复，不关心各个任务的运行状态，只关注两种作业：运行完成或未完成** | **0.21.0 之后使用** |
| **任务级别** | **以任务为单位恢复，只关注两种任务：运行完成的任务和未运行完成的任务** | **1.0.0 之前 Hadoop 采用**；**这种方案比较复杂，需要处理特殊情况** |
| **记录级别** | — | 级别最高 |

> [!warning] 级别越低 ≠ 越好
> 原文明确：**级别越低，实现越简单，但造成资源浪费越严重**。
> 另注：语料中"1.0.0 之前采用任务级别"与"0.21.0 之后使用作业级别"在版本时间线上存在交叠表述（0.21.0 早于 1.0.0），如实保留原文。

##### 6.5.2 TaskTracker 容错

**三种容错机制**：**超时机制、灰名单与黑名单机制、Exclude list 与 Include List**。

###### 6.5.2.1 超时机制

**Hadoop 采用"一定时间未响应即认为故障"的通用方法发现 TaskTracker 故障**：

1. **TaskTracker 第一次汇报心跳后，JobTracker 会将其放入过期队列 `trackerExpiryQueue` 中，并将其加入网络拓扑结构**。
2. **TaskTracker 以后每次汇报心跳，JobTracker 均会记录最近心跳时间（`TaskTrackerStatus.lastSeen`）**。
3. **线程 `expireTrackersThread` 周期性扫描过期队列 `trackerExpiryQueue`，如果发现某个 TaskTracker 在 10 分钟内**（可通过 **`mapred.tasktracker.expiry.interval`** 设置）**未汇报心跳，则将其从集群中删除**。

**移除 TaskTracker 之前，JobTracker 会将该 TaskTracker 上所有满足以下两个条件的任务杀掉，并将它们重新加入任务等待队列，以便被调度到其他健康节点上重新运行**：

| 条件 | 内容 |
|---|---|
| **条件 1** | **任务所属作业处于运行或等待状态** |
| **条件 2** | **未运行完的 Task（Map Task 或 Reduce Task）**，或者 **Reduce Task 数目不为零的作业中已经完成的 Map Task** |

> [!warning] 关键推论（为什么有些已完成任务还要重跑）
> - **所有运行完的 Reduce Task** 和 **无 Reduce Task 的作业中已运行完成的 Map Task**：**无需重新运行**，因为**它们将结果直接写入 HDFS**（HDFS 有副本，数据还在）。
> - **包含 Reduce Task 的作业中已完成的 Map Task：仍需重新运行**，因为**正常的 TaskTracker 无法通过 HTTP 获取死亡 TaskTracker 上的本地磁盘数据**（map 输出只在本机磁盘，没有副本）。
>
> 这条推论同时解释了第 2 章那句"**map 输出写本地磁盘**"的代价。

###### 6.5.2.2 灰名单与黑名单机制

- **这两种名单中的 TaskTracker 均不可再接受作业**（**尽管可能还存活，但由于短时间内性能表现太差，JobTracker 不得不让它"休息"一会**）。
- **灰名单**：**通过启发式算法推断出存在问题的 TaskTracker 被加入灰名单**，**一段时间后，这些 TaskTracker 重新获得一次接受任务的机会**（可"复活"）。
- **黑名单**：**通过用户设定的脚本发现存在问题的 TaskTracker 被加入黑名单** —— **由 TaskTracker 通过心跳将该脚本的检查结果汇报给 JobTracker，一旦发现不健康，JobTracker 会将该 TaskTracker 加入黑名单**；**这些 TaskTracker 不再"复活"，直到监控脚本发现 TaskTracker 又活过来了**。

**灰名单的具体判定**：

- **每个作业在运行过程中会动态生成自己的 TaskTracker 黑名单**（一个 TaskTracker 列表），**位于其中的 TaskTracker 不再有运行该作业任何任务的机会**。
- **生成方法**：**作业记录每个 TaskTracker 使其失败的 Task Attempt 数目，一旦该数目超过 `mapred.max.tracker.failures`（默认 4），对应的 TaskTracker 会被加入该作业的黑名单**。
- **JobTracker 记录每个 TaskTracker 被（各）作业加入黑名单的次数 `#blacklist`**。当某个 TaskTracker **同时满足以下 3 个条件时，将被加入 JobTracker 的灰名单**：

| 条件 | 内容 |
|---|---|
| **条件 1** | **`#blacklist` 大小超过 `mapred.max.tracker.blacklists`**（**默认为 4**） |
| **条件 2** | **该 TaskTracker 的 `#blacklists` 大小超过所有 TaskTracker 的 `#blacklist` 平均值的 `mapred.cluster.average.blacklist.threshold`（默认 50%）倍** |
| **条件 3** | **当前灰名单中 TaskTracker 的数目小于所有 TaskTracker 数目的 50%** |

###### 6.5.2.3 Exclude list 与 Include list

| 名单 | 含义 |
|---|---|
| **Exclude list** | **非法节点列表**，**所有位于该列表中的节点将无法与 JobTracker 连接（在 [[RPC]] 层抛出异常）** |
| **Include list** | **合法列表**，**只有位于该列表中的节点才允许向 JobTracker 发起连接请求** |

- **默认情况下这两个列表是空的，表示任何节点可接入 JobTracker**。
- **这两个名单中的节点均由管理员配置，并可动态加载生效**。

```xml
<!-- 在 mapred-site.xml 中配置 -->
<property>
    <name>mapred.hosts</name>
    <value>/etc/hadoop_hosts/include_hosts</value>
    <description>合法节点所在文件，如果文件为空或者未配置，则表示所有节点均合法</description>
</property>
<property>
    <name>mapred.hosts.exclude</name>
    <value>/etc/hadoop_hosts/exclude_hosts</value>
    <description>非法节点所在文件，如果文件为空或者未配置，则表示所有节点均合法</description>
</property>
```

`include_hosts` 和 `exclude_hosts` 两个文件保存节点列表：

```text
node0000
node0001
node0002
```

**黑名单与非法节点（Exclude list）的两点不同**：

| # | 不同点 |
|---|---|
| **① 范围不同** | **黑名单是 TaskTracker 级别的；而非法节点列表是 host 级别的**（**一个 host 上可以有多个 TaskTracker**） |
| **② 任务运行结果不同** | **如果一个 TaskTracker 被动态加入黑名单，则它上面正在运行的任务可以正常结束（但不会为之分配新任务）**；**但被加入非法节点列表的节点则不同，它上面所有正在运行的任务将无法成功运行完成** |

> [!note] 三种机制合起来的价值
> **保证管理员可以动态将一些节点加入或移除集群**（配合第 4 章的 `./hadoop mradmin -refreshNodes`）。

##### 6.5.3 Job / Task 容错

###### 6.5.3.1 Job 容错机制

- **一个 Job 会被分解成多个任务，当所有任务成功运行完成时，作业才算运行成功**。
- 但在很多实际应用场景中（**搜索引擎日志分析、网页处理**等），**由于数据量巨大，丢弃一小部分并不影响最终结果**。**为了支持容错，MapReduce 允许丢弃部分输入数据而保证绝大部分数据有效** —— 即 **MapReduce 允许部分任务失败，而对应的处理结果不再计入最终结果**。

| 参数 | 作用 | 默认 |
|---|---|---|
| **`mapred.max.map.failures.percent`** | 允许失败的 **Map 任务数**占总任务数的百分比 | **0** |
| **`mapred.max.reduce.failures.percent`** | 允许失败的 **Reduce 任务数**占总任务数的百分比 | **0** |

> [!warning] 默认值的含义
> **默认情况下这两个参数值均为 0，即只要有一个 Map 任务或者 Reduce 任务失败，整个作业便运行失败。**
> 想要"容忍部分失败"必须**显式调大**这两个参数。

###### 6.5.3.2 Task 容错机制

- **每个 Task 运行状况由对应的一个 `TaskInProgress` 对象跟踪，它允许一个 Task 尝试运行多次，每次称之为 Task Attempt**。

| 参数 | 作用 | 默认 |
|---|---|---|
| **`mapred.map.max.attempts`** | **Map Task 尝试运行最大次数** | **4** |
| **`mapred.reduce.max.attempts`** | **Reduce Task 尝试运行最大次数** | **4** |

**如果 4 次仍未成功，`TaskInProgress` 被标记为 `FAILED`。**

**未成功运行的 Task Attempt 分两种**：**killed task（状态 `KILLED`）** 和 **failed task（状态 `FAILED`）**。

**killed task（MapReduce 框架主动杀死）的 3 种场景**：

| # | 场景 |
|---|---|
| ① | **人为**：`./hadoop job -kill -task <task-id>` |
| ② | **磁盘空间或者内存不足**：**MapReduce 采用一定策略杀死若干 Task 以释放资源**。**选择策略：优先选择 Reduce Task，其次是进度最慢的 Task** |
| ③ | **TaskTracker 丢失**：**如果 TaskTracker 未向 JobTracker 汇报心跳，JobTracker 认为其死掉，它上面所有任务将被杀掉** |

**failed task（自身运行失败）的场景**：

| # | 场景 |
|---|---|
| ① | **人为**：`./hadoop job -fail -task <task-id>` |
| ② | **本地文件读写错误**：磁盘坏道等原因 |
| ③ | **Shuffle 阶段错误**：**Reduce Task 从 Map Task 端远程读取数据过程出错** |
| ④ | **Counter 数目过多** |
| ⑤ | **一定时间内未汇报进度**：由于程序 bug 或数据格式问题，**任务在 `mapred.task.timeout`（默认 10 分钟）内未汇报进度** |
| ⑥ | **使用内存量超过期望值**：用户提交作业时可指定每个 Task 预期使用的内存量，运行中超过则失败 |
| ⑦ | **其他错误**：初始化错误、其他可能致命的错误 |

**Failed Task 与 Killed Task 的两点关键区别（必背）**：

| # | 区别 |
|---|---|
| **① 调度策略** | **一个 Task Attempt 在某个节点上 failed 后，调度器不会再将同一个 Task 的 Task Attempt 分配给该节点**；**而一个 Task Attempt 被杀掉（killed）后，仍可能被调度到同一个节点上运行** |
| **② 尝试次数** | **Task 容错机制是针对 failed task 的，即任何一个 Task 允许的失败次数是有限的**；**而对于 killed task，由于它们是被框架主动杀死、自身并没有问题，因此会不断尝试运行，直到成功** |

##### 6.5.4 Record 容错

- **MapReduce 采用迭代式处理模型**，把输入数据解析成一个个 key/value 迭代处理。**处理过程中可能存在一些坏记录，导致任务总是失败**。为此引入 **Record 级别容错机制** —— **它能够"有记忆"地运行任务，即记录前几次任务尝试中导致任务失败的 Record，并在下次运行时自动跳过这些坏记录**。

**坏记录导致任务失败的常见原因**：

| # | 原因 |
|---|---|
| ① | **某些记录的 key 或 value 超大，导致内存溢出** |
| ② | **用户程序使用第三方 jar，由于这些程序存在 bug，使得某些记录总是处理失败**，进而导致任务**运行崩溃或悬挂**（**长时间无响应，TaskTracker 会将其杀掉**） |

**两种应对**：

- **对第 ① 种**：**MapReduce 允许用户在 `InputFormat` 组件中设置 key 或 value 的最大长度，一旦超过该长度，则直接截断字符串以防止 OOM**。
- **对第 ② 种**：**采用"有记忆的运行方式"** —— **对于一个任务，MapReduce 会先尝试运行几次，如果总是失败，则会进入 skip mode 模式**。
  - **在 skip mode 下，每个 Task Attempt 不断将接下来要处理的数据区间发送给 TaskTracker，再由 TaskTracker 通过心跳发送给 JobTracker**，因此 **JobTracker 时刻保存尚未处理完成的数据所在区间**。
  - **如果因某条坏记录导致任务运行失败，JobTracker 会容易推断出坏记录所在区间**。
  - **当重新运行失败任务时，JobTracker 将过去识别出的所有坏记录区间"告诉"新 Task Attempt，从而可在运行过程中自动跳过这些坏记录区间**。
  - 代价与收益：**以丢失少量记录为代价保证整个任务运行成功，对于很多密集型作业（比如日志分析）是可以接受的**。

**由 `SkipBadRecords` 类控制，相关配置参数**：

| 参数 | 含义 | 默认值 |
|---|---|---|
| **`mapred.skip.attempts.to.start.skipping`** | **当任务失败次数达到该值时，才会进入 skip mode** | **2** |
| **`mapred.skip.map.max.skip.records`** | **最多允许跳过的记录数目** | **0（不启用跳过坏记录功能）** |
| **`mapred.skip.reduce.max.skip.groups`** | **Reduce Task 最多允许跳过的记录数目** | **0（不启用跳过坏记录功能）** |
| **`mapred.skip.out.dir`** | **检测出的坏记录存放目录**（Hadoop 将坏记录保存以便用户调试和跟踪） | **`${mapred.output.dir}/_logs/`** |

> [!tip] 实践提示
> 默认 **0 = 不启用**。要启用坏记录跳过，**必须同时把 `mapred.skip.map.max.skip.records`（或 reduce 版）设成大于 0**，否则即使进入 skip mode 也不会真的跳。

##### 6.5.5 磁盘容错机制

- **MapReduce 中任务需要频繁往磁盘上写数据**。**由于磁盘故障率明显高于其他硬件，因而设计合理的磁盘容错机制对于成功运行一个数据密集型作业尤为重要**。
- **MapReduce 中存在多个可配置选项用于设定各种数据输出目录，这些选项大多同时支持配置多个目录**。**为提高写效率和负载均衡，用户通常将不同磁盘挂载到这些目录**（原书"磁盘容错架构"图：`TaskTracker → /opt/disk0 /opt/disk1 /opt/disk2 → disk0 disk1 disk2`）。

###### 6.5.5.1 TaskTracker 采用的机制

- **TaskTracker 有多种策略可将数据均衡写到这些磁盘**：**轮询选择、随机选择、最多剩余空间磁盘优先**等。
- **TaskTracker 实现中采用了轮询策略**（**轮流选择磁盘作为任务的输出目录**）—— **比其他两种策略可明显降低产生写热点（大量任务同时往一个磁盘上写数据）的可能性，有利于实现负载均衡**。

**两个磁盘空间保护参数**：

| 参数 | 作用 |
|---|---|
| **`mapred.local.dir.minspacestart`** | **TaskTracker 需要保证的最小可用磁盘空间**。**只有当可用磁盘空间超过该参数值时，才会接收新任务** |
| **`mapred.local.dir.minspacekill`** | **TaskTracker 周期性检查所在节点的剩余磁盘空间，一旦低于该阈值，便会按照一定策略杀死正在运行的任务以释放磁盘空间** |

**目录健康检查**：

- **对于 MapReduce 而言，最重要的目录是用于保存 Map Task 中间结果的目录**，由参数 **`mapred.local.dirs`** 指定。
- **TaskTracker 刚启动时，首先会检查这些目录健康状况，并将健康目录保存下来以便使用**。
- 之后**还会周期性（`mapred.disk.healthChecker.interval`，默认 60 秒）检查各个目录的健康状况**；**一旦发现某个正常目录出现故障（比如属性变为只读），则会重新对自己初始化**（**该过程与 JobTracker 向 TaskTracker 发送 `ReinitTrackerAction` 后 TaskTracker 重启过程一样**，涉及清理磁盘空间、初始化等服务）。

###### 6.5.5.2 JobTracker 采用的机制

- **JobTracker 上保存了所有任务信息，它可以通过已经完成的任务产生的数据量估算其他同作业任务需要的磁盘空间**，**这可以防止因为某个节点磁盘空间不足以容纳某个任务运行结果而造成任务运行失败**。

**估算方法（线性模型）**：

- **当一个作业已经运行完成的 Map Task 数目超过 Map Task 总数的 1/10 时，JobTracker 开始估算剩余 Map Task 产生的数据量**：

$$\text{estimatedTotalMapOutput} = \text{inputSize} \times \frac{\text{completedMapsOutputSize}}{\text{completedMapsInputSize}} \times 2$$

$$\text{estimatedMapOutput} = \frac{\text{estimatedTotalMapOutput}}{\text{numMapTasks}}$$

其中：**`inputSize` 表示输入数据总量**；**`completedMapsOutputSize / completedMapsInputSize` 表示所有已运行完成的 Map Task 的总输出和总输入数据量之比**；**最后乘 2 表示输出数据量会翻倍（保守估计）**。

**在此基础上估算 Reduce Task 的输入数据量**：

$$\text{estimatedReduceInput} = \frac{\text{estimatedTotalMapOutput}}{\text{numReduceTasks}}$$

- **如果估算到某个 Map/Reduce Task 产生的数据量或者输入的数据量超过某个 TaskTracker 剩余磁盘空间，则不会将该 Task 分配给它**。

#### 6.6 任务推测执行原理

- **在分布式环境下，因为负载、bug、资源分布不均等原因，造成同一个作业的多个任务之间运行速度不一致**，**有些任务的运行速度明显慢于其他任务，会拖慢作业的整体进度**。
- **Hadoop 采用推测执行机制（Speculative Execution）**：**它根据一定的法则推测出"拖后腿"的任务，并为这样的任务启动一个备份任务**，**该任务与原始任务同时处理同一份数据，并最终用最先成功完成任务的计算结果作为最终结果**。

| 参数 | 作用 | 默认 |
|---|---|---|
| **`mapred.map.tasks.speculative.execution`** | 是否对 **Map Task** 启用推测执行 | **true** |
| **`mapred.reduce.tasks.speculative.execution`** | 是否对 **Reduce Task** 启用推测执行 | **true** |

##### 6.6.1 计算模型假设

**Hadoop 在设计之初隐含 5 个假设，正是这些假设影响了 Hadoop 最初的推测执行算法**：

| # | 假设 |
|---|---|
| ① | **每个节点的计算能力一样** |
| ② | **任务的执行速度随时间线性增长** |
| ③ | **启动一个备份任务的代价可以忽略不计** |
| ④ | **一个任务的进度可以表示成已完成工作量占总工作量的比例（0-1 之间）**。Map Task：**已读数据量占数据分片大小的比例**；Reduce Task：**分为 Shuffle、Sort 和 Reduce 三个阶段，每个阶段各占总时间的 1/3**，阶段内部算法同 Map Task |
| ⑤ | **同一个作业同种类型的任务工作量是一样的，所用总时间相同** |

**进度公式**：

$$\text{progress} = \begin{cases} M/N & \text{FOR Map Task} \\ \frac{1}{3}(K + M/N) & \text{FOR Reduce Task} \end{cases}$$

其中 **$M$ 表示已读的数据量，$N$ 表示总数据量，$K = 0,1,2$ 分别对应 Shuffle、Sort、Reduce 三个阶段**。

> [!note] 原书算例
> 一个 Reduce Task **位于 Reduce 阶段**（$K=2$），**已读取数据量为 120MB，总数据量 200MB**，则进度为：
> $\frac{1}{3} \times (2 + 120/200) = 86.7\%$

> [!warning] 假设失效的后果
> **这些假设完全是基于同构集群和负载均衡的前提**；**一旦集群异构或负载不均衡（比如不同 Reduce Task 之间计算量差距很大），则很多机制将会产生问题**。这是后面算法不断演进的根本原因。

##### 6.6.2 1.0.0 版本的算法

**如果一个任务同时满足以下 3 个条件，则会为该任务启动一个备份任务**：

| 条件 | 内容 |
|---|---|
| **①** | **该任务尚未进入 skip mode**（**由于推测执行机制和跳过坏记录机制均会减慢任务执行进度，考虑到性能，不会同时启用这两个功能**） |
| **②** | **该任务没有其他正在运行的备份任务**（**当前 Hadoop 最多允许一个任务同时启动两个 Task Attempt**） |
| **③** | **该任务已经运行时间超过 60s 且当前正在运行的 Task Attempt 落后（同一个作业的 Task Attempt）平均进度 20%** |

满足即为"拖后腿"任务，启动备份任务。**当任务的某个 Task Attempt 成功运行后，JobTracker 会杀掉另一个 Task Attempt。**

**该版本存在的 3 个问题**：

| # | 问题 |
|---|---|
| ① | **适用情况考虑不全**：**当作业大部分任务已经完成，如果存在若干个 Task Attempt 的运行进度等于或超过 80%，则此时总不会启动备份任务** |
| ② | **缺乏保证备份任务执行速度的机制**：**由于新启动的备份任务需要处理原始 Task Attempt 已经处理完的数据，因此需要保证备份任务的运行速度不低于原始 Task Attempt，否则将失去备份任务的意义** |
| ③ | **参数不可配置**：**比如上面的 60s 和 20% 不可配置** |

##### 6.6.3 0.21.0 版本的算法（LATE）

**0.21.0 使用新算法 LATE（Longest Approximate Time to End）**，**采用基于任务运行速度和任务最大剩余时间的策略，尽可能提高发现"拖后腿"任务的可能性**。

- 针对"缺乏保证备份任务执行速度的机制"：**根据历史任务运行速度对节点进行性能评测，以识别出快节点和慢节点，并将新启动的备份任务分配给快节点**。
- 针对"参数不可配置"：**增加了配置项**。

**三个新增配置项**：

| 参数 | 含义 | 默认 |
|---|---|---|
| **`mapred.job.speculative.slownodethreshold`** | 定义该作业在**任意一个 TaskTracker 上已运行完成任务的平均进度增长率**（一个任务在单位时间内运行进度的增长量）**与所有已运行完成任务的平均速度增长率的最大允许差距（标准方差倍数）**。**如果超过该值，则该 TaskTracker 性能过低，不会在其上启动一个备份任务** | **1** |
| **`mapred.job.speculative.slowtaskthreshold`** | 定义该作业的**任意一个任务平均进度增长率与所有正在运行任务的平均增长率的最大允许差距（标准方差倍数）**；**如果超过该值，需要为之启动一个备份任务** | **1** |
| **`mapred.job.speculative.speculativecap`** | **限定该作业允许启动备份任务的数目占正在运行任务的百分比** | **0.1** |

> [!warning] 语料笔误标注
> 语料中第二个参数写作 **`mapred.job.sepculative.slowtaskthreshold`**（`sepculative`），应为 **`mapred.job.speculative.slowtaskthreshold`**。

##### 6.6.4 2.0 版本算法（YARN）

- **使用了 YARN**。它采用的算法不同于以上两种，**重点关注新启动的备份任务是否有潜力比当前正在运行的任务完成更早**。**如果推测出更晚，那么启动备份任务只是浪费资源；否则，启动备份任务才有意义**。

**假设任务 T 执行进度为 `progress`，可通过一定算法推测出该任务最终完成时刻 `estimateEndTime`；另一方面，如果此刻为该任务启动一个备份任务，则可推断出它可能完成的时刻 `estimateEndTime'`**：

$$\text{estimateEndTime} = \text{estimatedRunTime} + \text{taskStartTime}$$

$$\text{estimatedRunTime} = \frac{\text{currentTimestamp} - \text{taskStartTime}}{\text{progress}}$$

$$\text{estimateEndTime}' = \text{currentTimestamp} + \text{averageRunTime}$$

其中 **`currentTimestamp` 为当前时间，`taskStartTime` 为任务启动时间，`averageRunTime` 为已经成功运行完成的任务的平均时间**。

- **YARN 总是选择 `estimateEndTime - estimateEndTime'` 差值最大的任务，并为之启动备份任务**。
- **为防止大量任务同时启动备份任务浪费资源，YARN 为每个作业设置了同时启动的备份任务数目上限**。

##### 6.6.5 小结

> [!note] 一句话总结推测执行
> **推测机制实际上采用了以空间换时间的算法** —— **同时启动多个相同任务处理相同数据，并让这些任务竞争以缩短数据处理时间**。
> **显然这种方法需要占用更多计算资源，如果在计算资源紧缺时，应该合理使用该机制。**

#### 6.7 Hadoop 资源管理

| 组成 | 说明 |
|---|---|
| **资源表示模型** | **用于描述资源的组织方式。Hadoop 使用 slot 组织各节点上的资源** |
| **资源分配模型** | **决定如何将资源分配给各个作业/任务。在 Hadoop 中，这一部分由一个可插拔式的调度器完成** |

- **Hadoop 引入 "slot" 概念表示各个节点上的计算资源**：**为了简化资源管理，Hadoop 将各个节点上的资源（CPU、内存和磁盘等）等量切分成若干份，每一份用一个 slot 表示**，同时**规定一个 task 可根据实际需要占用多少 slot**（**能使用多少 slot 完全由调度器决定，大部分调度器对一个 Task 占用一个 slot**）。
- **通过 slot，Hadoop 将多维度资源抽象简化成一种资源 slot，从而大大简化了资源管理问题**。
- **slot 相当于任务运行的"许可证"，一个任务得到该"许可证"后才能有机会运行**。
- **每个节点 slot 数目决定了该节点上的最大允许任务并发度**。**slot 分为 Map slot 和 Reduce slot 两种**：

| 配置项 | 作用 |
|---|---|
| **`mapred.tasktracker.map.tasks.maximum`** | 每个节点 **Map slot** 数量 |
| **`mapred.tasktracker.reduce.tasks.maximum`** | 每个节点 **Reduce slot** 数量 |

- **在分布式计算领域，资源分配问题实际上是一个任务调度问题** —— **主要任务是根据当前集群中各个节点上的资源（CPU、内存和网络等）剩余情况与各个用户作业的服务质量（QoS）要求，在资源和作业/任务之间做出最优匹配**。
- **由于 Map Task 和 Reduce Task 使用不同类型的 slot，因此任务调度器对它们分别单独调度**。**默认情况下，当 Map Task 完成数目达到总数 5%**（**`mapred.reduce.slowstart.completed.maps`** 配置）**后，才开始启动 Reduce Task**。

**一个作业从提交到开始执行的 7 步（原书图示）**：

```text
Client ──① submitJob──> JobTracker ──② initJob────> TaskScheduler
                          │  ←────────────────── ④ assignTasks
                          │  ──────────────────> ⑤ tasks list
TaskTracker ──③ askForNewTask / ⑥ tasks-to-launch──> ⑦ launch task ──> Task
```

| 步骤 | 说明 |
|---|---|
| 1 | **客户端调用作业提交函数将程序提交到 JobTracker 端** |
| 2 | **JobTracker 收到新作业后，通知任务调度器（TaskScheduler）对作业进行初始化** |
| 3 | **某个 TaskTracker 向 JobTracker 汇报心跳**，其中包含**剩余的 slot 数目和能否接收新任务**等信息 |
| 4 | **如果该 TaskTracker 能接收新任务，则 JobTracker 调用 TaskScheduler 对外函数 `assignTasks` 为该 TaskTracker 分配新任务** |
| 5 | **TaskScheduler 按照一定的调度策略为该 TaskTracker 选择最合适的任务列表，并将该列表返回给 JobTracker** |
| 6 | **JobTracker 将任务列表以心跳应答的形式返回给对应的 TaskTracker** |
| 7 | **TaskTracker 收到心跳应答后，发现需要启动新任务，则直接启动该任务** |

##### 6.7.1 任务调度框架分析

- **在 Hadoop 中，任务调度是一个可插拔的模块**，用户可根据需要实现它，**在配置文件中指定相应调度器（`mapred.jobtracker.taskScheduler`）**，**这样 JobTracker 启动时便会加载该调度器**。

**调度器公共基础类**：

```java
abstract class TaskScheduler implements Configurable {
    protected Configuration conf;
    protected TaskTrackerManager taskTrackerManager;   // 实际就是 JobTracker
    ...
    public synchronized void setTaskTrackerManager(TaskTrackerManager taskTrackerManager) {
        this.taskTrackerManager = taskTrackerManager;
    }
    ...
    public void start() throws IOException { }       // 初始化函数
    public void terminate() throws IOException { }   // 结束函数
    // 为 TaskTracker 分配新任务
    public abstract List<Task> assignTasks(TaskTracker taskTracker) throws IOException;
}
```

**JobTracker 与调度器的互相调用关系**（原书类图）：

| 方向 | 调用 |
|---|---|
| JobTracker → Scheduler | `result.taskScheduler.setTaskTrackerManager(result)`（**把 JobTracker 自己注入调度器**） |
| JobTracker 构造器 | `taskScheduler = (TaskScheduler) ReflectionUtils.newInstance(scheduler.class, conf);`（**反射构造调度器对象**） |
| `JobTracker.offerService()` | `taskScheduler.start();` —— **初始化调度器** |
| Scheduler → JobTracker | `taskTrackerManager.addJobInProgressListener(xxxListener)` —— **向 JobTracker 注册作业监听器** |
| JobTracker | `public void addJobInProgressListener(JobInProgressListener listener) { jobInProgressListeners.add(listener); }` |
| JobTracker → Listener | `addJob()` 中 `for (JobInProgressListener listener : jobInProgressListeners) { listener.add(job); }` |
| JobTracker → Scheduler | `heartbeat()` 中 `tasks = taskScheduler.assignTasks(taskTrackers.get(trackerName));` |

**三点结论**：

1. **任务调度器需要通过一个或者多个 `JobInProgressListener` 对象从 JobTracker 端监听作业状态的变化**，包括**作业添加、作业更新和作业删除**等。
2. **任务调度器包括两个功能：作业初始化和任务调度**。其中 **作业初始化发生在 `JobInProgressListener.jobAdded()` 之后、`TaskScheduler.assignTasks()` 之前**，**通过函数 `JobInProgress.initJob(JobInProgress)` 完成**。
3. **任务调度器中最重要的对外函数是 `assignTasks`** —— **JobTracker 收到能接收新任务的 TaskTracker 后，会调用该函数为它分配新任务**。

**三级调度模型（重要）**：

- **Hadoop 以队列为单位管理作业和资源，每个队列有一定量资源，同时管理员可指定每个队列中资源的使用者以防止滥用**。
- **添加"队列"这一概念后，现有的 Hadoop 调度器本质上均采用了三级调度模型**：**当一个 TaskTracker 出现空闲资源时，调度器会依次选择 ① 一个队列 → ②（选中队列中的）作业 → ③（选中作业中的）任务**，**并最终将这个任务分配给 TaskTracker**。

> [!note] 不同调度器的差异在哪
> **不同任务调度器的主要区别在于"队列选择策略"和"作业选择策略"不同，而"任务选择策略"通常是相同的** —— **给定一个节点，从一个作业中选择一个任务需考虑的因素是一样的，均为数据本地性**。
> 因此 **Hadoop 把任务选择策略封装成一个通用的模块供各个调度器使用，具体存放在 `JobInProgress` 中的 `obtainNewMapTask` 和 `obtainNewReduceTask` 中**。

##### 6.7.2 任务选择策略分析

- **任务选择发生在调度器选定一个作业后，目的是从该作业选择一个合适的任务**。
- **选择 Map Task 时需要考虑数据本地性**（尽量将任务调度到数据所在节点），**同时还需考虑失败任务、备份任务的调度顺序**；**由于 Reduce Task 没有数据本地性，因此只需考虑失败任务、备份任务的调度顺序**。

###### 6.7.2.1 数据本地性

- **为了减少任务执行过程中的网络传输开销，Hadoop 尽量将任务调度到数据所在节点**。**为实现本地性，Hadoop 需要管理员提供网络拓扑结构**。
- **Hadoop 采用了三层网络拓扑结构**：**根节点表示整个集群，第一层代表数据中心，第二层代表机架或交换机，第三层代表实际用于计算和存储的物理节点**。**对于目前 Hadoop 版本，默认采用了二层网络拓扑结构，即数据中心一层暂未被考虑**。
- **Hadoop 根据输入数据与实际分配的计算资源之间的距离将任务分成三类**：

| 类别 | 含义 | 优先级 |
|---|---|---|
| **node-local** | **输入数据与计算资源同节点** | 最高 |
| **rack-local** | **同机架** | 次之 |
| **off-switch** | **跨机架** | 最低 |

- **当输入数据与计算资源位于不同节点上时，Hadoop 需要将输入远程复制到计算资源所在节点进行处理。两者距离越大，需要的网络开销越大**。
- **Hadoop 进行任务选择时采用了自下而上查找的策略**。**由于当前采用两层网络拓扑结构，这种机制决定了任务优先级从高到低分别为：node-local、rack-local、off-switch**。

> [!info] 建议复习原书图表：第 6 章 - 数据本地性三类场景图（语料无页码标记）
> 假设某一时刻 TaskTracker X 出现空闲计算资源、向 JobTracker 汇报心跳请求新任务，调度器为之选择了任务 Y：
> - **场景 1**：X 是 H1，任务 Y 输入数据块为 **b1** → **node-local**
> - **场景 2**：X 是 H1，任务 Y 输入数据块为 **b2** → **rack-local**
> - **场景 3**：X 是 H1，任务 Y 输入数据块为 **b4** → **off-switch**
>
> 核心结论：**本地性是"相对某个具体 TaskTracker"而言的，同一个任务在不同节点上的本地性等级不同**；调度器要做的就是在自下而上的查找中优先命中更好的等级。

###### 6.7.2.2 Map Task 选择策略

**`JobInProgress` 为 Map Task 维护了 5 个数据结构**：

```java
// Node 与未运行的 TIP 集合映射关系，通过作业的 InputFormat 可直接获取
Map<Node, List<TaskInProgress>> nonRunningMapCache;
// Node 与运行的 TIP 集合映射关系，一个任务获得调度机会，其 TIP 便会添加进来
Map<Node, Set<TaskInProgress>> runningMapCache;
// non-local 且未运行的 TIP。non-local 指任务没有输入数据（InputSplit 为空），
// 这可能是一些计算密集型作业
final List<TaskInProgress> nonLocalMaps;
// 按照 Task Attempt 失败次数排序的 TIP 集合
final SortedSet<TaskInProgress> failedMaps;
// non-local 且正在运行的 TIP
Set<TaskInProgress> nonLocalRunningMaps;
```

**调度器直接调用 `JobInProgress.obtainNewMapTask` 方法**（**它封装了所有调度器公用的任务选择策略**）。**主要思想：优先选择运行失败的任务以让其快速重新获取运行机会 → 其次按数据本地性策略选择尚未运行的任务 → 最后查找正在运行的任务、尝试为"拖后腿"任务启动备份任务**。

| 步骤 | 内容 |
|---|---|
| **步骤 1** | **合法性检查**：**如果一个作业在某个节点上失败任务数超过一定阈值，或该节点剩余磁盘量不足，则不再将该作业的任何任务分配给该节点** |
| **步骤 2** | **从 `failedMaps` 列表选择任务**。**失败次数越多的任务，被调度的机会越大**。注意：**为了让失败任务快速得到重新运行机会，在进行任务调度时不再考虑数据本地性** |
| **步骤 3** | **从 `nonRunningMapCache` 选择任务**，采用本地性策略，优先级依次为 **node-local → rack-local → off-switch** |
| **步骤 4** | **从 `nonLocalMaps` 选择任务**。**由于其中的任务没有输入数据，因此无须考虑数据本地性** |
| **步骤 5** | **从 `runningMapCache` 列表中选择任务**：遍历它，查找**是否正在运行且"拖后腿"的任务**，**如果有，为其启动一个备份任务** |
| **步骤 6** | **从 `nonLocalRunningMaps` 列表中选择任务**。同步骤 5 |

> [!warning] 短路规则
> **步骤 2-6 中查找到一个合适的任务后直接返回，不进行后面的步骤。**

###### 6.7.2.3 Reduce Task 选择策略

- **由于 Reduce Task 不存在数据本地性，`JobInProgress` 为其只保存了两个数据结构**：**`nonRunningReduces`（尚未运行的 TIP 列表）** 和 **`runningReduces`（正在运行的 TIP 列表）**。

| 步骤 | 内容 |
|---|---|
| **步骤 1** | **合法性检查**（同 Map Task） |
| **步骤 2** | **从 `nonRunningReduces` 列表选择任务**。**无需考虑本地性**，只需遍历该列表，**选择第一个满足条件（未曾在该节点上失败过）的任务** |
| **步骤 3** | **从 `runningReduces` 列表中选择任务**，**为"拖后腿"的任务启动备份任务** |

##### 6.7.3 FIFO 调度器分析

- **当前 Hadoop 自带很多调度器，最常用包括 FIFO 调度器、Capacity Scheduler 和 Fair Scheduler 三种**（详见第 10 章）。
- **FIFO 调度器即"首先到达的作业获得调度机会"**，由 **`JobQueueTaskScheduler`** 实现。

```text
                        TaskScheduler
                             ↓
EagerTaskInitializationListener <---- JobQueueTaskScheduler ----> JobQueueJobInProgressListener
        ↓                                                                    ↓
        ↓----------------------------> JobInProgressListener <---------------↓
```

**`JobQueueTaskScheduler` 同时向 JobTracker 注册两种作业监听器**：

| Listener | 职责 | 排序原则 |
|---|---|---|
| **`EagerTaskInitializationListener`** | **对用户提交的作业进行初始化**。考虑到待初始化的作业也非常多，需采用一定策略决定初始化顺序 | **基本策略：选择优先级高的作业；当优先级相同，选择提交时间早的作业** |
| **`JobQueueJobInProgressListener`** | **维护作业的调度顺序** | **先按优先级，再按提交时间，最后是作业 ID** |

**FIFO 调度器的调度机制（由 `assignTasks` 实现）**：

**① 计算可用 slot 数目**（**FIFO 调度器尽量将所有任务均衡调度到各个 TaskTracker，以便均衡使用各个节点上的资源**）。对于 TaskTracker X，假设它的 **slot 总数为 `trackerCapacity`**，**当前正在运行的任务数是 `trackerRunningTasks`**：

$$\text{loadFactor} = \min\left\{ \frac{\sum(\text{numTasks} - \text{finishedTasks})}{\text{totalSlots}},\ 1 \right\}$$

$$\text{availableSlots} = \lfloor \text{loadFactor} \times \text{trackerCapacity} \rfloor - \text{trackerRunningTasks}$$

其中 **`numTasks` 和 `finishedTasks` 分别表示作业总的任务数和已经完成的任务数，`totalSlots` 表示系统任务总数**。

**② 分配任务**：**遍历作业队列（已经按照调度顺序排好），并依次调用 `JobInProgress` 类中的 `obtainNewMapTask` 和 `obtainNewReduceTask` 为该 TaskTracker 选择 `availableSlots` 个任务**。

> [!note] `availableSlots` 的含义
> 它**不是"物理空闲 slot 数"，而是"按全局负载折算后该节点应当分到的 slot 数"减去已运行数**。这就是为什么 FIFO 调度器能在多作业间均衡摊派任务。

##### 6.7.4 Hadoop 资源管理优化

**三种优化方案**：

| 方案 | 思路 | 解决的问题 |
|---|---|---|
| **① 基于动态 slot 方案** | **Hadoop 1.0 中的资源分配采用了静态资源设置策略，即每个节点事先配置好可用的 slot 总数，这些 slot 数目一旦启动无法再动态修改**，实际中会导致**资源利用率过高或过低**。动态方案：**在每个节点上安装一个 slot 数目动态调整模块 `SlotsAdjuster`，它根据节点上的资源利用率动态调整 slot 数目** | 静态配置不适应负载变化 |
| **② 基于无类别 slot 方案** | **由于先调度 Map Task、之后才逐渐调度 Reduce Task，因此刚开始 Map slot 紧缺而 Reduce slot 空闲；当 Map Task 全部完成后，Reduce slot 紧缺而 Map slot 空闲**。区分 slot 类别降低了 slot 利用率 → **MapTask 和 Reduce Task 共享这些资源** | **slot 类别造成的资源碎片/错配** |
| **③ 基于真实资源需求量方案** | 无类别 slot 的粒度仍过于粗糙（**例：一个 slot 代表 2GB 内存和 1 个 CPU，而任务只需要 1GB 内存 → 产生资源碎片**）。**由于资源本质是多维的（CPU、内存、网络 I/O 等），最直接方案是让任务直接向调度器申请自己需要的资源，调度器按实际需要分配** | 粗粒度 slot 导致利用率过低或过高 |

> [!tip] 这条演进路线就是"为什么会有 YARN"
> 静态 slot → 动态 slot → 无类别 slot → 多维真实资源申请。**每一步都在放松"slot"这个过度简化的抽象**，最终 YARN 用"Container + 多维资源请求"取代 slot。

> [!question] 第 6 章自测
> 1. JobTracker 的"三层多叉树"是哪三层？各自对象是什么？成功如何判定？
> 2. JobTracker 启动时初始化了哪些重要对象？启动了哪 4 个后台线程？各自做什么？
> 3. `expireTrackersThread` 的 10 分钟 与 `expireLaunchingTaskThread` 的 10 分钟分别判什么？
> 4. 心跳的三个作用是什么？`heartbeat` 的 5 个参数各是什么含义？
> 5. 5 种 `TaskTrackerAction` 是什么？辅助型任务的选择顺序是什么？
> 6. 任务提交（CommitTaskAction）为什么要写到 `_temporary` 临时目录？
> 7. 作业状态机与任务状态机的关键转换有哪些？（各说 5 条）
> 8. 灰名单的 3 个判定条件是什么？黑名单与非法节点（Exclude list）的两点区别？
> 9. Failed Task 与 Killed Task 的两点区别？
> 10. 磁盘容错里 JobTracker 的估算公式是什么？`×2` 是什么含义？
> 11. 推测执行的 3 代算法各自的核心思想？LATE 的 3 个参数默认值？
> 12. Map Task 选择的 6 个步骤与"短路规则"？
> 13. FIFO 调度器 `availableSlots` 怎么算？三级调度模型是什么？

### 第 7 章 TaskTracker 内部实现剖析

> [!tip] 本章定位
> **TaskTracker** 是 Hadoop 集群中运行于**各个节点上的服务**，是本章主角。它**扮演着"通信枢纽"的角色，是 JobTracker 与 Task 之间的"沟通桥梁"**。
> 复习主线：**启动（7.2）→ 心跳（7.3）→ 执行 JobTracker 的命令（7.4）→ 目录管理（7.5）→ 真正把任务跑起来（7.6：本地化 + JVM 复用 + 资源隔离）**。

#### 7.1 TaskTracker 概述

| 要点 | 说明 |
|---|---|
| **角色** | **"通信枢纽"，JobTracker 与 Task 之间的"沟通桥梁"**。**一方面从 JobTracker 端接收并执行各种命令，另一方面将本节点的各个任务状态周期性汇报给 JobTracker** |
| **与 JobTracker 通信** | 采用 **`InterTrackerProtocol`** 协议，**JobTracker 扮演 [[RPC]] Server，TaskTracker 扮演 RPC Client** |
| **与 Task 通信** | 采用 **`TaskUmbilicalProtocol`** 协议，**TaskTracker 扮演 RPC Server** |
| **防干扰** | **为防止任务之间互相干扰，TaskTracker 为每个任务创建一个单独的 JVM**，**并有专门的线程监控其资源使用情况，一旦发现超量使用资源就直接将其杀死** |

> [!note] 一句话记忆协议方向
> **TaskTracker 对上是 Client（主动发心跳），对下是 Server（被动接收 Task 汇报）。** 它是唯一一个"既当 Client 又当 Server"的角色。

#### 7.2 TaskTracker 启动过程

- **TaskTracker 服务由 `TaskTracker` 类实现，该类实现 4 个接口**：**`MRConstants`、`TaskUmbilicalProtocol`、`Runnable` 和 `TaskTrackerMXBean`**。

| 接口 | 作用 |
|---|---|
| **`MRConstants`** | **定义了一些常量** |
| **`TaskUmbilicalProtocol`** | 与 Task 通信的协议 |
| **`Runnable`** | **表示将以线程形式启动 TaskTracker** |
| **`TaskTrackerMXBean`** | **实现了一个 JMX MXBean，方便外界监控工具获取 TaskTracker 运行时信息** |

- **TaskTracker 是一个独立的服务，有一个对应的 main 函数启动它**：

```java
public static void main(String argv[]) throws Exception {
    ...
    JobConf conf = new JobConf();
    ...
    TaskTracker tt = new TaskTracker(conf);              // 创建 TaskTracker 对象
    MBeans.register("TaskTracker", "TaskTrackerInfo", tt); // 注册 MXBean
    tt.run();                                             // 启动 TaskTracker 线程
    ...
}
```

- **TaskTracker 在构造函数中初始化一些重要对象和线程**，**而在 `run` 方法中维护一个与 JobTracker 的通信链接，以周期性向 JobTracker 发送心跳并领取新任务**。

##### 7.2.1 重要变量初始化

```java
volatile boolean running = true;          // TaskTracker 是否正在运行
InterTrackerProtocol jobClient;           // RPC Client，用于和 JobTracker 通信
short heartbeatResponseId = -1;           // 心跳响应 ID
TaskTrackerStatus status = null;          // TaskTracker 状态信息
// 该节点上 Task Attempt ID 与 TIP 的对应关系
Map<TaskAttemptID, TaskInProgress> tasks = new HashMap<TaskAttemptID, TaskInProgress>();
// 该节点上正在运行的 Task Attempt ID 与 TIP 的对应关系
Map<TaskAttemptID, TaskInProgress> runningTasks = null;
// 该节点上正在运行的作业列表
Map<JobID, RunningJob> runningJobs = new TreeMap<JobID, RunningJob>();
boolean acceptNewTasks = true;            // 是否接受新任务，每次汇报心跳时要将该值告诉 JobTracker
private int maxMapSlots;                  // TaskTracker 上配置的 Map slot 数目
private int maxReduceSlots;               // TaskTracker 上配置的 Reduce slot 数目
private volatile int heartbeatInterval = HEARTBEAT_INTERVAL_MIN;  // 心跳间隔
```

> [!warning] 语料缺失标注
> 语料中 **7.2.1 之后直接跳到 7.2.3，"7.2.2" 小节缺失**（未见内容）。此处如实标注，不补写。

##### 7.2.3 连接 JobTracker

- **TaskTracker 服务初次启动后，会向 JobTracker 发送第一个心跳信息**，**经过 JobTracker 一系列安全检查，被添加到 Hadoop 集群，进而被分配各种任务**。

#### 7.3 心跳机制

##### 7.3.1 单次心跳发送

**`run` 方法中维护一个无限循环**，通过心跳发送状态信息和接收命令：

```java
public void run() {
    ...
    while (running && !shuttingDown && !denied) {
        ...
        while (running && !staleState && !shuttingDown && !denied) {
            ...
            State osState = offerService();
            ...
        }
    }
}

State offerService() throws Exception {
    ...
    while (running && !shuttingDown) {
        // 判断是否到达心跳发送时间
        ...
        // 发送心跳
        HeartbeatResponse heartbeatResponse = transmitHeartBeat(now);
        // 执行心跳响应 heartbeatResponse 中的各种命令
        ...
        markUnresponsiveTasks();   // 杀死一定时间内未汇报进度的任务
        killOverflowingTasks();    // 剩余磁盘空间小于 mapred.local.dir.minspacekill 时，寻找合适的任务杀死
        ...
    }
}
```

**单次心跳的 5 个步骤（原书流程图）**：

| 步骤 | 内容 | 失败/异常出口 |
|---|---|---|
| **步骤 1** | **判断是否到达心跳发送时间** | — |
| **步骤 2** | **如果 TaskTracker 刚启动，需要检查代码编译版本与 JobTracker 是否一致** | 不一致 → **返回 DENIED 状态** |
| **步骤 3** | **检查是否有磁盘损坏** | 有故障 → **返回 STALE 状态** |
| **步骤 4** | **发送心跳** | — |
| **步骤 5** | **接收并执行命令**：若收到 `ReinitTrackerAction` → 重新初始化；否则**执行其他命令 → 返回 normal 状态** | — |

###### 7.3.1.1 步骤 1：心跳间隔由两个因素共同决定

| 因素 | 说明 |
|---|---|
| **① 集群规模** | **JobTracker 能够根据当前集群规模（TaskTracker 数量）动态调整 TaskTracker 的心跳间隔**，**并将下一次心跳间隔放到 TaskTracker 的本次心跳应答中**（见 6.3.2.2） |
| **② 任务运行情况（带外心跳）** | **为提高任务的响应时间和资源利用率，TaskTracker 一旦发现存在某个任务完成或失败，就会缩短心跳时间**，以便把消息快速告诉 JobTracker 进而快速重新分配任务。**这种特殊的心跳称为"带外心跳"（out-of-band heartbeat）** |

**带外心跳的两个参数**：

| 参数 | 含义 | 默认 |
|---|---|---|
| **`mapreduce.tasktracker.outofband.heartbeat`** | **决定是否启用带外心跳机制** | **false** |
| **`mapreduce.tasktracker.outofband.heartbeat.damper`** | **心跳收缩因子** | **1000000** |

**启用后**：**如果某时刻有 X 个任务运行完成，则心跳间隔变为**：

$$\text{newInterval} = \frac{\text{heartbeatInterval}}{X \times \text{oobHeartbeatDamper} + 1}$$

其中 **`heartbeatInterval` 是从 JobTracker 端获取的心跳间隔**。

> [!warning] 易错点：默认值 1000000 意味着什么
> 收缩因子默认 1000000，即**只要有 1 个任务完成，心跳间隔就被压缩到原来的约百万分之一**（实际会被下限约束）。**这说明带外心跳默认是关闭的（`false`），而且一旦开启效果非常激进**，需要配合 damper 谨慎调整。

###### 7.3.1.2 步骤 2：代码编译版本检查

- **只有与 JobTracker 具有相同代码编译版本号的 TaskTracker 才能向 JobTracker 发送心跳**。
- **代码编译版本号由 4 部分组成：Hadoop 版本号、修订版本号、代码编译用户和校验和**。
- 示例：`1.0.0-dev from 451451 by dongxicheng source checksum e5353h5sdf3543`

| 片段 | 含义 |
|---|---|
| `1.0.0-dev` | **Hadoop 版本号** |
| `451451` | **修订版本号** |
| `dongxicheng` | **代码编译用户** |
| `e5353h5sdf3543` | **校验和** |

###### 7.3.1.3 步骤 3：磁盘损坏检查

- **MapReduce 计算过程中最重要的输出目录是参数 `mapred.local.dir` 指定的中间结果存放目录**（**通常由多个目录组成，每个目录对应一个磁盘块**）。
- **由于这些目录存放在本地磁盘且没有备份，一旦损坏或丢失后需要重新计算**。
- **TaskTracker 初始化时会检查 `mapred.local.dir` 指定的磁盘目录列表，并将正常目录保存下来**。之后 **TaskTracker 周期性（`mapred.disk.healthCheck.interval`，默认 60s）检查这些正常目录**，**如果发现出现故障的目录，则 TaskTracker 会重新对自己初始化**。

##### 7.3.2 状态发送

- **TaskTracker 通过心跳向 JobTracker 汇报的是当前节点运行时信息**，包括 **TaskTracker 基本信息、节点资源使用情况和各个任务状态**，**这些信息被封装到可序列化类 `TaskTrackerStatus` 中**。
- **每次发送包含的信息量可能不同**：**任务的计数器信息每 60s 才会发送一次**；**且只有当 `askForNewTask` 为 true 时，才会发送节点资源使用信息**。

```java
// 存在空闲 Map slot 或 Reduce slot，且磁盘剩余空间大于 mapred.local.dir.minspacekill
askForNewTask =
    ((status.countOccupiedMapSlots() < maxMapSlots ||
      status.countOccupiedReduceSlots() < maxReduceSlots) &&
     acceptNewTasks);
```

###### 7.3.2.1 TaskTrackerStatus 的基本信息

```java
String trackerName;             // TaskTracker 名称
String host;                    // 主机名
int httpPort;                   // 对外 Http 端口
int failures;                   // 上次失败任务总数
List<TaskStatus> taskReports;   // 当前 TaskTracker 上各个任务运行状态
volatile long lastSeen;         // 上次汇报心跳时间
private int maxMapTasks;        // map slot 总数，由 mapred.tasktracker.map.tasks.maximum 设定
private int maxReduceTasks;     // reduce slot 总数，由 mapred.tasktracker.reduce.tasks.maximum 设定
private TaskTrackerHealthStatus healthStatus;  // TaskTracker 健康状况
private ResourceStatus resStatus;              // TaskTracker 资源（内存、CPU 等）信息
```

###### 7.3.2.2 taskReports

- **保存当前 TaskTracker 上所有任务（实际为 Task Attempt）的运行状态**。

###### 7.3.2.3 healthStatus（节点健康状态）

```java
static class TaskTrackerHealthStatus implements Writable {
    private boolean isNodeHealthy;  // 节点是否健康
    private String healthReport;    // 如果节点不健康，则记录导致不健康的原因
    private long lastReport;        // 上次汇报健康状态的时间
    ...
}
```

- **`healthStatus` 是由 `NodeHealthCheckerService` 线程计算得到的**。
- **该线程允许管理员配置一个"检查脚本"以检查节点健康状况**。**如果脚本检测到该节点处于不健康状态，它需要在标准输出中打印一条以字符串 `"ERROR"` 开头的输出语句**。
- **`NodeHealthCheckerService` 线程周期性调用脚本检查其输出，发现 `"ERROR"` 则认为节点处于不健康状态，将其标注为 "unhealthy" 并通过心跳告诉 JobTracker，而 JobTracker 会将其加入黑名单，不再为其分配新任务**。
- **只要 TaskTracker 活着，该线程一直运行该脚本；一旦发现节点又变为 "healthy"，JobTracker 会立刻将其从黑名单中移除，从而又会为之分配任务**。

**引入该机制的好处**：

| 好处 | 说明 |
|---|---|
| **可作为节点负载的反馈** | 脚本可按负载动态决定节点是否"健康" |
| **人为暂时维护 TaskTracker** | **当发现 TaskTracker 节点出现故障，可以让脚本输出 ERROR 以停止接收任务，待维护完后，修改脚本输出以让 TaskTracker 继续接收新任务** |

**`NodeHealthCheckerService` 的 4 个可配置参数（在 `mapred-site.xml` 中配置）**：

| 参数 | 含义 |
|---|---|
| **`mapred.healthChecker.script.path`** | **检测脚本绝对路径**。**如果该值为空，不会启动 `NodeHealthCheckerService` 线程** |
| **`mapred.healthChecker.interval`** | **检测脚本调用频率（毫秒）** |
| **`mapred.healthChecker.script.timeout`** | **如果健康脚本在一定时间内没有响应，则 `NodeHealthCheckerService` 会将节点标注为 "unhealthy"** |
| **`mapred.healthChecker.script.args`** | **监控脚本的输入参数，如果有多个参数，用逗号隔开** |

**脚本实例（节点内存空闲量低于总内存 10% 时打印 "ERROR"）**：

```bash
#!/bin/bash
MEMORY_RATIO=0.1
freeMem=`grep MemFree /proc/meminfo | awk '{print $2}'`
totalMem=`grep MemTotal /proc/meminfo | awk '{print $2}'`
limitMem=`echo | awk '{print int("'$totalMem'"*"'$MEMORY_RATIO'")}'`
if [ $freeMem -lt $limitMem ]; then
    echo "ERROR, ..."
else
    echo "OK,.."
fi
```

> [!warning] 语料笔误标注
> 语料中脚本里写作 **`/proc/memoinfo`**（多了一个 o），应为 **`/proc/meminfo`**；另 `#!/bin/bash` 写作 `#! bin/bash`。此处按正确写法记。

###### 7.3.2.4 resStatus（资源使用情况）

- **保存当前 TaskTracker 资源（内存、CPU 等）使用情况**。
- **`resStatus` 是由可插拔组件 `ResourceCalculatorPlugin`（抽象类）获取的**。**当前只存在 Linux 版本的实现 `LinuxResourceCalculatorPlugin`，其他操作系统尚未实现** —— **这意味着只有在 Linux 下才可以获取资源使用信息**。
- **用户可以编写自己的 `ResourceCalculatorPlugin` 实现**，**只需通过参数 `mapreduce.tasktracker.resourcecalculatorplugin` 指定该类即可启用它**。
- **`LinuxResourceCalculatorPlugin` 通过读取 Linux 的 proc 虚拟文件系统中 `/proc` 目录下的 `meminfo`、`cpuinfo` 和 `stat` 三个文件**，获取节点上**内存、cpu 等资源的实时使用情况**。

##### 7.3.3 命令执行

**`HeartbeatResponse` 应答对象主要包括两方面内容**：

| 部分 | 说明 |
|---|---|
| **① `recoveredJobs`（作业集合）** | **它是上次关闭 JobTracker 时正在运行的作业集合，重启 JobTracker 后需恢复这些作业的运行状态**。**TaskTracker 收到该作业集合后，需重置这些作业对应的 Reduce Task 的 `FetchStatus` 信息，从而迫使 Reduce Task 重新从 Map Task 端拷贝数据** |
| **② 需要执行的命令列表** | 见下 |

```java
TaskTrackerAction[] actions = heartbeatResponse.getActions();
if (reinitTaskTracker(actions)) {   // 重新初始化
    return State.STALE;
}
if (actions != null) {
    for (TaskTrackerAction action : actions) {
        if (action instanceof LaunchTaskAction) {          // 启动新任务
            addToTaskQueue((LaunchTaskAction) action);
        } else if (action instanceof CommitTaskAction) {   // 提交任务
            CommitTaskAction commitAction = (CommitTaskAction) action;
            if (!commitResponses.contains(commitAction.getTaskID())) {
                commitResponses.add(commitAction.getTaskID());
            }
        } else {                                           // 杀死任务或作业
            tasksToCleanup.put(action);
        }
    }
}
```

> [!note] 三类命令的去向
> - `LaunchTaskAction` → **进入任务队列**（`addToTaskQueue`）
> - `CommitTaskAction` → **加入可提交列表 `commitResponses`**
> - 其他（Kill*）→ **进入 `tasksToCleanup` 待清理队列**

#### 7.4 TaskTracker 行为分析

> [!note] 本章讲法
> **JobTracker 可能在多种场景下下达同一个命令**（如杀死任务，可能是人为通过 shell 杀死，也可能由于任务超量使用内存由框架直接杀死等）。**下面对每个命令选择一个场景讲解执行全过程**。

##### 7.4.1 启动新任务

**TaskTracker 出现空闲资源后，会通过心跳从 JobTracker 端索取任务，并按以下步骤启动该任务**：

| 步骤 | 内容 |
|---|---|
| ① | **TaskTracker 出现空闲资源后，会通过心跳将资源使用情况汇报给 JobTracker** |
| ② | **JobTracker 收到信息后，调用调度器模块的 `assignTasks()` 函数为该 TaskTracker 分配任务** |
| ③ | **JobTracker 将新分配的任务封装成一个或多个 `LaunchTaskAction` 对象，添加到心跳应答中返回给 TaskTracker** |
| ④ | **TaskTracker 收到心跳后，解析 `LaunchTaskAction` 对象，并创建 JVM 启动任务** |
| ⑤ | **当 Counter 值或者进度发生变化时，任务通过 [[RPC]] 函数将最新 Counter 值和进度汇报给 TaskTracker** |
| ⑥ | **TaskTracker 通过心跳将任务的最新 Counter 值和进度汇报给 JobTracker** |

> [!note] 两级上报再记一次
> **Task →（RPC）→ TaskTracker →（心跳）→ JobTracker**。**JobTracker 永远不直接和 Task 说话**。

##### 7.4.2 提交任务

- **任务提交是指任务处理完数据后将数据从临时目录转移到最终目录的过程**。
- **注意：只有将输出结果直接写到 HDFS 上的任务才会经历该过程。有两种这样的任务：Reduce Task 和 map-only Task。**

**Hadoop 任务提交采用两阶段提交协议（two-phase commit protocol, 2PC）实现**：

| 概念 | 说明 |
|---|---|
| **协调者** | 分布式事务中**某一个代理被指定为协调者**，**只有协调者才有提交或撤销事务的决定权** |
| **参与者** | 所有其他代理称为参与者，**只负责在本地执行写操作，并向协调者提出撤销或提交子事务的意向** |
| **第一阶段（准备阶段）** | **各个参与者执行完自己的操作后，将状态变为"可以提交"，并向协调者发送"准备提交"请求** |
| **第二阶段（提交阶段）** | **协调者按一定原则决定是否允许参与者提交**：允许 → 发"确认提交"请求，参与者把"可以提交"改为"提交完成"并应答；不允许 → 发"提交失败"请求，参与者改为"提交失败"然后退出 |

**在 MapReduce 中：JobTracker 扮演协调者，各个 TaskTracker 是任务的参与者。6 步过程**：

| 步骤 | 内容 |
|---|---|
| ① | **Task Attempt 处理完最后一条记录后**（此时数据写在临时目录 **`${mapred.output.dir}/_temporary/_${taskid}`** 下），**运行状态由 `RUNNING` 变为 `COMMIT_PENDING`**，**并通过 RPC 将该状态和任务提交请求发送给 TaskTracker** |
| ② | **TaskTracker 收到后，立刻缩短心跳（带外心跳），以便快速通知 JobTracker** |
| ③ | **JobTracker 收到心跳后，检查它是否为某个 `TaskInProgress` 中第一个状态变为 `COMMIT_PENDING` 的 Task Attempt**；**如果是，批准它进行提交**（**即在心跳中加入 `CommitTaskAction` 命令**），以通知 TaskTracker 准许该任务提交最终结果 |
| ④ | **TaskTracker 收到 `CommitTaskAction` 后，将对应任务加入可提交任务列表 `commitResponses` 中** |
| ⑤ | **Task Attempt 通过 RPC 检测到自己位于列表 `commitResponses` 中后，进行结果提交，并告诉 TaskTracker 提交完成** |
| ⑥ | **TaskTracker 得知任务提交完成后，将任务运行状态由 `COMMIT_PENDING` 改为 `SUCCEEDED`**，**并在下次心跳将该任务状态汇报给 JobTracker** |

> [!note] 2PC 映射
> **上面第 ① 步对应 2PC 第一阶段，其他步骤对应第二阶段。**
> 关键点：**"第一个进入 COMMIT_PENDING 的 Attempt 才被批准"** —— 这正是推测执行下**两个 attempt 同时跑完时只让一个真正提交**的仲裁机制。

##### 7.4.3 杀死任务

**示例场景**：用户输入 `./hadoop job -kill -task <task-attempt-id>` 后，**JobClient 内部调用 RPC 函数 `KillTask` 杀死该 Task Attempt**。**6 步过程**：

| 步骤 | 内容 |
|---|---|
| ① | **JobTracker 收到来自 JobClient 的杀死任务请求后，将该任务添加到待杀死任务列表 `tasksToKill` 中** |
| ② | 之后某个时刻，**Task Attempt 所在的 TaskTracker 向 JobTracker 发送心跳**，**JobTracker 将该任务封装到 `KillTaskAction` 命令中，通过心跳应答发送给 TaskTracker** |
| ③ | **TaskTracker 收到该命令后，将该任务从作业列表 `runningJobs` 中清除，并将运行状态从 `RUNNING` 转换为 `KILLED_UNCLEAN`**，同时**通知 `directoryCleanupThread` 线程清理其工作目录、释放所占槽位**，**最终缩短心跳时间间隔**（带外心跳）以便迅速告诉 JobTracker |
| ④ | **JobTracker 收到 `KILLED_UNCLEAN` 的 Task Attempt 后，将其类型改为 `task-cleanup task`**（**这种任务的输入数据为空，但 ID 与被杀死 Task Attempt 的 ID 相同，其目的是清理被杀死 Task Attempt 已经写入 HDFS 的临时数据**），**并添加到待清理任务队列 `mapCleanupTasks` / `reduceCleanupTasks` 中**；**在接下来的某个 TaskTracker 的心跳中，JobTracker 将其封装到 `LaunchTaskAction` 中发送给 TaskTracker** |
| ⑤ | **TaskTracker 收到 `LaunchTaskAction` 后，启动 JVM 执行该任务**。由于该任务属于 **`task-cleanup task`，因此只需清理被杀死的 Task Attempt 已写入 HDFS 的临时数据（如果没有则直接跳过）**，之后**其运行状态变为 `SUCCEEDED`**，由 TaskTracker 通过下一次心跳告诉 JobTracker |
| ⑥ | **JobTracker 收到运行状态为 `SUCCEEDED` 的 Task Attempt 后，首先检查它是否位于 `tasksToKill` 中**；**如果是表明它已经被杀死，于是将其状态转换为 `KILLED`，同时修改相应的各个数据结构** |

> [!warning] 反直觉点：杀死任务没有确认信息
> **JobClient 向 JobTracker 发出 "kill task" 请求后，JobTracker 不会返回任何确认信息。**
> 原因：**杀死任务的过程比较复杂，要经历多个心跳时间，JobClient 需等待很长时间才可能知道任务是否被成功杀死**。
> 排障提示：**`hadoop job -kill` 返回后任务可能还在跑**，要看 UI（50030）确认。

##### 7.4.4 杀死作业

- **杀死作业是通过 JobTracker 向 TaskTracker 发送 `KillJobAction` 完成的**。例如：**任何一个作业成功运行完成后，JobTracker 会向各个 TaskTracker 广播 `KillJobAction` 以清空各个节点上该作业的工作目录**。

**`./hadoop job -kill <job-id>` 的 6 步过程**：

| 步骤 | 内容 |
|---|---|
| ① | **作业的 `JobInProgress` 对象将 `jobKilled` 变量设置为 true，并杀死该作业所有的 job-setup task、map task 和 reduce task（job-cleanup task 保留）** |
| ② | 此后假设 **TaskTracker1 第一个向 JobTracker 汇报心跳**，则 **JobTracker 将该作业的 job-cleanup task 封装成 `LaunchTaskAction` 命令**、**将该 TaskTracker 对应的已被杀任务封装成 `KillTaskAction` 命令**，并把这些命令添加到心跳应答中返回给 TaskTracker1 |
| ③ | **对于接下来发送心跳的 TaskTracker，JobTracker 将对应的被杀死任务封装成 `KillTaskAction` 命令**并添加到心跳应答返回 |
| ④ | **TaskTracker1 收到命令后执行相应操作**：若为 `KillTaskAction`，操作与"杀死任务"第 3 步类似，执行完后**将作业状态 `KILLED_UNCLEAN` 汇报给 JobTracker**；若为 `LaunchTaskAction`，**TaskTracker 创建 JVM 执行该任务，任务执行完成后其状态转化为 `SUCCEEDED`**，由 TaskTracker 通过心跳告诉 JobTracker |
| ⑤ | **其他 TaskTracker 收到 `KillTaskAction` 后，进行与第 4 步类似操作** |
| ⑥ | **JobTracker 收到心跳后**：若包含任务状态变为 `KILLED_UNCLEAN`，**由于任务所属作业已被杀死（`jobKilled=true`），则将任务由 `KILLED_UNCLEAN` 转化为 `KILLED` 状态**；若包含 **job-cleanup task 运行成功（状态为 `SUCCEEDED`），则向各个 TaskTracker 广播 `KillJobAction` 命令**，以清理作业的工作目录和相关的内存结构（比如 `runningJobs`） |

> [!note] 为什么 job-cleanup task 要"保留"
> ① 里杀掉了 setup/map/reduce 唯独**保留 job-cleanup task**，是为了让它**跑完做一次正式收尾**（清临时目录、置状态），JobTracker 再据此广播 `KillJobAction` 清理各节点。**顺序不能颠倒。**

#### 7.5 作业目录管理

- **Map Task 要将大量中间数据写入本地磁盘，而这些数据不进行备份，一旦丢失需要重新计算**。**为尽量提高这部分数据的可靠性和并发写性能，Hadoop 允许 TaskTracker 配置多个挂在不同磁盘的目录作为中间结果存放目录**。**对于任意一个作业，Hadoop 会在每个磁盘中创建相同的目录结构，然后采用轮询策略使用这些目录**。
- **TaskTracker 上的目录分为两种**：

| 类型 | 用途 | 参数 |
|---|---|---|
| **数据目录** | **存放执行任务所必须的数据（可执行程序或 jar 包、作业配置文件等）和运行过程中产生的临时数据** | **`mapred.local.dir`** |
| **日志目录** | **存放 TaskTracker 和 Task 运行时输出日志** | **`hadoop.log.dir`** |

##### 7.5.1 数据目录

**假设某个 TaskTracker 上通过 `mapred.local.dir` 配置了 N 个目录 `/mnt/disk0`、`/mnt/disk1`、…、`/mnt/diskN-1`，且这 N 个目录正好挂在了 N 个不同的磁盘。某时刻用户提交了一个 ID 为 `jobid1` 的作业，该作业包含 K 个任务**，则目录结构（原书图示）：

```text
                                /mnt
    |------------|-------------------|----------------|-------------------|
    |            |                                    |                  |
  /disk0       /disk1            ...              /disk2      ...    /diskN-1
                    |                                                     |
        /taskTracker/$user/jobcache                      /taskTracker/$user/jobcache
                    |                                                     |
                 /jobid1                                              /jobid1
    |----------------|-------------|                    |----------------|-------------|
    |                |             |                    |                |             |
 /taskid0   /taskid1 ...  /taskidK-1               /taskid0   /taskid1 ...  /taskidK-1
```

- **TaskTracker 在每个磁盘上为该作业创建了相同的目录结构，且采用轮询的方式使用这些目录**。
- 例：**对于任务 `taskid1`，它需要创建工作目录 `work` 和输出结构目录 `output`；为分摊写负载，TaskTracker 可能将 `work` 目录放到 `/mnt/disk1` 磁盘上，而将 `output` 目录放到 `/mnt/disk2` 磁盘上**。

> [!warning] 任务目录为什么不在作业运行中删除
> **考虑到 Reduce Task 可能运行失败，且每个 Reduce Task 要从所有 Map Task 中获取部分输入，因此所有任务目录不会在作业运行过程中被删除，而是确认作业运行完成后统一删除。**
> 后果：**长作业会持续占用本地磁盘**，这也是 `mapred.local.dir.minspacekill` 存在的意义。

##### 7.5.2 日志目录

###### 7.5.2.1 日志创建

- **不同于数据目录，Hadoop 只允许 TaskTracker 将日志目录存放在一个磁盘**。典型结构：

```text
                        $hadoop.log.dir
    |-----------------------------------------|--------------------------------|
<tasktracker-name>.log                     userlogs                  <tasktracker-name>.out
                                               |
                    |--------------------------|-------------|-----------------|
                <jobid>                      <jobid>       ...            <jobid>
                    |
        |-----------|-------------|------------|
    <attempt-id>  <attempt-id>            <attempt-id>
```

- **TaskTracker 包含两种日志**：

| 类型 | 内容 | 位置 |
|---|---|---|
| **系统日志** | **TaskTracker 服务内部打印的运行日志** | `<tasktracker-name>.log` 和 `<tasktracker-name>.out` |
| **用户日志** | 用户作业日志 | **`userlogs` 目录下，按不同作业不同任务分别建立子目录** |

- **如果 TaskTracker 上任务多、日志量大，则这种日志目录组织方式可能为 TaskTracker 带来瓶颈**。为此 **Hadoop 从 0.20.204.0 开始引入多磁盘日志目录组织方式**：**系统日志仍存放在 `$hadoop.log.dir` 下，但用户日志将采用轮询方式分布到 `mapred.local.dir` 指定的各个磁盘目录下**；**同时为了保持语义不变，TaskTracker 在 `hadoop.log.dir` 目录下创建指向这些目录的符号链接**。

###### 7.5.2.2 日志目录清理

**由 `UserLogManager` 实现，它包含两个非常重要的成员变量**：

| 成员 | 作用 | 相关参数 |
|---|---|---|
| **`taskLogsTruncater`** | **当任务运行完成后，TaskTracker 根据配置要求对各个日志进行剪裁，保证日志不会太大** | **`mapreduce.cluster.map.userlog.retain-size`**（Map 最大可保留日志文件大小）<br>**`mapreduce.cluster.reduce.userlog.retain-size`**（Reduce 最大可保留日志文件大小） |
| **`userLogCleaner`** | **由于 TaskTracker 将所有作业的运行日志保存到本地磁盘，随着时间积累日志必将越来越多。为避免日志占用大量磁盘空间，TaskTracker 通过 `userLogCleaner` 线程实现日志文件清理** | **`mapred.userlog.retain.hours`（默认 24 小时）**，**超出则永久从磁盘清除** |

#### 7.6 启动新任务

- **TaskTracker 最重要的任务之一是启动 JobTracker 分配给它的新任务并周期性汇报它们的运行状态**。
- **一个任务的启动过程大致两个步骤：作业本地化和启动任务（包括任务本地化和运行任务）**。

##### 7.6.1 任务启动过程分析

###### 7.6.1.1 作业本地化

- **本地化是指在 TaskTracker 上为作业和任务构造一个运行环境**，包括**创建作业和任务的工作目录、（从 HDFS）下载运行任务相关的文件（如 jar 包、字典文件等）、设置环境变量**等。**可以分为作业本地化和任务本地化**。
- **在同一个 TaskTracker 上，由作业的第一个任务完成该作业的本地化工作，后续任务只需进行任务本地化**。
- **由于用户应用程序相关文件（比如 jar 包等）可能很大，使得任务需要较长时间从 HDFS 下载这些数据；如果 TaskTracker 串行启动各个任务，势必延长任务启动时间。因此 TaskTracker 使用多线程启动任务，即为每个任务单独启动一个线程**。

```java
void startNewTask(final TaskInProgress tip) throws InterruptedException {
    Thread launchThread = new Thread(new Runnable() {
        public void run() {
            ...
            RunningJob rjob = localizeJob(tip);
            tip.getTask().setJobFile(rjob.getLocalizedJobConf().toString());
            launchTaskForJob(tip, new JobConf(rjob.getJobConf()), rjob);
            ...
        }
    });
}
```

**加锁的演进（重要设计细节）**：

- **朴素做法**的问题：

```java
RunningJob rJob;
...
synchronized(rJob) {
    init(rJob);   // 作业本地化，如果作业很大，导致 rJob 锁长时间不释放
}
```
**如果一直占用锁，会导致其他需要该锁的线程或函数等待。**

- **TaskTracker 的做法**：**为每个正在运行的作业维护两个变量 `localizing` 和 `localized`**，分别表示**正在进行作业本地化**和**已经完成作业本地化**。**通过对这两个变量的控制可避免作业本地化时对 `RunningJob` 对象加锁，且能够保证只有作业的第一个任务进行作业本地化**：

```java
synchronized (rJob) {
    if (!rJob.localized) {           // 该作业尚未完成作业本地化
        while (rJob.localizing) {    // 另外一个任务正在进行作业本地化
            rJob.wait();             // 等待作业本地化结束
        }
        // 释放 rJob 锁
        if (!rJob.localized) {       // 没有任务进行作业本地化
            rjob.localizing = true;
        }
    }
}
if (!rjob.localized) {               // 运行至此，说明当前没有任务进行作业本地化
    initializeJob();                 // 进行作业本地化
}
```

**`<localizing, localized>` 两个变量的取值变化过程**：

$$\langle false,\ false \rangle \longrightarrow \langle true,\ false \rangle \longrightarrow \langle true,\ true \rangle$$

**作业本地化的具体步骤**：

**步骤 1：将凭据文件 `jobToken` 和作业描述文件 `job.xml` 下载到 TaskTracker 私有文件目录中**

- TaskTracker 私有文件目录是 **`${mapred.local.dir}/ttprivate`**。
- **不同用户的文件放到不同子目录下**，比如用户 `$user` 提交的作业 `$jobid` 对应文件放在 **`${mapred.local.dir}/ttprivate/taskTracker/$user/jobcache/$jobid`** 目录下。
- **此外，在任务运行过程中，任务启动脚本 `taskjvm.sh` 也存放在该目录下**。

**步骤 2：将其他初始化工作交给 `TaskController.initializeJob` 函数处理**

- **`TaskController` 类主要用于控制任务的初始化、终结和清理等工作，当前默认实现是 `DefaultTaskController`**。
- `TaskController.initializeJob` 的主要工作是**创建作业相关目录和文件**，最终生成的目录结构：

| # | 目录 | 用途 |
|---|---|---|
| 1 | **`${mapred.local.dir}/taskTracker/distcache/`** | **TaskTracker 上的 public 级别分布式缓存，该 TaskTracker 上所有用户的所有作业共享该缓存中文件** |
| 2 | **`${mapred.local.dir}/taskTracker/$user/distcache/`** | **TaskTracker 上的 private 级别缓存，用户 `$user` 的所有作业共享该缓存中的文件** |
| 3 | **`${mapred.local.dir}/taskTracker/$user/jobcache/$jobid/`** | **用户 `$user` 提交的作业 `$jobid` 对应的目录** |
| 4 | **`${mapred.local.dir}/taskTracker/$user/jobcache/$jobid/work/`** | **作业共享目录**，可作为任务的**数据暂存目录或共享目录**；**可通过 `System.getProperty("job.local.dir")` 获取，或通过 `JobConf.getJobLocalDir()` 函数获取** |
| 5 | **`${mapred.local.dir}/taskTracker/$user/jobcache/$jobid/jars/`** | **存放作业 jar 文件和展开后的 jar 文件**。**程序相关的 jar 文件被统一命名成 `job.jar`，并分发到各个节点上，且在任务运行之前由 Hadoop 自动展开该文件** |
| 6 | **`${mapred.local.dir}/taskTracker/$user/jobcache/$jobid/job.xml`** | **存放作业相关配置属性** |
| 7 | **`${mapred.local.dir}/taskTracker/$user/jobcache/$jobid/job-acls.xml`** | **保存作业访问控制权限** |
| 8 | **`${mapred.log.dir}/userlogs/$jobid/`** | **作业日志存放目录** |

> [!warning] 语料笔误标注
> 语料第 7 条写作 **`joc-acls.xml`**，应为 **`job-acls.xml`**。

###### 7.6.1.2 启动任务

| 要点 | 说明 |
|---|---|
| **①** | **TaskTracker 为各个任务独立启动 JVM** —— **JVM 相当于包含一定资源量的容器，每个任务可在该容器中使用其资源运行** |
| **②** | **根据任务类型不同，TaskTracker 调用不同的 `TaskRunner` 启动任务**：**Map Task → `MapTaskRunner`，Reduce Task → `ReduceTaskRunner`**；**但任务启动最终是由 `TaskRunner.run()` 方法完成** |
| **③** | **`TaskRunner.run()` 首先准备启动任务需要的各种信息**（**启动命令、启动参数、环境变量、标准输出流、标准错误输出流**等），**然后交给 `JvmManager` 对象启动一个 JVM** |

**`JvmManager` 的规定**：

- **负责管理 TaskTracker 上正在使用的 JVM**，包括**启动、停止、杀死 JVM** 等。
- **使用 `mapJvmManager` 和 `reduceJvmManager` 单独管理两种类型任务对应的 JVM**。
- 三条约束：
  1. **每个 TaskTracker 上同时启动的 Map task 和 Reduce task 数目不能超过 Map slot 和 Reduce slot 数目**。
  2. **每个 JVM 只能同时运行一个任务**。
  3. **每个 JVM 可重复使用以减少启动开销**（**重复次数可通过参数 `mapred.job.reuse.jvm.num.tasks` 指定**），**但某个 JVM 只限于一个作业的同类型任务使用** —— **这一点可从 JVM ID 中看出**：**它是某个作业 ID（将其 ID 标识字符串 "job" 变为 "jvm"）、任务类型和一个随机整型拼接而成**，例如 **`jvm_201209032342_0010_m_482270532`**。

**JVM 启动的 3 步决策**：

| 步骤 | 条件 / 动作 |
|---|---|
| **步骤 1** | **如果已启动 JVM 数目低于上限数目（Map slot 或 Reduce slot 数目），则直接启动 JVM**；否则进入步骤 2 |
| **步骤 2** | **查找当前 TaskTracker 所有已启动的 JVM，找出同时满足以下条件的 JVM**：① **当前状态为空闲**；② **复用次数未超过上限**；③ **与将要启动的任务属于同一个作业（通过 JVM ID 可获取作业 ID）**。**如果找到则可继续复用而无需新启动 JVM**；否则进入步骤 3 |
| **步骤 3** | **查找所有已启动的 JVM，如果满足以下两个条件之一，则直接将该 JVM 杀死，并启动一个新 JVM**：① **复用次数已达到上限数目且与新任务同属于一个作业**；② **当前处于空闲状态但与新任务不属于同一作业** |

**真正启动 JVM**：**由 `JvmRunner` 线程完成，它进一步调用 `TaskController` 中的 `launchTask` 方法**。在 `DefaultTaskController` 实现中，**该方法首先在本地磁盘创建任务工作目录，接着将任务启动命令写到 Shell 脚本 `taskjvm.sh`，并直接使用以下命令运行该脚本启动任务**：

```bash
bash -c taskjvm.sh
# 设置一些环境变量
export ...
# setsid 启动一个后台进程
exec setsid '.../jre/bin/java' \
  '-Dhadoop.log.dir=....' \
  ... \
  'org.apache.hadoop.mapred.Child' '127.0.0.1' '4456' \
  'attempt_2024242321_0002_m_00000_0' '/home...'
```

> [!note] 最终入口类
> **该脚本最终通过 `org.apache.hadoop.mapred.Child` 类运行任务**：
> ```
> org.apache.hadoop.mapred.Child <host> <port> <task-attempt-id> <log-location> <jvm-id>
> ```
> 参数分别表示 **TaskTracker 的 IP、端口、Task Attempt ID、日志位置和 JVM ID**。

**`Child` 类核心代码框架**：

```java
public static void main(String[] args) throws Throwable {
    // 创建 RPC Client，启动日志同步线程
    ...
    while (true) {                              // 不断询问 TaskTracker，以获取新任务
        JvmTask myTask = umbilical.getTask(context);   // 获取新任务
        if (myTask.shouldDie()) {               // JVM 所属作业不存在或被杀死
            break;
        } else {
            if (myTask.getTask() == null) {     // 暂时没有新任务
                // 等待一段时间继续询问 TaskTracker
                ...
                continue;
            }
        }
        // 有新任务，进行任务本地化
        ...
        taskFinal.run(job, umbilical);          // 启动该任务
        ...
        // 如果 JVM 复用次数达到上限数目，则直接退出
        if (numTasksToExecute > 0 && ++numTasksExecuted == numTasksToExecute) {
            break;
        }
    }
}
```

**任务本地化涉及的内容**：

1. **将任务相关的一些配置参数添加到作业 `JobConf` 中，形成任务自己的配置 `JobConf`，并采用轮询的方式选择一个目录存放对应的任务对象配置文件**。**任务的 `JobConf` 是由作业的 `JobConf` 与任务特定参数组成**。
2. **在工作目录中建立指向分布式缓存中所有数据文件的链接，以便能够直接使用这些文件**。

**最终形成的目录**：

| 路径 | 用途 |
|---|---|
| **`${mapred.local.dir}/taskTracker/$user/jobcache/$jobid/$taskid`** | **作业 `$jobid` 中的任务 `$taskid` 对应的目录** |
| **`../job.xml`** | **任务本地化后产生的与该任务对应的配置文件** |
| **`../split.info`** | **任务的 **InputSplit** 元数据信息** |
| **`../output`** | **存放中间输出的文件目录**，比如 **Map Task 中间输出结果** |
| **`../work`** | **任务的工作目录** |
| **`../work/tmp`** | **任务的临时目录**。用户可通过参数 **`mapred.child.tmp`** 设置 Map Task 和 Reduce Task 的临时目录，**默认值是 `./tmp`**。**如果该值不是绝对路径，则它是相对于工作目录的相对路径** |

> [!warning] 语料笔误标注
> 语料中 `ReudceTaskRunner` 应为 `ReduceTaskRunner`；`JvmManger` / `reduceJvmManger` 应为 `JvmManager` / `reduceJvmManager`；`Runanble` 应为 `Runnable`；`TaskTtracker` 应为 `TaskTracker`；`/mnt/dist1`、`/mnt/distN-1` 应为 `/mnt/disk1`、`/mnt/diskN-1`；`isNodeHealthy` 注释中"节点是否健健"应为"节点是否健康"。

##### 7.6.2 资源隔离机制

- **资源隔离是指为不同任务提供可独立使用的计算资源以避免它们互相干扰**。
- **Hadoop 为各个任务启动独立 JVM 以达到该目的**。**然而，由于用户应用程序可能创建其他子进程**（如 **Hadoop Pipes 编写的 MapReduce 应用程序中每个任务至少由 Java 进程和 C++ 进程两个进程组成**），**这难以通过创建单独 JVM 达到资源隔离效果**。
- **因此，为避免这个不足，在 Linux 环境（其他环境不支持）中，Hadoop 在各个 TaskTracker 上启动一个 `TaskMemoryManagerThread` 线程以监控各个任务内存使用情况，一旦发现某个任务使用量超过内存（阈值），则直接将其杀死**。

###### 7.6.2.1 MapReduce 作业配置参数

**分两类**：

| 类别 | 参数 | 含义 |
|---|---|---|
| **用户配置参数** | **`mapred.job.{map\|reduce}.memory.mb`** | **作业的 Map Task 或 Reduce Task 最多使用的内存量（MB）** |
| **管理员配置参数** | **`mapred.cluster.{map\|reduce}.memory.mb`** | **用户可设置的 Map Task 或 Reduce Task 最多使用内存量的上限值** |

> [!warning] 语料笔误 & 与第 5 章的命名差异（两处，如实标注）
> 1. **语料本章写作 `mapred.job.{map|reduce}.memory.job`** 和 **`mapred.cluster.{map|reduce}.memory.job`**，**后缀 `.job` 应为 `.mb`**（内存单位 MB）。
> 2. **第 5 章 6.2.4/5.2.4 处给出的参数名是 `mapred.job.map.memory.mb` / `mapred.job.reduce.memory.mb` 与 `mapred.cluster.max.map.memory.mb` / `mapred.cluster.max.reduce.memory.mb`**（管理员侧多一个 `max`）。**两处写法不一致**，这里保留第 5 章的完整写法作为主参考，并注明本章的简写形式。

###### 7.6.2.2 MapReduce 作业内存监控

**`TaskMemoryManagerThread` 线程每隔一段时间**（由 **`mapred.tasktracker.taskmemorymanager.monitoring-interval`** 指定，**默认 5s**）**扫描正在运行的任务**，并按以下步骤检查它们使用的内存量是否超过上限值：

| 步骤 | 内容 |
|---|---|
| **步骤 1** | **构造进程树**：**通过 `/proc` 目录下的文件，TaskTracker 通过读取 `/proc/<pid>/stat` 文件构造以该任务进程为根的进程树** |
| **步骤 2** | **判断单个任务内存使用量是否超过内存量最大值** |
| **步骤 3** | **判断任务总内存使用量是否超过总可用内存量** |

> [!note] 为什么要"构造进程树"
> 因为 **Pipes / Streaming 类任务会 fork 子进程**。**只看 JVM 进程的 RSS 会漏算子进程内存**，所以要以任务进程为根**遍历整棵进程树**求和 —— 这正是"启动独立 JVM"不足以做资源隔离的原因。

> [!question] 第 7 章自测
> 1. TaskTracker 对上、对下各用什么协议？各扮演 RPC 的什么角色？
> 2. `TaskTracker` 类实现了哪 4 个接口？
> 3. 单次心跳的 5 个步骤是什么？`DENIED` 与 `STALE` 分别在什么情况下返回？
> 4. 带外心跳的两个参数与收缩公式？默认是否启用？
> 5. `healthStatus` 由哪个线程计算？健康脚本怎么判定"不健康"（输出什么）？4 个配置参数是什么？
> 6. 三类 `TaskTrackerAction` 在 TaskTracker 侧分别被放到哪里？
> 7. 任务提交的 2PC 六步是什么？谁扮演协调者？
> 8. 杀死任务的 6 步？为什么 JobClient 拿不到确认？
> 9. 杀死作业时为什么唯独保留 job-cleanup task？
> 10. 数据目录与日志目录分别由哪个参数指定？日志保留多久？
> 11. 作业本地化时 `<localizing, localized>` 如何变化？为什么要这样设计？
> 12. `JvmManager` 的三条约束与"启动 JVM 的 3 步决策"？JVM ID 的构成？
> 13. `Child` 类的 main 参数有哪些？内存监控线程默认多久扫一次？为什么要用进程树？

### 第 8 章 Task 运行过程分析

> [!tip] 本章定位
> 全书的"最后一公里"：**一个 Task 到底怎么把数据跑完**。
> 主线：**通用数据结构与算法（8.2：IFile、排序、Reporter）→ MapTask 五阶段（8.3）→ ReduceTask 五阶段（8.4）→ 优化（8.5）**。
> 本章是 **Shuffle** 的正主：**第 2 章只给了"Shuffle → Sort → Reduce"三段划分，本章把它拆到线程和缓冲区级别。**

#### 8.1 Task 运行过程概述

| 要点 | 说明 |
|---|---|
| **基本分工** | 一个应用被划分成 **Map 和 Reduce 两个计算阶段**，分别由**一个或多个 Map Task 或 Reduce Task** 组成。**每个 Map Task 处理输入数据集合中的一片数据（**InputSplit**），并将产生的若干数据片段写到本地磁盘上**；**Reduce Task 则从每个 Map Task 上远程拷贝相应的数据片段，经过分组聚集和规约后，将结果写到 HDFS 上作为最终结果** |
| **数据模型：pull** | **Map Task 与 Reduce Task 之间的数据采用了 pull 模型**。**为了能够容错，Map Task 将中间计算结果存放到本地磁盘上，而 Reduce Task 则通过 HTTP 请求从各个 Map Task 端拖取（pull）相应的输入数据** |
| **并发支撑** | **为了更好地支持大量 Reduce Task 并发从 Map Task 端拷贝数据，Hadoop 采用了 Jetty 作为 Http Server 处理并发数据请求** |

> [!warning] 为什么是 pull 而不是 push
> **push（map 主动推给 reduce）在失败时无法重放** —— reduce 挂了，map 已经推完的数据找不回来。
> **pull 的基础是"map 输出落本地磁盘"**：只要 map 输出还在（或在 map 重跑后重新生成），reduce 随时可以再来拉一次。**这是 pull 模型与 6.5.2"map 输出无副本所以要重跑"同一枚硬币的两面。**

#### 8.2 基本数据结构和算法

三个基础构件：

| 构件 | 为什么需要 |
|---|---|
| **① IFile** | **考虑到 Map Task 的输出文件需要写到磁盘上并被 Reduce Task 远程拷贝，为尽可能减少数据量以避免不必要的磁盘和网络开销，Hadoop 内部实现了支持压缩的数据存储格式 IFile** |
| **② 排序** | **Reduce Task 需要把从各个 Map Task 端拷贝来的数据按照 key 进行分组后才能交给 `reduce()` 函数**。**若完全由 Reduce Task 进行全局排序会产生性能瓶颈，因此 Hadoop 采用分布式排序策略：先由各个 Map Task 对输出数据进行一次局部排序，然后由 Reduce Task 进行一次全局排序** |
| **③ Reporter** | **在任务运行过程中，为了能让 JobTracker 获取任务执行进度，各个任务创建一个 `Reporter` 线程汇报进度**。**只要任务处理一条数据，该线程通过 [[RPC]] 告知 TaskTracker，并由 TaskTracker 通过心跳进一步告诉 JobTracker** |

##### 8.2.1 IFile 存储格式

- **IFile 是一种支持行压缩的存储格式**。**通常 Map Task 中间输出结果和 Reduce Task 远程拷贝结果被存放在 IFile 格式的磁盘文件或内存文件中**。
- **为尽可能减少 Map Task 写入磁盘数据量和跨网络传输数据量，IFile 支持按行压缩数据记录**。**当前 Hadoop 提供了 Zlib（默认压缩方式）、BZip2 等压缩算法**。

**启用压缩需配置两个选项**：

| 参数 | 含义 | 默认 |
|---|---|---|
| **`mapred.compress.map.output`** | **是否支持中间输出结果压缩** | **false**（见下方矛盾标注） |
| **`mapred.map.output.compression.codec`** | **压缩器**（默认基于 Zlib 算法的压缩器 **`DefaultCodec`**） | — |

- **任何一个压缩器需实现 `CompressionCodec` 接口以提供压缩输出流和解压输入流**。
- **一旦启用了压缩机制，Hadoop 会为每条记录的 key 和 value 值进行压缩**。

**文件格式（很简单）**：**整个文件顺次保存数据记录，每条数据记录格式为**：

```text
<key-len, value-len, key, value>
```

- **由于 Map Task 会按照 Key 值对输出数据进行排序，因此 IFile 通常保存的是有序数据集**。

**读写类结构（原书类图）**：

```text
                            IFile
                    ↓---------|---------↓
                    ↓                   ↓
IFileOutputStream <── IFile.Writer    IFile.Reader ──> IFileInputStream
                                                          ↑
                                                          ↑
                                                IFile.InMemoryReader
```

| 类 | 作用 |
|---|---|
| **`IFile.Writer`** | **Map Task 生成 IFile** |
| **`IFile.Reader`** | **Reduce Task 读取一个 IFile** |
| **`IFile.InMemoryReader`** | **对于内存中的数据读取** |
| **`IFileOutputStream` / `IFileInputStream`** | **为保证数据一致性，分别为 Writer 和 Reader 提供的支持 CRC32 校验的类** |

##### 8.2.2 排序

> [!note] 排序是强制的
> **排序是 MapReduce 框架中最重要的操作之一。Map Task 和 Reduce Task 均会对数据（按照 key）进行排序。**
> **该操作属于 Hadoop 默认行为，任何应用程序的数据均会被排序，而不管逻辑上是否需要。**（这正是 8.5.2 要优化的"强制排序"痛点。）

| Task | 排序行为 |
|---|---|
| **Map Task** | **将处理结果暂时放到一个缓冲区；当缓冲区使用率达到一定阈值后，再对缓冲区数据进行一次排序，并将这些有序文件数据以 IFile 文件形式写到磁盘上；而当数据处理完毕后，它会对磁盘上所有文件进行一次合并，以将这些文件合并成一个大的有序文件** |
| **Reduce Task** | **从每个 Map Task 上远程拷贝相应的数据文件：如果文件大小超过一定阈值则放到磁盘上，否则放到内存中**。**如果磁盘上文件数目达到一定阈值，则进行一次合并生成一个更大文件**；**如果内存中文件大小或数目超过一定阈值，则进行一次合并将数据写到磁盘上**。**当所有数据拷贝完毕后，Reduce Task 统一对内存和磁盘上的所有数据进行一次合并** |

- **在 MapReduce 运行中，缓冲区排序使用了 Hadoop 自己的快速排序算法，而 IFile 文件合并则使用了基于堆实现的优先队列。**

###### 8.2.2.1 Hadoop 的快速排序优化（4 点）

| 优化 | 做法 |
|---|---|
| **① 枢轴选择** | **枢轴选择的好坏直接影响快速排序性能，最坏情况是划分过程中始终产生两个极端不对称的子序列（一个长度为 1，另一个为 n-1），此时复杂度增加为 $O(N^2)$**。**为减少划分严重不对称的可能性，Hadoop 将序列的首尾和中间元素中的中位数作为枢轴** |
| **② 子序列划分方法** | **使用两个索引 i 和 j 分别从左右两端扫描序列**，**让索引 i 扫描到大于等于枢轴的元素停止，索引 j 扫描到小于等于枢轴的元素停止，然后交换两个元素，重复直到两个索引相遇** |
| **③ 相同元素的优化** | **在每次划分子序列时，将与枢轴相同的元素集中存放到中间位置，让它们不再参与后续的递归处理** —— **即将序列分成三部分：小于枢轴、等于枢轴和大于枢轴** |
| **④ 减少递归次数** | **当子序列元素数目小于 13 时，直接使用插入排序算法，不再继续递归** |

##### 8.2.3 Reporter

- **`TaskReporter` 实现了 `Reporter` 接口，以线程形式启动**。
- **`TaskReporter` 汇报的信息包含两部分：任务执行进度和任务计数器值**。

###### 8.2.3.1 任务执行进度

- **任务执行进度信息被封装到类 `Progress` 中，且每个 `Progress` 实例以树的形式存在**。
- **Hadoop 采用简单的线性模型计算每个阶段的进度值**：**如果一个大阶段可以被分解成若干子阶段，则可将大阶段看作一棵树的父节点，子阶段可看作父节点对应的子节点，且大阶段的进度值可被均摊到各个子阶段中**；**如果一个阶段不可再分解，则该阶段进度值可表示成已读取数据量占总数据量的比例**。

| Task | 进度模型 |
|---|---|
| **Map Task** | **作为一个大阶段不可再分解**，**直接将已读取数据量占总数据量的比例作为任务当前执行进度值** |
| **Reduce Task** | **分为三个阶段：Shuffle、Sort 和 Reduce，每个阶段占总进度 1/3**。**Shuffle 阶段，Reduce Task 需从 M（M 为 Map Task 数目）个 Map Task 上读取一片数据，因此可被分解成 M 个阶段，每个阶段占 Shuffle 进度的 1/M** |

```text
                          root
        ↓---------------↓----------------------↓
        ↓1/3            ↓1/3                   ↓1/3
     Shuffle            Sort                  Reduce
  ↓-----------↓------------------↓
  ↓1/M        ↓1/M              ↓1/M
copy-map0  copy-map1   ...   copy-mapM
```

> [!note] 与 6.6.1 的进度公式对照
> 第 6 章给出 Reduce 进度公式 $\text{progress} = \frac{1}{3}(K + M/N)$，其中 $K=0,1,2$ 对应 Shuffle/Sort/Reduce。**本章解释了这个公式的来源 —— 就是上面这棵进度树。**

**`TaskReporter` 线程并不是定时汇报，而是仅当发现以下两种情况之一才汇报**：

1. **任务执行进度发生变化**；
2. **任务的某个计数器值发生变化**。

- **在某个时间间隔里，如果任务的执行进度和计数器值均未发生变化，则 Task 只会简单通过调用 RPC 函数 `ping` 探测 TaskTracker 是否活着**（呼应 4.4.4）。
- **在一定时间内，如果某个任务的执行进度和计数器值均未发生变化，则 TaskTracker 认为它处于悬挂状态，直接将其杀掉。**

**防止"某条记录处理时间过长导致被杀"的两种方法**：

| 方法 | 做法 |
|---|---|
| ① | **每隔一段时间调用一次 `TaskReporter().progress()` 函数**，以告诉 TaskTracker 自己仍然活着 |
| ② | **增大任务超时参数 `mapred.task.timeout`（默认是 10min）对应的值** |

###### 8.2.3.2 任务计数器

- **任务计数器（Counter）是 Hadoop 提供的、用户可用于跟踪任务运行进度的全局计数功能**。**任务计数器由两部分组成：`<name, value>`**，其中 **name 表示计数器名称，value 表示计数器值（long 类型）**。
- **计数器通常以组为单位管理，一个计数器属于一个计数器组（`CounterGroup`）**；**Hadoop 规定一个作业最多包含 120 个计数器**（**`mapred.job.counter.limits`**）**、50 个计数器组**。
- **对于同一个作业而言，所有任务包含的计数（器）相同**。**每个任务更新自己的计数器值，然后汇报给 TaskTracker，并由 TaskTracker 通过心跳汇报给 JobTracker，最后由 JobTracker 以作业为单位对所有计数器进行累加**。
- **作业的计数器分为两类：MapReduce 内置计数器和用户自定义计数器**。

**MapReduce 内置计数器（3 个计数器组）**：

| 计数器组 | 计数器名 | 含义 | 计数器更新者 |
|---|---|---|---|
| **File Input Format Counters** | `Bytes Read` | **从文件系统中读入数据量** | `TrackedRecordReader` |
| **File Output Format Counters** | `Bytes Written` | **写入文件系统的数据量（B）** | `OldTrackingRecordWriter` / `NewTrackingRecordWriter` |
| **Map-Reduce Framework** | `Map input bytes` | **MapTask 输入数据量** | — |
| | `Map output records` | **MapTask（输出）记录数** | — |
| | `Map output bytes` | **MapTask 输出数据量** | — |
| | `Map output materialized bytes` | **MapTask 输出（落地）数据量** | — |
| | `Map skipped records` | **MapTask 跳过坏记录条数** | — |
| | `Combine input records` | **Combiner 输入记录数** | — |
| | `Combine output records` | **Combiner 输出记录数** | — |
| | `Reduce input groups` | **Reduce Task 输入分组数目** | — |

> [!warning] 语料笔误标注
> 表格中 `Map output records` 的含义在语料中写作"**MapTask 输入记录数**"，与名称（output）不符，应为"**MapTask 输出记录数**"。
> 另：`Map input records` 在枚举示例（`MAP_INPUT_RECORDS.name = Map input records`）中出现，但上面的计数器表未列出该项，语料此处不完整，如实标注。

**用户自定义计数器（Java 两种方式）**：

| 方式 | 说明 |
|---|---|
| **① 枚举类型** | **计数器默认名称是枚举类型的 java 完全限定名，使得计数器名称可读性太差**。**Hadoop 提供了基于资源捆绑修改计数器显示名称的方法**：**以 Java 枚举类型为名称创建一个属性文件**，其中 **`CounterGroupName`** 属性用于设定整个组的显示名称，**枚举类型中每个字段均有一个属性与之对应，属性名称为"字段类型.name"，属性值即为该计数器的显示名称** |
| **② 字符串类型** | **用户可以直接在计数器 API 中指定计数器组、计数器名和计数器值** |

**属性文件示例**（`Task_Counter.properties`，与 `Task` 类同目录）：

```properties
CounterGroupName=          Map-Reduce Framework
MAP_INPUT_RECORDS.name=    Map input records
MAP_INPUT_BYTES.name=      Map input bytes
...
```

**计数器 API**：

```java
public abstract void incrCounter(Enum<?> key, long amount);
public abstract void incrCounter(String group, String counter, long amount);
```

#### 8.3 Map Task 内部实现

**Map Task 分为 4 种**：**`Job-setup Task`、`Job-cleanup Task`、`Task-cleanup Task` 和 `Map Task`**。

| 类型 | 说明 |
|---|---|
| **Job-setup Task** | **作业运行时启动的第一个任务**，主要进行**作业初始化**工作，比如**创建临时输出目录** |
| **Job-cleanup Task** | **作业运行时启动的最后一个任务**，主要进行**收尾**工作，比如**删除临时输出目录** |
| **Task-cleanup Task** | **任务失败或被杀死后，用于清理已写入临时目录中数据的任务** |
| **Map Task** | **用于处理数据** |

##### 8.3.1 Map Task 整体流程

**整体计算流程共 5 个阶段**（原书数据流图：`InputSplit(HDFS) → Read → Map → Partition/Collect → Memory Buffer → Sort/[Combine]/[Compress] → temp file → merge → file`）：

| 阶段 | 说明 |
|---|---|
| **① Read** | **Map Task 通过用户编写的 `RecordReader`，从输入 InputSplit 中解析出一个个 key/value** |
| **② Map** | **将解析出的 key/value 交给用户编写的 `map()` 函数处理，并产生一系列新的 key/value** |
| **③ Collect** | **用户在 `map()` 中处理完数据后一般调用 `OutputCollector.collect()` 输出结果**。**在该函数内部，它会将生成的 key/value 分片（通过调用 `Partitioner`），并写入一个环形内存缓冲区** |
| **④ Spill** | **即"溢写"**。**当环形缓冲区满后，MapReduce 会将数据写到本地磁盘上，生成一个临时文件**。**写入本地磁盘之前，先要对数据进行一次本地排序，并在必要时对数据进行合并、压缩等操作** |
| **⑤ Combine（文件合并）** | **当所有数据处理完成后，Map Task 对所有临时文件进行一次合并，以确保最终只会生成一个数据文件** |

> [!warning] 易错点：这里的 Combine 有两个含义
> - 8.3.4 的 **"Combine 阶段" 指的是"合并多个 spill 文件成一个大文件"**（merge）。
> - 而 `mapred-site.xml` 里的 **`Combiner`（用户设置的 `job.setCombinerClass`）指的是 map 端的局部规约**。
> **两者名字相同但完全是两件事**，别混。

- **MapReduce 框架提供 2 套 API，默认情况采用旧 API，用户可通过设置参数 `mapred.mapper.new-api` 为 true 启用新 API**。**新 API 在封装性和扩展性方面优于旧 API，但性能上没改进**。

##### 8.3.2 Collect 过程分析

**调用链（旧 API）**：

```text
MapTask.run() → runOldMapper() → 合适的 MapRunnable 实现类.run(传入 OldOutputCollector)
              → 合适的 Mapper 实现类.map(传入 OldOutputCollector)
              → 生成一对 key/value 后，调用 OutputCollector.collect()
```

- **`OldOutputCollector` 根据作业是否包含 Reduce Task 封装了不同的 `MapOutputCollector` 实现**：

| 条件 | 实现 | 行为 |
|---|---|---|
| **Reduce Task 数目为 0** | **`DirectMapOutputCollector`** | **直接将结果写入 HDFS 中作为最终结果** |
| **否则** | **`MapOutputBuffer`** | **暂时将结果写入本地磁盘上以供 Reduce Task 进一步处理** |

- **用户在 `map()` 中调用 `OldOutputCollector.collect(key, value)` 后，该函数内部首先会调用 `Partitioner.getPartition()` 获取记录的分区号 `partition`，然后将三元组 `<key, value, partition>` 传递给 `MapOutputBuffer.collect()` 做进一步处理**。

###### 8.3.2.1 缓冲区设计的三代演进

| 方案 | 做法 | 问题 |
|---|---|---|
| **单向缓冲区** | **生产者向缓冲区中单向写入数据，当缓冲区满后一次性写到磁盘** | **性能不高，不能支持同时读写数据** |
| **双向缓冲区** | **使用两个缓冲区，一个用于写入数据，一个用于将写满的数据写到磁盘上，两个缓冲区交替读写** | **只能一定程度让读写并行，仍会存在读写等待问题** |
| **环形缓冲区（MapOutputBuffer 采用）** | **当缓冲区使用率达到一定阈值后便开始向磁盘写数据，同时生产者仍可以向不断增加的剩余空间中循环写入数据** | **达到真正的读写并行** |

- **`MapOutputBuffer` 采用环形内存缓冲区保存数据，当缓冲区使用率达到一定阈值后，由线程 `SpillThread` 将数据写到一个临时文件**。**环形缓冲区使得 Map Task 的 Collect 阶段和 Spill 阶段可并行**。

###### 8.3.2.2 两级索引结构与三个环形缓冲区

**`MapOutputBuffer` 内部采用了两级索引结构，涉及三个环形内存缓冲区：`kvoffsets`、`kvindices` 和 `kvbuffer`**。**这三个缓冲区所占内存空间大小为 `io.sort.mb`（默认 100MB）**。

```text
kvoffsets[]  |  0  |  1  |  2  | ....
                 ↓        ↓       ↓
kvindices[]  |partition|keystart|valstart|  |partition|keystart|valstart| ....
                 ↓        ↓                     ↓        ↓
kvbuffer[]   |  key   |  value   |       |  key   | value | ....
```

| 缓冲区 | 作用 | 关键参数 |
|---|---|---|
| **`kvoffsets`** | **偏移量索引数组**，**用于保存 key/value 信息在位置索引 `kvindices` 中的偏移量** | **一对 key/value 需占用 `kvoffsets` 的 1 个 int、`kvindices` 的 3 个 int**（分别保存所在 partition 号、key 开始位置和 value 开始位置）。**Hadoop 按比例 1:3 将大小为 `${io.sort.record.percent} * ${io.sort.mb}` 的内存空间分配给 `kvoffsets` 和 `kvindices`**。**当该数组使用率超过 `io.sort.spill.percent` 后，便触发 `SpillThread` 将数据写入磁盘** |
| **`kvindices`** | **位置索引数组**，**用于保存 key/value 值在数据缓冲区 `kvbuffer` 中的起始位置** | 同上 |
| **`kvbuffer`** | **数据缓冲区**，**用于保存实际的 key、value 值** | **默认情况下最多可使用 `io.sort.mb` 中的 95%**。**当该缓冲区使用率超过 `io.sort.spill.percent` 后，便会触发 `SpillThread` 将数据写入磁盘** |

**生产者-消费者同步**：**`MapOutputBuffer` 的 `collect` 方法和 `writer` 方法是生产者，`SpillThread` 线程是消费者**。**它们之间的同步是通过可重入的互斥锁 `spillLock` 和 `spillLock` 上的两个条件变量（`spillDone` 和 `spillReady`）完成的**。

```java
// 生产者伪代码
spillLock.lock();
// 取得下一个写入的位置
if (缓冲区使用率达到阈值) {
    spillReady.signal();     // 唤醒 SpillThread 线程，将数据缓冲区写入磁盘
}
if (缓冲区满) {
    spillDone.wait();        // 等待 SpillThread 结束
}
spillLock.lock();
// 将数据写入缓冲区
```

##### 8.3.3 Spill 过程分析

**`SpillThread` 线程实际上是缓冲区 `kvbuffer` 的消费者**：

```java
spillLock.lock();
while (true) {
    spillDone.signal();
    while (kvstart == kvend) {
        spillReady.await();
    }
    spillLock.unlock();
    sortAndSpill();     // 排序，然后将缓冲区 kvbuffer 中的数据写到磁盘上
    spillLock.lock();
    // 重置各个指针，以便为下一次溢写做准备
    if (bufend < bufindex && bufindex < bufstart) {
        bufvoid = kvbuffer.length;
    }
    vstart = kvend;
    bufstart = bufend;
}
spillLock.unlock();
```

**`sortAndSpill()` 将环形缓冲区 `kvbuffer` 中区间 `[bufstart, bufend]` 内的数据写到磁盘上，3 个步骤**：

| 步骤 | 内容 |
|---|---|
| **步骤 1** | **利用快速排序算法对 `kvbuffer` 中区间 `[bufstart, bufend)` 内的数据进行排序**。**排序方式：先按照分区编号 partition 排序，然后按照 key 排序**。这样，**排序后数据以分区为单位聚集在一起，且同一分区所有数据按照 key 有序** |
| **步骤 2** | **按照分区编号由小到大依次将每个分区中的数据写入任务工作目录下的临时文件 `output/spillN.out`（N 表示当前溢写次数）**。**如果用户设置了 Combiner，则写入文件之前，对每个分区中的数据进行一次聚集操作** |
| **步骤 3** | **将分区数据的元信息写到内存索引数据结构 `SpillRecord` 中**，**其中每个分区的元信息包括在临时文件中的偏移量、压缩前数据大小和压缩后数据大小**。**如果当前内存中索引大小超过 1MB，则将内存索引写到文件 `output/spillN.out.index` 中** |

> [!note] 为什么先按 partition 再按 key 排
> **partition 决定这条记录归哪个 reduce**，**key 决定 reduce 内的顺序**。一次排序同时满足了"分片"和"分组"两个需求 —— 这是 MapReduce 里最经典的一次排序干两件事。

##### 8.3.4 Combine（文件合并）过程分析

- **当所有数据处理完后，Map Task 会将所有临时文件合并成一个大文件，并保存到文件 `output/file.out` 中，同时生成相应的索引文件 `output/file.out.index`**。
- **在进行文件合并过程中，Map Task 以分区为单位进行合并**。**对于某个分区，它将采用多轮递归合并的方式：每轮合并 `io.sort.factor`（默认为 100）个文件，并将产生的文件重新加入待合并列表中，对文件排序后重复以上过程，直到最终得到一个大文件**。

> [!warning] 原文矛盾标注（`io.sort.factor` 默认值前后不一致）
> - **8.3.4 此处写"`io.sort.factor`（默认为 100）"**。
> - **8.4.2 与"Sort 和 Reduce 阶段分析"两处均写"`io.sort.factor` 指定，默认 10**"（例如"磁盘上文件数目小于 `io.sort.factor`（默认是 10）"、"`2*ioSortFactor-1`（`ioSortFactor` 由参数 `io.sort.factor` 指定，默认 10）"）。
>
> **同一本书内对同一参数的默认值给出 100 与 10 两个说法，属原文自相矛盾，如实标注，不做调和。**（Hadoop 1.x 实际默认值为 10。）

- **让每个 Map Task 最终只生成一个数据文件，可避免同时打开大量文件和同时读取大量小文件产生的随机读带来的开销**。

#### 8.4 Reduce Task 内部实现

- **和 Map Task 一样，也分为 4 种：Job-setup Task、Job-cleanup Task、Task-cleanup Task 和 Reduce Task。**
- **Reduce Task 要从各个 Map Task 上读取一片数据，经排序后，以组为单位交给用户编写的 `reduce()` 函数处理，并将结果写到 HDFS 上。**

##### 8.4.1 Reduce Task 整体流程

**整体计算流程分为 5 个阶段**（原书数据流图：远程数据 → `Memory Buffer` / 临时文件 → merge → Merge Sort → Reduce → `part-00000` 写 HDFS）：

| 阶段 | 说明 |
|---|---|
| **① Shuffle（也称 Copy）** | **Reduce Task 从各个 Map Task 上远程拷贝一片数据**。**针对某一片数据，如果其大小超过一定阈值则写到磁盘上，否则直接放到内存中** |
| **② Merge** | **在远程拷贝数据的同时，Reduce Task 启动了两个后台线程对内存和磁盘上的文件进行合并**，**以防止内存使用过多或磁盘上文件过多** |
| **③ Sort** | **按照 MapReduce 语义，用户编写的 `reduce()` 函数的输入数据是按 key 进行聚集的一组数据**。**为了将 key 相同的数据聚集在一起，Hadoop 采用了基于排序的策略**。**由于各个 Map Task 已经实现了对自己处理结果的局部排序，因此 Reduce Task 只需对所有数据进行一次归并排序即可** |
| **④ Reduce** | **该阶段 Reduce Task 将每组数据依次交给用户编写的 `reduce()` 函数处理** |
| **⑤ Write** | **`reduce()` 函数将计算结果写到 HDFS 上** |

> [!note] 与第 2 章的三阶段对照
> 第 2 章说 Reduce 分 **Shuffle → Sort → Reduce** 三段；本章细化为 **Shuffle → Merge → Sort → Reduce → Write** 五段。
> **Merge 是在拷贝过程中"边拷边并"的后台动作**（不算独立阶段），**Write 是收尾**。核心仍是那三段。

##### 8.4.2 Shuffle 和 Merge 阶段分析

- **Shuffle 和 Merge 阶段是并行的**。**当远程拷贝数据量达到一定阈值后，便会触发相应的合并线程对数据进行合并**。**这两个阶段均由类 `ReduceCopier` 实现**。

**Shuffle && Merge 可进一步划分为三个子阶段**（原书架构图：`JobTracker → 多个 TaskTracker → getMapCompletionEvents / Http Get → MapOutputCopier → InMemFSMergeThread / LocalFSMerger`）：

###### 8.4.2.1 子阶段 ①：准备运行完成的 Map Task 列表

| 线程 | 位置 | 行为 |
|---|---|---|
| **`MapEventsFetcherThread`** | **TaskTracker 启动** | **周期性（周期为心跳时间间隔）通过 [[RPC]] 从 JobTracker 上获取已经运行完成的 Map Task 列表**，**保存到 `TaskCompletionEvent` 类型列表 `allMapsEvents` 中** |
| **`GetMapEventsThread`** | **Reduce Task 启动** | **周期性通过 RPC 从 TaskTracker 上获取已运行完成的 Map Task 列表**，**并将成功运行完成的 Map Task 放到列表 `mapLocations` 中** |

**避免数据访问热点的预处理（重要）**：

- **为避免出现数据访问热点（大量进程集中读取某个 TaskTracker 上的数据），Reduce Task 不会直接将列表 `mapLocations` 中的 Map Task 输出数据位置交给 `MapOutputCopier` 线程**，而是**事先进行一次预处理：将所有 TaskTracker Host 进行混洗操作（随机打乱），然后保存到 `scheduledCopies` 列表中**。
- **`MapOutputCopier` 线程将从该列表获取待拷贝的 Map Task 输出数据位置**。
- **对于一个 TaskTracker 而言，曾拷贝失败的 Map Task 将优先获取拷贝机会**。

> [!info] 建议复习原书图表：第 8 章 - Shuffle && Merge 架构图（语料无页码标记）
> 原图示例 `mapLocations`：`tt2 → t1|t5`、`tt3 → t2|t4|t6`、`tt5 → t3`，经 shuffle（混洗）后 `scheduledCopies` 变成 `t3|t1|t5|t2|t4|t6`。
> 核心结论两点：**① 混洗（随机打乱 host 顺序）是为了打散"所有 reduce 同时盯着同一台 TaskTracker"的访问热点；② 失败过的拷贝优先重试，保证进度不被个别失败拖住。**

###### 8.4.2.2 子阶段 ②：远程拷贝数据

- **Reduce Task 同时启动 `mapred.reduce.parallel.copies`（默认是 5）个数据拷贝线程 `MapOutputCopier`**。
- **该线程从 `scheduledCopies` 列表获取 Map Task 数据输出描述对象，并利用 Http Get 从对应的 TaskTracker 远程拷贝数据**。**如果数据分片大小超过一定阈值，则将数据临时写到工作目录下，否则直接保存到内存中**。
- **不管是保存到内存中还是磁盘上，`MapOutputCopier` 均会保存一个 `MapOutput` 对象描述数据的元信息**：
  - **如果数据被保存到内存中，则将该对象添加到列表 `mapOutputsFilesInMemory` 中**；
  - **否则将该对象保存到列表 `mapOutputFileOnDisk` 中**。

**内存管理（`ShuffleRamManager`）**：

| 要点 | 数值 / 说明 |
|---|---|
| **Shuffle 内存占比** | **在 Reduce Task 中，大部分内存用于缓存从 Map Task 端拷贝的数据分片**。**这些内存占到 JVM Max Heap Size（由参数 `-Xmx` 指定）的 `mapred.job.shuffle.input.buffer.percent`（默认是 0.7）倍**，**并由类 `ShuffleRamManager` 管理** |
| **能否放内存的判定** | **Reduce Task 规定，如果一个数据分片大小未超过该内存 0.25 倍，则可存放到内存中** |
| **申请流程** | **如果 `MapOutputCopier` 线程要拷贝的数据可放到内存中，则它首先要向 `ShuffleRamManager` 申请相应内存，同意后才会正式拷贝数据，否则需要等待它释放内存** |

###### 8.4.2.3 子阶段 ③：合并内存文件和磁盘文件

- **随着拷贝数据增多，内存或磁盘上的文件数目也增多。为减少文件数目，在数据拷贝过程中，线程 `LocalFSMerger` 和 `InMemFSMergeThread` 将分别对内存和磁盘上的文件进行合并**。

| 位置 | 触发条件 | 动作 |
|---|---|---|
| **磁盘文件** | **当文件数目超过 $(2 \times \text{ioSortFactor} - 1)$**（**`ioSortFactor` 由参数 `io.sort.factor` 指定，默认 10**） | **线程 `LocalFSMerger` 会从列表 `mapOutputFilesOnDisk` 中取出最小的 `ioSortFactor` 个文件进行合并，并将合并后的文件再次写到磁盘上** |
| **内存中文件** | **当满足以下几个条件之一时，`InMemFSMergeThread` 线程会将内存中所有数据合并后写到磁盘**：<br>**a. 所有数据拷贝完毕，关闭 `ShuffleRamManager`**<br>（其余条件语料缺失，见下方标注） | 合并后写到磁盘 |

> [!warning] 语料缺失标注
> 语料在"内存中文件"的触发条件处**只列出了条件 a（"所有数据拷贝完毕，关闭 ShuffleRamManager"）就中断了**，**其余条件未见于语料**。此处如实标注，不补写。

###### 8.4.3 Sort 和 Reduce 阶段分析

> [!note] 语料编号说明
> 语料此处标题写作「**8.3** Sort和Reduce的阶段分析」（与 8.3 Map Task 重号）。按其位置（在 8.4.2 之后）应为 **8.4.3**。这里按 8.4.3 编排，未折叠内容。

- **当所有数据拷贝完成后，数据可能存放在内存中或磁盘上，此时还不能将数据直接交给用户编写的 `reduce()` 函数处理** —— **因为 Reduce Task 需要将 key 值相同的数据聚集在一起，并按组将数据交给 `reduce()` 函数处理**。
- **Hadoop 采用基于排序的数据聚集策略。由于 Map Task 事先对自己输出的分片进行了局部排序，因此 Reduce Task 只需要执行一次归并排序即可保证数据整体有序**。
- **为提高效率，Hadoop 将 Sort 阶段和 Reduce 阶段并行化**：**在 Sort 阶段，Reduce Task 为内存和磁盘中的文件建立了小顶堆，保存了指向该小顶堆根节点的迭代器**，**且该迭代器保证了以下两个约束条件**：

| 约束 | 内容 |
|---|---|
| **①** | **磁盘上文件数目小于 `io.sort.factor`（默认是 10）** |
| **②** | **当 Reduce 阶段开始时，内存中数据量小于最大可用内存（JVM Max Heap Size）的 `mapred.job.reduce.input.buffer.percent`（默认是 0）** |

- **在 Reduce 阶段，Reduce Task 不断移动迭代器，以将 key 相同的数据顺次交给 `reduce()` 函数处理**。**期间移动迭代器的过程实际上就是不断调整小顶堆的过程**。**这样 sort 和 reduce 可并行进行**。

> [!note] 一句话理解 Sort/Reduce 并行
> **小顶堆 + 迭代器 = 一个"流式归并"**：每次从堆顶取出最小 key，堆自动调整；reduce() 拿到的就是"当前最小 key 的一组值"。**不需要等全部排完再开始 reduce**。

#### 8.5 Map / Reduce Task 优化

- **对于任何一个作业，可从应用程序、参数和系统三个角度进行性能优化**。其中**前两个根据应用程序自身特点进行**，而**系统优化需从 Hadoop 平台设计缺陷出发进行系统级改进**。

##### 8.5.1 参数调优

**直接影响 Map Task 和 Reduce Task 的一些可调整参数**：

| 参数名称 | 参数含义 | 默认值 |
|---|---|---|
| **`io.sort.mb`** | **MapTask 缓冲区所占大小** | **100MB** |
| **`io.sort.record.percent`** | **缓冲区 `kvoffsets` 和 `kvindices` 共占 `io.sort.mb` 的内存比例** | **0.05** |
| **`io.sort.spill.percent`** | **缓冲区 `kvoffsets` 或 `kvbuffer` 内存使用率达到该比例后，会触发"溢写"操作，将内存中数据写成一个文件** | **0.80** |
| **`mapred.compress.map.output`** | **是否压缩 Map Task 中间输出结果** | **true**（见下方矛盾标注） |
| **`mapred.map.output.compression.codec`** | **如果支持压缩 Map Task 中间结果，采用什么压缩器** | **`org.apache.hadoop.io.compress.zlib`** |
| **`tasktracker.http.threads`** | **HTTP Server 上线程数，用于处理 Map Task 输出** | **40** |
| **`mapred.reduce.parallel.copies`** | **Reduce Task 同时启动的数据拷贝线程数目** | **5** |

> [!warning] 原文矛盾标注（`mapred.compress.map.output` 默认值前后不一致）
> - **8.2.1 正文写："`mapred.compress.map.output`：是否支持中间输出结果压缩，**默认为 false**"**。
> - **8.5.1 参数表写：默认值为 `true`**。
>
> **同一参数在同一章内给出 false 与 true 两个默认值，属原文自相矛盾，如实标注。**（另：8.5.1 表中 codec 默认值写作 `org.apache.hadoop.io.compress.zlib`，而 8.2.1 说默认压缩器是 `DefaultCodec`（基于 Zlib），二者指的是同一套默认压缩方式。）

##### 8.5.2 系统优化

- **在 Hadoop 中，Map/Reduce Task 实现存在诸多不足**，比如**强制使用基于排序的聚集策略**、**Shuffle 机制实现过于低效**等。**为此，下一代 MapReduce 提出很多优化改进方案**。

###### 8.5.2.1 避免排序

**Hadoop 采用了基于排序的数据聚集策略，该策略不可定制，用户不能使用其他聚集策略（如基于 Hash），也不可跳过该阶段**。**很多应用不需要对数据进行排序（比如 Hash Join），或者基于排序的方法非常低效**。改进方法：

| # | 改进 |
|---|---|
| **①** | **在 Map Collect 阶段，不需要同时比较 partition 和 key，只需比较 partition，并可使用更快的计数排序（$O(\lg N)$）代替快速排序（$O(N \lg N)$）** |
| **②** | **在 Map Combine 阶段，不再需要进行归并排序，只需按照字节合并数据块即可** |
| **③** | **去掉排序后，Shuffle 和 Reduce 可同时进行，即 Reduce 阶段可提前运行，这就消除了"所有数据拷贝完成后才能运行 `reduce()` 函数"的屏障** |

> [!warning] 语料笔误标注
> 语料写"计数排序（**$O(\lg N)$**）"，计数排序的标准复杂度是 **$O(N)$**（或 $O(N+K)$）。此处保留原文表述，但提示其复杂度标注可疑。

###### 8.5.2.2 Shuffle 阶段内部优化

**① Map 端：用 Netty 代替 Jetty。**

**② Reduce 端：批拷贝**

- **在 1.0.0 中，Shuffle 阶段 Reduce Task 会为每个数据分片建立一个专门的 HTTP 连接，即使多个分片在同一个 TaskTracker 上**。
- **为提高数据拷贝效率，Apache Hadoop 2.0 尝试采用批拷贝技术：不再为每个 Map Task 建立一个 HTTP 连接，而是同一个 TaskTracker 上的多个 Map Task 建立一个 HTTP 连接，进而能一次读取多个数据分片**。

**③ 将 Shuffle 阶段从 Reduce Task 拆分出来**

**问题背景**：

- **对于一个作业而言，当一定比例（默认 5%）的 Map Task 运行完成后，Reduce Task 才会被调度，且仅当所有 Map Task 运行完成后，Reduce Task 才可能运行完成**。
- **在所有 Map Task 运行完成前，已经启动的 Reduce Task 始终处于 Shuffle 阶段，此时它们不断从已经完成的 Map Task 上远程拷贝处理结果，Reduce Task 一直处于"等待—拷贝—等待—拷贝…"的状态**。

**带来的两个问题**：

| 问题 | 说明 |
|---|---|
| **① Slot Hoarding（资源囤积）** | **对于任意一个 MapReduce 作业而言，在所有 Map Task 运行完成之前，已经启动的 Reduce Task 将一直占用 slot 不释放**。**Slot Hoarding 可能会导致一些作业产生饥饿现象** |
| **② 资源利用率低下** | **为保证较高的资源利用率，所有 Task 都应充分利用一个 slot 所隐含的资源（内存、CPU、I/O 等）**。然而**对于单个 Reduce Task 而言，整个运行过程中资源利用率很不均衡**：**刚开始主要使用 I/O 资源（包括网络 I/O 和磁盘 I/O，即 Shuffle 阶段），之后主要使用 CPU 资源（Reduce 阶段）**。**这两种资源并没有重叠使用，使得系统资源利用率低** |

**根因**：**I/O 密集型的数据拷贝（Shuffle 阶段）和 CPU 密集型的数据计算（Reduce 阶段）紧耦合在一起**，是导致 "Slot Hoarding" 和系统资源利用率低下的主要原因。

**两种解决方案**：

| 方案 | 做法 |
|---|---|
| **① Copy-Compute Splitting** | **从逻辑上将 Reduce Task 拆分成 "Copy Task" 和 "Compute Task"**。**Copy Task 用于数据拷贝，Compute Task 用于数据计算（调用用户编写的 `reduce()` 函数处理数据）**。**当一个 Copy Task 运行完毕，它会触发一个 Compute Task 进行数据计算，同时另一个 Copy Task 将被启动拷贝另外的数据，从而实现 I/O 和 CPU 资源重叠使用的目的** |
| **② 将 Shuffle 阶段变为独立服务** | **将 Shuffle 阶段从 Reduce Task 处理逻辑中拿出来变成一个独立的服务，不再让其占用 Reduce slot**，**这样可达到 I/O 和 CPU 资源重叠使用的目的** |

> [!question] 第 8 章自测
> 1. Map 与 Reduce 之间为什么用 pull 模型？为什么用 Jetty？
> 2. IFile 的记录格式是什么？为什么要 CRC32？
> 3. Hadoop 快速排序做了哪 4 项优化？
> 4. Reduce Task 的进度树长什么样？（1/3 + Shuffle 的 1/M）
> 5. `TaskReporter` 什么时候才汇报？怎么防止"慢记录"被误杀？
> 6. 作业最多多少个计数器？多少个计数器组？由哪个参数控制？
> 7. Map Task 的 5 个阶段是什么？Collect 阶段的三元组是什么？
> 8. `MapOutputBuffer` 的三个环形缓冲区分别存什么？`io.sort.mb` 默认多少？
> 9. Spill 的 3 个步骤是什么？排序先按什么后按什么？
> 10. Reduce Task 的 5 个阶段是什么？Shuffle 内存占 JVM 堆的百分之多少？分片多大可以放内存？
> 11. 为什么要对 TaskTracker Host 做混洗？`mapred.reduce.parallel.copies` 默认多少？
> 12. Sort 与 Reduce 如何并行？小顶堆的两个约束是什么？
> 13. "Slot Hoarding" 是什么？两种解决方案分别是什么？

### 第 9 章 Hadoop 性能调优

> [!tip] 本章定位
> 本章语料较短（约 3000 字符），且**只保留了"管理员角度"（9.2）和"用户角度"（9.3）两部分**，**9.1 缺失**。
> 复习价值在于：**调优不是只有改参数，而是"硬件 → 操作系统 → JVM → Hadoop 参数 → 应用程序写法"五层**。前 8 章学的所有配置项，在本章被组织成一张调优清单。

> [!warning] 语料缺失标注
> 语料中编号**从 9.2 直接开始，9.1 节缺失**（未见内容）。此外 **9.2.3 JVM 参数调整** 小节**只有标题、没有正文内容**（语料在此处为空）。如实标注，不伪造。

#### 9.2 从管理员角度进行调优

**四个部分**：**硬件选择、操作系统参数调优、JVM 参数调优和 Hadoop 参数调优**。

##### 9.2.1 硬件选择

- **Master 节点的硬件要好于 Slave 节点**。

> [!note] 为什么
> Master（NameNode / JobTracker）是**单点且要处理全集群心跳**，其 CPU、内存、网络压力与集群规模成正比；Slave 只承担本地计算与存储。所以**投资应优先倾斜给 Master**。

##### 9.2.2 操作系统参数调优

- **由于 Hadoop 的特点，它只适用于将 Linux 作为操作系统的生产环境**。可对 Linux 内核进行参数调优：

| # | 调优项 | 做法 | 理由 |
|---|---|---|---|
| **①** | **增大同时打开的文件描述符和网络连接上限** | **启动 Hadoop 前，使用 `ulimit` 将允许同时打开的文件描述符数目上限增大至一个合适的值**，**同时调整内核参数 `net.core.somaxconn` 至足够大** | **由于作业和任务数量多，对于某个节点，可能因为 OS 在文件描述符和网络连接数上的限制，导致大量读写操作和网络连接操作失败** |
| **②** | **关闭 swap 分区** | **调整 `/etc/sysctl.conf` 中的 `vm.swappiness` 参数** | **在 Linux 中，如果进程内存空间不足，它会将内存中部分数据暂时写到磁盘，需要时再写回，这种方式大大降低进程执行效率** |
| **③** | **设置合理的预读取缓冲区大小** | 调整预读区大小 | **预读区（可）改善磁盘读 I/O 性能** |

> [!warning] 语料笔误标注
> 语料中写作 `net.core.somaxcom`（应为 **`net.core.somaxconn`**）、`/ect/sysctl.conf`（应为 **`/etc/sysctl.conf`**）、`vm.swappniess`（应为 **`vm.swappiness`**）；"预读区改建磁盘读I/O性能"一句不通顺，应为"**预读区可改善磁盘读 I/O 性能**"。

##### 9.2.3 JVM 参数调整

> [!warning] 语料缺失标注
> 语料中 **9.2.3 只有标题，正文内容缺失**。原书该节内容未在语料中出现，**此处不伪造**。

##### 9.2.4 Hadoop 参数调优

**8 个调优方向**：

| # | 方向 | 具体做法 |
|---|---|---|
| **1** | **合理规划资源** | **① 设置合理的槽位数目**：**分为 map slot 和 reduce slot 两种**；**每种 slot 代表一定量的资源，且同种 slot（比如 map slot）是同质的，即同种 slot 代表的资源数量是相同的**。**② 编写健康脚本**：**为 TaskTracker 配置的健康脚本**（见 7.3.2.3） |
| **2** | **调整心跳配置** | **① 调整心跳间隔**：**对于中小规模（300 个节点以下）的 Hadoop 集群，缩短 TaskTracker 与 JobTracker 之间的心跳间隔可明显提高吞吐率**。**对于 1.0.0 版本以下，当集群小于 300 个节点，心跳间隔一直为 3 秒不可修改**。**② 启用带外心跳**：**在任务运行失败或成功时触发，能够在出现空闲资源第一时间通知 JobTracker，以便它能快速为空闲资源分配新任务** |
| **3** | **磁盘配置** | **配置多块磁盘，轮询使用将 Map Task 中间结果写入** |
| **4** | **设置合理的 RPC Handler 和 HTTP 线程数目** | **① 配置 RPC Handler 数目**：**JobTracker 需要并发处理来自各个 TaskTracker 的 RPC 请求**，可调整（`mapred.job.tracker.handler.count`，见 4.3.2.4）。**② 配置 HTTP 线程数目**：**在 Shuffle 阶段，Reduce Task 通过 HTTP 请求从各个 TaskTracker 上获取中间结果**（`tasktracker.http.threads`，默认 40，见 8.5.1） |
| **5** | **慎用黑名单机制** | **当 Hadoop 集群规模较小时，如果一定数量节点被频繁加入黑名单，会影响吞吐率，建议关闭** |
| **6** | **启动批量任务调度** | **调度器是最核心组件之一，负责将系统空闲资源分配给各个任务，其效率直接影响系统吞吐率**。**为了将空闲资源尽可能分配给任务，Hadoop 调度器均支持批量任务调度，即一次将所有空闲任务分配下去，而不是一次分配一个**。**FIFO 本身就是批量调度器** |
| **7** | **选择合适的压缩算法** | **优秀的压缩算法需要平衡压缩比和压缩效率两个因素**。**LZO 和 Snappy**（是典型选择） |
| **8** | **启用预读取机制** | — |

> [!warning] 易错点：心跳间隔调优的适用范围
> **只有中小规模（< 300 节点）集群才值得缩短心跳**。**大集群缩短心跳会让 JobTracker 被心跳压垮**（这正是 6.3.2.2 里"每增加 100 个节点、间隔 +1 秒、下限 3 秒"的设计动机）。

#### 9.3 从用户角度进行调优

**Hadoop 为用户作业提供了多种可配置参数，用于根据作业特点调优。**

##### 9.3.1 应用程序编写规范

| # | 规范 | 说明 |
|---|---|---|
| **①** | **设置 Combiner** | **对于一大批 MapReduce 应用程序，如果可以设置一个 Combiner，那么对于提高作业性能（很）好**。**它减少 Map Task 中间输出结果，从而减少各个 Reduce Task 的远程拷贝数据量，最终表现为 Map Task 和 Reduce Task 执行时间缩短** |
| **②** | **选择合理的 `Writable` 类型** | **在 MapReduce 模型中，Map Task 和 Reduce Task 的输入和输出数据类型均为 `Writable` 类型**。**Hadoop 本身提供了各种 `Writable` 实现，选择合适的 `Writable`（可）提高性能**。**比如处理整数数据时，直接采用 `IntWritable` 比先使用 `Text` 类型读取再转成整型性能高**。**如果输出整型大部分可用一个或两个字节保存，可直接采用 `VIntWritable` 和 `VLongWritable`** —— **它们采用变长编码方式，大大减少输出量** |

##### 9.3.2 作业级别参数调优

**10 个调优项**：

| # | 调优项 | 说明 |
|---|---|---|
| **1** | **规划合理的任务数目** | 见下方展开 |
| **2** | **增加输入文件副本数** | **如果一个作业并行执行的任务量非常多，那么这些任务共同的输入文件可能成为瓶颈**。**为防止多个任务并行读取一个文件内容造成瓶颈，用户可根据需要增加输入文件的副本数**。在 `hdfs-site.xml` 中配置：<br>`<property><name>dfs.replication</name><value>5</value></property>` |
| **3** | **启用推测执行机制** | 见 6.6 |
| **4** | **设置失败容忍度** | **任务级别和作业级别**（对应 6.5.3 的 `mapred.map.max.attempts` / `mapred.max.map.failures.percent` 等） |
| **5** | **适当打开 JVM 重用功能** | 对应 7.6.1.2 的 **`mapred.job.reuse.jvm.num.tasks`** |
| **6** | **设置任务超时时间** | 对应 **`mapred.task.timeout`（默认 10 分钟）**，见 6.5.3.2 / 8.2.3.1 |
| **7** | **合理使用 `DistributedCache`** | 见下方展开 |
| **8** | **合理控制 Reduce Task 的启动时机** | **启动过早可能造成长时间占用 Reduce slot 产生 "slot Hoarding" 降低资源利用率**；**启动过晚则会导致 Reduce Task 获取资源延迟、增加作业运行时间**（对应 `mapred.reduce.slowstart.completed.maps`，默认 0.05） |
| **9** | **跳过坏记录** | 对应 6.5.4 的 `SkipBadRecords` 系列参数 |
| **10** | **提高作业优先级** | 见第 10 章队列与优先级 |

###### 9.3.2.1 规划合理的任务数目（两难权衡）

| 情况 | 后果 |
|---|---|
| **任务数目过多**（意味着**每个任务处理数据很少、执行时间很短**） | **任务启动时间所占比例将会大大增加** |
| **任务数目过少**（意味着**每个任务处理数据很多、执行时间很长**） | **可能导致过多的溢写影响任务执行性能，且任务失败后计算代价过大** |

**Map Task 数目**由 **Input Split** 决定，**Input Split 的划分方式由用户定义的 `InputFormat` 决定**，默认情况下由下式决定：

$$\text{splitSize} = \max\{\text{minSize},\ \min\{\text{maxSize},\ \text{blockSize}\}\}$$

| 变量 | 参数 | 含义 |
|---|---|---|
| `maxSize` | **`mapred.max.split.size`** | **Input Split 最大值** |
| `minSize` | **`mapred.min.split.size`** | **Input Split 最小值** |
| `blockSize` | **`dfs.block.size`** | **HDFS 中 block 大小** |

**Reduce Task 数目通常由用户决定**：**根据估算的 Map Task 输出数据量设置 Reduce Task 数目，防止每个 Reduce Task 处理的数据量过大造成大量磁盘写操作**。

###### 9.3.2.2 合理使用 DistributedCache（两种方式对比）

**当用户需要外部文件时，通常使用 `DistributedCache` 将文件分发到各个节点。一般有两种方法**：

| 方式 | 做法 | 效率 |
|---|---|---|
| **①** | **外部文件与应用程序 jar 包一起放到客户端，当提交作业时由客户端上传到 HDFS 的一个目录下，然后通过 `DistributedCache` 分发到各个节点** | 较低 |
| **②** | **事先将文件直接放到 HDFS** | **高** —— **不仅节省客户端上传文件，还隐含告诉 `DistributedCache`："将文件下载到各个节点的 public 级别（而不是 private 级别）的共享目录中"**。**这样后续作业可重用已经下载好的文件，不必重复下载** |

> [!tip] 与第 5 章呼应
> 第 5 章 5.4 说 public 级别"**在每个节点上保存一份，可被本节点上的所有作业和用户共享，大大降低文件复制代价**"。**本章给出的落地建议就是：把共享文件预先放进 HDFS，让它自动成为 public 级别缓存。**

> [!question] 第 9 章自测
> 1. 管理员角度调优分为哪四部分？Master 与 Slave 的硬件投入策略是什么？
> 2. Linux 侧要调哪三个东西？各自对应的内核参数是什么？
> 3. 心跳间隔调优的适用范围是什么？为什么大集群反而要拉长？
> 4. Hadoop 参数调优的 8 个方向分别是什么？
> 5. `Writable` 类型选择上有什么性能建议？
> 6. 任务数目过多 / 过少各有什么后果？`splitSize` 公式中的三个参数分别叫什么？
> 7. `DistributedCache` 的两种方式哪种效率高？为什么？
> 8. Reduce Task 启动过早 / 过晚各有什么问题？

### 第 10 章 Hadoop 多用户作业调度器

> [!tip] 本章定位
> **作业调度** 章。**多用户作业调度器的设计思路有两种**：
> 1. **在一个物理集群上虚拟多个 Hadoop 集群**，这些集群各自拥有全套独立的 Hadoop 服务（JobTracker、TaskTracker 等），**典型代表是 HOD（Hadoop On Demand）调度器**；
> 2. **扩展 Hadoop 调度器，使之支持多队列多用户**，即 **Capacity Scheduler 和 Fair Scheduler**。
>
> 复习目标：能说清 **FIFO → Capacity → Fair** 的演进动机，以及 **Capacity Scheduler 的关键参数与"选队列 → 选作业 → 选任务"三级流程**。

#### 10.1 多用户调度器产生背景

- **Hadoop 最初的设计目的是支持大数据批处理作业**，为此**仅提供一个非常简单的调度机制：FIFO**。**在该机制下，所有作业被统一提交到一个队列中，Hadoop 按照提交顺序依次运行这些作业**。
- **单个 Hadoop 集群的用户量越来越大，不同用户提交的应用程序具有不同的服务质量要求（QoS）**，典型三类：

| 类型 | 特征 | 例子 |
|---|---|---|
| **① 批处理作业** | **耗时较长，对完成时间一般没有严格要求** | **数据挖掘、机器学习等应用程序** |
| **② 交互式作业** | **期望及时返回结果** | — |
| **③ 生产性作业** | **要求有一定的资源保障** | — |

- **此外这些程序对硬件资源的需求也不同**。
- **多种类型的多用户多队列调度器用于解决这些问题**：**允许管理员按照应用需求对用户或者应用程序分组，并为不同的分组分配不同的资源量，同时添加各种约束防止单个用户或程序独占资源，进而能够满足各种 QoS 需求**。

#### 10.2 HOD

- **HOD（Hadoop On Demand）调度器是一个在共享物理集群中管理若干 Hadoop 集群的工具**。**用户可通过 HOD 调度器在一个共享的物理集群上快速搭建若干个独立的虚拟 Hadoop 集群，以满足不同用途**（比如不同集群运行不同类型的应用程序）。
- **HOD 调度器首先使用 Torque 资源管理器为一个虚拟 Hadoop 集群分配节点，然后在分配的节点上启动 MapReduce 和 HDFS 中的各个守护进程，并自动为 Hadoop 守护进程和客户端生成合适的配置文件（`mapred-site.xml`、`core-site.xml` 和 `hdfs-site.xml`）**。

> [!warning] 语料笔误标注
> 语料中写作 **HOD（Hadoop On Demond）**，应为 **Hadoop On Demand**。

##### 10.2.1 Torque 资源管理器

- **HOD 调度器的工作过程实现中依赖于一个资源管理器来为它分配、回收节点和管理各个节点上的作业运行情况**（比如**监控作业的运行、维护作业的运行状态**）。**HOD 只需在资源管理所分配的节点上运行 Hadoop 守护进程和 MapReduce 作业即可**。**当前 HOD 采用的资源管理器是开源的 Torque**。

**Torque 集群结构**：

| 角色 | 进程 | 职责 |
|---|---|---|
| **头节点** | **`pbs_server`** | **主要用于管理计算节点和监控各个作业的运行状态** |
| **每个计算节点** | **`pbs_mom`** | **用于执行主节点分配的作业** |
| **客户端** | — | **用户可将任何节点作为客户端，用于提交和管理作业** |
| **头节点内部的调度器守护进程** | — | **会与 `pbs_server` 通信，以决定资源使用和作业分配的策略**。**默认使用 FIFO 调度机制，它是可插拔的** |

**用户可通过 `qsub` 命令向物理集群中提交作业，Torque 内部执行流程 5 步**：

1. **当 `pbs_server` 收到新作业后，会进一步通知调度器**。
2. **调度器采用一定策略为该作业分配节点，并将节点列表与节点对应的作业执行命令返回给 `pbs_server`**。
3. **`pbs_server` 将作业发送给第一个节点**。
4. **第一个节点启动作业，作业开始运行**（**该作业会通知其他节点执行相应命令**）。
5. **作业运行完或资源申请到期后，Torque 回收资源**。

> [!warning] 语料笔误标注
> 语料中多处写作 **`psb_server`**（应为 **`pbs_server`**）、**`pbs_mon`**（应为 **`pbs_mom`**）。

##### 10.2.2 HOD 作业调度器

**机制**：**首先利用 Torque 向物理集群申请一个虚拟集群，然后将 Hadoop 守护进程包装成一个 Torque 作业，并在申请的节点上启动，最后用户可直接向启动的 Hadoop 集群中提交作业。**

**主要流程 7 步**：

| 步骤 | 内容 |
|---|---|
| ① | **用户向 HOD 调度器申请一个包含一定数目节点的集群，并要求该集群中运行一个 Hadoop 实例** |
| ② | **HOD 客户端利用资源管理器接口 `qsub` 提交一个被称为 `RingMaster` 的进程作为 Torque 作业，同时申请一定数目的节点，这个作业被提交到 `pbs_server`** |
| ③ | **在各个计算节点上，守护进程 `pbs_mom` 接受并处理 `pbs_server` 分配的作业**。**`RingMaster` 进程在其中一个计算节点上开始运行** |
| ④ | **`RingMaster` 通过 Torque 的另外一个接口 `pbsdsh` 在所有分配到的计算节点上运行第二个 HOD 组件 `HodRing`**，**即运行于各个计算节点上的分布式任务** |
| ⑤ | **`HodRing` 初始化之后会与 `RingMaster` 通信以获取 Hadoop 指令，并根据指令启动 Hadoop 服务进程**。**一旦服务进程启动，它们会向 `RingMaster` 登记，提供关于守护进程的信息** |
| ⑥ | **Hadoop 实例启动后，用户可以向集群中提交 MapReduce 作业** |
| ⑦ | **如果一段时间内 Hadoop 集群上没有作业运行，Torque 会回收该虚拟 Hadoop 集群的资源** |

**这种完全隔离的集群划分方法的 3 个缺点**：

| # | 缺点 |
|---|---|
| **①** | **集群管理复杂** |
| **②** | **多个集群导致集群整体利用率低** —— **比如某个集群非常忙碌而另一个集群空闲，即多个集群无法实现资源共享** |
| **③** | **考虑到虚拟集群回收后数据可能丢失，用户通常将虚拟集群中的数据写到外部 HDFS 上**。**用户通常在虚拟集群中安装 MapReduce，使用一个共享的全局 HDFS** |

原书示意：

```text
    MR1        MR2        MR3    ....
|--------------------------------------------|
|                Shared HDFS                 |
|--------------------------------------------|
```

> [!note] 核心结论
> **HOD 的思路是"物理共享、逻辑隔离"，代价是无法削峰填谷。** 这正是 Capacity / Fair Scheduler 改用"队列共享同一集群"的直接动因。

#### 10.3 Hadoop 队列管理机制

- **Hadoop 以队列为单位管理作业、用户和资源**。**整个 Hadoop 集群被划分为若干个队列，每个队列被分配一定的资源，且用户只能向对应的一个或几个队列中提交作业**。
- **Hadoop 队列管理机制由"用户权限管理"和"系统资源管理"两部分组成**。

##### 10.3.1 用户权限管理

- **Hadoop 的用户管理模块构建在操作系统用户管理之上，增加了"队列"这一用户组织单元**。**通过队列建立系统和用户/用户组（Hadoop 允许一个操作系统用户或者用户组对应一个或多个队列）**，**也可配置每个队列的管理员** —— **他可以杀死该队列中任何作业、改变任何作业的优先级等**。

**所有队列需在配置文件 `mapred-site.xml` 中设置** —— **这意味着该配置不可以动态加载**。

```xml
<!-- 如果一个集群中有 4 个队列 -->
<property>
    <name>mapred.queue.name</name>
    <value>queueA, queueB, queueC, queueD</value>
</property>
<property>
    <name>mapred.acls.enabled</name>
    <value>true</value>   <!-- 是否启用权限管理 -->
</property>
```

- **队列权限相关配置在文件 `mapred-queue-acls.xml` 中，这些信息可以动态加载**。

```xml
<!-- 用户 linux_userA 和用户组 linux_groupA 可以向队列 queueA 提交作业；
     用户 linux_groupA_admin 可以管理（杀死任何作业或改变任何作业优先级）队列 queueA -->
<property>
    <name>mapred.queue.myqueue.acl-submit-job</name>
    <value>linux_userA linux_groupA</value>
</property>
<property>
    <name>mapred.queue.myqueue.acl-administer-job</name>
    <value>linux_groupA_admin</value>
</property>
```

> [!warning] 动态 vs 静态（容易记混）
> | 配置 | 文件 | 能否动态加载 |
> |---|---|---|
> | **队列列表**（有哪些队列） | **`mapred-site.xml`**（`mapred.queue.name`） | **不能，需重启** |
> | **队列权限**（谁能提交/管理） | **`mapred-queue-acls.xml`** | **可以**（`./hadoop mradmin -refreshQueues`） |

> [!warning] 语料笔误标注
> 语料中这段 XML 的 `</property` 缺少右尖括号 `>`，应为 `</property>`。

##### 10.3.2 系统资源管理

- **Hadoop 资源管理由调度器完成**。**管理员可在调度器中设置各个队列的资源容量、各个用户可用资源量等信息，而调度器则按照相应的资源约束对作业进行调度**。
- **队列资源分配信息在各个调度器的配置文件中设置**，**因此这两个配置文件的队列信息应保持一致**。**如果调度器中某个队列在 `mapred-site.xml` 中没有配置，则意味着该队列中的资源无法得到使用**。

#### 10.4 Capacity Scheduler 实现

- **由 Yahoo 开发**。**它以队列为单位划分资源，每个队列可设定一定比例的资源最低保证和使用上限**。**同时，每个用户也可设定一定的资源上限以防止资源滥用**。**而当一个队列的资源有剩余时，可暂时将剩余资源共享给其他队列**。

**5 个特点**：

| # | 特点 | 说明 |
|---|---|---|
| **①** | **容量保证** | **管理员为每个队列设置资源最低保证和资源使用上限，而所有提交到该队列的作业共享这些资源** |
| **②** | **灵活性** | **如果一个队列中的资源有剩余，可以暂时共享给那些需要资源的队列**；**而一旦该队列有新的作业提交，则其他队列释放资源后会归还该队列**。**相比 HOD 调度器，这种资源分配方式明显提高资源利用率** |
| **③** | **多重租赁（多租户）** | **支持多用户共享集群和多作业同时运行**。**为防止单个作业、用户或队列独占集群中的资源，管理员可为之增加多重约束（比如单个作业同时运行的任务数等）** |
| **④** | **支持资源密集型作业** | **当一个作业的单个任务需要的资源高于默认设置时，可同时为其分配多个 slot** |
| **⑤** | **支持作业优先级** | **默认，空闲资源分配给队列中最早提交的作业，也可支持优先级**。**当前 Capacity Scheduler 还不支持资源抢占** —— **如果优先级高的作业提交时间晚于优先级低的作业，则高优先级作业需等待低优先级作业释放资源** |

> [!warning] 语料笔误标注
> 语料中"③多重组赁"应为"**多重租赁（多租户）**"。

##### 10.4.1 Capacity Scheduler 配置

- **它是一个多用户调度器，设计了多层级别的资源限制条件以更好地让多用户共享一个 Hadoop 集群**，比如**队列资源限制、用户资源限制、用户作业数目限制**等。
- **配置文件是存放在 conf 目录下的 `capacity-scheduler.xml`**。
- **可配置参数（全名是 `mapred.capacity-scheduler.queue.queueX.xxx`，`queueX` 表示队列 queueX）**：

| 参数 | 含义 | 说明 |
|---|---|---|
| **`capacity`** | **队列的资源容量（百分比）** | **当系统非常繁忙时，应保证每个队列的容量得到满足；而如果每个队列作业比较少，可将剩余资源共享给其他队列**。**注意：所有队列容量之和小于 100** |
| **`maximum-capacity`** | **队列的资源使用上限（百分比）** | **由于存在资源共享，因此一个队列使用的资源量可超过其（自身）容量，而最多使用的容量可通过该参数设置** |
| **`support-priority`** | **是否支持优先级** | — |
| **`minimum-user-limit-percent`** | **每个用户最低资源保障（百分比）** | **任何时刻，一个队列中每个用户可使用的资源量均有一定的限制**。**当一个队列中同时运行多个用户的作业时，每个用户可使用的资源量在一个最大值和最小值之间浮动**：**最小值取决于正在运行的作业数目，最大值则由 `minimum-user-limit-percent` 决定**。**比如为 25：两个用户提交 → 每个不超过 50%；三个用户 → 每个不超过 33%；四个或更多 → 每个不超过 25%** |
| **`user-limit-factor`** | **每个用户最多可使用的资源量（百分比）** | **比如 30%，则任何时刻每个用户使用的资源量不能超过该队列容量的 30%** |
| **`maximum-initialized-active-tasks`** | **队列中同时被初始化的任务数目上限** | **通过设置该参数可防止因过多的任务被初始化而占用大量内存** |
| **`maximum-initialized-active-tasks-user`** | **每个用户可同时被初始化的任务数目上限** | — |
| **`init-accept-jobs-factor`** | **用于计算队列中可同时被初始化的作业数目上限** | **默认为：系统最多可被初始化的作业数目 × `init-accept-jobs-factor` × `capacity` / 100** |

> [!warning] 语料笔误标注
> 语料中写作 **`minmum-user-limit-percent`**（少一个 i），应为 **`minimum-user-limit-percent`**；正文中举例时用的是 `minimum-user-limit-percent` 的写法。

- **从上面参数可知**：**Capacity Scheduler 将整个系统资源分成若干队列，且每个队列有较为严格的资源使用限制**（包括每个队列的资源容量限制、每个用户的资源量限制等）。**通过这些限制，Capacity Scheduler 将整个 Hadoop 集群逻辑上划分成若干拥有相对独立资源的子集群，而这些子集群可以共享资源**。

##### 10.4.2 Capacity Scheduler 实现

- **`CapacityTaskScheduler` 启动会加载自己的配置文件 `conf/capacity-scheduler.xml`，并向 JobTracker 注册监听器以随时获取作业变动信息**。

###### 10.4.2.1 作业初始化

- **一个作业经初始化后才能进一步得到调度器的调度而获取计算资源**，**因此作业初始化是作业开始获取资源的前提**。
- **一个初始化的作业会占用 JobTracker 的内存**。**为防止大量不能立刻调度的作业被初始化造成内存浪费，`CapacityTaskScheduler` 通过"优先初始化那些最可能被调度器调度的作业"和"限制用户初始化作业数目"来限制内存使用量**。
- **由于作业初始化后才能进行调度，可能（出现）初始化过慢、调度过快导致资源闲置**，**因此 `CapacityTaskScheduler` 总会过量初始化一些任务，从而让一部分任务处于等待资源的状态**。
- **`CapacityTaskScheduler` 的初始化由线程 `JobInitializationPoller` 完成**，**该线程由若干（可配置为 5）个工作线程 `JobInitializationThread` 组成**，**每个工作线程负责一个或多个队列的初始化工作**。

**作业初始化流程 3 步**：

| 步骤 | 内容 |
|---|---|
| **步骤 1** | **用户将作业提交到 JobTracker 后，JobTracker 向所有注册的监听器广播该作业信息**。Capacity Scheduler 中的监听器 **`JobQueuesManager`** 收到新作业添加的信息后，**检查是否能满足以下约束，如果不满足则提交初始化失败，否则将该作业添加到对应队列的等待作业列表中**：<br>**① 该作业的任务数目不超过 `maximum-initialized-active-tasks-user`**<br>**② 队列中等待初始化和已经初始化的作业数目不超过 `init-accept-jobs-factor`**<br>（语料此处只列出 2 条，虽说"3 个约束"，第 3 条未见于语料，如实标注） |
| **步骤 2** | **在每个队列中对未初始化的作业排序**：**如果支持按照优先级，则优先级相同时按作业到达时间；否则按作业到达时间排序**。**每个工作线程每隔一段时间遍历其对应的作业队列，并选出满足以下条件的作业**：<br>**① 队列已初始化作业数目（包括正在运行和已初始化但未运行作业之和）不超过 `[(maximum-system-jobs) * capacity / 100]`**<br>**② 队列中已初始化任务数目不超过 `maximum-initialized-active-tasks`** |
| **步骤 3** | **调用 `JobTracker.initJob()` 对筛选出的作业进行初始化** |

###### 10.4.2.2 任务调度

- **当需要为某个 TaskTracker 分配任务时，JobTracker 会调用调度器的 `assignTasks` 函数为其返回一个待运行的任务列表**。

```text
开始 → 更新各队列信息 → 选择 Map Task → 选择 Reduce Task → 将 Task 列表返回给 TaskTracker → 结束
```

| 步骤 | 内容 |
|---|---|
| **步骤 1** | **更新队列资源使用量**：**在选择任务之前，需要更新各个队列的资源使用信息，以便根据最新的信息进行调度**。**更新的信息包括队列资源容量、资源使用上限、正在运行的任务和已经使用的资源量等** |
| **步骤 2** | **选择 Map Task**：**Hadoop 通常采用三级调度策略（选择一个队列、该队列中的一个作业、该作业中的一个任务），`CapacityTaskScheduler` 也是如此**（见下） |
| **步骤 3** | **选择 Reduce Task**：**它仅采用大内存任务调度策略** |

**三级选择的具体策略**：

| 级别 | 策略 |
|---|---|
| **① 选择队列** | **`CapacityTaskScheduler` 总是优先将资源分配给资源使用率低的队列**，即 **`numSlotsOccupied / capacity` 最小的队列**，其中 **`numSlotsOccupied` 表示队列当前已经使用的 slot 数目，`capacity` 为队列的资源容量** |
| **② 选择作业** | **在队列内部，待调度作业排序策略和待初始化时一致**。**当选择任务时，调度器会依次遍历排序好的作业，并检查当前 TaskTracker 剩余资源是否足以运行当前作业的一个任务**（**注意：一个任务可能同时需要多个 slot**），**如果满足，则从该作业中选择一个任务添加到已分配任务列表中** |

**`CapacityTaskScheduler` 用到的 3 个机制**：

| 机制 | 说明 |
|---|---|
| **机制 1：大内存任务机制** | **默认情况下，Hadoop 中一个任务只能使用一个 slot**。**对于内存密集型任务，`CapacityTaskScheduler` 可根据任务的内存需求量为其分配一个或多个 slot**。**如果当前 TaskTracker 空闲 slot 数目小于作业的单个任务的需求量，调度器会让 TaskTracker 为该作业预留当前空闲的 slot，直到累积预留的 slot 数目满足当前作业的单个任务需求，才会真正将该任务分配给 TaskTracker 执行** |
| **机制 2：通过任务延迟调度以提高数据本地性** | **为了提高任务的数据本地性，`CapacityTaskScheduler` 采用了作业延迟调度的策略**：**当选中一个作业后，如果该作业中未找到满足数据本地性的任务，则调度器会让该作业跳过一定数目的调度机会，直到找到一个满足本地性的任务或达到跳过次数上限** |
| **机制 3：批量任务分配** | **可配置一次性为一个 TaskTracker 分配的最多任务数** |

> [!note] 延迟调度（delay scheduling）为什么有效
> **等几个心跳周期，本节点/本机架很可能就有 map 输出可读**，用极小的等待换取 node-local 命中率的显著提升。**这是"本地性 vs 调度速度"的经典折中**。

##### 10.4.3 多层队列调度

- **在 Hadoop 1.0 中，队列以平级结构组织在一起，且每个队列不能再进一步划分**。但**在实际应用中，每个队列可能代表一个部门，该部门可能又进一步划分成若干个子部门，或将自己的资源按照应用类型划分到不同队列中，最终形成一个树形结构**。

```text
                          Root
                            |
        |-------------------|---------------------------|
        A                   B                           C
        |                   |                     |------|------|
    |-------|              B1                    C1             C2
   A1      A2                                 |-----|-----|
                                            C11          C12
```

**为支持这种多层队列组织方式，Capacity Scheduler 在现有实现基础上添加了对多层队列的支持，5 个主要特性**：

| # | 特性 |
|---|---|
| **①** | **整个组织结构由"中间队列"和"叶子队列"组成**，其中**中间队列包括若干子队列，而叶子队列没有再分解的队列** |
| **②** | **任何队列可分成若干子队列，但子队列容量之和不能超过父队列总容量** |
| **③** | **用户只能将作业提交到子队列（叶子队列）** |
| **④** | **当某个队列出现空闲资源时，优先共享给同父亲的其他子队列**。**当队列 C11 中有剩余资源，首先共享给 C12，其次是 C2，最后才是 A1、A2 和 B1** |
| **⑤** | **进行任务调度时，仅考虑叶子队列，且采用的调度机制与现有调度机制一致** |

> [!info] 建议复习原书图表：第 10 章 - 多层队列树形结构图（语料无页码标记）
> 核心结论：**空闲资源的共享遵循"就近优先"——先兄弟（C11→C12），再同父的其他分支（C2），最后才轮到别的顶层分支（A1/A2/B1）**。
> 这样能在保证队列容量承诺的同时，最大化资源共享效率。

#### 10.5 Fair Scheduler 实现

> [!warning] 语料缺失标注
> 语料中 **10.5 只有标题"Fair Scheduler 实现"，正文内容完全缺失**（该成员文件在此标题之后为空白）。原书该节内容未在语料中出现，**此处不伪造**。
> 仅能从第 6 章与 10.1 推断其**设计目标**：与 Capacity Scheduler 同属"扩展 Hadoop 调度器、支持多队列多用户"的思路，**按"公平份额"在队列/用户间分配资源**（区别于 Capacity 的"容量保证 + 上限"）。

> [!question] 第 10 章自测
> 1. 多用户调度器的两种设计思路各是什么？各自代表？
> 2. 三类 QoS 需求（批处理/交互式/生产性）各有什么特征？
> 3. Torque 集群有哪些角色与进程？`qsub` 提交后内部 5 步是什么？
> 4. HOD 申请集群并运行作业的 7 步是什么？HOD 的 3 个缺点？
> 5. 队列列表配在哪个文件、能否动态加载？队列权限配在哪个文件、能否动态加载？
> 6. Capacity Scheduler 的 5 个特点？为什么说它"不支持抢占"？
> 7. `minimum-user-limit-percent` 为 25 时，2/3/4 个用户各能用多少？
> 8. Capacity 作业初始化的 3 步？`JobInitializationPoller` 默认几个工作线程？
> 9. 任务调度的三级选择策略？选择队列时的比较指标是什么？
> 10. 延迟调度策略是为了解决什么问题？
> 11. 多层队列的 5 个特性？空闲资源共享的优先顺序（以 C11 为例）？

### 第 11 章 Hadoop 安全机制

> [!tip] 本章定位
> 收尾章。核心命题：**Hadoop 1.0 之前几乎没有安全机制**，1.0 版本加入了 **Kerberos 身份认证 + 基于 ACL 的服务访问控制**。
> 复习目标：能说清 **① 原来有哪些洞 → ② 用 SASL/JAAS/Kerberos 怎么补 → ③ 三种令牌（Delegation Token / Block Access Token / Job Token）各自解决什么问题**。

#### 11.1 背景、需求与设计原则

##### 11.1.1 Hadoop 面临的安全问题

**1.0 版本前，Hadoop 几乎没有安全机制。主要面临如下威胁**：

| 类别 | 具体问题 |
|---|---|
| **① 缺乏用户与服务之间的认证机制** | **a. NameNode 或 JobTracker 缺少用户认证机制**：**由于用户可在应用程序中设置自己的用户名和所在的用户组，这使得任意用户可以很容易伪装成其他用户，给用户管理造成不便**<br>**b. DataNode 上缺少用户授权机制**：**DataNode 上的 Block 读写无任何访问控制机制，以至于用户只要知道 Block ID，就能够获取对应的 Block 内容，并且用户也可以随便向 DataNode 直接写入 Block**<br>**c. JobTracker 上缺少用户授权机制**：**任何一个用户均可以修改或杀死其他用户的作业；任何一个用户均可修改 JobTracker 的持久化状态** |
| **② 缺乏服务与服务之间的认证机制** | **DataNode 与 NameNode、TaskTracker 与 JobTracker 之间缺少认证机制**，**以至于用户可以任意启动 DataNode 或 TaskTracker**（伪装成一个合法的从节点接入集群） |
| **③ 缺乏传输以及存储加密措施** | **传输和存储过程没有加密/解密处理**。**Hadoop 各个节点间的数据采用明文传输，使其极易在传输的过程中被窃取** |

> [!warning] 语料笔误标注
> 语料中"用户要知道 Block ID"应为"**用户只要知道 Block ID**"。

##### 11.1.2 Hadoop 对安全方面的需求

**功能需求（5 条）**：

1. **引入授权机制，只有经授权的用户才可以访问 Hadoop**；
2. **任何用户只能访问那些有权限访问的文件或目录**；
3. **任何用户只能修改或杀死自己的作业**；
4. **服务与服务之间引入权限认证机制，防止未经授权的服务接入 Hadoop 集群**；
5. **新引入的安全机制应对用户透明，且用户可放弃使用该机制以保证向后兼容**。

**性能需求**：**引入安全机制后带来的开销在可接受范围**。

> [!warning] 语料笔误标注
> 语料标题写作"Hadoop 对安全**当面**的需求"，应为"**方面**"。

##### 11.1.3 Hadoop 安全机制设计基本原则

| 原则 | 说明 |
|---|---|
| **① 作为一种可选方案** | **考虑到 Hadoop 安全机制会给运维带来一定困难，且不是所有集群都需要安全机制，因此 Hadoop 中的安全机制应该是可配置的，默认情况下与现有方案（简单基于操作系统的认证机制）保持一致** |
| **② 无需显式输入密码** | **Hadoop 安全机制不让用户显式输入密码** |
| **③ 保持向后兼容** | — |
| **④ 技术选型** | **在 Hadoop 1.0 版本中加入 **Kerberos** 身份认证和基于 ACL（Access Control List）的服务访问控制机制** |

#### 11.2 基础知识

- **Hadoop [[RPC]] 采用了 SASL（Simple Authentication and Security Layer，简单认证和安全层）进行安全认证，具体认证方法涉及 DIGEST-MD5 和 **Kerberos** 两种**。

##### 11.2.1 安全认证机制

###### 11.2.1.1 SASL

- **SASL 是一种扩充 C/S 模式验证能力的认证机制**。**它的核心思想是把用户认证和安全传输从应用程序中隔离出来**。
- 例：**SMTP（Simple Mail Transfer Protocol，简单邮件传输协议）在定义之初没有考虑到用户认证问题，现在 SMTP 可使用 SASL 来完成这方面工作**。

**SASL 支持的主要认证方法**：

| 方法 | 说明 |
|---|---|
| **ANONYMOUS** | **无须认证** |
| **PLAIN** | **最简单认证，采用明文传输密码方式** |
| **DIGEST-MD5** | **和 HTTP Digest 兼容的安全机制，基于 MD5，可以提供数据的安全传输层**。**这是方便性和安全性结合得最好的一种方式，也是 SASL 默认采用的方式** |
| **GSSAPI** | **Generic Security Services Application Program Interface（通用安全服务应用程序接口）**。**GSSAPI 本身是一套 API，由 IETF 标准化**。**由于其最主要的实现是基于 **Kerberos** 的，所以一般说到 GSSAPI 都暗指 Kerberos 实现** |

**DIGEST-MD5 的验证过程（重点，必背）**：

1. **使用这种机制，客户端与服务器端共享同一个密钥，而且该密钥不通过网络传输**。
2. **验证过程是从服务器端先提出"质询"（实际上是一组信息）开始**。
3. **客户端使用此"质询"与密钥计算出一个应答**。
4. **不同的"质询"不可能计算出相同的应答；且任何拥有密钥的一方，都可以用相同的"质询"算出相同的应答**。
5. **因此服务器端只需要比较客户端返回的应答与自己算出的应答是否相同，就可以知道客户端所拥有的密钥是否正确**。
6. **由于真正的密钥并没有通过网络进行传输，所以不怕网络窃取**。

> [!warning] 语料笔误标注
> 语料中写作 **`DIGSET-MD5`**，应为 **`DIGEST-MD5`**。

###### 11.2.1.2 JAAS

- **JAAS（Java 认证和授权服务）是 SUN 提出、为了增强 Java 2 安全框架中的功能而提供的编程接口**。**Java 2 安全框架提供的是基于代码源的存取控制方式，而 JAAS 还提供了基于代码运行者的存取控制能力**，因此 **JAAS 是 Java 安全编程的一个重要补充**。
- **JAAS 主要由"认证"和"授权"两大部分组成**：**认证就是简单对一个实体身份进行判断**；**授权则是向实体授予对数据资源和信息访问权限的决策过程**。
- **JAAS 认证通过插件的形式工作**，**这使得 Java 应用程序独立于底层的认证技术，应用程序可以使用新的或经过修改的认证技术而不需要修改应用程序本身**。**应用程序通过实例化一个登录上下文来开始认证过程，这个对象根据配置决定采用哪个登录模块，而登录模块决定了认证技术和登录方式**。
- **一个比较典型的登录方式是提示输入用户名和口令；其他登录方式还有读入并核实声音或采集指纹**。

**JAAS 的核心类分三部分**：

| 类别 | 类 |
|---|---|
| **公共类** | **`Subject`、`Principal`、`Credential`** |
| **认证类** | **`LoginContext`、`LoginModule`、`CallbackHandler`、`Callback`** |
| **授权类** | **`Policy`、`AuthPermission`、`PrivateCredentialPermission`** |

**公共类**：

- **`Subject` 类最关键**。**它代表某个整体的一组相关信息，这个整体可以是一个人或其他对象，而相关信息则包括这个整体的标识（Principal）、公有凭证、私有凭证等**。
- **JAAS 的标识类必须实现 `java.security.Principal` 接口，但凭据类可以是任何对象**。

**`Subject` 类**：

- **JAAS 框架定义"主题"这个术语代表请求源，主题可以是任何实体，如一个人或一项服务**。
- **一旦通过认证，主题就和相关的标识联系在一起**。**标识可以使不同主题之间相互区别**。**一个主题可以具有多个标识**（例如，一个人可以有一个名字和身份证号）。
- **主题也可以拥有与安全相关的属性，这些属性被称为凭据**。**需要特殊保护的凭据（如私钥）存储在私有凭据集合中；而可公开的凭据（如公共证书）则存储在公共的凭据集合中**。

```java
public final class Subject implements java.io.Serializable {
    public Set<Principal> getPrincipals();   // 返回所有标识
    // 以某一主题身份执行 action 实例的 run 方法，如果正常执行，返回 run 方法所返回的对象
    public static <T> T doAs(final Subject subject,
                             final java.security.PrivilegedAction<T> action)
}
```

**`Principal` 类**：**一个 `Principal` 对象可以和一个 `Subject` 对象关联，用于区别不同的主题（Subject）**。**用户自定义的 `Principal` 类必须实现 `Principal` 和 `Serializable` 接口**。**可以用 `Subject` 的 `getPrincipals` 方法得到和更新与一个主题相联系的标识**。

**`Credential` 类**：**通常用于实现一个凭据**。**凭据通常分为两种：公共和私有**。**任何 java 类都能代表凭据，但一般情况建议作为凭据的类应该实现 `Refreshable` 和 `Destroyable` 两个接口** —— **`Refreshable` 接口可以使凭据能自我刷新，而 `Destroyable` 接口提供销毁凭据中内容的功能**。

**认证类的认证步骤（6 步）**：

| 步骤 | 内容 |
|---|---|
| **步骤 1** | **应用程序实例化登录上下文（`LoginContext`）** |
| **步骤 2** | **登录上下文按照输入参数以及配置装入所有相关的登录模块** |
| **步骤 3** | **应用程序调用登录上下文的 `login` 方法** |
| **步骤 4** | **`login` 方法调用所有被装入的登录模块**。**每个模块都试图认证主题，如果认证成功，登录模块就把相关的标识和凭据关联到所认证的主题** |
| **步骤 5** | **登录上下文返回认证状态给应用程序** |
| **步骤 6** | **如果认证成功，应用程序可以从登录上下文中获得被认证的主题** |

| 类 | 作用 |
|---|---|
| **`LoginContext`** | **登录上下文类，给应用程序提供认证主题的基本方法**，**提供了一个独立于底层认证技术的应用程序开发方法**。**登录上下文依照配置决定应用程序采用哪些认证模块，这样认证模块就以插件的形式工作于应用程序底层，而（更换）认证技术不需要修改应用程序** |
| **`LoginModule`** | **使开发者能把不同类型的认证技术以插件的形式加到应用程序中**。**该类最重要的方法是 `login`，它将由登录上下文自动调用，此时登录模块开始认证过程** |
| **`CallbackHandler`** | **登录过程的身份认证方式由用户所编写的 `CallbackHandler` 类决定**。**该类实现既可以提示用户输入用户名和密码，也可以从智能卡得到数据** |

**`CallbackHandler` 的通信过程（3 步）**：

1. **应用程序提供一个 `CallbackHandler` 接口的类，并把该类实例的引用作为创建登录上下文对象时的参数**。
2. **登录上下文接着把 `CallbackHandler` 类传给底层的登录模块**。
3. **登录模块通过这个引用调用它的 `handle` 方法，就可以从用户那获取认证信息，也可把信息传送给用户**。

> **由此可见，底层的登录模块与用户交互的方式完全由应用程序决定的。**

- **JAAS 自带了一些认证机制，包括 Windows NT、LDAP 等**。**Hadoop 采用 Kerberos**。

> [!warning] 语料笔误标注
> 语料中写作 **`Crendential`**（应为 `Credential`）、**`LADP`**（应为 **`LDAP`**）。

##### 11.2.2 Kerberos 介绍

- **Kerberos 是一种网络认证协议，主要用于计算机网络的身份鉴别**。**其特点是用户只需输入一次身份验证信息，就可以凭借此验证获得的票据访问多个服务（SSO）**。
- **Kerberos 认证过程的实现不依赖于主机操作系统的认证**。**它不基于主机地址的信任，也不要求网络上所有主机的物理安全**。**它是通过传统的密码技术执行认证服务**。

**基本概念**：

| 概念 | 说明 |
|---|---|
| **客户端** | **客户端就是用户，也就是请求服务的用户** |
| **服务端** | **向用户提供服务的一方** |
| **密钥分发中心（KDC）** | **存储了所有客户端密码和其他账户信息**，**它接收来自客户端的票据请求，验证其身份并对其授予服务票据**。**KDC 中包含"认证服务"和"票据授权服务"两个服务** |
| **认证服务（AS）** | **负责校验用户身份，如果通过验证，则向用户提供访问票据准许服务器的服务许可票据** |
| **票据授权服务（TGS）** | **负责验证用户的服务许可票据，如果通过验证，则为用户提供访问服务器的服务许可票据** |
| **票据** | **用于在认证服务器和用户请求的服务之间安全传递用户身份，同时也传递一些附加信息** |
| **票据授权票据（TGT）** | **客户访问 TGS 服务器需要提供的票据，目的是为了申请某一个应用服务器的服务许可票据** |
| **服务许可票据** | **客户请求服务时需要提供的票据** |

> [!tip] 一句话类比（原书比喻）
> **认证服务器类似卖"通票（可使用多次的票）"，票据服务器类似"通票兑换（兑换此次使用的票）"**，**减少多次（输入）初始密码被泄露的可能性**。

**Kerberos 认证过程 6 步**：

| 步骤 | 内容 |
|---|---|
| **步骤 1** | **客户端向 KDC 中的认证系统发送服务许可票据请求** |
| **步骤 2** | **KDC 中的认证服务器接收来自客户端的票据请求后，查找对应的数据，如果该用户合法，则为其返回服务许可票据** |
| **步骤 3** | **客户端向 KDC 中的票据许可服务器发送服务票据请求** |
| **步骤 4** | **票据许可服务器检查客户端的服务许可票据是否合法，如果合法，则为之返回服务票据** |
| **步骤 5** | **客户端获取服务许可票据后，向对应服务器请求服务** |
| **步骤 6** | **服务器检查客户端的服务票据是否合法，如果合法，则为之返回服务器认证，从而可安全访问服务器** |

**Hadoop 使用 **Kerberos** 作为安全认证机制。**

#### 11.3 Hadoop 安全机制实现

##### 11.3.1 RPC

> [!abstract] 两大机制
> **Hadoop RPC 安全机制包括：基于 **Kerberos** 和令牌（Token）的身份认证机制 + 基于 ACL 的服务访问控制机制。**

###### 11.3.1.1 身份认证机制

- **Hadoop 中所有 RPC 均采用 SASL**。**SASL 本身不包含认证机制，需由用户指定一个第三方实现**。**Hadoop 将 **Kerberos** 和 DIGEST-MD5 两种认证机制添加到 SASL 中，实现了 RPC 安全认证**。
- **在 Hadoop 中，除了 NameNode，其他服务仅支持 **Kerberos** 认证方法**。

**两种机制**：

| 机制 | 说明 |
|---|---|
| **① Kerberos** | **客户端（如 `JobClient`）获取一个服务票据，然后才可以访问对应的服务器** |
| **② Kerberos + DIGEST-MD5** | **在这种机制中，**Kerberos** 用于在客户端和服务器端之间建立一条安全的网络连接，之后客户端可通过该连接从服务器端获取一个密钥**。**由于该密钥仅有客户端和服务器知道，因此接下来客户端可使用该共享密钥获取服务的认证** |

**使用共享密钥进行安全认证（DIGEST-MD5）的好处（两方面）**：

1. **只涉及认证双方、不涉及第三方应用（KDC），因此安全且高效**；
2. **客户端也可以很方便地将该密钥授权给其他客户端，让其他客户端安全访问该服务**。

**令牌（Token）的结构**：**基于共享密钥生成的安全凭证称为令牌（Token）**。**所有令牌由 `identifier` 和 `password` 组成**，其中 **`identifier` 包含了该令牌中的基本信息**，而 **`password` 是通过 SHA1 作用在 `identifier` 和一个密钥上生成的**。

**三种令牌**：

| 令牌 | 用途 | 关键细节 |
|---|---|---|
| **a. 授权令牌（Delegation Token）** | **主要用于 NameNode 为客户端进行认证** | **当客户端初始访问 NameNode 时，如果通过 **Kerberos** 认证，则 NameNode 会为它返回一个密钥**；**之后客户端只需借助该密钥便可进行 NameNode 认证**。**为了防止重启（导致）密钥丢失，NameNode 将各个客户端对应的密钥持久化保存到镜像中** |
| **b. 数据块访问令牌（Block Access Token）** | **主要用于 DataNode、SecondaryNameNode 和 Balancer 为客户端存储数据块进行认证** | **当客户端向 NameNode 发送文件访问请求时，如果通过 NameNode 认证以及文件访问权限检查，则 NameNode 会将该文件对应的数据块位置信息和数据块访问密钥发送给客户端**；**客户端需凭借数据块访问密钥才可以读取一个 DataNode 上的数据块**。**数据块访问密钥并不会持久化保存到磁盘上**，**默认情况下每隔 10 小时更新一次并通过心跳通知各个组件** |
| **c. 作业令牌（Job Token）** | **用于 TaskTracker 对任务进行认证** | **用户提交作业到 JobTracker 后，JobTracker 会为该作业生成一个作业令牌，并写到该作业对应的 HDFS 系统目录下**。**当该作业的任务调度到各个 TaskTracker 上后，将从 HDFS 上获取作业令牌**。**该令牌可用于任务与 TaskTracker 之间进行相互认证**。**与数据块访问令牌一样，作业令牌也不会持久化保存到内存中；一旦 JobTracker 重新启动，就会重新生成新令牌**。**由于每个作业对应的令牌已经写到 HDFS，所以之前的仍可用** |

> [!note] 三种令牌速记
> | 令牌 | 谁签发 | 给谁用 | 是否持久化 |
> |---|---|---|---|
> | **Delegation Token** | NameNode | 客户端 ↔ NameNode | **是**（保存到镜像） |
> | **Block Access Token** | NameNode | 客户端 ↔ DataNode | **否**，**每 10 小时更新** |
> | **Job Token** | JobTracker | Task ↔ TaskTracker | **否**（重启即重生成，但旧的因写在 HDFS 上仍可用） |

> [!warning] 语料笔误 & 缺失标注
> 1. **语料中"数据库访问密钥"应为"数据块访问密钥"**（前文同一段也写作"数据库访问令牌"，应为"数据块访问令牌"）。
> 2. **语料中"该密钥仅有客户单和服务器知道"应为"客户端"**。
> 3. **语料中"供三种"应为"共三种"**。
> 4. **11.3.1 只讲了"身份认证机制"**，**"基于 ACL 的服务访问控制机制"一节在语料中缺失**（11.3.1 的导语提到了它，但正文未展开）。另 **11.3.2 及后续小节（如任务隔离等）也缺失**。此处如实标注，不伪造。

> [!question] 第 11 章自测
> 1. Hadoop 1.0 之前的三类安全威胁分别是什么？各举 1-2 个具体表现。
> 2. Hadoop 安全机制的 4 条设计原则是什么？
> 3. SASL 支持的 4 种认证方法各是什么？DIGEST-MD5 的质询-应答流程？
> 4. JAAS 的三类核心类各有哪些？认证的 6 步是什么？
> 5. Kerberos 的 KDC / AS / TGS / TGT / 服务许可票据分别是什么？
> 6. Kerberos 认证 6 步过程？
> 7. Hadoop 的三种令牌分别解决什么问题？哪些持久化、哪些不持久化？
> 8. 为什么说"Kerberos + DIGEST-MD5"比纯 Kerberos 更高效？

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> **第 1 章 环境搭建**
> 1. 三种部署模式的守护进程数、JVM 数、文件系统分别是什么？默认模式是哪个？
> 2. `masters` 与 `slaves` 各决定哪些守护进程？50030 / 50070 / 9000 / 9001 分别是谁的端口？
> 3. `hadoop-daemon.sh` 与 `hadoop-daemons.sh` 的区别与适用对象？
> 4. 启动/停止的顺序（整体与子系统两个层面）？
> 5. WordCount 报"输出目录已存在"是谁抛的？
>
> **第 2 章 设计原理与架构**
> 6. "分布式计算框架 = 编程模型 + 运行时环境"，1.x 运行时环境由哪两类服务组成？
> 7. MapReduce 对外提供哪 5 个可编程组件？分别补上伪代码缺的哪一步？
> 8. Map 输出写哪里？Reduce 输出写哪里？副作用是什么？
> 9. split 与 block 的区别？谁决定 Map Task 个数？
> 10. slot 是什么？Map slot 与 Reduce slot 能混用吗？会带来什么问题？
> 11. 作业生命周期 5 步？`JobInProgress` / `TaskInProgress` 各自何时创建？
>
> **第 3 章 编程模型**
> 12. 新旧 API 的包名？为什么要把接口改成抽象类？
> 13. 两个 `splitSize` 公式分别是什么（旧 / 新）？
> 14. `FileInputFormat` 的 host 选择算法？为什么 split > block 会破坏本地性？
> 15. side-effect file 与推测执行的关系？`OutputCommitter` 由哪个参数指定？
> 16. `HashPartitioner` 中 `& Integer.MAX_VALUE` 的作用？
> 17. `TotalOrderPartitioner` 全排序三步？效率取决于什么？
> 18. Streaming 与 Pipes 的通信方式？Streaming 为何默认不支持二进制？
> 19. `ChainMapper.addMapper` 的 8 个参数？第 7 个参数为何存在？
>
> **第 4 章 RPC**
> 20. Hadoop 为何不用 RMI？RPC 的四个组成层？
> 21. Reactor 模式下 Listener / Reader / Handler / Responder 各几个线程、监听什么事件？
> 22. MapReduce 的 6 个通信协议？哪 2 个是框架内部的？
> 23. `heartbeat` 返回值里几种 `TaskTrackerAction`？
> 24. Task 多久 `statusUpdate` 一次？什么时候改用 `ping`？完成时的三段式调用顺序？
>
> **第 5 章 作业提交与初始化**
> 25. 提交与初始化的 4 步？为什么文件必须传 HDFS？
> 26. `bin/hadoop jar` 最终跑哪个类？`RunJar` 做了什么？为何不配 `mapred.job.tracker` 会跑本地？
> 27. `job.split` 与 `job.splitmetainfo` 分别给谁用？`mapred.submit.replication` 默认多少？
> 28. `JobTracker.submitJob` 的 4 件事？为何初始化交给 TaskScheduler？
> 29. 作业被分解成哪 4 种任务？Reduce 何时开始启动？
>
> **第 6 章 JobTracker**
> 30. 三层多叉树是哪三层？成功如何判定？
> 31. JobTracker 启动的 4 个后台线程？两个"10 分钟"分别判什么？
> 32. 5 种 `TaskTrackerAction`？辅助型任务的选择顺序？
> 33. 作业状态机与任务状态机的关键转换各 5 条？
> 34. Failed Task 与 Killed Task 的两点区别？
> 35. 灰名单的 3 个判定条件？黑名单与 Exclude list 的两点区别？
> 36. 磁盘容错里 JobTracker 的估算公式与 `×2` 的含义？
> 37. 推测执行 3 代算法的核心思想？LATE 的 3 个参数默认值？
> 38. Map Task 选择的 6 步 + 短路规则？三级调度模型？
>
> **第 7 章 TaskTracker**
> 39. TaskTracker 对上/对下各用什么协议、扮演什么角色？
> 40. 单次心跳 5 步？`DENIED` / `STALE` 何时返回？
> 41. 带外心跳的两个参数与收缩公式？
> 42. 健康脚本如何判定"不健康"？4 个配置参数？
> 43. 任务提交 2PC 的 6 步？谁扮演协调者？
> 44. 杀死任务的 6 步？为何 JobClient 拿不到确认？
> 45. `<localizing, localized>` 如何变化？为何这样设计？
> 46. `JvmManager` 的三条约束与"启动 JVM 的 3 步决策"？JVM ID 构成？
>
> **第 8 章 Task 运行**
> 47. 为何用 pull 模型？为何用 Jetty？
> 48. IFile 记录格式？Hadoop 快排的 4 项优化？
> 49. Reduce 进度树（1/3 + Shuffle 的 1/M）？
> 50. `TaskReporter` 何时汇报？如何防止"慢记录"被误杀？
> 51. Map Task 5 阶段？`MapOutputBuffer` 三个环形缓冲区各存什么？
> 52. Spill 的 3 步？排序先按什么后按什么？
> 53. Reduce Task 5 阶段？Shuffle 内存占堆多少？多大分片可放内存？
> 54. 为何要混洗 TaskTracker Host？Sort 与 Reduce 如何并行？
> 55. "Slot Hoarding" 是什么？两种解决方案？
>
> **第 9-11 章 调优 / 调度 / 安全**
> 56. 管理员调优四部分？Linux 侧三个调优项与内核参数？
> 57. 任务数目过多/过少各有什么后果？
> 58. `DistributedCache` 两种方式哪种效率高？为什么？
> 59. 多用户调度器的两种设计思路与各自代表？
> 60. HOD 的 7 步与 3 个缺点？
> 61. Capacity Scheduler 的 5 个特点？作业初始化 3 步？三级选择策略？
> 62. 多层队列的空闲资源共享优先顺序（以 C11 为例）？
> 63. Hadoop 1.0 之前的三类安全威胁？
> 64. DIGEST-MD5 的质询-应答流程？Kerberos 的 6 步认证？
> 65. 三种令牌的签发者、用途与是否持久化？
>
> **跨章综合（最难，务必能口述）**
> 66. 从敲下 `hadoop jar` 到 reduce 输出落 HDFS，完整调用链能一口气说下来吗？（shell → RunJar → main → JobClient → 上传 HDFS → 生成 split 文件 → RPC submitJob → JobInProgress → initJob → 创建 4 类 TaskInProgress → TaskTracker 心跳 → assignTasks → 三级选择 → LaunchTaskAction → 作业/任务本地化 → 启动 JVM（Child）→ MapTask 5 阶段 → Shuffle → Sort → Reduce → CommitTaskAction 2PC → Cleanup Task → SUCCEEDED）
> 67. 哪些地方"一定会重跑"？哪些"不用重跑"？（map 输出无副本 → TaskTracker 死亡后该节点已完成 map 要重跑；reduce 输出在 HDFS → 不用重跑）
> 68. 推测执行、坏记录跳过、任务提交 2PC 三者之间如何互斥/协作？

## 相关笔记

- [[MapReduce]]
- **JobTracker**
- **TaskTracker**
- **InputSplit**
- **Shuffle**
- **作业调度**
- **Kerberos**
- [[RPC]]
- **HDFS**
- **YARN**
- **Hadoop**
- [[分布式系统]]
- **分布式排序**
- **两阶段提交**

