---
title: Hadoop YARN
source: "Hadoop YARN（第2、3、4、5章语料合并）"
author: "董西成"
tags:
  - 大数据/ Hadoop
  - 大数据/资源调度
  - YARN
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 95607
---

# Hadoop YARN

> [!abstract] 全书主线（已纳入章节）
> 一条主线：**为什么要有 **YARN**（第 2 章）→ YARN 用什么底层库搭起来（第 3 章）→ 用户怎么写一个跑在 YARN 上的程序（第 4 章）→ **ResourceManager** 内部到底怎么实现的（第 5 章）**。
> 核心命题只有一个：**把 MRv1 里 JobTracker 的「资源管理」和「作业控制」两个职责拆开**——资源管理上提成全局的 **ResourceManager**，作业控制下放给每个应用独有的 **ApplicationMaster**。这一拆，Hadoop 就从"只能跑 MapReduce"变成了"能跑任何计算框架"的**弹性计算平台**。
> 拆分的落地载体是 **Container**（把内存/CPU/磁盘/网络封装在一起的动态资源单位）和 **5 个 RPC 协议**（组件间"大动脉"）。

> [!warning] 未纳入源文件（重要，避免误以为丢失）
> 本书**第 1 章**（环境准备 / 源码编译与阅读环境搭建等）**未纳入本次语料**，因此本笔记从**第 2 章**开始。
> 语料来源为 4 个抽取文件：第 2 章（8 384 字符）、第 3 章（27 929 字符）、第 4 章（24 765 字符）、第 5 章（34 529 字符），合计 95 607 字符。
> 另外：语料为文本抽取件，**无页码标记**，故标题只保留章节编号，不附页码。

---

## 目录概览

| 章节 | 主题 | 一句话 |
|---|---|---|
| 第 2 章 | YARN 设计理念和基本架构 | 为什么要拆 JobTracker、拆成什么、怎么通信、怎么跑 |
| 第 3 章 | YARN 基础库 | 支撑 YARN 的底层轮子：Protocol Buffers、RPC、服务库、事件库、状态机 |
| 第 4 章 | YARN 应用程序设计方法 | 怎么写 **ApplicationMaster**：`Client` → `AM` → `ClientRMProxy`、AM-RM 交互流程 |
| 第 5 章 | **ResourceManager** 剖析 | RM 内部：事件驱动状态机、AMLivelinessMonitor、调度器（FIFO/Capacity/Fair）、资源抢占 |

## 第一部分 YARN 设计理念与基本架构

### 第 2 章 YARN 设计理念和基本架构

> [!tip] 本章定位
> 全书的"为什么要这样设计"章。读完应该能回答三个问题：**MRv1 哪里烂？YARN 怎么改？YARN 长什么样？**
> 如果只能记一张图，记 2.4.1 的组件结构图（Client / **ResourceManager** / **NodeManager** / **ApplicationMaster** / **Container**）；如果只能记一段话，记 2.5 的 8 步工作流程。

#### 2.1 YARN 产生背景

##### 2.1.1 MRv1 的局限性

MRv1（Hadoop 1.0 中的 MapReduce）有 **4 个硬伤**，每一个都直接指向 YARN 的一个设计决策：

| 局限 | 具体表现 | YARN 的对策 |
|---|---|---|
| **扩展性差** | `JobTracker` **同时兼备资源管理和作业控制**两个功能，成为系统最大瓶颈，严重制约集群扩展性 | 拆成两个**独立进程**：**ResourceManager**（管资源）+ **ApplicationMaster**（管一个作业） |
| **可靠性差** | master/slave 架构，master **单点故障**，一旦挂掉整个集群不可用 | 资源管理全局唯一但职责变轻；作业控制**下放到每个应用各自的 AM**，AM 挂了只影响一个应用 |
| **资源利用率低** | 基于 **slot** 的粗粒度分配：① 一个任务通常用不完一个 slot 的资源，且**别的任务也用不了剩余部分**；② slot 分为 **Map slot 和 Reduce slot 且互不共享** —— 作业刚提交时只跑 Map Task，**Reduce slot 全部闲置** | 引入 **Container**：**动态**资源分配单位，按需生成；不再区分 Map/Reduce 槽位 |
| **无法支持多种计算框架** | 除 MapReduce 外还出现了**内存计算（Spark）、流式计算（Storm/S4）、迭代式计算**框架，MRv1 一概不支持 | 把资源管理抽象成**通用系统 YARN**，任何框架只要实现 YARN 的对外接口即可运行 |

> [!note] 核心考点：范式的转移
> **MRv2 = YARN + 重写运行时环境的 MapReduce**。下一代 MapReduce 的核心从"单一计算框架 MapReduce"转移为"**通用的资源管理系统 YARN**"。
> 换句话说：**MapReduce 从"主角"变成了"跑在 YARN 上的一个普通应用"。**

**软件栈对比（图 2-1，必背对比）**：

```
以 MapReduce 为核心（Hadoop 1.0）          以 YARN 为核心（Hadoop 2.0）
┌──────────┬────────┬────────────┐        ┌───────────┬────────┐
│MapReduce │ Spark  │ 其他框架…  │        │MapReduce  │ Spark  │ 其他计算框架
├──────────┴────────┴────────────┤        ├───────────┴────────┴──────────┤
│   YARN / Mesos（可插拔替换）    │        │          YARN                  │
└────────────────────────────────┘        └────────────────────────────────┘
```

| 对比维度 | 以 MapReduce 为核心 | 以 **YARN** 为核心 |
|---|---|---|
| 可替换的是谁 | **YARN 是可插拔的**（可以用 Mesos 代替） | 计算框架是可插拔的 |
| 接口改变的影响 | **一旦 MapReduce 接口改变，所有资源管理系统的实现都要跟着改** | 所有框架都去**实现 YARN 定义的对外接口**，YARN 本身不动 |
| 生态后果 | 难以形成生态 | Hadoop 2.0 可以打造**以 YARN 为核心的生态系统**（并包含支持 NameNode 横向扩展的 HDFS） |

> [!warning] 易错点：别把"谁依赖谁"记反
> 左图（MR 为核心）是**资源管理器去适配计算框架**；右图（YARN 为核心）是**计算框架去适配资源管理器**。YARN 之所以能统一生态，靠的是**把接口反转过来**——**接口定义在 YARN 一侧，框架是被动实现方**。

##### 2.1.2 轻量级弹性计算平台

**背景**：数据密集型应用的计算框架不断涌现——离线处理 MapReduce、在线处理 Storm、迭代计算 Spark、流式处理 S4，每种只解决一类问题。一家公司往往**同时采用多种框架**（例：搜索引擎公司用 MapReduce 建网页索引、用 Spark 做自然语言处理/数据挖掘、用 MPI 跑性能要求高的数据挖掘算法）。

**共享集群模式（"轻量级弹性计算平台"）的三大好处**：

| 好处 | 说明 |
|---|---|
| **资源利用率高** | 若"一种框架一个集群"，由于各集群的应用数量与资源需求**不均衡**，某段时间 A 集群紧张、B 集群空闲；共享集群让多种框架**共享资源**，利用更充分 |
| **运维成本低** | 少数管理员即可管理多个框架（不用维护 N 套集群） |
| **数据共享** | 数据量增大后，**跨集群数据移动**耗时且成本高；共享集群大幅减少跨集群数据移动 |

- **隔离手段**：共享集群必须用资源隔离机制（如 **cgroups**）对各个任务进行隔离，否则互相干扰。
- **定位**：**YARN** 实际上就是一个**弹性计算平台**，目标是朝**多框架统一管理**的方向发展。

> [!info] 建议复习原书图表：第 2 章「轻量级弹性计算平台示意」
> 核心结论：**多种计算框架 + 公共集群 + 统一资源使用 + cgroups 隔离 = 轻量级弹性计算平台**。这张图传达的是"**为什么需要一个统一的资源管理层**"，而不是某个具体框架的用法。

#### 2.3 YARN 基本设计思想

> [!warning] 原文编号缺口
> 语料中 **2.2 节缺失**（2.1.2 之后直接跳到 2.3），此处如实标注，未做补写。

##### 2.3.1 基本框架对比

| 版本 | 组成 | 问题 |
|---|---|---|
| **Hadoop 1.0** | `JobTracker` = **资源管理（由 `TaskScheduler` 实现）+ 作业控制** 两部分合在一个进程里 | 赋予 `JobTracker` 过多功能 → **负载过重** → 可扩展性差、资源利用率低；且**未能把资源管理功能与应用程序相关功能分开** → 难以支持多种计算框架 |
| **MRv2** | 拆成**两个独立进程**：① 资源管理与具体应用程序无关，负责整个集群资源管理；② **每个作业一个作业控制进程**，只负责管理**一个**作业 | 职责分离，负载分散 |

> [!note] 核心结论
> 从资源管理角度看，**MRv2 框架实际衍生出一个资源统一管理平台 YARN**。
> 它使 Hadoop **不再局限于支持 MapReduce 一种计算模型**，而是可融入**无限多**计算框架，并对这些框架**统一管理和调度**。

##### 2.3.2 编程模型对比

MRv1 由**三部分**组成，MRv2 的改造策略是"**能重用的重用，该重写的重写**"：

| 组成部分 | 内容 | MRv2 如何处理 |
|---|---|---|
| **编程模型** | 新旧两套 API | **重用** |
| **数据处理引擎** | `MapTask` + `ReduceTask` | **重用** |
| **运行时环境** | 一个 `JobTracker` + 若干个 `TaskTracker` | **完全重写**（由 **YARN** 和 **ApplicationMaster** 分担） |

**兼容性细节（易错，必背）**：

| 用哪套 API 写的程序 | 在 MRv2 上能否直接跑 |
|---|---|
| MRv1 **旧 API** | ✅ **可以**，直接使用之前的 Jar 包即可运行 |
| MRv1 **新 API** | ❌ **不可以**，需要使用 MRv2 编程库**重新编译**，并修改**不兼容的参数和返回值** |

> [!warning] 易错点：MRv2 的向后兼容是"半兼容"
> 书上原话：MRv2 本身做了改进和优化，**在向后兼容性方面存在不少问题**。"重用编程模型和数据处理引擎"**不等于**"旧程序都能直接跑"——**旧 API 可以直接跑，新 API 反而要重新编译**。这个反直觉结论经常考。

**运行时环境的职责切分**：

- **YARN**：**专管**资源管理和调度。
- **ApplicationMaster**：负责与具体应用程序相关的**任务切分、任务调度和容错**。

#### 2.4 YARN 基本架构

**基本思想（一句话）**：把 MRv1 中的 `JobTracker` 拆成两个独立的服务——**一个全局的资源管理器 ResourceManager** 和 **每个应用程序特有的 ApplicationMaster**。

##### 2.4.1 YARN 基本组成结构

**YARN** 总体上仍是 **Master/Slave 架构**：**ResourceManager** 为 Master，**NodeManager** 为 Slave。

**提交一个应用程序的完整链路**：

1. 用户提交应用程序时，需要**提供一个用以跟踪和管理这个应用的 ApplicationMaster**。
2. AM 负责向 RM **申请资源**。
3. AM 要求 **NodeManager** **启动**可以占用一定资源的任务。
4. 由于**不同的 AM 被分布到不同节点**，它们之间**不会互相影响**。

> [!info] 建议复习原书图表：第 2 章「YARN 基本组成结构图」
> 图中有 **3 类 Client**、1 个 RM、多个 NM，以及两个计算框架各自的 AM（`MR AppMstr` 和 `MPI AppMstr`），Container 里跑着 `Map Task` / `Reduce Task` / `MPI Task`。
> 核心结论：**同一套 RM+NM 之上，可以同时存在多个异构的 AM**——这就是"支持多种计算框架"在架构图上的体现。

**① **ResourceManager**（RM）—— 全局资源管理器**

RM 由**两个组件**构成：

| 组件 | 职责 | 边界（重要） |
|---|---|---|
| **调度器（Scheduler）** | 根据**容量、队列等限制条件**（每个队列分配一定资源、最多执行一定数量作业等），把系统资源分配给各个正在运行的应用程序 | 是**"纯调度器"**：**不做任何与具体应用程序相关的工作**——不负责监控/跟踪应用执行状态，**不负责重启**因应用失败或硬件故障产生的失败任务（这些交给 AM）；**可插拔**，可重新实现 |
| **应用程序管理器（Applications Manager，ASM）** | 负责整个系统中所有应用程序：**应用程序提交**、**与调度器协商以启动 AM**、**监控 AM 运行状态并在失败时重新启动** | — |

- **资源分配单位**：用一个抽象概念**资源容器 Container** 表示。Container 是**动态**资源分配单位，把**内存、CPU、磁盘、网络**等资源**封装在一起**，从而限定每个任务使用的资源量。

**② **ApplicationMaster**（AM）—— 每应用独有**

用户提交的**每个应用程序均包含一个 AM**。四大功能：

| 功能 | 说明 |
|---|---|
| a. 与 RM 调度器协商以获取资源 | 资源用 **Container** 表示 |
| b. 将得到的资源进一步分配给内部任务 | 二次分配 |
| c. 与 NM 通信以启动/停止服务 | — |
| d. 监控所有任务运行状态 | 任务运行失败时**重新为任务申请资源以重启** |

**YARN 自带的两个 AM 实现**：

| AM 实现 | 用途 |
|---|---|
| `distributedshell` | 用于**演示 AM 编写方法**的实例程序：申请一定数目的 Container 并运行一个 shell 命令 |
| `MRAppMaster` | 运行 **MapReduce** 应用程序的 AM |

**③ **NodeManager**（NM）—— 每节点资源和任务管理器**

- 一方面：**定时向 RM 汇报**本节点上的**资源使用情况**和**各个 Container 的运行状态**。
- 另一方面：**接收并处理来自 AM 的 Container 启动/停止请求**。

**④ **Container** —— 资源抽象**

- 封装了**某个节点上的多维度资源**。
- YARN 会为**每个任务分配一个 Container**，且**该任务只能使用该 Container 中描述的资源**。
- 它是**动态划分**的，**根据应用程序需要生成**。

> [!warning] 易错点：Container 的三个"定"
> ① **动态**（不是 slot 那种静态固定槽位）；② **多维**（内存+CPU+磁盘+网络，不是只有内存）；③ **限定**（任务只能用 Container 描述的资源，超了就被杀）。
> 把 Container 类比成"**按需生成的资源信封**"更好记。

##### 2.4.2 YARN 通信协议

**总原则**：**RPC 协议是连接各大组件的"大动脉"**。在 YARN 中，**任何两个相互通信的组件之间仅有一个 RPC 协议**；对于任何一个 RPC 协议，通信双方**一端是 Client、另一端是 Server**，且 **Client 总是主动连接 Server 的**。

**5 个主要 RPC 协议（必背表）**：

| # | 通信双方 | 协议名 | 用途 |
|---|---|---|---|
| ① | `JobClient`（作业提交客户端） ↔ RM | **`ApplicationClientProtocol`** | 提交应用程序、查询应用程序状态等 |
| ② | `Admin`（管理员） ↔ RM | **`ResourceManagerAdministrationProtocol`** | 更新配置文件，如**节点黑名单、用户队列权限**等 |
| ③ | AM ↔ RM | **`ApplicationMasterProtocol`** | AM 向 RM **注册和撤销自己**，并为各个应用**申请资源** |
| ④ | AM ↔ NM | **`ContainerManagementProtocol`** | AM 要求 NM **启动或停止 Container**，获取各 Container 使用状态等 |
| ⑤ | NM ↔ RM | **`ResourceTracker`** | NM 向 RM **注册**，并**定时发送心跳**汇报当前节点资源使用情况和 Container 运行情况 |

> [!note] 记忆锚点
> 只有 **5 条线**，且**每条线一个协议**。按"谁主动"记：③④ 都是 **AM 主动**（AM 是 Client），⑤ 是 **NM 主动**（心跳），①② 都是 **外部主动打 RM**（RM 是 Server）。
> **RM 在 ①②⑤ 中是 Server，在 ③ 中也是 Server**——**RM 几乎永远是 Server 端**，唯一例外是 RM 自己作为心跳接收方那一条也是 Server。**AM 则既是 Server（对 Task）又是 Client（对 RM/NM）。**

**序列化框架**：为提高 Hadoop 的**向后兼容性和不同版本之间的兼容性**，YARN 中的序列化框架采用 **Google 的 Protocol Buffers**。

> [!warning] 易错点：为什么不用 Hadoop 自带的 Writable？
> 因为 Writable **对跨版本兼容性支持差**；Protocol Buffers 支持**字段可选、向后/向前兼容**（加字段不影响老版本解析）。YARN 要支撑"多版本客户端连多版本集群"，所以必须换掉。

#### 2.5 YARN 工作流程

**两类应用程序**：

| 类型 | 定义 | 例子 |
|---|---|---|
| **短应用程序** | 一定时间内（秒级、分钟级或小时级；天级或更长也存在但**非常少**）**可运行完成并退出** | **MapReduce 作业**等（**直接运行数据处理程序**） |
| **长应用程序** | **永不终止**的程序，通常是一些**服务**，本身作为框架**对外提供编程接口**供用户使用 | **Storm Service、HBase Service**（**用于部署服务，服务之上再运行数据处理程序**） |

> [!note] 核心考点
> 两类应用**用途完全不同**（一个直接跑数据处理，一个部署服务），但**运行在 YARN 上的流程是相同的**。

**两阶段运行模型**：

- **第一阶段**：启动 **ApplicationMaster**。
- **第二阶段**：由 AM **创建应用程序、为它申请资源、并监控它的整个运行过程直到完成**。

**8 步工作流程（必背，按序默写）**：

| 步骤 | 内容 |
|---|---|
| **步骤 1** | 用户向 YARN 提交应用程序，其中包括 **ApplicationMaster 程序、启动 AM 的命令、用户程序**等 |
| **步骤 2** | **ResourceManager** 为该应用程序**分配第一个 Container**，并与之对应的 **NodeManager** 通信，要求它在这个 Container 中**启动应用程序的 AM** |
| **步骤 3** | AM 首先**向 RM 注册**（这样用户可以直接通过 RM 查看应用程序的运行状态），然后它将为各个任务**申请资源，并监控运行状态直到运行结束**，即**重复步骤 4~7** |
| **步骤 4** | AM 采用**轮询的方式**通过 RPC 向 RM **申请和领取资源** |
| **步骤 5** | 一旦 AM 申请到资源，便与对应的 NM 通信，**要求它启动任务** |
| **步骤 6** | NM 为任务**设置好运行环境**（包括环境变量、JAR 包、配置文件等）后，**将任务启动命令写到一个脚本中，并通过运行该脚本来启动任务** |
| **步骤 7** | 各个任务通过 RPC **向 AM 汇报自己的状态和进度**，让 AM 随时掌握各个任务运行状态，**从而在任务失败时重新启动任务** |
| **步骤 8** | 应用程序运行完成后，AM 向 RM **注销并关闭自己** |

```mermaid
flowchart TD
    C[Client] --"1 提交应用"--> RM[ResourceManager]
    RM --"2 分配第1个Container"--> NM1[NodeManager]
    NM1 --"2 启动"--> AM[ApplicationMaster]
    AM --"3 注册 / 7 状态"--> RM
    AM --"4 轮询申请资源"--> RS[Resource Scheduler]
    RS --"4 分配"--> AM
    AM --"5 要求启动任务"--> NM2[NodeManager]
    NM2 --"6 写脚本并启动"--> T1[Map Task / Container]
    NM2 --"6 写脚本并启动"--> T2[Reduce Task / Container]
    T1 --"7 汇报状态"--> AM
    T2 --"7 汇报状态"--> AM
    AM --"8 注销关闭"--> RM
```

> [!question] 自测
> 1. 步骤 4 为什么说"**轮询**"？—— AM 不是被 RM 推送资源，而是**主动周期性向 RM 拉取**；这意味着资源获取有**延迟**，AM 需要能容忍这个延迟。
> 2. 步骤 6 为什么要"**写脚本再执行**"？—— 因为任务运行环境（环境变量、JAR、配置）差异大，用脚本统一封装启动命令，可以让**启动逻辑与 NM 解耦**，也便于失败重试和日志归集。

#### 2.6 多角度理解 YARN

##### 2.6.1 并行编程

**类比：**YARN** 可看做一个"云操作系统"**。

| 传统多线程编程 | YARN 编程模型 |
|---|---|
| OS | **YARN** |
| 主线程（main thread） | **ApplicationMaster** |
| 子线程（child thread） | **Task** |
| `OS` create 主线程，主线程 create 子线程 | **YARN 启动 AM，AM 再 create 各 Task** |

- AM（相当于**主线程**）负责：**数据切分、任务分配、启动和监听**。
- 由 AM 启动的各个 Task（相当于**子线程**）**仅负责自己的计算任务**。

> [!note] 这个类比的价值
> 它说明 YARN 是**集群上的分布式并行编程**：单机里 OS 管线程、线程管活儿；集群里 YARN 管 AM、AM 管 Task。**层级一一对应**。

##### 2.6.2 资源管理系统

**资源管理系统的定义（3 个动词）**：

1. **抽象**：对集群中各类资源进行抽象（→ **Container**）；
2. **分配**：根据各个应用程序或服务的要求，按照一定的**调度策略**把资源分配给它们使用；
3. **隔离**：同时需采用一定的**策略隔离机制**，防止应用程序或服务之间因**抢占资源互相干扰**（→ cgroups）。

> [!note] 核心结论
> **YARN** 相当于一个**资源管理系统**。引入 YARN 后，各种计算框架**可发挥自己的优势**（Spark 管内存计算、Storm 管流式），**并由 YARN 进行统一管理**。
> 分工是：**框架管"怎么算"，YARN 管"给多少资源"。**

> [!question] 第 2 章自测（合上书能答出来才算过关）
> 1. MRv1 的 4 个局限性分别是什么？各自对应 YARN 的哪个设计改进？
> 2. Map slot 和 Reduce slot 为什么会导致资源浪费？（提示：作业刚提交时）
> 3. "以 MapReduce 为核心" vs "以 YARN 为核心"，**接口依赖方向**有何不同？
> 4. MRv2 重用了 MRv1 的哪两部分？重写了哪一部分？
> 5. 用 MRv1 **旧 API** 和**新 API** 写的程序，在 MRv2 上分别是什么待遇？
> 6. RM 的两个组件是什么？为什么说 Scheduler 是"纯调度器"？
> 7. AM 的四大功能？YARN 自带哪两个 AM 实现？
> 8. Container 与 slot 的本质区别（至少 3 点）？
> 9. 5 个 RPC 协议的名称与通信双方，一个不落地说出来。
> 10. YARN 的序列化框架是什么？为什么？
> 11. 短应用与长应用的定义与例子？它们的运行流程是否相同？
> 12. YARN 工作流程 8 个步骤，按序复述。
> 13. "云操作系统"类比中，OS / 主线程 / 子线程分别对应 YARN 的什么？

### 第 3 章 YARN 基础库

> [!tip] 本章定位
> "**造轮子**"章——YARN 是用哪几个底层库搭起来的。读完要能说清 **5 个基础库**各自解决什么问题：
> **序列化**（Protocol Buffers / Avro）→ **通信**（RPC 库）→ **对象管理**（服务库）→ **对象协作**（事件库）→ **状态描述**（状态机库）。
> 这 5 个库贯穿后面所有章节：**RM、NM、MRAppMaster 全都是 `CompositeService` + `AsyncDispatcher` + `StateMachine`**。这一章没读懂，第 5 章的 RM 剖析会看不懂。

#### 3.1 概述

> [!note] 核心论点
> **YARN 的基础库设计直接决定了 YARN 的稳定性和扩展性。** 基础库主要有 5 类：

| # | 基础库 | 在 YARN 中的角色 | 关键事实 |
|---|---|---|---|
| ① | **Protocol Buffers** | 序列化框架 | Google 开源，**平台无关、高性能、兼容性好**；默认情况 YARN 用它做 RPC 参数的序列化/反序列化；相比 `Writable`，**性能和扩展性提高很多** |
| ② | **Apache Avro** | 日志序列化 + 未来的 RPC 备选 | Hadoop 的一种 RPC 框架，**平台无关、支持动态模式（无需编译）**；目前 YARN 采用 **Avro 记录 MapReduce 应用程序日志**（用于**故障后应用程序恢复**）；**今后可能代替 Protocol Buffers 作为 RPC 辅助库**（至少会作为一个可选方案） |
| ③ | **RPC 库** | 远程过程调用 | YARN **仍采用 MRv1 中的 RPC 库**，但其中采用的**默认序列化方法被替换成了 Protocol Buffers** |
| ④ | **服务库和事件库** | 对象管理 + 模块协作 | YARN 将**所有的对象服务化**，以便统一管理（创建、销毁等）；而服务之间采用**事件机制**通信，**不再使用 MRv1 中基于函数的方式** |
| ⑤ | **状态机库** | 对象状态描述 | 状态机 = 表示**有限个状态**以及**状态之间转移和动作**等行为的数学模型。YARN 中很多对象（**作业、任务、Container** 等）都由若干状态组成，事件发生时状态发生转移；YARN 采用**有限状态机**描述它们。引入后**相比 MRv1，YARN 代码结构更加清晰易懂** |

