---
title: "Docker 容器与容器云"
source: "Docker容器与容器云"
author: ""
tags:
  - 架构
  - 容器
  - Docker
  - Kubernetes
  - 复习笔记
date: 2026-09-22
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 72801
---

# Docker 容器与容器云

> [!abstract] 全局主线
> 前半部分（第 1~4 章）讲透 **Docker 单机**：底层原理（`[[Namespace]]` 隔离、`[[Cgroups]]` 资源限制、**UnionFS** 镜像分层、`[[libnetwork]]` 网络）与高级实践（容器化思维、跨主机网络、**Dockerfile**、监控）；后半部分（第 5~6 章）上升到 **容器云/编排** 层面：第 5 章给出自建容器云的分层视角与 `etcd + confd + HAProxy` 的服务发现/配置热更新范式，第 6 章给出 **Compose + **Machine**（+ **Swarm**）** 的轻量编排与部署方案。
> 复习关键：先理解"**容器为什么能隔离**"（内核机制），再理解"**镜像为什么能分层共享**"（UnionFS + 内容寻址），最后理解"**容器云为什么需要编排与服务发现**"（分布式调度）。

> [!warning] 语料规模说明（如实标注）
> 6 个章节语料的实际字符量差异极大：第 3 章约 4.2 万字、第 4 章约 2.1 万字、第 6 章约 4.6 千字，而**第 1、2、5 章各自的可用语料仅 1~2 千字**，明显是抽取截断或只保留了少量片段。因此本笔记第 1/2/5 章的深度受限于语料本身，**不以其他材料脑补**；语料未提供的细节均标注"原文此处未展开"。

## 目录概览

