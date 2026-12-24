---
title: "深入剖析Kubernetes"
source: "第2部分 容器技术入门.docx; 第3部分 Kubernetes 集群搭建与实践.docx; 第4部分 容器编排与Kubernetess作业管理.docx"
author: ""
tags:
  - 大数据与云原生/容器
  - Kubernetes/容器基础
  - Kubernetes/集群搭建
  - Kubernetes/编排
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 39251
---

# 深入剖析Kubernetes

> [!abstract] 本合集主线
> 三个部分递进：**第 2 部分 容器技术入门**（第 5–9 章：容器 = [[Namespace]] + [[Cgroups]] + [[rootfs]]；镜像分层；docker exec/volume 的底层原理；[[Kubernetes]] 的本质是"[[编排]]"而非"调度"）→ **第 3 部分 集群搭建与实践**（第 10 章：kubeadm 一键部署的原理与流程）→ **第 4 部分 容器编排与 Kubernetess 作业管理**（第 13–17 章：为什么需要 [[Pod]]、Pod 对象详解、[[控制器模式|控制器模型]]、作业副本与水平扩展）。
> 一句话记住 Kubernetes 的设计哲学：**从更宏观的角度，以统一的方式定义任务之间的各种关系** —— 用"**编排对象**"描述你要管理的应用，用"**服务对象**"承载平台级功能，二者合起来就是**[[声明式API|声明式 API]]**。

> [!tip] 复习路线建议
> 1. 先吃透容器三件套：**Namespace（改视图）+ Cgroups（设限制）+ rootfs（换根目录）**，这是理解后面一切的基础；
> 2. 镜像分层务必分清 **只读层 / Init 层 / 可读写层**，以及 **whiteout、Copy-on-Write、AuFS、bind mount** 这几个机制；
> 3. `docker exec` 的 **setns()** 原理是高频考点；
> 4. 第 9 章的 **"调度 vs 编排"** 之辩和 **Pod → Deployment → Service → Secret** 的演进逻辑要能复述；
> 5. 第 4 部分重点：**Pod 是"进程组"**、**Pod 的实现原理（Infra 容器）**、**控制器模型的调谐循环**。

## 目录概览

| 部分 | 章 | 核心考点 |
|---|---|---|
| 第 2 部分 容器技术入门 | 第 5 章 | 容器 = 特殊进程；Namespace 机制与种类 |
| | 第 6 章 | 隔离不彻底的三点；Cgroups；单进程模型 |
| | 第 7 章 | Mount [[Namespace]]、[[chroot]]/[[pivot_root]]、[[rootfs]]、[[UnionFS]]/AuFS 分层 |
| | 第 8 章 | Dockerfile、docker build/run/push、docker exec 与 [[setns]]、docker commit 与 CoW、[[Volume]] 与 bind mount |
| | 第 9 章 | 静态视图/动态视图；Master 与 Node 组件；[[CRI]]/CNI/CSI；[[Pod]]/Service/Secret；调度 vs [[编排]] |
| 第 3 部分 集群搭建与实践 | 第 10 章 | kubeadm 工作原理、init/join 流程、部署参数配置 |
| 第 4 部分 容器编排与 Kubernetess 作业管理 | 第 13–17 章 | [[Pod]] 的必要性、Pod 实现原理、Pod 对象、[[控制器模式|控制器模型]]、Deployment/ReplicaSet、HPA |

---

## 第 2 部分 容器技术入门

> [!abstract] 本部分主线
> 五章回答一个问题：**容器到底是什么**。第 5 章说"容器是特殊进程（Namespace）"→ 第 6 章补上"限制（Cgroups）"并指出隔离的不足 → 第 7 章解决"文件系统从哪来（rootfs + 分层）"→ 第 8 章落到 Docker 的实际操作与底层机制 → 第 9 章从容器上升到 Kubernetes。

### 第 5 章 白话容器基础（一）：从进程说开去

> [!tip] 全章定调（一句话）
> **容器本身没有价值，有价值的是"容器编排"。**

#### 5.1 容器是什么

> [!note] 核心考点
> **容器其实是一种沙盒技术。** 顾名思义，**沙盒就是能够像一个集装箱一样，把你的应用"装"起来的技术**：
> - 这样，**应用与应用之间，就因为有了边界而不至于相互干扰**；
> - 而**被装进集装箱的应用，也可以被方便地搬来搬去**。
>
> **→ 容器，其实是一种特殊的进程而已。**

**进程的静态表现与动态表现：**

| 表现 | 说明 |
|---|---|
| **静态表现** | 就是**程序**，平常都安安静静地待在磁盘上 |
| **动态表现** | 一旦运行起来，它就变成了**计算机里的数据和状态的总和** |

> [!note] 容器技术的核心功能（必背）
> **通过约束和修改进程的动态表现，从而为其创造出一个"边界"。**

> [!note] 两个核心技术（必背）
> **对于 [[Docker]] 等大多数 Linux 容器来说：**
> - **`Cgroups` 技术是用来制造约束的主要手段**；
> - **`Namespace` 技术则是用来修改进程视图的主要方法**。

#### 5.2 Namespace 机制：障眼法

> [!info] 原书示例（在容器里执行 `ps`）
> **Docker 里最开始执行的 `/bin/sh` 和 `ps` 已经被 Docker 隔离在了一个跟宿主机完全不同的世界当中。**
> **这种机制，其实就是对被隔离应用的进程空间做了手脚，使得这些进程只能看到重新计算过的进程编号，比如 PID=1。**
> **可实际上，它们在宿主机的操作系统里，还是原来的第 100 号进程。**
> **→ 这种技术，就是 Linux 里面的 Namespace 机制。**

**本质（必背）：**

> [!note] 核心结论
> **`Namespace` 其实只是 Linux 创建新进程的一个可选参数** —— **在 Linux 里创建新进程使用 `clone()`**。

```c
int pid = clone(main_function, stack_size, CLONE_NEWPID | SIGCHLD, NULL);
```

- **参数中指定 `CLONE_NEWPID` 参数**，**新创建的这个进程将会"看到"一个全新的进程空间**，**在这个进程空间里，它的 PID 是 1**；
- **多次执行上面的 `clone()` 调用，就会创建多个 PID Namespace**，**而每个 Namespace 里的应用进程，都会认为自己是当前容器里的第 1 号进程**。

**Linux 提供的 Namespace 种类（必背）：**

> **除了 PID Namespace，Linux 操作系统还提供了 `Mount`、`UTS`、`IPC`、`Network` 和 `User` 这些 Namespace，用来对各种不同的进程上下文进行"障眼法"操作。**

| Namespace | 隔离内容 |
|---|---|
| **PID** | 进程编号（各自以为自己是 PID=1） |
| **Mount** | 挂载点 |
| **UTS** | 主机名与域名 |
| **IPC** | 进程间通信 |
| **Network** | 网络设备、网络栈、端口 |
| **User** | 用户和用户组 |

#### 5.3 总结：容器 vs 虚拟机

> [!note] 核心结论（必背）
> **Docker 项目帮助用户启动的，还是原来的应用进程** —— **只不过在创建这些进程时，Docker 为它们加上了各种各样的 Namespace 参数。**
> **→ 这时，这些进程就会觉得自己是各自 PID Namespace 里的第 1 号进程。**
>
> **在使用 Docker 的时候，并没有一个真正的"Docker 容器"运行在宿主机里面。**
> **Docker 实际上是在创建容器进程时，指定了这个进程所需要启用的一组 Namespace 参数** —— **这样，容器就只能"看"到当前 Namespace 所限定的资源、文件、设备、状态，或者配置**。

### 第 6 章 白话容器基础（二）：隔离与限制

#### 6.1 Namespace 的作用与定位

> [!note] 核心考点
> **Namespace 技术实际上修改了应用进程看待整个计算机"视图"** —— **即它的"视线"被操作系统做了限制，只能"看到"某些指定的内容**。

> [!warning] 易错点：架构图上的常见错误
> **在虚拟机与容器技术的对比图里，不应该把 Docker Engine 或者任何容器管理工具放在跟 Hypervisor 相同的位置。**
> **因为它们并不像 Hypervisor 那样对应用进程的隔离环境负责，也不会创建任何实体的"容器"** ——
> **真正对隔离环境负责的是宿主机操作系统本身。**
> **对于宿主机来说，这些被"隔离"了的进程跟其他进程并没有太大区别。**

#### 6.2 容器相对虚拟机的优势

> [!note] 虚拟机的两层开销
> **使用虚拟化技术作为应用沙盒，就必须要由 Hypervisor 来负责创建虚拟机**：
> 1. **虚拟机自身就耗费资源**；
> 2. **它对宿主机操作系统的调用就不可避免地要经过虚拟化软件的拦截和处理**，**这本身又是一层性能损耗**。

> [!note] 结论（必背）
> **"敏捷"和"高性能"是容器相较于虚拟机最大的优势**，**也是它能够在 PaaS 这种更细粒度的资源管理平台上大行其道的重要原因**。

#### 6.3 隔离不彻底：Namespace 的三个不足

> [!warning] 核心考点：三点不足（必背）
> **基于 Linux Namespace 的隔离机制相比于虚拟化技术也有很多不足之处，其中最主要的问题就是：隔离得不彻底。**

| # | 不足 | 说明 |
|---|---|---|
| ① | **共享宿主机内核** | **既然容器只是运行在宿主机上的一种特殊的进程，那么多个容器之间使用的就还是同一个宿主机的操作系统内核。**<br>**→ 如果你要在 Windows 宿主机上运行 Linux 容器，或者在低版本的 Linux 宿主机上运行高版本的 Linux 容器，都是行不通的。**<br>**相比之下，硬件虚拟化技术和独立 Guest OS 的虚拟机就要方便得多了** |
| ② | **有些资源无法 Namespace 化** | **在 Linux 内核中，有很多资源和对象是不能被 Namespace 化的，最典型的例子就是：时间。**<br>**如果你的容器中的程序使用 `settimeofday(2)` 系统调用修改了时间，整个宿主机的时间都会被随之修改** |
| ③ | **攻击面大** | **共享宿主机内核后，容器给应用暴露出来的攻击面是相当大的** |

#### 6.4 为什么还需要 Cgroups

> [!question] 已经用 Namespace 创建了一个"容器"，为什么还需要做"限制"？
> **答：因为如果不限制，某个容器进程会把所有资源消耗完。**
> **→ `Linux Cgroups` 就是 Linux 内核中用来为进程设置资源限制的一个重要功能。**

> [!note] Cgroups 的操作接口（必背）
> 1. **Cgroups 给用户暴露出来的操作接口是文件系统** —— **它以文件和目录的方式组织在操作系统的 `/sys/fs/cgroup` 路径下**；
> 2. **对于 Docker 等 Linux 容器项目来说，它们只需要在每个子系统下面，为每个容器创建一个控制组（即创建一个新目录）**，**然后在启动容器进程之后，把这个进程的 PID 填写到对应控制组的 `tasks` 文件中就可以了**；
> 3. **而至于在这些控制组下面的资源文件里填上什么值，就靠用户执行 `docker run` 时的参数指定了**。

```bash
$ docker run -it --cpu-period=100000 --cpu-quota=20000 ubuntu /bin/bash
```

```bash
# 在 /sys/fs/cgroup/cpu 下为容器创建一个控制组
$ ls /sys/fs/cgroup/cpu/
cgroup.clone_children  cpu.cfs_period_us  cpu.cfs_quota_us  tasks  ...

$ mkdir /sys/fs/cgroup/cpu/container      # 创建控制组 = 创建一个目录
$ echo 226 >> /sys/fs/cgroup/cpu/container/tasks   # 把容器进程 PID 写进 tasks
```

#### 6.5 总结：容器是"单进程"模型

> [!note] 核心结论（必背）
> **容器技术中一个非常重要的概念，即：容器是一个"单进程"模型。**
> **由于一个容器的本质就是一个进程，用户的应用进程实际上就是容器里 PID=1 的进程，也是其他后续创建的所有进程的父进程。**

> [!warning] 三个推论（高频考点）
> 1. **在一个容器中，你没办法同时运行两个不同的应用** —— **除非你能事先找到一个公共的 PID=1 的程序来充当两个不同应用的父进程**；
> 2. **这也是为什么很多人都会用 `systemd` 或者 `supervisord` 这样的软件来代替应用本身作为容器的启动进程**；
> 3. **但是这种方式不好的情况是："容器是正常运行的，但是里面的应用早已经挂了"** —— 因为 PID=1 的 `systemd`/`supervisord` 还活着，容器就不会退出。

### 第 7 章 白话容器基础（三）：深入理解容器镜像

#### 7.1 Mount Namespace 的局限

> [!question] 容器里的进程看到的文件系统是什么样子的？
> **可能你立刻就能想到，这一定是一个关于 `Mount Namespace` 的问题**：**容器里的应用进程，理应看到一份完全独立的文件系统**，这样它就可以在自己的容器目录（比如 `/tmp`）下进行操作，而**完全不会受宿主机以及其他容器的影响**。

> [!info] 原书实验：只启用 Mount Namespace 会怎样
> 在 `main` 函数里，**通过 `clone()` 系统调用创建一个新子进程 `container_main`，并声明要为它启用 Mount Namespace（即 `CLONE_NEWNS` 标志）**；**这个子进程执行的是一个 `/bin/bash` 程序**，**所以这个 shell 就运行在 Mount Namespace 的隔离环境中**。
> **结果：进入"容器"后 `ls` 发现 `/tmp` 目录下的内容跟宿主机的内容是一样的** —— **即使开启了 Mount Namespace，容器进程看到的文件系统也跟宿主机完全一样**。

> [!warning] 根本原因（必背）
> **因为 Mount Namespace 修改的，是容器进程对文件系统"挂载点"的认知。**
> **但是，这也就意味着：只有在"挂载"这个操作发生之后，进程的视图才会被改变。**
> **而在此之前，新创建的容器会直接继承宿主机的各个挂载点。**

**解法：挂载操作 + CLONE_NEWNS 配合使用**

> **创建新进程时，除了声明要启用 Mount Namespace 之外，我们还可以告诉容器进程，有哪些目录需要重新挂载**（比如 `/tmp` 目录）。
> **→ 在容器进程执行前可以添加一步重新挂载 `/tmp` 目录的操作。**

```c
mount("none", "/tmp", "tmpfs", 0, "");
```

> **编译并运行后，容器里的 `/tmp` 目录是以 `tmpfs` 方式单独挂载的。**
> **创建的新进程启用了 Mount Namespace，所以这次重新挂载的操作，只在容器进程的 Mount Namespace 中有效。**
> **如果在宿主机上用 `mount -l` 检查一下这个挂载，你会发现它是不存在的。**

#### 7.2 chroot 与 pivot_root：切换根目录

> [!note] 目标
> **每当创建一个新容器时，我希望容器进程看到的文件系统就是一个独立的隔离环境，而不是继承自宿主机的文件系统。**
> **→ 可以在容器进程启动之前重新挂载它的整个根目录 `/`。**
> **在 Linux 操作系统里，有一个名为 `chroot` 的命令可以帮助你在 shell 中方便地完成这个工作。**