> [!warning] 记住这个"为什么"
> ④ 和 ⑤ 是 YARN 相比 MRv1 **代码质量提升**的关键：**服务化**统一生命周期，**事件化**解耦模块，**状态机化**显式描述状态转移。三者的组合就是第 5 章 RM 的全部骨架。

#### 3.2 YARN 序列化框架

> [!warning] 原文编号缺口
> 语料中 **3.2 的引言段与 3.3、3.3.1~3.3.6 节缺失**（3.2.2 之后直接跳到 3.3.7），此处如实标注，未做补写。

##### 3.2.1 Protocol Buffers

**是什么**：一种**轻便高效的结构化数据存储格式**，可用于结构化数据**序列化/反序列化**。很适合做**数据存储或 RPC 的数据交换格式**，常用作**通信协议、数据存储**等领域中与语言无关、平台无关、可扩展的序列化数据格式。

**对比 XML 的 5 个优点（数值必背）**：

| 优点 | 具体数值/说明 |
|---|---|
| 平台无关、语言无关 | — |
| **高性能** | **解析速度是 XML 的 20~100 倍** |
| **体积小** | **文件大小是 XML 的 1/10 ~ 1/3** |
| 使用简单 | — |
| 兼容性好 | — |

**编写 Protocol Buffers 应用的三步**：

1. **定义消息格式文件**，通常以 `.proto` 作为扩展名。
2. 使用 Google 提供的 **Protocol Buffers 编译器**生成特定语言（目前支持 **C++、Java、Python** 三类）的代码文件。
3. 使用 Protocol Buffers 库提供的 **API** 编写应用。

**示例 ①：`person.proto`**

```protobuf
package tutorial;                                // 自定义的命名空间
option java_package = "com.example.tutorial";    // 生成文件的包名
option java_outer_classname = "PersonProtos";    // 类名

message Person {                                 // 待描述的结构化数据
  required string name = 1;                      // required 表示这个字段不能为空
  required int32 id = 2;                         // 数字 "2" 表示字段的数字别名
  optional string email = 3;                     // optional 表示该字段可为空

  message PhoneNumber {                          // 内部 message
    required string number = 1;
    optional int32 type = 2;
  }
  repeated PhoneNumber phone = 4;
}
```

> [!note] 三个字段修饰符（必背）
> `required`（不能为空）/ `optional`（可为空）/ `repeated`（可重复，即数组）。
> 等号后的**数字是字段的数字别名（tag）**，不是默认值——**这个数字一旦发布就不能随便改**，否则破坏兼容性。

**示例 ②：编译命令**

```bash
protoc -I=. --java_out=. person.proto    # . 代表当前目录
```

**示例 ③：Java API 使用（写文件再读回）**

```java
public class ProtocolBufferExample {
  public static void main(String[] args) {
    Person person1 = Person
        .newBuilder()
        .setName("Dong Xicheng")
        .setEmail("dongxicheng@yahoo.com")
        .setId(11111)
        .addPhone(Person.PhoneNumber.newBuilder()
            .setNumber("15110241024").setType(0))
        .addPhone(Person.PhoneNumber.newBuilder()
            .setNumber("01025689654").setType(1))
        .build();
    try {
      FileOutputStream output = new FileOutputStream("d:/example.txt");
      person1.writeTo(output);
      output.close();
    } catch (Exception e) {
      System.out.println("Write Error ！ ");
    }
    try {
      FileInputStream input = new FileInputStream("d:/example.txt");
      Person person2 = Person.parseFrom(input);
      System.out.println("person2:" + person2);
    } catch (Exception e) {
      System.out.println("Read Error!");
    }
  }
}
```

> [!warning] 易错点：Protocol Buffers 只管序列化，不管 RPC
> 书中原话：**Protocol Buffers 也提供了 RPC 函数的定义方法，但并未给出具体实现**，而 YARN 则**采用了 MRv1 中的 Hadoop RPC 库**。
> 也就是说 **YARN = Protocol Buffers（序列化）+ Hadoop RPC（函数调用）** 的拼装，不是全盘使用 protobuf RPC。

**YARN 中所有 RPC 协议均使用 Protocol Buffers 定义（必背清单）**：

| `.proto` 文件 | 定义的协议 / 内容 |
|---|---|
| `applicationmaster_protocol.proto` | AM ↔ RM 的 **ApplicationMasterProtocol** |
| `applicationclient_protocol.proto` | `JobClient` ↔ RM 的 **ApplicationClientProtocol** |
| `containermanagement_protocol.proto` | AM ↔ NM 的 **ContainerManagementProtocol** |
| `resourcemanager_administration_protocol.proto` | Admin ↔ RM 的 **ResourceManagerAdministrationProtocol** |
| `yarn_protos.proto` | **各个协议 RPC 的参数** |
| `ResourceTracker.proto` | NM ↔ RM 的 **ResourceTracker** |

**MapReduce 中的协议也被重新定义**（用 Protocol Buffers）：

| `.proto` 文件 | 定义内容 |
|---|---|
| `MRClientProtocol.proto` | `JobClient`（作业提交客户端）↔ `MRAppMaster` 的 **MRClientProtocol** |
| `mr_protos.proto` | `MRClientProtocol` 协议的各个参数 |

##### 3.2.2 Apache Avro

**是什么**：Hadoop 下的一个子项目。**本身既是序列化框架，同时也实现了 RPC 功能**。

**功能特性（5 条）**：

1. 丰富的数据结构类型
2. **快速可压缩的二进制数据形式**
3. **存储持久数据的文件容器**
4. 提供远程过程调用 RPC
5. 简单的动态语言结合功能

**相比 Thrift 和 Protocol Buffers 的 3 个特点（必背，这是考点）**：

| 特点 | 说明 |
|---|---|
| **支持动态模式** | Avro **不需要生成代码**，这有利于搭建**通用的数据处理系统**，同时**避免代码入侵** |
| **数据无须加标签** | 读数据前 Avro 能**获取模式定义**，使得编码时只需保留**更少的类型信息** → **减少序列化后大小** |
| **无须手工分配的域标识** | Thrift 和 Protocol Buffers 使用一个**用户添加的整型域**唯一定义一个字段；Avro **直接使用域名**，更直观、更易扩展 |

**编写 Avro 应用的三步**：

1. 定义消息格式文件，通常以 `.avro` 为扩展名。
2. 使用 Avro 编译器生成特定语言代码（**可选**）。
3. 使用 Avro 库提供的 API 编写程序。

**步骤 1：`person.avro`（JSON 格式 schema）**

```json
{
  "namespace": "com.example.tutorial",
  "type": "record",
  "name": "Person",
  "fields": [
    {"name": "name", "type": "string"},
    {"name": "id", "type": "int"},
    {"name": "email", "type": ["string", "null"]},
    {"name": "phone", "type": {"type": "array",
      "items": {"type": "record", "name": "PhoneNumber",
        "fields": [
          {"name": "number", "type": "string"},
          {"name": "type", "type": ["int", "null"]}
        ]
      }
    }}
  ]
}
```

**步骤 2：编译（可选）**

```bash
java -jar avro-tools-1.7.4.jar compile schema person.avro .
# 命令运行时的当前路径是 person.avro 所在目录
# 生成两个 java 源文件：Person.java 和 PhoneNumber.java
```

**步骤 3：Java API（`DatumWriter` / `DataFileWriter` 写，`DatumReader` / `DataFileReader` 读）**

```java
Person person = Person.newBuilder().setName("Dong Xicheng")
    .setEmail("dongxicheng@yahoo.com").setId(11111)
    .setPhone(phoneNumbers).build();

// 写
DatumWriter<Person> personDatumWriter = new SpecificDatumWriter<Person>(Person.class);
DataFileWriter<Person> dataFileWriter = new DataFileWriter<Person>(personDatumWriter);
dataFileWriter.create(person.getSchema(), file);
dataFileWriter.append(person);
dataFileWriter.close();

// 读
DatumReader<Person> userDatumReader = new SpecificDatumReader<Person>(Person.class);
DataFileReader<Person> dataFileReader = new DataFileReader<Person>(file, userDatumReader);
while (dataFileReader.hasNext()) {
  person = dataFileReader.next(person);
  System.out.println(person);
}
```

> [!note] Avro 与 Protocol Buffers 的分工（YARN 中）
> **RPC 参数序列化 → Protocol Buffers（默认）；MapReduce 应用程序日志（用于故障后恢复）→ Avro。**
> 为什么日志用 Avro？因为**动态模式无需生成代码**，日志结构变化时不用重新编译，适合做**跨版本、跨语言的通用日志系统**。

#### 3.3 YARN RPC 库

##### 3.3.7 YARN RPC 实现

**背景：开源 RPC 框架的通用构成。** 当前存在很多开源 RPC 框架（**Thrift、Protocol Buffers、Avro**），同 Hadoop RPC 一样，它们均由**两部分**组成：**对象序列化** + **远程过程调用**（注意：**Protocol Buffers 官方仅提供了序列化实现，未提供远程调用实现**，但三方 RPC 库非常多）。

**相比 Hadoop RPC 的三个特点**：

| 特点 | 说明 |
|---|---|
| **跨语言特性** | Hadoop RPC 采用 Java 编写 → **客户端和服务器端仅支持 Java**；而 Thrift / Protocol Buffers 等通用框架的**客户端和服务器端可采用任何语言** |
| **引入 IDL** | 开源 RPC 框架均提供**接口描述语言（Interface Description Language，IDL）**，提供一套通用数据类型，用以定义更复杂的数据类型和对外服务接口；用户按 IDL 语法编写接口文件后，可**生成特定编程语言（Java/C++/Python 等）的客户端和服务器端代码** |
| **协议兼容性** | 设计上均考虑了兼容性：当协议格式改变（如某个类**添加或删除一个字段**）后，**旧版本代码仍能识别新格式的数据**，即**向后兼容** |

**YARN 的改造方案（核心机制）**：由于 Hadoop RPC 在**跨语言支持和协议兼容性**两方面存在不足，**Hadoop YARN 将 RPC 中的序列化部分剥离开**，以便将现有开源 RPC 框架集成进来。改进后的类关系：

```
                    RPC
                     ↑ 1
                     ↑ *
              <<interface>>
                RPCEngine
                     ↑
        |------------|------------|
WritableRPCEngine  AvroRPCEngine  ProtobufRpcEngine
```

- **`RPC` 类变成了一个工厂**，它把具体的 RPC 实现**授权给 `RPCEngine` 实现类**；现有开源 RPC 只要实现 `RPCEngine` 接口，便可集成到 Hadoop RPC 中。
- `WritableRpcEngine` = 采用 Hadoop 自带序列化框架的 RPC；`AvroRpcEngine` 和 `ProtobufRpcEngine` 分别是 Avro 和 Protocol Buffers 对应的 `RpcEngine` 实现。
- **配置参数**：`rpc.engine.{protocol}` —— 指定协议 `{protocol}` 采用的序列化方式。

> [!warning] 易错点：换汤不换药
> 当前实现中，**Hadoop RPC 只是采用了这些开源框架的序列化机制，底层的函数调用机制仍采用 Hadoop 自带的**。所以"支持多语言"这件事**并没有真正实现**（见下条）。

**两套 RPC 机制并存（易混淆，必背对照表）**：

| | hadoop-common 中的 RPC（`RPC` 类） | hadoop-yarn-common 下的 **`YarnRPC`** |
|---|---|---|
| 服务对象 | Hadoop 2.0 **之前就有的协议**，如 `ClientProtocol`、`DatanodeProtocol` 等 | Hadoop 2.0 **新增的协议**，如 `ApplicationClientProtocol` 等 |
| 关系 | 前者是基础 | **`YarnRPC` 实际上是对前者的包装** |
| 序列化配置参数 | `rpc.engine.{protocol}` | **`yarn.ipc.serializer.type`**，默认值为 **`protocolbuffers`** |

**`YarnRPC` 类图与工厂链**：

```
<<interface>>                                                    <<interface>>
RpcServerFactory <-------- RpcServerFactoryPBImpl    RpcClientFactoryPBImpl -------> RpcClientFactory
                                ↑                          ↑
                          use   ↑------------|-------------↑ use
                                             |
                                RpcFactoryProvider
                                             ↑ use
                                HadoopYarnProtoRPC
                                             ↓ extends
                                          YarnRPC
```

**关键配置参数（必背）**：

| 参数 | 含义 | 默认值 |
|---|---|---|
| `yarn.ipc.rpc.class` | `YarnRPC` 抽象类的**实际实现类** | `org.apache.hadoop.yarn.ipc.HadoopYarnProtoRPC` |
| `yarn.ipc.client.factory.class` | 客户端工厂 | `RpcClientFactoryPBImpl` |
| `yarn.ipc.server.factory.class` | 服务端工厂 | `RpcServerFactoryPBImpl` |
| `yarn.ipc.serializer.type` | 底层序列化方式 | `protocolbuffers` |

**两个工厂实现类的命名约定（很偏但很爱考）**：假设通信协议接口为 `Xxx`，所在 Java 包名为 `XxxPackage`，则：

| 工厂 | 实现类所在包 | 实现类名 |
|---|---|---|
| `RpcClientFactoryPBImpl` | `XxxPackage.impl.pb.client` | **`PBClientImplXxx`** |
| `RpcServerFactoryPBImpl` | `XxxPackage.impl.pb.server` | **`PBServiceImplXxx`** |

> [!warning] 易错点：命名是"前缀"不是"后缀"
> 是 `PBClientImplXxx` / `PBServiceImplXxx`（**PB 在前**），不是 `XxxPBClientImpl`。这是自动生成代码+反射查找包名类名时的硬性约定，写错就 `ClassNotFoundException`。

**为什么用 Protocol Buffers 作为默认序列化（两条理由）**：

1. **继承了 Protocol Buffers 的优势**——实践中已证明其**高效性、可扩展性、紧凑性和跨语言特性**；允许在**保持向后兼容性的前提下修改协议**；支持多种语言；**比 Hadoop 自带的 `Writable` 性能有很大提升**。
2. **支持升级回滚**。

> [!warning] 易错点：YARN 依然不能跨语言
> 书中明确：**由于 Hadoop 2.0 中的 RPC 框架是采用 Java 编写的，尚不能像 Thrift 和 Avro 那样支持多语言编程。**
> 用 Protocol Buffers **只是拿到了"序列化格式跨语言 + 协议兼容"这两个好处**，RPC 本身仍是 Java-only。

##### 3.3.8 YARN RPC 应用举例（以 `ResourceTracker` 为例）

示例中 **NodeManager 是客户端，**ResourceManager** 是服务端**；NM 通过该协议中定义的**两个 RPC 函数** `registerNodeManager` 和 `nodeHeartbeat` 向 RM **注册**和**周期性发送心跳**。

**实现一个 YARN RPC 协议的 5 个步骤（必背流程）**：

**步骤 1：定义通信协议接口**

```java
public interface ResourceTracker {
  public RegisterNodeManagerResponse registerNodeManager(
        RegisterNodeManagerRequest request) throws YarnException, IOException;
  public NodeHeartbeatResponse nodeHeartbeat(NodeHeartbeatRequest request)
        throws YarnException, IOException;
}
```

**步骤 2：为协议提供 Protocol Buffers 定义和 Java 实现**

```protobuf
option java_package = "org.apache.hadoop.yarn.proto";
option java_outer_classname = "ResourceTracker";
option java_generic_services = true;
option java_generate_equals_and_hash = true;
import "yarn_server_common_service_protos.proto";
```

> [!note] 注意
> Protocol Buffers **仅提供序列化框架，未提供 RPC 实现**，因此 **RPC 部分需要由用户自己实现** —— YARN 让 `ResourceTrackerService` 类实现了 `ResourceTracker` 协议。

**步骤 3：为 RPC 函数的参数和返回值提供 Protocol Buffers 定义**（`yarn_server_common_service_protos.proto`）

```protobuf
import "yarn_protos.proto";
import "yarn_server_common_protos.proto";

message RegisterNodeManagerRequestProto {
  optional NodeIdProto node_id = 1;
  optional int32 http_port = 3;
  optional ResourceProto resource = 4;
}
message RegisterNodeManagerResponseProto {
  optional MasterKeyProto container_token_master_key = 1;
  optional MasterKeyProto nm_token_master_key = 2;
  optional NodeActionProto nodeAction = 3;
  optional int64 rm_identifier = 4;
  optional string diagnostics_message = 5;
}
```

**步骤 4：为参数和返回值提供 Java 定义和封装**

因为 YARN 采用 Protocol Buffers 作为参数/返回值的序列化框架且以**原生态 `.proto` 文件**给出定义，而具体 Java 代码需在编写之后生成；为了**更容易使用**这些生成的定义，YARN RPC 为**每个 RPC 函数的参数和返回值都提供 Java 定义和封装**。

```java
// Java 接口定义
public interface RegisterNodeManagerRequest {
  NodeId getNodeId();
  int getHttpPort();
  Resource getResource();
  void setNodeId(NodeId nodeId);
  void setHttpPort(int port);
  void setResource(Resource resource);
}

// Java 封装定义（注意 ProtoBase + viaProto 的懒转换写法）
public class RegisterNodeManagerRequestPBImpl extends
    ProtoBase<RegisterNodeManagerRequestProto> implements RegisterNodeManagerRequest {
  RegisterNodeManagerRequestProto proto = RegisterNodeManagerRequestProto.getDefaultInstance();
  RegisterNodeManagerRequestProto.Builder builder = null;
  private NodeId nodeId = null;

  @Override
  public NodeId getNodeId() {
    RegisterNodeManagerRequestProtoOrBuilder p = viaProto ? proto : builder;
    if (this.nodeId != null) { return this.nodeId; }
    if (!p.hasNodeId()) { return null; }
    this.nodeId = convertFromProtoFormat(p.getNodeId());
    return this.nodeId;
  }
}
```

> [!note] `viaProto` 的含义（实现细节，帮助读源码）
> `viaProto ? proto : builder` —— 对象处于**只读**状态时从 `proto` 读，处于**构造/修改**状态时从 `builder` 读；`nodeId != null` 是**本地缓存**，避免每次都从 proto 反解。**这是 YARN 所有 `PBImpl` 类的统一范式。**

**步骤 5：为协议提供客户端和服务器端实现**

| 端 | 包名 | 类名 |
|---|---|---|
| 客户端 | `org.apache.hadoop.yarn.server.api.impl.pb.client` | **`ResourceTrackerPBClientImpl`** |
| 服务端 | `org.apache.hadoop.yarn.server.api.impl.pb.server` | **`ResourceTrackerPBServerImpl`** |

**服务端 `ResourceTrackerService` 关键代码（启动 RPC Server）**：

```java
public class ResourceTrackerService extends AbstractService implements ResourceTracker {
  private Server server;

  protected void serviceStart() throws Exception {
    super.serviceStart();
    Configuration conf = getConfig();
    YarnRPC rpc = YarnRPC.create(conf);                    // 使用 YarnRPC 类
    this.server = rpc.getServer(ResourceTracker.class, this, resourceTrackerAddress,
        conf, null,
        conf.getInt(YarnConfiguration.RM_RESOURCE_TRACKER_CLIENT_THREAD_COUNT,
            YarnConfiguration.DEFAULT_RM_RESOURCE_TRACKER_CLIENT_THREAD_COUNT));
    if (conf.getBoolean(CommonConfigurationKeysPublic.HADOOP_SECURITY_AUTHORIZATION, false)) {
      refreshServiceAcls(conf, new RMPolicyProvider());    // 开启鉴权时刷新 ACL
    }
    this.server.start();
    conf.updateConnectAddr(YarnConfiguration.RM_RESOURCE_TRACKER_ADDRESS,
                           server.getListenerAddress());
  }

  @Override
  public RegisterNodeManagerResponse registerNodeManager(RegisterNodeManagerRequest request)
      throws YarnException, IOException { /* 具体实现 */ }

  @Override
  public NodeHeartbeatResponse nodeHeartbeat(NodeHeartbeatRequest request)
      throws YarnException, IOException { /* 具体实现 */ }
}
```

**客户端 `NodeManager` 侧关键代码（带重试代理）**：

```java
protected ResourceTracker getRMClient() throws IOException {
  Configuration conf = getConfig();
  InetSocketAddress rmAddress = getRMAddress(conf, protocol);
  RetryPolicy retryPolicy = createRetryPolicy(conf);
  ResourceTracker proxy = RMProxy.<T>getProxy(conf, ResourceTracker.class, rmAddress);
  LOG.info("Connecting to ResourceManager at " + rmAddress);
  return (ResourceTracker) RetryProxy.create(protocol, proxy, retryPolicy);
}
```

> [!note] 两个可复用要点
> ① **服务端**统一套路：继承 `AbstractService` → `serviceStart()` 里 `YarnRPC.create(conf).getServer(...)` → `server.start()`。
> ② **客户端**统一套路：`RMProxy.getProxy(...)` 拿代理 → 用 **`RetryProxy.create(protocol, proxy, retryPolicy)`** 包一层**重试**——这是 YARN 客户端容错的标配。

#### 3.4 服务库与事件库

##### 3.4.1 服务库

**适用对象**：**生命周期比较长的对象**（RM、NM、各种 Service），YARN 采用**基于服务的对象管理模型**进行管理。

**模型的 3 个特点（必背）**：

| # | 特点 |
|---|---|
| ① | 将每个服务化对象分为 **4 个状态**：**`NOTINITED`（被创建）、`INITED`（已初始化）、`STARTED`（已启动）、`STOPPED`（已停止）** |
| ② | **任何服务状态变化都可触发另外一些动作** |
| ③ | 可通过**组合**的方式对任意服务进行组合，以便进行统一管理 |

**类结构（包 `org.apache.hadoop.service`）**：

```
                  <<interface>>
                    Service
                 ↑           ↑
        --1...*--↑           ↑----------
      ↑extends                 ↑extends
CompositeService ------extends-------> AbstractService
                                          |
                          |--------------|--------------|
                          | 1..1                        |
                  ServiceStateModel          ServiceStateChangeListener
```

| 类/接口 | 作用 |
|---|---|
| `Service`（接口） | 定义**最基本的服务初始化、启动、停止**等操作，**所有服务对象最终均实现它** |
| `AbstractService` | 提供一个**最基本的 `Service` 实现**；**非组合服务直接继承它即可** |
| `CompositeService` | **组合服务**（可包含 1..* 个子服务）；继承它即可获得"统一管理子服务生命周期"的能力 |

> [!note] 核心考点：**ResourceManager** 是组合服务
> **RM 是一个组合服务**，它组合了各种服务对象，包括 **`ClientRMService`、`ApplicationMasterLauncher`、`ApplicationMasterService`** 等（这些名字在第 5 章会逐个展开）。
> 意义：**启动 RM = 启动它所有子服务；停止 RM = 停止所有子服务**，生命周期一致性由框架保证。

##### 3.4.2 事件库

**模型**：YARN 采用**基于事件驱动的并发模型**，该模型**大大增强并发性，提高整体性能**。YARN 把各种处理逻辑抽象成**事件**和**对应事件调度器**，并把**每类事件的处理过程分割成多个步骤，用有限状态机表示**。

**处理流程（4 步，必背）**：

1. 处理请求作为**事件**进入系统。
2. 由**中央异步调度器 `AsyncDispatcher`** 负责传递给**事件调度器 `EventHandler`**。
3. 该事件调度器**可能把事件转发给另一个事件调度器**，**也可能交给一个带有有限状态机的事件处理器**；其处理结果**也以事件的形式**传输给中央异步调度器。
4. 新的事件**再次被中央异步调度器转发给下一个事件调度器**，**直到处理完毕**。

```
Event Type1 ──┐
Event Type2 ──┼──> EventQueue ──> Handler Thread ──> AsyncDispatcher ──> EventHandler ──┐
Event Type3 ──┘                                                                          │
                          ↑ Event Type4 <───────────────────────────────────────────────┘
                          │
              ┌───────────┴──────────────────┐
              │ state1 ──event1──> state2    │
              │   ↑                   ↓      │
              │ event3             event4    │
              │   ↓                   ↓      │
              │ state3 <─────────────────────│
              └──────────────────────────────┘
```

