---
title: Kubernetes
source: "Kubernetes.pdf"
author: ""
tags:
  - 架构
  - 云原生
  - Kubernetes
  - 容器编排
  - 复习笔记
date: 2026-09-22
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 74911
---

# Kubernetes

> [!abstract] 全文主线
> 这是一条完整的 **「容器 → 镜像 → [[Kubernetes]]」三跳学习路径**，共 20 章，编排逻辑非常清晰：
> 1. **第 1-5 章（容器与 Docker）**：先用 **namespace** / **cgroup** / **chroot** 讲清「容器就是一个被隔离的进程」，再讲镜像是对运行环境整体的打包、**Dockerfile** 怎么写、**Docker Hub** 怎么用、容器怎么和外界互联互通（拷文件、挂目录、端口映射）。
> 2. **第 6-7 章（入场 K8s）**：为什么需要「容器编排」，用 **minikube** 在本机搭出单节点集群，然后拆开 [[Kubernetes]] 的 Master / Node 两大块，逐个说明 **kube-apiserver**、[[etcd]]、**kube-scheduler**、**kube-controller-manager**、**kubelet**、**kube-proxy** 的职责。
> 3. **第 8-20 章（对象模型与应用组装）**：先确立「声明式 + **YAML** + **API 对象**」这套通用语，然后按**业务能力递进**逐个引入对象——**Pod** → **Job**/**CronJob** → **ConfigMap**/**Secret** → **Deployment** → **DaemonSet** → **Service** → **Ingress** → **PersistentVolume**/**PVC**/**StorageClass**（静态 + **NFS** 动态供给）→ **StatefulSet** → 滚动更新与回滚 → 资源配额与三大探针。
>
> **读完应能做到**：独立写 Dockerfile 并构建推送镜像；用 minikube 起集群；手写 `Pod / Job / CronJob / ConfigMap / Secret / Deployment / DaemonSet / Service / Ingress / IngressClass / PV / PVC / StorageClass / StatefulSet` 全系列 YAML；解释每个控制器背后的调和（reconcile）循环；把有状态应用 + NFS 落到集群里；完成滚动更新、版本回退、健康检查配置。

> [!note] 语料说明
> 语料由 PDF 抽取为纯文本，**原文中的代码/命令行多为截图形式，抽取文本只保留了命令要点而非完整代码块**；下文代码块凡由原文要点还原的部分均标注 `[原文示意]`，原文明确写出的命令则不加标注。语料**无页码标记**，因此索引统一使用**章节编号**。

---

## 目录概览

| 章 | 主题 | 要回答的核心问题 |
|---|---|---|
| 1 | 被隔离的进程：容器的本质 | 容器到底是什么？和虚拟机差在哪？ |
| 2 | 容器化的应用 | 镜像与容器什么关系？常用 docker 命令？ |
| 3 | 创建容器镜像：Dockerfile | 镜像内部逻辑结构/物理结构？Dockerfile 怎么写才高效？ |
| 4 | 镜像仓库：Docker Hub | 镜像怎么命名、怎么挑、怎么传、离线怎么办？ |
| 5 | 打破次元壁：与外界互联互通 | 容器怎么拷文件、共享目录、映射端口？ |
| 6 | 走近云原生：minikube 环境 | 什么是容器编排？本机怎么起一套 K8s？ |
| 7 | 自动化运维管理：K8s 工作机制 | Master / Node 各有哪些组件？各自干什么？ |
| 8 | YAML：K8s 世界里的通用语 | 声明式与命令式的区别？API 对象怎么描述？ |
| 9 | Pod：最核心的概念 | 为什么要有 Pod 而不是直接用容器？ |
| 10 | Job / CronJob | 为什么不直接用 Pod 跑业务？在线 vs 离线怎么分？ |
| 11 | ConfigMap / Secret | 配置怎么注入？环境变量与 Volume 两种方式差在哪？ |
| 12 | Deployment：应用永不宕机 | 谁保证副本数？扩容、自愈怎么做？ |
| 13 | DaemonSet：看门狗 | 每个节点一份的任务怎么做？污点与容忍度？ |
| 14 | Service：微服务架构的应对之道 | Pod IP 老变，服务发现与负载均衡怎么做？ |
| 15 | Ingress：集群进出流量总管 | 七层路由为何不直接用 Service？IngressClass 为何存在？ |
| 16 | PersistentVolume：数据持久化 | PV / PVC / StorageClass 三者怎么配合？ |
| 17 | PersistentVolume + NFS | 网络共享存储怎么接进集群？动态供给怎么配？ |
| 18 | StatefulSet：有状态应用 | 有状态应用差在哪？数据怎么持久化？ |
| 19 | 滚动更新：平滑升级降级 | 版本怎么标识？更新过程怎么控制与回退？ |
| 20 | 应用保障：让 Pod 更健康 | 资源配额怎么设？三种探针怎么用？ |

---

## 1 被隔离的进程：一起来看看容器的本质

> [!abstract] 本章主线
> 一句话定义：**容器就是一个「特殊的隔离环境」，让进程只能看到有限信息、无法对外界施加影响**。本章四问：容器是什么 → 为什么要隔离 → 和虚拟机有什么区别 → 隔离到底怎么实现。

> [!tip] 复习建议
> 本章是全书的**地基**。务必能默写 **namespace / cgroup / chroot 三件套各自的职责**，以及「容器 vs 虚拟机」对比表（含"同样资源跑 3 个 vs 6 个"这个具体结论）。

### 1.1 容器到底是什么

- 定义：容器 = **一个特殊的隔离环境**，进程在其中只能看到有限信息，也不能对外界环境施加影响。
- 验证实验（原文演示）：运行时多加一个 `-it` 参数，会暂时离开宿主机 Ubuntu 操作系统、进入容器内部；依次执行 `cat /etc/os-release`、`ps`，最后用 `exit` 退出，对比容器内外差异。

```bash
docker run -it alpine sh        # [原文示意] -it 进入容器内的交互 Shell
cat /etc/os-release             # 看到的是容器里的 Alpine，而不是宿主机 Ubuntu
ps                              # 只能看到"干净"的环境：除 Shell(sh) 外没有其他进程
exit                            # 退出容器回到宿主机
```

> [!note] 核心考点
> 容器里 `ps` **只能看到容器自己的进程**（连进程视图都被隔离），看到的是一个全新的 Alpine 操作系统；容器内的应用程序完全看不到外面的 Ubuntu。两个系统互相隔离，像一个"世外桃源"。

> [!warning] 易错点
> `-it` 是 `-i`（交互式，保持 STDIN 打开）+ `-t`（分配伪终端）**两个参数的组合**，不是单一参数。只写 `-i` 没有终端，只写 `-t` 无法输入。

### 1.2 为什么要隔离

| 目的 | 说明 |
|---|---|
| **系统安全** | 让应用程序运行在一个有严密防护的**沙盒（Sandbox）**环境之内 |
| **资源隔离** | 在系统里**切分出一部分资源**，让应用只能使用**指定的配额** |

> [!tip] 复习要点
> 隔离的两个动机必须分开记：**安全**（看不见外面的，主要靠 namespace）与**配额**（用不了超额的，主要靠 cgroup）。

### 1.3 与虚拟机的区别是什么

> [!note] 关键结论
> **容器并不直接运行在 Docker 上，Docker 只是辅助建立隔离环境，让容器基于 Linux 操作系统运行。**

| 对比维度 | 虚拟机（VM） | 容器（Container） |
|---|---|---|
| 虚拟化对象 | **硬件**：Hypervisor 完整虚拟化出一套计算机硬件 | **操作系统层**：直接利用下层计算机的硬件和操作系统 |
| 是否要装 OS | 需要，在虚拟硬件上再安装操作系统才能跑应用 | 不需要，容器直接运行在 Linux 上、共用宿主机内核 |
| 资源消耗 | 硬件虚拟化 + 操作系统都比较"重"，消耗大量 CPU、内存、硬盘 | 比虚拟机少一层，节约 CPU 和内存，非常轻量级 |
| 隔离程度 | **高** | **较低**（多个容器共用操作系统内核） |
| 相同资源可运行应用数 | 约 **3 个**（其余资源用于支撑虚拟化本身） | 约 **6 个**（原文对比图结论） |
| 典型实现 | VirtualBox / VMware / 数据中心的 Hypervisor | Docker 创建的容器 |

- **运行效率是容器相比虚拟机最大的优势**：同样的系统资源，虚拟机只能跑 3 个应用，容器能把这部分资源释放出来、同时运行 6 个应用。
- 两者**不是互相排斥**的，完全可以结合起来使用。

> [!warning] 易错点
> 常见误解①：「容器运行在 Docker 上」——错，Docker 只是**建隔离环境的工具**，容器进程本质跑在宿主机 Linux 内核上。误解②：「容器里没有操作系统」——容器**有**文件系统与用户态（如 Alpine），缺的是**独立内核**。

> [!info] 建议复习原书图表：虚拟机 vs 容器对比图
> 该图左右对比 VM（多一层 Guest OS）与容器（直接复用宿主 OS）的层次结构；核心结论是**容器少一层 Guest OS 因而更轻量、同一资源能跑的应用数约为 VM 的 2 倍，代价是隔离度低于 VM**。

### 1.4 隔离是怎么实现的

奥秘在 Linux 内核里为资源隔离提供的**三种技术**（三者初衷都不是为了实现容器，组合起来才产生"化学反应"）：

| 技术 | 全称 / 本质 | 作用 | 比喻 |
|---|---|---|---|
| **namespace** | Linux Namespace | 创建**独立的文件系统、主机名、进程号、网络等资源空间**，实现系统全局资源与进程局部资源的隔离 | 给进程盖了一间**小板房** |
| **cgroup** | Linux Control Group | 实现对进程的 **CPU、内存等资源的优先级和配额限制** | 给板房加了一个**天花板** |
| **chroot** | change root | **更改进程的根目录**，限制对文件系统的访问 | 给板房铺上了**地砖** |

> [!note] 核心考点（一句话串联）
> namespace 决定**「看得见什么」**（视图隔离），cgroup 决定**「能用多少」**（资源配额），chroot 决定**「根在哪」**（文件系统边界）。三者合起来 = 容器。

> [!question] 自测
> Q：容器里 `ps` 只看到自己、容器里改 hostname 不影响宿主机，分别对应什么技术？
> A：分别是 **PID namespace**（进程号空间隔离）与 **UTS namespace**（主机名隔离），都属于 namespace 族。

---

## 2 容器化的应用：会了这些你就是 Docker 高手

> [!abstract] 本章主线
> 把第 1 章的定义落到实践上：**容器 = 被隔离的进程**；那么"应用 + 环境"如何固化成可分发的形态？答案是**镜像**。本章讲清镜像与容器的**动静关系**，以及最常用的**镜像操作**与**容器操作**命令。

> [!tip] 复习建议
> 本章九个命令 `pull / images / rmi / run / ps / exec / stop / start / rm` 是后面所有操作的前提，参数和互相之间的区别（尤其 `rm` vs `rmi`）要能脱手写出来。

### 2.1 什么是容器化的应用

- 运行容器**不是从零开始**，而是**先拉取镜像（image），再从镜像启动容器**。这两步基于标准的 Linux 系统调用和只读的镜像文件，所以**无论在哪种操作系统上、使用哪种容器实现技术，都会得到完全一致的结果**。
- 容器是由操作系统动态创建的 → 必然可以把它的**初始环境固化下来、保存成一个静态文件**（镜像）。镜像把运行进程所需要的**文件系统、依赖库、环境变量、启动参数**等所有信息打包整合到一起。

> [!note] 核心对比：镜像 vs 安装包 vs 容器
> | 对象 | 内容 | 特点 |
> |---|---|---|
> | 镜像 | 不仅有基本的可执行文件，还有**应用运行时的整个系统环境** | 跨平台便携性与兼容性极好：Ubuntu 上开发打包，CentOS 上直接跑，无需考虑环境依赖 |
> | tar / rpm / deb 安装包 | 基本的可执行文件 | 依赖宿主已有环境 |
> | 容器 | 镜像运行起来的实例 | 动态 |
>
> 一句话：**镜像就是静态的应用容器，容器就是动态的应用镜像。**

- 「容器化的应用」/「应用的容器化」= 应用程序**不再直接和操作系统打交道**，而是封装成镜像、再交给容器环境去运行。

> [!tip] 复习类比
> 原文比喻：容器是"世外桃源"（被隔离的进程），镜像是这个房子的"**样板间**"；把样板间搬到哪儿，操作系统都能据此快速重建容器，运行环境永远一致。

### 2.2 常用的镜像操作有哪些

| 命令 | 作用 | 要点 |
|---|---|---|
| `docker pull <名字:标签>` | 从远端仓库拉取镜像 | 不写标签时用默认 `latest` |
| `docker images` | 列出本地已有镜像 | 输出列含 REPOSITORY / TAG / IMAGE ID |
| `docker rmi <名字:标签>` | 删除不再使用的镜像，节约磁盘 | `rmi` = **remove image** |

**镜像的命名规则**

- 完整名字 = **名字 + 标签**，中间用 `:` 连接。名字表明应用身份（`busybox`、`alpine`、`nginx`、`redis`）；标签用于区分不同版本，**任何字符串都可以**：
  - `3.15` —— 纯数字版本号
  - `jammy` —— 项目代号
  - `1.21-alpine` —— 版本号 + 操作系统名
- `latest` 是**默认标签**：只提供名字没有附带标签，就使用 `latest`。

> [!note] 核心考点：IMAGE ID
> - IMAGE ID 是镜像的**唯一标识**（像身份证号）；`docker images` 输出里的两个镜像 `nginx:1.21-alpine` 与 `nginx:alpine` **IMAGE ID 完全相同**（原文示例均为 `a63aa…`），说明同一个镜像可以打不同标签。
> - 类比：人的身份证唯一，但可以有大名、小名、昵称；**同一个镜像打多个标签便于在不同场合理解**。
> - Docker 为 IMAGE ID 提供"**短路**"操作：本地使用时不必写全十六进制串，**通常写出前三位**就能快速定位；镜像数量少时用两位甚至一位也可以。

> [!warning] 易错点
> `docker rmi` **不写标签就删的是 `latest`**（原文第一个 `rmi` 就是这么删掉 Redis 镜像的）；用 IMAGE ID 前缀删除时（原文第二个 `rmi` 用前三位 `d4c`）要确保前缀**没有歧义**。

### 2.3 常用的容器操作有哪些

基本格式：**`docker run [设置参数] [镜像名或 ID] [附加的运行命令]`**

```bash
docker run -h srv alpine hostname      # [原文示意] 用 alpine 镜像运行 hostname 程序输出主机名
```

| `docker run` 参数 | 含义 | 使用场景 |
|---|---|---|
| `-it` | 开启交互式操作的 Shell，可直接进入容器内部（像登录虚拟机） | 需要进去看环境时；实测要注意它**占用当前终端** |
| `-d` | 让容器在**后台**运行 | 启动 Nginx、Redis 等服务器程序 |
| `--name` | 给容器起名字，方便查看；**不是必须的**，不用则由 Docker 分配随机名 | 便于后续引用 |

- 容器也有 `CONTAINER ID`，作用与镜像的 `IMAGE ID` 一样，**唯一标识容器**，同样支持前几位短路写法。

**容器全生命周期命令**

| 命令 | 作用 | 备注 |
|---|---|---|
| `docker ps` | 查看**运行中**的容器 | `-it` 启动时会占用终端，需另开窗口执行 |
| `docker exec -it <容器> sh` | 在**已经存在**的容器里执行另一个程序 | 与 `run` 效果类似，但**不会创建新容器**；最常见用法是打开 Shell"登录"进去看状态或日志 |
| `docker stop <容器>` | 停止运行中的容器 | 可用容器名，也可用 CONTAINER ID **前三位** |
| `docker ps -a` | 查看系统里**所有**容器，**包括已停止的** | 停止 ≠ 销毁 |
| `docker start <容器>` | 再次启动已停止的容器 | — |
| `docker rm <容器>` | **彻底删除**容器 | 注意没有字母 `i`，**只删容器不删镜像** |

> [!warning] 易错点：`rm` vs `rmi`
> `docker rm`（删容器）与 `docker rmi`（删镜像）**只差一个字母 i**。另外容器被 `stop` 后 `docker ps` 看不到，但数据仍在，`docker ps -a` 可见、`docker start` 可复活，只有 `rm` 才彻底删除。

> [!tip] 扩展：`--rm` 让容器"用完即焚"
> 不加 `--rm` 时，稍不注意系统会遗留大量"死"容器占用资源。`docker run` 加 `--rm` 会告诉 Docker **不保存容器，运行完毕就自动清除**，省去手工管理容器的麻烦。典型组合：`docker run -d --rm --name redis1 redis`。

> [!question] 自测
> Q：`docker run -it --name redis1 redis` 之后，如何在不中断它的情况下再开一个 Shell 进去查日志？
> A：另开终端执行 `docker exec -it redis1 sh`；容器已存在，`exec` 不会新建容器。
> Q：跑一次性任务时怎么避免留下"死"容器？
> A：`docker run --rm ...`，容器结束即自动删除。

---

## 3 创建容器镜像：如何编写正确、高效的 Dockerfile

> [!abstract] 本章主线
> 一句话界定：**镜像是一个打包文件，里面包含应用程序及其运行所依赖的环境**。本章先把镜像内部机制拆穿（**分层 Layer + Union FS**），再给出 Dockerfile 的指令语法、最佳实践，最后解释 `docker build` 的 C/S 工作模型与"构建上下文"。

> [!warning] 语料勘误
> 语料第 3 章开头（原文"小结"前的导语段落）存在少量 OCR 错字与断句残缺，本章内容以原文明确陈述的技术要点为准，不据残缺段落臆测。

### 3.1 镜像的内部机制是什么

- 镜像打包内容包括：应用程序 + 运行依赖环境（**文件系统、环境变量、配置参数**等）。
- 环境变量、配置参数用一个 **manifest 清单**就能管理；真正麻烦的是**文件系统**：为保证容器运行环境一致，镜像必须把应用程序所在操作系统的**根目录（`rootfs`）**都包含进来。

> [!note] 关键前提
> rootfs 里**不包含系统内核** —— 容器共享宿主机的内核。这是容器比虚拟机轻的根本原因，也是隔离度不如 VM 的根本原因。

**为什么必须分层（Layer）**

- 反例推算：若有一千个镜像都基于 Ubuntu 打包，就会**重复一千次 Ubuntu 根目录**，对磁盘存储和网络传输都是巨大浪费。
- 解法：**把重复部分抽取出来只存一份**，让一千个镜像**共享**这部分数据 → 这就是容器镜像的重大创新点：**分层，术语叫 "Layer"**。

| 机制 | 说明 |
|---|---|
| 层的性质 | 每层都是**只读不可修改**的一组文件 |
| 层之间 | 相同层**可以在镜像之间共享**，多个层像搭积木一样堆叠 |
| 合成方式 | 用 **Union FS（联合文件系统）** 技术把这些层合并起来，形成容器最终看到的文件系统 |
| 查看命令 | `docker inspect <image>` 查看镜像的分层信息 |

> [!info] 建议复习原书图表：镜像分层（Layer）+ Union FS 结构图 / `docker inspect nginx:alpine` 输出截图
> 原文用 `nginx:alpine` 举例，明确该镜像**一共有 6 个 Layer**；核心结论是**镜像不是平坦结构而是只读层的堆叠，层可跨镜像共享，从而彻底消除 rootfs 冗余、节约磁盘与网络成本**。

> [!note] 核心考点：pull / rmi 的"奇怪输出"是什么
> 使用 `docker pull`、`docker rmi` 时那些看起来奇怪的输出信息，**其实就是镜像里的各个 Layer**。Docker 的行为规则：
> - 下载时：会**检查是否有重复层**，本地已存在就**不会重复下载**；
> - 删除时：某层**被其他镜像共享则不会删除**。
>
> 这样才能节约磁盘和网络成本。

> [!warning] 易错点
> 「镜像=一个整块大文件」是错的。镜像 = **多个只读层 + 清单**；容器运行时在最上层加一个**可写层**（容器层），这也是容器本身很轻、启动很快的原因。

### 3.2 Dockerfile 是什么

- 比喻链：容器 = "**小板房**"，镜像 = "**样板间**"，那么造样板间的"**施工图纸**"就是 **Dockerfile**。
- Dockerfile 本身非常普通：**一个纯文本**，里面记录了一系列**构建指令**（选择基础镜像、拷贝文件、运行脚本等）。
- **每个指令都会生成一个 Layer**；Docker **顺序执行**文件里的所有步骤，最后创建出新镜像。

**最小可运行 Dockerfile（原文示例）**

```dockerfile
# 第一条指令必须是 FROM：选择基础镜像，相当于"打地基"
FROM busybox
# CMD：指定 docker run 启动容器时默认运行的命令
CMD echo "hello world"
```

> [!note] 核心考点：`FROM` 与 `CMD`
> - `FROM`：**所有 Dockerfile 都必须以它开始**（构建的基础镜像），示例里用 `busybox`。
> - `CMD`：指定 `docker run` 启动容器时**默认运行的命令**，示例里输出字符串 "hello world"。

**构建与运行**

```bash
docker build -f Dockerfile .      # -f 指定 Dockerfile 文件名；后面的"."是"构建上下文"
docker images                     # 新镜像暂时没有名字，显示为 <none>，但已有 IMAGE ID
docker run <IMAGE ID>             # 可直接用 IMAGE ID 运行/查看
```

- `docker build` 会**逐行读取并执行** Dockerfile 里的指令，**依次创建镜像层**，最后生成完整镜像。
- `-f` 后面**必须跟一个文件路径**，叫"**构建上下文**"（build's context），这里只是一个简单的点号，表示当前路径。

> [!warning] 易错点
> `docker build -f Dockerfile .` 末尾那个 **`.`（构建上下文）不能省略**——即使 `-f` 已经指定了 Dockerfile 路径，daemon 也需要知道打包上传哪个目录。忘记写 `.` 是最常见的构建报错原因。

### 3.3 怎样编写正确、高效的 Dockerfile

**常用指令速查表**

