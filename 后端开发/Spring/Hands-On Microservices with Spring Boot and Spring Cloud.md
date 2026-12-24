---
title: Hands-On Microservices with Spring Boot and Spring Cloud
source: "Hands-On Microservices with Spring Boot and Spring Cloud.pdf"
author: "Magnus Larsson（Packt 2nd Edition；本 PDF 合订了前半部 Binildas A. Christudas《Java Microservices and Containers in the Cloud》第 7–14 章）"
tags:
  - 后端开发/微服务
  - SpringBoot
  - SpringCloud
  - Docker
  - Kubernetes
  - Istio
  - 复习笔记
date: 2026-09-24
type: review-note
pages: 1152
status: 精读完成
rating: 核心必复习
source_chars: 1572904
---

# Hands-On Microservices with Spring Boot and Spring Cloud

> [!abstract] 全书主线
> 这是一本**“把开源工具串成一条流水线”**的实战书：从单体拆出 [[微服务]] → 用 [[Spring Boot]] 写服务 → 用 [[Docker]]/Docker Compose 起整套 landscape → 用 **Spring Cloud**（**Eureka** 服务发现、**服务网关** Gateway、Config Server、**Resilience4j**、Sleuth+Zipkin **分布式追踪**）补齐分布式能力 → 再迁移到 [[Kubernetes]]（用 K8s Service 替掉 Eureka、ConfigMap/Secret 替掉 Config Server、Ingress 替掉 Gateway）→ 加 **Istio** 服务网格 → EFK 集中日志 + Prometheus/Grafana 监控告警 → 最后用 GraalVM/Spring Native 做原生编译。
> **一条隐藏主线**：几乎每一章都在演示「**同一个需求，Spring Cloud 有一套实现，Kubernetes 有另一套实现，怎么选、怎么替换**」。第 16–18 章就是这条主线的总决算。
>
> 本 PDF 是**合订本**：第 1–377 页（语料前 11234 行）是 Christudas《Java Microservices and Containers in the Cloud》的第 7–14 章（Docker/Compose/Kubernetes/消息/Helm/CI-CD/AWS），作为**容器与云原生前置基础**放在第一部分；第 378–1152 页是 Magnus Larsson 的《Microservices with Spring Boot and Spring Cloud, 2nd Edition》全本（第 1–23 章 + 安装附录），为主体部分。

> [!warning] 语料构成提示（阅读前必看）
> - 语料 `13d20a0f2f4a9ddf.txt` 共 **37 503 行 / 1 572 904 字符 / 1152 页**。
> - 前半（PAGE 1–377）= Christudas 书的**第 7–14 章**（不是从第 1 章开始，前 6 章不在该 PDF 内）。
> - 第 14 章《Microservices in AWS Elastic Compute Cloud》**只有开头几行**，后续正文缺失（语料中直接跳到 Larsson 书的扉页），本笔记已如实标注。
> - 后半（PAGE 378–1152）= Larsson 书完整内容。

---

## 目录概览

### 第一部分　容器与云原生前置（Christudas，语料 PAGE 1–377）

| 章 | 标题 | 页码 |
|---|---|---|
| 7 | Introducing Docker | p281 |
| 8 | Microservice Containers | p323 |
| 9 | Composing Multi-Service Containers | p355 |
| 10 | Microservices with Kubernetes | p391 |
| 11 | Message Oriented Microservices in Kubernetes | p453 |
| 12 | Automating Kubernetes Deployment and Helm | p489 |
| 13 | CI/CD for Microservice Containers | p559 |
| 14 | Microservices in AWS Elastic Compute Cloud（**正文缺失**） | p377 |

### 第二部分　Larsson《Microservices with Spring Boot and Spring Cloud》第 2 版

| 篇 | 章 | 标题 |
|---|---|---|
| Part I | 1 | Introduction to Microservices |
| | 2 | Introduction to Spring Boot |
| | 3 | Creating a Set of Cooperating Microservices |
| | 4 | Deploying Our Microservices Using Docker |
| | 5 | Adding an API Description Using OpenAPI |
| | 6 | Adding Persistence |
| | 7 | Developing Reactive Microservices |
| Part II | 8 | Introduction to Spring Cloud |
| | 9 | Adding Service Discovery Using Netflix Eureka |
| | 10 | Using Spring Cloud Gateway to Hide Microservices behind an Edge Server |
| | 11 | Securing Access to APIs |
| | 12 | Centralized Configuration |
| | 13 | Improving Resilience Using Resilience4j |
| | 14 | Understanding Distributed Tracing |
| Part III | 15 | Introduction to Kubernetes |
| | 16 | Deploying Our Microservices to Kubernetes |
| | 17 | Implementing Kubernetes Features to Simplify the System Landscape |
| | 18 | Using a Service Mesh to Improve Observability and Management |
| | 19 | Centralized Logging with the EFK Stack |
| | 20 | Monitoring Microservices |
| | 21 | Installation Instructions for macOS |
| | 22 | Installation Instructions for Microsoft Windows with WSL 2 and Ubuntu |
| | 23 | Native Compiled Java Microservices |

---

## 第一部分　容器与云原生前置（Christudas《Java Microservices and Containers in the Cloud》第 7–14 章）

> [!tip] 定位
> 这 8 章是**容器与编排的底座**：Docker 原理 → 容器网络/日志 → Docker Compose → Kubernetes → K8s 上跑消息驱动微服务 → Helm → CI/CD → AWS EC2。
> 与第二部分（Larsson）的关系：**第二部分第 4 章开始直接用 Docker**，第 15–17 章直接上 Kubernetes + Helm。若 Kubernetes 概念不熟，先把本部分第 10、12 章过一遍。

### 第 7 章 Introducing Docker（p281）

> [!abstract] 本章主线
> 从「虚拟化为什么出现」讲到「容器为什么比 VM 轻」，再落到**动手**：用 Docker 跑 Tomcat、在**没有本地 JDK** 的情况下编译打包部署 Java Web App、用 Jib / Dockerfile 容器化 Spring Boot 微服务。

#### 7.1 Different Types of Virtualization（p282）

| 部署形态 | 特点 | 代价 |
|---|---|---|
| **传统物理机部署**（Traditional Deployment） | 每个新应用买一台新物理机；因为不知道性能需求，IT 部门**超额采购（over-purchase）** | 资本支出浪费 |
| **虚拟机（VM）** | Hypervisor（VMM）在宿主机上创建虚拟平台，多个 Guest OS 共享同一硬件 | 每个 VM 都要一份**完整的 OS**（GB 级）、启动慢、应用不可移植 |

**传统应用供应生命周期（7 步）**：① 数据中心备好物理服务器 → ② 安装/复用操作系统 → ③ 装应用所需工具 → ④ 装依赖 → ⑤ 跑软件 → ⑥ 应用退役 → ⑦ 服务器硬件重新利用/回收。

**Hypervisor 两类（必背）**：

| 类型 | 别名 | 运行位置 | 例子 |
|---|---|---|---|
| **Type 1** | native / bare metal | 直接跑在宿主硬件上，Guest OS 位于 hypervisor **之上一层** | Oracle VM、Microsoft Hyper-V、VMware ESX、Xen |
| **Type 2** | hosted | 跑在传统 OS 内部，Guest OS 成为硬件之上的**第三层软件** | Oracle VM VirtualBox、VMware Server/Workstation、Microsoft Virtual PC、KVM、QEMU、Parallels |

**VM 的四大硬伤**（这是 Docker 出现的直接动因）：
1. 操作系统镜像**重量级，GB 级**；
2. 启动过程慢；
3. 应用**不可移植**；
4. 启动一个 VM 可能要 **1–2 分钟**。

> [!note] 关键时间点
> **Docker 于 2013 年发布**，正是为了解决上述 VM 缺陷。

#### 7.2 Containers（p285）

- 容器用的是 **操作系统级虚拟化（OS level virtualization）**：不需要自己的完整 OS，**同一宿主机上所有容器共享宿主 OS** → 省下大量 CPU / RAM / 存储，也降低许可成本与打补丁运维成本。
- 容器抽象位于 **OS 层，把代码和依赖打包在一起**；启动快（秒级甚至毫秒级），**超高可移植**（笔记本 → 云 → VM → 裸金属）。

##### 7.2.1 History of Containers（p285）

| 时间 | 事件 |
|---|---|
| ~2000 | FreeBSD **Jails**——早期容器技术实现 |
| 2001 | **Linux VServer** 项目：单机跑多个通用 Linux server；把 userspace 切分成 Virtual Private Servers（VPS） |
| 2006 | 提出 "Generic Process Containers"，后更名 **Cgroups（Control Groups）**：把进程分组，保证每组分到内存/CPU/磁盘 I/O 份额，并**阻止任一容器独占资源** |
| 之后 | **Kernel namespaces**（后又分离出 **user namespaces**：进程可在容器内拥有 root 权限但容器外没有） |
| 2008 | IBM 创建 **LXC（Linux Containers Project）**；**LXC 1.0 于 2014 年发布** |
| — | **Seccomp**：Linux 内核特性，限制 task 可用的系统调用（适合把闲置 CPU 租给不可信的 guest） |
| — | **SELinux**：给「进程、文件、设备」打标签并定义标签间交互规则的访问控制方案，很适合加固容器 |
| 2015-06 | Docker 公司将 Docker 开源给 **OCI（Open Container Initiative）**，由 Linux Foundation 托管 |
| — | Docker 最初用 **LXC driver**，后迁到 **libcontainer**，即今天的 **runc** |

##### 7.2.2 Container Internals（p286）

- **namespace 是内核级特性**：把网络、磁盘等**全局资源**包进 namespace 后，只有同 namespace 的进程能看见/访问。
  - A namespace 的进程访问不到 B namespace 的内存；A 的进程也**看不到、无法与 B 的进程通信**。
- **Docker 的工作方式**：每个容器跑在自己的 namespace，但**与所有其他容器共用同一个 kernel**。隔离的来源是——内核知道该进程属于哪个 namespace，API 调用时只放行本 namespace 的资源。

##### 7.2.3 Virtualization vs. Containerization（p287）

> [!info] 建议复习原书图表：第 282 页 - 图 7-1（Traditional vs. VMs vs. containers）、第 287 页 - 图 7-2（VMs vs. containers）
> 核心结论：**虚拟化多了一整层 Guest OS + Hypervisor，容器直接复用宿主内核**。所以容器轻、快，但**安全隔离弱于 VM**；虚拟化能跑完全不同的 OS，容器只能跑**同内核的不同 Linux 发行版**。

- 虚拟化下，VM manager 接管 **CPU ring 0**（新 CPU 中称 **root mode**），拦截 Guest OS 的所有特权调用，制造「Guest OS 拥有自己硬件」的假象 → 安全性更紧。
- **容器不能跑完全不同的 OS**：因为共享宿主 kernel。但是可以在 **Ubuntu 宿主机上跑 Arch 镜像**——只要发行版用的是同一套 syscall。
- **反例**：Windows 不能跑在 Linux 容器里，因为 **syscall 不同**。

> [!warning] 易错点
> 「容器 = 轻量 VM」是错的。容器是**宿主机上的一组进程**，靠 namespace 做隔离、cgroups 做限额，没有自己的内核。

#### 7.3 Docker Concepts（p289）

##### 7.3.1 Layered Filesystems（p289）

- Docker 基于 **aufs**（advanced multi-layered unification filesystem），它实现了 **Unionfs**（Linux/FreeBSD/NetBSD 的 union mount）。
- **union mount**：把多个文件系统同时挂载、叠加覆盖，对外呈现为**单一一致的文件系统**。
- **Docker 术语**：这些被叠加的文件系统，每一个都叫一个 **image（镜像）**。

##### 7.3.2 Docker Images（p289）

镜像自底向上的分层（图 7-3、7-4、7-5、7-6）：

1. **bootfs**（boot filesystem）：与典型 Linux/UNIX 启动文件系统类似。容器启动后它被**卸载（unmount）**以释放 initrd 磁盘镜像占用的 RAM。普通 Docker 用户**永远不会接触它**。
2. **rootfs**（root filesystem）：可以是 Debian / Ubuntu 等一个或多个 OS。
3. 在 rootfs 之上用 union mount **继续叠加更多只读文件系统**。

| 对比项 | 传统 Linux 启动 | Docker |
|---|---|---|
| root 文件系统 | 先只读挂载，启动完成 + 完整性检查后**切换为 read-write** | **始终保持 read-only**，靠 union mount 往上叠只读层 |

**共享层带来的效率**（书里的算例，必记）：
- 传统 VM：1 个 1GB 镜像 × N 台 VM = **N GB**。
- Docker：1GB 镜像的绝大部分在容器间**共享**，**1000 个容器也可能总共只需略多于 1GB**（假设跑同一个 OS 镜像）。

**镜像栈术语**：顶层镜像是 **parent image**，逐层向下追溯，栈底那张叫 **base image**（图 7-6 Anatomy of a Docker image）。

##### 7.3.3 Docker Images vs. Containers（p293）

| 概念 | 定义 |
|---|---|
| **Image** | 只读模板（read-only template），用来构建容器 |
| **Container** | 从模板创建出来的**部署实例（deployed instance）** |

- 从镜像启动容器时，Docker 会在**顶部挂载一个 read-write 文件系统层**，你想让容器跑的进程就在这层里执行。

##### 7.3.4 写时复制 copy-on-write（p295）

流程（图 7-9 → 7-12）：

1. 容器启动时，**初始 read-write 层是空的**。
2. 要改某个文件 → 该文件从下面的只读层**被复制到 read-write 层**。
3. 只读版本**仍然存在**，只是被上面的副本**遮盖（hidden）**了。
4. 每个容器各自维护自己的 read-write 层，彼此**隔离**。
5. 改完后用 Docker **commit** → 生成**新镜像**，该镜像**只包含相对 base 的差异部分**。

> [!note] 核心考点
> **copy-on-write** 是 Docker 强大的关键特性之一：**只读镜像层永不改变**，变的是容器顶部的可写层。

##### 7.3.5 Docker Registry（p297）

- Registry 是存放镜像的仓库，可**公有/私有、本地/远程**，用于在不同开发环境和运行时之间共享镜像。
- 典型流程：**build 镜像 → push（上传）到 registry → 在另一台机器 pull（下载）并运行**。
- **Docker Hub** 是公共 registry 的例子。私有 registry 可自建（书中举例 JFrog Bintray）。
- **远程 repository（remote repository）**：充当远程 registry（Docker Hub / Bintray）的**缓存代理**，按配置参数控制缓存与代理行为。
- **JFrog Artifactory** 可作开发者机器与远程 registry 之间的**中间人**：完整实现 Docker Registry API 规范 → 能代理任何公有/私有 registry。首次请求镜像时下载并**存入本地缓存**，后续请求用**智能 checksum 查找**命中本地缓存直接返回。
  - 收益：**每个镜像只下载一次**；减少网络流量；屏蔽网络与远程 registry 故障。

#### 7.4 Hello World Tomcat in Docker（p299）

> [!tip] 前置假设
> 需要一个运行中的 **Docker Daemon**。书中的做法是**启动 Minikube 单节点 K8s 集群来提供 Docker Daemon**（macOS 上不用 Docker Desktop，见 Appendix E）。

##### 7.4.1 Run Tomcat Container（p300）

```bash
# Listing 7-1 启动 Minikube（minikube v1.25.2 on Darwin 12.4）
minikube start
# Listing 7-2 把 Docker CLI 指向 Minikube 里的 Docker Daemon
eval $(minikube docker-env)
```

> [!warning] 为什么必须 eval $(minikube docker-env)
> `minikube docker-env` 输出一组 **Bash 环境变量 export**，`eval` 让它们生效，从而让本机的 **docker CLI 连上 Minikube VM 里的 Docker Daemon**。
> 效果：镜像**直接构建在 Minikube 的 Docker 实例里**，并推到 Minikube 的 registry，部署时也用这个镜像。
> 若你用的是 **Docker Desktop 自带的 Daemon，则不需要**这一步。

```bash
# Listing 7-3 列出所有容器（运行中和已停止的）
docker ps
# 输出列：CONTAINER ID / IMAGE / COMMAND / CREATED / STATUS / PORTS / NAMES

# Listing 7-4/7-5 运行 Tomcat
docker run [OPTIONS] IMAGE [COMMAND] [ARG...]
docker run -it -p 8080:8080 tomcat
```

- **`-i`（--interactive）**：即使没 attach 也保持 STDIN 打开。
- **`-t`（--tty）**：分配一个伪终端（pseudo-tty）。
- 二者常合用为 **`-it`**：容器启动后把命令行 attach 上去，可看到输出并交互。

> [!note] docker run 内部做了什么（p303）
> 1. 判断本地有没有该镜像，**没有则从远端仓库 pull**；
> 2. Docker engine 用该镜像，并在镜像层栈之上**加一个可写层**；
> 3. 初始化镜像的 name、ID 和**资源限制（CPU、内存）**；
> 4. 从 IP pool 里找并绑定一个可用 IP，设置容器 IP；
> 5. 最后执行 `docker run` 末尾传入的那条命令。

书中实际输出（Tomcat 启动）：
```
Using CATALINA_BASE:   /usr/local/tomcat
Using JRE_HOME:        /usr/local/openjdk-11
26-May-2022 14:33:47.952 INFO [main] org.apache.catalina.startup.Catalina.start
  Server startup in [100] milliseconds
```

```bash
# Listing 7-7 取 Minikube IP
minikube ip        #  192.168.64.5
# Listing 7-8 访问
curl http://192.168.64.5:8080      #  HTTP Status 404 – Not Found...
```

> [!warning] 易错点：Tomcat 官方镜像返回 404 不是你装错了
> 这是 **Docker 社区提出安全关切后的刻意设计**（Tomcat 官方镜像默认 `webapps` 为空）。别去重装镜像。

```bash
# Listing 7-9 停止容器（用容器 ID 前 4 位即可）
docker stop 5b62
# 停止后：容器保留所有设置与文件系统改动（在可写顶层），但**内存中的一切都丢失**
curl http://192.168.64.5:8080
#  curl: (7) Failed to connect to 192.168.64.5 port 8080: Connection refused
```

#### 7.5 Build and Run Java App without Java（p307）

> [!abstract] 本节目标
> **开发机上不装 Java SDK / Java runtime**，照样编译、打包、部署、运行一个 Java 应用——办法是**把 Maven 装进容器里跑**。

##### 7.5.1 Using a Maven Container（p308）

```bash
# Listing 7-11
docker run --rm -it maven mvn --version
# Apache Maven 3.8.5 / Java version: 17.0.3, vendor: Eclipse Adoptium
```

**`--rm`**：命令执行完就**删除容器**（一次性任务必备）。

##### 7.5.2 Creating a Maven Archetype（p308）

```bash
# Listing 7-12 用 Maven 容器生成 maven-archetype-webapp
docker run --rm -it -v $(pwd):/workfolder -w /workfolder maven mvn archetype:generate \
  -DgroupId=com.acme.ecom.product -DartifactId=ProductWeb \
  -DarchetypeArtifactId=maven-archetype-webapp -DinteractiveMode=false
```

| 参数 | 含义 |
|---|---|
| `-v $(pwd):/workfolder` | 把**当前目录**挂载为容器内的 `/workfolder` |
| `-w /workfolder` | 把容器的**工作目录**设为 `/workfolder` |
| `--rm` | 执行完删除容器；但因为挂载目录**指向宿主机真实文件夹**，生成的 `ProductWeb` 工程**会保留下来** |

> [!warning] Minikube Daemon 的坑（p310）
> 用 Docker Desktop 时，新工程直接出现在宿主机 `ProductWeb` 目录；但本书用的是 **Minikube 内部的 Docker Daemon**，所以要 **`minikube ssh` 进到那台 VM 里**才看得到新工程（路径形如 `/Users/binil/binil/code/mac/mybooks/docker-03/ch07/ch07-01`）。

生成的工程结构：
```
ProductWeb/
├── pom.xml
└── src
    └── main
        ├── resources
        └── webapp
            ├── WEB-INF
            │   └── web.xml
            └── index.jsp
5 directories, 3 files
```

##### 7.5.3 Build and Package Using Maven Container（p311）

```bash
# Listing 7-14
docker run --rm -it -v $(pwd)/ProductWeb:/DockerHostProductWeb -w /DockerHostProductWeb \
  maven:3.8.5-jdk-11 mvn clean package
# [INFO] Building war: /DockerHostProductWeb/target/ProductWeb.war
# [INFO] BUILD SUCCESS  Total time: 02:07 min
```

打包后目录（注意 `target/` 是新增的）：
```
ProductWeb/
├── pom.xml
├── src/...
└── target
    ├── ProductWeb
    │   ├── META-INF
    │   └── WEB-INF/{classes,web.xml}
    ├── ProductWeb.war
    ├── classes
    └── maven-archiver/pom.properties
12 directories, 7 files
```

##### 7.5.4 Deploy Webapp Using Maven Container（p314）

- Tomcat 官方镜像的部署目录是 **`/usr/local/tomcat/webapps`**，把 war 丢进去即可。
- **路由映射规则（重要）**：war 文件名决定访问路径。`ProductWeb.war` 若命名为 **`product-web.war`** → 通过 **`/product-web`** 访问；**若想不要任何额外路径，artifact 必须命名为 `ROOT`**。

```bash
# Listing 7-16 把 war 挂进 webapps 并命名成 productapp.war
docker run -it -p 8080:8080 \
  -v $(pwd)/ProductWeb/target/ProductWeb.war:/usr/local/tomcat/webapps/productapp.war \
  tomcat
# deployWAR Deployment of web application archive [/usr/local/tomcat/webapps/productapp.war]
#   has finished in [255] ms

# Listing 7-17
curl http://192.168.64.5:8080/productapp/
# <html><body><h2>Hello World!</h2></body></html>

# Listing 7-18 停止
docker stop a198
```

#### 7.6 Build and Run Java App with Docker Compose（p316）

```yaml
# Listing 7-19 docker-compose.yml（ch07/ch07-01）
version: '2'
services:
    web:
        image: tomcat
        ports:
            - "8080:8080"
        volumes:
            - ./ProductWeb/target/ProductWeb.war:
                 /usr/local/tomcat/webapps/ROOT.war
            - ./ProductWeb/target/ProductWeb:
                 /usr/local/tomcat/webapps/ROOT
```

> [!note] 为什么挂载成 ROOT
> 上面 7.5.4 说过：**artifact 名为 ROOT → 无需额外路径**。这里靠目录挂载把 war 映射为 `ROOT.war`，于是访问地址变成 `http://192.168.64.5:8080/`（而不是 `/productapp`）。

```bash
# Listing 7-20 打包 + 起 landscape 一条命令
docker run --rm -it -v $(pwd)/ProductWeb:/ProductWebDockerHost -w /ProductWebDockerHost \
  maven:3.8.5-jdk-11 mvn package && docker-compose up
# [+] Running 2/0
#  ⠿ Network ch07-01_default  Created              0.1s
#  ⠿ Container ch07-01-web-1  Created              0.0s
# deployWAR Deployment of web application archive [.../webapps/ROOT.war] has finished in [333] ms

# Listing 7-21
curl http://192.168.64.5:8080/     #  <h2>Hello World!</h2>
```

#### 7.7 Build the First Java Microservice with Docker（p320）

##### 7.7.1 Dockerizing the Microservice Using Jib（p320）

**Jib** = Google 维护的开源 Java 工具，用于构建 Java 应用的 Docker 镜像（Maven / Gradle 双插件）。

| 优势 | 说明 |
|---|---|
| **不用写 Dockerfile** | 省掉手写构建脚本 |
| **不需要本地装 Docker** | 可直接构建并推送镜像 |
| **增量感知** | 每次构建都会捕获源码变化，省去单独的 docker build/push 命令，便于接入 CI |

> [!note] Jib 的默认猜测
> Jib 会替你合理猜测 **FROM** 和 **ENTRYPOINT**。Spring Boot 默认暴露 8080；要改成 8081 需同时改 Boot 配置和 jib 配置。默认使用 **distro-less Java 镜像**，想换 `alpine-java` 之类也可配置。

```xml
<!-- Listing 7-22 ~/.m2/settings.xml：仓库凭据 -->
<settings>
    </servers>
        <server>
            <id>registry.hub.docker.com</id>
            <username>binildas</username>
            <password>********</password>
        </server>
    </servers>
</settings>
```

```xml
<!-- Listing 7-23 父 pom 的 pluginManagement：com.google.cloud.tools / jib-maven-plugin / 3.4.1 -->
<!-- Listing 7-24 子模块 pom（ch07\ch07-02\02-ProductWeb\pom.xml） -->
<plugin>
    <groupId>com.google.cloud.tools</groupId>
    <artifactId>jib-maven-plugin</artifactId>
    <version>3.2.0</version>
    <configuration>
        <to>
            <image>registry.hub.docker.com/binildas/product-web</image>
        </to>
    </configuration>
</plugin>
```

> [!warning] 原文笔误（显式标注）
> Listing 7-23 的 `pluginManagement` 里声明版本 **3.4.1**，而 Listing 7-24 实际使用的 `<version>` 是 **3.2.0**，构建日志（Listing 7-25）也显示 `jib-maven-plugin:3.2.0:build`。**两处版本不一致**，本书未解释。

##### 7.7.2 Build and Push Images to Docker Hub（p324）

```bash
# 用**本地** Docker 实例构建（需要本地 Docker Daemon）
mvn compile jib:dockerBuild
# **不依赖本地 Docker Daemon** 直接构建并推送
mvn compile jib:build
```

日志要点：
```
[INFO] Containerizing application to registry.hub.docker.com/binildas/product-web...
[WARNING] Base image 'eclipse-temurin:8-jre' does not use a specific image digest
            - build may not be reproducible
[INFO] Container entrypoint set to [java, -cp, /app/resources:/app/classes:/app/libs/*,
            com.acme.ecom.product.EcomProductMicroserviceApplication]
[INFO] Skipping containerization because packaging is 'pom'...
[INFO] BUILD SUCCESS   Total time: 01:52 min
```

> [!note] Jib 自动推导出的 entrypoint
> `[java, -cp, /app/resources:/app/classes:/app/libs/*, com.acme.ecom.product.EcomProductMicroserviceApplication]`——即直接以 classpath 方式启动主类，而不是 `java -jar`。

##### 7.7.3 Docker Hub Registry and Repository（p326）

| 概念 | 定义 |
|---|---|
| **Registry（注册中心）** | Docker 分发系统里的组件，存放镜像（如 Docker Hub，免费、公有） |
| **Repository（仓库）** | 一组**相关镜像的集合/命名空间**：同名不同 tag 的镜像集合。例如 `binildas/product-web` |

- 命名规则：**`<用户名/命名空间>/<应用名>`**。应用叫 `product-web`、registry 用户名是 `binildas` → 落在 **`binildas/product-web`** 仓库。
- 可选择某个 tag 并删除（图 7-20）。

##### 7.7.4 Pull Image and Run Container（p328）

```bash
minikube start
eval $(minikube docker-env)
docker run -it -p 8080:8080 binildas/product-web
# Unable to find image 'binildas/product-web:latest' locally → 从 Docker Hub pull
# :: Spring Boot ::  (v3.0.6)
```

> [!question] 自测
> 既然是 Jib 直接推到 Docker Hub、本地 registry 里没有痕迹，为什么 `docker run` 时**先 pull 到本地 registry 再启动容器**？
> **答**：因为 `docker run` 的目标镜像必须存在于**当前 Docker Daemon 的本地 registry**；Jib 的 `jib:build` 走的是 registry API 直推，不落本地。所以运行前必须先 pull 回来。

```bash
minikube ip                 # 192.168.64.5
docker ps                   # 查看运行中的容器
docker stop e95b            # 停止（ID 前 4 位）
docker rm   e95b            # 删除容器
docker rmi  b547            # 从本地 registry 删除镜像（Untagged → Deleted）
```

> [!info] 原文现象标注
> `docker images` 显示 `binildas/product-web  latest  b547edfdc0be  **52 years ago**  247MB`。作者原话："Ignore the label that the image has been created '52 years ago,' I am not sure why it's displayed so." —— **这是 Jib 为可复现构建把时间戳归零导致的显示异常，不是错误**。

#### 7.8 Build a Microservice Using a Dockerfile（p333）

##### 7.8.1 Dockerfiles（p334）

- Dockerfile = 用**纯文本文件**描述的镜像构建配方；先指定 **base image**，然后一串构建指令。
- `docker build` 在 **build context** 中运行：context 是指定位置（PATH 或 URL）下的文件集合，**递归处理**（PATH 含所有子目录；URL 含仓库及其 submodule）。

```dockerfile
# Listing 7-35  ch07\ch07-03\Dockerfile
FROM openjdk:8-jdk-alpine
VOLUME /tmp
ARG JAR_FILE
COPY ${JAR_FILE} ecom.jar
ENTRYPOINT ["java","-jar","/ecom.jar"]
```

| 指令 | 本书解释（要点） |
|---|---|
| `FROM` | 以 openjdk 官方仓库的 **Alpine Linux + Java** 为基础镜像 |
| `VOLUME /tmp` | Spring Boot 默认在此创建工作目录；效果是在宿主机 `/var/lib/docker` 下建临时文件并链到容器 `/tmp`。**以非 root 用户运行容器时尤其必要** |
| `ARG` | **构建期变量**（build-time variable）。从 Dockerfile 里 `ARG` 声明那一刻起到镜像构建完成为止有效；**运行中的容器读不到 ARG 的值** |
| `COPY` | 把 jar 复制进镜像 |
| `ENTRYPOINT` | 容器启动时的可执行文件；写成 **JSON array** 形式，以便与 `CMD` 组合传应用参数 |

##### 7.8.2 Build and Run the Microservice Using a Dockerfile（p335）

```bash
# Listing 7-36  makeandrun.sh（一键脚本）
mvn -Dmaven.test.skip=true clean package
docker build --build-arg JAR_FILE=02-ProductWeb/target/*.jar -t binildas/product-web .
docker push binildas/product-web
sleep 10
docker rmi binildas/product-web
sleep 10
docker run -p 8080:8080 --name product-web binildas/product-web
```

```bash
minikube start
eval $(minikube docker-env)
docker login          # 直接登录会报错，见下
```

> [!warning] 易错点：在 Minikube Docker Daemon 下 `docker login` / `docker push` 会失败
> - `docker login` 报错：`Error saving credentials: error storing credentials - err: exec: "docker-credential-desktop": executable file not found in $PATH, out: ``
> - `docker push` 报错：`denied: requested access to the resource is denied`
> - **根因**：`eval $(minikube docker-env)` 之后你操作的是 **Minikube VM 的文件系统**，不是宿主机文件系统，凭据助手路径对不上。
> - **书中给出的解法**：`minikube ssh` **进到 VM 里**再 `docker login` + `docker push`：
>   ```
>   $ docker login
>   WARNING! Your password will be stored unencrypted in /home/docker/.docker/config.json.
>   Login Succeeded
>   $ docker push binildas/product-web
>   latest: digest: sha256:420cc888c575f695b5f2b84092b6bfa73d153bc0937cb846a28366ff14fa1f04 size: 1159
>   ```

```bash
# Listing 7-41 打包
mvn -Dmaven.test.skip=true clean package
# Listing 7-42 构建镜像（注意 --build-arg 传的是通配路径）
docker build --build-arg JAR_FILE=02-ProductWeb/target/*.jar -t binildas/product-web .
# Sending build context to Docker daemon  21.68MB
# Step 1/5 : FROM openjdk:8-jdk-alpine
# Step 2/5 : VOLUME /tmp
# Step 3/5 : ARG JAR_FILE
# Step 4/5 : COPY ${JAR_FILE} ecom.jar
# Step 5/5 : ENTRYPOINT ["java","-jar","/ecom.jar"]
# Successfully built 079251d7b3b0

# Listing 7-44 先删本地镜像，验证真的推送成功
docker rmi binildas/product-web
# Listing 7-45 再运行（触发从 Docker Hub 拉取）
docker run -p 8080:8080 --name product-web binildas/product-web
# 访问 http://192.168.64.5:8080/product.html
```

> [!tip] 三种容器化 Java 微服务的方式对比（本章给全了）
> | 方式 | 是否需要 Dockerfile | 是否需要本地 Docker | 典型命令 |
> |---|---|---|---|
> | **Jib** | 否 | 否（`jib:build`） | `mvn compile jib:build` |
> | **Dockerfile + docker build** | 是 | 是 | `docker build --build-arg JAR_FILE=... -t img .` |
> | **Docker Compose** | 视服务定义 | 是 | `docker-compose up` |

#### 7.9 Summary（p343）

- 容器擅长**打包、运输、并在目标环境执行代码**，无需在目标机器上做大量应用专属设置；可以把容器当**黑盒**对待。
- 本章用「**只靠容器里的 Maven、本地无 Java SDK**」就完成构建/打包/部署/运行，来证明这一点。

---

### 第 8 章 Microservice Containers（p323 起，语料 PAGE 64）

> [!abstract] 本章主线
> 单个容器没意思，**多个微服务容器互相通信**才是真场景。本章主线是**容器网络**：links（遗留）→ networks（推荐）→ 容器日志排查 → 三个实战：微服务连宿主 PostgreSQL、连容器中的 PostgreSQL、连容器中的 MongoDB。

#### 8.1 章节目标（p346）

本章覆盖 4 个场景：
1. 微服务容器**互相连接**；
2. 微服务容器连**宿主机上的 PostgreSQL**；
3. 微服务容器连**容器中的 PostgreSQL**；
4. 微服务容器连**容器中的 MongoDB**。

> [!note] 为什么容器天然适合微服务
> 若多个微服务用不同技术栈，团队要维护比单体**更多**的环境。Docker 能在同一台服务器上管理、部署成百上千个微服务，且**容器比 VM 需要更少计算资源**，同时提供足够隔离让异构技术**并存**。

#### 8.2 Container Networking（p346）

##### 8.2.1 Links（p346）

- 安装 Docker 时会自动创建一个默认的 **bridge 网络**；Docker 的网络子系统是**可插拔的（pluggable，通过 driver）**。
- 在 Docker network 特性出现之前，靠 **link** 让容器互相发现并安全传递信息。
- 现在仍可创建 link，但**在默认 bridge 与用户自定义网络中的行为不同**。

> [!warning] Links 是遗留特性
> 书中原话：link 是 **legacy feature**，**将来可能被移除**，建议改用 network。
> 唯一一个「用户自定义网络不支持、而 link 今天还能做」的事：**在容器间共享环境变量**。但**用 volume 共享环境变量是更好的、更可控的方式**。

##### 8.2.2 Networks（p347）

| 网络类型 | 适用场景 |
|---|---|
| **Bridge** | **同一 Docker 宿主机**上的多个容器互相通信（最常用） |
| **Host** | 网络栈**不与 Docker 宿主机隔离**，但容器其他方面仍隔离 |
| **Overlay** | 跑在**不同 Docker 宿主机**上的容器需要通信；或 swarm services 下多应用协作 |
| **Macvlan** | 从 VM 架构迁移，或需要容器在网络上**看起来像物理主机**（每个有唯一 MAC 地址） |
| **第三方网络插件** | 与专用网络栈集成 |

#### 8.3 Container Logs（p348）

> [!note] 为什么要有容器日志
> 同一基础设施上跑很多应用时，出事要有排查手段——**Docker Logs** 就是干这个的。

##### 8.3.1 Console Output Logging（p348）

- 运行容器时可直接看到 **STDOUT** 日志（如 `docker run -it -p 8080:8080 binildas/product-web`，会看到 `:: Spring Boot :: (v3.2.0)` 与启动日志）。
- 用容器 ID 查看日志：

```bash
eval $(minikube docker-env)
docker logs e95b2b5eb64e          # Listing 8-2 查看已有日志（含时间戳的输出流）
docker logs --follow e95b2b5eb64e # Listing 8-3 持续跟踪
```

> [!tip] `--follow` 的语义
> 等价于 Linux `tail -f`（`tail --follow` 默认跟随 file descriptor）。**`docker logs --follow` 是监控容器实时日志最常用的选项**。
> 注意：不加 `--follow` 的 `docker logs` **不会持续输出**。

> [!info] 版本标注（原文不一致）
> 同一段 Spring Boot 启动日志，第 7 章 Listing 7-28（p330）显示 `:: Spring Boot :: (v3.0.6)`，本章 Listing 8-1（p349）显示 `(v3.2.0)`。**两处版本号不一致**，本书未说明原因。

#### 8.4 Microservice and MongoDB Containers Using Links（p350）

##### 8.4.1 Designing the Container Topology（p350）

拓扑（图 8-1）：**Product Web（consumer）** 单容器 + **Product Server（provider）** 容器 + **MongoDB** 容器，共 3 个容器，用 REST 通信。

> [!note] 微服务划分的要点
> Product Server 容器与 MongoDB 容器**被归为同一个「Product Server 微服务」**——因为微服务是**自包含单元、拥有自己的数据**。这个 MongoDB 实例**完全由 Product Server 微服务独占**，外部不必关心它。

**用户与部署的两种交互**：
- **CLI**：运行在 **userspace 内存**中，作为部署管理界面。用户态程序**不能修改内核空间内存**；操作系统是用户程序与硬件之间的接口。
- **浏览器**：访问业务服务提供的业务功能。

> [!note] Docker Engine / Docker CLI 的位置
> 二者都是跑在 **userspace** 的程序。每个容器作为 **Docker engine 的子进程**运行，各自的 delegate 进程跑在**自己的内存子空间**中。**容器内程序无法访问邻居容器的内存与资源**。
> 图 8-1 是**逻辑视图**：基础设施层面是两个容器，但架构层面它们是同一个微服务。

##### 8.4.2 Run Containers Using Dockerfiles（p353）

> [!tip] 本章所有例子共用的前置两步
> ```bash
> minikube start
> eval $(minikube docker-env)
> ```

```bash
# Listing 8-4  ch08\ch08-01\makeandrun.sh
mvn -Dmaven.test.skip=true clean package
docker build --build-arg JAR_FILE=02-ProductWeb/target/*.jar   -t ecom/product-web .
docker build --build-arg JAR_FILE=01-ProductServer/target/*.jar -t ecom/product-server .
docker run -d -it -p 27017:27017 --name mongo mongo:3.6
docker run -d -p 8081:8081 --link mongo:mongo --name product-server ecom/product-server
docker run -d -p 8080:8080 --link product-server:product-server --name product-web ecom/product-web
```

- **同一份 Dockerfile，靠 `--build-arg JAR_FILE` 参数化不同的 jar 路径**，就能构建出 `ecom/product-web:latest` 与 `ecom/product-server:latest` 两个镜像（**template-enabled Dockerfile** 的价值）。
- **`--link <容器名>:<别名>`** 显式声明依赖：Product Server 依赖 MongoDB，Product Web 依赖 Product Server。
- **`-d`**：后台（daemon 子进程）运行，这样可以一边访问应用一边看日志。

```dockerfile
# Listing 8-5  ch08\ch08-01\Dockerfile（与 Listing 7-35 相同）
FROM openjdk:8-jdk-alpine
VOLUME /tmp
ARG JAR_FILE
COPY ${JAR_FILE} ecom.jar
ENTRYPOINT ["java","-jar","/ecom.jar"]
```

构建产物观察：`Sending build context to Docker daemon **67.45MB**` → `Successfully tagged ecom/product-web:latest` / `ecom/product-server:latest`。

```bash
# Listing 8-7 三个容器都在跑
docker ps
# f19bb132fa30  ecom/product-web     "java -jar /ecom.jar"  ... 0.0.0.0:8080->8080/tcp  product-web
# 03c80c666627  ecom/product-server  "java -jar /ecom.jar"  ... 0.0.0.0:8081->8081/tcp  product-server
# e0e9a00ce90d  mongo:3.6            "docker-entrypoint.s..." ... 0.0.0.0:27017->27017/tcp  mongo

# Listing 8-8/8-9 看日志
docker logs --follow 03c80c666627
docker logs --follow f19bb132fa30
```

Product Server 日志的特征输出（说明它在启动时重建初始数据）：
```
InitComponent.init:68 - Start...
InitComponent.init:72 - Deleting all existing data on start...
InitComponent.init:77 - Creating initial data on start...
InitComponent.init:126 - End
```

##### 8.4.3 Testing the Microservice Containers（p358）

```bash
minikube ip     # 192.168.64.5
# 浏览器访问 http://192.168.64.5:8080/product.html
```

##### 8.4.4 清理脚本（p359）

```bash
# Listing 8-11  ch08\ch08-01\clean.sh
mvn -Dmaven.test.skip=true clean
docker stop product-web
docker stop product-server
docker stop mongo
docker rm product-web
docker rm product-server
docker rm mongo
docker rmi -f ecom/product-web
docker rmi -f ecom/product-server
```

> [!warning] ch08-01 的 clean.sh 没有删网络
> 本例用的是 **link** 而非自定义网络，所以无需 `docker network rm`。对比 8.5 的 clean.sh（Listing 8-21）**多了一行 `docker network rm ecom-network`**。

#### 8.5 Microservice and MongoDB Containers Using a Network（p360）

> [!abstract] 与 8.4 的唯一区别
> 拓扑完全一致（图 8-1），只是把 **link 换成 net（用户自定义网络）**。

```bash
# Listing 8-13  ch08\ch08-02\makeandrun.sh
mvn -Dmaven.test.skip=true clean package
docker build --build-arg JAR_FILE=02-ProductWeb/target/*.jar   -t ecom/product-web .
docker build --build-arg JAR_FILE=01-ProductServer/target/*.jar -t ecom/product-server .
docker network create ecom-network
docker pull mongo:3.6
docker run -d -it -p 27017:27017 --name mongo --net=ecom-network mongo:3.6
docker run -d -p 8081:8081 --net=ecom-network --name product-server ecom/product-server
docker run -d -p 8080:8080 --net=ecom-network --name product-web   ecom/product-web
```

> [!note] `docker network create` 的默认行为
> 不带 `--driver` 时**默认使用 bridge driver**。创建后会生成网络 ID，后续可用该 ID 引用网络（连接容器、查看属性）。

```bash
# Listing 8-15
docker network ls
# NETWORK ID     NAME           DRIVER    SCOPE
# 435b063e810b   bridge         bridge    local
# 129e1b5f4de5   ecom-network   bridge    local
# 28731f4db9e0   host           host      local
# 2480825a3deb   none           null      local

# Listing 8-17
docker network inspect ecom-network
```

`docker network inspect` 关键字段（真实输出）：
```json
"Name": "ecom-network",
"Id": "129e1b5f4de5a5c2bff188496f0148eed01204924d0c09c0be9be9d1f4e9557e",
"Scope": "local",
"Driver": "bridge",
"EnableIPv6": false,
"IPAM": { "Driver": "default", "Config": [
   { "Subnet": "172.20.0.0/16", "Gateway": "172.20.0.1" } ] },
"Internal": false,
"Attachable": false,
"Ingress": false,
"Containers": {
  "...": { "Name": "mongo",          "MacAddress": "02:42:ac:14:00:02", "IPv4Address": "172.20.0.2/16" },
  "...": { "Name": "product-web",    "MacAddress": "02:42:ac:14:00:04", "IPv4Address": "172.20.0.4/16" },
  "...": { "Name": "product-server", "MacAddress": "02:42:ac:14:00:03", "IPv4Address": "172.20.0.3/16" } }
```

> [!note] 关键结论
> 同一 bridge 网络内的容器**各自拿到一个 172.20.x.x 的私有 IP**，并且可以用**容器名互相解析**（这就是 `--net=ecom-network` 替代 `--link` 后仍能 `http://product-server:8081` 的原因）。

启动耗时实测（Listing 8-18/8-19）：Product Server `Started ... in 10.378 seconds (JVM running for 11.925)`；Product Web `in 9.058 seconds (JVM running for 10.648)`。

清理脚本多一行：
```bash
docker network rm ecom-network     # Listing 8-21 最后一行
```

#### 8.6 Microservice Container with PostgreSQL in Host（p369）

##### 8.6.1 Designing the Container Topology（p369）

图 8-2 的 5 个要点（数字标号）：
1. Product Web → Product Server 用**容器间网络**连接。
2. 连 PostgreSQL **光靠容器网络不够**，必须**显式告诉 Product Server 容器宿主机的 IP**。
3. PostgreSQL **没有容器化**，不使用任何虚拟化，**直接跑在宿主 OS 上**。
4. PostgreSQL **直接使用宿主机器资源**（尤其是数据存储）。
5. Product Server 微服务**不是物理组织**，而是「Product Server 容器 + 宿主 PostgreSQL」的**虚拟组合**。

> [!warning] 核心考点：为什么把数据库放在容器外
> Docker 这类编排工具的**设计假设是「无状态」（stateless）**——运行期间不应保存数据。若容器是有状态的，那么**从同一个镜像实例化的多个容器可能表现各异**。
> 而数据库天生**存状态 = 有状态**。所以图 8-2 这种「库在容器外」的架构是合理的。
> 生产环境里，这个单库（或集群）通常应放在**公有云的 DBaaS** 上，而不是本地宿主机。

##### 8.6.2 Container to PostgreSQL in Host Configuration（p371）

因为 Postgres 跑在宿主系统上，必须**允许 Docker 容器连到本地 PostgreSQL**。若不想用 `--network host` 让容器共享宿主网络，就需同时配置**数据库**和**容器**。

> [!info] 需参考 Appendix C 的两节（本 PDF 未包含该附录）
> 1. Opening a PostgreSQL server for remote clients
> 2. Opening PostgreSQL on a host machine for Docker clients

##### 8.6.3 Run Containers Using Dockerfiles（p372）

```bash
# Listing 8-23 启动宿主上的 PostgreSQL
pg_ctl -D /Library/PostgreSQL/12/data start

# Listing 8-24 取宿主 IP（macOS）
ipconfig getifaddr en0      #  192.168.29.96
```

```bash
# Listing 8-25  ch08\ch08-03\makeandrun.sh
mvn -Dmaven.test.skip=true clean package
docker build --build-arg JAR_FILE=01-ProductServer/target/*.jar -t ecom/product-server .
docker build --build-arg JAR_FILE=02-ProductWeb/target/*.jar   -t ecom/product-web .
docker network create ecom-network
docker run -d -p 8081:8081 --net=ecom-network --add-host=host:192.168.29.96 \
  --name product-server -e DB_SERVER=host:5432 -e POSTGRES_DB=productdb \
  -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgre ecom/product-server
docker run -d -p 8080:8080 --net=ecom-network --name product-web \
  -e acme.PRODUCT_SERVICE_URL=http://product-server:8081/products ecom/product-web
```

> [!note] `--add-host` 的机制（必记）
> `--add-host=host:192.168.29.96` 会把 `host → 192.168.29.96` **写进容器的 `/etc/hosts`**。于是容器内部可以用名字 **`host`** 连接宿主系统。这就是「容器访问宿主数据库」的标准做法。

启动日志特征（Hibernate 插入初始数据）：
```
Creating 2 new products in DB during initialization
Hibernate: insert into product (code, prodname, price, title) values (?, ?, ?, ?)
Hibernate: insert into product (code, prodname, price, title) values (?, ?, ?, ?)
Started EcomProductMicroserviceApplication in 13.101 seconds (JVM running for 15.006)
```

测试：`http://192.168.64.5:8080/product.html`，新增一条产品后刷新浏览器可见；再用 **pgAdmin** 连宿主库确认数据真的落库（图 8-6）。

> [!warning] 原文笔误（显式标注）
> p376 的 URL 写成 `http://192.16 8.64.5:8080/product.html`（IP 中间被插入了一个空格/制表符），正确应为 `http://192.168.64.5:8080/product.html`。同页其他 Listing 均为 `192.168.64.5`。

#### 8.7 Microservice and PostgreSQL in Container（p381）

> [!tip] 什么时候把数据库也放进容器
> 上一节说了有状态应用最好放容器外，但也有用例需要库在容器内——**最典型的是「快速测试」**。整条链路全容器化，一条命令起、一条命令清。

```bash
# Listing 8-33  ch08\ch08-04\makeandrun.sh
mvn -Dmaven.test.skip=true clean package
docker build --build-arg JAR_FILE=01-ProductServer/target/*.jar -t ecom/product-server .
docker build --build-arg JAR_FILE=02-ProductWeb/target/*.jar   -t ecom/product-web .
docker network create ecom-network
docker run -d --net=ecom-network --name postgres-docker -e POSTGRES_DB=productdb \
  -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgre -p 5432:5432 -d postgres:15.3-alpine3.18
docker run -d -p 8081:8081 --net=ecom-network --name product-server \
  -e DB_SERVER=postgres-docker:5432 -e POSTGRES_DB=productdb \
  -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgre ecom/product-server
docker run -d -p 8080:8080 --net=ecom-network --name product-web \
  -e acme.PRODUCT_SERVICE_URL=http://product-server:8081/products ecom/product-web
```

**postgres 镜像环境变量语义（必背）**：

| 环境变量 | 是否必填 | 含义 |
|---|---|---|
| `POSTGRES_DB` | 可选 | 镜像启动时创建的**默认数据库名**。不指定则用 `POSTGRES_USER` 的值 |
| `POSTGRES_USER` | 可选 | 配合 `POSTGRES_PASSWORD` 设置用户及密码；该用户被创建为**超级用户**，并**创建同名数据库**（上面被 `POSTGRES_DB` 覆盖）。不指定则默认用户 `postgres` |
| `POSTGRES_PASSWORD` | **必填** | 使用该镜像**必须**设置，**不得为空或未定义**；它设置 `POSTGRES_USER` 指定超级用户的密码 |

其余：`--name postgres-docker` 命名；`-p 5432:5432` 端口映射（便于 pgAdmin/psql 从外部连入）；`-d` 后台运行。

> [!warning] 原文矛盾（显式标注）
> Listing 8-33（p384）脚本里用的是 **`postgres:15.3-alpine3.18`**，而紧接着 p384 单独解释的 `docker run` 命令、以及 Listing 8-34 的构建输出（p386）用的都是 **`postgres:9.6-alpine`**（日志中 `9.6-alpine: Pulling from library/postgres`、`psql (9.6.24)`）。**同一例子出现了两个不同的镜像 tag，本书未解释**。
> 另外 Listing 8-33 的 postgres 那一行**出现了两次 `-d`**（`docker run -d ... -p 5432:5432 -d postgres:...`），属于冗余笔误。

```bash
# Listing 8-39/8-40 进容器用 psql 验证
docker exec -it postgres-docker bash
bash-5.1# psql -U postgres
psql (9.6.24)
postgres=# \list          # 列出数据库：postgres / productdb / template0 / template1
postgres=# \conninfo      # You are connected to database "postgres" as user "postgres" via socket in "/var/run/postgresql" at port "5432".
postgres=# \c productdb   # 切换库
productdb=# select * from product;
#  productid |  prodname    | code    | title                   | price
#          1 | Kamsung D3   | KAMSUNG | Kamsung Trios 12 in..   | ...
#          2 | Lokia Pomia  | LOKIA   | Lokia 12 inch..         | ...
# 浏览器新增一条后：
#          3 | Fourth Prod  | FOURTH  | Fourth Product for ...
productdb=# \q
```

#### 8.8 Container Storage（p392）

> [!abstract] 为什么需要 volume
> 容器文件系统**默认是只读 + 临时的**：`docker run` 在只读层栈之上放一个 read-write 层，你可以增删改文件，**但只有 commit 回镜像才会持久化**。存数据不该这样。
> 更好的做法是**把容器生命周期与它管理的数据解耦**。

##### 8.8.1 Volumes（p394）

| 特性 | 说明 |
|---|---|
| 定位 | **持久化容器产生/使用的数据的首选机制** |
| 优于容器可写层 | 更适合长期数据；**不会增大使用它的容器的体积**；**内容独立于某个容器的生命周期** |
| 性能 | **不属于 union filesystem** → 写操作瞬时、尽可能快，且**无需 commit** |
| 宿主可见性 | 存在于 union filesystem 之外，以**宿主文件系统上的普通目录和文件**形式存在 |

**两种创建方式**：① 运行镜像时用 **`-v`** 选项；② 启动容器前**先创建 volume**（命令方式）。

```bash
docker run -d -it -p 27017:27017 --name mongo --net=ecom-network \
  -v /Users/binil/dockerbook/ch08-05/mongodata:/data/db  mongo:3.6
```

`-v <宿主目录>:<容器内目录>` 把宿主目录映射进 Mongo 容器的 `/data/db`。

#### 8.9 Microservice and MongoDB Containers Using File Mount（p394）

> [!note] 与本章前两个 MongoDB 例子的区别
> 拓扑同图 8-1（图 8-9），但**用 volume 挂载持久化 Mongo 数据**。

图 8-9 的三层解读：
- 用 `-v` 映射了卷 → Mongo 容器的持久化命令**被委托给文件系统抽象**；
- 操作系统的文件系统抽象把 Mongo 数据组织成**文件、目录等结构**；
- 硬件层由**存储设备**（磁盘/半导体器件等）保存数字数据。

> [!warning] 易错点：Minikube 里的卷目录会随 Minikube 停止而丢失
> 书中原话：该目录在 **Minikube VM 中自动创建**；`Remember, all of this will be lost when you stop the Minikube.`
> 若用宿主机上的 Docker，可以手动创建该目录。

```bash
# Listing 8-43  ch08\ch08-05\makeandrun.sh（比 8-13 只多一个 -v）
docker run -d -it -p 27017:27017 --name mongo --net=ecom-network \
  -v /Users/binil/dockerbook/ch08-05/mongodata:/data/db  mongo:3.6
```

```bash
# Listing 8-46 进 Minikube VM 看数据目录是否真的生成
minikube ssh
$ ls /Users/binil/dockerbook/ch08-05/mongodata
# WiredTiger            diagnostic.data
# WiredTiger.lock       index-1--7375842170208132306.wt
# WiredTiger.turtle     index-10--7375842170208132306.wt
# WiredTiger.wt         index-3--7375842170208132306.wt
# WiredTigerLAS.wt      index-5--7375842170208132306.wt
# _mdb_catalog.wt       index-6--7375842170208132306.wt
# collection-0--...wt   index-8--7375842170208132306.wt
# collection-2--...wt   journal
# collection-4--...wt   mongod.lock
# collection-7--...wt   sizeStorer.wt
# collection-9--...wt   storage.bson
```

> [!info] 验证卷真的独立于容器生命周期（p402）
> 1. `docker rm -f bf4ccedcd7b4` —— **强制删除正在运行的 Mongo 容器**；
> 2. 用**完全相同的 `-v` 卷**再起一个新 Mongo 容器；
> 3. 数据应仍然存在——这就证明了卷在宿主文件系统上，不受容器生命周期影响。

#### 8.10 Summary（p404）

- 第 7 章开启容器之旅，本章扩展到**微服务容器 × 数据库容器的多种组合**。
- 还剩一件事没做：**消息代理（message broker）的容器化**——放到第 9 章用 Docker Compose 演示 Kafka 容器。

> [!note] 本章 5 个实战例子的递进关系（复习主线）
> | 例子 | 目录 | 连接方式 | 数据库位置 |
> |---|---|---|---|
> | 8.4 | ch08-01 | **link**（遗留） | MongoDB 容器 |
> | 8.5 | ch08-02 | **network（bridge）** | MongoDB 容器 |
> | 8.6 | ch08-03 | network + `--add-host` | **宿主 PostgreSQL** |
> | 8.7 | ch08-04 | network | PostgreSQL 容器 |
> | 8.9 | ch08-05 | network + **`-v` 卷挂载** | MongoDB 容器（数据持久化） |

---

### 第 9 章 Composing Multi-Service Containers（p355 起，语料 PAGE 124）

> [!abstract] 本章主线
> 单个 `docker run` 已经不够用了——**一个 YAML 文件 + 一条命令**管理整个 landscape。
> 四个例子逐级加复杂度：PostgreSQL → MongoDB → PostgreSQL + Kafka → MongoDB + Kafka。

#### 9.1 Introducing Docker Compose（p405）

- Docker Compose 用来**定义并运行多容器 Docker 应用/微服务**。一个哪怕很简单的微服务应用也会有**十几个以上**微服务，远超传统单体那种单个 `.ear`/`.jar` 部署。
- 用**单个 YAML** 配置应用的所有服务，然后**一条命令**创建并启动全部服务。

> [!note] Compose 三步法（必背）
> 1. 用 **Dockerfile** 定义应用环境，使其**可以在任何地方复现**。
> 2. 在 **docker-compose.yml** 里定义组成应用的各个服务，使它们能在**隔离环境中一起运行**。
> 3. 最后运行 **`docker compose up`**，启动并运行整个应用。

##### 9.1.1 Docker Compose YAML（p407）

- 声明规则集中在**单个 `docker-compose.yml`**。YAML 规则**既人类可读又机器优化**，足够表达多容器间的相互依赖。
- 一个 Compose 文件必须指定**Compose 文件格式版本**、**至少一个 service**，可选 **volumes** 与 **networks**。

```yaml
# Listing 9-1  通用格式
version: "3"
services:
  ...
  ...
volumes:
  ...
networks:
  ...
```

| 顶层键 | 语义 |
|---|---|
| **volumes** | 宿主计算机上的**物理磁盘区域**，在宿主与容器之间、甚至容器之间共享；即**宿主上一个共享目录**，对有访问权限的容器可见 |
| **networks** | 定义容器之间、容器与宿主之间的**通信路径与规则**。**共享/公共网络区**让容器的服务互相可发现；**私有区**则把它们隔离成虚拟沙箱 |
| **services** | 相关容器服务的**逻辑分组** |

```yaml
# Listing 9-2  典型三层服务
services:
    app:
        image: my-js-app
        ...
    backend:
        image: my-boot-app
        ...
    db:
        image: mongo
        ...
```

##### 9.1.2 Docker Compose Use Cases（p408）

| 场景 | 价值 |
|---|---|
| **开发（developer）环境** | 把一份**多页的「新人上手指南」压缩成一个机器可读的 Compose 文件 + 几条命令**；Compose 文件还能**文档化并配置应用的全部服务依赖**（数据库、消息队列、缓存、Web 服务 API、前端应用等）。一条 `docker-compose up` 为每个依赖创建并启动一个或多个容器 |
| **自动化测试环境** | 持续集成/持续部署中，Compose 提供**按需创建与销毁测试环境**的便捷方式 |

```bash
docker-compose up
./run_your_tests
docker-compose down
```

#### 9.2 Composing Microservice with PostgreSQL Containers（p409）

##### 9.2.1 Composing the Container Topology（p410）

图 9-1：Product Web + Product Server 容器提供**业务服务**，PostgreSQL 容器提供**持久化状态的应用服务**。

##### 9.2.2 Understanding the Source Code（p411）

```
ch09-01
├── 01-ProductServer
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/...
├── 02-ProductWeb
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/...
├── README.txt
├── clean.sh
├── docker-compose.yml
├── makeandrun.sh
└── pom.xml
```

##### 9.2.3 docker-compose.yml（p412）

```yaml
# Listing 9-4  ch09\ch09-01\docker-compose.yml
version: "3"
services:
    db:
        image: "postgres:9.6-alpine"
        container_name: postgres-docker
        volumes:
            - product-data:/var/lib/postgresql/data
        ports:
            - 5432:5432
        environment:
            - POSTGRES_DB=productdb
            - POSTGRES_USER=postgres
            - POSTGRES_PASSWORD=postgre
        networks:
            - ecom-network
    server:
        build: ./01-ProductServer
        image: ecom/product-server
        container_name: product-server
        ports:
            - "8081:8081"
        depends_on:
            - "db"
        environment:
            - DB_SERVER=postgres-docker:5432
            - POSTGRES_DB=productdb
            - POSTGRES_USER=postgres
            - POSTGRES_PASSWORD=postgre
        networks:
            - ecom-network
    web:
        build: ./02-ProductWeb
        image: ecom/product-web
        container_name: product-web
        depends_on:
            - "server"
        ports:
            - "8080:8080"
        environment:
            - acme.PRODUCT_SERVICE_URL=http://product-server:8081/products
        networks:
            - ecom-network
volumes:
    product-data:
networks:
    ecom-network:
```

> [!note] Compose 关键字语义（p414，必背）
> - **service** = 应用内**计算资源的抽象定义**，可**独立于其他组件扩缩容/替换**。每个 service 背后由容器支撑，由平台按副本要求与放置约束运行；由「**一个 Docker 镜像 + 一组运行时参数**」定义，该 service 内所有容器**用相同参数一致地创建**。
> - **`build: ./01-ProductServer`**：用 `build` 关键字传 Dockerfile 所在**路径**（相对 docker-compose.yml 所在目录再进一层）。
> - **`image:`**（如 db）：镜像已发布到 Docker Hub 或别的 Registry，**直接按名字+tag 引用**。
> - **`build` + `image` 同时写**（如 server/web）：**给构建产物命名**，使其对其他服务可用。
> - **`ports`**：把服务端口**声明式地暴露**给宿主（web 8080、server 8081、db 5432），也可在宿主侧选不同端口。
> - **服务间通信**：同一 network 内的服务，直接**用容器名 + 端口互相引用**（如 `product-server:8081`，前提是该端口通过 `expose` 开放）。
> - **volume**：Docker 同时管理**匿名卷与命名卷**，自动挂载到宿主上自动生成的目录。`product-data` 是**命名卷**，供 db 服务使用，映射到容器内 `/var/lib/postgresql/data`。
> - **`depends_on`**：建立**依赖链**，让某些服务**先加载、后卸载**。本例 `server depends_on db`、`web depends_on server`——因为 server 的初始化脚本要往 db 插初始数据。
> - **环境变量**：支持静态与动态（`${}` 写法）。

> [!warning] `depends_on` 不等于「等它就绪」
> 本书只说它能控制**加载/卸载顺序**。它**不等待数据库真正可以接受连接**——这是 Compose 使用者最常踩的坑（应用启动快于 DB 初始化就会连不上）。

##### 9.2.4 多阶段构建 Dockerfile（p414）

```dockerfile
# Listing 9-5  ch09\ch09-01\01-ProductServer\Dockerfile
FROM maven:3.6.1-jdk-8-slim AS build
RUN mkdir -p /workspace
WORKDIR /workspace
COPY pom.xml /workspace
COPY src /workspace/src
RUN mvn -f pom.xml clean package
FROM openjdk:8-alpine
COPY --from=build /workspace/target/*.jar app.jar
EXPOSE 8081
ENTRYPOINT ["java","-jar","app.jar"]
```

> [!note] multi-stage build 要点
> - 可以在一个 Dockerfile 里用**多个 `FROM`**，每个 `FROM` 可用**不同 base**，并**开启一个新的构建阶段**；可以**选择性地把产物从一个阶段复制到另一个阶段**。
> - 用 **`AS <NAME>`** 给阶段命名（本例 `build`），第二阶段用 **`COPY --from=build`** 引用。
> - 好处：**即使 Dockerfile 里的指令后来被重排，`COPY` 也不会失效**（不再依赖阶段序号）。

##### 9.2.5 Run Containers Using Docker Compose（p415）

```bash
# Listing 9-6/9-7
minikube start
eval $(minikube docker-env)
# makeandrun.sh 内容就一行
docker-compose up
```

首次构建输出要点（Listing 9-8）：`[+] Building 58.4s (16/20)`，Maven 在**容器内**下载依赖（`Downloading from central: https://repo.maven.apache.org/maven2/...`）。

完成输出（Listing 9-9）：
```
[+] Building 381.2s (21/21) FINISHED
 => => writing image sha256:76407061fc0df84b795e7aa818e4eca8189ba2d4e76f6
 => => naming to docker.io/ecom/product-web
 => => naming to docker.io/ecom/product-server
[+] Running 4/2
 ⠿ Network ch09-01_ecom-network  Created
 ⠿ Container postgres-docker     Created
 ⠿ Container product-server      Created
 ⠿ Container product-web         Created
Attaching to postgres-docker, product-server, product-web
postgres-docker  | PostgreSQL Database directory appears to contain a database; Skipping initialization
product-server   | :: Spring Boot ::  (v3.2.0)
product-server   | Started EcomProductMicroserviceApplication in 30.06 seconds (JVM running for 33.926)
```

> [!warning] 常见坑：`docker-credential-desktop.exe` not found
> 作者在 Mac 的 Minikube Docker 环境首次构建时报：`exec: "docker-credential-desktop.exe": executable file not found in $PATH, out:`
> **解法**：把 `~/.docker/config.json` 里的 **`credsStore` 改成 `credStore`**；改完**必须开一个新终端**（并重新 `eval $(minikube docker-env)`）。

##### 9.2.6 Testing & 清理（p421）

```bash
minikube ip     # 192.168.64.5
# http://192.168.64.5:8080/product.html

# Listing 9-11  clean.sh
docker-compose down
docker rmi -f ecom/product-web
docker rmi -f ecom/product-server
```

`docker-compose down` 的输出（Listing 9-12）：
```
[+] Running 4/4
 ⠿ Container product-web         Removed 0.3s
 ⠿ Container product-server      Removed 0.3s
 ⠿ Container postgres-docker     Removed 0.2s
 ⠿ Network ch09-01_ecom-network  Removed 0.0s
```

服务端日志（Listing 9-13）：
```
product-web exited with code 143
product-web exited with code 0
product-server exited with code 143
product-server exited with code 0
postgres-docker  | LOG:  database system is shut down
postgres-docker exited with code 0
```

> [!info] 退出码 143 是什么
> `143 = 128 + 15`，即进程收到 **SIGTERM(15)** 后被终止——`docker-compose down` 先发 SIGTERM 优雅关停，随后才 exit 0。**这是正常关停的信号，不是错误。**

#### 9.3 Composing Microservice with MongoDB Containers（p424）

```yaml
# Listing 9-14  ch09\ch09-02\docker-compose.yml（web 段与 9-4 相同，此处只列差异）
version: "3"
services:
    db:
        image: mongo:3.6
        container_name: mongo
        ports:
            - "27017:27017"
        volumes:
            - "db-data:/data/db"
        networks:
            - ecom-network
    server:
        build: ./01-ProductServer
        image: ecom/product-server
        container_name: product-server
        ports:
            - "8081:8081"
        depends_on:
            - "db"
        networks:
            - ecom-network
        environment:
            - spring.data.mongodb.uri=mongodb://192.168.64.5:27017/test
    web:
        ...
volumes:
    db-data:
        driver: local
        driver_opts:
            o: bind
            type: none
            device: /home/docker/binil/mongodata
networks:
    ecom-network:
```

> [!note] bind mount 型命名卷的写法
> `driver: local` + `driver_opts: {o: bind, type: none, device: <宿主路径>}` —— 这就是把**宿主上的具体目录**挂成命名卷（区别于 Docker 自动生成的匿名/命名卷）。

```bash
# Listing 9-15 在 Minikube VM 里先建好数据目录
minikube ssh
$ mkdir -p /home/docker/binil/mongodata    # → /home/docker/binil/mongodata
```

> [!tip] 建目录的小技巧（作者原话）
> 若建目录有困难，可以**先跑一遍第 8 章的例子**（它会自动创建该目录），**不要重启 Minikube**，再构建本例。
> 再次强调：**Minikube 一停，这些目录就都没了。**

启动输出（Listing 9-16）：
```
[+] Building 324.8s (21/21) FINISHED
[+] Running 4/2
 ⠿ Network ch09-02_ecom-network  Created
 ⠿ Container mongo               Created
 ⠿ Container product-server      Created
 ⠿ Container product-web         Created
mongo           | MongoDB starting : pid=1 port=27017 dbpath=/data/db 64-bit host=872d52dbcb22
product-web     | Started EcomProductMicroserviceApplication in 9.386 seconds  (JVM running for 11.156)
product-server  | Started EcomProductMicroserviceApplication in 10.909 seconds (JVM running for 12.848)
```

#### 9.4 Composing Microservice with PostgreSQL and Kafka（p432）

图 9-3：Product Web ↔ Product Server **全部通过 Kafka 通信**。

> [!note] 拓扑分层
> Product Web / Product Server 容器 = **业务服务**；Mongo 容器 = **持久化状态的应用服务**；**Kafka 容器提供基础设施服务**，所以**不属于任何具体业务微服务**。

源码结构（Listing 9-20）：
```
ch09-03
├── 01-ProductServer/{pom.xml, src/...}
├── 02-ProductWeb/{pom.xml, src/...}
├── kafka-request-reply-util/{pom.xml, src/...}
├── README.txt
├── clean.sh
├── docker-compose.yml
├── makeandrun.sh
├── pom.xml
├── server.Dockerfile
└── web.Dockerfile
```

```yaml
# Listing 9-21  ch09\ch09-03\docker-compose.yml
version: "3"
services:
    zookeeper:
        image: bitnami/zookeeper:latest
        container_name: zookeeper
        ports:
            - '2181:2181'
        networks:
            - ecom-network
        environment:
            - ALLOW_ANONYMOUS_LOGIN=yes
    kafka:
        image: bitnami/kafka:latest
        container_name: kafka
        ports:
            - '9092:9092'
        networks:
            - ecom-network
        environment:
            - KAFKA_CFG_ZOOKEEPER_CONNECT=zookeeper:2181
            - ALLOW_PLAINTEXT_LISTENER=yes
        depends_on:
            - zookeeper
    db:
        image: "postgres:9.6-alpine"
        container_name: postgres-docker
        volumes:
            - product-data:/var/lib/postgresql/data
        ports:
            - 5432:5432
        environment:
            - POSTGRES_DB=productdb
            - POSTGRES_USER=postgres
            - POSTGRES_PASSWORD=postgre
        networks:
            - ecom-network
    server:
        build:
            context: .
            dockerfile: server.Dockerfile
        image: ecom/product-server
        container_name: product-server
        ports:
            - "8081:8081"
        depends_on:
            - "db"
        environment:
            - DB_SERVER=postgres-docker:5432
            - POSTGRES_DB=productdb
            - POSTGRES_USER=postgres
            - POSTGRES_PASSWORD=postgre
            - spring.kafka.bootstrap-servers=kafka:9092
        networks:
            - ecom-network
    web:
        build:
            context: .
            dockerfile: web.Dockerfile
        image: ecom/product-web
        container_name: product-web
        depends_on:
            - "server"
        ports:
            - "8080:8080"
        environment:
            - spring.kafka.bootstrap-servers=kafka:9092
        networks:
            - ecom-network
volumes:
    product-data:
networks:
    ecom-network:
```

**关键配置值（必记）**：

| 服务 | 关键项 | 值 |
|---|---|---|
| zookeeper | 镜像 / 端口 / 环境变量 | `bitnami/zookeeper:latest` / `2181:2181` / `ALLOW_ANONYMOUS_LOGIN=yes` |
| kafka | 镜像 / 端口 / 环境变量 | `bitnami/kafka:latest` / `9092:9092` / `KAFKA_CFG_ZOOKEEPER_CONNECT=zookeeper:2181`、`ALLOW_PLAINTEXT_LISTENER=yes` |
| server/web | Kafka 地址 | `spring.kafka.bootstrap-servers=kafka:9092` |

- **Dockerfile 的另一种引用方式**：`build: {context: ., dockerfile: server.Dockerfile}`（相对 docker-compose.yml 所在目录）。

```dockerfile
# Listing 9-22  ch09\ch09-03\server.Dockerfile —— 三阶段构建
FROM maven:3.6.1-jdk-8-slim AS prebuild
RUN mkdir -p /workspace
WORKDIR /workspace
COPY ./kafka-request-reply-util .
RUN mvn clean install
FROM maven:3.6.1-jdk-8-slim AS build
COPY --from=prebuild /root/.m2 /root/.m2
COPY ./01-ProductServer .
RUN mvn clean package
FROM openjdk:8-alpine
COPY --from=build ./target/*.jar app.jar
EXPOSE 8081
ENTRYPOINT ["java","-jar","app.jar"]
```

> [!note] 三阶段构建的逻辑（p438）
> 1. **prebuild 阶段**：构建 `kafka-request-reply-util` 库；
> 2. **build 阶段**：把 prebuild 阶段的 **`/root/.m2`（Maven 本地仓库）复制过来**，于是构建 Product Server 时能直接用上那个 `.jar` 依赖；
> 3. **最终阶段**：用 Product Server 的 `.jar` 构建运行镜像。
>
> 这个「**COPY --from=prebuild /root/.m2 /root/.m2**」技巧是**跨阶段复用本地 Maven 仓库**的关键。

启动输出（Listing 9-27）：
```
[+] Building 480.1s (24/25)
 ⠿ Network ch09-03_ecom-network  Created
 ⠿ Container zookeeper           Created
 ⠿ Container postgres-docker     Created
 ⠿ Container product-server      Created
 ⠿ Container kafka               Created
 ⠿ Container product-web         Created
Attaching to kafka, postgres-docker, product-server, product-web, zookeeper
zookeeper  | Welcome to the Bitnami zookeeper container
kafka      | INFO Session establishment complete on server zookeeper/172.19.0.3:2181,
             session id = 0x1000008b2470000, negotiated timeout = 18000
kafka      | INFO [ZooKeeper Client Kafka server] Connected.
product-web     | Started EcomProductWeb     MicroserviceApplication in 10.874 seconds (JVM running for 14.179)
product-server  | Started EcomProductServer  MicroserviceApplication in 17.581 seconds (JVM running for 21.825)
product-web     | ProductRestController.getAllProducts:77 - Start
```

清理（Listing 9-29/9-30/9-31）：
```bash
docker-compose down     # 6 个对象被移除：kafka/product-web/product-server/postgres-docker/zookeeper/network
docker rmi -f ecom/product-web
docker rmi -f ecom/product-server
# 服务端日志顺序：product-web 143→0，product-server 143→0，
#   kafka [KafkaServer id=1001] shut down completed → kafka 143→0，
#   postgres-docker LOG: database system is shut down → 0，zookeeper 143
```

#### 9.5 Composing Microservices with MongoDB and Kafka（p447）

图 9-4：与 9.4 的区别只是**把 PostgreSQL 换成 MongoDB**。docker-compose.yml 大部分同 Listing 9-21，仅 db 段变化（Listing 9-32）：

```yaml
    db:
        image: mongo:3.6
        container_name: mongo
        ports:
            - "27017:27017"
        networks:
            - ecom-network
```

> [!note] 作者原话
> 「In fact, the MongoDB configuration in Listing 9-32 has become simpler in this case.」——MongoDB 段**不再需要 volumes 挂载**（对比 9.3 的 `db-data` bind mount）。

Dockerfile 与 Listing 9-22 相同，**同样是三阶段构建**。启动输出（Listing 9-34）：
```
[+] Building 402.1s (24/25)
 => [ecom/product-server prebuild 5/5] RUN mvn clean install
 => [ecom/product-server build 2/4] COPY --from=prebuild /root/.m2 /root/
[+] Running 6/4
 ⠿ Network ch09-04_ecom-network  Created
 ⠿ Container mongo               Created
 ⠿ Container zookeeper           Created
 ⠿ Container kafka               Created
 ⠿ Container product-server      Created
 ⠿ Container product-web         Created
```

#### 9.6 Summary（p454）

- 第 7 章引入 Docker 容器，第 8 章讲如何用容器管理微服务应用；当微服务**超过一小把**时，需要 **Docker Compose / Kubernetes** 这类工具。
- 本章展示 Docker Compose 如何管理**业务微服务 + 应用服务 + 基础设施服务**的**依赖与生命周期**。
- 不必止步于 Docker，还可以上**完整的容器编排工具**（不限于 Kubernetes）——下一章。

---

### 第 10 章 Microservices with Kubernetes（p391 起，语料 PAGE 174）

> [!abstract] 本章主线
> 从「为什么要编排」讲到 Kubernetes 的**架构 → API 对象 → 流量路由（ClusterIP / NodePort / LoadBalancer / Ingress）→ 状态管理（StatefulSet / PVC / PV）**，最后落地一个完整例子：Product Web + Product Server + MongoDB 跑在 Minikube 上。

#### 10.1 The World of Kubernetes（p455）

> [!note] 拆分的双面性（本章开篇论点，值得背）
> - 把服务拆得越细 → **活动部件（moving parts）越多** → 降低「单个服务故障拖垮整个应用」的风险；
> - 但同时**部件之间的连接数也增加**，从而**扩大了易故障的爆炸半径（blast area）**。
> - **复杂度的增长速度超过新增元素的比例**（"keeps increasing more than proportional to the new elements"）。

| 形态 | 扩展方式 |
|---|---|
| **单体** | 组件/模块**紧耦合**，必须作为一个实体开发、部署、运维、管理（都跑在**单一进程**里）；通常需要**一台或几台强力服务器**；负载上来时**垂直扩展**（加硬件规格）或**水平扩展**（加进程副本） |
| **微服务** | 大部分扩展原则仍适用，但活动部件变多，**整体复杂度成倍上升** |

- 需要一套工具与生态来管理应用的**静态形态（.jar 与镜像）**和**动态形态（容器）**——这就是 Kubernetes。

**Kubernetes 是什么**：**容器编排器**。容器运行起来就像进程一样需要「家政服务」——启停容器化应用、滚动升级、维持服务水平、按负载扩缩容器、保障访问安全等，Kubernetes 就是干这些的。

> [!info] 建议复习原书图表：第 456 页 - 图 10-1（The Kubernetes ecosystem）
> 核心结论：**容器化模式下业务应用跑在容器运行时（本书用 Docker）之上**；当容器数量变多（可能来自同一镜像，也可能来自不同镜像），就需要 Kubernetes 这种**容器管理/编排工具**。

#### 10.2 Kubernetes Architecture（p457）

##### 10.2.1 The Control Plane（p458）

架构由多个 node 组成，分为 **master node（承载 Control Plane）** 与 **worker node（承载实际的容器应用）**。

**Control Plane 组件**：

| 组件 | 职责 |
|---|---|
| **Kubernetes API server** | 开发者与 Control Plane 其他组件都通过它**与 Control Plane 通信** |
| **The Scheduler** | 把作业/工作负载**调度到**集群的 worker node 上 |
| **The Control Manager** | 执行**集群级**功能，例如**复制实例**、**跟踪 worker node** 等 |
| **etcd** | **可靠的、分布式的、持久化的数据存储**，存放**集群配置** |

##### 10.2.2 The Node（p458）

**Worker node 组件**：

| 组件 | 职责 |
|---|---|
| **Container runtime** | 运行容器（Docker、rkt 等不同运行时） |
| **The Kubelet** | 与 Control Plane 的 API server 对话，**管理各自 node 上的容器** |
| **The kube-proxy** | 又称 **Kubernetes Service Proxy**，在应用组件之间**做网络流量的负载均衡** |

> [!tip] 生产建议
> 在本地/自建环境为生产搭建 K8s 集群时，**推荐以高可用（HA）模式部署**——即 **master / Control Plane 以 HA 模式安装**（图 10-2）。

#### 10.3 Kubernetes Deployment（p459）

##### 10.3.1 Containers（p460）

- Kubernetes 里**任何工作负载/应用都必须跑在容器内**（可以是 Docker 容器、rkt 容器，或由 Virtlet 管理的 VM）。
- 但 K8s 做容器管理时**还需要额外信息**：**重启策略（restart policy）**、**存活探针（liveness probe）** 等。K8s 把这些额外需求抽象成一个东西——**pod**。

##### 10.3.2 Pods（p460）

- **Pod 是 Kubernetes 中最小的可部署单元**。一个 pod 通常含一个容器，但**也可以跑多个容器（多个应用）**。Pod 是**一个或多个运行中容器的包装器**，K8s 通过 pod 来**控制、监控、操作**容器。
- pod 内的容器跑在**同一个「逻辑主机」**上——它们位于**同一 node**、使用**同一个 network namespace** 和**同一个 IPC namespace**，还可以使用**共享卷**（图 10-3）。

> [!note] 什么时候把多个容器放进同一个 pod
> 当应用需要**多个容器跑在同一主机**、且这些容器需要**高效通信以保证数据局部性（data locality）**时。
> 好处：提供**进程隔离**；**排障更容易**（不同进程的日志不会混在一起）。
> **反例**：虽然可以把 ProductWeb 和 ProductServer 这种多层应用塞进一个 pod，但**推荐做法是每层用独立 pod**——这样可以**独立扩缩各层**并**跨集群分布**。

##### 10.3.3 ReplicaSets（p461）

- 可以**命令式或声明式**地定义并创建 ReplicaSet。
- **ReplicaSet = 一组副本（pod）+ 它们的修订历史**。
- 职责：**持续监控运行中的 pod 列表**，确保**符合某规格的 pod 数量始终等于期望值**。
- 还定义：pod 内容器用**哪些容器镜像**、**多少个 pod 实例**跑在集群里等。

##### 10.3.4 Deployment（p461）

- **Deployment 是更高层的资源**，用于**声明式地部署与更新应用**。
- 创建 Deployment 时，底层会**创建一个或多个 ReplicaSet**。
- 用 Deployment 时，**实际的 pod 由 Deployment 的 ReplicaSet 创建和管理**，而不是由 Deployment 直接管理（图 10-4）。

> [!note] 记忆链
> **Container → Pod（最小部署单元）→ ReplicaSet（维持副本数 + 修订历史）→ Deployment（声明式部署/更新）**

#### 10.4 Accessing Kubernetes Services（p462）

##### 10.4.1 Accessing Kubernetes Deployments（p462）

> [!warning] 核心考点：为什么必须有 Service
> Pod 是**临时资源**。Deployment 会**随时创建和销毁 pod** 以匹配期望状态。**每个 pod 创建时都会拿到自己的 IP**。
> 所以：**某一时刻运行的一组 pod，和稍后运行同一应用的另一组 pod 可能完全不同**。pod 死了会新建一个**带新 IP** 的 pod，调用方怎么知道这个新地址？
> → Kubernetes 提供 **Service**：**把跑在一组 pod 上的应用抽象为一个网络服务**。

##### 10.4.2 Kubernetes Service（p463）

Pod 的三个「不太直观」的特性：

| 特性 | 说明 |
|---|---|
| **Pods are ephemeral（短暂）** | 像「**银行柜员**」——你不会每次都被同一个柜员服务。扩缩容时 pod 来来去去；崩溃时 pod 消失并可能被重建 |
| **Post create IP** | K8s **在 pod 被调度并启动之后**才给它分配 IP → **客户端无法预先知道 pod 的 IP** |
| **Dynamic IP list** | 扩容后**多个同类 pod** 提供同一服务，各有各的 IP；客户端**绑一个动态 IP 列表不现实**，应通过**单一地址**访问 |

**Service 的解法**：
- 给这些 pod 一个**稳定的 IP**。
- 更一般地：**Service = 定义「一组逻辑 pod」+「访问这些 pod 的策略」的抽象**。
- Service 创建时会**把自己的虚拟地址作为环境变量发布给每一个 pod**。
- Service 不仅能抽象对 pod 的访问，还能抽象**对数据库、外部主机、甚至其他 Service** 的访问。
- Service = **一个 IP + 端口的组合，在其生命周期内不变**。

> [!info] 建议复习原书图表：第 464 页 - 图 10-5（Kubernetes services）
> 核心结论：一个 Service **可以由单个 pod 支撑，也可以由同一 pod 的多个副本支撑**；外部客户端和前端 pod 都**只用「一个服务名」**就能访问后端任意 pod。**服务名取代了动态 pod IP，这就是服务发现在 Kubernetes 中的原生形态**（也是第 16 章「用 K8s Service 替掉 Eureka」的理论基础）。

#### 10.5 Traffic Routing to Kubernetes（p466）

| 方式 | 清单 | 特点 |
|---|---|---|
| **ClusterIP** | Listing 10-1 | **只能在集群内部访问**。集群内其他应用可访问，**无外部访问**。要从外部访问需借助 **Kubernetes proxy** |
| **NodePort** | Listing 10-2 | 每个集群 node **在 node 自身上开一个端口**，把该端口收到的流量**重定向到对应的 service**。最原始的把外部流量直接引入服务的方式 |
| **LoadBalancer** | Listing 10-3 | 通过**专用的负载均衡器**把服务暴露到 Internet，负载均衡器**从 K8s 运行的云基础设施中供给** |
| **Ingress** | Listing 10-4 | **可以通过单个 IP 暴露多个服务**，工作在 **HTTP 层（网络第 7 层）**，因此**成本效益高** |

```yaml
# Listing 10-1  ClusterIP
apiVersion: v1
kind: Service
metadata:
  name: product-web
spec:
  selector:
    app: product-web
  type: ClusterIP
  ports:
  - name: http
    port: 80
    targetPort: 80
    protocol: TCP
```

```yaml
# Listing 10-2  NodePort
apiVersion: v1
kind: Service
metadata:
  name: product-server-nodeport
spec:
  selector:
    app: product-server
  ports:
    - nodePort: 30002
      port: 8081
      targetPort: 8081
  type: NodePort
```

> [!warning] NodePort 端口范围（必背）
> **`nodePort` 只能使用 30000–32767**；若不指定，**随机分配**。（本例显式指定 30002。）

```yaml
# Listing 10-3  LoadBalancer
apiVersion: v1
kind: Service
metadata:
  name: product-web
spec:
  selector:
    app: product-web
  type: LoadBalancer
  ports:
    - port: 8765
      targetPort: 80
```

> [!warning] LoadBalancer 的缺点
> 使用 LB 时**没有路由或过滤**，你指定的**所有流量都会被转发到该 service**。
> 而且**你暴露的每个服务都会获得自己的 IP 地址**——**每个暴露的服务都要为一个负载均衡器付费**。

```yaml
# Listing 10-4  Ingress（两条规则）
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ingress-service
  annotations:
    kubernetes.io/ingress.class: nginx
spec:
  rules:
    - host: "adminer.acme.test"
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: adminer
                port:
                  number: 8080
    - host: "products.acme.test"
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: product-web
                port:
                  number: 8080
```

规则语义：**host = `products.acme.test`** 的请求 → 转发到 `product-web` 服务的 **8080** 端口；**host = `adminer.acme.test`** → `adminer` 的 8080。

> [!note] Kubernetes proxy 访问 ClusterIP 服务
> ```bash
> kubectl proxy --port=8080
> ```
> 它在 **localhost 与 Kubernetes API server 之间**创建一个代理服务器 / **应用级网关**：所有入站数据从一个端口进入，再转发到远端 Kubernetes API server 的端口。

#### 10.6 State Management（p472）

##### 10.6.1 Scale Out vs. State Management（p472）

- 理想架构是**弹性扩容**，但**状态管理**带来问题。
- 若组件要真正无状态，就要像「**银行柜员**」：每次不该由同一实例服务。**除了客户端设备与持久存储之外，所有中间组件都必须是无状态的**。
- 但**客户端层不可能没有状态**（否则无法做个性化，损害用户体验）；对非平凡应用，**总要有某种状态，通常放在数据库里**。

##### 10.6.2 StatefulSets（p473）

- **StatefulSet = 一组唯一、持久、且拥有稳定 pod 名称的 pod**（图 10-10）。
- 对比 **Deployment（非状态）**：每次部署/重启 pod 名都不同，如 `product-server-6fb88b6849-6mrf5`、`product-web-5dfc886d6d-zvm8p`；下次重启可能变成 `product-web-5dfc886d6d-4qw45`、`product-server-6fb88b6849-dwkcf`。
- 用 StatefulSet 则**即使重启，pod 名也不变**（如 **`mongo-cluster-0`**）。

##### 10.6.3 Persistent Volume Claim（p475）

- **PVC = pod 对存储需求的声明**，该需求会在 pod 生命周期的某个时刻被满足。
- PVC 承诺它最终会「**转化**」成一个**平台特定的存储卷**，且具备**已定义的特征**：**class、size、access mode**。
- **三种访问模式**：**ROX（ReadOnlyMany）**、**RWO（ReadWriteOnce）**、**RWX（ReadWriteMany）**。
- 价值：**把「某种具体存储实现」的绑定从 pod/deployment 中抽象出去**。应用只说「我需要默认 class、大小为 Y 的持久存储」；等到运行时「承诺被兑现」时，可以接 **EBS 设备、EFS 存储**等，而**核心 manifest 两种情况下完全一样**。

##### 10.6.4 Persistent Volume（p475）

- **PV = Kubernetes 集群中的一块存储**，由**服务器/存储/集群管理员供给**，或**通过 storage class 动态供给**。
- 它**和 node 一样是集群中的一种资源**。
- PV 是**你向 K8s 所求后拿回来的实际产品/选项**；**如果 K8s 手里没有你要的，它会尝试为你即时创建**。

#### 10.7 Kubernetes Clusters & Minikube（p476）

- **Kubernetes cluster = 一组运行容器化应用的 node**，允许容器跨**多台机器、多种环境（虚拟、物理、云、本地）**运行。**从零搭建 K8s 集群不是件小事**，且有多种选项与工具可选。
- **Minikube = 本地 Kubernetes**，目标是**让学习/开发 Kubernetes 变容易**：轻松搭建**单节点本地 K8s**；**加快开发机上的编码→测试→部署→调试循环**；让开发者能在 **Windows / Mac** 上开发和测试容器化应用。

#### 10.8 Microservices and MongoDB in Kubernetes（p476）

##### 10.8.1 源码结构（p478）

```
./ch10-01/
├── 01-ProductServer/{pom.xml, src/...}
├── 02-ProductWeb/{pom.xml, src/...}
├── Dockerfile
├── README.txt
├── clean.sh
├── makeandrun.sh
├── mongo-deployment.yml
├── mongo-service.yml
├── mongo-volume-claim.yml
├── mongo-volume.yml
├── pom.xml
├── product-server-deployment.yml
├── product-server-service.yml
├── product-web-deployment.yml
└── product-web-service.yml
```

> [!note] 为什么用一堆 .yml
> **创建 Kubernetes 资源 = 把 JSON/YAML manifest POST 到 Kubernetes 的 REST 端点**。这样做的好处是**这些资源定义可以被版本控制（version-control）**。
> **Sidecar 容器**举例：日志/数据变更监视器可以和主容器**放在同一个 pod** 里。

##### 10.8.2 Product Web 的 Deployment（p480）

```yaml
# Listing 10-6  ch10\ch10-01\product-web-deployment.yml
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: product-web
  labels:
    app: product-web
    group: frontend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: product-web
  template:
    metadata:
      labels:
        app: product-web
    spec:
      containers:
      - name: product-web
        image: ecom/product-web
        ports:
        - containerPort: 8080
        imagePullPolicy: Never
        env:
          - name: acme.PRODUCT_SERVICE_URL
            value: http://product-server:8081/products
```

| 字段 | 说明 |
|---|---|
| 首行 `---` | **分隔符，可选**；若想在**单个文件里定义多个结构**则**必需** |
| `metadata` | 名称、namespace、**labels** 等 |
| `spec` | pod 内容的**实际描述**：容器、**副本数**、镜像、卷等 |
| `containerPort: 8080` | **即使不分配端口，客户端仍能连到 pod**。应用若绑 `127.0.0.1` 会**阻断到 pod 的流量**；绑 `0.0.0.0` 则**所有网卡都可通**，即使端口没写在 spec 里。**显式声明端口**能让集群使用者一眼看出每个 pod 暴露哪些端口，并**可给端口命名** |
| `imagePullPolicy: Never` | 不拉取远程镜像，用本地（Minikube Docker Daemon 里）构建的镜像 |
| `env` | 注入 `acme.PRODUCT_SERVICE_URL=http://product-server:8081/products`——**直接用 Service 名访问后端** |

```yaml
# Listing 10-7  product-web-service.yml
apiVersion: v1
kind: Service
metadata:
  name: product-web
spec:
  selector:
    app: product-web
  ports:
    - protocol: TCP
      port: 8080
      targetPort: 8080
  type: LoadBalancer
```

> [!warning] 原文矛盾（显式标注）
> p482 对 Listing 10-7 的总结写的是「defining a service called product-web, which will **accept requests on port 80** and route each request to **port 8080**」，但清单里实际写的是 `port: 8080` / `targetPort: 8080`，**没有 80**。「port 80」更像是沿用了 Listing 10-1（ClusterIP 示例）的写法。**正文与清单不一致。**

##### 10.8.3 Product Server 的 Deployment 与 Service（p482）

```yaml
# Listing 10-8  product-server-deployment.yml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: product-server
  labels:
    app: product-server
    group: backend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: product-server
  template:
    metadata:
      labels:
        app: product-server
    spec:
      containers:
      - name: product-server
        image: ecom/product-server
        ports:
        - containerPort: 8081
        imagePullPolicy: Never
        env:
          - name: spring.data.mongodb.uri
            value: mongodb://mongo:27017/test
```

> [!warning] YAML 缩进疑点（原样保留，标注）
> Listing 10-8 中 `env` 下的 `value:` 与 `name:` **缩进相同**（都在同一层），按标准 YAML 这会被解析成 `env` 是一个 map 而非 list。本书照此排版，实际运行中建议写成 `- name: xxx` + 缩进的 `value: xxx`（如 Listing 10-6 那样）。**此处疑为排版笔误。**

```yaml
# Listing 10-9  product-server-service.yml（同一文件里两个 Service，用 --- 分隔）
apiVersion: v1
kind: Service
metadata:
  name: product-server
spec:
  selector:
     app: product-server
  ports:
    - protocol: TCP
      port: 8081
      targetPort: 8081
---
apiVersion: v1
kind: Service
metadata:
  name: product-server-nodeport
spec:
  selector:
    app: product-server
  ports:
    - nodePort: 30002
      port: 8081
      targetPort: 8081
  type: NodePort
```

> [!note] 为什么 Product Server 不用 LoadBalancer
> **它不需要被任何外部客户端访问**，所以省掉了 Listing 10-7 那种 `type: LoadBalancer`。**ClusterIP 其实就够了**，但这里**额外定义了一个 NodePort**，好处在「Test the Microservices」一节体现（见 10.8.6）。

##### 10.8.4 MongoDB 的 StatefulSet / PVC / PV / Service（p484）

```yaml
# Listing 10-10  mongo-deployment.yml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mongo-cluster
  labels:
    app: mongo
spec:
  replicas: 1
  serviceName: "mongo"
  selector:
    matchLabels:
      app: mongo
  template:
    metadata:
      labels:
        app: mongo
      annotations:
        sidecar.istio.io/inject: "false"
    spec:
      volumes:
        - name: data-db
          persistentVolumeClaim:
            claimName: mongo-data-db
      terminationGracePeriodSeconds: 10
      containers:
        - name: mongo
          image: mongo:4.2.24
          volumeMounts:
            - mountPath: /data/db
              name: data-db
              readOnly: false
          ports:
            - containerPort: 27017
```

要点：
- 用 **`mongo:4.2.24`** 镜像；pod 定义为 **StatefulSet**（因为要管理数据/状态）。
- `terminationGracePeriodSeconds: 10` —— 优雅终止宽限期。
- `sidecar.istio.io/inject: "false"` —— **禁止 Istio sidecar 注入**（为后续第 18 章的服务网格做准备）。
- PVC 名：**`mongo-data-db`**。

```yaml
# Listing 10-11  mongo-volume-claim.yml（PVC）
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mongo-data-db
spec:
  storageClassName: manual
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 3Gi
```

```yaml
# Listing 10-13  mongo-volume.yml（PV）
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mongo-data-db
  labels:
    type: local
spec:
  storageClassName: manual
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: "/home/docker/binil/mongodata"
```

> [!note] PVC 与 PV 的绑定机制（p487）
> 创建 PVC 后，**Kubernetes Control Plane 会寻找满足该 claim 要求的 PersistentVolume**：通过 **`storageClassName`（本例都是 `manual`）**匹配，然后**把 claim 绑定到该 volume**。
> 请求 3Gi，实际绑定到的 PV 是 **10Gi**（满足「至少」语义）。

```bash
# Listing 10-12
kubectl get pvc mongo-data-db
# NAME            STATUS   VOLUME          CAPACITY  ACCESS MODES  STORAGECLASS  AGE
# mongo-data-db   Bound    mongo-data-db   10Gi      RWO           manual        2m32s

# Listing 10-14
kubectl get pv mongo-data-db
# NAME          CAPACITY ACCESS MODES RECLAIM STATUS CLAIM          STORAGECLASS  AGE
# mongo-data-db 10Gi     RWO          Retain  Bound  mongo-data-db manual        44s
```

> [!note] PV 生命周期独立于 pod
> 即使 pod 消失（崩溃、OOM 被杀），**存储仍然在那里**，MongoDB pod 重建时可以继续使用。
> 因为 **RECLAIM policy = `Retain`**（见 Listing 10-14）。**删除 PVC 时，Kubernetes 会按 PV 的 RECLAIM 策略处理 PV。**

```yaml
# Listing 10-15  mongo-service.yml（ClusterIP + NodePort）
apiVersion: v1
kind: Service
metadata:
  name: mongo
spec:
  selector:
    app: mongo
  ports:
    - protocol: TCP
      port: 27017
      targetPort: 27017
---
apiVersion: v1
kind: Service
metadata:
  name: mongo-nodeport
spec:
  selector:
     app: mongo
  ports:
    - nodePort: 30001
      port: 27017
      targetPort: 27017
  type: NodePort
```

##### 10.8.5 Run Microservices in Kubernetes（p489）

```bash
# 前置
minikube start
eval $(minikube docker-env)
# 在 Minikube VM 里建 Mongo 数据目录（PV 的 hostPath）
minikube ssh
$ mkdir -p /home/docker/binil/mongodata   # → /home/docker/binil/mongodata
```

```bash
# Listing 10-18  makeandrun.sh
mvn -Dmaven.test.skip=true clean package
docker build --build-arg JAR_FILE=02-ProductWeb/target/*.jar   -t ecom/product-web .
docker build --build-arg JAR_FILE=01-ProductServer/target/*.jar -t ecom/product-server .
# docker network create ecom-network
# docker pull mongo:4.2.24
kubectl create -f mongo-volume.yml
kubectl create -f mongo-volume-claim.yml
kubectl create -f mongo-deployment.yml
kubectl create -f mongo-service.yml
kubectl create -f product-server-deployment.yml
kubectl create -f product-server-service.yml
kubectl create -f product-web-deployment.yml
kubectl create -f product-web-service.yml
minikube service product-web --url
sleep 3
kubectl get pods
kubectl get services
```

> [!note] **声明式 vs 命令式**（p492，必背）
> | 方式 | 命令 | 语义 |
> |---|---|---|
> | **声明式（Declarative）** | `kubectl apply -f <file>` | 你**指定期望的结果（outcome）**，而**不是**达成它所需的各个步骤。按文件名或 stdin 应用配置；资源名必须指定；接受 JSON/YAML |
> | **命令式（Imperative）** | `kubectl create -f <file>` | 你给出**一系列指令/步骤**去达到目标——**既说做什么，也说怎么做**。同样从文件或 stdin 创建资源，接受 JSON/YAML |

执行输出（Listing 10-19）：
```
persistentvolume/mongo-data-db created
persistentvolumeclaim/mongo-data-db created
statefulset.apps/mongo-cluster created
service/mongo created
service/mongo-nodeport created
deployment.apps/product-server created
service/product-server-nodeport created
deployment.apps/product-web created
service/product-web created
http://192.168.64.6:30503
```

```bash
# Listing 10-21
kubectl get pods
# NAME                                READY STATUS   RESTARTS AGE
# mongo-cluster-0                     1/1   Running  0        3m53s
# product-server-6fb88b6849-q2pfx     1/1   Running  0        3m52s
# product-web-5dfc886d6d-8cl7t        1/1   Running  0        3m52s

# Listing 10-22  kubectl exec 在容器里跑任意命令
kubectl exec product-web-5dfc886d6d-8cl7t env
# acme.PRODUCT_SERVICE_URL=http://product-server:8081/products

# Listing 10-23
kubectl get svc
# NAME              TYPE          CLUSTER-IP      PORT(S)
# kubernetes        ClusterIP     10.96.0.1       443/TCP
# mongo             ClusterIP     10.98.30.13     27017/TCP
# mongo-nodeport    NodePort      10.110.211.153  27017:30001/TCP
# product-server    ClusterIP     10.102.46.205   8081/TCP
# product-server-np NodePort      10.109.197.184  8081:30002/TCP
# product-web       LoadBalancer  10.98.43.63     8080:30503/TCP
```

> [!info] 缩写说明（作者原话）
> Listing 10-23 里 `product-server-nodeport` 被缩写为 `product-server-np`，**仅为排版方便**。

```bash
# Listing 10-24
kubectl describe svc product-web
# Name:                     product-web
# Namespace:                default
# Selector:                 app=product-web
# Type:                     LoadBalancer
# IP Family Policy:         SingleStack
# IP Families:              IPv4
# IP:                       10.98.43.63
# Port:                     <unset>  8080/TCP
# TargetPort:               8080/TCP
# NodePort:                 <unset>  30503/TCP
# Endpoints:                10.244.1.104:8080
# Session Affinity:         None
# External Traffic Policy:  Cluster
# Events:                   <none>

# Listing 10-25
kubectl get endpoints product-web
# NAME          ENDPOINTS          AGE
# product-web   10.244.1.104:8080  13m
```

> [!note] Service → Endpoints
> Service 使用 **Endpoints 资源**链接到 pod。**Endpoints = 暴露某服务的「IP:端口」逗号分隔列表**。它和其他 K8s 资源一样，可以用 `kubectl get endpoints` 查看。

```bash
# Listing 10-26/10-27  按 pod 名看日志
kubectl --tail 15 logs -f product-server-6fb88b6849-q2pfx
kubectl --tail 15 logs -f product-web-5dfc886d6d-8cl7t
# Product Server 日志：Deleting all existing data... / Creating initial data... / init:105 - End
```

PV 真的被写入了（Listing 10-20，`minikube ssh` 后 `ls /home/docker/binil/mongodata`）：
```
WiredTiger   WiredTiger.lock   WiredTiger.turtle   WiredTiger.wt   WiredTigerLAS.wt
_mdb_catalog.wt   collection-0-840414156336134639.wt  ...  journal  mongod.lock
sizeStorer.wt   storage.bson   diagnostic.data   index-*-840414156336134639.wt
```

##### 10.8.6 Testing the Microservice Pods（p499）

```bash
# Listing 10-28
minikube ip      # 192.168.64.5
# 浏览器 http://192.168.64.5:8080/product.html
```

**三种访问方式的实测对比（必背）**：

```bash
# ① NodePort / LoadBalancer 暴露的「Minikube IP:端口」→ 成功
curl http://192.168.64.6:30503/productsweb
# [{"productId":"646ef0a55a32df351bf88d09","name":"Kamsung ...

# ② 宿主上用 ClusterIP → 失败
curl http://10.98.43.63:30503/productsweb
# curl: (7) Failed to connect to 10.109.140.135 port 30012: Connection refused
curl http://10.98.43.63:8080/productsweb
# curl: (7) Failed to connect to 10.109.140.135 port 30012: Connection refused

# ③ 在 Minikube 主机（集群内）用 ClusterIP + service port → 成功
minikube ssh
$ curl http://10.98.43.63:30503/productsweb
# curl: (7) Failed to connect to ... port 30012 after 10 ms: Connection refused
$ curl http://10.98.43.63:8080/productsweb
# [{"productId":"646ef0a55a32df351bf88d09","name":"Kamsung ...

# ④ NodePort 从宿主访问 Product Server → 成功
curl http://192.168.64.6:30002/products
# [{"productId":"646ef0a55a32df351bf88d09","name":"Kamsung ...
```

> [!warning] 易错点总结（这组实验是本章最有价值的结论）
> - **ClusterIP 只在集群内可达**，从宿主机器访问会 `Connection refused`；**进入 Minikube 主机（集群内）访问就能通**。
> - 集群内访问 ClusterIP 服务时，**要用 Service 自己的 `port`（8080），而不是 NodePort（30503）**——用 NodePort 端口去访问 ClusterIP 会失败。
> - **NodePort（30002/30001）可以从宿主访问**：node 在自身开端口并把流量重定向到对应 service。

```bash
# Listing 10-33 删除 pod
kubectl delete po product-web-5dfc886d6d-8cl7t
# pod "product-web-5dfc886d6d-8cl7t" deleted
```

> [!note] 删除 pod 的语义
> 删除 pod = **指示 Kubernetes 终止该 pod 中的所有容器**。因为是 Deployment 管理的，ReplicaSet 会**重新拉起一个新的 pod**（名字与旧的不同）——这正是 10.3.3/10.4 所说的「pod 是短暂的、IP 会变」。

**Deployment vs StatefulSet 的重建差异（p503，必背实验）**：

```bash
# 删除 Deployment 管理的 pod → 重建，但**名字变了**
kubectl delete po product-web-5dfc886d6d-8cl7t
kubectl get pods
# product-web-5dfc886d6d-c2cps   1/1  Running  0  42s     ← 新名字

# 删除 StatefulSet 管理的 pod → 重建，且**名字不变**
kubectl delete po mongo-cluster-0
kubectl get pods
# mongo-cluster-0                 1/1  Running  0  3s      ← 同名
```

> [!note] 结论
> 两者都会被重建（因为 `replicas: 1`），区别在 **pod 名**：**Deployment 重建后名字变化；StatefulSet 重建后名字保持不变**。这就是 StatefulSet 提供「稳定身份」的含义。

**在容器里执行命令（p504）**：

```bash
kubectl exec -it product-web-5dfc886d6d-c2cps -- ps
# PID   USER     TIME  COMMAND
#    1 root      0:17 java -jar /ecom.jar
#  125 root      0:00 ps

kubectl exec -it product-web-5dfc886d6d-c2cps -- ls
# bin  dev  ecom.jar  etc  home  lib  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var

kubectl exec -it product-web-5dfc886d6d-c2cps -- sh     # 把宿主 shell 挂到容器 shell
/ # ps -e
/ # exit
```

```bash
# Listing 10-39  clean.sh
mvn -Dmaven.test.skip=true clean
kubectl delete -f product-web-service.yml
kubectl delete -f product-web-deployment.yml
kubectl delete -f product-server-service.yml
kubectl delete -f product-server-deployment.yml
kubectl delete -f mongo-service.yml
kubectl delete -f mongo-deployment.yml
kubectl delete -f mongo-volume-claim.yml
kubectl delete -f mongo-volume.yml
docker rmi -f ecom/product-web
docker rmi -f ecom/product-server
```

> [!note] `kubectl delete` 的能力
> 与 `kubectl create` 一样，**可以按文件名、stdin、资源名、或「资源 + label selector」删除**；接受 JSON/YAML。

清理输出：`service "product-web" deleted` → `deployment.apps "product-web" deleted` → … → `statefulset.apps "mongo-cluster" deleted` → `persistentvolumeclaim "mongo-data-db" deleted` → `persistentvolume "mongo-data-db" deleted`。

#### 10.9 Microservices and PostgreSQL in Kubernetes（p507）

##### 10.9.1 源码结构（p509）

```
./ch10-02/
├── 01-ProductServer/{pom.xml, src/...}
├── 02-ProductWeb/{pom.xml, src/...}
├── Dockerfile
├── README.txt
├── clean.sh
├── makeandrun.sh
├── pom.xml
├── postgres-config.yml        ← 新增：ConfigMap
├── postgres-deployment.yml
├── postgres-pvc.yml
├── postgres-svc.yml
├── product-server-deployment.yml
├── product-server-service.yml
├── product-web-deployment.yml
└── product-web-service.yml
32 directories, 43 files
```

##### 10.9.2 ConfigMap 与 envFrom（p510）

```yaml
# Listing 10-42  product-server-deployment.yml（节选）
      containers:
      - name: product-server
        ...
        envFrom:
          - configMapRef:
              name: postgres-config
        env:
          - name: DB_SERVER
            value: postgres
```

```yaml
# Listing 10-43  postgres-config.yml
apiVersion: v1
kind: ConfigMap
metadata:
  name: postgres-config
  labels:
    group: db
data:
  POSTGRES_DB: productdb
  POSTGRES_USER: postgres
  POSTGRES_PASSWORD: postgre
```

> [!note] `envFrom` vs `env`（p511）
> 当环境变量**不止几条**时，与其逐条创建，Kubernetes 提供 **`envFrom`** 属性**把 ConfigMap 的所有条目一次性暴露为环境变量**。
> **`env` 仍然照旧使用**——本例用它来单独指定 `DB_SERVER=postgres`（PostgreSQL 的地址）。

```yaml
# Listing 10-44  postgres-deployment.yml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
  labels:
    app: postgres
    group: db
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
        type: db
    spec:
      volumes:
        - name: postgres-storage
          persistentVolumeClaim:
            claimName: postgres-persistent-volume-claim
      containers:
        - name: postgres
          image: postgres:15.3-alpine3.18
          ports:
            - containerPort: 5432
          envFrom:
            - configMapRef:
                name: postgres-config
          volumeMounts:
            - name: postgres-storage
              mountPath: /var/lib/postgresql/data
```

> [!note] 同一个 ConfigMap 被两处引用（关键设计）
> **PostgreSQL pod 引用的是与 Product Server 相同的那个 ConfigMap**。这样，**Product Server 就能用 PostgreSQL 容器实例化时所用的同一套凭据去连接该数据库**。
> 挂载点：**`/var/lib/postgresql/data`**。

```yaml
# Listing 10-45  postgres-pvc.yml（注意：没有 storageClassName）
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-persistent-volume-claim
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 4Gi
```

```yaml
# Listing 10-46  postgres-svc.yml
apiVersion: v1
kind: Service
metadata:
  name: postgres
  labels:
    group: db
spec:
  type: ClusterIP
  selector:
    app: postgres
  ports:
    - port: 5432
      targetPort: 5432
```

> [!note] 为什么 PostgreSQL 只需 ClusterIP
> **只有 Product Server 微服务会从 Kubernetes VM 内部访问它**，所以 ClusterIP 就够了（不需要 NodePort/LoadBalancer）。

##### 10.9.3 Run & Test（p514）

```bash
# Listing 10-47  makeandrun.sh
mvn -Dmaven.test.skip=true clean package
docker build --build-arg JAR_FILE=02-ProductWeb/target/*.jar   -t ecom/product-web .
docker build --build-arg JAR_FILE=01-ProductServer/target/*.jar -t ecom/product-server .
kubectl create -f postgres-config.yml
kubectl create -f postgres-pvc.yml
kubectl create -f postgres-deployment.yml
kubectl create -f postgres-svc.yml
kubectl create -f product-server-deployment.yml
kubectl create -f product-server-service.yml
kubectl create -f product-web-deployment.yml
kubectl create -f product-web-service.yml
minikube service product-web --url
sleep 3
kubectl get pods
kubectl get services
```

输出：
```
configmap/postgres-config created
persistentvolumeclaim/postgres-persistent-volume-claim created
deployment.apps/postgres created
service/postgres created
deployment.apps/product-server created
service/product-server created
service/product-server-nodeport created
deployment.apps/product-web created
service/product-web created
http://192.168.64.6:30263
```

**动态供给（Dynamic Provisioning）——本例与 10.8 的关键差异（p517，必背）**：

```bash
# Listing 10-50
kubectl get persistentvolumeclaims
# NAME                               STATUS  VOLUME                                 CAPACITY  ACCESS MODES  STORAGECLASS  AGE
# postgres-persistent-volume-claim   Bound   pvc-2c90c05e-c233-44d4-8adb-5595da8edc3e  4Gi    RWO           standard      71s

# Listing 10-51
kubectl describe storageclass standard
# Name:                  standard
# IsDefaultClass:        Yes
# Provisioner:           k8s.io/minikube-hostpath
# Parameters:            <none>
# AllowVolumeExpansion:  <unset>
# MountOptions:          <none>
# ReclaimPolicy:         Delete
# VolumeBindingMode:     Immediate
# Events:                <none>

# Listing 10-52
kubectl get persistentvolumes
# NAME                                       CAPACITY  ACCESS MODES  RECLAIM POLICY  STATUS  CLAIM                                    STORAGECLASS  AGE
# pvc-2c90c05e-c233-44d4-8adb-5595da8edc3e  4Gi       RWO           Delete          Bound   default/postgres-persistent-volume-claim  standard      2m33s
```

> [!note] 存储类是被 AdmissionController 自动注入的（p518）
> **即使你没有设置 storage class，它也会被默认设置**。这是由**运行在 Kubernetes 集群中的 AdmissionController** 完成的——它**拦截你对 Kubernetes API server 的请求并修改传入的对象**。如果你**本来指定了 storage class，admission controller 就不会注入**。
> **这个 storage class 是启动 Minikube 时为你创建并 bootstrap 的**，可以用 `kubectl edit sc standard` 修改。
> 因为**有了一个带 provisioner 的默认 storage class**，你**不必显式创建 PersistentVolume**——provisioner 会根据 PVC 自动创建。**这就是为什么本例没有显式供给 PV，而上一个例子（MongoDB，用 `storageClassName: manual`）必须手写 PV。**

> [!warning] RWO 的含义
> **RWO（ReadWriteOnce）= 一次只能有一个 pod 使用该卷**。

##### 10.9.4 Resiliency of Kubernetes Pods / State Retention（p519）

```bash
# Listing 10-53
kubectl get pods
# postgres-89dbf9fd9-f5bmc       1/1 Running 0  37m
# product-server-85d84cf89-kxvfw 1/1 Running 0  37m
# product-web-69b5948fb9-brdnf   1/1 Running 0  37m

# Listing 10-54/10-55  删掉 PostgreSQL pod（它是 Deployment，不是 StatefulSet）
kubectl delete po postgres-89dbf9fd9-f5bmc
kubectl get pods
# postgres-89dbf9fd9-4r5wk       1/1 Running 0  9s     ← 重建，名字变了
```

> [!note] 关键结论：pod 重建后状态还在吗？
> **在。** 再访问 `http://192.168.64.6:30263/product.html`，**之前初始化插入的数据库行仍然保留**。
> 原因：pod 虽然没了，但 **PVC/PV 仍在，新 pod 重新绑定到同一个 PVC**（PV 的 `RECLAIM POLICY` 由 storage class 决定，本例 standard = `Delete`）。

```bash
# Listing 10-56  pod → PVC 的关联（用 jq 从 JSON 里抽）
kubectl get pods --all-namespaces -o=json | jq -c '.items[] | {name: .metadata.name, namespace: .metadata.namespace, claimName: .spec |  select( has ("volumes") ).volumes[] | select( has ("persistentVolumeClaim") ).persistentVolumeClaim.claimName }'
# {"name":"postgres-89dbf9fd9-4r5wk","namespace":"default","claimName":"postgres-persistent-volume-claim"}

# Listing 10-57  PVC → PV 的关联
kubectl get pvc --all-namespaces -o json | jq -j '.items[] | "\(.metadata.namespace), \(.metadata.name), \(.spec.volumeName)\n"'
# default, postgres-persistent-volume-claim, pvc-2c90c05e-c233-44d4-8adb-5595da8edc3e
```

**Kubernetes 官方文档关于 PVC/PV 绑定的原话（p522）**：
> A user creates, or in the case of dynamic provisioning, has already created, a PersistentVolumeClaim with a specific amount of storage requested and with certain access modes. A control loop in the master watches for new PVCs, finds a matching PV (if possible), and binds them together. If a PV was dynamically provisioned for a new PVC, the loop will always bind that PV to the PVC. Otherwise, the user will always get **at least** what they asked for, but the volume may be **in excess** of what was requested. Once bound, PersistentVolumeClaim binds are **exclusive**, regardless of how they were bound. A PVC to PV binding is a **one-to-one mapping**, using a **ClaimRef** which is a **bidirectional binding** between the PersistentVolume and the PersistentVolumeClaim.

> [!note] 记忆点
> ① master 里的 **control loop** 监听新 PVC 并找匹配 PV 绑定；② **用户至少会得到所请求的量，实际可能超出**；③ **PVC↔PV 是一对一、排他、双向（ClaimRef）**。

```bash
# Listing 10-58  clean.sh
mvn -Dmaven.test.skip=true clean
kubectl delete -f product-web-service.yml
kubectl delete -f product-web-deployment.yml
kubectl delete -f product-server-service.yml
kubectl delete -f product-server-deployment.yml
kubectl delete -f postgres-svc.yml
kubectl delete -f postgres-deployment.yml
kubectl delete -f postgres-pvc.yml
kubectl delete -f postgres-config.yml
docker rmi -f ecom/product-web
docker rmi -f ecom/product-server
```

#### 10.10 Summary（p523）

- 第 7–8 章容器入门，第 9 章用 Docker Compose 组合多个微服务与数据库容器；
- 本章：**从单体到微服务会增加活动部件 → 整体复杂度上升 → 这正是 Kubernetes 这类更好的容器管理工具的回报点**；
- 本章快速介绍了 [[Kubernetes]]，并把熟悉的微服务例子分别与 **SQL（PostgreSQL）** 和 **NoSQL（MongoDB）** 数据库在 Kubernetes 中跑通；
- 还没完：**消息代理如何集成进 Kubernetes 生态** → 第 11 章。

---

### 第 11 章 Message Oriented Microservices in Kubernetes（p453 起，语料 PAGE 243）

> [!abstract] 本章主线
> 第 10 章的 Kubernetes 基础 + 第 6/9 章的 Kafka 消息通信 = **在 K8s 上跑消息驱动的微服务**。
> 三个场景：① Kafka + PostgreSQL；② Kafka + MongoDB；③ 用 **Ingress** 访问协作中的微服务。
> 新特点：**consumer / provider 各 3 个副本**，并用**多个客户端并发压测**观察 Kafka 通道上的负载均衡。

#### 11.1 开篇论点（p525）

- **可扩展性（scalability）与弹性（resiliency）**是所有生产级应用都想要的两个特性；但**当你试图改善这两点时，也会让运行环境变得更混乱（chaotic）**——因为要管理**更多种类的服务**，且**每种服务的数量也更多**。
- 第 6 章：consumer 与 provider 用 Kafka 通信，provider 把实体存进数据库。第 9 章把它们容器化（Docker Compose）。**本章用 Kubernetes 部署**。

#### 11.2 Microservices Over Kafka with PostgreSQL in k8s（p526）

##### 11.2.1 Design the Microservices Orchestration Topology（p526）

- 拓扑是第 9 章图 9-3 的修改版（图 11-1）：两个微服务**通过异步通道通信**，**Apache Kafka 天生是异步的**。
- Product Web / Product Server 容器 = 业务服务；Mongo 容器 = 持久化状态的应用服务；**Kafka 容器提供基础设施服务，不作为任何具体业务微服务的一部分**。
- **新变化**：Product Web 与 Product Server **各有多个实例**，用来实验 **sticky（粘性）与 load-balanced（负载均衡）** 场景（与第 6 章一致）。
- 通信特点：浏览器向第一个（consumer）微服务发请求时用的是 **async HTTP**；**虽然是 async HTTP，但在客户端（浏览器）层面模拟出同步风格的用户体验**。

##### 11.2.2 源码结构（p528）

```
./ch11-01/
├── 01-ProductServer/{pom.xml, src/...}
├── 02-ProductWeb/{pingrun1.sh, pingrun2.sh, pingrun3.sh, pom.xml, src/...}
├── Dockerfile
├── README.txt
├── clean.sh
├── kafka-deployment.yml        ← 新增
├── kafka-request-reply-util/{pom.xml, src/...}
├── kafka-svc.yml               ← 新增
├── makeandrun.sh
├── pom.xml
├── postgres-config.yml
├── postgres-deployment.yml
├── postgres-pvc.yml
├── postgres-svc.yml
├── product-server-deployment.yml
├── product-server-service.yml
├── product-web-deployment.yml
└── product-web-service.yml
42 directories, 53 files
```

> [!note] 作者原话
> 「all the descriptors are familiar **except for kafka*.yml**」——除 Kafka 相关描述符外，其余都在第 9/10 章见过。

##### 11.2.3 Kafka / Zookeeper 描述符（p529）

```yaml
# Listing 11-2  kafka-deployment.yml 之 Zookeeper 部分
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: zookeeper-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      component: zookeeper
  template:
    metadata:
      labels:
        component: zookeeper
    spec:
      containers:
      - name: zookeeper
        image: digitalwonderland/zookeeper
        ports:
          - containerPort: 2181
```

```yaml
# Listing 11-3  kafka-deployment.yml 之 Kafka 部分
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: kafka-1-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      component: kafka-1
  template:
    metadata:
      labels:
        component: kafka-1
    spec:
      containers:
      - name: kafka-1
        image: pharosproduction/kafka_k8s:v1
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        ports:
          - containerPort: 9092
        env:
          - name: MY_POD_IP
            valueFrom:
              fieldRef:
                fieldPath: status.podIP
          - name: KAFKA_ADVERTISED_PORT
            value: "9092"
          - name: KAFKA_ZOOKEEPER_CONNECT
            value: zookeeper-ip-service:2181
          - name: KAFKA_ADVERTISED_HOST_NAME
            value: $(MY_POD_IP)
          - name: KAFKA_BROKER_ID
            value: "1"
```

> [!note] 必记技巧：`valueFrom.fieldRef`
> ```yaml
> - name: MY_POD_IP
>   valueFrom:
>     fieldRef:
>       fieldPath: status.podIP
> ```
> 把 **pod 自己的 IP**（`status.podIP`）注入为环境变量，再被 `KAFKA_ADVERTISED_HOST_NAME=$(MY_POD_IP)` 引用——这是 **Kafka 在 K8s 里向客户端广播自身地址**的标准做法。
> 资源配额：`requests` = 256Mi 内存 / 250m CPU；`limits` = **512Mi 内存 / 500m CPU**。

```yaml
# Listing 11-4  kafka-svct.yml（Zookeeper Service）
---
apiVersion: v1
kind: Service
metadata:
  name: zookeeper-ip-service
spec:
  type: ClusterIP
  selector:
    component: zookeeper
  ports:
  - name: zookeeper
    port: 2181
    targetPort: 2181
  type: NodePort
```

> [!warning] 原文问题（显式标注）
> Listing 11-4 的 `spec` 里**同时出现了两次 `type`**：先是 `type: ClusterIP`，末尾又是 `type: NodePort`。**同一字段重复定义，属笔误**。
> 按正文（p532）说法，本意是 **NodePort**——「The zookeeper-ip-service is also configured to have a NodePort. This will help you to interact with the message broker **from outside the Kubernetes cluster**」。
> 另：正文 Listing 11-4 标题写的文件名是 `kafka-svct.yml`，而 Listing 11-5 写的是 `kafka-svct.yml`（应为 `kafka-svc.yml`），**文件名拼写不一致**。

```yaml
# Listing 11-5  kafka-svct.yml（Kafka Service）
---
apiVersion: v1
kind: Service
metadata:
  name: kafka-1-ip-service
spec:
  type: ClusterIP
  selector:
    component: kafka-1
  ports:
  - name: kafka
    port: 9092
    targetPort: 9092
```

##### 11.2.4 微服务引用 Kafka（p533）

```yaml
# Listing 11-6  product-server-deployment.yml（节选）
spec:
  replicas: 3          # ← 三个副本
  ...
      containers:
      - name: product-server
        ...
        env:
          - name: DB_SERVER
            value: postgres
          - name: spring.kafka.bootstrap-servers
            value: kafka-1-ip-service:9092
```

```yaml
# Listing 11-7  product-web-deployment.yml（节选）
spec:
  replicas: 3          # ← 三个副本
  ...
        env:
          - name: spring.kafka.bootstrap-servers
            value: kafka-1-ip-service:9092
```

> [!note] 关键
> Product Web 与 Product Server **都通过同一个 Kafka Service（`kafka-1-ip-service:9092`）**收发消息，**各自 3 个副本**。

##### 11.2.5 Run（p534）

```bash
minikube start
eval $(minikube docker-env)
sh makeandrun.sh
```

启动结果（Listing 11-9）：
```
http://192.168.64.6:32535
NAME                                 READY STATUS  RESTART AGE
kafka-1-deployment-7bcc6dd87f-rxhkd  1/1   Running 0        8s
postgres-89dbf9fd9-g9jx8             1/1   Running 0        7s
product-server-5bb6569674-9dflb      1/1   Running 0        5s
product-server-5bb6569674-g2488      1/1   Running 0        5s
product-server-5bb6569674-nzlv2      1/1   Running 0        5s
product-web-787d9ddf75-9m5c6         1/1   Running 0        4s
product-web-787d9ddf75-g82vm         1/1   Running 0        4s
product-web-787d9ddf75-tn8lk         1/1   Running 0        4s
zookeeper-deployment-886ff5f87-qmnl6 1/1   Running 0        8s
NAME                 TYPE       CLUSTER-IP      PORT(S)
kafka-1-ip-service   ClusterIP  10.98.44.163    9092/TCP
kubernetes           ClusterIP  10.96.0.1       443/TCP
postgres             ClusterIP  10.97.76.252    5432/TCP
product-server       ClusterIP  10.106.100.232  8081/TCP
product-web          LoadBalan  10.110.112.90   8080:32535/TCP
zookeeper-ip-service NodePort   10.111.204.18   2181:30059/TCP
```

> [!warning] 必须先确认所有 pod 都是 `Running` 再开始测试。

##### 11.2.6 Testing（p537）

**第一步：把 6 个 pod 的日志窗口都打开**（3 个 Product Server + 3 个 Product Web）：
```bash
kubectl --tail 30 logs -f product-server-5bb6569674-9dflb
kubectl --tail 30 logs -f product-server-5bb6569674-g2488
kubectl --tail 30 logs -f product-server-5bb6569674-nzlv2
kubectl --tail 30 logs -f product-web-787d9ddf75-9m5c6
kubectl --tail 30 logs -f product-web-787d9ddf75-g82vm
kubectl --tail 30 logs -f product-web-787d9ddf75-tn8lk
```

Product Server pod 3 的日志特征（**Liquibase 变更集**，值得注意）：
```
Running Changeset: db/changelog/initial-schema_inventory.xml::product::Binildas
Running Changeset: db/changelog/initial-schema_inventory.xml::addAutoIncrement-product::Binildas
Running Changeset: db/changelog/initial-schema_inventory.xml::insert-product-01::Binildas
Running Changeset: db/changelog/initial-schema_inventory.xml::insert-product-02::Binildas
Liquibase: Update has been successful.
Started EcomProductServerMicroserviceApplication in 57.979 seconds (process running for 69.734)
```

**第二步：从宿主连 Kafka**（靠 zookeeper 的 NodePort）：
```bash
# Listing 11-16
minikube ip     # 192.168.64.6
# Listing 11-17  用标准 Kafka 发行包里的 kafka-topics.sh
cd /Users/binil/Applns/apache/kafka/kafka_2.13-2.5.0/bin
sh ./kafka-topics.sh --zookeeper 192.168.64.6:30059 --list
# （此时还没有业务 topic，输出为空）
```

> [!note] 为什么能连上
> IP 用 **Minikube IP**，端口用 **`zookeeper-ip-service` 的 NodePort（30059）**——这正是 11.2.3 里特意配 NodePort 的原因。

**第三步：浏览器访问 `http://192.168.64.5:8080/product.html` 触发业务后，再看 topic**：
```bash
# Listing 11-18
sh ./kafka-topics.sh --zookeeper 192.168.64.6:30059 --list
__consumer_offsets
product-req-reply-topic
product-req-topic
```

> [!note] 结论
> `product-req-topic` 与 `product-req-reply-topic` 是**测试微服务时按需（on the fly）创建的**，与第 4 章 Listing 4-9 的描述一致。

##### 11.2.7 Load Testing（p541）

```
./02-ProductWeb/
├── pingrun1.sh
├── pingrun2.sh
├── pingrun3.sh
├── pom.xml
└── src/...
```

- 用法：**先打开每个脚本把 URL 改成指向 Product Web 微服务**，然后**开三个终端并发执行**，发 cURL 请求。
- **三个脚本内容完全相同**，所以也可以在三个终端里执行同一个脚本。
- 目的：**观察负载如何通过 Kafka 消息通道从 Product Web 均匀分布到 Product Server**。

```bash
sh pingrun1.sh    # 终端 1
sh pingrun2.sh    # 终端 2
sh pingrun3.sh    # 终端 3
```

##### 11.2.8 清理（p543）

```bash
sh clean.sh
# service "product-web" deleted
# deployment.apps "product-web" deleted
# service "product-server" deleted
# service "product-server-nodeport" deleted
# deployment.apps "product-server" deleted
# service "postgres" deleted
# deployment.apps "postgres" deleted
# persistentvolumeclaim "postgres-persistent-volume-claim" deleted
# configmap "postgres-config" deleted
# service "zookeeper-ip-service" deleted
# service "kafka-1-ip-service" deleted
# deployment.apps "zookeeper-deployment" deleted
# deployment.apps "kafka-1-deployment" deleted
```

#### 11.3 Microservices Over Kafka with MongoDB in k8s（p544）

- 拓扑是第 9 章图 9-4 的修改版（图 11-2），**唯一区别是把 PostgreSQL 换成 MongoDB**。
- consumer / provider 各**多实例**，测试时用**多客户端**。

```
ch11-02/
├── 01-ProductServer/{pom.xml, src/...}
├── 02-ProductWeb/{pingrun1.sh, pingrun2.sh, pingrun3.sh, pom.xml, src/...}
├── Dockerfile
├── README.txt
├── clean.sh
├── kafka-deployment.yml
├── kafka-request-reply-util/{pom.xml, src/...}
├── kafka-svc.yml
├── makeandrun.sh
├── mongo-deployment.yml
├── mongo-service.yml
├── mongo-volume-claim.yml
├── mongo-volume.yml
├── pom.xml
├── product-server-deployment.yml
├── product-server-service.yml
├── product-web-deployment.yml
└── product-web-service.yml
```

启动结果（Listing 11-25）：
```
http://192.168.64.6:32627
NAME                                 READY STATUS  RESTART AGE
kafka-1-deployment-7bcc6dd87f-jrdjx  1/1   Running 0       9s
mongo-cluster-0                      1/1   Running 0       8s
product-server-5cc8967574-6p249      1/1   Running 0       6s
product-server-5cc8967574-7gnz9      1/1   Running 0       6s
product-server-5cc8967574-jr2lv      1/1   Running 0       6s
product-web-ff4f65986-9plf7          1/1   Running 0       5s
product-web-ff4f65986-qd9bs          1/1   Running 0       5s
product-web-ff4f65986-s8hm4          1/1   Running 0       5s
zookeeper-deployment-886ff5f87-nv5xn 1/1   Running 0       9s
NAME                 TYPE      CLUSTER-IP     PORT(S)
kafka-1-ip-service   ClusterIP 10.108.5.80    9092/TCP
kubernetes           ClusterIP 10.96.0.1      443/TCP
mongo                ClusterIP 10.103.88.174  27017/TCP
mongo-nodeport       NodePort  10.108.6.234   27017:30001/TCP
product-server       ClusterIP 10.103.49.104  8081/TCP
product-server-np    NodePort  10.109.23.86   8081:30002/TCP
product-web          LoadBalan 10.99.185.187  8080:32627/TCP
zookeeper-ip-service ClusterIP 10.107.235.56  2181/TCP
```

> [!warning] 与上一例的差异（值得对比）
> 本例 **`zookeeper-ip-service` 是 `ClusterIP`（2181/TCP）**，而 11.2 那一例是 **NodePort（2181:30059/TCP）**。因此**本例不能从宿主用 `kafka-topics.sh` 连 Zookeeper**。本书未解释为何两例配置不同。

测试：`http://192.168.64.6:32627/product.html`。压测脚本同 11.2.7。

**用 kubectl 连 MongoDB shell（p550）**：
```bash
kubectl exec -it mongo-cluster-0 -- sh
# mongo
# MongoDB shell version v4.2.24
# connecting to: mongodb://127.0.0.1:27017/?compressors=disabled&gssapiServiceName=mongodb
# ---
# >
```

```bash
# Listing 11-29  MongoDB shell 命令
> show dbs
admin   0.000GB
config  0.000GB
local   0.000GB
test    0.000GB
> db.getName()
test
> show collections
product
> db.product.find()
{ "_id" : ObjectId("64733f182a010c0eaeda6e30"), ...
{ "_id" : ObjectId("64733f182a010c0eaeda6e31"), ...
```

清理输出（Listing 11-30）：`service "product-web" deleted` → … → `statefulset.apps "mongo-cluster" deleted` → `persistentvolumeclaim "mongo-data-db" deleted` → `persistentvolume "mongo-data-db" deleted` → `service "zookeeper-ip-service" deleted` → `service "kafka-1-ip-service" deleted` → `deployment.apps "zookeeper-deployment" deleted` → `deployment.apps "kafka-1-deployment" deleted`。

#### 11.4 Ingress Routing of Microservices（p553）

> [!tip] 作者刻意做的简化
> 本章标题虽是「消息导向微服务」，但**最后一个例子故意去掉了微服务之间的消息桥接（messaging bridge）**，为的是让例子更轻，好再引入几个新组件（**Ingress + Adminer**），并把整体复杂度控制在可控范围内。

##### 11.4.1 Design Ingress Routing Topology（p554）

图 11-3：Product Web + Product Server 容器化，Product Server 连接容器中的 PostgreSQL；**Ingress 作为额外组件负责路由**，**Adminer UI 组件管理 PostgreSQL 数据库**。

##### 11.4.2 Environment Configurations：改 /etc/hosts（p554）

```bash
# Listing 11-31
minikube ip                 # 192.168.64.5
sudo nano /etc/hosts
192.168.64.5  adminer.acme.com
192.168.64.5  products.acme.com
# ^O 保存，^X 退出
sudo killall -HUP mDNSResponder      # 刷新 DNS 缓存
```

> [!note] DNS 机制小知识（p555）
> 每个联网网站都有唯一的数字地址（TCP/IP 地址）。**DNS 把这些数字地址翻译成人类更易识别和记忆的名字**（如 `www.acme.com`）。
> 第一次输入网址时，机器会 **ping 一个 DNS 服务器**（通常由 ISP 自动配置），解析出目标服务器的 TCP/IP 地址；**浏览器会建立一个隐藏的缓存文件**以便下次记住这些细节。
> 改完 hosts 后要 `sudo killall -HUP mDNSResponder` **刷新 DNS 缓存**，免得被 hosts 的改动搞混。

> [!warning] 域名不一致（显式标注）
> - 正文 p554 说的两个 URL 是 `http://products.acme.test` 与 `http://adminer.acme.test`；
> - Listing 11-33 的 Ingress 规则写的 host 也是 `adminer.acme.test` / `products.acme.test`；
> - **但 Listing 11-31 实际写进 /etc/hosts 的却是 `adminer.acme.com` 与 `products.acme.com`（`.com` 而非 `.test`）**；
> - 后面 p565 的测试 URL 又是 `http://products.acme.test/product.html` 和 `http://adminer.acme.test`。
> **同一例子里 `.test` 与 `.com` 混用，属原文不一致。**

##### 11.4.3 源码结构（p557）

```
./ch11-03/
├── 01-ProductServer/{make.sh, pom.xml, src/main}
├── 02-ProductWeb/{make.sh, pom.xml, src/main}
├── Dockerfile
├── README.txt
├── adminer-deployment.yaml     ← 新增
├── adminer-svc.yaml            ← 新增
├── clean.sh
├── ingress-controller.yaml     ← 新增
├── makeandrun.sh
├── pom.xml
├── postgres-config.yml
├── postgres-deployment.yml
├── postgres-pvc.yml
├── postgres-svc.yml
├── product-server-deployment.yml
├── product-server-service.yml
├── product-web-deployment.yml
└── product-web-service.yml
```

两个**展示/UI 服务**：
- `http://products.acme.test` —— 用户与 **Product Web 微服务**交互；
- `http://adminer.acme.test` —— 用户与 **PostgreSQL 数据库**交互。

##### 11.4.4 Ingress 与 Adminer 清单（p558）

```yaml
# Listing 11-33  ingress-controller.yml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ingress-service
  annotations:
    kubernetes.io/ingress.class: nginx
spec:
  rules:
    - host: "adminer.acme.test"
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: adminer
                port:
                  number: 8080
    - host: "products.acme.test"
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: product-web
                port:
                  number: 8080
```

- 结构：**`kind: Ingress`** → metadata（name + **`annotations`**）→ `spec.rules`。
- **`annotations` 用来配置 Ingress 的行为**（本例用最简单的一种，实际还有很多可能）。
- 规则语义：`adminer.acme.test` 的请求 → 名为 **`adminer`** 的 ClusterIP（8080）；`products.acme.test` → 名为 **`product-web`** 的 ClusterIP（8080）。

```yaml
# Listing 11-34  adminer-deployment.yml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: adminer
  labels:
    app: adminer
    group: db
spec:
  replicas: 1
  selector:
    matchLabels:
      app: adminer
  template:
    metadata:
      labels:
        app: adminer
        group: db
    spec:
      containers:
        - name: adminer
          image: adminer:4.8.1-standalone
          ports:
          - containerPort: 8080
          imagePullPolicy: IfNotPresent
          env:
            - name: ADMINER_DESIGN
              value: pepa-linha
            - name: ADMINER_DEFAULT_SERVER
              value: postgres
```

| Adminer 环境变量 | 值 | 含义 |
|---|---|---|
| `ADMINER_DESIGN` | `pepa-linha` | UI 皮肤 |
| `ADMINER_DEFAULT_SERVER` | `postgres` | **默认连接的数据库服务器**——正是 PostgreSQL 的 **Service 名** |

```yaml
# Listing 11-35  adminer-svc.yml
apiVersion: v1
kind: Service
metadata:
  name: adminer
  labels:
    group: db
spec:
  type: ClusterIP
  selector:
    app: adminer
  ports:
    - port: 8080
      targetPort: 8080
```

##### 11.4.5 Run & Describe Ingress（p561）

> [!warning] 前置条件
> 本例假设 **Minikube 已启动**，且**已经在 Minikube 中启用了 Ingress add-on**（见 Appendix E）。

```bash
sh makeandrun.sh
# configmap/postgres-config created
# persistentvolumeclaim/postgres-persistent-volume-claim created
# deployment.apps/postgres created
# service/postgres created
# deployment.apps/adminer created
# service/adminer created
# deployment.apps/product-server created
# service/product-server created
# deployment.apps/product-web created
# service/product-web created
# ingress.networking.k8s.io/ingress-service created
# http://192.168.64.6:31858
# NAME                              READY  STATUS   RESTART
# adminer-847f44cbd4-hg4gf          1/1    Running  0
# postgres-89dbf9fd9-vr8k2          0/1    Pending  0     ← 注意：此时还在 Pending
# product-server-5bf9db77dc-v9jl7   1/1    Running  0
# product-web-7496dc46f9-fqfkq      1/1    Running  0
# NAME            TYPE       CLUSTER-IP      PORT(S)          AGE
# adminer         ClusterIP  10.104.83.51    8080/TCP         4s
# kubernetes      ClusterIP  10.96.0.1       443/TCP          11d
# postgres        ClusterIP  10.104.112.235  5432/TCP         5s
# product-server  ClusterIP  10.104.42.20    8081/TCP         4s
# product-web     NodePort   10.106.179.41   8080:31858/TCP   4s
```

```bash
# Listing 11-37
kubectl describe ingress
# Name:             ingress-service
# Labels:           <none>
# Namespace:        default
# Address:          192.168.64.6
# Ingress Class:    <none>
# Default backend:  <default>
# Rules:
#   Host                Path  Backends
#   ----                ----  --------
#   adminer.acme.test
#                       /   adminer:8080 (10.244.1.234:8080)
#   products.acme.test
#                       /   product-web:8080 (10.244.1.233:8080)
# Annotations:          kubernetes.io/ingress.class: nginx
# Events:
#   Type    Reason  Age                    From                      Message
#   Normal  Sync    7m15s (x2 over 7m44s)  nginx-ingress-controller  Scheduled for sync
```

> [!note] 关键观察
> `kubectl describe ingress` 会把 **host → backend service:port → 实际 pod IP:port** 完整列出来。这是**验证 Ingress 路由是否配通的最快手段**。
> `Events` 里的 `nginx-ingress-controller Scheduled for sync` 表明 **nginx Ingress controller 已接管同步**。

测试：`http://products.acme.test/product.html`（图 11-6）与 `http://adminer.acme.test`（图 11-7/11-8，用 `postgres-config.yml` 里配的凭据登录，可看到 Product Server 初始化的表）。

清理（Listing 11-38）输出含 `ingress.networking.k8s.io "ingress-service" deleted`。

#### 11.5 Summary（p569）

- 上一章引入 Kubernetes 与 SQL/NoSQL 例子；本章扩展到 **Kafka in Kubernetes**。
- 验证了所有设计原语——**包括 consumer/provider 多实例之间的关联（correlation）**——在 Kubernetes 工具集中都能按预期工作。
- 最后学了 **Ingress**：**可以通过单个 IP 暴露多个服务**，是**向外部世界暴露多个服务的实用且经济的方式**。
- 下一步：当微服务**超过一打**时，还需要更多工具来进一步降低和管理复杂度 → 第 12 章。

---

### 第 12 章 Automating Kubernetes Deployment and Helm（p489 起，语料 PAGE 288）

> [!abstract] 本章主线
> 从单体走向微服务的收益（**选择性扩缩容、并行发布**等）会随着微服务变多而**越来越难管理**。Kubernetes 把多个微服务归到一个 deployment 里简化了过程，但**跨开发生命周期管理 K8s 应用**仍有自己的难题：**版本管理、环境变量配置、资源分配、更新、回滚**。
> **Helm 就是针对这些问题最合适的解决方案之一**，让部署**更一致（consistent）、可重复（repeatable）、可靠（reliable）**。
> 本章手法：**先把例子剥到最简**（只关注自动化），引入 Helm 后再把多微服务例子加回来，展示**微服务复杂度上升时 Helm 的价值**。

#### 12.1 本章覆盖的概念（p571）

- Reintroducing the Hello World Spring Boot microservices
- Automating Docker interactions
- Automating Kubernetes interactions
- Introducing Helm
- Using Helm to deploy a multi-microservice
- Using Helmfile to deploy a multi-microservice

#### 12.2 Introducing a Simple Java Microservice（p572）

##### 12.2.1 Designing Your Simple Microservices（p572）

图 12-1：**只有一个组件/Java 类——一个 REST controller**。

```
./ch12-01/
├── README.txt
├── clean.sh
├── make.sh
├── pom.xml
├── run.sh
└── src
    └── main
        ├── java
        │   └── com/acme/ecom/product/Application.java
        └── resources
            ├── application.yml
            └── log4j2-spring.xml
```

##### 12.2.2 Understanding the Source Code（p574）

```java
// Listing 12-2  ch12/ch12-01/src/main/java/com/acme/ecom/product/Application.java
@SpringBootApplication
@RestController
public class Application {
    private static final Logger LOGGER =
        LoggerFactory.getLogger(Application.class);
    private static volatile long times = 0L;

    @RequestMapping("/")
    public String home() {
        LOGGER.info("Start");
        ++times;
        LOGGER.debug("Inside hello.Application.home() : {}", times);
        LOGGER.info("Returning...");
        return "Hello Docker World : " + times;
    }
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
        LOGGER.info("Started...");
    }
}
```

##### 12.2.3 Build and Run / Testing（p575）

```bash
sh make.sh     # BUILD SUCCESS, Total time: 1.569 s
sh run.sh
# :: Spring Boot ::  (v3.2.0)
# Started Application ...
# Application.home:40 - Start
# Application.home:42 - Inside hello.Application.home() : 1
# Application.home:43 - Returning...

curl http://127.0.0.1:8080/
# Hello Docker World : 1
```

> [!note] 计数器的作用
> `times` 是 `static volatile long`，每次访问自增并回显。**它是后面验证「哪个容器实例在服务你」以及「负载均衡是否生效」的廉价手段。**

#### 12.3 Automating the Docker Build（p577）

> [!abstract] 目标
> 用 **dockerfile-maven-plugin（Spotify）** 把 Maven 与 Docker 集成，自动化 Docker 构建。

```xml
<!-- Listing 12-6  ch12/ch12-02/pom.xml -->
<project>
    ...
    <build>
        <plugins>
            ...
            <plugin>
                <groupId>com.spotify</groupId>
                <artifactId>dockerfile-maven-plugin</artifactId>
                <version>1.4.13</version>
                <configuration>
                    <repository>
                        ${docker.image.prefix}/${project.artifactId}
                    </repository>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

> [!note] Spotify Maven 插件的定位（p578）
> 它**替你运行 Docker 命令，就像你在命令终端里做的一样**（用你的 Dockerfile）。可以用它自动化 Docker build。
> 它有若干**镜像 tag 等配置选项**，但**把 Docker 知识集中在 Dockerfile 里**——这是很多人更喜欢的方式。

```bash
# Listing 12-7  起 Minikube（v1.30.1 on Darwin 13.3，hyperkit driver，Kubernetes v1.26.3 on Docker 20.10.23）
minikube start
# Enabled addons: ingress-dns, storage-provisioner, default-storageclass, ingress
eval $(minikube docker-env)

# Listing 12-8
sh make.sh
# [INFO] Successfully built 0c23b3413de1
# [INFO] Successfully tagged binildas/spring-boot-docker-k8s-helm:latest
# [INFO] Successfully built binildas/spring-boot-docker-k8s-helm:latest
# BUILD SUCCESS  Total time: 13.935 s

# Listing 12-9
docker images
# REPOSITORY                           TAG     IMAGE ID
# binildas/spring-boot-docker-k8s-helm latest  0c23b3413de1
```

**手工推送 Docker Hub 的完整流程（p581，值得照抄）**：

```bash
# ① 取 Docker Hub Token
HUB_TOKEN=$(curl -s -H "Content-Type: application/json" -X POST \
  -d '{"username": "binildas" , "password": "********" }' \
  https://hub.docker.com/v2/users/login/ | jq -r .token)
echo $HUB_TOKEN    # eyJ4NWMiOlsiTUlJQytUQ0NBc...

# ② 用 Token 从公共 Docker Hub 删除镜像 tag（HTTP 204 No Content 表示成功）
curl -i -X DELETE -H "Accept: application/json" -H "Authorization: JWT $HUB_TOKEN" \
  https://hub.docker.com/v2/repositories/binildas/spring-boot-docker-k8s-helm/tags/latest/
# HTTP/1.1 204 No Content

# ③ 登录
docker login      # WARNING! Your password will be stored unencrypted in /Users/binil/.docker/config.json.

# ④ 推送
docker push binildas/spring-boot-docker-k8s-helm:latest
# latest: digest: sha256:083ad89fa86e9852ba783eadb5f9c174e746ba1e0cc8404f24cc6d76fdcd9345 size: 1575

# ⑤ 删本地镜像，验证真的会从公共 Hub 拉取
docker rmi binildas/spring-boot-docker-k8s-helm

# ⑥ 运行
docker run -it -p 8080:8080 binildas/spring-boot-docker-k8s-helm:latest
# Unable to find image 'binildas/spring-boot-docker-k8s-helm:latest' locally
# latest: Pulling from binildas/spring-boot-docker-k8s-helm
# Digest: sha256:275170154dd952be90cffdff0b585d28975a47070d75f59e5f782862bb36a864
# Status: Downloaded newer image for binildas/spring-boot-docker-k8s-helm:latest
```

```bash
minikube ip       # 192.168.64.6
# http://192.168.64.6:8080/

# Listing 12-17
docker ps -a
# CONTAINER ID  IMAGE                                      COMMAND                CREATED          STATUS          PORTS                  NAMES
# f39c79e72b6f  binildas/spring-boot-docker-k8s-helm:latest "java -cp app:app/li..." 18 minutes ago  Up 18 minutes  0.0.0.0:8080->8080/tcp  sad_chandrasekhar
```

#### 12.4 Automating Docker Push（p586）

- 比上一例**多一步**：连 **Docker push** 也自动化。
- 用 Google 的 **jib-maven-plugin**（第 7 章第二个例子见过，这里为完整性再做一次，且配置更多）。

```xml
<!-- Listing 12-18  ch12/ch12-03/pom.xml -->
<project>
    ...
    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
            <plugin>
                <groupId>com.google.cloud.tools</groupId>
                <artifactId>jib-maven-plugin</artifactId>
                <version>3.3.2</version>
                <configuration>
                    <to>
                        <image>binildas/${project.artifactId}</image>
                    </to>
                    <container>
                        <creationTime>USE_CURRENT_TIMESTAMP</creationTime>
                        <ports>
                            <port>8080</port>
                        </ports>
                    </container>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

> [!note] 相比第 7 章新增的两处配置
> - `<container><creationTime>USE_CURRENT_TIMESTAMP</creationTime></container>` —— **用当前时间戳作为镜像创建时间**（对比第 7 章 Jib 默认把时间归零，导致 `docker images` 显示 "52 years ago"）。
> - `<container><ports><port>8080</port></ports></container>` —— 声明容器端口。

```bash
# Listing 12-19
sh make.sh        # → mvn clean compile jib:build
# [INFO] Using credentials from Docker config (/Users/binil/.docker/config.json) for ...
# [INFO] The base image requires auth. Trying again for eclipse-temurin:17-jre...
# [INFO] Container entrypoint set to [java, -cp, @/app/jib-classpath-file, com.acme.ecom.product.Application]
# [INFO] Built and pushed image as binildas/spring-boot-docker-k8s-helm
# [INFO] Executing tasks: [==============================] 100.0% complete
# BUILD SUCCESS  Total time: 27.088 s
```

> [!note] 两个值得注意的日志细节
> - 基础镜像变成了 **`eclipse-temurin:17-jre`**（第 7 章是 `eclipse-temurin:8-jre`），运行日志显示 **Java 17-ea**。
> - entrypoint 变成 `[java, -cp, @/app/jib-classpath-file, com.acme.ecom.product.Application]`——**用 `@...` 形式的 classpath 文件**（避免命令行过长），与第 7 章的显式 `-cp` 列表不同。

```bash
# Listing 12-20
docker run -it -p 8080:8080 binildas/spring-boot-docker-k8s-helm:latest
# Starting Application using Java 17-ea ...
# Started Application in 2.809 seconds ...
```

#### 12.5 Automating Kubernetes Deployment（p591）

> [!tip] 作者说明
> 前面第 10、11 章其实**已经在用 Kubernetes 部署自动化**了，所以这里**不重复解释每个细节**，只讲怎么构建与运行。自动化仍用 **Spotify Maven 插件**。

```
./ch12-04/
├── Dockerfile
├── README.txt
├── clean.sh
├── k8s
│   ├── deployment.yml
│   └── service.yml
├── make.sh
├── pom.xml
├── run.sh
└── src/main/...
```

```bash
# Listing 12-22
sh make.sh        # → mvn clean package dockerfile:build
```

```bash
# Listing 12-23  ch12/ch12-04/run.sh
eval $(minikube docker-env)
kubectl create -f ./k8s/deployment.yml
kubectl create -f ./k8s/service.yml
minikube service springboothelm --url
sleep 3
kubectl get pods
kubectl get services
```

```bash
# Listing 12-24
sh run.sh
# deployment.apps/springboothelm created
# service/springboothelm created
# http://192.168.64.6:30048
```

#### 12.6 Helm（p594）

##### 12.6.1 为什么需要 Helm（p594）

- 前面的例子里，Kubernetes 部署用的是 YAML 文件。**当微服务数量增加、部署环境数量增加时，你要面对大量 YAML 文件**。
- 作者所在组织卖航空旅客预订与航空货运预订的 SaaS 服务，需要一个**能达到 Level 4 SaaS 成熟度**的核心产品（**同一实例能在功能上适配多家航空公司/多个 tenant**），同时这些产品要部署到**多个环境**（Development、Testing、Staging 等）。
- **Helm 是一个趁手的工具：它维护「一份带版本信息的部署 YAML 文件」，用几条命令就能搭建和管理一个非常大的 Kubernetes 集群。**

##### 12.6.2 What Is Helm?（p595）

- **Helm 是 Kubernetes 的包管理器**。帮助在 K8s 集群中**安装、升级、卸载、回滚**工作负载。
- 类比：像 Linux 发行版里的 **yum / apt**；Helm 把部署当作**安装在 Kubernetes 平台上的应用**。
- Helm 要求你把 Kubernetes manifest 文件放在**特定的目录结构**里，这个目录结构被当作**一个包**。**Helm 包被称为 chart（图表）**。
- **Helm charts 可以嵌套**，从而用**单个层次化目录结构安装多个应用**。
- 为方便管理 chart 及同一 chart 的多个版本，这些目录**可以被归档并存放在仓库（repository）里**。

##### 12.6.3 Helm Nomenclature（p595）

| 概念 | 定义 |
|---|---|
| **Chart** | 包含 Kubernetes 部署所需的一切 + 若干 Helm 专属文件，按特定目录结构组织。包括定义应用部署状态的**所有 YAML 配置文件**（deployments、services、secrets、config maps） |
| **Config** | 一个或多个 YAML 文件，含有部署 Kubernetes 应用所需的**配置信息**。集群中的资源**基于这些值**被部署 |
| **Release** | **chart 的一个运行实例**。执行 `helm install` 时，它**拉取 config、与 chart 文件合并、部署所有 Kubernetes 资源**。**一个 chart 可以有多个 release** |

##### 12.6.4 Client-Server Helm Architecture（p596）

| 组件 | 说明 |
|---|---|
| **Tiller（服务端）** | 安装在 Kubernetes 集群中的服务器，**Helm 通过它管理 Kubernetes 应用**。Tiller 与 **Kubernetes API server** 交互，执行**发布操作**：install、upgrade、query、remove Kubernetes 资源。为快速开发，它**也可以本地运行**并配置为连接远程 K8s 集群 |
| **Client（CLI）** | 位于**用户本地工作站**。可以把 CLI 理解为**用来推送你需要的资源**；**Tiller 运行在集群内，管理（创建/更新/删除）Helm chart 的资源** |

> [!warning] Tiller 已被弃用（原书 Note，p597）
> 「Subsequent to Helm 2 (**Helm v2.16.7**), the Tiller server is **deprecated**. However, that does not affect the examples in this book.」
> **也就是说：这里的 client-server 架构描述是 Helm 2 时代的，Helm 3 已移除 Tiller（客户端直接与 K8s API server 通信）。复习时要区分。**

##### 12.6.5 How Helm Works（p597）

回顾第 11 章第一个例子：Product Server 定义了 **`replicas: 3`**。
**假设 staging 环境只需要 1 个实例** —— 传统做法是**改描述符里的 replica 值再部署**。
**更好的做法是用 Helm 把字段按环境参数化**：不写死 `replicas`，而是**从另一个文件取值**，这个文件叫 **`values.yaml`**。

> [!note] 一句话概括 Helm 的核心价值
> **把「可配置的字段值」从「实际的 YAML 描述符」中分离出来**（`values.yaml` + 模板）。

#### 12.7 Helm Package Microservice（p599）

##### 12.7.1 Code Organization（p599）

```
./ch12-05/
├── README.txt
├── clean.sh
├── make.sh
├── pom.xml
├── springboothelm
│   ├── Chart.yaml
│   ├── charts
│   ├── templates
│   │   ├── NOTES.txt
│   │   ├── _helpers.tpl
│   │   ├── deployment.yaml
│   │   ├── ingress.yaml
│   │   ├── service.yaml
│   │   ├── serviceaccount.yaml
│   │   └── tests
│   │       └── test-connection.yaml
│   └── values.yaml
└── src/main/...
```

> [!tip] 作者原话
> 「Don't panic; you don't need to hand-create all these files. Instead, you can **auto-generate** many of them.」

##### 12.7.2 Creating Your First Helm Chart（p600）

```bash
# 先删掉 springboothelm 目录，再从项目根目录创建
helm create springboothelm
# Creating springboothelm

tree ./springboothelm/
./springboothelm/
├── Chart.yaml
├── charts
├── templates
│   ├── NOTES.txt
│   ├── _helpers.tpl
│   ├── deployment.yaml
│   ├── hpa.yaml
│   ├── ingress.yaml
│   ├── service.yaml
│   ├── serviceaccount.yaml
│   └── tests
│       └── test-connection.yaml
└── values.yaml
3 directories, 10 files
```

> [!note] `helm create` 生成的文件清单
> `Chart.yaml`、`charts/`、`values.yaml`，以及 `templates/` 下的 **NOTES.txt、_helpers.tpl、deployment.yaml、hpa.yaml、ingress.yaml、service.yaml、serviceaccount.yaml、tests/test-connection.yaml**。
> （注意：Listing 12-26 里 ch12-05 已保存的版本**没有 hpa.yaml**，是作者手动删掉的。）

##### 12.7.3 Chart.yaml（p601）

```yaml
# Listing 12-28  ch12/ch12-05/springboothelm/Chart.yaml
apiVersion: v2
name: springboothelm
description: A Helm chart for Kubernetes
type: application
version: 0.1.0
appVersion: "1.16.0"
```

> [!note] 必背规则
> **`apiVersion`、`name`、`version` 三个字段是必填的（mandatory）**。
> 对 `apiVersion` **没有严格规则**。
> **每个 chart 都应该有自己的版本号，并应遵循 Semantic Versioning 2.0（语义化版本）**。
> `apiVersion: v2` 表示这是 **Helm 3** 的 chart。

##### 12.7.4 values.yaml（p602）

```yaml
# Listing 12-29  ch12/ch12-05/springboothelm/values.yaml
# Default values for springboothelm.
# This is a YAML-formatted file.
# Declare variables to be passed into your templates.
replicaCount: 1
image:
  repository: binildas/spring-boot-docker-k8s-helm
  pullPolicy: IfNotPresent
imagePullSecrets: []
nameOverride: ""
fullnameOverride: ""
...
```

> [!note] 实际只需改两行
> 文件很冗长，但**只需要更新两处**：
> - `repository: binildas/spring-boot-docker-k8s-helm`
> - `port: 8080`

##### 12.7.5 deployment.yaml（p603）

```yaml
# Listing 12-30  ch12/ch12-05/springboothelm/templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "springboothelm.fullname" . }}
  labels:
    {{- include "springboothelm.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      {{- include "springboothelm.selectorLabels" . | nindent 6 }}
...
```

**只需改一行：`containerPort: 8080`**（因为 Spring Boot 应用要跑在 8080）。
**`service.yaml` 无需改动**。

> [!note] Helm 模板语法速记
> - `{{ .Values.xxx }}` —— 取 `values.yaml` 里的值（如 `{{ .Values.replicaCount }}`）；
> - `{{ include "chartname.fullname" . }}` —— 引用 `_helpers.tpl` 里定义的命名模板；
> - `| nindent 4` —— 渲染结果前换行并缩进 4 格；`{{-` 表示吞掉左侧空白。
> 这就是 **Helm 用 Go template 把 YAML 参数化**的全部秘密。

##### 12.7.6 Confirming Helm Chart Accuracy（p603）

```bash
# Listing 12-31  渲染模板（在**项目根目录**执行，不是 chart 目录内）
helm template springboothelm
# 返回 service.yaml / deployment.yaml / test-connection.yaml 填上实际值后的结果

# Listing 12-32  静态检查
helm lint springboothelm
# ==> Linting springboothelm
# [INFO] Chart.yaml: icon is recommended
# 1 chart(s) linted, 0 chart(s) failed

# Listing 12-33  干跑安装
helm install springboothelm --debug --dry-run springboothelm
```

> [!tip] 三个 Helm 校验命令的定位
> | 命令 | 作用 |
> |---|---|
> | `helm template <chart>` | **把模板渲染成真实 YAML**，人工核对 |
> | `helm lint <chart>` | **提前发现潜在问题**（本例提示「建议加 icon」） |
> | `helm install <name> --debug --dry-run <chart>` | **干跑**，配置有问题会立刻提示 |

##### 12.7.7 Build and Install（p605）

```bash
# Listing 12-34
sh make.sh        # → mvn clean compile jib:build
# [INFO] Built and pushed image as binildas/spring-boot-docker-k8s-helm
# [INFO] Executing tasks: [===========================   ] 91.7% complete
# [INFO] > launching layer pushers
# BUILD SUCCESS  Total time: 13.205 s
```

```bash
# Listing 12-35
helm install myfirstspringboot springboothelm
# NAME: myfirstspringboot
# LAST DEPLOYED: Mon May 29 23:32:19 2023
# NAMESPACE: default
# STATUS: deployed
# REVISION: 1
# NOTES:
# 1. Get the application URL by running these commands:
#      NOTE: It may take a few minutes for the LoadBalancer IP to be available.
#            You can watch the status of by running 'kubectl get --namespace default svc -w myfirstspringboot-springboothelm'
#   export SERVICE_IP=$(kubectl get svc --namespace default myfirstspringboot-springboothelm --template "{{ range (index .status.loadBalancer.ingress 0) }}{{.}}{{ end }}")
#   echo http://$SERVICE_IP:8080
```

> [!note] `helm install` 的两个名字别搞混
> - **`myfirstspringboot`** = **release 名**（你不给的话，Helm 会自己生成一个）；
> - **`springboothelm`** = **chart 名**（你之前创建的那个）。

```bash
# Listing 12-36
helm list -a
# NAME              NAMESPACE  REVISION  UPDATED                                STATUS    CHART                  APP VERSION
# myfirstspringboot default    1         2023-05-29 23:32:19.571111 +0530 IST  deployed  springboothelm-0.1.0   latest

# Listing 12-37
kubectl get all
# pod/myfirstspringboot-springboothelm-5575ff4d84-pvgzv          1/1  Running  0  88s
# service/myfirstspringboot-springboothelm  LoadBalancer  10.103.65.93  <pending>  8080:31530/TCP  88s
# deployment.apps/myfirstspringboot-springboothelm  1/1  1  1  88s
# replicaset.apps/...-5575ff4d84  1  1  1  88s

# Listing 12-38  取访问 URL
minikube service myfirstspringboot-springboothelm --url
# http://192.168.64.6:31530
```

##### 12.7.8 Helm Release Upgrades（p609）

改动：`Chart.yaml` 里 **`version` 从 `0.1.0` → `0.1.1`**；`values.yaml` 里 **`replicaCount` 从 `1` → `2`**。

```bash
# Listing 12-39
helm upgrade myfirstspringboot .
# Error: Chart.yaml file is missing          ← 在**项目根目录**用 "." 会失败！
helm upgrade myfirstspringboot springboothelm
# Release "myfirstspringboot" has been upgraded. Happy Helming!
# NAME: myfirstspringboot
# LAST DEPLOYED: Mon May 29 23:39:52 2023
# NAMESPACE: default
# STATUS: deployed
# REVISION: 2
```

> [!warning] 易错点：`helm upgrade` 的 chart 参数
> `helm upgrade <release> .` 表示「当前目录就是一个 chart」——**只有在 chart 目录内（含 Chart.yaml）才成立**。
> 在项目根目录执行会报 **`Error: Chart.yaml file is missing`**。正确写法是 **`helm upgrade <release> <chart目录名>`**（如 `springboothelm`）。本书把这个错误原样展示出来了。

```bash
# Listing 12-40
helm list -a
# myfirstspringboot  default  2  2023-05-29 23:39:52.906387 +0530 IST  deployed  springboothelm-0.1.1  latest

# Listing 12-41
kubectl get all
# pod/...-pvgzv  1/1 Running 0  8m2s
# pod/...-zqhq4  1/1 Running 0  29s          ← 第二个副本
# deployment.apps/myfirstspringboot-springboothelm  2/2  2  2  8m2s
# replicaset.apps/...-5575ff4d84  2  2  2  8m2s
```

##### 12.7.9 Helm Release Rollback（p612）

```bash
# Listing 12-42
helm rollback myfirstspringboot 1
# Rollback was a success! Happy Helming!

# Listing 12-43
helm list -a
# myfirstspringboot  default  3  2023-05-29 23:42:25.252089 +0530 IST  deployed  springboothelm-0.1.0  latest
```

> [!note] 关键结论：回滚也会递增 REVISION
> 回滚到 revision 1 之后，`helm list` 显示的 **REVISION 是 3**（不是回到 1），CHART 版本回到 **`springboothelm-0.1.0`**。
> 即：**Helm 的 revision 是单调递增的发布序号，回滚本身也是一次新的发布**。

```bash
# Listing 12-44  pod 又回到 1 个
kubectl get all
# pod/...-pvgzv  1/1 Running 0  10m
# deployment.apps/myfirstspringboot-springboothelm  1/1  1  1  10m

# Listing 12-45/12-46/12-47 删除 release
helm delete myfirstspringboot
# release "myfirstspringboot" uninstalled
helm list -a        # 空
kubectl get all     # 只剩 service/kubernetes
```

#### 12.8 Helm-Packaging Multi-Microservices（p614）

> [!abstract] 动机（p617，必读）
> 回看 ch11-03：**仅仅两个业务服务就需要那么多 YAML 文件**。
> 可以做点合并（比如把 Product Server 的 deployment 和 service 定义合进一个 YAML），**但这仍然解决不了「重复」的问题**：
> **怎么避免为了替换两三个值就复制粘贴大段文件内容？**
> 理想做法是：**为两个业务对象（Product Server 与 Product Web）定义一个模板，然后把值注入到特定字段**。**Helm 正能帮上这个忙。**

##### 12.8.1 Designing Helm-Based Deployment Topology（p615）

沿用第 11 章图 11-3：Product Web + Product Server 容器化，Product Server 连容器中的 PostgreSQL；**Ingress 作为额外路由组件，Adminer UI 管理 PostgreSQL**（图 12-3）。

##### 12.8.2 Code Organization（p617）

```
./ch12-06/
├── 01-ProductServer/{Dockerfile, pom.xml, src/...}
├── 02-ProductWeb/{Dockerfile, pom.xml, src/...}
├── Dockerfile
├── README.txt
├── acme-postgres.yaml
├── acme-product-server.yaml
├── acme-product-web.yaml
├── adminer.yaml
├── app/                        ← 通用 chart（给 adminer / product-web / product-server 复用）
│   ├── Chart.yaml
│   ├── charts
│   ├── templates
│   │   ├── deployment.yaml
│   │   └── service.yaml
│   └── values.yaml
├── clean.sh
├── ingress/
│   ├── Chart.lock
│   ├── Chart.yaml
│   ├── charts
│   │   └── nginx-ingress-1.36.0.tgz
│   ├── templates
│   │   └── ingress.yaml
│   └── values.yaml
├── ingress.yaml
├── make.sh
├── pom.xml
├── postgres/
│   ├── Chart.yaml
│   ├── charts
│   ├── templates
│   │   ├── config.yaml
│   │   ├── deployment.yaml
│   │   ├── pcv.yaml
│   │   └── service.yaml
│   └── values.yaml
└── run.sh
```

> [!note] 对比 ch11-03 的变化
> **项目根目录顶层的 YAML 配置文件数量减少了**；子文件夹变多、里面文件变多，但作者保证「it's not going to be too bad」。

##### 12.8.3 Helm Chart for PostgreSQL（p619）

```bash
# Listing 12-50
helm create postgres
# Creating postgres
rm -r ./postgres/templates/*          # 删掉自动生成的全部模板
touch ./postgres/templates/deployment.yaml
touch ./postgres/templates/pcv.yaml
touch ./postgres/templates/service.yaml
touch ./postgres/templates/config.yaml
```

```yaml
# Listing 12-51  ch12/ch12-06/postgres/templates/deployment.yaml（节选）
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Values.postgres.name }}
  labels:
    app: {{ .Values.postgres.name }}
    group: {{ .Values.postgres.group }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Values.postgres.name }}
...
```

```yaml
# Listing 12-52  ch12/ch12-06/postgres/values.yaml
replicaCount: 1
postgres:
  name: postgres
  group: db
  container:
    image: postgres:9.6-alpine
    port: 5432
  service:
    type: ClusterIP
    port: 5432
  volume:
    name: postgres-storage
    kind: PersistentVolumeClaim
    mountPath: /var/lib/postgresql/data
    pvc:
      name: postgres-persistent-volume-claim
      accessMode: ReadWriteOnce
      storage: 4Gi
  config:
    name: postgres-config
    data:
      - key: key
        value: value
```

```yaml
# Listing 12-53  ch12/ch12-06/postgres/templates/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ .Values.postgres.name }}
  labels:
    group: {{ .Values.postgres.group }}
spec:
  type: {{ .Values.postgres.service.type }}
  selector:
    app: {{ .Values.postgres.name }}
  ports:
    - port: {{ .Values.postgres.service.port }}
      targetPort: {{ .Values.postgres.container.port }}
```

> [!note] 占位符到值的映射
> `{{ .Values.postgres.service.port }}` ← `values.yaml` 里 `postgres:` → `service:` → `port: 5432` 这个**叶子节点**。
> `pcv.yaml` 与 `config.yaml` 同理。

> [!warning] 原文笔误（显式标注）
> - Listing 12-52 的标题写的是 `postgre/values.yaml`（少了 `s`），正文中又出现了**两个都叫「Listing 12-51」的编号**（一个 deployment.yaml，一个 values.yaml）。**编号重复/文件名笔误。**
> - `templates/pcv.yaml` —— 应为 `pvc.yaml`（PVC 三个字母被写成 PCV），**目录清单与命令中都写成了 `pcv.yaml`**。

还需要**在项目根（chart 目录之外）**额外建一个 `acme-postgres.yaml`，放 acme 专属值。

```bash
# Listing 12-54  三重校验
helm template postgres
helm lint postgres
helm install postgres --debug --dry-run postgres
```

##### 12.8.4 Common Chart for Microservices and Adminer（p624）

> [!note] Helm 的另一个优势：**common chart（template chart）可被多个 release 复用**
> 本例用同一个 `app` chart 作为 **Product Web、Product Server、Adminer** 三个 release 的通用模板。

```bash
# Listing 12-55
helm create app
# Creating app
rm -r ./app/templates/*
touch ./app/templates/deployment.yaml
touch ./app/templates/service.yaml
touch ./adminer.yaml
touch ./acme-product-server.yaml
touch ./acme-product-web.yaml
```

##### 12.8.5 Helm Chart for Ingress（p625）

```bash
# Listing 12-56
helm create ingress
rm -r ./ingress/templates/*
helm dependency update ./ingress/
# Saving 1 charts
# Downloading nginx-ingress from repo https://charts.helm.sh/stable
# Deleting outdated charts
touch ./ingress/templates/ingress.yaml
touch ./ingress.yaml
```

```yaml
# Listing 12-57  ch12/ch12-06/ingress/Chart.yaml
apiVersion: v2
name: ingress
description: A Helm chart for Kubernetes
type: application
version: 1.1.0
appVersion: 1.17.0
keywords:
  - ingress
  - nginx
  - api-gateway
home: https://github.com/no-account/k8s-helm-helmfile/tree/master/helm
maintainers:
  - name: Binildas
    url: https://github.com/no-account
dependencies:
  - name: nginx-ingress
    version: 1.36.0
    repository: https://charts.helm.sh/stable
```

> [!note] `dependencies` 小节（p627）
> - 相比其他 chart，**新增了 `- dependencies:` 一节**。它**创建一个 default backend service，从而启用 Ingress controller 的各项特性**。
> - **这个声明只是定义了本 chart 依赖什么，安装时不会自动下载**。所以必须**显式执行 `helm dependency update ./ingress/`**，之后 `./ingress/charts/` 下会出现 **`nginx-ingress-1.36.0.tgz`**。

##### 12.8.6 Build and Run（p627）

```bash
# Listing 12-58  ch12/ch12-06/run.sh
mvn -Dmaven.test.skip=true clean package
eval $(minikube docker-env)
docker build --build-arg JAR_FILE=02-ProductWeb/target/*.jar   -t ecom/product-web .
docker build --build-arg JAR_FILE=01-ProductServer/target/*.jar -t ecom/product-server .
helm install -f acme-postgres.yaml       postgres        ./postgres
helm install -f adminer.yaml             adminer         ./app
helm install -f acme-product-server.yaml product-server  ./app
helm install -f acme-product-web.yaml    product-web     ./app
helm install -f ingress.yaml             ingress         ./ingress
minikube service product-web --url
sleep 3
helm list
kubectl get deployments
```

> [!note] `helm install -f <values文件> <release名> <chart目录>` 是本章最有价值的句式
> **同一份 `./app` chart，靠不同的 `-f` values 文件，产出 adminer / product-server / product-web 三个 release。** 这就是「消除重复」的落地方式。

执行结果：5 个 release 全部 `STATUS: deployed, REVISION: 1`，`http://192.168.64.6:32216`。

测试：`http://products.acme.test/product.html`、`http://adminer.acme.test`。

```bash
# Listing 12-60  clean.sh
eval $(minikube docker-env)
helm delete adminer
helm delete product-web
helm delete product-server
helm delete postgres
helm delete ingress-backend
helm delete ingress-controller
mvn -Dmaven.test.skip=true clean
docker rmi -f ecom/product-web
docker rmi -f ecom/product-server
```

> [!warning] 安装与删除的 release 名不一致（标注）
> run.sh 只 `helm install` 了一个叫 **`ingress`** 的 release，但 clean.sh 却删 **`ingress-backend`** 与 **`ingress-controller`** 两个。**两者不对应**，是原文的不一致（下一节 Helmfile 版本中确实存在这两个 release）。

#### 12.9 Helmfile Packaging Multi-Microservices（p631）

> [!abstract] 为什么还需要 Helmfile
> 上一例已经用通用 chart + 注入值消除了重复，但**要安装/更新集群里的一个 chart，仍需跑一条特定的命令式命令**——即**要改变集群状态，就得针对某个部署跑专门的命令**。
> **Helm 本身没有「用一条命令安装/更新/回滚整个集群的所有应用」的能力。**
> **Helmfile** 补上这一点：它允许你**在单个 YAML 文件中声明整个 Kubernetes 集群的定义，并把多个 Helm release 打包在一起**，还能**根据环境类型（develop / test / production）**来决定发布哪些应用。

##### 12.9.1 Code Organization（p632）

```
./ch12-07/
├── 01-ProductServer/{Dockerfile, pom.xml, src/...}
├── 02-ProductWeb/{Dockerfile, pom.xml, src/...}
├── Dockerfile
├── README.txt
├── charts/
│   ├── app/{Chart.yaml, charts, templates/{deployment.yaml,service.yaml}, values.yaml}
│   ├── ingress/{Chart.yaml, charts/nginx-ingress-1.36.0.tgz, templates/ingress.yaml, values.yaml}
│   └── postgres/{Chart.yaml, charts, templates/{config.yaml,deployment.yaml,pcv.yaml,service.yaml}, values.yaml}
├── clean.sh
├── helmfile.yaml
├── make.sh
├── pom.xml
├── run.sh
└── values/
    ├── acme-postgres.yaml
    ├── acme-product-server.yaml
    ├── acme-product-web.yaml
    ├── adminer.yaml
    └── ingress.yaml
```

重组步骤（p635）：把 ch12-06 的文件搬到 ch12-07 → 新建 `charts` 与 `values` 两个目录 → **把 `./app`、`./ingress`、`./postgres` 移进 `./charts`** → **把 `./acme*.yaml`、`./adminer.yaml`、`./ingress.yaml` 移进 `./values`** → 新建 `helmfile.yaml`。

| 组件 | 说明 |
|---|---|
| `helmfile.yaml` | Helmfile 的配置（初始为空） |
| `./charts` | **三个 Helm chart 模板**：`app`（供 adminer / product-web / product-server 用）、`postgres`、`ingress` |
| `./values` | 存放**每个将被发布的应用各自专属的 values** |

> [!note] 与 ch12-06 的关键差异
> ch12-06 里 `nginx-ingress` 是作为 `./ingress/Chart.yaml` 的 **dependency** 声明并显式安装的；
> 本例**把这部分从 `charts/ingress/Chart.yaml` 里删掉**，改为在 **`helmfile.yaml` 中把 nginx-ingress 当作一个独立的 Helm release**，与「Ingress controller 的路由配置」分开。
> **`./charts/ingress/Chart.lock` 可以删掉。**

##### 12.9.2 helmfile.yaml（p635）

```yaml
# Listing 12-64  ch12/ch12-07/helmfile.yaml
repositories:
  - name: stable
    url: https://charts.helm.sh/stable
releases:
  - name: postgres
    chart: ./charts/postgres
    values:
      - ./values/acme-postgres.yaml
  - name: adminer
    chart: ./charts/app
    values:
      - ./values/adminer.yaml
  - name: product-server
    chart: ./charts/app
    values:
      - ./values/acme-product-server.yaml
  - name: product-web
    chart: ./charts/app
    values:
      - ./values/acme-product-web.yaml
  - name: ingress-backend
    chart: stable/nginx-ingress
    version: 1.36.0
  - name: ingress-controller
    chart: ./charts/ingress
    values:
      - ./values/ingress.yaml
```

> [!note] 核心思路
> **把 Ingress controller 与 Ingress backend 拆开**：`./charts/ingress/Chart.yaml` 只定义 **Ingress controller**；**Ingress backend 被移到 `helmfile.yaml`**，直接从远端仓库（`stable/nginx-ingress` 1.36.0）发布。
> 在 `helmfile.yaml` 里你**先声明要从哪些 Helm 仓库下载 chart（`repositories`），再列出所有 release**。

##### 12.9.3 Build and Run（p636）

```bash
helmfile repos      # 只需做一次（脚本里已包含）
helmfile sync       # ← **一条命令安装所有 chart**
```

```bash
# Listing 12-65  ch12/ch12-07/run.sh
mvn -Dmaven.test.skip=true clean package
eval $(minikube docker-env)
docker build --build-arg JAR_FILE=02-ProductWeb/target/*.jar   -t ecom/product-web .
docker build --build-arg JAR_FILE=01-ProductServer/target/*.jar -t ecom/product-server .
helmfile repos
helmfile sync
minikube service product-web --url
sleep 3
helm list
kubectl get deployments
```

执行输出要点（Listing 12-66）：
```
Adding repo stable https://charts.helm.sh/stable
"stable" has been added to your repositories
Building dependency release=postgres, chart=charts/postgres
Building dependency release=adminer, chart=charts/app
Building dependency release=product-web, chart=charts/app
Building dependency release=ingress-controller, chart=charts/ingress
Building dependency release=product-server, chart=charts/app
Upgrading release=product-server, chart=charts/app
Upgrading release=product-web, chart=charts/app
Upgrading release=ingress-controller, chart=charts/ingress
Upgrading release=adminer, chart=charts/app
Upgrading release=ingress-backend, chart=stable/nginx-ingress
Upgrading release=postgres, chart=charts/postgres
Release "product-web" does not exist. Installing it now.
NAME: product-web
LAST DEPLOYED: Tue May 23 11:35:27 2023
NAMESPACE: default
STATUS: deployed
REVISION: 1
TEST SUITE: None
```

```bash
# Listing 12-67
helm list
# UPDATED RELEASES:
# NAME               CHART                  VERSION  DURATION
# product-web        ./charts/app           0.1.0        1s
# adminer            ./charts/app           0.1.0        1s
# product-server     ./charts/app           0.1.0        1s
# postgres           ./charts/postgres      0.1.0        1s
# ingress-controller ./charts/ingress       1.1.0        1s
# ingress-backend    stable/nginx-ingress   1.36.0       2s
```

测试同样用 `http://products.acme.test/product.html` 与 `http://adminer.acme.test`。

#### 12.10 Summary（p641）

- **Helm** 通过**名为 Helm chart 的打包格式**自动化应用分发，从而简化 Kubernetes 中的应用开发流程。
- **Helmfile** 让你**在单个 YAML 文件中声明整个 Kubernetes 集群的定义，并把多个 Helm release 打包在一起**。
- 二者都是**安装、管理和更新成百上千个配置**时的趁手工具——而这在微服务环境中是常态。
- 下一步：CI（持续集成）与 CD（持续部署）。

---

### 第 13 章 CI/CD for Microservice Containers（p559 起，语料 PAGE 359）

> [!abstract] 本章主线
> 微服务与部署环境变多 → YAML 文件爆炸（上章用 Helm 缓解）；
> 另一个问题：**微服务多到可以有「多少微服务就有多少团队」并行开发** → 代码变更必须**频繁地构建、测试、合并到共享仓库**。
> **单仓库**（分支多 → 构建周期里易冲突）或**多仓库**（每微服务一库 → 集成时易冲突）都有问题。**无论采用哪种仓库策略，都必须有一套流程把这些冲突降到最低，实现持续、无摩擦的发布**——这就是 CI/CD 的目的。

#### 13.1 本章覆盖的概念（p644）

- Introduction to CI and CD
- Example demonstrating a simple CI/CD pipeline

#### 13.2 CI and CD（p644）

> [!note] 起源
> 现代软件发布自动化的动机，以及若干标准 DevOps 实践（**自动化构建与测试、持续集成 CI、持续交付 CD**），**都起源于软件工程的敏捷世界**。

##### 13.2.1 DevOps（p644）

- **DevOps 是软件产业的一种方法论**。作为**一组实践与工具**，目的是**把软件开发（Dev）与 IT 运维（Ops）的工作整合与自动化**，从而**改进并缩短软件开发生命周期**。
- **微服务架构的目标**：**提高交付速度**，让**应用的一部分可以独立于其他部分发布**。微服务**体量更小**，因此**单个服务的架构可以通过持续重构而「涌现」出来**。
- **共享的、受版本控制的仓库与制品（artefacts）是 DevOps 实践的核心**；**Dev 与 Ops 的角色正在融合为单一的阶段流水线（pipeline of stages）**——每个阶段标识 Dev 与 Ops 过程中的离散步骤，**二者边界模糊**。

> [!info] 建议复习原书图表：第 645 页 - 图 13-1（CI and CD）
> 核心结论：CI 与 CD 是**一条流水线上相邻但不同**的阶段——CI 止于「构建+测试+合并」，持续交付止于「可随时发布」，持续部署则**自动发布到生产**。

##### 13.2.2 Continuous Integration (CI)（p645）

**CI 定义**：开发者**借助自动化，一天多次地**通过**共享仓库**集成代码。**新的代码变更被定期地构建、测试并合并到共享仓库**。

##### 13.2.3 Continuous Delivery (CD)（p646）

- 关于**自动把软件发布到测试或生产环境**。
- 通常意味着：**开发者对应用的变更被自动做缺陷测试并上传到某个仓库**（如 GitHub，或 Docker Hub 这样的容器 registry），**运维团队随后可以把它部署到线上生产环境**。

##### 13.2.4 Continuous Deployment (CD)（p646）

- 关于**在无人干预的情况下自动把软件发布到生产**。
- 它解决的是**运维团队被手工测试流程和「按按钮」压垮、从而拖慢应用交付**的问题。
- **持续部署建立在持续交付的收益之上，把流水线中的下一阶段也自动化了**（见图 13-1）。

> [!warning] 易错点：Delivery vs Deployment
> | 术语 | 止步于 | 是否自动上生产 |
> |---|---|---|
> | **Continuous Delivery（持续交付）** | 变更自动测试并上传到仓库 | **否**——由运维团队决定何时部署到生产 |
> | **Continuous Deployment（持续部署）** | 自动发布到生产 | **是**——无需人工干预 |

#### 13.3 Google Skaffold（p646）

- **Skaffold 是一个开源的命令行工具**，通过编排 **Continuous Development、Continuous Integration (CI)、Continuous Delivery (CD)** 来提升开发者生产力。
- 它**处理构建、推送、部署应用的整个工作流**，还能**轻松配置本地开发工作区**。
- 因为**极易搭建**，本章用 Skaffold 来展示微服务例子中的若干 CI/CD 侧面。

##### 13.3.1 Skaffold Workflow（p647）

执行 **`skaffold dev`** 时的典型工作流（9 步，必背）：

1. **收集并监视（watches）你的源代码变化**；
2. 若用户标记了某些文件**可同步**，则**把文件直接同步到 pod**；
3. **从源码构建制品（artifacts）**；
4. 用 **container-structure-tests** 或**自定义脚本测试**构建好的制品；
5. **给制品打 tag**；
6. **推送制品**；
7. **部署制品**；
8. **监控已部署的制品**；
9. **退出时（Ctrl+C）清理已部署的制品**。

> [!note] Skaffold 的灵活性（p648）
> - **本地开发**：可配置为**用本地 Docker daemon 构建制品**，然后**用 kubectl 部署到 Minikube**（本例即如此）；
> - **生产**：**切到生产 profile**，用不同 profile 构建，**再用 Helm 部署**。

#### 13.4 CI and CD Example for Microservices（p648）

```bash
# Mac 上安装 Skaffold
brew skaffold
```

> [!warning] 原文命令存疑（标注）
> 书中写的安装命令是 **`brew skaffold`**。Homebrew 的常规用法应是 `brew install skaffold`。**疑为笔误，原样保留。**

##### 13.4.1 Code Organization（p648）

```
./ch13-01/
├── README.txt
├── build.sh
├── clean.sh
├── k8s
│   ├── deployment.yml
│   └── service.yml
├── make.sh
├── pom.xml
├── run.sh
├── skaffold.yaml
└── src
    └── main
        ├── java/com/acme/ecom/product/Application.java
        └── resources
            ├── application.yml
            └── log4j2-spring.xml
9 directories, 12 files
```

> [!note] 关键简化
> 因为使用 **Google jib-maven-plugin** 自动化 Docker 镜像创建，所以：
> **本地机器不需要运行 Docker daemon，Spring Boot 应用也不需要 Dockerfile。**

##### 13.4.2 Understanding the Source Code（p649）

```xml
<!-- Listing 13-2  ch13/ch13-01/pom.xml -->
<project>
    ...
    <build>
        <plugins>
            <plugin>
                <groupId>com.google.cloud.tools</groupId>
                <artifactId>jib-maven-plugin</artifactId>
                <version>3.3.2</version>
                <configuration>
                    <to>
                        <image>binildas/${project.artifactId}</image>
                    </to>
                    <container>
                        <creationTime>USE_CURRENT_TIMESTAMP</creationTime>
                        <ports>
                            <port>8080</port>
                        </ports>
                    </container>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

> [!note] 与第 12 章 ch12-03 的 jib 配置**完全一致**（`3.3.2` / `USE_CURRENT_TIMESTAMP` / `port 8080`）。作者说「You are mainly configuring the container port in Listing 13-2」。

`Application.java` 与第 12 章第三个例子相同（`@SpringBootApplication` + `@RestController`），但**为了验证「改代码 → 自动重新部署」，新增了一个 `appVersion` 静态变量**：

```java
// ch13/ch13-01/src/main/java/com/acme/ecom/product/Application.java
@SpringBootApplication
@RestController
public class Application {

    private static final Logger LOG = LoggerFactory.getLogger(Application.class);
    private static volatile long times = 0L;
    private static String appVersion = "1";   // ← 触发 redeploy 的开关

    @GetMapping("/")
    public String home() {
        LOG.info("Start");
        String ret = "Hello Docker World : Counted " + ++times + " times by App Version: " + appVersion;
        LOG.debug("Inside hello.Application.home() : " + ret);
        LOG.info("Returning...");
        return ret;
    }

    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

##### 13.4.3 Understanding the Kubernetes Manifests（p650）

`k8s/deployment.yml` 与 `k8s/service.yml` **与第 12 章 ch12-03 完全一致**（label `app: springboothelm`、`imagePullPolicy: IfNotPresent`、containerPort `8080`；Service 为 `NodePort`、`port: 8080`、`targetPort: 8080`）。

> [!note] 复用理由
> 第 12 章已经把「Docker 构建 → push → K8s 部署」手工跑通；第 13 章只是**把这条链交给 Skaffold 自动编排**，所以清单不需要改。

##### 13.4.4 Understanding the Skaffold Manifest（p650）

```yaml
# Listing 13-4  ch13/ch13-01/skaffold.yaml
apiVersion: skaffold/v1beta4
kind: Config
metadata:
  name: spring-boot-docker-k8s-helm
build:
  local:
    push: false
  artifacts:
  - image: binildas/spring-boot-docker-k8s-helm
    jibMaven: {}
deploy:
  kubectl:
    manifests:
    - k8s/*.yml
```

| 配置 | 含义 / 为什么要这么配 |
|---|---|
| `apiVersion: skaffold/v1beta4` | Skaffold 的 API 版本（**老版本，注意新版已演进到 `skaffold/v4beta*`**） |
| `build.local.push: false` | **构建完不推送到远端 registry**——强制走 `jibDockerBuild`，把镜像打到本地（Minikube 的）Docker daemon |
| `artifacts[0].image` | 目标镜像名 `binildas/spring-boot-docker-k8s-helm` |
| `jibMaven: {}` | **用 jib 的 Maven 插件构建**——这是「本机无需 Docker daemon、无需 Dockerfile」的关键 |
| `deploy.kubectl.manifests: k8s/*.yml` | 用 kubectl 部署 `k8s` 目录下的所有 yml |
| （属性省略时的默认） | **`manifests` 不写则默认目录名就是 `k8s`** |

##### 13.4.5 Build and Run the Microservice（p653）

```bash
# Listing 13-5
(base) binildass-MacBook-Pro:ch13-01 binil$ pwd
/Users/binil/binil/code/mac/mybooks/docker-04/Code/ch13/ch13-01
(base) binildass-MacBook-Pro:ch13-01 binil$ sh build.sh
...
[INFO] Built and pushed image as binildas/spring-boot-docker-k8s-helm
[INFO] Executing tasks:
[INFO] [============================  ] 91.7% complete
[INFO] > launching layer pushers
[INFO] BUILD SUCCESS
[INFO] Total time:  33.855 s
[INFO] Finished at: 2023-05-23T15:43:14+05:30
```

> [!note] 这一步用 `mvn clean compile jib:build`，**会把镜像推到 Docker Hub**；而后面 `skaffold dev` 因为 `push: false` 走的是本地 daemon。两者是**两条不同的路径**，不要混淆。

##### 13.4.6 Running the Microservice Using Skaffold（p654）

```bash
# Listing 13-6
(base) binildass-MacBook-Pro:ch13-01 binil$ eval $(minikube docker-env)
(base) binildass-MacBook-Pro:ch13-01 binil$ skaffold dev --trigger notify -v debug
DEBU[0000] skaffold API not starting as it's not requested  subtask=-1 task=DevLoop
...
[INFO] Built image to Docker daemon as binildas/spring-boot-docker-k8s-helm
[INFO] BUILD SUCCESS
...
Press Ctrl+C to exit
DEBU[0017] Change detected<nil>      subtask=-1 task=DevLoop
Watching for changes...
```

> [!tip] 两个易漏细节
> 1. **`eval $(minikube docker-env)` 必须先执行**——把本地 docker 客户端指向 Minikube 内的 daemon，否则 `push: false` 构建出的镜像 K8s 找不到。
> 2. **`--trigger notify`**：用文件系统通知（而不是轮询）触发重建；`-v debug` 打开调试日志。
> 3. `skaffold dev` 会**构建 → 部署 → 持续 watch 源码**，任何变更都会重走一遍。

启动后终端直接看到 Spring Boot banner（日志前缀 `[springboothelm]`）：

```
[springboothelm]   .   ____          _            __ _ _
[springboothelm]  /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
[springboothelm] ( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
[springboothelm]  \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
[springboothelm]   '  |____| .__|_| |_|_| |_\__, | / / / /
[springboothelm]  =========|_|==============|___/=/_/_/_/
[springboothelm]  :: Spring Boot ::                (v3.2.0)
...
[springboothelm] Started Application ...
```

##### 13.4.7 Testing the Microservices（p655）

```bash
# Listing 13-7  找出 Service URL
(base) binildass-MacBook-Pro:~ binil$ minikube service springboothelm --url
http://192.168.64.6:31831

# Listing 13-8  cURL 测试
(base) binildass-MacBook-Pro:~ binil$ curl http://192.168.64.6:31831
Hello Docker World : Counted 1 times by App Version: 1
```

对应服务端日志（`Listing 13-9`）：

```
[springboothelm] 2023-06-01 12:59:50 INFO  Application.home:41 - Start
[springboothelm] 2023-06-01 12:59:50 DEBUG Application.home:43 - Inside hello.Application.home() : Counted 1 times by App Version: 1
[springboothelm] 2023-06-01 12:59:50 INFO  Application.home:44 - Returning...
```

##### 13.4.8 改一行代码 → 自动重建 + 重新部署（p657）

```java
private static String appVersion = "2";   // Listing 13-10 的唯一改动
```

> [!tip] 核心现象
> **任何细微改动都会被 Skaffold 捕获**，自动触发：**重建 Docker 镜像 → 创建新 pod → 重新部署应用**。

```bash
# Listing 13-11
(base) binildass-MacBook-Pro:~ binil$ curl http://192.168.64.6:31831
Hello Docker World : Counted 1 times by App Version: 2
```

```
# Listing 13-12  重新部署后的日志
[springboothelm]  :: Spring Boot ::                (v3.0.6)
[springboothelm] 2023-06-01 13:01:23 INFO  Application.main:51 - Started...
[springboothelm] 2023-06-01 13:04:58 DEBUG Application.home:43 - Inside hello.Application.home() : Counted 1 times by App Version: 2
```

> [!warning] 原文矛盾（标注，两处）
> 1. **Spring Boot 版本前后不一致**：Listing 13-7/13-9 的 banner 显示 **`Spring Boot (v3.2.0)`**，重新部署后的 Listing 13-10/13-12 却显示 **`(v3.0.6)`**。同一项目、同一次 `skaffold dev` 不应出现两个 Spring Boot 版本，**疑为作者多次实测截取日志导致的版本不一致**。
> 2. **计数器 `times` 被重置**：`Counted 1 times`（不是 2）。因为 `private static volatile long times = 0L` 是**进程内静态变量**，新的容器重新加载了类，计数器归零。**这说明：有状态计数器不能放在应用内存里**——复习时把它和「微服务应无状态」这条原则联系起来。

##### 13.4.9 终止与清理（p659）

```bash
# Listing 13-13  在终端按 Ctrl+C
^CCleaning up...
...
DEBU[0972] Running command: [kubectl --context minikube delete --ignore-not-found=true -f -]
 - deployment.apps "springboothelm" deleted
 - service "springboothelm" deleted
INFO[0972] Cleanup complete in 273.772602ms
```

> [!note] 这正是 Skaffold 工作流第 9 步「**退出时清理已部署的制品**」——`skaffold dev` 退出会自动 `kubectl delete`，**不需要手工清理**，这是它比裸 `kubectl apply` 方便的地方。

#### 13.5 Summary（p659）

- **更快的发布周期是微服务架构的核心承诺之一**；但**没有好的 CI/CD 流程，就得不到微服务所承诺的敏捷性**。
- 引用 Bezos 的「**two-pizza team rule**」：
  > “We try to create teams that are no larger than can be fed by two pizzas. We call that the two-pizza team rule.” — Bezos
- 当**多个团队各自维护自己的微服务仓库**成为常态时，**强健的 CI/CD 流程就更加重要**。
- 本章的例子与流水线**虽然简单，但已经达到了介绍概念的目的**。
- 下一章（第 14 章）进入**公有云**。

> [!info] 建议复习原书图表：第 647 页 - 图 13-1（CI / Continuous Delivery / Continuous Deployment 三段流水线）
> 核心结论：**Delivery 止步于「自动测试并上传仓库」，Deployment 才自动上生产**；持续部署是在持续交付收益之后再把下一阶段自动化。

### 第 14 章 Microservices in AWS Elastic Compute Cloud（p661，语料 PAGE 377）

> [!warning] 语料缺失（如实标注）
> 语料中**第 14 章只有开篇引言与 5 个 bullet**，PAGE 377 之后（行 11235）直接进入 Larsson 书的扉页（PAGE 378）。**本 PDF 未收录第 14 章正文**，以下内容仅为原书列出的目录项，无法展开。

开篇类比：制造业里的 **dead stock**（卖不动、已停产但仍占货架）与 **obsolete stock**（已停售、已废弃、无法再用）。IT 行业的**计算/网络/存储设备同样会过时**，过去的投资失去保护；**云计算的目标之一就是缓解这种过时性**。

本章原定覆盖的 5 个概念：

| 序号 | 概念 |
|---|---|
| 1 | Introduction to cloud computing |
| 2 | Introduction to Amazon Web Services (AWS) |
| 3 | Introduction to Terraform |
| 4 | Provisioning an EC2 in AWS Cloud |
| 5 | Deploying a microservice example in AWS Cloud |

---

## 第二部分　Larsson《Microservices with Spring Boot and Spring Cloud》第 2 版（语料 PAGE 378–1152）

> [!abstract] 第二部分主线
> 这一部分是本 PDF 的**主体**。它从「为什么要用微服务」讲起，用一套**可运行的产品目录（product-composite）微服务景观**贯穿全书，逐层叠加能力：
> **Part I**（第 1–7 章）用 [[Spring Boot]] 从零搭出微服务骨架 + OpenAPI 文档 + 持久化（JPA/MySQL/MongoDB）；
> **Part II**（第 8–14 章）用 **Spring Cloud** 补齐分布式系统能力——**Eureka** 服务发现、**服务网关** Spring Cloud Gateway、**Resilience4j** 熔断/重试/限流、Spring Cloud Config 集中配置、**分布式追踪**（Zipkin + Micrometer Tracing）；
> **Part III**（第 15–23 章）把整套系统搬到 [[Kubernetes]]（Docker 化、Helm、K8s 原生服务发现/配置）、引入 **Istio service mesh**（安全、流量管理、韧性、可观测性）、持久化到 K8s，最后做**持久化层与消息层的落地**（Kafka/RabbitMQ/MySQL/MongoDB），并以**集中持久化 + 编译期强化**（GraalVM native image）收尾。

> [!tip] 版本与工具链（Packt 2nd Edition, 2021-07 出版）
> - **Spring Boot 2.5.x / Spring Cloud 2020.0.x（Ilford）** 时代的技术栈；
> - **Java 11** 起，Docker Desktop + Kubernetes；
> - 另有 **GraalVM / Spring Native** 的 native image 章节。
> - 注意：本书第 2 版（2021）与第 1 版（2019）差异较大（第 1 版用 Netflix OSS 组件，第 2 版大量换成 Spring Cloud 官方替代件 + Istio）。

### 第 1 章 Introduction to Microservices（p409）

> [!tip] 本章定位
> 全书的**概念地基**。作者用自己 2009 年做「平台 = 一组自治组件」的真实项目引出微服务，先讲**收益**，再讲**挑战**，然后给出 **9 个设计模式**（每个都按 Problem / Solution / Solution requirements 三段式描述），最后把这 9 个模式**映射到 Spring Boot / Spring Cloud / Kubernetes / Istio 四套开源工具**。**本章无源码、无需安装。**

#### 1.1 Technical requirements（p409）

- **无需任何安装**。
- 可选：本章插图受 **C4 model**（https://c4model.com）启发，可顺手了解。
- **本章不包含任何源代码。**

#### 1.2 My way into microservices（p410）

- 作者 2014 年接触微服务概念时发现：自己从 2009 年起做的项目**其实就是（某种意义上的）微服务**——只是当时不知道。
- 那个项目开发一个**平台（platform）**，交付给若干客户**本地部署（on-premises）**。为了让客户**按需挑选功能**，每个 feature 被做成一个**自治软件组件（autonomous software component）**。
- 自治 = **拥有自己的持久化数据** + **只用良好定义的 API 与其他组件通信**（图 1-1，p410）。
- 组件名已脱敏为 **Component A ~ F**；每个组件用 **Java + Spring Framework** 开发，**打包成 WAR**，部署在 **Java EE web container（如 Apache Tomcat）** 里。

> [!info] 建议复习原书图表：第 411 页 - 图 1-2（two-node deployment scenario）
> 平台可部署在单机或多机上；两节点部署是最简单的横向扩展形态。

#### 1.3 Benefits of autonomous software components（p411）

| 收益 | 说明 | 对应图 |
|---|---|---|
| **部分部署 / 可集成** | 客户可以**只部署平台的一部分**（如 A/B/D/E），用其**良好定义的 API** 与客户既有系统（System A/B）集成 | 图 1-3（p412） |
| **部分替换** | 客户可以**用自己已有的实现替换平台中的某些组件**（如 C、F），可能需要让既有功能适配平台 API | 图 1-4（p412） |
| **独立交付与升级** | 每个组件**可单独交付和升级**；因为 API 稳定，**Component A 从 v1.1 升到 v1.2 时，调用它的 Component B 无需升级**（API 向后兼容） | 图 1-5（p413） |
| **独立扩容** | 每个组件**可独立横向扩展到多台服务器**，以满足**高可用**或**更高吞吐**。本项目靠**手工配置负载均衡器 + 手工搭建节点**实现 | 图 1-6（p413） |

#### 1.4 Challenges with autonomous software components（p414）

| 挑战 | 具体表现 |
|---|---|
| **手工运维** | 给组件加实例要**手工配负载均衡、手工搭新节点**——耗时且易错 |
| **级联失败（chain of failures）** | 平台**易受它调用的系统影响**；若下游不及时响应，平台会**迅速耗尽关键资源（如 OS 线程）**，尤其在高并发下。因为**大量通信是同步的**，一个组件崩溃会**递归传播**——即 **chain of failures** |
| **配置一致性** | 让**所有实例的配置保持一致且及时更新**很快成为问题，产生大量手工重复劳动与质量事故 |
| **监控更复杂** | 监控**延迟问题**与**硬件使用率（CPU / 内存 / 磁盘 / 网络）**比监控单体单实例困难 |
| **日志难关联** | 从**多个分布式组件收集日志并关联相关事件**困难（但当时组件数量固定且预先已知，所以尚可处理） |

> [!note] 作者的坦率总结（p414）
> 这些挑战最终是靠「**自研工具 + 详尽的手动操作文档**」的混合方案解决的；当时的**规模还处在「手工发布、手工处理运行时问题」可接受的量级**——虽然并不理想。**这句话是后面引入 Kubernetes / control loop 的伏笔。**

#### 1.5 Enter microservices（p415）

- 2014 年学习微服务架构时作者意识到：**别人也在为同样的挑战挣扎**（部分原因不同，例如大型云厂商要满足 **web-scale** 要求）。
- 先行者最初都是**单体应用**且商业上很成功，但随时间推移：
  - **越来越难维护和演进**；
  - **很难超越最大机型的垂直扩展（vertical scaling）能力**。
- 于是他们开始**把单体拆成可以独立发布、独立扩展的小组件**——小组件用**水平扩展（horizontal scaling）**：部署到多台小服务器 + 前面加负载均衡器。
  - 在云上，**扩展能力几乎无上限**，只取决于你拉起多少虚拟服务器。
- 2014 年同时出现的一批新开源项目：

| 开源项目 | 作用 |
|---|---|
| **Spring Cloud（Pivotal 发布）** | **包装 Netflix OSS 的一部分**，提供**动态服务发现、配置管理、分布式追踪、熔断**等能力 |
| **Docker（容器革命）** | **缩小开发与生产之间的鸿沟**——组件不只打包成 war/jar，而是打包成**完整镜像**，可在跑 Docker 的服务器上直接启动 |
| **容器编排器（container orchestrator）** | 光有容器引擎不够：需要保证**所有容器都在运行**、并能在多台服务器上**横向扩展**容器，从而提供高可用与算力。代表：Apache Mesos、Docker Swarm mode、Amazon ECS、HashiCorp Nomad、**Kubernetes** |
| **Service mesh（2018 年）** | **补充容器编排器**，进一步把「可管理性、韧性」等职责**从微服务里卸载出去** |

> [!note] Kubernetes 小史（p416）
> Kubernetes 最初由 **Google** 开发；**2015 年发布 v1.0 的同时捐赠给 CNCF**。2018 年成为**事实标准**。它实际上是 Google 内部容器编排器 **Borg** 的开源重写版（Borg 在 Google 内部用了十几年）。

> [!tip] 先记住一句话（p415）
> **现在先把容器理解为一个「隔离的进程」**（isolated process）。第 4 章再展开。

#### 1.6 A sample microservice landscape（p416）

- 本书**不覆盖上述所有技术的方方面面**，只聚焦作者自 2014 年以来在客户项目中**被证明有用**的部分。
- **每一章解决一个特定关注点**；为了演示如何组合，全书**逐步演进一小组协作微服务**（系统景观见图 1-7，p416，完整描述在第 3 章）。

#### 1.7 Defining a microservice（p417）

微服务架构 = **把单体应用拆成更小的组件**，达成两大目标：

1. **更快的开发**，从而支持**持续部署**；
2. **更容易扩展**（手工或自动）。

> [!abstract] 微服务的定义（必背）
> **一个微服务本质上是一个自治的软件组件，它可独立升级、可独立替换、可独立扩展。**

要成为「自治组件」，必须满足四条判据：

| # | 判据 | 说明 |
|---|---|---|
| 1 | **shared-nothing 架构** | **微服务之间不共享数据库里的数据！** |
| 2 | **只通过良好定义的接口通信** | 用 **API + 同步服务**，或**更推荐用异步消息**。API 与消息格式必须**稳定、有良好文档**，并遵循**明确的版本策略**演进 |
| 3 | **作为独立的运行时进程部署** | 每个微服务实例跑在**独立的运行时进程**里，例如**一个 Docker 容器** |
| 4 | **实例无状态** | 到达微服务的请求**可以被任意一个实例处理** |

> [!note] 为什么拆小之后更好扩（p417）
> 拆成一组协作微服务后，可以部署到**多台较小的服务器**，而不必像单体那样被迫部署到**一台大服务器**。在满足上述判据的前提下，**把一个微服务扩成更多实例比给一个巨大单体扩容容易得多**。云上的**自动扩缩容（autoscaling）**对大单体通常不可行。

> [!question] 高频面试题：**微服务应该多大？**（p418）
> 作者的两条经验法则（rules of thumb）：
> 1. **小到能装进一个开发者的脑子**（small enough to fit in the head of a developer）；
> 2. **大到不会危及性能（即延迟）和/或数据一致性**——注意：**跨微服务数据之间的 SQL 外键不再是你理所当然能用的东西**。

> [!info] 建议复习原书图表：第 418 页 - 图 1-8（Dividing a monolith into microservices）
> 一个单体被拆成 **6 个微服务**，各自部署到**独立服务器**，其中一部分还**独立扩容**。

> [!warning] 易被忽略的作者提醒（p417）
> 本书演示的**系统景观非常小**，后面加进来的**周边支撑服务看起来会「复杂得过分」**。请记住：**这些方案的目标是支撑一个大得多的系统景观。**

#### 1.8 Challenges with microservices（p419）

第 1.4 节的挑战**全部适用于微服务**，复述并补充：

- 许多小组件使用**同步通信** → **chain of failure**，尤其在高负载下；
- 让**大量小组件的配置保持最新**很困难；
- 很难**跟踪一个请求**在多个组件间的处理过程（例如做**根因分析**时，每个组件把日志存在本地）；
- **按组件维度分析硬件资源使用**也很困难；
- 对大量小组件做**手工配置和管理**，成本高、易出错。

**另一个不那么明显的缺点**：把应用拆成一组自治组件之后，它们就构成了一个**分布式系统**——而分布式系统**天生就非常难对付**。

> [!abstract] Peter Deutsch 的「分布式计算 8 大谬误」（1994，必背）（p419）
> 所有人第一次构建分布式应用时都会做下面 8 个假设，**长期看它们全都是错的，并且都会带来大麻烦和痛苦的学习经历**：
> 1. The network is reliable（网络是可靠的）
> 2. Latency is zero（延迟为零）
> 3. Bandwidth is infinite（带宽无限）
> 4. The network is secure（网络是安全的）
> 5. Topology doesn't change（拓扑不变）
> 6. There is one administrator（只有一个管理员）
> 7. Transport cost is zero（传输成本为零）
> 8. The network is homogeneous（网络是同构的）

> [!tip] 由此推出的设计准则（p420）
> **把「系统景观里总有东西在出问题」当作默认假设来设计。**架构必须能**检测问题**并**重启失败的组件**；客户端侧要确保**请求不会被发往失败的实例**；问题解决后**要能恢复对该实例的调用**——即**客户端必须具备韧性（resilient）**。**这一切必须完全自动化**：微服务一多，靠运维手工处理是不可行的。

#### 1.9 Design patterns for microservices（p420）

- 设计模式概念由 **Christopher Alexander 于 1977 年**提出：**在特定上下文中，针对某问题的一个可复用解决方案**。
- 本书用**轻量三段式**描述每个模式：**Problem / Solution / Solution requirements**。
- **9 个模式**（p420–421 列表）：

| # | 模式 |
|---|---|
| 1 | Service discovery（服务发现） |
| 2 | Edge server（边缘服务器） |
| 3 | Reactive microservices（响应式微服务） |
| 4 | Central configuration（集中配置） |
| 5 | Centralized log analysis（集中日志分析） |
| 6 | Distributed tracing（分布式追踪） |
| 7 | Circuit breaker（熔断器） |
| 8 | Control loop（控制回路） |
| 9 | Centralized monitoring and alarms（集中监控与告警） |

> [!note] 作者声明（p421）
> 这份清单**不追求完备**，而是**应对前述挑战所需的最小模式集**。

##### 1.9.1 Service discovery（p421）

- **Problem**：客户端如何找到微服务及其实例？微服务实例通常是**动态分配 IP**（例如跑在容器里），客户端很难直接发起 REST/HTTP 请求（图 1-9，p421）。
- **Solution**：在系统景观中**新增一个「服务发现服务」**组件，**持续跟踪当前可用的微服务及其实例的 IP**。
- **Solution requirements**：
  - 微服务实例**上线/下线时自动注册/注销**；
  - 客户端可以**向一个逻辑端点发请求**，请求被路由到某个可用实例；
  - 请求必须在可用实例间**负载均衡**；
  - 必须能**检测不健康的实例**，使请求不被路由过去。
- **Implementation notes（重要）**——两种实现策略：
  - **Client-side routing（客户端路由）**：客户端用一个**与发现服务通信的库**来决定把请求发到哪些实例；
  - **Server-side routing（服务端路由）**：发现服务的基础设施**同时暴露一个反向代理**，所有请求都发给它，由它**代表客户端转发**到合适的实例。
- 对应实现章节：**第 9 章（Netflix Eureka）、第 15 章、第 16 章（Kubernetes）**。

##### 1.9.2 Edge server（p422）

- **Problem**：在系统景观中，通常希望**只把一部分微服务暴露到外部**，其余**对外部隐藏**；且被暴露的微服务**必须防御恶意客户端**。
- **Solution**：新增一个 **edge server**，**所有入站请求都经过它**（图 1-10，p423）。
  - 实现说明：**edge server 通常表现得像一个反向代理**，并**可与发现服务集成**以获得**动态负载均衡**能力。
- **Solution requirements**：
  - **隐藏不应暴露的内部服务**——只把请求路由到**配置为允许外部请求**的微服务；
  - **暴露外部服务并保护它们**——使用 **OAuth、OIDC、JWT token、API key** 等标准协议与最佳实践来确保客户端可信。

##### 1.9.3 Reactive microservices（p424）

- **Problem**：Java 开发者习惯用**阻塞 I/O** 实现同步通信（如 HTTP 上的 RESTful JSON API）。阻塞 I/O 意味着**一个线程在整个请求期间被占用**。并发一上来，服务器可能**耗尽 OS 可用线程**，后果从**响应变长**到**服务器崩溃**。微服务架构**会让这个情况更糟**——因为通常要**一条微服务调用链**才能服务一个请求，**涉及的微服务越多，可用线程被耗尽得越快**。
- **Solution**：使用**非阻塞 I/O**，确保**在等待另一个服务（数据库或另一个微服务）处理时不分配线程**。
- **Solution requirements**：
  - 只要可行，**使用异步编程模型**——发消息**不等待接收方处理**；
  - 如果更偏好同步模型，则使用**响应式框架**（reactive frameworks）以**非阻塞 I/O 执行同步请求**——**等待响应时不分配线程**；
  - 微服务还必须**具备韧性（resilient）与自愈（self-healing）**：
    - **resilient** = 即使**依赖的某个服务失败**，仍能**产生一个响应**；
    - **self-healing** = 失败的服务恢复后，微服务**能重新使用它**。

> [!note] Reactive Manifesto（p424 边栏）
> **2013 年**确立（https://www.reactivemanifesto.org/）。响应式系统的**基石是消息驱动**（异步通信），由此获得**elastic（可伸缩）**与 **resilient（容错）**；**弹性 + 韧性**共同使系统**始终及时响应**。

##### 1.9.4 Central configuration（p425）

- **Problem**：传统上应用**与其配置一起部署**（环境变量 / 配置文件）。在微服务架构下、实例众多时，两个问题：
  - 如何**看到所有运行中实例的完整配置全景**？
  - 如何**更新配置并确保所有受影响的实例都被正确更新**？
- **Solution**：新增一个**配置服务器（configuration server）**，**存放所有微服务的配置**（图 1-11，p426）。
- **Solution requirements**：能把**一组微服务的配置集中存放在一处**，并**为不同环境（dev / test / qa / prod）设置不同的值**。

##### 1.9.5 Centralized log analysis（p426）

- **Problem**：传统上应用把日志写到**所在服务器本地文件系统**。微服务下的问题是：
  - 每个实例写自己的本地日志文件，**如何纵览系统景观正在发生什么**？
  - **如何发现某个实例陷入麻烦、开始写错误日志**？
  - 终端用户报障时，**如何找到相关日志、定位哪个实例是根因**（图 1-12，p427）？
- **Solution**：新增一个**集中日志管理组件**，能：
  - **发现新实例**并**从它们收集日志事件**；
  - **以结构化、可搜索的方式**把日志事件**解析并存入中央数据库**；
  - 提供 **API 与图形化工具**用于**查询和分析**日志事件。
- **Solution requirements**：
  - 微服务**把日志事件流式输出到标准输出 stdout**——比写微服务专属日志文件**更利于日志收集器发现**；
  - 微服务**用 correlation ID 给日志事件打标签**（见下一节的分布式追踪）；
  - 定义**规范的日志格式（canonical log format）**，收集器先把各微服务的日志**转换**成该格式再入库——**这是能查询和分析的前提**。

##### 1.9.6 Distributed tracing（p428）

- **Problem**：必须能**跟踪在微服务之间流动的请求与消息**。典型故障场景：
  - 用户就某个失败提工单 → **如何定位造成问题的微服务（根因）**？
  - 工单提到某个具体实体（如某个订单号）→ **如何找到与该订单相关的所有日志**（来自所有参与处理的微服务）？
  - 用户抱怨响应时间过长 → **如何定位调用链中哪个微服务造成延迟**？（图 1-13，p429）
- **Solution**：
  - 确保**所有相关请求与消息都被打上同一个 correlation ID**，且 **correlation ID 出现在所有日志事件中**；
  - 基于 correlation ID，用**集中日志服务**找到所有相关日志；
  - 若某条日志还包含**业务标识**（客户 ID / 产品 ID / 订单 ID），就能**通过该 correlation ID 找到该业务标识的全部相关日志**；
  - 为分析调用链延迟，必须**采集请求、响应、消息进出每个微服务的时间戳**。
- **Solution requirements**：
  - 在**一个众所周知的位置**（如**标准命名的 header**）给**所有入站或新建的请求/事件**分配**唯一 correlation ID**；
  - 微服务**发出请求或消息时必须带上该 correlation ID**；
  - **所有日志事件必须以预定义格式包含 correlation ID**，使集中日志服务能**提取并使其可搜索**；
  - 必须为**请求、响应、消息进出微服务实例**创建 **trace 记录**。

##### 1.9.7 Circuit breaker（p430）

- **Problem**：使用**同步通信**的微服务景观会遭遇 **chain of failures**：一个微服务停止响应 → 其客户端出问题 → 递归传播，**可能拖垮系统的大部分**。
  - 在**同步请求使用阻塞 I/O** 时尤其常见：**被调服务意外变慢 + 大量并发** → **线程池迅速耗尽** → 调用方**挂起/崩溃** → **快速向上传播**。
- **Solution**：**加一个熔断器**——一旦**检测到被调服务有问题**，就**阻止调用方发出新的出站请求**。
- **Solution requirements**：
  - **打开熔断器并快速失败（fail fast）**——**不等超时**；
  - **探测故障是否已修复（half-open circuit，半开）**——**定期放行单个请求**试探服务是否恢复正常；
  - 若探测到服务已恢复，**关闭熔断器**。这一点**非常重要**，它使系统景观对这类问题**具备韧性，即自愈**。

> [!info] 建议复习原书图表：第 431 页 - 图 1-14（The circuit breaker design pattern）
> 系统景观中**所有同步通信都经过熔断器**；除通往 **Microservice E** 的那个熔断器**因检测到问题而打开**并执行 **fast-fail** 外，其余全部**闭合（放行）**。Microservice E **不调用失败的服务、也不等超时**，而是**立即返回响应**，可选地在返回前**应用某种 fallback 逻辑**。

##### 1.9.8 Control loop（p431）

- **Problem**：在**大量微服务实例分散在多台服务器**的景观里，**手工检测和纠正「实例崩溃或挂起」**非常困难。
- **Solution**：新增一个 **control loop** 组件（图 1-15，p432）。
- **Solution requirements**：**持续观察系统景观的实际状态**，与**运维人员指定的期望状态**比较；**若两者不同，就采取行动使实际状态等于期望状态**。
- **Implementation notes**：容器世界里，**容器编排器（如 Kubernetes）**通常用来实现这个模式（第 15 章）。

##### 1.9.9 Centralized monitoring and alarms（p432）

- **Problem**：若**观测到的响应时间**和/或**硬件资源使用**变得**高得不可接受**，很难发现根因——例如需要**按微服务分析硬件资源消耗**。
- **Solution**：新增一个 **monitor service**，能**在每个微服务实例级别采集硬件资源使用的指标**。
- **Solution requirements**：
  - 能从**系统景观使用的所有服务器**（包括**自动扩缩出来的服务器**）采集指标；
  - 能在**新实例启动时发现它们**并开始采集；
  - 能提供 **API 与图形化工具**查询和分析指标；
  - 能**定义告警**：**某指标超过指定阈值时触发**。

> [!info] 建议复习原书图表：第 433 页 - 图 1-16（Monitoring with Grafana）
> Grafana 可视化来自 **Prometheus** 的指标（第 20 章详述）。

#### 1.10 Software enablers（p434）

五类开源工具：

| 工具 | 定位 |
|---|---|
| **Spring Boot** | 应用框架 |
| **Spring Cloud / Netflix OSS** | 应用框架 + 开箱即用的服务的混合体 |
| **Docker** | 在**单台服务器**上运行容器的工具 |
| **Kubernetes** | 容器编排器，管理**跑容器的服务器集群** |
| **Istio** | service mesh 的实现 |

> [!abstract] 设计模式 → 开源工具 映射表（p434–435，**全书最重要的一张表**）
> | Design Pattern | Spring Boot | Spring Cloud | Kubernetes | Istio |
> |---|---|---|---|---|
> | **Service discovery** | | **Netflix Eureka + Spring Cloud LoadBalancer** | **kube-proxy + Service 资源** | |
> | **Edge server** | | **Spring Cloud + Spring Security OAuth** | **Ingress controller** | **Istio ingress gateway** |
> | **Reactive microservices** | **Project Reactor + Spring WebFlux** | | | |
> | **Central configuration** | | **Spring Config Server** | **ConfigMaps 与 Secrets** | |
> | **Centralized log analysis** | | | **Elasticsearch + Fluentd + Kibana**（注：其实不属于 Kubernetes，但很易与 K8s 一起部署配置） | |
> | **Distributed tracing** | | **Spring Cloud Sleuth + Zipkin** | | **Jaeger** |
> | **Circuit breaker** | | **Resilience4j** | | **Outlier detection（离群检测）** |
> | **Control loop** | | | **Kubernetes controller managers** | |
> | **Centralized monitoring and alarms** | | | | **Kiali + Grafana + Prometheus** |

> [!warning] 关键提醒（p435）
> **Spring Cloud、Kubernetes、Istio 中任意一个都可以用来实现某些模式**（如服务发现、边缘服务器、集中配置）。本书后面会讨论这些替代方案的**利弊（pros and cons）**。

#### 1.11 Other important considerations（p435）

本章**不展开**但很重要的 5 个相关领域：

1. **DevOps 的重要性**：微服务的收益之一是**更短的交付时间**，极端情况是**持续交付**。要做到这么快，必须建立 **dev 与 ops 协同**的组织，遵循 **"you built it, you run it"**。开发者**不能**再把新版本丢给运维团队了事；**dev/ops 需要更紧密协作，组成对一个（或一组相关）微服务端到端生命周期负全责的团队**。此外团队还要**自动化交付链**——构建、测试、打包、部署到各环境的步骤，即**建立 delivery pipeline**。

2. **组织因素与康威定律（Conway's law，Melvyn Conway, 1967）**：
   > "Any organization that designs a system (defined broadly) will produce a design whose structure is a copy of the organization's communication structure."
   - 含义：传统的**按技术专长划分团队**（UX / 业务逻辑 / 数据库）会导致**大的三层应用**——UI 一个可部署单元、业务逻辑一个、大数据库一个。
   - 要成功交付微服务架构，**组织必须改为「围着一个或一组相关微服务的团队」**，且团队**必须具备这些微服务所需的全部技能**（业务语言/框架 + 持久化数据库技术）。

3. **如何把单体拆成微服务**：**最难、且做错代价最高**的决策。做错会导致：
   - **Slow delivery（交付变慢）**：业务需求变更**波及过多微服务**，产生额外工作量；
   - **Bad performance（性能变差）**：完成一个业务功能要**在多个微服务间传递大量请求**，响应时间长；
   - **Inconsistent data（数据不一致）**：相关数据被拆分到不同微服务，**随时间推移出现不一致**。
   - 好的切分方法：**领域驱动设计（DDD）的限界上下文（bounded context）**。按 Eric Evans 的定义：
     > "A description of a boundary (typically a subsystem, or the work of a particular team) within which a particular model is defined and applicable."
     即：**由限界上下文定义的微服务，会对自己的数据拥有一个良好定义的模型。**

4. **API 设计的重要性**：若一组微服务暴露**对外的公共 API**，它必须**易于理解**并遵循：
   - **同一概念在多个 API 中出现时，命名与数据类型描述必须一致**；
   - API 必须能**以独立但受控的方式演进**——通常需要**合适的版本方案**（如 https://semver.org/），这意味着要**在一段时间内同时支持多个 major 版本**，让 API 的使用方**按自己的节奏迁移**。

5. **从本地到云的迁移路径**：许多公司工作负载跑在本地，希望部分迁到云上。因为**多数云厂商提供 Kubernetes as a Service**，一条有吸引力的迁移路线是：**先把工作负载迁进本地的 Kubernetes**（无论是否已微服务化），**再重新部署到首选云厂商的 K8s as a Service**。

6. **12-factor app（https://12factor.net）**：一套**为构建可部署到云上的软件**而提出的设计原则，多数原则**与部署位置/方式无关**（云上或本地都适用）。本书会覆盖其中一部分（**config、processes、logs**），但不是全部。

#### 1.12 Summary（p437）

- 本章描述了作者进入微服务的路径，并回顾了一点历史。
- **微服务的定义**：一种**自治的分布式组件**，带有一些特定要求。
- 梳理了微服务架构的**好处与挑战**。
- 为应对挑战定义了**一组设计模式**，并**把 Spring Boot / Spring Cloud / Kubernetes / Istio 的能力映射到这些模式**。
- 下一章进入 **Spring Boot**。

### 第 2 章 Introduction to Spring Boot（p439）

> [!tip] 本章定位
> **技术栈速览章**：把要用到的 6 个开源项目各讲一小段——[[Spring Boot]]、Spring WebFlux、springdoc-openapi、Spring Data、Spring Cloud Stream、[[Docker]]。**无源码可下载、无需安装工具**（完整例子要等第 3 章）。

本章要做的事：**用 Spring Boot 构建一组协作微服务**，业务逻辑用**普通 Spring Bean**，用 **Spring WebFlux** 暴露 REST API，用 **springdoc-openapi** 基于 OpenAPI 规范生成文档，用 **Spring Data** 把数据持久化到 **SQL 与 NoSQL** 两类库，用 **Docker** 把微服务当容器跑（**一条命令启停整个景观，含数据库与消息代理**）。

#### 2.1 Technical requirements（p440）

- **本章不包含可下载的源码，也不需要安装任何工具。**

#### 2.2 Spring Boot（p440）

历史脉络（必记时间线）：

| 时间 | 事件 |
|---|---|
| 2004 | **Spring Framework v1.0** 发布，主要目标之一是对抗**过于复杂的 J2EE 标准**及其**臭名昭著的重量级部署描述符**；提供基于**依赖注入**的轻量开发模型和更轻的 XML 配置 |
| 2006 | **J2EE 改名为 Java EE** |
| 2014 | **Spring Boot v1.0** 发布，解决「XML 配置逐渐变重」的问题 |
| 2017 | Oracle 把 Java EE 提交给 **Eclipse 基金会** |
| 2018-02 | Java EE 更名为 **Jakarta EE** |

> [!note] J2EE 部署描述符的双重痛苦（p441 边栏）
> 重量级部署描述符其实有**两种**：**standard deployment descriptors**（标准化描述配置）+ **vendor-specific deployment descriptors**（把配置映射到厂商应用服务器的厂商专有特性）。

##### 2.2.1 Convention over configuration and fat JAR files（p442）

- Spring Boot 的目标是**快速开发生产就绪的 Spring 应用**：**对如何配置 Spring Framework 核心模块与第三方产品（日志库、数据库连接库等）持有强主张（strongly opinionated）**。
- 做法是**默认应用大量约定（conventions）**，**最小化配置需求**；**每个约定都可以按需用配置逐条覆盖**。这一设计模式即 **convention over configuration**。
- **配置（如果需要）作者认为最好用 Java + 注解**；老的 XML 配置文件仍可用，但比 Spring Boot 出现前**小得多**。
- **fat JAR（fat JAR file）运行时模型**：
  - 在 Spring Boot 之前，最常见的是把应用**打成 WAR 部署到 Java EE web server**（如 Tomcat）——Spring Boot **仍然支持** WAR 部署。
  - fat JAR 不仅含应用自身的 class 与资源文件，**还包含应用依赖的所有 JAR**。因此**只需要传输一个 JAR** 到目标环境即可运行。
  - 启动 fat JAR **不需要单独安装 Java EE web server**，一句 `java -jar app.jar` 即可——**这使它成为跑在 Docker 容器里的完美选择**。
  - 若应用用 HTTP 暴露 REST API，fat JAR 里**还会内嵌一个 web server**。

##### 2.2.2 Code examples for setting up a Spring Boot application（p442）

###### The magic `@SpringBootApplication` annotation（p442）

```java
@SpringBootApplication
public class MyApplication {
  public static void main(String[] args) {
    SpringApplication.run(MyApplication.class, args);
  }
}
```

这个注解提供三件事：

1. **启用组件扫描（component scanning）**——在**应用类所在包及其所有子包**中查找 Spring 组件与配置类；
2. **应用类本身成为一个配置类**；
3. **启用自动配置（autoconfiguration）**——Spring Boot 在 classpath 里找**它能自动配置的 JAR**；例如 classpath 里有 Tomcat，就会**自动把 Tomcat 配置为内嵌 web server**。

###### Component scanning（p443）

```java
@Component
public class MyComponentImpl implements MyComponent { ... }

public class AnotherComponent {
  private final MyComponent myComponent;
  @Autowired
  public AnotherComponent(MyComponent myComponent) {
    this.myComponent = myComponent;
  }
}
```

> [!tip] 作者偏好：**构造器注入**（constructor injection），而不是 field / setter 注入——**保持组件状态不可变（immutable）**；不可变状态对**多线程运行环境**很重要。

若要扫描**应用包之外的包**（例如多个 Spring Boot 应用共享的 utility 组件），补一个 `@ComponentScan`：

```java
package se.magnus.myapp;
@SpringBootApplication
@ComponentScan({"se.magnus.myapp","se.magnus.utils"})
public class MyApplication {
```

```java
package se.magnus.utils;
@Component
public class MyUtility { ... }

package se.magnus.myapp.services;
public class AnotherComponent {
 private final MyUtility myUtility;
 @Autowired
 public AnotherComponent(MyUtility myUtility) { this.myUtility = myUtility; }
}
```

###### Java-based configuration（p444）

用 `@Configuration` 标注类即可被组件扫描拾取，用于**覆盖默认配置或加自己的配置**。例：给 Spring WebFlux 的 HTTP 请求处理加一个记录首尾日志的 filter——

```java
@Configuration
public class SubscriberApplication {
  @Bean
  public Filter logFilter() {
    CommonsRequestLoggingFilter filter = new CommonsRequestLoggingFilter();
    filter.setIncludeQueryString(true);
    filter.setIncludePayload(true);
    filter.setMaxPayloadLength(5120);
    return filter;
  }
}
```

> [!note] 因为 `@SpringBootApplication` **隐含了 `@Configuration`**，配置**也可以直接放在应用类里**。

#### 2.3 Spring WebFlux（p445）

- **Spring Boot 2.0 基于 Spring Framework 5.0**，后者**内置响应式应用开发支持**。
- Spring Framework 用 **Project Reactor** 作为响应式支持的底层实现，并带来新的 web 框架 **Spring WebFlux**，支持开发**响应式（即非阻塞）的 HTTP 客户端与服务**。
- **两种编程模型**：
  - **基于注解的命令式风格（annotation-based imperative style）**——类似既有的 Spring Web MVC，但支持响应式服务；
  - **新的函数式模型（function-oriented model）**，基于 **routers 与 handlers**。
- **本书用「基于注解的命令式风格」**：为了展示**把 REST 服务从 Spring Web MVC 迁到 Spring WebFlux 有多容易**，之后再逐步重构成**完全响应式**。
- Spring WebFlux 还提供**完全响应式的 HTTP 客户端 `WebClient`**，作为既有 `RestTemplate` 的补充。
- 运行环境：**可跑在基于 Servlet 规范 v3.1+ 的 servlet 容器**（如 Tomcat），**也支持非 Servlet 的响应式内嵌服务器，如 Netty**。

##### 2.3.1 Starter dependencies（p446）

本书构建工具用 **Gradle**，starter 依赖写在 `build.gradle` 里：

```groovy
implementation('org.springframework.boot:spring-boot-starter-webflux')
```

启动后 Spring Boot 检测 classpath 上的 WebFlux 并配置它，同时启动内嵌 web server。**WebFlux 默认用 Netty**：

```
2018-09-30 15:23:43.592 INFO 17429 --- [ main] o.s.b.web.embedded.netty.NettyWebServer : Netty started on port(s): 8080
```

> [!question] 为什么这里不写版本号？
> 因为版本由 Spring Boot 的 **dependency management** 统一管理；完整例子见第 3 章。

**换成 Tomcat**（排除 Netty + 加 Tomcat starter）：

```groovy
implementation('org.springframework.boot:spring-boot-starter-webflux') {
 exclude group: 'org.springframework.boot', module: 'spring-boot-starter-reactor-netty'
}
implementation('org.springframework.boot:spring-boot-starter-tomcat')
```

```
2018-09-30 18:23:44.182 INFO 17648 --- [ main] o.s.b.w.embedded.tomcat.TomcatWebServer : Tomcat initialized with port(s): 8080 (http)
```

##### 2.3.2 Property files（p447）

- 属性文件可以是 **`.properties`** 或 **YAML**；默认名分别为 `application.properties` / `application.yml`。
- **本书用 YAML**。改内嵌 web server 端口（例如 7001）**以避免与其他微服务端口冲突**：

```yaml
server.port: 7001
```

> [!note] 到了第 4 章把微服务做成容器后，**端口冲突不再是问题**——每个容器有自己的 hostname 与端口范围，所有微服务都可以用 8080。

##### 2.3.3 Sample RestController（p448）

```java
@RestController
public class MyRestService {
  @GetMapping(value = "/my-resource", produces = "application/json")
  List<Resource> listResources() {
    ...
  }
}
```

- `@GetMapping` 把 `listResources()` 方法映射到 **HTTP GET**；`List<Resource>` 返回值会被**转成 JSON**。

#### 2.4 springdoc-openapi（p448）

- **Swagger 规范**（SmartBear Software）是记录 RESTful 服务最广泛使用的方式之一；**许多主流 API 网关原生支持**用 Swagger 规范暴露文档。
- **2015 年**，SmartBear **把 Swagger 规范捐赠给 Linux Foundation 的 OpenAPI Initiative**，并创建了 **OpenAPI Specification**。**Swagger 这个名字仍用于 SmartBear 提供的工具**。
- **springdoc-openapi** 是一个**独立于 Spring Framework 的开源项目**，**在运行时**创建基于 OpenAPI 的 API 文档——做法是**检查应用**（例如检查 WebFlux 与 Swagger 的注解）。

> [!info] 建议复习原书图表：第 449 页 - 图 2.1（Swagger UI 可视化的 API 文档示例）
> 注意那个大大的 **Execute 按钮**——**不仅能读文档，还能真的把 API 调一遍**。

#### 2.5 Spring Data（p449）

- Spring Data 为**各类数据库引擎**提供**通用编程模型**：从**关系型（SQL）**到各类 **NoSQL**——**文档数据库（MongoDB）**、**键值数据库（Redis）**、**图数据库（Neo4J）**。
- 本书使用 **Spring Data MongoDB** 与 **映射到 MySQL 的 Spring Data JPA** 两个子项目。
- **两个核心概念**：**entities（实体）** 与 **repositories（仓储）**。它们**抽象了数据的存储与访问方式**，提供通用抽象**但仍支持加入数据库专有行为**。

> [!warning] 易错点（p450 边栏）
> 即便 Spring Data 提供了**通用编程模型**，**也不代表你能写出可移植的源码**。例如**把数据库技术从 SQL 换成 NoSQL，通常不可能不改源码**。

##### 2.5.1 Entity（p450）

实体类**混合使用通用 Spring Data 注解与各数据库技术专有注解**。

**关系型（JPA）实体**：

```java
import javax.persistence.Entity;
import javax.persistence.Id;
import javax.persistence.IdClass;
import javax.persistence.Table;

@Entity
@IdClass(ReviewEntityPK.class)
@Table(name = "review")
public class ReviewEntity {
 @Id private int productId;
 @Id private int reviewId;
 private String author;
 private String subject;
 private String content;
}
```

**MongoDB 实体**：

```java
import org.springframework.data.annotation.Id;
import org.springframework.data.annotation.Version;
import org.springframework.data.mongodb.core.mapping.Document;

@Document
public class RecommendationEntity {
    @Id
    private String id;
    @Version
    private int version;
    private int productId;
    private int recommendationId;
    private String author;
    private int rate;
    private String content;
}
```

> [!tip] 区分通用注解与专有注解的方法：**看 import 语句**——含 `mongodb` 的来自 Spring Data MongoDB 子项目。（`@Id`、`@Version` 是通用的；`@Document` 是 MongoDB 专有的。）

##### 2.5.2 Repositories（p452）

- Repository **最简形式就是声明一个 Java interface**，Spring Data 会用**带主张的约定（opinionated conventions）在运行时生成实现**；这些约定可被配置/代码覆盖或补充。
- Spring Data 提供**基础接口 `CrudRepository`**，提供 **create / read / update / delete** 标准方法。

```java
import org.springframework.data.repository.CrudRepository;

public interface ReviewRepository extends CrudRepository<ReviewEntity, ReviewEntityPK> {
  Collection<ReviewEntity> findByProductId(int productId);
}
```

**复合主键类**：

```java
public class ReviewEntityPK implements Serializable {
    public int productId;
    public int reviewId;
}
```

> [!note] `findByProductId` 是**额外方法**：允许按 `productId`（主键的一部分）查 Review 实体。**方法命名遵循 Spring Data 定义的命名约定**，Spring Data 会**同样在运行时生成实现**。

使用方式：**直接注入**即可：

```java
private final ReviewRepository repository;
@Autowired
public ReviewService(ReviewRepository repository) { this.repository = repository; }

public void someMethod() {
  repository.save(entity);
  repository.delete(entity);
  repository.findByProductId(productId);
}
```

**响应式 Repository（reactive）**：

- Spring Data 还提供 **`ReactiveCrudRepository`** 基础接口启用响应式仓储。它的方法**不返回对象或集合，而是返回 `Mono` 和 `Flux`**——**0…1** 个或 **0…m** 个实体，随流上可用而返回。
- **响应式接口只能用于支持响应式数据库驱动（基于非阻塞 I/O）的 Spring Data 子项目。**
- **Spring Data MongoDB 支持响应式仓储；Spring Data JPA 不支持。**（重要考点）

```java
import org.springframework.data.repository.reactive.ReactiveCrudRepository;
import reactor.core.publisher.Flux;

public interface RecommendationRepository extends ReactiveCrudRepository<RecommendationEntity, String> {
    Flux<RecommendationEntity> findByProductId(int productId);
}
```

#### 2.6 Spring Cloud Stream（p453）

- **Part I 不聚焦 Spring Cloud**（从第 8 章到第 14 章才讲），但这里先引入其中一个模块 **Spring Cloud Stream**。
- 它提供**基于 publish-and-subscribe 集成模式的消息流式抽象**；**内置支持 Apache Kafka 与 RabbitMQ**；其他消息系统通过独立项目集成（见 https://github.com/spring-cloud?q=binder）。
- **核心概念（必背）**：

| 概念 | 说明 |
|---|---|
| **Message** | 用于描述**发往/来自消息系统的数据**的数据结构 |
| **Publisher** | 向消息系统**发送消息**，也称 **Supplier** |
| **Subscriber** | 从消息系统**接收消息**，也称 **Consumer** |
| **Destination** | 用于与消息系统通信。**Publisher 用 output destination，Subscriber 用 input destination**；destination 由具体的 **binder** 映射到底层消息系统的 **queue 与 topic** |
| **Binder** | 提供**与特定消息系统的实际集成**，**类似于 JDBC driver 之于特定数据库** |

- **实际使用哪个消息系统由运行时决定**——取决于 **classpath 上找到什么**。
- Spring Cloud Stream 带有**带主张的约定**来处理消息，可被配置覆盖，涉及：**consumer groups、partitioning、persistence、durability、error handling**（如 **retries 与 dead letter queue**）。

##### 2.6.1 Code examples for sending and receiving messages（p454）

两种编程模型：**旧的、现已弃用的基于注解的模型**（`@EnableBinding`、`@Output`、`@StreamListener`）与**新的基于写函数的模型**。**本书用函数式实现。**

```java
// Publisher：实现 java.util.function.Supplier 的 Spring Bean
@Bean
public Supplier<String> myPublisher() {
   return () -> new Date().toString();
}

// Subscriber：实现 java.util.function.Consumer
@Bean
public Consumer<String> mySubscriber() {
   return s -> System.out.println("ML RECEIVED: " + s);
}

// Processor：实现 java.util.function.Function（既消费又发布）
@Bean
public Function<String, String> myProcessor() {
   return s -> "ML PROCESSED: " + s;
}
```

**声明函数**（`spring.cloud.function.definition`）：

```yaml
spring.cloud.function:
  definition: myPublisher;myProcessor;mySubscriber
```

**绑定 destination**（把 publisher → processor → subscriber 串起来）：

```yaml
spring.cloud.stream.bindings:
  myPublisher-out-0:
    destination: myProcessor-in
  myProcessor-in-0:
    destination: myProcessor-in
  myProcessor-out-0:
    destination: myProcessor-out
  mySubscriber-in-0:
    destination: myProcessor-out
```

得到的消息流：`myPublisher → myProcessor → mySubscriber`

**默认行为**：**`Supplier` 由 Spring Cloud Stream 默认每秒触发一次**，输出类似：

```
ML RECEIVED: ML PROCESSED: Wed Jan 06 16:28:30 CET 2021
ML RECEIVED: ML PROCESSED: Wed Jan 06 16:28:31 CET 2021
ML RECEIVED: ML PROCESSED: Wed Jan 06 16:28:32 CET 2021
ML RECEIVED: ML PROCESSED: Wed Jan 06 16:28:33 CET 2021
```

**若希望由外部事件而非定时器触发 Supplier**，用 **`StreamBridge`** helper 类：

```java
@Autowired
private StreamBridge streamBridge;

@PostMapping
void sampleCreateAPI(@RequestBody String body) {
  streamBridge.send("myProcessor-in-0", body);
}
```

#### 2.7 Docker（p456）

- Docker **在 2013 年**让「容器作为**虚拟机的轻量替代**」这一概念流行起来。
- **容器其实是 Linux 主机上的一个进程**，使用 **Linux namespaces** 提供**隔离**（针对 **users、processes、filesystems、networking** 等全局系统资源）；用 **Linux control groups（cgroups）** 限制容器**可消耗的 CPU 与内存**。
- 与虚拟机（用 **hypervisor** 在每台 VM 里跑**一整个操作系统副本**）相比，**容器的开销只是传统虚拟机的零头** → **启动快得多，CPU/内存开销显著更低**。

> [!warning] 安全性权衡（p457）
> **容器提供的隔离被认为不如虚拟机提供的隔离安全。**
> **Windows Server 2016** 起，Microsoft 支持在 Windows 服务器上使用 Docker。

- **容器在开发与测试中极有用**：**一条命令**就能拉起**一整套协作微服务 + 资源管理器（数据库服务器、消息代理等）**。
- 可以写脚本**自动化端到端测试**：启动景观 → 用暴露的 API 跑测试 → 拆除景观。这类脚本**既适合开发者在本地 push 代码前跑，也适合作为 delivery pipeline 的一步**，由 build server 在 CI/CD 流程中执行。

**本书大多数微服务所需的 Dockerfile 就这几行**：

```dockerfile
FROM openjdk:16
MAINTAINER Magnus Larsson <magnus.larsson.ml@gmail.com>
EXPOSE 8080
ADD ./build/libs/*.jar app.jar
ENTRYPOINT ["java","-jar","/app.jar"]
```

> [!note] 轻量虚拟机（p457 边栏）
> 最近几年出现了**轻量形式的虚拟机**，融合传统 VM 与容器的优点：**体积与启动时间接近容器，但隔离安全性等同传统 VM**。例子：**Amazon Firecracker**、**Microsoft WSL2**。
> **生产环境需要容器编排器（如 Kubernetes）**——本书后面讲。

##### 2.7.1 Docker Compose（p458）

用一个 YAML 描述要管理的容器：

```yaml
product:
 build: microservices/product-service
recommendation:
 build: microservices/recommendation-service
review:
  build: microservices/review-service
composite:
  build: microservices/product-composite-service
  ports:
    - "8080:8080"
```

- **`build` 指令**：指定每个微服务用哪个 Dockerfile；Docker Compose 据此**构建镜像并启动容器**。
- **`ports` 指令**（只对 composite）：**在 Docker 所在服务器上暴露 8080**。在开发机上意味着**用 `localhost:8080` 就能访问 composite 服务**。

**常用命令**：

| 命令 | 作用 |
|---|---|
| `docker-compose up -d` | 启动所有容器。`-d` = 后台运行，**不占用执行命令的终端** |
| `docker-compose down` | **停止并移除**所有容器 |
| `docker-compose logs -f --tail=0` | 打印所有容器的日志。`-f` = 不结束、持续等待新日志；`--tail=0` = **不看旧日志，只看新产生的** |

#### 2.8 Summary（p459）

- **Spring Boot** 用于简化**生产就绪的 Spring 应用**（如微服务）的开发，**对 Spring Framework 核心模块与第三方工具的配置持强主张**。
- **Spring WebFlux** 用来开发暴露**响应式（非阻塞）** REST 服务的微服务。
- **springdoc-openapi** 用来为这些 REST 服务创建 **OpenAPI 文档**。
- **Spring Data** 用 **entities + repositories** 提供优雅的持久数据访问抽象；**编程模型相似，但在不同类型的数据库之间并不完全可移植**。
- **Spring Cloud Stream** 提供消息的流式抽象，**开箱支持 Kafka 与 RabbitMQ**，可用自定义 binder 扩展。
- **Docker** 让容器作为虚拟机的轻量替代变得易用：基于 **Linux namespaces + control groups**，提供类似传统 VM 的隔离，但 **CPU/内存开销显著更低**。
- 下一章：**用 Spring Boot + Spring WebFlux 迈出第一步，创建最小功能的微服务**。

#### 2.9 Questions（p460）

1. `@SpringBootApplication` 注解的目的是什么？
2. 老的 **Spring Web MVC** 与新的 **Spring WebFlux** 的主要区别是什么？
3. **springdoc-openapi** 如何帮助开发者记录 REST API？
4. Spring Data 中 **repository** 的作用是什么？**最简单的 repository 实现**是什么？
5. Spring Cloud Stream 中 **binder** 的作用是什么？
6. **Docker Compose** 的作用是什么？

### 第 3 章 Creating a Set of Cooperating Microservices（p461）

> [!tip] 本章定位
> **第一次真正动手写代码**。用 **Spring Initializr** 生成 4 个骨架项目 → 用 **Gradle 多项目构建**一条命令构建 → 加 **RESTful API** → 加 **composite 微服务**（聚合 3 个核心服务）→ 加**错误处理** → **手工测试** → **隔离自动化集成测试**（Mockito mock）→ **半自动景观测试脚本**（`test-em-all.bash`）。
> 本章结束时：一个 **product-composite** 微服务暴露 RESTful API，调用另外 3 个微服务聚合成响应。

#### 3.1 Technical requirements（p462）

- 安装说明见**第 21 章（macOS）/ 第 22 章（Windows）**。
- 本章源码在 **`$BOOK_HOME/Chapter03`**。

#### 3.2 Introducing the microservice landscape（p462）

> [!info] 建议复习原书图表：第 462 页 - 图 3.1（The microservice landscape）
> **三个核心微服务**（Product / Review / Recommendation，各管一种资源）+ **一个 composite 微服务**（Product Composite，聚合三者信息）。这套景观会贯穿全书。

##### 3.2.1 Information handled by the microservices（p463）

为让示例易懂，**业务逻辑与信息模型都保持最小**。

| 微服务 | 管理的属性 |
|---|---|
| **Product service** | Product ID、Name、Weight |
| **Review service** | Product ID、Review ID、Author、Subject、Content |
| **Recommendation service** | Product ID、Recommendation ID、Author、Rate、Content |
| **Product composite service** | 聚合：**产品信息**（来自 product）+ **该产品的一组 reviews** + **该产品的一组 recommendations** |

##### 3.2.2 Infrastructure-related information（p464）

- 一旦微服务跑在**由基础设施管理的容器**里（先 Docker，后 [[Kubernetes]]），就想知道**到底是哪个容器响应了请求**。
- 简单方案：给**所有响应**加一个 **`serviceAddress`** 属性，格式 **`hostname/ip-address:port`**。

> [!note] 更强大的方案在第 18 章（service mesh）与第 19 章（EFK 集中日志）讲。

##### 3.2.3 Temporarily replacing service discovery（p464）

**此阶段还没有服务发现机制**，所以：所有微服务跑在 **localhost**，用**硬编码端口**。

| 微服务 | 端口 |
|---|---|
| Product composite service | **7000** |
| Product service | **7001** |
| Review service | **7002** |
| Recommendation service | **7003** |

> [!note] 等开始用 Docker 和 Kubernetes 之后，**这些硬编码端口会被去掉**。

> [!warning] 端口表前后不一致（标注）
> 第 2 章 2.3.2 节举例时把 web server 端口写成 **7001**（示例值）；本章正式分配：**product=7001、review=7002、recommendation=7003**。注意 **3.2.3 的表格**与下面 **`application.yml`**（p480）里 composite 的配置**一致**，但**边栏里「recommendation=7002 / review=7003」的顺序容易看反**——以本章表格与 yml 为准：**review=7002，recommendation=7003**。

#### 3.3 Generating skeleton microservices（p465）

最终成果在 **`$BOOK_HOME/Chapter03/1-spring-init`**。

##### 3.3.1 Using Spring Initializr to generate skeleton code（p465）

- **Spring Initializr** 由 Spring 团队提供，用来**配置并生成新的 Spring Boot 应用**；帮你**选择要用的 Spring 模块**并**确保依赖版本兼容**；支持 **Maven 或 Gradle**，可生成 **Java / Kotlin / Groovy** 源码。
- 两种用法：浏览器访问 **https://start.spring.io/**，或命令行工具 **`spring init`**。
- **为便于复现，本书用命令行版。**

每个微服务项目的要求：

| 项 | 值 |
|---|---|
| 构建工具 | **Gradle** |
| Java 版本 | **Java 8**（`--java-version=1.8`） |
| 打包 | **fat JAR**（`--packaging=jar`） |
| 依赖模块 | **Actuator** 与 **WebFlux** |
| Spring Boot 版本 | **v2.5.2**（依赖 Spring Framework v5.3.8） |

> [!note] Actuator 提供**管理与监控用的若干宝贵 endpoint**（后面会用到）；WebFlux 用来创建 RESTful API。

**为 product-service 生成骨架**（p466）：

```bash
spring init \
--boot-version=2.5.2 \
--build=gradle \
--java-version=1.8 \
--packaging=jar \
--name=product-service \
--package-name=se.magnus.microservices.core.product \
--groupId=se.magnus.microservices.core.product \
--dependencies=actuator,webflux \
--version=1.0.0-SNAPSHOT \
product-service
```

想自己建这 4 个项目，可运行 `$BOOK_HOME/Chapter03/1-spring-init/create-projects.bash`：

```bash
mkdir some-temp-folder
cd some-temp-folder
$BOOK_HOME/Chapter03/1-spring-init/create-projects.bash
```

得到的文件结构：

```
microservices/
├── product-composite-service
├── product-service
├── recommendation-service
└── review-service
```

> [!tip] 更多 CLI 用法
> `spring help init` 看帮助；`spring init --list` 看**可添加的依赖列表**。

Spring Initializr 生成的文件（p467，图 3.2）：Gradle 若干文件 + 一个 `.gitignore` + 三个 Spring Boot 文件：

| 文件 | 说明 |
|---|---|
| `ProductServiceApplication.java` | 主应用类 |
| `application.properties` | 空的属性文件 |
| `ProductServiceApplicationTests.java` | 用 JUnit 跑测试的类 |

```java
package se.magnus.microservices.core.product;
@SpringBootApplication
public class ProductServiceApplication {
   public static void main(String[] args) {
      SpringApplication.run(ProductServiceApplication.class, args);
   }
}
```

```java
package se.magnus.microservices.core.product;
@SpringBootTest
class ProductServiceApplicationTests {
   @Test
   void contextLoads() {
   }
}
```

> [!note] `@SpringBootTest` 会**以与 `@SpringBootApplication` 相同的方式初始化应用**——即在测试执行前通过**组件扫描与自动配置**搭好 Spring application context。

**`build.gradle`（最关键的 Gradle 文件）**（p468）：

```groovy
plugins {
    id 'org.springframework.boot' version '2.5.2'
    id 'io.spring.dependency-management' version '1.0.11.RELEASE'
    id 'java'
}
```

| plugin | 作用 |
|---|---|
| `java` | 给项目加上 Java 编译器 |
| `org.springframework.boot` + `io.spring.dependency-management` | 二者协同确保 **Gradle 构建出 fat JAR**，且**不需要给 Spring Boot starter 依赖显式写版本号**——版本由 `org.springframework.boot` 插件的版本（**2.5.2**）隐含决定 |

```groovy
group = 'se.magnus.microservices.composite.product'
version = '1.0.0-SNAPSHOT'
sourceCompatibility = '1.8'
repositories {
    mavenCentral()
}
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-actuator'
    implementation 'org.springframework.boot:spring-boot-starter-webflux'
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
    testImplementation 'io.projectreactor:reactor-test'
}
test {
    useJUnitPlatform()
}
```

单独构建每个微服务：

```bash
cd microservices/product-composite-service; ./gradlew build; cd -; \
cd microservices/product-service;           ./gradlew build; cd -; \
cd microservices/recommendation-service;    ./gradlew build; cd -; \
cd microservices/review-service;            ./gradlew build; cd -; 
```

> [!tip] 不需要安装 Gradle！
> 用 **Spring Initializr 生成的 `gradlew` 可执行文件**即可。**首次运行 `gradlew` 时会自动下载 Gradle**；版本由 `gradle/wrapper/gradle-wrapper.properties` 里的 **`distributionUrl`** 决定。

##### 3.3.2 Setting up multi-project builds in Gradle（p469）

为**用一条命令构建所有微服务**，配置 Gradle 多项目构建，4 步：

**1. 创建 `settings.gradle`**：

```bash
cat <<EOF > settings.gradle
include ':microservices:product-service'
include ':microservices:review-service'
include ':microservices:recommendation-service'
include ':microservices:product-composite-service'
EOF
```

**2. 从其中一个项目复制 Gradle 可执行文件到顶层复用**：

```bash
cp -r microservices/product-service/gradle .
cp microservices/product-service/gradlew .
cp microservices/product-service/gradlew.bat .
cp microservices/product-service/.gitignore .
```

**3. 各子项目里生成的 Gradle 可执行文件不再需要，删掉**：

```bash
find microservices -depth -name "gradle" -exec rm -rfv "{}" \; 
find microservices -depth -name "gradlew*" -exec rm -fv "{}" \; 
```

**4. 一条命令构建全部**：

```bash
./gradlew build
```

（也可直接 `cd $BOOK_HOME/Chapter03/1-spring-init && ./gradlew build`）

> [!warning] DevOps 视角的权衡（p471 边栏，值得记住）
> 从 DevOps 角度，**多项目构建（multi-project）未必是首选**：为了让**每个微服务拥有自己的构建与发布周期**，更可能希望**给每个微服务项目单独搭一条 build pipeline**。但**本书为了能用一条命令构建和部署整个系统景观**，采用多项目设置。

#### 3.4 Adding RESTful APIs（p471）

最终成果在 **`$BOOK_HOME/Chapter03/2-basic-rest-services`**。
先加两个**共享项目**（`api` 与 `util`），再实现 RESTful API。

##### 3.4.1 Adding an API and a util project（p471）

1. **api 项目**：用 **Java interface 描述 RESTful API**、用 **model 类**描述请求/响应数据，并定义若干 **exception 类**描述 API 可能返回的错误类型。
   - 作者观点：**用 Java interface 而不是直接在 Java class 里描述 API，是把 API 定义与实现分离的好办法**；第 5 章会进一步往这些 interface 里加 API 信息以暴露成 **OpenAPI 规范**。

> [!question] 把一组微服务的 API 定义放在公共 API module 里，是好实践吗？（p472 边栏）
> **有争议**。可能**在微服务之间引入不期望的依赖**，导致**单体化特征**（开发流程更复杂、更慢）。
> 作者认为：**对属于同一交付组织的微服务**（即发布受同一组织治理——类比 DDD 里**放在同一个 bounded context** 的微服务）**是好选择**：正如第 1 章所讨论，**同一限界上下文内的微服务其 API 定义本就基于共同的信息模型**，所以放在同一 API module 里**不会增加不期望的依赖**。
> 从 DevOps 角度，**更好的做法是每个项目各自一条 pipeline，并对 api/util 项目做版本化依赖**，让每个微服务**自选使用哪个版本**。但本书为简化构建部署步骤，把 `api`/`util` 纳入多项目构建。

2. **util 项目**：放**被多个微服务共享的 helper 类**，例如**以统一方式处理错误**。

###### The API project（p472）

- api 项目**打包为 library**，即**没有自己的 main application class**。
- **Spring Initializr 不支持创建 library 项目**，必须**手工从零创建**。源码在 `$BOOK_HOME/Chapter03/2-basic-rest-services/api`。
- library 项目结构与应用项目相同，**只是没有 main application class**，`build.gradle` 有小差异：**`org.springframework.boot` 插件被替换成 implementation platform 段**：

```groovy
ext {
    springBootVersion = '2.5.2'
}
dependencies {
    implementation platform("org.springframework.boot:spring-boot-dependencies:${springBootVersion}")
```

> [!note] 这样做的效果：**保留 Spring Boot 的依赖管理**，同时**把构建步骤中的 fat JAR 换成「只包含项目自身 class 与属性文件的普通 JAR」**。

api 项目的 Java 文件：

```
$BOOK_HOME/Chapter03/2-basic-rest-services/api/src/main/java/se/magnus/api/core
├── product
│   ├── Product.java
│   └── ProductService.java
├── recommendation
│   ├── Recommendation.java
│   └── RecommendationService.java
└── review
    ├── Review.java
    └── ReviewService.java
```

三个核心微服务结构非常相似，只讲 product：

```java
package se.magnus.api.core.product;

public interface ProductService {
    @GetMapping(
        value    = "/product/{productId}",
        produces = "application/json")
     Product getProduct(@PathVariable int productId);
}
```

要点：

- product service **只暴露一个 API 方法** `getProduct()`（第 6 章会扩展）；
- `@GetMapping` 映射到 **HTTP GET**，指定 **URL 路径 `/product/{productId}`** 与**响应格式 JSON**；
- **`{productId}`** 部分映射到名为 `productId` 的 **path variable**；
- 方法参数用 **`@PathVariable`** 标注 → HTTP 请求里的值被映射到该参数。例如 **HTTP GET `/product/123` → `getProduct()` 被调用且 `productId=123`**。

**model 类 `Product.java`**（省略构造器与 getter）——**plain POJO**：

```java
public class Product {
  private final int productId;
  private final String name;
  private final int weight;
  private final String serviceAddress;
}
```

> [!note] 这类 POJO 也称 **DTO（Data Transfer Object）**——用于在 API 实现与调用方之间传输数据。第 6 章会看另一种 POJO：**描述数据如何存进数据库的 entity 对象**。

api 项目还包含异常类 **`InvalidInputException`** 与 **`NotFoundException`**。

###### The util project（p474）

源码在 `$BOOK_HOME/Chapter03/2-basic-rest-services/util`，包含三个工具类：

| 类 | 作用 |
|---|---|
| **`GlobalControllerExceptionHandler`** | 全局 REST controller 异常处理器 |
| **`HttpErrorInfo`** | HTTP 错误信息载体 |
| **`ServiceUtil`** | **找出微服务所用的 hostname、IP 地址与端口** |

- `GlobalControllerExceptionHandler` 与 `HttpErrorInfo` 是**可复用的工具类**，用来**把 Java 异常映射成恰当的 HTTP 状态码**（见后面 Adding error handling）。
- **`ServiceUtil` 的主要目的**：暴露方法 **`getServiceAddress()`**，微服务用它拿到**自己的 hostname、IP 与端口**（即 3.2.2 的 `serviceAddress` 属性）。

##### 3.4.2 Implementing our API（p475）

以 product-service 为例，7 步：

**1. 在 `build.gradle` 里把 api 与 util 加为依赖**：

```groovy
dependencies {
   implementation project(':api')
   implementation project(':util')
```

**2. 为了让 Spring Boot 自动配置能发现 api/util 项目里的 Spring Bean，给主应用类加 `@ComponentScan`**（p475）：

```java
@SpringBootApplication
@ComponentScan("se.magnus")
public class ProductServiceApplication {
```

**3. 创建服务实现 `ProductServiceImpl.java`**，实现 api 项目里的 `ProductService` 接口，并用 `@RestController` 标注：

```java
package se.magnus.microservices.core.product.services;

@RestController
public class ProductServiceImpl implements ProductService {
}
```

**4. 注入 `ServiceUtil`**：

```java
private final ServiceUtil serviceUtil;
@Autowired
public ProductServiceImpl(ServiceUtil serviceUtil) {
    this.serviceUtil = serviceUtil;
}
```

**5. 实现 API**（覆盖 `getProduct()`）：

```java
@Override
public Product getProduct(int productId) {
 return new Product(productId, "name-" + productId, 123, serviceUtil.getServiceAddress());
}
```

> [!note] 因为**还没用数据库**，这里**直接基于 productId 返回一个硬编码响应**，外加 `ServiceUtil` 提供的 service address。

**6. 运行时属性（端口 + 日志级别）写进 `application.yml`**（p476）：

```yaml
server.port: 7001
logging:
  level:
    root: INFO
    se.magnus.microservices: DEBUG
```

> [!note] Spring Initializr 生成的空 `application.properties` **已被替换成 YAML 文件 `application.yml`**——**YAML 对分组相关属性支持更好**（上面的 log level 设置就是例子）。

**7. 单独试跑 product service**（p477）：

```bash
cd $BOOK_HOME/Chapter03/2-basic-rest-services
./gradlew build
java -jar microservices/product-service/build/libs/*.jar &
# 等待终端打印启动完成（图 3.4）
curl http://localhost:7001/product/123
# 停止
kill $(jobs -p)
```

> [!warning] Spring Boot v2.5.0 起的 fat JAR 变化（p478 边栏）
> 从 **Spring Boot v2.5.0** 开始，`./gradlew build` 会生成**两个 jar**：普通 jar + **一个只含编译出的 class 文件的 plain jar**。因为不需要 plain jar，作者**禁用了它的创建**，这样才能用通配符 `*.jar` 引用普通 jar：
> ```groovy
> jar {
>     enabled = false
> }
> ```
> 详见 https://docs.spring.io/spring-boot/docs/2.5.2/gradle-plugin/reference/htmlsingle/#packaging-executable.and-plain-archives

#### 3.5 Adding a composite microservice（p478）

- composite 服务的实现**分成两部分**：
  - **integration component**（处理发往核心服务的出站 HTTP 请求）；
  - **composite service 实现本身**。
- **这样划分的主要原因**：**简化自动化单元与集成测试**——**把 integration component 换成 mock，就能隔离测试服务实现**。

> [!tip] 伏笔（p478 边栏）
> 这种职责划分**也让后面引入熔断器（circuit breaker）更容易**。

完整实现在 Java 包 **`se.magnus.microservices.composite.product.services`**。

##### 3.5.1 API classes（p479）

```
$BOOK_HOME/Chapter03/2-basic-rest-services/api
└── src/main/java/se/magnus/api/composite
    └── product
        ├── ProductAggregate.java
        ├── ProductCompositeService.java
        ├── RecommendationSummary.java
        ├── ReviewSummary.java
        └── ServiceAddresses.java
```

```java
package se.magnus.api.composite.product;

public interface ProductCompositeService {
    @GetMapping(
        value    = "/product-composite/{productId}",
        produces = "application/json")
    ProductAggregate getProduct(@PathVariable int productId);
}
```

```java
package se.magnus.api.composite.product;

public class ProductAggregate {
    private final int productId;
    private final String name;
    private final int weight;
    private final List<RecommendationSummary> recommendations;
    private final List<ReviewSummary> reviews;
    private final ServiceAddresses serviceAddresses;
}
```

##### 3.5.2 Properties（p480）

**为避免把核心服务地址硬编码进源码**，composite 用属性文件保存：

```yaml
server.port: 7000
app:
  product-service:
    host: localhost
    port: 7001
  recommendation-service:
    host: localhost
    port: 7002
  review-service:
    host: localhost
    port: 7003
```

> [!note] 这份配置后面**会被服务发现机制替换**。

##### 3.5.3 Integration component（p480）

```java
package se.magnus.microservices.composite.product.services;

@Component
public class ProductCompositeIntegration implements ProductService, RecommendationService, ReviewService {
```

- 用 Spring Framework 的 helper 类 **`RestTemplate`** 执行实际的 HTTP 请求。
- 注入前需要先配置（在主应用类 `ProductCompositeServiceApplication.java` 里）：

```java
@Bean
RestTemplate restTemplate() {
   return new RestTemplate();
}
```

> [!note] `RestTemplate` 高度可配置，但**先保留默认值**。

**1. 构造器注入对象与配置值**（p481）：

```java
private final RestTemplate restTemplate;
private final ObjectMapper mapper;
private final String productServiceUrl;
private final String recommendationServiceUrl;
private final String reviewServiceUrl;

@Autowired
public ProductCompositeIntegration(
  RestTemplate restTemplate,
  ObjectMapper mapper,
  @Value("${app.product-service.host}") String productServiceHost,
  @Value("${app.product-service.port}") int productServicePort,
  @Value("${app.recommendation-service.host}") String recommendationServiceHost,
  @Value("${app.recommendation-service.port}") int recommendationServicePort,
  @Value("${app.review-service.host}") String reviewServiceHost,
  @Value("${app.review-service.port}") int reviewServicePort
)
```

> [!note] 为什么这里用 `RestTemplate` 而不是第 2 章介绍的响应式 `WebClient`？（p481 边栏）
> **用 `WebClient` 会要求所有用到它的源码也必须是响应式的**，包括 **api 项目里的 RESTful API 声明**和 **composite 微服务里的源码**。**第 7 章**会讲如何改成响应式编程模型，其中一步就是**用 `WebClient` 替换 `RestTemplate`**。在学习响应式之前，先用 `RestTemplate`。

**2. 构造器体**：保存注入对象并拼 URL（p482）：

```java
{
  this.restTemplate = restTemplate;
  this.mapper = mapper;
  productServiceUrl = "http://" + productServiceHost + ":" + productServicePort + "/product/";
  recommendationServiceUrl = "http://" + recommendationServiceHost + ":" + recommendationServicePort + "/recommendation?productId=";
  reviewServiceUrl = "http://" + reviewServiceHost + ":" + reviewServicePort + "/review?productId=";
}
```

**3. 用 `RestTemplate` 实现三个核心服务的 API 方法**（p482–483）：

```java
public Product getProduct(int productId) {
 String url = productServiceUrl + productId;
 Product product = restTemplate.getForObject(url, Product.class);
 return product;
}

public List<Recommendation> getRecommendations(int productId) {
    String url = recommendationServiceUrl + productId;
    List<Recommendation> recommendations = restTemplate.exchange(url, GET, null,
        new ParameterizedTypeReference<List<Recommendation>>() {}).getBody();
    return recommendations;
}

public List<Review> getReviews(int productId) {
    String url = reviewServiceUrl + productId;
    List<Review> reviews = restTemplate.exchange(url, GET, null,
        new ParameterizedTypeReference<List<Review>>() {}).getBody();
    return reviews;
}
```

> [!warning] 易错点：`getForObject()` vs `exchange()`（p483，**必考**）
> - `getProduct()` 用**简单的 `getForObject()`**，通过指定 `Product.class` 让 `RestTemplate` 把 JSON 响应映射成 `Product` 对象。
> - `getRecommendations()` / `getReviews()` 必须用**更高级的 `exchange()`**。原因：`RestTemplate` 的自动 JSON→model 映射**无法处理泛型列表**——**`List<Recommendation>` 与 `List<Review>` 在运行时不保留泛型类型信息（类型擦除）**，所以无法用 `getForObject()` 声明「我期望一个泛型列表」。
> - 解决办法：用 Spring Framework 的 helper 类 **`ParameterizedTypeReference`**——**它专门设计来在运行时持有类型信息**，让 `RestTemplate` 知道该把 JSON 映射成什么类。**而要用这个 helper 类，就必须用较繁琐的 `exchange()` 而非 `getForObject()`。**

##### 3.5.4 Composite API implementation（p484）

```java
package se.magnus.microservices.composite.product.services;

@RestController
public class ProductCompositeServiceImpl implements ProductCompositeService {

private final ServiceUtil serviceUtil;
private ProductCompositeIntegration integration;

@Autowired
public ProductCompositeServiceImpl(ServiceUtil serviceUtil, ProductCompositeIntegration integration) {
    this.serviceUtil = serviceUtil;
    this.integration = integration;
}

@Override
public ProductAggregate getProduct(int productId) {
  Product product = integration.getProduct(productId);
  List<Recommendation> recommendations = integration.getRecommendations(productId);
  List<Review> reviews = integration.getReviews(productId);
  return createProductAggregate(product, recommendations, reviews, serviceUtil.getServiceAddress());
}
```

- helper 方法 `createProductAggregate()` 根据三个调用结果创建 `ProductAggregate` 响应对象（实现较长且不重要，书中省略，见源码）。

> [!question] 为什么不单独加一层业务逻辑层？（p485 边栏）
> 有人认为应为业务逻辑加单独一层，以**把业务逻辑与协议相关代码分离**，更易测试与复用。**本书为免示例过于复杂，没有单独的 business logic 层，微服务直接在 `@RestController` 组件里实现业务逻辑。**

#### 3.6 Adding error handling（p485）

- 在**大量微服务用同步 API（HTTP + JSON）互相通信**的景观里，**以结构化、深思熟虑的方式处理错误至关重要**；并且**要把协议相关的错误处理（如 HTTP 状态码）与业务逻辑分离**。
- 作者在 util 项目里创建了一组 Java 异常，**API 实现与 API 客户端都用**：最初是 **`InvalidInputException`** 与 **`NotFoundException`**（见 Java 包 `se.magnus.util.exceptions`）。

##### 3.6.1 The global REST controller exception handler（p486）

- util 项目里的 **`GlobalControllerExceptionHandler.java`**，标注 **`@RestControllerAdvice`**。
- **对 API 实现抛出的每个 Java 异常，都有一个异常处理方法把它映射成恰当的 HTTP 响应**（恰当的 HTTP 状态 + 响应体）。

```java
@ResponseStatus(UNPROCESSABLE_ENTITY)
@ExceptionHandler(InvalidInputException.class)
public @ResponseBody HttpErrorInfo handleInvalidInputException(
    ServerHttpRequest request, InvalidInputException ex) {
    return createHttpErrorInfo(UNPROCESSABLE_ENTITY, request, ex);
}
```

| Java 异常 | HTTP 状态码 |
|---|---|
| `InvalidInputException` | **422（UNPROCESSABLE_ENTITY）** |
| `NotFoundException` | **404（NOT_FOUND）** |

> [!note] 只要 REST controller 抛出这些异常，Spring 就会用该工具类创建 HTTP 响应。
> 另：**Spring 自己会在检测到非法请求时返回 400（BAD_REQUEST）**，例如请求里含**非数字的 product ID**（API 声明里 `productId` 是 int）。

##### 3.6.2 Error handling in API implementations（p486）

```java
if (productId < 1) throw new InvalidInputException("Invalid productId: " + productId);
if (productId == 13) throw new NotFoundException("No product found for productId: " + productId);
```

> [!note] 因为**当前没有数据库**，只能**模拟**何时抛 `NotFoundException`（约定 `productId == 13` 时抛）。

##### 3.6.3 Error handling in the API client（p487）

integration component **做反向映射**：**422 → `InvalidInputException`，404 → `NotFoundException`**：

```java
catch (HttpClientErrorException ex) {
    switch (ex.getStatusCode()) {
    case NOT_FOUND:
        throw new NotFoundException(getErrorMessage(ex));
    case UNPROCESSABLE_ENTITY:
        throw new InvalidInputException(getErrorMessage(ex));
    default:
        LOG.warn("Got an unexpected HTTP error: {}, will rethrow it", ex.getStatusCode());
        LOG.warn("Error body: {}", ex.getResponseBodyAsString());
        throw ex;
    }
}
```

> [!tip] 降级策略（p487）
> `getRecommendations()` 与 `getReviews()` 的错误处理**更宽松——best-effort（尽力而为）**：**只要拿到了 product 信息，即使拿不到 recommendations 或 reviews 也认为 OK**，只是**往日志里写一条 warning**。

#### 3.7 Testing APIs manually（p488）

**1. 构建并把微服务作为后台进程启动**：

```bash
cd $BOOK_HOME/Chapter03/2-basic-rest-services/
./gradlew build

java -jar microservices/product-composite-service/build/libs/*.jar &
java -jar microservices/product-service/build/libs/*.jar &
java -jar microservices/recommendation-service/build/libs/*.jar &
java -jar microservices/review-service/build/libs/*.jar &
```

**2. 用 curl 调 composite API**：

```bash
curl http://localhost:7000/product-composite/1
# 用 jq 美化输出
curl http://localhost:7000/product-composite/1 -s | jq .
```

**3. 验证错误处理**（p489–490）：

```bash
# 不存在的 productId (13) → 404 Not Found
curl http://localhost:7000/product-composite/13 -i
# productId 113 → 不返回 recommendations
curl http://localhost:7000/product-composite/113 -s | jq .
# productId 213 → 不返回 reviews
curl http://localhost:7000/product-composite/213 -s | jq .
# 越界 productId (-1) → 422 Unprocessable Entity
curl http://localhost:7000/product-composite/-1 -i
# 非数字 productId → 400 Bad Request
curl http://localhost:7000/product-composite/invalidProductId -i
```

**4. 关停**：

```bash
kill $(jobs -p)
```

> [!info] 建议复习原书图表：第 490 页 - 图 3.9 / 第 491 页 - 图 3.10、3.11
> 用 IDE 的 **Spring Boot Dashboard** 一键启停微服务：**Visual Studio Code**、**Spring Tool Suite**、**IntelliJ IDEA Ultimate Edition** 都支持。

> [!note] 这些手工测试**很耗时，显然需要自动化**——接下来两节做这件事。

#### 3.8 Adding automated microservice tests in isolation（p492）

- 目前**没什么业务逻辑可测，所以不需要写单元测试**；重点是**测试微服务暴露的 API**——即**在集成测试里带着内嵌 web server 启动它们，然后用测试客户端发 HTTP 请求并校验响应**。
- **Spring WebFlux 自带测试客户端 `WebTestClient`**，提供 **fluent API** 发请求并对结果做断言。

两个测试：

| 测试 | 断言 |
|---|---|
| ① 传一个**已存在** product 的 productId | HTTP **200**；JSON 里含请求的 productId、**1 条 recommendation、1 条 review** |
| ② 传一个**缺失**的 productId | HTTP **404**；JSON 里含相关错误信息 |

```java
@Autowired
private WebTestClient client;

@Test
void getProductById() {
  client.get()
    .uri("/product-composite/" + PRODUCT_ID_OK)
    .accept(APPLICATION_JSON_UTF8)
    .exchange()
    .expectStatus().isOk()
    .expectHeader().contentType(APPLICATION_JSON_UTF8)
    .expectBody()
    .jsonPath("$.productId").isEqualTo(PRODUCT_ID_OK)
    .jsonPath("$.recommendations.length()").isEqualTo(1)
    .jsonPath("$.reviews.length()").isEqualTo(1);
}
```

```java
@Test
public void getProductNotFound() {
  client.get()
    .uri("/product-composite/" + PRODUCT_ID_NOT_FOUND)
    .accept(APPLICATION_JSON_UTF8)
    .exchange()
    .expectStatus().isNotFound()
    .expectHeader().contentType(APPLICATION_JSON_UTF8)
    .expectBody()
    .jsonPath("$.path").isEqualTo("/product-composite/" + PRODUCT_ID_NOT_FOUND)
    .jsonPath("$.message").isEqualTo("NOT FOUND: " + PRODUCT_ID_NOT_FOUND);
}
```

**为了隔离测试 composite API，需要 mock 它的依赖**——即 integration component 发往另外三个微服务的请求。用 **Mockito**：

```java
private static final int PRODUCT_ID_OK = 1;
private static final int PRODUCT_ID_NOT_FOUND = 2;
private static final int PRODUCT_ID_INVALID = 3;

@MockBean
private ProductCompositeIntegration compositeIntegration;

@BeforeEach
void setUp() {
  when(compositeIntegration.getProduct(PRODUCT_ID_OK)).
    thenReturn(new Product(PRODUCT_ID_OK, "name", 1, "mock-address"));
  when(compositeIntegration.getRecommendations(PRODUCT_ID_OK)).
    thenReturn(singletonList(new Recommendation(PRODUCT_ID_OK, 1, "author", 1, "content", "mock address")));
  when(compositeIntegration.getReviews(PRODUCT_ID_OK)).
    thenReturn(singletonList(new Review(PRODUCT_ID_OK, 1, "author", "subject", "content", "mock address")));
  when(compositeIntegration.getProduct(PRODUCT_ID_NOT_FOUND)).
    thenThrow(new NotFoundException("NOT FOUND: " + PRODUCT_ID_NOT_FOUND));
  when(compositeIntegration.getProduct(PRODUCT_ID_INVALID)).
    thenThrow(new InvalidInputException("INVALID: " + PRODUCT_ID_INVALID));
}
```

- 三个常量：`PRODUCT_ID_OK=1`、`PRODUCT_ID_NOT_FOUND=2`、`PRODUCT_ID_INVALID=3`；
- **`@MockBean`** 让 Mockito 为 `ProductCompositeIntegration` 建立 mock。

> [!note] 三个核心微服务的集成测试**类似但更简单——不需要 mock 任何东西**（源码在各微服务的 test 目录）。

**运行测试**：

```bash
./gradlew build   # 构建时自动跑测试
./gradlew test    # 只跑测试，不做其余构建步骤
```

#### 3.9 Adding semi-automated tests of a microservice landscape（p495）

- 用**纯 Java + JUnit + Gradle** 对**每个微服务隔离地**跑单元/集成测试在开发期非常有用，但**到了运维侧就不够了**：还需要**自动验证一组协作微服务在运行时确实交付了预期行为**。
- 作者写了一个简单的 **bash 脚本**，通过**调用微服务暴露的 RESTful API** 来验证已部署的系统景观；基于 **curl**，并用 **jq** 校验返回码与部分 JSON 响应。脚本内含两个 helper 函数 **`assertCurl()`** 与 **`assertEqual()`**，使测试代码紧凑易读。

```bash
# 正常请求：期望 200，且返回 1 个 productId、3 条 recommendations、3 条 reviews
assertCurl 200 "curl http://$HOST:${PORT}/product-composite/1 -s"
assertEqual 1 $(echo $RESPONSE | jq .productId)
assertEqual 3 $(echo $RESPONSE | jq ".recommendations | length")
assertEqual 3 $(echo $RESPONSE | jq ".reviews | length")

# 查不存在的产品 → 404
assertCurl 404 "curl http://$HOST:${PORT}/product-composite/13 -s" 
```

> [!warning] 数量不一致（标注）
> **3.8 节**隔离测试的断言是 **1 条 recommendation + 1 条 review**（因为用 Mockito mock 返回 `singletonList`）；**3.9 节**景观脚本的断言是 **3 条 recommendations + 3 条 reviews**（真实微服务返回）。**两者不是同一个数据集**，不要混为一谈。

测试脚本 **`test-em-all.bash`** 实现了 3.7 节的手工测试，位于顶层目录 `$BOOK_HOME/Chapter03/2-basic-rest-services`。**后续章节会不断扩展它**。

**试跑**：

```bash
cd $BOOK_HOME/Chapter03/2-basic-rest-services
java -jar microservices/product-composite-service/build/libs/*.jar & 
java -jar microservices/product-service/build/libs/*.jar &
java -jar microservices/recommendation-service/build/libs/*.jar &
java -jar microservices/review-service/build/libs/*.jar &
# 等全部启动后
./test-em-all.bash
# 收尾
kill $(jobs -p)
```

> [!note] 第 20 章会讲**互补技术**：用监控工具**持续监控**已部署微服务的状态，并在**采集到的指标超过配置阈值（如 CPU/内存过度使用）时告警**。

#### 3.10 Summary（p497）

- 认识了全书的微服务景观；学会**用 Spring Initializr 为每个微服务创建骨架项目**。
- 用 **Spring WebFlux** 为三个核心服务加 API；实现了 **composite 服务**，用三个核心服务的 API 聚合出信息视图。
- composite 服务用 **Spring Framework 的 `RestTemplate`** 对核心服务暴露的 API 发 HTTP 请求。
- 加了错误处理逻辑后，对微服务景观跑了手工测试。
- 最后学会**为「隔离的微服务」与「协作成一体的系统景观」分别加测试**：用 **Mockito** mock 掉 composite 对核心服务的依赖以提供受控隔离；用 **Bash 脚本 + curl** 测试整个系统景观。
- 下一章进入 **Docker 与容器**，其中会学到**如何用 Docker 全自动地测试一组协作微服务**。

#### 3.11 Questions（p498）

1. 用 **`spring init`**（Spring Initializr CLI）创建新 Spring Boot 项目时，**列出可用依赖**的命令是什么？
2. **如何让 Gradle 用一条命令构建多个相关项目**？
3. **`@PathVariable`** 与 **`@RequestParam`** 注解分别用来做什么？
4. 在 API 实现类里，**如何把协议相关的错误处理与业务逻辑分离**？
5. **Mockito** 用来做什么？

### 第 4 章 Deploying Our Microservices Using Docker（p499）

> [!tip] 本章定位
> 把第 3 章的 4 个微服务**装进容器**。学完本章后：**一条命令**就能把整个微服务景观以 Docker 容器方式启动、**跑完全自动测试**、再**拆除且不留痕迹**——**除 Docker 引擎外不需要任何其他基础设施**。
> 关键知识点：**Java 在容器里的 CPU/内存限制（Java 10 是个分水岭）**、**Spring profile 隔离 Docker 配置**、**fat JAR 分层 + multi-stage Dockerfile**、**docker-compose 管理景观**、**测试脚本集成**。

> [!warning] 不替代单测
> 这种测试**不能取代**针对单个微服务的自动化单元与集成测试——**它们一如既往地重要**。
> **生产环境需要容器编排器（如 Kubernetes）**，本书后面讲。

#### 4.1 Technical requirements（p500）

- 源码在 **`$BOOK_HOME/Chapter04`**。
- 想看「加 Docker 支持改了什么」，用 diff 工具比较 **`$BOOK_HOME/Chapter03/2-basic-rest-services`** 与 **`$BOOK_HOME/Chapter04`**。

#### 4.2 Introduction to Docker（p500）

- 回顾第 2 章：Docker 在 **2013** 年让「容器作为虚拟机的轻量替代」流行。**容器其实是 Linux 主机里的进程**，用 **Linux namespaces** 做隔离，用 **Linux cgroups** 限制 CPU/内存。
- 与用 **hypervisor** 在每台 VM 里跑**一整个操作系统副本**的虚拟机相比，**容器开销只是 VM 的零头** → **启动快得多、占用小得多**。
- 代价：**容器被认为不如虚拟机安全。**

> [!info] 建议复习原书图表：第 501 页 - 图 4.1（Virtual machines versus containers）
> 同一台服务器**能跑的容器数量远多于虚拟机**，主要收益是**容器不需要运行自己的操作系统实例**。

##### 4.2.1 Running our first Docker commands（p501）

```bash
docker run -it --rm ubuntu
```

- 基于 **Ubuntu 官方 Docker 镜像的最新版**创建一个跑 Ubuntu 的容器。
- **`-it`**：可以用终端与容器交互；
- **`--rm`**：**退出终端会话后即删除容器**；否则容器会**以 Exited 状态留在 Docker 引擎里**。

> [!note] 首次使用**不是自己构建的**镜像时，Docker 会从 **Docker registry** 下载，**默认是 Docker Hub**（https://hub.docker.com）。**首次下载耗时较长，但之后该镜像的容器几秒就能启动**。

进入容器后可试：

```bash
cat /etc/os-release | grep 'VERSION='
exit
# 验证容器已不存在（-a 才能看到已停止的容器；不带 -a 只显示运行中的）
docker ps -a
```

CentOS 版：

```bash
docker run --rm -it centos
cat /etc/redhat-release
exit
```

> [!tip] 一键清空所有容器（p503 边栏）
> ```bash
> docker rm -f $(docker ps -aq)
> ```
> - **`docker rm -f`**：**停止并移除**指定 container ID 的容器；
> - **`docker ps -aq`**：列出 Docker 引擎里**所有运行中与已停止**容器的 ID（**`-q`** 让输出只含 container ID）。

#### 4.3 Challenges with running Java in Docker（p503）

- 历史上 **Java 不太擅长遵守 Docker 容器设置的内存与 CPU 限制**。
- **Java 官方 Docker 镜像来自 OpenJDK 项目**（https://hub.docker.com/_/openjdk/）。本书改用 **AdoptOpenJDK 项目**的镜像——**包含相同的 OpenJDK 二进制**，但**提供了更贴合需求的镜像变体**。
- 本节用**含完整 JDK** 的镜像（便于跑 `jshell`）；**真正打包微服务时**用**基于 JRE 的更紧凑镜像**（只含运行时所需的 Java 工具）。

**老版本 Java 的问题**：不遵守用 **Linux cgroups** 给容器设定的配额，**直接忽略这些设置**——

| 资源 | 错误行为 | 后果 |
|---|---|---|
| **内存** | JVM **按 Docker 主机的全部可用内存**分配，而不是按容器可用内存 | 试图**分配超过允许的内存**时，**容器被主机以 "out of memory" 错误杀掉** |
| **CPU** | 按**主机的总 CPU 核数**分配线程池等 CPU 相关资源，而不是容器的可用核数 | 线程池过大 |

- **Java SE 9** 提供了**对容器 CPU/内存约束的初步支持**，**Java SE 10 大幅改进**。

**测试环境**：MacBook Pro 上的虚拟机里跑 Docker 引擎作为 **Docker host**，配置为 **12 CPU 核 + 16 GB 内存**。

##### 4.3.1 Limiting available CPUs（p504）

**不加任何约束**，看 Java 认为有多少可用处理器（把 Java 语句发给 CLI 工具 `jshell`）：

```bash
echo 'Runtime.getRuntime().availableProcessors()' | docker run --rm -i adoptopenjdk:16 jshell -q
```

→ 响应 **12 核**（与 Docker host 的 12 核一致）。

**限制容器只能用 3 核**（`--cpus 3`）：

```bash
echo 'Runtime.getRuntime().availableProcessors()' | docker run --rm -i --cpus=3 adoptopenjdk:16 jshell -q
```

→ JVM 响应 **`Runtime.getRuntime().availableProcessors()$1 ==> 3`**。

> [!abstract] 结论
> **Java SE 16 遵守容器设置**，因此**能正确配置线程池等 CPU 相关资源**。

##### 4.3.2 Limiting available memory（p505）

问 JVM 它认为自己**最大能分配多大的堆**——用 **`-XX:+PrintFlagsFinal`** 拿额外运行时信息，再用 `grep` 过滤 `MaxHeapSize`：

```bash
docker run -it --rm adoptopenjdk:16 java -XX:+PrintFlagsFinal | grep "size_t MaxHeapSize"
```

- Docker host 有 **16 GB** 内存 → 响应 **4,198,498,304 bytes**。
- 规则：**不设 JVM 内存约束（即不用 `-Xmx`）时，Java 会把容器可用内存的 **1/4** 分配给堆**。
  - 4,198,498,304 / 1024² = **4004 MB** ≈ 预期的 4 GB。

**把容器限制为 1 GB**（`-m=1024M`）：

```bash
docker run -it --rm -m=1024M adoptopenjdk:16 java -XX:+PrintFlagsFinal | grep "size_t MaxHeapSize"
```

→ 响应 **268,435,456 bytes** = **256 MB**（正好是 1 GB 的 1/4）。

**自己指定堆上限**（`-Xmx600m`，容器 1 GB）：

```bash
docker run -it --rm -m=1024M adoptopenjdk:16 java -Xmx600m -XX:+PrintFlagsFinal -version | grep "size_t MaxHeapSize"
```

→ 响应 **629,145,600 bytes** = 600 × 1024² = **600 MB**。

> [!note] 原文排版说明
> 书中算式写作 `10242`，实为 **`1024²`** 的排版/识别失真。本笔记按 **1024²** 理解。

**"out of memory" 验证**（p506）：容器给 1 GB → 最大堆 256 MB。

```bash
# 分配 100 MB 字节数组 → OK
echo 'new byte[100_000_000]' | docker run -i --rm -m=1024M adoptopenjdk:16 jshell -q
# → $1 ==>，成功

# 分配 500 MB（超过最大堆）→ 立刻失败
echo 'new byte[500_000_000]' | docker run -i --rm -m=1024M adoptopenjdk:16 jshell -q
# → Exception java.lang.OutOfMemoryError: Java heap space
```

> [!note] 100 MB 那个例子 `jshell` 什么都没打印，是因为**1 亿个全零字节太多，不便打印**（p506 边栏）。

#### 4.4 Using Docker with one microservice（p506）

- 跑容器前要先**打包成 Docker 镜像** → 需要 **Dockerfile**。
- 还需要 **Docker 专属配置**：容器里的微服务**有自己的 IP、hostname、端口**，与「跑在同一主机上」时配置不同。

| 场景 | 差异 |
|---|---|
| **跑在 Docker 里** | **不再有端口冲突** → **所有微服务都可以用默认端口 8080**；但**不能用 `localhost` 访问其他微服务** |

**解决办法：Spring profiles**（p507）。第 3 章起一直用**默认 Spring profile**（本地无 Docker 运行）；现在新建一个名为 **`docker`** 的 profile 用于容器运行。

> [!note] **运行在容器里不会影响微服务源码，只影响其配置！**
> **Spring profiles** 用来指定**环境专属配置**（此处即「仅在 Docker 容器里运行时才用」的配置；其他例子还有 dev/test/prod 专属配置）。**profile 里的值覆盖 default profile 的值**。**用 YAML 文件时，多个 Spring profile 可以放在同一个文件里，用 `---` 分隔。**

##### 4.4.1 Changes in source code（p507）

**`application.yml` 末尾加 docker profile**：

```yaml
---
spring.config.activate.on-profile: docker
server.port: 8080
```

**简单版 Dockerfile**（第 2 章的样子，p508）：

```dockerfile
FROM openjdk:16
EXPOSE 8080
ADD ./build/libs/*.jar app.jar
ENTRYPOINT ["java","-jar","/app.jar"]
```

要点：基于 **OpenJDK 官方镜像 v16**；**暴露 8080 给其他 Docker 容器**；fat-jar 从 Gradle 构建目录 `build/libs` 加入镜像；启动命令 `java -jar /app.jar`。

**这个简单做法有 3 个缺点**（p508）：

1. **用了完整的 Java SE 16 JDK**（含编译器等开发工具）→ **镜像不必要地大**，且**从安全角度不想往镜像里塞多余工具**。更想要 **Java SE 16 JRE 基础镜像**（只含运行 Java 程序所需的程序和库）。**但 OpenJDK 项目不提供 Java SE 16 JRE 的 Docker 镜像。**
2. **容器启动时解包 fat-jar 耗时** → 更好的是**在构建镜像时就解包**。
3. **fat-jar 非常大（约 20 MB）** → 开发期频繁改代码时，**Docker 分层构建利用率很差**：**镜像按层构建**，会得到**一个非常大的层，每次都要整体替换**，即使**只改了一个 Java 类**。

> [!tip] 分层优化原则（p509）
> **把内容分成不同层：不常变的文件放第一层，最常变的文件放最后一层。**这样能**很好利用 Docker 的层缓存**——改应用代码时，**前面稳定的层直接从缓存取而不重建** → **镜像构建更快**。

**关于缺少 JRE 镜像**：**AdoptOpenJDK**（https://adoptopenjdk.net）是最广泛使用的替代项目之一，**2020 年 6 月决定加入 Eclipse Foundation**。它**同时提供完整 JDK 版与精简 JRE 版**镜像。

**关于 fat-jar 分层**：**Spring Boot v2.3.0** 解决了这个问题——**可以把 fat-jar 内容解到若干文件夹**。默认生成 4 个文件夹：

| # | 文件夹 | 内容 |
|---|---|---|
| 1 | **`dependencies`** | 所有依赖（jar 文件） |
| 2 | **`spring-boot-loader`** | 知道如何启动 Spring Boot 应用的 Spring Boot 类 |
| 3 | **`snapshot-dependencies`** | snapshot 依赖（如果有） |
| 4 | **`application`** | 应用自身的 class 文件与资源 |

**Spring Boot 文档建议按上述顺序，每个文件夹建一个 Docker 层。**

**最终的多阶段 Dockerfile**（p509–510）：

```dockerfile
FROM adoptopenjdk:16_36-jre-hotspot as builder
WORKDIR extracted
ADD ./build/libs/*.jar app.jar
RUN java -Djarmode=layertools -jar app.jar extract

FROM adoptopenjdk:16_36-jre-hotspot
WORKDIR application
COPY --from=builder extracted/dependencies/ ./
COPY --from=builder extracted/spring-boot-loader/ ./
COPY --from=builder extracted/snapshot-dependencies/ ./
COPY --from=builder extracted/application/ ./
EXPOSE 8080
ENTRYPOINT ["java", "org.springframework.boot.loader.JarLauncher"]
```

**multi-stage build 5 步解读**（p510）：

1. **第一阶段** `FROM adoptopenjdk:16_36-jre-hotspot as builder`——用 **AdoptOpenJDK 镜像**，含 **Java SE JRE v16_36**；阶段命名为 **`builder`**。
2. builder 阶段**设工作目录为 `extracted`**，并把 Gradle 构建目录 `build/libs` 里的 fat-jar 加进去。
3. builder 阶段执行 **`java -Djarmode=layertools -jar app.jar extract`**，把 fat-jar **解包到自己的工作目录 `extracted`**。
4. **最终阶段** `FROM adoptopenjdk:16_36-jre-hotspot`——**与第一阶段相同的基础镜像**，工作目录为 **`application`**，**逐个文件夹**把 builder 阶段的解包文件复制进来 → **每个文件夹一层**。**`--from=builder`** 指示 Docker 从 builder 阶段的文件系统取文件。
5. 暴露端口 **8080**，并告诉 Docker **启动 exploded 格式微服务要运行哪个 Java 类**：**`org.springframework.boot.loader.JarLauncher`**。

> [!abstract] multi-stage 的价值
> **所有打包逻辑都在 Dockerfile 里处理，同时把最终镜像体积压到最小。**

##### 4.4.2 Building a Docker image（p511）

```bash
cd $BOOK_HOME/Chapter04
./gradlew :microservices:product-service:build
# fat-jar 在 build/libs：
ls -l microservices/product-service/build/libs

cd microservices/product-service
docker build -t product-service .
```

> [!note] 为什么不用普通的 `build`
> 只想构建 **product-service 以及它依赖的项目（api 与 util）**，所以用 **`./gradlew :microservices:product-service:build`**，而不是构建所有微服务的普通 `build`。

> [!note] JAR 文件**接近 20 MB**——难怪叫 **fat-jar**！想看内容：`unzip -l microservices/product-service/build/libs/product-service-1.0.0-SNAPSHOT.jar`。

验证镜像：

```bash
docker images | grep product-service
```

##### 4.4.3 Starting up the service（p512）

```bash
docker run --rm -p8080:8080 -e "SPRING_PROFILES_ACTIVE=docker" product-service
```

| 部分 | 含义 |
|---|---|
| `docker run` | 启动容器并**在终端显示日志**；**容器运行期间终端被占用** |
| `--rm` | **用 Ctrl+C 停止后 Docker 自动清理容器** |
| **`-p8080:8080`** | 把**容器的 8080** 映射到 **Docker host 的 8080**，使外部可以调用。**Docker Desktop for Mac** 跑在本地 Linux 虚拟机里，端口还会**再转发到 macOS 的 localhost**。**注意：Docker host 上一个特定端口只能被一个容器映射！** |
| **`-e "SPRING_PROFILES_ACTIVE=docker"`** | 给容器设环境变量。**`SPRING_PROFILES_ACTIVE`** 用来告诉 Spring 使用哪些 profile |
| `product-service` | 上面构建的镜像名 |

启动后从日志确认三件事（p513，图 4.9）：

- **`The following profiles are active: docker`** —— profile 生效；
- **`Netty started on port(s): 8080`** —— 端口正确；
- **`Started ProductServiceApplication`** —— 可以接请求了。

另开一个终端测试：

```bash
curl localhost:8080/product/3
```

响应里出现 **`"serviceAddress":"9dc086e4a88b/172.17.0.2:8080"`**：

- **端口 8080** 符合预期；
- **IP `172.17.0.2`** 是 **Docker 内部网络分配给容器的 IP**；
- **hostname `9dc086e4a88b`** —— 用 `docker ps` 查会发现**它就是容器的 ID**。

> [!tip] 这条很实用：**hostname = container ID**，所以看到 `serviceAddress` 就知道**到底哪个容器响应了你的请求**。

##### 4.4.4 Running the container detached（p514）

```bash
docker run -d -p8080:8080 -e "SPRING_PROFILES_ACTIVE=docker" --name my-prd-srv product-service
```

- **`-d`**：后台运行，**不锁终端**；
- **`--name my-prd-srv`**：给容器起名（**可选**，不指定 Docker 会生成；**但自己命名后发命令更方便**）；
- **`--rm` 不再需要**——因为会**显式停止并移除**容器。

看日志：

```bash
docker logs my-prd-srv -f
```

| 选项 | 作用 |
|---|---|
| **`-f`** | **follow** 日志——当前日志输出完后**不结束命令，继续等待新输出** |
| **`--tail 0`** | 若不想看到大量旧日志，**只看新日志** |
| **`--since 5m`** | 只看**最多 5 分钟前**的日志（也可给绝对时间戳） |

停止并移除：

```bash
docker rm -f my-prd-srv
```

> [!note] **`-f` 强制移除**，即使容器正在运行——**Docker 会先自动停止再移除**。

#### 4.5 Managing a landscape of microservices using Docker Compose（p515）

##### 4.5.1 Changes in the source code（p515）

- 需要 **`docker-compose.yml`** 描述要管理的微服务；
- 需要**为其余微服务各建 Dockerfile**，并**各加一个 Docker 专属 Spring profile**。
  - **四个微服务各有一个 Dockerfile，内容都一样**（同 4.4.1 的最终版）。
  - **三个核心服务**（product / recommendation / review）的 **docker profile 相同**：只指定**容器里用默认端口 8080**。
  - **product-composite-service 更复杂**——它需要知道**去哪找核心服务**：
    - 跑在 localhost 时：用 **localhost + 各自端口 7001–7003**；
    - 跑在 Docker 时：**每个服务有自己的 hostname，但端口都是 8080**。

**`product-composite-service` 的 docker profile（p516）**：

```yaml
---
spring.config.activate.on-profile: docker
server.port: 8080
app:
  product-service:
    host: product
    port: 8080
  recommendation-service:
    host: recommendation
    port: 8080
  review-service:
    host: review
    port: 8080
```

> [!question] hostname `product` / `recommendation` / `review` 从哪来？
> **来自 `docker-compose.yml` 里定义的服务名**——`$BOOK_HOME/Chapter04/docker-compose.yml`（p516–517）：

```yaml
version: '2.1'
services:
  product:
    build: microservices/product-service
    mem_limit: 512m
    environment:
      - SPRING_PROFILES_ACTIVE=docker
  recommendation:
    build: microservices/recommendation-service
    mem_limit: 512m
    environment:
      - SPRING_PROFILES_ACTIVE=docker
  review:
    build: microservices/review-service
    mem_limit: 512m
    environment:
      - SPRING_PROFILES_ACTIVE=docker
  product-composite:
    build: microservices/product-composite-service
    mem_limit: 512m
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=docker
```

每个微服务指定 4 项：

| 项 | 说明 |
|---|---|
| **微服务名** | **同时也是该容器在 Docker 内部网络里的 hostname** |
| **`build`** | 指定**用哪个 Dockerfile** 构建镜像 |
| **`mem_limit: 512m`** | **内存上限 512 MB**。本书范围内对所有微服务都够用；**本章其实可以设更低**，但**后续章节不断增加能力后内存需求会上升** |
| **`environment`** | 容器环境变量——此处用来**指定 Spring profile** |

**只有 product-composite 指定了端口映射**（暴露到 Docker 外部）；**其余微服务从外部不可访问**。

> [!note] 第 10 章（Spring Cloud Gateway 边缘服务器）与第 11 章（保护 API 访问）会进一步讲**如何锁定并保护外部访问**。

##### 4.5.2 Starting up the microservice landscape（p518）

```bash
cd $BOOK_HOME/Chapter04
./gradlew build
docker-compose build

# 验证镜像
docker images | grep chapter04

# 启动（-d 后台）
docker-compose up -d

# 跟踪启动日志
docker-compose logs -f
```

等四个微服务都报告启动完成后测试（**端口从 7000 变成 8080**）：

```bash
curl localhost:8080/product-composite/123 -s | jq .
```

> [!tip] `docker-compose logs` 与 `docker logs` 一样支持 **`-f` 与 `--tail`**；
> 还能**限制只看某组容器的日志**——把容器名加在 `logs` 后面，例如 **`docker-compose logs -f product review`**。**每条日志都会带上产生它的容器名前缀！**

响应体里的 **`serviceAddresses`** 会显示**每个 Docker 容器被分配的 hostname 与 IP 地址**（图 4.16）。

拆除：

```bash
docker-compose down
```

#### 4.6 Automating tests of cooperating microservices（p521）

把 Docker Compose **集成进 `test-em-all.bash`**：脚本**自动启动景观 → 跑全部测试 → 拆除且不留痕迹**。脚本在 **`$BOOK_HOME/Chapter04/test-em-all.bash`**。

**1. 若调用时带 `start` 参数，则重启容器**：

```bash
if [[ $@ == *"start"* ]]
then
    echo "Restarting the test environment..."
    echo "$ docker-compose down --remove-orphans"
    docker-compose down --remove-orphans
    echo "$ docker-compose up -d"
    docker-compose up -d
fi
```

**2. 等待 product-composite 服务返回 OK**：

```bash
waitForService http://$HOST:${PORT}/product-composite/1
```

```bash
function testUrl() {
    url=$@
    if curl $url -ks -f -o /dev/null
    then
          return 0
    else
          return 1
    fi;
}

function waitForService() {
    url=$@
    echo -n "Wait for: $url... "
    n=0
    until testUrl $url
    do
        n=$((n + 1))
        if [[ $n == 100 ]]
        then
            echo " Give up"
            exit 1
        else
            sleep 3
            echo -n ", retry #$n "
        fi
    done
    echo "DONE, continues..."
}
```

> [!note] `waitForService` 用 **curl 反复请求**给定 URL，**每次尝试间隔 3 秒**，**最多 100 次**（约 5 分钟）后放弃并**以失败退出脚本**。

**3. 跑完测试后，若调用时带 `stop` 参数则拆除**：

```bash
if [[ $@ == *"stop"* ]]
then
    echo "We are done, stopping the test environment..."
    echo "$ docker-compose down"
    docker-compose down
fi
```

**4. 默认端口**从 **7000**（不用 Docker 时）改为 **8080**（Docker 容器用）。

> [!warning] 重要行为（p522）
> **如果有测试失败，脚本不会拆除景观**——它**直接停住，把景观留着以便排查错误！**

**跑一遍**：

```bash
./test-em-all.bash start stop
```

#### 4.7 Troubleshooting a test run（p524）

若 `./test-em-all.bash start stop` 失败，按以下步骤定位并修复后继续：

**1. 检查微服务状态**：

```bash
docker-compose ps
```

全部 up 且 healthy 时输出如图 4.18。

**2. 若有微服务状态不是 `Up`，看它的日志**：

```bash
docker-compose logs product
```

> [!note] 本章的微服务太简单，不容易产生错误日志；书中给的是**第 6 章 product 微服务**的示例错误日志（p524，图 4.19）——从日志能清楚看出 **product 微服务连不上它的 MongoDB**。因为**数据库也是同一个 Docker Compose 文件管理的容器**，所以**同样可以用 `docker-compose logs` 查数据库出了什么问题**。

| 情形 | 命令 |
|---|---|
| 重启失败的容器 | **`docker-compose restart product`** |
| 容器因崩溃而缺失，重新拉起 | **`docker-compose up -d --scale product=1`** |
| 日志显示 **Docker 磁盘空间不足** | **`docker system prune -f --volumes`**（回收空间） |

**3. 全部 up 且 healthy 后，不带启动参数再跑一次脚本**（不再启动微服务）：

```bash
./test-em-all.bash
```

**4. 测试结束后记得拆除**：

```bash
docker-compose down
```

> [!tip] 一条命令走完「从源码构建运行时制品 + 构建 Docker 镜像 + 在 Docker 里跑全部测试」（p525）
> ```bash
> ./gradlew clean build && docker-compose build && ./test-em-all.bash start stop
> ```
> **在 push 新代码到 Git 仓库之前做一次自检，或作为 build server 里 build pipeline 的一步，都非常合适。**

#### 4.8 Summary（p526）

- Docker 可以**极大简化一组协作微服务的测试**。
- **Java SE 自 v10 起遵守**我们给容器设的 **CPU 与内存使用上限约束**。
- **让基于 Java 的微服务跑成 Docker 容器所需改动极小**；**多亏 Spring profiles，在 Docker 里运行微服务无需改动任何源码**（只改配置）。
- **Docker Compose** 让我们**用单条命令管理一组协作微服务**——**既可手工，更好的是与 `test-em-all.bash` 集成后自动执行**。
- 下一章：**用 OpenAPI/Swagger 描述给 API 加文档**。

#### 4.9 Questions（p526）

1. **虚拟机**与 **Docker 容器**的主要区别是什么？
2. Docker 中 **namespaces** 与 **cgroups** 的作用是什么？
3. 一个**不遵守容器最大内存设置**、分配了超过允许内存的 Java 应用，会发生什么？
4. 如何**让一个基于 Spring 的应用跑成 Docker 容器且不需要修改源码**？
5. **下面这段 Docker Compose 配置为什么不行？**

```yaml
  review:
    build: microservices/review-service
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=docker
  product-composite:
    build: microservices/product-composite-service
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=docker
```

> [!note] 答案要点（对照 4.4.3 的提醒）
> **Docker host 上的同一个端口只能被一个容器映射**——`review` 与 `product-composite` **都把容器 8080 映射到 host 的 8080**，第二个会**因端口占用而启动失败**。

### 第 5 章 Adding an API Description Using OpenAPI（p527）

> [!tip] 本章定位
> 用 **springdoc-openapi** 为 **product-composite-service 暴露的外部 API** 生成 **OpenAPI 文档**，并把 **Swagger UI viewer** 嵌进微服务——**既能看文档，也能直接发请求试 API**。

#### 5.1 Technical requirements（p528）

- 源码在 **`$BOOK_HOME/Chapter05`**。
- 想看「加 OpenAPI 文档改了什么」，diff 比较 **`$BOOK_HOME/Chapter04`** 与 **`$BOOK_HOME/Chapter05`**。

#### 5.2 Introduction to using springdoc-openapi（p528）

- springdoc-openapi 让 **API 文档与实现 API 的源码放在一起**：它**在运行时通过检查代码里的 Java 注解即时生成 API 文档**。
- 作者强调这一点很重要：**如果 API 文档与 Java 源码在不同生命周期里维护，它们随时间必然分叉**，而且**往往比预期来得更快**。
- **接口与实现要分离**：文档应该加到**描述 API 的 Java interface** 上，**不是**实现它的 **Java class** 上。
- 为便于更新文档里的**文本部分**（如较长描述），**把描述放进属性文件**而不是直接写在 Java 代码里。
- springdoc-openapi 还带**内嵌的 API viewer：Swagger UI**。本章会配置 product-composite-service 暴露它。

> [!note] SpringFox → springdoc-openapi（p529 边栏）
> 在 springdoc-openapi 出现之前，另一个开源项目 **SpringFox**（http://springfox.github.io/springfox/）提供类似功能。**近年来 SpringFox 不再积极维护**，springdoc-openapi 应运而生。迁移指南：https://springdoc.org/#migrating-from-springfox

> [!warning] 生产环境不要直接暴露 Swagger UI（p529 边栏，**重要**）
> Swagger UI 在**开发与测试阶段非常有用**，但**出于安全原因，生产环境的 API 通常不对外暴露它**。
> 常见做法：**API 通过 API Gateway 对外暴露**；如今**多数 API Gateway 产品支持基于 OpenAPI 文档暴露 API 文档**。所以**不暴露 Swagger UI，而是把 springdoc-openapi 生成的 OpenAPI 文档导出到 API Gateway**，由后者**以安全的方式发布文档**。
> 若 API 面向第三方开发者，可建 **developer portal**（含文档与工具，用于自助注册等）；**Swagger UI 可用于 developer portal**，让开发者**读文档并用测试实例试 API**。

> [!note] 第 11 章会讲**用 OAuth 2.1 锁定 API 访问**，以及**如何配置 Swagger UI 组件去获取 OAuth 2.1 access token** 并在用户通过 Swagger UI 试 API 时使用它们。

> [!info] 建议复习原书图表：第 530 页 - 图 5.1（Swagger UI example）
> Swagger UI 的外观示例（部分细节被 "…" 替换，本章后面会回到这些细节）。

> [!warning] 属性文件的生命周期（p530 边栏）
> 如果把文档的一部分放进了属性文件以简化更新，**这些属性文件必须与源码处于同一生命周期、同一版本控制之下**；否则**有与实践分叉（过时）的风险**。

#### 5.3 Adding springdoc-openapi to the source code（p531）

要改**两个项目**：

| 项目 | 要做的改动 |
|---|---|
| **product-composite-service** | 在 Java 应用类 **`ProductCompositeServiceApplication`** 里**配置 springdoc-openapi**，并**描述 API 的通用信息** |
| **api** | 给 Java interface **`ProductCompositeService`** 加注解，**描述每个 RESTful 服务及其操作**。此阶段只有**一个 RESTful 服务、一个操作**：接受 **HTTP GET `/product-composite/{productId}`**，用于请求某个产品的 composite 信息 |

**描述 API 操作的实际文本**放在 **product-composite-service 项目的默认属性文件 `application.yml`** 里。

##### 5.3.1 Adding dependencies to the Gradle build files（p531）

springdoc-openapi 分为若干模块：

| 项目 | 依赖 | 说明 |
|---|---|---|
| **api** | `implementation 'org.springdoc:springdoc-openapi-common:1.5.9'` | 只需要**含注解的模块** |
| **product-composite-service** | `implementation 'org.springdoc:springdoc-openapi-webflux-ui:1.5.9'` | 需要**功能更完整的模块**：**同时含 Swagger UI viewer 与 Spring WebFlux 支持** |

##### 5.3.2 Adding OpenAPI configuration and general API documentation to the ProductCompositeService（p532）

为保持源码紧凑，配置**直接加在应用类 `ProductCompositeServiceApplication.java`** 里（也可放单独的 Spring configuration class）。

**定义一个返回 `OpenAPI` bean 的 Spring Bean**：

```java
@Bean
public OpenAPI getOpenApiDocumentation() {
  return new OpenAPI()
    .info(new Info().title(apiTitle)
      .description(apiDescription)
      .version(apiVersion)
      .contact(new Contact()
        .name(apiContactName)
        .url(apiContactUrl)
        .email(apiContactEmail))
      .termsOfService(apiTermsOfService)
      .license(new License()
        .name(apiLicense)
        .url(apiLicenseUrl)))
    .externalDocs(new ExternalDocumentation()
      .description(apiExternalDocDesc)
      .url(apiExternalDocUrl));
}
```

配置包含的通用描述信息：

- API 的 **name、description、version、contact 信息**；
- **Terms of usage** 与 **license 信息**；
- **外部信息链接**（如果有）。

**这些 `api*` 变量用 Spring `@Value` 从属性文件注入**（p533）：

```java
  @Value("${api.common.version}")         String apiVersion;
  @Value("${api.common.title}")           String apiTitle;
  @Value("${api.common.description}")     String apiDescription;
  @Value("${api.common.termsOfService}")  String apiTermsOfService;
  @Value("${api.common.license}")         String apiLicense;
  @Value("${api.common.licenseUrl}")      String apiLicenseUrl;
  @Value("${api.common.externalDocDesc}") String apiExternalDocDesc;
  @Value("${api.common.externalDocUrl}")  String apiExternalDocUrl;
  @Value("${api.common.contact.name}")    String apiContactName;
  @Value("${api.common.contact.url}")     String apiContactUrl;
  @Value("${api.common.contact.email}")   String apiContactEmail;
```

**实际值写在 `application.yml`**（p533）：

```yaml
api:
  common:
    version: 1.0.0
    title: Sample API
    description: Description of the API...
    termsOfService: MY TERMS OF SERVICE
    license: MY LICENSE
    licenseUrl: MY LICENSE URL
    externalDocDesc: MY WIKI PAGE
    externalDocUrl: MY WIKI URL
    contact:
      name: NAME OF CONTACT
      url: URL TO CONTACT
      email: contact@mail.com
```

**springdoc-openapi 自身的配置**（p533）：

```yaml
springdoc:
  swagger-ui.path: /openapi/swagger-ui.html
  api-docs.path: /openapi/v3/api-docs
  packagesToScan: se.magnus.microservices.composite.product
  pathsToMatch: /**
```

| 参数 | 目的 |
|---|---|
| **`springdoc.swagger-ui.path`** / **`springdoc.api-docs.path`** | 指定**内嵌 Swagger UI viewer 使用的 URL 都在 `/openapi` 路径下**。本书后面**在前面加不同类型的边缘服务器并处理安全挑战时，这会简化边缘服务器的配置**。相关章节：第 10 章（Spring Cloud Gateway）、第 11 章（保护 API 访问）、第 17 章（用 K8s 特性替换 Spring Cloud Gateway）、第 18 章（用 Istio Ingress Gateway 替换 K8s Ingress controller） |
| **`springdoc.packagesToScan`** / **`springdoc.pathsToMatch`** | 控制 **springdoc-openapi 在代码库里搜索注解的范围**。**能给的范围越窄，扫描越快** |

##### 5.3.3 Adding API-specific documentation to the ProductCompositeService interface（p534）

- 给 **api 项目里 `ProductCompositeService.java` 的 Java interface 声明**加 **`@Tag`** 注解；
- 给**每个 RESTful 操作**加 **`@Operation`** 注解 + 对应的 Java 方法上加 **`@ApiResponse`** 注解，**描述该操作及其预期响应**（**成功与错误响应都描述**）。

**springdoc-openapi 除了在运行时读这些注解，还会检查 Spring 注解**（如 `@GetMapping`）以了解**操作接受什么输入参数、成功响应长什么样**；为了理解**潜在错误响应的结构**，它会找 **`@RestControllerAdvice` 与 `@ExceptionHandler` 注解**——第 3 章在 util 项目里加的 **`GlobalControllerExceptionHandler.java`** 就是用 **`@RestControllerAdvice`** 标注的。

> [!note] 该异常处理器负责 **404（NOT_FOUND）** 与 **422（UNPROCESSABLE_ENTITY）** 错误。为了让 springdoc-openapi **也能正确记录 Spring WebFlux 在发现请求参数不正确时产生的 400（BAD_REQUEST）错误**，作者**在 `GlobalControllerExceptionHandler.java` 里又加了一个处理 400 的 `@ExceptionHandler`**。（p535）

**资源级（=Java interface 声明）文档**：

```java
@Tag(name = "ProductComposite", description = "REST API for composite product information.")
public interface ProductCompositeService {
```

**操作级文档**（p535）——**实际文本抽到属性文件**，注解里只放**属性占位符** `${name-of-the-property}`，**springdoc-openapi 运行时据此从属性文件查实际文本**：

```java
@Operation( 
  summary = "${api.product-composite.get-composite-product.description}",
  description = "${api.product-composite.get-composite-product.notes}")
@ApiResponses(value = {
  @ApiResponse(responseCode = "200", description = "${api.responseCodes.ok.description}"),
  @ApiResponse(responseCode = "400", description = "${api.responseCodes.badRequest.description}"),
  @ApiResponse(responseCode = "404", description = "${api.responseCodes.notFound.description}"),
  @ApiResponse(responseCode = "422", description = "${api.responseCodes.unprocessableEntity.description}")
})
@GetMapping(
  value = "/product-composite/{productId}",
  produces = "application/json")
ProductAggregate getProduct(@PathVariable int productId);
```

springdoc-openapi 能从中提取：

- 该操作**接受对 `/product-composite/{productId}` 的 HTTP GET 请求**，URL 最后一段 `{productId}` 作为**请求输入参数**；
- **成功响应**会产生**与 Java 类 `ProductAggregate` 对应的 JSON 结构**；
- **出错时**返回 **400 / 404 / 422** 之一，**响应体里带错误信息**（由 util 项目里 `GlobalControllerExceptionHandler.java` 的 `@ExceptionHandler` 描述）。

> [!tip] 关键差异（p536）
> **`@Operation` 与 `@ApiResponse` 注解里可以直接用属性占位符，不需要 Spring 的 `@Value` 注解。**（对比 5.3.2 里 OpenAPI bean 的 `api*` 变量，那些**是**用 `@Value` 注入的。）

**属性文件里的实际值**（p536–537）：

```yaml
api:
  responseCodes:
    ok.description: OK
    badRequest.description: Bad Request, invalid format of the request. See response message for more information
    notFound.description: Not found, the specified id does not exist
    unprocessableEntity.description: Unprocessable entity, input parameters caused the processing to fail. See response message for more information
  product-composite:
    get-composite-product:
      description: Returns a composite view of the specified product id
      notes: |
        # Normal response
        If the requested product id is found the method will return information regarding:
        1. Base product information
        1. Reviews
        1. Recommendations
        1. Service Addresses\n(technical information regarding the addresses of the microservices that created the response)

        # Expected partial and error responses
        In the following cases, only a partial response be created (used to simplify testing of error conditions)
        ## Product id 113
        200 - Ok, but no recommendations will be returned
        ## Product id 213
        200 - Ok, but no reviews will be returned
        ## Non-numerical product id
        400 - A **Bad Request** error will be returned
        ## Product id 13
        404 - A **Not Found** error will be returned
        ## Negative product ids
        422 - An **Unprocessable Entity** error will be returned
```

要点：

- 占位符 **`${api.responseCodes.ok.description}`** → **`OK`**。注意 YAML 属性文件的**层级结构**（`api:` → `responseCodes:` → `ok.description: OK`）。
- **多行值以 `|` 开头**（如 `api.product-composite.get-composite-product.notes`）。**springdoc-openapi 支持用 Markdown 语法提供多行描述。**

> [!note] YAML 规范见 https://yaml.org/spec/1.2/spec.html

> [!warning] 原文小问题（标注）
> 1. `notes` 属性名在**注解里**是 `${api.product-composite.get-composite-product.notes}`，但 p537 边栏把它写成 **`api.get-composite-product.description.notes`**（少了 `product-composite` 层级）——**以注解与 yml 为准**。
> 2. p541 提到 "the Markdown syntax from the notes field in the **`@ApiOperation`** annotation"，而实际代码用的是 **`@Operation`**（`io.swagger.v3.oas.annotations.Operation`）。**`@ApiOperation` 是旧版 Swagger 注解名，疑为笔误。**

#### 5.4 Building and starting the microservice landscape（p538）

```bash
cd $BOOK_HOME/Chapter05
./gradlew build && docker-compose build && docker-compose up -d
```

> [!warning] 常见错误：端口 8080 已被占用（p538）
> ```
> ERROR: for product-composite Cannot start service product-composite: driver failed programming external connectivity on endpoint chapter05_product-composite_1 (...): Bind for 0.0.0.0:8080 failed: port is already allocated
> ```
> 多半是**忘了把上一章的微服务景观拆掉**。先查正在运行的容器名：
> ```bash
> docker ps --format {{.Names}}
> ```
> 若输出里出现**其他章节**的容器（如 `chapter04_*`），**要跳到那一章的源码目录去拆**：
> ```bash
> cd ../Chapter04
> docker-compose down
> cd ../Chapter05
> docker-compose up -d
> ```
> 注意：**只有缺失的那个容器（product-composite）会被启动**，因为其他的已经启动成功了（`Starting chapter05_product-composite_1 ... done`）。

等景观起来并验证：

```bash
./test-em-all.bash
```

#### 5.5 Trying out the OpenAPI documentation（p539）

浏览器打开 **http://localhost:8080/openapi/swagger-ui.html**（图 5.2）：

1. **通用信息**（springdoc-openapi 的 OpenAPI bean 里指定的）+ 一个指向**实际 OpenAPI 文档**的链接 **`/openapi/v3/api-docs`**（即 http://localhost:8080/openapi/v3/api-docs）；
2. **API 资源列表**——此处是 **ProductComposite** API；
3. 页面底部有 **schemas** 区段，可查看 API 用到的结构。

> [!note] 那个 `/openapi/v3/api-docs` 链接**正是可以导出到 API Gateway 的 OpenAPI 文档**（见 5.2 节边栏）。

继续：

1. 点 **ProductComposite** 资源展开 → 该资源上的操作列表（**只有一个**：`/product-composite/{productId}`）；
2. 点它展开 → 看到**在 `ProductCompositeService` Java interface 里指定的操作文档**（图 5.3）：
   - **操作的一行描述**；
   - **详情区段**，含**支持的输入参数**——注意 **`notes` 字段里的 Markdown 语法被漂亮地渲染了**；
3. 往下滚 → **预期响应及其结构的文档**：
   - 正常 **200（OK）** 响应（图 5.4）；
   - 我们定义的各种 **4xx 错误响应**（图 5.5）——**每个已文档化的潜在错误响应都能看到其含义与响应体结构**；
4. 滚回参数描述处，有 **Try it out** 按钮：填参数值 → 点 **Execute** 发请求。例如填 **productId = 123** → 得到 **200（OK）** 与熟悉的 JSON 结构（图 5.6）；
5. 输入非法值如 **-1** → 得到 **422** 与对应的 JSON 错误描述（图 5.7），其中 `message` 字段清楚指出问题：**`"Invalid productid: -1"`**。

> [!tip] 不想用 Swagger UI 也能复现调用
> 从 **Responses 区段**复制对应的 **curl 命令**到终端执行即可：
> ```bash
> curl -X GET "http://localhost:8080/product-composite/123" -H "accept: application/json"
> ```

#### 5.6 Summary（p546）

- **良好的 API 文档对其被接受至关重要**；**OpenAPI** 是记录 RESTful 服务最常用的规范之一。
- **springdoc-openapi** 通过**检查 Spring WebFlux 与 Swagger 注解**，**在运行时即时生成**基于 OpenAPI 的 API 文档。
- **API 的文本描述可以从 Java 源码的注解里抽出来放进属性文件**，便于编辑。
- springdoc-openapi **可配置为把内嵌的 Swagger UI viewer 带进微服务**——**读文档与在 viewer 里试 API 都变得非常容易**。
- 下一章：**给微服务加持久化**（把数据存进数据库），并**加更多 API 以便创建和删除数据**。

#### 5.7 Questions（p546）

1. **springdoc-openapi 如何帮我们为 RESTful 服务创建 API 文档？**
2. springdoc-openapi **支持哪种 API 文档规范**？
3. **springdoc-openapi 的 OpenAPI bean** 的作用是什么？
4. 举出几个 **springdoc-openapi 在运行时读取以即时生成 API 文档的注解**。
5. YAML 文件里的 **`": |"`** 是什么意思？
6. **如何在不再用 Swagger UI viewer 的情况下，重复一次通过 viewer 发出的 API 调用？**

### 第 6 章 Adding Persistence（p547）

> [!tip] 本章定位
> 给核心微服务加**持久化层**：
> - **product / recommendation** → **Spring Data for MongoDB**
> - **review** → **Spring Data JPA**（访问 **MySQL**）
>
> 同时给 REST API 加 **create / delete 操作**（原来只有 read）；数据库**同样以 Docker 容器运行、由 Docker Compose 管理**。

#### 6.1 Technical requirements（p548）

- 源码在 **`$BOOK_HOME/Chapter06`**；diff 比较 **`$BOOK_HOME/Chapter05`** 与 **`$BOOK_HOME/Chapter06`**。
- **手工访问数据库**用各数据库 Docker 镜像自带的 CLI 工具；并且在 Docker Compose 里**暴露标准端口**——**MySQL 3306、MongoDB 27017**——这样**也能用你喜欢的图形化数据库工具像访问本地库一样访问**。

#### 6.2 Chapter objectives（p548）

> [!info] 建议复习原书图表：第 549 页 - 图 6.1（The microservice landscape we're aiming for）
> 目标分层：
> | 层 | 职责 |
> |---|---|
> | **Protocol layer** | 处理**协议相关逻辑**。**非常薄**——只由 **api 项目里的 `@RestController` 注解**与 **util 项目里公共的 `GlobalControllerExceptionHandler`** 组成 |
> | **Service layer** | 每个微服务的**主要功能**都在这里 |
> | **Integration layer**（仅 product-composite） | 处理与三个核心微服务的通信 |
> | **Persistence layer**（仅核心微服务） | 与各自数据库通信 |

本章结束后可以这样访问数据：

```bash
# MongoDB
docker-compose exec mongodb mongo product-db --quiet --eval "db.products.find()"
# MySQL
docker-compose exec mysql mysql -uuser -p review-db -e "select * from reviews"
```

#### 6.3 Adding a persistence layer to the core microservices（p551）

- 除 Spring Data 外还用 **MapStruct**（Java bean 映射工具）——**便于在 Spring Data entity 对象与 API model 类之间转换**。详见 http://mapstruct.org/。
- 步骤：加依赖 → 定义 entity 类与 repository。
- **entity 类与 repository 放在各自的 `persistence` 包**里，例如 product 微服务是 **`se.magnus.microservices.core.product.persistence`**。

##### 6.3.1 Adding dependencies（p551）

**MapStruct v1.3.1**：

```groovy
ext {
  mapstructVersion = "1.3.1"
}
implementation "org.mapstruct:mapstruct:${mapstructVersion}"
// MapStruct 在编译期通过处理注解生成映射实现，所以还需要 annotationProcessor：
annotationProcessor "org.mapstruct:mapstruct-processor:${mapstructVersion}"
testAnnotationProcessor "org.mapstruct:mapstruct-processor:${mapstructVersion}"
// 为了让编译期生成在 IntelliJ IDEA 等 IDE 里也能工作：
compileOnly "org.mapstruct:mapstruct-processor:${mapstructVersion}"
```

> [!warning] IntelliJ IDEA 还需手动开启注解处理（p552 边栏）
> 打开 **Preferences → Build, Execution, Deployment | Compiler | Annotation Processors**，勾选 **Enable annotation processing**。

**数据库相关依赖**：

| 微服务 | 依赖 |
|---|---|
| **product / recommendation**（MongoDB） | `implementation 'org.springframework.boot:spring-boot-starter-data-mongodb'` |
| **review**（MySQL） | `implementation 'org.springframework.boot:spring-boot-starter-data-jpa'`<br>`implementation 'mysql:mysql-connector-java'` |

**测试依赖（Testcontainers）**——让自动化集成测试能起真实数据库：

```groovy
// product / recommendation
implementation platform('org.testcontainers:testcontainers-bom:1.15.2')
testImplementation 'org.testcontainers:testcontainers'
testImplementation 'org.testcontainers:junit-jupiter'
testImplementation 'org.testcontainers:mongodb'

// review：最后一行换成 mysql
implementation platform('org.testcontainers:testcontainers-bom:1.15.2')
testImplementation 'org.testcontainers:testcontainers'
testImplementation 'org.testcontainers:junit-jupiter'
testImplementation 'org.testcontainers:mysql'
```

##### 6.3.2 Storing data with entity classes（p552）

- entity 类**与对应的 API model 类字段相似**（见 api 项目的 `se.magnus.api.core` 包），但**多了两个字段：`id` 与 `version`**。

**`id` 字段**（p553）：

- 保存**每个已存实体的数据库标识**，对应关系型数据库里的**主键**。
- **生成唯一值的责任委托给 Spring Data**——Spring Data 可以**再委托给数据库引擎**，或**自己处理**。**无论哪种，应用代码都不用关心唯一 id 怎么来的。**
- **出于安全最佳实践，`id` 不在 API 里暴露。**
- **model 类里用于标识实体的那些字段，在对应 entity 类里会被加上唯一索引**，以保证**业务视角下数据库里的一致性**。

**`version` 字段**（p553）：

- 用于实现**乐观锁（optimistic locking）**——让 Spring Data **验证对数据库中实体的更新不会覆盖一次并发更新**。
- 若**数据库里存的 version 值高于更新请求里的 version 值**，说明**这次更新基于的是过期数据**（自读出以来已被别人改过）→ **Spring Data 会阻止基于过期数据的更新**。
- 因为本章只实现 **create / read / delete** 操作，**`version` 字段不会在 API 里暴露**。

**MongoDB entity —— `ProductEntity`**（p553）：

```java
@Document(collection="products")
public class ProductEntity {
 @Id
 private String id;
 @Version
 private Integer version;
 @Indexed(unique = true)
 private int productId;
 private String name;
 private int weight;
```

- **`@Document(collection = "products")`**：标记为 **MongoDB 用的 entity 类**，映射到名为 **`products`** 的 collection；
- **`@Id` / `@Version`**：标注 Spring Data 使用的 id 与 version 字段；
- **`@Indexed(unique = true)`**：为业务键 **`productId`** 建**唯一索引**。

**MongoDB entity —— `RecommendationEntity`**（p554）：

```java
@Document(collection="recommendations")
@CompoundIndex(name = "prod-rec-id", unique = true, def = "{'productId': 1, 'recommendationId' : 1}")
public class RecommendationEntity {
    @Id
    private String id;
    @Version
    private Integer version;
    private int productId;
    private int recommendationId;
    private String author;
    private int rating;
    private String content;
}
```

> [!note] 用 **`@CompoundIndex`** 为**复合业务键（`productId` + `recommendationId`）**创建**唯一复合索引**。

**JPA entity —— `ReviewEntity`**（p554）：

```java
@Entity
@Table(name = "reviews", indexes = { @Index(name = "reviews_unique_idx", unique = true, columnList = "productId,reviewId") })
public class ReviewEntity {
    @Id @GeneratedValue
    private int id;
    @Version
    private int version;
    private int productId;
    private int reviewId;
    private String author;
    private String subject;
    private String content;
}
```

- **`@Entity` + `@Table`**：标记为 **JPA 用的 entity 类**，映射到 SQL 表 **`reviews`**；
- `@Table` 同时指定**为复合业务键（`productId` + `reviewId`）创建唯一复合索引**；
- **`@GeneratedValue`**：让 **Spring Data JPA 自动生成唯一 id 值**。

##### 6.3.3 Defining repositories in Spring Data（p555）

两个基础接口：

| 基础接口 | 能力 |
|---|---|
| **`CrudRepository`** | 提供对数据库数据做**基本 create / read / update / delete** 的标准方法 |
| **`PagingAndSortingRepository`** | 在 `CrudRepository` 之上**增加分页与排序支持** |

- **Recommendation 与 Review** 用 **`CrudRepository`**；
- **Product** 用 **`PagingAndSortingRepository`**。

还会**加几个按业务键 `productId` 查询的额外方法**——**Spring Data 支持基于方法签名的命名约定定义额外查询方法**（如 `findByProductId(int productId)` 会自动生成查询）。详见 https://docs.spring.io/spring-data/data-commons/docs/current/reference/html/#repositories.query-methods.query-creation

```java
public interface ProductRepository extends PagingAndSortingRepository<ProductEntity, String> {
    Optional<ProductEntity> findByProductId(int productId);
}
```

> [!note] `findByProductId` **可能返回 0 或 1 个** product 实体 → 返回值**包在 `Optional` 里**。

```java
public interface RecommendationRepository extends CrudRepository<RecommendationEntity, String> {
    List<RecommendationEntity> findByProductId(int productId);
}
```

> [!note] 这里可能返回 **0 到多个** → 返回值定义为 **`List`**。

```java
public interface ReviewRepository extends CrudRepository<ReviewEntity, Integer> {
    @Transactional(readOnly = true)
    List<ReviewEntity> findByProductId(int productId);
}
```

> [!warning] 为什么 Review 的 repository 方法要加 `@Transactional(readOnly = true)`（p556）
> 因为 **SQL 数据库是事务性的**，必须为查询方法**指定默认事务类型**（此处是 **read-only**）。MongoDB 版本不需要。

#### 6.4 Writing automated tests that focus on persistence（p557）

需求：**测试开始时启动数据库、结束时拆除**，但**不希望测试等待其他资源启动**（例如运行期才需要的 **Netty** web server）。

Spring Boot 为此提供两个**类级注解**：

| 注解 | 作用 |
|---|---|
| **`@DataMongoTest`** | 测试启动时**启动一个 MongoDB 数据库** |
| **`@DataJpaTest`** | 测试启动时**启动一个 SQL 数据库** |

> [!warning] 必须关闭自动回滚（p557）
> **默认情况下 Spring Boot 会把测试对 SQL 数据库的更新回滚**，以尽量减少对其他测试的负面副作用。**但这个行为会让本章某些测试失败**，所以**用类级注解 `@Transactional(propagation = NOT_SUPPORTED)` 关闭自动回滚**。

##### 6.4.1 Using Testcontainers（p557）

- **Testcontainers**（https://www.testcontainers.org）是一个库，通过**把数据库或消息代理等资源管理器跑成 Docker 容器**来简化自动化集成测试；可配置为**JUnit 测试启动时自动拉起容器、测试完成时拆除**。
- 在既有的 Spring Boot 测试类上启用：加 **`@Testcontainers`**；用 **`@Container`** 声明容器：

```java
@SpringBootTest
@Testcontainers
class SampleTests {
  @Container
  private static MySQLContainer database = new MySQLContainer("mysql:5.7.32");
```

**缺点**：**每个测试类都会用自己的 Docker 容器**。在作者的 Mac 上**拉起一个 MySQL 容器通常要 10 秒左右**，**多个测试类用同类型容器会把这个延迟叠加多次**。

**解决办法：Single Container Pattern**（https://www.testcontainers.org/test_framework_integration/manual_lifecycle_control/#singleton-containers）——**用一个基类只为 MySQL 启动单个 Docker 容器**。Review 微服务的基类 `MySqlTestBase`：

```java
public abstract class MySqlTestBase {
  private static MySQLContainer database = new MySQLContainer("mysql:5.7.32");
  
  static {
    database.start();
  }
  @DynamicPropertySource
  static void databaseProperties(DynamicPropertyRegistry registry) {
    registry.add("spring.datasource.url", database::getJdbcUrl);
    registry.add("spring.datasource.username", database::getUsername);
    registry.add("spring.datasource.password", database::getPassword);
  }
}
```

要点：

- 数据库容器声明方式同上；
- **用 static 块在任何 JUnit 代码被调用之前启动容器**；
- 容器启动后会拿到一些**动态创建的属性**（如用哪个端口）。为把这些属性**注册进 application context**，定义静态方法 `databaseProperties()` 并用 **`@DynamicPropertySource`** 标注，**用来覆盖 application context 里的数据库配置**（例如来自 `application.yml` 的配置）。

> [!note] **MySQL 版本 `5.7.32` 是从 Docker Compose 文件里复制过来的**，以确保**测试与运行用同一个版本**。

测试类继承该基类：

```java
class PersistenceTests extends MySqlTestBase {
class ReviewServiceApplicationTests extends MySqlTestBase { 
```

**product 与 recommendation 用 MongoDB**，对应有基类 **`MongoDbTestBase`**。

> [!warning] 原文表述偏差（标注）
> p559 写 "For the **product and review** microservices, which use MongoDB"——但 **review 用的是 MySQL**（本章开篇已明确：product 与 recommendation 用 MongoDB，review 用 JPA/MySQL）。**疑为笔误，应为 product 与 recommendation。**

**限制 Testcontainers 的日志量**（p559）：Testcontainers 默认日志输出**相当多**。可在 **`src/test/resources`** 放一个 **Logback** 配置文件（Logback 是日志框架 http://logback.qos.ch，通过 `spring-boot-starter-webflux` 依赖被引入）。本章用 **`src/test/resources/logback-test.xml`**：

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<configuration>
    <include resource="org/springframework/boot/logging/logback/defaults.xml"/>
    <include resource="org/springframework/boot/logging/logback/console-appender.xml"/>
    <root level="INFO">
        <appender-ref ref="CONSOLE" />
    </root>
</configuration>
```

- 包含 Spring Boot 提供的两个配置文件以获得默认值，并配置一个**能写日志到 console 的 appender**；
- **把日志输出限制在 INFO 级别**，从而**丢弃 Testcontainers 库产生的 DEBUG 与 TRACE 日志**。

**最后一件要考虑的事**（p560）：用 `@DataMongoTest` / `@DataJpaTest` **而不是** `@SpringBootTest` 时，这两个注解**默认会启动一个嵌入式数据库**。因为我们**要用容器化数据库，必须禁用这一特性**：

```java
// JPA
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
class PersistenceTests extends MySqlTestBase {
```

```java
// MongoDB：用 excludeAutoConfiguration 排除 EmbeddedMongoAutoConfiguration
@DataMongoTest(
  excludeAutoConfiguration = EmbeddedMongoAutoConfiguration.class)
class PersistenceTests extends MongoDbTestBase {
```

##### 6.4.2 Writing persistence tests（p560）

三个核心微服务的持久化测试相似，只讲 product。

**`@BeforeEach` 的 setup 方法**（p560）：清掉历史数据并插入一条供测试使用的基准实体。

```java
@DataMongoTest
class PersistenceTests {
    @Autowired
    private ProductRepository repository;
    private ProductEntity savedEntity;

    @BeforeEach
    void setupDb() {
        repository.deleteAll();
        ProductEntity entity = new ProductEntity(1, "n", 1);
        savedEntity = repository.save(entity);
        assertEqualsProduct(entity, savedEntity);
    }
```

**create 测试**（p561）：

```java
@Test
void create() {
    ProductEntity newEntity = new ProductEntity(2, "n", 2);
    repository.save(newEntity);
    ProductEntity foundEntity = repository.findById(newEntity.getId()).get();
    assertEqualsProduct(newEntity, foundEntity);
    assertEquals(2, repository.count());
}
```

**update 测试**：

```java
@Test
void update() {
    savedEntity.setName("n2");
    repository.save(savedEntity);
    ProductEntity foundEntity = repository.findById(savedEntity.getId()).get();
    assertEquals(1, (long)foundEntity.getVersion());
    assertEquals("n2", foundEntity.getName());
}
```

> [!note] **实体创建时 Spring Data 把 version 设为 0**，所以**更新后期望它是 1**。

**delete 测试**：

```java
@Test
void delete() {
    repository.delete(savedEntity);
    assertFalse(repository.existsById(savedEntity.getId()));
}
```

**read 测试**：

```java
@Test
void getByProductId() {
    Optional<ProductEntity> entity = repository.findByProductId(savedEntity.getProductId());
    assertTrue(entity.isPresent());
    assertEqualsProduct(savedEntity, entity.get());
}
```

**duplicateError 测试（负向）**（p562）：

```java
@Test
void duplicateError() {
  assertThrows(DuplicateKeyException.class, () -> {
    ProductEntity entity = new ProductEntity(savedEntity.getProductId(), "n", 1);
    repository.save(entity);
  });
} 
```

> [!note] 试图存一个**业务键与 setup 已建实体相同**的实体。**若 save 成功，或 save 抛出了非 `DuplicateKeyException` 的异常，测试都会失败。**

**optimisticLockError 测试（作者认为最有意思的一个）**（p562–563）：验证**乐观锁机制确实阻止了对过期数据的更新**。

```java
@Test
void optimisticLockError() {
    // Store the saved entity in two separate entity objects
    ProductEntity entity1 = repository.findById(savedEntity.getId()).get();
    ProductEntity entity2 = repository.findById(savedEntity.getId()).get();

    // Update the entity using the first entity object
    entity1.setName("n1");
    repository.save(entity1);

    //  Update the entity using the second entity object.
    // This should fail since the second entity now holds an old version 
    // number, that is, an Optimistic Lock Error
    assertThrows(OptimisticLockingFailureException.class, () -> {
      entity2.setName("n2");
      repository.save(entity2);
    });

    // Get the updated entity from the database and verify its new state
    ProductEntity updatedEntity = repository.findById(savedEntity.getId()).get();
    assertEquals(1, (int)updatedEntity.getVersion());
    assertEquals("n1", updatedEntity.getName());
}
```

四步解读（p563–564）：

1. **把同一实体读两次**，存进 `entity1` 与 `entity2` 两个变量；
2. 用 `entity1` 更新实体 → **Spring Data 自动把数据库里该实体的 version 加 1**。此时 **`entity2` 就成了过期数据**（它的 version 低于数据库里的值）；
3. 用 `entity2`（过期数据）更新时，**预期失败并抛出 `OptimisticLockingFailureException`**；
4. 最后断言数据库里的实体**反映的是第一次更新**（`name == "n1"`）且 **`version == 1`**——**数据库里只发生了一次更新**。

**paging 测试**（p564）：演示 Spring Data 内置的**排序与分页**支持。

```java
@Test
void paging() {
    repository.deleteAll();
    List<ProductEntity> newProducts = rangeClosed(1001, 1010)
        .mapToObj(i -> new ProductEntity(i, "name " + i, i))
        .collect(Collectors.toList());
    repository.saveAll(newProducts);
    Pageable nextPage = PageRequest.of(0, 4, ASC, "productId");
    nextPage = testNextPage(nextPage, "[1001, 1002, 1003, 1004]", true);
    nextPage = testNextPage(nextPage, "[1005, 1006, 1007, 1008]", true);
    nextPage = testNextPage(nextPage, "[1009, 1010]", false);
}
```

1. 先清数据，插入 **10 条**实体（`productId` 从 **1001 到 1010**）；
2. 创建 **`PageRequest`**——**每页 4 条**，**按 `productId` 升序**；
3. 用 helper 方法 `testNextPage` 读**预期的三页**，校验每页的 product ID，并**校验 Spring Data 是否正确报告「是否还有下一页」**。

```java
private Pageable testNextPage(Pageable nextPage, String expectedProductIds, boolean expectsNextPage) {
    Page<ProductEntity> productPage = repository.findAll(nextPage);
    assertEquals(expectedProductIds, productPage.getContent()
      .stream().map(p -> p.getProductId()).collect(Collectors.toList()).toString());
    assertEquals(expectsNextPage, productPage.hasNext());
    return productPage.nextPageable();
}
```

**跑测试**：

```bash
cd $BOOK_HOME/Chapter06
./gradlew microservices:product-service:test --tests PersistenceTests
```

#### 6.5 Using the persistence layer in the service layer（p565）

5 步：① 记录数据库连接 URL ② 加新 API ③ 从服务层调用持久层 ④ 声明 Java bean mapper ⑤ 更新服务测试。

##### 6.5.1 Logging the database connection URL（p566）

- 当**微服务数量扩展、每个微服务连自己的数据库**时，很难追踪**每个微服务到底在用哪个数据库**。
- 好实践：**在微服务启动后立刻打一条日志，记录用于连接数据库的信息**。

```java
public class ProductServiceApplication {
  private static final Logger LOG = LoggerFactory.getLogger(ProductServiceApplication.class);
  public static void main(String[] args) {
    ConfigurableApplicationContext ctx = SpringApplication.run(ProductServiceApplication.class, args);
    String mongodDbHost = ctx.getEnvironment().getProperty("spring.data.mongodb.host");
    String mongodDbPort = ctx.getEnvironment().getProperty("spring.data.mongodb.port");
    LOG.info("Connected to MongoDb: " + mongodDbHost + ":" + mongodDbPort);
  }
}
```

##### 6.5.2 Adding new APIs（p566）

核心服务 API 里新增 **create / delete** 操作：

```java
@PostMapping(
    value    = "/product",
    consumes = "application/json",
    produces = "application/json")
Product createProduct(@RequestBody Product body);

@DeleteMapping(value = "/product/{productId}")
void deleteProduct(@PathVariable int productId);
```

> [!note] recommendation 与 review 的对应操作类似，但**删除操作会删除指定 `productId` 下的所有 recommendations / reviews**。

> [!abstract] 幂等性（idempotent，**必考**）（p567 边栏）
> **删除操作的实现是幂等的**——**多次调用返回相同结果**。这在故障场景下很有价值：例如**客户端调用 delete 时遇到网络超时**，它可以**直接再调一次 delete**，而不用担心**响应不一致**（如第一次 200 OK、后续 404 Not Found）或**任何意外副作用**。
> **这意味着即使实体已不存在于数据库中，该操作也应返回 200（OK）。**

##### 6.5.3 Calling the persistence layer from the service layer（p567）

```java
private final ServiceUtil serviceUtil;
private final ProductRepository repository;
private final ProductMapper mapper;

@Autowired
public ProductServiceImpl(ProductRepository repository, ProductMapper mapper, ServiceUtil serviceUtil) {
    this.repository = repository;
    this.mapper = mapper;
    this.serviceUtil = serviceUtil;
}
```

**createProduct**（p568）：

```java
public Product createProduct(Product body) {
    try {
        ProductEntity entity = mapper.apiToEntity(body);
        ProductEntity newEntity = repository.save(entity);
        return mapper.entityToApi(newEntity);
    } catch (DuplicateKeyException dke) {
        throw new InvalidInputException("Duplicate key, Product Id: " + body.getProductId());
    }
}
```

- 用 repository 的 `save` 存新实体；
- 用 mapper 的 **`apiToEntity()` / `entityToApi()`** 在 API model 与 entity 之间转换；
- **create 方法只处理一种错误**：**`DuplicateKeyException` → 转成 `InvalidInputException`**。

**getProduct**（p568）：

```java
public Product getProduct(int productId) {
    if (productId < 1) throw new InvalidInputException("Invalid productId: " + productId);
    ProductEntity entity = repository.findByProductId(productId)
        .orElseThrow(() -> new NotFoundException("No product found for productId: " + productId));
    Product response = mapper.entityToApi(entity);
    response.setServiceAddress(serviceUtil.getServiceAddress());
    return response;
}
```

- 基本入参校验（productId 不能为负）→ 用 repository 的 `findByProductId()` 查；
- 因为返回的是 **`Optional`**，可以**方便地用 `orElseThrow()` 抛 `NotFoundException`**；
- 返回前用 `serviceUtil` 填**当前微服务的地址**。

**deleteProduct**（p569）：

```java
public void deleteProduct(int productId) {
    repository.findByProductId(productId).ifPresent(e -> repository.delete(e));
}
```

- 用 `Optional` 的 **`ifPresent()`** ——**只在实体存在时才删除**。**实现是幂等的：实体不存在也不报失败。**

##### 6.5.4 Declaring a Java bean mapper（p569）

```java
@Mapper(componentModel = "spring")
public interface ProductMapper {
    @Mappings({
        @Mapping(target = "serviceAddress", ignore = true)
    })
    Product entityToApi(ProductEntity entity);

    @Mappings({
        @Mapping(target = "id", ignore = true),
        @Mapping(target = "version", ignore = true)
    })
    ProductEntity apiToEntity(Product api);
}
```

- **`entityToApi()`**：entity → API model。因为 **entity 类没有 `serviceAddress` 字段**，所以标注 **忽略** API model 里的 `serviceAddress`；
- **`apiToEntity()`**：API model → entity。同理**忽略 API model 里没有的 `id` 与 `version` 字段**。

> [!tip] MapStruct 不只支持按名字映射字段，**也能指定不同名字字段之间的映射**。recommendation 服务里 **entity 字段 `rating` ↔ API model 字段 `rate`**：
> ```java
> @Mapping(target = "rate", source="entity.rating"),
> Recommendation entityToApi(RecommendationEntity entity);
>
> @Mapping(target = "rating", source="api.rate"),
> RecommendationEntity apiToEntity(Recommendation api);
> ```

**Gradle 构建成功后，生成的映射实现在每个项目的 `build/classes` 下**，例如 product-service 的 **`ProductMapperImpl.java`**。

##### 6.5.5 Updating the service tests（p570）

- 三个核心微服务暴露的 API 测试已更新，**增加了覆盖 create 与 delete API 操作的测试**。
- 为保证每个测试有已知状态，声明 `@BeforeEach` 的 `setupDb()`：**删除此前创建的任何实体**。

```java
@Autowired
private ProductRepository repository;

@BeforeEach
void setupDb() {
   repository.deleteAll();
}
```

**create API 的测试（重复键）**（p571）：

```java
@Test
void duplicateError() {
   int productId = 1;
   postAndVerifyProduct(productId, OK);
   assertTrue(repository.findByProductId(productId).isPresent());
   postAndVerifyProduct(productId, UNPROCESSABLE_ENTITY)
      .jsonPath("$.path").isEqualTo("/product")
      .jsonPath("$.message").isEqualTo("Duplicate key, Product Id: " + productId);
}
```

**delete API 的测试（幂等）**：

```java
@Test
void deleteProduct() {
   int productId = 1;
   postAndVerifyProduct(productId, OK);
   assertTrue(repository.findByProductId(productId).isPresent());
   deleteAndVerifyProduct(productId, OK);
   assertFalse(repository.findByProductId(productId).isPresent());
   deleteAndVerifyProduct(productId, OK);
}
```

**三个 helper 方法**：`postAndVerifyProduct()`、`getAndVerifyProduct()`、`deleteAndVerifyProduct()`。

```java
private WebTestClient.BodyContentSpec postAndVerifyProduct(int productId, HttpStatus expectedStatus) {
   Product product = new Product(productId, "Name " + productId, productId, "SA");
   return client.post()
      .uri("/product")
      .body(just(product), Product.class)
      .accept(APPLICATION_JSON)
      .exchange()
      .expectStatus().isEqualTo(expectedStatus)
      .expectHeader().contentType(APPLICATION_JSON)
      .expectBody();
}
```

#### 6.6 Extending the composite service API（p572）

4 步：① composite API 加新操作 ② integration 层加方法 ③ 实现新 composite API 操作 ④ 更新 composite 服务测试。

##### 6.6.1 Adding new operations in the composite service API（p573）

与核心服务的 create/delete 类似，**主要差别是加了用于 OpenAPI 文档的注解**（`@Operation` / `@ApiResponse`，见第 5 章）。

```java
@Operation(
  summary = "${api.product-composite.create-composite-product.description}",
  description = "${api.product-composite.create-composite-product.notes}")
@ApiResponses(value = {
  @ApiResponse(responseCode = "400", description = "${api.responseCodes.badRequest.description}"),
  @ApiResponse(responseCode = "422", description = "${api.responseCodes.unprocessableEntity.description}")
  })
@PostMapping(
  value    = "/product-composite",
  consumes = "application/json")
void createProduct(@RequestBody ProductAggregate body); 

@Operation(
  summary = "${api.product-composite.delete-composite-product.description}",
  description = "${api.product-composite.delete-composite-product.notes}")
@ApiResponses(value = {
  @ApiResponse(responseCode = "400", description = "${api.responseCodes.badRequest.description}"),
  @ApiResponse(responseCode = "422", description = "${api.responseCodes.unprocessableEntity.description}")
})
@DeleteMapping(value = "/product-composite/{productId}")
void deleteProduct(@PathVariable int productId);
```

**属性文件里补文档文本**（p574）：

```yaml
create-composite-product:
  description: Creates a composite product
  notes: |
    # Normal response
    The composite product information posted to the API will be split up and stored as separate product-info, recommendation and review entities.
    # Expected error responses
    1. If a product with the same productId as specified in the posted information already exists, an **422 - Unprocessable Entity** error with a "duplicate key" error message will be Returned
delete-composite-product:
  description: Deletes a product composite
  notes: |
    # Normal response
    Entities for product information, recommendations and reviews related to the specified productId will be deleted.
    The implementation of the delete method is idempotent, that is, it can be called several times with the same response.
    This means that a delete request of a non-existing product will return **200 Ok**.
```

> [!info] 建议复习原书图表：第 575 页 - 图 6.6（Updated OpenAPI documentation）
> Swagger UI 会展示新增的 create / delete composite 操作及其文档。

##### 6.6.2 Adding methods in the integration layer（p575）

```java
@Override
public Product createProduct(Product body) {
    try {
        return restTemplate.postForObject(productServiceUrl, body, Product.class);
    } catch (HttpClientErrorException ex) {
        throw handleHttpClientException(ex);
    }
}

@Override
public void deleteProduct(int productId) {
    try {
        restTemplate.delete(productServiceUrl + "/" + productId);
    } catch (HttpClientErrorException ex) {
        throw handleHttpClientException(ex);
    }
}
```

##### 6.6.3 Implementing the new composite API operations（p576）

```java
@Override
public void createProduct(ProductAggregate body) {
    try {
        Product product = new Product(body.getProductId(), body.getName(), body.getWeight(), null);
        integration.createProduct(product);
        if (body.getRecommendations() != null) {
            body.getRecommendations().forEach(r -> {
                Recommendation recommendation = new Recommendation(body.getProductId(), r.getRecommendationId(), r.getAuthor(), r.getRate(), r.getContent(), null);
                integration.createRecommendation(recommendation);
            });
        }
        if (body.getReviews() != null) {
            body.getReviews().forEach(r -> {
                Review review = new Review(body.getProductId(), r.getReviewId(), r.getAuthor(), r.getSubject(), r.getContent(), null);
                integration.createReview(review);
            });
        }
    } catch (RuntimeException re) {
        LOG.warn("createCompositeProduct failed", re);
        throw re;
    }
}

@Override
public void deleteProduct(int productId) {
    integration.deleteProduct(productId);
    integration.deleteRecommendations(productId);
    integration.deleteReviews(productId);
}
```

> [!warning] **本章识别出的重大隐患（p578，这是通向第 7 章的关键）**
> **在 happy day 场景下这个实现没问题，但一考虑各种错误场景就会出问题！**
> 例如：**如果某个底层核心微服务临时不可用**（内部/网络/数据库问题），会造成**composite 产品被部分创建或部分删除**。
> - 对 **delete**：请求方**反复调用 composite 的 delete 直到成功**可以修复；**但如果底层问题持续存在，请求方很可能放弃 → composite 产品处于不一致状态——多数情况下不可接受！**
> - 第 7 章会讲**如何解决同步 RESTful API 的这类缺陷**。
> **目前先带着这个脆弱设计往前走。**

##### 6.6.4 Updating the composite service tests（p578）

如第 3 章所述，composite 服务的测试**受限于只能使用简单的 mock 组件代替真实核心服务**，因此**无法测试更复杂的场景**（例如在底层数据库里创建重复项时的错误处理）。所以 composite 的 create/delete API 测试**相对简单**：

```java
@Test
void createCompositeProduct1() {
   ProductAggregate compositeProduct = new ProductAggregate(1, "name", 1, null, null, null);
   postAndVerifyProduct(compositeProduct, OK);
}

@Test
void createCompositeProduct2() {
    ProductAggregate compositeProduct = new ProductAggregate(1, "name", 
        1, singletonList(new RecommendationSummary(1, "a", 1, "c")),
        singletonList(new ReviewSummary(1, "a", "s", "c")), null);
    postAndVerifyProduct(compositeProduct, OK);
}

@Test
void deleteCompositeProduct() {
    ProductAggregate compositeProduct = new ProductAggregate(1, "name", 
        1,singletonList(new RecommendationSummary(1, "a", 1, "c")),
        singletonList(new ReviewSummary(1, "a", "s", "c")), null);
    postAndVerifyProduct(compositeProduct, OK);
    deleteAndVerifyProduct(compositeProduct.getProductId(), OK);
    deleteAndVerifyProduct(compositeProduct.getProductId(), OK);
}
```

#### 6.7 Adding databases to the Docker Compose landscape（p579）

##### 6.7.1 The Docker Compose configuration（p579）

```yaml
  mongodb:
    image: mongo:4.4.2
    mem_limit: 512m
    ports:
      - "27017:27017"
    command: mongod
    healthcheck:
      test: "mongo --eval 'db.stats().ok'"
      interval: 5s
      timeout: 2s
      retries: 60
  mysql:
    image: mysql:5.7.32
    mem_limit: 512m
    ports:
      - "3306:3306"
    environment:
      - MYSQL_ROOT_PASSWORD=rootpwd
      - MYSQL_DATABASE=review-db
      - MYSQL_USER=user
      - MYSQL_PASSWORD=pwd
    healthcheck:
      test: "/usr/bin/mysql --user=user --password=pwd --execute \"SHOW DATABASES;\""
      interval: 5s
      timeout: 2s
      retries: 60
```

| 项 | 说明 |
|---|---|
| 镜像 | **MongoDB 官方镜像 v4.4.2**；**MySQL 5.7.32** |
| 端口 | **27017** 与 **3306** 转发到 Docker host（Docker Desktop for Mac 上也会在 localhost 可用） |
| MySQL 环境变量 | **root 密码**、**容器启动时要创建的数据库名**、**容器启动时要为该库创建的用户名与密码** |
| `healthcheck` | Docker 用来判定 MongoDB / MySQL 状态的健康检查 |

**避免微服务在数据库起来之前就去连接**：product 与 recommendation 声明依赖 mongodb：

```yaml
depends_on:
  mongodb:
    condition: service_healthy
```

review 声明依赖 mysql：

```yaml
depends_on:
  mysql:
    condition: service_healthy
```

> [!note] 这意味着 **Docker Compose 不会启动微服务容器，直到数据库容器已启动且健康检查报告 healthy**。

##### 6.7.2 Database connection configuration（p581）

**product 服务（`application.yml`）**：

```yaml
spring.data.mongodb:
  host: localhost
  port: 27017
  database: product-db
logging:
 level:
 org.springframework.data.mongodb.core.MongoTemplate: DEBUG
---
spring.config.activate.on-profile: docker
spring.data.mongodb.host: mongodb
```

1. **不用 Docker（default profile）**时，数据库在 **`localhost:27017`**；
2. **把 `MongoTemplate` 日志级别设为 DEBUG**，可以在日志里看到**实际执行了哪些 MongoDB 语句**；
3. **在 Docker 里（docker profile）**时，数据库在 **`mongodb:27017`**。

**review 服务（JPA / MySQL）**：

```yaml
spring.jpa.hibernate.ddl-auto: update
spring.datasource:
  url: jdbc:mysql://localhost/review-db
  username: user
  password: pwd
spring.datasource.hikari.initializationFailTimeout: 60000
logging:
 level:
 org.hibernate.SQL: DEBUG
 org.hibernate.type.descriptor.sql.BasicBinder: TRACE
---
spring.config.activate.on-profile: docker
spring.datasource:
 url: jdbc:mysql://mysql/review-db
```

| # | 说明 |
|---|---|
| 1 | **默认由 Hibernate 充当 Spring Data JPA 的 JPA Entity Manager** |
| 2 | **`spring.jpa.hibernate.ddl-auto`** 告诉 Spring Data JPA **在启动时创建新表或更新已有 SQL 表** |
| 3 | **不用 Docker（default profile）**时，数据库在 **localhost 的默认端口 3306** |
| 4 | **默认由 HikariCP 充当 JDBC 连接池**。为**在硬件资源有限的机器上尽量减少启动问题**，把 **`initializationFailTimeout` 设为 60 秒**——即 **Spring Boot 应用在启动时会最多等 60 秒来建立数据库连接** |
| 5 | Hibernate 的日志级别设置会**打印所用 SQL 语句以及实际使用的值**。**注意：生产环境出于隐私原因应避免把实际值写进日志** |
| 6 | **在 Docker 里（docker profile）**时，数据库在 **hostname `mysql` 的默认端口 3306** |

> [!warning] 生产建议（p582 边栏）
> **强烈建议在生产环境把 `spring.jpa.hibernate.ddl-auto` 设为 `none` 或 `validate`**——**防止 Spring Data JPA 改动 SQL 表结构**。详见 https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#howto-database-initialization

##### 6.7.3 The MongoDB and MySQL CLI tools（p583）

用 **`docker-compose exec`** 运行数据库容器自带的 CLI 工具：

```bash
# MongoDB CLI
docker-compose exec mongodb mongo ––quiet
>            # 输入 exit 退出

# MySQL CLI（用启动时创建的用户登录 review-db）
docker-compose exec mysql mysql -uuser -p review-db
mysql>       # 输入 exit 退出
```

> [!note] MySQL CLI 会提示输入密码——**密码在 `docker-compose.yml` 里，即环境变量 `MYSQL_PASSWORD` 的值**。
> 若更喜欢图形化数据库工具，**也可以在本地运行它们**，因为 **MongoDB 与 MySQL 容器都在 localhost 上暴露了标准端口**。

> [!warning] 这些命令要在下一节启动数据库之后再跑（p583 提醒：**现在还没有数据库在跑，跑了会失败**）。

#### 6.8 Manual tests of the new APIs and the persistence layer（p584）

```bash
cd $BOOK_HOME/Chapter06
./gradlew build && docker-compose build && docker-compose up
```

用 Swagger UI（**http://localhost:8080/openapi/swagger-ui.html**）手工测试：

1. 点 **ProductComposite** 服务，展开 **POST** 方法；
2. 点 **Try it out**，下滚到 **body** 字段；
3. 把 **`productId`** 字段的默认值 **0** 改成 **123456**；
4. 下滚点 **Execute**；
5. 验证**返回码是 200**。

**用数据库 CLI 查看实际内容**（p585–586）：

```bash
# product 服务 → MongoDB 的 products collection
docker-compose exec mongodb mongo product-db --quiet --eval "db.products.find()"

# recommendation 服务 → MongoDB 的 recommendations collection
docker-compose exec mongodb mongo recommendation-db --quiet --eval "db.recommendations.find()"

# review 服务 → MySQL 的 reviews 表
docker-compose exec mysql mysql -uuser -p review-db -e "select * from reviews"
```

拆除：**Ctrl+C 中断 `docker-compose up`**，再执行 **`docker-compose down`**。

#### 6.9 Updating the automated tests of the microservice landscape（p587）

- `test-em-all.bash` 需要更新，以便**在跑测试前确保每个微服务的数据库处于已知状态**。
- 脚本新增 **setup 函数 `setupTestdata()`**——用 **composite 的 create / delete API 建立测试用的数据**：

```bash
function setupTestdata() {
    body=\
    '{"productId":1,"name":"product 1","weight":1, "recommendations":[
        {"recommendationId":1,"author":"author 1","rate":1,"content":"content 1"},
        {"recommendationId":2,"author":"author 2","rate":2,"content":"content 2"},
        {"recommendationId":3,"author":"author 3","rate":3,"content":"content 3"}
    ], "reviews":[
        {"reviewId":1,"author":"author 1","subject":"subject 1","content":"content 1"},
        {"reviewId":2,"author":"author 2","subject":"subject 2","content":"content 2"},
        {"reviewId":3,"author":"author 3","subject":"subject 3","content":"content 3"}
    ]}'
    recreateComposite 1 "$body"
    body=\
    '{"productId":113,"name":"product 113","weight":113, "reviews":[
    {"reviewId":1,"author":"author 1","subject":"subject 1","content":"content 1"},
    {"reviewId":2,"author":"author 2","subject":"subject 2","content":"content 2"},
    {"reviewId":3,"author":"author 3","subject":"subject 3","content":"content 3"}
]}'
    recreateComposite 113 "$body"
    body=\
    '{"productId":213,"name":"product 213","weight":213, "recommendations":[
       {"recommendationId":1,"author":"author 1","rate":1,"content":"content 1"},
       {"recommendationId":2,"author":"author 2","rate":2,"content":"content 2"},
       {"recommendationId":3,"author":"author 3","rate":3,"content":"content 3"}
]}'
    recreateComposite 213 "$body"
}
```

> [!tip] 测试数据与第 5 章文档一致：**productId 113 → 无 recommendations**；**productId 213 → 无 reviews**。

```bash
function recreateComposite() {
    local productId=$1
    local composite=$2
    assertCurl 200 "curl -X DELETE http://$HOST:$PORT/product-composite/${productId} -s"
    curl -X POST http://$HOST:$PORT/product-composite -H "Content-Type: application/json" --data "$composite"
}
```

`setupTestdata` **紧跟 `waitForService` 之后被调用**：

```bash
waitForService curl -X DELETE http://$HOST:$PORT/product-composite/13
setupTestdata
```

> [!question] 为什么 `waitForService` 从「get API」改成了「delete API」？（p588）
> `waitForService` 的主要目的是**验证所有微服务都已起来**。
> - 上一章用的是 **composite product 服务的 get API**；
> - 但**用 get API 时，如果实体不存在，只有 product 核心微服务会被调用**，**recommendation 与 review 服务根本不会被调用**，因此无法验证它们是否起来。
> - **改用 delete API**：**会调用到所有三个核心服务**，且顺便**确保 productId 13 的 Not Found 测试能成功**。
> - 下一章会讲**如何定义专门用于检查微服务景观健康状态的 API**。

```bash
cd $BOOK_HOME/Chapter06
./test-em-all.bash start stop
```

#### 6.10 Summary（p589）

- 用 Spring Data 给核心微服务加了持久层，用 **repositories 与 entities** 两个核心概念把数据存进 **MongoDB 与 MySQL**。
- **编程模型对 MongoDB（NoSQL）与 MySQL（SQL）相似，但并非完全可移植。**
- Spring Boot 的 **`@DataMongoTest` / `@DataJpaTest`** 可以**方便地搭建针对持久化的测试**——**测试运行前自动启动数据库，但不启动微服务运行期所需的其他基础设施（如 Netty web server）**。
- 用 **Testcontainers**（把数据库跑在 Docker 容器里）处理数据库的启动与拆除 → **持久化测试易搭建、启动开销最小**。
- 也看到**服务层如何使用持久层**，以及**如何为核心与 composite 加 create / delete 实体的 API**。
- 最后：**用 Docker Compose 在运行时拉起 MongoDB/MySQL 非常方便**；**用新的 create/delete API 在跑自动化测试前准备测试数据**也很方便。
- **但本章识别出一个重大隐患**：**用同步 API 更新（创建或删除）一个 composite 实体**（其各部分分散存储在多个微服务里）**可能导致不一致**——**如果并非所有相关微服务都更新成功**。这通常不可接受 → **引出第 7 章：为什么要建、以及如何建响应式微服务（可扩展且健壮的微服务）**。

#### 6.11 Questions（p590）

1. Spring Data 的 entities + repositories 通用编程模型可用于不同类型的数据库引擎。**从本章源码例子看，MySQL 与 MongoDB 的持久化代码最重要的区别是什么？**
2. **用 Spring Data 实现乐观锁需要什么？**
3. **MapStruct 用来做什么？**
4. **一个操作是幂等的，是什么意思？为什么有用？**
5. **如何在不使用 API 的情况下访问 MySQL 与 MongoDB 中存储的数据？**

### 第 7 章 Developing Reactive Microservices（p591）

> [!tip] 本章定位
> **Part I 的收官章，也是全书难度最高的一章**。学两件事：
> 1. **非阻塞同步 REST API**（Project Reactor + WebFlux + WebClient + Spring Data Reactive MongoDB）；
> 2. **事件驱动异步服务**（Spring Cloud Stream + RabbitMQ / Kafka，consumer group、重试与死信队列、分区保序）。
>
> 最后**手工 + 自动**测试这套响应式微服务景观（三种消息配置各跑一遍）。

#### 7.1 Technical requirements（p592）

- 源码在 **`$BOOK_HOME/Chapter07`**；diff 比较 **`$BOOK_HOME/Chapter06`** 与 **`$BOOK_HOME/Chapter07`**。

回顾第 1 章：**响应式系统的基石是消息驱动（异步通信）**，由此获得 **elastic（可伸缩）** 与 **resilient（容错）**，二者共同使系统 **responsive（及时响应）**。

#### 7.2 Choosing between non-blocking synchronous APIs and event-driven asynchronous services（p592）

- 一般原则：为了让微服务**健壮且可伸缩**，要**尽可能让它自治**（例如**尽量减少运行时依赖**），即 **loose coupling（松耦合）**。因此**异步事件传递优于同步 API**——因为微服务**运行时只依赖消息系统**，而**不是依赖对若干其他微服务的同步访问**。
- 但**同步 API 更合适的场景**：
  - **读操作**，且**终端用户在等响应**；
  - **客户端平台更适合消费同步 API**，例如**移动 App 或 SPA web 应用**；
  - 客户端**来自其他组织**——**跨组织很难就「用哪套消息系统」达成一致**。

> [!info] 建议复习原书图表：第 593 页 - 图 7.1（The microservice landscape）
> **本书系统景观的选择（重要决策表）**：
> | 组件 | 选择 | 理由 |
> |---|---|---|
> | **product-composite 暴露的 create / read / delete 服务** | **非阻塞同步 API** | composite 微服务**既有 web、也有移动端客户端**，还有**来自运营该景观的组织之外的客户端** → 同步 API 是自然匹配 |
> | **核心微服务的 read 服务** | **非阻塞同步 API** | **有终端用户在等响应** |
> | **核心微服务的 create / delete 服务** | **事件驱动异步服务** | 它们**监听各自微服务专属 topic 上的 create / delete 事件** |
> | **composite 提供的 create/delete 同步 API** | **在这些 topic 上发布 create / delete 事件** | **发布成功则返回 202（Accepted）**，否则返回错误响应 |

> [!abstract] **202 Accepted 与 200 OK 的区别（必考）**
> **202 表示「请求已被接受，但尚未处理完」**；**处理将异步地、独立于该 202 响应完成**。

#### 7.3 Developing non-blocking synchronous REST APIs（p594）

**目标**：composite 服务**并行地、响应式（非阻塞）地**调用三个核心服务；**收到全部响应后**组装 composite 响应并返回给调用方（图 7.2，p594）。

本节覆盖：Project Reactor 简介 → 用 Spring Data for MongoDB 做非阻塞持久化 → 核心服务的非阻塞 REST API（含**如何处理 JPA 持久层的阻塞代码**）→ composite 服务的非阻塞 REST API。

##### 7.3.1 An introduction to Project Reactor（p594）

- Spring 5 的响应式支持基于 **Project Reactor**（https://projectreactor.io），后者基于 **Reactive Streams 规范**（http://www.reactive-streams.org）。
- **Project Reactor 是根基**——**Spring WebFlux、Spring WebClient、Spring Data 都依赖它**提供响应式非阻塞特性。
- 编程模型基于**处理数据流**，**核心数据类型是 `Flux` 与 `Mono`**：
  - **`Flux`**：处理 **0…n 个元素**的流；
  - **`Mono`**：处理**要么为空、要么至多返回一个元素**的流。

```java
@Test
void testFlux() {
  List<Integer> list = Flux.just(1, 2, 3, 4)
    .filter(n -> n % 2 == 0)
    .map(n -> n * 2)
    .log()
    .collectList().block();
  assertThat(list).containsExactly(4, 8);
}
```

八步解读（p595）：

1. 用静态 helper 方法 **`Flux.just()`** 以整数 1、2、3、4 初始化流；
2. **过滤掉奇数**，只让偶数通过（此处是 2 和 4）；
3. **map 变换**——每个值 ×2，变成 4 和 8；
4. **`log()`** 记录 map 操作之后流经流的数据；
5. **`collectList`** 把流中所有元素收集成一个 `List`，**在流完成时发射**；
6. **到目前为止只是在「声明」流的处理方式**。要**真正触发处理，必须有人订阅**——**最后调用 `block()` 会注册一个订阅者并等待处理完成**；
7. 结果列表存入成员变量 `list`；
8. 用 `assertThat` 断言 `list` 含预期结果——整数 **4 与 8**。

> [!info] 建议复习原书图表：第 596 页 - 图 7.3（Log output for the code above）
> 从日志可见：① **处理由一个订阅者订阅该流并请求其内容而启动**；② 整数 **4 与 8** 通过 `log` 操作；③ 处理以**调用订阅者的 `onComplete` 方法**结束，通知它流已到末尾。

> [!tip] 何时该由谁触发流处理（p596 边栏，**重要原则**）
> **通常我们不主动启动流的处理，而只是定义它将如何被处理；启动处理由某个基础设施组件负责**——例如 **Spring WebFlux 会作为对入站 HTTP 请求的响应来触发**。
> **这条经验法则的例外**：**阻塞代码需要响应式流的返回值**时，**阻塞代码可以调用 `Flux` / `Mono` 的 `block()` 方法以阻塞方式拿到响应**。

完整源码见 util 项目的 **`ReactorTests`** 测试类。

##### 7.3.2 Non-blocking persistence using Spring Data for MongoDB（p596）

把 product 与 recommendation 的 MongoDB repository 变成响应式**非常简单**：

1. **把 repository 的基础类改成 `ReactiveCrudRepository`**；
2. **把自定义 finder 方法的返回值改成 `Mono` 或 `Flux`**。

```java
public interface ProductRepository extends ReactiveCrudRepository<ProductEntity, String> {
    Mono<ProductEntity> findByProductId(int productId);
}
public interface RecommendationRepository extends ReactiveCrudRepository<RecommendationEntity, String> {
    Flux<RecommendationEntity> findByProductId(int productId);
}
```

> [!note] **review 服务的持久化代码不做改动，仍保持阻塞（JPA repository）**——见下面 **Dealing with blocking code** 一节。

**测试代码的改动**（p597）：持久化方法现在返回 `Mono`/`Flux`，测试方法必须**等待响应式对象里的响应可用**。两种做法：

```java
// ① 显式调用 block()，保持命令式风格
ProductEntity foundEntity = repository.findById(newEntity.getId()).block();
assertEqualsProduct(newEntity, foundEntity);
```

```java
// ② 用 Project Reactor 的 StepVerifier：声明一串可验证的异步事件序列
//    由最后的 verifyComplete() 调用来启动该序列
StepVerifier.create(repository.findById(newEntity.getId()))
  .expectNextMatches(foundEntity -> areProductEqual(newEntity, foundEntity))
  .verifyComplete();
```

- 用 `StepVerifier` 的测试例子：**product 项目的 `PersistenceTests`**；
- 用 `block()` 的测试例子：**recommendation 项目的 `PersistenceTests`**。

##### 7.3.3 Non-blocking REST APIs in the core services（p598）

需要做 4 类改动：① **API 只返回响应式数据类型** ② **服务实现不含任何阻塞代码** ③ **测试能测响应式服务** ④ **处理阻塞代码——把仍需阻塞的代码与非阻塞代码隔离**。

###### Changes in the APIs（p598）

```java
Mono<Product> getProduct(@PathVariable int productId);   // 原来是 Product
```

（api 项目的 `ProductService`、`RecommendationService`、`ReviewService`）

###### Changes in the service implementations（p599）

```java
public Mono<Product> getProduct(int productId) {
    if (productId < 1) {
      throw new InvalidInputException("Invalid productId: " + productId);
    }
    return repository.findByProductId(productId)
        .switchIfEmpty(Mono.error(new NotFoundException("No product found for productId: " + productId)))
        .log(LOG.getName(), FINE)
        .map(e -> mapper.entityToApi(e))
        .map(e -> setServiceAddress(e));
} 
```

六步解读：

1. 方法**返回一个 `Mono` 对象**——**这里只声明处理**。**处理由 web 框架 Spring WebFlux 在收到请求后订阅该 `Mono` 时触发！**
2. 用持久层 repository 的 `findByProductId()` 从底层数据库取 product；
3. **若没找到**，用 **`switchIfEmpty(Mono.error(...))`** 抛 `NotFoundException`；
4. `log` 方法产生日志输出；
5. 用 `mapper.entityToApi()` 把持久层返回的 entity 转成 API model 对象；
6. 最后一个 `map` 用 helper 方法 `setServiceAddress()` 把**处理该请求的微服务的 DNS 名与 IP 地址**填进 model 对象的 `serviceAddress` 字段。

> [!info] 建议复习原书图表：第 600 页 - 图 7.4 / 7.5
> 分别是**成功处理**的日志示例与**抛出 `NotFoundException` 导致失败**的日志示例。

###### Changes in the test code（p600）

与持久层测试相同：**混合使用 `block()` 与 `StepVerifier`** 来处理 `Mono` / `Flux` 的异步行为。

###### Dealing with blocking code（p600）

- review 服务用 **JPA** 访问关系型数据，**没有非阻塞编程模型支持**。
- 解决办法：**用 `Scheduler` 运行阻塞代码**——它能**在一个线程数受限的专用线程池里取一个线程来跑阻塞代码**。
- **用线程池跑阻塞代码的价值**：**避免耗尽微服务里的可用线程**，并且**不影响微服务里的并发非阻塞处理（如果有的话）**。

**1. 在主类 `ReviewServiceApplication` 里配置 scheduler bean 及其线程池**（p601）：

```java
@Autowired
public ReviewServiceApplication(
  @Value("${app.threadPoolSize:10}") Integer threadPoolSize,
  @Value("${app.taskQueueSize:100}") Integer taskQueueSize
) {
  this.threadPoolSize = threadPoolSize;
  this.taskQueueSize = taskQueueSize;
}

@Bean
public Scheduler jdbcScheduler() {
  return Schedulers.newBoundedElastic(threadPoolSize, taskQueueSize, "jdbc-pool");
}
```

| 属性 | 含义 | 默认值 |
|---|---|---|
| **`app.threadPoolSize`** | 线程池**最大线程数** | **10** |
| **`app.taskQueueSize`** | **允许排队等待可用线程的最大任务数** | **100** |

**2. 把名为 `jdbcScheduler` 的 scheduler 注入 review 服务实现类**（p601）：

```java
@RestController
public class ReviewServiceImpl implements ReviewService {
  private final Scheduler jdbcScheduler;
  @Autowired
  public ReviewServiceImpl(
    @Qualifier("jdbcScheduler")
    Scheduler jdbcScheduler, ...) {
    this.jdbcScheduler = jdbcScheduler;
  }
```

**3. 在 `getReviews()` 的响应式实现里使用该 scheduler 的线程池**（p602）：

```java
@Override
public Flux<Review> getReviews(int productId) {
  if (productId < 1) {
    throw new InvalidInputException("Invalid productId: " + productId);
  }
  LOG.info("Will get reviews for product with id={}", productId);
  return Mono.fromCallable(() -> internalGetReviews(productId))
    .flatMapMany(Flux::fromIterable)
    .log(LOG.getName(), FINE)
    .subscribeOn(jdbcScheduler);
}

private List<Review> internalGetReviews(int productId) {
  List<ReviewEntity> entityList = repository.findByProductId(productId);
  List<Review> list = mapper.entityListToApiList(entityList);
  list.forEach(e -> e.setServiceAddress(serviceUtil.getServiceAddress()));
  LOG.debug("Response size: {}", list.size());
  return list;
}
```

- **阻塞代码放在 `internalGetReviews()` 里**，并**用 `Mono.fromCallable()` 包成一个 `Mono`**；
- `getReviews()` 用 **`subscribeOn()`** 让阻塞代码**在 `jdbcScheduler` 线程池的某个线程上运行**。

> [!info] 建议复习原书图表：第 603 页 - 图 7.6（Log output from the review service）
> 两条日志可以证明 **SQL 语句确实跑在 scheduler 专用池的线程上**：
> - 第一条来自 `getReviews()` 里的 `LOG.info()`，执行在 **HTTP 线程 `ctor-http-nio-4`**（WebFlux 用的线程）；
> - 第二条是 **Spring Data JPA（底层 Hibernate）生成的 SQL 语句**，对应 `repository.findByProductId()` 调用，执行在名为 **`jdbc-pool-1`** 的线程上——**正是阻塞代码专用线程池里的线程，符合预期！**

##### 7.3.4 Non-blocking REST APIs in the composite services（p603）

4 类改动：① API 操作**只返回响应式数据类型** ② 服务实现**并行、非阻塞地**调用核心服务 API ③ integration 层**改用非阻塞 HTTP 客户端** ④ 测试能测响应式服务。

###### Changes in the API（p604）

- `getProduct()` 返回类型 **`ProductAggregate` → `Mono<ProductAggregate>`**；
- **`createProduct()` 与 `deleteProduct()` 返回值 `void` → `Mono<Void>`**——**否则无法把错误响应传播回 API 调用方**。

###### Changes in the service implementation（p604）

为**并行调用三个 API**，服务实现用 **`Mono` 类的静态 `zip()` 方法**——**它能处理若干并行的响应式请求，并在它们全部完成后把它们「拉合（zip）」在一起**：

```java
@Override
public Mono<ProductAggregate> getProduct(int productId) {
  return Mono.zip(
    values -> createProductAggregate(
      (Product) values[0], 
      (List<Recommendation>) values[1], 
      (List<Review>) values[2], 
      serviceUtil.getServiceAddress()),
    integration.getProduct(productId),
    integration.getRecommendations(productId).collectList(),
    integration.getReviews(productId).collectList())
    .doOnError(ex -> LOG.warn("getCompositeProduct failed: {}", ex.toString()))
    .log(LOG.getName(), FINE);
}
```

- **`zip` 的第一个参数是一个 lambda 函数**，它**以数组 `values` 接收响应**——数组含 **一个 product、一个 recommendations 列表、一个 reviews 列表**。**实际聚合仍由同一个 helper 方法 `createProductAggregate()` 处理，无需改动**；
- **lambda 之后的参数是 zip 将并行调用的请求列表，每个请求一个 `Mono`**。此处传入三个由 integration 类方法创建的 `Mono`，**每个对应发往一个核心微服务的请求**。

###### Changes in the integration layer（p605）

**用 Spring 5 自带的非阻塞 HTTP 客户端 `WebClient` 替换阻塞的 `RestTemplate`**。

```java
public class ProductCompositeIntegration implements ProductService, RecommendationService, ReviewService {
    private final WebClient webClient;
    @Autowired
    public ProductCompositeIntegration(
        WebClient.Builder webClient, ...
    ) {
        this.webClient = webClient.build();
    }
```

> [!note] 用 builder 模式创建 `WebClient` 实例；如需定制（设公共 header 或 filter）可在此做。配置选项见 https://docs.spring.io/spring/docs/current/spring-framework-reference/web-reactive.html#webflux-client-builder

```java
@Override
public Mono<Product> getProduct(int productId) {
  String url = productServiceUrl + "/product/" + productId;
  return webClient.get().uri(url).retrieve()
    .bodyToMono(Product.class)
    .log(LOG.getName(), FINE)
    .onErrorMap(WebClientResponseException.class, ex -> handleException(ex));
}
```

- **若对 product 服务的调用失败并带回 HTTP 错误响应，整个 API 请求会失败**。`WebClient` 的 **`onErrorMap()`** 会调用我们的 `handleException(ex)`，把 **HTTP 层抛出的异常映射成我们自己的异常**（如 `NotFoundException` / `InvalidInputException`）。

> [!tip] **差异化错误处理策略（关键设计）**（p606）
> **但如果对 product 服务的调用成功，而对 recommendation 或 review 的调用失败，我们不希望整个请求失败**——而是**希望把尽可能多的信息返回给调用方**。因此**不传播异常，而是返回一个空的 recommendations 或 reviews 列表**。为此用 **`onErrorResume(error -> empty())`** 抑制错误：
> ```java
> @Override
> public Flux<Recommendation> getRecommendations(int productId) {
>   String url = recommendationServiceUrl + "/recommendation?productId=" + productId;
>   // Return an empty result if something goes wrong to make it 
>   // possible for the composite service to return partial responses
>   return webClient.get().uri(url).retrieve()
>     .bodyToFlux(Recommendation.class)
>     .log(LOG.getName(), FINE)
>     .onErrorResume(error -> empty());
> }
> ```
> util 项目的 **`GlobalControllerExceptionHandler`** 照旧捕获异常并转换成恰当的 HTTP 错误响应。**这样我们就能自行决定：底层 API 调用的某个 HTTP 错误响应，是导致整个请求返回 HTTP 错误，还是只返回一个部分为空的响应。**

###### Changes in the test code（p607）

唯一需要的改动是**更新 Mockito 对 integration 类的 mock 设置——mock 必须返回 `Mono` 与 `Flux` 对象**：

```java
class ProductCompositeServiceApplicationTests {
    @BeforeEach
    void setUp() {
        when(compositeIntegration.getProduct(PRODUCT_ID_OK)).
            thenReturn(Mono.just(new Product(PRODUCT_ID_OK, "name", 1, "mock-address")));
        when(compositeIntegration.getRecommendations(PRODUCT_ID_OK)).
            thenReturn(Flux.fromIterable(singletonList(new Recommendation(PRODUCT_ID_OK, 1, "author", 1, "content", "mock address"))));
        when(compositeIntegration.getReviews(PRODUCT_ID_OK)).
            thenReturn(Flux.fromIterable(singletonList(new Review(PRODUCT_ID_OK, 1, "author", "subject", "content", "mock address"))));
```

#### 7.4 Developing event-driven asynchronous services（p608）

composite 服务**在每个核心服务的 topic 上发布 create / delete 事件**，然后**不等待核心服务处理就返回 OK 给调用方**（图 7.7，p608）。

覆盖：**Handling challenges with messaging** → **Defining topics and events** → **Changes in Gradle build files** → **Consuming events in the core services** → **Publishing events in the composite service**。

##### 7.4.1 Handling challenges with messaging（p608）

用 Spring Cloud Stream 实现。编程模型基于**函数式范式**：实现 `java.util.function` 包里 **`Supplier` / `Function` / `Consumer`** 之一的函数**可以串起来做解耦的基于事件的处理**。要**从非函数式代码外部触发**这种处理，用 helper 类 **`StreamBridge`**。

```java
// 把 HTTP 请求体发布到某个 topic
@Autowired
private StreamBridge streamBridge;

@PostMapping
void sampleCreateAPI(@RequestBody String body) {
  streamBridge.send("topic", body);
}
```

```java
// 消费某 topic 的事件（不产生新事件）= 实现 java.util.function.Consumer
@Bean
public Consumer<String> mySubscriber() {
   return s -> System.out.println("ML RECEIVED: " + s);
}
```

- 各函数之间**用配置串起来**（见后面 Adding configuration for publishing / consuming events）。
- **这个编程模型与底层消息系统无关**（RabbitMQ 或 Kafka 都行）。

> [!warning] 异步消息虽优于同步调用，但也有自己的挑战（p609）
> 本章会讲 Spring Cloud Stream 如何应付其中三类：**Consumer groups**、**Retries and dead-letter queues**、**Guaranteed orders and partitions**。

###### Consumer groups（p610）

- **问题**：**横向扩展消息消费者的实例数**时（例如**启动两个 product 微服务实例**），**两个实例会消费同样的消息**（图 7.8，p610）→ **一条消息可能被处理两次**，**可能导致数据库里出现重复或其他不期望的不一致**。我们要的是**每条消息只被每个消费者的一个实例处理**。
- **解法：引入 consumer group**（图 7.9，p610）。

```yaml
spring.cloud.stream:
  bindings.messageProcessor-in-0:
    destination: products
    group: productsGroup
```

> [!abstract] Spring Cloud Stream 的绑定命名约定（**必背**）
> - **入站消息**的绑定名： **`<functionName>-in-<index>`**
>   - `functionName`：函数名（上例为 `messageProcessor`）；
>   - `index`：**默认为 0**，除非函数需要多个输入/输出参数。本书不用多参数函数，所以 **index 恒为 0**。
> - **出站消息**的绑定名： **`<functionName>-out-<index>`**
> - **`destination`** 属性：指定**从哪个 topic 消费消息**（此处 `products`）；
> - **`group`** 属性：指定把该微服务的实例**加入哪个 consumer group**（此处 `productsGroup`）。**这意味着发到 `products` topic 的消息只会被 Spring Cloud Stream 投递给 product 微服务的其中一个实例。**

###### Retries and dead-letter queues（p611）

- 若消费者处理消息失败，**该消息可能被重新排队给失败的消费者，直到成功**。
- 若**消息内容非法**（**poisoned message**），**该消息会阻塞消费者处理其他消息**，直到被手工移除。
- 若失败源于**临时性问题**（例如**临时网络错误导致连不上数据库**），**重试若干次后处理多半会成功**。
- 因此必须能**指定重试次数**，超过后**把消息移到另一处存储以供故障分析与纠正**——通常是**专门的队列：dead-letter queue（死信队列）**。
- 为**避免临时故障时压垮基础设施**，必须能**配置重试频率，最好是重试间隔递增**。

```yaml
spring.cloud.stream.bindings.messageProcessor-in-0.consumer:
  maxAttempts: 3
  backOffInitialInterval: 500
  backOffMaxInterval: 1000
  backOffMultiplier: 2.0
spring.cloud.stream.rabbit.bindings.messageProcessor-in-0.consumer:
  autoBindDlq: true
  republishToDlq: true
spring.cloud.stream.kafka.bindings.messageProcessor-in-0.consumer:
  enableDlq: true
```

> [!note] 上例：**重试 3 次**后才把消息放进死信队列。**第一次重试在 500 ms 后**，**另外两次在 1000 ms 后**。
> **启用死信队列是 binder 相关的**，所以 **RabbitMQ 与 Kafka 各有一套配置**。

###### Guaranteed order and partitions（p612）

- 若业务逻辑**要求消息按发送顺序被消费和处理**，就**不能用多实例来提升处理性能**（例如**不能用 consumer group**）——**有时会导致不可接受的延迟**。
- **用分区（partitions）**可以在**保证投递顺序**的同时**不损失性能与可伸缩性**。
- 多数情况下，**严格顺序只对「影响同一业务实体的消息」有要求**：影响 product ID 1 的消息通常**可以独立于**影响 product ID 2 的消息处理 → **只需保证同一 product ID 的消息有序**。
- 解法：**给每条消息指定一个 key**，消息系统用它**保证同 key 消息之间的顺序**。做法是**在 topic 内引入 sub-topic（即 partition）**：**消息系统按 key 把消息放进特定分区**；**同 key 的消息总进同一个分区**；**消息系统只需保证同一分区内的投递顺序**。
- 做法：**在一个 consumer group 内为每个分区配置一个消费者实例**。**增加分区数 → 消费者可以增加实例数 → 提升处理性能且不丢投递顺序**（图 7.10，p613：**Key=123 的消息总进 `Products-1`，Key=456 总进 `Products-2`**）。

**发布侧**（product-composite）：

```yaml
spring.cloud.stream.bindings.products-out-0.producer:
  partition-key-expression: headers['partitionKey']
  partition-count: 2
```

> key 取自名为 **`partitionKey`** 的消息 header；**使用 2 个分区**。

**消费侧**（product）：

```yaml
spring.cloud.stream.bindings.messageProcessor-in-0:
  destination: products
  group:productsGroup
  consumer:
    partitioned: true
    instance-index: 0
```

> 该消费者**只消费分区号 0（第一个分区）的消息**。

##### 7.4.2 Defining topics and events（p614）

- Spring Cloud Stream 基于 **publish and subscribe** 模式：**发布者把消息发到 topic，订阅者订阅自己感兴趣的 topic**。
- **本书每种实体一个 topic**：**`products`、`recommendations`、`reviews`**。
- 消息系统处理的消息通常由 **headers + body** 组成。**事件（event）是描述「发生了什么」的消息**；对事件而言，**消息体可用来描述事件类型、事件数据与事件发生的时间戳**。

**本书对 event 的定义（4 要素）**：

| 要素 | 说明 |
|---|---|
| **事件类型** | 例如 create 或 delete 事件 |
| **key** | 标识数据的键，例如 product ID |
| **data** | 事件中的实际数据 |
| **timestamp** | 事件发生的时间 |

```java
public class Event<K, T> {
    public enum Type {CREATE, DELETE}
    private Event.Type eventType;
    private K key;
    private T data;
    private ZonedDateTime eventCreatedAt;

    public Event() {
        this.eventType = null;
        this.key = null;
        this.data = null;
        this.eventCreatedAt = null;
    }
    public Event(Type eventType, K key, T data) {
        this.eventType = eventType;
        this.key = key;
        this.data = data;
        this.eventCreatedAt = now();
    }
    public Type getEventType() { return eventType; }
    public K getKey() { return key; }
    public T getData() { return data; }
    public ZonedDateTime getEventCreatedAt() { return eventCreatedAt; }
}
```

- `Event` 是**泛型类**，按 `key`（`K`）与 `data`（`T`）的类型参数化；
- **事件类型声明为枚举**，允许值为 **`CREATE` 与 `DELETE`**；
- 两个构造器（一个空、一个可初始化 type/key/data）；
- 最后是各成员变量的 getter。

##### 7.4.3 Changes in the Gradle build files（p616）

```groovy
dependencies {
  implementation 'org.springframework.cloud:spring-cloud-starter-stream-rabbit'
  implementation 'org.springframework.cloud:spring-cloud-starter-stream-kafka'
  testImplementation 'org.springframework.cloud:spring-cloud-stream::test-binder'
}
```

```groovy
ext {
    springCloudVersion = "2020.0.3"
}
dependencyManagement {
    imports {
        mavenBom "org.springframework.cloud:spring-cloud-dependencies:${springCloudVersion}"
    }
}
```

> [!note] `spring-cloud-stream::test-binder` 是 **product-composite 项目**需要的**测试依赖**，用于引入测试支持。

##### 7.4.4 Consuming events in the core services（p617）

4 件事：① 声明消费各核心服务 topic 上事件的 **message processors** ② 改服务实现以使用响应式持久层 ③ 加消费事件所需配置 ④ 改测试以测试事件的异步处理。

###### Declaring message processors（p617）

**各核心微服务里用于创建/删除实体的 REST API 已被 message processor 取代**——它消费该实体 topic 上的 create / delete 事件。

```java
@Configuration
public class MessageProcessorConfig {
  private final ProductService productService;
  @Autowired
  public MessageProcessorConfig(ProductService productService) {
    this.productService = productService;
  }
  @Bean
  public Consumer<Event<Integer,Product>> messageProcessor() {
    ...
```

- 类用 **`@Configuration`** 标注，告诉 Spring 在类里找 Spring bean；
- 构造器注入 `ProductService` 接口的实现——**`productService` bean 含在底层数据库实际创建和删除 product 实体的业务逻辑**；
- message processor 声明为一个**实现 `Consumer` 函数式接口的 Spring bean**，**输入参数类型为 `Event<Integer,Product>`**。

```java
return event -> {
  switch (event.getEventType()) {
    case CREATE:
      Product product = event.getData();
      productService.createProduct(product).block();
      break;
    case DELETE:
      int productId = event.getKey();
      productService.deleteProduct(productId).block();
      break;
    default:
      String errorMessage = "Incorrect event type: " + event.getEventType() + ", expected a CREATE or DELETE event";
      throw new EventProcessingException(errorMessage);
  }
};
```

> [!warning] 原文排版错乱（标注）
> 语料 p618 的 `case DELETE:` 分支**排版严重错乱**——`break`、`int productId = ...`、`productService.deleteProduct(productId).block();`、`;` 四部分的顺序被打散成 `break` / 空行 / `int productId = event.getKey();` / `productService.deleteProduct(productId).block();` / `;`。**上面是按语义还原后的正确形式。**

- 用 `switch` 按事件类型**创建或删除** product 实体；
- 用注入的 `productService` bean 执行实际的 create / delete；
- **若事件类型既非 create 也非 delete，则抛异常。**

> [!abstract] **为什么这里要调 `block()`（重要）**（p619）
> 为了**能把 `productService` bean 抛出的异常传播回消息系统**，我们**对它返回的响应调用 `block()`**——这确保 **message processor 会等待 `productService` 在底层数据库完成创建或删除**。
> **不调 `block()` 就无法传播异常**，**消息系统也就无法重新排队失败的消息或把它移入死信队列**——**消息会被静默丢弃**。

> [!note] 通常认为**调用 `block()` 在性能与可伸缩性上是坏实践**。但此处**并行处理的入站消息很少（如上所述，每个分区一条）**，**并发阻塞的线程很少**，**不会对性能或可伸缩性产生负面影响**。

###### Changes in the service implementations（p619）

product 与 recommendation 的 create/delete 实现**已重写为使用 MongoDB 的非阻塞响应式持久层**：

```java
@Override
public Mono<Product> createProduct(Product body) {
  if (body.getProductId() < 1) {
    throw new InvalidInputException("Invalid productId: " + body.getProductId());
  }
  ProductEntity entity = mapper.apiToEntity(body);
  Mono<Product> newEntity = repository.save(entity)
    .log(LOG.getName(), FINE)
    .onErrorMap(
      DuplicateKeyException.class,
      ex -> new InvalidInputException("Duplicate key, Product Id: " + body.getProductId()))
    .map(e -> mapper.entityToApi(e));
  return newEntity;
}
```

> [!note] **`onErrorMap()`** 用来把持久层异常 **`DuplicateKeyException`** 映射成我们自己的 **`InvalidInputException`**。
> **review 服务（JPA 阻塞持久层）的 create 与 delete 方法也按 Dealing with blocking code 一节同样的方式更新了。**

###### Adding configuration for consuming events（p620）

```yaml
# 1. 声明默认消息系统为 RabbitMQ，默认 content type 为 JSON
spring.cloud.stream:
  defaultBinder: rabbit
  default.contentType: application/json

# 2. 把 message processor 的输入绑定到具体 topic 名
spring.cloud.stream:
  bindings.messageProcessor-in-0:
    destination: products

# 3. 声明 Kafka 与 RabbitMQ 的连接信息
spring.cloud.stream.kafka.binder:
  brokers: 127.0.0.1
  defaultBrokerPort: 9092
spring.rabbitmq:
  host: 127.0.0.1
  port: 5672
  username: guest
  password: guest
---
spring.config.activate.on-profile: docker
spring.rabbitmq.host: rabbitmq
spring.cloud.stream.kafka.binder.brokers: kafka
```

- **default profile**：不用 Docker、跑在 localhost 时用 **IP `127.0.0.1`**；
- **docker profile**：在 Docker / Docker Compose 里运行时用的 hostname——**`rabbitmq` 与 `kafka`**。
- 除此之外，消费端配置还指定 **consumer groups、重试处理、死信队列、分区**（见 7.4.1）。

###### Changes in the test code（p621）

核心服务现在**通过接收事件来创建/删除实体**，所以测试**要发事件而不是调 REST API**。把 message processor bean 注入成员变量：

```java
@SpringBootTest
class ProductServiceApplicationTests {
  @Autowired
  @Qualifier("messageProcessor")
  private Consumer<Event<Integer, Product>> messageProcessor;
```

> [!note] 用 **`@Qualifier`** 指定要注入的是**名为 `messageProcessor` 的 `Consumer` 函数**，而不是任意一个 `Consumer`。

```java
  private void sendCreateProductEvent(int productId) {
    Product product = new Product(productId, "Name " + productId, productId, "SA");
    Event<Integer, Product> event = new Event(CREATE, productId, product);
    messageProcessor.accept(event);
  }
  private void sendDeleteProductEvent(int productId) {
    Event<Integer, Product> event = new Event(DELETE, productId, null);
    messageProcessor.accept(event);
  }
```

> [!tip] 用 `Consumer` 函数式接口声明的 **`accept()`** 方法调用 message processor——**这意味着测试中绕过了消息系统，直接调用 message processor**。

##### 7.4.5 Publishing events in the composite service（p622）

3 步：① 在 integration 层发布事件 ② 加发布事件的配置 ③ 改测试以测试事件发布。

###### Publishing events in the integration layer（p623）

```java
  @Override
  public Mono<Product> createProduct(Product body) {
    return Mono.fromCallable(() -> {
      sendMessage("products-out-0", new Event(CREATE, body.getProductId(), body));
      return body;
    }).subscribeOn(publishEventScheduler);
  }

  private void sendMessage(String bindingName, Event event) {
    Message message = MessageBuilder.withPayload(event)
      .setHeader("partitionKey", event.getKey())
      .build();
    streamBridge.send(bindingName, message);
  }
```

- helper 方法 `sendMessage()` 接受**一个输出 binding 名**与**一个事件对象**。**binding 名 `products-out-0` 会在下面的配置里绑定到 product 服务的 topic**；
- **`sendMessage()` 调用 `streamBridge` 是阻塞代码**，所以它**在专用 scheduler `publishEventScheduler` 提供的线程上执行**——**与 review 微服务里处理阻塞 JPA 代码用的是同一套思路**；
- `sendMessage()` 创建 `Message` 对象，**设置 payload 与 `partitionKey` header**，最后**用 `streamBridge` 把事件发给消息系统**，由它**发布到配置里定义的 topic**。

> [!note] **composite 服务实现类无需改动——都由 integration 层代劳了！**

###### Adding configuration for publishing events（p624）

```yaml
spring.cloud.stream:
  bindings:
    products-out-0:
      destination: products
    recommendations-out-0:
      destination: recommendations
    reviews-out-0:
      destination: reviews
```

用分区时还要指定分区 key 与分区数：

```yaml
spring.cloud.stream.bindings.products-out-0.producer:
  partition-key-expression: headers['partitionKey']
  partition-count: 2
```

（声明默认 binder 为 rabbit、默认 content type 为 JSON、以及 Kafka/RabbitMQ 连接信息，**与消费端相同**。）

###### Changes in the test code（p625）

- **测试异步事件驱动微服务天然困难**：测试通常需要**以某种方式与异步后台处理同步**才能验证结果。
- **Spring Cloud Stream 提供了 test binder 支持**：**可以在测试中不使用任何消息系统**，就验证**发送了哪些消息**。
- 测试支持包含 **`OutputDestination`** helper 类，可**获取测试期间发出的消息**。新增测试类 **`MessagingTests`**。

```java
@SpringBootTest
@Import({TestChannelBinderConfiguration.class})
class MessagingTests {
  @Autowired
  private OutputDestination target;
```

```java
private void purgeMessages(String bindingName) {
  getMessages(bindingName);
}

private List<String> getMessages(String bindingName){
  List<String> messages = new ArrayList<>();
  boolean anyMoreMessages = true;
  while (anyMoreMessages) {
    Message<byte[]> message = getMessage(bindingName);
    if (message == null) {
      anyMoreMessages = false;
    } else {
      messages.add(new String(message.getPayload()));
    }
  }
  return messages;
}

private Message<byte[]> getMessage(String bindingName){
  try {
    return target.receive(0, bindingName);
  } catch (NullPointerException npe) {
    LOG.error("getMessage() received a NPE with binding = {}", bindingName);
    return null;
  }
}
```

| 方法 | 作用 |
|---|---|
| `getMessage()` | 用 `OutputDestination` bean（`target`）**从指定 topic 取一条消息** |
| `getMessages()` | 用 `getMessage()` **取回某 topic 的全部消息** |
| `purgeMessages()` | 用 `getMessages()` **清空某 topic 当前的所有消息** |

每个测试开头用 `@BeforeEach` 的 `setup()` **清空所有涉及的 topic**：

```java
  @BeforeEach
  void setUp() {
    purgeMessages("products");
    purgeMessages("recommendations");
    purgeMessages("reviews");
  }
```

```java
@Test
void createCompositeProduct1() {
  ProductAggregate composite = new ProductAggregate(1, "name", 1, null, null, null);
  postAndVerifyProduct(composite, ACCEPTED);

  final List<String> productMessages = getMessages("products");
  final List<String> recommendationMessages = getMessages("recommendations");
  final List<String> reviewMessages = getMessages("reviews");

  // Assert one expected new product event queued up
  assertEquals(1, productMessages.size());
  Event<Integer, Product> expectedEvent =
    new Event(CREATE, composite.getProductId(), new Product(composite.getProductId(), composite.getName(), composite.getWeight(), null));
  assertThat(productMessages.get(0), is(sameEventExceptCreatedAt(expectedEvent)));

  // Assert no recommendation and review events
  assertEquals(0, recommendationMessages.size());
  assertEquals(0, reviewMessages.size());
}
```

> [!tip] `sameEventExceptCreatedAt()` 的由来（p627）
> 测试中**事件创建的具体时间戳无关紧要**。为能**忽略 `eventCreatedAt` 字段的差异来比较实际事件与预期事件**，使用 helper 类 **`IsSameEvent`**；**`sameEventExceptCreatedAt()`** 是它的静态方法，**比较 `Event` 对象，只要除 `eventCreatedAt` 外所有字段相等就视为相等**。

#### 7.5 Running manual tests of the reactive microservice landscape（p628）

三种配置，各一个 Docker Compose 文件：

| 配置文件 | 消息系统 | 分区 |
|---|---|---|
| **`docker-compose.yml`**（默认） | **RabbitMQ** | **不用分区** |
| **`docker-compose-partitions.yml`** | **RabbitMQ** | **每 topic 2 个分区** |
| **`docker-compose-kafka.yml`** | **Kafka** | **每 topic 2 个分区** |

在此之前要先加两个能力：**保存事件（RabbitMQ 场景）** 与 **health API**。

##### 7.5.1 Saving events（p628）

- **用 Kafka 时：事件会保留在 topic 里，即使消费者已处理过**。
- **用 RabbitMQ 时：事件在处理成功后会被移除。**
- 为了能**看到每个 topic 上发布了哪些事件**，把 Spring Cloud Stream 配置为**把发布的事件保存到每个 topic 的一个独立 consumer group：`auditGroup`**：

```yaml
spring.cloud.stream:
  bindings:
    products-out-0:
      destination: products
      producer:
        required-groups: auditGroup
```

> **用 RabbitMQ 时，这会额外创建一些队列，把事件存起来供后续查看。**

##### 7.5.2 Adding a health API（p629）

- 测试**同时使用同步 API 与异步消息**的微服务景观很有挑战——例如**怎么知道一个刚启动的微服务景观（连同数据库与消息系统）何时已准备好处理请求和消息？**
- 解决：给微服务**加 health API**，基于 **Spring Boot 模块 Actuator 的 health endpoint 支持**。
- **默认行为**：**Actuator 的 health endpoint 在该微服务自身以及 Spring Boot 知道的所有依赖都可用时回答 `UP`（HTTP 200）**。Spring Boot 知道的依赖**包括数据库与消息系统**。**若微服务自身或任一依赖不可用，则回答 `DOWN`（HTTP 500）**。
- 还可以**扩展 health endpoint 以覆盖 Spring Boot 不知道的依赖**：本书用它**把三个核心服务的健康状况也纳入 product composite 的 health endpoint**——即 **composite 的 health endpoint 只有在「它自身 + 三个核心微服务」都健康时才返回 `UP`**。**这可以手工使用，也可以由 `test-em-all.bash` 自动用来判断所有微服务及其依赖是否已就绪。**

**integration 层加 helper 方法**（p630）：

```java
public Mono<Health> getProductHealth() {
    return getHealth(productServiceUrl);
}
public Mono<Health> getRecommendationHealth() {
    return getHealth(recommendationServiceUrl);
}
public Mono<Health> getReviewHealth() {
    return getHealth(reviewServiceUrl);
}
private Mono<Health> getHealth(String url) {
    url += "/actuator/health";
    LOG.debug("Will call the Health API on URL: {}", url);
    return webClient.get().uri(url).retrieve().bodyToMono(String.class)
        .map(s -> new Health.Builder().up().build())
        .onErrorResume(ex -> Mono.just(new Health.Builder().down(ex).build()))
        .log(LOG.getName(), FINE);
}
```

**主应用类里注册 composite health check**（p630）：

```java
@Autowired
ProductCompositeIntegration integration; 

@Bean
ReactiveHealthContributor coreServices() {
  final Map<String, ReactiveHealthIndicator> registry = new LinkedHashMap<>();
  registry.put("product", () -> integration.getProductHealth());
  registry.put("recommendation", () -> integration.getRecommendationHealth());
  registry.put("review", () -> integration.getReviewHealth());
  return CompositeReactiveHealthContributor.fromMap(registry);
}
```

**四个微服务的 `application.yml` 里配置 Actuator**（p631）：

```yaml
management.endpoint.health.show-details: "ALWAYS"
management.endpoints.web.exposure.include: "*"
```

- ① **显示健康状态的详情**——不只 `UP`/`DOWN`，还包括**其依赖的信息**；
- ② **通过 HTTP 暴露它的所有 endpoint**。

```bash
curl localhost:8080/actuator/health -s | jq .
```

> [!warning] **安全提醒（p631）**
> 这些配置在**开发期很有用，但在生产系统里通过 actuator endpoint 暴露过多信息可能构成安全问题**。
> **务必计划把生产环境 actuator endpoint 暴露的信息最小化**——例如**把上面的 `"*"` 换成 `health,info`**。

> [!info] 建议复习原书图表：第 632 页 - 图 7.11（Health endpoint response）
> composite 服务报告自己健康（**status = UP**），响应末尾可见**三个核心微服务也都报告为健康**。

##### 7.5.3 Using RabbitMQ without using partitions（p632）

**docker-compose.yml 的改动**——加入 RabbitMQ：

```yaml
  rabbitmq:
    image: rabbitmq:3.8.11-management
    mem_limit: 512m
    ports:
      - 5672:5672
      - 15672:15672
    healthcheck:
      test: ["CMD", "rabbitmqctl", "status"]
      interval: 5s
      timeout: 2s
      retries: 60
```

- 用 **RabbitMQ v3.8.11** 的 Docker 镜像，**含 management plugin 与 Admin Web UI**；
- 暴露**连接 RabbitMQ 的标准端口 5672** 与 **Admin Web UI 的 15672**；
- 加 **health check**，让 Docker 能知道 RabbitMQ 何时可以接受连接；
- **微服务现在声明了对 RabbitMQ 服务的依赖**——**Docker 不会启动微服务容器，直到 RabbitMQ 服务被报告为 healthy**：

```yaml
depends_on:
  rabbitmq:
    condition: service_healthy
```

**手工测试步骤**（p633–635）：

```bash
# 1. 构建并启动
cd $BOOK_HOME/Chapter07
./gradlew build && docker-compose build && docker-compose up -d

# 2. 等景观就绪（反复执行直到返回 UP）
curl -s localhost:8080/actuator/health | jq -r .status

# 3. 创建一个 composite product
body='{"productId":1,"name":"product name C","weight":300,
"recommendations":[
{"recommendationId":1,"author":"author 1","rate":1,"content":"content 1"},
{"recommendationId":2,"author":"author 2","rate":2,"content":"content 2"},
{"recommendationId":3,"author":"author 3","rate":3,"content":"content 3"}
], "reviews":[
{"reviewId":1,"author":"author 1","subject":"subject 1","content":"content 1"},
{"reviewId":2,"author":"author 2","subject":"subject 2","content":"content 2"},
{"reviewId":3,"author":"author 3","subject":"subject 3","content":"content 3"}
]}'
curl -X POST localhost:8080/product-composite -H "Content-Type: application/json" --data "$body"

# 4. 浏览器打开 http://localhost:15672/#/queues，用 guest/guest 登录
# 6. 读取
curl -s localhost:8080/product-composite/1 | jq 
# 7. 删除
curl -X DELETE localhost:8080/product-composite/1
# 8. 再读 → 应得到 404 NotFound
# 10. 收尾
docker-compose down
```

> [!info] 建议复习原书图表：第 634 页 - 图 7.12（List of queues）
> **每个 topic 可以看到三个队列**：① **`auditGroup` 的队列** ② **对应核心微服务所用 consumer group 的队列** ③ **一个死信队列**。**还能看到 `auditGroup` 队列里含有消息——符合预期。**

> [!info] 建议复习原书图表：第 635 页 - 图 7.13（Viewing the message in the queue）
> 点 **`products.auditGroup`** 队列 → 下滚到 **Get messages** 区段展开 → 点 **Get Message(s)** 看队列中的消息。**注意 Payload，以及 header `partitionKey`**——下一节试 RabbitMQ 分区时要用。

> [!note] **Spring Cloud Stream 配合 RabbitMQ 时，会为每个 topic 创建一个 RabbitMQ exchange，并按配置创建一组队列。**

##### 7.5.4 Using RabbitMQ with partitions（p636）

单独的 Docker Compose 文件 **`docker-compose-partitions.yml`**：**每 topic 2 个分区**，并**为每个核心微服务启动两个实例，每个分区一个**。第二个 product 实例配置示例：

```yaml
  product-p1:
    build: microservices/product-service
    mem_limit: 512m
    environment:
      - SPRING_PROFILES_ACTIVE=docker,streaming_partitioned, streaming_instance_1
    depends_on:
      mongodb:
        condition: service_healthy
      rabbitmq:
        condition: service_healthy
```

| 要点 | 说明 |
|---|---|
| 复用同样的源码与 Dockerfile，只是**配置不同** | |
| **Spring profile `streaming_partitioned`** | 加进所有微服务实例的 `SPRING_PROFILES_ACTIVE`，**让它们知道将使用分区** |
| **`streaming_instance_0` / `streaming_instance_1`** | 用不同 profile 把两个 product 实例**分配到不同分区**（第一个用 `_0`，第二个 `product-p1` 用 `_1`） |
| **第二个 product 实例只处理异步事件，不响应 API 调用** | 因为**它的名字（也是 DNS 名）是 `product-p1`**，**不会响应以 `http://product:8080` 开头的 URL 调用** |

```bash
export COMPOSE_FILE=docker-compose-partitions.yml
docker-compose build && docker-compose up -d
# ...创建 productId=1 与 productId=2 两个 composite product...
docker-compose down
unset COMPOSE_FILE
```

> [!info] 建议复习原书图表：第 637 页 - 图 7.14（List of queues）
> 回到 http://localhost:15672/#/queues 会看到**每个分区一个队列**，且 **product 的 audit 队列各含一条消息**——**product ID 1 的事件进了一个分区，product ID 2 的事件进了另一个分区**。

##### 7.5.5 Using Kafka with two partitions per topic（p638）

**Spring Cloud Stream 的一个很酷的特性：把消息系统从 RabbitMQ 换成 Apache Kafka**——**只需把 `spring.cloud.stream.defaultBinder` 的值从 `rabbit` 改成 `kafka`**。由 **`docker-compose-kafka.yml`** 完成（同时把 RabbitMQ 换成 Kafka + ZooKeeper）：

```yaml
kafka:
  image: wurstmeister/kafka:2.12-2.5.0
  mem_limit: 512m
  ports:
    - "9092:9092"
  environment:
    - KAFKA_ADVERTISED_HOST_NAME=kafka
    - KAFKA_ADVERTISED_PORT=9092
    - KAFKA_ZOOKEEPER_CONNECT=zookeeper:2181
  depends_on:
    - zookeeper
zookeeper:
  image: wurstmeister/zookeeper:3.4.6
  mem_limit: 512m
  ports:
    - "2181:2181"
  environment:
    - KAFKA_ADVERTISED_HOST_NAME=zookeeper
```

（Kafka 也配置为**每 topic 2 个分区**，同样**每个核心微服务启动两个实例，每分区一个**。）

```bash
export COMPOSE_FILE=docker-compose-kafka.yml
docker-compose build && docker-compose up -d
# 重复上一节测试：创建 productId=1 与 productId=2 两个产品

# 查看 topic 列表
docker-compose exec kafka /opt/kafka/bin/kafka-topics.sh --zookeeper zookeeper --list

# 查看某 topic 的分区（以 products 为例）
docker-compose exec kafka /opt/kafka/bin/kafka-topics.sh --describe --zookeeper zookeeper --topic products

# 查看某 topic 的全部消息
docker-compose exec kafka /opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic products --from-beginning --timeout-ms 1000

# 查看某 topic 指定分区的全部消息（以分区 1 为例）
docker-compose exec kafka /opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic products --from-beginning --timeout-ms 1000 --partition 1

docker-compose down
unset COMPOSE_FILE
```

> [!note] **Kafka 没有图形化工具**可用于查看 topic、分区与其中的消息，**只能在 Kafka Docker 容器里跑 CLI 命令**（p639 边栏）。
> 输出**最后会有 timeout 异常**——因为**用 1000 ms 的超时结束了命令**（p640）。

> [!info] 建议复习原书图表：第 639 页 - 图 7.15（Viewing a list of topics）
> **以 `error` 前缀开头的 topic 就是对应死信队列的 topic**。
> **看不到 RabbitMQ 场景里的 `auditGroup`**——因为 **Kafka 会把事件保留在 topic 里（即使消费者已处理过），所以不需要额外的 auditGroup**。

> [!abstract] 本章最亮眼的一句话（p641）
> **把消息代理从 RabbitMQ 换成 Kafka，不需要改任何源码，只需改几行 Docker Compose 文件。**

#### 7.6 Running automated tests of the reactive microservice landscape（p641）

`test-em-all.bash` 的两项重要增强：

1. **用新的 health endpoint 判断景观何时可运行**：

```bash
waitForService curl http://$HOST:$PORT/actuator/health
```

2. **新增 `waitForMessageProcessing()` 函数**——**在测试数据准备完成之后调用**，目的就是**等待异步 create 服务完成测试数据的创建**。

三种配置各跑一遍：

```bash
# 1. 默认 docker-compose.yml：RabbitMQ 无分区
unset COMPOSE_FILE
./test-em-all.bash start stop

# 2. RabbitMQ，每 topic 2 个分区
export COMPOSE_FILE=docker-compose-partitions.yml 
./test-em-all.bash start stop
unset COMPOSE_FILE

# 3. Kafka，每 topic 2 个分区
export COMPOSE_FILE=docker-compose-kafka.yml 
./test-em-all.bash start stop
unset COMPOSE_FILE
```

#### 7.7 Summary（p642）

- **用 Spring WebFlux 与 Spring WebClient** 可以开发**非阻塞同步 API**——**处理入站 HTTP 请求与发出站 HTTP 请求都不阻塞任何线程**。
- **用 Spring Data 对 MongoDB 的响应式支持**，可以**非阻塞地访问 MongoDB**——**等待数据库响应时不阻塞任何线程**。
- **Spring WebFlux、Spring WebClient、Spring Data 都依赖 Project Reactor** 提供响应式非阻塞特性。
- **必须使用阻塞代码时**（例如用 **Spring Data for JPA**），可以**把阻塞代码的处理封装起来，调度到专用线程池中执行**。
- **Spring Cloud Stream** 可以开发**同时跑在 RabbitMQ 与 Kafka 上的事件驱动异步服务，且不需要改任何代码**；**通过配置**即可使用 **consumer groups、retries、dead-letter queues、partitions** 来应对异步消息的各种挑战。
- 还学会了**手工与自动地**测试由响应式微服务组成的系统景观。
- 本章是**讲解 Spring Boot 与 Spring Framework 基础特性的最后一章**。
- 接下来：**介绍 Spring Cloud，以及如何用它让服务达到生产就绪——可伸缩、健壮、可配置、安全、有韧性。**

#### 7.8 Questions（p643）

1. 为什么**掌握响应式微服务开发**很重要？
2. 如何在**非阻塞同步 API** 与**事件/消息驱动异步服务**之间做选择？
3. **事件（event）与消息（message）的区别**是什么？
4. 举出**消息驱动异步服务的一些挑战**及应对方式。
5. **下面这个测试为什么不会失败？**（先让它失败，再改正它使其通过）

```java
@Test
void testStepVerifier() {
  StepVerifier.create(Flux.just(1, 2, 3, 4)
    .filter(n -> n % 2 == 0)
    .map(n -> n * 2)
    .log())
    .expectNext(4, 8, 12);
}
```

> [!tip] 答案要点（对照 7.3.1 与 7.3.2 的 `StepVerifier` 用法）
> 1. **缺少终止断言**——`StepVerifier` 的序列**必须由最后的 `verifyComplete()`（或 `verify()`）调用启动**。上面只有 `expectNext(4, 8, 12)`，**没有任何 `verify*` 调用，因此序列根本没被启动，测试自然不会失败**。
> 2. 即便启动，**期望值也是错的**：`Flux.just(1,2,3,4)` 过滤出偶数 2、4，再 ×2 得 **4、8** ——**只有两个元素，不存在 12**。
> 3. 正确写法：`.expectNext(4, 8).verifyComplete();`

6. **用 JUnit 编写响应式代码测试的挑战**是什么？如何应对？

---

## Part II　Leveraging Spring Cloud to Manage Microservices（p645）

> [!abstract] Part II 主线
> 用 **Spring Cloud** 应对「构建分布式系统」的挑战：**服务发现**（**Eureka**）、**边缘服务器**（Spring Cloud Gateway）、**安全**（OAuth 2.0/OIDC）、**集中配置**（Spring Cloud Config）、**韧性**（**Resilience4j**）、**分布式追踪**（Spring Cloud Sleuth + Zipkin）。覆盖第 8–14 章。

> [!tip] Part I 到此结束
> Part I（第 1–7 章）已交付：Spring Boot 骨架 + OpenAPI 文档 + 持久化（JPA/MySQL/MongoDB）+ 响应式（非阻塞同步 API + 事件驱动异步服务）+ Docker 化与自动化测试。

### 第 8 章 Introduction to Spring Cloud（p647）

> [!tip] 本章定位
> **概念导览章，无源码、无需安装工具**。讲 Spring Cloud 的**演进史**（Netflix OSS → 官方替代件），并把第 1 章的 5 个设计模式**映射到本书实际使用的 Spring Cloud 组件**。

本章要介绍如何用 Spring Cloud 实现第 1 章（Design patterns for microservices 一节）里的 5 个设计模式：

| 设计模式 |
|---|
| Service discovery |
| Edge server |
| Centralized configuration |
| Circuit breaker |
| Distributed tracing |

#### 8.1 Technical requirements（p647）

- **本章不含任何源码，因此无需安装任何工具。**

#### 8.2 The evolution of Spring Cloud（p648）

**2015 年 3 月的 1.0 初始版本**，Spring Cloud **主要是 Netflix OSS 工具的一层包装**：

| Netflix OSS 组件 | 角色 |
|---|---|
| **Netflix Eureka** | discovery server |
| **Netflix Ribbon** | 客户端负载均衡器 |
| **Netflix Zuul** | edge server |
| **Netflix Hystrix** | circuit breaker |

- 初始版本**还包含一个配置服务器**，以及**与 Spring Security 的集成**（提供 **OAuth 2.0 保护的 API**）。
- **2016 年 5 月**，Spring Cloud **Brixton release（v1.1）** GA。该版本**带来了基于 Spring Cloud Sleuth 与 Zipkin 的分布式追踪支持**（源自 Twitter）。

自那以后 Spring Cloud 大幅扩张，新增支持包括：

- 基于 **HashiCorp Consul** 与 **Apache Zookeeper** 的服务发现与集中配置；
- 用 **Spring Cloud Stream** 做事件驱动微服务；
- **云厂商**：Microsoft Azure、Amazon Web Services、Google Cloud Platform。

> [!warning] 转折点：2019 年 1 月 Greenwhich（v2.1）
> 自 **Spring Cloud Greenwich（v2.1）** 发布起，**前述部分 Netflix 工具在 Spring Cloud 中被置于维护模式（maintenance mode）**。
> 原因有两方面：**Netflix 不再给其中一些工具加新特性**，且 **Spring Cloud 有了更好的替代方案**。Spring Cloud 项目推荐的替换关系（**必背**）：

| Current component | Replaced by |
|---|---|
| **Netflix Hystrix** | **Resilience4j** |
| **Netflix Hystrix Dashboard / Netflix Turbine** | **Micrometer + monitoring system** |
| **Netflix Ribbon** | **Spring Cloud LoadBalancer** |
| **Netflix Zuul** | **Spring Cloud Gateway** |

> [!note] 到 **2020 年 12 月的 Spring Cloud Ilford（v2020.0.0）** 发布时，**Spring Cloud 中仅剩的 Netflix 组件就是 Netflix Eureka**。

**本书使用的设计模式 → 软件组件映射表**（p649）：

| Design pattern | Software component |
|---|---|
| **Service discovery** | **Netflix Eureka + Spring Cloud LoadBalancer** |
| **Edge server** | **Spring Cloud Gateway + Spring Security OAuth** |
| **Centralized configuration** | **Spring Cloud Configuration Server** |
| **Circuit breaker** | **Resilience4j** |
| **Distributed tracing** | **Spring Cloud Sleuth + Zipkin** |

#### 8.3 Using Netflix Eureka for service discovery（p649）

- **服务发现大概是让一组协作微服务达到生产就绪所需的最重要的支撑功能**。
- discovery service（发现服务）用于**跟踪现有的微服务及其实例**（见第 1 章 Service discovery 一节）。
- **Spring Cloud 支持的第一个发现服务是 Netflix Eureka**——第 9 章会与**基于 Spring Cloud LoadBalancer 的负载均衡器**一起使用。
- 第 9 章会看到：
  - 用 Spring Cloud 时**把微服务注册到 Netflix Eureka 有多容易**；
  - **客户端如何向注册在 Eureka 中的某个实例发 HTTP 请求**（例如调用 RESTful API）；
  - **如何扩容微服务的实例数**；
  - 对某微服务的请求**如何在其可用实例间负载均衡**（**默认基于 round-robin 调度**）。

> [!info] 建议复习原书图表：第 650 页 - 图 8.1（Eureka Web UI）
> 可以看到**已注册了哪些微服务**。**review 服务有 3 个实例可用，其余三个服务各只有 1 个实例。**

#### 8.4 Using Spring Cloud Gateway as an edge server（p651）

- edge server 是**另一个非常重要的支撑功能**：**保护微服务景观**——**对外部隐藏私有服务**，并**在公共 서비스 被外部客户端使用时保护它们**。
- 最初 Spring Cloud 用 **Netflix Zuul v1** 作 edge server；**自 Greenwich 起推荐改用 Spring Cloud Gateway**。
- Spring Cloud Gateway **对关键特性有类似支持**，例如**基于 URL 路径的路由**，以及**通过 OAuth 2.0 与 OpenID Connect（OIDC）保护 endpoint**。

> [!abstract] Zuul v1 vs Spring Cloud Gateway 的关键差别（p651，**必考**）
> **Spring Cloud Gateway 基于非阻塞 API**（Spring 5 + Project Reactor + Spring Boot 2），而 **Netflix Zuul v1 基于阻塞 API**。
> → **Spring Cloud Gateway 应该能处理比 Zuul v1 大得多的并发请求量**，**这对「所有外部流量都要经过它」的 edge server 尤其重要**。

> [!info] 建议复习原书图表：第 652 页 - 图 8.2（Requests being routed through an edge server）
> edge server 把 **URL 路径以 `/product-composite/` 开头**的外部请求**路由到 Product Composite 微服务**。**核心服务 Product、Recommendation、Review 从外部客户端不可达。**

后续章节：

| 章节 | 内容 |
|---|---|
| **第 10 章** | 如何为我们的微服务**搭建 Spring Cloud Gateway** |
| **第 11 章** | 如何用 **Spring Cloud Gateway + Spring Security OAuth2** 以 **OAuth 2.0 与 OIDC** 保护对 edge server 的访问；以及 **Spring Cloud Gateway 如何把调用方的身份信息（如 username 或 email）向下传播给我们的微服务** |

#### 8.5 Using Spring Cloud Config for centralized configuration（p652）

- Spring Cloud 包含 **Spring Cloud Config**，按第 1 章 Central configuration 一节的要求提供**配置文件的集中管理**。
- **支持的后端（backend）**：

| 后端 |
|---|
| **Git 仓库**（例如 GitHub 或 Bitbucket） |
| **本地文件系统** |
| **HashiCorp Vault** |
| **JDBC 数据库** |

- 支持**层次化配置**——例如**把通用配置放在一个公共文件里，把各微服务专属设置放在单独的配置文件里**。
- 支持**检测配置变更并把通知推送给受影响的微服务**——用 **Spring Cloud Bus** 传输通知。**Spring Cloud Bus 是 Spring Cloud Stream 之上的一层抽象**（Spring Cloud Stream 我们已熟悉），因此**开箱支持用 RabbitMQ 或 Kafka 作为传输通知的消息系统**。

> [!info] 建议复习原书图表：第 653 页 - 图 8.3（How Spring Cloud Config fits into the microservice landscape）
> 协作流程 4 步：
> 1. **微服务启动时向配置服务器请求自己的配置**；
> 2. 配置服务器**从（本例中的）Git 仓库取得配置**；
> 3. （可选）**Git 仓库可配置为在 Git commit 被 push 上来时向配置服务器发通知**；
> 4. 配置服务器**用 Spring Cloud Bus 发布变更事件**；**受变更影响的微服务会做出反应并从配置服务器拉取更新后的配置**。

- 此外，Spring Cloud Config **还支持对配置中的敏感信息（如凭据）加密**。
- 详见**第 12 章**。

#### 8.6 Using Resilience4j for improved resilience（p654）

> [!abstract] 前提假设
> 在**规模相当大的协作微服务景观**里，我们必须**假设「总有东西在出问题」**。**失败必须被视为一种常态，系统景观必须被设计成能应对它！**

- 最初 Spring Cloud 自带 **Netflix Hystrix**（久经考验的熔断器）；**自 Greenwich 起推荐用 Resilience4j 替换**。
- **Resilience4j 是一个开源的容错库**，**相比 Hystrix 提供了范围更大的容错机制**：

| 机制 | 用途 |
|---|---|
| **Circuit breaker** | 当**远程服务停止响应**时，**防止连锁失败反应（chain of failure）** |
| **Rate limiter** | **在指定时间段内限制对某服务的请求数量** |
| **Bulkhead** | **限制对某服务的并发请求数量** |
| **Retries** | 处理**不时可能发生的随机错误** |
| **Time limiter** | 避免**等待一个缓慢或无响应服务的响应过久** |

（详见 https://github.com/resilience4j/resilience4j）

- **第 13 章**聚焦 **Resilience4j 的 circuit breaker**，它遵循经典的熔断器设计（状态图见图 8.4，p654）。

> [!info] 建议复习原书图表：第 655 页 - 图 8.4（Circuit breaker state diagram）——**8 步全解读（必背）**
> 1. 熔断器**起始为 Closed（闭合）**状态，**允许请求被处理**；
> 2. **只要请求处理成功，就保持 Closed**；
> 3. **一旦开始出现失败，一个计数器开始累加**；
> 4. 若**在指定时间窗口内达到失败阈值**，熔断器**跳闸（trip）进入 Open（断开）状态，不允许继续处理请求**。**失败阈值与时间窗口都是可配置的**；
> 5. 此时请求会 **Fast Fail（快速失败）**——**立即返回并带一个异常**；
> 6. **经过一段可配置的时间后**，熔断器**进入 Half Open（半开）状态，放行一个请求作为探针（probe）**，看故障是否已解决；
> 7. **若探针请求失败，回到 Open 状态**；
> 8. **若探针请求成功，回到初始的 Closed 状态**，允许处理新请求。

##### 8.6.1 Sample usage of the circuit breaker in Resilience4j（p655）

- 假设有一个 REST 服务 **`myService`**，它被一个用 Resilience4j 实现的熔断器保护着。
- 若该服务**开始产生内部错误**（例如**连不上它所依赖的某个服务**），我们可能得到 **500 Internal Server Error** 响应。
- **经过若干次（可配置的）尝试后，熔断器会打开**，我们会得到一个**快速失败**，返回类似 **`CircuitBreaker 'myService' is open`** 的错误消息。
- **错误解决后**，**在可配置的等待时间之后再次尝试**时，熔断器会**放行一次新尝试作为探针**。**若调用成功，熔断器重新闭合**，即恢复正常。

**用 Spring Boot Actuator 的 health endpoint 监控熔断器状态**（p655）：

```bash
curl $HOST:$PORT/actuator/health -s | jq .components.circuitBreakers
```

> [!info] 建议复习原书图表：第 656 页 - 图 8.5 / 8.6
> **Closed circuit response**（正常工作）与 **Open circuit response**（出问题、熔断器打开）两种响应形态。

#### 8.7 Using Spring Cloud Sleuth and Zipkin for distributed tracing（p657）

- 要理解一个分布式系统（如协作微服务景观）里发生了什么，**关键是能跟踪并可视化「处理一次外部调用时，请求与消息如何在微服务之间流动」**。
- **Spring Cloud Sleuth** 可以**给属于同一处理流程的请求与消息/事件打上共同的 correlation ID**；还能**用 correlation ID 装饰日志记录**，便于追踪**来自同一处理流程、但分属不同微服务的日志记录**。
- **Zipkin**（http://zipkin.io）是一个分布式追踪系统，**Spring Cloud Sleuth 可以把追踪数据发给它存储与可视化**。
- **第 19 章（EFK 集中日志）**会讲**如何用 correlation ID 查找并可视化来自同一处理流程的日志记录**。

> [!abstract] Dapper 术语（p657，**必记**）
> Spring Cloud Sleuth 与 Zipkin 处理分布式追踪信息的基础设施**基于 Google Dapper**（https://ai.google/research/pubs/pub36356）。
> - **一个完整工作流的追踪信息 = trace tree（追踪树）**；
> - **树的子部分（基本工作单元）= spans**。span 又能包含 sub-span，从而形成 trace tree；
> - **correlation ID 称为 `TraceId`**；
> - **一个 span 由自己的唯一 `SpanId` 加上它所属 trace tree 的 `TraceId` 共同标识**。

> [!note] 标准演进简史（p658 边栏）
> - **2010 年**：Google 发表 Dapper 论文（**自 2005 年起内部使用**）；
> - **2016 年**：**OpenTracing** 项目加入 **CNCF**。它**深受 Dapper 影响**，提供**厂商中立的 API 与语言特定库**用于插桩分布式追踪；
> - **2019 年**：**OpenTracing 与 OpenCensus 合并，形成新的 CNCF 项目 OpenTelemetry**。OpenCensus 提供**采集指标与分布式追踪的库**。
> - 延伸阅读：https://opentracing.io 、https://opentelemetry.io 、https://opencensus.io
> - **本书范围：使用 Spring Cloud Sleuth 与 Zipkin 的直接集成。**

> [!info] 建议复习原书图表：第 659 页 - 图 8.7（Sending trace information to Zipkin asynchronously）
> **Spring Cloud Sleuth 可以同步地通过 HTTP 向 Zipkin 发送请求，也可以异步地用 RabbitMQ 或 Kafka 发送。**
> **为避免微服务对 Zipkin 服务器产生运行时依赖，我们更倾向于异步方式。**

> [!info] 建议复习原书图表：第 659 页 - 图 8.8（Trace tree in Zipkin）
> 一次 **HTTP POST 请求经 gateway（我们的 edge server）发到 product-composite 服务**；product-composite **通过向 products、recommendations、reviews 三个 topic 发布 create 事件来响应**。这些事件**被三个核心微服务并行且异步地消费**——即 **product-composite 不等待核心微服务完成工作**。**create 事件中的数据被存入各微服务自己的数据库。**
> 图中还有一些**名为 `unknown` 的极短 span**——**代表与消息代理的交互**（发布或消费一个事件）。

#### 8.8 Summary（p660）

- Spring Cloud 已从**相当以 Netflix OSS 为中心**演进到**如今范围大得多**。
- 本章介绍了**如何用最新版 Spring Cloud Greenwich 的组件**来实现第 1 章描述的若干设计模式——**这些设计模式是让一组协作微服务达到生产就绪所必需的**。
- 下一章：**如何用 Netflix Eureka 与 Spring Cloud LoadBalancer 实现服务发现**。

> [!warning] 原文表述偏差（标注）
> Summary 里写的是「components from the latest release of **Spring Cloud Greenwich**」，但本章正文 8.2 节明确指出 **Greenwich 是 2019 年 1 月的 v2.1**，而**本书实际依赖的是 2020.0.3（Ilford 系）**（见第 7 章 7.4.3 的 `springCloudVersion = "2020.0.3"`）。**「latest release」的说法与 Ilford 的存在不一致，疑为第 1 版遗留措辞。**

#### 8.9 Questions（p660）

1. **Netflix Eureka** 的作用是什么？
2. **Spring Cloud Gateway** 的主要特性有哪些？
3. **Spring Cloud Config 支持哪些后端**？
4. **Resilience4j 提供哪些能力**？
5. 分布式追踪中 **trace tree 与 span** 的概念是做什么用的？**定义它们的那篇论文叫什么**？

### 第 9 章 Adding Service Discovery Using Netflix Eureka（p661）

> [!tip] 本章定位
> 把 **Eureka** 接进微服务景观。先**用实验证明「为什么 DNS 轮询做服务发现不行」**，再讲挑战与 Eureka 的客户端发现模型，然后**搭 Eureka server**、**把微服务接上去**、**配开发用参数**（缩短启动等待），最后**试玩**：扩缩容、以及**Eureka 挂掉后的破坏性测试与自愈**。

#### 9.1 Technical requirements（p661）

- 源码在 **`$BOOK_HOME/Chapter09`**；diff 比较 **`$BOOK_HOME/Chapter07`** 与 **`$BOOK_HOME/Chapter09`**。

> [!note] 术语约定（p662 边栏）
> 严格讲我们说的是「**用于服务发现的**服务」，但**不叫 service discovery service，而简称为 discovery service（发现服务）**。
> **当指代服务发现的一个具体实现（如 Netflix Eureka）时，用 discovery server（发现服务器）**。

#### 9.2 Introducing service discovery（p662）

- **服务发现大概是让一组协作微服务达到生产就绪所需的最重要的支撑功能**。**Netflix Eureka 是 Spring Cloud 支持的第一个发现服务器。**
- 本章会看到：注册有多容易；**客户端如何用 Spring Cloud LoadBalancer 向注册在 Eureka 中的某个实例发 HTTP 请求**；以及如何**扩缩微服务实例**，并跑**破坏性测试**看 Eureka 如何应对各类故障场景。

##### 9.2.1 The problem with DNS-based service discovery（p662）

**为什么不能「启动新实例 + 依赖 DNS 轮询（round-robin DNS）」？**

round-robin DNS 的思路：**微服务的每个实例把自己的 IP 地址注册到 DNS 服务器的同一个名字下**；客户端查询该 DNS 名时，服务器**返回已注册实例的 IP 地址列表**；客户端**用这个列表以轮询方式（一个接一个地用这些 IP）发请求**。

**动手验证**（p663）：

```bash
# 1. 启动第 7 章的系统景观并插入测试数据
cd $BOOK_HOME/Chapter07
./test-em-all.bash start

# 2. 把 review 微服务扩到 2 个实例
docker-compose up -d --scale review=2

# 3. 问 composite product 服务它为 review 微服务找到了哪些 IP
docker-compose exec product-composite getent hosts review
# → 在我的环境里：172.19.0.8 与 172.19.0.9 —— 每个 review 实例一个

# 4.（可选）验证这些 IP 是否正确——分别问每个 review 实例自己的 IP
docker-compose exec --index=1 review cat /etc/hosts
docker-compose exec --index=2 review cat /etc/hosts

# 5. 调几次 product-composite，看它是否用了两个 review 实例
curl localhost:8080/product-composite/1 -s | jq -r .serviceAddresses.rev
```

> [!warning] 结果令人失望（p664，图 9.3）
> **我们只会得到其中一个微服务实例的响应！**

**原因**（p664）：

- **DNS 客户端向 DNS 服务器请求解析一个 DNS 名，收到一组 IP 地址**；
- 接着 **DNS 客户端逐个试这些 IP，直到找到一个能用的**——**多数情况下就是列表里的第一个**；
- **DNS 客户端通常会「抓住」一个能用的 IP 不放**——**它不会按请求做 round-robin**；
- 此外，**无论典型的 DNS 服务器实现，还是 DNS 协议本身，都不适合处理「不断变化、来来去去的微服务实例」**。
- 结论：**DNS 轮询理论上很吸引人，但用于微服务实例的服务发现并不实用。**

```bash
# 收尾
docker-compose down
```

##### 9.2.2 Challenges with service discovery（p665）

我们需要**比纯 DNS 更强一点的东西**来跟踪可用的微服务实例。必须考虑：

| 挑战 |
|---|
| **新实例可能在任何时刻启动** |
| **现有实例可能在任何时刻停止响应并最终崩溃** |
| **有些失败实例过一会儿会恢复，应该重新开始接收流量；有些则不会，应该从服务注册表里移除** |
| **有些微服务实例启动需要时间**——**能收到 HTTP 请求并不代表就应该把流量路由过去** |
| **非预期的网络分区与其他网络相关错误可能在任何时刻发生** |

> [!note] 作者的感叹：**构建一个健壮且具备韧性的发现服务器，说轻了也不是件容易的事。**

##### 9.2.3 Service discovery with Netflix Eureka in Spring Cloud（p666）

- **Netflix Eureka 实现的是「客户端服务发现（client-side service discovery）」**——**客户端运行的软件与发现服务器（Eureka）通信，以获取可用微服务实例的信息**（图 9.4，p666）。

**4 步流程**：

1. **微服务实例启动时**（例如 Review 服务），**把自己注册到某个 Eureka 服务器**；
2. **每个微服务实例定期向 Eureka 服务器发送心跳消息**，告知「我正常、可以接收请求」；
3. **客户端**（例如 Product Composite 服务）**使用客户端库定期向 Eureka 服务查询可用服务的信息**；
4. 客户端**需要向另一个微服务发请求时，它的客户端库里已经有一份可用实例列表**，**可以不问发现服务器就直接挑一个**。**通常按 round-robin 方式挑选**——**依次调用，一轮走完再从头**。

**Spring Cloud 的抽象**：

| 抽象 | 作用 |
|---|---|
| **`DiscoveryClient` 接口** | 与发现服务交互以获取可用服务与实例的信息。**其实现还能自动把 Spring Boot 应用注册到发现服务器。** |
| **`LoadBalancerClient` 接口** | 给「想通过负载均衡器向发现服务中已注册实例发请求」的客户端用 |

- **Spring Boot 在启动时能自动发现 `DiscoveryClient` 接口的实现**，所以**只需引入对应实现的依赖**即可连上发现服务器。对 Netflix Eureka，微服务用的依赖是 **`spring-cloud-starter-netflix-eureka-client`**。
- **标准响应式 HTTP 客户端 `WebClient` 可以配置为使用 `LoadBalancerClient` 实现**：**在一个返回 `WebClient.Builder` 对象的 `@Bean` 声明上加 `@LoadBalanced` 注解**，就会**把一个 `LoadBalancerClient` 实现作为 `ExchangeFilterFunction` 注入该 Builder 实例**。

> [!note] 第 17 章会看**另一种思路**：**用 Kubernetes 的服务器端服务概念**提供发现服务。
> Spring Cloud 也有支持 **Apache ZooKeeper** 或 **HashiCorp Consul** 作为发现服务器的 `DiscoveryClient` 实现。

#### 9.3 Setting up a Netflix Eureka server（p668）

用 Spring Cloud 搭 Eureka server **非常简单**，6 步：

1. **用 Spring Initializr 创建 Spring Boot 项目**（见第 3 章 3.3.1）；
2. 加依赖 **`spring-cloud-starter-netflix-eureka-server`**；
3. 给应用类加 **`@EnableEurekaServer`** 注解；
4. 加一个 **Dockerfile**——与微服务用的类似，**只是导出 Eureka 默认端口 `8761`** 而不是微服务的默认端口 `8080`；
5. 把 Eureka server 加进三个 Docker Compose 文件（`docker-compose.yml`、`docker-compose-partitions.yml`、`docker-compose-kafka.yml`）：

```yaml
eureka:
  build: spring-cloud/eureka-server
  mem_limit: 512m
  ports:
    - "8761:8761"
```

6. 最后加配置——见 9.5 节。

Eureka server 源码在 **`$BOOK_HOME/Chapter09/spring-cloud/eureka-server`**。

#### 9.4 Connecting microservices to a Netflix Eureka server（p668）

**要让微服务实例注册进 Eureka server**，3 步：

1. **`build.gradle` 加依赖**：

```groovy
implementation 'org.springframework.cloud:spring-cloud-starter-netflix-eureka-client'
```

> [!warning] 原文笔误（标注）
> 书中此处写作 **`Implementation '...'`**（首字母大写 I）。**Groovy/Gradle 关键字应为小写 `implementation`。原样指明。**

2. **单微服务测试时不希望依赖 Eureka server 已启动**，所以**在所有 Spring Boot 测试（即用 `@SpringBootTest` 标注的 JUnit 测试）里禁用 Netflix Eureka**：

```java
@SpringBootTest(webEnvironment=RANDOM_PORT, properties = {"eureka.client.enabled=false"})
```

3. 加配置（见 9.5 节）。

> [!abstract] 最重要的一个属性：`spring.application.name`
> 它**用来给每个微服务一个「虚拟主机名（virtual hostname）」**——**Eureka 服务用它来标识每个微服务**。
> **Eureka 客户端会在「用于向该微服务发 HTTP 调用的 URL」中使用这个虚拟主机名**。

**要让 product-composite 能通过 Eureka server 查到可用的微服务实例**，还要做 4 件事：

**1. 在主应用类 `ProductCompositeServiceApplication` 里加一个 Spring bean，创建具备负载均衡能力的 `WebClient.Builder`**：

```java
@Bean
@LoadBalanced
public WebClient.Builder loadBalancedWebClientBuilder() {
    return WebClient.builder();
}
```

**2. integration 类 `ProductCompositeIntegration` 通过构造器注入该 builder**：

```java
private WebClient webClient;
@Autowired
public ProductCompositeIntegration(
  WebClient.Builder webClientBuilder, 
  ...
) {
  this.webClient = webClientBuilder.build();
  ...
}
```

> [!note] **`WebClient` 一旦构建就是不可变的**——**可以被并发请求复用，不必担心它们互相踩踏。**

**3. 干掉 `application.yml` 里硬编码的可用微服务配置**（p670）：

```yaml
app:
  product-service:
    host: localhost
    port: 7001
  recommendation-service:
    host: localhost
    port: 7002
  review-service:
    host: localhost
    port: 7003
```

**4. integration 类里处理硬编码配置的代码被简化，替换成「核心微服务 API 的基础 URL 声明」**：

```java
private static final String PRODUCT_SERVICE_URL = "http://product";
private static final String RECOMMENDATION_SERVICE_URL = "http://recommendation";
private static final String REVIEW_SERVICE_URL = "http://review";
```

> [!tip] 这些 URL 里的主机名**不是真正的 DNS 名**，而是**微服务向 Eureka server 注册自己时使用的虚拟主机名**，即 **`spring.application.name` 属性的值**。

#### 9.5 Setting up the configuration for development use（p671）

> [!warning] 这是搭 Eureka 最棘手的部分
> Eureka **高度可配置**，可为多种用例设置，并提供**健壮、有韧性、容错的运行时特性**。**这种灵活性与健壮性的一个副作用是：配置选项多得几乎让人无从下手。**
> 好在 **Eureka 对大多数可配参数都有不错的默认值**——**至少在生产环境使用时如此**。

**开发期的问题**：默认值会造成**很长的启动等待**。例如**客户端要成功发起第一次对「已注册到 Eureka 的实例」的调用，可能要等很久**——**使用默认配置值时可能经历长达 2 分钟的等待**。

**等待的原因**：**相关进程需要彼此同步注册信息**——**微服务实例要向 Eureka server 注册，客户端要从 Eureka server 收集信息**。**这种通信主要基于心跳，默认每 30 秒一次**；**还涉及几层缓存，拖慢了更新的传播**。

> [!abstract] 本书策略（p671）
> **使用一套把这个等待时间最小化的配置**——**这在开发期很有用**。
> **在生产环境，应以默认值作为起点！**

##### 9.5.1 Eureka configuration parameters（p672）

配置参数分三组：

| 前缀 | 针对 |
|---|---|
| **`eureka.server.`** | **Eureka 服务器**的参数 |
| **`eureka.client.`** | **Eureka 客户端**的参数——**想与 Eureka server 通信的客户端** |
| **`eureka.instance.`** | **Eureka 实例**的参数——**想把自己注册进 Eureka server 的微服务实例** |

部分参数见 Spring Cloud Netflix 文档：https://docs.spring.io/spring-cloud-netflix/docs/current/reference/html/

> [!tip] 想看完整参数列表，作者建议直接读源码
> - **Eureka server 参数**：看 **`org.springframework.cloud.netflix.eureka.server.EurekaServerConfigBean`** 类取默认值，看 **`com.netflix.eureka.EurekaServerConfig`** 接口取相关文档；
> - **Eureka client 参数**：看 **`org.springframework.cloud.netflix.eureka.EurekaClientConfigBean`** 类（默认值 + 文档）；
> - **Eureka instance 参数**：看 **`org.springframework.cloud.netflix.eureka.EurekaInstanceConfigBean`** 类（默认值 + 文档）。

> [!warning] 高可用提醒（p672 边栏）
> **本书只用一个 Eureka server 实例——这在开发环境没问题。在生产环境，你应始终使用两个或更多实例以保证 Eureka server 的高可用。**

##### 9.5.2 Configuring the Eureka server（p673）

```yaml
server:
  port: 8761
eureka:
  instance:
    hostname: localhost
  client:
    registerWithEureka: false
    fetchRegistry: false
    serviceUrl:
      defaultZone: http://${eureka.instance.hostname}:${server.port}/eureka/
  server:
    waitTimeInMsWhenSyncEmpty: 0
    response-cache-update-interval-ms: 5000
```

- 前两部分（`eureka.instance` + `eureka.client`）是**独立（standalone）Eureka server 的标准配置**：**不注册自己、不拉取注册表**；
- 最后两个 `eureka.server` 参数——**`waitTimeInMsWhenSyncEmpty`** 与 **`response-cache-update-interval-ms`**——**用于把启动时间最小化**。

##### 9.5.3 Configuring clients to the Eureka server（p673）

```yaml
eureka:
  client:
    serviceUrl:
      defaultZone: http://localhost:8761/eureka/
    initialInstanceInfoReplicationIntervalSeconds: 5
    registryFetchIntervalSeconds: 5
  instance:
    leaseRenewalIntervalInSeconds: 5
    leaseExpirationDurationInSeconds: 5
---
spring.config.activate.on-profile: docker
eureka.client.serviceUrl.defaultZone: http://eureka:8761/eureka/
```

- **`eureka.client.serviceUrl.defaultZone`** 用来**找到 Eureka server**：**不用 Docker 时用 hostname `localhost`**，**在 Docker 里以容器方式运行时用 `eureka`**；
- **其余参数用于把启动时间最小化，并缩短「已停止的微服务实例被注销」所需的时间**。

| 参数 | 作用（推测/用途归类） |
|---|---|
| `initialInstanceInfoReplicationIntervalSeconds: 5` | 初始实例信息复制到 server 的间隔 |
| `registryFetchIntervalSeconds: 5` | 客户端拉取注册表的间隔 |
| `leaseRenewalIntervalInSeconds: 5` | 实例续约（心跳）间隔 |
| `leaseExpirationDurationInSeconds: 5` | 租约过期时长（超过则剔除实例） |

#### 9.6 Trying out the discovery service（p674）

```bash
# 1. 构建 Docker 镜像
cd $BOOK_HOME/Chapter09
./gradlew build && docker-compose build

# 2. 启动系统景观并跑常规测试
./test-em-all.bash start
```

##### 9.6.1 Scaling up（p675）

```bash
# 1. 再拉起两个 review 实例（共 3 个）
docker-compose up -d --scale review=3
# 因为已经有 1 个实例在跑，所以会新起 2 个

# 2. 浏览 http://localhost:8761/ ，在 Eureka Web UI 里应能看到 3 个 review 实例（图 9.6）

# 3. 判断新实例是否已起来的一种方式
docker-compose logs review | grep Started 

# 4. 也可以直接用 Eureka 暴露的 REST API 列出实例 ID
curl -H "accept:application/json" localhost:8761/eureka/apps -s | jq -r .applications.application[].instance[].instanceId

# 5. test-em-all.bash 里新增了测试，验证能访问 Eureka 的 REST API 且它报告 4 个实例
assertCurl 200 "curl -H "accept:application/json" $HOST:8761/eureka/apps -s"
assertEqual 4 $(echo $RESPONSE | jq ".applications.application | length")

# 6. 试客户端负载均衡：连发几次请求，看响应里 review 服务的地址
curl localhost:8080/product-composite/1 -s | jq -r .serviceAddresses.rev

# 7. 看 review 实例的日志
docker-compose logs review | grep getReviews
```

> [!info] 建议复习原书图表：第 677 页 - 图 9.9 / 9.10
> **每次响应里 review 服务的地址都在变**——**负载均衡器用 round-robin 逻辑依次调用可用的 review 实例**。
> 日志里可以看到 **review_1、review_2、review_3 三个实例轮流响应了请求**。

##### 9.6.2 Scaling down（p677）

```bash
# 1. 模拟一个实例意外停止
docker-compose up -d --scale review=2

# 2. 实例停止后有一小段时间调用 API 可能失败
curl localhost:8080/product-composite/1 -m 2
```

> [!warning] 为什么会有短暂失败窗口（p678，**关键**）
> **「丢失的实例」的信息传播到客户端（product-composite 服务）需要时间**。**在这段时间内，客户端负载均衡器仍可能挑到那个已不存在的实例。**
> 防止办法：**使用超时与重试等韧性机制**——**第 13 章（Resilience4j）**会讲如何应用。
> 这里先用 **`-m 2`** 给 curl 指定超时——**最多等 2 秒**。若发生超时（客户端负载均衡器试图调用一个已不存在的实例），会得到超时响应（图 9.11）。

> [!info] 建议复习原书图表：第 678 页 - 图 9.12
> 其余时间应能从**剩下两个实例**得到正常响应，即 **`serviceAddresses.rev` 字段包含两个实例的地址**。示例输出里**可以看到两个不同的容器名与 IP 地址**，说明**请求被两个剩余实例分别服务**。

##### 9.6.3 Disruptive tests with the Eureka server（p678）

**如果 Eureka server 崩溃会怎样？**

> [!abstract] 理论预期（p679）
> **只要客户端在 Eureka server 停止之前已经读过可用微服务实例的信息，它们就没问题——因为它们在本地缓存了这些信息。**
> 但是：**新实例不会被客户端知晓**；**正在运行的实例被终止时客户端也不会收到通知**。因此**对已不再运行的实例的调用会导致失败**。

###### Stopping the Eureka server（p679）

```bash
# 1. 停掉 Eureka server，保留两个 review 实例
docker-compose up -d --scale review=2 --scale eureka=0

# 2. 调几次 API，取 review 服务的地址
curl localhost:8080/product-composite/1 -s | jq -r .serviceAddresses.rev
```

> [!info] 建议复习原书图表：第 679 页 - 图 9.13
> **响应与停 Eureka 之前一样，仍包含两个 review 实例的地址**——**这证明：即使 Eureka server 已不再运行，客户端仍可调用已存在的实例。**

###### Stopping a review instance（p679）

```bash
# 1. 终止两个 review 实例中的一个
docker-compose up -d --scale review=1 --scale eureka=0

# 2. 验证 review 服务的地址「每隔一次为空」
curl localhost:8080/product-composite/1 -s | jq -r .serviceAddresses.rev
```

> [!warning] 现象与原因（p680）
> **因为没有任何 Eureka server 在运行，客户端（product-composite）不会被告知「其中一个 review 实例已消失」**——**它仍以为有两个实例在运行**。
> → **每隔一次的调用会去调那个已不存在的 review 实例**，导致**来自客户端的响应里不含 review 服务的任何信息**——**review 服务的 service address 为空**。
> **这可以通过超时与重试等韧性机制避免。**

###### Starting up an extra instance of the product service（p680）

```bash
# 启动一个新的 product 服务实例
docker-compose up -d --scale review=1 --scale eureka=0 --scale product=2

# 调 API 几次，取 product 服务地址
curl localhost:8080/product-composite/1 -s | jq -r .serviceAddresses.pro
```

> [!info] 建议复习原书图表：第 681 页 - 图 9.14
> **因为没有 Eureka server 在运行，客户端不会被告知新的 product 实例**——**所有调用都会打到第一个实例上**。

> [!warning] 原文步骤编号错乱（标注）
> 该小节的步骤 1 与步骤 2 的文字被打散：命令 `docker-compose up -d --scale review=1 --scale eureka=0 --scale product=2` 出现在「步骤 2」的位置，而 `curl ...` 命令的标题又插在中间。**上面按语义整理为「先启动，再验证」。**

###### Starting up the Eureka server again（p681）

```bash
# 1. 重新拉起 Eureka server
docker-compose up -d --scale review=1 --scale eureka=1 --scale product=2

# 2. 调几次，取 product 与 review 服务的地址
curl localhost:8080/product-composite/1 -s | jq -r .serviceAddresses

# 3. 收尾
docker-compose down
```

**验证自愈（self-healing）**：

- **所有调用都打到剩下那个 review 实例**——说明**客户端已检测到第二个 review 实例已消失**；
- **对 product 服务的调用在两个 product 实例间负载均衡**——说明**客户端已检测到有两个 product 实例可用**。

> [!info] 建议复习原书图表：第 681–682 页 - 图 9.15 / 9.16
> 响应中**review 实例地址相同，两个 product 实例地址不同**。
> **IP `192.168.128.3` 与 `192.168.128.7` 属于两个 product 实例；`192.168.128.9` 是剩下那个唯一 review 实例的 IP。**

> [!note] Eureka 高可用进阶（p682）
> **Eureka server 提供了非常健壮、有韧性的发现服务实现。若想要更高的可用性，可以启动多个 Eureka server 并配置它们互相通信**——详见 https://docs.spring.io/spring-cloud-netflix/docs/current/reference/html/#spring-cloud-eureka-server-peer-awareness

#### 9.7 Summary（p682）

- 先看了一个**简单的基于 DNS 的服务发现方案的不足**，以及**一个健壮且有韧性的服务发现方案必须能应对的挑战**。
- **Netflix Eureka 是一个非常能干的服务发现方案**，提供**健壮、有韧性、容错的运行时特性**；但**要正确配置它可能有挑战，尤其想要顺畅的开发者体验时**。
- **有了 Spring Cloud，搭建 Eureka server 以及改造基于 Spring Boot 的微服务都变得容易**——**既能在启动时向 Eureka 注册自己**，**又能在作为其他微服务的客户端时跟踪可用的微服务实例**。
- 下一章：**用 Spring Cloud Gateway 作为 edge server 处理外部流量**。

#### 9.8 Questions（p682）

1. **把一个用 Spring Initializr 创建的 Spring Boot 应用变成一个全功能的 Netflix Eureka server，需要什么？**
2. **让一个基于 Spring Boot 的微服务在启动时自动向 Netflix Eureka 注册自己，需要什么？**
3. **让一个基于 Spring Boot 的微服务能够调用另一个已注册在 Netflix Eureka server 中的微服务，需要什么？**
4. 假设你有一个运行中的 Eureka server、微服务 A 的 1 个实例、微服务 B 的 2 个实例，所有实例都向 Eureka 注册。微服务 A 根据从 Eureka 得到的信息向微服务 B 发 HTTP 请求。**依次发生以下事件时会怎样？**
   - Eureka server 崩溃
   - 微服务 B 的其中一个实例崩溃
   - 微服务 A 的一个新实例启动
   - 微服务 B 的一个新实例启动
   - Eureka server 重新启动

> [!tip] 答案要点（对照 9.6.3）
> 1. **Eureka 崩溃**：A 仍能调用 B 的已缓存实例（本地缓存），但**不会收到任何变更通知**；
> 2. **B 的一个实例崩溃**：A 不知情，**仍以为有 2 个 B 实例** → **每隔一次调用打到已不存在的实例 → 失败/超时**；
> 3. **A 的新实例启动**：**无法注册**，也拿不到注册表（若它没缓存）；
> 4. **B 的新实例启动**：**无法注册，不会被 A 发现**；
> 5. **Eureka 重新启动**：B 的新实例完成注册，A 重新拉取注册表 → **检测到 B 已少一个实例、A/B 多了新实例** → **系统自愈**。

### 第 10 章 Using Spring Cloud Gateway to Hide Microservices behind an Edge Server（p685）

> [!tip] 本章定位
> 加 **服务网关**（edge server）。**只有 edge server 暴露到 Docker 引擎之外**；**product-composite 与 Eureka 也改为通过 edge server 暴露**；**三个核心服务（product / recommendation / review）从外部隐藏**。
> 核心知识：**路由规则三要素（predicates / filters / destination URI）+ ID**、**`lb://` 协议走客户端负载均衡**、**Swagger UI 背后的反向代理 URL 改写**、**基于 Host header 的路由**。

#### 10.1 Technical requirements（p686）

- 源码在 **`$BOOK_HOME/Chapter10`**；diff 比较 **`$BOOK_HOME/Chapter09`** 与 **`$BOOK_HOME/Chapter10`**。

#### 10.2 Adding an edge server to our system landscape（p686）

> [!info] 建议复习原书图表：第 686 页 - 图 10.1（Adding an edge server）
> **外部客户端把所有请求都发给 edge server**。edge server **可以基于 URL 路径路由入站请求**：例如 **URL 以 `/product-composite/` 开头的请求路由到 product composite 微服务**，**以 `/eureka/` 开头的请求路由到基于 Netflix Eureka 的发现服务器**。

**关键改动**：第 9 章里我们把 **product-composite 服务与 Eureka 都直接暴露到外部**；**引入 edge server 后不再如此**——**从 Docker Compose 文件里删掉这两个服务的端口声明**（p686）：

```yaml
  product-composite:
    build: microservices/product-composite-service
    ports:
      - "8080:8080"
  eureka:
    build: spring-cloud/eureka-server
    ports:
      - "8761:8761"
```

> [!note] 为什么仍然把 Eureka 通过 edge server 暴露出来？（p687 边栏）
> **要让发现服务与 Netflix Eureka 协同工作，其实并不需要把它通过 edge server 暴露**——**内部服务会直接与 Eureka 通信**。
> 暴露它的理由是：**让运维人员能访问它的网页与 API，以检查 Eureka 的状态、查看当前在发现服务里注册了哪些实例**。

#### 10.3 Setting up Spring Cloud Gateway（p687）

8 步：

1. **用 Spring Initializr 创建 Spring Boot 项目**（见第 3 章 3.3.1）；
2. 加依赖 **`spring-cloud-starter-gateway`**；
3. 为能**通过 Netflix Eureka 定位微服务实例**，再加 **`spring-cloud-starter-netflix-eureka-client`** 依赖；
4. 把 edge server 项目加进公共构建文件 **`settings.gradle`**：

```groovy
include ':spring-cloud:gateway'
```

5. **加 Dockerfile**（内容与微服务用的相同，见 `$BOOK_HOME/Chapter10/microservices`）；
6. **把 edge server 加进三个 Docker Compose 文件**：

```yaml
gateway:
  environment:
    - SPRING_PROFILES_ACTIVE=docker
  build: spring-cloud/gateway
  mem_limit: 512m
  ports:
    - "8080:8080"
```

> [!note] edge server **把端口 8080 暴露到 Docker 引擎之外**；并与其他微服务一样**施加 512 MB 内存限制**以控制内存需求。

7. **因为 edge server 将处理所有入站流量，把 composite health check 从 product composite 服务移到 edge server**（见 10.4）；
8. **加路由规则等配置**（见 10.5）。

源码在 **`$BOOK_HOME/Chapter10/spring-cloud/gateway`**。

##### 10.3.1 Adding a composite health check（p688）

- 有了 edge server，**外部的健康检查请求也必须经过 edge server**。因此**检查所有微服务状态的 composite health check 从 product-composite 服务移到了 edge server**（实现细节见第 7 章 7.5.2）。

**edge server 里新增的内容**：

**1. `HealthCheckConfiguration` 类**——声明 reactive health contributor（p689）：

```java
  @Bean
  ReactiveHealthContributor healthcheckMicroservices() {
    final Map<String, ReactiveHealthIndicator> registry = new LinkedHashMap<>();
    registry.put("product",           () -> getHealth("http://product"));
    registry.put("recommendation",    () -> getHealth("http://recommendation"));
    registry.put("review",            () -> getHealth("http://review"));
    registry.put("product-composite", () -> getHealth("http://product-composite"));
    return CompositeReactiveHealthContributor.fromMap(registry);
  }

  private Mono<Health> getHealth(String baseUrl) {
    String url = baseUrl + "/actuator/health";
    LOG.debug("Setting up a call to the Health API on URL: {}", url);
    return webClient.get().uri(url).retrieve()
      .bodyToMono(String.class)
      .map(s -> new Health.Builder().up().build())
      .onErrorResume(ex -> Mono.just(new Health.Builder().down(ex).build()))
      .log(LOG.getName(), FINE);
  }
```

> [!note] 与第 7 章相比**新增了对 `product-composite` 服务自身的健康检查**！

**2. 主应用类 `GatewayApplication` 声明 `WebClient.Builder` bean** 供 health indicator 实现使用（p690）：

```java
  @Bean
  @LoadBalanced
  public WebClient.Builder loadBalancedWebClientBuilder() {
    return WebClient.builder();
  }
```

> [!note] **`@LoadBalanced` 让 `WebClient.builder` 感知注册在发现服务器（Eureka）里的微服务实例**——详见第 9 章 9.2.3。

#### 10.4 Configuring a Spring Cloud Gateway（p690）

最重要的当然是**路由规则**，此外还要配几件事：

1. **Spring Cloud Gateway 要用 Netflix Eureka 找它要把流量路由到的微服务，所以必须像第 9 章 9.5.3 那样把它配成 Eureka 客户端**；
2. **按第 7 章 7.5.2 配置 Spring Boot Actuator 用于开发**：

```yaml
management.endpoint.health.show-details: "ALWAYS"
management.endpoints.web.exposure.include: "*"
```

3. **配日志级别**，以便看到 Spring Cloud Gateway 内部处理的有趣日志（例如**它如何决定把入站请求路由到哪里**）：

```yaml
logging:
  level:
    root: INFO
    org.springframework.cloud.gateway.route.RouteDefinitionRouteLocator: INFO
    org.springframework.cloud.gateway: TRACE
```

（完整配置见 `src/main/resources/application.yml`）

##### 10.4.1 Routing rules（p691）

**两种设置方式**：

| 方式 | 适用 |
|---|---|
| **编程式：用 Java DSL** | 规则**存放在外部存储（如数据库）**，或**在运行时给出**（例如经 RESTful API 或发给 gateway 的消息） |
| **配置式：写在 `src/main/resources/application.yml`** | **更静态的用例**。作者认为**更方便**——**把路由规则与 Java 代码分离，就能在不部署新版本微服务的情况下更新路由规则** |

> [!abstract] 一条 route 由 4 部分组成（**必背**）
> 1. **Predicates**——**基于入站 HTTP 请求里的信息选择一条 route**；
> 2. **Filters**——**可以修改请求和/或响应**；
> 3. **Destination URI**——描述**把请求发到哪里**；
> 4. **ID**——即该 route 的名字。
>
> 完整 predicates 与 filters 列表见 https://cloud.spring.io/spring-cloud-gateway/single/spring-cloud-gateway.html

###### Routing requests to the product-composite API（p691）

```yaml
spring.cloud.gateway.routes:
- id: product-composite
  uri: lb://product-composite
  predicates:
  - Path=/product-composite/**
```

| 元素 | 说明 |
|---|---|
| **`id: product-composite`** | route 的名字是 `product-composite` |
| **`uri: lb://product-composite`** | 若该 route 被其 predicates 选中，请求会被路由到**在发现服务（Eureka）中名为 `product-composite` 的服务**。**协议 `lb://` 用来指示 Spring Cloud Gateway 使用客户端负载均衡器到发现服务里查找目标** |
| **`predicates: - Path=/product-composite/**`** | 指定该 route 匹配哪些请求。**`**` 匹配路径中的零个或多个元素** |

###### 额外一条到 product-composite 的 route（Swagger UI）（p692）

```yaml
- id: product-composite-swagger-ui
  uri: lb://product-composite
  predicates:
  - Path=/openapi/**
```

> 发送到 edge server、URI 以 **`/openapi/`** 开头的请求会被导向 product-composite 服务。

> [!warning] Swagger UI 置于 edge server 之后的关键配置（p692，**重要**）
> **Swagger UI 置于 edge server 之后时，它必须能给出一份「包含正确 server URL」的 OpenAPI 规范——即 edge server 的 URL，而不是 product-composite 服务自己的 URL。**
> 为此给 product-composite 服务加了：
> ```yaml
> server.forward-headers-strategy: framework
> ```
> 详见 https://springdoc.org/index.html#how-can-i-deploy-springdoc-openapi-ui-behind-a-reverse-proxy
>
> 为验证 OpenAPI 规范里的 server URL 是否正确，`test-em-all.bash` 里加了测试：
> ```bash
> assertCurl 200 "curl -s  http://$HOST:$PORT/openapi/v3/api-docs"
> assertEqual "http://$HOST:$PORT" "$(echo $RESPONSE | jq -r .servers[].url)"
> ```

###### Routing requests to the Eureka server's API and web page（p693）

Eureka 同时暴露 **API** 与 **web page**。为清晰分离二者，路由规则这样设：

- **路径以 `/eureka/api/` 开头**的请求 → 当作**对 Eureka API 的调用**；
- **路径以 `/eureka/web/` 开头**的请求 → 当作**对 Eureka 网页的调用**。

**API 请求**会被路由到 **`http://${app.eureka-server}:8761/eureka`**：

```yaml
- id: eureka-api
  uri: http://${app.eureka-server}:8761
  predicates:
  - Path=/eureka/api/{segment}
  filters:
  - SetPath=/eureka/{segment}
```

> **`Path` 值里的 `{segment}` 部分匹配路径中的零个或多个元素**，**并将用于替换 `SetPath` 值里的 `{segment}` 部分**。

**网页请求**路由到 **`http://${app.eureka-server}:8761`**。网页会加载若干 web 资源（`.js`、`.css`、`.png`），**这些请求会被路由到 `http://${app.eureka-server}:8761/eureka`**：

```yaml
- id: eureka-web-start
  uri: http://${app.eureka-server}:8761
  predicates:
  - Path=/eureka/web
  filters:
  - SetPath=/
- id: eureka-web-other
  uri: http://${app.eureka-server}:8761
  predicates:
  - Path=/eureka/**
```

**`${app.eureka-server}` 属性由 Spring 的属性机制根据激活的 Spring profile 解析**（p694）：

| 场景 | 解析结果 |
|---|---|
| **不用 Docker、在同一主机上跑服务**（例如为了调试），用 default profile | **`localhost`** |
| **以 Docker 容器方式运行**，Netflix Eureka server 跑在 DNS 名为 **`eureka`** 的容器里，用 docker profile | **`eureka`** |

```yaml
app.eureka-server: localhost
---
spring.config.activate.on-profile: docker
app.eureka-server: eureka
```

###### Routing requests with predicates and filters（Host 路由）（p694）

用作者最喜欢的 HTTP 状态码测试站点 **http://httpstat.us/** 演示 **host-based routing**（**Spring Cloud Gateway 用入站请求的 hostname 决定路由到哪里**）。

> [!note] `http://httpstat.us/${CODE}` 会**返回一个带该 ${CODE} HTTP 码的响应**，**响应体里也含该 HTTP 码与对应描述文本**。例如 `curl http://httpstat.us/200 -i` 返回 200，响应体文本 `200 OK`。

目标：把对 **`http://${hostname}:8080/headerrouting`** 的调用按 hostname 路由：

| 目标 hostname | 期望返回 |
|---|---|
| **`i.feel.lucky`** | **200 OK** |
| **`im.a.teapot`** | **418 I'm a teapot** |
| **其他所有 hostname** | **501 Not Implemented** |

用 **`Host` route predicate** 选择带特定 hostname 的请求，用 **`SetPath` filter** 在请求路径里设置期望的 HTTP 码：

```yaml
# 1. i.feel.lucky → 200 OK
- id: host_route_200
  uri: http://httpstat.us
  predicates:
  - Host=i.feel.lucky:8080
  - Path=/headerrouting/**
  filters:
  - SetPath=/200

# 2. im.a.teapot → 418 I'm a teapot
- id: host_route_418
  uri: http://httpstat.us
  predicates:
  - Host=im.a.teapot:8080
  - Path=/headerrouting/**
  filters:
  - SetPath=/418

# 3. 其他所有 hostname → 501 Not Implemented
- id: host_route_501
  uri: http://httpstat.us
  predicates:
  - Path=/headerrouting/**
  filters:
  - SetPath=/501
```

#### 10.5 Trying out the edge server（p696）

```bash
# 1. 构建 Docker 镜像
cd $BOOK_HOME/Chapter10
./gradlew clean build && docker-compose build

# 2. 在 Docker 里启动系统景观并跑常规测试
./test-em-all.bash start
```

> [!info] 建议复习原书图表：第 696 页 - 图 10.2（Output from test-em-all.bash）
> 注意**倒数第二个测试结果 `http://localhost:8080`**——那是**验证 Swagger UI 的 OpenAPI 规范里 server URL 已被正确改写为 edge server 的 URL** 的测试输出。

##### 10.5.1 Examining what is exposed outside the Docker engine（p697）

```bash
# 1. 看各服务暴露了哪些端口
docker-compose ps gateway eureka product-composite product recommendation review
```

> [!info] 建议复习原书图表：第 697 页 - 图 10.3（Output from docker-compose ps）
> **只有 edge server（名为 `gateway`）把它自己的端口（8080）暴露到 Docker 引擎之外。**

```bash
# 3. 看 edge server 建了哪些 route —— 用 /actuator/gateway/routes API
#    （响应很冗长，用 jq 过滤，只取 route 的 id 与它将路由到的 uri）
curl localhost:8080/actuator/gateway/routes -s | jq '.[] | {"\(.route_id)": "\(.uri)"}' | grep -v '{\|}'
```

> [!info] 建议复习原书图表：第 698 页 - 图 10.4（Spring Cloud Gateway routing rules）
> 这会给出 edge server 中实际配置的 route 的良好概览。

##### 10.5.2 Calling the product composite API through the edge server（p698）

```bash
# 1. 跟踪 edge server 日志
docker-compose logs -f --tail=0 gateway

# 2. 另开终端，经 edge server 调 product composite API
curl http://localhost:8080/product-composite/1
```

> [!info] 建议复习原书图表：第 699 页 - 图 10.6（Log output from the edge server）
> 从日志可见：**基于我们在配置里指定的 predicate 所做的模式匹配**，以及 **edge server 从发现服务器里的可用实例中选中了哪个微服务实例**——本例中**请求被转发到 `http://b8013440aea0:8080/product-composite/1`**。

##### 10.5.3 Calling the Swagger UI through the edge server（p699）

浏览器打开 **http://localhost:8080/openapi/swagger-ui.html**（图 10.7）。

> [!note] **注意 server URL：`http://localhost:8080`**——这意味着 **product-composite API 自己的 URL `http://product-service:8080/` 已在 Swagger UI 返回的 OpenAPI 规范中被替换掉了**。
> 你也可以像第 5 章那样，在 Swagger UI 里真的把 product-composite API 试一遍。

##### 10.5.4 Calling Eureka through the edge server（p700）

```bash
# 1. 经 edge server 调 Eureka API，看发现服务器里当前注册了哪些实例
curl -H "accept:application/json" localhost:8080/eureka/api/apps -s | jq -r .applications.application[].instance[].instanceId
```

> [!note] **注意响应里也包含 edge server 自身（名为 `gateway`）。**

```bash
# 3. 浏览器打开 Eureka 网页
http://localhost:8080/eureka/web
```

> [!info] 建议复习原书图表：第 700–701 页 - 图 10.8 / 10.9
> **Eureka 网页报告的可用于实例与上一步 API 响应一致。**

##### 10.5.5 Routing based on the host header（p701）

- 通常 **HTTP 客户端会自动在 Host header 里设置 hostname**。**本地测试 edge server 时 hostname 会是 `localhost`**——**这对测试基于 hostname 的路由没什么用**。
- 但可以「作弊」：**在调用 API 时于 Host header 里指定另一个 hostname**。

```bash
# 1. 以 i.feel.lucky 这个 hostname 调用
curl http://localhost:8080/headerrouting -H "Host: i.feel.lucky:8080"
# 2. 期望响应 200 OK

# 3. 以 im.a.teapot 调用
curl http://localhost:8080/headerrouting -H "Host: im.a.teapot:8080"
# 4. 期望响应 418 I'm a teapot

# 5. 不指定 Host header（用 localhost 作为 Host header）
curl http://localhost:8080/headerrouting
# 6. 期望响应 501 Not Implemented
```

**也可以把它们变成真实 hostname**（p702）：把它们加进 **`/etc/hosts`** 并指定解析到与 localhost 相同的 IP（`127.0.0.1`）：

```bash
sudo bash -c "echo '127.0.0.1 i.feel.lucky im.a.teapot' >> /etc/hosts"
```

然后**不指定 Host header** 也能做同样的基于 hostname 的路由：

```bash
curl http://i.feel.lucky:8080/headerrouting      # → 200 OK
curl http://im.a.teapot:8080/headerrouting       # → 418 I'm a teapot
```

**收尾**：

```bash
docker-compose down
# 并清理 /etc/hosts 里我们加的那一行：
# 127.0.0.1 i.feel.lucky im.a.teapot
```

#### 10.6 Summary（p703）

- Spring Cloud Gateway 可以**用作 edge server 来控制「系统景观之外的调用方允许调用哪些服务」**。
- **基于 predicates、filters 与 destination URIs，我们可以非常灵活地定义路由规则**；**也可以配置它使用 Netflix Eureka 这样的发现服务来查找目标微服务实例**。
- **仍有一个重要问题未回答**：**如何防止对 edge server 暴露的 API 的未授权访问**，以及**如何防止第三方窃听流量**。
- 下一章：**用 HTTPS、OAuth、OpenID Connect 等标准安全机制保护对 edge server 的访问**。

#### 10.7 Questions（p703）

1. **Spring Cloud Gateway 中用于构建一条路由规则的元素叫什么？**
2. **它们分别用来做什么？**
3. **如何指示 Spring Cloud Gateway 通过 Netflix Eureka 这样的发现服务定位微服务实例？**
4. **在 Docker 环境中，如何确保发往 Docker 引擎的外部 HTTP 请求只能到达 edge server？**
5. **如何修改路由规则，使 edge server 接受对 product-composite 服务的 `http://$HOST:$PORT/api/product` 调用，而不是当前的 `http://$HOST:$PORT/product-composite`？**

> [!tip] 第 5 题思路
> 需要同时改 **predicate**（`Path=/api/product/**`）**与 filter**（例如加 `SetPath=/product-composite/{segment}`），**并保留或调整 `uri: lb://product-composite`**——参照 10.4.1 里 Eureka API 路由（`/eureka/api/{segment}` → `SetPath=/eureka/{segment}`）的写法。**注意：Swagger UI 那条 `/openapi/**` 路由也可能要相应调整。**

### 第 11 章 Securing Access to APIs（p705）

> [!abstract] 本章主线
> 上一章的 edge server 是完全开放的，本章给系统景观「上三把锁」：
> 1. **HTTPS**：外部流量加密，防窃听（只在 edge server 外部边界做，内部仍用 HTTP）
> 2. **HTTP Basic**：保护 **Eureka** 发现服务器的 API 与网页
> 3. **OAuth 2.0 / OpenID Connect**：外部客户端以「用户名义」访问受保护 API，且用户不必把密码交给客户端
>
> 配套三件事：搭一个**本地授权服务器**（Spring Authorization Server，端口 9999）、把 edge server + product-composite 改造成 **OAuth 资源服务器**、让 **Swagger UI** 也能自己拿 token 调 API。最后把本地授权服务器整体换成外部 OIDC provider **Auth0**，验证「换供应商不改代码」。

本章主题（p705）：

| # | 主题 |
|---|---|
| 1 | OAuth 2.0 与 OpenID Connect 标准入门 |
| 2 | 如何保护系统景观的总体讨论 |
| 3 | 用 HTTPS 保护外部通信 |
| 4 | 保护发现服务器 **Eureka** |
| 5 | 在系统景观中加入本地授权服务器 |
| 6 | 用 OAuth 2.0 / OIDC 做 API 的认证与授权 |
| 7 | 用本地授权服务器做测试 |
| 8 | 用外部 OIDC provider（Auth0）做测试 |

#### 11.1 Technical requirements（p706）

- 工具安装见第 21 章（macOS）/ 第 22 章（Windows）
- 源码目录：`$BOOK_HOME/Chapter11`
- 想看「给 API 加安全改造了什么」，用 diff 工具比对 `$BOOK_HOME/Chapter10` 与 `$BOOK_HOME/Chapter11`
- 本章源码目录（含授权服务器）：`$BOOK_HOME/Chapter11/spring-cloud/authorization-server`

> [!warning] 版本回退说明（p721 原文明示）
> 由于 Spring Boot 2.5 使用的 Spring Security 5.5 存在 regression，写作时 Spring Authorization Server **无法与 Spring Boot 2.5 配合使用**。因此本章回退到 **Spring Boot 2.4.4 + Spring Cloud 2020.0.2**（而全书其他章用 `2020.0.3`）。详见 spring-authorization-server issue #305 与 spring-security issue #9787。

#### 11.2 Introduction to OAuth 2.0 and OpenID Connect（p706）

先厘清两个常被混用的词：

| 术语 | 含义 |
|---|---|
| Authentication（认证） | 通过校验用户提供的凭证（如用户名/密码）来**确认用户身份** |
| Authorization（授权） | 决定**已认证的用户**能访问 API 的哪些部分 |

- **OAuth 2.0**：**授权委托**（authorization delegation）的开放标准——用户授权第三方客户端以自己名义访问受保护资源
- **OpenID Connect（OIDC）**：OAuth 2.0 的**附加层**，让客户端能够基于授权服务器完成的认证来**验证用户身份**

##### 11.2.1 Introducing OAuth 2.0（p706）

四个角色（p707）：

| 角色 | 说明 |
|---|---|
| **Resource owner** | 最终用户 |
| **Client** | 第三方客户端应用（Web 应用、原生移动 App），想以最终用户名义调用受保护 API |
| **Resource server** | 暴露我们要保护的 API 的服务器 |
| **Authorization server** | 在 resource owner 被认证后向 client 签发 token；用户信息管理与认证通常在幕后委托给 **IdP（Identity Provider）** |

> [!note] 客户端注册的三件套
> client 在授权服务器注册后会得到：
> - **client ID**
> - **client secret**（必须像密码一样被保护）
> - 一组**允许的 redirect URI**——授权服务器在用户认证后用它把 authorization code / token 送回客户端应用

核心收益：**用户永远不必把凭证交给客户端应用**；用户还能就「客户端可代我访问哪些 API」给出 **consent（同意）**。access token = 一组**有时限**的访问权限，权限在 OAuth 2.0 中表达为 **scope**。授权服务器还可签发 **refresh token**，客户端可用它换取新 access token 而无须再打扰用户。

四种授权模式（OAuth 2.0 规范定义，p708）：

| 授权模式 | 适用场景 | 安全性 | refresh token |
|---|---|---|---|
| **Authorization code** | 最安全也最复杂；需用户在浏览器中与授权服务器交互做认证 + 同意 | 最高 | ✅ 可签发 |
| **Implicit** | 无法保护 client secret 的客户端（如 SPA）；浏览器直接拿到 access token 而非 code | 较低 | ❌ 不可请求 |
| **Resource owner password credentials** | 客户端无法与浏览器交互时的下策；**用户必须把凭证交给客户端** | 最低 | — |
| **Client credentials** | 客户端要访问**与具体用户无关**的 API，用自己的 client ID + secret 换 token | — | — |

Authorization code 模式的 7 步（p708-709）：
1. 客户端把用户送到授权服务器（浏览器）
2. 授权服务器**认证用户**并请求**用户同意**
3. 授权服务器按客户端在步骤 1 指定的 redirect URI 把 **authorization code** 回传浏览器 → 因为经过不安全环境，code **只能用一次且短期有效**
4. 客户端再用 **client ID + client secret + code** 调授权服务器换 token；**此步必须由服务端代码执行**（secret 敏感）
5. 授权服务器签发 access token（可选同时签发 refresh token）
6. 客户端带 access token 请求资源服务器 API
7. 资源服务器**校验 token**后提供服务；6-7 可重复，token 过期后用 refresh token 换新

> [!tip] 补充规范
> - 主规范：RFC 6749（https://tools.ietf.org/html/rfc6749）
> - 规范地图：https://www.oauth.com/oauth2-servers/map-oauth-2-0-specs/
> - **RFC 7636 PKCE**（Proof Key for Code Exchange）：让移动原生 App / 桌面应用这类**公开客户端**也能安全使用 authorization code 模式

**OAuth 2.1**（2019 年起草，draft-ietf-oauth-v2-1-01，p710）最重要的三点改进：

| 改进 | 内容 |
|---|---|
| PKCE 纳入 authorization code 模式 | **公开客户端强制**使用；机密客户端（授权服务器能校验其凭证）**仅推荐** |
| Implicit 模式**废弃** | 因安全性较差，从规范中移除 |
| Resource owner password credentials 模式**废弃** | 同上 |

> [!note] 本书立场
> 鉴于 OAuth 2.1 的方向，**本书只使用 authorization code 与 client credentials 两种模式**。

> [!tip] 自动化测试为什么爱用 client credentials？
> 它**不需要浏览器人工交互**，非常适合脚本。本章的 `test-em-all.bash` 就走这个模式。

##### 11.2.2 Introducing OpenID Connect（p710）

OIDC 在 OAuth 2.0 之上新增：

| 新增内容 | 说明 |
|---|---|
| **ID token** | 授权流程结束后客户端额外拿到的 token；编码为 **JWT**，含用户 ID、email 等 claims；用 **JSON Web Signature** 数字签名，客户端可用授权服务器的**公钥**验签从而信任其内容 |
| **Discovery endpoint** | 标准化地给出「申请 authorization code / token」「取验签公钥」等关键 URL |
| **User-info endpoint** | 凭 access token 换取该用户的更多信息 |

- access token **也可以**（但规范不强制）像 ID token 一样被编码并签名
- 规范总览：https://openid.net/developers/specs/

#### 11.3 Securing the system landscape（p711）

三步走：

1. 用 **HTTPS** 加密进出外部 API 的请求/响应 → 防窃听
2. 用 **OAuth 2.0 + OIDC** 对访问 API 的用户与客户端做认证与授权
3. 用 **HTTP Basic** 保护发现服务器 **Eureka**

> [!warning] 只在边界加密
> **只对 edge server 的外部通信启用 HTTPS，系统景观内部仍用明文 HTTP**。内部通信的自动 HTTPS 化留到第 18 章用 **service mesh（**Istio**）** 解决。

本地授权服务器的接入方式与要点（p712）：
- 所有与授权服务器的外部通信**都经由 edge server 路由**
- **edge server 与 product-composite 都充当 OAuth 2.0 资源服务器**（要求有效 access token）
- 为最小化校验开销：假定 token 是**签名 JWT**，授权服务器暴露 **jwk-set**（JSON Web Key Set）端点供资源服务器取**公钥验签**
- 图 11.2 的四点结论：外部 HTTPS / 内部 HTTP；授权服务器经 edge server 外部可达；edge server 与 product-composite 都验签；二者从 jwk-set 端点取公钥

> [!info] 建议复习原书图表：第 712 页 - 图 11.2
> 加入授权服务器后的系统景观：外部 HTTPS → edge server（同时是资源服务器）→ 内部 HTTP → product-composite（资源服务器）+ auth-server；两者独立从 auth-server 的 jwk-set 取公钥验签。

#### 11.4 Protecting external communication with HTTPS（p713）

两件事：**创建证书** + **配置 edge server**。

##### 11.4.1 创建自签证书（p713）

```bash
keytool -genkeypair -alias localhost -keyalg RSA -keysize 2048 \
  -storetype PKCS12 -keystore edge.p12 -validity 3650
```

- 口令填 `password`，其余参数直接回车取默认值
- 产物 `edge.p12` 放到 gateway 项目的 `src/main/resources/keystore` → 打进 `.jar`，运行时 classpath 路径为 `keystore/edge.p12`
- 源码里已自带一份示例证书，不必自己生成

> [!note] 范围声明
> 本书聚焦「HTTP API 的访问控制」，**不覆盖 Web 应用安全的通用最佳实践**（如 OWASP Top Ten，见 https://owasp.org/www-project-top-ten/）。

##### 11.4.2 配置 edge server（p714）

```yaml
# gateway 项目 application.yml
server.port: 8443
server.ssl:
  key-store-type: PKCS12
  key-store: classpath:keystore/edge.p12
  key-store-password: password
  key-alias: localhost
```

| 参数 | 作用 |
|---|---|
| `server.ssl.key-store` | 证书位置，`classpath:keystore/edge.p12` 表示从 classpath 取 |
| `server.ssl.key-store-password` | 证书口令 |
| `server.port` | 由 8080 改为 **8443**（同时也表明改走 HTTPS） |

同步要改的文件（HTTP→HTTPS、8080→8443）：
- 三个 Docker Compose 文件 `docker-compose*.yml`
- 测试脚本 `test-em-all.bash`

##### 11.4.3 Replacing a self-signed certificate at runtime（p715）

把证书打进 `.jar` 只适合开发。测试/生产环境需要：使用 **CA 签发的证书**，且**能在不重新构建 .jar / Docker 镜像的前提下替换**。做法是 **Docker volume 挂载 + 环境变量覆盖**。

```bash
# 1. 生成第二个证书，口令设为 testtest
cd $BOOK_HOME/Chapter11
mkdir keystore
keytool -genkeypair -alias localhost -keyalg RSA -keysize 2048 \
  -storetype PKCS12 -keystore keystore/edge-test.p12 -validity 3650
```

```yaml
# 2. docker-compose.yml 中 gateway 的配置
gateway:
  environment:
    - SPRING_PROFILES_ACTIVE=docker
    - SERVER_SSL_KEY_STORE=file:/keystore/edge-test.p12
    - SERVER_SSL_KEY_STORE_PASSWORD=testtest
  volumes:
    - $PWD/keystore:/keystore
  build: spring-cloud/gateway
  mem_limit: 512m
  ports:
    - "8443:8443"
```

```bash
# 3. 重启 edge server 使新证书生效
docker-compose up -d --scale gateway=0
docker-compose up -d --scale gateway=1
```

> [!warning] 不要用 `docker-compose restart gateway`
> 它**不会**重新读取 `docker-compose.yml` 的变更，因此在这里没用——必须用 `--scale 0` 再 `--scale 1`。

> [!tip] 预告
> 第 15 章讲 [[Kubernetes]] 时，会给出更适合集群环境的 secret/证书管理方案（容器被调度到一组 Docker host 上，而非单一 host）。

> [!note] 该改动未应用到仓库源码
> 原文注明：本节改动**没有**落到本书 GitHub 仓库的源码里，需要你自己动手才能看到效果。

#### 11.5 Securing access to the discovery server（p716）

用 **HTTP Basic** 限制 **Eureka** 的 API 与网页访问；**Eureka 服务器端与客户端都要改**。

##### 11.5.1 Changes in the Eureka server（p717）

1. `build.gradle` 加依赖：

```groovy
implementation 'org.springframework.boot:spring-boot-starter-security'
```

2. `SecurityConfig` 类加安全配置：

```java
// a. 定义用户（内存用户 + 明文口令编码器）
public void configure(AuthenticationManagerBuilder auth) throws Exception {
  auth.inMemoryAuthentication()
    .passwordEncoder(NoOpPasswordEncoder.getInstance())
    .withUser(username).password(password)
    .authorities("USER");
}

// b. 用户名/口令由构造器从配置注入
@Autowired
public SecurityConfig(
  @Value("${app.eureka-username}") String username,
  @Value("${app.eureka-password}") String password
) {
  this.username = username;
  this.password = password;
}

// c. 所有 API 与网页都用 HTTP Basic 保护
protected void configure(HttpSecurity http) throws Exception {
  http
    .authorizeRequests()
      .anyRequest().authenticated()
      .and()
    .httpBasic();
}
```

3. `application.yml` 配置凭证：

```yaml
app:
  eureka-username: u
  eureka-password: p
```

4. 测试类 `EurekaServerApplicationTests` 调用 API 时带上凭证：

```java
@Value("${app.eureka-username}")
private String username;

@Value("${app.eureka-password}")
private String password;

@Autowired
public void setTestRestTemplate(TestRestTemplate testRestTemplate) {
   this.testRestTemplate = testRestTemplate.withBasicAuth(username, password);
}
```

##### 11.5.2 Changes in Eureka clients（p718）

凭证直接写进 Eureka server 的连接 URL：

```yaml
app:
  eureka-username: u
  eureka-password: p

eureka:
  client:
     serviceUrl:
       defaultZone: "http://${app.eureka-username}:${app.eureka-password}@${app.eureka-server}:8761/eureka/"
```

#### 11.6 Adding a local authorization server（p719）

为了能**在本地全自动**测试 OAuth 2.0/OIDC 保护下的 API，需要一个符合规范的授权服务器。

> [!note] Spring Security 本身不提供授权服务器
> 2020 年 4 月，由 Spring Security 团队领导的社区项目 **Spring Authorization Server** 宣布启动（https://spring.io/blog/2020/04/15/announcing-the-spring-authorization-server）。它支持 **OIDC discovery 端点**与 **access token 数字签名**，并提供可经 discovery 信息定位的**验签公钥端点**。

本书的授权服务器基于该项目 sample 改造（https://github.com/spring-projects-experimental/spring-authorization-server/tree/master/samples/boot/oauth2-integration/authorizationserver），改造点：

| 改造 | 内容 |
|---|---|
| 构建文件 | 改为与本书其他项目一致的结构 |
| 端口 | 设为 **9999** |
| Dockerfile | 与其他项目同结构 |
| 服务发现 | 与 **Eureka** 集成，方式同其他项目 |
| actuator | **公开访问** |
| 单元测试 | 补充校验 OIDC 规范中最关键端点 |
| 用户 | 单个用户 `u` / `p` |
| OAuth 客户端 | **reader**（scope `product:read`）、**writer**（scope `product:read` + `product:write`），二者 client secret 均为 **`secret`** |
| 允许的 redirect URI | `https://my.redirect.uri`（本章手动测试用）、`https://localhost:8443/webjars/swagger-ui/oauth2-redirect.html`（Swagger UI 用） |

接入系统景观还改了这些文件：
- `settings.gradle`：加入该服务
- 三个 `docker-compose*.yml`：加入该服务
- edge server（`spring-cloud/gateway`）：
  - `HealthCheckConfiguration` 中**为授权服务器加健康检查**
  - `application.yml` 新增 **`/oauth`、`/login`、`/error`** 三条路由（分别用于签发 token、用户认证、显示错误）
  - 这三个 URI 需要在新的 `SecurityConfig` 里 **permitAll**（不设保护）

> [!warning] actuator 公开访问的风险
> 第 7 章已警告过：开发期方便，但生产环境**必须最小化 actuator 暴露的信息**。

#### 11.7 Protecting APIs using OAuth 2.0 and OpenID Connect（p721）

目标分工：

| 组件 | 校验强度 |
|---|---|
| **edge server** | 只要 access token 能被授权服务器的数字签名验证通过即放行（**不看 scope**） |
| **product-composite** | 除验签外还要求 token 含有效 scope：只读 API 需 `product:read`；创建/删除 API 需 `product:write` |
| **Swagger UI** | 让 product-composite 的 Swagger UI 能与授权服务器交互、自行取 token，方便在网页上测受保护 API |
| **test-em-all.bash** | 先取 access token，再用它跑测试 |

##### 11.7.1 Changes in both the edge server and the product-composite service（p722）

```groovy
// build.gradle 新增依赖
implementation 'org.springframework.boot:spring-boot-starter-security'
implementation 'org.springframework.security:spring-security-oauth2-resource-server'
implementation 'org.springframework.security:spring-security-oauth2-jose'
```

```java
@EnableWebFluxSecurity
public class SecurityConfig {

  @Bean
  SecurityWebFilterChain springSecurityFilterChain(ServerHttpSecurity http) {
    http
      .authorizeExchange()
        .pathMatchers("/actuator/**").permitAll()
        .anyExchange().authenticated()
        .and()
      .oauth2ResourceServer()
        .jwt();
    return http.build();
  }
}
```

| 片段 | 作用 |
|---|---|
| `@EnableWebFluxSecurity` | 为基于 Spring WebFlux 的 API 启用 Spring Security |
| `.pathMatchers("/actuator/**").permitAll()` | 放行无需保护的 URL（此处为 actuator）；**上生产前必须收紧** |
| `.anyExchange().authenticated()` | 其余所有 URL 都要求已认证 |
| `.oauth2ResourceServer().jwt()` | 授权基于 **JWT 编码的 OAuth 2.0 access token** |

```yaml
# application.yml：登记授权服务器的 OIDC discovery 端点
app.auth-server: localhost
spring.security.oauth2.resourceserver.jwt.issuer-uri: http://${app.auth-server}:9999
---
spring.config.activate.on-profile: docker
app.auth-server: auth-server
```

> [!tip] 亲手验证 discovery 端点
> 系统启动后可执行：
> ```bash
> docker-compose exec auth-server curl localhost:9999/.well-known/openid-configuration -s | jq -r .jwks_uri
> ```
> 该命令返回的就是**验签用公钥（jwk-set）的端点地址**。

##### 11.7.2 Changes in the product-composite service only（p724）

```java
// SecurityConfig 中补充 scope 校验
.pathMatchers(POST,   "/product-composite/**").hasAuthority("SCOPE_product:write")
.pathMatchers(DELETE, "/product-composite/**").hasAuthority("SCOPE_product:write")
.pathMatchers(GET,    "/product-composite/**").hasAuthority("SCOPE_product:read")
```

> [!note] `SCOPE_` 前缀约定
> 用 Spring Security 做 authority 检查时，OAuth 2.0 scope **必须加 `SCOPE_` 前缀**。

其他两点：
1. 新增 `logAuthorizationInfo()` 方法，每次 API 调用时把 JWT 中的关键字段打日志；响应式环境下通过 `ReactiveSecurityContextHolder.getContext()` 取得 `SecurityContext`（详见 `ProductCompositeServiceImpl`）
2. 集成测试时**关掉 OAuth**：
   - 新增 `TestSecurityConfig`，放行一切：`http.csrf().disable().authorizeExchange().anyExchange().permitAll();`
   - 每个 Spring 集成测试类用下面的注解覆盖原有安全配置：

```java
@SpringBootTest(
  classes = {TestSecurityConfig.class},
  properties = {"spring.main.allow-bean-definition-overriding=true"})
```

##### 11.7.3 Changes to allow Swagger UI to acquire access tokens（p725）

product-composite 侧四处改动：

1. Swagger UI 网页**公开访问**（`SecurityConfig`）：

```java
.pathMatchers("/openapi/**").permitAll()
.pathMatchers("/webjars/**").permitAll()
```

2. API 接口声明需要安全方案（api 项目 `ProductCompositeService` 接口上加）：

```java
@SecurityRequirement(name = "security_auth")
```

3. 定义 `security_auth` 的语义——新增 `OpenApiConfig`（product-composite 项目）：

```java
@SecurityScheme(
  name = "security_auth", type = SecuritySchemeType.OAUTH2,
  flows = @OAuthFlows(
    authorizationCode = @OAuthFlow(
      authorizationUrl = "${springdoc.oAuthFlow.authorizationUrl}",
      tokenUrl = "${springdoc.oAuthFlow.tokenUrl}",
      scopes = {
        @OAuthScope(name = "product:read",  description = "read scope"),
        @OAuthScope(name = "product:write", description = "write scope")
      }
)))
public class OpenApiConfig {}
```

要点：(a) 基于 OAuth 2.0；(b) 使用 **authorization code** 模式；(c) 两个 URL 由配置参数注入；(d) 列出 Swagger UI 所需的 scope 清单。

4. `application.yml` 配置：

```yaml
  swagger-ui:
    oauth2-redirect-url: https://localhost:8443/webjars/swagger-ui/oauth2-redirect.html
    oauth:
      clientId: writer
      clientSecret: secret
      useBasicAuthenticationWithAccessCodeGrant: true
  oAuthFlow:
    authorizationUrl: https://localhost:8443/oauth2/authorize
    tokenUrl: https://localhost:8443/oauth2/token
```

要点：(a) redirect URL；(b) Swagger UI 自己的 client ID/secret（**writer/secret**）；(c) 用 HTTP Basic 向授权服务器表明身份；(d) `authorizationUrl`/`tokenUrl` 被上面的 `OpenApiConfig` 引用——**这两个 URL 是浏览器用的，必须能从浏览器解析**，不是 product-composite 自己用的。

**edge server 侧同样要放行 Swagger UI 网页**（p726，接上一页末尾被截断的句子）：

```java
// edge server 的 SecurityConfig 中同样加入
.pathMatchers("/openapi/**").permitAll()
.pathMatchers("/webjars/**").permitAll()
```

至此：edge server 与 product-composite 都能当 OAuth 2.0 资源服务器，Swagger UI 能当 OAuth 客户端。

##### 11.7.4 Changes in the test script（p727）

取 token（用 **client credentials** 模式，以 writer 客户端身份，可同时读写）：

```bash
ACCESS_TOKEN=$(curl -k https://writer:secret@$HOST:$PORT/oauth2/token \
  -d grant_type=client_credentials -s | jq .access_token -r)
```

> 客户端用 **HTTP Basic** 自报身份：`writer:secret@` 放在主机名前。

新增两个**基于 scope 的负向/边界测试**：

```bash
# 1) 不带 token 调用 → 期望 401 Unauthorized
assertCurl 401 "curl -k https://$HOST:$PORT/product-composite/$PROD_ID_REVS_RECS -s"

# 2) reader 客户端只有 product:read scope
READER_ACCESS_TOKEN=$(curl -k https://reader:secret@$HOST:$PORT/oauth2/token \
  -d grant_type=client_credentials -s | jq .access_token -r)
READER_AUTH="-H \"Authorization: Bearer $READER_ACCESS_TOKEN\""

# 读 API 可以 → 200
assertCurl 200 "curl -k https://$HOST:$PORT/product-composite/$PROD_ID_REVS_RECS $READER_AUTH -s"
# 删 API 不行 → 403 Forbidden
assertCurl 403 "curl -k https://$HOST:$PORT/product-composite/$PROD_ID_REVS_RECS $READER_AUTH -X DELETE -s"
```

| 测试 | 期望 |
|---|---|
| 无 token 调 API | **401 Unauthorized** |
| reader token 调只读 API | **200 OK** |
| reader token 调删除 API（只有 read scope） | **403 Forbidden** |

#### 11.8 Testing with the local authorization server（p728）

五项测试计划：
1. 从源码构建并跑测试脚本，确认整体能配合
2. 测试**受保护的发现服务器**的 API 与网页
3. 用 **client credentials** 与 **authorization code** 两种模式取 access token
4. 用 token 调受保护 API；并验证 **reader 的 token 不能调更新类 API**
5. 验证 **Swagger UI** 能自行取 token 并调 API

##### 11.8.1 Building and running the automated tests（p728）

```bash
cd $BOOK_HOME/Chapter11
./gradlew build && docker-compose build
./test-em-all.bash start
```

> [!note] 新增的负向测试
> 脚本末尾新增：未认证 → **401 Unauthorized**；已认证但权限不足 → **403 Forbidden**。

##### 11.8.2 Testing the protected discovery server（p728）

```bash
curl -H "accept:application/json" https://u:p@localhost:8443/eureka/api/apps -ks \
  | jq -r .applications.application[].instance[].instanceId
```

- 用户名/口令直接写在 URL 里（`u:p@`）
- 访问网页 `https://localhost:8443/eureka/web`：先接受自签证书警告，再输入 `u` / `p`

> [!info] 建议复习原书图表：第 729-730 页 - 图 11.3 / 11.4 / 11.5
> 11.3 用 curl 列出 Eureka 中已注册实例的 instanceId；11.4 Eureka 弹出认证框要求输入凭证；11.5 登录成功后看到熟悉的 Eureka 实例列表页。

##### 11.8.3 Acquiring access tokens（p730）

**client credentials 模式**（p730）——取 writer 的 token（同时有 `product:read` + `product:write`）：

```bash
curl -k https://writer:secret@localhost:8443/oauth2/token \
  -d grant_type=client_credentials -s | jq .
```

响应中含四类信息：

| 字段 | 说明 |
|---|---|
| `access_token` | token 本身 |
| `scope` | writer 拿到 `product:write` + `product:read`，另有 **`openid`**（可读取用户 ID 类信息，如 email） |
| `token_type` | `Bearer`——持有者按 token 所含 scope 获得访问权 |
| `expires_in` | 有效秒数，示例为 **299 秒** |

取 reader 的 token 只需把 `writer` 换成 `reader`：

```bash
curl -k https://reader:secret@localhost:8443/oauth2/token -d grant_type=client_credentials -s | jq .
```

**authorization code 模式**（p731）——必须用浏览器，流程分「不安全的第一段（浏览器拿 code）」与「安全的第二段（服务端用 code + client secret 换 token）」。

```text
https://localhost:8443/oauth2/authorize?response_type=code&client_id=reader
  &redirect_uri=https://my.redirect.uri&scope=product:read&state=35725
```

步骤：
1. 用能接受自签证书的浏览器（如 Chrome）打开上面的 URL
2. 被要求登录 → 输入授权服务器配置的用户 `u` / `p`
3. 被要求给 reader 客户端**授权同意（consent）**
4. 点击 **Submit Consent** 后，浏览器被重定向到客户端指定的 redirect URI：

```text
https://my.redirect.uri/?code=Yyr...X0Q&state=35725
```

5. 从 `code` 参数里取出 authorization code：

```bash
CODE=Yyr...X0Q
```

6. 假装自己是后端服务器，用 code 换 token：

```bash
curl -k https://reader:secret@localhost:8443/oauth2/token \
  -d grant_type=authorization_code \
  -d client_id=reader \
  -d redirect_uri=https://my.redirect.uri \
  -d code=$CODE -s | jq .
```

与 client credentials 相比的两点差异：

| 差异 | 原因 |
|---|---|
| 多了一个 **refresh token** | 使用了更安全的授权模式 |
| 只有 `product:read`，没有 `product:write` | 这次是 **reader** 客户端 |

7. 取 writer 的 code（注意 scope 拼接）：

```text
https://localhost:8443/oauth2/authorize?response_type=code&client_id=writer
  &redirect_uri=https://my.redirect.uri&scope=product:read+product:write&state=72489
```

8. 换 token：

```bash
curl -k https://writer:secret@localhost:8443/oauth2/token \
  -d grant_type=authorization_code \
  -d client_id=writer \
  -d redirect_uri=https://my.redirect.uri \
  -d code=$CODE -s | jq .
```

> 验证响应里现在也含 `product:write`。

> [!info] 建议复习原书图表：第 732-734 页 - 图 11.7 / 11.8 / 11.9 / 11.10
> 11.7 登录页 → 11.8 同意页（列出要授权的 scope）→ 11.9 重定向回 `https://my.redirect.uri/?code=...&state=...`（code 就在这里）→ 11.10 用 code 换到的 token 响应（含 refresh token）。

##### 11.8.4 Calling protected APIs using access tokens（p735）

access token 通过标准 HTTP **Authorization** 头发送，前缀 `Bearer`。

| 步骤 | 命令 / 期望 |
|---|---|
| 1 | `ACCESS_TOKEN=an-invalid-token` 调 `/product-composite/1` → **401**，错误信息明确说 token 无效 |
| 2 | 用 **reader** 的合法 token 调 `/product-composite/1` → **200** + 正常响应体 |
| 3 | 用 **reader** 的 token 调**删除** API `/product-composite/999` → **403**，提示权限不足 |
| 4 | 换 **writer** 的 token 重调删除 API → **200** |

```bash
ACCESS_TOKEN={a-reader-access-token}
curl https://localhost:8443/product-composite/999 -k -H "Authorization: Bearer $ACCESS_TOKEN" -X DELETE -i
```

> [!tip] 关键点：资源服务器**无需**回连授权服务器
> 日志里的授权信息是 product-composite **直接从 JWT 编码的 access token 中解出来的**（`docker-compose logs -f product-composite`），**不需要**与授权服务器通信。

> [!note] 幂等性提醒（呼应第 6 章）
> 即使指定 productId 在底层数据库中不存在，删除操作也**应返回 200**，因为删除是幂等的。

> [!info] 建议复习原书图表：第 735-736 页 - 图 11.11 / 11.12 / 11.13 / 11.14
> 无效 token → 401；有效 reader token 读 → 200；reader token 删 → 403（"insufficient scope"）；11.14 是 product-composite 日志中打印的授权信息（scope 列表等）。

##### 11.8.5 Testing Swagger UI with OAuth 2.0（p737）

1. 浏览器打开 `https://localhost:8443/openapi/swagger-ui.html`
2. 首页 Servers 下拉框旁多了一个 **Authorize** 按钮
3. 点击它 → 启动 authorization code 授权流程
4. Swagger UI 列出它将请求的 scope 清单 → 点 **select all** 全选 → 点 **Authorize**
5. 被重定向到授权服务器，未登录则登录（`u` / `p`）
6. 授权服务器请求同意 → 勾选两个 scope → 点 **Submit Consent**
7. Swagger UI 展示完成的授权流程信息 → 点 **Close** 回到首页
8. 之后可像第 5 章那样直接试 API；Swagger UI 会自动附带 token——在 Responses 下方的 curl 命令里能看到 access token

> [!info] 建议复习原书图表：第 737-738 页 - 图 11.15 / 11.16
> 11.15 是 Swagger UI 的 scope 选择弹窗；11.16 是授权流程完成后的摘要信息。

#### 11.9 Testing with an external OpenID Connect provider（p739）

自建授权服务器跑通了，那换成**经过认证的 OIDC provider** 呢？理论上应当开箱即用——用 **Auth0**（https://auth0.com/）验证；认证实现清单见 https://openid.net/developers/certified/。

路线：
1. 在 Auth0 建立账号，含 reader/writer 客户端与一个用户
2. 应用必要的改造，改用 Auth0 作为 OIDC provider
3. 跑测试脚本验证
4. 用 client credentials 与 authorization code 两种模式取 token
5. 用 token 调受保护 API
6. 用 user-info 端点获取更多用户信息

##### 11.9.1 Setting up and configuring an account in Auth0（p739）

Auth0 是**多租户**的：你可以在自己的租户域里创建 client、resource owner、resource server。大部分配置由脚本通过 **Auth0 Management API** 完成，但**必须先手工创建一个能访问 Management API 的客户端**。

手工步骤（p740-742）：

| 步骤 | 操作 |
|---|---|
| 1-2 | 打开 https://auth0.com → Sign up（邮箱自选）；创建租户域（作者用 `dev-ml.eu.auth0.com`）；到邮箱点开 **Please Verify Your Auth0 Account** 完成验证 |
| 3 | 注册后进入 Dashboard 的 Getting Started 页 |
| 4 | 左侧菜单展开 **Applications** → 点 **APIs** → 找到创建租户时自动生成的 **Auth0 Management API** |
| 5 | 点它并切到 **Test** 标签页 |
| 6 | 点 **CREATE & AUTHORIZE TEST APPLICATION**，得到一个可访问 Management API 的客户端 |
| 7 | 还需给该客户端**授权**使用 Management API |
| 8-11 | 切到 **Machine to Machine Applications** 标签 → 找到 `Auth0 Management API (Test Application)` → 展开 Authorized 旁的箭头 → 选 **All** → **UPDATE** → **CONTINUE**（注意：现在这个客户端权限极大） |
| 12 | 收集该客户端的 **Domain / Client ID / Client Secret** |
| 13 | 打开 `$BOOK_HOME/Chapter11/auth0/env.bash` 填入：`TENANT`（Domain）、`MGM_CLIENT_ID`、`MGM_CLIENT_SECRET` |
| 14 | 再填 `USER_EMAIL` / `USER_PASSWORD`（脚本将据此创建测试用户） |

```bash
cd $BOOK_HOME/Chapter11/auth0
./setup-tenant.bash
```

脚本会创建：

| 对象 | OAuth 术语 |
|---|---|
| reader、writer 两个 application | **client** |
| product-composite API（含 scope `product:read`、`product:write`） | **resource server** |
| 一个用户（用于测 authorization code 模式） | **resource owner** |
| 授权关系 | reader 得 `product:read`；writer 得 `product:read` + `product:write` |

> [!warning] 安全与运维提示
> - 像这样在脚本里**直接指定用户口令不算最佳实践**（Auth0 支持让用户自行设置口令，见 https://auth0.com/docs/connections/database/password-change）；此处仅为测试便利
> - **保存脚本末尾打印的 export 命令**，本章后面会反复用到
> - 到邮箱确认测试用户收到的 **Verify your email**
> - 脚本是**幂等**的，可重复运行（也方便重新拿到 reader/writer 的 client ID/secret）
> - 想清理可用 `reset-tenant.bash`

##### 11.9.2 Applying the required changes to use Auth0 as an OpenID provider（p745）

只需改两类东西：两个 **OAuth 资源服务器**（product-composite、gateway）的配置 + 测试脚本取 token 的方式。

**资源服务器侧**（p745）：用 OIDC 时只需配置**标准化 discovery 端点的基础 URI**。

```yaml
# product-composite 与 gateway 的 application.yml
spring.security.oauth2.resourceserver.jwt.issuer-uri: https://dev-ml.eu.auth0.com/
```

- 把值换成 `https://${TENANT}/`，`${TENANT}` 换成你的租户域名
- **别忘了结尾的 `/`**

> [!note] 该改动未落到仓库源码
> 原文提示：本节改动**没有**应用到本书 Git 仓库源码，需自行修改才看得到效果。

重新构建这两个服务：

```bash
cd $BOOK_HOME/Chapter11
./gradlew build && docker-compose up -d --build product-composite gateway
```

> [!tip] 好奇 discovery 文档里有什么？
> ```bash
> curl https://${TENANT}/.well-known/openid-configuration -s | jq
> ```

**测试脚本侧**（p746-748）：把从本地授权服务器取 token 的 `curl` 换成从 Auth0 取。

writer：

```bash
export TENANT=...
export WRITER_CLIENT_ID=...
export WRITER_CLIENT_SECRET=...
ACCESS_TOKEN=$(curl -X POST https://$TENANT/oauth/token \
  -d grant_type=client_credentials \
  -d audience=https://localhost:8443/product-composite \
  -d scope=product:read+product:write \
  -d client_id=$WRITER_CLIENT_ID \
  -d client_secret=$WRITER_CLIENT_SECRET -s | jq -r .access_token)
```

reader（**只请求 `product:read`**）：

```bash
export READER_CLIENT_ID=...
export READER_CLIENT_SECRET=...
READER_ACCESS_TOKEN=$(curl -X POST https://$TENANT/oauth/token \
  -d grant_type=client_credentials \
  -d audience=https://localhost:8443/product-composite \
  -d scope=product:read \
  -d client_id=$READER_CLIENT_ID \
  -d client_secret=$READER_CLIENT_SECRET -s | jq -r .access_token)
```

> [!note] Auth0 多了一层：`audience`
> Auth0 要求显式指定 access token 的**目标受众**（即打算用这个 token 调用的 API）。若 API 实现侧校验 `audience` 字段，就能阻止「拿为别的目的签发的 token 来访问本 API」。**建议在自己的服务里加一条校验**：确认本服务 URL（此处 `https://localhost:8443/product-composite`）在 audience 列表里。

##### 11.9.3 Running the test script with Auth0 as the OpenID Connect provider（p748）

```bash
./test-em-all.bash
docker-compose logs product-composite | grep "Authorization info"
```

| 客户端 | 日志中看到的 scope |
|---|---|
| writer | `product:read` + `product:write` |
| reader | 仅 `product:read` |

> [!info] 建议复习原书图表：第 748-749 页 - 图 11.21 / 11.22
> product-composite 日志中的 "Authorization info"：writer 调用列出两个 scope，reader 调用只列出 `product:read`。

##### 11.9.4 Acquiring access tokens from Auth0（p749-750）

**client credentials**：

```bash
export TENANT=...
export WRITER_CLIENT_ID=...
export WRITER_CLIENT_SECRET=...
curl -X POST https://$TENANT/oauth/token \
  -d grant_type=client_credentials \
  -d audience=https://localhost:8443/product-composite \
  -d scope=product:read+product:write \
  -d client_id=$WRITER_CLIENT_ID \
  -d client_secret=$WRITER_CLIENT_SECRET
```

日志里现在还多了 **audience** 信息。

**authorization code**：

```text
https://${TENANT}/authorize?audience=https://localhost:8443/product-composite
  &scope=openid email product:read product:write
  &response_type=code&client_id=${WRITER_CLIENT_ID}
  &redirect_uri=https://my.redirect.uri&state=845361
```

1. 浏览器打开上面的 URL（替换 `${TENANT}` 与 `${WRITER_CLIENT_ID}`）→ Auth0 登录页
2. 登录成功后 → Auth0 请求 consent
3. 浏览器地址栏里就能看到 authorization code（与本地授权服务器那次一样）
4. 取出 code 换 token：

```bash
CODE=...
export TENANT=...
export WRITER_CLIENT_ID=...
export WRITER_CLIENT_SECRET=...
curl -X POST https://$TENANT/oauth/token \
  -d grant_type=authorization_code \
  -d client_id=$WRITER_CLIENT_ID \
  -d client_secret=$WRITER_CLIENT_SECRET \
  -d code=$CODE \
  -d redirect_uri=https://my.redirect.uri -s | jq .
```

> [!info] 建议复习原书图表：第 751-752 页 - 图 11.23 / 11.24 / 11.25
> Auth0 的登录页 → 同意页 → 浏览器地址栏返回 code。

##### 11.9.5 Calling protected APIs using the Auth0 access tokens（p753）

```bash
# 只读 API
ACCESS_TOKEN=...
curl https://localhost:8443/product-composite/1 -k -H "Authorization: Bearer $ACCESS_TOKEN" -i

# 更新类 API（删除）
ACCESS_TOKEN=...
curl https://localhost:8443/product-composite/999 -k -H "Authorization: Bearer $ACCESS_TOKEN" -X DELETE -i
```

因为请求了两个 scope（`product:read` + `product:write`），两次调用都应返回 **200 OK**。

##### 11.9.6 Getting extra information about the user（p753）

上一步日志里看不到「发起请求的用户」信息。若要让 API 实现多了解用户，可调用 Auth0 的 **userinfo 端点**（其 URL 可从 OIDC discovery 端点响应中获得）：

```bash
export TENANT=...
curl -H "Authorization: Bearer $ACCESS_TOKEN" https://$TENANT/userinfo -s | jq
```

> [!warning] 仅适用于 authorization code 模式签发的 token
> **client credentials** 模式签发的 token **不含任何用户信息**，调用 userinfo 会返回错误。
> 该端点还可用来**验证用户是否已在 Auth0 中吊销了该 token**。

收尾：

```bash
docker-compose down
```

#### 11.10 Summary（p754）

- 用 **Spring Security** 启用 HTTPS，防第三方窃听
- 用 **HTTP Basic** 限制 **Eureka** 发现服务器的访问
- 用 **OAuth 2.0 + OIDC** 让第三方客户端以用户名义访问 API，而**用户无需与客户端共享凭证**
- 既会用 **Spring Authorization Server** 搭本地授权服务器，也会改为使用外部 OIDC provider **Auth0**

> [!question] 引出下一章
> 遗留问题：**配置管理**。每个微服务实例都要各自提供配置，难以总览；跨多个微服务的配置更新很麻烦；而且部分配置含**敏感信息**（凭证、证书）。→ 第 12 章的 **Spring Cloud Config Server** 正是为了解决这两类问题。

#### 11.11 Questions（p755）

| # | 问题 | 思路 |
|---|---|---|
| 1 | 自签证书的优缺点？ | 优：开发期零成本、`keytool` 一条命令即可；缺：浏览器/客户端不信任需手动放行，**只适合开发**，生产必须用 CA 签发证书（11.4.3 用 volume + 环境变量在运行时替换） |
| 2 | OAuth 2.0 **authorization code** 的作用？ | 让 token 不经过不安全的浏览器：浏览器只拿到**一次性、短时效**的 code，再由服务端代码用 code + **client secret** 换 token |
| 3 | OAuth 2.0 **scope** 的作用？ | 表达 access token 的**权限边界**；资源服务器据此做细粒度授权（如 `product:read` vs `product:write`，Spring Security 中检查 `SCOPE_xxx`） |
| 4 | token 是 **JWT** 意味着什么？ | token 本身是自包含的 JSON claims 集合，且被**数字签名** |
| 5 | 如何信任 JWT 中的信息？ | 用授权服务器 **jwk-set 端点**提供的**公钥验签**；资源服务器**无需回连**授权服务器 |
| 6 | authorization code 模式适合**原生移动 App** 吗？ | 适合，但移动端属公开客户端、保不住 client secret → 必须配 **PKCE**（OAuth 2.1 已将其纳入并对公开客户端强制） |
| 7 | **OpenID Connect** 在 OAuth 2.0 之上加了什么？ | **ID token**（JWT，含用户身份 claims，可验签）、**discovery endpoint**（标准化端点发现）、**user-info endpoint**（凭 token 取更多用户信息）；即补上了「**认证**」这一环 |

### 第 12 章 Centralized Configuration（p757）

> [!abstract] 本章主线
> 第 11 章末尾抛出的配置痛点：微服务一多，配置文件散落各处、难以总览；跨服务的配置更新困难；部分配置还含**敏感信息**。
> 本章引入 **Spring Cloud Configuration Server（config server）**：把所有微服务的配置文件放进**中央配置仓库**，微服务启动时向 config server 拉取自己的配置；同时用 **HTTP Basic** 保护 API、用 **对称密钥加密**保护落盘的敏感值。

本章主题（p757）：

| # | 主题 |
|---|---|
| 1 | Spring Cloud Configuration server 简介 |
| 2 | 搭建 config server |
| 3 | 配置 config server 的客户端 |
| 4 | 组织配置仓库的结构 |
| 5 | 实际试用 Spring Cloud Configuration server |

#### 12.1 Technical requirements（p758）

- 工具安装见第 21 章（macOS）/ 第 22 章（Windows）
- 源码目录：`$BOOK_HOME/Chapter12`
- 想看「加 config server 改了什么」，diff 比对 `$BOOK_HOME/Chapter11` 与 `$BOOK_HOME/Chapter12`

#### 12.2 Introduction to the Spring Cloud Configuration server（p758）

config server 被加入既有系统景观，**位于 edge server 之后**，与其他微服务同构：

> [!info] 建议复习原书图表：第 758 页 - 图 12.1
> 系统景观中新增 config-server，位置与 product/review/recommendation 等并列，全部藏在 edge server 之后；微服务启动时先从 config server 拉配置。

搭建前有三个决策点：

| 决策 | 选项 |
|---|---|
| 配置仓库的**存储类型** | Git 仓库 / 本地文件系统 / HashiCorp Vault / JDBC 数据库 |
| 客户端**初始连接**对象 | 先连 config server（默认），或先连发现服务器再找 config server（discovery-first） |
| **配置的安全** | API 防未授权访问 + 敏感信息**不落明文** |

##### 12.2.1 Selecting the storage type of the configuration repository（p759）

可选后端（完整清单见 https://cloud.spring.io/spring-cloud-config/reference/html/#_environment_repository）：

| 后端 | 备注 |
|---|---|
| **Git repository** | 最常用，可版本化 |
| **Local filesystem** | 本章采用；需启用 Spring profile **`native`** |
| **HashiCorp Vault** | 天然适合密钥 |
| **JDBC database** | — |
| AWS Parameter Store / Secrets Manager | 由 Spring Cloud AWS 项目额外提供（https://docs.awspring.io/spring-cloud-aws/docs/current/reference/html/index.html） |

本章用本地文件系统，仓库位置由属性指定：

```yaml
spring.cloud.config.server.native.searchLocations: ...
```

##### 12.2.2 Deciding on the initial client connection（p760）

| 方案 | 说明 |
|---|---|
| **默认：先连 config server** | 客户端先取配置，再据此连发现服务器注册自己。**好处**：发现服务器的配置也能放进 config server |
| 先连发现服务器（discovery-first） | 客户端先找 Eureka，再找到 config server 实例拿配置；见 https://docs.spring.io/spring-cloud-config/docs/3.0.2/reference/html/#discovery-first-bootstrap |

> [!warning] 单点故障风险
> 「先连 config server」的隐忧是 config server 会变成**单点故障**；若走 discovery-first，就可以注册**多个** config server 实例来避免。
> 后续第 15 章讲 [[Kubernetes]] 时会看到：**一个 Service 后面跑多个容器**（如多个 config server）即可消除单点。

##### 12.2.3 Securing the configuration（p760）

**传输中（in transit）**：config server 的 API 经 edge server 暴露，而 edge server 已用 HTTPS → 天然防窃听；另外用 **HTTP Basic** 校验调用方身份，只需在 config server 引入 Spring Security 并设置环境变量 `SPRING_SECURITY_USER_NAME` / `SPRING_SECURITY_USER_PASSWORD`。

**落盘（at rest）**：config server 支持加密存储，可选**对称密钥**（简单）或**非对称密钥**（更安全但更难管理）。本章用对称密钥，启动时通过环境变量 **`ENCRYPT_KEY`** 注入。

| 场景 | 建议 |
|---|---|
| 开发期 | 经 edge server 暴露 config server API 很方便 |
| 生产 | **应锁死**外部对 config server 与 `/encrypt`、`/decrypt`、`/actuator` 端点的访问 |

非对称密钥详见 https://docs.spring.io/spring-cloud-config/docs/3.0.2/reference/html/#_key_management

##### 12.2.4 Introducing the config server API（p761）

| 端点 | 用途 |
|---|---|
| `/actuator` | 标准 actuator 端点（开发有用，**上生产前必须收紧**） |
| `/encrypt`、`/decrypt` | 加密/解密敏感信息（同样**必须锁死**） |
| `/{microservice}/{profile}` | 返回指定微服务在指定 Spring profile 下的配置 |

#### 12.3 Setting up a config server（p762）

八步搭建：

1. 用 Spring Initializr 创建 Spring Boot 项目（同第 3 章）
2. `build.gradle` 加依赖：`spring-cloud-config-server`、`spring-boot-starter-security`
3. 应用类加注解：

```java
@EnableConfigServer
@SpringBootApplication
public class ConfigServerApplication {
```

4. `application.yml`：

```yaml
server.port: 8888
spring.cloud.config.server.native.searchLocations: file:${PWD}/config-repo
management.endpoint.health.show-details: "ALWAYS"
management.endpoints.web.exposure.include: "*"
logging:
  level:
    root: info
---
spring.config.activate.on-profile: docker
spring.cloud.config.server.native.searchLocations: file:/config-repo
```

> 最关键的是 `spring.cloud.config.server.native.searchLocations`——指明配置仓库在哪。

5. edge server 加路由规则（见下）
6. 加 Dockerfile，并在**三个** Docker Compose 文件中定义 config server
7. 把敏感参数外置到标准 Docker Compose 环境文件 `.env`
8. 加入公共构建文件 `settings.gradle`：`include ':spring-cloud:config-server'`

源码位置：`$BOOK_HOME/Chapter12/spring-cloud/config-server`

##### 12.3.1 Setting up a routing rule in the edge server（p763）

```yaml
 - id: config-server
   uri: http://${app.config-server}:8888
  predicates:
  - Path=/config/**
  filters:
  - RewritePath=/config/(?<segment>.*), /$\{segment}
```

- `RewritePath` filter 会**剥掉 URL 前缀 `/config`**，再转发给 config server
- edge server 侧放行、把安全检查**委托给 config server**：

```java
  .pathMatchers("/config/**").permitAll()
```

试例（取 product 服务在 docker profile 下的配置）：

```bash
curl https://dev-usr:dev-pwd@localhost:8443/config/product/docker -ks | jq
```

##### 12.3.2 Configuring the config server for use with Docker（p764）

- Dockerfile 与其他微服务一致，**只是暴露 8888 而非 8080**
- Docker Compose 中的定义与其他微服务略有不同：

```yaml
config-server:
  build: spring-cloud/config-server
  mem_limit: 512m
  environment:
    - SPRING_PROFILES_ACTIVE=docker,native
    - ENCRYPT_KEY=${CONFIG_SERVER_ENCRYPT_KEY}
    - SPRING_SECURITY_USER_NAME=${CONFIG_SERVER_USR}
    - SPRING_SECURITY_USER_PASSWORD=${CONFIG_SERVER_PWD}
  volumes:
    - $PWD/config-repo:/config-repo
```

| 项 | 作用 |
|---|---|
| Spring profile **`native`** | 告知 config server：配置仓库基于**本地文件** |
| `ENCRYPT_KEY` | 加/解密敏感配置用的**对称密钥** |
| `SPRING_SECURITY_USER_NAME/PASSWORD` | HTTP Basic 的凭证 |
| volume | 把宿主机的 `config-repo` 挂进容器的 `/config-repo` |

三个 `${...}` 变量由 Docker Compose 从 `.env` 文件取值：

```bash
CONFIG_SERVER_ENCRYPT_KEY=my-very-secure-encrypt-key
CONFIG_SERVER_USR=dev-usr
CONFIG_SERVER_PWD=dev-pwd
```

> [!warning] `.env` 里的三项都是敏感信息
> 除开发测试外必须妥善保护；**一旦丢失 ENCRYPT_KEY，配置仓库中已加密的信息将无法解密**。

#### 12.4 Configuring clients of a config server（p765）

五步改造：

1. `build.gradle` 加依赖：**`spring-cloud-starter-config`** 与 **`spring-retry`**
2. 把 `application.yml` **移到配置仓库**，并按 `spring.application.name` 指定的客户端名重命名（如 `product.yml`）
3. 在 `src/main/resources` 新建一份 `application.yml`，只放「**连接 config server 所需**」的配置
4. 在 Docker Compose 文件中为各服务注入访问 config server 的凭证：

```yaml
product:
  environment:
    - CONFIG_SERVER_USR=${CONFIG_SERVER_USR}
    - CONFIG_SERVER_PWD=${CONFIG_SERVER_PWD}
```

5. 跑 Spring Boot 自动化测试时**禁用** config server：

```java
@DataMongoTest(properties = {"spring.cloud.config.enabled=false"})
@DataJpaTest(properties = {"spring.cloud.config.enabled=false"})
@SpringBootTest(webEnvironment=RANDOM_PORT, properties = {"eureka.client.enabled=false", "spring.cloud.config.enabled=false"})
```

##### 12.4.1 Configuring connection information（p766）

新的 `src/main/resources/application.yml` 对所有客户端**内容相同**，只有 `spring.application.name` 不同：

```yaml
spring.config.import: "configserver:"
spring:
  application.name: product
  cloud.config:
    failFast: true
    retry:
      initialInterval: 3000
      multiplier: 1.3
      maxInterval: 10000
      maxAttempts: 20
    uri: http://localhost:8888
    username: ${CONFIG_SERVER_USR}
    password: ${CONFIG_SERVER_PWD}
---
spring.config.activate.on-profile: docker
spring.cloud.config.uri: http://config-server:8888
```

该配置使客户端：

| 行为 | 参数 |
|---|---|
| Docker 外连 `http://localhost:8888`，容器内连 `http://config-server:8888` | `uri` + docker profile 覆盖 |
| 用 HTTP Basic 认证 | `username` / `password` |
| 启动期最多重试连接 **20** 次 | `maxAttempts: 20` |
| 首次重试等待 **3 秒** | `initialInterval: 3000` |
| 后续等待时间按 **1.3 倍**增长 | `multiplier: 1.3` |
| 重试最大间隔 **10 秒** | `maxInterval: 10000` |
| 20 次仍失败则**启动失败** | `failFast: true` |

> [!tip] 为什么要重试？
> 当整个微服务景观用 `docker-compose up` **一次性拉起**时，很多客户端会**在 config server 就绪之前**就去连接。重试逻辑让它们最终都能连上——这是对抗**临时性连接问题**的关键。

> [!note] Spring Boot 2.4 的配置处理变化（p766 边栏）
> - 多属性文件的**加载顺序**：2.4.0 起按**定义顺序**加载
> - **覆盖规则**：2.4.0 起**文件中靠后的声明覆盖靠前的**
> - 新增 `spring.config.import` 作为加载**额外属性文件**的通用机制
> - 详见 https://spring.io/blog/2020/08/14/config-file-processing-in-spring-boot-2-4
> - Spring Cloud Config **v3.0.0**（随 Spring Cloud 2020.0.0）支持该新机制并作为默认 → 专用的 **`bootstrap.yml` 被标准 `application.yml` + `spring.config.import` 取代**；仍可走 legacy bootstrap 方式，见 https://docs.spring.io/spring-cloud-config/docs/3.0.2/reference/html/#config-data-import

#### 12.5 Structuring the configuration repository（p768）

迁移后各配置文件中出现大量**公共配置**（actuator、**Eureka**、RabbitMQ、Kafka 连接信息），这些被抽到**公共文件 `application.yml`**，由所有客户端共享：

```text
config-repo/
├── application.yml          # 公共配置，所有客户端共享
├── auth-server.yml
├── eureka-server.yml
├── gateway.yml
├── product-composite.yml
├── product.yml
├── recommendation.yml
└── review.yml
```

配置仓库位于 `$BOOK_HOME/Chapter12/config-repo`。

#### 12.6 Trying out the Spring Cloud Configuration server（p768）

三步：① 从源码构建并跑测试脚本；② 试用 config server API 取配置；③ 加解密敏感信息。

##### 12.6.1 Building and running automated tests（p768）

```bash
cd $BOOK_HOME/Chapter12
./gradlew build && docker-compose build
./test-em-all.bash start
```

##### 12.6.2 Getting the configuration using the config server API（p769）

通过 edge server 的 `/config` 前缀访问，并用 `.env` 中的凭证做 HTTP Basic：

```bash
curl https://dev-usr:dev-pwd@localhost:8443/config/product/docker -ks | jq .
```

响应结构（为可读性省略大量属性）：

```json
{
  "name": "product",
  "profiles": ["docker"],
  "propertySources": [
    { "name": "...file [/config-repo/product.yml]...",
      "source": { "spring.config.activate.on-profile": "docker", "server.port": 8080 } },
    { "name": "...file [/config-repo/product.yml]...",
      "source": { "server.port": 7001 } },
    { "name": "...file [/config-repo/application.yml]...",
      "source": { "spring.config.activate.on-profile": "docker" } },
    { "name": "...file [/config-repo/application.yml]...",
      "source": { "app.eureka-password": "p", "spring.rabbitmq.password": "guest" } }
  ]
}
```

| 要点 | 说明 |
|---|---|
| propertySources 按**优先级**返回 | 同一属性出现在多处时，**响应中靠前者优先** |
| 优先级顺序 | `product.yml`(docker) → `product.yml`(default) → `application.yml`(docker) → `application.yml`(default) |
| 端口取值 | 因为 `"server.port": 8080` 出现在 `7001` **之前**，最终用 **8080** 而非 7001 |
| 敏感信息 | API 返回的是**明文**（如 `p`、`guest`），但**磁盘上是加密的** |

磁盘上的写法（`{cipher}` 前缀）：

```yaml
app:
  eureka-password: '{cipher}bf298f6d5f878b342f9e44bec08cb9ac00b4ce57e98316f030194a225fac89fb'
spring.rabbitmq:
  password: '{cipher}17fcf0ae5b8c5cf87de6875b699be4a1746dd493a99d926c7a26a68c422117ef'
```

##### 12.6.3 Encrypting and decrypting sensitive information（p771）

```bash
# 加密（注意必须用 --data-urlencode，以正确处理 '+' 等特殊字符）
curl -k https://dev-usr:dev-pwd@localhost:8443/config/encrypt --data-urlencode "hello world"

# 解密（验证磁盘上已加密的值）
curl -k https://dev-usr:dev-pwd@localhost:8443/config/decrypt \
  -d 9eca39e823957f37f0f0f4d8b2c6c46cd49ef461d1cab20c65710823a8b412ce
```

> [!warning] `--data-urlencode` 不可省
> 调 `/encrypt` 时必须用该 flag，否则 `+` 等特殊字符会被错误处理。

在配置文件中使用加密值的**固定格式**：加 `{cipher}` 前缀并用**单引号包裹**：

```yaml
my-secret:  '{cipher}9eca39e823957f37f0f0f4d8b2c6c46cd49ef461d1cab20c65710823a8b412ce'
```

config server 一旦发现 `'{cipher}...'` 格式的值，会**先用密钥解密再发给客户端**。

> [!info] 建议复习原书图表：第 771-772 页 - 图 12.2 / 12.3
> 12.2 是 `/encrypt` 返回的密文串；12.3 是 `/decrypt` 还原出 `hello world`。

收尾：`docker-compose down`

#### 12.7 Summary（p772）

- 用 **Spring Cloud Config Server** 集中管理配置：**公共配置放 `application.yml` 共享，服务特有配置放各自的 yml**
- 微服务改为**启动时从 config server 拉取配置**，并配置了**重试**以应对 config server 临时不可用
- 安全三重：API 用 **HTTP Basic** 认证；经 edge server 走 **HTTPS** 防窃听；落盘敏感值用 **`/encrypt`** 加密
- **开发期**暴露 config server API 方便，但**上生产前必须锁死**

> [!question] 引出下一章
> 下一章用 **Resilience4j** 缓解**同步通信过度使用**带来的隐患——断路器 + 超时限制器 + 重试。

#### 12.8 Questions（p773）

1. **review 服务启动时会向 config server 发什么 API 请求取配置？**
   → `GET /review/{profile}`（经 edge server 即 `/config/review/docker`），即 `/{microservice}/{profile}` 端点，profile 为其激活的 Spring profile（Docker 下为 `docker`）
2. **`docker-compose up -d` 起的 review 服务，调 `curl .../config/application/default` 应返回什么？**
   → 返回**公共配置文件 `application.yml` 中 default profile 部分**的属性（注意：这里请求的是 `application` 这个「应用名」，即公共配置，**不是** review 自己的配置；且 profile 为 `default` 而非 `docker`，所以不含 docker 专属段）
3. **Spring Cloud Config 支持哪些仓库后端？**
   → Git、本地文件系统、HashiCorp Vault、JDBC 数据库（另经 Spring Cloud AWS 可扩展到 AWS Parameter Store / Secrets Manager）
4. **如何用 Spring Cloud Config 加密落盘敏感信息？**
   → 用 `/encrypt` 端点生成密文，在配置文件中写成 `'{cipher}...'`（**单引号包裹**）；config server 发送给客户端前自动用 `ENCRYPT_KEY` 解密；`/decrypt` 可反向验证
5. **如何保护 config server API 不被滥用？**
   → 引入 Spring Security + HTTP Basic（`SPRING_SECURITY_USER_NAME/PASSWORD`）；经 edge server 走 HTTPS；生产环境**关闭外部暴露**，并锁死 `/encrypt`、`/decrypt`、actuator
6. **先连 config server vs 先连发现服务器，各有什么优劣？**
   → 先连 config server（默认）：可把**发现服务器自身的配置也放进 config server**，但 config server 会成为**单点故障**；先连发现服务器（discovery-first）：可注册**多个** config server 实例消除单点，代价是多一层依赖与配置复杂度

### 第 13 章 Improving Resilience Using Resilience4j（p775）

> [!abstract] 本章主线
> 大规模**同步通信**的微服务景观里，下游服务「变慢」或「不响应」会沿调用链放大。本章用 **Resilience4j** 的**三个机制**解决两类最常见的故障：
>
> | 故障类型 | 应对机制 |
> |---|---|
> | 下游开始**响应缓慢或完全不响应** | **Circuit Breaker（断路器）** + **TimeLimiter（超时限制器）** |
> | 请求**偶发随机失败**（如临时网络抖动） | **Retry（重试）** |
>
> 三个机制全部加在 **product-composite → product** 这一次调用上（即 `ProductCompositeIntegration` 类）。

> [!info] 建议复习原书图表：第 777 页 - 图 13.1
> 弹性能力施加在 product-composite 调 product 的同步调用上。（图中为可读性**省略**了各微服务到 config server / 发现服务器的同步调用。）

> [!note] 为什么选 Resilience4j 而不是别的？（p777 边栏）
> - **Spring Cloud Circuit Breaker** 是 Spring Cloud 后来加的断路器**抽象层**，底层可配 Resilience4j；但它**不提供** retry、time limiter、bulkhead、rate limiter 的一体化支持
> - **Reactor** 自带 retry/timeout（`Mono.retryWhen()`、`Mono.timeout()`）
> - **Spring Retry**（spring-retry）**不支持响应式编程模型**
> - 结论：没有一个替代方案能像 Resilience4j 这样在 Spring Boot 环境里用「依赖 + 注解 + 配置」优雅一致地提供**一整套**弹性机制；且 **Resilience4j 的注解与编程风格无关**（响应式/命令式都行）

#### 13.1 Technical requirements（p776）

- 工具安装见第 21 章（macOS）/ 第 22 章（Windows）
- 源码目录：`$BOOK_HOME/Chapter13`
- 想看「加弹性改造了什么」，diff 比对 `$BOOK_HOME/Chapter12` 与 `$BOOK_HOME/Chapter13`

#### 13.2 Introducing the Resilience4j resilience mechanisms（p776）

##### 13.2.1 Introducing the circuit breaker（p778）

快速回顾第 8 章的状态图：

> [!info] 建议复习原书图表：第 778 页 - 图 13.2
> 断路器状态图：**Closed →（故障率超阈值）→ Open →（等待期结束）→ Half-Open →（探测成功）→ Closed /（再次失败）→ Open**

关键能力：

| 能力 | 说明 |
|---|---|
| **Open（开路）** | 检测到过多故障时**打开电路**，不再放行新调用 |
| **Fail-fast（快速失败）** | 开路后**不再等超时发生**，直接把调用**重定向到 fallback 方法**；fallback 可返回本地缓存数据或立即返回错误消息 → 防止微服务被拖成无响应，**高负载下尤其有用** |
| **Half-Open（半开）** | 过一段时间后放行新调用，试探问题是否消失；若再失败则**回到 Open + fail-fast**，否则**回到 Closed** 正常运作 → 使微服务具备**自愈**能力 |

运行时可观测性（三种暴露方式）：

| 渠道 | 端点 |
|---|---|
| 当前状态 | `/actuator/health` |
| 事件（如状态迁移） | `/actuator/circuitbreakerevents` |
| 指标 | 接入 Spring Boot metrics，可推给 **Prometheus**（第 20 章实战） |

本章配置参数（p779-781）：

| 参数 | 取值 | 含义 |
|---|---|---|
| `slidingWindowType` | `COUNT_BASED` | 滑动窗口类型：按**调用次数**（而非时间）统计最近事件 |
| `slidingWindowSize` | `5` | Closed 状态下用于判定是否开路的**调用样本数** |
| `failureRateThreshold` | `50`（%） | 失败率阈值；配合 size=5 → **最近 5 次中 ≥3 次失败即开路** |
| `automaticTransitionFromOpenToHalfOpenEnabled` | `true` | 等待期结束后**自动**转 Half-Open（否则要等第一个调用触发） |
| `waitDurationInOpenState` | `10000` ms | Open 状态保持 **10 秒**后转 Half-Open |
| `permittedNumberOfCallsInHalfOpenState` | `3` | Half-Open 下用**前 3 次调用**判定；阈值 50% → **3 次中 ≥2 次失败则重新开路**，否则闭合 |
| `ignoreExceptions` | `NotFoundException`、`InvalidInputException` | **不计为故障**的异常：业务预期异常（查不到、输入非法）不应触发开路 |

健康端点相关的两个参数：

| 参数 | 取值 | 含义 |
|---|---|---|
| `registerHealthIndicator` | `true` | 让 Resilience4j 把断路器状态填进 health 端点 |
| `allowHealthIndicatorToFail` | `false` | **不让**断路器状态影响 health 端点状态——即使某断路器处于 Open/Half-Open，组件 health 仍报 **UP** |

> [!warning] 这里其实是断路器的核心价值
> 把 `allowHealthIndicatorToFail` 设为 `true` 会**毁掉**引入断路器的意义：依赖组件挂了不代表本组件就该被判定为 DOWN。旧版 Resilience4j 确实行事如此，新版已修正为默认 `false`；作者仍显式写在配置里以强调这层关系。

还需开启 actuator 暴露：

```yaml
management.health.circuitbreakers.enabled: true
```

完整参数清单：https://resilience4j.readme.io/docs/circuitbreaker#create-and-configure-a-circuitbreaker

##### 13.2.2 Introducing the time limiter（p781）

断路器**由异常触发，不由超时本身触发**。为了让「慢服务」也能触发断路器，需要 **TimeLimiter** 超时后抛异常。

| 参数 | 取值 | 含义 |
|---|---|---|
| `timeoutDuration` | `2s` | 等待调用完成的时长，超时抛 timeout 异常 |

##### 13.2.3 Introducing the retry mechanism（p781）

适用于**随机、偶发**故障（临时网络抖动）：失败后按可配置延迟重试若干次。

> [!warning] 最重要的限制：只能对**幂等**服务重试
> 同一请求调用一次或多次结果必须相同。**读**是幂等的，**创建通常不是**——你绝不希望因为第一次创建订单的响应在网络中丢失，重试机制就**意外创建了两个订单**。

| 参数 | 取值 | 含义 |
|---|---|---|
| `maxAttempts` | `3` | 含首次调用在内的总尝试次数 → 首次失败后**最多再重试 2 次** |
| `waitDuration` | `1000` ms | 重试间隔 **1 秒** |
| `retryExceptions` | `InternalServerError` | 触发重试的异常类型；这里只在 HTTP **500** 时重试 |

可观测性：与断路器相同方式暴露**事件与指标**，但**不提供 health 信息**；重试事件在 `/actuator/retryevents`。
完整参数：https://resilience4j.readme.io/docs/retry#create-and-configure-retry

#### 13.3 Adding the resilience mechanisms to the source code（p782）

顺序：① 先加**可编程延迟与随机错误**（便于测试）→ ② 加断路器 + 超时限制器 → ③ 加重试 → ④ 扩展测试脚本。

遵循 Spring Boot 惯例三部曲：**加 starter 依赖 → 加注解 → 加配置**。

> [!note] 放置位置：集成层
> 处理弹性是**集成层的职责**，因此三个机制都放在 **`ProductCompositeIntegration`**；业务逻辑类 `ProductCompositeServiceImpl` **完全不知道**弹性机制的存在。

> [!warning] 重试与断路器的参数要一起调
> 小心配置，别让断路器**在重试跑完之前**就开路了。

##### 13.3.1 Adding programmable delays and random errors（p783）

新增两个**可选** query 参数，composite API 会**透传**给 product API：

| 参数 | 效果 |
|---|---|
| `delay` | 让 product 微服务的 `getProduct` **延迟响应**，单位**秒**（如 `delay=3`） |
| `faultPercent` | 让 product 微服务**按概率随机抛异常**，取值 0-100（如 `25` → 平均**每 4 次调用失败 1 次**），失败时返回 HTTP **500** |

> [!note] 原文术语不一致（已核实）
> p783 的功能描述里把这个参数写成 **`faultPercentage`**，但紧接着的 API 定义、yml 与测试脚本里用的都是 **`faultPercent`**。以代码/脚本为准：**实际参数名是 `faultPercent`**。

**API 定义改动**（api 项目两个接口）：

```java
// ProductCompositeService
Mono<ProductAggregate> getProduct(
    @PathVariable int productId,
    @RequestParam(value = "delay", required = false, defaultValue = "0") int delay,
    @RequestParam(value = "faultPercent", required = false, defaultValue = "0") int faultPercent
);

// ProductService
Mono<Product> getProduct(
     @PathVariable int productId,
     @RequestParam(value = "delay", required = false, defaultValue = "0") int delay,
     @RequestParam(value = "faultPercent", required = false, defaultValue = "0") int faultPercent
);
```

两个参数都**可选且默认 0**（= 关闭延迟与错误注入）。

> [!warning] 仅限开发/测试，禁止进生产
> 第 18 章讲 **service mesh** 时会给出更好的做法：**不改微服务源码**就能受控地注入延迟与错误，专门用于验证弹性能力。

**product-composite 改动**（透传）：

```java
// ProductCompositeServiceImpl
public Mono<ProductAggregate> getProduct(int productId, int delay, int faultPercent) {
    return Mono.zip(
        ...
        integration.getProduct(productId, delay, faultPercent),
        ....
```

```java
// ProductCompositeIntegration
public Mono<Product> getProduct(int productId, int delay, int faultPercent) {
    URI url = UriComponentsBuilder.fromUriString(
      PRODUCT_SERVICE_URL + "/product/{productId}?delay={delay}"
      + "&faultPercent={faultPercent}")
      .build(productId, delay, faultPercent);
  return webClient.get().uri(url).retrieve()...
```

**product 微服务改动**（真正实现延迟与随机错误，`ProductServiceImpl`）：

```java
public Mono<Product> getProduct(int productId, int delay, int faultPercent) {
  ...
  return repository.findByProductId(productId)
    .map(e -> throwErrorIfBadLuck(e, faultPercent))
    .delayElement(Duration.ofSeconds(delay))
    ...
}
```

先 `throwErrorIfBadLuck(...)` 决定是否抛异常，再用 `Mono.delayElement` 施加延迟。

```java
private ProductEntity throwErrorIfBadLuck(ProductEntity entity, int faultPercent) {
  if (faultPercent == 0) { return entity; }
  int randomThreshold = getRandomNumber(1, 100);
  if (faultPercent < randomThreshold) {
    LOG.debug("We got lucky, no error occurred, {} < {}", faultPercent, randomThreshold);
  } else {
    LOG.debug("Bad luck, an error occurred, {} >= {}", faultPercent, randomThreshold);
    throw new RuntimeException("Something went wrong...");
  }
  return entity;
}

private final Random randomNumberGenerator = new Random();
private int getRandomNumber(int min, int max) {
  if (max < min) { throw new IllegalArgumentException("Max must be greater than min"); }
  return randomNumberGenerator.nextInt((max - min) + 1) + min;
}
```

##### 13.3.2 Adding a circuit breaker and a time limiter（p786）

**① 加依赖**（`build.gradle`，写作时最新版 **v1.7.0**）：

```groovy
ext {
   resilience4jVersion = "1.7.0"
}
dependencies {
    implementation "io.github.resilience4j:resilience4j-spring-boot2:${resilience4jVersion}"
    implementation "io.github.resilience4j:resilience4j-reactor:${resilience4jVersion}"
    implementation 'org.springframework.boot:spring-boot-starter-aop'
    ...
}
```

> [!warning] 版本被 Spring Cloud 覆盖的坑
> Spring Cloud 的依赖管理会把它**自带的旧版** Resilience4j 强加给你。解决办法：在 `dependencyManagement` 中**列出所有要用的子项目并显式指定版本**——这是由 Spring Cloud 依赖管理导致的 **workaround**：

```groovy
dependencyManagement {
    imports {
        mavenBom "org.springframework.cloud:spring-cloud-dependencies:${springCloudVersion}"
    }
    dependencies {
        dependency "io.github.resilience4j:resilience4j-spring:${resilience4jVersion}"
        ...
    }
}
```

**② 加注解**（`ProductCompositeIntegration.getProduct()`）：

```java
@TimeLimiter(name = "product")
@CircuitBreaker(name = "product", fallbackMethod = "getProductFallbackValue")
public Mono<Product> getProduct(int productId, int delay, int faultPercent) {
  ...
}
```

- `name = "product"` 用于**关联配置项**
- `fallbackMethod` 指定断路器**开路时**调用的兜底方法

> [!note] 断路器要生效，被注解的方法必须作为 Spring bean 被调用
> 此处 integration 类由 Spring 注入到 `ProductCompositeServiceImpl`，因此天然是 Spring bean：

```java
private final ProductCompositeIntegration integration;
@Autowired
public ProductCompositeServiceImpl(... ProductCompositeIntegration integration) {
  this.integration = integration;
}
public Mono<ProductAggregate> getProduct(int productId, int delay, int faultPercent) {
  return Mono.zip(..., integration.getProduct(productId, delay, faultPercent), ...
```

**③ 加 fail-fast 兜底逻辑**（p788）：

- 兜底方法的签名 = 原方法签名 + **最后一个额外参数**（接收触发断路器的异常）
- 这里只关心 **Open 状态下的 `CallNotPermittedException`**：断路器开路时**不会放行**对底层方法的调用，而是**立即抛出**该异常

```java
private Mono<Product> getProductFallbackValue(int productId, int delay, int faultPercent,
    CallNotPermittedException ex) {
  if (productId == 13) {
    String errMsg = "Product Id: " + productId + " not found in fallback cache!";
    throw new NotFoundException(errMsg);
  }
  return Mono.just(new Product(productId, "Fallback product" + productId, productId,
      serviceUtil.getServiceAddress()));
}
```

- 真正场景里兜底应该查**内部缓存**；这里用硬编码值**模拟缓存命中**
- `productId == 13` 时抛 `NotFoundException`，**模拟缓存未命中**

**④ 加配置**（config 仓库的 `product-composite.yml`）：

```yaml
resilience4j.timelimiter:
  instances:
    product:
      timeoutDuration: 2s
management.health.circuitbreakers.enabled: true
resilience4j.circuitbreaker:
  instances:
    product:
      allowHealthIndicatorToFail: false
      registerHealthIndicator: true
      slidingWindowType: COUNT_BASED
      slidingWindowSize: 5
      failureRateThreshold: 50
      waitDurationInOpenState: 10000
      permittedNumberOfCallsInHalfOpenState: 3
      automaticTransitionFromOpenToHalfOpenEnabled: true
      ignoreExceptions:
        - se.magnus.api.exceptions.InvalidInputException
        - se.magnus.api.exceptions.NotFoundException
```

##### 13.3.3 Adding a retry mechanism（p790）

依赖已在上一步加好，只需**注解 + 配置**：

```java
  @Retry(name = "product")
  @TimeLimiter(name = "product")
  @CircuitBreaker(name = "product", fallbackMethod = "getProductFallbackValue")
  public Mono<Product> getProduct(int productId, int delay, int faultPercent) {
```

```yaml
resilience4j.retry:
  instances:
    product:
      maxAttempts: 3
      waitDuration: 1000
      retryExceptions:
      - org.springframework.web.reactive.function.client.WebClientResponseException$InternalServerError
```

##### 13.3.4 Adding automated tests（p791）

`test-em-all.bash` 新增独立函数 `testCircuitBreaker()` 并在脚本中调用：

```bash
function testCircuitBreaker() {
    echo "Start Circuit Breaker tests!"
    ...
}
...
testCircuitBreaker
...
echo "End, all tests OK:" `date`
```

> [!tip] 怎么访问未对外暴露的 actuator？
> product-composite 的 actuator **不经 edge server 暴露**，因此用 `docker-compose exec` **在容器内**跑 curl；基础镜像 `adoptopenjdk` **自带 curl**：

```bash
docker-compose exec -T product-composite curl -s http://product-composite:8080/actuator/health
```

`-T` 用于**禁用终端分配**，这样脚本才能在**无终端环境**（如 CI/CD 流水线）中运行。

取断路器当前状态（返回 `CLOSED` / `OPEN` / `HALF_OPEN`）：

```bash
docker-compose exec -T product-composite curl -s http://product-composite:8080/actuator/health \
  | jq -r .components.circuitBreakers.details.product.details.state
```

测试脚本的完整流程：

| 步骤 | 代码/期望 |
|---|---|
| 1 前置校验 | `assertEqual "CLOSED" "$(...state)"` |
| 2 强制开路 | 连跑 3 次 `?delay=3`，每次期望 **500**，且 message 前 57 字符为 `"Did not observe any item or terminal signal within 2000ms"` |
| 3 校验已开路 | `assertEqual "OPEN" "$(...state)"` |
| 4 验证 fail-fast + 兜底 | 带 `?delay=3` 与**不带**参数各调一次 → 都返回 **200** 且 `name` 为 `Fallback product$PROD_ID_REVS_RECS`（**立即返回**，不用等 2 秒超时） |
| 5 验证兜底中的 not found | 请求 product ID **13** → **404**，message 为 `Product Id: 13 not found in fallback cache!` |
| 6 等待半开 | `sleep 10` → `assertEqual "HALF_OPEN" "$(...state)"` |
| 7 闭合 | 连跑 3 次正常请求，期望 **200** 且 `name` 为 `product name C` → `assertEqual "CLOSED" "$(...state)"` |
| 8 校验状态迁移序列 | 用 `/actuator/circuitbreakerevents/product/STATE_TRANSITION` 取**最后三个**事件，依次应为 `CLOSED_TO_OPEN`、`OPEN_TO_HALF_OPEN`、`HALF_OPEN_TO_CLOSED` |

```bash
# 强制开路的循环（第 2 步）
for ((n=0; n<3; n++)); do
    assertCurl 500 "curl -k https://$HOST:$PORT/product-composite/$PROD_ID_REVS_RECS?delay=3 $AUTH -s"
    message=$(echo $RESPONSE | jq -r .message)
    assertEqual "Did not observe any item or terminal signal within 2000ms" "${message:0:57}"
done
```

```bash
# 状态迁移校验（第 8 步）
assertEqual "CLOSED_TO_OPEN"      "$(.../actuator/circuitbreakerevents/product/STATE_TRANSITION | jq -r .circuitBreakerEvents[-3].stateTransition)"
assertEqual "OPEN_TO_HALF_OPEN"   "$(... | jq -r .circuitBreakerEvents[-2].stateTransition)"
assertEqual "HALF_OPEN_TO_CLOSED" "$(... | jq -r .circuitBreakerEvents[-1].stateTransition)"
```

> [!info] 配置速记（原文 p792/p794 边栏）
> - product 服务超时 **2 秒**，`delay=3` 必然触发超时
> - 断路器 Closed 时评估**最近 5 次**调用；脚本前面的测试**已经产生若干成功调用**
> - 失败率阈值 **50%** → **3 次** 3 秒延迟的调用足以开路
> - Half-Open 时评估**前 3 次**调用 → 需要 **>50% 成功**才闭合
> - jq 中 `[-1]` 是最后一个事件，`[-2]` 倒数第二，`[-3]` 倒数第三
> - 变量：`$PROD_ID_REVS_RECS` = product ID **1**；`$PROD_ID_NOT_FOUND` = product ID **13**

#### 13.4 Trying out the circuit breaker and retry mechanism（p795）

##### 13.4.1 Building and running the automated tests（p796）

```bash
cd $BOOK_HOME/Chapter13
./gradlew build && docker-compose build
./test-em-all.bash start
```

> 脚本打印 `Start Circuit Breaker tests!` 时，即表示前述测试开始执行。

##### 13.4.2 Verifying that the circuit is closed under normal operations（p796）

先取 access token（用第 11 章的 client credentials 流程）：

```bash
unset ACCESS_TOKEN
ACCESS_TOKEN=$(curl -k https://writer:secret@localhost:8443/oauth2/token \
  -d grant_type=client_credentials -s | jq -r .access_token)
echo $ACCESS_TOKEN
```

> [!note] token 有效期 1 小时
> 若过一阵开始收到 **401 Unauthorized**，就该换新 token 了。

正常请求（只打印 HTTP 状态码）：

```bash
curl -H "Authorization: Bearer $ACCESS_TOKEN" -k https://localhost:8443/product-composite/1 \
  -w "%{http_code}\n" -o /dev/null -s
```

- `-w "%{http_code}\n"` 打印返回状态码；`-o /dev/null` 丢弃响应体

```bash
docker-compose exec product-composite curl -s http://product-composite:8080/actuator/health \
  | jq -r .components.circuitBreakers.details.product.details.state
```

期望 **CLOSED**。

##### 13.4.3 Forcing the circuit breaker to open when things go wrong（p797）

```bash
curl -H "Authorization: Bearer $ACCESS_TOKEN" -k https://localhost:8443/product-composite/1?delay=3 -s | jq .
```

连跑 **3 次**（每次让 product 延迟 3 秒 → 必然超时），即可**跳开**断路器。

> [!info] 建议复习原书图表：第 797-798 页 - 图 13.3 / 13.4
> 13.3 是超时后的响应（500 + "Did not observe any item or terminal signal within 2000ms"）；13.4 是**断路器已开路**时的响应——**立即返回**兜底结果而非等 2 秒超时。

第四次请求（**在 10 秒等待期内**）会看到 **fail-fast + 兜底方法**：立即拿到响应，且 `name` 字段为 **`Fallback product1`**。

等 **10 秒**后转 Half-Open，用 health API 校验，期望 **HALF_OPEN**。

##### 13.4.4 Closing the circuit breaker again（p798）

```bash
curl -H "Authorization: Bearer $ACCESS_TOKEN" -k https://localhost:8443/product-composite/1 \
  -w "%{http_code}\n" -o /dev/null -s
```

连发 **3 次**正常请求（都应 200），断路器回到 **CLOSED**。

> [!tip] 想反复观察 fail-fast？
> 10 秒的 Open 等待期要求手速较快。进入 Half-Open 后，可以**再发 3 个会超时的请求**把断路器打回 Open，然后**迅速**发第 4 个请求，就能看到兜底的 fail-fast 响应。（也可把等待期调到 1-2 分钟，但等得无聊。）

列出最后三次状态迁移：

```bash
docker-compose exec product-composite curl -s \
  http://product-composite:8080/actuator/circuitbreakerevents/product/STATE_TRANSITION \
  | jq -r '.circuitBreakerEvents[-3].stateTransition, .circuitBreakerEvents[-2].stateTransition, .circuitBreakerEvents[-1].stateTransition'
```

> [!info] 建议复习原书图表：第 799 页 - 图 13.5
> 完整跑了一圈状态图：`CLOSED_TO_OPEN`（超时错误开始出现）→ `OPEN_TO_HALF_OPEN`（试探故障是否消失）→ `HALF_OPEN_TO_CLOSED`（故障消失，恢复常态）。

##### 13.4.5 Trying out retries caused by random errors（p800）

用 `faultPercent=25` 模拟 product 服务或与它的通信出现**临时随机问题**（平均每 4 次失败 1 次），期待**重试机制自动补救**。

观察重试是否发生最直观的办法是**量响应时间**：

| 情况 | 预期耗时 |
|---|---|
| 正常（无重试） | 约 **100 ms** |
| 重试 1 次 | **略大于 1 秒**（`waitDuration`=1000ms，每重试一次 +1 秒） |
| 极不走运连错 2 次 | **2 秒** |

```bash
time curl -H "Authorization: Bearer $ACCESS_TOKEN" -k \
  https://localhost:8443/product-composite/1?faultPercent=25 -w "%{http_code}\n" -o /dev/null -s
```

`time` 输出的 `real 0m0.078s` 表示 78 ms。

看到约 1 秒的响应后，查看最后两个重试事件：

```bash
docker-compose exec product-composite curl -s http://product-composite:8080/actuator/retryevents \
  | jq '.retryEvents[-2], .retryEvents[-1]'
```

应能看到**一次失败**与**紧随其后的成功**，两者 `creationTime` 相差 **1 秒**；`numberOfAttempts` 为 **1**。

> [!info] 建议复习原书图表：第 800-801 页 - 图 13.6 / 13.7 / 13.8
> 13.6 无重试的耗时（~100ms）；13.7 重试一次的耗时（>1s）；13.8 重试事件记录（失败 + 成功，时间戳相差 1 秒）。HTTP 仍是 **200**——说明重试后成功了。

> [!warning] 调用持续失败会怎样？
> 若一直失败，**断路器会介入并开路**，之后的调用走 fail-fast + 兜底方法。

收尾：`docker-compose down`

#### 13.5 Summary（p802）

- **断路器**：开路时用 **fail-fast + fallback** 防止微服务被拖成无响应；半开时放行请求探测故障是否消失，恢复则闭合 → **自愈**
- **超时限制器**：限定断路器**最长等待时间**，帮助其处理无响应服务
- **重试**：应对偶发随机失败；**只能用于幂等服务**
- 三者都遵循 Spring Boot 惯例：**依赖 + 注解 + 配置**
- 可观测性：断路器提供 **health / events / metrics**；重试提供 **events / metrics**（**无 health**）；本章用了 health 与 events 端点，**metrics 要等第 20 章 Prometheus**

> [!question] 引出下一章
> Spring Cloud 的最后一块：用 **Spring Cloud Sleuth + Zipkin** 做**分布式追踪**，追踪调用链。

#### 13.6 Questions（p803）

1. **断路器有哪些状态，分别怎么用？**
   → **Closed**（正常放行，按滑动窗口统计失败率）、**Open**（不再放行，fail-fast + fallback）、**Half-Open**（等待期后放行有限次调用做探测，成功则 Closed，失败则回 Open）
2. **断路器如何处理超时错误？**
   → 断路器**只由异常触发**，超时本身不触发；因此配 **TimeLimiter**（`timeoutDuration: 2s`）让超时**抛异常**，从而触发断路器
3. **断路器 fail-fast 时如何应用兜底逻辑？**
   → `@CircuitBreaker(fallbackMethod = "...")`；兜底方法签名 = 原签名 + **末尾一个异常参数**（此处为 `CallNotPermittedException`）；可查缓存/返回默认值，或抛业务异常（示例中对 productId 13 抛 `NotFoundException` → 404）
4. **重试与断路器会如何互相干扰？**
   → 重试会**放大调用次数**，可能**提前把断路器打开路**（例如重试 3 次全失败 → 一次用户请求贡献 3 次故障样本，很快超过 50% 阈值）；配置时必须协调 `maxAttempts` 与 `slidingWindowSize` / `failureRateThreshold`
5. **举一个不能加重试的服务例子**
   → **创建订单 / 创建资源**这类**非幂等**服务：若首次响应在网络中丢失，重试会导致**重复创建**（例：意外创建两个订单）

### 第 14 章 Understanding Distributed Tracing（p805）

> [!abstract] 本章主线
> Spring Cloud 部分的最后一章：用 **Spring Cloud Sleuth** 采集追踪信息、**Zipkin** 存储与可视化，从而看清一组协作微服务是如何共同完成一个外部请求的。
> 为了减少运行时耦合，追踪信息**不直接同步 HTTP 发给 Zipkin**，而是经 **RabbitMQ / Kafka** 异步传递。

本章主题（p805）：

| # | 主题 |
|---|---|
| 1 | Spring Cloud Sleuth + Zipkin 实现**分布式追踪** |
| 2 | 如何在源码中加入分布式追踪 |
| 3 | 如何执行分布式追踪，可视化**成功**与**失败**请求；同步与异步处理都能可视化 |
| 4 | 如何用 RabbitMQ 或 Kafka 把 trace 事件送给 Zipkin |

#### 14.1 Technical requirements（p806）

- 工具安装见第 21 章（macOS）/ 第 22 章（Windows）
- 源码目录：`$BOOK_HOME/Chapter14`
- 想看「加分布式追踪改了什么」，diff 比对 `$BOOK_HOME/Chapter13` 与 `$BOOK_HOME/Chapter14`

#### 14.2 Introducing distributed tracing with Spring Cloud Sleuth and Zipkin（p806）

回顾第 8 章术语：

| 术语 | 含义 |
|---|---|
| **trace / trace tree** | 一个完整工作流的追踪信息 |
| **span** | trace 树的子部分，即**基本工作单元**；span 可含子 span，构成 trace 树 |

> [!info] 建议复习原书图表：第 806 页 - 图 14.1
> Zipkin UI 把一个 trace 及其 span 以树状/瀑布图形式可视化——一眼看清每个 span 属于哪个服务、耗时多久。

**两种上报方式**（p807）：

| 方式 | 说明 |
|---|---|
| HTTP **同步** | 直接发给 Zipkin |
| 经消息代理（RabbitMQ / Kafka）**异步** | **推荐**——避免微服务对 Zipkin 服务器产生**运行时依赖** |

> [!info] 建议复习原书图表：第 807 页 - 图 14.2
> 微服务 →（RabbitMQ/Kafka）→ Zipkin server：trace 信息经消息代理异步传递，微服务与 Zipkin 之间无直接运行时依赖。

Zipkin 的存储选项：

| 存储 | 备注 |
|---|---|
| **内存**（本章采用） | 仅适合开发/测试 |
| Apache Cassandra / Elasticsearch / MySQL | **生产环境应当用数据库**（Zipkin 原生支持） |
| 更多扩展 | https://zipkin.io/pages/extensions_choices.html |

#### 14.3 Adding distributed tracing to the source code（p807）

五步：

1. build 文件加 **Spring Cloud Sleuth** 与「发送到 Zipkin」的依赖
2. 给**此前没用过** RabbitMQ/Kafka 的项目（`authorization-server`、`eureka-server`、`gateway`）补上对应依赖
3. 配置微服务用 RabbitMQ 或 Kafka 向 Zipkin 发送 trace 信息
4. 把 Zipkin server 加进 Docker Compose 文件
5. 在 `docker-compose-kafka.yml` 中给上述三个 Spring Cloud 项目加 **`kafka` Spring profile**

> Zipkin server 直接用 Zipkin 项目发布的镜像 `openzipkin/zipkin`（https://hub.docker.com/r/openzipkin/zipkin）

##### 14.3.1 Adding dependencies to build files（p808）

```groovy
implementation 'org.springframework.cloud:spring-cloud-starter-sleuth'
implementation 'org.springframework.cloud:spring-cloud-sleuth-zipkin'
```

`authorization-server`、`eureka-server`、`gateway` 这三个**首次使用**消息代理的项目另需：

```groovy
implementation 'org.springframework.cloud:spring-cloud-starter-stream-rabbit'
implementation 'org.springframework.cloud:spring-cloud-starter-stream-kafka'
```

##### 14.3.2 Adding configuration for Spring Cloud Sleuth and Zipkin（p808）

配置写在**公共配置文件** `config-repo/application.yml`：

```yaml
# default profile：用 RabbitMQ 发送 trace 信息
spring.zipkin.sender.type: rabbit
spring.sleuth.sampler.probability: 1.0
---
spring.config.activate.on-profile: kafka
spring.zipkin.sender.type: kafka
```

| 参数 | 作用 |
|---|---|
| `spring.zipkin.sender.type` | 控制 trace 信息的**上报通道**：`rabbit` 或 `kafka` |
| `spring.sleuth.sampler.probability: 1.0` | Sleuth **默认只采样 10%** 的 trace；设 `1.0` 表示**全部**发送（开发/测试用） |

Gateway 还需要在 `config-repo/gateway.yml` 加一条，让 Sleuth **正确追踪 trace ID**：

```yaml
spring.sleuth.reactor.instrumentation-type: decorate-on-last
```

详见 https://docs.spring.io/spring-cloud-sleuth/docs/3.0.1/reference/html/integrations.html#sleuth-reactor-integration

##### 14.3.3 Adding Zipkin to the Docker Compose files（p809）

**使用 RabbitMQ 的两个 compose 文件**（`docker-compose.yml`、`docker-compose-partitions.yml`）：

```yaml
  zipkin:
    image: openzipkin/zipkin:2.23.2
    mem_limit: 1024m
    environment:
      - RABBIT_ADDRESSES=rabbitmq
      - STORAGE_TYPE=mem
    ports:
      - 9411:9411
    depends_on:
      rabbitmq:
        condition: service_healthy
```

**使用 Kafka 的** `docker-compose-kafka.yml`：

```yaml
  zipkin:
    image: openzipkin/zipkin:2.23.2
    mem_limit: 1024m
    environment:
      - STORAGE_TYPE=mem
      - KAFKA_BOOTSTRAP_SERVERS=kafka:9092
    ports:
      - 9411:9411
    depends_on:
      - kafka
```

| 项 | 说明 |
|---|---|
| 镜像版本 | `openzipkin/zipkin:2.23.2` |
| `RABBIT_ADDRESSES=rabbitmq` | 用 RabbitMQ 收 trace，连主机名 `rabbitmq` |
| `KAFKA_BOOTSTRAP_SERVERS=kafka:9092` | 用 Kafka 收 trace，连 `kafka:9092` |
| `STORAGE_TYPE=mem` | 全部 trace **存内存** |
| `mem_limit: 1024m` | Zipkin 内存上限提到 **1024 MB**（其他容器是 512 MB）——因为全内存存储会**随时间吃掉更多内存** |
| 端口 `9411` | 浏览器访问 Zipkin Web UI |
| `depends_on` | 等 RabbitMQ **healthy** / 等 Kafka **启动**后再起 Zipkin |

同时，在 `docker-compose-kafka.yml` 中给 eureka、gateway、auth-server 加上 kafka profile：

```yaml
    environment:
      - SPRING_PROFILES_ACTIVE=docker,kafka
```

> [!warning] 内存存储仅用于开发测试
> 生产环境应把 Zipkin 配置为使用 **Cassandra / Elasticsearch / MySQL** 等数据库存储。

#### 14.4 Trying out distributed tracing（p811）

六步：① 以 RabbitMQ 为队列管理器构建并验证 → ② 发**成功**请求看 trace → ③ 发**失败**请求看错误信息 → ④ 发触发**异步处理**的请求 → ⑤ 在 RabbitMQ 中监控 trace 信息 → ⑥ 换成 **Kafka** 重做一遍。

##### 14.4.1 Starting up the system landscape with RabbitMQ as the queue manager（p812）

```bash
cd $BOOK_HOME/Chapter14
./gradlew build && docker-compose build
./test-em-all.bash start
```

取 access token（与第 13 章相同）：

```bash
unset ACCESS_TOKEN
ACCESS_TOKEN=$(curl -k https://writer:secret@localhost:8443/oauth2/token \
  -d grant_type=client_credentials -s | jq -r .access_token)
echo $ACCESS_TOKEN
```

> [!note] token 有效期 1 小时
> 开始收到 401 Unauthorized 就该换新 token。

##### 14.4.2 Sending a successful API request（p812）

```bash
curl -H "Authorization: Bearer $ACCESS_TOKEN" -k https://localhost:8443/product-composite/1 \
  -w "%{http_code}\n" -o /dev/null -s
```

期望 **200**。然后在 Zipkin UI 里查看：

1. 浏览器打开 `http://localhost:9411/zipkin/`
2. 查找经过 gateway 服务的 trace：
   a. 点大加号（红底白 +）→ 选 **serviceName** → **gateway**
   b. 点 **RUN QUERY**
   c. 点 **Start Time** 表头，让结果按**最新优先**排序（表头左侧出现向下箭头）

> [!info] 建议复习原书图表：第 813-814 页 - 图 14.3 / 14.4
> 14.3 是按 serviceName=gateway 查询到的 trace 列表；14.4 是单条 trace 的详情。

从详情视图可以读出（p814）：

| 观察点 | 内容 |
|---|---|
| a | 请求由 **gateway** 接收 |
| b | gateway 把处理**委托**给 **product-composite** |
| c | product-composite **并行**发出三个请求给核心服务：**product / recommendation / review** |
| d | 三个响应都收到后，product-composite 组装 composite 响应，经 gateway 返回调用方 |
| e | 右侧详情里能看到实际请求的 HTTP 路径：`/product-composite/1` |

##### 14.4.3 Sending an unsuccessful API request（p814）

```bash
curl -H "Authorization: Bearer $ACCESS_TOKEN" -k https://localhost:8443/product-composite/12345 \
  -w "%{http_code}\n" -o /dev/null -s
```

期望 **404 Not Found**。回到 Zipkin 搜索页再点 RUN QUERY（点 Start Time 表头按最新排序）：

- 列表**顶部**就是失败请求，其**耗时条是红色**，表示发生错误
- 点 **SHOW** 看详情：能看到出错的请求路径 `/product-composite/12345` 与错误码 **404**

> [!tip] 红色编码的价值（p816）
> 红色标出的是**导致错误的那个请求**——此处是对 **product** 服务的请求。这在**分析根因**时极有价值。

> [!info] 建议复习原书图表：第 815 页 - 图 14.5 / 14.6
> 14.5 列表中失败请求置顶且红色；14.6 详情中可见路径与 404，并红色定位到 product 服务。

##### 14.4.4 Sending an API request that triggers asynchronous processing（p816）

第三种值得看的请求：**部分处理是异步完成的**。以 **delete** 为例：product-composite 通过消息代理向三个核心服务各发一个 delete 事件，各核心服务**各自异步**消费处理。

> [!tip] 为什么还能看到连贯视图？
> 多亏 **Spring Cloud Sleuth** 会把 trace 信息**加进发送到消息代理的事件里**，于是 delete 请求的完整处理过程在 Zipkin 中仍是**一条连贯的 trace**。

```bash
curl -X DELETE -H "Authorization: Bearer $ACCESS_TOKEN" -k https://localhost:8443/product-composite/12345 \
  -w "%{http_code}\n" -o /dev/null -s
```

> [!note] 删除是幂等的
> 即使 product 不存在也会返回 **200**。

列表顶部的 delete 请求注意：**根服务名 `gateway` 带有 HTTP 方法后缀 `delete`**。详情中可见（p817-818）：

1. 请求由 gateway 接收
2. gateway 委托给 product-composite
3. product-composite 向消息代理（此处 RabbitMQ）**发布 3 个事件**
4. product-composite 随即完成，经 gateway 返回 **200** 给调用方
5. 核心服务（product / recommendation / review）**随后**收到 delete 事件，**彼此独立地异步**处理

点**第一个 product span** 可确认消息代理的参与（p818-819）：
- 该 span 名字很没帮助，叫 **`unknown`**
- 但右侧 **Tags** 区有更有价值的信息：product 服务是被投递到其**输入 channel `products`** 的消息触发的；`Broker Address` 字段可见消息 broker 名 **`broker`**

> [!info] 建议复习原书图表：第 817-818 页 - 图 14.7 / 14.8 / 14.9
> 14.7 delete 请求列表（根服务名 `gateway delete`）；14.8 delete 的完整 trace（含三个事件发布 + 三个异步消费）；14.9 选中 product span 后 Tags 里的 channel 与 broker 信息。

##### 14.4.5 Monitoring trace information passed to Zipkin in RabbitMQ（p819）

用 **RabbitMQ management Web UI** 监控：trace 消息经名为 **`zipkin`** 的队列发送。

```text
http://localhost:15672/#/queues/%2F/zipkin
```

必要时用 `guest` / `guest` 登录。

- 在 **Message rates** 图中可看到 trace 消息正被送往 Zipkin（示例为平均 **1 条/秒**）
- 收尾：`docker-compose down`

> [!tip] 再熟悉一下 Zipkin UI 的查询能力（p819 边栏）
> - 点加号选 **tagQuery**：例如设 `tagQuery=error` 与 `http.status_code=404`，专查 **404** 失败请求
> - 点 RUN QUERY 右侧**齿轮图标**可设置 **lookback 时间范围**与**最大命中数**

> [!info] 建议复习原书图表：第 819 页 - 图 14.10
> RabbitMQ 管理界面中 zipkin 队列的消息速率图。

##### 14.4.6 Using Kafka as a message broker（p820）

```bash
export COMPOSE_FILE=docker-compose-kafka.yml
./test-em-all.bash start
```

重复前面用 RabbitMQ 时的命令，验证在 Zipkin UI 中能看到**同样的 trace 信息**。

> Kafka **没有**像 RabbitMQ 那样的管理 Web UI，因此要用几条 Kafka 命令来确认 trace 事件确实经 Kafka 送达 Zipkin（Kafka 命令用法回顾见第 7 章 "Using Kafka with two partitions per topic"）：

```bash
# 1. 列出 Kafka 中的 topic，应能看到名为 zipkin 的 topic
docker-compose exec kafka /opt/kafka/bin/kafka-topics.sh --zookeeper zookeeper --list

# 2. 读取发送到 zipkin topic 的 trace 事件
docker-compose exec kafka /opt/kafka/bin/kafka-console-consumer.sh \
  --bootstrap-server localhost:9092 --topic zipkin --from-beginning --timeout-ms 1000
```

> [!note] trace 事件的具体内容不重要
> Zipkin server 会自己整理并在 UI 中呈现；此处要确认的只是「trace 事件**确实经 Kafka 送达了** Zipkin」。

收尾：

```bash
docker-compose down
unset COMPOSE_FILE
```

> [!info] 建议复习原书图表：第 821 页 - 图 14.11 / 14.12
> 14.11 Kafka topic 列表中的 `zipkin`；14.12 zipkin topic 中大量的 trace 事件。

#### 14.5 Summary（p822）

- 用 **Spring Cloud Sleuth 采集 + Zipkin 存储与可视化**实现**分布式追踪**
- 为**解耦运行时组件**，配置微服务经 **RabbitMQ / Kafka 异步**上报 trace
- 接入成本极低：**加两个依赖 + 几个配置参数**
- Zipkin UI 能很容易定位复杂工作流中**哪一部分**导致了异常长的响应时间或错误；**同步与异步**工作流都能可视化

> [!question] 引出下一部分
> 下一章进入 **Part III：容器编排器 [[Kubernetes]]**——学习用它部署与管理微服务，并改善**可伸缩性、高可用性与弹性**等运行时特性。

#### 14.6 Questions（p822）

1. **用什么配置参数控制 trace 信息如何发往 Zipkin？**
   → `spring.zipkin.sender.type`（取值 `rabbit` 或 `kafka`）
2. **`spring.sleuth.sampler.probability` 的作用？**
   → 采样率。Sleuth **默认只发送 10%** 的 trace；设为 `1.0` 表示**全部**发送（开发/调试用；生产应按量设小以免压垮 Zipkin）
3. **跑完 `test-em-all.bash` 后，如何找出耗时最长的请求？**
   → 在 Zipkin UI 中查询后，点 **Start Time / Duration** 相关表头**按耗时排序**（或设置 lookback 范围后用齿轮图标调整最大命中数），取耗时最长的那条 trace
4. **如何找到被第 13 章引入的超时（time limiter）打断的请求？**
   → 用 **tagQuery** 查询错误相关标签（如 `tagQuery=error`）；那些 timeout 的 span 会被标记为错误，从而在列表中筛出
5. **第 13 章的断路器处于 Open 状态时，API 请求的 trace 长什么样？**
   → trace 会**很短**：product-composite 的 span 立即走 **fail-fast + fallback** 返回，**没有**对 product 服务的（超时）调用 span——这也正是 fail-fast 想要的效果
6. **如何定位因调用方未获授权而失败的 API？**
   → 用 tagQuery 查询状态码标签，例如 `http.status_code=401`（未认证，无 token）与 `http.status_code=403`（已认证但 scope 不足），结合第 11 章的 `SCOPE_product:read/write` 校验一起看

## Part III　Developing Lightweight Microservices Using Kubernetes（p825）

> [!abstract] 第三部分主线
> 理解 [[Kubernetes]] 作为容器化工作负载运行时平台的重要性：在本地开发环境搭建 Kubernetes、把微服务部署上去，最后用 Kubernetes 的关键特性**替代**相应的 Spring Cloud 特性，得到一个**更轻量**（更易维护与管理）的微服务系统景观。

本部分章节：

| 章 | 标题 | 主题 |
|---|---|---|
| 15 | Introduction to Kubernetes | K8s 概念、API 对象、运行时组件、本地集群 |
| 16 | Deploying Our Microservices to Kubernetes | 用 **Helm** 打包部署；去掉 **Eureka**；优雅停机与探针 |
| 17 | Implementing Kubernetes Features to Simplify the System Landscape | 用 K8s 特性简化系统景观 |
| 18 | Using a Service Mesh to Improve Observability and Management | **Istio** service mesh |
| 19 | Centralized Logging with the EFK Stack | **EFK** 集中日志 |
| 20 | Monitoring Microservices | **Prometheus + Grafana** 监控 |

### 第 15 章 Introduction to Kubernetes（p827）

> [!abstract] 本章主线
> 作为容器编排器，Kubernetes 让「**一群跑容器的服务器**」在操作员眼里变成「**一台跑容器的大逻辑服务器**」。核心范式是**声明期望状态**：我们用 K8s API 创建对象声明 desired state，K8s 持续比对 desired vs current，一旦发现差异就采取行动把当前状态拉回期望状态。

本章主题（p827）：

| # | 主题 |
|---|---|
| 1 | Kubernetes 概念 |
| 2 | Kubernetes API 对象 |
| 3 | Kubernetes 运行时组件 |
| 4 | 创建本地 Kubernetes 集群 |
| 5 | 试跑一个示例部署，熟悉 `kubectl` |
| 6 | 管理本地 Kubernetes 集群 |

#### 15.1 Technical requirements（p827）

- 工具安装见第 21 章（macOS）/ 第 22 章（Windows）
- 源码目录：`$BOOK_HOME/Chapter15`
- 本章示例部署的源码：`$BOOK_HOME/Chapter15/kubernetes/first-attempts`

#### 15.2 Introducing Kubernetes concepts（p828）

**核心能力清单**：

| 能力 | 说明 |
|---|---|
| 部署与运行容器 | 主要目的之一 |
| **零停机滚动升级** | 支持 green/blue、canary 部署 |
| 调度 | 把 **Pod**（含一个或多个同置容器）调度到集群中可用节点 |
| **liveness probe** | K8s 假定容器实现存活探针；探针报不健康则**重启容器** |
| 扩缩容 | 手动或由 **horizontal autoscaler** 自动扩缩 |
| 资源配额 | 为容器声明所需 **memory/CPU**；可在 **Pod 级**或 **namespace 级**限制消耗上限（多团队共享集群时尤其重要） |
| **服务发现** | **Service** 对象提供服务发现，并在可用 Pod 间**负载均衡** |
| 对外暴露 | Service 可暴露到集群外；但多数情况下用 **Ingress** 更合适 |
| **readiness probe** | 帮助 K8s 判断容器是否已**准备好接收请求** |

**网络与安全**：

- 集群内部是一个**大的扁平 IP 网络**：每个 Pod 有自己的 IP，且**无论运行在哪个节点**都能互达
- 为支持多种网络厂商，K8s 允许使用符合 **CNI**（Container Network Interface，https://github.com/containernetworking/cni）规范的网络插件
- **Pod 默认不隔离**，接受所有入站请求；支持 network policy 的 CNI 插件可**收紧访问**（例如只允许同 namespace 的 Pod 流量）
- 为让多团队安全共用同一集群，可启用 **RBAC**（https://kubernetes.io/docs/reference/access-authn-authz/rbac/）：管理员可在**集群级别**授权，团队成员的访问权限可被限制在**自己团队拥有的 namespace** 内的资源

> 综上，这些概念共同提供了一个**可伸缩、安全、高可用且有弹性**的容器运行平台。

#### 15.3 Introducing Kubernetes API objects（p829）

常用 kind（v1.20 完整清单见 https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/）：

| kind | 说明 |
|---|---|
| **Node** | 代表集群中的一台服务器（虚拟或物理） |
| **Pod** | **最小可部署单元**，由一个或多个**同置**容器组成；容器**共享同一 IP 与端口范围** → 同 Pod 内容器可通过 **localhost** 互通，但要注意**端口冲突**。通常一个 Pod 只有一个容器；第 18 章会在 Pod 里加第二个容器作为 **sidecar**，让主容器接入 service mesh |
| **Deployment** | 用于**部署与升级** Pod；把创建与监控 Pod 的职责**交给 ReplicaSet**。首次创建时它的工作基本就是创建 ReplicaSet；**滚动升级**时它的角色更复杂 |
| **ReplicaSet** | 确保**始终有指定数量的 Pod 在运行**；Pod 被删则**补一个新的** |
| **Service** | **稳定的网络端点**，可连到一个或多个 Pod；在集群内网被分配 **IP + DNS 名**，且该 IP **在 Service 生命周期内不变**；请求以**轮询**负载均衡转发到可用 Pod。默认只用 **cluster IP** 在集群内暴露；也可对外暴露——用每个节点上的专用端口（node port），或**更好**地通过**感知 Kubernetes 的外部负载均衡器**（可自动为 Service 供应公网 IP/DNS，云厂商的 K8s 服务一般都支持） |
| **Ingress** | 管理对集群内 Service 的**外部访问**，通常基于 HTTP/HTTPS；可按 **URL 路径**或 **HTTP 头（如 hostname）**路由。相比逐个暴露 Service，**在 Service 前设一个 Ingress 通常更方便**；实际的通信处理由集群中运行的 **Ingress controller** 承担 |
| **Namespace** | 用于分组并在某些层面上**隔离**资源；资源名在**其 namespace 内**必须唯一，**跨 namespace 不必**唯一 |
| **ConfigMap** | 存容器用的配置；可作为**环境变量或文件**挂载进运行中的容器 |
| **Secret** | 存敏感数据（如凭证）；使用方式同 ConfigMap。**注意**：任何对 API server 有完全读权限的人都能读到已创建的 secret 值，**并不像名字暗示的那么安全** |
| **DaemonSet** | 确保集群中**一组节点的每个节点**上都跑一个 Pod；第 19 章的日志收集器 **Fluentd** 就以 DaemonSet 形式跑在每个 worker node 上 |

> [!info] 建议复习原书图表：第 831 页 - 图 15.1
> 两个 Deployment（A、B）部署在含 Node 1 / Node 2 的集群上；Deployment A 有 Pod A1/A2，Deployment B 有 Pod B1；A1 调度到 Node 1，A2 与 B1 调度到 Node 2；每个 Deployment 对应一个 Service（Service A/B，在所有节点可用）；一个 **Ingress** 负责把入站请求路由到这两个 Service；客户端通常经 **External Load Balancer** 发请求进集群。

> [!warning] 这些对象本身不是运行中的组件
> 它们只是**各类期望状态的定义**。把期望状态映射为集群当前状态，靠的是下一节的**运行时组件**。

#### 15.4 Introducing Kubernetes runtime components（p832）

集群含两类节点：**master 节点**（管理集群）与 **worker 节点**（跑实际工作负载）。

**控制平面（运行在 master 节点）**：

| 组件 | 作用 |
|---|---|
| **api-server** | 控制平面的入口，暴露 RESTful API（如 `kubectl` 使用的就是它） |
| **etcd** | 高可用分布式 key/value 存储，作为**所有集群数据的数据库** |
| **controller manager** | 含多个 controller，持续比对 etcd 中对象的 desired vs current；一旦任一侧变化，负责该类状态的 controller 就采取行动。例如 **replication controller** 负责 Pod（新增/删除时确保补起），**node controller** 在节点不可用时把其上的 Pod **重新调度**到其他节点 |
| **scheduler** | 负责把新建 Pod 分配到**有可用容量**（内存/CPU）的节点。可用 **affinity 规则**控制分配（如把大量磁盘 I/O 的 Pod 分到带 SSD 的节点组）；也可用 **anti-affinity 规则**把 Pod **分开**（如避免同一 Deployment 的 Pod 落到同一 worker node） |

**数据平面（运行在所有节点）**：

| 组件 | 作用 |
|---|---|
| **kubelet** | 节点代理，**直接作为操作系统进程**运行（不是容器）；确保调度到本节点的 Pod 的容器处于运行且健康状态；充当 **api-server 与本节点容器运行时之间的管道** |
| **kube-proxy** | 网络代理，实现 **Service** 概念，能把请求转发给合适的 Pod（多个可用 Pod 时通常**轮询**）；以 **DaemonSet** 部署 |
| **Container runtime** | 节点上真正运行容器的软件。历史上用 Docker，如今任何实现了 **CRI**（Container Runtime Interface）的实现都可以，如 **cri-o**（https://cri-o.io）、**containerd**（https://containerd.io） |
| **Kubernetes DNS** | 集群内网 DNS 服务器；Service 与 Pod 都会被分配 DNS 名，Pod 被配置为使用此 DNS 解析内部域名；以 **Deployment + Service** 部署 |

> [!info] 建议复习原书图表：第 833 页 - 图 15.2
> Kubernetes 运行时组件总览（控制平面四件套 + 数据平面四件套）。

> [!tip] containerd 冷知识
> containerd **其实就是 Docker 的容器引擎**，2017 年从 Docker 中分离出来，如今是 **CNCF 毕业项目**。

**一次「声明 → 落地」的完整时序**（p834）：

1. 操作员用 `kubectl` 提交新的期望状态（manifest 声明新的 Deployment、Service、Ingress）。Ingress 定义到 Service 的路由，Service 定义为**选择由 Deployment 配置的那些 Pod**
2. `kubectl` 与 **api-server** 通信，把新期望状态作为对象**存入 etcd**
3. 各 controller 对新对象的创建作出反应：
   - **Deployment**：① 向 api-server 注册新的 **ReplicaSet 与 Pod 对象**；② **scheduler** 看到新 Pod 并把它们调度到合适的 worker node；③ 每个 worker node 上的 **kubelet** 按 Pod 描述启动容器（通过本节点的容器运行时管理容器）
   - **Service**：① 在内部 DNS 服务器注册 **DNS 名**，**kube-proxy** 能把使用该 DNS 名的请求路由到某个可用 Pod
   - **Ingress**：① **Ingress controller** 按 Ingress 对象建立路由，准备接受集群外部请求；匹配的外部请求先由 Ingress controller 转发到 Service，再由 kube-proxy 转发到 Pod

> [!note] Pod 从任意节点都可达
> 因此 **kube-proxy 不必与目标 Pod 跑在同一节点**也能把请求转发过去。

#### 15.5 Creating a Kubernetes cluster using Minikube（p835）

用 **Minikube** 创建**本地单节点集群**：

| 平台 | 方式 |
|---|---|
| **macOS** | 用 **HyperKit**（https://minikube.sigs.k8s.io/docs/drivers/hyperkit/）跑一个轻量 Linux VM；它使用 macOS 内置的 Hypervisor framework，**由 Docker Desktop for Mac 一并安装**，无需单独装 |
| **Windows** | 在 **WSL 2** 上运行的 Linux server 里跑 Minikube；最省事的方式是**把 Minikube 当作 Docker 容器运行** |

> [!warning] Minikube 跑在 Docker 容器里的一个缺点
> Minikube 暴露的端口**只能被运行 Docker 的宿主访问**。为了让 Docker 客户端（如 WSL 2 上的 Linux server）能用这些端口，创建集群时要**显式指定端口映射**。

##### 15.5.1 Working with Minikube profiles（p835）

- Minikube 用 **profile** 支持本地跑**多个集群**（例如同时用多个 K8s 版本），每个集群一个 profile
- 多数命令支持 `--profile`（简写 `-p`）指定作用于哪个集群
- 长期用某个 profile 时可设为当前 profile：

```bash
minikube profile my-profile
minikube config get profile      # 查看当前 profile
minikube profile list            # 查看已有 profile
```

- 若两种方式都没指定，则使用名为 **`minikube`** 的默认 profile

##### 15.5.2 Working with the Kubernetes CLI, kubectl（p836）

- 集群建好后，`kubectl` 通常是**唯一**需要的管理工具
- **声明式**：`kubectl apply` —— 我们只说「请应用这个对象定义」，由 K8s 自己决定具体怎么做
  - 类比：SQL `SELECT` 只声明期望结果，由查询优化器决定访问顺序与索引
- **命令式**：有时更合适，例如 `kubectl delete`（明确要求删除对象）、`kubectl create namespace`（创建 namespace 很方便）
- **幂等性差异**：命令式语句**重复执行会失败**（删两次、建两次）；声明式 `kubectl apply` **重复执行不会失败**——只是报告「无变化」并直接退出

| 常用命令 | 作用 |
|---|---|
| `kubectl get` | 查看指定 API 对象的信息 |
| `kubectl describe` | 查看指定 API 对象的**更详细信息** |
| `kubectl logs` | 显示容器的日志输出 |

```bash
kubectl help                                            # 总帮助
kubectl <command> --help                                # 子命令帮助
kubectl explain deployment.spec.template.spec.containers # 查 Deployment 中 container 可声明的字段
```

##### 15.5.3 Working with kubectl contexts（p837）

- **context** = **一个 K8s 集群 + 一个用户的认证信息 + 一个默认 namespace**（三元组）
- 默认保存在 `~/.kube/config`，可用 `KUBECONFIG` 环境变量改；本书用默认位置，因此先 `unset KUBECONFIG`
- Minikube 创建集群时会**创建一个与该 profile 同名的 context** 并设为当前 context

```bash
kubectl config get-contexts     # 列出可用 context（第一列的 * 标记当前 context）
kubectl config use-context my-cluster
kubectl config set-context $(kubectl config current-context) --namespace my-namespace
```

##### 15.5.4 Creating a Kubernetes cluster（p838）

参数选择：

| 项 | 取值 | 说明 |
|---|---|---|
| 内存 | **10240 MB（10 GB）** | 完成本书后续示例所需；只给 **6 GB（6144 MB）**也能跑，只是更慢 |
| CPU / 磁盘 | **4 核 / 30 GB** | 示例取值 |
| K8s 版本 | **v1.20.5** | 本书使用 |
| profile 名 | **handson-spring-boot-cloud** | 本书使用 |

**macOS**：

```bash
unset KUBECONFIG
minikube start \
 --profile=handson-spring-boot-cloud \
 --memory=10240 \
 --cpus=4 \
 --disk-size=30g \
 --kubernetes-version=v1.20.5 \
 --driver=hyperkit
minikube profile handson-spring-boot-cloud
minikube addons enable ingress
minikube addons enable metrics-server
```

**Windows（WSL 2）**：把 hyperkit 驱动换成 **docker** 驱动，并指定后续章节要用的端口：

```bash
unset KUBECONFIG
minikube start \
 --profile=handson-spring-boot-cloud \
 --memory=10240 \
 --cpus=4 \
 --disk-size=30g \
 --kubernetes-version=v1.20.5 \
 --driver=docker \
 --ports=8080:80 --ports=8443:443 \
 --ports=30080:30080 --ports=30443:30443
minikube profile handson-spring-boot-cloud
minikube addons enable ingress
minikube addons enable metrics-server
```

- **8080 / 8443** 将被 **Ingress controller** 使用；**30080 / 30443** 将被 **NodePort 类型的 Service** 使用
- 建好集群后用 **add-on manager** 启用 **Ingress controller** 与 **metrics server**（后续章节要用）

验证：

```bash
kubectl get nodes
kubectl get pods --namespace=kube-system
```

- 集群会在后台自我初始化，在 `kube-system` namespace 启动一批系统 Pod
- 完成后所有 Pod 应为 **Running**、READY 为 **1/1**
- 有两个 Pod 报告为 **Completed** 而非 Running——它们是由 **Job** 对象创建的 Pod（类似批处理，把容器执行固定次数）；用 `kubectl get jobs --namespace=kube-system` 可看到这两个 Job

> [!info] 建议复习原书图表：第 838 / 840 / 841 页 - 图 15.3 / 15.4 / 15.5
> 15.3 `kubectl config get-contexts` 的输出（`*` 标记当前 context，`handson-spring-boot-cloud` 在集群创建后出现）；15.4 `kubectl get nodes`；15.5 `kube-system` 中系统 Pod 全部 Running。

#### 15.6 Trying out a sample deployment（p841）

目标：
1. 在集群里部署一个基于 **NGINX** 的简易 Web 服务器
2. 施加两类变更并观察：
   - 改**当前状态**：删掉 Pod → 验证 **ReplicaSet 会创建一个新的**
   - 改**期望状态**：把副本数扩到 **3** → 验证 ReplicaSet 补齐 2 个新 Pod
3. 用带 **node port** 的 Service 把外部流量路由到该 Web 服务器

**准备 namespace**：

```bash
kubectl create namespace first-attempts
kubectl config set-context $(kubectl config current-context) --namespace=first-attempts
```

**Deployment manifest**（`kubernetes/first-attempts/nginx-deployment.yaml`）：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deploy
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx-app
  template:
    metadata:
      labels:
        app: nginx-app
    spec:
      containers:
      - name: nginx-container
        image: nginx:latest
        ports:
        - containerPort: 80
```

| 段落 | 要点 |
|---|---|
| `kind` + `apiVersion` | 声明这是一个 **Deployment** 对象 |
| `metadata` | 描述对象本身，如 `name: nginx-deploy`（常用的还有 namespace、labels、annotations） |
| `spec.replicas: 1` | 期望有 **1 个 Pod** 处于运行状态 |
| `spec.selector` | Deployment 如何**找到它管理的 Pod**——此处找 `app=nginx-app` 的 Pod |
| `spec.template` | Pod 的创建模板：`metadata.labels` 给出 `app: nginx-app`（与 selector 匹配），`spec` 给出单容器的 **name / image / ports** |

```bash
cd $BOOK_HOME/Chapter15
kubectl apply -f kubernetes/first-attempts/nginx-deployment.yaml
kubectl get all
```

> 会得到一个 **Deployment + ReplicaSet + Pod**；稍等（主要取决于拉取 NGINX 镜像的时间）Pod 变为 Running，READY 显示 **1/1**，即期望状态 == 当前状态。

**① 改当前状态：删 Pod**

先在**另一个终端**运行 `kubectl get pod --watch`（`--watch` 会挂起等待 Pod 状态变化），然后：

```bash
kubectl delete pod --selector app=nginx-app
```

- Pod 名字带随机后缀（如 `nginx-deploy-59b8c5f7cd-mt6pg`），因此**按 label 选择**
- 可观察到：旧 Pod 被终止的**同时**新 Pod 启动——**ReplicaSet** 检测到差异后几乎立即补起新 Pod

> [!info] 建议复习原书图表：第 843-844 页 - 图 15.6 / 15.7
> 15.6 `kubectl get all` 显示 Deployment / ReplicaSet / Pod；15.7 `--watch` 输出中旧 Pod（`...d69ln`）终止、新 Pod（`...ptbkf`）启动。

**② 改期望状态：扩到 3 副本**

把 manifest 中 `replicas` 改成 **3**，重复 `kubectl apply -f ...` 即可。`--watch` 会报告 ReplicaSet 启动新 Pod 使当前状态追上新的期望状态；几秒后两个新 NGINX Pod 就绪，用 **Ctrl + C** 停止 watch。

```bash
kubectl get all
```

> Deployment 报告 **3/3**（3 个 ready / 3 个 desired）。

> [!info] 建议复习原书图表：第 845 页 - 图 15.8
> 三个 Pod 就绪，Deployment 显示 3/3。

**③ 用 NodePort Service 暴露**（`kubernetes/first-attempts/nginx-service.yaml`）：

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: NodePort
  selector:
    app: nginx-app
  ports:
    - targetPort: 80
      port: 80
      nodePort: 30080
```

| 字段 | 含义 |
|---|---|
| `type: NodePort` | 在集群**每个节点的专用端口**上可从外部访问——外部调用方用**任一节点**的该端口都能到达背后的 Pod，**与 Pod 实际跑在哪个节点无关** |
| `selector` | Service 用 label（`app: nginx-app`）找可用 Pod |
| `port: 80` | Service 在**集群内部**可被访问的端口 |
| `targetPort: 80` | 请求被转发到 **Pod 内的哪个端口** |
| `nodePort: 30080` | 从集群外访问该 Service 的端口，**必须在 30000–32767 范围内**（默认） |

```bash
kubectl apply -f kubernetes/first-attempts/nginx-service.yaml
kubectl get svc
```

> [!note] 为什么是 30000–32767？
> 为了**尽量降低与已占用端口冲突**的风险。生产环境通常会在集群前放一个**负载均衡器**，从而对外部用户屏蔽这些端口号与节点 IP（参见第 18 章 "Setting up access to Istio services" 中 LoadBalanced Service 的用法）。

**访问方式**：

| 平台 | 地址 |
|---|---|
| macOS | `minikube ip` 取 VM IP（作者为 `192.168.99.116`）→ `http://192.168.99.116:30080` |
| Windows（WSL 2） | node port 30080 经 `minikube start` 的 `--ports` 从 Docker 引擎转发到 WSL 2 的 Linux server → **`http://localhost:30080`**；**在 Windows 的浏览器里也能用 localhost:30080** |

> [!info] 建议复习原书图表：第 846-847 页 - 图 15.9 / 15.10
> 15.9 `kubectl get svc` 显示 NodePort Service；15.10 浏览器打开后看到的 NGINX 默认欢迎页。

**④ 从集群内部访问**（用内部 DNS 名，而非内部 IP）：

```bash
kubectl run -i --rm --restart=Never curl-client --image=curlimages/curl \
  --command -- curl -s 'http://nginx-service:80'
```

该命令做三件事：
1. 用镜像 `curlimages/curl` 创建一个小 Pod（内含 curl）
2. 在容器内执行 `curl -s 'http://nginx-service:80'`，并用 `-i` 把输出重定向到终端
3. 用 `--rm` 在执行后**删除**该 Pod

- Service 的内部 DNS 短名 = **Service 名**（此处 `nginx-service`）

收尾：

```bash
kubectl delete namespace first-attempts
```

> [!tip] kubectl 支持对象简称
> 例如 `svc` 代替 `service`、`po` 代替 `pod`。用 `kubectl api-resources` 可查看所有可用简称。

> [!info] 建议复习原书图表：第 848 页 - 图 15.11
> 从集群内部 curl 到 NGINX 的输出——证明 Web 服务器在**集群内**同样可达。

#### 15.7 Managing a local Kubernetes cluster（p849）

运行中的集群**消耗大量资源（主要是内存）**，因此要会**休眠 / 恢复 / 永久删除**。

##### 15.7.1 Hibernating and resuming a Kubernetes cluster（p849）

```bash
minikube stop     # 休眠（释放资源）
minikube start    # 恢复
```

> [!note] 恢复后 namespace 会重置为 `default`
> 若你工作在另一个 namespace（如第 16 章将用的 `hands-on`），需要重新设置：
> ```bash
> kubectl config set-context $(kubectl config current-context) --namespace=hands-on
> ```
> 之后的 kubectl 命令（在适用时）就会作用于 `hands-on` namespace。

> [!warning] 恢复已存在集群时，`start` 会忽略建集群时用的那些开关
> 换言之恢复时不要再指望 `--memory` 等参数生效。

##### 15.7.2 Terminating a Kubernetes cluster（p850）

```bash
minikube delete --profile handson-spring-boot-cloud
```

> [!tip] 显式指定 profile 更安全
> 不加 `--profile` 也能删，但**显式写出**可以避免误删错误的集群。

> [!note] 关于 `pause`/`unpause`（p850 边栏）
> Minikube 还有更轻量快速的 `pause` / `unpause`（**暂停而非停止**控制平面组件，把 CPU 消耗降到最低）。但作者在后续章节中**遇到过问题**，因此**推荐用 `start`/`stop`**。

#### 15.8 Summary（p850）

- 用 K8s 可以把「一组服务器」当作「**一台大逻辑服务器**」来跑容器；我们声明期望状态，**只要集群硬件资源足够**，K8s 就保证实际状态始终等于期望状态
- 期望状态通过 **api-server** 创建资源来声明 → **controller manager** 的各 controller 反应并行动 → **scheduler** 给新 Pod 分配节点 → 每个节点上的 **kubelet** 保证 Pod 运行 → **kube-proxy** 实现 Service 抽象并在 Pod 间转发
- 外部请求三种入口：**感知 K8s 的负载均衡器**（可自动供应公网 IP/DNS）、**node port**（所有节点上都可用）、**Ingress 资源**
- 本章还用 **Minikube** 建了本地单节点集群（macOS 用 HyperKit / Windows 在 WSL 2 中作为 Docker 容器），用 `kubectl` 部署了 NGINX，验证了**删 Pod 自动重建**、**手动扩到 3 副本**，创建了 node port Service 并验证了**外部与内部**两种访问
- 最后学会了对 Minikube 集群**休眠 / 恢复 / 永久删除**

> [!question] 引出下一章
> 准备把前面各章构建的系统景观**部署到 Kubernetes** 上。

#### 15.9 Questions（p851）

1. **同一个 `kubectl create` 命令跑两次会怎样？**
   → **第二次失败**（对象已存在）
2. **同一个 `kubectl apply` 命令跑两次会怎样？**
   → **不会失败**；K8s 判断无变化，直接退出且不采取任何动作
3. **为什么 1 和 2 第二次执行表现不同？**
   → `create` 是**命令式**（明确要求「创建」），重复创建同名对象会冲突；`apply` 是**声明式**（只声明期望状态），**幂等**——它比对差异，无差异则什么都不做
4. **ReplicaSet 的作用是什么？由哪个资源创建它？**
   → 保证**始终有指定数量的 Pod 在运行**（Pod 被删则补新的）；由 **Deployment** 创建（Deployment 把 Pod 的创建与监控职责交给 ReplicaSet）
5. **etcd 在集群中的作用？**
   → 高可用分布式 **key/value 存储**，作为**所有集群数据的数据库**（期望状态就存在这里）
6. **同一 Pod 内的容器如何得知另一个容器的 IP？**
   → 同 Pod 内容器**共享同一 IP 与端口范围**，因此直接用 **localhost（127.0.0.1）** 即可互通（但要小心端口冲突）
7. **在两个不同 namespace 中创建同名 Deployment 会怎样？**
   → **没问题**。资源名只需在其 namespace 内唯一，跨 namespace 可以重名
8. **两个同名 Service（在不同 namespace）在什么配置下会失败？**
   → 当它们都使用**显式指定的 `nodePort`** 时会冲突——**nodePort 是集群级别的资源**（必须在 30000–32767 且集群内唯一），不随 namespace 隔离；因此两个同名/不同名但**声明了相同 nodePort** 的 Service 会创建失败

### 第 16 章 Deploying Our Microservices to Kubernetes（p853）

> [!abstract] 本章主线
> 把前几章的微服务系统景观部署到 [[Kubernetes]]：
> 1. **用 K8s Service + kube-proxy 替换掉 Eureka**（K8s 自带服务发现，不必再部署独立的发现服务）
> 2. 用 **Helm**（K8s 包管理器）打包、配置、部署
> 3. 用 Spring Boot 的**优雅停机**与**存活/就绪探针**让微服务更好地适配 K8s
> 4. 分别部署 **dev/test** 与 **staging/prod** 两种环境，并用 `test-em-all.bash` 验证

本章主题（p853）：

| # | 主题 |
|---|---|
| 1 | 用 Kubernetes Service 对象 + kube-proxy 取代 Netflix Eureka |
| 2 | 介绍本书将如何使用 Kubernetes |
| 3 | Spring Boot 的优雅停机与 liveness/readiness 探针 |
| 4 | 用 Helm 打包、配置并部署到不同环境 |
| 5 | 用测试脚本验证部署 |

#### 16.1 Technical requirements（p854）

- 工具安装见第 21 章（macOS）/ 第 22 章（Windows）
- 源码目录：`$BOOK_HOME/Chapter16`
- 想看「部署到 K8s 改了什么」，diff 比对 `$BOOK_HOME/Chapter15` 与 `$BOOK_HOME/Chapter16`

#### 16.2 Replacing Netflix Eureka with Kubernetes Services（p854）

> [!info] 建议复习原书图表：第 855 页 - 图 16.1
> 从系统景观中**移除**基于 Netflix Eureka 的发现服务器，改用 K8s 内置的发现服务（Service + kube-proxy）。

**为什么替换**：

| 优点 | 缺点 |
|---|---|
| 不需要 **Spring Cloud LoadBalancer** 这类客户端库 → **与语言/框架无关**，易用 | 只在 **Kubernetes 环境**内可用 |
| — | 不过由于其基于 kube-proxy（接受发往 Service 的 DNS 名或 IP 的请求），换成别的编排器的类似发现服务应该不难 |

**源码改动清单**（**Java 源码基本不动**，只改构建与配置，少数测试类删掉一个不再需要的属性）：

| 改动 | 内容 |
|---|---|
| config-repo | 移除 Netflix Eureka 与 Spring Cloud LoadBalancer 的（客户端与服务器端）配置 |
| `config-repo/gateway.yml` | 移除到 Eureka 服务器的路由规则 |
| `spring-cloud/eureka-server` | **整个项目删除** |
| Docker Compose / `settings.gradle` | 移除 Eureka 服务器 |
| 各 Eureka 客户端的 `build.gradle` | 移除 `spring-cloud-starter-netflix-eureka-client` 依赖 |
| 集成测试 | 移除 `eureka.client.enabled=false` 属性 |
| gateway 路由 | 不再用 Spring Cloud LoadBalancer 的 `lb` 协议，例如 `lb://product-composite` → **`http://product-composite`** |
| HTTP 端口 | 微服务与授权服务器从 **8080**（授权服务器 9999）改为默认 **80**，在 config-repo 中各服务的 docker profile 下配置 |

```yaml
spring.config.activate.on-profile: docker
server.port: 80
```

> [!tip] 为什么改端口后地址不受影响？
> 因为改成了默认 HTTP 端口 **80**，composite 服务里的这些地址**无需改动**：
> ```java
> private final String productServiceUrl = "http://product";
> private final String recommendationServiceUrl = "http://recommendation";
> private final String reviewServiceUrl = "http://review";
> ```

> [!warning] Docker Compose 仍可用，但失去了发现服务
> 移除 Eureka 后仍可用 Docker Compose 跑功能测试（例如配合 Docker Desktop 跑 `test-em-all.bash`），但**纯 Docker 环境下不再有发现服务** → **扩缩容只在部署到 Kubernetes 时有效**。
> 第 17 章 "Verifying that microservices work without Kubernetes" 会用 Docker Compose 验证微服务**在功能上不依赖 K8s**（避免 vendor lock-in）。

#### 16.3 Introducing how Kubernetes will be used（p857）

将要创建的 K8s 对象总览：

| 对象 | 用途 |
|---|---|
| **Deployment + Service**（每个微服务、数据库、队列管理器各一套） | 除 edge server **gateway** 外，Service 类型均为 **ClusterIP**；gateway 的 Service 为 **NodePort**，在端口 **30443** 接受外部 HTTPS 请求 |
| **ConfigMap** | config server 用，内容为 `config-repo` 中的配置文件 |
| **Secret ×2** | 分别存放 config server 自身与**其客户端**的凭证 |

> [!note] 原文笔误（已核实）
> p857 正文写 "the Service object will be of type NodePort accepting external HTTPS requests on port **30433**"，但本章实际 manifest（`components/gateway/values.yaml`）与后续所有命令用的都是 **`30443`**。以 **30443** 为准。

#### 16.4 Using Spring Boot's support for graceful shutdown and probes（p857）

Spring Boot **v2.3** 起新增了两个面向 K8s 部署的特性。

##### 16.4.1 Graceful shutdown（优雅停机）

- 场景：滚动升级等需要**停掉某个微服务实例**时，活跃请求有被影响的风险
- 机制：停机时**不再接受新请求**，并**等待可配置的一段时间**让活跃请求完成，然后才关闭应用；超过等待期的请求会被**中止**（视为停机流程无法等待的例外情况）

```yaml
# config-repo/application.yml（对所有微服务生效）
server.shutdown: graceful
spring.lifecycle.timeout-per-shutdown-phase: 10s
```

- 等待期设为 **10 秒**
- 详见 https://docs.spring.io/spring-boot/docs/2.5.2/reference/htmlsingle/#features.graceful-shutdown

##### 16.4.2 Liveness and readiness probes

| 探针 | 告诉 K8s 什么 |
|---|---|
| **liveness** | Pod **是否需要被替换**（不健康则重启） |
| **readiness** | Pod 是否**已准备好接收请求** |

Spring Boot 把探针暴露在 `/actuator/health/liveness` 与 `/actuator/health/readiness`，可用**配置**声明，也可在源码中实现以获得更强控制力。用配置声明时，可为每个探针声明一个 **health group**，指定它应包含哪些已有 health indicator（例如：若微服务**连不上 MongoDB**，readiness 应报 DOWN → readiness 的 health group 要包含 **mongo** indicator）。

```yaml
management.endpoint.health.probes.enabled: true
management.endpoint.health.group.readiness.include: rabbit, db, mongo
```

- 第一行**启用**两个探针；第二行声明 readiness 包含 **RabbitMQ、MongoDB、SQL 数据库**的 health indicator（若可用）
- liveness 无需额外 indicator——就本章范围而言，只要 Spring Boot 应用在运行就报 UP 即可
- 可用 indicator 清单：https://docs.spring.io/spring-boot/docs/2.5.2/reference/htmlsingle/#actuator.endpoints.health.auto-configured-health-indicators
- 详见 https://docs.spring.io/spring-boot/docs/2.5.2/reference/htmlsingle/#actuator.endpoints.kubernetes-probes

#### 16.5 Introducing Helm（p859）

**问题**：为每个微服务手写 Deployment/Service/ConfigMap/Secret manifest → 大量**样板代码**，且**环境相关设置**难以在不复制整套 manifest 的前提下处理。微服务数量涨到几十上百、还要部署到多套 test/QA/prod 环境时，很快就不可维护。

**方案**：**Helm**（https://helm.sh），K8s 的包管理器，自带**模板语言**可把「微服务特定」或「环境特定」的设置从通用的对象定义中抽离。

| 概念 | 说明 |
|---|---|
| **chart** | 一个包；含模板、模板默认值、以及对其他 chart 的可选依赖。每个待部署组件（微服务 + 数据库/队列管理器等资源管理器）都有自己的 chart |
| **library chart** | 特殊 chart，**不含可部署定义**，只提供供其他 chart 复用的模板（本书用于 Deployment / Service / ConfigMap / Secret） |
| **parent chart / subchart** | 环境（parent）依赖一组 subchart（微服务等），并提供**环境特定的默认值**（Pod 数量、镜像版本、凭证、资源 requests/limits 等） |

> [!tip] 小规模时的替代方案（p859 边栏）
> 只有少量 Deployment 时，更简单的模板工具就够了：熟悉 Ansible 的话可用 **Jinja2 模板**；`kubectl` 本身也内置支持 **Kustomize**，提供无模板的 manifest 定制方式。

**本书的 chart 结构**（`$BOOK_HOME/Chapter16/kubernetes/helm`）：

```text
|-- common                 # 一个可复用的 library chart
|   |-- Chart.yaml
|   |-- templates
|   |-- templates_org
|   `-- values.yaml
|-- components             # 微服务与资源管理器各自的 chart
|   |-- auth-server
|   |-- config-server
|   |-- gateway
|   |-- mongodb
|   |-- mysql
|   |-- product
|   |-- product-composite
|   |-- rabbitmq
|   |-- recommendation
|   |-- review
|   `-- zipkin-server
`-- environments           # 两个环境级 parent chart
    |-- dev-env
    `-- prod-env
```

- 本书**不发布** chart 到 chart 仓库；第 17 章会用仓库中的 chart 安装 **cert-manager**

##### 16.5.1 Running Helm commands（p861）

| 命令 | 作用 |
|---|---|
| `create` | 创建新 chart |
| `dependency update`（简写 `dep up`） | 解析对其他 chart 的依赖；chart 放入 `charts` 文件夹并更新 `Chart.lock` |
| `dependency build` | 根据 `Chart.lock` 重建依赖 |
| `template` | **渲染**模板生成的定义文件 |
| `install` | 安装 chart；可用 `--set` 覆盖单个值，或 `--values` 提供自己的 values yaml 文件 |
| `install --dry-run` | **模拟**部署而不实际执行，便于事先验证 |
| `list` | 列出当前 Namespace 中的安装 |
| `upgrade` | 更新已有安装 |
| `uninstall` | 移除安装 |

完整文档：https://helm.sh/docs/helm/

##### 16.5.2 Looking into a Helm chart（p862）

| 文件 | 作用 |
|---|---|
| `Chart.yaml` | chart 的通用信息 + 其依赖的其他 chart 列表 |
| `templates/` | 部署该 chart 所用的模板 |
| `values.yaml` | 模板中变量的**默认值** |
| `Chart.lock` | Helm 解析 `Chart.yaml` 中依赖时生成；描述实际用到的依赖细节，用于**追踪整棵依赖树**，以便精确重建上次可用时的依赖树 |
| `charts/` | Helm 解析依赖后存放被依赖 chart 的文件夹 |
| `.helmignore` | 类似 `.gitignore`，列出打包时应排除的文件 |

##### 16.5.3 Helm templates and values（p862）

模板的作用是**参数化 K8s manifest**。示例（`kubernetes/helm/common/templates/_deployment.yaml` 节选）：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "common.fullname" . }}
spec:
  replicas: {{ .Values.replicaCount }}
  template:
    spec:
      containers:
        - name: {{ .Chart.Name }}
```

> [!note] `{{ ... }}` 的来历
> 如果你觉得眼熟——它们和 `kubectl` 用的是**同一套 Go template**（https://golang.org/pkg/text/template/）。

- `{{ include "common.fullname" . }}` 用于**调用其他模板**
- 其余构造使用 Helm 的**内置对象**插入值：

| 内置对象 | 常用字段 |
|---|---|
| **Values** | 引用 `values.yaml` 中的值或 `helm install` 时提供的值 |
| **Release** | 当前安装的元数据：`Name`（release 名）、`Namespace`、`Service`（**始终返回 Helm**） |
| **Chart** | 来自 `Chart.yaml`：`Name`（chart 名）、`Version`（chart 版本号） |
| **Files** | 访问 chart 内文件的函数：`Glob`（按 glob 模式取文件，如 `"config-repo/*"`）、`AsConfig`（把文件内容变成适合声明 ConfigMap 的 YAML map） |
| **Capabilities** | 查询目标 K8s 集群的能力（例如按集群支持的 API 版本调整 manifest）。本章不用，但高级场景很有用 |

- 对象组成一棵树，**根上下文**用句点 `.`（the dot）表示，如 `.Values.replicaCount`、`.Chart.Name`；`include` 时把 `.` 作为参数传入即表示**传整棵树**，也可只传子树
- 某些函数（如后面会遇到的 **`range`**）会**改变当前作用域**；此时若仍需访问根上下文，用预定义变量 **`$`**
- 模板也支持声明变量，如 `$name := .Release.Name`

##### 16.5.4 The common library chart（p864）

该 chart 含**可复用模板（named template）**，覆盖本章要用的四类 manifest：**Deployment、Service、ConfigMap、Secret**。结构与内容基于 `helm create` 的输出，保留了 `_helpers.tpl` 以复用命名规范最佳实践：

| 命名模板 | 规则 |
|---|---|
| `common.name` | 基于 chart 名 |
| `common.fullname` | 基于 release 名 + chart 名；**本书覆盖该约定，直接用 chart 名** |
| `common.chart` | 基于 chart 名 + 版本 |

> [!warning] 命名模板必须以 `_` 开头
> 只被其他模板使用、自身不生成 manifest 的模板，其**名字必须以下划线开头**，以防 Helm 单独用它去生成 manifest。

**① ConfigMap 模板**（p865，`_configmap_from_file.yaml`）

设计目的：从 `config-repo` 文件夹中的文件创建 ConfigMap，其中含某个 Deployment 所需的**全部非敏感配置**；Deployment manifest 会把 ConfigMap 内容作为 **volume** 挂进 Pod 模板，使 Pod 能像访问本地文件一样访问配置。使用方 chart 需自行放置 `config-repo` 文件夹。

```yaml
{{- define "common.configmap_from_file" -}}
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ include "common.fullname" . }}
  labels:
    app.kubernetes.io/name: {{ include "common.name" . }}
    helm.sh/chart: {{ include "common.chart" . }}
    app.kubernetes.io/managed-by: {{ .Release.Service }}
data:
{{ (.Files.Glob "config-repo/*").AsConfig | indent 2 }}
{{- end -}}
```

要点：`define` 声明模板名（`end` 结束）；label 便于事后识别；`data` 用 **Files.Glob** 取全部文件，再用 **AsConfig** 组成 YAML map，最后管道给 `indent 2` 保证缩进。`{{-` / `-}}` 中的连字符用于**去除指令处理后残留的前后空白**。

> 本章**只有 config server** 用 ConfigMap；第 17 章移除 config server 后，其他微服务也会用这个模板定义各自的 ConfigMap。

渲染验证：

```bash
cd $BOOK_HOME/Chapter16/kubernetes/helm/components/config-server
helm dependency update .
helm template . -s templates/configmap_from_file.yaml
```

```yaml
---
# Source: config-server/templates/configmap_from_file.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: config-server
  labels:
    app.kubernetes.io/name: config-server
    helm.sh/chart: config-server-1.0.0
    app.kubernetes.io/managed-by: Helm
data:
  application.yml: |-
    app:
      auth-server: localhost
  ...
  auth-server.yml: |-
    server.port: 9999
  ...
```

**② Secrets 模板**（p867，`_secrets.yaml`）

由 **dev-env / prod-env** 环境提供的值（如凭证）创建 Secret；Secret 会被映射为 Pod 中的**环境变量**。由于一个环境可能要定义多个 Secret，模板用 **`range`** 生成多个 Secret manifest。

```yaml
{{- define "common.secrets" -}}
{{- range $secretName, $secretMap := .Values.secrets }}
apiVersion: v1
kind: Secret
metadata:
  name: {{ $secretName }}
  labels:
    app.kubernetes.io/name: {{ $secretName }}
    helm.sh/chart: {{ include "common.chart" $ }}
    app.kubernetes.io/managed-by: {{ $.Release.Service }}
type: Opaque
data:
{{- range $key, $val := $secretMap }}
  {{ $key }}: {{ $val | b64enc }}
{{- end }}
---
{{- end -}}
{{- end -}}
```

- `.Values.secrets` 期望是「Secret 名 → 键值 map」的 map：

```yaml
secrets:
  a-secret:
    key-1: secret-value-1
    key-2: secret-value-2
  another-secret:
    key-3: secret-value-3
```

→ 渲染出名为 `a-secret` 与 `another-secret` 的两个 Secret
- `range` 会把当前 Secret 名与其 map 赋给 `$secretName`、`$secretMap`
- **`range` 改变了作用域**，因此不能再直接用 `.` 传根上下文给 `common.chart`，必须改用 **`$`**
- 第二个 `range` 遍历当前 Secret 的键值对 → `$key` / `$val`；值经 **`b64enc`** 做 Base64 编码（Secret manifest 的要求）
- `---` 用于把渲染出的多个 Secret manifest 分隔成**独立的 YAML 文档**

渲染验证：

```bash
cd $BOOK_HOME/Chapter16/kubernetes/helm
for f in components/*; do helm dependency update $f; done
helm dependency update environments/dev-env
helm template environments/dev-env -s templates/secrets.yaml
```

```yaml
---
# Source: dev-env/templates/secrets.yaml
apiVersion: v1
kind: Secret
metadata:
  name: config-client-credentials
  ...
type: Opaque
data:
  CONFIG_SERVER_PWD: ZGV2LXB3ZA==      # dev-pwd
  CONFIG_SERVER_USR: ZGV2LXVzcg==      # dev-usr
---
# Source: dev-env/templates/secrets.yaml
apiVersion: v1
kind: Secret
metadata:
  name: config-server-secrets
  ...
type: Opaque
data:
  ENCRYPT_KEY: bXktdmVyeS1zZWN1cmUtZW5jcnlwdC1rZXk=
  SPRING_SECURITY_USER_NAME: ZGV2LXVzcg==
  SPRING_SECURITY_USER_PASSWORD: ZGV2LXB3ZA==
```

**③ Service 模板**（p869，`_service.yaml`）

关键设计：支持**用使用方的 values 覆盖 common chart 的默认值**（例如 common 提供 Service 类型与端口默认值，多数微服务可复用，少数需要覆盖）。

```yaml
{{- define "common.service" -}}
{{- $common := dict "Values" .Values.common -}}
{{- $noCommon := omit .Values "common" -}}
{{- $overrides := dict "Values" $noCommon -}}
{{- $noValues := omit . "Values" -}}
{{- with merge $noValues $overrides $common -}}
apiVersion: v1
kind: Service
metadata:
  name: {{ include "common.fullname" . }}
  labels:
    app.kubernetes.io/name: {{ include "common.name" . }}
    helm.sh/chart: {{ include "common.chart" . }}
    app.kubernetes.io/managed-by: {{ .Release.Service }}
spec:
  type: {{ .Values.service.type }}
  ports:
{{ toYaml .Values.service.ports | indent 4 }}
  selector:
    app.kubernetes.io/name: {{ include "common.name" . }}
{{- end -}}
{{- end -}}
```

| 变量 | 含义 |
|---|---|
| `$common` | 用 `dict` 造字典，键 `Values` 的值是 **common chart 的默认值**（取自 `.Values.common`） |
| `$noCommon` | 用 `omit` 取微服务 values 中**除 `common` 键之外**的所有值 |
| `$overrides` | 字典，键 `Values` 的值为「微服务自身除 common 之外的值」（即 `$noCommon`） |
| `$noValues` | 除 `Values` 之外的**其他内置对象** |
| `merge` | **覆盖就发生在这里**：合并三个字典，`$overrides` 中的值**优先于** `$common` → 实现覆盖 |
| `with` | 把后续模板代码（直到对应 `end`）的**作用域切换为合并后的字典**，于是 `.` 指向合并结果 |

common chart 的 Service 默认值（p870）：

```yaml
 service:
  type: ClusterIP
  ports:
  - port: 80
    targetPort: http
    protocol: TCP
    name: http
```

gateway 的覆盖值（`components/gateway/values.yaml`）：

```yaml
service:
  type: NodePort
  ports:
  - port: 443
    targetPort: 8443
    nodePort: 30443
```

渲染验证：

```bash
cd $BOOK_HOME/Chapter16/kubernetes/helm
helm dependency update components/product
helm template components/product -s templates/service.yaml
helm dependency update components/gateway
helm template components/gateway -s templates/service.yaml
```

```yaml
# product（复用 common 默认值）
spec:
  type: ClusterIP
  ports:
    - name: http
      port: 80
      protocol: TCP
      targetPort: http
  selector:
    app.kubernetes.io/name: product
---
# gateway（覆盖）
spec:
  type: NodePort
  ports:
    - nodePort: 30443
      port: 443
      targetPort: 8443
  selector:
    app.kubernetes.io/name: gateway
```

**④ Deployment 模板**（p874，`_deployment.yaml`）

**最复杂**的模板——因为 Deployment manifest 的很多部分对组件而言是**可选的**：

| 可选部分 | 对应开关/值 |
|---|---|
| 容器启动参数（args） | — |
| 环境变量 | `.Values.env` |
| 来自 Secret 的环境变量 | `.Values.envFromSecretRefs` |
| Liveness 探针 | `.Values.livenessProbe_enabled` |
| Readiness 探针 | `.Values.readinessProbe_enabled` |
| ConfigMap 及对应 volume | `.Values.configmap.enabled` |

开头用与 Service 模板**相同的覆盖机制**，然后是 spec 核心部分：

```yaml
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app.kubernetes.io/name: {{ include "common.name" . }}
  template:
    metadata:
      labels:
        app.kubernetes.io/name: {{ include "common.name" . }}
    spec:
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repository }}/{{ .Values.image.name }}:{{ .Values.image.tag }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
```

可选部分（节选）：

```yaml
          {{- if .Values.env }}
          env:
          {{- range $key, $val := .Values.env }}
          - name: {{ $key }}
            value: {{ $val }}
          {{- end }}
          {{- end }}
          {{- if .Values.envFromSecretRefs }}
          envFrom:
          {{- range .Values.envFromSecretRefs }}
          - secretRef:
              name: {{ . }}
          {{- end }}
          {{- end }}
          {{- if .Values.livenessProbe_enabled }}
          livenessProbe:
{{ toYaml .Values.livenessProbe | indent 12 }}
          {{- end }}
          {{- if .Values.readinessProbe_enabled }}
          readinessProbe:
{{ toYaml .Values.readinessProbe | indent 12 }}
          {{- end }}
          ports:
{{ toYaml .Values.ports | indent 12 }}
          resources:
{{ toYaml .Values.resources | indent 12 }}
      {{- if .Values.configmap.enabled }}
          volumeMounts:
          - name: {{ include "common.fullname" . }}
            mountPath: {{ .Values.configmap.volumeMounts.mountPath }}
      volumes:
        - name: {{ include "common.fullname" . }}
          configMap:
            name: {{ include "common.fullname" . }}
      {{- end }}
```

- 环境变量可以在**组件级或环境级**指定（视用途而定）；**Secret 总是由环境 chart 指定**
- common chart 中探针的默认值（p877）：

```yaml
livenessProbe_enabled: false
livenessProbe:
  httpGet:
    scheme: HTTP
    path: /actuator/health/liveness
    port: 80
  initialDelaySeconds: 10
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 20
  successThreshold: 1
readinessProbe_enabled: false
readinessProbe:
  httpGet:
    scheme: HTTP
    path: /actuator/health/readiness
    port: 80
  initialDelaySeconds: 10
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 3
  successThreshold: 1
```

| 结论/参数 | 说明 |
|---|---|
| 探针**默认禁用** | 并非所有部署都使用探针 |
| 探针形式 | 基于 **HTTP GET** 打到 Spring Boot 暴露的端点 |
| 成功判定 | 端点返回 **2xx 或 3xx** 即视为成功 |
| `initialDelaySeconds` | 容器启动后 K8s **等待多久**才开始探测 |
| `periodSeconds` | 两次探测之间的间隔 |
| `timeoutSeconds` | 等多久没响应就判定本次探测失败 |
| `failureThreshold` | 失败多少次才放弃：**liveness → 重启 Pod**；**readiness → 不再向该容器发请求**，直到探测恢复成功 |
| `successThreshold` | 失败后需要连续成功多少次才算恢复；**只对 readiness 有意义**，liveness 必须设为 1 |

> [!warning] 探针参数调优是难点（p878 边栏）
> 要在「K8s 反应迅速」与「不过载 Pod」之间取得平衡：
> - liveness 值**太小** → 重启那些**只是启动慢**的 Pod；同时启动大量 Pod 导致启动时间变长时，会造成**大量不必要的重启**
> - 值**太大**（`successThreshold` 除外）→ K8s 反应迟缓，开发环境下很烦人
> - 合适的值还取决于**硬件**（影响 Pod 启动时间）。本书把 liveness 的 `failureThreshold` 设为较高的 **20**，以避免在硬件资源有限的机器上产生不必要的重启

渲染验证：

```bash
cd $BOOK_HOME/Chapter16/kubernetes/helm
helm dependency update components/product
helm template components/product -s templates/deployment.yaml
helm dependency update components/mongodb
helm template components/mongodb -s templates/deployment.yaml
```

```yaml
---
# Source: mongodb/templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mongodb
  labels:
    app.kubernetes.io/name: mongodb
    helm.sh/chart: mongodb-1.0.0
    app.kubernetes.io/managed-by: Helm
spec:
  replicas: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: mongodb
  template:
    metadata:
      labels:
        app.kubernetes.io/name: mongodb
    spec:
      containers:
        - name: mongodb
          image: "registry.hub.docker.com/library/mongo:4.4.2"
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 27017
          resources:
            limits:
              memory: 350Mi
```

##### 16.5.5 The components charts（p880）

`components` 下的 chart（微服务 + 资源管理器）**文件结构相同**：

| 文件 | 内容 |
|---|---|
| `Chart.yaml` | 声明对 **common library chart** 的依赖 |
| `templates/` | 两个模板：`deployment.yaml` 与 `service.yaml`，各自调用 common 中对应的 named template，例如 `{{- template "common.service" . -}}` |
| `values.yaml` | 微服务特有的设置 |

`auth-server` 的 values 示例（只需声明名字、镜像、Spring profile、启用探针）：

```yaml
fullnameOverride: auth-server
image:
  name: auth-server
env:
  SPRING_PROFILES_ACTIVE: "docker"
livenessProbe_enabled: true
readinessProbe_enabled: true
```

**config server 是特例**：它用 ConfigMap 存放所有其他微服务的 `config-repo`：

```yaml
{{- template "common.configmap_from_file" . -}}
```

模板期望在 chart 的 `config-repo` 文件夹中找到配置文件。为避免复制 `$BOOK_HOME/Chapter16/config-repo`，用**软链接**：

```bash
cd $BOOK_HOME/Chapter16/kubernetes/helm/components/config-server
ln -s ../../../../config-repo config-repo
```

> [!tip] Git 会保留软链接
> 所以 `git clone` 时链接会自动建好，无需手动重建。

- **gateway** 也是特例：需要暴露 **NodePort** 类型的 Service
- `components` 中还含数据库、消息代理、Zipkin 的 chart，结构相同；由于 common 模板是为微服务优化的，这些 chart 需要在 `values.yaml` 中**覆盖更多默认值**（见 `mongodb`、`mysql`、`rabbitmq`、`zipkin-server`）

##### 16.5.6 The environment charts（p882）

`environments` 下的 **dev-env** 与 **prod-env** 把一切串成完整的安装包：

- `Charts.yaml` 依赖 **common chart** 与 `components` 下的 chart
- `templates/secrets.yaml` 用于创建环境特定凭证（Secret）：`{{- template "common.secrets" . -}}`

dev-env 的 values 中定义 Secret 值：

```yaml
secrets:
  config-server-secrets:
    ENCRYPT_KEY: my-very-secure-encrypt-key
    SPRING_SECURITY_USER_NAME: dev-usr
    SPRING_SECURITY_USER_PASSWORD: dev-pwd
```

> [!warning] 该 values.yaml 含敏感信息
> 例如 config server 的加密密钥与访问口令，**必须安全保存**；若无法安全保存该文件，就把敏感信息从中移除，改为**在执行 `helm install` 时提供**。

让 config server 的 Deployment 使用这个 Secret（dev-env 的 values）：

```yaml
config-server:
  envFromSecretRefs:
    - config-server-secrets
```

**prod-env 覆盖更多值**，例如为 product 微服务指定额外的 Spring profile `prod` 与镜像版本：

```yaml
product:
  image:
    tag: v1
  env:
    SPRING_PROFILES_ACTIVE: "docker,prod"
```

#### 16.6 Deploying to Kubernetes for development and test（p883）

dev/test 环境主要用于**功能测试**，配置为使用**最少的系统资源**与**最新版本的镜像**。为便于功能测试，微服务与它们依赖的资源管理器部署在**同一个 Namespace：`hands-on`**——这样建环境容易，**删掉 Namespace 就能一次性清掉所有资源**。

> [!info] 建议复习原书图表：第 884 页 - 图 16.2
> dev 环境中资源管理器与微服务部署在**同一个 Kubernetes Namespace**。

##### 16.6.1 Building Docker images（p884）

通常要把镜像推到 Docker registry 并让 K8s 从 registry 拉取；但本地单节点集群可以走**捷径**：把 Docker client 指向 **Minikube 中的 Docker 引擎**，直接 `docker-compose build`，镜像就立刻对 K8s 可用。开发时镜像版本用 **latest**。

```bash
cd $BOOK_HOME/Chapter16
eval $(minikube docker-env)
./gradlew build && docker-compose build
```

- `eval $(minikube docker-env)` 把本地 Docker client 指向 Minikube 的 Docker 引擎
- `docker-compose.yml` 已更新为给构建的镜像**指定名字**，如：

```yaml
  product:
    build: microservices/product-service
    image: hands-on/product-service
```

> `latest` 是镜像名的默认 tag，所以无需显式写出。

##### 16.6.2 Resolving Helm chart dependencies（p885）

```bash
for f in kubernetes/helm/components/*; do helm dep up $f; done
for f in kubernetes/helm/environments/*; do helm dep up $f; done
helm dep ls kubernetes/helm/environments/dev-env/
```

> [!info] 建议复习原书图表：第 886 页 - 图 16.3
> `helm dep ls` 显示 dev-env 的依赖已解析。

##### 16.6.3 Deploying to Kubernetes（p886）

1. **预拉取镜像**，避免部署时因下载镜像太慢导致 liveness 探针把 Pod 重启：

```bash
eval $(minikube docker-env)
docker pull mysql:5.7.32
docker pull mongo:4.4.2
docker pull rabbitmq:3.8.11-management
docker pull openzipkin/zipkin:2.23.2
```

2. 先**渲染模板**看 manifest 长什么样：

```bash
helm template kubernetes/helm/environments/dev-env
```

> [!note] `helm template` 不与集群交互
> 集群信息是**伪造的**，也不会验证渲染出的 manifest 是否能被集群接受。

3. 用 **`--dry-run`** 让集群真正校验 manifest；加 `--debug` 还能看到 Helm 渲染时使用的用户提供值与计算值：

```bash
helm install --dry-run --debug hands-on-dev-env \
 kubernetes/helm/environments/dev-env
```

4. 正式部署（含创建 Namespace）：

```bash
helm install hands-on-dev-env \
  kubernetes/helm/environments/dev-env \
  -n hands-on \
  --create-namespace
```

5. 把新 Namespace 设为 kubectl 默认：

```bash
kubectl config set-context $(kubectl config current-context) --namespace=hands-on
```

6. 观察 Pod 启动：

```bash
kubectl get pods --watch
```

> [!warning] 部分 Pod 会先失败，属正常（p888）
> **gateway、product-composite、zipkin-server** 会报错甚至 `CrashLoopBackOff`——因为它们依赖的**外部资源**尚未就绪：gateway 与 product-composite 依赖 **auth server**，Zipkin 依赖 **RabbitMQ**。K8s 会检测到崩溃并**自动重启**；等依赖资源起来后，所有 Pod 都会就绪，READY 显示 **1/1**。

> [!info] 建议复习原书图表：第 888 页 - 图 16.4
> Pod 被反复重启，直到外部依赖就绪。

7. 等待全部 Pod 就绪：

```bash
kubectl wait --timeout=600s --for=condition=ready pod --all
```

> 期望 **11 行** `pod/... condition met`。

8. 查看实际使用的镜像：

```bash
kubectl get pods -o json | jq .items[].spec.containers[].image
```

> [!info] 建议复习原书图表：第 889 页 - 图 16.5
> 测试环境中微服务的镜像版本 tag 都是 **latest**。

##### 16.6.4 Changes in the test script for use with Kubernetes（p889）

断路器测试需要调用 product-composite 的 actuator 端点（health 状态与断路器事件），而该端点**不对外暴露**。前几章用 `docker-compose exec` 在容器内跑 curl；从本章起，脚本可以二选一：**`docker-compose exec`（Docker Compose 运行时）或 `kubectl exec`（K8s 运行时）**。

- 新增参数 **`USE_K8S`**，默认 `false`（详见脚本中的 `testCircuitBreaker()` 函数）

##### 16.6.5 Testing the deployment（p890）

需要告诉脚本 K8s 所在主机地址与 gateway 监听的 **Node port 30443**：

```bash
# macOS
MINIKUBE_HOST=$(minikube ip)
# WSL 2（Minikube 跑在 Docker 容器里）
MINIKUBE_HOST=localhost

HOST=$MINIKUBE_HOST PORT=30443 USE_K8S=true ./test-em-all.bash
```

> [!info] 建议复习原书图表：第 890 页 - 图 16.6
> 脚本输出与前面用 Docker Compose 时基本一致，只是 IP 换成了 Minikube 实例的地址。

##### 16.6.6 Testing graceful shutdown and the probes（p891）

**测试优雅停机**：用一个持续发请求的客户端（命令行压测工具 **Siege**），先发**耗时 5 秒**（小于 10 秒等待期）的请求，再发**耗时 15 秒**（大于等待期）的请求，看结果差异。

> 为了让 15 秒请求不被断路器掐断，需临时把 product-composite 的超时调大。

1. 在 `kubernetes/helm/environments/dev-env/values.yaml` 的 `product-composite` 段加：

```yaml
product-composite:
  env:
    RESILIENCE4J_TIMELIMITER_INSTANCES_PRODUCT_TIMEOUTDURATION: 20s
  envFromSecretRefs:
    - config-client-credentials
```

> [!warning] 该设置生效期间，`test-em-all.bash` 的断路器测试会失败
> 因为那些测试假定超时是 **2 秒**。

2. 用 `helm upgrade` 更新安装（`--wait` 确保命令返回时更新已完成）：

```bash
helm upgrade hands-on-dev-env -n hands-on \
  kubernetes/helm/environments/dev-env --wait
```

**测试一：请求耗时 5 秒（< 等待期）**

```bash
# 1. 取 token
ACCESS_TOKEN=$(curl -d grant_type=client_credentials \
 -ks https://writer:secret@$MINIKUBE_HOST:30443/oauth2/token | jq .access_token -r)
echo $ACCESS_TOKEN     # 为空则检查上面的 curl 及 gateway / auth server 日志

# 2. 单次 5 秒延迟请求，验证超时已调大
time curl -kH "Authorization: Bearer $ACCESS_TOKEN" \
  https://$MINIKUBE_HOST:30443/product-composite/1?delay=5

# 3. 用 Siege 起 5 个并发用户，请求耗时 5 秒，请求间随机延迟 0-2 秒
siege -c5 -d2 -v -H "Authorization: Bearer $ACCESS_TOKEN" \
  https://$MINIKUBE_HOST:30443/product-composite/1?delay=5

# 4. 另开终端看 product 服务日志
kubectl logs -f --tail=0 -l app.kubernetes.io/name=product

# 5. 另开窗口重启 product deployment
kubectl rollout restart deploy/product
```

- 重启会**先起新 Pod 再关旧 Pod**，因此 Siege 的请求**不应受影响**；关键是旧 Pod 开始关闭时正在处理的那几个请求——**若优雅停机正常，活跃请求不会失败**
- 期望 Siege 输出**全部 200 (OK)**

> [!info] 建议复习原书图表：第 893 页 - 图 16.7
> 已停止的 product Pod 日志末尾显示**所有请求都被允许优雅结束**；注意两条日志之间的时间差（示例为 4 秒），说明停机流程**确实等待了**最后一个请求完成。

**测试二：请求耗时 15 秒（> 等待期）**

```bash
siege -c5 -d5 -v -H "Authorization: Bearer $ACCESS_TOKEN" \
  https://$MINIKUBE_HOST:30443/product-composite/1?delay=15
kubectl logs -f --tail=0 -l app.kubernetes.io/name=product
kubectl rollout restart deploy/product
```

> [!info] 建议复习原书图表：第 894 页 - 图 16.8 / 16.9
> 16.8 日志中出现 **`Graceful shutdown aborted with one or more requests still active`**，表示至少一个请求未被允许完成；16.9 Siege 输出中出现**一个或几个 500 (Internal Server Error)**——证明超过配置的等待时间后，剩余的长耗时请求被**中止**。

**收尾**：

```bash
# 1. Ctrl+C 停掉 Siege
# 2. 回滚 Helm release，去掉调大的超时
helm rollback hands-on-dev-env -n hands-on –wait
# 3. 同时把 dev-env/values.yaml 中的超时设置删掉
# 4. 验证回滚后配置正常
HOST=$MINIKUBE_HOST PORT=30443 USE_K8S=true ./test-em-all.bash
```

> [!tip] `helm rollback` 也可用于回滚失败的升级。

**查看探针输出**：

```bash
kubectl exec -it deploy/product -- curl localhost/actuator/health/liveness -s | jq .
kubectl exec -it deploy/product -- curl localhost/actuator/health/readiness -s | jq .
```

> [!info] 建议复习原书图表：第 895-896 页 - 图 16.10 / 16.11
> 16.10 liveness 响应很简洁；16.11 readiness 响应更丰富——可见 product 的**就绪状态取决于它对 MongoDB 与 RabbitMQ 的访问**（因为我们把 readiness health group 配成包含 rabbit、db、mongo）。

**清理**：

```bash
kubectl delete namespace hands-on      # 递归删除 Namespace 内所有资源（含 Helm 安装信息）
```

> 若只想卸载 `helm install` 安装的东西，可用 `helm uninstall hands-on-dev-env`。

#### 16.7 Deploying to Kubernetes for staging and production（p897）

**staging 环境**用于在发布到生产前的最后一步做 **QA** 与 **UAT**；为验证非功能需求（性能、健壮性、可伸缩性、弹性），它应被配置得**尽可能与生产一致**。

相比 dev/test，需要这些改变：

| 项 | 生产/预发做法 |
|---|---|
| **资源管理器放在集群外** | 技术上可用 **StatefulSet + PersistentVolume** 在 K8s 上跑有状态容器，但作者**写作时建议不要**——有状态容器支持较新且未经验证。建议用**本地既有**或**云上托管**的数据库/队列服务，让 K8s 专注于它最擅长的**无状态容器**。本书为模拟生产，用已有的 Docker Compose 文件把 **MySQL / MongoDB / RabbitMQ 跑在 K8s 之外的普通 Docker 容器**里 |
| **Lockdown** | 安全起见需收紧 actuator 端点与日志级别；对外暴露的端点也需安全审视（例如生产环境**应锁死** config server 访问，本书为方便仍保持暴露） |
| **镜像 tag 必须指定** | 以便追踪部署的微服务版本 |
| **扩容资源** | 为高可用与更高负载，每个 deployment 至少 **2 个 Pod**，并可能提高单 Pod 的内存/CPU 上限。本书为避免 Minikube 内存耗尽，**仍保持每 Deployment 1 个 Pod**，但提高生产环境的最大内存 |
| **搭建生产级 K8s 集群** | 超出本书范围；可行的话建议用主流云厂商的**托管 K8s 服务**。本书仍部署到本地 Minikube |

> [!info] 建议复习原书图表：第 898 页 - 图 16.12
> 资源管理器部署在 Kubernetes 之外（普通 Docker 容器）。

> [!note] 这不是生产环境考虑事项的完整清单，只是个好的起点。

##### 16.7.1 Changes in the source code（p899）

- config-repo 中新增名为 **`prod`** 的 Spring profile：`spring.config.activate.on-profile: prod`
- 在 prod profile 中添加：
  - **资源管理器的 URL**（它们作为普通 Docker 容器运行）：

```yaml
spring.rabbitmq.host: 172.17.0.1
spring.data.mongodb.host: 172.17.0.1
spring.datasource.url: jdbc:mysql://172.17.0.1:3306/review-db
```

  - **日志级别**设为 warning 及以上（error / fatal）：`logging.level.root: WARN`
  - **只暴露必需**的 actuator 端点：供探针用的 `health`、`info`，以及测试脚本用的 `circuitbreakerevents`

```yaml
management.endpoints.web.exposure.include: health,info,circuitbreakerevents
```

> [!note] 为什么是 `172.17.0.1`？
> 这是 **Minikube 实例中 Docker 引擎**的地址，也是用 Minikube 创建 Docker 引擎时的默认 IP（**至少 Minikube 1.18 及之前**如此）。
> 业界正在为「容器访问其所在 Docker 宿主」建立**标准 DNS 名**，但写作本章时尚未完成。

##### 16.7.2 Deploying to Kubernetes（p900）

```bash
# 1. 在 K8s 外用 Docker Compose 启动 MySQL / MongoDB / RabbitMQ
eval $(minikube docker-env)
docker-compose up -d mongodb mysql rabbitmq

# 2. 给已有镜像打 v1 tag
docker tag hands-on/auth-server hands-on/auth-server:v1
docker tag hands-on/config-server hands-on/config-server:v1
docker tag hands-on/gateway hands-on/gateway:v1
docker tag hands-on/product-composite-service hands-on/product-composite-service:v1
docker tag hands-on/product-service hands-on/product-service:v1
docker tag hands-on/recommendation-service hands-on/recommendation-service:v1
docker tag hands-on/review-service hands-on/review-service:v1

# 3. 用 Helm 部署 prod-env
helm install hands-on-prod-env kubernetes/helm/environments/prod-env \
  -n hands-on --create-namespace

# 4. 等待就绪
kubectl wait --timeout=600s --for=condition=ready pod --all

# 5. 查看使用的镜像
kubectl get pods -o json | jq .items[].spec.containers[].image
```

> [!info] 建议复习原书图表：第 901 页 - 图 16.13
> 镜像版本为 **v1**；且 **MySQL / MongoDB / RabbitMQ 的 Pod 不见了**——它们可用 `docker-compose ps` 看到。

> [!note] 真实生产还应改 `imagePullPolicy`
> 应把 `Never` 改为 **`IfNotPresent`** 以便从 Docker registry 拉取镜像；但本书是部署到 Minikube（镜像是手工构建并打 tag 的），所以不改。

6. 跑测试脚本验证模拟生产环境：

```bash
CONFIG_SERVER_USR=prod-usr \
CONFIG_SERVER_PWD=prod-pwd \
HOST=$MINIKUBE_HOST PORT=30443 USE_K8S=true ./test-em-all.bash
```

##### 16.7.3 Cleaning up（p902）

```bash
kubectl delete namespace hands-on     # 递归删除 Namespace 内所有 K8s 资源
eval $(minikube docker-env)
docker-compose down                   # 停掉 MySQL / MongoDB / RabbitMQ
```

#### 16.8 Summary（p902）

- 用 **Helm** 把微服务部署到 K8s：可复用模板放在 **common chart**，微服务特有值放在**各自的 chart**，顶层 **parent chart** 描述 dev/test 与 stage/prod 环境如何部署
- 利用 **Spring Boot 特性**简化 K8s 部署：**优雅停机**让滚动升级时活跃请求得以完成；**liveness/readiness 探针**便于声明「感知外部资源可用性」的探针
- 为部署到 K8s，必须用 K8s 内置发现服务替换 **Netflix Eureka**——**Java 源码零改动**，只改构建依赖与部分配置

> [!question] 引出下一章
> 进一步用 K8s 特性**减少需要部署的支撑服务**：用 **ConfigMap/Secret 取代 Spring Cloud Config Server**，用 **K8s Ingress 取代 Spring Cloud Gateway**，并用 **cert-manager** 自动供应与轮换证书。

#### 16.9 Questions（p903）

1. **为什么部署到 Kubernetes 时要移除 Eureka 服务器？**
   → K8s 自带基于 **Service 对象 + kube-proxy** 的发现服务，再部署一个独立的发现服务（Eureka）是重复的；而且它还要求客户端引入 **Spring Cloud LoadBalancer** 之类的库
2. **用什么替换了 Eureka？微服务源码受何影响？**
   → 替换为 **Kubernetes Service 对象 + kube-proxy**。Java 源码**几乎不受影响**（只改了构建依赖与配置，少数测试类删掉一个不再需要的属性）；端口改为默认 **80** 使服务间地址（如 `http://product`）保持不变；gateway 路由从 `lb://product-composite` 改为 `http://product-composite`
3. **liveness 与 readiness 探针的作用？**
   → liveness 告诉 K8s Pod **是否需要被替换**（失败则重启）；readiness 告诉 K8s Pod **是否已准备好接收请求**（未就绪则不再转发请求给它）
4. **Spring Boot 优雅停机有什么用？**
   → 停机时**不再接受新请求**并等待一段可配置时间（本书 10 秒）让**活跃请求完成**，避免缩容或滚动升级时影响正常客户端请求；超过等待期的请求会被中止
5. **这段 Helm 模板指令的作用？**
   ```gotemplate
   {{- $common := dict "Values" .Values.common -}}
   {{- $noCommon := omit .Values "common" -}}
   {{- $overrides := dict "Values" $noCommon -}}
   {{- $noValues := omit . "Values" -}}
   {{- with merge $noValues $overrides $common -}}
   ```
   → 实现**「用组件自身 values 覆盖 common chart 默认值」**的机制：`$common` 是 common 默认值，`$overrides` 是组件自身（除 common 外）的值，`$noValues` 是除 Values 外的其他内置对象；`merge` 时 **`$overrides` 优先于 `$common`** 从而覆盖；`with` 把作用域切到合并后的字典
6. **下面这个 named template 为什么会失败？**
   ```gotemplate
   {{- define "common.secrets" -}}
   {{- range $secretName, $secretMap := .Values.secrets }}
   ...
       helm.sh/chart: {{ include "common.chart" $ }}   ← 若写成 "." 就错了
   ```
   → 关键在 **`range` 改变了当前作用域**：在 `range` 内部，`.` 不再指向根上下文，因此 `{{ include "common.chart" . }}` 会取不到 Chart 信息（必须改用 **`$`**，如书中正确写法 `{{ include "common.chart" $ }}` 与 `{{ $.Release.Service }}`）。另外若缺少分隔多个文档的 `---`，多个 Secret manifest 也会被当成一个文档而失败
7. **下面这两个 manifest 为什么不能配合工作？**
   ```yaml
   # Service 的 selector 用的是 app.kubernetes.io/pod-name: review
   # 而 Deployment 给 Pod 打的是 app.kubernetes.io/name: review
   ```
   → **label 不匹配**：Service 的 `selector` 用 `app.kubernetes.io/pod-name: review`，而 Deployment 的 Pod 模板只带了 `app.kubernetes.io/name: review` → Service **选不到任何 Pod**，请求无处转发。两边必须用**同一个 label**
8. **图 16.14「What is going on here?」在问什么？**
   → 这是一道开放题，要求读者根据截图（p904，图 16.14）自行判断当时发生了什么；需对照原书该截图作答——**语料中未收录该图的具体内容，此处如实标注**

### 第 17 章 Implementing Kubernetes Features to Simplify the System Landscape（p905）

> [!abstract] 本章主线
> 上一章用 K8s 内置发现服务换掉了 **Eureka**，本章继续**用平台能力替换自部署的支撑服务**，把系统景观做得更轻：
>
> | 被替换的支撑服务 | 替换为 |
> |---|---|
> | **Spring Cloud Config Server** | Kubernetes **ConfigMap + Secret** |
> | **Spring Cloud Gateway** | Kubernetes **Ingress** 对象（由 Ingress controller 充当 edge server） |
> | 手工配置的 TLS 证书 | **cert-manager** 自动创建、供应与**轮换**证书 |
>
> 最后再用 **Docker Compose** 跑一遍 `test-em-all.bash`，证明微服务源码**没有被 Kubernetes 锁死**（vendor lock-in）。

本章主题（p905-906）：

| # | 主题 |
|---|---|
| 1 | 用 K8s ConfigMap/Secret 替换 Spring Cloud Config Server |
| 2 | 用 K8s Ingress 替换 Spring Cloud Gateway |
| 3 | 用 cert-manager 自动供应证书 |
| 4 | 在 K8s 上部署并测试系统景观 |
| 5 | 用 Docker Compose 部署并测试，确保源码不锁定在 K8s |

#### 17.1 Technical requirements（p906）

- 工具安装见第 21 章（macOS）/ 第 22 章（Windows）
- 源码目录：`$BOOK_HOME/Chapter17`
- 想看「替换 Config Server / Gateway + 用 cert-manager 改了什么」，diff 比对 `$BOOK_HOME/Chapter16` 与 `$BOOK_HOME/Chapter17`

#### 17.2 Replacing the Spring Cloud Config Server（p908）

**为什么要换**：

| Spring Cloud Config Server 的优点 | 缺点 |
|---|---|
| 集中存放全部配置、可用 Git 做版本控制、敏感信息可落盘加密 | 作为 Java/Spring 应用**内存开销不小**，且**启动开销显著** |

> [!warning] 集成测试场景下的痛点
> 跑 `test-em-all.bash` 这类自动化集成测试时，**所有微服务同时启动**，且其他微服务**必须等 config server 就绪**才能启动 → 造成**显著延迟**。改用 K8s ConfigMap/Secret 后该延迟消失，集成测试跑得更快。

结论：**平台不提供类似能力时用 Spring Cloud Config Server；部署到 K8s 时，用 ConfigMap/Secret 更好**——启动更快、更省内存、少一个支撑服务。

> [!info] 建议复习原书图表：第 908 页 - 图 17.1
> 用 Kubernetes 内置的 ConfigMaps 与 Secrets 替换 Spring Cloud Config Server。

> [!tip] 替换原则
> 必须以「**不影响微服务源码**」的方式替换，从而避免对 K8s 的不必要锁定。

##### 17.2.1 Changes required to replace the Spring Cloud Config Server（p908）

> [!note] 特别强调：**只改配置，Java 源码零改动！**

| # | 改动 |
|---|---|
| 1 | 删除 `spring-cloud/config-server` 项目，并从 `settings.gradle` 中移除 |
| 2 | 删除 config server 的 Helm chart |
| 3 | 从 `test-em-all.bash` 中删除 config server 相关测试 |
| 4 | 从所有微服务移除：`spring-cloud-starter-config` 依赖；各项目 `src/main/resources/application.yml`（用于连接 config server 的那个）；集成测试中的 `spring.cloud.config.enabled=false` |
| 5 | config-repo 配置文件：移除含**敏感信息**的属性（MongoDB / MySQL / RabbitMQ 凭证、edge server TLS 证书口令）→ 改由 **K8s Secret** 处理；并移除 edge server 中到 config server API 的路由 |
| 6 | `kubernetes/helm/components` 下各 chart：新增 `config-repo` 文件夹，用**软链接**指向公共 config-repo 中所需文件（公共 `application.yaml` + 各微服务自己的配置文件）；`values.yaml` 更新——① 用环境变量指定要加载哪些配置文件；② 声明 ConfigMap 挂载到容器内的 `/config-repo`；③ 新增基于 `common.configmap_from_file` 的模板来创建 ConfigMap |
| 7 | `kubernetes/helm/environments`：移除对 config server chart 的依赖；`values.yaml` 中把 config server 及其客户端的 Secret **换成资源管理器**（MongoDB / MySQL / RabbitMQ）及其客户端的 Secret；并为每个组件分配其所需的 Secret |

Spring 属性示例（product 微服务用环境变量指明配置文件位置）：

```bash
SPRING_CONFIG_LOCATION: file:/config-repo/application.yml,file:/config-repo/product.yml
```

ConfigMap 挂载声明：

```yaml
configmap:
  enabled: true
  volumeMounts:
    mountPath: /config-repo
```

资源管理器 Secret 示例：

```yaml
  rabbitmq-zipkin-credentials:
    RABBIT_USER: rabbit-user-dev
    RABBIT_PASSWORD: rabbit-pwd-dev
  mongodb-credentials:
    SPRING_DATA_MONGODB_AUTHENTICATION_DATABASE: admin
    SPRING_DATA_MONGODB_USERNAME: mongodb-user-dev
    SPRING_DATA_MONGODB_PASSWORD: mongodb-pwd-dev
```

> [!warning] values.yaml 含敏感信息
> 必须安全保存；若无法安全保存，就把敏感信息从文件中移除，改为**执行 `helm install` 时提供**。

分配 Secret 给组件（product 同时需要 MongoDB 与 RabbitMQ）：

```yaml
product:
  envFromSecretRefs:
    - rabbitmq-credentials
    - mongodb-credentials
```

最终渲染出的 product Deployment（节选，省略未受影响部分）：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: product
spec:
  template:
    spec:
      containers:
        - name: product
          env:
          - name: SPRING_CONFIG_LOCATION
            value: file:/config-repo/application.yml,file:/config-repo/product.yml
          - name: SPRING_PROFILES_ACTIVE
            value: docker
          envFrom:
          - secretRef:
              name: rabbitmq-credentials
          - secretRef:
              name: mongodb-credentials
          volumeMounts:
          - name: product
            mountPath: /config-repo
      volumes:
        - name: product
          configMap:
            name: product
```

> Secret 会以**环境变量**形式映射进每个 Pod。

**自己渲染某个组件的 manifest**：用 `helm template` 时必须**额外加上环境 chart 中适用于该组件的值**。以 product 为例，dev-env 的 values 里有：

```yaml
product:
  envFromSecretRefs:
    - rabbitmq-credentials
    - mongodb-credentials
```

> [!note] 环境 chart 是组件 chart 的 **parent**
> 因此把这些值直接应用到组件 chart 时，要**去掉组件 chart 的名字**（即去掉 `product:` 这一层）。

YAML 数组可用 `--set` 以花括号列举元素的形式给出：

```bash
helm template kubernetes/helm/components/product \
  --set envFromSecretRefs= \
    "{rabbitmq-credentials, mongodb-credentials}"
```

> 渲染结果包含 product 微服务的 **ConfigMap、Service、Deployment** 等 manifest。（也有 `--values` 标志可在执行时附加一个 values.yaml 文件。）

#### 17.3 Replacing the Spring Cloud Gateway（p913）

**权衡**：

| 对比项 | Spring Cloud Gateway | Kubernetes Ingress |
|---|---|---|
| 路由功能 | **更丰富** | 较弱 |
| 部署成本 | 需额外部署一个服务 | **属于 K8s 平台，无需额外部署** |
| 扩展 | — | 可用 **cert-manager** 自动供应证书 |
| 认证 | 曾用于要求有效 **OAuth 2.0/OIDC access token** 才能访问（第 11 章） | **通常不支持**；某些 Ingress controller 实现可能支持 |

- 第 10 章加在 gateway 上的 **composite health check**，可由各微服务 Deployment manifest 中的 **liveness/readiness 探针**取代
- 同样地：**平台不提供类似能力时用 Spring Cloud Gateway；部署到 K8s 时，用 Ingress 更好**
- 本章把「校验请求是否含有效 access token」的职责**委托给 product-composite 微服务**；下一章的 **service mesh** 会给出**完全支持校验 JWT access token** 的 Ingress 替代实现

> [!note] 项目并未删除
> 本章后面 "Verifying that the microservices work without Kubernetes" 仍要用 **Spring Cloud Gateway + Docker Compose**。

> [!info] 建议复习原书图表：第 914 页 - 图 17.2
> 部署到 Kubernetes 时，Spring Cloud Gateway 从系统景观中移除，由 K8s 内置 Ingress controller 取代。

##### 17.3.1 Changes required to replace the Spring Cloud Gateway（p914）

> [!note] 同样：**只改配置，Java 源码零改动！**

| # | 改动 |
|---|---|
| 1 | 删除 Spring Cloud Gateway 的 Helm chart |
| 2 | 在 common chart 中新增 **Ingress manifest 的 named template** 与若干默认值 |
| 3 | 在 dev-env / prod-env 环境 chart 中新增 `ingress.yml` 模板（基于 common 的 named template） |
| 4 | 在各环境 chart 的 `values.yaml` 中指定 **hostname** 与**实际路由路径** |

`kubernetes/helm/common/templates/_ingress.yaml`：

```yaml
{{- define "common.ingress" -}}
{{- $common := dict "Values" .Values.common -}}
{{- $noCommon := omit .Values "common" -}}
{{- $overrides := dict "Values" $noCommon -}}
{{- $noValues := omit . "Values" -}}
{{- with merge $noValues $overrides $common -}}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ include "common.fullname" . }}
  labels:
    app.kubernetes.io/name: {{ include "common.name" . }}
    helm.sh/chart: {{ include "common.chart" . }}
    app.kubernetes.io/managed-by: {{ .Release.Service }}
{{- with .Values.ingress.annotations }}
  annotations:
{{ toYaml . | indent 4 }}
{{- end }}
spec:
  tls:
    - hosts:
        - {{ .Values.ingress.host | quote }}
      secretName: {{ .Values.ingress.tls.secretName }}
  rules:
    - host: {{ .Values.ingress.host | quote }}
      http:
        paths:
        {{- range .Values.ingress.paths }}
          - path: {{ .path }}
            pathType: Prefix
            backend:
              service:
                name: {{ .service }}
                port:
                  name: http
        {{- end }}
{{- end }}
{{- end -}}
```

| 部分 | 说明 |
|---|---|
| `apiVersion` / `kind` | `networking.k8s.io/v1` + `Ingress` |
| 覆盖机制 | 与 Deployment / Service 模板**相同**的 merge 写法 |
| `annotations` | 新增部分：可通过 `ingress.annotations` 添加注解（如 cert-manager 的 issuer） |
| `spec.tls` | 声明 Ingress **只接受 HTTPS**；主机名由 `ingress.host` 指定；服务 HTTPS 用的证书存放在由 `ingress.tls.secretName` 命名的 Secret 中 |
| `spec.rules` | 路由规则：先是与 tls 段**相同的 hostname**，再由 `ingress.paths` 填充路由列表；每项含 **path** 与**目标 service 名**；每个 service 的**端口名需为 `http`** |

common chart 的 Ingress 默认值：

```yaml
ingress:
  annotations:
    cert-manager.io/issuer: selfsigned
  tls:
    secretName: tls-certificate
```

- 注解 `cert-manager.io/issuer: selfsigned` 表示**由 cert-manager 使用名为 `selfsigned` 的 issuer** 管理该 Ingress 所需证书
- 证书存放的 Secret 默认名为 **`tls-certificate`**

环境 chart 中的模板与路由配置：

```yaml
{{- template "common.ingress" . -}}
```

```yaml
ingress:
  host: minikube.me
  paths:
    - path: /oauth2
      service: auth-server
    - path: /login
      service: auth-server
    - path: /error
      service: auth-server
    - path: /product-composite
      service: product-composite
    - path: /actuator/health
      service: product-composite
    - path: /openapi
      service: product-composite
    - path: /webjars
      service: product-composite
```

- hostname 用 **`minikube.me`**；**3 条**路由指向 auth-server，其余指向 product-composite
- 由于 Ingress 模板只被环境 chart 使用，需渲染环境 chart 才能看到 Ingress manifest：

```bash
helm template kubernetes/helm/environments/dev-env
```

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: RELEASE-NAME-dev-env
  labels:
    app.kubernetes.io/name: dev-env
    helm.sh/chart: dev-env-1.0.0
    app.kubernetes.io/managed-by: Helm
  annotations:
    cert-manager.io/issuer: selfsigned
spec:
  tls:
    - hosts:
        - "minikube.me"
      secretName: tls-certificate
  rules:
    - host: "minikube.me"
      http:
        paths:
          - path: /oauth2
            pathType: Prefix
            backend:
              service:
                name: auth-server
                port:
                  name: http
          - path: /product-composite
            pathType: Prefix
            backend:
              service:
                name: product-composite
                port:
                  name: http
          - path: /actuator/health
            pathType: Prefix
            backend:
              service:
                name: product-composite
                port:
                  name: http
```

> 我们稍后会把主机名 `minikube.me` 注册到本地 `/etc/hosts` 文件。

#### 17.4 Automating certificate provisioning（p918）

**cert-manager**（https://cert-manager.io/docs/）是 K8s 的证书管理 controller，可自动完成证书的**创建、供应与轮换**。支持的证书来源：

| 来源 | 说明 |
|---|---|
| **ACME 服务器**（RFC8555，如 **Let's Encrypt**，https://letsencrypt.org） | 生产常用 |
| **HashiCorp Vault PKI Secrets Engine** | https://www.vaultproject.io/docs/secrets/pki |
| **自签证书**（由 cert-manager 自己签发） | **本书采用**——不需要与外部资源通信，非常适合开发 |

完整 issuer 清单：https://cert-manager.io/docs/configuration/

> [!warning] 生产环境通常需要 Let's Encrypt 这类 issuer
> 只有它签发的证书才会被 API 客户端（浏览器、外部系统）信任。

安装后**至少要注册一个 issuer**，可以是 **namespace 级**或**集群级**；本书用注册在已有 namespace **`hands-on`** 中的**本地 issuer**。

环境 chart（dev-env / prod-env）负责注册 issuer，两者都用 **selfsigned**。common chart 新增 named template `_issuer.yaml`：

```yaml
{{- define "common.issuer" -}}
apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: selfsigned
spec:
  selfSigned: {}
{{- end -}}
```

- `apiVersion` / `kind` 表明这是 cert-manager 定义的 issuer；名字设为 **`selfsigned`**——正与 Ingress 注解 `cert-manager.io/issuer: selfsigned` 对应

环境 chart 中应用该模板（不接受任何配置）：

```yaml
{{- template "common.issuer" . -}}
```

**cert-manager 的工作方式**：它监听带有 `cert-manager.io/issuer` 注解的 **Ingress 对象**的注册，一旦出现就用注解值所引用的 issuer 签发证书，并把证书存入由 Ingress 对象指定名称的 Secret（本书为 **`tls-certificate`**）。同时会创建一个**同名的 Certificate 对象**，保存「何时该续期」等管理信息。

> cert-manager 还带来一组 **CRD**（Custom Resource Definitions），如上面介绍的 `Issuer` 对象——CRD 用于**扩展 Kubernetes API**（往 API 里加新对象）。安装时的 `--set installCRDs=true` 确保这些对象定义被装上。

#### 17.5 Testing with Kubernetes ConfigMaps, Secrets, Ingress, and the cert-manager（p920）

> [!info] 建议复习原书图表：第 920 页 - 图 17.3
> 外部 API 仍由 HTTPS 保护，但这次是 **Ingress controller** 使用 **cert-manager 供应的证书**来保护外部 API。

**端口说明**：

| 平台 | Ingress controller 暴露位置 |
|---|---|
| macOS | Minikube 实例的默认 HTTPS 端口 **443** |
| Windows（WSL 2） | Minikube 作为 Docker 容器运行，经 **localhost** 通信；创建实例时已配置把 localhost 的 **8443** 转发到 Minikube 实例的 **443** |

> [!question] Ingress controller 凭什么能用 443？
> NodePort 只能分配 30000 起端口，为什么它能用标准 HTTPS 端口 443？
> **答案**：Ingress controller 由 `kube-system` namespace 中的 Deployment **`ingress-nginx-controller`** 组成，该 Deployment 用 **`hostPort`** 把**宿主（Minikube 实例）的 443 端口**映射到 Pod 中容器的 443 端口：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ingress-nginx-controller
spec:
  template:
    spec:
      containers:
        image: us.gcr.io/k8s-artifacts-prod/ingress-nginx/controller:v0.40.2
        ports:
        - containerPort: 443
          hostPort: 443
```

> [!note] 仅适用于单节点开发/测试集群
> **多节点**集群中要用**外部负载均衡器**来暴露 Ingress controller，以获得高可用与可伸缩性。

**部署与验证步骤**（p922-924）：

```bash
# 1. 安装 cert-manager（先加 Helm 仓库）
helm repo add jetstack https://charts.jetstack.io
helm repo update
helm install cert-manager jetstack/cert-manager \
  --create-namespace \
  --namespace cert-manager \
  --version v1.3.1 \
  --set installCRDs=true \
  --wait
kubectl get pods --namespace cert-manager      # 期望 3 个 Pod 就绪
```

```bash
# 2. 把 minikube.me 映射为可访问 Minikube 实例的 IP（写入 /etc/hosts）
# macOS：
sudo bash -c "echo $(minikube ip) minikube.me | tee -a /etc/hosts"
# Windows + WSL 2：
sudo bash -c "echo 127.0.0.1 minikube.me | tee -a /etc/hosts"
cat /etc/hosts    # 期望看到如 192.168.64.199 minikube.me
```

> [!warning] `/etc/hosts` 中若有多条 `minikube.me`（来自之前的尝试），需**手动删除旧的**。`sudo` 可能会要求输入口令。

```bash
# 3. 构建镜像
cd $BOOK_HOME/Chapter17
eval $(minikube docker-env)
./gradlew build && docker-compose build

# 4. 预拉取镜像
eval $(minikube docker-env)
docker pull mysql:5.7.32
docker pull mongo:4.4.2
docker pull rabbitmq:3.8.11-management
docker pull openzipkin/zipkin:2.23.2

# 5. 解析 Helm 依赖
for f in kubernetes/helm/components/*; do helm dep up $f; done
for f in kubernetes/helm/environments/*; do helm dep up $f; done

# 6. 设 hands-on 为 kubectl 默认 namespace
kubectl config set-context $(kubectl config current-context) --namespace=hands-on

# 7. 另开终端监控证书对象的创建
kubectl get certificates -w --output-watch-events

# 8. 部署
helm install hands-on-dev-env \
  kubernetes/helm/environments/dev-env \
  -n hands-on \
  --create-namespace \
  --wait
```

- 第 9 步：注意部署过程中 **cert-manager 创建证书**的事件（`kubectl get certificates` 的输出）；第 10 步用 Ctrl+C 停掉监控
- 第 11 步跑测试：

```bash
# macOS
HOST=minikube.me PORT=443 USE_K8S=true ./test-em-all.bash
# Windows + WSL 2
HOST=minikube.me PORT=8443 USE_K8S=true ./test-em-all.bash
```

> [!info] 建议复习原书图表：第 922 / 924 / 925 页 - 图 17.4 / 17.5 / 17.6
> 17.4 cert-manager namespace 中的 Pod；17.5 cert-manager 供应证书时的事件；17.6 用 dev-env chart 创建的系统景观通过测试脚本验证。

##### 17.5.1 Rotating certificates（p925）

```bash
kubectl describe cert tls-certificate
```

> [!info] 建议复习原书图表：第 925 页 - 图 17.7
> 证书有效期与续期时间：证书**有效 90 天**（Not After − Not Before），cert-manager 会在 **60 天后**尝试续期（Renewal Time − Not Before）。由于我们用的 `selfsigned` issuer **不允许任何配置**，这就是 cert-manager 的默认值：**90 天有效期 + 生命周期过了 2/3 后启动续期**。

为了**不用等 60 天**就能观察到续期，可查 Certificate 对象的 API 规范（https://cert-manager.io/docs/reference/api-docs/#cert-manager.io/v1.Certificate），用 spec 中的 **`renewBefore`** 字段指定提前多久开始续期。若想让证书**每分钟续期一次**：

```
90 天 − 1 分钟 = 90*24 小时 − 1 分钟 = 2160 小时 − 1 分钟 = 2159 小时 59 分钟
```

```bash
# 另开终端：kubectl get events -w
kubectl patch certificate tls-certificate --type=json \
  -p='[{"op": "add", "path": "/spec/renewBefore", "value": "2159h59m"}]'
```

- **1 分钟内**，`get events` 就会开始报告证书续期

> [!info] 建议复习原书图表：第 926 页 - 图 17.8
> cert-manager 轮换证书时的事件输出。

```bash
# 查看下次续期时间
kubectl get cert tls-certificate -o json | jq .status.renewalTime
# 例：2021-05-02T19:39:06Z

# 恢复默认保留时间（移除 renewBefore）
kubectl patch certificate tls-certificate --type=json \
  -p='[{"op": "remove", "path": "/spec/renewBefore"}]'
```

清理：

```bash
kubectl delete namespace hands-on
```

#### 17.6 Deploying to Kubernetes for staging and production（p927）

步骤与第 16 章同名小节一致，此处为精简版：

```bash
# 1. 在 K8s 外启动 MySQL / MongoDB / RabbitMQ
eval $(minikube docker-env)
docker-compose up -d mongodb mysql rabbitmq

# 2. 给镜像打 v1 tag
docker tag hands-on/auth-server hands-on/auth-server:v1
docker tag hands-on/product-composite-service hands-on/product-composite-service:v1
docker tag hands-on/product-service hands-on/product-service:v1
docker tag hands-on/recommendation-service hands-on/recommendation-service:v1
docker tag hands-on/review-service hands-on/review-service:v1

# 3. 部署 prod-env
helm install hands-on-prod-env \
  kubernetes/helm/environments/prod-env \
  -n hands-on --create-namespace \
  --wait

# 4. 跑测试
HOST=minikube.me PORT=443  USE_K8S=true ./test-em-all.bash    # macOS
HOST=minikube.me PORT=8443 USE_K8S=true ./test-em-all.bash    # Windows + WSL 2
```

> [!note] 注意与第 16 章的差异
> 第 16 章的打 tag 列表里还有 **config-server 与 gateway**，本章**已移除**这两个组件，因此不再给它们打 tag。

**清理**：

```bash
# 1. Ctrl+C 停掉仍在运行的 kubectl get cert -w 与 kubectl get events -w
kubectl delete namespace hands-on
eval $(minikube docker-env)
docker-compose down
```

#### 17.7 Verifying that the microservices work without Kubernetes（p928）

**为什么**：用 K8s 的 ConfigMap / Secret / Service / Ingress 能极大简化开发，但**必须确保微服务源码在功能上不依赖平台**——避免 lock-in，使将来换平台时**只需改配置，不必改源码**。

用 **Docker Compose + `test-em-all.bash`** 即可验证「不用 K8s 也能在功能上正常工作」。当然，脱离 K8s 会**失去监控、扩缩容、容器重启**等非功能特性。

Docker Compose 下的替代关系：

| Kubernetes 特性 | Docker Compose 替代方案 |
|---|---|
| **ConfigMap** | 用 volume 从宿主文件系统**直接挂载**配置文件 |
| **Secret** | 把凭证等敏感信息放在 Docker Compose 的 **`.env`** 文件 |
| **Ingress** | 用 **Spring Cloud Gateway** |
| **Service** | 把客户端使用的主机名**直接映射到容器主机名** → **没有服务发现，也无法扩缩容** |

> [!note] 非功能层面劣势明显，但可接受
> 因为 Docker Compose **只用于跑功能测试**。

##### 17.7.1 Changes in the Docker Compose files（p929）

| 改动 |
|---|
| 移除 config server 的定义 |
| 移除 config server 相关环境变量 `CONFIG_SERVER_USR` / `CONFIG_SERVER_PWD` |
| 把 `config-repo` 文件夹作为 volume 挂载到每个需要读取配置的容器 |
| 定义 `SPRING_CONFIG_LOCATION` 环境变量指向配置仓库中的配置文件 |
| 把凭证、口令、TLS 证书等敏感信息存入 Docker Compose 的 `.env` 文件 |
| 用 `.env` 中定义的变量设置访问资源管理器所需的凭证环境变量 |

product 微服务在 `docker-compose.yml` 中的配置：

```yaml
product:
  build: microservices/product-service
  image: hands-on/product-service
  environment:
    - SPRING_PROFILES_ACTIVE=docker
    - SPRING_CONFIG_LOCATION=file:/config-repo/application.yml,file:/config-repo/product.yml
    - SPRING_RABBITMQ_USERNAME=${RABBITMQ_USR}
    - SPRING_RABBITMQ_PASSWORD=${RABBITMQ_PWD}
    - SPRING_DATA_MONGODB_AUTHENTICATION_DATABASE=admin
    - SPRING_DATA_MONGODB_USERNAME=${MONGODB_USR}
    - SPRING_DATA_MONGODB_PASSWORD=${MONGODB_PWD}
  volumes:
    - $PWD/config-repo:/config-repo
```

`.env` 中对应值：

```bash
RABBITMQ_USR=rabbit-user-prod
RABBITMQ_PWD=rabbit-pwd-prod
MONGODB_USR=mongodb-user-prod
MONGODB_PWD=mongodb-pwd-prod
```

##### 17.7.2 Testing with Docker Compose（p930）

这次用 **Docker Desktop** 而非 Minikube：

```bash
# 1. 让 Docker client 改回 Docker Desktop
eval $(minikube docker-env --unset)
# 2. 为省内存可停掉 Minikube
minikube stop
# 3. 启动 Docker Desktop（若未运行）
# 4. 在 Docker Desktop 中构建镜像
docker-compose build
# 5. 用 RabbitMQ（每 topic 一个分区）跑测试
COMPOSE_FILE=docker-compose.yml ./test-em-all.bash start stop
# 7. 可选：RabbitMQ，每 topic 多分区
COMPOSE_FILE=docker-compose-partitions.yml ./test-em-all.bash start stop
# 8. 可选：Kafka，每 topic 多分区
COMPOSE_FILE=docker-compose-kafka.yml ./test-em-all.bash start stop
# 9. 需要时停掉 Docker Desktop 省内存
# 10. 恢复 Minikube 并把默认 namespace 设为 hands-on
minikube start
kubectl config set-context $(kubectl config current-context) --namespace=hands-on
# 11. 把 Docker client 重新指回 Minikube 中的 K8s 集群
eval $(minikube docker-env)
```

> [!note] 原文图表编号疑似笔误
> p931 的文字写的是 **"Figure 10.9: Verifying the functionality of the system landscape without using Kubernetes"**——本章是第 17 章，图中编号应为 **图 17.9**；"Figure 10.9" 疑为第 10 章遗留编号。

测试成功执行即证明：**微服务在没有 Kubernetes 的情况下同样能工作**。

#### 17.8 Summary（p932）

- 用 K8s 能力简化系统景观 → **减少需要开发与部署的支撑服务数量**
- ConfigMap + Secret 取代 **Spring Cloud Config Server**；Ingress 取代 **Spring Cloud Gateway**
- **cert-manager** 自动为 Ingress controller 暴露的 HTTPS 端点供应证书，免去手工且易错的工作
- 用 **Docker Compose** 部署并跑 `test-em-all.bash`，验证源码**未被 K8s 锁定**

> [!question] 引出下一章
> 下一章引入 **service mesh** 概念，学习用 **Istio** 提升可观测性、安全性、弹性与路由能力。

#### 17.9 Questions（p932）

1. **Spring Cloud Config Server 是如何被 K8s 资源替换的？**
   → 用 **ConfigMap** 存放非敏感配置（各 chart 的 `config-repo` 经软链接共享公共 `application.yml` 与服务自己的 yml，挂载到容器 `/config-repo`，并用 `SPRING_CONFIG_LOCATION` 指明加载哪些文件）；用 **Secret** 存放敏感信息（经 `envFromSecretRefs` 映射为环境变量）。**Java 源码零改动**，只改构建依赖与配置
2. **Spring Cloud Gateway 是如何被 K8s 资源替换的？**
   → 用 **Kubernetes Ingress 对象**（由 Ingress controller 充当 edge server），在 common chart 新增 `common.ingress` named template，环境 chart 提供 `ingress.host` 与 `ingress.paths`；HTTPS 证书由 **cert-manager** 自动供应；access token 校验职责**下移到 product-composite**；gateway 的 composite health check 由各微服务的 **liveness/readiness 探针**取代
3. **要让 cert-manager 自动为 Ingress 供应证书，需要什么？**
   → ① 安装 cert-manager（含 `--set installCRDs=true`）；② 注册至少一个 **Issuer**（本书为 namespace 级的 `selfsigned`）；③ 在 Ingress 上加注解 **`cert-manager.io/issuer: selfsigned`** 并在 `spec.tls.secretName` 指定存放证书的 Secret 名（本书 `tls-certificate`）
4. **如何查看与修改证书的保留时间？**
   → 查看：`kubectl describe cert tls-certificate`（显示 Not Before / Not After / Renewal Time）；也可用 `kubectl get cert tls-certificate -o json | jq .status.renewalTime` 看下次续期时间。修改：给 Certificate 的 spec 打补丁加 **`renewBefore`**（如 `2159h59m` 实现每分钟续期）；移除则用 `op: remove`
5. **真正的证书存放在哪里？**
   → 存放在 **Kubernetes Secret** 中，名称为 Ingress 的 `spec.tls.secretName`（本书为 **`tls-certificate`**）；同名的 **Certificate 对象**只保存管理信息（如续期时间）
6. **为什么要用 Docker Compose 跑测试？**
   → 验证微服务源码**在功能上没有被 Kubernetes 锁定**（避免 vendor lock-in）：换平台时只需改配置而非源码。代价是会失去 K8s 提供的监控、扩缩容、容器重启等**非功能**能力

### 第 18 章 Using a Service Mesh to Improve Observability and Management（p933）

> [!abstract] 本章主线
> 引入 **service mesh** 概念与开源实现 **Istio**，用它在 **安全、策略执行、弹性、流量管理** 四个方面处理微服务景观的挑战，并提供**可观测性**（可视化服务之间的流量）。
> service mesh 与 Spring Cloud / Kubernetes 的能力有部分重叠，但**更多是互补**。

本章主题（p933）：

| # | 主题 |
|---|---|
| 1 | service mesh 概念与 Istio 简介 |
| 2 | 在 Kubernetes 中部署 Istio |
| 3 | 创建、观测与保护 service mesh |
| 4 | 确保 service mesh 具备弹性 |
| 5 | 执行零停机更新 |
| 6 | 用 Docker Compose 测试，确保源码不锁定在 Kubernetes 或 Istio |

#### 18.1 Technical requirements（p934）

- 工具安装见第 21 章（macOS）/ 第 22 章（Windows）
- 源码目录：`$BOOK_HOME/Chapter18`
- 想看「用 Istio 创建 service mesh 改了什么」，diff 比对 `$BOOK_HOME/Chapter17` 与 `$BOOK_HOME/Chapter18`

#### 18.2 Introducing service meshes using Istio（p934）

**定义**：service mesh 是一个**基础设施层**，用于**控制与观察服务之间的通信**。其能力（可观测性、安全、策略执行、弹性、流量管理）通过**控制与监控 service mesh 内部的所有通信**来实现。

**核心组成**：

| 组成 | 说明 |
|---|---|
| **proxy（代理）** | 核心组件，**注入**到每个要加入 mesh 的微服务中；微服务**所有进出流量**都被配置为经过它的代理；代理由控制平面通过 API **在运行时配置**，同时也通过这些 API 向控制平面**上报遥测数据** |
| **control plane（控制平面）** | 读取我们声明的期望状态（Istio 对象），向数据平面的代理下发指令；并收集遥测数据用于可视化 |
| **data plane（数据平面）** | 由各代理组件 + 处理外部流量的 **ingress gateway** 与 **egress gateway** 组成；gateway 组件也通过代理与控制平面通信 |

> [!info] 建议复习原书图表：第 935 页 - 图 18.1
> service mesh 的控制平面与数据平面总览。

**历史**：首个公开可用的 service mesh 实现是 Buoyant 的 **Linkerd**（https://linkerd.io，源自 Twitter 的 Finagle 项目），2016 年发布；一年后（2017 年）IBM、Google、Lyft 发起 **Istio**（https://istio.io）。更多实现见 CNCF landscape 的 service mesh 分类：https://landscape.cncf.io/card-mode?category=service-mesh&grouping=category

##### 18.2.1 Introducing Istio（p935）

- 用 Istio 的 CLI 工具 **`istioctl`** 安装到 Minikube 单节点集群；其他安装方式见 https://istio.io/docs/setup
- 部署到 K8s 时，大多数组件位于独立 Namespace **`istio-system`**，本书配置下会有这些 Deployment：

| Deployment | 说明 |
|---|---|
| **`istiod`** | 运行**整个控制平面**的守护进程 |
| **`istio-ingressgateway`** / **`istio-egressgateway`** | Istio 的 ingress / egress gateway，属于**数据平面** |
| 集成组件 | 见下表 |

**集成的开源组件**：

| 组件 | 作用 |
|---|---|
| **Kiali** | 为 service mesh 提供可观测性，可视化 mesh 中发生了什么（https://www.kiali.io） |
| **Tracing（Jaeger）** | 处理与可视化**分布式追踪**信息（Jaeger 或 Zipkin，本书用 **Jaeger**；https://www.jaegertracing.io） |
| **Prometheus** | 时序数据（如性能指标）的采集与存储（https://prometheus.io） |
| **Grafana** | 可视化 Prometheus 收集的性能指标等时序数据（https://grafana.com） |

更多集成：https://istio.io/latest/docs/ops/integrations/

> [!tip] Istio 控制平面的演进——一个关于「细粒度微服务」的教训（p936 边栏）
> 直到 **v1.4**，控制平面还是**一组协作的微服务**；从 **v1.5** 起被**合并成单个二进制**由 `istiod` 运行 → 安装与运行时配置更简单，**启动时间、资源占用、响应速度**都得到改善。

**唯一部署在 `istio-system` 之外的组件**是注入到各微服务中的**代理**，它基于 Lyft 的 **Envoy proxy**（https://www.envoyproxy.io）。

> [!info] 建议复习原书图表：第 937 页 - 图 18.2
> Istio 控制平面与数据平面的运行时组件总览。

##### 18.2.2 Injecting Istio proxies into microservices（p937）

前面各章微服务在 K8s 中是 **Pod 内单容器**；要加入 Istio mesh，需要**往 Pod 里再加一个容器**跑 Istio 代理。

> 为支持主容器而加入 Pod 的容器称为 **sidecar**（边车）。

> [!info] 建议复习原书图表：第 938 页 - 图 18.3
> Istio 代理作为 sidecar 注入示例 Pod A；Pod 内的主容器 Container A 被配置为**所有流量都经由 Istio 代理**。

**两种注入方式**：

| 方式 | 做法 |
|---|---|
| **自动注入** | 给 Namespace 打 label **`istio-injection: enabled`**；若 Namespace 内某些 Pod 要排除，给它们加注解 **`sidecar.istio.io/inject: "false"`** |
| **手动注入** | 用 `istioctl kube-inject` |

```bash
kubectl get deployment sample-deployment -o yaml | istioctl kube-inject -f - | kubectl apply -f -
```

三步拆解：

1. `kubectl get deployment ... -o yaml`：从 API server 取名为 `sample-deployment` 的当前定义（YAML 格式）
2. `istioctl kube-inject -f -`：读取该定义，为该 Deployment 管理的 Pod **添加一个 Istio 代理容器**，并**更新已有容器的配置**使进出流量都走代理；返回更新后的 Deployment 定义
3. `kubectl apply -f -`：应用更新后的配置 → 触发 Pod 升级

**本书采用自动注入**，通过以下 Namespace 定义实现：

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: hands-on
  labels:
    istio-injection: enabled
```

> [!warning] MySQL / MongoDB / RabbitMQ 要排除在 mesh 之外
> 写作时 Istio 还不能完全代理它们，因此在其 Helm chart 的 `values.yaml` 中加注解排除：
> ```yaml
> annotations:
>   sidecar.istio.io/inject: "false"
> ```

##### 18.2.3 Introducing Istio API objects（p940）

Istio 自带一组 **CRD**（Custom Resource Definitions）用于扩展 K8s API。本书用到的对象：

| 对象 | 作用 | 本书用法 |
|---|---|---|
| **Gateway** | 配置进出 service mesh 的流量如何处理；**依赖 VirtualService** 把入站流量路由到 K8s Service | 接受以 `minikube.me` 结尾的 DNS 名的入站 HTTPS 流量；**取代上一章的 Ingress 对象** |
| **VirtualService** | 定义 mesh 内的**路由规则** | 描述从 Istio gateway 到 K8s Service 的路由、服务间路由；也可用于**注入故障与延迟**以测试可靠性与弹性 |
| **DestinationRule** | 定义被 VirtualService 路由到某个特定服务（destination）后的**策略与规则** | 设置**加密策略**以加密内部 HTTP 流量；定义**服务子集（subset）**描述服务的可用版本（用于零停机 blue/green 部署） |
| **PeerAuthentication** | 控制 mesh 内**服务到服务**的认证 | Istio 可自动供应 **mTLS**（双向 TLS）做传输认证（客户端用 Istio 提供的客户端证书自证身份）；为让 K8s 能用**明文 HTTP** 调用 liveness/readiness 探针，配置为允许 mTLS 与明文 HTTP 混合的 **PERMISSIVE** 模式 |
| **RequestAuthentication** | 基于请求中携带的凭证认证**终端用户** | 支持 **JWT**，特别是遵循 **OIDC** 的用法；可用 OIDC 标准 **discovery 端点**指定从哪里取 **JWKS**（公钥集）验签。本书配置为用 auth server 的 JWKS discovery 端点认证外部请求 |
| **AuthorizationPolicy** | 提供访问控制 | 本书**不使用** Istio 的访问控制，而是复用 product-composite 中已有的实现 → 配一条 **允许任何已认证用户**（即请求含有效 JWT/OIDC access token）访问 product-composite 的策略 |

> [!tip] VirtualService 与 DestinationRule 的职责划分（p940 边栏）
> 一开始容易混淆：**VirtualService 配置「路由到哪个服务」**；**DestinationRule 配置「流量到达被选中的服务后如何处理」**。即先由 VirtualService 决定**把请求发往哪里**，随后**接收方服务的 DestinationRule 才被应用**。

#### 18.3 Simplifying the microservice landscape（p941）

Istio 自带的组件与当前景观中的组件**功能重叠**：

| 现有组件 | 替代者 |
|---|---|
| Kubernetes Ingress controller（edge server） | **Istio ingress gateway** |
| 与微服务一起部署的 **Zipkin** 服务器 | Istio 集成的 **Jaeger** |

##### 18.3.1 Replacing Kubernetes Ingress controller with Istio ingress gateway（p942）

Istio ingress gateway 相比 K8s Ingress controller 的优势：

| # | 优势 |
|---|---|
| 1 | 能把流经它的流量**上报遥测数据**给控制平面 |
| 2 | 可用于**更细粒度**的路由 |
| 3 | 能在把请求路由进 mesh 之前**既认证又授权** |

- 从 dev-env / prod-env Helm chart 中**移除之前 Ingress 对象的定义**；Istio Gateway 与 VirtualService 的定义文件见 "Creating the service mesh" 一节
- Istio ingress gateway 的 **IP 地址与 K8s Ingress controller 不同** → 需更新 `minikube.me` 映射的 IP（见 "Setting up access to Istio services"）

> [!note] 原文笔误（已核实）
> p942 写 "creating Gateway and **VisualService** objects"，应为 **`VirtualService`**。

##### 18.3.2 Replacing the Zipkin server with Istio's Jaeger component（p942）

用 Istio 内置的 **Jaeger** 做**分布式追踪**，即可移除第 14 章引入的 Zipkin 服务器。改动：

| 改动 |
|---|
| 移除所有微服务 `build.gradle` 中的 `org.springframework.cloud:spring-cloud-starter-zipkin` 依赖 |
| 从三个 Docker Compose 文件（`docker-compose.yml`、`-partitions.yml`、`-kafka.yml`）移除 Zipkin 服务器定义 |
| 移除 Zipkin 服务器的 Helm chart |
| 从公共配置文件 `config-repo/application.yml` 移除 Zipkin 专有属性 **`spring.zipkin.sender.type`** |

#### 18.4 Deploying Istio in a Kubernetes cluster（p943）

用 **`istioctl`** 以 **demo** 配置安装（适合开发环境试用：启用大部分特性，但按最小资源占用配置）。

> [!warning] demo 配置**不适合生产使用，也不适合性能测试**。

```bash
# 1. 确认 Minikube 实例在运行
minikube status

# 2. 预检：确认 K8s 集群已就绪
istioctl experimental precheck

# 3. 用 demo profile 安装 Istio
istioctl install --skip-confirmation \
  --set profile=demo \
  --set meshConfig.accessLogFile=/dev/stdout \
  --set meshConfig.accessLogEncoding=JSON

# 4. 等待 Deployment 与 Pod 可用
kubectl -n istio-system wait --timeout=600s --for=condition=available deployment --all

# 5. 安装额外组件：Kiali、Jaeger、Prometheus、Grafana
istio_version=$(istioctl version --short --remote=false)
echo "Installing integrations for Istio v$istio_version"
kubectl apply -n istio-system -f https://raw.githubusercontent.com/istio/istio/${istio_version}/samples/addons/kiali.yaml
kubectl apply -n istio-system -f https://raw.githubusercontent.com/istio/istio/${istio_version}/samples/addons/jaeger.yaml
kubectl apply -n istio-system -f https://raw.githubusercontent.com/istio/istio/${istio_version}/samples/addons/prometheus.yaml
kubectl apply -n istio-system -f https://raw.githubusercontent.com/istio/istio/${istio_version}/samples/addons/grafana.yaml

# 6. 再次等待
kubectl -n istio-system wait --timeout=600s --for=condition=available deployment --all

# 7. 查看装了什么
kubectl -n istio-system get deploy
```

- `accessLog*` 参数用于让 Istio 代理**记录处理过的请求**；Pod 起来后可用 `kubectl logs <MY-POD> -c istio-proxy` 查看访问日志

> [!tip] 命令失败就重试一次
> 失败往往只是**时序问题**；特别是 **Kiali** 安装可能出现以 `unable to recognize` 开头的错误，**重跑命令**即可消失。

> [!info] 建议复习原书图表：第 944 / 946 页 - 图 18.4 / 18.5 / 18.6
> 18.4 `minikube status` 输出；18.5 `istioctl experimental precheck` 通过；18.6 `istio-system` Namespace 中的 Deployment 列表。

##### 18.4.1 Setting up access to Istio services（p946）

**问题**：demo 配置下 Istio ingress gateway 被配成 **`LoadBalancer`** 类型的 K8s Service，需要一个**负载均衡器**才能在集群外访问。

**解决**：用 **`minikube tunnel`** 模拟本地负载均衡器——它给每个 load-balanced Service（包括 Istio ingress gateway）分配一个**外部 IP**。然后把 `minikube.me` 解析到该外部 IP；并为 Kiali、Jaeger 等组件的 Web UI 注册**专用主机名**（如 `kiali.minikube.me`）；另外还注册了**外部健康端点**的主机名，以及**后续章节**要装的 Kibana、Elasticsearch 与邮件服务器的主机名（免得后面再加）。

**istio-system Helm chart**（`kubernetes/helm/environments/istio-system`）为每个 Istio 组件定义了 **Gateway + VirtualService + DestinationRule**；为防窃听**只允许 HTTPS**，并用上一章的 **cert-manager** 自动供应 TLS 证书，存入名为 **`hands-on-certificate`** 的 Secret，所有 Gateway 的 HTTPS 配置都使用它。

```bash
helm upgrade --install istio-hands-on-addons kubernetes/helm/environments/istio-system -n istio-system --wait
```

路由结果：

| 主机名 | 路由到 |
|---|---|
| `kiali.minikube.me` | `kiali:20001` |
| `tracing.minikube.me` | `tracing:80` |
| `prometheus.minikube.me` | `prometheus:9000` |
| `grafana.minikube.me` | `grafana:3000` |

```bash
kubectl -n istio-system get secret hands-on-certificate
kubectl -n istio-system get certificate hands-on-certificate
```

> [!info] 建议复习原书图表：第 947-948 页 - 图 18.7 / 18.8
> 18.7 cert-manager 已同时交付 TLS Secret 与 Certificate；18.8 经 Minikube tunnel 访问各组件的主机名映射。

**设置 tunnel 与注册主机名**：

```bash
# 1. 在单独的终端窗口运行（tunnel 运行期间会锁住该窗口；需要 sudo 权限并输入口令，
#    口令提示要几秒后才出现，容易错过）
minikube tunnel

# 2. 取 Istio ingress gateway 的外部 IP
INGRESS_IP=$(kubectl -n istio-system get service istio-ingressgateway \
  -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
echo $INGRESS_IP          # 例如 10.102.72.36

# 3. 更新 /etc/hosts，让所有 minikube.me 主机名指向该 IP
MINIKUBE_HOSTS="minikube.me grafana.minikube.me kiali.minikube.me prometheus.minikube.me tracing.minikube.me kibana.minikube.me elasticsearch.minikube.me mail.minikube.me health.minikube.me"
echo "$INGRESS_IP $MINIKUBE_HOSTS" | sudo tee -a /etc/hosts
```

**Windows 还需更新 Windows 自己的 hosts 文件**：

```powershell
code C:\Windows\System32\drivers\etc\hosts
# 添加：127.0.0.1 minikube.me grafana.minikube.me kiali.minikube.me prometheus.minikube.me tracing.minikube.me kibana.minikube.me elasticsearch.minikube.me mail.minikube.me health.minikube.me
# 保存时报权限不足 → 点 "Retry as Admin..."
cat C:\Windows\System32\drivers\etc\hosts
```

> [!note] Windows + WSL 2 下该 IP 恒为 127.0.0.1（用的是 Minikube 的 Docker 驱动）。
> 默认情况下 **WSL 重启时 `/etc/hosts` 会被 Windows hosts 文件覆盖**；而重启 WSL 会连带重启 Docker，进而导致 Minikube 实例停止需要手动重启——为避免这个缓慢繁琐的过程，索性**两个文件都改**。

5. **删除** `/etc/hosts` 中把 `minikube.me` 指向 Minikube 实例 IP（`minikube ip`）的那一行；确认文件中**只剩一条** `minikube.me` 的解析，且指向 **Istio ingress gateway 的 IP（`$INGRESS_IP`）**

```bash
# 6. 验证 Kiali / Jaeger / Grafana / Prometheus 可经 tunnel 访问（都应返回 200）
curl -o /dev/null -sk -L -w "%{http_code}\n" https://kiali.minikube.me/kiali/
curl -o /dev/null -sk -L -w "%{http_code}\n" https://tracing.minikube.me
curl -o /dev/null -sk -L -w "%{http_code}\n" https://grafana.minikube.me
curl -o /dev/null -sk -L -w "%{http_code}\n" https://prometheus.minikube.me/graph#/
```

> [!tip] Kiali 返回非 200 通常是内部初始化未完成——**等一分钟再试**。

> [!info] 建议复习原书图表：第 950 页 - 图 18.9
> 更新后的 `/etc/hosts` 文件。

> [!warning] `minikube tunnel` 会因电脑/Minikube 实例暂停或重启而停止
> 若调用任何 `minikube.me` 主机名下的 API 失败，**先检查 tunnel 是否还在运行**，必要时重启它。

#### 18.5 Creating the service mesh（p951）

##### 18.5.1 Source code changes（p951）

dev-env Helm chart 从 common chart 引入两个新的 named template：**`_istio_base.yaml`** 与 **`_istio_dr_mutual_tls.yaml`**。

**① `_istio_base.yaml`**（p951）——定义两个环境 chart 共用的 manifest，先是三个安全相关对象（详见 "Securing a service mesh"）：

| 对象 | 名称 |
|---|---|
| AuthorizationPolicy | `product-composite-require-jwt` |
| PeerAuthentication | `default` |
| RequestAuthentication | `product-composite-request-authentication` |

接着是**两对 Gateway + VirtualService**，分别用于 `minikube.me` 与 `health.minikube.me` 的访问与路由。

```yaml
apiVersion: networking.istio.io/v1beta1
kind: Gateway
metadata:
  name: hands-on-gw
spec:
  selector:
    istio: ingressgateway
  servers:
  - hosts:
    - minikube.me
    port:
      name: https
      number: 443
      protocol: HTTPS
    tls:
      credentialName: hands-on-certificate
      mode: SIMPLE
```

| 字段 | 说明 |
|---|---|
| `metadata.name: hands-on-gw` | gateway 名，被下面的 virtual service 引用 |
| `selector: istio: ingressgateway` | 由名为 `ingressgateway` 的**默认 Istio ingress gateway** 处理 |
| `hosts` + `port` | 处理 `minikube.me` 的 **HTTPS 443** 入站请求 |
| `tls.credentialName: hands-on-certificate` | HTTPS 用的证书与私钥存放在该 TLS Secret 中 |
| `tls.mode: SIMPLE` | 应用**普通 TLS 语义** |

```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: hands-on-vs
spec:
  gateways:
  - hands-on-gw
  hosts:
  - minikube.me
  http:
  - match:
    - uri:
        prefix: /oauth2
    route:
    - destination:
        host: auth-server
  – match:
    ...
```

- `gateways` + `hosts`：经由 `hands-on-gw` 路由发往 `minikube.me` 的请求
- `http` 下是一组 **match + route** 块：把 URL 路径转发到对应 K8s service。上面只展示了第一对（`/oauth2` → `auth-server`），其余与前面 Spring Cloud Gateway / Ingress 的规则一致：

| 路径 | 目标服务 |
|---|---|
| `/oauth2` | auth-server |
| `/login` | auth-server |
| `/error` | auth-server |
| `/product-composite` | product-composite |
| `/openapi` | product-composite |
| `/webjars` | product-composite |

> [!note] destination host 用的是**短名**（如 `product-composite`）
> 因为示例基于**同一 Namespace（`hands-on`）**的 K8s 定义。若不在同一 Namespace，Istio 文档建议用 **FQDN**，如 `product-composite.hands-on.svc.cluster.local`。

**② `_istio_dr_mutual_tls.yaml`**（p954）——定义一组 **DestinationRule**，指定路由到对应服务时使用 **mutual TLS**；还可可选地指定 **subsets**（prod-env chart 在"零停机更新"一节会用到）。

```yaml
{{- define "common.istio_dr_mutual_tls" -}}
{{- range $idx, $dr := .Values.destinationRules }}
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: {{ $dr.name }}
spec:
  host: {{ $dr.name }}
{{- if $dr.subsets }}
{{- with $dr.subsets }}
  subsets:
{{ toYaml . | indent 2 }}
{{- end }}
{{- end }}
  trafficPolicy:
    tls:
      mode: ISTIO_MUTUAL
---
{{- end -}}
{{- end -}}
```

- `range` 遍历 `destinationRules` 变量中的元素
- `spec.host` 指定该 DestinationRule 应用于哪个 K8s Service
- 只有当前元素 `$dr` 中存在对应元素时才定义 `subsets`
- **`trafficPolicy` 总是要求 mutual TLS**（`mode: ISTIO_MUTUAL`）

dev-env chart 中通过 `values.yaml` 指定：

```yaml
destinationRules:
  - name: product-composite
  - name: auth-server
  - name: product
  - name: recommendation
  - name: review
```

##### 18.5.2 Running commands to create the service mesh（p955）

```bash
# 1. 构建镜像
cd $BOOK_HOME/Chapter18
eval $(minikube docker-env)
./gradlew build && docker-compose build

# 2. 重建 hands-on Namespace 并设为默认
kubectl delete namespace hands-on
kubectl apply -f kubernetes/hands-on-namespace.yml
kubectl config set-context $(kubectl config current-context) --namespace=hands-on
```

> `hands-on-namespace.yml` 创建的 Namespace 带有 label **`istio-injection: enabled`** → 在该 Namespace 中创建的 Pod 会**自动注入 istio-proxy 容器作为 sidecar**。

```bash
# 3. 解析 Helm 依赖
for f in kubernetes/helm/components/*; do helm dep up $f; done
for f in kubernetes/helm/environments/*; do helm dep up $f; done

# 4. 部署并等待完成
helm install hands-on-dev-env \
  kubernetes/helm/environments/dev-env \
  -n hands-on --wait

# 5. 验证每个微服务 Pod 里有两个容器
kubectl get pods
```

> [!info] 建议复习原书图表：第 956 页 - 图 18.10
> 运行微服务的 Pod **每 Pod 报告 2 个容器**——说明 Istio 代理已作为 sidecar 注入。

```bash
# 6. 跑常规测试
./test-em-all.bash
```

> `test-em-all.bash` 的默认值已从前几章更新，以适配运行在 Minikube 中的 Kubernetes。

```bash
# 7. 手动试 API
ACCESS_TOKEN=$(curl -k https://writer:secret@minikube.me/oauth2/token \
  -d grant_type=client_credentials -s | jq .access_token -r)
echo ACCESS_TOKEN=$ACCESS_TOKEN
curl -ks https://minikube.me/product-composite/1 -H "Authorization: Bearer $ACCESS_TOKEN" | jq .productId
```

> 期望返回请求的 product ID：`1`。

#### 18.6 Observing the service mesh（p957）

**先解决噪音问题**：前几章中 K8s 的 liveness/readiness 探针与 API 请求**使用同一个端口** → Istio 会同时采集这两类流量，Kiali 图会变得杂乱。虽然 Kiali 可以过滤，但**更简单的办法是给健康检查换一个端口**。

微服务可配置为用**独立端口**暴露 actuator 端点。在公共配置文件 `config-repo/application.yml` 中加：

```yaml
management.server.port: 4004
```

- 所有微服务改用 **4004** 端口暴露健康端点；common Helm chart 的 `values.yaml` 中默认探针也改为 4004
- product-composite 不仅向 K8s 探针暴露管理端口，还要**对外**暴露（供 `test-em-all.bash` 做健康检查），且是**经 Istio ingress gateway** 暴露 → 因此 **4004** 端口被加进 product-composite 的 Deployment 与 Service manifest
- **Spring Cloud Gateway**（为能在 Docker Compose 中跑测试而保留）仍对 API 与健康端点用同一端口，在 `config-repo/gateway.yml` 中把管理端口**改回 API 端口**：

```yaml
management.server.port: 8443
```

- 为方便外部访问，配置了从 **`health.minikube.me`** 到 product-composite 管理端口的路由

**发起低强度负载测试并观察**：

```bash
ACCESS_TOKEN=$(curl -k https://writer:secret@minikube.me/oauth2/token \
  -d grant_type=client_credentials -s | jq .access_token -r)
echo ACCESS_TOKEN=$ACCESS_TOKEN
siege https://minikube.me/product-composite/1 -H "Authorization: Bearer $ACCESS_TOKEN" -c1 -d1 -v
```

> 每秒向 product-composite API 发一个 HTTP 请求。

> [!tip] 浏览器不信任自签证书时的处理（p959 边栏）
> 多数浏览器允许在你确认了解风险后继续访问；若被拒绝，可试试**隐私窗口**。
> **Chrome** 可在错误页面任意处点击后**直接键入**绕过码：65 及以上版本输入 **`thisisunsafe`**，62-64 输入 **`badidea`**，更早版本输入 **`danger`**。
> （源码中 `BYPASS_SEQUENCE` 的 Base64 值 `dGhpc2lzdW5zYWZl` 解出来正是 `thisisunsafe`：运行 `echo dGhpc2lzdW5zYWZl | base64 -d` 可得。）

**用 Kiali 观察**（`https://kiali.minikube.me`，登录 `admin` / `admin`）：

1. 打开 Kiali Web UI
2. 点 **Overview** 标签
3. 点 `hands-on` 框右上角的「三个竖点」菜单 → 选 **Graph**
4. 点 **Display** 按钮：**取消勾选 Service Nodes**，**勾选 Traffic Animation** → 活跃请求会以沿箭头移动的**小圆点**表示

**用 Jaeger 看分布式追踪**（`https://tracing.minikube.me`）：

5. 左侧菜单的 **Service** 下拉选 **product-composite** → 点 **Find Trace**
6. 点一条报告含 **8 个 Span** 的 trace 查看完整调用树

> 这与第 14 章 Zipkin 提供的追踪信息**基本相同**。

> [!info] 建议复习原书图表：第 960-962 页 - 图 18.12 / 18.13 / 18.14 / 18.15 / 18.16
> 18.12 siege 压测输出；18.13 Kiali Web UI；18.14 hands-on Namespace 的 Kiali 图；18.15 Jaeger 中的分布式 trace 列表；18.16 Jaeger 中的完整 trace 调用树。

> [!warning] access token 有效期 1 小时
> 若流量意外下降，检查 siege 输出——若开始报 4XX 而非 200，就该换新 token 了。

#### 18.7 Securing a service mesh（p963）

三方面：① 用 HTTPS 与证书保护外部端点；② 要求外部请求用 OAuth 2.0/OIDC access token 认证；③ 用 **mTLS** 保护内部通信。

##### 18.7.1 Protecting external endpoints with HTTPS and certificates（p963）

Gateway 对象使用存放在 Secret **`hands-on-certificate`** 中的 TLS 证书。该 Secret 由 **cert-manager** 依据 `istio-system` Helm chart 的配置创建。

`selfsigned-issuer.yaml`：定义**内部自签 CA**

```yaml
apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: selfsigned-issuer
spec:
  selfSigned: {}
---
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: ca-cert
spec:
  isCA: true
  commonName: hands-on-ca
  secretName: ca-secret
  issuerRef:
    name: selfsigned-issuer
---
apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: ca-issuer
spec:
  ca:
    secretName: ca-secret
```

| 对象 | 说明 |
|---|---|
| `selfsigned-issuer` | 自签 issuer |
| `ca-cert` | 由该 issuer 创建的自签证书，common name 为 **`hands-on-ca`** |
| `ca-issuer` | 以 `ca-cert` 为**根证书**的自签 CA，用于签发 gateway 使用的证书 |

`hands-on-certificate.yaml`：

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: hands-on-certificate
spec:
  commonName: minikube.me
  subject:
    ...
  dnsNames:
  - minikube.me
  - health.minikube.me
  - dashboard.minikube.me
  - kiali.minikube.me
  - tracing.minikube.me
  - prometheus.minikube.me
  - grafana.minikube.me
  - kibana.minikube.me
  - elasticsearch.minikube.me
  - mail.minikube.me
  issuerRef:
    name: ca-issuer
  secretName: hands-on-certificate
```

- common name 为 **`minikube.me`**；其余主机名以 **Subject Alternative Names（SAN）** 形式声明
- 使用 issuer **`ca-issuer`**；cert-manager 把 TLS 证书存入 Secret **`hands-on-certificate`**

验证 Istio ingress gateway 用的是不是这些证书：

```bash
keytool -printcert -sslserver minikube.me | grep -E "Owner:|Issuer:"
```

> [!info] 建议复习原书图表：第 966 页 - 图 18.17
> 输出显示证书的 common name 为 `minikube.me`，颁发者是 common name 为 **`hands-on-ca`** 的自建 CA。

> [!note] 原文疑似笔误（已核实）
> p966 正文写 "the certificate is issued for the common name **minikube.se**"——结合上下文与 manifest（`commonName: minikube.me`）应为 **`minikube.me`**。
> 另：`dnsNames` 列表中 `health.minikube.m`（语料中缺末尾 `e`）应为 **`health.minikube.me`**。

> [!warning] 生产需换 CA
> 如第 17 章 "Automating certificate provisioning" 所述，自签 CA 在生产中应替换为 **Let's Encrypt** 或其他 cert-manager 可用来供应**受信任证书**的 CA。

##### 18.7.2 Authenticating external requests using OAuth 2.0/OIDC access tokens（p966）

Istio Ingress Gateway 可以**要求并校验**基于 JWT 的 OAuth 2.0/OIDC access token，从而保护 mesh 中的微服务免受未认证外部请求。（Istio 也能做授权，但本书不用。）

配置位于 common Helm chart 的 `_istio_base.yaml`：

```yaml
apiVersion: security.istio.io/v1beta1
kind: RequestAuthentication
metadata:
  name: product-composite-request-authentication
spec:
  jwtRules:
  - forwardOriginalToken: true
    issuer: http://auth-server
    jwksUri: http://auth-server.hands-on.svc.cluster.local/oauth2/jwks
  selector:
    matchLabels:
      app.kubernetes.io/name: product-composite
---
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: product-composite-require-jwt
spec:
  action: ALLOW
  rules:
  - {}
  selector:
    matchLabels:
      app.kubernetes.io/name: product-composite
```

| 要点 | 说明 |
|---|---|
| 作用对象 | 通过 label selector `app.kubernetes.io/name: product-composite` 选择 |
| `issuer` | 允许的 token 签发者：`http://auth-server` |
| `jwksUri` | 用 **FQDN** `http://auth-server.hands-on.svc.cluster.local/oauth2/jwks` 取 **JWKS**（公钥集）验签 |
| `forwardOriginalToken: true` | 把 access token **转发**给下游服务（此处为 product-composite） |
| AuthorizationPolicy | **允许所有**到 product-composite 的请求——**不施加任何授权规则**（授权仍由 product-composite 自己做） |

**如何证明是 Istio 在校验而不是 product-composite 自己在校验？** 把 issuer 改成一个不存在的名字，看请求是否被拒：

```bash
# 1. 正常请求，期望 200
ACCESS_TOKEN=$(curl -k https://writer:secret@minikube.me/oauth2/token \
  -d grant_type=client_credentials -s | jq .access_token -r)
curl -k https://minikube.me/product-composite/1 -H "Authorization: Bearer $ACCESS_TOKEN" -i

# 2. 把 issuer 临时改成 http://auth-server-x
kubectl edit RequestAuthentication product-composite-request-authentication

# 3. 确认改动生效
kubectl get RequestAuthentication product-composite-request-authentication -o yaml

# 4. 再发请求 → 期望 401 且错误信息 "Jwt issuer is not configured"
curl -k https://minikube.me/product-composite/1 -H "Authorization: Bearer $ACCESS_TOKEN" -i

# 5. 把 issuer 改回 http://auth-server
kubectl edit RequestAuthentication product-composite-request-authentication

# 6. 等几秒让变更传播，再验证请求恢复正常
curl -k https://minikube.me/product-composite/1 -H "Authorization: Bearer $ACCESS_TOKEN"
```

> [!tip] 变更需要传播时间
> Istio 传播 issuer 改名**需要几秒**，可能需要**重复执行命令几次**才会失败/恢复。

> [!tip] 附加练习：接入 Auth0（p969 边栏）
> 可把第 11 章的 Auth0 OIDC provider 加到 `jwt-authentication-policy.yml`：
> ```yaml
>   - jwtRules:
>       issuer: "https://dev-magnus.eu.auth0.com/"
>       jwksUri: "https://dev-magnus.eu.auth0.com/.well-known/jwks.json"
> ```

##### 18.7.3 Protecting internal communication using mutual authentication (mTLS)（p969）

**mTLS（双向认证）**：不仅服务用证书自证身份，**客户端也用客户端证书向服务自证身份** → 比只验证服务身份的普通 TLS/HTTPS **安全性更高**。但双向认证的搭建与维护（为客户端供应新证书、轮换过期证书）**出了名地复杂**，因此很少使用；**Istio 完全自动化**了 mesh 内部通信所用证书的供应与轮换。

> [!question] 有了外部 HTTPS + OAuth 2.0/OIDC 还不够吗？
> 攻击只从外部 API 进来时也许够了。但如果**集群内某个 Pod 被攻陷**，攻击者就能监听其他 Pod 之间的流量——若内部通信是明文，敏感信息唾手可得。用双向认证可**阻止攻击者窃听内部网络流量**，把入侵损失降到最低。

**启用方式**：服务端配 **`PeerAuthentication`** 策略，客户端配 **`DestinationRule`**。

```yaml
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
spec:
  mtls:
    mode: PERMISSIVE
```

> **PERMISSIVE** 模式**同时允许 mTLS 与明文 HTTP**，这样 K8s 才能用**明文 HTTP** 调用 liveness/readiness 探针。

客户端侧（已见过的 `_istio_dr_mutual_tls.yaml`）：

```yaml
  trafficPolicy:
    tls:
      mode: ISTIO_MUTUAL
```

**验证步骤**：

1. 确保上一节启动的 siege 负载测试仍在运行且返回 200
2. 打开 Kiali 图（`https://kiali.minikube.me`）
3. 点 **Display** 按钮，启用 **Security** 标签 → 所有受 Istio 自动双向认证保护的通信链路上会显示**挂锁**

> [!info] 建议复习原书图表：第 971 页 - 图 18.18
> Kiali 图中**所有链路**都带挂锁。

> [!warning] 到 RabbitMQ / MySQL / MongoDB 的调用**不经过 Istio 代理**
> 因此需要**手工配置**才能用 TLS 保护。

#### 18.8 Ensuring that a service mesh is resilient（p972）

Istio 提供与 Spring 类似的机制：**超时（timeouts）、重试（retries）**，以及一种类似断路器的机制 —— **outlier detection**。

> [!note] 作者的取舍建议
> 处理临时故障时，作者**倾向于使用语言原生机制**（如第 13 章的 **Resilience4j**）——因为错误处理逻辑（如断路器的兜底方案）通常**需要与微服务的其他业务逻辑放在一起**。
> 但 Istio 的机制在某些场景**极为有用**：例如某个已上线的微服务被发现在生产环境偶发故障却处理不了，**用 Istio 临时加个超时或重试**远比等下一个版本发布方便。

另一个重要能力：**注入故障与延迟**——用于验证微服务自身的弹性能力是否按预期工作。

> [!tip] 应取代第 13 章的源码注入方式
> 第 13 章为注入延迟与随机错误在**微服务源码**里加的那套代码，最好**改用 Istio 在运行时的注入能力**。

##### 18.8.1 Testing resilience by injecting faults（p973）

让 product 服务**随机抛错**，验证 product-composite 的**重试机制**是否生效（短时故障不应影响最终用户，只带来重试造成的额外延迟）。

```yaml
# kubernetes/resilience-tests/product-virtual-service-with-faults.yml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: product
spec:
  hosts:
    - product
  http:
  - route:
    - destination:
        host: product
    fault:
      abort:
        httpStatus: 500
        percentage:
          value: 20
```

> 含义：**20%** 发往 product 服务的请求会被中止并返回 **HTTP 500**。

```bash
# 1. 确保 siege 负载测试在跑
# 2. 应用故障注入
kubectl apply -f kubernetes/resilience-tests/product-virtual-service-with-faults.yml
# 3. 观察 siege 输出：请求仍全部成功（200），但约 20% 的请求多花约 1 秒 → 重试机制生效
# 4. 结束测试，移除注入
kubectl delete -f kubernetes/resilience-tests/product-virtual-service-with-faults.yml
```

> [!info] 建议复习原书图表：第 974 页 - 图 18.19
> siege 输出中所有请求仍返回 200，但其中约 20% 多花 1 秒——正是重试机制介入的证据。

##### 18.8.2 Testing resilience by injecting delays（p974）

```yaml
# kubernetes/resilience-tests/product-virtual-service-with-delay.yml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: product
spec:
  hosts:
    - product
  http:
  - route:
    - destination:
        host: product
    fault:
      delay:
        fixedDelay: 3s
        percent: 100
```

**预期行为链**：所有到 product 的请求被延迟 **3 秒** → product-composite 配置的超时是 **2 秒** → 断路器配置为**连续 3 次请求失败即开路** → 开路后 **fast-fail**（立即抛异常，不再调用底层服务）→ product-composite 的业务逻辑**捕获异常并应用兜底逻辑**。

```bash
# 1. 在 siege 所在终端按 Ctrl+C 停掉负载测试
kubectl apply -f kubernetes/resilience-tests/product-virtual-service-with-delay.yml

ACCESS_TOKEN=$(curl -k https://writer:secret@minikube.me/oauth2/token \
  -d grant_type=client_credentials -s | jq .access_token -r)
echo ACCESS_TOKEN=$ACCESS_TOKEN

# 4. 连发 6 个请求
for i in {1..6}; do time curl -k https://minikube.me/product-composite/1 \
  -H "Authorization: Bearer $ACCESS_TOKEN"; done

# 5. 移除延迟，模拟问题修复
kubectl delete -f kubernetes/resilience-tests/product-virtual-service-with-delay.yml
# 6. 重发请求，验证恢复正常且无延迟
```

| 请求 | 预期 |
|---|---|
| 前 3 次 | 超时相关错误消息，**响应时间 2 秒**（= 超时时间）；之后**断路器开路** |
| 后 3 次 | 来自**兜底逻辑**的响应，**响应时间很短** |

> [!info] 建议复习原书图表：第 976 页 - 图 18.20 / 18.21
> 18.20 前 3 次调用的超时响应（耗时 2 秒）；18.21 后 3 次调用的兜底响应（耗时很短）。

```bash
# 查看断路器当前状态（CLOSED / OPEN / HALF_OPEN）
curl -ks https://health.minikube.me/actuator/health \
  | jq -r .components.circuitBreakers.details.product.details.state
```

#### 18.9 Performing zero-downtime updates（p977）

K8s 的**滚动升级**能自动化整个过程且无需停机，但**无法在把所有用户切到新版本之前先测试新版本**。用 Istio 可以先部署新版本、仍把**所有用户路由到旧版本**，再用**细粒度路由**控制新旧版本的流量分配。

两种升级策略：

| 策略 | 说明 |
|---|---|
| **Canary deploys（金丝雀）** | 所有用户走**旧版本**，只有一组**选定的测试用户**被路由到新版本；测试用户认可后再用 blue/green 把普通用户切过去 |
| **Blue/green deploys（蓝绿）** | 传统上是在「蓝」「绿」两版之间**整体切换**（一为新一为旧），出问题可**快速切回**旧版。用 Istio 可**进一步细化**：**逐步**把用户切到新版本（如先 20%，再慢慢提高），且任何时候都能**一键全量切回**旧版 |

> [!warning] 前提：升级必须**向后兼容**
> 新版本在 **API、消息格式**（用于与其他服务通信）与**数据库结构**上都要与旧版本兼容。若新版本要求旧版本无法处理的外部 API、消息格式或数据库结构变更，这些策略就无法使用。

**本书的部署场景**：

1. 部署 v1 与 v2，路由配置为**全部请求走 v1**
2. 让测试组跑 **canary 测试**验证 v2（为简化，只为**三个核心微服务** product / recommendation / review 部署新版本）
3. 用 **blue/green** 把普通用户逐步迁到 v2（先小比例，再逐步提高，最终全量）；并演示发现致命错误时**快速切回 v1**

##### 18.9.1 Source code changes（p978）

- 要并发运行多版本，**Deployment 及其 Pod 名字必须不同**（如 `product-v1`、`product-v2`），但**每个微服务只能有一个 K8s Service 对象**——所有流量都先经同一个 Service，再由 Istio 决定最终路由到哪个版本的 Pod
- 路由规则由 Istio 的 **VirtualService + DestinationRule** 配置；prod-env 的 `values.yaml` 指定生产环境使用的各微服务版本

**① Virtual services and destination rules**（p978）

在 **VirtualService（发送方侧）** 指定两个版本间的**权重分布**，把流量分给两个 **Subset**：`old` 与 `new`；`old`/`new` 的具体含义由**接收方侧**的 **DestinationRule** 用 **label** 定义。

canary 测试需要一条**总是把金丝雀测试者路由到 `new` subset** 的规则；识别方式是请求中含 HTTP 头 **`X-group: test`**。

common Helm chart 新增模板 `_istio_vs_green_blue_deploy.yaml`：

```yaml
{{- define "common.istio_vs_green_blue_deploy" -}}
{{- range $name := .Values.virtualServices }}
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: {{ $name }}
spec:
  hosts:
  - {{ $name }}
  http:
  - match:
    - headers:
        X-group:
          exact: test
    route:
    - destination:
        host: {{ $name }}
        subset: new
  - route:
    - destination:
        host: {{ $name }}
        subset: old
      weight: 100
    - destination:
        host: {{ $name }}
        subset: new
      weight: 0
---
{{- end -}}
{{- end -}}
```

| 要点 | 说明 |
|---|---|
| `range` | 遍历 `virtualServices` 变量中的元素 |
| `spec.hosts` | 该 VirtualService 应用于哪个 K8s Service |
| 第一条 match | 匹配 HTTP 头 **`X-group: test`** 的金丝雀测试者 → **总是**发往 `new` subset |
| 后两条 route | 分别指向 `old` 与 `new` subset |
| 权重 | 以百分比表示，**两者之和恒为 100**；**初始全部流量走 `old`**（100/0） |

> 为了让基于 `X-group` 头的路由生效，product-composite 已更新为**转发 `X-group` HTTP 头**（见 `ProductCompositeServiceImpl.getCompositeProduct()`）。

**② Deployments and services**（p980）

- 为使 DestinationRule 能**根据 label 识别 Pod 版本**，common chart 的 `_deployment.yaml` 增加了 **version label**，其值取该 Pod 的 Docker 镜像 tag：

```yaml
        version: {{ .Values.image.tag }}
```

- 为使 Pod 与 Deployment **名字含版本**，在 prod-env chart 的 `values.yaml` 中用 `fullnameOverride`：

```yaml
product:
  fullnameOverride: product-v1
recommendation:
  fullnameOverride: recommendation-v1
review:
  fullnameOverride: review-v1
```

> [!warning] 不想要的副作用：Service 也会带上版本名
> 但我们需要**一个**能路由到各版本 Pod 的 Service。解决：common chart 的 `_service.yaml` 改用 **`common.name`** 模板（而非第 17 章用的 `common.fullname`）。

- 为能部署三个核心微服务的多版本，其 Helm chart 在 `kubernetes/helm/components` 中被**复制**了一份，新 chart 名以 **`-green`** 后缀（`product-green`、`recommendation-green`、`review-green`）；与旧 chart 的**唯一区别**是不含 common chart 的 Service 模板，从而**避免每个核心微服务创建两个 Service**

**③ Tying things together in the prod-env Helm chart**（p981）

- prod-env 引入 common chart 的 `_istio_vs_green_blue_deploy.yaml`，以及 dev-env 引入的那些模板
- 三个新的 `*-green` chart 作为依赖加入 `Chart.yaml`
- `values.yaml` 中把一切串起来：v1 用带版本信息的名字；v2 用 `*-green` chart，值相同但**名字与镜像 tag 不同**：

```yaml
product-green:
  fullnameOverride: product-v2
  image:
    tag: v2
```

```yaml
virtualServices:
  - product
  - recommendation
  - review
```

```yaml
destinationRules:
  - ...
  - name: product
    subsets:
    - labels:
        version: v1
      name: old
    - labels:
        version: v2
      name: new
...
```

> 即：发往 `old` subset 的流量导向 **v1** Pod，发往 `new` subset 的导向 **v2** Pod。

> [!note] 版本滚动升级时的做法
> 将来要从 v2 升到 v3 时，把 **old subset 改为 v2、new subset 改为 v3** 即可。

##### 18.9.2 Deploying v1 and v2 versions with routing to the v1 version（p983）

```bash
# 1. 卸载开发环境
helm uninstall hands-on-dev-env
# 2. 监控 Pod 终止，直到报 "No resources found in hands-on namespace."
kubectl get pods
# 3. 在 K8s 外启动 MySQL / MongoDB / RabbitMQ
eval $(minikube docker-env)
docker-compose up -d mongodb mysql rabbitmq
# 4. 给镜像打 v1 与 v2 tag
docker tag hands-on/auth-server hands-on/auth-server:v1
docker tag hands-on/product-composite-service hands-on/product-composite-service:v1
docker tag hands-on/product-service hands-on/product-service:v1
docker tag hands-on/recommendation-service hands-on/recommendation-service:v1
docker tag hands-on/review-service hands-on/review-service:v1
docker tag hands-on/product-service hands-on/product-service:v2
docker tag hands-on/recommendation-service hands-on/recommendation-service:v2
docker tag hands-on/review-service hands-on/review-service:v2
# 5. 部署
helm install hands-on-prod-env \
  kubernetes/helm/environments/prod-env \
  -n hands-on --wait
# 6. 验证三个核心微服务各有 v1 与 v2 的 Pod 在运行
kubectl get pods
# 7. 跑测试
./test-em-all.bash
```

> [!note] v1 与 v2 其实是**同一份**微服务代码
> 但对 Istio 无所谓，可以用这种简化方式测试 Istio 的路由能力。

> [!warning] 预期会遇到的一次失败：JWKS 缓存（p984）
> 测试初始会失败并报：
> ```
> - Response Body: Jwks doesn't have key to match kid or alg from Jwt
> ```
> **原因**：`istiod` 缓存了**开发环境** auth server 的 JWKS；生产环境的 auth server 有**新的 JWKS 但身份相同**，istiod 试图复用旧 JWKS 导致失败。Istio 缓存 JWKS **20 分钟**——可以去喝杯长咖啡；也可以**重启 istiod 若干次**（2-3 次通常够）来清空缓存：
> ```bash
> kubectl -n istio-system delete pod -l app=istiod
> ```
> 若缓存问题解决后仍失败报 `Test FAILED, EXPECTED VALUE: 3, ACTUAL VALUE: 0, WILL ABORT`，**直接重跑**即可——这些是原始错误引发的**次生失败**。

> [!info] 建议复习原书图表：第 984-985 页 - 图 18.22 / 18.23
> 18.22 v1 与 v2 Pod 同时部署；18.23 测试成功通过。

##### 18.9.3 Verifying that all traffic initially goes to the v1 version（p985）

```bash
ACCESS_TOKEN=$(curl -k https://writer:secret@minikube.me/oauth2/token \
  -d grant_type=client_credentials -s | jq .access_token -r)
echo ACCESS_TOKEN=$ACCESS_TOKEN
siege https://minikube.me/product-composite/1 -H "Authorization: Bearer $ACCESS_TOKEN" -c1 -d1 -v
```

在 Kiali 的 **Graph** 视图中：
a. 点 **Display** 菜单，**取消勾选 Service Nodes**
b. 点 **App graph** 菜单按钮，选择 **Versioned app graph**
c. 期望**只看到流向 v1 版本**的流量

> [!info] 建议复习原书图表：第 986 页 - 图 18.24
> 虽然 v2 已部署，但**没有任何流量被路由给它们**。

##### 18.9.4 Running canary tests（p986）

**如何判断请求由哪个版本处理**？看响应中的 **`serviceAddresses`** 字段——它包含参与生成响应的每个服务的**主机名**，而主机名**等于 Pod 名**，因此可从中看出版本：如 `product-v1-...` 表示 v1，`product-v2-...` 表示 v2。

```bash
# 1. 普通请求 → 期望全部是 v1
ACCESS_TOKEN=$(curl -k https://writer:secret@minikube.me/oauth2/token \
  -d grant_type=client_credentials -s | jq .access_token -r)
curl -ks https://minikube.me/product-composite/1 -H "Authorization: Bearer $ACCESS_TOKEN" | jq .serviceAddresses

# 2. 带 X-group: test 头 → 期望全部是 v2
curl -ks https://minikube.me/product-composite/1 \
  -H "Authorization: Bearer $ACCESS_TOKEN" -H "X-group: test" | jq .serviceAddresses
```

> [!info] 建议复习原书图表：第 987-988 页 - 图 18.25 / 18.26
> 18.25 普通请求全部落到 v1 Pod；18.26 加 `X-group: test` 头后全部落到 v2 Pod——金丝雀测试者被路由到新版本。

##### 18.9.5 Running blue/green deployment（p988）

改权重有两种方式：① 编辑 manifest 文件后 `kubectl apply`；② 用 **`kubectl patch`** 直接改 API server 中的对象（**反复微调同一对象时更方便**）。

**`kubectl patch` 简介**（p989）：以 review 的 VirtualService 为例，相关定义是：

```yaml
spec:
  http:
  - match:
    ...
  - route:
    - destination:
        host: review
        subset: old
      weight: 100
    - destination:
        host: review
        subset: new
      weight: 0
```

```bash
kubectl patch virtualservice review --type=json -p='[
  {"op": "add", "path": "/spec/http/1/route/0/weight", "value": 80},
  {"op": "add", "path": "/spec/http/1/route/1/weight", "value": 20}
]'
```

- 路径中的 **`/spec/http/1/route/0/weight`** 指向 old 版本的权重，**`/spec/http/1/route/1/weight`** 指向 new 版本
- 路径里的 `0`、`1` 是**数组下标**：`http/1` 表示 `http` 元素下的**第二个**元素。此处下标 0 是 `match`（不改），下标 1 是 `route`（要改）
- 效果：**80%** 请求走旧版本，**20%** 走新版本
- 想看打了几次 patch 后的当前状态：`kubectl get vs <name> -o yaml`（如 `kubectl get vs product -o yaml`）

**执行 blue/green 部署**：

1. 确保 siege 负载测试仍在运行
2. 让 **20%** 用户走 review 的 v2 版本：

```bash
kubectl patch virtualservice review --type=json -p='[
  {"op": "add", "path": "/spec/http/1/route/0/weight", "value": 80},
  {"op": "add", "path": "/spec/http/1/route/1/weight", "value": 20}
]'
```

3-4. 打开 Kiali 的 Graph 视图 → 点 **Display** 菜单，把边标签改为 **Requests Distribution**
5. **等一分钟**让 Kiali 采集到新指标后再观察

> [!info] 建议复习原书图表：第 991 页 - 图 18.27
> 80% 流量去 v1 服务，20% 去 v2 服务。图中：发往 review 微服务的流量占 33%，其中 **6.4%** 去新 v2 Pod、**26.9%** 去旧 v1 Pod → 6.4/33 ≈ **19%** 到 v2、26.9/33 ≈ **81%** 到 v1，与请求的 20/80 分布一致。

> 欢迎用同样的 `kubectl patch` 命令去调整 product 与 recommendation 的路由规则。

**一次性调整三个核心微服务**的权重，可用脚本：

```bash
# 全部流量切到 v2（权重 0 / 100）
./kubernetes/routing-tests/split-traffic-between-old-and-new-services.bash 0 100
# 出问题时全部切回 v1（权重 100 / 0）
./kubernetes/routing-tests/split-traffic-between-old-and-new-services.bash 100 0
```

> [!note] Kiali 可视化有延迟，但**路由变更是立即生效**的
> 要给 Kiali 一两分钟采集指标才能看到图变化；实际路由切换是**即时**的。

> [!info] 建议复习原书图表：第 992 页 - 图 18.28
> 权重改为 0/100 后，所有流量都流向 v2 服务。

#### 18.10 Running tests with Docker Compose（p993）

同样要确保微服务源码**在功能上不依赖 Kubernetes 或 Istio**。按第 17 章 "Testing with Docker Compose" 的方式跑测试；但由于 `test-em-all.bash` 的默认值已改（见 "Running commands to create the service mesh" 一节），用 Docker Compose 时必须显式设置参数：

```bash
USE_K8S=false HOST=localhost PORT=8443 HEALTH_URL=https://localhost:8443 \
  ./test-em-all.bash start stop
```

- 脚本照例：启动所有容器 → 跑测试 → 停止所有容器
- 成功执行即证明：微服务**在功能上既不依赖 Kubernetes，也不依赖 Istio**

#### 18.11 Summary（p994）

- **service mesh** 在安全、策略执行、弹性、流量管理方面提供能力，并能**可视化流量**使系统景观可观测
- **可观测性**：可集成 **Kiali、Jaeger、Grafana**（Prometheus + Grafana 详见第 20 章）
- **安全**：用证书以 HTTPS 保护外部 API；要求外部请求含**有效的 JWT OAuth 2.0/OIDC access token**；自动用 **mTLS** 保护内部通信
- **弹性与健壮性**：Istio 提供重试、超时与类似断路器的 outlier detection；**多数情况下优先在微服务源码中实现**，但 Istio 的**故障与延迟注入**对验证系统弹性极有价值；也能处理**零停机部署**（canary 与 blue/green）

> [!question] 引出下一章
> 尚未覆盖的重要领域：**收集与分析所有微服务实例产生的日志**——下一章用 **EFK stack**（Elasticsearch + Fluentd + Kibana）解决。

#### 18.12 Questions（p994）

1. **service mesh 中代理组件的作用？**
   → 注入每个微服务，**所有进出流量都经过它**；由控制平面通过 API **运行时配置**（如配置路由规则），并**上报遥测数据**供可视化
2. **控制平面与数据平面的区别？**
   → **控制平面**读取期望状态（Istio 对象）并向代理下发指令、收集遥测用于可视化；**数据平面**由各代理 + ingress/egress gateway 组成，**实际处理通信**
3. **`istioctl kube-inject` 命令的用途？**
   → **手动**把 Istio 代理容器注入已有 Deployment 的 Pod，并更新已有容器配置使进出流量走代理（自动注入则是给 Namespace 打 `istio-injection: enabled` label）
4. **`minikube tunnel` 命令的用途？**
   → 模拟本地负载均衡器，给每个 **LoadBalancer 类型的 Service**（含 Istio ingress gateway）分配**外部 IP**，使集群外能访问；随后把 `minikube.me` 等主机名解析到该 IP
5. **Istio 为可观测性集成了哪些工具？**
   → **Kiali**（mesh 可视化）、**Jaeger**（分布式追踪）、**Prometheus**（时序数据采集存储）、**Grafana**（指标可视化）
6. **要让 Istio 用双向认证保护 mesh 内部通信，需要什么配置？**
   → 服务端配 **`PeerAuthentication`**（本书用 `PERMISSIVE` 模式以允许 K8s 探针走明文 HTTP），客户端配 **`DestinationRule`** 的 `trafficPolicy.tls.mode: ISTIO_MUTUAL`
7. **VirtualService 中的 `abort` 与 `delay` 元素可以做什么？**
   → **注入故障与延迟**以验证系统弹性：`abort` 按百分比中止请求并返回指定 HTTP 状态码（本书用 `httpStatus: 500`、`value: 20`）；`delay` 按百分比给请求加固定延迟（本书用 `fixedDelay: 3s`、`percent: 100`）
8. **搭建 blue/green 部署场景需要哪些配置？**
   → ① 两个版本的 **Deployment 名字不同**（`product-v1`/`product-v2`）但**共用一个 Service**；② Pod 带 **`version` label**（值取镜像 tag）；③ **DestinationRule** 用 label 定义 `old`/`new` 两个 subset；④ **VirtualService** 配置权重分布（初始 100/0 全走 old）+ 匹配 **`X-group: test`** 头的 canary 规则路由到 `new`；⑤ 微服务需**转发 `X-group` 头**（product-composite 已改）；⑥ 通过 `kubectl patch` 或脚本**逐步调整权重**实现切换与回滚

### 第 19 章 Centralized Logging with the EFK Stack（p997）

> [!abstract] 本章主线
> 每个微服务实例把日志写到**本地文件**，实例一多就无法总览；必须把日志**收集到中央数据库**再做搜索与分析。本章用 **EFK stack** 落地：**Elasticsearch**（分布式搜索分析数据库）+ **Fluentd**（采集/过滤/转换并发送）+ **Kibana**（图形前端）。最终目标三件事：① 看清收集到了哪些类型的日志；② 用 **trace ID 作为 correlation ID** 找出一次外部请求在所有微服务中的相关日志；③ 做**根因分析**（一直定位到出错的那一行源码）。
> 本章主题（原书 p997–998）：Configuring Fluentd / Deploying the EFK stack on Kubernetes for development and test usage / Analyzing the collected log records / Discovering log records from the microservices and finding related log records / Performing root cause analysis。
> 源码：`$BOOK_HOME/Chapter19`；可与 `$BOOK_HOME/Chapter18` 做 diff 比对。安装前提见第 21 章（macOS）、第 22 章（Windows）。

> [!note] 本章小节在原书中**未编号**
> 为便于定位，下面按出现顺序标为 19.1–19.9（编号是本笔记加的，原书只有标题）。

#### 19.1 Introducing Fluentd —— Overview of Fluentd（p998）

| 对比项 | ELK（Elastic 官方组合） | EFK（本书采用） |
| --- | --- | --- |
| 日志收集器 | **Logstash** | **Fluentd** |
| 实现语言 | 跑在 **JVM** 上 | **C + Ruby**（C 写性能关键部分，Ruby 写需要灵活性的部分） |
| 内存占用 | 较大 | **更少** |
| 治理 | Elastic 公司 | **CNCF** 托管（与 [[Kubernetes]] 同属 CNCF） |

- Fluentd 的插件用 Ruby 的 `gem install` 安装，非常方便
- 因为轻量 + 同属 CNCF，Fluentd 成为 **Kubernetes 中天然的日志收集器**
- 替代方案见 CNCF landscape：https://landscape.cncf.io/card-mode?category=logging&grouping=category
- 插件文档：https://docs.fluentd.org

**Fluentd 中的日志记录 = 一个 event，包含三部分**

| 字段 | 含义 |
| --- | --- |
| `time` | 日志记录的创建时间 |
| `tag` | 标识日志类型，**路由引擎据此决定如何处理**（核心机制） |
| `record` | 真正的日志内容，存为 **JSON 对象** |

配置文件的三类核心元素：

| 元素 | 作用 |
| --- | --- |
| `<source>` | 从哪里**采集**（如 tail Docker 容器写的日志文件），并给记录**打 tag** |
| `<filter>` | **处理**记录（如解析 Spring Boot 日志、把关键部分抽成独立字段，使其可被 ES 检索）；按 tag 选择记录 |
| `<match>` | 决定**发往哪里**（输出到 ES）；也可做**路由**——改写 tag 后 re-emit 回路由引擎，用内嵌 `<rule>` 表达；按 tag 选择记录 |

> [!tip] tail 一个日志文件 = 监视该文件被追加的内容
> 常用的 Unix/Linux 工具是 **`tail`**（原书 p999 印作 "named **tile**"，应为 **`tail`** 的笔误）。

#### 19.2 Configuring Fluentd（p1000）

> [!info] 建议复习原书图表：第 1002 页 - 图 19.1
> Fluentd 处理日志记录的 UML 活动图：按 tag 分流 → istio / spring-boot → 多行栈跟踪检测 → 正则解析 → 输出到 Elasticsearch。

**复用社区配置**：直接采用 GitHub 项目 `fluentd-kubernetes-daemonset`（配置在 `archived-image/v1.4/debian-elasticsearch/conf`），不改一行，只补自己的配置。

| 文件 | 内容 |
| --- | --- |
| `kubernetes.conf` | ① `<source>` tail 容器日志 + K8s 外进程日志（kubelet、Docker daemon）；② tag = 日志文件的**完整路径**，把 `/` 换成 `.` 并加 `kubernetes.` 前缀（因此 tag 里包含 Namespace、Pod、容器名，非常利于检索）；③ `<filter>` 用 K8s 专属字段**富化**记录（容器名、Namespace 等） |
| `fluent.conf` | 主配置：① `@include` 引入其他配置文件，**并 include 指定目录下的自定义配置文件**（我们只需把自己的文件放进该目录）；② `<match>` 输出元素把日志发给 Elasticsearch |

tag 示例（product-composite 与其 sidecar 同在一个 Pod）：
- `kubernetes.var.log.containers.product-composite-7...s_hands-on_comp-e...b.log`
- `kubernetes.var.log.containers.product-composite-7...s_hands-on_istio-proxy-1...3.log`

**我们自己的配置要解决的三个问题**：
1. 识别并解析 **Spring Boot 格式**的日志
2. 处理**多行栈跟踪**（多行写入，难以作为单条日志记录处理）
3. 把 **istio-proxy sidecar 的日志**与同一 Pod 中微服务的日志**分开**（istio-proxy 不匹配 Spring Boot 模式，若被当 Spring Boot 解析会出错）

**总体设计**（大量使用 `rewrite_tag_filter` 插件：改 tag → re-emit）：
- 所有来自 Istio（含 istio-proxy）的日志 tag 加 **`istio`** 前缀
- 所有来自 `hands-on` Namespace（除 istio-proxy）的日志 tag 加 **`spring-boot`** 前缀
- spring-boot 日志再判断是否多行栈跟踪：是 → 交给第三方 `detect-exceptions` 插件**重建栈跟踪**；否 → 用正则解析抽字段

配置文件 `fluentd-hands-on.conf` 放在 ConfigMap `kubernetes/efk/fluentd-hands-on-configmap.yml`，逐步拆解如下：

**① ConfigMap 定义**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: fluentd-hands-on-config
  namespace: kube-system
data:
  fluentd-hands-on.conf: |
```

**② 第一个 `<match>`：分离 Istio 日志**

```
<match kubernetes.**istio**>
  @type rewrite_tag_filter
  <rule>
    key log
    pattern ^(.*)$
    tag istio.${tag}
  </rule>
</match>
```
- 匹配以 `kubernetes` 开头、tag 中任意位置含 `istio` 的记录（istio 可来自 namespace 名或容器名，二者都在 tag 里）
- 只有一条 `<rule>` 且配置成匹配**全部**记录：`key log`（K8s 来的记录都有 `log` 字段）+ `pattern ^(.*)$`（`^` 串首、`$` 串尾、`(.*)` 匹配除换行外任意字符）
- 由于配置中**没有其他元素匹配 `istio` 开头的 tag**，这些记录会直接送到 `fluent.conf` 里定义的 Elasticsearch 输出元素

**③ 第二个 `<match>`：标记我们自己的微服务日志**

```
<match kubernetes.**hands-on**>
  @type rewrite_tag_filter
  <rule>
    key log
    pattern ^(.*)$
    tag spring-boot.${tag}
  </rule>
</match>
```

**④ 第三个 `<match>`：区分普通日志 vs 多行栈跟踪**

```
<match spring-boot.**>
  @type rewrite_tag_filter
  <rule>
    key log
    pattern /^\d{4}-\d{2}-\d{2}\s\d{2}:\d{2}:\d{2}\.\d{3}.*/
    tag parse.${tag}
  </rule>
  <rule>
    key log
    pattern /^.*/
    tag check.exception.${tag}
  </rule>
</match>
```
- 第一条规则：`log` 字段**以时间戳开头** → 普通 Spring Boot 日志，tag 加 `parse` 前缀
- 否则第二条规则匹配 → 视为多行日志，tag 加 `check.exception` 前缀
- 处理后 tag 只会是 `parse.spring-boot.kubernetes...` 或 `check.exception.spring-boot.kubernetes...` 之一

**⑤ 第四个 `<match>`：重建多行栈跟踪**

```
<match check.exception.spring-boot.**>
  @type detect_exceptions
  languages java
  remove_tag_prefix check
  message log
  multiline_flush_interval 5
</match>
```
- 把多条单行日志**合并成一条**包含完整栈跟踪的记录
- re-emit 前**必须**去掉 `check` 前缀（`remove_tag_prefix check`），否则会陷入**无限处理循环**

**⑥ `<filter>`：正则解析 Spring Boot 日志，抽取字段**

```
<filter parse.spring-boot.**>
  @type parser
  key_name log
  time_key time
  time_format %Y-%m-%d %H:%M:%S.%N
  reserve_data true
  format /^(?<time>\d{4}-\d{2}-\d{2}\s\d{2}:\d{2}:\d{2}\.\d{3})\s+
  (?<spring.level>[^\s]+)\s+
  (\[(?<spring.service>[^,]*),(?<spring.trace>[^,]*),(?<spring.span>[^\]]*)]*\])\s+
  (?<spring.pid>\d+)\s+---\s+\[\s*(?<spring.thread>[^\]]+)\]\s+
  (?<spring.class>[^\s]+)\s*:\s+
  (?<log>.*)$/
</filter>
```

> [!note] filter 与 match 的关键区别
> **`<filter>` 不会 re-emit**，只是把记录传给配置文件中下一个匹配该 tag 的元素。

抽出的字段（这几列后面在 Kibana 里都要用到）：

| 字段 | 含义 |
| --- | --- |
| `time` | 日志创建时间戳 |
| `spring.level` | 日志级别：FATAL / ERROR / WARN / INFO / DEBUG / TRACE |
| `spring.service` | 微服务名 |
| `spring.trace` | **trace ID**，用于**分布式追踪**与本章的关联日志检索 |
| `spring.span` | span ID |
| `spring.pid` | 进程 ID |
| `spring.thread` | 线程 ID |
| `spring.class` | Java 类名 |
| `log` | 真正的日志消息 |

> [!tip] 正则调试工具
> Fluentd 正则推荐用 https://fluentular.herokuapp.com/ 在线验证。

#### 19.3 Deploying the EFK stack on Kubernetes（p1007）

部署分三步：Elasticsearch + Kibana → Fluentd → 设置对 ES/Kibana 的访问。**但先要部署我们自己的微服务。**

##### 19.3.1 Building and deploying our microservices（p1007）

```bash
cd $BOOK_HOME/Chapter19
eval $(minikube docker-env)
./gradlew build && docker-compose build

kubectl delete namespace hands-on
kubectl apply -f kubernetes/hands-on-namespace.yml
kubectl config set-context $(kubectl config current-context) --namespace=hands-on

for f in kubernetes/helm/components/*; do helm dep up $f; done
for f in kubernetes/helm/environments/*; do helm dep up $f; done

helm install hands-on-dev-env \
  kubernetes/helm/environments/dev-env \
  -n hands-on --wait

minikube tunnel          # 另开一个终端窗口

./test-em-all.bash
```

> [!note] 微服务名从哪来
> `spring.application.name` 已加到配置仓库 `config-repo` 中**每个微服务专属的 property 文件**里（不再靠 K8s 侧命名）。

> [!warning] `minikube tunnel` 需要 sudo
> 启动和关闭时都要输入密码，且命令要过**几秒**才提示输入密码，很容易错过。

手动验证 API：

```bash
ACCESS_TOKEN=$(curl -k https://writer:secret@minikube.me/oauth2/token \
  -d grant_type=client_credentials -s | jq .access_token -r)
echo ACCESS_TOKEN=$ACCESS_TOKEN
curl -ks https://minikube.me/product-composite/1 -H "Authorization: Bearer $ACCESS_TOKEN" | jq .productId
# 期望返回 1
```

##### 19.3.2 Deploying Elasticsearch and Kibana（p1009）

- 部署到**独立 Namespace `logging`**；Service 在集群内暴露标准端口：**ES 9200 / Kibana 5601**
- 外部访问复用第 18 章给 Kiali/Jaeger 建 Istio 对象的做法（Gateway + VirtualService + DestinationRule），得到：
  - `https://elasticsearch.minikube.me` → `http://elasticsearch:9200`
  - `https://kibana.minikube.me` → `http://kibana:5601`
- Helm chart 位于 `kubernetes/helm/environments/logging`
- 版本：**Elasticsearch 7.12.1**、**Kibana 7.12.1**（生产部署建议见 https://www.elastic.co/elastic-cloud-kubernetes）

manifest 要点：

```yaml
# elasticsearch.yml
apiVersion: apps/v1
kind: Deployment
...
      containers:
      - name: elasticsearch
        image: docker.elastic.co/elasticsearch/elasticsearch:7.12.1
        resources:
          limits:
            cpu: 500m
            memory: 2Gi
          requests:
            cpu: 500m
            memory: 2Gi
```
```yaml
# kibana.yml
apiVersion: apps/v1
kind: Deployment
...
      containers:
      - name: kibana
        image: docker.elastic.co/kibana/kibana:7.12.1
        env:
        - name: ELASTICSEARCH_URL
          value: http://elasticsearch:9200
```
- ES 给 **2 GB** 内存以保证查询性能（内存越大性能越好）
- Kibana 通过环境变量 `ELASTICSEARCH_URL` 连到 ES Service
- Istio 外部访问清单在 `expose-elasticsearch.yml`、`expose-kibana.yml`

部署命令：

```bash
eval $(minikube docker-env)
docker pull docker.elastic.co/elasticsearch/elasticsearch:7.12.1
docker pull docker.elastic.co/kibana/kibana:7.12.1

helm install logging-hands-on-add-on kubernetes/helm/environments/logging \
    -n logging --create-namespace --wait

curl https://elasticsearch.minikube.me -sk | jq -r .tagline   # 期望 "You Know, for Search"
curl https://kibana.minikube.me -kLs -o /dev/null -w "%{http_code}\n"  # 期望 200
```

> [!warning] 启动很慢
> 依硬件不同，ES 与 Kibana 可能都要等**一两分钟**才会返回上述响应。

##### 19.3.3 Deploying Fluentd（p1012）

- 用 Docker Hub 官方镜像 `fluent/fluentd-kubernetes-daemonset`；部署为 **DaemonSet**（每 Node 一个 Pod，只负责采集同 Node 上的日志）。Minikube 单节点 → 只有**一个** Fluentd Pod
- 为处理多行栈跟踪，需第三方插件（Google）`fluent-plugin-detect-exceptions`，因此要**自建镜像**
- 版本：**Fluentd 1.4.2**、**fluent-plugin-detect-exceptions 0.0.12**

```dockerfile
FROM fluent/fluentd-kubernetes-daemonset:v1.4.2-debian-elasticsearch-1.1
RUN gem install fluent-plugin-detect-exceptions -v 0.0.12 \
 && gem sources --clear-all \
 && rm -rf /var/lib/apt/lists/* \
           /home/fluent/.gem/ruby/2.3.0/cache/*.gem
```
- tag `v1.4.2-debian-elasticsearch-1.1` 表示 1.4.2 + **内置 Elasticsearch 输出支持**；基础镜像已含 19.2 节提到的配置文件

DaemonSet manifest `kubernetes/efk/fluentd-ds.yml` 要点：

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluentd
  namespace: kube-system      # 注意：不是 logging
spec:
  template:
    spec:
      containers:
      - name: fluentd
        image: hands-on/fluentd:v1
        env:
          - name: FLUENT_ELASTICSEARCH_HOST
            value: "elasticsearch.logging"
          - name: FLUENT_ELASTICSEARCH_PORT
            value: "9200"
        volumeMounts:
        - name: varlog
          mountPath: /var/log
        - name: varlibdockercontainers
          mountPath: /var/lib/docker/containers
          readOnly: true
        - name: journal
          mountPath: /var/log/journal
          readOnly: true
        - name: fluentd-extra-config
          mountPath: /fluentd/etc/conf.d
      volumes:
      - name: varlog
        hostPath:
          path: /var/log
      - name: varlibdockercontainers
        hostPath:
          path: /var/lib/docker/containers
      - name: journal
        hostPath:
          path: /run/log/journal
      - name: fluentd-extra-config
        configMap:
          name: "fluentd-hands-on-config"
```

> [!tip] 跨 Namespace 的 DNS 名
> Fluentd 在 `kube-system`，ES 在 `logging`，**不能用短名** `elasticsearch`，必须写成 **`elasticsearch.logging`**（或 FQDN `elasticsearch.logging.svc.cluster.local`；`svc.cluster.local` 可省略）。

- 三个 host 目录被挂进 Pod：`/var/log`、`/var/lib/docker/containers`、`/run/log/journal` —— Fluentd 从这些目录 tail 日志
- 我们自己的配置通过 ConfigMap 挂到 **`/fluentd/etc/conf.d`**；基础镜像已配置 Fluentd **include 该目录下任意配置文件**

部署命令：

```bash
eval $(minikube docker-env)
docker build -f kubernetes/efk/Dockerfile -t hands-on/fluentd:v1 kubernetes/efk/

kubectl apply -f kubernetes/efk/fluentd-hands-on-configmap.yml
kubectl apply -f kubernetes/efk/fluentd-ds.yml
kubectl wait --timeout=120s --for=condition=Ready pod -l app=fluentd -n kube-system

kubectl logs -n kube-system -l app=fluentd --tail=-1 | grep "fluentd worker is now running worker"
# 期望：2021-05-22 14:59:46 +0000 [info]: #0 fluentd worker is now running worker=0

curl https://elasticsearch.minikube.me/_all/_count -sk | jq .count
# 作者环境返回 55607（首次执行会慢一点）
```

#### 19.4 Trying out the EFK stack —— Initializing Kibana（p1017）

先用 Kibana 前必须指定**索引模式**与**时间字段**（否则查不到任何记录）。

| 步骤 | 操作 |
| --- | --- |
| 1 | 浏览器打开 `https://kibana.minikube.me` |
| 2 | 欢迎页 **Welcome to Kibana** → 点 **Explore on my own** |
| 3 | 出现 *Your data is not secure* 弹窗 → 点 **Don't show again** + **Dismiss**（本书无需保护数据） |
| 4 | 左上角 hamburger 菜单 → **Visualize Library** → **Create index pattern** |
| 5 | 索引模式名填 **`logstash-*`** → **Next Step** |
| 6 | Time field 下拉选唯一可用字段 **`@timestamp`** |
| 7 | 点 **Create index pattern** |

> [!note] 两个易忘的小知识
> ① 索引用的是我们自建 CA 签的证书，**浏览器不信任**（让浏览器接受证书的做法见第 18 章 "Observing the service mesh"）。
> ② 索引默认以 **`logstash`** 命名是**历史原因**，尽管实际用的是 **Fluentd**。
> ③ ES 概念对照：index ≈ 数据库；type/row/column ≈ table/document/property。

#### 19.5 Analyzing the log records（p1019）

先用 Kibana 的**可视化**搞清楚"到底收集到了哪些类型的日志"：按 Namespace 分，再按容器分（饼图）。

1. hamburger 菜单 → **Visualize Library** → **Create new visualization** → 选 **Lens**
2. 左上角确认索引模式是 `logstash-*`
3. 旁边的 **Stacked bar** 下拉改为 **Pie**
4. 用 **time picker**（时间选择器，点日历图标调整）把区间放宽 —— 截图用 **Last 15 minutes**
5. 在 *Search field names* 输入 `kubernetes.namespace_name.keyword`
6. 把该字段拖到中间大框 *Drop some fields here to start* → 立刻渲染出按 Namespace 分的饼图
   - 可见 `kube-system`、`istio-system`、`logging`、以及我们自己的 `hands-on`

> [!info] 建议复习原书图表：第 1020 页 - 图 19.4
> 按 Kubernetes Namespace 划分的日志饼图：确认四大 Namespace 的日志都被采集到了。

7. 再搜 `kubernetes.container_name.keyword` 并拖进去 → 饼图改为按 **Namespace + 容器名** 分

> [!info] 建议复习原书图表：第 1021 页 - 图 19.5
> 按 Namespace + 容器细分后，能找到我们自己微服务的日志；其中**绝大部分来自 product-composite**。

8. 点右上角 **Save** → Title 如 `hands-on-visualization`、Description 如 `This is my first visualization in Kibana`
9. *Add to dashboard* 选 **New** → **Save and go to Dashboard**
10. 在 dashboard 页再点 **Save**，命名为 `hands-on-dashboard` → 之后可从 hamburger 菜单的 **Dashboard** 直接回来

> [!tip] 更多分析玩法
> Kibana 还有大量分析功能，参考 https://www.elastic.co/guide/en/kibana/7.12/dashboard.html

#### 19.6 Discovering the log records from microservices（p1023）

核心：**用 trace ID 作为 correlation ID**，找出一次外部 API 请求在所有参与微服务中的相关日志。

先造日志 —— 本章给四个微服务都加了一行 **INFO** 级日志（处理 get 请求开始时）：

```java
// product-composite
LOG.info("Will get composite product info for product.id={}", productId);
// product
LOG.info("Will get product info for id={}", productId);
// recommendation
LOG.info("Will get recommendations for product with id={}", productId);
// review
LOG.info("Will get reviews for product with id={}", productId);
```

操作步骤：

```bash
# 1) 取 token
ACCESS_TOKEN=$(curl -k https://writer:secret@minikube.me/oauth2/token \
  -d grant_type=client_credentials -s | jq .access_token -r)

# 2) 造一个只含基本信息的商品（productId=1234）
curl -X POST -k https://minikube.me/product-composite \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  --data '{"productId":1234,"name":"product name 1234","weight":1234}'

# 3) 再读一次，产生查询日志
curl -H "Authorization: Bearer $ACCESS_TOKEN" -k 'https://minikube.me/product-composite/1234'
```

在 Kibana 中：

| 步骤 | 操作 |
| --- | --- |
| 1 | hamburger 菜单 → **Discover**（作者环境显示 **1,436** 条记录，时间区间 Last 15 minutes；直方图显示时间分布，下方表格是最近的日志） |
| 2 | 需要时点日历图标调整 time picker |
| 3 | 从左侧 *Available fields* 依次把字段加为表格列（悬停字段出现 **+** 按钮）：**`spring.level` → `kubernetes.namespace_name` → `kubernetes.container_name` → `spring.trace` → `log`** |
| 4 | 可点索引模式框旁的 collapse 图标收起字段列表省空间 |
| 5 | 在左上角搜索框输入 **`log:"product.id=1234"`** → **Update**（按钮也可能叫 Refresh）→ 期望**命中 1 条** |
| 6 | 核对时间戳与容器名 `product-composite`，确认确实来自 product-composite |
| 7 | 鼠标悬停该记录的 `spring.trace` 字段 → 右侧出现两个放大镜（**+ 表示过滤进、- 表示排除**）→ 点 **+** 按 trace ID 过滤 |
| 8 | **清空搜索框**（只保留 trace 过滤）→ **Update** |
| 9 | 再分别悬停 `TRACE`、`DEBUG` 值点 **-** 放大镜，把这两个级别的噪声排除 |
| 10 | 最终看到**期望的 4 条** INFO 日志 —— 参与查询 product 1234 的每个微服务各一条 |

> [!info] 建议复习原书图表：第 1029 页 - 图 19.13
> 过滤条件 = 包含该 trace ID、排除 DEBUG/TRACE，结果正好 4 条 INFO 日志，一一对应 product-composite / product / recommendation / review。

#### 19.7 Performing root cause analyses（p1029）

复用第 13 章引入的 **可编程延迟与随机错误**参数 `faultPercent`，强制 product 微服务抛异常：

```bash
curl -H "Authorization: Bearer $ACCESS_TOKEN" -k \
  https://minikube.me/product-composite/1234?faultPercent=100
```
假装不知道原因（模拟一线支持人员接到用户报障）：

| 步骤 | 操作 |
| --- | --- |
| 1 | 先**删掉此前所有过滤条件**（每个 filter 上的 x 图标） |
| 2 | 用 time picker 选中问题发生的时间段（作者用 15 minutes） |
| 3 | 在字段列表点 `spring.level`（收起了就先展开）→ 在其常用值里点 **ERROR** 旁的 **+** → 只显示该时段 ERROR 日志 |
| 4 | 顶部若干条日志**共享同一个 trace ID** → 这就是值得深挖的 trace ID |
| 5 | 按上一节方法**按该 trace ID 过滤** |
| 6 | **移除 ERROR 级别过滤**，看该 trace 的**全部**记录；从**最旧**的记录往上找可疑项（默认最新在上，可点 Time 列头的小箭头改排序） |
| 7 | 找到 WARN 消息 **`Bad luck, an error occurred`** —— 疑似根因 |
| 8 | 用记录左侧箭头**展开**该记录看详情 |
| 9 | 点 **View surrounding documents** 查看**时间上相邻**的日志 |
| 10 | `Bad luck` 之上紧邻的一条带**栈跟踪**、由 **product 微服务**在 **3 毫秒后**写出的记录（`Something went wrong...`）→ 栈跟踪指向 **`ProductServiceImpl.java` 第 104 行**：`throw new RuntimeException("Something went wrong...");` ← **真正的根因** |
| 11 | 点浏览器返回键回到主页面 |
| 12 | 可把搜索条件与表格布局 **Save** 下来（如先过滤 `hands-on` Namespace），之后用 **Open** 恢复复用 |

> [!warning] 为什么必须"看相邻文档"而不是直接按 trace ID 过滤？
> 多行栈跟踪收集插件 **`fluent-plugin-detect-exceptions` 无法把栈跟踪与 trace ID 关联**，所以按 trace ID 过滤时**栈跟踪不会出现**。只能用 Kibana 的 **View surrounding documents** 按时间邻近来找。

> [!info] 建议复习原书图表：第 1034 页 - 图 19.18
> 根因定位完成：栈跟踪指向 `ProductServiceImpl.java:104` 的 `throw new RuntimeException("Something went wrong...")`。

> [!note] 原书笔误
> 图 **19.15–19.21** 的图注都写成 "**Kiali** web UI"，但内容显然是 **Kibana** 的界面（Kiali 是第 18 章的 mesh 可视化工具）。应为 **Kibana**。

#### 19.8 Summary（p1034）

- 必须把微服务景观中的日志**收集到统一的中央数据库**，才能做分析与检索
- **EFK**：Fluentd 采集（不只采微服务，还采 K8s 集群里各种支撑容器）、Elasticsearch 做文本检索、Kibana 让我们快速理解"收集到了什么"
- 学会了两个关键能力：① 用 **trace ID** 找协作微服务之间的**相关日志**；② **根因分析**，从一条错误消息一路定位到源码行
- 局限：这类分析都是**事后**行为（日志已产生之后）。另一项重要能力是**监控微服务当前健康状态**（硬件资源使用、响应时间等运行时指标）—— 第 20 章展开

#### 19.9 Questions（p1035）

> [!note] 原书本章未附标准答案，以下为基于正文的推导答案；Q1 的截图在语料中无法辨识，标注为"最可能原因"。

1. **用户在 `hands-on` Namespace 搜索最近 30 天的 ERROR 日志，一条都没找到，为什么？**
   → 最可能：EFK 是**刚刚部署**的，Elasticsearch 里只有最近十几分钟的数据；把时间范围拉到 30 天并不会凭空产生记录。其次排查**字段与值是否写对**：日志级别字段是 **`spring.level`**（值 `ERROR` 大写），Namespace 需用 **`kubernetes.namespace_name.keyword`**；另外 ERROR 只在注入 `faultPercent` 后才会产生。
2. **找到一条感兴趣的日志后，如何找出本次外部 API 请求在其它微服务中的相关日志？**
   → 用该记录的 **`spring.trace`（trace ID）** 作为 correlation ID 过滤；再排除 `DEBUG`/`TRACE` 级别降噪。
3. **找到疑似根因的日志后，如何找到指明源码出错位置的栈跟踪？**
   → 按 trace ID 过滤**看不到**栈跟踪（detect-exceptions 插件无法关联 trace ID）；应展开该记录并点 **View surrounding documents**，看时间上紧邻（通常相差几毫秒）的带栈跟踪的记录。
4. **为什么下面这段 Fluentd 配置单独使用不工作？**
   ```
   <match kubernetes.**hands-on**>
     @type rewrite_tag_filter
     <rule>
       key log
       pattern ^(.*)$
       tag spring-boot.${tag}
     </rule>
   </match>
   ```
   → 因为它**缺少前面那段 Istio 分流**：`hands-on` 命名空间的 Pod 里 `istio-proxy` 容器的 tag 同样含 `hands-on`，若没有先被 `<match kubernetes.**istio**>` 截走，sidecar 日志也会被加上 `spring-boot` 前缀，随后被当成 Spring Boot 格式解析而失败。**元素顺序在 Fluentd 配置里是有意义的**；另外若记录中没有 `log` 字段，该 rule 不会命中，记录也不会被重新打 tag。
5. **如何确认 Elasticsearch 已就绪？**
   → `curl https://elasticsearch.minikube.me -sk | jq -r .tagline`，期望 `You Know, for Search`；也可用 `/_all/_count` 看已采集条数。
6. **浏览器突然连不上 Kibana 了，可能是什么原因？**
   → 最可能是 **`minikube tunnel` 进程被终止**（比如关掉了那个终端窗口），集群内 Istio ingress gateway 的 Service 失去外部 IP；其次是 Istio ingress gateway Pod 重启、或证书过期/不被信任。

### 第 20 章 Monitoring Microservices（p1039）

> [!abstract] 本章主线
> 第 19 章解决的是**事后**分析（日志已产生）；本章解决**当前健康状态**：用 **Prometheus**（采集并存储时序数据）+ **Grafana**（可视化与告警）收集、监控性能指标并**自动告警**。
> 关键链路：微服务用 **Micrometer** 在 **:4004/actuator/prometheus** 暴露 Prometheus 格式指标 → Pod 加 4 个 `prometheus.io/*` 注解让 Prometheus **自动发现并抓取** → Kiali / Grafana 出图 → Grafana 定义 **alert** 并邮件通知（本地 maildev 测试邮件服务器）。
> 本章主题（p1039）：Introduction to performance monitoring using Prometheus and Grafana / Changes in source code for collecting application metrics / Building and deploying the microservices / Monitoring microservices using Grafana dashboards / Setting up alarms in Grafana。
> 源码：`$BOOK_HOME/Chapter20`，可与 `$BOOK_HOME/Chapter19` diff。

> [!note] 原书笔误
> p1040 写 "The code examples in this chapter all come from the source code in **`$BOOK_HOME/Chapter19`**"，按上下文应为 **`$BOOK_HOME/Chapter20`**（本章自己的源码目录），否则无法与 Chapter19 做 diff 比对。

#### 20.1 Introduction to performance monitoring using Prometheus and Grafana（p1040）

- 复用第 18 章 "Deploying Istio in a Kubernetes cluster" 中随 Istio 一起部署的 **Prometheus** 与 **Grafana**
- 第 18 章部署的 Istio 配置里已包含 Prometheus 配置，会**自动从 Kubernetes Pod 抓指标**；我们要做的只有两件事：
  1. 在微服务里提供一个**产出 Prometheus 格式指标**的端点
  2. 给 Pod 加**注解**，让 Prometheus 找到该端点地址
- 为演示 Grafana 的告警能力，还要部署一个**本地邮件服务器**

> [!info] 建议复习原书图表：第 1041 页 - 图 20.1
> 系统景观图：Prometheus 依据 Pod 定义上的**注解**从微服务抓指标并入库；用户通过浏览器经 **minikube tunnel** 访问 Kiali、Grafana 的 Web UI，以及邮件服务器的网页查看 Grafana 发出的告警邮件。

> [!warning] 这套 Istio 配置只适用于开发/测试
> 例如 Prometheus 数据库里的性能指标**不会在 Prometheus Pod 重启后存活**。

#### 20.2 Changes in source code for collecting application metrics（p1042）

[[Spring Boot]] 2 通过 **Micrometer**（https://micrometer.io）产出 Prometheus 格式指标。**源码只需一处改动** —— 在 `build.gradle` 加依赖：

```groovy
implementation 'io.micrometer:micrometer-registry-prometheus'
```

- 指标产出在端口 **4004**、URI **`/actuator/Prometheus`**（管理端口在第 18 章已与 API 端口分离）
- 让 Prometheus 找到这些端点 —— 给每个微服务的 Pod 加注解：

```yaml
annotations:
  prometheus.io/scrape: "true"
  prometheus.io/port: "4004"
  prometheus.io/scheme: http
  prometheus.io/path: "/actuator/prometheus"
```

- 为便于区分指标来源，给指标打上微服务名标签 —— 公共配置文件 `config-repo/application.yml`：

```yaml
management.metrics.tags.application: ${spring.application.name}
```

> 结果是每条指标都多一个名为 **`application`** 的 label，取值为标准 Spring 属性 `spring.application.name`。
> 注解写在**各组件 Helm chart 的 `values.yaml`** 里（见 `kubernetes/helm/components`）。

#### 20.3 Building and deploying the microservices（p1043）

与第 19 章 "Building and deploying our microservices" 完全一致：

```bash
cd $BOOK_HOME/Chapter20
eval $(minikube docker-env)
./gradlew build && docker-compose build

kubectl delete namespace hands-on
kubectl apply -f kubernetes/hands-on-namespace.yml
kubectl config set-context $(kubectl config current-context) --namespace=hands-on

for f in kubernetes/helm/components/*; do helm dep up $f; done
for f in kubernetes/helm/environments/*; do helm dep up $f; done

helm install hands-on-dev-env \
  kubernetes/helm/environments/dev-env \
  -n hands-on --wait

minikube tunnel      # 需要 sudo，注意几秒后才会提示输入密码

./test-em-all.bash   # 期望与前面各章相同的通过输出
```

#### 20.4 Monitoring microservices using Grafana dashboards（p1044）

| 工具 | 擅长 |
| --- | --- |
| **Kiali** | 开箱即用的**应用级**指标：每秒请求数、响应时间、错误百分比 |
| **Grafana**（随 Istio 安装） | Istio 专属 dashboards + 可导入社区 dashboard + 自建 dashboard + **告警** |

> 要看**底层硬件资源**使用情况（例如 **Java VM 相关指标**），需要更细的指标 → 用 Grafana。

##### 20.4.1 Installing a local mail server for tests（p1045）

Grafana 可向任意 SMTP 服务器发信；为保持本地化，部署测试邮件服务器 **maildev**：

```bash
kubectl -n istio-system create deployment mail-server --image maildev/maildev:1.1.0
kubectl -n istio-system expose deployment mail-server --port=80,25 --type=ClusterIP
kubectl -n istio-system wait --timeout=60s --for=condition=ready pod -l app=mail-server

# 让 mail server 的 Web UI 能从 Minikube 外部访问（Gateway/VirtualService/DestinationRule
# 已加在 kubernetes/helm/environments/istio-system/templates/expose-mail.yml）
helm upgrade istio-hands-on-addons kubernetes/helm/environments/istio-system -n istio-system
```
- 浏览器打开 https://mail.minikube.me 验证（图 20.3）
- 配置 Grafana 发信：

```bash
kubectl -n istio-system set env deployment/grafana \
    GF_SMTP_ENABLED=true \
    GF_SMTP_SKIP_VERIFY=true \
    GF_SMTP_HOST=mail-server:25 \
    GF_SMTP_FROM_ADDRESS=grafana@minikube.me
kubectl -n istio-system wait --timeout=60s --for=condition=ready pod -l app=Grafana
```

| 变量 | 含义 |
| --- | --- |
| `GF_SMTP_ENABLED` | 允许 Grafana 发邮件 |
| `GF_SKIP_VERIFY`(`GF_SMTP_SKIP_VERIFY`) | 跳过与测试邮件服务器的 SSL 校验 |
| `GF_SMTP_HOST` | 指向 `mail-server:25` |
| `GF_SMTP_FROM_ADDRESS` | 邮件里的 from 地址 |

> [!note] 疑原文小瑕疵
> 等待 Pod 就绪用了 `-l app=Grafana`（首字母大写），而 Istio addons 中 Grafana 的 label 通常为 `app: grafana`；按实际部署的 label 取值即可。

##### 20.4.2 Starting up the load test（p1047）

```bash
ACCESS_TOKEN=$(curl -k https://writer:secret@minikube.me/oauth2/token \
  -d grant_type=client_credentials -s | jq .access_token -r)
echo ACCESS_TOKEN=$ACCESS_TOKEN
siege https://minikube.me/product-composite/1 -H "Authorization: Bearer $ACCESS_TOKEN" -c1 -d1 -v
```
> access token **有效期 1 小时**，过期要重新取。

##### 20.4.3 Using Kiali's built-in dashboards（p1047）

1. 打开 https://kiali.minikube.me（必要时用 `admin/admin` 登录）
2. 左侧 **Workloads** → 点 **product-composite** deployment
3. 在该页面选 **Outbound Metrics** 选项卡 → 看到总体性能图（图 20.4）
4. 打开 https://grafana.minikube.me → 欢迎页上方点 **Home** → 展开 **Istio** 文件夹 → 选 **Istio Mesh Dashboard**（图 20.5）：给出整个 mesh 的**请求速率、响应时间、成功率**概览
5. 点 **product-composite** 服务 → **Istio Service Dashboard**（三行面板），展开 **General** 及其余两行看细节（图 20.6）
6. 点左侧四个方块的 **Dashboard** 图标回到 dashboard 列表

##### 20.4.4 Importing existing Grafana dashboards（p1051）

社区共享 dashboard：https://grafana.com/grafana/dashboards
本书试用的：
- 名称：**JVM (Micrometer) - Kubernetes - Prometheus by Istio**
- ID：**11955** —— https://grafana.com/grafana/dashboards/11955

导入步骤：左侧 **+** → **Import** → *Import via grafana.com* 填 `11955` → **Load** → Prometheus 数据源下拉选 **Prometheus** → **Import**。
查看：右上角 time picker 选 **Last 5 minutes**、刷新率 **5s**；左上角 **Application** 下拉选 `product-composite`。

> [!info] 建议复习原书图表：第 1052 页 - 图 20.7
> JVM dashboard 覆盖 CPU、内存、heap、I/O 等 JVM 指标，以及 requests/second、平均耗时、错误率等 HTTP 指标。

##### 20.4.5 Developing your own Grafana dashboards —— Examining Prometheus metrics（p1053）

先看 Prometheus 到底提供了哪些指标：

```bash
curl https://health.minikube.me/actuator/prometheus -ks
```

其中两个特别值得监控：

| 指标 | 说明 |
| --- | --- |
| **`resilience4j_circuitbreaker_state`** | **Resilience4j** 报告的**断路器状态** |
| **`resilience4j_retry_calls`** | **Resilience4j** 报告的**重试机制**运行情况：成功/失败 × 有无重试，共 4 个值 |

> 指标都带 **`application`** label（来自 `management.metrics.tags.application`），据此区分微服务。
> 目前用过的 dashboard **没有一个用 Resilience4j 指标** → 下面自建一个。

##### 20.4.6 Creating the dashboard（p1054）

**① 建空 dashboard**：左侧 **+** → **Dashboard** → 齿轮 **Dashboard settings** → Name 填 **`Hands-on Dashboard`** → 左上角返回 → time picker 选 **Last 5 minutes** → 刷新率 **5s**

**② Circuit Breaker 面板**：**+ Add new panel** → Panel title `Circuit Breaker` → 三个 query：

| Query | 表达式 | Legend |
| --- | --- | --- |
| A | `resilience4j_circuitbreaker_state{state="closed"}` | `{{state}}` |
| B | `resilience4j_circuitbreaker_state{state="open"}` | `{{state}}` |
| C | `resilience4j_circuitbreaker_state{state="half_open"}` | `{{state}}` |

> Legend 用 `{{state}}`，图例里会给涉及的微服务标上**名字与 Namespace**。

**③ Retry 面板**：title `Retry` → query A：

```
rate(resilience4j_retry_calls_total[30s])
```
- retry 指标是 **counter**（只增不减），直接看没意义；用 **`rate()`** 转成**每秒速率**，时间窗 **30s** 用于计算均值
- Legend 填 **`{{kind}}`** —— 这样才能把 4 个 kind 分开：

| kind 值 | 含义 |
| --- | --- |
| `successful_without_retry` | 一次成功，未重试 |
| `successful_with_retry` | 重试后成功 |
| `failed_without_retry` | 失败，未重试 |
| `failed_with_retry` | 重试后仍失败 |

**④ 排列面板**：拖右下角调整大小、拖标题栏移动位置（图 20.11）→ 顶部 **Save**（名字 `Hands-on Dashboard`）

##### 20.4.7 Trying out the new dashboard（p1058）

> 先在运行 Siege 的窗口按 **Ctrl + C** 停掉负载测试。

**测试断路器指标** —— 连续 4 次必定失败的请求打开断路器（同第 13 章做法）：

```bash
for ((n=0; n<4; n++)); do curl -o /dev/null -skL -w "%{http_code}\n" \
  https://minikube.me/product-composite/1?delay=3 -H "Authorization: Bearer $ACCESS_TOKEN" -s; done
```
- 期望：**3 个 500 + 最后 1 个 200** —— 连续 3 次错误打开断路器，最后一个 200 是 product-composite 检测到断路后的 **fail-fast** 响应
- 面板上 `closed` 掉到 **0**、`open` 变 **1**；**10s 后**转 half-open（`half_open=1`、`open=0`），准备试探请求

再发 4 次正常请求关闭断路器：

```bash
for ((n=0; n<4; n++)); do curl -o /dev/null -skL -w "%{http_code}\n" \
  https://minikube.me/product-composite/1?delay=0 -H "Authorization: Bearer $ACCESS_TOKEN" -s; done
```
- 全部 200，`closed` 回到 1

> [!tip] 指标偶发不上报
> 作者偶尔遇到刚建好 dashboard 时断路器指标不显示；若一分钟后仍没有，重跑一次上面的命令重新打开断路器即可。

**测试重试指标** —— 用较低的 `faultPercent` 触发重试而**不触发**断路器：

```bash
while true; do curl -o /dev/null -s -L -w "%{http_code}\n" -H "Authorization: Bearer $ACCESS_TOKEN" \
  -k https://minikube.me/product-composite/1?faultPercent=10; sleep 3; done
```
- 每 3 秒一次调用，10% 请求失败 → 重试机制介入；几分钟后可见**大部分 successful_without_retry，约 10% successful_with_retry**（图 20.13）

> [!tip] 随时查断路器状态
> ```bash
> curl -ks https://health.minikube.me/actuator/health \
>   | jq -r .components.circuitBreakers.details.product.details.state
> ```
> 返回 `CLOSED` / `OPEN` / `HALF_OPEN`。

> [!note] 原书笔误
> p1061 写 "we will use the **`faultPercentage`** parameter"，但 API 参数与第 13 章一致，实际是 **`faultPercent`**（代码与命令均为 `faultPercent`）。

##### 20.4.8 Exporting and importing Grafana dashboards（p1063）

典型诉求：① 把 dashboard 定义**存成源码进 Git**；② 迁移到 QA / 生产等其他 Grafana 实例。用 **Grafana API** 导出/导入。

先理解两种 ID：

| ID | 说明 |
| --- | --- |
| `id` | **自增**，只在单个 Grafana 实例内唯一 |
| `uid` | 可跨实例使用；**出现在 dashboard URL 里**，只要 uid 不变链接就不变；新建时由 Grafana 随机生成 |

> [!warning] 导入前必须把 `id` 置为 `null`
> 导入时若 `id` 有值，Grafana 会尝试**更新**已存在的 dashboard；要在一个"没装过该 dashboard"的实例上测试导入，必须清空 `id`。

```bash
# 1) 从浏览器 URL 找 uid，例如 https://grafana.minikube.me/d/YMcDoBg7k/hands-on-dashboard
ID=YMcDoBg7k

# 2) 导出为 JSON，并把 id 置为 null
curl -sk https://grafana.minikube.me/api/dashboards/uid/$ID | jq \
  '.dashboard.id=null' > "Hands-on-Dashboard.json"

# 3) 在 UI 中删除：Dashboards → Manage → 勾选 Hands-on Dashboard → 红色 Delete → 确认

# 4) 从 JSON 重新导入
curl -i -XPOST -H 'Accept: application/json' -H 'Content-Type: application/json' -k \
    'https://grafana.minikube.me/api/dashboards/db' \
    -d @Hands-on-Dashboard.json
```
- 导入后 **URL 仍然有效**（因为 uid 未变）
- 由于重试测试的请求循环还在跑，重新导入的 dashboard 应报告与之前相同的指标
- API 文档：https://grafana.com/docs/grafana/v7.2/http_api/dashboard/#get-dashboard-by-uid
- **继续下一节前记得 Ctrl + C 停掉请求循环**

#### 20.5 Setting up alarms in Grafana（p1065）

> 能监控很有价值，但**能定义自动告警更重要** —— 免去人工盯盘。

##### 20.5.1 Setting up a mail-based notification channel（p1065）

左侧 **Alerting**（铃铛图标）→ **Notification channels** → **Add channel**：

| 配置项 | 值 |
| --- | --- |
| Name | `mail` |
| Type | `Email` |
| Email address | 任意（反正只会发到本地测试邮件服务器） |
| Notification settings | 展开后选 **Default (Use this notification for all alerts)** |

→ **Test** 发一封测试邮件 → **Save** → Dashboard → Manage → 回到 `Hands-on Dashboard` → 到邮件服务器网页确认收到测试邮件（图 20.15）

##### 20.5.2 Setting up an alarm on the circuit breaker（p1067）

**创建 alert**：点 **Circuit Breaker** 面板标题 → **Edit** → **Alert** 选项卡（铃铛）→ **Create Alert**：

| 字段 | 值 |
| --- | --- |
| Evaluate every | `10s` |
| For | `0m` |
| WHEN | `max()` |
| OF | `query(A, 10s, now)` |
| IS ABOVE → 改为 **IS BELOW** | `0.5` |

> 含义：**A（closed 状态）在过去 10 秒内降到 0.5 以下就告警**。断路器闭合时 A=1，否则为 0 → 即"断路器不再是闭合状态"就告警。
> 下方 **Notifications** 确认发到默认通道（前面定义的 mail）。→ **Save**（note 如 "Added an alarm"）→ 返回。

**创建 alert list 面板**：**Add panel** → **Add new panel** → Panel title `Circuit Breaker Alerts` → Visualization 选 **Alert list** → Options：Show = **Recent state changes**、Max items = **10**、勾选 **Alerts from this dashboard** → 返回 → 调整布局 → **Save**（note 如 "Added an alert list"）。

> [!info] 建议复习原书图表：第 1070 页 - 图 20.18
> 含 Retry、Circuit Breaker 与 alert list 三个面板的布局；此时断路器健康（绿心），alert list 为空。

##### 20.5.3 Trying out the circuit breaker alarm（p1071）

```bash
# 1) 必要时重新取 token（1 小时有效）
ACCESS_TOKEN=$(curl -k https://writer:secret@minikube.me/oauth2/token \
  -d grant_type=client_credentials -s | jq .access_token -r)

# 2) 打开断路器
for ((n=0; n<4; n++)); do curl -o /dev/null -skL -w "%{http_code}\n" \
  https://minikube.me/product-composite/1?delay=3 -H "Authorization: Bearer $ACCESS_TOKEN" -s; done

# 3) 关闭断路器（模拟问题已解决）
for ((n=0; n<4; n++)); do curl -o /dev/null -skL -w "%{http_code}\n" \
  https://minikube.me/product-composite/1?delay=0 -H "Authorization: Bearer $ACCESS_TOKEN" -s; done
```

| 现象 | 断路器打开后 | 断路器闭合后 |
| --- | --- | --- |
| 面板标题图标 | **红色破碎的心** | 绿色心 |
| 图上的竖线 | **红线**标出 alert 事件时刻 | **绿线**标出 OK 事件时刻 |
| alert list | 新增一条 alert 事件 | 新增一条 OK 事件 |
| 邮件服务器 | 收到告警邮件（图 20.20） | 收到恢复邮件（图 20.22） |

#### 20.6 Summary（p1075）

- [[Kubernetes]] 环境中用 **Prometheus** 采集性能指标；给 Pod 加少量 Prometheus **注解**即可**自动抓取**
- 微服务侧用 **Micrometer** 产出 Prometheus 格式指标
- 用随 Istio 安装的 **Kiali** 与 **Grafana** dashboard 监控；Kiali 偏应用级，Grafana 可到 JVM 级
- 消费 Grafana 社区共享 dashboard；也能自建 dashboard（本书用 **Resilience4j** 的断路器与重试指标）
- 用 **Grafana API** 导出/导入 dashboard（注意 `id` vs `uid`）
- 定义 **alert** 并配置通知（本地 maildev 收邮件）

> [!question] 引出下一章
> 接下来两章（21、22）是 macOS / Windows 安装说明，已熟悉可跳过；最后一章介绍用 **Spring Native**（写作时仍为 beta）把 Java 微服务**编译成二进制可执行文件**，启动时间缩短到零点几秒，代价是**构建更复杂、更耗时**。

#### 20.7 Questions（p1076）

1. **要让微服务产出可供 Prometheus 消费的指标，需要改哪些源码？**
   → 只需在 `build.gradle` 加 `implementation 'io.micrometer:micrometer-registry-prometheus'`；再给 Pod 加 4 个 `prometheus.io/*` 注解（scrape/port 4004/scheme http/path `/actuator/prometheus`）。
2. **`management.metrics.tags.application` 配置参数的作用？**
   → 给每条指标加一个名为 `application` 的 label，值为 `spring.application.name`（微服务名），便于在 Prometheus/Grafana 中区分指标来源。
3. **要分析"CPU 占用高"的支持工单，应先看哪个 dashboard？**
   → 看 **JVM (Micrometer)**（ID 11955）这类含 **CPU/内存/heap/I/O** 指标的 dashboard（Kiali 与 Istio dashboard 只有应用级指标）。
4. **要分析"API 响应慢"的支持工单，应先看哪个 dashboard？**
   → 看 **Kiali 的 Outbound Metrics** 或 Grafana 的 **Istio Service Dashboard / Istio Mesh Dashboard**（请求速率、响应时间、成功率）；也可用 JVM dashboard 的 HTTP 请求平均耗时。
5. **counter 类指标（如 Resilience4j 的 retry 指标）有什么问题？怎么才能有效监控？**
   → counter **只增不减**，画出来是一条永远上升的线，无法反映当前状况；用 PromQL 的 **`rate()`** 把它转成**每秒速率**（本书用 `rate(resilience4j_retry_calls_total[30s])`，30s 为计算均值的时间窗）。
6. **图 20.23 里发生了什么？**（灰度图看不清，书里给了提示）
   → 断路器状态依次经历 **half_open → open → open → half_open → half_open → closed**；重试机制先是**一批请求大多数 `failed_without_retry`、少部分 `successful_without_retry`**（问题期），随后**第二批请求全部 `successful_without_retry`**（恢复期）。

### 第 21 章 Installation Instructions for macOS（p1079）

> [!abstract] 本章定位
> 纯工具安装章节（macOS + Intel CPU）。主题只有三项：**Technical requirements / Installing tools / Accessing the source code**。全部命令跑在 macOS Big Sur + bash 上。
> 最有价值的不是 brew 命令本身，而是作者的**版本控制观点**：`minikube`、`kubectl`、`istioctl` **不要用 brew 装最新版**，因为三者对 Kubernetes 版本的支持必须互相兼容。

#### 21.1 Technical requirements（p1079）

- 环境：MacBook Pro、**macOS Big Sur**、shell 用 **bash**；用 zsh 的话先切：`/bin/bash`
- Windows 用户走第 22 章（WSL 2 + Ubuntu）

#### 21.2 Installing tools（p1080）

工具清单与下载页：

| 工具 | 下载/文档 |
| --- | --- |
| Git | https://git-scm.com/downloads |
| Docker Desktop for Mac | https://hub.docker.com/editions/community/docker-ce-desktop-mac/ |
| Java | https://adoptopenjdk.net/installation.html |
| curl | https://curl.haxx.se/download.html |
| jq | https://stedolan.github.io/jq/download/ |
| Spring Boot CLI | https://docs.spring.io/spring-boot/docs/2.5.2/reference/html/getting-started.html#getting-started.installing.cli |
| Siege | https://github.com/JoeDog/siege#where-is-it |
| Helm | https://helm.sh/docs/intro/install/ |
| kubectl | https://kubernetes.io/docs/tasks/tools/install-kubectl-macos/ |
| Minikube | https://minikube.sigs.k8s.io/docs/start/ |
| Istioctl | https://istio.io/latest/docs/setup/getting-started/#download |

写作本书时使用的版本：

| 工具 | 版本 | 工具 | 版本 |
| --- | --- | --- | --- |
| Git | v2.24.3 | Spring Boot CLI | v2.5.2 |
| Docker Desktop for Mac | v3.3.1 | Siege | 4.0.7 |
| Java | v16.0.1 | Helm | 3.4.2 |
| curl | v7.64.1 | kubectl | 1.20.5 |
| jq | v1.6 | Minikube | 1.18.1 |
| — | — | Istioctl | 1.9.3 |

> [!warning] 为什么 minikube/kubectl/istioctl 不用 Homebrew
> Homebrew 难以**精确控制版本**；而这三者支持的 Kubernetes 版本必须互相匹配，一律装最新极易导致 Minikube / Kubernetes / Istio 版本互不兼容。
> - Istio 支持的 K8s 版本：https://istio.io/latest/about/supported-releases/#support-status-of-istio-releases
> - Minikube 选择 K8s 版本：https://minikube.sigs.k8s.io/docs/handbook/config/#selecting-a-kubernetes-version
> Apple Silicon Mac 上命令应当也可用；不行就按上面链接自行安装。

##### 21.2.1 Installing Homebrew（p1081）

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
brew --version     # 期望类似 Homebrew 3.1.1
```
> 安装 Homebrew 会顺带安装 **Xcode 命令行工具**（如未安装），因此可能较慢。

##### 21.2.2 Using Homebrew to install tools（p1082）

macOS 自带 curl；git 随 Xcode 命令行工具装上。用 brew 装 Docker、Java、jq、Spring Boot CLI、Helm、Siege：

```bash
brew tap spring-io/tap && \
brew tap AdoptOpenJDK/openjdk && \
brew install --cask adoptopenjdk16 && \
brew install jq && \
brew install spring-boot && \
brew install helm && \
brew install siege && \
brew install --cask docker
```
> brew 版本 **低于 v2.6** 时，需把 `brew install --cask` 换成 `brew cask install`。

##### 21.2.3 Install tools without Homebrew（p1082）

```bash
# kubectl
curl -LO "https://dl.k8s.io/release/v1.20.5/bin/darwin/amd64/kubectl"
sudo install kubectl /usr/local/bin/kubectl
rm kubectl

# minikube
curl -LO https://storage.googleapis.com/minikube/releases/v1.18.1/minikube-darwin-amd64
sudo install minikube-darwin-amd64 /usr/local/bin/minikube
rm minikube-darwin-amd64

# istioctl
curl -L https://istio.io/downloadIstio | ISTIO_VERSION=1.9.3 TARGET_ARCH=x86_64 sh -
sudo install istio-1.9.3/bin/istioctl /usr/local/bin/istioctl
rm -r istio-1.9.3
```

> [!tip] 就想用最新版（有版本不兼容风险）
> ```bash
> brew install kubernetes-cli && brew install istioctl && brew install minikube
> ```

##### 21.2.4 Post-installation actions（p1083）

**① Java** —— 在登录脚本里设置 `JAVA_HOME`：

```bash
echo 'export JAVA_HOME=$(/usr/libexec/java_home -v16)' >> ~/.bash_profile
source ~/.bash_profile
```
> 若不用 `~/.bash_profile`，请换成你实际使用的登录脚本（如 `~/.zshrc`）。

**② Docker** —— 资源建议：**把大部分 CPU 分给 Docker 但留几个**（全部分给 Docker 会导致跑测试时电脑无响应）、内存 **10 GB**（若可用）。前面几章 6 GB 也够，但越往后加的特性越多，Docker host 需要的内存越大。

配置路径：确保 Docker daemon 已启动（Spotlight 或 Finder 的 Applications）→ 点状态栏 Docker 图标 → **Preferences…** → **Resources** 选项卡设置 CPUs / Memory（图 21.1）→ **General** 选项卡可勾 **Start Docker Desktop when you log in**（图 21.2）→ 点 **Apply & Restart**。

##### 21.2.5 Verifying the installations（p1085）

```bash
git version && \
docker version -f json | jq -r .Client.Version && \
java -version 2>&1 | grep "openjdk version" && \
curl --version | grep "curl" && \
jq --version && \
spring --version && \
siege --version 2>&1 | grep SIEGE && \
helm version --short && \
kubectl version --client --short && \
minikube version | grep "minikube" && \
istioctl version --remote=false
```

#### 21.3 Accessing the source code（p1086）

```bash
export BOOK_HOME=~/Documents/Microservices-with-Spring-Boot-and-Spring-Cloud-2E
git clone https://github.com/PacktPublishing/Microservices-with-Spring-Boot-and-Spring-Cloud-2E.git $BOOK_HOME
```
- 仓库：https://github.com/PacktPublishing/Microservices-with-Spring-Boot-and-Spring-Cloud-2E
- Java 源码按 **Java SE 8** 编写，在 Docker 容器中用 **Java SE 16 JRE** 运行
- Spring 版本：**Spring Framework 5.3.8 / Spring Boot 2.5.2 / Spring Cloud 2020.0.3**
- 各章示例来自 `$BOOK_HOME/ChapterNN`；**书中代码片段常被编辑过**（删掉注释、import、日志语句等无关部分）

##### 21.3.1 Using an IDE（p1087）

推荐支持 [[Spring Boot]] 开发的 IDE：**Visual Studio Code**、**Spring Tool Suite**、**IntelliJ IDEA Ultimate Edition**；但不跟随本书操作时**不需要** IDE。

##### 21.3.2 The structure of the code（p1087）

每章包含若干 Java 项目（每个微服务 + 每个 Spring Cloud 服务各一个）外加几个被共用的 library 项目。**第 14 章项目最多**，结构如下：

```text
├── api
├── microservices
│   ├── product-composite-service
│   ├── product-service
│   ├── recommendation-service
│   └── review-service
├── spring-cloud
│   ├── authorization-server
│   ├── config-server
│   ├── eureka-server
│   └── gateway
└── util
```

所有项目用 **Gradle** 构建，遵循 Gradle 标准目录约定：

```text
├── build.gradle
├── settings.gradle
└── src
    ├── main
    │   ├── java
    │   └── resources
    └── test
        ├── java
        └── resources
```
> 参考：https://docs.gradle.org/current/userguide/organizing_gradle_projects.html

### 第 22 章 Installation Instructions for Microsoft Windows with WSL 2 and Ubuntu（p1089）

> [!abstract] 本章定位
> 在 Windows 上复刻 macOS 的开发环境：用 **WSL 2 + Ubuntu 20.04** 跑一个 Linux 服务器，所有本书命令**无需改动**即可执行（少数需要改的地方，各章会明确指出，例如访问本地 K8s 集群要用**另一个 host 和 port**）。
> 主题：Technical requirements / Installing tools（Windows 侧 + Linux 侧）/ Accessing the source code。

#### 22.1 Technical requirements（p1090）

- WSL 2 要求 **Windows 10 v1903 或更高**；本书在 **Windows 10 v1909** 上验证
- Linux 服务器用 **Ubuntu 20.04**，shell 用 **bash**
- Windows ↔ Linux 集成：文件可互相访问；Linux 服务器里 `localhost` 上的端口**在 Windows 的 localhost 上同样可用** → 可以用 Windows 浏览器打开 Linux 里跑的 Web 应用
- WSL 2 文档：https://docs.microsoft.com/en-us/windows/wsl/

#### 22.2 Installing tools（p1090）

**Windows 侧要装**：

| 工具 | 链接 |
| --- | --- |
| WSL 2 | https://docs.microsoft.com/en-us/windows/wsl/install-win10 |
| Ubuntu 20.04 in WSL 2 | https://www.microsoft.com/en-us/p/ubuntu-2004-lts/9n6svws3rx71 |
| Windows Terminal | https://www.microsoft.com/en-us/p/windows-terminal/9n0dx20hk701 |
| Docker Desktop for Windows | https://hub.docker.com/editions/community/docker-ce-desktop-windows/ |
| Visual Studio Code + Remote WSL 扩展 | https://code.visualstudio.com 、 https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-wsl |

**Linux 服务器侧要装**：Git、Java、curl、jq、Spring Boot CLI、Siege、Helm、kubectl、Minikube、Istioctl
（Helm 走 apt：https://helm.sh/docs/intro/install/#from-apt-debianubuntu；kubectl 走 linux：https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/）

版本：

| 工具 | 版本 | 工具 | 版本 |
| --- | --- | --- | --- |
| Windows Terminal | 1.7.1033 | jq | v1.6 |
| Visual Studio Code | 1.55.0 | Spring Boot CLI | v2.5.2 |
| Docker Desktop for Windows | v3.3.1 | Siege | **4.0.4** |
| Git | v2.25.1 | Helm | **3.5.3** |
| Java | v16 | kubectl | 1.20.5 |
| curl | v7.68.0 | Minikube | 1.18.1 |
| — | — | Istioctl | 1.9.3 |

> 与第 21 章的差异：macOS 用 jq v1.6、Siege **4.0.7**、Helm **3.4.2**、curl v7.64.1、Git v2.24.3。

##### 22.2.1 Installing WSL 2（p1092）

较新的 Windows 10 可一条命令 `wsl --install`；本书覆盖到 v1903 的旧版：

```powershell
# 1) 以管理员身份打开 PowerShell，启用 WSL 与虚拟机平台
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart

# 2) 重启电脑

# 3) 更新 WSL 2 Linux 内核：下载并运行
#    https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi

# 4) 在 PowerShell 中把 WSL 2 设为默认版本
wsl --set-default-version 2
```

##### 22.2.2 Installing Ubuntu 20.04 on WSL 2（p1092）

- 可选发行版：https://aka.ms/wslstore
- 直接到 Ubuntu 20.04：https://www.microsoft.com/store/apps/9n6svws3rx71
- 下载后启动，一两分钟后会要求设置 Linux 服务器的**用户名与密码**

##### 22.2.3 Installing Windows Terminal（p1093）

- 安装：https://aka.ms/terminal
- 优势：**多标签**、**标签内多窗格**、**多种 shell**（CMD / PowerShell / bash for WSL 2 / Azure CLI）
- 启动后点菜单向下箭头，可看到已配置好直接进 Linux 服务器（图 22.1）；选 **Ubuntu-20.04** 即进入 bash
- 默认工作目录是 **Windows 的 home**（如 `/mnt/c/Users/magnus`），用 `cd` + `pwd` 确认并切到 **Linux 服务器自己的文件系统**里的 home（图 22.2）

##### 22.2.4 Installing Docker Desktop for Windows（p1094）

1. 从 https://hub.docker.com/editions/community/docker-ce-desktop-windows/ 下载安装
2. 安装中若询问是否启用 WSL 2，选 **yes**
3. 从 Start 菜单启动 Docker Desktop
4. Docker 菜单 → **Settings** → **General** 选项卡：勾选 **Use the WSL 2 based engine**；建议同时勾选 **Start Docker Desktop when you log in**（图 22.3）
5. 点 **Apply & Restart**

##### 22.2.5 Installing Visual Studio Code and its extension for Remote WSL（p1095）

1. 从 https://code.visualstudio.com 安装 VS Code；**Select Additional Tasks 时勾选 Add to PATH** —— 这样才能在 Linux 服务器里用 `code` 命令打开文件夹
2. 从 Start 菜单启动 VS Code
3. 安装 **Remote WSL** 扩展：https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-wsl
   （VS Code 与 WSL 2 集成详见 https://code.visualstudio.com/docs/remote/wsl）

##### 22.2.6 Installing tools using apt install（p1096）

> Ubuntu 已自带 `git` 与 `curl`；其余用 `apt install`、`sdk install` 或 `curl` + `install`。

```bash
sudo apt update
sudo apt install -y jq
sudo apt install -y zip
sudo apt install -y unzip
sudo apt install -y siege

# Helm
curl https://baltocdn.com/helm/signing.asc | sudo apt-key add -
sudo apt install -y apt-transport-https
echo "deb https://baltocdn.com/helm/stable/debian/ all main" \
  | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list
sudo apt install -y helm

# OpenJDK 16（AdoptOpenJDK）
wget -qO - https://adoptopenjdk.jfrog.io/adoptopenjdk/api/gpg/key/public \
  | sudo apt-key add -
sudo add-apt-repository --yes https://adoptopenjdk.jfrog.io/adoptopenjdk/deb/
sudo apt install -y adoptopenjdk-16-hotspot
```

> [!note] 原书排版瑕疵
> p1097 的 `sudo add-apt-repository ––yes ...` 用的是长破折号 `––`，实际应为 **双连字符 `--yes`**。

##### 22.2.7 Installing the Spring Boot CLI using sdk install（p1097）

用 **SDKman**（https://sdkman.io）：

```bash
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
sdk version          # 期望类似 SDKMAN5.9.2+613
sdk install springboot 2.5.2
```

##### 22.2.8 Installing the remaining tools using curl and install（p1097）

```bash
# kubectl
curl -LO "https://dl.k8s.io/release/v1.20.5/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm kubectl

# minikube
curl -LO https://storage.googleapis.com/minikube/releases/v1.18.1/minikube-linux-amd64
sudo install -o root -g root -m 0755 minikube-linux-amd64 /usr/local/bin/minikube
rm minikube-linux-amd64

# istioctl
curl -L https://istio.io/downloadIstio | ISTIO_VERSION=1.9.3 TARGET_ARCH=x86_64 sh -
sudo install -o root -g root -m 0755 istio-1.9.3/bin/istioctl /usr/local/bin/istioctl
rm -r istio-1.9.3
```

> [!warning] 同样的版本兼容警告（与第 21 章一致）
> `kubectl` / `minikube` / `istioctl` 三者支持的 Kubernetes 版本必须互相匹配，**一律装最新版容易得到互不兼容的组合**。
> - Istio：https://istio.io/latest/about/supported-releases/#support-status-of-istio-releases
> - Minikube：https://minikube.sigs.k8s.io/docs/handbook/config/#selecting-a-kubernetes-version

##### 22.2.9 Verifying the installations（p1098）

```bash
git version && \
docker version -f json | jq -r .Client.Version && \
java -version 2>&1 | grep "openjdk version" && \
curl --version | grep "curl" && \
jq --version && \
spring --version && \
siege --version 2>&1 | grep SIEGE && \
helm version --short && \
kubectl version --client --short && \
minikube version | grep "minikube" && \
istioctl version --remote=false
```

#### 22.3 Accessing the source code（p1099）

```bash
export BOOK_HOME=~/Microservices-with-Spring-Boot-and-Spring-Cloud-2E
git clone https://github.com/PacktPublishing/Microservices-with-Spring-Boot-and-Spring-Cloud-2E.git $BOOK_HOME

cd $BOOK_HOME
code .            # 用 Windows 上的 VS Code 打开 Linux 服务器里的源码
```
- VS Code 里可通过菜单 **Terminal → New Terminal** 开一个在 Linux 服务器中跑 bash 的终端（图 22.5）
- Java 源码按 **Java SE 8** 编写，容器中用 **Java SE 16 JRE** 运行
- Spring 版本：**Spring Framework 5.3.8 / Spring Boot 2.5.2 / Spring Cloud 2020.0.3**
- 各章示例来自 `$BOOK_HOME/ChapterNN`，书中片段常被删减（注释、import、日志语句等）

#### 22.4 The structure of the code（p1101）

与第 21 章完全相同（**第 14 章项目最多**）：`api` + `microservices/{product-composite, product, recommendation, review}-service` + `spring-cloud/{authorization-server, config-server, eureka-server, gateway}` + `util`；每个项目都是标准 Gradle 结构（`build.gradle` / `settings.gradle` / `src/{main,test}/{java,resources}`）。

> [!question] 引出最后一章
> 下一章（也是最后一章）学习**原生编译（native compile）**微服务，把启动时间缩短到**亚秒级**。

### 第 23 章 Native Compiled Java Microservices（p1103）

> [!abstract] 本章主线
> 把 Java 源码**编译成二进制可执行文件（native image）**：启动显著更快、内存占用更少。工具链 = **Spring Native**（beta）+ **GraalVM** + **GraalVM native-image 编译器**。
> 主题：When to native compile Java source code / Introducing the Spring Native and GraalVM projects / Compiling source code to a native image / Testing with Docker Compose / Testing with Kubernetes。
> 源码：`$BOOK_HOME/Chapter23`，可与 `$BOOK_HOME/Chapter20` diff。

> [!warning] 写作时 Spring Native 仅 **beta**，不建议生产使用
> 本章部分指引会随项目演进而过时；本书构建的微服务景观**并不要求**原生编译，这一章只是展示它的潜力。

#### 23.1 Technical requirements（p1104）

安装工具见第 21 章（macOS）/第 22 章（Windows）。

#### 23.2 When to native compile Java source code（p1104）

| 维度 | 传统 Java（应用服务器时代） | [[微服务]]时代 |
| --- | --- | --- |
| 编译方式 | 源码 → **字节码** → 运行时由 JVM 用 **JIT** 编译器转成目标平台可执行代码 | 构建期就编译成**目标平台的二进制格式**（如 C / Go），即 **AOT 编译** |
| 代价 | JIT 需要时间 → **启动慢** | 构建慢，但**启动极快** |
| 为什么可接受 | 部署后长期运行，启动慢不是问题 | 要求**频繁升级**、按用量**快速扩缩容**、甚至 **scale to zero**（不用时不跑实例、不占资源、不产生成本） |

- 容器化之后，**跨平台**支持的重要性下降（容器镜像本身已屏蔽平台差异，虽然容器仍可跑在不同平台上，但 Linux/x86 占绝对主导）→ **启动速度变得比跨平台更重要**
- 用 **GraalVM native-image 编译器**执行 AOT 编译

> [!tip] 启动变快带来的新场景
> **FaaS**（AWS Lambda / Azure Functions / Google Cloud Function）用 Java 变可行；用 Java 写 **CLI 工具**也成为可行选项。

#### 23.3 Introducing the Spring Native and GraalVM projects（p1105）

##### 23.3.1 Introducing the GraalVM project（p1105）

- Oracle 的高性能 Java VM 及配套工具集合：https://www.graalvm.org ；**2018 年 4 月**发布
- 渊源可追溯到 Oracle Labs 2013 年的论文 *Maxine: An approachable virtual machine for, and in, java*
  （趣闻：**Maxine VM 是元循环（metacircular）的 JVM 实现 —— 它自己就是用 Java 写的**）
- GraalVM 的 VM 是 **polyglot** 的：除 Java / Kotlin / Scala 等 JVM 语言，还支持 JavaScript、C、C++
- 本书聚焦 **native-image 编译器**：把 Java 字节码编译成**特定平台的原生镜像**
- 原生镜像**无需 JVM 即可运行**，内含：编译后的应用类 + 依赖中需要的类 + 一个名为 **Substrate VM** 的运行时系统（负责垃圾回收、线程调度等）

> [!warning] native 编译器的限制
> 由于基于**静态代码分析**，不支持**反射**与**动态代理**；且把 Java 代码编译成原生镜像**相当耗时**。这是有得有失的技术。详见 https://www.graalvm.org/reference-manual/native-image/Limitations/
> 解决办法：GraalVM 提供配置选项，并提供 **tracing agent** —— 观察运行中的 Java 应用对反射/动态代理的使用，**自动生成配置文件**。详见 https://www.graalvm.org/reference-manual/native-image/BuildConfiguration/

##### 23.3.2 Introducing the Spring Native project（p1106）

- Spring 团队投入 **18 个月**，**2021 年 3 月**发布 **beta**：https://spring.io/blog/2021/03/11/announcing-spring-native-beta
- 提供构建插件 **Spring AOT**（支持 Maven 与 Gradle），底层**调用 GraalVM native-image 编译器**完成实际编译
- 插件用 Spring Boot 已有的 `bootBuildImage` **Gradle task** 创建 Docker 镜像；该 task 用 **buildpacks**（不是 Dockerfile）构建镜像；创建 OCI 镜像用的是 **Paketo** 项目
  - Spring Boot buildpacks：https://docs.spring.io/spring-boot/docs/2.5.2/reference/html/features.html#features.container-images.building.buildpacks
  - Paketo：https://paketo.io/docs/builders
- Spring AOT 插件会**自动生成** GraalVM 所需的配置文件；插件帮不上忙的场景（如用反射做 JSON 序列化、使用了尚未被 Spring Native 支持的 Spring 库），由 **native hint 注解**补充
- 支持情况（哪些库可用/不可用/需要 hint 或 tracing agent）：https://docs.spring.io/spring-native/docs/current/reference/htmlsingle/#support

> [!info] buildpacks 小史
> 概念由 **Heroku** 在 **2011** 年提出；**2018** 年 Pivotal 与 Heroku 创建 **Cloud Native Buildpacks**（https://buildpacks.io），同年加入 **CNCF**。
> 严格说，buildpack 按 **OCI Image Format Specification** 产出 **OCI 镜像**（https://github.com/opencontainers/image-spec）；OCI 规范基于 Docker 镜像格式，两者非常相似，容器引擎都支持。

#### 23.4 Compiling source code to a native image（p1108）

##### 23.4.1 Changes in the source code（p1108）

三处改动：① `build.gradle` 加 Spring AOT 插件并调整依赖；② 用**注解**给原生编译器加 hint；③ 加 tracing agent 的运行配置。

**Gradle 构建文件改动**

```groovy
plugins {
    ...
    id 'org.springframework.experimental.aot' version '0.10.1'
}
```

```groovy
// product 微服务
bootBuildImage {
    builder = "paketobuildpacks/builder:tiny"
    imageName = "hands-on/native-product-service"
    environment = [
        "BP_NATIVE_IMAGE" : "true",
        "BP_NATIVE_IMAGE_BUILD_ARGUMENTS" : "--enable-url-protocols=http,https --initialize-at-build-time=sun.instrument.InstrumentationImpl"
    ]
}
```

| 配置 | 含义 |
| --- | --- |
| `builder` | 用哪个 Spring Boot buildpack；本书用 **`paketobuildpacks/builder:tiny`**（体积小、攻击面小） |
| `imageName` | Docker 镜像名；沿用前面各章命名约定，但加 **`native-`** 前缀以区分 |
| `BP_NATIVE_IMAGE: "true"` | 启用原生镜像编译器 |
| `BP_NATIVE_IMAGE_BUILD_ARGUMENTS` | 传给原生编译器的参数（可选参数见 https://www.graalvm.org/reference-manual/native-image/Options/ ） |

为解析 Spring AOT 插件依赖，`settings.gradle` 加：

```groovy
pluginManagement {
    repositories {
        maven { url 'https://repo.spring.io/release' }
        gradlePluginPortal()
    }
}
```

> [!warning] 本章被迫放弃的库（Spring Native 尚不支持）
> - **`resilience4j`** → 本章**没有**断路器、重试、超时（time limiter）
> - **`spring-cloud-binder-stream-rabbit`** → 只用 **Kafka binder**
> - **`spring-cloud-sleuth`** → **无法**产生**分布式追踪**数据
>
> 由于移除了 RabbitMQ binder，property 文件与测试类里的 `spring.cloud.stream.defaultBinder` 改为 **`kafka`**。
> `BP_NATIVE_IMAGE_BUILD_ARGUMENTS` 的各服务取值来自**反复试错**（跑不通就加参数）；作者希望随着项目成熟不再需要试错。

##### 23.4.2 Providing native hints as annotations（p1110）

**场景一：JSON 解析（Jackson 用反射）**

```java
@TypeHint(types = Product.class, fields = {
  @FieldHint(name = "productId", allowWrite = true),
  @FieldHint(name = "name", allowWrite = true),
  @FieldHint(name = "weight", allowWrite = true),
  @FieldHint(name = "serviceAddress", allowWrite = true)
})
```
→ 要让 Jackson 能从 JSON 文档创建 `Product` 对象，必须**为每个字段显式允许写访问**。

**场景二：注入 Spring Bean 用的是类而不是接口**

Spring Native 支持以**接口**方式（方法参数）注入 Bean；若注入的是**类**，必须提供 `@ClassProxyHint`。全书只有一处：`ProductCompositeServiceImpl` 的构造器注入 `ProductCompositeIntegration`：

```java
public ProductCompositeServiceImpl(
  ServiceUtil serviceUtil, 
  ProductCompositeIntegration integration) {
```
```java
@ClassProxyHint(targetClass = ProductCompositeIntegration.class, interfaces = {
  ProductService.class,
  RecommendationService.class,
  ReviewService.class,
  org.springframework.aop.SpringProxy.class,
  org.springframework.aop.framework.Advised.class,
  org.springframework.core.DecoratingProxy.class
})
```

> 所有必需的 hint 注解都加在**各微服务的主类**上。

##### 23.4.3 When underlying frameworks and libraries don't support native compilation（p1111）

用 **GraalVM native image tracing agent**（并非万能，必须针对具体用例实测）。让 tracing agent 观察 **JUnit 测试**的执行：

```groovy
test {
    useJUnitPlatform()
    jvmArgs '-agentlib:native-image-agent=access-filter-file=src/test/resources/access-filter.json,config-output-dir=native-image-agent-output'
}
```

`access-filter.json` 列出应被 tracing agent **排除**的包/类（通常是运行时用不到的测试相关类）：

```json
{ "rules":
  [
    {"excludeClasses": "org.apache.maven.surefire.**"},
    {"excludeClasses": "net.bytebuddy.**"},
    {"excludeClasses": "org.apiguardian.**"},
    {"excludeClasses": "org.junit.**"},
    {"excludeClasses": "org.gradle.**"},
    {"excludeClasses": "org.mockito.**"},
    {"excludeClasses": "org.springframework.test.**"},
    {"excludeClasses": "org.springframework.boot.test.**"},
    {"excludeClasses": "org.testcontainers.**"},
    {"excludeClasses": "se.magnus.microservices.core.product.MapperTests"},
    {"excludeClasses": "se.magnus.microservices.core.product.MongoDbTestBase"},
    {"excludeClasses": "se.magnus.microservices.core.product.PersistenceTests"},
    {"excludeClasses": "se.magnus.microservices.core.product.ProductServiceApplicationTests"}
  ]
}
```

- `config-output-dir` 指定的目录会生成配置文件，**人工审阅后手动移到 `src/main/resources/META-INF/native-image/`**，供 GraalVM 编译器读取
- 三个 core 微服务已经做过这一步（配置已就位）；**product-composite 不需要** tracing agent 帮助，所以其构建文件里的 `jvmArgs` 已被**注释掉**（保留为 `// jvmArgs ....`）

##### 23.4.4 Installing the tracing agent（p1113）

**macOS**：

```bash
brew install --cask graalvm/tap/graalvm-ce-java11
export JAVA_HOME=/Library/Java/JavaVirtualMachines/graalvm-ce-java11-21.1.0/Contents/Home
export PATH=$JAVA_HOME/bin:"$PATH"
java -version
gu install native-image
native-image --version
```
- 安装路径 `/Library/Java/JavaVirtualMachines`（会要求输入密码）；作者环境为 `graalvm-ce-java11-21.1.0`
- 期望 `java -version` 输出 `openjdk version "11.0.11" 2021-04-20` + `OpenJDK Runtime Environment GraalVM CE 21.1.0 (build 11.0.11+8-jvmci-21.1-b05)`
- macOS 若拒绝运行（提示文件损坏 / "the developer cannot be verified"）：
  ```bash
  sudo xattr -r -d com.apple.quarantine /Library/Java/JavaVirtualMachines/graalvm-ce-java11-21.1.0
  ```
- **Gradle 在独立进程中跑 test**，因此要把 `JAVA_HOME`/`PATH` 两行**写进 Bash 启动文件**（如 `~/.bash_profile`），否则 test 任务找不到 tracing agent

**Ubuntu under WSL 2**：

```bash
mkdir -p <MY_FOLDER_FULL_PATH>
cd <MY_FOLDER_FULL_PATH>

graalvm_version=21.1.0
graalvm_archive=graalvm-ce-java11-linux-amd64-${graalvm_version}
graalvm_folder=graalvm-ce-java11-${graalvm_version}
curl -L https://github.com/graalvm/graalvm-ce-builds/releases/download/vm-${graalvm_version}/${graalvm_archive}.tar.gz > ${graalvm_archive}.tar.gz
tar -xvf ${graalvm_archive}.tar.gz
rm ${graalvm_archive}.tar.gz

export JAVA_HOME=$PWD/${graalvm_folder}
export PATH=$JAVA_HOME/bin:$PATH

gu install native-image
native-image --version
```
启动文件里加：
```bash
export graalvm_version=21.1.0
export graalvm_folder=graalvm-ce-java11-${graalvm_version}
export JAVA_HOME=<MY_FOLDER_FULL_PATH>/${graalvm_folder}
export PATH=$JAVA_HOME/bin:$PATH
```

> [!note] 原书排版瑕疵
> `brew install –cask graalvm/tap/graalvm-ce-java11`（p1113）用的是长破折号，实际应为 **`--cask`**。

##### 23.4.5 Running the tracing agent（p1116）

```bash
# 1) 去掉构建文件里 jvmArgs 前的 // 注释，启用 tracing agent
# 2) 跑测试（用 --no-daemon 避免内存不足）
cd $BOOK_HOME/Chapter23
./gradlew :microservices:product-service:test --no-daemon
# 3) 生成的文件位于 microservices/product-service/native-image-agent-output/
#    jni-config.json / proxy-config.json / reflect-config.json
#    resource-config.json / serialization-config.json
# 4) 与 src/main/resources/META-INF/native-image/ 下的文件对比确认
# 5) 再把 // 注释加回去，禁用 tracing agent
```

> [!warning] 为什么必须 `--no-daemon`
> Gradle daemon 默认 **heap 上限 512 MB**，对 tracing agent 来说**不够**；用 `--no-daemon` 避免 OOM。

##### 23.4.6 Creating the native images（p1117）

```bash
# 1) 确保 Docker Desktop 至少有 10 GB 内存
# 2) 内存 < 32 GB 的话先停掉 Minikube
minikube stop
# 3) 确保 Docker client 连的是 Docker Desktop 而不是 Minikube
eval $(minikube docker-env -u)

# 4) 编译 product 服务
./gradlew :microservices:product-service:bootBuildImage --no-daemon

# 5) 编译其余三个
./gradlew :microservices:product-composite-service:bootBuildImage --no-daemon
./gradlew :microservices:recommendation-service:bootBuildImage --no-daemon
./gradlew :microservices:review-service:bootBuildImage --no-daemon

# 6) 验证镜像
docker images | grep "hands-on/native-.* latest"
```

- 编译在 **Docker 容器**中进行；首次运行还要**下载 GraalVM native 编译器** → 作者的 MacBook 上**首次 20–30 分钟**，之后约 **15 分钟**
- 成功标志：`Successfully built image 'docker.io/hands-on/native-product-service:latest'`（过程中会有一大堆 warning / error 输出，属正常）

> [!warning] 构建失败 `exited with code 137`
> 说明 **Docker 内存耗尽**（137 = 被 OOM kill）。

#### 23.5 Testing with Docker Compose（p1118）

新增 `docker-compose-kafka-native.yml`：拷贝自 `docker-compose-kafka.yml`，**去掉 `build` 选项**，并把镜像名换成 `native-` 前缀的那些。
（每个 Kafka topic 配 **2 个分区** → 每个 core 微服务 2 个实例 + 1 个 product-composite = **7 个**微服务实例，见第 7 章）

**先用 JVM 版做基线**：

```bash
cd $BOOK_HOME/Chapter23
eval $(minikube docker-env -u)
./gradlew build -x generateAot -x generateTestAot 
docker-compose build

export COMPOSE_FILE=docker-compose-kafka.yml
docker-compose up -d mysql mongodb kafka zookeeper auth-server gateway
docker-compose up -d

docker-compose logs product-composite product review recommendation product-p1 review-p1 recommendation-p1 | grep ": Started"

USE_K8S=false HOST=localhost PORT=8443 HEALTH_URL=https://localhost:8443 ./test-em-all.bash

docker stats --no-stream
docker compose down
```

> [!note] 构建 JVM 版时要禁用 Spring AOT 任务
> `./gradlew build -x generateAot -x generateTestAot` —— 这两个新任务在这一步不需要。

**再测原生版**：

```bash
export COMPOSE_FILE=docker-compose-kafka-native.yml
docker-compose up -d mysql mongodb kafka zookeeper auth-server gateway
docker-compose up -d
docker-compose logs product-composite product review recommendation product-p1 review-p1 recommendation-p1 | grep ": Started"
USE_K8S=false HOST=localhost PORT=8443 HEALTH_URL=https://localhost:8443 ./test-em-all.bash
docker stats --no-stream
docker compose down
```

**实测对比（7 个实例同时启动）**：

| 指标 | JVM 版 | 原生版 |
| --- | --- | --- |
| 启动时间 | **24–32 秒** | **0.4–0.8 秒** |
| 跑完测试后内存占用 | **约 220–330 MB** | **约 80–100 MB** |

> [!info] 建议复习原书图表：第 1122–1123 页 - 图 23.5 / 图 23.6
> 原生版启动 0.4–0.8 秒、内存 80–100 MB，相比 JVM 版的 24–32 秒、220–330 MB 是**数量级**的改善。

> [!note] 两个注意事项
> ① 由于本章 **Resilience4j** 不可用，**断路器相关的测试不会被执行**。
> ② 有时微服务与 Kafka 要**花一分钟**才就 topic/分区达成一致，期间跑测试会报 `Dispatcher has no subscribers for channel 'unknown.channel.name'` 之类的错误 → **等一分钟后重跑**测试脚本即可。
> ③ 要更准确地对比 CPU 与内存，还需要做**更真实的负载测试**（超出本书范围）。

#### 23.6 Testing with Kubernetes（p1124）

部署到 K8s 前，要把此前用的 **RabbitMQ 换成 Kafka + Zookeeper**（本章新增了它们的 Helm chart）：

```text
kubernetes/helm/
├── components
│   ├── kafka
│   └── zookeeper
└── environments
    └── dev-env-native
```

> [!tip] Kafka 用 **StatefulSet** 而不是 Deployment
> 在 Minikube 上用 Deployment 部署 Kafka 只能得到"用 NodePort 之类的变通方案"这种不理想的结果。
> **StatefulSet 与 Deployment 的差别**（都用于管理 Pod）：StatefulSet 面向**分布式有状态负载**（Pod 的身份很重要，如 MongoDB、Kafka）：
> - 每个 Pod 有**自己的 DNS 名**
> - 需要配套 **headless Service**（`spec.clusterIP: None`，Service 本身**没有 IP**，其 DNS 名解析为 StatefulSet 管理的各 Pod 的 DNS 名）
> - 挂盘时：StatefulSet 为每个 Pod 创建**各自的 PersistentVolume**（Deployment 则是所有 Pod 共享同一个）
> 本章用 StatefulSet 建一个 **三节点 Kafka 集群**。

由于本书**没有 Docker registry**，不能 push 镜像；改用 `docker save` / `docker load` 把镜像从 Docker Desktop **导入 Minikube**：

```bash
# 1) 从 Docker Desktop 导出
docker save hands-on/native-product-composite-service:latest -o native-product-composite.tar
docker save hands-on/native-product-service:latest -o native-product.tar
docker save hands-on/native-recommendation-service:latest -o native-recommendation.tar
docker save hands-on/native-review-service:latest -o native-review.tar

# 2) 启动 Minikube（若之前停了）；也可顺手停掉 Docker Desktop 省内存
minikube start

# 3) 导入 Minikube
eval $(minikube docker-env)
docker load -i native-product-composite.tar
docker load -i native-product.tar
docker load -i native-recommendation.tar
docker load -i native-review.tar

# 4) 删除 tar 包
rm native-product-composite.tar native-product.tar native-recommendation.tar native-review.tar
```

部署与验证：

```bash
docker-compose build auth-server
docker pull zookeeper:3.4.14
docker pull wurstmeister/kafka:2.12-2.5.0

kubectl delete namespace hands-on
kubectl apply -f kubernetes/hands-on-namespace.yml
kubectl config set-context $(kubectl config current-context) --namespace=hands-on

for f in kubernetes/helm/components/*; do helm dep up $f; done
for f in kubernetes/helm/environments/*; do helm dep up $f; done

helm upgrade --install hands-on-dev-env-native \
  kubernetes/helm/environments/dev-env-native \
  -n hands-on --wait

minikube tunnel

kubectl logs -f -l app=kafka        # 等 Kafka 选出各分区 leader，作者环境最多 2 分钟

./test-em-all.bash

kubectl logs -l app=product-composite --tail=-1 | grep ": Started"

kubectl get pods -o jsonpath="{.items[*].spec.containers[*].image}" | xargs -n1 | grep hands-on
```

探索 **headless Service** 的 DNS：

```bash
kubectl exec kafka-0 -it -- nslookup kafka.hands-on.svc.cluster.local
# → 解析出集群中每个 broker Pod 的 DNS 名（headless service 的预期行为）

kubectl exec kafka-0 -it -- nslookup kafka-2.kafka.hands-on.svc.cluster.local
# → 解析出第三个 broker Pod 的 IP
```

> [!note] `helm upgrade --install` 比 `helm install` 更适合脚本化
> 未安装则 insert，已安装则 upgrade —— 类似关系数据库里的 **upsert**。
> （原书 p1127 写作 `helm upgrade -install`，单连字符应为 **`--install`**。）

- K8s 中 Pod 的启动时间约 **0.8 秒**（与 Docker Compose 一致；因为还要启动 Istio proxy sidecar，可能略有额外延迟）
- 镜像检查可见：**除 auth-server 外**所有容器用的都是 `native` 前缀镜像

#### 23.7 Summary（p1129）

- 在构建文件里声明 Spring Native 插件 + 提供 native hints，即可生成原生镜像；插件会把这些独立可执行文件**打包成可直接使用的 Docker 镜像**
- 主要收益：**启动显著更快 + 内存更少**（7 实例同时启动：原生**亚秒级** vs JVM 至少 **25 秒**；跑完测试后内存**只需一半**）
- 本书用到的库大多已被 Spring Native 支持，少数尚未支持；部分场景可用 **tracing agent**（配在 JUnit 测试上运行）生成配置
- Spring Native 写作时**仅 beta**，向 GA 演进过程中会有大量改进
- 用 Docker 镜像替换 JVM 镜像非常容易；Docker Compose 与 Kubernetes 都验证过；K8s 部分还引入了 **StatefulSet**（适合 Kafka 这类有状态负载）
- 全书结束

#### 23.8 Questions（p1130）

1. **Spring Native 与 GraalVM 两个项目是什么关系？**
   → **GraalVM** 提供 native-image 编译器（把字节码 AOT 编译成平台原生镜像）；**Spring Native** 是 Spring 团队的项目，提供 **Spring AOT 构建插件**（Maven/Gradle），**底层调用 GraalVM native-image 编译器**，并为 Spring 应用自动生成所需配置、提供 native hint 注解，最后用 `bootBuildImage` + buildpacks 打包成 Docker 镜像。
2. **tracing agent 怎么用？**
   → 在 `build.gradle` 的 `test {}` 里加 `jvmArgs '-agentlib:native-image-agent=access-filter-file=...,config-output-dir=native-image-agent-output'`，跑 `./gradlew :microservices:product-service:test --no-daemon`（禁用 daemon 避免 512MB heap 不够）；生成的 `jni-config.json` / `proxy-config.json` / `reflect-config.json` / `resource-config.json` / `serialization-config.json` 经人工审阅后**手动移到 `src/main/resources/META-INF/native-image/`**。
3. **JIT 与 AOT 编译的区别？**
   → **JIT（Just in Time）**：源码先编译成字节码，运行时由 JVM 在**目标平台上**转成可执行代码（跨平台好，但启动慢）；**AOT（Ahead of Time）**：**构建期**就把源码编译成目标平台的二进制格式（像 C / Go），启动快，但失去"一次构建到处运行"的便利（容器时代这个代价变小了）。
4. **什么是 native hint？**
   → 给 GraalVM 原生编译器的补充信息。因为编译器基于**静态分析**、不支持反射与动态代理，需要用注解显式告知，例如 `@TypeHint` + `@FieldHint(allowWrite = true)`（让 Jackson 能反射创建/写入对象）、`@ClassProxyHint`（注入的是类而非接口时生成代理）。
5. **原生编译对内存与启动时间有什么影响？**
   → 启动从 **24–32 秒**降到 **0.4–0.8 秒**（亚秒级）；跑完测试后内存从 **220–330 MB** 降到 **80–100 MB**（约一半）。
6. **Kubernetes 的 Deployment 与 StatefulSet 有什么区别？**
   → StatefulSet 面向**分布式有状态负载**（如 Kafka、MongoDB）：每个 Pod 有**稳定身份与自己的 DNS 名**、配套 **headless Service**（`clusterIP: None`，解析到各 Pod）、挂 PersistentVolume 时**每 Pod 一块盘**；Deployment 则所有 Pod 无身份差别、共享同一个 PersistentVolume。

### 书末附加内容（p1131–1152）

- **packt.com 订阅广告**（p1131）：Packt 数字图书馆，7,000+ 图书与视频
- **Other Books You May Enjoy**（p1133–1135）：
  - *Git for Programmers*（Jesse Liberty，ISBN 9781801075732）
  - *Mastering TypeScript, 4th Edition*（Nathan Rozentals，ISBN 9781800564732）
  - Packt 招募作者：authors.packtpub.com
- **Index**（p1137–1152）：字母序索引，条目形如 `access tokens / acquiring 324`、`zero-downtime updates / blue/green deployment, running 582` 等，可用于**按主题反查页码**。
> [!warning] 索引页码是**原书印刷页码**，不是 PDF 页码
> 两者相差 **406**（例如 PDF 第 997 页左下角印的是 `[ 591 ]`，PDF 第 1103 页印的是 `[ 697 ]`）。所以索引里的 `324` ≈ PDF 第 **730** 页；本笔记中所有 `（pXXX）` 用的都是 **PDF 页码**。

---

## 复习检查清单

> [!question] 自测（能答出要点即算掌握；答不出就翻回对应章节）
>
> **【基础与拆分】**
> 1. 微服务相对单体，在"自治性/独立部署/故障隔离/技术异构"上分别带来什么收益，又引入哪些新复杂度？（Ch1）
> 2. [[Spring Boot]] 的 **fat-jar**、自动配置、`@SpringBootTest` + `WebTestClient` 测试切片分别解决什么问题？（Ch2–3）
> 3. 三个核心微服务（product / recommendation / review）+ 一个 composite 的分工与 API 组合方式？为什么 composite 要自己有集成层？（Ch3）
>
> **【Docker 与编排底座】**
> 4. 容器与 VM 的本质差别（OS 级虚拟化 vs 完整 Guest OS）？Docker 三要素（image / container / registry）与 `docker-compose` 的 service-network-volume 模型？（Christudas Ch7–9）
> 5. Docker Compose 里 **`depends_on` 只能保证启动顺序不能保证就绪**，本书用什么方式等待依赖服务可用？（healthcheck / 重试循环）
>
> **【Spring Cloud 四大件】**
> 6. **服务网关** Spring Cloud Gateway 的 **Route / Predicate / Filter** 三要素？`lb://` 与直接 `http://` 的差别？（Ch10、Ch16）
> 7. **Eureka** 服务发现：客户端如何注册、如何查、`eureka.client.serviceUrl.defaultZone` 怎么配？为什么迁到 K8s 后可以直接删掉？（Ch9、Ch16）
> 8. Ch11 的安全栈四层：**HTTPS（自签证书）→ Eureka HTTP Basic → OAuth 2.0/OIDC 授权服务器（端口 9999）→ 资源服务器 JWT 校验**；`SCOPE_` 前缀从哪来？OAuth 2.1 废弃了哪两种模式？
> 9. Config Server 的 **config-first vs discovery-first**、`spring.config.import: "configserver:"` 为何取代 `bootstrap.yml`、`{cipher}` 加解密流程？（Ch12）
> 10. **Resilience4j** 三件套参数：断路器（`slidingWindowSize: 5` / `failureRateThreshold: 50` / `waitDurationInOpenState: 10000` / `permittedNumberOfCallsInHalfOpenState: 3`）、TimeLimiter（`2s`）、Retry（`maxAttempts: 3`）。**为什么 retry 的目标操作必须幂等？** `ignoreExceptions` 里排除 `InvalidInputException`/`NotFoundException` 的理由？（Ch13）
> 11. **分布式追踪**：trace vs span、`spring.sleuth.sampler.probability` 默认值是多少、为什么生产不能设 1.0？RabbitMQ/Kafka 两种 sender 怎么切？（Ch14）
>
> **【Kubernetes 迁移】**
> 12. K8s 抽象清单：Pod / Deployment / ReplicaSet / **Service** / **Ingress** / Namespace / **ConfigMap** / **Secret** / **DaemonSet** / **StatefulSet** 各自用途？（Ch15、Ch23）
> 13. **第 16–17 章的"三替换"**：K8s Service 替 Eureka（Java 源码零改动）、ConfigMap+Secret 替 Config Server、Ingress 替 Spring Cloud Gateway。各自的关键配置是什么？
> 14. 优雅停机三件套：`server.shutdown: graceful` + `spring.lifecycle.timeout-per-shutdown-phase` + **liveness/readiness 探针**；为什么 readiness 要 include `rabbit, db, mongo` 而 liveness 不要？
> 15. Helm 的 **chart / library chart / common / components / environments** 分层，以及 `$common`/`$overrides`/`merge`/`with` 的覆盖机制？（Ch16）
>
> **【Istio 服务网格】**
> 16. 控制平面（istiod）与数据平面（Envoy sidecar + ingress/egress gateway）的分工？自动注入与 `istioctl kube-inject` 的区别？（Ch18）
> 17. Istio 六类 API 对象：**Gateway / VirtualService / DestinationRule / PeerAuthentication / RequestAuthentication / AuthorizationPolicy**，各自管什么？
> 18. 用 VirtualService 做 **故障注入**（`abort` / `delay`）与 **零停机部署**（canary 用 `X-group: test` 头、blue/green 用权重 + subset `old`/`new`）的配置套路？
>
> **【可观测性三支柱收尾】**
> 19. EFK：Fluentd 的 **`<source>` / `<filter>` / `<match>`** 三类元素与 `rewrite_tag_filter` 改 tag 再 re-emit 的路由思路；为什么按 trace ID 过滤**看不到**栈跟踪？（Ch19）
> 20. Prometheus + Grafana：Pod 的 4 个 `prometheus.io/*` 注解、Micrometer 依赖、`management.metrics.tags.application`；counter 指标为什么要用 `rate()`？导出/导入 dashboard 时为什么要把 `id` 置为 `null` 而保留 `uid`？（Ch20）
> 21. 原生编译：JIT vs AOT、`@TypeHint`/`@ClassProxyHint` 的作用、tracing agent 怎么用；实测启动与内存的差距数量级？（Ch23）

> [!tip] 一条复习捷径：按"替换链"串起来背
> Eureka → K8s Service；Config Server → ConfigMap/Secret；Spring Cloud Gateway → Ingress → Istio ingress gateway；Zipkin → Jaeger；Resilience4j → Istio outlier detection/fault injection。**每替换一步，问自己"Java 源码改了什么、yml 改了什么、manifest 加了什么"**。

---

## 相关笔记

- [[微服务]] —— 全书主题；拆分原则、自治性、故障隔离
- [[Spring Boot]] —— 微服务实现底座（Ch2–7、23）
- **Spring Cloud** —— Gateway / Config Server / Sleuth 等分布式能力（Ch8–14）
- **Eureka** —— 服务发现，后被 K8s Service 取代（Ch9、Ch16）
- **服务网关** —— Spring Cloud Gateway → Ingress → Istio Gateway（Ch10、17、18）
- **Resilience4j** —— 断路器 / 重试 / 超时（Ch13、Ch20 指标）
- **分布式追踪** —— Spring Cloud Sleuth + Zipkin → Istio + Jaeger（Ch14、18）
- [[Docker]] —— 容器化与 Docker Compose 编排（Christudas Ch7–9、Larsson Ch4）
- [[Kubernetes]] —— 部署底座：Service / ConfigMap / Secret / Ingress / StatefulSet（Ch15–17、23）
- **Istio** —— 服务网格：安全、弹性、流量管理与可观测性（Ch18）
- **Elasticsearch** —— EFK 集中日志的存储与检索层（Ch19）
- **Prometheus** / **Grafana** —— 指标采集、可视化与告警（Ch20）
- **OAuth 2.0** / **JWT** —— API 安全与访问令牌（Ch11、Ch18）
- **Helm** —— K8s 打包与部署（Christudas Ch12、Larsson Ch16–18）