> [!info] 原书示例（把 `$HOME/test` 作为 `/bin/bash` 的根目录）
> 1. **创建一个 test 目录和几个 lib 文件夹**；
> 2. **把 bash 命令拷贝到 test 目录对应的 bin 路径下**；
> 3. **把 bash 命令需要的所有 so 文件也拷贝到 test 目录对应的 lib 路径下**（**找到 so 文件可以用 `ldd` 命令**）；
> 4. **执行 `chroot` 命令，告诉操作系统我们将使用 `$HOME/test` 目录作为 `/bin/bash` 进程的根目录**。

```bash
$ mkdir -p $HOME/test
$ mkdir -p $HOME/test/{bin,lib64,lib}
$ cp -v /bin/{bash,ls} $HOME/test/bin
$ T=$HOME/test
$ list="$(ldd /bin/ls | egrep -o '/lib.*\.[0-9]')"
$ for i in $list; do cp -v "$i" "${T}${i}"; done
$ chroot $HOME/test /bin/bash
```

> **你如果执行 `ls /`，就会看到它返回的都是 `$HOME/test` 目录下面的内容，而不是宿主机的内容。**
> **更重要的是，对于被 chroot 的进程来说，它并不会感受到自己的根目录已经被"修改"成 `$HOME/test` 了。**

#### 7.3 Docker 核心原理三步与 rootfs

> [!note] Docker 项目最核心的原理（三步，必背）
> **对 Docker 项目来说，它最核心的原理实际上就是为待创建的用户进程：**
> 1. **启用 Linux Namespace 配置**；
> 2. **设置指定的 Cgroups 参数**；
> 3. **切换进程的根目录（Change Root）**。
>
> **Docker 项目在最后一步的切换上会优先使用 `pivot_root` 系统调用**，**如果系统不支持，才会使用 `chroot`** —— **这两个系统调用虽然功能类似，但是也有细微的区别**。

> [!note] rootfs（根文件系统）的定义（必背）
> **为了能够让容器的这个根目录看起来更"真实"，我们一般会在这个容器的根目录下挂载一个完整操作系统的文件系统**，**比如 Ubuntu 16.04 的 ISO**。
> **这样，在容器启动之后，我们在容器里通过执行 `ls /` 查看根目录下的内容，就是 Ubuntu 16.04 的所有目录和文件。**
> **→ 而这个挂载在容器根目录上、用来为容器进程提供隔离后执行环境的文件系统，就是所谓的"[[容器镜像]]"。**
> **它还有一个更为专业的名字，叫作：rootfs（根文件系统）。**
> **一个最常见的 rootfs（或者说容器镜像）会包括 `/bin`、`/etc`、`/proc` 等等目录和文件。**

> [!warning] 易错点：rootfs 不含内核
> **rootfs 只是一个操作系统所包含的文件、配置和目录，并不包括操作系统内核。**
> **在 Linux 操作系统中，这两部分是分开存放的**，**操作系统只有在开机启动时才会加载指定版本的内核镜像**。
> **→ 同一台机器上的所有容器，都共享宿主机操作系统的内核。**
> **如果你的应用程序需要配置内核参数、加载额外的内核模块，以及跟内核进行直接的交互，它对于该机器上的所有容器来说是一个"全局变量"** —— **这是容器相比于虚拟机的主要缺陷之一**。

#### 7.4 一致性：rootfs 带来的最大价值

> [!note] 核心结论（必背）
> **正是由于 rootfs 的存在，容器才有了一个被反复宣传至今的重要特性：一致性。**
> **由于 rootfs 里打包的不只是应用，而是整个操作系统的文件和目录**，**也就意味着，应用以及它运行所需要的所有依赖，都被封装在了一起**。
> **→ 这就赋予了容器所谓的一致性：无论在本地、云端，还是在一台任何地方的机器上，用户只需要解压打包好的容器镜像，那么这个应用运行所需要的完整的执行环境就被重现出来了。**

#### 7.5 镜像分层：layer 与 UnionFS

> [!question] 棘手的问题
> **难道我每开发一个应用，或者升级一下现有的应用，都要重复制作一次 rootfs 吗？**

| 方案 | 问题 |
|---|---|
| **每做一步"有意义"的操作就保存一个 rootfs** | **一旦你的同事们修改了这个 rootfs，新旧两个 rootfs 之间就没有任何关系了** → **这样做的结果就是极度的碎片化** |
| **以增量的方式做修改**（推荐） | **所有人都只需要维护相对于 base rootfs 修改的增量内容，而不是每次修改都制造一个"fork"** |

> [!note] 层的概念（必背）
> **Docker 在镜像的设计中，引入了层（layer）的概念** —— **用户制作镜像的每一步操作，都会生成一个层，也就是一个增量 rootfs**。
> **→ 用到了一种叫作联合文件系统（Union File System）的能力。**

**UnionFS 的定义：**

> **Union File System 也叫 `UnionFS`，最主要的功能是将多个不同位置的目录联合挂载（union mount）到同一个目录下。**
> **比如，有两个目录 A 和 B，它们分别有两个文件** → **使用联合挂载的方式，将这两个目录挂载到一个公共的目录 C 上** → **如果你在目录 C 里对 a、b、x 文件做修改，这些修改也会在对应的目录 A、B 中生效。**

**AuFS（Docker 使用的改进版）：**

> **Docker 使用的 Union File System 是一种改进版，叫做 `AuFS`（Advance UnionFS）。**
> **它最关键的目录结构在 `/var/lib/docker` 路径下的 diff 目录。**

> [!info] 原书示例（`docker run -d ubuntu:latest sleep 3600`）
> 1. **Docker 就会从 Docker Hub 上拉取一个 Ubuntu 镜像到本地** —— **实际上就是一个 Ubuntu 操作系统的 rootfs**，**它的内容是 Ubuntu 操作系统的所有文件和目录**；
> 2. **不过，与之前讲述的 rootfs 稍微不同的是，Docker 镜像使用的 rootfs，往往由多个"层"组成**；
> 3. **这个 Ubuntu 镜像，实际上由五个层组成** —— **这五个层就是五个增量 rootfs，每一层都是 Ubuntu 操作系统文件与目录的一部分**；
> 4. **而在使用镜像时，Docker 会把这些增量联合挂载在一个统一的挂载点上**（等价于前面例子里的"/C"目录）。

**关键路径（必背）：**

| 路径 | 作用 |
|---|---|
| **`/var/lib/docker/aufs/diff`** | **镜像的层放置的目录** |
| **`/var/lib/docker/aufs/mnt`** | **各层被联合挂载的位置** |
| **`/sys/fs/aufs`** | **AuFS 的系统目录，记录各层被联合挂载的信息**（可通过 `si=xxxx` 内部 ID 查看） |

#### 7.6 三层结构：只读层 / Init 层 / 可读写层

> [!note] 容器 rootfs 的三层（必背）

```text
┌─────────────────────────────────────┐
│ 可读写层（容器 rootfs 最上面的一层）      │ ← 增/删/改 都发生在这里；Volume 挂载点也在此层
├─────────────────────────────────────┤
│ Init 层（Docker 单独生成的内部层）        │ ← 存放 /etc/hosts、/etc/resolv.conf 等
├─────────────────────────────────────┤
│ 只读层（来自镜像的 N 个增量 rootfs）      │ ← 共享，不可修改
└─────────────────────────────────────┘
        全部联合挂载到 /var/lib/docker/aufs/mnt
```

**① 可读写层（Read-Write Layer）**

- **它是这个容器的 rootfs 最上面的一层**；
- **在没有写入文件之前，这个目录是空的**；
- **一旦在容器里做了写操作，你修改产生的内容就会以增量的方式出现在这个层中**；

> [!note] 删除文件怎么做？—— whiteout（必背）
> **删除只读层里的一个文件呢？**
> **为了实现这样的删除操作，AuFS 会在可读写层创建一个 `whiteout` 文件，把只读层里的文件"遮挡"起来。**

- **最上面这个可读写层的作用，就是专门用来存放你修改 rootfs 后产生的增量** —— **无论是增、删、改，都发生在这里**；
- **而当我们使用完了这个被修改过的容器之后，还可以使用 `docker commit` 和 `push` 指令，保存这个被修改过的可读写层，并上传到 Docker Hub 上，供其他人使用**。

**② Init 层**

> [!note] 存在的理由（必背）
> **Init 层是 Docker 项目单独生成的一个内部层，专门用来存放 `/etc/hosts`、`/etc/resolv.conf` 等信息。**
> **这些文件本来属于只读的 Ubuntu 镜像的一部分**，**用户往往需要在启动容器时写入一些指定的值，比如 hostname**；
> **这些修改往往只对当前的容器有效**，**我们并不希望执行 `docker commit` 时，把这些信息连同可读写层一起提交掉。**

> [!tip] 一句话总结 Init 层
> **Init 层 = 把"每次启动都要改、但不该被提交"的那几个配置文件单独隔离出来的一层。**

### 第 8 章 白话容器基础（四）：重新认识 Docker 容器

#### 8.1 用 Docker 部署一个 Python 应用

> [!info] 示例应用逻辑
> **如果当前环境中有 `NAME` 这个环境变量，就把它打印在 "Hello" 后，否则就打印 "Hello world"**；**最后再打印出当前环境的 hostname**。
> **这个应用的依赖，则被定义在了同目录下的 `requirements.txt` 文件里。**

#### 8.2 Dockerfile 与镜像制作

> [!note] 核心考点
> **将这样一个应用容器化的第一步，是制作容器镜像 —— 使用 Dockerfile。**

| 原语 | 说明 |
|---|---|
| **`FROM`** | 例：`FROM "python:2.7-slim"` —— **免去了安装 Python 等语言环境的操作**。**否则这一段我们就得自己写安装 Python 的步骤** |
| **`CMD`** | 例：**`CMD ["python", "app.py"]` 等价于 `docker run <image> python app.py`** |
| **`ENTRYPOINT`** | **它和 `CMD` 都是 Docker 容器进程启动所必需的参数**，**完整执行格式是："ENTRYPOINT CMD"** |
| **`ADD`** | **指的是把当前目录（即 Dockerfile 所在的目录）里的文件，复制到指定容器内的目录当中** —— **注意：Dockerfile 里的原语并不都是指对容器内部的操作** |
| **`ENV`** | 设置环境变量（**即使原语本身没有明显地修改文件的操作，它对应的层也会存在，只不过在外界看来这个层是空的**） |

> [!warning] ENTRYPOINT 与 CMD 的关系（必背）
> **默认情况下，Docker 会为你提供一个隐含的 ENTRYPOINT，即：`/bin/sh -c`。**
> **所以，在不指定 ENTRYPOINT 时**（比如本例），**实际上运行在容器里的完整进程是：`/bin/sh -c "python app.py"`** ——
> **即 `CMD` 的内容就是 `ENTRYPOINT` 的参数。**

```dockerfile
# 使用官方提供的 Python 开发镜像作为基础镜像
FROM python:2.7-slim

# 将工作目录切换为 /app
WORKDIR /app

# 将当前目录下的所有内容复制到 /app 下
ADD . /app

# 使用 pip 命令安装这个应用所需要的依赖
RUN pip install --trusted-host pypi.python.org -r requirements.txt

# 允许外界访问容器的 80 端口
EXPOSE 80

# 设置环境变量
ENV NAME World

# 设置容器进程为：python app.py，即：这个 Python 应用的启动命令
CMD ["python", "app.py"]
```

#### 8.3 docker build / run / push

```bash
# 制作镜像：-t 给镜像加一个 Tag（起个好听的名字）
$ docker build -t helloworld .
# docker build 会自动加载当前目录下的 Dockerfile 文件，然后按顺序执行文件中的原语
# 这个过程实际上等同于：Docker 使用基础镜像启动了一个容器，然后在容器中依次执行 Dockerfile 中的原语

$ docker images          # 查看结果

# 启动容器：-p 4000:80 把容器内的 80 端口映射在宿主机的 4000 端口上
$ docker run -p 4000:80 helloworld
$ docker ps              # 查看运行中的容器
$ curl http://localhost:4000
# 否则就得先用 docker inspect 查看容器 IP，再访问 "http://<容器 IP 地址>:80"

# 上传镜像
$ docker login
$ docker tag helloworld geektime/helloworld:v1
$ docker push geektime/helloworld:v1
```

> [!note] 镜像仓库命名（必背）
> **`geektime` 是 Docker Hub 上的用户名，它的"学名"叫镜像仓库（Repository）**；**`/` 后面的 `helloworld` 是这个镜像的名字**，**而 `v1` 则是给这个镜像分配的版本号**。

> [!note] 关键结论
> **Dockerfile 中的每个原语执行后，都会生成一个对应的镜像层。**
> **即使原语本身并没有明显地修改文件的操作（比如 `ENV` 原语），它对应的层也会存在** —— **只不过在外界看来，这个层是空的**。

#### 8.4 docker exec 的实现原理：[[setns]]()

> [!question] `docker exec` 是怎么做到进入容器里的呢？
> **答：一个进程的 Namespace 信息在宿主机上是确确实实存在的，并且是以一个文件的方式存在。**

```bash
$ docker inspect --format '{{ .State.Pid }}' <container-id>     # 得到 PID，如 25686
$ ls -l /proc/25686/ns                                          # 查看该进程所有 Namespace 对应的文件
```

> [!note] 核心机制（必背）
> **一个进程的每种 Linux Namespace，都在它对应的 `/proc/[进程号]/ns` 下有一个对应的虚拟文件，并且链接到一个真实的 Namespace 文件上。**
> **有了这个文件，一个进程可以选择加入到某个进程已有的 Namespace 当中**，**从而达到"进入"这个进程所在容器的目的** —— **这正是 `docker exec` 的实现原理。**

> [!note] 依赖的系统调用（必背）
> **`docker exec` 所依赖的，乃是一个名叫 `setns()` 的 Linux 系统调用。**

```c
setns(argv[1] /* Namespace 文件路径，如 /proc/25686/ns/net */,
      ...     /* 你要在这个 Namespace 里运行的进程，如 /bin/bash */);
```

- **它一共接收两个参数**：
  1. **第一个参数是 `argv[1]`，即当前进程要加入的 Namespace 文件的路径**（如 `/proc/25686/ns/net`）；
  2. **第二个参数，则是你要在这个 Namespace 里运行的进程**（如 `/bin/bash`）。
- **在 `setns()` 执行后，当前进程就加入了这个文件对应的 Linux Namespace 当中了。**

> [!info] 原书验证
> **执行 `ifconfig` 查看网络设备时，会发现能看到的网卡"变少"了** —— **新创建的 `/bin/bash` 进程由于加入了容器进程（PID=25686）的 Network Namespace，它看到的网络设备与这个容器里是一样的**。
> **在宿主机上用 `ps` 找到这个 `set_ns` 程序执行的 `/bin/bash` 进程，其真实的 PID 是 28499**；**查看 `/proc/28499/ns/net`，会发现它与容器进程（PID=25686）指向的 Network Namespace 文件完全一样** —— **说明这两个进程共享了 `net:[4026532281]` 这个 Network Namespace**。

> [!tip] 延伸：`--net` 参数
> **Docker 还专门提供了一个参数，可以让你启动一个容器并"加入"到另一个容器的 Network Namespace 里，这个参数就是 `--net`**（如 `--net=container:4ddf4638572d`）。

#### 8.5 docker commit 与 Copy-on-Write