| 指令 | 作用 | 要点 / 最佳实践 |
|---|---|---|
| `FROM` | 选择基础镜像 | **必须是第一条指令**；关注安全与体积 → **Alpine**；关注运行稳定性 → **Ubuntu / Debian / CentOS** |
| `COPY` | 把本机文件拷进镜像 | 用法近似 Linux `cp`；**源文件必须是"构建上下文"路径内的**，不能随意指定；要用专门目录 + 指定上下文 |
| `RUN` | 执行任意 Shell 命令（更新系统、安装应用、下载文件、创建目录、编译程序） | Dockerfile 里**一条指令只能是一行**，所以长命令用续行符 `\` 换行、命令之间用 `&&` 连接，逻辑上仍是一行 |
| `ARG` | 构建期变量 | **只在镜像构建过程中可见，容器运行时不可见**；可用于 `FROM` 中（如定义基础镜像名） |
| `ENV` | 环境变量 | **构建过程 + 容器运行时都可见**，运行时以环境变量形式被应用程序使用 |
| `EXPOSE` | **声明**容器对外服务的端口号 | 对 Node.js / Tomcat / Nginx / Go 等微服务系统很有用 |
| `CMD` | 容器启动默认命令 | 见 3.2 |

> [!note] 核心考点：`ARG` vs `ENV`
> | 维度 | `ARG` | `ENV` |
> |---|---|---|
> | 构建期可见 | ✅ | ✅ |
> | 容器运行期可见（作为环境变量） | ❌ | ✅ |
> | 可否用于 `FROM` | ✅（原文明确：可定义基础镜像名用在 `FROM` 里） | — |
>
> 一句话：`ARG` 是"施工期间的临时标记"，`ENV` 是"交付后仍然生效的房间配置"。

**RUN 指令的两种组织方式**

```dockerfile
# 方式一：续行符 + &&（保证逻辑上是一条 RUN 指令）
RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates \
    && rm -rf /var/lib/apt/lists/*
```

```dockerfile
# 方式二（原文推荐的变通技巧）：Shell 命令集中到脚本，COPY 进去再 RUN
COPY setup.sh /tmp/
RUN chmod +x /tmp/setup.sh && /tmp/setup.sh
```

> [!tip] 为什么推荐方式二
> 原文理由：超长 `RUN` 指令**很不美观**，且一旦写错，**每次调试都要重新构建、很麻烦**。把命令集中到脚本文件、用 `COPY` 拷进去再 `RUN` 执行，改脚本即可反复调试。

> [!warning] 易错点：层数膨胀
> **每个指令都会生成一个镜像层**，所以**不要滥用指令，尽量精简合并**，否则太多层会导致镜像臃肿不堪。典型反模式：把 `apt-get update` 与 `apt-get install` 拆成两条 `RUN`（还会踩到缓存失效问题）。

### 3.4 docker build 是怎么工作的

- **C/S 模型**：命令行 `docker` 只是一个**简单的客户端**，真正的镜像构建工作由服务器端的 **Docker daemon** 完成。
- 因此客户端只能把"**构建上下文**"目录**打包上传**给 daemon（命令行中可以看到 `Sending build context to Docker daemon`），服务器才能拿到本地的这些文件。

> [!note] 核心考点：构建上下文（Build Context）
> - 构建上下文**与 Dockerfile 并没有直接关系**，它其实指定了**要打包进镜像的一些依赖文件**。
> - `COPY` **只能使用基于构建上下文的相对路径**，因为 **Docker daemon 看不到本地环境**，只能看到打包上传上来的那些文件。
> - 麻烦点：目录里即使有 `readme`、`.git`、`.svn` 等不需要的文件，Docker 也会**一股脑打包上传，效率很低**。

**解决办法：`.dockerignore`**

- 在"构建上下文"目录里建立 `.dockerignore` 文件，**语法与 `.gitignore` 类似**，排除不需要的文件。

**Dockerfile 文件名约定**

| 场景 | 做法 |
|---|---|
| 一般情况 | 命令行用 `-f` **显式指定** Dockerfile |
| 省略 `-f` | Docker 会在**当前目录**下找名字正好是 `Dockerfile` 的文件 |
| 单一构建目标 | 文件**直接叫 "Dockerfile" 最省事** |

**给镜像起名：`-t` 参数**

```bash
docker build -t my-app:1.0 .      # -t 指定镜像标签（tag），构建完成后自动加名字
```

- 不加 `-t`：构建出来的镜像**只有 IMAGE ID 没有名字**，不方便。
- 名字必须**符合第 2 章的命名规范**：用 `:` 分隔名字和标签；**不提供标签默认是 `latest`**。也可以在 `docker build -t` 时就起好带用户名的完整名字（见第 4 章）。

> [!warning] 易错点
> `-f` 与 `-t` 不要混：`-f` 指定**Dockerfile 文件路径**，`-t` 指定**产出镜像的名字/标签**。另外，如果想让 `-f` 省略也生效，文件名必须一字不差地叫 `Dockerfile`（大小写敏感）。

### 3.5 小结

1. 容器镜像由**多个只读的 Layer** 构成，同一个 Layer 可以被不同镜像共享，**减少存储和传输成本**。
2. Dockerfile 是构建镜像的"施工图纸"：**纯文本 + 顺序执行的指令**，每条指令生成一个层。
3. 编写要点：`FROM` 必须第一条且基础镜像要权衡安全/体积/稳定性；`COPY` 限于构建上下文；`RUN` 要合并/脚本化；`ARG` 只活到构建期、`ENV` 活到运行期；用 `EXPOSE` 声明端口；**指令要精简合并，否则层数过多导致镜像臃肿**。

> [!note] 复习锚点
> 本章最容易在两个地方丢分：① **"为什么分层"**（消除 rootfs 冗余、跨镜像共享）；② **`ARG` / `ENV` 的可见性差异**。`docker pull` / `docker rmi` 输出里的那些条目就是 Layer。

---

## 4 镜像仓库：该怎样用好 Docker Hub 这个宝藏

> [!abstract] 本章主线
> 镜像**只在本地没意义**，必须能分发。本章讲：Registry 是什么 → Docker Hub 是什么 → 怎么按要求挑选镜像（官方/认证/半官方/民间）→ 标签怎么读版本 → 怎么上传 → **离线环境怎么办**。

### 4.1 什么是镜像仓库（Registry）

- 镜像仓库的术语叫 **Registry**，直译"**注册中心**"，意思是**所有镜像的 Repository 都在这里登记保管**。
- 类比：**手机上的应用商店**，里面分门别类存放着许多容器化的应用，需要什么去找一下就行。
- 工作流程：`docker pull` → 先到 **Docker daemon** → 再到 **Registry** → **只有 Registry 里存有镜像才能真正下载到本地**。

### 4.2 什么是 Docker Hub

- 使用 `docker pull` 时**并没有明确指定镜像仓库**，此时 Docker 会使用**默认的镜像仓库**，就是大名鼎鼎的 **Docker Hub**（`https://hub.docker.com/`）。
- Docker Hub 里**不仅有 Docker 自己打包的镜像**，而且**对公众免费开放，任何人都可以上传自己的作品**。
- 在搜索框输入关键字（如 Nginx、MySQL）会给出**几百几千个**搜索结果 —— "乱花迷人眼"，所以有了下一节的挑选方法。

### 4.3 如何在 Docker Hub 上挑选镜像

> [!note] 核心考点：镜像的四个等级（按可信度从高到低）

| 等级 | 标识 / 描述 | 说明 | 例子 |
|---|---|---|---|
| **官方镜像** | Docker 公司官方提供 | 经**严格漏洞扫描与安全检测**；支持 **x86_64、arm64 等多种硬件架构**；文档清晰易读；**构建镜像的首选、编写 Dockerfile 的最佳范例**；目前**大约 100 多个**，囊括各种流行技术 | Nginx 官方镜像（源码 `github.com/docker-library/official-images`） |
| **认证镜像** | "**Verified publisher**"（认证发行商） | 颇具规模的大公司，在 Docker Hub 开了认证账号发布自己打包的镜像 | Bitnami、Rancher、Ubuntu |
| **"半官方"镜像** | 公司账号发布但**未经 Docker 正式认证** | 因为成为 Verified publisher **要给 Docker 公司交钱**，很多公司不想花这笔"冤枉钱"；有被"冒名顶替"的可能，需留心鉴别；**一般来说也比较可靠** | OpenResty |
| **民间镜像** | 个人上传 | 受条件所限，**测试不完全甚至没有测试**，质量难以保证，下载需小心谨慎 | 个人账号镜像 |

> [!warning] 易错点
> 不是"非官方 = 不可靠"。**"半官方"与"民间"要分开看**：前者是公司官方账号发布、只是没付费认证（如 OpenResty），后者才是风险最大的个人上传镜像。

**辅助判断指标（"好评"数）**

- 除了是否官方认证，还要结合**下载量、星数（stars）、更新历史**综合判断镜像质量。

**命名：如何区分不同作者的同一个应用？**

- Docker Hub 使用与 GitHub **同样的规则**："**用户名 / 应用名**"的形式。
- 因此使用 `docker pull` 下载**非官方镜像**时，**必须把用户名带上**，否则默认使用官方镜像。

```bash
docker pull bitnami/nginx       # 带用户名 → 拉 Bitnami 的 nginx
docker pull ubuntu/nginx
docker pull rancher/nginx
docker pull nginx               # 不带用户名 → 官方 nginx
```

### 4.4 Docker Hub 上镜像命名的规则是什么

> [!note] 核心考点：为什么不能在生产里用 `latest`
> 直接用默认的 `latest` 虽然简单方便，但在**生产环境里是一种非常不负责任的做法，会导致版本不可控**。必须理解标签含义再进行挑选。

**标签格式 ≈ 应用的版本号 + 操作系统**

| 组成部分 | 规则 | 示例 / 明细 |
|---|---|---|
| 版本号 | 基本都是**主版本号 + 次版本号 + 补丁号**；正式发布前还可能出 **rc 版**（候选版本，release candidate） | Redis 官方镜像为例 |
| 操作系统（简单派） | 直接用数字版本号 | `alpine3.15`、CentOS |
| 操作系统（代号派） | 采用**代号**形式 | **Ubuntu 18.04 = bionic**、**Ubuntu 20.04 = focal**；**Debian 9 = stretch**、**Debian 10 = buster**、**Debian 11 = bullseye** |
| 体积/内容标记 | `slim` = 经过精简；`fat` = 含较多辅助工具 | **slim 镜像较小、运行效率高**；**fat 镜像较大、适合开发调试** |

> [!info] 建议复习原书图表：Docker Hub 官方 Redis 镜像标签列表截图
> 核心结论：**同一个应用名下的众多 tag 其实是"版本号 × 操作系统 × slim/fat"的笛卡尔积**，选标签就是同时选择这三者；生产环境必须写死具体 tag 而非 `latest`。

### 4.5 该怎么上传自己的镜像

**只需 4 个步骤**

| 步骤 | 操作 | 命令 / 说明 |
|---|---|---|
| 1 | 在 Docker Hub 上**注册**一个用户 | — |
| 2 | 本机用 `docker login` **认证身份登录** | 原文示例用户名 `chronolaw` |
| 3 | 用 `docker tag` 给镜像改成**带用户名的完整名字**（关键步骤） | 表示镜像属于该用户；**或更简单**：直接用 `docker build -t` 在创建镜像时就起好名字 |
| 4 | 用 `docker push` 推送上去 | 发布工作大功告成 |

```bash
docker login -u chronolaw                       # 第 2 步：登录
docker tag  my-app:1.0 chronolaw/my-app:1.0     # 第 3 步：打带用户名的标签
docker push chronolaw/my-app:1.0                # 第 4 步：推送
# 或者构建时就起好名字：docker build -t chronolaw/my-app:1.0 .
```

> [!tip] 补充
> 推送后登录 Docker Hub 网站可验证效果：**会自动生成页面模板**，还能进一步丰富完善（添加描述信息、使用说明等）。

### 4.6 离线环境该怎么办

> [!warning] 场景限制
> 企业内网的离线环境**连不上外网**，自然不能用 `docker push` / `docker pull` 推送拉取镜像。

**方案（两条路）**

| 方案 | 做法 | 评价 |
|---|---|---|
| **① 自建私有 Registry（推荐）** | 在内网环境里**仿造 Docker Hub**，创建自己的私有 Registry 服务管理镜像。成熟方案：**Docker Registry**、**CNCF Harbor** | **最佳方法** |
| **② `docker save` / `docker load` 归档（应急）** | 把镜像**导出成压缩包**、或从压缩包导入 Docker；压缩包非常容易保管和传输，可联机拷贝、FTP 共享、甚至存 U 盘随身携带 | 比较"原始"，但**简单易行，可作为临时应急手段** |

```bash
docker save my-app:1.0 -o my-app.tar      # -o 输出到文件
docker load -i my-app.tar                 # -i 从文件导入
```

> [!note] 核心考点：`save` / `load` 的 `-o` / `-i`
> 这两个命令**默认使用标准流作为输入输出**（为了方便 Linux 管道操作），所以一般会**用 `-o`、`-i` 参数改用文件形式**。记法：`-o` = output（导出到文件），`-i` = input（从文件导入）。

### 4.7 小结

1. **镜像仓库（Registry）** 是提供综合镜像服务的网站，最基本的功能是**上传和下载**。
2. **Docker Hub** 是目前最大的镜像仓库，拥有许多高质量镜像；挑选标准：**官方认证、下载量、星数等需综合评估**。
3. 镜像有很多版本，应**根据版本号和操作系统仔细确认合适的标签**。
4. 在 Docker Hub 注册后即可上传自己的镜像：**`docker tag` 打标签 → `docker push` 推送**。
5. 离线环境：可以**自建私有镜像仓库**，或用 **`docker save` 存成压缩包、`docker load` 恢复成镜像**。

> [!question] 自测
> Q：生产环境为什么不该用 `latest`？Debian 11 和 Ubuntu 20.04 的代号分别是什么？匿名 CLI 环境怎么把镜像给到内网机器？
> A：`latest` 会导致**版本不可控**；Debian 11 = **bullseye**，Ubuntu 20.04 = **focal**；`docker save xx -o xx.tar` 拷贝进内网后再 `docker load -i xx.tar`。

---

## 5 打破次元壁：容器该如何与外界互联互通

> [!abstract] 本章主线
> 对于 Nginx、Redis、MySQL 这类**后台服务应用**，容器运行在"沙盒"里完全与外界隔离 → **无法对外提供服务，就失去了价值**，此时隔离反而成了**负面特性**。所以容器的"小板房"不应该是完全密闭的铁屋子，而应当给它**开几扇门窗**，让应用在"足不出户"的情况下也能与外界交换数据 —— **"有限的隔离"才是真正需要的运行环境**。
> 本章开四扇窗：`docker cp`（拷文件）→ `-v`（共享目录）→ 三种网络模式（网络互通）→ `-p`（端口映射）。

> [!tip] 复习建议
> `-v` 与 `-p` 的语法**高度对称**（都是 `宿主机:容器`、都用 `:` 分隔），务必一起记，且不要写反方向。

### 5.1 如何拷贝容器内的数据

- `docker cp` 用法很简单，类似 Linux 的 `cp` / `scp`：指定**源路径（src path）**和**目标路径（dest path）**即可。
- **方向判断规则：看源路径在哪边** —— 源路径是宿主机 = 拷**进**容器；源路径是容器 = 拷**出**容器。
- 容器路径必须用**容器名或容器 ID** 指明是哪个容器的路径。

```bash
docker run -d --rm redis          # 后台运行 Redis，--rm 结束后自动删除；ps 可见容器 ID 前三位 "062"
docker cp a.txt 062:/tmp          # 宿主机 → 容器：把当前目录 a.txt 拷进容器的 /tmp
docker exec -it 062 sh            # 进容器确认 /tmp 下已有 a.txt
docker cp 062:/tmp/a.txt ./b.txt  # 容器 → 宿主机：把两个路径调换位置即可
```

> [!warning] 易错点
> 容器侧路径的写法是 `容器名或ID:路径`（例如 `062:/tmp`），**冒号紧贴 ID 后面、不能有空格**；拷出与拷进只是**交换两个路径的位置**，命令本身不变。

> [!note] 适用边界
> `docker cp` 适合"偶尔一两次"的简单数据交换。若容器运行时**经常有文件来往互通**，反复拷来拷去**既麻烦又容易出错** → 用 5.2 的目录挂载。

### 5.2 如何共享主机上的文件

- 思路来源：虚拟机的"**共享目录**"功能 —— 在宿主机开一个目录，"挂载"进虚拟机，两边共享同一个目录，**一边改动另一边立刻可见**，没有数据拷贝、效率高。容器提供了同样的能力。
- 用法：在 `docker run` 启动容器时使用 **`-v`** 参数，格式：**`宿主机路径:容器内路径`**。

```bash
docker run -d --rm -v /tmp:/tmp redis     # 让容器共享宿主机的 /tmp 目录
```

- 验证：在容器里 `/tmp` 下删除文件、建立新目录，回头看宿主机**修改即时同步**，说明两者确实共享了该目录。

> [!note] 核心价值：不污染本机环境的开发测试
> 原文举例：本机只有 **Python 2.7**，但想用 Python 3 开发；同时装两个版本很容易把系统搞乱。做法：
> 1. `docker pull` 拉取一个 **Python 3 镜像** —— 打包了完整运行环境 + 运行隔离，**不会影响现有 Python 2.7**；
> 2. 在本地某目录编写 Python 代码，用 **`-v`** 让容器共享这个目录；
> 3. 在容器里用 Python 3 装包、运行脚本做开发。
>
> 结论：`-v` 方式**比把文件打包进镜像或 `docker cp` 更灵活**，非常适合有**频繁修改**的开发测试工作。

> [!warning] 易错点
> `-v` 的顺序是 `宿主机路径:容器内路径`，写反会导致宿主机目录被容器内容（常为空）"覆盖"或挂载到错误位置。另外挂载是**运行时**决定的，写进 Dockerfile 的 `VOLUME` 只声明意图，不构成挂载。

### 5.3 如何实现网络互通

**Docker 提供的三种网络模式**

| 模式 | 含义 | 启用方式 | 优点 | 缺点 |
|---|---|---|---|---|
| **null** | **没有网络**，但允许其他网络插件自定义网络连接 | `--net=none` | 最灵活（交给 **CNI**/第三方插件） | 容器自身无网络 |
| **host** | **直接使用宿主机网络**，相当于去掉了容器的网络隔离（**其他隔离依然保留**），所有容器共享宿主机的 IP 地址和网卡 | `--net=host` | **没有中间层**，通信效率高 | **缺少隔离**，运行太多容器容易导致**端口冲突** |
| **bridge** | **桥接模式**：类似现实世界的交换机/路由器，但由软件虚拟出来；容器和宿主机通过**虚拟网卡**接入网桥（**docker0**），彼此可正常收发数据包 | `--net=bridge`（**默认即此模式，一般不必显式指定**） | 有隔离、端口可映射 | 多了虚拟网桥和网卡，**通信效率比 host 低一些** |

```bash
docker run -d --rm --net=host nginx:alpine      # host 模式
docker run -d --rm nginx:alpine                 # bridge 模式（默认，不必写 --net=bridge）
docker run -d --rm redis                        # 同上
```

> [!info] 建议复习原书图表：host 模式与 bridge 模式网络结构图
> 两图对比 host（容器直接挂在宿主机网络栈上）与 bridge（容器通过虚拟网卡接入虚拟网桥 docker0）；核心结论是**bridge 多一层虚拟设备换来的是网络隔离与端口映射能力，代价是转发效率略低于 host**。

**验证方式（原文演示）**

- host 模式下：本机与容器分别执行 `ip addr`，输出**完全一样**（都是一个网卡 `ens160`、IP `192.168.10.208`）→ 证明 Nginx 容器**确实与本机共享网络栈**。
- bridge 模式下：容器里的网络设置与宿主机**完全不同** —— `eth0` 是虚拟网卡，IP 是 **B 类私有地址 `172.17.0.2`**（Redis 容器里没有 `ip` 命令，只能在 Nginx 容器里执行验证）。
- 也可用 `docker inspect` 直接查看容器 IP：

> [!note] 核心考点：bridge 的默认网段
> 原文实测两个容器 IP 分别是 **`172.17.0.2`**、**`172.17.0.3`**，宿主机是 **`172.17.0.1`** —— 都在 Docker 的默认网段 **`172.17.0.0/16`**（对应网桥 `docker0`），因此**彼此之间可以用 IP 地址直接网络通信**。

### 5.4 如何分配服务端口号

- 问题背景：编写 Dockerfile 时用 `EXPOSE` **声明**容器对外端口号。但**一台主机上的端口号数量有限**，且多个服务不能冲突；打包镜像时通常用**默认端口**，容器运行起来**很容易因为端口号被占用而无法启动**。
- 解法：加一个"**中间层**"，由容器环境（Docker）**统一管理分配端口号**，在**本机端口与容器端口之间做"映射"** —— 容器内部仍用自己的端口，**外界看到的是另一个端口**，从而避免冲突。

```bash
# -p 本机端口:容器端口（形式与 -v 很像，都用 : 分隔）
docker run -d -p 80:80   --rm nginx:alpine     # 本机 80   → 容器 80
docker run -d -p 8080:80 --rm nginx:alpine     # 本机 8080 → 容器 80（两个容器都用 80，但对外不冲突）
curl 127.0.0.1:80                              # 验证第一个容器
curl 127.0.0.1:8080                            # 验证第二个容器
docker ps                                      # 在 PORTS 栏直观看到端口映射情况
```

> [!warning] 易错点（三个都必须满足）
> 1. 端口映射**必须使用 bridge 模式**（host 模式下容器直接用宿主机端口，映射无意义且必然冲突）；
> 2. `-p` 的顺序是 **本机端口:容器端口**，与 `-v` 一致（**宿主机在前**）；
> 3. `EXPOSE` 只是**声明/文档作用**，真正让外界能访问的是 `docker run -p`；不写 `EXPOSE` 也能 `-p` 成功。

### 5.5 小结

1. **`docker cp`** 可以在容器和主机之间互相拷贝文件，**适合简单的数据交换**。
2. **`docker run -v`** 可以让容器和主机**共享本地目录**，免去拷贝操作，提升工作效率。
3. **host 网络模式**让容器与主机**共享网络栈**，效率高但容易导致端口冲突。
4. **bridge 网络模式**实现了一个**虚拟网桥**，容器和主机都在一个**私有网段**内互联互通。
5. **`docker run -p`** 可以把主机的端口号**映射**到容器的内部端口号，解决潜在的端口冲突问题。

> [!question] 自测
> Q：想让本机 9000 端口访问容器里监听 80 的 Nginx，且与另一个 Nginx 共存，命令怎么写？为什么不能用 host 模式？
> A：`docker run -d -p 9000:80 nginx:alpine`；host 模式容器直接占用宿主机端口，两个 Nginx 会争抢 80 端口而冲突。

---

## 6 走近云原生：如何在本机搭建小巧完备的 Kubernetes 环境

> [!abstract] 本章主线
> 从"单机玩容器"跨到"集群玩容器"：先确立 **容器编排（Container Orchestration）** 这个基础概念 = **容器之上的管理、调度工作**；再给出 Kubernetes 的定义（**生产级别的容器编排平台和集群管理系统**）；最后用 **minikube** 在本机搭出一个"小巧完备"的单节点集群，并用 `kubectl` 跑通第一个 Nginx。

> [!tip] 复习建议
> 本章是**动手章节**，要记住两个客户端的分工： **`minikube` 管集群环境，`kubectl` 操作实际 Kubernetes 功能**（比 Docker 多一层，这层区别很容易忘）。

### 6.1 什么是容器编排

- 定义：**这些容器之上的管理、调度工作**，就是这些年最流行的词汇：**"容器编排"（Container Orchestration）**。

> [!note] 什么时候才需要编排
> 单机几条 `docker run` 尚可手工应付；一旦容器数量、节点数量上去，"谁跑在哪台机器、挂了怎么拉起、怎么扩容、网络怎么通"就不再是手工能解决的 —— 这正是 **容器编排** 要解决的问题。

### 6.2 什么是 Kubernetes

- 定义：**Kubernetes 就是一个生产级别的容器编排平台和集群管理系统**。
- 它是官网（见 6.3）推荐的本机环境的运行主体。

### 6.3 什么是 minikube

- 现实障碍：Kubernetes 一般**运行在大规模的计算集群上，管理很严格**，个人很难有实际操作环境。
- Kubernetes 官方为了解决本机没有实操环境的问题，在官网 `https://kubernetes.io/zh/docs/tasks/tools/`，推荐的有**两个：`kind` 和 `minikube`**，都能**在本机上运行完整的 Kubernetes 环境**。

> [!note] 核心对比：kind vs minikube
> | 维度 | kind | minikube |
> |---|---|---|
> | 本质 | 基于 Docker，"**Kubernetes in Docker**" | "**迷你**"版本的 Kubernetes |
> | 功能 | **功能少**，用法简单 | 集成 Kubernetes **绝大多数功能特性** |
> | 速度/上手 | 运行速度快、容易上手 | 稍重，但"小而美" |
> | 标准功能 | **缺少**很多标准功能，如**仪表盘、网络插件** | 有核心容器编排功能 + **丰富插件**（Dashboard、GPU、Ingress、Istio、Kong、Registry 等） |
> | 定制 | **很难定制化** | 可定制 |
> | 发布时间 / 版本 | — | **2016 年发布**，一直积极开发维护，**紧跟 Kubernetes 版本更新**，同时**兼容较旧版本（最多只到之前的 6 个小版本）** |
> | 体积 | — | 可执行文件 **不到 100MB**，运行镜像 **不过 1GB** |
> | 适用人群 | 适合**有经验的** Kubernetes 用户做快速开发测试，**不太适合学习研究** | 原书推荐：**学习 Kubernetes 选 minikube** |

> [!info] 建议复习原书图表：kind / minikube 在本机上的结构示意
> 核心结论：**两者都用容器/虚拟机承载一整套 K8s 控制面**，但 minikube 保留了完整的功能与插件矩阵（因此适合学习），kind 以极简换取速度（因此适合 CI 与快速验证）。

### 6.4 如何搭建 minikube 环境

> [!note] 版本锚点（原文)
> minikube 最新版本 **1.25.2**，支持的 Kubernetes 版本是 **1.23.3** —— 原书选定它作为学习工具。

**安装 minikube**

- minikube **不在系统自带的 apt/yum 软件仓库里**，必须自己去网上找安装包。
- 好处：它用 **Go 语言开发，整体就是一个二进制文件，没有多余的依赖**，所以安装非常简单，**只需要用 `curl` 或 `wget` 下载**。

```bash
# Linux amd64 安装示意（原书给出的是官网链接 + 拷贝安装命令）
curl -Lo minikube https://storage.googleapis.com/minikube/releases/v1.25.2/minikube-linux-amd64
sudo install minikube /usr/local/bin/
minikube version            # 验证是否安装成功：看版本号
```

**安装 kubectl**

- `minikube` **只能搭建 Kubernetes 环境**；要操作 Kubernetes 还需要另一个专门的客户端工具 **`kubectl`**。
- `kubectl` 是**与 Kubernetes、minikube 彼此独立的项目**，所以**不包含在 minikube 里**；但 minikube 提供了安装它的**简化方式**，执行它会把与当前 Kubernetes 版本匹配的 `kubectl` 下载下来，存放在内部目录（例如 `.minikube/cache/linux/arm64/v1.23.3`）。

```bash
minikube kubectl            # minikube 提供的安装/代理命令
```

> [!warning] 易错点：两个客户端不要混为一谈
> 在 minikube 环境里会用到**两个客户端**：**`minikube` 管理 Kubernetes 集群环境**（起停/状态/节点 list/ssh），**`kubectl` 操作实际的 Kubernetes 功能**（创建 Pod/Service 等）。原文明确指出这比 Docker 的单一 CLI "有点复杂"。

### 6.5 实际验证 minikube 环境

**① 启动集群**

```bash
minikube start                                 # 从 Docker Hub 拉取镜像，以当前最新 K8s 版本启动集群
minikube start --kubernetes-version=v1.23.3    # 为保证实验环境一致，明确指定 K8s 版本
```

- 原文提示：`minikube start` 会从 Docker Hub 上拉取镜像；为保证实验环境一致性，**在后面加 `--kubernetes-version` 明确指定要使用的 Kubernetes 版本**。

**② 查看集群状态**

```bash
minikube status
minikube node list
```

- 原文实测输出要点：Kubernetes 集群里**只有一个节点**，名字叫 **`minikube`**，类型是 **`Control Plane`**，里面有 **`host`、`kubelet`、`apiserver` 三个服务**，**IP 地址是 `192.168.49.2`**。
- 还可以 `minikube ssh` **登录到这个节点**上 —— 虽然是虚拟的，但用起来和实机没什么区别。

**③ 使用 kubectl（别名 + 补全）**

- 直接用 minikube 自带的 kubectl 有形式上的限制：**要在前面加 `minikube` 前缀，后面再加 `--`**。

