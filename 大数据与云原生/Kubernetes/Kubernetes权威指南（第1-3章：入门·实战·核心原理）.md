---
title: "Kubernetes权威指南（第1-3章：入门·实战·核心原理）"
source: "第1章 Kubernetes入门.docx; 第2章 Kubernetess实战.docx; 第3章 Kubernetes核心原理.docx"
author: ""
tags:
  - 大数据与云原生/Kubernetes
  - Kubernetes/入门
  - Kubernetes/核心原理
  - Kubernetes/实战
  - 复习笔记
date: 2026-10-14
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 13920
---

# Kubernetes权威指南（第1-3章：入门·实战·核心原理）

> [!abstract] 本合集主线
> 三章构成一条完整的"**认知 → 落地 → 内功**"链路：
> - **第 1 章 入门**：先讲 [[Kubernetes]] **是什么**（1.1 八条要点）、**为什么要用**（1.2 四条理由），再一次性抛出 12 组核心术语（1.4.1–1.4.12：[[Master]] / [[Node]] / [[Pod]] / [[Label]] / [[Replication Controller]] / [[Deployment]] / [[HPA]] / [[Service]] / [[Volume]] / [[PersistentVolume]] / [[Namespace]] / [[Annotation]]）。
> - **第 2 章 实战**：基于 **Kubernetes 1.3** 手工搭集群（2.1：二进制安装 → 配置启动 → 安全设置 → 版本升级 → [[Flannel]] 网络），再用 [[kubectl]] 操作它（2.2）。
> - **第 3 章 核心原理**：把集群拆成六个部件逐个剖开——[[kube-apiserver]]（3.1）、[[Controller Manager]]（3.2）、[[Scheduler]]（3.3）、[[kubelet]]（3.4）、[[kube-proxy]]（3.5）、安全机制（3.6）、网络原理（3.7）。
>
> **一句话串起全书**：所有组件都**不互相直接调用**，全部绕经 [[kube-apiserver]] 读写 [[etcd]]；每个控制器都是一个"**观察实际状态 → 对比期望状态 → 修正**"的无限循环（调谐循环）。
> 记住三个"唯一"：**唯一的数据总线是 API Server**、**唯一的持久化存储是 etcd**、**唯一的对外抽象入口是 Service**。

> [!info] 书名的来源（重要声明）
> **原文三个 docx 中均未出现书名**，语料里只有"第 1 章 Kubernetes入门 / 第 2 章 Kubernetess实战 / 第 3 章 Kubernetes核心原理"三个章标题。
> 本笔记标题中的"**Kubernetes权威指南**"是**根据章节目次推断**的——该目录结构（1.1 Kubernetes是什么 → 1.2 为什么要用Kubernetes → 1.4 基本概念和术语；2.1 安装与配置 → 2.2 kubectl命令行工具；3.1 API Server → 3.2 Controller Manager → 3.3 Scheduler → 3.4 kubelet → 3.5 kube-proxy → 3.6 集群安全机制 → 3.7 网络原理）与《**Kubernetes权威指南：从Docker到Kubernetes实践全接触**》**第 1 版**的章节目次一致。
> **若推断有误请自行更正 frontmatter 的 `title`。**

> [!warning] 版本演进（必读，贯穿全文）
> 本语料基于 **Kubernetes 1.3（2016 年前后）**，距今已隔十余个大版本。凡涉及以下内容，**原文写法在现代集群中已被取代**，本笔记在对应位置均用 `> [!warning] 版本演进` 单独标注：
>
> | 原文（1.3 时代） | 现代版本（1.20+ / 1.29+） |
> |---|---|
> | [[Replication Controller]]（RC）是主力副本控制器 | 已被 **[[ReplicaSet]] + [[Deployment]]** 取代，RC 基本只存在于历史文档 |
> | kube-proxy 默认 **userspace 模式**（SocketServer + Round Robin） | 默认早已改为 **iptables 模式**，大规模集群用 **IPVS 模式** |
> | 容器运行时默认 **[[Docker]]** | Kubernetes 1.20 起废弃 dockershim，1.24 起**移除**；现通过 **CRI** 接 [[containerd]] / CRI-O |
> | `--insecure-port`（8080 非安全端口）常用 | 1.20 起**默认禁用并已废弃**，只剩 6443 安全端口 |
> | 授权策略用 **ABAC** | 已不推荐，现标准是 **[[RBAC]]**；`--authorization-policy-file` 属旧式参数 |
> | [[cAdvisor]] 独立部署、独立端口 | 已并入 kubelet，指标暴露在 **`/metrics/cadvisor`**，需经 kubelet 的 10250 端口取 |
> | 手工二进制安装 + systemd 单元文件 | 生产环境主流是 **kubeadm / kOps / 托管云 K8s**；systemd 安装方式已少见 |
> | Service 用 `service.spec.sessionAffinity` | 仍在，但会话保持更多由 Ingress/Gateway 层处理 |
> | Node 上 `docker version` 作为节点信息上报 | 改为上报 **容器运行时名称与版本**（containerd://1.x） |
>
> **读本笔记的正确姿势**：把 1.3 的内容当"**原理骨架**"看（这些机制基本没变），把标注"版本演进"的部分当"**考古**"看。

> [!tip] 复习路线建议
> 1. 先背 **1.4 的 12 个术语**，它们是后面所有章节的词汇表；
> 2. 第 3 章是真正的主体（占原文 2/3 篇幅），建议按"**控制面（3.1–3.3）+ 节点面（3.4–3.5）+ 安全（3.6）+ 网络（3.7）**"四块分次复习；
> 3. 死记两条链路：**Pod 创建全链路**（kubectl → apiserver → etcd → scheduler → kubelet → 运行时）和 **Service 访问链路**（Client → ClusterIP → iptables NAT → Pod）；
> 4. 三张对比表必会默写：**RC vs ReplicaSet vs Deployment**、**LivenessProbe vs ReadinessProbe**、**认证 vs 授权 vs 准入控制**；
> 5. 原文的"要点式空白"处（形如 `1、` 后面没内容）本笔记**一律保留编号并标注"原文此处为空"**，不要脑补。

## 目录概览

| 章 | 节 | 核心考点 | 原文完整度 |
|---|---|---|---|
| 第 1 章 Kubernetes入门 | 1.1 Kubernetes是什么 | 8 条定位要点；Service 是分布式集群架构的核心 | 完整 |
| | 1.2 为什么要用Kubernetes | 4 条理由：容器集群化必然、轻装上阵、微服务、横向扩容 | 完整 |
| | **1.3（原文缺失）** | **原文从 1.2 直接跳到 1.4，无 1.3** | **缺失** |
| | 1.4 基本概念和术语 | 12 组术语（1.4.1–1.4.12） | 部分条目空白 |
| 第 2 章 Kubernetess实战 | 2.1 安装与配置 | 2.1.1 装 1.3 / 2.1.2 配服务 / 2.1.3 安全设置 / 2.1.4 升级 / 2.1.7 Flannel | **缺 2.1.5、2.1.6** |
| | 2.2 kubectl命令行工具 | 2.2.1 概述 / 2.2.4 输出格式 / 2.2.5 操作实例 | **缺 2.2.2、2.2.3**；2.2.1、2.2.5 内容为空 |
| 第 3 章 Kubernetes核心原理 | 3.1 API Server | 概述 / Proxy API / 模块间通信 | 部分条目空白 |
| | 3.2 Controller Manager | RC / Node / ResourceQuota / Namespace / Service+Endpoint 五个控制器 | 部分条目空白 |
| | 3.3 Scheduler | 两步调度：**预选 + 优选**；AlgorithmProvider | 部分条目空白 |
| | 3.4 kubelet | 节点管理 / Pod 管理（Static Pod、Mirror Pod）/ 健康检查 / cAdvisor | 部分条目空白 |
| | 3.5 kube-proxy | SocketServer、Round Robin、sessionAffinity、iptables NAT | 较完整 |
| | 3.6 集群安全机制 | 认证 / 授权（ABAC 四属性）/ 准入控制 / Service Account / Secret | 大量条目空白 |
| | 3.7 网络原理 | IP-per-Pod 模型 / Docker 网络基础（网络命名空间、Veth 设备对） | 部分条目空白 |

> [!warning] 原文笔误总表（保留原文，仅标注，不擅自改正）
> 语料中反复出现的拼写错误，本笔记在正文对应位置逐个用 `> [!warning] 原文笔误` 标注：
>
> | 原文写法 | 应为 |
> |---|---|
> | **Kubernetess**（多写一个 s，第 2 章标题即如此） | Kubernetes |
> | **Kubernees** | Kubernetes |
> | **Kubenetess** | Kubernetes |
> | **kublelet** | kubelet |
> | **cenos7** | CentOS 7 |
> | **cAdviosr** | cAdvisor |
> | **mainfest** / `--mainfest-url` | manifest / `--manifest-url` |
> | **Miro Pod** | Mirror Pod |
> | **Awalys** | Always |
> | **Volumn** | Volume |
> | **固话在配置文件中** | 固化在配置文件中 |
> | **etec.service** | etcd.service |
> | **POP / POd** | Pod |
> | **LimitRanger** | LimitRanger（原文即有，实为标准名 LimitRange 的控制器名，原文写法保留） |
> | **ListRange** | LimitRange |
> | **Open vSwtich** | Open vSwitch |
> | **fequency**（`--file-check-fequency`） | frequency |
> | **Adminission Control** / 注入控制 | Admission Control / 准入控制 |
> | **Contoller**（Endpoint Contoller） | Controller |
> | **蘑菇额 / 影响到们**（1.1 第 4 条） | 某个 / 影响到我们 |

---

## 第 1 章 Kubernetes入门

> [!abstract] 本章主线
> 回答"**这是什么、为什么要用、有哪些名词**"三个问题。1.1 用 8 条要点给 [[Kubernetes]] 定位，其中最核心的是第 4–6 条：**Service 是分布式集群架构的核心** → **Pod 包装服务进程** → **Label 把 Service 和 Pod 粘起来**。
> 1.4 是整本书的**词汇表**，后面 2、3 章的所有讨论都建立在这 12 组术语之上。

> [!tip] 复习建议
> 1.4 的术语要做到"**看到一个名字，30 秒内说出：它是什么资源对象？解决什么问题？关键字段是哪几个？和谁配对使用？**"做不到就回去重看。

### 1.1 Kubernetes是什么

> [!note] 核心考点（原文 8 条要点，逐条展开）
> 原文用 8 条要点给 Kubernetes 下定义。**这 8 条实际上是从"架构定位 → 开放性 → 平台能力 → 核心抽象 → 隔离 → 部署形态 → 集群架构 → 运维能力"八个角度递进的。**

---

**第 1 条：它是一个全新的基于容器技术的分布式架构方案**

> [!note] 原文要点
> **它是一个全新的基于容器技术的分布式架构方案。** 如果系统遵循 Kubernetes 设计思想，那么**传统系统架构中那些和业务没关系的底层代码或功能都可消失**，**不必考虑服务治理、负载均衡器、服务监控、故障处理等模块**。

| 传统架构里要自己写的模块 | 在 Kubernetes 里由谁接管 |
|---|---|
| 服务治理（注册/发现/熔断） | [[Service]] + [[Endpoint]] + DNS（CoreDNS） |
| 负载均衡器 | [[Service]] 的 ClusterIP + [[kube-proxy]] 的 iptables/IPVS 规则 |
| 服务监控 | [[cAdvisor]] + kubelet + Metrics Server / Prometheus |
| 故障处理（重启、摘除、重建） | [[Controller Manager]]（RC/RS/Deployment）+ 探针（LivenessProbe/ReadinessProbe） |

> [!note] 深度解析：为什么"底层代码可消失"
> 传统分布式系统里，**服务治理代码是以 SDK 形式侵入业务进程**的（例如 Java 里的 Dubbo、Spring Cloud Netflix 全家桶）。Kubernetes 的做法是：**把这些能力从"进程内的库"下沉为"平台级的基础设施"**，业务进程只管暴露端口，剩下的交给平台。
> 这就是所谓的"**把非功能性需求从应用中剥离**"。代价是：**业务进程必须能容忍被随时杀掉、重建、漂移**——即"**面向失败设计**"（ cattle not pets ）。

---

**第 2 条：它限定任何编程接口，是一个开放平台**

> [!note] 原文要点
> **它限定任何编程接口，是一个开放平台。** 对现有编程框架**无侵入性**。

> [!warning] 原文笔误 / 语义存疑
> 原文写"**它限定任何编程接口**"。结合后半句"**是一个开放平台**、**对现有编程框架无侵入性**"判断，此处应为"**它不限定任何编程接口**"（原文可能是"它**不限定**任何编程接口"，抽取时漏了"不"字）。
> **本笔记保留原文字样，但按"不限定编程接口"理解。**

| 对比维度 | 侵入式框架（如早期 Spring Cloud） | Kubernetes |
|---|---|---|
| 接入方式 | 引入 SDK、加注解、配注册中心地址 | **只要求容器化 + 声明式 YAML** |
| 语言绑定 | 强绑定（Java 生态为主） | **无语言绑定**，任何能跑在容器里的进程都行 |
| 升级方式 | 升级 SDK 版本、改业务代码 | 升级平台，业务无感知 |

> [!note] 补充：为什么说"开放"
> - 对**下**：通过标准接口（**CRI** 容器运行时、**CNI** 网络、**CSI** 存储）把实现交给第三方，[[Docker]]/[[containerd]]、[[Flannel]]/Calico、NFS/Ceph 都能接。
> - 对**上**：所有资源都是 **REST 资源对象**，任何人都能用 HTTP 直接操作，也能通过 **CRD** 扩展自己的资源类型。
> - 对**用户**：只有"**我要几个副本**""**我要什么镜像**"这类**声明式**诉求，不关心怎么实现。

---

**第 3 条：它是一个完备的分布式系统支撑平台**

> [!note] 原文要点（必背清单，共 9 项能力）
> **它是一个完备的分布式系统支撑平台，它具有完备的集群管理能力，包括**：
> 1. **多层的安全防护和准入机制**
> 2. **多租户应用支撑能力**
> 3. **透明的服务注册和发现机制**
> 4. **内建智能负载均衡器**
> 5. **强大的故障发现和自我修复能力**
> 6. **服务滚动升级和在线扩容能力**
> 7. **可扩展的资源调度机制**
> 8. **多粒度的资源配额管理能力**
> 9. **并且，提供了完善的管理工具**
>
> **因此，Kubernetes 是一个全新的基于容器技术的分布式架构解决方案。**

| 能力 | 对应实现组件（第 3 章会展开） |
|---|---|
| 多层安全防护和准入机制 | 认证（3.6.1）+ 授权（3.6.2）+ **Admission Control**（3.6.3）三层串联 |
| 多租户应用支撑 | [[Namespace]]（1.4.11）+ ResourceQuota（3.2.3）+ LimitRange |
| 透明的服务注册和发现 | [[Service]] + [[Endpoint]] Controller（3.2.5）+ 环境变量 / DNS（1.4.8） |
| 内建智能负载均衡器 | [[kube-proxy]]（3.5） |
| 故障发现和自我修复 | [[Controller Manager]]（3.2）+ 探针（3.4.3） |
| 滚动升级和在线扩容 | [[Deployment]]（1.4.6）+ [[HPA]]（1.4.7） |
| 可扩展的资源调度机制 | [[Scheduler]]（3.3），预选 + 优选可插拔 |
| 多粒度资源配额 | ResourceQuota + Pod 的 requests/limits |
| 完善的管理工具 | [[kubectl]]（2.2）+ Dashboard |

> [!info] 建议复习原书图表：1.1 节配图（原文此处应有示意图）
> 一句话概括：该图应为 **Kubernetes 整体架构图**（Master 侧 API Server / Controller Manager / Scheduler + etcd，Node 侧 kubelet / kube-proxy / Docker / Pod）。
> 核心结论：**所有控制面组件都与 API Server 单点通信，没有组件之间直连**——这是理解 3.1.3"集群功能模块之间的通信"的前提。

---

**第 4 条：Service 是分布式集群架构的核心**

> [!note] 原文要点（本条是全章最核心的一段，建议逐句背）
> **在 Kubernetes 中，Service 是分布式集群架构的核心，一个 Service 对象拥有如下关键特征：**
> - **Service 的服务进程目前基于 Socket 通信方式对外提供服务**，如 Redis 等，或者是**实现了某个具体业务的一个特定的 TCP Server 进程**。
> - **一个 Service 通常由多个相关的服务进程来提供服务**，**每个服务进程都有一个独立的 Endpoint（IP+Port）的访问点**，但 **Kubernetes 能让我们通过 Service（虚拟 Cluster IP + Service Port）连接到指定的 Service 上**。
> - **这种透明的负载均衡和故障恢复机制**，不管后端有多少服务进程，也不管**某个服务进程是否会由于发生故障而重新部署到其他机器**，**都不会影响到我们对服务的正常调用**。

> [!warning] 原文笔误
> 原文"**不管蘑菇额服务进程是否**"应为"**不管某个服务进程是否**"；"**都不会影响到们对服务的正常调用**"应为"**都不会影响到我们对服务的正常调用**"。（语料抽取/OCR 层面错误，保留原样标注。）

| 概念 | 原文定义 | 补充：本质 |
|---|---|---|
| **服务进程** | 基于 Socket 对外提供服务的进程（如 Redis），或某个具体业务的 TCP Server 进程 | 即 Pod 里的业务容器主进程 |
| **Endpoint** | 每个服务进程都有**一个独立的 Endpoint（IP+Port）访问点** | 一个 `ip:port` 二元组；注意与 Endpoints 资源（复数，3.2.5）区分 |
| **Service 访问入口** | **虚拟 Cluster IP + Service Port** | ClusterIP 是**虚拟 IP**，不挂在任何网卡上，只在 iptables/IPVS 规则里存在 |
| **透明性体现在哪** | 后端数量变化、后端漂移到别的机器，**调用方无感知** | 因为调用方只认 ClusterIP，后端列表由 Endpoint Controller 动态维护 |

> [!note] 深度解析：为什么 ClusterIP 能做到"后端漂移无感知"
> 1. 每个 Pod 有独立 IP（见 3.7.1 **IP-per-Pod**），但 **Pod IP 会变**（重建就换 IP），所以**不能直接把 Pod IP 写进配置**。
> 2. Service 的 **ClusterIP 在 Service 生命周期内不变**，是稳定的虚拟入口。
> 3. [[Endpoint]] Controller（3.2.5）持续 watch Service 与 Pod 的变化，**动态维护"ClusterIP → 后端 Pod IP:Port 列表"**的映射。
> 4. [[kube-proxy]] 把这个映射翻译成**每个 Node 上的 iptables/IPVS 规则**。
> 5. 所以 Pod 重建 → Endpoint 列表更新 → 规则更新 → **调用方始终只看到 ClusterIP，无感知**。
>
> **一句话**：**Service 用"稳定的虚拟 IP + 动态的后端列表"解决了"Pod IP 不稳定"这个根本矛盾。**

---

**第 5 条：容器隔离 + Pod 包装 + Label 关联**

> [!note] 原文要点
> - **容器提供强大隔离功能，Service 提供的服务的进程被放入到容器中进行隔离。**
> - **为此，Kubernetes 设计了 [[Pod]] 对象，将每个服务进程包装到相应的 Pod 中，使其成为 Pod 中运行的一个容器。**
> - **为了建立 Service 和 Pod 关系，Kubernetes 给每个 Pod 打上标签（name=redis），然后给相应 Service 定义标签选择器**，比如 **Redis Service 的标签选择器的选择条件为 `name=redis`**，意味该 Service 要作用于**包含 `name=redis` Label 的 Pod** 上。

```mermaid
flowchart LR
    A["Service: redis-service<br/>selector: name=redis<br/>ClusterIP: 10.0.0.10:6379"] -->|"Label Selector 匹配"| B["Pod A<br/>Label: name=redis<br/>PodIP 172.17.0.2"]
    A --> C["Pod B<br/>Label: name=redis<br/>PodIP 172.17.0.5"]
    A --> D["Pod C<br/>Label: name=redis<br/>PodIP 172.17.1.8"]
    E["Pod X<br/>Label: name=mysql"] -.->|"不匹配，不在后端列表"| A
```

> [!note] 补充：Label Selector 的两种写法
> | 类型 | 语法 | 示例 | 说明 |
> |---|---|---|---|
> | **等式型（equality-based）** | `=`、`==`、`!=` | `name=redis`、`env!=prod` | 最常用，原文例子就是这种 |
> | **集合型（set-based）** | `in`、`notin`、`exists` | `env in (prod,test)`、`tier notin (frontend)`、`!tier` | 更强表达力，[[ReplicaSet]]/[[Deployment]] 的 selector 才支持 |
>
> **关键**：**多个条件之间是"与"（AND）关系**；`selector` 为空则匹配该 Namespace 下**所有** Pod（Service 可用，但 RC/Deployment 的 selector 不能为空）。

> [!warning] 易错点
> - **Label 是贴在资源对象上的元数据，本身没有语义**，语义完全由"**谁在选择它**"赋予。
> - **Service 与 Pod 之间没有直接引用关系**，只通过 Label Selector 松耦合。这意味着：**改 Pod 的 Label 就能把它从 Service 后端摘下来**，无需改 Service——这是一个非常实用的运维技巧（灰度/隔离故障实例）。
> - 原文例子用 `name=redis` 这种业务语义标签；现代实践更推荐 `app.kubernetes.io/name` 这类**推荐标签**（`app.kubernetes.io/name`、`app.kubernetes.io/instance`、`app.kubernetes.io/version`、`app.kubernetes.io/component`、`app.kubernetes.io/part-of`、`app.kubernetes.io/managed-by`）。

---

**第 6 条：Node、Pause 容器、共享网络栈与 Volume**

> [!note] 原文要点（必背，尤其是 Pause 容器）
> - **Pod 运行在一个称之为节点（[[Node]]）的环境中**，节点**既可以是物理机，也可是私有云或公有云中的一个虚拟机**，**通常一个节点运行上百个 Pod**。
> - **每个 Pod 里运行着一个特殊的被称为 Pause 的容器，其他容器则为业务容器**；**这些业务容器共享 Pause 容器的网络栈和 Volumn 挂载卷**，**因此它们之间通信和数据交换更高效**，**在设计时可利用该特性将一组密切相关的服务进程放到同一个 Pod 中**。
> - **并不是每个 Pod 和它里面运行的容器都能映射到一个 Service**，**只有那些提供服务的一组 Pod 才会被映射成一个服务**。

> [!warning] 原文笔误
> 原文"**共享 Pause 容器的网络栈和 Volumn 挂载卷**" —— **Volumn** 应为 **Volume**。

**Pause 容器（Infra 容器）机制拆解：**

| 问题 | 答案 |
|---|---|
| Pause 容器是干什么的？ | 它**不跑任何业务逻辑**，唯一职责是**先创建并持有一个网络命名空间（net namespace）**，作为 Pod 内所有容器的"**命名空间宿主**" |
| 它为什么叫"根容器"？ | 1.4.3 原文称其为"**根容器**"（Pause 容器对应的镜像属于 Kubernetes 平台的一部分） |
| 业务容器怎么共享它的网络栈？ | 业务容器启动时用 `join` 的方式**加入 Pause 容器已有的 net namespace**（Docker 的 `--net=container:<pause_id>`） |
| 共享了什么？ | **IP 地址、网络设备、路由表、iptables 规则、端口空间**（即 3.7.1 说的"一个 Pod 内所有容器共享一个网络堆栈"） |
| 没共享什么？ | **PID namespace、mount namespace 默认不共享**（除非显式开启 `shareProcessNamespace`）；所以 Pod 内**文件系统默认还是隔离的**，靠共享 Volume 交换数据 |
| Pause 容器挂了会怎样？ | 它挂了等于**整个 Pod 的网络栈没了**，Pod 会被整体重建 |
| 镜像从哪来？ | 早期是 `gcr.io/google_containers/pause-amd64:3.0` 之类，由 kubelet 的 `--pod-infra-container-image` 参数指定 |

> [!note] 补充：为什么必须要有 Pause 容器（设计意图）
> 如果不用 Pause 容器，而让 Pod 内容器各自建 namespace 再互相 join，会出现"**谁先谁后**"和"**业务容器重启导致网络栈消失**"的问题。
> 用一个**永不被业务影响、生命周期等于整个 Pod** 的空容器来"占位持有"网络栈，就能保证：
> 1. **业务容器重启/崩溃，Pod IP 不变**（网络栈由 Pause 持有）；
> 2. Pod 内所有容器**天生同一个 net namespace**，无需额外协调；
> 3. Pod 被删除时，Pause 容器退出 → 网络栈释放 → **回收无死角**。

> [!note] 补充：什么该放进同一个 Pod（原文"一组密切相关的服务进程"的判据）
> | 适合放同一个 Pod | 不适合放同一个 Pod |
> |---|---|
> | 必须共享**本地存储**（如日志采集 sidecar 读业务容器写的日志文件） | 需要**独立扩缩容**的两个服务 |
> | 通过 **localhost** 通信、对延迟极敏感（如 app + local cache） | 需要**独立滚动升级**的两个服务 |
> | 主容器 + **sidecar**（日志、代理、配置热加载、服务网格 envoy） | 跨团队、跨发布节奏的组件 |
> | 主容器 + **adapter / ambassador** 模式组件 | 只是"顺便一起部署" |
>
> **判据（一句话）**：**能一起被创建、一起被销毁、需要共享网络或存储的进程组，才放进同一个 Pod。**
> 反例：Web 和 MySQL 通常**不**放同一个 Pod——它们扩缩容节奏不同，放一起会导致"扩容 Web 顺带复制了一份 MySQL"。

> [!warning] 易错点
> 原文"**通常一个节点运行上百个 Pod**"是 1.3 时代的经验值。现代 Kubernetes **默认每节点最多 110 个 Pod**（`--max-pods`，默认 110），这个上限主要受**节点可用 IP 数**和 **kubelet 管理开销**限制，不是性能上限。云厂商节点常因 **ENI/IP 数量**限制得更低（如 AWS 上 m5.large 默认只有 ~17 个可用 IP）。

---

**第 7 条：Kubernetes 是 Master-Slave 架构**

> [!note] 原文要点
> **Kubernetes 是 Master-Slave 架构。**

| 角色 | 别称 | 承载组件 | 说明 |
|---|---|---|---|
| **Master** | 控制节点 / 控制面（control plane） | [[kube-apiserver]]、[[Controller Manager]]、[[Scheduler]]、[[etcd]] | 详见 1.4.1 |
| **Slave / Node** | 工作节点 / 数据面 | [[kubelet]]、[[kube-proxy]]、容器运行时 | 详见 1.4.2；现代文档已不用 "Slave" 这个称呼 |

> [!note] 补充：Master-Slave 架构的三个关键性质
> 1. **单向性**：永远是 **Node 主动向 Master 汇报/拉取**，Master **不主动连 Node**（除了 apiserver → kubelet 的 Proxy API，见 3.1.2，那也是 apiserver 主动发起的少数例外）。
> 2. **Master 无状态化趋势**：真正有状态的只有 **[[etcd]]**；apiserver/controller-manager/scheduler 都可多副本部署做 HA。
> 3. **Node 宕机的后果**：原文 1.4.2 说"**其上的工作负载会被 Master 自动转移到其他节点上去**"——**注意这里有个重要限制**（见 1.4.2 的易错点）。

---

**第 8 条：服务扩容和服务升级**

> [!note] 原文要点
> **服务扩容和服务升级。**（原文此条仅有标题性短语，无展开内容，见下方标注）

> [!warning] 原文此处极简 / 未展开
> 原文第 8 条**只有"服务扩容和服务升级"这 9 个字**，没有进一步说明。
> 结合本书后续章节（1.4.5 RC、1.4.6 Deployment、1.4.7 HPA），这里指的应是 Kubernetes 的两大运维能力：**横向扩容**与**滚动升级**。下方为结构化补充，**非原文内容**。

> [!note] 补充：扩容与升级的四种手段对比
> | 手段 | 命令 / 配置 | 粒度 | 是否自动 | 对应章节 |
> |---|---|---|---|---|
> | **手动扩容** | `kubectl scale rc redis --replicas=3`（1.3 时代）<br>现代：`kubectl scale deploy redis --replicas=3` | 副本数 | 否 | 1.4.5 RC |
> | **自动扩容（HPA）** | 依据 CPU 等度量指标自动调副本数 | 副本数 | **是** | 1.4.7 |
> | **滚动升级** | 1.3 时代：`kubectl rolling-update`；现代：`kubectl set image` / `kubectl rollout` | 镜像版本 | 半自动 | 1.4.6 Deployment |
> | **回滚** | 现代：`kubectl rollout undo deployment/redis` | 版本 | 半自动 | 1.4.6（1.3 时代由 RC 的 rolling-update 承担） |

> [!warning] 版本演进
> **原文第 8 条所在的 1.3 时代，"服务升级"主要靠 `kubectl rolling-update`（直接操作 RC）**。
> 现代版本：**`kubectl rolling-update` 命令早已被移除**，一切滚动升级/回滚都通过 **[[Deployment]]** 的 `strategy`（`RollingUpdate` / `Recreate`）和 `kubectl rollout` 子命令完成，底层由 **[[ReplicaSet]] 新旧两套版本并存**（新 RS 扩容 + 旧 RS 缩容）来实现。

> [!question] 自测（1.1）
> 1. 1.1 的 8 条要点中，哪一条确立了"**Service 是分布式集群架构的核心**"？（第 4 条）
> 2. Pause 容器的作用是什么？为什么业务容器重启后 Pod IP 不变？
> 3. 为什么"Pod IP 不能写进配置文件"，而"ClusterIP 可以"？
> 4. Service 与 Pod 之间是**直接引用**还是**通过 Label 松耦合**？这种设计带来什么运维便利？
> 5. 判断："Web 服务和 MySQL 应该放在同一个 Pod 里"——对吗？为什么？

---

### 1.2 为什么要用Kubernetes

> [!note] 核心考点（原文 4 条理由）
> 原文的逻辑是：**① 技术趋势的必然（Docker 从单机走向集群）→ ② 团队可以更轻 → ③ 天然契合微服务 → ④ 横向扩容能力强。**

---

**第 1 条：Docker 从单机走向集群是必然，Kubernetes 作为 Docker 的分布式解决方案存在**

> [!note] 原文要点
> **Docker 这个容器化技术从单机走向集群称为必然，Kubernetes 作为 Docker 的分布式解决方案存在。**

> [!warning] 原文笔误
> "**从单机走向集群称为必然**" —— "**称为**"应为"**成为**"。

| 阶段 | 单机 Docker 能解决 | 单机 Docker 解决不了（→ 需要 K8s） |
|---|---|---|
| 打包 | 镜像解决"环境一致性" | — |
| 隔离 | Namespace + Cgroups | — |
| 单机编排 | docker-compose | 跨机调度、跨机网络 |
| 集群 | ❌ | **多机资源调度、容器漂移到哪台机器、跨机互通、故障自动重启、服务发现、负载均衡** |

> [!note] 补充：Kubernetes 与 Docker 的关系澄清（高频考点）
> - **Docker 是"容器引擎/打包格式"层面的技术**，管的是**单个容器**怎么跑。
> - **Kubernetes 是"集群操作系统"层面的技术**，管的是**成千上万个容器**分布在哪些机器、怎么互相找到、挂了怎么办。
> - **二者不是替代关系，而是层次关系**——但现代 Kubernetes **已经不再依赖 Docker 作为运行时**（见下）。

> [!warning] 版本演进：Docker 已不再是 Kubernetes 的运行时
> - 原文（1.3 时代）：Kubernetes **直接调用 Docker** 的 API，Docker 是事实上的唯一运行时。
> - 现代：**Kubernetes 通过 CRI（Container Runtime Interface）对接运行时**。1.20 宣布废弃 **dockershim**，**1.24 正式移除**。
> - 现在主流运行时是 **[[containerd]]** 或 **CRI-O**；Docker 产的**镜像（OCI 格式）依然完全可用**，只是不再由 Docker 引擎来跑。
> - 影响：`kubectl get node -o wide` 里看到的不再是 `docker://1.13`，而是 `containerd://1.7.x`。

---

**第 2 条：好处一 —— 轻装上阵开发（团队可以更小）**

> [!note] 原文要点
> **使用 Kubernetes 的好处一：轻装上阵开发。采用 Kubernetes 后，只需要一名架构师专注于系统中"服务组件"的提炼，几名开发工程师进行业务代码开发，一名系统兼运维工程师负责 Kubernetes 部署和运维。**

| 角色 | 职责 | 人数（原文） |
|---|---|---|
| 架构师 | **专注于系统中"服务组件"的提炼**（即把系统拆成哪些 Service、每个 Service 的边界） | 1 名 |
| 开发工程师 | **业务代码开发**（不再写服务治理/监控/容错代码） | 几名 |
| 系统兼运维工程师 | **负责 Kubernetes 部署和运维** | 1 名 |

> [!note] 深度解析：为什么人变少了？
> 原文 1.1 第 1 条说"**那些和业务没关系的底层代码或功能都可消失**"——**代码消失了，写这些代码的人自然也不需要了**。
> 这是 1.1 与 1.2 的内在呼应：**1.1 讲技术上的"减负"，1.2 讲组织上的"减负"**。
>
> ⚠️ 现实提醒（补充）：这是**理想情况**。真实生产中，Kubernetes 本身的复杂度会催生新的角色（平台工程 / SRE），**"1 个运维"在小规模可行，大规模反而需要专门的平台团队**。

---

**第 3 条：好处二 —— 全面拥抱微服务（在云上部署）**

> [!note] 原文要点
> **使用 Kubernetes 的好处二：Kubernetes 全面用到微服务。在云上部署。**

> [!warning] 原文语义存疑
> 原文"**Kubernetes 全面用到微服务**"，语法上应为"**全面拥抱/应用微服务**"（抽取/OCR 可能有误）。保留原样标注。

| 微服务诉求 | Kubernetes 提供的对应物 |
|---|---|
| 服务独立部署 | [[Pod]] + [[Deployment]] |
| 服务发现 | [[Service]] + DNS（1.4.8） |
| 负载均衡 | [[kube-proxy]]（3.5） |
| 独立扩缩容 | [[Deployment]] / [[HPA]] |
| 配置与密钥外置 | ConfigMap / [[Secret]]（3.6.5） |
| 容错与熔断（部分） | 探针 + 自动重启；熔断需 Service Mesh |
| 多环境隔离 | [[Namespace]]（1.4.11） |

> [!note] 补充：为什么说 Kubernetes 是"云原生的操作系统"
> 微服务把**单体拆成 N 个进程**，带来的直接后果是"**进程数量爆炸 + 拓扑关系复杂**"。Kubernetes 提供的恰好是一整套"**管理进程拓扑**"的原语（Service 描述"谁能访问谁"、Label 描述"谁属于哪组"、Namespace 描述"谁归哪个租户"）。
> 所以**不是 Kubernetes 选择了微服务，而是微服务规模化之后必然需要一个这样的平台**。

---

**第 4 条：好处三 —— 超强的横向扩容能力**

> [!note] 原文要点
> **使用 Kubernetes 的好处三：Kubernetes 具备超强的横向扩容能力。不用修改代码，一个 Kubernetes 集群就可从包含几个 Node 的小集群平滑扩展到上百个 Node 的大规模集群。**

> [!note] 补充：横向扩容（scale out）vs 纵向扩容（scale up）
> | 维度 | 横向扩容 Scale Out | 纵向扩容 Scale Up |
> |---|---|---|
> | 做法 | **加机器 / 加副本** | 给单机加 CPU、内存 |
> | 是否改代码 | **不改**（前提：应用无状态） | 不改 |
> | 上限 | 理论上无上限（受集群规模限制） | 受单机硬件上限限制 |
> | 成本曲线 | 线性 | **非线性，高端硬件溢价高** |
> | 前提 | **应用必须是无状态的 / 状态外置** | 无要求 |
>
> **原文强调的是"不用修改代码"** —— 这句话成立的前提是：**业务已经按无状态设计**。如果应用把 session 存本地内存、把文件写本地磁盘，那么横向扩容就会出问题。

> [!warning] 易错点：横向扩容不是"免费的"
> 原文说"**不用修改代码**"，但**集群侧有很多东西会随规模变化而成为瓶颈**：
> - **etcd**：集群规模大了以后，etcd 的写性能和存储是首要瓶颈（1.3 时代官方经验值约 **几百节点**）；
> - **Service 数量 × iptables 规则数**：kube-proxy 的 iptables 模式在 **Service 上千**后规则线性膨胀、匹配变慢 → 这正是后来引入 **IPVS 模式**的原因；
> - **Pod CIDR 与节点 IP 数量**：每个 Node 需要一个 Pod 网段，云上受 ENI 限制。

> [!question] 自测（1.2）
> 1. 原文给出的 4 条理由分别是什么？第 1 条（趋势必然）与后 3 条（好处）在逻辑上是什么关系？
> 2. "不用修改代码就能平滑扩展"这句话的**隐含前提**是什么？
> 3. Docker 与 Kubernetes 是替代关系吗？现代版本中 Docker 扮演什么角色？

---

### 1.3 （原文缺失）

> [!warning] 原文缺失：没有 1.3
> 语料中**第 1 章的编号从 `1.2 为什么要用Kubernetes` 直接跳到 `1.4 Kubernetes的基本概念和术语`**，**中间没有 1.3**。
>
> **本笔记不做任何推测性填补**。结合《Kubernetes权威指南》第 1 版的通行目录，1.3 位置的常见内容是"**从一个简单的例子开始**"（即部署一个 Java Web 应用 + MySQL 的 HelloWorld 示例），但**由于语料中完全没有对应文本，此处不臆造内容**。
>
> 复习时请以原书为准核对 1.3 是否存在及其标题。

> [!note] 补充：为什么编号连续性很重要（会考）
> 后文还会遇到两处编号跳跃：**第 2 章缺 2.1.5、2.1.6、2.2.2、2.2.3**。
> 这说明**语料是"要点式读书笔记"而非原文全文**——作者只记录了自己认为重要的条目的编号，跳过的条目要么没读、要么认为不重要。
> **复习时不要因为"编号断了"就以为自己漏学了内容。**

---

### 1.4 Kubernetes的基本概念和术语

> [!note] 原文总纲（本节最重要的一段话，必背）
> **1、Kubernetes 中大部分概念如 Master、Pod、Replication Controller、Service 等都可看做一种资源对象**，**几乎所有的资源对象都可以通过 Kubernetes 提供的 kubectl 工具执行增、删、改、查等操作并保存到 etcd 中持久化存储**。
> **Kubernetes 其实是一个高度自动化的资源控制系统**，**它通过跟踪对比 etcd 库里保存的"资源期望状态"与当前环境中"实际资源状态"的差异来实现自动控制和自动纠错**。

> [!abstract] 本节的核心心智模型（必背，全书总纲）
> ```
> 期望状态（spec，用户声明，存在 etcd）  ──┐
>                                          ├── 差异 ≠ 0 ──> 控制器执行调谐动作
> 实际状态（status，控制器观测，写回 etcd）──┘
> ```
> **Kubernetes 的全部工作原理都可以归约为这一句话**：**每个控制器都在无限循环地"读期望 → 读实际 → 算差异 → 执行动作"，直到差异归零。**
> 这个模型在 3.2 Controller Manager 里会被完整展开（3.2 原文："**每个 Controller 都会不断修正系统的工作状态……尝试将系统状态从现有状态修正到期望状态**"）。

| 关键概念 | 含义 |
|---|---|
| **资源对象（Resource Object）** | Master、Node、Pod、RC、Service 等**都被建模为资源对象**，有统一的 REST 路径 |
| **增删改查** | 通过 [[kubectl]] 或 REST API 操作 |
| **持久化** | 全部保存在 **[[etcd]]** 中 |
| **期望状态** | etcd 中保存的 **spec**（用户声明"我要 3 个副本"） |
| **实际状态** | 集群中真实存在的 Pod 数量（由控制器观测后写入 **status**） |
| **自动控制和自动纠错** | 控制器对比两者差异并执行动作 |

> [!note] 补充：资源对象的统一结构（每个 YAML 都有这四块）
> ```yaml
> apiVersion: v1          # 1. API 组/版本，如 v1、apps/v1、batch/v1
> kind: Pod               # 2. 资源类型（原文说的"资源对象"就是它）
> metadata:               # 3. 元数据：name、namespace、labels、annotations、uid
>   name: nginx
>   labels:
>     app: nginx
> spec:                   # 4. 期望状态（用户声明）
>   containers:
>   - name: nginx
>     image: nginx:1.14
> # status 由系统写入，用户不写
> ```
> **对照原文**：`metadata.labels` 就是 1.4.4 的 [[Label]]，`metadata.annotations` 就是 1.4.12 的 [[Annotation]]，`metadata.namespace` 就是 1.4.11 的 [[Namespace]]。

> [!info] 建议复习原书图表：1.4 节总图（原文此处应有示意图）
> 一句话概括：该图应为 **Kubernetes 核心资源对象关系图**（Master/Node 之上是 Pod，Pod 之上有 RC/Deployment 控制副本数，Pod 之上是 Service 提供访问入口，Label 把 Pod 与 RC/Service 关联起来）。
> 核心结论：**Pod 是调度的最小单位，RC/Deployment 管 Pod 的"数量"，Service 管 Pod 的"访问"，Label 是它们之间的粘合剂。**

#### 1.4.1 Master

> [!note] 原文要点
> **1、Kubernetes 里的 Master 指的是集群控制节点**，**每个 Kubernetes 集群都需要一个 Master 负责整个集群管理和控制**，**基本上 Kubernetes 命令都发给它，由它负责具体执行**。
> **Master 通常占据一个独立机器。**

> [!warning] 原文此处未展开
> 第 1 条之后的"**2、Master 关键进程**"**只有条目名，没有具体内容**（原文此处为空/未展开）。
> 结合 2.1.2 和第 3 章，Master 上的关键进程即下表——**以下为结构化补充，非原文内容**。

> [!note] 补充：Master 上的关键进程（与 2.1.2、3.1–3.3 呼应）
> | 进程 | 端口（1.3 时代） | 职责 | 对应章节 |
> |---|---|---|---|
> | **[[kube-apiserver]]** | 8080（`--insecure-port`）/ 6443（`--secure-port`） | 提供所有资源对象的 REST 增删改查与 watch；**集群唯一数据总线** | 3.1 |
> | **[[kube-controller-manager]]** | 10252 | 内含 RC / Node / ResourceQuota / Namespace / Service / Endpoint 等多个控制器，执行调谐循环 | 3.2 |
> | **[[kube-scheduler]]** | 10251 | 为新 Pod 选择目标 Node（预选 + 优选） | 3.3 |
> | **[[etcd]]** | 2379（客户端）/ 2380（ peer） | **集群主数据库**，保存全部资源对象（2.1.2 原文原话） | 2.1.2 |

> [!note] 补充：Master 的三个关键性质
> 1. **命令都发给它**：kubectl 本质是把 YAML 转成 REST 请求打给 apiserver，**apiserver 并不"亲自执行"**，它只是**把期望状态写进 etcd**，然后由 controller-manager / scheduler / kubelet 各自去 watch 并完成任务。
>    ⚠️ 这是初学者最常见的误解——**apiserver 是"受理窗口 + 数据中心"，不是"执行者"**。
> 2. **Master 通常独占一台机器**：因为 etcd 对磁盘 IO 和延迟敏感，与工作负载混部会互相干扰（**生产环境强烈建议 etcd 独立部署**）。
> 3. **HA**：1.3 时代已支持多 Master；现代生产标准一般是 **3 或 5 个控制面节点 + 3 或 5 个 etcd 成员**（奇数，满足 quorum）。

> [!warning] 版本演进
> - 1.3 时代 Master 组件以**二进制 + systemd 单元文件**方式启动（见 2.1.2）；现代多以 **static pod（`/etc/kubernetes/manifests`）+ kubelet 托管**的方式运行（kubeadm 就是这么做的）。
> - **`--insecure-port`（8080）已废弃**：1.20 起默认禁用，1.24 起彻底移除。现代只有 6443 安全端口。

> [!info] 建议复习原书图表：1.4.1 Master 结构图（原文此处应有示意图）
> 一句话概括：该图应画出 **Master 节点内部的 4 个进程及其与 etcd 的连线**。
> 核心结论：**只有 apiserver 直接读写 etcd**，controller-manager 和 scheduler 都只与 apiserver 通信——这是 3.1.3 的直接依据。

#### 1.4.2 Node

> [!note] 原文要点
> **1、Node 节点是 Kubernetes 集群中的工作负载节点**，**每个 Node 都会被 Master 分配一些工作负载**，**当某个 Node 宕机时，其上的工作负载会被 Master 自动转移到其他节点上去**。

> [!note] 补充：Node 上的关键进程（与 2.1.2 呼应）
> | 进程 | 职责 | 对应章节 |
> |---|---|---|
> | **[[kubelet]]** | 注册节点、上报状态、管理本节点 Pod 与容器、执行探针、采集 [[cAdvisor]] 指标 | 3.4 |
> | **[[kube-proxy]]** | 维护 Service 的 iptables/IPVS 规则，实现 ClusterIP → Pod 的转发 | 3.5 |
> | **容器运行时** | 1.3 时代是 Docker；现代是 [[containerd]]/CRI-O | 3.7.2 |

> [!note] 补充：Node 的状态与关键字段
> | 字段 | 含义 |
> |---|---|
> | `status.conditions` | `Ready`（就绪）/ `MemoryPressure` / `DiskPressure` / `PIDPressure` / `NetworkUnavailable` |
> | `status.addresses` | `HostName` / `ExternalIP` / `InternalIP` |
> | `status.nodeInfo` | 内核版本、OS、**容器运行时版本**、kubelet 版本、kube-proxy 版本 |
> | `status.allocatable` / `capacity` | 可分配 / 总资源（cpu、memory、pods、ephemeral-storage） |
> | `spec.unschedulable` | `true` 即 `cordon`（禁止新 Pod 调度上来），`kubectl cordon <node>` 就是改它 |
> | `spec.taints` | 污点，配合 Pod 的 `tolerations` 控制调度 |

> [!warning] 易错点（重要）："宕机后自动转移"不是立刻发生的
> 原文说"**当某个 Node 宕机时，其上的工作负载会被 Master 自动转移到其他节点上去**"——这句话**容易误导**：
> 1. **Master 不会"立刻"发现**。Node Controller（3.2.2）依赖 kubelet 的**心跳上报**；节点失联后要等到 **`--node-monitor-grace-period`（默认 50s）** 超时才把 Node 标为 `Unknown`/`NotReady`，再经 **`--pod-eviction-timeout`（1.3 时代默认 5 分钟）** 才驱逐 Pod。
> 2. **被驱逐的 Pod 若在 RC/Deployment 管理之下**，控制器才会**在其他节点重建副本**——**裸 Pod（不被任何控制器管理）不会被重建**，它只会消失。
> 3. **有状态服务**（如本地盘数据库）即使被重建，**数据也不会跟着走**。
> 4. **现代版本**已改用 **污点容忍**（`node.kubernetes.io/not-ready:NoExecute`、`unreachable:NoExecute`，默认容忍 300s）来实现驱逐，不再用 `--pod-eviction-timeout`。

> [!question] 自测（1.4.1 / 1.4.2）
> 1. Master 上跑哪些进程？它们之中**谁直接读写 etcd**？
> 2. Node 上跑哪些进程？kubelet 和 kube-proxy 的分工是什么？
> 3. "Node 宕机 → 工作负载自动转移"这句话，有哪三个前提条件/限制？

#### 1.4.3 Pod

> [!note] 原文要点
> **1、每个 Pod 都有一个特殊的被称为"根容器"的 Pause 容器**。**Pause 容器对应的镜像属于 Kubernetes 平台的一部分**；**除了 Pause 容器，每个 Pod 还包含一个或多个紧密相关的业务容器**。

> [!warning] 原文此处未展开（第 2–4 条均为条目名，无内容）
> 原文在 1.4.3 下列出 **2、Endpoint** / **3、Pod Volumn** / **4、Event** / **4、资源配额** 四条，**全部只有条目名、没有展开内容**（原文此处为空/未展开）。
> **另注：原文出现两个"4、"**（第一个是 Event，第二个是资源配额），**编号重复，保留原样**。
> **再注：原文"Pod Volumn"应为"Pod Volume"**（笔误，见笔误总表）。
>
> 下方按条目名逐一给出结构化补充，**均为非原文的补充内容**。

**条目 2：Endpoint**

> [!note] 补充
> - **Endpoint（单数）** 在 1.1 第 4 条中定义为"**IP+Port 的访问点**"，即**一个**服务进程的可访问地址。
> - **Endpoints（复数，带 s）** 是 Kubernetes 的**一种资源对象**，表示一个 Service 对应的**所有 Pod 副本的访问地址集合**（详见 3.2.5）。
> - **二者关系**：一个 Service 对应**一个** Endpoints 对象，后者包含**若干个** Endpoint（`ip:port`）。
> - **易混点**：`kubectl get endpoints`（复数，资源名）而不是 `kubectl get endpoint`。

**条目 3：Pod Volume**

> [!note] 补充
> - **[[Volume]] 定义在 Pod 上**（1.4.10 原文明确："**Volumn 是定义在 Pod 上，属于计算资源一部分**"），Pod 内**所有容器共享**它。
> - **生命周期 = Pod 的生命周期**：Pod 删除，Volume（及其中的数据，除非是持久卷）随之消失。
> - **用途**：① Pod 内容器间交换数据；② 让容器重启后数据不丢（重启容器不等于重建 Pod）。
> - **注意**：与 1.4.10 的 **PersistentVolume** 是两回事（见 1.4.10 的对比表）。

**条目 4：Event**

> [!note] 补充
> - **Event 是一种资源对象**，记录集群中发生的事件（Pod 调度到哪、镜像拉取失败、容器重启、探针失败等）。
> - 它是**排查故障的第一现场**：`kubectl describe pod xxx` 最后一段 `Events:` 就是它。
> - 1.3 时代 Event **默认只在 etcd 里保留 1 小时**（`--event-ttl`）；现代版本同样默认 **1h**。
> - 常用命令：`kubectl get events --sort-by=.metadata.creationTimestamp`。
> - 注意 3.2.4 提到 Namespace 删除时会一并删除 **Event** 资源对象，说明 **Event 是 Namespace 级资源**。

**条目 4（重复编号）：资源配额**

> [!note] 补充
> 指 Pod 级别的资源配额，即容器上的 **`resources.requests`** 与 **`resources.limits`**：
>
> | 字段 | 作用 | 影响 |
> |---|---|---|
> | `requests.cpu` / `requests.memory` | **调度依据**：Scheduler 用它算节点剩余可分配资源（3.3 预选阶段） | 请求值超过任何节点余量 → **Pod 一直 Pending** |
> | `limits.cpu` / `limits.memory` | **运行时上限**：由 Cgroups 强制 | CPU 超限 → **被限流（throttle）**，不会杀；内存超限 → **OOMKilled，容器被杀** |
>
> - 单位：CPU `1` = 1 核，`500m` = 0.5 核；内存 `128Mi` / `1Gi`。
> - **QoS 等级**：同时设 requests=limits → **Guaranteed**；只设 requests 或两者不等 → **Burstable**；都不设 → **BestEffort**。**节点资源紧张时按 BestEffort → Burstable → Guaranteed 的顺序被优先驱逐**。
> - 与 3.2.3 的 **ResourceQuota（作用于 Namespace）** 是不同层级：**这里是"单个 Pod 要多少"，那里是"整个 Namespace 总共能用多少"**。

> [!note] 补充：Pod 的完整知识框架（是什么 → 解决什么 → 关键字段 → 用法 → 易错）
> | 维度 | 内容 |
> |---|---|
> | **是什么** | 一组**紧密相关容器**的集合，是 Kubernetes **调度的最小单位**（不是容器！） |
> | **解决什么问题** | 把"**超亲密进程组**"（需共享网络/存储、需一起生灭）打包成一个可调度单元 |
> | **关键字段** | `spec.containers[]`（镜像、端口、资源、探针）、`spec.volumes[]`、`spec.nodeName`（调度结果）、`status.phase`、`status.podIP` |
> | **Pod 的 phase** | `Pending`（已创建，未调度/镜像未就绪）→ `Running` → `Succeeded` / `Failed` / `Unknown` |
> | **重启策略 `restartPolicy`** | `Always`（默认，RC/Deployment 要求必须是它，见 3.2.1）/ `OnFailure` / `Never` |
> | **典型用法** | 主容器 + sidecar（日志采集、服务网格 sidecar、配置同步） |
> | **易错点** | ① 直接创建裸 Pod 不会被自动重建；② Pod 不会"自愈"，它只会被控制器**替换**；③ `kubectl delete pod` 后若被 RS 管理会立刻重建 |

> [!warning] 易错点：Pod 不会"自愈"，它只会被"替换"
> 这是 Kubernetes 最反直觉的一点：**Pod 里的容器挂了，kubelet 会按 `restartPolicy` 重启容器（原地重启，Pod 还是同一个）**；
> 但**整个 Pod 被删除或所在节点失联时，不会有任何人去"修复"这个 Pod**，而是由上层控制器**新建一个 Pod 来顶替**。
> 所以：**Pod 是"一次性"的（disposable），副本数是靠控制器维持的。**

> [!info] 建议复习原书图表：1.4.3 Pod 结构图（原文此处应有示意图）
> 一句话概括：该图应画出 **Pod 内一个 Pause 容器 + 若干业务容器，业务容器共享 Pause 的网络栈与 Volume**。
> 核心结论：**"共享网络栈"是 IP-per-Pod 模型（3.7.1）的物理基础**——因为所有容器共用一个 net namespace，所以一个 Pod 只有一个 IP。

#### 1.4.4 Label(标签)

> [!warning] 原文此处为空（第 1 条）
> 原文 1.4.4 的内容是：
> ```
> 1、
> 2、Label Selector
> ```
> **第 1 条"1、"后面完全没有任何内容**（原文此处为空/未展开），**第 2 条只有条目名"Label Selector"**。
> **本笔记保留编号，不臆造内容**；下方为结构化补充。

> [!note] 补充：Label 是什么
> | 维度 | 内容 |
> |---|---|
> | **是什么** | 贴在资源对象上的 **`key=value` 键值对**（如 `name=redis`、`env=prod`） |
> | **解决什么问题** | 资源对象之间**不做硬引用**，而是通过 Label 建立**松耦合的多对多关系**（Service/Pod、RC/Pod） |
> | **关键约束** | key 最长 **63 字符**（可带可选前缀 `example.com/name`，前缀为 DNS 子域名，最长 253 字符）；value 最长 **63 字符**；**同一对象上 key 必须唯一** |
> | **可贴在谁身上** | **几乎所有资源对象**：Pod、Node、Service、RC、Deployment、Volume、Namespace…… |
> | **典型用法** | ① Service 用它选后端 Pod（1.1 第 5 条）；② RC/RS/Deployment 用它圈定自己管理的 Pod（1.4.5）；③ 对 Node 打 Label 配合 `nodeSelector` 做定向调度（3.3） |

```yaml
metadata:
  labels:
    app: redis            # 业务名
    role: master          # 角色（master/slave）
    env: prod             # 环境
    tier: backend         # 分层
    release: stable       # 发布批次
```

> [!note] 补充：Label Selector —— 三种用法场景
> | 场景 | 载体 | 示例 |
> |---|---|---|
> | **命令行过滤** | `-l` / `--selector` | `kubectl get pods -l app=redis,env=prod` |
> | **资源内嵌选择器** | Service 的 `spec.selector`、RC/RS/Deployment 的 `spec.selector` | `selector: {name: redis}` |
> | **高级调度** | Pod 的 `spec.nodeSelector`、亲和性 `affinity` | `nodeSelector: {disktype: ssd}` |

> [!note] 补充：Label 与 Annotation 的对比（对照 1.4.12）
> | 维度 | Label | [[Annotation]] |
> |---|---|---|
> | 目的 | **标识 + 可被选择** | **记录任意元数据，不可被选择** |
> | 能否用于 selector | ✅ 能 | ❌ 不能 |
> | 内容限制 | key/value 有严格字符与长度限制 | **任意字符串（可放 JSON）** |
> | 典型内容 | `app=nginx`、`env=prod` | 构建号、Git SHA、发布者、Prometheus 抓取配置、Ingress 的 rewrite 规则 |

> [!question] 自测（1.4.3 / 1.4.4）
> 1. 为什么 Pod 里要有一个什么都不干的 Pause 容器？
> 2. Pod 的 Volume 与 PersistentVolume 的根本区别是什么？
> 3. `requests` 和 `limits` 分别影响什么环节？超了分别会怎样？
> 4. Label 和 Annotation 的核心区别是什么？"能不能被 selector 选中"是关键吗？

#### 1.4.5 Replication Controller(RC)

> [!note] 原文要点
> **1、它其实是定义一个期望场景，即声明某种 Pod 的副本数量在任意时刻都符合某个预期值。** 包括：（原文此处列举项未展开）
> 
> 原文后续条目：**2、升级**；**3、RC** —— **这两条均只有条目名，无展开内容**（原文此处为空/未展开）。

> [!warning] 版本演进（重要）
> **[[Replication Controller]] 是 Kubernetes 早期的副本控制器，现代已被 [[ReplicaSet]] 取代，日常使用则直接用 [[Deployment]]。**
> - **RC 的选择器只支持等式型**（`name=redis`）；**ReplicaSet 支持集合型**（`env in (prod,test)`），这是二者最主要的功能差异。
> - 现代 `kubectl` 中 `kubectl get rc` 仍可用，但**新建工作负载时不应再使用 RC**。
> - 原文第 3 章 3.2.1 讲的仍是 RC，读的时候请把它当作"**ReplicaSet 的前身**"来理解。

> [!note] 补充：RC 的四要素（原文"包括："后面未列出的内容）
> 一个 RC 的完整定义包含四部分，缺一不可：
>
> | 要素 | 字段 | 说明 |
> |---|---|---|
> | **① 期望副本数** | `spec.replicas` | "**某种 Pod 的副本数量在任意时刻都符合某个预期值**"中的那个"预期值" |
> | **② 标签选择器** | `spec.selector` | 决定这个 RC 管哪些 Pod（**RC 用等式型选择器**） |
> | **③ Pod 模板** | `spec.template` | 需要新建副本时，照这个模板造 Pod（**改模板不会自动重建已有 Pod！**） |
> | **④（隐含）重启策略** | `spec.template.spec.restartPolicy` | 必须是 `Always`（见 3.2.1 原文） |

```yaml
apiVersion: v1
kind: ReplicationController
metadata:
  name: redis
spec:
  replicas: 2                    # ① 期望副本数
  selector:                      # ② 标签选择器（RC 只支持等式型）
    name: redis
  template:                      # ③ Pod 模板
    metadata:
      labels:
        name: redis              # 必须能被 ② 选中！
    spec:
      restartPolicy: Always      # ④ 必须
      containers:
      - name: redis
        image: redis:3.2
        ports:
        - containerPort: 6379
```

> [!note] 补充：RC 的调谐循环（对应 3.2.1）
> ```
> loop:
>   实际副本数 = len(被 selector 选中的、非 terminating 的 Pod)
>   if 实际 > replicas:  删除多余的（优先删创建时间最短的）
>   if 实际 < replicas:  按 template 创建新 Pod
>   sleep
> ```
> **注意它是"数量守恒"，不是"身份守恒"**——RC 保证的是"**有 N 个**"，不是"**这 N 个还在**"。

> [!note] 补充：RC vs ReplicaSet vs Deployment（必背对比表）
> | 维度 | Replication Controller（RC） | ReplicaSet（RS） | Deployment |
> |---|---|---|---|
> | API 版本 | `v1` | `apps/v1` | `apps/v1` |
> | 选择器能力 | **仅等式型**（`=`、`!=`） | **等式型 + 集合型**（`in`、`notin`、`exists`） | 同 RS |
> | 副本管理 | ✅ | ✅ | ✅（内部**创建并管理 RS**） |
> | 滚动升级 | 靠 `kubectl rolling-update`（客户端实现，已废弃） | ❌ 不提供 | ✅ **`strategy: RollingUpdate / Recreate`** |
> | 版本回滚 | ❌ | ❌ | ✅ **`kubectl rollout undo`** |
> | 发布进度查看 | ❌ | ❌ | ✅ **`kubectl rollout status`**（1.4.6 原文强调的能力） |
> | 发布历史 | ❌ | ❌ | ✅ 保留 `revision` 历史 |
> | 现代是否推荐 | ❌ **已淘汰** | ⚠️ 一般**不直接用** | ✅ **部署无状态应用的首选** |
>
> **演进关系**：`RC →（选择器增强）→ ReplicaSet →（加上发布管理）→ Deployment`。
> 原文 1.4.6 说的"**Deployment 在内部使用了 Replica Set 来实现目的，它是对 RC 的一次升级**"正是这个意思。

> [!warning] 易错点：改了 RC/RS 的 template 不会重建已有 Pod
> 修改 `spec.template` 只影响**之后新建**的 Pod。已存在的 Pod 仍是旧版本。
> 要触发更新，必须**让旧 Pod 消失**（Deployment 通过"新建 RS + 扩容新 RS + 缩容旧 RS"来实现）。
> 这是"**Pod 是一次性的**"这一设计带来的必然结果。

#### 1.4.6 Deployment

> [!note] 原文要点（必背）
> **1、1.2 引入。为了更好解决 Pod 的编排问题。为此，Deployment 在内部使用了 Replica Set 来实现目的，它是对 RC 的一次升级。**
> **2、Deployment 对 RC 最大的一个升级是可随时知道当前 Pod 部署进度。**

> [!warning] 原文笔误 / 表述
> 原文"**1.2 引入**"指 **Kubernetes 1.2 版本引入 Deployment**。**注意不要与本章的"1.2 为什么要用Kubernetes"混淆**——原文写"1.2 引入"时未写明是"版本 1.2"，复习时需注意区分。

> [!note] 深度解析：两个"最大升级"分别指什么
> | 升级点 | 原文表述 | 展开 |
> |---|---|---|
> | **架构升级** | "**在内部使用了 Replica Set 来实现目的**" | Deployment **自己不管 Pod**，它管的是 **RS**；RS 再管 Pod。形成 `Deployment → ReplicaSet → Pod` 三级 |
> | **可观测性升级** | "**可随时知道当前 Pod 部署进度**" | 1.3 时代用 RC 做 rolling-update 时，**进度在客户端内存里，中途断了就不知道进行到哪了**；Deployment 把进度存在服务端（`status`），随时可查 |

```mermaid
flowchart TB
    D["Deployment: redis<br/>replicas: 3<br/>strategy: RollingUpdate"] --> RS1["ReplicaSet redis-abc (旧)<br/>replicas: 1"]
    D --> RS2["ReplicaSet redis-xyz (新)<br/>replicas: 2"]
    RS1 --> P1["Pod redis-abc-111"]
    RS2 --> P2["Pod redis-xyz-222"]
    RS2 --> P3["Pod redis-xyz-333"]
```
> 上图即滚动升级中间态：**新 RS 扩容到 2，旧 RS 缩容到 1，总数始终保持 3**。

> [!note] 补充：Deployment 的关键字段（速查表）
> | 字段 | 默认值 | 说明 |
> |---|---|---|
> | `spec.replicas` | 1 | 期望副本数 |
> | `spec.selector` | 必填 | **不可变字段**（创建后不能改，改了会导致孤儿 Pod） |
> | `spec.template` | 必填 | Pod 模板 |
> | `spec.strategy.type` | `RollingUpdate` | 另一种 `Recreate`（先全删再全建，会中断服务） |
> | `spec.strategy.rollingUpdate.maxUnavailable` | 25% | 升级过程中**最多允许多少个不可用**（可以是绝对数或百分比） |
> | `spec.strategy.rollingUpdate.maxSurge` | 25% | 升级过程中**最多可以超出期望副本数多少个** |
> | `spec.minReadySeconds` | 0 | 新 Pod 就绪后还要等多少秒才算可用（**防止"启动即崩"被误判为成功**） |
> | `spec.revisionHistoryLimit` | 10 | 保留多少个旧 RS 用于回滚 |
> | `spec.paused` | false | 暂停滚动更新 |

> [!note] 补充：Deployment 常用命令速查
> ```bash
> kubectl create deployment nginx --image=nginx:1.14      # 创建
> kubectl scale deployment nginx --replicas=5             # 扩容
> kubectl set image deployment/nginx nginx=nginx:1.16     # 更新镜像（触发滚动升级）
> kubectl rollout status deployment/nginx                 # 查看进度 ← 原文强调的能力
> kubectl rollout history deployment/nginx                # 查看历史 revision
> kubectl rollout undo deployment/nginx                   # 回滚到上一版
> kubectl rollout undo deployment/nginx --to-revision=2   # 回滚到指定版本
> kubectl rollout pause/resume deployment/nginx           # 暂停/恢复
> ```

> [!warning] 版本演进
> 原文说 Deployment 是"**1.2 引入**"且"**对 RC 的一次升级**"。到现代版本：
> - RC **彻底退场**，Deployment 成为**无状态应用的标准部署方式**；
> - 有状态应用用 **StatefulSet**（1.3 时代尚未 GA，因此原文未涉及）；
> - 守护进程用 **DaemonSet**，批处理用 **Job / CronJob**（原文 1.4 未涉及，属后续章节）。

> [!question] 自测（1.4.5 / 1.4.6）
> 1. RC、ReplicaSet、Deployment 三者的演进关系和核心差异？
> 2. Deployment 为什么"能知道部署进度"而 RC 不能？（提示：进度存在哪一侧）
> 3. `maxUnavailable` 和 `maxSurge` 各控制什么？
> 4. 改了 Pod 模板，已有 Pod 会立刻更新吗？为什么？

#### 1.4.7 Horizontal Pod Autoscaler(HPA)

> [!note] 原文要点（必背）
> **1、它是 Pod 的横向自动扩容，与之前 RC、Deployment 一样，也属于一种 Kubernetes 资源对象。** 
> **通过追踪分析 RC 控制的所有目标 Pod 的负载均衡变化情况，来确定是否需要针对性调整目标 Pod 的副本数，这是 HPA 的实现原理。**
> **当前 HPA 有以下两种方式作为 Pod 负载均衡度量指标**（原文列举项未展开）

> [!warning] 原文此处未展开
> 原文"**当前 HPA 有以下两种方式作为 Pod 负载均衡度量指标**"之后**没有任何内容**（原文此处为空/未展开），**没有列出这两种指标的名称**。
> **本笔记不臆造**。但结合 Kubernetes 1.3 的历史事实，这两类指标是：**CPU 利用率**与**自定义的度量指标（custom metrics）**。
> ⚠️ 注意：**这是基于历史版本的推断，非原文内容**，复习时请以原书为准。

> [!note] 补充：HPA 的工作机制
> ```
> ① Metrics 采集（Heapster/Metrics Server） → 得到每个 Pod 的实际指标值（如 CPU 120m）
> ② 计算利用率：usage = 实际值 / 目标 Pod 的 requests
> ③ 求平均：currentAvg = avg(所有目标 Pod 的 usage)
> ④ 计算期望副本数：
>       desiredReplicas = ceil(currentReplicas × (currentAvg / targetUtilization))
> ⑤ 写入被控对象（RC/Deployment）的 spec.replicas
> ⑥ 由 RC/Deployment 去完成真正的扩缩容
> ```
>
> $$\text{desiredReplicas} = \left\lceil \text{currentReplicas} \times \frac{\text{currentMetricValue}}{\text{targetMetricValue}} \right\rceil$$

> [!note] 补充：HPA 的关键要点
> | 要点 | 说明 |
> |---|---|
> | **作用对象** | 1.3 时代主要作用于 **RC**；现代作用于 **Deployment / ReplicaSet / StatefulSet** |
> | **它自己不创建 Pod** | HPA **只改被控对象的 `spec.replicas`**，真正的扩缩容由下层控制器执行 |
> | **度量来源（1.3）** | **Heapster**（1.3 时代的集群监控组件，从 cAdvisor 取数据） |
> | **度量来源（现代）** | **Metrics Server**（Heapster 已被废弃移除）+ **Custom Metrics API** / **External Metrics API** |
> | **CPU 度量必须设 requests** | 如果容器**没设 `resources.requests.cpu`**，HPA **拿不到利用率，无法工作** |
> | **冷却期** | 默认扩容后 3 分钟内不再缩容（`--horizontal-pod-autoscaler-downscale-stabilization`），防止抖动 |
> | **min/max** | `spec.minReplicas` / `spec.maxReplicas`，期望副本数会被**夹在这两个值之间** |

```yaml
apiVersion: autoscaling/v1
kind: HorizontalPodAutoscaler
metadata:
  name: php-apache
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: php-apache
  minReplicas: 1
  maxReplicas: 10
  targetCPUUtilizationPercentage: 50    # 目标 CPU 利用率 50%
```

> [!warning] 版本演进：HPA 的指标早已不止"两种"
> | 版本 | 支持的指标 |
> |---|---|
> | **1.3（原文）** | CPU 利用率 + 自定义指标（原文称"两种方式"） |
> | **autoscaling/v2（现代）** | **Resource 型**（cpu / memory）、**Pods 型**（如 QPS）、**Object 型**（如 Ingress 的 rps）、**External 型**（如消息队列长度），且**每个指标可设独立的扩缩行为（`behavior`）** |
>
> 另外，现代还有 **VPA（Vertical Pod Autoscaler，调 requests/limits）** 和 **Cluster Autoscaler（加节点）**，三者配合构成完整弹性体系——原文均未涉及。

> [!question] 自测（1.4.7）
> 1. HPA 自己会创建 Pod 吗？它通过什么手段实现扩容？
> 2. HPA 计算期望副本数的公式是什么？
> 3. 为什么容器不设 `resources.requests.cpu` 时 HPA 会失效？
> 4. 1.3 时代的度量来源组件是什么？现代换成了什么？

#### 1.4.8 Service

> [!abstract] 本节地位
> **Service 是第 1 章最核心的一节**（1.1 第 4 条已定调"**Service 是分布式集群架构的核心**"），也是 [[kube-proxy]]（3.5）、Endpoint Controller（3.2.5）、网络模型（3.7）三处的交汇点。
> 本节要掌握四块：**① Service 的定义**；**② 微服务架构中的角色**；**③ 负载均衡**；**④ 服务发现机制（环境变量 / DNS）**；**⑤ 外部系统如何访问（三种 IP + NodePort）**。

> [!note] 原文要点 1（必背）
> **1、它是最核心的资源对象之一，每个 Service 就是微服务架构中的一个微服务**，**Pod、RC 等资源对象其实都是这节所说的服务**。
> **从上图可知，Kubernetes 的 Service 定义了一个服务的访问入口地址**，**前端的应用（Pod）通过这个入口地址访问背后的一组由 Pod 副本组成的集群实例**，**Service 与其后端 Pod 副本集群之间则是通过 Label Selector 来实现无缝对接的**。
> **而 RC 的作用实际上是保证 Service 服务能力和服务质量始终处于预期标准。**

> [!warning] 原文笔误
> 原文"**Pod、RC 等资源对象其实都是这节所说的服务**"这句略含混，字面意思是"**Pod、RC 都是为 Service 服务的**"（即为提供这个"服务"而存在的资源）——**不是说 Pod 本身是一种 Service**。复习时注意断句。

> [!info] 建议复习原书图表：1.4.8 Service 与 Pod 关系图（原文明确提到"从上图可知"）
> 原文明示此处有一张图。核心结论：**前端 Pod → Service 的入口地址（ClusterIP:Port）→ 后端由多个 Pod 副本组成的集群**；**中间的"无缝对接"完全靠 Label Selector**，**RC 在旁边负责维持后端副本数量**。
> 这张图值得默写：**Service 是"访问入口"，RC 是"数量保证"，Label 是"关联方式"**——三者分工明确。

**原文要点 2、3（仅条目名）：**

> [!warning] 原文此处为空/未展开
> 原文 1.4.8 的 **2、Kubernees 提供的微服务架构** 与 **3、负载均衡** 两条**均只有条目名，没有展开内容**（原文此处为空/未展开）。
> **另注：原文写作 "Kubernees"**（少一个 t，见笔误总表）。
> 下方两条为结构化补充，**非原文内容**。

> [!note] 补充：要点 2 —— Kubernetes 提供的微服务架构
> ```
>  外部流量
>     │
>     ▼
>  [Service / Ingress]  ← 稳定入口（ClusterIP 或域名）
>     │  Label Selector
>     ▼
>  ┌─────────────────────────────┐
>  │  Pod × N（由 RC/Deployment 维持数量）│  ← 无状态，可随时被替换
>  └─────────────────────────────┘
>     │  每个 Pod 有独立 IP（IP-per-Pod）
>     ▼
>  [Pod 内容器共享 net namespace + Volume]
> ```
> **Kubernetes 扮演的角色**：把微服务的"**服务发现 + 负载均衡 + 实例生命周期管理**"三项基础设施**平台化**。
> 业务方只需要：① 写好容器镜像；② 声明 `replicas: 3`；③ 声明一个带 `selector` 的 Service。**剩下的全由平台承担**。

> [!note] 补充：要点 3 —— Service 的负载均衡
> | 层面 | 实现 | 说明 |
> |---|---|---|
> | **服务发现层** | Endpoint Controller 维护 `Endpoints` 对象 | 把"符合 selector 且 Ready 的 Pod"的 `ip:port` 收集起来 |
> | **转发层** | [[kube-proxy]]（3.5） | 每个 Node 上都有，把 Service 的 ClusterIP 翻译成转发规则 |
> | **算法（1.3 默认）** | **Round Robin（轮询）** | 3.5 原文：kube-proxy 建立 **SocketServer**，用 **Round Robin** 发到后端某个 Pod 端口 |
> | **会话保持** | `service.spec.sessionAffinity = "ClientIP"` | 3.5 原文：同一 ClientIP 的请求都转发到**同一个后端 Pod**；默认是 `None` |
> | **现代实现** | **iptables 模式**（随机选择）/ **IPVS 模式**（rr/lc/dh/sh/sed/nq 多种算法） | 轮询的"SocketServer"模式（userspace）已被淘汰 |
>
> ⚠️ **关键**：**ClusterIP 是虚拟 IP，不在任何网卡上**，它只存在于 iptables/IPVS 规则里。`ping` 它通常不通，**必须用 `ip:port` 访问**。

---

**原文要点 4：Kubernetes 的服务发现机制**

> [!note] 原文要点（必背，三步推理）
> **4、Kubernetes 的服务发现机制**
> **① 由于每个 Kubernetes 的 Service 都有一个唯一的 ClusterIP 以及唯一名字，而名字是用户自定义，一般不改变，所以完全可固话在配置文件中**，**接下来问题是如何通过名字找到对应 ClusterIP**。
> **② 环境变量方式**
> **③ DNS 系统**

> [!warning] 原文笔误
> "**完全可固话在配置文件中**" —— "**固话**"应为"**固化**"。

**服务发现的推理链条（原文逻辑，必须理解）：**

| 步骤 | 内容 |
|---|---|
| ① 观察 | Service 有**唯一 ClusterIP** + **唯一名字** |
| ② 结论 | **名字稳定（用户自定义、一般不改）**，ClusterIP 也稳定 → **名字可以直接固化进配置文件** |
| ③ 剩下的问题 | **如何通过"名字"找到对应的 ClusterIP？** ← 这就是服务发现要解决的 |
| ④ 方案 A | **环境变量方式** |
| ⑤ 方案 B | **DNS 系统** |

> [!note] 补充：方案 A —— 环境变量方式
> kubelet 在**创建 Pod 时**，把**当时已存在的所有 Service** 的连接信息注入该 Pod 容器的环境变量：
> ```bash
> REDIS_MASTER_SERVICE_HOST=10.0.0.11     # Service 的 ClusterIP
> REDIS_MASTER_SERVICE_PORT=6379          # Service 的端口
> REDIS_MASTER_PORT=tcp://10.0.0.11:6379
> REDIS_MASTER_PORT_6379_TCP=tcp://10.0.0.11:6379
> REDIS_MASTER_PORT_6379_TCP_PROTO=tcp
> REDIS_MASTER_PORT_6379_TCP_ADDR=10.0.0.11
> REDIS_MASTER_PORT_6379_TCP_PORT=6379
> ```
> 命名规则：Service 名转大写，中划线 `-` 转下划线 `_`，再加后缀。
>
> ⚠️ **致命缺陷（高频考点）**：**环境变量是 Pod 创建时注入的静态快照**。
> **如果 Service 在 Pod 之后才创建，Pod 里就没有它的环境变量！** 所以**必须先建 Service，再建 Pod**（或者用 DNS）。

> [!note] 补充：方案 B —— DNS 方式
> ```bash
> # 同 Namespace 内，直接用 Service 名
> curl http://redis-master:6379
> # 跨 Namespace，用全称
> curl http://redis-master.prod.svc.cluster.local:6379
> ```
> FQDN 格式：`<service-name>.<namespace>.svc.<cluster-domain>`，默认 cluster domain 是 `cluster.local`。
>
> | 版本 | DNS 组件 |
> |---|---|
> | **1.3（原文时期）** | **kube2sky + etcd + skydns**（或早期 kube-dns） |
> | 1.11 ~ 1.20 | **kube-dns**（dnsmasq + kubedns + sidecar） |
> | **1.13+ 至今（默认）** | **CoreDNS**（1.21 起成为唯一默认） |
>
> **DNS 方案的优势**：**动态**，Service 随时创建随时可解析；**无顺序依赖**。
> **代价**：需要 DNS 服务本身高可用，且**客户端有 DNS 缓存**（如 JVM 默认永久缓存），Service 重建后可能仍解析到旧 IP。

> [!note] 补充：环境变量 vs DNS（对比表）
> | 维度 | 环境变量 | DNS |
> |---|---|---|
> | 时效性 | **静态**，Pod 创建时的快照 | **动态**，随时解析最新 |
> | 顺序要求 | **Service 必须先于 Pod 创建** ❌ | 无要求 ✅ |
> | 跨 Namespace | 支持（变量名含 namespace 无区分，实际只在同 ns 注入） | **支持**（用 FQDN）✅ |
> | 依赖组件 | 无（kubelet 注入） | 需要 **CoreDNS/kube-dns** 正常运行 |
> | 现代推荐度 | 不推荐（仅作兜底） | ✅ **推荐** |

> [!warning] 版本演进
> - 1.3 时代的 DNS 方案（kube2sky + skydns）**早已被 CoreDNS 取代**。
> - 另外，**1.3 时代 Service 的 ClusterIP 来自 `--service-cluster-ip-range` 指定的 CIDR**，靠 apiserver 在本地分配；**现代版本已引入 IP 分配器（allocator）并支持 IPv4/IPv6 双栈**。
> - 现代还有 **Headless Service**（`clusterIP: None`），直接返回 Pod IP 列表，供 StatefulSet 使用——原文未涉及。

---

**原文要点 5：外部系统访问 Service 的问题（三种 IP）**

> [!note] 原文要点（必背）
> **5、外部系统访问 Service 的问题**
> **三种 IP：**
> **① Node IP 是每个节点网卡的 IP 地址。**
> **② Pod IP 是每个 POD 的 IP 地址，一个虚拟二层网络，POP 之间通过虚拟二层网络通信，真实流量走的是 Node IP。**
> **③ Service 的 Cluster IP。**
> **④ 如果外部要访问 Cluster IP，通过 Node port。**

> [!warning] 原文笔误
> - "**Nod IP**" 应为 "**Node IP**"（少一个 e）。
> - "**POP 之间通过虚拟二层网络通信**" —— "**POP**" 应为 "**Pod**"（见笔误总表；后文 3.7 亦有 "POd"）。
> - 原文标题说"**三种 IP**"，但下面列了 **①②③④ 四条**（第 ④ 条是"解决办法"而非"第四种 IP"），**编号与标题不完全对应，保留原样**。

> [!note] 核心考点：三种 IP 对比表（必背）
> | IP 类型 | 是什么 | 来源 / 分配者 | 能否被集群外直接访问 | 稳定性 |
> |---|---|---|---|---|
> | **Node IP** | **每个节点（物理机/虚拟机）网卡的 IP 地址** | 由**物理网络 / 云平台的 IaaS 层**分配 | ✅ **能**，这是集群与外界的真实接口 | 节点不变则不变 |
> | **Pod IP** | **每个 Pod 的 IP 地址**，构成**一个虚拟二层网络** | 由 **CNI 网络插件**（如 [[Flannel]]）从节点 Pod CIDR 中分配 | ⚠️ 集群内可直连（IP-per-Pod 模型要求），**集群外通常不可达** | ❌ **Pod 重建即变** |
> | **Cluster IP** | **Service 的虚拟 IP** | 由 apiserver 从 `--service-cluster-ip-range` 分配 | ❌ **不能**（虚拟 IP，只存在于转发规则中） | ✅ Service 生命周期内不变 |

> [!note] 深度解析：为什么 Pod IP 是"虚拟二层网络"，而"真实流量走的是 Node IP"
> 这是 **Flannel / VXLAN 这类覆盖网络（overlay）** 的本质：
> ```
> Node A (Node IP 192.168.1.10)                Node B (Node IP 192.168.1.11)
>   Pod X (Pod IP 172.17.0.2)                    Pod Y (Pod IP 172.17.1.5)
>        │                                            ▲
>        └── 虚拟二层帧 → 封装成 UDP/VXLAN 包 ─────────┘
>            外层 IP 头：src=192.168.1.10  dst=192.168.1.11   ← 真实流量走 Node IP
>            内层 IP 头：src=172.17.0.2    dst=172.17.1.5     ← Pod 看到的"二层直连"
> ```
> - **Pod 的视角**：我和对端 Pod 在同一个二层网络里，直接按 Pod IP 通信（**这正是 3.7.1 的 IP-per-Pod 模型要求**）。
> - **物理网络的视角**：它只看到 Node IP 之间的 UDP/VXLAN 报文，**根本不知道 Pod IP 的存在**。
> - **封装/解封装**由 CNI 插件（Flannel 的 `flanneld` + 内核 VXLAN，或 `flannel.1` 网卡）完成。
>
> **一句话**：**Pod IP 是"虚拟二层"的地址，靠封装隧道穿越物理网络，物理网络上跑的是 Node IP。**

> [!note] 补充：外部访问 Service 的四种方式（第 ④ 条的展开）
> | 方式 | 配置 | 访问形式 | 适用场景 | 原文是否涉及 |
> |---|---|---|---|---|
> | **NodePort** | `spec.type: NodePort` | `http://<任一Node IP>:<30000-32767>/` | 原文第 ④ 条"**如果外部要访问 Cluster IP，通过 Node port**" | ✅ 原文明确 |
> | **LoadBalancer** | `spec.type: LoadBalancer` | 云厂商自动创建外部 LB | 云上生产（裸机可用 MetalLB） | ❌ 未涉及 |
> | **ExternalIP** | `spec.externalIPs: [1.2.3.4]` | 直接用一个已存在的 IP | 有现成公网 IP | ❌ 未涉及 |
> | **Ingress** | Ingress 资源 + Ingress Controller | **七层 HTTP 路由**，按域名/路径转发 | 现代 HTTP 服务的标准入口 | ❌ 未涉及（1.3 时代尚未成熟） |

```yaml
apiVersion: v1
kind: Service
metadata:
  name: redis-master
spec:
  type: NodePort              # ← 原文第 ④ 条的方式
  selector:
    name: redis               # ← Label Selector，与 1.1 第 5 条呼应
  ports:
  - port: 6379                # Service 暴露的端口（ClusterIP:6379）
    targetPort: 6379          # 后端 Pod 的端口
    nodePort: 30001           # 可选；不指定则由系统从 30000-32767 自动分配
```

> [!note] 补充：ClusterIP vs NodePort vs LoadBalancer（必背对比表）
> | 类型 | ClusterIP | NodePort | LoadBalancer |
> |---|---|---|---|
> | 默认值 | ✅ **默认类型** | 需显式指定 | 需显式指定 |
> | 分配 ClusterIP | ✅ | ✅ | ✅ |
> | 分配节点端口（30000–32767） | ❌ | ✅ **每个 Node 上都开** | ✅（通常先有 NodePort） |
> | 分配外部 LB | ❌ | ❌ | ✅（**依赖云厂商**） |
> | 集群内可访问 | ✅ | ✅ | ✅ |
> | 集群外可访问 | ❌ | ✅ `<NodeIP>:<NodePort>` | ✅ `<ExternalIP>:<Port>` |
> | 典型用途 | 内部微服务互访 | 开发/测试、裸机暴露 | 云上生产对外暴露 |
> | 缺点 | 外部访问不了 | 端口范围受限、暴露节点端口 | 每个 Service 都要一个 LB，**成本高**（→ 用 Ingress 收敛） |

> [!warning] 易错点集合（Service）
> 1. **ClusterIP 不是真实网卡 IP**，`ping` 不通是正常的；它只在 iptables/IPVS 规则中存在，**且必须带端口访问**。
> 2. **NodePort 会在所有 Node 上开端口**，即使那个 Node 上没有后端 Pod——因为 iptables 规则会把流量再转发到有 Pod 的节点。
> 3. **Service 的 selector 为空** 时不会自动创建 Endpoints，需要**手工创建 Endpoints 对象**（常用于代理集群外部的数据库）。
> 4. **ReadinessProbe 失败会让 Pod 从 Endpoints 中移除**（见 3.4.3），所以"Service 后端列表"≠"所有匹配的 Pod"，而是"**所有匹配且 Ready 的 Pod**"。
> 5. **环境变量方式有顺序依赖**，Service 必须先于 Pod 创建。

> [!question] 自测（1.4.8）
> 1. 原文说服务发现要解决的核心问题是什么？（提示：名字 → ClusterIP）
> 2. 环境变量方式有什么致命缺陷？为什么？
> 3. 三种 IP 分别由谁分配？哪个集群外能直接访问？
> 4. 为什么"Pod 之间在虚拟二层网络通信，真实流量走的是 Node IP"？
> 5. ClusterIP / NodePort / LoadBalancer 的访问范围与代价差异？

#### 1.4.9 Volumn

> [!warning] 原文笔误
> 标题原文写作 **"Volumn"**，应为 **"Volume"**。本笔记**标题保留原样**，正文中除引用原文外统一写作 Volume。

> [!note] 原文要点
> **1、它能被多个 Pod 容器共享，与 Docker 里的类似。**
> **2、emptyDir**
> **3、hostPath**
> **3、NFS**

> [!warning] 原文此处未展开 + 编号重复
> - 原文列出的 **emptyDir / hostPath / NFS** 三条**均只有类型名，无展开内容**（原文此处为空/未展开）。
> - **原文出现两个"3、"**（hostPath 和 NFS 都是 3），**编号重复，保留原样**。

> [!note] 补充：Volume 的定位
> | 维度 | 内容 |
> |---|---|
> | **是什么** | 定义在 **Pod** 上的存储抽象，**Pod 内多个容器共享**（原文第 1 条） |
> | **解决什么问题** | ① **容器重启后数据不丢**（容器文件系统是镜像层 + 可写层，容器重建就没了）；② **Pod 内容器间交换数据** |
> | **与 Docker Volume 的异同** | 原文说"**与 Docker 里的类似**"——相同点是都提供可持久化目录；**不同点**是 K8s Volume **定义在 Pod 级**，Pod 内所有容器共享，且类型远比 Docker 丰富 |
> | **生命周期** | **= Pod 的生命周期**。Pod 删除 → Volume 删除 → 数据丢失（emptyDir 等临时型） |
> | **声明位置** | `spec.volumes[]` 定义卷，`spec.containers[].volumeMounts[]` 挂载 |

> [!note] 补充：1.3 时代常见 Volume 类型（原文列出的 3 种 + 常用补充）
> | 类型 | 数据存在哪 | 生命周期 | 典型用途 | 原文 |
> |---|---|---|---|---|
> | **emptyDir** | **节点上的临时目录**（默认在磁盘，也可 `medium: Memory` 放内存） | **随 Pod 创建而建，随 Pod 删除而删** | 暂存、Pod 内多容器共享（如 sidecar 采集日志）、计算中间结果 | ✅ 列出 |
> | **hostPath** | **宿主机（Node）上的真实路径** | **不受 Pod 生命周期影响**，但**绑定在特定节点** | 访问节点文件（如 `/var/log`、Docker socket、cgroup）；**DaemonSet 常用** | ✅ 列出 |
> | **NFS** | **网络文件系统（NFS server）** | **独立于 Pod 与节点** | 跨节点共享只读/读写数据；**1.3 时代最常见的"准持久化"方案** | ✅ 列出 |
> | gitRepo | 启动时 clone 一个 git 仓库 | 随 Pod | 早期用法，已废弃 | ❌ |
> | secret / configMap | etcd（经 tmpfs） | 随 Pod | 注入密钥与配置（见 3.6.5） | ❌ |
> | downwardAPI | Pod 自身元数据 | 随 Pod | 把 Pod 名、Label 等写进文件 | ❌ |

> [!warning] 易错点
> 1. **hostPath 有严重的可移植性与安全隐患**：Pod 漂移到别的节点就"读不到原来的文件"；且能挂载 `/`、`/etc` 等敏感路径，**等于给容器开了宿主权限后门**。生产环境应配合 **PodSecurityPolicy / Pod Security Admission** 限制。
> 2. **emptyDir 用 `medium: Memory` 时**，占用的是**容器的内存限额**（计入 `limits.memory`），且**节点重启数据全丢**。
> 3. **NFS 这类网络存储在 1.3 时代是"直接在 Pod 里写 NFS 地址"**，配置信息**散落在业务 YAML 里**——这正是 1.4.10 **PersistentVolume** 要解决的问题（把"存储细节"与"存储使用"解耦）。

> [!note] 补充：1.4.9 与 3.6.5 的呼应
> 原文 3.6.5 讲 **Secret 私密凭据**，Secret 的一种典型消费方式就是**作为 Volume 挂载**（`volumes[].secret.secretName`），以文件形式出现在容器内，而不是环境变量——**因为环境变量会出现在 `docker inspect` / `/proc/1/environ` 里，容易泄漏**。

#### 1.4.10 Persistent Volume

> [!note] 原文要点（必背）
> **1、Volumn 是定义在 Pod 上，属于计算资源一部分。** **"网络存储"是相对独立于"计算资源"而存在的一种实体资源。** 
> **在使用 VM 时，一般通常先定义一个网络存储，然后从中划出一个网盘并挂载到虚拟机上。** **Persistent Volume 起到类似作用。**

> [!warning] 原文笔误
> 本条原文写作 **"Volumn"**，应为 **Volume**。（引用时保留原样）

> [!note] 深度解析：原文的比喻（VM 时代的类比）
> | VMware/VM 时代的做法 | Kubernetes 的对应物 |
> |---|---|
> | 先定义一个**网络存储**（如一个 NFS共享 / 一个 iSCSI LUN / 一块云盘） | **PersistentVolume（PV）** —— 集群管理员预先创建的存储资源 |
> | 从中**划出一个网盘** | **PersistentVolumeClaim（PVC）** —— 用户申请"我要 10Gi" |
> | **挂载到虚拟机上** | Pod 的 `spec.volumes[].persistentVolumeClaim` —— 把 PVC 挂进 Pod |
>
> **核心思想**：**把"存储是怎么来的"（底层是 NFS 还是 Ceph 还是云盘）与"我要用多少存储"彻底解耦**。
> - **管理员**关心 PV（存储细节）；
> - **开发者**只关心 PVC（"我要 10Gi，要能读写"）；
> - 二者由 **PV Controller** 自动绑定。

> [!note] 补充：Volume vs PersistentVolume vs PVC（必背对比表）
> | 维度 | Volume（1.4.9） | PersistentVolume（PV，1.4.10） | PersistentVolumeClaim（PVC） |
> |---|---|---|---|
> | **是什么** | Pod 上的存储定义 | **集群级别的存储资源对象** | **用户对存储的请求（申领）** |
> | **谁创建** | 写 Pod YAML 的人 | **集群管理员**（或 StorageClass 动态供给） | **应用开发者** |
> | **作用域** | **Pod 内**（随 Pod 消亡） | **集群级**，不属于任何 Namespace | **Namespace 级** |
> | **是否含存储细节** | ✅ **含**（如 NFS 的 server 地址写在 Pod 里） | ✅ **含**（后端类型、容量、访问模式、回收策略） | ❌ **不含**（只说"要多大、要什么访问模式"） |
> | **生命周期** | = Pod | **独立于 Pod / Namespace** | 独立于 Pod，被 Pod 引用 |
> | **与用户的关系** | 开发者要知道 NFS 地址 | 开发者**完全不用关心** | 开发者唯一要写的东西 |

```yaml
# 1) 管理员创建 PV（集群级）
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-nfs-10g
spec:
  capacity:
    storage: 10Gi
  accessModes:
  - ReadWriteMany          # 多节点读写
  persistentVolumeReclaimPolicy: Retain   # Retain / Recycle(已废弃) / Delete
  nfs:
    server: 10.0.0.5
    path: /exports/data
---
# 2) 开发者申请 PVC（Namespace 级）
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mypvc
  namespace: default
spec:
  accessModes:
  - ReadWriteMany
  resources:
    requests:
      storage: 5Gi         # 申请 5Gi，会从 >=5Gi 的 PV 里挑一个绑定
---
# 3) Pod 引用 PVC
spec:
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: mypvc
  containers:
  - name: app
    volumeMounts:
    - name: data
      mountPath: /data
```

> [!note] 补充：PV / PVC 关键字段速查
> | 字段 | 取值 | 说明 |
> |---|---|---|
> | **accessModes（访问模式）** | `ReadWriteOnce`（**RWO**，单节点读写）、`ReadOnlyMany`（**ROX**，多节点只读）、`ReadWriteMany`（**RWX**，多节点读写）、`ReadWriteOncePod`（**RWOP**，1.22+，单 Pod 读写） | **PV 与 PVC 必须匹配才可能绑定**；注意 RWO 是"**单节点**"不是"单 Pod"（除 RWOP） |
> | **persistentVolumeReclaimPolicy** | `Retain`（保留，需手工清理）、`Delete`（删除 PV 与后端存储）、`Recycle`（**已废弃**，早期仅 NFS 支持） | 决定 PVC 删除后 PV 怎么办 |
> | **PV 的 phase** | `Available` → `Bound` → `Released` → `Failed` | 绑定状态机 |
> | **storageClassName** | 如 `standard`、`nfs-client` | 决定用哪个 StorageClass 做**动态供给** |

> [!warning] 版本演进
> - 原文（1.3 时代）：**PV 需要管理员手工预先创建（静态供给）**，即"**先定义一个网络存储**"。
> - 现代：**Dynamic Provisioning（动态供给）是主流**——管理员只定义 **StorageClass**，用户建 PVC 时由 provisioner **自动创建 PV 和后端云盘**。
> - 原文的 `Recycle` 回收策略**已被废弃**，现在只有 `Retain` 和 `Delete`。
> - 1.3 时代 PV/PVC 还是 `v1` 的 beta 特性；现代已是稳定 API（**v1**），并新增了 **VolumeSnapshot（快照）**、**PVC 扩容（`allowVolumeExpansion`）**、**CSI 迁移**等能力。

> [!question] 自测（1.4.9 / 1.4.10）
> 1. Volume 定义在谁身上？生命周期跟谁走？
> 2. emptyDir / hostPath / NFS 的数据分别存在哪？生命周期分别跟谁走？
> 3. 原文的"VM 先定义网络存储，再划网盘挂载"比喻，分别对应 K8s 的哪三个对象？
> 4. PV 和 PVC 分别由谁创建？各自包含不包含"存储实现细节"？
> 5. `ReadWriteOnce` 是"单 Pod"还是"单节点"？

#### 1.4.11 Namespace

> [!note] 原文要点（必背）
> **1、它用于实现多租户的资源隔离。** **它通过将集群内部的资源对象"分配"到不同的 Namespace 中，形成逻辑上分组不同的项目、小组或用户组**，**便于不同的分组在共享使用整个集群的资源的同时还能被分别管理**。

> [!note] 补充：Namespace 的定位
> | 维度 | 内容 |
> |---|---|
> | **是什么** | 集群内的**逻辑分组 / 软隔离边界** |
> | **解决什么问题** | **多租户**：多个团队/项目**共享同一个物理集群**，但**各管各的**、互不干扰 |
> | **隔离强度** | ⚠️ **只是逻辑隔离，不是安全边界**——默认**网络是互通的**，需 NetworkPolicy 才能限制；RBAC 也要单独配 |
> | **作用域** | **Namespace 级资源**：Pod、Service、RC/Deployment、PVC、Secret、ConfigMap、ServiceAccount、Role、Event、ResourceQuota、LimitRange |
> | **不属于 Namespace 的资源（集群级）** | **Node**、**PersistentVolume**、**Namespace 本身**、ClusterRole、StorageClass |
> | **默认 Namespace** | `default`（用户资源）、`kube-system`（系统组件）、`kube-public`（1.6+）、`kube-node-lease`（1.13+，存 Node 心跳 Lease） |

```bash
kubectl get namespaces                       # 列出
kubectl create namespace dev                 # 创建
kubectl get pods -n kube-system              # 指定 namespace 查看
kubectl config set-context --current --namespace=dev   # 切换默认 namespace
```

> [!note] 补充："分别管理"具体指什么（原文最后一句的展开）
> | 管理能力 | 实现手段 | 对应章节 |
> |---|---|---|
> | **资源配额** | 每个 Namespace 设 **ResourceQuota**（限制总 CPU/内存/对象数量） | **3.2.3 ResourceQuota Controller** |
> | **默认/最大资源限制** | 每个 Namespace 设 **LimitRange** | 3.2.3 原文提到 **LimitRanger** |
> | **访问权限** | **RBAC**：Role/ClusterRole + RoleBinding，把用户限定在某个 Namespace | **3.6.2 授权**（1.3 时代是 ABAC） |
> | **网络隔离** | **NetworkPolicy**（1.3 时代尚未成熟，原文未涉及） | — |
> | **身份** | 每个 Namespace 自动创建 **default [[Service Account]]** | **3.6.4** |

> [!warning] 易错点
> 1. **Namespace 不是安全边界**！两个 Namespace 的 Pod **默认可以互相访问**（因为网络是扁平的 IP-per-Pod）。真正的隔离要靠 **NetworkPolicy + RBAC**。
> 2. **删 Namespace 会级联删除里面所有资源**（见 3.2.4，删除顺序是 ServiceAccount、RC、Pod、Secret、PersistentVolume、LimitRange、ResourceQuota、Event），所以 `kubectl delete ns` 是**高危操作**。
> 3. **DNS 上跨 Namespace 访问**要用 FQDN（`svc.ns.svc.cluster.local`），只写 Service 名会解析到**当前 Namespace**。
> 4. **名字只在 Namespace 内唯一**：`default` 和 `dev` 里可以各有一个叫 `redis` 的 Service，互不影响。

> [!note] 补充：Namespace 的删除流程（与 3.2.4 呼应，先记住轮廓）
> ```
> 用户发起删除
>   → Namespace 被标记"优雅删除"，状态置为 Terminating
>   → NamespaceLifecycle 准入插件阻止再往里建新资源（3.2.4）
>   → Namespace Controller 逐个删除 ns 下的资源对象
>   → 删完后执行 finalize，清空 spec.finalizers
>   → Namespace 资源本身被删除
> ```
> **常见坑**：Namespace 卡在 `Terminating` 出不来，通常是**某个资源的 finalizer 没被清理**（如有 CRD 资源或 `kubernetes` 这个默认 Service 的异常）。

#### 1.4.12 Annotation

> [!warning] 原文此处完全为空
> 原文 1.4.12 只有标题 **"Annotation"**，**下面一条内容都没有**（原文此处为空/未展开）。
> **本笔记保留标题，不臆造原文内容**；下方全部为结构化补充。

> [!note] 补充：Annotation 是什么
> | 维度 | 内容 |
> |---|---|
> | **是什么** | 附加在资源对象上的**任意非标识性元数据**（`key: value`，value 可放长文本、JSON） |
> | **解决什么问题** | Label 有长度与字符集限制、且承担"被选择"职责，不适合放**描述性/工具性信息**；Annotation 就是给这些"**给人或工具看、但不参与选择**"的信息准备的 |
> | **能否被 selector 选中** | ❌ **不能**——这是它与 Label 最本质的区别 |
> | **长度限制** | key 格式同 Label；**value 无长度硬限制**（但总大小受 etcd 对象 1.5MB 限制） |
> | **谁在用** | 各类工具与控制器：`kubectl apply` 的 last-applied-configuration、Ingress Controller 的 rewrite 规则、Prometheus 的抓取配置、Service Mesh 的注入配置、云厂商 LB 的参数 |

```yaml
metadata:
  annotations:
    # 1) kubectl apply 用它做三方合并（记录上次应用的完整配置）
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"v1","kind":"Pod",...}
    # 2) 构建/发布信息
    buildVersion: "v1.8.2"
    gitCommit: "a1b2c3d"
    # 3) 给控制器看的指令
    prometheus.io/scrape: "true"
    prometheus.io/port: "9090"
    nginx.ingress.kubernetes.io/rewrite-target: /
    # 4) 描述性说明
    description: "该 Service 由订单团队维护，联系人 xxx"
```

> [!note] 补充：Label vs Annotation（再次对比，必背）
> | 维度 | [[Label]] | [[Annotation]] |
> |---|---|---|
> | **核心用途** | **标识与选择** | **描述与记录** |
> | **能否用于 selector** | ✅ | ❌ |
> | **参与控制器匹配（RC/Service）** | ✅ | ❌ |
> | **value 限制** | ≤63 字符，字符集受限 | **几乎无限制**，可放 JSON |
> | **典型内容** | `app=nginx`、`env=prod`、`role=master` | 构建号、Git SHA、工具配置、联系人、说明文档 |
> | **是否影响调度/路由** | **会**（如 nodeSelector） | **不会**（除非某个控制器专门去读它） |

> [!tip] 判断口诀
> **"这个信息会不会被用来'选中'一批对象？"**
> - 会 → 用 **Label**；
> - 不会，只是给人和工具看的备注/配置 → 用 **Annotation**。

---

> [!note] 第 1 章总结：12 组术语速查总表（复习时对照默写）
> | 编号 | 术语 | 一句话定位 | 关键配对/关联 |
> |---|---|---|---|
> | 1.4.1 | **[[Master]]** | 集群控制节点，独占一台机器 | apiserver + controller-manager + scheduler + etcd |
> | 1.4.2 | **[[Node]]** | 工作负载节点（物理机/虚拟机） | kubelet + kube-proxy + 运行时；宕机后负载转移到其他节点 |
> | 1.4.3 | **[[Pod]]** | 调度最小单位；含 Pause 根容器 + 业务容器 | 共享 Pause 的网络栈与 Volume |
> | 1.4.4 | **[[Label]]** | `key=value` 标签，**可被选择** | 与 **Label Selector** 配对，串联 Service / RC / Pod |
> | 1.4.5 | **[[Replication Controller]]** | 保证 Pod 副本数恒等于期望值 | 已被 RS/Deployment 取代 |
> | 1.4.6 | **[[Deployment]]** | 1.2 引入，内部用 RS，**能看部署进度** | Deployment → RS → Pod 三级 |
> | 1.4.7 | **[[HPA]]** | 按度量指标自动调副本数 | 改的是 RC/Deployment 的 `replicas` |
> | 1.4.8 | **[[Service]]** | **微服务访问入口**（ClusterIP + Port） | Label Selector 选后端；RC 保证后端数量 |
> | 1.4.9 | **[[Volume]]** | Pod 上定义的共享存储 | emptyDir / hostPath / NFS |
> | 1.4.10 | **[[PersistentVolume]]** | 独立于计算的存储实体资源 | 与 **PVC** 配对使用 |
> | 1.4.11 | **[[Namespace]]** | 多租户逻辑分组（**非安全边界**） | 与 ResourceQuota / LimitRange / RBAC 配合 |
> | 1.4.12 | **[[Annotation]]** | **不可被选择**的描述性元数据 | 与 Label 对比记忆 |

> [!question] 第 1 章综合自测
> 1. 用一句话说明：Kubernetes 如何实现"自动控制和自动纠错"？
> 2. 从"用户提交 YAML"到"Pod 跑起来"，中间经过了哪些组件？（先答出 apiserver → etcd → scheduler → kubelet 这条主线）
> 3. 为什么 Pod 需要 Pause 容器？Service 为什么不能用 Pod IP？
> 4. RC、RS、Deployment 的演进关系与各自能力边界？
> 5. 三种 IP（Node IP / Pod IP / Cluster IP）各自的分配者、稳定性与可达范围？
> 6. Volume、PV、PVC 三者的分工？为什么要有 PV 这层抽象？
> 7. Label 与 Annotation 的本质区别？Namespace 是安全边界吗？
> 8. HPA 的扩容公式？为什么必须设置 `resources.requests.cpu`？

---

## 第 2 章 Kubernetess实战

> [!warning] 原文笔误（章标题）
> 第 2 章章标题原文写作 **"Kubernetess实战"**（多写一个 s），应为 **Kubernetes实战**。本笔记**章标题保留原样**以便与原文/原书目录对齐，正文除引用外统一写作 Kubernetes。

> [!abstract] 本章主线
> 本章做两件事：**① 手工搭一个 Kubernetes 1.3 集群（2.1）**；**② 学会用 kubectl 操作它（2.2）**。
> 2.1 的顺序是典型的"**从底往上**"：**先装二进制（2.1.1）→ 再配并启动各服务（2.1.2，先 etcd，再 Master 三件套，再 Node 两件套）→ 再上安全（2.1.3）→ 讲怎么升级（2.1.4）→ 最后补网络（2.1.7）**。
> 2.2 讲 [[kubectl]] 这个唯一的人机接口。

> [!tip] 复习建议
> - 2.1 的**安装细节**（systemd 单元文件路径、具体参数）**不建议死记**，现代早已被 kubeadm 取代；
> - 但**"谁必须先启动"（etcd 先于一切）**、**"Master 上有哪些服务、Node 上有哪些服务"**、**"安全设置有哪两种模式"**、**"升级顺序为什么是 Node 先、Master 后"** 这四个问题**必须理解**，它们是理解集群拓扑的关键。
> - 2.2 的 **`-o` 输出格式**是**日常高频**，值得做速查卡。

### 2.1 Kubernetes安装与配置

> [!note] 章节定位
> 原文 2.1 下的编号是：**2.1.1 → 2.1.2 → 2.1.3 → 2.1.4 →（跳）→ 2.1.7**。
> **2.1.5、2.1.6 在语料中不存在**（见下方缺失标注）。

#### 2.1.1 安装Kubernetess(1.3)

> [!warning] 原文笔误
> 节标题原文写作 **"安装Kubernetess(1.3)"**，应为 **安装Kubernetes(1.3)**。

> [!note] 原文要点
> **1、解压安装包，server 子目录中的 `kubernetess-server-linux-amd64.tar.gz` 包含了 Kubernetess 需要运行的全部服务程序文件。**

> [!warning] 原文笔误
> 原文安装包名写作 **`kubernetess-server-linux-amd64.tar.gz`**，应为 **`kubernetes-server-linux-amd64.tar.gz`**。

> [!note] 补充：1.3 时代发行包的目录结构（理解"二进制安装"是怎么回事）
> ```
> kubernetes/                                  ← 解压后的顶层目录
> ├── server/
> │   └── kubernetes-server-linux-amd64.tar.gz ← 【原文提到的包】服务程序全部在这
> │        └── kubernetes/server/bin/
> │             ├── kube-apiserver              ← Master 组件
> │             ├── kube-controller-manager
> │             ├── kube-scheduler
> │             ├── kubelet                     ← Node 组件
> │             ├── kube-proxy
> │             ├── kubectl                     ← 客户端工具
> │             ├── hyperkube                   ← 多合一二进制（一个文件跑所有组件）
> │             └── ...
> ├── node/     ← kubernetes-node-linux-amd64.tar.gz（Node 侧精简包）
> ├── client/   ← 只有 kubectl
> └── test/     ← 测试相关
> ```
> **关键点**：
> 1. **Kubernetes 的所有组件都是静态编译的单个二进制文件**，没有依赖，拷到 `/usr/bin` 就能跑。
> 2. **server 包**里既有 Master 组件也有 Node 组件（因为 Master 节点上也跑 kubelet/kube-proxy 是允许的）。
> 3. **原文强调"包含了……全部服务程序文件"**——说明这种方式是"**下载即用，无需编译**"。

> [!note] 补充：为什么叫"二进制安装"以及它的地位
> | 安装方式 | 说明 | 时代 |
> |---|---|---|
> | **二进制 + systemd**（本章做法） | 手工拷二进制、手写 `.service` 文件、手配证书 | **1.3 时代主流**，学习价值高、可复现性差 |
> | **kubeadm** | `kubeadm init` / `kubeadm join`，自动写证书与 static pod 清单 | **1.4 引入、1.13 后成熟，现代主流** |
> | **托管服务** | GKE / EKS / AKS / 阿里云 ACK / 腾讯云 TKE | 云上生产首选 |
> | **kOps / Kubespray** | 分别面向 AWS 与通用裸机的自动化部署 | 现代 |
>
> ⚠️ **原文第 2 章讲的是第一种**。学它**不是为了照着装**，而是为了**理解每个组件的启动参数**——因为 kubeadm 把这些参数藏起来了，而 3.1 会讲 `--insecure-port`、`--secure-port` 这些参数。

> [!warning] 版本演进
> - 1.3 时代是**二进制 + systemd**；现代 kubeadm 把 Master 组件以 **static pod**（`/etc/kubernetes/manifests/*.yaml`）形式交给 kubelet 托管，kubelet 自己就是 systemd 服务。
> - 现代发行包只提供 `kubectl`、`kubeadm`、`kubelet` 三个二进制（**kube-apiserver 等由 kubeadm 以容器镜像形式拉取**）。

#### 2.1.2 配置和启动Kubernetes服务

> [!note] 原文要点 1、2
> **1、Kubernetess 服务都可以通过直接运行二进制文件加上启动参数完成。** **常见做法是将这些服务配置为 Linux 系统开机自动启动的服务。**
> **2、cenos7 默认开启防火墙服务 firewalld，而 Kubernetess 的 Master 与工作 Node 有大量网络通信，安全做法是在防火墙上配置各种组件需要相互通信的端口号，在一个安全范围的内部网络环境中可以关闭防火墙服务。**

> [!warning] 原文笔误
> 原文"**cenos7**" 应为 **CentOS 7**。

> [!note] 补充：组件端口表（"防火墙上配置端口号"具体要开哪些）
> | 组件 | 端口 | 方向 | 说明 |
> |---|---|---|---|
> | **etcd** | 2379 / 2380 | Master 之间 | 客户端 / peer 通信 |
> | **kube-apiserver** | **8080**（`--insecure-port`）、**6443**（`--secure-port`） | 所有 → Master | 非安全端口 / HTTPS 安全端口 |
> | **kube-controller-manager** | 10252 | 监控用 | 1.3 时代非安全端口 |
> | **kube-scheduler** | 10251 | 监控用 | 1.3 时代非安全端口 |
> | **kubelet** | **10250**（HTTPS API）、10255（只读，已废弃）、**4194（cAdvisor）** | Master → Node | Proxy API 走 10250 |
> | **kube-proxy** | 10249 | 监控用 | |
> | **NodePort Service** | **30000–32767** | 外部 → Node | 对外暴露服务 |
> | **Flannel VXLAN** | **UDP 8472**（VXLAN） | Node 之间 | 覆盖网络 |
>
> ⚠️ **现代集群**中 8080、10255、4194 这些**非安全端口均已废弃/移除**，只需关注 6443、10250、10257（controller-manager）、10259（scheduler）、2379/2380、30000-32767、8472。

> [!note] 补充：为什么 Master 与 Node 之间"有大量网络通信"
> | 通信 | 发起方 → 接收方 | 内容 |
> |---|---|---|
> | kubelet → apiserver | Node → Master | **心跳上报节点状态**（3.1.3）、**watch Pod 列表**、上报 Pod 状态 |
> | apiserver → kubelet | Master → Node | **Proxy API**（3.1.2）：查 Pod 日志、exec、port-forward |
> | kube-proxy → apiserver | Node → Master | watch Service 与 Endpoints 变化（3.5） |
> | Pod → apiserver | Node → Master | 应用通过 ServiceAccount Token 调 API（3.6.4） |
> | Pod ↔ Pod | **跨 Node** | **业务流量，走覆盖网络**（2.1.7） |

> [!note] 原文要点 3：Master 上的服务（四条子项，其中 ① 有内容，②③④ 及"启动"无内容）
> **3、Master 上的服务**
> - **① etcd 服务**
> - **② kube-apiserver 服务** ⚠️ *（仅条目名，原文无内容）*
> - **③ kube-controller-manager 服务** ⚠️ *（仅条目名，原文无内容）*
> - **④ kube-scheduler 服务** ⚠️ *（仅条目名，原文无内容）*
> - **④ 启动所有服务** ⚠️ *（仅条目名；**注意原文出现了两个"④"**，编号重复）*

> [!warning] 原文此处未展开
> 除 ① etcd 外，②③④ 及"启动所有服务"**均只有条目名，无展开内容**（原文此处为空/未展开）。
> **另注：原文有两个"④"**（scheduler 与"启动所有服务"），**编号重复，保留原样**。下方为结构化补充。

---

**① etcd 服务（原文有内容，必背）**

> [!note] 原文要点（逐句）
> **Etcd 服务作为 Kubernetess 集群的主数据库，在安装 Kubernetess 各服务之前需要首先安装和启动。**
> **下载后，将 etcd 和 etcdctl 文件复制到 `/usr/bin` 目录，设置 systemd 服务文件 `/usr/lib/system/system/etec.service`：**

> [!warning] 原文笔误
> 原文 systemd 路径写作 **`/usr/lib/system/system/etec.service`**，应为 **`/usr/lib/systemd/system/etcd.service`**：
> - "**/usr/lib/system/system/**" 应为 "**/usr/lib/systemd/system/**"；
> - "**etec.service**" 应为 "**etcd.service**"。

> [!note] 关键信息提取（三个"第一"）
> | 要点 | 内容 |
> |---|---|
> | **地位** | **etcd 是 Kubernetes 集群的主数据库**（原文原话） |
> | **安装顺序** | **在安装 Kubernetes 各服务之前需要首先安装和启动 etcd** ← 因为 apiserver 依赖它 |
> | **二进制** | `etcd`（服务端）、`etcdctl`（命令行客户端）→ 复制到 `/usr/bin` |
> | **托管方式** | **systemd 单元文件** `/usr/lib/systemd/system/etcd.service` |

```ini
# 补充示例：/usr/lib/systemd/system/etcd.service（结构示意，非原文）
[Unit]
Description=Etcd Server
After=network.target

[Service]
Type=notify
WorkingDirectory=/var/lib/etcd/
ExecStart=/usr/bin/etcd \
  --name=etcd-node1 \
  --data-dir=/var/lib/etcd \
  --listen-client-urls=http://0.0.0.0:2379 \
  --advertise-client-urls=http://192.168.1.10:2379 \
  --listen-peer-urls=http://0.0.0.0:2380 \
  --initial-advertise-peer-urls=http://192.168.1.10:2380 \
  --initial-cluster=etcd-node1=http://192.168.1.10:2380

[Install]
WantedBy=multi-user.target
```

> [!note] 补充：etcd 在 Kubernetes 中的角色（必背）
> | 问题 | 答案 |
> |---|---|
> | 存了什么？ | **集群全部资源对象的期望状态与状态**（Pod/Service/RC/Node/Namespace/Secret…） |
> | 谁来读写？ | **只有 [[kube-apiserver]] 直接读写它**（3.1.3） |
> | 一致性算法？ | **Raft**（etcd v3 用 raft） |
> | 为什么成员数是奇数？ | **quorum = ⌊n/2⌋+1**，3 节点容忍 1 坏，5 节点容忍 2 坏；4 节点仍只容忍 1 坏，**偶数无收益** |
> | 性能瓶颈？ | **磁盘 fsync 延迟**（要求 SSD）与**存储大小**（默认 2GB 配额） |
> | 备份怎么做？ | `etcdctl snapshot save` / `--data-dir` 冷备 |
>
> **一句话**：**etcd 挂了 = 集群"失忆"**（已跑的 Pod 还活着，但再也管不了、改不了、扩不了）。

---

**② kube-apiserver 服务（原文为空，补充）**

> [!note] 补充：关键启动参数
> | 参数 | 作用 | 备注 |
> |---|---|---|
> | `--etcd-servers` | 指定 etcd 地址（如 `http://192.168.1.10:2379`） | **必配，且必须是第一个要考虑的依赖** |
> | `--insecure-port` | 非安全 REST 端口，**默认 8080**（3.1.1） | ⚠️ **已废弃** |
> | `--secure-port` | HTTPS 安全端口，**默认 6443**（3.1.1） | 现代唯一端口 |
> | `--insecure-bind-address` | 非安全端口监听地址 | 1.3 默认 `127.0.0.1`（早期版本为 0.0.0.0） |
> | `--service-cluster-ip-range` | Service 的 ClusterIP 网段（如 `10.254.0.0/16`） | 不能与 Pod CIDR、物理网冲突 |
> | `--service-node-port-range` | NodePort 范围，默认 `30000-32767` | |
> | `--admission-control` | 准入控制器列表（3.6.3） | 1.3 时代常见默认值含 `NamespaceLifecycle,LimitRanger,ServiceAccount,ResourceQuota` |
> | `--authorization-mode` / `--authorization-policy-file` | 授权模式与 ABAC 策略文件（3.6.2） | |
> | `--client-ca-file`、`--tls-cert-file`、`--tls-private-key-file` | HTTPS 证书相关（2.1.3） | 安全端口必需 |
> | `--service-account-key-file` | Service Account Token 签名私钥（3.6.4） | 与 Token Controller 配合 |

> [!note] 补充：启动顺序为什么必须是 etcd → apiserver → 其余
> ```
> etcd（主数据库，必须先起来）
>   ↓
> kube-apiserver（唯一能读写 etcd 的组件）
>   ↓
> kube-controller-manager / kube-scheduler（只连 apiserver，不连 etcd）
>   ↓
> Node 上的 kubelet / kube-proxy（只连 apiserver）
> ```
> **controller-manager 和 scheduler 都不直接连 etcd**——这是 3.1.3"集群功能模块之间的通信"的核心结论，先在这里建立印象。

---

**③ kube-controller-manager 服务（原文为空，补充）**

> [!note] 补充
> - 内含 **RC / Node / ResourceQuota / Namespace / Service / Endpoint / ServiceAccount / Token / PV** 等多个控制器（见 3.2、3.6.4）。
> - 关键参数：`--master`（apiserver 地址）、`--service-account-private-key-file`（3.6.4 里提到的"**API Server 私钥**"，用于签发 SA Token）、`--root-ca-file`、`--leader-elect=true`（多副本时选主，避免多个 CM 同时调谐）。
> - **一个原则**：**controller-manager 是"无状态"的**，靠 **leader election** 保证同一时刻只有一个在工作。

---

**④ kube-scheduler 服务（原文为空，补充）**

> [!note] 补充
> - 职责：**给新 Pod 选 Node**（3.3），并把绑定结果写回 apiserver。
> - 关键参数：`--master`、`--leader-elect=true`（同样需要选主）、`--policy-config-file`（指定调度策略文件）、`--algorithm-provider`（3.3 原文提到的 **AlgorithmProvider**）。
> - **它自己不创建 Pod**，只是**把 `pod.spec.nodeName` 填上**（即"绑定"），真正的创建由目标 Node 的 kubelet 完成。

---

**④ 启动所有服务（原文为空，补充）**

> [!note] 补充：启动与验证步骤
> ```bash
> # Master 上
> systemctl daemon-reload
> systemctl enable --now etcd
> systemctl enable --now kube-apiserver
> systemctl enable --now kube-controller-manager
> systemctl enable --now kube-scheduler
> # 验证
> kubectl -s 127.0.0.1:8080 get nodes
> etcdctl cluster-health
> ```
> **排错顺序口诀**：**etcd 通不通 → apiserver 起没起 → controller/scheduler 有没有连上 → kubelet 有没有注册节点**。

---

> [!note] 原文要点 4：Node 上的服务
> **4、Node 上的 kubelet、kube-proxy 服务**
> - **② kube-proxy 服务** ⚠️ *（仅条目名，原文无内容）*

> [!warning] 原文此处缺失 + 编号跳跃
> - 原文 **只有"② kube-proxy 服务"，没有"① kubelet 服务"**（编号从 ② 开始，**缺 ①**），且 **② 下也无内容**（原文此处为空/未展开）。
> - **保留原样，不做推测填补**；下方为结构化补充。

> [!note] 补充：kubelet 的关键启动参数（与 3.4 呼应）
> | 参数 | 作用 | 对应章节 |
> |---|---|---|
> | `--api-servers` | apiserver 地址（1.3 时代写法；现代用 `--kubeconfig`） | 3.1.3 |
> | `--register-node` | **是否向 API Server 注册自己**，默认 true | **3.4.1** |
> | `--config` | **静态 Pod 目录**，默认 `/etc/kubernetes/manifest/`（原文写作 `mainfest`） | **3.4.2** |
> | `--file-check-frequency` | 检查静态 Pod 目录的间隔，**默认 20s**（原文写作 `fequency`） | 3.4.2 |
> | `--manifest-url` | 从 HTTP 端点拉 Pod 清单（原文写作 `mainfest-url`） | 3.4.2 |
> | `--http-check-frequency` | 检查 HTTP 端点的间隔，**默认 20s** | 3.4.2 |
> | `--enable-debugging-handlers` | 是否开启调试接口（影响 3.1.2 Proxy API） | 3.1.2 |
> | `--pod-infra-container-image` | Pause 容器镜像地址 | 1.1 第 6 条 |
> | `--hostname-override` | 覆盖节点名 | 3.4.1 |

> [!note] 补充：kube-proxy 的关键启动参数（与 3.5 呼应）
> | 参数 | 作用 |
> |---|---|
> | `--master` | apiserver 地址 |
> | `--proxy-mode` | **转发模式**：1.3 默认 **userspace**；可选 **iptables**；现代还有 **ipvs** |
> | `--nodeport-addresses` | NodePort 监听哪些地址 |

> [!warning] 版本演进：kube-proxy 的模式变化（高频考点）
> | 模式 | 机制 | 时代 |
> |---|---|---|
> | **userspace**（1.3 默认，本章与 3.5 原文所述） | kube-proxy 进程**自己开一个 SocketServer** 接收请求，再 **Round Robin** 转发给 Pod。**流量要经过"内核 → 用户态 kube-proxy → 内核"两次拷贝** | 慢，**已被淘汰** |
> | **iptables**（1.2 引入，现代默认） | kube-proxy **只写 iptables 规则**，由内核 netfilter 直接 DNAT 转发，**不经过用户态** | 快，但 Service 数量大时规则线性膨胀 |
> | **IPVS**（1.8 GA，大规模集群推荐） | 用内核 **IPVS（LVS）** 做负载均衡，**O(1) 查找**，支持 rr/lc/dh/sh/sed/nq 多种调度算法 | 最快，Service 上千时优势明显 |
> | **kernelspace**（Windows） | Windows 节点专用 | — |
>
> **原文 3.5 描述的是 userspace 模式**（"建立 SocketServer""Round Robin"），**读的时候要注意这是 1.3 的实现**。

> [!info] 建议复习原书图表：2.1.2 集群部署图（原文此处应有示意图）
> 一句话概括：该图应画出 **Master（etcd + apiserver + controller-manager + scheduler）与多个 Node（kubelet + kube-proxy + docker）的连接关系**。
> 核心结论：**Master 与 Node 之间只有一条通信通道——到 apiserver 的 REST 调用**；**etcd 只被 apiserver 访问**。

#### 2.1.3 Kubernetes集群的安全设置

> [!note] 章节定位
> 原文给出**两种安全设置路线**：**① 基于 CA 签名的双向数字认证（强，生产）**；**② 基于 HTTP BASE 或 TOKEN 的简单认证（弱，简单场景）**。

> [!warning] 原文此处大量条目为空
> - **"② 基于 CA 签名的双向数字证书的生成过程如下："** —— **后面无内容**（原文此处为空/未展开）；
> - **2、设置 kube-apiserver 的 CA 证书相关的文件和启动参数** —— **无内容**；
> - **3、基于 HTTP BASE 或 TOKEN 的简单认证** —— **无内容**。
> 保留编号，下方为结构化补充。

**1. 基于CA签名的双向数字认证方式**

> [!note] 原文要点
> **① 通信使用 HTTPS**，**要求 Master 上的 kube-apiserver、kube-controller-manager、kube-scheduler 进程以及各 Node 上的 kubelet、kube-proxy 进程进行 CA 签名双向数字证书安全设置**。

> [!note] 深度解析：为什么叫"双向"数字认证
> | 方向 | 单向 HTTPS（日常上网） | **双向 HTTPS（mTLS）** |
> |---|---|---|
> | 客户端验证服务端 | ✅ 浏览器验证网站证书 | ✅ Node 组件验证 apiserver 证书 |
> | **服务端验证客户端** | ❌ 不验证 | ✅ **apiserver 也验证 kubelet/kube-proxy 的证书** |
> | 目的 | 防止访问到假网站 | **防止"冒充 Node 组件"接入集群** |
>
> **在 Kubernetes 里的意义**：集群里**任何能连上 apiserver 的进程都能读改全集群数据**，所以**必须双向验证身份**。

> [!note] 补充：需要配置证书的进程清单（原文明确列举，必背）
> | 位置 | 进程 |
> |---|---|
> | **Master 上** | **kube-apiserver**、**kube-controller-manager**、**kube-scheduler** |
> | **Node 上** | **kubelet**、**kube-proxy** |
>
> ⚠️ 注意 **etcd 不在这个列表里**（原文未要求 etcd 也做 mTLS，但**现代生产环境强烈建议 etcd 也启用 TLS**）。

> [!note] 补充：CA 双向证书的生成过程（原文"② 生成过程如下"的补充）
> ```
> 1) 生成 CA 私钥 ca.key 与自签根证书 ca.crt
>      openssl genrsa -out ca.key 2048
>      openssl req -x509 -new -nodes -key ca.key -days 10000 -out ca.crt -subj "/CN=kube-ca"
>
> 2) 为每个组件生成私钥
>      openssl genrsa -out apiserver.key 2048       （以及 kubelet.key、proxy.key …）
>
> 3) 为每个组件生成证书签名请求 CSR
>      openssl req -new -key apiserver.key -out apiserver.csr -subj "/CN=kube-apiserver"
>
> 4) 用 CA 私钥签发，得到组件证书
>      openssl x509 -req -in apiserver.csr -CA ca.crt -CAkey ca.key \
>                   -CAcreateserial -out apiserver.crt -days 10000
>
> 5) 分发：ca.crt + 各组件自己的 crt/key 放到对应机器上
>      apiserver: --client-ca-file=ca.crt --tls-cert-file=apiserver.crt --tls-private-key-file=apiserver.key
>      kubelet 等: 用 --kubeconfig 指定自己的客户端证书
> ```
> **关键**：**所有组件信任同一个 CA（ca.crt）**，这样 apiserver 拿 `ca.crt` 就能验证任何组件的证书是不是"自己人"签的。

> [!note] 补充："设置 kube-apiserver 的 CA 证书相关的文件和启动参数"（原文"2、"的补充）
> ```bash
> kube-apiserver \
>   --secure-port=6443 \
>   --tls-cert-file=/etc/kubernetes/ssl/apiserver.crt \
>   --tls-private-key-file=/etc/kubernetes/ssl/apiserver.key \
>   --client-ca-file=/etc/kubernetes/ssl/ca.crt \
>   --service-account-key-file=/etc/kubernetes/ssl/apiserver.key \
>   --etcd-servers=https://192.168.1.10:2379 \
>   --authorization-mode=ABAC \
>   --authorization-policy-file=/etc/kubernetes/abac.json
> ```
> `ca.crt` 在 apiserver 侧的作用是**验证客户端证书**（对应 3.6.1 认证环节）。

**2（原文编号 3）. 基于HTTP BASE或TOKEN的简单认证**

> [!note] 原文要点
> **3、基于 HTTP BASE 或 TOKEN 的简单认证**（原文仅条目名，无内容）

> [!warning] 原文编号
> 原文标题写作"**3、**"（承接上文的 1、2），本笔记按原文顺序记为第 3 条。

> [!note] 补充：两种"简单认证"机制
> | 机制 | 原理 | 形式 | 安全性 |
> |---|---|---|---|
> | **HTTP Basic Auth（HTTP BASE）** | 客户端在 HTTP 头里带 `Authorization: Basic base64(user:pass)` | `--basic-auth-file=/etc/kubernetes/basic_auth.csv`（每行 `password,username,uid,group`） | ⚠️ **Base64 不是加密**；密码明文存文件；**1.19 起移除** |
> | **Token 认证** | 客户端在 HTTP 头里带 `Authorization: Bearer <token>` | `--token-auth-file=/etc/kubernetes/token.csv`（每行 `token,username,uid,group`） | ⚠️ **静态 Token 永不失效**，泄漏即永久失守 |

> [!warning] 版本演进（重要）
> - **HTTP Basic Auth：`--basic-auth-file` 已在 Kubernetes 1.19 中移除**。
> - **静态 Token 文件（`--token-auth-file`）虽仍存在但强烈不推荐**——因为 Token 是**长期有效、无法单独吊销**的。
> - 现代认证方式：**X.509 客户端证书**、**ServiceAccount Token（Bearer，有过期时间，1.21+ 支持 projected/bound token）**、**OIDC / OpenID Connect**（对接企业 IdP）、**Webhook Token Authentication**、**Bootstrap Token**（kubeadm join 用）。
> - 现代授权一律用 **[[RBAC]]**，**ABAC 已不推荐**（见 3.6.2）。

> [!note] 补充：两种安全设置的选型
> | 场景 | 选择 |
> |---|---|
> | 生产环境 | **CA 双向数字认证**（必选）+ RBAC + 准入控制 |
> | 内网测试/学习环境 | 可用**简单认证**或直接 `--insecure-port`（**现代已不支持**） |
> | 云上托管集群 | 云厂商托管控制面，只需管好 kubeconfig 与 RBAC |

#### 2.1.4 Kubernetes版本升级

> [!note] 原文要点（必背）
> **1、需要对集群中各个 Node 逐个进行隔离，然后等待在其上运行的容器全部执行完成，再更新该 Node 上的 kubelet 和 kube-proxy 服务，将其全部 Node 更新完成后，最后更新 Master 的服务。**

> [!note] 核心考点：升级顺序（"**先 Node，后 Master**"）
> ```
> ① 逐个隔离 Node（cordon / drain）
>      ↓
> ② 等待该 Node 上运行的容器全部执行完成（优雅终止）
>      ↓
> ③ 更新该 Node 的 kubelet 与 kube-proxy
>      ↓
> ④ 恢复该 Node 到调度池（uncordon）
>      ↓
> ⑤ 重复 ①-④，直到所有 Node 更新完
>      ↓
> ⑥ 最后更新 Master 的服务（apiserver / controller-manager / scheduler / etcd）
> ```

> [!note] 深度解析：为什么是"先 Node 后 Master"？
> 这是**版本兼容性策略**决定的：**新版 apiserver 需要支持旧版 kubelet 上报的数据格式，反之则未必**。
> Kubernetes 官方的**版本偏差政策（version skew policy）**规定：**kubelet 可以比 apiserver 旧最多 3 个次版本，但不能比 apiserver 新**。
> 所以：
> - **先升 Node**：旧 apiserver + 新 kubelet → 违反"kubelet 不能比 apiserver 新" ❌
>
> ⚠️ **这里原文的做法与现代官方建议相反**！现代官方推荐顺序是：**先升控制面（Master），再升 Node**。因为新版 apiserver 向下兼容旧 kubelet（允许旧 3 个版本），而**旧 apiserver 不支持新 kubelet**。
>
> > [!warning] 原文做法与现代实践的差异（重要）
> > **原文（1.3 时代）主张"先 Node 后 Master"**；**现代 Kubernetes 官方升级流程是"先控制面，后工作节点"**（kubeadm upgrade 也是这个顺序）。
> > 原因：现代版本偏差政策明确 **kubelet 版本不得高于 apiserver**，因此**必须先升 apiserver**。
> > **这条是本章最容易"学到过时知识"的地方，务必记住。**

> [!note] 补充：现代升级操作步骤（对照理解）
> ```bash
> # 1) 升级控制面
> kubeadm upgrade plan
> kubeadm upgrade apply v1.29.0
> # 2) 逐个升级节点
> kubectl drain <node> --ignore-daemonsets --delete-emptydir-data   # 隔离
> kubeadm upgrade node                                              # 升级 kubelet 配置
> apt-get install -y kubelet=1.29.0-00 kubectl=1.29.0-00            # 升级二进制
> systemctl restart kubelet
> kubectl uncordon <node>                                           # 恢复
> ```
> **"隔离"（drain）做了两件事**：① **cordon**（标记不可调度）；② **驱逐**上面的 Pod（DaemonSet 与有本地存储的 Pod 需特殊处理）。
> **原文说的"等待在其上运行的容器全部执行完成"** 就是这里的**优雅驱逐（graceful eviction）**。

#### 2.1.5 / 2.1.6（原文缺失）

> [!warning] 原文缺失：没有 2.1.5 与 2.1.6
> 语料中 2.1 的编号从 **2.1.4 版本升级** 直接跳到 **2.1.7 集群网络配置方案**，**中间没有 2.1.5、2.1.6**。
> **本笔记不做任何推测性填补**。复习时请以原书为准核对这两节是否存在及其标题。
>
> 提示：在《Kubernetes权威指南》第 1 版的通行目录中，2.1 下可能还有"**kubectl 的安装与配置**""**集群内服务访问**"之类内容，但**语料无任何文本，此处不臆造**。

#### 2.1.7 Kubernetes集群网络配置方案

> [!note] 原文要点 1（必背）
> **1、跨主机的容器间互通是 Kubernetes 集群能正常工作的前提之一。** **Kubernetes 本身并不会对跨主机容器网络进行设置，还需要额外的工具实现。** **如 flannel、Open vSwitch、Weave 等。**

> [!warning] 原文笔误
> 原文写作 "**Open vSwtich**"，应为 **Open vSwitch**。

> [!note] 核心考点：Kubernetes 自己不管网络
> | 问题 | 答案 |
> |---|---|
> | K8s 设定了什么？ | **网络模型（要求）**：**IP-per-Pod**，所有 Pod 可直接用 IP 互通（3.7.1） |
> | K8s 实现了什么？ | ❌ **什么都没实现**——"**Kubernetes 本身并不会对跨主机容器网络进行设置**" |
> | 谁来实现？ | **第三方网络插件**：flannel / Open vSwitch / Weave / Calico 等 |
> | 通过什么接口？ | 1.3 时代是 **CNI 插件**（或更早的 kubenet）；现代统一 **CNI（Container Network Interface）** |
>
> **这个"定标准、不实现"的思路，与 CRI（运行时）、CSI（存储）完全一致**——是 Kubernetes 可扩展性的核心设计。

> [!note] 补充：常见网络方案对比（1.3 时代列举的三种 + 现代主流）
> | 方案 | 模型 | 封装方式 | 特点 |
> |---|---|---|---|
> | **Flannel** | **Overlay（覆盖网络）** | **VXLAN**（默认）/ UDP / host-gw | **最简单**，只解决"通"，**无网络策略能力**（需配合 Calico） |
> | **Open vSwitch（OVS）** | Overlay / SDN | GRE / VXLAN / STT | 功能强，可配 OpenFlow；**配置复杂** |
> | **Weave** | Overlay | 自有封装协议 | 自带加密；运维相对独立 |
> | **Calico**（现代主流） | **纯三层路由（BGP）**，可选 IPIP/VXLAN | 无封装（underlay） | **性能好 + 原生支持 NetworkPolicy** |
> | **Cilium**（现代） | 基于 **eBPF** | 可选 | 可观测性最强、性能最好；新集群常见选择 |

> [!note] 原文要点 2：flannel（覆盖网络）
> **2、flannel（覆盖网络）**
> - **① Flannel 采用覆盖网络模型来完成网络的打通**
> - **② 安装过程** ⚠️ *（仅条目名，原文无内容）*

> [!warning] 原文此处未展开
> "**② 安装过程**" 只有条目名，**无内容**（原文此处为空/未展开）。下方为结构化补充。

> [!note] 补充：Flannel 的工作原理（必背）
> ```
> ① flanneld 启动时向 etcd 申请（或读取）本节点的 Pod 子网段
>      例如 Node A 分到 172.17.0.0/24，Node B 分到 172.17.1.0/24
> ② flanneld 把子网信息写入 etcd，并监听其他节点的子网变化
> ③ 在本机创建虚拟网卡 flannel.1（VXLAN 设备）
> ④ 写一条路由：到达 172.17.1.0/24 的走 flannel.1
> ⑤ 维护一张 "目标子网 → 目标 Node IP" 的转发表（FDB）
> ⑥ 容器发包 → 走 docker0/cni0 → 查路由 → 进 flannel.1 →
>     内核 VXLAN 封装（外层 IP 头 = 两端 Node IP，UDP 8472）→
>     物理网卡发出 → 对端 flannel.1 解封装 → 交给目标 Pod
> ```
> **这正是 1.4.8 原文说的"Pod 之间是虚拟二层网络，真实流量走的是 Node IP"**。

> [!note] 补充：Flannel 的三种后端（backend）对比
> | 后端 | 原理 | 性能 | 要求 |
> |---|---|---|---|
> | **udp** | **用户态** flanneld 进程做封装（**最早的默认后端**） | **最差**（两次内核态/用户态切换） | 无特殊要求 |
> | **vxlan** | **内核** VXLAN 封装，UDP 8472 | **较好**（**现代默认**） | 内核 ≥ 3.7 |
> | **host-gw** | **纯路由**，把对端 Node 当网关，**无封装** | **最好** | **要求所有 Node 在同一个二层网络** |

> [!note] 补充：Flannel 安装要点（原文"② 安装过程"的补充）
> ```bash
> # 1) 在 etcd 里写入集群 Pod 网段配置
> etcdctl set /coreos.com/network/config \
>   '{ "Network": "172.17.0.0/16", "Backend": { "Type": "vxlan" } }'
>
> # 2) 每个 Node 上部署 flanneld（二进制或 DaemonSet）
> /usr/bin/flanneld --etcd-endpoints=http://192.168.1.10:2379 \
>                   --etcd-prefix=/coreos.com/network
>
> # 3) flanneld 生成 /run/flannel/subnet.env（含本节点子网与 MTU）
> # 4) 用该文件配置 Docker 的 --bip，或交给 CNI 插件
> source /run/flannel/subnet.env
> dockerd --bip=${FLANNEL_SUBNET} --mtu=${FLANNEL_MTU}
> ```
> **关键**：**`Network`（整个集群的 Pod CIDR）不能与物理网络、Service CIDR 冲突**；**MTU 要留出封装头开销**（VXLAN 通常减 50 字节）。

> [!warning] 版本演进
> - 1.3 时代 Flannel **依赖 etcd 存配置**（`--etcd-endpoints`）；**现代 Flannel 改为通过 Kubernetes API（kubeadm 把配置写进 `kube-flannel-cfg` ConfigMap）**，不再直接依赖 etcd。
> - 现代 Flannel 以 **DaemonSet** 部署，不再手工拷二进制。
> - **现代 Flannel 仍不支持 NetworkPolicy**，需要策略能力要选 **Calico / Cilium**。

> [!info] 建议复习原书图表：2.1.7 Flannel 覆盖网络示意图（原文此处应有示意图）
> 一句话概括：该图应画出 **两个 Node 上的 docker0/cni0 网桥，通过 flannel.1 虚拟网卡建立隧道，外层是 Node IP 的物理网络**。
> 核心结论：**Pod 看到的"扁平二层网络"是隧道伪造出来的，物理网络上跑的一直是 Node IP 之间的封装报文**。

> [!question] 自测（2.1）
> 1. Master 上要启动哪些服务？Node 上呢？**哪个服务必须最先启动？为什么？**
> 2. 原文说防火墙该怎么处理？Master 与 Node 之间主要有哪些通信？
> 3. 什么叫"双向数字认证"？哪些进程需要配证书？
> 4. HTTP BASE 认证与 TOKEN 认证各有什么致命弱点？
> 5. 原文的升级顺序是什么？**现代官方推荐的顺序又是什么？为什么反过来了？**
> 6. 为什么 Kubernetes 自己不实现网络？Flannel 属于什么网络模型？它的三种后端有什么区别？
> 7. 本章缺了哪两节？

### 2.2 Kubectl命令行工具

> [!tip] 章节定位
> [[kubectl]] 是**用户与集群交互的唯一官方客户端**。原文 2.2 只有 3 节（**2.2.1 概述**、**2.2.4 输出格式**、**2.2.5 操作实例**），**且 2.2.1 与 2.2.5 内容为空**。
> 因此**本节的实用价值几乎完全依赖结构化补充**。

> [!warning] 原文缺失 + 内容为空（本节严重不完整）
> - **2.2.2、2.2.3 在语料中不存在**（编号从 2.2.1 直接跳到 2.2.4）；
> - **2.2.1 概述** 下只有 "**1、**"，**无任何内容**（原文此处为空/未展开）；
> - **2.2.5 操作实例** 下只有 "**1、**"，**无任何内容**（原文此处为空/未展开）。
> 保留编号，不做臆造。

#### 2.2.1 kubectl概述

> [!warning] 原文为空
> 原文 2.2.1 只有 "**1、**"，**后面没有任何内容**（原文此处为空/未展开）。下方全部为结构化补充。

> [!note] 补充：kubectl 是什么
> | 维度 | 内容 |
> |---|---|
> | **是什么** | Kubernetes 的**命令行客户端**，把用户命令转成对 **[[kube-apiserver]]** 的 **REST 调用** |
> | **配置来源** | `~/.kube/config`（kubeconfig 文件），含 **cluster（apiserver 地址 + CA）**、**user（证书/token）**、**context（cluster+user+namespace 三元组）** |
> | **本质** | 它**不做任何实际工作**，只是"**组装 HTTP 请求 + 渲染响应**"。所有状态都在 etcd 里，kubectl 是无状态的 |
> | **版本偏差** | kubectl 与集群**相差 ±1 个次版本**内是官方支持的 |

```bash
kubectl version                  # 查看客户端与服务端版本
kubectl cluster-info             # 集群信息
kubectl api-resources            # 列出所有资源类型及其简写、是否 namespaced
kubectl api-versions             # 列出所有 API 组/版本
kubectl explain pod.spec.containers   # 查看字段说明（写 YAML 神器）
kubectl config current-context   # 当前上下文
kubectl config use-context dev   # 切换上下文
```

> [!note] 补充：kubectl 命令的语法结构（必须掌握）
> ```
> kubectl [command] [TYPE] [NAME] [flags]
>
> command : get / describe / create / apply / delete / edit / logs / exec / scale / ...
> TYPE    : pods(po) / services(svc) / deployments(deploy) / nodes(no) /
>           replicationcontrollers(rc) / namespaces(ns) / ...（可用简写）
> NAME    : 资源名；省略表示"全部"
> flags   : -n <ns> / -o <format> / -l <selector> / --all-namespaces(-A) / ...
> ```
> **重点**：**`-n` 指定命名空间，`-A` 表示所有命名空间，`-l` 用 Label 过滤，`-o` 指定输出格式**。

> [!note] 补充：命令风格 —— 命令式 vs 声明式（重要）
> | 风格 | 命令 | 特点 |
> |---|---|---|
> | **命令式（imperative）** | `kubectl run`、`kubectl create`、`kubectl scale`、`kubectl expose` | 直接下指令；**不适合版本管理** |
> | **声明式（declarative）** | `kubectl apply -f x.yaml` | **推荐**；幂等；配合 Git 做 GitOps；靠 Annotation `last-applied-configuration` 做三方合并 |
> | **编辑式** | `kubectl edit deploy/nginx` | 直接改 etcd 中的对象，**不留痕迹**（生产慎用） |

#### 2.2.2 / 2.2.3（原文缺失）

> [!warning] 原文缺失：没有 2.2.2 与 2.2.3
> 语料中 2.2 的编号从 **2.2.1 概述** 直接跳到 **2.2.4 kubectl输出格式**，**中间没有 2.2.2、2.2.3**。
> **本笔记不做推测性填补**。复习时请以原书为准核对（通行目录中这两节常为"**kubectl 子命令详解**"与"**kubectl 参数列表**"之类，但**语料无文本，不臆造**）。

#### 2.2.4 kubectl输出格式

> [!note] 原文要点（本节唯一有文字的一句）
> **1、kubectl 命令用多种格式对结果进行显示，输出格式通过 `-o` 参数指定：**（原文列举项未展开）

> [!warning] 原文此处未展开
> 原文"**输出格式通过 `-o` 参数指定：**"之后**没有任何内容**（原文此处为空/未展开），**没有列出具体有哪些格式**。下方为结构化补充。

> [!note] 补充：`-o` 输出格式速查表（高频，建议做卡片）
> | 格式 | 命令 | 输出内容 | 适用场景 |
> |---|---|---|---|
> | **默认**（无 `-o`） | `kubectl get pods` | 人类可读的精简表格 | 日常查看 |
> | **`wide`** | `-o wide` | 默认列 + **Pod IP + 所在 Node + 镜像** | **排查问题最常用** |
> | **`json`** | `-o json` | 完整 JSON | 给程序消费、jq 处理 |
> | **`yaml`** | `-o yaml` | 完整 YAML | **导出配置、看完整字段最常用** |
> | **`name`** | `-o name` | 只输出资源名 `pod/nginx` | **配合 `xargs` 批量操作** |
> | **`jsonpath`** | `-o jsonpath='{.items[*].metadata.name}'` | 按 JSONPath 提取字段 | **精准取值、写脚本** |
> | **`custom-columns`** | `-o custom-columns=NAME:.metadata.name,IP:.status.podIP` | 自定义列 | 定制表格 |
> | **`go-template`** | `-o go-template='{{range .items}}{{.metadata.name}}{{"\n"}}{{end}}'` | Go 模板 | 复杂格式化 |
> | **`template`**（jsonpath 的模板版） | `-o template=...` | 同上 | 见下 |

```bash
# 1) wide：看 Pod IP 和所在节点
kubectl get pods -o wide

# 2) yaml：导出完整配置（去掉 status 等系统字段后可复用）
kubectl get deploy nginx -o yaml > nginx.yaml

# 3) name：批量删除
kubectl get pods -o name | xargs kubectl delete

# 4) jsonpath：取出所有 Pod 的 IP
kubectl get pods -o jsonpath='{.items[*].status.podIP}'

# 5) jsonpath 取指定字段并换行
kubectl get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.podIP}{"\n"}{end}'

# 6) custom-columns：自定义表格
kubectl get pods -o custom-columns=NAME:.metadata.name,NODE:.spec.nodeName,IP:.status.podIP

# 7) go-template
kubectl get pods -o go-template='{{range .items}}{{.metadata.name}}{{"\n"}}{{end}}'

# 8) 排序（sort-by 配合 jsonpath）
kubectl get pods --sort-by=.metadata.creationTimestamp
```

> [!note] 补充：其他常用输出相关参数
> | 参数 | 作用 |
> |---|---|
> | `--show-labels` | 显示对象的所有 Label |
> | `-L <label-key>` | **把某个 Label 的值作为一列显示**（如 `-L app,env`） |
> | `-l` / `--selector` | 按 Label 过滤（如 `-l app=nginx`） |
> | `--field-selector` | 按字段过滤（如 `--field-selector status.phase=Running`） |
> | `-w` / `--watch` | **持续监听变化**（观察滚动升级过程很好用） |
> | `--no-headers` | 不输出表头（脚本用） |
> | `-A` / `--all-namespaces` | 所有命名空间 |
> | `-v=<level>` | 日志详细程度（**排错神器**：`-v=8` 能看到发出的 HTTP 请求） |
> | `--v=<n>` | 同上 |

> [!note] 补充：kubectl 常用命令速查表（原文 2.2.5 为空，此处一并给出）
> | 类别 | 命令 | 说明 |
> |---|---|---|
> | **查看** | `kubectl get <type> [name]` | 列表 |
> | | `kubectl describe <type> <name>` | **详情 + Events**（排障首选） |
> | | `kubectl get <type> -o yaml` | 完整配置 |
> | **创建/更新** | `kubectl apply -f x.yaml` | **声明式，推荐** |
> | | `kubectl create -f x.yaml` | 命令式，已存在则报错 |
> | | `kubectl run nginx --image=nginx` | 快速起 Pod |
> | **删除** | `kubectl delete -f x.yaml` | 按文件删 |
> | | `kubectl delete pod <name> --force --grace-period=0` | 强制删（慎用） |
> | **修改** | `kubectl edit <type> <name>` | 在线改 |
> | | `kubectl patch <type> <name> -p '{"spec":{"replicas":5}}'` | 打补丁 |
> | | `kubectl scale deploy nginx --replicas=5` | 扩缩容 |
> | | `kubectl set image deploy/nginx nginx=nginx:1.16` | 更新镜像 |
> | **发布** | `kubectl rollout status/history/undo/pause/resume deploy/nginx` | 发布管理 |
> | **调试** | `kubectl logs <pod> [-c <container>] [-f] [-p]` | 日志（`-p` 看上一次崩溃的） |
> | | `kubectl exec -it <pod> -- /bin/sh` | 进容器 |
> | | `kubectl port-forward pod/<pod> 8080:80` | 本地端口转发 |
> | | `kubectl proxy` | **启动本地代理，直接访问 apiserver 的 REST**（见 3.1.1） |
> | | `kubectl top node/pod` | 资源占用（需 metrics-server） |
> | | `kubectl get events --sort-by=.metadata.creationTimestamp` | 看事件 |
> | **节点** | `kubectl cordon/drain/uncordon <node>` | 隔离/驱逐/恢复 |
> | | `kubectl taint nodes <node> key=value:NoSchedule` | 打污点 |
> | **自动补全** | `source <(kubectl completion bash)` | 强烈建议开启 |

#### 2.2.5 kubectl操作实例

> [!warning] 原文为空
> 原文 2.2.5 只有 "**1、**"，**后面没有任何内容**（原文此处为空/未展开）。
> **本笔记不臆造原文内容**；下方给出一个**端到端的完整操作实例**作为结构化补充，便于复习时对照演练。

> [!note] 补充：端到端操作实例（从 0 到可访问）
> ```bash
> # ===== 场景：部署一个 3 副本的 Nginx，并通过 NodePort 对外暴露 =====
>
> # 1) 创建 Deployment（3 副本）
> kubectl create deployment nginx --image=nginx:1.14 --replicas=3
>
> # 2) 查看滚动发布进度（1.4.6 原文强调的能力）
> kubectl rollout status deployment/nginx
>
> # 3) 查看 Pod 分布在哪些节点、Pod IP 是多少
> kubectl get pods -o wide -l app=nginx
>
> # 4) 创建 Service 并以 NodePort 暴露（1.4.8 第 ④ 条）
> kubectl expose deployment nginx --port=80 --target-port=80 --type=NodePort
>
> # 5) 查看 Service 的 ClusterIP 与 NodePort
> kubectl get svc nginx -o wide
> #    NAME    TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE   SELECTOR
> #    nginx   NodePort   10.254.12.34    <none>        80:31234/TCP   10s   app=nginx
>
> # 6) 验证 Endpoints（后端 Pod 的 ip:port 列表，见 3.2.5）
> kubectl get endpoints nginx
>
> # 7) 集群内访问（用 ClusterIP + Port）
> curl http://10.254.12.34:80
>
> # 8) 集群外访问（用任一 Node IP + NodePort，原文 1.4.8 第 ④ 条）
> curl http://<NodeIP>:31234
>
> # 9) 扩容到 5 副本
> kubectl scale deployment/nginx --replicas=5
>
> # 10) 滚动升级镜像
> kubectl set image deployment/nginx nginx=nginx:1.16
> kubectl rollout status deployment/nginx      # 观察进度
>
> # 11) 升级有问题，回滚
> kubectl rollout undo deployment/nginx
>
> # 12) 出问题时排障
> kubectl describe pod nginx-xxxxx             # 看 Events
> kubectl logs nginx-xxxxx                     # 看日志
> kubectl get events --sort-by=.metadata.creationTimestamp
>
> # 13) 清理
> kubectl delete service nginx
> kubectl delete deployment nginx
> ```

> [!note] 补充：用 kubectl proxy 直接窥探 API（衔接 3.1.1）
> ```bash
> kubectl proxy --port=8080        # 在本地开一个到 apiserver 的代理
> # 然后就能用浏览器/curl 直接访问 REST API，无需认证：
> curl http://localhost:8080/api/v1/namespaces/default/pods
> curl http://localhost:8080/api/v1/namespaces/default/services
> curl http://localhost:8080/version
> ```
> 这正是 3.1.1 原文第 6 条说的"**在 Master 或其他任何节点上通过运行 `kubectl proxy` 进程启动一个内部代理**"。

> [!question] 自测（2.2）
> 1. kubectl 的本质是什么？它自己存状态吗？
> 2. `-o` 有哪些常用取值？`wide` / `yaml` / `name` / `jsonpath` / `custom-columns` 各自适合什么场景？
> 3. 想"取所有 Pod 的 IP"该用什么命令？想"批量删除所有 Pod"呢？
> 4. `-n`、`-A`、`-l`、`-w` 分别做什么？
> 5. 命令式 vs 声明式：为什么推荐 `kubectl apply`？
> 6. 本章 2.2 缺了哪两节？哪两节内容为空？

---

## 第 3 章 Kubernetes核心原理

> [!abstract] 本章主线（全文最重的一章，语料 9178 字，占三章总量约 2/3）
> 七个组件/主题，按"**控制面 → 节点面 → 安全 → 网络**"排布：
> - **3.1 [[kube-apiserver]]**：集群的**数据总线与数据中心**，一切通信都绕经它。
> - **3.2 [[Controller Manager]]**：集群的**控制中枢**，内含 RC / Node / ResourceQuota / Namespace / Service+Endpoint 五个控制器。
> - **3.3 [[Scheduler]]**：**承上启下**——承接 Controller Manager 造出的新 Pod，交给 kubelet。
> - **3.4 [[kubelet]]**：节点上的**执行者**，管节点注册、Pod 增删改、健康检查、[[cAdvisor]] 监控。
> - **3.5 [[kube-proxy]]**：把 [[Service]] 的抽象**落地成 iptables 规则**。
> - **3.6 集群安全机制**：**认证 → 授权 → 准入控制**三道门 + Service Account + Secret。
> - **3.7 网络原理**：**IP-per-Pod** 模型 + Docker 网络基础（网络命名空间、Veth）。

> [!tip] 复习建议（本章要分四块啃）
> 1. **3.1–3.3 控制面**：核心是记住"**只有 apiserver 连 etcd**"，其余组件都通过 **watch** 机制从 apiserver 拉数据；
> 2. **3.4–3.5 节点面**：kubelet 是"**Pod 清单 → 容器**"的翻译器；kube-proxy 是"**Service → iptables**"的翻译器；
> 3. **3.6 安全**：**三道门的顺序与作用**必须能默画；
> 4. **3.7 网络**：**IP-per-Pod + Veth + 网桥** 这条链路要能讲清楚。

### 3.1 Kubernetes API Server原理分析

> [!note] 原文要点（本节总纲，必背）
> **1、Kubernetes API Server 核心功能是提供了 Kubernetes 各类资源对象的增、删、改、查以及 watch 等 HTTP Rest 接口**，**成为集群内各个功能模块之间数据交互和通信的中心枢纽**，**是整个系统的数据总线和数据中心**。
> **它有以下特性：**（原文列举项未展开）

> [!warning] 原文此处未展开
> 原文"**它有以下特性：**"之后**没有任何内容**（原文此处为空/未展开），**没有列出特性清单**。下方为结构化补充。

> [!note] 补充：API Server 的"数据总线 + 数据中心"到底是什么意思
> | 说法 | 含义 |
> |---|---|
> | **数据总线** | 所有组件之间的**信息流都经过它**——**没有组件 A 直接调组件 B 的情况** |
> | **数据中心** | 所有数据的**唯一权威来源**（etcd）由它代理读写，它提供统一的**视图与校验** |
> | **中心枢纽** | 任何组件要"知道"任何事，都只能通过 **list/watch** 它 |
>
> ```
>                      ┌──────────────────────────┐
>   kubectl ──────────▶│                          │
>   kubelet ─────────▶ │      kube-apiserver      │◀──▶ etcd（唯一持久化）
>   kube-proxy ──────▶ │   （REST + watch 接口）   │
>   controller-mgr ──▶ │                          │
>   scheduler ───────▶ │                          │
>                      └──────────────────────────┘
>                    谁都不直连 etcd，谁都不互相直连
> ```

> [!note] 补充：API Server 的七大特性（原文"它有以下特性"的补充）
> | # | 特性 | 说明 |
> |---|---|---|
> | 1 | **统一的 REST 资源模型** | 所有资源都是 `/apis/<group>/<version>/namespaces/<ns>/<resource>[/<name>]` 形式的 REST 资源 |
> | 2 | **声明式 API（期望状态）** | 用户提交的是 spec（期望），不是命令；系统负责调谐 |
> | 3 | **watch / list 机制** | 组件通过**长连接 watch** 实时感知变化，而非轮询（**这是 Kubernetes 高并发的关键**） |
> | 4 | **认证 + 授权 + 准入 三段式** | 见 3.6 |
> | 5 | **对象校验与默认值填充** | 校验字段合法性；admission 插件补默认值（如默认 namespace、默认 SA） |
> | 6 | **乐观并发控制（resourceVersion）** | 每个对象有 `resourceVersion`，更新时带版本号，**冲突返回 409 Conflict** |
> | 7 | **无状态、可水平扩展** | apiserver 自身无状态（状态全在 etcd），可以起多副本 + LB |

> [!note] 补充：API Server 的完整请求处理链路（核心，必会画）
> ```
> ① 客户端发起 HTTPS 请求
>   ↓
> ② 【认证 Authentication】—— 你是谁？（3.6.1）
>      失败 → 401 Unauthorized
>   ↓
> ③ 【授权 Authorization】—— 你能不能做这件事？（3.6.2）
>      失败 → 403 Forbidden
>   ↓
> ④ 【准入控制 Admission Control】—— 做得对不对/要不要改写？（3.6.3）
>      分 Mutating（改写请求）→ 对象校验 → Validating（校验）
>      失败 → 拒绝
>   ↓
> ⑤ 对象校验 + 默认值填充
>   ↓
> ⑥ 写入 etcd（只有这一步才持久化）
>   ↓
> ⑦ 触发 watch 事件，通知所有 watcher（kubelet / scheduler / controller 等）
> ```
> **注意顺序**：**认证 → 授权 → 准入**。这是 3.6 的总纲，也是面试高频题。

#### 3.1.1 Kubernetes API Server概述

> [!note] 原文要点 1（必背，含端口与参数）
> **1、Kubernetes API Server 通过一个名为 kube-apiserver 的进程提供服务，该进程运行在 Master 节点上。**
> **在默认情况下，kube-apiserver 进程在本机的 8080 端口（对应参数 `--insecure-port`）提供 REST 服务。**
> **我们可以同时启动 HTTPS 安全端口（`--secure-port=6443`）来启动安全机制，加强 REST API 访问的安全性。**

> [!warning] 版本演进：`--insecure-port` 已废弃
> - 原文（1.3）：**默认 8080 提供无认证的 REST 服务**，6443 是"**可以**同时启动"的**可选**安全端口。这意味着**任何人能连到 Master 的 8080 就能操控整个集群**——这是 1.3 时代的重大安全隐患。
> - **现代（1.20+）**：**`--insecure-port` 已被废弃并强制为 0（禁用），1.24 起彻底移除**。现在**只有 6443 安全端口**，且必须认证。

| 端口 | 参数 | 1.3 时代 | 现代 |
|---|---|---|---|
| **8080** | `--insecure-port` | **默认开启**，无认证 | ❌ **已移除** |
| **6443** | `--secure-port` | 可选，需配证书 | ✅ **唯一端口，默认开启** |

> [!note] 原文要点 2
> **2、可通过 kubectl 来与 Kubernetes API Server 交互，它们之间的接口是 REST 调用。也可用 curl 测试。**

> [!note] 补充：为什么"kubectl 与 apiserver 之间是 REST 调用"这件事很重要
> 因为这意味着：**kubectl 没有任何特权**。你能用 kubectl 做的事，**用 curl 也能做**（只要认证通过）。
> 反之：**kubectl 做不了的事，用 curl 也做不了**。所以：
> - 调试 API 时可以用 **`kubectl proxy`** 起一个本地免认证的代理，然后 curl；
> - 也可以用 **`kubectl -v=8 get pods`** 直接看到 kubectl 发出的每一条 HTTP 请求。

> [!note] 原文要点 3、4、5（仅条目名 — 但结合上下文可还原命令）
> **3、返回版本信息**
> **4、支持的资源对象种类查看**
> **5、运行下面的 curl 命令，分别返回 Pod 列表、Service 列表、RC 列表**

> [!warning] 原文此处未展开
> 原文 3、4、5 三条**只有条目名，没有给出具体 curl 命令**（原文此处为空/未展开；注意第 5 条写的是"**运行下面的 curl 命令**"，说明**原书此处应有代码块，但语料中缺失**）。
> **本笔记不伪造原书命令**，下方给出**等价功能的通用命令**作为补充。

> [!note] 补充：三条 curl 的等价命令
> ```bash
> # 3) 返回版本信息
> curl http://127.0.0.1:8080/version
> # 返回形如：{"major":"1","minor":"3","gitVersion":"v1.3.0",...}
>
> # 4) 查看支持的资源对象种类
> curl http://127.0.0.1:8080/api/v1          # 核心组 v1 的资源列表
> curl http://127.0.0.1:8080/apis           # 所有 API 组
> # 等价于 kubectl api-resources / kubectl api-versions
>
> # 5) 分别返回 Pod / Service / RC 列表
> curl http://127.0.0.1:8080/api/v1/namespaces/default/pods
> curl http://127.0.0.1:8080/api/v1/namespaces/default/services
> curl http://127.0.0.1:8080/api/v1/namespaces/default/replicationcontrollers
> ```
> **规律**：**核心资源路径前缀是 `/api/v1`**；**带 API 组的资源是 `/apis/<group>/<version>`**（如 Deployment 是 `/apis/apps/v1/namespaces/default/deployments`）。**这是 1.3 时代与现代一致的设计。**

> [!note] 原文要点 6
> **6、如果只想暴露部分 REST 服务，则可在 Master 或其他任何节点上通过运行 `kubectl proxy` 进程启动一个内部代理来实现。**

> [!note] 补充：`kubectl proxy` 的作用与用途
> | 项目 | 说明 |
> |---|---|
> | **做了什么** | 在本地开一个 HTTP 服务（默认 127.0.0.1:8001），**用你 kubeconfig 里的凭证**去代理 apiserver |
> | **好处** | ① **不用手工拼认证头**；② **只监听本地**，不暴露到网络；③ 可加 `--accept-paths` **限制只暴露部分 API** |
> | **典型用法** | `kubectl proxy --port=8080` 然后 `curl http://localhost:8080/api/v1/pods` |
> | **原文强调的"只暴露部分 REST 服务"** | 用 `--accept-paths='^/api/v1/namespaces/default/pods'` 之类的正则做**路径白名单** |

> [!note] 原文要点 7
> **7、白名单**（原文仅条目名，无内容）

> [!warning] 原文此处未展开
> 原文"**7、白名单**"**只有条目名，无内容**（原文此处为空/未展开）。

> [!note] 补充："白名单"在 API Server 语境下通常指两层
> | 层面 | 参数 / 机制 | 作用 |
> |---|---|---|
> | **IP 白名单** | 早期的 `--insecure-allow-any-token`、`--public-address-override`，或**在 LB / 防火墙层**限制能访问 6443 的来源 | 限制"谁能连进来" |
> | **API 路径白名单** | `kubectl proxy --accept-paths=<regex>`（对应要点 6） | 限制"能访问哪些 API" |
> | **现代对应物** | 主要靠 **RBAC 授权**（3.6.2）+ **NetworkPolicy** + **API Priority and Fairness（APF）限流** | 更精细 |

> [!info] 建议复习原书图表：3.1.1 API Server 结构图（原文此处应有示意图）
> 一句话概括：该图应是 **API Server 的内部结构（API 层 → 认证/授权/准入 → registry 层 → etcd）**。
> 核心结论：**apiserver 是分层架构，所有请求要走完"认证 → 授权 → 准入"三层才能碰到 etcd**——这正是 3.6 三节内容的物理位置。

#### 3.1.2 独特的Kubernetes Proxy API接口

> [!note] 原文要点 1（必背）
> **1、这类接口的作用是代理 REST 请求，即 Kubernetes API Server 把收到的 REST 请求转发到某个 Node 上的 kublelet 守护进程的 REST 端口上，由该 kubelet 进程负责响应。**

> [!warning] 原文笔误
> 原文"**kublelet**" 应为 **kubelet**（本段出现，见笔误总表）。

> [!note] 深度解析：为什么需要 Proxy API（这是本节最反直觉的一点）
> 回顾 3.1.3 的原则：**"数据都经 apiserver 存 etcd"**。但有些数据**天然不在 etcd 里**，比如：
> - **容器的实时日志**（在 Node 的 `/var/log/containers/` 下）
> - **容器的实时状态、metrics**（在 kubelet 内存里）
> - **在容器里执行命令（exec）、端口转发（port-forward）**
>
> 这些数据**不可能也不应该写进 etcd**。于是 Kubernetes 设计了一个"**反向代理后门**"：**apiserver 收到特定格式的请求后，自己作为客户端去连目标 Node 的 kubelet（10250 端口），把结果原样返回**。
>
> ```
> kubectl logs <pod>
>      │
>      ▼
> apiserver: GET /api/v1/namespaces/default/pods/<pod>/log
>      │  【apiserver 主动发起，方向：Master → Node】
>      ▼
> kubelet(10250) 上的 /containerLogs/... 接口
>      │
>      ▼
> 读容器日志文件 → 原样返回
> ```
> **这是全书中少数几个"Master 主动连 Node"的场景**（其余都是 Node 主动连 Master），**因此必须单独权限控制**。

> [!note] 补充：Proxy API 的常见接口清单
> | 接口 | 作用 | 对应 kubectl 命令 |
> |---|---|---|
> | `.../pods/<name>/log` | 取容器日志 | `kubectl logs` |
> | `.../pods/<name>/exec` | 在容器里执行命令 | `kubectl exec` |
> | `.../pods/<name>/portforward` | 端口转发 | `kubectl port-forward` |
> | `.../pods/<name>/attach` | 附加到容器 | `kubectl attach` |
> | `.../nodes/<name>/proxy/metrics` | 取节点指标 | — |
> | `.../nodes/<name>/proxy/metrics/cadvisor` | **取 [[cAdvisor]] 指标** | — |
> | `.../services/<name>:<port>/proxy/...` | **访问 Service / Pod**（见要点 4） | `kubectl proxy` |

> [!note] 原文要点 2（含一条极重要的说明）
> **2、** ⚠️ *（原文此处为空，无内容）*
> **这里获取的 Pod 信息来自 Node 而非 etcd 数据库，所以两者可能在某些时间上有些偏差。**

> [!warning] 原文此处为空
> 原文 "**2、**" 后面**没有内容**（原文此处为空/未展开），**直接接了下面这句说明**。保留原样。

> [!note] 核心考点（原文明确写出的结论，必背）
> **这里获取的 Pod 信息来自 Node 而非 etcd 数据库，所以两者可能在某些时间上有些偏差。**
>
> **解释**：
> | 数据通路 | 来源 | 特点 |
> |---|---|---|
> | **常规 API**（`GET /api/v1/pods`） | **etcd**（经 apiserver 缓存） | 权威、但**有延迟**（kubelet 上报 → apiserver → etcd 需要时间） |
> | **Proxy API**（转发到 kubelet） | **Node 上的 kubelet**（kubelet 内存 / 节点本地） | **实时**、但**可能与 etcd 不一致**（原文说的"偏差"） |
>
> **为什么会偏差**：kubelet 的状态上报是**周期性的**（3.1.3），不是实时的。所以在"状态已变但还没上报"的窗口内，**etcd 里是旧值，Node 上是新值**。
> **实践意义**：排查"Pod 明明已经挂了，但 `kubectl get pod` 还显示 Running"这类问题时，要意识到**存在这个时间窗**。

> [!note] 原文要点 3
> **3、如果 kubelet 进程在启动时包含 `--enable-debugging-handlers=true` 参数，那么 Kubernetes Proxy API 还会增加下面接口**（原文列举项未展开）

> [!warning] 原文此处未展开
> 原文"**还会增加下面接口**"之后**没有列出接口**（原文此处为空/未展开）。

> [!note] 补充：`--enable-debugging-handlers` 的作用
> | 项目 | 说明 |
> |---|---|
> | **作用** | 开启 kubelet 上的**调试类 HTTP 端点**（`/run/`、`/exec/`、`/attach/`、`/portForward/`、`/containerLogs/`、`/metrics`、`/debug/pprof` 等） |
> | **默认值** | 1.3 时代默认 **true**；**现代版本默认仍为 true，但已重构为 `/exec` `/run` 等标准化端点** |
> | **风险** | ⚠️ 开启后，任何能访问 kubelet 10250 端口的人**都能在容器里执行任意命令**，等于**拿到该节点上所有容器的控制权**。这是**著名的 kubelet 未授权访问漏洞**的根源 |
> | **现代防护** | kubelet 默认启用 **认证（`--anonymous-auth=false`）+ RBAC 授权**；禁止把 10250 暴露到公网 |
>
> **一句话**：**kubelet 的 10250 端口 ≈ 该节点的 root shell，必须严格保护。**

> [!note] 原文要点 4：Pod 的 Proxy 接口
> **4、Pod 的 Proxy 接口**
> **它作用是在集群之外访问某个 Pod 容器的服务时，可用 Proxy API 实现**，**这种场景多用于管理，比如逐一排查 Service 的 Pod 副本，检查哪些 Pod 的服务存在问题。**

> [!note] 深度解析：为什么"逐一排查 Pod 副本"需要 Proxy API
> **Service 的负载均衡会把请求分散到不同副本**——如果你想测**第 3 个副本**是不是有问题，**通过 Service 访问是做不到的**（你不知道请求落到哪个副本）。
> 而 Proxy API 允许**直接指定某个 Pod** 访问：
> ```bash
> # 启动本地代理
> kubectl proxy --port=8080
>
> # 直接访问某个具体 Pod 的 80 端口（绕过 Service 的负载均衡）
> curl http://localhost:8080/api/v1/namespaces/default/pods/nginx-abc-123:80/proxy/
>
> # 也可以访问 Service（走负载均衡）
> curl http://localhost:8080/api/v1/namespaces/default/services/nginx:80/proxy/
> ```
> **用途**：**定位"某个副本坏了"这种疑难杂症**——逐个 Pod 直连测试，找出出问题的那一个。

> [!note] 补充：`kubectl proxy` 与 **Proxy API** 的概念区分（易混）
> | 名称 | 是什么 | 位置 |
> |---|---|---|
> | **`kubectl proxy`** | **客户端工具**，在本机开一个转发到 apiserver 的本地代理（3.1.1 要点 6） | 你的机器上 |
> | **Kubernetes Proxy API** | **apiserver 上的一类接口**，由 apiserver 把请求转发到 **Node 上的 kubelet / Pod / Service**（本节） | Master 上 |
> 二者**名字像但不是一回事**：前者是"**让你方便访问 apiserver**"，后者是"**让 apiserver 替你访问 Node**"。

#### 3.1.3 集群功能模块之间的通信

> [!note] 原文要点 1（本节总纲，必背）
> **1、Kubernetes API Server 作为集群的核心，负责各个模块间通信。** **集群内的各个功能模块通过 API Server 将信息存入 etcd**，**当需要获取和操作这些数据，则通过 API Server 提供的 REST 来实现，从而实现各个模块之间信息交互。**

> [!note] 核心结论（全书最重要的一条架构原则）
> **任何两个 Kubernetes 组件之间都不直接通信，全部通过 API Server 中转。**
> **任何组件都不直接读写 etcd，只有 API Server 读写 etcd。**

> [!note] 原文要点 2：kubelet ↔ API Server
> **2、常见场景是 kubelet 进程与 API Server 交互。** **每个 Node 节点上的 kubelet 每隔一个时间周期，就会调用一次 API Server 的 REST 接口报告自身状态**，**API Server 接收到后将节点状态更新到 etcd。** **此外，kubelet 通过 API Server 的 watch 接口监听 Pod 信息。**

| 方向 | 内容 | 机制 |
|---|---|---|
| **kubelet → apiserver** | **上报节点自身状态**（周期性） | 定时 POST/PATCH Node 对象的 status |
| **apiserver → etcd** | 把节点状态写入 etcd | 唯一写者 |
| **kubelet ← apiserver** | **监听 Pod 信息** | **watch（长连接）**，不是轮询 |

> [!note] 补充：为什么用 watch 而不是轮询
> | 方式 | 特点 |
> |---|---|
> | **轮询（polling）** | 每隔 N 秒问一次"有没有变化" → **N 小则压力大，N 大则延迟高** |
> | **watch（长连接）** | 建立一次 HTTP 连接，服务端**有变化就推** → **零延迟 + 无空轮询开销** |
>
> **watch 的实现**：HTTP 长连接 + `Transfer-Encoding: chunked`，配合 **`resourceVersion`** 做断点续传（断线后带上上次的 resourceVersion 重新 watch，不会漏事件）。
> **这也是 apiserver 能做"事件驱动"架构的基础**。

> [!note] 原文要点 3：controller-manager ↔ API Server
> **3、另一个场景是 kube-controller-manager 进程与 API Server 的交互。** **Kube-controller-manager 中的 Node Controller 模块通过 API Server 提供的 watch 接口，实时监控 Node 信息，并做相应处理。**

> [!note] 补充：Controller 与 apiserver 交互的通用模式（"调谐循环"）
> ```
> ① List：启动时全量拉取一次资源列表，建立本地缓存
> ② Watch：之后持续监听变化事件（Added / Modified / Deleted）
> ③ 事件进入 workqueue（限速 + 去重）
> ④ worker 取出事件 → 读期望状态(spec) 与 实际状态 → 计算差异
> ⑤ 通过 apiserver 执行修正动作（创建/删除/更新资源）
> ⑥ 回到 ②
> ```
> **关键**：**controller-manager 不连 etcd**，它只跟 apiserver 说话。

> [!note] 原文要点 4：scheduler ↔ API Server
> **4、还有一个比较重要的交互场景是 kube-scheduler 与 API Server 的交互。** **当 Scheduler 通过 API Server 的 watch 接口监听到新建 Pod 副本的信息后，它会检索所有符合该 Pod 要求的 Node 列表，开始执行 Pod 调度逻辑，调度成功后将 Pod 绑定到目标节点上。**

> [!note] 核心考点：Scheduler 的三个动作
> ```
> ① watch 到"新建的、spec.nodeName 为空的 Pod"   ← 这就是"待调度 Pod"
> ② 检索所有 Node，筛出符合要求的候选节点列表     ← 预选（3.3）
> ③ 打分选出最优节点，把 Pod 的 spec.nodeName 设为它 → 通过 apiserver 写回  ← "绑定"（3.3）
> ```
> **重要**：**Scheduler 不创建 Pod，也不通知 kubelet**。它**只是给 Pod 打了个标记（`spec.nodeName`）**。
> 之后是**目标 Node 的 kubelet watch 到"有个 Pod 的 nodeName 指向我"**，**由 kubelet 自己去创建容器**（3.4.2 要点 3）。
>
> **这就是"松耦合"的好处**：scheduler 挂了，已调度的 Pod 不受影响；kubelet 挂了，scheduler 照常工作。

> [!note] 补充：Pod 创建全链路（必背，串起 3.1–3.4）
> ```mermaid
> sequenceDiagram
>     participant U as 用户/kubectl
>     participant A as kube-apiserver
>     participant E as etcd
>     participant CM as controller-manager
>     participant S as scheduler
>     participant K as kubelet(Node)
>     participant R as 容器运行时
>
>     U->>A: ① kubectl apply -f deploy.yaml
>     A->>A: ② 认证 → 授权 → 准入控制
>     A->>E: ③ 写入 Deployment 对象
>     A-->>CM: ④ watch 到新 Deployment
>     CM->>A: ⑤ 创建 ReplicaSet
>     A->>E: ⑥ 写入 ReplicaSet
>     A-->>CM: ⑦ watch 到新 ReplicaSet
>     CM->>A: ⑧ 按 replicas 创建 N 个 Pod（nodeName 为空）
>     A->>E: ⑨ 写入 Pod（Pending）
>     A-->>S: ⑩ watch 到未绑定 Pod
>     S->>S: ⑪ 预选 + 优选，选出 Node
>     S->>A: ⑫ 绑定：写 Pod.spec.nodeName
>     A->>E: ⑬ 更新 Pod
>     A-->>K: ⑭ kubelet watch 到绑定到本节点的 Pod
>     K->>R: ⑮ 调 CRI 创建 Pause 容器 + 业务容器
>     K->>A: ⑯ 上报 Pod 状态 Running
>     A->>E: ⑰ 写入状态
> ```
> **一句话总结**：**每个组件只做自己那一小步，组件之间通过"写 etcd + watch"串联，谁也不认识谁。**

> [!info] 建议复习原书图表：3.1.3 集群功能模块通信图（原文此处应有示意图）
> 一句话概括：该图应画出 **apiserver 位于中心，etcd 在其后，kubelet / controller-manager / scheduler / kube-proxy 环绕其外并通过箭头与之相连**。
> 核心结论：**所有箭头都指向/来自 apiserver，没有横向箭头**；**到 etcd 的箭头只有一条，来自 apiserver**。

> [!question] 自测（3.1）
> 1. 为什么 API Server 被称为"数据总线和数据中心"？
> 2. 1.3 时代的 8080 与 6443 端口各是什么？现代有什么变化？
> 3. Proxy API 与普通 REST API 的数据来源有什么不同？为什么"可能有偏差"？
> 4. 为什么需要 Proxy API（它解决了什么"数据不在 etcd"的问题）？
> 5. `kubectl proxy` 与 Kubernetes Proxy API 是同一个东西吗？
> 6. kubelet / controller-manager / scheduler 分别与 apiserver 交互时用了什么机制（定时上报 vs watch）？
> 7. Scheduler 调度成功后做了什么？它是直接通知 kubelet 吗？

### 3.2 Controller Manager原理分析

> [!note] 原文要点 1（本节总纲，必背）
> **1、它是集群内部的控制管理中心，负责集群内的 Node、Pod 副本、服务端点、命名空间、服务账号、资源定额等的管理。** **当某个 node 以外宕机时，Controller Manager 会及时发现此故障并执行自动化修复流程，确保集群始终处于预期的工作状态。**

> [!warning] 原文笔误
> 原文"**当某个 node 以外宕机时**" —— "**以外**"应为"**意外**"。

| 原文列举的管理对象 | 对应控制器（本章 3.2.x） |
|---|---|
| **Node** | **Node Controller**（3.2.2） |
| **Pod 副本** | **Replication Controller**（3.2.1） |
| **服务端点** | **Endpoint Controller**（3.2.5） |
| **命名空间** | **Namespace Controller**（3.2.4） |
| **服务账号** | **Service Account Controller**（3.6.4，本章未单列小节） |
| **资源定额** | **ResourceQuota Controller**（3.2.3） |

> [!note] 原文要点 2
> **2、** ⚠️ *（原文此处为空，无内容）*

> [!warning] 原文此处为空
> 原文 "**2、**" 后面**没有任何内容**（原文此处为空/未展开）。保留原样。

> [!note] 原文要点 3（本节最核心的一段，必背）
> **3、每个 Controller 都会不断修正系统的工作状态，它们通过 API Server 提供的接口实时状态监控整个集群里的每个资源对象的当前状态。** **当发生各种故障导致系统状态发生变化时，会尝试将系统状态从现有状态修正到期望状态。**

> [!abstract] 控制器模式（Controller Pattern）—— Kubernetes 的"第一性原理"
> ```
> for {
>     期望状态 := 从 apiserver 读 spec      （用户声明，如 replicas: 3）
>     实际状态 := 从 apiserver 读 status / 实际存在的对象
>     if 实际 != 期望 {
>         执行动作(使其趋向期望)    ← 创建/删除/更新资源（经 apiserver）
>     }
>     sleep / 等待下一个 watch 事件
> }
> ```
> **三个关键性质**：
> 1. **声明式**：用户说"要什么"，不说"怎么做"；
> 2. **幂等**：动作重复执行不会出问题（因为每次都是"向期望靠拢"）；
> 3. **最终一致**：不保证瞬时一致，但**只要没人改期望，最终一定收敛**。
>
> **这条公式适用于 3.2.1–3.2.5 全部五个控制器**，也适用于 Deployment、DaemonSet、StatefulSet 等所有控制器。

> [!note] 补充：Controller Manager 的部署形态
> | 项目 | 说明 |
> |---|---|
> | **进程** | 一个二进制 `kube-controller-manager`，**内部跑多个控制器（goroutine）** |
> | **多副本时** | 靠 **`--leader-elect=true`** 选主，**同一时刻只有一个在工作**，避免重复调谐 |
> | **为什么叫 "Manager"** | 因为它**管理着一群 Controller**，本身不做具体业务 |
> | **1.3 vs 现代** | 1.3 时代控制器清单较短；现代已包含 **40+ 个控制器**（deployment、statefulset、daemonset、job、cronjob、pv、pvc、gc、ttl…） |

#### 3.2.1 Replication Controller

> [!note] 原文要点 1（必背）
> **1、它的核心作用是确保任何时候集群中一个 RC（也叫 Replication Controller，它是资源对象）所关联的 Pod 副本数量保持预期值。** **如果超出，则 Replication Controller 会销毁一些副本；反之，创建一些新的。**

> [!note] 深度解析：RC 的调谐逻辑（对应上面的控制器模式）
> ```
> 期望状态 := rc.spec.replicas                              （如 3）
> 实际状态 := len(被 rc.spec.selector 选中 && 非 Terminating 的 Pod)
> 
> if 实际 > 期望:  删除 (实际 - 期望) 个 Pod
> if 实际 < 期望:  按 rc.spec.template 创建 (期望 - 实际) 个 Pod
> ```
> **注意**：**RC 是"数量守恒"不是"身份守恒"**——它保证"**有 3 个**"，不保证"**是原来那 3 个**"。

> [!note] 原文要点 2（高频考点）
> **2、只有 Pod 重启策略是 Awalys 时，Replication Controller 才会管理该 Pod 的操作。** 
> **在通常情况下，Pod 对象被成功创建后不会消失**，**例外是 Pod 处于 succeeded 或 failed 状态太长时间时，该 Pod 会被系统自动回收**，**管理该 Pod 的副本控制器将在其他工作节点上重建、运行该 Pod 副本。**

> [!warning] 原文笔误
> 原文"**Awalys**" 应为 **Always**（`restartPolicy: Always`）。

| 规则 | 说明 |
|---|---|
| **`restartPolicy` 必须是 `Always`** | RC（以及现代的 RS / Deployment）**只管理 `restartPolicy: Always` 的 Pod**。因为 RC 的语义是"**这个服务要一直跑**"，而 `OnFailure`/`Never` 是"**跑完就结束**"的任务型语义 |
| **Pod 通常不会自己消失** | 创建成功后就一直在（除了下面两种例外） |
| **例外：`Succeeded` 或 `Failed` 状态持续太久** | 系统**自动回收**这些终态 Pod（避免 etcd 里堆积垃圾） |
| **被回收后** | 副本控制器（RC）**在其他工作节点上重建**该 Pod 副本 ← **这就是"自我修复"** |

> [!note] 补充：为什么要有"Succeeded/Failed 太久就回收"这条规则
> - **原因**：终态 Pod（跑完了的 Job Pod）如果永远留着，会**占 etcd 空间 + 占节点资源（Pause 容器、IP）**。
> - **现代实现**：由 **PodGC Controller** 负责，触发条件是**终态 Pod 数量超过 `--terminated-pod-gc-threshold`（默认 12500）**。
> - **现代还有 TTL Controller**：`Job` 的 `ttlSecondsAfterFinished` 可让完成的 Job 自动删除。

> [!note] 补充：`restartPolicy` 三种取值对比
> | 取值 | 行为 | 适用场景 | 能否被 RC/Deployment 管理 |
> |---|---|---|---|
> | **`Always`** | **任何原因退出都重启** | 长期运行的服务 | ✅ **唯一能被管理的** |
> | **`OnFailure`** | **只有非 0 退出码才重启** | 批处理任务 | ❌ |
> | **`Never`** | **从不重启** | 一次性任务 | ❌ |
>
> ⚠️ **注意区分"重启容器"和"重建 Pod"**：`restartPolicy` 是 **kubelet 在本节点原地重启容器**（Pod 还是同一个，Pod IP 不变）；而 RC 重建是**新建一个全新的 Pod**（新 IP、可能新节点）。

> [!note] 原文要点 3
> **3、Replication Controller 场景：** ⚠️ *（原文此处为空，无内容）*

> [!warning] 原文此处未展开
> 原文"**Replication Controller 场景：**"之后**没有内容**（原文此处为空/未展开）。下方为结构化补充。

> [!note] 补充：RC（及其后继 RS）的典型使用场景
> | 场景 | 做法 | 说明 |
> |---|---|---|
> | **① 保证服务高可用** | `replicas: 3` | 挂一个自动补一个 |
> | **② 手动扩缩容** | 改 `spec.replicas` 或 `kubectl scale` | 不需重建 RC |
> | **③ 滚动升级（1.3 时代）** | `kubectl rolling-update`（**新旧 RC 交替缩扩**） | **现代已被 Deployment 取代** |
> | **④ 灰度/金丝雀** | 用**不同 Label** 区分新旧版本，两个 RC 共存 | 现代用 Deployment + 流量治理（Istio） |
> | **⑤ 多版本共存** | 两个 RC 用不同 `selector`（如 `version=v1` / `v2`） | Service 通过改 selector 切换流量 |

> [!warning] 版本演进（3.2.1 是本章"过时感"最强的一节）
> | 原文（1.3） | 现代 |
> |---|---|
> | **RC（Replication Controller）** | **ReplicaSet**（选择器支持集合型）+ **Deployment**（提供发布管理） |
> | `kubectl rolling-update` 直接操作 RC | **该命令已移除**，改用 `kubectl rollout` + Deployment 的 `strategy` |
> | `restartPolicy: Always` 是 RC 管理的前提 | **RS/Deployment 同样要求**，且 Deployment 创建的 Pod **强制为 Always** |
> | 控制器叫 "Replication Controller" | 现代 controller-manager 里对应的是 **ReplicaSet Controller**（RC Controller 仍保留以兼容旧对象） |

> [!info] 建议复习原书图表：3.2.1 RC 工作流程示意图（原文此处应有示意图）
> 一句话概括：该图应画出 **RC 通过 selector 圈住一组 Pod，并持续计数、多删少补**。
> 核心结论：**RC 与 Pod 之间是"标签关联"而非"所有权引用"**——改 Pod 的 Label 就能脱离 RC 控制（**这是手工隔离故障 Pod 的常用技巧**）。

#### 3.2.2 Node Controller

> [!note] 原文要点 1（必背）
> **1、kubelet 进程在启动时通过 API Server 注册自身的节点信息，并定时向 API Server 汇报状态信息。** **API Server 接收到该信息后，将这些信息更新到 etcd**，**etcd 中存储的节点信息包括节点健康状况、节点资源、节点名称、节点地址信息、操作系统版本、Docker 版本等。** **节点健康状况包括"就绪"、"未就绪"、"未知"三种。**

> [!note] 补充：etcd 中存储的 Node 信息清单（原文列举，必背）
> | 类别 | 具体项 |
> |---|---|
> | **节点健康状况** | **"就绪"（Ready）/ "未就绪"（NotReady）/ "未知"（Unknown）** ← 原文明确三种 |
> | **节点资源** | CPU、内存、可调度 Pod 数等（capacity / allocatable） |
> | **节点名称** | Node name |
> | **节点地址信息** | InternalIP / ExternalIP / HostName |
> | **操作系统版本** | kernel version、OS image |
> | **Docker 版本** | ⚠️ **1.3 时代特有**，现代改为**容器运行时名称与版本** |

> [!warning] 版本演进
> 原文说 etcd 里存"**Docker 版本**"。现代（1.20+ 移除 dockershim 后）Node 上报的是 **容器运行时**（如 `containerd://1.7.2`、`cri-o://1.28.0`），**不再特指 Docker**。
> 可用 `kubectl get node -o yaml` 在 `status.nodeInfo.containerRuntimeVersion` 看到。

> [!note] 补充：三种健康状态的含义与触发条件
> | 状态 | 含义 | 触发条件 | 后果 |
> |---|---|---|---|
> | **就绪（Ready）** | 节点健康，可调度 | kubelet 正常上报且 `Ready=True` | 正常 |
> | **未就绪（NotReady）** | 节点有问题但**还在上报** | kubelet 上报了但条件不满足（如磁盘满、网络插件没就绪） | **不再调度新 Pod 上来**；已有 Pod 按驱逐策略处理 |
> | **未知（Unknown）** | **节点失联** | 超过 `node-monitor-grace-period`（默认 **50s**）没收到上报 | 同上，且**更快触发驱逐** |

> [!note] 原文要点 2
> **2、Node Controller 通过 API Server 获取这些信息，实时管理和监控集群中的各个 Node 节点相关功能，其核心工作流程** ⚠️ *（原文列举项未展开）*

> [!warning] 原文此处未展开
> 原文"**其核心工作流程**"之后**没有内容**（原文此处为空/未展开）。下方为结构化补充。

> [!note] 补充：Node Controller 的核心工作流程
> ```
> ① 启动时：通过 apiserver 获取全部 Node 列表，建立本地缓存
> ② 持续 watch Node 对象的变化
> ③ 对每个 Node：
>      a) 检查 kubelet 的心跳（NodeStatus 更新 / Lease 对象）
>      b) 超过 grace period(默认 50s) 未上报 → 把 Node 状态置为 Unknown
>      c) 若 kubelet 上报的状态里 Ready != True → 置为 NotReady
> ④ 对 NotReady / Unknown 的节点：
>      a) 给节点打污点（现代）：node.kubernetes.io/not-ready 或 unreachable
>      b) （1.3 时代）超过 pod-eviction-timeout(默认 5min) 后驱逐该节点上的 Pod
> ⑤ 节点恢复后：清除污点，节点重新可调度
> ```
> **关键参数（1.3 时代）**：
> | 参数 | 默认值 | 含义 |
> |---|---|---|
> | `--node-monitor-grace-period` | **40s**（1.3）/ 50s（现代） | 多久没收到心跳就判 Unknown |
> | `--pod-eviction-timeout` | **5m** | 节点 NotReady 多久后开始驱逐 Pod（**现代已被污点容忍取代**） |
> | `--node-startup-grace-period` | — | 节点启动宽限期 |

> [!warning] 版本演进：驱逐机制从"超时"改为"污点容忍"
> - **1.3（原文）**：Node Controller **主动驱逐** Pod，靠 `--pod-eviction-timeout`。
> - **现代**：Node Controller 只负责**打污点**（`node.kubernetes.io/not-ready:NoExecute`、`node.kubernetes.io/unreachable:NoExecute`），**Pod 是否/何时被驱逐由其 toleration 决定**（默认由 `tolerationSeconds: 300` 控制）。
> - **好处**：可以给关键 Pod 设置**更长的容忍时间**，或干脆 `tolerate` 永不驱逐——**更灵活**。

> [!note] 补充：Node 注册与自注册（衔接 3.4.1）
> | 步骤 | 说明 |
> |---|---|
> | ① kubelet 启动，若 `--register-node=true`（默认） | **向 apiserver 注册自己** |
> | ② 创建/更新 Node 对象 | 包含节点名、地址、资源容量等 |
> | ③ 周期性上报 status | 默认 **10s**（`--node-status-update-frequency`） |
> | ④ Node Controller watch 到并处理 | 见上 |

#### 3.2.3 ResourceQuota Controller

> [!note] 原文要点 1
> **1、资源配额管理确保指定的资源对象在任何时候都不会超量占用系统资源，避免了由于某些业务进程的设计或实现缺陷导致整个系统崩溃。**

> [!note] 原文要点 2（必背）
> **2、资源配额通过 Admission Control（准入控制）控制的，提供两种方式的配额约束，分别是 LimitRanger 与 ResourceQuota。** **前者作用于 Pod 和 Container 上，后者作用于 Namespace 上。**

> [!note] 核心考点：两种配额约束对比（必背）
> | 维度 | **LimitRanger**（对应资源：**LimitRange**） | **ResourceQuota** |
> |---|---|---|
> | **作用对象** | **Pod 和 Container**（单个对象） | **Namespace**（整个命名空间总计） |
> | **作用** | 限制**单个** Pod/Container 能申请多少资源；**也可设默认值** | 限制**整个 Namespace** 总共能用多少资源、能建多少对象 |
> | **典型约束** | `default`、`defaultRequest`、`max`、`min`、`maxLimitRequestRatio` | `requests.cpu/memory`、`limits.cpu/memory`、`pods`、`services`、`configmaps`、`secrets`、`persistentvolumeclaims`、`count/<resource>` |
> | **实现方式** | **Admission Control 插件** `LimitRanger` | **Admission Control 插件** `ResourceQuota` |
> | **谁在使用** | 与 1.4.11 的多租户配合：给每个 Namespace 设默认资源 | 与 1.4.11 配合：给每个 Namespace 设总配额 |
>
> ⚠️ **原文写作 "LimitRanger"**（这是**准入插件**的名字），它操作的**资源对象**叫 **LimitRange**。原文在 3.2.4 中写作 **"ListRange"**（缺 i 且字母顺序错，见笔误总表）。

> [!note] 补充：ResourceQuota 可限制的资源（速查表）
> | 类别 | 可限制项 |
> |---|---|
> | **计算资源（总量）** | `requests.cpu`、`requests.memory`、`limits.cpu`、`limits.memory` |
> | **存储** | `requests.storage`、`persistentvolumeclaims`、`.<storage-class>.storageclass.storage.k8s.io/requests.storage` |
> | **对象数量** | `pods`、`services`、`replicationcontrollers`、`deployments.apps`、`replicasets.apps`、`configmaps`、`secrets`、`services.nodeports`、`services.loadbalancers` |
> | **通用计数（1.9+）** | `count/<resource>.<group>`，如 `count/deployments.apps` |
> | **扩展资源** | `requests.nvidia.com/gpu` 等 |

```yaml
# ResourceQuota 示例（补充）
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team-a-quota
  namespace: team-a
spec:
  hard:
    requests.cpu: "10"          # 该 Namespace 所有 Pod 的 requests.cpu 之和 ≤ 10 核
    requests.memory: 20Gi
    limits.cpu: "20"
    limits.memory: 40Gi
    pods: "50"                  # 最多 50 个 Pod
    services: "10"
    persistentvolumeclaims: "5"
---
# LimitRange 示例（补充）
apiVersion: v1
kind: LimitRange
metadata:
  name: team-a-limits
  namespace: team-a
spec:
  limits:
  - type: Container
    default:                    # 没写 limits 时自动注入
      cpu: 500m
      memory: 512Mi
    defaultRequest:             # 没写 requests 时自动注入
      cpu: 100m
      memory: 128Mi
    max:                        # 上限
      cpu: "2"
      memory: 2Gi
    min:                        # 下限
      cpu: 50m
      memory: 64Mi
```

> [!warning] 易错点
> 1. **ResourceQuota 是"准入时检查"**（Admission Control），不是"运行时限流"——**超额的请求在创建时就被拒绝**（返回 403），**不会先创建再杀掉**。
> 2. **如果 Namespace 设了 ResourceQuota，而 Pod 没写 requests/limits，创建会被拒绝**——这就是为什么**通常需要同时配 LimitRange 提供默认值**。
> 3. **`ResourceQuota` 统计的是 `requests`/`limits` 的声明值，不是实际使用量**——一个 Pod 声明 `requests.memory: 1Gi` 但实际只用 100Mi，配额仍扣 1Gi。
> 4. 原文"**避免了由于某些业务进程的设计或实现缺陷导致整个系统崩溃**"——这正是**多租户场景下"防邻居吵闹（noisy neighbor）"**的核心手段。

> [!info] 建议复习原书图表：3.2.3 资源配额管理示意图（原文此处应有示意图）
> 一句话概括：该图应画出 **Admission Control 位于 apiserver 请求链路上，ResourceQuota 与 LimitRanger 两个插件在写 etcd 之前做检查**。
> 核心结论：**配额是"准入时"拦截，不是"运行时"限流**——这条结论决定了它的失败表现是"创建被拒"而非"运行中被杀"。

#### 3.2.4 Namespace Controller

> [!note] 原文要点 1（必背，含删除清单）
> **1、用户通过 API Server 可创建新的 Namespace 并保存在 etcd 中**，**Namespace Controller 定时通过 API Server 读取这些 Namespace 信息。** 
> **如果 Namespace 被 API 标识为优雅删除，则将该 Namespace 的状态设置成 Terminating 并保存到 etcd 中。** 
> **同时 Namespace Controller 删除 Namespace 下的 ServiceAccount、RC、Pod、Secret、PersistentVolume、ListRange、ResourceQuota 和 Event 等资源对象。**

> [!warning] 原文笔误
> 原文"**ListRange**" 应为 **LimitRange**（见笔误总表）。

> [!note] 补充：Namespace 删除的资源清单（原文列举 + 现代补充）
> | 原文列举（必背顺序） | 说明 |
> |---|---|
> | **ServiceAccount** | 见 3.6.4 |
> | **RC** | Replication Controller |
> | **Pod** | |
> | **Secret** | 见 3.6.5 |
> | **PersistentVolume** | ⚠️ **注意：PV 是集群级资源，不属于 Namespace**——原文把它列在 Namespace 下删除的清单里，这可能是指 **PVC** 或原文表述不严谨 |
> | **LimitRange**（原文写 ListRange） | 见 3.2.3 |
> | **ResourceQuota** | 见 3.2.3 |
> | **Event** | 见 1.4.3 |
>
> > [!warning] 原文存疑点
> > **PersistentVolume（PV）是集群级资源，按 1.4.10 的定义它"独立于计算资源"存在，不属于任何 Namespace**（1.4.11 也明确 PV 是集群级）。
> > 原文把它列入"Namespace 下的资源对象"**与前述定义矛盾**。合理推测原文此处指的是 **PersistentVolumeClaim（PVC，确实是 Namespace 级）**，或原书表述不严谨。
> > **本笔记标出矛盾，不做圆场。**

> [!note] 原文要点 2
> **2、当 Namespace 状态被设置成 Terminating 后，由 Admission Controller 的 `NamespaceLifecycle` 插件来阻止为该 Namespace 创建新的资源。** **同时，Namespace Controller 删除完该 Namespace 中的所有资源对象后，Namespace Controller 对该 Namespace 执行 finalize 操作，删除 Namespace 的 `spec.finalizers` 域中的信息。**

> [!note] 原文要点 3
> **3、如果 Namespace Controller 观察到 Namespace 设置了删除权限，同时 Namespace 的 `spec.finalizer` 域值为空的，那么 Namespace Controller 将通过 API Server 删除该 Namespace 资源。**

> [!note] 补充：Namespace 删除的完整状态机（三步）
> ```
> ① 用户 kubectl delete ns foo
>      ↓ apiserver 发现 metadata.deletionTimestamp 被设置（"优雅删除"标记）
>      ↓ 因为有 finalizers，所以对象不会立刻消失，而是进入 Terminating
> ② Namespace Controller 发现 Terminating
>      ↓ a) NamespaceLifecycle 准入插件：拒绝往该 ns 里创建新资源
>      ↓ b) 逐个删除 ns 下所有资源对象（ServiceAccount/RC/Pod/Secret/PVC/LimitRange/ResourceQuota/Event…）
>      ↓ c) 全部删完后，执行 finalize：清空 spec.finalizers
> ③ Controller 观察到 deletionTimestamp 已设 且 spec.finalizers 为空
>      ↓ 通过 apiserver 真正删除 Namespace 资源本身
> ```
> **一句话**：**`deletionTimestamp`（要删）+ `finalizers`（还没清理完）共同决定对象何时真正消失。**

> [!note] 补充：finalizer / deletionTimestamp 机制（通用，不只 Namespace）
> | 概念 | 作用 |
> |---|---|
> | **`metadata.deletionTimestamp`** | 用户发起删除后，apiserver **不立即删**，而是打上这个时间戳，对象进入"待删除"状态 |
> | **`metadata.finalizers`** | 一个字符串数组。只要它**非空**，对象就**不会被真正删除**；每个 finalizer 由相应控制器负责清理并在完成后移除自己 |
> | **`spec.finalizers`**（原文写法） | ⚠️ 现代 Kubernetes 的 finalizer 在 **`metadata.finalizers`** 而非 `spec.finalizers`（**原文 1.3 时代的位置，现代已改**） |
> | **典型 finalizer** | `kubernetes`（Namespace 用）、`foregroundDeletion`、`orphan`、各 CRD 自定义的 |
>
> **常见故障**：Namespace **卡在 Terminating** —— 原因通常是**某个资源（常是 CRD 或聚合 API）的 finalizer 没被清理**，导致第 ② 步走不完。
> 应急办法：`kubectl get ns foo -o json | jq '.spec.finalizers=[]' | kubectl replace --raw /api/v1/namespaces/foo/finalize -f -`（**有风险，慎用**）。

> [!warning] 版本演进
> - 原文说 finalizer 在 **`spec.finalizers`**；**现代 Kubernetes 的 finalizer 位于 `metadata.finalizers`**。
> - **`NamespaceLifecycle` 准入插件**现代仍然默认启用，且增加了**保护 kube-system、default、kube-public、kube-node-lease 四个系统 Namespace 不被删除**的能力。

#### 3.2.5 Service Controller与Endpoint Controller

> [!note] 原文要点 1（必背）
> **1、Endpoints 表示了一个 Service 对应的所有 Pod 副本的访问地址，而 Endpoints Controller 就是负责生成和维护所有 Endpoints 对象的控制器。**
> **它负责监听 service 和对应的 Pod 副本的变化：** 
> - **如果检测到 Service 被删除，则删除和该 Service 同名的 Endpoints 对象；**
> - **如果监测到新的 Service 被创建或修改，则根据该 Service 信息获得相关的 Pod 列表，然后创建或者更新 Service 对应的 Endpoints 对象。**

> [!note] 核心考点：Endpoints Controller 的三条规则
> | 触发事件 | 动作 |
> |---|---|
> | **Service 被删除** | **删除与该 Service 同名的 Endpoints 对象**（同名是关键！） |
> | **Service 被创建或修改** | 按 Service 的 `selector` **查询相关 Pod 列表** → **创建或更新**对应的 Endpoints 对象 |
> | **Pod 发生变化**（新建/删除/就绪状态变化） | 重新计算并更新受影响的 Endpoints |

> [!note] 深度解析：Endpoints 里到底放了什么
> ```yaml
> apiVersion: v1
> kind: Endpoints
> metadata:
>   name: nginx            # ← 必须与 Service 同名
>   namespace: default
> subsets:
> - addresses:              # ← Ready 的 Pod（能接流量）
>   - ip: 172.17.0.2
>     nodeName: node1
>     targetRef: {kind: Pod, name: nginx-abc-111}
>   - ip: 172.17.1.5
>     nodeName: node2
>     targetRef: {kind: Pod, name: nginx-abc-222}
>   notReadyAddresses:      # ← 未 Ready 的 Pod（在列表里但不接流量）
>   - ip: 172.17.0.9
>   ports:
>   - port: 80
>     protocol: TCP
> ```
> **关键点**：
> 1. **Endpoints 与 Service 必须同名**——这是它们的"隐式关联"方式（不像其他资源靠 Label）；
> 2. **`addresses`（Ready）与 `notReadyAddresses`（NotReady）分开**——**只有 `addresses` 里的才会被 kube-proxy 放进转发规则**；
> 3. 这就是 **ReadinessProbe 失败 → Pod 从 Service 摘除** 的实现路径（见 3.4.3）。

> [!note] 补充：Endpoint Controller 与 ReadinessProbe 的联动（重要链路）
> ```
> Pod 的 ReadinessProbe 失败
>   → kubelet 把 Pod 的 status.conditions 里 Ready 置为 False
>   → 上报 apiserver
>   → Endpoints Controller 监听到变化
>   → 把该 Pod 的 IP 从 addresses 移到 notReadyAddresses
>   → kube-proxy 监听到 Endpoints 变化
>   → 更新 iptables/IPVS 规则，把该 Pod 摘掉
>   → 流量不再打到这个 Pod（但 Pod 不会被重启/删除！）
> ```
> **这就是"优雅摘除故障实例"的标准做法**——**与 LivenessProbe（失败会杀容器）完全不同**（见 3.4.3 对比表）。

> [!note] 补充：Service Controller（本节标题里提到，但原文要点 1 只讲了 Endpoint Controller）
> | 控制器 | 职责 |
> |---|---|
> | **Endpoints Controller** | 维护 **Endpoints 对象**（Service 后端 Pod 的 IP:Port 列表）——**集群内**通用 |
> | **Service Controller** | 维护 **type=LoadBalancer 的 Service 对应的云厂商负载均衡器**（创建/更新/删除外部 LB）——**只在云上生效** |
>
> **原文要点 1 只展开了 Endpoint Controller**，Service Controller 部分**未展开**。

> [!note] 补充：EndpointSlice（现代演进）
> - **问题**：一个 Service 若有几千个后端 Pod，**单个 Endpoints 对象会非常大**，任何变化都要整体更新，开销大。
> - **解决（1.16+ / 1.21 GA）**：**EndpointSlice** 把后端**切片成多个小对象**（默认每片 ≤100 个 endpoint），变化只更新受影响的那一片。
> - 现代 kube-proxy 主要消费 **EndpointSlice** 而非 Endpoints。

> [!info] 建议复习原书图表：3.2.5 Service → Endpoints → Pod 关系图（原文此处应有示意图）
> 一句话概括：该图应画出 **Service（ClusterIP）→ Endpoints 对象（IP:Port 列表）→ 实际 Pod**，三者由 Endpoint Controller 动态维护。
> 核心结论：**Service 是"稳定的虚拟入口"，Endpoints 是"动态的后端列表"，Controller 是二者之间的同步器**——这就是 1.4.8"透明负载均衡与故障恢复"的实现基础。

> [!question] 自测（3.2）
> 1. Controller Manager 管哪些东西？它的核心工作模式（一句话公式）是什么？
> 2. RC 为什么要求 Pod 的 `restartPolicy` 必须是 `Always`？
> 3. Pod 处于 Succeeded/Failed 太久会怎样？谁负责回收？
> 4. etcd 里存了 Node 的哪些信息？节点健康状态有哪三种？
> 5. LimitRanger 与 ResourceQuota 分别作用于什么层面？通过什么机制生效？
> 6. Namespace 删除的三步状态机是什么？为什么会"卡在 Terminating"？
> 7. Endpoints 与 Service 如何关联？`addresses` 与 `notReadyAddresses` 的区别？
> 8. ReadinessProbe 失败到"Pod 被摘除流量"中间经过了哪些组件？

### 3.3 Scheduler原理分析

> [!note] 原文要点 1（本节最经典的一句，必背）
> **1、它在整个系统中承担了承上启下的功能**，**承上指它负责接收 Controller Manager 创建的新 Pod，为其安排一个落脚的家——目标 Node。** **启下指安置工作完成后，目标 Node 上的 kubelet 服务进程接管后继工作，负责 Pod 生命周期的下半生。**

> [!note] 深度解析："承上启下"的准确含义
> | 方向 | 上游 / 下游 | 交接方式 |
> |---|---|---|
> | **承上** | 接收 **Controller Manager**（RC/RS/Deployment）创建的新 Pod | 通过 **watch apiserver** 发现 `spec.nodeName` 为空的 Pod |
> | **启下** | 交给 **目标 Node 上的 kubelet** | **不直接通知 kubelet**！只是把 `spec.nodeName` 写回 apiserver；kubelet 自己 watch 到后接管 |
>
> **"家"= 目标 Node**；**"下半生"= Pod 内容器的创建、健康检查、监控、销毁**（3.4）。

> [!note] 原文要点 2（必背，含"三个对象"）
> **2、它将待调度的 Pod（API 新创建的 Pod，Controller Manager 为补足副本而创建的 Pod 等）按照特定的调度算法和调度策略绑定到集群中的某个合适的 Node 上，并将绑定信息写入 etcd 中。** 
> **在调度过程中涉及三个对象，分别是：待调度 Pod 列表、可用 Node 列表，以及调度算法和策略。** 
> **通过调度算法将待调度 Pod 列表的每个 Pod 从 Node 列表中选择一个最合适的 Node。**

> [!note] 核心考点：调度涉及的三个对象（必背）
> | 对象 | 说明 |
> |---|---|
> | **① 待调度 Pod 列表** | 包括：**用户通过 API 直接创建的新 Pod** + **Controller Manager 为补足副本而创建的 Pod** |
> | **② 可用 Node 列表** | 集群中所有**可调度**的 Node（排除已 cordon、有 NoSchedule 污点且未被容忍的） |
> | **③ 调度算法和策略** | **预选策略（Predicates）** + **优选策略（Priorities）** |

> [!note] 原文要点 3
> **3、** ⚠️ *（原文此处为空，无内容）*

> [!warning] 原文此处为空
> 原文 "**3、**" 后面**没有任何内容**（原文此处为空/未展开）。保留原样。

> [!note] 原文要点 4（本节核心，必背）
> **4、Kubernetes Scheduler 当前提供的默认调度流程分为以下两步：**
> **① 预选调度过程，即遍历所有目标 Node，筛选出符合要求的候选节点。**
> **② 确定优化节点，在第 1 步基础上，采用优化策略计算出每个候选节点的积分，积分最高者胜出。**

> [!abstract] 调度两步法（必背）
> ```
> ┌── 第 ① 步：预选（Predicates / Filtering）──────────────┐
> │  输入：全部 Node 列表                                    │
> │  动作：对每个 Node 跑一遍"硬性条件"检查                   │
> │  输出：候选 Node 列表（不满足的被淘汰）                    │
> │  特征：条件之间是 AND，只要一个不满足就出局                │
> │  失败后果：候选列表为空 → Pod 一直 Pending                │
> └──────────────────────────────────────────────────────┘
>                          ↓
> ┌── 第 ② 步：优选（Priorities / Scoring）────────────────┐
> │  输入：候选 Node 列表                                    │
> │  动作：对每个候选 Node 用多个打分函数打分（0–10）          │
> │  加权求和 → 总分                                         │
> │  输出：总分最高者胜出（并列则随机）                        │
> │  特征：偏好而非强制，打分低不代表不可用                    │
> └──────────────────────────────────────────────────────┘
>                          ↓
>                    绑定（Binding）
> ```

> [!note] 补充：常见预选策略（Predicates，1.3 时代 + 现代）
> | 策略 | 检查内容 | 失败原因 |
> |---|---|---|
> | **PodFitsResources** | 节点**剩余可分配资源**能否满足 Pod 的 `requests` | 资源不足 |
> | **PodFitsHostPorts** | Pod 声明的 `hostPort` 在节点上是否被占用 | 端口冲突 |
> | **PodMatchNodeSelector**（`MatchNodeSelector`） | 节点 Label 是否满足 Pod 的 `nodeSelector` / 亲和性 | 标签不匹配 |
> | **PodFitsHost**（`HostName`） | Pod 的 `spec.nodeName` 是否就是该节点 | 指定了别的节点 |
> | **NoDiskConflict** | 挂载的 Volume 是否冲突 | 存储冲突 |
> | **NoVolumeZoneConflict** | 云盘可用区是否匹配 | 跨可用区 |
> | **PodToleratesNodeTaints**（现代名称） | Pod 是否容忍节点的污点 | 有未容忍污点 |
> | **CheckNodeCondition**（现代） | 节点是否 Ready、是否有磁盘/内存压力 | 节点不健康 |
> | **MaxEBSVolumeCount / MaxGCEPDVolumeCount** | 云盘挂载数量上限 | 超上限 |

> [!note] 补充：常见优选策略（Priorities，1.3 时代 + 现代）
> | 策略 | 打分逻辑 | 意图 |
> |---|---|---|
> | **LeastRequestedPriority** | `(剩余可分配 / 总容量)` 越大分越高 | **把 Pod 摊到资源最闲的节点**（提高资源利用率均衡） |
> | **BalancedResourceAllocation** | CPU 与内存**使用率差距越小**分越高 | **避免 CPU 用满而内存还剩一大半**这种失衡 |
> | **SelectorSpreadPriority** | 同一 Service/RC 的 Pod **在节点上分布越散**分越高 | **提高容灾性**（不要把鸡蛋放一个篮子） |
> | **NodeAffinityPriority** | 满足 `nodeAffinity` 的 `preferredDuringScheduling` 加分 | 软亲和 |
> | **TaintTolerationPriority** | 对节点污点的容忍度 | 少往有污点的节点放 |
> | **ImageLocalityPriority** | 节点**已有该镜像**则加分 | **减少镜像拉取时间**（现代很常用） |
> | **NodePreferAvoidPodsPriority** | 节点标记了"别放 Pod"则减分 | |
>
> **打分计算**：每个策略打 0–10 分，各策略可配权重，最终 `总分 = Σ(策略分 × 权重)`。

> [!note] 原文要点 5（必背）
> **5、Kubernetes Scheduler 的调度流程是通过插件方式加载的"调度算法提供者"具体实现。** **一个 AlgorithmProvider 包含一组预选策略与一组优选策略的结构体，注册 AlgorithmProvider 的函数如下**（原文函数签名未展开）

> [!warning] 原文此处未展开 + 编号重复
> - 原文"**注册 AlgorithmProvider 的函数如下**"之后**没有给出函数代码**（原文此处为空/未展开；原书此处应有代码块，语料缺失）。
> - **原文出现两个"5、"**（AlgorithmProvider 与"调度策略"），**编号重复，保留原样**。
> - 原文"**5、调度策略**"**只有条目名，无内容**（原文此处为空/未展开）。

> [!note] 补充：AlgorithmProvider 的概念
> | 概念 | 说明 |
> |---|---|
> | **AlgorithmProvider** | 一个**命名的调度算法集合**，内含 **一组预选策略 + 一组优选策略** |
> | **作用** | 让用户通过 `--algorithm-provider=<name>` 一次性切换整套调度算法，而不用逐个配置 |
> | **1.3 自带** | **`DefaultProvider`**（默认，通用）、**`ClusterAutoscalerProvider`**（配合 Cluster Autoscaler，偏好能缩容的节点） |
> | **数据结构示意** | `type AlgorithmProviderConfig struct { FitPredicateKeys []string; PriorityFunctionKeys []string }` |
> | **注册方式** | `factory.RegisterAlgorithmProvider(name, predicates, priorities)`（**具体签名以原书为准，语料缺失**） |

> [!warning] 版本演进：Scheduler 已从"AlgorithmProvider"全面重构为 **Scheduling Framework**
> | 时代 | 机制 |
> |---|---|
> | **1.3（原文）** | **AlgorithmProvider**（预选/优选两组函数，编译期注册，扩展需改源码重新编译） |
> | **1.15–1.21** | **Scheduling Framework（调度框架）**：把调度拆成 **`PreFilter` → `Filter` → `PostFilter` → `PreScore` → `Score` → `Reserve` → `Permit` → `PreBind` → `Bind` → `PostBind`** 多个扩展点 |
> | **现代（1.22+ 默认）** | 全部改用框架；可通过 **`KubeSchedulerConfiguration`（`--config` 文件）** 启用/禁用/配置插件，**无需重新编译**；支持 **多调度器并存**（Pod 用 `spec.schedulerName` 指定） |
>
> ⚠️ **`--algorithm-provider` 参数已在 1.22 左右被移除**。**原文 3.3 的 AlgorithmProvider 属于历史概念，只需理解其"预选+优选"两步的思想。**

> [!note] 补充：调度失败时发生了什么（排障要点）
> ```
> 预选后候选列表为空
>   → 不绑定，Pod 保持 Pending
>   → 产生一条 Event：FailedScheduling（含具体原因）
>   → Pod 留在调度队列，等待重试（有 backoff 退避）
> ```
> ```bash
> kubectl describe pod <pod>     # 看 Events 里的 FailedScheduling 原因
> # 典型原因：
> #   0/3 nodes are available: 3 Insufficient cpu.            ← CPU 不够（PodFitsResources）
> #   0/3 nodes are available: 3 node(s) didn't match node selector.  ← 标签不匹配
> #   0/3 nodes are available: 3 node(s) had untolerated taint.      ← 污点未容忍
> ```

> [!note] 补充：影响调度的高级特性（现代常用）
> | 特性 | 作用 | 原文是否涉及 |
> |---|---|---|
> | **`nodeName`** | 直接指定节点（**绕过调度器**） | ❌ |
> | **`nodeSelector`** | 简单标签匹配（**硬**） | ❌ |
> | **`nodeAffinity`** | 亲和性：硬（`requiredDuringScheduling`）/ 软（`preferredDuringScheduling`） | ❌ |
> | **`podAffinity` / `podAntiAffinity`** | Pod 间的亲和/反亲和（**如"同一服务的副本不要在同一节点"**） | ❌ |
> | **`taints` / `tolerations`** | 污点与容忍（**排斥**而非吸引） | ❌ |
> | **`topologySpreadConstraints`** | 按拓扑域（节点/可用区）打散 | ❌ |
> | **`priorityClass` / 抢占 Preemption** | 高优先级 Pod 可**驱逐**低优先级 Pod 腾地方 | ❌ |
> | **`cordon` / `drain`** | 手工隔离节点 | 部分（2.1.4 提到"隔离"） |

> [!info] 建议复习原书图表：3.3 调度流程图（原文此处应有示意图）
> 一句话概括：该图应画出 **待调度 Pod 列表 + Node 列表 输入，经"预选（筛掉不合格）→ 优选（打分排序）→ 绑定"三步输出目标节点**。
> 核心结论：**预选是"能不能"，优选是"好不好"**；**预选失败会 Pending，优选只是偏好**。

> [!question] 自测（3.3）
> 1. "承上启下"具体指什么？Scheduler 调度完成后是直接通知 kubelet 吗？
> 2. 调度涉及哪三个对象？
> 3. 预选与优选的区别？各自失败/低分的后果？
> 4. LeastRequestedPriority 和 BalancedResourceAllocation 各自的意图？
> 5. Pod 一直 Pending，最可能的原因有哪些？怎么查？
> 6. AlgorithmProvider 是什么？现代被什么机制取代了？

### 3.4 kubelet运行机制分析

> [!note] 原文要点（本节总纲，必背）
> **1、每个 Node 节点上都会启动一个 kubelet 服务进程。** **该进程用于处理 Master 节点下发到本节点的任务，管理 Pod 以及 Pod 中的容器。** **每个 kubelet 进程会在 API Server 上注册节点自身信息，定期向 Master 节点汇报资源使用情况，并通过 cAdviosr 监控容器和节点资源。**

> [!warning] 原文笔误
> 原文"**cAdviosr**" 应为 **cAdvisor**（见笔误总表）。

> [!note] 补充：kubelet 的四大职责（对应本章四个小节）
> | 职责 | 小节 | 说明 |
> |---|---|---|
> | **① 节点管理** | **3.4.1** | 注册节点、上报状态 |
> | **② Pod 管理** | **3.4.2** | 获取 Pod 清单并创建/修改/删除容器 |
> | **③ 容器健康检查** | **3.4.3** | LivenessProbe / ReadinessProbe |
> | **④ 资源监控** | **3.4.4** | 通过 cAdvisor 采集 CPU/内存/文件系统/网络统计 |

> [!note] 深度解析：kubelet 在架构中的定位
> - **它是唯一一个"在 Node 上有实权"的组件**——apiserver/scheduler/controller-manager 都只是"记账"，**kubelet 才是真正动手创建容器的**。
> - 它的"**上级**"是 apiserver（通过 watch 接收 Pod 清单），"**下级**"是**容器运行时**（Docker / containerd）。
> - **它是"期望状态 → 现实"的最终执行者**——前面所有组件做的都是"写 etcd"，只有 kubelet 把纸面上的 Pod 变成真正跑起来的进程。

> [!warning] 版本演进：kubelet 与容器运行时的接口
> - **1.3（原文）**：kubelet **直接调 Docker 的 API**（原文 3.4.2："**通过 Docker Client 删除该容器**"）。
> - **现代**：kubelet 通过 **CRI（Container Runtime Interface）gRPC 接口**调用运行时（containerd / CRI-O）。**dockershim 在 1.24 被移除**，Docker 不再被直接支持。
> - 现代 kubelet 还有 **CNI**（网络）、**CSI**（存储）两类插件接口。

#### 3.4.1 节点管理

> [!note] 原文要点（必背）
> **1、节点通过设置 kubelet 的启动参数 `--register-node`，来决定是否向 API Server 注册自己。** **如果该参数的值为 true，那么 kubelet 会试着通过 API Server 注册自己。** **在自注册时，kubelet 启动时还包含下列参数：** ⚠️ *（原文列举项未展开）*

> [!warning] 原文此处未展开
> 原文"**在自注册时，kubelet 启动时还包含下列参数：**"之后**没有列出参数**（原文此处为空/未展开）。下方为结构化补充。

> [!note] 补充：自注册相关的关键启动参数
> | 参数 | 作用 | 默认 |
> |---|---|---|
> | **`--register-node`** | **是否向 apiserver 注册自己**（本节核心） | **true** |
> | `--register-with-taints` | 注册时给节点带上污点（如 `node.kubernetes.io/unschedulable`，常用于 bootstrap 期间） | 空 |
> | `--node-status-update-frequency` | **状态上报周期** | **10s** |
> | `--node-ip` | 指定节点 IP（多网卡时必须指定） | 自动探测 |
> | `--hostname-override` | **覆盖节点名**（云上常用，避免用主机名） | 主机名 |
> | `--node-labels` | 注册时给节点打标签（如 `node-role.kubernetes.io/worker=`） | 空 |
> | `--kubeconfig` | 连接 apiserver 的凭证文件（**现代取代了 1.3 的 `--api-servers`**） | — |

> [!note] 补充：两种注册模式
> | 模式 | 配置 | 说明 |
> |---|---|---|
> | **自注册（默认）** | `--register-node=true` | kubelet **自己创建** Node 对象 |
> | **手动注册** | `--register-node=false` | 管理员**手工 `kubectl create -f node.yaml`**；常用于**需要精确控制节点属性**或**节点加入前要做前置检查**的场景 |
>
> **注意**：**`--register-node=false` 不代表节点不可用**——只是节点对象要人工创建，Pod 仍能被调度上来（只要 Node 对象存在且 Ready）。

> [!note] 补充：节点被"移除"与"隔离"的区别（运维高频）
> | 操作 | 命令 | 效果 | 已有 Pod |
> |---|---|---|---|
> | **cordon（隔离）** | `kubectl cordon <node>` | `spec.unschedulable=true`，**不再接收新 Pod** | **不受影响，继续跑** |
> | **drain（驱逐）** | `kubectl drain <node>` | cordon + **驱逐所有 Pod**（DaemonSet 与本地存储 Pod 需特殊参数） | **被驱逐，由控制器在别处重建** |
> | **uncordon（恢复）** | `kubectl uncordon <node>` | 恢复可调度 | — |
> | **delete（删除节点）** | `kubectl delete node <node>` | Node 对象从 etcd 删除 | 对象没了（**要先 drain**） |

#### 3.4.2 Pod管理

> [!note] 原文要点 1（必背）：kubelet 获取 Pod 清单的**三种途径**
> **1、kubelet 通过以下几种方式获得自身 Node 上要运行的 Pod 清单：**
> **① 文件：kubelet 启动参数 `--config` 指定的配置文件目录下的文件（默认目录为 `/etc/kubernetes/mainfest`）。通过 `--file-check-fequency` 设置检查该文件目录的时间间隔，默认为 20 秒。**
> **② HTTP 端点（URL）：通过 `--mainfest-url` 参数设置，通过 `--http-check-fequency` 设置检查该 HTTP 端点数据的时间间隔，默认为 20 秒。**
> **③ API Server：kubelet 通过 API Server 监听 etcd 目录，同步 Pod 列表。**

> [!warning] 原文笔误（本条密集）
> - `**mainfest**` 应为 **manifest**（出现两次：默认目录与 `--mainfest-url`）；
> - `**fequency**` 应为 **frequency**（出现两次：`--file-check-fequency`、`--http-check-fequency**`）。

> [!note] 核心考点：三种 Pod 来源对比（必背）
> | # | 来源 | 配置参数 | 检查间隔参数 | 默认间隔 | 典型用途 |
> |---|---|---|---|---|---|
> | **① 文件** | 本地目录下的 **Pod manifest 文件**（YAML/JSON） | `--config`（原文默认目录 `/etc/kubernetes/manifest`） | `--file-check-frequency` | **20 秒** | **Static Pod**（见要点 2） |
> | **② HTTP 端点** | 从一个 URL 拉取 Pod 清单 | `--manifest-url` | `--http-check-frequency` | **20 秒** | 早期用法，现代少见 |
> | **③ API Server** | **watch apiserver 同步 Pod 列表** | `--kubeconfig` / `--api-servers` | — | **实时（watch）** | **99% 的常规 Pod** |
>
> **关键区别**：①②是**周期性轮询**（20s，所以有延迟）；③是 **watch 长连接**（实时）。

> [!note] 原文要点 2（必背）：Static Pod 与 Mirror Pod
> **2、所有以非 API Server 方式创建的 Pod 都叫做 Static Pod。** **Kubelet 将 Static Pod 的状态汇报给 API Server，API Server 为该 Static Pod 创建一个 Mirror Pod 和其相匹配。** **Miro Pod 的状态将真实反映 static pod 的状态。** **当 static pod 被删除时，对应 mirror pod 也会被删除。**

> [!warning] 原文笔误
> 原文"**Miro Pod**" 应为 **Mirror Pod**（少一个 r，见笔误总表）。

> [!note] 深度解析：Static Pod 与 Mirror Pod（高频考点）
>
> ```
> ┌─────────────────── Node（节点本地）────────────────────┐
> │  /etc/kubernetes/manifests/etcd.yaml   ← 磁盘上的文件   │
> │            │                                            │
> │            ▼  kubelet 每 20s 扫描一次                    │
> │      【Static Pod】真实运行的容器                         │
> │        - 只由 kubelet 管理，apiserver 管不了它            │
> │        - 名字形如  etcd-node1                            │
> └────────────────────┬───────────────────────────────────┘
>                      │ kubelet 主动上报状态
>                      ▼
> ┌─────────── Master（集群视角）──────────────────────────┐
> │      【Mirror Pod】镜像 Pod（只读的"影子"）              │
> │        - 由 apiserver 自动创建，名字形如 etcd-node1     │
> │        - 作用：让 `kubectl get pods` 能看到 Static Pod  │
> │        - ❌ 不能对它执行 delete / edit（会被拒绝或无效）  │
> └───────────────────────────────────────────────────────┘
> ```

| 维度 | **Static Pod** | **Mirror Pod** |
|---|---|---|
| **谁创建的** | **kubelet**（读本地文件或 URL） | **API Server**（根据 kubelet 的汇报自动创建） |
| **存在于哪** | **只在 Node 上**（容器真的在跑） | **只在 etcd / apiserver 里**（是个影子对象） |
| **谁能管** | **只有 kubelet**（`kubectl delete` 无效，删了会立刻被 kubelet 重建） | **只读**，不能改不能删 |
| **状态来源** | 真实状态 | **真实反映 Static Pod 的状态**（原文原话） |
| **删除联动** | **Static Pod 被删除 → 对应 Mirror Pod 也被删除**（原文原话） | — |
| **命名** | 通常带节点名后缀（如 `etcd-node1`、`kube-apiserver-node1`） | 与 Static Pod 同名（带节点后缀） |
| **典型用途** | **部署控制面组件本身**（etcd、apiserver、controller-manager、scheduler） | 让集群可见 |

> [!note] 补充：为什么要设计 Static Pod？（"先有鸡还是先有蛋"问题）
> **关键问题**：要用 Kubernetes 部署 apiserver，就需要先有 Kubernetes；但要先有 Kubernetes，又得先有 apiserver。
> **破局办法**：**把控制面组件做成 Static Pod**——**只需要一个能跑的 kubelet + 容器运行时，不需要任何集群**，kubelet 读本地 `/etc/kubernetes/manifests/*.yaml` 就能把 apiserver 等组件拉起来。
> **这正是 `kubeadm` 的核心机制**（kubeadm init 生成这些 manifest 文件，kubelet 自动拉起控制面）。
>
> **实践意义**：**集群完全挂掉（apiserver 死了）时，只要 kubelet 还在，控制面就能自愈**——这就是为什么"kubelet 是集群的最后一道防线"。

> [!warning] 版本演进
> - 原文的 static pod 默认目录写作 `/etc/kubernetes/mainfest`（应为 `manifest`）；**kubeadm 使用的实际路径是 `/etc/kubernetes/manifests`**。
> - 1.3 时代 `--config` 指向静态 Pod 目录；**现代 kubelet 的 `--config` 改为指向 `KubeletConfiguration` 配置文件**，静态 Pod 目录改由其中的 **`staticPodPath`** 字段指定。
> - **`--manifest-url` 与 HTTP 端点方式已不推荐使用**，现代基本不用。

> [!note] 原文要点 3（必背）：kubelet 对 Pod 变化的响应
> **3、kubelet 监听 etcd，所有针对 pod 的操作都会被 kubelet 监听到：** 
> - **如果发现有新的绑定到本节点的 Pod，则按照 Pod 清单的要求修改创建该 Pod。**
> - **如果发现本地 Pod 被修改，则 kubelet 会做出相应的修改，比如删除 Pod 中的某个容器时，则通过 Docker Client 删除该容器。**
> - **如果发现删除本节点的 Pod，则删除相应 Pod，并通过 Docker Client 删除 Pod 中容器。**

> [!note] 核心考点：kubelet 的三种响应动作
> | 监听到的事件 | kubelet 的动作 |
> |---|---|
> | **有新的、绑定到本节点的 Pod**（`spec.nodeName` = 本节点） | **按 Pod 清单创建该 Pod**（建 Pause 容器 → 建业务容器） |
> | **本地 Pod 被修改** | **做出相应修改**（例如"删除 Pod 中的某个容器"→ **通过 Docker Client 删除该容器**） |
> | **本节点的 Pod 被删除** | **删除相应 Pod，并通过 Docker Client 删除 Pod 中的容器** |

> [!warning] 原文表述需澄清
> 原文说"**kubelet 监听 etcd**"。**严格来说 kubelet 不直接监听 etcd**——它通过 **API Server 的 watch 接口**间接感知变化（3.1.3 原文自己也是这么写的："**kubelet 通过 API Server 的 watch 接口监听 Pod 信息**"）。
> **本笔记标出这处内部表述差异**：3.4.2 的"监听 etcd"是**通俗说法**，准确说法是"**watch apiserver**"。**只有 apiserver 直接访问 etcd。**

> [!warning] 版本演进
> 原文"**通过 Docker Client 删除该容器**" —— 这是 **1.3 时代 kubelet 直接调用 Docker** 的写法。
> 现代：kubelet 通过 **CRI 的 gRPC 接口**（`RemoveContainer` / `StopContainer`）调用 containerd / CRI-O，**不再有 Docker Client 这一层**。

> [!note] 原文要点 4
> **4、如果是创建和修改 Pod 任务，kubelet 做如下处理** ⚠️ *（原文列举项未展开）*

> [!warning] 原文此处未展开
> 原文"**kubelet 做如下处理**"之后**没有内容**（原文此处为空/未展开）。下方为结构化补充。

> [!note] 补充：kubelet 创建 Pod 的处理步骤
> ```
> ① 计算 Pod 的 Sandbox（Pause 容器）配置，调 CRI 的 RunPodSandbox
>      → 创建 Pause 容器 → 它持有网络命名空间（1.1 第 6 条 / 3.7.1）
> ② 调 CNI 插件，为这个 Sandbox 配置网络（分配 Pod IP、建 veth、接网桥）
>      → 详见 3.7.2 的 Veth 设备对
> ③ 挂载 Volume（emptyDir / hostPath / PVC / Secret / ConfigMap …）
>      → 详见 1.4.9 / 1.4.10
> ④ 逐个创建业务容器：
>      a) 拉取镜像（imagePullPolicy: Always / IfNotPresent / Never）
>      b) 调 CRI 的 CreateContainer（加入 Pause 的 net namespace、设 Cgroups）
>      c) 调 CRI 的 StartContainer
> ⑤ 启动探针（LivenessProbe / ReadinessProbe），见 3.4.3
> ⑥ 持续上报 Pod 状态给 apiserver
> ```
> **关键顺序**：**先建 Pause（网络）→ 再挂 Volume → 再建业务容器**。
> 这也解释了为什么"**Pod 内所有容器共享网络栈和 Volume**"——因为它们都 join 了 Pause 的 namespace、挂了同一个 Volume。

> [!info] 建议复习原书图表：3.4.2 Pod 管理流程图（原文此处应有示意图）
> 一句话概括：该图应画出 **kubelet 的三个 Pod 来源（文件 / HTTP / API Server）汇入同一个 Pod 清单，再由 kubelet 同步到容器运行时**。
> 核心结论：**Static Pod 走"文件→kubelet"这条旁路，不经过 apiserver**——这正是"集群还没起来时也能拉起控制面"的原因。

#### 3.4.3 容器健康检查

> [!note] 原文要点 1（必背，本节最重要）
> **1、Pod 通过两类方法检查容器健康状况：**
> - **一个是 LivenessProbe 探针，用于判断容器是否健康，告诉 kubelet 一个容器什么时候处于不健康状态。** **如果 LivenessProbe 探针探测到容器不健康，则 kubelet 删除该容器，并根据容器的重启策略做出处理。** **如果一个容器不包含 LivenessPobe 探针，那么 kubelet 认为该容器的 LivenessProbe 探针返回的值永远是 Success。**
> - **另一类是 ReadinessProbe 探针，用于判断容器是否启动完成，且准备接受请求。** **如果检测失败，则 Pod 的状态将被修改。** **Endpoint Controller 将从 Service 的 Endpoint 中删除包含该容器所在 Pod 的 IP 地址的 Endpoint 条目。**

> [!warning] 原文笔误
> 原文"**LivenessPobe**" 应为 **LivenessProbe**（少一个 r）。

> [!abstract] LivenessProbe vs ReadinessProbe（必背对比表，全书最高频考点之一）
> | 维度 | **LivenessProbe（存活探针）** | **ReadinessProbe（就绪探针）** |
> |---|---|---|
> | **回答的问题** | **容器还活着吗？**（是不是死/卡住了） | **容器能接客了吗？**（启动完了吗、能处理请求吗） |
> | **原文表述** | "**判断容器是否健康**" | "**判断容器是否启动完成，且准备接受请求**" |
> | **失败后果** | **kubelet 删除该容器**，然后**按 `restartPolicy` 处理** | **Pod 状态被修改（Ready=False）**，**Endpoint Controller 把该 Pod IP 从 Service 的 Endpoint 中删除** |
> | **容器会被重启吗** | ✅ **会**（这是它的核心作用） | ❌ **不会**——只是"摘流量" |
> | **影响 Service 流量吗** | 间接（重启期间不可用） | ✅ **直接**（从后端列表移除） |
> | **不配置时的默认行为** | **永远视为 Success**（原文明确） | **永远视为 Success**（现代默认如此） |
> | **典型场景** | 检测**死锁**（进程还在但不再工作） | 检测**启动中**（加载大缓存、预热）、**依赖未就绪** |
> | **典型实现** | 一个轻量的 `/healthz` HTTP 接口 | 一个检查下游依赖的 `/ready` 接口 |
> | **两者都配时** | 通常**就绪探针更宽松/更慢**（因为要先启动完），**存活探针要谨慎**（太敏感会导致反复重启） |

> [!note] 补充：三种探针实现方式（Handler）
> | 方式 | 配置 | 判定成功 | 适用 |
> |---|---|---|---|
> | **`exec`** | `exec: {command: ["cat", "/tmp/healthy"]}` | **命令退出码为 0** | 任意场景；**最通用** |
> | **`httpGet`** | `httpGet: {path: /healthz, port: 8080, httpHeaders: [...]}` | **HTTP 状态码 200–399** | **Web 服务首选** |
> | **`tcpSocket`** | `tcpSocket: {port: 3306}` | **TCP 连接能建立** | 数据库等非 HTTP 服务 |
> | **`grpc`**（1.24+ GA） | `grpc: {port: 2379}` | gRPC health 协议返回 SERVING | gRPC 服务 |

> [!note] 补充：探针配置字段速查表（必背）
> | 字段 | 默认值 | 说明 |
> |---|---|---|
> | **`initialDelaySeconds`** | **0** | **容器启动后等多久才开始第一次探测**（**最关键的字段**——启动慢的服务必须设，否则会被误杀） |
> | **`periodSeconds`** | **10** | 探测间隔 |
> | **`timeoutSeconds`** | **1** | 单次探测超时 |
> | **`successThreshold`** | **1** | 失败后连续成功几次才算恢复 |
> | **`failureThreshold`** | **3** | 连续失败几次才判定失败 |

```yaml
# 探针配置示例（补充）
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  containers:
  - name: nginx
    image: nginx:1.14
    livenessProbe:              # 存活：失败 → 杀容器 → 按 restartPolicy 重启
      httpGet:
        path: /healthz
        port: 8080
      initialDelaySeconds: 15   # 启动 15s 后才开始探（关键！）
      periodSeconds: 10
      timeoutSeconds: 1
      failureThreshold: 3
    readinessProbe:             # 就绪：失败 → 从 Service 摘除，不重启
      httpGet:
        path: /ready
        port: 8080
      initialDelaySeconds: 5
      periodSeconds: 5
      failureThreshold: 3
    startupProbe:               # 【现代新增】启动探针：成功前，另两个探针不生效
      httpGet:
        path: /healthz
        port: 8080
      failureThreshold: 30      # 最多允许 30 × 10s = 5 分钟启动时间
      periodSeconds: 10
```

> [!note] 深度解析：ReadinessProbe 摘流的完整链路（与 3.2.5 串起来）
> ```
> ReadinessProbe 连续失败 failureThreshold 次
>   → kubelet 把 Pod 的 status.conditions 中 Ready 置为 False
>   → 上报 apiserver
>   → Endpoints Controller 感知（3.2.5：监听 Pod 变化）
>   → 把该 Pod 的 IP 从 Endpoints 的 addresses 移到 notReadyAddresses
>   → kube-proxy 感知 Endpoints 变化（3.5）
>   → 更新 iptables/IPVS 规则，把该 Pod 从后端摘掉
>   → 结果：流量不再打到它，但 Pod 依然在运行（可继续排查）
> ```
> **这是"优雅摘除"的标准姿势**：**既不停服务，也不杀进程**，非常适合"**实例变慢/依赖抖动**"这类场景。

> [!note] 原文要点 2
> **2、** ⚠️ *（原文此处为空，无内容）*

> [!warning] 原文此处为空
> 原文 "**2、**" 后面**没有任何内容**（原文此处为空/未展开）。保留原样。

> [!warning] 易错点集合（探针）
> 1. **不配 LivenessProbe ≠ 不健康检测**：原文明确"**kubelet 认为返回永远是 Success**"。但**容器进程退出**时 kubelet 仍会**发现并重启**（那是容器级别的退出，不是探针的功劳）。**LivenessProbe 存在的意义是发现"进程还在但已经不工作"（死锁）**。
> 2. **`initialDelaySeconds` 设太小是新手第一大坑**：慢启动应用（JVM、大模型加载）会被 LivenessProbe 反复杀掉，陷入 **CrashLoopBackOff**。
>    **现代解法**：用 **`startupProbe`**（1.16 beta / 1.20 GA）——**启动探针成功前，liveness/readiness 都不生效**，完美解决慢启动。
> 3. **LivenessProbe 不要依赖外部服务**：如果探针去查数据库，**数据库一挂，所有 Pod 全部重启**，雪崩。**存活探针只应检查"自己有没有死锁"**。
> 4. **ReadinessProbe 失败不会重启 Pod**——这是与 LivenessProbe 最本质的区别，**不要记反**。

> [!warning] 版本演进
> **原文（1.3）只有 LivenessProbe 与 ReadinessProbe 两种**。现代新增 **`startupProbe`（启动探针）**（1.20 GA）。
> 三者的关系：**startupProbe 成功之前，livenessProbe 与 readinessProbe 都不会执行**。

#### 3.4.4 cAdvisor资源监控

> [!note] 原文要点（本节唯一一条，有内容）
> **1、自动查找所有在其所在节点上的容器，自动采集 CPU、内存、文件系统和网络使用的统计信息。**

> [!warning] 原文笔误
> 本节标题与 3.4 总纲中的原文写作 "**cAdviosr**"，应为 **cAdvisor**（Container Advisor）。

> [!note] 补充：cAdvisor 的定位
> | 维度 | 内容 |
> |---|---|
> | **是什么** | Google 开源的**容器资源监控工具**，**内嵌在 kubelet 里** |
> | **核心能力** | **自动发现**本节点上的所有容器，**自动采集**四类指标 |
> | **采集的指标（原文列举，必背）** | **① CPU；② 内存；③ 文件系统；④ 网络** |
> | **数据来源** | 主要是 Linux 的 **cgroups**（CPU/内存）与 **网络命名空间/网卡统计**（网络） |
> | **"自动"体现在哪** | **不需要给每个容器配任何东西**——cAdvisor 直接扫 cgroup 文件系统，容器一创建就能被发现 |
>
> **补充的指标细节**：除上述四类外，cAdvisor 还采集 **容器/节点的 uptime、进程数、磁盘 IO、TCP 连接数、OOM 事件**等。

> [!note] 补充：cAdvisor 在监控体系中的位置（1.3 vs 现代）
> | 时代 | 数据链路 |
> |---|---|
> | **1.3（原文）** | `cAdvisor`（4194 端口）→ **Heapster** → （存入 InfluxDB / 供 HPA 使用，见 1.4.7） |
> | **现代** | `cAdvisor` → **kubelet 的 `/metrics/cadvisor` 端点** → **Metrics Server**（供 `kubectl top` 与 HPA）／ **Prometheus**（供长期存储与告警） |
>
> ```
> 【1.3 时代】
> cAdvisor(:4194) ──▶ Heapster ──▶ HPA（1.4.7）+ 监控存储
>
> 【现代】
> cAdvisor(内嵌于 kubelet) ──▶ kubelet:10250/metrics/cadvisor ──▶ Metrics Server ──▶ HPA / kubectl top
>                                                              └─▶ Prometheus ──▶ Grafana / 告警
> ```

> [!warning] 版本演进（重要）
> - **1.3 时代 cAdvisor 有独立的 4194 端口**（`http://<node>:4194/` 可直接访问）。
> - **现代：cAdvisor 已完全并入 kubelet**，**4194 端口已移除**，指标通过 kubelet 的 **`/metrics/cadvisor`** 端点暴露（HTTPS，10250 端口，**需要认证与 RBAC 授权**）。
> - **Heapster 已被废弃移除**（1.11 起弃用，1.13 后不再维护），**取而代之的是 Metrics Server**。
> - **现代 cgroup v2 环境**下，cAdvisor 的指标口径与 cgroup v1 有差异（如内存 `working_set` 的计算），迁移时要留意。

> [!note] 补充：与 cAdvisor 相关的实用命令
> ```bash
> # 现代：查看节点与 Pod 的资源占用（依赖 Metrics Server）
> kubectl top node
> kubectl top pod -A
>
> # 现代：直接取 cAdvisor 原始指标（需认证，常通过 apiserver 的 Proxy API，见 3.1.2）
> kubectl get --raw /api/v1/nodes/<node>/proxy/metrics/cadvisor | grep container_cpu
>
> # 【1.3 时代的写法，供对照，现代已不可用】
> curl http://<node>:4194/metrics      # cAdvisor 独立端口
> curl http://<node>:10255/stats/      # kubelet 只读端口（已废弃）
> ```

> [!info] 建议复习原书图表：3.4.4 cAdvisor 监控架构图（原文此处应有示意图）
> 一句话概括：该图应画出 **kubelet 内的 cAdvisor 采集节点上所有容器的 CPU/内存/文件系统/网络指标，并向上汇报**。
> 核心结论：**监控是"内嵌在 kubelet"的，不需要在容器里装任何 agent**——这是容器监控与虚拟机监控的根本区别。

> [!question] 自测（3.4）
> 1. kubelet 的四大职责是什么？
> 2. kubelet 获取 Pod 清单的三种途径？各自的检查间隔？
> 3. 什么是 Static Pod？什么是 Mirror Pod？二者如何联动？Static Pod 存在的意义是什么？
> 4. 原文说"kubelet 监听 etcd"，这个说法准确吗？准确的说法是什么？
> 5. kubelet 创建 Pod 的步骤顺序是什么？
> 6. LivenessProbe 与 ReadinessProbe 失败后各自发生什么？**哪个会重启容器？**
> 7. `initialDelaySeconds` 设太小会怎样？现代怎么解决？
> 8. 不配置 LivenessProbe 时，kubelet 认为返回值是什么？
> 9. cAdvisor 采集哪四类指标？现代它的端口和位置发生了什么变化？

### 3.5 kube-proxy运行机制分析

> [!note] 原文要点 1
> **1、为了支持对集群的水平扩展、高可用性，Kubernetess 抽象出了 Service 的概念。** **Service 是对一组 Pod 的抽象，它会根据访问策略（如负载均衡）来访问这组 Pod。**

> [!note] 原文要点 2（必背）
> **2、Kubernetess 在创建服务时会为服务分配一个虚拟 IP，客户端通过这个虚拟 IP 访问服务，而服务则负责将请求转发到后端的 Pod 上。** **类似反向代理，但它的 IP 地址是虚拟的，并且部署和启停是受 Kubernetess 控制。**

> [!note] 核心考点：Service 与"反向代理"的异同（原文明确点出，必背）
> | 维度 | 传统反向代理（如 Nginx） | **Kubernetes Service** |
> |---|---|---|
> | **相同点** | 客户端访问一个入口，由它转发到后端 | ✅ 相同 |
> | **IP 是否真实** | **真实 IP**（挂在某台机器的网卡上） | ❌ **虚拟 IP**（不挂在任何网卡上，只存在于转发规则里） |
> | **部署位置** | 集中在某几台代理机上 | **分布在每个 Node 上**（由 kube-proxy 实现） |
> | **部署/启停谁控制** | 运维手工配 | **受 Kubernetes 控制**（原文原话） |
> | **后端发现** | 静态配置 upstream | **动态**（Label Selector + Endpoints Controller） |
> | **单点问题** | 有（代理机挂了就断） | **无**（每个 Node 都有自己的转发规则） |

> [!note] 原文要点 3（必背）
> **3、真正将 Service 的作用落实的是背后的 kube-proxy 服务进程。** **Service 本身是一个抽象概念。**
> **在 Kubernetess 的每个 Node 上都会运行一个 kube-proxy 服务进程，它可看做 Service 的透明代理兼负载均衡**，**其核心功能是将到某个 Service 的访问请求转发到后端的多个 Pod 实例上。**

> [!note] 核心结论（必背）
> **Service 只是一个 API 对象（etcd 里的一条记录），它本身不具备任何转发能力。**
> **真正干活的是每个 Node 上的 kube-proxy。** —— 没有 kube-proxy，Service 就是一个"死"的配置。

> [!note] 原文要点 4（本节最核心，必背）
> **4、对每个 TCP 类型的 Kubernetess Service，kube-proxy 都会在本地 Node 上建立一个 SocketServer 来负责接收请求，然后利用 Round Robin 算法发送到后端某个 Pod 端口上。** 
> **Kubernetess 也提供通过修改 service 的 `service.spec.sessionAffinity` 参数的值来实现会话保持特性的定向转发，如果设置的值为 `"ClientIP"`，则将来自同一个 ClientIP 的请求都转发到同一个后端 Pod 上。**

> [!warning] 版本演进（本节最关键的一条）
> **原文描述的是 kube-proxy 的 `userspace` 模式**（kube-proxy 进程自己开 SocketServer、自己做 Round Robin）。
> 这是 **1.3 的默认模式**，**现代早已改为 `iptables` 模式**（大规模集群用 `ipvs`）。**见下方对比表。**

> [!note] 补充：sessionAffinity（会话保持）
> | 取值 | 行为 | 默认 |
> |---|---|---|
> | **`None`** | 不保持，每次按负载均衡算法选后端 | ✅ **默认** |
> | **`ClientIP`** | **来自同一 ClientIP 的请求都转发到同一个后端 Pod** | 需显式设置 |
>
> ```yaml
> spec:
>   sessionAffinity: ClientIP
>   sessionAffinityConfig:
>     clientIP:
>       timeoutSeconds: 10800      # 会话保持时长，默认 10800（3 小时）
> ```
> **用途**：**有会话状态、又不方便做状态外置的老应用**。
> **代价**：**破坏了负载均衡的均匀性**——某些 IP 流量大就会把某个 Pod 压垮。**现代更推荐把 session 外置到 Redis，而不是用 sessionAffinity。**

> [!note] 原文要点 5：kube-proxy 实现细节（含子条目 ①）
> **5、kube-proxy 实现细节**
> **① 它通过查询和监听 API Server 中 Service 与 Endpoints 变化，为每个 Service 都创建一个服务代理对象，并自动同步。** **该对象是 kube-proxy 内部一种数据结构，它包含一个监听此服务的 SocketServer。** **此外，kube-proxy 内部也创建了一个负载均衡器，上面保存了 Service 对应到后端 Endpoint 列表的动态转发路由表，而具体的路由选择则取决于 Round Robin 以及 Service 的 Session 会话保持这两个特性。**

> [!warning] 原文笔误 / 缺失
> - 原文在 ① 之后还有一个孤立的 "**、**"（只有顿号，无内容）—— 原文此处残缺，保留说明。
> - 原文"**并自动不同**" 应为"**并自动同步**"（抽取错误）。

> [!note] 补充：kube-proxy 的两大内部数据结构
> | 结构 | 内容 | 作用 |
> |---|---|---|
> | **服务代理对象（service proxy object）** | 每个 Service 一个；**含一个 SocketServer（userspace 模式下监听本地端口）** | 接收发往该 Service 的流量 |
> | **负载均衡器（LoadBalancer）** | 保存 **Service → 后端 Endpoint 列表** 的**动态转发路由表** | 决定流量发往哪个 Pod |
>
> **路由选择的两个决定因素（原文明确）**：
> 1. **Round Robin（轮询）**
> 2. **Service 的 Session 会话保持（sessionAffinity）**

> [!note] 补充：kube-proxy 的三种模式对比（必背，高频考点）
> | 维度 | **userspace**（1.3 默认，原文所述） | **iptables**（现代默认） | **IPVS**（大规模推荐） |
> |---|---|---|---|
> | **工作位置** | **用户态**（kube-proxy 进程内） | **内核态**（netfilter） | **内核态**（IPVS/LVS） |
> | **机制** | kube-proxy 开 **SocketServer** 收请求，再转发 | kube-proxy **只写 iptables 规则**，内核直接 **DNAT** 转发 | kube-proxy 写 **IPVS 规则** |
> | **数据路径** | 内核 → **用户态 kube-proxy** → 内核（**两次上下文切换 + 拷贝**） | 全程内核，**不经过用户态** | 全程内核 |
> | **负载均衡算法** | **Round Robin** | **随机选择**（基于 iptables statistic 模块） | **rr / lc / dh / sh / sed / nq** 多种 |
> | **性能** | **最差** | 好 | **最好**（O(1) 查找，规则多时优势明显） |
> | **规则规模** | — | **随 Service 数线性增长**，Service 上千后匹配变慢 | **哈希表，规模无关** |
> | **失败重试** | ✅ 能（用户态知道后端是否可用，可换一个重试） | ❌ 不能（内核直接 DNAT，后端挂了连接就失败） | ✅ 能（有健康检查与重试） |
> | **会话保持** | `sessionAffinity: ClientIP` | 同左（用 iptables recent 模块） | 同左（IPVS 的 sh 算法） |
> | **引入版本** | 最早 | 1.2 | 1.8 GA |
>
> **演进原因**：userspace 模式**每次请求都要经过用户态**，开销大；iptables 把转发下沉到内核，**性能提升明显**。

> [!note] 补充：iptables 模式下的 Service 访问链路（必背，现代默认路径）
> ```
> ① 集群内客户端 Pod 访问  10.254.12.34:80（ClusterIP:Port）
>      ↓
> ② 数据包从容器的 eth0 发出（在 Pod 的 net namespace 里）
>      ↓
> ③ 经 veth 设备对 → 到达 Node 的网桥（cni0/docker0）→ 进入 Node 的 net namespace
>      ↓  （3.7.2.2 Veth 设备对；3.7.1 IP-per-Pod）
> ④ 命中 kube-proxy 写入的 iptables 规则：
>      -A KUBE-SERVICES -d 10.254.12.34/32 -p tcp --dport 80 -j KUBE-SVC-XXXX
>      ↓
> ⑤ KUBE-SVC-XXXX 链按概率随机跳到某条 KUBE-SEP-YYYY
>      -A KUBE-SVC-XXXX -m statistic --mode random --probability 0.333 -j KUBE-SEP-A
>      -A KUBE-SVC-XXXX -m statistic --mode random --probability 0.5   -j KUBE-SEP-B
>      -A KUBE-SVC-XXXX -j KUBE-SEP-C
>      ↓
> ⑥ KUBE-SEP-YYYY 链做 DNAT：目标地址改成后端 Pod IP
>      -A KUBE-SEP-A -p tcp -j DNAT --to-destination 172.17.0.2:80
>      ↓
> ⑦ 路由 → 经网桥/veth（同节点）或经 Flannel VXLAN 隧道（跨节点，2.1.7）
>      ↓
> ⑧ 到达目标 Pod
> ```
> **一句话**：**ClusterIP 是"只存在于 iptables 规则里的虚拟地址"，iptables 的 DNAT 把它翻译成真实 Pod IP。**

```bash
# 在节点上查看 kube-proxy 写的规则（补充）
iptables -t nat -L -n | grep -A5 KUBE-SERVICES
iptables -t nat -S | grep KUBE-SVC
ipvsadm -Ln              # IPVS 模式下查看
```

> [!note] 补充：kube-proxy 在集群中的部署形态
> | 项目 | 说明 |
> |---|---|
> | **部署方式（现代）** | **DaemonSet**（每个 Node 上一个 Pod），1.3 时代多为**节点上的 systemd 服务**（见 2.1.2） |
> | **需要特权** | 需要 **`NET_ADMIN` capability** 才能改 iptables/IPVS 规则 |
> | **无状态** | 它只是"**翻译器**"——重启后重新从 apiserver 拉 Service/Endpoints 重建规则 |
> | **挂了会怎样** | **已有连接不受影响**（规则已在内核里）；**但新的 Service/Endpoints 变化不会被同步** |
> | **只处理 TCP/UDP** | 原文强调"**每个 TCP 类型的 Service**"；现代也支持 SCTP |

> [!warning] 版本演进汇总（3.5）
> | 原文（1.3） | 现代 |
> |---|---|
> | **userspace 模式 + SocketServer + Round Robin** | **iptables 模式（默认）/ IPVS 模式** |
> | Service 抽象由 kube-proxy 以用户态代理实现 | 由**内核 netfilter/IPVS** 实现 |
> | `sessionAffinity: ClientIP` 是主要的会话保持手段 | 仍在，但**会话保持更多在 Ingress/Gateway 层**（cookie-based）实现 |
> | kube-proxy 是节点上的独立进程（systemd） | 以 **DaemonSet** 运行 |
> | 只支持 TCP 类型 | 支持 **TCP / UDP / SCTP** |

> [!info] 建议复习原书图表：3.5 kube-proxy 转发示意图（原文此处应有示意图）
> 一句话概括：该图应画出 **客户端请求 → Service 的虚拟 ClusterIP → Node 上的 kube-proxy（SocketServer / iptables）→ 后端某个 Pod**。
> 核心结论：**每个 Node 上都有完整的一份转发规则**，所以**任何节点都能作为"入口"转发到任意 Pod**——这是 Service 无单点故障的原因。

> [!question] 自测（3.5）
> 1. Service 与 kube-proxy 的关系？"Service 本身只是抽象概念"是什么意思？
> 2. Service 与传统反向代理（Nginx）的相同点与不同点？
> 3. 1.3 的 kube-proxy 用什么算法转发？会话保持怎么配？
> 4. userspace / iptables / IPVS 三种模式的数据路径差异？为什么 userspace 被淘汰？
> 5. iptables 模式下 ClusterIP 是怎么变成 Pod IP 的？（说出 DNAT 这条链路）
> 6. kube-proxy 挂了，已有连接会断吗？为什么？
> 7. 为什么"每个 Node 上都有 kube-proxy"能让 Service 无单点故障？

### 3.6 深入分析集群安全机制

> [!note] 原文要点（本节总纲）
> **1、Kubernetess 使用一系列机制实现集群的安全控制，其中包括 API Server 的认证授权、准入控制机制以及保护敏感信息的 Secret 机制等。** **集群安全性必须考虑如下几个目标：** ⚠️ *（原文列举项未展开）*

> [!warning] 原文此处未展开
> 原文"**集群安全性必须考虑如下几个目标：**"之后**没有内容**（原文此处为空/未展开）。下方为结构化补充。

> [!note] 补充：集群安全性的目标（原文"几个目标"的补充）
> | 目标 | 说明 | 对应机制 |
> |---|---|---|
> | **① 身份可识别（认证）** | 每个请求都要能确认"你是谁" | 3.6.1 |
> | **② 权限可控制（授权）** | 确认"你能不能做这件事" | 3.6.2 |
> | **③ 请求可校验/改写（准入）** | 确认"这件事做得对不对、要不要补充默认值" | 3.6.3 |
> | **④ 组件身份可证明** | Pod 里的进程也要有身份 | 3.6.4 Service Account |
> | **⑤ 敏感信息可保护** | 密钥、凭证不能明文散落 | 3.6.5 Secret |
> | **⑥ 通信可加密** | 组件间通信防窃听/篡改 | 2.1.3 的 CA 双向认证（mTLS） |
> | **⑦ 租户可隔离** | 多租户互不干扰 | 1.4.11 Namespace + 3.2.3 ResourceQuota |
> | **⑧ 容器权限可限制** | 容器不能随意拿到宿主机权限 | Admission（现代为 Pod Security Admission / PSP） |

> [!abstract] 三道门（本节骨架，必背）
> ```
> 请求 ──▶ 【1. 认证 Authentication】你是谁？──▶ 失败 401
>       ──▶ 【2. 授权 Authorization】你能不能做？──▶ 失败 403
>       ──▶ 【3. 准入控制 Admission Control】做得对不对？要改吗？──▶ 失败 拒绝
>       ──▶ 写入 etcd
> ```
> **注意顺序不能颠倒**：先认证（得知道你是谁，才能判断你的权限），再授权，最后准入（准入能看到"这个用户是谁"，可以做更细的判断）。

#### 3.6.1 API Server认证

> [!note] 原文要点（必背）
> **1、Kubernetess 集群中所有资源的访问和变更都通过 Kubernetess API Server 的 REST API 实现。** **Kubernetess 提供三种级别的客户端身份认证方式：** ⚠️ *（原文列举项未展开）*

> [!warning] 原文此处未展开
> 原文"**提供三种级别的客户端身份认证方式：**"之后**没有列出这三种方式**（原文此处为空/未展开）。
> **本笔记不臆造原文清单**，但结合 2.1.3（CA 双向认证 / HTTP BASE / TOKEN）与 Kubernetes 1.3 的历史事实，这三种通常是：**① HTTPS 证书认证（CA 双向）；② HTTP Token 认证；③ HTTP Base 认证**。⚠️ **这是基于历史版本的推断，非原文内容。**

> [!note] 补充：三种认证方式对比
> | 方式 | 原理 | 配置参数 | 优点 | 缺点 |
> |---|---|---|---|---|
> | **① HTTPS 证书认证（X.509 双向）** | 客户端出示由集群 CA 签发的证书，apiserver 用 `ca.crt` 验证 | `--client-ca-file`（服务端）<br>`--kubeconfig` 里配客户端证书 | **最强**：双向验证、可吊销、无明文密码 | 证书管理（签发/轮换）繁琐 |
> | **② HTTP Token 认证** | 请求头带 `Authorization: Bearer <token>` | `--token-auth-file`（静态 token 文件） | 简单 | ⚠️ **静态 token 永不过期、不能单独吊销**；文件改动需重启 apiserver |
> | **③ HTTP Base 认证** | 请求头带 `Authorization: Basic base64(user:pass)` | `--basic-auth-file` | 最简单 | ⚠️ **Base64 不是加密**；密码明文存文件；**1.19 已移除** |

> [!note] 补充：认证通过后得到什么
> - 认证成功 → apiserver 得到请求的 **用户名（username）、UID、所属组（groups）**。
> - **注意**：Kubernetes **没有"用户"资源对象**——**用户是外部概念**，由认证方式决定（证书里的 CN 就是用户名，O 就是组）。
> - 这些信息会传给**授权环节**（3.6.2），用作 ABAC/RBAC 的判断依据。
> - **内置的特殊用户**：`system:anonymous`（未认证请求）、`system:unauthenticated`、`system:masters`（属该组则**绕过所有授权检查**，即超级管理员）。
> - **内置的特殊组**：`system:authenticated`（所有已认证用户）。

> [!note] 补充：现代认证方式（演进）
> | 方式 | 说明 |
> |---|---|
> | **X.509 客户端证书** | 仍在广泛使用（kubeadm 默认） |
> | **ServiceAccount Token** | Pod 内进程使用（3.6.4）；**1.21+ 支持有时限的 bound token** |
> | **OIDC / OpenID Connect** | **对接企业身份系统**（Keycloak、Okta、Azure AD），**现代生产推荐** |
> | **Webhook Token Authentication** | 把 token 交给外部服务验证 |
> | **Bootstrap Token** | 仅用于 `kubeadm join` 引导 |
> | **❌ Static token file / Basic auth** | **不推荐 / 已移除** |

> [!warning] 版本演进
> - **`--basic-auth-file`（HTTP Base）已在 Kubernetes 1.19 移除**；
> - **静态 token 文件仍存在但强烈不推荐**（无过期、无吊销）；
> - 现代集群**必须启用匿名认证关闭**（`--anonymous-auth=false`）或至少用 RBAC 严格限制 `system:anonymous` 的权限——**否则未认证请求可能读到集群信息**。

#### 3.6.2 API Server授权

> [!note] 原文要点 1
> **1、API Server 目前支持以下几种授权策略：** ⚠️ *（原文列举项未展开）*

> [!warning] 原文此处未展开
> 原文"**支持以下几种授权策略：**"之后**没有列出**（原文此处为空/未展开）。但**要点 2 紧接着给出了三种：AlwaysDeny、AlwaysAllow、ABAC**，可据此还原。

> [!note] 原文要点 2（必背）
> **2、`AlwaysDeny` 表示拒绝所有的请求，该配置一般用于测试；`AlwaysAllow` 接收所有请求，不需要授权的话，可使用，是 Kubernetess 默认配置；`ABAC` 基于属性的访问机制，表示使用用户配置的授权规则去匹配用户的请求。**

> [!note] 核心考点：三种授权策略对比（必背）
> | 策略 | 行为 | 用途 | 是否默认（1.3） |
> |---|---|---|---|
> | **`AlwaysDeny`** | **拒绝所有请求** | **一般用于测试**（原文原话） | ❌ |
> | **`AlwaysAllow`** | **接收所有请求** | "**不需要授权的话，可使用**"（原文原话） | ✅ **是 1.3 的默认配置** |
> | **`ABAC`** | **基于属性的访问控制**：用**用户配置的授权规则**去匹配请求 | 生产按规则授权 | ❌（需显式指定） |
>
> ⚠️ **重点**：**1.3 的默认授权策略是 `AlwaysAllow`**——意味着**只要通过了认证（甚至不需要认证，走 8080 端口），就能对集群做任何事**。这是 1.3 时代的重大安全隐患，**现代默认已改为更严格的策略**。

> [!note] 原文要点 3：ABAC 的四个基本属性
> **3、`ABAC` 有四个基本属性：** ⚠️ *（原文列举项未展开）*

> [!warning] 原文此处未展开
> 原文"**ABAC 有四个基本属性：**"之后**没有列出这四个属性**（原文此处为空/未展开）。
> 结合下文"**当启用 ABAC 时……授权策略文件里的每一行都是一个 Map 类型的 JSON 对象**"以及 Kubernetes 1.3 的实际实现，这四个属性是：
> **① 用户（`user`，字符串）；② 组（`group`，字符串）；③ 只读标志（`readonly`，布尔）；④ 资源（`resource`，字符串）**。
> ⚠️ **注意：这是基于历史版本的推断，非原文内容**，复习时请以原书为准。

> [!note] 补充：ABAC 四属性速查
> | 属性 | 类型 | 含义 | 示例 |
> |---|---|---|---|
> | **`user`** | 字符串 | 用户名（来自认证阶段） | `"alice"` |
> | **`group`** | 字符串 | 用户组 | `"dev"` |
> | **`readonly`** | 布尔 | 是否只允许读操作 | `true`（只读）/ `false`（可写） |
> | **`resource`** | 字符串 | 资源类型 | `"pods"`、`"services"` |
>
> **早期实现还有** `namespace`（命名空间）与 `apiGroup`（API 组）两个可选属性（随版本演进加入）。

> [!note] 原文要点 4：ABAC 策略文件与匹配规则（本节最长的原文，必背）
> **当启用 ABAC 时，需要指定授权策略文件的路径和名字（`--authorization_policy_file=SOME_FILENAME`）**，**授权策略文件里的每一行都是一个 Map 类型的 JSON 对象，被称为授权策略对象**，**设置授权策略对象中如下属性来确定具体授权行为：**
> **当 API Server 接收到请求后，会读取该请求中的数据，生成一个"访问策略对象"，如果该请求中不带某些属性，则这些属性的值将根据属性类型的不同，设置不同的默认值：串类型的属性设置一个空字符串；为布尔类型的属性设置 false；为数值类型的属性设置 0。** 
> **然后用这个访问策略对象和授权策略文件中的逐条对比，如果至少一个策略对象匹配上，则该请求被鉴权通过，否则终止 API 调用流程，并返回客户端错误码。**

> [!note] 核心考点：ABAC 的匹配算法（逐步拆解，必背）
> ```
> ① apiserver 收到请求，从中提取属性，生成【访问策略对象】
>      - 请求中缺失的属性按类型补默认值：
>          字符串 → ""（空字符串）
>          布尔   → false
>          数值   → 0
> ② 逐条读取【授权策略文件】中的【授权策略对象】（每行一个 JSON）
> ③ 比较：访问策略对象 与 每条授权策略对象
> ④ 判定：
>      - 至少一个策略对象匹配 → 【鉴权通过】，继续往下走（准入控制）
>      - 一条都没匹配上        → 【终止 API 调用流程】，返回客户端错误码（403 Forbidden）
> ```
> **注意"缺省值"规则的意义**：策略文件里**没写的属性**，会被当成"**不限制**"（因为空串/0/false 会与请求的对应属性匹配）。所以**一条空白策略 `{}` 会匹配所有请求**——这是 ABAC 的常见误配置陷阱。

```jsonc
// ABAC 授权策略文件示例（每行一个 JSON 对象，补充）
{"apiVersion": "abac.authorization.kubernetes.io/v1beta1", "kind": "Policy", "spec": {"user": "alice", "namespace": "dev", "resource": "pods", "readonly": true}}
{"apiVersion": "abac.authorization.kubernetes.io/v1beta1", "kind": "Policy", "spec": {"user": "bob",   "namespace": "*",    "resource": "*",     "readonly": false}}
{"apiVersion": "abac.authorization.kubernetes.io/v1beta1", "kind": "Policy", "spec": {"group": "system:authenticated", "readonly": true, "resource": "services"}}
```

> [!warning] 原文笔误 / 参数写法
> 原文写作 **`--authorization_policy_file`**（下划线），**标准写法为 `--authorization-policy-file`**（连字符）。**（1.3 时代部分文档两种写法都出现过）**

> [!warning] 版本演进（3.6.2 是"最过时"的一节）
> | 原文（1.3） | 现代 |
> |---|---|
> | 默认授权策略 **AlwaysAllow** | 现代 kubeadm 默认为 **`RBAC`（配合 Node 授权器）** |
> | 主要讲 **ABAC** | **ABAC 已被弃用且不推荐** |
> | `--authorization-policy-file`（ABAC 策略文件） | 现代参数名 `--authorization-policy-file` 仍在但很少用；主流是 `--authorization-mode=RBAC,Node` |
> | 策略改动需重启 apiserver | **RBAC 通过 API 对象（Role/ClusterRole/RoleBinding）管理，可动态修改、无需重启** |
>
> **为什么 ABAC 被淘汰**：**策略是文件，改一次要重启 apiserver**，且在**多 Master 环境下要手工同步文件**——运维灾难。**RBAC 把这些变成了集群内的 API 对象，可版本管理、可动态生效。**

> [!note] 补充：现代授权模式速查（必知）
> | 模式 | 说明 |
> |---|---|
> | **`RBAC`**（Role-Based Access Control） | **基于角色的访问控制**，现代标准。核心对象：**Role / ClusterRole**（定义权限）、**RoleBinding / ClusterRoleBinding**（把角色绑给用户/组/ServiceAccount） |
> | **`Node`** | 专门授权 **kubelet** 能对 Pod/Node/Secret 等做它该做的事 |
> | **`Webhook`** | 把授权决策交给外部服务 |
> | **`ABAC`** | 基于属性，**已不推荐** |
> | **`AlwaysAllow` / `AlwaysDeny`** | 仅测试用 |
>
> **RBAC 的四个关键概念（必背）**：
> ```
> Role（Namespace 级）/ ClusterRole（集群级）   ← 定义"能做什么"（rules: apiGroups, resources, verbs）
>           ↕ 绑定
> RoleBinding / ClusterRoleBinding              ← 定义"谁能做"（subjects: User / Group / ServiceAccount）
> ```
> **verbs 常用值**：`get`、`list`、`watch`、`create`、`update`、`patch`、`delete`、`deletecollection`。

> [!question] 自测（3.6.1 / 3.6.2）
> 1. 认证、授权、准入控制三者的顺序？各自回答什么问题？
> 2. 1.3 的三种认证方式是什么？HTTP Base 有什么致命弱点？
> 3. 三种授权策略各自的行为？**1.3 的默认策略是哪个？它意味着什么风险？**
> 4. ABAC 的四个基本属性是什么？
> 5. ABAC 的匹配算法：请求中缺失的属性补什么默认值？匹配上/没匹配上各怎样？
> 6. 为什么说"一条空白策略 `{}` 会匹配所有请求"？
> 7. ABAC 为什么被 RBAC 取代？RBAC 的四个核心对象是什么？

#### 3.6.3 Admission Control注入控制

> [!warning] 原文笔误
> 节标题原文写作 **"Admission Control注入控制"**，应为 **Admission Control 准入控制**（"注入"是 OCR/抽取错误）。
> 下文中还有 **"Adminission Control"**（多一个 i）的写法，一并标注。

> [!note] 原文要点 1（必背）
> **1、通过认证和授权后，客户端调用请求还需要通过 Adminission Control 所控制的一个"准入控制链"的层层考验。**

> [!warning] 原文笔误
> 原文"**Adminission Control**" 应为 **Admission Control**。

> [!note] 原文要点 2（必背）
> **2、它配置一个准入控制器的列表，发送给 API Server 的任何请求都需要通过列表中每个准入控制器的检查，检查不通过，则 API Server 拒绝此调用请求。** **当前可配置的准入控制器** ⚠️ *（原文列举项未展开）*

> [!warning] 原文此处未展开
> 原文"**当前可配置的准入控制器**"之后**没有列出清单**（原文此处为空/未展开）。下方为结构化补充。

> [!note] 核心考点：准入控制的三条规则
> | 规则 | 说明 |
> |---|---|
> | **① 位置** | 在**认证、授权之后**，**写入 etcd 之前** |
> | **② 形式** | 一个**准入控制器列表（链）**，**每个**都要通过 |
> | **③ 失败后果** | **任何一个不通过 → apiserver 直接拒绝该请求** |
>
> **与授权的区别（易混，必背）**：
> | 维度 | 授权（Authorization，3.6.2） | 准入控制（Admission Control，3.6.3） |
> |---|---|---|
> | 回答的问题 | **"你有没有权限做这件事"** | **"这件事做得对不对 / 要不要改写 / 要不要设默认值"** |
> | 依据 | 用户身份 + 请求动词与资源 | **请求内容本身**（如资源是否超配额、namespace 是否存在） |
> | 典型实现 | ABAC / **RBAC** | ResourceQuota / LimitRanger / NamespaceLifecycle / ServiceAccount |
> | 能否改写请求 | ❌ 不能 | ✅ **能**（Mutating 类型可以注入默认值、注入 sidecar） |
> | 失败码 | 403 Forbidden | 4xx（带具体拒绝原因） |

> [!note] 补充：常见的准入控制器清单（1.3 时代 + 现代）
> | 准入控制器 | 作用 | 涉及章节 |
> |---|---|---|
> | **`NamespaceLifecycle`** | ① 阻止向不存在的 Namespace 创建资源；② **阻止向 Terminating 状态的 Namespace 创建资源**；③ 保护 default/kube-system 不被删除 | **3.2.4**（原文明确提到） |
> | **`LimitRanger`** | 给 Pod/Container 设**默认资源限额**、校验 `max`/`min` | **3.2.3**（原文明确提到） |
> | **`ResourceQuota`** | 校验 Namespace 级**总量配额**是否超额 | **3.2.3**（原文明确提到） |
> | **`ServiceAccount`** | 给 Pod 自动挂载 **ServiceAccount Token** | **3.6.4** |
> | **`SecurityContextDeny`** | 禁止设置特权容器（1.3 时代） | — |
> | **`AlwaysAdmit`** | 全部通过（仅测试） | — |
> | **`AlwaysDeny`** | 全部拒绝（仅测试） | — |
> | **`AlwaysPullImages`** | 强制每次都拉镜像 | — |
> | **`DenyEscalatingExec`** | 禁止在特权容器里 exec/attach | — |
> | **`NodeRestriction`**（现代） | 限制 kubelet 只能改自己的 Node 与自己的 Pod | 现代默认启用 |
> | **`PodSecurity`**（现代，1.25 GA） | **容器安全标准**（privileged / baseline / restricted） | 取代了已移除的 PodSecurityPolicy |
> | **`MutatingAdmissionWebhook`** / **`ValidatingAdmissionWebhook`**（现代） | 允许**用户自定义**准入逻辑（如自动注入 Istio sidecar） | 现代扩展主力 |

> [!note] 补充：现代准入控制的两个阶段
> ```
> 请求
>   ↓
> 【阶段 1：Mutating（改写）】可以修改请求对象
>      - 注入默认 ServiceAccount
>      - 注入 sidecar 容器（Istio）
>      - 填充默认值
>   ↓
> 【对象结构校验】
>   ↓
> 【阶段 2：Validating（校验）】只读，不能改
>      - ResourceQuota 校验
>      - PodSecurity 校验
>   ↓
> 写入 etcd
> ```
> ⚠️ **原文（1.3）没有 Mutating/Validating 两阶段之分**，只有一个扁平的"准入控制链"，且**按顺序依次执行**（因此顺序很重要）。

> [!warning] 版本演进
> - 1.3 时代用 **`--admission-control=<逗号分隔列表>`** 配置；**现代改为 `--enable-admission-plugins` / `--disable-admission-plugins`**。
> - 现代**默认启用的插件集**与 1.3 差异很大（如 `PodSecurityPolicy` 已在 **1.25 移除**，由 `PodSecurity` 取代）。
> - 现代大量使用 **Admission Webhook**（尤其是 `MutatingAdmissionWebhook`），这是 **Istio sidecar 自动注入**、**OPA/Gatekeeper 策略校验**的实现基础。

#### 3.6.4 Service Account

> [!note] 原文要点 1（必背）
> **1、它也是一种账号，但并不是给 Kubernetess 的集群的用户使用的，而是给运行在 Pod 里的进程用的，它为 Pod 里的进程提供必要的身份证明。**

> [!note] 核心考点：两种"账号"的对比（必背）
> | 维度 | **普通用户账号（User Account）** | **Service Account** |
> |---|---|---|
> | **给谁用** | **人**（集群的用户：管理员、开发者） | **Pod 里的进程**（原文原话） |
> | **是否存在为资源对象** | ❌ **不存在**（K8s 没有 User 资源，用户由外部系统管理） | ✅ **存在**，是 Namespace 级的资源对象 |
> | **作用** | 供人通过 kubectl / API 操作集群 | **为 Pod 里的进程提供身份证明**（原文原话） |
> | **典型场景** | 运维人员执行 kubectl | 应用调用 Kubernetes API（如自己管 Pod）、CI/CD |
>
> **一句话**：**User Account 是给人用的，Service Account 是给程序用的。**

> [!note] 原文要点 2（必背）
> **2、使用一种类似 HTTP token 的新的认证方式：Service Account Auth**，**Pod 中的客户端调用 kubernetess API 的时候，在 HTTP Header 中传递了一个 Token 字符串，类似 HTTP token 认证，但不同。**

> [!note] 深度解析："类似 HTTP token 认证，但不同"（原文强调的差异）
> | 对比 | 普通 HTTP Token 认证（3.6.1） | **Service Account Auth** |
> |---|---|---|
> | **Token 从哪来** | 管理员**手工写在文件里**（`--token-auth-file`） | **由系统自动生成**（Token Controller 用 API Server 私钥签发 JWT） |
> | **存在形式** | 集群外的静态文件 | **集群内的 [[Secret]] 对象**（3.6.5） |
> | **如何到达 Pod** | 无（要手工配） | **自动挂载**到 Pod 的 `/var/run/secrets/kubernetes.io/serviceaccount/token` |
> | **有效期** | **永久**（静态 token） | 1.3 时代**永久**；**现代有时限（1h）并自动轮换** |
> | **能否吊销** | ❌ | ✅ 删除 Secret 即可 |
> | **携带方式** | `Authorization: Bearer <token>` | **相同**（所以原文说"类似"） |

> [!note] 原文要点 3
> **3、** ⚠️ *（原文此处为空，无内容）*

> [!warning] 原文此处为空
> 原文 "**3、**" 后面**没有任何内容**（原文此处为空/未展开）。保留原样。

> [!note] 原文要点 4：实现（本节信息量最大，必背）
> **4、实现**
> **Controller Manager 创建了 Service Account Controller 和 Token Controller 两个安全相关控制器。** 
> - **前者监听 Service Account 和 Namespace 事件，如果一个 Namespace 没有 default Service Account，那么 Service Account Controller 就会为该 Namespace 创建一个默认 default 的 Service Account。**
> - **如果 Controller manager 进程启动时指定了 API Server 私钥，那么 Controller Manager 会创建 Token Controller。** 
> **它会监听 Service Account 事件，如果发现新创建的 Service Account 没有 Service Account Secret，则会用 API Server 私钥创建一个 Token（JWT Token），并用该 Token、CA 证书以及 Namespace 名称等三个信息产生一个新的 Secret 对象，然后放入刚才的 Service Account 中；如果监听的是删除事件，则自动删除与该 Service Account 相关的所有 Secret。**

> [!note] 核心考点：两个控制器 + 一条生成链（必背）
> | 控制器 | 职责 |
> |---|---|
> | **Service Account Controller** | 监听 SA 与 Namespace 事件；**若某 Namespace 没有 default SA，就为它创建一个名为 `default` 的 SA** |
> | **Token Controller** | 监听 SA 事件；**为新 SA 生成 Token 与 Secret**；**SA 被删时删掉相关 Secret** |
>
> **Token 生成的三要素（原文原话，必背）**：
> ```
> ① Token（JWT Token，用 API Server 私钥签名）
> ② CA 证书
> ③ Namespace 名称
>         ↓ 三者组合
> 产生一个新的 Secret 对象 → 放入该 Service Account
> ```
>
> ```
> 新建 Namespace
>   → ServiceAccount Controller：创建 default SA
>   → Token Controller：发现该 SA 没有 Secret
>        → 用 apiserver 私钥签一个 JWT
>        → 组合 [Token + CA证书 + Namespace名] → 生成 Secret
>        → 挂到该 SA 上
>   → ServiceAccount 准入控制器：Pod 创建时把该 SA 的 token 挂载进去
>   → Pod 内容器可从 /var/run/secrets/kubernetes.io/serviceaccount/token 读到
> ```

> [!note] 补充：ServiceAccount 的字段与默认挂载
> ```yaml
> apiVersion: v1
> kind: ServiceAccount
> metadata:
>   name: default
>   namespace: dev
> secrets:
> - name: default-token-xxxxx       # 1.24 之前会自动生成并列出
> ```
>
> **Pod 内自动挂载的三个文件（默认路径 `/var/run/secrets/kubernetes.io/serviceaccount/`）**：
> | 文件 | 内容 |
> |---|---|
> | **`token`** | JWT Token（调用 API 时在 Header 里带） |
> | **`ca.crt`** | 集群 CA 证书（用于验证 apiserver） |
> | **`namespace`** | 当前 Namespace 名 |
>
> ```bash
> # Pod 内调用 Kubernetes API 示例（补充）
> TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)
> curl --cacert /var/run/secrets/kubernetes.io/serviceaccount/ca.crt \
>      -H "Authorization: Bearer $TOKEN" \
>      https://${KUBERNETES_SERVICE_HOST}:${KUBERNETES_SERVICE_PORT}/api/v1/namespaces/default/pods
> ```
> **另外，Pod 里会自动注入两个环境变量**：`KUBERNETES_SERVICE_HOST`、`KUBERNETES_SERVICE_PORT`。

> [!note] 补充：如何使用自定义 ServiceAccount + RBAC（现代标准做法）
> ```yaml
> apiVersion: v1
> kind: ServiceAccount
> metadata:
>   name: myapp-sa
>   namespace: dev
> ---
> apiVersion: rbac.authorization.k8s.io/v1
> kind: Role
> metadata:
>   name: pod-reader
>   namespace: dev
> rules:
> - apiGroups: [""]
>   resources: ["pods"]
>   verbs: ["get", "list", "watch"]
> ---
> apiVersion: rbac.authorization.k8s.io/v1
> kind: RoleBinding
> metadata:
>   name: myapp-read-pods
>   namespace: dev
> subjects:
> - kind: ServiceAccount
>   name: myapp-sa
>   namespace: dev
> roleRef:
>   kind: Role
>   name: pod-reader
>   apiGroup: rbac.authorization.k8s.io
> ---
> # Pod 里指定用这个 SA
> spec:
>   serviceAccountName: myapp-sa
>   # automountServiceAccountToken: false   # 不需要访问 API 时建议关掉（安全最佳实践）
> ```

> [!warning] 版本演进（重要）
> | 原文（1.3） | 现代 |
> |---|---|
> | SA 的 Token 存放在 **自动创建的 Secret** 里 | **1.24 起不再自动创建该 Secret**（`LegacyServiceAccountTokenNoAutoGeneration`）；改为**按需通过 `TokenRequest` API 申请** |
> | Token **无过期时间**（长期有效） | **1.21+ 默认使用"bound token"，默认 1 小时过期，kubelet 自动轮换** |
> | Pod 默认自动挂载 token | 仍然默认挂载，但**推荐对不需要的 Pod 设 `automountServiceAccountToken: false`** |
> | 权限靠 ABAC | 靠 **[[RBAC]]**（Role/ClusterRole + RoleBinding） |
>
> **安全提示**：**默认 SA 的权限默认是空的**（1.3 时代若用 AlwaysAllow 则等于全开）。**绝不要给 `system:serviceaccounts` 组过宽的权限**，否则**任一 Pod 沦陷 = 整个集群沦陷**。

#### 3.6.5 Secret私密凭据

> [!warning] 原文此处为空
> 原文 3.6.5 下只有 "**1、**"，**后面没有任何内容**（原文此处为空/未展开）。
> **本笔记保留编号，不臆造原文内容**；下方全部为结构化补充。

> [!note] 补充：Secret 是什么
> | 维度 | 内容 |
> |---|---|
> | **是什么** | 用于**保存敏感信息**的资源对象（原文称"**私密凭据**"）：密码、Token、密钥、证书 |
> | **解决什么问题** | **避免把敏感信息写进镜像或 Pod 定义**——镜像里的密码会被任何人 `docker pull` 后看到 |
> | **与 ConfigMap 的区别** | ConfigMap 存**非敏感**配置；Secret 存**敏感**配置（**且默认 base64 编码、可设加密**） |
> | **存储位置** | **etcd**（与所有资源对象一样，1.4 原文："**保存到 etcd 中持久化存储**"） |
> | **⚠️ 重要提醒** | **base64 不是加密！** 它只是编码，`echo xxx | base64 -d` 就能还原。**真正的安全要靠 etcd 静态加密（`EncryptionConfiguration`）与 RBAC 限制访问** |
>
> **Secret 的三种消费方式**：
> | 方式 | 配置 | 特点 |
> |---|---|---|
> | **① 作为 Volume 挂载**（推荐） | `volumes[].secret.secretName` → 容器内是文件 | **可动态更新**（kubelet 会同步）；不出现在环境变量里，**更安全** |
> | **② 作为环境变量** | `env[].valueFrom.secretKeyRef` | 简单；但**会出现在 `/proc/<pid>/environ`、`kubectl describe` 中**，易泄漏 |
> | **③ 供 kubelet 拉私有镜像** | `imagePullSecrets` | 私有镜像仓库凭证 |

```yaml
# 创建 Secret（补充）
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
  namespace: dev
type: Opaque                      # 通用类型
data:                             # 注意：这里必须是 base64 编码后的值
  username: YWRtaW4=              # echo -n 'admin' | base64
  password: cGFzc3dvcmQxMjM=      # echo -n 'password123' | base64
# 也可以用 stringData（明文，apiserver 会自动编码，仅写入时用）
# stringData:
#   username: admin
#   password: password123
---
# 消费方式 ①：作为 Volume 挂载（推荐）
spec:
  containers:
  - name: app
    volumeMounts:
    - name: creds
      mountPath: /etc/creds
      readOnly: true
  volumes:
  - name: creds
    secret:
      secretName: db-secret
      # items: 可只挂载部分 key
      # defaultMode: 0400
---
# 消费方式 ②：作为环境变量
    env:
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: password
```

> [!note] 补充：Secret 的常见类型
> | type | 用途 |
> |---|---|
> | **`Opaque`** | **通用**（默认），任意键值 |
> | **`kubernetes.io/service-account-token`** | **Service Account 的 Token**（**3.6.4 用的就是这种**） |
> | **`kubernetes.io/dockerconfigjson`** | 私有镜像仓库凭证（`imagePullSecrets` 用） |
> | **`kubernetes.io/tls`** | TLS 证书（`cert` + `key` 两个字段，供 Ingress 用） |
> | **`kubernetes.io/basic-auth`** / `kubernetes.io/ssh-auth` | 基础认证 / SSH 凭证 |

> [!note] 补充：3.6.4 与 3.6.5 的关联（ServiceAccount 的 Token 就是一种 Secret）
> - 3.6.4 原文说 Token Controller "**产生一个新的 Secret 对象，然后放入刚才的 Service Account 中**"——**这个 Secret 的 type 就是 `kubernetes.io/service-account-token`**。
> - 3.2.4 原文在 **Namespace 删除清单里列出了 Secret**——因为每个 Namespace 都有 `default` SA 的 Secret，删 ns 时要一并清理。
> - 1.4.9 提到 **Secret 也可作为 Volume 挂载**——这是它在 Pod 里最常见的消费形式。

> [!warning] 易错点（Secret）
> 1. **`data` 字段必须 base64**，直接写明文会报错；`stringData` 写明文但**只在创建时有效**，`kubectl get -o yaml` 看到的是编码后的。
> 2. **base64 ≠ 加密**。**任何能 `kubectl get secret -o yaml` 的人都能解出明文**——所以**必须用 RBAC 限制 `get/list` secret 的权限**。
> 3. **etcd 里的 Secret 默认是明文的**——**生产环境必须开启 etcd 静态加密**（`--encryption-provider-config`）。
> 4. **Secret 有大小限制**（约 1MB，受 etcd 对象大小限制）。
> 5. **挂载为 Volume 时，Secret 更新会被 kubelet 自动同步**（默认约 1 分钟）；**环境变量方式不会更新**，需重建 Pod。
> 6. **Namespace 级资源**——不能跨 Namespace 引用。

> [!info] 建议复习原书图表：3.6 集群安全机制架构图（原文此处应有示意图）
> 一句话概括：该图应画出 **请求进入 apiserver 后依次经过"认证 → 授权 → 准入控制"三道门，最后才到 etcd**；旁边挂 Secret 与 ServiceAccount。
> 核心结论：**三道门是串联的、顺序固定的、任一不通过即终止**；**Secret/ServiceAccount 解决的是"凭据怎么存、程序怎么证明身份"的问题**，与三道门互为补充。

> [!question] 自测（3.6.3 / 3.6.4 / 3.6.5）
> 1. 准入控制在请求链路中的什么位置？它与授权的区别是什么？
> 2. 准入控制链是"任一通过"还是"全部通过"？失败会怎样？
> 3. 原文 3.2.3、3.2.4 分别提到了哪三个准入控制器？各自做什么？
> 4. User Account 与 Service Account 的区别？K8s 有没有"用户"资源对象？
> 5. ServiceAccount Controller 与 Token Controller 各做什么？Token 由哪三个信息组合成 Secret？
> 6. Pod 里从哪个路径能读到 SA 的 token？
> 7. Secret 的三种消费方式？哪种更安全？为什么？
> 8. 为什么说"base64 不是加密"？生产环境该怎么保护 Secret？

### 3.7 网络原理

> [!abstract] 本节主线
> 两大部分：**3.7.1 Kubernetes 网络模型**（**定标准**：IP-per-Pod）→ **3.7.2 Docker 的网络基础**（**讲实现**：网络命名空间 + Veth 设备对）。
> **逻辑链条**：K8s 说"每个 Pod 一个 IP、Pod 之间直接互通" → 这个要求**Docker 默认不满足** → 于是要看 Docker 是怎么用 Linux 内核特性（网络命名空间、Veth）组网的 → 才能理解 CNI 插件（如 [[Flannel]]）在做什么。

#### 3.7.1 Kubenetess网络模型

> [!warning] 原文笔误
> 节标题原文写作 **"Kubenetess网络模型"**，应为 Kubernetes网络模型（见笔误总表）。

> [!note] 原文要点 1（必背）
> **1、Kubenetess 网络模型设计的一个基础原则：每个 Pod 都有独立的 IP 地址，而且假定所有 Pod 都在一个可直接连通的、扁平的网络空间中。** **所以不管它们是否运行在同一个 Node 中，都要求它们直接通过对方 IP 进行访问。** 
> **设计这个原则的原因是，用户不需额外考虑如何建立 Pod 之间的连接，也不需要考虑将容器端口映射到主机端口等问题。**

> [!note] 核心考点：IP-per-Pod 模型（必背）
> | 要点 | 内容 |
> |---|---|
> | **原则** | **每个 Pod 都有独立的 IP 地址**；**所有 Pod 在一个可直接连通的、扁平的网络空间中** |
> | **要求** | **不管是否在同一 Node**，都要能**直接通过对方 IP 访问**（**不需要 NAT**） |
> | **设计目的（原文）** | **用户不需额外考虑如何建立 Pod 之间的连接**，**也不需要考虑将容器端口映射到主机端口等问题** |
> | **模型名称** | **IP-per-Pod 模型**（原文要点 2 给出） |

> [!note] 深度解析：为什么"不用考虑端口映射"是个大优势
> **Docker 默认做法**：容器端口要 `-p 8080:80` 映射到宿主机端口 → **多容器就会端口冲突**，需要人工分配端口表。
> **IP-per-Pod 做法**：每个 Pod 一个 IP，**所有 Pod 都能用 80 端口**，因为 IP 不同所以不冲突。
> **后果**：**应用不需要感知"自己在容器里"**，配置文件里写什么端口就用什么端口；**服务发现也简化了**（记住 IP 就行，不用记"哪台机器的哪个端口"）。
>
> **一句话**：**IP-per-Pod 让 Pod 在网络上等价于一台独立的虚拟机/物理机**（原文要点 2 原话）。

> [!note] 原文要点 2（必背）
> **2、实际上，Kubenetess 里，IP 是以 Pod 为单位进行分配。** **一个 Pod 内所有容器共享一个网络堆栈（实际上就是一个网络命名空间，包括他们的 IP 地址、网络设备、配置等都是共享的）。** 
> **按照这个网络原则抽象出的一个 Pod 一个 IP 的设计模型也被称为 IP-per-Pod 模型。** 
> **Pod 的网络协议可将其看做是一台独立的虚拟机或物理机。**

> [!note] 核心考点：为什么是"Pod 一个 IP"而不是"容器一个 IP"
> | 层次 | 说明 |
> |---|---|
> | **IP 分配单位** | **Pod**（不是容器） |
> | **共享内容** | **一个网络堆栈 = 一个网络命名空间**，包括 **IP 地址、网络设备、配置**全部共享 |
> | **物理实现** | **Pause 容器持有这个 net namespace**，业务容器 join 进去（见 1.1 第 6 条 / 1.4.3） |
> | **等价物** | **一台独立的虚拟机或物理机**（原文原话） |
> | **Pod 内容器如何通信** | 用 **localhost + 端口**即可（因为共享 net namespace） |
>
> ⚠️ **注意**：**共享网络命名空间，不代表共享所有命名空间**。PID、mount 等默认仍隔离（除非显式开启），所以**容器间传文件仍要靠共享 Volume**。

> [!note] 原文要点 3
> **3、Kubernetess 对集群网络的要求** ⚠️ *（原文列举项未展开）*
> **这些基本要求意味着并不是只要两台机器运行 Docker，kubenetes 就可工作了。** **要求对网络实现必须保障上述需求。**

> [!warning] 原文此处未展开 + 笔误
> - 原文"**对集群网络的要求**"之后**没有列出要求**（原文此处为空/未展开）。
> - 原文"**kubenetes**" 少了一个 r（应为 Kubernetes）。
> - 保留原样，下方为结构化补充。

> [!note] 补充：Kubernetes 对集群网络的四条基本要求（经典表述）
> | # | 要求 | 说明 |
> |---|---|---|
> | **①** | **所有 Pod 之间可以不经过 NAT 直接通信**（不管在不在同一 Node） | 核心要求 |
> | **②** | **所有 Node 可以与所有 Pod 不经过 NAT 直接通信** | 让 Node 上的 kubelet / kube-proxy 能访问 Pod |
> | **③** | **Pod 看到的自己的 IP，与其他 Pod/Node 看到的它的 IP 一致** | **禁止地址转换**，否则服务发现与网络策略全乱 |
> | **④**（现代补充） | **容器内的网络视图与宿主机一致**（端口、IP 语义无差别） | — |
>
> **原文强调的结论（必背）**：**"并不是只要两台机器运行 Docker，Kubernetes 就可工作了"**。
> 因为 **Docker 默认的 `docker0` 网桥是"每宿主机一张"，跨主机的容器 IP 会冲突且不通**——所以**必须借助 CNI 插件（2.1.7 的 Flannel 等）来实现**。

#### 3.7.2 Docker的网络基础

> [!note] 原文要点 1
> **1、Docker 本身的技术依赖于 Linux 内核虚拟化技术的发展，所以 Docker 对 Linux 内核的特性有很强依赖。**

> [!note] 深度解析
> **Docker 不是"虚拟化软件"，它是"Linux 内核特性的封装器"**。
> 容器用到的内核特性主要有三类：
> | 内核特性 | 作用 | 在本章的位置 |
> |---|---|---|
> | **Namespace**（含 Network Namespace） | **隔离视图**（进程、网络、挂载点…） | **3.7.2.1** |
> | **Cgroups** | **限制资源**（CPU、内存） | 1.4.3 资源配额；cAdvisor 采集来源（3.4.4） |
> | **Veth 设备对 + 网桥 + iptables** | **连通被隔离的网络** | **3.7.2.2** |
>
> **推论**：**不同内核版本上 Docker 的行为会有差异**（这就是为什么 2.1.2 原文要把"操作系统版本、Docker 版本"上报到 etcd——3.2.2）。

##### 3.7.2.1 网络命名空间

> [!note] 原文要点 1（必背）
> **1、为了支持网络协议的多个实例栈，Linux 在网络栈中引入网络命名空间（Network Namespace）**，**这些独立协议栈被隔离到不同的命名空间中。** **处于不同命名空间的网络栈完全独立，彼此之间无法通信。** **通过这种隔离，一个宿主机可以虚拟多个不同的网络环境。** **Docker 也是利用网络命名空间特性，实现了不同容器之间的网络隔离。**

> [!note] 核心考点：网络命名空间（必背）
> | 要点 | 内容 |
> |---|---|
> | **是什么** | Linux 网络栈中的**隔离机制**，让**多个独立的协议栈实例**共存 |
> | **隔离了什么** | **网络设备、IP 地址、路由表、端口、iptables/Netfilter 规则、网络连接** |
> | **隔离强度** | **完全独立，彼此之间无法通信**（原文原话）——不借助额外手段就是"两个世界" |
> | **作用** | 一台宿主机上**虚拟出多个不同的网络环境** |
> | **Docker 用它做什么** | **实现不同容器之间的网络隔离**（原文原话） |
> | **K8s 用它做什么** | **一个 Pod 内所有容器共享同一个 net namespace** → IP-per-Pod（3.7.1） |

> [!note] 原文要点 2（必背，含 Veth 的引出）
> **2、在 Linux 的网络命名空间内可以有自己独立的路由表以及独立的 Iptables/Netfilter 设置，提供包转发、NAT 以及 IP 包过滤等功能。** 
> **由于网络命名空间代表的是一个独立协议栈，它们之间互相隔离，在协议栈内部看不到对方。** **是否可打破这样的限制，让处于不同命名空间的网络互相通信，甚至和外部的网络进行通信呢？使用 Veth 设备对，Veth 设备对的一个重要作用就是打通互相看不到的协议栈之间的壁垒，它类似一根管子，两端连着不同网络命名空间的协议栈。** **如果想在两个命名空间之间通信，就必须有一个 Veth 设备对。**

> [!note] 核心考点：Veth 设备对的作用（原文定义，必背）
> | 要点 | 内容 |
> |---|---|
> | **问题** | 网络命名空间之间**完全隔离，互相看不到** → 怎么通信？ |
> | **答案** | **使用 Veth 设备对** |
> | **作用** | **打通互相看不到的协议栈之间的壁垒** |
> | **比喻（原文）** | **类似一根管子，两端连着不同网络命名空间的协议栈** |
> | **必要条件** | **想在两个命名空间之间通信，就必须有一个 Veth 设备对**（原文原话） |
> | **命名空间内的独立能力** | **独立的路由表 + 独立的 iptables/Netfilter**（可做**包转发、NAT、IP 包过滤**） |

```
┌─────────────── 宿主机 ───────────────────────────┐
│                                                    │
│  ┌── net ns A ──┐        ┌── net ns B ──┐         │
│  │  eth0        │        │      eth0    │         │
│  └──────┬───────┘        └───────┬──────┘         │
│         │                        │                │
│         └────【Veth 设备对】──────┘                │
│              （一根管子，两端各在一边）              │
│                                                    │
│  一个 Pod = 一个 net ns（由 Pause 持有）            │
│  一个容器 = 也可有自己的 net ns                     │
└────────────────────────────────────────────────────┘
```

> [!note] 原文要点 3、4
> **3、网络命名空间的操作** ⚠️ *（仅条目名，原文无内容）*
> **4、网络命名空间的一些技巧** ⚠️ *（仅条目名，原文无内容）*

> [!warning] 原文此处未展开
> 3、4 两条**均只有条目名，无内容**（原文此处为空/未展开）。下方为结构化补充。

> [!note] 补充：网络命名空间的常用操作（`ip netns`）
> ```bash
> # —— 创建与查看 ——
> ip netns add ns1                        # 创建网络命名空间
> ip netns list                           # 列出
> ip netns delete ns1                     # 删除
>
> # —— 在命名空间里执行命令 ——
> ip netns exec ns1 ip addr               # 查看 ns1 里的网卡（通常只有 lo）
> ip netns exec ns1 ip link               # 查看 ns1 里的链路
> ip netns exec ns1 ip route              # 查看 ns1 里的路由表
> ip netns exec ns1 ping 10.1.1.2
> ip netns exec ns1 iptables -L -n        # 查看 ns1 里独立的 iptables 规则
> ip netns exec ns1 bash                  # 进入一个"在 ns1 里"的 shell
>
> # —— 网卡搬移（把 veth 的一端塞进命名空间）——
> ip link set veth1 netns ns1
> ip netns exec ns1 ip addr add 10.1.1.2/24 dev veth1
> ip netns exec ns1 ip link set veth1 up
> ip netns exec ns1 ip link set lo up     # 别忘了 lo 也要 up
> ```
> **关键理解**：`ip netns exec ns1 <cmd>` 的本质是 **`setns()` 系统调用**——把当前进程加入目标命名空间后再执行命令（**与 `docker exec` 的原理相同**，都是 setns）。

> [!note] 补充：网络命名空间的操作技巧（原文"4、一些技巧"的补充）
> | 技巧 | 命令 / 做法 |
> |---|---|
> | **① 查看某个进程属于哪个 net ns** | `ls -l /proc/<pid>/ns/net`（看 inode 号，相同即同一 ns） |
> | **② 进入容器的网络命名空间** | `nsenter -t <容器PID> -n ip addr`；或 `docker inspect --format '{{.State.Pid}}' <ctr>` 拿 PID 再 nsenter |
> | **③ 命名空间无法"直接列出"容器** | Docker 不会把容器 ns 挂到 `/var/run/netns`，所以 **`ip netns list` 看不到容器**；需要 `ln -s /proc/<pid>/ns/net /var/run/netns/<name>` 手动挂 |
> | **④ 命名空间是"引用计数"的** | 最后一个进程退出后，命名空间自动销毁（**这正是 Pod 删除后网络栈被回收的原理**——Pause 容器退出，ns 释放） |
> | **⑤ lo 默认 down** | 新建 ns 里 `lo` 是 DOWN 状态，**必须 `ip link set lo up` 才能 ping 自己** |
> | **⑥ 调试容器网络** | 用 `nsenter` 进容器 ns 里 `tcpdump`，**比在宿主机抓包更精准** |

##### 3.7.2.2 Veth设置对

> [!warning] 原文笔误
> 节标题原文写作 **"Veth设置对"**，应为 **Veth设备对**（"设置"是"设备"的 OCR/抽取错误）。

> [!note] 原文要点 1（必背）
> **1、由于要连接两个网络命名空间，所以 Veth 设备对是成对出现，将其中一端称为另一端的 peer。**

> [!note] 核心考点：Veth 设备对（必背）
> | 要点 | 内容 |
> |---|---|
> | **为什么成对** | 因为要**连接两个网络命名空间**——一端在一个 ns，另一端在另一个 ns |
> | **术语** | 一端称为另一端的 **peer**（对等端） |
> | **本质** | 一块**虚拟网卡**；**从一个口进的包会从另一个口出来**（像一根管子） |
> | **常见用法** | 一端放进容器/Pod 的 net ns（通常改名 `eth0`），另一端留在宿主机并**接到网桥**（`docker0` / `cni0`） |
> | **典型链路** | `容器 eth0 ←veth→ 宿主机网桥 ←→ 物理网卡 / Flannel 隧道` |

> [!note] 原文要点 2、3
> **2、Veth 设备对的操作命令** ⚠️ *（仅条目名，原文无内容）*
> **3、Veth 设备对如何查看对端** ⚠️ *（仅条目名，原文无内容）*

> [!warning] 原文此处未展开
> 2、3 两条**均只有条目名，无内容**（原文此处为空/未展开）。下方为结构化补充。

> [!note] 补充：Veth 设备对的常用操作
> ```bash
> # —— 创建一对 veth（默认名字 veth0 与 veth1，互为 peer）——
> ip link add veth0 type veth peer name veth1
>
> # —— 查看 ——
> ip link show                        # 能看到 veth0@veth1 与 veth1@veth0
> ip link show type veth
>
> # —— 把一端放进命名空间 ——
> ip link set veth1 netns ns1
>
> # —— 配置地址并启用 ——
> ip addr add 10.1.1.1/24 dev veth0
> ip link set veth0 up
> ip netns exec ns1 ip addr add 10.1.1.2/24 dev veth1
> ip netns exec ns1 ip link set veth1 up
>
> # —— 测试连通 ——
> ping 10.1.1.2
> ip netns exec ns1 ping 10.1.1.1
>
> # —— 把宿主机端接到网桥（容器网络的关键一步）——
> ip link set veth0 master cni0       # 或 brctl addif cni0 veth0
>
> # —— 删除（删掉一端，另一端自动消失）——
> ip link delete veth0
> ```

> [!note] 补充：如何查看 Veth 的对端（原文要点 3，三种方法）
> | 方法 | 命令 | 说明 |
> |---|---|---|
> | **① 看 `@` 符号** | `ip link show` | 输出形如 `veth0@if5`，**`if5` 就是对端的网卡索引（ifindex）** |
> | **② 用 `ethtool`** | `ethtool -S veth0` | 输出里有 `peer_ifindex: 5`，**这个数字就是对端的 ifindex** |
> | **③ 按 ifindex 反查** | `ip link | grep "^5:"` | 找到 ifindex=5 的那块网卡，即为对端 |
>
> ```bash
> # 实用小脚本：给一个 veth，找出它的 peer
> IDX=$(ethtool -S veth0 | awk '/peer_ifindex/{print $2}')
> ip link | grep "^${IDX}:"
> ```
> **为什么需要这个技巧**：容器里看到的是 `eth0`，宿主机上看到的是 `vethXXXX@if3`，**两边名字完全不一样**，排查网络问题时**必须能互相对应起来**（找出"这个 Pod 对应宿主机上哪块 veth"）。

> [!note] 补充：完整链路 —— 从 Pod 内容器到跨 Node Pod（串起 3.7.1、3.7.2、2.1.7）
> ```
> ① Pod 内的业务容器
>      │  （与 Pause 共享 net ns，所以看到同一个 eth0 和同一个 Pod IP）
>      ▼
> ② Pod 的 eth0（Pod IP 172.17.0.2）
>      │
>      ▼ 【Veth 设备对】← 3.7.2.2：一端在 Pod ns，一端在宿主机
> ③ 宿主机上的 vethXXXX
>      │
>      ▼ 【接到网桥】
> ④ 宿主机网桥 cni0 / docker0（172.17.0.1）
>      │
>      ├── 同 Node 目标 Pod → 直接经网桥 + 对端 veth 到达 ✅
>      │
>      └── 跨 Node 目标 Pod → 查路由表 → 走 flannel.1
>            │
>            ▼ 【VXLAN 封装】← 2.1.7 Flannel 覆盖网络
>            │  内层：172.17.0.2 → 172.17.1.5（Pod IP，虚拟二层）
>            │  外层：192.168.1.10 → 192.168.1.11（**Node IP，真实物理网络**）
>            ▼
>          物理网卡 eth0 → 物理网络 → 对端 Node → flannel.1 解封装 → cni0 → veth → 目标 Pod
> ```
> **这段话对应 1.4.8 原文那句**："**Pod 之间通过虚拟二层网络通信，真实流量走的是 Node IP**"。

> [!warning] 版本演进（3.7）
> | 原文（1.3） | 现代 |
> |---|---|
> | 网络基础讲 **Docker** | Docker 已不是唯一运行时；**CNI 是标准接口**，实现有 Calico / Cilium / Flannel 等 |
> | `docker0` 网桥 | kubeadm/CNI 环境下常见的是 **`cni0`**（Flannel/Bridge 插件）或**纯路由无网桥**（Calico BGP） |
> | 覆盖网络靠 **VXLAN** | 仍主流，但 **Cilium 用 eBPF**、**Calico 可用纯三层 BGP 无封装** |
> | 未涉及 NetworkPolicy | **NetworkPolicy 是现网必备**（Flannel 不支持，Calico/Cilium 支持） |
> | 未涉及 Service 网络与 Ingress | 现代还有 **Ingress / Gateway API** 七层入口 |

> [!info] 建议复习原书图表：3.7 网络原理图（原文此处应有示意图，多处）
> 1. **3.7.1 IP-per-Pod 示意图**：两个 Node 上各若干 Pod，**每个 Pod 一个 IP，跨 Node 直接互通**。核心结论：**Pod 在网络语义上等价于独立主机，不需要 NAT**。
> 2. **3.7.2.1 网络命名空间隔离图**：多个 ns 各自独立协议栈，**互不看见**。核心结论：**隔离是彻底的，必须靠 Veth 才能打通**。
> 3. **3.7.2.2 Veth 设备对图**：一根管子两端各连一个 ns。核心结论：**Veth 成对出现、互为 peer，是容器网络的最小连通单元**。

> [!question] 自测（3.7）
> 1. IP-per-Pod 模型的核心原则是什么？它带来什么好处（为什么不用考虑端口映射）？
> 2. 为什么是"一个 Pod 一个 IP"而不是"一个容器一个 IP"？物理上靠什么实现？
> 3. 为什么说"不是两台机器跑 Docker 就能跑 Kubernetes"？
> 4. 网络命名空间隔离了哪些东西？命名空间之间默认能通信吗？
> 5. Veth 设备对为什么必须成对？它的典型用法是什么（接到哪里）？
> 6. 如何查看一个 veth 的对端是哪块网卡？
> 7. 完整描述一次跨 Node 的 Pod → Pod 通信链路（从容器 eth0 到对端容器）。
> 8. Docker 依赖的 Linux 内核特性主要有哪些？

---

## 复习检查清单

### 第 1 章 Kubernetes入门（1–14）
- [ ] 1. 1.1 的 8 条要点分别讲什么？哪一条确立了"**Service 是分布式集群架构的核心**"？
- [ ] 2. 原文说 Kubernetes 让"**和业务没关系的底层代码或功能都可消失**"，具体消失的是哪四类模块？各自被 K8s 的什么组件接管？
- [ ] 3. 为什么 Pause 容器被称为"根容器"？它的唯一职责是什么？为什么业务容器重启后 Pod IP 不变？
- [ ] 4. Service 与 Pod 之间是直接引用还是通过 Label 松耦合？这种设计带来什么运维便利？
- [ ] 5. 判断"Web 服务与 MySQL 应放在同一个 Pod"是否正确？给出判据。
- [ ] 6. 为什么"Pod IP 不能写进配置文件"而"ClusterIP 可以固话（固化）在配置文件中"？
- [ ] 7. 1.2 给出的 4 条理由分别是什么？"不用修改代码就能横向扩容"的隐含前提是什么？
- [ ] 8. **原文第 1 章缺哪一节？**（答：缺 1.3）
- [ ] 9. 1.4 的总纲："Kubernetes 是一个高度自动化的资源控制系统"——它通过对比哪两个状态实现自动控制？这两个状态分别存在哪里（spec / status）？
- [ ] 10. Master 上跑哪些进程？**其中谁直接读写 etcd**？
- [ ] 11. Node 上跑哪些进程？"Node 宕机 → 工作负载自动转移"这句话有哪三个限制？
- [ ] 12. **RC vs ReplicaSet vs Deployment** 的演进关系与能力差异（选择器、滚动升级、进度可见、回滚）？
- [ ] 13. Deployment 的两个"最大升级"是什么？`maxUnavailable` 与 `maxSurge` 各控制什么？改了 Pod 模板，已有 Pod 会立刻更新吗？
- [ ] 14. HPA 的扩容公式是什么？为什么容器必须设置 `resources.requests.cpu`？

### 第 1 章 Service / 存储 / Namespace（15–24）
- [ ] 15. **三种 IP**（Node IP / Pod IP / Cluster IP）的分配者、稳定性、集群外可达性？
- [ ] 16. 为什么"Pod 之间通过虚拟二层网络通信，真实流量走的却是 Node IP"？
- [ ] 17. Kubernetes 的服务发现要解决的核心问题是什么？环境变量方式与 DNS 方式各自的缺陷/优势？
- [ ] 18. 环境变量方式的**致命缺陷**是什么（涉及创建顺序）？
- [ ] 19. **ClusterIP vs NodePort vs LoadBalancer** 的访问范围、端口分配与代价？
- [ ] 20. ReadinessProbe 失败会让 Pod 从 Service 后端消失吗？"Service 后端列表"等于"所有匹配 selector 的 Pod"吗？
- [ ] 21. **Volume / PersistentVolume / PVC** 三者的分工？原文的"VM 先定义网络存储、再划网盘挂载"比喻分别对应什么？
- [ ] 22. emptyDir / hostPath / NFS 三种 Volume 的数据存在哪？生命周期跟谁走？hostPath 有什么隐患？
- [ ] 23. `ReadWriteOnce` 是"单 Pod"还是"单节点"？PV 的三种回收策略是什么（哪个已废弃）？
- [ ] 24. **Label vs Annotation** 的本质区别？Namespace 是安全边界吗？为什么？

### 第 2 章 Kubernetess实战（25–34）
- [ ] 25. **哪个服务必须在安装 Kubernetes 各服务之前首先安装启动？为什么？**
- [ ] 26. Master 上要启动哪些服务？Node 上呢？各自的启动顺序如何？
- [ ] 27. 1.3 时代 Master 与 Node 之间要开放哪些端口？（至少说出 8080 / 6443 / 10250 / 30000-32767 / 8472）
- [ ] 28. 什么叫"**双向**数字认证"？哪些进程需要配 CA 证书（Master 3 个 + Node 2 个）？
- [ ] 29. HTTP BASE 认证与 TOKEN 认证各自的致命弱点？现代分别被什么取代？
- [ ] 30. **原文推荐的升级顺序是什么？现代官方推荐的顺序又是什么？为什么反过来了？**
- [ ] 31. "隔离（drain）"做了哪两件事？
- [ ] 32. 为什么 Kubernetes 自己不实现跨主机网络？它只做了什么？
- [ ] 33. Flannel 属于什么网络模型？它的三种后端（udp / vxlan / host-gw）有什么区别？
- [ ] 34. **第 2 章缺了哪几节？**（答：2.1.5、2.1.6、2.2.2、2.2.3；且 2.2.1、2.2.5 内容为空）

### 第 2 章 kubectl（35–39）
- [ ] 35. kubectl 的本质是什么？它自己存状态吗？它的配置来自哪个文件？
- [ ] 36. `-o` 有哪些常用取值？`wide` / `yaml` / `name` / `jsonpath` / `custom-columns` 各自适合什么场景？
- [ ] 37. 想"取所有 Pod 的 IP"用什么命令？想"批量删除所有 Pod"呢？
- [ ] 38. `-n`、`-A`、`-l`、`-w`、`-v=8` 分别做什么？
- [ ] 39. 命令式（`create`）与声明式（`apply`）的区别？为什么推荐 `apply`？

### 第 3 章 API Server / Controller Manager（40–52）
- [ ] 40. 为什么 API Server 被称为"**数据总线和数据中心**"？
- [ ] 41. 1.3 时代的 8080 与 6443 端口各是什么？现代有什么变化？
- [ ] 42. **Proxy API 与普通 REST API 的数据来源有什么不同？为什么"可能在某些时间上有偏差"？**
- [ ] 43. 为什么需要 Proxy API（它解决了什么"数据不在 etcd 里"的问题）？举出至少 3 个 Proxy API 接口。
- [ ] 44. `kubectl proxy` 与 Kubernetes Proxy API 是同一个东西吗？
- [ ] 45. 三个组件（kubelet / controller-manager / scheduler）与 apiserver 交互时，**哪个是周期性上报、哪些是 watch**？
- [ ] 46. Scheduler 调度成功后做了什么？它是直接通知 kubelet 吗？
- [ ] 47. 默写 **Pod 创建全链路**（kubectl → apiserver → etcd → controller-manager → scheduler → kubelet → 运行时）。
- [ ] 48. 控制器的通用工作模式（一句话公式）是什么？它的三个性质？
- [ ] 49. RC 为什么要求 Pod 的 `restartPolicy` 必须是 `Always`？Pod 处于 Succeeded/Failed 太久会怎样？
- [ ] 50. etcd 中存储的 Node 信息包括哪些？节点健康状态有哪三种？
- [ ] 51. **LimitRanger 与 ResourceQuota** 分别作用于什么层面（Pod/Container vs Namespace）？通过什么机制生效（准入还是运行时）？
- [ ] 52. Namespace 删除的三步状态机是什么？为什么会"卡在 Terminating"？

### 第 3 章 Endpoint / Scheduler / kubelet（53–63）
- [ ] 53. Endpoints 与 Service 如何关联（靠什么）？`addresses` 与 `notReadyAddresses` 的区别？
- [ ] 54. 描述"**ReadinessProbe 失败 → Pod 从 Service 摘除**"的完整链路（经过哪些组件）。
- [ ] 55. Scheduler 的"承上启下"指什么？调度涉及哪三个对象？
- [ ] 56. 预选与优选的区别？各自的失败/低分后果？预选为空会怎样？
- [ ] 57. 至少说出 3 个预选策略和 3 个优选策略及其意图。
- [ ] 58. Pod 一直 Pending，最可能的原因有哪些？怎么查？
- [ ] 59. kubelet 获取 Pod 清单的三种途径？各自的检查间隔默认值？
- [ ] 60. **Static Pod 与 Mirror Pod** 分别是什么？谁创建谁？二者如何联动？Static Pod 存在的意义是什么？
- [ ] 61. 原文说"kubelet 监听 etcd"，这个说法准确吗？准确的说法是什么？
- [ ] 62. kubelet 创建 Pod 的步骤顺序（先建什么、再挂什么、最后建什么）？
- [ ] 63. **LivenessProbe vs ReadinessProbe**：哪个会杀容器？哪个会摘流量？不配置时默认返回值是什么？

### 第 3 章 kube-proxy / 安全 / 网络（64–76）
- [ ] 64. "Service 本身只是一个抽象概念"——真正落实它的是谁？没有 kube-proxy 会怎样？
- [ ] 65. Service 与传统反向代理的相同点与不同点（IP 真实性、部署位置、单点问题）？
- [ ] 66. **userspace / iptables / IPVS** 三种 kube-proxy 模式的数据路径差异？为什么 userspace 被淘汰？现代默认是什么？
- [ ] 67. `sessionAffinity` 的取值与行为？它的代价是什么？
- [ ] 68. iptables 模式下，ClusterIP 是怎么变成 Pod IP 的（说出 DNAT 这条链路）？
- [ ] 69. kube-proxy 挂了，已有连接会断吗？为什么？
- [ ] 70. **认证 / 授权 / 准入控制**的顺序？各自回答什么问题？失败各返回什么？
- [ ] 71. 1.3 的三种授权策略是什么？**哪个是默认？它意味着什么风险？**
- [ ] 72. ABAC 的四个基本属性是什么？请求中缺失的属性补什么默认值？"一条空白策略 `{}`"会怎样？
- [ ] 73. **User Account vs Service Account** 的区别？K8s 有没有"用户"资源对象？
- [ ] 74. ServiceAccount Controller 与 Token Controller 各做什么？Token 由哪三个信息组合生成 Secret？Pod 里从哪个路径能读到 token？
- [ ] 75. Secret 的三种消费方式？哪种更安全？为什么说"base64 不是加密"？生产该怎么保护？
- [ ] 76. **IP-per-Pod 模型**的核心原则？为什么"不是两台机器跑 Docker 就能跑 Kubernetes"？

### 第 3 章 网络 / 版本演进综合（77–86）
- [ ] 77. 网络命名空间隔离了哪些东西？命名空间之间默认能通信吗？靠什么打通？
- [ ] 78. Veth 设备对为什么必须成对？它的典型用法（一端放哪、另一端接哪）？
- [ ] 79. 如何查看一个 veth 的对端是哪块网卡（至少两种方法）？
- [ ] 80. 完整描述一次**跨 Node 的 Pod → Pod 通信链路**（容器 eth0 → veth → 网桥 → flannel.1 → 物理网卡 → 对端）。
- [ ] 81. Docker 依赖的 Linux 内核特性主要有哪些？
- [ ] 82. **版本演进题**：举出 5 项本笔记标注的"原文基于 1.3、现代已变化"的内容。
- [ ] 83. **版本演进题**：RC 被什么取代？kube-proxy 默认模式变成了什么？Docker 还是唯一运行时吗？
- [ ] 84. **版本演进题**：`--insecure-port`（8080）现在还在吗？ABAC 还推荐吗？cAdvisor 现在在哪里暴露指标？
- [ ] 85. **版本演进题**：1.3 的监控组件 Heapster 现在被什么取代？DNS 组件经历了怎样的演进？
- [ ] 86. **版本演进题**：准入控制的配置参数从 `--admission-control` 变成了什么？PodSecurityPolicy 的结局是什么？

### 原文笔误与缺失专项（87–92）
- [ ] 87. 原文第 2 章标题写成了什么？（`Kubernetess`）还有哪些同类笔误（`Kubernees` / `Kubenetess`）？
- [ ] 88. `cenos7`、`cAdviosr`、`mainfest`、`Miro Pod`、`Awalys`、`Volumn`、`etec.service` 分别应为哪个正确写法？
- [ ] 89. 原文"**固话在配置文件中**"应为哪两个字？
- [ ] 90. 原文 1.4.9 与 1.4.3 各出现了什么编号异常？（两个"3、"、两个"4、"）1.4.8 的"Nod IP / POP"应为？
- [ ] 91. 本笔记中标注了哪些"原文此处为空/未展开"的关键位置？至少说出 8 处。
- [ ] 92. 本笔记的书名来源是什么？为什么说是"推断"的？

---

## 相关笔记

- [[深入剖析Kubernetes]] —— 同目录已验收的同类笔记，讲容器本质（Namespace + Cgroups + rootfs）、kubeadm 部署、Pod 与控制器模型，与本笔记的 1.4、3.2、3.4 高度互补
- [[Kubernetes]] —— 总入口笔记
- [[Pod]] —— 1.4.3 核心；调度最小单位、Pause 容器、IP-per-Pod
- [[Service]] —— 1.4.8 / 3.5 核心；ClusterIP、服务发现、负载均衡
- [[kube-apiserver]] —— 3.1 核心；数据总线与数据中心、认证授权准入
- [[Controller Manager]] —— 3.2 核心；调谐循环、五个控制器
- [[Scheduler]] —— 3.3 核心；预选 + 优选两步调度
- [[kubelet]] —— 3.4 核心；节点管理、Pod 管理、探针、cAdvisor
- [[kube-proxy]] —— 3.5 核心；userspace / iptables / IPVS 三模式
- [[etcd]] —— 集群主数据库，2.1.2 与 3.1.3 的关键
- [[Replication Controller]] —— 1.4.5 / 3.2.1；已被 ReplicaSet/Deployment 取代
- [[Deployment]] —— 1.4.6；内部使用 ReplicaSet，可查看部署进度
- [[ReplicaSet]] —— RC 的后继，支持集合型选择器
- [[HPA]] —— 1.4.7；横向自动扩容
- [[Label]] —— 1.4.4；Label Selector 串联 Service 与 Pod
- [[Annotation]] —— 1.4.12；不可被选择的元数据
- [[Namespace]] —— 1.4.11 / 3.2.4；多租户逻辑分组（非安全边界）
- [[Volume]] —— 1.4.9；emptyDir / hostPath / NFS
- [[PersistentVolume]] —— 1.4.10；与 PVC 配对
- [[Service Account]] —— 3.6.4；给 Pod 里进程用的身份
- [[Secret]] —— 3.6.5；私密凭据
- [[RBAC]] —— 3.6.2 的现代替代方案（取代 ABAC）
- [[Admission Control]] —— 3.6.3；准入控制链
- [[iptables]] —— 3.5；ClusterIP → Pod IP 的 DNAT 实现
- [[cAdvisor]] —— 3.4.4；容器资源监控
- [[Flannel]] —— 2.1.7；覆盖网络（VXLAN）
- [[CNI]] —— 2.1.7 / 3.7；Kubernetes 网络插件标准接口
- [[containerd]] —— 3.7.2 版本演进；现代容器运行时（取代 dockershim）
- [[Docker]] —— 3.7.2；容器引擎与网络基础
- [[kubectl]] —— 2.2；命令行工具与 `-o` 输出格式
- [[网络命名空间]] —— 3.7.2.1；容器网络隔离的基础
- [[Veth]] —— 3.7.2.2；打通网络命名空间的设备对
- [[IP-per-Pod]] —— 3.7.1；Kubernetes 网络模型的设计基础原则
- [[Endpoint]] —— 1.1 第 4 条 / 3.2.5；Service 后端地址集合
- [[Node]] —— 1.4.2 / 3.2.2 / 3.4.1
- [[Master]] —— 1.4.1 / 2.1.2