> [!note] 核心考点：YARN 的所有核心服务都是"中央异步调度器"
> 书中原话：在 YARN 中，**所有核心服务实际上都是一个中央异步调度器**，包括 **ResourceManager、**NodeManager**、`MRAppMaster`** 等——它们**维护了事先注册的事件和事件处理器**，并**根据接收的事件类型驱动服务的运行**。
> 这句话是理解第 5 章的钥匙：**读 RM 源码 = 读它注册了哪些 Event → 对应哪些 EventHandler → 触发哪些状态转移。**

**事件与事件处理器类关系（包 `org.apache.hadoop.yarn.event`）**：

```
AbstractEvent --extends--> Event ──(*        *)── EventHandler<T extends Event>
                                    │        │
                                    │ 1      │ 1
                                    └────────┘
                                  AsyncDispatcher
                                        ↓ extends
                                   <<interface>> Dispatcher
                                   （AsyncDispatcher 同时继承 AbstractService → Service）
```

**使用方式**：通常**先定义一个中央异步调度器 `AsyncDispatcher`**，负责事件的处理与转发；然后根据实际业务需求定义**一系列 `Event` 与 `EventHandler`**，并**注册到中央异步调度器中**，以实现事件统一管理和调度。

**结尾结论**：服务化和事件驱动软件设计思想的引入，使 YARN 具有**低耦合、高内聚**的特点——**各个模块只需完成各自功能，模块之间则采用事件联系起来**，系统设计简单且维护方便。

##### 3.4.3 YARN 服务库和事件库的使用方法

该实例可看做 **`MRAppMaster` 的简化版**（`SimpleMRAppMaster`），涉及**作业（Job）和任务（Task）两种对象的事件**以及**一个中央异步调度器**。

**① 定义 Task 事件**

```java
public class TaskEvent extends AbstractEvent<TaskEventType> {
  private String taskID;
  public TaskEvent(String taskID, TaskEventType type) {
    super(type);
    this.taskID = taskID;
  }
  public String getTaskID() { return taskID; }
}

public enum TaskEventType {
  T_KILL,
  T_SCHEDULE
}
```

**② 定义 Job 事件**

```java
public class JobEvent extends AbstractEvent<JobEventType> {
  private String jobID;
  public JobEvent(String jobID, JobEventType type) {
    super(type);
    this.jobID = jobID;
  }
  public String getJobID() { return jobID; }
}

public enum JobEventType {
  JOB_KILL,
  JOB_INIT,
  JOB_START
}
```

**③ 定义中央异步调度器（关键：注册事件类型 → 事件处理器）**

```java
public class SimpleMRAppMaster extends CompositeService {
  private Dispatcher dispatcher;   // 中央异步调度器
  private String jobID;
  private int taskNumber;          // 该作业包含的任务数目
  private String[] taskIDs;        // 该作业内部包含的所有任务

  public SimpleMRAppMaster(String name, String jobID, int taskNumber) {
    super(name);
    this.jobID = jobID;
    this.taskNumber = taskNumber;
    taskIDs = new String[taskNumber];
    for (int i = 0; i < taskNumber; i++) {
      taskIDs[i] = new String(jobID + "_task_" + i);
    }
  }

  @Override
  public void serviceInit(final Configuration conf) throws Exception {
    dispatcher = new AsyncDispatcher();                                  // 定义中央异步调度器
    dispatcher.register(JobEventType.class, new JobEventDispatcher());     // 注册 Job 事件调度器
    dispatcher.register(TaskEventType.class, new TaskEventDispatcher());   // 注册 Task 事件调度器
    addService((Service) dispatcher);                                     // 把 dispatcher 作为子服务纳入生命周期
    super.serviceInit(conf);
  }

  private class JobEventDispatcher implements EventHandler<JobEvent> {
    public void handle(JobEvent event) {
      if (event.getType() == JobEventType.JOB_KILL) {
        System.out.println("Receive JOB_KILL event, killing all the tasks");
        for (int i = 0; i < taskNumber; i++) {
          dispatcher.getEventHandler().handle(
              new TaskEvent(taskIDs[i], TaskEventType.T_KILL));
        }
      } else if (event.getType() == JobEventType.JOB_INIT) {
        System.out.println("Receive JOB_INIT event, scheduling tasks");
        for (int i = 0; i < taskNumber; i++) {
          dispatcher.getEventHandler().handle(
              new TaskEvent(taskIDs[i], TaskEventType.T_SCHEDULE));
        }
      }
    }
  }

  private class TaskEventDispatcher implements EventHandler<TaskEvent> {
    @Override
    public void handle(TaskEvent event) {
      if (event.getType() == TaskEventType.T_KILL) {
        System.out.println("Receive T_KILL event of task " + event.getTaskID());
      } else if (event.getType() == TaskEventType.T_SCHEDULE) {
        System.out.println("Receive T_SCHEDULE event of task " + event.getTaskID());
      }
    }
  }
}
```

**⑤ 测试（注意序号：原文从 ③ 直接跳到 ⑤）**

```java
public static void main(String[] args) throws Exception {
  String jobID = "job_20131215_12";
  SimpleMRAppMaster appMaster = new SimpleMRAppMaster("Simple MRAppMaster", jobID, 5);
  YarnConfiguration conf = new YarnConfiguration(new Configuration());
  appMaster.serviceInit(conf);
  appMaster.serviceStart();
  appMaster.getDispatcher().getEventHandler().handle(
      new JobEvent(jobID, JobEventType.JOB_KILL));
  appMaster.getDispatcher().getEventHandler().handle(
      new JobEvent(jobID, JobEventType.JOB_INIT));
}
```

> [!note] 这段代码的 3 个范式（写任何 YARN 组件都照抄）
> 1. **组件类继承 `CompositeService`**；
> 2. **在 `serviceInit()` 里 `new AsyncDispatcher()` 并 `register(EventType.class, handler)`，然后 `addService((Service) dispatcher)`** —— 这样 dispatcher 随组件一起 start/stop；
> 3. **事件处理器里通过 `dispatcher.getEventHandler().handle(new XxxEvent(...))` 触发下一级事件**，形成**事件链**（`JOB_KILL` → N 个 `T_KILL`）。

##### 3.4.4 事件驱动带来的变化

**MRv1：基于函数调用（串行、同步、阻塞）**

```
        download()            runTask()
  A -----------------> B -----------------> C
  ↓ log()             ↓ log()             ↓ log()
Logger               Logger              Logger
```

- 当 `TaskTracker` 需要执行一个 Task 时：**先下载 Task 依赖的文件（JAR 包、二进制文件、字典文件等）→ 然后执行 Task**，全过程记录关键日志。
- **下载依赖文件是阻塞式的**：前一个任务未完成文件下载之前，后一个新任务**一直处于等待状态**；只有下载完成后，才会启动一个**独立进程**运行该任务。
- 后来 MRv1 通过**启动独立线程下载文件**缓解了该问题，但书中评价：**这种方式不是在大系统中彻底解决问题之道，必须引入新的编程模型**。

**MRv2：基于事件驱动（异步、并发）**

- 所有对象被抽象成**事件处理器**，事件处理器之间通过**事件**相互关联。
- **每种事件处理器处理一种类型的事件**，同时根据需要**触发另外一种事件**。
- 当 A 需要下载文件时，**只需向中央异步处理器发送一个事件即可**（之后**可以继续完成后面的功能而无须等待下载完成**）；该事件被传递给对应的事件处理器 B，由 B 完成具体下载任务；**一旦 B 完成下载，便可以通过事件通知 A**。

| 对比维度 | 基于函数调用（MRv1） | 基于事件驱动（MRv2/YARN） |
|---|---|---|
| 执行方式 | **串行、同步** | **异步、并发** |
| 阻塞 | 下载等 I/O **阻塞**后续任务 | A 发完事件就继续干活，**不阻塞** |
| 耦合 | 直接函数调用，**强耦合** | 只依赖事件类型，**低耦合** |
| 适用规模 | 小系统 | **更适合大型分布式系统** |

> [!warning] 易错点：事件驱动不是"更快"，是"不阻塞"
> 单个任务的下载耗时并没有变短；变的是**等待的那段时间被用来干别的事了**。**吞吐**提升，**单任务延迟**未必下降。

#### 3.5 状态机库

**基本概念**：状态机由**一组状态**组成，分为三类：**初始状态、中间状态和最终状态**。状态机从**初始状态**开始运行，经过一系列**中间状态**后，到达**最终状态并退出**。在一个状态机中，**每个状态都可以接收一组特定事件**，并根据具体的事件类型**转换到另一个状态**；当转换到**最终状态**时则退出。

##### 3.5.1 YARN 状态转换方式

**四元组表示**：在 YARN 中，**每种状态转换由一个四元组表示** —— **转换前状态（`preState`）、转换后状态（`postState`）、事件（`event`）、回调函数（`hook`）**。

**三种状态转换方式（必背）**：

| 方式 | 图形 | 语义 |
|---|---|---|
| **① 一个初始状态、一个最终状态、一种事件** | `PreState --Event/Hook--> postState` | 状态机在 `preState` 下接收到 `Event` 后，**执行状态转移函数 `Hook`，执行完成后将当前状态转换为 `postState`** |
| **② 一个初始状态、多个最终状态、一种事件** | `PreState --Event/Hook--> postState1 / postState2 / postState3` | 接收到 `Event` 后执行 `Hook`，**将当前状态转移为 `Hook` 的返回值所表示的状态**（**由 Hook 动态决定落到哪个状态**） |
| **③ 一个初始状态、一个最终状态、多种事件** | `PreState --Event1/Event2/Event3 (Hook)--> postState` | 在 `preState` 下接收到 `Event1`、`Event2`、`Event3` 中的**任何一个**，都执行 `Hook` 并转换为 `postState` |

> [!note] 记忆锚点
> **② 是"一因多果、结果由代码决定" → 对应 `MultipleArcTransition`；①③ 是"多因一果 / 一因一果" → 对应 `SingleArcTransition`。**

##### 3.5.2 状态机类

YARN 自己实现了一个**非常简单的状态机库**（位于包 `org.apache.hadoop.yarn.state`）：

```
                            <<interface>>
    StateMachine <STATE extends Enum<STATE>, EVENTTYPE extends Enum<EVENTTYPE>, EVENT>
                                ↑
                                ↑
        StateMachineFactory<OPERAND, STATE extends Enum<STATE>,
                            EVENTTYPE extends Enum<EVENTTYPE>, EVENT>
                                |
        ↓---use----------|----------use----------↓
    <<interface>>                            <<interface>>
SingleArcTransition<OPERAND, EVENT>   MultipleArcTransition<OPERAND, EVENT, STATE extends Enum<STATE>>
```

| 类/接口 | 作用 |
|---|---|
| `StateMachine` | 状态机接口，泛型参数：**状态类型 `STATE`、事件类型 `EVENTTYPE`、事件对象 `EVENT`** |
| `StateMachineFactory` | 对外提供的**状态机工厂**，提供**多种 `addTransition` 方法**供用户添加各种状态转移 |
| `SingleArcTransition<OPERAND, EVENT>` | **单弧转移**：`void transition(OPERAND, EVENT)`，对应方式 ①③ |
| `MultipleArcTransition<OPERAND, EVENT, STATE>` | **多弧转移**：返回 `STATE`，对应方式 ② |

**构建流程**：`new StateMachineFactory<>(初始状态)` → 链式 `.addTransition(...)` → **最后调用 `installTopology()` 完成一个状态机的构建** → 运行时用 `stateMachineFactory.make(operand)` 产出实例。

> [!warning] 易错点：不要忘记 `installTopology()`
> 少了这一步，**状态机的拓扑没有真正构建完成**，运行时会抛异常或转移不生效。示例代码中它是**链式调用的最后一环**。

##### 3.5.3 状态机的使用方法

示例：创建一个**作业状态机 `JobStateMachine`**，维护作业内部的各种状态变化。**该状态机同时也是一个事件处理器**（实现 `EventHandler<JobEvent>`）——当接收到某种事件后，会触发相应的状态转移。（原文说明：该实例中**没有给出中央异步调度器，可以嵌到 3.4.3 的实例中运行**。）

**① 定义作业事件类型**

```java
public enum JobEventType {
  JOB_KILL,
  JOB_INIT,
  JOB_START,
  JOB_SETUP_COMPLETED,
  JOB_COMPLETED
}
```

**② 定义作业状态机（核心代码）**

```java
public class JobStateMachine implements EventHandler<JobEvent> {
  private final String jobID;
  private EventHandler eventHandler;
  private final Lock writeLock;
  private final Lock readLock;

  // 定义状态机
  protected static final StateMachineFactory<JobStateMachine, JobStateInternal,
      JobEventType, JobEvent> stateMachineFactory
      = new StateMachineFactory<JobStateMachine, JobStateInternal, JobEventType, JobEvent>(
              JobStateInternal.NEW)                                       // 初始状态
          .addTransition(JobStateInternal.NEW, JobStateInternal.INITED,
              JobEventType.JOB_INIT, new InitTransition())
          .addTransition(JobStateInternal.INITED, JobStateInternal.SETUP,
              JobEventType.JOB_START, new StartTransition())
          .addTransition(JobStateInternal.SETUP, JobStateInternal.RUNNING,
              JobEventType.JOB_SETUP_COMPLETED, new SetupCompletedTransition())
          .addTransition(
              JobStateInternal.RUNNING,
              EnumSet.of(JobStateInternal.KILLED, JobStateInternal.SUCCEEDED),  // 多终态 → MultipleArc
              JobEventType.JOB_COMPLETED,
              new JobTasksCompletedTransition())
          .installTopology();                                             // 构建拓扑

  private final StateMachine<JobStateInternal, JobEventType, JobEvent> stateMachine;

  public JobStateMachine(String jobID, EventHandler eventHandler) {
    this.jobID = jobID;
    ReadWriteLock readWriteLock = new ReentrantReadWriteLock();
    this.readLock = readWriteLock.readLock();
    this.writeLock = readWriteLock.writeLock();
    this.eventHandler = eventHandler;
    stateMachine = stateMachineFactory.make(this);
  }

  public static class InitTransition implements SingleArcTransition<JobStateMachine, JobEvent> {
    @Override
    public void transition(JobStateMachine job, JobEvent event) {
      System.out.println("Receiving event " + event);
      job.eventHandler.handle(new JobEvent(job.getJobID(), JobEventType.JOB_START));  // 触发下一事件
    }
  }

  public static class StartTransition implements SingleArcTransition<JobStateMachine, JobEvent> {
    @Override
    public void transition(JobStateMachine job, JobEvent event) {
      System.out.println("Receiving event " + event);
      job.eventHandler.handle(new JobEvent(job.getJobID(), JobEventType.JOB_SETUP_COMPLETED));
    }
  }

  @Override
  public void handle(JobEvent event) {
    try {
      writeLock.lock();
      JobStateInternal oldState = getInternalState();
      try {
        getStateMachine().doTransition(event.getType(), event);
      } catch (InvalidStateTransitonException e) {
        System.out.println("Can't handle this event at current state");   // 非法转移
      }
      if (oldState != getInternalState()) {
        System.out.println("Job Transitioned from " + oldState + " to " + getInternalState());
      }
    } finally {
      writeLock.unlock();
    }
  }

  public JobStateInternal getInternalState() {
    readLock.lock();
    try { return getStateMachine().getCurrentState(); }
    finally { readLock.unlock(); }
  }

  public enum JobStateInternal {   // 作业内部状态
    NEW, SETUP, INITED, RUNNING, SUCCEEDED, KILLED,
  }
}
```

**该状态机的转移表（自己默写一遍）**：

| 前状态 | 事件 | 后状态 | Transition 类型 |
|---|---|---|---|
| `NEW` | `JOB_INIT` | `INITED` | Single（`InitTransition`） |
| `INITED` | `JOB_START` | `SETUP` | Single（`StartTransition`） |
| `SETUP` | `JOB_SETUP_COMPLETED` | `RUNNING` | Single（`SetupCompletedTransition`） |
| `RUNNING` | `JOB_COMPLETED` | **`KILLED` 或 `SUCCEEDED`** | **Multiple**（`JobTasksCompletedTransition`，终态由返回值决定） |

> [!note] 三个实现要点（读 YARN 源码天天见）
> 1. **状态机对象本身实现 `EventHandler`** → 事件进来直接 `doTransition`，这是"事件库 + 状态机库"的**接缝**。
> 2. **`handle()` 用 `ReentrantReadWriteLock` 的 `writeLock` 保护**，`getInternalState()` 用 `readLock` —— 状态读写必须加锁。
> 3. **捕获 `InvalidStateTransitonException`**（注意原文类名拼写如此）表示"当前状态下不该收到这个事件"，**不要让它冒泡把线程打死**。
> 4. **Transition 的 `transition()` 里再 `handle(new Event(...))`** → 形成"**状态转移触发下一个事件**"的链条。

##### 3.5.4 状态机可视化

**YARN 中实现了多个状态机对象（必背清单，按组件归类）**：

| 组件 | 状态机对象 |
|---|---|
| **ResourceManager** | **`RMAppImpl`、`RMAppAttemptImpl`、`RMContainerImpl`、`RMNodeImpl`** |
| **NodeManager** | **`ApplicationImpl`、`ContainerImpl`、`LocalizedResource`** |
| **`MRAppMaster`** | **`JobImpl`、`TaskImpl`、`TaskAttemptImpl`** |

> [!note] 命名规律
> **`XxxImpl` 结尾的就是状态机对象**（`RMAppImpl` = 应用状态机，`RMContainerImpl` = Container 状态机，**`RMNodeImpl` = 节点状态机**）。第 5 章会逐个展开——**看到 `Impl` 就想状态机**。

**可视化两步**：

```bash
# 步骤 1：将状态机转化为 graphviz(.gv) 格式的文件
mvn compile -Pvisualize
# 生成 ResourceManager.gv、NodeManager.gv 和 MapReduce.gv 三个文件

# 步骤 2：使用 graphviz 生成状态机图
dot -Tpng NodeManager.gv > NodeManager.png
# 若尚未安装 graphviz 包，需先安装
```

> [!tip] 复习建议（强烈推荐动手）
> `mvn compile -Pvisualize` 生成 `.gv` 后再 `dot -Tpng` 出图，**对着图复习 `RMAppImpl` / `RMContainerImpl` 的状态转移**，比死记代码有效得多。看不清全貌时，只看 `RMNodeImpl` 这一张（状态最少）。

> [!question] 第 3 章自测
> 1. YARN 的 5 个基础库分别是什么？各自解决什么问题？
> 2. Avro 在 YARN 中的实际用途是什么？（提示：不是 RPC）
> 3. Protocol Buffers 相对 XML 的两个**具体数值**优势？
> 4. `required` / `optional` / `repeated` 三个修饰符的含义？`= 1` 里的数字叫什么？
> 5. Avro 相比 Thrift/Protobuf 的 3 个特点？为什么说"无须手工分配的域标识"更易扩展？
> 6. Hadoop RPC 改造后 `RPC` 类变成了什么？`RPCEngine` 有哪三个实现？用什么参数指定某协议的序列化方式？
> 7. `YarnRPC` 与 hadoop-common 里的 `RPC` 是什么关系？各自的序列化配置参数与默认值？
> 8. `yarn.ipc.rpc.class` / `yarn.ipc.client.factory.class` / `yarn.ipc.server.factory.class` 的默认值分别是什么？
> 9. PB 客户端/服务端实现类的**包名与类名**命名约定是什么？
> 10. 实现一个 YARN RPC 协议的 5 个步骤是什么？
> 11. 服务对象的 4 个状态？`AbstractService` 与 `CompositeService` 的区别？RM 属于哪种？
> 12. 事件处理流程的 4 个步骤？哪三个组件"实际上都是中央异步调度器"？
> 13. 状态转换四元组是什么？三种转换方式分别对应 `SingleArcTransition` 还是 `MultipleArcTransition`？
> 14. `installTopology()` 的作用？忘了会怎样？
> 15. `JobStateMachine` 的 4 条转移（前状态/事件/后状态）？哪一条是多弧转移？
> 16. RM / NM / MRAppMaster 各有哪几个状态机对象？可视化两步命令是什么？

### 第 4 章 YARN 应用程序设计方法

> [!tip] 本章定位
> "**动手写**"章。核心一句话：**要在 YARN 上跑一个新应用，你得写两个组件——`Client` 和 ApplicationMaster**。
> 本章的价值在于**把第 2 章的 8 步流程落到具体 API 上**：`getNewApplication` → `submitApplication` → `registerApplicationMaster` → `allocate`（心跳循环）→ `startContainer` → `getContainerStatus` → `stopContainer` → `finishApplicationMaster`。
> 同时给出两个**可以直接抄的编程库**：`YarnClient`（客户端侧）和 `AMRMClientAsync` / `NMClientAsync`（AM 侧）。

> [!abstract] 章前引子：为什么需要"框架库"
> 应用程序是用户编写处理数据的统称，它从 **YARN** 中申请资源以完成自己的计算任务。**YARN 自身对应用程序类型没有任何限制**（可以是短任务型的 MapReduce 作业，也可以是部署长时间运行的服务）。
> 由于 YARN 应用程序编写复杂，专业人员可以直接在 YARN 上实现 MapReduce 框架库（假设为 `yarn-mapreduce.jar`），开发人员**只需编写 `map()` 和 `reduce()` 两个函数**即可完成 MapReduce 程序设计（假设为 `my-app.jar`）；用户提交程序时，YARN **自动将 `yarn-mapreduce.jar` 和 `my-app.jar` 两个 JAR 包同时提交**到 YARN 之上即可。
> **本章介绍如何编写类似 `yarn-mapreduce.jar` 的框架程序**（不是教你写 `map/reduce`，是教你写承载它们的框架）。

#### 4.1 概述

| 要点 | 说明 |
|---|---|
| YARN 的定位 | 一个**资源管理系统**，负责集群资源的管理和调度 |
| 要跑新应用需编写 | **两个组件：`Client`（客户端）和 ApplicationMaster** |
| AM 为什么难写 | 需要考虑 **RPC 调用、任务容错**等细节 |
| 怎么降低难度 | 若大量应用程序可**抽象成一种通用框架**，则**只需实现一个客户端和一个 AM**，然后**让所有应用程序重用这两个组件** |
| 现成例子 | MapReduce 是一种通用框架，YARN 为其实现了一个可直接使用的客户端 **`JobClient`** 和 AM **`MRAppMaster`** |

**两个组件的职责分工**：

| 组件 | 职责 |
|---|---|
| **客户端** | 向 **ResourceManager** **提交 AM**，并**查询应用程序运行状态** |
| **ApplicationMaster** | 向 RM **申请资源**（以 **Container** 形式表示）；与 **NodeManager** 通信以**启动各个 Container**；**监控各个任务状态**，并在失败时**为其重新申请资源** |

**编写一个 YARN 应用涉及的 3 个 RPC 协议（呼应第 2 章的 5 个协议）**：

| RPC 协议 | 通信双方 |
|---|---|
| **`ApplicationClientProtocol`** | Client ↔ **ResourceManager** |
| **`ApplicationMasterProtocol`** | **ApplicationMaster** ↔ **ResourceManager** |
| **`ContainerManagementProtocol`** | **ApplicationMaster** ↔ **NodeManager** |

> [!note] 记忆锚点
> 第 2 章 5 个协议里，本章**不用** `ResourceManagerAdministrationProtocol`（管理员用）和 `ResourceTracker`（NM 心跳用）——**那是运维和系统内部的协议，不是应用程序开发者要写的**。

#### 4.2 客户端设计

##### 4.2.1 客户端编写流程

**步骤 1：通过 `ApplicationClientProtocol#getNewApplication` 从 RM 获取唯一的 applicationID**

**① 创建 RPC Client**

```java
private ApplicationClientProtocol rmClient;    // RPC Client
// rmAddress 为服务器地址，conf 为配置对象
this.rmClient = (ApplicationClientProtocol)
    rpc.getProxy(ApplicationClientProtocol.class, rmAddress, conf);
```

**② 调用 `getNewApplication`**

```java
GetNewApplicationRequest request = Records.newRecord(GetNewApplicationRequest.class);
GetNewApplicationResponse newApp = rmClient.getNewApplication(request);
ApplicationId appId = newApp.getApplicationId();
```

**③ `Records#newRecord` 的机制（易考）**