```bash
minikube kubectl -- version          # 查看版本（不能直接 kubectl version）
```

- 为避免这个麻烦，原文建议用 Linux 的 **alias** 功能创建别名，写进当前用户目录的 `.bashrc`：

```bash
alias kubectl="minikube kubectl --"
source <(kubectl completion bash)     # 启用 kubectl 命令自动补全
```

> [!tip] 环境配置要点
> 这两行写进 `~/.bashrc` 后，`kubectl` 就能像正常客户端一样使用（含 Tab 自动补全），后面的章节操作都依赖这个配置。

**④ 跑第一个应用**

```bash
kubectl run ngx --image=nginx:alpine   # 与 Docker 一样也是 run，用 --image 指定镜像，K8s 自动拉取并运行
kubectl get pod                        # 查看 Pod 列表，效果类似 docker ps
```

> [!note] 核心考点：Pod 的第一印象
> 这里引入 Kubernetes 里**非常重要的概念 —— Pod**：可以暂时把它理解成"**穿了马甲**"的容器。查看 Pod 列表用 `kubectl get pod`（类比 `docker ps`）。

> [!warning] 易错点
> `kubectl run` 与 `docker run` 虽然都叫 run，但**语义完全不同**：Docker 的 run 直接跑一个进程；K8s 的 run 提交的是一个**期望状态**（创建 [Pod] 及其上层对象），后续由控制器保障其存在。

### 6.6 小结

> [!note] 核心考点：什么是"云原生"
> 所谓的"**云**"，现在就指的是 **Kubernetes**；那么"**云原生**"的意思就是应用的**开发、部署、运维等一系列工作都要向 Kubernetes 看齐**，使用**容器、微服务、声明式 API** 等技术，保证应用的**整个生命周期**都能够在 Kubernetes 环境里顺利实施，**不需要附加额外的条件**。
> 换句话说，"云原生"就是 **Kubernetes 里的"原住民"，而不是从其他环境迁过来的"移民"**。

> [!question] 自测
> Q：本机学习 K8s 为什么选 minikube 而不是 kind？`minikube` 与 `kubectl` 各自职责？集群里那个节点的 IP 与服务构成？
> A：kind 缺少 Dashboard/网络插件、难定制、更适合有经验者快速验证；minikube 功能全、插件丰富（Dashboard/Ingress/Istio 等），适合学习。`minikube` 管集群、`kubectl` 操作功能。节点 `minikube` 为 Control Plane，含 host、kubelet、apiserver，IP `192.168.49.2`。

---

## 7 自动化的运维管理：探究 Kubernetes 工作机制的奥秘

> [!abstract] 本章主线
> 本章回答两个问题：**Kubernetes 凭什么被称为"云计算时代的操作系统"**（角色的变化：Dev/Ops → DevOps），以及**它的控制面/数据面是怎么搭起来的**。骨架是：**Master 4 大组件 + Node 3 大组件 + 插件**，以及它们之间"**一切都要经过 apiserver**"的通信铁律。

> [!tip] 复习建议
> 本章是全书**最重要的一张地图**。要求：能默画控制面/数据面结构图、能说出 7 个组件的职责与"是否容器化"，并能把最后那 **4 步工作流程**从头背到尾。

### 7.1 云计算时代的操作系统

- Kubernetes 是一个**生产级别的容器编排平台和集群管理系统**，能够**创建、调度容器，监控、管理服务器**。
- 从某种角度来看，Kubernetes 可以说是一个**集群级别的操作系统**，**主要功能就是资源管理和作业调度**。

> [!note] 核心考点：Dev / Ops → DevOps（角色分工的变化）
> | 对比项 | Linux 时代 | Kubernetes 时代 |
> |---|---|---|
> | 用户角色 | 通常是两类人：**Dev** 和 **Ops** | 只有一类人：**DevOps** |
> | 协作方式 | 分工明确：开发完成后编写**详细的说明文档**，交给运维部署管理 | 开发和运维的界限**变得不那么清晰** |
> | "越线" | 两者之间**不能随便"越线"** | 由于云原生的兴起，**开发人员从一开始就必须考虑后续的部署运维工作**；**运维人员也需要在早期介入开发**，才能做好应用的运维监控工作 |

### 7.2 Kubernetes 的基本架构

- 架构：Kubernetes 采用现今流行的"**控制面 / 数据面**"（**Control Plane / Data Plane**）架构。

| 概念 | 位置 | 作用 | 数量 | 比喻 |
|---|---|---|---|---|
| **节点（Node）** | 集群里的计算机 | 可以是**实机也可以是虚机** | 构成资源池，数量非常多 | — |
| **Master Node**（控制面） | 少量节点 | 执行集群的**管理维护**工作 | 少 | Kubernetes 的**大脑和心脏** |
| **Worker Node**（数据面） | 其他大部分节点 | 跑**业务应用** | 多 | Kubernetes 的**手和脚**，在 Master 指挥下干活 |

- **资源池化**：Node 的数量非常多，构成了一个资源池，Kubernetes 就在这个池里**分配资源、调度应用**。
- 池化的收益：因为资源被"**池化**"了，管理变得简单，可以**在集群中任意添加或者删除节点**。

> [!info] 建议复习原书图表：Kubernetes 控制面 / 数据面架构图 + kubectl 位置图
> 核心结论：**kubectl 位于集群之外、理论上不属于集群**，它只是一个访问 apiserver 的客户端；而 Master 与 Worker 的职责划分不是物理而是**逻辑角色划分**。

```bash
kubectl get node        # 查看 Kubernetes 的节点状态
```

> [!warning] 易错点：Master 与 Node 的划分不是绝对的
> 当集群规模较小、工作负载较少时，**Master 也可以承担 Node 的工作**。原文实测：minikube 集群里 `kubectl get node` **只看到一个 Master**，"Node 怎么不见了？"——因为 minikube **只有一个节点，这个节点既是 Master 又是 Node**。

### 7.3 节点内部的结构

节点内部由很多模块构成，模块分成两类：

| 类别 | 定义 | 缺失后果 |
|---|---|---|
| **组件（Component）** | 实现了 Kubernetes 的**核心功能特性** | **没有这些组件 Kubernetes 就无法启动** |
| **插件（Addon）** | Kubernetes 的一些**附加功能**，属于"**锦上添花**" | **不安装也不会影响 Kubernetes 的正常运行** |

### 7.4 Master 里的组件有哪些

**Master 里有 4 个组件：apiserver、etcd、scheduler、controller-manager。**

| 组件 | 职责 | 比喻 | 通信约束 |
|---|---|---|---|
| **apiserver** | Master 节点 —— 同时也是**整个 Kubernetes 系统的唯一入口**；对外公开一系列 **RESTful API**，并加上**验证、授权**等功能 | Kubernetes 里的**联络员** | **所有其他组件都只能和它直接通信** |
| **etcd** | 相当于 Kubernetes 里的**配置管理员**（持久化存储集群状态） | 配置管理员 | **只与 apiserver 有直接联系**；任何其他组件想读写 etcd 都必须**经过 apiserver** |
| **scheduler** | 负责**容器的编排**工作，**检查节点的资源状态**，把 Pod 调度到**最适合的节点**上运行 | **部署人员** | 节点状态和 Pod 信息都存在 etcd 里，所以**必须通过 apiserver 才能获得** |
| **controller-manager** | 负责**维护容器和节点等资源的状态**，实现**故障检测、服务迁移、应用伸缩**等功能 | **监控运维人员** | 同样**必须通过 apiserver** 获得存储在 etcd 里的信息 |

> [!note] 核心考点：apiserver 的唯一性
> 记住两句话：① apiserver 是**整个系统的唯一入口**；② **只有它能直接访问 [[etcd]]**。这两个"唯一"决定了所有组件通信都要走 apiserver，没有任何捷径。

```bash
kubectl get pod -n kube-system      # 查看 Master 组件（-n kube-system 指定名字空间）
```

> [!warning] 易错点
> 这 4 个组件**也都被容器化了**，运行在集群的 Pod 里，因此查看它们必须使用 **`-n kube-system`** 参数检查 `kube-system` **namespace** 里的 Pod；不加 `-n` 只看默认名字空间会一无所获。

### 7.5 Node 里的组件有哪些

**Node 里的 3 个组件：kubelet、kube-proxy、container-runtime**（Master 里的组件依赖它们获取节点信息）。

| 组件 | 职责 | 比喻 | 是否容器化 |
|---|---|---|---|
| **kubelet** | Node 的**代理**，负责管理 Node 相关的**绝大部分操作**；**Node 上只有它能够与 apiserver 通信**，实现**状态报告、命令下发、启停容器**等功能 | Node 上的一个"**小管家**" | ❌ **没有**——它必须管理整个节点，容器化会限制它的能力，**必须在 container-runtime 之外运行** |
| **kube-proxy** | Node 的**网络代理**，**只负责管理容器的网络通信**，简单来说就是**为 Pod 转发 TCP/UDP 数据包** | 专职的"**小邮差**" | ✅ 是（3 个组件中**唯一被容器化**的） |
| **container-runtime** | 容器和镜像的**实际使用者**，在 kubelet 指挥下**创建容器、管理 Pod 的生命周期** | 真正干活的"**苦力**" | 它是运行容器的底座本身 |

> [!note] 核心考点：container-runtime 可替换
> 因为 Kubernetes 的定位是**容器编排平台**，所以它**没有限定 container-runtime 必须是 Docker**，完全**可以替换成任何符合标准的其他容器运行时**，例如 **containerd、CRI-O** 等 —— 只不过原文环境里使用的是 Docker。这正是 **CRI**（Container Runtime Interface）的价值所在。

**验证方式（原文实测）**

```bash
minikube ssh                 # 登录节点
docker ps                    # 能看到 kube-proxy（因为它被容器化了）
ps -ef | grep kubelet        # kubelet 用 docker ps 找不到，必须用操作系统的 ps 命令
```

> [!info] 建议复习原书图表：Master + Node 全部组件的工作流程图
> 核心结论：**组件之间不存在直接调用，etcd 之外的一切信息流都要绕经 apiserver**；kubelet 是 Node 侧唯一与 apiserver 对话的角色，其余由它转达给 kube-proxy / container-runtime。

> [!note] 核心考点：Kubernetes 的大致工作流程（4 步，务必背下来）
> 1. 每个 Node 上的 **kubelet 会定期向 apiserver 上报节点状态**，apiserver 再**存到 etcd** 里。
> 2. 每个 Node 上的 **kube-proxy 实现 TCP/UDP 反向代理**，让容器对外提供**稳定**的服务。
> 3. **scheduler 通过 apiserver 得到当前的节点状态，调度 Pod**，然后 apiserver **下发命令给某个 Node 的 kubelet**，kubelet **调用 container-runtime 启动容器**。
> 4. **controller-manager 也通过 apiserver 得到实时的节点状态，监控可能的异常情况**，再使用相应的手段去**调节恢复**。

### 7.6 插件（Addons）有哪些

- 判定标准：只要服务器节点上运行了 **apiserver、scheduler、kubelet、kube-proxy、container-runtime** 等组件，就可以说是一个**功能齐全的 Kubernetes 集群**了。
- 但操作系统提供的基础功能虽然"**可用**"，想达到"**好用**"还是要再安装一些附加功能 —— 这在 Kubernetes 里就是**插件（Addon）**。

```bash
minikube addons list         # 查看 minikube 支持的插件列表
minikube dashboard           # 一条命令自动用浏览器打开 Dashboard 页面（还支持中文）
```

> [!note] 核心考点：两个最重要的插件
> | 插件 | 作用 | 重要性 |
> |---|---|---|
> | **DNS** | 在集群里实现**域名解析服务**，让我们**以域名而不是 IP 地址的方式互相通信** | 是**服务发现和负载均衡的基础**；对微服务、**服务网格** 等架构至关重要，**基本是 Kubernetes 的必备插件** |
> | **Dashboard** | 仪表盘，提供**图形化操作界面**，直观友好 | 大多数工作仍用 kubectl 命令行，但有时在 Dashboard 上查看信息很方便 |

> [!tip] 复习关联
> DNS 插件是第 14 章 Service 域名访问（`<service>.<ns>.svc.cluster.local`）能够工作的前提；没有它，Service 的域名解析无从谈起。

### 7.7 小结

> [!note] 原文说明
> 语料中**第 7 章小结部分没有正文内容**（仅有小结标题），此处如实标注缺失，不代为补充。

> [!question] 自测
> Q：Master 四组件里谁能直接读写 etcd？Node 三组件里谁能与 apiserver 通信？哪个组件必须在容器之外运行？
> A：只有 **apiserver** 能直连 etcd；Node 侧只有 **kubelet** 与 apiserver 通信；**kubelet** 必须在 container-runtime 之外运行（因其要管理整个节点）。

---

## 8 YAML：Kubernetes 世界里的通用语

> [!abstract] 本章主线
> 要和 Kubernetes 对话，需要"**语法 + 词汇**"两件事：**YAML 是语法**（承载声明式），**API 对象 是词汇**（承载语义）。本章顺序：声明式 vs 命令式 → YAML 语法 → API 对象 → 如何用 header/body 描述对象 → 怎么写 YAML（三个提效技巧）。

### 8.1 声明式与命令式是怎么回事

- Kubernetes 使用的 YAML 语言有一个非常关键的特性，叫"**声明式（Declarative）**"，对应另一个词"**命令式（Imperative）**"。

| 对比项 | 命令式（Imperative） | 声明式（Declarative） |
|---|---|---|
| 代表 | **Docker 命令和 Dockerfile**；**大多数编程语言** | Kubernetes 的 YAML |
| 特点 | **交互性强，注重顺序和过程** | **不关心具体过程，更注重结果** |
| 你要做什么 | 必须"告诉"计算机**每步该做什么**，所有步骤都列清楚，程序才能一步步走下去最后完成任务 | **不需要"教"计算机怎么做**，只要告诉它一个**目标状态**，它自己会想办法完成任务 |
| 自动化程度 | 较低 | **自动化、智能化程度更高** |
| 出现背景 | 长期存在 | **在 Kubernetes 出现之前比较少见** |

> [!note] 核心考点
> 判断标准：**有没有"步骤"**。命令式写的是"怎么做(Dockerfile)";声明式只写"要什么状态"（YAML 的 `spec` 就是 desired status）。

### 8.2 什么是 YAML

- **YAML 是 JSON 的超集**，支持**整数、浮点数、布尔、字符串、数组和对象**等数据类型。
- 推论：**任何合法的 JSON 文档也都是 YAML 文档**；但语法更简单、形式更清晰紧凑。

**YAML 相对 JSON 的语法特点（6 条，逐条记）**

| # | 特点 | 说明 |
|---|---|---|
| 1 | 使用**空白与缩进**表示层次 | 有点类似 Python，**可以不使用花括号和方括号** |
| 2 | 可以使用 **`#` 书写注释** | 相对 JSON 是很大的改进 |
| 3 | 对象（字典）格式与 JSON 基本相同，但 **Key 不需要双引号** | — |
| 4 | 数组（列表）使用 **`-` 开头的清单形式** | 有点类似 Markdown |
| 5 | 表示对象的 **`:`** 和表示数组的 **`-`** 后面**都必须有空格** | 最常见语法错误来源 |
| 6 | 可以使用 **`---`** 在一个文件里**分隔多个 YAML 对象** | 多对象（如一次 apply 多个资源）必备 |

**示例 1：数组（列出三种操作系统）**

```yaml
- Linux
- macOS
- Windows
```
```json
["Linux", "macOS", "Windows"]
```

**示例 2：对象（声明 1 个 Master 节点、3 个 Worker 节点）**

```yaml
master: 1
worker: 3
```
```json
{"master": 1, "worker": 3}
```

> [!tip] 组合能力
> 把 YAML 的**数组、对象**组合起来，就能描述出**任意的 Kubernetes 资源对象**（原文第三个例子略复杂，建议自己尝试解释）。

> [!warning] 易错点
> YAML 的缩进**必须同一层级严格对齐**，且**不允许 Tab**（只能用空格）；`-`、` : ` 后面的空格缺失会直接导致解析失败。

### 8.3 什么是 API 对象

- YAML 语言**只相当于"语法"**，要与 Kubernetes 对话，还必须有足够的"**词汇**"来表示"**语义**"。
- Kubernetes 在**理论层面抽象出了很多个概念**，用来描述系统的管理运维工作，这些概念就叫做"**API 对象**"。
- 命名来源：apiserver 正是来源于此。因为 **apiserver 是 Kubernetes 系统的唯一入口，外部用户和内部组件都必须和它通信**；而它采用了 **HTTP 协议的 URL 资源理念**，API 风格也用 **RESTful 的 GET/POST/DELETE** 等，所以这些概念很自然地被称为"API 对象"。

```bash
kubectl api-resources                 # 查看当前 K8s 版本支持的所有对象
kubectl get pod --v=9                 # 显示详细执行过程，能看到发出的 HTTP 请求
```

> [!note] 核心考点：`api-resources` 输出的两列
> - **NAME**：对象的名字，如 `ConfigMap`、`Pod`、`Service` 等；
> - **SHORTNAMES**：资源的**简写**，用 kubectl 时很有用，可以少敲几次键盘 —— 例如 **Pod 可简写成 `po`，Service 可简写成 `svc`**。

> [!info] 建议复习原书图表：`kubectl get pod --v=9` 的详细请求截图
> 核心结论：**kubectl 客户端本质上等价于 `curl`** —— 它向 **8443 端口**发送 HTTP GET 请求，URL 是 **`/api/v1/namespaces/default/pods`**。这证明了 kubectl 只是 REST 客户端，YAML 最终会被翻译成 HTTP 报文发给 apiserver。

### 8.4 如何描述 API 对象

- 用"声明式"描述并创建 API 对象时，`kubectl run`（命令式）写法：**"跟 Docker 一样是命令式的"**。要改写成声明式的 YAML，**说清楚想要的 Nginx 应用是个什么样子（"目标状态"）**，让 Kubernetes 自己决定如何拉取镜像运行。

**借鉴 HTTP 报文结构：header + body**

> [!note] 核心考点：header（3 个必填字段）
> | 字段 | 含义 | 说明 |
> |---|---|---|
> | `apiVersion` | 操作这种资源的 **API 版本号** | Kubernetes 迭代速度快，不同版本创建的对象有差异，需要用它区分；**如 `v1`、`v1alpha1`、`v1beta1`** |
> | `kind` | 资源对象的**类型** | 如 `Pod`、`Node`、`Job`、`Service` 等 |
> | `metadata` | 资源的"**元信息**"，标记对象、方便 Kubernetes 管理 | 示例里有 **`name`**（Pod 名 `ngx-pod`）和 **`labels`**（`env`、`owner`） |
>
> **和 HTTP 协议一样，这三个字段是任何对象都必须有的**；它们被 kubectl 用于生成 HTTP 请求发给 apiserver（可用 `--v=9` 在 URL 里看到）。

> [!note] 核心考点：body
> - body 部分与对象特定相关，每种对象有不同规格定义，在 YAML 里表现为 **`spec` 字段（specification）**，表示对对象的"**期望状态（desired status）**"。
> - Pod 的 spec 里是一个 **`containers` 数组**，里面每个元素又是一个对象，指定**名字、镜像、端口**等信息。

```yaml
apiVersion: v1        # API 版本
kind: Pod             # 资源类型
metadata:             # 元信息
  name: ngx-pod
  labels:
    env: dev
    owner: chrono
spec:                 # 期望状态
  containers:
  - image: nginx:alpine
    name: ngx
    ports:
    - containerPort: 80
```

> [!tip] 一句话表述
> 这份 YAML 完整描述了一个**类型是 Pod** 的 API 对象，要求**使用 v1 版本的 API 接口去管理**，其他名称、标签、状态细节记录在 **`metadata`** 和 **`spec`** 里。

**创建与删除**

```bash
kubectl apply  -f ngx-pod.yml      # 创建对象
kubectl delete -f ngx-pod.yml      # 删除对象
```

- Kubernetes 收到这份"声明式"数据，再根据 HTTP 请求里的 **POST/DELETE** 等方法自动操作该资源对象；**至于对象在哪个节点上、怎么创建、怎么删除完全不用我们操心**。

### 8.5 如何编写 YAML

- 最权威的答案：**Kubernetes 官方参考文档 `https://kubernetes.io/docs/reference/kubernetes-api/`**，**API 对象的所有字段都可以在里面找到**。

**三个实用技巧**

| # | 技巧 | 命令 | 作用 |
|---|---|---|---|
| ① | 查版本与类型 | `kubectl api-resources` | 显示资源对象对应的 API 版本和类型，**照着它写绝对不会错** —— 例如 **Pod 是 `v1`，Ingress 是 `networking.k8s.io/v1`** |
| ② | 自带文档 | `kubectl explain <对象>` | 相当于 Kubernetes 自带 API 文档，给出**对象字段的详细说明**，不必去网上查。例如查看 Pod 字段怎么写：`kubectl explain pod` |
| ③ | 生成样板 | `kubectl create <对象> ... --dry-run=client -o yaml` | **`--dry-run=client` 空运行** + **`-o yaml` 生成 YAML 格式**：不会有实际创建动作，只生成 YAML 文件，**免去打字和对齐格式** |

```bash
# 技巧③示例：生成 Pod 样板（不真正创建）
kubectl run ngx --image=nginx:alpine --dry-run=client -o yaml > ngx-pod.yml
```

> [!tip] 技巧③的进化用法
> 原文建议把这段参数**定义成 Shell 变量**（名字任意，如 `$do` / `$go`，原文用的是 **`$out`**），用起来更省事：

```bash
export out="--dry-run=client -o yaml"
kubectl run ngx --image=nginx:alpine $out > ngx-pod.yml
kubectl create job echo-job --image=busybox $out
```

> [!note] 全书约定
> 今后**除了一些特殊情况，都不会再使用 `kubectl run` 这样的命令去直接创建 Pod**，而是**编写 YAML，用"声明式"描述对象，再用 `kubectl apply` 发布 YAML 创建对象**。

> [!warning] 易错点
> `--dry-run=client` 与 `-o yaml` 必须**同时**使用：只有 `-o yaml` 会真的创建对象再输出；只有 `--dry-run=client` 不会给你 YAML 文本。另外 K8s 1.18+ 才支持 `=client`（旧版本是 `--dry-run` + `-o yaml`）。

### 8.6 小结

> [!note] 原文说明
> 语料中**第 8 章小结部分没有正文内容**，此处如实标注缺失，不代为补充。

> [!question] 自测
> Q：为什么 YAML 又说"凡是合法 JSON 都是 YAML"？`metadata` 与 `spec` 分别充当什么角色？怎么写 YAML 最不容易出错？
> A：因为 **YAML 是 JSON 的超集**；`metadata` = 元信息（属于 header，`name`/`labels`），`spec` = 期望状态（body）；先用 `kubectl api-resources` 确认 apiVersion/kind，再用 `kubectl explain` 查字段，最后用 `--dry-run=client -o yaml` 生成样板再改。

---

## 9 Pod：如何理解这个 Kubernetes 里最核心的概念

> [!abstract] 本章主线
> **Pod 是 Kubernetes 的原子单位**。本章三问：为什么要有 Pod（多进程协作 vs 容器单进程理念）→ 为什么它是核心对象 → 如何用 YAML 描述、用 kubectl 操作。

> [!tip] 复习建议
> 本章要能把 `busy-pod` 的 YAML 和一组 kubectl 命令（apply / delete / logs / get / describe / cp / exec）完整写出来，并解释 **`CrashLoopBackOff` 的成因**。

### 9.1 为什么要有 Pod

- 词源：Pod 原意是"**豌豆荚**"，后来延伸出"**舱室**""**太空舱**"等含义。
- **问题**：容器技术进入生产环境后，"隔离性"本身带来了麻烦 —— **很少有应用是完全独立运行的，经常需要几个进程互相协作才能完成任务**。

> [!question] 自测：为什么不把这些协同进程塞进同一个容器？
> 原文明确回答：**可以，但不是好做法**。因为容器的理念是**对应用的独立封装**，里面**就应该是一个进程、一个应用**；如果里面有多个应用，**不仅违背了容器的初衷，也会让容器更难以管理**。

**解法（Pod 的由来）**

- 为了解决多应用联合运行的问题，同时**不破坏容器的隔离**，需要在**容器外面再建立一个"收纳舱"**，让多个容器：
  1. **保持相对独立**；
  2. 又能够**小范围共享网络、存储等资源**；
  3. 而且**永远是"绑在一起"的状态**。
- 因此 Pod 的概念呼之欲出：在 Pod 的 YAML 里可以看到 **`spec.containers` 字段其实是一个数组，里面允许定义多个容器**。

> [!tip] 比喻
> 沿用之前的"小板房"比喻：**Pod 是由客厅、卧室、厨房等预制房间拼装成的一个齐全的生活环境** —— 同样具备易于拆装、易于搬迁的优点，但比单独的"一居室"（单容器）功能强大得多。

### 9.2 为什么 Pod 是 Kubernetes 的核心对象

1. **整体性强**：Pod 是对容器的"**打包**"，里面的容器是一个整体，**总是能够一起调度、一起运行，绝不会出现分离的情况**；而且 Pod**属于 Kubernetes**，可以在**不触碰下层容器**的情况下任意定制修改。
2. **最小调度单位**：Kubernetes 让 **Pod 去编排处理容器**，然后把 **Pod 作为应用调度部署的最小单位**，Pod 因此成为 Kubernetes 世界里的"**原子**"，基于 Pod 就能构建出更多更复杂的业务形态。
3. **衍生根系**：它从 Pod 开始，扩展出了 Kubernetes 里的重要 API 对象，例如**配置信息 ConfigMap、离线作业 Job、多实例部署 Deployment** 等，分别对应现实中的各种实际运维需求。