> [!note] 使用 `docker commit` 的典型原因
> **这个容器运行起来后，我又在里面做了一些操作，并且要把操作结果保存到镜像里。**

```bash
$ docker exec -it <container-id> /bin/sh      # 进入容器做修改
$ docker commit <container-id> geektime/helloworld:v2
```

> [!note] `docker commit` 的本质（必背）
> **`docker commit`，实际上就是在容器运行起来后，把最上层的"可读写层"，加上原先容器镜像的只读层，打包组成了一个新的镜像。**
> **当然，下面这些只读层在宿主机上是共享的，不会占用额外的空间。**

> [!note] Copy-on-Write（必背）
> **由于使用了联合文件系统，你在容器里对镜像 rootfs 所做的任何修改，都会被操作系统先复制到这个可读写层，然后再修改。**
> **→ 这就是所谓的：Copy-on-Write（写时复制）。**

### Docker Volume

> [!note] 两个待解决问题（Volume 存在的理由）
> **容器技术使用了 rootfs 机制和 Mount Namespace，构建出了一个同宿主机完全隔离开的文件系统环境。这时候，我们就需要考虑这样两个问题：**
> 1. **容器里进程新建的文件，怎么才能让宿主机获取到？**
> 2. **宿主机上的文件和目录，怎么才能让容器里的进程访问到？**

#### 两种 Volume 声明方式

```bash
# 方式一：不显式声明宿主机目录
$ docker run -v /test ...
# 方式二：显式声明宿主机目录
$ docker run -v /home:/test ...
```

| 方式 | 行为 |
|---|---|
| **第一种**（`-v /test`） | **由于你并没有显式声明宿主机目录，那么 Docker 就会默认在宿主机上创建一个临时目录 `/var/lib/docker/volumes/[VOLUME_ID]/_data`，然后把它挂载到容器的 `/test` 目录上** |
| **第二种**（`-v /home:/test`） | **Docker 就直接把宿主机的 `/home` 目录挂载到容器的 `/test` 目录上** |

#### Volume 的挂载时机与 bind mount

> [!note] 挂载时机（必背）
> **容器进程被创建之后，尽管开启了 Mount Namespace，但是在它执行 `chroot`（或者 `pivot_root`）之前，容器进程一直可以看到宿主机上的整个文件系统。**
> **而宿主机上的文件系统，也自然包括了我们要使用的容器镜像** —— **这个镜像的各个层保存在 `/var/lib/docker/aufs/diff` 目录下**，**在容器进程启动后，它们会被联合挂载在 `/var/lib/docker/aufs/mnt/` 目录中**，**这样容器所需的 rootfs 就准备好了**。
> **→ 所以，我们只需要在 rootfs 准备好之后、在执行 chroot 之前，把 Volume 指定的宿主机目录（比如 `/home`），挂载到指定的容器目录（比如 `/test`）在宿主机上对应的目录（即 `/var/lib/docker/aufs/mnt/[可读写层 ID]/test`）上，这个 Volume 的挂载工作就完成了。**

> [!note] bind mount（绑定挂载，必背）
> **这里要使用到的挂载技术，就是 Linux 的绑定挂载（bind mount）机制。**
> **它的主要作用就是：允许你将一个目录或者文件，而不是整个设备，挂载到一个指定的目录上。**
> **并且，这时你在该挂载点上进行的任何操作，只是发生在被挂载的目录或者文件上，而原挂载点的内容则会被隐藏起来且不受影响。**

> [!warning] 易错点：Volume 不会被 docker commit 提交
> **被挂载的宿主机目录既然挂载在容器 rootfs 的可读写层，它会不会被 `docker commit` 提交掉呢？不会！**
> **容器的镜像操作（比如 `docker commit`）都是发生在宿主机空间的。**
> **而由于 Mount Namespace 的隔离作用，宿主机并不知道这个绑定挂载的存在。**
> **→ 所以，在宿主机看来，容器中可读写层的 `/test` 目录（`/var/lib/docker/aufs/mnt/[可读写层 ID]/test`）始终是空的。**

#### 全章收尾：容器进程的全貌（必背）

> 容器进程 `python app.py`：
> - **运行在由 Linux Namespace 和 Cgroups 构成的隔离环境里**；
> - **而它运行所需要的各种文件**（如 `python`、`app.py`，以及**整个操作系统文件**）**则由多个联合挂载在一起的 rootfs 层提供**；
> - **这些 rootfs 层的最下层，是来自 Docker 镜像的只读层**；
> - **在只读层之上，是 Docker 自己添加的 Init 层**（用来存放被临时修改过的 `/etc/hosts` 等文件）；
> - **而 rootfs 的最上层是一个可读写层**，**它以 Copy-on-Write 的方式存放任何对只读层的修改**，**容器声明的 Volume 的挂载点，也出现在这一层**。

### 第 9 章 从容器到容器云：谈谈 Kubernetes 的本质

#### 9.1 容器的"一分为二"：静态视图与动态视图

> [!note] 核心考点（必背）
> **一个"容器"，实际上是一个由 Linux Namespace、Linux Cgroups 和 rootfs 三种技术构建出来的进程的隔离环境。**
> **一个正在运行的 Linux 容器，其实可以被"一分为二"地看待：**

| 视图 | 构成 | 名称 |
|---|---|---|
| **① 静态视图** | **一组联合挂载在 `/var/lib/docker/aufs/mnt` 上的 rootfs** | **"容器镜像"（Container Image）** |
| **② 动态视图** | **一个由 Namespace + Cgroups 构成的隔离环境** | **"容器运行时"（Container Runtime）** |

> [!note] 关键推论
> **作为一名开发者，我并不关心容器运行时的差异。**
> **因为，在整个"开发 - 测试 - 发布"的流程中，真正承载着容器信息进行传递的，是容器镜像，而不是容器运行时。**

#### 9.2 Kubernetes 要解决的问题

> [!question] Kubernetes 项目要解决的问题是什么？编排？调度？容器云？还是集群管理？
> **实际上，这个问题到目前为止都没有固定的答案** —— **因为在不同的发展阶段，Kubernetes 需要着重解决的问题是不同的**。

> [!note] 期望与定位
> **希望 Kubernetes 能给我提供路由网关、水平扩展、监控、备份、灾难恢复等一系列运维能力。**
> **这不就是经典 PaaS（比如 Cloud Foundry）项目的能力吗？**
> **如果 Kubernetes 项目只是停留在拉取用户镜像、运行容器，以及提供常见的运维功能的话**，**那么别说跟"原生"的 Docker Swarm 项目竞争了，哪怕跟经典的 PaaS 项目相比也难有什么优势可言。**

#### 9.3 全局架构：Master 与 Node


![[Pasted image 20261022083844.png]]

![[Pasted image 20261022084040.png]]

> [!note] 控制节点（Master）的三个紧密协作组件（必背）
> | 组件 | 职责 |
> |---|---|
> | **`kube-apiserver`** | **负责 API 服务** |
> | **`kube-scheduler`** | **负责调度** |
> | **`kube-controller-manager`** | **负责容器编排** |
>
> **整个集群的持久化数据，则由 `kube-apiserver` 处理后保存在 `Etcd` 中。**

> [!warning] 原文标注（拼写笔误）
> 语料中写为 **"Ectd"**，标准写法应为 **`Etcd`**。此处标注为原文笔误（后文亦写作 Etcd）。

> [!note] 计算节点（Node）的核心：`kubelet`（必背四条职责）
> **计算节点上最核心的部分，则是一个叫作 `kubelet` 的组件。**

| # | 职责 | 依赖接口 |
|---|---|---|
| ① | **`kubelet` 主要负责同容器运行时（比如 Docker 项目）打交道** | **CRI（Container Runtime Interface）** —— **这个远程调用接口定义了容器运行时的各项核心操作**，**比如：启动一个容器需要的所有参数** |
| ② | **通过 gRPC 协议同 `Device Plugin` 插件进行交互** | **Device Plugin 是 Kubernetes 用来管理 GPU 等宿主机物理设备的主要组件**，**也是基于 Kubernetes 进行机器学习训练、高性能作业支持等工作必须关注的功能** |
| ③ | **调用网络插件为容器配置网络** | **CNI（Container Networking Interface）** |
| ④ | **调用存储插件为容器配置持久化存储** | **CSI（Container Storage Interface）** |

> [!note] [[CRI]] / [[OCI]] 的分层（必背）
> **Kubernetes 项目并不关心你部署的是什么容器运行时、使用的什么技术实现** —— **只要你的这个容器运行时能够运行标准的容器镜像，它就可以通过实现 [[CRI]] 接入到 [[Kubernetes]] 项目当中**。
> **而具体的容器运行时（比如 Docker 项目），则一般通过 `OCI` 这个容器运行时规范同底层的 Linux 操作系统进行交互** —— **即：把 CRI 请求翻译成对 Linux 操作系统的调用（操作 Linux Namespace 和 Cgroups 等）**。

```text
kubelet ──CRI──► 容器运行时(Docker/containerd) ──OCI──► Linux OS (Namespace + Cgroups)
   ├─── gRPC ──► Device Plugin (GPU 等)
   ├─── CNI  ──► 网络插件
   └─── CSI  ──► 存储插件
```

#### 9.4  Kubernetes 的核心设计思想：定义任务之间的关系

> [!note] 核心考点（必背）
> **Kubernetes 项目最主要的设计思想是：从更宏观的角度，以统一的方式来定义任务之间的各种关系，并且为将来支持更多种类的关系留有余地。**

> [!note] 关系分类一："紧密交互" → **Pod**
> **Kubernetes 项目对容器间的"访问"进行了分类**，**首先总结出了一类非常常见的"紧密交互"的关系**：
> - **这些应用之间需要非常频繁的交互和访问**；**又或者，它们会直接通过本地文件进行信息交换**。
>
> | 环境 | 部署方式 |
> |---|---|
> | **常规环境** | **这些应用往往会被直接部署在同一台机器上**，**通过 Localhost 通信**，**通过本地磁盘目录交换文件** |
> | **Kubernetes** | **这些容器则会被划分为一个"Pod"**，**Pod 里的容器共享同一个 Network Namespace、同一组数据卷**，**从而达到高效率交换信息的目的** |

> [!note] 关系分类二："访问关系" → **Service**
> **对于另外一种更为常见的需求，比如 Web 应用与数据库之间的访问关系，Kubernetes 项目则提供了一种叫作"Service"的服务。**
> - **像这样的两个应用，往往故意不部署在同一台机器上** —— **这样即使 Web 应用所在的机器宕机了，数据库也完全不受影响**；
> - **可是，对于一个容器来说，它的 IP 地址等信息不是固定的** → **Web 应用又怎么找到数据库容器的 Pod 呢？**
> - **→ Kubernetes 的做法是给 Pod 绑定一个 `Service` 服务**，**而 Service 服务声明的 IP 地址等信息是"终生不变"的**。
> - **这个 Service 服务的主要作用，就是作为 Pod 的代理入口（Portal）**，**从而代替 Pod 对外暴露一个固定的网络地址**；
> - **而 Service 后端真正代理的 Pod 的 IP 地址、端口等信息的自动更新、维护，则是 Kubernetes 项目的职责。**

#### 9.5 从容器到 Pod 再到各种对象的演进（必背）

> [!note] 演进链条（沿着"关系"和"形态"两条线扩展）
> | # | 需求 | 解决方案 |
> |---|---|---|
> | ① | **从容器这个最基础的概念出发，首先遇到了容器间"紧密协作"关系的难题** | **扩展到了 `Pod`** |
> | ② | **有了 Pod 之后，希望能一次启动多个应用的实例** | **需要 `Deployment` 这个 Pod 的多实例管理器** |
> | ③ | **有了这样一组相同的 Pod 后，又需要通过一个固定的 IP 地址和端口以负载均衡的方式访问它** | **于是就有了 `Service`** |
> | ④ | **如果两个不同 Pod 之间不仅有"访问关系"，还要求在发起时加上授权信息**（最典型的例子：**Web 应用对数据库访问时需要 Credential，即数据库的用户名和密码**） | **`Secret`** —— **它其实是一个保存在 Etcd 里的键值对数据**。**把 Credential 信息以 Secret 的方式存在 Etcd 里，Kubernetes 就会在你指定的 Pod（比如 Web 应用的 Pod）启动时，自动把 Secret 里的数据以 Volume 的方式挂载到容器里**，**这样这个 Web 应用就可以访问数据库了** |
> | ⑤ | **应用运行的形态**（**影响"如何容器化这个应用"的第二个重要因素**） | **`Job`**（**描述一次性运行的 Pod，比如大数据任务**）、**`DaemonSet`**（**描述每个宿主机上必须且只能运行一个副本的守护进程服务**）、**`CronJob`**（**用于描述定时任务**）等等 |

#### 9.6 声明式 API

> [!note] Kubernetes 推崇的使用方法（必背）
> 1. **首先，通过一个"编排对象"，比如 `Pod`、`Job`、`CronJob` 等，来描述你试图管理的应用**；
> 2. **然后，再为它定义一些"服务对象"，比如 `Service`、`Secret`、`Horizontal Pod Autoscaler`（自动水平扩展器）等** —— **这些对象会负责具体的平台级功能**。
>
> **→ 这种使用方法，就是所谓的"声明式 API"。**
> **这种 API 对应的"编排对象"和"服务对象"，都是 Kubernetes 项目中的 API 对象（API Object）。**

#### 9.7 调度 vs 编排：Kubernetes 的本质

> [!note] 两个概念的分野（必背）
> | 概念 | 说明 | 擅长者 |
> |---|---|---|
> | **调度** | **把一个容器，按照某种规则，放置在某个最佳节点上运行起来** | **过去很多的集群管理项目（比如 `Yarn`、`Mesos`，以及 `Swarm`）所擅长的** |
> | **编排** | **按照用户的意愿和整个系统的规则，完全自动化地处理好容器之间的各种关系** | **Kubernetes 项目所擅长的** |

> [!note] 结论（全书核心论断，必背）
> **Kubernetes 项目的本质，是为用户提供一个具有普遍意义的容器编排工具。**

## 第 3 部分 Kubernetes 集群搭建与实践

> [!abstract] 本部分主线
> 一章讲透 **kubeadm**：为什么需要它（容器化应用的真正难点在"编排关系"）→ 它的工作原理（[[kubelet]] 跑在宿主机、其余组件用容器）→ `kubeadm init` 的**九步流程** → `kubeadm join` 为什么需要 bootstrap token → 如何用 YAML 自定义部署参数，以及**kubeadm 不能用于生产环境**的原因。

### 第 10 章 Kubernetes 一键部署利器：kubeadm

> [!tip] 章首导入：容器化的真正难点
> **更深入的学习容器技术的关键在于，如何使用这些技术来"容器化"你的应用。**

> [!info] 原书示例：容器化 Cassandra 这样的分布式系统
> **单单通过 Docker 把一个 Cassandra 镜像跑起来是没用的**，**关键在于如何处理好这些 Cassandra 容器之间的编排关系**。
> 具体要回答的问题：
> - **哪些 Cassandra 容器是主，哪些是从？**
> - **主从容器如何区分？**
> - **它们之间又如何进行自动发现和通信？**
> - **Cassandra 容器的持久化数据又如何保持？**
>
> **→ 这也是为什么我们要反复强调 Kubernetes 项目的主要原因：**
> **这个项目体现出来的容器化"表达能力"，具有独有的先进性和完备性。**
> **这就使得它不仅能运行 Java Web 与 MySQL 这样的常规组合，还能够处理 Cassandra 容器集群等复杂编排问题。**