- `Records#newRecord` 常用于**构造一个可序列化对象**。
- 具体采用的**序列化工厂由参数 `yarn.ipc.record.factory.class` 指定**，默认是 **`org.apache.hadoop.yarn.factories.impl.pb.RecordFactoryPBImpl`**，即构造的是 **Protocol Buffers 序列化对象**。
- 该函数返回 `GetNewApplicationResponse` 类型对象，**主要包含两项信息：`Application ID` 和 `最大可申请资源量`**。

> [!warning] 易错点
> **不要 `new` 一个 Request/Response 对象**，必须用 `Records.newRecord(Xxx.class)` 或 `recordFactory.newRecordInstance(...)`。因为底层是 Protocol Buffers 生成的类，需要走工厂才能拿到正确实现（`PBImpl`）。

**步骤 2：通过 `ApplicationClientProtocol#submitApplication` 将 AM 提交到 RM**

客户端**将启动 AM 所需的所有信息打包到数据结构 `ApplicationSubmissionContext`** 中（该结构定义在 Protocol Buffers 文件 **`yarn_protos.proto`** 中），主要字段：

| 字段 | 含义 |
|---|---|
| `application_name` | Application 名称 |
| `priority` | Application 优先级 |
| `queue` | Application **所属队列** |
| `user` | Application 所属用户名 |
| `unmanaged_am` | **是否由客户端自己启动 AM**（见 4.4.2 Unmanaged AM） |
| `cancel_tokens_when_complete` | 程序运行完成后**是否取消 Token**；**通常设为 `true`**，除非特殊应用需求需要把该应用的 Token **共享给其他应用程序** |
| `am_container_spec` | **启动 AM 的相关信息**（见下表） |

**`am_container_spec` 的子字段**：

| 子字段 | 含义 |
|---|---|
| `user` | AM 启动用户 |
| `resource` | 启动 AM 所需资源，**当前支持 CPU 和内存两种** |
| `localResources` | AM 运行所需的**本地资源**，通常是一些外部文件，比如字典等 |
| `command` | **AM 启动命令**（一般为 shell） |
| `environment` | AM 运行时所需的**环境变量** |

**② 简化的提交代码**

```java
ApplicationSubmissionContext appContext =
    Records.newRecord(ApplicationSubmissionContext.class);
appContext.setApplicationName(appName);            // 设置应用程序名称
...                                                 // 设置应用程序的优先级等其他属性
ContainerLaunchContext amContainer =
    Records.newRecord(ContainerLaunchContext.class);   // 构造一个 AM 启动上下文
amContainer.setLocalResources(localResources);      // 设置 AM 启动所需的本地资源
appContext.setAMContainerSpec(amContainer);
appContext.setApplicationId(appId);                 // appId 是上一步获取的 ApplicationId

SubmitApplicationRequest request = Records.newRecord(SubmitApplicationRequest.class);
request.setApplicationSubmissionContext(appContext);
rmClient.submitApplication(request);                // 将应用程序提交到 ResourceManager 之上
```

**③ 客户端还需实现的其他接口（`ApplicationClientProtocol` 全貌）**

```java
public interface ApplicationClientProtocol {
  // 获取一个 Application 的 ID
  public GetNewApplicationResponse getNewApplication(GetNewApplicationRequest request)
      throws YarnException, IOException;
  // 提交应用程序
  public SubmitApplicationResponse submitApplication(SubmitApplicationRequest request)
      throws YarnException, IOException;
  // 杀死 Application
  public KillApplicationResponse forceKillApplication(KillApplicationRequest request)
      throws YarnException, IOException;
  // 获取 Application 运行报告，包括用户、队列、运行状态等信息
  public GetApplicationReportResponse getApplicationReport(GetApplicationReportRequest request)
      throws YarnException, IOException;
  // 获取集群的 metric 信息
  public GetClusterMetricsResponse getClusterMetrics(GetClusterMetricsRequest request)
      throws YarnException, IOException;
  // 查看当前系统中所有应用程序信息
  public GetApplicationsResponse getApplications(GetApplicationsRequest request)
      throws YarnException, IOException;
  // 查看当前系统中所有节点信息
  public GetClusterNodesResponse getClusterNodes(GetClusterNodesRequest request)
      throws YarnException, IOException;
  ...
}
```

> [!note] 接口稳定性注解
> 源码中这些接口都带 **`@Public` `@Stable`** 注解——表示是**对外公开且稳定的 API**，可以放心依赖；未标注的内部接口随时可能变。

**④ 关键设计：为什么要"两段式通信"**

- 上面这些 RPC 函数**主要用于客户端与 RM 之间的通信**，这部分**对所有类型的应用程序来说一致**，**故可用作通用代码模块**。
- 但在实际应用环境中，**为了减轻 RM 的负载**，**一旦 AM 成功启动后，客户端通常直接与 AM 通信**，以查看运行状态或控制运行流程。
- **这一部分与 AM 的设计相关，因此不同类型的应用程序是不一样的** → **用户需要针对不同类型的应用程序开发不同的客户端**。
- **MapReduce 的例子（必背）**：提交 MR 应用时，客户端通过 **`ApplicationClientProtocol`** 与 RM 通信；一旦 **`MRAppMaster`** 启动后，客户端通过**另一个 RPC 协议 `MRClientProtocol` 直接与 `MRAppMaster` 通信**。

> [!warning] 易错点：RM 里没有"应用内部"的信息
> RM **只知道应用级别的状态**（RMApp / RMAppAttempt），**不知道任务级别**（task/container）的细节。想查"我的第 3 个 task 跑到哪了"，**必须去问 AM**，不能问 RM。

##### 4.2.2 客户端编程库

**动机**：由于不同应用程序与 RM 交互逻辑类似，**为避免客户端重复开发**，YARN 提供了能与 RM 交互完成各种操作的编程库 **`org.apache.hadoop.yarn.client.YarnClient`**。

| 特性 | 说明 |
|---|---|
| 封装 | 对常用函数进行了封装 |
| 容错 | 提供**重试、容错**机制 |
| 用途 | 用户使用该库可**快速开发一个包含应用程序提交、状态查询和控制等逻辑的 YARN 客户端** |
| 权威性 | **YARN 本身自带的客户端均使用该库实现** |

**编程方法（简化）**：

```java
private YarnClient client;
// 构造一个 YarnClient 客户端句柄并初始化
this.client = YarnClient.createYarnClient();
client.init(conf);
// 启动 YarnClient
yarnClient.start();
// 获取一个新的 Application ID
YarnClientApplication app = yarnClient.createApplication();
// 构造 ApplicationSubmissionContext，用于提交作业
ApplicationSubmissionContext appContext = app.getApplicationSubmissionContext();
ApplicationId appId = appContext.getApplicationId();
appContext.setApplicationName(appName);
...
yarnClient.submitApplication(appContext);   // 将应用程序提交到 ResourceManager 上
```

> [!note] 五步套路
> `createYarnClient()` → `init(conf)` → `start()` → `createApplication()` → `submitApplication(appContext)`。
> **注意它是"服务对象"**（有 `init`/`start`），正是第 3 章服务库的应用。

**局限（必背）**：一个功能完备的客户端，**不仅要与 RM 交互，还需要与 AM 交互**，以查询**应用程序内部的信息**（通常 **RM 中没有与某个具体应用程序相关的信息**）或**控制应用程序内部的任务**（比如杀死任务）。
**这一部分需要由应用程序自己设计通信协议**（`YarnClient` 帮不了你）。

#### 4.3 ApplicationMaster 设计

**总体**：AM 需要与 **RM 和 NM 两个服务**交互 —— **通过与 RM 交互，AM 可获得任务计算所需的资源**；**通过与 NM 交互，AM 可启动计算任务，并监控它完成**。

##### 4.3.1 ApplicationMaster 编写流程

AM 编写分为 **AM-RM** 和 **AM-NM** 两部分。

###### AM-RM 编写流程（3 个步骤 / 3 个 API）

**步骤 1：`ApplicationMasterProtocol#registerApplicationMaster` —— 注册**

注册信息封装到 Protocol Buffers 消息 **`RegisterApplicationMasterRequest`** 中，主要字段（**字段名是 protobuf 文件中定义的名称**）：

| 字段 | 含义 / 设置方式 |
|---|---|
| `host` | AM 本次启动所在节点的 host；可通过 `RegisterApplicationMasterRequest#setHost` 修改 |
| `rpc_port` | AM 本次启动**对外的 RPC 端口号** |
| `tracking_url` | AM **对外提供的 Web URL**，客户端可通过该 `tracking_url` 查询应用程序执行状态；通过 `RegisterApplicationMasterRequest#setTrackingUrl` 设置 |

注册后收到 **`RegisterApplicationMasterResponse`**，主要包含：

| 返回字段 | 含义 |
|---|---|
| **`maximumCapability`** | **最大可申请的单个 Container 占用的资源**；通过 `getMaximumCapability` 获取 |
| `client_to_am_token_master_key` | `ClientToAMToken` master key |
| `application_ACLs` | **应用程序访问控制列表** |

```java
// 定义一个 ApplicationMasterProtocol 协议的 RPC 客户端
ApplicationMasterProtocol rmClient = (ApplicationMasterProtocol)
    rpc.getProxy(ApplicationMasterProtocol.class, rmAddress, conf);
RegisterApplicationMasterRequest request =
    recordFactory.newRecordInstance(RegisterApplicationMasterRequest.class);
synchronized (this) {
  request.setApplicationAttemptId(appAttemptId);
}
...                                   // 变量赋值
request.setHost(appHostName);         // 设置所在 host
request.setRpcPort(appPortName);      // 设置对外 Port
request.setTrackingUrl(url);          // 设置 tracking url
RegisterApplicationMasterResponse response = rmClient.registerApplicationMaster(request);
```

**步骤 2：`ApplicationMasterProtocol#allocate` —— 申请资源（心跳循环，全章最重要）**

AM 负责**把应用程序需要的资源转化为 RM 能识别的格式**，通过 `allocate` 告诉 RM。该函数**只有一个参数 `AllocateRequest`**，主要字段：

| 字段 | 含义 |
|---|---|
| **`ask`** | AM 请求的**资源列表**，每个资源请求用 **`ResourceRequest`** 表示；`AllocateRequest.getAskList` / `setAskList` 获取和设置 |
| **`release`** | AM **释放的 Container 列表**；当**任务完成**、**收到的资源无法使用而主动释放**、或**主动放弃分配的 Container** 等情况时释放 |
| `response_id` | **本次通信的应答 ID，唯一** |
| `progress` | **应用程序执行进度** |
| `blacklist_request` | 请求**加入/移除黑名单列表**，含 `blacklist_additions`（加入）和 `blacklist_removals`（移除） |

**`ResourceRequest` 的 5 个字段（必背）**：

| 字段 | 含义 |
|---|---|
| `priority` | 资源优先级，**为一个正整数，值越小，优先级越高** |
| `resource_name` | 期望资源所在的**节点或机架**；如果是 **`"*"`**，表示**任何节点上的资源均可以** |
| `capability` | 所需的资源量，**当前支持 CPU 和内存** |
| `num_containers` | 需要**满足以上条件的资源数目** |
| `relax_locality` | **是否在没有满足本地性资源时，自动选择其他资源**；**默认 `true`**；该机制源于**类 MapReduce 应用中的数据本地性优化机制** |

> [!warning] 易错点①：`allocate` 必须周期性调用，即使不需要资源
> 书中原话：**即使 AM 不需要任何资源，它仍需要周期性调用 `allocate` 函数以维持与 RM 之间的心跳**；否则，**如果一定时间内 RM 未收到任何来自 AM 的消息，系统会认为它已经死掉，将从系统中移除或触发容错机制**。
> **维持心跳的另一个功能**：**周期性询问 RM 是否存在分配给应用程序的资源，如果有，主动获取**（这解释了第 2 章步骤 4 的"轮询"）。

**调用 `allocate` 后收到 `AllocateResponse`，字段（必背）**：

| 返回字段 | 含义 / getter |
|---|---|
| **`a_m_command`** | AM 需执行的命令，两个取值：**`AM_RESYNC`（重启）** 和 **`AM_SHUTDOWN`（关闭）**。**RM 重启或应用程序出现不一致状态**时可能要求 AM 重启；**节点处于黑名单时** RM 让 AM 关闭；`getAMCommand` 获取 |
| `response_id` | 本次通信的应答 ID，唯一 |
| **`allocated_containers`** | **分配给该应用程序的 Container 列表**。RM 将每份可用资源封装成一个 Container，AM 收到后**在这个 Container 中运行一个任务**；`getAllocatedContainers` 获取 |
| `completed_container_statues` | 运行完成的 Container 状态列表，状态可能是**运行成功、运行失败和被杀死**；`getCompletedContainersStatuses` 获取 |
| `limit` | **目前集群可用的资源总量**；`getAvailableResources` 获取 |
| `updated_nodes` | **当前集群中所有节点运行状态列表**；`getUpdatedNodes` 获取 |
| `num_cluster_nodes` | 当前集群中**可用节点总数** |
| **`preempt`** | **资源抢占信息**。当 RM 将要抢占某个资源时，会**提前发送一个资源列表让 AM 主动释放**；如果 AM **在一定时间内未释放，则强制回收**。用 `getPreemptionMessage` 获取（详见下） |

**`preempt` 的两类信息（第 5 章资源抢占的伏笔）**：

| 类型 | 含义 |
|---|---|
| **`strictContract`** | **必须释放的 Container 列表** —— RM 指定**要求一定要释放这些 Container 占用的资源** |
| **`contract`** | 包含**资源总量和 Container 列表**信息 —— AM **可释放这些 Container，或释放任意几个占用资源总量达到指定资源量的 Container**（**有选择权**） |

> [!warning] 易错点②：资源申请是"覆盖式"的
> 书中原话：**YARN 采用了覆盖式资源申请方式，即 AM 每次发出的资源请求，会覆盖掉之前在同一节点且优先级相同的资源请求。**
> 这意味着：**如果某一轮心跳你不再重复发出某个 ResourceRequest，RM 会认为你不再需要它。** 所以 AM 的 `askList` 通常是"**全量重发**"，而不是"增量补发"。

**简化代码（心跳循环范式）**：

```java
..// 变量赋值
while (1) {                          // 维持与 RM 之间的心跳
  synchronized (this) {
    askList = new ArrayList<ResourceRequest>(ask);
    releaseList = new ArrayList<ContainerId>(release);
    AllocateRequest allocateRequest = BuilderUtils.newAllocatedRequest(appAttemptId,
        lastResponseId, progressIndicator, askList, releaseList, null);
  }
  // 向 ResourceManager 申请资源，同时领取新分配的资源
  allocateResponse = rmClient.allocate(allocateRequest);
  // 根据 ResourceManager 的应答设计后面逻辑
  ...
  Thread.sleep(1000);
}
```

**步骤 3：`ApplicationMasterProtocol#finishApplicationMaster` —— 通知完成并退出**

参数类型 **`FinishApplicationMasterRequest`**，字段：

| 字段 | 含义 |
|---|---|
| `diagnostic` | **诊断信息**。AM 运行失败后会**记录错误原因以便于后期诊断** |
| `tracking_url` | AM 对外提供的追踪 Web URL |
| `final_application_status` | **AM 最终所处状态**，取值：**`APP_UNDEFINED`（未定义）、`APP_SUCCESSED`（运行成功）、`APP_FAILED`（运行失败）、`APP_KILLED`（被杀死）** |

> [!note] 返回值
> 成功执行后收到 `FinishApplicationMasterResponse`，**目前该返回值未包含任何信息**。

```java
FinishApplicationMasterRequest request =
    recordFactory.newRecordInstance(FinishApplicationMasterRequest.class);
request.setAppAttemptId(appAttemptId);             // 设置 Application ID
request.setFinishApplicationStatus(appStatus);     // 设置最终状态
if (appMessage != null) {
  request.setDiagnostics(appMessage);              // 设置诊断信息
}
if (appTrackingUrl != null) {
  request.setTrackingUrl(appTrackingUrl);          // 设置 trackingURL
}
rmClient.finishApplicationMaster(request);         // 通知 ResourceManager 自己退出
```

> [!note] 循环位置
> **AM 将重复步骤 2，不断为应用程序申请资源，直到资源满足或整个应用程序运行完成**（步骤 1 一次、步骤 3 一次、步骤 2 循环 N 次）。

###### AM-NM 编写流程（3 个步骤 / 3 个 API）

**步骤 1：`ContainerManagementProtocol#startContainer` —— 启动 Container**

AM **将申请到的资源二次分配给内部的任务**，并通过 `startContainer` 与对应的 NM 通信以启动 Container（**包含任务描述、资源描述等信息**）。参数类型 **`StartContainerRequest`**，自身包含**两个字段**：

| 字段 | 含义 |
|---|---|
| **`container_launch_context`** | 封装了 **Container 执行环境**（见下表） |
| `container_token` | Container 启动时的**安全令牌** |

**`container_launch_context` 的 6 个子字段（全部 key/value 或具体值）**：

| 子字段 | 含义 |
|---|---|
| `localResources` | Container 执行所需的**本地资源**，如**字典、JAR 包或可执行文件**等，以 **key/value** 格式保存 |
| `tokens` | Container 执行所需的各种 **Token** |
| `service_data` | **附属服务**所需的数据，以 key/value 格式保存 |
| `environment` | Container 执行所需**环境变量**，以 key/value 格式保存 |
| `command` | Container 执行命令，**需要一条 shell 命令** |
| `application_ACLs` | 应用程序访问控制列表，以 key/value 格式保存 |

**返回值 `StartContainersResponse` 的字段**：

| 字段 | 含义 / getter |
|---|---|
| `services_meta_data` | **附属服务返回的元数据信息**；`getAllServicesMetaData` 获取 |
| `succeeded_requests` | **成功运行的 Container 列表**；`getSuccessfullyStartedContainers` 获取 |
| `failed_requests` | **运行失败的 Container 列表**；`getFailedRequests` 获取 |

```java
String cmIpPortStr = container.getNodeId().getHost() + ":" + container.getNodeId().getPort();
InetSocketAddress cmAddress = NetUtils.createSocketAddr(cmIpPortStr);
this.cm = (ContainerManagementProtocol)
    rpc.getProxy(ContainerManagementProtocol.class, cmAddress, conf);
ContainerLaunchContext ctx = Records.newRecord(ContainerLaunchContext.class);
...                                      // 设置 ctx 变量
StartContainerRequest startReq = Records.newRecord(StartContainerRequest.class);
startReq.setContainerLaunchContext(ctx);
startReq.setContainer(container);
try {
  cm.startContainer(startReq);
} catch (YarnRemoteException e) {
  // 启动失败
}
```

> [!note] 关键：AM 是"主动连 NM"的
> 注意 `rpc.getProxy(..., cmAddress, conf)` 里的地址是**从 `container.getNodeId()` 拿到的**——**AM 先拿到 Container（含节点信息），再主动连那个 NM**。这是 AM→NM 通信方向的体现（对应第 2 章协议 ④）。

**步骤 2：`getContainerStatus` —— 查询 Container 状态**

为了**实时掌握各个 Container 运行状态**，AM 通过 RPC 函数 `getContainerStatus` 向 NM 询问 Container 运行状态；**一旦发现某个 Container 运行失败，AM 可尝试重新为对应的任务申请资源**。

**步骤 3：`ContainerManagementProtocol#stopContainer` —— 释放 Container**

一旦一个 Container 运行完毕，AM 可通过 `stopContainer` 释放 Container。

> [!warning] 易错点：为什么"已经退出了"还要显式 stopContainer？
> 书中原话：**YARN 是一个资源管理系统，它不仅负责分配资源，还负责回收资源。** 当一个 Container 运行完成后，它会**主动确认 Container 是否将对应的资源释放了**；**任何一个 Container 运行结束后（此时 Container 可能已经退出且释放资源），AM 必须调用 `stopContainer` 释放 Container（确保真正释放）**。
> 不调用 → RM 侧该 Container 一直"占着"，**资源泄漏**，集群可用资源越来越少。

##### 4.3.2 ApplicationMaster 编程库

###### AM-RM 编程库

**动机**：同客户端一样，为简化编程，AM 与 RM 交互部分也可做成通用编程库。

**类关系**：

```
      AMRMClientAsyncImpl                    <<interface>>
              ↓                                  AMRMClient
              ↓ extends                     ↑        ↑
              ↓                             ↑extends ↑
        AMRMClientAsync ------1..1------> AMRMClientImpl
```

| 类 | 特点 |
|---|---|
| **`AMRMClientImpl`** | **阻塞式** —— **每个函数执行完成之后才返回** |
| **`AMRMClientAsync`** | 基于 `AMRMClientImpl` 的**非阻塞式**实现。AM 触发任何一个操作后，`AMRMClientAsync` **将之封装成事件放入事件队列后便返回**，**事件处理由一个专门的线程池完成** → **整个过程变成异步非阻塞** |

> [!note] 与第 3 章的呼应
> `AMRMClientAsync` 就是**第 3 章"事件库"思想在编程库上的落地**：操作 → 事件 → 队列 → 线程池异步处理。

**用户只需实现回调类 `AMRMClientAsync.CallbackHandler`**：

```java
public interface CallbackHandler {
  /*
    被调用时机：RM 为 AM 返回的心跳应答中包含完成的 Container 信息
    注意：如果心跳应答中同时包含完成的 Container 和新分配的 Container，
         则该回调函数将在 containerAllocated 之前调用
  */
  public void onContainersCompleted(List<ContainerStatus> statuses);

  /** 被调用时机：RM 为 AM 返回的心跳应答中包含新分配的 Container 信息 */
  public void onContainersAllocated(List<Container> containers);

  /** 被调用时机：RM 通知 AM 停止运行 */
  public void onShutdownRequest();

  /** 被调用时机：RM 管理的节点发生变化（比如健康变得不健康，节点不可用） */
  public void onNodesUpdated(List<NodeReport> updatedNodes);

  /** 被调用时机：任何异常出现 */
  public void onError(Throwable e);
}
```

**使用示例**：

```java
AMRMClientAsync.CallbackHandler allocListener = new MyCallbackHandler();
// 构造一个 AMRMClientAsync 句柄（第 1 个参数 1000 = 心跳间隔 ms）
asyncClient = AMRMClientAsync.createAMRMClientAsync(1000, allocListener);
asyncClient.init(conf);                       // 通过传入一个 YARNConfiguration 对象进行初始化
asyncClient.start();                          // 启动 asyncClient
// AM 向 RM 注册
RegisterApplicationMasterResponse response = asyncClient.registerApplicationMaster(
    appMasterHostName, appMasterHostPort, appMasterTrackingUrl);
// 添加 Container 请求
asyncClient.addContainerRequest(containerRequest);
..                                            // 等待应用程序运行结束
asyncClient.unregisterApplicationMaster(status, appMsg, null);
asyncClient.stop();
```

**其他主要接口**：

```java
// 向 RM 注册 AM
public abstract RegisterApplicationMasterResponse registerApplicationMaster(
    String appHostName, int appHostPort, String appTrackingUrl) throws YarnException, IOException;
// 通知 RM 注销 AM
public abstract void unregisterApplicationMaster(
    FinalApplicationStatus appStatus, String appMessage, String appTrackingUrl)
    throws YarnException, IOException;
// 添加资源(Container)请求
public abstract void addContainerRequest(T req);
// 移除资源(Container)请求
public abstract void removeContainerRequest(T req);
// 请求释放资源
public abstract void releaseAssignedContainer(ContainerId containerId);
```

###### AM-NM 编程库

**为什么叫 `NMClient` 而不是 `AMNMClient`（必背理由）**：
由于 **ResourceManager 也要与 **NodeManager** 交互以启动应用程序的 AM**，因此该编程库**也可用在 RM 的实现逻辑中**，所以名称不再是 `AMNMClient`，而是 **`NMClient`**。

```
      NMClientAsyncImpl                    <<interface>>
              ↓                                 NMClient
              ↓ extends                  ↑extends ↑
              ↓                          ↑        ↑
        NMClientAsync ----1...1------> NMClientImpl
```

- **`NMClientImpl`**：**阻塞式**。
- **`NMClientAsync`**：基于 `NMClientImpl` 的**非阻塞**实现。
- 用户实现 **`NMClientAsync.CallbackHandler`**，提供 **6 个回调函数**：

| 回调函数 | 触发时机 |
|---|---|
| `onContainerStarted(containerId, allServiceResponse)` | 接收到**启动 Container 请求**时 |
| `onContainerStatusReceived(containerId, containerStatus)` | NM 应答（对之前**查询状态**指令的应答）Container 当前状态时 |
| `onContainerStopped(containerId)` | NM 应答（对之前**停止 Container** 指令的应答）Container 已经停止时 |
| `onStartContainerError(containerId, t)` | NM **启动 Container 过程中抛出异常**时 |
| `onGetContainerStatusError(containerId, t)` | **查询 Container 运行状态**时抛出异常 |
| `onStopContainerError(containerId, t)` | NM **停止 Container 过程中**抛出异常时 |