> [!info] 建议复习原书图表：Kubernetes 对象层级关系图（两幅）
> 核心结论：**所有的 Kubernetes 资源都直接或者间接地依附在 Pod 之上，所有的 Kubernetes 功能都必须通过 Pod 来实现** —— 这就是 Pod 成为核心对象的根本原因。

> [!warning] 易错点：核心 ≠ 常用
> 虽然 Pod 是核心概念、非常重要，但**事实上 Kubernetes 里通常并不会直接创建 Pod** —— 因为它**只是对容器做了简单的包装，比较脆弱**，离复杂的业务需求还有距离，**需要 Job、CronJob、Deployment 等其他对象增添更多功能才能投入生产使用**。

### 9.3 如何使用 YAML 描述 Pod

Pod 也是 API 对象，因此必然具有 **`apiVersion`、`kind`、`metadata`、`spec` 四个基本组成部分**。

| 字段 | Pod 的取值 / 要点 |
|---|---|
| `apiVersion` | **固定 `v1`** |
| `kind` | **固定 `Pod`** |
| `metadata` | 应有 **`name`** 和 **`labels`** 两个字段 |
| `spec` | 管理、维护 Pod 这个基本调度单元，含非常多关键信息；本章重点讲 **`containers`**（其他如 `hostname`、`restartPolicy` 需自行查文档） |

> [!note] 核心考点：`name` 必须、`labels` 任意但有用
> - 用 Docker 创建容器可以不起名字；但**在 Kubernetes 里，Pod 必须要有一个名字**，这是 Kubernetes 里**所有资源对象的一个约定**。
> - `name` 只是基本标识、信息有限，所以 `labels` 派上用场：可以**添加任意数量的 Key-Value**，给 Pod"贴"上归类标签，**结合 name 更方便识别和管理**。
> - 常用标签约定举例：按运行环境 **`env=dev/test/prod`**；按数据中心 **`region: north/south`**；按系统在应用中的层次 **`tier=front/middle/back`** —— 只需要发挥想象力。

> [!note] 核心考点：`containers`
> - `containers` 是一个**数组**，里面每一个元素又是一个 container 对象（容器）。
> - container 对象**也必须要有一个 `name`** 表示名字，并且**必须有 `image` 字段**说明使用的镜像 —— **这两个字段是必须要有的，否则 Kubernetes 会报告数据验证错误**。

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: busy-pod
  labels:
    owner: chrono
    env: demo
spec:
  containers:
  - image: busybox:latest
    name: busy
    imagePullPolicy: IfNotPresent
    env:
    - name: os
      value: "ubuntu"
    - name: debug
      value: "on"
    command: ["/bin/echo"]
    args: ["$(os), $(debug)"]
```

- 原文要点：Pod 指定使用镜像 `busybox:latest`，拉取策略 **`IfNotPresent`**，定义了 **`os` 和 `debug` 两个环境变量**，启动命令是 **`/bin/echo`**，参数里输出刚才定义的环境变量。

> [!warning] 易错点
> `spec.containers[].name` 与 Pod 的 `metadata.name` 是两回事：前者是**容器名**（同一 Pod 内唯一，`kubectl logs <pod> -c <容器名>` 要用它），后者是 **Pod 名**。两者都不可省略。

### 9.4 如何使用 kubectl 操作 Pod

| 命令 | 作用 | 备注 |
|---|---|---|
| `kubectl apply -f busy-pod.yml` | 用 YAML 创建 Pod | `-f` 指定 YAML 文件 |
| `kubectl delete -f busy-pod.yml` | 用 YAML 删除 Pod | — |
| `kubectl delete pod busy-pod` | 因为 YAML 里定义了 `name`，**也可以直接按名字删除** | 不必依赖文件 |
| `kubectl logs busy-pod` | 显示 Pod 的**标准输出流**信息 | Kubernetes 的 Pod **不会在前台运行**，只能在后台（**相当于默认使用了 `-d` 参数**），所以输出必须这样看 |
| `kubectl get pod` | 查看 Pod 列表和**运行状态** | — |
| `kubectl describe pod busy-pod` | 检查**详细状态**，调试排错很有用 | **重点看末尾的 `Events` 部分** |
| `kubectl cp <本文件> <pod>:/tmp` | 把本地文件拷进 Pod | 与 docker cp 类似 |
| `kubectl exec -it <pod> -- sh` | 进入 Pod 内部执行 Shell | **格式与 Docker 有小差异：必须在 Pod 后面加 `--` 分隔** |

```bash
kubectl apply -f busy-pod.yml
kubectl get pod                      # 看到状态是 CrashLoopBackOff
kubectl describe pod busy-pod        # 看 Events
kubectl logs busy-pod                # 看到 echo 输出的两个环境变量值
kubectl exec -it busy-pod -- sh      # 注意 "--"
```

> [!warning] 易错点 / 难点：`CrashLoopBackOff`
> **成因**：`busy-pod` **只执行了一条 `echo` 命令就退出了**，而 **Kubernetes 默认会重启 Pod**，于是进入**反复停止-启动的循环错误状态**（`CrashLoopBackOff`）。
> **正确的 Pod 观**：Kubernetes 里运行的应用**大部分都是不会主动退出的服务**（如 Nginx），这才符合大多数 Pod 的工作方式。原文此处删掉 busy-pod，改用上一课的 `ngx-pod.yml` 启动 Nginx 服务，并用 `kubectl logs` 输出 Nginx 运行日志。

> [!note] `kubectl exec` 的 `--` 细节
> 与 Docker 的 `docker exec -it <容器> sh` 不同，kubectl 需要在 Pod/容器名后加 **`--`** 把 **kubectl 命令与 Shell 命令分隔开**：`kubectl exec -it ngx-pod -- sh`。少了 `--`，后面的 Shell 参数会被当成 kubectl 自己的参数解析。

### 9.5 小结

1. 现实中经常会有**多个进程密切协作**才能完成任务的应用，仅用容器很难描述这种关系，所以出现了 Pod —— 它"**打包**"一个或多个容器，保证里面的进程**能够被整体调度**。
2. **Pod 是 Kubernetes 管理应用的最小单位**，其他所有概念都是从 Pod 衍生出来的。
3. Pod 也应该使用 YAML"声明式"描述，**关键字段是 `spec.containers`**，列出**名字、镜像、端口**等要素，定义内部容器的运行状态。
4. 操作 Pod 的命令很多与 Docker 类似，如 `kubectl run`、`kubectl cp`、`kubectl exec` 等，**但有的命令有小差异**（如 `exec` 的 `--`）。

> [!note] 原文说明
> 语料中第 9 章小结的**第 5 条为空**，此处如实标注缺失，不代为补充。

> [!question] 自测
> Q：`containers` 里哪两个字段必填？`CrashLoopBackOff` 怎么产生？为什么要尽量用服务型容器而不是一次性命令容器？
> A：`name` 和 `image` 必填（否则数据验证错误）；一次性命令执行完即退出，而 K8s 默认会重启 Pod → 反复重启成 `CrashLoopBackOff`；K8s 主要承载**不会主动退出的在线服务**。

---

## 10 Job / CronJob：为什么不直接用 Pod 来处理业务？

> [!abstract] 本章主线
> 用**面向对象设计原则**解释 K8s 的对象观：具体而言 Kubernetes 用 YAML 描述资源，**把业务简化成一个个对象**（内部有属性、外部有联系、需要互相协作，只是**不需要编程，完全由 Kubernetes 自动处理**）——类似面向对象。
> 落点：**在线业务** →（第 12 章 Deployment）；**离线业务** → 本章的 **Job（临时任务）/ **CronJob**（定时任务）**。

### 10.1 为什么不直接使用 Pod

> [!note] 核心考点：两条设计原则
> | 原则 | 在 Kubernetes 里的体现 |
> |---|---|
> | **单一职责** | Pod 已经是一个相对完善的对象，**专门负责管理容器**；不应"画蛇添足"地盲目为它扩充功能，**要保持它的独立性** |
> | **组合优于继承** | 容器之外的功能需要**定义其他对象**，把 **Pod 作为它的一个成员"组合"进去**，而不是给 Pod 加字段/继承出来 |

### 10.2 为什么要有 Job / CronJob

> [!note] 核心考点：两类业务的对比（必背）
> | 维度 | **在线业务**（Long Running） | **离线业务**（Batch） |
> |---|---|---|
> | 例子 | Nginx、Node.js、MySQL、Redis | 日志分析、数据建模、视频转码 |
> | 服务对象 | 直接服务于外部用户 | **一般不直接服务于外部用户，只对内部用户有意义** |
> | 运行时长 | 一旦运行起来**基本上不会停**，也就是**永远在线** | **必定会退出，不会无期限地运行下去**；虽然计算量很大，但**只会运行一段时间** |
> | 调度关注点 | 常驻、可用 | **运行超时、状态检查、失败重试、获取计算结果**等管理事项 |
>
> 结论：离线业务的调度策略与在线业务**存在很大的不同**。

- 而这些业务特性**与容器管理没有必然的联系**，如果由 Pod 来实现就会承担不必要的义务、**违反"单一职责"** → 应把这功能分离到另一个对象上实现，**让这个对象去控制 Pod 的运行，完成附加的工作**。

**离线业务再分两种**

| 类型 | 描述 | 对应 API 对象 |
|---|---|---|
| **临时任务** | **跑完就完事了**，下次有需求再说一声再重新安排 | **Job** |
| **定时任务** | **按时按点周期运行**，不需要过多干预 | **CronJob** |

> [!tip] 一句话总结
> 使用 **Job / CronJob** 这两个对象，你就能够在 Kubernetes 里**调度管理任意的离线业务**了。

### 10.3 如何使用 YAML 描述 Job

**文件头（header）**

| 字段 | Job 的取值 |
|---|---|
| `apiVersion` | **不是 `v1`，而是 `batch/v1`** |
| `kind` | **`Job`**（与对象名一致） |
| `metadata` | 仍要有 `name` 标记名字，也可用 `labels` 添加任意标签 |

```bash
kubectl explain job                                   # 记不住字段时看它
kubectl create job echo-job --image=busybox --dry-run=client -o yaml
```

> [!warning] 易错点：样板命令的选择
> **想要生成 Pod 以外其他 API 对象的 YAML 样板，不能使用 `kubectl run`**（`kubectl run` **只能创建 Pod**），必须使用 **`kubectl create` + 对象的类型名**（如 `kubectl create job`），再配合 `--dry-run=client -o yaml`。

> [!note] 核心考点：`spec.template`（组合模式）
> Job 的描述与 Pod 很像，但主要区别在 `spec` 里**多了一个 `template` 字段，然后又是一个 `spec`**（嵌套显得有点怪）：
> - 这其实是在 Job 对象里应用了**组合模式**：`template` 字段定义了一个"**应用模板**"，**里面嵌入了一个 Pod**，Job 就可以**从这个模板来创建出 Pod**。
> - 这个 Pod **因为受 Job 的管理控制，不直接和 apiserver 打交道**，也就**没必要重复 `apiVersion` 等"头字段"**，**只需要定义好关键的 `spec`**（描述清楚容器相关信息）即可 —— 可以说是一个"**无头**"的 Pod 对象。

> [!note] 核心考点：`restartPolicy`（Job 业务特殊性必须加）
> 因为 Job 业务的特殊性，要在 spec 里**多加一个字段 `restartPolicy`**，确定 Pod 运行失败时的策略：

| 取值 | 含义 |
|---|---|
| **`OnFailure`** | **失败原地重启容器** |
| **`Never`** | **不重启容器，让 Job 去重新调度生成一个新的 Pod** |

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: echo-job
spec:
  template:                 # 组合进来的 Pod 模板（"无头" Pod）
    spec:
      restartPolicy: OnFailure
      containers:
      - image: busybox
        name: echo-job
        command: ["/bin/echo"]
        args: ["hello", "world"]
```

### 10.4 如何在 Kubernetes 里操作 Job

```bash
kubectl apply -f echo-job.yml     # 创建 Job
kubectl get job                   # 查看 Job（COMPLETIONS 显示 1/1）
kubectl get pod                   # 查看 Pod（状态显示 Completed）
kubectl logs echo-job-pb5gh       # 获取 Pod 运行结果
```

> [!note] 核心考点：Job 与 Pod 的现象差异
> - 因为 **Pod 被 Job 管理**了，它**不会反复重启报错**，而是显示为 **`Completed`** 表示任务完成；
> - Job 里会列出**运行成功的作业数量**（只有一个作业时显示 **`1/1`**）；
> - **Pod 名字是自动关联的**：**Job 的名字 + 随机字符串**（如 Job 名 `echo-job` + `pb5gh`）——这也是 Job 管理的"功劳"，**免去了手工定义的麻烦**。

**Job 级别的 4 个重要控制字段**

> [!warning] 易错点：层级！
> 这 4 个字段**不在 `template` 字段下，而是在 `spec` 字段下**，所以它们是**属于 Job 级别**的，用来**控制模板里的 Pod 对象**。

| 字段 | 作用 |
|---|---|
| `completions` | 需要**完成的总 Pod 数** |
| `parallelism` | **同时并发**运行的 Pod 数 |
| `activeDeadlineSeconds` | **超时时间** |
| `backoffLimit` | **最大重试次数** |

```yaml
spec:
  activeDeadlineSeconds: 15     # 15 秒超时
  backoffLimit: 2               # 最多重试 2 次
  completions: 4                # 总共需要运行完 4 个 Pod
  parallelism: 2                # 同一时刻最多并发 2 个 Pod
```

> [!info] 建议复习原书图表：`sleep-job` 并发执行过程的截图（`kubectl get pod -w`）
> 原文示例 `sleep-job`：随机睡眠一段时间再退出，模拟运行时间较长的作业（如 MapReduce），参数设为**15 秒超时、最多重试 2 次、总共运行完 4 个 Pod、同一时刻最多并发 2 个**。
> 核心结论：**`completions` 决定总量、`parallelism` 决定并发度**，二者配合实现"队列式批处理"；`kubectl get pod -w` 能实时看到 Pod **不断被排队、创建、运行**的过程。

```bash
kubectl apply -f sleep-job.yml
kubectl get pod -w              # 实时观察：Pod 排队 → 创建 → 运行
kubectl get job                 # 4 个 Pod 跑完后 Job 完成数为 4
```

> [!note] 框架优势
> Kubernetes 这套 YAML 描述对象的框架**提供了非常多的灵活性**，可以在 **Job 级别、Pod 级别添加任意的字段**来定制业务 —— **这种优势是简单的容器技术无法相比的**。

### 10.5 如何使用 YAML 描述 CronJob

```bash
kubectl create cj echo-cj --image=busybox --schedule="*/1 * * * *" --dry-run=client -o yaml
```

> [!note] 两个注意事项
> 1. CronJob 名字有点长，Kubernetes 提供了**简写 `cj`**（可用 `kubectl api-resources` 看到）。
> 2. CronJob 需要定时运行，命令行里还要指定参数 **`--schedule`**。

> [!warning] 易错点：CronJob 的**三层 spec 嵌套**
> | 层次 | 归属 | 定义对象 |
> |---|---|---|
> | 第 1 层 `spec` | CronJob **自己**的对象规格声明 | CronJob |
> | 第 2 层 `spec`（从属于 **`jobTemplate`**） | 定义一个 **Job** 对象 | Job |
> | 第 3 层 `spec`（从属于 **`template`**） | 定义 Job 里运行的 **Pod** | Pod |

- 除 `jobTemplate`（定义 Job 对象）外，CronJob 还有一个新字段 **`schedule`**，用来**定义任务周期运行的规则**，使用**标准的 Cron 语法**。
- 用法与 Job 几乎一样：**`kubectl apply` 创建，`kubectl get cj`、`kubectl get pod` 查看状态**。

### 10.6 小结

1. **Pod 是 Kubernetes 的最小调度单元**，但为了保持它的独立性，**不应该向它添加多余的功能**。
2. Kubernetes 为离线业务提供了 **Job 和 CronJob** 两种 API 对象，分别处理"**临时任务**"和"**定时任务**"。
3. **Job 的关键字段是 `spec.template`**，里面定义了用来运行业务的 Pod 模板；其他重要字段有 **`completions`、`parallelism`** 等。
4. **CronJob 的关键字段是 `spec.jobTemplate` 和 `spec.schedule`**，分别定义 Job 模板和定时规则。

> [!question] 自测
> Q：`restartPolicy` 的 `OnFailure` 和 `Never` 差在哪？`completions`/`parallelism` 写在哪个层级？CronJob 三层 spec 分别对应什么？
> A：`OnFailure` 原地重启容器，`Never` 不重启容器而让 Job 重新调度新 Pod；两个字段都在 Job 自己的 `spec` 下（**不是** `template.spec` 下）；三层 spec = CronJob 自身 / `jobTemplate` 里的 Job / `template` 里的 Pod。

---

## 11 ConfigMap / Secret：怎样配置、定制我的应用

> [!abstract] 本章主线
> 应用有很多配置信息，**从数据安全角度看分成两类** → Kubernetes 对应定义了**两个 API 对象** → 它们只是 etcd 里的字符串，要生效必须"**注入**"到 Pod：方式①**环境变量**，方式②**Volume 文件**。

### 11.1 ConfigMap / Secret

| 配置类别 | 是否保密 | 例子 | 对应 API 对象 |
|---|---|---|---|
| **明文配置** | 不保密，可任意查询修改 | 服务端口、运行参数、文件路径 | **ConfigMap** |
| **机密配置** | 涉及敏感信息需保密，不能随便查看 | 密码、密钥、证书 | **Secret** |

- 两类配置信息**本质上都是字符串**，所以 Kubernetes 定义了两个 API 对象分别保存。

### 11.2 什么是 ConfigMap

```bash
kubectl create cm info --from-literal=k=v --dry-run=client -o yaml
```

> [!note] 核心考点：**没有 `spec` 字段！**
> ConfigMap 的样板里最重要的字段 `spec` 去哪了？—— 因为 **ConfigMap 存储的是配置数据，是静态的字符串，并不是容器**，所以**不需要用 `spec` 字段来说明运行时的"规格"**。
> 既然要存储数据，就用一个含义更明确的字段：**`data`**。

- 要生成**带有 `data` 字段**的 YAML 样板，需要在 `kubectl create` 后多加一个参数 **`--from-literal`**，表示**从字面值生成一些数据**。
- ConfigMap 里的数据都是 **Key-Value 结构**，所以 `--from-literal` 参数**必须使用 `k=v` 的形式**。
- ConfigMap **有简写名字 `cm`**，命令行里没必要写全称。

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: info
data:
  count: '10'
  debug: 'on'
  greeting: hello world
  path: /etc/systemd
```

```bash
kubectl apply  -f cm.yml
kubectl get cm
kubectl describe cm info        # 查看 Key-Value
```

> [!note] 落点
> apply 之后，**ConfigMap 的 Key-Value 信息就已经存入了 [[etcd]] 数据库**，后续就可以被其他 API 对象使用。

### 11.3 什么是 Secret

- Secret 与 ConfigMap**结构和用法很类似**，不过 Kubernetes 里 Secret 又**细分出很多类**：

| Secret 类别 | 用途 |
|---|---|
| 访问私有镜像仓库的**认证信息** | `docker-registry` 类型 |
| 身份识别的**凭证信息** | 认证凭据 |
| **HTTPS 通信的证书和私钥** | TLS |
| **一般的机密信息**（格式由用户自行解释） | 原文就只用这一种：`generic` |

```bash
kubectl create secret generic user --from-literal=name=root --dry-run=client -o yaml
```

> [!note] 核心考点：Secret 与 ConfigMap 的唯一差别
> Secret 对象第一眼与 ConfigMap 非常相似：**只是 `kind` 字段由 `ConfigMap` 变成了 `Secret`**，后面同样是 `data` 字段、同样是 Key-Value 数据。
> 但 **`name` 的值是一串"乱码"，而不是命令行里写的明文 `root`** —— 这串"乱码"就是 Secret 与 ConfigMap 的不同之处：**不让用户直接看到原始数据，起到一定的保密作用**。

> [!warning] 易错点：这不是加密！
> 它的手法非常简单，**只是做了 Base64 编码，根本算不上真正的加密**。所以完全可以**绕开 kubectl**，自己用 Linux 小工具 `base64` 编码数据后写入 YAML 文件。

```bash
echo -n "root" | base64        # 输出 cm9vdA==
```

> [!warning] 易错点：`echo` 必须加 `-n`
> 这条命令里 `echo` **必须加参数 `-n` 去掉字符串里隐含的换行符**，否则 **Base64 编码出来的字符串就是错误的**（会多出换行的编码，解码后与原始值不符）。

- 原文还给 Secret 的 YAML 添加了两个新数据，方式可以是 `--from-literal` 自动编码，也可以是**自己手动编码**；后续的创建和查看操作与 ConfigMap 一样：`kubectl apply`、`kubectl get`、`kubectl describe`。

### 11.4 如何使用

> [!note] 为什么必须"注入"
> ConfigMap 和 Secret **只是一些存储在 etcd 里的字符串**，所以如果想要在运行时产生效果，就**必须要以某种方式"注入"到 Pod 里，让应用去读取**。在这点上 Kubernetes 和 Docker 一样，也是**两种途径：环境变量 和 加载文件**。

#### 11.4.1 如何以环境变量的方式使用 ConfigMap / Secret

- 描述容器的字段 `containers` 里有一个 **`env`**，定义了 Pod 里容器**能够看到的环境变量**。
- 第 9 章只用简单的 `value` 把值"写死"在 YAML 里；实际上它还可以用另一个 **`valueFrom`** 字段，**从 ConfigMap 或 Secret 对象里获取值** —— 这就实现了**把配置信息以环境变量的形式注入进 Pod，也就是配置与应用的解耦**。

```bash
kubectl explain pod.spec.containers.env.valueFrom     # 嵌套层次较深，先查它
```

> [!note] 核心考点：`valueFrom` 的结构
> `valueFrom` 指定环境变量值的来源，可以是 **`configMapKeyRef`** 或 **`secretKeyRef`**，然后要再进一步指定引用的 ConfigMap/Secret 的 **`name`** 和它里面的 **`key`**。
>
> **当心**：这里的 **`name` 是 API 对象的名字**，**而不是 Key-Value 的名字**。

```yaml
spec:
  containers:
  - image: alpine
    name: alpine
    env:
    - name: COUNT
      valueFrom:
        configMapKeyRef:          # 明文配置 → ConfigMap
          name: info              # ConfigMap 对象名（不是 Key 名）
          key: count
    - name: GREETING
      valueFrom:
        configMapKeyRef:
          name: info
          key: greeting
    - name: USERNAME
      valueFrom:
        secretKeyRef:             # 机密配置 → Secret
          name: user              # Secret 对象名
          key: name
    - name: PASSWORD
      valueFrom:
        secretKeyRef:
          name: user
          key: pwd
```

> [!tip] 原文示例要点
> 重点关注 Pod 的 `env` 字段，里面定义了 **4 个环境变量：`COUNT`、`GREETING`、`USERNAME`、`PASSWORD`**。
> - 明文数据 `COUNT`、`GREETING` 引用 ConfigMap 对象 → 用 **`configMapKeyRef`**，`name` = 前面创建的 **`info`**，`key` = `info` 里的 **`count` / `greeting`**；
> - 机密数据 `USERNAME`、`PASSWORD` 引用 Secret 对象 → 用 **`secretKeyRef`**，用 `name` 指定 Secret 对象名 **`user`**，用 `key` 引用它里面的 **`name` / `pwd`**。

```bash
kubectl apply -f env-pod.yml
kubectl exec -it env-pod -- sh      # 进 Pod 验证环境变量是否生效
```

#### 11.4.2 如何以 Volume 的方式使用 ConfigMap / Secret

- Kubernetes 为 Pod 定义了一个 **Volume** 概念，可翻译成"**存储卷**"。
- 比喻：**如果把 Pod 理解成是一个虚拟机，那么 Volume 就相当于是虚拟机里的磁盘**。
- 可以为 Pod "**挂载（mount）**"**多个** Volume，里面存放供 Pod 访问的数据；这种方式**有点类似 `docker run -v`**，**虽然用法复杂了一些，但功能也相应强大一些**。

> [!note] 核心考点：三处字段（层级务必记清）
> | 字段 | 位置 | 作用 |
> |---|---|---|
> | **`spec.volumes`** | **与 `containers` 同级**（都属 `spec`） | 定义卷的名字和**引用的 ConfigMap/Secret** |
> | **`spec.containers[].volumeMounts`** | 容器内部 | 把定义好的 Volume **挂载到容器里的某个路径**：用 **`mountPath`** 指定挂载路径、**`name`** 指定 Volume 的名字 |
>
> **重要**：**Volume 属于 Pod，不属于容器**，所以它和 `containers` 是同级的。

```yaml
spec:
  volumes:                       # 与 containers 同级
  - name: cm-vol
    configMap:
      name: info                 # 引用 ConfigMap
  - name: sec-vol
    secret:
      secretName: user           # 引用 Secret
  containers:
  - image: alpine
    name: alpine
    volumeMounts:
    - mountPath: /tmp/cm-items
      name: cm-vol
    - mountPath: /tmp/sec-items
      name: sec-vol