> [!note] kubeadm 的目标（必背）
> **这个项目的目的，就是要让用户能够通过这样两条指令完成一个 Kubernetes 集群的部署：**

```bash
# 创建一个 Master 节点
$ kubeadm init

# 将一个 Node 节点加入到当前集群中
$ kubeadm join <Master 节点的 IP 和端口>
```

#### 10.1 kubeadm 的工作原理

> [!note] 传统做法
> **在部署 Kubernetes 时，它的每一个组件都是一个需要被执行的、单独的二进制文件。**
> **所以不难想象，SaltStack 这样的运维工具或者由社区维护的脚本的功能，就是要把这些二进制文件传输到指定的机器当中，然后编写控制脚本来启停这些组件。**

> [!question] 为什么不用容器部署 Kubernetes 呢？
> **答：这样做会带来一个很麻烦的问题，即：如何容器化 `kubelet`。**
> **因为 `kubelet` 除了跟容器运行时打交道外，在配置容器网络、管理容器数据卷时，都需要直接操作宿主机。**
> **如果现在 kubelet 本身就运行在一个容器里，那么直接操作宿主机就会变得很麻烦。**

> [!note] kubeadm 的妥协方案（必背）
> **kubeadm 选择了一种妥协方案：**
> 1. **把 `kubelet` 直接运行在宿主机上**；
> 2. **然后使用容器部署其他的 Kubernetes 组件**。

> [!tip] 因此 kubeadm 的第一步
> **所以，你使用 kubeadm 的第一步，是在机器上手动安装 `kubeadm`、`kubelet` 和 `kubectl` 这三个二进制文件。**
> **接下来，你就可以使用 `kubeadm init` 部署 Master 节点了。**

#### 10.2 kubeadm init 的工作流程

> [!note] 九步流程（必背）

**① Preflight Checks（预检查）**

> **当你执行 `kubeadm init` 指令后，kubeadm 首先要做的，是一系列的检查工作，以确定这台机器可以用来部署 Kubernetes。**

**② 生成证书与目录**

> **在通过了 Preflight Checks 之后，kubeadm 要为你生成 Kubernetes 对外提供服务所需的各种证书和对应的目录。**
> **Kubernetes 对外提供服务时，除非专门开启"不安全模式"，否则都要通过 HTTPS 才能访问 `kube-apiserver`** → **这就需要为 Kubernetes 集群配置好证书文件**。

| 路径 / 文件 | 说明 |
|---|---|
| **`/etc/kubernetes/pki`** | **kubeadm 为 Kubernetes 项目生成的证书文件都放在 Master 节点的这个目录下** |
| **`ca.crt` + `ca.key`** | **这个目录下最主要的证书文件是 `ca.crt` 和对应的私钥 `ca.key`** |
| **`apiserver-kubelet-client.crt` + `.key`** | **用户使用 `kubectl` 获取容器日志等 streaming 操作时，需要通过 `kube-apiserver` 向 `kubelet` 发起请求，这个连接也必须是安全的** → **kubeadm 为这一步生成的是 `apiserver-kubelet-client.crt` 文件，对应的私钥是 `apiserver-kubelet-client.key`** |
| **自定义** | **你可以选择不让 kubeadm 为你生成这些证书，而是拷贝现有的证书到如下证书的目录里** |

**③ 生成访问 kube-apiserver 的配置文件**

> **证书生成后，kubeadm 接下来会为其他组件生成访问 kube-apiserver 所需的配置文件。**
> **这些文件的路径是：`/etc/kubernetes/xxx.conf`。**

**④ 为 Master 组件生成 Pod 配置文件（Static Pod）**

> **接下来，kubeadm 会为 Master 组件生成 Pod 配置文件。**
> **Kubernetes 有三个 Master 组件 —— `kube-apiserver`、`kube-controller-manager`、`kube-scheduler`**，**而它们都会被使用 Pod 的方式部署起来**。

> [!question] 这时 Kubernetes 集群尚不存在，难道 kubeadm 会直接执行 `docker run` 来启动这些容器吗？
> **答：不会。在 Kubernetes 中，有一种特殊的容器启动方法叫做"Static Pod"。**
> **它允许你把要部署的 Pod 的 YAML 文件放在一个指定的目录里（`/etc/kubernetes/manifests` 路径下）**；
> **这样，当这台机器上的 `kubelet` 启动时，它会自动检查这个目录，加载所有的 Pod YAML 文件，然后在这台机器上启动它们。**

**⑤ kubelet 的地位**

> [!note] 核心结论
> **`kubelet` 在 Kubernetes 项目中的地位非常高** —— **在设计上它就是一个完全独立的组件**，**而其他 Master 组件，则更像是辅助性的系统容器**。

**⑥ 启动 Master 组件并做健康检查**

> **而一旦这些 YAML 文件出现在被 kubelet 监视的 `/etc/kubernetes/manifests` 目录下，kubelet 就会自动创建这些 YAML 文件中定义的 Pod**（即 Master 组件的容器）。
> **Master 容器启动后，kubeadm 会通过检查 `localhost:6443/healthz` 这个 Master 组件的健康检查 URL，等待 Master 组件完全运行起来**。

**⑦ 生成 bootstrap token**

> **然后，kubeadm 就会为集群生成一个 bootstrap token。**
> **在后面，只要持有这个 token，任何一个安装了 `kubelet` 和 `kubeadm` 的节点，都可以通过 `kubeadm join` 加入到这个集群当中。**

**⑧ 保存 cluster-info**

> **在 token 生成之后，kubeadm 会将 `ca.crt` 等 Master 节点的重要信息，通过 `ConfigMap` 的方式保存在 `Etcd` 当中，供后续部署 Node 节点使用。**
> **这个 ConfigMap 的名字是 `cluster-info`。**

**⑨ 安装默认插件**

> **`kubeadm init` 的最后一步，就是安装默认插件。**
> **Kubernetes 默认 `kube-proxy` 和 `DNS` 这两个插件是必须安装的** —— **它们分别用来提供整个集群的服务发现和 DNS 功能**。
> **其实，这两个插件也只是两个容器镜像而已，所以 kubeadm 只要用 Kubernetes 客户端创建两个 Pod 就可以了。**

#### 10.3 kubeadm join 的工作流程

> [!question] 为什么执行 `kubeadm join` 需要 bootstrap token？
> **答（三步推理，必背）：**
> 1. **任何一台机器想要成为 Kubernetes 集群中的一个节点，就必须在集群的 `kube-apiserver` 上注册。**
> 2. **可是，要想跟 apiserver 打交道，这台机器就必须要获取到相应的证书文件（CA 文件）。**
> 3. **可是，为了能够一键安装，我们就不能让用户去 Master 节点上手动拷贝这些文件。**
>
> **→ 所以，kubeadm 至少需要发起一次"不安全模式"的访问到 `kube-apiserver`，从而拿到保存在 ConfigMap 中的 `cluster-info`（它保存了 APIServer 的授权信息）。**
> **→ 而 `bootstrap token`，扮演的就是这个过程中的安全验证的角色。**

#### 10.4 配置 kubeadm 的部署参数

> [!question] 要指定 kube-apiserver 的启动参数，该怎么办？
> **答：强烈推荐在使用 `kubeadm init` 部署 Master 节点时，使用下面这条指令：**

```bash
$ kubeadm init --config kubeadm.yaml
```

> **这时，你就可以给 kubeadm 提供一个 YAML 文件（比如 `kubeadm.yaml`）** —— **通过指定这样一个部署参数配置文件，你就可以很方便地在这个文件里填写各种自定义的部署参数了。**

```yaml
apiVersion: kubeadm.k8s.io/v1alpha1
kind: MasterConfiguration
api:
  advertiseAddress: 192.168.0.102      # kube-apiserver 的 advertiseAddress（Node 节点用来连 apiserver）
  bindPort: 6443                        # kube-apiserver 的监听端口
networking:
  dnsDomain: cluster.local
  serviceSubnet: 10.96.0.0/12
  podSubnet: 10.244.0.0/16
kubernetesVersion: v1.11.1
```

> [!warning] 易错点：kubeadm 能用于生产环境吗？—— **不能**
> **因为 kubeadm 目前最欠缺的是：一键部署一个高可用的 Kubernetes 集群。**
> **即：`Etcd`、`Master` 组件都应该是多节点集群，而不是现在这样的单点。**
> **→ 这当然也正是 kubeadm 接下来发展的主要方向。**

## 第 4 部分 容器编排与 Kubernetess 作业管理

> [!warning] 原文拼写标注
> 源文件名为 **`第4部分 容器编排与Kubernetess作业管理.docx`** —— **`Kubernetess` 多了一个 `s`，系原文拼写笔误**。
> 本笔记**照原文引用时保留该拼写**（如本节标题、下方"未纳入源文件"表格），正文中出现 `Kubernetes` 的地方仍按正确拼写书写。另：第 10 章正文中亦有 "在部署 kubernetess 时" 的同样笔误。

> [!abstract] 本部分主线
> 五章回答"**[[Kubernetes]] 怎么[[编排]]**"：**第 13 章** 为什么需要 Pod（进程组 → 超亲密关系 → 容器设计模式）→ **第 14 章** Pod 对象的基本字段与生命周期 → **第 15 章** Projected Volume、健康检查与恢复机制、PodPreset → **第 16 章** 控制器模型与控制循环 → **第 17 章** Deployment / ReplicaSet / 滚动更新 / 版本回滚。

### 第 13 章 为什么我们需要 Pod？

> [!note] 核心定义（必背）
> **Pod 是 Kubernetes 项目中最小的 API 对象。**
> **换一个更专业的说法：Pod 是 Kubernetes 项目的原子调度单位。**

> [!question] 为什么 Kubernetes 项目又突然搞出一个 Pod 来呢？

> [!note] 三个类比（本书最经典的比喻，必背）
> | 概念 | 类比 |
> |---|---|
> | **容器的本质** | **进程** |
> | **容器** | **未来云计算系统中的进程** |
> | **容器镜像** | **这个系统里的 ".exe" 安装包** |
> | **Kubernetes** | **操作系统！** |

> [!note] 进程组（process group）
> **在 Linux 中，进程不是孤立的，而是属于某个进程组** —— **这样对进程操作更方便，只需要把信号发送给某个进程组即可**。

> [!note] 核心结论
> **Kubernetes 项目所做的，其实就是将"进程组"的概念映射到了容器技术中** —— **将一些应用之间有着密切协作关系、使得它们必须部署在同一台机器上的容器，映射到"同一个组"中**。

#### 13.1 容器的"单进程模型"到底指什么

> [!warning] 易错点（必背）
> **容器的"单进程模型"，并不是指容器里只能运行"一个"进程，而是指容器没有管理多个进程的能力。**
> **因为容器里 PID=1 的进程就是应用本身，其他的进程都是这个 PID=1 进程的子进程。**
> **可是，用户编写的应用，并不能够像正常操作系统里的 `init` 进程或者 `systemd` 那样拥有进程管理的功能。**

> [!info] 原书例子
> **你的应用是一个 Java Web 程序（PID=1），然后你执行 `docker exec` 在后台启动了一个 Nginx 进程（PID=3）。**
> **可是，当这个 Nginx 进程异常退出的时候，你该怎么知道呢？**
> **这个进程退出后的垃圾收集工作，又应该由谁去做呢？**

#### 13.2 成组调度（gang scheduling）的反例

> [!info] 原书示例：容器化 rsyslogd
> **`rsyslogd` 由三个进程组成**：**一个 `imklog` 模块，一个 `imuxsock` 模块，一个 `rsyslogd` 自己的 main 函数主进程**。
> **要把 rsyslogd 这个应用容器化，这三个模块必须被分别制作成三个不同的容器**，**它们设置的内存配额都是 1 GB**。

**用 Docker Swarm 会遇到的问题：**

1. **为了能够让这三个容器都运行在同一台机器上，就必须在另外两个容器上设置一个 `affinity=main`（与 main 容器有亲密性）的约束** —— **即：它们俩必须和 main 容器运行在同一台机器上**；
2. **然后顺序执行 `docker run main`、`docker run imklog`、`docker run imuxsock`**，创建这三个容器；
3. **这三个容器都会进入 Swarm 的待调度队列**；
4. **然后，`main` 容器和 `imklog` 容器都先后出队，并被调度到了 `node-2` 上**（**这个情况是完全有可能的**）；
5. **可是，当 `imuxsock` 容器出队开始被调度时，Swarm 就有点懵了**：
   - **`node-2` 上的可用资源只有 0.5 GB 了，并不足以运行 `imuxsock` 容器**；
   - **可是，根据 `affinity=main` 的约束，`imuxsock` 容器又只能运行在 `node-2` 上。**

> [!note] 结论
> **这就是一个典型的成组调度（gang scheduling）没有被妥善处理的例子。**

**Kubernetes 的解法：**

> [!note] 核心结论
> **到了 Kubernetes 项目里，这样的问题就迎刃而解了：Pod 是 Kubernetes 里的原子调度单位。**
> **这就意味着，Kubernetes 项目的调度器，是统一按照 Pod 而非容器的资源需求进行计算的。**
> **像 `imklog`、`imuxsock` 和 `main` 函数主进程这样的三个容器，正是一个典型的由三个容器组成的 Pod。**
> **Kubernetes 项目在调度时，自然就会去选择可用内存等于 3 GB 的 `node-1` 节点进行绑定，而根本不会考虑 `node-2`。**

> [!note] "超亲密关系"的典型特征（必背）
> **像这样容器间的紧密协作，我们可以称为"超亲密关系"。** 这些容器的典型特征包括但不限于：
> - **互相之间会发生直接的文件交换**；
> - **使用 localhost 或者 Socket 文件进行本地通信**；
> - **会发生非常频繁的远程调用**；
> - **需要共享某些 Linux Namespace**（比如，**一个容器要加入另一个容器的 Network Namespace**）。

> [!note] 更重要的意义
> **如果只是处理"超亲密关系"这样的调度问题，Kubernetes 项目肯定可以在调度器层面给它解决掉，没必要使用 Pod。**
> **因此，Pod 在 Kubernetes 项目里还有更重要的意义，那就是：容器设计模式。**

#### 13.3 Pod 的实现原理

> [!note] 核心事实（必背）
> **首先，关于 Pod 最重要的一个事实是：它只是一个逻辑概念。**
> **Kubernetes 真正处理的，还是宿主机操作系统上 Linux 容器的 Namespace 和 Cgroups**，**而并不存在一个所谓的 Pod 的边界或者隔离环境**。

> [!note] Pod 的定义
> **Pod 其实是一组共享了某些资源的容器。**
> **Pod 里的所有容器，共享的是同一个 Network Namespace，并且可以声明共享同一个 Volume。**

> [!question] 用 `docker run --net=B --volumes-from=B` 手动实现不行吗？
> **答：如果真这样做的话，容器 B 就必须比容器 A 先启动** —— **这样一个 Pod 里的多个容器就不是对等关系，而是拓扑关系了。**