**使用示例**：

```java
// 构造一个 NMClientAsync 句柄
NMClientAsync asyncClient = new NMClientAsyncImpl(new MyCallbackHandler());
asyncClient.init(conf);                       // 初始化 asyncClient
asyncClient.start();                          // 启动 asyncClient
// 构造 Container 信息
ContainerLaunchContext ctx = Records.newRecord(ContainerLaunchContext.class);
..                                            // 设置 ctx
// 启动 Container
asyncClient.startContainerAsync(container, ctx);
// 获取 Container 状态
asyncClient.getContainerStatusAsync(container.getId(), container.getNodeId(),
    container.getContainerToken());
// 停止 Container
asyncClient.stopContainerAsync(container.getId(), container.getNodeId(),
    container.getContainerToken());
asyncClient.stop();
```

> [!note] 三个方法名规律
> `startContainerAsync` / `getContainerStatusAsync` / `stopContainerAsync` —— **带 `Async` 后缀 = 扔进队列立即返回，结果通过回调拿**。

#### 4.4 YARN 应用程序实例

介绍 YARN 自带的 Application 实例，**它们已经具备一个应用程序的所有功能，其他任何应用程序可以在其上扩展而来**。

##### 4.4.1 DistributedShell

**是什么**：一个**可分布式运行的 Shell 命令程序**，可提供**并行执行用户提供的 shell 命令或脚本**。

**使用方法**：

```bash
./hadoop jar \
  share/hadoop/hadoop-yarn-application-distributedshell-*.jar \
  org.apache.hadoop.yarn.applications.distributedshell.Client \
  [COMMAND_OPTIONS]
```

**`COMMAND_OPTIONS` 参数表（必背）**：

| 参数 | 含义 |
|---|---|
| `-appname <arg>` | 应用程序名称，**默认为 `DistributedShell`** |
| `-priority <arg>` | 优先级，**默认 0** |
| `-queue <arg>` | 应用程序被提交到的**队列名称** |
| `-timeout <arg>` | 超时时间（**单位：毫秒**） |
| `-master_memory <arg>` | **AM 占用的内存**（单位：MB） |
| `-jar <arg>` | 包含 AM 实现的 jar 包 |
| `-shell_script <arg>` | shell 脚本 |
| `-shell_command <arg>` | shell 命令 |
| `-shell_args <arg>` | 运行 shell 脚本的**输入参数** |
| `-shell_env <arg>` | 运行 shell 脚本所需的**环境变量**，以 **`key=env_val`** 形式定义 |
| `-shell_cmd_priority <arg>` | shell 命令所在 Container 的**优先级** |
| `-container_memory <arg>` | 运行 shell 命令或者脚本**所需的内存** |
| `-num_containers <arg>` | shell 命令**并发执行数目** |
| `-log_properties <arg>` | 指定 `log4j.properties` |

**运行实例**：

```bash
./hadoop jar \
  share/hadoop/hadoop-yarn-application-distributedshell-*.jar \
  org.apache.hadoop.yarn.applications.distributedshell.Client \
  --jar share/hadoop/hadoop-yarn-application-distributedshell-*.jar \
  --shell_command ls \
  --num_containers 10 \
  --container_memory 350 \
  --master_memory 350
```

**① 客户端实现要点**

客户端实现方法与前面描述的步骤一致，主要提供**两个函数**：用于**应用程序提交**（并**监控它的运行过程直到运行完成**）和**杀死应用程序**。

**注意点 1：shell 脚本处理（巧妙设计）**

如果用户指定一个 shell 脚本，客户端**首先将脚本内容写入 HDFS 的 `/user/$user/$appName/$appId/ExecShellScript.sh` 文件中**，并将该文件信息写入以下**三个环境变量**：

| 环境变量 | 含义 |
|---|---|
| `DISTRIBUTEDSHELLSCRIPTLOCATION` | shell 脚本在 **HDFS 上的位置** |
| `DISTRIBUTEDSHELLSCRIPTTIMESTAMP` | shell 脚本**最近修改时间** |
| `DISTRIBUTEDSHELLSCRIPTLEN` | shell 脚本**长度** |

而 **AM 会获取这三个环境变量信息，用于验证文件的可用性，以及进一步将文件加入到文件分发列表中**。

> [!note] 为什么这么绕？
> 因为**脚本是客户端本地的文件，而 AM/Container 跑在任意节点上**。唯一可靠的分发通道是 **HDFS + 环境变量**。这套"**先传 HDFS，再用环境变量传位置/时间戳/长度**"的模式是 YARN 应用分发本地资源的通用套路（`localResources` 机制）。

**注意点 2：构建 AM 启动命令**（`ApplicationSubmissionContext` 中**最重要的字段**）

```bash
java -Xmx 350m \
  org.apache.hadoop.yarn.applications.distributedshell.ApplicationMaster \
  --container_memory 350 \
  --num_containers 10 \
  --priority 10 \
  --shell_command ls
```

**AM 会进一步读取这些参数**完成资源申请和 Container 启动等工作。

**② AM 实现**

AM 启动时，**将所需的所有资源一次性发给 RM**：

```java
for (int i = 0; i < numTotalContainers; i++) {
  ContainerRequest containerAsk = setupContainerAskForRM();
  // resourceManager 是一个 AMRMClientAsync 对象
  resourceManager.addContainerRequest(containerAsk);
}

private ContainerRequest setupContainerAskForRM() {
  Priority pri = Records.newRecord(Priority.class);       // 设置优先级
  pri.setPriority(requestPriority);
  Resource capability = Records.newRecord(Resource.class);
  capability.setMemory(containerMemory);                  // 设置资源量（内存）
  ContainerRequest request = new ContainerRequest(capability, null, null, null, pri);
  return request;
}
```

> [!note] 注意 `ContainerRequest` 的 5 个参数
> `new ContainerRequest(capability, nodes, racks, priority, ...)` 这里传了 **`null, null, null`** → 表示**不指定节点和机架**（等价于 `resource_name = "*"`），配合 `relax_locality=true` 由 RM 自由调度。

**AM 的行为**：一旦 AM 收到一个 Container 后，**将启动一个独立线程与对应的 NM 通信，以运行任务**；如果发现某个 Container 被杀死，**AM 会为它重新申请资源**。

**回调类 `RMCallbackHandler` 核心逻辑**：

```java
private class RMCallbackHandler implements AMRMClientAsync.CallbackHandler {
  @Override
  public void onContainersCompleted(List<ContainerStatus> completedContainers) {
    for (ContainerStatus containerStatus : completedContainers) {
      // Container 应该处于完成状态，可能是成功、失败或被杀死
      assert (containerStatus.getState() == ContainerState.COMPLETE);
      int exitStatus = containerStatus.getExitStatus();
      if (0 != exitStatus) {                          // 运行失败
        if (ContainerExitStatus.ABORTED != exitStatus) {
          numCompletedContainers.incrementAndGet();
          numFailedContainers.incrementAndGet();
        } else {                                       // 被杀死，需重新申请
          numAllocatedContainers.decrementAndGet();
          numRequestedContainers.decrementAndGet();
        }
      } else {                                         // 运行成功
        numCompletedContainers.incrementAndGet();
      }
    }
    // 如果 Container 被杀死的，需要重新申请资源
    int askCount = numTotalContainers - numRequestedContainers.get();
    numRequestedContainers.addAndGet(askCount);
    if (askCount > 0) {
      for (int i = 0; i < askCount; ++i) {
        ContainerRequest containerAsk = setupContainerAskForRM();
        amRMClient.addContainerRequest(containerAsk);
      }
    }
    if (numCompletedContainers.get() == numTotalContainers) {
      done = true;
    }
  }

  @Override
  public void onContainersAllocated(List<Container> allocatedContainers) {
    numAllocatedContainers.addAndGet(allocatedContainers.size());
    for (Container allocatedContainer : allocatedContainers) {
      LaunchContainerRunnable runnableLaunchContainer =
          new LaunchContainerRunnable(allocatedContainer, containerListener);
      Thread launchThread = new Thread(runnableLaunchContainer);
      // 每个 Container 由一个独立线程启动
      launchThreads.add(launchThread);
      launchThread.start();
    }
  }

  @Override
  public void onShutdownRequest() { done = true; }

  @Override
  public void onNodesUpdated(List<NodeReport> updatedNodes) {}

  @Override
  public float getProgress() {
    // set progress to deliver to RM on next heartbeat
    float progress = (float) numCompletedContainers.get() / numTotalContainers;
    return progress;
  }

  @Override
  public void onError(Throwable e) {
    done = true;
    amRMClient.stop();
  }
}
```

> [!note] 三个计数器的语义（容错的核心）
> - `numRequestedContainers`：已向 RM 请求的总数；
> - `numAllocatedContainers`：RM 已分配的总数；
> - `numCompletedContainers`：已完成（成功或失败）的总数。
>
> **容器被杀（exitStatus == `ContainerExitStatus.ABORTED`）时，把 request 和 allocated 计数都减回去，然后按 `numTotalContainers - numRequestedContainers` 补足差额重新申请** —— 这就是"**失败重试**"的完整实现，也是所有 YARN AM 的容错模板。

##### 4.4.2 Unmanaged AM

**问题**：在 YARN 中，一个 AM **需要占用一个 Container**，该 Container **可能位于任意一个 **NodeManager** 上**，**这给 AM 调试带来很大麻烦**。

**方案**：YARN 引入一种新的 AM —— **Unmanaged AM**：**这种 AM 运行在客户端，不再由 RM 启动和销毁**。用户只需在提交应用程序时**设置一个参数**，YARN 便允许**将 AM 运行在客户端的一个单独进程中**。

**工作步骤（4 步）**：

| 步骤 | 内容 |
|---|---|
| ① | 通过 RPC 函数 `ApplicationClientProtocol#getNewApplication` 获取一个 **Application ID** |
| ② | 创建一个 `ApplicationSubmissionContext` 对象，填充各个字段，并调用 **`ApplicationClientProtocol.setUnmanagedAM(true)`** 设置启用 Unmanaged AM 的**标志位** |
| ③ | 通过 RPC 函数 `ApplicationClientProtocol#submitApplication` 将应用程序提交到 RM 上，并监控 Application 运行状态 |
| ④ | **在客户端中的一个独立线程启动 AM**，然后等待 AM 运行结束并向 RM 报告应用程序运行结束 |

> [!note] 与 `unmanaged_am` 字段的关系
> 步骤 ② 的 `setUnmanagedAM(true)` 正是 4.2.1 里 `ApplicationSubmissionContext` 的 **`unmanaged_am`** 字段。两处前后呼应。

**示例程序 `UnmanagedAMLauncher`**：用户可指定一个运行在 AM 中的 shell 命令，**一旦该命令运行结束后，AM 便退出，进而整个应用程序退出**。

```bash
./hadoop jar \
  share/hadoop/hadoop-yarn-applications-unmanaged-am-launcher-*.jar \
  org.apache.hadoop.yarn.applications.unmanagedamlauncher.UnmanagedAMLauncher \
  [COMMAND_OPTIONS]
```

> [!tip] 调试技巧（实用）
> 开发自己的 AM 时，**先用 Unmanaged AM 模式在客户端进程里跑**，可以直接看到 `System.out` 和异常堆栈、可以下断点；**等逻辑稳定后再切回托管模式**（由 RM 启动）。这能省掉大量"翻 RM/NM 日志找 AM 崩溃原因"的时间。

> [!question] 第 4 章自测
> 1. 在 YARN 上跑一个新应用要写哪两个组件？各自职责？
> 2. 编写一个 YARN 应用涉及哪 **3 个 RPC 协议**？（为什么不是第 2 章的 5 个？）
> 3. 客户端步骤 1、2 分别调用什么 RPC 函数？`getNewApplication` 返回哪两项信息？
> 4. `Records.newRecord` 为什么不能用 `new`？序列化工厂参数名与默认值是什么？
> 5. `ApplicationSubmissionContext` 有哪些字段？`am_container_spec` 又有哪些子字段？
> 6. `cancel_tokens_when_complete` 通常设成什么？什么时候不这么设？
> 7. 为什么 AM 启动后客户端要改去和 AM 通信？（提示：RM 负载 + RM 里没有 task 级信息）
> 8. `YarnClient` 的五步套路是什么？它的**局限**是什么？
> 9. AM-RM 三个 API 分别是什么？`registerApplicationMaster` 请求带哪 3 个字段、响应带哪 3 个字段？
> 10. `ResourceRequest` 的 5 个字段？`priority` 数值大小与优先级的关系？`resource_name="*"` 与 `relax_locality` 默认值？
> 11. **为什么不需要资源也要周期性调 `allocate`？**
> 12. `AllocateResponse` 的 8 个字段？`a_m_command` 两个取值分别何时触发？`preempt` 的 `strictContract` 与 `contract` 有什么区别？
> 13. **什么是"覆盖式资源申请"？** 对 AM 的 `askList` 构造有什么影响？
> 14. AM-NM 三个 API 分别是什么？`container_launch_context` 的 6 个子字段？
> 15. **Container 已经退出了为什么还必须调 `stopContainer`？**
> 16. `AMRMClientImpl` 与 `AMRMClientAsync` 的区别？`AMRMClientAsync.CallbackHandler` 的 5 个回调与触发时机？
> 17. AM-NM 编程库为什么不叫 `AMNMClient` 而叫 `NMClient`？`NMClientAsync.CallbackHandler` 的 6 个回调？
> 18. DistributedShell 的启动命令？`-num_containers` / `-container_memory` / `-master_memory` 各自管什么？
> 19. DistributedShell 客户端上传 shell 脚本到 HDFS 的**路径格式**是什么？用了哪 3 个环境变量？为什么？
> 20. Unmanaged AM 解决什么问题？启用它的关键 API 调用是什么？4 个工作步骤？

### 第 5 章 ResourceManager 剖析

> [!tip] 本章定位
> 全书**最硬核**的一章，也是**最值得反复复习**的一章。读完要能在白纸上画出：
> **RM 的 7 大模块**（用户交互 / NM 管理 / AM 管理 / Application 管理 / 状态机管理 / 资源分配 / + 安全）→ **4 类状态机**（`RMApp` / `RMAppAttempt` / `RMContainer` / `RMNode`）→ **一个应用从提交到结束的 17 步**（5.7.1）→ **资源分配的"两阶段循环"**（5.7.2）→ **4 种超时**（Container / AM Container / AM / NM）→ **HA 主备切换**（5.9）。
> 本章几乎每个组件名字都是考点，建议配合 3.5.4 的**状态机可视化**命令出图复习。

> [!abstract] 章前引子
> 同 MRv1 一样，**YARN** 也采用 **Master/Slave 架构**：**Master 实现为 ResourceManager**，负责整个集群资源的管理与调度；**Slave 实现为 NodeManager**，负责单个节点的资源管理与任务启动。
> **ResourceManager 是整个 YARN 中最重要的组件之一，它的设计直接决定了系统的可扩展性、可用性和容错性**。
> 它负责集群中所有资源的**统一管理和分配**：**接收来自各个 NM 的资源汇报信息，并把这些信息按照一定的策略分配给各个应用程序（实际上是分配给 **ApplicationMaster**）**。

#### 5.1 概述

##### 5.1.1 ResourceManager 基本职能

RM 需要通过 **3 个 RPC 协议**与 NM 和各个应用的 AM 交互（此处列出的是书中本节明确讲解的 3 个）：

| RPC 协议 | 交互方 | 内容 | 角色 |
|---|---|---|---|
| ① **`ResourceTracker`** | NM → RM | NM 向 RM **注册、汇报节点健康状况和 Container 运行状态**，并**领取 RM 下达的命令**（这些命令包括**重新初始化、清理 Container** 等） | **RM 扮演 RPC Server**（由内部组件 **`ResourceTrackerService`** 实现），**NM 扮演 RPC Client** |
| ② **`ApplicationMasterProtocol`** | AM → RM | 应用的 AM 通过该协议向 RM **注册、申请和释放资源** | RM Server / AM Client |
| ③ **`ApplicationClientProtocol`** | Client → RM | 客户端通过该协议向 RM **提交应用程序、查询应用程序状态和控制应用程序**（比如**杀死应用程序**）等 | RM Server / Client Client |

```
   (RPC Client)                                          (RPC Client)
 Application Client                                       NodeManager
        ↑ ApplicationClientProtocol        ResourceTrackerProtocol ↑
        └──────────> ┌──────────────┐ <──────────────────────────┘
                     │ ClientRMService│    ResourceTrackerService (RPC Server)
                     │  (RPC Server)  │    ResourceTrackerService (RPC Server)
                     └─────── ResourceManager ───────┘
```

**概括起来，RM 主要完成 4 个功能（必背）**：

| # | 功能 |
|---|---|
| ① | **与客户端交互**，处理来自客户端请求 |
| ② | **启动和管理 ApplicationMaster**，并在它运行失败时**重新启动**它 |
| ③ | **管理 NodeManager**，接收来自 NM 的资源汇报信息，并向 NM 下达管理命令（比如**杀死 Container** 等） |
| ④ | **资源管理与调度**，接收来自 AM 的资源申请，并为之分配资源 |

##### 5.1.2 ResourceManager 架构

RM 由 **7 个模块**组成（**这是全章的骨架表，必须背下来**）：

| # | 模块 | 组件 | 职责要点 |
|---|---|---|---|
| **1** | **用户交互模块** | `ClientRMService`、`AdminService`、`WebApp` | 分别针对**普通用户、管理员用户和 Web** 提供**三种对外服务** |
| **2** | **NM 管理模块** | `NMLivelinessMonitor`、`NodesListManager`、`ResourceTrackerService` | 见 5.4 |
| **3** | **AM 管理模块** | `AMLivelinessMonitor`、`ApplicationMasterLauncher`、`ApplicationMasterService` | 见 5.3 |
| **4** | **Application 管理模块** | `ApplicationACLsManager`、`RMAppManager`、`ContainerAllocationExpirer` | 见 5.5 |
| **5** | **状态机管理模块** | `RMApp`、`RMAppAttempt`、`RMContainer`、`RMNode` | 见 5.6 |
| **6** | **资源分配模块** | **`ResourceScheduler`** | **插拔式**资源调度器；YARN 自带**一个批处理资源调度器 FIFO** 和**两个多用户调度器**（Capacity Scheduler / Fair Scheduler） |
| **7** | （安全模块，书中归入其他模块） | — | — |

**① 用户交互模块的三个服务**：

| 服务 | 服务对象 | 说明 |
|---|---|---|
| **`ClientRMService`** | **普通用户** | 处理来自客户端各种 RPC 请求，比如**提交应用程序、终止应用程序、获取应用程序运行状态**等 |
| **`AdminService`** | **管理员** | RM 为管理员提供**一套独立的服务接口**，目的是**防止大量的普通用户请求使管理员发送的管理员命令饿死**；管理员通过这些接口**更新 ACL 列表、更新队列信息**等 |
| **`WebApp`** | Web | 为了更好地**展示资源使用情况**，YARN 提供一个 web 界面 |

> [!warning] 易错点：为什么要给管理员"独立服务"？
> 不是安全隔离（虽然也有），主要是**防饿死**——普通用户请求量大时，管理员的紧急运维命令**排不上队**。这是**运维可用性**设计。

**② NM 管理模块的三个组件**：

| 组件 | 职责 |
|---|---|
| **`NMLivelinessMonitor`** | 监控 NM 是否活着：如果一个 NM 在一定时间（**默认 10 min**）内未汇报心跳信息，则认为它死掉了，需**将其从集群中移除** |
| **`NodesListManager`** | 维护**正常和异常节点列表**，管理 **exclude 和 include 节点列表**；在配置文件中配置，**可动态加载** |
| **`ResourceTrackerService`** | 处理来自 NM 的请求，主要包括**注册和心跳**（注册是 NM 启动时发生的）；作为应答，可为 NM 返回**待释放的 Container 列表、Application 列表**等信息 |

**③ AM 管理模块的三个组件**：

| 组件 | 职责 |
|---|---|
| **`AMLivelinessMonitor`** | 监控 AM 是否活着：如果一个 AM 在一定时间（**默认 10 min**）内未汇报心跳信息，则认为它死掉了，**它上面所有正在运行的 Container 将被置为失败状态**，而 **AM 本身会被重新分配到另一个节点上执行**（**可指定每个 AM 的尝试次数，默认为 2**） |
| **`ApplicationMasterLauncher`** | **与某个 NM 通信，要求它为某个应用程序启动 AM** |
| **`ApplicationMasterService`（AMS）** | 处理来自 AM 的请求，主要包括**注册和心跳**（注册发生在 AM 启动时）；AMS 为之返回**新分配的 Container、失败的 Container、待抢占的 Container 列表**信息 |

**④ Application 管理模块的三个组件**：

| 组件 | 职责 |
|---|---|
| **`ApplicationACLsManager`** | 管理应用程序访问权限，**两部分权限：查看权限和修改权限**。查看权限主要用于**查看应用程序基本信息**；修改权限主要用于**修改应用程序优先级、杀死应用程序**等 |
| **`RMAppManager`** | 管理应用程序的**启动和关闭** |
| **`ContainerAllocationExpirer`** | 当 AM 收到 RM 新分配的一个 Container 后，**必须在一定时间（默认 10 min）内在对应的 NM 上启动该 Container**，否则 **RM 将强制回收该 Container**，是否回收由该服务决定 |

**⑤ 状态机管理模块：RM 使用有限状态机维护有状态对象的生命周期，共 4 类**：

| 状态机 | 维护对象 | 说明 |
|---|---|---|
| **`RMApp`** | 一个**应用程序的整个运行周期**（从启动到运行结束） | 由于一个 Application 的生命周期可能会启动**多个 Application 运行实例（Application Attempt）**，因此可认为 **`RMApp` 维护的是同一个 Application 启动的所有运行实例的生命周期** |
| **`RMAppAttempt`** | **一次运行尝试（运行实例）**的整个生命周期 | 一个实例运行失败后可能再次启动一个重新运行，**每次启动称为一次运行尝试** |
| **`RMContainer`** | **一个 Container 的运行周期**（从创建到结束） | 由于 AM 会在 Container 描述的运行环境中启动任务，**Container 和任务的运行生命周期是一致的** |
| **`RMNode`** | **一个 **NodeManager** 的生命周期** | （原文注：一个节点上可以有多个 NodeManager） |

**⑥ 资源分配模块**：

- 只有一个组件 **`ResourceScheduler`** —— **资源调度器**，按照**一定约束条件（比如队列容量限制等）**将集群中的资源分配给各个应用程序。
- **`ResourceScheduler` 是一个插拔式模块**；YARN 自带**一个批处理资源调度器 FIFO** 和**两个多用户调度器**（Capacity Scheduler、Fair Scheduler）。

> [!info] 建议复习原书图表：5.1.2「ResourceManager 内部架构图」
> 核心结论：**RM 不是一个大而全的单体，而是"3 个对外 RPC Server + N 个内部服务 + 4 个状态机 + 1 个可插拔调度器"的组合体**，且**所有内部服务都通过中央异步调度器用事件串联**（呼应 3.4）。看这张图时按"**模块 → 组件 → 事件**"三层去记。

#### 5.2 用户交互模块

在 RM 中， **`ClientRMService` 和 `AdminService`** 两个服务分别负责处理来自**普通用户和管理员**的请求。

##### 5.2.1 ClientRMService

**它是一个 RPC Server，为来自客户端的各种 RPC 请求提供服务。**

```java
public class ClientRMService extends AbstractService implements ApplicationClientProtocol {
  ...
  protected void serviceStart() throws Exception {
    Configuration conf = getConfig();
    YarnRPC rpc = YarnRPC.create(conf);
    this.server =
      rpc.getServer(ApplicationClientProtocol.class, this,
            clientBindAddress,
            conf, this.rmDTSecretManager,
            conf.getInt(YarnConfiguration.RM_CLIENT_THREAD_COUNT,
                YarnConfiguration.DEFAULT_RM_CLIENT_THREAD_COUNT));
    ...
  }
}
```

> [!note] 与 3.3.8 的 `ResourceTrackerService` 对照
> 两者**骨架完全一致**：继承 `AbstractService` + 实现某个 `*Protocol` 接口 → `serviceStart()` 里 `YarnRPC.create(conf).getServer(...)` → 线程数由 `RM_XXX_CLIENT_THREAD_COUNT` 配置。**写一个 YARN RPC Server 就是这套模板。**