```

> [!info] 建议复习原书图表：Volume 引用关系图（ConfigMap/Secret → Volume → volumeMounts）
> 核心结论：**Volume 是对所有存储的统一抽象** —— 现在支持 ConfigMap/Secret，**以后还能支持临时卷、持久卷、动态卷、快照卷**等许多形式，**扩展性非常好**。

**挂载后的形态（原文实测）**

- 用 `kubectl exec` 进 Pod 看到：**ConfigMap 和 Secret 都变成了目录的形式**，它们里面的 **Key-Value 变成了一个个的文件**，而**文件名就是 Key**。

> [!note] 两种注入方式怎么选
> | 方式 | 适用 | 理由 |
> |---|---|---|
> | **环境变量** | **简短的字符串** | **用法简单** |
> | **Volume（文件）** | **大数据量的配置文件** | 在 Pod 里**加载成文件**后让应用直接读取使用 |

> [!warning] 易错点
> `spec.volumes[]` 是**数组**，引用 ConfigMap 用 `configMap.name`、引用 Secret 用 `secret.secretName`（**字段名不同**，一个是 `name`、一个是 `secretName`）；而 `volumeMounts[].name` 必须与 `volumes[].name` **对应一致**。

### 11.5 小结

1. **ConfigMap** 记录 **Key-Value 格式的字符串数据**，描述字段是 **`data`，不是 `spec`**。
2. **Secret** 与 ConfigMap 很类似，也使用 **`data`** 保存字符串数据，但它要求数据**必须是 Base64 编码**，起到一定的保密效果。
3. 在 Pod 的 **`env.valueFrom`** 字段中可以引用 ConfigMap 和 Secret，把它们变成应用可以访问的**环境变量**。
4. 在 Pod 的 **`spec.volumes`** 字段中可以引用 ConfigMap 和 Secret，把它们变成**存储卷**，然后在 **`spec.containers.volumeMounts`** 字段中**加载成文件的形式**。
5. ConfigMap 和 Secret **对存储数据的大小没有限制**，但**小数据用环境变量比较适合，大数据应该用存储卷**，可根据具体场景灵活应用。

> [!question] 自测
> Q：为什么 ConfigMap 没有 `spec`？Secret 的"保密"是真加密吗？用 `echo | base64` 手工编码时漏了 `-n` 会怎样？
> A：因为存的是静态字符串而非容器规格 → 用 `data`；**只是 Base64 编码，算不上加密**；漏 `-n` 会把换行一起编码，得到错误的字符串。

---

## 12 Deployment：让应用永不宕机

> [!abstract] 本章主线
> Job/CronJob 解决**离线业务**；剩下的另一大类业务 —— **在线业务** —— 由 **Deployment** 承载。核心逻辑仍是"**单一职责 + 对象组合**"：Pod 管不了自己 → 再创造一个对象来管理 Pod → 对象套对象 → 这就是 Deployment。

### 12.1 为什么要有 Deployment

- **为什么不能只用 Pod？**
  - Pod 在 YAML 里用 `containers` 编排容器，还有 `restartPolicy` 字段（**默认值 `Always`**），可以**监控 Pod 里容器的状态，一旦异常就自动重启容器**。
  - 但 **`restartPolicy` 只能保证容器正常工作**；如果**容器之外的 Pod 出错**（例如有人 `kubectl delete` 误删 Pod，或 **Pod 所在节点断电**），那么 **Pod 就会在集群里彻底消失，对容器的控制也就无从谈起**。
- **在线业务远比启动一个 Pod 复杂**：还有**多实例、高可用、版本更新**等许多操作。比如最简单的多实例需求：为提高系统服务能力、应对突发流量压力，需要**创建多个应用副本，还要即时监控它们的状态**。只用 Pod 就**又走回手工管理的老路**，没利用 Kubernetes 自动化运维的优势。

> [!note] 核心结论
> 既然 **Pod 管理不了自己**，就**再创建一个新的对象，由它来管理 Pod**，采用和 Job/CronJob 一样的形式 —— "**对象套对象**"。这个用来**管理 Pod、实现在线业务**的新 API 对象，就是 **Deployment**。

> [!info] 建议复习原书图表：Job/CronJob vs Deployment 的"对象套对象"结构图
> 核心结论：**上层控制器通过持有 Pod 模板 + 自己的控制字段来完成"附加职责"**；Deployment 增加的正是"副本数维持"这一职责。

### 12.2 如何使用 YAML 描述 Deployment

```bash
kubectl api-resources                                              # 查基本信息
kubectl create deploy ngx-dep --image=nginx:alpine --dry-run=client -o yaml
```

> [!note] 基本信息
> Deployment 的**简称是 `deploy`**，**`apiVersion` 是 `apps/v1`**，**`kind` 是 `Deployment`**。

生成的样板里，`spec` 部分比 Pod 多了 **`replicas`、`selector`** 两个新字段 —— **这两个新字段就是 Deployment 实现多实例、高可用等功能的关键**。

### 12.3 Deployment 的关键字段

> [!note] 核心考点 1：`replicas`（副本数量）
> - 含义：**指定要在 Kubernetes 集群里运行多少个 Pod 实例**。
> - 有了它，就相当于**为 Kubernetes 明确了应用部署的"期望状态"**，Deployment 对象就可以**扮演运维监控人员的角色，自动地在集群里调整 Pod 的数量**。
> - 调和过程：Deployment 刚创建时 Pod 数量肯定是 **0** → 它会**根据 YAML 文件里的 Pod 模板，逐个创建出要求数量的 Pod** → 之后 Kubernetes **持续监控 Pod 运行状态**，万一有 Pod 意外消失、**数量不满足"期望状态"**，它会**通过 apiserver、scheduler 等核心组件去选择新的节点，创建出新的 Pod**，直至数量与期望状态一致。

> [!note] 核心考点 2：`selector`（筛选要被管理的 Pod）
> - 作用：**"筛选"出要被 Deployment 管理的 Pod 对象**；下属字段 **`matchLabels`** 定义了 Pod 对象应该携带的 label。
> - **必须和 `template` 里 Pod 定义的 `labels` 完全相同**，否则 **Deployment 找不到要控制的 Pod 对象，apiserver 会告诉你 YAML 格式校验错误、无法创建**。

> [!warning] 易错点：label 必须重复写两次
> 为保证 Deployment 创建成功，必须在 YAML 里**把 label 写两次**：一次在 **`selector.matchLabels`**，另一次在 **`template.metadata`**（原文示例里两处都写 `app: ngx-dep`）。这是最常见的 Deployment YAML 报错原因。

> [!question] 自测：为什么不学 Job 那样直接用 template 里定义好的 Pod？
> 因为**在线业务和离线业务的应用场景差异很大**：
> - **离线业务**的 Pod 基本上**是一次性的**，只与这个业务有关，**紧紧绑定在 Job 对象里**，一般不会被其他对象使用；
> - **在线业务**复杂得多 —— Pod **永远在线**，除了在 Deployment 里部署运行，还**可能被其他 API 对象引用来管理**（如负责负载均衡的 **Service**）。
>
> 所以 **Deployment 和 Pod 实际是一种松散的组合关系**：**Deployment 并不"持有"Pod 对象**，它只是**帮助 Pod 有足够的副本数量运行**，仅此而已。如果像 Job 那样把 Pod 在模板里"写死"，其他对象再想管理这些 Pod 就无能为力了。

> [!tip] 设计思想：弱引用
> Kubernetes 用**"贴标签"（`metadata.labels`）**的方式描述组合关系 —— 可以用**类似关系数据库查询语句的方式**筛选出具有特定标识的对象。**通过标签这种设计，Kubernetes 解除了 Deployment 和模板里 Pod 的强绑定，把组合关系变成了"弱引用"**。

### 12.4 如何使用 kubectl 操作 Deployment

```bash
kubectl apply -f deploy.yml      # 创建 Deployment
kubectl get deploy               # 查看 Deployment 状态
kubectl get pod                  # 查看它管理的 Pod
kubectl delete pod <pod>         # 删一个 Pod 模拟故障
kubectl scale --replicas=5 deploy ngx-dep     # 应用伸缩（命令式）
kubectl get pod -l app=ngx-dep   # 用标签筛选对象
```

> [!note] 核心考点：命名规则
> 被 Deployment 管理的 Pod **自动带上了名字**，命名规则是 **Deployment 的名字 + 两串随机数**（**其实是 Pod 模板的 Hash 值**）。

> [!note] 核心考点：自愈验证
> `kubectl delete` 删掉一个 Pod 后：**被删除的 Pod 确实消失了，但 Kubernetes 在 Deployment 的管理之下，很快又创建出了一个新的 Pod**，保证了应用实例数量**始终是 YAML 里定义的数量** —— 这就是"永不宕机"。

> [!warning] 易错点：`kubectl scale` 是命令式、临时的
> `kubectl scale` 是**命令式操作**，扩容/缩容**只是临时的措施**。如果应用需要**长时间保持一个确定的 Pod 数量**，**最好还是编辑 Deployment 的 YAML 文件，改动 `replicas`，再用声明式的 `kubectl apply` 修改对象状态**（否则下次 apply 会被 YAML 覆盖回去）。

**标签筛选表达式**

- 之前通过 `labels` 为对象"贴"了各种标签；使用 `kubectl get` 时加参数 **`-l`**，使用 **`==`、`!=`、`in`、`notin`** 的表达式，就能很容易地按标签筛选/过滤出要找的对象（**有点类似社交媒体的 #tag 功能**），**效果和 Deployment 里的 `selector` 字段一样**。

### 12.5 小结

1. **Pod 只能管理容器，不能管理自身**，所以就出现了 Deployment，由它来管理 Pod。
2. Deployment 有**三个关键字段**，其中 **`template`** 和 Job 一样，定义了要运行的 Pod 模板。
3. **`replicas`** 定义了 Pod 的"**期望数量**"，Kubernetes 会**自动维持 Pod 数量到正常水平**。
4. **`selector`** 定义了**基于 labels 筛选 Pod 的规则**，它**必须与 `template` 里 Pod 的 labels 一致**。
5. 创建 Deployment 用 **`kubectl apply`**，应用的**扩容、缩容**用 **`kubectl scale`**。

> [!question] 自测
> Q：删掉 Deployment 管的一个 Pod 会发生什么？`kubectl scale` 与改 YAML 再 apply 有什么区别？
> A：Pod 消失但 Deployment 立刻在新节点重建一个以维持 `replicas`；`scale` 是命令式临时调整，长期应以 YAML 的 `replicas` 为准。

---

## 13 DaemonSet：忠实可靠的看门狗

> [!abstract] 本章主线
> 另一类代表在线业务的 API 对象：**DaemonSet**，它会**在集群的每个节点上都运行一个 Pod**，就好像 Linux 系统里的"守护进程"。本章还要掌握 **污点（taint）/ 容忍度（toleration）** 与**静态 Pod**。

### 13.1 为什么要有 DaemonSet

- **Deployment 的假设局限**：它能创建**任意多个 Pod 实例**并维护其正常运行，但**不关心 Pod 在哪些节点上运行** —— 在它看来 Pod 的运行环境与功能无关，**只要 Pod 数量足够，应用就应该正常工作**。
- 这个假设对大多数业务没问题（**Nginx、WordPress、MySQL**：不需要知道集群/节点细节，配置好环境变量和存储卷，**在哪里"跑"都一样**）。
- 但**有些业务与主机存在"绑定"关系，必须依附于节点才能产生价值**：

| 业务类型 | 为什么必须每节点一个 | 例子 |
|---|---|---|
| **网络应用** | 否则节点**无法加入 Kubernetes 网络** | kube-proxy |
| **监控应用** | 需要**每个节点一个 Pod 监控节点状态、实时上报** | Prometheus |
| **日志应用** | 需要**在每个节点上运行才能搜集容器运行时产生的日志数据** | Fluentd |
| **安全应用** | 每个节点都要一个 Pod 执行**安全审计、入侵检查、漏洞扫描** | — |

> [!note] 核心结论
> Deployment 管理的 Pod **数量固定，且可能在集群里"漂移"**；而实际需求是**在每个节点上都运行 Pod，即 Pod 数量与节点数量保持同步**。
> 所以 Kubernetes 定义了新对象 **DaemonSet**：**形式上和 Deployment 类似**，都是管理控制 Pod，**但调度策略不同** —— **目标是每个节点上"运行且仅运行一个 Pod"**，就像给节点配上一只"**看门狗**"忠实地"守护"节点，这是 DaemonSet 名字的由来。

### 13.2 如何使用 YAML 描述 DaemonSet

- DaemonSet 和 Deployment 都属于在线业务，所以**它们也都是 `apps` 组**；`kubectl api-resources` 可查：**简称 `ds`**。

```bash
# Kubernetes 不支持自动创建 DaemonSet 样板，变通办法：先建 Deployment 再改
kubectl create deploy redis-ds --image=redis:5-alpine --dry-run=client -o yaml > ds.yml
# 然后手改：kind 改成 DaemonSet，删除 spec.replicas
```

> [!warning] 易错点：不能 `kubectl create daemonset`
> **Kubernetes 不提供自动创建 DaemonSet YAML 样板的功能**，也就是说**不能用 `kubectl create` 直接创建出一个 DaemonSet 对象**。变通办法二选一：
> ① 到官网 `https://kubernetes.io/zh/docs/concepts/workloads/controllers/daemonset/` 拷贝示例再裁剪；
> ② **先用 `kubectl create` 创建 Deployment 样板，把 `kind` 改成 DaemonSet，再删除 `spec.replicas`**。

> [!note] 核心考点：DaemonSet vs Deployment 的 spec 差异
> - 前面的 `kind`、`metadata` 是对象独有信息，自然不同；
> - `spec` 部分 DaemonSet **也有 `selector` 字段**，匹配 `template` 里 Pod 的 labels，**和 Deployment 几乎一模一样**；
> - **DaemonSet 在 spec 里没有 `replicas` 字段** —— 这是它与 Deployment 的**关键不同点**，意味着**不会创建多个 Pod 副本，而是在每个节点上只创建一个 Pod 实例**。
>
> 结论：**DaemonSet 仅仅是在 Pod 的部署调度策略上与 Deployment 不同，其他都相同；某种程度上可以把 DaemonSet 看作 Deployment 的一个特例。**

### 13.3 如何在 Kubernetes 里使用 DaemonSet

```bash
kubectl apply -f ds.yml
kubectl get ds
kubectl get pod
```

- 虽然没有指定 Pod 数量，但 **DaemonSet 自己会去查找集群里的节点，在节点里创建 Pod**。
- 原文实测环境：**一个 Master、一个 Worker**；**Master 默认不跑应用**，所以 DaemonSet **只生成了一个 Pod，运行在了 worker 节点上**。

> [!question] 自测：为什么 Master 上没跑？
> 按 DaemonSet 本意应每节点一个 Pod 实例，但 **Master 节点被排除在外** —— 它的设计与 Kubernetes 集群的工作机制发生了冲突。Kubernetes 为此定义了两个概念：**污点（taint）和容忍度（toleration）**，用来应对 Pod 在某些节点的"**调度**"和"**驱逐**"问题。

### 13.4 什么是污点（taint）和容忍度（toleration）

- **污点**：Kubernetes **节点的一个属性**，作用是给节点"贴标签"（**"污点"和 labels 的区别在于它作用于调度**）。
- **容忍度**：与"污点"相对，属于 **Pod**，就是 **Pod 能否"容忍"污点**。

```bash
kubectl describe node            # 查看 Master/Worker 的 taint
kubectl taint node master node-role.kubernetes.io/master:NoSchedule-   # 去污点（末尾加 -）
kubectl taint node master node-role.kubernetes.io/master:NoSchedule    # 加回污点
```

> [!note] 核心考点：Master 为什么没有 Pod
> Kubernetes 在创建集群时会**自动给节点加上一些"污点"**。原文实测：
> - **Master 节点默认有一个 taint**，名字是 **`node-role.kubernetes.io/master`**，效果是 **`NoSchedule`**（**拒绝 Pod 调度到本节点上运行**）；
> - **Worker 节点的 taint 字段是空的**。
>
> 这正是 Master 与 Worker 在 Pod 调度策略上的区别所在：**通常 Pod 都不能容忍任何"污点"，所以加了 taint 的 Master 节点就无缘 Pod 了**。

**让 Pod 跑到 Master 上的两种方法**

| 方法 | 做法 | 影响面 | 适用 |
|---|---|---|---|
| **① 去掉污点**（改 Node） | `kubectl taint node <node> <taint名>:<效果>-`（**去掉污点要额外加一个 `-`**） | **大**：**修改的是 Node 的状态**，可能导致很多 Pod 都跑到这个节点上 | 想让 Master 彻底等同 Worker |
| **② 加容忍度**（改 Pod） | 为 Pod 添加 **`tolerations`** 字段 | **小**：**保留 Node 的"污点"，只让某些 Pod 运行在个别节点上，实现"精细化"调度** | 推荐做法 |

```yaml
spec:
  tolerations:                        # 数组，可列出多个被容忍的污点
  - key: node-role.kubernetes.io/master
    effect: NoSchedule
    operator: Exists                  # 一般用 Exists：存在这个名字和效果的污点即可
```

> [!note] `tolerations` 写法要点
> - 是一个**数组**，里面可以列出**多个**被"容忍"的"污点"，需要写清楚**"污点"的名字、效果**；
> - 比较特别的是要用 **`operator` 字段指定如何匹配"污点"**，**一般使用 `Exists`**（即"存在这个名字和效果的污点"）。
> - 原文流程：先用 `kubectl taint` 把 Master 的污点**加上**，再重新部署带 `tolerations` 的 DaemonSet → **DaemonSet 仍有两个 Pod，分别运行在 Master 和 Worker 上，与方法①效果相同**。

> [!tip] 通用性
> **"容忍度"并不是 DaemonSet 独有的概念，而是从属于 Pod**。理解后可以**在 Job/CronJob、Deployment 里为它们管理的 Pod 也加上 `tolerations`**，从而更灵活地调度应用。

### 13.5 什么是静态 Pod

- DaemonSet 是运行节点专属 Pod **最常用的方式**，但**不是唯一方式**；Kubernetes 还支持"**静态 Pod**"。
- 特点：
  - **非常特殊，不受 Kubernetes 系统的管控**，**不与 apiserver、scheduler 发生关系**，所以是"**静态**"的；
  - 既然是 Pod，也必然"跑"在**容器运行时**上，**也有 YAML 文件描述**；
  - **唯一能够管理它的 Kubernetes 组件只有每个节点上的 kubelet**。

> [!note] 核心考点：静态 Pod 的目录
> YAML 文件**默认存放在节点的 `/etc/kubernetes/manifests` 目录下**，这是 **Kubernetes 的专用目录**。
> **Kubernetes 的 4 个核心组件 apiserver、etcd、scheduler、controller-manager 原来都以静态 Pod 的形式存在** —— 这也是**为什么它们能够先于 Kubernetes 集群启动**的原因。

> [!warning] 使用建议
> 如果有 DaemonSet 无法满足的特殊需求，可以考虑静态 Pod：**写个 YAML 放到该目录，节点的 kubelet 会定期检查目录里的文件，发现变化就调用容器运行时创建或删除静态 Pod**。但它**不受 Kubernetes 控制，必须在节点上纯手动部署，应当慎用**。

### 13.6 小结

1. **DaemonSet 的目标是为集群里的每个节点部署唯一的 Pod**，常用于**监控、日志**等业务。
2. DaemonSet 的 YAML 描述**与 Deployment 非常接近，只是没有 `replicas` 字段**。
3. **"污点"和"容忍度"** 是与 DaemonSet 相关的两个重要概念，**分别从属于 Node 和 Pod**，共同决定 Pod 的调度策略。
4. **静态 Pod** 也可以实现和 DaemonSet 同样的效果，但**不受 Kubernetes 控制，必须在节点上纯手动部署，应当慎用**。

> [!question] 自测
> Q：DaemonSet 与 Deployment 的关键差异？Master 上的默认 taint 名与效果？让 Pod 上 Master 的两种方法哪种副作用小？
> A：无 `replicas`、按节点数量部署；`node-role.kubernetes.io/master:NoSchedule`；**加 tolerations**（改 Pod）副作用小于去污点（改 Node）。

---

## 14 Service：微服务架构的应对之道

> [!abstract] 本章主线
> Kubernetes 专门定义了一个新对象 **Service**，它是**集群内部的负载均衡机制**，用来解决**服务发现**的关键问题。本章：为什么要有 Service → YAML 描述 → 使用与验证 → **域名方式** → **对外暴露（NodePort）**。

### 14.1 为什么要有 Service

- 问题：**Pod 的生命周期比较"短暂"**。虽然 Deployment/DaemonSet 能**维持 Pod 总体数量的稳定**，但运行中难免有 **Pod 销毁又重建**，导致 **Pod 集合处于动态变化之中**。
- 危害：这种"**动态稳定**"对于流行的**微服务架构**来说**非常致命** —— 后台 Pod 的 IP 地址老是变来变去，客户端该怎么访问？
- 业界既有方案：**"负载均衡"**（典型如 **LVS、Nginx**）：在前端与后端之间加入一个"**中间层**"，**屏蔽后端的变化，为前端提供稳定的服务**。但 **LVS、Nginx 毕竟不是云原生技术**，所以 Kubernetes 按此思路定义了新 API 对象 **Service**。

**Service 的工作原理**

- Kubernetes 会给 Service **分配一个静态 IP 地址**，然后它**自动管理、维护后面动态变化的 Pod 集合**；客户端访问 Service，它根据某种策略**把流量转发给后面的某个 Pod**。
- 实现：**Service 使用了 iptables 技术**，**每个节点上的 kube-proxy 组件自动维护 iptables 规则**。客户端不再关心 Pod 具体地址，**只要访问 Service 的固定 IP**，Service 就根据 iptables 规则**转发请求给它管理的多个 Pod** —— 典型的负载均衡架构。

| 负载均衡实现方式 | 性能 |
|---|---|
| **userspace** | **性能更差** |
| **iptables** | 中间（Service 默认使用） |
| **ipvs** | **性能更好** |

> [!note] 核心考点
> Service 并不是只能用 iptables 实现负载均衡，**还有另外两种：`userspace`（性能更差）和 `ipvs`（性能更好）**。三种可选，iptables 是默认。

> [!info] 建议复习原书图表：Service 通过 iptables/kube-proxy 转发流量到多个 Pod 的架构图
> 核心结论：**新增的这一层"静态 IP"屏蔽了后端 Pod 的动态变化**，实现了服务发现与负载均衡，而维护 iptables 规则的是每个节点上的 kube-proxy。

### 14.2 如何使用 YAML 描述 Service

```bash
kubectl api-resources                                                  # svc / v1
kubectl expose deploy ngx-dep --port=80 --target-port=80 --dry-run=client -o yaml
```

> [!note] 基本信息
> Service **简称 `svc`**，**`apiVersion` 是 `v1`** —— 这说明它**与 Pod 一样，属于 Kubernetes 的核心对象，不关联业务应用，与 Job、Deployment 不同**。

> [!warning] 易错点：样板命令不是 `kubectl create`
> 要自动生成 Service 的 YAML 样板，**不是用 `kubectl create`，而是 `kubectl expose`**。使用时还要用参数 **`--port`**（映射端口）和 **`--target-port`**（容器端口）分别指定；**Service 自己的 IP 和后端 Pod 的 IP 都可以自动生成**。**用法上和 Docker 的 `-p` 参数很类似**。

```yaml
apiVersion: v1
kind: Service
metadata:
  name: ngx-svc
spec:
  selector:                    # 过滤出要代理的 Pod
    app: ngx-dep
  ports:
  - port: 80                   # 外部端口（Service 端口）
    targetPort: 80             # 内部端口（容器端口）
    protocol: TCP              # 协议
```

> [!note] 核心考点：spec 里只有两个关键字段
> - **`selector`**：作用与 Deployment/DaemonSet 里一样，**用来过滤出要代理的那些 Pod**；因为指定代理 Deployment，**Kubernetes 自动填上了 `ngx-dep` 的标签**，会选择该 Deployment 部署的所有 Pod。**这个标签机制虽然简单，却非常强大有效，很轻松就关联上了 Deployment 的 Pod**。
> - **`ports`**：里的三个字段分别是 **外部端口、内部端口、使用的协议**；示例里内外部都用 **80**，协议 **TCP**。

### 14.3 如何在 Kubernetes 里使用 Service

**实验准备（原文步骤）**

1. 先创建一个 **ConfigMap**，定义一个 **Nginx 配置片段**，它会**输出服务器的地址、主机名、请求的 URI 等基本信息**；
2. 在 Deployment 的 **`template.volumes`** 里定义存储卷，再用 **`volumeMounts`** 把配置文件加载进 Nginx 容器；
3. 部署 Deployment，然后 `kubectl apply` 创建 Service。

```bash
kubectl apply -f svc.yml
kubectl get svc                     # Kubernetes 自动分配静态 IP（原文实测 10.96.240.115）
kubectl describe svc ngx-svc        # 看它代理了哪些后端 Pod（Endpoints）
kubectl get pod -o wide             # 对比 Pod 实际 IP
```

> [!note] 核心考点：Service IP 的两个特点
> - **地址段独立于 Pod 地址段**（原文：Service 是 `10.96.240.115`，Pod 是 `10.10.xx.xx`）；
> - **Service 的 IP 地址是一个"虚地址"，不存在实体，只能用来转发流量**。
>
> 原文验证：`kubectl describe` 显示 Service 管理了两个 endpoint —— **`10.10.0.232:80`** 和 **`10.10.1.86:80`**，与 `kubectl get pod -o wide` 看到的 Nginx Pod 实际地址一致 → **验证了 Service 用一个静态 IP 代理了两个 Pod 的动态 IP**。

### 14.4 那怎么测试 Service 的负载均衡效果呢？