> [!note] Infra 容器（必背）
> **所以，在 Kubernetes 项目里，[[Pod]] 的实现需要使用一个中间容器，这个容器叫作 [[Infra容器|Infra 容器]]。**
> **在这个 Pod 中，Infra 容器永远都是第一个被创建的容器**，**而其他用户定义的容器，则通过 Join Network Namespace 的方式，与 Infra 容器关联在一起**。

```text
              ┌──────────── Pod（逻辑概念）────────────┐
              │  Infra 容器（k8s.gcr.io/pause）        │ ← 永远第一个创建，Hold 住 Network Namespace
              │      ▲                ▲               │
              │  Join Net NS      Join Net NS         │
              │      │                │               │
              │  容器 A            容器 B              │ ← 用户容器，对等关系
              └───────────────────────────────────────┘
```

> [!note] pause 镜像（必背）
> **在 Kubernetes 项目里，Infra 容器一定要占用极少的资源**，**所以它使用的是一个非常特殊的镜像，叫作：`k8s.gcr.io/pause`**。
> **这个镜像是一个用汇编语言编写的、永远处于"暂停"状态的容器**，**解压后的大小也只有 100~200 KB 左右**。

> [!note] Infra 容器带来的五条结论（必背）
> **在 Infra 容器"Hold 住" Network Namespace 后，用户容器就可以加入到 Infra 容器的 Network Namespace 当中了。**
> **所以，如果你查看这些容器在宿主机上的 Namespace 文件，它们指向的值一定是完全一样的。** 这也就意味着，对于 Pod 里的容器 A 和容器 B 来说：
> 1. **它们可以直接使用 localhost 进行通信**；
> 2. **它们看到的网络设备跟 Infra 容器看到的完全一样**；
> 3. **一个 Pod 只有一个 IP 地址** —— **也就是这个 Pod 的 Network Namespace 对应的 IP 地址**；
> 4. **当然，其他的所有网络资源，都是一个 Pod 一份，并且被该 Pod 中的所有容器共享**；
> 5. **Pod 的生命周期只跟 Infra 容器一致，而与容器 A 和 B 无关**。

> [!tip] 对网络插件开发者的启示（重要）
> **对于同一个 Pod 里面的所有用户容器来说，它们的进出流量，也可以认为都是通过 Infra 容器完成的。**
> **这一点很重要**，因为：
> - **将来如果你要为 Kubernetes 开发一个网络插件时，应该重点考虑的是如何配置这个 Pod 的 Network Namespace**，**而不是每一个用户容器如何使用你的网络配置** —— **这是没有意义的**；
> - **如果你的网络插件需要在容器里安装某些包或者配置才能完成的话，是不可取的** —— **因为 Infra 容器镜像的 rootfs 里几乎什么都没有，没有你随意发挥的空间**；
> - **当然，这同时也意味着你的网络插件完全不必关心用户容器的启动与否**，**而只需要关注如何配置 Pod，也就是 Infra 容器的 Network Namespace 即可**。

**共享 Volume 的实现：**

> [!note] 核心结论
> **共享 Volume 就简单多了：Kubernetes 项目只要把所有 Volume 的定义都设计在 Pod 层级即可。**
> **一个 Volume 对应的宿主机目录对于 Pod 来说就只有一个**，**Pod 里的容器只要声明挂载这个 Volume，就一定可以共享这个 Volume 对应的宿主机目录**。

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: two-containers
spec:
  restartPolicy: Never
  volumes:
  - name: shared-data
    hostPath:
      path: /data
  containers:
  - name: nginx-container
    image: nginx
    volumeMounts:
    - name: shared-data
      mountPath: /usr/share/nginx/html
  - name: debian-container
    image: debian
    volumeMounts:
    - name: shared-data
      mountPath: /pod-data
    command: ["/bin/sh"]
    args: ["-c", "echo Hello from the debian container > /pod-data/index.html"]
```

> **`debian-container` 和 `nginx-container` 都声明挂载了 `shared-data` 这个 Volume。**
> **这就是为什么 `nginx-container` 可以从它的 `/usr/share/nginx/html` 目录中，读取到 `debian-container` 生成的 `index.html` 文件的原因。**

#### 13.4 容器设计模式：[[sidecar]]

> [!note] 设计思想（必背）
> **Pod 这种"超亲密关系"容器的设计思想，实际上就是希望：当用户想在一个容器里跑多个功能并不相关的应用时，应该优先考虑它们是不是更应该被描述成一个 Pod 里的多个容器。**

> [!info] 典型例子一：WAR 包与 Web 服务器
> **假如你现在只能用 Docker 来做这件事情，那该如何处理这个组合关系呢？**
>
> | 方法 | 问题 |
> |---|---|
> | **① 把 WAR 包直接放在 Tomcat 镜像的 webapps 目录下，做成一个新镜像运行** | **这时候，如果你要更新 WAR 包的内容，或者要升级 Tomcat 镜像，就要重新制作一个新的发布镜像** —— **非常麻烦** |
> | **② 不管 WAR 包，永远只发布一个 Tomcat 容器，但 webapps 目录声明一个 `hostPath` 类型的 Volume，把宿主机上的 WAR 包挂载进去** | **这样你就必须要解决一个问题：如何让每一台宿主机都预先准备好这个存储有 WAR 包的目录？** → **这样来看，你只能独立维护一套分布式存储系统了** |
>
> **→ 有了 Pod 之后，这样的问题就很容易解决了**：**我们可以把 WAR 包和 Tomcat 分别做成镜像，然后把它们作为一个 Pod 里的两个容器"组合"在一起。**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: javaweb-2
spec:
  initContainers:
  - image: geektime/sample:v2
    name: war
    command: ["cp", "/sample.war", "/app"]
    volumeMounts:
    - mountPath: /app
      name: app-volume
  containers:
  - image: geektime/tomcat:7.0
    name: tomcat
    command: ["sh","-c","/root/apache-tomcat-7.0.42-v2/bin/start.sh"]
    volumeMounts:
    - mountPath: /root/apache-tomcat-7.0.42-v2/webapps
      name: app-volume
    ports:
    - containerPort: 8080
      hostPort: 8001
  volumes:
  - name: app-volume
    emptyDir: {}
```

> [!note] Init Container 的语义（必背）
> **在这个 Pod 中，我们定义了两个容器。WAR 包容器的类型不再是一个普通容器，而是一个 `Init Container` 类型的容器。**
> **在 Pod 中，所有 `Init Container` 定义的容器，都会比 `spec.containers` 定义的用户容器先启动。**
> **并且，Init Container 容器会按顺序逐一启动**，**而直到它们都启动并且退出了，用户容器才会启动。**
>
> **→ 所以，这个 Init Container 类型的 WAR 包容器启动后，执行了一句 `cp /sample.war /app`**，**把应用的 WAR 包拷贝到 `/app` 目录下，然后退出**；**而后这个 `/app` 目录，就挂载了一个名叫 `app-volume` 的 Volume**；**Tomcat 容器同样声明了挂载 `app-volume` 到自己的 `webapps` 目录下**。

> [!note] sidecar 模式（必背）
> **实际上，这个所谓的"组合"操作，正是容器设计模式里最常用的一种模式，它的名字叫：sidecar。**
> **sidecar 指的就是我们可以在一个 Pod 中，启动一个辅助容器，来完成一些独立于主进程（主容器）之外的工作。**
> **比如，在这个应用 Pod 中，Tomcat 容器是我们要使用的主容器，而 WAR 包容器的存在，只是为了给它提供一个 WAR 包而已。**
> **→ 所以，我们用 Init Container 的方式优先运行 WAR 包容器，扮演了一个 sidecar 的角色。**

#### 13.5 总结：Pod 的本质与迁移方法论

> [!warning] 常见误区
> **事实上，直到现在，仍有很多人把容器跟虚拟机相提并论，他们把容器当做性能更好的虚拟机，喜欢讨论如何把应用从虚拟机无缝地迁移到容器中。**
> **但实际上，无论是从具体的实现原理，还是从使用方法、特性、功能等方面，容器与虚拟机几乎没有任何相似的地方**；**也不存在一种普遍的方法，能够把虚拟机里的应用无缝迁移到容器中。**
> **因为，容器的性能优势，必然伴随着相应缺陷，即：它不能像虚拟机那样，完全模拟本地物理机环境中的部署方法。**

> [!note] "上云"的本质
> **所以，这个"上云"工作的完成，最终还是要靠深入理解容器的本质，即：进程。**
> **实际上，一个运行在虚拟机里的应用，哪怕再简单，也是被管理在 `systemd` 或者 `supervisord` 之下的一组进程，而不是一个进程。** **这跟本地物理机上应用的运行方式其实是一样的。** **这也是为什么，从物理机到虚拟机之间的应用迁移，往往并不困难。**
> **可是对于容器来说，一个容器永远只能管理一个进程。更确切地说，一个容器，就是一个进程。这是容器技术的"天性"，不可能被修改。**
> **→ 所以，将一个原本运行在虚拟机里的应用"无缝迁移"到容器中的想法，实际上跟容器的本质是相悖的。**

> [!note] Pod 本质的最终表述（必背）
> **你现在可以这么理解 Pod 的本质：**
> **Pod，实际上是在扮演传统基础设施里"虚拟机"的角色；而容器，则是这个虚拟机里运行的用户程序。**

> [!tip] 迁移方法论（必背四步）
> **当你需要把一个运行在虚拟机里的应用迁移到 Docker 容器中时：**
> 1. **一定要仔细分析到底有哪些进程（组件）运行在这个虚拟机里**；
> 2. **然后，你就可以把整个虚拟机想象成为一个 Pod**；
> 3. **把这些进程分别做成容器镜像**；
> 4. **把有顺序关系的容器，定义为 `Init Container`。**
>
> **→ 这才是更加合理的、松耦合的容器编排诀窍，也是从传统应用架构，到"微服务架构"最自然的过渡方式。**

### 第 14 章 深入解析 Pod 对象（一）：基本概念

> [!note] 核心考点（必背）
> **Pod，而不是容器，才是 Kubernetes 项目中的最小编排单位。**
> **Pod 扮演的是传统部署环境里"虚拟机"的角色** —— **这样的设计，是为了使用户从传统环境（虚拟机环境）向 Kubernetes（容器环境）的迁移更加平滑**。
> **→ 把 Pod 看成传统环境里的"机器"，把容器看作是运行在这个"机器"里的"用户程序"。**

#### 14.1 哪些属性是 Pod 级别的？

> [!note] 判断原则（必背）
> **凡是调度、网络、存储，以及安全相关的属性，基本上是 Pod 级别的。**
> **这些属性的共同特征是：它们描述的是"机器"这个整体，而不是里面运行的"程序"。**

| 属性类别 | 级别 |
|---|---|
| **调度** | **Pod 级别** |
| **网络** | **Pod 级别** |
| **存储** | **Pod 级别** |
| **安全** | **Pod 级别** |
| **凡是跟容器的 Linux Namespace 相关的属性** | **也一定是 Pod 级别的** |

#### 14.2 NodeSelector

> [!note] 核心考点
> **`NodeSelector` 是一个供用户将 Pod 与 Node 进行绑定的字段。**

```yaml
apiVersion: v1
kind: Pod
spec:
  nodeSelector:
    disktype: ssd
```

> **这个 Pod 永远只能运行在携带了 `disktype: ssd` 标签（Label）的节点上；否则，它将调度失败。**

#### 14.3 NodeName

> [!note] 核心考点
> **一旦 Pod 的这个字段被赋值，Kubernetes 项目就会认为这个 Pod 已经经过了调度，调度的结果就是赋值的节点名字。**
> **所以，这个字段一般由调度器负责设置**，**但用户也可以设置它来"骗过"调度器** —— **当然这个做法一般是在测试或者调试的时候才会用到**。

#### 14.4 HostAliases

> [!note] 核心考点
> **`HostAliases` 定义了 Pod 的 hosts 文件（比如 `/etc/hosts`）里的内容。**

```yaml
apiVersion: v1
kind: Pod
spec:
  hostAliases:
  - ip: "10.1.2.3"
    hostnames:
    - "foo.remote"
    - "bar.remote"
```

> 这个 Pod 启动后，`/etc/hosts` 文件的内容将类似：

```text
# Kubernetes-managed hosts file.
127.0.0.1 localhost
10.1.2.3 foo.remote
10.1.2.3 bar.remote
```

> [!warning] 易错点（必背）
> **在 Kubernetes 项目中，如果要设置 hosts 文件里的内容，一定要通过这种方法。**
> **否则，如果直接修改了 hosts 文件的话，在 Pod 被删除重建之后，`kubelet` 会自动覆盖掉被修改的内容。**

#### 14.5 Containers 的重要字段

> [!note] 地位
> **Pod 里最重要的字段当属 "Containers" 了。**

##### 14.5.1 ImagePullPolicy

> [!note] 核心考点
> **它定义了镜像拉取的策略。**
> **而它之所以是一个 Container 级别的属性，是因为容器镜像本来就是 Container 定义中的一部分。**

| 要点 | 说明 |
|---|---|
| **默认值** | **`ImagePullPolicy` 的值默认是 `Always`**，**即每次创建 Pod 都重新拉取一次镜像** |
| **特殊情况** | **另外，当容器的镜像是类似于 `nginx` 或者 `nginx:latest` 这样的名字时，`ImagePullPolicy` 也会被认为 `Always`** |

##### 14.5.2 Lifecycle（Container Lifecycle Hooks）

> [!note] 核心考点
> **它定义的是 Container Lifecycle Hooks。** **顾名思义，Container Lifecycle Hooks 的作用，是在容器状态发生变化时触发一系列"钩子"。**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: lifecycle-demo
spec:
  containers:
  - name: lifecycle-demo-container
    image: nginx
    lifecycle:
      postStart:
        exec:
          command: ["/bin/sh", "-c", "echo Hello from the postStart handler > /usr/share/message"]
      preStop:
        exec:
          command: ["/usr/sbin/nginx","-s","quit"]