**`RMContext` —— RM 的"全局信息中枢"**

`ClientRMService` 类中**保留了一个 RM 上下文对象 `RMContext`**，通过该对象**可获知 RM 中绝大部分信息，包括节点列表、队列组织、应用程序列表等**，这样 `ClientRMService` 可以通过**查询 `RMContext`** 为客户端请求做出应答。

```java
public class RMContextImpl implements RMContext {
  private final Dispatcher rmDispatcher;   // 中央异步调度器

  private final ConcurrentMap<ApplicationId, RMApp> applications
    = new ConcurrentHashMap<ApplicationId, RMApp>();      // 应用程序列表

  private final ConcurrentMap<NodeId, RMNode> nodes
    = new ConcurrentHashMap<NodeId, RMNode>();            // 节点列表

  private final ConcurrentMap<String, RMNode> inactiveNodes
    = new ConcurrentHashMap<String, RMNode>();            // 非活跃节点列表

  private AMLivelinessMonitor amLivelinessMonitor;        // 运行中的 AM 心跳监控
  private AMLivelinessMonitor amFinishingMonitor;         // 运行完成的 AM 心跳监控
  private RMStateStore stateStore = null;                 // RM 状态保存处
  // Container 超时监控，应用程序必须在一定时间内使用分配到的 Container，否则将被回收
  private ContainerAllocationExpirer containerAllocationExpirer;
  ...
}
```

> [!note] 三个值得记住的细节
> 1. **`rmDispatcher` 是中央异步调度器** —— 再次印证"RM 本身就是一个 `AsyncDispatcher`"。
> 2. **有两个 `AMLivelinessMonitor`**：`amLivelinessMonitor`（运行中）和 `amFinishingMonitor`（运行完成中）——**正在收尾的 AM 也要监控**，否则收尾卡死就没人管了。
> 3. 容器都是 **`ConcurrentHashMap`** —— RM 内部高并发访问。

##### 5.2.2 AdminService

与 `ClientRMService` 类似，它**也是一个 RPC Server**。但**它的服务对象是管理员**。

| 要点 | 说明 |
|---|---|
| 管理员列表配置 | **由属性 `yarn.admin.acl` 指定**（在 **`yarn-site.xml`** 中设置） |
| 默认值 | **`"*"`** —— 表示**所有用户都是管理员**（**默认不安全，生产必须改**） |
| 实现 | 实现了 **`ResourceManagerAdministrationProtocol`** 协议的服务 |

```java
public class AdminService extends AbstractService implements ResourceManagerAdministrationProtocol {
  ...
  protected void serviceStart() throws Exception {
    Configuration conf = getConfig();
    YarnRPC rpc = YarnRPC.create(conf);
    this.server =
      rpc.getServer(ResourceManagerAdministrationProtocol.class, this, masterServiceAddress,
          conf, null,
          conf.getInt(YarnConfiguration.RM_ADMIN_CLIENT_THREAD_COUNT,
              YarnConfiguration.DEFAULT_RM_ADMIN_CLIENT_THREAD_COUNT));
    ...
  }
  ...
}
```

> [!warning] 生产环境红线
> `yarn.admin.acl` 默认 `"*"` 意味着**任何用户都能执行管理员操作**（如 `rmadmin -refreshNodes`）。**上线前必须在 `yarn-site.xml` 中显式配置为受控的用户/组列表。**

#### 5.3 ApplicationMaster 管理

**构成**：AM 管理部分主要由**三个服务**构成 —— **`ApplicationMasterLauncher`、`AMLivelinessMonitor` 和 `ApplicationMasterService`**，它们**共同管理应用程序的 AM 的生命周期**。

**完整流程（7 步，必背）**：

| 步骤 | 内容 |
|---|---|
| **步骤 1** | 用户向 YARN RM 提交应用程序，RM 收到提交请求后，**先向资源调度器申请用以启动 AM 的资源**，待申请到资源后，**再由 `ApplicationMasterLauncher` 与对应的 NM 通信，从而启动应用程序的 AM** |
| **步骤 2** | AM 启动完成后，`ApplicationMasterLauncher` 会通过**事件的形式，将刚刚启动的 AM 注册到 `AMLivelinessMonitor`**，以**启动心跳监控** |
| **步骤 3** | AM 启动后，**先向 `ApplicationMasterService` 注册**，并将自己**所在 host、端口号等信息汇报给它** |
| **步骤 4** | AM 运行过程中，**周期性向 `ApplicationMasterService` 汇报"心跳"信息**（"心跳"信息中**包含想要申请的资源描述**） |
| **步骤 5** | `ApplicationMasterService` 每次收到 AM 的心跳信息后，**将通知 `AMLivelinessMonitor` 更新该应用程序的最近汇报心跳的时间** |
| **步骤 6** | 当应用程序运行完成后，AM 向 `ApplicationMasterService` 发送请求，**注销自己** |
| **步骤 7** | `ApplicationMasterService` 收到注销请求后，**标注应用程序运行状态为完成**，同时**通知 `AMLivelinessMonitor` 移除对它的心跳监控** |

```
                    AMLivelinessMonitor <------------------------------┐
                  ↑-------↑                    ↑----↑                   ↑ ⑦ remove
                  ↑ ② add                       ↑ ⑤ update expire time   ↑
   ApplicationMasterLauncher                  ApplicationMasterService
        ↓                                            ↑------↑            ↑
        ↓ ① startContainer      ③ registerApplicationMaster  ④ allocate ↑
        ↓                                            ↑                   ↑ ⑥ finishApplicationMaster
        ↓--------------- ApplicationMaster -----------↑------------------┘
```

##### ① `ApplicationMasterLauncher`

**双重身份**：**它既是一个服务，也是一个事件处理器**。

- 处理 **`AMLauncherEvent` 类型的事件**，该类型事件有**两种**：
  - **`LAUNCH`** —— 请求**启动**一个 AM；
  - **`CLEANUP`** —— 请求**清理**一个 AM。
- **`ApplicationMasterLauncher` 维护一个线程池**，从而能够**尽快处理**这两种事件。

| 收到事件 | 行为 |
|---|---|
| **`LAUNCH`** | 与对应的 NM 通信，要求它**启动 AM**：**① 首先创建一个 `ContainerManagementProtocol` 协议的客户端** → **② 向对应的 NM 发起连接请求** → **③ 将启动 AM 所需的各种信息（启动命令、JAR 包、环境变量等）封装成一个 `StartContainerRequest` 对象** → **④ 通过 RPC 函数 `ContainerManagementProtocol#startContainer` 发送给对应的 NM** |
| **`CLEANUP`** | 与对应的 NM 通信，要求它**杀死 AM**；**整个过程与启动 AM 的过程类似** |

> [!note] 关键洞察
> **RM 启动 AM 的方式，和 AM 启动普通 Task 的方式，是同一个 RPC（`startContainer`）**。区别只是**发起方不同**：一个是 `ApplicationMasterLauncher`，一个是 AM 自己。这解释了为什么 NM 侧的编程库叫 `NMClient` 而不是 `AMNMClient`（见 4.3.2）。

##### ② `AMLivelinessMonitor`

该服务**周期性遍历所有应用程序的 AM**，如果一个 AM 在一定时间（**可通过参数 `yarn.am.liveness-monitor.expiry-interval-ms` 配置，默认 10 min**）内未汇报心跳信息，则认为它死掉了：

- **它上面所有正在运行的 Container 将被置为运行失败**（**RM 不会重新执行这些 Container**，它**只会通过心跳机制告诉对应的 AM，由 AM 决定是否重新执行**；如果需要，则 **AM 重新向 RM 申请资源**）；
- **如果 AM 运行失败，则由 RM 重新为它申请资源**，以便能**重新分配到另外一个节点上执行**。

> [!warning] 易错点：RM 不替 AM 重跑任务
> **RM 的容错边界 = 资源层面**。它只负责"**发现 Container 失败 + 回收资源 + 重开一个 AM**"；**是否重跑某个具体任务，是 AM 的决策**（呼应第 4 章 DistributedShell 回调里"被杀死就重新 `addContainerRequest`"）。

##### ③ `ApplicationMasterService`

**`ApplicationMasterService` 实现了 RPC 协议 `ApplicationMasterProtocol`**，负责处理 AM 的请求，包括**注册、心跳和清理**三种：

| 请求类型 | 发生时机 | 内容 |
|---|---|---|
| **注册** | **AM 启动时** | 请求包含 **AM 所在节点、RPC 端口号和 tracking URL** 等信息 |
| **心跳** | **周期性** | 包含**请求资源的类型描述、待释放的 Container 列表**等；**AMS 为之返回新分配的 Container** |
| **清理** | **应用程序运行结束时** | AM 向 RM 发送**清理应用程序的请求**，以**回收资源和清理各种内存空间** |

**`allocate` 的三个作用（必背，呼应 4.3.1）**：

1. **请求资源**；
2. **获取新分配的资源**；
3. **形成周期性心跳，告诉 RM 自己还活着**。

**结束**：AM 运行结束后，需通过 RPC 函数 **`ApplicationMasterProtocol#finishApplicationMaster`** 告诉 RM 自己运行结束，**可以回收资源（AM 所占用的 Container）和清理各种数据结果了**（比如**该 AM 从 `AMLivelinessMonitor` 监控列表中删除**）。

#### 5.4 NodeManager 管理

**构成**：NM 管理主要由**三个服务**构成 —— **`NMLivelinessMonitor`、`NodesListManager` 和 `ResourceTrackerService`**，它们共同管理 NM 的生存周期。

##### ① `NMLivelinessMonitor`

该服务**遍历集群中所有 NM**，如果一个 NM 在一定时间（**`yarn.nm.liveness-monitor.expiry-interval-ms`，默认 10 min**）内未汇报心跳信息，则认为它死掉了，**它上面所有正在运行的 Container 将被置为运行失败**。

> [!note] 与 AM 超时处理一致
> **RM 不会重新执行这些 Container**，它只会**通过心跳机制告诉 AM**，**由 AM 决定是否重新执行**。如果需要，则 **AM 向 RM 重新申请资源，然后由 AM 与对应的 NM 通信以重新运行失败的 Container**。

##### ② `NodesListManager`

**管理 exclude 和 include 节点列表**（原文序号写作 ②，与 ① 并列于同一层，此处按原文保留）。

| 列表 | 配置文件参数 | 语义 |
|---|---|---|
| **exclude（黑名单）** | **`yarn.resourcemanager.nodes.exclude-path`** | **不允许直接与 RM 通信**（**直接在 RPC 层抛出异常，导致 NM 退出**） |
| **include（白名单）** | **`yarn.resourcemanager.nodes.include-path`** | 白名单 |

- **文件格式**：**每个节点 host 或 IP 占一行**。
- **默认值**：**两个列表均为空，表示任何节点均被允许接入 RM**。
- **动态加载命令**：管理员可通过 **`./yarn rmadmin -refreshNodes`** 动态加载这两个文件。

```xml
<!-- yarn-site.xml 示例 -->
<property>
  <name>yarn.resourcemanager.nodes.include-path</name>
  <value>/etc/hadoop/conf/nodes.include</value>
</property>
<property>
  <name>yarn.resourcemanager.nodes.exclude-path</name>
  <value>/etc/hadoop/conf/nodes.exclude</value>
</property>
```

```bash
./yarn rmadmin -refreshNodes    # 动态加载 include/exclude 文件，无需重启 RM
```

> [!warning] 易错点：exclude 是"直接拒绝通信"而非"不调度"
> 原文明确：exclude 列表中的节点**不允许直接与 RM 通信（直接在 RPC 层抛出异常，导致 NM 退出）**。所以**退役节点不是"不给你活干"，而是"把你踢出集群"**。

##### ③ `ResourceTrackerService`

**`ResourceTrackerService` 实现了 RPC 协议 `ResourceTracker`**，负责处理来自各个 NM 的请求，请求主要包括**注册和心跳**两种：

| 请求 | 发生时机 | 请求内容 | 应答内容 |
|---|---|---|---|
| **注册** | **NM 启动时** | **节点 ID、可用的资源上限**等 | — |
| **心跳** | **周期性** | **各个 Container 运行状态、运行的 Application 列表、节点健康状况** | **待释放的 Container 列表、Application 列表**等 |

**NM 启动与心跳（要点）**：

1. **NM 启动时，它所做的第一件事就是向 RM 注册**，通过 **`ResourceTracker#registerNodeManager`** 实现，注册信息包括**节点可用资源总量、对外开放的 HTTP 端口号**等。
2. NM 启动后，会**周期性通过 RPC 函数 `ResourceTracker#nodeHeartbeat` 汇报心跳**。

> [!warning] 易错点：节点资源总量运行时不可动态修改
> 书中原话：**一个节点总的可用资源量是在 NM 注册时汇报给 RM 的，之后整个运行过程中不能动态修改（若修改需要重启 NM）。**
> 这就是为什么改 `yarn.nodemanager.resource.memory-mb` 后**必须重启 NM** 才生效。

#### 5.5 Application 管理

**Application 的定义**：Application 指应用程序，它**可能启动多个运行实例**，**每个运行实例由一个 AM 与一组该 AM 启动的任务组成**；它拥有**名称、队列名、优先级**等属性；运行实例可以是**一个 MapReduce 作业、一个 DAG 应用程序、甚至是一个 Storm 集群实例**。
YARN 中 Application 管理涉及**应用程序的权限管理、启动与关闭、生命周期管理**。

##### ① `ApplicationACLsManager`

负责管理**应用程序的访问权限**，包含**两部分权限：查看权限和修改权限**。

- **默认情况，任意一个普通用户可以查看所有其他用户的应用程序**。
- **设置方式**：用户可以为自己的应用程序设置具有访问权限的用户列表，**具体方法是在客户端使用 `ContainerLaunchContext#newInstance` 构造 `ContainerLaunchContext` 实例时将其作为参数传入**。

```java
// 假设用户 userX 编写一个应用程序，赋予用户 user1 和组 group1 查看权限，并赋予 user1 修改权限
Map<ApplicationAccessType, String> acls = new HashMap<ApplicationAccessType, String>(2);
acls.put(ApplicationAccessType.VIEW_APP, "user1 group1");
acls.put(ApplicationAccessType.MODIF_APP, "user1");
// 为 AM Container 构造 ContainerLaunchContext
ContainerLaunchContext amContainer = ContainerLaunchContext.newInstance(
    localResources, environment, vargsFinal, null, securityTokens, acls);
...
ApplicationSubmissionContext appContext =
    recordFactory.newRecordInstance(ApplicationSubmissionContext.class);
appContext.setAMContainerSpec(amContainer);
```

| 权限 | 常量 | 用途 |
|---|---|---|
| **查看权限** | `ApplicationAccessType.VIEW_APP` | 查看应用程序基本信息 |
| **修改权限** | `ApplicationAccessType.MODIF_APP` | 修改应用程序优先级、杀死应用程序等 |

**框架层预留参数**：通常，为了便于用户设置该参数，运行在 YARN 之上的计算框架会**预留一些参数供用户提交应用程序时动态设置**。例如 **MapReduce 计算框架允许用户通过参数 `mapreduce.job.acl-view-job` 和 `mapreduce.job.acl-modify-job` 为每个应用程序设置查看和修改权限**。

##### ② `RMAppManager`

**`RMAppManager` 负责应用程序的启动和关闭。**

**流程**：`ClientRMService` 收到来自客户端的提交应用程序后，将调用函数 **`RMAppManager#submitApplication`** 创建一个 **`RMApp` 对象**，它将维护这个应用程序的**整个生命周期（从开始运行到最终结束）**；当 `RMApp` 运行结束后，将向 `RMAppManager` 发送一个 **`RMAppManagerEventType.APP_COMPLETED`** 事件，它收到该事件后将调用 **`RMAppManager#finishApplication`** 进行收尾工作，包括：

| 收尾动作 | 说明 |
|---|---|
| **a. 放入已完成应用程序列表** | 以便用户**查询历史应用程序运行信息**。⚠️ **该列表的大小是有限的，默认是 `10000`**（可由 **`yarn.resourcemanager.max-completed-applications`** 修改）；当**已完成应用程序数目超过该值时，将从内存数据结构中移除**（被移除的应用程序可称为"**过期的应用程序**"），这样用户**只能通过 History Service 获取过期的应用程序信息** —— **History Service 是从磁盘文件中获取这些信息的**（应用程序会将运行日志和基本信息写到磁盘上） |
| **b. 从 `RMStateStore` 中移除** | `RMStateStore` **记录了运行中的应用程序的运行日志**，当**集群故障重启后，RM 可通过这些日志恢复应用程序运行状态，从而避免全部重新运行**；一旦应用程序运行完毕，**这些日志便失去意义，故可以删除** |

```xml
<!-- yarn-site.xml -->
<property>
  <name>yarn.resourcemanager.max-completed-applications</name>
  <value>10000</value>
</property>
```

> [!warning] 易错点：内存里查不到的历史作业去哪找？
> **不是丢了**，是被**挤出内存**了。要查就得走 **History Service（JobHistoryServer）**，它从磁盘读。**这也是为什么生产集群必须部署并开启 History Server。**

##### ③ `ContainerAllocationExpirer`

**动机**：当一个 AM 获得一个 Container 后，**YARN 不允许 AM 长时间不对其使用**，**因为这会降低整个集群的利用率**。

**规则**：当 AM 收到 RM 新分配的一个 Container 后，**必须在一定的时间（默认为 10 min）内在对应 NM 上启动该 Container**，**否则 RM 将强制回收该 Container**。

> [!note] 反浪费设计
> 从"**分配到 AM 领取**"到"**AM 真正启动**"之间有窗口期，如果不设超时，**一个拿到资源却迟迟不用的 AM 会白占资源**。`ContainerAllocationExpirer` 就是**针对这个窗口期的看门狗**。

#### 5.6 状态机管理

**总论**：在 YARN 中，**如果一个对象由若干状态以及触发这些状态发生转移的事件构成，它将被抽象成一个状态机**。在 RM 内部，**共有 4 类状态机**，分别是 **`RMApp`、`RMAppAttempt`、`RMContainer` 和 `RMNode`**。

| 状态机 | 维护什么 |
|---|---|
| 前 2 类（`RMApp`、`RMAppAttempt`） | 维护**一个应用程序相关的生命周期**，包括 **Application 生命周期**、**一次运行尝试的生命周期** |
| `RMContainer` | 维护**分配出去的各个资源的使用状态** |
| `RMNode` | 维护**一个 NM 的生命周期**（原文注：一个节点上可以有多个 NM） |

**Application / Attempt / Container 三者的关系（必背）**：

1. YARN 中的 Application 生命周期由状态机 **`RMAppImpl`** 维护。
2. **每个 Application 可能尝试运行多次，每次称为一个"运行尝试"（Application Attempt）**；每次运行尝试的生命周期由状态机 **`RMAppAttemptImpl`** 维护。
3. **如果一次运行尝试（实例）运行失败，`RMApp` 会创建另外一个运行尝试，直到某次运行尝试成功或达到运行尝试上限**。
4. **对于每次运行尝试，RM 将为它分配一个 Container**；Container 的生命周期由状态机 **`RMContainerImpl`** 维护。

> [!note] 核心洞察：Attempt 的生命周期 ≈ AM 的生命周期
> 书中原话：**Application Attempt 的生命周期与 AM 的生命周期基本一致** —— 一个 Application 内部所有任务均由 AM 维护，**AM 本身需要占用一个 Container，而这个 Container 由 RM 为其申请和启动**。一旦 AM 成功启动，它就会与 RM 通信，为它内部的任务申请 Container。**如果 AM 重新启动，则意味着一个新的 Application Attempt 被启动。**

##### 5.6.1 RMApp 状态机

**`RMApp` 是 RM 中用于维护一个 Application 生命周期的数据结构，它的实现类是 `RMAppImpl` 类**，该类维护了 Application 状态机，记录了**一个 Application 可能存在的各个状态（`RMAppState`）以及导致状态间转换的事件（`RMAppEvent`）**。

- 当某个 `RMAppEventType` 类型的事件发生时，**`RMAppImpl` 会根据实际情况进行状态转移，同时触发一个行为（回调函数）**。
- 除了维护 Application 状态机外，**`RMAppImpl` 还保存了 Application 基本信息（比如名称、所在队列名、启动时间等）和迄今为止所有的运行尝试（Application Attempt）信息**。

> [!note] 数量必背
> 在 RM 看来，**每个 Application 有 `9` 种基本状态（`RMAppState`）和 `12` 种导致这 9 种状态之间发生转移的事件（`RMAppEventType`）**。

**`RMAppImpl` 的作用**：**等待接收其他对象发出的 `RMAppEventType` 类型的事件，然后根据当前状态和事件类型，将当前状态转移到另一种状态，同时触发一种行为**（实际就是执行一个函数，**该函数可能再次发出某种类型的事件**）。

**9 种基本状态（`RMAppState`）**：

| # | 状态 | 说明 |
|---|---|---|
| ① | **`NEW`** | **状态机初始状态**。每个 Application 对应一个状态机，而每个状态机的初始状态为 `NEW` |
| ② | **`NEW_SAVING`** | **日志记录应用程序基本信息时**所处的状态。RM 收到用户提交的应用程序后，将为它创建一个 `RMAppImpl` 对象以维护它的状态，**之后要做的第一件事是记录该应用程序的基本信息，以便故障重启后可以自动恢复运行该应用程序** |
| ③ | **`SUBMITTED`** | 应用程序**已提交**状态。客户端通过 RPC 函数 `ApplicationClientProtocol#submitApplication` 向 RM 提交一个 Application，**通过合法性验证以及完成日志记录后，RM 会创建一个 `RMAppAttemptImpl` 对象，以进行第一次运行尝试**，并将 Application（运行）状态置为 `SUBMITTED` |
| ④ | **`ACCEPTED`** | **资源调度器同意接受该应用程序后**所处状态。应用程序**不仅要在 `ClientRMService` 中进行合法性检查，也要经资源调度器的合法性检查** —— 比如 **Capacity Scheduler 允许管理员配置应用程序提交数目上限，如果超过该上限，则拒绝接受新提交的应用程序** |
| ⑤ | **`RUNNING`** | 该应用程序的 **AM 已经成功运行在某个节点上开始运行**，这意味着该应用程序的 `RMAppAttemptImpl` 也已经处在运行状态中 |
| ⑥ | **`FAILED`** | 该 Application 的 **AM 运行失败时**所处的状态。多种原因导致失败，比如**硬件故障、软件 bug、OOM** 等。⚠️ **状态机收到 `ATTEMPT_FAILED` 事件后不一定立即转入 `FAILED` 状态**，而是**先检查失败次数是否超过用户设置的最大上限（`yarn.resourcemanager.max-attempts`，默认为 `2`）**；**如果没有，则再创建一个 `RMAppAttemptImpl` 对象，并让状态机重新回到 `SUBMITTED` 状态**，否则才最终转入 `FAILED`（意味着应用程序彻底运行失败） |
| ⑦ | **`KILLED`** | 该 Application **被杀死时**所处的状态，通常是由于**收到来自客户端杀死应用程序命令后，RM 主动将 AM 杀死** |
| ⑧ | **`FINISHING`** | 当 **AM 通过 RPC 函数 `ApplicationMasterProtocol#finishApplicationMaster` 通知 RM，自己运行结束将要退出时**，Application 被设置为 `FINISHING` 状态 |
| ⑨ | **`FINISHED`** | **NM 通过心跳汇报 AM 所在的 Container 运行结束**，`RMAppImpl` 被设置为 `FINISHED` 状态，意味着该应用程序**成功运行结束** |

**12 种基本事件（`RMAppEventType`）**：