- 因为 **Service、Pod 的 IP 地址都是集群的内部网段**，所以**需要用 `kubectl exec` 进入 Pod 内部（或 ssh 登录集群节点）**，再用 **`curl`** 访问 Service。
- 在 Pod 里 `curl` 访问 Service 的 IP，**会看到它把数据转发给后端的 Pod**，输出信息会显示**具体是哪个 Pod 响应了请求** → 表明 Service **确实完成了对 Pod 的负载均衡任务**。

> [!note] 自动化的服务发现（演练）
> 试着删掉一个 Pod：**Pod 被 Deployment 管理 → 删除后自动重建**；**Service 又通过 controller-manager 实时监控 Pod 的变化 → 立即更新它代理的 IP 地址**。原文实测：有一个 IP `10.10.1.86` 消失了，换成了新的 **`10.10.1.87`**（新创建的 Pod）。

> [!warning] 易错点：Service 的 IP **ping 不通**
> 用 `ping` 测试 Service IP **会发现根本 ping 不通** —— 因为 **Service 的 IP 地址是"虚"的，只用于转发流量**，所以 ping 无法得到回应数据包。**不要用 ping 来判断 Service 是否可用，要用 curl / nc 测端口。**

### 14.5 如何以域名的方式使用 Service

- 此时 **Kubernetes 的 DNS 插件就派上用场**：它可以**为 Service 创建易写易记的域名**，让 Service 更容易使用。

> [!note] 核心考点：名字空间（namespace）
> - 与**用于资源隔离的 Linux namespace 技术完全不同** —— Kubernetes **只是借用了这个术语，但目标是类似的**：**在集群里实现对 API 对象的隔离和分组**。
> - namespace **简写是 `ns`**，用 **`kubectl get ns`** 查看集群里有哪些名字空间。
> - **Kubernetes 有一个默认名字空间叫 `default`**，**不显式指定时 API 对象都在这个 `default` 里**；其他名字空间各有用途，例如 **`kube-system` 包含了 apiserver、etcd 等核心组件的 Pod**。

> [!note] 核心考点：Service 的域名形式
> 因为 DNS 是一种层次结构，**为避免太多域名冲突，Kubernetes 把名字空间作为域名的一部分**：
> - **完全形式：`对象.名字空间.svc.cluster.local`**；
> - 很多时候可以省略后缀，直接写 **`对象.名字空间`** 甚至只写 **`对象名`**（**默认使用对象所在的名字空间**，如 `default`）。

```bash
kubectl exec -it ngx-pod -- sh
curl ngx-svc                          # 最简形式（同 namespace）
curl ngx-svc.default                  # 带名字空间
curl ngx-svc.default.svc.cluster.local   # 完全限定域名
```

- 效果：**不再关心 Service 的 IP 地址，只需要知道它的名字**，就可以用 DNS 方式访问后端服务。

> [!note] Pod 也有域名
> Kubernetes **为每个 Pod 分配了域名**，形式是 **`IP 地址.名字空间.pod.cluster.local`**，但**需要把 IP 地址里的 `.` 改成 `-`**。例如地址 `10.10.1.87` 对应的域名是 **`10-10-1-87.default.pod`**。

### 14.6 如何让 Service 对外暴露服务

- Service 作为负载均衡技术，**不仅能管理集群内部服务，还能担当向集群外部暴露服务的重任**。
- Service 有关键字段 **`type`**，表示它是**哪种类型的负载均衡**。前面看到的用法都是对集群**内部** Pod 的负载均衡，所以字段值是**默认的 `ClusterIP`** —— **静态 IP 地址只能在集群内访问**。

| type | 说明 | 原文环境可用性 |
|---|---|---|
| **`ClusterIP`** | **默认**；只在集群内可访问 | ✅ |
| **`ExternalName`** | 一般由**云服务商提供** | 实验环境用不到 |
| **`LoadBalancer`** | 一般由**云服务商提供** | 实验环境用不到 |
| **`NodePort`** | 除做负载均衡外，**还会在集群里的每个节点上创建一个独立的端口**，用这个端口对外提供服务 —— 这正是 "NodePort" 名字的由来 | ✅ 本章重点 |

```bash
kubectl expose deploy ngx-dep --port=80 --target-port=80 --type=NodePort --dry-run=client -o yaml
```

```yaml
spec:
  type: NodePort
  selector:
    app: ngx-dep
  ports:
  - port: 80
    targetPort: 80
    protocol: TCP
```

- 创建后 `kubectl get svc`：**`TYPE` 变成 `NodePort`**，**PORT 列除了集群内部使用的 `80`，还多出了一个 `30651`** —— 这就是 **Kubernetes 在节点上为 Service 创建的专用映射端口**。
- 因为**该端口号属于节点、外部能直接访问**，所以**不用登录集群节点或进入 Pod**，**在集群外直接使用任意一个节点的 IP 就能访问 Service 及后端服务**。原文实测：在服务器 `192.168.10.208` 上 curl 集群的两个节点 **`192.168.10.210`、`192.168.10.220`**，都能得到 Nginx Pod 的响应数据。

> [!info] 建议复习原书图表：NodePort 与 Service、Deployment 对应关系图
> 核心结论：**NodePort 在每个节点上都开同一个端口，再由 kube-proxy 路由到真正的后端 Service/Pod**；它把"对外暴露"的能力从 Pod 上解耦到节点端口上。

> [!warning] 易错点 / 缺点：NodePort 的三个固有缺点
> 1. **端口数量有限**：Kubernetes 为避免冲突，**默认只在 `30000~32767` 范围内随机分配**，**只有 2000 多个**，而且**都不是标准端口号** —— 对有大量业务应用的系统**根本不够用**。
> 2. **每个节点都开端口**，然后用 kube-proxy 路由到真正的后端 Service，对于**计算节点很多的大集群**会带来**网络通信成本，不是特别经济**。
> 3. **要求向外界暴露节点的 IP 地址**，这在很多时候不可行；**为安全还需要在集群外再搭一个反向代理**，增加了方案复杂度。
>
> → 这正是第 15 章 **Ingress** 要解决的问题。

### 14.7 小结

1. **Pod 生命周期很短暂，会不停创建销毁**，所以需要 Service 实现负载均衡 —— 它**由 Kubernetes 分配固定 IP 地址，屏蔽后端 Pod 变化**。
2. Service 使用**与 Deployment/DaemonSet 相同的 `selector` 字段**选择要代理的后端 Pod，**是松耦合关系**。
3. 基于 **DNS 插件**，可以**以域名方式访问 Service**，比静态 IP 更方便。
4. **名字空间**是 Kubernetes 用来隔离对象的方式，实现**逻辑上的对象分组**；**Service 的域名里就包含了名字空间限定**。
5. Service **默认类型是 `ClusterIP`**（只能在集群内部访问）；改成 **`NodePort`** 就会**在节点上开启一个随机端口号**，让外界也能访问内部服务。

> [!question] 自测
> Q：Service 的 IP 为什么 ping 不通？NodePort 端口范围？Service 完全限定域名怎么写？为什么 ClusterIP 地址段与 Pod 地址段不同？
> A：它是虚地址、只做转发；**30000~32767**；`<对象>.<名字空间>.svc.cluster.local`；Service 是独立于 Pod 网段的虚拟 IP 层（由集群分配）。

---

## 15 Ingress：集群进出流量的总管

> [!abstract] 本章主线
> Service 是**四层**负载均衡 → 能力有限 → 出现 **Ingress**，在**七层（HTTP/HTTPS）**上做路由；而 Ingress 只是规则集合，需要 **Ingress Controller** 真正干活；为了**解耦**二者又引入 **IngressClass**。本章按这三节的因果关系展开。

### 15.1 为什么要有 Ingress

- Service 的本质：**一个由 kube-proxy 控制的四层负载均衡**，**在 TCP/IP 协议栈上转发流量**。

> [!note] 核心考点：四层的两个局限
> 1. **四层负载均衡能力太有限**：只能**依据 IP 地址和端口号**做一些简单的判断和组合；而现在绝大多数应用都跑在**七层的 HTTP/HTTPS 协议**上，需要更多高级路由条件 —— **主机名、URI、请求头、证书等**，**这些在 TCP/IP 网络栈里根本看不见**。
> 2. **对外暴露能力弱**：Service 比较适合代理集群内部服务；要把服务暴露到集群外部，**只能使用 NodePort 或 LoadBalancer，它们都缺乏足够的灵活性**。

- Kubernetes 的解法沿用 Service 的思路：**既然 Service 是四层负载均衡，那就再引入一个新的 API 对象，在七层上做负载均衡**；并且这个对象还应承担更多职责 —— **作为流量的总入口，统管集群的进出口数据**。
- 命名：**Ingress，意思就是集群内外边界上的入口**。

### 15.2 为什么要有 Ingress Controller

- Ingress 可以说是**在七层上另一种形式的 Service**：它同样会**代理一些后端的 Pod**，也有一些**路由规则**来定义流量如何分配转发，只不过**这些规则都使用 HTTP/HTTPS 协议**。

> [!warning] 核心易错点：Ingress 自身没有服务能力（对比 Service ↔ kube-proxy）
> - **Service 本身没有服务能力**，它**只是一些 iptables 规则**；真正配置、应用这些规则的是**节点里的 kube-proxy 组件**。**没有 kube-proxy，Service 定义得再完善也没用**。
> - 同理：**Ingress 也只是一些 HTTP 路由规则的集合**，**相当于一份静态的描述文件**；要真正把规则在集群里实施运行，**还需要 Ingress Controller** —— **它的作用就相当于 Service 的 kube-proxy**，能够**读取、应用 Ingress 规则，处理、调度流量**。

- **为什么 Kubernetes 自己不做 Controller**：Ingress Controller **要做的事情太多，与上层业务联系太密切**，所以 Kubernetes **把它的实现交给了社区**，**任何人都可以开发 Ingress Controller，只要遵守 Ingress 规则就好** → 造成 Ingress Controller "**百花齐放**"的盛况。**Nginx 公司的开发实现是下载量最多的 Ingress Controller**。

> [!info] 建议复习原书图表：Ingress Controller 处理流量示意图
> 核心结论：**Ingress 是"声明"，Controller 是"执行者"**；就像 Service 依赖 kube-proxy 才能生效一样，缺了 Controller 的 Ingress 只是一纸静态规则。

### 15.3 为什么要有 IngressClass

**单 Controller 模式会带来的问题（四个）**

| # | 问题 |
|---|---|
| ① | 由于某些原因项目组**需要引入不同的 Ingress Controller**，但 **Kubernetes 不允许这样做** |
| ② | **Ingress 规则太多**，都交给一个 Ingress Controller 处理会**让它不堪重负** |
| ③ | **多个 Ingress 对象没有很好的逻辑分组方式**，管理和维护成本很高 |
| ④ | 集群里有**不同的租户**，对 Ingress 的需求差异很大甚至有冲突，**无法部署在同一个 Ingress Controller 上** |

> [!note] 核心结论
> Kubernetes 提出 **Ingress Class** 概念，**让它插在 Ingress 和 Ingress Controller 中间，作为流量规则和控制器的协调人，解除了 Ingress 和 Ingress Controller 的强绑定关系**。
> 用户转而管理 Ingress Class，**用它定义不同的业务逻辑分组，简化 Ingress 规则的复杂度**：例如 **Class A 处理博客流量、Class B 处理短视频流量、Class C 处理购物流量**。这些 Ingress 与 Ingress Controller **彼此独立，不会发生冲突**，上面的问题随着 Ingress Class 的引入迎刃而解。

> [!tip] 复习类比
> IngressClass 与存储里的 **StorageClass**、与 Deployment 的 **labels/selector** 是同一种套路：**加一层"分类/协调人"，把强绑定变弱引用**。

### 15.4 如何使用 YAML 描述 Ingress / Ingress Class

```bash
kubectl api-resources          # Ingress / IngressClass 的 apiVersion 都是 networking.k8s.io/v1
kubectl create ing ngx-ing --class=ngx-ink --rule="ngx.test/=ngx-svc:80" --dry-run=client -o yaml
```

> [!note] 基本信息
> - Ingress 和 Ingress Class 的 **`apiVersion` 都是 `networking.k8s.io/v1`**；
> - **Ingress 有简写 `ing`**；
> - **为什么找不到 Ingress Controller？** 因为它**和其他两个对象不太一样 —— 它不只是描述文件，而是一个要实际干活、处理流量的应用程序**；应用程序在 Kubernetes 里早就由 **Deployment 和 DaemonSet** 来管理了。

> [!note] 核心考点：`kubectl create ing` 的两个附加参数
> | 参数 | 作用 |
> |---|---|
> | **`--class`** | 指定 Ingress **从属的 Ingress Class 对象** |
> | **`--rule`** | 指定路由规则，基本形式是 **`URI=Service`**（访问某个 HTTP 路径就转发到对应的 Service 对象，再由 Service 转发给后端 Pod） |
>
> 对应 YAML 里两个关键字段：**`ingressClassName`** 和 **`rules`**。

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ngx-ing
spec:
  ingressClassName: ngx-ink          # 对应 --class
  rules:                             # 对应 --rule
  - host: ngx.test
    http:
      paths:
      - path: /
        pathType: Exact              # 精确匹配（另有 Prefix 前缀匹配）
        backend:
          service:
            name: ngx-svc            # 转发目标 Service
            port:
              number: 80
```

> [!note] `rules` 的结构（原文强调"拆散了"）
> 它把路由规则拆散：有 **`host`** 和 **`http.path`**；在 path 里又指定**路径匹配方式**，可以是**精确匹配（`Exact`）**或**前缀匹配（`Prefix`）**；再用 **`backend`** 指定转发的目标 Service 对象。

```yaml
apiVersion: networking.k8s.io/v1
kind: IngressClass
metadata:
  name: ngx-ink
spec:
  controller: nginx.org/ingress-controller     # 用哪个 Ingress Controller，名字看实现文档
```

> [!note] IngressClass 极简
> Ingress Class **本身没有实际功能，只起联系 Ingress 和 Ingress Controller 的作用**，所以定义非常简单：**`spec` 里只有一个必需字段 `controller`**，表示要使用哪个 Ingress Controller，**具体名字要看实现文档**（用 Nginx 开发的 Ingress Controller 则写 **`nginx.org/ingress-controller`**）。

### 15.5 如何在 Kubernetes 里使用 Ingress / Ingress Class

- 因为 Ingress Class 很小，原文把它**与 Ingress 合成了一个 YAML 文件**，用 `kubectl apply` 一次创建两个对象。

```bash
kubectl apply -f ingress.yml
kubectl get ing
kubectl get ingressclass
kubectl describe ing ngx-ing
```

- `kubectl describe` 可以看到更详细的 Ingress 信息：原文实测显示 Ingress 对象的路由规则 **Host/Path 就是 YAML 里设置的域名 `ngx.test/`**，而且**已经关联了 Service 对象，还有 Service 后面的两个 Pod**。

### 15.6 如何在 Kubernetes 里使用 Ingress Controller

- Nginx Ingress Controller 项目在 **GitHub** 上；因为它**以 Pod 的形式运行在 Kubernetes 里**，所以**同时支持 Deployment 和 DaemonSet 两种部署方式**（原文选择 **Deployment**）。
- 安装略微麻烦（有很多个 YAML），但**做简单试验只需要用到 4 个 YAML**：

| 步骤 | 作用 |
|---|---|
| **前两条命令** | 为 Ingress Controller 创建**独立的名字空间 `nginx-ingress`**，以及**相应的账号和权限**（**这是为了访问 apiserver 获取 Service、Endpoint 信息用的**） |
| **后两条命令** | 创建一个 **ConfigMap 和 Secret**，**用来配置 HTTP/HTTPS 服务** |

- 部署**不需要从头编写 Deployment**（Nginx 已提供示例 YAML），但**创建之前为适配自己的应用还必须要做几处小改动**。

```bash
kubectl apply -f ingress-controller.yml
kubectl get pod -n nginx-ingress        # 必须显式 -n，否则只看到 default
```

> [!warning] 易错点：Controller 在独立名字空间
> Ingress Controller **位于名字空间 `nginx-ingress`**，所以查看状态**必须用 `-n` 参数显式指定**，否则只能看到 `default` 名字空间里的 Pod。

> [!note] 核心考点：流量打通还需要一层 Service
> **Ingress Controller 本身也是一个 Pod**，想要向外提供服务**还是要依赖 Service 对象**。所以**至少还要再为它定义一个 Service**，使用 **NodePort 或 LoadBalancer** 暴露端口，**才能真正把集群的内外流量打通**。
> 测试时也有捷径：命令 **`kubectl port-forward`** 可以**直接把本地端口映射到 Kubernetes 集群的某个 Pod 里**，在测试验证时非常方便。

> [!info] 建议复习原书图表：各 API 对象（IngressClass / Ingress / Controller / Service / Pod）如何通过对象名字关联
> 核心结论：**对象之间靠"名字"弱引用串联**（Ingress 通过 `ingressClassName` 指向 Class、通过 `backend.service.name` 指向 Service；Class 通过 `controller` 指向实现；Controller 再由 Service/NodePort 暴露），任何一处名字写错都会静默失效。

**测试请求的关键（必考）**

```bash
curl --resolve ngx.test:80:127.0.0.1 http://ngx.test      # 或改 /etc/hosts 手工添加域名解析
```

> [!warning] 易错点：Ingress 必须用域名测
> 发测试请求时需要注意：**因为 Ingress 的路由规则是基于 HTTP 协议，所以不能用 IP 地址的方式访问，必须要用域名、URI**。可以修改 **`/etc/hosts`** 手工添加域名解析，也可以使用 curl 的 **`--resolve`** 参数指定解析规则（原文把 **`ngx.test` 强制解析到 `127.0.0.1`**，即被 `kubectl port-forward` 转发的本地地址）。
> 最终效果一样，都是把请求转发到集群内部的 Pod，但 **Ingress 的路由规则不再是 IP 地址，而是 HTTP 协议里的域名、URI 等要素**。

### 15.7 小结

1. **Service 是四层负载均衡，能力有限**，所以出现了 Ingress —— 它**基于 HTTP/HTTPS 协议定义路由规则**。
2. **Ingress 只是规则的集合，自身不具备流量管理能力**，需要 **Ingress Controller 应用 Ingress 规则才能真正发挥作用**。
3. **Ingress Class 解耦了 Ingress 和 Ingress Controller**，**应当使用 Ingress Class 来管理 Ingress 资源**。
4. **最流行的 Ingress Controller 是 Nginx Ingress Controller**，它**基于经典反向代理软件 Nginx**。

> [!question] 自测
> Q：Ingress 与 Service 的分工？为什么必须有 Controller？IngressClass 解决了什么？
> A：Service 四层转 IP:Port，Ingress 七层按 host/URI 路由；Ingress 只是静态规则，需 Controller（相当于 Service 的 kube-proxy）执行；IngressClass 解除 Ingress 与 Controller 的强绑定并做逻辑分组。

---

## 16 PersistentVolume：怎么解决数据持久化的难题？

> [!abstract] 本章主线
> 第 11 章的 `volumes` + `volumeMounts` 相当于给 Pod 挂了一个"虚拟盘"，但**只能存放较少数据，离真正的"虚拟盘"还差得远** —— 它用来注入配置。本章引入真正的持久化：**PV → PVC → StorageClass 三层 + 挂载到 Pod**。

### 16.1 什么是 PersistentVolume

- **Volume 的抽象价值**：Kubernetes 的 Volume 只定义了"有这么一个存储卷"，而**这个存储卷是什么类型、有多大容量、怎么存储，都可以自由发挥**；**Pod 不需要关心那些专业、复杂的细节，只要设置好 `volumeMounts`，就可以把 Volume 加载进容器里使用**。
- 顺着 Volume 概念延伸出 **PersistentVolume（一般简称 PV）**：**专门用来表示持久存储设备，但隐藏了存储的底层实现** —— 我们只需要知道**它能安全可靠地保管数据**即可。

> [!note] 核心考点：PV 的归属
> - PV 实际就是一些**存储设备、文件系统**（如 **Ceph、GlusterFS、NFS，甚至本地磁盘**）；**管理它们已经超出了 Kubernetes 的能力范围**，所以**一般由系统管理员单独维护，然后再在 Kubernetes 里创建对应的 PV**。
> - **PV 属于集群的系统资源，是和 Node 平级的一种对象 —— Pod 对它没有管理权，只有使用权**。

### 16.2 什么是 PersistentVolumeClaim / StorageClass

> [!note] 为什么不能直接挂 PV？
> 不同存储设备差异太大：**有的速度快、有的慢；有的可共享读写、有的只能独占读写；有的只有几百 MB、有的 TB/PB 级**。
> 只用一个 PV 对象管理这么多种设备**有点太勉强，不符合"单一职责"原则**，且**让 Pod 直接去选择 PV 也很不灵活**。于是 Kubernetes 又增加两个新对象，用的还是"**中间层**"思想，**把存储卷的分配管理过程再次细化**。

| 对象 | 简称 | 角色 | 说明 |
|---|---|---|---|
| **PersistentVolumeClaim** | **PVC** | **Pod 的代理**，代表 Pod 向系统申请 PV | 用来**向 Kubernetes 申请存储资源**；**一旦资源申请成功，Kubernetes 就会把 PV 和 PVC 关联在一起，这个动作叫做"绑定（bind）"** |
| **StorageClass** | — | **PVC 与 PV 之间的"协调人"** | **抽象特定类型的存储系统**（如 Ceph、NFS），**帮助 PVC 找到合适的 PV**；**简化 Pod 挂载"虚拟盘"的过程，让 Pod 看不到 PV 的实现细节** |

> [!tip] 一句话逻辑链
> 存储设备种类太多、PV 太多 → **PVC 不必遍历查找**（否则很麻烦）→ 由 **StorageClass** 按类型撮合 → 绑定 PV-PVC → Pod 只面向 PVC。

### 16.3 如何使用 YAML 描述 PersistentVolume

- 最简单的类型是本机存储 **`HostPath`**，**它和 Docker 挂载本地目录的 `-v` 参数非常类似**。

> [!warning] 步骤前置（不能忘）
> 因为 **Pod 会在集群的任意节点上运行**，**首先必须作为系统管理员在每个节点上创建目录**，它将作为本地存储卷挂载到 Pod 里。原文为省事在 `/tmp` 里建立名为 **`host-10m-pv`** 的目录，**表示一个只有 10MB 容量的存储设备**。
> 另外：**不能用 `kubectl create` 直接创建 PV 对象**，只能用 **`kubectl api-resources`、`kubectl explain` 查看 PV 的字段说明，手动编写 PV 的 YAML**。

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: host-10m-pv
spec:
  storageClassName: host-test        # 存储类型的抽象（名字可任意起，如 manual/hand-work）
  accessModes:
  - ReadWriteOnce
  capacity:
    storage: 10Mi
  hostPath:
    path: /tmp/host-10m-pv
```

> [!note] 核心考点 1：`accessModes`（3 种）
> | 模式 | 含义 |
> |---|---|
> | **`ReadWriteOnce`** | 存储卷**可读可写，但只能被一个节点上的 Pod 挂载** |
> | **`ReadOnlyMany`** | 存储卷**只读不可写，可以被任意节点上的 Pod 多次挂载** |
> | **`ReadWriteMany`** | 存储卷**可读可写，也可以被任意节点上的 Pod 多次挂载** |
>
> **这 3 种访问模式限制的对象是"节点"而不是 Pod** —— 因为**存储是系统级别的概念，不属于 Pod 里的进程**。本地目录只能在本机使用，所以该 PV 用 `ReadWriteOnce`。

> [!note] 核心考点 2：`capacity`
> 表示存储设备的容量（示例设为 **10MB**）。**Kubernetes 里定义存储容量使用的是国际标准**：日常习惯使用的 KB/MB/GB 基数是 1024，**要写成 `Ki/Mi/Gi`**，**一定要小心不要写错，否则单位不一致实际容量就会对不上**。

- **`hostPath`** 最简单：**指定存储卷的本地路径**（也就是在节点上创建的目录）。

### 16.4 如何使用 YAML 描述 PersistentVolumeClaim

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: host-5m-pvc
spec:
  storageClassName: host-test        # 与 PV 一致
  accessModes:
  - ReadWriteOnce                    # 与 PV 一致
  resources:
    requests:
      storage: 5Mi                   # 期望容量（注意不是 capacity 字段）
```

> [!note] 核心考点：PVC 与 PV 的字段差异
> PVC 内容与 PV 很像，**但它不表示实际的存储，而是一个"申请"或"声明"** —— `spec` 里的字段描述的是**对存储的"期望状态"**。
> 因此：**`storageClassName`、`accessModes` 和 PV 一样**，但**不会有 `capacity` 字段，而是要用 `resources.requests` 表示希望要有多大的容量**。

### 16.5 如何在 Kubernetes 里使用 PersistentVolume

```bash
kubectl apply -f host-path-pv.yml
kubectl get pv                       # 容量 10MB，访问模式 RWO，SC=host-test，状态 Available
kubectl apply -f host-path-pvc.yml
kubectl get pv / kubectl get pvc     # 两者状态都是 Bound
```

> [!note] 核心考点：绑定（bind）的机制与结果
> 一旦 PVC 创建成功，**Kubernetes 会立即通过 `StorageClass`、`resources` 等条件在集群里查找符合要求的 PV**，找到合适的就"绑定"在一起。
> 原文实测细节：**PVC 申请 5MB，但系统里只有一个 10MB 的 PV，没有更合适的对象 → Kubernetes 只能把这个 PV 分配出去，多出的容量算是"福利"**。**两个对象状态都是 `Bound`**，**PVC 的实际容量就是 PV 的容量 10MB，而不是最初申请的 5MB**。

> [!warning] 易错点：申请量大于可用 PV
> 如果把 PVC 申请容量改大（如改成 **100MB**）：**PVC 会一直处于 `Pending` 状态** —— 这意味着 **Kubernetes 没找到符合要求的存储、无法分配资源**，只能**等待有满足要求的 PV 才能完成绑定**。

### 16.6 如何为 Pod 挂载 PersistentVolume

```yaml
spec:
  volumes:
  - name: host-pvc-vol
    persistentVolumeClaim:          # 因为我们用的是 PVC，这里必须有它
      claimName: host-5m-pvc
  containers:
  - image: nginx:alpine
    name: ngx-pvc-pod
    volumeMounts:
    - mountPath: /tmp
      name: host-pvc-vol