```

**`postStart`（必背）：**

> **`postStart`：在容器启动后，立刻执行一个指定的操作。**
> - **`postStart` 定义的操作，虽然是在 Docker 容器 ENTRYPOINT 执行之后，但它并不严格保证顺序** —— **也就是说，在 postStart 启动时，ENTRYPOINT 有可能还没有结束**；
> - **如果 `postStart` 执行超时或者错误，Kubernetes 会在该 Pod 的 Events 中报出该容器启动失败的错误信息，导致 Pod 也处于失败的状态**。

**`preStop`（必背）：**

> **`preStop` 发生的时机，则是容器被杀死之前**（比如，**收到了 SIGKILL 信号**）。
> **而需要明确的是，`preStop` 操作的执行是同步的** —— **所以，它会阻塞当前的容器杀死流程**，**直到这个 Hook 定义操作完成之后，才允许容器被杀死**，**这跟 `postStart` 不一样**。

> [!warning] 易错点
> **`postStart` 不保证在 ENTRYPOINT 之后完成（异步、无顺序保证）；`preStop` 是同步阻塞的（必须执行完才允许杀容器）。** 这一"异步/同步"的差异是高频考点。

#### 14.6 Pod 的生命周期：status.phase

> [!note] 核心考点
> **Pod 生命周期的变化，主要体现在 Pod API 对象的 `Status` 部分** —— **这是它除了 `Metadata` 和 `Spec` 之外的第三个重要字段**。
> **其中，`pod.status.phase` 就是 Pod 的当前状态。**

| 状态 | 含义 |
|---|---|
| **`Pending`** | **Pod 的 YAML 文件已经提交给了 Kubernetes，API 对象已经被创建并保存在 Etcd 当中。但是，这个 Pod 里有些容器因为某种原因而不能被顺利创建** —— **比如，调度不成功** |
| **`Running`** | **Pod 已经调度成功，跟一个具体的节点绑定。它包含的容器都已经创建成功，并且至少有一个正在运行中** |
| **`Succeeded`** | **Pod 里的所有容器都正常运行完毕，并且已经退出了** —— **这种情况在运行一次性任务时最为常见** |
| **`Failed`** | **Pod 里至少有一个容器以不正常的状态（非 0 的返回码）退出** —— **这个状态的出现，意味着你得想办法 Debug 这个容器的应用**，**比如查看 Pod 的 Events 和日志** |
| **`Unknown`** | **这是一个异常状态** —— **意味着 Pod 的状态不能持续地被 `kubelet` 汇报给 `kube-apiserver`**，**这很有可能是主从节点（Master 和 Kubelet）间的通信出现了问题** |

#### 14.7 Conditions：细分状态

> [!note] 核心考点
> **Pod 对象的 `Status` 字段，还可以再细分出一组 `Conditions`。**
> **这些细分状态的值包括：`PodScheduled`、`Ready`、`Initialized`，以及 `Unschedulable`。**
> **→ 它们主要用于描述造成当前 Status 的具体原因是什么。**

> [!info] 示例
> **比如：Pod 当前的 Status 是 `Pending`，对应的 Condition 是 `Unschedulable`，这就意味着它的调度出现了问题。**

> [!warning] 易错点：Running ≠ Ready
> **`Ready` 意味着 Pod 不仅已经正常启动（Running 状态），而且已经可以对外提供服务了。**
> **这两者之间（Running 和 Ready）是有区别的。**

### 第 15 章 深入解析 Pod 对象（二）：使用进阶

#### 15.1 Projected Volume 概述

> [!note] 核心考点（必背）
> **在 Kubernetes 中，有几种特殊的 Volume**，**它们存在的意义不是为了存放容器里的数据，也不是用来进行容器和宿主机之间的数据交换**。
> **这些特殊 Volume 的作用，是为容器提供预先定义好的数据。**
> **所以，从容器的角度来看，这些 Volume 里的信息就仿佛是被 Kubernetes"投射"（Project）进入容器当中的** —— **这正是 Projected Volume 的含义。**

> [!note] 四种 Projected Volume（必背）
> 1. **`Secret`**；
> 2. **`ConfigMap`**；
> 3. **`Downward API`**；
> 4. **`ServiceAccountToken`**。

#### 15.2 Secret

> [!note] 作用（必背）
> **`Secret` 的作用，是帮你把 Pod 想要访问的加密数据，存放到 `Etcd` 中。**
> **然后，你就可以通过在 Pod 的容器里挂载 Volume 的方式，访问到这些 Secret 里保存的信息了。**
> **Secret 最典型的使用场景，莫过于存放数据库的 Credential 信息。**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-projected-volume
spec:
  containers:
  - name: test-secret-volume
    image: busybox
    args:
    - sleep
    - "86400"
    volumeMounts:
    - name: mysql-cred
      mountPath: "/projected-volume"
      readOnly: true
  volumes:
  - name: mysql-cred
    projected:
      sources:
      - secret:
          name: user
      - secret:
          name: pass
```

> **它声明挂载的 Volume 并不是常见的 `emptyDir` 或 `hostPath` 类型，而是 `projected` 类型。**
> **而这个 Volume 的数据来源（`sources`），则是名为 `user` 和 `pass` 的 Secret 对象**，**分别对应的是数据库的用户名和密码**。

**创建 Secret：**

```bash
$ kubectl create secret generic user --from-file=./username.txt
$ kubectl create secret generic pass --from-file=./password.txt
$ kubectl get secrets
```

**也可用 YAML 创建（注意 Base64）：**

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: mysecret
type: Opaque
data:
  user: YWRtaW4=        # 必须 Base64 转码
  pass: MWYyZDFlMmU2N2Rm
```

> [!warning] 易错点：Base64 ≠ 加密（必背）
> **Secret 对象要求这些数据必须是经过 Base64 转码的。**
> **像这样创建的 Secret 对象，它里面的内容仅仅是经过了转码，而并没有被加密。**
> **→ 在真正的生产环境中，你需要在 Kubernetes 中开启 Secret 的加密插件，增强数据的安全性。**

> [!note] 热更新特性（必背）
> **像这样通过挂载方式进入到容器里的 Secret，一旦其对应的 Etcd 里的数据被更新，这些 Volume 里的文件内容同样也会被更新。**
> **其实，这是 `kubelet` 组件在定时维护这些 Volume。**
> **这个更新可能会有一定的延时** —— **所以在编写应用程序时，在发起数据库连接的代码处写好重试和超时的逻辑，绝对是个好习惯。**
>
> **保存在 Etcd 里的用户名和密码信息，已经以文件的形式出现在了容器的 Volume 目录里** —— **而这个文件的名字，就是 `kubectl create secret` 指定的 Key，或者说是 Secret 对象的 `data` 字段指定的 Key**。

#### 15.3 ConfigMap

> [!note] 核心考点
> **与 Secret 类似的是 `ConfigMap`** —— **它与 Secret 的区别在于：ConfigMap 保存的是不需要加密的、应用所需的配置信息。**
> **而 ConfigMap 的用法几乎与 Secret 完全相同。**
> **比如，一个 Java 应用所需的配置文件（`.properties` 文件），就可以通过 ConfigMap 保存。**

```bash
$ kubectl create configmap ui-config --from-file=./example/ui.properties
$ kubectl get configmaps ui-config -o yaml      # -o yaml 会以 YAML 的方式展示 Pod API 对象
```

#### 15.4 Downward API

> [!note] 核心考点
> **`Downward API` 的作用是：让 Pod 里的容器能够直接获取到这个 Pod API 对象本身的信息。**

```yaml
volumes:
- name: podinfo
  projected:
    sources:
    - downwardAPI:
        items:
        - path: "labels"
          fieldRef:
            fieldPath: metadata.labels
```

> **这次 Volume 的数据来源变成了 Downward API**；**而这个 Downward API Volume 则声明了要暴露 Pod 的 `metadata.labels` 信息给容器**。
> **通过这样的声明方式，当前 Pod 的 Labels 字段的值，就会被 Kubernetes 自动挂载成为容器里的 `/etc/podinfo/labels` 文件。**
> **目前，Downward API 支持的字段已经非常丰富了。**

> [!warning] 易错点（必背）
> **`Downward API` 能够获取到的信息，一定是 Pod 里的容器进程启动之前就能够确定下来的信息。**
> **而如果你想要获取 Pod 容器运行后才会出现的信息**（比如**容器进程的 PID**），**那就肯定不能使用 Downward API 了** —— **而应该考虑在 Pod 里定义一个 sidecar 容器**。

#### 15.5 ServiceAccountToken

> [!question] 在 Pod 里装一个 Kubernetes Client，能不能直接访问并操作 Kubernetes API？
> **答：首先要解决 API Server 的授权问题。**

> [!note] Service Account（必背）
> **`Service Account` 对象的作用，就是 Kubernetes 系统内置的一种"服务账户"**，**它是 Kubernetes 进行权限分配的对象**。
> **比如：Service Account A 可以只被允许对 Kubernetes API 进行 GET 操作，而 Service Account B 则可以有 Kubernetes API 的所有操作的权限。**

> [!note] ServiceAccountToken（必背）
> **Service Account 的授权信息和文件，实际上保存在它所绑定的一个特殊的 Secret 对象里** —— **这个特殊的 Secret 对象就叫作 `ServiceAccountToken`**。
> **任何运行在 Kubernetes 集群上的应用，都必须使用这个 ServiceAccountToken 里保存的授权信息（也就是 Token），才可以合法地访问 API Server。**
> **→ `ServiceAccountToken` 只是一种特殊的 Secret 而已。**

> [!note] 默认 Service Account 与自动挂载（必背）
> **为了方便使用，Kubernetes 已经为你提供了一个默认的"服务账户"（`default Service Account`）**。
> **并且，任何一个运行在 Kubernetes 里的 Pod，都可以直接使用这个默认的 Service Account，而无需显式地声明挂载它。**
> **这是如何做到的呢？靠 Projected Volume 机制。**
>
> **你查看任意一个运行在 Kubernetes 集群里的 Pod，就会发现：每一个 Pod 都已经自动声明了一个类型是 Secret、名为 `default-token-xxxx` 的 Volume，然后自动挂载在每个容器的一个固定目录上。**
> **→ Kubernetes 其实在每个 Pod 创建的时候，自动在它的 `spec.volumes` 部分添加上了默认 ServiceAccountToken 的定义，然后自动给每个容器加上了对应的 `volumeMounts` 字段** —— **这个过程对于用户来说是完全透明的**。

> [!note] 固定路径与 InClusterConfig（必背）
> **一旦 Pod 创建完成，容器里的应用就可以直接从这个默认 ServiceAccountToken 的挂载目录里访问到授权信息和文件。**
> **这个容器内的路径在 Kubernetes 里是固定的，即：`/var/run/secrets/kubernetes.io/serviceaccount`。**
> **你的应用程序只要直接加载这些授权文件，就可以访问并操作 Kubernetes API 了。**
> **→ 这种把 Kubernetes 客户端以容器的方式运行在集群里，然后使用 default Service Account 自动授权的方式，被称作 "InClusterConfig"**，**也是最推荐的进行 Kubernetes API 编程的授权方式**。

#### 15.6 容器健康检查和恢复机制

> [!note] Probe 的作用（必背）
> **可以为 Pod 里的容器定义一个健康检查"探针"（Probe）。**
> **这样，`kubelet` 就会根据这个 Probe 的返回值决定这个容器的状态**，**而不是直接以容器是否运行（来自 Docker 返回的信息）作为依据**。
> **这种机制，是生产环境中保证应用健康存活的重要手段。**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-liveness-exec
spec:
  containers:
  - name: liveness
    image: busybox
    args:
    - /bin/sh
    - -c
    - touch /tmp/healthy; sleep 30; rm -rf /tmp/healthy; sleep 600
    livenessProbe:
      exec:
        command:
        - cat
        - /tmp/healthy
      initialDelaySeconds: 5
      periodSeconds: 5
```

> [!info] 原书示例语义
> **它在启动之后做的第一件事，就是在 `/tmp` 目录下创建了一个 `healthy` 文件**，**以此作为自己已经正常运行的标志**；**而 30 s 过后，它会把这个文件删除掉**。
> **与此同时，我们定义了一个 `livenessProbe`（健康检查）**。**它的类型是 `exec`** —— **这意味着它会在容器启动后，在容器里面执行一句我们指定的命令**，比如 **`cat /tmp/healthy`**。
> **这时，如果这个文件存在，这条命令的返回值就是 0，Pod 就会认为这个容器不仅已经启动，而且是健康的。**
> **这个健康检查在容器启动 5 s 后开始执行（`initialDelaySeconds: 5`），每 5 s 执行一次（`periodSeconds: 5`）。**

**实践过程（三步）：**

1. **创建这个 Pod**；
2. **查看 Pod 的状态** —— **由于已经通过了健康检查，这个 Pod 就进入了 Running 状态**；
3. **30 s 之后再查看 Pod 的 Events** —— **这个 Pod 在 Events 里报告了一个异常：健康检查探查到 `/tmp/healthy` 已经不存在了，所以它报告容器是不健康的**。

> [!warning] 易错点：为什么 Pod 没有进入 Failed？
> **再次查看这个 Pod 的状态：Pod 并没有进入 Failed 状态，而是保持了 Running 状态。这是为什么呢？**
> **→ 因为这个异常的容器已经被 Kubernetes 重启了。在这个过程中，Pod 保持 Running 状态不变。**
> **→ Kubernetes 中并没有 Docker 的 Stop 语义** —— **所以虽然是 Restart（重启），但实际却是重新创建了容器。**

##### 15.6.1 restartPolicy（Pod 恢复机制）

> [!note] 核心考点
> **这个功能就是 Kubernetes 里的 Pod 恢复机制，也叫 `restartPolicy`。**
> **它是 Pod 的 Spec 部分的一个标准字段（`pod.spec.restartPolicy`）**，**默认值是 `Always`** —— **即：任何时候这个容器发生了异常，它一定会被重新创建**。

| 取值 | 语义 |
|---|---|
| **`Always`** | **在任何情况下，只要容器不在运行状态，就自动重启容器**（**默认**） |
| **`OnFailure`** | **只在容器异常时才自动重启容器** |
| **`Never`** | **从来不重启容器** |

> [!warning] 易错点：恢复永远发生在当前节点
> **Pod 的恢复过程，永远都是发生在当前节点上，而不会跑到别的节点上去。**
> **事实上，一旦一个 Pod 与一个节点（Node）绑定，除非这个绑定发生了变化（`pod.spec.node` 字段被修改），否则它永远都不会离开这个节点。**
> **→ 这也就意味着，如果这个宿主机宕机了，这个 Pod 也不会主动迁移到其他节点上去。**

> [!tip] 什么时候用 `Never`
> **如果你要关心这个容器退出后的上下文环境，比如容器退出后的日志、文件和目录，就需要将 `restartPolicy` 设置为 `Never`。**
> **因为一旦容器被自动重新创建，这些内容就有可能丢失掉了（被垃圾回收了）。**

##### 15.6.2 两个基本设计原理（必背）

> 1. **只要 Pod 的 `restartPolicy` 指定的策略允许重启异常的容器（比如 `Always`），那么这个 Pod 就会保持 Running 状态，并进行容器重启。否则，Pod 就会进入 Failed 状态。**
> 2. **对于包含多个容器的 Pod，只有它里面所有的容器都进入异常状态后，Pod 才会进入 Failed 状态。** **在此之前，Pod 都是 Running 状态。** **此时，Pod 的 READY 字段会显示正常容器的个数。**

> [!note] 其他 Probe 类型
> **`livenessProbe` 也可以定义为发起 HTTP 或者 TCP 请求的方式。**

```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
    httpHeaders:
    - name: X-Custom-Header
      value: Awesome
  initialDelaySeconds: 3
  periodSeconds: 3
```

```yaml
livenessProbe:
  tcpSocket:
    port: 8080
  initialDelaySeconds: 15
  periodSeconds: 20
```

#### 15.7 PodPreset（Pod 预设置）

> [!note] 背景
> **开发人员只需要提交一个基本的、非常简单的 Pod YAML，Kubernetes 就可以自动给对应的 Pod 对象加上其他必要的信息** —— **这个叫作 `PodPreset`（Pod 预设置）的功能，已经出现在了 v1.11 版本的 Kubernetes 中。**

> [!info] 场景
> **如果运维人员看到了一个只有最简字段的 Pod，他一定会连连摇头：这种 Pod 在生产环境里根本不能用啊！**
> **这个时候，运维人员就可以定义一个 PodPreset 对象** —— **在这个对象中，凡是他想在开发人员编写的 Pod 里追加的字段，都可以预先定义好。**