| # | 事件 | 触发原因 |
|---|---|---|
| ① | **`STARTED`** | 客户端调用 `ApplicationClientProtocol#submitApplication` 提交应用程序后触发 |
| ② | **`RECOVER`** | 如果管理员**开启了应用程序恢复功能（默认不开启，`yarn.resourcemanager.recovery.enabled`）**，则 **RM 重启后，会向已提交但尚未开始运行的应用程序发送 `RECOVER` 事件** |
| ③ | **`KILL`** | 客户端调用 `ApplicationClientProtocol#forceKillApplication` 杀死 Application 时触发 |
| ④ | **`APP_REJECTED`** | 多种情况：提交时**抛出 `IOException`**；或**资源调度器认为应用程序非法而拒绝接受** |
| ⑤ | **`APP_ACCEPTED`** | 当**资源调度器认为应用程序合法时，将同意接受该应用程序**，最终触发 |
| ⑥ | **`APP_SAVED`** | 用户提交应用程序后，RM 首先要**将应用程序信息保存到磁盘上**，以便故障恢复时使用。**一旦信息保存完成，触发** |
| ⑦ | **`ATTEMPT_REGISTERED`** | 应用程序的 AM 通过 `ApplicationMasterProtocol#registerApplicationMaster` 向 RM 注册时触发 |
| ⑧ | **`ATTEMPT_FINISHING`** | 当 AM 通过 `ApplicationMasterProtocol#finishApplicationMaster` 向 RM 汇报自己运行完成时触发 |
| ⑨ | **`NODE_UPDATE`** | **NM 每次汇报心跳信息时会触发 `NODE_UPDATE` 事件，该事件会被广播给所有相关的应用程序** |
| ⑩ | **`ATTEMPT_FAILED`** | 该 Application 的 AM 运行失败时触发（硬件故障、软件 bug、OOM 等）。⚠️ **不一定立即转入 `FAILED`**，先查失败次数上限，未超则**再建 `RMAppAttemptImpl` 并回到 `SUBMITTED`**，超过才转入 `FAILED` |
| ⑪ | **`ATTEMPT_KILLED`** | 应用程序的 AM 被杀死时触发 |
| ⑫ | **`ATTEMPT_FINISHED`** | AM 所在 Container 正常退出 |

> [!warning] 易错点：`FINISHING` 与 `FINISHED` 的先后不确定
> 书中原话：**应用程序状态机处于 `RUNNING` 状态时，可能直接转换为 `FINISHED` 状态，也可能先转换为 `FINISHING` 状态，然后再转换为 `FINISHED` 状态** —— 主要原因是 **"AM 汇报自己运行完成" 和 "AM 所在 Container 退出运行" 两个事件没有明确的时间先后之分**。
> 例如：**AM 可能没有调用 `finishApplicationMaster` 通知 RM 就自己直接退出了**。
> **导致状态机进入 `FINISHED` 状态的唯一事件是 AM 所在 Container 正常退出**（即 `ATTEMPT_FINISHED`）。
> 注意：原文此处列为 ⑪ `ATTEMPT_KILLED` 后接"注意"，`ATTEMPT_FINISHED` 未单列编号 —— 图上确有该事件。

**事件来源**：这些事件**主要来自 `ClientRMService` 和 `RMAppAttemptImpl` 两类组件**。

##### 5.6.2 RMAppAttempt 状态机

**`RMAppAttempt` 状态机是 RM 中用于维护一个 Application 运行尝试的生命周期的数据结构。**
由于**在一次运行尝试中，最重要的组件是 AM，它的当前状态可代表整个应用程序的当前状态**，因此 **`RMAppAttemptImpl` 本质上是维护 AM 生命周期**。

**12 种基本状态（`RMAppAttemptState`）**：

| # | 状态 | 说明 |
|---|---|---|
| ① | **`NEW`** | 每个 Application Attempt 状态机**初始状态** |
| ② | **`SUBMITTED`** | `RMAppImpl` 创建 `RMAppAttempt` 后，**将第一时间向它发送一个 `START` 事件，为其创建各种 Token 后，将其状态置为 `SUBMITTED`** |
| ③ | **`SCHEDULED`** | `RMAppAttemptImpl` 被创建后，**RM 会将它添加到 `ResourceScheduler` 中**，通过 `ResourceScheduler` **合法性检查后**，状态被置为 `SCHEDULED`，表明 **`ResourceScheduler` 开始为该 Application 的 AM 分配资源** |
| ④ | **`ALLOCATED_SAVING`** | `RMAppAttemptImpl` **接收到 `ResourceScheduler` 分配的一个 Container 后（用于启动 AM），会将该 Container 信息写入到磁盘上以便故障恢复使用**；**信息保存完成之前**处于 `ALLOCATED_SAVING` 状态 |
| ⑤ | **`ALLOCATED`** | 将收到的 Container 信息**保存到文件中，以便于失败后从磁盘上恢复**；**信息保存完成之后**转换为 `ALLOCATED` |
| ⑥ | **`LAUNCHED`** | 分配到 Container 后，**RM 中的 `ApplicationMasterLauncher` 与对应的 NM 通信，以启动 AM**，此时置为 `LAUNCHED` 状态 |
| ⑦ | **`FAILED`** | 如果 Application 的 AM 运行失败，则转为 `FAILED` 状态 |
| ⑧ | **`KILLED`** | 如果客户端发出杀死应用程序，则被置为 `KILLED` |
| ⑨ | **`FINISHING`** | AM 通过 `ApplicationMasterProtocol#finishApplicationMaster` 通知 RM 自己将运行结束时置为 `FINISHING` |
| ⑩ | **`FINISHED`** | **NM 通过心跳汇报 AM 所在的 Container 运行结束**，被设置为 `FINISHED` |
| ⑪ | **`LAUNCHED_UNMANAGED_SAVING`** | **为了方便对 AM 进行测试和满足特殊情况下对权限的要求**，RM 允许用户**直接将 AM 启动在客户端而不是由 RM 启动**（呼应 4.4.2 Unmanaged AM）；**此时仍需要记录日志以便故障恢复使用**，正在记录日志时所处状态即 `LAUNCHED_UNMANAGED_SAVING` |
| ⑫ | **`RECOVERED`** | 如果管理员**开启了应用程序恢复功能（通过参数 `yarn.resourcemanager.recovery.enabled` 设置）**，则 RM 重启后，会**从日志中恢复 `ApplicationAttemptImpl`**，恢复完成后所处状态为 `RECOVERED` |

**7 种基本事件（`RMAppAttemptEventType`）**：

| # | 事件 | 说明 |
|---|---|---|
| ① | **`START`** | `RMAppImpl` 创建 `RMAppAttemptImpl` 后**第一时间**发送；收到后进行初始化工作，比如**设置启动时间、获取各种安全 token** 等 |
| ② | **`KILL`** | 当 `ClientRMService` 收到客户端杀死应用程序命令后，会**向 `RMAppImpl` 发送 `RMAppEventType.KILL`**，而 `RMAppImpl` 会**进一步向它启动的 `RMAppAttemptImpl` 发送 `RMAppAttemptEventType.KILL`**，最终**触发 AM 所在 `RMContainer` 的命令，将应用程序杀死** |
| ③ | **`APP_ACCEPTED`** | 资源调度器对 `RMAppAttemptImpl` 进行各种限制性检查后，**如果同意提交该应用**，则发送 `APP_ACCEPTED`。一旦收到，**`RMAppAttemptImpl` 将调用 `ApplicationMasterProtocol#allocate` 向资源管理器申请资源以启动 AM** |
| ④ | **`CONTAINER_ALLOCATED`** | 资源调度器将某个节点上的 Container 分配给该应用的 `RMAppAttemptImpl` 后，会**创建一个 `RMContainerImpl` 对象，并向它发送 `RMContainerEventType.START` 事件**，`RMContainerImpl` 收到后**进一步向 `RMAppAttemptImpl` 发送 `CONTAINER_ALLOCATED`**。一旦收到，`RMAppAttemptImpl` 将**调用 `allocate` 获取资源，并向 `RMStateStore` 发送一个日志事件，以将资源分配信息写到磁盘上用于故障恢复** |
| ⑤ | **`ATTEMPT_SAVED`** | `RMAppAttemptImpl` 收到分配的 Container 后，将 **`<ApplicationAttemptId, Container, AppAttemptTokens>`** 等信息存入 `RMStateStore`；**保存成功后，`RMStateStore` 向 `RMAppAttemptImpl` 发送 `ATTEMPT_SAVED` 事件** |
| ⑥ | **`LAUNCHED`** | `ApplicationMasterLauncher` 与 NM 通信，**成功启动 AM 后**，向 `RMAppAttemptImpl` 发送 `LAUNCHED`。收到后，**`RMAppAttemptImpl` 会向 `AMLivelinessMonitor` 注册，以开启对 AM 的心跳监控** |
| ⑦ | **`REGISTERED`** | **AM 在 NM 上启动后，需要向 RM 注册**；RM 收到该 RPC 请求后，向 `RMAppAttemptImpl` 发送 `REGISTERED` 事件 |

> [!note] 两个"除 FINISHING 和 FINISHED 外所有状态均可到达"的终态
> 状态图上标注：**`KILLED` 和 `FAILED` 这两个终态，"除了 `FINISHING` 和 `FINISHED` 外的所有状态，均可通过 `Kill`/失败到达"** —— 意味着**只要还没收尾完成，随时可以被杀或失败**。

**事件来源**：各个事件**来自多个组件和服务**（`ClientRMService`、`RMAppImpl`、`ResourceScheduler`、`RMContainerImpl`、`RMStateStore`、`ApplicationMasterLauncher`、`ApplicationMasterService` 等）。

##### 5.6.3 RMContainer 状态机

**背景**：YARN 中，**根据应用需求，资源被切分成大小不同的资源块，每份资源信息由 Container 描述，而具体的使用状态追踪则是由 `RMContainer` 完成的**。
**`RMContainer` 是 RM 中用于维护一个 Container 生命周期的数据结构，它的实现是 `RMContainerImpl` 类**，该类维护了一个 Container 状态机。

**9 种基本状态（`RMContainerState`）**：

| # | 状态 | 说明 |
|---|---|---|
| ① | **`NEW`** | 状态机初始 |
| ② | **`RESERVED`** | **当一个节点上的资源不能满足一个应用程序的需求但又不得不分配给它时，YARN 会让该节点为它预留资源，直到累积的空闲资源能满足应用程序需求后，才会将它封装成一个 Container 发送给 AM**。当一个 Container **已经被创建，但包含的资源尚不能满足应用程序需求**时所处状态为 `RESERVED` |
| ③ | **`ALLOCATED`** | 当**资源调度器将一个 Container 分配给一个 Application** 时，该 Container 处于 `ALLOCATED`。**此时 Container 处于可使用状态，但 AM 还未获取该 Container** |
| ④ | **`ACQUIRED`** | **AM 通过 RPC 函数 `ApplicationMasterProtocol#allocate` 获取分配给自己的 Container 列表**，此时这些 Container 状态被置为 `ACQUIRED` |
| ⑤ | **`RUNNING`** | AM 通过 `allocate` 拉取 Container 后，**与对应的 NM 通信以启动这些 Container**，接着 **NM 通过心跳机制将这些 Container 状态汇报给 RM**，最终 **RM 将这些 Container 状态置为 `RUNNING`** |
| ⑥ | **`RELEASED`** | **AM 通过 `allocate` 向 RM 发送请求，要求它释放一些 Container**，RM 收到请求后将这些 Container 状态设置为 `RELEASED` |
| ⑦ | **`COMPLETED`** | **NM 通过 RPC 函数 `ResourceTracker#nodeHeartbeat` 告诉 RM 已经运行完成的 Container 列表**，RM 收到后将这些 Container 设置为 `COMPLETED` |
| ⑧ | **`EXPIRED`** | **AM 没有在规定时间使用 Container，RM 强制回收该 Container**，并设置为 `EXPIRED`，**同时向 NM 发送杀死 Container 的命令** |
| ⑨ | **`KILLED`** | 三种情形：① **调度器为保证公平或优先级不得不杀死一些程序占用的 Container**；② **某个 NM 未在一定时间内向 RM 汇报心跳，RM 认为它死掉了，将上面的所有 Container 设置为 `KILLED`**；③ **用户强制杀死一个 `RMAppAttemptImpl` 实例，会导致它所有的 Container 状态置为 `KILLED`** |

> [!warning] 易错点：`ALLOCATED` vs `ACQUIRED` vs `RUNNING`
> 这三个状态**经常被混淆**，记住区分点是"**谁知道了这件事**"：
> - `ALLOCATED`：**RM 分配好了，AM 还不知道**；
> - `ACQUIRED`：**AM 通过 allocate 心跳把 Container 领走了，但还没启动**；
> - `RUNNING`：**NM 心跳汇报"这个 Container 真的跑起来了"**。
>
> 这也解释了 `ContainerAllocationExpirer` 的监控窗口：**从 `ALLOCATED/ACQUIRED` 到 `RUNNING` 之间的时间**（默认 10 min）。

> [!note] `RESERVED` 是什么场景？
> 大资源请求（比如要 8GB）在小节点上：单个节点的空闲量不够，但**调度器又不愿意把任务放到别的机架**。于是**先在这个节点上"预留"，累加后续释放的资源，攒够了再一次性给**。这是 **Capacity/Fair Scheduler 保证大作业不被饿死**的机制。

##### 5.6.4 RMNode 状态机

**`RMNode` 是 RM 中用于维护一个节点生命周期的数据结构，它的实现是 `RMNodeImpl` 类**，该类维护了一个节点状态机。

**6 种基本状态（`RMNodeState`）**：

| # | 状态 | 说明 |
|---|---|---|
| ① | **`NEW`** | 初始 |
| ② | **`RUNNING`** | **NM 启动后，会通过 `ResourceTracker#registerNodeManager` 向 RM 注册**，此时 NM 进入 `RUNNING` 状态 |
| ③ | **`DECOMMISSIONED`** | 如果**一个节点被加入到 exclude list 中**，则对应 NM 被置为 `DECOMMISSIONED` |
| ④ | **`UNHEALTHY`** | 管理员会在 NM 上**配置一个健康监控脚本**，**NM 周期性执行脚本，并将结果报告给 RM**；如果 RM 发现其处于不健康状态，则置为 `UNHEALTHY` |
| ⑤ | **`LOST`** | RM 中组件 **`NMLivelinessMonitor` 跟踪 NM 心跳**，如果一个 NM 在一定时间未汇报心跳，`RMNodeImpl` 将其置为 `LOST`，**之后上面所有正在运行的 Container 信息被置为 `FAILED`** |
| ⑥ | **`REBOOTED`** | 如果 **RM 发现 NM 汇报的心跳 ID 与自己保存的不一致**，则将其置为 `REBOOTED`，**从而要求它重新启动以达到同步的目的** |

> [!note] `UNHEALTHY` 的运维价值
> 节点**没死但有问题**（磁盘满了、GPU 报错等）时，用**自定义健康检测脚本**让 NM 自动上报 `UNHEALTHY`，**RM 就不再往它上面调度新任务**，但**不把它踢出集群**（区别于 `DECOMMISSIONED` 和 `LOST`）。

#### 5.7 应用程序运行关键流程

> [!warning] 原文编号说明
> 语料中 **5.7 节标题缺失**（5.6.4 之后直接是 5.7.1），且 **5.8 节整体缺失**（5.7.6 之后直接跳到 5.9）。此处如实标注，未做补写；5.7 的标题按本节内容归纳为"应用程序运行关键流程"。

##### 5.7.1 启动 ApplicationMaster

**入口**：客户端调用 RPC 函数 **`ApplicationClientProtocol#submitApplication`** 后，**RM 端的处理过程（17 步，全章最重要的流程，建议默写）**：

| 步骤 | 内容 | 状态变化 |
|---|---|---|
| **步骤 1** | RM 中的 **`ClientRMService`** 实现了 `ApplicationClientProtocol` 协议，它处理来自客户端请求，并调用 **`RMAppManager#submitApplication`** 通知其他相关服务作进一步处理 | — |
| **步骤 2** | **`RMAppManager` 为该应用程序创建一个 `RMAppImpl` 对象**以维护它的运行状态，并**判断系统状态**：**如果是故障重启状态，则发送 `RMAppEventType.RECOVER` 事件，否则发送 `RMAppEventType.START` 事件** | — |
| **步骤 3** | `RMAppImpl` 收到 `START` 事件后，调用 **`RMStateStore#storeApplication`**（⚠️ `RMStateStore` 是**插拔式组件**，**在不启用 RM 恢复机制的前提下，默认实现是 `NullRMStateStore`，不会进行任何保存工作**），以日志记录 `RMAppImpl` 当前信息 | `NEW` → **`NEW_SAVING`** |
| **步骤 4** | 当日志记录完成后，**`RMStateStore` 进一步向 `RMAppImpl` 发送 `RMAppEventType.APP_SAVED` 事件** | — |
| **步骤 5** | `RMAppImpl` 收到 `APP_SAVED` 事件后，**创建一个运行实例对象 `RMAppAttemptImpl`，同时向它发送 `RMAppAttemptEventType.START` 事件** | `NEW_SAVING` → **`SUBMITTED`** |
| **步骤 6** | `RMAppAttemptImpl` 收到 `START` 事件后，进行必要初始化工作，然后**向 `ResourceScheduler` 发送 `SchedulerEventType.APP_ADDED` 事件** | Attempt: `NEW` → **`SUBMITTED`** |
| **步骤 7** | `ResourceScheduler` 收到 `APP_ADDED` 事件后，**首先进行一些权限检查，然后将应用程序信息保存到内部数据结构**，并向 `RMAppAttemptImpl` 发送 **`RMAppAttemptEventType.APP_ACCEPTED`** 事件 | — |
| **步骤 8** | `RMAppAttemptImpl` 收到 `APP_ACCEPTED` 事件后，**首先向 `RMAppImpl` 发送一个 `RMAppEventType.APP_ACCEPTED` 事件**（`RMAppImpl` 收到后从 `SUBMITTED` 转移到 `ACCEPTED`），**然后调用 `allocate` 为应用程序的 AM 申请资源** | App: `SUBMITTED` → **`ACCEPTED`**；Attempt: `SUBMITTED` → **`SCHEDULED`** |
| **步骤 9** | **RM 为应用程序的 AM 分配资源后，创建一个 `RMContainerImpl`，并向它发送一个 `RMContainerEventType.START` 事件** | — |
| **步骤 10** | `RMContainerImpl` 收到 `START` 事件后，**直接向 `RMAppAttemptImpl` 发送一个 `RMAppAttemptEventType.CONTAINER_ALLOCATED` 事件** | Container: `NEW` → **`ALLOCATED`** |
| **步骤 11** | `RMAppAttemptImpl` 收到 `CONTAINER_ALLOCATED` 后，调用 **`ResourceScheduler#allocate`** 获取分配的资源；`ResourceScheduler` 将资源返回它之前，**会向 `RMContainerImpl` 发送一个 `RMContainerEventType.ACQUIRED` 事件**；而 `RMAppAttemptImpl` 收到资源后，**第一时间向 `RMStateStore` 发送 `STORE_APP_ATTEMPT` 事件请求记录日志** | Attempt: `SCHEDULED` → **`ALLOCATED_SAVING`**；Container: → **`ACQUIRED`** |
| **步骤 12** | 日志记录完后，**`RMStateStore` 向 `RMAppAttemptImpl` 发送 `RMAppAttemptEventType.ATTEMPT_SAVED` 事件** | — |
| **步骤 13** | `RMAppAttemptImpl` 收到 `ATTEMPT_SAVED` 事件后，**向 `ApplicationMasterLauncher` 发送 `LAUNCH` 事件** | Attempt: `ALLOCATED_SAVING` → **`ALLOCATED`** |
| **步骤 14** | `ApplicationMasterLauncher` 收到 `LAUNCH` 事件后，**将事件放入事件队列，等待 `AMLauncher` 线程池中的线程处理**；处理方法是**与对应 NM 通信，启动 AM**；一旦启动成功，**进一步向 `RMAppAttemptImpl` 发送 `RMAppAttemptEventType.LAUNCHED` 事件**，后者收到后**会向 `AMLivelinessMonitor` 注册，以监控运行状态** | Attempt: `ALLOCATED` → **`LAUNCHED`** |
| **步骤 15** | **NM 通过心跳机制汇报 AM 所在 Container 已经成功启动**，收到该信息后，`ResourceScheduler` 将发送一个 **`RMContainerEventType.LAUNCHED`** 事件，`RMContainerImpl` 收到该事件后，**会从 `ContainerAllocationExpirer` 监控列表移除** | — |
| **步骤 16** | 启动的 AM 通过 **`ApplicationMasterProtocol#registerApplicationMaster`** 向 RM 注册，RM 中的 **`ApplicationMasterService`** 接收到该请求后，向 `RMAppAttemptImpl` 发送 **`RMAppAttemptEventType.REGISTERED`** 事件；`RMAppAttemptImpl` 接收到后**首先保存该 AM 基本信息，然后向 `RMAppImpl` 发送一个 `ATTEMPT_REGISTERED` 事件** | Attempt: `LAUNCHED` → **`RUNNING`** |
| **步骤 17** | **`RMAppImpl` 收到 `ATTEMPT_REGISTERED`，将状态从 `ACCEPTED` 转换为 `RUNNING`** | App: `ACCEPTED` → **`RUNNING`** |

> [!note] 三条主线状态链（一张表复习）
> | 对象 | 状态链 |
> |---|---|
> | `RMAppImpl` | `NEW` → `NEW_SAVING` → `SUBMITTED` → `ACCEPTED` → `RUNNING` |
> | `RMAppAttemptImpl` | `NEW` → `SUBMITTED` → `SCHEDULED` → `ALLOCATED_SAVING` → `ALLOCATED` → `LAUNCHED` → `RUNNING` |
> | `RMContainerImpl`（AM 那个） | `NEW` → `ALLOCATED` → `ACQUIRED` →（NM 启动后）→ `RUNNING` |

> [!warning] 易错点：`RMStateStore` 默认是"什么都不做"
> **默认实现是 `NullRMStateStore`**。也就是说**不开恢复功能时，步骤 3/11 的"写日志"是空操作**。这解释了为什么**默认配置下 RM 重启后所有应用都要重跑**。

##### 5.7.2 申请与分配 Container

**总体模型**：AM 在 NM 上成功启动并向 RM 注册后，**向 RM 请求资源（Container）到获取资源的整个过程可以看做两个阶段的循环迭代**：

| 阶段 | 内容 |
|---|---|
| **阶段 1** | **AM 汇报资源需求并领取已经分配到的资源** |
| **阶段 2** | **NM 向 RM 汇报各个 Container 运行状态**，如果 **RM 发现它上面有空闲的资源，则进行一次资源分配**，并将分配的资源**保存到对应的应用程序数据结构中，等待下次 AM 发送心跳信息时获取（即回到阶段 1）** |

**阶段（1）—— AM 侧（4 步）**：

| 步骤 | 内容 |
|---|---|
| **步骤 1** | AM 通过 RPC 函数 **`ApplicationMasterProtocol#allocate`** 向 RM **汇报资源需求**（该函数**周期性调用，通常也称为心跳**），包括：**新的资源需求描述、待释放的 Container 列表、请求加入 exclude 节点列表、请求移除 exclude 节点列表**等 |
| **步骤 2** | RM 中的 **`ApplicationMasterService`** 负责处理来自 AM 的请求；一旦收到该请求，**会向 `RMAppAttemptImpl` 发送一个 `RMAppAttemptEventType.STATUS_UPDATE` 类型事件**，而 `RMAppAttemptImpl` 收到该事件后，**将更新应用程序执行进度和 `AMLivelinessMonitor` 中记录的应用程序最近更新时间** |
| **步骤 3** | **`ApplicationMasterService` 调用 `ResourceScheduler#allocate` 函数**，将该 AM 资源需求汇报给 `ResourceScheduler` |
| **步骤 4** | **`ResourceScheduler` 首先读取待释放 Container 列表，依次向对应的 `RMContainerImpl` 发送 `RMContainerEventType.RELEASED` 类型事件，以杀死正在运行的 Container**；然后**将新的资源需求更新到对应的数据结构中，并返回已经为该应用程序分配的资源** |

**阶段（2）—— NM 侧（3 步）**：

| 步骤 | 内容 |
|---|---|
| **步骤 1** | NM 通过 RPC 函数 **`ResourceTracker#nodeHeartbeat`** 向 RM **汇报各个 Container 运行状态** |
| **步骤 2** | RM 中的 **`ResourceTrackerService`** 负责处理来自 NM 的请求；一旦收到请求，**会向 `RMNodeImpl` 发送一个 `RMNodeEventType.STATUS_UPDATE` 类型事件**，而 `RMNodeImpl` 收到该事件后，**将更新各个 Container 的运行状态，并进一步向 `ResourceScheduler` 发送一个 `SchedulerEventType.NODE_UPDATE` 类型事件** |
| **步骤 3** | `ResourceScheduler` 收到该事件后，**如果该节点上有可分配的空闲资源，则将这些资源分配给各个应用程序**；而**分配后的资源仅仅是记录到对应的数据结构中，等待 AM 下次通过心跳机制获取** |