```

- 步骤：**先在 `spec.volumes` 定义存储卷，再在 `containers.volumeMounts` 挂载进容器**；**因为我们用的是 PVC，所以要在 `volumes` 里用字段 `persistentVolumeClaim` 指定 PVC 的名字**。
- 原文把这个存储卷挂载到了 Nginx 容器的 **`/tmp`** 目录，并把 Pod 与 PVC/PV 的关系画成了图。

```bash
kubectl apply -f ngx-pvc-pod.yml
kubectl get pod -o wide              # 原文实测：Pod 被调度到 worker 节点
kubectl exec -it ngx-pvc-pod -- sh   # 进容器写文件验证
```

> [!note] 持久化的证明
> 因为 **Pod 产生的数据已经通过 PV 存在了磁盘上**，所以 **Pod 删除后再重新创建，挂载存储卷时会依然使用这个目录，数据保持不变，也就实现了持久化存储**。

> [!info] 建议复习原书图表：Pod 与 PVC/PV 的关系图（省略 accessModes）
> 核心结论：**Pod → `volumeMounts` → `volumes.persistentVolumeClaim` → PVC →（bind）→ PV →（真实存储）**；Pod 只见 PVC，不见具体存储设备。

> [!warning] 易错点：HostPath 不能跨节点
> 因为这个 PV 是 **HostPath 类型，只在本节点存储**，**如果 Pod 重建时被调度到其他节点，即使加载了本地目录，也不会是之前的存储位置，持久化功能也就失效了**。
> 所以 **HostPath 类型的 PV 一般用来做测试，或者用于 DaemonSet 这样与节点关系比较密切的应用**。（→ 引出第 17 章的 NFS。）

### 16.7 小结

1. **PersistentVolume（PV）** 是 Kubernetes **对存储设备的抽象**，**由系统管理员维护**，需要描述清楚**存储设备的类型、访问模式、容量**等信息。
2. **PersistentVolumeClaim（PVC）** 代表 **Pod 向系统申请存储资源**，它**声明对存储的要求**，**Kubernetes 会查找最合适的 PV 然后绑定**。
3. **StorageClass** 抽象**特定类型的存储系统**，**归类分组 PV 对象**，用来**简化 PV/PVC 的绑定过程**。
4. **HostPath** 是最简单的一种 PV，**数据存储在节点本地，速度快但不能跟随 Pod 迁移**。

> [!question] 自测
> Q：`accessModes` 限制的是节点还是 Pod？容量单位 MiB 怎么写？PVC 申请 5MB 却绑定到 10MB PV 会怎样？
> A：**限制的是节点**；写成 **`Mi`/`Gi`**（1024 进制）而非 MB/GB；会绑定成功且**实际容量取 PV 的 10MB**（多出部分算福利）。

---

## 17 PersistentVolume + NFS：怎么使用网络共享存储？

> [!abstract] 本章主线
> 第 16 章用 **HostPath** 挂载"虚拟盘"，但存储卷**只能在本机使用**，而 **Pod 经常在集群里"漂移"** → 必须改成**网络存储**（Pod 无论在哪，只要知道 IP 或域名就能通过网络访问存储）。原文选择相对简单的 **NFS（Network File System）**。
> 本章路径：装 NFS 服务端 → 装客户端 → 静态 NFS 存储卷 → 部署 NFS Provisioner → 动态存储卷。

> [!note] 技术选型说明
> 网络存储是非常热门的领域，有很多知名产品：**AWS、Azure、Ceph**；Kubernetes 还专门定义了 **CSI（Container Storage Interface）规范**。不过**这些存储类型的安装、使用都比较复杂，在实验环境里部署难度比较高**，所以选了 NFS。

### 17.1 如何安装 NFS 服务器

- **架构**：NFS 采用 **Client/Server 架构**，需要选定一台主机作为 **Server**（安装 NFS 服务端）；其他要使用存储的主机作为 **Client**（安装 NFS 客户端工具）。
- 原文做法：在 Kubernetes 集群里再增添一台名叫 **Storage** 的服务器，在上面安装 NFS 实现网络存储/共享网盘功能。**不过 Storage 只是逻辑概念，实际部署完全可以合并到集群里的某台主机**。

```bash
sudo apt -y install nfs-kernel-server          # Ubuntu 安装 NFS 服务端
mkdir -p /tmp/nfs                              # 指定存储位置（一般应建专门的 /data 目录）
sudo vi /etc/exports                           # 指定目录名、允许访问的网段、权限等参数
sudo exportfs -ra                              # 通知 NFS 让配置生效
sudo exportfs -v                               # 验证效果
sudo systemctl start nfs-kernel-server         # 启动 NFS 服务器
showmount -e                                   # 检查 NFS 的网络挂载情况
```

> [!note] 配置三要素
> 修改 **`/etc/exports`** 时要指定：**目录名、允许访问的网段、权限**等参数；改好之后**必须用 `exportfs -ra` 通知 NFS 让配置生效**，再用 **`exportfs -v` 验证**。

### 17.2 如何安装 NFS 客户端

- 有了 NFS 服务器之后，**为了让 Kubernetes 集群能够访问 NFS 存储服务，还需要在每个节点上都安装 NFS 客户端**。

```bash
sudo apt -y install nfs-common                 # 节点安装 NFS 客户端
showmount -e 192.168.10.208                    # IP 要写成 NFS 服务器的地址
mkdir -p /tmp/test                             # 创建挂载点
sudo mount -nfs 192.168.10.208:/tmp/nfs /tmp/test     # 手动挂载共享目录
touch /tmp/test/x.yml                          # 在挂载点里创建文件测试
```

- 验证：**回到 NFS 服务器检查共享目录 `/tmp/nfs`，应该也会出现同样的文件 `x.yml`** → NFS 安装成功。
- 意义：**之后集群里的任意节点，只要通过 NFS 客户端，就能把数据写入 NFS 服务器，实现网络存储**。

> [!warning] 易错点
> 每个 **Node** 都要装客户端（不是只装 Master/Pod 所在节点），否则调度到未装客户端的节点时会挂载失败。

### 17.3 如何使用 NFS 存储卷（静态）

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: nfs-1g-pv
spec:
  storageClassName: nfs
  accessModes:
  - ReadWriteMany        # 由 NFS 特性决定：支持多个节点同时访问一个共享目录
  capacity:
    storage: 1Gi
  nfs:
    path: /tmp/nfs/1g-pv          # 共享目录名（必须在 NFS 服务器上事先建好）
    server: 192.168.10.208        # NFS 服务器 IP
```

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: nfs-1g-pvc
spec:
  storageClassName: nfs
  accessModes:
  - ReadWriteMany
  resources:
    requests:
      storage: 1Gi                # 写成 1GB，和 PV 容量相同
```

```bash
kubectl apply -f nfs-static-pv.yml
kubectl get pv
kubectl apply -f nfs-static-pvc.yml
kubectl get pvc
```

> [!note] 核心考点
> - 手工分配时要指定 **`storageClassName: nfs`**，`accessModes` 可设成 **`ReadWriteMany`** —— **这是由 NFS 的特性决定的，它支持多个节点同时访问一个共享目录**（对比 HostPath 只能用 `ReadWriteOnce`）。
> - 因为是 NFS 系统，**YAML 里还要添加 `nfs` 字段，指定 NFS 服务器的 IP 地址和共享目录名**；原文在 NFS 服务器的 `/tmp/nfs` 里又创建了 **`1g-pv`** 目录表示 1GB 可用空间，**PV 的 `capacity` 也要设置成同样的数值，即 `1Gi`**。
> - PVC 内容和 PV 差不多，**但不涉及 NFS 存储的细节**，只需用 `resources.requests` 表示希望要多大容量。

> [!warning] 易错点：PV 卡在 pending
> **再次提醒：`spec.nfs` 里的 IP 地址一定要正确、路径一定要存在（事先创建好）**，否则 **Kubernetes 按 PV 描述无法挂载 NFS 共享目录，PV 就会处于 "pending" 状态无法使用**。

**Pod 挂载与验证**

```yaml
spec:
  volumes:
  - name: nfs-pvc-vol
    persistentVolumeClaim:
      claimName: nfs-1g-pvc
  containers:
  - image: nginx:alpine
    name: ngx-nfs-pod
    volumeMounts:
    - mountPath: /tmp
      name: nfs-pvc-vol
```

- 因为 **PV/PVC 里指定了 `storageClassName: nfs`，节点上也安装了 NFS 客户端**，所以 **Kubernetes 会自动执行 NFS 挂载动作**，把 NFS 的共享目录 `/tmp/nfs/1g-pv` 挂载到 Pod 里的 `/tmp`，**完全不需要手动管理**。
- 验证：`kubectl exec` 进 Pod 操作文件 → 再看 NFS 服务器的 `/tmp/nfs/1g-pv` 目录，**会发现 Pod 里创建的文件确实写入了共享目录**。

> [!note] 与 HostPath 的根本差别
> **因为 NFS 是一个网络服务，不会受 Pod 调度位置的影响**，所以**只要网络通畅，这个 PV 对象就会一直可用，数据实现了真正的持久化存储**。

### 17.4 如何部署 NFS Provisioner

> [!note] 为什么要 Provisioner（动态存储卷）
> 手工方式的三个痛点：**PV 需要人工管理**，**必须由系统管理员手动维护各种存储设备**，再**根据开发需求逐个创建 PV**；而且 **PV 的大小也很难精确控制**，容易**出现空间不足或者空间浪费**。
> → 这就是 Kubernetes 里的"**动态存储卷**"概念：**用 StorageClass 绑定一个 Provisioner 对象**，**Provisioner 就是能够自动管理存储、创建 PV 的应用**，**代替了原来系统管理员的手工劳动**。

- **每类存储设备都有相应的 Provisioner**；对 NFS 来说，它是 **"NFS subdir external provisioner"**（GitHub：`https://github.com/kubernetes-sigs/nfs-subdir-external-provisioner`）。
- **NFS Provisioner 也是以 Pod 的形式运行在 Kubernetes 里**；GitHub 的 `deploy` 目录里部署它所需的 YAML **一共有三个：`rbac.yaml`、`class.yaml`、`deployment.yaml`**；**要在集群里真正运行起来还要修改其中两个文件**：

| 文件 | 要改什么 | 原因 / 值 |
|---|---|---|
| **`rbac.yaml`** | 它使用**默认的 `default` 名字空间**，应改成其他名字空间 | **避免与普通应用混在一起**；可用"查找替换"统一改成 **`kube-system`** |
| **`deployment.yaml`** | ①名字空间改成与 rbac 一致（如 `kube-system`）；②**重点修改 `volumes` 和 `env` 里的 IP 地址和共享目录名** | **必须和集群里的 NFS 服务器配置一样**：原文环境 IP 改成 **`192.168.10.208`**、目录名改成 **`/tmp/nfs`** |

```bash
kubectl apply -f rbac.yaml
kubectl apply -f class.yaml
kubectl apply -f deployment.yaml
kubectl get pod -n kube-system          # 用 -n kube-system 才能看到 NFS Provisioner 在运行
```

### 17.5 如何使用 NFS 动态存储卷

> [!note] 核心变化
> **有了 Provisioner，就不再需要手工定义 PV 对象了，只需要在 PVC 里指定 StorageClass 对象，它再关联到 Provisioner。**

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: nfs-client
provisioner: k8s-sigs.io/nfs-subdir-external-provisioner      # 关键字段：用哪个 Provisioner
parameters:
  archiveOnDelete: "false"                                    # 调节 Provisioner 运行的参数（此处=自动回收存储空间）
```

> [!note] 两个关键字段
> - **`provisioner`**：**指定了应该使用哪个 Provisioner**；
> - **`parameters`**：**调节 Provisioner 运行的参数**，**需要参考文档来确定具体值**；示例里 **`archiveOnDelete: "false"` 就是自动回收存储空间**。
>
> 也可以**不使用默认的 StorageClass，而是根据需求任意定制具有不同存储特性的 StorageClass**，例如添加字段 **`onDelete: "retain"`** 暂时保留分配的存储，之后再手动删除。

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: nfs-10m-pvc
spec:
  storageClassName: nfs-client        # 指向上面那个 StorageClass
  accessModes:
  - ReadWriteMany
  resources:
    requests:
      storage: 10Mi                   # 向系统申请 10MB
```

```bash
kubectl apply -f nfs-dyn-pvc.yml
kubectl apply -f nfs-dyn-pod.yml
kubectl get pv                        # 自动出现一个 PV，大小正好是申请的 10MB
```

> [!note] 核心考点：动态供给的完整链路
> 写好 PVC，在 Pod 里用 `volumes` + `volumeMounts` 挂载后，**Kubernetes 就会自动找到 NFS Provisioner，在 NFS 的共享目录上创建出合适的 PV 对象**。
> 原文实测：**虽然没有直接定义 PV 对象，但由于有 NFS Provisioner，它会自动创建一个 PV，大小刚好是 PVC 里申请的 10MB**。
> 此时**去 NFS 服务器查看共享目录，也会发现多出了一个目录，名字与这个自动创建的 PV 一样，但加上了名字空间和 PVC 的前缀**。

### 17.6 小结

1. 在 Kubernetes 集群里，**网络存储系统更适合数据持久化**；**NFS 是最容易使用的一种网络存储系统**，**要事先安装好服务端和客户端**。
2. 可以**编写 PV 手工定义 NFS 静态存储卷**，**要指定 NFS 服务器的 IP 地址和共享目录名**。
3. 使用 **NFS 动态存储卷必须要部署相应的 Provisioner**，**在 YAML 里正确配置 NFS 服务器**。
4. **动态存储卷不需要手工定义 PV，而是要定义 StorageClass，由关联的 Provisioner 自动创建 PV 完成绑定**。

> [!question] 自测
> Q：NFS PV 为什么能用 `ReadWriteMany`？静态卷与动态卷在 YAML 上的差别？Provisioner 部署时要改哪两个文件的什么内容？
> A：NFS 支持多节点同时访问同一共享目录；静态要手写 PV（含 `nfs.server/path`），动态只需写 StorageClass + PVC，由 Provisioner 建 PV；改 `rbac.yaml`（改名字空间为 kube-system）与 `deployment.yaml`（改名字空间 + volumes/env 里的 NFS IP 与共享目录）。

---

## 18 StatefulSet：怎么管理有状态的应用？

> [!abstract] 本章主线
> 理论上**任何应用都是有状态的**，区分在于**状态信息重不重要**。 **StatefulSet** 在 **Deployment** 基础之上被定义出来，**专门用来管理有状态的应用**，并解决三个问题：**启动顺序、依赖关系、网络标识**，再加上第 16/17 章的存储能力完成**数据持久化**。

### 18.1 什么是有状态的应用

| 类型 | 定义 | 例子 | 特征 |
|---|---|---|---|
| **无状态应用** | 状态信息**不是很重要**，**即使不恢复状态也能够正常运行** | **Nginx** 这类 Web 服务器 | 只是处理 HTTP 请求，**本身不生产数据（日志除外）**，**不需要特意保存状态**，**无论以什么状态重启都能很好地对外提供服务** |
| **有状态应用** | 运行状态信息很重要，**因重启而丢失状态是绝对无法接受的** | **Redis、MySQL** 这类数据库 | 数据即状态 |

> [!question] 自测：Deployment + PersistentVolume 不就够了吗？
> 原文回答：**是的，但 Kubernetes 的眼光更加全面和长远** —— 它认为"**状态**"**不仅仅是数据持久化**，在**集群化、分布式**场景里，还有**多实例的依赖关系、启动顺序和网络标识**等问题要解决，**而这恰恰是 Deployment 力所不及的**。
> 因为**只使用 Deployment，多个实例之间是无关的，启动顺序不固定，Pod 的名字、IP 地址、域名也都是完全随机的** —— 这正是"无状态应用"的特点。
>
> → 所以在 Deployment 基础之上定义了新 API 对象 **StatefulSet**。

### 18.2 如何使用 YAML 描述 StatefulSet

```bash
kubectl api-resources        # StatefulSet 简称 sts
```

> [!note] 核心考点：StatefulSet = Deployment 的特例 + `serviceName`
> - **StatefulSet 也可以看作是 Deployment 的一个特例**，它**也不能直接用 `kubectl create` 创建样板文件**，但**对象描述和 Deployment 差不多**，同样**可以把 Deployment 适当修改一下变成 StatefulSet**。
> - YAML 里除了 **`kind` 必须是 `StatefulSet`**，**在 `spec` 里还多出了一个 `serviceName` 字段**，**其余部分和 Deployment 一模一样**（如 `replicas`、`selector`、`template` 等）。

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: redis-sts
spec:
  serviceName: redis-svc        # ← 比 Deployment 多出的关键字段
  replicas: 2
  selector:
    matchLabels:
      app: redis-sts
  template:
    metadata:
      labels:
        app: redis-sts
    spec:
      containers:
      - image: redis:5-alpine
        name: redis
```

### 18.3 如何在 Kubernetes 里使用 StatefulSet

```bash
kubectl apply -f redis-sts.yml
kubectl get sts
kubectl get pod
kubectl exec -it redis-sts-0 -- sh      # 登录 Pod 内部
hostname                                # 得到 Pod 名字 redis-sts-0
echo $HOSTNAME                          # 同上
```

**① 启动顺序（第一个问题）**

- StatefulSet 管理的 Pod **不再是随机名字**，而是**有了顺序编号，从 0 开始**：原文示例为 **`redis-sts-0`、`redis-sts-1`**。
- **Kubernetes 也会按照这个顺序依次创建**（**0 号比 1 号的 AGE 要长一点**）→ 这就解决了"有状态应用"的**第一个问题：启动顺序**。

**② 依赖关系（第二个问题）**

- 有了启动的先后顺序，**应用怎么知道自己的身份，进而确定互相之间的依赖关系？** Kubernetes 的方法是**使用 hostname（每个 Pod 里的主机名）**。
- 在 Pod 里**查看环境变量 `$HOSTNAME`** 或**执行命令 `hostname`**，**都可以得到这个 Pod 的名字（如 `redis-sts-0`）**。**有了这个唯一的名字，应用就可以自行决定依赖关系** —— 例如在 Redis 例子里，**让先启动的 0 号 Pod 是主实例，后启动的 1 号 Pod 是从实例**。

**③ 网络标识（第三个问题）—— 需要 Service**

> [!warning] 易错点：不能 `kubectl expose`
> **不能用命令 `kubectl expose` 直接为 StatefulSet 生成 Service，只能手动编写 YAML**。
> 两条硬性要求：**`metadata.name` 必须和 StatefulSet 里的 `serviceName` 相同**；**`selector` 里的标签也必须和 StatefulSet 里的一致**。

```yaml
apiVersion: v1
kind: Service
metadata:
  name: redis-svc                # 必须与 StatefulSet 的 serviceName 一致
spec:
  clusterIP: None                # ← 可选优化：不分配 IP（见下）
  selector:
    app: redis-sts               # 必须与 StatefulSet 的一致
  ports:
  - port: 6379
    targetPort: 6379
    protocol: TCP
```

> [!note] 核心考点：StatefulSet 专属 Pod 域名
> 一般情况下 Service 有它自己的域名（**`对象名.名字空间`**），每个 Pod 也有域名（**`IP地址.名字空间`**），但因 **IP 地址不稳定，Pod 的域名并不实用**，一般使用稳定的 Service 域名。
> **但当把 Service 应用于 StatefulSet 时情况不一样了**：Service 发现这些 Pod **不是一般应用，而是有状态应用，需要有稳定的网络标识**，于是**为 Pod 再多创建出一个新的域名**：
> - **完全形式：`Pod 名.服务名.名字空间.svc.cluster.local`**
> - **简写：`Pod 名.服务名`**
>
> 于是 StatefulSet 里的两个 Pod **都有了各自的域名（稳定的网络标识）**：**外部客户端只要知道 StatefulSet 对象，就可以用固定的编号去访问某个具体的实例** —— **虽然 Pod 的 IP 地址可能会变，但这个有编号的域名由 Service 对象维护，是稳定的**。

> [!tip] 建议实践建议（原文优化）
> **Service 原本的目的是负载均衡**，应该由它在 Pod 前面转发流量；**但对 StatefulSet 来说这项功能反而不必要**（Pod 已有稳定域名，外界访问就不应再过 Service 这一层）。所以 **从安全和节约系统资源的角度考虑，可以在 Service 里添加字段 `clusterIP: None`，告诉 Kubernetes 不必再为这个对象分配 IP 地址** —— 这就是 **Headless Service**。

> [!info] 建议复习原书图表：StatefulSet + Service 的稳定域名结构图
> 核心结论：**StatefulSet 提供"编号"（启动顺序/身份），Service 提供"编号域名的 DNS 解析"（网络标识）**，二者联合解决了有状态应用的三个问题。

### 18.4 如何实现 StatefulSet 的数据持久化

- 现在 StatefulSet 已有**固定名字、启动顺序、网络标识**，"**只要再给它加上数据持久化功能，就可以实现对有状态应用的管理**"。很容易想到：定义 StorageClass → 编写 PVC → 给 Pod 挂载 Volume。

> [!note] 核心考点：`volumeClaimTemplates`
> 为了**强调持久化存储与 StatefulSet 的一对一绑定关系**，Kubernetes **为 StatefulSet 专门定义了字段 `volumeClaimTemplates`，直接把 PVC 定义嵌入 StatefulSet 的 YAML**。
> 作用：**保证创建 StatefulSet 的同时，就会为每个 Pod 自动创建 PVC**，**让 StatefulSet 的可用性更高**。

```yaml
kind: StatefulSet
metadata:
  name: redis-pv-sts                  # 名字表明它使用了 PV 存储
spec:
  serviceName: redis-pv-svc
  volumeClaimTemplates:               # ← 直接内嵌 PVC 定义
  - metadata:
      name: redis-100m-pvc
    spec:
      storageClassName: nfs-client
      accessModes:
      - ReadWriteMany
      resources:
        requests:
          storage: 100Mi              # 申请 100MB 的 NFS 存储
  template:
    spec:
      containers:
      - image: redis:5-alpine
        name: redis
        volumeMounts:
        - mountPath: /data            # Redis 的数据目录
          name: redis-100m-pvc