```yaml
apiVersion: settings.k8s.io/v1alpha1
kind: PodPreset
metadata:
  name: allow-database
spec:
  selector:
    matchLabels:
      role: frontend
  env:
  - name: DB_PORT
    value: "6379"
  volumeMounts:
  - mountPath: /cache
    name: cache-volume
  volumes:
  - name: cache-volume
    emptyDir: {}
```

> [!note] 生效机制（必背）
> **在这个 PodPreset 的定义中，首先是一个 `selector`。** **这就意味着后面这些追加的定义，只会作用于 selector 所定义的、带有 `role: frontend` 标签的 Pod 对象。**
> **我们假定运维人员先创建了这个 PodPreset，然后开发人员才创建 Pod** → **Pod 运行起来之后查看这个 Pod 的 API 对象，会发现这个 Pod 里多了新添加的 `labels`、`env`、`volumes` 和 `volumeMounts` 的定义**。

> [!warning] 多个 PodPreset 冲突怎么办？
> **如果你定义了同时作用于一个 Pod 对象的多个 PodPreset，会发生什么呢？**
> **实际上，Kubernetes 项目会帮你合并（Merge）这两个 PodPreset 要做的修改。**
> **而如果它们要做的修改有冲突的话，这些冲突字段就不会被修改。**

#### 15.8 总结：一切皆对象

> [!note] 核心结论（必背）
> **Kubernetes"一切皆对象"的设计思想：**
> - **应用是 `Pod` 对象**；
> - **应用的配置是 `ConfigMap` 对象**；
> - **应用要访问的密码则是 `Secret` 对象**。
>
> **→ 所以，也就自然而然地有了 `PodPreset` 这样专门用来对 Pod 进行批量化、自动化修改的工具对象。**

### 第 16 章 编排其实很简单：谈谈"控制器"模型

#### 16.1 Pod 是容器的升级版

> [!note] 核心考点
> **Pod 这个看似复杂的 API 对象，实际上就是对容器的进一步抽象和封装而已。**
> **Pod 对象，其实就是容器的升级版。** **它对容器进行了组合，添加了更多的属性和字段**，**使得 Kubernetes 更轻松地操作容器**。

#### 16.2 控制器完成"操作集装箱"的逻辑

> [!info] 原书示例：一个 Deployment
> **Kubernetes 操作这些"集装箱"的逻辑，都由控制器（Controller）完成。**
> **这个 Deployment 定义的编排动作非常简单**：**确保携带了 `app=nginx` 标签的 Pod 的个数，永远等于 `spec.replicas` 指定的个数，即 2 个。**
> **→ 如果在这个集群中，携带 `app=nginx` 标签的 Pod 的个数大于 2 的时候，就会有旧的 Pod 被删除；反之，就会有新的 Pod 被创建。**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  selector:
    matchLabels:
      app: nginx
  replicas: 2
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.7.9
        ports:
        - containerPort: 80
```

> [!note] kube-controller-manager（必背）
> **`kube-controller-manager` 这个组件，就是一系列控制器的集合** —— 它们**执行这些操作**，位于 **Kubernetes 项目的 `pkg/controller` 目录**。
> **这个目录下面的每一个控制器，都以独有的方式负责某种编排功能。**
> **这些控制器之所以被统一放在 `pkg/controller` 目录下，就是因为它们都遵循 Kubernetes 项目中的一个通用编排模式，即：控制循环（control loop）。**

#### 16.3 控制循环（control loop）

> [!note] 伪代码（必背）
> **比如，现在有一种待编排的对象 X，它有一个对应的控制器。那么，我就可以用一段 Go 语言风格的伪代码，为你描述这个控制循环：**

```go
for {
    实际状态 := 获取集群中对象 X 的实际状态（Actual State）
    期望状态 := 获取集群中对象 X 的期望状态（Desired State）
    if 实际状态 == 期望状态 {
        // 什么都不做
    } else {
        // 执行编排动作，将实际状态调整为期望状态
    }
}
```

**两种状态的来源（必背）：**

| 状态 | 来源 |
|---|---|
| **实际状态** | **往往来自于 Kubernetes 集群本身** —— 比如 **`kubelet` 通过心跳汇报的容器状态和节点状态**，**或者监控系统中保存的应用监控数据**，**或者控制器主动收集的它自己感兴趣的信息**，这些都是常见的实际状态的来源 |
| **期望状态** | **一般来自于用户提交的 YAML 文件** —— 比如 **Deployment 对象中 `Replicas` 字段的值**。很明显，**这些信息往往都保存在 Etcd 中** |

#### 16.4 Deployment 如何实现控制器模型（三步，必背）

| # | 步骤 |
|---|---|
| ① | **Deployment 控制器从 Etcd 中获取到所有携带了 `app: nginx` 标签的 Pod，然后统计它们的数量** —— **这就是实际状态** |
| ② | **Deployment 对象的 `Replicas` 字段的值就是期望状态** |
| ③ | **Deployment 控制器将两个状态做比较，然后根据比较结果，确定是创建 Pod，还是删除已有的 Pod** |

> [!note] 调谐（Reconcile）（必背）
> **一个 Kubernetes 对象的主要编排逻辑，实际上是在第三步的"对比"阶段完成的。**
> **这个操作，通常被叫作调谐（Reconcile）。**
> **这个调谐的过程，则被称作 "Reconcile Loop"（调谐循环）或者 "Sync Loop"（同步循环）。**
> **而调谐的最终结果，往往都是对被控制对象的某种写操作** —— **这也是 Kubernetes 项目"面向 API 对象编程"的一个直观体现。**

#### 16.5 "用一种对象管理另一种对象"的艺术

> [!note] 两大组成部分（必背）
> 1. **这个控制器对象本身，负责定义被管理对象的期望状态** —— **比如，Deployment 里的 `replicas=2` 这个字段**；
> 2. **而被控制对象的定义，则来自于一个"模板"** —— **比如，Deployment 里的 `template` 字段**。

> [!note] PodTemplate（必背）
> **可以看到，Deployment 这个 `template` 字段里的内容，跟一个标准的 Pod 对象的 API 定义丝毫不差。**
> **而所有被这个 Deployment 管理的 Pod 实例，其实都是根据这个 `template` 字段的内容创建出来的。**
> **→ 像 Deployment 定义的 `template` 字段，在 Kubernetes 项目中有一个专有的名字，叫作 `PodTemplate`。**

> [!note] 结构总结
> **类似 Deployment 这样的一个控制器，实际上都是由上半部分的控制器定义（包括期望状态），加上下半部分的被控制对象的模板组成的。**

#### 16.6 总结

> [!note] 核心结论（必背）
> **正是在这个统一的编排框架下**（**这些控制循环最后的执行结果，要么就是创建、更新一些 Pod（或者其他的 API 对象、资源），要么就是删除一些已经存在的 Pod（或者其他的 API 对象、资源）**），
> **不同的控制器可以在具体执行过程中，设计不同的业务逻辑，从而达到不同的编排效果。**
> **→ 这个实现思路，正是 Kubernetes 项目进行容器编排的核心原理。**

### 第 17 章 经典 PaaS 的记忆：作业副本与水平扩展

#### 17.1 Deployment 的水平扩展/收缩与 ReplicaSet

> [!note] 核心考点（必背）
> **`Deployment` 实现了 Kubernetes 项目中一个非常重要的功能：Pod 的"水平扩展 / 收缩"（horizontal scaling out/in）。**

> [!note] 滚动更新与 ReplicaSet
> **如果你更新了 Deployment 的 Pod 模板（比如，修改了容器的镜像），那么 Deployment 就需要遵循一种叫作"滚动更新"（rolling update）的方式，来升级现有的容器。**
> **而这个能力的实现，依赖的是 Kubernetes 项目中的一个非常重要的概念（API 对象）：`ReplicaSet`。**

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: nginx-set
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.7.9
```

> [!note] 关键结论（必背）
> **一个 ReplicaSet 对象，其实就是由副本数目的定义和一个 Pod 模板组成的。**
> **Deployment 控制器实际操纵的，正是这样的 ReplicaSet 对象，而不是 Pod 对象。**
> **→ 对于一个 Deployment 所管理的 Pod，它的 `ownerReference` 是谁？答案就是：ReplicaSet。**

**三层关系（必背）：**

| # | 说明 |
|---|---|
| ① | **`ReplicaSet` 负责通过"控制器模式"，保证系统中 Pod 的个数永远等于指定的个数（比如 3 个）** —— **这也正是 Deployment 只允许容器的 `restartPolicy=Always` 的主要原因：只有在容器能保证自己始终是 Running 状态的前提下，ReplicaSet 调整 Pod 的个数才有意义** |
| ② | **`Deployment` 同样通过"控制器模式"，来操作 ReplicaSet 的个数和属性，进而实现"水平扩展 / 收缩"和"滚动更新"这两个编排动作** |
| ③ | **用户想要执行这个操作的指令也非常简单，就是 `kubectl scale`** |

```bash
$ kubectl scale deployment nginx-deployment --replicas=4
```

#### 17.2 滚动更新（rolling update）的实践过程

```bash
$ kubectl create -f nginx-deployment.yaml --record
# --record 的作用：记录下你每次操作所执行的命令，以方便后面查看

$ kubectl get deployments
NAME               DESIRED   CURRENT   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   3         0         0            0           1s

$ kubectl rollout status deployment/nginx-deployment
# 实时查看 Deployment 对象的状态变化
```

> [!note] 四个状态字段（必背）
> | 字段 | 含义 |
> |---|---|
> | **`DESIRED`** | **用户期望的 Pod 副本个数（`spec.replicas` 的值）** |
> | **`CURRENT`** | **当前处于 Running 状态的 Pod 的个数** |
> | **`UP-TO-DATE`** | **当前处于最新版本的 Pod 的个数** —— **所谓最新版本，指的是 Pod 的 Spec 部分与 Deployment 里 Pod 模板里定义的完全一致** |
> | **`AVAILABLE`** | **当前已经可用的 Pod 的个数** —— **即：既是 Running 状态，又是最新版本，并且已经处于 Ready（健康检查正确）状态的 Pod 的个数** |
>
> **→ 只有这个 `AVAILABLE` 字段，描述的才是用户所期望的最终状态。**

> [!note] Deployment 与 ReplicaSet 的关系（必背）
> **在用户提交了一个 Deployment 对象后，Deployment Controller 就会立即创建一个 Pod 副本个数为 3 的 ReplicaSet。**
> **这个 ReplicaSet 的名字，则是由 Deployment 的名字和一个随机字符串共同组成。**
> **ReplicaSet 的 `DESIRED`、`CURRENT` 和 `READY` 字段的含义，和 Deployment 中是一致的。**
> **→ 所以，相比之下，Deployment 只是在 ReplicaSet 的基础上，添加了 `UP-TO-DATE` 这个跟版本有关的状态字段。**

**触发与观察滚动更新：**

```bash
$ kubectl edit deployment/nginx-deployment
# kubectl edit 并不神秘：它不过是把 API 对象的内容下载到了本地文件，让你修改完成后再提交上去
# 例：把 nginx 镜像的版本升级到 1.9.1，保存退出后 Kubernetes 立刻触发"滚动更新"

$ kubectl rollout status deployment/nginx-deployment
Waiting for rollout to finish: 2 out of 3 new replicas have been updated...
# 意味着已经有 2 个 Pod 进入了 UP-TO-DATE 状态

$ kubectl describe deployment nginx-deployment     # 查看 Events，看到滚动更新流程
```

> [!note] 滚动更新的完整流程（必背）
> 1. **当你修改了 Deployment 里的 Pod 定义之后，Deployment Controller 会使用这个修改后的 Pod 模板，创建一个新的 ReplicaSet（hash=1764197365）** —— **这个新的 ReplicaSet 的初始 Pod 副本数是 0**；
> 2. **然后，在 Age=24 s 的位置，Deployment Controller 开始将这个新的 ReplicaSet 所控制的 Pod 副本数从 0 个变成 1 个** —— **即"水平扩展"出一个副本**；
> 3. **紧接着，在 Age=22 s 的位置，Deployment Controller 又将旧的 ReplicaSet（hash=3167673210）所控制的旧 Pod 副本数减少一个** —— **即"水平收缩"成两个副本**；
> 4. **如此交替进行**：**新 ReplicaSet 管理的 Pod 副本数，从 0 个变成 1 个，再变成 2 个，最后变成 3 个**；**而旧的 ReplicaSet 管理的 Pod 副本数则从 3 个变成 2 个，再变成 1 个，最后变成 0 个**；
> 5. **这样，就完成了这一组 Pod 的版本升级过程** —— **将一个集群中正在运行的多个 Pod 版本，交替地逐一升级的过程，就是"滚动更新"**；
> 6. **滚动更新完成之后查看新旧两个 ReplicaSet 的最终状态** —— **旧 ReplicaSet（hash=3167673210）已经被"水平收缩"成了 0 个副本**。

#### 17.3 滚动更新的好处与 RollingUpdateStrategy

> [!note] 四点好处（必背）
> 1. **在升级刚开始的时候，集群里只有 1 个新版本的 Pod。如果这时新版本 Pod 有问题启动不起来，那么"滚动更新"就会停止**，**从而允许开发和运维人员介入**；**而在这个过程中，由于应用本身还有两个旧版本的 Pod 在线，所以服务并不会受到太大的影响**；
> 2. **当然，这也就要求你一定要使用 Pod 的 Health Check 机制检查应用的运行状态，而不是简单地依赖于容器的 Running 状态** —— **要不然的话，虽然容器已经变成 Running 了，但服务很有可能尚未启动，"滚动更新"的效果也就达不到了**；
> 3. **而为了进一步保证服务的连续性，Deployment Controller 还会确保：在任何时间窗口内，只有指定比例的 Pod 处于离线状态；同时它也会确保，在任何时间窗口内，只有指定比例的新 Pod 被创建出来** —— **这两个比例的值都是可以配置的，默认都是 DESIRED 值的 25%**；
> 4. **这个策略是 Deployment 对象的一个字段，名叫 `RollingUpdateStrategy`。**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
```

> [!note] 两个参数的含义（必背）
> | 参数 | 含义 |
> |---|---|
> | **`maxSurge`** | **指定的是除了 DESIRED 数量之外，在一次"滚动"中，Deployment 控制器还可以创建多少个新 Pod** |
> | **`maxUnavailable`** | **指的是，在一次"滚动"中，Deployment 控制器可以删除多少个旧 Pod** |
>
> **例：`maxUnavailable=50%` 指的是我们最多可以一次删除"50% × DESIRED 数量"个 Pod。**

#### 17.4 Deployment / ReplicaSet / Pod 的关系图

> [!note] 核心结论（必背）
> **Deployment 的控制器，实际上控制的是 ReplicaSet 的数目，以及每个 ReplicaSet 的属性。**
> **而一个应用的版本，对应的正是一个 ReplicaSet**；**这个版本应用的 Pod 数量，则由 ReplicaSet 通过它自己的控制器（ReplicaSet Controller）来保证**。
> **→ 通过这样的多个 ReplicaSet 对象，Kubernetes 项目就实现了对多个"应用版本"的描述。**

```text
Deployment ──► ReplicaSet(v1) ──► Pod × 3      （旧版本）
     └──────► ReplicaSet(v2) ──► Pod × 3      （新版本）
