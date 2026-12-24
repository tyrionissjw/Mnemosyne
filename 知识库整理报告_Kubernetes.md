---
title: "知识库整理报告_Kubernetes"
tags:
  - 知识库整理报告
  - Kubernetes
  - 复习笔记
date: 2026-10-14
type: report
status: 完成
---

# 知识库整理报告 · Kubernetes 专题

> [!abstract] 一句话结论
> `Big Data&Cloud\Kubernetes` 顶层此前漏处理的 3 个 Word 文档（第 1/2/3 章，抽取正文仅 **13,920 字**）已完成深度精读，合并提炼为 **1 篇 18.5 万字的复习笔记**，放入已有的 `大数据与云原生\Kubernetes\` 目录。同时顺手修复了同目录已有笔记 `深入剖析Kubernetes.md` 的双链缺陷（6 → 45）。

---

## 一、这次补的是什么

| 项目 | 内容 |
|---|---|
| 源目录 | `Big Data&Cloud\Kubernetes\`（顶层） |
| 源文档 | 3 个 `.docx`（2.80 MB + 2.35 MB + 5.11 MB） |
| 抽取正文 | **13,920 字**（1.4 万字） |
| 为什么之前漏了 | 首轮扫描把该目录的**子目录** `深入剖析Kubernetes\` 识别为合并组并生成了笔记，顶层的 3 个章节文件被当成独立单文件排在队尾，未能覆盖 |

> [!warning] 源文档以图为主
> 三个 docx 加起来 10 MB，但文字只有 1.4 万字——原书大量内容在**图片/示意图**里，文字部分是**要点式读书笔记**（形如 `1、xxx`）。已用两种抽取方式（原抽取器 + 重新按"段落+表格混合遍历"抽取）交叉验证，结果一致（3478 / 1264 / 9178 字），确认真无遗漏文本，不是抽取失败。

## 二、产出

| 项目 | 数值 |
|---|---|
| 输出笔记 | `大数据与云原生\Kubernetes\Kubernetes权威指南（第1-3章：入门·实战·核心原理）.md` |
| 字数 | **184,880 字**（源语料的 **13.3 倍**） |
| 标题数 | 72 个 |
| Callout | 472 个 |
| 双链（去重） | 38 个 |
| 复习检查清单 | **92 题**，分 9 组 |
| 章节覆盖 | 第 1/2/3 章全部小节，**无一折叠** |
| 残留续写锚点 | 0 |

### 同目录已有笔记（一并修复）

| 笔记 | 修复前 | 修复后 |
|---|---|---|
| `深入剖析Kubernetes\深入剖析Kubernetes.md` | 65,854 字 / 双链 **6** | 66,137 字 / 双链 **45** / 检查清单 73 题（转为可勾选格式） |

---

## 三、章节覆盖明细（按原文编号逐级展开）

### 第 1 章 Kubernetes入门
`1.1 Kubernetes是什么`（8 条要点）→ `1.2 为什么要用Kubernetes`（4 条理由）→ `1.3（原文缺失，已标注）` → `1.4 Kubernetes的基本概念和术语`：
`1.4.1 Master` · `1.4.2 Node` · `1.4.3 Pod` · `1.4.4 Label(标签)` · `1.4.5 Replication Controller(RC)` · `1.4.6 Deployment` · `1.4.7 Horizontal Pod Autoscaler(HPA)` · `1.4.8 Service` · `1.4.9 Volumn` · `1.4.10 Persistent Volume` · `1.4.11 Namespace` · `1.4.12 Annotation`

### 第 2 章 Kubernetess实战
`2.1 Kubernetes安装与配置`：`2.1.1 安装Kubernetess(1.3)` · `2.1.2 配置和启动Kubernetes服务`（Master：etcd / kube-apiserver / kube-controller-manager / kube-scheduler；Node：kubelet / kube-proxy）· `2.1.3 集群的安全设置`（CA 双向数字认证、HTTP BASE 或 TOKEN 简单认证）· `2.1.4 版本升级` · `2.1.5/2.1.6（原文缺失，已标注）` · `2.1.7 集群网络配置方案`（Flannel 覆盖网络）
`2.2 Kubectl命令行工具`：`2.2.1 kubectl概述` · `2.2.2/2.2.3（原文缺失，已标注）` · `2.2.4 kubectl输出格式` · `2.2.5 kubectl操作实例`

### 第 3 章 Kubernetes核心原理
- `3.1 API Server原理分析`：`3.1.1 概述` · `3.1.2 独特的Kubernetes Proxy API接口` · `3.1.3 集群功能模块之间的通信`
- `3.2 Controller Manager原理分析`：`3.2.1 Replication Controller` · `3.2.2 Node Controller` · `3.2.3 ResourceQuota Controller` · `3.2.4 Namespace Controller` · `3.2.5 Service Controller与Endpoint Controller`
- `3.3 Scheduler原理分析`（预选 + 优选两步、AlgorithmProvider、调度策略）
- `3.4 kubelet运行机制分析`：`3.4.1 节点管理` · `3.4.2 Pod管理`（Static Pod 与 Mirror Pod）· `3.4.3 容器健康检查`（LivenessProbe / ReadinessProbe）· `3.4.4 cAdvisor资源监控`
- `3.5 kube-proxy运行机制分析`（SocketServer、Round Robin、sessionAffinity、iptables NAT）
- `3.6 深入分析集群安全机制`：`3.6.1 API Server认证` · `3.6.2 API Server授权` · `3.6.3 Admission Control注入控制` · `3.6.4 Service Account` · `3.6.5 Secret私密凭据`
- `3.7 网络原理`：`3.7.1 Kubernetes网络模型`（IP-per-Pod）· `3.7.2 Docker的网络基础` → `3.7.2.1 网络命名空间` · `3.7.2.2 Veth设备对`

---

## 四、重点提醒：这本书基于 Kubernetes 1.3，很多内容已过时

> [!warning] 全篇共标注 **41 处「版本演进」**，复习时务必看
> 原书对应 Kubernetes **1.3**（2016 年前后）。笔记中凡涉及被后续版本取代的内容，都用 `> [!warning] 版本演进` 标注了现代做法。最重要的几处：

| 原文（1.3） | 现代版本 |
|---|---|
| Replication Controller 是主力副本控制器 | 已被 **ReplicaSet / Deployment** 取代，RC 属遗留 API |
| kube-proxy 在本地起 **SocketServer** 做 userspace 代理 | 默认已改为 **iptables**，新集群多为 **IPVS** 模式 |
| `--insecure-port=8080` 默认开放 | 已**废弃**，1.20+ 默认关闭非安全端口 |
| 授权以 **ABAC** 为主 | 已不推荐，标准做法是 **RBAC** |
| Docker 是唯一容器运行时 | dockershim 已移除，标准接口是 **CRI**（containerd / CRI-O） |
| cAdvisor 作为独立组件介绍 | 已并入 kubelet，端点为 `/metrics/cadvisor` |
| Master / Slave 架构表述 | 官方改称 **control plane / worker node** |
| 安装方式靠解压二进制 + systemd 手配 | 主流是 **kubeadm** / 托管集群（EKS、ACK、GKE） |

## 五、如实标注，没有编造

| 类别 | 数量 | 处理方式 |
|---|---:|---|
| **原文空条目** | 65 处 | 原文有 30+ 条形如 `1、`、`2、` 后面**没有内容**的条目（如 1.4.4 Label 第 1 条、2.2.1 kubectl 概述、3.6.5 Secret 第 1 条）。**原样保留编号并标注"原文此处为空"**，未编造填充 |
| **原文笔误** | 46 处 | 保留原文 + `[!warning]` 标注"应为 xxx"。例：`Kubernetess`/`Kubernees`/`Kubenetess`（多写 s）、`kublelet`、`cenos7`（CentOS 7）、`cAdviosr`（cAdvisor）、`mainfest`（manifest）、`Miro Pod`（Mirror Pod）、`Awalys`（Always）、`Volumn`（Volume）、`固话在配置文件中`（固化）、`etec.service`（etcd.service） |
| **原文矛盾** | 2 处 | ① 3.2.4 把 PV（集群级资源）列入 Namespace 删除清单，与 PV 的集群级定位冲突；② 3.4.2 说 kubelet"监听 etcd"，与 3.1.3 的"通过 API Server watch"不一致。均已并列标注未替它圆过去 |
| **原文流程与现代相反** | 1 处 | 2.1.4 的升级顺序（先逐个 Node 再 Master）与官方推荐相反，已标注 |
| **结构化补全** | 145 处 | 统一用 `> [!note] 补充` 标记，与原文内容明确区分 |

> [!info] 关于书名
> 原文 1.4 万字里**没有出现书名**。笔记标题中的"Kubernetes权威指南"是**根据章节目次推断**的（1.1/1.2/1.4 与 2.1/2.2 与 3.1–3.7 的结构与《Kubernetes权威指南：从Docker到Kubernetes实践全接触》第 1 版一致），已在笔记开头的 `[!info]` 中声明；若有误，改一下标题即可，内容不受影响。

---

## 六、补全了哪些速查内容（145 处 `[!note] 补充`）

源语料只有 1.4 万字，但笔记做到了 18.5 万字，补全部分包括：

- **对比表格**：RC vs ReplicaSet vs Deployment；LivenessProbe vs ReadinessProbe；ClusterIP vs NodePort vs LoadBalancer；Volume vs PersistentVolume vs PVC；认证 vs 授权 vs 准入控制；三种 IP（Node IP / Pod IP / Cluster IP）；kube-proxy 的 userspace / iptables / IPVS 三模式
- **速查表**：kubectl 常用命令、`-o` 输出格式（wide / yaml / json / name / jsonpath / custom-columns / go-template / sort-by）、探针配置字段、ResourceQuota 可限制的资源、准入控制器清单、Service Account 与 Secret 字段
- **链路图**（文字版）：Pod 创建全链路 `kubectl → apiserver → etcd → scheduler → kubelet → 容器运行时`；Service 访问链路 `Client → ClusterIP → iptables NAT → kube-proxy → Pod`
- **配置示例**：etcd.service systemd 单元、探针 YAML、ResourceQuota / LimitRange YAML、iptables 规则查看命令

## 七、怎么用

> [!tip] 复习顺序建议
> 1. 先读 `深入剖析Kubernetes.md`（**原理层**：容器 = Namespace + Cgroups + rootfs，Kubernetes 的本质是"编排"）
> 2. 再读本笔记第 1 章（**概念层**：12 组核心术语一次认全）
> 3. 第 3 章（**内功层**：apiserver / controller-manager / scheduler / kubelet / kube-proxy 五大组件工作原理）——**这是面试与实践最高频的部分**
> 4. 第 2 章（**实操层**：安装与 kubectl）——注意这章内容版本最老，主要看思路
> 5. 每章末尾的 `## 复习检查清单` 共 92 题，直接当自测；答不上来再回到对应小节
> 6. 看到 `[!warning] 版本演进` 时，以现代做法为准

---

## 八、全库现状

| 指标 | 数值 |
|---|---|
| 笔记总数 | **560** 篇（原 559 + 本次新增 1） |
| 总字数 | **约 4809 万字** |
| Kubernetes 目录 | 2 篇 / 25.1 万字 |
| 待办队列 | 0 |

## 相关笔记

- [[Kubernetes权威指南（第1-3章：入门·实战·核心原理）]]
- [[深入剖析Kubernetes]]
- [[Pod]] · [[Service]] · [[Deployment]] · [[ReplicaSet]]
- [[kube-apiserver]] · [[kubelet]] · [[kube-proxy]] · [[Controller Manager]] · [[Scheduler]]
- [[etcd]] · [[Namespace]] · [[Label]] · [[PersistentVolume]] · [[RBAC]]
- [[IP-per-Pod]] · [[Flannel]] · [[CNI]] · [[iptables]] · [[网络命名空间]]