```

```bash
kubectl get pvc                       # 查看 StatefulSet 关联的存储卷状态
kubectl exec -it redis-pv-sts-0 -- redis-cli      # 进 Redis 客户端写数据
# set a 111 ; set b 222
kubectl delete pod redis-pv-sts-0     # 模拟意外事故删除 Pod
kubectl exec -it redis-pv-sts-0 -- redis-cli      # 新 Pod 起来后再查数据
```

> [!note] 核心考点：为什么数据能恢复
> 1. **两个 PVC 的命名不是随机的，是有规律的**：**用 PVC 名字加上 StatefulSet 的名字组合而成** → **即使 Pod 被销毁，因为它的名字不变，还能找到这个 PVC，再次绑定使用之前存储的数据**。
> 2. StatefulSet 和 Deployment 一样会监控 Pod 实例，**发现 Pod 数量少了就会很快创建新 Pod，并且名字、网络标识也都和之前的 Pod 一模一样**。
> 3. **因为把 NFS 网络存储挂载到了 Pod 的 `/data` 目录，Redis 会定期把数据落盘保存**，所以**新创建的 Pod 再次挂载目录时会从备份文件里恢复数据，内存里的数据就恢复原状**。

> [!info] 建议复习原书图表：StatefulSet + volumeClaimTemplates + NFS 的数据流关系图
> 核心结论：**PVC 命名 = `PVC模板名-Sts名-序号`，与 Pod 编号一一对应**，因此"Pod 身份稳定 → PVC 绑定稳定 → 数据可恢复"三者串起来才成立。

### 18.5 小结

1. **StatefulSet 的 YAML 描述和 Deployment 几乎完全相同，只是多了一个关键字段 `serviceName`**。
2. 要为 StatefulSet 里的 Pod 生成稳定的域名，**需要定义 Service 对象，它的名字必须和 StatefulSet 里的 `serviceName` 一致**。
3. **访问 StatefulSet 应该使用每个 Pod 的单独域名，形式是 `Pod 名.服务名`**，**不应该使用 Service 的负载均衡功能**。
4. 在 StatefulSet 里**可以用字段 `volumeClaimTemplates` 直接定义 PVC**，让 Pod 实现数据持久化存储。

> [!question] 自测
> Q：StatefulSet 比 Deployment 多哪个字段？它解决有状态应用的哪三个问题？为什么建议给它的 Service 加 `clusterIP: None`？
> A：多 **`spec.serviceName`**；解决**启动顺序、依赖关系、网络标识**；因为 Pod 已有稳定域名、不需要 Service 做负载均衡，**不分配 IP 更省资源**。

---

## 19 滚动更新：如何做到平滑的应用升级降级？

> [!abstract] 本章主线
> `kubectl scale` 调整 Pod 数量实现"**应用伸缩**"（**StatefulSet 是 Deployment 的特例，所以也能用 scale**）；而**用户无感知的应用升级和降级**则用 **`kubectl rollout`**。本章回答四件事：**版本怎么定义 → 更新怎么实现 → 更新怎么管理（暂停/回退）→ 怎么加更新描述**。

### 19.1 Kubernetes 如何定义应用版本

> [!note] 核心考点：三个连锁判断
> 1. 在 Kubernetes 里**版本更新使用的不是 API 对象**，而是**两个命令：`kubectl apply` 和 `kubectl rollout`**（当然它们也要搭配所需要的 Deployment、DaemonSet 等 YAML 文件）。
> 2. 应用都以 Pod 形式运行，Pod 又被 Deployment 等对象管理 → **应用的"版本更新"实际上更新的是整个 Pod** → Pod 由 YAML 描述文件决定，**更准确地说，是 Deployment 等对象里的字段 `template`** → 所以**应用的版本变化就是 `template` 里 Pod 的变化**，**哪怕 template 里只变动了一个字段，也会形成一个新的版本**。
> 3. **`template` 内容太多了，拿这么长的字符串当"版本号"不太现实** → Kubernetes 使用"**摘要**"功能，**用摘要算法计算 template 的 Hash 值作为"版本号"**。

```bash
kubectl apply -f ngx-v1.yml
kubectl get pod
# Pod 名字里那串随机数 "6796…" 就是 Pod 模板的 Hash 值，也就是 Pod 的"版本号"
```

> [!warning] 易错点
> 版本号 ≠ 镜像 tag。**改 `replicas`、改环境变量、改挂载卷都会改变 template 的 Hash**，同样算一次"版本变化"并触发滚动更新。

### 19.2 Kubernetes 如何实现应用更新

**原文实验流程**

| 步骤 | 操作 |
|---|---|
| ① | 先**修改 ConfigMap**，让它**输出 Nginx 的版本号**，方便用 curl 查看版本 |
| ② | 修改 Pod 镜像，**明确指定版本号 `1.21-alpine`**，**实例数设为 4 个**，命名为 `ngx-v1.yml`，`kubectl apply` 部署 |
| ③ | 为它创建 Service 对象，再用 **`kubectl port-forward`** 转发请求查看状态 → **curl 输出显示版本 `1.21.6`** |
| ④ | 编写新版本 `ngx-v2.yml`，**镜像升级到 `nginx:1.22-alpine`，其他都不变** |
| ⑤ | 为能观察更新过程，还要添加字段 **`minReadySeconds`**，**让 Kubernetes 在更新过程中等待一点时间，确认 Pod 没问题才继续其余 Pod 的创建工作** |
| ⑥ | `kubectl apply` 更新（**因为改动了镜像名，Pod 模板变了，会触发"版本更新"**），再用新命令 **`kubectl rollout status`** 查看更新状态 |

```bash
kubectl apply -f ngx-v2.yml
kubectl rollout status deploy ngx-dep     # 观察滚动更新状态
kubectl get pod                           # Pod 全部替换为新版本 "d575…"
curl ...                                  # 输出信息变成 "1.22.0"
kubectl describe deploy ngx-dep           # 更清楚地看到 Pod 的变化情况
```

> [!note] 核心考点：什么是滚动更新（rolling update）
> 从 `kubectl rollout status` 的输出可见：**Kubernetes 不是把旧 Pod 全部销毁再一次性创建新 Pod**，而是**在逐个地创建新 Pod，同时也在销毁旧 Pod**，**保证系统里始终有足够数量的 Pod 在运行，不会有"空窗期"中断服务**。
> **新 Pod 数量增加的过程有点像"滚雪球"，从零开始越滚越大**，所以叫"**滚动更新（rolling update）**"。

> [!note] 本质一句话
> "滚动更新"就是**由 Deployment 控制的两个同步进行的"应用伸缩"操作**：**老版本缩容到 0，同时新版本扩容到指定值**，是一个"**此消彼长**"的过程。

> [!warning] 易错点：`minReadySeconds` 不影响版本
> **`minReadySeconds` 这个字段不属于 Pod 模板，所以它不会影响 Pod 版本** —— 它只调节更新节奏（等待确认时间），不参与 Hash 计算。

### 19.3 Kubernetes 如何管理应用更新

> [!note] 核心考点：`kubectl rollout` 子命令族
> | 命令 | 作用 |
> |---|---|
> | `kubectl rollout status` | 查看应用更新的状态 |
> | `kubectl rollout pause` | **随时暂停更新**（可检查、修改 Pod 或测试验证） |
> | `kubectl rollout resume` | 确认没问题后**继续更新** |
> | `kubectl rollout history` | **查看更新历史**（输出一个版本列表） |
> | `kubectl rollout history --revision=N` | 查看**每个版本的详细信息**（**标签、镜像名、环境变量、存储卷等**） |
> | `kubectl rollout undo` | **回退到上一个版本** |
> | `kubectl rollout undo --to-revision=N` | **回退到任意一个历史版本** |

- 原文版本历史说明：**创建 Nginx Deployment 是一个版本，更新又是一个版本，所以会有两条历史记录**，更新历史的使用方式**和 Git 等版本控制软件非常相似**。

> [!warning] 易错点：pause / resume 的适用范围
> **`kubectl rollout pause` 与 `resume` 只支持 Deployment，不能用在 DaemonSet、StatefulSet 上**（原文注明：**最新的 1.24 支持了 StatefulSet 的滚动更新**）。

> [!note] 回退的本质
> **`kubectl rollout undo` 的操作过程其实和 `kubectl apply` 是一样的，执行的仍然是"滚动更新"**，只不过**使用的是旧版本 Pod 模板**：**把新版本 Pod 数量收缩到 0，同时把老版本 Pod 扩展到指定值**。

### 19.4 Kubernetes 如何添加更新描述

- 现象：`kubectl rollout history` 的版本列表有点太简单，**只有版本更新序号**，另一列 **CHANGE-CAUSE 总是显示 `<none>`**。
- 解法：**在 Deployment 的 `metadata` 里加上一个新字段 `annotations`**。

> [!note] 核心考点：`annotations` vs `labels`
> | 维度 | `annotations`（注解/注释） | `labels`（标签） |
> |---|---|---|
> | 形式 | **和 labels 一样，都是 Key-Value；都是给 API 对象附加额外信息** | 同左 |
> | **用途** | **给 Kubernetes 内部的各种对象使用**，有点像"**扩展属性**" | **主要面对 Kubernetes 外部的用户**，用来**筛选、过滤对象** |
> | 比喻 | **包装盒里的"产品说明书"** | **包装盒外的"标签贴纸"** |
>
> 优势：**借助 annotations，Kubernetes 既不破坏对象的结构，也不用新增字段，就能给 API 对象添加任意的附加信息**；**annotations 里的值可以任意写，Kubernetes 会自动忽略不理解的 Key-Value**。
> **但编写更新说明需要使用特定的 key：`kubernetes.io/change-cause`**。

```yaml
metadata:
  name: ngx-dep
  annotations:
    kubernetes.io/change-cause: "v1 -> nginx:1.21-alpine"     # 每次更新都要改这里
```

- 依次用 `kubectl apply` 创建并更新对象之后，再用 **`kubectl rollout history`** 看更新历史，就能看到 CHANGE-CAUSE 的内容。

### 19.5 小结

1. 在 Kubernetes 里**应用的版本不仅仅是容器镜像，而是整个 Pod 模板**；为了便于处理**使用了摘要算法，计算模板的 Hash 值作为版本号**。
2. Kubernetes 更新应用采用**滚动更新**策略：**减少旧版本 Pod 的同时增加新版本 Pod，保证更新过程中服务始终可用**。
3. **管理应用更新使用的命令是 `kubectl rollout`，子命令有 `status`、`history`、`undo` 等**。
4. Kubernetes 会**记录应用的更新历史**，可以用 **`history --revision`** 查看每个版本详细信息，也可以在每次更新时添加注解 **`kubernetes.io/change-cause`**。

> [!question] 自测
> Q：为什么改环境变量也会触发版本更新？滚动更新为什么不中断服务？`undo` 的实现原理？
> A：因为**版本号 = Pod 模板(template) 的 Hash**，任何字段变化都改变 Hash；新旧 Pod **此消彼长**始终维持可用副本；`undo` 本质仍是一次滚动更新，只是用旧模板把新版本缩到 0、旧版本扩到目标值。

---

## 20 应用保障：如何让 Pod 运行得更健康？

> [!abstract] 本章主线
> 第 1 章讲过创建容器的三大隔离技术：**namespace（独立进程空间）、chroot（独立文件系统）**，但**唯独没看到 cgroup 的具体应用** —— 本章两大块就是补上它：
> ① **资源配额**（靠 cgroup 限制 CPU/内存）→ ② **容器状态探针**（在资源之外进一步探测应用内部健康）。

### 20.1 容器资源配额

- **为什么需要**：cgroup 的作用是**管控 CPU、内存，保证容器不会无节制地占用基础资源，进而影响系统里的其他应用**。
- Kubernetes 的做法：**容器需要先提出一个"书面申请"，Kubernetes 再依据这个"申请"决定资源是否分配和如何分配**。落到 YAML 上：**在 Pod 容器的描述部分添加一个新字段 `resources`**，**它就相当于申请资源的 Claim**。

> [!note] 核心考点：`containers.resources` 的两个字段
> | 字段 | 含义 | 行为 |
> |---|---|---|
> | **`requests`** | **容器要申请的资源** | **要求 Kubernetes 在创建 Pod 的时候必须分配这里列出的资源，否则容器就无法运行** |
> | **`limits`** | **容器使用资源的上限** | **不能超过设定值，否则就有可能被强制停止运行** |

**单位写法（必考）**

| 资源 | 写法 | 说明 |
|---|---|---|
| **内存** | **和磁盘容量一样**，用 **`Ki`、`Mi`、`Gi`** 表示 KB/MB/GB，如 **`512Ki`、`100Mi`、`0.5Gi`** | 1024 进制 |
| **CPU** | 可 **1 个、2 个**地完整使用，也可以小数 **`0.1`、`0.2`** 部分使用 | **效仿 UNIX"时间片"的用法，意思是进程最多可以占用多少 CPU 时间** |
| **CPU 最小单位** | **`0.001`**，为方便表示用了特别单位 **`m`**（milli"毫"），如 **`500m` = 0.5** | CPU 时间不能无限分割 |

- 调度侧的作用：**Kubernetes 会根据每个 Pod 声明的需求，像搭积木或玩俄罗斯方块一样，把节点尽量"塞满"，充分利用每个节点的资源，让集群的效益最大化**。

> [!warning] 易错点 1：不写 `resources` 会怎样？
> 意味着 **Pod 对运行的资源要求"既没有下限，也没有上限"** —— **Kubernetes 不用管 CPU 和内存是否足够，可以把 Pod 调度到任意节点上，而且后续运行时也可以无限制地使用 CPU 和内存**。
> 原文明确：**课程实验环境这样做当然没问题，但生产环境就很危险** —— **Pod 可能因为资源不足而运行缓慢，或占用太多资源影响其他应用**，所以**应当合理评估 Pod 的资源使用情况，尽量为 Pod 加上限制**。

> [!warning] 易错点 2：申请过量会被"虚假创建"
> 原文实验：**先删除 `resources.limits`，把 `resources.requests.cpu` 改成极端值 `10`（要求 10 个 CPU）**；`kubectl apply` 后 —— **虽然集群里只有 3 个 CPU，但 Pod 也能创建成功**（对象能建，因为 YAML 合法）；**但 `kubectl get pod` 会发现它处于 `Pending` 状态，实际上并没有真正被调度运行**。
> 用 **`kubectl describe`** 看具体原因：**当前集群里的所有节点都无法运行这个 Pod，因为它要求的 CPU 实在是太多了**。

```yaml
resources:
  requests:
    cpu: 100m
    memory: 100Mi
  limits:
    cpu: 500m
    memory: 500Mi
```

### 20.2 什么是容器状态探针

- 只用 `resources` 只能得到**初步保障**：Kubernetes 会监控 Pod 的资源使用情况，让它**既不"饿死"也不"撑死"**。
- 但这是**最初级的运行保障**：**一个程序即使正常启动了，也可能因为某些原因无法对外提供服务**。最常见的情况是运行时发生"**死锁**"或"**死循环**"故障 —— **这时从外部看进程一切正常，但内部已经一团糟**。
- 所以希望 Kubernetes 这个"**保姆**"能**更细致地监控 Pod 状态**，除了**保证崩溃重启**，还必须**能够探查 Pod 的内部运行状态，定时给应用做"体检"**，让应用时刻保持"健康"、满负荷稳定工作。

> [!note] 核心考点：三种探针（对应容器的不同状态）
> | 探针 | 中文 | 作用 | 适用 |
> |---|---|---|---|
> | **`Startup`** | **启动探针** | 检查**应用是否已经启动成功** | 适合**有大量初始化工作要做、启动很慢**的应用 |
> | **`Liveness`** | **存活探针** | 检查**应用是否正常运行**，**是否存在死锁、死循环** | 通用 |
> | **`Readiness`** | **就绪探针** | 检查**应用是否可以接收流量**，**是否能够对外提供服务** | 通用 |
>
> **状态流转**：应用程序先**启动**，加载完配置文件等基本初始化数据就进入 **Startup** 状态；之后如果没什么异常就是 **Liveness（存活）** 状态，**但可能还有一些准备工作没完成，还不一定能对外提供服务**；**只有到最后的 Readiness 状态，才是一个容器最健康可用的状态**。

> [!note] 核心考点：探针失败各自的后果
> - **Startup 探针失败** → Kubernetes 认为**容器没有正常启动**，会**尝试反复重启**；**当然它后面的 Liveness 探针和 Readiness 探针也不会启动**。
> - **Liveness 探针失败** → Kubernetes 认为**容器发生了异常**，**也会重启容器**。
> - **Readiness 探针失败** → Kubernetes 认为**容器虽然在运行，但内部有错误，不能正常提供服务**，就会**把容器从 Service 对象的负载均衡集合中排除，不会给它分配流量**（注意：**不会重启！**）。

> [!warning] 易错点
> Readiness 失败的处理**不是重启**，而是**摘流量**（从 Service Endpoints 移除）—— 这点最容易和 Liveness 混淆。

> [!info] 建议复习原书图表：三种探针与容器生命周期状态图
> 核心结论：**容器必须先"活着"再"可用"**；Startup 是 Liveness/Readiness 的前置门闩，Readiness 决定流量是否进来，三者分层各司其职。

### 20.3 如何使用容器状态探针

- YAML 里三种探针对应的字段：**`startupProbe`、`livenessProbe`、`readinessProbe`**，**它们的配置方式都是一样的**。

> [!note] 核心考点：四个通用配置字段（含默认值）
> | 字段 | 含义 | 默认值 |
> |---|---|---|
> | **`periodSeconds`** | **执行探测动作的时间间隔** | **10 秒探测一次** |
> | **`timeoutSeconds`** | **探测动作的超时时间**，超时即认为探测失败 | **1 秒** |
> | **`successThreshold`** | **连续几次探测成功才认为是正常** | **对 `startupProbe` 和 `livenessProbe` 来说只能是 1** |
> | **`failureThreshold`** | **连续探测失败几次才认为是真正发生了异常** | **3 次** |

> [!note] 核心考点：三种探测方式
> | 方式 | 字段 | 说明 |
> |---|---|---|
> | **Shell** | **`exec`** | **执行一个 Linux 命令**，如 `ps`、`cat` 等，**和 container 的 `command` 字段很类似** |
> | **TCP Socket** | **`tcpSocket`** | **使用 TCP 协议尝试连接容器的指定端口** |
> | **HTTP GET** | **`httpGet`** | **连接端口并发送 HTTP GET 请求** |

**原文 Nginx 示例**

1. 先用 **ConfigMap 编写一个 Nginx 配置文件**：**启用 80 端口**，用 **location 指令定义 HTTP 路径 `/ready`** 作为对外暴露的"**检查口**"，**用来检测就绪状态，返回简单的 200 状态码和一个字符串表示工作正常**。
2. Pod 里三种探针的定义：

```yaml
spec:
  containers:
  - image: nginx:alpine
    name: ngx
    startupProbe:                       # Shell 方式
      periodSeconds: 1                  # 每秒探测一次
      exec:
        command: ["cat", "/var/run/nginx.pid"]     # 检查 Nginx 写在磁盘上的进程号文件
    livenessProbe:                      # TCP Socket 方式
      periodSeconds: 10                 # 每 10 秒探测一次
      tcpSocket:
        port: 80                        # 尝试连接 Nginx 的 80 端口
    readinessProbe:                     # HTTP GET 方式
      periodSeconds: 5                  # 每 5 秒发一次请求
      httpGet:
        path: /ready
        port: 80
```

3. 用 `kubectl apply` 创建 Pod 后查看状态；因为这个 Nginx 应用非常简单，**启动后探针检查都会是正常的**；**用 `kubectl logs` 查看 Nginx 的访问日志，里面会记录 HTTP GET 探针的执行情况** → 可以看到 **Kubernetes 以大约 5 秒一次的频率向 URI `/ready` 发送 HTTP 请求，不断检查容器是否就绪**。

> [!warning] 故障注入后的现象（原文实测，务必记住）
> 修改探针让它们故意失败（**把命令改成检查错误的文件、错误的端口号**）并重建 Pod：
> - **StartupProbe 探测失败时**：**Kubernetes 会不停重启容器**，现象是 **`RESTARTS` 次数不停增加**，而 **livenessProbe 和 readinessProbe 没有执行**，**Pod 虽然是 `Running` 状态，也永远不会 `READY`**；
> - **LivenessProbe 失败时**：**因为 `failureThreshold` 默认 3 次，Kubernetes 会连续执行三次 TCP Socket 探测，每次间隔 10 秒 —— 也就是 30 秒之后都失败才重启容器**。

> [!question] 自测
> Q：StartupProbe 一直失败时，Pod 的 READY 和 RESTARTS 表现是什么？Readiness 失败会重启容器吗？
> A：**RESTARTS 不停增加、Running 但永不 READY**，且后两个探针不执行；Readiness 失败**不重启**，只是被移出 Service 的负载均衡集合。

### 20.4 小结

1. **资源配额使用的是 cgroup 技术**，可以**限制容器使用的 CPU 和内存数量**，让 **Pod 合理利用系统资源，也能够让 Kubernetes 更容易调度 Pod**。
2. Kubernetes 定义了 **Startup、Liveness、Readiness 三种健康探针**，它们分别探测应用的**启动、存活和就绪**状态。
3. **探测状态可以使用 Shell、TCP Socket、HTTP GET 三种方式**，还可以**调整探测的频率和超时时间**等参数。

> [!tip] 全章收尾
> 本书的终点落在"**应用保障**"上：从 `resources`（外部资源边界，靠 cgroup）到 Probes（内部健康探查，靠探针），**一个管"给多少"，一个管"活的怎么样"** —— 这正好闭环呼应第 1 章的容器三件套。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 容器隔离靠哪三项 Linux 内核技术？各自的比喻（板房/天花板/地砖）分别是什么？**目标是安全还是配额？**
> 2. 为什么说"容器运行在 Docker 上"是错的？容器相比 VM 少的是哪一层？同样资源约跑 3 个还是 6 个应用？
> 3. 镜像命名里 `latest` 的作用？IMAGE ID 与前三位"短路"是什么意思？`docker rmi` 不带标签会删掉哪个？
> 4. `docker run` 的 `-it`/`-d`/`--rm`/`-v`/`-p` 各自作用？`-it` 启动后为什么必须另开终端？
> 5. 为什么镜像必须分层（Layer）？`nginx:alpine` 有几个 Layer？`docker pull` 输出里的"奇怪信息"是什么？
> 6. Dockerfile 里 `ARG` 与 `ENV` 的可见性差异？为什么每条指令一个 Layer 就要求尽量合并？
> 7. `docker build -f Dockerfile .` 末尾那个 `.` 是什么？为什么要 `.dockerignore`？`-t` 干什么用？
> 8. Docker Hub 上四类镜像的可信度排序？同一应用的非官方镜像怎么命名？Ubuntu 20.04 / Debian 11 的代号？
> 9. 离线环境怎么把镜像送到内网机器？（`save`/`load` 的 `-o`/`-i` 分别是什么意思）
> 10. 三种网络模式（null/host/bridge）的取舍？bridge 默认网段与 docker0 上的 IP 分配（172.17.0.1 是谁）？`-p` 依赖哪种模式？
> 11. minikube 与 kind 的差异？minikube 体积/版本兼容范围？集群节点类型和默认 IP？`kubectl` 为什么要配置 alias？
> 12. Master 的 4 个组件与 Node 的 3 个组件分别是什么？谁能直连 etcd？Node 上谁能连 apiserver？哪个组件不能容器化，为什么？
> 13. 组件与插件的区别？DNS 插件为什么是必备的？
> 14. 声明式 vs 命令式的根本区别？YAML 相比 JSON 的 6 条语法特点（含 `-`/`:` 后的空格、`---`）？
> 15. API 对象的 header 三件套是什么？`spec` 代表什么状态？`kubectl get pod --v=9` 揭示了什么（端口、URL）？
> 16. 写 YAML 的三个提效技巧（api-resources / explain / dry-run=client + -o yaml）分别解决什么问题？
> 17. 为什么要有 Pod？`containers` 里必填哪两个字段？`CrashLoopBackOff` 的成因？`kubectl exec` 的 `--` 有什么用？
> 18. Job 的 `apiVersion` 是什么？`spec.template` 为何是"无头 Pod"？`restartPolicy` 的 OnFailure / Never 差别？四个 Job 级控制字段及其位置（**在 spec 下还是 template 下**）？
> 19. CronJob 的三层 spec 分别对应什么？关键字段有哪些（jobTemplate / schedule）？
> 20. ConfigMap/Secret 为什么**没有** `spec` 而用 `data`？Secret 的"保密"是真加密吗？`echo | base64` 为什么必须 `-n`？
> 21. 配置注入 Pod 的两种方式与各自适用场景？`valueFrom` 里的"name"指的是什么？`spec.volumes` 与 `containers` 是什么层级关系？
> 22. Deployment 为什么必须把 label 写两次？它与 Pod 是强绑定还是弱引用？Pod 名字里的随机数（其实是 Hash）从哪来？
> 23. `kubectl scale` 为什么是临时措施？Deployment 自愈的过程是怎样的？
> 24. DaemonSet 与 Deployment 的关键差异（有无 replicas）？Master 默认 taint 名与效果？去污点与加 tolerations 两种方法的副作用差异？静态 Pod 存在哪个目录、由谁管理？
> 25. Service 为什么 ping 不通？它的三种负载均衡实现是什么？`kubectl expose` 的 `--port` / `--target-port` 分别指什么？
> 26. Service 域名完全形式怎么写？Pod 域名里 IP 的 `.` 要怎么处理？
> 27. Service 的四种 type？NodePort 的端口范围与三个缺点是什么？
> 28. 为什么需要 Ingress（四层的两个局限）？Ingress / Ingress Controller / IngressClass 三者的职责分别是什么？为什么测试必须用域名？
> 29. PV / PVC / StorageClass 三者角色？`accessModes` 三种模式限制的是节点还是 Pod？容量单位为什么必须写 Mi/Gi？
> 30. PVC 申请 5MB 而 PV 是 10MB 会怎样？申请 100MB 却没有大 PV 会怎样？HostPath 的根本缺陷是什么？
> 31. NFS 静态卷与动态卷的差别？动态卷靠谁自动创建 PV？NFS Provisioner 部署要改哪两个文件的什么内容？
> 32. StatefulSet 比 Deployment 多哪个字段？它解决有状态应用的哪三个问题？为什么建议 Service 加 `clusterIP: None`？
> 33. StatefulSet 里 PVC 模板字段叫什么？它的命名规律是什么？为什么 Pod 重建后数据能恢复？
> 34. Kubernetes 里"应用版本"如何定义？`minReadySeconds` 会不会影响版本号？滚动更新的本质是什么？
> 35. `kubectl rollout` 的 status / pause / resume / history / undo 各自作用？pause/resume 能用在 StatefulSet 上吗（版本限制）？
> 36. 怎么用 annotations 写更新说明（特定 key 是什么）？annotations 与 labels 的比喻分别是什么？
> 37. `resources.requests` 与 `limits` 的语义？CPU 最小单位 0.001 用什么表示？`500m` 等于多少 CPU？
> 38. 不写 `resources` 在生产环境的风险？`requests.cpu: 10` 而集群只有 3 核时，Pod 能创建成功吗？状态是什么？
> 39. 三种探针各自的失败后果（尤其是 Readiness 是否重启）？`failureThreshold`、`periodSeconds`、`timeoutSeconds` 的默认值？
> 40. 三种探测方式（exec / tcpSocket / httpGet）在 YAML 里怎么写？四种探针怎么组合成"慢启动 + 存活 + 就绪"的完整方案？

---

## 相关笔记

- **Pod**
- **Deployment**
- **StatefulSet**
- **DaemonSet**
- **Service**
- **Ingress**
- **IngressClass**
- **Job**
- **CronJob**
- **ConfigMap**
- **Secret**
- **PersistentVolume**
- **PVC**
- **StorageClass**
- **kube-apiserver**
- [[etcd]]
- **kube-scheduler**
- **kube-controller-manager**
- **kubelet**
- **kube-proxy**
- **container-runtime**
- **CRI**
- **CSI**
- **CNI**
- **namespace**
- **cgroup**
- **chroot**
- **YAML**
- **API 对象**
- **容器编排**
- **minikube**
- **Dockerfile**
- **Docker Hub**
- **NFS**
- **滚动更新**

---