```

#### 17.5 版本控制与回滚

> [!info] 制造一个失败版本
> **`kubectl set image` 的指令可以直接修改 `nginx-deployment` 所使用的镜像** —— **这个命令的好处就是，你可以不用像 `kubectl edit` 那样需要打开编辑器**。
> **把镜像名字修改成为一个错误的名字，比如 `nginx:1.91`，这样这个 Deployment 就会出现一个升级失败的版本。**
> **→ 所以这个 Deployment 的"滚动更新"被触发后，会立刻报错并停止。**

```bash
$ kubectl set image deployment/nginx-deployment nginx=nginx:1.91
$ kubectl get rs
# 新版本的 ReplicaSet（hash=2156724341）的"水平扩展"已经停止；它已创建了两个 Pod，但都没有进入 READY 状态
# 旧版本的 ReplicaSet（hash=1764197365）的"水平收缩"也自动停止了；此时已有一个旧 Pod 被删除，还剩下两个旧 Pod
```

**回滚操作（必背）：**

```bash
# ① 回滚到上一个版本
$ kubectl rollout undo deployment/nginx-deployment
# 具体做法：让这个旧 ReplicaSet（hash=1764197365）再次"扩展"成 3 个 Pod，
#          而让新的 ReplicaSet（hash=2156724341）重新"收缩"到 0 个 Pod

# ② 查看历史版本（因为创建时指定了 --record，所以每次执行的 kubectl 命令都会被记录下来）
$ kubectl rollout history deployment/nginx-deployment

# ③ 查看某个版本对应的 Deployment API 对象细节
$ kubectl rollout history deployment/nginx-deployment --revision=2

# ④ 回滚到指定版本
$ kubectl rollout undo deployment/nginx-deployment --to-revision=2
```

#### 17.6 控制 ReplicaSet 的数量

> [!warning] 问题
> **我们对 Deployment 进行的每一次更新操作，都会生成一个新的 ReplicaSet 对象，是不是有些多余，甚至浪费资源呢？没错。**
> **→ 所以 Kubernetes 项目还提供了一个指令，使得我们对 Deployment 的多次更新操作，最后只生成一个 ReplicaSet。**

```bash
# ① 进入"暂停"状态
$ kubectl rollout pause deployment/nginx-deployment

# ② 此时随意修改（不会触发滚动更新，也不会创建新的 ReplicaSet）
$ kubectl edit deployment/nginx-deployment
$ kubectl set image deployment/nginx-deployment nginx=nginx:1.9.1

# ③ 恢复，只触发一次"滚动更新"
$ kubectl rollout resume deployment/nginx-deployment
# 返回结果中只有一个 hash=3196763511 的 ReplicaSet 被创建了出来
```

> [!note] 历史版本数量控制（必背）
> **即使你像上面这样小心翼翼地控制了 ReplicaSet 的生成数量，随着应用版本的不断增加，Kubernetes 中还是会为同一个 Deployment 保存很多很多不同的 ReplicaSet。**
> **→ Deployment 对象有一个字段，叫作 `spec.revisionHistoryLimit`** —— **它就是 Kubernetes 为 Deployment 保留的"历史版本"个数**。
> **→ 所以，如果把它设置为 0，你就再也不能做回滚操作了。**

#### 17.7 总结

> [!note] 核心结论（必背）
> **① `Deployment` 实际上是一个两层控制器：**
> - **首先，它通过 `ReplicaSet` 的个数来描述应用的版本**；
> - **然后，它再通过 `ReplicaSet` 的属性（比如 `replicas` 的值），来保证 Pod 的副本数量**。
>
> **→ 一句话：Deployment 控制 ReplicaSet（版本），ReplicaSet 控制 Pod（副本数）。**
>
> **② 不过，相信你也能够感受到，Kubernetes 项目对 Deployment 的设计，实际上是代替我们完成了对"应用"的抽象** —— **使得我们可以使用这个 Deployment 对象来描述应用，使用 `kubectl rollout` 命令控制应用的版本**。
> **可是，在实际使用场景中，应用发布的流程往往千差万别，也可能有很多的定制化需求** —— **比如，我的应用可能有会话黏连（session sticky），这就意味着"滚动更新"的时候，哪个 Pod 能下线，是不能随便选择的。**

---

## 未纳入源文件

> [!info] 本合集的语料覆盖范围
> 本笔记由源目录 `Big Data&Cloud\Kubernetes\深入剖析Kubernetes\` 下的 **3 个成员文件**合并而成，**全部成员均已覆盖**：

| # | 源文件 | 字符数 | 对应章节 |
|---|---|---|---|
| 1 | `第2部分 容器技术入门.docx` | 14593 | 第 5–9 章（容器基础四讲 + Kubernetes 本质） |
| 2 | `第3部分 Kubernetes 集群搭建与实践.docx` | 3417 | 第 10 章（kubeadm） |
| 3 | `第4部分 容器编排与Kubernetess作业管理.docx` | 21241 | 第 13–17 章（Pod、控制器、Deployment） |
| — | **合计** | **39251** | — |

> [!warning] 以下章节**未纳入**本笔记（源目录中不存在对应文件）
> - **第 1 部分**（通常为第 1–4 章，容器与 Kubernetes 的由来与预备知识）—— **源目录无该文件**；
> - **第 11 章、第 12 章**（属第 3 部分，容器持久化存储 / 网络等相关主题）—— **本轮未提供对应语料**；
> - **第 18 章及以后**（如 StatefulSet、DaemonSet、Job/CronJob、声明式 API 与 Operator 等）—— **源目录无对应文件**。
>
> **因此本笔记覆盖的是"容器基础 → 集群搭建 → Pod 与控制器"这一段。** 如需补齐其余章节，需先补充源文档。

> [!warning] 原文笔误汇总（均已按原文照录并显式标注）
> 1. **`Kubernetess`** —— 第 4 部分文件名与第 10 章正文中均多写一个 `s`；
> 2. **`Ectd`** —— 第 9 章中出现一次，应为 `Etcd`；
> 3. **第 10 章 "在部署 kubernetess 时"** —— 同上拼写笔误。

---

## 复习检查清单

#### 自测（合上书能答出来才算过关）
- [ ] 1. 为什么 Kubernetes 有价值而容器本身没有？
- [ ] 2. 容器的"静态表现"与"动态表现"分别指什么？容器技术的核心功能是什么？
- [ ] 3. Cgroups 与 Namespace 分别负责什么？
- [ ] 4. Linux 提供哪几种 Namespace？
- [ ] 5. 为什么说 Docker Engine 不该被画在 Hypervisor 的位置？
- [ ] 6. 容器相对虚拟机的两大优势？Namespace 隔离不彻底的三点？
- [ ] 7. Cgroups 的操作接口是什么？目录在哪？怎么给容器加限制？
- [ ] 8. 容器"单进程模型"的准确含义？为什么有人用 systemd/supervisord？有什么副作用？
- [ ] 9. 为什么只开 Mount Namespace，`/tmp` 还是跟宿主机一样？根本原因是什么？
- [ ] 10. `chroot` 与 `pivot_root` 的关系？Docker 优先用哪个？
- [ ] 11. Docker 创建容器的三个核心步骤是什么？
- [ ] 12. **rootfs 包不包含内核？** 共享内核带来什么缺陷？
- [ ] 13. 容器的"一致性"是怎么来的？
- [ ] 14. 镜像为什么要分层？UnionFS / AuFS 是什么？AuFS 的关键目录有哪几个？
- [ ] 15. 容器 rootfs 的**三层**分别是什么？**Init 层为什么存在**？
- [ ] 16. 删除只读层文件是怎么实现的（whiteout）？`docker commit` 提交的是哪一层？
- [ ] 17. Dockerfile 中 `ENTRYPOINT` 与 `CMD` 的完整执行格式？隐含 ENTRYPOINT 是什么？
- [ ] 18. 为什么 `ENV` 这种不修改文件的原语也会生成一个层？
- [ ] 19. **`docker exec` 的实现原理是什么系统调用？** Namespace 文件在哪？
- [ ] 20. 什么是 Copy-on-Write？
- [ ] 21. Volume 的两种声明方式分别什么行为？**Volume 挂载发生在什么时机**（在执行 chroot 之前还是之后）？
- [ ] 22. 什么是 bind mount？**为什么 Volume 不会被 `docker commit` 提交？**
- [ ] 23. 容器的"静态视图"和"动态视图"分别叫什么？
- [ ] 24. Master 的三个组件分别负责什么？持久化数据存在哪？
- [ ] 25. kubelet 通过哪四个接口与外界交互（CRI / Device Plugin / CNI / CSI）？
- [ ] 26. CRI 与 OCI 的分工？
- [ ] 27. Pod 解决的是什么关系？Service 解决的是什么关系？Service 的 IP 有什么特点？
- [ ] 28. Secret / Job / DaemonSet / CronJob 各解决什么问题？
- [ ] 29. 什么是"编排对象"与"服务对象"？什么是声明式 API？
- [ ] 30. **调度 vs 编排的区别？Kubernetes 的本质是什么？**
- [ ] 31. 为什么不用容器部署 kubelet？kubeadm 的妥协方案是什么？
- [ ] 32. `kubeadm init` 的九步流程？证书目录在哪？最重要的两个证书文件是什么？
- [ ] 33. 什么是 Static Pod？目录在哪？健康检查 URL 是什么？
- [ ] 34. `cluster-info` 是什么、存在哪？bootstrap token 的作用？
- [ ] 35. `kubeadm join` 为什么需要 token（三步推理）？
- [ ] 36. **kubeadm 能用于生产环境吗？为什么？**
- [ ] 37. Pod 的两个"最"：最小的什么、原子的什么？
- [ ] 38. 容器/容器镜像/Kubernetes 分别类比成什么？
- [ ] 39. 容器的"单进程模型"真正指的是什么（不是只能跑一个进程）？
- [ ] 40. 成组调度（gang scheduling）的反例（rsyslogd 1GB × 3）说明了什么？
- [ ] 41. "超亲密关系"的四个典型特征？
- [ ] 42. **Pod 是真实存在的隔离环境吗？** Infra 容器的镜像是什么、多大、用什么语言写的？
- [ ] 43. Infra 容器带来的五条结论？Pod 的生命周期跟谁一致？
- [ ] 44. 为什么网络插件只需关心 Infra 容器的 Network Namespace？
- [ ] 45. Init Container 的启动顺序语义？
- [ ] 46. 什么是 sidecar 模式？WAR 包 + Tomcat 的例子怎么做？
- [ ] 47. **Pod 的本质类比是什么（扮演虚拟机的角色）？** 从虚拟机迁移的四步方法论？
- [ ] 48. 哪些属性一定是 Pod 级别的（判断原则）？
- [ ] 49. `NodeSelector` / `NodeName` / `HostAliases` 的作用？为什么不能直接改 `/etc/hosts`？
- [ ] 50. `ImagePullPolicy` 默认值？什么时候会被认为是 `Always`？
- [ ] 51. **`postStart` 与 `preStop` 的"异步/同步"差异**？
- [ ] 52. Pod 的五种 phase？`Unknown` 意味着什么？
- [ ] 53. `Running` 与 `Ready` 的区别？Conditions 有哪几个值？
- [ ] 54. Projected Volume 的四种类型？
- [ ] 55. **Secret 的 Base64 是加密吗？生产环境该怎么办？** Secret 更新后容器内文件会更新吗？
- [ ] 56. ConfigMap 与 Secret 的区别？
- [ ] 57. **Downward API 能获取哪些信息？（不能获取 PID，为什么）** 替代方案是什么？
- [ ] 58. ServiceAccountToken 是什么？默认挂载路径？InClusterConfig 指什么？
- [ ] 59. `livenessProbe` 的三种类型？健康检查为什么优于只看 Docker 的 Running？
- [ ] 60. **`restartPolicy` 三种取值？默认值？恢复发生在哪个节点？什么时候该用 `Never`？**
- [ ] 61. 多容器 Pod 何时进入 Failed？
- [ ] 62. `PodPreset` 的作用？多个 PodPreset 冲突怎么办？
- [ ] 63. 控制循环（control loop）的伪代码？实际状态与期望状态的来源？
- [ ] 64. 什么是调谐（Reconcile）/ Reconcile Loop？
- [ ] 65. `PodTemplate` 是什么？控制器由哪两部分组成？
- [ ] 66. Deployment 控制器实际操纵的是 Pod 还是 ReplicaSet？Pod 的 ownerReference 是谁？
- [ ] 67. 为什么 Deployment 只允许 `restartPolicy=Always`？
- [ ] 68. Deployment 状态四个字段（DESIRED/CURRENT/UP-TO-DATE/AVAILABLE）的含义？哪个才是最终期望状态？
- [ ] 69. 滚动更新的完整流程（新旧 ReplicaSet 副本数如何交替变化）？
- [ ] 70. `maxSurge` 与 `maxUnavailable` 的含义？默认比例是多少？
- [ ] 71. 回滚相关四条命令（`rollout undo` / `history` / `history --revision` / `undo --to-revision`）？`--record` 的作用？
- [ ] 72. `rollout pause` / `resume` 的作用？`revisionHistoryLimit` 设为 0 会怎样？
- [ ] 73. **为什么说 Deployment 是两层控制器？**

> [!tip] 高频陷阱速记
> - **容器 = 进程**，rootfs 不含内核，**所有容器共享宿主机内核**；
> - **Mount Namespace 只改"挂载点认知"**，必须先挂载才生效；
> - **`chroot` 之前**是 Volume 挂载的唯一时机；**Volume 不会被 commit**；
> - **kubelet 不能容器化**（要直接操作宿主机）；
> - **kubeadm 不能上生产**（缺高可用一键部署）；
> - **Pod 只是逻辑概念**，真正干活的是 Infra 容器 + `pause` 镜像；
> - **Pod 生命周期 = Infra 容器生命周期**；
> - **Secret 的 Base64 只是转码，不是加密**；
> - **`postStart` 异步、`preStop` 同步**；
> - **restartPolicy 恢复只在当前节点**；
> - **Deployment → ReplicaSet（版本）→ Pod（副本数）**。

## 相关笔记

- [[Kubernetes]]
- [[容器]]
- [[Namespace|Linux Namespace]]
- [[Cgroups]]
- [[rootfs]]
- [[UnionFS]]
- [[Docker]]
- [[Dockerfile]]
- [[Pod]]
- [[Infra容器]]
- [[pause镜像]]
- [[sidecar]]
- [[Init Container]]
- [[Projected Volume]]
- [[Secret]]
- [[ConfigMap]]
- [[Downward API]]
- [[ServiceAccount]]
- [[livenessProbe]]
- [[restartPolicy]]
- [[控制器模式|控制器模型]]
- [[Deployment]]
- [[ReplicaSet]]
- [[滚动更新]]
- [[kubeadm]]
- [[CRI]]
- [[CNI]]
- [[CSI]]
- [[ETCD]]
- [[kubelet]]
- [[容器镜像]]
- [[Volume]]
- [[编排]]
- [[声明式API]]
- [[chroot]]
- [[pivot_root]]
- [[setns]]
- [[OCI]]
- [[GraphQL]]
- [[Data Mining]]
- [[Flume|Apache Flume]]
- [[RPC实战与核心原理|RPC]]