```mermaid
sequenceDiagram
    participant AM as ApplicationMaster
    participant AMS as ApplicationMasterService
    participant SCH as ResourceScheduler
    participant NM as NodeManager
    participant RTS as ResourceTrackerService
    AM->>AMS: ① allocate（需求 + 待释放列表）
    AMS->>AMS: ② STATUS_UPDATE（更新进度 + 刷新 AMLivelinessMonitor）
    AMS->>SCH: ③ ResourceScheduler#allocate
    SCH->>SCH: ④ 先发 RELEASED 杀待释放 Container，再记录新需求
    SCH-->>AM: ④ 返回已分配资源
    NM->>RTS: ⑤ nodeHeartbeat（Container 状态）
    RTS->>RTS: ⑥ STATUS_UPDATE → NODE_UPDATE
    SCH->>SCH: ⑦ 若有空闲资源则分配，仅记录到数据结构
    AM->>AMS: ⑧ 下次 allocate 心跳时领取
```

> [!warning] 易错点：分配是"异步"的，不是"即时"的
> **AM 发一次 `allocate` 不会立刻拿到资源**。资源是在**NM 心跳触发 `NODE_UPDATE`** 时才被调度器分配的，**要等 AM 的下一次心跳才能领走**。
> 所以 **AM 的资源获取延迟 ≈ 至少一次心跳间隔 + 一次 NM 心跳间隔**。这是第 2 章"轮询"和第 4 章"周期性调用 allocate"共同形成的行为特征。

##### 5.7.3 杀死 Application

**触发**：通常由**客户端发起**，比如用户使用命令 **`./yarn application -kill xxx`** 杀死一个已经提交的应用程序。

**入口处理**：**`ClientRMService` 负责处理该请求**（原文写作 "ResourceScheduler 中的服务 ClientRMService"，应为 RM 中的 `ClientRMService`），**通过权限检查后**（确保该用户有权限杀死该应用程序），**向该应用程序状态对应的（`RMAppImpl` 类型）状态维护对象发送一个 `RMAppEventType.KILL` 类型的事件**；`RMAppImpl` 收到该事件后，**根据当前运行状态调用相应的行为函数，主要用于清理该程序已经完成（但运行失败）或者正在运行的实例（`RMAppAttemptImpl`）**。

```bash
./yarn application -kill application_1234567890123_0001
```

**情况 1：不存在正在运行的 `RMAppAttemptImpl`**

```
                    ClientRMService#forceKillApplication
                                   ↓ KILL
                                RMAppImpl
      ↓---------------------------------|--------------------------------------↓
      ↓ CLEANUP_APP                                            APP_COMPLETED   ↓
  RMNodeImpl                                                           RMAppManager
```

- `RMAppImpl` 向**前几个运行实例**（如果有，这些实例通常已经运行失败）**所在节点状态维护对象 `RMNodeImpl` 发送 `RMNodeEventType.CLEANUP_APP` 事件**，以**记录节点曾运行的应用程序**；
- 同时，也会**向 `RMAppManager` 发送 `RMAppManagerEventType.APP_COMPLETED` 事件**，以**标注该应用程序运行状态并移除保存在 `RMStateStore` 中的日志信息**。

**情况 2：存在正在运行的 `RMAppAttemptImpl`**

除完成情况 1 描述的步骤外，**`RMAppImpl` 还要向 `RMAppAttemptImpl` 发送 `RMAppAttemptEventType.KILL`，以回收 `RMAppAttemptImpl` 已经申请和占用的资源**。
而 `RMAppAttemptImpl` 收到该事件后，**将在第一时间向 `RMAppImpl` 发送 `RMAppEventType.ATTEMPT_KILLED` 作为（`RMAppAttemptEventType.KILL` 的）应答**，而**真正的资源回收操作则由资源调度器 `ResourceScheduler` 异步完成**。

```
                                     ClientRMService#forceKillApplication
                                                      ↓ KILL
                                                   RMAppImpl
CLEANUP_APP                              ↓ APP_COMPLETED                        KILL
   ↓------------------------------------------↓-------------------------------------↓
RMNodeImpl                        RMAppManager                        RMAppAttemptImpl
                                                                            ↓ APP_REMOVED
                                                        CLEANUP              ↓
                          ApplicationMasterLauncher <------------------ ResourceScheduler
                                                                            ↓ KILL  ↓ KILL  ↓ KILL
                                                          RMContainerImpl ×3
```

**回收动作两条**：

| # | 动作 | 说明 |
|---|---|---|
| ① | **回收 AM 占用资源** | 向 **`ApplicationMasterLauncher` 发送 `AMLauncherEventType.CLEANUP` 类型事件**以**杀死 AM 并回收它占用的资源**（**如果 AM 尚未启动则跳过**） |
| ② | **回收 Container 资源** | 向**各个已启动的 `RMContainerImpl`**（**如果没有则跳过**）发送 **`RMContainerEventType.KILL` 类型事件**，以**杀死已启动的 Container 并回收它们占用的资源** |

> [!warning] 易错点：`ATTEMPT_KILLED` 只是"应答"，不是"完成"
> 原文明确：`RMAppAttemptImpl` **第一时间**回 `ATTEMPT_KILLED` 作为应答，而**真正的资源回收由 `ResourceScheduler` 异步完成**。
> 所以**命令返回成功 ≠ 资源已释放**，要看 `RMContainerImpl` 是否走到 `KILLED`/`COMPLETED`。

##### 5.7.4 Container 超时

**两类 Container，超时后果完全不同（必背对比）**：

| 类型 | 超时后果 |
|---|---|
| **用于运行 AM 的 Container** | **超时将导致整个 Application 运行失败** |
| **运行普通任务的 Container** | **超时则触发一次资源回收** |

> [!note] 普通 Container 超时后的处理
> 第二种 Container 超时**导致任务运行失败后，YARN 不会主动将其调度到另外一个节点上运行**，而是**将状态告诉应用程序的 AM，由它决定是否重新申请资源或重新执行**。

**① AM Container 超时**

- AM Container 是**由 `RMAppAttemptImpl` 根据用户设置的资源需求向 `ResourceScheduler` 申请的**。
- 一旦申请到满足要求的 Container 之后，**它会将（`RMContainerImpl`）放到 `ContainerAllocationExpirer` 组件中**，以**确保对应的 NM 能够在一定时间启动它**。
- **如果 NM 在一定时间没有启动它，会触发一系列资源回收流程**。

**② 普通 Container 超时**

- 普通 Container 超时发生在**普通 Container 被分配给一个 AM 后，没能够在一定时间运行起来**（**Container 运行成功后，NM 会通过心跳将它的状态汇报给 RM**）。
- 即 **AM 没能够在一定时间内使用 Container**（比如 **AM 得到资源后一直在等待机会使用但未使用**，或**对应 NM 收到 Container 后挂掉了**）。
- **等到 AM 下次汇报心跳，将超时的列表返回给它**；**至于如何处理失败 Container，是重新申请资源还是舍弃任务，由 AM 决定**。

> [!warning] 易错点：超时 Container 的信息"通过心跳返回给 AM"
> 注意这里的传递路径：**RM 不会主动推给 AM**，而是**挂在 AM 下一次 `allocate` 的应答里**（即 `AllocateResponse` 中的 `completed_container_statues`，见 4.3.1）。所以 **AM 必须周期心跳，否则连失败通知都收不到**。

##### 5.7.5 ApplicationMaster 超时

- **AM 向 RM 注册后，必须周期性通过 RPC 函数 `ApplicationMasterProtocol#allocate` 向 RM 汇报心跳表明自己还活着**。
- 如果**一段时间（默认 10 min）内未汇报心跳，则 RM 宣布其死亡**，进而导致：
  - **（如果重试次数未超过用户设置的运行上限值）应用程序重新运行**；
  - **（超过运行次数上限）直接退出**。
- **AM 超时是由监控组件 `AMLivelinessMonitor` 发现并触发的**。

**相关配置**：`yarn.am.liveness-monitor.expiry-interval-ms`（默认 10 min）；重试上限 `yarn.resourcemanager.max-attempts`（默认 2）。

##### 5.7.6 NodeManager 超时

- **NM 被 RM 的 `NMLivelinessMonitor` 监控**，它**必须周期性通过 RPC 函数 `ResourceTracker#nodeHeartbeat` 向 RM 汇报心跳以表明自己还活着**。
- 如果**一段时间（默认 10 min）内未汇报心跳，则 RM 宣布其死亡，正在上面运行的 Container 被回收**。

**相关配置**：`yarn.nm.liveness-monitor.expiry-interval-ms`（默认 10 min）。

> [!info] 四种超时汇总（复习用）
> | 超时对象 | 监控组件 | 参数 | 默认 | 后果 |
> |---|---|---|---|---|
> | AM Container 启动 | `ContainerAllocationExpirer` | （未给参数名） | **10 min** | **整个 Application 失败** |
> | 普通 Container 启动 | `ContainerAllocationExpirer` | （未给参数名） | **10 min** | 回收资源，状态通过心跳告知 AM，由 AM 决定 |
> | AM 心跳 | `AMLivelinessMonitor` | `yarn.am.liveness-monitor.expiry-interval-ms` | **10 min** | 未超重试上限→重跑；超上限→退出 |
> | NM 心跳 | `NMLivelinessMonitor` | `yarn.nm.liveness-monitor.expiry-interval-ms` | **10 min** | 节点上所有 Container 被回收 |

#### 5.9 容错机制

**背景**：在 Hadoop 2.0 中，**HDFS 同样面临单点故障**；**但由于每个 MapReduce 作业拥有自己的作业管理组件 AM，因此不存在单点故障**（作业控制已下放）。
**但新引入的资源管理系统 **YARN** 也采用 Master/Slave 架构，同样存在单点故障** —— 这就是本节要解决的问题。

**YARN 中组件的容错机制（4 条）**：

| 组件 | 容错责任方 | 机制 |
|---|---|---|
| ① **ApplicationMaster 容错** | **RM 负责监控 AM 的运行状态** | 一旦运行失败，**会为其重新分配资源运行**。⚠️ **至于启动后 AM 内部的状态如何恢复需要自己保证，即自己设计容错机制** —— 比如 **`MRAppMaster` 在作业运行过程中将状态记录到 HDFS 上，一旦出现故障重启后，它能够从 HDFS 读取并恢复之前的运行状态** |
| ② **NodeManager 容错** | **由 RM 负责容错** | — |
| ③ **Container 容错** | **由 RM 负责容错** | — |
| ④ **ResourceManager 容错** | **HA** | 见 5.9.1 |

> [!warning] 易错点：AM 容错是"半包"的
> RM 只保证"**给你重开一个 AM**"，**不保证新 AM 知道之前干到哪了**。
> **AM 内部状态恢复必须由 AM 自己实现**（MRAppMaster 的做法是**把状态写 HDFS**）。这是第 4 章"AM 需要考虑容错"的真正含义。

##### 5.9.1 Hadoop HA 基本框架

**总方案**：在 Master/Slave 架构中，为了解决 Master 的单点故障，**通常采用热备份方案**，即集群中存在**一个对外服务的 Active Master** 和**若干处于就绪状态的 Standby Master**；一旦 Active Master 出现故障，**立即采用一定的策略选取某个 Standby Master 转换为 Active Master** 以正常对外提供服务。**Hadoop 2.0 采用这种方式。**

**共享存储 HA 方案（核心机制）**：

- 总体上，**Hadoop 2.0 中的 HDFS 和 YARN 均采用了共享存储 HA 的解决方案**：
  - **Active Master 不断将信息写入一个共享存储系统**；
  - **Standby Master 则不断读取这些信息，以与 Active Master 的内存信息保持同步**；
  - **当需要主备切换时，选中的 Standby Master 需先保证信息完全同步后，再将自己切换为 Active Master**。
- **常用的共享存储系统**：**ZooKeeper、NFS、HDFS、BookKeeper、QJM**。

**各组件选用的存储（必背对照表）**：

| 组件 | 采用的共享存储 |
|---|---|
| **YARN HA** | **ZooKeeper** |
| **MRv1 HA** | **HDFS** |
| **HDFS HA** | 基于 **NFS、BookKeeper 和 QJM** 三套方案 |

> [!note] 关键结论
> 尽管这几个系统不同，**但 HA 架构是相同的**，**均分为手动模式和自动模式**。

| 模式 | 说明 | 适用场景 / 风险 |
|---|---|---|
| **手动模式** | **由管理员通过命令进行主备切换** | **通常用于服务升级** |
| **自动模式** | 由 `ZKFailoverController` 自动切换 | **可降低运维成本，但存在潜在威胁** |

**手动模式架构**：

```
                        MasterHAAdmin
 ↓------------------------|------------------------------------------↓
 ↓                                                                      ↓
 ↓ HAServiceProtocol                                    HAServiceProtocol ↓
 ↓                          共享存储(ZooKeeper...)                        ↓
 MasterHADaemon            ↑     ↓                        MasterHADaemon
 ActiveMaster ------------>↑     ↓---------------------> Standby Master
 ----------------------------------------------------------------------
 Slave  Slave  Slave  Slave  Slave  Slave  Slave  Slave  Slave
```

在该模式中，**Master 自身需实现 `HAServiceProtocol` 协议，或者由一个实现该协议的服务控制**，而**管理员可通过 `HAServiceProtocol` 协议的客户端控制各个 Master 状态**。

**自动模式架构**：在手动模式之上，**每个 Master 侧多出三个组件**：

```
     ZK   ZK   ZK   ZK   ZK   ZK
      ↑--------------|--------------↓
 ActiveStandbyElector |             ActiveStandbyElector |
 ZKFailoverController |             ZKFailoverController |
 HealthMonitor        |             HealthMonitor        |
 ---------------------|             ---------------------|
      ↓ HAServiceProtocol           ↓ HAServiceProtocol
 MasterHADaemon / ActiveMaster / Standby Master / 共享存储 / Slaves
```

**自动模式的四个组件（必背）**：

| 组件 | 职责 |
|---|---|
| **`MasterHADaemon`** | **与 Master 服务运行在同一个进程中**，可**接收外部 RPC 命令，以控制 Master 服务的启动和停止** |
| **`SharedStorage`** | **共享存储** |
| **`ZKFailoverController`** | **基于 ZooKeeper 实现的切换控制器**，主要由 **`ActiveStandbyElector`** 和 **`HealthMonitor`** 两个核心组件构成 |
| **`ZooKeeper`** | **核心功能是通过维护一把全局锁控制整个集群有且仅有一个 Active Master** |

**`ZKFailoverController` 的两个子组件**：

| 子组件 | 职责 |
|---|---|
| **`ActiveStandbyElector`** | **负责与 ZooKeeper 集群交互，通过尝试获取全局锁，以判断所管理的 Master 是进入 Active 还是进入 Standby 状态** |
| **`HealthMonitor`** | **负责监控各个活动 Master 的状态，以根据它们状态进行切换** |

> [!note] 一句话串起来
> **`HealthMonitor` 发现 Active 挂了 → `ActiveStandbyElector` 去 ZK 抢全局锁 → 抢到锁的 Standby 通过 `MasterHADaemon` 把自己切成 Active**。全局锁保证**只有一个 Active**。

**解决 HA 问题还需考虑：脑裂（brain-split）**

| 要点 | 说明 |
|---|---|
| **定义** | **脑裂是指在主备切换时，由于切换不彻底，导致客户端和 slave 误以为出现两个 active master** |
| **解决办法** | 通常采用**隔离（fencing）机制**：**a. 共享存储隔离** —— 确保**只有一个 Master 往共享存储中写数据**；**b. 客户端隔离** —— 确保**只有一个 Master 可以响应客户端的请求**；**c. Slave 隔离** —— 确保**只有一个 Master 可以向 Slave 下命令** |
| **Hadoop 公共库提供的两种隔离实现** | **① `sshfence`**：通过 **SSH 登录目标 Master 节点，使用命令 `fuser` 将进程杀死**（**通过 TCP 端口定位进程 PID**）；**② `shellfence`**：使用**一个用户事先定义的 shell 命令**完成 |

> [!warning] 易错点：三种隔离必须**同时**做到
> 只做共享存储隔离（比如 QJM 的 epoch 号防双写）**还不够**——**客户端和 Slave 仍可能收到旧 Active 的响应/命令**，因此还要配合 `sshfence`/`shellfence` **把旧 Active 的进程真正杀掉**。

> [!question] 第 5 章自测
> 1. RM 需要哪 3 个 RPC 协议与外界交互？各自的 Server/Client 角色？
> 2. RM 的 4 个基本功能？7 个模块分别包含哪些组件？
> 3. `AdminService` 为什么必须独立？`yarn.admin.acl` 默认值是多少、有什么风险？
> 4. AM 管理三服务各自职责？AM 从启动到注销的 7 个步骤？
> 5. `ApplicationMasterLauncher` 处理哪两种事件？`LAUNCH` 时做了哪 4 个动作？
> 6. `AMLivelinessMonitor` 超时参数与默认值？AM 死后谁负责重跑 Container？
> 7. `allocate` 的三个作用是什么？
> 8. `NodesListManager` 的 include/exclude 参数名？exclude 节点的后果是什么？动态加载命令是什么？
> 9. **节点总资源量能否运行时动态修改？为什么？**
> 10. `RMAppManager#finishApplication` 的两项收尾工作？已完成应用列表默认上限与参数名？超出后去哪查？
> 11. `ContainerAllocationExpirer` 的默认超时与动机？
> 12. RM 内部 4 类状态机分别维护什么？实现类分别叫什么？
> 13. `RMAppState` 有几种状态？`RMAppEventType` 有几种事件？**`ATTEMPT_FAILED` 后一定会进 `FAILED` 吗？**
> 14. **`FINISHING` 和 `FINISHED` 的先后为什么不确定？进入 `FINISHED` 的唯一事件是什么？**
> 15. `RMAppAttempt` 的 12 个状态中，`ALLOCATED_SAVING` 与 `ALLOCATED` 的区别？`LAUNCHED_UNMANAGED_SAVING` 对应什么场景？
> 16. `RMContainer` 的 9 个状态？**`ALLOCATED`/`ACQUIRED`/`RUNNING` 三者的区别？** `RESERVED` 是什么机制？
> 17. `KILLED` 状态有哪三种触发情形？
> 18. `RMNode` 的 6 个状态？`UNHEALTHY` 与 `DECOMMISSIONED`、`LOST` 的区别？`REBOOTED` 的触发条件？
> 19. **启动 AM 的 17 个步骤**，能默写出状态转移链吗？`RMStateStore` 默认实现是什么、意味着什么？
> 20. 申请与分配 Container 的**两阶段循环**，阶段 1 有 4 步、阶段 2 有 3 步，分别是什么？**为什么分配是"异步"的？**
> 21. 杀死 Application 的命令？两种情况下分别发哪些事件？`ATTEMPT_KILLED` 是"完成"还是"应答"？
> 22. **AM Container 超时与普通 Container 超时的后果有何不同？**
> 23. 四种超时的监控组件、参数、默认值、后果？
> 24. YARN 四类组件的容错责任方？**AM 内部状态恢复由谁负责？MRAppMaster 怎么做的？**
> 25. Hadoop HA 的共享存储方案原理？YARN/MRv1/HDFS 各用什么存储？
> 26. 自动模式 HA 的 4 个组件？`ActiveStandbyElector` 与 `HealthMonitor` 分别做什么？
> 27. **什么是脑裂？三种隔离分别隔离什么？`sshfence` 与 `shellfence` 怎么工作？**

---

## 未纳入源文件

| 章节 | 状态 | 说明 |
|---|---|---|
| **第 1 章** | ❌ 未纳入 | 本次语料**不含第 1 章**（book 环境准备 / 源码编译与阅读环境搭建等），本笔记**从第 2 章开始**。如需补齐请重新抽取该章语料。 |
| 2.2 节 | ⚠️ 语料缺失 | 2.1.2 之后直接跳到 2.3 |
| 3.2 引言 / 3.3 引言 / 3.3.1~3.3.6 | ⚠️ 语料缺失 | 3.2.2 之后直接跳到 3.3.7 |
| 5.7 节标题 / 5.8 节 | ⚠️ 语料缺失 | 5.6.4 后直接到 5.7.1；5.7.6 后直接到 5.9 |

> [!warning] 原文自相矛盾 / 笔误标注（不做润色）
> 1. 5.7.3 原文写作"**ResourceScheduler 中的服务 `ClientRMService`**"，按上下文应为 **RM 中的 `ClientRMService`**（`ClientRMService` 不属于 `ResourceScheduler`）。
> 2. 5.6.1 原文 `RMAppEventType` 事件只编号到 ⑪ `ATTEMPT_KILLED`，但状态图中存在 `ATTEMPT_FINISHED`，且正文称"12 种事件"。
> 3. 5.6.1 原文 `yarn.resourcemanager.max-attempts`（默认为 2）—— 实际发行版常用 `yarn.resourcemanager.am.max-attempts`，此处**按原文保留**。
> 4. 5.6.1 原文 `yarn.resourcemanager.recovery.enaabled` 为拼写笔误，5.6.2 处写作 `yarn.resourcemanager.recovery.enabled`。
> 5. 5.9 原文称"HDFS 同样面临单点故障，但……AM，因此不存在单点故障"——指**作业控制层面**无单点，非指 HDFS 无单点。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> **第 2 章**
> 1. MRv1 的 4 个局限性？Map slot / Reduce slot 为什么浪费资源？
> 2. "以 MapReduce 为核心" vs "以 YARN 为核心"的接口依赖方向有何不同？
> 3. MRv2 重用/重写了 MRv1 的哪几部分？旧 API 与新 API 在 MRv2 上的待遇分别是什么？
> 4. RM 的两个组件？为什么 Scheduler 是"纯调度器"？AM 的四大功能？
> 5. Container 与 slot 的本质区别（至少 3 点）？
> 6. 5 个 RPC 协议的名称与通信双方，一个不落地说出来。
> 7. YARN 工作流程 8 步骤？短应用与长应用各举一例，流程是否相同？
>
> **第 3 章**
> 8. 5 个基础库？Protocol Buffers 相对 XML 的两个数值优势？
> 9. Avro 在 YARN 中的实际用途？相比 Protobuf 的 3 个特点？
> 10. `rpc.engine.{protocol}` / `yarn.ipc.serializer.type` / `yarn.ipc.rpc.class` 分别管什么、默认值是什么？
> 11. PB 客户端/服务端实现类的包名与类名命名约定？
> 12. 服务对象的 4 个状态？`CompositeService` 与 `AbstractService` 的区别？RM 属于哪种？
> 13. 状态转换四元组？三种转换方式？`installTopology()` 的作用？RM/NM/MRAppMaster 各有哪几个状态机？
>
> **第 4 章**
> 14. 写一个 YARN 应用要写哪两个组件？涉及哪 3 个 RPC 协议？
> 15. `ApplicationSubmissionContext` 的字段？`am_container_spec` 的子字段？
> 16. **为什么 AM 不需要资源也要周期调 `allocate`？什么是"覆盖式资源申请"？**
> 17. `ResourceRequest` 的 5 个字段？`AllocateResponse` 的 8 个字段？`preempt` 的 `strictContract` 与 `contract` 区别？
> 18. **Container 已退出为何还要调 `stopContainer`？**
> 19. `AMRMClientAsync.CallbackHandler` 的 5 个回调？`NMClientAsync.CallbackHandler` 的 6 个回调？后者为何叫 `NMClient`？
> 20. DistributedShell 的启动命令与主要参数？shell 脚本如何分发（HDFS 路径 + 3 个环境变量）？
> 21. Unmanaged AM 解决什么问题？启用它的关键 API？4 个工作步骤？
>
> **第 5 章**
> 22. RM 的 7 个模块与各自组件？4 个基本功能？
> 23. `yarn.admin.acl` 默认值与风险？`yarn.resourcemanager.max-completed-applications` 默认值？
> 24. **启动 AM 的 17 步流程**，能默写 3 条状态链吗？`RMStateStore` 默认实现是什么？
> 25. 申请与分配 Container 的两阶段循环？**为什么分配是异步的？**
> 26. AM Container 超时 vs 普通 Container 超时的后果？四种超时的监控组件/参数/默认值？
> 27. 4 类组件的容错责任方？**AM 内部状态恢复由谁负责？**
> 28. Hadoop HA 共享存储原理？YARN/MRv1/HDFS 各用什么？自动模式 4 组件？
> 29. **什么是脑裂？三种隔离分别隔离什么？`sshfence` 怎么工作？**

## 相关笔记

- **YARN**
- **ResourceManager**
- **NodeManager**
- **ApplicationMaster**
- **Container**
- **MRAppMaster**
- [[MapReduce]]
- **HDFS**
- **ResourceScheduler**
- **Capacity Scheduler**
- **Fair Scheduler**
- **Hadoop HA**
- [[ZooKeeper]]
- **Protocol Buffers**
- **状态机**
- **Hadoop**
