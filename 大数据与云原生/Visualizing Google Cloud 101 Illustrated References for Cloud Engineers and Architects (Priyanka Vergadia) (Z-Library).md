---
title: "Visualizing Google Cloud 101: Illustrated References for Cloud Engineers and Architects"
source: "Visualizing Google Cloud 101 Illustrated References for Cloud Engineers and Architects (Priyanka Vergadia) (Z-Library).pdf"
author: "Priyanka Vergadia"
tags:
  - 大数据
  - 云原生
  - GCP/基础架构
  - GCP/存储与数据库
  - GCP/数据分析
  - GCP/网络
  - GCP/AI-ML
  - GCP/安全
  - 复习笔记
date: 2026-09-24
type: review-note
pages: 258
status: 精读完成
rating: 核心必复习
source_chars: 426903
---

# Visualizing Google Cloud 101: Illustrated References for Cloud Engineers and Architects

> [!abstract] 全书主线
> 这是一本**「一页一图一概念」的 GCP 图解参考书**（作者 Priyanka Vergadia，Google Cloud Developer Advocate，2022 年 Wiley 出版）。全书 8 章，覆盖 GCP 从 **table stakes（计算 / 存储 / 数据库 / 网络 / 安全）** 到 **进阶（数据分析、数据科学、ML / AI）** 的全貌。
> 每一节的固定骨架是 **「What Is X？→ How Does It Work？→ Availability / Pricing / Security / Use Cases」**，所以复习时可以用这五个问题去拷问任何一个 GCP 服务。
>
> **贯穿全书的四条暗线：**
> 1. **抽象层级金字塔**（第 1 章 p27）：`裸金属 Bare Metal → IaaS(GCE) → CaaS(GKE) → PaaS(App Engine / Cloud Run) → FaaS(Cloud Functions) → SaaS`。越往上你管的越少、越"按用量付费"；越往下你控制力越强、迁移成本越高。
> 2. **数据流水线的五段式**（第 4 章）：`Capture 采集 → Process 处理 → Store 存储 → Analyze 分析 → Use 使用`，外加横跨全链路的 `Orchestration / Governance / Security`。
> 3. **安全是 Shared Fate（共担命运）而非 Shared Responsibility**（第 8 章 p209）：Google 不只"分担责任"，而是把自身的安全能力（BeyondCorp、Chronicle、VirusTotal、reCAPTCHA）**产品化输出给你用**。
> 4. **托管优于自建**：几乎每一章的结论都是"能用托管服务就别自己运维"——**Cloud SQL** 替代自建 MySQL、**GKE** 替代自建 K8s、**Dataflow** 替代自建 Flink、**Vertex AI** 替代自建训练平台。

> [!tip] 关于页码的说明（重要）
> 本笔记标题中的页码 = **原书印刷页码**（页眉/页脚处形如 `Infrastructure 7`、`Security 247` 的数字）。
> PDF 文件页码 = 印刷页码 **+ 10**（即 `<<<PAGE 12>>>` 对应印刷页 2，`<<<PAGE 216>>>` 对应印刷页 206）。
> 原书偶数印刷页（如 p4、p6、p8、p14…）多为**整页大插图、无正文文本**，所以笔记里会出现页码跳跃，这是正常的——**跳跃处正是最该回原书看图的地方**。

> [!info] 建议复习原书图表：前言与作者简介（p8-p11）
> 作者自述创作动机：2020 年开始在 Google Cloud 社区画"视觉解释图"，正向反馈太多 → 集结成书。
> **核心定位**：给"准备云迁移 / 新云部署 / 备考云认证"的人看的**入门参考书**，不是 API 手册——**别拿它查参数，要拿它建立选型直觉**。

---

## 目录概览

| 章 | 主题 | 印刷页 | 核心服务 | 一句话结论 |
|---|---|---|---|---|
| 前言 | Introduction | ix-x | — | 一本书覆盖 GCP end-to-end，一图一概念 |
| 1 | Infrastructure 基础设施 | 2-29 | **Compute Engine**、**GKE**、**Cloud Run**、App Engine、Cloud Functions、VMware Engine、Bare Metal | **选计算服务的本质是选「抽象层级 + 团队能力 + 计费模型」** |
| 2 | Storage 存储 | 30-43 | **Cloud Storage**、Filestore、Persistent Disk | 对象/块/文件三类存储，按"谁来挂载、要不要共享、延迟要求"选 |
| 3 | Databases 数据库 | 44-61 | **Cloud SQL**、**Cloud Spanner**、Firestore、**Bigtable**、Memorystore | 关系型看一致性/规模，非关系型看数据模型（文档/宽列/KV） |
| 4 | Data Analytics 数据分析 | 62-97 | **Pub/Sub**、Cloud IoT Core、**Dataflow**、**Dataproc**、Dataprep、**BigQuery**、Dataplex、Data Catalog、Cloud Composer、Datastream、Looker | **GCP 数据分析 = Pub/Sub  ingest + Dataflow 处理 + BigQuery 存储分析 + Looker 消费** |
| 5 | Application Development and Modernization 应用开发与现代化 | 98-133 | Anthos、Cloud Build / Code / Deploy、**API Gateway**、Apigee、Workflows、**Eventarc**、Cloud Tasks、Cloud Scheduler、Operations Suite | 迁移路径 6 选 1（Rehost/Replatform/…）+ 微服务编排 vs 编排（choreography vs orchestration） |
| 6 | Networking 网络 | 134-167 | **VPC**、Cloud DNS、Cloud Load Balancing、Cloud CDN、Cloud NAT、Network Intelligence Center、Traffic Director、Service Directory | `Connect → Scale → Secure → Optimize → Modernize` 五步网络成熟度模型 |
| 7 | Data Science, ML, and AI | 168-205 | **Vertex AI**、BigQuery ML、Vision AI、Video AI、Translation AI、Natural Language AI、Speech-to-Text、Contact Center AI、Document AI、Recommendations AI | **AI 服务分三层：预训练 API（零 ML 门槛）→ AutoML（零代码训练）→ Vertex AI（完全掌控）** |
| 8 | Security 安全 | 206-247 | **IAM**、Cloud Identity、BeyondCorp Enterprise、Security Command Center、Cloud DLP、Binary Authorization、Apigee、reCAPTCHA Enterprise、Cloud Armor | **Shared Fate + Defense in Depth**：从基础设施到供应链到端点的 11 层纵深防御 |

> [!question] 全书自测（先别看答案，看你能答出几条）
> 1. GCE / GKE / Cloud Run / App Engine / Cloud Functions 分别在抽象金字塔的哪一层？各自的"你负责什么"边界在哪？
> 2. 什么场景下选 Cloud Run 而不是 Cloud Functions？（p27 有明确对照）
> 3. Cloud Storage 的 4 个存储类别（Standard / Nearline / Coldline / Archive）分别适合什么访问频率？
> 4. Cloud SQL vs Cloud Spanner vs Firestore vs Bigtable 的选型决策树怎么走？
> 5. Pub/Sub 与 Pub/Sub Lite 的差异？什么情况下可以用 Lite？
> 6. BigQuery 的底层存储格式（Capacitor）与查询引擎（Dremel）各自解决什么问题？
> 7. Cloud NAT 与传统 NAT 代理的三点区别是什么？
> 8. Cloud Tasks 与 Pub/Sub 在"谁来订阅"上的根本区别？
> 9. Apigee 与 API Gateway 的定位差异？
> 10. BigQuery ML 什么时候该用、什么时候该上 Vertex AI？

## 前言 Introduction（p ix-p11）

> [!tip] 本章定位
> 前言不考知识点，但定下了全书的"读法"：**一图一概念，重选型直觉、轻 API 细节**。
> 作者 Priyanka Vergadia 是 Google Cloud Developer Advocate，本书是她的第一本书，2020 年起在社区画 GCP 视觉解释图，因反馈太好而集结成书。

### 什么是云计算（p2）

**定义**：云计算是**按需获取**计算资源（服务器、存储、数据库、网络、软件、分析、智能）并通过 Internet 交付的模式。企业不必自行采购、配置或管理这些资源，**只为实际用量付费**。

**五大收益（必背，p2-p3）**：

| 收益 | 具体含义 | 复习抓手 |
|---|---|---|
| **Flexibility 灵活性** | 从任何地方访问云资源，按需**扩缩容** | 对应 GCE MIG 自动扩缩、GKE HPA/VPA |
| **Efficiency 效率** | 快速开发并投产，**不用操心底层基础设施** | 对应 Cloud Run / App Engine |
| **Strategic value 战略价值** | 云厂商持续提供最新创新（以服务形式交付）→ 你获得**竞争优势与更高 ROI** | 对应 Vertex AI、BigQuery ML 这类"别人做不到的能力" |
| **Security 安全性** | 云厂商的安全机制**深度和广度优于多数企业数据中心**，且有顶级安全专家维护 | 见第 8 章 Shared Fate |
| **Cost-effectiveness 成本效益** | 只为使用量付费；**不必为应对峰值而超建数据中心容量** | 对应 sustained/committed use discount、preemptible |

> [!warning] 易错点：成本收益的论证逻辑
> 书里的论证是"**不用为意外峰值超建容量**"→ 所以省下的钱和人力可以投到战略项目上。
> 别记成"上云一定更便宜"——**只按用量付费 ≠ 总价更低**，闲置资源和出网流量（egress）经常是隐形杀手。

### 本书读者对象（p ix-p11）

> [!note] 作者明确列出的目标读者
> 云解决方案架构师（cloud solutions architects）、IT 决策者、数据工程师、机器学习工程师；
> 以及**准备云迁移、准备新云部署、备考云认证**的人。
> 作者原话：她读了**数千页 GCP 文档、几乎试遍了每个 GCP 产品**，才压缩成这本"一口一个"的视觉书。

---

## Chapter 1: Infrastructure 基础设施（p2）

> [!abstract] 本章主线
> 第 1 章回答一个问题：**我的应用应该跑在哪一层抽象上？**
> 从最底层 `Bare Metal Solution`（你自己管 OS 和软件）→ `Compute Engine`（IaaS，你管 OS/运行时/扩缩容/数据）→ `GKE`（CaaS，你给容器）→ `App Engine / Cloud Run`（PaaS，你给代码/容器，云管扩缩容）→ `Cloud Functions`（FaaS，你给函数）→ SaaS。
> **越往上：运维越轻松、部署灵活性越低、计费粒度越细。**

> [!info] 建议复习原书图表：第 14、16、20、28、30、32、34、36 页（偶数页整页大图）
> 这些偶数页是**整页插图、PDF 里没有正文文本**（语料中这些页只有页码，无内容）。
> 核心结论：**第 5 页（Introduction）那张"住房类比图"是全章的骨架**——自建房 / 请承包商 / 租房 / 租精装房 / 租工位 / 请保洁，逐一对应 On-Prem → IaaS → CaaS → PaaS → FaaS → SaaS。**建议把这张图默写下来。**

### Introduction 云计算模型：住房类比（p5）

> [!note] 核心考点：六层抽象 × 住房类比（原文逐条对应，必背）

| 层级 | 住房类比 | 你负责什么 | 云负责什么 | GCP 例子 |
|---|---|---|---|---|
| **On-Premises 本地** | 从零**自己盖房**：自己买原材料、工具、组装，缺东西就跑一趟店 | **从硬件到应用、到扩容，全部** | 无 | 自建 IDC |
| **IaaS** | **雇承包商按你的要求盖定制房**（你说几间房、长什么样） | 管理 **OS、runtime、scale、data** | 硬件（你租硬件） | **GCE** |
| **CaaS** | **租房**：基本设施（水电网）房东管，**家具自己买** | **容器化应用** + 控制扩缩容与运行时 | 底层 OS | **GKE** |
| **PaaS** | **租精装房**：拎包入住，连家具都不用操心 | **只带代码** | 扩缩容交给云厂商 | **App Engine & Cloud Run** |
| **FaaS** | 只需要一个**远离家的小工作位** → 在共享办公**租一张桌子** | **一段代码 / 一个函数** | 每次执行时按需扩容 | **Cloud Functions** |
| **SaaS** | 搬进房子（租或买）后**花钱请保洁、割草** | **只对自己的数据负责** | 其余全部 | **Google Drive** |

> [!warning] 易错点：IaaS 的"你负责"边界
> 原文 IaaS 明确列了四项你负责的东西：**OS、runtime、scale、data**。
> 很多人的直觉是"IaaS 我只管应用"，但**扩容（scale）在 IaaS 层是你自己的事**——GCE 的 MIG/Autoscaling 是"托管的能力"，你得去配置它；而 Cloud Run 是默认就给你扩。

### What Is Compute Engine?（p7）

> [!tip] 定位
> **Compute Engine（GCE）= 可定制的计算服务**，让你在 Google 基础设施上创建和运行虚拟机。
> **解决什么问题**： legacy 应用上云、需要特定 OS/kernel/许可/网络协议、需要完全控制底层。
> **关键组件**：predefined machine types（预定义机型）+ custom machine types（自定义机型）、boot disk、MIG、shielded VM。
> **何时选用**：见 p27 的抽象层级决策——**需要控制 OS/磁盘镜像/CPU/RAM/磁盘就选 GCE**。

- **Predefined machine types**：预构建、开箱即用的 VM 配置，**给定 vCPU + 内存量**。
- **Custom Machine Types**：按工作负载**自定义最优 CPU/内存配比**。
- **怎么调**：需求变了 → 用 **stop/start** 功能把工作负载迁到更小或更大的 Custom Machine Type 实例，或迁到预定义配置。

> [!note] 关键结论
> **GCE 不是"选一次定终身"**：预定义机型 ↔ 自定义机型之间可以通过 **停止/启动** 切换。这是 GCE 相比物理机最大的弹性优势。

#### Machine Types 机型家族（p7）

GCE 机型按**家族（family）**分组，为不同工作负载挑选：

| 家族 | 适用场景 | 典型用例 |
|---|---|---|
| **General-purpose 通用型** | 日常计算，**成本低**；在广泛的 VM 规格上提供**均衡的性价比** | Web 服务、应用服务、后台办公应用、数据库、缓存、媒体流、微服务、虚拟桌面、开发环境 |
| **Memory-optimized 内存优化型** | **超高内存**工作负载 | **内存内分析**、大型内存数据库（如 **SAP HANA**） |
| **Compute-optimized 计算优化型** | **超高性能**工作负载 | **HPC 高性能计算**、**EDA 电子设计自动化**、游戏、视频转码、**单线程应用** |
| **Accelerator-optimized 加速器优化型** | 高性能计算类 | **机器学习（ML）**、**大规模并行计算**、HPC |

> [!warning] 易错点：两个家族都写了 HPC
> 原文中 **compute-optimized** 和 **accelerator-optimized** 的描述里**都出现了 "High Performance Computing (HPC)"**。
> 区分关键在于**为什么要优化**：compute-optimized 优化的是**单核/CPU 密集型**（EDA、单线程、转码）；accelerator-optimized 优化的是**GPU/TPU 加速器挂载**（ML、大规模并行）。别背混了。

#### How Does It Work? 怎么创建 VM（p8）

**创建方式（三选一）**：

1. **boot disk image 启动盘镜像**（可为公共 OS 镜像或自定义镜像）
2. **boot disk snapshot 启动盘快照**
3. **container image 容器镜像**

**创建时的关键决策**：

- **Zone 可用区**：根据用户所在位置定义 VM 创建在哪个 zone。
- **防火墙**：**默认来自 Internet 的所有流量都被防火墙阻断**；需要时手动开启 HTTP(s) 流量。

**运维最佳实践**：

- **快照计划（snapshot schedules）**：**按小时 / 天 / 周**排期，**作为备份 GCE 工作负载的最佳实践**。
- **Live migration 实时迁移**：**默认开启**。软件或硬件更新发生时，在**同一 zone 内**把运行中的实例迁移到另一台宿主机，**不需要重启 VM**。

> [!note] 关键结论
> **"默认全阻断"是 GCP 网络的基线安全立场**：p8 明说 "By default all traffic from the Internet is blocked by the firewall"。
> 这一条在第 6 章 **VPC** 防火墙、第 8 章 Application Security 会反复出现。

#### Availability 可用性（p8）

| 机制 | 作用 |
|---|---|
| **Automatic failover 自动故障转移** | 发生故障时自动 failover 到其他 **region 或 zone** |
| **MIG（Managed instance groups）** | 从**预定义镜像自动复制实例**，保持实例持续运行 |
| **Application-based auto-healing health checks** | 若某 VM 上应用无响应，**auto-healer 自动重建该 VM** |
| **Regional MIGs** | 把应用负载**跨多个 zone 分散**，**防范 zonal failure（可用区级故障）** |
| **与负载均衡配合** | MIG 与负载均衡服务协作，把流量分发到组内**所有实例** |
| **Autoscaling 自动扩缩容** | 按负载增减自动**添加/移除 MIG 中的 VM 实例**；可基于 **CPU 利用率、每秒请求数或其他指标**定义策略 |

**Predictive autoscaling 预测式自动扩缩容（Active Assist 新特性）**：

| 对比 | 传统 autoscaler | Predictive autoscaling |
|---|---|---|
| 触发依据 | **仅实时观测到的负载变化** | **实时数据 + 历史数据** |
| 行为 | **reactive 反应式**：负载来了才扩 | **proactive 提前扩**：根据 MIG 历史预测未来负载，**提前 scale out**，让新实例在负载到达前就绪 |
| 适用 | 通用 | **初始化时间长**、负载**按日/周周期性变化**的应用 |

> [!tip] 记忆锚点
> 传统 autoscaler = **看见负载才反应**；predictive autoscaling = **预测负载提前扩**。
> 判断能不能用：**你的负载是否可预测（日/周周期）且实例启动慢**？两者都满足才值得开。

#### Pricing 计费（p8）

**原则**：用多少付多少（pay for what you use）。四种省钱手段：

| 手段 | 机制 | 适用 |
|---|---|---|
| **Sustained use savings 持续使用折扣** | **自动**折扣，实例**当月运行相当比例时间**即适用 | 长期运行的实例（无需承诺） |
| **Committed use discounts 承诺使用折扣** | **预先知道用量**时可承诺，**无需预付费用**即可获得显著折扣 | 稳定基线负载 |
| **Preemptible instances 抢占式实例** | 短期、可被抢占的实例，**最多省 80%** | **批处理作业、容错工作负载** |
| **Automatic recommendations 自动推荐** | 若你用大实例跑小负载，按推荐换小实例省钱 | 资源利用率优化 |

> [!warning] 易错点：80% 是"最多"（up to）
> 原文："by using short-lived preemptible instances, you can save **up to 80%**"。
> 现在（2022 之后）GCP 已把 preemptible 演进为 **Spot VM**，概念一致但产品名变了——**看这本书时要知道它在说的是 Spot VM 的前身**。

#### Security 安全（p8-p9）

| 层面 | 措施 |
|---|---|
| 硬件 | GCE 提供**默认硬件安全** |
| 访问控制 | 用 **IAM** 确保对 VM 资源**授予恰当权限** |
| 网络隔离 | **互不相关、不需要网络通信的资源，考虑放在不同的 **VPC** 网络** |
| 镜像管控 | 默认项目成员可用**任何公共镜像**或 IAM 角色可访问的任何镜像创建持久盘/复制镜像 → 可用 **Trusted Images Policy（组织策略）** 限制只能从**已批准镜像**创建 VM |
| **Shielded VMs 安全强化 VM** | **所有 VM 家族默认都是 Shielded VM**。硬化特性确保 VM 启动时运行**经过验证的 bootloader 和 kernel**；**对所有 GCE 用户默认开启，不额外收费** |
| **Confidential VM 机密 VM** | 可选，**加密"使用中"（in use）的数据**，即在 Compute Engine 中被处理时的数据 |

> [!note] 关键结论：三种加密态（第 8 章会展开）
> **静态加密（at rest）→ 传输加密（in transit）→ 使用中加密（in use，即 Confidential Computing）**。
> GCE 这里提供的是**第三种**，也是最容易被忽略的一种。

#### Use Cases 用例（p9）

- 跑网站、数据库之外：**把现有系统迁移到 GCP**——用 **Migrate for Compute Engine**，**几分钟**（而非数天/数周）内让**有状态工作负载**在云上跑起来。
- **Windows / Oracle / VMware** 应用有成套解决方案，平滑上云。
- 跑 **Windows** 应用：① 用 **sole-tenant nodes 独占租户节点**自带许可（BYOL）；② 或使用**内置已授权镜像**。

> [!info] 建议复习原书图表：第 10 页（整页大图，无正文）
> 核心结论：**GCE 是"迁移 + 特殊需求"的默认落点**——图里把 GCE 定位为 "lift and shift 上云"和"需要控制 OS"场景的地基。

### Why Containers?（p11）

> [!abstract] 容器 vs 虚拟机：相似点在哪、分歧点在哪

**相似点**：VM 是 guest OS（Linux/Windows）跑在 host OS 之上、通过虚拟化访问底层硬件；容器同样让你**把应用和库、依赖打包在一起**，提供**隔离的运行环境**。

**关键分歧（必背）**：

| 维度 | 虚拟机 VM | 容器 Container |
|---|---|---|
| 虚拟化层级 | **虚拟化硬件栈** | **在操作系统层虚拟化**——多个容器**直接跑在 OS kernel 之上** |
| 重量 | 重（要启动整个 OS） | **轻得多**：**共享 OS kernel**、**启动快得多**、内存占用只是启动整个 OS 的**一小部分** |
| 收益 | 隔离强 | 提升**可移植性、可共享性、部署速度、可复用性** |

> [!note] 核心结论（原文金句）
> 容器真正解决的是 **"it worked on my machine"（在我机器上明明能跑）问题**。
> 这句话是容器价值的最简表述，面试/答辩都好用。

### Why Kubernetes?（p11）

> [!tip] 从"系统管理员的焦虑"理解 K8s 的由来（原文这个切入角度很值得记）

一个系统管理员通常要对接**不止一个**开发者，发布软件时要考虑三件事：

1. **Will it work on all the machines?**（在所有机器上都能跑吗？）
2. **If it doesn't work, then what?**（跑不了怎么办？）
3. **What happens if traffic spikes?**（流量突增怎么办？→ **管理员决定 over-provision 过度预留，以防万一**）

→ 开发者纷纷容器化应用后，管理员需要更好的方式来**编排（orchestrate）**所有开发者交过来的容器。
→ **解决方案：Kubernetes。**

### What Is So Cool about Kubernetes?（p11-p12）

**过去（Mindful Container 团队的做法）**：一堆服务器，**靠人工判断什么能跑在哪台机器上**（基于"知道哪些会冲突"）；运气好有个脚本系统，但通常要 **SSH 进每台机器**。

**有了容器之后**：因为**隔离性**，大多数情况下**任意两个应用都能公平共享同一台机器的资源**。

**有了 K8s 之后**：引入 **control plane 控制平面**替你决定应用跑在哪；而且**不只是静态放置**——它**持续监控每台机器的状态并调整**，确保实际发生的就是你声明的期望状态。

**K8s 运行机制（p11-p12，原文要点）**：

- K8s 由 **control plane** + 若干 **nodes** 组成。
- 每个 node 上装一个叫 **kubelet** 的软件，它**把状态汇报给 primary（主控）**。
- **The primary controls the cluster.**（primary 控制集群）
- **The worker nodes run pods.**（worker 节点跑 pod）
- **A pod holds a set of containers.**（pod 容纳一组容器）
- **Pods are bin-packed** as efficiently as configuration and hardware allows.（pod 按配置和硬件允许**尽可能紧凑地装箱**）
- **Controllers** 提供保障，让 pod 按规格运行 —— 靠的是 **reconciliation loops 协调循环**。
- 所有组件都能以**高可用模式**部署，跨 zone 或跨数据中心分布。

**K8s 编排能力清单（p11-p12）**：

- Automated deployment and replication of containers（容器自动部署与复制）
- **Online scale-in and scale-out of container clusters**（在线扩缩集群）
- Load balancing over groups of containers（容器组之上做负载均衡）
- Rolling upgrades of application containers（滚动升级）
- **Resiliency：失败容器自动重新调度（self-healing）**
- **Controlled exposure of network ports** to systems outside the cluster（受控地暴露网络端口）

**还要知道的三件事（p12）**：

1. **不是开飞机，是写自动驾驶**：**声明期望状态（desired state），K8s 让它成真并持续保持**。
2. 灵感来自** Google 高效运营数据中心的**内部工具（Borg）。
3. 社区活跃度空前，是 GitHub 上最大的项目之一，**Google 仍是最大贡献者**。

> [!note] 关键结论：声明式 API 的真正价值
> 书里强调 K8s "**doesn't just statically place them; it can continually monitor... and make adjustments**"。
> 这就是**声明式 vs 命令式**的分野：命令式是"执行这条命令"，声明式是"我要这个状态，你一直保证它"。
> **reconciliation loop（协调循环）** 是实现手段。

### Kubernetes the Hard Way（p12）

> [!tip] 定位
> **k8s the Hard Way** 是一份**一步步安装 k8s 集群的指南**（作者 Kelsey Hightower）。
> 作者说它是**使用 k8s 的最大障碍**——不是 k8s 难用，而是**难装、难管**。

自建 k8s 你要自己操心的事（清单，必背）：

1. Choosing a cloud provider or bare metal（选云厂商或裸金属）
2. Provisioning machines（开通机器）
3. Picking an OS and container runtime（选 OS 和容器运行时）
4. **Configuring networking（如 pod 的 IP ranges、SDN、LB）**
5. **Setting up security（生成证书、配置加密）**
6. **Starting up cluster services：DNS、logging、monitoring**

然后把这些拼起来，终于能部署第一个应用了……**然后你要发一次版本更新。**

> [!warning] 原文笔误标注
> p12 清单第 4 条原文为 "**P ranges for pods**"，应为 "**IP ranges for pods**"（PDF 抽取丢字）。
> p26 还有一处 "**Events from Eventrac**"，应为 **Eventarc**（GCP 的事件服务，见第 5 章 p131）。**这是原文/抽取错误，不是另一个产品。**

> [!note] 关键结论
> 这一节是整章的**转折点**：作者用它来引出 —— "要是能**一键建集群**、**单窗格（single pane of glass）查看所有集群和工作负载**、**让 Google 持续管理集群的扩缩和健康**，那该多好？" → 答案就是 **GKE**。

### What Is GKE?（p12）

> [!tip] 定位
> **GKE = 安全、全托管的 Kubernetes 服务**，提供易用的环境，用 Google 基础设施**部署、管理、扩缩容器化应用**。
> **解决什么问题**：自建 K8s 的安装/运维/升级/修补丁成本（见上一节）。
> **何时选用**：应用已容器化 + 需要**对容器乃至节点的完全控制**（指定 OS、CPU、GPU、磁盘、内存、网络）。

- 书中例子：Mindful Containers 决定用 GKE 实现**开发自服务**——**把发布权下放给开发者和软件**。

### Why GKE?（p12）

| 卖点 | 原文要点 |
|---|---|
| **Production-ready** | 提供 **Autopilot 运行模式**，实现 **hands-off（放手）体验** |
| **Best-in-class 开发者工具** | 对**第一方和第三方工具**提供一致支持 |
| **容器原生网络** | 独特的 **BeyondProd 安全方法**（见第 8 章） |
| **可扩展性最强** | **只有 GKE 能跑 15,000 节点的集群**，可扩展性**最高达竞品的 15 倍** |
| **行业首创** | 首个**完整实现 Kubernetes API** 的全托管 K8s 服务，并支持 **4-way autoscaling、release channels、multicluster** |

> [!note] 关键结论：4-way autoscaling 指什么
> 书中未在此处展开，结合 p13 内容，GKE 的自动扩缩覆盖四个维度：**Pod 水平（HPA）/ Pod 垂直（VPA）/ 节点（Cluster Autoscaler / Node Auto Provisioning）/ 以及 Autopilot 的资源粒度**。
> 备考时记住"**GKE 的扩缩不止一个维度**"这个结论即可，具体参数以官方文档为准。

### How Does GKE Work?（p13）

**控制平面**：由 **Google SRE（Site Reliability Engineering）团队全权运营**，提供**托管的可用性、安全补丁和升级**。

> [!note] 为什么托管控制平面比自建强（原文论证，值得背）
> Google SRE 团队**不仅具备深厚的 k8s 运维知识**，而且因为**管理着数万个集群的机群（fleet）**，能**最早洞察任何潜在问题**。
> **这是自建 k8s 根本不可能做到的**——你没有那个规模带来的信号。

**节点管理**：GKE 提供全面管理，包括：

- **autoprovisioning 自动供给**
- **security patching 安全补丁**
- **opt-in auto-upgrade 可选开启的自动升级**
- **repair 修复**
- **scaling 扩缩**

**网络与安全**：端到端的容器安全，包括 **private networking** 和 **hybrid networking**。

### How Does GKE Make Scaling Easy?（p13）

**问题**：手动扩缩 K8s 集群以保证可用性和可靠性，**复杂且耗时**。

**解法**：GKE 根据**服务的资源消耗**自动扩缩 **pod 和 node 的数量**。

| 机制 | 作用 |
|---|---|
| **VPA（Vertical Pod Autoscaler）** | **监视 deployment 的资源利用率**，**调整请求的 CPU 和 RAM**，以**稳定工作负载** |
| **Node Auto Provisioning** | **Cluster Autoscaling 的增强版**，优化集群资源 |
| **Autopilot 模式** | 在托管控制平面之上，**自动应用行业最佳实践**，**消除全部节点管理操作**，最大化集群效率、强化安全姿态 |

> [!warning] 易错点：VPA vs HPA vs Node Auto Provisioning
> - **VPA** 调的是**单个 Pod 的 request（CPU/RAM 配额）**——纵向。
> - **HPA**（书中本章未展开）调的是 **Pod 副本数**——横向。
> - **Node Auto Provisioning / Cluster Autoscaler** 调的是**节点数量**，而且 NAP 还能**自动创建合适的新节点池**。
> 别把"扩 pod"和"扩 node"混为一谈。

### What Is Cloud Run?（p15）

> [!tip] 定位（五星服务，必背）
> **Cloud Run = 全托管计算环境**，用于**部署和扩缩无服务器 HTTP 容器**，**不必操心开通机器、配置集群或自动扩缩容**。
> **解决什么问题**：想享受容器化，但**不想管 K8s 集群**。
> **何时选用**：**只关心代码、不想管基础设施扩缩**；或需要 **scale to zero**。

**五大特性（p15）**：

| 特性 | 要点 |
|---|---|
| **No vendor lock-in 无厂商锁定** | Cloud Run 接收**标准 OCI 容器**并实现**标准 Knative Serving API** → 可轻松把应用**移植到 on-premises 或任何其他云环境** |
| **Fast autoscaling 快速自动扩缩** | 微服务按**传入请求数**自动扩缩，**无需配置或管理完整 K8s 集群**；**scale to zero（缩到零）**——没有请求时**不消耗任何资源** |
| **Split traffic 流量切分** | 可在**多个 revision 之间切分流量** → 支持 **canary 金丝雀部署**或 **blue/green 蓝绿部署** |
| **Custom domains 自定义域名** | 可设置自定义域名映射，**自动为你配置 TLS 证书** |
| **Automatic redundancy 自动冗余** | 自动冗余，**不必为高可用手动创建多实例** |

> [!note] 关键结论：Cloud Run 为什么"不锁定"
> 因为它吃的是**标准 OCI 镜像 + 标准 Knative Serving API**，不是一个私有运行时。
> 这意味着：**你在本地 Docker build 出来的镜像，可以原样搬到 Cloud Run，也可以再搬到任何支持 Knative 的地方。**

### How to Use Cloud Run（p15）

**三步走**：

1. 用你喜欢的语言写代码，和/或使用你选择的二进制库；
2. **push 到 Cloud Build 创建容器构建**；
3. 一条命令部署：

```bash
gcloud run deploy
```

**这条命令一次给你四样东西**：从容器镜像 → **全托管 Web 应用** → 跑在**带 TLS 证书的域名上** → **随请求自动扩缩**。

> [!tip] 记忆锚点
> `gcloud run deploy` 是全书出现的第一条命令，和第 p19 的 `gcloud app deploy` 一起记：**PaaS 层的标志就是"一条命令部署"**。

### How Does Cloud Run Work? 五种调用方式（p15-p16）

| 调用方式 | 说明 | 典型用例 |
|---|---|---|
| **HTTPS** | 所有 Cloud Run 服务都有**稳定的 HTTPS URL** | Custom RESTful web API；Private microservice；**HTTP 中间件或反向代理**；Prepackaged web application |
| **gRPC** | 用 gRPC 连接 Cloud Run 服务与其他服务，提供简单、**高性能**的内部微服务通信 | ① 内部微服务间通信；② **支撑高数据负载（gRPC 用 protocol buffers，比 REST 调用**最快可达 7 倍**）**；③ 只要简单服务定义、不想写完整客户端库；④ 用 **streaming gRPCs** 构建响应更快的应用和 API |
| **WebSockets** | **无需额外配置**即可支持 | 任何需要**流式服务**的应用，如**聊天应用** |
| **Trigger from Pub/Sub** | 用 **Pub/Sub** 把消息**推送到 Cloud Run 服务端点**，消息再以 **HTTP 请求**形式投递给容器 | ① 文件上传到 Cloud Storage bucket 后**触发数据转换**；② 把 **Cloud Operations 套件日志导出到 Pub/Sub**，用 Cloud Run 处理；③ 从 Cloud Run 服务**发布和处理自定义事件** |
| **Running services on a schedule** | 用 **Cloud Scheduler** 安全地按计划触发 Cloud Run 服务，**类似 cron job** | ① 定期执行备份；② 周期性管理任务（重新生成 sitemap、删除旧数据/内容/配置/同步/修订）；③ 生成账单或其他文档 |

**Executing asynchronous tasks（用 Cloud Tasks 异步执行任务，p16）**：

用 **Cloud Tasks** 安全地把任务**入队**，由 Cloud Run 服务**异步处理**。典型用例：

- **Handling requests through unexpected production incidents**（应对突发生产事故时的请求）
- **Smoothing traffic spikes**：延迟处理**非面向用户**的工作，削峰填谷
- **Reducing user response time**：把**慢的后台操作**（数据库更新、批处理）**委派给另一个服务**
- **Limiting the call rate**：限制对**后端服务（如数据库、第三方 API）**的调用速率

**Events from Eventarc（p16）**：

可用**超过 60 个 Google Cloud 来源**的事件触发 Cloud Run。例如：

- 用 **Cloud Storage 事件**（经 **Cloud Audit Logs**）触发**数据处理流水线**
- 用 **BigQuery 事件**（经 Cloud Audit Logs）在**每次 job 完成时**在 Cloud Run 中启动下游处理

> [!warning] 易错点：Cloud Storage / BigQuery 事件走的是 Audit Logs
> 书里明确写了 "**via Cloud Audit Logs**"。也就是说这些不是原生的对象变更通知，而是**通过审计日志捕获的事件**再经 Eventarc 路由。
> 这条路比直接 Pub/Sub 通知**延迟更高**，别拿它做实时链路。

### How Is Cloud Run Different from Cloud Functions?（p17）

> [!note] 核心考点：Cloud Run vs Cloud Functions 四点差异（**极高概率考点，必背**）

| 维度 | Cloud Functions | Cloud Run |
|---|---|---|
| **部署单元** | **代码片段（函数）**，且**编程语言集合有限** | **容器镜像**，**任意编程语言** |
| **依赖** | **不允许使用自定义可执行文件** | **支持使用任意工具或系统库** |
| **请求超时** | 最高可设为 **9 分钟** | 最长 **60 分钟** |
| **并发** | **每个函数实例一次只处理一个请求** | **默认每个容器实例并发处理多个请求** → 大流量下**改善延迟、降低成本** |

**共同点**：两者都是**全托管服务**，都跑在 GCP 无服务器基础设施上，都**自动扩缩**、都能处理 **HTTP 请求或事件**。

> [!warning] 易错点：并发模型是成本的分水岭
> Cloud Functions **1 实例 = 1 请求**，所以高 QPS 下实例数线性上涨；
> Cloud Run **1 实例 = N 并发请求**，大流量下**实例数远少于请求数**。
> 所以"**大流量 + 长尾逻辑**"优先 Cloud Run；"**小函数 + 事件胶水**"优先 Cloud Functions。

### What Is App Engine?（p19）

> [!tip] 定位
> **App Engine = 全托管无服务器计算选项**，用于构建和部署**低延迟、高可扩展**应用。
> **scale from zero to planet scale（从零扩展到行星级）**，且**无需管理基础设施**。
> **何时选用**：需要低延迟响应的 **Web 流量**、支持 **routes / HTTP methods / API** 的 **Web 框架**。

#### Environments 两种环境（p19）

| 环境 | 运行时 | 扩缩行为 | 适用 | 备注 |
|---|---|---|---|---|
| **App Engine Standard** | **支持特定运行时**，应用跑在**沙箱（sandbox）**中 | **可从 0 扩到很多请求**；**部署只要几秒** | **突发、极端流量峰值**的应用 | 若你需要的运行时被支持、且是 HTTP 应用 → **选 Standard** |
| **App Engine Flex** | **开放灵活，支持自定义运行时**（应用实例跑在 **Compute Engine 上的 Docker 容器**中） | 实例**从 1 扩到很多** | **流量稳定、有规律波动**的应用 | 除 HTTP 外**支持 WebSockets**；**最大请求超时 60 分钟** |

> [!warning] 易错点：Standard 能缩到 0，Flex 最小是 1
> 原文：Standard "**can scale from zero to many requests**"；Flex "**instances scale from one to many**"。
> 所以**只有 Standard 能做到真正的 scale-to-zero**，Flex 永远至少留 1 个实例——**成本和冷启动特性因此完全不同**。

#### How Does It Work?（p19）

**无论选哪个环境，创建和部署流程都一样**：

1. 写代码；
2. 用 **app.yaml** 文件指定运行时配置；
3. 一条命令部署：

```bash
gcloud app deploy
```

#### Notable Features 值得注意的特性（p19）

| 特性 | 要点 |
|---|---|
| **Developer friendly** | 全托管环境 → **专注代码**，基础设施交给 App Engine |
| **Fast responses** | 与 **Memorystore for Redis** 无缝集成，为应用提供**分布式内存数据缓存** |
| **Powerful application diagnostics** | **Cloud Monitoring / Cloud Logging** 监控健康与性能；**Cloud Debugger / Error Reporting** 快速诊断修 bug |
| **Application versioning** | 轻松托管**不同版本**应用，轻松创建 **dev / test / staging / production** 环境 |
| **Traffic splitting** | 把请求路由到不同 app 版本，用于 **A/B 测试、渐进式功能发布** |
| **Application security** | 用 **App Engine firewall** 定义访问规则；在自定义域上**默认使用托管 SSL/TLS 证书，不额外收费** |

> [!info] 建议复习原书图表：第 20 页（整页大图，无正文）
> 一句话概括：**App Engine 是"最老牌的 PaaS"**——图里把它画在 Cloud Run 旁边，强调两者的**共同点是"你只给代码"**，**区别在于 App Engine 有 app.yaml 约定、Cloud Run 吃标准容器**。

### What Is Cloud Functions?（p21）

> [!tip] 定位
> **Cloud Functions = 全托管、事件驱动的无服务器 FaaS（函数即服务）**，是构建和连接云服务的**无服务器执行环境**。
> **解决什么问题**：给现有云服务**加一层"胶水逻辑"**——监听事件、做一件事。
> **何时选用**：**事件触发的一次性小任务**（文件落盘后处理、webhook、轻量 API）。

- 你写**简单、单一用途**的函数，**挂接到云基础设施和服务发出的事件**上。
- 代码在**全托管环境**执行；**不必开通任何基础设施**，流量增减也不用管服务器。
- 与 **Cloud Operations** 完全集成，用于可观测性和诊断。
- **基于开源 FaaS 框架** → **易于迁移**。

#### How to Use Cloud Functions（p21）

**支持的语言**：**Go、Python、Java、Node.js、PHP、Ruby、.NET**。

**部署方式**：console、API 或 **Cloud Build**。

**触发方式（trigger）**：

- 来自任何服务的 **HTTP(s) 请求**
- **文件上传到 Cloud Storage**
- **Pub/Sub 中的事件**
- **Firebase**
- 甚至通过 **CLI 直接调用**

> [!note] 关键结论：Cloud Functions = 云的"脚本引擎"
> 书里的定位（见 p27）非常精准：**Think of it as the scripting engine of the cloud**。
> 你可以用它**把两个服务连起来**，或**在服务之间做数据转换（transform data in-flight）**。

#### Pricing and Security（p21）

| 维度 | 要点 |
|---|---|
| **计费** | 基于 **事件数、计算时间、内存、入站/出站请求**；**函数空闲时不花钱** |
| **安全** | 用 **IAM** 定义**哪些服务或人员可以访问该函数**；用 **VPC controls** 定义**基于网络的访问** |

#### Some Cloud Functions Use Cases（p21）

| 用例 | 具体内容 |
|---|---|
| **Data processing / ETL** | 监听并响应 Cloud Storage 事件（文件**创建、修改、删除**）；**处理图片、视频转码、校验与转换数据**、调用 Internet 上任意服务 |
| **Webhooks** | 通过简单 HTTP trigger 响应来自**第三方系统**（**GitHub、Slack、Stripe**）或任何能发 HTTP 请求的地方的事件 |
| **Lightweight APIs** | 用**轻量、松耦合**的逻辑片段组合应用，**构建快、即时扩展**；可事件驱动，也可直接 HTTP/S 调用 |
| **Mobile backend** | 用 Firebase 写移动端后端；监听并响应 **Firebase Analytics、Realtime Database、Authentication、Storage** 的事件 |
| **IoT** | 数万/数十万设备把数据**流式灌入 Pub/Sub** → 触发 Cloud Functions 处理、转换、存储；**完全无服务器** |

> [!info] 建议复习原书图表：第 22 页（整页大图，无正文）
> 核心结论：**Cloud Functions 在图里被画成"事件总线上的小挂件"**——它的价值不在于算力，而在于**把 GCP 各服务"缝合"起来的那层薄逻辑**。

### What Is Google Cloud VMware Engine?（p23）

> [!tip] 定位
> **Google Cloud VMware Engine = 托管 VMware 服务**，在 **裸金属基础设施**上运行 VMware 软件栈，**完全专用、与其他客户物理隔离**。
> **解决什么问题**：有 VMware 工作负载，想现代化以利用云服务、**提升敏捷性并降低 TCO**，但**不想改工具链、不想重新培训团队**。
> **何时选用**：**VMware 存量 workloads + 要退休/迁移数据中心 + 要上云但暂不改架构**。

#### Benefits of Google Cloud VMware Engine（p23）

| 收益 | 原文要点 |
|---|---|
| **Operational continuity 运维连续性** | 团队**继续沿用现有流程、技能和知识** |
| **按需扩展** | 基础设施**几分钟内**按需扩容 |
| **内建安全** | **内建 DDoS 防护和安全监控**；可继续沿用 **VMware 的合规与安全策略** |
| **可靠性** | **完全冗余的专用 100 Gbps 网络**，提供**高达 99.99% 可用性** |
| **运维自动化** | 基础设施监控，**故障硬件自动更换** |
| **混合平台** | 高带宽、低延迟，可访问 **BigQuery、AI Platform、GCS** 等其他 GCP 资源 |
| **成本效益** | 服务为**自动化、运维效率、规模**高度设计 |

#### How Does Google Cloud VMware Engine Work?（p23）

**怎么迁**：用**随附的 HCX 许可**，通过 **Cloud VPN 或 Interconnect**，把本地 VMware 实例迁到 GCP。

**服务组成**（在裸金属上）：**VMware vCenter + 虚拟机 + ESXi host + 存储 + 网络**。

**互联**：可轻松从该服务连接到 **Cloud SQL、BigQuery、Memorystore** 等其他 GCP 服务。

**统一管理**：可通过 **Google Cloud console** 访问服务 UI、**计费**和 **IAM**；也能连接 **Zerto、Veeam** 等第三方灾备与存储服务。

#### Google Cloud VMware Engine Use Cases（p23）

| 用例 | 要点 |
|---|---|
| **Retire or migrate data centers** | 在云上扩展数据中心容量、**停止管理硬件换代**；**沿用熟悉的 VMware 工具和技能**，再按自己的节奏用 GCP 服务做现代化 |
| **Expand on demand** | 应对**未预期的需求**（新开发环境、季节性容量峰值），**用多久留多久**；减少前期投入、加快供给速度；**本地与云使用同一架构和策略**降低复杂度 |
| **Disaster recovery** | 高带宽连接 → 快速上传下载数据以从事故中恢复 |
| **Virtual desktops (VDI)** | 在 GCP 中创建**虚拟桌面基础设施**，远程访问数据/应用/桌面；低延迟网络带来**接近桌面应用的响应速度** |
| **Power high-performance apps and databases** | **超融合架构**，跑最苛刻的 VMware 工作负载：**Oracle、Microsoft SQL Server、中间件系统、高性能 NoSQL 数据库** |
| **Unify DevOps across VMware and Google Cloud** | 用可跨所有工作负载的 GCP 服务优化 VMware 管理，**无需扩容数据中心或重构应用**；**统一身份、访问控制策略、日志、监控** |

> [!note] 关键结论：VMware Engine vs Bare Metal Solution 的分工
> 两者都是"为难以云化的负载准备的落地垫"，但：
> **VMware Engine = 保留 VMware 虚拟化层**（vCenter/ESXi 还在，你管 VM）；
> **Bare Metal Solution = 连虚拟化层都没有**，直接给你**物理机**，你管 OS 和数据库软件（典型是 Oracle）。

### What Is Bare Metal Solution?（p25）

> [!tip] 定位
> **Bare Metal Solution = 为难以迁移的专业工作负载（典型：Oracle）提供的物理机方案**，因为**复杂的许可、硬件和支持要求**使其难以直接迁到云环境。
> **解决什么问题**：**保护既有投资和架构**的同时，走上应用基础设施现代化之路 → **更容易、更快的迁移路径**。
> **何时选用**：**Oracle 等需要特定硬件/许可认证、无法跑在 VM 上的负载**。

#### Features 特性（p25）

> **Bare Metal Solution 为 Oracle 工作负载提供可靠、安全、高性能的数据库基础设施**，四点：

**1. Seamlessly access all Oracle capabilities（无缝使用全部 Oracle 能力）**

- 和本地一样运行 Oracle 数据库；
- 在**认证硬件**上安装 **Oracle RAC（Real Application Clusters）**实现 HA；
- 用 **Oracle Data Guard** 做灾备；
- 用 **Oracle RMAN（Recovery Manager）** 做备份；
- GCP 服务目录提供**与所有 Oracle MAA（Maximum Availability Architecture）模板对应的拓扑**。

**2. Integrated support and billing（集成支持与计费）**

- 基础设施支持，含**定义好的初始响应 SLA**、**企业级的基础设施正常运行时间与互连可用性 SLA**；
- **所有 P1/P2 问题 7×24 覆盖**；
- **GCP 与 Bare Metal Solution for Oracle 统一计费**。

**3. Data protection（数据保护）**

- 满足合规认证：**ISO、PCI DSS、HIPAA**，以及适用的**区域认证**；
- **Actifio** 提供**数据副本管理与备份**，**完全集成进 Bare Metal Solution for Oracle**。

**4. Tools and services to simplify operations（简化运维的工具与服务）**

- 用 **Google 基于 Ansible 的开源工具包**或 **GCP 的 Oracle Kubernetes operator** 自动化 DBA 日常任务；
- 可与既有自动化框架集成。

#### How Does It Work?（p25）

- 在 **regional extensions（区域扩展）** 中提供**专用（purpose-built）裸金属机器**；
- 通过**托管的高性能连接 + 低延迟网络 fabric** 连接到 GCP；
- **支持 Windows 和 Linux** 工作负载；
- **Google 提供并管理**：核心基础设施、网络、**物理与网络安全**、硬件监控能力；
- 在此环境中**可访问所有 GCP 服务**。

#### What Does the Bare Metal Solution Environment Include?（p25）

| 组成 | 谁负责 | 内容 |
|---|---|---|
| **核心基础设施** | Google | 受控安全环境的设施、供电 |
| **硬件** | Google | **定制、独占租户（sole-tenancy）硬件**的供给与维护，**带本地 SAN**，以及 **smart hands 现场支持** |
| **网络** | **由 GCP 管理** | 一条到 Bare Metal 环境的**低延迟 Cloud Interconnect 连接** |
| **其他 GCP 服务** | 可用 | **private API access、管理工具、支持、计费** |
| **软件 / 应用 / 数据** | **你负责** | **自带许可（BYOL）**，如 Oracle；**维护、安全、备份、软件监控**全归你 |

> [!warning] 易错点：Bare Metal 的责任边界最容易记反
> **硬件/网络/物理安全归 Google**；**软件、应用、数据、备份、软件监控归你**。
> 也就是说 Bare Metal Solution **不等于托管数据库**——它托管的只是**机房里的那台机器**。

### 计算服务选型指南（p27-p28）

> [!abstract] 决策框架（本章的结论章，**必背**）
> 作者先给了一个前提：**没有任何决策是最终的**，你随时可以从一个选项迁到另一个——但**必须把所有相关因素都考虑进去**。
> 作者给出 **5 个决策维度**：① 抽象层级 → ② 用例 → ③ 是否需要开源可移植 → ④ 团队动力学 → ⑤ 计费模型偏好。

#### What Is the Level of Abstraction You Need?（p27）

**核心权衡（原文金句，必背）**：

> 从 **raw VMs（你管理一切）→ Kubernetes（容器编排与管理）→ Serverless（提供代码/容器来跑）**，
> 越往上**运维越容易**（要管的越少），**但部署选择和灵活性同时被削减**。
> **你是在"随意部署的灵活性"和"管理所有这些自定义配置的负担"之间做交换。**

| 抽象层 | 什么时候选 | 理由 |
|---|---|---|
| **Compute Engine** | **需要对底层基础设施更多控制**（**OS/磁盘镜像、CPU、RAM、磁盘**） | **legacy 应用迁移**和**有特定 OS 及底层要求的现有系统**的典型路径 |
| **GKE** | 应用已容器化，且**要对容器有完全控制，下探到节点层面**（指定 **OS、CPU、GPU、磁盘、内存、网络**） | 容器提供**虚拟化 OS**的方式：多个工作负载跑在单个 OS 实例上，**快、轻、可移植** |
| **GKE Autopilot** | 需要**灵活性和控制力**，但**ops 和工程支持有限** | 折中方案 |
| **Cloud Run** | 只想**跑容器化应用，不想操心基础设施扩缩** | 写代码、（可选）打包成容器、部署即可 |
| **Cloud Functions** | **无论你选了哪层抽象**，都需要一个**简单轻量的方案来扩展所用服务的行为** | **把它当作云的脚本引擎**：连接两个服务，或在服务间**转换数据（in-flight 转换）** |

> [!note] 关键结论：Cloud Functions 不参与"抽象层级"竞争
> 书里明确说 "**Regardless of your chosen abstraction**, Cloud Functions provides..."。
> 也就是说 **Cloud Functions 是正交于 GCE/GKE/Cloud Run 的"胶水层"**，可以叠加在任何一层之上——这是很多人会搞错的地方。

#### What Is Your Use Case?（p27-p28）

| 场景 | 该选什么 | 理由 |
|---|---|---|
| 迁移 **legacy 应用**，有**特定许可、OS、kernel 或网络要求**（如 **Windows 应用、基因组处理、SAP HANA**） | **Compute Engine** | 需要特定 OS/底层 |
| 构建**云原生、基于微服务**的应用 | **GKE 或 Cloud Run** 都很好，取决于你的重心 | — |
| ↳ 重心是**开发者生产力** | **Cloud Run**（无服务器容器化） | 不用管基础设施 |
| ↳ 重心是**在云原生基础上自建平台和工具链** | **GKE** | 需要完整能力 |
| 应用需要**特定 OS**，或需要 **HTTP / HTTP/2 / gRPC 之外的网络协议** | **GKE** | Cloud Run 只支持 HTTP/gRPC/WebSocket |
| 构建**混合云 / 多云**应用（可移植性是首要考虑） | **GKE**（基于开源 K8s，保持本地与云环境一致）；此外 **Anthos** | Anthos 专为混合/多云设计，提供**从基础设施到应用性能和拓扑的单窗格可见性**（详见第 5 章） |
| **网站或 API** | **Cloud Run** | 支持容器化部署，**任意编程语言**，支持 **HTTP/s 或 WebSocket** |
| **数据处理应用和 webhooks** | **Cloud Run 或 Cloud Functions** | 数据流到达时就地转换为结构化数据；可从 GCP 来源或 HTTP 请求触发 |
| **基于事件启动任务**（如资源存进 Cloud Storage bucket 后做**视频转码 / 图片处理**） | **Cloud Functions** | 代码只做一件事；触发器为 **Cloud Storage、Pub/Sub、Firebase、HTTP** 等 |

> [!warning] 易错点：Cloud Run 的协议限制
> Cloud Run **只支持 HTTP / HTTP/2 / gRPC / WebSocket**。
> 需要 **TCP、UDP 或自定义协议** → **只能上 GKE**。这是 p27 明确写死的一条硬约束。

#### Need Portability with Open Source?（p28）

如果需求是**可移植性与开源支持**，看这三个——它们都基于**开源框架**，帮你**避免厂商锁定**，给扩展到混合/多云环境的自由：

| 服务 | 底层开源项目 |
|---|---|
| **GKE** | **Kubernetes**（开源集群管理系统），提供你与集群交互的机制 |
| **Cloud Run** | **Knative**（开源项目，在 Kubernetes 上支持无服务器工作负载） |
| **Cloud Functions** | 使用**开源框架**在多种环境中运行函数 |

> [!note] 记忆锚点：**GKE → Kubernetes，Cloud Run → Knative**。这两个映射关系是 GCP 认证的常考点。

#### What Are Your Team Dynamics Like?（p28）

| 团队情况 | 该选什么 | 理由 |
|---|---|---|
| 有一队开发者，**希望他们专注在代码上** | **Cloud Run 和 Cloud Functions** | **不需要团队管理基础设施、扩缩容和运维** |
| **在为自己的开发者自建平台**，或**开发者已熟悉 Kubernetes** | **GKE** | 提供**托管服务**处理大部分 K8s 运维，同时**保留 K8s 全部能力** |

> [!tip] 关键结论：混用是常态
> **Cloud Run 和 GKE 都跑容器**，所以两者之间有**天然的可移植性**；**组合使用这两个平台也是一种常见模式**。
> 别把选型当成互斥题——**同一家公司里 GKE 跑核心平台 + Cloud Run 跑边缘服务** 是标准答案。

#### What Type of Billing Model Do You Prefer?（p28）

| 计费模型 | 服务 | 机制 |
|---|---|---|
| **基于资源（resource-based）** | **Compute Engine、GKE（Standard）** | 按**资源被供给（provisioned）的时长**付费；可利用 **sustained / committed use discounts** |
| **Pay as you go（按用量）** | **Cloud Run、Cloud Functions、GKE Autopilot** | **只为实际用量付费**，**计费粒度更细** |

> [!warning] 易错点：GKE 同时出现在两个模型里
> **GKE Standard 按节点（资源）计费；GKE Autopilot 按 Pod 实际请求的资源量计费**。
> 所以"GKE 怎么计费"这个问题的答案是**"看你用哪种模式"**，不能直接答。

> [!question] 第 1 章自测
> 1. 说出 IaaS / CaaS / PaaS / FaaS 各自的住房类比和 GCP 对应服务。
> 2. GCE 四个机型家族各自的典型用例？compute-optimized 和 accelerator-optimized 都提了 HPC，怎么区分？
> 3. GCE 的默认防火墙立场是什么？Live migration 的作用和范围（同 zone？）？
> 4. Predictive autoscaling 和传统 autoscaler 的本质区别？适合什么样的负载？
> 5. Shielded VM 和 Confidential VM 分别解决什么问题？收费吗？
> 6. 容器 vs VM 的虚拟化层级差异？为什么说容器解决了 "it worked on my machine"？
> 7. K8s 里 primary / worker node / pod / kubelet / controller / reconciliation loop 各自的角色？
> 8. GKE 的 VPA 调什么？Node Auto Provisioning 调什么？Autopilot 消除什么？
> 9. Cloud Run 的 5 大特性？为什么"无厂商锁定"？
> 10. Cloud Run vs Cloud Functions 的 4 点差异（语言、依赖、超时、并发）？
> 11. App Engine Standard vs Flex：谁能缩到 0？谁的超时是 60 分钟？谁支持 WebSockets？
> 12. VMware Engine 和 Bare Metal Solution 的责任边界差异？
> 13. 需要 TCP/UDP 协议时该选哪个计算服务？为什么？
> 14. GKE / Cloud Run 分别基于哪个开源项目？
> 15. 哪些服务是 pay-as-you-go 计费？哪些是基于资源？

## Chapter 2: Storage 存储（p30）

> [!abstract] 本章主线
> 云存储 = **简单、可靠、可扩展**地在云中**存储、检索和共享数据**的方式；云厂商提供**托管的数据存储服务**，消除自建存储基础设施的需要。
> 全章围绕**三类存储**展开：**Object Storage（对象）→ Cloud Storage**、**Block Storage（块）→ Persistent Disk / Local SSD**、**File Storage（文件）→ Filestore**。
> **选型三问**：① 数据是不是"整块二进制/非结构化"（→ 对象）；② 要不要被 OS 当挂载盘用、要低延迟高性能（→ 块）；③ 要不要多台机器共享同一份文件系统（→ 文件）。

### 云存储的基本特征与用例（p30-p31）

**定义**：Cloud storage 是一种**简单、可靠、可扩展**的方法，用于轻松地在云中**存储、检索和共享数据**。给你**按需、全球、持久**地扩展存储基础设施的灵活性。

**有效云存储服务的四大基本特征（p31）**：

| 特征 | 含义 |
|---|---|
| **Security 安全性** | 数据安全存储（**静态加密 + 传输加密**） |
| **Durability 持久性** | 数据**冗余存储**，发生中断时**不会丢失** |
| **Availability 可用性** | 数据**随时可用**，需要时就在 |

> [!warning] 易错点：Durability ≠ Availability
> **Durability（持久性）** = 数据不丢（靠冗余）；**Availability（可用性）** = 数据随时能读到（靠多副本/多区域服务）。
> 一个**冷归档**存储可以**持久性极高但可用性 SLA 较低**（书里 p43 提到 Nearline/Coldline/Archive 提供 **99% availability**）。别把两者当一回事。

**常见云存储用例（p31-p32）**：

| 用例 | 要点 |
|---|---|
| **Compliance and business continuity 合规与业务连续性** | 用云存储的**备份与恢复**能力满足合规与业务连续性要求 |
| **Data lakes 数据湖** | 以**原始/原生格式**存储信息，**带元数据**以支持**选择性访问和数据分析** |
| **Application development 应用开发** | 存储和服务**静态文件**（网站用）、**全球分发**、创建快速应用、**跨团队部署共享文件系统** |

> [!info] 建议复习原书图表：第 32 页（整页大图，无正文）
> 核心结论：**本章的骨架图就在 p32**——三类存储（对象/块/文件）的对照。左边是"数据形态"，右边是"谁来访问"。**建议默画这张图。**

### What Are the Different Storage Types?（p33）

> [!note] 核心考点：三类存储的对照（**必背表**）

| 维度 | **Object Storage 对象存储** | **Block Storage 块存储** | **File Storage 文件存储** |
|---|---|---|---|
| **存什么** | 二进制和对象数据、blob、**非结构化数据**：媒体、文档、日志、备份、应用二进制、VM 镜像 | 文件被切成**等大小的数据块** | 数据作为**单一信息片段存在文件夹里** |
| **结构** | **结构扁平（structurally flat）**的数据环境 | **每个块有自己的地址**，但**没有元数据、没有文件结构** | 文件 → 文件夹 → **目录与子目录的层级结构** |
| **寻址方式** | 对象有 **ID、metadata、attributes 和实际数据**；通过 **URI 或 API** 存/取 | 服务器 OS 用**唯一地址把块重新拼成文件** | 你的电脑需要知道**路径**才能找到数据 |
| **为什么快** | — | **不依赖单一路径**取数据 → 检索快；比"遍历目录和文件层级"**耗时更短** | — |
| **关键性质** | 通常**基于云** | 每个块**独立存在**，可**被分区**，从而能在**不同 OS**中被访问 → 用户有**完全自由配置数据**；**可被 OS 作为挂载卷直接访问** | = **NAS（Network Attached Storage）**，**共享文件系统**，让**多个客户端访问同一个共享文件夹** |
| **典型用例** | 媒体、文档、日志、备份、镜像 | **需要更高性能和低延迟**的应用：**数据库、运行中 VM 的备份、缓存、分析** | 非结构化数据的共享文件系统 |
| **GCP 服务** | **Cloud Storage** | **Persistent Disk、Local SSD** | **Filestore** |
| **缺点** | — | — | **随着文件数量增加，管理会变得耗时且笨重** → 用托管方案（Filestore）缓解 |

> [!warning] 易错点：块存储"更快"的原理
> 书里的解释是：块存储**不依赖单一路径**，所以"数据能被快速检索"；而且**比遍历目录和文件层级去访问文件耗时更少**。
> 记住这个论证链条：**无层级遍历 → 延迟低**。这是块存储适合数据库的根本原因。

- **对象存储的 metadata 能放什么**（原文举例）：文件的**安全分级**、**哪些应用可以访问它**等信息 —— 这些信息**使应用能够定位并访问该对象**。

### Cloud Storage 对象存储（p35）

> [!tip] 定位
> **Cloud Storage = 全球、安全、可扩展的对象存储**，用于**不可变（immutable）数据**：图片、文本、视频及其他文件格式。
> **解决什么问题**：任何应用、任何类型数据、任何时长的存取；**ID + metadata + attributes** 让它适用于**从 Web 服务到数据分析**的广泛应用。
> **何时选用**：流媒体视频、图片/文档服务、网站、基因组与数据分析的**海量数据**、**备份与归档**（合规）、替代物理磁带、灾备。

#### Storage Classes 存储类别（p35）

**组织层级**：对象存在 **bucket** 中 → bucket 关联到 **project** → project 归属于 **organization**。

**核心事实**：有 **4 个存储类别（storage classes）**，基于**预算、可用性和访问频率**划分。

| 存储类别 | 定位 | 访问频率 |
|---|---|---|
| **Standard** | **高性能、频繁访问、最高可用性** | 短生命周期和/或频繁访问的数据 |
| **Nearline** | 更低的月存储成本 | **少于一个月一次** |
| **Coldline** | 更低的月存储成本 | **大约少于一个季度一次** |
| **Archive** | 想"**存放多年**"的数据 | **少于一年一次** |

> [!warning] 原文结构歧义标注（p35 与 p43 重复出现此清单）
> 原文在 p35 和 p43 **两次列出存储类别清单**，且两处都是"**列了 4 个存储类 + 3 个位置类型**混在一个 bullet 列表里"（Standard / Regional or dual-regional / Multi-region / Nearline / Coldline / Archive = 6 条 bullet，但文字说 "four storage classes"）。
> **正确理解**：**存储类别是 4 个（Standard / Nearline / Coldline / Archive）**；**Regional / Dual-region / Multi-region 是"位置类型（location type）"，不是存储类别**。
> **这是原文排版导致的易混淆点，备考时务必分开记。**
> 另外 p43 说 "Nearline, coldline, and archive storage offer **99% availability** and costs significantly less"，而 p35 说的是 "lower monthly storage cost"——**两处论据不同但结论一致**。

#### Choosing a Location for Your Use Case（p35）

Cloud Storage 允许你把数据存在**三种位置类型**：

| 位置类型 | 冗余方式 | 价格 | 适用 |
|---|---|---|---|
| **Regional 单区域** | 在**单个 region 内**冗余存储 | **月存储价格最低** | 广泛用例，包括**高性能分析**（**计算与存储同区域共置**很重要时） |
| **Multi-region 多区域** | 跨**一个大洲**冗余存储；**看不出具体在哪些 region** | 比单区域**略贵** | **跨 Internet 服务 Web 内容**的绝佳选择 |
| **Dual-region 双区域** | 数据存在**两个特定 region** | 介于两者之间 | **兼顾两者优点**：高可用 + 防区域故障 + 区域存储的高性能特性。**最适合业务关键型工作负载、流式数据湖、以及为大数据和 ML 项目批量上传数据** |

> [!note] 关键结论：位置类型与存储类别是**两个独立维度**
> "**无论你选什么位置，4 个存储类别都可用**" → 你可以随时间优化成本：
> **把最活跃的"热"数据放 Standard，随着数据变老、访问变少，把它下沉（move down）到"更冷"的类别。**
> 这个"**数据生命周期下沉**"是 GCP 存储成本控制的核心手法。

#### How to Use Cloud Storage（p35）

| 能力 | 说明 |
|---|---|
| **Object Lifecycle Management 对象生命周期管理** | **自动**在数据达到**特定年龄**或满足你设定的其他生命周期规则时，把数据**转换到更低成本的存储类别** |
| **Automatic object versioning 自动对象版本控制** | 可**恢复对象的旧版本** → **对防止误删特别有用** |

**上传/下载数据的工具（5 种）**：

1. **Console（控制台 UI）**
2. **gsutil 工具**
3. **Storage Transfer Service**
4. **Transfer Appliance**
5. **Transfer Online（在线传输）**

> [!tip] 关键结论
> 数据存好后，**所有存储类别都通过同一个 API 调用访问**（"accessing it is easy with a single API call for all storage classes"）。
> 也就是说**换存储类别不需要改代码**——这是生命周期下沉能自动化的前提。

#### Security（p35）

- **默认情况下，Cloud Storage 中 100% 的数据自动静态加密**；需要时客户可以**自带加密密钥（BYOK/CMEK）**。
- 可以把权限授予**特定成员和团队**，或把对象**完全公开**（用于网站这类用例）。

> [!warning] 易错点：公开 bucket 是"用例"不是"默认"
> 书里说 "or make the objects fully public for use cases such as websites"——**公开是你主动做的选择**。
> 默认安全立场是加密 + 授权访问。第 8 章 Data Security 会再强调这一点。

### Data Transfer Reasons and Requirements 数据传输（p37）

**迁数据进 GCP 的理由**：数据中心迁移、机器学习、内容存储与分发、备份、归档。

**跨位置搬数据时要考虑的 5 个要点**：**reliability 可靠性、predictability 可预测性、scalability 可扩展性、security 安全性、consistency 一致性**。

#### Google Cloud Data Transfer Options 四种传输方案（p37）

> [!note] 核心考点：四种工具怎么选（**必背表**）

| # | 工具 | 适用规模 | 机制与要点 |
|---|---|---|---|
| 1 | **Cloud Storage transfer tools** | **小传输，最多几 TB** | 从你的电脑**直接上传**到 Cloud Storage。包括 **Cloud Console UI、JSON API、GSUTIL CLI**。<br>**GSUTIL = 开源命令行工具**，用于 shell 中的**脚本化传输**，也能**管理 GCS bucket**。支持 **rsync 模式做增量复制**，**streaming 模式推送脚本输出**做**大文件多线程/多进程数据搬运**。<br>**用它替代 UNIX cp 命令**，因为 **cp 不是多线程的** |
| 2 | **Storage Transfer Service** | 在线数据导入 | 从**其他云、本地源、或 GCP 内 bucket 到 bucket** 快速导入。可设**周期性传输作业**省时省资源；**可扩展到数十 Gbps**。可用 **storage transfer API 或客户端库**自动化创建与管理作业。<br>**相比 GSUTIL**：它是**托管方案**，**处理重试**并提供**详细的传输日志**；数据走**高带宽网络管道**所以快；本地传输服务**利用最大可用带宽 + 性能优化**来最小化传输时间 |
| 3 | **Transfer Appliance** | **大数据集且没有富余带宽** | **物理设备（a physical box）**。<br>**震撼对比**：**1 PB 数据用 Transfer Appliance 只需 40 天出头**；而用**典型网络（100 Mbps）在线传输需要 3 年**。<br>**两种规格**：**TA100（90 TB）** 和 **TA480（300 TB）**。<br>**流程**：在 Cloud Console 下单 → 寄给你 → 通过 **NFS 文件拷贝**把数据复制到设备（**数据加密且安全**）→ 把设备寄回 Google，数据导入你的 GCS bucket → **设备上的数据被擦除**。<br>**高性能原因**：**全固态硬盘（all SSD）、最小化的软件、多种网络连接选项** |
| 4 | **BigQuery data transfer service** | 进 **BigQuery** 仓库 | 分析团队**不用写一行代码**就能为 BigQuery 数据仓库打地基。服务在**计划、托管的基础上自动把数据搬进 BigQuery**。支持**多种第三方传输**，以及从 **Google SaaS 应用、外部云存储提供商、以及 Teradata 和 Amazon Redshift 这类数据仓库**传输。数据进来后可直接在 BigQuery 中做**分析、机器学习或单纯仓储** |

> [!info] 建议复习原书图表：第 38 页（整页大图，无正文）
> 核心结论：**1 PB 走网络 3 年 vs 走 Transfer Appliance 40 天**——这张图的全部意义就是这个数量级对比。
> **判断口诀：带宽不够就寄硬盘。**（阈值参考：工具 1 适合几 TB 以内。）

> [!warning] 易错点：gsutil 的两个模式容易混
> **rsync 模式 = 增量复制**（只传差异）；**streaming 模式 = 把脚本输出直接推上去**，适合**多线程/多进程的大数据量搬运**。
> 另外记住 gsutil 的核心优势是**多线程**——UNIX `cp` 不是。

### Filestore 文件存储（p39）

> [!tip] 定位
> **Filestore = 高性能、全托管、NoOps 的云共享文件存储**。
> **解决什么问题**：需要 **共享文件系统（NAS）** 但不想自己运维；**不想重写最关键的业务应用就能上云**。
> **关键组件**：可挂载到 **Compute Engine VM** 和 **GKE**（让**容器引用同一份共享数据**），也可挂载到**任何支持 NFS** 的东西上。
> **何时选用**：**低延迟敏感**的工作负载 —— **EDA 电子设计自动化、媒体渲染、数据分析、或其他元数据密集型应用**。

#### Benefits of Filestore（p39）

| 收益 | 要点 |
|---|---|
| 全托管 + 高性能 | 提供**非常低的延迟** |
| 并发访问 | 支持**数万个客户端并发访问**，性能**可扩展且可预测** |
| 弹性容量 | 可**根据需求上下扩展容量** |
| 安全 | **自动静态加密和传输加密** |

#### Filestore Use Cases（p39）

| 用例 | 要点 |
|---|---|
| **Data analytics 数据分析** | 计算复杂金融模型或分析环境数据。容量/性能需求变化时**轻松增减实例**。作为**持久且可共享的存储层**，让高性能智能分析**立即访问数据**，**省去把数据加载/卸载到客户端驱动器的宝贵时间** |
| **Genomics processing 基因组处理** | 基因组测序**每人需要数十亿个数据点的原始数据**，要求**速度、可扩展性、安全性**。Filestore 满足科研机构需求，并提供**可预测的价格/性能** |
| **Electronic design automation (EDA)** | EDA 核心是**数据管理**：需要**跨数千核批量处理工作负载**、**大内存需求**。Filestore 提供必要容量与规模，**确保文件普遍可访问** |
| **Web content management** | Web 开发者和大型托管商（如 **WordPress 托管**）用它管理和提供 Web 内容 |
| **Media rendering 媒体渲染** | 把 Filestore 文件共享挂载到 GCE 实例，让**视觉特效师协作处理同一个文件共享**。渲染工作流通常跑在**渲染农场（render farms）**的计算机器集群上，**全部挂载同一个共享文件系统** |
| **Application migration** | 许多本地应用**需要文件系统接口来访问数据**；迁移上云时 Filestore 能支持**广泛的企业应用** |

#### Filestore Performance Tiers（p39）

| 层级 | 适用场景 | 实现 |
|---|---|---|
| **High Scale tier** | **多客户端场景下整体性能更高**；**性能关键**且**分布在多个客户端**的工作负载 | 用 **scale-out 架构**提供高性能 |
| **Basic version（基础版）** | **通用应用**，如**测试和开发环境** | 提供**良好**的性能 |

> [!note] 关键结论：选 tier 的判据是"客户端数量"
> High Scale 的收益来自 **scale-out 架构**在多客户端下的表现。
> **如果你只有少量客户端 / 只是 dev-test，用基础版就够**——不要为用不上的 scale-out 付费。

### Where Do Virtual Machines Store Data So They Can Access It When They Restart? 块存储（p41）

> [!tip] 定位：Persistent Disk
> **Persistent Disk = 高性能块存储服务**，使用 **SSD 或 HDD** 磁盘。磁盘**以块为单位存数据**并**挂载到虚拟机**（GCP 中即挂到 **Compute Engine 或 GKE**）。
> **解决什么问题**：VM 重启后数据还在 → 需要**持久性（persistent）**存储。
> **关键能力**：可以**同时挂载多个 persistent disk** 到 GCE 或 GKE；可配置**快速、自动的增量备份**；可**在不中断应用的情况下在线扩容（resize storage on the fly）**。

#### Types of Block Storage 块存储类型（p41）

> [!note] 核心考点：5 种块存储怎么选（**必背表**）

| 类型 | 介质 | 定位 | 最佳用例 |
|---|---|---|---|
| **Standard PD** | **HDD** | **标准吞吐量**；**最具成本效益**的选项 | **成本敏感型应用**、**用 Hadoop 和 Kafka 做 scale-out 分析** |
| **Balanced PD** | **SSD** | **每 GB 价格最优** | 常见工作负载：**业务线应用（line-of-business apps）、启动盘、Web 服务** |
| **Performance PD** | **SSD** | **每 IOPS 价格最优** | **性能敏感型应用**：**数据库、缓存、scale-out 分析** |
| **Extreme PD** | **SSD** | 为**性能要求毫不妥协**的应用优化 | **SAP HANA、Oracle、最大的内存数据库** |
| **Local SSD** | SSD（本地） | **极低延迟** | **热缓存**：**分析、媒体渲染**的最佳性能，以及其他**需要 scratch space（临时空间）**的用例 |

> [!warning] 易错点：两个"最优价格"，指的不是同一个指标
> **Balanced PD = 最优 price per GB**（容量便宜）；
> **Performance PD = 最优 price per IOPS**（每单位 IO 性能便宜）。
> 数据量大而 IO 不高 → Balanced；IOPS 要求高 → Performance。这是最容易记反的一组。

#### How to Pick Block Storage Based on Availability Needs（p41）

| 需求 | 选什么 | 理由 |
|---|---|---|
| **只需要临时（ephemeral）存储**，给**无状态应用**，且**复制在应用层或数据库层做** | **Local SSD** |  ephemeral，不需要持久 |
| **大多数工作负载** | **Persistent Disk** | **持久（durable）**且**支持自动快照** |
| **需要更高可用性、是任务关键型（mission critical）** | **Regional persistent disk** | **跨 zone 复制**，实现**接近零的 RPO 和 RTO** |

> [!note] 关键结论：RPO / RTO 出现在这里
> **RPO（Recovery Point Objective）恢复点目标** = 能容忍丢多少数据；**RTO（Recovery Time Objective）恢复时间目标** = 多久能恢复。
> **Regional PD 跨 zone 复制 → 两者都接近 0**。第 5 章的 DR Site Promotion 用例（p115）会再用到这两个概念。

### Where Should Your Application Store Data?（p43）

> [!abstract] 本章结论章：三类存储的最终选型

#### Object Storage — Cloud Storage（p43）

**典型用法**：任何应用、任何类型数据、任何时长。

**用例清单**：

- 需要数据**高可用、高持久**的应用：**流媒体视频、提供图片和文档、网站**
- **存储海量数据**：**基因组、数据分析**
- **备份与归档**以满足**监管合规**要求
- **替代旧的物理磁带记录**，迁移到云存储
- **灾备**：**切换到备份 bucket 来从灾难中恢复几乎不花时间**

**成本逻辑**：Standard 稍贵，因为它**支持自动冗余和频繁访问选项**；**Nearline / Coldline / Archive 提供 99% 可用性，成本显著更低**。

#### Block Storage — Persistent Disk and Local SSD（p43）

- 块存储与 **Compute Engine VM 和 Kubernetes Engine 集成**；文件被切成**等大小块**，每块有自己地址，**没有额外元数据**提供上下文。
- **可被操作系统作为挂载驱动器卷直接访问**。
- **Persistent Disk** = 给 VM 用的块存储，提供**一系列延迟和性能选项**。用例：VM 的磁盘、**跨多个 VM 共享的只读数据**、运行中的 VM 的**快速持久备份**；因高性能选项也可用作**数据库的良好存储选项**。
- **Local SSD** 也是块存储，但**本质是 ephemeral（临时）**，所以通常用于**需要最低延迟的无状态工作负载**。用例：**闪存优化数据库、分析的主机缓存层、任意应用的 scratch 磁盘**，以及 **scale-out 分析和媒体渲染**。

#### File Storage — Filestore（p43）

- 作为**全托管的 NAS**，提供**云上的共享文件系统**用于非结构化数据。
- **极低延迟**；支持**数万客户端并发访问**，性能可扩展可预测，可达**数十万 IOPS、数十 GB/s 吞吐、数百 TB**。
- **可按需上下扩展容量**。
- 典型用例：**HPC 高性能计算、媒体处理、EDA、应用迁移、Web 内容管理、生命科学数据分析**等。

> [!question] 第 2 章自测
> 1. 云存储的 4 个基本特征？Durability 和 Availability 的区别？
> 2. 对象/块/文件三类存储的结构、寻址方式、GCP 对应服务各是什么？
> 3. 块存储为什么比文件存储快？（书里给的理由）
> 4. Cloud Storage 有哪 4 个存储类别？各自的访问频率阈值？
> 5. Regional / Multi-region / Dual-region 三种位置类型的冗余方式与适用场景？Dual-region 为什么"兼顾两者优点"？
> 6. 为什么"存储类别"和"位置类型"要分开记？（原文排版混淆点）
> 7. Object Lifecycle Management 和 Object Versioning 各解决什么问题？
> 8. 四种数据传输工具各自的适用规模？1 PB 走网络 vs Transfer Appliance 的对比数字？TA100/TA480 容量？
> 9. gsutil 的 rsync 模式和 streaming 模式区别？为什么不用 UNIX cp？
> 10. Filestore 的 6 大用例？High Scale tier vs Basic 怎么选？
> 11. 5 种块存储（Standard/Balanced/Performance/Extreme PD + Local SSD）各自的"最优"指标和用例？
> 12. 什么情况下用 regional persistent disk？它带来什么 RPO/RTO 收益？

## Chapter 3: Databases 数据库（p44）

> [!abstract] 本章主线
> **云数据库 = 构建并部署在云基础设施上的数据库服务**，通过 Internet 提供与传统关系型/非关系型数据库相同的功能，**外加云计算带来的灵活性**；**不用买专用硬件，也不用操心运行和扩展数据库的基础设施**。按需求和团队能力，你可以选**全托管或自管理**。
> 全章骨架：**关系型 vs 非关系型的分野（p47）→ 逐个服务展开（Cloud SQL / Spanner / Firestore / Bigtable / Memorystore）→ 并排对比（p61）**。

### Advantages of databases in the cloud 云数据库的五大优势（p45）

| 优势 | 要点 |
|---|---|
| **Managed 托管** | 提供自动化**数据库供给（provisioning）、存储容量管理**及其他**耗时管理任务**的选项 |
| **Scalable 可扩展** | 数据量增减时，存储容量**可在运行时（at runtime）调整** |
| **Easy to access 易访问** | 可通过 **API 或 Web 控制台**经 Internet 轻松访问 |
| **Disaster recovery 灾备** | 托管数据库提供**自动备份与恢复**，把实例还原到**更早的状态** |
| **Secure 安全** | **静态加密 + 传输加密**，以及与交互应用之间的**私有连接** |

### 关系型 vs 非关系型数据库（p47）

#### Relational Databases 关系型数据库（p47）

信息存在 **tables（表）、rows（行）、columns（列）** 中，这种安排**通常最适合结构化数据** → 用于**数据结构不经常变化**的应用。多数关系库用 **SQL** 交互。

**ACID 四条（必背）**：

| 字母 | 含义 | 原文解释 |
|---|---|---|
| **A**tomic 原子性 | **事务中所有操作要么全部成功，要么回滚** | All operations in a transaction succeed or the operation is rolled back |
| **C**onsistent 一致性 | **事务完成时，数据库在结构上是健全的** | On the completion of a transaction, the database is structurally sound |
| **I**solated 隔离性 | **事务之间不互相竞争**；对数据的争用访问由数据库调解，使**事务看起来是顺序执行的** | Contentious access to data is moderated by the database so that transactions appear to run sequentially |
| **D**urable 持久性 | **应用事务的结果是永久的**，即使发生故障 | The results of applying a transaction are permanent, even in the presence of failures |

**典型场景**：需要**高准确性**和**事务性查询**的应用，如**金融和零售交易**。

> [!note] 书里的银行例子（很适合拿来解释为什么需要强一致）
> 银行客户发起转账请求时：你要确保**这笔交易是可行的**，并且**基于最新的账户余额发生**。
> 结论（原文）：**在这种情况下，报错或要求重新提交是可以接受的，但"陈旧的响应（stale response）"是不可接受的。**
> 这句话是"**为什么金融场景必须强一致**"的最佳一句话论证。

#### Nonrelational databases 非关系型数据库 / NoSQL（p47）

以**非表格形式**（如 **documents**）存储**复杂、非结构化数据**。常用于：需要组织**大量复杂且多样的数据**，或**数据结构持续演进**以满足新业务需求的场景。

**为什么更快**：**查询不必访问多个表就能给出答案** → 适合**数据可能频繁变化**或**处理多种不同类型数据**的应用。

> 书里的服装店例子：衬衫有**自己的 document**，包含**全部信息（尺码、品牌、颜色）**，且**留有空间以后加更多参数**（袖长、领型）。

**让 NoSQL 快的四大性质（必背）**：

| 性质 | 说明 | **重要例外** |
|---|---|---|
| **Optimized 针对性优化** | 通常为**特定工作负载模式**优化（**key-value、graph、wide-column**） | — |
| **Horizontal scaling 水平扩展** | 用 **range 或 hashed 分布**实现水平扩展 | — |
| **Eventual consistency 最终一致性** | 多数 NoSQL 存储在**稍后的某个时间点**才表现出一致性（如**读时惰性处理**） | **Firestore 提供强全局一致性（strong global consistency）** |
| **Transactions 事务** | **多数 NoSQL 不支持跨分片事务或灵活的隔离模式** | **Firestore 提供跨分片的 ACID 事务，带 serializable isolation（可串行化隔离）** |

**能存什么**：documents、key-value、graphs、wide columns 等。

**扩展方式对比**：非关系库**通过加服务器轻松水平扩展**；而**一些关系库通过增大机器规格垂直扩展**（**但 Cloud Spanner 这类关系库支持 scale-out 和严格一致性**）。

> [!warning] 易错点：Firestore 是 NoSQL 里的"异类"
> 书里**两次**用 "However, Firestore..." 把 Firestore 从 NoSQL 的通病里摘出来：**强全局一致性 + 跨分片 ACID 事务 + serializable isolation**。
> 所以"**NoSQL = 最终一致、不能跨分片事务**"这个刻板印象**对 Firestore 不成立**。这是高频陷阱。

#### Which One Is Best?（p47）

> [!note] 核心考点：一句话决策规则
> - 应用需要 **ACID 事务** 且 **数据不会变化太多** → **关系型数据库**
> - **数据以后可能会变**，且 **规模和可用性的要求高于一致性** → **非关系型数据库**

### Cloud SQL（p49）

> [!tip] 定位
> **Cloud SQL = 全托管关系型数据库**，支持 **MySQL、PostgreSQL、SQL Server**。
> **解决什么问题**：构建应用时几乎一定需要关系库做事务处理 → Cloud SQL **降低维护成本**，并**自动化数据库供给、存储容量管理、备份、以及开箱即用的高可用和灾备/故障转移**。
> **何时选用**：**通用 Web 框架、CRM、ERP、SaaS、电商应用**（p61 明确列出）。
> **关键能力**：**快速搭建**（标准连接驱动 + 内建迁移工具）。

#### How to Set Up Cloud SQL（p49）

**三步配置**：

1. 选择实例所在的 **region 和 zone**（选定即创建）；
2. 配置 **machine type**：应用所需的**正确 CPU 数量和内存量**；
3. 选择**存储类型（SSD 或 HDD）**——依据 **latency 延迟、QPS（queries per second 每秒查询数）和 cost 成本**要求。

#### Reliability and Availability（p49）

| 能力 | 要点 |
|---|---|
| **Automated backups + point-in-time recovery** | 自动备份与**时间点恢复**；可**设置备份的时间窗和位置** |
| **Built-in HA（生产环境推荐开启）** | 支持 **99.95% SLA**。GCP 用 **heartbeat 信号持续监控** Cloud SQL 实例；**primary 失败时自动 failover 到所选 region 内的另一个 zone** |
| **Cross-region replicas** | 可**跨 region 创建副本**，防范**区域级故障** |
| **Automatic storage increase** | 开启后**临近容量上限时自动增加存储** |
| **Cloud SQL Insights（免费工具）** | 帮助**检测、诊断和定位** Cloud SQL 数据库中的**查询问题**；提供自助、直观的监控与诊断信息，**不止于检测，还帮你定位性能问题的根本原因** |

> [!warning] 易错点：SLA 数字的归属
> 本书出现的 SLA 很多，**必须按服务记清楚**：
> **Cloud SQL HA = 99.95%**｜**Firestore = 99.999%**｜**Spanner = 最高 99.999%**｜**Bigtable 单 zone 实例 = 99.9%，双集群多集群路由 = 99.99%，跨 3 地域 = 99.999%**｜**Memorystore = 99.9%**｜**Google Cloud VMware Engine = 最高 99.99%**。
> 别张冠李戴。

#### Migrating an Existing MySQL Database to Cloud SQL（p49）

**Database Migration Service（DMS）**：简化 **MySQL 和 PostgreSQL** 数据库从**本地、Google Compute Engine、以及其他云**迁移到 Cloud SQL 的过程。

- 特性：**serverless、易搭建、无额外费用（available at no additional cost）**；**持续复制数据**以实现**最小停机时间的迁移**。

**工作流程（4 步）**：

1. **提供数据源详情**——数据库引擎类型（**MySQL、PostgreSQL、Amazon RDS 或其他**）；选择**一次性（one time）或持续（continuous）复制**以实现最小停机；
2. **创建一个 Cloud SQL 实例作为目标**；
3. **建立与源实例的连接**（DMS 提供多种选项）：
   - **allow-list 一个 IP 地址**
   - 通过**云上虚拟机建立反向 SSH 隧道**
   - 或设置 **VPC peering**
4. 最后**测试并提升（promote）**迁移后的实例为 **primary Cloud SQL 实例**。

#### Security and Compliance（p49）

- Cloud SQL 中的数据**自动静态加密和传输加密**；
- **外部连接可强制为 SSL-only**；
- 安全连接可用 **Cloud SQL Proxy**——帮你**从本地机器连接到 Cloud SQL 实例**的工具；
- 可用**防火墙保护**控制网络访问。

#### Cloud SQL in Action（p49）

Cloud SQL 可与不同计算选项配合，用在多种用例中：

| 组合/用例 | 说明 |
|---|---|
| 任何应用的**事务型数据库** | 基础用法 |
| 与 **BigQuery** 搭配做**长期分析后端** | OLTP → OLAP |
| 与 **Vertex AI** 搭配做**预测分析** | 见第 7 章 |
| 与 **Pub/Sub** 搭配做**事件驱动消息** | 见第 4 章 |
| 与 **Datastream（Change Data Capture）** 组合 | 构成**任意 incoming data 的实时分析解决方案** |

**具体例子**：Web/移动应用、游戏、预测分析与库存跟踪。

> [!note] 关键结论：Cloud SQL + Datastream 是"实时分析"的标配组合
> **Datastream 做 CDC（变更数据捕获）**，把 Cloud SQL 的变更实时同步到 BigQuery —— 这是第 4 章 p101 会展开的链路，**在这里先记住这个组合**。

### Cloud Spanner（p51）

> [!tip] 定位（GCP 的旗舰数据库，**必背**）
> **Cloud Spanner = 唯一的企业级、全球分布式、强一致的数据库服务**，专为云构建，** specifically to combine 关系型数据库结构的优势与非关系型数据库的水平扩展能力**。
> **解决什么问题**：既想要 **ACID 事务 + SQL + 关系结构**，又想要 **NoSQL 级别的横向扩展**。
> **何时选用**：**游戏、支付方案、全球金融账本、零售银行、库存管理**——需要**无限扩展 + 强一致 + 高可用**（p61）。
> **关键指标**：**最高 99.999% 可用性**。

#### How Does Spanner Work?（p51）

**部署形态**：你可以按自己选择配置 —— **指定数量的 nodes、databases 和 zones**。

> 书里的例子：**一个 4 节点的 regional Cloud Spanner 实例，承载 2 个数据库**。

| 概念 | 要点 |
|---|---|
| **Node** | Spanner 中**计算能力的度量单位**。**Node servers 处理读写/提交事务请求，但不存数据** |
| **复制** | **每个 node 在 region 内的 3 个 zone 之间复制**；**数据库存储也在 3 个 zone 之间复制** |
| **读写归属** | **某 zone 中的 node 负责读写该 zone 中的存储** |
| **底层存储** | 数据存在 Google 底层的 **Colossus 分布式复制文件系统**中 |
| **为什么这样设计** | 因为**数据不绑定到单个 node**，所以**重新分配负载有巨大优势**；**若某个 node 或 zone 失败，数据库依然可用**（由剩余 node 提供服务），**维持可用性无需人工干预** |

> [!note] 关键结论：计算与存储分离
> **Node 只算不存，数据放在 Colossus**。
> 这正是"**扩节点不需要搬数据**"的原因，也是 Spanner 能做到弹性伸缩的地基。这个架构思想和 Bigtable 的"separation of processing and storage"（p57）**是同一个套路**。

#### How Does Spanner Provide High Availability and Scalability?（p51）

| 概念 | 要点 |
|---|---|
| **Split** | 数据库中**每张表按主键排序存储**；表**按主键范围切分**，这些划分称为 **splits**。每个 split **由不同的 Spanner node 完全独立地管理** |
| **Split 数量** | 随数据量变化；**空表只有单个 split** |
| **Dynamic resharding** | splits 会根据**数据量和负载动态重平衡** |
| **Paxos group** | **split 副本关联到一个跨 zone 的组（Paxos）**；用 **Paxos 共识协议**确定**其中一个 zone 为 leader** |
| **Leader 职责** | 负责**管理该 split 的写事务**；**其他副本可用于读** |
| **Leader 失效** | 重新确定共识，**可能选出新 leader** |
| **领导力分散** | **不同 split 的 leader 可以是不同 zone**，从而把 leader 角色**分散到所有 Spanner 计算节点上**；**一个 node 通常是某些 split 的 leader、同时是另一些 split 的 replica** |

> [!note] 关键结论
> 通过 **splits（分片）+ leaders（领导者）+ replicas（副本）** 这套分布式机制，Spanner **同时实现了高可用与可扩展性**。
> **记住：leader 管写，replica 可服务读** —— 这是后面理解 strong read / stale read 的前提。

#### How Do Reads and Writes Work?（p51）

**两种读**：

**① Strong reads（强读）** —— 需要读到**绝对最新值**时使用。五步流程：

1. Cloud Spanner API **识别 split**，**查找到该 split 使用的 Paxos group**，然后把请求**路由到其中一个副本**（**通常与客户端在同一 zone**）。例子：请求被发到 zone 1 的只读副本；
2. 该副本**向 leader 请求是否可以读**，并**索取该行上最新事务的 TrueTime 时间戳**；
3. Leader 响应，副本**把响应与自身状态比较**；
4. **若该行是最新的，就可以返回结果；否则需等待 leader 发送更新**；
5. 响应发回客户端。

> [!warning] 特殊情况（原文）
> 某些情况下——例如**读请求在途时该行刚被更新**——**副本的状态已经足够新，甚至不需要向 leader 询问最新事务**。

**② Stale reads（陈旧读）** —— **读延迟比拿到最新值更重要**、**可以容忍一定数据陈旧**时使用。

- 客户端**不请求绝对最新版本**，只要**最近的数据**（例如**最多 n 秒之前**）；
- 若 **staleness factor 至少为 15 秒**，**大多数情况下副本无需查询 leader** 就能返回数据，因为其内部状态显示数据已足够新。

> [!note] 核心结论（原文金句）
> "**you can see that in each of these read requests, no row locking was required — the ability for any node to respond to reads is what makes Cloud Spanner so fast and scalable.**"
> **任何节点都能响应读、全程无行锁** —— 这就是 Spanner 快且可扩展的根本原因。
> **15 秒** 是 stale read 能否跳过 leader 的关键阈值，值得记住。

#### How Does Spanner Provide Global Consistency?（p53）

**TrueTime 是什么**：一种**跨多个数据中心同步所有机器时钟**的方法。

| 要点 | 说明 |
|---|---|
| **时钟源** | 系统**结合 GPS 和原子钟**，**各自纠正对方的失效模式** |
| **冗余** | 当然使用**多重冗余**组合两个来源，为所有 Google 应用提供准确时间源 |
| **时钟漂移** | 每台机器**仍可能发生 clock drift**；**即使每 30 秒同步一次**，服务器时钟与参考时钟的**差异仍可能高达 2 ms** |
| **漂移形状** | 看起来像**锯齿图（sawtooth）**：不确定性**不断增加，直到被一次时钟同步纠正** |
| **关键设计** | 由于 **2 ms 在计算领域已相当长**，**TrueTime 把这个不确定性作为时间信号的一部分包含进来** |

> [!warning] 易错点：TrueTime 不是"精确时间"，是"带误差区间的时间"
> 很多人以为 TrueTime = 精确时钟。**恰恰相反**：TrueTime **显式返回的是一个包含不确定性的区间**。
> 正因为事务会**等待这个不确定性区间过去**，Spanner 才能在不依赖单一时钟的情况下给出**全局外部一致性（external consistency）**。
> **记住两个数字：每 30 秒同步一次；最大偏差 2 ms。**

### Firestore（p55）

> [!tip] 定位
> **问题背景**（原文切入角度很有意思）：产品团队常疑惑"为什么做一个新功能/应用要这么久"，原因之一是**技术复杂性**，包括**用于管理和存储数据的后端服务的复杂性**；**花在处理这种复杂性上的时间，是对交付核心业务价值的干扰**。
> **Firestore 通过"完整的 backend-as-a-service 让 Google Cloud 管理后端复杂性"来消除这种干扰**，并充当**把整个 GCP 后端生态、Firebase 的应用内服务、以及 Google 的核心 UI 框架和 OS 智能粘合在一起**的胶水。
>
> **定义**：**Firestore = serverless、全托管的 NoSQL 文档数据库**，**从零扩展到全球规模，无需配置、无停机**。
> **何时选用**：**电商、游戏、IoT、实时仪表盘**等所有通用用例；尤其适合**实时应用和移动应用**（p61）。

**Firestore 的独特之处（7 条，p55）**：

1. 适合**快速、灵活、可扩展的 Web 和移动开发**，支持**直连数据库**；
2. 支持**毫不费力的实时数据同步**——数据库中的变更**发生时即同步**；
3. 对**离线模式**的健壮支持：即使 **Internet 不可用或不稳定**，用户也能继续交互；
4. **完全可定制的安全和数据校验规则**，确保数据始终受保护；
5. 内建**强一致性、弹性扩展、高性能**，以及**业界最佳的 99.999% 可用性**；
6. 与 **Firebase 和 GCP 服务（如 Cloud Functions 和 BigQuery）集成**；
7. 除丰富的 GCP 服务集成外，还通过 **Firebase Extensions** 提供**一键式的第三方伙伴深度集成**。

#### Document-Model Database（p55）

- 所有数据存在 **documents（文档）** 里，文档存在 **collections（集合）** 里。
- **一个 document 可以想象成一个 JSON 对象**：一个**字典，一组 key-value 映射**，值可以是多种受支持的数据类型，包括**字符串、数字或二进制值**。
- **文档不能直接包含其他文档**，但**可以指向包含其他文档的 subcollections（子集合）**，子集合又指向子集合，**如此嵌套**。

**这种结构的好处**：

- **所有查询都是 shallow（浅层）的** —— 你可以**取一个文档而不用担心把它下面的所有数据都取出来**；
- 意味着你可以**按对你逻辑上合理的方式分层组织数据**，而**不用担心拉取大量不必要的数据**。

> [!note] 关键结论：shallow query 是文档模型的核心优势
> **取父文档不会级联拉取子集合** → 读取成本可预测。
> 这跟关系型的 JOIN 级联、以及"宽表一次捞一大片"形成对比，是文档库在高并发读场景便宜的根本原因。

#### How Do You Use Firestore?（p55）

**两种模式**：

| 模式 | 特点 | 指标 |
|---|---|---|
| **Firestore in Native mode** | 特点是**能把 Web 和移动应用直连到 Firestore** | 支持**每秒最多 10K 次写入**，**超过一百万连接** |
| **Firestore in Datastore mode** | **只支持 Firestore 的服务器端使用** | 支持**无限扩展，包括写入** |

> [!warning] 易错点：Native 有写入上限，Datastore 没有
> **Native mode 上限 10K writes/s**；**Datastore mode 写入无限扩展**，但**只能服务端用**。
> 需要**移动端直连** → Native；需要**海量写入的服务端负载** → Datastore mode。**这是 Firestore 选型的第一道分水岭。**

### Cloud Bigtable（p57）

> [!tip] 定位
> **Cloud Bigtable = 全托管的宽列（wide-column）NoSQL 数据库**，可扩展到 **PB 级**。
> **解决什么问题**：**低延迟 + 大量读写 + 规模下保持性能**（p57 开场问句："Building an application that needs low latency and high throughput?"）。
> **关键指标**：**延迟为个位数毫秒（single-digit milliseconds）**。
> **何时选用**：**时间序列数据、MapReduce 类操作**的理想数据源。
> **生态兼容**：支持**开源 HBase API 标准**，易于与 **Apache 生态**（HBase、Beam、Hadoop、Spark）集成；也集成 GCP 生态（**Memorystore、BigQuery、Dataproc、Dataflow**）。

#### Some Cloud Bigtable Features（p57）

| 特性 | 要点 |
|---|---|
| **加密** | **默认用 Google 管理的加密密钥加密**；特定合规与监管要求下，若客户需自己管理密钥，也支持 **CMEK（customer managed encryption keys）** |
| **Backups 备份** | 可**保存表的 schema 和数据的副本**，之后**从备份恢复到一张新表**。备份可帮你从**应用级数据损坏**或**运维人员误删表**这类错误中恢复 |

#### Scale and High Availability (HA)（p57）

> [!note] 规模数字（原文）
> **Bigtable 管理着接近 10 EB（exabytes）的数据。**

- **性能可预测且线性可扩展**；**吞吐量通过增删 node 调整 —— 每个 node 提供最多 10,000 ops/秒（读+写）**。
- **SLA 阶梯（必背）**：

| 配置 | SLA |
|---|---|
| **Zonal 实例** | **99.9%** |
| **多集群路由跨 2 个集群（multicluster routing）** | **99.99%** |
| **路由策略跨 3 个不同 region 的集群** | **99.999%** |

- **一致性**：**单集群内强一致**；**集群间复制带来最终一致性（eventual consistency）**。

**Replication（复制）**：

- 通过把数据复制到**多个 region** 或**同一 region 内的多个 zone** 来提升**可用性和持久性**；
- 用法：**创建带多于一个集群的实例，或给已有实例添加集群**；
- **最多支持 4 个复制集群**；
- **Bigtable 把实例中每个集群都当作 primary cluster** —— 所以**每个集群都能读写**；
- 也可配置成**让来自不同类型应用的请求路由到不同集群**；
- **数据和数据变更跨集群自动同步**。

#### How Does It Optimize Throughput?（p57）

**核心机制**：**处理与存储分离（separation of processing and storage）** → Bigtable 能通过**调整 node 与数据的关联关系**自动配置吞吐量。

**两个手段**：

| 手段 | 机制 |
|---|---|
| **Rebalancing 重平衡** | 若 Node A 负载很重，**路由层可以把部分流量移到负载较轻的 node**，提升整体性能 |
| **Resizing 扩缩容** | **加入 node** 后再次确保**跨 node 的负载均衡**，保证最佳整体吞吐量 |

**App profile 与流量路由对性能的影响**：

| 路由方式 | 特点 |
|---|---|
| **Multicluster routing（多集群路由）** | **自动把请求路由到实例中距离应用最近的集群**，然后**写入被复制到实例中其他集群**。这种自动选择最短距离带来**最低可能的延迟** |
| **Single-cluster routing（单集群路由）** | 对某些用例是最优的，例如**分离工作负载**，或在**单集群上需要 read-after-write 语义**；**但不会像多集群路由那样降低延迟** |

> [!warning] 易错点：复制提升读吞吐，但**不提升写吞吐**
> 原文解释得很清楚：**写到一个集群必须被复制到实例中所有其他集群**，导致**每个集群都要花 CPU 资源从其他集群拉取变更**。
> 所以：**复制 → 读吞吐 ↑、读延迟 ↓（数据离用户更近）；写吞吐不变（每个集群都要承担复制开销）。**
> 这是 Bigtable 容量规划里最容易算错的一项。

### Memorystore（p59）

> [!tip] 定位
> **背景**：当今许多应用（**游戏、网络安全、社交媒体**）需要**亚毫秒级（sub-millisecond）延迟**处理数据以交付实时体验 → 你需要**内存数据存储**。最流行的两个是 **Redis 和 Memcached**。
> **Memorystore = GCP 上适用于 Redis 和 Memcached 的全托管内存数据存储服务**。
> **解决什么问题**：自动化**供给、复制、故障转移、打补丁**这些复杂任务，让你把时间花在别处。
> **关键指标**：**99.9% SLA**。
> **典型用途**：各类**内存缓存和临时存储**；**Memorystore for Redis 也可用作高可用的 key-value 存储**。

**用例清单（p59）**：Web 内容缓存、**session 存储**、**分布式锁**、**流处理**、**推荐**、容量缓存、**游戏排行榜**、**欺诈/威胁检测**、**个性化**、**AdTech**。

#### What are Your Application's Availability Needs?（p59）

| 服务 | 层级 | 适用 |
|---|---|---|
| **Memorystore for Redis** | **Basic tier** | 最适合**把 Redis 当缓存用**、**能承受冷重启和全量数据清空**的应用 |
| | **Standard tier** | 通过**复制和自动故障转移**提供**高可用** |
| **Memorystore for Memcached** | 按 **node** 供给，每 node 有 **vCPU 和 memory per cores per node** | 可**根据具体应用需求**选择 |

> [!warning] 原文表述存疑标注
> p59 原文为 "Memorystore for Memcached instances are provisioned on a node basis with **vCPU and memory per cores per node**"——**"memory per cores per node" 这个表述语法上不通顺**（疑为 "memory per core per node" 或排版串行）。
> **理解要点不变：Memcached 按 node 供给，可按 vCPU 和内存规格挑选。具体规格以官方文档为准。**

#### Features and Capabilities（p59）

| 能力 | 要点 |
|---|---|
| **Secure 安全** | 用 **VPC 网络和 private IP** 保护，**不暴露到 Internet**；带 **IAM 集成**保护数据。**Memorystore for Redis** 还提供**实例级 AUTH** 和**传输加密**。符合主要认证（**HIPAA、FedRAMP、SOC2**） |
| **Observability 可观测** | 可用 **Cloud Monitoring** 监控实例并设置自定义告警；也能与 **OpenCensus** 集成以**深入客户端侧指标** |
| **Scalable 可扩展** | **从最低 tier 和最小规格起步，按需增长**。提供**基于 API 的自动扩缩**和**跨 zone 的优化 node 放置**（冗余）。**Memorystore for Memcached 支持最大 5 TB 的集群**，实现**极低延迟下数百万 QPS** |
| **Highly available 高可用** | **Memorystore for Redis 实例跨两个 zone 复制**，提供 **99.9% 可用性 SLA**；实例被持续监控并**自动故障转移**，应用**受到的干扰极小** |
| **Migrate with no code changes** | **与开源软件兼容**，因此切换应用**无需改代码** |
| **Backups** | Memorystore for Redis 提供 **import/export 功能**，可用 **RDS 快照**把 Redis 实例迁移到 GCP |

#### Use Cases（p59）

| 用例 | 要点 |
|---|---|
| **Caching 缓存** | 缓存是现代应用架构不可分割的一部分。用例：**会话管理、频繁访问的查询、脚本、页面** |
| **Gaming 游戏** | 借助 **Sorted Set** 数据结构，轻松维护排行榜的**分数排序列表**并保证**元素唯一性**；**Redis hash** 让**存储和访问玩家档案又快又容易** |
| **Stream Processing 流处理** | 无论是处理 **Twitter feed** 还是 **IoT 设备的数据流**，Memorystore 与 **Dataflow 和 Pub/Sub** 组合，都是流式解决方案的**完美选择** |

### 数据库并排对比（p61）

> [!abstract] 本章结论章：6 个数据库横向对比（**必背**）

#### 三个关系型数据库选项（p61）

| 服务 | 定位 | 最佳用例 |
|---|---|---|
| **Cloud SQL** | GCP 上的**托管 MySQL、PostgreSQL、SQL Server**。降低维护成本，自动化数据库供给、存储容量管理、备份、以及**开箱即用的高可用与灾备/故障转移** | **通用 Web 框架、CRM、ERP、SaaS、电商应用** |
| **Cloud Spanner** | **企业级、全球分布式、强一致**数据库，**最高 99.999% 可用性**；专为**结合关系结构优势与非关系水平扩展能力**而构建；**唯一**把 **ACID 事务 + SQL 查询 + 关系结构**与 **NoSQL 级可扩展性**结合在一起的数据库 | **游戏、支付方案、全球金融账本、零售银行、库存管理**——需要**无限扩展 + 强一致 + 高可用** |
| **Bare Metal Solution** | 提供硬件，在 GCP 上运行**低延迟的专用工作负载**；特别适合**想把 Oracle 数据库 lift and shift 到 GCP** 的场景。支持**数据中心退役**，为**legacy 应用现代化**铺路 | **Oracle lift-and-shift**（详见第 1 章 p25） |

#### 三个非关系型数据库选项（p61）

| 服务 | 定位 | 最佳用例 |
|---|---|---|
| **Firestore** | **serverless 文档数据库**，**按需扩展**、**强一致**、支持 **ACID 事务**、**最高 99.999% 可用性**，并充当 **backend-as-a-service**。是**为构建应用而优化的 DBaaS** | **所有通用用例**：**电商、游戏、IoT、实时仪表盘**。用户可**与实时和离线数据交互与协作** → 非常适合**实时应用和移动应用** |
| **Cloud Bigtable** | **稀疏填充的表**，可扩展到**数十亿行、数千列**，能存 **TB 乃至 PB 级**数据。适合**存储大量单键（single-keyed）数据且延迟极低**。支持**高读写吞吐，延迟为个位数毫秒**，是 **MapReduce 操作**的理想数据源。支持**开源 HBase API 标准** | **时间序列、IoT、广告技术、MapReduce/批分析** |
| **Memorystore** | GCP 上 **Redis 和 Memcached** 的全托管**内存数据存储**服务。最适合**内存型和临时数据存储**；自动化**供给、复制、故障转移、打补丁**。因**极低延迟和高性能** | **Web 和移动、游戏、排行榜、社交、聊天、newsfeed 应用** |

> [!note] 关键结论：一张表记住 GCP 数据库选型
> | 我要什么 | 选什么 |
> |---|---|
> | 通用 OLTP，MySQL/PG/SQL Server，小中规模 | **Cloud SQL** |
> | 全球规模 + 强一致 + 关系模型 | **Cloud Spanner** |
> | Oracle 原地搬迁 | **Bare Metal Solution** |
> | 移动/Web 实时同步、文档模型、离线可用 | **Firestore** |
> | PB 级、个位数毫秒、时序/宽列 | **Cloud Bigtable** |
> | 亚毫秒缓存 / 会话 / 排行榜 | **Memorystore** |

> [!question] 第 3 章自测
> 1. 云数据库的 5 大优势？
> 2. ACID 四条各自的含义（用原文的英文表述复述）？
> 3. 书里银行转账的例子论证了什么结论？
> 4. NoSQL 快的 4 个性质？其中哪两条 Firestore 是例外？
> 5. 关系型 vs 非关系型的一句话决策规则？
> 6. Cloud SQL 搭建的 3 步？HA 的 SLA 是多少？failover 到哪？
> 7. DMS 迁移的 4 步？3 种建立连接的方式？
> 8. Spanner 里 node 存不存数据？数据存在哪？为什么这样设计？
> 9. Spanner 的 split / Paxos group / leader 各自的作用？
> 10. Strong read 的 5 步流程？Stale read 的 15 秒阈值意味着什么？
> 11. TrueTime 用什么时钟源？同步周期？最大偏差？为什么要把不确定性包含进时间信号？
> 12. Firestore Native mode 和 Datastore mode 的区别与指标？
> 13. Bigtable 单 node 吞吐？三种配置下的 SLA？最多几个复制集群？
> 14. Bigtable 复制为什么提升读吞吐却不提升写吞吐？
> 15. Memorystore 的 Basic / Standard tier 区别？Memcached 最大集群规模？
> 16. 6 个数据库各自的"最佳用例"能否背出来？

## Chapter 4: Data Analytics 数据分析（p62）

> [!abstract] 本章主线（全书篇幅最长的一章，p62-p97）
> **数据分析流水线（data analytics pipeline）**的起点是 **data lake 数据湖**（**集中式存储库，以原始形式大规模存放所有结构化和非结构化数据**）；流水线**处理**数据——**清洗、丰富、转换**——使其对下游应用有用；**数据仓库（data warehouse）**以**关系格式、可通过 SQL 访问**的方式存储处理后的数据；分析、BI 和数据科学团队访问数据仓库中的数据，创建**仪表盘、用于预测的 ML 模型**等。
>
> **全章骨架（p95 的总览）**：
> `Capture 采集 → Process 处理 → Store 存储 → Analyze 分析 → Use 使用`
> 再加上**横跨全链路**的几类服务：**Data Fusion（集成）、Data Catalog（元数据）、Composer（编排）、Datastream（CDC）**。

### 5 Steps to Create a Data Analytics Pipeline 构建数据分析流水线的五步（p64-p65）

> [!note] 核心考点：五步流水线（**必背**，p95 会再次复现）

| # | 步骤 | 要点 |
|---|---|---|
| **1** | **Capture 采集** | 从各种数据源**摄取**数据。分两类：<br>**a. Batch data 批数据** = **按固定周期存储**、再**批量处理**的数据<br>**b. Real-time data 实时数据** = 从网站（**clickstream 点击流**）或 **IoT 设备**发出的数据流 |
| **2** | **Process 处理** | 数据被摄取后**处理并丰富**，使下游系统能以**它最理解的格式**使用。**业务在加工阶段对数据进行处理**，然后把数据**投入 sink（汇）**——用于存放已丰富和处理后数据的**存储设备**。 |
| **3** | **Store 存储** | 处理后的数据要存起来以支撑分析项目。两种存储：<br>**a. Data warehouse 数据仓库** = 存放**已为特定目的处理过的、结构化的、已过滤的数据**（特定报表、分析、数据集市、机器学习）<br>**b. Data lake 数据湖** = **原始数据的巨大池子**，用途**要么是临时的、要么尚未定义**；是**集中式存储库**，安全存放大量**结构化、半结构化、非结构化**数据，**以原生格式存储**、**处理任何种类的数据、忽略体积限制** |
| **4** | **Analyze 分析** | 存在数据仓库中的数据可被下游系统用于分析。这是**数据分析师和数据科学家跑查询探索数据**的阶段 |
| **5** | **Use 使用** | 数据进仓库后可被**多个不同的内部客户**使用。**分析师分析数据，数据科学家把同一份数据拉进 Jupyter Notebook 或训练 ML 模型**；可创建**数据集市、仪表盘、报表**，或与**外部数据和报表系统集成** |

> [!warning] 原文笔误标注（p65）
> 第 2 步的例子原文为："Your business logic requires the input data to be **maked** and tokenized for security reasons"——**"maked" 是明显的笔误**，结合上下文（安全原因 + tokenized）应为 **masked（脱敏/掩码）**。
> 第 3 步的引导句原文为 "After the data is **processing**"（应为 processed）。**两处均为原文/排版错误，不影响理解。**

**贯穿所有阶段的三类因素（p65）**：

| 因素 | 说明 |
|---|---|
| **Data integration 数据集成** | 数据**总在多个不同的地方**；任何阶段你都可能需要数据集成服务，把来自其他系统的数据**汇聚到一处（如数据湖）** |
| **Metadata management 元数据管理** | 数据科学家和分析师需要能**快速发现、理解并在一处管理所有数据** → 元数据管理系统让你**为技术和业务用户民主化数据与洞察** |
| **Workflow orchestration 工作流编排** | 数据流水线**不只跑一次**；多数流水线需要**排程并在一段时间内反复运行**、任务需要被定义 → 需要工作流编排工具来**轻松编写、调度和监控**流水线 |

#### Extract, Transform, and Load (ETL)（p65）

- **ETL 本质上是一条处理批量数据的数据流水线**。
- **数据流水线不一定要以"把数据加载到存储或分析系统"结束**——它们也可以**通过 webhook 触发一个业务流程**。

> [!info] 建议复习原书图表：第 66 页（整页大图，无正文）
> 核心结论：**ETL 只是流水线的"一种结局"**——图要传达的是"流水线 ≠ 一定入库"，**触发业务流程也是合法终点**。

### Pub/Sub 消息服务（p67）

> [!tip] 定位
> **问题背景**（原文切入）：你把单体应用重构成了服务，交付更快、代码更干净，**但服务间通信的复杂性导致了性能问题**，而且**每有新团队要集成就要开一堆会** → **是时候考虑异步通信了**：服务**发布并监听流经消息系统的事件**，服务**解耦**且可持续扩展。
> **Pub/Sub = 一套全托管消息服务**。可用作**面向消息的中间件**，或用于**流式分析流水线的事件摄取与投递**。
> **何时选用**：微服务间解耦通信、事件摄取、流式分析的暂存点。

#### Pub/Sub vs Pub/Sub Lite（p67）

> [!note] 核心考点：两种"口味"怎么选（**必背表**）

| **Pub/Sub** | **Pub/Sub Lite** |
|---|---|
| 为**实时分析**提供消息与事件摄取 | **为成本而非可靠性做优化（Optimizes for cost over reliability）** |
| **无服务器（serverless）**，**自动扩缩容**，**按需自动供给** | **需要你自己管理容量** |
| 支持**跨地域**发布与订阅事件 | **可用存储比 Pub/Sub 少** |
| 每个 topic **最多可创建 10,000 个订阅应用**；为**发布方和订阅方提供独立的容量和计费** | **比 Pub/Sub 便宜最多 90%（up to 90% cheaper）** |
| 支持 **push 投递模型**，特别适合**微服务之间通信** | — |

> [!warning] 易错点：Lite 的"代价"是容量自己管
> Lite 便宜 90% 不是白来的：**你要自己管理容量**（分区/预留吞吐），且**存储更少、可靠性更低**。
> **判断口诀：能接受自己规划容量 + 能容忍较低可靠性 → Lite；否则 → Pub/Sub。**

#### How Does Pub/Sub Work?（p67）

- **Publisher（发布者）**应用创建消息并发送到 **topic**；**Subscriber（订阅者）**应用创建对 topic 的 **subscription** 来接收消息。
- 通信模式：**one-to-many（fan-out 扇出）、many-to-one（fan-in 扇入）、many-to-many**。

**六步流程（必背）**：

1. 发布者应用在 Pub/Sub 服务中**创建一个 topic** 并向其发送消息。**消息包含 payload 和描述 payload 内容的可选 attributes**。
2. 服务确保**已发布的消息代表订阅被保留**。一条已发布的消息**会为某个订阅保留，直到被消费该订阅的任何订阅者确认（acknowledged）**。
3. Pub/Sub **把消息从一个 topic 分别转发给它的所有订阅**（individually）。
4. 订阅者接收消息有两种方式：**Pub/Sub 推送到订阅者选择的端点**，或**订阅者从服务拉取**。
5. 订阅者**为每条收到的消息向 Pub/Sub 服务发送确认（acknowledgment）**。
6. 服务**从订阅的消息队列中移除已确认的消息**。

#### Pub/Sub Features（p67-p68）

| 特性 | 要点 |
|---|---|
| **Global routing 全局路由** | 你可以向**世界上任何地方**的 topic 发布消息，它会**在本地持久化以保证低延迟**；另一端，**部署在任何 region 的订阅者无需做任何特殊处理**就能收到来自所有发布位置的消息 |
| **Partition-less in-order delivery 无分区的顺序投递** | 若消息**具有相同的 ordering key 且在同一 region**，你可**启用消息排序**，从而**按 Pub/Sub 服务接收消息的顺序接收消息** |
| **Dead letter topics 死信 topic** | 若 Pub/Sub 尝试投递消息但**订阅者无法确认**，Pub/Sub 可把**无法投递的消息转发到一个 dead-letter topic**，以便**稍后重试投递** |
| **Seek and replay 定位与重放** | 有时你需要**批量修改消息的确认阶段**；seek and replay 特性让你做到这一点（**可回溯到某个时间点/快照重放消息**） |
| **Filtering 过滤** | 可按**消息属性**过滤；当你从一个带 filter 的订阅接收消息时，**只收到匹配 filter 的消息**，而 **Pub/Sub 会自动确认那些不匹配的消息** |

> [!warning] 易错点：Filtering 会自动 ack 不匹配的消息
> **不匹配 filter 的消息被 Pub/Sub 自动确认** = **它们不会被留在队列里，也不会进死信**。
> 这意味着**过滤器写错了会静默丢消息**（从该订阅视角看）。这是 Pub/Sub 过滤器最容易踩的坑。

#### Pub/Sub Use Cases（p69）

**① Asynchronous service integration 异步服务集成**：

- Pub/Sub 作为**传统服务集成的消息中间件**，或**现代微服务的简单通信媒介**。
- **Push 订阅**把事件投递到无服务器 webhook —— **Cloud Functions、App Engine、Cloud Run**，或 **GKE / Compute Engine 上的自定义环境**。
- 当**无法暴露 webhook** 或需要**高效处理更高吞吐量的流**时，可用 **low-latency pull 投递**。

**② Stream analytics 流式分析**：

- 数据摄取**是分析和机器学习的基础**，无论你构建的是**流、批还是统一（unified）流水线**。
- Cloud Pub/Sub 为事件数据在**走向处理、存储和分析**的旅程中提供一个**简单可靠的暂存位置（staging location）**。
- 用 **Cloud Dataflow + Cloud Pub/Sub** 来**丰富、去重、排序、聚合并落地（land）事件**。
- 通过 **Cloud Pub/Sub 的持久存储**混合**实时与批处理**。

> [!info] 建议复习原书图表：第 70 页（整页大图，无正文）
> 核心结论：**Pub/Sub 在流水线里的位置是"暂存区 + 解耦器"**，不是终点。图上把它画在"事件源 → 分析/存储"之间。

### Cloud IoT Core（p71）

> [!tip] 定位
> **Cloud IoT Core = 用于管理 IoT 设备的全托管服务**。
> **解决什么问题**：IoT 项目跑起来后**大量设备产生大量数据** → 需要**高效、可扩展、经济**的方式来**管理这些设备并处理所有信息**。
> **关键能力**：支持**注册、认证、授权**（在 GCP 资源层级内）、**云端存储设备元数据**，以及**从其他 GCP 或第三方服务向设备下发设备配置**。
> **何时选用**：需要**安全连接、管理全球设备机群并摄取其数据**。

#### Main Components 主要组件（p71）

**两大组件：device manager（设备管理器）和 protocol bridges（协议桥）**。

| 组件 | 功能 |
|---|---|
| **Device manager** | **向服务注册设备**，以便你**监控和配置**它们。提供：**设备身份管理**；支持**配置、更新和控制单个设备**；**角色级访问控制**；**用于设备部署和监控的控制台和 API** |
| **Protocol bridges（MQTT 和 HTTP）** | 设备可用这两个协议桥连接到 GCP，用于：**双向消息收发**；**自动负载均衡**；**通过 Pub/Sub 实现全局数据访问** |

#### How Does Cloud IoT Core Work?（p71）

**完整链路（很有代表性，建议背下来作为 IoT 参考架构）**：

- **设备遥测数据**被转发到 **Cloud Pub/Sub topic** → topic 可用于**触发 Cloud Functions** 以及**其他第三方应用**来消费数据。
- 也可用 **Dataflow 做流式分析**，或用**自己的订阅者做自定义分析**。
- Cloud IoT Core 支持**设备直连**和**基于网关（gateway-based）的架构**。两种情况下，**设备的实时状态和运行数据被摄取进 Cloud IoT Core**，**边缘侧的密钥和证书也由 Cloud IoT Core 管理**。
- **从 Pub/Sub**：原始输入**喂进 Dataflow 做转换**；**清洗后的输出**写入 **Cloud Bigtable（用于实时监控）** 或 **BigQuery（用于仓储和机器学习）**。
- **从 BigQuery**：数据可用于 **Looker 或 Data Studio 可视化**，也可用于 **Vertex AI 创建 ML 模型**；创建的模型可用 **Edge Manager（当时处于 experimental 阶段）部署到边缘**。
- **反向控制流**：**设备配置更新或设备命令**可由 **Cloud Functions 或 Dataflow 触发**发给 Cloud IoT Core，再由它更新设备。

> [!note] 记忆锚点：IoT 参考链路
> `设备 → (MQTT/HTTP) → IoT Core → Pub/Sub → Dataflow → {Bigtable 实时监控 / BigQuery 仓储+ML} → {Looker/Data Studio 可视化 / Vertex AI 建模 → Edge Manager 回边}`

#### Design Principles of Cloud IoT Core（p71）

作为**安全连接、管理并摄取全球设备机群数据**的托管服务，Cloud IoT Core 的设计目标是：

- **Flexible 灵活**：**轻松供给设备身份**，使设备能**访问 Google Cloud 的大部分服务**；
- **The industry leader in IoT scalability and performance**（**IoT 可扩展性与性能的行业领导者**）；
- **Interoperable 互操作**：**支持最常见的行业标准 IoT 协议**。

#### Use Cases（p71）

| 用例 | 行业 |
|---|---|
| **Asset tracking, visual inspection, and quality control**（资产追踪、视觉检测、质量控制） | 零售、汽车、工业、供应链、物流 |
| **Remote monitoring and predictive maintenance**（远程监控与预测性维护） | 石油天然气、公用事业、制造、运输 |
| **Connected homes and consumer technologies**（互联家庭与消费技术） | 消费 |
| **Vision intelligence**（视觉智能） | 零售、安防、制造、工业 |
| **Smart living**（智慧生活） | 商业、住宅、智能空间 |
| **Smart factories**（智能工厂：**预测性维护 + 实时车间分析**） | 制造 |

### Dataflow 数据处理（p73）

> [!tip] 定位（**五星服务，必背**）
> **问题背景**：数据**实时**从网站、移动应用、IoT 设备和其他工作负载产生；捕获、处理和分析这些数据是**所有企业的优先事项**。但这些系统产生的数据**常常不是适合分析或便于下游系统有效使用的格式** → 这就是 Dataflow 的用武之地。
> **Dataflow = 用于处理与丰富批或流数据的服务**，服务于**分析、机器学习或数据仓库**等用例。
> **关键特性**：**serverless、快速、成本效益高**，**同时支持流处理和批处理**；用**开源 Apache Beam 库**编写的作业带来**可移植性**；通过**自动化基础设施供给和集群管理**把运维负担从数据工程团队身上移除。

#### How Does Data Processing Work?（p73）

**通用数据处理流水线的三步**：**从 source 读数据 → 转换 → 写回 sink**。

| 步骤 | Dataflow / Beam 的具体机制 |
|---|---|
| **Read** | 数据从 source 读入 **PCollection**。**P 代表 "parallel（并行）"**，因为 **PCollection 被设计为可分布在多台机器上** |
| **Transform** | 对 PCollection 执行一个或多个操作，称为 **transforms**。**每次运行一个 transform 都会创建一个新的 PCollection** —— **因为 PCollection 是不可变的（immutable）** |
| **Write** | 所有 transform 执行完后，流水线**把最终的 PCollection 写入外部 sink** |

**从 Pipeline 到 Dataflow job**：

- 用 **Apache Beam SDK**（语言可选 **Java 或 Python**）创建流水线后，可用 **Dataflow 部署并执行**该流水线，这称为 **Dataflow job**。
- Dataflow 随后**分配 worker 虚拟机**执行数据处理；**你可以自定义这些机器的规格（shape）和大小（size）**。
- **若流量模式是尖刺型（spiky）**，**Dataflow autoscaling** 会**自动增减运行作业所需的 worker 实例数**。
- **Dataflow Streaming Engine** 把**计算与存储分离**，并把**部分流水线执行从 worker VM 移到 Dataflow 服务后端** —— 这**改善了自动扩缩和数据延迟**。

> [!note] 关键结论
> **PCollection 不可变** → 每个 transform 产出新 PCollection。这与函数式编程的不可变集合一致，是 Beam 能安全并行和重试的根基。
> **Streaming Engine 的核心收益**：计算/存储分离 + 执行移出 worker VM → **更好的扩缩 + 更低的延迟**。

#### How to Use Dataflow（p73）

**创建作业的方式**：**Cloud Console UI、gcloud CLI 或 API**。

**三种创建作业的选项**：

| 选项 | 要点 |
|---|---|
| **Dataflow templates** | 提供**一组预构建模板**，并可**创建你自己的自定义模板** → 可**与组织内其他人轻松共享** |
| **Dataflow SQL** | 让你**用 SQL 技能直接从 BigQuery Web UI 开发流式流水线**。可**把来自 Pub/Sub 的流数据与 Cloud Storage 中的文件或 BigQuery 中的表做 join**，**把结果写入 BigQuery**，并**构建实时仪表盘做可视化** |
| **Vertex AI notebooks** | 从 Dataflow 界面使用 **Vertex AI notebooks**，用**最新的数据科学和机器学习框架**构建和部署数据流水线 |

**监控**：**Dataflow inline monitoring** 让你**直接访问作业指标**，帮助在 **step 级别和 worker 级别**排查流水线问题。

#### Dataflow Governance（p73）

使用 Dataflow 时，**所有数据都静态加密和传输加密**。为进一步保护数据处理环境，你可以：

1. **关闭 public IPs**，限制只能访问内部系统；
2. 利用 **VPC Service Controls** —— 帮助**降低数据泄露（data exfiltration）风险**；
3. 使用**自己的自定义加密密钥**，即 **CMEK（customer-managed encryption keys）**。

> [!info] 建议复习原书图表：第 74 页（整页大图，无正文）
> 核心结论：**Dataflow 的图会画 "Source → PCollection → Transform → PCollection → Sink"**；
> 记住 **P = parallel（可跨机器分布）** 且 **PCollection 不可变**这两条，图就理解了。

### Dataproc（p75）

> [!tip] 定位
> **问题背景**：如果你在**本地 Hadoop 和 Spark 生态**里做分析，你知道那**既昂贵又耗时**，还需要**大量手工管理**。
> **Dataproc = 全托管的 Apache Spark 和 Apache Hadoop 服务**。
> **何时选用**：已有 Hadoop/Spark/Hive/Pig/Flink 作业，想**不改代码**搬上云。

#### Dataproc Features（p75）

| 特性 | 要点 |
|---|---|
| **快** | **Dataproc 集群平均 90 秒或更短**即可启动、扩缩和关闭 → 相比传统集群管理活动，**简单、快速、成本高效**地获得洞察 |
| **省成本** | 比本地数据湖**成本效益高得多**，因为它**拿走了集群创建和管理职责**，团队可以更专注于**用数据**而非操心基础设施 |
| **抢占式实例** | 集群可包含**按需的、临时的（ephemeral）preemptible 实例**，**计算价格更低**，省钱 |
| **开源生态** | 支持熟悉的工具：**Hadoop、Spark、Hive、Presto、Flink** |
| **GCP 集成** | 与 **BigQuery、Bigtable、Cloud Storage** 紧密集成 |
| **Hadoop Secure Mode（Kerberos）** | 创建集群时可启用，**通过用户认证、隔离和加密在 Dataproc 集群内提供多租户** |
| **零学习成本** | **不需要学新工具或 API** → 轻松把既有项目搬进 Dataproc **无需重新开发**；可用 **Notebooks、Looker 或任意 BI 工具**与数据交互 |
| **数据科学集成** | 通过与 **Vertex AI、BigQuery、Dataplex** 的集成赋能数据科学用户 |
| **迁移极简** | 要迁移既有 Hadoop/Spark 作业，你只需：**把数据复制到 Cloud Storage → 把文件路径从 HDFS 改成 Cloud Storage → 就好了！** |

> [!note] 记忆锚点：90 秒
> **Dataproc 集群 90 秒或更短启动**——这是全书反复出现的关键数字（p75 和 p95 各出现一次），用来论证"托管 Hadoop 的经济性"。

#### How Does Dataproc Work?（p75）

**核心设计**：**Dataproc 把存储和计算解耦（disaggregates storage and compute）**，这有助于**管理成本**并**更灵活地扩缩工作负载**。

**示例链路**：外部应用发来待分析的日志 → 你把它们存在**数据存储（Cloud Storage、BigQuery 或 Bigtable）** → 数据**被 Dataproc 消费处理** → 再**存回 Cloud Storage、BigQuery (BQ) 或 Bigtable (BT)**。
也可把数据**在 notebook 中做分析**，并把**日志发到 Cloud Monitoring**。

**成本优化（因存储分离而可能）**：

- 对**长生命周期集群**，你可以**一个作业一个集群**；
- 但为省钱，可用 **ephemeral 集群**，**按 label 分组和挑选**；
- 也可**使用合适数量的内存、CPU 和磁盘空间**来适配应用需求。

#### Migrating HDFS Data from On-Premises to Google Cloud（p75-p76）

**原则**：**计划增量迁移**，以便**留出时间在迁移每一批数据之后迁移作业、做实验和测试**。

**两种迁移模型**：

| 模型 | 机制 | 评价 |
|---|---|---|
| **Push 推** | **最简单**：**本地的源集群**在**其数据节点上运行 distcp 作业**，**把文件直接推到 Cloud Storage** | 简单 |
| **Pull 拉** | **更复杂，但有一些优势**：**一个 ephemeral Dataproc 集群**在**其数据节点上运行 distcp 作业**，**从本地源集群拉取文件**，**复制到 Cloud Storage** | 复杂但有优势 |

#### 四种常见 Hadoop 迁移场景的决策（p76-p77）

> [!note] 核心考点：Hadoop 生态迁移的四种场景对照（**必背表**）

| 场景 | 选什么 | 判断依据 |
|---|---|---|
| **① 迁移 NoSQL 工作负载** | 若用 HBase，**先检查是否需要 co-processors 或用 Phoenix 跑 SQL**：<br>**需要 → Dataproc**；<br>**不需要 → Bigtable**（托管的宽列 NoSQL 数据库） | 是否需要 HBase 的高级特性 |
| **② 处理流式数据** | 用 **Apache Beam → Dataflow**（因为 Dataflow 基于 Apache Beam SDK）；<br>用 **Spark 或 Kafka → Dataproc**（因为 Dataproc 管理所有 Spark 和 Hadoop 工作负载） | 看你用的是哪个框架 |
| **③ 交互式数据分析 / 即席查询** | 在 **Spark 中用交互式 notebook** → **Dataproc + Vertex AI 的托管 Jupyter notebooks 或 Zeppelin**；<br>用 **SQL 在 Hive 或 Presto 中**做分析且想保持原样 → **Dataproc 也完美**；<br>**但若你想要托管方案** → **BigQuery**（全托管数据分析与仓储方案） | 要不要"完全托管" |
| **④ ETL 或批处理**（用 **mapreduce、pig、spark 或 hive**） | **Dataproc**；<br>同理，若用工作流编排工具 **Apache Airflow 或 Oozie** 且想保持作业原样 → **Dataproc 完美**；<br>**但若你想选托管方案** → **Cloud Composer**（托管的 Apache Airflow 服务） | 同上 |

> [!warning] 易错点：每种场景都有"自建/沿用"与"托管"两条路
> 这张表的内在逻辑是：**沿用原技术栈 → Dataproc**；**愿意换成托管方案 → BigQuery / Dataflow / Cloud Composer**。
> 题目常问"我想继续用 Hive/Presto/Airflow 怎么办" → 答案都是 **Dataproc / Dataproc**；问"我想完全托管" → **BigQuery / Cloud Composer**。

### Dataprep 数据准备（p79）

> [!tip] 定位
> **问题背景**（原文列了一串数据从业者的灵魂拷问）：Where is the data? How do I access it? What's in the data? Can I trust the data? How can I turn it into a format that I can use? How do I combine it with other sets of data? How do I automate all this process?
> **Dataprep by Trifacta = serverless、原生的 GCP 数据准备方案**，属于更广泛的 **Google Cloud Smart Analytics** 产品组合。
> **解决什么问题**：让**数据分析师、业务分析师、数据工程师和数据科学家**能够**可视化地探索、清洗和准备大数据**。
> **何时选用**：**不想写代码**的业务/数据分析师做数据清洗。

#### What Is Data Preparation?（p79）

- **Data preparation（数据准备）**，又称 **data wrangling（数据整理）**，是一种**自助式活动**：**访问、评估并转换**分散的、原始的、脏乱的数据，使其成为**干净且一致的视图**，以满足分析和数据科学需求。
- **准备数据很关键但耗时**：**数据团队花费高达 80% 的时间**把原始数据转换成**高质量、可供分析的输出**。

> [!note] 关键数字：80%
> **数据团队多达 80% 的时间花在把原始数据转成可分析输出上。**
> 这个数字是"为什么要做数据准备工具 / 为什么要自助式工具"的论证基石，值得记住。

**把原始数据加工成"纯净资产（pristine asset）"的五个迭代步骤（**必背**）**：

| 步骤 | 核心问题 | Dataprep 做什么 |
|---|---|---|
| **1. Discover 发现** | 我如何访问数据？数据里有什么？我能信任它吗？ | 帮你**访问多样数据源**并**发现数据特征**，以**快速判断其价值** |
| **2. Structure 结构化** | 数据能以当前格式使用吗？ | **改变数据的形式或 schema** 的动作：**拆分列（splitting columns）、透视行（pivoting rows）、删除字段（deleting fields）**都是结构化操作。Dataprep 会根据**你正在处理的数据**和**你对数据施加的交互类型**，**预测并建议下一个最佳转换** |
| **3. Clean 清洗** | 所有日期都合法吗？分类正确吗？SKU 是否缺失？ | **暴露数据质量问题**（**缺失或不匹配的值**），并**建议适当的转换** |
| **4. Enrich 丰富** | 你要只用这份数据，还是要用**公有或内部仓库中的其他数据集**来增强它？ | 可快速**对数据字典执行 lookup**，或对**分散的数据集执行 join 和 union** |
| **5. Validate 校验** | 你信任自己对数据施加的转换吗？这是准确的结果吗？ | **剖析（profiles）并在整个转换后的数据集上提供数据质量指标**；在这里做**最终检查**，找出**最初未被识别的数据不准确之处** |

> 五步完成后，就可以**把你整理好的输出发布（publish）**，供下游分析流程使用。

#### How Does Dataprep Work?（p79）

- **连接能力**：Dataprep 可连接 **BigQuery、Cloud Storage、Google Sheets**，以及**数百个其他云应用和传统数据库**，以便你转换和清洗任何数据。
- **底层架构（关键）**：**Dataprep 构建在 Dataflow 和 BigQuery 之上**。这意味着你设计的**任何数据转换和清洗规则都能轻松扩展以转换任意大小的数据**——通过把 **Dataprep 的数据转换配方（recipes）翻译成 Dataflow 作业或 BigQuery SQL 语句**。
- **下游**：数据就绪后（在 BigQuery 或 Cloud Storage 中），可用 **Data Studio 或 Looker 分析**，用 **Vertex AI 服务训练 ML 模型**，或用 **Qlik、Tableau** 等其他分析伙伴方案获取洞察。
- **自动化**：Dataprep 作为 GCP 原生服务，可通过 **API 被治理和自动化**，例如由 **Cloud Composer 和 Cloud Functions** 控制。

> [!note] 关键结论：Dataprep 是"配方（recipe）"而非"作业"
> 你在 UI 上做的每一步都被记录成**可复用的 recipe**，底层再编译成 **Dataflow 作业或 BigQuery SQL**。
> 这解释了为什么 Dataprep 能"**小数据上试、大数据上跑**"——**同一份配方，执行引擎换掉了**。

### BigQuery 企业数据仓库（p81）

> [!tip] 定位（**五星服务，全书最重要**）
> **BigQuery = Google Cloud 的企业数据仓库**，帮助企业**轻松运行大规模分析**并**快速解锁可行动的洞察**。
> **关键性质**：**全托管** —— Google 负责基础设施，**你只需专注于分析数据，直到 PB 级**。
> **接入方式**：**批量上传**或**直接流式传输**以解锁实时洞察。
> **接口**：支持 **SQL**（若你用过 **ANSI 兼容的关系型数据库**会很熟悉）。

#### BigQuery Unique Features（p81）

| 特性 | 要点 |
|---|---|
| **BI Engine** | **快速的内存分析服务**，实现**亚秒级查询响应时间**且**高并发**。与 **Google Data Studio 和 Looker 集成**做查询结果可视化，并支持与**其他流行的 BI 工具**集成 |
| **BigQuery ML** | **为数百万数据分析师解锁机器学习**。让数据分析师或数据科学家**直接在 BigQuery 内用简单的 SQL 构建并投产 ML 模型** |
| **BigQuery Omni** | **灵活的多云分析方案**，由 **Anthos 驱动**，让你**经济高效地跨 Google Cloud、AWS 和 Azure 访问并安全分析数据**，**无需离开 BigQuery UI**。用**标准 SQL 和相同的 BigQuery API**，打破数据孤岛，从**单一窗格**获得关键业务洞察 |
| **Data QnA** | 为业务用户**在 BigQuery 数据以及来自 Cloud Storage、Bigtable、Cloud SQL 或 Google Drive 的联邦数据**上提供**自助分析**。它**使用 Dialogflow**，允许用户在**输入问题时用自动建议的实体**来组织**自由文本的分析性问题** |
| **Connected Sheets** | **Sheets 与 BigQuery 的原生集成**，让**已经很熟悉电子表格工具的所有业务干系人**能**随时获取自己的最新洞察** |
| **Geospatial data 地理空间数据** | 提供**精确的地理空间分析**，支持 **geography 数据类型**，覆盖 **GeoJSON 和 WKT 格式**；使用**熟悉的 SQL** 支持核心 GIS 函数 —— **测量、变换、构造函数等** |

#### How Does It Work?（p81）

- 你**把自己的数据摄取进 BigQuery**，或使用**公共数据集（public datasets）**中的数据。
- **存储和计算是解耦的（decoupled），可按需独立扩缩** → 带来**极大的灵活性和成本掌控**，因为**你不需要让昂贵的计算资源一直开着**。
- **这与传统的基于节点的云数据仓库方案或本地系统非常不同**。
- **备份和恢复自动执行**，你不必操心。

**数据接入方式**：

- **批量**摄取；
- 从 **Web、IoT 或移动设备**经 **Pub/Sub** 流式传输实时数据；
- 用 **Data Transfer Service** 从**其他云、本地系统或第三方服务**摄取；
- 支持 **ODBC 和 JDBC 驱动**连接既有工具和基础设施。

**三种交互方式**：**Cloud Console 的 UI**、**BigQuery 命令行工具**、或**使用多种语言客户端库的 API**。（可用来**加载数据、跑查询、甚至创建 ML 模型**）

**可视化**：BigQuery 与 **Looker** 以及**伙伴生态中若干其他 BI 工具**集成。

#### BigQuery Storage Internals 存储内部机制（p82）

- BigQuery 提供**全托管存储** —— **你不必供给服务器**；**容量自动调整**，**你只为使用量付费**。
- 因为 BigQuery 为**大规模数据分析**而设计，数据**以列式格式（columnar format）存储**。

> [!note] 核心考点：行式 vs 列式（**必背对比**）

| 维度 | 行式存储（row-by-row / record-oriented） | **列式存储（columnar，BigQuery）** |
|---|---|---|
| 代表 | **传统关系型数据库，如 Postgres 和 MySQL** | **BigQuery** |
| 机制 | 数据**按行逐行存储** | **每一列存储在独立的文件块（separate file block）**中 |
| 适合 | **事务性更新和 OLTP** 场景 —— 因为**只需要打开单行就能读或写数据** | **OLAP** 场景 |
| 聚合代价 | 若要**对整列做 sum 这类聚合**，**必须把整张表读进内存** | 做聚合时**只需读取你要聚合的那一列** |

> [!warning] 易错点
> **"只需打开单行"是行式的优势**（OLTP）；**"只需读一列"是列式的优势**（OLAP）。
> 别背反：行式为的是**单行读写快**，列式为的是**整列聚合快**。

#### Dremel: BigQuery's query engine 查询引擎（p82）

| 机制 | 要点 |
|---|---|
| **架构** | **Dremel 由一组 worker 组成**。每个 worker **独立且并行地执行任务的一部分** |
| **Shuffle tier** | BigQuery 使用**分布式内存 shuffle 层**来存储**执行各阶段 worker 产出的中间数据**。shuffle 利用了 Google 的一些技术，如**非常快的 petabit 网络技术**，以及**尽可能使用 RAM**。**每一条被 shuffle 的行在被生产者创建后即可被 worker 消费** |
| **流水线执行** | 这使得**以流水线方式执行分布式操作**成为可能 |
| **容错** | 若**某个 worker 已部分写出输出然后终止**（例如底层硬件遭遇**电源事件**），**该工作单元可以简单地重新排队并发送给另一个 worker** —— **单个 worker 在某阶段失败并不意味着所有 worker 都要重跑** |
| **结果落盘** | 查询完成时，**结果被写到持久化存储并返回给用户**。这也使得**下次执行该查询时可以提供缓存结果** |

> [!note] 关键结论：Dremel 的两个"反直觉"设计
> 1. **Shuffle 走内存 + petabit 网络**，而不是落盘 → 这是 BigQuery 能做到交互式查询速度的物理基础。
> 2. **故障粒度是"工作单元"而非"整个查询"** → 个别 worker 挂了只重排队那一部分，**不是全查询重跑**。
> 3. 结果落盘 → **重复查询可命中缓存**（这也是 BigQuery 成本控制的一个隐藏福利）。

#### Security（p83）

BigQuery 提供**规模化的数据保护内建能力**，提供安全与治理工具以高效治理数据、在组织内民主化洞察：

- 用户可分配 **dataset 级和 project 级权限**来帮助治理数据访问；**安全的数据共享**确保你能**在信任中协作和运营业务**；
- 数据**在传输中和静态时自动加密**；
- **Cloud DLP** 帮你**发现和分类敏感数据资产**；
- **Cloud IAM** 提供访问控制和安全策略的可见性；
- **Data Catalog** 帮你发现和管理数据。

#### Cost（p83）

- **BigQuery sandbox** 让你**零成本探索 BigQuery 能力**并确认它是否满足需求。
- **你为存储、查询数据和流式插入付费**；**加载和导出数据免费**。
- **存储成本**基于**存储的数据量**，并有**两种费率**，取决于**数据变更的频繁程度**。

**查询成本两种模式**：

| 模式 | 说明 |
|---|---|
| **On-demand 按需** | **按查询处理的数据量计费** |
| **Flat-rate 固定费率** | 若你**想购买专用资源** |

**三种成本策略（原文列举）**：

- **从 pay-as-you-go 起步，再转向 flat-rate**；
- **从 flat-rate 起步，了解用量后，对额外工作负载转向 pay-as-you-go 模型**；
- 使用 **data warehouse bundles** 以获得**固定的月度成本**。

> [!warning] 易错点："加载和导出免费" ≠ "一切都免费"
> 原文明确：**Loading and exporting data are free of charge**，但你**为 storage、query、streaming inserts 付费**。
> 常见误判是以为"导出免费所以跨区域导出不花钱"——**导出本身免费，但存储和网络出口（egress）仍有成本**。

### Data Fusion 数据集成（p85）

> [!tip] 定位
> **问题背景**：数据分析的一大挑战是**数据到处都是、格式各异** → 你常常要先完成**大量集成活动**才能开始从数据中获得洞察。
> **Data Fusion = 企业级数据集成活动的"一站式商店（one-stop shop）"**，包括**摄取、ETL、ELT 和流式**，并带**针对 SLA 和成本优化的执行引擎**。
> **关键性质**：GCP **云原生、全托管、可扩展的企业数据集成平台**；由**开源 CDAP** 驱动 → **流水线可跨 GCP、混合云或多云环境移植**。
> **面向角色**：让 **ETL 开发者、数据分析师和数据工程师**的日子更好过。
> **部署形态**：可在 **ephemeral 或专用 Dataproc 集群上用 Spark 执行数据流水线**。

#### Data Integration Capabilities 六类能力（p85）

**① Data Integration 数据集成**：

- 支持**超过 200 个连接器（connectors）和格式**，让你**提取和整理数据**；
- 可在**可视化环境**中开发数据流水线以提升生产力；
- 提供**广泛的 REST API** 来**设计、自动化、编排和管理数据流水线生命周期**；
- 支持**所有数据投递模式**：**batch、streaming 或 real-time**；
- 提供**运营洞察**以监控数据集成过程、**管理 SLA** 并帮助优化集成作业；
- 提供**用 Vertex AI 解析和丰富非结构化数据**的能力 —— 例如**把音频文件转成文本、从图像和文档中提取特征**等。

**② Unified Wrangling and Pipeline 统一整理与流水线**：

- 通过高级**数据一致性**特性建立**业务决策的信心**；
- 通过提供**结构化的方式来指定转换、数据质量检查和预定义指令**，**最小化出错风险**；
- 数据格式会随时间变化 → Data Fusion 帮你**应对数据漂移（data drift）**，具备**识别变化并自定义错误处理**的能力。

**③ Metadata and Modeling 元数据与建模**：

- 可为数据集和流水线**收集技术、业务和运营元数据**，并通过**搜索轻松发现元数据**；
- 提供**端到端数据视图**，帮你理解数据模型，并**剖析数据、数据流和数据集之间的关系**；
- 支持**目录之间的元数据交换**，以及**通过 REST API 与终端用户工作台集成**；
- **Data lineage（数据血缘）** 特性让你**理解数据的流向**以及**它是如何为业务决策做准备的**。

**④ Open, Hybrid, and Multicloud**：

- Data Fusion 是云原生的，由 **CDAP**（**100% 开源的框架**，用于构建本地和云数据分析应用）驱动 → 你**可以在不同环境部署和执行集成流水线而无需任何改动**，以适应业务需求。

**⑤ Data Protection 数据保护**：

| 措施 | 说明 |
|---|---|
| **Private IP** | 提供对**本地数据**的安全访问 |
| **加密** | **默认静态加密**，或用 **CMEK** 在**所有支持的存储系统中跨用户数据**进行控制 |
| **防数据泄露** | 通过 **VPC Service Controls**（**平台资源周围的安全边界**）提供数据泄露防护 |
| **密钥管理** | 可把**敏感密码、URL 和 JDBC 连接串存在 Cloud KMS**，并**与外部 KMS 系统集成** |
| **DLP 集成** | 与 **Cloud DLP** 集成，对**传输中的数据**做**掩码（mask）、脱敏（redact）和加密** |

> [!note] 记忆锚点：200+ 连接器
> **Data Fusion 支持 200 多个连接器和格式** —— 这是它与 Dataflow（写代码，Beam SDK）最大的分工差异：**Data Fusion 面向"不想写代码的集成开发者"，Dataflow 面向"写 Beam 代码的工程师"**。

### Data Catalog 元数据管理（p87）

> [!tip] 定位
> **问题背景**：人们**难以找到分析内容**；**越难找，业务计划失败的可能性越高**。由于**企业孤岛（enterprise silos）**，团队找不到需要的资产，于是**创建本地化的语义**，导致**难以与组织其他部分集成**，并**削弱对数据质量的信任**。
> **Data Catalog = 全托管、可扩展的元数据管理服务**，让你能**在一处快速发现、理解和管理所有数据**；让数据**可被发现**并**为技术和业务用户民主化数据与洞察**，培养**数据驱动决策的文化**。

**Data Catalog 提供（p87）**：

| 能力 | 要点 |
|---|---|
| **统一视图** | **你在 GCP 和外部系统中所有数据资产的统一视图** |
| **搜索** | **简单易用的搜索界面**，使用**与 Gmail 相同的搜索技术**快速发现数据资产 |
| **元数据捕获** | **灵活而强大的系统**，以**结构化格式**捕获**技术元数据（自动）**和**业务元数据（tags）** |
| **Schematized tags 结构化标签** | 提供**丰富且有组织的业务元数据**。**标签结构帮助你定义标签与其包含的所有 key-value 对之间的隐式关系**，从而**一眼获得结构化的全部相关信息** —— 否则你需要**查找多个标签并破译它们之间的关系** |
| **标签 UI** | 用于**无缝创建和应用业务元数据标签**的界面 |
| **Full API access** | 用于**写入、读取和搜索元数据**，以及**批量上传**和**与其他系统集成** |

#### How Does Data Catalog Work?（p87）

Data Catalog 提供**跨所有 project、系统和 region 的统一搜索**，做法如下：

1. **自动同步技术元数据** —— 从 **Cloud Storage、Pub/Sub、BigQuery 和其他 GCP 源**；
2. 提供**开源连接器**，从**外部数据源**引入元数据；
3. **通过与 DLP 集成自动标记 PII（个人身份信息）数据**。

#### Data Catalog Architecture（p87）

| 组件 | 说明 |
|---|---|
| **Syncers 同步器** | **实时和批量同步器**自动摄取你的技术元数据 |
| **Metadata store 元数据存储** | **Spanner**（全球分布式、强一致的数据库）**存储你所有的元数据** |
| **Search Index 搜索索引** | **Google Search Index** —— 内置 **ACL 检查**用于数据发现，使用**支撑 Gmail 和 Google Drive 的同一技术** |

> [!note] 关键结论：Data Catalog 自己就用 Spanner 存元数据
> 这是本书里少见的"Google 自家服务互相支撑"的明示案例：**Data Catalog 的元数据存储 = Cloud Spanner**。
> 理由是元数据需要**全球分布式 + 强一致**，正好是 Spanner 的定位（见第 3 章 p51）。**复习时把这两节串起来。**

#### Data Governance 数据治理（p87）

- Data Catalog 通过 **Cloud IAM** 和 **Cloud DLP** 集成，帮助**执行数据安全策略并维持合规**，确保**只有合适的人能访问合适的数据**、**敏感数据得到保护**。
- **关键机制**：在**搜索、发现或展示 GCP 资源之前**，Data Catalog 会**检查用户是否被授予了带有元数据读权限的 IAM 角色**——该权限由 **BigQuery、Pub/Sub、Dataproc Metastore 或其他源系统**所要求。

> [!warning] 易错点：能"搜到"不等于能"读到"
> Data Catalog **在展示前先检查源系统的 IAM 权限** → **你搜不到你无权访问的东西**。
> 这是"元数据服务必须尊重源系统权限"的实现方式，避免了元数据本身成为泄露途径。

### Cloud Composer 工作流编排（p89）

> [!tip] 定位
> **问题背景**：构建数据流水线时，你需要**管理和监控流水线中的工作流**，并常常需要**自动化它们周期性运行**。
> **Cloud Composer = 基于 Apache Airflow 构建的全托管工作流编排服务**，帮你**编写、调度和监控跨混合云和多云环境的流水线**。
> **相比自己管理本地 Airflow 实例的好处**：获得 **Airflow 的全部优点**，而**没有安装、管理、打补丁和备份的开销**（Google Cloud 承担这些技术复杂性）；**企业级就绪**，提供**大量安全特性**；**最新版本支持 autoscaling**，为**突发性执行模式（bursty execution patterns）**的工作流提供**成本效率和额外可靠性**。

#### How Does Cloud Composer Work?（p89）

**核心概念**：

- 在数据分析中，一个 **workflow（工作流）**代表用于**摄取、转换、分析或利用数据**的**一系列任务**。
- 在 Airflow 中，工作流使用 **DAG（directed acyclic graphs，有向无环图）**创建。
- **DAG = 你想要调度和运行的任务集合**，其组织方式**反映它们的关系和依赖**。
- **DAG 在 Python 脚本中创建**，用代码定义 **DAG 结构（任务及其依赖）**。
- **DAG 的目的**：确保**每个任务在正确的时间、以正确的顺序、并带有正确的异常处理被执行**。
- **DAG 中的每个任务几乎可以代表任何事** —— 例如：一个任务做**数据摄取**，另一个**发邮件**，还有一个**跑流水线**。

#### How to Run Workflows in Cloud Composer（p89）

- 创建 **Cloud Composer environment** 后，你可以运行业务所需的任何工作流。
- **Composer 服务基于分布式架构，运行在 GKE 和其他 GCP 服务之上**。
- **触发方式**：可**在特定时间调度**一个工作负载；也可**在特定条件满足时启动**工作流，例如**当一个对象被保存到存储 bucket 时**。
- **集成**：Cloud Composer **内建集成几乎所有 GCP 产品**，包括 **BigQuery 和 Dataproc**；也支持（通过**厂商提供的 provider packages**）与**本地或其他云上运行的应用**集成。

#### Cloud Composer Security Features（p89）

| 特性 | 要点 |
|---|---|
| **Private IP** | 使用 Private IP 意味着 **Cloud Composer 中的计算节点不可公开访问**，因此**受保护于公共 Internet**。**开发者可以访问 Internet，但计算节点不能从公共 Internet 被访问** |
| **Private IP + Web Server ACLs** | **Airflow 的用户界面受认证保护**，只有**经过认证的客户**能访问特定的 Airflow UI。为增加网络级安全，可在 Private IP 之外**使用 web server 访问控制**，通过**白名单一组 IP 地址**来限制来自外部世界的访问 |
| **VPC Native Mode** | 与其他特性配合，帮助**把对 Composer 组件的访问限制在同一 VPC 网络内**，保持组件受保护 |
| **VPC Service Controls** | 通过让你**配置网络服务边界**提升安全性，**阻止来自外部世界的访问，也阻止对外部世界的访问** |
| **CMEK** | 启用 CMEK 让你**提供自己的加密密钥**来加密/解密环境数据 |
| **Restricting Identities By Domain** | 让你把**可以访问 Cloud Composer 环境的身份集合限制在特定域名**（如 `@yourcompany.com`） |
| **Integration with Secrets Manager** | 可用与 **Secrets Manager 的内建集成**来保护 **DAG 用于对外部系统做认证所用的密钥和密码** |

> [!note] 记忆锚点
> Cloud Composer 的七项安全特性可以归成三类：**网络隔离**（Private IP / VPC Native / VPC SC）、**身份与访问**（Web Server ACL / 域名限制）、**密钥与加密**（CMEK / Secrets Manager）。

### Datastream 变更数据捕获（p91）

> [!tip] 定位
> **问题背景**：数据量持续增长，许多公司发现**难以有效使用数据并获得洞察**；这些组织常被**笨重且难以维护的数据架构**所拖累。一种应对方式是 **change streaming（变更流）**：**数据变更发生时从源（通常是数据库）移动到目标**。由 **CDC（change data capture，变更数据捕获）**驱动，change streaming 已成为**关键的数据架构构建块**。
> **Datastream = serverless 的变更数据捕获与复制服务**（书中标明是"Google Cloud recently announced"的新服务）。
> **何时选用**：把关系型库的变更**实时同步**到 BigQuery / Cloud Storage / Spanner / Pub/Sub，做**分析、数据库复制、云迁移、事件驱动架构**。

**三大关键能力（p91）**：

| 能力 | 要点 |
|---|---|
| **以最小延迟跨组织复制和同步数据** | 可**跨异构数据库和应用可靠地同步数据**，**低延迟**，且**对源性能影响最小**。解锁数据流在**分析、数据库复制、云迁移、跨混合环境的事件驱动架构**中的威力 |
| **用 serverless 架构无缝扩缩** | **serverless 且易用**，随数据量变化**无缝扩缩**。让你专注于**从数据中获取最新洞察并响应高优先级问题**，而不是**管理基础设施、性能调优或资源供给** |
| **与 GCP 数据集成套件集成** | Datastream **利用 Dataflow 模板**把数据加载到 **BigQuery、Cloud Spanner 和 Cloud SQL**；也为 **Cloud Data Fusion 的 CDC Replicator 连接器**提供动力，使数据流水线比以往更容易 |

#### How Does It Work?（p91）

**四步**：

1. **创建一个 source connection profile（源连接配置）**；
2. **创建一个 destination connection profile（目标连接配置）**；
3. 用源和目标连接配置**创建一个 stream（流）**，并**定义要从源拉取的对象**；
4. **校验并启动 stream**。

> 启动后，**stream 持续地从源向目标流式传输数据**。你可以**暂停然后恢复** stream。

#### Connectivity Options（p91）

要用 Datastream 创建从源数据库到目标的 stream，**你必须与源数据库建立连通性**。Datastream 支持三种连通方式：

1. **IP allow list（IP 允许列表）**
2. **Forward SSH tunnel（正向 SSH 隧道）**
3. **VPC peering（VPC 对等）**

**Private connectivity（私有连接）**：通过 **VPC peering 连接**，使 Datastream 能**通过私有网络与数据源通信**（**在 GCP 内部**，或与**经 Cloud VPN 或 Cloud Interconnect 连接的外部源**）。

> [!note] 对比记忆：Datastream 的三种连通方式 vs DMS 的三种
> - **Datastream（p91）**：**IP allow list / forward SSH tunnel / VPC peering**
> - **Database Migration Service（p49）**：**allow-list 一个 IP / 反向 SSH 隧道（reverse SSH tunnel）经云上 VM / VPC peering**
> **差异在 SSH 隧道方向：DMS 是 reverse（反向），Datastream 是 forward（正向）。** 这个细节很容易记混。

#### Datastream Use Cases（p91）

Datastream 从 **Oracle、MySQL 和其他源**捕获变更流，投递到 **Cloud Storage、Pub/Sub、BigQuery、Spanner** 等目标。

| 用例 | 做法 |
|---|---|
| **Analytics 分析** | 用 **Datastream + 预构建的 Dataflow 模板**，以**全托管方式**在 **BigQuery** 中创建**最新的复制表** |
| **Database replication 数据库复制** | 用 Datastream + **预构建 Dataflow 模板**，**持续复制和同步**数据库数据到 **Cloud SQL for PostgreSQL 或 Cloud Spanner**，支撑**低停机时间的数据库迁移或混合云配置** |
| **Event-driven architectures 事件驱动架构** | 用 Datastream 把**来自多个源的变更摄取到对象存储（如 Cloud Storage）**，或（**未来**）**Pub/Sub 或 Apache Kafka 这类消息服务** |
| **Real-time data pipeline 实时流水线** | 用 Datastream 从**遗留关系型数据存储（Oracle、MySQL）**持续流式传输数据到 **MongoDB** |

### Looker BI 平台（p93）

> [!tip] 定位
> **问题背景**：多数公司的数据**散落在各个应用中形成孤岛**。孤岛中的数据**很快变陈旧**——因为你得**从多个应用把数据凑到一起**，而**等你开始分析时数据往往已经变了**。此外，数据孤岛还**难以保证数据治理**（易访问、可信、安全），也**难以获得数据的整体视图和新鲜洞察**。应对之道通常是**把数据集中到现代数据存储**（数据库、数据仓库或数据湖）中，以实现**快速查询**并**跨数据集优化性能与成本**。
> **Looker**：为了让你在**现代数据仓库（如 BigQuery）**上的投资发挥最大价值，你需要**现代 BI 与分析方案** → Looker 应运而生。
> **差异化三要素**：**in-database architecture（库内架构）+ semantic modeling layer（语义建模层）+ cloud-native（云原生）**。

#### In-Database Architecture 库内架构（p93）

- Looker 是 **100% 云原生应用**，利用**现代 EDW（企业数据仓库）平台**的能力。
- **Looker 位于你选择的数据库之上**，并利用其**独特功能**，例如在 BigQuery 中**创建嵌套表（nested tables）**，甚至**创建物化视图（materialized views）**。
- **为什么快**：**计算能力直接来自你的数据仓库** → 在**海量数据集上提供快速查询时间**。
- **还能获得独特功能**：**地理空间分析（GIS）**和**用户定义函数（UDFs）**。
- **新鲜度**：你在 Looker 中看到的信息**和你在数据仓库中看到的一样新鲜** → **业务用户总是在基于最新信息做决策，而不是基于陈旧的抽取结果**。
- **多云**：Looker 的多云平台**支持超过 50 种不同的 SQL 版本**，让你**保持托管数据方式的选择和灵活性**。

#### Semantic Modeling Layer 语义建模层（p93）

- 数据团队可以用 **LookML**（Looker 的建模语言）构建**统一的语义层** → 让你**对指标（metrics）和 KPI 有唯一定义**，在**整个组织内共享**，且**对每一个使用数据的人都易于访问**。
- **LookML 与 Git 集成**：让分析师**轻松协作定义指标**并提供**完整的版本控制**。
- **结果保持一致**，**关键干系人对数据的信任增长**。
- **细粒度权限**：你**控制谁访问什么数据、如何访问**，**精细到行级或列级**。
- **赋能业务用户**：有了 LookML，**终端用户可以在你授权他们访问的数据集上创建自己的查询，而无需懂 SQL**。这让业务干系人**实时获得紧迫问题的答案**，并**解放数据团队**去专注于**驱动业务价值和创新**。

> [!note] 关键结论：LookML 解决的是"指标口径不一致"
> **语义层 = 指标的单一事实来源（single source of truth）**。
> 没有它：不同团队各自定义 "DAU"、"GMV"，报表对不上。有了 LookML：**一处定义、全局复用、Git 版本控制**。

#### Cloud Native（p93）

- 作为云原生技术，Looker 拥有**丰富、可扩展的 API**，让你**把数据送到干系人所在的地方**（如**邮件或移动端**），使他们**能对所见内容立即采取行动**。
- 通过 **Looker 的 API 和 embed 能力**，组织可**构建强健的数据应用**，用**有限的工程投入**开辟**额外收入来源**。
- 使用 **Looker actions**，业务用户可**自动化运营工作流**，从而**节省时间并确保数据被用于做出有意义的决策**。

**三种"数据体验"（data experiences）**：

1. 现代 BI 与分析 —— **报表与仪表盘**；
2. **把洞察集成进用户的工作流**；
3. **用自动化创建数据驱动的工作流**，以及**创建由数据驱动的全新应用**。

### 流水线总览：每步该用什么工具（p95-p96）

> [!abstract] 本章结论章：五步流水线 × GCP 工具映射（**必背**）

#### Capture 采集（p95）

**Real-time data ingestion 实时摄取**：

- 用 **Pub/Sub** 消息服务从应用**流式传输实时数据**：你配置数据源**把事件消息推送进 Pub/Sub**，再由**订阅者取走消息并采取适当动作**；
- 若有 **IoT 设备**，可用 **Cloud IoT Core** 流式传输实时数据（**支持 MQTT 协议**）；也可**把 IoT 数据作为事件发到 Pub/Sub** 做进一步处理。

**Batch data ingestion 批量摄取**：

- 有多种数据迁移工具可用于**从本地或从一个云迁到另一个云**：用 **storage transfer services** 从其他云或本地传输数据，用 **transfer appliances** 从**低带宽或无 Internet 的位置**传输大量数据；
- 要从**第三方 SaaS 服务**摄取数据，可用 **BigQuery data transfer service 和 API** 把数据存进 **BigQuery**。可加载来自 **YouTube、Google Ads、Amazon S3、Teradata、RedShift** 等应用的数据（详见第 2 章 p37）。

#### Process 处理（p95）

三个主要工具：

| 工具 | 要点 |
|---|---|
| **Dataproc** | **托管的 Hadoop 服务**。你自己搭 Hadoop 生态**可能要几小时甚至几天**；**Dataproc 能在 90 秒内拉起一个集群**，让你快速开始分析 |
| **Dataprep** | **智能图形界面工具**，帮数据分析师**快速处理数据而无需写任何代码** |
| **Dataflow** | 用于**流式和批数据**的**无服务器数据处理服务**。基于 **Apache Beam 开源 SDK**，让你的**流水线可移植**。该服务**把存储与计算分离**，从而**无缝扩缩** |

#### Store 存储（p95）

| 工具 | 要点 |
|---|---|
| **Cloud Storage** | **对象存储**，用于图片、视频、文件及其他结构化和非结构化数据。带**多个类别**，取决于**访问频率和用例**：<br>**Standard** = 高频访问；<br>**Nearline** = 更低成本，**至少 30 天**；<br>**Coldline** = 非常低成本，**至少 90 天**；<br>**Archive** = 最低成本，用于**合规归档** |
| **BigQuery** | **无服务器数据仓库**，**无缝扩展到 PB 级**而**无需管理或维护任何服务器**。可用 **SQL** 存储和查询数据；可**与团队其他人轻松共享数据和查询**；还**内置数百个免费公共数据集**供分析使用；并提供**到其他服务的内建连接器**，便于数据**轻松摄取进来进行可视化或进一步处理/分析** |

> [!note] 关键结论：这里第一次给出存储类别的"天数"定义
> p95 补充了 p35 只给"频率"没给天数的部分：**Nearline ≥ 30 天、Coldline ≥ 90 天、Archive = 合规归档**。
> 与 p35 的"月/季度/年"表述**互相印证**（30 天≈月，90 天≈季度），**两处一起记更牢**。

#### Analyze 分析（p96）

- 若用 **BigQuery** 存数据，可**直接在 BigQuery 中用 SQL 分析**；
- 若用 **Cloud Storage** 存，可**轻松把数据移进 BigQuery** 做分析；
- BigQuery 还通过 **BigQuery ML** 提供机器学习特性，让你**在 BigQuery UI 中用 SQL 创建模型并做预测**。

#### Use 使用（p96）

**Machine learning（ML）**：

- 可按需使用 **TensorFlow 框架**和 **Vertex AI**。
- **TensorFlow = 端到端开源 ML 平台**，含工具、库和社区资源。
- **Vertex AI** 让开发者、数据科学家和数据工程师**简化 ML 工作流**；包含**ML 生命周期每个阶段的工具**，从 **preparation（准备）→ build（构建）→ validation（验证）→ deployment（部署）**。

**Data visualization（数据可视化）**：

- 有很多不同的可视化工具，**多数都有到 BigQuery 的连接器**，便于在你选择的工具里轻松制图。GCP 提供几个可能有用的：
  - **Data Studio**：**免费**，不只连 BigQuery，还**连许多其他服务**便于可视化；
  - 若你用过 Google Drive，**共享图表和仪表盘就跟它一样——极其简单**；
  - **Looker**：面向**企业**的 BI、数据应用和嵌入式分析平台。

#### Services Spanning the Pipeline 横跨流水线的服务（p96）

| 服务 | 定位 |
|---|---|
| **Data Fusion** | 数据集成平台，由开源 **CDAP** 驱动，使**流水线可跨混合云和多云移植** |
| **Data Catalog** | **托管的元数据管理服务**，帮你**在一处快速发现、理解和管理所有数据** |
| **Composer** | 基于 **Apache Airflow** 的**托管工作流编排服务**，让你**编写、调度和监控数据流水线** |
| **Datastream** | 从 **Oracle、MySQL 和其他源**捕获变更数据流，投递到 **Cloud Storage、Pub/Sub、BigQuery、Spanner** 等，支撑**分析、数据库复制、事件驱动架构**等用例 |

> [!question] 第 4 章自测
> 1. 数据分析流水线的 5 步各自做什么？data lake 和 data warehouse 的定义区别？
> 2. 贯穿所有阶段的 3 类因素是什么？
> 3. ETL 一定是"加载到存储"吗？还可以怎么结束？
> 4. Pub/Sub 与 Pub/Sub Lite 的 5 点差异？Lite 便宜多少？
> 5. Pub/Sub 消息流转的 6 步？Filtering 对不匹配消息做什么处理？
> 6. Pub/Sub 的 5 个特性（全局路由/顺序投递/死信/seek-replay/过滤）？
> 7. Cloud IoT Core 的两大组件？MQTT 和 HTTP 两个协议桥提供什么？
> 8. 完整 IoT 链路（设备 → … → Looker/Vertex AI）能否复述？
> 9. Dataflow 三步（PCollection / transform / sink）？P 代表什么？PCollection 可变吗？
> 10. Streaming Engine 做了什么分离？带来什么收益？
> 11. Dataflow 创建作业的 3 种选项？Templates / SQL / Vertex AI notebooks 各自特点？
> 12. Dataproc 集群启动时间？迁移 Hadoop/Spark 作业只要做哪两件事？
> 13. HDFS 迁移的 push 与 pull 模型区别？
> 14. 四种 Hadoop 迁移场景的决策表？
> 15. 数据准备的 5 个迭代步骤？数据团队花多少时间做数据准备？
> 16. Dataprep 底层构建在哪些服务之上？recipe 被翻译成什么？
> 17. BigQuery 的 6 个独特特性（BI Engine / BQML / Omni / Data QnA / Connected Sheets / Geospatial）？
> 18. 行式 vs 列式存储：各自适合 OLTP 还是 OLAP？为什么？
> 19. Dremel 的 shuffle 层用什么技术？单个 worker 失败会怎样？
> 20. BigQuery 查询成本的两种模式？什么免费、什么收费？
> 21. Data Flow/Fusion：Data Fusion 由什么开源项目驱动？支持多少连接器？
> 22. Data Catalog 的元数据存储用的是哪个数据库？为什么？
> 23. Cloud Composer 的 DAG 用什么语言定义？7 项安全特性分哪三类？
> 24. Datastream 的 4 步流程？3 种连通方式？与 DMS 的 SSH 隧道方向差异？
> 25. Looker 的三个差异化要素？LookML 解决什么问题？

## Chapter 5: Application Development and Modernization 应用开发与现代化（p98）

> [!abstract] 本章主线
> 几乎所有应用都共享相同的基本要素（**compute、storage、database access、networking**），但**在云中开发和部署这些应用的方式**取决于你的具体要求：可以**把现有的本地应用迁移到云**、**部署到混合或多云环境**、或**构建云原生无服务器应用**。
> 多数现代应用受益于**基于微服务的事件驱动架构**——每个微服务**可独立于其他服务开发和部署**，给开发者带来灵活性并**提升开发速度**。
>
> **构建或现代化一个应用需要四件事（p99，必背）**：
> 1. **Service orchestration and choreography**（服务编排与编排式协同）
> 2. **DevOps**（从代码到已部署应用的 CI/CD）
> 3. **Operations**（监控、日志、排障）
> 4. **Security**（保护数据和基础设施）

### Building and Modernizing Cloud Applications（p101）

**开局三问（决定整个工程和所需工具）**：

1. 你要**把现有本地应用迁移到云**，然后再增加功能吗？
2. 你要**部署到混合云还是多云**环境？
3. 你要**构建云原生应用**吗？

| 路径 | 要点 |
|---|---|
| **Migrating an application to the cloud 迁移** | 可**加快部署速度**，同时让你**利用云的优势**、**在此过程中现代化应用**，并**把更多精力放在 day 2 运维**（维护和优化）上 |
| **Hybrid and multicloud applications 混合/多云** | 有时简单迁移不是最佳路径。你可能有应用需要**跨多个云和本地部署**。为支持这类应用，你必须能**跨混合和多云环境一致、轻松且安全地**构建、部署和优化它们 |
| **Cloud-native applications 云原生** | 为在云中运行而构建，**更关注服务和代码而非底层基础设施**。常**基于微服务架构**，典型地**依赖容器做代码打包和部署**。这**加快交付**并支持更好的 DevOps 实践（**开发和运维团队紧密协作**） |

> 云原生应用可部署在**全托管无服务器环境**中，你**快速、安全地开发、部署和扩展应用，扩展时无需管理基础设施** → **缩短上市时间**、**简化开发者体验**。

#### Microservices or Monolith? 微服务还是单体？（p101）

**为什么多数现代需求呼唤微服务架构（5 条，必背）**：

1. **服务是独立的或模块化的**，可**跨多个应用复用**；
2. **没有单点故障**；
3. 你可以**独立发布服务**；
4. **开发团队可以是多样化的**，使用**不同的编程语言**；
5. **DevOps 实践已经成熟**，足以支撑微服务的部署速度。

**单体（Monolithic）应用**：作为**单一单元**构建；**要对系统做任何变更，开发者必须构建并部署服务器端应用的更新版本**。

**迁移单体应用到云的三种方式（必背）**：

| 方式 | 做法 | 评价 |
|---|---|---|
| **Lift and shift 直接搬迁** | 把**整个单体**迁移到云中的**虚拟机或所需硬件**上 | **通常是最快、最简单的迁移方式**，但**不太可能是长期方案** |
| **Move and improve 边搬边改** | **一次迁移一个服务**，在**容器化应用并采用微服务架构**的同时**解耦该服务及其依赖** | **耗时更长**，但**过程中会现代化你的应用**，帮你**收获云的收益** |
| **Refactor 重构** | 采用**无服务器部署** | **收益更多** |

#### What Do Most Microservices Need?（p101）

混合和多云应用通常**部署在容器中**，以便**跨多个环境一致地编排**。但这些微服务需要：

- **彼此通信**；
- 一套**合适的 DevOps 流程**做持续部署；
- 并且**必须被监控和被保护（secured）**。

### Where to Begin? 从哪开始（p103）

> [!tip] 原文立场
> 理解你的起点对规划和执行成功的**应用迁移策略**至关重要。要采取**全面的方法**：不只考虑**技术需求**，还要考虑**业务目标（当下和未来）**、**关键时间线**、以及**你自己的内部能力**。
> **迁移没有放之四海而皆准的方法**，但关键是：**无论你选哪条路，总有办法在其上继续构建，并以增量方式持续享受云的更多优势。**

#### Should You Migrate to Google Cloud?（p103）

**三个自问（必背）**：

1. 我的应用技术栈的组件**是否已经虚拟化，或能否被虚拟化**？
2. 我的应用技术栈**能否在云环境中运行**，同时还能**支持所有许可、安全、隐私和合规要求**？
3. **所有应用依赖**（如**第三方语言、框架、库**）**能否在云中被支持**？

> [!note] 决策逻辑
> **任一问题答"否"** → 你应该评估**用云服务替换这些应用组件**是否可行。
> **如果不可行** → 在数字化转型的**初始阶段把这些组件留在本地**，专注于其他组件的迁移。
> **如果留在本地已不再可行**（例如**你必须彻底关闭数据中心**），或者**你想提升与云资源的邻近性** → 推荐替代方案包括 **Google Cloud 的 Bare Metal Solution**，或**迁移到邻近合适云区域的托管机房（colo）设施**。

#### Which Migration Path Is Right for You?（p103）

**五种迁移类型（必背）**：

1. **Migrating to Google Cloud managed services**（迁移到 GCP 托管服务）
2. **Migrating to containers on GKE or Anthos**（迁移到 GKE 或 Anthos 上的容器）
3. **Migrating to VMs ("Lift and Shift") on GCE**（迁到 GCE 上的虚拟机）
4. **Migrating to Google Cloud VMware Engine**
5. **Migrating to the Google Cloud Bare Metal Solution**

> [!warning] 原文数字矛盾标注（p103）
> 该节开头写 "we recommend considering **five key types of migration**"，并**完整列出了 5 条**；
> 但紧接着的场景段落里出现了 **"lift and shift"、"lift and optimize"、"move and improve"、"refactoring"** 等多个名称，**并未与上面 5 条一一对应**（如 "lift and optimize" 未出现在 5 条清单里）。
> **以 5 条清单为准**；"lift and optimize" 应理解为场景描述中的口语化说法（大致对应第 3 条 VM lift-and-shift + 第 4 条 VMware Engine 的组合）。

**三种典型场景（p103）**：

| 场景 | 推荐路径 | 理由 |
|---|---|---|
| **时间线很紧（aggressive timelines）** | **"lift and shift"** | 通过**搬迁到云**立即获得**基础设施现代化**收益；**后续再做进一步现代化** |
| **想立即获得上云的好处，但时间和技能仍受限** | **"lift and optimize"** | 用**云中的计算虚拟机或 VMware Engine**，你**使用同样熟悉的虚拟化环境**，但**现在能利用云的弹性和规模** |
| **想立即充分利用云的全部好处**（弹性、规模、托管服务） | **更激进地现代化**（如**采用容器技术**），与迁移结合进行 | **"move and improve" 和 "refactoring" 都很合适**，但要知道**执行这两种策略都需要更长时间**，因为**现有应用需要一些改动**才能**容器友好**和/或**无服务器化** |

### Common Cloud Migration Use Cases 四种常见迁移用例（p104-p105）

> [!note] 核心考点：四种迁移用例的步骤（**可对比记忆**）

| 用例 | 步骤 |
|---|---|
| **Use Case 1: Hybrid Cloud Burst 混合云突发**（p104） | ① 用 **Cloud Interconnect** 建立本地与云之间的连通性<br>② 创建**云着陆区（cloud landing zone）**——包括创建 project 和资源，如 **GCE、GKE、Google Cloud VMware Engine (GCVE) 或 Anthos**<br>③ 然后从本地 **"lift and shift" 或 "lift and optimize"** 到云中合适的资源<br>④ 此时你已准备好**把流量突发或过剩流量送到 Google Cloud**，以**降低现有数据中心的压力** |
| **Use Case 2: Modernize with Anthos**（p104） | ① 用 **Cloud Interconnect** 建立到 GCP 的网络连通<br>② 创建**云着陆区**<br>③ 然后 **lift and shift 工作负载**，**释放本地容量**<br>④ **在本地构建 Anthos 着陆区**<br>⑤ 然后**在本地和云中同时现代化应用** |
| **Use Case 3: Land, Expand, Retire**（p105） | ① 用 **Cloud Interconnect** 建立连通<br>② 创建**云着陆区**<br>③ 然后**迁移所有工作负载**<br>④ 最后**迁移完成后退役（retire）数据中心**；按需**迭代推进硬件退役** |
| **Use Case 4: DR Site Promotion 灾备站点提升**（p105） | ① 用 **Cloud Interconnect** 建立连通<br>② 创建**云着陆区**<br>③ 然后你已准备好**在云中复制所有工作负载**<br>④ 然后**把用户连通性切换到云作为 Primary**<br>⑤ 最后**一次性退役 colo** |

> [!note] 记忆锚点：四个用例的共同开头
> 四个用例**都以 "Cloud Interconnect 建连通 → 创建云着陆区" 起步**，差别在后面：
> **Burst** = 送过剩流量过去；**Anthos** = 释放本地容量 + 本地也建 Anthos；**Land/Expand/Retire** = 全迁后退数据中心；**DR Promotion** = 复制全部 + 切主 + 一次性退役 colo。

> [!info] 建议复习原书图表：第 106、116 页（整页大图，无正文）
> 核心结论：**p106 是四种迁移用例的对照大图**；**p116 是传统混合多云的痛点图**。
> 看图时要抓的是"**着陆区（landing zone）是第一步，不是最后一步**"——先有地方放，再谈怎么搬。

### Why Is Traditional Hybrid and Multicloud Difficult?（p107）

**问题背景**：多数企业的应用**散落在不同位置**——**自己的数据中心、多个公有云、边缘**。这些应用跑在**不同的专有技术栈**上，这**降低了开发者速度、浪费计算资源、阻碍可扩展性**。

**两个核心追问**：如何**一致地保护和运行既有应用**，同时**跨混合和多云环境开发和部署新应用**？如何**获得资源的集中可见性和管理**？ → **这就是 Anthos 存在的原因**。

**困难逐层展开（原文的推理链，值得背）**：

1. 在混合和多云环境中，你**需要管理基础设施**。假设你在云上用容器，并且**用 GCP 和 AWS 上的服务开发应用** —— **无论什么环境，你都需要跨整个 IT 足迹的策略执行（policy enforcement）**。
2. 为了跨环境管理应用，你需要**监控和日志系统**；你必须**把这些数据整合成有意义的类别**，如**业务数据、运营数据、告警**。
3. 进一步：你可能**用运营数据和告警来指导优化、实施自动化、设定策略或 SLO（服务级别目标）**；你也可能**用业务数据做所有这些事，并部署第三方应用**。
4. 然后，要**真正执行你决定实施的变更**，你必须**对系统的不同部分采取行动** —— 这意味着**要钻进每一个工具**去做**策略执行、服务保护、容器编排、基础设施管理**。
5. **别忘了，所有这些工作都是在"开发和部署你自己的应用"之外额外增加的。**

> [!note] 关键结论（原文）
> 现在考虑**在混合和多云场景中重复这一整套任务** —— **它会非常快地变得非常复杂**。
> 负责安全和效率的**平台管理员、SRE 和 DevOps 团队**不得不做**手工的、逐集群（cluster-by-cluster）的管理、数据收集和信息综合**。
> 在这种复杂度下，**很难保持与时俱进、很难理解业务影响、很难确保合规**（更不用说**新人入职的难度**）。

### How Does Anthos Make Hybrid and Multicloud Easy?（p109）

**核心答案**：使用 Anthos，你获得**用开源方式管理基础设施的一致方法**，在整个版图中实现**相似的基础设施管理、容器管理、服务管理和策略执行**。

**结果**：你在**一处拥有跨所有平台的可观测性**，包括**业务信息、告警和运营信息的访问权**。有了这些信息，你可能决定**优化、自动化、设定策略或 SLO**。

#### Fleets（p109）

> [!warning] 原文术语不一致标注
> 该小节标题是 **"Fleets"**，但正文通篇说的是 **"Environs"**（"Environs are a way to create logical sets of underlying Kubernetes clusters"）。
> **这是原文的术语不统一**（GCP 后续产品中确实把这一概念正式定名为 **Fleets（舰队）**，Environs 是早期表述）。
> **理解要点不变，术语以 Fleets 为准。**

**为什么需要 Fleets**：

- 你可能有**不同的 region 需要不同的策略**；
- 也可能有**不同的开发、预发（staging）或生产环境需要不同的权限**；
- 你工作的某些部分可能需要**更高的安全性**。

**Fleets 是什么**：**创建底层 Kubernetes 集群的逻辑集合的方式，无论这些集群位于哪个平台**。

**有什么用**：通过**把成组的集群当作逻辑单元来分组和管理**，你可以**以适合你要做的事情的正确细节层级**来思考和处理你的应用 —— 无论是**获取整个系统的业务洞察**、**更新开发环境的设置**，还是**排查某个特定集群的数据**。

**声明式**：使用 Fleets，**功能栈的每个部分都可以接受关于配置、合规等方面的声明式指令（declarative direction）**。

#### Modernize Application Development（p109）

Anthos 还帮助**现代化应用开发**，因为它：

- **使用 Fleets 来强制执行策略和流程**，并**把集群和容器管理从应用团队那里抽象掉**；
- 让你**轻松把基础设施从应用团队抽象掉**，使他们容易**在 Fleets 之上纳入各种 CI/CD 方案**；
- 让你**以正确的细节层级查看和管理应用**（无论是**整个系统服务的业务洞察**，还是**特定集群的排查数据**）；
- 与**基于容器的工具**配合，如 **buildpacks**（**把你的应用源代码转换成可在任何云上运行的镜像**）以**简化打包过程**；
- 提供 **Migrate for Anthos**，**把那些应用从 VM 中取出并移到更现代的托管环境**。

#### What's in It for Platform Administrators?（p109）

| 收益 | 要点 |
|---|---|
| **单点监控与管理** | 为平台管理员提供**一处监控和管理整个版图**的地方，带**策略控制和 marketplace 访问** |
| **减少人力** | 减少**管理、执行、发现和沟通**所需的**人时（person-hours）** |
| **开箱即用的结构化视图** | 提供**整个系统的开箱即用结构化视图**，包括**服务、集群等** → 他们能**提升安全性、更高效地使用资源、并展示可衡量的成功** |
| **声明式管理** | 管理员通过**声明式管理**节省时间和精力，并且**无需手工合并数据**就能传达平台的成功、成本节省和效率 |

### Anthos 的部署选项（p111-p113）

> [!tip] Anthos 定义（p111）
> **Anthos = 托管的应用平台**，**把 Google Cloud 服务和工程实践延伸到你的环境中**，让你**更快地现代化应用**并在它们之间**建立运维一致性**。
> 有了 Anthos，你可以**用托管 Kubernetes 在 GCP、本地和其他云提供商**上**更快地构建企业级容器化应用**。

**六种部署选项（p111）**：**① Google Cloud ② VMware vSphere ③ Bare-metal servers ④ Anthos attached clusters ⑤ AWS ⑥ Microsoft Azure**

| # | 选项 | 要点 |
|---|---|---|
| **1** | **Google Cloud** | 提升应用性能的一种方式**是让计算跑得离数据更近**。若你已在 GCP 上运行服务，**最好用 Anthos 直接在 GCP 上构建、部署和优化容器化工作负载**；可利用 **GCP 的 AI、机器学习和数据分析服务**获得关键业务洞察、改善决策、加速创新 |
| **2** | **VMware vSphere** | 若你在自己的环境中使用 VMware vSphere，可选择**在 VMware 上运行 Anthos 集群**，使你能在**既有基础设施上创建、管理和升级 K8s 集群**。<br>**适合**：**vSphere 是你公司的标准**，且**你跨多个团队/集群共享硬件**、有**集成的 OS 生命周期管理**。<br>**好处**：**把所有既有工作负载留在本地，无需重大基础设施更新**；同时用 **Migrate for Anthos** 把 legacy 应用**从基于 VM 转换为基于容器**来现代化。之后你可**选择把新的容器化应用留在本地或移到云** |
| **3** | **Bare-metal servers 裸金属服务器** | 越来越多组织**在裸金属服务器上跑 Kubernetes**，以利用**更低的复杂度、成本和 hypervisor 开销**。<br>**Anthos on bare metal** 让你在**物理服务器**上运行 Anthos，**部署在你提供的操作系统上，没有 hypervisor 层**。<br>**内建能力**：**网络、生命周期管理、诊断、健康检查、日志和监控**。<br>**为什么**：**任务关键型应用**常要求**最高性能和最低延迟**；**移除 hypervisor 层引入的延迟**后，可**经济高效地运行计算密集型应用**，如**基于 GPU 的视频处理、机器学习**等。<br>**还可**：**利用在硬件、OS 和网络基础设施上的既有投资**；**在资源受限的硬件上于边缘运行 Anthos 的系统要求极低** |
| **4** | **Anthos attached clusters** | 若你已有 K8s 集群，可用它**保留既有集群**同时**享受关键的 Anthos 特性**。无论你跑的是 **Amazon EKS、Microsoft AKS 还是 Red Hat OpenShift**，都可**把既有集群挂接（attach）到 Anthos**。<br>**能获得**：在 **Google Cloud Console 中集中管理部署**；用 **Anthos Config Management** 强制执行策略和配置；**集中监控和收集日志**。<br>**不能获得**：**Anthos 并不管理一切** —— 你**仍必须手工维护集群并保持其更新**。<br>**价值**：让你**以适合自己的节奏开启 Anthos 之旅**，并**缓和向其他云环境中 Anthos 的过渡** |
| **5** | **AWS** | 若组织有多个团队，他们很可能用着**不同的技术、甚至不同的云平台**。Anthos 旨在**抽象这些细节**并提供**一致的应用平台**。<br>**Anthos on AWS** 让你**创建基于 Google Kubernetes 的集群**，带有**你在 GCP 上期待的所有 Anthos 特性**：**用 Kubernetes 原生工具轻松部署**、**Anthos Config Management** 做策略与配置执行、**Anthos Service Mesh** 管理日益蔓延的微服务。<br>用 **Google Cloud Console**，你拥有**单一窗格**，**无论应用部署在哪里都能在一处管理** |
| **6** | **Microsoft Azure** | Google Cloud **持续扩展 Anthos** 以在**更多环境、更多位置支持更多类型的工作负载**。Google **去年宣布 Anthos 即将登陆 Azure**；**对 Microsoft Azure 的支持在撰写时处于 preview 阶段** |

> [!warning] 时效提醒
> 本书出版于 2022 年，**Anthos 对 Azure 的支持当时处于 preview**。
> 复习时请以**当前官方文档**为准核对 Anthos 各部署选项的 GA 状态与 Anthos 产品线的最新变化（Anthos 后续已被拆分为 GKE Enterprise 等）。

### CI/CD 与开发工具（p115）

**CI 定义**：**Continuous integration（CI，持续集成）**是在开发过程**早期识别和纠正问题**的过程。有了 CI，你**频繁地集成你的工作**，而不是**等到后来做一次大规模集成**。每次集成都**通过自动化构建来验证**，使你**尽快发现集成问题**并**减少下游问题**。

**CD 定义**：**Continuous delivery（CD，持续交付）扩展了 CI**。CD 关注的是**打包和准备软件**，目标是**向用户交付增量变更**。**red/black 和 canary 部署**这类部署策略可**降低发布风险**并**提升对发布的信心**。CD **降低风险**，使**发布过程更安全、更快，做得好的话——无聊（boring）**。一旦部署因 CD 变得无痛，**开发者就能专注于写代码，而不是调整部署脚本**。

#### How Has the Application Development Landscape Changed?（p115）

三个变化（要纳入你的 CI/CD 策略考量）：

| 变化 | 要点 |
|---|---|
| **Hybrid and multicloud deployments** | 大型企业想在**混合云环境**部署应用，且**工具和不会把它们锁定到特定厂商** |
| **The shift from monolith to microservices 单体→微服务** | 团队**把大单体拆成微服务**以获得更大敏捷性。这使**不同团队能用不同语言、技术栈和开发生命周期** → 意味着**部署模式、工具需求、扩缩模式都在变化** |
| **Cloud-native applications** | 不再只是 VM；企业正在**转变范式**，拥抱**无服务器、容器和 Kubernetes**。这**简化了应用开发的某些方面**，但**在其他方面增加了复杂度** |

**理想状态（原文）**：开发者应该**专注于他们的代码**，而**不是把自己的变更一路护送穿过 CI/CD 流程**。**代码一签入，CI/CD 步骤就应该在后台被触发并运行**。

**你的 CI/CD 流水线应支持（p115，必背清单）**：

- **Packaging of source code**（源码打包）
- **Automated unit and integration tests**（自动化单元与集成测试）
- **Consistent build environments**（一致的构建环境）
- **Approvals before deploying to production**（部署到生产前的审批）
- **Blue/green and canary rollouts**（蓝绿与金丝雀发布）

#### Cloud Build（p115）

> [!tip] 定位
> **Cloud Build = 全托管 CI/CD 平台**，让你**跨包含 VM、无服务器、Kubernetes 和 Firebase 的混合与多云环境**构建、测试和部署。

| 要点 | 说明 |
|---|---|
| **源码来源** | 可从 **Cloud Storage、Cloud Source Repositories、GitHub 或 Bitbucket** 导入源码 |
| **产物** | 执行符合你规格的构建，产出**如 Docker 容器镜像或 Java 归档（Java archives）**等制品 |
| **执行模型** | **把构建作为一系列 build steps 执行，每个 step 在一个 Docker 容器中运行**。**一个 build step 可以做任何能在容器中做的事，无论环境如何** |
| **自定义** | 可用 **Cloud Build 提供的受支持 build steps**，或**编写你自己的 build steps** |
| **部署** | 作为 build step 的一部分，Cloud Build **把应用部署到你选择的平台** |
| **安全扫描** | 可在 CI/CD 流水线中使用 **Binary Authorization** 执行**深度安全扫描**，**确保只有受信任的容器镜像被部署到生产** |
| **Private pools** | **Cloud Build private pools** 帮你**满足企业安全与合规要求**。这些是**私有的专用 worker 池**，提供**更强的构建环境自定义能力**，包括**访问私有网络中的资源**。例如：你可**从托管在私有网络中的源码仓库（包括 GitHub Enterprise）触发全托管 DevOps 工作流** |

#### Cloud Code（p115）

- 若你**完全在云原生环境中工作**，你会想用 **Cloud Code** 来启动 CI/CD 流水线。
- **在你的 IDE 中使用 Cloud Code** —— 它带有帮你**快速、轻松地编写、运行和调试云原生应用**的工具。
- 然后把代码推到 **Cloud Build** 做构建，**打包进 Artifact Registry**，并跑在 **GKE 或 Cloud Run** 上。
- 你可在 **Google Cloud 的 operations suite** 中获得**想要的部署可见性和指标**。

#### Cloud Deploy（p115）

- **Google Cloud Deploy（撰写时处于 preview）**是一个**托管的持续交付服务**，让**到 GKE 的持续交付更容易、更快、更可靠**。
- 它有**内建的安全控制**，并**可与你既有的 DevOps 生态集成**。

### What Is Microservices Architecture?（p117）

> [!tip] 定位
> **微服务架构**指一种**开发应用的架构风格**。微服务让你**把一个大应用拆成更小的独立服务**，**每个服务有自己的职责范围（realm of responsibility）**。
> **为服务一个用户请求**，一个基于微服务的应用**可以调用许多独立的微服务来组合出它的响应**。
> **为什么配容器**：容器非常适合微服务，因为它们让你**专注于开发服务而不必担心依赖**。**现代云原生应用通常用容器构建为微服务**。

**在 GCP 上**：你可以用**托管容器服务 GKE** 或**全托管无服务器产品 Cloud Run** 轻松部署微服务；按用例，**Cloud SQL 和其他 GCP 产品与服务**可被集成进来支撑你的微服务架构。

#### How Are Monolithic and Microservices Architectures Different?（p117）

| 维度 | **Monolithic 单体** | **Microservices 微服务** |
|---|---|---|
| 结构 | 解决方案**作为一个大系统**构建，**通常单一代码库（single codebase）** | 解决方案**作为一组基于业务功能的独立模块**构建 |
| 变更难度 | **极难改变技术、语言或框架**，因为**所有组件紧耦合、相互依赖** → **即使相对小的变更也可能需要漫长的开发和部署时间** | 每个模块/服务**很小（"micro"）** → **减少整体构建和开发时间**，**易于创建 CI/CD 流水线** |
| 技术栈 | 单一 | **较小的功能单元**使**改变技术和框架**或**为不同服务使用不同语言**变得容易 |
| 故障隔离 | 差 | **更容易隔离故障**，因为故障通常**局限于某个特定服务** |
| 扩缩 | 整体扩缩 | **服务可独立扩缩**，让你**只扩展需要更多资源的子系统，而不必扩展整个应用** |

#### Microservices Use Cases（p117）

**示例场景（四服务：Order、Packaging、Shipping、Notification，事件驱动 pub/sub 模型）**：

1. 用户在网站下单 → **Order 服务**接收订单，做初步处理，并**把事件发送到 Google Pub/Sub**；
2. **Packaging 和 Notification 服务**（**已订阅来自 Order 服务的事件**）**开始为该订单打包**，并**给客户发邮件通知**；
3. **Packaging 服务**把一个"订单打包"事件发到 Pub/Sub；**Shipping 服务**（**已订阅这些事件**）**处理发货**并发事件到 Pub/Sub；**Notification 服务消费该事件**并向客户发送**带订单发货信息的另一条消息**。

**该示例中的技术选型（一张表看清各服务放哪）**：

| 服务 | 部署在 | 数据存储 |
|---|---|---|
| **Notification** | **Cloud Functions**（运行发送通知的逻辑） | **Firestore**（查用户邮箱地址） |
| **Shipping** | **Cloud Run** | **Cloud SQL** |
| **Order** | **Cloud Run** | **Cloud SQL** |
| **Packaging** | **GKE** | **Cloud SQL** |

> [!note] 关键结论：微服务不要求所有服务用同一种计算形态
> 同一个应用里 **Notification 用 Cloud Functions、Shipping/Order 用 Cloud Run、Packaging 用 GKE、统一连 Cloud SQL**。
> 这印证了第 1 章 p28 的说法：**Cloud Run 和 GKE 组合使用是一种常见模式**。

**其他微服务用例（p117）**：

| 用例 | 要点 |
|---|---|
| **Media content 媒体内容** | 用微服务架构，**图片和视频资产可存储在可扩展的对象存储系统中，并直接提供给 Web 或移动应用** |
| **Transactions and invoices 交易与发票** | **支付处理和订单可分离为独立服务** → **即使开票服务中断，支付仍能继续被受理** |
| **Data processing 数据处理** | 微服务平台可**扩展云对既有模块化数据处理的支持** |

### Service Choreography and Service Orchestration（p119）

> [!abstract] 核心考点：编排（choreography）vs 编排式协同（orchestration）—— **本章最易混的一对概念，必背**

| 维度 | **Service Choreography 服务编排（去中心）** | **Service Orchestration 服务编排（中心化）** |
|---|---|---|
| **机制** | **每个服务独立工作**，并**通过事件以松耦合方式与其他服务交互** | 服务之间通过**一个中央编排器（central orchestrator）**交互，**该编排器控制服务之间的所有交互** |
| **优点** | **松耦合的事件可以独立变更和扩缩** → **没有单点故障** | 编排器**提供业务流程的高层视图**，便于**跟踪执行和排查问题** |
| **缺点** | **服务之间飞来飞去的事件太多，导致监控相当困难**。**业务逻辑是分布式的、横跨多个服务** → **没有单一的、集中的排障去处**；**没有理解系统的中央真相来源**。**理解、更新和排障都是分散的** | — |
| **GCP 服务** | **Pub/Sub、Eventarc** | **Workflows** |

> [!note] 关键决策规则（原文金句，必背）
> "**You should prefer orchestration within the bounded context of a microservice, but prefer choreography between bounded contexts.**"
> 也就是说：**你很可能在更高层级使用 choreography，在更低层级使用 orchestration，两者存在于同一个系统中。**
> **记忆口诀：限界上下文之内用编排（orchestration），限界上下文之间用协同（choreography）。**

### Google Cloud Support for Service Orchestration（p120）

#### Workflows（p120）

> [!tip] 定位
> **Workflows** 用于**用无服务器工作流编排和自动化 Google Cloud 及基于 HTTP 的 API 服务**。它是**全托管、可扩展、可观测**的方式，用于**定义业务流程并编排对若干服务的调用**。
> **调用方式**：Workflows **把这些服务当作简单的 Web API 来调用**。

| 要点 | 说明 |
|---|---|
| **定义语言** | 用**基于 YAML 的工作流定义语言**定义业务逻辑流程 |
| **触发** | 可用 **UI 或 API** 触发工作流 |
| **能自动化什么** | **复杂流程**，包括**事件驱动和批处理作业、错误处理逻辑、操作序列**等 |
| **长时运行** | 对**执行长时运行操作的 GCP 服务**特别有用 —— **Workflows 会等待它们完成，即使耗时数小时** |
| **Callbacks 回调** | 有了 **callbacks**，Workflows 可以**等待外部事件数天或数月** |

> [!note] 关键结论：为什么长时运行场景要用 Workflows
> Cloud Functions / Cloud Run 都有超时（9 分钟 / 60 分钟），而 **Workflows 可以等几小时，配合 callback 还能等几天或几个月**。
> 所以**"编排一个可能跑很久的流程"** 是 Workflows 的独有价值，不能拿 Cloud Functions 替代。

### Google Cloud Support for Service Choreography（p121）

#### Pub/Sub（p121）

- 让服务**异步通信**，**延迟在 100 毫秒量级（on the order of 100 milliseconds）**。
- 用作**面向服务的集成的消息中间件**，或**用作并行化任务的队列**。
- **发布者**把事件发给 Pub/Sub 服务，**不必关心这些事件将如何或何时被处理**；Pub/Sub 然后把事件**投递给所有需要对它们做出反应的服务（订阅者）**。
- Pub/Sub 也用于**流式分析和数据集成流水线**以摄取和分发数据（详见第 4 章）。

#### Eventarc（p121）

- 让你**构建事件驱动架构，而无需实现、定制或维护底层基础设施**。
- 提供一个**标准化的方案**来管理**解耦的微服务之间的状态变化（即事件）流**。
- **Eventarc 把这些事件路由到 Cloud Run**，同时为你管理**投递、安全、授权、可观测性和错误处理**。
- **事件来源**：不只 **Pub/Sub topic**，还可通过其 **Audit Log 和 Pub/Sub 集成**来自**众多 GCP 源**。**任何有 Audit Log 集成的服务，或任何能向 Pub/Sub topic 发消息的应用，都可以成为 Eventarc 的事件源**。

### Additional Services That Help with Both Choreography and Orchestration（p123）

#### Cloud Tasks（p123）

- 让你**把可以独立执行的工作片段**从**主应用流程之外**分离出来，并用**你创建的 handler** 把它们**送去异步处理**。这些独立的工作片段称为 **tasks（任务）**。
- **作用**：通过**把可能很慢的后台操作（如数据库更新）委派给一个 worker** 来**加快用户响应时间**；也可通过**把非面向用户的任务从主用户流程中移除**来**削峰填谷**。

#### Difference between Pub/Sub and Cloud Tasks（p123）

> [!note] 核心考点（**必背，极高概率考点**）

| 维度 | **Pub/Sub** | **Cloud Tasks** |
|---|---|---|
| **调用方式** | **Implicit invocation 隐式调用**：**发布者通过发布一个事件，隐式地使订阅者执行** | **Explicit invocation 显式调用**：**发布者保留对执行的完全控制**，**包括指定每条消息要投递到哪个端点** |
| **队列与任务管理** | — | 与 Pub/Sub 不同，Cloud Tasks **提供队列和任务管理工具**，包括**调度特定的投递时间、速率控制（rate controls）、重试（retries）和去重（deduplication）** |

> [!warning] 易错点：一句话区分
> **Pub/Sub：我发事件，谁订阅谁执行（我不知道也不指定谁执行）。**
> **Cloud Tasks：我发任务，我明确指定送到哪个 endpoint 去执行，还能控制速率、重试、去重、定时。**
> 需要"**我要精确控制谁来做、什么时候做、失败怎么办**" → **Cloud Tasks**；需要"**广播事件、谁关心谁订阅**" → **Pub/Sub**。

#### Cloud Scheduler（p123）

- 用 **Cloud Scheduler** 你**设置按定义的时间或固定间隔执行的计划工作单元**，通常称为 **cron jobs**。
- **Cloud Scheduler 可以触发一个工作流（orchestration），或生成一条 Pub/Sub 消息（choreography）**。
- **典型用例**：**每天发一封报表邮件**、**每 x 分钟更新一些缓存数据**、**每小时更新一次汇总信息**。

> [!note] 记忆锚点：Cloud Scheduler 是"两种模式的共同上游"
> 它能**触发 Workflows（编排）也能生成 Pub/Sub 消息（协同）** —— 所以在 p123 这一节（"Additional Services That Help with Both"）里出现是合理的。

### API Management 与 Apigee（p125）

> [!tip] 定位
> **背景**：**API 是构建和共享驱动当今企业的现代应用的事实标准**。所有现代企业都利用 API 来**快速行动并保持竞争力**。但**安全地交付、管理和分析 API、数据和服务既复杂又关键** —— 而且随着企业生态**从本地数据中心扩展到私有云、公有云、SaaS 和其他 IT 端点**，这**正变得越来越具挑战性**。为应对这种复杂性，企业需要 **API management（API 管理）**。

#### What Is API Management?（p125）

**场景**：假设你有一些**后端服务**（**REST/SOAP 服务、微服务、服务总线，可能还有一些第三方服务**）；另一边是这些服务的**消费者**：**合作伙伴、员工、客户** —— 他们的应用需要**从你的后端服务获取数据**或**用 API 触发一个动作**。

**API 管理是什么（原文定义）**：开发者**正在用 API 组合出引人注目的新应用**并参与生态；**把那些 API 产品化（productizing）**是我们在互联网经济中看到的所有引人注目的新业务应用的基础。
**把 API 产品化所需的全部东西** —— **开发者门户（developer portal）、API 打包（API packaging）、灵活的安全选项、以及把运营指标转化为业务分析** —— **就是 API 管理的内容，也正是 Apigee 所提供的**。

#### What Is Apigee?（p125）

> **Apigee API management 帮你现代化应用并把 API 货币化（monetize）**。它**控制应用对后端数据和服务的访问**；同时为**应用开发者**提供访问 API 所需的工具，为 **API 提供方**提供管理和供给 API 所需的工具。

**四大组成（p125，必背）**：

| 组成 | 要点 |
|---|---|
| **API Services** | 这是**把流量从应用路由到后端服务**的部分，**充当企业网关（enterprise gateway）**，**编排那些后端服务**并**防止人们滥用它们**。<br>**在这里 API 提供方可以对服务强制限流（throttling）和配额（quotas）以保护后端**。<br>你可以**在后端服务之上构建一个 facade（外观层）**并**向外部应用呈现一组接口**（与内部不同）。<br>你可以**控制访问**，使**不同应用可能访问不同服务**、**调用它们时可能得到不同结果**。<br>你可以**在请求进来时重新格式化**使之适合后端服务；也可以**把后端返回的响应改一改**再发回应用。<br>你可以**加缓存**以提升性能 —— **直接从缓存响应，避免调用后端** |
| **Developer Portal 开发者门户** | 服务于 API 消费者 / 应用开发者：他们可以**注册使用 API**、**获取访问服务的凭证**、**访问文档学习如何使用 API**。<br>若需要**把 API 作为产品提供**，API 提供方可以**把所有服务打包成不同的包（packages）提供不同的访问**；你甚至可以**把门户打上品牌**以匹配你网站的品牌形象 |
| **API Monetization API 货币化** | 你可以**创建各种货币化方案**，**向开发者收费**（或**通过收入分成付钱给他们**）以使用你的 API |
| **API Analytics API 分析** | 帮助 API 团队**衡量一切**，从**开发者参与度指标**到**业务和运营指标**。<br>这些分析帮助 **API 团队改进 API**、**应用开发者改进应用**；也帮助回答关于**流量模式、顶级开发者、哪些 API 方法受欢迎、API 响应时间**等问题 |

**配置 vs 编码**：Apigee 让你在**配置和编码之间选择** —— 有**一批开箱即用的策略（policies）**做基础的事情。你可以**直接放入这些策略**来请求 token 或添加响应缓存；也可**构建自己的策略**并**把它们与开箱即用策略混合使用** —— 这可以用 **JavaScript、Java 或 Python** 完成。

### What is API Gateway?（p127）

> [!tip] 定位
> **API Gateway = 一个 API 管理系统**，为你的 API 提供**管理、监控和认证**。它使你能够**通过一个定义良好的 REST API 提供对服务的安全访问**，该 API **在你所有服务之间是一致的，无论服务如何实现**。

**一致（consistent）的 API 带来三点收益（p127）**：

1. **让应用开发者易于消费你的服务**；
2. 使你**能够更改后端服务实现而不影响公共 API**；
3. 使你**能利用 GCP 内建的扩缩、监控和安全特性**。

#### API Gateway Architecture（p127）

| 角色 | 说明 |
|---|---|
| **API provider** | 负责**在 API Gateway 上创建和部署 API**。**每个 API 由一个写成 OpenAPI 2.0 spec 的文件定义**。该 spec 定义**API 的对外 REST 端点的公开 URL**、**API 访问的后端服务**，以及**API 的其他特征**，如**认证、数据格式和响应选项** |
| **API client** | 向托管在 API Gateway 上的 API 发 REST 请求以访问后端服务。**API client 可以是任何能发起 REST 调用的应用** —— **浏览器、移动应用或 Web 应用**。<br>**client 只需知道**：API 的 **URL**、请求的 **verb**（如 **GET、PUT、POST、DELETE**）、任何**认证要求**、以及**发送/接收数据的格式**。<br>**client 不需要知道后端实现的任何事情** —— 事实上，**托管在 API Gateway 上的单个 API 可以被配置为根据请求中传递的信息访问不同的后端** |

#### What's the Difference Between API Gateway and Apigee API Management Platform?（p127）

> [!note] 核心考点（**必背对比**）

| 维度 | **API Gateway** | **Apigee** |
|---|---|---|
| **定位** | 是**一个 API 管理平台的一小部分（a small subset）** | **完整的 API 管理平台** |
| **能做** | 使你**安全地访问和暴露你在 GCP 中的服务**（**Cloud Functions、App Engine、Cloud Run、Compute Engine、GKE**），通过**定义良好、跨所有服务一致的 REST API** | **包含网关**，而且**帮助驱动 API 消费**，因为它**还包括开发者门户、监控、货币化、高级 API 操作和其他扩展可能** |
| **网关能力** | 基础 | **网关本身能力更强，带内建策略** |
| **后端范围** | 主要是 **GCP 内的服务** | **可连接任意后端**，**包括但不限于托管在 Google Cloud 上的 upstream** |

> [!warning] 易错点：Apigee 包含 API Gateway 的能力，反之不成立
> **Apigee ⊃ gateway + 开发者门户 + 货币化 + 分析 + 高级策略**，且**能对接任意后端**（不限 GCP）。
> **API Gateway 只覆盖 GCP 内服务的安全暴露**。
> 题目问"要开发者门户 / API 货币化 / 对接非 GCP 后端" → 一律 **Apigee**。

### What Is the Operations Suite?（p129）

> [!tip] 定位
> **问题背景**：就是那个时刻 —— 你想看看**你的云部署表现得怎么样**，或者**生产环境里是不是有什么坏了、你的用户可能受到影响**；你手忙脚乱，因为**要翻遍太多工具**才能找到并解决问题 → **这就是 Google Cloud 的 operations suite（运维套件）的用武之地**。
> **定义**：由**用于大规模监控、排障和运维你的服务**的产品组成，使你的 **DevOps、SRE 或 ITOps 团队**能够**运用 Google SRE 的最佳实践**。提供**监控、日志和高级可观测性服务（如 trace、debugger、profiler）的集成能力**。
> **端到端运维方案包括**：**内建遥测、开箱即用的仪表盘、建议、告警**等 —— 帮你**捕获信号、监控系统、管理事件、排查问题**。

#### What Does Cloud Operations Include?（p129）

**Cloud Logging**：

- **全托管、高度可扩展**的服务，**把你所有基础设施和应用在 GCP 中的日志数据聚合到单一位置**。
- **自动**从 GCP 服务收集日志数据；也可通过 **Ops Agent、开源 fluentd 或 API** 从**任何自定义日志源**（**应用、本地源或其他云**）收集。
- **完全掌控日志的存储方式和位置**：**保留在 Cloud Logging**、**导出到 Cloud Storage**、或**经 Cloud Pub/Sub 流式传输到自定义第三方目的地**。
- **Logs Explorer** 提供强大能力来**过滤日志**并**把它们转换成基于日志的指标（log-based metrics）**，用于**监控、告警、分析和可视化**。

**Cloud Monitoring**：

- 提供**跨你的应用和基础设施的可观测性**，**无论它在哪里** —— **GCP、本地或其他云**。
- 支持**多种指标集成**，允许你**定义对你的用例独一无二的自定义指标**，甚至**把这些指标发送到外部系统**。
- 用 **Metrics Explorer 和 Monitoring Query Language**，你可以**即时分析这些指标、识别相关性**，并**轻松把相应图表加入仪表盘**。
- 可用**开箱即用或自定义构建的仪表盘**获得**基础设施、服务或应用健康状况的整合视图**，**轻松发现异常**。
- **告警**：Cloud Monitoring 提供 **alerting**，让你**创建策略**对**性能指标、uptime 检查和 service level indicators** 发出告警。

**APM（Application Performance Management）**：

> **APM 把 Cloud Logging 和 Cloud Monitoring 的监控与排障能力**与 **Cloud Trace、Cloud Debugger 和 Cloud Profiler** 结合起来，帮你**降低延迟和成本**，从而**运行更高效的应用**。

| 组件 | 作用 |
|---|---|
| **Cloud Trace** | 提供**可视化和分析**，以理解应用中的**请求流、服务拓扑和延迟问题** |
| **Cloud Debugger** | 让你**在部署后检查运行中应用的状态**，**无需停止或减慢它** |
| **Cloud Profiler** | **持续分析你的代码在每个服务上的性能**，以便你**提升速度并降低成本**；且**设计为可在生产环境中运行，性能影响实际上为零** |

> [!note] 关键结论：Trace / Profiler / Debugger 的三层定位（原文金句）
> "**Cloud Trace is used to track relationships and latency between services, Cloud Profiler tracks this across the individual functions in your codebase, and Cloud Debugger helps find the root cause from the method to the problematic piece of code.**"
> **Trace = 服务之间**（拓扑与延迟）；**Profiler = 代码内的单个函数**（性能热点）；**Debugger = 定位到具体方法/代码片段**（根因）。

#### How Does Cloud Operations Work?（p129）

- 你可以**直接在 Cloud Console 或通过 API** 使用这些工具。
- **Cloud Logging 自动摄取 GCP 的审计日志和平台日志**；也可**通过 API 从其他环境和本地摄取日志与指标**。
- 然后你可以：**用 Log Viewer 查看、查询和分析日志**；**创建基于日志的指标以设置告警**；**创建 log sinks 以管理保留期并设定策略**。
- **Cloud Monitoring 免费**提供**GCP 服务创建的所有系统指标的视图**；也**与多种第三方提供商集成**，并支持**经 agent 或 API 从非 GCP 源摄取的自定义指标**。

**安全视角**：

- **所有数据静态加密和传输加密**；
- **所有面向安全的审计日志自动在 Cloud Logging 中可用**，告诉你**谁做了什么、在哪里、什么时候**；
- 有了 **Access Transparency logs**，你可以**始终保持合规**，因为它**记录了 Google 员工在为你提供支持时所采取的操作**。

> [!note] 关键结论：Access Transparency 是 GCP 的独有卖点
> 它回答的是"**云厂商的管理员对我的数据做了什么？**"这个客户永远无法自己监控的问题。
> 第 8 章的 Governance, Risk, and Compliance（p247）会再提到它。

### Sample Application Architecture 示例应用架构（p131-p133）

> [!abstract] 本章结论章：一个完整 Web 应用在 GCP 上的参考架构（**强烈建议整段默写**）
> 场景：你是 **foo.com**（一个 Internet 可访问的应用）的 Google Cloud 架构师。从**用户打开浏览器输入 foo.com** 的通用请求流视角来审视。

#### Domain Name System (DNS)（p131）

- 请求先到 **DNS 服务器**，它**返回一个 IP 地址**。
- **Cloud DNS** 是 Google 用于**大容量权威 DNS 服务**的基础设施，提供 **100% SLA（意味着它从不宕机）**。
- 它使用 **Google 的全球 anycast 域名服务器网络**，从**世界各地的冗余位置**服务 DNS zone，为你的用户提供**高可用性和低延迟**。

#### Web and Application Servers（p131）

- 从 DNS 获得的 IP 地址被用户的计算机用来**连接到部署了 foo.com 前端代码的 web 服务器**。
- **应用的业务逻辑部署在应用服务器上** —— 包括**认证服务、库存、支付服务**等功能。**对该应用服务器的请求通常仅限于 web 服务器和内部服务**。
- **Web 和应用服务器位于 **VPC** 之内**，VPC 为**所有 GCP 资源提供托管网络功能**。

| 选项 | 适用 |
|---|---|
| **Serverless（Cloud Run 或 App Engine）** | 若你有**小团队开发者**，希望他们**专注编码而不操心基础设施和扩缩任务** → **Cloud Run 或 App Engine 是很好的选择**。两者都是无服务器的，**按需从低流量扩到高流量**。若要**运行无服务器容器来服务 Web 和事件驱动的微服务架构**，**推荐 Cloud Run**。**Cloud Run 应能覆盖大多数用例**，但如果你在开发**带内建静态文件托管的网站**，也该看看 **App Engine** |
| **GKE** | 若要**运行容器化应用并需要更多配置选项和灵活性** → 用 GKE。它帮你**用 Kubernetes 轻松部署容器化应用**，同时让你**控制节点的配置**。**扩缩也容易**：你可以**随流量增长定义要扩到的节点数** |
| **Compute Engine** | 另一个**最大控制力**的选项 **= 直截了当的虚拟机（VMs）**，你可以**根据所需内存和 CPU 量精确定义机器配置**。但这种控制力意味着**你有更多责任去按需扩缩、管理、打补丁和维护这些 VM**。**GCE 很适合有特定需求的 legacy 应用，以及真正需要完全控制的场景** |

#### Database（p131-p132）

**关系型（两个托管选项）**：

- **Cloud SQL**：**完美适用于通用 SQL 需求** —— **MySQL、PostgreSQL 和 SQL Server**；
- **Spanner**：**最适合需要水平可扩展性的大规模关系型数据库**。（**"大规模"在这里的含义是：每秒数千次写入和每秒数万次读取，同时支持 ACID 事务。**）

**非关系型（三个主要选项）**：

- **Firestore**：**serverless 文档数据库**，提供**强一致性**、支持 **ACID 事务**、并对**复杂查询快速返回结果**。它还**支持离线数据和同步** → 使它成为**移动用例以及 Web、IoT 和游戏**的绝佳选择；
- **Bigtable**：**宽列 NoSQL 数据库**，支持**极低成本延迟下的重度读写**。这使它成为**事件、来自 IoT 设备的时序数据、点击流数据、广告事件、欺诈检测、推荐以及其他个性化相关用例**的完美选择；
- **Memorystore**：**Redis 和 Memcached 的全托管内存数据存储服务**。**最适合临时存储（transient stores）和数据库缓存**。

> [!note] 关键数字：Spanner "大规模"的量化定义（p131）
> **每秒数千次写入 + 每秒数万次读取，且仍支持 ACID 事务** —— 这是本书给"什么时候该上 Spanner 而不是 Cloud SQL"的量化门槛，比第 3 章的定性描述更具体。

> [!warning] 原文笔误标注（p132）
> 原文形容 Bigtable 为 "supports heavy reads and writes with **extremely low latency**"，但 OCR/排版给出的是 "**extremely low cost latency**"（语义不通）。
> **正确理解应为 extremely low latency（极低延迟）**，与第 3 章 p57「个位数毫秒」一致。

#### Load Balancing and Scale（p132）

- 随着流量增长，你需要**让 web 和应用服务器随之扩缩**；随着服务器数量增长，你需要**一个负载均衡器把流量路由到 web 和应用服务器**。
- **Cloud Load Balancing** 是一个**完全分布式、软件定义的系统**，基于 **anycast IP 地址** —— 意味着你可以**用单个 IP 地址设置你的前端**。
- 它也是**全球性的**，所以能**尽可能靠近用户地提供内容**，并**响应超过每秒一百万次查询（over a million queries per second）**。
- 你可**基于属性设置基于内容的路由决策**，如 **HTTP header 和 URI**。
- 它还提供**内部负载均衡（internal load balancing）**，用于内部应用服务器，使你能在它们之间按需路由流量。

#### Content Delivery Network (CDN)（p132）

- **静态文件不常变化**，所以用 **CDN 缓存这些文件**并**从最靠近用户的位置提供它们**，这有助于**降低延迟**。
- **就在负载均衡器那里**，你还可以选择启用 **Cloud CDN**，在**最靠近用户的边缘位置缓存频繁请求的媒体和 Web 内容**。这**降低延迟**并**优化最后一公里性能**。
- 它还**节省成本** —— **在边缘就把请求应答掉**，这样它们**就不必由后端处理了**。

#### Object Store（p132）

- foo.com 的**所有静态文件**（**媒体文件、图片，以及 CSS 和 JavaScript**）可以存在**对象存储**中。
- 在 GCP 中，**Cloud Storage** 是你**长期和短期存储需求**的对象存储。

#### Serverless Functions（p132）

- 假设 foo.com 也在**移动设备**上可用，需要**以更小的移动格式渲染图片**。
- 你可以**把这类功能从 web 服务器解耦**，做成一个 **FaaS（函数即服务）**，用 **Cloud Functions**。这种方式让你**把图片缩放逻辑也应用到其他应用**上。
- 你可以**在文件被添加到 Cloud Storage 的瞬间触发该无服务器函数**，**把文件转换成多种格式**并**放回存储**，供 web 服务器使用。
- 你也可以把无服务器函数用于其他用例，如**地址查询、聊天机器人、机器学习**等。

#### Events（p132）

- 在某些情况下，foo.com 可能需要**向用户发送消息、通知，或在各种微服务之间传递事件**。
- 这时可以用**异步消息服务（如 Cloud Pub/Sub）**把**通知推送到一个 topic**，让**其他服务订阅该 topic** 并**异步地采取适当动作**。

#### Data Analytics（p132-p133）

- 像 foo.com 这样的应用会产生**实时数据**（如**点击流数据**）和**批数据**（如**日志**）。这些数据需要**被摄取、处理，并在数据仓库中为下游系统准备就绪**。从那里，它们可被**数据分析师、数据科学家和 ML 工程师进一步分析**以获得洞察并做预测。
- 你可以**从 Cloud Storage 或 BigQuery 摄取批数据**，**用 Pub/Sub 从应用摄取实时数据**，并可**扩展到每秒摄取数百万个事件**。
- **Dataflow**（基于开源 **Apache Beam**）随后可用于**处理和丰富批数据与流数据**。若你在 Hadoop 生态中，可用 **Dataproc** 处理 —— 它是**托管的 Hadoop 和 Spark 平台**，让你**专注于分析**而不必操心管理和搭建 Hadoop 集群。
- **存储处理后的数据需要一个数据仓库**。**BigQuery** 是**支持 SQL 查询、可扩展到 PB 级存储的无服务器数据仓库**。它也可以**与 Cloud Storage 一起充当长期存储和数据湖**。
- 你可以**用 BigQuery 中的数据在 Looker 和 Data Studio 中创建仪表盘**；用 **BigQuery ML**，你可以**用标准 SQL 查询创建 ML 模型并做预测**。

#### Machine Learning（p133）

- 对 ML/AI 项目，你可以**用 BigQuery 中的数据在 Vertex AI 中训练模型**。你**来自 Cloud Storage 的媒体、图片和其他静态文件数据集**可**直接导入 Vertex AI**。
- 你可以**创建自己的自定义模型**或**使用预训练模型**。
- **推荐路径（原文，必背）**：
  1. **最好从预训练模型开始，看看它是否对你有效** —— **最常见的用例都已被覆盖**（包括**图像、文本、视频和表格数据**）；
  2. **如果预训练模型对你的用例不起作用**，那么**用 Vertex AI 中的 AutoML 模型在你自己的数据集上训练自定义模型** —— **AutoML 支持所有常见用例且无需代码**；
  3. **如果你内部有大量的 ML 和数据科学专业知识**，你可以决定**用你选择的框架编写自己的自定义模型代码**。

> [!note] 记忆锚点：Vertex AI 的三级递进（第 7 章会展开）
> **预训练 API → AutoML（无代码）→ 自定义模型代码（完全掌控）**。
> 这是 GCP AI 服务选型的总纲，p133 先给了完整版，p183 会用另一套术语再讲一遍。

#### Operations（p133）

- foo.com 需要**被整体监控**，以**确保服务器和其架构的每个部分都是健康的**。
- **Google Cloud 的 operations suite** 提供**日志、监控、调试和排查应用与基础设施**所需的全部工具。

#### DevOps（p133）

- 你还需要确保 foo.com 的**开发和运维团队有正确的访问权限和正确的工具**来构建和部署应用。
- **完整链路**：开发者写代码时可**在 IDE 中用 Cloud Code** → **把代码推到 Cloud Build** → Cloud Build **打包并测试代码**、**对代码运行漏洞扫描**、并**调用 Binary Authorization 检查受信任的容器镜像** → **测试通过后，把包部署到 staging** → 从那里你可以**创建一个流程来评审并提升到生产**。
- **容器镜像存储在 Artifact Registry**，从那里可**部署到 GKE 或 Cloud Run**。**Compute Engine 镜像存储在你的 project 中**。

#### Security（p133）

foo.com 需要在**数据、应用、用户/身份、基础设施和合规**层面得到保护 —— 这个主题将在**第 8 章 "Security"** 中详细展开。

> [!question] 第 5 章自测
> 1. 构建或现代化一个应用需要的 4 件事是哪些？
> 2. 迁移单体应用到云的 3 种方式？各自评价？
> 3. 为什么选微服务（5 条理由）？
> 4. 判断是否该迁移到 GCP 的 3 个自问？答"否"之后怎么办？
> 5. 5 种迁移路径是什么？三种典型场景各自对应哪条？
> 6. 四种常见迁移用例（Hybrid Cloud Burst / Anthos / Land-Expand-Retire / DR Site Promotion）的步骤？
> 7. 传统混合多云为什么难？（原文的推理链）
> 8. Anthos 的 Fleets 解决什么问题？对平台管理员有什么价值？
> 9. Anthos 的 6 种部署选项？attached clusters 能获得什么、不能获得什么？
> 10. CI 与 CD 的定义差异？CD 的部署策略？CI/CD 流水线应支持哪 5 件事？
> 11. Cloud Build 的源码来源、执行模型、private pools 的作用？
> 12. 单体 vs 微服务的 5 个维度对比？
> 13. Choreography 和 Orchestration 的优缺点与 GCP 对应服务？"限界上下文之内/之间"的选用规则？
> 14. Workflows 的特别之处（长时运行 / callbacks）？定义语言？
> 15. Eventarc 的事件来源有哪些？路由到哪里？
> 16. Pub/Sub 与 Cloud Tasks 的根本区别（隐式 vs 显式调用）？Cloud Tasks 提供哪些管理能力？
> 17. Apigee 的四大组成？API Gateway 与 Apigee 的对比？
> 18. Cloud Operations 包含哪些组件？Trace / Profiler / Debugger 的分层定位？
> 19. Cloud DNS 的 SLA？Cloud Load Balancing 的每秒查询能力？
> 20. foo.com 参考架构里，Notification / Shipping / Order / Packaging 各部署在什么计算服务上？
> 21. Vertex AI 的三级递进选型路径？
> 22. DevOps 链路：Cloud Code → Cloud Build → Binary Authorization → Artifact Registry → GKE/Cloud Run，能否复述？

## Chapter 6: Networking 网络（p134）

> [!abstract] 本章主线
> **网络是任何云应用的必要基础组件**，关系到它**连接到数据存储、其他应用和可用云资源**的能力。
> **GCP 的网络建立在两个 Google 自研底座之上**：**高可扩展的 Jupiter 网络 fabric** + **高性能、灵活的 Andromeda 虚拟网络栈** —— **与驱动 Google 内部基础设施和服务的是同一套技术**。
>
> **全章骨架 = 五个动词（p137，必背）**：`Connect 连接 → Scale 扩展 → Secure 保护 → Optimize 优化 → Modernize 现代化`。这一分类在 p165-p166 会被完整复现。

### Google Cloud 网络基础设施（p134-p137）

**Jupiter（网络 fabric）**：为 Google 提供**巨大的带宽和规模**。

> [!note] 关键数字（p135，原文）
> **Jupiter fabrics 可提供超过 1 petabit/秒 的总对分带宽（total bisection bandwidth）。**
> 作为对比（原文的类比，很值得记）：
> - 这**足够 100,000 台服务器以每台 10 Gbps 的速率交换信息**；
> - 或者**足够在不到 1/10 秒的时间内读完美国国会图书馆的全部扫描内容**。

**Andromeda（SDN 底座）**：是 **Google 网络虚拟化平台的软件定义网络（SDN）基板**，充当**供给、配置和管理虚拟网络以及网内数据包处理**的**编排点（orchestration point）**。**Andromeda 让 Google 能够为 GCP 服务共享 Jupiter 网络 fabric**。

#### How Is the Google Cloud Physical Network Organized?（p137）

| 概念 | 定义 |
|---|---|
| **Region 区域** | 一个**地理区域**，**区域内**从一台 VM 到另一台 VM 的**往返时间（RTT）通常低于 1 ms** |
| **Zone 可用区** | 区域内的一个**部署区**，**拥有自己完全隔离且独立的故障域** |

> 这意味着：**不同 zone 或不同 region 中的任意两台机器，在发生单一故障时不会共命运（share the same fate）。**

**规模数字（p137，注意这是 2022 年数据）**：截至撰写时，Google 有 **29 个 region、88 个 zone，覆盖 200+ 个国家**；包括 **146 个网络边缘位置和 CDN** 用于内容分发。**这也是驱动 Google Search、Maps、Gmail 和 YouTube 的同一张网络。**

> [!warning] 时效提醒
> **29 regions / 88 zones / 146 edge locations 是本书 2022 年出版时的数字**，GCP 的区域数量此后持续增长。
> 复习时**记住"region/zone/edge 的层级定义"和"RTT < 1ms"这条判据**，具体数量以 GCP 官方当前数据为准。

#### Google Network Infrastructure 三种网络（p137）

| 类型 | 作用 |
|---|---|
| **Data center network 数据中心网络** | 把网络中**所有机器连接在一起**。包括**数十万英里的光纤电缆**，其中包含**十几条以上海底电缆** |
| **Software-based private network WAN 私有广域网** | 把**所有数据中心互连** |
| **Software-defined public WAN 公有广域网** | 承载**进入 Google 网络的用户面流量** |

- 一台机器**通过 public WAN 从 Internet 接入**，并**通过 private WAN 连到网络上的其他机器**。
- **例子（重要）**：当你从**运行在一个 region 的云中虚拟机**向**另一个 region 的 GCS bucket** 发送数据包时，**该数据包不会离开 Google 的网络骨干**。
- **边缘优化**：**网络负载均衡器和第 7 层反向代理部署在网络边缘**，在**最靠近用户的位置终止 TCP/SSL 连接** —— 这**消除了建立 HTTPS 连接所需的两次网络往返**。

#### Cloud Networking Services 五类能力（p137）

| 动词 | 内容 |
|---|---|
| **Connect 连接** | 从**供给虚拟网络**开始，**从其他云或本地连接到它**，并**隔离你的资源**使未授权的项目或资源无法访问该网络 |
| **Secure 保护** | 用网络安全工具**防御基础设施 DDoS 攻击**、**在与 GCP 内服务连接时降低数据泄露风险**、以及**用网络地址转换让没有公网 IP 的资源受控地访问 Internet** |
| **Scale 扩展** | **快速扩展应用**、**在单个或多个 region 内跨资源实时分发负载**、**加速内容投递**以优化最后一公里性能 |
| **Optimize 优化** | **关注网络性能**以确保基础设施满足你的性能需求。包括**可视化和监控网络拓扑、执行诊断测试、可视化实时性能指标** |
| **Modernize 现代化** | 现代化基础设施、采用微服务架构、使用容器化时，利用工具**管理异构服务的清单**并**在它们之间路由流量** |

### Network Service Tiers 网络服务等级（p139）

> [!tip] 定位
> 有了 Network Service Tiers，**Google Cloud 是第一个提供分级云网络的主要公有云**。两个等级：**Premium Tier 和 Standard Tier**。

| 维度 | **Premium Tier** | **Standard Tier** |
|---|---|---|
| **路径** | 用 **Google 高可靠、低延迟的全球网络**把外部系统的流量投递到 GCP 资源。该网络由**覆盖全球的 100+ 个 PoP（point of presence）**组成，**设计上可容忍多重故障和中断仍能投递流量** | 通过 **Internet 路由**投递。只**在 Google 数据中心连接到对等 PoP 之前**利用 Google 网络的双重冗余。**离开 Google 网络的数据包用公共 Internet 投递**，**受制于中间传输提供商和 ISP 的可靠性** |
| **IP 支持** | 支持**区域外部 IP** 和**全球外部 IP**。**所有全球外部 IP 必须使用 Premium Tier** | **区域外部 IP** 可用 Premium 或 Standard |
| **强制使用场景** | 需要**高性能和可用性**的应用，如使用 **HTTP(S)、TCP proxy 或 SSL proxy 负载均衡器**且**后端在多个 region** → **必须用 Premium Tier** | — |
| **适用客户** | **用户在全球多个地点**、需要**最佳网络性能和可靠性**的客户 | **对延迟和性能不敏感**的应用；**在单个 region 部署 VM 实例或使用 Cloud Storage** 即可的用例 |
| **价格** | 高 | **低于 Premium Tier**（因为来自 Internet 的流量在到达 VPC 中的 VM 或区域 Cloud Storage bucket 之前**先经传输（ISP）网络路由**） |
| **出口行为** | 出站流量**在最靠近其目的地的 PoP 离开网络** | 出站流量**通常从发送方 VM 或 Cloud Storage bucket 所在 region 离开 Google 网络**，**不管目的地是哪里**。极少数情况（如网络事件期间）可能从其他出口离开 |
| **质量** | 最大化性能、**最小化拥塞**（减少终端用户与最近 PoP 之间的跳数） | **网络质量和可靠性与其他云提供商相当** |

#### Choosing a Tier（p139）

> [!note] 关键结论：等级是**按资源**选的，不是按项目
> 因为**你是在资源级别选择等级**的（例如**负载均衡器或 VM 的外部 IP 地址**），所以你可以**对某些资源用 Standard Tier，对其他资源用 Premium Tier**。
> **若不确定 → 选默认的 Premium Tier**，之后**如果你判断 Standard Tier 更合适再切换**。

### Cloud Interconnect and Cloud VPN（p141）

> [!tip] 一句话选择规则（p141）
> - 若你想**加密到 GCP 的流量**、需要**较低吞吐量的方案**，或**正在试验把工作负载迁移到 GCP** → **Cloud VPN**。
> - 若你需要**企业级的、更高吞吐量的**到 GCP 的连接 → **Dedicated Interconnect 或 Partner Interconnect**。

#### Cloud Interconnect（p141）

两种选项：**Dedicated Interconnect（专用连接）** 或 **Partner Interconnect（通过服务提供商连接 VPC 网络）**。

| 选项 | 带宽 | 前提 |
|---|---|---|
| **Dedicated Interconnect** | **10 Gbps 到 100 Gbps** | 你**能在托管机房（colocation facility）接入 Google 的网络** → **成本效益高的选择** |
| **Partner Interconnect** | **50 Mbps 到 50 Gbps** | **不需要那么高带宽**，或**无法在物理上于 colocation facility 接入 Google 网络** → 可连到**直接连 Google 的服务提供商** |

#### Cloud VPN（p141）

- 让你**通过单个 region 内的 IPsec VPN 连接**，把**本地网络安全地连接到你的 VPC 网络**。
- **流量在两个网络之间传输时被一个 VPN 网关加密，然后被另一个 VPN 网关解密** —— 这个动作**在你的数据经过 Internet 传输时保护它**。
- 你也可以**把两个 Cloud VPN 实例互相连接**。
- **HA VPN 提供 99.99% 的服务可用性 SLA**。

#### Network Connectivity Center（p141）

- （**撰写时处于 preview**）支持**用 Google 的网络作为广域网（WAN）**连接 **GCP 之外的不同企业站点**。本地网络可由**本地数据中心和分支/远程办公室**组成。
- **模型**：**hub-and-spoke（中心-分支）**的网络连通性管理模型。**hub 资源通过简单、集中的连通性管理模型降低运维复杂度**。
- **spoke 类型（三种）**：**HA VPN tunnels、VLAN attachments、或你或选定伙伴在 GCP 中部署的 router appliance 实例**。

#### Peering（p141）

若你**只需要访问 Google Workspace 或受支持的 Google API**，有两个选项：

| 选项 | 说明 |
|---|---|
| **Direct Peering** | **在 Google 边缘位置直接与 Google Cloud 对等（peer）** |
| **Carrier Peering** | 通过 **ISP（支持提供商）** 与 Google 对等，该 ISP **再与 Google 对等** |

> [!warning] 易错点：Direct Peering 不是推荐方案
> 原文明确：**Direct Peering 存在于 Google Cloud 之外**。**除非你需要访问 Google Workspace 应用**，**访问 Google Cloud 的推荐方法是 Dedicated Interconnect、Partner Interconnect 或 Cloud VPN**。

#### CDN Interconnect（p141）

- 让**选定的第三方 CDN 提供商**在**多个位置与 Google 的边缘网络建立直接对等链路**，使你能够**把流量从你的 VPC 网络导向提供商的网络**。
- **好处**：从 GCP 经这些链路出网的流量**受益于到受支持 CDN 提供商的直接连接**，并且**以降低的价格自动计费**。
- **推荐场景**：**高流量出网（high-volume egress）**和 **CDN 中频繁的内容更新**。

### Virtual Private Cloud (VPC)（p143）

> [!tip] 定位
> **VPC 为你的云上资源提供网络功能**。你可以**像看待物理网络一样看待 VPC 网络**，只是它在 **GCP 内被虚拟化**并**与其他网络逻辑隔离**。
> **关键性质**：**VPC 网络是一个全局资源（global resource）**，由**数据中心中的区域级虚拟子网（subnets）**组成，**全部由全球广域网（Google 的 SDN）连接**。

#### Features of VPC Networks（p143）

一个 VPC 网络：

| 能力 | 说明 |
|---|---|
| **提供连接** | 为 **Compute Engine VM 实例**提供连接，包括 **GKE 集群**、**App Engine flexible environment 实例**，以及**其他构建在 Compute Engine VM 上的 GCP 产品** |
| **内建负载均衡** | 提供**内建的 Internal TCP/UDP 负载均衡**和**用于内部 HTTP(S) 负载均衡的代理系统** |
| **混合连接** | 用 **Cloud VPN 隧道和 Cloud Interconnect 附件**连接到本地网络 |
| **分发流量** | 把**来自 GCP 外部负载均衡器的流量分发到后端** |
| **分布式防火墙** | **VPC 防火墙规则**让你**基于你指定的配置允许或拒绝对 VM 实例的进出连接**。**每个 VPC 网络都充当分布式防火墙**。**防火墙规则在网络级别定义，但连接在按实例（per-instance）的基础上被允许或拒绝** —— 你可以把 VPC 防火墙规则看作**不仅存在于你的实例与其他网络之间，也存在于同一网络内的各个实例之间** |

> [!note] 关键结论：VPC 的三个"反直觉"特性（**必背**）
> 1. **VPC 是全局资源，subnet 是区域资源**（一个 VPC 可跨所有 region 有子网）。
> 2. **每个 VPC 本身就是分布式防火墙** —— 不需要额外部署防火墙设备。
> 3. **防火墙规则能管到同一 VPC 内实例之间的流量**（东西向），不只是南北向。

#### Shared VPC（p143）

- 让**一个组织**把**来自多个项目的资源连接到一个公共 VPC 网络**，使它们能**用该网络的内网 IP 安全高效地互相通信**。
- **用法**：你**指定一个项目作为 host project（宿主项目）**，并**把一个或多个其他 service project（服务项目）挂接到它**。**host 项目中的 VPC 网络称为 Shared VPC 网络**。**服务项目中符合条件的资源可以使用 Shared VPC 网络中的子网**。

#### VPC Network Peering（p143）

- 让**内部 IP 地址连通性跨越两个 VPC 网络**，**无论它们是否属于同一个项目或同一个组织**。
- **流量停留在 Google 网络内部，不穿越公共 Internet**。
- **适用**：有**多个网络管理域**需要**用内部 IP 地址通信**的组织。
- **相比用外部 IP 地址或 VPN 的好处**：**更低的网络延迟、更强的安全性**，以及**因出网流量更少而带来的成本节省**。

#### VPC Packet Mirroring（p143）

- **用途**：当你需要**监控和分析你的安全状态**时。
- **机制**：**克隆你的 VPC 网络中特定实例的流量**并**转发它以供检查**。**捕获所有流量（入站和出站）和数据包数据，包括 payload 和 header**。
- **注意**：**镜像发生在 VM 实例上，而不是网络上** —— 这意味着**它消耗 VM 上额外的带宽**。
- **配置**：创建一个 **packet mirroring policy**，指定 source 和 destination。
  - **Mirrored sources（被镜像源）** = **你选择的 Compute Engine VM 实例**；
  - **Collector destination（收集器目的地）** = **内部负载均衡器后面的一个实例组（instance group）**。

> [!warning] 易错点：Packet Mirroring 的成本归属
> **镜像在 VM 上发生，消耗 VM 的额外带宽**（不在网络上免费做）。
> 所以开启 Packet Mirroring 会影响被镜像 VM 的可用带宽。**这是它唯一的"副作用"，也是考点。**

### Cloud DNS（p145）

> [!tip] 定位（开场很有意思）
> 多少次你听过这句话：
> **"It's not DNS"**（不是 DNS 的问题）
> **"NO way it is DNS"**（绝不可能是 DNS）
> **"It was the DNS!"**（就是 DNS 的问题！）
>
> 构建和管理云原生或混合云应用时，**你不想往盘子里再加东西，尤其不想加 DNS**。DNS 是应用运行所必需的服务之一，但你可以**依赖一个托管服务来照顾 DNS 需求**。
> **Cloud DNS = 托管的、低延迟的 DNS 服务**，**运行在与 Google 相同的基础设施上**，让你**轻松发布和管理数百万个 DNS zone 和记录**。

#### How Does DNS Work?（p145）

当客户端请求服务时，**首先发生的是 DNS resolution（DNS 解析）**，即**主机名到 IP 地址的转换**。请求流如下（**六步，必背**）：

1. **客户端发起 DNS 请求**；
2. 请求被 **recursive resolver（递归解析器）**接收，它**检查是否已经知道该请求的响应**；
3. **(a)** 若是 → 递归解析器**用自己的缓存响应**；**(b)** 若否 → 递归解析器**把请求重定向到其他服务器**；
4. **权威服务器（authoritative server）**响应请求；
5. 递归解析器**为将来的查询缓存结果**；
6. 递归解析器**最终把信息发送给客户端**。

#### What Does Cloud DNS Offer?（p145）

| 能力 | 要点 |
|---|---|
| **Global DNS Network** | **托管权威域名系统（DNS）服务**，运行在与 Google 相同的基础设施上。**你不必管理 DNS 服务器 —— Google 替你做** |
| **100 Percent Availability and Automatic Scaling** | 用 **Google 的全球 anycast 域名服务器网络**，从**世界各地的冗余位置**服务你的 DNS zone → **高可用和更低延迟**。允许客户**创建、更新和服务数百万条 DNS 记录** |
| **Private DNS Zones 私有 DNS 区** | 用于提供一个**只在 VPC 或混合网络环境内部可见的命名空间**。例：某机构有域 `dev.gcp.example.com`，**只能从公司内部网访问** |
| **Public DNS Zones 公共 DNS 区** | 用于**对公共 Internet 上的客户端提供权威 DNS 解析**。例：某企业有外部网站 `example.com`，可从 Internet 直接访问。<br>**不要与 Google Public DNS（8.8.8.8）混淆 —— 那只是一个公共递归解析器** |
| **Split Horizon DNS 分离视野 DNS** | 用于**对同一个名字根据询问者的不同（内部或外部网络资源）返回不同的答案**（不同的资源记录集） |
| **DNS Peering DNS 对等** | 提供**共享 DNS 数据的第二种方法**。**全部或部分 DNS 命名空间可被配置为从一个网络发送到另一个网络**，到达后将**遵循对等网络中定义的所有 DNS 配置** |
| **Security: DNSSEC** | **DNSSEC（Domain Name System Security Extensions）**是 DNS 的一个特性，**对域名查询的响应进行认证**。它**防止攻击者操纵或投毒（poisoning）对 DNS 请求的响应** |

> [!warning] 易错点：Cloud DNS ≠ Google Public DNS (8.8.8.8)
> **Cloud DNS 是权威 DNS 服务（你发布记录）**；**8.8.8.8 是公共递归解析器（帮你查记录）**。
> 原文专门提醒 "Not to be confused with Google Public DNS (8.8.8.8)"。**这是高频混淆点。**

#### Hybrid Deployments: DNS Forwarding（p146-p147）

Google Cloud 为**私有 zone** 提供**入站和出站 DNS 转发**。可通过**创建转发 zone 或 Cloud DNS server policy** 配置。**两种方法可同时对同一个 VPC 网络配置**。

| 方向 | 做法 |
|---|---|
| **Inbound 入站** | 创建 **inbound server policy**，使**本地 DNS 客户端或服务器能向 Cloud DNS 发送 DNS 请求**。该 DNS 客户端/服务器随后可**按 VPC 网络的名称解析顺序解析记录**。**本地客户端用 Cloud VPN 或 Cloud Interconnect 连接到 VPC 网络** |
| **Outbound 出站** | 可配置 VPC 网络中的 VM 做以下事情：<br>① **向你选择的 DNS 名称服务器发送 DNS 请求**（名称服务器可在**同一 VPC 网络、本地网络或 Internet 上**）；<br>② **解析托管在被配置为"你的 VPC 网络授权使用的转发 zone 的转发目标"的名称服务器上的记录**；<br>③ 为 VPC 网络**创建出站 server policy**，把**所有 DNS 请求发往一个替代名称服务器** |

#### Hybrid Deployments: Hub and Spoke（p147）

- 若你有**多个 VPC 连接到多个本地位置**，**推荐使用 hub-and-spoke 模型** —— 它有助于**规避因使用 Google DNS proxy 网段而导致的反向路由挑战**。
- **冗余建议**：考虑这样一个模型 —— **DNS 转发 VPC 网络跨多个 GCP region**，且**每个 region 有一条独立路径（经 interconnect 或其他方式）到本地网络**。
- **该模型的效果**：允许 **VPC 从任一条 interconnect 路径出口查询**，并**允许返回查询经任一条 interconnect 路径返回**。**出站请求路径总是经由离请求发起地最近的 interconnect 位置离开 GCP**。

### Cloud Load Balancing（p149）

> [!tip] 定位
> **问题背景**：假设你的新应用火了，使用量在全球增长，你现在需要**在保持成本下降和用户满意的同时，搞清楚如何扩展、优化和保护这个应用** → 这就是 Cloud Load Balancing 的用武之地。
> **定义**：**Cloud Load Balancing = 完全分布式的负载均衡方案**，把用户流量 —— **HTTP(s)、HTTPS/2 with gRPC、TCP/SSL、UDP 和 QUIC** —— **均衡到多个后端**，以**避免拥塞、降低延迟、提升安全性并降低成本**。
> **底子**：构建在**驱动 Google 的同一套前端服务基础设施**之上，**支持每秒 100 万次以上查询（1 million+ QPS）**，并保持一致的高性能和低延迟。

**两个核心性质**：

| 性质 | 说明 |
|---|---|
| **Software-defined network (SDN)** | Cloud Load Balancing **不是基于实例或基于设备的方案** → 你**不会被锁定到物理基础设施**，也**不会面临 HA、扩展和管理方面的挑战** |
| **Single global anycast IP and autoscaling** | Cloud Load Balancing **为你在全球各 region 的所有后端实例提供前端**。它提供**跨 region 负载均衡**，包括**自动多区域故障转移** —— 当后端变得不健康时**以渐进方式（in fractions）迁移流量**，或在需要更多资源时**自动扩缩** |

#### How Does Cloud Load Balancing Work?（p149）

**External Load Balancing（外部负载均衡，第 7 层示例）**：

- 场景：你有一个用户 Shen 在加州。你在该 region 部署前端实例并配置一个**负载均衡虚拟 IP（VIP）**。
- 当用户群扩展到其他 region 时，**你只需在更多 region 创建实例** —— **VIP 或 DNS 服务器设置无需任何变更**。
- 应用走向全球时同样的模式继续：来自印度的 **Maya 被路由到印度离她更近的实例**。
- **若印度的实例过载并正在自动扩缩以处理负载**，**Maya 会被无缝地重定向到其他实例**，并**在实例扩缩到足以处理负载后再被路由回印度**。

**Internal Load Balancing（内部负载均衡，第 4 层）**：

- 在任意三层应用中，**前端之后还有中间件和要交互的数据源**来完成用户请求 → 这就是**前端与其他内部层之间需要第 4 层内部负载均衡**的地方。
- **第 4 层内部负载均衡**用于 **RFC 1918 VIP 之后的 TCP/UDP 流量**，**客户端 IP 被保留**。
- **特点**：你获得**自动健康检查**，且**没有中间代理** —— 它**使用 SDN 的控制平面和数据平面做负载均衡**。

#### How to Use Global HTTP(S) Load Balancing（p149）

**配置链条（必背）**：

1. 对全球 HTTP(s) 负载均衡，**Global Anycast VIP（IPv4 或 IPv6）** 关联到一个 **forwarding rule（转发规则）**，该规则**把流量导向一个 target proxy（目标代理）**；
2. **Target proxy 终止客户端会话** —— 对 HTTPs，你**在这一阶段部署你的证书**、**定义后端主机**、**定义路径规则**。**URL map 提供第 7 层路由**并**把客户端请求导向适当的 backend service**；
3. **Backend services** 可以是**计算实例的 managed instance groups (MIGs)**，或**容器化工作负载的 network endpoint groups (NEGs)**。**服务实例的容量和健康状态也在此确定**；
4. **Cloud CDN** 被启用以缓存内容提升性能。你可**设置防火墙规则**控制进出后端的流量；
5. **内部负载均衡的设置方式相同** —— 你**仍有 forwarding rule，但它直接指向 backend service**。**转发规则包含虚拟 IP 地址、协议，以及最多五个端口**。

> [!note] 记忆锚点：外部 vs 内部 LB 的配置差异
> **外部**：`VIP(forwarding rule) → target proxy → URL map → backend service`
> **内部**：`VIP(forwarding rule) → backend service`（**没有 target proxy / URL map**，因为是第 4 层）
> **内部转发规则的端口上限：5 个。**

#### How to Secure Your Application with Cloud Load Balancing（p150）

**最佳实践：到处跑 SSL（run SSL everywhere）**。用 HTTPS 和 SSL proxy 负载均衡，你可以使用 **managed certs（托管证书）** —— **Google 负责 SSL 证书生命周期的供给和管理**。

| 安全能力 | 说明 |
|---|---|
| **多证书** | Cloud Load Balancing **支持多个 SSL 证书**，使你**用同一个负载均衡器 IP 地址和端口服务多个域名** |
| **L3/L4 防护** | 它**在 Google 的全球负载均衡基础设施上吸收并消解第 3 层和第 4 层的容量型攻击（volumetric attacks）** |
| **L3-L7 防护** | 此外，用 **Cloud Armor** 你可**防护第 3 层到第 7 层的应用级攻击** |
| **身份认证** | 通过使用 **Identity-Aware Proxy（IAP）和防火墙**，你可**对后端服务的访问进行认证和授权** |

#### How to Choose the Right Load-Balancing Option（p151）

- 决定哪种负载均衡选项适合你的用例时，**考虑这些因素：内部 vs 外部、全球 vs 区域、以及流量类型（HTTPs、TLS 或 UDP）**。
- 若你想**降低延迟、提升性能、增强安全性并降低后端系统的成本** → 看 Cloud Load Balancing。
- **它只需几次点击就能轻松部署 —— 简单地设置与全球 VIP 关联的前端和后端，就好了。**

> [!info] 建议复习原书图表：第 152 页（整页大图，无正文）
> 核心结论：**p152 是负载均衡选型决策树大图**。三个分叉轴：**internal vs external → global vs regional → 流量类型（HTTPS / TLS / UDP）**。
> 记住这个"三轴决策"，比背具体产品名更有用。

### Cloud CDN（p153）

> [!tip] 定位
> **问题背景**：不管你的应用或网站做什么，**你的用户很可能分布在不同位置，且不一定离你的服务器很近** → 这意味着**请求要跨越公共 Internet 长途跋涉**，导致**不一致、有时令人沮丧的用户体验** → 这就是 Cloud CDN 的用武之地。
> **定义**：**Cloud CDN = 内容分发网络**，**用 Google 的全球边缘网络**把内容**尽可能带到离用户更近的地方**，从而**加速你的 Web 和视频内容投递**。结果是**延迟、成本和后端服务器负载都降低**，使**扩展到数百万用户更容易**。
> **关键特性**：**Global anycast IP 提供单一 IP 实现全球覆盖** —— 使 GCP **自动把用户路由到最近的边缘缓存**，并**避免可能影响可用性的 DNS 传播延迟**。它**支持端到端 HTTP/2** 以及**从客户端到缓存的 QUIC 协议**。（**QUIC 是基于 UDP 的多路复用流传输**，**降低延迟**，非常适合**有损的移动网络**。）

#### How Does Cloud CDN Work?（p153）

**完整机制（必背）**：

| 步骤 | 说明 |
|---|---|
| **1. 边缘接入** | 用户向你的网站/应用发请求 → 请求被**路由到最近的 Google 边缘节点**（**我们有超过 120 个！**）以实现快速可靠的流量流动。从那里请求被**路由到全球 HTTPS 负载均衡器**，再到后端/源站 |
| **2. 缓存命中** | 启用 Cloud CDN 后，**内容直接从缓存提供** —— 缓存是**一组存储和管理可缓存内容的服务器**，使将来对该内容的请求能被更快地服务 |
| **3. 缓存内容** | 缓存内容是**可缓存 Web 资产（JavaScript、CSS）、图片、视频以及存储在源站服务器上的其他内容**的副本 |
| **4. 缓存策略** | 当你使用**推荐的 "cache mode" 缓存所有静态内容**时，Cloud CDN 会**自动缓存这些内容**。若你需要更多控制，可以**通过在响应上设置 HTTP header 来指导 Cloud CDN**。你也可以**强制缓存所有内容** —— 但要知道**这会忽略 Cache-Control 响应头中的 "private"、"no-store" 或 "no-cache" 指令** |
| **5. Cache key** | 当请求被 Cloud CDN 接收时，它**用 cache key 查找缓存内容**。**cache key 通常是 URI**，但你**可以自定义 cache key 以移除协议、主机或查询字符串** |
| **6. Cache hit 缓存命中** | 若在 Cloud CDN 缓存中找到缓存响应 → **从缓存取出响应发给用户**，这称为 **cache hit**。发生 cache hit 时，Cloud CDN **按其 cache key 查找内容并直接响应用户**，**缩短往返时间**并**降低源站服务器负载** |
| **7. Cache miss 缓存未命中** | **某内容首次被请求时**，Cloud CDN **无法从缓存满足请求**，因为它缓存里没有 —— 这称为 **cache miss**。发生 cache miss 时，Cloud CDN **可能尝试从附近的缓存获取内容**；**若附近缓存有该内容**，它通过 **cache-to-cache fill（缓存到缓存填充）** 把它发给第一个缓存；**否则就直接把请求发给源站服务器** |
| **8. TTL 过期** | **对象在缓存中的最大生命周期由 TTL（time-to-live）定义**，TTL 由**每个 HTTP 响应的缓存指令或 cache mode 设置**。**TTL 到期时，内容被逐出缓存** |

#### How to Use Cloud CDN（p153）

- 你可以通过 **gcloud CLI、Cloud Console 或 API** 设置 Cloud CDN。
- 因为 **Cloud CDN 使用 Cloud Load Balancing 提供路由、健康检查和 anycast IP 支持**，所以它**可以很容易地通过在设置后端或源站时勾选一个复选框来启用**。
- **配合 Cloud Storage**：Cloud CDN 让用 Cloud Storage 提供 Web 和媒体内容变得容易 —— 你只需**把内容上传到 Cloud Storage bucket、设置好负载均衡器、启用缓存**。
- **混合架构**：为支持**跨云和本地的混合架构**，**Cloud CDN 和 HTTP(S) Load Balancing 也支持外部后端（external backends）**。

#### Security（p153）

- **数据从 Cloud Load Balancing 到后端是静态加密和传输加密**，实现端到端加密；
- 你可以**以编程方式对 URL 和 cookie 签名**，**把视频片段的访问限制为仅授权用户**。**签名在 CDN 边缘被校验，未授权请求就在那里被阻断**；
- 在更广的层面，你可以**用 Google 托管证书免费启用 SSL**。

> [!note] 关键数字：120+ 边缘节点
> p153 说 "we have over 120 of these!"（**超过 120 个 Google 边缘节点**）。
> 结合 p137 的 **146 个网络边缘位置和 CDN**、p139 的 **100+ PoP** —— 这几个数字都指向同一类基础设施，但统计口径不同（边缘节点 / 边缘位置 / PoP）。**别当成同一个数字来背。**

### Cloud NAT（p155）

> [!tip] 定位
> **出发点**：为了安全，**最佳实践是限制你网络中公网 IP 地址的数量**。在 GCP 中，**Cloud NAT（网络地址转换）让某些没有外部 IP 地址的资源创建到 Internet 的出站连接**。

**Cloud NAT 为以下资源提供出站连通性**：

- 没有外部 IP 地址的 **Compute Engine VM 实例**；
- **私有 GKE 集群**；
- 通过 **Serverless VPC Access** 的 **Cloud Run 实例**；
- 通过 **Serverless VPC Access** 的 **Cloud Functions 实例**；
- 通过 **Serverless VPC Access** 的 **App Engine standard environment 实例**。

#### How Is Cloud NAT Different from Typical NAT Proxies?（p155）

- **Cloud NAT 是一个分布式的、软件定义的托管服务**，**不基于代理 VM 或设备**。
- **这种无代理（proxy-less）架构意味着更高的可扩展性（没有单一瓶颈点）和更低的延迟**。
- Cloud NAT **配置驱动你的 VPC 网络的 Andromeda 软件**，使其**为没有外部 IP 地址的 VM 提供源网络地址转换（SNAT）**；它**也仅为已建立的入站响应数据包提供目标网络地址转换（DNAT）**。

#### Benefits of Using Cloud NAT（p155）

| 维度 | 要点 |
|---|---|
| **Security 安全性** | 帮你**减少每台 VM 都需要各自外部 IP 地址的必要**。**受出网防火墙规则约束**，没有外部 IP 的 VM **可以访问 Internet 上的目的地** |
| **Availability 可用性** | 因为 Cloud NAT 是**分布式软件定义的托管服务**，它**不依赖你项目中的任何 VM 或单一物理网关设备**。你在 **Cloud Router 上配置一个 NAT 网关**，**Cloud Router 为 NAT 提供控制平面**，**保存你指定的配置参数** |
| **Scalability 可扩展性** | Cloud NAT 可**配置为自动扩缩它使用的 NAT IP 地址数量**，并**支持属于 managed instance groups 的 VM**（**包括启用了 autoscaling 的**） |
| **Performance 性能** | **Cloud NAT 不会降低每 VM 的网络带宽**，因为它**由 Google 的 Andromeda 软件定义网络实现** |

#### NAT Rules（p155）

- **NAT rules 特性**让你**创建访问规则，定义 Cloud NAT 如何被用于连接 Internet**。
- **NAT rules 支持基于目的地址的源 NAT（source NAT based on destination address）**。
- **默认行为**：当你配置一个**不带 NAT rules 的 NAT 网关**时，**使用该网关的 VM 使用同一组 NAT IP 地址去访问所有 Internet 地址**。
- **需要更多控制时**：可添加 NAT rules。**一条 NAT rule 定义一个匹配条件（match condition）和一个对应的动作（action）**。指定 NAT rules 后，**每个数据包都会与每条 NAT rule 进行匹配**；**若数据包匹配规则中设定的条件，则执行该匹配对应的动作**。

#### Basic Cloud NAT Configuration Examples（p155）

- **例子 1（east）**：图中的 NAT 网关被配置为**支持 subnet-1 中没有外部 IP 的 VM 访问 Internet**。这些 VM 可以使用**网关的主内部 IP 地址**，或**来自 subnet-1 主 IP 地址范围 `10.240.0.0/16` 的一个 alias IP 范围**向 Internet 发送流量。
- **反例**：**一个网络接口没有外部 IP 地址、且主内部 IP 地址位于 subnet-2 的 VM 无法访问 Internet**。
- **例子 2（Europe/west）**：NAT 网关 Europe 被配置为应用于 west region 中 **subnet-3 的主 IP 地址范围**，允许**网络接口没有外部 IP 地址的 VM** 用**其主内部 IP 地址或来自 subnet-3 主 IP 地址范围 `192.168.1.0/24` 的 alias IP 范围**向 Internet 发送流量。

> [!warning] 关键限制（原文明确，易错）
> **要为所有容器和 GKE 节点启用 NAT，你必须选择子网的所有 IP 地址范围作为 NAT 候选。**
> **不可能只为子网中的特定容器启用 NAT。**
> 也就是说 NAT 的粒度是**子网级**，不是容器级。

### Network Intelligence Center（p157）

> [!tip] 定位
> 你需要**对你的云平台的可见性**才能监控和排查它。**Network Intelligence Center 用单一控制台提供这种可见性**，用于 **GCP 网络的可观测性、监控和排障**。

**当前有四个模块**：

| 模块 | 作用 |
|---|---|
| **Network Topology 网络拓扑** | 帮你**可视化你的网络拓扑**，包括 **VPC 到本地、到 Internet 的连接**以及**相关指标** |
| **Connectivity Tests 连通性测试** | 提供**静态和动态的网络连通性测试**，用于**配置和数据平面的可达性**，以**验证数据包是否真的能通过** |
| **Performance Dashboard 性能仪表盘** | 显示**你正在使用的 zone 与 region 之间的丢包和延迟** |
| **Firewall Insights 防火墙洞察** | 显示**你的 VPC 防火墙规则的使用情况**，并使你**能够优化它们的配置** |

**Network Topology 详解**：

- 从 **Google 基础设施收集实时遥测和配置数据**，用它们帮你**可视化你的资源**；
- 捕获**配置信息、指标和日志**等元素，以**推断一个项目中或跨多个项目的资源之间的关系**；
- 收集完每个元素后，Network Topology **把它们组合起来生成一个代表你的部署的图**；
- 用这个图，你可以**快速查看拓扑并分析部署的性能**，而**无需配置任何 agent、翻查多个日志或使用第三方工具**。

**Connectivity Tests 详解**：

- 让你**检查网络中端点之间的连通性**。它**分析你的配置，并在某些情况下执行运行时验证**。
- **配置分析**：Connectivity Tests **模拟一个数据包进出你的 VPC 网络、Cloud VPN 隧道或 VLAN 附件的预期入站和出站转发路径**。
- **运行时验证**：对某些连通场景，它还**在数据平面上发送数据包以验证连通性**，并提供**延迟和丢包的基线诊断**。

**Performance Dashboard 详解**：

- 让你**看到整个 GCP 网络的性能**，以及**你项目资源的性能**。它**收集并显示丢包和延迟指标**。
- **价值**：有了这些性能监控能力，你可以**区分"你的应用中的问题"和"底层 GCP 网络中的问题"**；你还可以**调试历史性的网络性能问题**。

**Firewall Insights 详解**：让你**更好地理解并安全地优化你的防火墙配置**。它提供**包含防火墙使用情况和各条防火墙规则对你的 VPC 网络影响的报告**。

### Traffic Director 服务网格（p159）

> [!tip] 定位
> **问题背景**：若你的应用以微服务架构部署，你很可能熟悉随之而来的网络挑战。
> **Traffic Director 帮你在全球服务网格（global service mesh）中运行微服务**。**网格替你的微服务处理网络问题**，使你能**专注于业务逻辑和应用代码**。
> **这种"应用逻辑与网络逻辑的分离"**帮你**提升开发速度、增加服务可用性、并在组织中引入现代 DevOps 实践**。

#### How Does a Typical Service Mesh Work in Kubernetes?（p159）

在典型服务网格中，你把服务部署到 Kubernetes 集群：

1. **每个服务的 Pod 都有一个专用代理（通常是 Envoy）**作为 **sidecar 容器**与应用容器**并排运行**；
2. **每个 sidecar 代理与安装在集群中的网络基础设施（一个 control plane）通信**。**控制平面告诉 sidecar 代理关于服务网格中的服务、端点和策略**；
3. 当 **Pod 发送或接收请求**时，**请求被该 Pod 的 sidecar 代理拦截**。**sidecar 代理处理该请求**，例如**把它发往预期的目的地**。

**核心收益**：这个模型让你**把网络逻辑从应用代码中移出去** —— 你**专注于交付业务价值**，而**让服务网格基础设施负责应用网络**。

#### How Is Traffic Director Different?（p159）

Traffic Director 的工作方式**与典型服务网格模型相似，但在几个非常关键的方面不同**。它提供：

| 差异 | 说明 |
|---|---|
| **全托管、高可用控制平面** | **你不安装它，它不运行在你的集群里，你也不需要维护它**。**Google Cloud 以生产级 SLO 为你管理这一切** |
| **全球负载均衡** | 带**容量和健康感知以及故障转移** |
| **集成安全** | 支持**零信任安全姿态（zero-trust security posture）** |
| **可观测性** | **丰富的控制平面和数据平面可观测特性** |
| **多环境支持** | 支持**跨多集群 Kubernetes、混合云、VM、gRPC 服务等**的多环境服务网格 |

**工作方式**：**Traffic Director 是控制平面**，**K8s 集群中各个带 sidecar 代理的服务连接到 Traffic Director**。**Traffic Director 提供代理路由请求所需的信息**。

**Multicluster Kubernetes 示例**：它为美国和欧洲的 K8s 集群提供**托管的、全球的控制平面**。**一个集群中的服务可以与另一个集群中的服务对话**；你甚至可以有**由多个集群中的 Pod 组成的服务**。借助 **Traffic Director 基于邻近度的全球负载均衡**，**发往 Service B 的请求会去到地理上最近、能够服务该请求的 Pod**。你还能获得**无缝故障转移** —— 若某 Pod 宕机，请求**自动故障转移到另一个能服务该请求的 Pod**，**即使该 Pod 在不同的 K8s 集群中**。

#### How Does Traffic Director Support Proxy-less gRPC and VMs?（p160）

**Virtual machines（虚拟机）**：

- Traffic Director **为基于 VM 的工作负载解决应用网络问题**，**与基于 Kubernetes 的工作负载并存**。
- 你只需**给你的 Compute Engine VM 实例模板加一个 flag**，**Google 就无缝地处理基础设施搭建** —— 包括**安装和配置提供应用网络能力的代理**。
- **例子**：流量**经 External HTTP(S) Load Balancing 进入你的部署**，到一个 region 的 K8s 集群中的服务，然后**可以被路由到完全不同的另一个 region 中某台 VM 上的另一个服务**。

**gRPC（无代理）**：

- 有了 Traffic Director，你可以**轻松地把服务发现、负载均衡和流量管理等应用网络能力直接带到你的 gRPC 应用中**。
- **这种功能原生发生在 gRPC 里**，**因此不需要服务代理** —— **这就是为什么它们被称为 proxy-less（无代理）gRPC 应用**。

#### How Does Traffic Director Work Across Hybrid and Multicloud Environments?（p160-p161）

- 无论你的服务在 **GCP、本地、其他云，或所有这些地方**，**你的基本应用网络挑战是一样的**：**你如何把流量送到这些服务？这些服务之间如何通信？**
- **Traffic Director 可以把流量从运行在 GCP 的服务路由到运行在另一个公有云的服务，以及运行在本地数据中心的服务**。
- 服务可以使用 **Envoy 作为 sidecar 代理**，或作为**无代理 gRPC 服务**。
- 使用 Traffic Director 时，你可以**把请求发往 GCP 之外的目的地**。这使你能够**用 Cloud Interconnect 或 Cloud VPN 私密地把流量从 GCP 内部的服务路由到其他环境的服务或网关**；你也可以**把请求路由到通过公共 Internet 可达的外部服务**。

#### Ingress and gateways（p161）

**问题**：很多用例中，你需要处理**来自未被 Traffic Director 配置的客户端的流量**。例如：你可能需要**把公共 Internet 流量引入（ingress）你的微服务**；你也可能想**把一个负载均衡器配置为反向代理**，**在把流量发往目的地之前先处理来自客户端的流量**。

**解法**：这种情况下，**Traffic Director 与 Cloud Load Balancing 配合提供托管的 ingress 体验**。你**设置一个外部或内部负载均衡器**，然后**配置该负载均衡器把流量发往你的微服务**。

| 客户端类型 | 走什么 |
|---|---|
| **公共 Internet 客户端** | 通过 **External HTTP(S) Load Balancing** 访问你的服务 |
| **位于你的 VPC 网络上的客户端**（如微服务） | 用 **Internal HTTP(S) Load Balancing** 访问你的服务 |

**Gateway（网关）**：某些用例下，你可能想**设置 Traffic Director 来配置一个网关**。**这个网关本质上是一个反向代理，通常是运行在一台或多台 VM 上的 Envoy**，它**监听入站请求、处理它们并把它们发往目的地**。**目的地可以是任何 GCP region 或 GKE 集群**，甚至可以**是一个通过使用混合连通性从 GCP 可达的、GCP 之外的目的地**。

### Service Directory 服务目录（p163）

> [!tip] 定位
> **问题背景**：多数企业有大量**部署在不同云和本地环境中的异构服务**。**查找、发布和连接这些服务很复杂**，但为了**部署速度、安全性和可扩展性**，这件事**又必须做** → **这就是 Service Directory 的用武之地**。
> **定义**：**Service Directory = 用于发现、发布和连接服务的全托管平台，无论环境如何**。它在**单一位置提供你所有服务的实时信息**，使你能**规模化地进行服务清单管理** —— **无论你有几个服务端点还是几千个**。

#### Why Service Directory?（p163）

**问题演进**：想象你在构建一个简单的 API，你的代码需要调用某个其他应用。**当端点信息保持静态时**，你可以**把这些位置硬编码进代码**，或**存在一个小配置文件里**。**然而有了微服务和多云**，**这个问题变得难以处理得多** —— 因为**实例、服务和环境都可能变化**。

**Service Directory 的解法**：**每个服务实例都注册到 Service Directory**，在那里它**立即反映到 DNS**，并且**无论其实现和环境如何，都可以用 HTTP/gRPC 查询**。你可以**创建一个跨环境通用的服务名**、**让服务通过 DNS 可用**、并**基于网络、项目和服务账号的 IAM 角色对服务应用访问控制**。

**Service Directory 解决的四个问题**：

| 问题 | Service Directory 的解法 |
|---|---|
| **Interoperability 互操作性** | 它是一个**跨 GCP、多云和本地的通用命名服务**。你可以**在这些环境之间迁移服务，而仍然使用同一个服务名来注册和解析端点** |
| **Service management 服务管理** | 它是**托管服务**。你的组织**不必操心维护自己的服务注册表时的高可用、冗余、扩缩或维护问题** |
| **Access control 访问控制** | 你可以**用 IAM 控制谁可以注册和解析你的服务**。把 Service Directory 角色**分配给团队、服务账号和组织** |
| **Limitations of pure DNS 纯 DNS 的局限** | **DNS 解析器在遵守 TTL 和缓存方面可能不可靠、无法处理更大的记录大小、也没有简便的方式向用户提供服务元数据**。除 DNS 支持外，Service Directory **还提供 HTTP 和 gRPC API 来查询和解析服务** |

#### How Service Directory Works with Load Balancer（p163）

**四步**：

1. 在 Service Directory 中，**负载均衡器被注册为每个服务的提供者（provider）**；
2. 客户端**通过 Service Directory 执行服务查找（service lookup）**；
3. **Service Directory 返回负载均衡器地址**；
4. 客户端**通过负载均衡器调用该服务**。

#### Using Cloud DNS with Service Directory（p163）

- Cloud DNS **除公共 DNS zone 外，还为 GCP 上的私有网络提供托管的内部 DNS 方案**。**私有 DNS zone** 使你能够**在内部命名你的 VM 实例、负载均衡器或其他资源**。**对这些私有 DNS zone 的 DNS 查询被限制在你的私有网络内**。

**用 Service Directory zone 让服务名可通过 DNS 查询获得（四步）**：

1. **端点直接用 Service Directory API 注册到 Service Directory** —— 这**对 GCP 和非 GCP 服务都可以做**；
2. **外部和内部客户端都能查找这些服务**；
3. 要启用 DNS 请求，**在 Cloud DNS 中创建一个 Service Directory zone**，**关联到一个 Service Directory namespace**；
4. **内部客户端可以通过 DNS、HTTP 或 gRPC 解析该服务**；**外部客户端（不在私有网络上的客户端）必须使用 HTTP 或 gRPC 来解析服务名**。

> [!warning] 易错点：外部客户端不能用 DNS 解析 Service Directory 服务名
> **内部客户端：DNS / HTTP / gRPC 都行**；**外部客户端：只能 HTTP 或 gRPC**。
> 原因是私有 DNS zone 的查询被限制在私有网络内。

### 网络能力总览：Connect / Scale / Secure / Optimize / Modernize（p165-p166）

> [!abstract] 本章结论章：五个动词 × 服务映射（**必背**）

#### Connect 连接（p165）

| 服务 | 在示例（Company X）中的作用 |
|---|---|
| **Hybrid Connectivity** | Company X 有本地环境（生产网 + 开发网），想与 GCP 连接。可用 **Cloud Interconnect**（专用连接）或 **Cloud VPN**（IPsec 安全隧道）。**两者都行，选择取决于需要多少带宽**；**更高带宽、更多数据 → 推荐 dedicated interconnect**。**Cloud Router** 帮助启用本地环境与 GCP VPC 之间的**动态路由**。若有多个网络/位置，也可用 **Network Connectivity Center** 用 Google 网络作为 WAN 连接 GCP 之外的不同企业站点 |
| **VPC** | 把所有资源部署在 VPC 中。若要求 **Prod 与 Dev 环境隔离** → 团队需要 **Shared VPC**，它**允许把多个项目的资源连接到一个公共 VPC 网络**，使它们**能用该网络的内网 IP 安全高效地通信** |
| **Cloud DNS** | 用 Cloud DNS 管理：**公共和私有 DNS zone**；**VPC 内和 Internet 上的公共/私有 IP**；**DNS peering**；**Forwarding**；**Split horizons**；**DNSSEC（用于 DNS 安全）** |

#### Scale 扩展（p165）

| 服务 | 要点 |
|---|---|
| **Cloud Load Balancing** | **在 Compute Engine 上快速扩展应用 —— 无需预热（no pre-warming needed）**。**在单个或多个 region 内（并靠近用户）分发负载均衡的计算资源**，同时满足高可用要求。可以把资源放在**单一 anycast IP** 之后，**用智能自动扩缩上下伸缩**，并**与 Cloud CDN 集成** |
| **Cloud CDN** | 用 **Google 全球分布的边缘缓存**加速从 Compute Engine 提供的网站和应用的内容投递。**降低网络延迟、卸载源站流量、降低服务成本**。**一旦你设置好 HTTP(S) 负载均衡，用一个复选框就能启用 Cloud CDN** |

#### Secure 保护（p165-p166）

| 服务 | 要点 |
|---|---|
| **Firewall Rules** | 让你**基于你指定的配置允许或拒绝对 VM 实例的进出连接**。**每个 VPC 网络都充当分布式防火墙**；**规则在网络级定义，连接在按实例基础上被允许或拒绝**；**防火墙规则不仅存在于实例与其他网络之间，也存在于同一网络内的各个实例之间** |
| **Cloud Armor** | **与 HTTP(S) 负载均衡器并肩工作**，提供**对基础设施 DDoS 攻击的内建防御**。特性包括：**基于 IP 和基于地理位置的访问控制**、**支持混合和多云部署**、**预配置的 WAF 规则**、**命名 IP 列表（named IP lists）** |
| **Packet Mirroring** | **克隆 VPC 网络中特定实例的流量并转发以供检查**；**捕获所有流量（入站和出站）和数据包数据，包括 payload 和 header**；**镜像发生在 VM 实例上而非网络上，因此只消耗 VM 上额外的带宽** |
| **Cloud NAT** | **让某些没有外部 IP 地址的资源创建到 Internet 的出站连接** |
| **Cloud IAP** | **帮你不借助 VPN 就能从不信任的网络工作**。**校验用户身份**并**使用上下文来判断是否应授予用户访问权限**。**用身份和上下文来保护对你的本地和云上应用的访问** |

#### Optimize 优化（p166）

| 服务 | 要点 |
|---|---|
| **Network Service Tiers** | **Premium Tier 用 Google 低延迟、高可靠的全球网络**投递流量；**Standard Tier 通过 Internet 路由**。**选 Premium 为性能，选 Standard 为低成本替代** |
| **Network Intelligence Center** | 为 **GCP 网络的可观测性、监控和排障提供单一控制台** |

#### Modernize 现代化（p166）

| 服务 | 要点 |
|---|---|
| **GKE Networking（+ Anthos 本地）** | 使用 GKE 时，**Kubernetes 和 GCP 会根据你 Kubernetes 部署的声明式模型和你在 GCP 上的集群配置，动态地在每个节点上配置 IP 过滤规则、路由表和防火墙规则** |
| **Traffic Director** | 帮你**在全球服务网格中运行微服务（在你的集群之外）**。**应用逻辑与网络逻辑的分离**帮你**提升开发速度、增加服务可用性、引入现代 DevOps 实践** |
| **Service Directory** | **用于发现、发布和连接服务的平台，无论环境如何**。在**单一位置提供所有服务的实时信息**，使你能**规模化进行服务清单管理** |

> [!question] 第 6 章自测
> 1. GCP 网络的两个自研底座是什么？Jupiter 的对分带宽数字和两个类比？
> 2. Region 和 Zone 的定义？"不共命运"指什么？
> 3. Google 网络基础设施的三种网络类型？跨 region 访问 GCS 会不会出 Google 骨干？
> 4. 五个动词（Connect/Scale/Secure/Optimize/Modernize）各包含哪些能力？
> 5. Premium Tier vs Standard Tier：路径、IP 支持、强制场景、出口行为、价格？
> 6. 服务等级是按什么粒度选的？不确定时选哪个？
> 7. Dedicated Interconnect 和 Partner Interconnect 的带宽区间？Cloud VPN 的 HA SLA？
> 8. Network Connectivity Center 的模型和三种 spoke 类型？
> 9. Direct Peering 是不是推荐方案？访问 GCP 的推荐方法是什么？
> 10. VPC 的三个反直觉特性？
> 11. Shared VPC 的 host project / service project 关系？
> 12. VPC Network Peering 相比外部 IP 或 VPN 的三个好处？
> 13. Packet Mirroring 的源和目的地各是什么？副作用是什么？
> 14. DNS 解析的 6 步？Cloud DNS 与 Google Public DNS (8.8.8.8) 的区别？
> 15. Cloud DNS 的 7 项能力（含 DNSSEC、split horizon、DNS peering）？
> 16. 入站/出站 DNS 转发各解决什么问题？Hub-and-Spoke 解决什么问题？
> 17. Cloud Load Balancing 支持的协议类型？QPS 能力？
> 18. 外部 LB 和内部 LB 的配置链差异？内部转发规则最多几个端口？
> 19. 用 LB 保护应用的四项措施？
> 20. Cloud CDN 的 cache hit / cache miss / cache-to-cache fill / TTL 机制？边缘节点数量？
> 21. 强制缓存所有内容会忽略哪些 Cache-Control 指令？
> 22. Cloud NAT 为哪些资源提供出站？与典型 NAT 代理的三点区别？四大收益？
> 23. NAT 的粒度限制是什么（能为特定容器启用吗）？
> 24. Network Intelligence Center 的四个模块？
> 25. 典型服务网格（sidecar + control plane）如何工作？Traffic Director 的 5 点不同？
> 26. 什么是 proxy-less gRPC？
> 27. Service Directory 解决的 4 个问题？与 LB 配合的 4 步？外部客户端能用什么解析？

## Chapter 7: Data Science, Machine Learning, and Artificial Intelligence（p168）

> [!abstract] 本章主线
> **数据科学的目的是实现更好的决策**。数据科学家开发技术以**系统地从数据中推导洞察**。作为数据科学家，你想要**快速、交互式地分析大型数据集**，然后**分享你的工作、传达你的洞察、并把模型投产**。
> 这个过程涉及**若干关键步骤**，在企业中**由不同职能执行**，但**也可以由一个人端到端完成** —— **取决于团队的规模和成熟度**。
>
> **六阶段工作流（p169，必背）**：`Data Engineering 数据工程 → Data Analysis 数据分析 → Model Development 模型开发 → ML Engineering ML 工程 → Insights Activation 洞察激活 → Orchestration 编排`。
> p205 会用这同一套六阶段再跑一遍，逐条映射到 GCP 工具。
>
> **AI 服务三层选型（p173，全书 AI 部分的总纲）**：
> **Prepackaged AI Solutions / Pretrained APIs（零 ML 门槛）→ BigQuery ML（数据已在 BigQuery + 用户会 SQL）→ Vertex AI（要自己写模型代码）**。

### 数据科学工作流的六个阶段（p169-p181）

> [!tip] p169 的六条定义（先背这一版）

| 阶段 | 定义 |
|---|---|
| **Data Engineering 数据工程** | **摄取、处理和分析**来自各种来源的**实时或批数据**，使数据**更有用、更可访问**。这一步中，**数据湖和数据仓库**赋能团队**安全且经济高效地摄取、存储和分析大量多样的、全保真（full-fidelity）的数据** |
| **Data Analysis 数据分析** | 以**一致且可共享的方式**执行**数据探索、处理和分析** |
| **Model Development 模型开发** | **在特征工程之后**，**训练你的模型**，然后**评估它**看它表现得有多好 |
| **ML Engineering ML 工程** | **部署模型、提供服务，然后持续监控**以确保它**持续按需要的方式表现** |
| **Insights Activation 洞察激活** | 用**从数据中得到的洞察**来**做出更好的业务决策、影响消费者决策、并为应用提供动力** |
| **Orchestration 编排** | 把**流水线、调度和 CI/CD** 应用到你的 ML 模型上 |

> 除为这些基础步骤提供方案外，**GCP 还为复杂任务提供预构建的 AI 服务**（如 **item matching 商品匹配**和 **document form parsing 文档表单解析**），因为**你不会想一切都从零开始造**。

#### Data Engineering（p170）

- **最大的错失机会**来自**那些没有被变得可用于进一步分析的数据**。数据工程为下游系统**奠定关键基础**，涉及**数据的传输（transporting）、塑形（shaping）和丰富（enriching）**，以使其**可用且可访问**。
- **两个术语**：**Data ingestion（数据摄取）= 把数据从一个地方移到另一个地方**；**Data preparation（数据准备）= 消费之前进行转换、增强或丰富的过程**。
- **本阶段常见挑战**：**全球可扩展性、高吞吐、实时访问、健壮性**。

> [!warning] 原文语病标注（p171）
> p171 首句原文为："Data engineering typically falls under the responsibility of data engineers **is such a critical stage** in the overall practice of making data useful."
> **该句语法不通**（缺关系词，应为 "…data engineers, **and** is such a critical stage…" 之类）。
> **意思清楚：数据工程通常由数据工程师负责，是"让数据有用"这一整体实践中极为关键的一环。** 属排版/编辑错误，不影响理解。

#### Data Analysis（p170-p171）

- 这一步包括**数据探索、处理和分析**。**从描述性统计到可视化**，数据分析是**数据的价值开始显现**的地方。
- **数据探索**是**高度迭代的过程**，涉及**在洞察通过可视化或简单的 group-by、order-by 操作显现之前，通过数据预处理对数据进行切分（slicing and dicing）**。
- **本阶段的标志**：**数据科学家可能还不知道该对数据提哪些问题**。在这个**有些难以捉摸（ephemeral）的阶段**，数据分析师或科学家**可能已经发现了一些 "aha moments"，但还没有分享它们**。**一旦洞察被分享，流程就进入 Insights Activation 阶段**。
- **负责人**：通常是**数据分析师和数据科学家**，他们承担**理解数据和可能获得的洞察的第一阶段**。

#### Model Development（p171）

- 这一阶段**机器学习开始提供从数据中解锁价值的新方式**。
- **实验（Experimentation）是这里的强主题** —— 数据科学家希望**加快模型之间的迭代速度**，而**不必操心基础设施开销**，也**不必在"数据分析工具"和"用 MLOps 投产模型的工具"之间来回切换上下文**。
- **MLOps 定义（p171，必背）**：**MLOps 是现代、良好工程的 ML 服务的行业术语**，具备**可扩展性、监控、可靠性、自动化 CI/CD** 以及**许多其他特性和功能**。
- 虽然**模型训练是本阶段的一大步**，但**特征工程、特征存储（feature store）、ML 元数据、模型注册表（model registry）和模型评估**是**有效且持续的 ML 开发所需的补充步骤**。
- **负责人**：**数据科学家 + ML 工程师**。

#### ML Engineering（p171）

- 一旦开发出令人满意的模型，下一步是**纳入良好工程化的应用生命周期的全部活动**，包括**测试、部署和监控**。**所有这些活动都应尽可能自动化和健壮**。
- **ML 工程师在这里登场**来**部署和扩展模型**，确保**模型能随消费量增长而扩展**。
- **为什么必须持续监控（原文论证，必背）**：
  > **在你把模型部署到生产之后，提供给模型做预测的输入数据经常会变化。当预测输入数据偏离模型训练所用的数据时，模型的性能可能恶化 —— 即使模型本身并没有改变。**
  > 这就是**模型漂移（drift）**，也是 Model Monitoring 存在的根本原因。

#### Insights Activation（p171）

- 这一步**你的数据开始对不同团队和流程变得有用**。
- 它可以**用图表、报表和告警影响业务决策**；也可以**影响客户决策**，如**提升使用量、降低流失（churn）**等指标。**其他应用和 API 也可以为用户的利益使用这些数据**。
- **参与者**：**开发者、BI 和分析师**都会参与，取决于用例。

#### Orchestration（p171）

- **我们讨论过的所有能力**提供了**现代数据科学方案的关键积木**，但**这些能力的实际应用需要编排**来**自动管理数据从一个服务到另一个服务的流动**。
- **这就是数据流水线、ML 流水线和 MLOps 的组合发挥作用的地方**。
- **有效的编排**能**减少可靠地从"数据摄取"走到"在生产中部署你的模型"所需的时间**，而且是以一种**让你能监控和理解你的 ML 系统**的方式。

### 如何选择 ML/AI 服务（p173）

> [!tip] 本章最重要的选型段落（p173，必背）
> 组织内许多角色在 ML 生命周期中扮演重要角色：**产品经理**（**只需键入自然语言查询就能从 BigQuery 拉取必要洞察**）、**数据科学家**（负责构建和验证模型的各个方面）、**ML 工程师**（负责让模型在生产系统中良好运行）。每个角色需求不同。
>
> **总原则（原文）**：因为**构建和维护高质量 ML 模型需要大量努力和 ML 专业知识**，一条**通用经验法则是：尽可能使用预训练模型或 AI 方案** —— 也就是说，**当它们适合你的用例时**。
> **决策树**：
> - 数据**是结构化的、在 BigQuery 里、且你的用户已经熟悉 SQL** → **BigQuery ML**
> - 你发现用例**需要自己写模型代码** → **Vertex AI 的 custom training 选项**

#### Prepackaged AI Solutions 预打包 AI 方案（p173）

**预训练 API 和预打包 AI 方案都可以在没有 ML 先验专业知识的情况下使用**。可直接使用的预打包方案：

| 方案 | 用途 |
|---|---|
| **Contact Center AI** | **创造丰富而自然的对话体验** |
| **Document AI** | **挖掘你的非结构化数据**（如**图片和 PDF**），用 **Google 计算机视觉（含 OCR）和自然语言处理（NLP）**使其可访问 |
| **Recommendations AI** | 用机器学习**为每个客户的倾向和偏好提供个性化推荐** |

#### Pretrained APIs 预训练 API（p173）

> **如果你没有任何训练数据来训练模型**，且你有一个**通用的非结构化数据用例**（如**视频、图像、文本或自然语言**），那么**预训练 API 会是你 AI/ML 项目的绝佳选择**。
> **预训练 API 在海量通用非结构化数据语料上训练**，**由 Google 构建、调优和维护** → **你不必操心创建和管理其背后的模型**。

#### BigQuery ML（p173）

- 若**你的训练数据在 BigQuery 中**且**你的用户最熟悉 SQL**，那么让你的数据分析师和科学家**在 BigQuery 中用 BigQuery ML 构建 ML 模型**就说得通。
- **前提**：你必须**确认 BigQuery ML 中可用的模型集合能匹配你要解决的问题**。
- **BigQuery ML 提供简单的 SQL 语句**来**在 BigQuery 界面内或通过 API 构建、训练和做预测**。

#### Vertex AI（p173）

> [!tip] 定位
> **Vertex AI 为数据科学和机器学习提供全托管的端到端平台**。**如果你需要用你自己的数据创建自己的自定义模型，那就用 Vertex AI**。
> Vertex AI 提供**两种训练模型的选项：AutoML 和 custom training**。

**AutoML vs Custom Training 的五条判据（p173，必背）**：

| 判据 | 选 AutoML | 选 Custom model |
|---|---|---|
| **Use case 用例** | 用例**符合受支持的 AutoML 产品**（涉及**图像、视频、文本、表格**等数据类型） | 若你的模型**接受混合输入类型**，如**图像 + 表格元数据**，则用 custom model |
| **Requirements 要求** | 无特殊要求 | 你**需要控制模型架构、框架或导出的模型资产**（例如你的模型**必须用 TensorFlow 或 PyTorch 构建**） |
| **Team expertise 团队专业性** | **团队构建自定义模型经验有限** → 先探索 AutoML | 团队 ML/AI 经验丰富 |
| **Team size 团队规模** | **数据科学和 ML 团队小** → AutoML 更合适，因为**自定义模型代码需要更多时间开发和维护** | 团队大 |
| **Prototyping 原型** | **想快速开发一个初始模型作为 baseline** → 用 AutoML；然后你再决定**是把这个 baseline 当生产模型，还是通过开发自己的自定义模型来改进它** | 已确定要自研 |

### Vertex AI 详解（p175-p179）

> [!tip] 定位（p175）
> 许多组织的 **ML 专业水平从新手到专家不等**，所以一个**既能帮新手建立专业能力、又能为专家提供无缝灵活环境**的平台，是**加速 AI 创新的好方式** —— **这就是 Vertex AI 的用武之地**。**它为不同模型类型、不同 ML 专业水平的 ML 工作流的每一步都提供工具**。
>
> **核心设计哲学（原文金句）**：
> "**ML is an inherently experimental discipline. It's called data science for a reason** — done properly, there's quite a bit of experimental method, hypothesis testing, and trial-and-error. As a science, then, **experimental rigor should be baked into the processes (and therefore tools)** that data scientists use. **That is the fundamental principle that Vertex AI is built on.**"
> **ML 本质上是实验性学科 → 实验的严谨性应该被内建进工具本身 —— 这正是 Vertex AI 的根基原则。**

#### End-to-End Model Creation in Vertex AI（p175）

**ML 工作流的顺序**：**定义你的预测任务 → 摄取数据 → 分析数据 → 转换数据 → 创建并训练模型 → 评估模型效率 → 优化它 → 最后部署它做预测**。**用 Vertex AI，你在一个中心位置获得所有这些活动的简化 ML 工作流**。

| 环节 | 要点 |
|---|---|
| **Managed datasets 托管数据集** | 帮助**简化数据准备**，包括**摄取、分析和转换**。你可以**从自己的电脑、Cloud Storage 或 BigQuery 上传数据**。上传后，你可以**直接在控制台内标注和注释数据** |
| **Model training 模型训练** | 提供 **AutoML 和 custom training** 两种选项 |
| **Model evaluation 模型评估** | 模型训练完成后，你可以**评估它、优化它**，甚至**用 Explainable AI 理解模型预测背后的信号** |
| **Model deployment 模型部署** | 满意后可**部署到 endpoint** 以服务**在线预测**，以及**表格和图像模型的离线预测**。该部署**包含模型以低延迟服务并随流量增长扩展所需的全部物理资源**。<br>**你可以用未部署的模型对海量批数据集做 batch predictions，并提供在线 endpoint 做低延迟预测** |
| **Predictions 预测** | 部署后，可用 **UI、CLI 或 SDK** 获取预测 |

#### What Does Vertex AI Include?（p175-p177）

**① No-code/low-code ML workflow（AutoML）**：

- **创建自定义模型最简单的方式是用 Vertex AI 中的 AutoML**。
- 若你的用例**属于受支持的预测类别**（如 **translation、vision、video、language、tables、forecast**），则**在写自己的自定义模型代码之前先用 AutoML**。
- **只需上传你的数据，Vertex AI 自动为用例找到最佳模型**。

**② Custom training ML workflow（自定义训练）**：

- 若你的 **ML 专家和数据科学家团队更愿意写自定义训练代码**，Vertex AI 提供一套工具。
- **容器支持**：Vertex AI **同时支持运行训练代码的自定义容器和预构建容器**。**预构建容器**支持常见 ML 框架，如 **PyTorch、TensorFlow、scikit-learn 和 XGBoost**。**对基于其他依赖、库和二进制的用例**，Vertex AI 支持**自定义容器**。
- **产物路径**：你**提供 Artifact Registry 中训练包的路径**，**模型输出制品存储在你选择的 Cloud Storage bucket 中**。
- **超参数调优**：运行自定义训练作业时，你还可以使用 Vertex 的**hyperparameter tuning 服务**。**超参数是支配模型训练过程的变量**，如 **batch size** 或**深度神经网络中隐藏层的数量**。在超参数调优作业中，**Vertex AI 用不同的超参数组合创建你的训练作业的 trials（试验），并在这系列 trials 中搜索最佳超参数组合**。
- **计算资源**：要跑训练你需要计算资源 —— **单节点**，或**用于分布式训练的多个 worker pools**。用 Vertex AI training，你**选择机器类型、CPU、磁盘类型、磁盘大小和希望用于训练作业的加速器**。

**③ 模型服务（p177）**：训练完成后，你需要**把训练好的模型作为 endpoint 提供预测服务**。在 Vertex AI 中，你可以**用受支持运行时的预构建容器服务模型做预测**，或**构建你自己的自定义容器并存储在 Artifact Registry**。

**④ MLOps workflow and tools**：

| 工具 | 作用 |
|---|---|
| **Model Monitoring** | 实现**对模型性能的主动监控**，让你**可视化随时间变化的漂移（drift）**、**把最新特征分布与基线比较**、并**设置告警阈值** |
| **ML Metadata** | **Vertex ML Metadata** 为你的 ML 工作流提供**制品（artifact）、血缘（lineage）和执行（execution）跟踪** |
| **Explainable AI** | Vertex AI 上的**全托管服务**，让你**为模型的预测生成 "feature attributions"（特征归因）或 "feature importance"（特征重要度）值**。**特征归因是一种可解释性方法，向你展示每个输入特征对模型预测的贡献有多大**，有助于**提升你对模型按预期运行的信心** |
| **Feature Store** | 通过**为整个组织构建和组织 ML 特征**，并让它们**易于高效地共享、发现和规模化服务**，**缩短 AI/ML 开发的周期时间** |

**⑤ Infrastructure services**：

- Vertex AI 提供**为深度学习应用预配置的 VM**。**Deep Learning VM images** 提供**无缝的 notebook 体验**，**集成支持 JupyterLab**。
- Deep Learning VM **针对性能、加速的模型开发和训练做了优化**，使**用常见 ML 框架（TensorFlow、PyTorch、scikit-learn 已预装）快速原型开发**成为可能。你还可以**按需轻松添加 Cloud GPU 和 Cloud TPU**。

#### AutoML in Vertex AI（p177）

> **AutoML 让开发者 —— 即使是 ML 专业知识有限的开发者 —— 也能以最小的努力，针对自己的数据和业务需求训练高质量的模型。**
> Vertex AI 中的 AutoML 支持常见数据类型：**图像、表格、文本和视频**。它提供**图形界面引导你走完端到端的 ML 生命周期**。**模型构建并部署后，你可以用 API 或客户端库做预测**。

#### AutoML Behind the Scenes（p177）

**价值主张**：**AutoML 确保过去需要数月完成的模型开发和训练任务，现在可以在数周甚至数天内完成**。通过**大量自动化**以及**每一步的护栏（guardrails）**，AutoML 帮你：

1. **轻松定义模型的特征和目标标签（target label）**；
2. **生成输入数据的统计信息**；
3. **自动训练模型**，含**自动化特征工程、模型选择和超参数调优**；
4. **在生产部署前评估模型行为**；
5. **一键部署模型**。

**背后的机制（p177，很有意思）**：

- **AutoML 自动搜索 Google 的 model zoo（模型库）**以**找到最适合你用例的模型**。
- **Vertex AI 编排监督学习任务以达成期望结果**。**算法和训练方法的具体细节会根据数据类型和用例而变化**。
- **机器学习的子类别很多**，各自解决不同问题、在不同约束下工作。
- **对小/简单的数据集，它应用线性、逻辑（logistic）模型；对更大的数据集，它选择高级的深度、集成（ensemble）方法**。

#### How Do I Work with AutoML in Vertex AI?（p179）

**七步实操流程（必背）**：

**1. Assess your use case 评估用例**：
你想要达成什么结果？你在处理什么类型的数据（**text、video、tabular、image**）？你有多少数据？你的预测任务是什么（**classification 分类、regression 回归、forecasting 预测、object detection 目标检测**）？

**2. Gather your data 收集数据**：
根据你想达成的结果，**确定训练和测试模型需要哪些数据**。

- **数据要足够**：虽然 AutoML 让你**能用更少的数据训练模型**，但**一般来说，训练数据越多，模型的准确性越好**。
- **数据集要捕捉你问题空间的多样性**：例如，若你要**把消费电子产品的照片分类**，**训练时模型接触到的消费电子产品种类越广**，它就越能**区分一款从未见过的新平板、手机或笔记本**。
- **选择相关特征**：**特征是模型用来识别模式以做预测的**，所以**必须与你的问题相关**。例如，要构建一个**预测信用卡交易是否欺诈**的模型，你需要构建一个包含**交易细节（买家、卖家、金额、日期时间、购买的商品）**的数据集。

**3. Prepare your data 准备数据**：确保数据**格式正确且有标签**。

- 在 Vertex AI 中添加数据：可从**你的电脑**导入，或从 **Cloud Storage** 导入，**格式需为 CSV 或 JSONL 且标签内联（labels inline）**；
- 若你的图像或文本数据**尚未被标注**，你可**上传未标注数据并用 Google Cloud Console 施加标注**。

**4. Train 训练**：设置参数并构建模型。**你的数据集包含 training、validation 和 testing 集**。**如果你不指定切分，Vertex AI 自动使用 80% 训练、10% 验证、10% 测试**。你也可以**手动定义切分**。

**5. Evaluate and test 评估与测试**：

> [!note] 核心考点：默认切分比例 + 两套评估指标（**必背**）

**默认数据集切分：80% 训练 / 10% 验证 / 10% 测试。**

**Model output（模型输出）**：
- **图像、文本、视频分类数据集**：模型输出**一系列数字**，表达**它把每个标签与该示例关联得多强**；
- **回归数据集**：模型输出是**一个新的预测值**；
- **表格预测（tabular forecasting）数据集**：模型输出是**带预测值的新列**。

**Performance metrics（性能指标）**：

| 模型类型 | 指标 |
|---|---|
| **Classification 分类模型** | 以 **true positives（真正例）、true negatives（真负例）、false positives（假正例）、false negatives（假负例）** 的形式展示预测结果。<br>**Precision 精确率**：**在所有被赋予某标签的测试示例中，有多少本就该被归到该标签**。<br>**Recall 召回率**：**在所有本应被赋予某标签的测试示例中，有多少实际被赋予了该标签**。<br>**根据你的用例，你可能想针对 precision 或 recall 之一做优化** |
| **Regression and forecasting 回归与预测模型** | 显示 **MAE（mean absolute error，平均绝对误差）** —— **观测值与预测值之间绝对差的平均**。<br>还显示 **RMSE（root mean square error）**、**MAPE（mean absolute percentage error）**、**RMSLE（root mean squared log error）** 和 **R²（R squared）** —— **R² 是观测值与预测值之间 Pearson 相关系数的平方** |

> [!warning] 原文立场（原文金句）
> "**There's no one-size-fits-all answer on how to evaluate your model; consider evaluation metrics in context with your problem type and what you want to achieve with your model.**"
> **评估模型没有放之四海而皆准的答案** —— 必须**结合问题类型和你想达成的目标**来看指标。

**6. Deploy and predict 部署与预测**：
对模型性能满意后，就该**获取预测**了。这可能是**生产级规模的使用**，也可能**只是一次性的预测请求**。**根据用例，你可以把模型用于 batch 或 online 预测**。

### What Is MLOps?（p181）

> [!tip] 定位（原文切入）
> **许多人认为构建 ML 应用的主要挑战是让模型跑起来，但实际上那只是更大图景中的一小部分。**
> 在你**收集数据、校验它、分析它、提取特征、争取机器资源来训练模型、并最终训练完模型之后**，你面临**走向生产的挑战** —— 在那里你需要**扩展服务基础设施的能力**，并**持续监控和管理你所有的模型** → **这就是正在成长的学科 MLOps 的用武之地**。

**定义**：**MLOps 有一个相当直接的目标：统一机器学习系统的开发（development）和运维（operations）**，**引导团队穿越做生产级机器学习的挑战**。它**从 DevOps 那里继承了名字以及一些核心原则和工具**。然而，**ML 应用的开发有其独特的挑战** —— 例如，**必须管理数据和模型的生命周期，以及代码的生命周期** —— **这导致 MLOps 演化成一个独立的领域**。

**七条高级 MLOps 模式与实践（p181，必背）**：

| 实践 | 要点 |
|---|---|
| **Formalization 规范化** | 当你为生产规范化 ML 工作流时，你可以（而且应该）**远离"缝合在一起的 notebook"或"单体脚本"** |
| **Standardization 标准化** | **标准化的 ML 工作流在不同环境中表现一致** |
| **Scalability 可扩展性** | **高效的 MLOps 工作流在需要时向外扩展资源，不需要时收缩** |
| **Reproducibility 可复现性** | 为**可组合性、模块化和 ML 工作流积木的复用**而设计，将确保你能**可靠地复现和重跑你的工作流** |
| **Monitoring, versioning, and caching 监控、版本化、缓存** | 你的基础设施应支持**工作流监控、版本化和缓存**。这通常需要**让 ML 工作流元数据变得显式（explicit）** |
| **Productization 产品化** | 你团队的数据科学家很可能**在他们自己的 notebook 里做 ML 模型原型** → 你需要**定义良好的流程来捕获这些工作并把它移出 notebook 用于生产** |
| **Collaboration 协作** | **支持协作和基于角色的访问控制（RBAC）的机制**也变得重要。**提供团队成员访问权限的非正式方法无法规模化** |

> [!note] 关键结论
> 一个典型的 ML 工作流可能包括**实验和原型阶段**，以及**训练、模型评估和部署的自动化**，还有**监控和再训练**。
> **对生产环境，临时（ad hoc）的方法是行不通的**。**通过用 Vertex AI Pipelines 规范化和编排这些步骤**，你可以**自动化、跟踪和复现工作流；更容易调试问题；并在别处复用工作流的子组件**。

### Vertex AI Pipelines（p183）

> [!tip] 定位
> **Vertex AI Pipelines = 托管的 ML 服务**，使你能够**加快尝试和开发 ML 模型的速度**，以及**加快把这些模型转入生产的节奏**。
> **它是 serverless 的** —— 意味着**你不必处理管理底层 GKE 集群或基础设施**。**它在你需要时扩展，你只为使用量付费**。简而言之，**它让你专注于构建你的流水线**。

| 要点 | 说明 |
|---|---|
| **SDK** | 提供**对数据科学家友好的 Python SDK**，使构建和运行流水线变得容易。你可**使用 Vertex AI Pipelines SDK 中的预构建组件**，或**用 SDK 定义你自己的自定义组件** |
| **控制流** | 你可**向流水线添加控制流（control flow）** |
| **Notebook 原型** | SDK 让**直接从 notebook 做实验和原型**变得容易 |
| **元数据层** | 有一个**元数据层**简化**跟踪整个 ML 工作流中生成的制品**的过程。**运行流水线时，制品、血缘和执行信息被自动记录到元数据服务器**；你可在 **UI 中探索全部这些信息**，也**可直接查询底层元数据服务器** → 让你**比较运行信息、按项目分组制品**，以**跨组织跟踪数据集和模型的使用** |
| **安全** | Vertex AI Pipelines 工作流**用 GCP 标准的企业安全控制保护**，包括 **IAM** 以及 **VPC Service Controls** |

#### Vertex AI Pipelines Under the Hood（p183）

- 有了 Vertex AI Pipelines，你**不必操心构建、扩展和维护你自己的 Kubernetes 集群**。
- **流水线中的每一步**要么**通过调用一个 GCP 托管服务完成**，要么**通过在容器中执行用户代码完成**。**两种情况下，Vertex AI Pipelines 都在执行时分配所需资源** —— 调用托管服务时，**该服务启动必要资源**；在容器中执行用户代码时，**Vertex AI 启动该容器所需的资源**。

#### Vertex AI Pipelines Open Source Support（p183）

**支持两个开源 Python SDK：Kubeflow Pipelines (KFP) 和 TensorFlow Extended (TFX)**。你可以**用其中任一个 SDK 同时搭配 Vertex AI Pipelines 和开源 Kubeflow Pipelines**。

| 场景 | 选哪个 SDK |
|---|---|
| 你在 **ML 工作流中使用 TensorFlow** 处理 **TB 级结构化数据或文本数据** | 用 **TFX** 构建流水线 |
| **其他用例** | 很可能用 **Kubeflow Pipelines SDK**。用这个 SDK，你可以通过**构建自定义组件**或**复用预构建组件**（如 **Google Cloud pipeline components**，它让在流水线中使用 **AutoML** 等 Vertex AI 服务更容易）来实现你的工作流 |

### Vertex Forecast（p185）

> [!tip] 定位（p185，原文举了四个真实业务场景）
> **零售商需要预测产品需求或销量**；**呼叫中心经理想预测呼叫量以便雇佣更多客服代表**；**连锁酒店需要预测下一季的入住率**；**医院需要预测床位占用率**。
> **Vertex Forecast 为这些以及许多其他业务预测用例提供准确预测。**

#### Univariate vs. Multivariate Datasets（p185）

| 类型 | 定义 | 例子 |
|---|---|---|
| **Univariate 单变量** | **在一段时间内观察单个变量** | 一个**带趋势变化和季节性模式的航空公司乘客数据集** |
| **Multivariate 多变量** | 更常见的情况：业务预测者面临的挑战是**用多变量数据集规模化地预测大量相关时间序列** | 一个典型的**零售或供应链需求计划团队**必须**预测数百个地点或邮编下数千种产品的需求** → 产生**数百万个单独预测**。<br>类似地，**财务规划团队**常需要**从数百或数千个单独客户和业务线预测收入和现金流** |

#### Forecasting Algorithms（p185）

- **当今最流行的预测方法是统计模型**。例如 **ARIMA（Autoregressive integrated moving average，自回归积分滑动平均）模型**被广泛用作**预测的经典方法**，且 **BigQuery ML 提供高级的 ARIMA_PLUS 模型**用于**单变量预测用例**。
- **最近，深度学习模型在预测应用中越来越受欢迎**。关于**何时应用哪种方法**存在**持续的争论**，但**越来越清楚的是：神经网络在预测应用中将继续存在**。

#### Why Use Deep Learning Models for Forecasting?（p185）

> [!note] 核心考点：为什么深度学习适合预测（**必背**）
> 深度学习在预测领域最近的成功，是因为**它们是 global forecasting models（GFM，全局预测模型）**。
>
> **对比**：
> - **单变量（即 local，局部）预测模型**：**为数据集中的每一条单独的时间序列各训练一个单独的模型**；
> - **深度学习时间序列预测模型**：可以**在包含数百或数千条独特时间序列的大型数据集上同时训练**。
>
> **这带来什么**：允许模型**从相关时间序列之间的相关性和元数据中学习**，例如**一组相关产品的需求**，或**相关网站/应用的流量**。
> **额外能力**：虽然许多类型的 ML 模型都能用作 GFM，但**深度学习架构（如 Vertex Forecast 使用的那些）还能摄取不同类型的特征**，如**文本数据、类别特征（categorical features）以及未来未知的协变量（covariates）**。
> **结论**：这些能力使 **Vertex Forecast 非常适合"时间序列数量非常多且变化大、生命周期短、以及冷启动预测"的场景**。

#### What Is Vertex Forecast?（p185）

- 你可以**在 Vertex Forecast 中使用先进的 AutoML 算法做神经网络架构搜索**来构建预测模型。
- **自动化预处理**：Vertex Forecast 提供**时间序列数据的自动化预处理** —— 你**不必折腾数据类型和转换**，**只需把数据集加载到 BigQuery 或 Vertex AI**，**AutoML 就会自动应用常见转换，甚至工程化建模所需的特征**。

**搜索过程（p185，很有意思）**：

- **最重要的是，它在一个由多个深度学习层和组件构成的空间中搜索**，例如 **attention（注意力）、dilated convolution（空洞卷积）、gating（门控）和 skip connections（跳跃连接）**。
- 然后它**并行评估数百个模型**，以**为你的特定数据集找到合适的架构（或架构的集成）**，使用**时间序列特定的交叉验证和超参数调优技术**。

> [!warning] 为什么不能用"通用 AutoML 工具"做时间序列？（原文明确解释，易错）
> 原文：**通用的自动化机器学习工具不适合时间序列的模型搜索与调优，因为它们会把泄漏（leakage）引入模型选择过程，导致严重的过拟合。**
> **记住：时间序列必须用它自己的交叉验证方式（不能随机切分，否则未来信息会泄漏到训练中）。**

- **成本与效率**：这个过程**需要大量计算资源**，但 **trials 是并行运行的**，**大幅减少为你的特定数据集找到模型架构所需的总时间**。**事实上，它通常比搭建传统方法花的时间还少**。
- **集成收益**：通过**把 Vertex Forecast 与 Vertex AI Workbench 和 Vertex AI Pipelines 集成**，你可以**显著加快 GFM 预测能力的实验和部署过程**，**把所需时间从数月缩短到仅几周**，并**快速把你的预测能力从"只能处理基本时间序列输入"增强到"处理复杂的非结构化和多模态信号"**。

### BigQuery ML（p187）

> [!tip] 定位
> **BigQuery 是全托管数据仓库**，用于**用 SQL 存储和运行 PB 级分析**而**不必操心底层基础设施**。若你的数据科学家和分析师**已经在 BigQuery 中用 SQL 查询分析数据**，他们可能**还想进一步就在那里创建 ML 模型** → **这就是 BigQuery ML 的用武之地**。
> **BigQuery ML 让你用标准 SQL 查询在 BigQuery 中创建和执行机器学习模型**。它**通过让 SQL 从业者用现有的 SQL 工具和技能构建模型来民主化机器学习**，并**通过消除移动数据的需要来提升开发速度**。

#### Benefits of BigQuery ML（p187）

BigQuery ML **通过赋能数据分析师（数据仓库的主要用户）用现有的 BI 工具和电子表格构建和运行模型**来**民主化 ML 的使用**。它**通过消除从数据仓库导出数据的需要**来**提升模型开发和创新的速度**。**BigQuery ML 把 ML 带到数据所在的地方**，带来四点好处：

| 好处 | 说明 |
|---|---|
| **Serverless** | **没有实例需要创建和管理** |
| **In-place data 就地数据** | **没有数据移动和 ETL 任务** |
| **SQL** | **用户不需要 Python/Java 这类专门技能** |
| **Governance and compliance** | **治理与合规是内建的** |

#### When You Should Use BigQuery ML over Vertex AI（p187）

- 你的**数据已经在 BigQuery 里**；
- 你想**对结构化数据建模**；
- 你想**在数据所在的原地做一些模型探索**。

#### Additional Notable Features of BigQuery ML（p187）

| 特性 | 说明 |
|---|---|
| **Explainable AI** | 对 BigQuery ML 中的预测模型，**帮助让你容易理解你的模型为什么做出它所做出的预测** |
| **Hyperparameter tuning** | 帮助你在创建模型时**自动优化超参数** |
| **Model export** | 让你**把 BigQuery ML 模型导出到 Cloud Storage**，从而**可以托管在任何你喜欢的地方，包括 Vertex AI** |

#### Supported Models in BigQuery ML（p187）

> [!note] 核心考点：BigQuery ML 支持的 11 类模型（**必背表**）

| 模型 | 用途 / 例子 |
|---|---|
| **Linear regression 线性回归** | 用于**预测**；例如**某商品在给定日期的销量** |
| **Binary logistic regression 二元逻辑回归** | 用于**分类**；例如**判断客户是否会购买** |
| **Multiclass logistic regression 多类逻辑回归** | 用于分类。可**预测多个可能值**，如**判断输入是低价值、中价值还是高价值** |
| **K-means clustering K 均值聚类** | 用于**数据分群**；例如**识别客户细分**。**也可用于异常检测（anomaly detection）** |
| **Matrix factorization 矩阵分解** | 用**历史客户行为、交易和商品评分**创建**产品推荐系统** |
| **Time series 时间序列** | 执行**时间序列预测**。可用此特性**创建数百万个时间序列模型**并用于预测。**模型自动处理异常值、季节性和节假日** |
| **Boosted tree 提升树** | 创建**基于 XGBoost 的分类和回归模型** |
| **Deep Neural Network (DNN)** | 创建**基于 TensorFlow 的深度神经网络**，用于**分类和回归模型** |
| **AutoML Tables** | **无需特征工程或模型选择**即可创建**一流（best-in-class）的模型** |
| **TensorFlow model importing** | 让你**从先前训练好的 TensorFlow 模型创建 BigQuery ML 模型**，然后**在 BigQuery 中对你的数据执行批量预测** |
| **Autoencoder 自编码器** | 创建**基于 TensorFlow 的 BigQuery ML 模型**，**支持稀疏数据表示**。可用于**无监督异常检测**和**非线性降维**等任务 |

> [!note] 补充说明
> 在 BigQuery ML 中，你可以**用一个模型配合来自多个 BigQuery 数据集的数据**进行训练和预测。

### Vision AI（p189）

> [!tip] 定位
> **你在构建一个能受益于以下能力的应用吗**：**图像搜索**、**产品/品牌 logo/地标检测**、**从图像中提取文本**或其他图像 AI 相关能力？如果是，**Vision AI 可能正是你需要的**。
> **Vision AI 让你轻松在应用中集成计算机视觉特性**，用于**检测情绪、理解文本**等等。它包括**图像标签（image labeling）、人脸和地标检测、OCR 以及露骨内容标记（tagging of explicit content）**。

#### How to Use Vision AI（p189）

| 方式 | 说明 |
|---|---|
| **Vision API** | 顾名思义，通过 **REST 和 RPC API** 提供**一组针对图像的预训练 ML 模型**的访问。你只需**在 Cloud Console 启用该 API 或使用 SDK 并调用 API**。<br>它**给图像分配标签**并**快速把它们分类到数百万个预定义类别**中，如**地标、logo、文本、情绪**等。它帮助**把有价值的元数据构建进你的图像目录** |
| **AutoML Vision in Vertex AI** | 你可以**通过用图形界面上传图像数据集并训练模型，自动化创建你自己的自定义 ML 模型**。<br>训练完模型后，你可**评估其准确性、延迟和大小**，并**导出到你在云上的应用**。<br>此外，通过使用 **AutoML Vision Edge** 能力，你可**训练和部署针对边缘设备优化的低延迟、高精度模型** |

#### What Can I Do with Vision API?（p189）

| 能力 | 输出 |
|---|---|
| **Classify content using predefined labels** | **基于数百万个预定义类别**为提供的图像给出**一个标签** |
| **Detect brands and product logos** | 给出**被识别的 logo 或产品实体的文本描述**、**置信度分数**、以及**图像中 logo 的边界多边形（bounding polygon）** |
| **Find similar images on the web** | 从**网上相似图像**推断**实体（标签/描述）**。给出**完全匹配图像或裁剪版本的 URL 列表** |
| **Get crop hints** | 给出**裁剪图像的边界多边形**、**置信度分数**、以及**该显著区域相对于原始图像的重要性分数（importance fraction）** |
| **Detect objects and retrieve object coordinates** | 为**单张图像中识别出的多个对象**提供**通用标签和边界框标注** |
| **Detect faces and emotions** | 用**边界多边形定位人脸**并识别**特定面部特征**（**眼睛、耳朵、鼻子、嘴巴**）及其**对应置信度值**。还返回**情绪（joy 喜悦、sorrow 悲伤、anger 愤怒、surprise 惊讶）**和**通用图像属性（underexposed 曝光不足、blurred 模糊、headwear present 戴帽子）**的**可能性评级** |
| **Moderate explicit content** | 给出**露骨内容类别**（**adult 成人、spoof 恶搞、medical 医疗、violence 暴力、racy 性感**）的**可能性评级** |
| **Detect and extract printed and handwritten text** | 对图像执行 **OCR**，包括**文本识别和转换为机器编码文本**。**识别并提取图像中的 UTF-8 文本** |
| **Detect popular places and landmarks** | 给出**地标名称**、**置信度分数**和**图像中该地标的边界框**，并给出**检测到的实体的坐标** |
| **Identify dominant colors and other image properties** | 返回**图像中的主色调** |
| **Identify products from your catalog** | 把**图像中识别出的实体**与**你零售目录中的商品**（如一顶帽子或一件衬衫）**匹配** |

### Video AI（p190-p191）

> [!tip] 定位
> **如果你处理大量视频内容**，你很可能有**内容审核、视频推荐、媒体归档或情境广告**的用例 —— **所有这些用例都依赖强大的内容发现** → **这就是 Video AI 的用武之地**。
> **Video AI 提供精确的视频分析，可识别视频中超过 20,000 个物体、地点和动作**。你可以**用流式视频标注和基于对象的事件触发器获得近实时的洞察**。它还能让你**在视频、镜头（shot）或帧（frame）级别提取丰富的元数据**，带来**更具吸引力的体验**。

#### How to Use Video AI（p191）

| 方式 | 说明 |
|---|---|
| **Video Intelligence API** | 提供**预训练的 ML 模型**，**自动识别存储和流式视频中大量的物体、地点和动作** |
| **AutoML for Video in Vertex AI** | **通过用图形界面上传你的视频数据集并训练模型**，**自动化训练你自己的自定义 ML 模型** |

#### What Can I Do with the Video Intelligence API?（p191）

| 能力 | 说明 |
|---|---|
| **Explicit content detection** | **检测视频中的成人内容**。为输入视频中检测到的实体**标注露骨内容标注（标签）** |
| **Face detection** | 在视频中**寻找人脸**并**返回检测到人脸的片段**（覆盖给定请求中的所有视频）。也可返回**界定视频帧中人脸区域的边界框**，或**被检测到的人脸属性**（**嘴、唇、微笑**等） |
| **Analyze videos for labels** | **识别视频素材中出现的实体**并用**标签（tags）标注这些实体**。例：一段"火车过道口"的视频 → 返回 **"train"、"transportation"、"railroad crossing"** 等标签。**每个标签包含一个时间段（time segment）及其实体从视频开始出现的时间偏移（timestamp）** |
| **Logo recognition** | **自动识别 100,000 个 logo**，**跟踪 logo 出现的次数**，并通过**测量某品牌在屏幕上出现的时长**来**评估品牌突出度（brand prominence）** |
| **Object tracking** | **跟踪输入视频或视频片段中检测到的多个对象**，返回**与检测到的实体相关联的标签（tags）**以及**该实体在帧中的位置**。例：车辆通过十字路口的视频可能产生 **"car"、"truck"、"bike"、"tires"、"lights"、"window"** 等标签。**每个标签包含一系列边界框**显示对象在帧中的位置，**每个边界框还带一个时间段和时间偏移**，指示**距视频开始的时间偏移** |
| **Person detection** | **检测视频文件中人的存在、姿态和衣物属性**，并**跟踪视频或视频片段中个体的边界框** |
| **Shot change** | 为**在检测到视频中突变镜头切换时生成的视频片段**做标注 |
| **Speech transcription** | 把**视频或视频片段中的语音音频转写为文本**并返回**文本块** |
| **Text detection** | 执行 **OCR** 以**从视频或视频片段的帧中检测可见文本**，返回**检测到的文本**以及关于**该文本在视频中的帧级位置和时间戳**的信息 |

#### Use Case Scenarios（p191）

| 场景 | 做法 |
|---|---|
| **Content moderation 内容审核** | 你可以**识别视频中何时出现了不当内容**，并**即时审核内容**以**快速高效地过滤内容** |
| **Recommended content 内容推荐** | 为简化用户的内容发现并引导他们到最相关的内容，你可以**构建一个内容推荐引擎**，使用**Video Intelligence API 生成的标签** + **用户的观看历史和偏好** |
| **Media archives 媒体归档** | 对大众传媒公司，媒体归档至关重要。**用 Video Intelligence API 的元数据**，你可以**为你整个视频库创建一个带索引的归档** |
| **Contextual advertisements 情境广告** | 你可以**识别视频中适合插入广告的位置**，插入**与视频内容情境相关的广告**。做法：**把你视频内容的时间段特定标签与你的广告内容做匹配** |

### Translation AI（p193）

> [!tip] 定位
> **背景**：随着产品和公司越来越全球化，**以多种语言获取和分享信息的需求日益增长**。然而**扩展译者规模以满足这些需求是一个挑战，而且也很昂贵**。**Translation AI 在云端提供了一种经济高效的方式来应对这一挑战**，用 **ML 模型实现快速、高效的翻译**。

#### What Is Translation AI?（p193）

**Translation AI 提供实时按需翻译**，让你的终端用户**在几秒钟内获得他们语言的内容**。它**有三种使用方式**：**Translation API（Basic 和 Advanced）、AutoML Translation、以及 Media Translation API**。

**Translation API**：

- **预训练模型支持 100 多种语言**；
- **易于集成**：通过 **REST** 与 Google API 集成，或通过 **gRPC** 在你的移动或浏览器应用中集成；
- **无缝扩缩**，带**可观的每日配额**，并**允许你设置更低的限额**。

**多语言聊天支持用例（完整链路，值得记）**：

> 移动应用或浏览器发起聊天请求 → **Translation API 检测语言并翻译成英文** → 把请求发给 **Dialogflow** 以理解问题（**Dialogflow 是自然语言理解平台，让设计和集成对话式用户界面变得容易**）→ **Dialogflow 回复最佳答案** → **Google Translation API 再把它转换回用户的源语言**。

#### What If Your Business Has Specific Terms?（p193）

- Translation API **对通用文本做得很好**，且**通过其高级 glossary（术语表）特性，你可以更进一步**：提供一个**单词或短语的词典**。
- **用 Translation API 的 glossary 特性**，你可以**在翻译后的内容中保留你的品牌名或其他特定术语**。
- **做法**：**用源语言和目标语言定义这些名称和词汇 → 把术语表文件保存到你翻译项目中的 Cloud Storage → 在你发起翻译请求时包含该术语表，这些单词和短语就会被包含在你的文案中**。
- **Translation API Advanced** 还提供一个 **Document Translation API**，用于**直接翻译 PDF 和 DOCX 等格式的文档**。与简单的纯文本翻译不同，**Document Translation 保留你翻译后文档的原始格式和排版**，帮你**保留大量原始上下文**。

#### AutoML Translation（p193）

- 有些时候你**并不确切知道想控制哪些词的翻译**，但你需要**翻译结果更贴合内容领域**，如**制造业或医疗**。
- **AutoML Translation 在这类用例中大放异彩** —— 这类用例**需要一个自定义模型来弥合"通用翻译任务"与"特定细分领域词汇和语言风格"之间的"最后一英里（last mile）"**。
- **关键机制**：**AutoML 自定义模型构建在通用 Translation API 模型之上**，用于**对你重要的领域特定内容** —— 这意味着**你正在利用底层的预训练模型**。

#### What Is the Media Translation API?（p193）

- **过去的痛点**：翻译音频文件和流式语音一直是个挑战。因为**数据和文件不是文本形式**，你必须**先把原始来源转写成文本**，然后**把得到的文本翻译成不同语言**。**这个过程中的摩擦**迫使许多组织在**质量、速度和部署简易性之间做取舍**。
- **Media Translation API 的解法**：**把转写和翻译抽象到单个 API 调用之后**，从而简化这个过程，使你能够**以更高的翻译准确率对视频片段和音频数据执行实时翻译**。
- **用例**：**从麦克风或预录音频文件流式翻译**以实现实时互动；在你的平台上**提供带翻译字幕的视频聊天**；或**在视频播放时实时添加字幕**。

### Natural Language AI（p195）

> [!tip] 定位
> **文本无处不在**：在**邮件、消息、评论、评论、文档**中。**从非结构化文本中推导洞察**的能力驱动着**情感分析、内容分类、内容审核**等用例 → **这就是 Natural Language AI 的用武之地**。它**提供富有洞察力的文本分析**（用机器学习做文本提取和分析），让你**把自然语言理解（NLU）纳入你的应用**。

#### How to Use Natural Language AI（p195）

| 方式 | 说明 |
|---|---|
| **Natural Language API** | 提供**预训练 ML 模型**，让开发者轻松为应用加上 NLU，功能包括**情感分析、实体分析、实体情感分析、内容分类和句法分析**。你可**用 REST 和 RPC API 通过数千个预定义标签快速对文本执行分析和标注**。**只需在 Cloud Console 启用 API 或使用 SDK 然后调用 API** |
| **AutoML for Natural Language in Vertex AI** | 用 **Vertex AI for natural language（由 AutoML 驱动）**，**以最小的努力和 ML 专业知识**训练你自己的**高质量自定义 ML 模型**来做**分类、抽取和检测情感**。<br>你可**用 AutoML UI 上传训练数据并测试你的自定义模型，无需写一行代码**。训练完后，你可**评估模型的准确性、延迟和大小**，并**导出到你在云上的应用**。也可**选择训练和部署针对边缘设备优化的低延迟、高精度模型** |
| **Healthcare Natural Language AI** | 让你**从医疗文档中提取机器可读的医疗洞察**；而 **AutoML Entity Extraction for Healthcare** 让**构建用于医疗和生命科学应用的自定义知识抽取模型变得容易，无需编码技能** |

#### What Can I Do with the Natural Language API?（p195）

| 方法 | 说明 |
|---|---|
| **Sentiment analysis 情感分析** | **检查文本并识别其中占主导的情绪观点**为**正面、负面或中性**。在**客户反馈和满意度**用例中有用 —— 例如 API 会把 "I had a bad experience" 识别为**负面情感** |
| **Entity analysis 实体分析** | 检查给定文本中的**已知实体**（包括**专有名词**如公众人物、地标等，以及**普通名词**如 "restaurant"、"stadium" 等）并**返回关于这些实体的信息**。你可**用这个能力在评论、社交媒体和其他文本中识别对你品牌的提及以及其他实体** |
| **Entity sentiment analysis 实体情感分析** | 检查给定文本中的**已知实体**（专有名词和普通名词）、**返回关于这些实体的信息**，并**识别作者对该实体占主导的情绪观点**。例如分析 "I like this new mobile phone, but the battery life is poor" → 对 **"phone"** 返回**正面情感**，但对 **"battery"** 返回**负面情感** |
| **Syntactic analysis 句法分析** | **提取语言学信息**，把给定文本**拆成一系列句子和词元（token，通常是词边界）**，并对这些词元提供进一步分析 |
| **Content classification 内容分类** | 分析文本并**返回在该文本中找到的内容类别列表**，例如 **"Internet & Telecom"** 或 **"Computers & Electronics"** |

> [!note] 补充
> **每次 API 调用还会检测并返回给定文本的语言** —— **如果调用方在初始请求中未指定语言的话**。

### Speech-to-Text（p197）

> [!tip] 定位
> **背景**：Google 在过去 20 年一直在改进语音识别，横跨 **Google Assistant、Android 上的 Gboard 语音输入、YouTube 字幕、Google Meet** 等。**Speech-to-Text API 是这项工作的成果**，让你**使用 Google 最先进的深度学习神经网络算法做自动语音识别（ASR）和转写**。它**在 73 种语言、超过 125 个 locale 中提供高精度，无需训练或调优**。

**两类语音用例**：

| 类别 | 说明 |
|---|---|
| **Human-consumed 供人消费** | 如**视频中的隐藏字幕（closed captions）和字幕（subtitles）** |
| **Machine-consumed 供机器消费（用于下游处理）** | 如**阅读基于音频的内容、摘要、抽取、以及客服改进** |

**影响转写准确率的四个因素**（原文列举）：**音频质量**、**需要领域特定术语**、**多个说话人/背景噪声**、以及**说话人本身**。

#### What Can I Do with the Speech-to-Text API?（p197）

- 提供**对实时或预录音频的自动语音识别**，**支持超过 125 种语言和变体**的广泛语言支持以服务全球用户群，并**允许你通过迭代配置来评估质量**。

| 附加特性 | 说明 |
|---|---|
| **Inappropriate content filtering** | **脏话过滤器（profanity filter）**帮你**检测音频数据中的不当或不专业内容**，并**在文本结果中过滤掉脏话** |
| **Speech adaptation 语音自适应** | **通过提供提示（hints）定制语音识别以转写领域特定术语和生僻词**，并**提升特定单词或短语的转写准确率**。<br>**用 classes 自动把口语数字转换成地址、年份、货币等** |
| **Noise robustness 噪声鲁棒性** | 可**处理来自许多环境的嘈杂音频**，**无需额外的噪声消除** |
| **Selection of prebuilt models** | 从**语音控制、电话呼叫、听写和视频转写**的预训练模型中选择，**针对领域特定的质量要求做了优化** |
| **Multichannel recognition 多通道识别** | 可**识别多通道场景（如视频会议）中的不同通道**，并**对转写做标注以保持顺序** |
| **Automatic punctuation** | **准确为转写加标点**（逗号、问号、句号） |
| **Speaker diarization 说话人分离** | **知道谁说了什么** —— 接收**关于对话中哪个说话人说了每句话的自动预测** |
| **Speech-to-Text On-Prem** | **在 Google Cloud Marketplace 上提供**，可**作为容器部署在任何 Anthos GKE 集群上**。它提供**更准确、体积更小的模型以在本地运行** |

> [!warning] 原文数字矛盾标注（p197，同一页内自相矛盾）
> 该页开头写："high accuracy with no training or tuning in **73 languages in over 125 locales**"（**73 种语言 / 125+ 个 locale**）；
> 而紧接着下一节写："extensive language support in **over 125 languages and variants**"（**125+ 种语言和变体**）。
> **两处数字口径不一致**：前者是"73 语种 / 125+ locale"，后者是"125+ 语种"。
> **这是原文/编辑错误。以官方文档为准。**（合理的理解：75 语种 × 125+ locale 是 Speech-to-Text 当时的常见口径，本书把 73 和 125 混用了。）

#### How to Use the Speech-to-Text API（p197）

| 模式 | 说明 | 限制 |
|---|---|---|
| **Synchronous Recognition（REST 和 gRPC）** | **把音频数据发给 Speech-to-Text API**，**在该数据上执行识别**，并**在所有音频处理完后返回结果** | **音频时长限 1 分钟或更短**。**同步请求是阻塞的** —— Speech-to-Text **必须返回响应后才能处理下一个请求** |
| **Asynchronous Recognition（REST 和 gRPC）** | 把音频数据发给 API 并**启动一个长时运行的操作（long-running operation）**。用这个操作，你可以**周期性地轮询识别结果** | **任意时长，最长 480 分钟** |
| **Streaming Recognition（仅 gRPC）** | 在 **gRPC 双向流**中提供的音频数据上执行识别。**专为实时识别设计**，如**从麦克风捕获实时音频**。**在捕获音频时提供 interim（临时）结果**，允许**在用户还在说话时结果就出现** | 仅 gRPC |

### Contact Center AI (CCAI)（p199）

> [!tip] 定位
> **背景**：随着客户呼叫量增长，**充分利用人工客服的时间以降低成本并改善客户体验**变得更加重要。**Google Cloud Contact Center AI (CCAI) 让你做到这一点** —— **把人工客服解放出来专注于更复杂的呼叫**，同时**为他们提供实时信息以更好地处理这些呼叫**。

**三大价值点（p199）**：

| 价值点 | 说明 |
|---|---|
| **Single source of intelligence** | 在**所有渠道和平台（人工和虚拟）**上提供**一致的、高质量的对话体验** |
| **Ability to go off-script 能"脱稿"** | 让**虚拟客服处理语音呼叫**可实现**巨大的成本节省**。CCAI **有"脱稿"的能力** —— **允许呼叫者走到主对话的岔路或旁支**，同时**仍朝着呼叫的主要目标推进**。有了 CCAI，你的虚拟客服**能回答复杂问题、完成复杂任务**，包括**容许意外的停顿和重启、不寻常的用词、或隐含的意思**。**开发者可以定义补充问题，CCAI 能轻松保留上下文、回答补充问题、然后回到主流程** |
| **Versatile fulfillment** | CCAI **能用同一个虚拟客服处理客户的多个用例**，这使你**能完全自动化日常任务并分流（deflect）呼叫** |

#### What Is Contact Center AI?（p199）

**CCAI = 一种对话式 AI 技术方案**，**自动化简单交互**并**使客服能够用 AI 快速解决问题**。

> [!note] CCAI 的关键组件（p199，**注意原文列举方式的特殊性**）
> 原文说 "CCAI has **four key components**"，但随后的 bullet 列表**实际列出了 5 个一级项**（Conversation Core 之后又列了 Virtual agents、Agent Assist、CCAI Insights，而 Understand/Talk/Interact 是 Conversation Core 下的子项）。
> **按原文结构整理如下（不替原文圆过去，如实标注）：**

**① Conversation Core（会话核心）**：**支撑 CCAI 及其理解、说话和交互能力的中枢 AI 大脑**。它**使能并编排规模化的高质量对话体验**，使**客户与虚拟客服的对话能像与人工客服的对话一样好**。其下含三个子能力：

| 子能力 | 说明 |
|---|---|
| **Understand** | **Speech-to-Text 语音识别**理解客户在说什么，**无论他们如何措辞、用什么词汇、什么口音**等 |
| **Talk** | **Text-to-Speech** 让虚拟客服以**自然、类人的方式回应客户**，**推动对话前进**，而不是**让客户受挫** |
| **Interact** | **Dialogflow 识别客户意图并决定恰当的下一步**。你可以**用点击式界面构建对话流**，并**生成自动化的 ML 模型**以实现**类人的对话体验** |

**② Virtual agents with Dialogflow（虚拟客服）**：**自动化与客户的交互**，**用自然对话来识别并解决他们的问题**。**虚拟客服让客户随时（无论白天黑夜）立即获得帮助**。

**③ Agent Assist（客服辅助）**：**把 AI 带给人工客服以提升他们的工作质量**，同时**降低他们的平均处理时长（average handling time）**。**Agent Assist 共享初始上下文**并**提供实时的、逐轮（turn-by-turn）的指导**以**在业务流程中指导客服**，以及**完整的通话转写**供客服**快速编辑和归档**。

**④ CCAI Insights**：通过**用自然语言处理和机器学习拆解对话**，帮助你的**呼叫中心管理者做出更好的数据驱动决策**。

> [!warning] 原文计数不一致标注
> 标题写 "**four key components**"，实际展开为 **Conversation Core（含 3 个子类）+ Virtual agents + Agent Assist + CCAI Insights = 4 个一级组件**。
> 但书里在 Conversation Core 下又单独给 "Virtual agents with Dialogflow" 一个 bullet，**视觉上容易误认为 5 个**。
> **按"4 个关键组件"理解：Conversation Core / Virtual agents / Agent Assist / CCAI Insights。**

#### How Does Contact Center AI Work?（p199）

**完整流程**：

1. 用户发起**聊天或语音呼叫**，**呼叫中心提供商把他们连接到 CCAI**；
2. **虚拟客服与用户交互**，**理解他们的意图**，并**通过连接到后端来履行请求**；
3. **如有必要，呼叫可被转交给人工客服** —— 人工客服**看到与虚拟客服交互的转写**，**从知识库获得反馈**以**实时回应查询**，并在**通话结束时收到通话摘要**；
4. **Insights** 帮你**理解虚拟客服和人工客服会话期间发生了什么**。

**结果**：**改善客户体验和客户满意度评分、降低客服处理时长**，并**让人工客服有更多时间处理更复杂的客户问题**。

### Document AI（p201）

> [!tip] 定位
> **背景**：**公司里一些最重要的数据并不存在于数据库中，而是存在于文档中**。**把文档转换为结构化数据**有助于**加快决策速度、降低与手工数据录入相关的成本、并为客户开发更好的体验**。文档包括 **PDF、邮件、图像**等等。想想你处理过的**那些难以解析格式的合同、专利和商业附件** —— **这就是所谓的 "dark data（暗数据）"**。
> **Dark data 定义（必背）**：**组织在常规业务活动中收集、处理和存储，但通常不用于其他目的（如分析或直接变现）的信息资产**。
> **Document AI 可以帮你安全地使用这些数据。**

#### What Is Document AI?（p201）

- **Document AI 让你处理从非结构化文档中抽取和分类信息的端到端流程**。
- 它**不只读取和摄取你的文档，它还理解文档的空间结构**。例如，**如果你把一个表单跑过解析器，它理解你的表单里有问题和答案，你会以 key-value 对的形式拿回它们**。
- 这**为把文档纳入你现有的应用或服务提供了一条途径**（通过使用 API）。**如果你在本地或混合系统上工作，你仍然可以从代码运行的地方调用这个 API**。

#### How to Use Document AI（p201）

**三种"口味"（flavors）**：

| 类型 | 说明 |
|---|---|
| **General Document AI** | 提供**通用模型**，如 **OCR** 和**结构化表单解析器（structured form parser）**能力。若你上传一个**包含几种不同表单类型的多页 PDF**，**splitter（分割器）能告诉你每个单独表单实际上从哪里开始、到哪里结束** |
| **Specialized Document AI** | 针对**几种常见业务表单类型**。包括**税务表单（如 W2 和 W9）**；**高差异性的文档类型**（如**发票和收据**）；**美国驾照**；**护照**；以及**银行对账单**。**Google 训练和维护这些模型，所以你不必做** |
| **Custom Document AI** | **用你自己的文档训练模型**。借助 **AutoML 技术**，你可以**上传自己的文档并用无代码图形界面创建自定义模型** |

**调用方式**：你可以**同步调用 Document AI API 做实时文档处理**，或**异步调用以从 Cloud Storage 批量处理大量文档**。

#### Sample Document AI Architecture（p201）

**参考链路**：

1. 把**数据放进 Cloud Storage**；
2. 然后**通过调用 Document AI API（用 Cloud Functions）**进行**切分/分类**；
3. 你可以**集成数据防泄漏 DLP** 做**文档去标识化（de-identification）**以**掩盖敏感信息**；
4. 你可以**用 Pub/Sub 有效地把数据流式传入你选择的存储系统**；
5. **如果你不用 GCP 服务，只是在本地或其他云上用自己的 SQL 或 PostgreSQL 数据库，也没关系！你仍然可以调用这个 API。**

#### Vertical Solutions（p201）

- 除**专用解析器**外，**垂直方案（vertical solutions）**帮助**从特定于采购（procurement）、借贷（lending）和合同（contract）的文档中轻松获取价值**。
- 这些垂直方案**帮助减少处理时间并简化数据捕获**，使你能够**优化开发和使用的投入产出**。
- **增强机制**：这些方案**由 Google Knowledge Graph 技术增强**，以**规范化和丰富实体抽取（某些字段被检测到）**。
- **准确性保证**：它们**提供一个工作流和用户界面，供人工审查、验证和纠正从文档中提取的数据** —— 由 **Human in the Loop (HITL) processors** 完成。

### Recommendations AI（p203）

> [!tip] 定位
> **推荐是发现客户兴趣的重要一环**。**有效的推荐通过帮助客户发现他们可能需要或想要的产品来改善客户体验**。**Google 多年来一直在 Google Shopping、Google Search 和 YouTube 上投递推荐内容**。**Recommendations AI 借鉴这些经验和 Google 的机器学习专长**，**在一个托管方案中提供个性化推荐**，**改善个体客户体验**。

#### What Is Recommendations AI?（p203）

- 提供**对每个个体客户的真正个性化**，**使用客户购物旅程的完整历史**来为他们提供**实时个性化产品推荐**。
- **擅长场景**：**长尾商品（long-tail products）**和**冷启动的用户和商品（cold-start users and items）**场景下的推荐生成。
- **技术机制**：它的**"上下文饥渴"（context-hungry）深度学习模型**使用**商品和用户元数据**来**在数百万商品规模上提取洞察**，并**实时持续迭代这些洞察** —— **这是人工整理规则（manually curated rules）无法企及的速度**。

#### Sample Customer Journey with Recommendations AI（p203）

Recommendations AI **贯穿整个购买过程**：**从最初的商品发现 → 考虑阶段 → 一直到购买**。而且**还不止于此** —— 它**还可用于再营销（remarketing）以及投递个性化推荐的邮件营销活动**。

> **示例故事（原文，帮助理解"全旅程"）**：
> 一位用户在她最喜欢的一个服装网站上浏览。她想更换一些旧的运动装备，于是开始浏览网站的**运动服（activewear）板块**。
> 当她点击进一件感兴趣的**外套的商品页**时，她**立刻被推送了一件经常与这件外套一起购买的运动鞋**的推荐。
> 她查看了这双鞋，又看到另一件为她推荐的商品：**太阳镜**。
> 她把太阳镜和鞋加进了购物车。她**当时决定不完成购买**，于是**几天后零售商给她发了一封提醒邮件**，带**额外的个性化推荐，其中包括一条短裤**。
> 她**回到网站，看到一个带有她个性化推荐的定制首页**。
> **这个示例流程不仅说明了有效推荐的力量，也说明了"轻松地从客户离开的地方重新吸引他们、并减少购物车放弃"的价值。**

#### How Does Recommendations AI Work?（p203）

**Recommendations AI 使用 Retail API 来驱动三个核心功能**：

| 功能 | 说明 |
|---|---|
| **① Collecting and ingesting the necessary data** | 推荐有**两个数据来源**：**你的商品目录（product catalog）** 和 **你网站上用户生成事件的记录**。<br>这些数据可以**用 Dataflow 处理**，结果**存储在 BigQuery 或 Cloud Storage** 中。**数据格式正确后，你可以把它摄取进 Retail API**。**也支持从数据源直接导入 Retail API** |
| **② Processing the data and building models to provide recommendations and search results** | **Retail API 支持两类模型：商品推荐（product recommendations）和零售搜索（retail search）**。**API 对两者使用相同的数据，所以不需要摄取两次数据**。<br>**模型被设计为针对点击率（CTR）、每订单收入（revenue per order）和转化率（CVR）做优化**。<br>**Recommendation AI 提供的模型**：**frequently bought together（经常一起购买）、recently viewed（最近浏览）、others you may like（你可能还喜欢）、recommended items（推荐商品）** |
| **③ Embedding the models in your website** | **Retail API 提供易于集成的 REST API 和流行编程语言的客户端库**，用于**提供推荐和搜索结果** |

### 六阶段 × GCP 工具映射（p205）

> [!abstract] 本章结论章：把 p169 的六阶段映射到具体 GCP 服务（**必背**）

#### Data Engineering（p205）
数据工程涉及**数据的传输、塑形和丰富**以使其可用可访问。**GCP 提供多种工具来摄取、准备、存储和编目数据** —— 详见本书**数据分析（第 4 章）**部分。

#### Data Analysis（p205）

- 数据分析是**数据价值开始显现**的地方。在 GCP 上有**许多方式探索、预处理和发现数据中的洞察**。
- **如果你在寻找基于 notebook 的端到端数据科学环境** → 用 **Vertex AI Workbench**，它让你**访问、分析和可视化你的整个数据资产** —— 从**用 SQL 在 BigQuery 中处理 PB 级结构化数据**，到**在 GCP 上用 Spark 处理数据（具备 serverless、自动扩缩和 GPU 加速能力）**。
- 作为一个**统一的数据科学环境**，**Vertex AI Workbench 也让做机器学习变得容易**。
- **如果你的重心是分析来自数据仓库的结构化数据以及面向商业智能的洞察激活** → 用 **Looker**，它帮助**加快你的洞察产出时间（time-to-insight）**。

#### Model Development（p205）

- **Vertex AI Workbench** 作为**数据科学的一站式商店**，**把分析和机器学习结合起来**（包括 **Vertex AI 服务**），使模型开发变得容易。它支持 **Spark、XGBoost、TensorFlow、PyTorch** 等。
- 作为**基于 Jupyter 的全托管、可扩展、企业就绪的环境**，Vertex AI Workbench 让**管理模型训练所需的底层计算基础设施变得容易**，具备**垂直和水平扩展**能力，并带**空闲超时和自动关机（idle timeouts and auto shutdown）功能以减少不必要的成本**。
- **Notebook 本身可用于分布式训练和超参数优化**，且**包含 Git 集成用于版本控制**。
- **低代码模型开发**：数据分析师和数据科学家可用 **BigQuery ML**，**直接用 BigQuery 内建的 serverless、自动扩缩能力（并与 Vertex AI 集成）训练和部署模型**。
- **无代码模型开发**：**Vertex AI Training 提供点击式界面**，用 **AutoML** 训练强大的模型。

#### ML Engineering（p205）

下一步是**纳入良好工程化的应用生命周期的全部活动**（测试、部署、监控），且**所有这些活动应尽可能自动化和健壮**。

| 服务 | 作用 |
|---|---|
| **Vertex AI Managed Datasets** 和 **Feature Store** | 分别为**数据集**和**已工程化的特征**提供**共享存储库**，为数据提供**单一事实来源**，并**促进团队内外及跨团队的复用与协作** |
| **Vertex AI model serving** | 支持**多版本模型部署**、**自动容量扩缩**和**用户指定的负载均衡** |
| **Vertex AI Model Monitoring** | 提供**监控流入已部署模型的预测请求**的能力，并**在生产流量偏离用户定义的阈值和历史预测请求时自动告警模型负责人** |

#### Insights Activation（p205）

- 洞察激活阶段是**你的数据对其他团队和流程变得有用**的地方。
- 你可以用 **Looker 和 Data Studio** 支撑**用图表、报表和告警影响业务决策**的用例。
- 最后，**数据也可以被其他服务用于驱动洞察** —— 这些服务**可以运行在 GCP 之外**、**运行在 GCP 内的 Cloud Run 或 Cloud Functions 上**，**并且/或者使用 Apigee API Management 作为接口**。

#### Orchestration（p205）

**有效的编排**能减少**可靠地从数据摄取走到生产部署模型**所需的时间，且是以一种**让你能监控和理解你的 ML 系统**的方式。

| 编排对象 | 工具 |
|---|---|
| **数据流水线编排** | **Cloud Composer** 和 **Cloud Scheduler**（都用于启动和维护流水线） |
| **ML 流水线编排** | **Vertex AI Pipelines**（托管的机器学习服务，使你**加快实验和开发 ML 模型的节奏**，以及**加快把它们转入生产的节奏**） |

> [!question] 第 7 章自测
> 1. 数据科学工作流的 6 个阶段各自的定义与负责人？
> 2. MLOps 的定义？为什么模型部署后必须持续监控？（drift 的论证）
> 3. AI 服务三层选型总纲？什么情况下用预训练 API / BigQuery ML / Vertex AI？
> 4. AutoML vs custom training 的 5 条判据？
> 5. Vertex AI 端到端建模的 5 个环节？
> 6. Vertex AI 的 MLOps 四件套（Model Monitoring / ML Metadata / Explainable AI / Feature Store）？
> 7. AutoML 默认数据集切分比例？分类模型的 Precision / Recall 定义？回归模型的 5 个指标？
> 8. MLOps 的 7 条实践？
> 9. Vertex AI Pipelines 支持哪两个开源 SDK？各自适用什么？
> 10. Univariate vs Multivariate 预测数据集？为什么深度学习是 GFM 且适合预测？
> 11. 为什么通用 AutoML 工具不适合时间序列模型搜索？
> 12. BigQuery ML 的 4 点好处？什么时候该用它而不是 Vertex AI？支持哪 11 类模型？
> 13. Vision API 的 11 项能力？
> 14. Video AI 能识别多少物体/动作？多少 logo？9 项能力？4 个用例场景？
> 15. Translation AI 的三种使用方式？glossary 怎么用？Media Translation API 解决了什么痛点？
> 16. Natural Language API 的 5 种分析方法？实体情感分析的例子？
> 17. Speech-to-Text 的三种识别模式及各自的时长限制？8 项附加特性？
> 18. CCAI 的 4 个关键组件？Conversation Core 下的 3 个子能力？
> 19. 什么是 dark data？Document AI 的三种 flavors？垂直方案用什么技术增强、靠什么保证准确？
> 20. Recommendations AI 的 Retail API 三大功能？支持的 4 类推荐模型？优化目标是什么？
> 21. 六阶段 × GCP 工具映射表能否复述？

## Chapter 8: Security 安全（p206）

> [!abstract] 本章主线
> **云安全的核心是硬件、软件、应用、数据和用户安全的组合**。云厂商提供**你用来构建应用的服务**。**云安全需要双方协作**：**厂商负责保护服务运行所在的基础设施**，**你负责保护你的数据**（用云厂商提供的最佳实践、模板、产品和方案）。
> **你的具体责任随你选择的云计算模型而变：IaaS / PaaS / Serverless。**
>
> **全章骨架 = 九大责任域（p209 / p211，必背）**：
> ① Infrastructure Security ② Network Security ③ Application Security ④ Secure Software Supply Chain ⑤ Data Security ⑥ Identity and Access Management ⑦ Endpoint Security ⑧ Security Monitoring and Operations ⑨ Governance, Risk, and Compliance
> 这九条在 **p245-p247** 会被完整复现一遍（这次带上具体服务）。

### Cloud Security Is Shared Fate（p209）

> [!tip] 定位（本章第一原则）
> 想到云安全时，有许多责任领域 —— **保护基础设施、保护网络、保护数据、保护应用、管理身份与访问、保护端点**。还有**用于安全运维和治理以及风险与合规管理的持续流程**。
> **但在云上构建应用最好的地方在于：你与云厂商共担安全责任。**
>
> **"Shared Fate（共担命运）"模型**：云安全**通常需要协作**，并**通常在"共担命运"模型下运作** —— **云厂商负责底层云基础设施的安全，你负责保护你部署在云上的应用**。
> 这给了你**实现应用和业务所需安全控制的灵活性和控制权**。**根据用例，你可以限制对敏感数据和项目的访问，或选择性地部署公共应用**。

**三条要记住的（p209，必背）**：

1. **Providers are responsible for securing infrastructure.**（厂商负责保护基础设施）
2. **You are responsible for securing your data.**（你负责保护你的数据）
3. **Providers help you with best practices, templates, products, and solutions.**（厂商用最佳实践、模板、产品和方案帮助你）

> [!warning] 易错点：是 "Shared Fate" 不是 "Shared Responsibility"
> 本书特意用了 **Shared Fate（共担命运）** 而非业界常见的 **Shared Responsibility（共担责任）**。
> 含义差别：**"责任"可以划清界限就不管了；"命运"意味着 Google 有动机把自身的安全能力产品化给你用**（BeyondCorp、reCAPTCHA、Chronicle、VirusTotal 都是这么来的）。**这是本书的一个立论点。**

#### Infrastructure Security（p209）

云厂商负责提供**基础设施安全**，包括**贯穿整个信息处理生命周期**的安全，例如**硬件基础设施、服务部署、存储服务、用户身份、Internet 通信，以及运维和设备安全**。

#### Network Security（p209）

**网络安全部分归厂商、部分归你**：

| 厂商负责 | 你负责 |
|---|---|
| 确保**其网络基础设施上的流量始终安全且加密**，且**与公共 Internet 上其他服务的通信是安全的**；因规模效应，还提供**固有的 DoS 防护** | **定义和执行你的应用边界**；**在团队和组织之间做项目隔离（segmentation）**；**管理员工的远程访问**；**实施额外的 DoS 防御** |

#### Application Security（p209）

**在云上构建应用或 API 时，你负责应用安全，包括扫描和测试**。应采用如下实践：

- **基于用户的认证和授权来允许和拒绝流量**；
- **使用或实现服务来阻挡 bot 和欺诈用户访问你的网站**。

#### Secure Software Supply Chain Security（p209）

**保护你的软件需要建立、验证并维护一条信任链（chain of trust）**，以**通过 attestations（证明/attestation）建立你代码的 provenance（出处）或 origin trail（来源轨迹）**，这些证明**在你的软件开发和部署全流程中被生成和检查**。

> **开源的 SLSA（Supply-chain Levels for Software Artifacts，软件制品供应链等级）** 是一个**端到端的供应链完整性框架**，你可以**增量采用**它以**提升你的安全姿态**。

#### Data Security（p209）

**数据安全是你与云厂商的共担责任**。**云厂商提供静态加密和传输加密**，而**你负责你应用的数据安全**。这包括**安全的密钥与机密管理、发现敏感数据、执行控制措施、以及防止泄露（exfiltration）和数据丢失**。

#### Identity and Access Management（p211）

**IAM 包括安全地管理用户生命周期和应用访问**。**身份安全**包括**创建和管理用户账号**，并**用两步验证保护用户账号**。**访问管理**还包括**安全地为用户提供他们所需资源的访问权限**，并确保**访问策略遵循最小权限（least privilege）规则 —— 没有人应拥有超出其所需的访问权限**。

#### Endpoint Security（p211）

端点安全对**定义对你系统的访问**至关重要。你需要确保：**打补丁和漏洞管理**、**防止失陷（compromises）**、**管理用户设备**，包括**评估那些定义"哪个设备可以访问你的应用或项目中的哪些资源"的策略**。

#### Security Monitoring and Operations（p211）

从**安全运营（SecOps）**视角看，在云中实现有效的安全与风险管理需要几个核心要求：**检测系统中的威胁、阻止它们、并对它们做出响应** —— 这些都是 SecOps 团队的职责。

#### Governance, Risk, and Compliance（p211）

这个领域包括**理解安全风险、定义和执行策略、以及通过取得认证来证明合规**。

> **Google 提供横跨 Google Cloud、Google Workspace 和互联设备、覆盖整个技术栈的能力** —— 本章后面会逐一覆盖。

### Defense in Depth at Scale 规模化纵深防御（p213）

> [!note] 核心观点（p213）
> **运行你应用的基础设施的安全性，是选择云厂商时最重要的考量之一。Google Cloud 的基础设施安全方法是独特的。**
> **Google 不依赖任何单一技术来保护其基础设施。相反，它通过渐进的层级（progressive layers）构建安全，交付纵深防御（defense in depth）。**

**七层纵深防御（p213，必背）**：

| 层 | 要点 |
|---|---|
| **① Data center physical security 数据中心物理安全** | Google 数据中心采用**分层安全**：**定制设计的电子门禁卡、报警器、车辆访问屏障、周界围栏、金属探测器、生物识别**，以及**激光束入侵检测**。它们由**高分辨率摄像头 24/7 监控**，可**探测和跟踪入侵者**。**只有具备特定角色的获批员工才能进入** |
| **② Hardware infrastructure 硬件基础设施** | 从**物理场所**到**定制打造的服务器、网络设备、定制安全芯片**，再到**每台机器上运行的底层软件栈** —— **整个硬件基础设施由 Google 控制、保护和加固** |
| **③ Service deployment 服务部署** | 任何**运行在 Google 基础设施上的应用二进制**都被安全部署。**服务之间不假设信任**，并**用多种机制来建立和维护信任**。**Google 基础设施从一开始就是为多租户而设计的** |
| **④ Storage services 存储服务** | **存储在 Google 基础设施上的数据自动静态加密**，并**为可用性和可靠性做了分布**。这有助于**防范未授权访问和服务中断** |
| **⑤ User identity 用户身份** | **身份、用户和服务都被强认证**。对敏感数据的访问**由高级工具保护，如抗钓鱼的安全密钥（phishing-resistant security keys）** |
| **⑥ Internet communications Internet 通信** | **通过 Internet 到 Google 云服务的通信在传输中加密**。**基础设施的规模使其能吸收许多分布式拒绝服务（DDoS）攻击**，且**多层保护进一步降低任何 DDoS 影响的风险** |
| **⑦ Operational and device security 运维与设备安全** | **Google 运维团队用严格的安全实践开发和部署基础设施软件**。他们**24x7x365 检测威胁并响应事件**。**因为 Google 运行在提供给 GCP 客户的同一套基础设施上，所有客户都直接受益于这种安全运维和专业知识** |

> [!info] 建议复习原书图表：第 212 页（整页大图，无正文）
> 核心结论：**p212 是"七层纵深防御"的洋葱图**。看书时要抓的是**"没有任何单一技术被依赖"**这一点 —— Google 的安全是**层层叠加**的，而不是靠一个银弹。

### End-to-End Provenance and Attestation 端到端出处与证明（p213）

**"from chip to chiller"（从芯片到冷水机组）**：Google 的硬件基础设施是**定制设计的**，以**精确满足包括安全在内的特定要求**。Google 服务器和软件**专为提供 Google 服务这一唯一目的而设计**。这些服务器是**定制构建的，不包含不必要的组件**，如**显卡或外设互连** —— **它们会引入漏洞**。软件同理，包括底层软件和服务器 OS —— **它是精简、加固过的 Linux 版本**。

**Titan 芯片**：Google 还**专门设计并内置了用于安全的硬件**。**Titan** 就是一个例子 —— 它是**专用芯片**，旨在**为云基础设施中的机器和外设建立硬件信任根（hardware root of trust）**。Google 还**构建了定制的网络硬件和软件**以**同时提升性能和安全**。所有这些**汇总到 Google 定制的数据中心设计**，其中包括**多层物理和逻辑保护**。

> [!note] 关键结论：为什么"出处追踪"这么重要
> **从硬件栈底部到顶部追踪 provenance**，使 Google 能够**控制其安全姿态的根基**。这帮助 Google **大幅减少"中间的供应商问题（vendor in the middle problem）"** —— **如果发现漏洞，可以立即采取措施开发并推出修复**。
> **这种控制水平使 Google Cloud 及其客户的暴露面都大大减少。**

### Application Security 应用安全（p215）

**背景**：**Google 拥有并运营世界上最大的骨干网络之一**来连接其数据中心。**当你的流量在 Google 网络上时，它不再经过公共 Internet** —— 使它**更不容易被攻击、拦截或操纵**。**数据在传输中加密**，且**网络的规模提供了健壮的 DoS 防护**。除这种固有的网络安全外，你还可使用服务来**进一步保护你的应用免受基于网络的威胁和攻击**。

**你在构建网站、Web 应用或基于 API 的服务时，需要考虑保护它们免受以下攻击（p215，必背）**：

| 攻击类型 | 说明 |
|---|---|
| **Bot Attacks** | **"机器人"/脚本化攻击**可被用于**搞垮一个站点**或**用于欺诈** |
| **DDoS Attacks** | 这些攻击可导致**非计划的应用停机** |
| **Credential Theft 凭证盗窃** | 形式多样：从**钓鱼获取用户名和密码**，到**使用泄露的凭证访问系统或账号** |
| **Application Fraud 应用欺诈** | 形式多样，如恶意行为者**使用被盗或欺诈身份进行购买**（**门票、限量发售商品**）或**申请信用卡或银行贷款** |
| **API Attacks** | 可包括**针对某组织 API 的 DDoS 攻击**，或 **bot 或恶意行为者试图利用 API 获取敏感信息**，或**将 API 用于其他恶意活动** |

#### Cloud Load Balancing（p215）

- 当你使用 **HTTP(S) Load Balancing** 时，你使用的是**基于代理的第 7 层负载均衡器**，它使你能够**在单个外部 IP 地址之后运行和扩展你的服务**。
- **它运行的规模**提供了**对第 3 层和第 4 层容量型与协议型 DDoS 攻击的自动防御**。
- 它还提供 **SSL offload（SSL 卸载）特性**，使你能够**集中管理 SSL 证书和解密**，以**在你的负载均衡层和后端层之间实现最高级别的安全性**。

**WAAP 解决方案**：你可以通过使用 **Google Cloud 的 Web App and API protection (WAAP) 方案**来**保护你面向 Internet 的应用免受所有这些攻击**。

> [!note] 核心考点：WAAP = 三件套（**必背**）
> **WAAP = Cloud Armor + reCAPTCHA Enterprise + Apigee**
> （p245 复述时扩展为四件套：**Cloud Load Balancing + Cloud Armor + reCAPTCHA Enterprise + Apigee API Gateway**）

#### DDoS Protection and Web Application Firewall: Cloud Armor（p215）

- **Cloud Armor 与 Cloud Load Balancing 协同工作**，帮助**缓解基础设施 DDoS 攻击**。
- 它可以**按地理位置**或**按一系列第 7 层参数**（如**请求头、cookie 或查询字符串**）**过滤传入的 Web 请求**。
- **每条 Cloud Armor 安全策略由一组规则组成**，这些规则**基于条件过滤流量**，条件如**传入请求的 IP 地址、IP 段、地区代码（region code）或请求头**。
- **它同时是一个成熟的 WAF（Web 应用防火墙）**，**包含来自 ModSecurity Core Rule Set 的预配置规则**，用于**防范最常见的 Web 攻击和漏洞利用尝试**，如 **SQL 注入（SQL injection）**和**跨站脚本（cross-site scripting）**。
- **所有决策都被记录到 Cloud Logging 和 Monitoring 仪表盘**，给出**被允许、被拒绝或被预览（previewed）流量的细粒度视图**。

#### Bot and Fraud Protection with reCAPTCHA Enterprise（p217）

> [!tip] 定位
> **reCAPTCHA Enterprise 是一项企业云服务，提供欺诈和 bot 防护**。它**利用了 Google 在 reCAPTCHA 服务上的经验教训**（该服务**已保护了网络上数百万站点**）。

| 要点 | 说明 |
|---|---|
| **信号来源** | 系统**从浏览器中的 JavaScript 客户端或应用中的 SDK 引入许多信号**，并**逐站点学习什么是人类活动、什么是 bot 活动** |
| **Headless 无头** | 它是**无头的**（意味着**它可以与任何网站后端配合工作**），**不要求用户解视觉谜题** |
| **风险评分** | 系统**提供一个风险评分**，允许**基于风险采取渐进式动作** —— 如**要求第二因子**、**直接阻断或重定向**，或**放人类进来** |

#### API Security with Apigee（p217）

- **Apigee API 管理平台从开发和运维两个视角为 API 的整个生命周期提供单一管理点**。
- 平台**检查 API 请求**以**保护、扩展、适配、控制和监控 API 流量**。
- **Apigee 开箱即用的策略**使你能够**为 API 增加流量控制、性能增强和安全执行等特性，而无需编写任何代码或修改任何后端服务**。
- **为什么需要它**：**为 API 构建安全需要时间和大量专业知识**，但 **Apigee 安全策略让开发者用 OAuth、API key 校验和其他威胁防护能力来控制对 API 的访问**。
- **正向安全模型（positive security model）**：**Apigee 提供正向安全模型，它理解 API 请求的结构，从而能更准确地判定有效与无效请求**。
- **限流**：**API 流量可通过配额（quotas）被限流**以防止滥用并防御 DDoS 攻击。例如，**Apigee 可以对"账号注册"或"结账"这类操作施加与"商品目录搜索查询"不同的速率限制**。

#### Sample Web Application and API Security Architecture（p217）

**四步参考架构（必背）**：

1. 当用户尝试**登录网站或移动应用**时，**获取 reCAPTCHA token**；
2. **reCAPTCHA Enterprise 解读传入请求中的 token**，并**在 Cloud Armor 中执行 allow/deny 决策**；
3. **若 Cloud Armor 允许该请求**，则它被**转发到 Load Balancer**；
4. **Load Balancer 然后把请求发往相应的后端，中间经过 Apigee API Gateway** —— 后者**根据客户端凭证和配额来允许/拒绝或路由 API 调用**。

> [!note] 记忆锚点：防御顺序
> `reCAPTCHA（是不是人？）→ Cloud Armor（该不该放进来？L3-L7）→ Load Balancer → Apigee（这个 API 调用合不合规？凭证 + 配额）`

### Software Supply Chain Security 软件供应链安全（p219-p221）

> [!tip] 定位（p219）
> **保护你的软件需要建立、验证并维护一条信任链。该链条通过 attestations 建立你代码的 provenance 或 origin trail，这些证明在你的软件开发和部署全流程中被生成和检查。**
> **在 Google，内部开发流程通过代码审查、已验证的代码出处和策略执行实现了一种"环境安全（ambient security）"的水平，从而最小化软件供应链及相关风险。这些概念与提升开发者生产力是相辅相成的。**

#### Risk Points for a Software Supply Chain（p219）

**软件开发与部署供应链相当复杂**，在**源代码、构建和发布工作流**上都有众多威胁。常见威胁（**九条，必背**）：

| # | 威胁 |
|---|---|
| 1 | **提交"bad"源代码**（包括**攻陷或胁迫开发者**） |
| 2 | **攻陷源代码控制平台** —— 例如**取得 "admin" 访问权限** |
| 3 | **向构建流水线注入恶意行为** —— 如**从未提交的代码发起构建**，或**指定会修改行为的构建参数** |
| 4 | **攻陷构建平台以产出"bad"制品**（**特别是许多 CI 系统没有为同一项目内的"敌意多租户（hostile multi-tenancy）"做配置**，所以一个项目的"owner"能在团队不知情的情况下攻陷自己的构建） |
| 5 | **通过依赖项注入恶意行为**（**同样的攻击递归发生**） |
| 6 | **通过绕过 CI/CD 部署一个"bad"制品** |
| 7 | **攻陷包管理器/签名平台** |
| 8 | **诱骗用户使用一个"bad"资源而非合法资源**（例如 **typosquatting 域名抢注/仿冒包名**） |
| 9 | **在传输中修改制品**，或**攻陷开发生命周期中任一系统的底层基础设施** |

#### How Does Google Secure the Software Supply Chain Internally?（p219）

Google 内部采用若干实践来保护其软件供应链：

| 实践 | 说明 |
|---|---|
| **Zero Trust (BeyondCorp)** | **在复杂互联系统中对任何单一组件的隐式信任都可能造成重大安全风险** |
| **Incidence and vulnerability response playbook** | **规定动作、升级路径、缓解、解决以及对任何可能影响客户数据机密性、完整性或可用性的潜在事件的通知** |
| **Binary Authorization on Borg** | **通过在 Borg 上的 Binary Authorization 降低内部人员风险** —— 确保**在 Google 部署的生产软件经过了适当的审查和授权**，**特别是当该代码有能力访问用户数据时** |

#### What is SLSA?（p219）

**Google Cloud 正在对外分享这些实践，使整个社区都能受益。SLSA（Supply-chain Levels for Software Artifacts）是一个端到端的供应链完整性框架，是 Google 内部做法的开源友好版本。**

| 维度 | 说明 |
|---|---|
| **当前状态** | 一组**由行业共识建立的、可增量采用的安全指南** |
| **最终形态** | 与"最佳实践清单"的不同在于**它的可执行性（enforceability）**：它将**支持自动创建可审计的元数据**，这些元数据**可被送入策略引擎**，从而**给某个特定的包或构建平台授予 "SLSA certification"** |
| **设计目标** | **增量的、可操作的**，并**在每一步都提供安全收益** |
| **最高等级的含义** | **一旦一个制品达到最高等级，消费者可以确信它未被篡改，并可安全地追溯回源代码** —— 这**对当今大多数软件来说是困难的，甚至不可能做到的** |
| **等级** | **SLSA 由 4 个等级组成，SLSA 4 代表理想的终态。较低的等级代表增量里程碑，对应增量的完整性保证。** |

> [!warning] 语料缺失标注（p219-p220）
> 原文在此处写 "The requirements are currently defined as follows:"，但**紧接着的 SLSA 四个等级的具体要求表格在本 PDF 语料中缺失**（应为第 220 页的整页插图/表格，**PDF 抽取无文本**）。
> **本笔记不代为编造 SLSA 1-4 级的具体要求** —— **需回原书第 219-220 页查看该表格，或查阅 SLSA 官方规范。**

#### How Does Google Cloud Help You Secure Your Software Supply Chain?（p220）

**保护软件供应链涉及在软件生命周期中定义、检查和执行 attestations。**

##### Binary Authorization（p220）

**软件供应链安全中的一个关键要素是 Binary Authorization 服务**，它**通过 attestations 和策略检查来建立、验证并维护信任链**。**当代码或其他制品向生产推进时，会生成加密签名**。**在部署之前，attestations 会基于策略被检查**。

**第一步是理解你的供给（supply）** —— 即**你用来写代码所使用的库和框架**。

##### Code（p220）

- **开源在大量软件中被重度使用，而确定开源依赖的风险可能很具挑战性**。
- 为应对这一挑战，Google 推出了 **Open Source Insights** —— 一个**用于探索开源软件包的交互式可视化站点**。
- **Open Source Insights 的独特之处**：它提供**传递依赖图（transitive dependency graph）**，并**在一个地方提供跨多种语言的、持续更新的安全公告（security advisory）、许可（license）和其他数据**。
- 结合 **open source scorecards**（**为开源项目提供风险评分**），Open Source Insights 可被开发者用来**在数百万开源包中做出更好的选择**。

##### Build（p220-p221）

- **代码签入后，由 Cloud Build 构建。在这里，另一组 attestations 被捕获，加入你的信任链。** 例子包括：**运行了哪些测试、使用了什么构建工具和流程**。
- **SLSA 等级**：**Cloud Build 目前帮助达到 SLSA level 1**（它标识你软件供应链的安全等级）。
- **具体机制**：**Cloud Build 捕获构建配置的来源**，这可被用来**验证构建是脚本化的（scripted）** —— **脚本化构建比手工构建更安全，这是 SLSA 1 的要求**。
- **查询方式**：这些 provenance 和其他 attestations **可以用容器镜像 digest 查询** —— **digest 是镜像的唯一签名**。
- **为什么全托管更安全**：**Cloud Build 是全托管云服务** —— 这意味着**除开发者敏捷性外，该服务还为你提供一个锁定的环境来保护构建**，**大幅降低构建完整性被攻陷或构建系统被攻陷的风险**。
- **私有网络**：你可能还想**确保能在私有网络内强制执行安全边界**以保持数据和访问私有。**Cloud Build Private Pools 增加了对 VPC-SC 和私有 IP 的支持** —— 你可以**在自己的私有网络内利用这个锁定的无服务器构建环境**。

##### Test and Scan（p221）

- **构建完成后，它被存储在 Artifact Registry 中，在那里被自动扫描漏洞**。
- 这**生成额外的元数据**，包括**一条关于"某制品的漏洞结果是否满足某些安全阈值"的 attestation**。
- **这些信息由 Google 的 Container Analysis 服务存储** —— 它**结构化并组织一个制品的元数据**，使其**易于被 Binary Authorization 这类服务访问**。

##### Deploy and Run（p221）

- **构建、存储和扫描完镜像后，你就可以部署了。此时，沿供应链捕获的 attestations 会被 Binary Authorization 验证真实性。**
- **两种模式（必背）**：

| 模式 | 行为 |
|---|---|
| **Enforcement mode 强制模式** | **只有当 attestations 满足你组织的策略时，镜像才被部署** |
| **Audit mode 审计模式** | **策略违规被记录并触发告警**（但不阻断） |

- **适用范围**：**Binary Authorization 可用于 GKE 和 Cloud Run（preview）**，确保**只有经过适当审查和授权的代码被部署**。
- **持续验证**：**验证并不在部署时停止。Binary Authorization 还支持 continuous validation（持续验证）**，它**确保即使在部署之后仍持续符合已定义的策略**。**如果一个运行中的应用不再符合某条现有的或新加入的策略，会触发并记录告警**。

### Encryption 加密（p223-p225）

> [!tip] 定位
> **数据安全是组织安全姿态的重要部分。加密是数据安全的核心控制手段，而 Google Cloud 为静态（at-rest）、传输中（in-transit）乃至使用中（in-use）的数据提供多种加密选项。**

#### Encryption at Rest by Default（p223）

**为帮助保护你的数据，Google 对静态数据加密**，确保它**只能被授权的角色和服务访问**，并**对加密密钥的访问进行审计**。**数据在写入磁盘之前被加密**。

**机制四步（必背）**：

1. 数据**首先被"chunked"（分块）** —— **被拆成若干块 —— 每一块用它自己的数据加密密钥（data encryption key）加密**；
2. **每个数据加密密钥用一个密钥加密密钥（key encryption key）包裹（wrapped）**。**加密后的块和包裹后的加密密钥**随后**分布到 Google 的存储基础设施上**；
3. **如果一块数据被更新，它用一把新密钥加密，而不是复用现有密钥**；
4. 需要检索数据时，**该过程反向重复**。

> [!note] 关键结论（原文论证）
> 结果是：**即使攻击者攻陷了某个单独的密钥或取得了对存储的物理访问，他们仍然无法读取客户数据** —— 因为他们**必须识别出一个对象中的所有数据块、取回它们、并取回关联的加密密钥**。
> **记住这个"分块 + 各自密钥 + 密钥再包裹"的三层结构。**

#### Encryption in Transit by Default（p223）

- **所有通过 Internet 到 Google Cloud 的通信都需要正确终止的 TLS 连接**。
- **传输中加密**在你的数据**在你的站点与云厂商之间、或两个服务之间移动时**保护它（如果通信被拦截的话）。
- **这种保护通过以下方式实现**：**在传输前加密数据**；**认证端点**；**在到达时解密并验证数据**。
- **具体技术**：**TLS 常用于传输安全以加密传输中的数据**；**S/MIME 常用于邮件消息安全**。

#### Encryption in Use: Confidential Computing（p224）

**Confidential Computing 增加了"第三根支柱"** —— **通过在数据被处理时加密数据，保护你内存中的数据不被攻陷或泄露**。

- 你可以**用 Confidential VMs 和 Confidential GKE Nodes 加密使用中的数据**。
- 这**建立在 Shielded VMs 所提供的针对 rootkit 和 bootkit 的防护之上**。
- **实现机制**：**主内存加密使用片上（on-die）内存控制器内的专用硬件完成**。**每个控制器包含一个高性能 AES 引擎**。**AES 引擎在数据写入 DRAM 或跨 socket 共享时加密数据，并在数据被读取时解密**。
- **关键点**：**Google 无法访问该加密密钥**。

> [!note] 记忆锚点：加密三态
> **at rest（静态）→ in transit（传输中）→ in use（使用中，Confidential Computing）**。
> 第 1 章 p9 讲 GCE 时第一次提到 Confidential VM，这里（p224）给出完整解释。**两节串起来记。**

#### At-Rest Encryption Options（p224-p225）

> **虽然在某些情况下默认加密可能就够用了，但 Google Cloud 根据你的信任级别和业务需求提供其他选项。**

| 选项 | 机制 | 责任 |
|---|---|---|
| **Customer-Supplied Encryption Keys (CSEKs)** | 若你**需要以最小信任运行**，可用 CSEK —— 使你能够**维护自己独立的信任根**，并**在使用时通过 API 把密钥推送给 Google Cloud**。**这些密钥在执行特定操作所需的时间内被存储在 RAM 中** | **保护和"不丢失"密钥的负担与责任落在你身上**。**如果你的密钥被无意删除或丢失，Google 无法恢复你的数据。** |
| **Key Management Service (Cloud KMS)** | 你可以利用 **Google 全球可扩展的密钥管理系统**，同时**保持对密钥操作的控制**，包括**对你的密钥的完整审计日志**。这个方案**免除了你创建自己的密钥分发系统的需要**，同时**仍让你控制密钥的可见性**。<br>**用 KMS 时，在 Cloud KMS 中创建和维护的密钥被用作密钥加密密钥，替代 Google 默认的密钥加密密钥** | 共享 |
| **Hardware Security Modules (HSMs)** | 你还可以**可选地把密钥存储在一个云托管的 HSM 服务中**，它允许你**在一组 FIPS 140-2 Level 3 认证的 HSM 集群中托管加密密钥并执行密码学操作**。**Google 为你管理 HSM 集群** → 你**不必操心集群、扩缩或打补丁**。**因为 Cloud HSM 使用 Cloud KMS 作为其前端，你可以利用 Cloud KMS 提供的所有便利和特性** | 共享 |
| **Cloud External Key Manager (Cloud EKM)** | 用 Cloud EKM，你可以**使用你在受支持的外部密钥管理伙伴中管理的加密密钥**来保护 GCP 内的数据 | 你管密钥 |

> [!warning] 易错点：CSEK 是"最容易搞砸"的选项（原文明确警告）
> 原文："**It is very easy to get this wrong.**"
> **用 CSEK 你必须：① 极其小心；② 投资建设你自己的密钥分发系统**，以**按你应用的使用速率把密钥推送给 Google**。
> **Google 无法帮你恢复丢失的 CSEK 密钥下的数据。** → **除非有强合规要求，优先 Cloud KMS / Cloud HSM / Cloud EKM。**

**Cloud EKM 的工作方式（三步）**：

1. 首先，你**在受支持的外部密钥管理伙伴系统中创建或使用一个已有的密钥**。**这个密钥有一个唯一的 URI**；
2. 接着，你**授权你的 Google Cloud 项目访问该外部密钥管理伙伴系统中的这个密钥**；
3. 在你的 Google Cloud 项目中，你**使用该外部托管密钥的 URI 创建一个 Cloud EKM 密钥**。

> **Cloud EKM 密钥与外部密钥管理伙伴密钥协同工作以保护你的数据。外部密钥永远不会暴露给 Google。**

#### Other Data Security Services（p225）

除数据加密外，其他对 GCP 数据安全有用的服务：

- **VPC Service Controls** —— **通过隔离多租户服务来降低数据泄露风险**；
- **Data Loss Prevention（Cloud DLP）** —— 帮助**发现、分类和保护敏感数据**。

### Cloud DLP（p227）

> [!tip] 定位
> **问题背景**：**敏感数据可能出现在意想不到的地方** —— 例如，**客户可能在客服聊天或文件上传中无意间把敏感数据发给你**。而且**如果你在用数据做分析和机器学习，妥善处理敏感数据以保护用户隐私就是必须的**。**全面审视你的数据在哪里、如何被使用，然后创建流程确保它被妥善处理** —— **这就是 Cloud DLP 的用武之地**。

#### What Is DLP?（p227）

**Cloud Data Loss Prevention (DLP) 是一项全托管服务，旨在发现、分类并保护你在基于文本的内容和图像中的敏感数据**。

| 能力 | 说明 |
|---|---|
| **可见性与分类** | 帮助提供可见性并**在你的整个组织内分类敏感数据** |
| **降险** | 通过**检查和转换结构化和非结构化数据**来降低数据风险，使用**混淆（obfuscation）和去标识化（deidentification）方法**，如 **masking（掩码）和 tokenization（令牌化）** |
| **再识别风险分析** | 你可以**运行 reidentification（再识别）分析**以**增强你对数据隐私风险的理解**。<br>**再识别风险分析是分析数据以找出可能增加"主体被识别出"风险的属性或人口统计特征的过程。**<br>**例子**：一个包含**年龄、职位和邮编**等人口统计属性的营销数据集。**表面上这些属性看起来不具备识别性，但某种"年龄 + 职位 + 邮编"的组合可能唯一映射到一小群人甚至单个人**，从而**增加该人被再识别的风险**。<br>**度量指标**：这种分析包括**对统计属性的度量**，如 **k-anonymity（k-匿名）和 l-diversity（l-多样性）**，**扩展你理解和保护数据隐私的能力** |

#### How Does It Work?（p227）

**接口**：Cloud DLP 提供**多种接口**，包括**用于把它纳入既有系统的 API** 和**用于轻松、无代码集成的控制台 UI**。

| 接口类型 | 说明 |
|---|---|
| **Content API methods** | 让客户**在任何地方检查和转换数据**，并**允许实时交互**，如**保护实时流量** |
| **Storage methods（BigQuery、Cloud Storage、Datastore）** | 同时有 **UI 和 API 接口**用于分析，**适合扫描大量静态数据**。<br>例如 **UI 中的 Automatic DLP for BigQuery** 可以**自动发现和分类整个 GCP 组织**，并**持续运行**以**给出数据风险的可见性** |

**检测能力**：**检查和分类由 Google Cloud 的 DLP 技术驱动**，它**有超过 150 种内置信息类型（built-in information types）的检测器**，提供**丰富的自定义和检测规则**，并**支持多种格式**，包括**结构化表、非结构化文本，以及使用 OCR 的图像数据**。

#### A Variety of Deidentification Techniques（p227）

> [!note] 核心考点：8 种去标识化技术（**必背表**）

| 技术 | 机制 | 例子 |
|---|---|---|
| **Masking 掩码** | **用指定的固定字符替换给定数量的字符**，从而**完全或部分地掩盖一个字符串** | **掩盖账号或社会保险号中除最后四位以外的所有数字** |
| **Redaction 涂销** | **通过移除一个值来涂销它** | — |
| **Replacement 替换** | **把每个输入值替换为一个给定的值** | — |
| **Pseudonymization with secure hash 安全哈希假名化** | **用一个使用数据加密密钥生成的安全单向哈希替换输入值** | — |
| **Pseudonymization with format-preserving token 保格式令牌假名化** | **用格式保留加密（FPE）把一个输入值替换为一个"令牌"（token）或代理值，字符集和长度相同**。**保留格式有助于确保与有受限 schema 或格式要求的遗留系统的兼容性** | — |
| **Generalization bucketing 泛化分桶** | **用输入值所落入的"桶（buckets）"或区间来替换输入值，从而掩盖它们** | 把**具体年龄分桶为年龄段**，或把**离散值分桶为 "low"、"medium"、"high"** |
| **Date shifting 日期平移** | **按每个用户或实体把日期平移一个随机的天数**。这有助于**混淆实际日期，同时仍保留一系列事件或交易的顺序和持续时间** | — |
| **Time extraction 时间提取** | **提取或保留 Date、Timestamp 和 TimeOfDay 值的一部分** | — |

> Cloud DLP 的去标识化方法**可同时处理结构化和非结构化数据的混淆**，帮助**为几乎任何工作负载增加一层额外的数据保护和隐私**。

### 认证与授权：安全的三个 "A"（p229）

> [!note] 核心考点：三个 A（**必背**）
> **Authentication（AuthN）—— Who is the user?（用户是谁？）**
> **Authorization（AuthZ）—— What is the user allowed to do?（用户被允许做什么？）**
> **Auditing —— What are they doing?（他们在做什么？）**

| A | 定义 | GCP 中的实现 |
|---|---|---|
| **Authentication (AuthN)** | **通过一个私密形式的验证（例如密码、证书、密钥等）来识别用户的过程** | **Cloud Identity** 执行认证 |
| **Authorization (AuthZ)** | **认证本身不提供任何权限集合；授权用于设置用户在认证之后被分配的权限** | **Cloud IAM** 用于授权（**Cloud Identity 用于分配具有宽泛默认权限的管理员角色**） |
| **Auditing** | **监控某个特定身份访问或修改了哪些资源** | **Cloud Audit Logging** 帮助审计资源；**Reports API** 帮助审计 Cloud Identity 操作 |

> 本节聚焦**认证（authentication）**。

#### What Is Cloud Identity?（p229）

- **Cloud Identity 是 Google Cloud 的身份提供商（IdP）**。它**同时也是驱动 Google Workspace 的 identity-as-a-service (IDaaS) 方案**。它**为 Google Cloud 用户存储和管理数字身份**。
- 当你迁移到或开始使用 Cloud Identity 时，你**从 Google Admin console 为每个用户创建一个免费账号**。
- Cloud Identity 提供**用户生命周期管理、账号安全和单点登录（SSO）支持**。

**设置 Cloud Identity 是把你的组织接入 Google Cloud 的先决条件。三步流程**：

1. **设置 Cloud Identity 实例时**，你会被要求**添加一个你拥有的域名**（通常是**你公司的主域名**）；
2. 你会被要求**验证你拥有这个域名** —— **最常见的方式是在你的 DNS 记录中添加一条 TXT 记录**；
3. **验证完成后**，会**创建一个与你的域名同名的 Google Cloud organization**，你就可以**开始使用 Google Cloud** 了。

#### How Cloud Identity Connects with Google Cloud（p229）

- **身份可以通过多种方式导入 Cloud Identity**：**手动**、**通过 CSV 文件/导出**、或**使用 API 和工具**。
- **设置完成后，用户和组将被 Cloud IAM 用来授予对 Google Cloud 资源的访问权限**。

> [!warning] 易错点：Cloud Identity 角色 ≠ Cloud IAM 角色（原文明确强调）
> **Cloud Identity 角色用于用户/组管理**，**与 Google Cloud IAM 角色（管理对云资源的权限）是不同的**。
> **这是高频混淆点：同一个人在 Cloud Identity 里是"管理员"，不代表他在 GCP 里有资源权限。**

#### Authentication Options（p229-p231）

除用户名和密码外，有两个常用的认证选项。

##### 2-Step Verification (2SV) with Google Authentication（p229-p231）

**2SV 在用户名和密码之外增加一个第二因子。**

> [!warning] 易错点：并非所有 2SV 都一样（原文明确分级）
> **"Any 2SV is better than no 2SV, but not all the 2SV methods are the same."**
> **仍可被钓鱼的**：**SMS、备用码（backup codes）、一次性密码（OTPs）、移动推送提示（mobile push prompts）** —— 它们提供额外保护，但**仍可被钓鱼**。
> **高度抗钓鱼的**：**FIDO Universal 2nd Factor (U2F) 安全密钥**。
> **为什么 U2F 抗钓鱼**：**U2F 协议用密码学来验证用户身份和所访问网站的 URL**。**密钥留在设备上，所以没有服务器端共享密钥可供窃取** → **防护钓鱼、中间人（man-in-the-middle）和重放（replay）攻击**。

- **Google 推荐**：**为获得一流安全性，推荐使用安全密钥**；**为获得最优安全，管理员应考虑强制使用安全密钥**。
- **Titan Security Key**：Google 提供 **Titan Security Key**，它**包含由 Google 设计的专用固件以验证密钥的完整性**。**Android 和 iOS 设备也可以作为安全密钥使用（需要蓝牙）**。用 Titan Security Key，**用户体验类似于通过 Google 提示登录，但保护更强，因为该密钥使用 FIDO U2F 协议**。
- **第三方 IdP 的 2SV**：Cloud Identity 也提供**要求用第三方 IdP（如 Azure AD 或 Okta）做 2SV**的可能性。例如，用这个选项，**用户在 Azure AD 中输入密码登录，在 IdP（Azure AD）与 Google 之间成功完成 SAML 交换后**，他们会**被要求使用 Google 中设置的 2SV 方法作为额外的认证步骤**。

##### SSO Authentication with a Third-Party Identity Provider（p231）

你也可以**通过 SSO 把认证委托给一个第三方 SAML 2.0 兼容的身份提供商**，如 **Okta、Ping、Active Directory Federation Services (AD FS) 或 Azure AD**。这种方法通常意味着**更快的 Google Cloud 接入**，且**如果你已经在用兼容的 IdP， disruption 更小**。

###### User experience（p231）

**对员工来说，登录体验是这样的（四步）**：

1. **请求受保护资源时**，员工**被重定向到 Google Sign-In 屏幕**，该屏幕**提示他们输入电子邮件地址**；
2. **Google Sign-In 把你重定向到你的 IDaaS 的登录页**；
3. **你用你的 IDaaS 认证**。根据你的 IDaaS，这**可能要求你提供第二因子，如一个验证码**；
4. **认证之后，你被重定向回受保护的资源**。

###### Advantages（p231）

**使用一个外部 IDaaS 作为 IdP 和权威来源有以下优点**：

- 你为员工启用了**跨 Google 服务以及与你的 IDaaS 集成的其他应用的单点登录体验**；
- **如果你把 IDaaS 配置为要求多因子认证，该配置自动应用于 Google Cloud**；
- **你不需要与 Google 同步密码或其他凭证**；
- **你可以使用免费版的 Cloud Identity**。

> [!warning] 原文残句标注（p231）
> 该 advantages 列表的**最后一条只有一句不完整的 "When to use this architecture."**（何时使用这种架构）—— **其后内容在语料中缺失**（疑为该页的插图说明或排版残句）。
> **不代为补全。**

### What Is Cloud IAM?（p233）

> [!tip] 定位
> **一旦你用 Cloud Identity 识别出用户是谁（认证了他们），下一步就是定义他们在 Google Cloud 上能做什么（授权他们）**，以便他们能访问被允许使用的资源。
> **对 Google Cloud 资源的访问控制，对人类由 Cloud IAM 策略管理，对应用和服务由 service accounts 管理。**
>
> **Cloud IAM 帮助定义"谁能在 Google Cloud 上的哪里做什么"。它提供细粒度的访问控制和可见性，用于集中管理云资源。**

**IAM 策略（policy）与绑定（binding）**：

- **IAM 策略管理对 GCP 资源的访问控制**。它们是 **IAM bindings 的集合**，每个 binding **把一个 principal、一个 role、以及该策略所附加到的资源"绑"在一起**。
- **通常被认为的"授权组"，在 GCP 上就是一个 IAM binding**：**一个身份组与一个角色的并集，绑定到某个特定资源或层级节点**。

**Binding principals 可以是（p233，必背）**：

- **一个 org domain**（把该角色授予所有组织成员）；
- **一个 Workspace/Cloud Identity 用户**；
- **一个 Workspace/Cloud Identity 组**；
- **一个 service account**。

**三种角色类型（p233，必背）**：

| 类型 | 说明 |
|---|---|
| **Basic roles 基础角色** | **易于理解和应用，但包含宽泛的权限和范围**。例如 **owner 包含 editor 的权限** |
| **Predefined roles 预定义角色** | **很好地映射"允许用户使用哪些服务"的模型**。它们提供**更窄的按服务权限范围**；**需要多花一点力气，但比 primitive basic roles 更安全** |
| **Custom roles 自定义角色** | 让你**在组织、项目或服务级别定义自定义的权限范围**。虽然**这是最安全的选项**，但它**需要大量维护工作来管理依赖和更新** |

> [!warning] 易错点：三种角色的权衡
> **Basic = 好懂但过宽；Predefined = 折中（推荐）；Custom = 最安全但维护成本高。**
> 题目问"最安全"→ **Custom**；问"实践中推荐"→ **Predefined**。**别把两个答案搞混。**

#### IAM Conditions（p233）

**IAM 策略还可以绑定到基于资源和请求属性的条件（conditions）**。这让以下用例成为可能：

- **限时访问**：例如**只允许在工作时间访问**；
- **访问资源的子集**：例如**只授予对以 `webapp-frontend-` 为前缀的 VM 的访问权限**；
- **网络地址空间**：例如**只允许从公司网络访问**。

**更细的控制**：**IAM Conditions 还支持对"哪些角色可以被授予或撤销"的细粒度控制**。实践中这意味着**集中控制用户在其项目中可以使用哪些服务（通过 IAM 角色），同时仍给予团队在其项目上直接管理权限的自主权（只要那些权限是针对已批准的服务）**。

**Secure tags**：**IAM Conditions 还支持 secure tags**。**标签（tags）是在组织级别定义的、受访问控制保护的键值资源**，可**与层级节点（组织、文件夹、项目）关联**。**一旦标签关联到某个节点，它们就可以被设置在 IAM Conditions 中，以把角色分配限定到相关节点**。

#### Cloud IAM best practices（p235）

> [!note] 七条最佳实践（p235，必背）
> **使用 Cloud IAM 时，你应该用组（groups）把 IAM 策略映射到职能身份（functional identities）：**

1. **使用独立的身份组**作为**职能性 IAM 角色集合的接收方**，带**清晰的权限范围和边界（org、folder、project、resource）**；
2. **用组来镜像本地工作流**（**网络、DevOps 等**）或**映射到新的云特定工作流**；
3. **从你的事实来源（source of truth）同步组**，使其**加入/离开流程是共享的**；
4. **为组名定义并强制执行命名规范**；
5. **通过使用文件夹（folders）来最小化 IAM 策略的应用点**；
6. （可选）**当特定的跨团队职能在不同团队间共享时，嵌套组**；
7. （可选）**通过 `iam.allowedPolicyMemberDomains` 组织策略强制域名成员资格**。

#### What Are Service Accounts?（p235）

- **Service accounts（服务账号）是应用和服务使用的一种特殊账号**。**非人类访问 Google Cloud API 和服务通常通过服务账号完成**。
- 它们**像大多数其他资源一样在项目内被创建和管理**。
- **因为它们通常被服务使用，所以它们没有关联密码，也不能通过浏览器或 cookie 登录**。
- **认证方式**：通过**私钥/公钥对**（**Google 管理或客户管理**）或**身份联邦（identity federation）**。
- **模拟（impersonation）**：它们**可以被普通用户或其他服务账号（通过 IAM 角色）模拟**。

#### Service Account Types（p235）

| 类型 | 说明 |
|---|---|
| **User-managed 用户管理** | **由你创建，像所有其他资源一样被管理**。**默认不分配 IAM 角色**。**可通过 key、VM 关联或 impersonation 使用** |
| **Service default 服务默认** | **在 API 激活时创建**。**当没有选择客户服务账号时默认使用**。例如 **Compute Engine 有一个供 VM 使用的默认服务账号**。**它们有固定的命名约定，且在创建时被分配 editor IAM 角色** |
| **Google-managed（robots 或 service agents）** | **在 API 激活时创建**。**被 Google Cloud 服务用来在客户资源上执行操作**，因此**它们被创建时就带有特定 IAM 角色**。**Compute Engine robot 账号就是 Google 管理的服务账号的一个例子** |

> [!warning] 易错点：默认服务账号"天生带 Editor"
> **Service default 账号在创建时被分配 editor IAM 角色**（几乎等于项目级写权限）。
> 这是 GCP 安全实践中最常被点名的问题，也是下一条最佳实践的直接动因。

#### Service Account Credentials（p235）

| 类型 | 说明 |
|---|---|
| **Google-managed keys** | **密钥对的公钥和私钥部分都存储在 Google Cloud 中，自动轮换，并受保护**。**可通过把服务账号关联到 VM 或其他计算服务来使用，或通过从另一个身份做 impersonation 来使用** |
| **User-managed keys** | **你（作为客户）拥有公钥和私钥两部分，并负责轮换和保护它们**。**密钥对可以从 Google Cloud 创建，也可以在外部创建后把公钥部分上传到 Google Cloud**。**通过客户管理的私钥使用**。**密钥创建可通过组织策略加以限制** |

> **最佳实践：当你需要为受信任的身份授予对资源的有限访问时，使用短期凭证（short-lived credentials）。**

#### Service Account Best Practices（p237）

| 实践 | 说明 |
|---|---|
| **不要滥用默认服务账号** | **从工作流角度看，默认服务账号在权限上过于慷慨（即 Project Editor）**。**好的做法是创建特定于应用的账号，并只授予所需的权限** |
| **用服务账号做选择性防火墙** | **服务账号可被用于选择性地应用防火墙**。例如：**为服务账号 `webapp-fe` 的 VM 开放 443 端口（HTTPS）** |
| **集中管理** | **在专用项目上创建服务账号**以实现集中管理 |
| **轮换密钥** | **与用户管理密钥相关的一个主要安全风险是密钥被攻陷** —— 无论是**被恶意获取**，还是**因把密钥嵌入代码而误发布**。**为降低这一风险，频繁轮换密钥** |
| **用 VPC SC 限访问** | **VPC Service Controls 帮助限制谁能访问 Google Cloud 服务**（**这正是服务账号最终的目的**）。例如：**只允许从本地 IP 段访问（在互连时）**。**这极大缩小你的攻击面** |
| **主动监控** | **把服务账号与主动手段结合，用 Forseti 对需要轮换的旧密钥发出告警** |

### BeyondCorp 与零信任（p239-p241）

#### What Is BeyondCorp?（p239）

> [!note] 定义（p239）
> **2011 年，Google 为企业访问管理提出了一种新方法：零信任安全模型的 BeyondCorp 实现。**
> 它**起初是 Google 内部的一个举措**，旨在**让每位员工都能在不使用 VPN 的情况下从不信任的网络工作**。
> **BeyondCorp 把访问决策从网络边界（network perimeter）转移到个体用户和设备**，从而**使员工能从任何位置更安全地工作**，并**转变他们的工作方式**。

#### What Is BeyondCorp Enterprise?（p239）

**BeyondCorp Enterprise 是 Google Cloud 对零信任访问模型的商业实现。有了这个模型，没有人能访问你的资源，除非他们满足编码在"按资源访问策略"中的所有规则和条件。**

**工作方式**：

- 员工**使用 Chrome（或基于 Chromium 的浏览器）**，它**内置威胁和数据防护**，像平常一样访问应用和资源；
- **Google 网络保护并把流量代理到资源**，并使组织能够**强制执行上下文感知策略**（使用**身份、设备信息、位置、一天中的时间、员工正在使用的网络**等因素）来**授权访问**。

**两大核心能力（p239，必背）**：

| 能力 | 说明 |
|---|---|
| **Richer access controls 更丰富的访问控制** | **通过使用终端用户请求的上下文来保护对系统（应用、虚拟机、API 等）的访问**，以确保**每个请求都被认证、被授权、并尽可能安全** |
| **Threat and data protection 威胁与数据防护** | **通过以下方式为你的企业设备带来安全**：**保护用户免受复制粘贴等泄露风险**、**把 DLP 延伸到浏览器中**、以及**帮助防止恶意软件进入企业管理的设备** |

#### How Does BeyondCorp Enterprise Work?（p239）

**IAP 是 BeyondCorp Enterprise 的核心**，让你**授予对你的 HTTPS 应用和资源的访问权限**。**一旦你把应用和资源设置在 IAP 之后，你的组织就可以制定细粒度的访问策略，由 IAP 来执行**。**BeyondCorp Enterprise 可以基于用户设备属性、一天中的时间和请求路径等属性来限制访问**。

**BeyondCorp Enterprise 构建在四个 GCP 产品之上（p239，必背）**：

| 产品 | 作用 |
|---|---|
| **Identity-Aware Proxy (IAP)** | 让员工**在不使用 VPN 的情况下从不信任的网络访问企业应用和资源** |
| **Identity and Access Management (IAM)** | Google Cloud 的**身份管理与授权服务** |
| **Access Context Manager** | 一个**规则引擎**，通过**定义好的访问层级（tiers of access）**实现**细粒度访问控制** |
| **Endpoint Verification** | 一个 **Google Chrome 扩展**，**收集用户设备状态和元数据** |

#### Gathering Device Information（p239-p241）

- **Endpoint Verification 收集员工设备信息**，包括**加密状态、操作系统和用户详情**。
- **一旦通过 Google Admin Console 启用**，你可以**把 Endpoint Verification Chrome 扩展部署到公司设备上**。**员工也可以把它安装在他们受管理的个人设备上**。
- 这个**扩展收集并报告设备信息**。**最终结果是：一份访问你公司资源的所有公司设备和个人设备的清单（inventory）**。

#### Limiting Access（p241）

- **通过 Access Context Manager，你创建访问级别（access levels）来定义访问规则**。**应用在你的资源上的访问级别与 IAM Conditions 一起，基于各种属性强制执行细粒度访问控制**，包括 **IP 子网、地区、principal 和 device attributes**。
- **当你创建一个基于设备的访问级别时，Access Context Manager 会引用由 Endpoint Verification 创建的设备清单**。例如，**一个访问级别可以把访问限制为"只使用加密设备的员工"**。**再配合 IAM Conditions，你可以增加这个访问级别的粒度，例如只允许在上午 9:00 到下午 5:00 之间访问**。

#### Securing Resources with IAP（p241）

- **IAP 把所有东西串联起来 —— 它让你把 IAM Conditions 应用到 Google Cloud 资源上**。
- **IAP 让你为通过 HTTPS 和 SSH/TCP 流量访问的 GCP 资源建立一个中央授权层**。**有了 IAP，你可以建立一个资源级别的访问控制模型，而不必依赖网络级防火墙**。
- **一旦被保护起来，你的资源对任何员工、从任何设备、在任何网络上都可用** —— **只要该员工、该网络和该设备都满足访问规则和条件**。

#### Applying IAM Conditions（p241）

- **IAM Conditions 使你能够为 GCP 资源定义并强制执行基于属性的条件访问控制**。有了 IAM Conditions，你可以**选择只在配置的条件被满足时才向 principals 授予权限**。
- **IAM Conditions 可以用多种属性限制访问，包括访问级别（access levels）**。**条件（Conditions）在资源的 IAM 策略的 IAP 角色绑定（IAP role bindings）中被指定**。

**BeyondProd（p241，补充概念）**：

> **由于用户的凭证可能被恶意行为者获取，一个聚焦于边界的安全模型是不够的。同样，任何与更大世界交互的软件都需要多层次的防护。**
> 因此，**对你运营生产环境的方式应用零信任方法是合理的** —— **涵盖软件的构思、生产、管理以及与其他软件交互的方式**。
> **Google 发布了一份关于其 BeyondProd 模型的白皮书**，解释他们**如何保护其云原生架构**，并帮助组织**学会把零信任安全原则应用到这一领域**。

> [!note] 记忆锚点：BeyondCorp vs BeyondProd
> **BeyondCorp = 员工的零信任访问（人 → 企业应用，替代 VPN）**；
> **BeyondProd = 生产环境的零信任（服务 → 服务，云原生架构）**。
> 两者都是 Google 的零信任实践，但**对象不同：一个对人，一个对生产**。

### What Is Security Command Center?（p243）

> [!tip] 定位
> **问题背景**：**迁到云会带来一个根本性问题：如何有效地管理安全和风险姿态。** 从 SecOps 视角看，在云中实现有效的安全与风险管理需要几个核心要求。以下是**四个对 SecOps 至关重要的大要求（p243，必背）**：
> 1. **需要一个单一的、以安全为中心的视图**，覆盖你环境中**所有云资源和策略**；
> 2. **知道资源和策略是否按预期配置**；
> 3. **可靠地检测威胁**，使你的工作负载安全；
> 4. **持续证明你在维持合规、透明和问责**。
>
> **Security Command Center 专注于解决这些支柱。**

**定义**：**Security Command Center 是 Google Cloud 的原生安全与风险管理平台**。它**持续监控你的 Google Cloud 环境**，让你能够：

| 能力 | 说明 |
|---|---|
| **Gain visibility 获得可见性** | 你获得**对所有 GCP 资源的实时监控** |
| **Discover Vulnerabilities 发现漏洞** | 它**检测你资源上的错误配置**以及**与你的 Web 应用相关的漏洞**（例如 **OWASP Top 10**） |
| **Detect Threats 检测威胁** | 它帮助**检测针对你环境的外部威胁**，如**针对你的 GCP 资源的恶意活动**，以及**跨你组织的未授权行为** |
| **Maintain Compliance 维持合规** | 它帮助你**应对行业基准和标准**，提供**把关键技术控制与漏洞和错误配置关联起来的持续报告** |

#### How Does Security Command Center work?（p243）

**Security Command Center 具有各种内建服务，它们汇总到一个单一窗格（single pane of glass），以允许对你在 GCP 中的安全进行监督。**

| 内建服务 | 作用 |
|---|---|
| **Cloud Asset Inventory** | **发现你的 GCP 环境中的资产**。它与 Security Command Center 紧密集成，使你能够**在一处发现、监控和分析你所有的资产** |
| **Security Health Analytics** | **识别你 GCP 环境中的错误配置**。它还**把这些发现与行业标准和合规基准关联起来** |
| **Web Security Scanner** | **发现 Web 应用漏洞** —— 它**自动检测运行在 GCP 中的 Web 应用并开始扫描它们的漏洞** |
| **Event Threat Detection** | **检测威胁** —— 一个**分析平台日志以识别恶意活动**的服务 |
| **Container Threat Detection** | **呈现容器部署中最可疑的活动** |

**Security Command Center 的持续监控和分析自动为你提供以下关键产出**：

1. **一个资产视图（asset view）** —— 提供**你的资源和策略的实时视图**、**清单的变更**，以及**与每个资产关联的安全发现**；
2. **一组整合的安全发现（security findings）** —— **横跨你 GCP 环境中的错误配置、漏洞和威胁**。**Security Command Center 给你一个带优先级的安全发现视图**，帮助你处理潜在的安全问题；
3. **一个合规视角的视图** —— 通过**把它跟踪的所有错误配置和漏洞与行业标准相关联**，看你的合规状况如何。**行业标准包括 CIS、PCI DSS、NIST 800-53 和 ISO 27001**。**Security Command Center 提供按这些标准分段的合规报告**，你可用来**跟踪你的环境与这些行业推荐基准的技术控制的对比情况**。

**集成**：**Security Command Center 还给你建议和修复步骤以便你采取行动**。**你也可以把这些发现发到你的安全生态系统中**，例如 **SOAR（安全编排、自动化与响应）**或 **SIEM（安全信息与事件管理）平台**。

### 全章总结：九层安全能力 × GCP 服务（p245-p247）

> [!abstract] 本章结论章：把 p209/p211 的九大责任域映射到具体服务（**必背**）

#### Infrastructure Security（p245）

**Google 的技术栈通过渐进的层级构建安全，在规模上交付真正的纵深防御。**

- **Google 的硬件基础设施是 "from chip to chiller"（从芯片到冷水机组）定制设计的**，以精确满足特定要求；
- **其软件和 OS 是精简、加固过的 Linux 版本**；
- **Titan 专用芯片帮助建立硬件信任根**；
- **这种端到端的 provenance 和 attestation 帮助 Google 大幅减少 "vendor in the middle"（中间的供应商）问题**。

#### Network Security（p245）

**网络安全部分归厂商、部分归你** —— **你负责定义和执行你的应用边界、在团队和组织之间做项目隔离、管理员工的远程访问、以及实施额外的 DoS 防御**。

| 服务 | 作用 |
|---|---|
| **Google Cloud VPC** | 提供**多个 region 之间的私有连接，而无需跨越公共 Internet 通信**。你可以**为整个组织使用单个 VPC，在项目内隔离** |
| **VPC flow logs** | **捕获进出网络接口的 IP 流量信息**，帮助**网络监控、取证（forensics）、实时安全分析和费用优化** |
| **Shared VPC** | 帮助**配置一个 VPC 网络以在你组织内的多个项目间共享**。**连接路由和防火墙被集中管理**。你还可以**用一个全球分布式防火墙对你的网络分段**以限制对实例的访问 |
| **Firewall Rules Logging** | 让你**审计、验证和分析你的防火墙规则的效果** |
| **VPC Service Controls** | **把边界安全扩展到管理 Google Cloud 服务**，通过**阻止来自未授权网络的访问** |

#### Application Security（p245）

**在云上构建应用或 API 时，你负责应用的安全，包括扫描和测试。**

- **基于用户的认证和授权来允许和拒绝流量**；
- **使用或实现服务来阻挡 bot 和欺诈用户访问你的网站**。

**WAAP 方案是以下四者的组合（p245 的四件套版本，与 p215 的三件套略有出入，见下方标注）**：

| 组件 | 作用 |
|---|---|
| **Cloud Load Balancing** | 提供**对第 3 层和第 4 层 DDoS 攻击的自动防御** |
| **Cloud Armor** | **按地理位置或按一系列第 7 层参数**（如请求头、cookie 或查询字符串）**过滤传入的 Web 请求** |
| **reCAPTCHA Enterprise** | 提供**对 bot 和欺诈用户的防护** |
| **Apigee API Gateway** | **通过针对 DDoS 攻击限流 API 流量来保护 API 后端**，并**用 OAuth、API key 校验和其他威胁防护能力控制对 API 的访问** |

> [!warning] 原文口径差异标注（p215 vs p245）
> **p215**：WAAP 是 **Cloud Armor + reCAPTCHA Enterprise + Apigee** 三者的组合；
> **p245**：WAAP 是 **Cloud Load Balancing + Cloud Armor + reCAPTCHA Enterprise + Apigee API Gateway** 四者的组合。
> **两处不一致**（p245 多算了 Cloud Load Balancing，且把 Apigee 写作 "Apigee API Gateway"）。
> **理解要点：核心三件套是 Armor / reCAPTCHA / Apigee，Cloud Load Balancing 是它们共同的承载平台（Cloud Armor 必须配合 LB 工作）。**

#### Software Supply Chain Security（p245-p246）

**保护你的软件需要建立、验证并维护一条信任链**，以**通过 attestations 建立你代码的 provenance 或 origin trail**，这些证明**在你的软件开发和部署全流程中被生成和检查**。**开源 SLSA（Supply Chain Levels for Software Artifacts）是一个端到端的供应链完整性框架**，你可以**增量采用**以**提升你的安全姿态**。

**在 Google，Cloud Binary Authorization 服务通过在 SDLC 流程的不同步骤上的 attestations 和策略检查，建立、验证并维护信任链**：

| 步骤 | 服务 / 做法 |
|---|---|
| **Code** | 用 **Open Source Insights** 识别开源代码中的**依赖、安全公告和许可** |
| **Build** | **Cloud Build** 捕获**另一组 attestations**（**运行了哪些测试、使用了什么构建工具**等）以加入你的信任链 |
| **Test and scan** | **构建完成后存储在 Artifact Registry 中被自动扫描漏洞** |
| **Deploy and run** | **Binary Authorization 验证真实性，并在 attestations 满足组织策略时部署**。**它甚至在部署后持续验证对策略的符合性** |

#### Data Security（p246）

**数据安全是你与云厂商的共担责任**。**云厂商提供一些内建在基础设施中的能力，如静态和传输中的数据加密**，而**你负责你应用的数据安全** —— 包括**安全的密钥与机密管理、发现敏感数据、执行控制、防止泄露、防止数据丢失**。

**加密选项全景（p246，必背）**：

| 需求 | 选项 |
|---|---|
| 默认 | **Google Cloud 提供静态加密和传输加密** |
| 想加密"使用中"的数据 | **Confidential Computing** |
| 想用自己的密钥加密 | **自带密钥（CSEK）**、**Google 托管的 KMS**、**HSM**、**外部密钥管理器（EKM）** |
| 想发现/分类/保护敏感数据 | **Cloud DLP** |

#### Identity and Access Management (IAM)（p246）

**IAM 需要安全地管理用户生命周期和应用访问，包括用户的认证和对这些用户到适当服务的授权。**

- **在 GCP 中，Cloud Identity 是提供认证选项的 IdP**。它**为云用户存储和管理数字身份**，还提供**两步验证**和**与第三方身份提供商（如 Okta、Ping、ADFS 和 Azure AD）的 SSO 集成**。
- **一旦认证完成，Cloud IAM 提供授权**（**谁能在 Google Cloud 上的哪里做什么**），通过**提供细粒度访问控制和可见性来集中管理云资源**。**IAM 策略管理对 GCP 资源的访问控制，IAM Roles 帮助设置细粒度权限**。
- **BeyondCorp Enterprise 为对你的应用和资源的访问实施零信任模型**。**没有人能访问你的资源，除非他们满足编码在按资源访问策略中的所有规则和条件**。

> [!warning] 原文笔误标注（p246）
> 原文列举第三方 IdP 时写作 "**Okata**, Ping, ADFS, and Azure AD"。
> **"Okata" 应为 "Okta"**（p231 同一章内正确拼写为 Okta）。**这是拼写错误。**

#### Endpoint Security（p246）

**端点安全对保护用户和访问至关重要**。你需要确保**打补丁、防止失陷、管理用户设备**，包括**定义"哪个设备可以访问你的应用或项目中哪些资源"的策略**。

| 服务 | 作用 |
|---|---|
| **Safe Browsing / Web Risk API** | 让**客户端应用对照 Google 持续更新的不安全 Web 资源列表检查 URL**。有了 Safe Browsing 你可以：<br>① **基于平台和威胁类型，对照 Google 的 Safe Browsing 列表检查页面**；<br>② **在用户点击你站点中可能通向受感染页面的链接之前警告他们**；<br>③ **阻止用户从你的站点发布指向已知受感染页面的链接** |
| **Device Management** | 为确保公司数据受控，**Device Management 让你管理与你组织关联的移动设备**，如**智能手机、平板、笔记本和台式机** |

#### Security Monitoring and Operations（p247）

**从 SecOps 视角，你需要在云中预防、检测、响应和修复威胁。在 GCP 中你可以用以下特性做到**：

| 特性 | 说明 |
|---|---|
| **Security Command Center** | **持续监控你的 GCP 环境中的错误配置、检测威胁和恶意活动，并帮助维持合规** |
| **Audit Logs** | **Cloud Logging 提供审计日志**，记录**你的 GCP 资源内的管理活动和访问**。**审计日志帮你回答"谁做了什么、在哪里、什么时候？"** |
| **Access Transparency** | **日志记录 Google 人员在访问客户内容时所采取的操作** |
| **Cloud IDS** | **Cloud Intrusion Detection System 提供托管的、云原生网络威胁检测**，针对**恶意软件、间谍软件以及命令与控制（command-and-control）攻击** |

> [!note] 关键结论：Audit Logs vs Access Transparency 的分工
> **Audit Logs = 记录"你和你的用户"做了什么**；
> **Access Transparency = 记录"Google 人员"做了什么**。
> 两者合起来才构成完整的审计链条。这个区分在第 5 章 p129 的 Cloud Operations 部分首次出现，这里（p247）是完整表述。

#### Governance, Risk, and Compliance（p247）

**Google Cloud 符合主要的安全认证，如 PCI DSS、FedRAMP、HIPAA 等。Google Cloud 产品定期接受对其安全、隐私和合规控制的独立验证，取得认证、鉴证（attestations）和审计报告以证明合规。**

> [!question] 第 8 章自测
> 1. "Shared Fate" 模型的三条记住什么？与 "Shared Responsibility" 的差别？
> 2. 九大责任域是哪些？
> 3. 七层纵深防御分别是什么？
> 4. "from chip to chiller" 指什么？Titan 芯片的作用？"vendor in the middle" 问题怎么缓解？
> 5. 五种应用攻击类型？
> 6. WAAP 由哪些组件构成？（注意 p215 与 p245 的口径差异）
> 7. Cloud Armor 的过滤维度？预配置规则来自哪个规则集？防哪两类攻击？
> 8. reCAPTCHA Enterprise 的三个特点（headless / 风险评分 / 信号来源）？
> 9. Apigee 的"正向安全模型"指什么？限流怎么差异化？
> 10. WAAP 参考架构的四步顺序？
> 11. 软件供应链的 9 个风险点？
> 12. Google 内部保护供应链的 3 项实践？
> 13. SLSA 是什么？4 个等级中哪个是理想终态？（注意等级详情表在语料中缺失）
> 14. 供应链四步（Code / Build / Test-Scan / Deploy-Run）各用什么服务？
> 15. Binary Authorization 的 enforcement 与 audit 模式区别？是否支持部署后持续验证？
> 16. 静态加密的四步机制？为什么攻击者拿到一把密钥也读不到数据？
> 17. 加密三态？Confidential Computing 用什么硬件实现？Google 能拿到密钥吗？
> 18. CSEK / Cloud KMS / Cloud HSM / Cloud EKM 的区别与责任划分？为什么 CSEK 最容易搞砸？
> 19. Cloud DLP 的 8 种去标识化技术？再识别风险分析用什么指标度量？内置检测器数量？
> 20. 三个 A（AuthN / AuthZ / Auditing）各由哪个 GCP 服务实现？
> 21. 设置 Cloud Identity 的三步？Cloud Identity 角色与 Cloud IAM 角色的区别？
> 22. 哪些 2SV 方法仍可被钓鱼？为什么 FIDO U2F 抗钓鱼？
> 23. SSO 第三方 IdP 的四步登录体验？四点优势？
> 24. IAM binding 的三要素？三种角色类型的权衡？IAM Conditions 的三个用例？
> 25. 三种服务账号类型？默认服务账号带什么角色？
> 26. BeyondCorp 的起源年份与核心转变？BeyondCorp Enterprise 的两大能力？四个构建块？
> 27. BeyondCorp vs BeyondProd 的区别？
> 28. Security Command Center 解决的四个 SecOps 要求？五个内建服务？关联哪些合规标准？
> 29. Audit Logs 与 Access Transparency 的分工？

---

## 复习检查清单

> [!abstract] 全书复盘：一张"抽象金字塔 + 数据流水线"双图
> - **纵向（抽象金字塔）**：Bare Metal / VMware Engine → **Compute Engine** → **GKE** → **Cloud Run** / App Engine → Cloud Functions / Eventarc。越往上，你管的越少、按量计费越细、启动越快、但可移植性与可控性越差。
> - **横向（数据流水线五步）**：Ingest（**Pub/Sub** / IoT Core / Transfer）→ Store（**Cloud Storage** / **Cloud SQL** / **Cloud Spanner** / **Bigtable**）→ Process（**Dataflow** / Dataproc / Dataprep / Data Fusion）→ Analyze（**BigQuery** / BigQuery ML / **Vertex AI**）→ Visualize（Looker）。
> - **底座（网络）**：**VPC** / Cloud DNS / Cloud LB / Cloud CDN / Cloud NAT / Traffic Director —— 所有章节的服务最终都跑在这层之上。
> - **贯穿（安全）**：Shared Fate → 纵深防御 7 层 → 软件供应链 SLSA / Binary Authorization → 加密三态 → Cloud DLP → 三个 A（Cloud Identity / **IAM** / Audit）→ BeyondCorp / BeyondProd → Security Command Center。
> - **现代化主线**：单体 → 微服务 → 容器 → Anthos（6 种部署形态）+ CI/CD（Cloud Build / Cloud Code / Cloud Deploy）+ API 管理（Apigee / **API Gateway**）+ Operations Suite。

> [!question] 全书自测（合上书能答出来才算过关）
> 1. 云服务的六个抽象层级（On-Prem / IaaS / CaaS / PaaS / FaaS / SaaS）各管什么？用"住房类比"讲一遍。
> 2. **Cloud Run** 与 Cloud Functions 的取舍？Cloud Run 的 5 个特性与 5 种调用方式是什么？
> 3. App Engine Standard 与 Flexible 的核心差异？各自的扩缩容下限（能否缩到 0）与运行时限制？
> 4. Anthos 的 6 种部署形态分别是什么？Fleets 解决什么问题？
> 5. **Cloud Storage** 的 4 个存储类别与 3 种位置类型分别是什么？（易错：不要把位置类型当成类别）
> 6. 本地 1PB 数据上云的三种 Transfer 方式耗时差异？什么规模该改用 Transfer Appliance？
> 7. Persistent Disk 的 5 种类型与 Local SSD 的取舍？为什么 Local SSD 数据不持久？
> 8. 关系型 ACID 与 NoSQL 的四个特性各是什么？Firestore 在哪一条上做了妥协？
> 9. **Cloud Spanner** 为什么能同时做到"关系型强一致 + 全球水平扩展"？TrueTime、Paxos、splits 各自的作用？
> 10. **Bigtable** 的写入吞吐估算（每节点 QPS）与三档 SLA 阶梯？复制用于提升读还是写？
> 11. **Pub/Sub** 的 6 步消息流？Pub/Sub 与 Pub/Sub Lite 的取舍？
> 12. **Dataflow** 的 PCollection 是什么？Streaming Engine 解决了什么痛点？什么时候该用 Dataproc 而不是 Dataflow？
> 13. **BigQuery** 为什么快？（Dremel 树形聚合 + Capacitor 列式 + 存算分离）列式与行式的取舍？
> 14. Datastream 的四步 CDC 流程？Cloud Composer 的 DAG 与 7 项安全能力？Data Catalog 的元数据存储用什么？
> 15. 单体迁移的 5 条路径分别是什么？choreography 与 orchestration 的差别及对应 GCP 服务？
> 16. **VPC** 的三种网络类型与"连接/扩缩/安全/优化/现代化"五动词各对应哪些产品？
> 17. Cloud DNS 的 6 步解析流程与 7 种产品形态？为什么需要 DNS 转发与 hub-spoke？
> 18. Cloud NAT 与普通 NAT 的区别？为什么 Cloud NAT 不需要 NAT 实例做容量规划？
> 19. Cloud CDN 的 cache hit / miss / TTL 语义？Cloud Load Balancing 外部与内部、全局与区域的选择依据？
> 20. **Vertex AI** 的 6 阶段工作流各对应什么能力？AutoML 与 custom training 的 5 条选择标准？
> 21. 为什么时序预测不用通用 AutoML 而要用 Vertex Forecast？BigQuery ML 与 Vertex AI 的分工？
> 22. Vision AI / Video AI / Translation AI / Natural Language AI / Speech-to-Text / Document AI 各自解决什么场景？Speech-to-Text 三种模式的时长限制？
> 23. Shared Fate 模型的三条核心主张？与传统的 Shared Responsibility 有何不同？
> 24. 软件供应链安全的 9 个风险点？SLSA 是什么、Binary Authorization 的 enforcement 与 audit 模式区别？
> 25. 加密的三种状态（at rest / in transit / in use）各由什么机制实现？CSEK / Cloud KMS / Cloud HSM / Cloud EKM 的责任划分？
> 26. Cloud DLP 的再识别风险用什么指标度量（k-anonymity / l-diversity）？内置检测器数量级？
> 27. 三个 A 分别由哪个服务实现？IAM binding 三要素、三种角色类型、服务账号的 6 条最佳实践？
> 28. 哪些 2SV 方式仍可被钓鱼？为什么 FIDO U2F 抗钓鱼？BeyondCorp 的四个构建块与 BeyondProd 的差别？

> [!tip] 复习节奏建议
> - **第一轮**：只看每章的 `[!abstract]` 与 `[!note] 关键结论`，建立服务地图（约 1 小时）。
> - **第二轮**：按页回看原书图表（`> [!info] 建议复习原书图表` 标出的位置），本书是图解书，**图才是正文**（约 2 小时）。
> - **第三轮**：只做每章末尾的 `[!question] 自测`，答不出来的回跳小节（约 1 小时）。
> - **第四轮**：拿 `## 复习检查清单` 的 28 题做闭卷模拟，重点攻 Cloud Spanner、**BigQuery**、**VPC**、IAM、软件供应链五块硬骨头。

> [!warning] 本书不适合用来查"最新参数"
> 书中出现的实例规格、价格、语言支持数量、SLA 数字均为成书时点值，GCP 迭代很快。**复习时用来建立"选型决策树"，具体数值一律以官方文档当期为准。**

## 相关笔记

- **Google Cloud**
- **Compute Engine**
- **GKE**
- **Cloud Run**
- **Cloud Functions**
- **App Engine**
- **Anthos**
- **Cloud Storage**
- **Persistent Disk**
- **Cloud SQL**
- **Cloud Spanner**
- **Firestore**
- **Bigtable**
- **Memorystore**
- **Pub/Sub**
- **Dataflow**
- **Dataproc**
- **BigQuery**
- **Looker**
- **Cloud Composer**
- **Datastream**
- **VPC**
- **Cloud DNS**
- **Cloud Load Balancing**
- **Cloud CDN**
- **Cloud NAT**
- **Cloud Build**
- **API Gateway**
- **Apigee**
- **Eventarc**
- **Vertex AI**
- **BigQuery ML**
- **Document AI**
- **IAM**
- **Cloud Identity**
- **Security Command Center**
- **Cloud DLP**
- **Binary Authorization**