- [[#第1章 从容器与容器云]] —— 容器带来的 8 点收益、容器云的定义与 IaaS/PaaS 定位
- [[#第2章 Docker 基础]] —— 安装前置条件、CLI 与 daemon 通信模型、生命周期/仓库/镜像管理命令
- [[#第3章 Docker 核心原理解读]] —— **namespace** / **cgroups** / **联合文件系统** / **容器网络** / client 与 daemon / **libcontainer** 与 runC（**全书心脏**）
- [[#第4章 Docker 高级实践技巧]] —— 容器化思维、日志方案、跨主机网络（pipework/桥接/直接路由）、Dockerfile 全解与最佳实践、监控、[[etcd]]
- [[#第5章 构建自己的容器云]] —— IaaS/PaaS/SaaS 与 IaaS+ 层次、Docker 带来的云平台新思路、Node.js+Redis+ELK+HAProxy+etcd+confd 示例栈
- [[#第6章 专注编排与部署：三剑客与 Fleet]] —— 编排与部署的定义、Compose 原理与两个坑、Machine 跨平台宿主管理（Swarm / Fleet 语料未展开）

---

### 第1章 从容器与容器云

> [!abstract] 本章主线
> 回答两个"是什么"：容器相对传统虚拟化（**虚拟机**/**Hypervisor**）解决了什么痛点，以及"容器云"相对单机容器多做了什么（资源调度 + 编排）。

> [!warning] 语料缺失提示
> 第 1 章语料**只保留了 1.2 与 1.3 两节**，1.1（通常是"容器技术的历史 / 从 LXC 到 Docker"）在语料中不存在，本笔记不臆造其内容。

#### 1.2 容器，新的革命

容器技术相对传统虚拟机带来 8 点核心价值：

| # | 收益 | 关键机制 / 论据 |
|---|---|---|
| ① | 持续部署与测试 | 消除线上线下环境差异，镜像封装完整环境与依赖，迁移即用，简化 CI/CD |
| ② | 跨云平台支持 | 适配 AWS / GCP / Azure / OpenStack，以及 Chef / Puppet / Ansible；摆脱云厂商锁定，支持混合部署 |
| ③ | 环境标准化与版本控制 | 用 Git 对**整个运行环境镜像**做版本控制，故障快速回滚；压缩/备份/启动比 VMs 镜像快得多 |
| ④ | 高资源利用率与隔离 | 无 Hypervisor 额外开销，与底层共享 OS，性能优、负载低；靠 `[[Cgroups]]` 精确分配 CPU/内存，应用互不干扰 |
| ⑤ | 容器跨平台性与镜像 | Linux 容器早在 Linux 2.6 内核已存在，但缺跨平台能力；Docker 设定标准化配置，打包成镜像实现"构建一次，到处运行" |
| ⑦ | 易于理解且易用 | 概念直观，学习成本低 |
| ⑧ | 应用镜像仓库 | Docker 官方仓库（类 GitHub 形态）已累积成千上万镜像 |

> [!warning] 原文笔误
> 第 1.2 节中 **⑥与 ⑤ 内容完全重复**（两处都写"容器跨平台性与镜像 / Linux 2.6 内核…构建一次到处运行"）。原文编号 ⑥ 应为独立条目却照抄了 ⑤，属明显复制粘贴错误。此处保留编号但标注，复习时以"跨平台镜像"已归入 ⑤ 为准，⑥ 缺失独立内容。

#### 1.3 进化：从容器到容器云

- **容器云定义**：以**容器**为资源分割和调度的基本单位，封装整个软件运行时环境，为开发者与运维提供构建、发布、运行分布式应用的平台。
- **定位光谱**（取决于能力边界）：

| 容器云专注的能力 | 接近的传统形态 |
|---|---|
| 资源共享与隔离、容器编排与部署 | 传统 **IaaS** |
| 渗透应用支撑与运行时环境 | 传统 **PaaS** |

> [!note] 关键结论
> 容器解决"**单机**跑得隔离、跑得一致"；容器云解决"**集群**上把容器调度、编排、运维好"。二者是 scale-up（单实例）到 scale-out（分布式）的递进关系。

---

### 第2章 Docker 基础

> [!abstract] 本章主线
> 从安装前置条件 → Docker C/S 通信模型（CLI+daemon）→ 镜像/容器/仓库三大对象的核心命令。本章是后续原理与编排的"操作地基"。

#### 2.1 Docker 的安装

安装前置条件（硬性）：

| 条件 | 要求 |
|---|---|
| CPU 架构 | 仅支持 **64 位**，不支持 32 位 |
| Linux 内核 | 建议 **≥ 3.10** |
| 内核功能 | 需开启 `[[Cgroups]]` 与 `[[Namespace]]` |
| 非 Linux 平台 | Windows / OS X 需安装 **Boot2Docker**（轻量 Linux VM 跑 daemon） |

#### 2.2 Docker 操作参数解读

**C/S 通信与权限模型**

- `docker`（命令行）与 Docker **daemon**（守护进程）通信；daemon 接收并分发执行命令。
- daemon 与 CLI 是**同一个二进制文件**，daemon 运行需 **root** 权限。
- 自 **Docker 0.5.2** 起，daemon 默认绑定 **Unix Socket**（属 root 用户）代替原 TCP 端口 → 执行 `docker` 命令需用 `sudo` 取 root。
- 查看子命令详情：`docker COMMAND --help`。

> [!tip] 环境自检组合拳
> `docker info`（检查安装是否正确、输出配置）与 `docker version`（版本/组件信息）结合使用，可提取足够详细的 Docker 环境信息，排障第一步必跑。

**容器生命周期管理**

| 命令 | 作用 | 关键选项 |
|---|---|---|
| `docker run` | 基于镜像**新建并运行**容器，自动分配唯一容器 ID | 选项极丰富，下文第3/4章展开 |
| `docker start` | 启动**已存在**的容器 | 指定容器 ID 或名称 |
| `docker stop` | 停止容器 | `-t` 设定停止前等待时间 |
| `docker restart` | 重启容器 | `-t` 设定停止前等待时间 |

> [!note] 容器标识
> `docker run` 每新建容器分配唯一 ID 作为标识；`start/stop/restart` 一般用**容器 ID** 指定，某些场景也用**容器名**。

**Docker registry（镜像仓库）**

| 命令 | 作用 | 来源/目标 |
|---|---|---|
| `docker pull` | 从 registry 拉取 image 或 repository | 官方 Docker Hub（官方库/公共库/私人库）、私有服务器（镜像名前加用户名/库名/服务器地址） |
| `docker push` | 推送本地 image/repository | Docker Hub 公共/私有库、私有服务器 |

> [!tip] pull 加速开发
> 镜像拉到本地后，用户可在其基础上做自己的改动，大大加快应用开发进程——这是"基于镜像而非从零构建"的核心价值。

**镜像与容器管理**

| 命令 | 作用 | 说明 |
|---|---|---|
| `docker images` | 列出本地镜像 | 默认只列最顶层镜像；`-a` 显示所有镜像（含中间层） |
| `docker rmi` | 删除**镜像** | 可批量、可按条件删除 |
| `docker rm` | 删除**容器** | 可批量、可按条件删除 |

> [!warning] 原文截断
> 第 2 章语料在此处中断，仅残存标题"容器运维操怍"（应为"容器运维操作"），后续章节（如更细的 `docker ps`/`logs`/`exec`、**Dockerfile** 编写、数据卷等）**原文此处缺失**，本笔记未编造。建议回到原书第 2 章补全。

---

### 第3章 Docker 核心原理解读

> [!abstract] 本章主线（全书心脏，篇幅与深度均最大）
> 本章回答一个问题：**"容器到底是怎么被造出来的"**。答案是三条内核机制 + 一条工程封装：
> 1. **namespace** 做**资源隔离**（UTS / IPC / PID / Mount / Network / User 六项）；
> 2. **cgroups** 做**资源限制**（按 hierarchy + subsystem 组织，伪文件系统操作）；
> 3. **联合文件系统**（AUFS / DeviceMapper / OverlayFS / btrfs）做**镜像分层与写时复制**；
> 4. 之上是 Docker 的 C/S 架构与 driver 分层（execdriver / volumedriver / graphdriver、**libcontainer**），以及**容器网络**（veth pair + 网桥 + iptables）。
> 最后本章**手写一个 mini 容器引擎**，把前面所有机制串起来。

> [!tip] 复习顺序建议
> 3.1（**内核机制**：namespace + cgroups）→ 3.2（**架构概览**与 driver 分层）→ 3.3（**client 与 daemon** 的协作流程）→ 3.4（**libcontainer / runC**：真正落地的容器运行时）→ 3.5（**镜像管理**）→ 3.6（**存储管理**：元数据 + 存储驱动）→ 3.7（**数据卷**）→ 3.8（**网络管理**与 CNM）。
> **3.1 必须能默写出 6 个 namespace 及其 `CLONE_*` 标志位**；3.5/3.6 必须能画出"只读层 + init 层 + 读写层"的三层结构；3.8 必须能说出 5 种内置网络驱动及其取舍。

#### 3.1 Docker 背后的内核知识

> [!note] 一句话总纲
> **Docker 容器本质上是宿主机上的进程**。Docker 通过 **namespace** 实现资源隔离，通过 **cgroups** 实现资源限制，通过**写时复制（copy-on-write, CoW）** 实现高效的文件操作。
> 这三句话是整章的骨架，也是面试最高频的三连问。

##### 3.1.1 namespace 资源隔离

###### 从 chroot 出发：容器需要隔离的 6 项

推理链条（原文给出的"应该从哪些方面下手"）：

1. **文件系统** → 最直观的是 `chroot` 命令，使用后根目录 `/` 的挂载点被切换；
2. **网络** → 分布式环境下通信与定位，容器需要独立的 IP、端口、路由；
3. **主机名** → 需要一个独立主机名在网络中标识自己；
4. **进程间通信** → 有了网络离不开通信，IPC 需要隔离；
5. **权限** → 对用户与用户组的隔离，实现用户权限隔离；
6. **进程号（PID）** → 容器中应用需要有 PID，且需与宿主机 PID 隔离。

> [!note] namespace 的本质
> Linux 内核实现 namespace 的一个主要目的就是**实现轻量级虚拟化（容器）服务**。同一个 namespace 下的进程**可以感知彼此的变化，而对外界的进程一无所知**——让容器中的进程产生"置身于独立系统"的错觉。

###### 进行 namespace API 操作的 4 种方式

namespace 的 API 包括 `clone()`、`setns()`、`unshare()`，以及 `/proc` 下的部分文件。使用时通过 **`|`（位或）** 组合以下 6 个参数：

| 参数（标志位） | 隔离内容 |
|---|---|
| `CLONE_NEWUTS` | 主机名与域名 |
| `CLONE_NEWIPC` | 信号量、消息队列、共享内存 |
| `CLONE_NEWPID` | 进程号 |
| `CLONE_NEWNS` | 挂载点（文件系统） |
| `CLONE_NEWNET` | 网络设备、协议栈、路由表、防火墙 |
| `CLONE_NEWUSER` | 用户与用户组 ID、权限 |

**方式一：通过 `clone()` 在创建新进程的同时创建 namespace**

```c
// 最常见做法，也是 Docker 使用 namespace 最基本的方法
int pid = clone(child_func, child_stack + STACK_SIZE,
                CLONE_NEWUTS | CLONE_NEWIPC | CLONE_NEWPID |
                CLONE_NEWNS | CLONE_NEWNET | CLONE_NEWUSER | SIGCHLD, NULL);
```

> [!note] clone() 与 fork() 的关系
> `clone()` 实际上是 `fork()` 的**更通用实现**，通过 flags 控制使用多少功能。一共有 **20 多种 `CLONE_*` flag** 参数（如是否共享虚拟内存等），其中与 namespace 相关的是上表 6 个（原文此处说"下面挑选与 namespace 相关的 4 个参数进行说明"，但后文实际展开的是 6 个 namespace，**属原文表述不一致**）。

**方式二：查看 `/proc/[pid]/ns` 文件**

- 从 **3.8 版本内核**开始，用户可在 `/proc/[pid]/ns` 下看到指向不同 namespace 号的文件，形如 `[4026531839]` 即为 namespace 号。
- **判据**：两个进程指向的 namespace 编号相同 → 在同一个 namespace 下。
- **关键机制**：一旦这些 link 文件被打开，**只要 fd 存在，即使该 namespace 下所有进程都结束，这个 namespace 也会一直存在**，后续进程还可以加入。
  → 在 Docker 中，**通过文件描述符定位并加入一个已存在的 namespace 是最基本的方式**。
- 等价做法：`--bind` 方式挂载 `/proc/[pid]/ns` 目录文件可起到同样作用。

**方式三：通过 `setns()` 加入一个已存在的 namespace**

```c
int fd = open("/proc/[pid]/ns/uts", O_RDONLY);   // 打开目标 namespace
setns(fd, 0);                                     // 加入该 namespace
execve("/bin/bash", argv, environ);               // 执行用户命令
```

> [!note] `docker exec` 的原理
> 在已运行容器中执行新命令，用的就是 `setns()`。通常为了不影响调用者、并使新加入的 **PID namespace 生效**，会在 `setns()` 之后**再 `clone()` 创建子进程**继续执行命令，让原先的进程结束运行。

**方式四：通过 `unshare()` 在原先进程上进行 namespace 隔离**

- 与 `clone()` 很像，区别是 `unshare()` **运行在原进程上，不需要启动新进程**——不启动新进程就能起隔离效果，"跳出"原 namespace。
- > [!warning] **Docker 目前并没有使用这个系统调用**（原文明确）。

**附：`fork()` 系统调用（不属于 namespace API，但是前置知识）**

| 返回值 | 含义 |
|---|---|
| 父进程中 | 返回**新创建子进程的 PID** |
| 子进程中 | 返回 **0** |
| 出错 | 返回**负值** |

`fork()` 的神奇之处在于**仅仅被调用一次，却能够返回两次**。执行 `fpid = fork()` 之前只有一个进程，之后父子进程同时执行，`fpid` 的值依据所属进程而不同，据此在代码里区分父子。

> [!warning] 孤儿进程
> 使用 `fork()` 后，**父进程有义务监控子进程的运行状态**，并在子进程退出后自己才正常退出，否则子进程会成为"孤儿"进程。

###### UTS namespace

- UTS（**UNIX Time-sharing System**）namespace 提供**主机名和域名**的隔离，使每个容器拥有独立 hostname，在网络上被视作**独立节点**而非宿主机上的一个进程。
- Docker 中每个镜像基本都以**自身提供的服务名称**来命名镜像的 hostname，且不影响宿主机，原理就是 UTS namespace。
- 修改主机名用 `sethostname`，**运行需 root 权限**——防止普通用户任意修改系统主机名导致 set-user-ID 相关应用出错。

> [!warning] 最容易踩的坑（原文重点）
> **不加 `CLONE_NEWUTS` 参数**运行时，会发现主机名"同样改变了"，`exit` 后也"恢复了"，看起来没区别。真相是：
> - 不加隔离时，由于调用 `sethostname`，**宿主机的主机名被真实修改了**；
> - 之所以看到 exit 后主机名"没还原"，是因为 **bash 只在刚登录时读取一次 UTS，不会实时读取最新主机名**；
> - 重新登录或用 `uname` 查看，就会发现变化。

###### IPC namespace

- IPC（Inter-Process Communication）资源包括**信号量、消息队列、共享内存**。申请 IPC 资源即申请一个**全局唯一的 32 位 ID**。
- IPC namespace 中实际包含：**系统 IPC 标识符** + **实现 POSIX 消息队列的文件系统**。同一 namespace 下进程彼此可见，不同 namespace 下互相不可见。
- 实现代码与 UTS namespace 相似，只是标志位换成 `CLONE_NEWIPC`。
- 验证方法：先在 shell 中用 `ipcmk -Q` 创建一个 message queue，再对比隔离效果。
- > [!note] Docker 当前也使用 IPC namespace 实现了**容器与宿主机、容器与容器之间**的 IPC 隔离。

###### PID namespace

1. **PID 重新标号**：两个不同 namespace 下的进程可以有**相同的 PID**。
2. **树状层级**：内核为所有 PID namespace 维护一棵树，最顶层是系统初始时创建的 **root namespace**；新建的称为 **child namespace**，原 namespace 是其 **parent namespace**。
   - **父节点可以看到子节点中的进程**，并可通过信号等方式影响它们；
   - **子节点看不到父节点 namespace 中的任何内容**。
3. **四条关键性质**：
   - 每个 PID namespace 中的第一个进程 **"PID 1"** 会像传统 Linux 的 init 一样拥有特权、起特殊作用；
   - 一个 namespace 中的进程**不可能通过 `kill` 或 `ptrace` 影响父节点或兄弟节点**中的进程（其他节点的 PID 在本 namespace 中没有意义）；
   - 在新 PID namespace 中**重新挂载 `/proc` 文件系统**，其下只显示同属一个 PID namespace 的进程；
   - **root namespace 中可以看到所有进程**，并且递归包含所有子节点中的进程。

> [!tip] 监控 Docker 中程序的实用方法
> **监控 Docker daemon 所在 PID namespace 下的所有进程及其子进程，再进行筛选**——因为 root namespace 可见全部进程。这是容器外监控方案的理论基础。

> [!warning] 为什么 `ps aux` 还是看到了父进程的 PID？
> 因为**还没有对文件系统挂载点进行隔离**。`ps` / `top` 调用的是真实系统下的 `/proc` 文件内容，看到的自然是所有进程。
> → **与其他 namespace 不同，PID namespace 还需要额外工作（重新挂载 /proc）才能确保进程运行顺利。**

**PID namespace 中的 init 进程**

- 传统 Unix 中 PID 为 1 的 `init` 地位特殊：作为**所有进程的父进程**，维护进程表，不断检查进程状态；一旦某子进程因父进程错误成为孤儿，**init 负责收养并最终回收资源**。
- 容器里启动的第一个进程也需实现类似 init 的功能，维护后续启动进程的运行状态。
- > [!note] 若确实需要在 Docker 容器中运行多个进程，**最先启动的命令进程应该是具有资源监控与回收等管理能力的，如 `bash`**。

**信号与 init 进程（特权）**

| 场景 | 结果 |
|---|---|
| 同 namespace 内进程（即使有超级权限）发给 init 的信号，init 未编写处理逻辑 | **被屏蔽**（防止 init 被误杀） |
| 父节点 namespace 的进程发信号给子节点 init（非 SIGKILL / SIGSTOP） | **被忽略** |
| 父节点发 **SIGKILL / SIGSTOP** | **强制执行**，无法通过代码捕捉特殊处理 → 父节点有权终止子节点进程 |
| init 进程被销毁 | 同一 PID namespace 中其他进程**也随之收到 SIGKILL 被销毁** |

> [!warning] 关于"namespace 被保留"
> init 被销毁后理论上该 PID namespace 不复存在；**但如果 `/proc/[pid]/ns/pid` 处于被挂载或打开状态，namespace 就会被保留下来**。然而保留下来的 namespace **无法通过 `setns()` 或 `fork()` 创建进程，所以实际上并没有什么作用**。

**挂载 proc 文件系统**

```bash
mount -t proc proc /proc     # 在新 PID namespace 中重新挂载
```

若不重挂，看到的仍是所有进程。

> [!warning] 未做 mount namespace 隔离时的副作用
> 此时重挂 `/proc` **实际上影响了 root namespace 的文件系统**。退出新建的 PID namespace 后再执行 `ps a` 会**出错**，需再次执行 `mount -t proc proc /proc` 修复。
> → 只有基于 **mount namespace** 实现容器 proc 文件系统隔离后，才能在 Docker 容器中用 `ps` 看到与 PID namespace 对应的进程列表。

**`unshare()` 和 `setns()` 在 PID namespace 上的特殊性**

- 创建 PID namespace 后，**`unshare()` 的调用者进程并不进入新的 PID namespace**，接下来创建的**子进程**才会进入，该子进程成为新 namespace 的 **init**。
- `setns()` 同理：调用者不进入，随后创建的子进程进入。

> [!question] 为什么唯独 PID namespace 例外？
> 因为 `getpid()` 返回的 PID 取决于**调用者所在的 PID namespace**，进入新 PID namespace 会导致 **PID 产生变化**。而用户态程序与库函数都认为**进程的 PID 是一个常量**，PID 变化会引起这些进程崩溃。
> → 一旦进程创建后，它与 PID namespace 的关系就确定下来，进程不会变更自己所属的 PID namespace。
> → **这就是 Docker 中 `docker exec` 用 `setns()` 加入已存在 namespace、但最终还是要调用 `clone()` 的原因。**

###### mount namespace

- 通过隔离**文件系统挂载点**来隔离文件系统，标志位 `CLONE_NEWNS`。
- 隔离后，不同 mount namespace 中的文件结构变化**互不影响**。
- 可查看：
  - `/proc/[pid]/mounts` —— 所有挂载在当前 namespace 中的文件系统；
  - `/proc/[pid]/mountstats` —— mount namespace 中文件设备的统计信息（挂载文件名字、文件系统类型、挂载位置等）。
- 创建 mount namespace 时，会把**当前的文件结构复制给新的 namespace**；新 namespace 中所有 mount 操作只影响自身。

> [!warning] "严格复制"带来的问题
> 例如父节点 namespace 中的进程挂载了一张 **CD-ROM**，子节点 namespace 复制的目录结构**无法自动挂载上这张 CD-ROM**（因为该操作会影响父节点的文件系统）。
> → 解决方案是**挂载传播（mount propagation）**。

**挂载传播：挂载对象之间的关系**

| 关系 | 定义 |
|---|---|
| **共享关系**（share relationship） | 两个挂载对象互有共享关系，则一个中的挂载事件**会传播到另一个，反之亦然** |
| **从属关系**（slave relationship） | 一个中的挂载事件会传播到另一个，**反之不行**；从属对象是事件的接收者 |

**一个挂载对象的 5 种状态**

| 状态 | 含义 |
|---|---|
| 共享挂载 | 传播挂载事件的对象 |
| 从属挂载 | 接收传播事件的对象 |
| 共享/从属挂载 | 兼有两者特征 |
| 私有挂载 | 既不传播也不接收 |
| 不可绑定挂载 | 类似私有挂载，但**不允许执行绑定挂载**（创建 mount namespace 时该对象不可被复制） |

> [!info] 建议复习原书图表：第 3 章 - mount namespace 挂载传播示意图
> 一句话概括：最上层 mount namespace 的 `/bin` 与 child namespace 以 **master-slave** 方式传播（父变化自动传到子）；`/lib` 用**完全共享**传播（互相影响）；`/proc` 用**私有**传播（互相隔离）；`/root` 属管理员所有，**不可绑定**。
> 核心结论是：**挂载传播让"严格复制"的 mount namespace 可以按需在隔离与共享之间取折中**，这正是容器需要共享宿主机某些目录（如 /lib）又要隔离 /proc 的原因。

> [!warning] 默认值 & 原文缺失
> **默认情况下，所有挂载状态都是私有的。** 原文写"设置为共享挂载的命令如下"，但**命令本身在语料中未保留**——此处按标准做法补记（非原文）：`mount --make-shared <mountpoint>`、`mount --make-slave <mountpoint>`、`mount --make-private <mountpoint>`。回原书核对。

###### network namespace

- 动机：容器中启动 Apache 却报"**80 端口已被占用**"，因为主机上已有一个 Apache → 需要 network namespace 做网络隔离。
- 隔离范围：**网络设备、IPv4/IPv6 协议栈、IP 路由表、防火墙、`/proc/net` 目录、`/sys/class/net` 目录、套接字（socket）** 等。
- **一个物理网络设备最多存在于一个 network namespace 中**；可通过创建 **veth pair（虚拟网络设备对：有两端，类似管道，一端传入另一端就能收到，反之亦然）** 在不同 network namespace 间创建通道。
- **物理网络设备默认都分配在最初的 root namespace**（系统默认 namespace）中。若有多块物理网卡，也可以把其中一块或多块分配给新建的 network namespace。

> [!warning] 网卡归属的"回流"规则（反直觉）
> 当新建的 network namespace 被**释放**时（内部所有进程终止且 namespace 文件没有被挂载或打开），其中的物理网卡会**返回到 root namespace**，而**不是**返回创建该进程的父进程所在的 network namespace。

> [!note] network namespace 的语义
> 说到 network namespace，指的**未必是真正的网络隔离**，而是把网络**独立出来**，给外部一种"在与一个独立网络实体通信"的透明感觉。
> 经典做法：创建一个 **veth pair**，一端放在新 namespace 中（通常命名为 **eth0**），一端放在原 namespace 中连接物理网络设备，再通过**把多个设备接入网桥或路由转发**实现通信。

**Docker daemon 启动容器时 veth pair 的建立过程（含 pipe 通信）**

以容器内初始化进程 **init** 为例：

1. Docker daemon 在宿主机上负责创建这个 **veth pair**；
2. 把**一端绑定到 `docker0` 网桥**上，另一端**接入新建的 network namespace** 进程；
3. 在执行期间，Docker daemon 与 init 通过 **pipe（管道）** 通信；
4. 具体说：daemon 完成 veth pair 创建之前，**init 在管道另一端循环等待**，直到管道另一端传来 daemon 关于 veth 设备的信息并关闭管道，init 才结束等待，并把自己的 **"eth0" 启动起来**。

> [!info] 建议复习原书图表：第 3 章 - veth pair 与 docker0 网桥示意图
> 一句话概括：容器 eth0 ↔（veth pair）↔ 宿主机 docker0 网桥 ↔ 物理网卡，构成容器出网的默认通路。
> 核心结论是：**容器网络不是"虚拟网卡直接上网"，而是 veth pair + 网桥（二层）+ iptables NAT（三层）的组合**，这一结构决定了容器间互访与容器访问外网的两种不同路径。

###### user namespace

- 主要隔离**安全相关的标识符（identifier）和属性（attribute）**：**用户 ID、用户组 ID、root 目录、key（密钥）以及特殊权限**。
- 通俗讲：一个普通用户的进程通过 `clone()` 创建的新进程，在新 user namespace 中可以**拥有不同的用户和用户组**——**容器外是没特权的普通用户，容器内的进程却是拥有所有权限的超级用户**。
- 标志位 `CLONE_NEWUSER`；使用方式与别的 namespace 相同（在 `clone()` 或 `unshare()` 时加入）。

> [!warning] 成熟度与安全争议
> user namespace 实际上**并不算完全成熟**，很多发行版担心安全问题，**编译内核时并未开启 `USER_NS`**。

**Docker 中的支持**

- **Docker 1.10 版本**开始支持 user namespace。只要启动 Docker daemon 时指定了 **`--userns-remap`**，那么容器内部的 root 用户**并不等于宿主机内的 root 用户**，而是映射到宿主上的**普通用户**。
- 这是容器逃逸防护的重要一环。

**user namespace 的 4 个关键性质**

1. user namespace 被创建后，**第一个进程被赋予该 namespace 中的全部权限（capabilities）**，这样 init 进程可以完成所有必要初始化而不因权限不足出错；
2. 从 namespace 内部观察到的 **UID 和 GID 默认显示为 `65534`**，表示**尚未与外部 namespace 用户建立映射**。需要建立映射（用户 + 用户组都要），这样涉及外部 namespace 操作时系统才能检验权限（如发送信号量、操作某个文件）；
3. **用户在新 namespace 中有全部权限，但在创建它的父 namespace 中不含任何权限**——哪怕调用 `clone()` 的进程本身是 root、有全部权限，也是如此；
4. namespace 的创建是**层层嵌套的树状结构**：最上层根节点是 root namespace，每个新 user namespace 都有一个父节点和零或多个子节点——**这一点与 PID namespace 非常相似**。

**绑定 UID/GID 映射**

```bash
# 通过这两个文件写入绑定信息（原文示例：容器内 root → 外部 uid=1000 的普通用户）
echo "0 1000 1" > /proc/[PID]/uid_map
echo "0 1000 1" > /proc/[PID]/gid_map
```

> [!note] 混合使用时的权限要求
> 如果要把 user namespace 与**其他 namespace 混合使用，依旧需要 root 权限**。
> 解决方案：**先以普通用户身份创建 user namespace，然后在新建的 namespace 中作为 root，在 `clone()` 进程时加入其他类型的 namespace 隔离**。这正是"无 root 也能起容器"的技术路径。
> 另：为了看到用户权限（Capabilities），需要安装 **`libcap-dev`** 包。

##### 3.1.2 cgroups 资源限制

###### cgroups 是什么

- 全称 **control groups**：顾名思义就是把任务放到一个组里面统一加以控制。
- **官方定义**：cgroups 是 Linux 内核提供的一种机制，可以根据需求把一系列系统任务及其子任务**整合（或分隔）到按资源划分等级的不同组内**，从而为系统资源管理提供一个**统一的框架**。
- **cgroups 是内核附加在程序上的一系列钩子（hook）**，通过程序运行时对资源的调度**触发相应的钩子**，以达到资源追踪和限制的目的。

**cgroups 的 4 个特点**

| # | 特点 | 说明 |
|---|---|---|
| ① | 伪文件系统 API | cgroups 的 API 以**一个伪文件系统**的方式实现，用户态程序通过**文件操作**实现 cgroups 的组织管理 |
| ② | 细粒度到线程 | 组织管理操作单元可以细粒度到**线程级别**；用户可以创建和销毁 cgroup，实现资源再分配和管理 |
| ③ | 子系统统一接口 | 所有资源管理的功能都以**子系统（subsystem）** 方式实现，**接口统一** |
| ④ | 子任务继承 | 子任务创建之初与其父任务处于**同一个 cgroup 的控制组** |

###### cgroups 的作用

实现 cgroups 的主要目的是**为不同用户层面的资源管理提供一个统一化的接口**。从单个任务的资源控制到操作系统层面的虚拟化，提供 4 类功能：

| 功能 | 说明 |
|---|---|
| **资源限制** | 对任务使用的资源总额进行限制。如设定应用运行时内存上限，**一旦超过配额就发出 OOM 提示** |
| **优先级分配** | 通过分配的 **CPU 时间片数量**及**磁盘 I/O 带宽大小**，实际上就控制了任务运行的优先级 |
| **资源统计** | 统计系统资源使用量，如 CPU 使用时长、内存用量等——**非常适用于计费** |
| **任务控制** | 对任务执行**挂起、恢复**等操作 |

###### cgroups 术语表

| 术语 | 定义 |
|---|---|
| **task（任务）** | 系统的一个**进程或线程** |
| **cgroup（控制组）** | 资源控制都以 cgroup 为单位实现；cgroup 表示按某种资源控制标准划分而成的**任务组**，包含一个或多个子系统。一个任务可以加入某个 cgroup，也可以从某个 cgroup 迁移到另一个 |
| **subsystem（子系统）** | 一个**资源调度控制器**。如 CPU 子系统控制 CPU 时间分配，内存子系统限制 cgroup 内存使用量 |
| **hierarchy（层级）** | 由一系列 cgroups 以**树状结构**排列而成；每个层级通过绑定对应的子系统进行资源控制。层级中的 cgroup 节点可包含零或多个子节点，**子节点继承父节点挂载的子系统**。整个操作系统**可以有多个层级** |

###### 组织结构与基本规则

> [!note] 森林而非单根
> 系统中的多个 cgroup 构成的层级**并非单根结构，可以允许存在多个**。如果任务模型是由 init 作为根节点构成的一棵树，那么系统中的多个 cgroup 则是由**多个层级构成的森林**。

**cgroups、任务、子系统、层级四者间的基本规则**

| 规则 | 内容 |
|---|---|
| **规则 1** | **同一个层级可以附加一个或多个子系统**（如 CPU 和 Memory 子系统附加到同一个层级） |
| **规则 2** | 一个子系统**可以附加到多个层级，当且仅当目标层级只有唯一一个子系统时**。例：CPU 子系统已附加到层级 A 时，不能再附加到已挂了内存子系统的层级 B；若层级 B 未附加过内存子系统，则 CPU 同时附加到两个层级是允许的 |
| **规则 3** | 系统每次新建一个层级时，**该系统上的所有任务默认加入这个新建层级的初始化 cgroup（root cgroup）**。对于创建的每个层级，**任务只能存在于其中一个 cgroup 中**（不能同处同一层级的不同 cgroup），但**一个任务可以存在于不同层级中的多个 cgroup**。若把任务添加到同一层级的另一个 cgroup，则会将它从第一个 cgroup 中移除 |
| **规则 4** | 任务在 `fork` 自身时创建的**子任务默认与原任务在同一个 cgroup** 中，但**子任务允许被移动到不同的 cgroup**。即 fork 完成后，父子任务间在 cgroup 方面**互不影响** |

> [!info] 建议复习原书图表：第 3 章 - 图 3-4 / 图 3-5（cgroups 层级与子系统附加）
> 一句话概括：图 3-4 展示 CPU 与 Memory 两个子系统挂在同一层级；图 3-5 用"小圈中的数字"表示子系统附加的**时间顺序**，演示规则 2 的冲突。
> 核心结论是：**子系统能否重复挂载取决于目标层级是否"干净"（唯一子系统）**——这是理解 cgroups 挂载报错的关键。

###### 子系统简介

- 子系统实际上就是 cgroups 的**资源控制系统**，每种子系统独立地控制一种资源。
- Linux 中 cgroup 的实现形式表现为**一个文件系统**，因此需要 **mount** 这个文件系统才能使用（也可能已经 mount 好了），挂载成功后就能看到各类子系统。
- 在 `/sys/fs/cgroup` 的 cpu 子目录下创建控制组，目录创建完成后下面就会生成很多类似的配置文件。

> [!warning] 原文缺失 + 排版错误标注
> 1. 原文写"**Docker 使用如下 9 种子系统**"，但**语料中该列表（表格）未保留**。按通行版本补记 9 个（**需回原书核对**）：`blkio`、`cpu`、`cpuacct`、`cpuset`、`devices`、`freezer`、`memory`、`net_cls`、`perf_event`。
> 2. 本小节多处把 **cgroup 印成 "cgmup"**（如"触发 cgmup 用量检测""超过 cgmup 规定的限额"），属明显排版/OCR 错误，统一按 **cgroup** 理解。

**Docker daemon 的 cgroup 目录组织（必背）**

```
/sys/fs/cgroup/cpu/                 # 单独挂载了 cpu 子系统的控制组目录
└── docker/                         # Docker daemon 创建的名为 docker 的控制组
    └── <container-ID>/             # 每个容器一个以容器 ID 命名的容器控制组
        ├── tasks                   # 该容器所有进程的进程号写在这里
        └── cpu.cfs_quota_us        # 写入预设的限制参数值
```

> [!note] 流程总结
> Docker daemon 会在**单独挂载了每一个子系统的控制组目录**下创建一个名为 **docker** 的控制组，然后在 docker 控制组里面**再为每个容器创建一个以容器 ID 为名称的容器控制组**；容器里所有进程的进程号都会写到该控制组的 `tasks` 中，并在控制文件（如 `cpu.cfs_quota_us`）中写入预设的限制参数值。

###### cgroups 实现方式及工作原理简介

**1. 资源超限的判断与超限后的措施**

以 **memory 子系统**为例：

1. 在描述内存状态的 **`mm_struct` 结构体**中记录它所属的 cgroup；
2. 当进程需要申请更多内存时，就会**触发 cgroup 用量检测**；
3. 用量**超过 cgroup 规定的限额** → **拒绝**用户的内存申请；否则给予相应内存并在 cgroup 的统计信息中记录。

> [!warning] 超限之后的两个分支（必背）
> - 进程所需内存超过所属 cgroup 最大限额后：
>   - **如果设置了 OOM Control（内存超限控制）**：进程会收到 **OOM 信号并结束**；
>   - **否则**：进程会被**挂起，进入睡眠状态**，直到 cgroup 中其他进程释放了足够的内存资源为止。
> - **Docker 中默认是开启 OOM control 的**。
> - 实际实现比上述描述复杂得多：不仅需考虑内存的分配与回收，还需考虑不同类型的内存如 **cache（缓存）** 和 **swap（交换区内存拓展）** 等。

**2. cgroup 与任务之间的关联关系**

- cgroup 与任务之间是**多对多**的关系，所以它们**并不直接关联**，而是通过一个**中间结构**把双向的关联信息记录起来。
- 每个任务结构体 **`task_struct`** 中都包含了一个**指针**，可以查询到对应 cgroup 的情况，同时也可以查询到各个子系统的状态；
- 这些子系统状态中也包含了**找到任务的指针**；不同类型的子系统按需定义本身的控制信息结构体，最终在自定义的结构体中把子系统状态指针包含进去；
- 内核通过 **`container_of`** 宏（**可以通过一个结构体的成员找到结构体自身** 的宏定义）来获取对应的结构体，关联到任务，以此达到资源限制的目的。

**3. Docker 在使用 cgroup 时的注意事项（4 条）**

| # | 注意点 |
|---|---|
| ① | Docker 需要通过**挂载 cgroup 文件系统**新建一个层级结构，**挂载时指定要绑定的子系统**。挂载上以后，就可以像操作文件一样对 cgroups 的层级进行浏览和操作管理（包括权限管理、子文件管理等） |
| ② | **目前无法将一个新的子系统绑定到激活的层级上，或者从一个激活的层级中解除某个子系统的绑定** |
| ③ | 当一个顶层的 cgroup 文件系统被 **umount** 时，如果其中创建过深层次的后代 cgroup 目录，那么就算上层 cgroup 被卸载了，**层级仍是激活状态，其后代 cgroup 中的配置依旧有效**。**只有递归式地卸载层级中的所有 cgroup，那个层级才会被真正删除** |
| ④ | 在创建的层级中**创建文件夹**，就类似于 fork 了一个后代 cgroup，**后代 cgroup 默认继承原有 cgroup 的配置属性**，但可以根据需求调整参数。这样就把一个大的 cgroup 系统分成一个个**嵌套的、可动态变化的"软分区"** |

**4. `/sys/fs/cgroup/cpu/docker/<container-ID>` 下文件的作用**

> [!warning] 原文缺失
> 原文"一个 cgroup 创建完成，不管绑定了何种子系统，其目录下都会生成以下几个文件，用来描述 cgroup 的相应信息……内容如下"——**该表格在语料中未保留**。
> 按标准 cgroup v1 补记（**非原文，需回书核对**）：`tasks`（该 cgroup 中任务的 PID 列表）、`cgroup.procs`（线程组 ID 列表）、`notify_on_release`、`release_agent`（配合前者，在 cgroup 为空时执行）、`cpu.cfs_period_us`（周期，默认 100000 µs）、`cpu.cfs_quota_us`（周期内可用 CPU 时间，−1 表示不限）、`cpu.shares`（相对权重，默认 1024）。

> [!question] 自测
> 1. 说出 6 个 namespace 及其 `CLONE_*` 标志位，并各举一个"不隔离会出什么问题"的例子。
> 2. 为什么 `docker exec` 用了 `setns()` 之后还要 `clone()`？
> 3. 父节点 PID namespace 给子节点 init 发 SIGTERM 与 SIGKILL，结果有何不同？为什么？
> 4. 为什么只做 PID namespace 不做 mount namespace 时 `ps` 会看到宿主机全部进程？
> 5. cgroups 的 4 条规则，哪一条解释了"一个任务能在多个层级的 cgroup 里"？
> 6. Docker 默认是否开启 OOM Control？不开启时超限进程会怎样？

#### 3.2 Docker 架构概览

> [!abstract] 本节主线
> Docker 采用传统的 **client-server 架构**：用户通过 Docker client 与 Docker daemon 建立通信并发送请求。**Docker 的后端是松耦合结构，不同模块各司其职，有机组合**完成用户请求。核心思想是**"一切都通过 driver 抽象"**。

**整体职责划分**

- **Docker daemon** 是架构中的主要用户接口：提供 **API Server** 接收 client 请求，然后根据请求分发给不同模块执行。
- > [!note] 解耦趋势
> **容器运行时、volume、镜像以及网络方面的具体实现，已经放在 daemon 以外的模块或项目**。Docker 一直致力于进一步解耦、**削减 Docker daemon 的功能**。

**创建容器时各模块的协作（数据流）**

| 需求 | 调用链 |
|---|---|
| 拉取/存储镜像 | `distribution` + `registry` 模块从 Docker registry 下载镜像 → `image` / `reference` / `layer` 存储镜像元数据 → **`graphdriver`** 将镜像文件存储于具体文件系统 |
| 创建网络环境 | 网络管理模块 **`network`** 调用 **libnetwork** 创建并配置容器网络环境 |
| 创建数据卷 | **`volume`** 模块调用某个具体的 **volumedriver**，创建数据卷并负责后续挂载 |
| 限制运行资源 / 执行用户指令 | **`execdriver`** 完成 |

> [!note] execdriver 与 libcontainer 的关系
> **libcontainer 是对 cgroups 和 namespace 的二次封装**；execdriver 通过 libcontainer 实现对容器的具体管理，包括利用 **UTS、IPC、PID、Network、Mount、User** 等 namespace 实现资源隔离、利用 cgroups 实现资源限制。
> 命令执行完毕后，一个实际容器就处于运行状态，拥有**独立的文件系统、相对安全且相互隔离的运行环境**。

> [!warning] Docker 1.9 的分水岭（一等公民）
> **Docker 1.9 版本以后，volume 和 network 的生命周期都是独立于容器的，与容器一样是 Docker 中的"一等公民"**。用户可以单独增删改查 volume 或 network，然后在创建容器时根据需要配置给容器。
> （记忆：容器、镜像之外，**volume 与 network 也是顶层对象**。）

##### 3.2.1 Docker daemon

- 是 Docker **最核心的后台进程**，负责响应来自 Docker client 的请求，然后将这些请求**翻译成系统调用**完成容器管理操作。
- 该进程会在后台启动一个 **API Server**，负责接收 client 发送的请求；接收到的请求将通过 Docker daemon 分发调度，再由**具体的函数**来执行请求。

##### 3.2.2 Docker client

- Docker client 是一个**泛称**，用来向 Docker daemon 发起请求、执行容器管理操作。
- 它**既可以是命令行工具 `docker`，也可以是任何遵循了 Docker API 的客户端**。

##### 3.2.3 镜像管理

Docker 通过 `distribution`、`registry`、`layer`、`image`、`reference` 等模块实现镜像管理，统称为**镜像管理（image management）**：

| 模块 | 职责 |
|---|---|
| **`distribution`** | 与 Docker registry 交互，**上传下载镜像**，以及存储与 **v2 registry** 有关的元数据 |
| **`registry`** | 与 registry 有关的**身份验证、镜像查找、镜像验证**以及管理 **registry mirror** 等交互操作 |
| **`image`** | 镜像**元数据**的存储、查找；镜像层的索引、查找；镜像 tar 包的**导入、导出** |
| **`reference`** | 存储本地所有镜像的 **repository 和 tag 名**，并维护与**镜像 ID 之间的映射关系** |
| **`layer`** | 与**镜像层和容器层元数据**有关的增删查改；并将镜像层的增删查改操作**映射**到实际存储镜像层文件系统的 **graphdriver** 模块 |

##### 3.2.4 execdriver、volumedriver、graphdriver

Docker 把这些操作分成**容器执行驱动、volume 存储驱动、镜像存储驱动** 3 种：

**execdriver（容器执行驱动）**

- 是对 Linux 操作系统的 **namespaces、cgroups、apparmor、SELinux** 等容器运行所需系统操作的**一层二次封装**，本质作用**类似于 LXC，但是功能要更全面**。
- > [!note] 这也就是为什么 **LXC 会作为 execdriver 的一种实现而存在**。
- execdriver **最主要的实现、也是现在的默认实现，是 Docker 官方编写的 **libcontainer** 库**。

**volumedriver（volume 存储驱动）**

- 是 volume 数据卷存储操作的**最终执行者**，负责 volume 的增删改查，**屏蔽不同驱动实现的区别**，为上层调用者提供统一接口。
- Docker 中**默认实现是 `local`**，默认将文件存储于 **Docker 根目录下的 volume 文件夹**里。
- **其他的 volumedriver 均是通过外部插件实现的**。

**graphdriver（镜像存储驱动）**

- 是**所有与容器镜像相关操作的最终执行者**。
- 会在 **Docker 工作目录下维护一组与镜像层对应的目录**，并记下**镜像层之间的关系**以及与具体 graphdriver 实现相关的**元数据**。这样用户对镜像的操作最终被映射成**对这些目录文件以及元数据的增删改查**，从而屏蔽不同文件存储实现对上层的影响。

> [!note] Linux 下已支持的 graphdriver
> **`aufs`、`btrfs`、`zfs`、`devicemapper`、`overlay` 和 `vfs`** 共 6 种。

##### 3.2.5 network

- **libnetwork** 抽象出了一个**容器网络模型（Container Network Model, CNM）**，并给调用者提供统一抽象接口，**其目标并不仅限于 Docker 容器**。

**CNM 的 3 种对象**

| 对象 | 说明 |
|---|---|
| **沙盒（sandbox）** | 一个沙盒包含了一个**容器网络栈**的信息 |
| **端点（endpoint）** | 一个端点可以加入一个沙盒和一个网络 |
| **网络（network）** | 一组可以直接互相联通的端点 |

由具体网络驱动操作这些对象，并通过**网络控制器**提供统一接口供调用者管理网络。

**网络驱动的职责（清单）**

1. 创建容器通信所需的**网络**；
2. 容器的 **network namespace**；
3. 这个网络所需的**虚拟网卡**；
4. 分配通信所需的 **IP**；
5. **服务访问的端口**和**容器与宿主机之间的端口映射**；
6. 设置 `hosts`、`resolv.conf`、`iptables` 等。

> [!warning] 原文前后不一致（标注）
> - 3.2.5 列举的内置驱动为 **Bridge、Host、None 和 overlay** 四种（外加插件外部驱动）。
> - 但 3.8.1 明确说 **libnetwork 内置 5 种驱动：bridge、host、overlay、remote、null**。
> 两处口径不一致（3.2.5 漏了 `remote`；`None` 与 `null` 为同一驱动的不同写法）。以 **3.8.1 的 5 种为准**，见 [[#3.8.1 Docker 网络基础]]。

#### 3.3 client 和 daemon

> [!abstract] 本节主线
> `docker` 这个二进制**既是客户端也是服务端**：子命令为 `daemon` 时进入 **daemon 模式**，其余全部进入 **client 模式**。本节以 `docker run` 为例，走通"client → API Server → 创建 container 对象 → 启动容器 → 交给 execdriver"的完整链路。

##### 3.3.1 client 模式

- `docker` 命令对应的源文件是 **`docker/docker.go`**。其中 OPTIONS 参数称为 **flag**——**任何时候执行一个 docker 命令，Docker 都需要先解析这些 flag**，然后按照用户声明的 COMMAND 向指定的子命令执行对应操作。
- **分支规则**：子命令为 `daemon` → 创建运行在宿主机的 daemon 进程（`docker/daemon.go#mainDaemon`），即 **daemon 模式**；**其余子命令都会执行 client 模式**。

**client 模式下的 5 步工作流程**

| 步骤 | 内容 |
|---|---|
| ① 解析 flag 信息 | `docker` 命令支持大量的 OPTION（flag） |
| ② 创建 client 实例 | 在已有配置参数基础上调用 **`api/client/cli.go#NewDockerCli`**，需设置好 **proto（传输协议）**、**addr（host 的目标地址）**、**tlsConfig（安全传输层协议配置）**，另外还会配置标准输入输出及错误输出 |
| ③ 执行具体的命令 | Docker client 对象创建成功后，剩下的执行过程交给 **`cli/cli.go`** 处理 |
| ④ 从命令映射到对应的方法 | `cli` 主要通过**反射机制**，从用户输入的命令（如 `run`）得到匹配的执行方法（如 **`CmdRun`**）——这就是所谓**"约定大于配置"** 的方法命名规范。`cli` 会根据**参数列表的长度**判断是否用于**多级 Docker 命令**支持。若传入的方法不合法或参数不正确，则**返回 docker 命令的帮助信息并退出**。每一个类似 `api/client/commands.go#CmdRun` 的方法都被剥离出来作为**单独的文件**存在 |
| ⑤ 执行对应的方法，发起请求 | 将命令行中关于请求的参数进行初步处理，并添加相应辅助信息，最终**通过指定的协议给 Docker daemon 发送 Docker client API 请求**。**主要的任务执行均由 Docker daemon 完成** |

##### 3.3.2 daemon 模式

- Docker 运行时如果使用 **`docker daemon`** 子命令，就会运行 Docker daemon。一旦进入 daemon 模式，剩下的初始化和启动工作就都由 **`docker/daemon.go#CmdDaemon`** 完成。
- daemon 通过一个 **server 模块（`api/server/server.go`）** 接收来自 client 的请求，然后根据请求类型交由具体的方法去执行。

**两个必须完成的初始化**

1. 启动并初始化这个 **server**（即 **API Server**——专门负责响应用户请求并将请求交给 daemon 具体方法去处理的进程）；
2. 初始化一个 **daemon 对象（`daemon/daemon.go`）** 来负责处理 server 接收到的请求。

> [!note] NewDaemon
> daemon 对象的创建对应 **`daemon/daemon.go#NewDaemon`** 方法。它会**按照 Docker 的功能点，逐条为 daemon 对象所需的属性设置用户或者系统指定的值**——这是一个相当复杂的过程。
> 另：原文提到 **shutdownDaemon** 的关闭流程，但**具体步骤在语料中未保留**。

##### 3.3.3 从 client 到 daemon（以 `docker run` 为例）

> [!info] 建议复习原书图表：第 3 章 - docker run 的 client→daemon 时序图
> 一句话概括：client 只负责"解析参数 + 发两个 HTTP 请求"，**真正创建与启动容器的全部工作在 daemon 侧**。
> 核心结论是：**`docker run` = `create` 请求 + `start` 请求**，理解这个"两请求"模型就理解了一半的 Docker API 设计。

**完整链路（7 步）**

1. `docker run` 命令开始运行，**用户端的 Docker 进入 client 模式**；
2. 经过初始化，**新建出一个 client**；
3. 该 client **通过反射机制找到 `CmdRun` 方法**。`CmdRun` 解析用户提供的容器参数等一系列操作后，**最终发出两个请求**（`create` 与 `start`）。至此 client 的主要任务结束。
4. daemon 在启动后维护了一个 **API Server** 来响应上述请求，同样遵循"约定大于配置"：daemon 端负责响应第一个 **create** 请求的方法是 **`api/server/server.go#postContainersCreate`**。
5. **创建容器**：这一步 Docker daemon **并不需要真正创建一个 Linux 容器**，它只需要解析用户通过 client 提交的 **POST 表单**，然后使用这些参数**在 daemon 中新建一个 container 对象**即可。
   - 这个 container 实体就是 **`container/container_unix.go`**，其中的 **`CommonContainer`** 字段定义在 **`container/container.go`** 中，为 **Linux 平台和 Windows 平台上容器共有的属性**。
   - container 的信息会作为 **Response 返回给 client**，client **紧接着发送 start 请求**。
6. **启动容器**：API Server 接收到 start 请求后告诉 Docker daemon 进行容器启动操作，这个过程是 **`daemon/start.go`**。由于 container 所需的各项参数（如 **NetworkSettings、ImageID** 等）**都已经在创建容器过程中赋好了值**，Docker daemon 会在 start.go 中直接执行 **`daemon.ContainerStart`**，就能够在宿主机上创建对应的容器。
7. **最后一步**：Docker daemon 完成了所有准备工作、下达执行 Run 操作的命令后，**只需要向 execdriver 提供三大参数，接着等待返回结果就可以了**。

> [!warning] 原文缺失
> 第 7 步中的"三大参数"具体是哪三个，**语料中未展开**（结合上下文应为：容器配置 container、要运行的命令/进程、以及标准输入输出等 I/O 配置）。回原书核对。

#### 3.4 libcontainer

> [!abstract] 本节主线
> **容器是一个与宿主机系统共享内核、但与系统中其他进程资源相隔离的执行环境**。**libcontainer** 是 Docker 官方用 Go 写的、对 namespace/cgroups 的直接封装库，是 execdriver 的默认实现，也是后来 OCI 标准下 **runC** 的基础。

**从 daemon 的 command 到容器配置**

1. execdriver 首先要完成的工作：在拿到 Docker daemon 提交的 **command** 信息之后，**生成一份专门的容器配置 container**。
2. daemon 提交过来的 command 中，包含 **namespace、cgroups 以及未来容器中将要运行的进程**的重要信息；其中 **`Network`、`Ipc`、`Pid`** 等字段描述了隔离容器所需的 namespace。
3. execdriver 会**加载一个预定义的容器配置模板 container**，然后在模板中**添加来自 command 的相关信息**。
4. > [!note] **container 可以理解为 libcontainer 与 Docker daemon 之间进行信息交换的标准格式。**
5. libcontainer 根据这份配置，知道它需要在宿主机上创建 **MOUNT、UTS、IPC、PID、NET 这 5 个 namespace** 以及相应的 cgroups 配置，从而创建出 Docker 容器。

> [!warning] 与 3.1 的口径差异（标注）
> 3.4 说创建的是 **5 个 namespace（MOUNT/UTS/IPC/PID/NET）**，未包含 **USER**；而 3.1 讲 namespace 时列出了 **6 项（含 User）**。原文两处不一致——合理的解释是 **USER namespace 在当时的 Docker 版本中默认未启用**（3.1 也提到 Docker 1.10 才支持 `--userns-remap`），但原文未作说明，此处如实标注。

##### 3.4.1 libcontainer 的工作方式

- execdriver 的 **`Run` 方法**通过 daemon 提交的 command 信息创建了**一份可供 libcontainer 解读的容器配置 container**，之后 execdriver 调用 libcontainer 加载该配置，继而创建真正的 Docker 容器。
- > [!note] libcontainer 对 Docker 容器做了一层**更高级的抽象**，定义了 **`Process`** 和 **`Container`** 来对应 Linux 中"进程"与"容器"的关系。

**逻辑容器与物理容器**

一旦"物理"的容器创建成功，其他调用者就可以：

- 通过**容器 ID** 获取这个**逻辑容器 `Container`**；
- 使用 **`Container.Stats`** 得到容器的资源使用信息；
- 执行 **`Container.Destory`**（原文如此，标准拼写应为 `Destroy`）来销毁这个容器。

> [!tip] 三个逻辑实体 + 三步走
> libcontainer 中最主要的内容是 **`Process`、`Container` 以及 `Factory`** 这 3 个逻辑实体的实现原理。
> 调用者只要**依次执行**三步，即可完成 Docker 容器的创建：
> 1. **使用 Factory 创建逻辑容器 Container**
> 2. **启动逻辑容器 Container**
> 3. **用逻辑容器创建物理容器**

##### 3.4.2 libcontainer 实现原理

**1. 用 Factory 创建逻辑容器 Container**

- libcontainer 中 **Factory 存在的意义就是能够创建一个逻辑上的"容器对象" `Container`**——这个逻辑上的"容器对象"**并不是一个运行着的 Docker 容器**，而是**包含了容器要运行的指令及其参数、namespace 和 cgroups 配置参数等**。
- > [!note] 为什么用工厂模式：**不同的平台就需要创建出完全异构的"逻辑容器对象"**，这解释了为什么这里使用"工厂模式"，而 **execdriver 调用 libcontainer 创建容器的方法却不会受到影响**（上层调用与平台解耦）。

**2. 启动逻辑容器 Container**

- **Container** 主要包含了**容器配置、控制等信息**，是对**不同操作系统下容器实现的抽象**。
- 参与物理容器创建过程的 Process 一共有**两个实例**：

| 实例 | 职责 |
|---|---|
| **`Process`** | 用于**物理容器内进程的配置和 I/O 的管理**（伪码中创建的 Process 指的就是它） |
| **`ParentProcess`** | 负责**从物理容器外部处理物理容器启动工作**，与 `Container` 对象直接进行交互。启动工作完成后，负责执行**等待、发信号、获得容器内进程 pid** 等管理工作 |

- **`Container.Start()`** 的启动过程主要有**两个工作**：
  1. 创建 **`ParentProcess`** 实例；
  2. 执行 **`ParentProcess.start()`** 来启动物理容器。

> [!note] `initProcess` vs `setnsProcess`（关键区别）
> **`ParentProcess` 是一个接口**，上述过程真正创建的是一个称为 **`initProcess`** 的具体实现对象。
> **`cmd`、`pipe`、`cgroup 管理器`和`容器配置`这 4 部分共同组成了一个 `initProcess`**。
> - **`initProcess`**：用于"**创建容器**"所需的 ParentProcess；
> - **`setnsProcess`**：作用是"**进入已有容器**"（对应 `docker exec` 的场景）。
>
> → **逻辑容器 Container 启动的过程，实际上就是 `initProcess` 对象的构建过程**；而构建 `initProcess` 则是**为创建物理容器做准备**。
>
> 注意这里的 **`pipe`** 正是 3.1 中 network namespace 一节讲的：**Docker daemon 与容器 init 进程通过管道通信**（daemon 创建好 veth pair 后通知 init 启动 eth0）。

##### 3.4.3 使用 runC 与 libcontainer 进行交互

- **runC 直接对 libcontainer 包进行调用，去除了 Docker 包含的诸如镜像、volume 等高级特性，以最朴素简洁的方式达到符合 OCF 标准的容器管理实现**。

**runC 的构建（操作步骤）**

1. 需要准备**相关容器配置文件**以及 **rootfs**。配置文件可以使用 **`runc spec`** 命令生成：
   - **`config.json`**：容器的**基础配置文件**；
   - **`runtime.json`**：容器的**运行时文件**。
2. **rootfs** 最简单、最常用的方式是使用 **Docker busybox** 生成。
3. 准备好配置文件与 rootfs 之后，执行相应命令即可创建并运行一个名为 **`runc-test`** 的容器（**需要 root 权限**）。
4. 执行完成后会在 **`/run/runc`** 之下生成一个**以容器 ID 命名的文件夹**，该文件夹下会生成一个 **`state.json`** 文件，**表示容器的状态**，其中的内容与配置参数中的内容类似，展示容器的状态。

> [!warning] 原文排版/OCR 错误
> 本小节多处把 **runC 印成 "mnC"、"rune"**（如"使用 mnC 需要…""rune spec 命令""名为 rune-test 的容器"），明显是 **C 与 e/字母识别错误**，统一按 **runC** 理解。
> 另：OCI（Open Container Initiative）在文中写作 **OCF**，与常见的 OCI 称谓不一致，标注。

> [!question] 自测
> 1. `docker run` 在 client 侧发出了哪两个请求？daemon 端响应 create 的方法叫什么？
> 2. execdriver / volumedriver / graphdriver 各自负责什么？默认实现分别是什么？
> 3. Docker 1.9 之后哪两个对象成为"一等公民"？
> 4. libcontainer 的 `Process` 与 `ParentProcess` 有何区别？`initProcess` 由哪 4 部分组成？
> 5. `docker exec` 对应 libcontainer 中的哪个 Process？

#### 3.5 Docker 镜像管理

> [!abstract] 本节主线
> **Docker 镜像是一个只读的 Docker 容器模板**，含有启动 Docker 容器所需的文件系统结构及其内容，因此是启动一个容器的基础。
> 一句话记忆：**Docker 镜像是 Docker 容器的静态视角，Docker 容器是 Docker 镜像的运行状态。**

##### 3.5.1 什么是 Docker 镜像

**rootfs**

- Docker 镜像的文件内容 + 一些运行 Docker 容器的配置文件 = Docker 容器的**静态文件系统运行环境 rootfs**。
- rootfs 是 Docker 容器在启动时**内部进程可见的文件系统，即 Docker 容器的根目录**。通常包含一个操作系统运行所需的文件系统，例如典型类 Unix 目录 `/dev`、`/proc`、`/bin`、`/etc`、`/lib`、`/usr`、`/tmp`，以及运行容器所需的配置文件、工具等。

> [!note] Docker 对 Linux 启动流程的沿用（重要）
> 1. **传统 Linux 内核启动**：首先挂载一个**只读（read-only）** 的 rootfs，当系统检测其完整性之后，再将其**切换为读写（read-write）** 模式。
> 2. **Docker 的做法**：daemon 为容器挂载 rootfs 时**沿用了 Linux 内核启动时的方法**——即将 rootfs 设为**只读模式**；挂载完毕之后，利用**联合挂载（union mount）** 技术在已有的只读 rootfs 上**再挂载一个读写层**。
> 3. **可读写层处于 Docker 容器文件系统的最顶层，其下可能联合挂载多个只读层**。只有在容器运行过程中文件系统发生变化时，才会把变化的文件内容写到可读写层，并**隐藏**只读层中的老版本文件。

**Docker 镜像的 4 个主要特点**

| 特点 | 机制与效果 |
|---|---|
| **分层** | 每个镜像由一系列"**镜像层**"组成，这是镜像如此轻量的重要原因。修改容器内某个文件时，**只对最上方的读写层进行变动，不覆写下层已有文件系统的内容**；只读层中原始版本仍存在，但被读写层的新版文件**隐藏**。`docker commit` 提交时**保存的内容仅为最上层读写文件系统中被更新过的文件**。分层达到了**在不同镜像之间共享镜像层**的效果 |
| **写时复制（CoW）** | 多个容器之间**共享镜像**，每个容器启动时**并不需要单独复制一份镜像文件**，而是将所有镜像层以**只读**方式挂载到一个挂载点，再在上面**覆盖一个可读写的容器层**。未更改文件内容时所有容器共享同一份数据。CoW 配合分层机制**减少了镜像对磁盘空间的占用和容器启动时间** |
| **内容寻址** | 根据**文件内容**来索引镜像和镜像层：对镜像层的内容计算校验和，生成**内容哈希值**，并以此哈希值**代替之前的 UUID** 作为镜像层的唯一标志。主要**提高安全性**，并在 `pull`、`push`、`load`、`save` 后**检测数据完整性**；同时减少 ID 冲突、增强镜像层共享——**来自不同构建的镜像层，只要拥有相同的内容哈希，也能被不同镜像共享** |
| **联合挂载** | 可以在**一个挂载点同时挂载多个文件系统**，将挂载点的原目录与被挂载内容进行整合，使得最终可见的文件系统包含整合之后的各层的目录和文件。实现这种联合挂载技术的文件系统通常被称为**联合文件系统** |

> [!info] 建议复习原书图表：第 3 章 - 一个完整运行中容器的文件系统结构图
> 一句话概括：容器文件系统由 **可读写部分（read-write layer + volumes）、init-layer、只读层（read-only layer）** 三部分构成，通过联合挂载**表现为一层**。
> 核心结论是：**容器进程对这些层的存在一点都不知道**——它看到的只是一个"正常的"单一文件系统；除了进程所在的 cgroups 和 namespace 环境之外，容器文件系统是一个**相对独立的组织**。

##### 3.5.2 Docker 镜像关键概念

**Registry**

- **首次**基于某个镜像启动容器时，宿主机上并不存在该镜像 → Docker 将从 **registry** 中下载该镜像并保存到宿主机；否则直接从宿主机镜像完成启动。
- registry 用以**保存 Docker 镜像**，其中还包括**镜像层次结构和关于镜像的元数据**。
- 用户可以搭建**私有 registry**，也可以使用 Docker 官方的公用 registry 服务 **Docker Hub**。

| Docker Hub 仓库类型 | 说明 |
|---|---|
| **用户仓库**（user repository） | 由普通的 Docker Hub 用户创建，命名形如 `username/repository_name`（如 `ansible/ubuntu14.04-ansible`） |
| **顶层仓库**（top-level repository） | 由 **Docker 公司负责维护**，提供官方版本镜像，只含 repository 名（如 `ubuntu`）。**理论上经过 Docker 公司验证，被认为架构良好且安全** |

**Repository**

- repository 即**由具有某个功能的 Docker 镜像的所有迭代版本构成的镜像组**。registry 由一系列**经过命名的 repository** 组成。
- repository 名通常表示镜像所具有的功能。
- > [!warning] 常见误解：`ubuntu` 到底是镜像名还是 repository？
> 通常把 `ubuntu` 视为镜像名称，但这里应解释为 **repository**——**repository 是一个镜像集合，其中包含了多个不同版本的镜像，使用标签进行版本区分**（如 `ubuntu:14.04`、`ubuntu:12.04` 均属于 `ubuntu` 这个 repository）。

> [!note] 三级包含关系（必背）
> **registry 是 repository 的集合，repository 是镜像的集合。**

**Manifest**

- **manifest（描述文件）** 主要存在于 registry 中作为 Docker 镜像的**元数据文件**，在 `pull`、`push`、`save` 和 `load` 中作为**镜像结构和基础信息的描述文件**。
- 在镜像被 pull 或者 load 到 Docker 宿主机时，**manifest 被转化为本地的镜像配置文件 config**。
- **新版本（v2, schema 2）的 manifest list** 可以组合不同架构实现**同名 Docker 镜像的 manifest**，用以**支持多架构 Docker 镜像**。

**image 和 layer**

| 概念 | 内容 |
|---|---|
| **image** | 用来存储**一组镜像相关的元数据信息**，主要包括：镜像的架构（如 `amd64`）、镜像默认配置信息、构建镜像的容器配置信息、包含所有镜像层信息的 **rootfs**。Docker 利用 rootfs 中的 **`diff_id`** 计算出内容寻址的索引（**`chainID`**）来获取 layer 相关信息，进而获取每一个镜像层的文件内容 |
| **layer（镜像层）** | 是一个 Docker 用来管理镜像层的**中间概念**。镜像由镜像层组成，而**单个镜像层可能被多个镜像共享**，所以 **Docker 将 layer 与 image 的概念分离**。layer 主要存放镜像层的 **`diff_id`、`size`、`cache-id` 和 `parent`** 等内容，**实际的文件内容则由存储驱动来管理，并可以通过 `cache-id` 在本地索引到** |

**Dockerfile**

- Dockerfile 是在通过 **`docker build`** 命令构建自己的 Docker 镜像时需要使用的定义文件。它允许用户使用**基本的 DSL 语法**来定义 Docker 镜像，**每一条指令描述了构建镜像的一个步骤**。

##### 3.5.3 Docker 镜像构建操作

> [!note] 不能"无中生有"
> 用户**并不能"无中生有"地创建一个镜像**——无论是启动一个容器或者构建一个镜像，**都是在其他镜像的基础上进行的**。Docker 有一系列镜像称为**基础镜像**（如基础 Ubuntu 镜像 `ubuntu`、基础 Fedora 镜像 `fedora` 等），**基础镜像便是镜像构建的起点**。

| 方式 | 语义 |
|---|---|
| **`docker commit`** | 将**容器**提交为一个镜像，即**从容器**更新或者构建镜像 |
| **`docker build`** | 在**一个镜像的基础上**构建镜像 |

**commit 镜像**

- > [!note] `docker commit` **只提交容器镜像发生变更了的部分**，即**修改后的容器镜像与当前仓库中对应镜像之间的差异部分**，这使得该操作实际需要提交的文件往往并不多。
- Docker daemon 接收到对应的 HTTP 请求后需要执行的步骤——**原文此处步骤清单未保留**。

**build 构建镜像**

- 用户主要使用 **Dockerfile + `docker build`** 命令完成一个新镜像的构建。
- **Docker client 端**：接收到用户命令后**首先解析命令行参数**，**根据第一个参数的不同，将分为 4 种情况分别处理**。
- **Docker server 端**：接收到相应的 HTTP 请求后执行构建工作。

> [!warning] 原文缺失
> client 端"4 种情况"与 server 端具体工作步骤的清单**在语料中均未展开**（应为：`-f` 指定 Dockerfile 路径 / 上下文为 git 仓库 URL / 上下文为 tar 包 / 本地目录 等分支）。回原书核对。

##### 3.5.4 Docker 镜像的分发方法

**持久化容器 vs 持久化镜像（两条对比）**

| 对比项 | 说明 |
|---|---|
| 应用对象不同 | **`docker export` 用于持久化容器**；**`docker push` 和 `docker save` 用于持久化镜像** |
| 历史是否保留 | 容器导出后再导入（**exported-imported**）后的容器**会丢失所有的历史**；保存后再加载（**saved-loaded**）的镜像**没有丢失历史和层** → 后者可以通过 **`docker tag` 命令实现历史层回滚**，而**前者不行** |

> [!warning] 这是高频考点
> **`export/import` 丢失历史与层 → 无法回滚；`save/load` 保留历史与层 → 可回滚。**

**pull 镜像**

- Docker 的 server 端收到用户发起的 pull 请求后需要做一系列工作；原文以**向 v2 registry 拉取镜像**的过程为例总结一次拉取过程（**具体步骤清单语料未保留**）。

**push 镜像**

- 用户制作了自己的镜像后希望上传至仓库，可通过 `docker push` 完成；Docker server 接收到 push 请求后有一系列关键步骤（**具体步骤清单语料未保留**）。

**`docker export` 命令导出容器**

- Docker server 接收到相应的 HTTP 请求后，会通过 daemon 实例调用 **`ContainerExport`** 方法来进行具体操作（**主要步骤语料未保留**）。

**`docker save` 命令保存镜像（流程最完整，必背）**

1. Docker client 发来的请求由 **`getImagesGet Handler`** 进行处理，该 Handler 调用 **`ExportImage`** 函数。
2. `ExportImage` 根据 **`imageStore`、`layerStore`、`referenceStore`** 构建一个 **`imageExporter`**，调用其 `save` 函数导出所有镜像。
3. `save` 函数负责查询到所有被要求 export 的镜像 ID（**如果用户没有指定镜像标签，会指定默认标签 `latest`**），并生成对应的镜像描述结构体；然后生成一个 **`saveSession`** 并调用其 `save` 函数处理所有镜像的导出工作。
4. `save` 函数会创建一个**临时文件夹**用于保存镜像 json 文件，然后循环遍历所有待导出的镜像，对每一个镜像执行 **`saveImage`** 函数导出。
5. **兼容性处理**：
   - **老版本**：被导出的 repository 的**名称、标签及 ID 信息**以 JSON 格式写入名为 **`repositories`** 的文件；
   - **新版本**：被导出的**镜像配置文件名、repository 名称、标签以及镜像层描述信息**写入名为 **`manifest.json`** 的文件。
6. 最后**执行文件压缩并写入到输出流**。
7. **`saveImage` 函数**：首先根据镜像 ID 在 `imageStore` 中获取 `image` 结构体；然后是一个 for 循环，遍历该镜像 **RootFS 中所有 layer**，对各个依赖 layer 进行 export 工作——顺序是**从顶层 layer、其父 layer，直至 base layer**（循环内具体工作语料未展开）。

#### 3.6 Docker 存储管理

> [!abstract] 本节主线
> 为了支持**镜像分层、写时复制机制以及内容寻址存储（content-addressable storage）**，Docker 设计了一套**镜像元数据管理机制**；另外，为了让容器适应不同平台不同应用场景对存储的要求，Docker 提供了**各种基于不同文件系统实现的存储驱动**来管理实际镜像文件。

##### 3.6.1 Docker 镜像元数据管理

> [!note] 核心设计原则（必背）
> **Docker 镜像在设计上将镜像元数据与镜像文件的存储完全隔离开了。**
> Docker 在管理镜像层元数据时，采用的是**从上至下 `repository`、`image`、`layer` 三个层次**。
> 由于 Docker 以分层形式存储镜像，所以 **`repository` 与 `image` 这两类元数据并无物理上的镜像文件与之对应，而 `layer` 这种元数据则存在物理上的镜像层文件与之对应**。

**1. repository 元数据**

- 本地持久化文件存放于：**`/var/lib/docker/image/<some_graph_driver>/repositories.json`**。
- 文件中存储了：所有 repository 的名字（如 `busybox`）、每个 repository 下所有版本镜像的名字和 tag（如 `busybox:latest`）以及对应的**镜像 ID**。
- > [!note] **`referenceStore`** 的作用便是**解析不同格式的 repository 名字，并管理 repository 与镜像 ID 的映射关系**。
- **Docker 默认采用 `SHA256` 算法根据镜像元数据配置文件计算出镜像 ID。**

**2. image 元数据**

image 元数据包括：

- 镜像架构（如 `amd64`）
- 操作系统（如 `Linux`）
- 镜像默认配置
- **构建该镜像的容器 ID 和配置**
- 创建时间
- 创建该镜像的 Docker 版本
- **构建镜像的历史信息**
- **rootfs 组成**

> [!note] 关键关联
> 其中**构建镜像的历史信息**和 **rootfs 组成部分**除了具有描述镜像的作用外，还**将镜像和构成该镜像的镜像层关联了起来**。
> Docker 会根据历史信息和 rootfs 中的 **`diff_ids`** 计算出构成该镜像的镜像层的存储索引 **`chainID`**——**这是 Docker 1.10 镜像存储中基于内容寻址的核心技术**。

**3. layer 元数据（Docker 1.10 前后的重大变化）**

| 版本 | 管理方式 |
|---|---|
| **Docker 1.10 以前** | 镜像通过一个 **graph 结构**管理。每一个镜像层都拥有元数据，记录了该层的**构建信息以及父镜像层 ID**，而**最上面的镜像层会多记录一些信息作为整个镜像的元数据**。Graph 根据**镜像 ID（即最上层的镜像层 ID）** 和每个镜像层记录的**父镜像层 ID** 维护了一个**树状的镜像层结构** |
| **Docker 1.10 之后** | 巨大改变之一便是**简化了镜像层的元数据，镜像层只包含一个具体的镜像层文件包**。用户在宿主机上下载了某个镜像层之后，Docker 会在宿主机上**基于镜像层文件包和 image 元数据，构建本地的 layer 元数据**，包括 **`diff`、`parent`、`size`** 等 |

> [!warning] 上传时元数据的处理
> 当 Docker 将在宿主机上产生的**新镜像层上传到 registry** 时，**与新镜像层相关的宿主机上的元数据也不会与镜像层一块打包上传**。

##### 3.6.2 Docker 存储驱动

**6 种实现与最重要的区别**

| 驱动 | 是否支持写时复制 |
|---|---|
| **aufs** | ✅ 支持 |
| **btrfs** | ✅ 支持 |
| **devicemapper** | ✅ 支持 |
| **overlay** | ✅ 支持 |
| **zfs** | ✅ 支持 |
| **vfs** | ❌ **不支持写时复制，仅仅做了简单的文件挂载操作** |

- 启动 Docker 服务时使用 **`docker daemon -s some_driver_name`** 来指定使用的存储驱动，**指定的驱动必须被底层操作系统支持**。
- 存储驱动根据操作系统底层的支持，提供了**针对某种文件系统的初始化操作**以及**对镜像层的增、删、改、查和差异比较**等操作。
- Docker 中管理文件系统的驱动为 **graphdriver**，其中定义了统一的接口对不同的文件系统进行管理，**在 Docker daemon 启动时就会根据不同的文件系统选择合适的驱动**。

**存储驱动接口定义（12 = 8 + 4）**

| 接口 | 方法数 | 内容 |
|---|---|---|
| **`ProtoDriver`** | **8** 个基本功能 | 定义存储驱动的基本功能 |
| **`Driver`** | = ProtoDriver 的 8 个 + **另外 4 个** | 那 4 个方法用于**对数据层之间的差异（diff）进行管理** |

- 所有的存储驱动通过实现 **Driver 接口**提供相应的功能。
- GraphDriver 还提供了 **`naiveDiffDriver`** 结构：这个结构**包含了一个 `ProtoDriver` 对象并实现了 `Driver` 接口中与差异有关的方法**，可以看作 Driver 接口的一个实现。

> [!tip] 新增一个存储驱动的两条路
> 1. 实现 **Driver 的全部 12 个方法**；
> 2. 或实现 **ProtoDriver 的 8 个方法**，再使用 **`naiveDiffDriver`** 进一步封装。
> 不管哪种做法，只要**集成了基本存储操作和差异操作的实现**，一个存储驱动就算开发完成了。

**存储驱动的创建过程（3 步查找）**

1. 各类存储驱动都需要定义一个属于自己的**初始化过程**，并在初始化过程中**向 GraphDriver 注册自己**。GraphDriver 维护了一个 **`drivers` 列表**，提供**从驱动名到驱动初始化方法的映射**。
2. 查找顺序：
   - **(1)** 依次检查环境变量 **`DOCKER_DRIVER`** 和变量 **`DefaultDriver`**（后者从 Docker daemon 启动时的 **`--storage-driver` 或 `-s` 参数**读出）是否提供了合法的驱动名字（如 `aufs`）。获知驱动名称后，GraphDriver 调用对应的初始化方法，创建一个对应 Driver 对象实体。
   - **(2)** 若环境变量和配置默认是空的，则 GraphDriver 会从**驱动的优先级列表**中查找一个**可用的**驱动。"可用"包含两层含义：① 这个驱动**曾经注册过自己**；② 这个驱动**对应的文件系统被操作系统支持**（支持性检查在该驱动的初始化过程中执行）。
     > [!note] **Linux 平台下目前的优先级列表依次是：`aufs`、`btrfs`、`zfs`、`devicemapper`、`overlay`。**
   - **(3)** 如果在上述驱动中查找不到可用的，则 GraphDriver 会查找**所有**注册过的驱动，找到第一个注册过的、可用的驱动并返回。这一设计只是为了将来的可扩展性而存在，用于查找自定义的存储驱动插件。

> [!warning] 原文数字不一致
> 步骤 (2) 的优先级列表只列了 **5 个** 驱动（无 `vfs`），但步骤 (3) 说"在上述 **6 种** 驱动中查找不到可用的"。原文两处口径不一致，如实标注。

**常用存储驱动分析 —— AUFS**

**aufs（advanced multi layered unification filesystem）** 是一种支持联合挂载的文件系统：支持将不同目录挂载到同一个目录下，这些挂载操作**对用户来说是透明的**。目录的挂载是**分层次**的，通常**最上层是可读写层，下层是只读层**，**aufs 的每一层都是一个普通文件系统**。

| 操作 | aufs 的行为 |
|---|---|
| **读文件 A** | 从**最顶层的读写层开始向下寻找**，本层没有则根据层间关系到下一层找，直到找到第一个文件 A 并打开它 |
| **写文件 A** | 文件不存在 → 在读写层**新建**；否则从顶层开始查找直到找到最近的文件 A，**aufs 会把这个文件复制到读写层再修改** |
| **删除文件** | 文件**仅存在于只读层** → 可直接删除；否则需**先删除它在读写层中的备份，再在读写层中创建一个 `whiteout` 文件来标志这个文件不存在**，而**不是真正删除底层的文件** |
| **新建文件** | 若该文件在读写层存在对应的 **whiteout 文件** → **先删除 whiteout 再新建**；否则直接在读写层新建 |

> [!warning] aufs 的最大性能陷阱
> **在第一次修改某个已有文件时，如果这个文件很大，即使只要修改几个字节，也会产生巨大的磁盘开销**（因为要把整个文件从只读层**复制**到读写层）。这是 CoW 在**文件级**而非块级的直接后果。

**aufs 在磁盘上的目录布局（`/var/lib/docker`）**

```
/var/lib/docker/
├── image/aufs/          # 存放元数据
└── aufs/
    ├── mnt/             # aufs 的挂载目录（联合挂载点）
    ├── diff/            # 实际的数据来源，包括只读层和可读写层；
    │                    # 所有层最终一起被挂载到 mnt 上
    └── layers/          # 与每层依赖有关的层描述文件
```

- **最初 mnt 和 layers 都是空目录，文件数据都在 diff 目录下**。容器创建与启动过程中，会在 `/var/lib/docker/aufs` 下新建出对应的文件和目录。
- > [!note] 改版后，**Docker 镜像管理部分与存储驱动在设计上完全分离了**，镜像层或容器层在存储驱动中拥有一个新的标示 ID：
> - 镜像层（**roLayer**）中称为 **`cacheID`**
> - 容器层（**mountedLayer**）中为 **`mountID`**
>
> 在 Unix 环境下，**mountID 是随机生成的**，保存在 mountedLayer 的元数据 mountID 中，持久化在 **`image/aufs/layerdb/mounts/[container_id]/mount-id`** 中。

**创建容器的完整分层步骤（重点流程）**

1. GraphDriver 将 **diff 中属于容器镜像的所有层目录以只读方式挂载到 mnt 下**；
2. 在 diff 中生成一个以当前容器对应的 **`<mountID>-init`** 命名的文件夹，作为**最后一层只读层**；
3. 这个 `<mountID>-init` 文件夹用于挂载并重新生成一批文件——**这些文件与容器内的环境息息相关，但并不适合被打包作为镜像的文件内容**（毕竟内容属于这个容器特有），同时这些内容**又不应该直接修改在宿主机文件上**；
   - > [!note] **这一层只在容器启动时添加，并会根据系统环境和用户配置自动生成具体的内容（如 DNS 配置等）**；**只有当这些文件在运行过程中被改动后并且 `docker commit` 了才会持久化这些变化**，否则保存镜像时不会包含这一层内容。
4. 接下来在 diff 中生成一个**以容器对应 mountID 为名的可读写目录**，也挂载到 mnt 目录下。用户在容器中新建的文件会出现在 mnt 下以 mountID 为名的目录中，**而该层对应的实际内容则保存在 diff 目录下**。
5. **所有文件的实际内容均保存在 diff 目录下**（包括可读写层也会以 mountID 命名出现在 diff 目录下），最终整合到一起**联合挂载到 mnt 目录下以 mountID 为名的文件夹**下。
6. 用 **`docker commit`** 把容器提交成镜像后，会在 diff 目录下生成一个新的以 **`cacheID`** 命名的文件夹，存放最新的差异变化文件——**这时一个新的镜像层就诞生了**。而原来的以 mountID 为名的文件夹**已然存在，直至对应容器被删除**。

> [!note] 三层的准确表述（必背）
> **Docker 容器的文件系统有 3 层：可读写层（将来被 commit 的内容）、init 层和只读层。**
> 但这并不影响传统认识上"可读写层 + 只读层"组成的容器文件系统——**因为 init 层对于用户来说是完全透明的**。

**常用存储驱动分析 —— Device Mapper**

- **Device Mapper 是 Linux 2.6 内核中提供的一种从逻辑设备到物理设备的映射框架机制**，在该机制下用户可以很方便地根据自己的需要制定实现存储资源的管理策略。

**3 个核心概念**

| 概念 | 说明 |
|---|---|
| **映射设备** | 内核向外提供的**逻辑设备** |
| **映射表** | 包含**多个多元组**。一个映射设备通过一个映射表与多个目标设备映射起来；每个多元组记录了**映射设备的起始地址、范围与一个目标设备的地址偏移量**的映射关系 |
| **目标设备** | 可以是**一个物理设备，也可以是一个映射设备**，这个映射设备可以**继续向下迭代** |

> [!note] 本质
> 一个映射设备最终通过**一棵映射树**映射到物理设备上。
> **Device Mapper 本质功能就是根据映射关系描述 I/O 处理规则**——当映射设备接收到 I/O 请求时，这个 I/O 请求会**根据映射表逐级转发**，直到最终传到最底层的物理设备上。

**Docker 的 devicemapper 驱动**

- 使用 Device Mapper 的**精简配置（thin-provisioning）** 和**快照（snapshotting）** 功能实现镜像的分层。
- 这个模块使用了**两个块设备**（一个用于存储数据，另一个用于存储元数据），并将其构建成一个资源池（**thinpool**）用以创建其他存储镜像的块设备。
  - **数据区**为生成其他块设备提供资源；
  - **元信息**存储了虚拟设备和物理设备的映射关系。
- > [!warning] **与 aufs 的关键差异：Copy-on-Write 发生在块存储级别，而不是文件级别。**
- 工作流程：
  1. devicemapper 构建资源池后，先创建一个**有文件系统的基础设备**；
  2. 再通过**从已有设备创建快照的方式**创建新的设备——**这些新创建的块设备在写入内容之前并不会分配资源**；
  3. **所有的容器层和镜像层都有自己的块设备**，均是通过**从其父镜像层创建快照**的方式来创建（**没有父镜像层的层从基础设备创建快照**）。
- 目录布局：与 aufs 一样，若使用过 devicemapper，在 `/var/lib/docker/` 下会创建 **`devicemapper/`** 以及 **`image/devicemapper`** 目录；后者同样存储镜像和逻辑镜像层的元数据信息。

> [!info] 建议复习原书图表：第 3 章 - aufs 与 devicemapper 分层结构对比图
> 一句话概括：aufs 是**文件级** CoW（改一个字节也可能复制整个文件），devicemapper 是**块级** CoW（thin-provisioning + 快照，按需分配块）。
> 核心结论是：**CoW 的粒度（文件 vs 块）直接决定了大文件修改与密集小文件写入场景下的性能表现**，这也是生产环境存储驱动选型的核心依据。

#### 3.7 Docker 数据卷

> [!abstract] 本节主线
> 镜像的"只读层 + 读写层"设计提高了镜像构建、存储和分发的效率，但也带来 3 个问题，**数据卷**（volume）就是为了解决它们而引入的。

**为什么需要 volume（3 个问题）**

1. 容器中的文件在宿主机上**存在形式复杂**，不能在宿主机上很方便地对容器中的文件进行访问；
2. **多个容器之间的数据无法共享**；
3. **当删除容器时，容器产生的数据将丢失**。

> [!note] volume 的定义
> volume 是**存在于一个或多个容器中的特定文件或文件夹**，这个目录**以独立于联合文件系统的形式在宿主机中存在**，并为数据的**共享与持久化**提供便利。
> Docker 提供了 **volumedriver** 接口，通过实现该接口可以为容器提供不同的 volume 存储支持。**当前官方默认实现了 `local` 这一种 volumedriver**，它使用**宿主机的文件系统**为 Docker 容器提供 volume。

##### 3.7.1 数据卷的使用方式

> [!tip] 心智模型
> 为容器添加 volume，**类似于 Linux 的 mount 操作**：用户将一个文件夹作为 volume 挂载到容器上，可以很方便地将数据添加到容器中供其中的进程使用。**多个容器可以共享同一个 volume**。

**创建 volume**

- 使用 `docker volume create` 创建一个**指定名字**的 volume。
- > [!warning] **Docker 当前并未对 volume 的大小提供配额管理，用户在创建 volume 时也无法指定 volume 的大小。**
- 默认采用 **local volumedriver**，所以 **volume 的文件系统默认使用宿主机的文件系统**；如果需要其他文件系统的 volume，需要使用其他的 volumedriver。
- 使用 `docker run` / `docker create` 创建新容器时，也可以用 **`-v`** 标签添加 volume（创建一个**随机名字**的 volume 并挂载到容器中的 `/data`）。
- > [!note] 宿主机上的位置
> Docker 在创建 volume 时会在宿主机 **`/var/lib/docker/volume/`** 中创建一个**以 volume ID 为名**的目录，并将 volume 中的内容存储在名为 **`_data`** 的目录下。
- 使用 **`docker volume inspect`** 可以获得该 volume 的信息，**包括其在宿主机中该文件夹的位置**。

**挂载 volume（5 种玩法）**

| # | 玩法 | 要点 |
|---|---|---|
| ① | 挂载**自建/Docker 创建的 volume** 到 `/data` | 若用户不先执行创建命令而直接执行 run，Docker 会**代替用户创建一个名为 `vol_simple` 的 volume** 并挂载 |
| ② | 挂载**随机 ID 的 volume** 到 `/data` | 用 `-v /data` 形式 |
| ③ | 挂载**宿主机目录** | `/host/dir` → `/container/dir`。**文件夹必须使用绝对路径**；若宿主机中不存在 `/host/dir，**将创建一个空文件夹**；**如果镜像中原本存在 `/container/dir`，该文件夹下原有的内容将被隐藏**，以保持与宿主机一致 |
| ④ | 挂载**宿主机单个文件** | `/host/file` → `/container/file`。**文件必须使用绝对路径**；若不存在 `/host/file`，**Docker 会创建一个同名空目录**（注意是目录不是文件）；若容器中原本存在 `/container/file，该文件将被隐藏 |
| ⑤ | 只读 / SELinux 标签 | 用 **`:ro`** 指定该 volume 为只读；用 **`z` 和 `Z`** 指定该 volume 是否可以共享，**Docker 默认是 `z`，即共享该 volume** |

> [!warning] 易错点：隐藏而非合并
> 挂载宿主机目录或文件到容器已有路径时，**原有内容是被"隐藏"而不是"合并"**——这与联合挂载的层叠语义完全不同。

- 可以使用**多个 `-v` 标签**为容器添加多个 volume。

**使用 Dockerfile 添加 volume**

```dockerfile
VOLUME /data                 # 单个
VOLUME ["/data1", "/data2"]  # 多个
```

- 使用 `docker build` 生成镜像并以该镜像启动容器时，会挂载一个 volume 到 `/data`。**如果镜像中存在 `/data` 文件夹，这个文件夹中的内容将全部被复制到宿主机中对应的文件夹中**，并且**根据容器中的文件设置合适的权限和所有者**。

> [!warning] Dockerfile 中最反直觉的一条（高频考点）
> **在 Dockerfile 中使用 `VOLUME` 指令之后的代码，如果尝试对这个 volume 进行修改，这些修改都不会生效。**
> **原因**：Dockerfile 中**除了 `FROM` 指令的每一行都是基于上一行生成的临时镜像运行一个容器**，执行一条指令并执行**类似 `docker commit` 的命令**得到一个新的镜像，**而这条类似 commit 的命令不会对挂载的 volume 进行保存**。
> → 所以在 VOLUME 之后的两行执行时，都会在一个**临时的容器**上挂载 `/data` 并对这个**临时的 volume** 进行操作，但指令提交后这个临时 volume 没有被保存；最终镜像创建的容器所挂载的 volume 是**没有被操作过的**。

> [!tip] 两种正确的 volume 初始化方式
> 1. **让 `/data` 在镜像中已经存在**：挂载 volume 时 `/data` 已经存在，**`/data` 中的文件以及它们的权限和所有者设置会被复制到 volume 中**；
> 2. **用 `CMD` / `ENTRYPOINT`**：**与 `RUN` 指令在镜像构建过程中执行不同，`CMD` 指令和 `ENTRYPOINT` 指令是在容器启动时执行的**，因此可以用来达到初始化 volume 的目的。

**共享 volume（`--volumes-from`）**

- 使用 `--volumes-from` 标签使容器与**已有的容器**共享 volume。新容器 `vol_use` 与之前的 `vol_simple` 共享 volume，**目的目录也是 `/data`**。
- 如果被共享的容器有**多个 volume**，新容器也将有多个 volume，并且**挂载的目的目录也相同**。
- 可以使用**多个 `--volumes-from`** 标签，使容器与多个已有容器共享 volume。
- > [!note] **一个容器挂载了一个 volume，即使这个容器停止运行，该 volume 仍然存在**，其他容器也可以使用 `--volumes-from` 与这个容器共享。
- > [!tip] 最佳实践：**创建一个"数据容器"，其他容器与之共享**（用于共享配置文件、数据文件等）。

**删除 volume**

- 如果创建容器时从容器中挂载了 volume，`/var/lib/docker/volumes` 下会生成对应目录，**使用 `docker rm` 删除容器并不会删除与 volume 对应的目录**——这些目录会占据不必要的存储空间。即使可以手动删除，因为有些随机生成的目录名称是无意义的随机字符串，**要知道它们是否与未被删除的容器对应也十分麻烦**。
- 删除容器时一并删除 volume 有 **3 种方法**（原文标题如此，**具体 3 条清单语料未保留**；按通行做法补记：① `docker rm -v`；② `docker run --rm`；③ `docker volume rm`）。

> [!warning] 三条删除规则的差异
> - 使用 **`docker volume rm`** 删除 volume 时，**只有当没有任何容器使用该 volume 的时候，该 volume 才能成功删除**；
> - **另外两种方法只会对挂载在该容器上的"未命名"volume 进行删除，而会对用户指定名字的 volume 进行保留**；
> - **如果 volume 是在创建容器时从宿主机中挂载的（bind mount），无论对容器进行任何操作都不会导致其在宿主机中被删除**，不需要时只能手动删除。

**备份、恢复或迁移 volume**

> [!warning] 不推荐的做法
> 用 `docker inspect` 查找到 `/data` 在宿主机上对应的文件夹位置，然后复制其中的内容或用 `tar` 打包；恢复时再复制回该文件夹或从存档恢复。**这些做法可行但并不值得推荐。**

**推荐做法：用 `--volumes-from` 实现**

- **备份**：启动一个**临时容器**，它挂载**两个 volume**：
  - 第一个来自需要备份的容器（`--volumes-from vol_simple`），即要备份的 `/data`；
  - 第二个把**宿主机当前目录**挂载到容器的 `/backup`。
  - 容器运行后把 `/data` 备份到 **`/backup/data.tar`**，然后删除容器，**备份后的 `data.tar` 就留在了当前目录**。
- **恢复**：
  1. 首先运行一个新容器作为数据恢复的目标（如 `vol_bck`）；
  2. 再启动一个临时容器，同样挂载两个 volume：第一个与要恢复的 volume 共享，第二个把宿主机当前目录挂载到 `/backup`；
  3. 由于之前备份的 `data.tar` 在当前目录，它在容器中的 `/backup` 也能访问到；容器启动后把存档文件中的 `/data` **恢复到根目录**下，然后删除容器；
  4. 恢复后的数据就在 `vol_bck` 的 volume 中了。

##### 3.7.2 数据卷原理解读

- > [!note] **Docker 的 volume 的本质是容器中一个特殊的目录。**
- 在容器的创建过程中，Docker 会将**宿主机上的指定目录**（一个以 volume ID 为名称的目录，或者指定的宿主机目录）**挂载到容器中指定的目录**上，**这里使用的挂载方法是绑定挂载（bind mount）**，故挂载完成后的**宿主机目录和容器内的目标目录表现一致**。
- 接下来，在**处理完所有的 mount 操作之后**，Docker 只需要通过 **`chdir` 和 `pivot_root`** 切换进程的根目录到 **rootfs** 中，这样**容器内部进程就只能看见以 rootfs 为根的文件内容以及被 mount 到 rootfs 之下的各项目录了**。

> [!warning] 原文 OCR 错误
> 本小节把 rootfs 印成了 **"motfs""motfsS根"**，明显为排版/OCR 错误，按 **rootfs** 理解。

#### 3.8 Docker 网络管理

> [!abstract] 本节主线
> Docker 网络由独立的网络库 **libnetwork** 承载，其核心是 **CNM（Container Network Model）** 模型：用**沙盒 / 端点 / 网络**三个对象抽象容器网络，再由**驱动**去具体实现。默认驱动是 **bridge**（即 `docker0` + veth pair + NAT）。

##### 3.8.1 Docker 网络基础

**1. Docker 网络架构**

- 早在 **Docker 1.7 版本**中，网络部分代码就已经被**抽离并单独成为了 Docker 的网络库，即 libnetwork**。在此之后，**容器的网络模式也被抽象变成了统一接口的驱动**。
- 为了**标准化网络驱动的开发步骤**和支持多种网络驱动，Docker 公司在 libnetwork 中使用了 **CNM（Container Network Model）**。CNM 定义了**构建容器虚拟化网络的模型**，同时还提供了可以用于**开发多种网络驱动的标准化接口和组件**。

> [!info] 建议复习原书图表：第 3 章 - libnetwork 与 Docker daemon 及各网络驱动的关系图
> 一句话概括：**Docker daemon →（调用 API）→ libnetwork →（CNM）→ 沙盒/端点/网络 三组件 → 由 5 种内置驱动具体实现**。
> 核心结论是：**daemon 不直接碰网络实现，只通过 libnetwork 的 API 完成网络创建与管理**，这使得第三方网络方案（remote 驱动）可以无缝接入。

**CNM 的 3 个核心组件**

| 组件 | 定义 | 可实现为 | 数量关系 |
|---|---|---|---|
| **沙盒（sandbox）** | 包含了一个**容器网络栈**的信息；可以对容器的**接口、路由和 DNS 设置**等进行管理 | Linux **network namespace**、FreeBSD Jail 或类似机制 | **一个沙盒可以有多个端点和多个网络** |
| **端点（endpoint）** | 一个端点可以加入一个沙盒和一个网络 | **veth pair**、Open vSwitch 内部端口或相似设备 | **一个端点只可以属于一个网络并且只属于一个沙盒** |
| **网络（network）** | 一组可以**直接互相联通**的端点 | Linux **bridge**、VLAN 等 | 一个网络可以包含多个端点 |

**libnetwork 的 5 种内置驱动（对比表）**

| 驱动 | 机制 | 优点 | 缺点 / 限制 |
|---|---|---|---|
| **bridge**（**Docker 默认**） | libnetwork 将创建出来的容器连接到 **Docker 网桥**上 | 最常规，已能满足容器最基本的使用需求 | **与外界通信使用 NAT，增加了通信的复杂性**，复杂场景下使用有诸多限制 |
| **host** | **不为容器创建网络协议栈，即不会创建独立的 network namespace**；容器进程处于宿主机网络环境中，共用宿主机的网卡、IP 和端口。**容器的文件系统、进程列表等其他方面仍与宿主机隔离** | **很好地解决了容器与外界通信的地址转换问题，可直接使用宿主机 IP 通信，不存在虚拟化网络带来的额外性能负担** | **降低了容器与容器之间、容器与宿主机之间网络层面的隔离性，引起网络资源的竞争与冲突**。适用于**容器集群规模不大**的场景 |
| **overlay** | 采用 **IETF 标准的 VXLAN** 方式，并且是 VXLAN 中被普遍认为**最适合大规模云计算虚拟化环境的 SDN controller 模式** | 支持跨主机的大规模容器网络 | **需要一个额外的配置存储服务**（如 **Consul、etcd 或 ZooKeeper**），还需要在**启动 Docker daemon 时额外添加参数**指定配置存储服务地址 |
| **remote** | **并未做真正的网络服务实现**，而是**调用用户自行实现的网络驱动插件** | 使 libnetwork 实现**驱动的可插件化**，更好满足多种需求 | 用户需根据 libnetwork 提供的协议标准实现所要求的各个接口，并**向 Docker daemon 进行注册** |
| **null** | 容器**拥有自己的 network namespace，但不为容器进行任何网络配置** | **给了用户最大的自由度来自定义容器的网络环境** | 除了 network namespace 自带的 **loopback 网卡**外，**没有其他任何网卡、IP、路由等信息**，需要用户自行添加网卡、配置 IP；**不进行特定配置是无法正常使用的** |

**2. 一个 libnetwork 搭建过程的例子（bridge 驱动演示）**

> [!info] 建议复习原书图表：第 3 章 - 图 3-17（backend / frontend 双网络与 3 个容器）
> 一句话概括：**backend 与 frontend 两个网络互不联通**；container1、container3 各有一个端点分别加入两网，而 **container2 有两个端点，同时加入两个网络**，因此成为两网之间的"桥"。
> 核心结论是：**一个容器可以属于多个网络（多端点），而网络之间默认隔离**——这正是 CNM"沙盒可以有多个端点和多个网络"的实际体现。

**操作步骤**

1. 通过命令分别创建名为 **`backend`** 和 **`frontend`** 的两个网络。
2. 使用 **`docker network ls`** 查看这台主机上所有的 Docker 网络。
   - > [!warning] **除了刚创建的 backend 和 frontend 之外，还有 3 个网络**——这 3 个网络是 **Docker daemon 默认创建的，分别使用了 3 种不同的驱动**；**3 种内置的默认网络是无法使用 `docker network rm` 进行删除的**。
3. 创建 3 个容器，并把 container1 和 container2 加入 **backend** 网络、container3 加入 **frontend** 网络。
4. 连通性测试：
   - container1 与 container2 都在 backend 网络中 → **可以连通**；
   - container3 与 container2 不在同一个网络中 → **不能连通**。
5. 使用命令将 **container2 加入 frontend 网络**。
   - > [!note] **`docker network connect` 命令会在所连接的容器中创建新的网卡**，以完成其与所指定网络的连接。

**3. bridge 驱动实现机制分析 —— Docker0 网桥**

> [!info] 建议复习原书图表：第 3 章 - 图 3-18（Docker 默认 bridge 模式网络拓扑图）
> 一句话概括：宿主机创建 **`docker0` 网桥**，**以 veth pair 连接各容器的网络**，容器中的数据通过 **docker0 网桥转发到 eth0 网卡**上。
> 核心结论是：**容器出网 = 容器 eth0 → veth pair → docker0 网桥 →（NAT/路由）→ 宿主机物理网卡 eth0**；理解这张图就能解释"容器能访问外网、容器间能互访、但外部无法直接访问容器"三种现象。

**实证观察（含真实数值）**

1. 在一台**未经特殊网络配置的 Ubuntu** 机器上安装完 Docker 之后，宿主机上用 **`ifconfig`** 可以看到多了一块名为 **`docker0`** 的网卡，假设 IP 为 **`172.17.0.1/16`**。
   - 有了这块网卡，宿主机也会在**内核路由表上添加一条到达相应网络的静态路由**，可通过 **`route -n`** 查看。
2. 用 `docker run` 创建一个执行 shell（`/bin/bash`）的容器，假设名为 **con1**。在 con1 中可以看到**两块网卡 `lo` 和 `eth0`**：
   - `lo`：容器的回环网卡；
   - `eth0`：**容器与外界通信的网卡**，IP 为 **`172.17.0.2/16`，和宿主机上的网桥 docker0 在同一个网段**。
   - 查看 con1 的路由表可以发现：**con1 的默认网关正是宿主机的 docker0 网卡**。
   - 测试表明 con1 可以顺利访问外网和宿主机网络 → 说明 **con1 的 eth0 与宿主机的 docker0 是相互连通的**。
3. 在其他控制台窗口查看宿主机的网络设备，会发现**一块以 `veth` 开头的网卡**（例：`vethXXXX`），是 veth 设备。
   - > [!note] **veth pair 总是成对出现的**，常用来连接两个 network namespace——那么**另一个就是 Docker 容器 con1 中的 eth0**。既然 con1 的 eth0 与 docker0 相连，那么**宿主机侧的 vethXXXX 也应该是与 docker0 相连的**。

> [!warning] 原文 OCR / 排版错误与截断
> - 本节多处把容器名 "con1" 的 "1"、网卡名 "eth0" 的 "0" 印错（如 "etho"、"containers"），按 **con1 / eth0** 理解。
> - **第 3 章语料在 3.8.1"bridge 驱动实现机制分析"处结束**，后续的 iptables 规则、容器端口映射、DNS/`/etc/hosts` 配置、跨主机网络与 **pipework** 等内容**在本批语料中不存在**，本笔记未编造。建议回到原书补全 3.8 剩余部分。

> [!question] 自测
> 1. "registry 是 repository 的集合，repository 是镜像的集合"——能举出 `ubuntu`、`ubuntu:14.04` 的例子说明吗？
> 2. `docker export/import` 与 `docker save/load` 的本质区别是什么？哪个能回滚历史层？
> 3. Docker 1.10 前后 layer 元数据管理的最大变化是什么？`chainID` 由什么计算而来？
> 4. 6 种存储驱动里哪一个不支持写时复制？Linux 下驱动优先级列表的顺序是什么？
> 5. aufs 删除一个位于只读层的文件时，为什么不能真删？whiteout 文件起什么作用？
> 6. devicemapper 的 CoW 发生在什么级别？与 aufs 有何不同？
> 7. 容器文件系统到底有几层？init 层（`mountID-init`）存什么？会被 commit 吗？
> 8. Dockerfile 里 `VOLUME` 之后的修改为什么不生效？正确的初始化方式有哪些？
> 9. CNM 的三个组件是什么？"一个端点只可以属于一个网络并且只属于一个沙盒"——那么容器如何加入多个网络？
> 10. host 驱动为什么不创建 network namespace？它的代价是什么？
> 11. bridge 模式下，容器 eth0 的 IP 与 docker0 的 IP 是什么关系？默认网关是谁？

---

### 第4章 Docker 高级实践技巧

> [!abstract] 本章主线
> 从第 3 章的"原理"切换到"**怎么用好**"：4.1 先建立**容器化思维**（容器=进程，所以不备份容器、不装 sshd）；4.2 解决**跨主机容器网络**（network namespace 实操 + **pipework** + 桥接/直接路由）；4.3 给出 **Dockerfile 指令全解与最佳实践**；4.4 给出**容器监控**的三个维度与六个命令；4.5 引入容器云的基石——**[[etcd]] 高可用配置中心**（场景 + 架构 + Raft + 存储 + API）。

> [!warning] 语料范围说明
> 第 4 章语料覆盖 **4.1 ~ 4.5.2**，在 4.5.2 的"etcd 的 API 一览"处结束。用户任务描述中提及的 **Docker Registry / 镜像仓库搭建、**SkyDNS**、[[Kubernetes]] 集群部署、Fleet 部署**等内容在**本章语料中不存在**（部分出现在第 6 章语料中），本笔记不臆造。

#### 4.1 容器化思维

> [!note] 核心命题
> **当理解了容器实际上是一个进程，那么就不需要去备份一个容器了**，而是应该**把需要备份的数据放在容器外挂的 volume 里或者数据库里**。
> 从技术角度理解**容器化思维**，就是要意识到：**容器的本质是一个进程，以及运行该进程所需要的各种依赖。**

##### 4.1.1 SSH 服务器的替代方案

> [!question] 灵魂拷问
> 当用户知道容器实际上是一个进程，**还会在进程里启动一个 SSH 服务器吗**？显然不会 → 那么自然**不需要考虑 sshd 的配置问题**。

- `docker exec` 命令**可以在已运行的容器中执行想要的命令，并得到反馈的结果**，实际上**可以解决大部分需要 ssh 进入容器的问题**：

```bash
sudo docker exec -it <containerName> bash
```

**对于"进入容器修改配置文件"的需求，按使用频率二分处理：**

| 场景 | 正确处理 |
|---|---|
| 需要**长期使用**这份配置文件 | **它应该被集成到镜像中** |
| 需要**经常修改**这份配置文件 | **应该使用 Docker 数据卷共享这份配置** |

##### 4.1.2 Docker 内应用日志管理方案

**现状（Docker 日志管理的 4 个弱点）**

1. 每个运行在容器内应用的日志输出**统一保存在宿主机的 `/var/log` 目录下，文件夹以容器 ID 命名**；
2. Docker **仅将应用的 `stdout` 和 `stderr` 两个日志输出**通过通道重定向到 `/var/log` 下；
3. **Docker 以 JSON 消息记录每一行日志** → 将导致**文件增长过快，从而超过主机磁盘限额**；
4. **日志没有自动切分功能**，`docker logs` 命令返回的日志记录**也过于冗长**。

**3 种主流方案（按日志处理工具安装的位置分类）**

| 方案 | 做法 | 优点 / 代价 | 典型代表 |
|---|---|---|---|
| **在容器内收集** | 除了正在运行的应用程序外，**每个容器设置一个日志收集进程** | **需要定制 Docker 镜像** | **baseimage-docker** 项目，它使用 **runit** 连同 **syslog** 提供了这方面的日志收集方案示例 |
| **在容器外收集** | 在**宿主机上运行一个单独收集日志的代理**，收集所有容器的日志。容器有一个**从该宿主机挂载的 volume 卷**，它们把日志记录在挂载卷中，由代理进程接收 | 也可以使用代理直接处理存储在 `/var/log` 目录下的容器日志 | **Fluentd** 项目 |
| **在专用容器中收集** | 这是"在宿主机上运行代理收集日志"的**变种**方案。该收集代理**同样运行在一个容器中**，并且**该容器的卷使用 `docker run` 的 `--volumes-from` 选项被绑定给所有应用程序容器** | 兼具隔离性与集中管理 | — |

> [!warning] 原文 OCR 错误
> 原文"它使用 **rnnit** 连同 syslog"中的 rnnit 应为 **runit**（一个 Unix 初始化/进程管理工具）。

#### 4.2 Docker 高级网络实践

> [!note] 4 种网络驱动的现实评价（原文给出的取舍）
>
> | 驱动 | 评价 |
> |---|---|
> | **host** | 让容器与宿主机**共用同一个网络栈**，这么做**看似解决了网络问题，可实际上并未使用 network namespace 的隔离，缺乏安全性** |
> | **bridge**（Docker 默认） | **容器没有对外 IP，只能通过 NAT 来实现对外通信**。这种方式**不能解决跨主机容器间直接通信的问题**，难以满足复杂场景下的需求 |
> | **overlay** | 可以用于支持**跨主机的网络通信**，但**必须要配合 Swarm 进行配置和使用**才能实现跨主机的网络通信 |
> | **null** | **实际上不进行任何网络设置** |

> [!warning] 驱动数量的口径再次不一致
> 4.2 说"Docker 中 libnetwork 提供的 **4 种**驱动"（host / bridge / overlay / null），而 3.8.1 明确说 **内置 5 种驱动**（多一个 **remote** 插件驱动）。原文两处不一致，此处如实标注；**remote 的存在是 libnetwork 可插件化的关键**，不应遗漏。

##### 4.2.1 玩转 Linux network namespace

**如何使用 `ip` 命令来配置管理 network namespace（4 个主题）**

1. 使用 **`ip netns`** 命令操作 network namespace；
2. 使用 **`ip`** 命令为 network namespace 配置网卡；
3. 将**两个 network namespace 连接起来**；
4. 使用 `ip` 命令**配置 Docker 容器网络**——当用默认网络模式（**bridge 模式**）启动一个 Docker 容器时。

> [!warning] 原文缺失
> 本节在语料中**只有上面 4 条提纲，具体 `ip netns add` / `ip link set` / `ip netns exec` 等命令与输出示例均未保留**。按标准做法补记框架（**非原文**）：
> ```bash
> ip netns add <name>                       # 创建 netns
> ip netns list                             # 列出
> ip netns exec <name> <cmd>                # 在 netns 中执行命令
> ip link add veth0 type veth peer name veth1   # 创建 veth pair
> ip link set veth1 netns <name>            # 一端移入 netns
> ip netns exec <name> ip addr add ...      # 配置 IP
> ip netns exec <name> ip link set veth1 up # 启动
> ```
> 回原书核对具体命令与参数。

##### 4.2.2 pipework 原理解析

> [!note] 目标与思路
> 为了方便各节点之间以及各节点和本地主机之间的通信，一个简单的做法就是**将 Docker 容器网络配置到本地主机网络的网段中**。
> **容器和主机应该处在一个二层网络中。** 在虚拟场景下，**虚拟网桥**可以将容器连在一个二层网络中——**只要将主机的网卡桥接到虚拟网桥中，就能将容器和主机的网络连接起来**。构建完拓扑结构后，**只需再给 Docker 容器分配一个本地局域网 IP 就大功告成了**。

**实例（含真实数值）**

- 本地网络：**`10.10.103.0/24`**，网关：**`10.10.103.254`**
- 有一台 IP 地址为 **`10.10.103.91/24`** 的主机（网卡为 **eth0**）
- 要在这台主机上启动一个名为 **`test1`** 的 Docker 容器，并给它配置 IP 为 **`10.10.103.95/24`**
- > [!tip] **由于并不需要 Docker 提供的网络，所以用 `--net=none` 参数来启动容器。**

**pipework 的定位**

> [!note] **配置 Docker 容器的网络是相当烦琐的，可以用工具简化该过程——这就是 **pipework** 工具。**

##### 4.2.3 pipework 跨主机通信

> [!note] 问题陈述
> 如果将 Docker 容器应用在**大规模集群**环境中，不可避免地会遭遇 **Docker 容器跨主机通信**的问题。
> 在当前 Docker 默认网络环境下，**单台主机上的 Docker 容器可以通过 `docker0` 网桥直接通信**，但在集群中这种配置不方便。
> **如果能使 Docker 容器之间直接使用本身 IP 地址进行通信，很多问题便会自然化解。**

两种实现方法：**桥接** 与 **直接路由**。

**方法一：桥接**

- 做法：把**同一个局域网中不同主机上的 Docker 容器都配置在主机网络环境中**，它们之间可以直接通信。
- > [!warning] 但这么做可能会出现 3 个问题：
> 1. **Docker 容器占用主机网络的 IP 地址**；
> 2. **大量 Docker 容器可能引起广播风暴，导致主机所在网络性能的下降**；
> 3. **Docker 容器连在主机网络中可能引起安全问题**。
- **改进方案**：最好还是将容器网络与主机网络**分离开**。为了隔离，需要**额外使用一块网卡桥接 Docker 容器**。思路与采用一块网卡时一样：**在所有主机上用虚拟网桥将本机的 Docker 容器连接起来，然后将一块网卡加入到虚拟网桥中，使所有主机上的虚拟网桥级联在一起**——这样，不同主机上的 Docker 容器也就**如同连在了一个大的逻辑交换机上**。
- **IP 冲突问题的两种解法**：

| 方法 | 做法 | 评价 |
|---|---|---|
| ① | 使用 **pipework 为每一个容器分配一个不同的 IP**，而不使用 Docker daemon 分配的 IP | **此种方法相当烦琐** |
| ②（**一般采用**） | 为**每一台主机上的 Docker daemon 指定不同的 `--fixed-cidr` 参数**，将不同主机上的 Docker 容器的地址**限定在不同的网段**中 | 简洁、可规模化 |

> [!info] 建议复习原书图表：第 4 章 - 双网卡桥接跨主机通信拓扑图（host1 / host2）
> 一句话概括：两台 Ubuntu 主机 **host1 / host2**，每台有 **eth0 与 eth1 两块网卡**；**eth0 作为主机主网卡**连在局域网中（IP 分别为 **`10.10.103.91/24`** 与 **`10.10.103.92/24`**），**eth1 用来桥接不同主机上的 Docker 容器，因此 eth1 不需要配置 IP**。
> 核心结论是：**用一块"无 IP 的专用网卡 + 虚拟网桥"把容器网络与主机网络在物理上分离**，既解决了容器跨主机二层互通，又避免了容器抢占主机网络 IP 与广播风暴。

**方法二：直接路由**

- 桥接方式是将所有主机上的 Docker 容器放在**一个二层网络**中，它们之间的通信**由交换机直接转发，不通过路由器**。
- 另一种跨主机通信的方式是通过**在主机中添加静态路由**实现的：
  - 有两台主机 **host1** 和 **host2**，两主机上的 Docker 容器是**两个独立的二层网络**；
  - 将 **con1 发往 con2 的数据流先转发到主机 host2 上，再由 host2 转发到其上的 Docker 容器中**；反之亦然。

> [!tip] 两种跨主机方案的本质区别
> **桥接 = 二层打通（所有容器在同一个大二层，交换机转发）**；**直接路由 = 三层打通（各主机容器网段独立，靠静态路由跨机转发）**。前者配置简单但怕广播风暴，后者需要维护路由表但隔离性更好。

#### 4.3 Dockerfile 最佳实践

> [!abstract] 本节主线
> **Dockerfile 是 Docker 用来构建镜像的文本文件，包含自定义的指令和格式**，可以通过 `docker build` 命令从 Dockerfile 中构建镜像。本节 = **构建机制（上下文 / 分层 / 缓存）** + **指令全解** + **实践心得**。

##### 4.3.1 Dockerfile 的使用

**`docker build` 命令与镜像构建过程**

1. **构建上下文（context）的 3 种来源**：`docker build` 命令的参数有 **3 种类型**——**`PATH`、`-`、`URL`**，表示构建上下文的 3 种来源。
   - 构建上下文是指**传入 `docker build` 命令的所有文件**。一般情况下，将**本地主机的一个包含 Dockerfile 的目录中的所有内容作为上下文**。
   - 上下文通过 `docker build` 命令**传入到 Docker daemon** 后，便开始按照 Dockerfile 中的内容构造镜像。
2. **分层构建语义**：Dockerfile 描述了组装镜像的步骤，**其中每条指令都是单独执行的**。除了 `FROM` 指令，其他每一条指令都会**在上一条指令所生成镜像的基础上执行，执行完后会生成一个新的镜像层**，新的镜像层覆盖在原来的镜像之上从而形成了新的镜像。**Dockerfile 所生成的最终镜像就是在基础镜像上面叠加一层层的镜像层组建的**。
3. **缓存机制（重点）**：

> [!note] Docker 缓存的三条规则
> - Docker daemon 会**缓存构建过程中的中间镜像**。当从一个已在缓存中的基础镜像开始构建新镜像时，会将 **Dockerfile 中的下一条指令和基础镜像的所有子镜像做比较**，如果有一个子镜像是**由相同的指令生成的**，则**命中缓存**，直接使用该镜像，而不用再生成一个新的镜像。
> - **`COPY` 和 `ADD` 指令与其他指令稍有不同**：其他指令**只对比生成镜像的指令字符串是否相同**；`ADD` 和 `COPY` 指令**除了对比指令字符串，还要对比容器中的文件内容和 ADD、COPY 所添加的文件内容是否相同**。
> - **一旦缓存失效，则后续的指令都将生成新的镜像，而不再使用缓存**。

**Dockerfile 指令**

**基本格式与通则**

```dockerfile
#Comment
INSTRUCTION arguments
```

- 指令（INSTRUCTION）**不区分大小写**，但为了与参数区分，**推荐大写**。
- Docker **顺序执行** Dockerfile 中的指令，**第一条指令必须是 `FROM`**，它用于指定构建镜像的**基础镜像**。
- **以 `#` 开头的行是注释**，而**在其他位置出现的 `#` 会被当成参数**。

**① `ENV`**

- `ENV` 指令可以为镜像创建出来的容器**声明环境变量**。
- 在 Dockerfile 中，`ENV` 声明的环境变量**会被后面的特定指令解释使用**，这些指令是：**`ENV`、`ADD`、`COPY`、`WORKDIR`、`EXPOSE`、`VOLUME`、`USER`**。
- 使用格式为 **`$variable_name`** 或 **`${variable_name}`**。
- 在变量前面添加斜杠 `\` 可以转义，如 **`\$foo`** 或 **`\${foo}`** 将会被分别转换为 **`$foo`** 和 **`${foo}`**，而不是环境变量所保存的值。
- > [!warning] **`ONBUILD` 指令不支持环境替换。**

**② `FROM`**

- 功能是为**后面的指令提供基础镜像**，因此**一个有效的 Dockerfile 必须以 `FROM` 作为第一条非注释指令**。
- 基础镜像可以选择任何有效的镜像。
- > [!note] **在一个 Dockerfile 中，`FROM` 指令可以出现多次，这样会构建多个镜像**。在每个镜像创建完成后，Docker 命令行界面会**输出该镜像的 ID**。
- 若 `FROM` 指令中参数 **tag 为空，则 tag 默认是 `latest`**；若参数 image 或 tag 指定的镜像不存在，则**返回错误**。

**③ `COPY`**

- 复制 `<src>` 所指向的文件或目录，将它添加到新镜像中，复制的文件或目录在镜像中的路径是 `<dest>`。
- `<src>` 所指定的源**可以有多个，但必须在上下文中，即必须是上下文根目录的相对路径**。
- > [!warning] **不能使用形如 `COPY ../something /something` 这样的指令**（不能跳出上下文）。
- `<src>` **可以使用通配符**，例如 `COPY hom* /mydir/` 表示添加所有以 "hom" 开头的文件到 `/mydir/` 中。
- `<dest>` 可以是文件或目录，但**必须是目标镜像中的绝对路径，或者相对于 `WORKDIR` 的相对路径**（WORKDIR 即 Dockerfile 中 WORKDIR 指令指定的路径，用来为其他指令设置工作目录）。
- **若 `<dest>` 以 `/` 结尾则其指向的是目录；否则指向文件。`<src>` 同理。**
- **当 `<src>` 指定多个源时，`<dest>` 必须是目录**。
- 如果 `<dest>` 不存在，则**路径中不存在的目录会被创建**。

**④ `ADD`**

`ADD` 与 `COPY` 在功能上很相似，都支持复制本地文件到镜像，但 `ADD` 还支持其他功能：

| 额外能力 | 说明 |
|---|---|
| **URL 源** | `<src>` 可以是一个**指向网络文件的 URL**。此时若 `<dest>` 指向一个目录，则 **URL 必须是完全路径**，这样可以获得该网络文件的文件名 `filename`，该文件会被复制添加到 **`<dest>/<filename>`**。例如 `ADD http://example.com/foobar /` 会创建文件 `/foobar` |
| **自动解压** | `<src>` 还可以指向一个**本地压缩归档文件**，该文件**在复制到容器中时会被解压提取**，如 `ADD example.tar.xz /` |

> [!warning] 两个关键限制
> 1. **若 URL 中的文件为归档文件，则不会被解压提取**（只有本地归档文件才自动解压）。
> 2. **一般推荐使用 `COPY`**，因为 `COPY` **只支持本地文件，相比 `ADD` 而言，它更透明**。

**⑤ `RUN`**

```dockerfile
RUN <command>                              # shell 格式
RUN ["executable", "param1", "param2"]     # exec 格式（推荐格式）
```

- `RUN` 会在**前一条命令创建出的镜像的基础上创建一个容器**，并在容器中运行命令，**在命令结束运行后提交容器为新镜像**，新镜像被 Dockerfile 中的下一条指令使用。
- **两种格式的运行方式差异**：

| 格式 | 运行方式 | 环境变量替换 |
|---|---|---|
| **shell 格式** | 命令通过 **`/bin/sh -c`** 运行 | ✅ 会替换 |
| **exec 格式** | 命令**直接运行**，容器**不调用 shell 程序**（即容器中没有 shell 程序） | ❌ **不会替换** |

- > [!warning] exec 格式的两个坑
> 1. exec 格式中的参数**会当成 JSON 数组被 Docker 解析，故必须使用双引号而不能使用单引号**。
> 2. 因为 exec 格式不在 shell 中执行，所以**环境变量的参数不会被替换**——例如执行 `CMD ["echo","$HOME"]` 时，`$HOME` **不会做变量替换**。
> 3. 如果希望运行 shell 程序，指令可以写成 **`CMD ["sh","echo","$HOME"]`**。

**⑥ `CMD`**

```dockerfile
CMD <command>                          # shell 格式
CMD ["executable", "param1", "param2"] # exec 格式（推荐格式）
CMD ["PARAM1", "PARAM2"]               # 为 ENTRYPOINT 指令提供参数
```

- `CMD` 提供**容器运行时的默认值**，这些默认值可以是一条指令，也可以是一些参数。
- > [!warning] **一个 Dockerfile 中可以有多条 `CMD` 指令，但只有最后一条 `CMD` 指令有效。**
- `CMD ["param1","param2"]` 格式是在 **CMD 与 ENTRYPOINT 配合**时使用的，CMD 指令中的参数**会添加到 ENTRYPOINT 指令中**。
- 使用 shell 和 exec 格式时，命令在容器中的运行方式与 `RUN` 相同。**不同在于**：
  - **`RUN` 在构建镜像时执行命令，并生成新的镜像**；
  - **`CMD` 在构建镜像时并不执行任何命令，而是在容器启动时默认将 CMD 指令作为第一条执行的命令**。
- > [!note] **如果用户在命令行运行 `docker run` 命令时指定了命令参数，则会覆盖 `CMD` 指令中的命令。**

**⑦ `ENTRYPOINT`**

```dockerfile
ENTRYPOINT <command>                          # shell 格式
ENTRYPOINT ["executable", "param1", "param2"] # exec 格式（推荐格式）
```

- 与 `CMD` 类似，都可以让容器在每次启动时执行相同的命令，但有不同。
- > [!warning] **一个 Dockerfile 中可以有多条 `ENTRYPOINT`，但只有最后一条有效。**
- > [!warning] **shell 格式的 ENTRYPOINT 有严重副作用（必考）**：
> 当使用 shell 格式时，`ENTRYPOINT` **会忽略任何 `CMD` 指令和 `docker run` 命令的参数**，并且**会运行在 `/bin/sh -c` 中**。这意味着：
> - **ENTRYPOINT 指令进程为 `/bin/sh -c` 的子进程**；
> - **进程在容器中的 PID 将不是 1**；
> - **且不能接受 Unix 信号**——即当使用 **`docker stop <container>`** 命令时，**命令进程接收不到 SIGTERM 信号**。
>
> → 因此**推荐使用 exec 格式**。使用此格式时，**`docker run` 传入的命令参数会覆盖 `CMD` 指令的内容并且附加到 `ENTRYPOINT` 指令的参数中**。

> [!note] CMD vs ENTRYPOINT 一句话总结
> - **`CMD` 可以是参数，也可以是指令；`ENTRYPOINT` 只能是命令**；
> - **`docker run` 提供的运行命令参数可以覆盖 `CMD`，但不能覆盖 `ENTRYPOINT`**（而是追加为 ENTRYPOINT 的参数）。

**⑧ `ONBUILD`**

```dockerfile
ONBUILD [INSTRUCTION]
```

- 功能是**添加一个将来执行的触发器指令到镜像中**。当**该镜像作为 `FROM` 指令的参数**时，这些触发器指令就会**在 `FROM` 指令执行时加入到构建过程中**。
- > [!warning] 限制：尽管**任何指令都可以注册成一个触发器指令**，但 **`ONBUILD` 指令中不能包含 `ONBUILD` 指令**，并且**不会触发 `FROM` 和 `MAINTAINER` 指令**。
- **为什么需要它（典型场景）**：当需要制作一个**基础镜像来构建其他镜像**时很有用。例如要构建一个**可重复使用的 Python 环境镜像**：
  - 它可能需要**将应用源代码加入到一个指定目录中**，还可能需要**执行一个构建脚本**；
  - 但此时**不能仅仅调用 `ADD` 和 `RUN`**，因为**现在还不能访问应用源代码，并且不同应用的源代码是不同的**；
  - 也**不能简单地提供一个 Dockerfile 模板给应用开发者**——它与特定应用代码耦合，会引发**低效、易错、难以更新**等问题；
  - **解决方案**：使用 `ONBUILD` 注册触发器指令，利用 `ONBUILD` 构建一个**语言栈镜像**，该镜像**可以构建任何用该语言编写的用户软件的镜像**。

**`ONBUILD` 的具体执行步骤（3 步）**

1. 在构建过程中，**`ONBUILD` 指令会添加到触发器指令镜像元数据中**。**这些触发器指令不会在当前构建过程中执行**。
2. 在构建过程最后，**触发器指令会被存储在镜像详情中，其主键是 `OnBuild`**，可以使用 **`docker inspect`** 命令查看。
3. 之后该镜像可能作为其他 Dockerfile 中 `FROM` 指令的参数。在构建过程中，**`FROM` 指令会寻找 `ONBUILD` 触发器指令，并且会以它们注册的顺序执行**：
   - **若有触发器指令执行失败，则 `FROM` 指令被中止，并返回失败**；
   - 若所有触发器指令执行成功，则 `FROM` 指令完成并继续执行下面的指令；
   - > [!note] **在镜像构建完成后，触发器指令会被清除，不会被子孙镜像继承。**

##### 4.3.2 Dockerfile 实践心得（8 条）

**1. 使用标签**

```bash
docker build -t="ruby:2.0-onbuild"
```

易读的镜像标签可以帮助了解镜像的功能。

**2. 谨慎选择基础镜像**

- 选择基础镜像时，**尽量选择当前官方镜像库中的镜像**。
- > [!note] 目前 Linux 镜像大小关系：**`busybox` < `debian` < `centos` < `Ubuntu`**
- **相比 Ubuntu 镜像，更推荐使用 Debian 镜像**——因为它**非常轻量级（目前其大小是在 100MB 以下）**，并且**仍然是一个完整的发布版本**。
- **`FROM` 指令应该包含参数 tag**，如使用 **`FROM debian:jessie`** 而不是 `FROM debian`。

**3. 充分利用缓存**

- Docker daemon 会**顺序执行** Dockerfile 中的指令，而且**一旦缓存失效，后续命令将不能使用缓存**。
- 为了有效利用缓存，需要**保证指令的连续性**，尽量**将所有 Dockerfile 文件中相同的部分都放在前面，而将不同的部分放在后面**。

**4. 正确使用 `ADD` 与 `COPY` 指令**

- 当在 Dockerfile 中的**不同部分需要用到不同的文件**时，**不要一次性地将这些文件都添加到镜像中去，而是在需要时逐个添加**——这样也有利于充分利用缓存。
- > [!warning] **考虑到镜像大小的问题，使用 `ADD` 指令去获取远程 URL 中的压缩包不是推荐的做法。应该使用 `RUN wget` 或 `RUN curl` 代替。** 这样可以**删除解压后不再需要的文件，并且不需要在镜像中再添加一层**。

**5. `RUN` 指令的注意事项**

- 在使用比较长的 `RUN` 指令时可以使用**反斜杠 `\` 分隔多行**。
- > [!warning] 原文自相矛盾（显式标注）
> 原文写道："**不要在一行中单独使用指令 `RUN apt-get update`**。当软件源更新后，这样做会引起缓存问题，导致 `RUN apt-get install` 指令运行失败。所以，**`RUN apt-get update` 和 `RUN apt-get install` 不应该写在同一行**，如 `RUN apt-get update && apt-get install -y package-bar package-foo package-baz`"
> → **这句话自相矛盾**：结论说"不应该写在同一行"，但紧接着给出的示例恰恰是**用 `&&` 把两者写在同一行**。结合上下文语义（"不要单独使用 apt-get update"，否则 update 层命中缓存而 install 层用旧源），**正确做法应当是把二者写在**`&&`**连接的**`RUN`**中**。原文"不应写在同一行"应为笔误，此处如实标注。
- **避免使用指令 `RUN apt-get upgrade` 和 `RUN apt-get dist-upgrade`**。因为**在一个无特权的容器中，一些必要的包会更新失败**。如果需要更新一个包（如 foo），直接使用 **`RUN apt-get install -y foo`**。
- > [!note] 不要害怕层数多
> 在 Docker 的核心概念中，**提交镜像是廉价的，镜像之间有层级关系，像一颗树**。不要害怕镜像的层数过多，我们**可以在任一层创建一个容器**。因此，**不要将所有的命令写在一个 `RUN` 指令中**。**`RUN` 指令分层符合 Docker 的核心概念，这很像源码控制。**

**6. `CMD` 和 `ENTRYPOINT` 指令的推荐组合**

- 推荐**二者结合使用**：**使用 exec 格式的 `ENTRYPOINT` 设置固定的默认命令和参数，然后使用 `CMD` 指令设置可变的参数**。
- 具体做法：用 **entrypoint 的中括号（exec）形式**作为 docker 容器启动以后的默认执行命令，**里面放的是不变的部分**；**可变部分（比如命令参数）使用 `CMD` 的形式提供默认版本**，也就是 **`run` 里面没有任何参数时使用的默认参数**。
- **如果想用默认参数，就直接 `run`；否则想用其他参数，就在 `run` 里面加参数。**

**7. 不要在 Dockerfile 中做端口映射**

- Docker 的两个核心概念是**可重复性**和**可移植性**，**镜像应该可以在任何主机上运行多次**。
- 使用 Dockerfile 的 **`EXPOSE`** 指令，虽然可以将容器端口映射到主机端口上，但**会破坏 Docker 的可移植性**。
- → **端口映射应在 `docker run` 命令中用 `-p` 参数指定。**

**8. 使用 Dockerfile 共享 Docker 镜像**

- **若要共享镜像，只需共享 Dockerfile 文件即可**（优点原文未逐条展开，语料止于此）。

#### 4.4 Docker 容器的监控手段

##### 4.4.1 Docker 容器监控维度

| 维度 | 定位 | 可监控内容 |
|---|---|---|
| **主机维度** | 对于 Docker 的容器监控，**主要以容器级别的监控指标为主** | 主机的 **CPU 情况和使用量**、**内存情况和使用量**、**主机上的本地镜像情况**、**主机上的容器运行情况** |
| **镜像维度** | 镜像的相关信息一般为**静态信息**，可以反映出主机上用于构建容器的镜像的基础情况，**以便从底层来掌握和优化主机上的容器** | **镜像的基本信息**（总数量、ID、名称、版本、大小等）、**镜像与容器的对应关系**、**镜像构建的历史信息（层级的依赖信息）** |
| **容器维度** | 作为**应用的直接载体**，使用者需要对容器的各类信息进行**实时监控**，以保证应用的正常运行 | **容器的基本信息**、**容器的运行状态**、**容器的用量信息** |

> [!note] 为什么容器监控指标容易拿到
> **Docker 在底层使用了 Linux 内核提供的资源机制 **namespace** 和 **cgroups**，以此来支持容器的运行。通过这些机制，我们可以很方便地获取容器的各项监控指标。**

##### 4.4.2 容器监控命令

| 命令 | 作用 | 关键细节 |
|---|---|---|
| **`docker ps`** | 查看当前主机上的容器信息 | 包括**容器 ID、镜像名、容器启动执行命令、创建时间、状态、端口信息和容器名**。**默认只列出当前正在运行的容器**，用 **`-a`** 列出**包括已停止的所有容器**。一般用于**查找容器的 ID**，以便查看特定容器的具体信息 |
| **`docker images`** | 查看当前主机上的镜像信息 | 包括**镜像所属的库、标签、ID、创建时间和实际大小**。**默认只会列出所有顶层镜像**，用 **`-a`** 查看**所有中间层的镜像** |
| **`docker stats`** | **专门用于容器状态信息的统计** | 有配套 API：**`GET /containers/(id)/stats`**。可实时监控启动中容器的运行情况，包括 **CPU、内存、块设备 I/O 和网络 I/O**，信息**定期刷新** |
| **`docker inspect`** | 查看**镜像或容器的底层详细信息** | 了解完整构建信息，包括**基础配置、主机配置、网络设置、状态信息**。可通过 **`-f` 参数**设定输出格式（取特定信息） |
| **`docker top`** | 查看**正在运行的容器中的进程**的运行情况 | 使用户在**没有通过 `/bin/bash` 终端与容器交互时**也能查看容器内进程信息，包括**进程号、父进程号、命令**等 |
| **`docker port`** | 用途较为特定化 | **查看容器与主机之间的端口映射关系信息** |

> [!warning] `docker stats` 的两个限制
> 1. **`docker stats` 命令目前只有在选用 `libcontainer` 作为执行驱动时才可以使用。**
> 2. **`docker stats` 命令显示的容器的资源使用情况有限，通过使用 stats API 可以查看更多详细信息。**

#### 4.5 容器化应用构建的基础：高可用配置中心

> [!abstract] 本节主线
> 容器云离不开一个强一致的配置中心。[[etcd]] 就是这一角色：它不只是键值存储，**更是"用于配置共享和服务发现"的高可用键值存储**。

##### 4.5.1 etcd 经典应用场景

**etcd 是什么（官方定义的后半句才是重点）**

> [!note] 很多人对这个问题的第一反应可能是"它是一个键值存储仓库"，**却没有重视官方定义的后半句：用于配置共享和服务发现**。
> 官方定义原文：***A highly-available key value store for shared configuration and service discovery.***

**etcd 的 4 个特点**

| 特点 | 说明 |
|---|---|
| **简单** | 基于 **HTTP + JSON 的 API**，用 **`curl` 命令**就可以轻松使用 |
| **安全** | 可选 **SSL 客户认证机制** |
| **快速** | **每个实例每秒支持一千次写操作** |
| **可信** | 使用 **Raft 算法**充分实现了分布式 |

> [!warning] etcd 的数据定位（容易被误用）
> etcd 主要解决的是分布式系统中**数据一致性**的问题。分布式系统中的数据分为**控制数据**和**应用数据**。
> **etcd 处理的数据默认为控制数据**；对于**应用数据，它只推荐处理数据量很小但更新访问频繁的情况**。

**场景一：服务发现（Service Discovery）**

- 定义：**在同一个分布式集群中的进程或服务，互相感知并建立连接，这就是服务发现**。从本质上说，服务发现就是想要了解**集群中是否有进程在监听 UDP 或 TCP 端口**，并且**通过对应的字符串（名字）信息就可以进行查找和连接**。
- **三大支柱，缺一不可**：

| 支柱 | etcd 的对应能力 |
|---|---|
| ① 一个**强一致性、高可用的服务存储目录** | **基于 Raft 算法的 etcd 天生就是这样**一个强一致性、高可用的服务存储目录 |
| ② 一种**注册服务和监控服务健康状态**的机制 | 用户可以在 etcd 中注册服务，并且对注册的服务设置 **key TTL**，**定时保持服务的心跳**以达到监控健康状态的效果 |
| ③ 一种**查找和连接服务**的机制 | 在 etcd 指定的主题下注册的服务也能在对应的主题下被查找到。为了确保连接，**可以在每个服务机器上都部署一个 Proxy 模式的 etcd**，这样就可以确保能访问 etcd 集群的服务都能互相连接 |

- **两个具体应用**：
  1. **微服务协同工作架构中，服务动态添加**。随着 Docker 容器的流行，多种微服务共同协作构成一个功能相对强大的架构的案例越来越多，透明化地动态添加这些服务的需求也日益强烈。通过服务发现机制，**在 etcd 中注册某个服务名字的目录，在该目录下存储可用的服务节点的 IP**；在使用服务的过程中，只要从服务目录下查找可用的服务节点使用即可。
  2. **PaaS 平台中应用多实例与实例故障重启透明化**。PaaS 平台中的应用一般都有多个实例，通过域名不仅可以透明地对多个实例进行访问，还可以实现负载均衡。但是**应用的某个实例随时都有可能故障重启**，这时就需要**动态地配置域名解析（路由）中的信息**——**通过 etcd 的服务发现功能就可以轻松解决这个动态配置的问题**。

> [!warning] 原文缺失
> **场景二"消息发布与订阅"、场景三"负载均衡"在本章语料中只有标题，内容未展开**，本笔记不臆造。

**场景四：分布式通知与协调**

- 使用了 etcd 中的 **Watcher 机制**，通过**注册与异步通知机制**，实现分布式环境下不同系统之间的通知与协调，从而**对数据变更进行实时处理**。
- 具体实现方式：**不同系统都在 etcd 上对同一个目录进行注册，同时设置 Watcher 监控该目录的变化**；当某个系统更新了 etcd 的目录，那么设置了 Watcher 的系统就会收到通知，并作出相应处理。
- **三种典型用法**：

| 用法 | 做法 |
|---|---|
| **低耦合的心跳检测** | 检测系统和被检测系统**通过 etcd 上某个目录关联而非直接关联**起来，这样**可以大大减少系统的耦合性** |
| **系统调度** | 某系统由**控制台**和**推送系统**两部分组成。管理人员在控制台做的操作，**实际上只需要修改 etcd 上某些目录节点的状态**，etcd 就会自动**把这些变化通知给注册了 Watcher 的推送系统客户端**，推送系统再作出相应的推送任务 |
| **工作汇报** | 任务分发系统在子任务启动后，**到 etcd 注册一个临时工作目录**，并且**定时将自己的进度进行汇报**（即将进度写入到这个临时目录），这样任务管理者就能够实时知道任务进度 |

**场景五：分布式锁与竞选**

etcd 使用 Raft 算法保持了数据的强一致性。**锁服务有两种使用方式**：

| 方式 | 机制 |
|---|---|
| **保持独占** | 即**所有试图获取锁的用户最终只有一个可以得到**。etcd 为此提供了一套实现分布式锁**原子操作 `CAS`（CompareAndSwap）** 的 API。**通过设置 `prevExist` 值，可以保证在多个节点同时创建某个目录时，只有一个成功，而该用户即可认为是获得了锁** |
| **控制时序** | 即所有试图获取锁的用户**都会进入等待队列，获得锁的顺序是全局唯一的**，同时决定了队列的执行顺序。etcd 提供了一套 **API（自动创建有序键）**：对一个目录建值时**指定为 `POST` 动作**，这样 etcd 会**自动在目录下生成一个当前最大的值为键**，存储这个新的值（客户端编号），同时**还可以使用 API 按顺序列出所有当前目录下的键值**。此时**这些键的值就是客户端的时序**，而这些键中存储的值可以是代表客户端的编号 |

**场景六：分布式队列**

- 基本形态：即创建一个**先进先出的队列，保证顺序**。与**分布式锁的控制时序用法类似**。
- 进阶形态：**在保证队列达到某个条件时再统一按顺序执行**。这种方法可以在 **`/queue`** 这个目录中另外建立一个 **`/queue/condition`** 节点：

| condition 的含义 | 说明 |
|---|---|
| **表示队列大小** | 例如一个大的任务需要在很多小任务就绪的情况下才能执行，每次有一个小任务就绪，就给这个 condition 数字加 1，直到达到大任务规定的数字，再开始执行队列里的一系列小任务，最终执行大任务 |
| **表示某个任务是否在队列** | 这个任务可以是**所有排序任务的首个执行程序**，也可以是**拓扑结构中没有依赖的点**。通常，**必须执行这些任务后才能执行队列中的其他任务** |
| **表示一类开始执行任务的通知** | 可以由控制程序指定，当 condition 出现变化时，开始执行队列任务 |

**场景七：集群监控**

通过 etcd 来进行监控，**实现起来非常简单并且实时性强**，主要用到了两点特性：

1. **Watcher 机制**——当某个节点消失或有变动时，**Watcher 会第一时间发现并告知用户**；
2. **节点可以设置 TTL key**——例如，**每隔 30 秒向 etcd 发送一次心跳，代表该节点仍然存活；否则说明节点消失**。

**场景八：etcd vs. ZooKeeper（对比表）**

| 维度 | ZooKeeper（缺点） | etcd（优点） |
|---|---|---|
| **复杂度** | **部署维护复杂**，管理员需要掌握一系列的知识和技能；**Paxos** 强一致性算法素来以**复杂难懂**而闻名于世；使用也比较复杂，**需要安装客户端，官方只提供了 Java 和 C 两种语言的接口** | **简单**：**Go 语言编写，部署简单**；**使用 HTTP 作为接口，使用简单**；**使用 Raft 算法保证强一致性，让用户易于理解** |
| **实现语言** | **Java 编写**。Java 本身就偏向于重型应用，**会引入大量的依赖**；运维人员普遍希望机器集群尽可能地简单，维护不易出错 | — |
| **生态/发展** | **发展缓慢**。Apache 基金会项目特有的 **Apache Way** 在开源界饱受争议，一大原因就是**基金会结构庞大、管理松散，导致项目发展缓慢** | — |
| **持久化** | — | **数据持久化**：**etcd 默认数据一更新就进行持久化** |
| **安全** | — | **安全**：etcd 支持 **SSL 客户端安全认证** |

##### 4.5.2 etcd 实现原理

**etcd 架构（4 个部分）**

| 组件 | 职责 |
|---|---|
| **HTTP Server** | 用于处理**用户发送的 API 请求**以及**其他 etcd 节点的同步与心跳信息请求** |
| **Store** | 用于处理 etcd 支持的**各类功能的事务**，包括**数据索引、节点状态变更、监控与反馈、事件处理与执行**等。**它是 etcd 对用户提供的大多数 API 功能的具体实现** |
| **Raft** | **Raft 强一致性算法的具体实现，是 etcd 的核心** |
| **WAL** | 即 **Write Ahead Log（预写式日志）**，**它是 etcd 的数据存储方式**。除了在内存中存有所有数据的状态以及节点的索引以外，etcd 还通过 WAL 进行持久化存储。**WAL 中，所有的数据在提交前都会事先记录日志**。**Snapshot 是为了防止数据过多而进行的状态快照** |

> [!info] 建议复习原书图表：第 4 章 - 图 4-25（etcd 架构图）
> 一句话概括：**HTTP Server → Store →（涉及节点修改时）Raft → 同步给其他节点 → 提交 → 再次同步**。
> 核心结论是：**读请求在 Store 层即可完成，写请求必须经 Raft 状态变更 + 日志 + 多数派确认**，这决定了 etcd"写比读贵"的性能特征。

**典型请求路径**

> 通常一个用户的请求发送过来，会**经由 HTTP Server 转发给 Store 进行具体的事务处理**；**如果涉及节点的修改，则交给 Raft 模块进行状态的变更、日志的记录**，然后**再同步给别的 etcd 节点以确认数据提交**，**最后进行数据的提交，再次同步**。

**集群化应用与实现原理**

- > [!note] **由于 **Raft** 算法在作决策时需要多数节点的投票，因此 etcd 一般部署集群推荐奇数个节点，推荐的数量为 3 个、5 个或者 7 个节点构成一个集群。**

**集群启动：3 种配置方案**

| 方案 | 要点 |
|---|---|
| **① 静态配置** | 比较适用于**离线环境**。启动整个集群之前若已预先清楚集群大小以及各节点的地址和端口，可通过配置 **`initial-cluster`** 参数启动。**`initial-cluster` 参数中配置的 URL 地址必须与各个节点启动时设置的 `initial-advertise-peer-urls` 参数相同**。若网络环境配置了多个 etcd 集群，为避免意外，**最好使用 `initial-cluster-token` 参数为每个集群单独配置一个 token 认证**。初始化完成后，etcd 还提供动态增、删、改集群节点的功能，**需要用到 `etcdctl` 命令** |
| **② etcd 自发现模式** | 需要**事先准备一个 etcd 集群**（假设 URL 为 `https://myetcd.local`），先执行命令**设定集群的大小**（假设为 3），然后把形如 `https://myetcd.local/v2/keys/discovery/<token>` 的 URL 地址作为 **`discovery`** 参数来启动 etcd，节点会自动使用该目录进行注册和发现服务 |
| **③ DNS 自发现模式** | 支持使用 **DNS SRV 记录**启动。需先在 DNS 服务器上配置：**开启 SRV 记录查询并添加相应域名记录**；**为各个域名配置相关的 A 记录，指向 etcd 核心节点对应的机器 IP**。配置 DNS 解析的 URL 参数为 **`-discovery-srv`** |

- > [!warning] 自发现模式的两条重要提醒
> 1. **为了安全，在每次启动新的 etcd 集群时，请务必使用新的 discovery token 进行注册。**
> 2. **如果初始化时启动的节点超过了指定的数量，多余的节点会自动转化为 Proxy 模式的 etcd。**
> 3. 集群初始化完成后，discovery 信息就失去了作用；如需增加节点，使用 `etcdctl` 操作。
- > [!note] etcd **摒弃了使用配置文件进行参数配置的做法，转而使用命令行参数或者环境变量来配置参数**。

**运行时节点变更（重构）**

- etcd 集群启动完毕后，**可以在运行的过程中对集群进行重构**，包括核心节点的**增加、删除、迁移、替换**等。**运行时重构使得 etcd 集群无须重启即可改变集群的配置**。
- > [!warning] **只有在集群中多数节点正常的情况下，才可以进行运行时的配置管理。** 因为**配置更改的信息也会被 etcd 当成一个信息存储和同步**，如果集群的多数节点遭损坏，**集群就失去了写入数据的能力**。
- **在配置 etcd 集群数量时，强烈推荐至少配置 3 个核心节点，配置数目越多，可用性越强。**

**节点变更的操作步骤**

| 操作 | 步骤 |
|---|---|
| **节点迁移/替换**（4 步） | ① **暂停正在运行的节点程序进程**；② **把数据目录从现有机器复制到新机器**；③ **使用 API 更新 etcd 中对应节点，指向机器的 URL 记录更新为新机器的 IP**；④ **使用同样的配置项和数据目录，在新的机器上启动 etcd** |
| **节点增加**（2 步） | ① **在集群中添加这个节点的 URL 记录，同时获得集群的信息**；② **使用获得的集群信息启动新的 etcd 节点** |
| **节点移除**（1 步） | **把集群中这个节点的记录删除，然后对应机器上的该节点就会自动停止** |

> [!warning] 三条运维规律
> - **当一个节点失效以后，必须尽快修复**，因为 **etcd 集群正常运行的必要条件是集群中多数节点都正常工作**。
> - **增加节点可以让 etcd 的高可用性更强，还可以让 etcd 集群具有更好的读性能。**
> - **节点越多，写入性能越差。** 当节点过多时，可能需要移除其中的一个或多个。

**强制性重启集群**

- 当**集群超过半数的节点都失效**时，就需要通过手动的方式，**强制性让某个节点以自身为 Leader，利用原有数据启动一个新集群**。两步：
  1. **备份原有数据到新机器**；
  2. 使用 **`-force-new-cluster`** 和备份的数据重新启动节点。
- > [!warning] **强制性重启是一个迫不得已的选择，它会破坏一致性协议保证的安全性**——也就是说，**如果操作时集群中尚有其他节点在正常工作，就会出错**，所以在操作前**请务必要保存好数据**。

**代理模式（Proxy）与实现**

- **Proxy 模式是 etcd 的另一种形态，Proxy 模式下的 etcd 作为一个反向代理把客户的请求转发给可用的 etcd 集群。**
- > [!tip] **官方推荐的方式是：在每一台机器都部署一个 Proxy 模式的 etcd 作为本地服务**，如果这些 etcd Proxy 都能正常运行，那么你的**服务发现集群必然是稳定可连接的**。

**为什么要有 Proxy 模式，而不是直接增加核心节点？**

> [!note] **etcd 每增加一个核心节点（peer），都会给 Leader 节点增加一定程度的负担（包括网络、CPU 和磁盘负载）**——因为**每次信息的变化都需要进行同步备份**。
> 增加核心节点固然可以让整个集群具有更高的可靠性，**但当其数量达到一定程度以后，增强可靠性带来的好处就变得不那么明显了，反而降低了集群写入同步的性能**。
> → 因此，**增加一个轻量级的 Proxy 模式 etcd 节点是对直接增加 etcd 核心节点的一个有效代替**。

**新版 etcd 中 Proxy 的自动启用为何"只做一半"**

在新版 etcd 中，**只在最初启动 etcd 集群的过程中，若核心节点的数量已满足要求，则自动启用 Proxy 模式**；反之（运行时自动转换）则并未实现，主要原因有三：

1. **etcd 是用来保证高可用的组件，它所需要的系统资源（内存、硬盘、CPU 等）都应该得到充分保障**。任由集群的自动变换随意地改变核心节点，无法让机器保证性能。所以 **etcd 官方鼓励大家在大型集群中为运行 etcd 准备专有机器集群**；
2. **etcd 集群是支持高可用的，部分机器故障并不会导致功能失效**，所以在机器发生故障时，**管理员有充分的时间对机器进行检查和修复**；
3. **自动转换使得 etcd 集群变得更为复杂**，尤其是在如今 etcd 支持多种网络环境的监听和交互的情况下，**在不同网络间进行转换更容易发生错误，导致集群不稳定**。

**etcd 数据存储原理**

- etcd 的存储分为**内存存储**和**持久化（硬盘）存储**两部分：
  - **内存中的存储**：除了**顺序化地记录所有用户对节点数据变更的记录**外，还会对用户数据进行**索引、建堆**等方便查询的操作；
  - **持久化**：使用 **WAL** 进行记录存储。
- 在 WAL 的体系中，**所有的数据在提交之前都会进行日志记录**。etcd 的持久化存储目录中有**两个子目录**：
  - **`WAL`**：存储着**所有事务的变化记录**；
  - **`Snapshot`**：用于存储**某一个时刻 etcd 所有目录的数据**。
- > [!note] **通过 WAL 和 Snapshot 相结合的方式，etcd 可以有效地进行数据存储和节点故障恢复等操作。**
- > [!warning] **随着使用量的增加，WAL 存储的数据会急剧增加；为了防止磁盘空间不足，etcd 默认每一万条记录做一次 Snapshot，经过 Snapshot 以后的 WAL 文件就可以删除。**
- **首次启动**：etcd 会把启动的配置信息存储到 **`data-dir` 参数指定的数据目录**中。
  - > [!warning] **用户需要避免 etcd 从一个过期的数据目录中重新启动**，因为**使用过期的数据目录启动的节点不能与集群中的其他节点保持一致性**（例如：之前已经记录并同意 Leader 节点存储某个信息，重启后又向 Leader 节点申请这个信息）。
  - 所以，**为了最大化集群的安全性，一旦有任何数据有损坏或丢失的可能性，就应该把这个节点从集群中移除，然后加入一个不带数据目录的新节点**。

**使用 WAL 带来的两个重要功能**

1. **故障快速恢复**——当数据遭到破坏时，就可以**通过执行所有 WAL 中记录的修改操作，快速从最原始的数据恢复到数据损坏前的状态**；
2. **数据回滚或重做**——因为**所有的修改操作都被记录在 WAL 中**，在需要回滚或重做时，只需要**反向或正向执行日志中的操作**即可。

**etcd 核心算法 Raft（6 问）**

| 问题 | 答案 |
|---|---|
| **1. 一个任期（term）是什么意思？** | 从时间上讲，**一个任期即从某一次竞选开始到下一次竞选开始**。**Candidate 发起竞选**，这有助于在 Leader 节点发生故障时集群的恢复。**发起竞选投票时，任期值小的节点不会竞选成功**。如果集群不出现故障，那么一个任期将**无限延续**下去；而**投票出现冲突则有可能直接进入下一任再次竞选** |
| **2. Raft 状态机是怎样切换的？** | Raft 刚开始运行时，节点默认进入 **Follower** 状态，等待 Leader 发来心跳信息。若**等待超时**，则由 Follower 切换到 **Candidate** 进入下一轮任期发起竞选；**等到收到集群多数节点的投票时，该节点转变为 Leader**。Leader 出现网络等故障时，别的节点会发起投票成为新任期的 Leader，此时**原先的老 Leader 节点会切换为 Follower**。Candidate 在等待投票的过程中，**如果发现别的节点已经竞选成功成为 Leader，也会切换为 Follower** |
| **3. 如何保证最短时间内竞选出 Leader，以防止竞选冲突？** | 在 Candidate 状态下有一个"**心跳超时**"，这是个**随机值**——每个机器成为 Candidate 以后，**超时发起新一轮竞选的时间是各不相同的**，这就会出现一个**时间差**。在时间差内，如果 Candidate1 收到的竞选信息**比自己发起的竞选信息的任期值大**（即对方为新一轮任期），**并且对方包含了所有提交的数据**，那么 Candidate1 就会**投票给对方**，这样**出现竞选冲突的概率很小** |
| **4. 如何防止别的 Candidate 在遗漏部分数据的情况下发起投票成为 Leader？** | 使用**随机值决定超时时间**，第一个超时的节点就会**提升任期编号发起新一轮投票**。一般情况下别的节点收到竞选通知就会投票；**但如果发起竞选的节点在上一个任期中保存的已提交数据不完整，节点就会拒绝投票给它** |
| **5. Raft 某个节点宕机后会如何？** | 通常情况下，**如果是 Follower 节点宕机，且剩余可用节点数量超过总节点数的一半，集群可以几乎不受影响地正常工作**。但**如果没有人为地调用 API，etcd 宕机后的节点仍然被计算在总节点数中**，任何请求被确认需要获得的投票数**都是这个总数的一半以上** |
| **6. 用户从集群中哪个节点读写数据？** | Raft 为了保证强一致性，**所有的数据流向都是一个方向：从 Leader 流向 Follower**，即所有 Follower 的数据**必须与 Leader 保持一致，如果不一致则会被覆盖**。**所有用户更新数据的请求都最先由 Leader 获得并保存下来**，然后通知其他节点将其保存，**等到大多数节点反馈时再把数据提交**。→ **所以任何一个节点都可以处理读请求** |

> [!info] 建议复习原书图表：第 4 章 - 图 4-26（Raft 任期）/ 图 4-27（Raft 状态机）
> 一句话概括：图 4-26 展示**任期 = 两次竞选之间的时间区间**；图 4-27 展示 **Follower →（心跳超时）→ Candidate →（获多数票）→ Leader**，以及 Leader 故障降级回 Follower、Candidate 发现他人当选后降级回 Follower 的回边。
> 核心结论是：**Raft 用"随机超时"压制竞选冲突、用"任期编号 + 数据完整性"保证只有合法的节点能当选**，这是 etcd 强一致性的全部来源。

**etcd 的 API 一览（12 项）**

| # | API / 能力 | 要点 |
|---|---|---|
| 1 | **为键赋值** | 反馈内容含义：**`action`**（刚刚进行的动作名称）、**`node.key`**（请求的 HTTP 路径；**etcd 使用一个类似文件系统的方式来反映键值存储的内容**）、**`node.value`**（该键存储的内容）、**`node.createdIndex`**（etcd 节点每次发生变化时该值自动增加；除用户请求外，**etcd 内部运行如启动、集群信息变化等也可能引起该值变化**）、**`node.modifiedIndex`**（类似 createdIndex，能引起变化的操作包括 **set、delete、update、create、compareAndSwap、compareAndDelete**） |
| 2 | **查询某个键的值** | — |
| 3 | **修改键值** | 与创建新值几乎相同，但**反馈时会有一个 `prevNode` 值反映修改前存储的内容** |
| 4 | **删除一个值** | — |
| 5 | **对一个键进行定时删除** | 设定一个 **`ttl`** 值，到期时键被删除。反馈会给出 **`expiration`**（超时时间）与 **`ttl`**（设定的时长） |
| 6 | **取消定时删除任务** | — |
| 7 | **对过去的键值操作进行查询** | 在监控基础上**指定过去某次修改的索引编号**即可查询历史操作。**默认可查询的历史记录为一千条** |
| 8 | **自动在目录下创建有序键** | 对目录使用 **`POST`** 参数时，会自动在该目录下创建一个**以 `createdIndex` 值为键**的值，相当于**根据创建时间先后进行了严格排序**。**该 API 对分布式队列这类场景非常有用** |
| 9 | **创建定时删除的目录** | 与定时删除键类似。**如果目录因为超时被删除了，其下的所有内容也会自动超时删除** |
| 10 | **自动化 CAS（Compare-and-Swap）** | **etcd 强一致性最直观的表现就是这个 API**。通过设定条件阻止节点二次创建或修改，**当且仅当条件成立，用户的指令被执行**。条件见下表 |
| 11 | **条件删除（Compare-and-Delete）** | 与 CAS 类似，**条件成立后才能删除** |
| 12 | **Store 的工作内容** | 见下 |

**CAS 的三个条件**

| 条件 | 含义 |
|---|---|
| **`prevValue`** | 表示先前节点的值，**如果值与提供的值相同才允许操作** |
| **`prevIndex`** | 表示先前节点的编号，**如果编号与提供的校验编号相同才允许操作** |
| **`prevExist`** | **判断先前节点是否存在，如果存在则不允许操作**。**这个常常被用于分布式锁的唯一获取** |

```bash
# 先设定 foo 的值
curl http://127.0.0.1:2379/v2/keys/foo -XPUT -d value=one
# 再尝试"仅当不存在时才创建" —— 因 foo 已存在，返回创建失败的错误
curl http://127.0.0.1:2379/v2/keys/foo?prevExist=false -XPUT -d value=three
```

**Store 的 5 项工作内容**

1. 对 etcd 下存储的数据进行加工，**创建出如文件系统般的树状结构**供用户快速查询；
2. 它有一个 **`Watcher`** 用于**节点变更的实时反馈**；
3. 维护一个 **`WatcherHub`**，**对所有 Watcher 订阅者进行通知的推送**；
4. 维护一个**由定时键构成的小顶堆**，**快速返回下一个要超时的键**；
5. **所有这些 API 的请求都以事件的形式存储在事件队列中等待处理**。

> [!question] 自测
> 1. 容器化思维下，为什么"不需要备份容器"？数据应该放哪里？
> 2. 为什么不需要在容器里装 sshd？`docker exec` 解决了什么？配置文件长期用 vs 经常改，分别怎么处理？
> 3. Docker 日志的 3 种收集方案各是什么？代表项目分别是什么？
> 4. bridge 驱动为什么不能解决跨主机通信？overlay 需要配合什么才能跨主机？
> 5. 跨主机通信的"桥接"与"直接路由"本质区别是什么？`--fixed-cidr` 解决什么问题？
> 6. Dockerfile 缓存机制中，`ADD`/`COPY` 与其他指令的对比有何不同？
> 7. `RUN` 的 shell 格式与 exec 格式在环境变量替换上有何差异？
> 8. 为什么 shell 格式的 `ENTRYPOINT` 会导致容器收不到 SIGTERM？
> 9. `CMD` 与 `ENTRYPOINT` 的核心区别？`docker run` 的参数能覆盖哪一个？
> 10. `ONBUILD` 触发器在什么时候执行？会被子孙镜像继承吗？用什么命令查看？
> 11. etcd 官方定义的后半句是什么？4 个特点分别是什么？
> 12. 服务发现的三大支柱是什么？
> 13. etcd 集群推荐几个节点？为什么？节点越多写入性能如何变化？
> 14. WAL 与 Snapshot 各自存什么？默认多少条记录做一次 Snapshot？
> 15. Raft 状态机有哪几个状态？如何防止竞选冲突？

---

### 第5章 构建自己的容器云

> [!abstract] 本章主线
> 第 5 章从**云平台分层**的角度重新审视容器：先讲清楚 IaaS / PaaS / SaaS 与 **IaaS+** 的层次关系，指出经典 PaaS 把容器"藏起来"带来的管控缺失，再说明 Docker 如何以"**全环境一致性 + 高密度部署 + 秒级启停**"重建云平台建设思路；最后用一个 **Node.js + Redis + ELK + HAProxy + etcd + confd** 的实战栈，演示"从小工到专家"的容器云搭建路径。

> [!warning] 语料范围说明
> 第 5 章可用语料仅约 2 千字，只有 **5.1 与 5.2** 两节；其后的具体集群搭建、调度器实现等内容**在语料中不存在**，本笔记不臆造。

#### 5.1 再谈云平台的层次架构

**三层云平台的分工**

| 层 | 接管的工作 | 交付给租户的东西 |
|---|---|---|
| **IaaS** | 接管了**所有的资源虚拟化工作**，通过**软件定义**的方式为云租户提供虚拟的**计算、网络和存储资源** | 虚拟机资源 |
| **PaaS** | 接管了**所有的运行时环境和应用支撑工作** | 云平台的租户因此**可以申请配额内的计算单元，而不是虚拟机资源**来运行自己的服务 |
| **SaaS** | 在以上两层的基础上，**用户部署的应用和服务通过 API 响应的方式组成一系列集合服务于最终用户** | 最终服务 |

- > [!note] **当前不少经典 PaaS 平台已经采用容器作为计算单元**；那些**仍然依靠虚拟机提供应用运行时支持的 PaaS 平台在本书中被称为 IaaS+ 平台**。
- 云平台**调度这些计算单元用以部署和运行租户的代码制品**。

**容器在经典 PaaS 层次体系中的位置（4 句话）**

1. 应用实例运行在 PaaS 平台所提供的**容器环境**中；
2. **容器在虚拟机基础上完成了第二层次基础设施资源的划分**；
3. 容器**封装了应用正常运行所需的运行时环境和系统依赖**；
4. 容器也成为了**租户调度应用、构建应用多实例集群的最直接手段**。

> [!note] 调度策略的差异
> **与 IaaS 层不同，通常在 PaaS 层可以采用更贴近应用的资源调度策略。**

> [!warning] 一个"有趣的现象"（本章最锋利的观察）
> 目前遵循这个体系结构构建的**经典 PaaS 平台中存在一个有趣的现象：租户从始至终都无法感受到容器的存在！**
> - 经典 PaaS 平台的租户**甚至都不能进入自己的计算单元（容器）中**，这类 PaaS 平台**就如同一个黑盒**，所有"扔"进去的应用就**完全脱离了租户的控制，进入了完全被托管的状态**。
> - 诚然，如果一切都有条不紊地运作，该模式可谓完美，因为"**所有用户都是最懒的**"这个假设总是成立；而残酷的现实却是："**错误总是会发生在任何意想不到角落里。**"

**黑盒模式的致命后果（原文举例）**

> [!warning] 一旦应用运行过程中有错误发生，一些经典 PaaS 平台**首先会删除故障实例，然后立即在其他位置恢复这个实例和容器**。这个过程中，**甚至平台默认没有保存现场的过程**。
> → 故障现场丢失 = 无法复盘定位，这是黑盒 PaaS 最受诟病之处。

**于是产生了 IaaS+ 云平台（图 5-2）**

- 在一些经典 PaaS 平台中，**出于安全、封装等各个方面的考虑，容器总是被故意隐藏在整个云平台的运行过程当中**，因此开发和运维人员**失去了往日对应用及其运行时环境的完全掌控能力**。
- 在生产环境下，**部分企业和个人开发者会倾向于放弃 PaaS 层**，直接依靠运维力量来分配和调度虚拟机，**靠大量自动化工具**来维护和支撑所有运行时、应用环境配置、服务依赖、操作系统管理等。
- 这时，传统云平台分层结构就会进化成 **IaaS+ 云平台**。

> [!note] 为什么 "IaaS + DevOps" 的"返璞归真"值得一试
> 1. **大部分 IaaS 都能够提供标准而丰富的 API**；
> 2. **高效便捷的虚拟机 DevOps 工具**在很大程度上弥补了 IaaS 平台脱离应用的缺陷；
> 3. **以虚拟机镜像为基础可以保证生产环境、测试环境、开发环境上的严格一致**；
> 4. IaaS 提供商还在不断推出**关系型数据库、NoSQL、日志、搜索、对象存储**等构建在虚拟机上的可对外提供服务的镜像。
> → **事实上，基于 IaaS 的云生态环境已经具有相当高的成熟度。**

**Docker 带来的新思路（核心对比）**

当前，**经典 PaaS 平台和 IaaS 加 DevOps 工具组成的 IaaS+ 平台还在分庭抗礼**，但随着容器技术逐渐步入视野，云平台建设已经有了新的思路：

| 维度 | Docker 容器 | 虚拟机 |
|---|---|---|
| **启停速度** | **比虚拟机提高了一个量级** | 慢 |
| **资源利用率** | **容器独有的高密度部署能力**，非普通 IaaS 提供商所能提供 | 低密度 |
| **镜像体积与封装** | **大小仅几十到几百 MB 的 Docker 镜像就完整封装了 Web 容器、运行配置、启动命令、服务 hook 和所需环境变量** | **动辄 GB 级的虚拟机镜像**在应用部署和分发上很难再有竞争力 |
| **效果** | 提供了一种**全新的应用分发方式**，给应用开发者带来弥足珍贵的**"全环境一致性"保证** | — |
| **控制力** | **减少了经典 PaaS 平台对应用架构、支持的软件环境服务等方面的诸多限制，将更多控制力交还给开发和运维人员** | — |

> [!info] 建议复习原书图表：第 5 章 - 图 5-2（IaaS+ 云平台层次结构）
> 一句话概括：租户跳过 PaaS 层，直接在 IaaS 虚拟机之上用 DevOps 工具自建运行时与应用支撑，形成 "IaaS+"。
> 核心结论是：**当 PaaS 的黑盒化代价（失控、丢现场）大于它带来的便利时，用户会选择退回 IaaS 并自行补齐运维能力**；而 Docker 的出现让"既可控又标准化"第一次成为可能。

#### 5.2 从小工到专家

> [!abstract] 本节主线
> 用一个**逐步加需求**的实战栈，演示容器云是怎么"长"出来的：**跑起来 → 存储外置 → 日志集中 → 负载均衡 → 服务发现**。

**演进路线（4 步）**

**Step 1：把应用跑起来**

- 搭建一个 docker 应用的 demo：将一个 **Node.js** 应用运行起来；
- 并且使用 **Redis 集群**来存储这个应用的 **session 信息**；
- 最后还使用 **ELK 组合（ElasticSearch + Logstash + Kibana）** 完成了应用和 Redis 的**日志转发、存储和检索**功能。
- > [!note] **全部跑在 Docker 里。**

**Step 2：加负载均衡与多副本**

- 此时，需要添加一个**负载均衡**功能，并且**应用还往往被复制成多份，在负载均衡管理下统一提供对外服务**。
- > [!tip] 这项技术对于 **分流、灰度发布、高可用以及弹性伸缩** 都是必需的。

**Step 3：配置如何自动更新？（两个问题）**

| 问题 | 答案 |
|---|---|
| 怎么才能保证**后端应用容器失败重启或者升级扩展之后，**HAProxy** 能及时更新自己的配置文件**？ | 负责**配置文件远程修改**的组件是 **confd** |
| **哪个组件负责探测应用容器退出或者创建的事件发生**，然后通知 confd 修改 HAProxy 配置文件呢？ | "**这好像是一个服务发现的场景呢。**" → 交给 [[etcd]] |

**Step 4：最终方案（一句话）**

> [!note] **所有应用容器都应该把本身的 IP 和端口信息注册到 etcd 当中去，然后依靠 confd 定时查询 etcd 中数据变化来更新 HAProxy 的配置文件。**
> **不需要写很多代码，只需要配置一下 confd，然后 build 一个新的 HAProxy 和一个 etcd 容器就足够了。**

> [!info] 建议复习原书图表：第 5 章 - Node.js + Redis + ELK + HAProxy + etcd + confd 架构图
> 一句话概括：**应用容器注册 (IP:Port) → etcd；confd 定时轮询 etcd → 变更时重写 HAProxy 配置；HAProxy 对外统一入口**。
> 核心结论是：**容器云的"动态"本质上是"服务发现 + 配置热更新"两个能力的组合**——容器可以随意创建销毁，只要注册中心与配置中心跟上，前端入口就始终正确。

> [!warning] 语料缺失
> 第 5 章语料止于 5.2 的这一方案描述，**后续具体的 docker-compose / 集群配置、调度器实现、监控告警等实现细节均未保留**，回原书补全。

---

### 第6章 专注编排与部署：三剑客与 Fleet

> [!abstract] 本章主线
> Docker 官方给出的集群化答案是 **编排三剑客**：**Compose（编排）+ Machine（跨平台宿主环境管理）+ Swarm（集群）**。本章重点讲 **Compose**（含原理与两个关键坑）与 **Machine**。

> [!warning] 语料范围说明（如实标注）
> 第 6 章可用语料仅约 4.6 千字，**只有 6.1（Fig/Compose，含 6.1.1 / 6.1.2）与 6.2（Machine，含 6.2.1）**。
> 标题中的 **Swarm 仅在"Compose 同 Machine 和 Swarm 联动"一句中被提及，没有独立小节**；**Fleet 在本章语料中完全未出现**。本笔记不臆造其内容，回原书核对第 6 章后续小节。

#### 6.1 编排小神器 Fig/Compose

> [!note] 身世
> **2014 年 7 月，Fig 被 Docker 收购并更名成为 Docker 官方项目 Compose（`docker-compose`）。**

##### 6.1.1 再谈容器编排与部署

**为什么 Dockerfile 是整个机制的核心**

> [!note] 因为在 Dockerfile 中，**不但能够定义使用者在容器中需要进行的操作，而且能够定义容器中运行软件需要的配置**，于是**软件开发和运维终于能够在一个配置文件上达成了统一**。
> **运维人员使用同一个 Dockerfile 能在不同的场合下"重现"与开发者环境中的一模一样的运行单元（Docker 容器）出来。**

**为什么要使用 Fig/Compose**

- 容器之间的**联系和拓扑结构也很可能非常复杂**，如果依赖人工记录和配置这样复杂的容器关系，并保障集群**正常运行、监控、迁移、高可用**等常规运维需求，**实在是力不从心**。
- **迫切需要一种像 Dockerfile 定义 Docker 容器一样能够定义容器集群的编排和部署工具**，来协助解决上述棘手问题。

> [!tip] 一句话区分（必背）
> **Dockerfile 重现一个容器，Compose 重现容器的配置和集群。**

**编排 vs 部署（两个概念的严格定义）**

| 概念 | 定义 |
|---|---|
| **编排（orchestration）** | 它**根据被部署对象之间的耦合关系，以及被部署对象对环境的依赖**，制定：① 部署流程中**各个动作的执行顺序**；② 部署过程所需要的**依赖文件和被部署文件的存储位置和获取方式**；③ **如何验证部署成功**。这些信息都会在编排工具中以**指定的格式（比如配置文件或者特定的代码）** 来要求运维人员定义并保存起来，从而保证这个流程**能够随时在全新的环境中可靠有序地重现出来** |
| **部署（deployment）** | 它是指**按照编排所指定的内容和流程**，在目标机器上执行：① 编排指定的**环境初始化**；② **存放指定的依赖和文件**；③ **运行指定的部署动作**；④ 最终**按照编排中的规则来确认部署成功** |

> [!note] 金句
> **在 Compose 的世界里，编排和部署的组合结果，就是一朵"容器云"。**

**Fig/Compose 的一个例子（完整操作步骤）**

1. **安装**：Compose 安装**足够简单，基本上依靠一个可执行脚本就完成了所有工作**。
2. **创建工作目录**：在 Docker 宿主机上创建工作目录和应用：
   ```bash
   $ mkdir composetest & cd composetest
   ```
3. **应用与依赖**：在该目录下创建一个名为 **`app.py`** 的应用；还需要在 **`requirements.txt`** 中指定 Python 依赖包：**`flask`** 和 **`redis`**。
4. **Dockerfile**：定义运行这个应用的 Docker 容器——**一个 Python 容器，安装了依赖，然后添加了一个工作目录 `/code`**。
5. **重点：`docker-compose.yml`** 定义这个工作集群：

```yaml
# docker-compose.yml（按原文描述还原）
web:
  build: .
  command: python app.py
  ports:
    - "5000:5000"
  volumes:
    - .:/code
redis:
  image: redis
```

> [!note] 两个最高级别的 key 与两个服务
> 在这个 YAML 文件里，可以看到**两个最高级别的 key：`web` 和 `redis`**，这意味着**用 Compose 定义了由两个"服务"组成的 Docker 集群**。
> - **`web` 服务**：① 从**当前目录的 Dockerfile build** 得到；② 之后在容器中运行 **`python app.py`**；③ 把**容器内的 5000 端口映射到宿主机的 5000 端口**；④ **挂载执行这些操作所在的目录到容器中 `/code` 目录下**（之后，代码的修改就可以在容器中体现）。
> - **`redis` 服务**：**直接使用已有的 redis 镜像，Dockerfile 不必另外编写**。

6. **运行**：Compose **类似于 Docker client 的加强版**，它**把 `docker run` 的参数列表固化在了 YAML 文件中**，**其语法格式和定义规则都与 Docker 命令行兼容**。接下来执行一句即可：

```bash
docker-compose up
```

##### 6.1.2 Compose 原理：一探究竟

**Compose 的工作原理（调用链）**

> [!note] **`docker-compose` 更像是 docker client 增强，它为 docker client 引入了"组"的概念。**

```
docker-compose.yml
   └── 定义一组 "service" → 组成一个 docker-compose 的 "project"
          └── service（解析 yml 参数）
                 └── container（建立关系）
                        └── docker-py（Docker Client 的 Python 版）
                               └── HTTP → Docker Daemon
```

> [!info] 建议复习原书图表：第 6 章 - 图 6-1（docker-compose 调用流程图）
> 一句话概括：**project → service → container → docker-py → Docker Daemon** 四层调用链。
> 核心结论是：**Compose 自己不创建容器**，它只是把 YAML 中的"组/服务"概念翻译成一串有序的容器创建请求，最终仍由 Docker daemon 执行。

**`docker-compose up` 的完整流程（4 步）**

1. 用户执行的 `docker-compose up` 指令调用了命令行中的启动方法。
   - **一个 `docker-compose.yml` 定义了一个 docker-compose 的 `project`**；
   - **`docker-compose up` 操作提供的命令行参数则作为这个 project 的启动参数**，交由 project 模块去处理。
2. **如果当前宿主机已经存在与该应用对应的容器，docker-compose 将进行行为逻辑判断**：
   - 如果用户指定**可以重新启动已有服务** → docker-compose 就会**执行 service 模块的容器重启方法**；
   - 否则 → **直接启动已有容器**。
   - > [!warning] 两种操作的区别：**前者会停止旧的容器、创建启动新的容器，并把旧容器移除掉。**
   - 在这个过程中，**创建容器的各项自定义参数都是从 `docker-compose up` 指令和 `docker-compose.yml` 中传入的**。
3. 启动容器的方法很简洁：这个方法中**完成了一个 Docker 容器启动所需的主要参数的封装**，并在 **container 模块**执行启动。
4. **最后，container 模块会调用 `docker-py` 客户端来执行向 Docker daemon 发起创建容器的 POST 请求。**

**Compose 必须处理的两个关系：`link` 与 `volumes-from`**

> [!note] 当使用 Docker 构建服务栈时，**容器间的关系，尤其是 `link` 和 `volumes-from` 这两个参数是最为常用的**。**如果不使用 docker-compose，就需要人工记录这些关系，以正确的顺序来执行 `docker run`。**

**坑一：`link` 关系——同名重建不会更新 hosts（重点）**

> [!warning] **删除并创建一个同名的容器并不能更新原先的 link 信息。**
> **link 的实现原理**：**web 容器里的 `hosts` 文件只有在 redis 容器重启的情况下才会被更新**；而**删除并重新创建一个同名 redis 容器，原 web 容器里 hosts 文件记录的还是一个旧 IP 地址**。

**Compose 的解法**：

- **在 Compose 的数据结构中，一个 project 里所有容器都是按照 link 关系排序的**；
- 对这些容器进行**重新创建操作都会严格按照正确的顺序依次进行**；
- 即：**更新（比如重启）redis 容器会连带更新 link 它的 web 容器**，上述问题便迎刃而解。

**坑二：`volumes-from` ——中间容器（intermediate container）机制（重点）**

- 对于使用 `volume-from` 参数的两个容器，Compose 需要处理的**不仅仅是拓扑关系，更重要的是关系所对应的 volume 中的内容**。
- **容器重建操作事实上就是删除并重新创建一个同名容器**，但如果这个容器包含 volume，甚至该 volume 还被其他容器通过 `volume-from` 引用，这时：
  > [!warning] **删除并新建的同名容器不但不具有旧容器 volume 内容，还会间接导致引用它的其他容器 volume 内容丢失**——因为 **docker-compose 会按照拓扑关系重新引用新容器的 volume**。

**Compose 的解法：引入"中间容器"**

1. **中间容器先引用旧容器 volume，然后才删除旧容器**；
2. 当然，**`docker rm` 只删除容器，旧容器 volume 里的内容是保留的**；
3. **当重新创建容器之后，新建容器就可以通过引用中间容器获得旧容器 volume 内容，这时中间容器也就完成使命了**。

> [!tip] 记忆要点
> `link` 的坑靠 **"按 link 关系排序 + 连带更新"** 解决；`volumes-from` 的坑靠 **"中间容器暂存 volume"** 解决。**二者都是"重建即失联"问题的具体表现。**

**不要停止思考：Compose 的局限性**

> [!question] 仅仅使用 Compose，用户能构建自己的容器云吗？
> **答案显然是否定的。** **docker-compose 解决的问题局限在"编排"二字，甚至连"部署"范畴都涉足甚少**，而在一个能够服务于大众的云平台当中，**编排与部署也仅仅是其中的一个组成部分而已。**

**局限性清单**

| # | 局限 |
|---|---|
| ① | **`docker-compose` 是面向单宿主机部署的**，这是一种部署能力的欠缺 |
| ② | 在集群环境下，要实现基于 docker-compose 的容器自动化编排与部署，**管理员就得借助成熟的自动化运维工具如 Puppet、Chef、SaltStack 来负责管理多个目标机**，将 docker-compose 所需的所有资源（配置文件、用户代码等）交给目标机，**再在目标机上执行 docker-compose 指令** |
| ③ | **这些容器的状态监控、故障恢复等管理动作都没办法直接跟管理员产生交互**，需要**先通过 Docker daemon，再通过 docker-compose，最后经过运维工具**，才能最终与管理员交互（链路过长） |

> [!note] 官方的答案
> 是否有一种能够提供完善的**面向服务器集群**的 Docker 编排和部署方案呢？**Docker 官方给出的答案是 Compose 同 Machine 和 Swarm 联动。**

#### 6.2 跨平台宿主环境管理工具 Machine

> [!abstract] 本节主线
> **Machine 这一工具把用户搭建 Docker 环境的各种方案汇集在一起**，既一目了然又**简化了 Docker 环境的创建过程**，让用户能继续将时间投入到应用开发上，而不是无谓地花费在环境的搭建上。

##### 6.2.1 Machine 与虚拟机软件

**支持的虚拟化平台（覆盖三大 OS）**

| 虚拟机软件 | 覆盖平台 |
|---|---|
| **VirtualBox** | Linux / OS X / Windows |
| **VMware Fusion** | （同上三平台） |
| **Hyper-V** | （同上三平台） |

**创建宿主机（含真实默认参数）**

```bash
docker-machine create -d <driver> dev
```

- **`-d` 参数指明了驱动模块**。
- > [!note] `create` 命令的**默认行为**：**下载最新的 `boot2docker` 系统镜像**，基于该镜像创建：
> - **内存大小：1G**
> - **硬盘大小：20G**
> - **名称：`dev`**
> - **类型：VirtualBox 虚拟机**
>
> → Machine 确实能够在一定程度上减轻用户手动创建虚拟机的负担。

**Machine 提供的管理能力**

| 能力 | 命令 / 说明 |
|---|---|
| **查看所有受管虚拟机** | **`docker-machine ls`** |
| **默认目标宿主机** | 输出中的 **`ACTIVE`** 项指明 Machine 的 **`start`、`stop`、`ip` 和 `ssh`** 等命令在**不带参数时的默认目标宿主机** |
| **获取连接配置** | 创建的虚拟机上**已经安装好了 Docker**，用户可以使用 **`config` 命令**获取 Docker 客户端连接到该宿主机时所需的配置参数（通常情况下以命令行参数形式传给 Docker 客户端） |
| **设置环境变量** | **`env` 命令**用于设置 Docker 连接宿主机时所需的环境变量，包含 **`DOCKER_HOST`、`DOCKER_CERT_PATH` 和 `DOCKER_TLS_VERIFY`** |
| **轻量级宿主机操作** | **`start` / `stop` / `restart`**：开启、关闭、重启宿主机；**`rm`**：删除宿主机 |
| **远程登录** | **`docker-machine ssh`**：可以远程登录宿主机，**或直接在 ssh 后接上一小段命令远程执行** |

> [!note] 价值总结
> Machine 还提供了对虚拟机的管理，**用户不再需要打开一个个虚拟机软件就可以控制所有虚拟机状态**，获取到 Docker 客户端连接宿主机时所需信息。

> [!warning] 原文 OCR 错误
> 环境变量在原文中印作 "**D0CKER_H0ST、DOCKER CERT PATH、DOCKER TLS VERIFY**"（数字 0 代替字母 O、空格代替下划线），正确为 **`DOCKER_HOST`、`DOCKER_CERT_PATH`、`DOCKER_TLS_VERIFY`**。

> [!question] 自测
> 1. "编排"与"部署"的定义分别是什么？二者区别在哪？
> 2. "Dockerfile 重现一个容器，Compose 重现容器的配置和集群"——怎么理解？
> 3. `docker-compose up` 的调用链是哪四层？最终是谁创建了容器？
> 4. 为什么删除并重建同名 redis 容器后，web 容器里的 hosts 还指向旧 IP？Compose 如何解决？
> 5. 重建一个带有 volume 的容器为什么会"连带丢失"引用者的 volume 内容？中间容器如何解决这个问题？
> 6. Compose 的三大局限是什么？官方给出的集群化答案是什么？
> 7. `docker-machine create` 的默认内存/硬盘/名称/镜像分别是什么？
> 8. Machine 的 `env` 命令设置了哪三个环境变量？`ls` 输出中的 ACTIVE 项有什么作用？
> 9. 经典 PaaS 为什么要"藏起容器"？带来什么后果？IaaS+ 是什么？
> 10. Docker 相比虚拟机在启停速度、部署密度、镜像体积上的具体差异是什么？
> 11. 第 5 章的示例栈中，服务发现与配置热更新分别由哪两个组件承担？

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关，覆盖 1~6 章核心考点）
> 1. **容器三句话总纲**：容器的本质是什么？Docker 通过什么做隔离、什么做限制、什么做高效文件操作？
> 2. **6 个 namespace**：UTS / IPC / PID / Mount / Network / User 各自隔离什么？对应的 `CLONE_*` 标志位分别是什么？
> 3. **namespace API 的 4 种方式**：`clone()` / `/proc/[pid]/ns` / `setns()` / `unshare()`。其中 **Docker 没有使用哪一个**？`docker exec` 用的是哪一个、为什么之后还要 `clone()`？
> 4. **PID namespace**：父子可见性规则？init 进程的信号屏蔽规则？父节点发 SIGKILL/SIGSTOP 与其他信号的结果差异？为什么还要重新挂载 `/proc`？
> 5. **mount namespace**：5 种挂载状态？默认是什么？挂载传播解决了什么问题？
> 6. **network namespace**：veth pair 的作用？物理网卡在 netns 释放后回到哪里？daemon 与容器 init 通过什么通信？
> 7. **user namespace**：Docker 从哪个版本支持？启动参数是什么？容器内 UID 未映射时默认显示什么数字？
> 8. **cgroups**：4 个特点、4 类作用（资源限制/优先级分配/资源统计/任务控制）、4 个术语、4 条规则？
> 9. **cgroups 超限后**：开启与不开启 OOM Control 分别怎样？Docker 默认是否开启？`task_struct` 与子系统如何关联（`container_of`）？
> 10. **Docker 架构**：`distribution` / `registry` / `image` / `reference` / `layer` 五个模块各管什么？`execdriver` / `volumedriver` / `graphdriver` 的默认实现分别是什么？
> 11. **Docker 1.9 的分水岭**：哪两个对象成为"一等公民"？Docker 1.10 在镜像存储上的核心技术是什么（`chainID` 由什么算出）？
> 12. **`docker run` 的全链路**：client 侧发出哪两个请求？daemon 响应 `create` 的方法名？container 对象的结构体文件与跨平台公共字段分别叫什么？
> 13. **libcontainer**：`Process` 与 `ParentProcess` 的区别？`initProcess` 由哪 4 部分组成？`setnsProcess` 对应什么场景？runC 与 libcontainer 的关系？
> 14. **镜像 4 大特点**：分层 / 写时复制 / 内容寻址 / 联合挂载，各自解决了什么问题？`export/import` 与 `save/load` 在历史保留上的差异？
> 15. **存储驱动**：6 种中哪一个不支持 CoW？Linux 下的优先级顺序？aufs 的读/写/删/新建四种操作分别怎么做？whiteout 是干什么的？devicemapper 的 CoW 发生在什么级别？
> 16. **容器文件系统到底几层**？`mountID-init` 存什么、是否会被 commit？`cacheID` 与 `mountID` 分别对应什么？
> 17. **数据卷**：为什么需要它（3 个问题）？本质是什么（bind mount）？Dockerfile 中 `VOLUME` 之后的修改为什么不生效？正确的初始化方式有哪些？删除 volume 的三种方式及其差异？
> 18. **CNM 三组件与 5 种驱动**：沙盒/端点/网络的定义与可实现方式？bridge / host / overlay / remote / null 各自的优缺点？bridge 模式下 `docker0` 与容器 `eth0` 的 IP 关系与默认网关？
> 19. **容器化思维**：为什么不备份容器、不装 sshd？日志的 3 种收集方案与代表项目？
> 20. **Dockerfile**：缓存命中规则（`ADD`/`COPY` 有何不同）？`RUN` 的 shell 与 exec 格式差异？为什么 shell 格式的 `ENTRYPOINT` 收不到 SIGTERM？`CMD` 与 `ENTRYPOINT` 的覆盖规则？`ONBUILD` 何时执行、是否被继承？
> 21. **跨主机网络**：桥接与直接路由的本质区别？`--fixed-cidr` 解决什么问题？overlay 必须配合什么？
> 22. **etcd**：官方定义后半句？4 个特点？服务发现三大支柱？推荐集群节点数？WAL 与 Snapshot？默认多少条做一次 Snapshot？Raft 状态机与防冲突机制？CAS 的三个条件？
> 23. **云平台分层**：IaaS / PaaS / SaaS / IaaS+ 各自接管什么？经典 PaaS 为何"藏起容器"、后果是什么？Docker 相比虚拟机的四项优势？
> 24. **Compose**：编排与部署的定义？project→service→container→docker-py 调用链？link 与 volumes-from 的两个坑及其解法？Compose 的三大局限？Machine 的 `create` 默认参数与三个环境变量？

> [!tip] 最优先背诵的三块
> 1. **3.1 namespace + cgroups**（面试与排障最高频）；
> 2. **3.5/3.6 镜像分层与存储驱动**（理解 `docker commit`、`docker build` 缓存、磁盘性能的根基）；
> 3. **3.8 CNM 与 5 种网络驱动**（理解容器网络配置与跨主机方案的前提）。

## 相关笔记

- **namespace** —— 六项隔离（UTS/IPC/PID/Mount/Network/User）与 `clone()`/`setns()`/`unshare()` API
- **cgroups** —— hierarchy / subsystem / task 的组织方式与 4 条基本规则
- **联合文件系统** —— AUFS / DeviceMapper / OverlayFS / btrfs / zfs / vfs 与写时复制
- **镜像分层** —— 只读层 + init 层 + 可读写层，内容寻址与 chainID
- **容器网络** —— veth pair、docker0 网桥、iptables NAT、pipework、桥接与直接路由
- **libcontainer** —— 对 namespace/cgroups 的二次封装，execdriver 默认实现，runC 的基础
- **libnetwork** —— CNM 模型：沙盒 / 端点 / 网络，5 种内置驱动
- **数据卷** —— bind mount 本质、`--volumes-from`、备份恢复与中间容器机制
- **Dockerfile** —— 指令全解（ENV/FROM/COPY/ADD/RUN/CMD/ENTRYPOINT/ONBUILD）与最佳实践
- **编排** —— orchestration 与 deployment 的定义，Compose / Machine / Swarm 三剑客
- [[etcd]] —— 高可用配置中心：Raft、WAL、Proxy 模式、服务发现与分布式锁
- **Raft** —— 任期、状态机切换、随机超时防冲突、数据完整性校验
- **容器云** —— 以容器为资源分割与调度基本单位的平台，IaaS/PaaS 光谱定位
- [[Kubernetes]] —— 容器编排的主流方案（本书语料未展开，需另补）
- **pipework** —— 简化容器网络配置的工具，跨主机桥接与 IP 分配
- **confd** —— 配合 etcd 实现配置文件热更新（HAProxy 场景）
- **HAProxy** —— 容器云前端负载均衡，由 confd 驱动配置更新
