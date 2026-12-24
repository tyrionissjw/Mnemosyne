---
title: "Ansible: Up and Running, 3rd Edition"
source: "Ansible Up and Running 3rd Edition.pdf"
author: "Bas Meijer, Lorin Hochstein, René Moser"
tags:
  - 运维/DevOps
  - Ansible/配置管理
  - Ansible/Playbook
  - IaC/自动化
  - 复习笔记
date: 2026-09-25
type: review-note
pages: 473
status: 精读完成
rating: 核心必复习
source_chars: 817740
---

# Ansible: Up and Running, 3rd Edition

> [!abstract] 全书主线
> 一本书回答三个递进问题：**① Ansible 是什么、为什么好用**（第 1 章）→ **② 怎么写 Ansible**（第 2-11 章：安装 → Playbook → Inventory → 变量/Facts → 部署实战 → 调试 → Roles → 复杂 Playbook → 主机/运行控制）→ **③ 怎么把 Ansible 用成工程化体系**（第 12-24 章：Windows、容器/docker、Molecule 测试、Collections、镜像打包、云基础设施、Callback 插件、自定义模块、性能加速、网络安全、CI/CD、Ansible Automation Platform、最佳实践）。
>
> 全书的"隐藏主线"是**声明式 + 幂等（idempotent）**：每一个 task 描述的都是"主机**应该处于**什么状态"，而不是"要执行什么命令"。理解了这一点，**幂等性**、**handler**、**Jinja2** 模板、`changed` 状态、`--check` 模式、`ansible-lint`、Molecule 幂等测试这些散落各章的机制就全都串起来了。
>
> 贯穿全书的实战样例是 **Mezzanine**（一个 Django 博客应用）：第 6 章介绍架构，第 7 章写成一个大 playbook，第 9 章重构成 roles，第 14 章用 Molecule 测试它。**同一套应用三种写法**是全书最值得反复对比的部分。

> [!info] 页码说明
> 笔记所有标题与"建议复习原书图表"里的页码，均已统一为**原书印刷页码**（即纸质书页眉/页脚上的数字），可直接按页码翻书。
> 语料中的 `<<<PAGE n>>>` 是 **PDF 物理页码**，正文部分与印刷页码的换算关系是**固定的 +22**：**印刷页码 = PDF 页码 − 22**（逐章校验：第 1 章 PDF p23 = 印刷 p1；第 12 章 PDF p255 = p233；第 23 章 PDF p421 = p399；第 24 章 PDF p441 = p419，24 章全部一致）。
> 目录概览表的最后一列给出该章起始页的 PDF 物理页码，便于回查语料。前言按罗马数字计（xvii）。

---

## 目录概览

| 章 | 标题 | 印刷页 | PDF 物理页 | 一句话定位 |
|---|---|---|---|---|
| — | Preface to the Third Edition（第三版前言） | xvii | p19 | 第三版新增了 6 章：容器、Molecule、Collections、创建镜像、云基础设施、CI/CD |
| 1 | Introduction（简介） | 1 | p23 | Ansible 是什么、怎么工作、为什么"简单但够用" |
| 2 | Installation and Setup（安装与配置） | 15 | p37 | pip / 容器 / Vagrant 测试环境 / ansible.cfg |
| 3 | Playbooks: A Beginning（Playbook 入门） | 35 | p57 | YAML 语法陷阱 + 第一个 NGINX playbook |
| 4 | Inventory: Describing Your Servers（主机清单） | 61 | p83 | INI/YAML inventory、行为参数、动态 inventory |
| 5 | Variables and Facts（变量与事实） | 87 | p109 | 变量优先级、registered vars、facts、魔法变量 |
| 6 | Introducing Mezzanine: Our Test Application | 105 | p127 | 被测应用架构：Nginx + Gunicorn + Postgres + Supervisor |
| 7 | Deploying Mezzanine with Ansible | 111 | p133 | 一个长 playbook 跑通完整部署 |
| 8 | Debugging Ansible Playbooks | 143 | p165 | SSH 排障、debug/assert、--check/--diff、tags |
| 9 | Roles: Scaling Up Your Playbooks | 159 | p181 | 把大 playbook 拆成可复用 role + Galaxy |
| 10 | Complex Playbooks（复杂 Playbook） | 177 | p199 | 过滤器、lookup、复杂循环、include/import、block、vault |
| 11 | Customizing Hosts, Runs, and Handlers | 209 | p231 | 模式/策略/批处理/高级 handler |
| 12 | Managing Windows Hosts | 233 | p255 | WinRM + PowerShell 模块 |
| 13 | Ansible and Containers | 243 | p265 | docker_image/container、多容器编排 |
| 14 | Quality Assurance with Molecule | 259 | p281 | role 的 lint + converge + idempotence + verify |
| 15 | Collections | 273 | p295 | 安装、使用、开发 collection |
| 16 | Creating Images | 279 | p301 | Packer + Vagrant + 云镜像 + Docker 镜像 |
| 17 | Cloud Infrastructure（AWS/EC2） | 293 | p315 | 动态 inventory、VPC、安全组、起实例 |
| 18 | Callback Plug-ins | 321 | p343 | 输出插件、ARA、通知聚合插件 |
| 19 | Custom Modules | 331 | p353 | 模块调用协议、Python/Bash 实现模块 |
| 20 | Making Ansible Go Even Faster | 355 | p377 | SSH 多路复用、pipelining、Mitogen、fact cache、async |
| 21 | Networking and Security | 371 | p393 | 网络设备自动化 + 合规/零信任 |
| 22 | CI/CD and Ansible | 383 | p405 | Jenkins 集成、role 的 CI、staging |
| 23 | Ansible Automation Platform | 399 | p421 | AAP/AWX、Execution Environment |
| 24 | Best Practices | 419 | p441 | 全书原则收拢 |
| — | Bibliography（参考文献 28 条） | 425 | p447 | 按本书章节重排的延伸阅读书单 |
| — | Index（原书索引，未展开） | 427 | p449 | 术语→页码对照表，约 20 余页，无新增内容 |

> [!warning] 原书正文的章节交叉引用与目录不一致（第 3 版增章后未更新）
> 第 1 章正文里的"另见第 X 章"几乎全是**旧版残留**，按本书目录核对应为：
>
> | 正文原话 | 位置 | 实际所在章节 |
> |---|---|---|
> | "In **Chapter 7**, we will discuss roles" | p28 | **第 9 章** Roles（第 7 章是部署 Mezzanine） |
> | "write your own plug-ins (see **Chapter 10**) and modules (**Chapter 12**)" | p31 | 插件 **第 10 章** ✓；自定义模块 **第 19 章**（第 12 章是 Windows） |
> | "managing thousands of nodes with Ansible (see **Chapter 12**)" | p33 | **第 20 章** Making Ansible Go Even Faster |
> | "We'll discuss it（ansible-vault）in detail in **Chapter 8**" | p34 | **第 10 章** Encrypting Sensitive Data with ansible-vault |
> | "Ansible Tower, which we cover in **Chapter 19**" | p35 | **第 23 章** Ansible Automation Platform（第 19 章是 Custom Modules） |
>
> 复习时以目录为准，别被正文行文误导。

> [!tip] 复习路线建议
> - **第一遍（上手）**：第 1 → 3 → 4 → 5 章。这一遍的目标是能手写 `playbook + inventory + vars`。
> - **第二遍（工程化）**：第 7 → 9 → 10 → 11 章。重点是把"能跑"变成"能维护"。
> - **第三遍（查漏）**：第 8（排障）、20（性能）、24（最佳实践）是**每次写 playbook 都会用**的工具章。

---

## 第一部分 认识 Ansible：是什么、怎么装、怎么写（第 1-5 章）

### Preface to the Third Edition 第三版前言（p19）

> [!abstract] 前言要点
> 第二版出版于 **2017 年**，到第三版（**2022 年 7 月**，2022-07-12 First Release）之间 Ansible 与 Python 世界变化巨大，且**项目外部**也发生了大事：**Red Hat（Ansible 项目的支持方）被 IBM 收购**——但这并没有让 Ansible 慢下来；云基础设施与容器的发展改变了整个格局。
>
> 第三版相对第二版的增量：**新增 6 章**（容器、Molecule、Ansible collections、创建镜像、云基础设施、CI/CD）；给其他章节补充了大量**软件工程最佳实践与测试框架**内容，用于"**validate code and eradicate guesswork**"（验证代码、消灭臆测）；所有示例代码更新到最新 Ansible 兼容，Python 依赖也全部更新。

| 资源 | 内容 |
|---|---|
| 示例代码仓库 | `https://github.com/ansiblebook` |
| 勘误与补充信息页 | `https://oreil.ly/ansible-3e` |
| 技术提问邮箱 | `bookquestions@oreilly.com` |
| 版权 | Copyright © 2022 Bas Meijer，ISBN **978-1-098-10915-8**，第三版首次发布于 **2022-07-12** |
| 版次历史 | 2014-12 第一版 → 2017-08 第二版 → 2022-07 第三版 |

> [!note] 排版约定（读书时需要分清的两件事）
> - *斜体*：新术语、URL、邮箱、文件名、扩展名。
> - **等宽**：程序清单，以及程序元素（变量、函数名、数据类型、环境变量、关键字）。
> - **等宽粗体**：用户应**照字面输入**的命令或文本。
> - **等宽斜体**：需要由用户按上下文替换的文本。

---

### 第 1 章 Introduction 简介（p1）

> [!abstract] 本章主线
> 一句话背景：今天的 IT 已经不再"往一台机器上装个程序就完事"，所有人正在逐步变成**云工程师（cloud engineer）**——应用是由跑在分布式资源上、通过多种网络协议通信的一堆服务拼起来的（web 服务器、应用服务器、内存缓存、任务队列、消息队列、SQL 数据库、NoSQL 存储、负载均衡器），还要外加冗余、日志/监控/分析等二级服务，以及 IaaS 端点这类第三方服务。手工串这些服务**费时、易错、无聊**，尤其是第三、第四遍的时候；像搭一套 OpenStack 云这样的复杂任务，手工做简直是 **madness**。
>
> 本章回答四件事：**Ansible 能干什么 → 它怎么工作 → 它为什么值得选 → 我需要什么前置知识**。

#### A Note About Versions 关于版本（p2）

| 事实 | 数值 |
|---|---|
| 书稿写作时的最新 Ansible 版本 | **Ansible 5.9.0** |
| Ansible Tower 最近版本内含 | **2.9.27** |
| Ansible 2.8 生命周期结束 | 随 **2.8.20** 于 **2021-04-13** 发布而 EOL |
| 社区规模 | **数千个 module、超过 20,000 个 role** |

- 内容规模失控后，Ansible 的创作者把内容**重组为三部分**：
  1. **Core components** —— Ansible 团队创建的内核组件
  2. **Certified content** —— Red Hat 商业伙伴创建的认证内容
  3. **Community content** —— 全球数千爱好者创建的社区内容
- 书中示例代码跨版本可用，但**版本变化就该测试**——这正是第 14 章（Molecule）的主题。

> [!info] 原书边栏：Ansible 这个名字从哪来
> 科幻梗。**Ansible** 是一种虚构的**超光速通信设备**：Ursula K. Le Guin 在《Rocannon's World》（Ace Books, **1966**）中发明了这个概念，后来 Orson Scott Card 等科幻作家借用；Ansible 联合创始人 **Michael DeHaan** 从 Card 的《Ender's Game》（Tor, **1985**）里取了这个名字——书中 ansible 被用于**远距离同时操控许多飞船**，正好隐喻**操控远程服务器**。

> [!warning] 原书术语歧义：Ansible vs Ansible, Inc.
> "Ansible"同时指**软件**和**运营该开源项目的公司**。本书约定：**软件叫 Ansible，公司叫 Ansible, Inc.**。时间线：Michael DeHaan 创建软件并曾任公司 CTO → **2015 年 10 月 Red Hat 收购 Ansible, Inc.** → **2019 年 IBM 收购 Red Hat**。

#### Ansible: What Is It Good For? Ansible 适合干什么（p2）

原书把 Ansible 的四类用途讲得很清楚（这也是它常被拿来和一大堆工具比较的原因）：

| 用途 | 含义 | 同类工具 | Ansible 的定位 |
|---|---|---|---|
| **配置管理**（configuration management） | 写下服务器的**状态描述**，用工具确保服务器**确实处于**该状态：包装对了、配置文件内容和权限对了、服务跑了 | **Puppet**、**Chef**、**Salt** | 通过 **DSL** 描述服务器状态，属于这一类 |
| **部署**（deployment） | 生成二进制/静态资产 → 拷文件到服务器 → 加配置属性与环境变量 → **按特定顺序**启动服务 | **Capistrano**、**Fabric** | 同样擅长；**一个工具同时干配置管理和部署**，对负责系统集成的人来说更简单 |
| **编排**（orchestration） | 涉及**多台远程服务器**、且事情必须**按特定顺序**发生时做协调。例：先起数据库再起 web；把 web 服务器**一台一台**摘出负载均衡器以实现不停机升级 | — | DeHaan **从一开始就把 Ansible 设计成擅长这个**，它对"控制动作发生的顺序"给了相当简单的模型 |
| **配置供给**（provisioning） | 在公有云语境下指**拉起新的虚拟机实例**或云原生 SaaS | Terraform 等 | 有云模块：EC2、Azure、Digital Ocean、Google Compute Engine、Linode、Rackspace，**以及任何支持 OpenStack API 的云** |

> [!note] Vagrant 的术语陷阱（原书边栏，p25）
> Vagrant 里 **provisioner** 指的是"做配置管理的工具"（所以**它管 Ansible 叫 provisioner**）；而管 **provider** 叫"创建机器的工具"（VirtualBox、VMWare）；**machine** = 虚拟机，**box** = 虚拟机镜像。
> 也就是说：**"provisioning"这个词在 Vagrant 语境和云语境里意思完全不同**，读文档时务必看上下文。

#### How Ansible Works Ansible 如何工作（p4）

> [!info] 建议复习原书图表：第 4 页 - 图 1-1（Running an Ansible playbook to configure three web servers）
> 一句话概括：Alice 用 `ansible-playbook webservers.yml` 配置 `web1/web2/web3` 三台 Ubuntu web 服务器。
> 核心结论是**执行模型不是"每台机器跑完整个脚本"，而是"一个 task 同时在所有主机上跑，全部跑完才进入下一个 task"**——这正是 Ansible 能做多层级编排（multitier orchestration）的根本原因。

- Ansible 里的"脚本"叫 **playbook**；playbook 描述**哪些 hosts**（Ansible 对远程服务器的叫法）要配置，以及**一个有序的 task 列表**。
- 本例的 4 个 task：安装 NGINX → 生成 NGINX 配置文件 → 拷贝安全证书 → 启动 NGINX 服务。

```bash
$ ansible-playbook webservers.yml
```

第一个 task（安装 NGINX 包）在 playbook 里长这样：

```yaml
- name: Install nginx
  package:
    name: nginx
```

**每个 task 的 4 步执行流程**（原书原文，必背）：

1. **生成一个安装 NGINX 包的 Python 脚本**
2. 把脚本**拷贝**到 web1、web2、web3
3. 在 web1、web2、web3 上**执行**该脚本
4. **等**所有主机上的脚本执行完毕

然后进入下一个 task，重复同样四步。三条必须记住的行为：

1. Ansible **跨所有主机并行**运行**每一个 task**
2. Ansible 在进入下一个 task 之前，**会等所有主机都跑完当前 task**
3. Ansible **按你书写的顺序**执行 task

> [!note] 核心考点：Ansible 的"文件传输"本质
> Ansible 无 agent，靠**把临时 Python 脚本 scp 过去、再远程执行**完成工作。这决定了三件事：远程 Linux 主机**必须有 SSH + Python**；Windows 走 **WinRM + PowerShell**；脚本每次都要传输，所以第 20 章（pipelining / SSH 多路复用 / Mitogen）才值得花一整章去优化。

#### What's So Great About Ansible? 为什么选它（p5）

> [!tip] 本章最大考点
> 原书一口气列了 **21 条理由**，归成三个词：**Simple（简单）、Powerful（强大）、Secure（安全）**。下面的每一条都可能出现在"为什么选 Ansible 而不是 XXX"的面试题里，务必逐条能复述。

##### Simple 简单（p5）

Ansible 的设计目标是**极简的安装过程 + 极小的学习曲线**。

###### Easy-to-read syntax 语法易读（p6）

- 用 **YAML** + **Jinja2 模板**，两者都容易上手。
- 原书那个著名类比：**YAML 之于 JSON，就像 Markdown 之于 HTML**。

###### Easy to audit 易于审计（p6）

- 可以用多种方式检视 playbook，例如**列出所有动作与涉及的主机**。
- 干跑（dry run）常用 `ansible-playbook --check`。
- 内建**可插拔的日志**，日志收集器容易接入 → 容易看清"谁在哪里做了什么"。

###### Little to nothing to install on the remote hosts 远程主机几乎不用装东西（p6）

| 主机类型 | 前提条件 |
|---|---|
| Linux | **SSH + Python** |
| Windows | **启用 WinRM**；Ansible 用 **PowerShell** 而非 Python，**无需预装 agent 或任何软件** |
| **控制机**（control machine） | 最好安装 **Python 3.8 或更高**；视所管理资源而定，可能有外部库依赖（有些模块有特定要求） |

###### Ansible scales down 向下也能伸缩（p6）

- 作者用 Ansible 管理**数百个节点**；但真正让人上瘾的是它**规模小的时候也很好用**——可以在 **Raspberry Pi 或一台旧 PC** 上跑，配单节点只要写一个 playbook。
- 原书引用 Alan Kay 的话："**简单的事情应该简单；复杂的事情应该可能。**"

###### Easy to share 易于共享（p6）

> [!warning] 易错点：role 与 collection 谁是复用单元？
> 原书立场非常明确：**如今 Ansible 社区的"主要复用单元"是 collection**（可把 modules、plug-ins、libraries、roles 甚至 playbooks 组织进去，分享到 Ansible Galaxy；也可用 **Automation Hub**（Ansible Tower 的一部分）做内部分享）。
> role 仍然可以作为**独立仓库**分享。注意：原书**不建议**跨场景直接复用别人的 playbook——"每个组织搭服务器的方式都略有不同，最好为自己的组织写 playbook"；看别人 playbook 的**主要价值在于学习它是怎么工作的**，除非你用的产品其厂商是认证伙伴/活跃于 Ansible 社区。

###### System abstraction 系统抽象（p7）

对比用 shell 配一个目录的三条命令：

```bash
mkdir -p /etc/skel/.ssh
chown root:root /etc/skel/.ssh
chmod go-wrx /etc/skel/.ssh
```

Ansible 用 `file` 模块把它抽象成**一个声明式动作**：

```yaml
- name: Ensure .ssh directory in user skeleton
  file:
    path: /etc/skel/.ssh
    mode: '0700'
    owner: root
    group: root
    state: directory
```

- 抽象层带来的收益：**同一套配置管理脚本可以管不同 Linux 发行版**。例如不必关心具体的 `dnf` / `yum` / `apt`，而用 **`package` 抽象**（但要注意**包名可能不同**）。
- 也可以按自己偏好**直接用系统特有的抽象**。
- 作者 Bas 的实践倾向：**尽量避免**写"按操作系统分支做不同动作"的 playbook，而专注于为**实际在用的那套系统**写 playbook。

###### Top to bottom tasks 一次到底（p7）

> [!note] 核心考点：Ansible **不是**收敛式的
> - 配置管理书籍常提 **convergence（收敛）/ eventual consistent state（最终一致状态）**——这一概念与 Mark Burgess 的 **CFEngine** 强相关：**允许系统跑多次**把服务器推向期望状态，**每次运行都更接近**目标。
> - **这一点对 Ansible 并不适用**：Ansible **不会跑多次**去配置服务器；相反，Ansible 的 module 被设计成"**跑一次 playbook 就应该把服务器置为期望状态**"。
> - 记忆锚点：**CFEngine/Puppet 靠收敛，Ansible 靠单次到位 + **幂等性**。**

##### Powerful 强大（p8）

###### Batteries included 自带电池（p8）

- Ansible 当然可以执行任意 shell 命令，但**真正的力量来自丰富的 module**：装包、重启服务、拷配置文件……
- **Module 是声明式的**：你描述"希望服务器处于什么状态"。例如确保存在一个属于 `web` 组、名为 `deploy` 的账号：

```yaml
- name: Ensure deploy user exists
  user:
    name: deploy
    group: web
```

###### Push-based 推模式（p8）

| 步骤 | Chef / Puppet（有 agent，**pull-based**，默认） | **Ansible（push-based，默认）** |
|---|---|---|
| 1 | 你：改配置管理脚本 | 你：改 playbook |
| 2 | 你：把变更推到配置管理**中心服务** | 你：**运行新的 playbook** |
| 3 | 服务器上的 agent：**周期性定时器到点后唤醒** | Ansible：连上服务器并执行改变状态的 module |
| 4 | agent：**连回**中心服务 | — |
| 5 | agent：**下载**新的配置管理脚本 | — |
| 6 | agent：**在本地执行**脚本改变服务器状态 | — |

- push 模式的关键优势："**一运行 `ansible-playbook`，Ansible 立刻连上去干活**"，**你控制变更什么时候发生**，不必等定时器到期；也降低了"定时任务失败导致随机服务器坏掉"的风险。
- 每个 step 都能针对**一台或一组服务器**，少了很多手工登录。

###### Multitier orchestration 多层级编排（p9）

- push 模式让我们可以做多层级编排：一次升级操作中管理**不同组的机器**（监控系统、负载均衡器、数据库、web 服务器分别下发指令，协同工作）。
- 原书断言：**用 pull-based 系统做这件事非常难**。

###### Masterless 无主的（p9）

- pull 模式支持者的理由是"更容易扩展到大量服务器、更容易应对随时上线的机器"；但中心式配置管理系统在**成千上万个 agent 同时拉配置**（尤其需要**多轮才能收敛**）时会慢慢失灵。
- Ansible 提供 **`ansible-pull`** 命令，可以从 GitHub 这样的 **VCS 仓库拉取 playbook**。
- 结论：**Ansible 不需要 master**，但你想用中心系统跑 playbook 也可以。
- 本书**不覆盖 pull 模式**（见官方文档）。

###### Pluggable and embeddable 可插拔、可嵌入（p9）

- Ansible 相当一部分功能来自 **Ansible Plugin System**，其中**最常用的是 Lookup 和 Filter 插件**。
- 一句话区分：**plug-in 给所有 module 提供共用的逻辑与能力；module 给 Ansible 语言引入新的"动词"。**
- 可以写自己的插件（第 10 章）和模块（第 19 章），语言是 Python。
- 可嵌入其他产品：**Kubernetes 与 Ansible Tower 是成功集成的例子**；**Ansible Runner** "是一个工具兼 Python 库，无论是通过容器镜像接口、作为独立工具、还是作为可 import 的 Python 模块，都能帮助你直接与 Ansible 交互或把它作为另一个系统的一部分"。

```python
#!/usr/bin/env python3
import ansible_runner
r = ansible_runner.run(private_data_dir='./playbooks', playbook='playbook.yml')
print("{}: {}".format(r.status, r.rc))
print("Final status:")
print(r.stats)
```

> [!tip] 记忆点
> `private_data_dir='./playbooks'` + `playbook='playbook.yml'` 是 Ansible Runner 的典型调用形态；返回对象的 `r.status` / `r.rc` 是唯一退出状态，`r.stats` 是各主机统计。

###### Works with lots of stuff 覆盖面广（p10）

原书列出的 module 大类别（对应官方文档的 module index）：

```
Cloud      Files       Monitoring      Source Control   Clustering
Identity   Net Tools   Storage         Commands         Infrastructure
Network    System      Crypto          Inventory        Notification
Utilities  Database    Messaging       Packaging        Windows
```

###### Really scalable 真的能扩展（p11）

- 大型企业用 Ansible 在**数万个节点**的生产环境中成功运行，对**服务器动态增减**的环境支持良好。
- 拥有数百个软件团队的组织通常用 **AWX** 或 **Ansible Tower + Automation Hub** 的组合，来获得**可审计性**和基于角色的访问控制（RBAC）带来的安全性。
- 担心 SSH 的可扩展性？**Ansible 使用 SSH multiplexing 优化性能**，已经有人在用 Ansible 管理数千节点（详见第 20 章）。

##### Secure 安全（p11）

###### Codified knowledge 知识固化（p11）

- 把 playbook 想成 **可执行文档（executable documentation）**：它就像是过去用来描述"要敲哪些命令才能部署软件"的 README，**区别在于这些指令永远不会过时，因为它们同时就是要执行的代码**。
- 产品专家可以把最佳实践写进 playbook；**新手用它装产品时就能确信能拿到好结果**。

###### Reproducible systems 可复现的系统（p11）

- 如果你整套系统都用 Ansible 搭起来，它就通过了 Steve Traugott 所说的"**十楼测试（tenth-floor test）**"：
  > "我能不能随便抓一台从没备份过的机器，把它扔出十楼窗外，而不丢失任何运维工作成果？"

###### Equivalent environments 等价环境（p11）

- Ansible 组织内容的方式便于在**合适的层级**上定义配置，因此很容易为 **development / testing / staging / production** 建立各自的设置。
- **staging 环境被设计成尽可能接近生产环境**，好让开发者在变更上线前发现问题。

###### Encrypted variables 加密变量（p12）

- 存密码/token 之类的敏感数据时，**`ansible-vault` 是有效工具**；作者用它**把加密后的变量存在 Git 里**（详见第 10 章）。

###### Secure transport 安全传输（p12）

- Linux 用 **SSH**、Windows 用 **WinRM**，都是被广泛使用的系统管理协议，通过强配置和防火墙规则加固。
- 想要 pull 模式，官方支持 **`ansible-pull`**（本书不覆盖）。

###### Idempotency 幂等性（p12）

> [!note] 核心考点：**幂等性**的定义与收益
> **Module 是幂等的**——幂等意味着**对同一台服务器反复运行同一个 playbook 是安全的**。
> 以上面的 `user` 模块为例：如果 `deploy` 用户**不存在**，Ansible 会创建它；如果**已存在**，Ansible **什么都不做**。
> 相比 homemade shell 脚本（**第二次运行可能产生不同的、非预期的结果**），这是巨大的改进。

###### No daemons 无守护进程（p12）

- **没有 Ansible agent 在端口上监听** → 使用 Ansible **没有额外的攻击面**。
- 但作者明确提醒：**软件供应链环节（Python 库和其他被引入的内容）仍然存在攻击面**。

#### Is Ansible Too Simple? Ansible 是不是太简单了？（p13）

- 流传的批评："**有些用 XYZ 配置管理工具的人把 Ansible 称为『套在 SSH 脚本上的 for 循环』。**"
- 作者的回应（可直接当答题素材）：Ansible 提供的功能远超 shell 脚本；除了**幂等性**，它还有**出色的模板支持**、**在不同作用域（scope）定义变量的能力**；"任何认为 Ansible 等同于写 shell 脚本的人，都没有维护过 nontrivial 的 shell 程序"。只要能选，配置管理任务**永远选 Ansible 而不是 shell 脚本**。

#### What Do I Need to Know? 我需要具备什么知识（p13）

Ansible 让自动化变简单，但它**不是那种能"automagically"帮你做你本来不会做的事情的工具**。假设你熟悉至少一种 Linux 发行版（如 Ubuntu、RHEL/CentOS、SUSE），并且会：

1. 用 **SSH** 连接远程机器
2. 使用 **Bash** 命令行 shell（**管道与重定向**）
3. 安装软件包
4. 使用 **sudo**
5. 检查与设置**文件权限**
6. 启动与停止**服务**
7. 设置**环境变量**
8. 写脚本（**任何语言**）

> [!note] 不需要什么
> **不需要精通任何特定编程语言**。举例：你不需要懂 Python 就能用 Ansible——**除非你想发布自己的 module**。

#### What Isn't Covered 本书不覆盖什么（p14）

| 不覆盖 | 原因 / 去向 |
|---|---|
| **全部 module 的细节** | **超过 3,500 个** module；用命令行工具 **`ansible-doc`** 查看你已安装内容的参考文档与 module index |
| **Jinja2 的高级特性** | 本书只覆盖 Ansible 用的 Jinja2 基础特性（因为作者自己也只记基础用法）；需要高级特性看官方 Jinja2 文档 |
| 主要用于**老版本 Linux** 的特性 | 不深入 |
| 纯粹为了控制篇幅砍掉的特性 | 查官方文档 |

#### Moving Forward 下一站（p14）

本章在通用层面讲清楚了：Ansible 怎么与远程服务器通信、与其他配置管理工具有何不同。后续章节开始动手练。

> [!question] 第 1 章自测
> 1. Ansible 执行一个 task 的 4 个步骤是什么？三条执行语义（并行/同步/顺序）分别怎么描述？
> 2. push-based 与 pull-based 的完整步骤链对比，各自的核心取舍是什么？Ansible 如何兼顾（提示：`ansible-pull`）？
> 3. 为什么说 Ansible **不是收敛式（convergent）**的？与之对照的是谁？
> 4. "十楼测试"是谁提出的、原话是什么？
> 5. 幂等性在 `user` 模块上的具体表现是什么？
> 6. 远程 Linux / Windows / 控制机各自的先决条件分别是什么？
> 7. plug-in 与 module 的区别用一句话怎么说？`ansible_runner.run()` 的关键参数是什么？

### 第 2 章 Installation and Setup 安装与配置（p15）

> [!abstract] 本章主线
> Ansible 用 Python 写成，运行在 **Linux/macOS/BSD** 上，可管理各种系统，**被管侧一般什么都不用装**（Linux/macOS/BSD 有 Python、Windows 有 PowerShell 即可）。所以通常**装在工作站上**，运行 Ansible 的机器推荐 **Python 3.8**。
>
> 本章是一条完整路径：**装 Ansible → 用 **Vagrant** 起一台测试机 → 写 inventory 告诉 Ansible 机器在哪 → 用 ansible.cfg 简化命令行 → 用 ad-hoc 命令验证 → 各种 Vagrant 便利配置 → 生产环境的权限设置**。

#### Installing Ansible 安装 Ansible（p15）

| 场景 | 命令 / 做法 |
|---|---|
| Linux（随便装装） | 各大发行版都已打包，用**原生包管理器**（**可能是较老版本**） |
| macOS | 推荐 Homebrew：`$ brew install ansible` |
| 任意 Unix/Linux/macOS，用 Python 包管理器 | `$ pip3 install --user ansible==2.9.27`，前提是把 **`~/.local/bin` 加入 PATH** |
| 需要对接 Ansible Tower 或 AWX | 工作站上应安装**相同版本的 `ansible-core`** |

> [!note] 关键结论：`pip3` 装的版本决定"带不带电池"
> 用 `pip3` 安装 **2.10 以上**的版本（如 **5.9.0**）会**同时安装所有标准 collections**——**依然是 "batteries included"**（自带电池）。
> 这意味着 2.9 时代的"只装核心、collections 另配"与 5.x 的"装一堆"是**两种分发形态**，选版本时要注意。

**多项目必备：virtualenv**（原书边栏，p38）

```bash
$ python3 -m venv .venv --prompt A
$ source .venv/bin/activate
(A)
```

- 激活期间 shell 提示符会变成 `(A)` 作为提醒；输入 `deactivate` 退出虚拟环境。
- 目的：**不干扰系统 Python、不弄脏用户环境**，每个项目只装需要的依赖。

> [!warning] 易错点：Windows 能不能做控制机？
> **Windows 不被官方支持用来运行 Ansible**，但你可以**完整地远程管理 Windows 系统**（底层是 PowerShell over **WinRM**）。
> 想在 Windows 上跑 Ansible 的唯一办法是 **WSL2**（**Windows 10 Home Edition 及以上**可启用），本质上是在同一台机器上**跑一个 Ubuntu 挨着 Windows**。
> **WSL2 不被 Ansible 支持，因此不应用于生产系统。**（原书脚注指向 Matt Davis 的文章 "Why No Ansible Controller for Windows?"）

WSL2 里安装 Ansible：

```bash
sudo apt-get update
sudo apt-get install python3-pip git libffi-dev libssl-dev -y
pip3 install --user ansible
```

#### Loose Dependencies 松散依赖（p16）

- Ansible 的 **plugin 与 module 可能要求额外安装 Python 库**。例如要同时操作 Windows 与 Docker：

```bash
(A) pip3 install pywinrm docker
```

> [!info] 一句话理解 virtualenv 的历史地位
> 原书的比喻：**Python virtualenv 是容器的前身**——它创造了一种**隔离库、避免"依赖地狱（dependency hell）"**的手段。

#### Running Ansible in Containers 在容器中运行 Ansible（p16）

- **`ansible-builder`** 是一个用于**创建 execution environment（执行环境）**的工具，它通过在容器内展控 Ansible 的执行，服务于**单一用途的自动化工作流**。
- 它**基于 ansible-runner 的目录布局**。本书认为这是高级主题，超出本章范围，实验请看第 23 章。

#### Ansible Development 从源码跑开发版（p17）

```bash
$ python3 -m venv .venv --prompt S
$ source .venv/bin/activate
(S) python3 -m pip install --upgrade pip
(S) pip3 install wheel
(S) git clone https://github.com/ansible/ansible.git --recursive
(S) pip3 install -r ansible/requirements.txt
```

> [!warning] 每次进入都要重设环境变量
> 从开发分支运行 Ansible 时，**每次**都要执行下面两条来设置环境变量（包括 PATH），好让 shell 知道 `ansible` 与 `ansible-playbook` 在哪：
>
> ```bash
> (S) cd ./ansible
> (S) source ./hacking/env-setup
> ```
>
> `env-setup` 只在**当前 shell 生效**，换终端就必须重跑。

#### Setting Up a Server for Testing 准备测试服务器（p17）

- 前置条件：**一台 Linux 服务器的 SSH 访问权限 + root 权限**。
- 现在通过多数公有云服务拿到低价 Linux 虚拟机很容易。

#### Using Vagrant to Set Up a Test Server 用 Vagrant 搭测试机（p17）

| 要点 | 说明 |
|---|---|
| Vagrant 是什么 | 优秀的**开源虚拟机管理工具**，可在笔记本里启动一台 Linux 虚拟机当测试服务器 |
| 为什么用它学 Ansible | 它是**测试 playbook 的绝佳环境**；本书全程使用它；作者自己也常用它测 playbook |
| 它真正的出身 | Vagrant 最初是为**创建可复现的开发环境**而设计的（解决"新人入职要花两天才搞清笔记本该装什么"的痛点） |
| 与 Ansible 的契合 | **Ansible playbook 是描述如何配置 Vagrant 机器的好方式**——新人第一天就能跑起来 |

**步骤**（p18）：

```bash
$ mkdir playbooks
$ cd playbooks
$ vagrant init ubuntu/focal64
$ vagrant up
```

- 需要 hypervisor：先装 **VirtualBox**，再装 Vagrant。
- **目录布局对 Ansible 很重要**：文件放对位置，各个部件才能自动拼起来。本例目录名为 `playbooks`。
- 首次使用会下载虚拟机镜像文件，可能比较久。

`vagrant up default` 的输出（原样保留，含 Vagrant 与 VirtualBox 的关键细节）：

```
Bringing machine 'default' up with 'virtualbox' provider...
==> default: Importing base box 'ubuntu/focal64'...
==> default: Matching MAC address for NAT networking...
==> default: Checking if box 'ubuntu/default64' version is up to date...
==> default: Setting the name of the VM: default
==> default: Clearing any previously set network interfaces...
==> default: Preparing network interfaces based on configuration...
    default: Adapter 1: nat
==> default: Forwarding ports...
    default: 22 (guest) => 2222 (host) (adapter 1)
==> default: Running 'pre-boot' VM customizations...
==> default: Booting VM...
==> default: Waiting for machine to boot. This may take a few minutes...
    default: SSH address: 127.0.0.1:2222
    default: SSH username: vagrant
    default: SSH auth method: private key
==> default: Machine booted and ready!
==> default: Checking for guest additions in VM...
==> default: Setting hostname...
==> default: Configuring and enabling network interfaces...
==> default: Mounting shared folders...
    default: /vagrant => C:/Users/basme/ansiblebook/ch02/playbooks
```

> [!note] 默认网络配置（理解后续排障的基础）
> 默认只有一条 **NAT + 端口转发**：**guest 22 → host 2222**。所以默认配置下访问 Vagrant 机器的唯一方式是 SSH 到 localhost 的 2222 端口。首台机器是 2222，**之后每起一台会转发不同端口**。

`vagrant ssh` 登录后的系统信息（`Ubuntu 20.04.2 LTS`，内核 `5.4.0-72-generic`）：

```
Welcome to Ubuntu 20.04.2 LTS (GNU/Linux 5.4.0-72-generic x86_64)
  * Documentation: https://help.ubuntu.com
  * Management: https://landscape.canonical.com
  * Support: https://ubuntu.com/advantage
  System information as of Sun Apr 18 14:53:23 UTC 2021
  System load: 0.08 Processes: 118
  Usage of /: 3.2% of 38.71GB Users logged in: 0
  Memory usage: 20% IPv4 address for enp0s3: 10.0.2.15
  Swap usage: 0%
1 update can be installed immediately.
0 of these updates are security updates.
To see these additional updates run: apt list --upgradable
vagrant@ubuntu-focal:~$
```

> [!warning] 易错点：`vagrant ssh` 能用 ≠ Ansible 能用
> `vagrant ssh` 只是让你进入 Bash shell，**Ansible 需要的是用常规 SSH 客户端连上去**。所以必须用 `vagrant ssh-config` 拿到真实连接参数：
>
> ```bash
> $ vagrant ssh-config
> ```
>
> 输出示例（Bas 的 Windows 机器）：
>
> ```
> Host default
>    HostName 127.0.0.1
>    User vagrant
>    Port 2222
>    UserKnownHostsFile /dev/null
>    StrictHostKeyChecking no
>    PasswordAuthentication no
>    IdentityFile C:/Users/basme/.vagrant.d/insecure_private_key
> IdentitiesOnly yes
> LogLevel FATAL
> ```
>
> 真正重要的四行：`HostName 127.0.0.1` / `User vagrant` / `Port 2222` / `IdentityFile <私钥路径>`。你本地只有 IdentityFile 的路径会不同。

用这些信息从命令行确认能建立 SSH 会话（**相对路径在 playbooks 目录下也有效**）：

```bash
$ ssh vagrant@127.0.0.1 -p 2222 \
  -i .vagrant/machines/default/virtualbox/private_key
```

> [!info] Vagrant 1.7 起私钥策略变了
> 从 Vagrant 1.7 开始，**每台机器都会生成独立的私钥**；更早版本所有机器共用同一个 key，位于默认路径 `$HOME/.vagrant.d/insecure_private_key`。**本书示例使用 Vagrant 2.2。**

#### Telling Ansible About Your Servers 把服务器告诉 Ansible（p20）

- **Ansible 只能管理它明确知道的服务器** → 通过在 **inventory** 里指定。
- 惯例：建一个 `inventory` 目录。每台服务器需要一个 Ansible 用来标识它的**名字**（可用 hostname，也可用**别名**并额外传连接参数）。本例给 Vagrant 机器起别名 **`testserver`**。

**Example 2-1. inventory/vagrant.ini**

```ini
[webservers]
testserver ansible_port=2222
[webservers:vars]
ansible_host=127.0.0.1
ansible_user=vagrant
ansible_private_key_file=.vagrant/machines/default/virtualbox/private_key
```

如果是一台 Ubuntu EC2 机器（主机名形如 `ec2-203-0-113-120.compute-1.amazonaws.com`）：

```ini
[webservers]
testserver ansible_host=ec2-203-0-113-120.compute-1.amazonaws.com
[webservers:vars]
ansible_user=ec2-user
ansible_private_key_file=/path/to/keyfile.pem
```

> [!warning] 三处细节别踩
> 1. inventory 文件格式虽然叫 **ini**，但**不是微软定义的严格 INI**——那种格式总是 key-value 对，而 inventory 文件**并非如此**（组名 `[webservers]` 后面直接跟主机名）。
> 2. **用 Vagrant 的代价**：必须**额外传 vars** 给 Ansible 才能连上。多数实际场景不需要这些变量；但如果 staging 环境有不同的安全设置，**inventory 正是定义这些差异的好地方**。
> 3. Ansible 支持 **ssh-agent**，所以**不必**在 inventory 里显式写 SSH key 文件；如果用你自己的用户登录，`ansible_user` 也不用写。
> 4. 语料中 EC2 示例的主机名被 PDF 换行符截断为 `ec2-203-0-113-120.compute- 1.amazonaws.com`（`compute-1` 中间多了一个空格），上面已还原为连续主机名。

**用 `ansible` 命令 + ping 模块验证连通性**：

```bash
$ ansible testserver -i inventory/vagrant.ini -m ping
```

首次连接如遇主机 key 校验提示（直接输入 `yes` 即可）：

```
The authenticity of host '[127.0.0.1]:2222 ([127.0.0.1]:2222)' can't be
established.
ED25519 key fingerprint is SHA256:6l2Lg8/EBqMFstGNPqFtLychVkxRxqdvRhvLlv/Tj1E.
Are you sure you want to continue connecting (yes/no)?
```

成功输出：

```json
testserver | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
```

失败时加 `-vvvv` 看细节：

```bash
$ ansible testserver -i inventory/vagrant.ini -m ping -vvvv
```

> [!note] 三条必记
> - `ansible` 命令行工具**不常用**——它主要用于 **ad hoc（临时一次性）**的事情。
> - `"changed": false` 表示**执行该模块没有改变服务器状态**（呼应第 1 章的 **幂等性**）。`"ping": "pong"` 是 ping 模块特有的输出文本。
> - ping 模块**除了验证 Ansible 能否建立 SSH 会话之外什么都不做**——在**大 playbook 的开头**非常有用。

#### Simplifying with the ansible.cfg File 用 ansible.cfg 简化（p22）

**ansible.cfg 的查找顺序**（必须按顺序背下来）：

1. **`ANSIBLE_CONFIG` 环境变量**指定的文件
2. `./ansible.cfg`（**当前目录**）
3. `~/.ansible.cfg`（**家目录**）
4. `/etc/ansible/ansible.cfg`（Linux）或 `/usr/local/etc/ansible/ansible.cfg`（*BSD）

> [!tip] 该把 ansible.cfg 放哪？
> 原书惯例：**放在当前目录、与 playbook 并列**——这样能和 playbook **进同一个版本控制仓库**，也就拥有了**基于项目的配置文件**。

**Example 2-2. ansible.cfg**

```ini
[defaults]
inventory = inventory/vagrant.ini
host_key_checking = False
stdout_callback = yaml
callback_enabled = timer
```

> [!warning] 易错点：连接参数放 ansible.cfg 还是 inventory？
> 由于**登录用户和 SSH 私钥可能取决于你用哪个 inventory**，实践上应该把这些连接变量放在 **inventory 文件的 vars 块**里，而不是 ansible.cfg。
> 虽然可以把私钥文件名写进 ansible.cfg 或 inventory，**但那样会让项目在多用户之间共享时变得不灵活**。替代方案是**隐式依赖你自己的 SSH 配置**。
>
> 另：`host_key_checking = False` 对 Vagrant 机器很方便（否则每次 destroy/re-create 都要改 `~/.ssh/known_hosts`），但**通过网络连其他服务器时关闭主机 key 校验是安全风险**。

> [!info] 版本控制（原书边栏，p45）
> - Ansible 默认 inventory 位置是 **`/etc/ansible/hosts`**。把 inventory 与 playbook 放在同一目录，可以得到**按项目区分的 inventory**，而不只是全局一个。
> - **把项目与 inventory 解耦**之后，你的项目更容易在**别人的机器**上复用。
> - 本书不讲版本控制，但**强烈建议用 **Git** 保存 playbook 的所有变更**——原文对系统管理员的喊话很到位："如果你们还没用版本控制，**Git 是你真正开始实践 infrastructure as code 的完美工具**。"

设好默认值后Ping 不再需要 `-i`：

```bash
$ ansible testserver -m ping
```

#### ad hoc 命令：把 ansible 当并行 SSH 用（p23）

| 命令 | 作用 | 输出要点 |
|---|---|---|
| `$ ansible testserver -m command -a uptime` | 检查服务器 uptime | `testserver \| CHANGED \| rc=0 >>` + `10:37:28 up 2 days, 14:11, 1 user, load average: 0.00, 0.00, 0.00` |
| `$ ansible testserver -a uptime` | **`command` 是默认模块，可省略** | 同上 |
| `$ ansible testserver -a "tail /var/log/dmesg"` | 命令**含空格必须加引号**，好让 shell 把整串作为单一参数传给 Ansible | `rc=0 >>` 后接 dmesg 内容（含 `VBoxService 6.1.16_Ubuntu r140961`） |
| `$ ansible testserver -b -a "tail /var/log/syslog"` | 需要特权时加 **`-b` / `--become`** 变成 root（Unix/Linux 上通常通过 `sudo`，需预先配好；本书 Vagrant 示例已自动配好） | 见下 |

> [!note] 一个容易被忽略但很有意思的细节
> 书中 `tail /var/log/syslog` 的输出里能看到这一行：
>
> ```
> Apr 23 10:39:44 ubuntu-focal python3[187384]: ansible-command Invoked with
> _raw_params=tail /var/log/syslog warn=True _uses_shell=False stdin_add_newline=True
> strip_empty_ends=True argv=None chdir=None executable=None creates=None
> removes=None stdin=None
> ```
>
> 结论：**Ansible 运行时会往 syslog 写日志**（因此执行动作是**可审计**的）。这行同时暴露了 `command` 模块的内部参数名（`_raw_params`、`_uses_shell` 等）。

ad hoc 不止 ping 与 command，**任何模块都能用**：

```bash
# 安装 NGINX（Ubuntu）
$ ansible testserver -b -m package -a name=nginx

# 重启 NGINX
$ ansible testserver -b -m service -a "name=nginx state=restarted"
```

- 装包和重启服务都需要 `-b`（只有 root 能装包、能重启服务）。
- > [!tip] 装包失败的排查
> 如果安装 NGINX 失败，**可能需要更新包列表**。让 Ansible 在装包前做相当于 `apt-get update` 的事：把参数从 `name=nginx` 改成 **`name=nginx update_cache=yes`**。

#### Kill Your Darlings 别舍不得第一台虚拟机（p25）

本书会不断改进测试服务器的搭法，**别对第一台虚拟机产生感情**，直接删掉：

```bash
$ vagrant destroy -f
```

#### Convenient Vagrant Configuration Options 便利的 Vagrant 配置（p25）

Vagrant 有很多配置选项，作者指出**对测试特别有用的两个**：设置固定 IP、启用 agent forwarding。

##### Port Forwarding and Private IP Addresses 端口转发与私有 IP（p25）

> [!info] 建议复习原书图表：第 26 页 - 图 2-1（Exposing ports on a Vagrant machine）
> 一句话概括：把本机浏览器请求的端口转发到 Vagrant 机器的 80 / 443。
> 核心结论是**默认 NAT-only 的网络对测试 Web 应用基本没用**——Web 应用监听的端口我们根本访问不到，必须做端口转发或改为私有网络。

**背景**：`vagrant init` 生成的默认网络只能让你通过**从 localhost 转发的 SSH 端口**访问。默认配置下唯一的访问方式就是 SSH 到 localhost:2222（Vagrant 再转发到虚拟机的 22）。**这种配置对测试 Web 应用很不实用**，因为 Web 应用监听的端口我们访问不到。

**绕过方式一：再转发一个端口**（Example 2-3）

```ruby
# Vagrantfile
VAGRANTFILE_API_VERSION = "2"
Vagrant.configure(VAGRANTFILE_API_VERSION) do |config|
  # Other config options not shown
  config.vm.network :forwarded_port, host: 8000, guest: 80
  config.vm.network :forwarded_port, host: 8443, guest: 443
end
```

> [!warning] 原书此处存在矛盾（正文与示例不一致）
> 正文（p26）说："configure Vagrant so that our local machine forwards browser requests on ports **8080** and **8443** to ports 80 and 443"（并称可用 `http://localhost:8080` 访问）；
> 但 **Example 2-3** 的标题是 "Forwarding local port **8000** to Vagrant machine port 80"，代码里写的是 `host: 8000, guest: 80`。
> **正文的 8080 与示例的 8000 不一致**；同时正文上文举例时说的是 local **8040** → guest 80。三者并存，建议**以代码为准并按自己的端口规划显式改写**。此处如实标注，不做调和。

**绕过方式二（作者更推荐）：给机器分配私有 IP**（Example 2-4）

```ruby
# Vagrantfile
VAGRANTFILE_API_VERSION = "2"
Vagrant.configure(VAGRANTFILE_API_VERSION) do |config|
  # Other config options not shown
  config.vm.network "private_network", ip: "192.168.33.10"
end
```

- 这样如果 Vagrant 机器上跑了 80 端口的 Web 服务，就可以通过 `http://192.168.33.10` 访问。
- 作者更偏好这个方案的原因：端口转发也可以转发到局域网其他机器，但**给 Vagrant 机器自己的 IP** 会让交互**更像一台私有的远程服务器**——直连 80 而不是 localhost 的 8000；而且**只有你能访问**（除非再转一个端口）。
- **private network 的边界**：机器**只能从运行 Vagrant 的那台机器访问**；**同一网络里的其他物理机连不到这个 IP**，但是**不同的 Vagrant 机器之间可以互相连**。

##### Enabling Agent Forwarding 启用 agent 转发（p27）

如果要在 Vagrant 机器里**通过 SSH 拉取远程 **Git** 仓库**并需要 agent 转发，必须让 Vagrant 配置开启（Example 2-5）：

```ruby
# Vagrantfile
VAGRANTFILE_API_VERSION = "2"
Vagrant.configure(VAGRANTFILE_API_VERSION) do |config|
  # Other config options not shown
  # enable ssh agent forwarding
  config.ssh.forward_agent = true
end
```

> [!note] 原文交叉引用存疑
> 原书此处写"For more on agent forwarding, see **Chapter 20**"。但按本书目录，**第 20 章是 Making Ansible Go Even Faster**（SSH 多路复用 / pipelining / Mitogen / fact cache / async），未见同名的 agent forwarding 小节——大概率又是未能同步的旧版引用。

##### The Docker Provisioner Docker 供给器（p28）

想**比较同一容器在不同 Linux 变体 / 不同容器运行时上的表现**时，Vagrant 可以一步到位：从 box 建虚拟机 → 装 Docker 或 Podman → 自动跑容器镜像。

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/focal64"
  config.vm.provision "docker" do |d|
    d.run "nginx"
  end
end
```

##### The Ansible Local Provisioner Ansible Local 供给器（p28）

- Vagrant 的外部工具叫 **provisioners**，在虚拟机启动后用来配置它。除 Ansible 外还支持 **shell 脚本、Chef、Puppet、Salt、CFEngine**。

**Example 2-6. Vagrantfile**

```ruby
VAGRANTFILE_API_VERSION = "2"
Vagrant.configure(VAGRANTFILE_API_VERSION) do |config|
  config.vm.box = "ubuntu/xenial64"
  config.vm.provision "ansible_local" do |ansible|
    ansible.compatibility_mode = "2.0"
    ansible.galaxy_role_file = "roles/requirements.yml"
    ansible.galaxy_roles_path = "roles"
    ansible.playbook = "playbook.yml"
    ansible.verbose = "vv"
  end
end
```

> [!note] 核心考点：`ansible_local` vs `ansible`
> - 用 **`ansible_local`**：Ansible **会被安装到虚拟机里并在其中运行**——**你本机不必装 Ansible**。
> - 用 **`config.vm.provision "ansible"`**：供给器**使用你本机上的 Ansible**。
>
> 注意示例里的 **`compatibility_mode = "2.0"`** 与 **`galaxy_role_file` / `galaxy_roles_path`** —— Vagrant 会在 provision 前自动用 ansible-galaxy 拉取 role 依赖到 `roles` 目录。

##### When the Provisioner Runs 供给器什么时候跑（p29）

| 场景 | 命令 |
|---|---|
| 第一次 `vagrant up` | Vagrant 执行 provisioner **并记下已执行过** |
| halt 后再启动 | Vagrant **记得已跑过，不会再跑第二次** |
| 对**正在运行**的虚拟机强制再跑一次 | `$ vagrant provision` |
| 重启虚拟机并在重启后跑 provisioner | `$ vagrant reload --provision` |
| 启动一台已 halt 的虚拟机并跑 provisioner | `$ vagrant up --provision` |
| 启动虚拟机但**不跑** provisioner | `$ vagrant up --no-provision` |

> [!tip] 作者的经验
> 这些命令他们**经常用来从命令行跑 playbook，配合一个 tag 或一个 limit 使用**（这正是第 8 章 tags/limits 的用武之地）。

##### Vagrant Plug-ins 插件（p29）

Vagrant 通过插件机制可扩展。**较新版本只需声明要用哪些插件**：

```ruby
config.vagrant.plugins = ["vagrant-hostmanager", "vagrant-vbguest"]
```

###### Hostmanager（p29）

用途：**让多台虚拟机可以按主机名互相寻址**——它会修改 guest 的主机名并编辑 `/etc/hosts`，（视配置）有时也改宿主机：

```ruby
# manage /etc/hosts
config.hostmanager.enabled = true
config.hostmanager.include_offline = true
config.hostmanager.manage_guest = true
config.hostmanager.manage_host = true
```

###### VBGuest（p30）

- `vagrant-vbguest` 用于 VirtualBox，可**自动安装或更新 guest 虚拟机里的 Guest Additions**。
- Bas 的取舍：**在 macOS 上通常禁用这些特性**，因为 guest 与 macOS 之间的文件共享**不够快，也不总是可靠**；更重要的是，**宿主机与 guest 之间共享文件并不能模拟我们实际的软件部署路径**（dev → testing → staging → production）。但**在 Windows 上学 Ansible 时它工作良好**：

```ruby
  # update guest additions
  if Vagrant.has_plugin?("vagrant-vbguest")
    config.vbguest.auto_update = true
  end
```

###### VirtualBox Customization 定制 VirtualBox（p30）

```ruby
    host_config.vm.provider "virtualbox" do |vb|
      vb.name = "web"
      virtualbox.customize ["modifyvm", :id,
           "--audio", "none",
           "--cpus", 2,
           "--memory", 2048,
           "--graphicscontroller", "VMSVGA",
           "--vram", "64"
        ]
    end
```

> [!warning] 原书此代码片段有 bug（变量名不一致）
> 块参数声明的是 **`vb`**，但块体里用的是 **`virtualbox.customize`**（`virtualbox` 未定义）。而 `vb.name = "web"` 却用的是 `vb`。二者必居其一，照抄会报 `NameError`。
> 对照后面 p54-55 的完整 Vagrantfile，正确写法是 **`s.vm.provider :virtualbox do |virtualbox|` + `virtualbox.customize`**（名实一致）。此处如实标注原书矛盾。

##### Vagrantfile Is Ruby（p30）

- 知道 **Vagrant 2 的文件是被 Ruby 解释器执行**的很有帮助（哪怕只是为了编辑器的语法高亮）。你可以**声明变量、使用控制结构与循环**等等。
- 本书配套源码里有一个**更复杂的 Vagrantfile**，用来跑 **15 种不同的 Linux 变体**。

> [!info] 建议复习原书图表：第 31 页 - 图 2-2（Running different Linux distributions in VirtualBox）
> 一句话概括：一台宿主机上用同一份配置驱动多个不同发行版的 guest。
> 核心结论是**把机器清单外置成 `config.json`、由 Ruby 循环生成多台虚拟机**，就能用一条 `vagrant up focal` 之类的命令精确拉起指定发行版——这是做"同一 playbook 跨发行版验证"的最小可行实验台（也是第 14 章 Molecule 多 platform 思路的手工版）。

**config.json 中的条目示例**（原样保留两个条目）：

```json
[
     {
        "name": "centos8",
        "cpus": 1,
        "distro": "centos",
        "family": "redhat",
        "gui": false,
        "box": "centos/stream8",
        "ip_addr": "192.168.56.6",
        "memory": "1024",
        "no_share": false,
        "app_port": "80",
        "forwarded_port": "8006"
    },
    {
        "name": "focal",
        "cpus": 1,
        "distro": "ubuntu",
        "family": "debian",
        "gui": false,
        "box": "ubuntu/focal64",
        "ip_addr": "192.168.56.8",
        "memory": "1024",
        "no_share": false,
        "app_port": "80",
        "forwarded_port": "8008"
    }
]
```

输入 `$ vagrant up focal` 就按名字创建对应的一台 guest。完整 Vagrantfile（p54-55，原样保留）：

```ruby
Vagrant.require_version ">= 2.0.0"
# Require JSON module
require 'json'
# Read JSON file with config details
f = JSON.parse(File.read(File.join(File.dirname(__FILE__), 'config.json')))
# Local PATH_SRC for mounting
$PathSrc = ENV['PATH_SRC'] || "."
Vagrant.configure(2) do |config|
  config.vagrant.plugins = ["vagrant-hostmanager", "vagrant-vbguest"]
  # check for updates of the base image
  config.vm.box_check_update = true
  # wait a while longer
  config.vm.boot_timeout = 1200
  # disable update guest additions
  if Vagrant.has_plugin?("vagrant-vbguest")
    config.vbguest.auto_update = false
  end
  # enable ssh agent forwarding
  config.ssh.forward_agent = true
  # use the standard vagrant ssh key
  config.ssh.insert_key = false
  # manage /etc/hosts
  config.hostmanager.enabled = true
  config.hostmanager.include_offline = true
  config.hostmanager.manage_guest = true
  config.hostmanager.manage_host = true
  # Iterate through entries in JSON file
  f.each do |g|
    config.vm.define g['name'] do |s|
      s.vm.box = g['box']
      s.vm.hostname = g['name']
      s.vm.network 'private_network', ip: g['ip_addr']
      s.vm.network :forwarded_port,
        host: g['forwarded_port'],
        guest: g['app_port']
      # set no_share to false to enable file sharing
      s.vm.synced_folder ".", "/vagrant", disabled: g['no_share']
      s.vm.provider :virtualbox do |virtualbox|
        virtualbox.customize ["modifyvm", :id,
           "--audio", "none",
           "--cpus", g['cpus'],
           "--memory", g['memory'],
           "--graphicscontroller", "VMSVGA",
           "--vram", "64"
        ]
        virtualbox.gui = g['gui']
        virtualbox.name = g['name']
      end
    end
  end
  config.vm.provision "ansible_local" do |ansible|
    ansible.compatibility_mode = "2.0"
    ansible.galaxy_role_file = "roles/requirements.yml"
    ansible.galaxy_roles_path = "roles"
    ansible.playbook = "playbook.yml"
    ansible.verbose = "vv"
  end
end
```

- 每台虚拟机的属性**都配在 `config.json` 里**。
- 注意与前面 p52 片段的区别：这里 **`config.vbguest.auto_update = false`**（那里是 `true`），且这次 `virtualbox` 变量名与块参数一致。

#### Production Setup 生产环境设置（p33）

| 目标 | 连接方式 |
|---|---|
| Linux/macOS/BSD | **SSH** |
| Windows | **WinRM** |
| 网络设备 | **HTTPS 或 SSH** |

- 目标主机**无需额外软件**（前提：Linux/macOS/BSD 有 Python、Windows 有 PowerShell）。

> [!warning] 核心考点：为什么"给开发者 sudo 授权几条具体命令"这条路走不通
> 传统运维习惯用 `sudo` + 精心编写的 `/etc/sudoers.d/` 文件，**只向开发者委派特定命令**。
> **但这套做法对 Ansible 不成立，限制性 shell（如 `rbash`）同样不行**——因为：
> **Ansible 会为各种 Python 脚本创建随机名字的临时目录，而 sudo 需要精确的命令。**
>
> 可行的替代方案是作者给出的这条路径：**把关注点转移到"变更的内容"上**——放在版本控制里、在 **staging 环境**中验证，然后给 `ansible` 组配一条 sudoers：
>
> ```
> %ansible    ALL=(ALL) ALL
> ```

#### Conclusion 小结（p34）

本章概览了如何起步：安装 Ansible、用 **VirtualBox + Vagrant** 建测试环境学 Ansible。Vagrant 还有很多本章未覆盖的选项，详见官方 Vagrant 文档；**完整讲透 Vagrant 超出本书范围**，推荐 Vagrant 创造者 Mitchell Hashimoto 的《Vagrant: Up and Running》(O'Reilly)。

> [!question] 第 2 章自测
> 1. ansible.cfg 的**四个查找位置及顺序**是什么？作者推荐放哪、为什么？
> 2. inventory 文件为什么 ≠ 微软定义的 INI 文件？
> 3. `ansible -m ping` 成功输出的三个字段分别说明什么？失败时加什么参数？
> 4. ad hoc 命令里默认模块是哪一个？命令含空格时要注意什么？`-b` 是干什么的？
> 5. `ansible_local` 与 `ansible` 两种 provisioner 的本质区别是什么？
> 6. 让 Vagrant **重新执行** provisioner 的命令有哪几条？"不执行"的呢？
> 7. 为什么 sudoers 精确委派对 Ansible 无效？给出的替代 sudoers 配置是什么？
> 8. 用 `pip3` 安装 2.10 以上版本与 2.9 的分发差异是什么？

### 第 3 章 Playbooks: A Beginning Playbook 入门（p35）

> [!abstract] 本章主线
> Ansible 管配置管理脚本叫 **playbook**。本章用一个真实可跑的例子（**安装 NGINX 并配 TLS**）把 playbook 的**全部基础元素**走一遍：**YAML 语法陷阱 → play / task / module / handler 的解剖 → 变量与 `{{ }}` 插值 → Jinja2 模板 → loop → notify/handler → 用 uri 做测试 → 用 4 个命令做校验**。
>
> 本章揉入了 5 个新特性：**Variables、Loops、Handlers、Testing、Validation**——这五个词就是后面几章的目录。

**本章结束时的目录树**（p57，原样保留）：

```
.
├── Vagrantfile
├── ansible.cfg
├── files
│   ├── index.html
│   ├── nginx.conf
│   ├── nginx.crt
│   └── nginx.key
├── inventory
│   └── vagrant.ini
├── requirements.txt
├── templates
│   ├── index.html.j2
│   └── nginx.conf.j2
├── webservers-tls.yml
├── webservers.yml
└── webservers2.yml
```

#### Preliminaries 准备工作（p35）

改造 Vagrantfile（原样保留）：

```ruby
Vagrant.configure(2) do |config|
  config.vm.box = "ubuntu/focal64"
  config.vm.hostname = "testserver"
  config.vm.network "forwarded_port",
    id: 'ssh', guest: 22, host: 2202, host_ip: "127.0.0.1", auto_correct: false
  config.vm.network "forwarded_port",
    id: 'http', guest: 80, host: 8080, host_ip: "127.0.0.1"
  config.vm.network "forwarded_port",
    id: 'https', guest: 443, host: 8443, host_ip: "127.0.0.1"
  # disable updating guest additions
  if Vagrant.has_plugin?("vagrant-vbguest")
    config.vbguest.auto_update = false
  end
  config.vm.provider "virtualbox" do |virtualbox|
    virtualbox.name = "ch03"
  end
end
```

- 映射关系：本机 **8080 → guest 80**，本机 **8443 → guest 443**；并**为这台 VM 预留转发端口 2202**（区别于第 2 章默认的 2222），这样第 2 章那台机器还能同时跑。

> [!note] 顺手纠正一处原文交叉引用
> 原书说 "as you might still want to run the other from **Chapter 1**"——但第 1 章并没有 Vagrant 机器；这里指的应是**第 2 章**那台默认转发 2222 端口的机器。

改完后执行：

```bash
$ vagrant up
```

输出应包含：

```
==> default: Forwarding ports...
     default: 22 (guest) => 2202 (host) (adapter 1)
     default: 80 (guest) => 8080 (host) (adapter 1)
     default: 443 (guest) => 8443 (host) (adapter 1)
```

#### A Very Simple Playbook 一个极简 playbook（p36）

第一个例子：把一台主机配成跑简单 HTTP 服务的机器。**Example 3-1. webservers.yml**（原样保留）：

```yaml
---
- name: Configure webserver with nginx
  hosts: webservers
  become: True
  tasks:
    - name: Ensure nginx is installed
      package: name=nginx update_cache=yes
    - name: Copy nginx config file
      copy:
        src: nginx.conf
        dest: /etc/nginx/sites-available/default
    - name: Enable configuration
      file: >
        dest=/etc/nginx/sites-available/default
        src=/etc/nginx/sites-enabled/default
        state=link
    - name: Copy index.html
      template: >
        src=index.html.j2
        dest=/usr/share/nginx/html/index.html
    - name: Restart nginx
      service: name=nginx state=restarted
...
```

> [!warning] 注意 Example 3-1 里 `file` 模块的 src/dest 顺序
> 这一版写的是 `dest=/etc/nginx/sites-available/default` + `src=/etc/nginx/sites-enabled/default` + `state=link`（dest 在前）。
> 而 **Example 3-6（webservers2.yml，p67-68）** 里同一件事写成了：
>
> ```yaml
>     - name: Enable configuration
>       file:
>         src: /etc/nginx/sites-available/default
>         dest: /etc/nginx/sites-enabled/default
>         state: link
> ```
>
> 即 **src 在前、指向 sites-enabled**。语义上正确的一定是"`sites-enabled/default` 作为符号链接指向 `sites-available/default`"——**Example 3-1 的顺序很可能写反了**（若照抄会得到一个反向链接）。以 Example 3-6 为准。

**Example 3-2. nginx.conf**（放 `playbooks/files/nginx.conf`，原样保留）：

```nginx
server {
        listen 80 default_server;
        listen [::]:80 default_server ipv6only=on;
        root /usr/share/nginx/html;
        index index.html index.htm;
        server_name localhost;
        location / {
                try_files $uri $uri/ =404;
        }
}
```

> [!note] 原书脚注（p36）
> 虽然这个文件叫 `nginx.conf`，但它**替换的是 `sites-enabled/default` 这个 NGINX server block 配置文件**，而**不是**主配置文件 `/etc/nginx.conf`。

- NGINX 自带的配置开箱可用（只想提供静态文件时）。但实际上总能需要定制，所以本 playbook 会**用自己的配置覆盖默认配置**；后面还会进一步改造以支持 TLS。

##### Creating a Web Page 创建网页（p38）

**Example 3-3. playbooks/templates/index.html.j2**（原样保留）：

```jinja2
<html>
  <head>
    <title>Welcome to ansible</title>
  </head>
  <body>
  <h1>Nginx, configured by Ansible</h1>
  <p>If you can see this, Ansible successfully installed nginx.</p>
  <p>Running on {{ inventory_hostname }}</p>
  </body>
</html>
```

- 模板引用了一个**特殊 Ansible 变量 `inventory_hostname`**；渲染时会被替换成**该主机在 inventory 中显示的名字**（见图 3-1）。渲染后的 HTML 告诉浏览器怎么显示页面。

> [!info] 建议复习原书图表：第 38 页 - 图 3-1（Rendered HTML）
> 一句话概括：浏览器里最终看到的页面。
> 核心结论是**模板渲染发生在 Ansible 端、渲染结果拷到远端**——`{{ inventory_hostname }}` 被替换为 inventory 里的主机名，这既是最小可用的 **Jinja2** 示例，也是验证"变量真的被插值"的最直观手段。

> [!note] 核心考点：Ansible 的目录约定
> **从 `files` 子目录拷文件，从 `templates` 子目录取 Jinja2 模板**——**Ansible 会自动搜索这两个目录**。本书全程遵循该约定。

##### Creating a Group 创建组（p38）

在 inventory 里加 `[webservers]` 组。组可以带变量（**vars 是 variables 的简写**），例如用来建立与服务器的连接。

**Example 3-4. playbooks/inventory/vagrant.ini**（原样保留）：

```ini
[webservers]
testserver ansible_port=2202
[webservers:vars]
ansible_user = vagrant
ansible_host = 127.0.0.1
ansible_private_key_file = .vagrant/machines/default/virtualbox/private_key
```

因为第 2 章已在 ansible.cfg 里写了 inventory 条目，所以**不需要 `-i` 参数**。可以用下面的命令查看 inventory 里的组：

```bash
$ ansible-inventory --graph
```

```
@all:
  |--@ungrouped:
  |--@webservers:
  | |--testserver
```

##### Running the Playbook 运行 playbook（p39）

```bash
$ ansible-playbook webservers.yml
```

**Example 3-5. Output of ansible-playbook**（原样保留）：

```
PLAY [Configure webserver with nginx] ******************************************
TASK [Gathering Facts] *********************************************************
ok: [testserver]
TASK [Ensure nginx is installed] ***********************************************
changed: [testserver]
TASK [Copy nginx config file] **************************************************
changed: [testserver]
TASK [Enable configuration] ****************************************************
ok: [testserver]
TASK [Copy index.html] *********************************************************
changed: [testserver]
TASK [Restart nginx] ***********************************************************
changed: [testserver]
PLAY RECAP ***********************************************************
testserver : ok=6 changed=4 unreachable=0 failed=0 skipped=0 rescued=0 ignored=0
Playbook run took 0 days, 0 hours, 0 minutes, 18 seconds
```

- 无错误的话，浏览器访问 `http://localhost:8080` 就能看到自定义 HTML 页面（图 3-1）。

> [!note] 读懂 PLAY RECAP 的计数（本书输出的规律）
> 本例共跑了 **6 个 task**（含自动的 Gathering Facts），其中 **4 个 changed**（Ensure / Copy nginx config / Copy index.html / Restart nginx）、**2 个 ok**（Gathering Facts / Enable configuration）。
> 而 RECAP 写的是 **`ok=6 changed=4`**——这说明**本书输出里 RECAP 的 `ok` 是"成功完成的任务总数"（把 changed 的也计入），`changed` 只是其中的一个子集计数**。读本书输出时不要误以为 `ok + changed = 总数`。

> [!tip] Cowsay（原书边栏，p62）
> 本机装了 `cowsay` 程序时，Ansible 输出会带上 ASCII 艺术牛：
>
> ```
> < PLAY [Configure webserver with nginx] >
>  ---------------------------------------
>        \  ^__^
>         \ (oo)\_______
>           (__)\       )\/\
>               ||----w |
>               ||     ||
> ```
>
> 想要更多动物，在 ansible.cfg 里写：
>
> ```ini
> [defaults]
> cow_selection = random
> cowsay_enabled_stencils=cow,bunny,kitty,koala,moose,sheep,tux
> ```
>
> 查看本机可用图案：`cowsay -l`；不想看牛：`nocows = 1`，或命令行 `export ANSIBLE_NOCOWS=1`。

#### Playbooks Are YAML（p41）

YAML 与 JSON 很像，但**对人类更易读写**。

> [!note] 核心考点
> **一个合法的 JSON 文件同时也是合法的 YAML 文件**——因为 YAML 允许字符串加引号、把 `true`/`false` 视作有效的 Boolean、并且有本质上等同于 JSON 数组/对象的内联列表与字典语法。
> **但别把 playbook 写成 JSON**——YAML 的全部意义就在于更好读。

##### Start of Document 文档开始（p41）

```yaml
---
```

YAML 用**三个短横线**标记文档开始。Ansible 文件**每个只有一个 YAML 文档**。在 Ansible playbook 里习惯以 `---` 开头（方便编辑器识别），**但如果忘了写，Ansible 不会抱怨**。

##### End of File 文件结尾（p41）

```yaml
...
```

YAML 文件可以用**三个点**结尾（有助于证明完整性），但**实践中常常省略**；忘了写 Ansible 也不会抱怨。

##### Comments 注释（p41）

和 shell、Python、Ruby 一样，以 `#` 开头，作用到行尾。**注释要与它所处的内容同样缩进。**

```yaml
# This is a YAML comment
```

##### Indentation and Whitespace 缩进与空白（p41）

- 和 Python 一样，YAML 用**空格缩进**来减少标点。
- 本书标准：**两个空格**。
- 为了可读性，作者偏好**在每个 task 之间、文件的每个段落之间加空行**。

##### Strings 字符串（p42）

- 一般来说 **YAML 字符串不需要加引号**，即使有空格：

```yaml
this is a lovely sentence
```

JSON 等价写法：`"this is a lovely sentence"`。

> [!warning] 高频陷阱：什么时候必须加引号
> - Ansible 有些场景**必须要**给字符串加引号；**良好的实践是把所有字符串都引起来**。
> - **双引号**通常涉及**变量插值或其他表达式**。
> - **单引号**用于**不应被求值的字面值**：如**版本号**、**浮点数**，或含**保留字符**（**冒号、方括号、花括号**）的字符串。
> - **绝对不要把 Boolean 值放进引号里！** 记住这句：**`NO` 是一个字符串**（挪威的国家缩写），加引号后它就不再是布尔假。

##### Booleans 布尔（p42）

| | 值 |
|---|---|
| **YAML 的真值** | `true, True, TRUE, yes, Yes, YES, on, On, ON` |
| **YAML 的假值** | `false, False, FALSE, no, No, NO, off, Off, OFF` |
| **JSON** | 只有 `true` / `false` |

> [!note] Bas 只用小写 `true` / `false`，理由是**这两者是 Ansible 返回值所用的形式**（用其他合法变体时，debug 打印出来的却是 `true`/`false`）；而且二者在 JSON 里也是合法 Boolean，**统一起来在使用动态数据时更简单**——因为 Ansible 动作以 JSON 数据返回结果。

> [!tip] 原书边栏：为什么一处写 True、另一处写 yes？（p43）
> 眼尖的读者会注意到 `webservers.yml` 里 `become: True` 用了 `True`，而 `update_cache=yes` 用了 `yes`。**Ansible 对真假值的使用是很灵活的**，但严格区分两种语境：
>
> | 语境 | 判定方 | 真值 | 假值 |
> |---|---|---|---|
> | **playbook 其他地方**（如 `become: True`） | **YAML 解析器** | `true, True, TRUE, yes, Yes, YES, on, On, ON` | `false, False, FALSE, no, No, NO, off, Off, OFF` |
> | **module 参数**（如 `update_cache=yes`，**按字符串传参**） | **Ansible 内部约定** | `yes, on, 1, true` | `no, off, 0, false` |
>
> 最佳实践：用 **`yamllint`** 检查所有 YAML 文件，默认配置下它会给出警告：
>
> ```
> warning truthy value should be one of [false, true] (truthy)
> ```
>
> 为遵守这条 truthy 规则，**Bas 只用不带引号的 `true` / `false`**。

##### Lists 列表（p43）

YAML 的列表对应 JSON 的 array / Ruby 的 array / Python 的 list；**YAML 规范叫 sequence**，本书按官方 Ansible 文档的说法叫 **list**。

```yaml
shows:
   - My Fair Lady
   - Oklahoma
   - The Pirates of Penzance
```

JSON 等价：

```json
{
   "shows": [
     "My Fair Lady",
     "Oklahoma",
     "The Pirates of Penzance"
     ]
}
```

YAML 也支持内联格式（逗号分隔 + 方括号）：

```yaml
shows: [ My Fair Lady , Oklahoma , The Pirates of Penzance ]
```

> [!note] 规则要点
> 列表项**缩进**并用**连字符**分隔；列表有一个名字后跟冒号。**YAML 更易读是因为需要的字符更少**——字符串即使含空格也不必加引号。

##### Dictionaries 字典（p44）

对应 JSON 的 object / Python 的 dict / Ruby 的 hash / PHP 的关联数组；**YAML 规范叫 mapping**，本书按 Ansible 文档叫 **dictionary**。

```yaml
address:
  street: Main Street
  appt: 742
  city: Logan
  state: Ohio
```

JSON 等价：

```json
{
  "address": {
    "street": "Main Street",
    "appt": 742,
    "city": "Logan",
    "state": "Ohio"
  }
}
```

内联格式（逗号分隔元组 + 花括号）：

```yaml
address: { street: Main Street, appt: '742', city: Logan, state: Ohio}
```

##### Multiline Strings 多行字符串（p44）

多行字符串 = **块样式指示符（`|` 或 `>`）** + **块折叠指示符（`+` 或 `-`）** + （可选）**缩进指示符（1-9）**。需要保真（preformatted）块时用**管道符加加号 `|+`**：

```yaml
---
visiting_address: |+
  Department of Computer Science
  A.V. Williams Building
  University of Maryland
city: College Park
state: Maryland
```

**YAML 解析器会保留你输入的所有换行符。** 而 **JSON 不支持多行字符串**——要么把所有换行替换成 `\n`，要么把 address 字段改成数组：

```json
{
   "visiting_address": ["Department of Computer Science",
       "A.V. Williams Building",
       "University of Maryland"],
   "city": "College Park",
   "state": "Maryland"
}
```

##### Pure YAML Instead of String Arguments 用纯 YAML 而不是字符串参数（p45）

写 playbook 时常要**给 module 传很多参数**。除了美观（拆成多行），更重要的是**你希望 Ansible 把参数当作 YAML 字典来解析**——因为**可以用 `yamllint` 查出 YAML 里的拼写错误，而字符串格式查不出来**；而且这种风格**行更短、版本比较更容易**。

| 风格 | 写法 | 作者 |
|---|---|---|
| **字符串参数** | `package: name=nginx update_cache=true` | **Lorin 喜欢这种** |
| **纯 YAML** | ```yaml<br>- name: Ensure nginx is installed<br>  package:<br>    name: nginx<br>    update_cache: true<br>``` | **Bas 偏好这种**（可被 yamllint 解析校验） |

#### Anatomy of a Playbook playbook 解剖（p45）

把上面所有讨论应用起来，得到第二个版本。**Example 3-6. webservers2.yml**（原样保留）：

```yaml
---
- name: Configure webserver with nginx
  hosts: webservers
  become: true
  tasks:
    - name: Ensure nginx is installed
      package:
        name: nginx
        update_cache: true
    - name: Copy nginx config file
      copy:
        src: nginx.conf
        dest: /etc/nginx/sites-available/default
    - name: Enable configuration
      file:
        src: /etc/nginx/sites-available/default
        dest: /etc/nginx/sites-enabled/default
        state: link
    - name: Copy home page template
      template:
        src: index.html.j2
        dest: /usr/share/nginx/html/index.html
    - name: Restart nginx
      service:
        name: nginx
        state: restarted
...
```

##### Plays（p46）

从 YAML 结构看很清楚：**playbook 是一个字典列表**；具体说，**playbook 是一个 play 的列表**。本例只有一个 play，名为 `Configure webserver with nginx`。

```yaml
- name: Configure webserver with nginx
  hosts: webservers
  become: true
  tasks:
    - name: Ensure nginx is installed
      package:
        name: nginx
        update_cache: true
    - name: Copy nginx config file
      copy:
        src: nginx.conf
        dest: /etc/nginx/sites-available/default
    - name: Enable configuration
      file:
        src: /etc/nginx/sites-available/default
        dest: /etc/nginx/sites-enabled/default
        state: link
    - name: Copy index.html
      template:
        src: index.html.j2
        dest: /usr/share/nginx/html/index.html
    - name: Restart nginx
      service:
        name: nginx
        state: restarted
...
```

> [!note] 核心考点：play 的三个必知
> 1. **每个 play 必须包含 `hosts` 变量**——可以是一个组（如 `webservers`）、**魔法组 `all`**（inventory 中所有主机）、或一个主机集合表达式。
> 2. **把 play 想成"把一组主机和一组要做的事连起来的那个东西"**。有时需要对不同主机组做不同的事 → 那就**在一个 playbook 里写多个 play**。
> 3. 除 `hosts` 与 `tasks` 外，play 还支持可选设置，常见的三个：

| 设置 | 含义 |
|---|---|
| **`name`** | 描述这个 play 的注释；**play 开始运行时 Ansible 会打印它**。最佳实践：**首字母大写** |
| **`become`** | Boolean 为真时，Ansible 会切换到 **`become_user`** 来运行 task。管理 Linux 服务器时很有用——**默认不应以 root 登录**。`become` 可**按 task** 也可**按 play** 指定；`become_user` 可指定 **root（省略时默认）**或其他用户。**但 become 受限于系统策略**——可能需要调整 sudoers 文件才能 become root |
| **`vars`** | 变量与值的列表（本章后面会见到实际用法） |

##### Tasks（p47）

例中的 play 有**五个 task**。第一个 task：

```yaml
- name: Ensure nginx is installed
  package:
    name: nginx
    update_cache: true
```

- module 名是 `package`，参数是 `name: nginx` 和 `update_cache: yes`——**让 package 模块安装名为 nginx 的包，并在安装前更新包缓存**（Ubuntu 上等价于先跑一次 `apt-get update`）。

> [!note] `name` 是可选的，但这是良好风格
> 理由三条：① 好的 task 名能提示该 task 的意图；② **六个月后读自己 playbook 日志的人（很可能就是你自己）会感谢你**；③ Ansible 运行时会打印 task 名。
> 最后一条还带来一个实用功能：**`--start-at-task <task name>`** 可以让 ansible-playbook **从 play 中间开始跑**，但**必须按名字引用该 task**。

> [!warning] 原书交叉引用错误
> 原书此处写 "as you'll see in **Chapter 16**, you can use the `--start-at-task` flag"。但按本书目录，**`start-at-task` 出现在第 11 章 "Limiting Which Tasks Run"**（第 16 章是 Creating Images）。属未同步的旧版引用。

**ad hoc 形式 vs YAML 字典形式**：

```bash
$ ansible webservers -b -m package -a 'name=nginx update_cache=true'
```

> [!warning] 为什么 playbook 里不要用 `-a 'a=b c=d'` 这种形式
> 关键区别在于：**从 Ansible 解析器的角度看，这种形式的参数被当作一个字符串，而不是字典。**
> ad hoc 命令里这没问题，但**在 playbook 里这意味着更容易埋进 bug**，尤其是对那些**有很多可选参数的复杂模块**。
> Bas 出于**更好的版本控制和 linting**考虑，也偏好把参数拆成多行。**因此本书始终使用 YAML 语法**：

```yaml
- name: Ensure nginx is installed
  package:
    name: nginx
    update_cache: true
```

##### Modules（p48）

- Module 就是**随 Ansible 打包的、在主机上执行某种动作的脚本**。虽然描述很泛，但 Ansible 模块之间的差异极大。
- 回想第 1 章：Ansible 执行 task 的方式是**根据 module 名与参数生成一个自定义脚本**，然后**把这个脚本拷到主机上运行**。

| 事实 | 说明 |
|---|---|
| **Unix/Linux** 模块 | 用 **Python** 写成 |
| **Windows** 模块 | 用 **PowerShell** 写成，并有**一个仅含文档的 Python 对应物** |
| 自定义模块 | **可以用任何语言**写 |

本章用到的模块：

| 模块 | 作用 |
|---|---|
| **`package`** | 用主机上的包管理器**安装或删除**软件包 |
| **`copy`** | 把文件从**运行 Ansible 的那台机器**拷贝到 web 服务器 |
| **`file`** | 设置**文件、符号链接或目录**的属性 |
| **`service`** | **启动、停止或重启**服务 |
| **`template`** | 从模板生成文件并拷贝到主机 |

##### Viewing Ansible Module Documentation 查看模块文档（p48）

`ansible-doc` 随 Ansible 一起发布，**可显示你已安装模块的文档**——把它当成 **Ansible 模块的 manual pages**。

```bash
$ ansible-doc service
$ ansible-doc -l | grep ^apt
```

> [!tip] 第二条命令是查找某个"前缀族"模块的标准套路
> `ansible-doc -l` 列出全部模块，再用 `grep ^apt` 精确定位所有以 apt 开头的模块。

##### Putting It All Together 汇总（p48）

**一句话定义（必背）**：

> **一个 playbook 包含一个或多个 play。一个 play 把一组"无序的主机（unordered set of hosts）"与一份"有序的 task 列表（ordered list of tasks）"关联起来。每个 task 恰好关联一个 module。**

> [!info] 建议复习原书图表：第 49 页 - 图 3-2（Entity-relationship diagram of a playbook）
> 一句话概括：playbook / play / hosts / tasks / modules 之间的 ER 关系图。
> 核心结论是**"hosts 无序、tasks 有序"**——这一对措辞就是 Ansible 执行模型的形式化表达：Ansible 不保证某台主机先于另一台，但严格保证 task 的执行顺序（呼应第 1 章的"跨主机并行、按 task 同步、顺序执行"）。

##### Did Anything Change? Tracking Host State 追踪主机状态（p49）

回头看 Example 3-5 的输出，有些 task 状态是 **`changed`**（终端上显示为**黄色**），有些是 **`ok`**（显示为**绿色**）。

> [!note] 核心考点：`changed` vs `ok` 的判定机制
> - **任何运行的 task 都有可能以某种方式改变主机状态**。
> - **Ansible 模块在采取任何动作之前，会先检查主机状态是否需要改变。**
> - 如果**主机状态与模块参数一致** → Ansible **不采取任何动作**，返回 **`ok`**。
> - 如果**主机状态与模块参数存在差异** → Ansible **改变主机状态**，返回 **`changed`**。
>
> 例上加例：`Ensure nginx is installed` 是 changed，说明**跑 playbook 之前 nginx 包并没有安装**；`Enable configuration` 是 unchanged（ok），说明**服务器上已经存在一个与我们要创建的完全相同的符号链接**。

> [!warning] 作者的提醒
> 上面那个 `Enable configuration` 实际上是一个 **noop（"no operation"，什么都不做）**，作者声明会把它删掉。**要更频繁地运行 playbook，并验证后续运行的状态是 `ok`**——这就是"幂等性检验"的日常操作法。

- 本章后面会看到：**可以利用 Ansible 的状态变化检测来通过 **handler** 触发额外动作**。
- 但**即使不用 handler**，"在 playbook 运行时看到什么变了、在哪里变了"本身就是一种详细的反馈。

#### Getting Fancier: TLS Support 进阶：支持 TLS（p50）

改造前面的 playbook，让 web 服务器支持 **TLSv1.2**（完整版见 Example 3-9）。本节简要引入五个特性：**Variables、Loops、Handlers、Testing、Validation**。

> [!info] TLS vs SSL（原书边栏，p73）
> 你可能更熟悉 **SSL（Secure Sockets Layer）**而不是 **TLS（Transport Layer Security）**。
> - SSL 是一族**保护浏览器与 web 服务器之间通信**的协议——正是它给 HTTPS 加上了那个 "S"。
> - SSL 一直在演化；**最新的变体是 TLSv1.3**。
> - 虽然用 SSL 指代 HTTPS 安全协议很常见，**本书统一使用 TLS**。

##### Generating a TLS Certificate 生成 TLS 证书（p51）

生产环境应该**从证书颁发机构（CA）获取证书**；本例用**自签名证书**（容易生成）。在 `ansiblebook/ch03/playbooks` 目录下运行：

```bash
$ openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
     -subj /CN=localhost \
     -keyout files/nginx.key -out files/nginx.crt
```

- 会在 playbooks 目录的 `files` 子目录下生成 **`nginx.key`** 与 **`nginx.crt`**。
- **证书的过期日期是生成之日起一年**。

##### Variables 变量（p51）

play 里新增了 `vars:` 段，定义了**五个变量**：

```yaml
vars:
  tls_dir: /etc/nginx/ssl/
  key_file: nginx.key
  cert_file: nginx.crt
  conf_file: /etc/nginx/sites-available/default
  server_name: localhost
```

| 要点 | 说明 |
|---|---|
| 值的类型 | 本例中每个值都是字符串（如 `/etc/nginx/sites-available/default`），但**任何合法的 YAML 都可以作为变量的值**——除字符串和 Boolean 外，还**可以用列表和字典** |
| 使用位置 | 变量可用于 **task**，也可用于**模板文件** |
| 引用语法 | **`{{ mustache }}` 记号**——Ansible 会把 `{{ mustache }}` 替换为名为 `mustache` 的变量的值 |

例如这个 task：

```yaml
- name: Manage nginx config template
  template:
    src: nginx.conf.j2
    dest: "{{ conf_file }}"
    mode: '0644'
  notify: Restart nginx
```

Ansible 执行时会把 `"{{ conf_file }}"` 替换成 `/etc/nginx/sites-available/default`。

##### Quoting in Ansible Strings Ansible 字符串里的引号（p52）

> [!warning] 三个必须加引号的场景（高频踩坑）
> **场景 1：紧跟 module 名后面就引用变量**——YAML 解析器会把它误判为**内联字典的开始**：
>
> ```yaml
> # 会报错：Ansible 试图把 {{ myapp }} -a foo 的前半部分解析成字典
> - name: Perform some task
>   command: {{ myapp }} -a foo
> ```
>
> 正确写法：
>
> ```yaml
> - name: Perform some task
>   command: "{{ myapp }} -a foo"
> ```
>
> **场景 2：参数里含冒号**——YAML 解析器会被引爆：
>
> ```yaml
> # msg 里的冒号会让 YAML 解析器出问题
> - name: Show a debug message
>   debug:
>     msg: The debug module will print a message: neat, eh?
> ```
>
> 必须把整个 msg 字符串引起来。**单引号与双引号都正确；Bas 在字符串里有变量时偏好双引号**：
>
> ```yaml
> - name: Show a debug message
>   debug:
>     msg: "The debug module will print a message: neat, eh?"
> ```
>
> **场景 3：字符串里还要含引号**——**Ansible 支持单双引号交替**：
>
> ```yaml
> - name: Show escaped quotes
>   debug:
>     msg: '"The module will print escaped quotes: neat, eh?"'
> - name: Show quoted quotes
>   debug:
>     msg: "'The module will print quoted quotes: neat, eh?'""
> ```
>
> 输出为：
>
> ```
> TASK [Show escaped quotes] *****************************************************
> ok: [localhost] ==> {
>     "msg": "\"The module will print escaped quotes: neat, eh?\""
> }
> TASK [Show quoted quotes] ******************************************************
> ok: [localhost] ==> {
>     "msg": "'The module will print quoted quotes: neat, eh?'"
> }
> ```

##### Generating the NGINX Configuration Template 生成 NGINX 配置模板（p53）

Ansible 的模板用例**不是 HTML 页面也不是邮件，而是配置文件**。原书的动机说得很好：**能不手工编辑配置文件就别手工编辑**——尤其当你必须**在多个配置文件里复用同一批配置数据**（比如消息队列服务器的 IP、数据库凭据）时。**更好的做法是把部署相关的信息记录在一处，然后从模板生成所有需要这些信息的文件。**

- Ansible 使用 **Jinja2 模板引擎**实现模板功能，**就像出色的 web 框架 Flask 那样**。
- 用过 **Mustache、ERB 或 Django** 的模板库，会觉得 Jinja2 非常熟悉。

先来一个"垃圾邮件模板"（Example 3-7）：

```jinja2
Dear {{ name }},
You have {{ random_number }} Bitcoins in your account, please click: {{ phishing_url }}.
```

NGINX 配置文件需要知道**去哪里找 TLS key 和证书**。我们把它变成模板以避免硬编码可能变化的值。创建 `templates/nginx.conf.j2`（**Example 3-8**，原样保留）：

```jinja2
server {
        listen 80 default_server;
        listen [::]:80 default_server ipv6only=on;
        listen 443 ssl;
        ssl_protocols TLSv1.2;
        ssl_prefer_server_ciphers on;
        root /usr/share/nginx/html;
        index index.html;
        server_tokens off;
        add_header X-Frame-Options DENY;
        add_header X-Content-Type-Options nosniff;
        server_name {{ server_name }};
        ssl_certificate {{ tls_dir }}{{ cert_file }};
        ssl_certificate_key {{ tls_dir }}{{ key_file }};
        location / {
            try_files $uri $uri/ =404;
        }
}
```

| 模板变量 | 含义 |
|---|---|
| **`server_name`** | web 服务器的主机名（如 `www.example.com`） |
| **`cert_file`** | TLS **证书**的文件名 |
| **`key_file`** | TLS **私钥**的文件名 |
| **`tls_dir`** | 上述文件所在的**目录** |

> [!note] 两个补充知识点
> - 用 **`.j2` 扩展名**表示这是 Jinja2 模板；但**你用别的扩展名也行，Ansible 不在意**。
> - **Ansible 也用 Jinja2 引擎来求值 playbook 里的变量**（这就是我们能在 playbook 里看到 `{{ conf_file }}` 的原因）。
> - 你可以在模板里使用**全部 Jinja2 特性**，本书不展开。作者的经验判断：**你大概率不需要那些高级模板特性**；但有一个特性**你大概会用到——`filters`（过滤器）**，后面章节会讲。

##### Loop 循环（p54）

想让一个 task 对列表中的每一项各跑一次，用 **`loop`**。**循环会多次执行 task，每次用指定列表中的不同值替换 `item`**：

```yaml
- name: Copy TLS files
  copy:
    src: "{{ item }}"
    dest: "{{ tls_dir }}"
    mode: '0600'
  loop:
    - "{{ key_file }}"
    - "{{ cert_file }}"
  notify: Restart nginx
```

##### Handlers（p55）

`webservers-tls.yml`（Example 3-9）里有两样还没讨论过的新东西。其一是 **`handlers` 段**：

```yaml
handlers:
  - name: Restart nginx
    service:
      name: nginx
      state: restarted
```

其二是**多个 task 里带了 `notify` 语句**：

```yaml
- name: Manage nginx config template
  template:
    src: nginx.conf.j2
    dest: "{{ conf_file }}"
    mode: '0644'
  notify: Restart nginx
```

> [!note] 核心考点：handler 的触发条件
> - **Handler 是 Ansible 支持的条件形式之一**。Handler **类似于 task，但只有在被某个 task 通知（notify）时才运行**。
> - **只有当 Ansible 识别出该 task 改变了系统状态时，这个 task 才会发出通知。**
> - task 通过**把 handler 的名字作为参数**来通知它（本例是 `Restart nginx`）。
> - 对 NGINX 服务器来说，以下**四种情况**发生时都需要重启它：**① TLS key 变化 ② TLS 证书变化 ③ 配置文件变化 ④ `sites-enabled` 目录内容变化**。所以**每个对应的 task 上都挂一个 notify**。

##### A Few Things to Keep in Mind About Handlers handler 的几个注意事项（p55）

| 规则 | 说明 |
|---|---|
| **默认时机** | handler 通常在**所有 task 跑完之后的 play 末尾**运行 |
| **中途强制触发** | 要在 play 中间强制运行已被通知的 handler，用这两行： |
| **运行顺序** | 一个 play 含多个 handler 时，**handler 始终按其在 handlers 段中的定义顺序运行，而不是按通知顺序** |
| **去重** | **即使被通知多次，handler 也只运行一次** |

```yaml
- name: Restart nginx
  meta: flush_handlers
```

> [!tip] 官方与两位作者的不同立场（很值得记住）
> - **官方文档**：提到 handler **唯一的常见用途就是 reboot 和重启服务**。
> - **Lorin**：**只用 handler 重启服务**；他觉得"仅在变更时重启一次"是个相当小的优化——反正可以在 playbook 末尾**无条件重启**，而重启服务通常也不需要很久。
> - **Bas**：**喜欢在重启之前先校验配置**，尤其是 **sshd 这类关键服务**；他甚至**让 handler 去通知 handler**（见第 11 章的高级 handler）。

##### Testing 测试（p56）

> [!warning] Handler 的经典陷阱（务必记住这个场景）
> 排障时 handler 会很棘手，通常是这样展开的：
> 1. 你跑一个 playbook；
> 2. 某个带 notify 的 task **改变了状态**；
> 3. **后续某个 task 出错**，Ansible 停住；
> 4. 你修好 playbook 里的错误；
> 5. 再跑一次 Ansible；
> 6. **第二次所有 task 都不再报告状态变化，所以 Ansible 不会运行 handler。**
>
> 这种反复迭代时，**在 playbook 里加一个测试很有帮助**。Ansible 的 **`uri`** 模块可以发 HTTPS 请求来检查 web 服务器是否在跑并且在提供页面：

```yaml
 - name: "Test it! https://localhost:8443/index.html"
   delegate_to: localhost
   become: false
   uri:
     url: 'https://localhost:8443/index.html'
     validate_certs: false
     return_content: true
   register: this
   failed_when: "'Running on ' not in this.content"
```

> [!note] 这个测试 task 用到的关键手法
> - **`delegate_to: localhost`**：让原本要在远程主机跑的 uri 请求**改在本机（控制机）执行**。
> - **`become: false`**：本机不需要提权。
> - **`register: this`** 把结果存进变量 **`this`**，再用 **`failed_when: "'Running on ' not in this.content"`** 主动判定失败——这是 **Ansible** 里"用 HTTP 结果做断言"的通用套路。

##### Validation 校验（p56）

- Ansible **非常擅长**在你引号放错位置、得到非法 YAML 时生成**有意义的错误信息**；**`yamllint`** 能帮你发现更多问题。
- 此外 **`ansible-lint`** 是一个帮你找出 playbook 潜在问题的 Python 工具。
- 你**还应该在跑 playbook 之前检查它的 Ansible 语法**。作者的完整建议（**跑之前把下面五条都跑一遍**）：

```bash
$ ansible-playbook --syntax-check webservers-tls.yml
$ ansible-lint webservers-tls.yml
$ yamllint webservers-tls.yml
$ ansible-inventory --host testserver -i inventory/vagrant.ini
$ vagrant validate
```

##### The Playbook 完整的 playbook（p57）

**Example 3-9. playbooks/webservers-tls.yml**（原样保留，这是全章最重要的一个例子）：

```yaml
---
- name: Configure webserver with Nginx and TLS
  hosts: webservers
  become: true
  gather_facts: false
  vars:
    tls_dir: /etc/nginx/ssl/
    key_file: nginx.key
    cert_file: nginx.crt
    conf_file: /etc/nginx/sites-available/default
    server_name: localhost
  handlers:
    - name: Restart nginx
      service:
        name: nginx
        state: restarted
  tasks:
    - name: Ensure nginx is installed
      package:
        name: nginx
        update_cache: true
      notify: Restart nginx
    - name: Create directories for TLS certificates
      file:
        path: "{{ tls_dir }}"
        state: directory
        mode: '0750'
      notify: Restart nginx
    - name: Copy TLS files
      copy:
        src: "{{ item }}"
        dest: "{{ tls_dir }}"
        mode: '0600'
      loop:
        - "{{ key_file }}"
        - "{{ cert_file }}"
      notify: Restart nginx
    - name: Manage nginx config template
      template:
        src: nginx.conf.j2
        dest: "{{ conf_file }}"
        mode: '0644'
      notify: Restart nginx
    - name: Enable configuration
      file:
        src: /etc/nginx/sites-available/default
        dest: /etc/nginx/sites-enabled/default
        state: link
    - name: Install home page
      template:
        src: index.html.j2
        dest: /usr/share/nginx/html/index.html
        mode: '0644'
    - name: Restart nginx
      meta: flush_handlers
    - name: "Test it! https://localhost:8443/index.html"
      delegate_to: localhost
      become: false
      uri:
        url: 'https://localhost:8443/index.html'
        validate_certs: false
        return_content: true
      register: this
      failed_when: "'Running on ' not in this.content"
      tags:
        - test
...
```

> [!note] 这个 playbook 值得背诵的 5 个设计点
> 1. **`gather_facts: false`** —— 本 playbook 不需要 facts，关掉可提速（第 20 章会讲更彻底的做法）。
> 2. **`meta: flush_handlers`** —— 把"重启 NGINX"放在**测试之前**执行，否则测试检查的还是旧配置。
> 3. **`Restart nginx` 这个 meta task 与 handler 同名** —— 只是为了让输出里出现一行同名提示，语义上是"在这里立刻刷新所有已通知的 handler"。
> 4. **`tags: - test`** —— 给测试 task 打标签，方便用 `--tags test` 单独跑（第 8 章）。
> 5. 注意 **`Enable configuration` 与 `Install home page` 这两个 task 没有 notify** —— 作者显然认为 `sites-enabled` 的链接与首页变更不需要触发重启（与 p77 "sites-enabled 目录内容变化时要重启"的说法略有出入，留意即可）。

##### Running the Playbook 运行（p58）

```bash
$ ansible-playbook webservers-tls.yml
```

输出（原样保留）：

```
PLAY [Configure webserver with Nginx and TLS] **********************************
TASK [Ensure nginx is installed] ***********************************************
ok: [testserver]
TASK [Create directories for TLS certificates] *********************************
changed: [testserver]
TASK [Copy TLS files] **********************************************************
changed: [testserver] => (item=nginx.key)
changed: [testserver] => (item=nginx.crt)
TASK [Manage nginx config template] ********************************************
changed: [testserver]
TASK [Install home page] *******************************************************
ok: [testserver]
RUNNING HANDLER [Restart nginx] ************************************************
changed: [testserver]
TASK [Test it! https://localhost:8443/index.html] ******************************
ok: [testserver]
PLAY RECAP *********************************************************************
testserver : ok=7 changed=4 unreachable=0 failed=0 skipped=0 rescued=0 ignored=0
```

> [!warning] 原文此处存在不一致（输出清单与 playbook 对不上）
> Example 3-9 的 tasks 段里**明明有 `Enable configuration` 这个 task**（排在 `Manage nginx config template` 与 `Install home page` 之间），但上面的输出清单里**没有它的 TASK 行**；
> 计数也能印证：清单里产生结果的条目是 **6 个 task + 1 个 handler = 7**，正好等于 RECAP 的 `ok=7`（按前述"ok 计数含 changed 任务"的规律）——**若 `Enable configuration` 真的跑了，应为 `ok=8`**、且 changed 应为 4（不变）而总数变 8。
> 结论：**输出清单疑似遗漏了 `Enable configuration` 一行**。此处如实标注，不做调和。

- 把浏览器指向 `https://localhost:8443`（**别漏了 https 的 s**）。用 Chrome 会看到一条可怕的提示：**"Your connection is not private"**（图 3-3）。

> [!info] 建议复习原书图表：第 59 页 - 图 3-3（Browsers such as Chrome don't trust self-signed TLS certificates）
> 一句话概括：浏览器弹出证书不受信任的警告。
> 核心结论是**这是预期行为**——我们用 `openssl` 生成的是**自签名证书**，而**多数浏览器只信任由证书颁发机构签发的证书**。

> [!tip] Shebang：让 playbook 变成可执行脚本（原书边栏，p82）
> 在类 Unix 系统里，可执行文件叫脚本；**当首行以 `#!` 开头时，程序加载器机制会把该行剩余部分解析为"脚本解释器指令"**，并用该解释器启动脚本。
> 于是把 playbook（`webservers-tls.yml`）的文件模式改为可执行，并在首行写：
>
> ```yaml
> #!/usr/bin/env ansible-playbook
> # This playbook is executable as a script.
> ---
> ```
>
> 注意：**单独的 `#`（不带 `!`）只是注释**，YAML 解析器会忽略它，所以 `---` 仍能正常标记文档开始。

#### Conclusion 小结（p60）

本章覆盖了 Ansible 的 "**what**"（Ansible 会对你的主机做什么）。这里讨论的 handler **只是 Ansible 支持的控制流形式之一**。第 9 章会讲更多循环与基于变量值的条件 task——

> [!warning] 原书交叉引用错误
> 结论里这句 "In **Chapter 9** you'll learn more about complex playbooks with more loops and running tasks conditionally based on the values of variables" 与目录不符：**复杂 playbook（Complex Playbooks，含更多循环与条件）是第 10 章**；**第 9 章是 Roles**。

下一章讲 "**who**"——也就是如何描述你的 playbook 要针对哪些主机运行。

> [!question] 第 3 章自测
> 1. 一句话定义 playbook / play / hosts / tasks / modules 的关系（注意"无序"与"有序"分别修饰谁）。
> 2. YAML 的 Boolean 真/假值各有哪些写法？为什么作者只用小写 `true`/`false`？
> 3. playbook 中的 truthy 与 module 参数的 truthy 判定为什么不同？各自的取值集合是什么？
> 4. 什么情况下字符串**必须**加引号？举出三种情况并给出正确写法。
> 5. `{{ }}` 插值时紧跟模块名会发生什么？为什么？
> 6. Ansible 从哪两个目录自动找文件和模板？
> 7. `changed` 与 `ok` 的判定逻辑是什么？为什么作者建议"多跑几次并确认后续为 ok"？
> 8. handler 的四个规则（时机 / 强制刷新 / 顺序 / 去重）分别是什么？
> 9. 用 `uri` 做测试的那段代码里，`delegate_to`、`register`、`failed_when` 各自起什么作用？
> 10. 跑 playbook 前作者建议执行的五条校验命令是什么？

### 第 4 章 Inventory: Describing Your Servers 主机清单（p61）

> [!abstract] 本章主线
> Ansible 所知道的主机集合叫 **inventory**。本章从"一文本文件"讲到"任意组合"：**最简单的逗号分隔主机列表 → inventory hosts 文件 → 行为参数（behavioral inventory parameters）→ 组 / 组的组 / 编号主机 → 主机与组变量（写在 inventory 里 / 写在 `host_vars`/`group_vars` 里）→ 动态 inventory（脚本 + 插件）→ 多文件合并 → 运行时 `add_host` / `group_by`**。
>
> 一句话判断题：**Ansible inventory 可以是一个文件（多种格式）、一个目录、或一个可执行文件**——**标记为可执行的文件会被当作动态 inventory 脚本执行而不是读取**。

最简单的 inventory 是**逗号分隔的主机名列表**，甚至可以不需要服务器：

```bash
$ ansible all -i 'localhost,' -a date
```

> [!tip] 本章推荐读物
> 原书 p84 边栏：**Serge van Ginderachter 是 Ansible inventory 方面最值得读的人**，见他的博客获取深入细节。

**Example 4-1. ansible.cfg**（显式启用所有 inventory 插件，原样保留）：

```ini
[defaults]
inventory = inventory
[inventory]
enable_plugins = host_list, script, auto, yaml, ini, toml
```

- 本章统一使用一个名为 **`inventory`** 的目录来放示例。
- **Inventory 插件**让我们**指向数据源**（如你的云提供商）来编排（compile）出 inventory。
- **Inventory 可以与 playbook 分开存放** → 你可以**只建一个 inventory 目录**，在命令行同时对接跑在 Vagrant、Amazon EC2、Google Cloud Platform、Microsoft Azure 或任何地方的主机。

#### Inventory/Hosts Files（p62）

默认的描述方式：把主机列在名为 **`hosts`** 的文本文件中（**inventory hosts files**）。**Example 4-2. A very simple inventory file**（原样保留）：

```
frankfurt.example.com
helsinki.example.com
hongkong.example.com
johannesburg.example.com
london.example.com
newyork.example.com
seoul.example.com
sydney.example.com
```

> [!note] 一个内建行为
> **Ansible 默认自动往 inventory 里加一台主机：`localhost`。** 它知道 `localhost` 指你的本地机器，因此会**直接与之交互，而不是通过 SSH 连接**。

#### Preliminaries: Multiple Vagrant Machines 准备：多台 Vagrant 机器（p62）

先销毁已有虚拟机（不加 `--force` 会对每台机器逐个确认）：

```bash
$ vagrant destroy --force
```

**Example 4-3. Vagrantfile with three servers**（原样保留）：

```ruby
VAGRANTFILE_API_VERSION = "2"
Vagrant.configure(VAGRANTFILE_API_VERSION) do |config|
  # Use the same key for each machine
  config.ssh.insert_key = false
  config.vm.define "vagrant1" do |vagrant1|
    vagrant1.vm.box = "ubuntu/focal64"
    vagrant1.vm.network "forwarded_port", guest: 80, host: 8080
    vagrant1.vm.network "forwarded_port", guest: 443, host: 8443
  end
  config.vm.define "vagrant2" do |vagrant2|
    vagrant2.vm.box = "ubuntu/focal64"
    vagrant2.vm.network "forwarded_port", guest: 80, host: 8081
    vagrant2.vm.network "forwarded_port", guest: 443, host: 8444
  end
  config.vm.define "vagrant3" do |vagrant3|
    vagrant3.vm.box = "centos/stream8"
    vagrant3.vm.network "forwarded_port", guest: 80, host: 8082
    vagrant3.vm.network "forwarded_port", guest: 443, host: 8445
  end
end
```

| 机器 | 发行版 | guest 80 → host | guest 443 → host |
|---|---|---|---|
| vagrant1 | ubuntu/focal64 | 8080 | 8443 |
| vagrant2 | ubuntu/focal64 | 8081 | 8444 |
| vagrant3 | **centos/stream8** | 8082 | 8445 |

> [!note] 为什么必须加 `config.ssh.insert_key = false`
> **Vagrant 从 1.7 版本起默认为每台主机使用不同的 SSH key**。这行把它恢复为早期行为——**每台机器用同一把 key**，于是 Ansible 配置里**只需指定单个 SSH key**，简化了配置。

```bash
$ vagrant up
```

输出片段（注意 SSH 22 端口的转发）：

```
Bringing machine 'vagrant1' up with 'virtualbox' provider...
Bringing machine 'vagrant2' up with 'virtualbox' provider...
Bringing machine 'vagrant3' up with 'virtualbox' provider...
...
    vagrant1: 80 (guest) => 8080 (host) (adapter 1)
    vagrant1: 443 (guest) => 8443 (host) (adapter 1)
    vagrant1: 22 (guest) => 2222 (host) (adapter 1)
==> vagrant1: Running 'pre-boot' VM customizations...
==> vagrant1: Booting VM...
==> vagrant1: Waiting for machine to boot. This may take a few minutes...
    vagrant1: SSH address: 127.0.0.1:2222
    vagrant1: SSH username: vagrant
    vagrant1: SSH auth method: private key
==> vagrant1: Machine booted and ready!
==> vagrant1: Checking for guest additions in VM...
==> vagrant1: Mounting shared folders...
    vagrant1: /vagrant => /Users/bas/code/ansible/ansiblebook/ansiblebook/ch03
```

接着用 `$ vagrant ssh-config` 查各机的 SSH 端口：**vagrant1=2222、vagrant2=2200、vagrant3=2201**（HostName 均为 127.0.0.1，User 均为 vagrant，IdentityFile 为 `~/.vagrant.d/insecure_private_key`）。

> [!note] 减少重复的技巧：SSH 通配符别名
> ssh-config 输出里大部分信息是重复的，**每台只有 Port 不同**。因为 **Ansible 默认使用你本地的 SSH 客户端**，它**能理解你在 SSH 配置文件里设置的任何别名**，所以可以在 `~/.ssh/config` 里写通配别名：
>
> ```
> Host vagrant*
>   Hostname 127.0.0.1
>   User vagrant
>   UserKnownHostsFile /dev/null
>   StrictHostKeyChecking no
>   PasswordAuthentication no
>   IdentityFile ~/.vagrant.d/insecure_private_key
>   IdentitiesOnly yes
>   LogLevel FATAL
> ```

于是 inventory/hosts 文件只需写端口差异：

```ini
vagrant1 ansible_port=2222
vagrant2 ansible_port=2200
vagrant3 ansible_port=2201
```

验证（查 vagrant2 的网卡信息）：

```bash
$ ansible vagrant2 -a "ip addr show dev enp0s3"
```

```
vagrant2 | CHANGED | rc=0 >>
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP
group default qlen 1000
    link/ether 02:1e:de:45:2c:c8 brd ff:ff:ff:ff:ff:ff
    inet 10.0.2.15/24 brd 10.0.2.255 scope global dynamic enp0s3
       valid_lft 86178sec preferred_lft 86178sec
    inet6 fe80::1e:deff:fe45:2cc8/64 scope link
       valid_lft forever preferred_lft forever
```

#### Behavioral Inventory Parameters 行为 inventory 参数（p65）

为了描述 Vagrant 机器我们**必须显式指定端口**——Ansible 把这类变量叫**行为 inventory 参数（behavioral inventory parameters）**。当你需要**为主机覆盖 Ansible 默认值**时使用。

**Table 4-1. Behavioral inventory parameters**（原样保留）

| Name | Default | Description |
|---|---|---|
| `ansible_host` | Name of host | Hostname or IP address to SSH to |
| `ansible_port` | 22 | Port to SSH to |
| `ansible_user` | `$USER` | User to SSH as |
| `ansible_password` | (None) | Password to use for SSH authentication |
| `ansible_connection` | smart | How Ansible will connect to host |
| `ansible_ssh_private_key_file` | (None) | SSH private key to use for SSH authentication |
| `ansible_shell_type` | sh | Shell to use for commands |
| `ansible_python_interpreter` | /usr/bin/python | Python interpreter on host |
| `ansible_*_interpreter` | (None) | Like `ansible_python_interpreter` for other languages |

需要额外解释的三个：

| 参数 | 详解 |
|---|---|
| **`ansible_connection`** | Ansible 支持多种 **transport（传输机制）**。默认的 **`smart`** transport 会**检查本地安装的 SSH 客户端是否支持一个叫 `ControlPersist` 的特性**：支持 → 使用**本地 SSH 客户端**；不支持 → **回退到名为 Paramiko 的 Python SSH 客户端库** |
| **`ansible_shell_type`** | Ansible 通过**建立 SSH 连接然后调用脚本**来工作。默认假设远端 shell 是位于 **`/bin/sh` 的 Bourne shell**，并据此生成相应的命令行参数；**它会创建临时目录来存放这些脚本**。本参数还接受 **`csh`、`fish`** 以及（Windows 上的）**`powershell`** 作为有效值。**Ansible 无法与受限 shell（restricted shell）配合工作** |
| **`ansible_python_interpreter`** | Ansible 需要知道远程机器上 Python 解释器的位置。**在 Python 3 下运行 Ansible 的最简单方法**：用 `pip3` 安装，然后设置 `ansible_python_interpreter="/usr/bin/env python3"` |
| **`ansible_*_interpreter`** | 如果你用的**自定义模块不是用 Python 写的**，可以用这个参数指定解释器的位置（如 `/usr/bin/ruby`） |

> [!warning] 原文交叉引用错误（第 3 处）
> 上一条末尾原文写 "We'll cover this in **Chapter 12**"，但第 12 章是 Managing Windows Hosts；**自定义模块是第 19 章**。

> [!note] 命名小贴士（书中两种写法并存）
> 本章 Table 4-1 写的是 **`ansible_ssh_private_key_file`**，而第 2、3 章的 inventory 示例与后面 `vagrant.py` 里用的是 **`ansible_private_key_file`**。现代 Ansible 推荐使用后者（前者是 2.0 之前的旧名，仍作为兼容别名保留）。

##### Changing Behavioral Parameter Defaults 修改行为参数默认值（p66）

可以在 **inventory 文件**里覆盖，也可以在 **ansible.cfg 的 defaults 段**里覆盖。

**Table 4-2. Defaults that can be overridden in ansible.cfg**（原样保留）

| Behavioral inventory parameter | ansible.cfg option |
|---|---|
| `ansible_port` | `remote_port` |
| `ansible_user` | `remote_user` |
| `ansible_ssh_private_key_file` | `ssh_private_key_file` |
| `ansible_shell_type` | `executable` |

> [!warning] `executable` ≠ `ansible_shell_type`
> ansible.cfg 的 **`executable`** 配置项**并不完全等同于** `ansible_shell_type` 行为参数：
> **`executable` 指定的是远端机器上所用 shell 的完整路径**（如 `/usr/local/bin/fish`）；
> **Ansible 会取这个路径的 base name（本例中是 `fish`），把它作为 `ansible_shell_type` 的默认值。**

> [!question] 决策练习（原书的思考题）
> 改这些参数前要问：这是一个**个人选择**，还是适用于**整个团队**？你的 inventory 的某**一部分**是否需要不同设置？**别忘了 SSH 偏好可以直接配在 `~/.ssh/config` 里。**

#### Groups and Groups and Groups 组、组、组（p67）

通常我们要对**一组主机**而不是单台做配置动作。

- **Ansible 自动定义一个叫 `all`（或 `*`）的组**，包含 inventory 中的所有主机。

```bash
$ ansible all -a "date"
$ ansible '*' -a "date"
```

输出示例（三台 Vagrant 时间一致），注意**返回顺序不是 inventory 顺序**（呼应"hosts 是无序集合"）：

```
vagrant2 | CHANGED | rc=0 >>
Wed 12 May 2021 01:37:47 PM UTC
vagrant1 | CHANGED | rc=0 >>
Wed 12 May 2021 01:37:47 PM UTC
vagrant3 | CHANGED | rc=0 >>
Wed 12 May 2021 01:37:47 PM UTC
```

在 inventory hosts 文件里定义自己的组（**Ansible inventory hosts 文件用 .ini 格式**，把配置值分到各 section）：

```ini
frankfurt.example.com
helsinki.example.com
hongkong.example.com
johannesburg.example.com
london.example.com
newyork.example.com
seoul.example.com
sydney.example.com

[vagrant]
vagrant1 ansible_port=2222
vagrant2 ansible_port=2200
vagrant3 ansible_port=2201
```

也可以把 Vagrant 主机**先列在顶部**、再在组里列一次（这样便于在顶部统一追加行为参数）：

```ini
frankfurt.example.com
helsinki.example.com
hongkong.example.com
johannesburg.example.com
london.example.com
newyork.example.com
seoul.example.com
sydney.example.com
vagrant1 ansible_port=2222
vagrant2 ansible_port=2200
vagrant3 ansible_port=2201

[vagrant]
vagrant1
vagrant2
vagrant3
```

> [!note] 组的使用自由度
> **组可以重叠、可以嵌套，随你怎么用。顺序无关紧要，唯一影响的是人的可读性。**

##### Example: Deploying a Django App 示例：部署一个 Django 应用（p68）

设想你要部署一个处理长时任务的 Django Web 应用，需要支持这些服务：

| 组件 | 角色 |
|---|---|
| **Django Web 应用本身** | 由 **Gunicorn** HTTP server 运行 |
| **NGINX** | 位于 Gunicorn 之前，**提供静态资源** |
| **Celery** 任务队列 | 代表 Web 应用执行**长时任务** |
| **RabbitMQ** 消息队列 | 作为 **Celery 的后端** |
| **Postgres** 数据库 | 作为**持久化存储** |

> [!note] 作者预告
> 后续章节会完整走过这类 Django 应用的部署示例，**但他们的例子不会用到 Celery 或 RabbitMQ**（即第 6-7 章的 Mezzanine）。本节只是借这个完整例子讲 inventory 分组。

需要部署到三个环境：**production（真实环境）、staging（团队共享访问的测试环境）、Vagrant（本地测试）**。

**production 的设计**（为快速可靠）：

- Web 应用跑在**多台主机**上，前面放**负载均衡器**
- 任务队列服务器也**多台**以提高性能
- **Gunicorn、Celery、RabbitMQ、Postgres 各自独立服务器**
- **两台 Postgres：一个 primary、一个 replica**

> [!info] 建议复习原书图表：第 69 页 - 图 4-1（Ten hosts for deploying a Django app）
> 一句话概括：1 个负载均衡器 + 3 台 web + 3 个任务队列 + 1 台 RabbitMQ + 2 台数据库 = **10 台主机**。
> 核心结论是**同一个逻辑服务在不同环境下主机数量完全不同**——正是这件事决定了 inventory 必须同时支持"按环境分组"和"按功能分组"两种切分维度。

- **staging**：为省钱只用 **2 台**——web + 任务队列放在一台，RabbitMQ + Postgres 放在另一台。
- **Vagrant（本地）**：**3 台**——一台 web app、一台任务队列、一台同时放 RabbitMQ 与 Postgres。

**Example 4-4. Inventory file for deploying a Django app**（原样保留，同时按**环境**与**功能**两个维度分组）：

```ini
[production]
frankfurt.example.com
helsinki.example.com
hongkong.example.com
johannesburg.example.com
london.example.com
newyork.example.com
seoul.example.com
sydney.example.com
tokyo.example.com
toronto.example.com
[staging]
amsterdam.example.com
chicago.example.com
[lb]
helsinki.example.com
[web]
amsterdam.example.com
seoul.example.com
sydney.example.com
toronto.example.com
vagrant1
[task]
amsterdam.example.com
hongkong.example.com
johannesburg.example.com
newyork.example.com
vagrant2
[rabbitmq]
chicago.example.com
tokyo.example.com
vagrant3
[db]
chicago.example.com
frankfurt.example.com
london.example.com
vagrant3
```

> [!note] 观察点
> - 例子共涉及 **15 台主机**（production 10 + staging 2 + Vagrant 3 = 15）。
> - 注意 **`helsinki.example.com` 同时属于 `[production]` 和 `[lb]`**、`chicago.example.com` 同时属于 `[staging]`、`[rabbitmq]`、`[db]`——**组是可以重叠的**。
> - 作者故意**没有**先把所有主机不分组地列在文件顶部——那样没必要，而且会让文件更长。

##### Aliases and Ports 别名与端口（p71）

```ini
[vagrant]
vagrant1 ansible_port=2222
vagrant2 ansible_port=2200
vagrant3 ansible_port=2201
```

> [!note] `vagrant1/2/3` 是**别名**
> 它们**不是真实的主机名**，只是方便指代的名字。**Ansible 按以下顺序解析主机名：inventory → 你的 SSH 配置文件 → `/etc/hosts` → DNS。** 这种灵活性在开发中很有用，**但也可能是困惑的来源**。

**Example 4-5. This doesn't work（这样写不行）**

```ini
[vagrant]
127.0.0.1:2222
127.0.0.1:2200
127.0.0.1:2201
```

> [!warning] 为什么不行
> Ansible **确实支持 `<hostname>:<port>` 语法**（所以你可以把 vagrant1 那行替换成 `127.0.0.1:2222`），
> 但上面的写法**<｜hy_place▁holder▁no▁813｜>不通**：**Ansible 的 inventory 只能把一台主机关联到 `127.0.0.1`**，结果 `[vagrant]` 组里**只剩一台主机而不是三台**。

##### Groups of Groups 组的组（p71）

web 服务器与任务队列服务器都需要 Django 及其依赖 → 定义一个 **`django` 组包含两者**：

```ini
[django:children]
web
task
```

> [!note] 语法为何不同
> 注意**指定"组的组"时语法会变**（多了 `:children`）——**这是为了让 Ansible 知道要把 `web` 和 `task` 解释成组而不是主机。**

##### Numbered Hosts (Pets Versus Cattle) 编号主机（宠物 vs 牲畜）（p72）

- Example 4-4 那种 inventory 看起来复杂：它描述了 15 台主机——在这个"云 + 横向扩展"的世界里 15 台听起来不算多，但**因为每台主机名都完全不同**，管理起来仍然笨重。
- **Bill Baker（Microsoft）提出了把服务器当宠物还是当牲畜的区别**：宠物有独特名字、我们逐个照护；牲畜我们用**编号**来指代并按 livestock 对待。
- > [!info] 原书脚注：这个术语由 Cloudscaling 的 **Randy Bias** 推广。

**Ansible 很好支持"牲畜"方式——支持数字模式（numeric patterns）**：

```ini
# 20 台：web1.example.com ... web20.example.com
[web]
web[1:20].example.com

# 想要前导零（web01.example.com）
[web]
web[01:20].example.com

# 也支持字母范围：web-a.example.com ... web-t.example.com
[web]
web-[a:t].example.com
```

#### Hosts and Group Variables: Inside the Inventory 变量写在 inventory 里（p72）

回顾如何给 Vagrant 主机指定行为 inventory 参数：

```ini
vagrant1 ansible_host=127.0.0.1 ansible_port=2222
vagrant2 ansible_host=127.0.0.1 ansible_port=2200
vagrant3 ansible_host=127.0.0.1 ansible_port=2201
```

**这些参数就是对 Ansible 有特殊含义的变量**。你也可以**定义任意变量名**并给主机赋值：

```ini
amsterdam.example.com color=red
seoul.example.com color=green
sydney.example.com color=blue
toronto.example.com color=purple
```

- 然后就能像普通变量一样在 playbook 里使用它。
- **作者的实践倾向：他们不太常把变量挂到具体主机上，而经常把变量关联到组上。**

回到 Django 例子，为了配齐整个体系，你需要：

1. 给 **web 服务器**配：主 Postgres 的**主机名、端口、用户名、密码**，以及**数据库名**
2. 给 **任务队列**配：同样的主 Postgres 主机名、端口、用户名、密码、数据库名
3. 给 **web 服务器**配：RabbitMQ 的**主机名与端口**
4. 给 **任务队列**配：RabbitMQ 的**主机名与端口**
5. 给 **主 Postgres** 配：replica Postgres 的**主机名、端口、用户名、密码**（**仅 production**）

这些信息**随环境变化**，所以应该把它们定义成 `production`、`staging`、`vagrant` 三个组上的**组变量**。

**Example 4-6. Specifying group variables in inventory**（原样保留）：

```ini
[all:vars]
ntp_server=ntp.ubuntu.com
[production:vars]
db_primary_host=frankfurt.example.com
db_primary_port=5432
db_replica_host=london.example.com
db_name=widget_production
db_user=widgetuser
db_password=pFmMxcyD;Fc6)6
rabbitmq_host=johannesburg.example.com
rabbitmq_port=5672
[staging:vars]
db_primary_host=chicago.example.com
db_primary_port=5432
db_name=widget_staging
db_user=widgetuser
db_password=L@4Ryz8cRUXedj
rabbitmq_host=chicago.example.com
rabbitmq_port=5672
[vagrant:vars]
db_primary_host=vagrant3
db_primary_port=5432
db_name=widget_vagrant
db_user=widgetuser
db_password=password
rabbitmq_host=vagrant3
rabbitmq_port=5672
```

> [!note] 两个要点
> - **组变量被组织到名为 `[<group name>:vars]` 的 section 里。**
> - 这里**利用了自动创建的 `all` 组**来指定那些**跨主机不变**的变量（`ntp_server`）。
> - 注意 `db_password=pFmMxcyD;Fc6)6` 这种含特殊字符的密码在 INI inventory 里可以不加引号写（这与 YAML 里必须加引号形成对比，见后面的 Example 4-7）。

> [!warning] 原文交叉引用错误（第 4 处）
> 紧跟着这句 "(A better way to store passwords is discussed in **Chapter 8**)" 指向不对：**存密码的正确方式（ansible-vault）在第 10 章**；第 8 章是 Debugging Ansible Playbooks。

#### Host and Group Variables: In Their Own Files 变量放进独立文件（p74）

> [!note] 为什么要分文件（两个理由）
> 1. inventory 文件**不大的时候**放变量还算合理，但**inventory 变大后就越来越难管理**。
> 2. **Ansible 变量可以持有 Boolean、字符串、列表和字典，但在 inventory 文件里你只能指定 Boolean 和字符串。**
>
> 更可扩展的做法：**为每台主机、每个组各建一个变量文件，格式必须是 YAML。**

**目录约定与优先级**：

| 变量类型 | 目录 | 位置 | 优先级 |
|---|---|---|---|
| 主机变量 | **`host_vars`** | ① 放 playbook 的目录 **或** ② 与 inventory 文件**相邻**的目录 | **①（playbook 目录）优先** |
| 组变量 | **`group_vars`** | 同上 | 同上 |

示例路径：playbook 在 `/home/lorin/playbooks/`、inventory 在 `/home/lorin/inventory/hosts` →
`amsterdam.example.com` 的主机变量放 **`/home/lorin/inventory/host_vars/amsterdam.example.com`**；
`production` 组的组变量放 **`/home/lorin/inventory/group_vars/production`**。

**Example 4-7. group_vars/production**（原样保留；注意密码这次被引号包起来了）：

```yaml
---
db_primary_host: frankfurt.example.com
db_primary_port: 5432
db_replica_host: london.example.com
db_name: widget_production
db_user: widgetuser
db_password: 'pFmMxcyD;Fc6)6'
rabbitmq_host: johannesburg.example.com
rabbitmq_port: 5672
...
```

**Example 4-8. group_vars/production, with dictionaries**（用字典重新组织，原样保留）：

```yaml
---
db:
  user: widgetuser
  password: 'pFmMxcyD;Fc6)6'
  name: widget_production
  primary:
    host: frankfurt.example.com
    port: 5432
  replica:
    host: london.example.com
    port: 5432
rabbitmq:
  host: johannesburg.example.com
  port: 5672
...
```

**两种访问方式**（这是必背的一个对比）：

```jinja2
"{{ db.primary.host }}"        # 点号记法
"{{ db['primary']['host'] }}"  # 下标记法
"{{ db_primary_host }}"        # 平铺变量（不用字典时的写法）
```

**再进一步：`group_vars/production` 可以是目录而不是文件**，里面放多个 YAML 文件。

**Example 4-9. group_vars/production/db**（原样保留）：

```yaml
---
db:
  user: widgetuser
  password: 'pFmMxcyD;Fc6)6'
  name: widget_production
  primary:
    host: frankfurt.example.com
    port: 5432
  replica:
    host: london.example.com
    port: 5432
...
```

**Example 4-10. group_vars/production/rabbitmq**（原样保留）：

```yaml
---
rabbitmq:
  host: johannesburg.example.com
  port: 6379
...
```

> [!warning] 原文矛盾：rabbitmq 端口对不上
> Example 4-6（inventory 形式）、4-7、4-8 里 `rabbitmq_port` 都是 **5672**（AMQP 默认端口）；
> Example 4-10 里却是 **`port: 6379`**（这是 **Redis** 的默认端口）。
> **同一个 Django 例子在同一节里出现了两套端口，属原文失误。** 如果你的 RabbitMQ 是标准端口，应统一用 **5672**；此处如实标注，不做调和。

> [!tip] 何时该拆文件？
> 原书的态度：**"通常先从简单开始更好，不要一上来就把变量拆到太多文件里。"** 但**在更大的团队和项目里，独立文件的价值会上升**——因为**许多人可能同时需要拉取并在文件里工作**（减少冲突）。

#### Dynamic Inventory 动态 inventory（p76）

到目前为止我们一直在 hosts 文件里**显式列出所有主机**。但你可能有一个 **Ansible 外部的系统在记录你的主机**：

| 外部系统 | 检索方式 |
|---|---|
| Amazon EC2 | EC2 的 web 界面、**Query API**、或命令行工具如 **awscli** |
| 自建自动化供给系统 | **Cobbler**、**Ubuntu Metal as a Service (MAAS)** |
| 配置管理数据库 | **CMDB** |

> [!note] 核心动机
> **你不希望手工把这些信息复制到 hosts 文件里**——因为最终那份文件会与你外部的、"真正的主数据源"**不一致（not jibe）**。
> Ansible 的 **dynamic inventory** 特性就是让你**避免这种重复**。

> [!warning] 判定机制（必背）
> **如果 inventory 文件被标记为可执行，Ansible 会假定它是一个动态 inventory 脚本，并且会执行该文件而不是读取它。**
>
> ```bash
> $ chmod +x vagrant.py
> ```

##### Inventory Plug-ins inventory 插件（p77）

Ansible 自带若干可连接各种云系统的可执行文件，**前提是你装好依赖并完成认证配置**。这些插件**通常需要一个位于 inventory 目录下的 YAML 配置文件**，外加一些环境变量或认证文件。

```bash
# 查看可用插件列表
$ ansible-doc -t inventory -l

# 查看某插件的文档与示例
$ ansible-doc -t inventory <plugin name>
```

###### Amazon EC2

```bash
$ pip3 install boto3 botocore
```

`inventory/aws_ec2.yml` 至少要有：

```yaml
plugin: aws_ec2
```

###### Azure Resource Manager

```bash
$ pip3 install msrest msrestazure
```

> [!note] 原书注明：这条安装是在"带 Ansible 2.9.xx 的 Python virtualenv"里做的。

`inventory/azure_rm.yml` 至少要有：

```yaml
plugin: azure_rm
platform: azure_rm
auth_source: auto
plain_host_names: true
```

##### The Interface for a Dynamic Inventory Script 动态 inventory 脚本的接口（p77）

**一个 Ansible 动态 inventory 脚本必须支持两个命令行标志**：

| 标志 | 用途 |
|---|---|
| **`--host=<hostname>`** | 展示**主机详情** |
| **`--list`** | 列出**分组** |

并且必须**返回特定结构的 JSON 输出**供 Ansible 解释。

###### Showing host details 显示主机详情

```bash
$ ansible-inventory -i inventory/hosts --host=vagrant2
```

输出应包含**任何主机特有变量，包括行为参数**：

```json
{
    "ansible_host": "127.0.0.1",
    "ansible_port": 2200,
    "ansible_ssh_private_key_file": "~/.vagrant.d/insecure_private_key",
    "ansible_user": "vagrant"
}
```

> [!note] 结构规律 + 一处有用的旁白
> **`--host` 的输出是单个 JSON 对象：键是变量名，值是变量值。**
> 顺带一提：**`ansible-inventory` 本身就是这样一个工具**——它可以作为"针对 `-i` 命令行参数所指静态 inventory 的动态 inventory 脚本"来用（这正是上面这条命令能工作的原因）。

###### Listing groups 列出分组

书中的 Vagrant 动态 inventory 脚本叫 **`vagrant.py`**（在本书的 GitHub 仓库里）。Ansible 会这样调用它拿全部分组：

```bash
$ ./vagrant.py --list
```

最简单的输出形式：

```json
{"vagrant": ["vagrant1", "vagrant2", "vagrant3"]}
```

> [!note] 结构规律
> **`--list` 的输出是单个 JSON 对象：键是 Ansible 组名，值是主机名数组。**

**重要的优化手段：`_meta`**

> [!tip] 为什么需要 `_meta`
> 作为优化，**`--list` 命令可以把所有主机的变量值一并带上**，这样就**省去 Ansible 为每台主机再单独发一次 `--host` 调用去取变量的开销**。
> 要利用这个优化，`--list` 应返回一个名为 **`_meta`** 的键，其下是每主机的变量：

```json
"_meta": {
    "hostvars": {
      "vagrant1": {
        "ansible_user": "vagrant",
        "ansible_host": "127.0.0.1",
        "ansible_ssh_private_key_file": "~/.vagrant.d/insecure_private_key",
        "ansible_port": "2222"
      },
      "vagrant2": {
        "ansible_user": "vagrant",
        "ansible_host": "127.0.0.1",
        "ansible_ssh_private_key_file": "~/.vagrant.d/insecure_private_key",
        "ansible_port": "2200"
      },
      "vagrant3": {
        "ansible_user": "vagrant",
        "ansible_host": "127.0.0.1",
        "ansible_ssh_private_key_file": "~/.vagrant.d/insecure_private_key",
        "ansible_port": "2201"
      }
    }
```

##### Writing a Dynamic Inventory Script 写一个动态 inventory 脚本（p79）

Vagrant 的一个便利特性：**用 `vagrant status` 就能看到当前有哪些机器在跑**。既然 Vagrant 已经替我们记录了机器，**就没必要再在 Ansible inventory 文件里列一遍**——写个脚本去问 Vagrant 即可。**一旦配好 Vagrant 的动态 inventory，即使以后改 Vagrantfile 跑不同数量的机器，也不用再改 Ansible inventory 文件。**

**Example 4-11. Output of vagrant status**（面向人类阅读）

```
$ vagrant status
Current machine states:
vagrant1                 running (virtualbox)
vagrant2                 running (virtualbox)
vagrant3                 running (virtualbox)

This environment represents multiple VMs. The VMs are all listed
above with their current state. For more information about a specific
VM, run 'vagrant status NAME'.
```

要拿便于机器解析的输出，用 **`--machine-readable`** 标志：

```bash
$ vagrant status --machine-readable
```

```
1620831617,vagrant1,metadata,provider,virtualbox
1620831617,vagrant2,metadata,provider,virtualbox
1620831618,vagrant3,metadata,provider,virtualbox
1620831619,vagrant1,provider-name,virtualbox
1620831619,vagrant1,state,running
1620831619,vagrant1,state-human-short,running
1620831619,vagrant1,state-human-long,The VM is running. To stop this
VM%!(VAGRANT_COMMA) you can run `vagrant halt` to\nshut it down
forcefully%!(VAGRANT_COMMA) or you can run `vagrant suspend` to
simply\nsuspend the virtual machine. In either case%!(VAGRANT_COMMA)
to restart it again%!(VAGRANT_COMMA)\nsimply run `vagrant up`.
...
```

要拿某台的详情：

```bash
$ vagrant ssh-config vagrant2
```

```
Host vagrant2
  HostName 127.0.0.1
  User vagrant
  Port 2200
  UserKnownHostsFile /dev/null
  StrictHostKeyChecking no
  PasswordAuthentication no
  IdentityFile /Users/lorin/.vagrant.d/insecure_private_key
  IdentitiesOnly yes
  LogLevel FATAL
```

> [!note] 用 Paramiko 解析 SSH 配置
> 我们可以用 **Paramiko** 库来解析 `vagrant ssh-config` 的输出：
>
> ```bash
> $ pip3 install --user paramiko
> ```
>
> ```
> $ python3
> >>> import io
> >>> import subprocess
> >>> import paramiko
> >>> cmd = ["vagrant", "ssh-config", "vagrant2"]
> >>> ssh_config = subprocess.check_output(cmd).decode("utf-8")
> >>> config = paramiko.SSHConfig()
> >>> config.parse(io.StringIO(ssh_config))
> >>> host_config = config.lookup("vagrant2")
> >>> print (host_config)
> {'hostname': '127.0.0.1', 'user': 'vagrant', 'port': '2200', 'userknownhostsfile':
> '/dev/null', 'stricthostkeychecking': 'no', 'passwordauthentication': 'no',
> 'identityfile': ['/Users/bas/.vagrant.d/insecure_private_key'], 'identitiesonly':
> 'yes', 'loglevel': 'FATAL'}
> ```
>
> 注意 Paramiko 给出的 `identityfile` 是一个**列表**，因此脚本里取的是 `host_config['identityfile'][0]`。

**Example 4-12. vagrant.py**（完整脚本，原样保留）：

```python
#!/usr/bin/env python3
""" Vagrant inventory script """
# Adapted from Mark Mandel's implementation
# https://github.com/markmandel/vagrant_ansible_example
import argparse
import io
import json
import subprocess
import sys
import paramiko
def parse_args():
    """command-line options"""
    parser = argparse.ArgumentParser(description="Vagrant inventory script")
    group = parser.add_mutually_exclusive_group(required=True)
    group.add_argument('--list', action='store_true')
    group.add_argument('--host')
    return parser.parse_args()
def list_running_hosts():
    """vagrant.py --list function"""
    cmd = ["vagrant", "status", "--machine-readable"]
    status = subprocess.check_output(cmd).rstrip().decode("utf-8")
    hosts = []
    for line in status.splitlines():
        (_, host, key, value) = line.split(',')[:4]
        if key == 'state' and value == 'running':
            hosts.append(host)
    return hosts
def get_host_details(host):
    """vagrant.py --host <hostname> function"""
    cmd = ["vagrant", "ssh-config", host]
    ssh_config = subprocess.check_output(cmd).decode("utf-8")
    config = paramiko.SSHConfig()
    config.parse(io.StringIO(ssh_config))
    host_config = config.lookup(host)
    return {'ansible_host': host_config['hostname'],
            'ansible_port': host_config['port'],
            'ansible_user': host_config['user'],
            'ansible_private_key_file': host_config['identityfile'][0]}
def main():
    """main"""
    args = parse_args()
    if args.list:
        hosts = list_running_hosts()
        json.dump({'vagrant': hosts}, sys.stdout)
    else:
        details = get_host_details(args.host)
        json.dump(details, sys.stdout)
if __name__ == '__main__':
    main()
```

> [!tip] 这个脚本体现的三条设计约束
> 1. `--list` 与 `--host` 用 **`add_mutually_exclusive_group(required=True)`** 实现"二选一且必填"。
> 2. `--list` 的实现只挑 `key == 'state' and value == 'running'` 的行 → **只有真正在跑的机器才会进 inventory**。
> 3. 输出变量名用 **`ansible_private_key_file`**（新名），而本动态脚本**没有实现 `_meta` 优化**——所以 Ansible 会为每台主机再调一次 `--host`。

#### Breaking the Inventory into Multiple Files 把 inventory 拆成多个文件（p82）

> [!note] 关键结论
> 想同时拥有**静态 inventory 文件 + 动态 inventory 脚本**（或任何组合）——**把它们全部放进同一个目录**，然后让 Ansible 用**那个目录**当 inventory（通过 ansible.cfg 的 `inventory` 参数或命令行的 `-i`）。
> **Ansible 会处理所有文件并把结果合并成一个 inventory。**

Bas 的目录结构：

```
inventory/aws_ec2.yml
inventory/azure_rm.yml
inventory/group_vars/vagrant
inventory/group_vars/staging
inventory/group_vars/production
inventory/hosts
inventory/vagrant.py
```

#### Adding Entries at Runtime with add_host and group_by 运行时添加条目（p83）

Ansible 允许你在**playbook 执行过程中**向 inventory 添加主机与组——**管理 Redis Sentinel 这类动态集群时很有用**。

##### add_host

- **`add_host` 模块把一台主机加入 inventory**；当你在 IaaS 云里用 Ansible **供给新的虚拟机实例**时很有用。

> [!warning] 核心考点：都用了动态 inventory，为什么还要 add_host？
> **即便你用了动态 inventory 脚本，在"启动新实例并在同一个 playbook 里配置这些实例"的场景下，`add_host` 依然有用。**
> 因为：**动态 inventory 脚本是在 playbook 开始时执行的**——如果 playbook 运行过程中有新主机上线，**动态 inventory 脚本不会发现这台新主机**，Ansible 就看不到它。

> [!warning] 原文交叉引用错误（第 5 处）
> 原文 "We'll cover a cloud computing example that uses the add_host module in **Chapter 14**" —— 第 14 章是 Molecule；**云计算示例（含 add_host）在第 17 章 Cloud Infrastructure**。

调用形式：

```yaml
- name: Add the host
  add_host
    name: hostname
    groups: web,staging
    myvar: myval
```

> [!warning] 原书代码片段有语法错误
> 上面这个示例 **`add_host` 后面缺了冒号**（应为 `add_host:`），照抄会报 YAML 语法错。同一节后面的完整例子（p84）写法是正确的，以此为准。
> 另外：**指定组列表与额外变量都是可选的。**

完整例子：**先供给 Vagrant 机器，再配置它**（原样保留）：

```yaml
---
- name: Provision a Vagrant machine
  hosts: localhost
  vars:
    box: centos/stream8
  tasks:
    - name: Create a Vagrantfile
      command: "vagrant init {{ box }}"
      args:
        creates: Vagrantfile
    - name: Bring up the vagrant machine
      command: vagrant up
      args:
        creates: .vagrant/machines/default/virtualbox/box_meta
    - name: Add the vagrant machine to the inventory
      add_host:
        name: default
        ansible_host: 127.0.0.1
        ansible_port: 2222
        ansible_user: vagrant
        ansible_private_key_file: >
          .vagrant/machines/default/virtualbox/private_key
- name: Do something to the vagrant machine
  hosts: default
  tasks:
    # The list of tasks would go here
    - name: ping
      ping:
...
```

> [!note] 三条必记
> 1. **`add_host` 只在 playbook 执行期间添加主机，它不会修改你的 inventory 文件。**
> 2. 作者推荐的写法是**拆成两个 play**：**第一个 play 针对 `localhost` 供给主机，第二个 play 配置这些主机**。
> 3. **`creates:` 是 command 模块实现幂等的关键手段**：
>
> ```yaml
> - name: Create a Vagrantfile
>   command: "vagrant init {{ box }}"
>   args:
>     creates: Vagrantfile
> ```
>
> 这告诉 Ansible：**如果 `Vagrantfile` 文件已存在，就没必要再跑这条命令**。**确保这条（可能非幂等的）命令只运行一次**——这是在调用了 command 模块的 playbook 里实现 **幂等性** 的一种方式。`vagrant up` 那条命令同样如此处理。

##### group_by（p85）

- **`group_by` 模块让你在 playbook 执行过程中创建新组。**
- 你创建的任何组都会**基于每台主机上某个已设置的变量的值**——**Ansible 把这种变量称为 fact**（第 5 章详述）。
- 开了 fact gathering 时，Ansible 会给主机关联一组变量。例如 **`ansible_machine`** 变量在 32 位 x86 机器上是 **`i386`**、64 位 x86 上是 **`x86_64`** → 据此可直接创建 `i386` / `x86_64` 两个组。

按 Linux 发行版分组：

```yaml
- name: Create groups based on Linux distribution
  group_by:
    key: "{{ ansible_facts.distribution }}"
```

**Example 4-13. Creating ad hoc groups based on Linux distribution**（原样保留）：

```yaml
---
- name: Group hosts by distribution
  hosts: all
  gather_facts: true
  tasks:
    - name: Create groups based on distro
      group_by:
        key: "{{ ansible_facts.distribution }}"
- name: Do something to Ubuntu hosts
  hosts: Ubuntu
  become: true
  tasks:
    - name: Install jdk and jre
      apt:
        update_cache: true
        name:
          - openjdk-11-jdk-headless
          - openjdk-11-jre-headless
- name: Do something else to CentOS hosts
  hosts: CentOS
  become: true
  tasks:
    - name: Install jdk
      yum:
        name:
          - java-11-openjdk-headless
          - java-11-openjdk-devel
```

> [!warning] 原文不一致：`ansible_fact` vs `ansible_facts`
> 正文里写的是 "we can use the **`ansible_fact.distribution`** fact"（单数），**代码里用的是 `ansible_facts.distribution`**（复数）。以代码为准。
>
> 另一个实践提醒：**组名就是 `ansible_facts.distribution` 的值本身**，所以第二个 play 里 `hosts: Ubuntu`、第三个 play 里 `hosts: CentOS` 必须与之**逐字符匹配**（含大小写）。

#### Conclusion 小结（p86）

Inventory 是一个非常灵活的对象，帮你描述基础设施以及你打算如何使用它——**可以简单到一个文本文件，也可以复杂到你能驾驭的任何程度**。下一章讲变量。

> [!question] 第 4 章自测
> 1. inventory 可以是哪三种形态？"可执行"会带来什么后果？
> 2. 行为 inventory 参数表里，`ansible_connection` 默认 `smart` 的行为逻辑是什么？
> 3. `ansible.cfg` 里 `remote_port / remote_user / ssh_private_key_file / executable` 分别对应哪些行为参数？`executable` 与 `ansible_shell_type` 的差别是什么？
> 4. 为什么 Example 4-5（`127.0.0.1:2222` 三行）不 work？
> 5. 组的组怎么写？数字/字母范围怎么写（含前导零写法）？
> 6. `host_vars` / `group_vars` 可放在哪两个位置？同时存在时谁优先？inventory 文件内的变量相比 YAML 文件少了什么类型？
> 7. `group_vars/production` 作为目录有什么好处？什么时候不值得拆？
> 8. 动态 inventory 脚本必须的**两个命令行标志**是什么？各自的 JSON 结构规律？`_meta` 的作用？
> 9. 为什么有了动态 inventory 还需要 `add_host`？`add_host` 的生效范围是什么？
> 10. 用 `command` 模块时如何实现幂等？本例用了什么 `creates` 值？

### 第 5 章 Variables and Facts 变量与事实（p87）

> [!abstract] 本章主线
> **Ansible 不是一门完整的编程语言，但它具备一门语言的若干特性**，其中最重要的一个就是**变量替换（variable substitution）**——在字符串或其他变量里使用变量的值。
>
> 本章把"变量"讲透：**定义位置（playbook / vars_files / inventory）→ 查看（debug）→ 插值（含 `~` 拼接）→ register 注册变量 → facts → 内建魔法变量 → 命令行 `-e` → 22 级优先级**。
>
> 一句话优先级口诀：**离主机越近，优先级越高**（`group_vars` 压过 role defaults，`host_vars` 压过 `group_vars`）。

#### Defining Variables in Playbooks 在 playbook 里定义（p87）

最简单的方式：在 playbook 里放一个 **`vars`** 段（回顾 Example 3-9）：

```yaml
vars:
  tls_dir: /etc/nginx/ssl/
  key_file: nginx.key
  cert_file: nginx.crt
  conf_file: /etc/nginx/sites-available/default
  server_name: localhost
```

#### Defining Variables in Separate Files 放进独立文件（p87）

把变量放进一个或多个文件，然后在 playbook 里用 **`vars_files`** 段引用：

```yaml
vars_files:
  - nginx.yml
```

**Example 5-1. nginx.yml**（原样保留）：

```yaml
key_file: nginx.key
cert_file: nginx.crt
conf_file: /etc/nginx/sites-available/default
server_name: localhost
```

> [!warning] 两处原文不一致
> 1. Example 5-1 相比前面 Example 3-9 的 `vars` 段**少了 `tls_dir` 一个变量**——按原书的说法是把"前述例子"搬进文件，变量却少了一个。照抄会导致引用 `{{ tls_dir }}` 时未定义。
> 2. 原文说 "You'll see an example of `vars_files` in action in **Chapter 6** when we use it to separate out the variables that hold sensitive information" —— **第 6 章只是介绍 Mezzanine 应用**，真正用 `vars_files` 分离敏感变量是**第 7 章的 "Variables and Secret Variables" 节**。

##### Directory Layout 目录布局（p88）

回想第 4 章：Ansible 也允许在 inventory 里定义与主机/组关联的变量，这些变量放在**与 inventory hosts 文件或 playbook 相邻**的独立目录中。

```
inventory/
  production/
    hosts
    group_vars/
      webservers.yml
      all.yml
    host_vars/
      hostname.yml
```

- **`group_vars` 子目录里的文件/目录，按 `hosts` 文件中定义的"组名"匹配。**
- **`host_vars` 子目录里的文件/目录，按"单台主机名"匹配。**

##### Viewing the Values of Variables 查看变量的值（p88）

```yaml
- debug: var=myvarname
```

> [!tip] 作者的用法
> 这种**没有 name、纯 YAML 风格的简写形式在开发时很实用**——本章会多次使用。**但在投产之前通常会移除 debug 语句。**

##### Variable Interpolation 变量插值（p88）

要在 debug 消息里显示某个变量，用**双引号字符串 + 双花括号**：

```yaml
- name: Display the variable
  debug:
    msg: "The file used was {{ conf_file }}"
```

**在双花括号之间可以用波浪号 `~` 拼接变量**：

```yaml
- name: Concatenate variables
  debug:
    msg: "The URL is https://{{ server_name ~'.'~ domain_name }}/"
```

> [!note] `~` 是 Jinja2 的字符串拼接运算符；`.` 作为字面量必须写成 `'.'`。

#### Registering Variables 注册变量（p89）

常常需要**根据一个 task 的结果**来设置变量的值。记住：**每个 Ansible module 都以 JSON 格式返回结果。** 要用这些结果，就在调用 module 时用 **`register` 子句**创建注册变量。

**Example 5-2. Capturing the output of a command to a variable**

```yaml
- name: Capture output of whoami command
  command: whoami
  register: login
```

> [!warning] 注册变量的两个关键特点
> 1. **用 `register` 子句设置的变量，其值总是一个字典**，但**具体有哪些键取决于你用的 module**。
> 2. **官方 Ansible 模块文档里没有关于每个模块的返回值长什么样的信息**。它倒是常提到使用 register 子句的示例，这会有些帮助。
> **Lorin 的办法**：**注册一个变量，然后用 debug 模块把它打出来**——这是搞清楚某个 module 到底返回什么的最简单方式。

**Example 5-3. whoami.yml**（原样保留）：

```yaml
---
- name: Show return value of command module
  hosts: fedora
  gather_facts: false
  tasks:
    - name: Capture output of id command
      command: id -un
      register: login
    - debug: var=login
    - debug: msg="Logged in as user {{ login.stdout }}"
...
```

> [!note] 一个命名小混乱
> 这个 playbook 文件叫 **`whoami.yml`**（呼应 Example 5-2 的 whoami），但实际跑的命令是 **`id -un`**（等价于 whoami）。不影响结果，读代码示例时注意即可。

debug 的完整输出（原样保留）：

```json
TASK [debug] *******************************************************************
ok: [fedora] ==> {
    "login": {
        "changed": true,
        "cmd": [
            "id",
            "-un"
        ],
        "delta": "0:00:00.002262",
        "end": "2021-05-30 09:25:41.696308",
        "failed": false,
        "rc": 0,
        "start": "2021-05-30 09:25:41.694046",
        "stderr": "",
        "stderr_lines": [],
        "stdout": "vagrant",
        "stdout_lines": [
            "vagrant"
        ]
    }
}
```

**command 模块返回值的字段速查表**：

| 键 | 含义 |
|---|---|
| **`changed`** | **所有 Ansible module 的返回值里都有这个键**；Ansible 用它判断**是否发生了状态变更**。**对 `command` 和 `shell` 模块，这个值总是 `true`**，除非用 **`changed_when` 子句**覆盖 |
| **`cmd`** | 被调用的命令，**字符串列表**形式（`["id", "-un"]`） |
| **`rc`** | **返回码**。**非零时 Ansible 认为该 task 执行失败** |
| **`stderr`** | 写到标准错误的文本，**单个字符串** |
| **`stdout`** | 写到标准输出的文本，**单个字符串** |
| **`stdout_lines`** | 按换行切分的输出，**列表**，每个元素是一行 |
| `start` / `end` / `delta` | 起止时间戳与耗时 |
| `failed` | 布尔，是否失败 |

> [!warning] 原文交叉引用错误（第 6 处）
> 正文说 `changed_when` 子句"which we cover in **Chapter 8**"——第 8 章是 Debugging；**`changed_when` 实际在第 10 章 "Dealing with Badly Behaved Commands"**。

**Example 5-4. Using the output of a command in a task**（原样保留）：

```yaml
- name: Capture output of id command
  command: id -un
  register: login
- debug: msg="Logged in as user {{ login.stdout }}"
```

> [!note] 用 command 模块时，**你多半想要的就是 `stdout` 这个键**。

有时我们希望**对一个失败的 task 做点什么**（例如一个程序运行失败时）。但**task 一失败，Ansible 就会停止为该失败主机继续执行后续 task**。解决办法是 **`ignore_errors`**（Example 5-5，原样保留）：

```yaml
- name: Run myprog
  command: /opt/myprog
  register: result
  ignore_errors: true
- debug: var=result
```

- **`shell` 模块的输出结构与 `command` 模块相同**，但**其他模块的键不同**。

**Example 5-6. The relevant piece of the stat module output**（原样保留；`stat` 收集文件属性）：

```json
TASK [Display result.stat] *********************************************************
ok: [ubuntu] ==> {
    "result.stat": {
        "atime": 1622724660.888851,
        "attr_flags": "e",
        "attributes": [
            "extents"
        ],
        "block_size": 4096,
        "blocks": 8,
        "charset": "us-ascii",
        "checksum": "7df51a4a26c00e5b204e547da4647b36d44dbdbf",
        "ctime": 1621374401.1193385,
        "dev": 2049,
        "device_type": 0,
        "executable": false,
        "exists": true,
        "gid": 0,
        "gr_name": "root",
        "inode": 784,
        "isblk": false,
        "ischr": false,
        "isdir": false,
        "isfifo": false,
        "isgid": false,
        "islnk": false,
        "isreg": true,
        "issock": false,
        "isuid": false,
        "mimetype": "text/plain",
        "mode": "0644",
        "mtime": 1621374219.5709288,
        "nlink": 1,
        "path": "/etc/ssh/sshd_config",
        "pw_name": "root",
        "readable": true,
        "rgrp": true,
        "roth": true,
        "rusr": true,
        "size": 3287,
        "uid": 0,
        "version": "1324051592",
        "wgrp": false,
        "woth": false,
        "writeable": true,
        "wusr": true,
        "xgrp": false,
        "xoth": false,
        "xusr": false
    }
}
```

> [!note] 一句话总结
> **stat 模块的结果告诉了你关于一个文件的一切。**（注意 `isreg`/`isdir`/`islnk` 这类**文件类型判断键**，以及 `isuid`/`isgid` 这类**权限位判断键**，是做条件分支时最常用的。）

##### Accessing Dictionary Keys in a Variable 访问字典键（p92）

如果一个变量包含字典，**既可以用点号（`.`）也可以用下标（`[]`）访问键**。Example 5-6 用的是点号：

```jinja2
{{ result.stat }}
```

等价的下标写法：

```jinja2
{{ result['stat'] }}
```

**这条规则适用于多重解引用**，所以以下四者完全等价：

```
result['stat']['mode']
result['stat'].mode
result.stat['mode']
result.stat.mode
```

> [!tip] 该用哪种？
> - **Bas 偏好点号记法**，除非**键是一个含非法变量名字符的字符串**（如**点、空格、连字符**）。
> - **下标记法的一大优势：方括号里可以用变量（而且这些变量不要加引号）**：
>
> ```yaml
> - name: Display result.stat detail
>   debug: var=result['stat'][stat_key]
> ```
>
> - Ansible 用 **Jinja2** 实现变量解引用，更多细节见 Jinja2 关于 variables 的文档。

> [!warning] 必记的排障忠告
> **如果你的 playbook 用了注册变量，务必搞清楚那些变量的内容**——**既要看 module 改变了主机状态的情况，也要看 module 没有改变主机状态的情况。**
> 否则，**当 playbook 试图访问一个注册变量里并不存在的键时就会失败。**

#### Facts 事实（p93）

跑 playbook 时，**在第一个 task 之前**会看到：

```
TASK [Gathering Facts] *********************************************************
ok: [debian]
ok: [fedora]
ok: [ubuntu]
```

> [!note] Facts 的收集内容与访问方式
> - Ansible gather facts 时会**连上主机并查询各类细节：CPU 架构、操作系统、IP 地址、内存信息、磁盘信息等等**。
> - 你可以通过 **`ansible_facts` 变量**访问这些数据。
> - **默认情况下也可以用带 `ansible_` 前缀的顶层变量访问部分 facts**，它们和普通变量行为一致；**可以用 `INJECT_FACTS_AS_VARS` 设置关闭这个行为。**

**Example 5-7. Playbook to print operating system details**（原样保留）：

```yaml
---
- name: 'Ansible facts.'
  hosts: all
  gather_facts: true
  tasks:
    - name: Print out operating system details
      debug:
        msg: >-
          os_family:
          {{ ansible_facts.os_family }},
          distro:
          {{ ansible_facts.distribution }}
          {{ ansible_facts.distribution_version }},
          kernel:
          {{ ansible_facts.kernel }}
...
```

在跑 Debian / Fedora / Ubuntu 的虚拟机上输出如下：

```
PLAY [Ansible facts.] **********************************************************
TASK [Gathering Facts] *********************************************************
ok: [debian]
ok: [fedora]
ok: [ubuntu]
TASK [Print out operating system details] **************************************
ok: [ubuntu] ==> {
    "msg": "os_family: Debian, distro: Ubuntu 20.04, kernel: 5.4.0-73-generic"
}
ok: [fedora] ==> {
    "msg": "os_family: RedHat, distro: Fedora 34, kernel: 5.11.12-300.fc34.x86_64"
}
ok: [debian] ==> {
    "msg": "os_family: Debian, distro: Debian 10, kernel: 4.19.0-16-amd64"
}
PLAY RECAP *********************************************************************
debian : ok=2  changed=0  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
fedora : ok=2  changed=0  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
ubuntu : ok=2  changed=0  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
```

> [!note] 三个发行版的输出对照（复习用）
> | 主机 | os_family | distribution | distribution_version | kernel |
> |---|---|---|---|---|
> | ubuntu | Debian | Ubuntu | 20.04 | 5.4.0-73-generic |
> | fedora | RedHat | Fedora | 34 | 5.11.12-300.fc34.x86_64 |
> | debian | Debian | Debian | 10 | 4.19.0-16-amd64 |
>
> 注意 **Ubuntu 和 Debian 的 `os_family` 都是 `Debian`**——做发行版分支时要靠 `distribution` 而不是 `os_family`。
> 另外这里 RECAP 是 `ok=2 changed=0`（一个 Gathering Facts + 一个 debug，都没改变状态），再次印证"ok 计入所有成功执行的条目"。

##### Viewing All Facts Associated with a Server 查看全部 facts（p94）

- Ansible 通过一个叫 **`setup`** 的特殊 module 实现 fact 收集。
- **你不需要在 playbook 里调用它**——Ansible 在 gather facts 时自动调用。但**可以用 ansible 命令行工具手动调用**：

```bash
$ ansible ubuntu -m setup
```

**Example 5-8. Output of setup module**（片段，原样保留）：

```json
ubuntu | SUCCESS => {
    "ansible_facts": {
        "ansible_all_ipv4_addresses": [
            "192.168.4.10",
            "10.0.2.15"
        ],
        "ansible_all_ipv6_addresses": [
            "fe80::a00:27ff:fef1:d47",
            "fe80::a6:4dff:fe77:e100"
        ],
    (many more facts)
```

> [!note] 结构规律
> **返回值是一个字典，键是 `ansible_facts`，其值是另一个字典，里面是真正的 fact 名与值。**

##### Viewing a Subset of Facts 查看部分 facts（p95）

因为 Ansible 收集了太多 facts，**`setup` 模块支持 `filter` 参数**——**可以按 fact 名过滤，也可以用 glob**（glob 就是 shell 用来匹配文件模式的通配符，如 `*.txt`）。

```bash
$ ansible all -m setup -a 'filter=ansible_all_ipv6_addresses'
```

```json
debian | SUCCESS => {
    "ansible_facts": {
        "ansible_all_ipv6_addresses": [
            "fe80::a00:27ff:fe8d:c04d",
            "fe80::a00:27ff:fe55:2351"
        ]
    },
    "changed": false
}
fedora | SUCCESS => {
    "ansible_facts": {
        "ansible_all_ipv6_addresses": [
            "fe80::505d:173f:a6fc:3f91",
            "fe80::a00:27ff:fe48:995"
        ]
    },
    "changed": false
}
ubuntu | SUCCESS => {
    "ansible_facts": {
        "ansible_all_ipv6_addresses": [
            "fe80::a00:27ff:fef1:d47",
            "fe80::a6:4dff:fe77:e100"
        ]
    },
    "changed": false
}
```

> [!warning] `filter` 的重要限制
> **`filter` 选项只会过滤 `ansible_facts` 下面的第一层子键**（The filter option filters only the first level subkey below `ansible_facts`）。
> 想过滤更深层的键是做不到的。
> 另外：**`ansible_env` 这个 filter 用来收集目标主机上的环境变量。**

##### Any Module Can Return Facts or Info 任何模块都能返回 facts 或 info（p95）

> [!note] 核心考点：返回 `ansible_facts` 是一种 Ansible 惯用法
> 仔细看 Example 5-8 会发现输出是一个**键为 `ansible_facts` 的字典**——**返回值里使用 `ansible_facts` 是一种 Ansible idiom（惯用法）**。
> **如果一个 module 返回的字典包含 `ansible_facts` 这个键，Ansible 就会在环境中创建同名的变量并把它们关联到当前活动主机。**
> **返回"对主机而言不唯一的对象信息"的模块，其名字以 `_info` 结尾。**
>
> 由此得到一条实用结论：**对于返回 facts 的模块，不需要 register 变量**——Ansible 会自动为你创建这些变量。

**Example 5-9. Using the service_facts module to retrieve facts**（原样保留）：

```yaml
- name: Show a fact returned by a module
  hosts: debian
  gather_facts: false
  tasks:
    - name: Get services facts
      service_facts:
    - debug: var=ansible_facts['services']['sshd.service']
```

```json
TASK [debug] *******************************************************************
ok: [debian] ==> {
    "ansible_facts['services']['sshd.service']": {
        "name": "sshd.service",
        "source": "systemd",
        "state": "active",
        "status": "enabled"
    }
}
```

> [!warning] 为什么这里必须用下标记法？
> 原书明确提示："**注意下标记法——这是因为键里嵌了一个点**"（`sshd.service` 含 `.`）。这正是前面 "Accessing Dictionary Keys" 里那条规则的实例：**键包含点/空格/连字符时不能用点号记法**。

##### Local Facts 本地 facts（p96）

Ansible 提供了另一种把 fact 关联到主机的机制：**在远程主机的 `/etc/ansible/facts.d` 目录里放一个或多个文件**。Ansible 会在文件满足以下任一条件时识别它：

1. **`.ini` 格式**
2. **JSON 格式**
3. **一个不接受参数、向标准输出输出 JSON 的可执行文件**

这些 fact 作为**特殊变量 `ansible_local` 的键**提供。

**Example 5-10. /etc/ansible/facts.d/example.fact**（原样保留）：

```ini
[book]
title=Ansible: Up and Running
authors=Meijer, Hochstein, Moser
publisher=O'Reilly
```

拷到远程主机的 `/etc/ansible/facts.d/example.fact` 之后，playbook 里可以这样用：

```yaml
- name: Print ansible_local
  debug: var=ansible_local
- name: Print book title
  debug: msg="The title of the book is {{ ansible_local.example.book.title }}"
```

输出：

```json
TASK [Print ansible_local] *****************************************************
ok: [fedora] ==> {
    "ansible_local": {
        "example": {
            "book": {
                "authors": "Meijer, Hochstein, Moser",
                "publisher": "O'Reilly",
                "title": "Ansible: Up and Running"
            }
        }
    }
}
TASK [Print book title] ********************************************************
ok: [fedora] ==> {
    "msg": "The title of the book is Ansible: Up and Running"
}
```

> [!note] 命名映射规律（必背）
> **因为 fact 文件名为 `example.fact`，所以 `ansible_local` 是一个包含键 `example` 的字典。**
> 即：**文件名（去掉 `.fact` 后缀）就是 `ansible_local` 下的一级键名**，INI 里的 section 是二级键。

##### Using set_fact to Define a New Variable 用 set_fact 定义新变量（p97）

Ansible 也允许你**在 task 里用 `set_fact` 模块设置一个 fact**（**效果等同于定义一个新变量**）。

> [!tip] Lorin 的常见用法
> **紧接在 `service_facts` 之后用 `set_fact`**，以便后续更简单地引用变量。

**Example 5-11. Using set_fact to simplify variable reference**（原样保留）：

```yaml
- name: Set nginx_state
  when: ansible_facts.services.nginx.state is defined
  set_fact:
    nginx_state: "{{ ansible_facts.services.nginx.state }}"
```

> [!note] 注意这里同时演示了 **`when` + `is defined` 测试**——先把可能为未定义的 fact 保护起来，再赋给一个短名字变量（后面就能用 `{{ nginx_state }}` 而不是 `{{ ansible_facts.services.nginx.state }}`）。

#### Built-In Variables 内建变量（魔法变量）（p98）

Ansible 定义了若干**在 playbook 里始终可用**的变量。**Table 5-1. Built-in variables**（原样保留，附说明）：

| 变量 | 说明 |
|---|---|
| **`hostvars`** | 一个 dict，**键是 Ansible 主机名，值是"变量名 → 变量值"的 dict** |
| **`inventory_hostname`** | 当前主机的名字（**Ansible inventory 中所知的**），**可能包含域名** |
| **`inventory_hostname_short`** | 当前主机的名字（Ansible 所知的），**不含域名**（如 `myhost`） |
| **`group_names`** | 当前主机所属**所有组的列表** |
| **`groups`** | 一个 dict，**键是 Ansible 组名，值是该组成员主机名列表**。**包含 `all` 和 `ungrouped` 组**：`{"all": [...], "web": [...], "ungrouped": [...]}` |
| **`ansible_check_mode`** | 在 **check mode** 下为 true 的布尔值 |
| **`ansible_play_batch`** | **当前批次（batch）**中活动的 inventory 主机名列表 |
| **`ansible_play_hosts`** | **当前 play** 中所有活动的 inventory 主机名列表 |
| **`ansible_version`** | Ansible 版本信息 dict：`{"full": 2.3.1.0", "major": 2, "minor": 3, "revision": 1, "string": "2.3.1.0"}` |

> [!warning] 原书排版/笔误两处
> 1. 表格里 `inventory_hostname_short` 被 PDF 折行拆成了 "inventory_host / name_short" 两行，上面已还原。
> 2. `ansible_version` 示例 JSON 里 **`"full": 2.3.1.0"` 缺少开头的引号**（应为 `"full": "2.3.1.0"`）——这是原书的印刷错误。

其中 **`hostvars`**、**`inventory_hostname`**、**`groups`** 三个值得展开。

##### hostvars（p98）

> [!note] 核心概念：变量按主机作用域划分
> 在 Ansible 里，**变量是按主机作用域（scoped by host）划分的**——**谈论一个变量的值，只有在"相对于某台给定主机"时才有意义。**
> 这个概念初听有些绕，因为 Ansible 允许你**在一组主机上定义变量**。例如在 play 的 `vars` 段里定义变量时，你是在给这个 play 的主机集合定义变量——**但 Ansible 真正在做的是为组里的每台主机各创建一份该变量的拷贝。**

**典型问题**：**在一台主机上运行的 task 需要另一台主机上某个变量的值。**

> 例：你需要在 web 服务器上生成一个配置文件，里面要包含**数据库服务器 `eth1` 网卡的 IP 地址**，而你事先不知道这个 IP。这个 IP 在数据库服务器上体现为 **`ansible_eth1.ipv4.address`** 这个 fact。

**解决方案：`hostvars` 变量**——**这是一个字典，包含所有主机上定义的所有变量，以 Ansible 所知的主机名作为键。**

在配置模板里写：

```jinja2
{{ hostvars['db.example.com'].ansible_eth1.ipv4.address }}
```

它的求值结果是**名为 `db.example.com` 的主机关联的 `ansible_eth1.ipv4.address` fact**。

> [!warning] `hostvars` 的前提条件
> **如果 Ansible 尚未在某台主机上收集 facts，你就无法通过 `hostvars` 访问它的 facts——除非启用了 fact caching。**
>
> > [!warning] 原文交叉引用错误（第 7 处）
> > 这条的脚注写的是 "See **Chapter 11** for information about fact caching"。第 11 章是 Customizing Hosts, Runs, and Handlers（其中只有 "Manually Gathering Facts"）；**Fact Caching 在第 20 章**。

> [!info] hostvars vs host_vars（原书边栏）
> **请务必分清：**
> - **`hostvars`** —— **在你运行 Ansible 时被计算出来的变量**（运行时的数据结构）。
> - **`host_vars`** —— **一个目录**，你可以用它为某个特定系统定义变量（第 4 章讲的静态目录）。

##### inventory_hostname（p99）

- `inventory_hostname` 是**当前主机的主机名（Ansible 所知的）**。**如果你为主机定义了别名，那它就是别名。**
- 例：inventory 里有 `ubuntu ansible_host=192.168.4.10`，那么 **`inventory_hostname` 就是 `ubuntu`**（而不是 IP）。

**输出当前主机关联的所有变量**（一条非常实用的调试命令）：

```yaml
- debug: var=hostvars[inventory_hostname]
```

##### groups（p99）

当你需要**访问一组主机的变量**时很有用。

> 例：我们正在配置一台**负载均衡主机**，它的配置文件需要 **`web` 组里所有服务器的 IP 地址**。

模板里的片段（原样保留）：

```jinja2
backend web-backend
{% for host in groups.web %}
  server {{ hostvars[host].inventory_hostname }} \
  {{ hostvars[host].ansible_default_ipv4.address }}:80
{% endfor %}
```

生成出来的文件（原样保留）：

```
backend web-backend
  server georgia.example.com 203.0.113.15:80
  server newhampshire.example.com 203.0.113.25:80
  server newjersey.example.com 203.0.113.38:80
```

> [!note] 核心收益
> **用 `groups` 变量，你只需一个组名就能在配置文件模板里遍历该组的主机——你可以改变组里的主机，而完全不用改配置模板。**
> 这是 "**配置文件的真相来源是 inventory，而不是当时写死的 IP 清单**" 这一原则的具体实现。

#### Extra Variables on the Command Line 命令行额外变量（p100）

**用 `-e var=value` 传给 `ansible-playbook` 的变量具有最高优先级**——这意味着你可以用它**覆盖已经定义好的变量**。

**Example 5-12. Setting a variable from the command line**

```bash
$ ansible-playbook 4-12-greet.yml -e greeting=hiya
```

- **当你想把 playbook 当成一个"接受命令行参数的 shell 脚本"来用时**，就用 `-e variable=value` 这种方式——**`-e` 本质上是让你连变量带值一起传进去。**
- **多次指定 `-e` 就能传任意多个变量值。**

**Example 5-13. Outputting a message specified by a variable**（原样保留）：

```yaml
---
- name: Pass a message on the command line
  hosts: localhost
  gather_facts: false
  vars:
    greeting: "you didn't specify a message"
  tasks:
    - name: Output a message
      debug:
        msg: "{{ greeting }}"
...
```

```bash
$ ansible-playbook 4-12-greet.yml -e greeting=hiya
```

```
PLAY [Pass a message on the command line] **************************************
TASK [Gathering Facts] *********************************************************
ok: [localhost]
TASK [Output a message] ********************************************************
ok: [localhost] ==> {
    "msg": "hiya"
}
PLAY RECAP *********************************************************************
localhost : ok=2  changed=0  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
```

> [!warning] 值里有空格时该怎么引
> ```bash
> $ ansible-playbook greet.yml -e 'greeting="hi there"'
> ```
> **两层引号各有用途**：
> - **外层单引号**包住整个 `'greeting="hi there"'` —— 让 **shell** 把它当**单一参数**传给 Ansible；
> - **内层双引号**包住 `"hi there"` —— 让 **Ansible** 把这段消息当作**一个字符串**。

**也可以传文件而不是逐个传值**：把 **`@filename.yml`** 作为 `-e` 的参数。

**Example 5-14. greetvars.yml**

```yaml
greeting: hiya
```

```bash
$ ansible-playbook 5-12-greet.yml -e @5-14-greetvars.yml
```

**Example 5-15. Displaying a variable given with the -e flag**（原样保留）：

```yaml
---
- name: Show any variable during debugging.
  hosts: all
  gather_facts: true
  tasks:
    - debug: var="{{ variable }}"
...
```

> [!tip] "变量变量"（variable variable）调试技巧
> ```bash
> $ ansible-playbook 5-15-variable-variable.yml -e variable=ansible_python
> ```
> 这实际上给了你一个**可以任意指定要看哪个变量的"元变量"**——调试时非常顺手。

> [!warning] 原文文件名前后不一致
> 同一节里出现了 **`4-12-greet.yml`**（Example 5-12、Example 5-13 的调用处）、**`greet.yml`**（讲空格引号的那条命令）、**`5-12-greet.yml`**（`-e @5-14-greetvars.yml` 那条命令）三种文件名写法；而 **Example 5-15 的正文调用又写成 `5-15-variable-variable.yml`**，但 Example 5-15 标题下的代码块本身不含文件名。
> 推测是排版时把"例子编号"与"文件名"混用了。**理解意图即可，不要照抄文件名。**

#### Precedence 优先级（p102）

同一种方式不行——同一个变量可能**用不同方式定义多次、值还不同**。**应尽量避免**，但如果避免不了，**记住 Ansible 的优先级规则**：同一变量被多种方式定义时，**优先级规则决定哪个值胜出（或覆盖）**。

> [!note] 经验法则
> **离主机越近，优先级越高。** 所以：**`group_vars` 压过 role defaults**；**`host_vars` 压过 `group_vars`**。

**完整的优先级顺序（从低到高，最后列出的会覆盖前面所有）**：

| # | 变量来源 |
|---|---|
| 1 | **command line values**（如 `-u my_user`；**注意这些不是变量**） |
| 2 | **role defaults**（`role/defaults/main.yml`） |
| 3 | inventory file or script **group vars** |
| 4 | inventory `group_vars/all` |
| 5 | playbook `group_vars/all` |
| 6 | inventory `group_vars/*` |
| 7 | playbook `group_vars/*` |
| 8 | inventory file or script **host vars** |
| 9 | inventory `host_vars/*` |
| 10 | playbook `host_vars/*` |
| 11 | **host facts / cached set_facts** |
| 12 | **play vars** |
| 13 | play `vars_prompt` |
| 14 | play `vars_files` |
| 15 | **role vars**（`role/vars/main.yml`） |
| 16 | **block vars**（仅对 block 内的 task 生效） |
| 17 | **task vars**（仅对该 task 生效） |
| 18 | `include_vars` |
| 19 | **`set_facts` / registered vars** |
| 20 | **role（及 `include_role`）params** |
| 21 | **include params** |
| 22 | **extra vars**（如 `-e "user=my_user"`） |

> [!warning] 最容易记反的两组
> - **role defaults（2）最低**，**role vars（15）却很高**——两者都在 role 里，名字接近但优先级天差地别。
> - **`set_facts` / registered vars（19）高于 `include_vars`（18）和 role params（20 除外）**——所以**一旦 set_fact，后续逃不出它的值**。
> - **`-e`（22）永远是最后赢家**。

#### Conclusion 小结（p103）

本章覆盖了定义与访问变量和 facts 的多种方式。**把变量与 task 分离、并创建带有合适变量值的 inventory**，就能为你的软件创建 staging 环境。**Ansible 在"在合适的层级定义数据"这一点上非常强大且灵活。** 下一章聚焦一个真实的应用部署示例。

> [!question] 第 5 章自测
> 1. `register` 出来的变量值总是什么类型？为什么官方文档帮不上忙？作者推荐什么办法摸清 module 的返回值？
> 2. `command` 模块返回值里 `changed` 为何总是 `true`？怎么覆盖？
> 3. 访问字典键的两种写法各有什么优劣？什么时候必须用下标？
> 4. `setup` 模块的 `filter` 参数有什么限制？
> 5. 自定义模块如何"返回 facts"？这类模块**不需要**做什么？
> 6. `/etc/ansible/facts.d` 下支持哪三种类型的文件？对应的变量名是怎么映射的？
> 7. 为什么 `hostvars` 访问别的主机 facts 时会拿不到？
> 8. 用 `groups` + `hostvars` 在模板里遍历一组主机的收益是什么？
> 9. `-e 'greeting="hi there"'` 为什么需要两层引号？
> 10. 变量优先级的经验法则是什么？role defaults 与 role vars 谁高？`-e` 排第几？

---

### 第 6 章 Introducing Mezzanine: Our Test Application 被测应用介绍（p105）

> [!abstract] 本章主线
> 第 3 章讲了写 playbook 的基础。**但现实总比编程书的入门章节更混乱**，所以本章要走过一个**部署 nontrivial 应用**的完整例子，下一章做实现。
>
> 示例应用是一个开源 CMS：**Mezzanine** —— **精神上类似 WordPress**，构建在 **Django**（免费的、基于 Python 的 Web 应用框架）之上。
>
> 本章的真正价值是讲清一件事：**为什么"开发模式跑起来"和"生产环境部署"是两回事**——答案就是 4 个组件：**Postgres**（数据库）+ **Gunicorn**（应用服务器）+ **NGINX**（Web 服务器/反向代理）+ **Supervisor**（进程管理器）。

#### Why Is Deploying to Production Complicated? 为什么部署到生产这么复杂（p105）

**Example 6-1. Running Mezzanine in development mode**（Ubuntu Focal/64，原样保留）：

```bash
$ sudo apt-get install -y python3-venv
$ python3 -m venv venv
$ source venv/bin/activate
$ pip3 install wheel
$ pip3 install mezzanine
$ mezzanine-project myproject
$ cd myproject
$ sed -i 's/ALLOWED_HOSTS = \[\]/ALLOWED_HOSTS = ["*"]/' myproject/settings.py
$ python manage.py migrate
$ python manage.py runserver 0.0.0.0:8000
```

> [!note] 原书脚注
> 这"把 Python 包装进了一个 virtualenv"；**在线的示例会自动供给一台 Vagrant VM。**

启动后终端上会出现的 banner（原样保留）：

```
              .....
          _d^^^^^^^^^b_
       .d''           ``b.
     .p'                `q.
    .d'                   `b.
   .d'                     `b.   * Mezzanine 4.3.1
   ::                       ::   * Django 1.11.29
  ::    M E Z Z A N I N E    ::  * Python 3.8.5
   ::                       ::   * SQLite 3.31.1
   `p.                     .q'   * Linux 5.4.0-74-generic
    `p.                   .q'
     `b.                 .d'
       `q..          ..p'
          ^q........p^
              ''''
Performing system checks...
System check identified no issues (0 silenced).
June 15, 2021 - 19:24:35
Django version 1.11.29, using settings 'myproject.settings'
Starting development server at http://0.0.0.0:8000/
Quit the server with CONTROL-C.
```

| 版本事实 | 值 |
|---|---|
| Mezzanine | **4.3.1** |
| Django | **1.11.29** |
| Python | **3.8.5** |
| SQLite | **3.31.1** |
| Linux 内核 | **5.4.0-74-generic** |

- 浏览器访问 **`http://127.0.0.1:8000/`** 就能看到 Figure 6-1 那样的页面。
- **`0.0.0.0` 的含义：这个服务器接受来自每个 IP 地址的连接。**

> [!info] 建议复习原书图表：第 107 页 - 图 6-1（Mezzanine after a fresh install）
> 一句话概括：全新安装后 Mezzanine 的首页样子。
> 核心结论是**开发模式只需要 9 行命令就能得到一个可用的 CMS**——这与后面"生产部署要拆成 4 个组件的工作量"形成直接对照。

> [!warning] 原书前后矛盾（重要）
> 第 6 章正文（p106）说：**"运行 `mezzanine-project` 命令时，Mezzanine 会在 `myproject/fabfile.py` 生成一个 Fabric 部署脚本"**（Fabric 是帮助通过 SSH 自动运行任务的 Python 工具），**"这个脚本将近 700 行，还不算那些同时参与部署的随附配置文件。"**
> 但**第 7 章的脚注（p111）却说："Mezzanine 不再随附用于自动部署的 fabfile。"**
> 也就是说：**用 Ansible 重写这套部署，正是因为上游已经不再提供 Fabric 脚本了。** 原书这一段属于未能同步的说明，如实标注。

**开发模式下 Mezzanine 提供的五种简化**（Figure 6-2）：

| # | 简化 | 生产环境的对应要求 |
|---|---|---|
| 1 | 系统用 **SQLite** 作后端数据库，**并且会在数据库文件不存在时创建它** | 需要真正的数据库服务器（见下节） |
| 2 | **开发 HTTP 服务器同时提供静态内容（图片、`.css`、JavaScript）和动态生成的 HTML** | 静态资源要交给 NGINX |
| 3 | 开发 HTTP 服务器用 **HTTP（不安全）而非 HTTPS** | 必须终结 TLS |
| 4 | 开发 HTTP 服务器进程**在前台运行，占用你的终端窗口** | 必须作为守护进程（daemon）运行 |
| 5 | HTTP 服务器的主机名**永远是 `127.0.0.1`（localhost）** | 需要真实主机名/域名与 `ALLOWED_HOSTS` |

> [!info] 建议复习原书图表：第 108 页 - 图 6-2（Django app in development mode）
> 一句话概括：开发模式下一个进程（dev server）+ 一个 SQLite 文件搞定全部。
> 核心结论是**开发模式把"数据库 / 静态资源 / TLS / 进程管理 / 网络"五个维度全部简化了**——生产部署的复杂度正是逐个把这五个去掉的替代品补回来的过程。

#### Postgres: The Database（p108）

> [!note] 为什么不能用 SQLite 上生产
> **SQLite 是一个 serverless 数据库。** 生产环境你**想要跑一个 server-based 数据库**，因为：
> 1. 它们对**多个并发请求**有更好的支持；
> 2. server-based 数据库**允许我们运行多个 HTTP 服务器来做负载均衡**。

于是你需要部署一个数据库管理系统（如 **MySQL 或 Postgres**）。搭建这样的数据库服务器要做的五件事：

1. **安装**数据库软件
2. 确保数据库**服务正在运行**
3. 在 DBMS 里**创建数据库**
4. **创建一个对该数据库有合适权限的数据库用户**
5. 用该数据库用户的**凭据与连接信息配置 Mezzanine 应用**

#### Gunicorn: The Application Server（p108）

因为 Mezzanine 是 Django 应用，你可以用 Django 的 HTTP 服务器跑它（Django 文档里称之为 **development server**）。**Django 1.11 的文档**原话（值得背诵）：

> **Don't use this server in anything resembling a production environment. It's intended only for use while developing. (We're in the business of making Web frameworks, not Web servers.)**

> [!note] WSGI 标准
> Django 实现了标准的 **Web Server Gateway Interface（WSGI）**（**该协议记录在 PEP 3333**），因此**任何支持 WSGI 的 Python HTTP 服务器都适合运行 Mezzanine 这样的 Django 应用**。
> 我们使用 **Gunicorn**——**最流行的 WSGI HTTP 服务器之一**，也是 Mezzanine 部署脚本所用的那个。

> [!warning] 安全提醒（原文）
> **"Also note that Mezzanine uses an insecure version of Django that is no longer supported."**（本例用的 Django 版本已不再受支持，请勿照此上生产。）

#### NGINX: The Web Server（p109）

- **Gunicorn 会执行我们的 Django 应用**（就像开发服务器那样）。**但 Gunicorn 不会提供任何静态资源（static assets）**——即图片、`.css` 文件、JavaScript 文件。
- 它们之所以叫"静态"，是因为**它们从不变化**——与之对照的是 Gunicorn 提供的**动态生成的网页**。
- **虽然 Gunicorn 可以处理 TLS 加密，但常见做法是配置 NGINX 来处理加密。**

> [!info] 原书脚注
> **Gunicorn 0.17 加入了对 TLS 加密的支持**；在此之前，你**必须使用一个单独的应用程序（如 NGINX）来处理加密**。

> [!info] 建议复习原书图表：第 109 页 - 图 6-3（NGINX as a reverse proxy）
> 一句话概括：NGINX 挡在前面，静态文件自己出，动态请求转给 Gunicorn。
> 核心结论是**按 URL 分流**：**静态资源请求 NGINX 直接从本地文件系统提供；其余请求 NGINX 以反向代理方式，向本机运行的 Gunicorn 服务发起 HTTP 请求**。而且：**到达 NGINX 的请求是加密的 HTTPS，而 NGINX 代理到 Gunicorn 的请求一律是不加密的 HTTP**——这也是为什么 NGINX 与 Gunicorn 通常部署在同一台机器上而不是跨机。

#### Supervisor: The Process Manager（p110）

- 开发模式下应用服务器**跑在终端前台**——**关掉终端，程序就终止了**。
- 对服务器应用，我们需要它**作为后台进程运行**，这样即使关掉启动它时所用的终端会话，它也不会终止。
- 这类进程的俗称是 **daemon（守护进程）或 service（服务）**。
- 我们需要**把 Gunicorn 作为 daemon 运行**，并且希望能**方便地停止和重启它**。
- 有许多服务管理器能做这件事。**我们用 Supervisor，因为 Mezzanine 的部署脚本用的就是它。**

#### Conclusion 小结（p110）

到这一步，你应该对"把一个 Web 应用部署到生产所涉及的各个步骤"有了感觉。**第 7 章讲如何用 Ansible 实现这套部署。**

> [!question] 第 6 章自测
> 1. 开发模式下 Mezzanine 做了哪 5 项简化？每一项在生产里被什么替代？
> 2. 为什么生产环境不能用 SQLite？换成 server-based DB 后要做哪 5 件事？
> 3. WSGI 是什么？为什么它让"换应用服务器"变得可行？（说出 PEP 编号）
> 4. NGINX 与 Gunicorn 的职责边界是什么？用什么决定分流？两者的协议差别是什么？
> 5. 为什么需要 Supervisor（或任何进程管理器）？本书为什么选 Supervisor？

### 第 7 章 Deploying Mezzanine with Ansible 用 Ansible 部署 Mezzanine（p111）

> [!abstract] 本章主线
> 本章把第 6 章讲的 Mezzanine 部署**逐段实现成一个完整的 Ansible playbook**（Example 7-27，**GitHub 上也有**；直接跑之前先看 README）。
>
> 作者的目标是**尽可能贴近 Mezzanine 作者 Stephen McDonald 写的原始脚本**（即 Fabric 脚本的变量名与结构），同时又用 Ansible 的方式解决 Fabric 脚本的几个痛点。
>
> 本章同时是一条"Ansible 中级技巧"流水线：`--list-tasks` 预览 → `vars`/`vars_files` 组织变量 → `become` 精确到 task → apt/pip/git/postgresql_db/locale_gen/django_manage/script/cron/file/template/supervisorctl 等一整排模块 → idempotence 的三件套（`cache_valid_time` / `creates` / 换用幂等命令）。

#### Listing Tasks in a Playbook 列出 task（p111）

**`ansible-playbook --list-tasks`** 会**打印出 playbook 里所有 task 的名字**：

```bash
$ ansible-playbook --list-tasks mezzanine.yml
```

**Example 7-1. List of tasks in Mezzanine playbook**（原样保留）：

```
 playbook: mezzanine.yml
  play #1 (web): Deploy mezzanine
TAGS: []
    tasks:
      Install apt packages
TAGS: []
      Create project path
TAGS: []
      Create a logs directory
TAGS: []
      Check out the repository on the host
TAGS: []
      Create python3 virtualenv TAGS: []
      Copy requirements.txt to home directory
TAGS: []
      Install packages listed in requirements.txt
TAGS: []
      Create project locale
TAGS: []
      Create a DB user
TAGS: []
      Create the database
TAGS: []
      Ensure config path exists TAGS: []
      Create tls certificates
TAGS: []
      Remove the default nginx config file
TAGS: []
      Set the nginx config file TAGS: []
      Enable the nginx config file
TAGS: []
      Set the supervisor config file
TAGS: []
      Install poll twitter cron job
TAGS: []
      Set the gunicorn config file
TAGS: []
      Generate the settings file
TAGS: []
      Apply migrations to create the database, collect static content
TAGS: []
      Set the site id
TAGS: []
      Set the admin password
TAGS: []
```

> [!tip] 一句话价值
> 这是**总结"一个 playbook 要干什么"的便捷方式**——尤其适合 review 一个陌生 playbook。

#### Organization of Deployed Files 部署文件的组织（p112）

- **在 Django 里，一个 web app 叫一个 project**。项目名可以自选，本例取 **`mezzanine_example`**。
- 本 playbook 部署进一台 Vagrant 机器，把文件放进 **Vagrant 用户的 home 目录**。

**Example 7-2. Directory structure under /home/vagrant**（原样保留）：

```
.
|---- logs
|---- mezzanine
|     |___ mezzanine_example
|____ .virtualenvs
      |___ mezzanine_example
```

| 目录 | 内容 |
|---|---|
| `/home/vagrant/mezzanine/mezzanine-example` | 从 GitHub 源码仓库 **clone** 下来的源码 |
| `/home/vagrant/.virtualenvs/mezzanine_example` | **virtualenv 目录**——所有 Python 包都装到这里 |
| `/home/vagrant/logs` | Mezzanine 生成的**日志文件** |

> [!warning] 目录名不一致
> 目录树里的第二级写的是 **`mezzanine-example`**（连字符），而正文要点里也这么写；但同一段的 bullet 文本说的是 `{{ ansible_env.HOME }}/mezzanine/{{ proj_name }}`，其中 `proj_name = mezzanine_example`（下划线）。
> 后面的 `setadmin.py` 脚本注释里写的是 `~/mezzanine/mezzanine_example/mezzanine_example`。**以"下划线 + 最后一次出现"为准**（可能与 Mezzanine 生成代码时的实际目录名有关），此处如实标注原文矛盾。

#### Variables and Secret Variables 变量与秘密变量（p113）

**Example 7-3. Defining the variables**（原样保留）：

```yaml
vars:
  user: "{{ ansible_user }}"
  proj_app: mezzanine_example
  proj_name: "{{ proj_app }}"
  venv_home: "{{ ansible_env.HOME }}/.virtualenvs"
  venv_path: "{{ venv_home }}/{{ proj_name }}"
  proj_path: "{{ ansible_env.HOME }}/mezzanine/{{ proj_name }}"
  settings_path: "{{ proj_path }}/{{ proj_name }}"
  reqs_path: requirements.txt
  manage: "{{ python }} {{ proj_path }}/manage.py"
  live_hostname: 192.168.33.10.nip.io
  domains:
    - 192.168.33.10.nip.io
    - www.192.168.33.10.nip.io
  repo_url: git@github.com:ansiblebook/mezzanine_example.git
  locale: 'en_US.UTF-8'
  # Variables below don't appear in Mezzanine's fabfile.py
  # but I've added them for convenience
  conf_path: /etc/nginx/conf
  tls_enabled: true
  python: "{{ venv_path }}/bin/python"
  database_name: "{{ proj_name }}"
  database_user: "{{ proj_name }}"
  database_host: localhost
  database_port: 5432
  gunicorn_procname: gunicorn_mezzanine
vars_files:
  - secrets.yml
```

> [!note] 三条值得学的写法
> 1. **可以用一个变量定义另一个变量**——例如 `venv_path` 用 `venv_home` 和 `proj_name` 定义。
> 2. **可以在这些变量里引用 Ansible facts**——例如 `venv_home` 用从每台主机收集来的 **`ansible_env`** fact 定义。
> 3. **作者尽量沿用 Mezzanine Fabric 脚本里的变量名**，但又额外加了变量让事情更清楚：**Fabric 脚本直接把 `proj_name` 当数据库名和数据库用户名用；Lorin 为了清晰，更愿意定义中间变量 `database_name` 与 `database_user`，再以 `proj_name` 来定义它们。**

**secrets.yml**：存凭据（密码、token）等需要保密的东西。

> [!tip] 仓库里的实际做法（值得抄）
> **GitHub 仓库里并不真的包含 `secrets.yml`**，而是包含一个 **`secrets.yml.example`**：

```yaml
db_pass: e79c9761d0b54698a83ff3f93769e309
admin_pass: 46041386be534591ad24902bf72071B
secret_key: b495a05c396843b6b47ac944a72c92ed
nevercache_key: b5d87bb4e17c483093296fa321056bdc
# You need to create a Twitter application at https://dev.twitter.com
# in order to get the credentials required for Mezzanine's
# twitter integration.
## See https://mezzanine.readthedocs.io/en/latest/twitter-integration.html
# for details on Twitter integration
twitter_access_token_key: 80b557a3a8d14cb7a2b91d60398fb8ce
twitter_access_token_secret: 1974cf8419114bdd9d4ea3db7a210d90
twitter_consumer_key: 1f1c627530b34bb58701ac81ac3fad51
twitter_consumer_secret: 36515c2b60ee4ffb9d33d972a7ec350a
```

用这个仓库的做法：**把 `secrets.yml.example` 复制成 `secrets.yml`，然后编辑成你自己站点的凭据。**

> [!warning] 安全性提醒（原书边栏，p136）
> - **`secrets.yml` 被写进了 Git 仓库的 `.gitignore`**，防止有人不小心把这些凭据提交上去。
> - **最好避免把未加密的凭据提交到版本控制仓库**，因为涉及安全风险。
> - **这只是维护秘密凭据的策略之一**；也可以把它们作为**环境变量**传入。
> - **另一种选项（原文说第 8 章描述）是用 `ansible-vault` 提交加密版本的 `secrets.yml`**——**注意：ansible-vault 实际在第 10 章**（第 8 章是 Debugging），这是本书第 8 处未同步的交叉引用。

#### Installing Multiple Packages 安装多个包（p114）

需要装两类包：**系统级包（用 apt）** 和 **Python 包（用 pip）**。

> [!note] 为什么两类都要（作者的权衡）
> **系统级包通常比 Python 包更好处理，因为它们是专门为该操作系统设计的。** 但**系统包仓库里往往没有我们需要的 Python 库的最新版本**，所以要用 Python 包来装那些。**这是"稳定性"与"跑最新版"之间的取舍（trade-off）。**

**Example 7-4. Installing system packages**（原样保留）：

```yaml
    - name: Install apt packages
      become: true
      apt:
        update_cache: true
        cache_valid_time: 3600
        pkg:
          - acl
          - git
          - libjpeg-dev
          - libpq-dev
          - memcached
          - nginx
          - postgresql
          - python3-dev
          - python3-pip
          - python3-venv
          - python3-psycopg2
          - supervisor
```

> [!note] 核心考点：批量装包是"一次调用"
> **因为我们要装多个包，Ansible 会把整个列表传给 apt 模块，该模块只会调用 apt 程序一次**，把这整个要安装的包列表传给它。**apt 模块被设计为能整体处理这个列表。**

##### Adding the Become Clause to a Task（p115）

- 在第 3 章的例子里我们希望**整个 playbook 以 root 运行**，所以在 **play** 上加了 `become: true`。
- 部署 Mezzanine 时，**大部分 task 将以 SSH 登录的用户运行，而不是 root**——所以我们不想整个 play 都以 root 跑，只在**选定的 task** 上提权。
- 做法：在需要 root 的 **task** 上加 `become: true`（如 Example 7-4）。
- **Bas 出于审计考虑，偏好把 `become: true` 紧跟在 `- name:` 下面写。**

##### Updating the apt Cache 更新 apt 缓存（p115）

> [!note] 本节所有示例命令都跑在（Ubuntu）**远程主机**上，不是控制机。

Ubuntu 维护着一个缓存，记录 Ubuntu 包仓库中所有可用 apt 包的名称。用 `apt-cache` 程序查询本地缓存：

```bash
$ apt-cache policy libssl-dev
```

**Example 7-5. apt-cache output**（原样保留）：

```
libssl-dev:
  Installed: (none)
  Candidate: 1.1.1f-1ubuntu2.4
  Version table:
     1.1.1f-1ubuntu2.4 500
        500 http://archive.ubuntu.com/ubuntu focal-updates/main amd64 Packages
     1.1.1f-1ubuntu2.3 500
        500 http://security.ubuntu.com/ubuntu focal-security/main amd64 Packages
     1.1.1f-1ubuntu2 500
        500 http://archive.ubuntu.com/ubuntu focal/main amd64 Packages
```

> [!warning] 为什么要关心 apt 缓存的新鲜度
> 有些时候，**Ubuntu 项目发布某个包的新版本时，会把旧版本从包仓库中移除。** 如果某台 Ubuntu 服务器的本地 apt 缓存**没有更新过**，它就会**试图安装一个包仓库里已经不存在的包**。
>
> 命令行上让本地 apt 缓存保持最新的方式是跑 **`apt-get update`**。**但用 Ansible 的 apt 模块时，你要通过传 `update_cache: true` 参数来做这件事**（见 Example 7-4）。
>
> 因为**更新缓存要额外花时间**，而且我们可能**为了调试而连续多次快速跑同一个 playbook**，所以可以用 **`cache_valid_time`** 参数**避免每次都付这笔更新代价**：它指示**只有当缓存比某个阈值更旧时才更新**。Example 7-4 用的是 **`cache_valid_time: 3600`**——只在缓存**超过 3,600 秒（1 小时）**时才更新。

#### Checking Out the Project Using Git 用 Git 检出项目（p117）

Mezzanine 不用写任何自定义代码也能用，但它的强项是建立在 Django 这个 Web 应用平台之上（如果你懂 Python 就很好）。只想要 CMS 你可能直接用 WordPress；**但如果你在写一个要包含 CMS 功能的自定义应用，Mezzanine 是不错的路线。**

部署的一部分是**检出包含你 Django 应用的 Git 仓库**。用 Django 的术语，这个仓库**必须包含一个 project**。作者在 GitHub 上创建了一个含预期文件的 Django project 仓库，本 playbook 部署的就是它。这些文件用 Mezzanine 自带的 `mezzanine-project` 程序生成：

```bash
$ mezzanine-project mezzanine_example
$ chmod +x mezzanine_example/manage.py
```

**Example 7-6. Checking out the Git repository**（原样保留）：

```yaml
    - name: Check out the repository on the host
      git:
        repo: "{{ repo_url }}"
        dest: "{{ proj_path }}"
        version: master
        accept_hostkey: true
```

- 本项目仓库被设为公开以便你能访问，但**一般而言你要通过 SSH 检出私有 Git 仓库**，所以 `repo_url` 用的是 SSH clone 的 scheme：

```yaml
repo_url: git@github.com:ansiblebook/mezzanine_example.git
```

**在家跟着做的前置步骤**（你需要一个 GitHub 账号）：

```bash
1. 把你的公钥加到账号里
2. $ eval $(ssh-agent)
3. $ ssh-add <path to the private key>
```

```bash
$ ssh-add -L
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIN1/YRlI7Oc+KyM6NFZt7fb7pY+btItKHMLbZhdbwhj2
```

**启用 agent forwarding**，在 ansible.cfg 里加：

```ini
[ssh_connection]
ssh_args = -o ForwardAgent=yes
```

> [!tip] 两条排障命令
> ```bash
> $ ansible web -a "ssh-add -L"          # 应看到与本机 ssh-add -L 相同的输出
> $ ansible web -a "ssh -T git@github.com"
> ```
>
> 第二条的成功输出是：
>
> ```
> web | FAILED | rc=1 >>
> Hi bbaassssiiee! You've successfully authenticated, but GitHub does not provide
> shell access.
> ```
>
> **尽管输出里出现了 FAILED 字样（我们无法登录 GitHub 的 bash shell），但只要看到 GitHub 的这条消息，就说明成功了。**——这是判断"ad hoc 命令里 target 侧 SSH 是否可达外部服务"的经典套路。

- 除 `repo` 与 `dest` 外，还传了 **`accept_hostkey`**，它与 host-key 检查有关。

> [!warning] 原文交叉引用存疑
> 原文 "(We discuss SSH agent forwarding and host-key checking in more detail in **Chapter 20**)" —— 第 20 章（Making Ansible Go Even Faster）的目录中并无同名小节；第 8 章 Debugging 里倒是有 "Host Key Verification Failed" 一节。此处大概率也是旧版残留（与第 2 章 p49 的说法一致）。

#### Installing Mezzanine and Other Packages into a Virtual Environment 装进 virtualenv（p118）

可以 root 身份系统级安装 Python 包，但**更好的做法是装到一个隔离环境里以免污染系统级 Python 包**。Python 里这类隔离包环境叫 **virtual environments（virtualenvs）**。**一个用户可以创建多个 virtualenv，并且往 virtualenv 里装包不需要 root 权限。**

Ansible 的 **pip 模块**支持往 virtualenv 里装包，**并且支持在 virtualenv 不存在时创建它**。

**Example 7-7. Install Python virtualenv**（原样保留）：

```yaml
    - name: Create python3 virtualenv
      pip:
        name:
          - pip
          - wheel
          - setuptools
        state: latest
        virtualenv: "{{ venv_path }}"
        virtualenv_command: /usr/bin/python3 -m venv
```

**Example 7-8. Install Python packages**（原样保留）：

```yaml
    - name: Copy requirements.txt to home directory
      copy:
        src: requirements.txt
        dest: "{{ reqs_path }}"
        mode: '0644'
    - name: install packages listed in requirements.txt
      pip:
        virtualenv: "{{ venv_path }}"
        requirements: "{{ reqs_path }}"
```

**Example 7-9. requirements.txt**（仓库里那个，原样保留）：

```
Mezzanine==4.3.1
```

> [!warning] 这里有个"两难"要点
> **注意 requirements.txt 里的 Mezzanine Python 包被钉到了具体版本（4.3.1）。**
> **但那个 requirements.txt 缺了部署所需的其他几个 Python 包**，所以我们**在 playbooks 目录里另写了一个 requirements.txt，然后把它拷到主机上。**
> 换言之：**仓库里那个只钉 Mezzanine 版本，额外的 requirements.txt 负责补齐依赖（并可选择钉死全部版本）。**

> [!warning] 必背：文件权限（mode）的写法陷阱（原书边栏，p142）
> Ansible 允许你为 `file`、`copy`、`template` 等多个模块指定文件权限。**mode 也可以用符号模式**（如 `'u+rwx'` 或 `'u=rw,g=r,o=r'`）。
> **但习惯于 `/usr/bin/chmod` 的人要记住：mode 实际上是八进制数。你必须二选一：**
> 1. **加前导零**，好让 Ansible 的 YAML 解析器知道它是八进制（如 `0644` 或 `01777`）；**或**
> 2. **给它加引号**（如 `'644'` 或 `'1777'`），好让 Ansible 收到一个它能转换的数字的**字符串**。
>
> **如果你给 Ansible 一个不符合上述任一规则的数字，你最终得到的是一个十进制数，会产生意外的结果。**
> **最佳实践：对每个文件的 mode 都写明确——用单引号，并显式声明特殊位（suid, segid）不存在，如 `'0755'`。** 这正是本书例子里全部写 `'0750'`、`'0640'` 的原因。

**想把所有包都钉死**时的选项之一是把所有包都写进 requirements.txt 以保证可重复。

**Example 7-10. Example requirements.txt**（原样保留，共 30 行）：

```
beautifulsoup4==4.9.3
bleach==3.3.0
certifi==2021.5.30
chardet==4.0.0
Django==1.11.29
django-appconf==1.0.4
django-compressor==2.4.1
django-contrib-comments==2.0.0
filebrowser-safe==0.5.0
future==0.18.2
grappelli-safe==0.5.2
gunicorn==20.1.0
idna==2.10
Mezzanine==4.3.1
oauthlib==3.1.1
packaging==21.0
Pillow==8.3.1
pkg-resources==0.0.0
psycopg2==2.9.1
pyparsing==2.4.7
python-memcached==1.59
pytz==2021.1
rcssmin==1.0.6
requests==2.25.1
requests-oauthlib==1.3.0
rjsmin==1.1.0
setproctitle==1.2.2
six==1.16.0
soupsieve==2.2.1
tzlocal==2.1
urllib3==1.26.6
webencodings==0.5.1
```

> [!tip] 如何生成这样一份文件
> 如果你已经有一个装好包的 virtualenv，可以用 `pip freeze` 打印已安装包清单：
>
> ```bash
> $ source .virtualenvs/mezzanine_example/bin/activate
> $ pip freeze > requirements.txt
> ```

**Example 7-11. Specifying package names and version**（原样保留）：

```yaml
- name: Install python packages with pip
  pip:
    virtualenv: "{{ venv_path }}"
    name: "{{ item.name }}"
    version: "{{ item.version }}"
  with_items:
    - {name: mezzanine, version: '4.3.1' }
    - {name: gunicorn, version: '20.1.0' }
    - {name: setproctitle, version: '1.2.2' }
    - {name: psycopg2, version: '2.9.1' }
    - {name: django-compressor, version: '2.4.1' }
    - {name: python-memcached, version: '1.59' }
```

> [!note] 两个细节
> - **`with_items` 传入的是"字典的列表"**，pip 模块迭代时用 `item.name` 与 `item.version` 解引用。
> - **注意版本号周围的单引号**：**这确保它们被当作字面量处理，而不会在极端情况下被四舍五入**（呼应第 3 章"单引号用于版本号/浮点数"的规则）。
> - 本书在这里仍用 **`with_items`**（旧式），第 3 章的 TLS 例子用的是 **`loop`**（新式）——**二者在本章并存**。

#### Complex Arguments in Tasks: A Brief Digression 复杂参数插叙（p121）

调用 module 时可以**把参数作为一个字符串传入**（ad hoc 用法很合适）。以 Example 7-11 的 pip 为例：

```yaml
- name: Install package with pip
  pip: virtualenv={{ venv_path }} name={{ item.name }} version={{ item.version }}
```

不想行长的话，可以用 **YAML 的折叠（`>`）**把字符串参数拆到多行：

```yaml
- name: Install package with pip
  pip: >
    virtualenv={{ venv_path }}
    name={{ item.name }}
    version={{ item.version }}
```

**但 Ansible 提供了更好的多行写法：传一个字典，键是变量名。**

```yaml
- name: Install package with pip
  pip:
    virtualenv: "{{ venv_path }}"
    name: "{{ item.name }}"
    version: "{{ item.version }}"
```

> [!note] 字典式传参为什么更好（四大理由）
> 1. **对那些接受复杂参数、或参数是列表/字典的 module 尤其有用**——`uri` 模块发 Web 请求就是典型例子。
> 2. **可以避免在使用可选参数时可能出现的空白（whitespace）类 bug**。
> 3. **在版本控制系统里工作得非常好。**
> 4. **最大的好处：这是纯 YAML，所有 YAML 解析器和 linter 都懂你在做什么。**

**Example 7-12. Calling a module with complex arguments**（原样保留）：

```yaml
- name: Login to a form based webpage
  uri:
    url: 'https://your.form.based.auth.example.com/login.php'
    method: POST
    body_format: form-urlencoded
    body:
      name: your_username
      password: 'your_password'
      enter: Sign in
    status_code: 302
  register: login
```

> [!warning] 作者的结论
> **带等号（`=`）的记法被认为是老式的，不再被推荐。**
> 如果只是想把参数拆行而没有复杂参数，**选哪种形式只是口味问题**。Bas 通常**偏好字典而不是多行字符串**，但**本书两种形式都用**。

#### Configuring the Database 配置数据库（p123）

Django 在开发模式下用 SQLite 后端（**文件不存在时会自动创建**）。用 Postgres 这类 DBMS 时，需要**先在 Postgres 里创建拥有该数据库的用户账号，然后再创建数据库**，之后再配上凭据。

Ansible 自带 **`postgresql_user`** 与 **`postgresql_db`** 两个模块；**通过 `lc_ctype` 与 `lc_collate` 参数指定 locale 信息**；并用 **`locale_gen`** 模块确保所用 locale 在操作系统里已安装。

**Example 7-13. Creating the database and database user**（原样保留）：

```yaml
    - name: Create project locale
      become: true
      locale_gen:
        name: "{{ locale }}"
    - name: Create a DB user
      become: true
      become_user: postgres
      postgresql_user:
        name: "{{ database_user }}"
        password: "{{ db_pass }}"
    - name: Create the database
      become: true
      become_user: postgres
      postgresql_db:
        name: "{{ database_name }}"
        owner: "{{ database_user }}"
        encoding: UTF8
        lc_ctype: "{{ locale }}"
        lc_collate: "{{ locale }}"
        template: template0
```

> [!note] 核心考点：为什么要 `become_user: postgres`
> **在 Ubuntu 上安装 Postgres 时，安装过程会创建一个名为 `postgres` 的用户，该用户对 Postgres 安装具有管理权限。**
> **由于 root 账号默认在 Postgres 里没有管理权限，我们必须在 playbook 里 become 成 postgres 用户才能执行管理性 task**（如创建用户与数据库）。

- 创建数据库时设置**编码（UTF8）**与 **locale 类别（LC_CTYPE、LC_COLLATE）**。**因为设置了 locale 信息，所以使用 `template0` 作为模板。**

> [!warning] 语料排版问题
> 正文里写的是 "we use **`templateO`** as the template"（字母 O），而 Example 7-13 代码里是 **`template0`**（数字 0）。**以代码为准：`template0`。**

#### Generating the local_settings.py File from a Template（p124）

Django 期望在 **`settings.py`** 里找到 project 特有的设置。**Mezzanine 遵循 Django 的常见 idiom，把这些设置拆成两组**：

| 文件 | 内容 | 位置 |
|---|---|---|
| **`settings.py`** | **所有部署都相同**的设置 | 在**项目仓库**里 |
| **`local_settings.py`** | **随部署而变**的设置 | `.gitignore` 忽略它；部署时生成并上传 |

`settings.py` 里有一段 Python 代码加载 `local_settings.py`。**因为开发者通常会创建并按本地开发需求配置这个文件，`.gitignore` 被配成忽略它。**

**Example 7-14. local_settings.py.j2**（原样保留）：

```jinja2
# Make these unique, and don't share it with anybody.
SECRET_KEY = "{{ secret_key }}"
NEVERCACHE_KEY = "{{ nevercache_key }}"
ALLOWED_HOSTS = [{% for domain in domains %}"{{ domain }}",{% endfor %}]
DATABASES = {
    "default": {
         # Ends with "postgresql_psycopg2", "mysql", "sqlite3" or "oracle".
         "ENGINE": "django.db.backends.postgresql_psycopg2",
         # DB name or path to database file if using sqlite3.
         "NAME": "{{ proj_name }}",
         # Not used with sqlite3.
         "USER": "{{ proj_name }}",
         # Not used with sqlite3.
         "PASSWORD": "{{ db_pass }}",
         # Set to empty string for localhost. Not used with sqlite3.
         "HOST": "127.0.0.1",
         # Set to empty string for default. Not used with sqlite3.
         "PORT": "",
    }
}
CACHE_MIDDLEWARE_KEY_PREFIX = "{{ proj_name }}"
CACHES = {
    "default": {
        "BACKEND": "django.core.cache.backends.memcached.MemcachedCache",
        "LOCATION": "127.0.0.1:11211",
    }
}
SESSION_ENGINE = "django.contrib.sessions.backends.cache"
```

模板大部分很直白（用 `{{ variable }}` 插值），**唯一不平凡的一段逻辑是 `ALLOWED_HOSTS` 那行**（Example 7-15）：

```jinja2
ALLOWED_HOSTS = [{% for domain in domains %}"{{ domain }}",{% endfor %}]
```

**目标与结果**：

```python
# 原来想要的结果
ALLOWED_HOSTS = ["192.168.33.10.nip.io", "www.192.168.33.10.nip.io"]

# 实际生成的结果（多一个尾随逗号）
ALLOWED_HOSTS = ["192.168.33.10.nip.io", "www.192.168.33.10.nip.io",]
```

> [!note] 关键结论
> **for 循环并不会完全得到我们想要的格式——它会带一个尾随逗号。但 Python 对列表里的尾随逗号完全接受，所以可以就这么留着。**

##### What's nip.io?（p125）

域名看起来很奇怪：**`192.168.33.10.nip.io`** 和 **`www.192.168.33.10.nip.io`**——**它们是把 IP 地址嵌在里面的域名**。

- 通常我们把浏览器指向域名而不是 IP。写 playbook 部署 Mezzanine 到 Vagrant 时，**我们想用"它应当被访问所用的域名"来配置这个应用**。
- 问题是：**我们没有一条 DNS 记录指向我们 Vagrant box 的 IP（本例是 192.168.33.10）**。当然你可以自己建（如 `mezzanine-internal.ansiblebook.com` → 192.168.33.10）。
- 更方便的是用免费服务 **nip.io**（由 **Exentrique Solutions** 免费提供）：

> **如果 `AAA.BBB.CCC.DDD` 是一个 IP 地址，那么 DNS 条目 `AAA.BBB.CCC.DDD.nip.io` 会解析到 `AAA.BBB.CCC.DDD`。** 例如 `192.168.33.10.nip.io` 解析到 `192.168.33.10`；**此外 `www.192.168.33.10.nip.io` 也解析到 `192.168.33.10`。**

作者的推荐场景：**把 Web 应用部署到私有 IP 地址做测试时，nip.io 是个很棒的工具。** 替代方案：**直接在本机的 `/etc/hosts` 里加条目**——**离线时这也行得通**。

##### Jinja2 for 循环语法（p126）

把那行拆开更好读：

```jinja2
ALLOWED_HOSTS = [
{% for domain in domains %}
                 "{{ domain }}",
{% endfor %}
                ]
```

生成出来（**仍然是合法的 Python**）：

```python
ALLOWED_HOSTS = [
                 "192.168.33.10.nip.io",
                 "www.192.168.33.10.nip.io",
                ]
```

> [!note] 三条语法要点 + 一条重要特性
> - **`for` 循环必须以 `{% endfor %}` 语句结束。**
> - **`for` 语句和 `endfor` 语句被 `{% %}` 分隔符包围**——**这与我们做变量替换用的 `{{ }}` 分隔符不同。**
> - **在一个 playbook 里已定义的所有变量与 facts 在 Jinja2 模板里都是可用的**，所以**我们永远不需要显式地把变量传给模板。**

#### Running django-manage Commands 运行 django-manage 命令（p127）

Django 应用用一个叫 **`manage.py`** 的特殊脚本执行管理动作：

- **创建数据库表**
- **应用数据库迁移（migrations）**
- **从文件加载 fixtures 到数据库**
- **把 fixtures 从数据库导出到文件**
- **把静态资源拷到合适的目录**

除内建命令外，**Django 应用可以添加自定义命令**。Mezzanine 添加了一个叫 **`createdb`** 的自定义命令，用于**初始化数据库并把静态资源拷到合适位置**。官方 Fabric 脚本做的是：

```bash
$ manage.py createdb --noinput --nodata
```

Ansible 自带 **`django_manage`** 模块调用 manage.py 命令：

```yaml
- name: Initialize the database
  django_manage:
    command: createdb --noinput --nodata
    app_path: "{{ proj_path }}"
    virtualenv: "{{ venv_path }}"
```

> [!warning] 核心考点：Mezzanine 的 `createdb` **不是幂等的**
> **第二次调用就会失败**，报错如下（原样保留）：
>
> ```
> TASK [initialize the database] ********************************************
> fatal: [web]: FAILED! => {"changed": false, "cmd": "./manage.py createdb --
> noinput --nodata", "msg": "\n:stderr: CommandError: Database already create
> d, you probably want the migrate command\n", "path": "/home/vagrant/.virtua
> lenvs/mezzanine_example/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/b
> in:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin", "syspath": ["/tmp/ans
> ible_django_manage_payload_4xfy5e7i/ansible_django_manage_payload.zip", "/u
> sr/lib/python38.zip", "/usr/lib/python3.8", "/usr/lib/python3.8/lib-dynload
> ", "/usr/local/lib/python3.8/dist-packages", "/usr/lib/python3/dist-package
> s"]}
> ```
>
> **解决办法：这个自定义 `createdb` 命令在效果上等价于两个幂等的内建 manage.py 命令：**
>
> | 命令 | 作用 |
> |---|---|
> | **`migrate`** | 为 Django models **创建与更新数据库表** |
> | **`collectstatic`** | 把**静态资源**拷到合适的目录 |
>
> 于是我们得到一个幂等的 task：
>
> ```yaml
> - name: Apply migrations to create the database, collect static content
>   django_manage:
>     command: "{{ item }}"
>     app_path: "{{ proj_path }}"
>     virtualenv: "{{ venv_path }}"
>   loop:
>     - syncdb
>     - collectstatic
> ```
>
> > [!warning] 原文矛盾：正文列举与代码不一致
> > 正文明确说等价的两个命令是 **`migrate`** 与 **`collectstatic`**，但 Example（上面这段）的 loop 列表里第一个却是 **`syncdb`** 而不是 `migrate`。
> > 而**本章末尾的完整 playbook（Example 7-27）里 loop 用的是 `migrate` 与 `collectstatic`**。
> > 结论：**这段中间的示例疑为笔误，请以 Example 7-27 的 `migrate` / `collectstatic` 为准。** 此处如实标注，不做调和。

#### Running Custom Python Scripts in the Context of the Application 在应用上下文中跑自定义 Python 脚本（p128）

初始化应用需要对数据库做两件事：

1. **创建一个 `Site` model 对象**，其中包含我们站点的域名（本例是 `192.168.33.10.nip.io`）
2. **设置管理员用户名与密码**

虽然可以用**裸 SQL 命令**或 **Django data migrations** 来做，**但 Mezzanine 的 Fabric 脚本用的是 Python 脚本**，所以我们也这么做。

> [!warning] 两个棘手之处（也是本节的技术核心）
> 1. **这些 Python 脚本需要在我们创建的 virtualenv 的上下文中运行**；
> 2. **Python 环境需要被正确设置**，好让脚本能 import `~/mezzanine/mezzanine_example/mezzanine_example` 里的 `settings.py`。
>
> 大多数情况下如果需要自定义 Python 代码，我们会写自定义 Ansible module。**但据作者所知，Ansible 不允许在 virtualenv 的上下文中执行 module，所以这条路被排除了。**
> **于是改用 `script` 模块**——它会**把脚本拷过去并执行它**。Lorin 写了两个脚本：一个设 Site 记录，另一个设管理员用户名密码。

**为什么用环境变量而不是命令行参数传参？**

> - **不想通过命令行参数传密码**（**那些会出现在你运行 `ps` 命令时的进程列表里**）；
> - **而且在脚本里解析环境变量比解析命令行参数更容易。**

> [!tip] `environment` 子句
> **可以在 task 上用 `environment` 子句设置环境变量，给它一个包含环境变量名与值的字典。**
> **你可以给任何 task 加 `environment` 子句——不一定非要是 script。**

为了在 virtualenv 上下文中运行这些脚本，**还需要设置 `PATH` 变量，好让路径里的第一个 Python 可执行文件是 virtualenv 里的那个**。

**Example 7-16. Using the script module to invoke custom Python code**（原样保留）：

```yaml
- name: Set the site id
  script: scripts/setsite.py
  environment:
    PATH: "{{ venv_path }}/bin"
    PROJECT_DIR: "{{ proj_path }}"
    PROJECT_APP: "{{ proj_app }}"
    WEBSITE_DOMAIN: "{{ Uve_hostname }}"
- name: Set the admin password
  script: scripts/setadmin.py
  environment:
    PATH: "{{ venv_path }}/bin"
    PROJECT_DIR: "{{ proj_path }}"
    PROJECT_APP: "{{ proj_app }}"
    ADMIN_PASSWORD: "{{ admin_pass }}"
```

> [!warning] 语料 OCR/排版错误
> 上面 **`WEBSITE_DOMAIN: "{{ Uve_hostname }}"`** 显然是错的——变量名应为 **`live_hostname`**（OCR 把 `live` 识别成了 `Uve`）。**Example 7-27 的完整 playbook 里写的是 `WEBSITE_DOMAIN: "{{ live_hostname }}"`，以此为准。**
> 另外，**Example 7-27 里这两个 script task 的 environment 还多了一项 `DJANGO_SETTINGS_MODULE: "{{ proj_app }}.settings"`**，而 Example 7-16 里没有。

**Example 7-17. scripts/setsite.py**（原样保留）：

```python
#!/usr/bin/env python3
""" A script to set the site domain """
# Assumes three environment variables
#
# PROJECT_DIR: root directory of the project
# PROJECT_APP: name of the project app
# WEBSITE_DOMAIN: the domain of the site (e.g., www.example.com)
import os
import sys
# Add the project directory to system path
proj_dir = os.path.expanduser(os.environ['PROJECT_DIR'])
sys.path.append(proj_dir)
proj_app = os.environ['PROJECT_APP']
os.environ['DJANGO_SETTINGS_MODULE'] = proj_app + '.settings'
import django
django.setup()
from django.conf import settings
from django.contrib.sites.models import Site
domain = os.environ['WEBSITE_DOMAIN']
Site.objects.filter(id=settings.SITE_ID).update(domain=domain)
Site.objects.get_or_create(domain=domain)
```

**Example 7-18. scripts/setadmin.py**（原样保留）：

```python
#!/usr/bin/env python3
""" A script to set the admin credentials """
# Assumes three environment variables
#
# PROJECT_DIR: root directory of the project
# PROJECT_APP: name of the project app
# ADMIN_PASSWORD: admin user's password
import os
import sys
# Add the project directory to system path
proj_dir = os.path.expanduser(os.environ['PROJECT_DIR'])
sys.path.append(proj_dir)
proj_app = os.environ['PROJECT_APP']
os.environ['DJANGO_SETTINGS_MODULE'] = proj_app + '.settings'
import django
django.setup()
from django.contrib.auth import get_user_model
User = get_user_model()
u, _ = User.objects.get_or_create(username='admin')
u.is_staff = u.is_superuser = True
u.set_password(os.environ['ADMIN_PASSWORD'])
u.save()
```

> [!warning] 必记：导入顺序
> **环境变量 `DJANGO_SETTINGS_MODULE` 必须在 import django 之前设置好。**
> 两个脚本都用 `get_or_create` / `update` 这类**幂等写法**来呼应 Ansible 的整体哲学。

#### Setting Service Configuration Files 设置服务配置文件（p130）

接下来设置 **Gunicorn（应用服务器）**、**NGINX（Web 服务器）**、**Supervisor（进程管理器）** 的配置文件。

**Example 7-19. Setting configuration files**（原样保留）：

```yaml
- name: Set the gunicorn config file
  template:
    src: templates/gunicorn.conf.py.j2
    dest: "{{ proj_path }}/gunicorn.conf.py"
    mode: '0750'
- name: Set the supervisor config file
  become: true
  template:
    src: templates/supervisor.conf.j2
    dest: /etc/supervisor/conf.d/mezzanine.conf
    mode: '0640'
  notify: Restart supervisor
- name: Set the nginx config file
  become: true
  template:
    src: templates/nginx.conf.j2
    dest: /etc/nginx/sites-available/mezzanine.conf
    mode: '0640'
  notify: Restart nginx
```

- 三种情况都用 **template** 生成配置文件。
- **Supervisor 与 NGINX 进程是由 root 启动的**（虽然运行时会降权到非 root 用户），**所以需要用 `become` 以获得写它们配置文件的权限**。
- **Supervisor 配置文件变化时 → notify `restart supervisor`；NGINX 配置文件变化时 → notify `restart nginx`。被通知的 handler 在 tasks 跑完之后才运行。**

**Example 7-20. Handlers**（原样保留）：

```yaml
handlers:
  - name: Restart supervisor
    become: true
    supervisorctl:
      name: "{{ gunicorn_procname }}"
      state: restarted
  - name: Restart nginx
    become: true
    service:
      name: nginx
      state: restarted
```

**Example 7-21. templates/gunicorn.conf.py.j2**（原样保留）：

```python
from multiprocessing import cpu_count
bind = "unix:{{ proj_path }}/gunicorn.sock"
workers = cpu_count() * 2 + 1
errorlog = "/home/{{ user }}/logs/{{ proj_name }}_error.log"
loglevel = "error"
proc_name = "{{ proj_name }}"
```

**Example 7-22. templates/supervisor.conf.j2**（原样保留）：

```ini
[program:{{ gunicorn_procname }}]
command={{ venv_path }}/bin/gunicorn -c gunicorn.conf.py -p gunicorn.pid \
    {{ proj_app }}.wsgi:application
directory={{ proj_path }}
user={{ user }}
autostart=true
stdout_logfile = /home/{{ user }}/logs/{{ proj_name }}_supervisor
autorestart=true
redirect_stderr=true
environment=LANG="{{ locale }}",LC_ALL="{{ locale }}",LC_LANG="{{ locale }}"
```

**唯一带模板逻辑（不只是变量替换）的是 nginx 模板（Example 7-23）**：它用**条件逻辑**在 `tls_enabled` 为 true 时启用 TLS，并用了 **`join` 过滤器**：

```jinja2
server_name {{ domains|join(", ") }};
```

> [!note] `join` 过滤器
> 这段期望变量 `domains` 是一个**列表**，它会**生成一个把 domains 的各元素用逗号分隔的字符串**。本例渲染后：
>
> ```
> server_name 192.168.33.10.nip.io, www.192.168.33.10.nip.io;
> ```

**Example 7-23. templates/nginx.conf.j2**（原样保留）：

```jinja2
upstream {{ proj_name }} {
    server unix:{{ proj_path }}/gunicorn.sock fail_timeout=0;
}
server {
    listen 80;
    {% if tls_enabled %}
    listen 443 ssl;
    {% endif %}
    server_name {{ domains|join(", ") }};
    server_tokens off;
    client_max_body_size 10M;
    keepalive_timeout    15;
    {% if tls_enabled %}
    ssl_certificate      conf/{{ proj_name }}.crt;
    ssl_certificate_key  conf/{{ proj_name }}.key;
    ssl_session_tickets off;
    ssl_session_cache    shared:SSL:10m;
    ssl_session_timeout  10m;
    ssl_protocols TLSv1.3;
    ssl_ciphers EECDH+AESGCM:EDH+AESGCM;
    ssl_prefer_server_ciphers on;
    {% endif %}
    location / {
        proxy_redirect      off;
        proxy_set_header    Host                    $host;
        proxy_set_header    X-Real-IP               $remote_addr;
        proxy_set_header    X-Forwarded-For         $proxy_add_x_forwarded_for;
        proxy_set_header    X-Forwarded-Protocol    $scheme;
        proxy_pass          http://{{ proj_name }};
    }
    location /static/ {
        root            {{ proj_path }};
        access_log      off;
        log_not_found   off;
    }
    location /robots.txt {
        root            {{ proj_path }}/static;
        access_log      off;
        log_not_found   off;
    }
    location /favicon.ico {
        root            {{ proj_path }}/static/img;
        access_log      off;
        log_not_found   off;
    }
}
```

> [!note] 这个模板值得记的几点
> - **upstream 用 Unix socket**（`unix:{{ proj_path }}/gunicorn.sock`）而不是 TCP 端口——呼应第 6 章"NGINX 代理到本机 Gunicorn"。
> - **`$host` / `$remote_addr` 等 NGINX 变量不会被 Jinja2 吃掉**（因为 Jinja2 只认 `{{ }}` 和 `{% %}`）——这是"模板引擎与配置语言共处"的常见情形。
> - **你可以创建带 `if/else`、`for` 循环等控制结构的模板**，Jinja2 有大量把你的变量、facts、inventory 数据转换成配置文件的能力。
> - 注意此处 **`ssl_protocols TLSv1.3`**，而第 3 章 NGINX 模板里写的是 **`ssl_protocols TLSv1.2`**（TLS 支持 vs TLS 版本的例子，版本不同属正常演进）。

#### Enabling the NGINX Configuration 启用 NGINX 配置（p133）

> [!note] Ubuntu 上的约定
> 把配置文件放在 **`/etc/nginx/sites-available`**，然后**通过创建一个指向 `/etc/nginx/sites-enabled` 的符号链接来启用它**。（**在 Red Hat 系上这个位置是 `/etc/nginx/conf.d`**。）

Mezzanine 的 Fabric 脚本**直接把配置文件拷进 `sites-enabled`**，但**作者特意偏离了 Mezzanine 的做法**——"**因为这给了我们一个用 `file` 模块创建符号链接的借口**"，另外**还需要删掉 NGINX 包在 `/etc/nginx/sites-enabled/default` 建立的默认配置文件**。

**Example 7-24. Enabling NGINX configuration**（原样保留）：

```yaml
- name: Remove the default nginx config file
  become: true
  file:
    path: /etc/nginx/sites-enabled/default
    state: absent
  notify: Restart nginx
- name: Set the nginx config file
  become: true
  template:
    src: templates/nginx.conf.j2
    dest: /etc/nginx/sites-available/mezzanine.conf
    mode: '0640'
  notify: Restart nginx
- name: Enable the nginx config file
  become: true
  file:
    src: /etc/nginx/sites-available/mezzanine.conf
    dest: /etc/nginx/sites-enabled/mezzanine.conf
    state: link
    mode: '0777'
  notify: Restart nginx
```

> [!note] file 模块在本例的两类用法（原书总结）
> **`file` 模块用于：创建目录、符号链接和空文件；删除文件、目录和符号链接；以及设置权限与属主等属性。**
> 本例用它做了两件事：**创建符号链接**（`state: link`）和**删除默认配置文件**（`state: absent`）。

#### Installing TLS Certificates 安装 TLS 证书（p134）

playbook 定义了变量 **`tls_enabled`**：为 true 时安装 TLS 证书。**本例用自签名证书，所以 playbook 会在证书不存在时创建它。生产部署中你应该拷贝一份从证书颁发机构获得的现有 TLS 证书。**

**Example 7-25. Installing TLS certificates**（原样保留）：

```yaml
- name: Ensure config path exists
  become: true
  file:
    path: "{{ conf_path }}"
    state: directory
    mode: '0755'
- name: Create tls certificates
  become: true
  command: >
    openssl req -new -x509 -nodes -out {{ proj_name }}.crt
    -keyout {{ proj_name }}.key -subj '/CN={{ domains[0] }}' -days 365
  args:
    chdir: "{{ conf_path }}"
    creates: "{{ conf_path }}/{{ proj_name }}.crt"
  when: tls_enabled
  notify: Restart nginx
```

| 要素 | 说明 |
|---|---|
| **`when: tls_enabled`** | 如果 `tls_enabled` 求值为 **false，Ansible 会跳过这个 task** |
| 为什么用 `command` | **Ansible 没有自带创建 TLS 证书的模块**，所以用 command 模块调 `openssl` 生成自签名证书 |
| **`>` 折叠语法** | 命令很长，用 **YAML 的 `>`** 把它拆到多行 |
| **`chdir: "{{ conf_path }}"`** | **在运行命令之前切换目录** |
| **`creates: "{{ conf_path }}/{{ proj_name }}.crt"`** | **实现幂等**：Ansible **先检查主机上该文件是否已存在**；**若已存在就跳过这个 task** |
| **`-subj '/CN={{ domains[0] }}'`** | 注意用了 **`domains[0]`**（列表第一项）作为 CN |
| **`-days 365`** | 有效期 365 天 |

#### Installing Twitter Cron Job 安装 Twitter cron 任务（p135）

运行 `manage.py poll_twitter` 时，Mezzanine 会检索与已配置账号相关的推文并显示在首页。**Mezzanine 自带的 Fabric 脚本通过安装一个每五分钟运行一次的 cron job 来保持这些推文最新。**

如果完全照搬 Fabric 脚本，我们会用 template 模块把一个 cron 脚本拷进 `/etc/cron.d`。**但 Ansible 自带 `cron` 模块，可以创建或删除 cron job——作者认为这更优雅（more elegant）。**

**Example 7-26. Installing the cron job for polling Twitter**（原样保留）：

```yaml
- name: Install poll twitter cron job
  cron:
    name: "poll twitter"
    minute: "*/5"
    user: "{{ user }}"
    job: "{{ manage }} poll_twitter"
```

手工 SSH 上去用 `crontab -l` 可以看到装出来的 job（以 Vagrant 用户部署时）：

```
#Ansible: poll twitter
*/5 * * * * /home/vagrant/.virtualenvs/mezzanine_example/bin/python3 \
/home/vagrant/mezzanine/mezzanine_example/manage.py poll_twitter
```

> [!note] 核心考点：Ansible 怎么"按名字删除"cron job
> **注意第一行那条注释。Ansible cron 模块正是靠它来支持按名字删除 cron job：**
>
> ```yaml
> - name: Remove cron job
>   cron:
>     name: "poll twitter"
>     state: absent
> ```
>
> **cron 模块会去找与 name 匹配的注释行，然后删除与该注释关联的 job。**

#### The Full Playbook 完整 playbook（p136）

**Example 7-27. mezzanine.yml: The complete playbook**（原样保留——这是全书最重要的一份样例，建议通读并逐段背诵）：

```yaml
---
- name: Deploy mezzanine
  hosts: web
  vars:
    user: "{{ ansible_user }}"
    proj_app: 'mezzanine_example'
    proj_name: "{{ proj_app }}"
    venv_home: "{{ ansible_env.HOME }}/.virtualenvs"
    venv_path: "{{ venv_home }}/{{ proj_name }}"
    proj_path: "{{ ansible_env.HOME }}/mezzanine/{{ proj_name }}"
    settings_path: "{{ proj_path }}/{{ proj_name }}"
    reqs_path: '~/requirements.txt'
    manage: "{{ python }} {{ proj_path }}/manage.py"
    live_hostname: 192.168.33.10.nip.io
    domains:
      - 192.168.33.10.nip.io
      - www.192.168.33.10.nip.io
    repo_url: 'git@github.com:ansiblebook/mezzanine_example.git'
    locale: 'en_US.UTF-8'
    # Variables below don't appear in Mezannine's fabfile.py
    # but I've added them for convenience
    conf_path: /etc/nginx/conf
    tls_enabled: true
    python: "{{ venv_path }}/bin/python3"
    database_name: "{{ proj_name }}"
    database_user: "{{ proj_name }}"
    database_host: localhost
    database_port: 5432
    gunicorn_procname: gunicorn_mezzanine
  vars_files:
    - secrets.yml
  tasks:
    - name: Install apt packages
      become: true
      apt:
        update_cache: true
        cache_valid_time: 3600
        pkg:
          - acl
          - git
          - libjpeg-dev
          - libpq-dev
          - memcached
          - nginx
          - postgresql
          - python3-dev
          - python3-pip
          - python3-venv
          - python3-psycopg2
          - supervisor
    - name: Create project path
      file:
        path: "{{ proj_path }}"
        state: directory
        mode: '0755'
    - name: Create a logs directory
      file:
        path: "{{ ansible_env.HOME }}/logs"
        state: directory
        mode: '0755'
    - name: Check out the repository on the host
      git:
        repo: "{{ repo_url }}"
        dest: "{{ proj_path }}"
        version: master
        accept_hostkey: true
    - name: Create python3 virtualenv
      pip:
        name:
          - pip
          - wheel
          - setuptools
        state: latest
        virtualenv: "{{ venv_path }}"
        virtualenv_command: /usr/bin/python3 -m venv
    - name: Copy requirements.txt to home directory
      copy:
        src: requirements.txt
        dest: "{{ reqs_path }}"
        mode: '0644'
    - name: Install packages listed in requirements.txt
      pip:
        virtualenv: "{{ venv_path }}"
        requirements: "{{ reqs_path }}"
    - name: Create project locale
      become: true
      locale_gen:
        name: "{{ locale }}"
    - name: Create a DB user
      become: true
      become_user: postgres
      postgresql_user:
        name: "{{ database_user }}"
        password: "{{ db_pass }}"
    - name: Create the database
      become: true
      become_user: postgres
      postgresql_db:
        name: "{{ database_name }}"
        owner: "{{ database_user }}"
        encoding: UTF8
        lc_ctype: "{{ locale }}"
        lc_collate: "{{ locale }}"
        template: template0
    - name: Ensure config path exists
      become: true
      file:
        path: "{{ conf_path }}"
        state: directory
        mode: '0755'
    - name: Create tls certificates
      become: true
      command: >
        openssl req -new -x509 -nodes -out {{ proj_name }}.crt
        -keyout {{ proj_name }}.key -subj '/CN={{ domains[0] }}' -days 365
      args:
        chdir: "{{ conf_path }}"
        creates: "{{ conf_path }}/{{ proj_name }}.crt"
      when: tls_enabled
      notify: Restart nginx
    - name: Remove the default nginx config file
      become: true
      file:
        path: /etc/nginx/sites-enabled/default
        state: absent
      notify: Restart nginx
    - name: Set the nginx config file
      become: true
      template:
        src: templates/nginx.conf.j2
        dest: /etc/nginx/sites-available/mezzanine.conf
        mode: '0640'
      notify: Restart nginx
    - name: Enable the nginx config file
      become: true
      file:
        src: /etc/nginx/sites-available/mezzanine.conf
        dest: /etc/nginx/sites-enabled/mezzanine.conf
        state: link
        mode: '0777'
      notify: Restart nginx
    - name: Set the supervisor config file
      become: true
      template:
        src: templates/supervisor.conf.j2
        dest: /etc/supervisor/conf.d/mezzanine.conf
        mode: '0640'
      notify: Restart supervisor
    - name: Install poll twitter cron job
      cron:
        name: "poll twitter"
        minute: "*/5"
        user: "{{ user }}"
        job: "{{ manage }} poll_twitter"
    - name: Set the gunicorn config file
      template:
        src: templates/gunicorn.conf.py.j2
        dest: "{{ proj_path }}/gunicorn.conf.py"
        mode: '0750'
    - name: Generate the settings file
      template:
        src: templates/local_settings.py.j2
        dest: "{{ settings_path }}/local_settings.py"
        mode: '0750'
    - name: Apply migrations to create the database, collect static content
      django_manage:
        command: "{{ item }}"
        app_path: "{{ proj_path }}"
        virtualenv: "{{ venv_path }}"
      with_items:
        - migrate
        - collectstatic
    - name: Set the site id
      script: scripts/setsite.py
      environment:
        PATH: "{{ venv_path }}/bin"
        PROJECT_DIR: "{{ proj_path }}"
        PROJECT_APP: "{{ proj_app }}"
        DJANGO_SETTINGS_MODULE: "{{ proj_app }}.settings"
        WEBSITE_DOMAIN: "{{ live_hostname }}"
    - name: Set the admin password
      script: scripts/setadmin.py
      environment:
        PATH: "{{ venv_path }}/bin"
        PROJECT_DIR: "{{ proj_path }}"
        PROJECT_APP: "{{ proj_app }}"
        ADMIN_PASSWORD: "{{ admin_pass }}"
  handlers:
    - name: Restart supervisor
      become: true
      supervisorctl:
        name: "{{ gunicorn_procname }}"
        state: restarted
    - name: Restart nginx
      become: true
      service:
        name: nginx
        state: restarted
...
```

> [!warning] Example 7-3 / 7-16 与 Example 7-27 之间的几处差异（以 7-27 为准）
> | 位置 | Example 7-3 / 7-16 | Example 7-27（完整版） |
> |---|---|---|
> | `python` | `{{ venv_path }}/bin/python` | **`{{ venv_path }}/bin/python3`** |
> | `reqs_path` | `requirements.txt` | **`'~/requirements.txt'`** |
> | `proj_app` | `mezzanine_example`（未引号） | **`'mezzanine_example'`**（加了单引号） |
> | script 的 `WEBSITE_DOMAIN` | `{{ Uve_hostname }}`（OCR 错字） | **`{{ live_hostname }}`** |
> | script 的 environment | 无 `DJANGO_SETTINGS_MODULE` | **多了 `DJANGO_SETTINGS_MODULE: "{{ proj_app }}.settings"`** |
> | 注释拼写 | — | 注释里 `Mezannine`（少一个 z），而 Example 7-3 里是 `Mezzanine`（正确） |

> [!note] 作者对这份 playbook 的自我评价（很重要）
> **"当所有动作和变量都列在一个文件里时，playbook 会变得比需要的更长、也更难维护。所以这份 playbook 应被视为你 Ansible 教育过程中的一个台阶。我们会在下一章讨论更好的组织方式。"**（下一章 = 第 9 章 Roles；第 8 章是排障。此处"next chapter"的说法与目录不符，但语义指向 roles。）

#### Running the Playbook Against a Vagrant Machine 对着 Vagrant 机器跑（p140）

`live_hostname` 与 `domains` 变量假设我们要部署到的主机可通过 **`192.168.33.10`** 访问。

**Example 7-28. Vagrantfile**（原样保留）：

```ruby
Vagrant.configure("2") do |this|
  # Forward ssh-agent for cloning from Github.com
  this.ssh.forward_agent = true
  this.vm.define "web" do |web|
    web.vm.box = "ubuntu/focal64"
    web.vm.hostname = "web"
    # This IP is used in the playbook
    web.vm.network "private_network", ip: "192.168.33.10"
    web.vm.network "forwarded_port", guest: 80, host: 8000
    web.vm.network "forwarded_port", guest: 443, host: 8443
    web.vm.provider "virtualbox" do |virtualbox|
      virtualbox.name = "web"
    end
  end
  this.vm.provision "ansible" do |ansible|
    ansible.playbook = "mezzanine.yml"
    ansible.verbose = "v"
    ansible.compatibility_mode = "2.0"
    ansible.host_key_checking = false
  end
end
```

- 有了这个 provision 块，**把 Mezzanine 部署进一台全新的 Vagrant 机器是完全自动化的**：

```bash
$ vagrant up
```

- 部署完成后可在以下任一 URL 访问：
  - `http://192.168.33.10.nip.io`
  - `https://192.168.33.10.nip.io`
  - `http://www.192.168.33.10.nip.io`
  - `https://www.192.168.33.10.nip.io`

#### Troubleshooting 排障（p140）

##### Cannot Check Out Git Repository（p140）

名为 "check out the repository on the host" 的 task 失败，报：

```
fatal: Could not read from remote repository.
```

> [!tip] 可能的修复
> **删除你 `~/.ssh/known_hosts` 文件里已存在的 `192.168.33.10` 条目。**

##### Cannot Reach 192.168.33.10.nip.io（p142）

**有些 WiFi 路由器自带的 DNS 服务器不会解析 `192.168.33.10.nip.io` 这样的主机名。** 检查一下：

```bash
dig +short 192.168.33.10.nip.io
```

正常输出应为：

```
192.168.33.10
```

> [!tip] 输出为空怎么办
> 说明你的 DNS 服务器拒绝解析 nip.io 主机名。**变通办法：往 `/etc/hosts` 里加一行**
>
> ```
> 192.168.33.10 192.168.33.10.nip.io
> ```

##### Bad Request (400)（p142）

如果浏览器返回 **"Bad Request (400)"**，多半是**你用来访问 Mezzanine 站点的主机名或 IP 地址不在 Mezzanine 配置文件的 `ALLOWED_HOSTS` 列表里**。这个列表由 playbook 里的 `domains` 变量填充：

```yaml
domains:
  - 192.168.33.10.nip.io
  - www.192.168.33.10.nip.io
```

#### Conclusion 小结（p142）

本场景里我们把 Mezzanine **整个部署在单台机器上**。你现在已经见过部署一个真实应用是什么样子了。

> [!warning] 原文过渡段的小问题
> 结论说 "The **next chapter** covers some more advanced features of Ansible that didn't come up in our example. We'll show a playbook that deploys across the database and web services on separate hosts" —— 按目录，**下一章（第 8 章）是 Debugging Ansible Playbooks**，并不包含"跨 db/web 分离主机部署"的 playbook；这类分离部署的讨论主要在第 9 章 Roles（`database` role + `mezzanine` role）。

> [!question] 第 7 章自测
> 1. `--list-tasks` 的作用是什么？它列出的任务顺序与 playbook 书写顺序一致吗？
> 2. 为什么作者要把 `secrets.yml` 放进 `.gitignore` 并用 `secrets.yml.example`？还有哪两种替代策略？
> 3. `cache_valid_time: 3600` 解决什么问题？apt 缓存过期为什么会导致安装包失败？
> 4. 为什么 `become_user: postgres` 而不是直接 `become: true` 到 root？
> 5. `file` 模块的 mode 为什么必须加引号或前导零？推荐写法是什么？
> 6. Mezzanine 的 `createdb` 为什么不幂等？用什么两个命令替代？
> 7. 为什么用 `script` 模块而不是自定义 module？为什么用环境变量而不是命令行参数传密码？
> 8. `creates:` 与 `chdir:` 在这份 playbook 里各自解决了什么？
> 9. Ansible 的 cron 模块是如何做到"按名字删除"一个 cron job 的？
> 10. 这份 playbook 的作者自评缺点是什么？下一阶段（第 9 章）怎么改进？

## 第二部分 工程化与扩展：调试 / Roles / 复杂 Playbook（第 8-11 章）

### 第 8 章 Debugging Ansible Playbooks 调试 playbook（p143）

> [!abstract] 本章主线
> 面对现实吧：**错误总会发生**——不管是你 playbook 里的 bug，还是控制机上某个配置文件里的错误值。本章盘点一批**帮你把错误揪出来**的技术。
>
> 工具链一条龙：**让报错变得可读（debug callback）→ 排 SSH 连不上 → 四大 SSH 常见坑 → debug 模块 → playbook 交互式 debugger → assert 断言 → 执行前四个"sanity-check"标志 → tags → limits**。

#### Humane Error Messages 人性化的报错（p143）

Ansible task 失败时，**输出格式对人类读者并不友好**。书中写作期间产生的一条真实报错：

```
TASK [mezzanine : check out the repository on the host]
************************
fatal: [web]: FAILED! => {"changed": false, "cmd": "/usr/bin/git ls-remote
'' -h refs/heads/master", "msg": "Warning:********@github.com: Permission
denied (publickey).\r\nfatal: Could not read from remote
repository.\n\nPlease make sure you have the correct access rights\nand the
repository exists.", "rc": 128, "stderr": "Warning: Permanently added
'github.com,140.82.121.4' (RSA) to the list of known
hosts.\r\ngit@github.com: Permission denied (publickey).\r\nfatal: Could not
read from remote repository.\n\nPlease make sure you have the correct access
rights\nand the repository exists.\n", "stderr_lines": ["Warning:
Permanently added 'github.com,140.82.121.4' (RSA) to the list of known
hosts.", "git@github.com: Permission denied (publickey).", "fatal: Could not
read from remote repository.", "", "Please make sure you have the correct
access rights", "and the repository exists."], "stdout": "", "stdout_lines":
[]}
```

**如第 18 章所提到的，`debug` callback 插件让这份输出对人类友好得多**：

```
TASK [mezzanine : check out the repository on the host] ************************
fatal: [web]: FAILED! => {
    "changed": false,
    "cmd": "/usr/bin/git ls-remote '' -h refs/heads/master",
    "rc": 128
}
STDERR:
git@github.com: Permission denied (publickey).
fatal: Could not read from remote repository.
Please make sure you have the correct access rights
and the repository exists.
```

启用方式（ansible.cfg 的 defaults 段）：

```ini
[defaults]
stdout_callback = debug
```

> [!warning] 作者提醒
> **要注意 `debug` callback 插件并不会打印全部信息**；**`yaml` callback 插件的啰嗦程度比你预期的还要低**（原文：the YAML callback plug-in is more verbose than you would expect）。

#### Debugging SSH Issues 排查 SSH 问题（p144）

SSH 服务器完全无响应时：

```bash
$ ansible web -m ping
web | UNREACHABLE! => {
    "changed": false,
    "msg": "Failed to connect to the host via ssh:
kex_exchange_identification: Connection closed by remote host",
    "unreachable": true
}
```

**可能的原因清单（7 条，排查时逐条过）**：

| # | 原因 |
|---|---|
| 1 | **SSH 服务器根本没跑** |
| 2 | SSH 服务器跑在**非标准端口**上 |
| 3 | 你期望的端口上**跑着别的东西** |
| 4 | 端口被**主机上的防火墙**过滤 |
| 5 | 端口被**另一道防火墙**过滤 |
| 6 | **Tcpwrappers** 被配置了，检查 `/etc/hosts.allow` 和 `/etc/hosts.deny` |
| 7 | 主机跑在一个带**微隔离（micro-segmentation）**的 hypervisor 里 |

**在系统控制台上确认 SSH 服务器确实在跑之后**，再远程用 `nc`（或 telnet 客户端）检查 banner：

```bash
$ nc hostname 2222
SSH-2.0-OpenSSH_8.2p1 Ubuntu-4ubuntu0.4
```

然后用 SSH 客户端带 verbose 标志远程连接：

```bash
$ ssh -v user@hostname
```

> [!note] 核心技巧：看 Ansible 到底给底层 SSH 客户端传了什么
> 你可以在命令行上**手工复现**这个问题，因为**你能确切看到 Ansible 传给底层 SSH 客户端的参数**：
>
> ```bash
> $ ansible web -vvv -m ping
> ```
>
> **Example 8-1. Example output when three verbose flags are enabled**（关键片段，原样保留）：
>
> ```
> <127.0.0.1> SSH: EXEC ssh -vvv -4 -o PreferredAuthentications=publickey -o
> ForwardAgent=yes -o StrictHostKeyChecking=no -o Port=2200 -o
> 'IdentityFile="/Users/bas/.vagrant.d/insecure_private_key"' -o
> KbdInteractiveAuthentication=no -o
> PreferredAuthentications=gssapi-with-mic,gssapi-keyex,hostbased,publickey -o
> PasswordAuthentication=no -o 'User="vagrant"' -o ConnectTimeout=10 127.0.0.1
> '/bin/sh -c '"'"'rm -f -r
> /home/vagrant/.ansible/tmp/ansible-tmp-1633182008.6825979-95820-
> 137028099318259/ > /dev/null 2>&1 && sleep 0'"'"''
> ```
>
> 值得记的 Ansible 默认 SSH 选项：`-o ForwardAgent=yes`、`-o StrictHostKeyChecking=no`、`-o PasswordAuthentication=no`、`-o ConnectTimeout=10`，以及 Ansible 先用 `/bin/sh -c` 清理临时目录的那句 rm。

有时在排查连接问题时要 **`--vvvv`** 才能看到 SSH 客户端抛出的错误信息——**这相当于给 Ansible 正在用的 ssh 命令加上 `-v` 标志**：

```bash
$ ansible all -vvvv -m ping
```

> [!note] Example 8-2（四层 verbose）里值得注意的输出点
> - `ESTABLISH SSH CONNECTION FOR USER: vagrant`
> - `debug1: Sending command: /bin/sh -c '/usr/bin/python3 && sleep 0'`（**Ansible 探测远端 Python 解释器的方式**）
> - `debug1: Requesting authentication agent forwarding.`（agent 转发确实被请求了）
> - `Transferred: sent 117208, received 1664 bytes, in 0.4 seconds`
> - 最后仍是 `"ping": "pong"`
>
> **作者特别说明：即便前面有一大堆 debug 消息，只要看到 `"ping": "pong"`，就说明连接是成功的。**

#### Common SSH Challenges 常见 SSH 难题（p147）

Ansible 用 SSH 连接并管理主机（且常带管理权限），其安全方面的挑战值得了解——**它们起初会让不那么认真的用户感到困惑**。

##### PasswordAuthentication no（p147）

> [!note] 核心结论
> `PasswordAuthentication no` **极大提升服务器的安全性**。**默认情况下 Ansible 假设你用 SSH key 连接远程机器。**
> **有 SSH 密钥对是一回事，但公钥需要被分发到你想管理的机器上。** 传统上用 **`ssh-copy-id`**；**但当 PasswordAuthentication 被禁用时，管理员需要用另一个公钥已就位的账号来把你的公钥拷到服务器上——最好是用 `authorized_key` 模块**：

```yaml
- name: Install authorized_keys taken from file
  authorized_key:
    user: "{{ the_user }}"
    state: present
    key: "{{ lookup('file',the_pub_key)  }}"
    key_options: 'no-port-forwarding,from="93.184.216.34"'
    exclusive: true
```

> [!tip] 小知识
> **ed25519 公钥足够短，必要时可以在控制台里直接敲进去。**
> 另外注意 `key_options` 里 `from="93.184.216.34"` 这种**限制来源 IP** 的用法，以及 `exclusive: true`（**独占**：删掉未在此 key 文件中的其他 key）。

##### SSH as a Different User（p148）

- **可以用不同的用户连接不同的主机**。
- **尽可能限制用户以 root 身份登录。**
- 如果某台机器需要特定用户，在 inventory 里设 `ansible_user`：

```ini
[mezzanine]
web ansible_host=192.168.33.10 ansible_user=webmaster
db  ansible_host=192.168.33.11 ansible_user=dba
```

> [!warning] 原文这句话自相矛盾，需留意
> 原书接着写：**"Note that you cannot override that user on the command line, but you can specify a user if it's different:"** 然后给了
>
> ```bash
> $ ansible-playbook --user vagrant -i inventory/hosts mezzanine.yml
> ```
>
> 前半句说"不能在命令行覆盖该用户"，后半句却示范了 `--user`。**合理的理解**：inventory 里设了 `ansible_user` 时优先级很高，`--user` 可能不生效（取决于版本/配置），此处**如实标注原文表述含糊**。
>
> 另外两种做法：**用 SSH config 文件为每台主机定义用户**；**或在 play 的头部带 `remote_user:`，也可以按 task 设置。**

##### Host Key Verification Failed（p148）

连机器时可能遇到：

```
$ ansible -m ping web
web | UNREACHABLE! => {
    "changed": false,
    "msg": "Failed to connect to the host via ssh:
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@\r\n@    WARNING:
REMOTE HOST IDENTIFICATION HAS CHANGED!
@\r\n@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@\r\nIT IS
POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!\r\nSomeone could be
eavesdropping on you right now (man-in-the-middle attack)!\r\nIt is also
possible that a host key has just been changed.\r\nThe fingerprint for the
ED25519 key sent by the remote host
is\nSHA256:+dX3jRW5eoZ+FzQP9jc6cIALXugh9bftvYvaQig+33c.\r\nPlease contact
your system administrator.\r\nAdd correct host key in
/Users/bas/.ssh/known_hosts to get rid of this message.\r\nOffending ED25519
key in /Users/bas/.ssh/known_hosts:2\r\nED25519 host key for 192.168.56.10
has changed and you have requested strict checking.\r\nHost key verification
failed.",
    "unreachable": true
}
```

> [!warning] 正确的处置方式（安全相关，别偷懒）
> **如果发生这种情况，不要关掉 SSH config 里的 StrictHostKeyChecking。**
> **而是把旧的 host key 删掉、再把新的 key 加进去：**
>
> ```bash
> ssh-keygen -R 192.168.33.10
> ssh-keyscan 192.168.56.10 >> ~/.ssh/known_hosts
> ```
>
> （原书第二个命令用的是 `ssh-keyscan 192.168.33.10 >> ~/.ssh/known_hosts`。注意 IP 要与报错里那条一致。）

##### Private Networks 私有网络（p149）

**因为 Ansible 默认使用 OpenSSH 客户端，你可以很方便地用堡垒机（bastion host）**——位于 DMZ 中的一个中央访问点，用于访问私有网络里的其他主机。下面的例子里，**domain `private.cloud` 下的所有主机都可通过 `~/.ssh/config` 里的 `ProxyJump` bastion 设置访问**：

```
Host bastion
  Hostname 100.123.123.123
  User bas
  PasswordAuthentication no
Host *.private.cloud
  User bas
  CheckHostIP no
  StrictHostKeyChecking no
  ProxyJump bastion
```

> [!tip] 原书补充
> **如果用 VPN 搭这个 bastion，你就不需要把 SSH 暴露在互联网上。**
> **Tailscale 是一个基于 WireGuard 的易用 VPN**，它允许**经由 bastion 把客户端的流量转到子网里其他私有主机**，**而不需要在那些主机上做额外配置**。

#### The debug Module（p149）

本书已多次使用 debug 模块——**它就是 Ansible 版的 print 语句**。

**Example 8-3. The debug module in action**（原样保留）：

```yaml
- debug: var=myvariable
- debug: msg="The value of myvariable is {{ var }}"
```

> [!note] 如第 5 章所述，打印当前主机关联的**全部变量**的值：
>
> ```yaml
> - debug: var=hostvars[inventory_hostname]
> ```

#### Playbook Debugger 交互式调试器（p150）

**Ansible 2.5 增加了对交互式 debugger 的支持。** 可以用 **`debugger` 关键字**为某个 **play、role、block 或 task** 启用（或禁用）调试器：

```yaml
- name: deploy mezzanine on web
  hosts: web
  debugger: always
    ...
```

如果像上面这样 `always` 启用，**Ansible 会掉进调试器**，你可以**输入 `c`（continue）逐步走完 playbook**：

```
PLAY [deploy mezzanine on web] *************************************************
TASK [mezzanine : install apt packages] ****************************************
changed: [web]
[web] TASK: mezzanine : install apt packages (debug)> c
TASK [mezzanine : create a logs directory] *************************************
changed: [web]
[web] TASK: mezzanine : create a logs directory (debug)> c
```

**Table 8-1. Debugger commands（调试器支持的七条命令）**（原样保留）

| Command | Shortcut | Action |
|---|---|---|
| print | p | Print information about the task |
| `task.args[key] = value` | no shortcut | Update module arguments |
| `task_vars[key] = value` | no shortcut | Update task variables (you must update_task next) |
| update_task | u | Re-create a task with updated task variables |
| redo | r | Run the task again |
| continue | c | Continue executing, starting with the next task |
| quit | q | Quit the debugger |

**Table 8-2. Variables supported by the debugger**（原样保留）

| Variable | Description |
|---|---|
| `p task` | The name of the task that failed |
| `p task.args` | The module arguments |
| `p result` | The result returned by the failed task |
| `p vars` | Value of all known variables |
| `p vars[key]` | Value of one variable |

一次真实的调试器交互（打印 `task.args`，原样保留）：

```
 TASK [mezzanine : install apt packages ****************************************
ok: [web]
[web] TASK: mezzanine : install apt packages (debug)> p task.args
{'_ansible_check_mode': False,
 '_ansible_debug': False,
 '_ansible_diff': False,
 '_ansible_keep_remote_files': False,
 '_ansible_module_name': 'apt',
 '_ansible_no_log': False,
 '_ansible_remote_tmp': '~/.ansible/tmp',
 '_ansible_selinux_special_fs': ['fuse',
                                 'nfs',
                                 'vboxsf',
                                 'ramfs',
                                 '9p',
                                 'vfat'],
 '_ansible_shell_executable': '/bin/sh',
 '_ansible_socket': None,
 '_ansible_string_conversion_action': 'warn',
 '_ansible_syslog_facility': 'LOG_USER',
 '_ansible_tmpdir': '/home/vagrant/.ansible/tmp/ansible-tmp-1633193380-7157/',
 '_ansible_verbosity': 0,
 '_ansible_version': '2.11.0',
 'cache_valid_time': 3600,
 'pkg': ['git',
         'libjpeg-dev',
         'memcached',
         'python3-dev',
         'python3-pip',
         'python3-venv',
         'supervisor'],
 'update_cache': True}
```

> [!note] 从这个输出能学到三件事
> 1. `task.args` 里**既有我们写的模块参数**（`pkg` / `update_cache` / `cache_valid_time`），**也有大量 `_ansible_*` 内部变量**（check mode、diff、no_log、tmpdir、verbosity、version 等）。
> 2. **`_ansible_version': '2.11.0'`** —— 这是当时运行环境的版本证据。
> 3. **`_ansible_selinux_special_fs`** 列出了 fuse/nfs/vboxsf/ramfs/9p/vfat —— Vagrant 共享目录正是 vboxsf，所以 Ansible 特意把这类文件系统排除在 SELinux 处理之外。
>
> 除了**打印变量**（作者认为**最有用的特性**），**你还可以用调试器修改失败 task 的变量与参数**。

> [!warning] 原书边栏：legacy 用法与 strategy 的相互影响
> - **如果你跑的是老的 playbook 或 role，可能会看到 debugger 被当作一种 strategy 来启用**——**这在较新的 Ansible 版本里可能已被移除。**
> - **在默认的 `linear` strategy 下**：**调试器活动时 Ansible 会中止执行**，**在你输入 `redo` 之后立刻重新运行被调试的 task**。
> - **在 `free` strategy 下**：**Ansible 不会等所有主机**，可能在某台主机的 task 失败之前就给另一台主机排了后面的 task；**调试器活动期间它既不排队也不执行任何 task**，**但所有已排队的 task 会留在队列里，你一退出调试器就立即运行**。

#### The assert Module（p152）

**如果某个指定条件不满足，`assert` 模块会以错误的形式失败。** 例如，**在没有 `enp0s3` 网卡时让 playbook 失败**：

```yaml
- name: Assert that the enp0s3 ethernet interface exists
  assert:
    that: ansible_enp0s3 is defined
```

> [!tip] 使用哲学
> **调试 playbook 时插入断言很有帮助——这样一旦你做的任何一个假设被破坏，失败就会立刻发生。**

> [!warning] 必背：assert 里的代码是 **Jinja2**，不是 Python
> 想断言一个列表的长度时，你会很想这么写：
>
> ```yaml
> # Invalid Jinja2, this won't work!
> assert:
>   that: "len(ports) == 2"
> ```
>
> **不幸的是 Jinja2 并不支持 Python 的内建 `len` 函数。你必须改用 Jinja2 的 `length` 过滤器：**
>
> ```yaml
> assert:
>   that: "ports|length == 2"
> ```

如果想**检查主机文件系统上某个文件的状态**，先调用 **`stat`** 模块、再基于它的返回值做断言会很有用：

```yaml
- name: Stat /boot/grub
  stat:
    path: /boot/grub
  register: st
- name: Assert that /boot/grub is a directory
  assert:
    that: st.stat.isdir
```

**Table 8-3. Stat module return values**（原样保留；**某些平台可能会增加额外字段**）

| Field | Description |
|---|---|
| atime | Last access time of path, in Unix timestamp format |
| attributes | List of file attributes |
| charset | Character set or encoding of the file |
| checksum | Hash value of the file |
| ctime | Time of last metadata update or creation, in Unix timestamp format |
| dev | Numeric ID of the device that the inode resides on |
| executable | Tells you if the invoking user has execute permission on the path |
| exists | If the destination path actually exists or not |
| gid | Numeric ID representing the group of the owner |
| gr_name | Group name of owner |
| inode | Inode number of the path |
| isblk | Tells you if the path is a block device |
| ischr | Tells you if the path is a character device |
| isdir | Tells you if the path is a directory |
| isfifo | Tells you if the path is a named pipe |
| isgid | Tells you if the invoking user's group ID matches the owner's group ID |
| islnk | Tells you if the path is a symbolic link |
| isreg | Tells you if the path is a regular file |
| issock | Tells you if the path is a Unix domain socket |
| isuid | Tells you if the invoking user's ID matches the owner's ID |
| lnk_source | Target of the symlink normalized for the remote filesystem |
| lnk_target | Target of the symlink |
| mimetype | File magic data or mime-type |
| mode | Unix permissions as a string, in octal (e.g., "1777") |
| mtime | Last modification time of path, in Unix timestamp format |
| nlink | Number of hard links to the file |
| pw_name | User name of file owner |
| readable | Tells you if the invoking user has the right to read the path |
| rgrp | Tells you if the owner's group has read permission |
| roth | Tells you if others have read permission |
| rusr | Tells you if the owner has read permission |
| size | Size in bytes for a plain file, amount of data for some special files |
| uid | Numeric ID representing the file owner |
| wgrp | Tells you if the owner's group has write permission |
| woth | Tells you if others have write permission |
| writeable | Tells you if the invoking user has the right to write the path |
| wusr | Tells you if the owner has write permission |
| xgrp | Tells you if the owner's group has execute permission |
| xoth | Tells you if others have execute permission |
| xusr | Tells you if the owner has execute permission |

> [!note] 记忆分组：`is*` 判类型（blk/chr/dir/fifo/lnk/reg/sock）、`isuid`/`isgid` 判权限位、`[rwx]{grp,oth,usr}` 判三类权限、`readable`/`writeable`/`executable` 是**调用者视角**的判断。

#### Checking Your Playbook Before Execution 执行前的检查（p153）

**`ansible-playbook` 命令支持若干标志，让你在执行之前做"健全性检查（sanity-check）"。它们不会执行 playbook。**

##### Syntax Check（p154）

**Example 8-4. Syntax check**

```bash
$ ansible-playbook --syntax-check playbook.yml
```

##### List Hosts（p154）

**Example 8-5. List hosts**

```bash
$ ansible-playbook --list-hosts playbook.yml
```

> [!warning] 遇到这条"可怕的警告"怎么办
> ```
> [WARNING]: provided hosts list is empty, only localhost
> is available. Note that the implicit localhost does not
> match 'all'
> [WARNING]: Could not match supplied host pattern,
> ignoring: db
> [WARNING]: Could not match supplied host pattern,
> ignoring: web
> ```
>
> **即使你的 playbook 只针对 localhost 运行，也必须在 inventory 里显式指定一台主机，否则就会得到这条警告。**
> **如果你的 inventory 起初是空的**（比如你用的是动态 inventory 脚本、还没拉起任何主机），**可以在命令行上显式补上组来绕过去**：
>
> ```bash
> ansible-playbook --list-hosts -i web,db playbook.yml
> ```

##### List Tasks（p154）

**Example 8-6. List tasks**

```bash
$ ansible-playbook --list-tasks playbook.yml
```

> [!note] 回想第 7 章的 Example 7-1 就是用这个标志列出我们第一个 playbook 的 tasks。**再次强调：这些标志都不会执行 playbook。**

##### Check Mode 检查模式（p155）

**`-C` 与 `--check` 标志以 check mode（有时叫 dry run，试运行）运行 Ansible。**
**它告诉你 playbook 里每个 task 是否会修改主机，但不会真的做任何改动。**

```bash
$ ansible-playbook -C playbook.yml
$ ansible-playbook --check playbook.yml
```

> [!warning] check mode 的两个固有挑战
> 1. **playbook 靠后的部分可能只有在前面部分真正执行过后才会成功。**
> 2. **playbook 里用到的模块必须支持 check mode，否则会失败。**
>
> 例如：**对 Example 7-28 跑 check mode 会产生 Example 8-7 那样的错误**，因为这个 task 依赖更早的一个 task（在主机上安装 NGINX 程序）。
>
> **Example 8-7. Check mode failing on a correct playbook**（原样保留）
>
> ```
> TASK [nginx : create ssl certificates] *****************************************
> fatal: [web]: FAILED! => {
>     "changed": false
> }
> MSG:
> Unable to change directory before execution: [Errno 2] No such file or directory:
> b'/etc/nginx/conf'
> ```
>
> **请注意：这个报错并不意味着 playbook 写错了**——它只是说明 check mode 下前置的 `mkdir` 没有真的发生。

> [!warning] 原文引用编号错误
> 正文说 "Running check mode on **Example 7-28** yields the error" —— **Example 7-28 是 Vagrantfile**，包含 NGINX 配置/证书 task 的是 **Example 7-27（mezzanine.yml）**；而且这里 task 名带 `nginx :` 前缀，说明是第 9 章拆成 role 之后的形态。此处如实标注。
>
> （"See **Chapter 19** for more details on how modules implement check mode" 这条是**正确**的——第 19 章 Custom Modules 里有 "Check Mode (Dry Run)" 一节。）

##### Diff (Show File Changes) 显示文件变更（p155）

**`-D` 与 `--diff` 标志输出远端机器上任何文件变更的差异。** **与 `--check` 联用尤其有用**——可以看 Ansible 若真跑会怎么改文件：

```bash
$ ansible-playbook -D --check playbook.yml
$ ansible-playbook --diff --check playbook.yml
```

如果 Ansible 要修改任何文件（**例如用 `copy`、`file`、`template`、`lineinfile` 这类模块**），它会以 `.diff` 格式显示变更：

```
TASK [mezzanine : create a logs directory] *************************************
--- before
+++ after
@@ -1,4 +1,4 @@
 {
     "path": "/home/vagrant/logs",
-    "state": "absent"
+    "state": "directory"
 }
 changed: [web]
```

> [!note] 补充
> **有些模块支持把 `diff` 作为一个 Boolean 参数，告诉它显示还是不显示 diff。**

#### Tags（p156）

**Ansible 允许你给一个 task、一个 role 或一个 play 加一个或多个 tag。** 下面是一个带 `mezzanine` 与 `nginx` 标签的 play 示例（**Bas 偏好在 role 级别用 tag，因为 task 级别的 tag 难维护**）：

```yaml
- name: deploy postgres on db
  hosts: db
  debugger: on_failed
  vars_files:
    - secrets.yml
  roles:
    - role: database
      tags: database
      database_name: "{{ mezzanine_proj_name }}"
      database_user: "{{ mezzanine_proj_name }}"

- name: deploy mezzanine on web
  hosts: web
  debugger: always
  vars_files:
    - secrets.yml
  roles:
    - role: mezzanine
      tags: mezzanine
      database_host: "{{ hostvars.db.ansible_enp0s8.ipv4.address }}"
    - role: nginx
      tags: nginx
```

> [!note] 这段示例里同时能看到第 5 章的两个知识点
> - **`hostvars.db.ansible_enp0s8.ipv4.address`** —— web play 里取 db 主机的 fact，正是 `hostvars` 的典型用途。
> - **`debugger: on_failed` / `debugger: always`** —— 同一个 play 上可以设置不同的 debugger 触发策略。

**用 `-t tagnames` 或 `--tags tagnames`** 告诉 Ansible **只运行**带某些 tag 的 play 与 task；**用 `--skip-tags tagnames`** 告诉 Ansible **跳过**带某些 tag 的 play 与 task。

**Example 8-8. Running or skipping tags**（原样保留）：

```bash
$ ansible-playbook -tnxinx playbook.yml
$ ansible-playbook --tags=xinx,database playbook.yml
$ ansible-playbook --skip-tags=mezzanine playbook.yml
```

> [!warning] 原书这里有拼写错误
> 上面三条命令里的 **`nxinx` / `xinx`** 显然是 **`nginx`** 的笔误（字母顺序打乱）。应为：`-tnginx`、`--tags=nginx,database`。此处如实标注。

#### Limits（p156）

**Ansible 允许用 `--limit` 标志限制一个 playbook 所针对的主机集合。**

> [!tip] 典型用法
> **你可以用这种方式做金丝雀发布（canary release），但一定要配上审计轨迹（audit trail）。**
> **`--limit` 标志把 playbook 的运行范围缩小到一个表达式所定义的一组主机。最简单的例子里它可以只是一个主机名：**
>
> ```bash
> $ ansible-playbook -vv --limit db playbook.yml
> ```

> [!note] 作者的经验
> **Limits 和 tags 在开发过程中非常有用；只是要意识到 tag 在大规模环境中更难维护。Limits 对测试和在你的基础设施的某些部分上推行发布真的很实用。**

#### Conclusion 小结（p157）

Ansible 有若干有助于调试的特性；**如果你用好它们，就能减少每次变更所需的测试时间**——这在后面几章把 playbook 规模化时非常有用。

> [!question] 第 8 章自测
> 1. 让 Ansible 报错"变好看"要配什么？这个 callback 有什么缺点？
> 2. SSH 连不上有哪 7 类可能原因？分别用什么命令验证？
> 3. `-vvv` 与 `-vvvv` 的差别是什么？`-vvv` 输出里能看到 Ansible 传给 ssh 的哪些关键 `-o` 参数？
> 4. `PasswordAuthentication no` 时如何分发公钥？推荐用哪个模块？`exclusive: true` 意味着什么？
> 5. host key 变更时**不应该**做什么？正确的两条命令是什么？
> 6. debugger 的 7 条命令与 5 个 `p` 变量分别是什么？`linear` 与 `free` strategy 下 debugger 行为有何不同？
> 7. Jinja2 里为什么不能用 `len()`？正确的写法是什么？
> 8. 四个"执行前检查"标志各自做什么？它们会不会执行 playbook？
> 9. check mode 为什么会对一个"正确的 playbook"报错？
> 10. `--tags` / `--skip-tags` / `--limit` 的典型场景各是什么？维护上要注意什么？

### 第 9 章 Roles: Scaling Up Your Playbooks（p159）

> [!abstract] 本章主线
> **在 Ansible 里，role 是把一个 playbook 拆成多个文件的主要机制**——它**简化了复杂 playbook 的编写，并让它们更易复用**。
>
> **把 role 想成"你指派给一台或多台主机的东西"**：例如把一个 `database` role 指派给将充当数据库服务器的那些主机。
>
> **一个 role 结构非常严谨、且其中不含任何站点特有（site-specific）的数据，因此它可以与他人共享，别人可以在自己的 playbook 里通过组合 role 来搭建自己的站点。**

> [!note] "伸缩"这个词在本章的准确含义
> 作者强调：**我指的不是你管理的主机数量，而是你试图自动化的工作的复杂度。**
> **Ansible 向下伸缩得好**（简单任务容易实现）；**向上伸缩得也好**（它提供了把复杂工作分解成更小碎片的机制）。

#### Basic Structure of a Role role 的基本结构（p159）

一个 Ansible role 有一个名字，例如 `database`。与 `database` role 关联的文件放在 **`roles/database`** 目录，其中包含下列文件与目录（本书给出的完整骨架，原样保留）：

```
defaults/
  main.yml
files/
  pg_hba.conf
handlers/
  main.yml
meta/
  main.yml
tasks/
  main.yml
templates/
  postgres.conf.j2
vars/
  main.yml
```

| 目录/文件 | 作用 |
|---|---|
| **`tasks/`** | 有 `main.yml`，**作为该 role 所执行动作的入口点** |
| **`files/`** | 存放要上传到主机的**文件与脚本** |
| **`templates/`** | 存放要上传到主机的 **Jinja2 模板文件** |
| **`handlers/`** | 有 `main.yml`，**存放响应变更通知的动作** |
| **`vars/`** | **一般不应被覆盖的变量** |
| **`defaults/`** | **可以被覆盖的默认变量** |
| **`meta/`** | **关于该 role 的信息** |

> [!note] 别过度创建
> **每个单独的文件都是可选的**：如果你的 role 没有任何 handler，就**不需要**有一个空的 `handlers/main.yml`，也**没有理由**把这种文件提交进仓库。

##### Where Does Ansible Look for My Roles?（p160）

| 位置 | 说明 |
|---|---|
| **`roles` 目录（与 playbook 并列）** | 项目内的 role |
| **`/etc/ansible/roles`** | 系统级 role |
| **ansible.cfg `[defaults] roles_path`** | 可自定义系统级位置 |
| **`ANSIBLE_ROLES_PATH` 环境变量** | 也可覆盖 |

**Example 9-1. ansible.cfg: Overriding default roles_path**（原样保留）：

```ini
[defaults]
roles_path = galaxy_roles:roles
```

> [!note] 这样设的好处
> **这种设置把"项目中定义的 role"与"被安装进项目的 role"分开了，而且没有系统级位置。**（即：自己写的放 `roles/`，从 Galaxy 下载的放 `galaxy_roles/`。）

#### Example: Deploying Mezzanine with Roles（p161）

把 Mezzanine playbook 用 role 重写。**可以只建一个 `mezzanine` role，但作者选择把 Postgres 数据库的部署拆成一个独立的 `database` role、把 NGINX 的部署也拆成独立 role**——理由有二：

1. **将来更容易把数据库部署到与 Mezzanine 应用不同的主机上**；
2. **也分离了与 Web 服务器相关的关注点。**

##### Using Roles in Your Playbooks 在 playbook 里用 role（p161）

**Example 9-2. mezzanine-single-host.yml**（原样保留）：

```yaml
---
- name: Deploy mezzanine on vagrant
  hosts: web
  vars_files:
    - secrets.yml
  roles:
    - role: database
      database_name: "{{ mezzanine_proj_name }}"
      database_user: "{{ mezzanine_proj_name }}"
    - role: mezzanine
      database_host: '127.0.0.1'
    - role: nginx
...
```

> [!note] 两条用法要点
> 1. **用 role 时通常在 playbook 里有一个 `roles` 段，它期待一个 role 列表。** 本例含三个 role：`database`、`nginx`、`mezzanine`。
> 2. **可以在调用 role 时传入变量**（本例给 `database` role 传了 `database_name` 与 `database_user`）**——如果这些变量已经在 role 里定义过（在 `vars/main.yml` 或 `defaults/main.yml`），那么传入的值会覆盖它们。**
> 3. **如果不传变量，就只需列出 role 的名字**（如本例的 `nginx`）。

**Example 9-3. mezzanine-across-hosts.yml**（原样保留——**这是"单主机 → 跨主机"改造的关键例子**）：

```yaml
---
- name: Deploy postgres on db
  hosts: db
  vars_files:
    - secrets.yml
  roles:
    - role: database
      database_name: "{{ mezzanine_proj_name }}"
      database_user: "{{ mezzanine_proj_name }}"
- name: Deploy mezzanine on web
  hosts: web
  vars_files:
    - secrets.yml
  roles:
    - role: mezzanine
      database_host: "{{ hostvars.db.ansible_enp0s8.ipv4.address }}"
    - role: nginx
...
```

> [!note] 这个 playbook 的形式要点
> - **它包含两个独立的 play**（"Deploy postgres on db" 与 "Deploy mezzanine on web"）；**原则上每个 play 作用于不同的主机组**，而本例每组只有一台机器：一台 db 服务器和一台 web 服务器。
> - **`database_host: "{{ hostvars.db.ansible_enp0s8.ipv4.address }}"`** —— web 侧通过 `hostvars` 拿到 db 主机的第 2 块网卡（`enp0s8`）的 IPv4 地址，**这正是第 5 章 `hostvars` 的现实用法**（也说明为什么必须先在 db 上 gather facts）。

##### Pre-Tasks and Post-Tasks（p162）

有时你想**在调用 role 之前或之后运行一些 task**。例如：**部署 Mezzanine 之前更新 apt 缓存；部署完成后向 Slack 频道发一条通知。**

Ansible 允许你在 playbook 里定义这个顺序：

1. **`pre_tasks` 段**：在 roles **之前**执行的一组 task
2. **role 列表**
3. **`post_tasks` 段**：在 roles **之后**执行的一组 task

**Example 9-4. Using pre-tasks and post-tasks**（原样保留）：

```yaml
- name: Deploy mezzanine on web
  hosts: web
  vars_files:
    - secrets.yml
  pre_tasks:
    - name: Update the apt cache
      apt:
        update_cache: yes
  roles:
    - role: mezzanine
      database_host: "{{ hostvars.db.ansible_enp0s8.ipv4.address }}"
    - role: nginx
  post_tasks:
    - name: Notify Slack that the servers have been updated
      delegate_to: localhost
      slack:
        domain: acme.slack.com
        token: "{{ slack_token }}"
        msg: "web server {{ inventory_hostname }} configured."
...
```

> [!note] 顺带复习
> post_tasks 里的 `delegate_to: localhost` 与第 3 章 `uri` 测试 task 的用法一致——**让"通知"这类动作在控制机上执行，而不是在每台被管主机上执行。**

##### A database Role for Deploying the Database 一个 database role（p163）

这个 role 的职责：**安装 Postgres 并创建所需的数据库与数据库用户。** 包含的文件：

| 文件 | 说明 |
|---|---|
| `roles/database/defaults/main.yml` | |
| `roles/database/files/pg_hba.conf` | |
| `roles/database/handlers/main.yml` | |
| `roles/database/meta/main.yml` | |
| `roles/database/tasks/main.yml` | |
| `roles/database/templates/postgresql.conf.j2` | |
| `roles/database/vars/main.yml` | |

**两个定制过的 Postgres 配置文件**：

| 文件 | 改了什么 / 为什么 |
|---|---|
| **`postgresql.conf.j2`** | **修改默认的 `listen_addresses` 配置选项，好让 Postgres 接受来自任何网络接口的连接。** Postgres 默认**只接受来自 localhost 的连接**——**如果我们想让数据库跑在与 Web 应用不同的主机上，默认就不行了** |
| **`pg_hba.conf`** | **把 Postgres 配成用"用户名 + 密码"对网络连接做认证** |

> [!note] 原书说明
> **这两个文件因为比较大，书中没有展示。你可以在 GitHub 上配套代码示例的 `ch07` 目录里找到它们。**

**Example 9-5. roles/database/tasks/main.yml**（原样保留）：

```yaml
---
- name: Install apt packages
  become: true
  apt:
    update_cache: true
    cache_valid_time: 3600
    pkg: "{{ postgres_packages }}"
- name: Copy configuration file
  become: true
  template:
    src: postgresql.conf.j2
    dest: /etc/postgresql/12/main/postgresql.conf
    owner: postgres
    group: postgres
    mode: '0644'
  notify: Restart postgres
- name: Copy client authentication configuration file
  become: true
  copy:
    src: pg_hba.conf
    dest: /etc/postgresql/12/main/pg_hba.conf
    owner: postgres
    group: postgres
    mode: '0640'
  notify: Restart postgres
- name: Create project locale
  become: true
  locale_gen:
    name: "{{ locale }}"
- name: Create a DB user
  become: true
  become_user: postgres
  postgresql_user:
    name: "{{ database_user }}"
    password: "{{ db_pass }}"
- name: Create the database
  become: true
  become_user: postgres
  postgresql_db:
    name: "{{ database_name }}"
    owner: "{{ database_user }}"
    encoding: UTF8
    lc_ctype: "{{ locale }}"
    lc_collate: "{{ locale }}"
    template: template0
...
```

**Example 9-6. roles/database/handlers/main.yml**（原样保留）：

```yaml
---
- name: Restart postgres
  become: true
  service:
    name: postgresql
    state: restarted
...
```

- **`vars` 里我们只指定一件事：数据库端口**——它被 `postgresql.conf.j2` 模板使用。

**Example 9-7. roles/database/defaults/main.yml**（原样保留）：

```yaml
---
postgres_packages:
  - acl  # for become_user: postgres
  - libpq-dev
  - postgresql
  - python3-psycopg2
...
```

> [!note] 包清单的构成（原书说明）
> **要安装的包列表显然包括数据库本身，以及 C 与 Python 的客户端库，但还有一个 `acl`。**

> [!tip] 为什么要装 `acl`（原书边栏，p187）
> **当"连接用户"与 `become_user` 都是非特权用户时，就需要 `acl` 这个包。**
> **模块文件是由连接用户写入的，但该文件需要能被 `become_user` 读取。Ansible 会用 `setfacl` 命令把这个文件只共享给 `become_user`。**

**role 里引用了几个"在 role 内任何地方都没有定义"的变量**：

| 变量 | 从哪来 |
|---|---|
| `database_name` | 在 Example 9-2 / 9-3 里**调用 database role 时传入** |
| `database_user` | 同上 |
| `db_pass` | **假定定义在 `secrets.yml` 里**（该文件在 `vars_files` 段被引入） |
| `locale` | **很可能每台主机都一样、且会被多个 role 或 playbook 使用**，所以**定义在配套代码示例的 `group_vars/all` 文件里** |

##### Why Are There Two Ways to Define Variables in Roles?（p166）

> [!note] 历史与结论（必背）
> - **Ansible 最初引入 role 时，只有一个地方能定义 role 变量：`vars/main.yml`。**
>   **在这个位置定义的变量优先级高于 play 的 `vars` 段里定义的变量**——这意味着**除非你显式把它作为参数传给该 role，否则你无法覆盖它。**
> - **Ansible 后来引入了"默认 role 变量"的概念，放在 `defaults/main.yml`。** 这类变量**在 role 里定义，但优先级很低**，所以**如果 playbook 里定义了同名变量，它就会被覆盖。**
>
> **决策规则（一句话）：** **如果你觉得你可能会想改某个变量的值 → 用 default 变量；如果你不希望它被改 → 用普通变量。**

> [!info] 与第 5 章优先级表的对应
> 第 5 章表里：**role defaults 排第 2（最低）**，**role vars 排第 15（很高）**——这张表正好解释了上面这段历史。

##### A mezzanine Role for Deploying Mezzanine（p166）

职责：**安装 Mezzanine**。原文此处还写了一句 "**This includes installing NGINX as the reverse proxy and Supervisor as the process monitor.**"（**注意：这与本章开头"把 NGINX 拆成独立 role"的决定相矛盾**——mezzanine role 的文件清单里也没有 NGINX 模板。属原文残留的旧措辞。）

包含的文件（原样保留，注意其中 `gunicorn.conf.pyj2` 少了一个点）：

```
• roles/mezzanine/files/setadmin.py
• roles/mezzanine/files/setsite.py
• roles/mezzanine/handlers/main.yml
• roles/mezzanine/tasks/django.yml
• roles/mezzanine/tasks/main.yml
• roles/mezzanine/templates/gunicorn.conf.pyj2
• roles/mezzanine/templates/local_settings.py.filters.j2
• roles/mezzanine/templates/local_settings.py.j2
• roles/mezzanine/templates/supervisor.conf.j2
• roles/mezzanine/vars/main.yml
```

> [!warning] 文件名疑误
> 上面的 **`gunicorn.conf.pyj2`** 应为 **`gunicorn.conf.py.j2`**（少了 `.py` 与 `.j2` 之间的那个点）。此处如实标注。

**Example 9-8. roles/mezzanine/vars/main.yml**（原样保留）：

```yaml
---
# vars file for mezzanine
mezzanine_user: "{{ ansible_user }}"
mezzanine_venv_home: "{{ ansible_env.HOME }}/.virtualenvs"
mezzanine_venv_path: "{{ mezzanine_venv_home }}/{{ mezzanine_proj_name }}"
mezzanine_repo_url: git@github.com:ansiblebook/mezzanine_example.git
mezzanine_settings_path: "{{ mezzanine_proj_path }}/{{ mezzanine_proj_name }}"
mezzanine_reqs_path: '~/requirements.txt'
mezzanine_python: "{{ mezzanine_venv_path }}/bin/python"
mezzanine_manage: "{{ mezzanine_python }} {{ mezzanine_proj_path }}/manage.py"
mezzanine_gunicorn_procname: gunicorn_mezzanine
...
```

> [!warning] 核心考点：为什么变量名都要加 `mezzanine_` 前缀
> **因为 Ansible 在 role 之间没有任何命名空间（namespace）的概念。**
> 这意味着：**在一个 role 里定义的变量，或在 playbook 其他地方定义的变量，到处都可访问。**
> **如果你不小心在两个不同的 role 里用了同一个变量名，会导致一些意外的行为。**
> → **给 role 变量加前缀是良好实践。**

**因为 task 列表相当长，作者把它拆分到多个文件。** Example 9-9 是 mezzanine role 的顶层 task 文件：**它安装 apt 包，然后用 `include_tasks` 语句调用同目录下的另外两个 task 文件**（Example 9-10 与 9-11）。

**Example 9-9. roles/mezzanine/tasks/main.yml**（原样保留）：

```yaml
---
- name: Install apt packages
  become: true
  apt:
    update_cache: true
    cache_valid_time: 3600
    pkg:
      - git
      - libjpeg-dev
      - memcached
      - python3-dev
      - python3-pip
      - python3-venv
      - supervisor
- include_tasks: setup.yml
- include_tasks: django.yml
...
```

**Example 9-10. roles/mezzanine/tasks/setup.yml**（原样保留）：

```yaml
---
- name: Create a logs directory
  file:
    path: "{{ ansible_env.HOME }}/logs"
    state: directory
    mode: '0755'
- name: Check out the repository on the host
  git:
    repo: "{{ mezzanine_repo_url }}"
    dest: "{{ mezzanine_proj_path }}"
    version: master
    accept_hostkey: true
    update: false
  tags:
    - repo
- name: Create python3 virtualenv
  pip:
    name:
      - pip
      - wheel
      - setuptools
    state: latest
    virtualenv: "{{ mezzanine_venv_path }}"
    virtualenv_command: /usr/bin/python3 -m venv
  tags:
    - skip_ansible_lint
- name: Copy requirements.txt to home directory
  copy:
    src: requirements.txt
    dest: "{{ mezzanine_reqs_path }}"
    mode: '0644'
- name: Install packages listed in requirements.txt
  pip:
    virtualenv: "{{ mezzanine_venv_path }}"
    requirements: "{{ mezzanine_reqs_path }}"
```

**Example 9-11. roles/mezzanine/tasks/django.yml**（原样保留）：

```yaml
---
- name: Generate the settings file
  template:
    src: templates/local_settings.py.j2
    dest: "{{ mezzanine_settings_path }}/local_settings.py"
    mode: '0750'
- name: Apply migrations to database, collect static content
  django_manage:
    command: "{{ item }}"
    app_path: "{{ mezzanine_proj_path }}"
    virtualenv: "{{ mezzanine_venv_path }}"
  with_items:
    - migrate
    - collectstatic
- name: Set the site id
  script: setsite.py
  environment:
    PATH: "{{ mezzanine_venv_path }}/bin"
    PROJECT_DIR: "{{ mezzanine_proj_path }}"
    PROJECT_APP: "{{ mezzanine_proj_app }}"
    DJANGO_SETTINGS_MODULE: "{{ mezzanine_proj_app }}.settings"
    WEBSITE_DOMAIN: "{{ live_hostname }}"
- name: Set the admin password
  script: setadmin.py
  environment:
    PATH: "{{ mezzanine_venv_path }}/bin"
    PROJECT_DIR: "{{ mezzanine_proj_path }}"
    PROJECT_APP: "{{ mezzanine_proj_app }}"
    ADMIN_PASSWORD: "{{ admin_pass }}"
- name: Set the gunicorn config file
  template:
    src: templates/gunicorn.conf.py.j2
    dest: "{{ mezzanine_proj_path }}/gunicorn.conf.py"
    mode: '0750'
- name: Set the supervisor config file
  become: true
  template:
    src: templates/supervisor.conf.j2
    dest: /etc/supervisor/conf.d/mezzanine.conf
    mode: '0640'
  notify: Restart supervisor
- name: Install poll twitter cron job
  cron:
    name: "poll twitter"
    minute: "*/5"
    user: "{{ mezzanine_user }}"
    job: "{{ mezzanine_manage }} poll_twitter"
...
```

> [!warning] 必背：role 里用 `copy` / `script` / `template` 时的大坑
> **在 role 中定义的 task 与在普通 playbook 中定义的 task 是不一样的。**
> **在 role 里调用 `copy` 或 `script` 时，Ansible 会按以下顺序查找要拷贝/运行的文件，并使用第一个找到的。这些路径是相对于"你启动顶层 playbook 的那个目录"的：**
>
> ```
> 1. ./roles/role_name/files/
> 2. ./roles/role_name/
> 3. ./roles/role_name/tasks/files/
> 4. ./roles/role_name/tasks/
> 5. ./files/
> 6. ./
> ```
>
> **类似地，在 role 里调用 `template` 时，Ansible 会先查 `role_name/templates` 目录，再查 `playbooks/templates` 目录**（以及另一些不那么显眼的目录）。
> **这样一来：role 在自己的 `files/` 与 `templates/` 目录里定义默认文件，但你不能简单地用你项目里的 `files/` 与 `templates/` 子目录下的文件去覆盖它们。**
>
> **变通办法（Ramon de la Fuente 提出的变量路径技巧）**——原本在 playbook 里是：
>
> ```yaml
>  - name: Copy requirements.txt to home directory
>    copy:
>      src: files/requirements.txt
>      dest: "{{ mezzanine_reqs_path }}"
>      mode: '0644'
> ```
>
> 从 role 里调用时改成（**注意 `src` 参数的变化**）：
>
> ```yaml
>  - name: Copy requirements.txt to home directory
>    copy:
>      src: "{{ files_src_path | default() }}requirements.txt"
>      dest: "{{ mezzanine_reqs_path }}"
>      mode: '0644'
> ```
>
> **`files_src_path` 是一个你可以覆盖的变量路径，它也可以为空（即默认行为）。**

**Example 9-12. roles/mezzanine/handlers/main.yml**（原样保留）：

```yaml
---
- name: Restart supervisor
  become: true
  supervisorctl:
    name: gunicorn_mezzanine
    state: restarted
...
```

> [!note] 原书说明
> **模板文件这里不展示了，因为它们与上一章的基本相同，只是部分变量名改了。**（可以注意 `local_settings.py.filters.j2` 这个文件名——它预示了第 10 章 filters 的内容。）

#### Creating Role Files and Directories with ansible-galaxy（p171）

**`ansible-galaxy`** 是另一个还没讲到的命令行工具。**它的主要用途是下载社区共享的 role**；**它也可以用来生成脚手架（scaffolding）——一个 role 所涉及的初始文件与目录集合**：

```bash
$ ansible-galaxy role init --init-path playbooks/roles web
```

- **`--init-path` 标志告诉 ansible-galaxy 你的 roles 目录的位置。如果不指定，role 文件会创建在你当前所在的目录。**

生成的目录树（原样保留）：

```
playbooks
|___ roles
     |___ web
          |—— README.md
          |—— defaults
          |  |___ main.yml
          |—— files
          |—— handlers
          |  |___ main.yml
          |—— meta
          |  |___ main.yml
          |—— tasks
          |  |___ main.yml
          |—— templates
          |—— tests
          |  |___ inventory
          |  |___ test.yml
          |___ vars
               |___ main.yml
```

#### Dependent Roles 依赖 role（p172）

**场景**：假设我们有两个 role，`web` 和 `database`，**两者都要求主机上装一个 NTP 服务器**。

| 方案 | 问题 |
|---|---|
| 在 web 与 database 两个 role 里都写安装 NTP 服务器 | **导致重复（duplication）** |
| 建一个独立的 `ntp` role，然后记住"每次应用 web 或 database 时也要应用 ntp" | **避免了重复，但容易出错（error-prone），因为我们可能会忘记指定 ntp role** |
| **我们真正想要的**：**一个"只要应用了 web 或 database 就总是被应用"的 ntp role** | —— |

**Ansible 用一个叫 dependent roles 的特性来处理这个场景：定义一个 role 时，你可以指定它依赖于一个或多个其他 role；Ansible 会确保被声明为依赖的 role 先被执行。**

**Example 9-13. roles/web/meta/main.yml**（原样保留）：

```yaml
dependencies:
    - { role: ntp, ntp_server=ntp.ubuntu.com }
```

> [!warning] 原文的依赖参数写法可疑
> 上面用的是 **`ntp_server=ntp.ubuntu.com`**（等号）。Ansible 依赖声明里传参的**标准写法是 `ntp_server: ntp.ubuntu.com`**（或 `{ role: ntp, vars: {ntp_server: "..."} }`）。**照抄 `=` 形式可能不生效**，建议用冒号写法。此处如实标注。

**也可以指定多个依赖 role。** 例如**有一个 `django` role 用于搭建 Django web 服务器，我们想把 nginx 和 memcached 指定为依赖 role**：

**Example 9-14. roles/django/meta/main.yml**（原样保留）：

```yaml
dependencies:
    - { role: web }
    - { role: memcached }
```

> [!warning] 原文矛盾（正文与示例不一致）
> 正文说"we want to specify **nginx** and memcached as dependent roles"，而 Example 9-14 里列的却是 **`web`** 与 **`memcached`**（没有 nginx）。此处如实标注。

- **关于 Ansible 如何求值 role 依赖的细节，请查阅官方 Ansible 文档中 role dependencies 的部分。**

#### Ansible Galaxy（p173）

**如果你需要把一个开源软件系统部署到你的主机上，很可能已经有人写了 Ansible role 来做这件事。** 虽然 Ansible 让写部署脚本变简单了，**但有些系统就是很难部署**。

- **不管你是想复用别人已经写好的 role，还是只是想看看别人是怎么解决你正在处理的问题，Ansible Galaxy 都能帮到你。**
- **Ansible Galaxy 是一个由 Ansible 社区贡献的 role 的开源仓库。这些 role 本身存放在 GitHub 上。**
- **`https://galaxy.ansible.com` 是 Ansible 内容的中心网站；`ansible-galaxy` 是命令行接口（CLI）工具。**

##### Web Interface（p173）

你可以在 Ansible Galaxy 网站上浏览可用 role：**Galaxy 支持自由文本搜索、过滤，以及按类别或贡献者浏览。**

##### Command-Line Interface（p173）

###### Installing a role

```bash
$ ansible-galaxy install oefenweb.ntp
```

- 上例安装的是 **GitHub 用户 `oefenweb`（Mischa ter Smitten，Galaxy 上最活跃的作者之一）** 写的一个 `ntp` role。
- **`ansible-galaxy` 默认会把 role 安装到 `roles_path` 里的第一个目录**（见 p160 的 "Where Does Ansible Look for My Roles?"），**但可以用 `-p` 标志覆盖这个路径**（目录会在需要时被创建）。

```
Starting galaxy role install process
- downloading role 'ntp', owned by oefenweb
- downloading role from https://github.com/Oefenweb/ansible-ntp/archive/v1.1.33.tar.gz
- extracting oefenweb.ntp to ./galaxy_roles/oefenweb.ntp
- oefenweb.ntp (v1.1.33) was installed successfully
```

> [!note] 安装元数据
> **Ansible 会把一些关于这次安装的元数据写到 `./galaxy_roles/oefenweb.ntp/meta/.galaxy_install_info` 文件里。** 在 Bas 的机器上该文件内容：
>
> ```
> install_date: Tue Jul 20 12:13:44 2021
> version: v1.1.33
> ```
>
> **有些 role 没有具体的版本号，就会被列成它在 Git 里的默认分支，如 `main`。**

###### Listing installed roles

```bash
$ ansible-galaxy list
```

```
# /Users/bas/ansiblebook/ch07/playbooks/galaxy_roles
- oefenweb.ntp, v1.1.33
# /Users/bas/ansiblebook/ch07/playbooks/roles
- database, (unknown version)
- web, (unknown version)
```

> [!note] 输出依据
> **该输出基于 `meta/main.yml` 里的 `galaxy_info` 键。**

###### Uninstalling a role

```bash
$ ansible-galaxy remove oefenweb.ntp
```

##### Role Requirements in Practice（p174）

> [!note] 常见做法
> **通常做法是在 roles 目录下放一个叫 `requirements.yml` 的文件**（位于 `<project-top-level-directory>/roles/requirements.yml`）。
> **如果在使用 AWX/Ansible Tower 时发现了这个文件，`ansible-galaxy` 就会自动安装其中列出的 role。**
> **这个文件允许你引用 Galaxy role，或其他仓库里的 role（它们可以与你自己的项目一起被检出）。**
> **加入这种 Ansible Galaxy 支持后，就不需要为了达成这个效果而创建 Git submodule 了。**

```yaml
---
- src: oefenweb.ntp
- src: https://github.com/geerlingguy/ansible-role-docker.git
  scm: git
  version: '4.0.0'
  name: geerlingguy.docker
- src: https://tools.example.intra/bitbucket/scm/ansible/install-nginx.git
  scm: git
  version: master
  name: web
...
```

| 条目 | 来源 | 说明 |
|---|---|---|
| 第 1 个 | **Galaxy**（`src: oefenweb.ntp`） | **以这种方式指定 `src` 时，下载会被 Galaxy 计数** |
| 第 2 个 | **GitHub 直接下载** | **Jeff Geerling** 写的 docker role（他以《Ansible for DevOps, 2nd ed. [LeanPub]》和 Galaxy 上众多 role 闻名）；`version: '4.0.0'` |
| 第 3 个 | **本地自建 Git 仓库**（Bitbucket） | `version: master`，并**重命名为 `web`** |

> [!note] 关键技巧
> **`requirements.yml` 里的 `name` 参数可以用来在下载后重命名 role。**

##### Contributing Your Own Role（p175）

参见 Ansible Galaxy 网站上的 "Contributing Content" 了解如何向社区贡献 role。**因为 role 托管在 GitHub 上，你需要有一个 GitHub 账号才能贡献。**

#### Conclusion 小结（p175）

到这一步，你应该已经理解了：**如何使用 role、如何编写自己的 role、以及如何下载别人写的 role。**
**Role 是组织 playbook 的好方式——我们一直在使用它们，并强烈推荐。**
**如果你发现你在用的某个资源在 Galaxy 上没有 role，那就考虑上传一个！**

> [!question] 第 9 章自测
> 1. role 的 7 个目录各装什么？哪些文件是可选的？
> 2. Ansible 在哪四处找 role？`roles_path = galaxy_roles:roles` 的好处是什么？
> 3. 调用 role 时传变量会发生什么？不传变量时怎么写？
> 4. `pre_tasks` / `roles` / `post_tasks` 的执行顺序是什么？post_tasks 里 `delegate_to: localhost` 的用意？
> 5. 为什么 database role 要改 `listen_addresses` 和 `pg_hba.conf`？
> 6. 为什么 role 里要装 `acl` 这个包（与 become_user 的关系）？
> 7. `vars/main.yml` 与 `defaults/main.yml` 的历史由来与取舍规则是什么？
> 8. 为什么 role 变量要加前缀？Ansible 的命名空间情况如何？
> 9. role 里 `copy`/`script`/`template` 的**文件搜索顺序**是什么？"用项目目录覆盖 role 默认文件"为什么做不到？变通办法是什么？
> 10. 依赖 role 解决什么问题？写在哪个文件里？

### 第 10 章 Complex Playbooks 复杂 Playbook（p177）

> [!tip] 本章定位
> 第 7 章那个 Mezzanine playbook 只用了 Ansible 的**常用特性**。本章是"杂项兜底章"（作者自称 *a bit of a grab bag*），覆盖：
> **不乖的命令**（`changed_when` / `failed_when`）→ **Jinja2 过滤器** → **lookup 插件** → **复杂循环**（`until` / `loop_control` / `with_*`）→ **include vs import** → **block 错误处理** → **ansible-vault 加密**。
> 作者自己的建议：**这些特性"用到时再回来翻"**，下一章（第 11 章）对初学者更友好。

#### Dealing with Badly Behaved Commands 对付"不乖"的命令（p177）

**问题起点**：第 7 章我们刻意避开 `django manage.py createdb`，因为它**不幂等**（第二次跑会报 `Database already created`）。Example 10-1：

```yaml
- name: Initialize the database
  django_manage:
    command: createdb --noinput --nodata
    app_path: "{{ proj_path }}"
    virtualenv: "{{ venv_path }}"
```

当时的绕法是：**换成几条幂等的 `manage.py` 子命令**（`migrate` / `collectstatic`）来等价实现。但如果**没有等价的幂等模块**怎么办？答案是 `changed_when` 与 `failed_when`——**手工接管 Ansible 对"changed / failed"的判定**。

##### 第一步：把失败任务的输出抓出来看（p177）

做法（第 5 章已出现过）：`register` 存输出 + `failed_when: false` 让 play 不停 + `debug` 打印 + `fail` 收尾。Example 10-2：

```yaml
- name: Initialize the database
  django_manage:
    command: createdb --noinput --nodata
    app_path: "{{ proj_path }}"
    virtualenv: "{{ venv_path }}"
  failed_when: false
  register: result
- debug: var=result
- fail:
```

##### 第二步：看第二次运行的返回（p178）

Example 10-3（数据库已存在时）：

```
TASK [debug] *******************************************************************
ok: [web] ==> {
    "result": {
        "changed": false,
        "cmd": "./manage.py createdb --noinput --nodata",
        "failed": false,
        "failed_when_result": false,
        "msg": "\n:stderr: CommandError: Database already created, you probably want 
the migrate command\n",
        "path": "/home/vagrant/.virtualenvs/mezzanine_example/bin:/usr/local/sbin:/
usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/
games:/snap/bin",
        "syspath": [
            "/tmp/ansible_django_manage_payload_hb62e1ie/ansible_django_manage_pay
load.zip",
            "/usr/lib/python38.zip",
            "/usr/lib/python3.8",
            "/usr/lib/python3.8/lib-dynload",
            "/usr/local/lib/python3.8/dist-packages",
            "/usr/lib/python3/dist-packages"
        ]
    }
}
```

> [!note] 核心考点：返回值里的字段
> - `changed` / `failed` —— 模块自己的判定；
> - **`failed_when_result`** —— 你写的 `failed_when` 表达式的求值结果（这是排障时最该看的一行）；
> - **`syspath`** —— 可以看到 Ansible 把模块 payload 打成一个 zip（`/tmp/ansible_django_manage_payload_*/ansible_django_manage_payload.zip`）推到远程执行，这正是 Ansible "无 agent" 的实现细节。

想看**第一次**运行的输出，先删库（用 ad hoc 命令）：

```
$ ansible web -b --become-user postgres -m postgresql_db \
    -a  "name=mezzanine_example state=absent"
```

##### 第三步：看第一次运行的返回（p179）

Example 10-4（节选关键部分）：

```
TASK [debug] *******************************************************************
ok: [web] ==> {
    "result": {
        "app_path": "/home/vagrant/mezzanine/mezzanine_example",
        "changed": false,
        "cmd": "./manage.py createdb --noinput --nodata",
        "failed": false,
        "failed_when_result": false,
        "out": "Operations to perform:\n  Apply all migrations: admin, auth, blog, 
conf, contenttypes, core, django_comments, forms, galleries, generic, pages, 
redirects, sessions, sites, twitter\nRunning migrations:\n  Applying 
contenttypes.0001_initial... OK\n  Applying auth.0001_initial... OK\n  
...
sessions.0001_initial... OK\n  Applying sites.0002_alter_domain_unique... 
OK\n  Applying twitter.0001_initial... OK\n\nCreating default site record: web 
...\n\nInstalled 2 object(s) from 1 fixture(s)\n",
        "pythonpath": null,
        "settings": null,
        "virtualenv": "/home/vagrant/.virtualenvs/mezzanine_example"
    }
}
```

> [!warning] 关键陷阱 1：模块说 `changed: false`，但它其实改了数据库
> 因为 **`django_manage` 对自己不认识的子命令一律返回 `changed: false`**。这就是"不乖的命令"的典型表现：**模块无法判断状态是否变化**，于是永远报 `ok`，你就失去了"是否需要触发 **handler**"的依据。
> 这与 **幂等性** 直接冲突——Ansible 的 `changed` 不是"真的变了没"，而是"**模块认为**变了没"。

##### 第四步：用 changed_when 手工判定（p180）

天真的写法（Example 10-5）：

```yaml
- name: Initialize the database
  django_manage:
    command: createdb --noinput --nodata
    app_path: "{{ proj_path }}"
    virtualenv: "{{ venv_path }}"
  register: result
  changed_when: '"Creating tables" in result.out'
```

**会炸**。第二次运行时输出里**没有 `out` 字段**（只有 `msg`），于是：

```
TASK: [Initialize the database] ********************************************
fatal: [default] => error while evaluating conditional: "Creating tables" in
result.out
```

> [!warning] 关键陷阱 2：`result.out` 未定义时求值会 fatal
> 回看 Example 10-3：失败路径下返回的是 **`msg`**（stderr 里的 `CommandError`），**没有 `out`**。所以任何直接引用 `result.out` 的表达式在第二次运行时必炸。

两种修法：

| 写法 | 说明 |
|---|---|
| `changed_when: result.out is defined and "Creating tables" in result.out` | **显式判空**：先 `is defined`，再做 `in` 判断 |
| `changed_when: '"Creating tables" in result.out\|default("")'` | **用 Jinja2 `default` 过滤器**兜底成空串（作者推荐，更短） |

最终**幂等性**写法（Example 10-6）：

```yaml
- name: Initialize the database
  django_manage:
    command: createdb --noinput --nodata
    app_path: "{{ proj_path }}"
    virtualenv: "{{ venv_path }}"
  register: result
  changed_when: '"Creating tables" in result.out|default("")'
```

> [!note] 核心考点：`changed_when` / `failed_when` 的三条实战规则
> 1. **判定依据是模块返回值**（`out` / `msg` / `rc` / `stdout`），所以先 `register` + `debug` 看清楚字段再写表达式；
> 2. **永远给可能缺失的字段加 `|default(...)` 或 `is defined`**；
> 3. `changed_when: false` 可以把一个"永远报 changed"的模块（如 `command` / `shell`）**压成幂等外观**；`failed_when: false` 则让失败不停 play（配合 `fail` 手动收尾）。

#### Filters 过滤器（p181）

过滤器是 **Jinja2 模板引擎**的能力。因为 Ansible 的变量求值和模板渲染都走 Jinja2，所以 **`{{ }}` 里到处都能用**。语法上像 Unix 管道：变量 `|` 过滤器。Jinja2 自带一批，**Ansible 又追加了一批自己的**。

##### The default Filter default 过滤器（p181）

```yaml
host: "{{ database_host | default('localhost') }}"
```

- `database_host` 已定义 → 取它的值；未定义 → 取 `localhost`。
- **有的过滤器带参数，有的不带**（`default` 带，`basename` 不带）。

##### Filters for Registered Variables 针对注册变量的过滤器（p181）

场景：**跑一个任务并打印其输出，即便失败也要打印；但打印完之后要让该主机 fail**。Example 10-7：

```yaml
- name: Run myprog
  command: /opt/myprog
  register: result
  ignore_errors: true
- debug: var=result
- debug:
    msg: "Stop running the playbook if myprog failed"
  failed_when: result|failed
# more tasks here
```

Table 10-1. Task return value filters（任务返回值过滤器）：

| Name | Description |
|---|---|
| `failed` | 若该值由**失败**的任务注册而来则为 True |
| `changed` | 若该值由**发生了变更**的任务注册而来则为 True |
| `success` | 若该值由**成功**的任务注册而来则为 True |
| `skipped` | 若该值由**被跳过**的任务注册而来则为 True |

> [!tip] 记忆法
> `result|failed` ≡ `result.failed == true`；`result|success` ≡ `result is success`（后者是 Ansible 的 **test**，写 `until: xxx is success` 时用的就是 test 语法）。**过滤器是 `x|y`，测试是 `x is y`**，两者都能表达状态判断。

##### Filters That Apply to Filepaths 文件路径过滤器（p182）

Table 10-2. Filepath filters（**注意：针对的是控制机文件系统上的路径**）：

| Name | Description |
|---|---|
| `basename` | 文件路径的**基名** |
| `dirname` | 文件路径的**目录部分** |
| `expanduser` | 把 `~` 替换成家目录后的路径 |
| `realpath` | **规范化路径**（解析符号链接） |

原始写法（`index.html` 出现两次，违反 **DRY**）：

```yaml
vars:
  homepage: /usr/share/nginx/html/index.html
tasks:
  - name: Copy home page
    copy:
      src: files/index.html
      dest: "{{ homepage }}"
```

用 `basename` 消除重复：

```yaml
vars:
  homepage: /usr/share/nginx/html/index.html
tasks:
  - name: Copy home page
    copy:
      src: "files/{{ homepage | basename }}"
      dest: "{{ homepage }}"
```

##### Writing Your Own Filter 自己写过滤器（p183）

回到 Mezzanine：`local_settings.py` 由模板生成，其中一行长这样（Example 10-8）：

```python
ALLOWED_HOSTS = ["www.example.com", "example.com"]
```

变量 `domains` 是主机名列表。原本用模板 `for` 循环生成，但**用过滤器更优雅**。

Jinja2 内置的 `join` 差一点点：

```jinja2
ALLOWED_HOSTS = [{{ domains|join(", ") }}]
```

→ Example 10-9（**字符串没加引号，语法错误**）：

```python
ALLOWED_HOSTS = [www.example.com, example.com]
```

理想是 Example 10-10：

```jinja2
ALLOWED_HOSTS = [{{ domains|surround_by_quotes|join(", ") }}]
```

但**没有现成的 `surround_by_quotes` 过滤器**——自己写一个。Ansible 会在 **playbook 同级的 `filter_plugins/` 目录**找自定义过滤器。Example 10-11. `filter_plugins/surround_by_quotes.py`：

```python
''' https://stackoverflow.com/a/68610557/571517 '''
class FilterModule():
    ''' FilterModule class must have a method named filters '''
    @staticmethod
    def surround_by_quotes(a_list):
        ''' implements surround_by_quotes for each list element '''
        return ['"%s"' % an_element for an_element in a_list]
    def filters(self):
        ''' returns a dictionary that maps filter names to
        callables implementing the filter '''
        return {'surround_by_quotes': self.surround_by_quotes}
```

> [!note] 核心考点：自定义过滤器骨架（两件套）
> 1. **`surround_by_quotes` 函数**——真正实现过滤逻辑；
> 2. **`FilterModule` 类 + `filters()` 方法**——返回一个 `{过滤器名: 可调用对象}` 的字典。
> **这个 `FilterModule` 类是 Ansible 特有的"胶水"代码**，有了它 Jinja2 过滤器才能被 Ansible 加载。

自定义过滤器还能放在：

| 位置 | 说明 |
|---|---|
| `~/.ansible/plugins/filter` | 当前用户全局 |
| `/usr/share/ansible/plugins/filter` | 系统全局 |
| `ANSIBLE_FILTER_PLUGINS` 环境变量指定的目录 | 任意位置 |

#### Lookups 查找插件（p184）

**为什么需要 lookup**：理想情况下所有配置都是 Ansible 变量；现实里数据可能在**文本文件、.csv、[[Redis]] 这类 KV 存储**里。硬拷贝一份进变量文件会维护两份副本，违反 **DRY**。**lookup 就是"从外部数据源读配置"的通道**。

列出本机所有 lookup：

```
$ ansible-doc -t lookup -l
```

查看某个 lookup 怎么用：

```
$ ansible-doc -t lookup <plugin name>
```

> [!warning] 考点：**所有 lookup 插件都在控制机上执行**，不是远程主机。
> 这一点决定了 lookup 能读到本地文件、能调本地命令、能连本地 Redis——但**读不到远程主机的文件**。

##### Table 10-3. ansible.builtin lookups（p185）

| Name | Description |
|---|---|
| `config` | 查当前 Ansible 配置值 |
| `csvfile` | .csv 文件中的条目 |
| `dict` | 从字典返回 key/value 对 |
| `dnstxt` | DNS TXT 记录 |
| `env` | 环境变量 |
| `file` | 文件内容 |
| `fileglob` | 匹配某模式的文件列表 |
| `first_found` | 返回列表中第一个存在的文件 |
| `indexed_items` | 把列表改写为 "indexed items" |
| `ini` | 从 INI 文件读数据 |
| `inventory_hostnames` | 匹配主机模式的 inventory 主机列表 |
| `items` | 条目列表 |
| `lines` | 从命令输出读行 |
| `list` | 原样返回传入的内容 |
| `nested` | 用其他列表的元素组合成嵌套列表 |
| `password` | 取/生成一个随机密码，并存到文件 |
| `pipe` | **本地执行命令的输出** |
| `random_choice` | 从列表随机返回一个元素 |
| `redis` | Redis key 查询 |
| `sequence` | 按数字序列生成列表 |
| `subelements` | 遍历字典列表中的嵌套 key |
| `template` | **求值后的 Jinja2 模板** |
| `together` | 把多个列表合并成同步列表 |
| `unvault` | 读取已加密（vault）文件的内容 |
| `url` | 返回 URL 的内容 |
| `varnames` | 查找匹配的变量名 |
| `vars` | 查变量的模板化取值 |

**调用形式**：`lookup()` 函数，第一个参数是 lookup 名字，第二个是参数串：

```jinja2
lookup('file', '/path/to/file.txt')
```

可以在 playbook 的 `{{ }}` 里用，也可以在模板里用。

##### file 查找文件内容（p186）

Example 10-12：把控制机上的 SSH 公钥推给远程主机：

```yaml
- name: Add my public key for SSH
  authorized_key:
    user: vagrant
    key: "{{ lookup('file', item) }}"
  with_first_found:
    - ~/.ssh/id_ed25519.pub
    - ~/.ssh/id_rsa.pub
    - ~/.ssh/id_ecdsa.pub
```

也可以在**模板里**调用 lookup：Example 10-13. `authorized_keys.j2`

```jinja2
from="10.0.2.2" {{ lookup('file', '~/.ssh/id_ed25519.pub') }}
```

Example 10-14. 用 template 模块渲染它：

```yaml
- name: Copy authorized_keys template
  template:
    src: authorized_keys.j2
    dest: /home/vagrant/.ssh/authorized_keys
    owner: vagrant
    group: vagrant
    mode: '0600'
```

> [!tip] 组合技
> `with_first_found` + `lookup('file', item)` 是**"按优先级找第一个存在的密钥文件"**的经典写法：三种密钥类型（`ed25519` / `rsa` / `ecdsa`）哪种存在就用哪种，playbook 不用改。

##### pipe 执行本地命令（p187）

`pipe` 在**控制机**上跑外部程序，取其 stdout。例：装 **Vagrant** 默认的不安全公钥（每个 Vagrant 安装的 `insecure_private_key` 都一样，公钥可以从它推导出来；命令很长，所以**先定义成变量以避免行长度告警**——这是 **YAML** lint 的常见要求）：

```yaml
- name: Add default public key for vagrant user
  authorized_key:
    user: vagrant
    key: "{{ lookup('pipe', pubkey_cmd ) }}"
  vars:
    pubkey_cmd: 'ssh-keygen -y -f ~/.vagrant.d/insecure_private_key'
```

##### env 读环境变量（p187）

```yaml
- name: Get the current shell
  debug: msg="{{ lookup('env', 'SHELL') }}"
```

输出：

```
TASK: [Get the current shell] *************************************************
ok: [web] ==> {
    "msg": "/bin/bash"
}
```

##### password 生成随机密码（p188）

`password` lookup 求值为一个**随机密码**，同时把它写入参数指定的文件：

```yaml
- name: Create deploy user, save random password in pw.txt
  become: true
  user:
    name: deploy
    password: "{{ lookup('password', 'pw.txt encrypt=sha512_crypt') }}"
```

> [!note] 考点
> - `encrypt=sha512_crypt` 指定哈希算法（结果直接能塞进 `user` 模块的 `password`）；
> - **幂等性**：文件已存在时 lookup 会**复用**已有密码，不会每次都换——这是它和"随机"看似矛盾却实用的地方。

##### template 渲染模板再取结果（p188）

Example 10-15. `message.j2`：

```jinja2
This host runs {{ ansible_facts.distribution }}
```

任务：

```yaml
- name: Output message from template
  debug:
    msg: "{{ lookup('template', 'message.j2') }}"
```

输出：

```
TASK: [Output message from template] ******************************************
ok: [web] ==> {
    "msg": "This host runs Ubuntu\n"
}
```

> [!note] `template` lookup 与 `template` 模块的区别
> `template` **模块**：渲染并**传到远程主机**；`template` **lookup**：渲染后**把结果留在控制机当字符串用**（例如塞进 `debug` 或某个模块参数）。

##### csvfile 读 CSV（p188）

Example 10-16. `users.csv`：

```csv
username,email
lorin,lorin@ansiblebook.com
john,john@example.com
sue,sue@example.org
```

取 Sue 的邮箱：

```jinja2
lookup('csvfile', 'sue file=users.csv delimiter=, col=1')
```

> [!note] 核心考点：lookup 的参数约定
> **第一个参数无名**（这里是 `sue`），**其余参数必须带名字**。本例四个参数：`sue` / `file=users.csv` / `delimiter=,` / `col=1`。
> 语义：**在 `users.csv` 里找第 0 列（首列，0-indexed）恰好等于 `sue` 的那一行，返回第 1 列** → `sue@example.org`。
> 用户名在变量里时用字符串拼接：
> ```jinja2
> lookup('csvfile', username + ' file=users.csv delimiter=, col=1')
> ```

##### dig / dnstxt 查 DNS（p190）

**DNS** 把主机名解析成 IP。常见记录：`A`（主机名→IP）、`CNAME`（别名）。**TXT 记录**是挂在主机的任意字符串，任何人都能用 DNS 客户端取回——作者给 `ansiblebook.com` 挂了一条含本书 ISBN 的 TXT 记录。

> [!warning] 前置依赖：`dig` 模块要求在控制机安装 **`dnspython`** Python 包。

Example 10-17. 命令行查 TXT：

```
$ dig +short ansiblebook.com TXT
"isbn=978-1098109158"
```

playbook 里（注意 lookup 名是 **`dnstxt`**，不是 `dig`）：

```yaml
- name: Look up TXT record
  debug:
    msg: "{{ lookup('dnstxt', 'ansiblebook.com', 'qtype=TXT') }}"
```

输出：

```
TASK: [Look up TXT record] ****************************************************
ok: [myserver] ==> {
    "msg": "isbn=978-1098109158"
}
```

更多：`$ ansible-doc -t lookup dig`

> [!warning] 原文小出入：小节标题叫 `dig`，但示例代码用的 lookup 名是 **`dnstxt`**（Table 10-3 里也只有 `dnstxt` 没有 `dig`）。复习时记住 **lookup 名 = `dnstxt`**，命令行工具才是 `dig`。

##### redis 读 Redis（p190）

[[Redis]] 是流行的 KV 存储（也常做缓存、Sidekiq 之类的任务队列后端）。`redis` lookup 取**一组 key** 的值；**key 列表必须以字符串形式给出**，模块内部相当于执行 Redis `GET`。它支持"变长 key 列表"，所以配置方式与其他 lookup 不同。

> [!warning] 前置依赖：控制机需安装 **`redis`** Python 包。

```
$ redis-cli SET weather sunny
$ redis-cli SET temp 25
```

```yaml
- name: Look up values in Redis
  debug:
    msg: "{{ lookup('redis', 'weather','temp') }}"
```

输出：

```
TASK: [Look up values in Redis] ************************************************
ok: [localhost] ==> {
    "msg": "sunny,25"
}
```

**三种配置方式**：

| 方式 | 写法 |
|---|---|
| 默认 | 未指定时默认 `redis://localhost:6379` |
| 环境变量 | `environment:` 里设 `ANSIBLE_REDIS_HOST` / `ANSIBLE_REDIS_PORT` |
| `ansible.cfg` | `[lookup_redis]` 段下写 `host:` / `port:` |

```yaml
- name: Look up values in Redis
  environment:
    ANSIBLE_REDIS_HOST: redis1.example.com
    ANSIBLE_REDIS_PORT: 6379
  debug:
    msg: "{{ lookup('redis', 'weather','temp' ) }}"
```

```ini
[lookup_redis]
host: redis2.example.com
port: 6666
```

（原文最后一句 "Redis can be configured as a cluster." 只是一句提示，未展开。）

##### Writing Your Own Lookup Plug-in 自己写 lookup 插件（p191）

超出本书范围；想学就去看 Ansible 自带的 lookup 源码。写好后放到以下任一目录：

| 位置 |
|---|
| playbook 同级的 **`lookup_plugins`** 目录 |
| `~/.ansible/plugins/lookup` |
| `/usr/share/ansible/plugins/lookup` |
| `ANSIBLE_LOOKUP_PLUGINS` 环境变量指定的目录 |

#### More Complicated Loops 更复杂的循环（p191）

到目前为止循环都用 `with_items`。但 Ansible 还支持别的迭代机制。

##### until / retries / delay 重试直到成功（p191）

```yaml
- name: Unarchive maven
  unarchive:
    src: "{{  maven_url }}"
    dest: "{{  maven_location }}"
    copy: false
    mode: '0755'
  register: maven_download
  until: maven_download is success
  retries: 5
  delay: 3
```

> [!note] 三个关键字
> - **`until`**：循环终止条件（此处用 test 语法 `is success`）；
> - **`retries`**：最多重试次数（默认 3，此处 5）；
> - **`delay`**：每次重试之间**等待的秒数**（此处 3）。
> 典型用途：**下载/解压远端资源**这类"偶发失败但重试能好"的任务。

##### loop 与 loop_control（p192）

**`loop` 等价于 `with_items`**，且**列表应当是同构的**（不要混着标量、数组、字典）。

```yaml
 - name: Iterate with loop
   debug:
     msg: "KPI: {{ item.kpi }} prio: {{ i + 1 }} goto: {{ item.dept }}"
   loop:
     - kpi: availability
       dept: operations
     - kpi: performance
       dept: development
     - kpi: security
       dept: security
   loop_control:
     index_var: i
     pause: 3
```

- **`index_var: i`** —— 把循环下标暴露成变量 `i`（上面 `{{ i + 1 }}` 打印优先级）；
- **`pause: 3`** —— **每轮之间暂停 3 秒**（避免把下游服务打爆）。

##### 直接把列表传给包管理模块（p192）

```yaml
- name: Install packages
  become: true
  package:
    name: "{{ list_of_packages }}"
    state: present
```

> [!tip] 现代写法
> **`apt` / `yum` / `package` 等包模块可以直接吃一个列表**，不再需要 `with_items`。老 playbook 里的 `with_items` 装包写法已属冗余。

##### With Lookup Plug-in 循环其实是 lookup（p192）

**`with_items` 底层就是 lookup 插件——`items` 只是 lookup 之一**。Table 10-4. Looping constructs：

| Name | Input | Looping strategy |
|---|---|---|
| `with_items` | List | 遍历列表元素 |
| `with_lines` | 要执行的命令 | 遍历命令输出的**每一行** |
| `with_fileglob` | Glob | 遍历匹配的文件名 |
| `with_first_found` | 路径列表 | **第一个存在**的文件 |
| `with_dict` | 字典 | 遍历字典元素 |
| `with_flattened` | 列表的列表 | 遍历**展平**后的列表 |
| `with_indexed_items` | 列表 | 单次迭代 |
| `with_nested` | 列表 | 嵌套循环 |
| `with_random_choice` | 列表 | 单次迭代（随机挑一个） |
| `with_sequence` | 整数序列 | 遍历序列 |
| `with_subelements` | 字典列表 | 嵌套循环 |
| `with_together` | 列表的列表 | 遍历 **zip 后**的列表 |
| `with_inventory_hostnames` | 主机模式 | 遍历匹配的主机 |

你甚至可以把**自己写的 lookup 插件**接进循环里。

##### with_lines（p193）

在**控制机**上执行任意命令，逐行迭代输出。假设 `files/turing.txt` 内容是密码学大佬的名字：

```
Ronald Linn Rivest
Adi Shamir
Leonard Max Adleman
Whitfield Diffie
Martin Hellman
```

Example 10-18（用 `say` 模块让电脑念出名字）：

```yaml
- name: Iterate over lines in a file
  say:
    msg: "{{ item }}"
  with_lines:
    - cat files/turing.txt
```

##### with_fileglob（p193）

遍历**控制机**上一批文件。Example 10-19：遍历 `/var/keys/*.pub` 和 playbook 同级 `keys/*.pub`，再用 `file` lookup 取出内容交给 `authorized_key`：

```yaml
- name: Add public keys to account
  become: true
  authorized_key:
    user: deploy
    key: "{{ lookup('file', item) }}"
  with_fileglob:
    - /var/keys/*.pub
    - keys/*.pub
```

> [!warning] `with_fileglob` 只匹配**控制机上已存在**的文件（glob 在控制机求值）；`files/` 里的文件要用 `../` 之类的相对路径或放到 playbook 同级目录。另注意它**不能**用来匹配远程主机上的文件。

##### with_dict（p194）

遍历**字典**而非列表。每一项 `item` 是一个含两个属性的字典：

| 属性 | 含义 |
|---|---|
| `key` | 字典中的一个 key |
| `value` | 该 key 对应的值 |

例：若主机有 `enp0s8` 网卡，就会有 fact `ansible_enp0s8`，其 `ipv4` 子字典形如：

```json
{
 "address": "192.168.33.10",
 "broadcast": "192.168.33.255",
 "netmask": "255.255.255.0",
 "network": "192.168.33.0"
}
```

```yaml
- name: Iterate over ansible_enp0s8
  debug:
    msg: "{{ item.key }}={{ item.value }}"
  with_dict: "{{ ansible_enp0s8.ipv4 }}"
```

输出：

```
TASK [Iterate over ansible_enp0s8] ********************************************
ok: [web] => (item={'key': 'address', 'value': '192.168.33.10'}) => {
    "msg": "address=192.168.33.10"
}
ok: [web] => (item={'key': 'broadcast', 'value': '192.168.33.255'}) => {
    "msg": "broadcast=192.168.33.255"
}
ok: [web] => (item={'key': 'netmask', 'value': '255.255.255.0'}) => {
    "msg": "netmask=255.255.255.0"
}
ok: [web] => (item={'key': 'network', 'value': '192.168.33.0'}) => {
    "msg": "network=192.168.33.0"
}
```

> 遍历字典常常能**显著减少代码量**（省掉手写 4 个 `debug` 或 4 个模板变量）。

##### Looping Constructs as Lookup Plug-ins 循环 = lookup + with（p195）

Ansible **把循环构造实现成 lookup 插件**：给 lookup 名字前面加 `with_` 就是它的循环形式。Example 10-20 用 `with_file` 改写 Example 10-12：

```yaml
- name: Add my public key for SSH
  authorized_key:
    user: vagrant
    key: "{{ item }}"
    key_options: 'from="10.0.2.2"'
    exclusive: true
  with_file: '~/.ssh/id_ed25519.pub'
```

> [!note] 为什么 Table 10-3 与 Table 10-4 要分开？
> **只有返回列表的 lookup 才适合当循环构造**（Table 10-4）；返回字符串的（如 `file`、`pipe`、`env`、`password`）就只能用 `lookup()` 调用（Table 10-3）。

#### Loop Controls 循环控制（p195）

Ansible 提供的循环控制比多数编程语言还多，**但不代表你该全用上——尽量保持简单**（作者原话）。

##### Setting the Variable Name 改循环变量名（p196）

`loop_control.loop_var` 把默认的 `item` 换成别的名字。Example 10-21：

```yaml
- name: Add users
  become: true
  user:
    name: "{{ user.name }}"
  with_items:
    - { name: gil }
    - { name: sarina }
    - { name: leanne }
  loop_control:
    loop_var: user
```

Example 10-21 里这只是**可读性改善**，但在**嵌套循环**里是**必需**的。

Example 10-22：想让**多个任务**在同一个循环里跑，一种做法是用 `include` + `with_items`；但被 include 的 `vhosts.yml` 内部**也可能用 `with_items`**，两层都用默认 `item` 就会**命名冲突**。于是给**外层**循环换名：

```yaml
- name: Run a set of tasks in one loop
  include: vhosts.yml
  with_items:
    - { domain: www1.example.com }
    - { domain: www2.example.com }
    - { domain: www3.example.com }
  loop_control:
    loop_var: vhost
```

被包含的文件（Example 10-23）里就可以继续用默认 `item` 做内层循环，外层用 `vhost`：

```yaml
- name: Create nginx directories
  file:
    path: "/var/www/html/{{ vhost.domain }}/{{ item }}"
    state: directory
  with_items:
    - logs
    - public_http
    - public_https
    - includes
- name: Create nginx vhost config
  template:
    src: "{{ vhost.domain }}.j2"
    dest: /etc/nginx/conf.d/{{ vhost.domain }}.conf
```

> [!note] 核心考点：`loop_var` 的真正用途
> **解决嵌套循环的 `item` 遮蔽（shadowing）问题**：外层改名 → 内层继续用 `item`。这是"一个循环包含一批任务"这一模式的必备技巧。
> （另注：Example 10-22 用的是裸 `include`，按下一节的说法它**已被 `include_tasks` 取代**。）

##### Labeling the Output 给循环输出打标签（p197）

`label` 控制（Ansible 2.2 加入）决定**每轮迭代在输出里显示什么**。默认会把整个字典打印出来：

```
TASK [Create nginx vhost configs] *********************************************
changed: [web] => (item={'domain': 'www1.example.com', 'tls_enabled': True})
changed: [web] => (item={'domain': 'www2.example.com', 'tls_enabled': False})
changed: [web] => (item={'domain': 'www3.example.com', 'tls_enabled': False, 
'aliases': ['edge2.www.example.com', 'eu.www.example.com']})
```

只关心域名，就加 `label`：

```yaml
- name: Create nginx vhost configs
  become: true
  template:
    src: "{{ item.domain }}.conf.j2"
    dest: "/etc/nginx/conf.d/{{ item.domain }}.conf"
    mode: '0640'
  with_items:
    - { domain: www1.example.com, tls_enabled: true }
    - { domain: www2.example.com, tls_enabled: false }
    - { domain: www3.example.com, tls_enabled: false,
      aliases: [ edge2.www.example.com, eu.www.example.com ] }
  loop_control:
    label: "for domain {{ item.domain }}"
```

输出清爽多了：

```
TASK [Create nginx vhost configs] *********************************************
ok: [web] => (item=for domain www1.example.com)
ok: [web] => (item=for domain www2.example.com)
ok: [web] => (item=for domain www3.example.com)
```

> [!warning] 安全陷阱（作者明确警示）
> **`-v` 详细模式下仍会打印完整字典；不要用 `label` 来"藏"密码。要隐藏敏感输出请在该任务上设 `no_log: true`。**

#### Imports and Includes 导入与包含（p198）

| 关键字族 | 成员 | 语义 |
|---|---|---|
| **`import_*`** | `import_tasks`、`import_role` | **静态**导入：Ansible 按列出顺序执行，就跟直接写在主 playbook 里一样 |
| **`include_*`** | `include_tasks`、`include_vars`、`include_role` | **动态**包含：被包含的任务/role **可能执行也可能不执行**，取决于 playbook 里其他任务的结果；**配合 loop 时会为每个 item 执行一次** |

> [!warning] 裸 `include` 关键字**已废弃**（deprecated），请改用 `include_tasks` / `include_vars` / `include_role`。

**动机**：Example 10-24 里两个任务共享相同的 `become`、`when`、`tags`：

```yaml
- name: Install nginx
  become: true
  when: ansible_os_family == 'RedHat'
  package:
    name: nginx
  tags:
    - nginx
- name: Ensure nginx is running
  become: yes
  when: ansible_os_family == 'RedHat'
  service:
    name: nginx
    state: started
    enabled: yes
  tags:
    -nginx
```

把它们拆到单独文件（Example 10-25. `nginx_include.yml`）：

```yaml
- name: Install nginx
  package:
    name: nginx
- name: Ensure nginx is running
  service:
    name: nginx
    state: started
    enabled: yes
```

再用 `include_tasks` 一次性把公共参数加上（Example 10-26）：

```yaml
- include_tasks: nginx_include.yml
  become: yes
  when: ansible_os_family == 'RedHat'
  tags: nginx
```

> [!warning] 原文笔误
> Example 10-24 里第二个任务的 `tags:` 写成了 **`-nginx`**（少一个空格）。在 **YAML** 里这会被解析成**字符串 `-nginx`**而不是列表项 `nginx`，与第一个任务的 `- nginx` 不一致。实际使用时务必写 `tags: - nginx` 或 `tags: nginx`。

##### Dynamic Includes 动态包含（p199）

常见模式：**按操作系统拆分任务文件**。但这会产生大量样板：

```yaml
- include_tasks: Redhat.yml
  when: ansible_os_family == 'Redhat'
- include_tasks: Debian.yml
  when: ansible_os_family == 'Debian'
```

自 **2.0** 起支持**变量替换的动态包含**：

```yaml
- name: Play platform specific actions
  include_tasks: "{{ ansible_os_family }}.yml"
```

> [!warning] 动态包含的代价（考点）
> 如果 Ansible **没有足够信息去填充那个决定文件名的变量**，`ansible-playbook --list-tasks` 可能**列不出任务**。例如 **fact 变量在用 `--list-tasks` 时是不会被填充的**（见第 5 章）。
> 即：**动态 = 灵活，但牺牲了静态可检查性**。

##### Role Includes 包含 role（p200）

`include_role` 与 `import_role` 的区别：`import_role` **静态导入 role 的全部**；`include_role` 允许**挑选 role 的哪些部分**被包含、以及**放在 play 的什么位置**：

```yaml
- name: Install nginx
  yum:
    pkg: nginx
- name: Install php
  include_role:
    name: php
- name: Configure nginx
  template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
```

> [!tip] 提示
> `include_role` **同时让 role 的 **handler** 可用**，所以你可以 `notify` 一个 restart。

##### Role Flow Control 控制 role 的执行流（p200）

可以在 role 的 `tasks/` 目录里放**多个任务文件**（如 `install.yml`、`configure.yml`）对应不同用例，`main.yml` 用 `include_tasks` 串起来。

更进一步：`include_role` 支持 **`tasks_from`** 指定跑 role 里的哪个任务文件。场景举例：**某个依赖 role 要在主 role 之前运行**，其中一个 `file` 任务要改文件属主，但**那个系统用户此时还不存在**（要等主 role 装包时才创建）。解决办法是**把 role 拆成两段，穿插在主流程里**：

```yaml
- name: Install nginx
  yum:
    pkg: nginx
- name: Install php
  include_role:
    name: php
    tasks_from: install
- name: Configure nginx
  template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
- name: Configure php
  include_role:
    name: php
    tasks_from: configure
```

流程：
1. 先包含并运行 php role 的 `install.yml`；
2. （中间穿插 nginx 配置，此时用户已由 php 安装步骤创建）；
3. 再包含并运行 php role 的 `configure.yml`。

#### Blocks 块（p201）

`block` 与 `include_*` 类似，也是一种**任务分组机制**：可以给整组任务**一次性设置条件或参数**：

```yaml
- block:
  - name: Install nginx
    package:
      name: nginx
  - name: Ensure nginx is running
    service:
      name: nginx
      state: started
      enabled: yes
  become: yes
  when: "ansible_os_family == 'RedHat'
```

> [!warning] 两个注意点
> 1. **与 `include` 不同，`block` 目前不支持 loop**（不能 `loop` 一个 block）；
> 2. 上面这段 `when` 的引号**在原文中就少了右引号**（应为 `"ansible_os_family == 'RedHat'"`）。

##### Error Handling with Blocks 用 block 做错误处理（p202）

背景：Ansible 的默认错误行为是——**某台主机上任务失败就把该主机踢出 play，但只要还有没出错的主机，play 就继续**。配合 `serial` 与 `max_fail_percentage`，用户能控制"什么时候判定 play 失败"。**`block` 把错误处理又推进了一步：可以自动恢复与回滚。**

Example 10-27. `app-upgrade.yml`：

```yaml
 - block:    
    - debug: msg="You will see a failed tasks right after this"
    - name: Returns 1
      command: /usr/bin/false
    - debug: msg="You never see this message"
  rescue:    
    - debug: msg="You see this message in case of failure in the block"
 always:     
    - debug: msg="This will be always executed"
```

| 子句 | 作用 |
|---|---|
| **`block`** | 开始这个结构（正常流程） |
| **`rescue`** | **block 中任一任务失败时**执行的任务 |
| **`always`** | **无论成功失败都执行**的任务 |

> [!note] 核心考点：等价于 try / except / finally
> 作者给出的 [[Python]] 类比：
> ```python
> def division(x, y):
>     try:
>         result = x / y
>     except ZeroDivisionError:
>         print("division by zero!")
>     else:
>         print("result is", result)
>     finally:
>         print("executing finally clause")
> ```
> **`block` ≡ try，`rescue` ≡ except，`always` ≡ finally。**

##### 实战：带回滚的应用升级（p202）

场景（René 的日常）：应用跑在 IaaS 云（**Apache CloudStack**）上的一组 VM 里，CloudStack 支持 **VM 快照**。简化后的流程：

1. 把 VM 从负载均衡器摘掉；
2. 升级前创建 VM 快照；
3. 升级应用；
4. 跑冒烟测试；
5. **出问题时回滚**；
6. 把 VM 放回负载均衡器；
7. 清理并删除 VM 快照。

写成 playbook（Example 10-28，仍是简化、尚不可运行）：

```yaml
---
- hosts: app-servers
  serial: 1
  tasks:
    - name: Take VM out of the load balancer
    - name: Create a VM snapshot before the app upgrade
    - block:
        - name: Upgrade the application
        - name: Run smoke tests
      rescue:
        - name: Revert a VM to the snapshot after a failed upgrade
      always:
        - name: Re-add webserver to the loadbalancer
        - name: Remove a VM snapshot
...
```

> [!tip] 这个写法保证什么？
> **即使升级失败，最后也一定有一台运行中的 VM 作为负载均衡集群成员**——"失败也不宕机"。

> [!warning] 关键陷阱：`always` 里的任务**即使 `rescue` 自身出错也会被执行**！往 `always` 里放东西要小心。

变体（Example 10-29）：**只让"成功升级"的 VM 回到负载均衡器**——去掉 `always`，把那两个任务放到 play 末尾（**且放进 `rescue` 之后**，这样只有 rescue 顺利走完才会执行）：

```yaml
---
- hosts: app-servers
  serial: 1
  tasks:
    - name: Take VM out of the load balancer
    - name: Create a VM snapshot before the app upgrade
    - block:
        - name: Upgrade the application
        - name: Run smoke tests
      rescue:
        - name: Revert a VM to the snapshot after a failed upgrade
        - name: Re-add webserver to the loadbalancer
        - name: Remove a VM snapshot
...
```

完整可运行版（Example 10-30. Error-agnostic application-upgrade playbook）：

```yaml
 ---
- hosts: app-servers
  serial: 1
  tasks:
  - name: Take app server out of the load balancer
    delegate_to: localhost
    cs_loadbalancer_rule_member:
      name: balance_http
      vm: "{{ inventory_hostname_short }}"
      state: absent
  - name: Create a VM snapshot before an upgrade
    delegate_to: localhost
    cs_vmsnapshot:
      name: Snapshot before upgrade
      vm: "{{ inventory_hostname_short }}"
      snapshot_memory: true
  
  - block:
      - name: Upgrade the application
        script: upgrade-app.sh
      - name: Run smoke tests
        script: smoke-tests.sh
    rescue:
      - name: Revert the VM to a snapshot after a failed upgrade
        delegate_to: localhost
        cs_vmsnapshot:
          name: Snapshot before upgrade
          vm: "{{ inventory_hostname_short }}"
          state: revert
  - name: Re-add app server to the loadbalancer
    delegate_to: localhost
    cs_loadbalancer_rule_member:
      name: balance_http
      vm: "{{ inventory_hostname_short }}"
      state: present
  - name: Remove a VM snapshot after successful upgrade or successful rollback
    delegate_to: localhost
    cs_vmsnapshot:
      name: Snapshot before upgrade
      vm: "{{ inventory_hostname_short }}"
      state: absent
...
```

> [!note] 三个易被忽略的细节
> 1. **`serial: 1`** —— 一次只升级一台，把爆炸半径压到最小；
> 2. **所有云 API 调用都 `delegate_to: localhost`** —— CloudStack 模块在**控制机**上调用云 API（与 lookup 同理），不是在被管节点上；
> 3. `cs_vmsnapshot` 用 `state: revert` 回滚、`state: absent` 删快照——**云模块同样遵循声明式 `state` 语义**。
> 最后一句："**第二天我们再去看那些失败的 VM。**"（升级失败的机器不自动回到集群，留待人工排查。）

#### Encrypting Sensitive Data with ansible-vault 加密敏感数据（p205）

第 7 章的做法：把敏感信息放进 `secrets.yml`，并**确保它不进版本库**。Ansible 给了另一种方案：**直接提交加密后的文件**——即使版本库泄露，攻击者没有密码也读不到内容。

> [!warning] 原文交叉引用不准
> 本段说 "We dealt with this in **Chapter 6**"，但 `secrets.yml` 实际出现在**第 7 章**（Example 7-3 / `secrets.yml.example`）。属未同步的旧引用。

##### Encryption at Rest 只加密"静态数据"（p205）

`ansible-vault` 只保证**落盘（at rest）加密**。**在任务里用到这些数据时，你自己负责给任务加 `no_log: true`**。

加密已有文件：

```
$ ansible-vault encrypt secrets.yml
```

或**直接新建一个加密文件**（Bas 的做法：全局变量放 `group_vars/all/vars.yml`，**密钥放 `group_vars/all/vault`（不带扩展名，以免迷惑 linter 和编辑器）**）：

```
$ mkdir -p group_vars/all/
$ ansible-vault create group_vars/all/vault
```

`ansible-vault` 会提示输入密码，然后启动编辑器——**编辑器由 `$EDITOR` 决定**（未设置时默认 `vim`；作者示例 `export EDITOR=code`）。

##### 加密文件长什么样（p206）

Example 10-31（节选）：

```
$ANSIBLE_VAULT;1.1;AES256
38626635666338393730353966303331643566646561363838333832623138613931363835363963
3638396538626433393763386136636235326139633666640a343437613564616635316532373635
...
35373564313132356663633633346136376332633665373634363234666363356530386562616463
35343436313638613837386661336366633832333938666532303931346434386433
```

> [!note] 头部三段的含义：`$ANSIBLE_VAULT` 标识 / `1.1` 格式版本 / `AES256` 算法。

在 play 的 `vars_files` 里**像引用普通文件一样引用加密文件**即可，Ansible 会自动解密。

> [!warning] 原文引用编号不对
> 这里说"加密 `secrets.yml` 后 **Example 7-28** 完全不用改"——但 **Example 7-28 是 Vagrantfile**；真正引用 `secrets.yml` 的是 **Example 7-27（mezzanine.yml 主 playbook）**。（第 8 章也有一处把 `--check` 的例子说成 Example 7-28，同类错误。）

**提供密码的三种方式**：

| 方式 | 命令/说明 |
|---|---|
| 交互提示 | `ansible-playbook --ask-vault-pass playbook.yml` |
| 密码文件 | `ANSIBLE_VAULT_PASSWORD_FILE` 环境变量，或 `--vault-password-file` |
| 可执行脚本 | `--vault-password-file` 指向的文件**若带可执行位**，Ansible 会**执行它并把 stdout 当作密码** |

```
$ ansible-playbook --ask-vault-pass playbook.yml
$ ansible-playbook playbook.yml --vault-password-file ~/password.txt
```

> [!tip] 第三种方式是**接入企业密钥管理（Vault / 1Password / 云 KMS）的标准钩子**。

##### Table 10-5. ansible-vault commands（p206）

| Command | Description |
|---|---|
| `ansible-vault encrypt file.yml` | 加密明文 `file.yml` |
| `ansible-vault decrypt file.yml` | 解密已加密的 `file.yml` |
| `ansible-vault view file.yml` | 打印加密文件内容 |
| `ansible-vault create file.yml` | 新建加密文件 |
| `ansible-vault edit file.yml` | 编辑加密文件 |
| `ansible-vault rekey file.yml` | **更换**加密文件的密码 |

##### Multiple Vaults with Different Passwords 多 vault、多密码（p207）

小团队一个密码够了，但你可能想**按环境隔离**（生产用不同密码）。自 **2.4** 起支持 **vault-ID**：给某个加密文件一个"身份名"，例如 `dev` 对应开发环境、`prod` 对应生产环境。

在 **`ansible.cfg`** 的 `[defaults]` 段声明 vault-ID 与对应密码文件（这些文件必须存在）：

```ini
[defaults]
vault_identity_list = dev@~/.vault_dev, prod@~/.vault_prod
```

加密时指定 vault-ID：

```
ansible-vault encrypt --encrypt-vault-id=prod group_vars/prod/vault
```

加密后的**文件头里会出现 vault-ID**：

```
$ANSIBLE_VAULT;1.2;AES256;prod
```

> [!note] 注意版本变化：单密码文件头是 `1.1`（三段），带 vault-ID 的是 **`1.2`** 且多出第四段 `prod`。
> 
> [!warning] 原文笔误
> 本小节把配置文件写成 **`ansible.fcg`**，应为 **`ansible.cfg`**；另外 "segretrate concerns" 应为 "segregate concerns"。

#### Conclusion 小结（p207）

Ansible 有大量特性来灵活处理边界情况：**错误处理、数据输入与转换、迭代、异常、敏感数据**。本章介绍了其中较复杂的部分——**真需要时再来翻**；**下一章（第 11 章）对初学者更有帮助**。

> [!question] 第 10 章自测
> 1. 为什么 `django_manage createdb` 不幂等？第一次/第二次运行返回值的**字段差异**是什么（`out` vs `msg`）？
> 2. `changed_when: '"Creating tables" in result.out'` 为什么第二次运行会 fatal？两种修法分别是什么？
> 3. 模块报 `changed: false` 但实际改了系统，这类"不乖的命令"对 **handler** 触发有什么影响？
> 4. Table 10-1 的四个返回值过滤器是什么？`result|failed` 与 `result is success` 语法上有什么不同？
> 5. Table 10-2 的四个路径过滤器分别做什么？`basename` 在 copy 场景里解决了什么问题？
> 6. 自定义过滤器必须实现的**两个东西**是什么？Ansible 从哪四个位置找 filter 插件？
> 7. **"所有 lookup 都在控制机执行"** 这一事实，决定了 lookup 能做什么、不能做什么？
> 8. `csvfile` lookup 的参数约定（第一个参数无名、其余带名）与 `col` 的下标规则是什么？
> 9. `dig` 小节为什么示例代码用的是 `dnstxt`？前置依赖是什么包？
> 10. `until` / `retries` / `delay` 三件套的默认值与典型用途？`loop_control` 的 `index_var` 与 `pause` 各干什么？
> 11. `loop` 与 `with_items` 的关系？为什么 `with_items` 底层是 lookup？为什么只有"返回列表"的 lookup 才能当循环构造？
> 12. **`import_tasks` 与 `include_tasks` 的本质区别**（静态 vs 动态）？动态包含对 `--list-tasks` 有什么副作用？
> 13. `loop_var` 解决什么问题？举例说明两层循环为什么必须改外层变量名。
> 14. 为什么不能用 `label` 隐藏密码？正确做法是什么？
> 15. `block` / `rescue` / `always` 对应 [[Python]] 的什么结构？`always` 有一个什么危险特性？
> 16. 升级回滚 playbook 里为什么云 API 调用都要 `delegate_to: localhost`？`serial: 1` 的作用？
> 17. `ansible-vault` 保证的是"静态加密"还是"传输/使用期加密"？任务里用到机密时要做什么？
> 18. Table 10-5 六个子命令分别干什么？换密码用哪个？
> 19. vault-ID 从哪个版本引入？单密码与带 vault-ID 的文件头有什么区别？`vault_identity_list` 写在哪？

### 第 11 章 Customizing Hosts, Runs, and Handlers 定制主机、运行与 Handler（p209）

> [!tip] 本章定位
> Ansible 的默认行为不可能总是贴合你的场景。本章管三类定制：
> **① 对哪些主机跑**（pattern / limit / serial / strategy）→ **② 跑哪些任务**（`--step` / `--start-at-task` / tags）→ **③ **handler** 何时触发**（pre/post_tasks 里的 handler、handler 通知 handler、`listen`）。
> 作者明说：上一章（复杂特性）**对初学者更不友好**，本章才是更常用的那一批开关。

#### Patterns for Specifying Hosts 主机模式（p209）

`hosts` 不仅可以写单个主机或组，还可以写**模式**：

```yaml
hosts: web          # 单个组
hosts: all          # 所有已知主机
hosts: dev:staging  # 并集：dev + staging
hosts: staging:&database  # 交集：staging 里的 database 机器
```

Table 11-1. Supported patterns：

| Action | Example usage |
|---|---|
| 所有主机 | `all` |
| 所有主机 | `*` |
| 并集 | `dev:staging` |
| 交集 | `staging:&database` |
| 排除 | `dev:!queue` |
| 通配符 | `*.example.com` |
| 编号服务器范围 | `web[5:10]` |
| 正则表达式 | `~web\d+\.example\.(com|org)` |

> [!note] 考点
> - **正则模式必须以 `~` 开头**；
> - 模式可以**多重组合**：`hosts: dev:staging:&database:!queue`。

#### Limiting Which Hosts Run 限制运行的主机（p210）

**limit 把 playbook 限定到潜在主机的一个子集**。Example 11-1：

```
$ ansible-playbook -l <pattern> playbook.yml
$ ansible-playbook --limit <pattern> playbook.yml
```

`-l` 后面**用的就是上面那套模式语法**：

```
$ ansible-playbook -l 'staging:&database' playbook.yml
```

#### Running a Task on the Control Machine 在控制机上跑任务（p210）

用 **`delegate_to: localhost`**。典型场景：多数组织里服务器**不能直接访问互联网**，但你的笔记本可以通过代理下载——那就把下载任务委派给笔记本：

```yaml
 - name: Download goss binary
   delegate_to: localhost
   connection: local
   become: false
   get_url:
     url: "https://oreil.ly/RuRsL"
     dest: "~/Downloads/goss"
     mode: '0755'
   ignore_errors: true
```

> [!note] 两个细节
> - 配了 `connection: local` + `become: false`：**本机执行且不要提权**；
> - 这里用 `ignore_errors: true` 是因为**下载失败时就得靠"影子 IT"（shadow IT）把文件弄进 Downloads 目录**——作者的原话注解：*shadow IT 指中央 IT 部门限制从互联网取代码时人们想出的各种土办法，比如把二进制 uuencode 进 Word 文档发给自己*。
> **Goss** 是一个"基于 YAML 规范的服务器校验工具"。

#### Manually Gathering Facts 手工收集 facts（p211）

场景：**playbook 启动时 SSH 服务器可能还没起来**。此时必须**关掉自动 fact 收集**（否则 Ansible 会先尝试 SSH 去收集 facts 才跑第一个任务）；但你仍然需要 facts（例如 playbook 里用到了 `ansible_env`），于是**显式调用 `setup` 模块**。Example 11-2：

```yaml
---
- name: Chapter 9 playbook
  hosts: web
  gather_facts: false
  become: false
  tasks:
    - name: Wait for web ssh daemon to be running
      wait_for:
        port: 22
        host: "{{ inventory_hostname }}"
        search_regex: OpenSSH
    - name: Gather facts
      setup:
...
```

> [!note] 三步套路（考点）
> 1. `gather_facts: false` 关掉自动收集；
> 2. 用 **`wait_for`** 模块等端口 22 出现且 banner 匹配 `OpenSSH`；
> 3. 显式 **`setup:`** 收集 facts。
> 这是"**先开机、后配置**"（云主机刚起来、容器刚启动）类场景的标准写法。

> [!warning] 原文残留
> Example 11-2 的 play 名字写的是 **`Chapter 9 playbook`**，但本章是第 11 章（第 9 章是 Roles）——又是旧版未同步的痕迹。

##### Retrieving an IP Address from the Host 从主机取 IP（p211）

原 playbook 里主机名是从 web 服务器 IP 推导的（**硬编码**）：

```yaml
live_hostname: 192.168.33.10.xip.io
domains:
  - 192.168.33.10.xip.io
  - www.192.168.33.10.xip.io
```

想**不硬编码**怎么办？Ansible 会把每个网卡的 IP 存进 `ansible_facts`：**每个网络接口都有一个对应 fact**，例如 `eth0` 的细节存在 `ansible_eth0`。Example 11-4：

```json
 "ansible_eth0": {
    "active": true,
    "device": "eth0",
    "ipv4": {
        "address": "10.0.2.15",
        "broadcast": "10.0.2.255",
        "netmask": "255.255.255.0",
        "network": "10.0.2.0"
    },
    "ipv6": [
        {
            "address": "fe80::5054:ff:fe4d:77d3",
            "prefix": "64",
            "scope": "link"
        }
    ],
    "macaddress": "52:54:00:4d:77:d3",
    "module": "e1000",
    "mtu": 1500,
    "promisc": false,
    "speed": 1000,
    "type": "ether"
}
```

**Vagrant** box 有两块网卡：**`eth0` 是私有接口（10.0.2.15，不可达）**；**`eth1` 才是 Vagrantfile 里分配的 192.168.33.10**。所以改成：

```yaml
live_hostname: "{{ ansible_facts.eth1.ipv4.address }}.xip.io"
domains:
  - "{{ ansible_facts.eth1.ipv4.address }}.xip.io"
  - "www.{{ ansible_facts.eth1.ipv4.address }}.xip.io"
```

> [!warning] 改动后的连锁反应
> 变量改成依赖 `ansible_facts` 后，**`gather_facts` 不能再关掉**，且 `setup` 必须在用到这些变量之前跑完——这正是上一小节"手工收集 facts"存在的意义。

#### Running a Task on a Machine Other than the Host 在别的机器上跑任务（p212）

有时任务**逻辑上属于某台主机**，但希望**在另一台服务器上执行**——用 `delegate_to` 指定目标机器。两个典型用例：

| 用例 | 说明 |
|---|---|
| **启用基于主机的告警** | 告警系统如 **Nagios** |
| **把主机加入负载均衡器** | 如 **HAProxy** |

Example 11-5. 用 `delegate_to` 操作 Nagios：

```yaml
- name: Enable alerts for web servers
  hosts: web
  tasks:
    - name: enable alerts
      delegate_to: nagios.example.com
      nagios:
        action: enable_alerts
        service: web
        host: "{{ inventory_hostname }}"
```

> [!note] 核心语义（极易考）
> Ansible 会**在 `nagios.example.com` 上执行 nagios 任务**，但 play 里引用的 **`inventory_hostname` 仍然求值为那台 web 主机**。
> 即：**执行位置被换走了，"当前主机是谁"没变**——这才是 `delegate_to` 的精髓（也正因如此才能"代表 web 主机去注册告警"）。

更完整的例子见 Ansible 官方 examples 仓库里的 `lamp_haproxy/rolling_update.yml`。

#### Running on One Host at a Time 一次只跑一台（p213）

默认 Ansible **在所有主机上并行跑每个任务**。但有时你要一次一台——典型场景：**升级负载均衡器后面的应用服务器**：摘出 LB → 升级 → 放回；**不能一次全摘，否则服务不可用**。

用 play 级的 **`serial`** 子句限制并发主机数。Example 11-6（从 **AWS** EC2 的 ELB 里逐台摘除、升级系统包、再放回）：

```yaml
---
- name: Upgrade packages on servers behind load balancer
  hosts: myhosts
  serial: 1
  tasks:
    - name: Get the ec2 instance id and elastic load balancer id
      ec2_facts:
    - name: Take the host out of the elastic load balancer
      delegate_to: localhost
      ec2_elb:
        instance_id: "{{ ansible_ec2_instance_id }}"
        state: absent
    - name: Upgrade packages
      apt:
        update_cache: true
        upgrade: true
    - name: Put the host back in the elastic load balancer
      delegate_to: localhost
      ec2_elb:
        instance_id: "{{ ansible_ec2_instance_id }}"
        state: present
        ec2_elbs: "{{ item }}"
      with_items: ec2_elbs
...
```

> [!warning] 原文交叉引用不准
> 正文说 "(We cover Amazon EC2 in more detail in **Chapter 14**)"——**第 14 章是 Molecule**；**EC2/云基础设施在第 17 章 Cloud Infrastructure**。（第 4 章那句 `add_host` 云示例指向 Ch14 也是同类错误。）

##### max_fail_percentage 最大失败比例（p214）

默认行为：**某台主机任务失败 → 该主机停止执行，但其他主机继续**。在负载均衡场景下这很危险——你可能**把每台都摘出来、然后全都失败，最后 LB 后面一台不剩**。

配合 `serial` 使用 **`max_fail_percentage`**：

```yaml
- name: Upgrade packages on servers behind load balancer
  hosts: myhosts
  serial: 1
  max_fail_percentage: 25
  tasks:
    # tasks go here
```

> [!note] 计算规则（考点）
> **4 台主机 + 阈值 25%**：第 1 台失败 → **继续**（未超阈值）；第 2 台失败 → **整个 play 判失败**。
> **想"任何一台失败就整体失败"，把 `max_fail_percentage` 设为 `0`。**

#### Running on a Batch of Hosts at a Time 按批次跑（p215）

`serial` 也可以给**百分比**。Example 11-7：

```yaml
- name: Upgrade 50% of web servers
  hosts: myhosts
  serial: 50%
  tasks:
    # tasks go here
```

自 **2.2** 起 `serial` 还能给**一个列表**（数字或百分比混合），实现"**先跑 1 台验证，再逐批放大**"。适用场景：一大簇相互独立的主机，例如 **30 台 CDN 节点**。Example 11-8：

```yaml
- name: Configure CDN servers
  hosts: cdn
  serial:
    - 1
    - 30%
  tasks:
    # tasks go here
```

> [!note] 执行规则
> Ansible 每批按列表里的**下一个** serial 值限制主机数；**到达列表末尾后，最后一个值会被一直沿用**，直到没有主机剩余。
> 本例 30 台主机 → 第一批 1 台，之后每批最多 30%（约 **1, 9, 9, 9, 2**）。

#### Running Only Once 只跑一次（p216）

多台主机时希望任务**只执行一次**（例如多台应用服务器后面只需在**一台**上跑数据库迁移），用 **`run_once`**：

```yaml
- name: Run the database migrations
  command: /opt/run_migrations
  run_once: true
```

与 `delegate_to: localhost` 搭配尤其有用——**多主机 playbook 里本地任务只跑一次**：

```yaml
- name: Run the task locally, only once
  delegate_to: localhost
  command /opt/my-custom-command
  run_once: true
```

> [!warning] 原文笔误
> 上面第二个示例写成 **`command /opt/my-custom-command`**，**少了冒号**，正确写法是 `command: /opt/my-custom-command`。

#### Limiting Which Tasks Run 限制运行哪些任务（p216）

初写和调试 playbook 时，你往往不想跑全部任务。Ansible 提供多个命令行开关。

##### step 逐步确认（p216）

```
$ ansible-playbook --step playbook.yml
Perform task: Install packages (y/n/c):
```

| 输入 | 含义 |
|---|---|
| `y` | 执行该任务 |
| `n` | 跳过该任务 |
| `c` | 继续执行剩下全部，**不再询问** |

##### start-at-task 从指定任务开始（p216）

`--start-at-task taskname` 让 playbook **从指定任务开始**而不是从头跑。典型用法：**某个任务因 bug 失败，修好后从该任务重跑**，省掉前面的重复执行。

> [!note] 这与第 9 章那条"原书说 `start-at-task` 在第 16 章"的交叉引用是同一处内容——**它实际就在本章**。

##### Running Tags 运行指定标签（p216）

可以给 **task、role、play** 加一个或多个 tag；用 `-t tagnames` 或 `--tags tag1,tag2` 只跑带这些 tag 的部分。Example 11-9. Tagging tasks：

```yaml
---
- name: Strategies
  hosts: strategies
  connection: local
  gather_facts: false
  tasks:
    - name: First task
      command: sleep "{{ sleep_seconds }}"
      changed_when: false
      tags:
        - first
    - name: Second task
      command: sleep "{{ sleep_seconds }}"
      changed_when: false
      tags:
        - second
    - name: Third task
      command: sleep "{{ sleep_seconds }}"
      changed_when: false
      tags:
        - third
...
```

`--tags first` 的输出（Example 11-10）：

```
$ ./playbook.yml --tags first
PLAY [Strategies] **************************************************************
PLAY [Strategies] **************************************************************
TASK [First task] **************************************************************
ok: [one]
ok: [two]
ok: [three]
PLAY RECAP *********************************************************************
one   : ok=1  changed=0  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
three : ok=1  changed=0  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
two   : ok=1  changed=0  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
```

> **"Tagging all the things"（给一切都打上标签）** 是获得 playbook 粒度控制的一种方式。

##### Skipping Tags 跳过标签（p218）

`--skip-tags tagnames` —— **跳过**带指定 tag 的 play / role / task。

#### Running Strategies 运行策略（p218）

play 级的 **`strategy`** 子句控制"**Ansible 如何跨主机调度每个任务**"。

##### Linear 线性策略（默认）（p218）

**linear** 是我们熟悉的行为：**一个任务在所有主机上执行，等所有主机完成（或失败）后，才在全体主机上执行下一个任务**。后果：**每个任务的耗时 = 最慢的那台主机**。

演示用的 inventory（Example 11-11），三台主机各有不同的 `sleep_seconds`：

```ini
[strategies]
one   sleep_seconds=1
two   sleep_seconds=6
three  sleep_seconds=10
```

playbook（Example 11-12，用 `connection: local` 本地执行，三个相同任务）：

```yaml
---
- name: Strategies
  hosts: strategies
  connection: local
  gather_facts: false
  tasks:
    - name: First task
      command: sleep "{{ sleep_seconds }}"
      changed_when: false
    - name: Second task
      command: sleep "{{ sleep_seconds }}"
      changed_when: false
    - name: Third task
      command: sleep "{{ sleep_seconds }}"
      changed_when: false
...
```

linear 策略输出（Example 11-13）：

```
$ ./playbook.yml -l strategies
PLAY [Strategies] **************************************************************
TASK [First task] **************************************************************
Sunday 08 August 2021  16:35:43 +0200 (0:00:00.016)       0:00:00.016 *********
ok: [one]
ok: [two]
ok: [three]
TASK [Second task] *************************************************************
Sunday 08 August 2021  16:35:54 +0200 (0:00:10.357)       0:00:10.373 *********
ok: [one]
ok: [two]
ok: [three]
TASK [Third task] **************************************************************
Sunday 08 August 2021  16:36:04 +0200 (0:00:10.254)       0:00:20.628 *********
ok: [one]
ok: [two]
ok: [three]
PLAY RECAP *********************************************************************
one   : ok=3  changed=0  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
three : ok=3  changed=0  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
two   : ok=3  changed=0  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
Sunday 08 August 2021  16:36:14 +0200 (0:00:10.256)       0:00:30.884 *********
===============================================================================
First task ------------------------------------------------------------- 10.36s
Third task ------------------------------------------------------------- 10.26s
Second task ------------------------------------------------------------ 10.25s
```

> [!note] 从输出能读出什么
> 结果顺序**完全一致**（`one` 最快，`three` 最慢），且三个任务**各耗时约 10 秒**——即都被最慢主机 `three`（sleep 10）拖住。**这就是 linear 的代价：快主机要等慢主机。**

> [!warning] 原文示例编号冲突
> 正文说 "Let's create a play to demonstrate the strategy feature (**Example 11-9**)"，但 **Example 11-9 是"打标签"的那个 playbook**；演示 strategy 的实际是 **Example 11-12**。属编号复用/错误。

##### Free 自由策略（p219）

**free** 策略下 Ansible **不等所有主机完成**：**某台主机一完成当前任务，就立刻在它上面执行下一个任务**。取决于硬件资源和网络延迟，会出现"有些主机已配完、有些还在中途"的情况。

Example 11-14（只多了第三行 `strategy: free`）：

```yaml
---
- name: Strategies
  hosts: strategies
  connection: local
  strategy: free
  gather_facts: false
  tasks:
    - name: First task
      command: sleep "{{ sleep_seconds }}"
      changed_when: false
    - name: Second task
      command: sleep "{{ sleep_seconds }}"
      changed_when: false
    - name: Third task
      command: sleep "{{ sleep_seconds }}"
      changed_when: false
...
```

输出（Example 11-15）——**`one` 全部跑完了，`three` 的第一个任务还没结束**：

```
$ ./playbook.yml -l strategies
PLAY [Strategies] **************************************************************
Sunday 08 August 2021  16:40:35 +0200 (0:00:00.020)       0:00:00.020 *********
Sunday 08 August 2021  16:40:35 +0200 (0:00:00.008)       0:00:00.028 *********
Sunday 08 August 2021  16:40:35 +0200 (0:00:00.006)       0:00:00.035 *********
TASK [First task] **************************************************************
ok: [one]
Sunday 08 August 2021  16:40:37 +0200 (0:00:01.342)       0:00:01.377 *********
TASK [Second task] *************************************************************
ok: [one]
Sunday 08 August 2021  16:40:38 +0200 (0:00:01.225)       0:00:02.603 *********
TASK [Third task] **************************************************************
ok: [one]
TASK [First task] **************************************************************
ok: [two]
Sunday 08 August 2021  16:40:42 +0200 (0:00:03.769)       0:00:06.372 *********
ok: [three]
Sunday 08 August 2021  16:40:46 +0200 (0:00:04.004)       0:00:10.377 *********
TASK [Second task] *************************************************************
ok: [two]
Sunday 08 August 2021  16:40:48 +0200 (0:00:02.229)       0:00:12.606 *********
TASK [Third task] **************************************************************
ok: [two]
TASK [Second task] *************************************************************
ok: [three]
Sunday 08 August 2021  16:40:56 +0200 (0:00:07.998)       0:00:20.604 *********
TASK [Third task] **************************************************************
ok: [three]
PLAY RECAP *********************************************************************
one   : ok=3  changed=0  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
three : ok=3  changed=0  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
two   : ok=3  changed=0  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
Sunday 08 August 2021  16:41:06 +0200 (0:00:10.236)       0:00:30.841 *********
===============================================================================
Third task ------------------------------------------------------------- 10.24s
Second task ------------------------------------------------------------- 2.23s
First task -------------------------------------------------------------- 1.34s 
```

| 对比 | linear | free |
|---|---|---|
| 调度 | **同步**：一个任务等齐所有主机 | **异步**：主机各自往前跑 |
| 输出 | 任务按序、主机顺序稳定 | **任务/主机交错** |
| 单任务耗时 | = 最慢主机 | 各主机按自己的速度 |
| 适用 | 需要"全体一致推进"的编排（滚动升级） | 主机之间**无依赖**、追求吞吐 |

> [!tip] 计时信息怎么来的？
> 在 `ansible.cfg` 里加一行启用 **`profile_tasks`** callback（callback 插件下一章讲）：
> ```ini
> callback_whitelist = profile_tasks  ;
> ```
> 原文提示：**`callback_whitelist` 会被规范化为 `callback_enabled`**（新写法）。
> 注：行尾那个 `;` 是原文排版残留，`ansible.cfg` 里不需要分号。
> 
> 另外：**strategy 和 Ansible 许多核心部件一样，是作为一种插件类型实现的。**

#### Advanced Handlers 高级 Handler（p221）

当 Ansible 对 **handler** 的默认行为不合用时，可以更精细地控制**它何时触发**。

##### Handlers in Pre- and Post-Tasks 前置/后置任务里的 handler（p221）

回顾：handler 通常**在所有任务之后执行一次，且只在被 notify 时执行**。但别忘了 play 里不只有 `tasks`，还有 **`pre_tasks`** 和 **`post_tasks`**。

> [!note] 核心规则（极高频考点）
> **playbook 里的每个 tasks 段（`pre_tasks` / `tasks` / `post_tasks`）都是分开处理的**：在任一段里 notify 的 handler，**在该段结束时执行**。
> 结果：**同一个 handler 在一个 play 里可能被执行多次**。

Example 11-16. `handlers.yml`：

```yaml
---
- name: Chapter 9 advanced handlers
  hosts: localhost
  handlers:
    - name: Print message
      command: echo handler executed
  pre_tasks:
    - name: Echo pre tasks
      command: echo pre tasks
      notify: Print message
  tasks:
    - name: Echo tasks
      command: echo tasks
      notify: Print message
  post_tasks:
    - name: Post tasks
      command: echo post tasks
      notify: Print message
```

Example 11-17. 输出（注意 handler 被 **RUNNING HANDLER** 了三次）：

```
$ ./handlers.yml
PLAY [Chapter 9 advanced handlers] *********************************************
TASK [Gathering Facts] *********************************************************
ok: [localhost]
TASK [Echo pre tasks] **********************************************************
changed: [localhost]
RUNNING HANDLER [Print message] ************************************************
changed: [localhost]
TASK [Echo tasks] **************************************************************
changed: [localhost]
RUNNING HANDLER [Print message] ************************************************
changed: [localhost]
TASK [Post tasks] **************************************************************
changed: [localhost]
RUNNING HANDLER [Print message] ************************************************
changed: [localhost]
PLAY RECAP *********************************************************************
localhost : ok=7  changed=6  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
```

> [!tip] 数一遍 RECAP
> `ok=7` = 1 个 Gathering Facts + 3 个 echo 任务 + **3 次 handler**；`changed=6` = 除 Gathering Facts 外的 6 条。
> **"一个 play 里有更多段可以 notify handler"** —— 这是理解 handler 执行时机的关键。

> [!warning] 原文残留
> play 名写 **`Chapter 9 advanced handlers`**，本章是**第 11 章**（第 9 章是 Roles）。与前面 Example 11-2 的 `Chapter 9 playbook` 是同一类旧版残留。

##### Flush Handlers 强制刷新 handler（p223）

为什么说 handler "**通常**"在所有任务之后执行？因为那是默认。Ansible 允许用 **`meta` 模块**控制 handler 的执行点。

Example 11-18（在任务中间 `flush_handlers`）：**目的是跑冒烟测试、校验健康检查 URL**——但**在服务重启之前就去验证健康状态毫无意义**：

```yaml
- name: Install home page
  template:
    src: index.html.j2
    dest: /usr/share/nginx/html/index.html
    mode: '0644'
  notify: Restart nginx
- name: Restart nginx
  meta: flush_handlers
- name: "Test it! https://localhost:8443/index.html"
  delegate_to: localhost
  become: false
  uri:
    url: 'https://localhost:8443/index.html'
    validate_certs: false
    return_content: true
  register: this
  failed_when: "'Running on ' not in this.content"
  tags:
    - test
```

> [!note] `meta: flush_handlers` 的作用：**把已 notify 的 handler 立刻在 play 中间执行掉**。
> 典型组合：**改配置 → flush_handlers 重启 → `uri` 模块做冒烟测试**（`delegate_to: localhost` + `failed_when` 断言页面内容）。

##### Meta Commands meta 命令一览（p223）

meta 命令可以影响 Ansible 的**内部执行或状态**，playbook 里任何地方都能用：

| meta 命令 | 作用 |
|---|---|
| `flush_handlers` | 立刻执行已通知的 handler |
| `refresh_inventory` | **重新加载 inventory**（确保没用缓存） |
| `clear_facts` | 清除 facts（不常用） |
| `clear_host_errors` | 清除主机错误状态（不常用） |
| `end_batch` | 使用 `serial` 时**结束当前批次** |
| `end_host` | 结束当前主机的任务，**不算失败** |
| `end_play` | 结束整个 play，**不算失败** |

> [!tip] 后三个是**流程控制**手段：`end_batch` / `end_host` / `end_play` 让你在不制造 failed 的前提下提前收尾。

##### Handlers Notifying Handlers handler 通知 handler（p224）

在 role `roles/nginx/tasks/main.yml` 的 handlers 文件里，**重启/重载 NGINX 之前先做配置检查**（Example 11-19）——**避免新配置有误导致宕机**：

```yaml
---
- name: Restart nginx
  debug:
    msg: "checking config first"
  changed_when: true
  notify:
    - Check nginx configuration
    - Restart nginx - after config check
- name: Reload nginx
  debug:
    msg: "checking config first"
  changed_when: true
  notify:
    - Check nginx configuration
    - Reload nginx - after config check
- name: Check nginx configuration
  command: "nginx -t"
  register: result
  changed_when: "result.rc != 0"
  check_mode: false
- name: Restart nginx - after config check
  service:
    name: nginx
    state: restarted
- name: Reload nginx - after config check
  service:
    name: nginx
    state: reloaded
```

> [!note] 三条要点
> 1. **可以 notify 一个 handler 列表，它们按列表顺序执行**；
> 2. **handler 自己也能 notify**（`Restart nginx` → `Check nginx configuration` + `Restart nginx - after config check`），实现"**先校验再重启**"的链式流程；
> 3. `changed_when: true` 是**为了让这个 debug handler 看起来"有变更"**（否则不会被当作有效 handler 执行）；校验任务里 `check_mode: false` 表示**即使在 `--check` 模式下也要真的执行 `nginx -t`**。

##### Handlers Listen 用 listen 解耦（p224）

**Ansible 2.2 之前**，通知 handler 只有一种方式：**按 handler 的名字 notify**。简单，但耦合。

Example 11-20：

```yaml
---
- hosts: mailservers
  tasks:
    - name: Copy postfix config file
      copy:
        src: main.conf
        dest: /etc/postfix/main.cnf
        mode: '0640'
      notify: Postfix config changed
  handlers:
    - name: Restart postfix
      service:
        name: postfix
        state: restarted
      listen: Postfix config changed
...
```

> [!note] `listen` 的语义
> `listen` 定义一个**事件（event）**，一个或多个 handler 可以监听它。这样**任务通知的 key 与 handler 的名字就解耦了**：想让更多 handler 响应同一事件，只要让它们 `listen` 即可。

> [!warning] 作用域限制
> **所有 handler 的作用域都是 play 级别**——**不能跨 play notify**，用不用 `listen` 都一样。

##### The SSL Case for the listen Feature listen 的真正价值：SSL 场景（p225）

`listen` 真正的收益体现在 **role 与 role 依赖**上。最典型的用例：**为不同服务管理 SSL 证书**。

因为开发在各主机、各项目里重度使用 SSL，所以做一个 **`ssl` role**：唯一目的是把证书和密钥拷到远程主机。Example 11-21. `roles/ssl/tasks/main.yml`：

```yaml
---
- name: Include OS specific variables
  include_vars: "{{ ansible_os_family }}.yml"
- name: Copy SSL certs
  copy:
    src: "{{ item }}"
    dest: {{ ssl_certs_path }}/
    owner: root
    group: root
    mode: '0644'
  loop: "{{ ssl_certs }}"
- name: Copy SSL keys
  copy:
    src: "{{ item }}"
    dest: "{{ ssl_keys_path }}/"
    owner: root
    group: root
    mode: '0640'
  with_items: "{{ ssl_keys }}"
  no_log: true
...
```

Example 11-22. `roles/ssl/vars/RedHat.yml`（为 Red Hat 系准备的对应路径）：

```yaml
---
ssl_certs_path: /etc/pki/tls/certs
ssl_keys_path: /etc/pki/tls/private
...
```

Example 11-23. `roles/ssl/defaults/main.yml`（默认**空列表** → 默认什么都不拷，可被覆盖）：

```yaml
---
ssl_certs: []
ssl_keys: []
...
```

把 ssl role 作为别的 role 的**依赖**（Example 11-24. `roles/nginx/meta/main.yml`）：

```yaml
---
dependencies:
  - role: ssl
...
```

> [!note] role 依赖的执行顺序：**每个依赖 role 都在父 role 之前运行**。所以 **ssl role 的任务会先于 nginx role 的任务执行**，证书和密钥在 nginx role（vhost 配置）里就已经可用了。

> [!info] 建议复习原书图表：第 227 页 - 图 11-1 One-way dependency
> 一句话概括：**单向依赖图 —— nginx role → ssl role**。
> 核心结论是**依赖方向是"父依赖子"**，此时 ssl role 完全不知道 nginx 的存在，耦合干净。

nginx role 负责 NGINX 的方方面面，其任务（Example 11-25. `roles/nginx/tasks/main.yml`）按名字 notify handler：

```yaml
- name: Configure nginx
  template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
  notify: Restart nginx 
```

对应 handler（Example 11-26. `roles/nginx/handlers/main.yml`）：

```yaml
- name: Restart nginx
  service:
    name: nginx
    state: restarted
```

**这样就完事了吗？并不。** SSL 证书**偶尔需要更换**；一旦更换，**每个用到该证书的服务都必须重启**才能生效。

**朴素做法**：在 ssl role 里 notify `Restart nginx`（Example 11-27）：

```yaml
---
- name: Include OS specific variables
  include_vars: "{{ ansible_os_family }}.yml"
- name: Copy SSL certs
  copy:
    src: "{{ item }}"
    dest: {{ ssl_certs_path }}/
    owner: root
    group: root
    mode: '0644'
  with_items: "{{ ssl_certs }}"
  notify: Restart nginx
- name: Copy SSL keys
  copy:
    src: "{{ item }}"
    dest: "{{ ssl_keys_path }}/"
    owner: root
    group: root
    mode: '0644'
  with_items: "{{ ssl_keys }}"
  no_log: true
  notify: Restart nginx
...
```

"能跑，但等等——**我们给 ssl role 引入了一个新依赖：nginx role**。"

> [!info] 建议复习原书图表：第 229 页 - 图 11-2 The nginx role depends on the ssl role, and the ssl role depends on the nginx role
> 一句话概括：**依赖变成了双向（循环依赖）**。
> 核心结论是**方向反转后 ssl role 不再可复用**：把它当作 postfix / dovecot / ldap 的依赖时，Ansible 会**抱怨 notify 了一个未定义的 handler**（因为这些 role 里没有 `restart nginx`）。

> [!note] 关于"未定义 handler"的历史
> **Ansible 1.9 会对 notify 未定义 handler 报错**；该行为曾被当作 regression bug，**在 2.2 重新实现**，并可用 `ansible.cfg` 里的 **`error_on_missing_handler`** 配置（**默认 `True`**）。

而且每新增一个使用 ssl role 的 role，就得往 notify 列表里加一个 handler 名——**根本无法扩展**。

**`listen` 登场**：不 notify handler 的名字，而是 notify 一个**事件**，例如 `ssl_certs_changed`（Example 11-28）：

```yaml
---
- name: Include OS specific variables
  include_vars: "{{ ansible_os_family }}.yml"
- name: Copy SSL certs
  copy:
    src: "{{ item }}"
    dest: "{{ ssl_certs_path }}/"
    owner: root
    group: root
    mode: '0644'
  with_items: "{{ ssl_certs }}"
  notify: ssl_certs_changed
- name: Copy SSL keys
  copy:
    src: "{{ item }}"
    dest: "{{ ssl_keys_path }}/"
    owner: root
    group: root
    mode: '0644'
  with_items: "{{ ssl_keys }}"
  no_log: true
  notify: ssl_certs_changed
...
```

Ansible 仍会抱怨"notify 了未定义 handler"，**解决方法极简：给 ssl role 加一个 no-op handler**（Example 11-29）：

```yaml
---
- name: SSL certs changed
  debug:
    msg: SSL changed event triggered
  listen: ssl_certs_changed
...
```

回到 nginx role：想响应 `ssl_certs_changed` 事件重启 NGINX。因为已有合适的 handler，**只要给它追加一个 `listen`**（Example 11-30）：

```yaml
---
- name: restart nginx
  debug:
    msg: "checking config first"
  changed_when: true
  notify:
    - check nginx configuration
    - restart nginx - after config check
  listen: Ssl_certs_changed
...
```

> [!info] 建议复习原书图表：第 231 页 - 图 11-3 Use the ssl role in other roles
> 一句话概括：**依赖恢复成单向，ssl role 可以被任意 role 复用**。
> 核心结论是 **ssl role 只发事件、不关心谁在听；nginx/postfix/dovecot 各自 listen 自己需要的事件**——这就是 `listen` 带来的**发布/订阅式解耦**。

作者建议：**Ansible Galaxy 上的 role 作者，在合适的地方应考虑使用 `listen` 与事件通知。**

> [!warning] 原文这几处示例有多处不一致（复习时以语义为准，不要照抄）
> 1. **大小写**：Example 11-28/11-29 的事件名是 **`ssl_certs_changed`**，而 Example 11-30 的 `listen` 写成 **`Ssl_certs_changed`**（首字母大写）——按 Ansible 的匹配规则**这是不匹配的**（Ansible 的 notify/listen 是大小写敏感的）；
> 2. **引号缺失**：Example 11-21 与 11-27 里 `dest: {{ ssl_certs_path }}/` **没加引号**（这在 **YAML** 里是典型错误，因为值以 `{` 开头），Example 11-28 里已修正为 `dest: "{{ ssl_certs_path }}/"`；
> 3. **循环关键字不一致**：Example 11-21 用 `loop:`，Example 11-27/11-28 用 `with_items:`；
> 4. **密钥权限不一致**：Example 11-21 里 SSL key 是 **`mode: '0640'`**，Example 11-27/11-28 里变成 **`'0644'`**（私钥应为 0640，示例 11-21 更合理）；
> 5. **handler 命名/内容**：Example 11-26 是 `Restart nginx`（service），Example 11-30 却是小写的 `restart nginx` 且内容是 debug "checking config first"（明显是从 Example 11-19 复制改写而来，与上下文不连续）。

#### Conclusion 小结（p231）

"**你熬过来了！到这儿你已经知道 Ansible 基本是怎么工作的了。**"本书剩下的部分专讲**具体用例**，以及**如何扩展和加固 IT 自动化**。

> [!question] 第 11 章自测
> 1. Table 11-1 的 8 种主机模式分别怎么写？正则模式有什么固定前缀？
> 2. `-l` / `--limit` 与 `hosts:` 里的模式语法是什么关系？
> 3. 把任务委派到控制机的三件套是什么（`delegate_to` / `connection` / `become`）？为什么这里要 `ignore_errors: true`？
> 4. 为什么 SSH 还没起来时要 `gather_facts: false`？`wait_for` + `setup` 的标准三步是什么？
> 5. `ansible_eth0` 这类 fact 的结构是什么？为什么 Vagrant box 要取 `eth1` 而不是 `eth0` 的 IP？
> 6. `delegate_to` 到别的主机时，**`inventory_hostname` 求值是谁**？这一点为什么重要（Nagios/HAProxy 场景）？
> 7. `serial: 1` 解决了什么问题？`max_fail_percentage: 25` 在 4 台主机时的判定过程？想"一台失败即整体失败"设成多少？
> 8. `serial` 给列表 `[- 1, - 30%]` 时，30 台主机的分批过程是怎样的？列表用完后怎么办？
> 9. `run_once: true` 的典型场景是什么？和 `delegate_to: localhost` 搭配的用意？
> 10. `--step` 的 y / n / c 三个选项分别是什么？`--start-at-task` 用来解决什么问题？
> 11. tag 可以加在哪三级对象上？`--tags` 与 `--skip-tags` 的区别？
> 12. **linear 与 free 策略的本质区别**？linear 的单任务耗时由谁决定？free 的输出为什么是交错的？
> 13. 打开 `profile_tasks` 计时要在 `ansible.cfg` 里配什么？（新写法叫什么？）
> 14. **`pre_tasks` / `tasks` / `post_tasks` 三段的 handler 各在什么时点执行**？同一个 handler 会被执行几次？
> 15. `meta: flush_handlers` 用来解决什么场景？meta 还有哪些命令（`end_batch` / `end_host` / `end_play` 各干什么）？
> 16. handler 通知 handler 的链式写法解决了什么问题？`check_mode: false` 在校验任务里的意义？
> 17. **`notify` 按名字 vs `listen` 按事件**的本质区别是什么？handler 的作用域边界在哪（能否跨 play）？
> 18. SSL 例子里为什么"在 ssl role 里 notify Restart nginx"会毁掉可复用性？用 `listen` 修复的三步是什么？
> 19. `error_on_missing_handler` 的历史与默认值是什么？

## 第三部分 面向具体场景：Windows / 容器 / 质量 / 集合 / 镜像 / 云（第 12-17 章）

> [!tip] 这一部分的主线
> 从第 12 章起，本书从"Ansible 怎么用"转向"**Ansible 还能用在哪**"：**Windows**（第 12 章）→ **容器**（第 13 章）→ **怎么保证质量**（第 14 章 Molecule）→ **分发方式**（第 15 章 Collections）→ **镜像构建**（第 16 章）→ **云基础设施**（第 17 章）。
> 复习时注意：**这些章的共同套路是"用 Ansible 管一样新东西"——先看连接方式/接口变了什么，再看模块命名与返回值**。

### 第 12 章 Managing Windows Hosts 管理 Windows 主机（p233）

> [!tip] 本章定位
> Ansible 常被叫做"**打了激素的 SSH 配置管理**"，历史上与 Unix/Linux 强绑定（从变量命名就能看出来：`ansible_ssh_host`、`ansible_ssh_connection`、`sudo`）。
> 支持 Windows 这种"陌生"操作系统要解决两件事：**① 怎么连上去**；**② 让内部命名更"操作系统无关"**（`ansible_ssh_host` → **`ansible_host`**，`sudo` → **`become`**）。

> [!note] 社区现状（作者诚实交代）
> **Windows 模块的贡献一直落后于 Linux 社区**。想用 Ansible 管 Windows，作者建议追 **Jordan Borean**（Ansible Core 团队的 Windows 专家）的博客——**本章用的 VirtualBox 镜像就是他做的**。

#### Connection to Windows 连接方式（p233）

> [!abstract] 关键设计决策（考点）
> 为了支持 Windows，Ansible **没有偏离"无 agent"路线**。作者评价："**引入一个监听网络的新 agent 就会引入新的攻击面**"，这是个好决定。
> 取而代之的是使用 Windows 内置的 **WinRM**（Windows Remote Management）——微软创建的、**基于 HTTPS 的 SOAP 协议**。

**第一个依赖**：在控制机的 virtualenv 里装 **WinRM Python 库**（**认证到 Active Directory 需要 Kerberos**）：

```
$ python3 -mvenv py3
source py3/bin/activate
pip3 install --upgrade pip
pip3 install wheel
pip3 install pywinrm[kerberos]
```

> [!warning] 默认连接是 SSH！
> Ansible 默认会尝试用 SSH 连远程机，所以**必须提前告诉它换连接机制**。

通常做法：**把所有 Windows 主机放进一个 inventory 组**（组名随意；作者在开发/生产两份 inventory 里用相同组名，开发环境用本章描述的 Vagrant/VirtualBox 环境对应的 `vagrant.ini`）：

```ini
[windows]
windows2022 ansible_host=127.0.0.1
```

然后给该组加连接变量。**如果有多套环境，连接变量应该写在各自的 inventory 里**，因为**证书校验之类的安全要求可能不同**：

```ini
[windows:vars]
ansible_user=vagrant
ansible_password=vagrant
ansible_connection=winrm
ansible_port=45986
ansible_winrm_server_cert_validation=ignore
ansible_winrm_scheme=https
ansible_become_method=runas
ansible_become_user=SYSTEM
```

| 变量 | 含义 |
|---|---|
| `ansible_connection: winrm` | 连接插件改为 WinRM |
| `ansible_port` | 端口（示例中 Vagrant 端口转发到 **45986**） |
| `ansible_winrm_server_cert_validation: ignore` | **忽略服务端证书校验** |
| `ansible_winrm_scheme: https` | 用 HTTPS |
| `ansible_become_method: runas` | Windows 上的提权方式是 **runas** |
| `ansible_become_user: SYSTEM` | 提权到 **SYSTEM** 账户 |

> [!note] 端口默认值
> 该 SOAP 协议基于 HTTP；**默认 Ansible 会尝试在 5986 端口建立 HTTPS 连接**，除非把 `ansible_port` 配成 **5985**（HTTP）。

#### PowerShell（p234）

Windows 上的 PowerShell 是构建在 **.NET** 之上的强命令行与脚本语言，提供本地与远程的完整管理访问。**Ansible 的 Windows 模块全部用 PowerShell 写成（即 PowerShell 脚本）**。

> [!info] PowerShell 开源
> **2016 年微软以 MIT 许可开源 PowerShell**；macOS / Ubuntu / CentOS 的新版源码与二进制包在 GitHub 上。**2022 年初的稳定版是 7.1.3**。
> **控制机上不需要安装 PowerShell**（作者特别强调）。

**版本要求**：远程机上**至少需要 PowerShell 3**（PowerShell 3 可用于 Windows 7 SP1 / Windows Server 2008 SP1 及之后）。查看版本，在 PowerShell 控制台里执行：

```
$PSVersionTable
```

> [!info] 建议复习原书图表：第 235 页 - 图 12-1 PowerShell version determination
> 一句话概括：**在 PowerShell 里跑 `$PSVersionTable` 看版本**。
> 核心结论是**版本必须 ≥ 3**；虽然 3 能用但有 bug，**若不得不用 3 请打齐微软最新补丁**。

Ansible 提供了一个脚本来简化 PowerShell 的安装、升级、配置。**开发环境这样没问题，生产环境你得自己加强安全性**。在你自己的 Windows 机器上运行 Example 12-1 即可就绪（**重复运行不会弄坏东西**；用本章附带的示例代码则不必跑）：

Example 12-1. Setting up Windows for Ansible

```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
$url = "https://gist.github.com/bbaassssiiee/9b4b4156cba717548650b0e115344337"
$file = "$env:temp\ConfigureRemotingForAnsible.ps1"
(New-Object -TypeName System.Net.WebClient).DownloadFile($url, $file)
powershell.exe -ExecutionPolicy ByPass -File $file
```

##### 测试连接（p236）

用 **`win_ping`** 做一次简单 ping。**和 Linux 上的 ping 一样，它不是 ICMP ping**，而是**测试能否建立 Ansible 连接**：

```
$ ansible windows -i inventory -m win_ping
```

证书无效时的报错（Example 12-2）：

```
$ ansible windows -i inventory -m win_ping
windows2022 | UNREACHABLE! => {
  "changed": false,
  "msg": "ssl: HTTPSConnectionPool(host='127.0.0.1', port=45986): Max
retries exceeded with url: /wsman (Caused by
SSLError(SSLCertVerificationError(1, '[SSL: CERTIFICATE_VERIFY_FAILED]
certificate verify failed: self signed certificate (_ssl.c:1131)')))",
  "unreachable": true
}
```

> [!warning] 两种修法，风险不同
> - **正确做法**：弄一张合法的公网 TLS/SSL 证书，或**为现有内部 CA 建立信任链**；
> - **权宜做法（风险自负）**：`ansible_winrm_server_cert_validation: ignore`。

连接成功的样子（Example 12-3）：

```
$ ansible -m win_ping -i hosts windows
windows2022 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

#### Windows Modules Windows 模块（p237）

开箱即用的 Windows 支持能干这些事：

| 能力 |
|---|
| 收集 Windows 主机的 facts |
| 安装/卸载 **MSI** |
| 启用/禁用 **Windows 功能** |
| 启动/停止/管理 **Windows 服务** |
| 创建与管理**本地用户和组** |
| 通过 **Chocolatey** 包管理器管理软件包 |
| 管理与安装 **Windows 更新** |
| 从远端站点**拉取文件** |
| **推送并执行**你写的任意 PowerShell 脚本 |

> [!note] 命名规则（考点）
> **Windows 模块都以 `win_` 为前缀**，**唯一例外是 `setup` 模块**——它在 Linux 和 Windows 上都通用。

创建一个目录的简单例子：

```yaml
 - name: Manage tools directory
   win_file:
     path: 'C:/Tools'
     state: directory
```

> 注意 Windows 路径用**正斜杠** `'C:/Tools'` 也能工作（避免 **YAML** 里的反斜杠转义麻烦）。

##### Our Java Development Machine 我们的 Java 开发机（p237）

现在有 Windows 机器了，写一个 playbook 演示 Windows 模块：配置成 **Java 编程**用的机器（不是最新版，重点是思路）。

**Chocolatey** 是 Windows 的开源包管理器，`choco` 命令能安装/更新很多在线包。Ansible 的 **`win_chocolatey`** 模块用法与 Linux 上的 `package` 模块相当，**额外能力是：Chocolatey 本身没装时它能帮你装上**：

```yaml
- name: Use Chocolatey
  win_chocolatey:
    name: "chocolatey"
    state: present
```

Example 12-4. Playbook for Windows：

```yaml
 ---
- name: Setup machine for Java development
  hosts: windows
  gather_facts: false
  vars:
  pre_tasks:
    - name: Verifying connectivity
      win_ping:
  roles:
    - role: win_config
      tags: config
    - role: win_choco
      tags: choco
    - role: win_vscode
      tags: vscode
    - role: java_developer
      tags: java
    - role: win_updates
      tags: updates
...
```

> [!note] 核心结论
> **这个 playbook 与 Linux 版本几乎没有区别**——这正是 Ansible 的价值：**跨平台只需换模块，playbook 结构不变**。

> [!tip] 跨操作系统 role 的常见套路
> 为多种操作系统建 role 时，`tasks/main.yml` 通常这样分发（**按 `ansible_facts.os_family` 判断**）：
> ```yaml
> ---
> # multi-platform tasks file
> - name: install software on Linux
>   include_tasks: linux.yml
>   when:
>     - ansible_facts.os_family != 'Windows'
>     - ansible_facts.os_family != 'Darwin'
>   tags:
>     - linux
> - name: install software on MacOS
>   include_tasks: macos.yml
>   when:
>     - ansible_facts.os_family == 'Darwin'
>   tags:
>     - mac
> - name: install software on Windows
>   include_tasks: windows.yml
>   when: ansible_facts.os_family == 'Windows'
>   tags:
>     - windows
> ...
> ```
> 这正是第 10 章"**动态 include**"（`include_tasks: "{{ ansible_os_family }}.yml"`）思路的显式展开版。

##### Adding a Local User 创建本地用户（p239）

在 Windows 上建用户和组。你可能会问：这不就是 **Active Directory** 该干的吗？但**能在云上任意地方跑 Windows 而不依赖目录服务**，对某些用例很有用。

Example 12-5. 管理 Windows 本地组与用户：

```yaml
- name: Ensure group developers
  win_group:
    name: developers
- name: Ensure ansible user exists
  win_user:
    name: ansible
    password: '%4UJ[nLbQz*:BJ%9gV|x'
    groups: developers
    password_expired: true
    groups_action: add
```

> [!warning] 两个默认值陷阱
> 1. **`password_expired: true`** 表示用户**下次登录必须改密码**；
> 2. **`win_user` 对 `groups` 的默认行为是 `replace`**：用户会**从它已加入的所有其他组中被移除**。示例里显式改成 **`groups_action: add`** 来避免误删（也可以**按用户覆盖**这个行为）。

> [!note] 生产化建议（作者自述）
> 真实项目里**用户和组应定义在 `group_vars` 里用字典循环创建，密码应是加密变量**；示例为了可读性保持简单。

##### Windows Features Windows 功能（p239）

Windows 的功能可以启用/禁用。在 PowerShell 里跑 **`Get-WindowsFeature`** 拿完整列表，把要移除的做成 `windows_features_remove` 列表：

```yaml
- name: Manage Features
  win_feature:
    name: "{{ item }}"
    state: absent
  loop: "{{ windows_features_remove }}"
- name: Manage IIS Web-Server with sub features and management tools
  win_feature:
    name: Web-Server
    state: present
    include_sub_features: true
    include_management_tools: true
  register: win_iis_feature
- name: Reboot if installing Web-Server feature requires it
  win_reboot:
  when: win_iis_feature.reboot_required
```

> [!note] 考点
> **Windows 经常需要重启，`win_feature` 有一个专门的返回值 `reboot_required`**；配合 **`win_reboot`** 模块即可条件重启。这是"**声明式模块 + 返回值驱动后续动作**"的又一次体现。

##### Installing Software with Chocolatey 用 Chocolatey 装软件（p240）

为了能维护已装软件，建两个列表，然后写进 role 的 `tasks/main.yml`：

```yaml
- name: Use Chocolatey
  win_chocolatey:
    name: "chocolatey"
    state: present
- name: Ensure absense of some packages
  win_chocolatey:
    name: "{{ uninstall_choco_packages }}"
    state: absent
    force: true
- name: Ensure other packages are present
  win_chocolatey:
    name: "{{ install_choco_packages }}"
    state: present
```

小包没问题，但**网络有时不靠谱**。为了让 VS Code 的安装更健壮，加了 **`win_stat` 检查 + 重试**：

```yaml
- name: Check for vscode
  win_stat:
    path: 'C:\Program Files\Microsoft VS Code\Code.exe'
  register: vscode
- name: Install VSCode
  when: not vscode.stat.exists|bool
  win_chocolatey:
    name: "{{ vscode_distribution }}"
    state: present
  register: download_vscode
  until: download_vscode is succeeded
  retries: 10
  delay: 2
- name: Install vscode extensions
  win_chocolatey:
    name: "{{ item }}"
    state: present
  with_items: "{{ vscode_extensions }}"
  retries: 10
  delay: 2
```

> [!note] 三处技巧
> 1. **`win_stat` + `vscode.stat.exists|bool`** —— 先探测是否已安装，实现幂等；
> 2. **`until ... is succeeded` + `retries: 10` + `delay: 2`** —— 第 10 章的重试三件套在 Windows 上同样适用；
> 3. 注意这里用的是 **`is succeeded`**（第 10 章 Table 10-1 里叫 `success`），而第 10 章示例写的是 `is success`——**两种写法在原文中交替出现**。

> [!warning] 原文不一致
> 最后一个任务 `Install vscode extensions` 上写了 `retries` / `delay`，但**没有 `until`**——单独使用 `retries`/`delay` 是**无效**的（它们只在有 `until` 时生效）。这应是示例的疏漏。

##### Configuration of Java Java 配置（p241）

```yaml
- name: Install Java8
  win_chocolatey:
    name: "{{ jdk_package }}"
    state: present
- name: Set Java_home
  win_environment:
    state: present
    name: JAVA_HOME
    value: "{{ win_java_home }}"
    level: machine
- name: Add Java to path
  win_path:
    elements:
      - "{{ win_java_path }}"
```

> **要点：在 Windows 上也能配置环境变量（`win_environment`）和 PATH（`win_path`）。**
> `win_environment` 的 **`level: machine`** 表示**机器级**（而非用户级）环境变量。

##### Updating Windows 更新 Windows（p241）

管理员的日常烦恼之一：装安全更新。**重要、必要但无聊**，而且**更新出问题时麻烦很大**。作者建议：**在操作系统设置里关闭自动安装安全更新，先测试，再上生产**。

Example 12-6. Windows updates：

```yaml
- name: Install critical and security updates
  win_updates:
    category_names:
      - CriticalUpdates
      - SecurityUpdates
    state: installed
  register: update_result
- name: Reboot if required
  win_reboot:
  when: update_result.reboot_required
```

（原文提到"最后它会通知所有用户在系统关闭前登出"，但**示例里并未给出对应任务**——属正文与示例不匹配的缺失内容。）

#### Conclusion 小结（p242）

**微软的 WinRM 工作得不错，尽管执行速度不如 SSH**。Windows 模块**很好用，且与其他模块没有割裂感**；**围绕它们的社区仍然较小**。尽管如此，**Ansible 仍是跨操作系统编排 IT 的最简单工具**。

> [!question] 第 12 章自测
> 1. Ansible 为什么**不给 Windows 加 agent**？WinRM 是什么协议（基于什么、谁创建的）？
> 2. 控制机上要装什么 Python 库？什么时候还需要 Kerberos？
> 3. 为什么"必须提前告诉 Ansible 换连接机制"？默认的 HTTPS/HTTP 端口各是多少？
> 4. `ansible_become_method` / `ansible_become_user` 在 Windows 上典型值是什么？
> 5. WinRM 与 SSH 在"变量命名历史"上留下了哪些痕迹（举两个改名例子）？
> 6. PowerShell 的最低版本要求？怎么查看版本？**控制机需要装 PowerShell 吗**？
> 7. `win_ping` 是 ICMP ping 吗？证书校验失败的两种处理方式与风险？
> 8. Windows 模块的命名前缀规则是什么？**唯一的例外**是哪个模块？
> 9. `win_chocolatey` 相比 Linux 的 `package` 模块多出什么能力？
> 10. 跨操作系统 role 的 `tasks/main.yml` 通常怎么按 `os_family` 分发？
> 11. `win_user` 的 `groups` 默认行为是什么危险行为？怎么改成 `add`？
> 12. `win_feature` 的 `reboot_required` 返回值怎么配合 `win_reboot` 使用？
> 13. VS Code 安装示例里用到了哪三个健壮性技巧？
> 14. `win_environment` 的 `level: machine` 是什么意思？配 PATH 用哪个模块？
> 15. 作者对 Windows 更新的建议是什么？`win_updates` 的 `category_names` 示例写了哪两类？

### 第 13 章 Ansible and Containers Ansible 与容器（p243）

> [!tip] 本章定位
> Docker 自 2013 年问世便席卷 IT 界。本章讲 **Ansible 与容器镜像的关系**。
> 样例应用从 Mezzanine 换成 **Ghost**（开源博客平台，类 WordPress，官方提供 Docker 容器）。
> 本章覆盖：① **本地跑一个 Ghost 容器**；② **用 NGINX 容器做带 SSL 的前端**；③ **把自定义 NGINX 镜像推到 registry**；④ **把 Ghost + NGINX 部署到远程机器**。

#### What Is a Container? 什么是容器（p243）

| 对比 | 硬件虚拟化（hypervisor） | 操作系统虚拟化（容器） |
|---|---|---|
| 虚拟化对象 | **整台物理机**：虚拟 CPU、内存、磁盘、网卡 | **由操作系统隔离** guest 进程 |
| 内核 | guest 可以有**完全不同的操作系统**（如 RHEL 主机里跑 Windows Server 2016） | **guest 进程与主机跑在同一个内核上** |
| 能否挂起/恢复 | 可以（像物理机一样） | 通常不 |
| 开销 | **需要额外开销**来虚拟化硬件 | **开销低得多**（只跑一个操作系统） |
| 启动速度 | 慢 | **快得多** |

> [!note] 核心结论
> 容器化是虚拟化的一种形式：guest 进程**看不到**宿主操作系统，**不能直接访问物理资源**，即便给它们"看起来有 root 权限"的假象。
> 跑 Linux 容器程序（如 Docker）时，**guest 进程也必须是 Linux 程序**。

**Docker, Inc.（公司）不只创造了容器**，还创造了另外两样核心东西：**镜像格式** 与 **Docker API**。类比：**容器之于 Docker，就像虚拟机之于 VMWare / VirtualBox 这样的 hypervisor**。

##### 容器镜像 vs 虚拟机镜像（p243）

容器镜像 = **一个装好操作系统的文件系统 + 元数据**。与虚拟机镜像的一个重大差别：**容器镜像是分层（layered）的。**

> [!abstract] 分层为什么重要
> 创建新镜像 = 在已有镜像上增删改文件；**新镜像只保存"指向原镜像的引用 + 两层之间的文件系统差异"**。
> 于是**镜像更小、在互联网上传输更快**。

Docker 项目托管了一个公开镜像 **registry（仓库）**——**Docker Hub**；还提供**远程 API** 供第三方工具交互。**Ansible 的 `docker_*` 模块正是通过 Docker 远程 API 工作的**：**OS、容器运行时、工具、registry、容器，整个软件生命周期都能用 Ansible 管**。

#### Kubernetes（p244）

> [!note] 考点：Ansible 与 K8s 的关系定位
> **跑在 Kubernetes 上的容器，通常不是从控制主机用 Ansible 编排的**（尽管 **`k8s` 模块**可以做到）。
> **Kubernetes Operator SDK** 提供另外三种管理 K8s 资源的方式：**Go Operators、Helm Charts、Ansible Operators**。社区里**最流行的是 Helm Charts**。
> 本书不深入 K8s + Ansible；延伸阅读：**Jeff Geerling** 正在写《Ansible for Kubernetes》；**《Kubernetes Operators》（Jason Dobies & Joshua Wood，O'Reilly）》**深入讲 operator。

**想找公有云试容器**：Red Hat 运营基于 OpenShift 的 **OpenShift Online**；Google 提供 **GKE** 试用；两者都开源，自建硬件时可自行部署 **OpenShift 或 Kubernetes**（其他平台可用 **Kubespray**）。

> [!tip] 作者的冷静判断
> **严肃的生产系统常常是 Kubernetes + 裸机/虚拟机混合**（存储或特定软件跑在 K8s 外）。
> 在这种基础设施里，**Ansible 的价值是用一门通用语言把各块"粘"起来**。

#### Docker Application Life Cycle 容器应用生命周期（p245）

典型生命周期五步：

1. 从 registry **拉取基础镜像**；
2. 在本地机器上**定制镜像**；
3. 从本地**推送镜像**到 registry；
4. 在远程主机上从 registry **拉取镜像**；
5. 在远程主机上**运行容器**，启动时**传入配置信息**。

镜像通常在**本地机器**或**支持构建镜像的 CI 系统**（如 GitLab、Jenkins）上创建；创建好后要存到一个方便远程主机下载的地方。

##### Registries 镜像仓库（p245）

| Registry | 说明 |
|---|---|
| **Docker Hub** | Docker 项目运营，可托管**公开和私有**镜像；`docker` CLI 内建 push/pull 支持 |
| **Quay** | Red Hat 运营 |
| **Sonatype Nexus** | 可在**本地（on-premises）**自建 |
| 公有云厂商 | 也能为你的组织托管**私有 registry** |

> [!note] 省一步的技巧
> **如果运行容器时镜像不在主机上，Docker 会自动从 registry 拉取**，所以**不需要显式执行 pull 命令**。

#### Ansible and Docker（p246）

用 Ansible 创建镜像并在远程主机起容器时，生命周期变成：

1. 写**创建镜像**的 playbook；
2. 在本地跑 playbook **创建镜像**；
3. 从本地**推送镜像**到 registry；
4. 写 playbook **拉取镜像到远程主机并运行**（传入配置）；
5. 跑 playbook **启动容器**。

##### Connecting to the Docker Daemon 连接 Docker 守护进程（p246）

**所有 Ansible Docker 模块都与 Docker daemon 通信。** 在 Linux 上、或用 **Docker Desktop** 的 macOS 上，**无需额外参数**即可工作。

若用 macOS 的 **Boot2Docker / Docker Machine**，或**执行模块的机器 ≠ 跑 Docker daemon 的机器**，就需要额外传信息。Table 13-1（**既可作模块参数，也可作环境变量**）：

| Module argument | Environment variable | Default |
|---|---|---|
| `docker_host` | `DOCKER_HOST` | `unix://var/run/docker.sock` |
| `tls_hostname` | `DOCKER_TLS_HOSTNAME` | `localhost` |
| `api_version` | `DOCKER_API_VERSION` | `auto` |
| `cert_path` | `DOCKER_CERT_PATH` | (None) |
| `ssl_version` | `DOCKER_SSL_VERSION` | (None) |
| `tls` | `DOCKER_TLS` | `no` |
| `tls_verify` | `DOCKER_TLS_VERIFY` | `no` |
| `timeout` | `DOCKER_TIMEOUT` | `60`（秒） |

#### Running a Docker Container on Our Local Machine 本地跑容器（p247）

**`docker_container`** 模块启动/停止容器，实现了 `docker run` / `kill` / `rm` 等命令的部分功能。

一条 ad hoc 命令即可从 registry 下载 Ghost 镜像并在本地运行（**容器端口 2368 → 本机 8000**）：

```
$ ansible localhost -m docker_container -a "name=test-ghost image=ghost \
  ports=8000:2368"
```

（第一次运行可能要几分钟下载镜像。）成功后：

```
  $ docker ps --format "table {{.ID }} {{.Image}} {{.Ports}}"
  CONTAINER ID IMAGE PORTS
  ff728315015e ghost 0.0.0.0:8000->2368/tcp
```

停止并删除容器：

```
$ ansible localhost -m docker_container -a "name=test-ghost state=absent"
```

> [!tip] 模块覆盖度
> **凡是能用 `docker` 命令行传的参数，多半能在 `docker_container` 模块上找到等价项。**

##### Building an Image from a Dockerfile 从 Dockerfile 构建镜像（p247）

官方推荐的建镜像方式是写 **Dockerfile**（类似 shell 脚本的文本文件）。

Ghost 官方镜像本身够用，但**要保证访问安全，就得在前面放一台配好 TLS 的 web 服务器**。NGINX 有官方镜像，但需要配置成 Ghost 的前端并启用 TLS（就像第 7 章对 Mezzanine 做的那样）。

Example 13-1. `Dockerfile`：

```dockerfile
FROM nginx
RUN rm /etc/nginx/conf.d/default.conf
COPY ghost.conf /etc/nginx/conf.d/ghost.conf
```

Example 13-2. `ghost.conf`：

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name _;
    return 301 https://$host$request_uri;
}
server {
    listen 443 ssl;
    client_max_body_size 10M;
    keepalive_timeout    15;
    ssl_certificate      /certs/nginx.crt;
    ssl_certificate_key  /certs/nginx.key;
    ssl_session_cache    shared:SSL:10m;
    ssl_session_timeout  10m;
    ssl_protocols TLSv1.3;
    ssl_ciphers EECDH+AESGCM:EDH+AESGCM;
    ssl_prefer_server_ciphers on;
    location / {
        proxy_pass          http://ghost:2368;
        proxy_set_header    X-Real-IP $remote_addr;
        proxy_set_header    Host      $http_host;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

> [!note] 与第 7 章 Mezzanine 配置的两处差异（对比记忆）
> 1. **通信方式**：这里 NGINX 通过 **TCP socket（端口 2368）** 连 Ghost；Mezzanine 用的是 **Unix domain socket**；
> 2. **TLS 文件路径**：这里是 **`/certs`**。
> 
> [!warning] 部署前提（硬约束）
> 该配置假设 **NGINX 能通过主机名 `ghost` 访问到 Ghost 服务**。部署时必须确保这一点成立，否则 NGINX 容器**连不上** Ghost 容器。（这正是后面要用 Docker 网络的原因。）

构建镜像的任务（假设 Dockerfile 与 nginx 配置放在 `nginx` 目录下）：

```yaml
- name: Create Nginx image
  docker_image:
    build:
      path: ./nginx
    source: build
    name: ansiblebook/nginx-ghost
    state: present
    force_source: "{{ force_source | default(false) }}"
    tag:  "{{ tag | default('latest') }}"
```

确认：

```
$ docker images
REPOSITORY                     TAG        IMAGE ID       CREATED         SIZE
ansiblebook/nginx-ghost        latest     e8d39f3e9e57   6 minutes ago   133MB
ghost                          latest     e8bc5f42fe28   3 days ago      450MB
nginx                          latest     87a94228f133   3 weeks ago     133MB
```

> [!warning] 易错点：改了 Dockerfile 却不重建
> **若同名镜像已存在，调用 `docker_image` 构建镜像不会有任何效果**，即使你改了 Dockerfile。
> 两种解法：
> | 方法 | 命令 | 评价 |
> |---|---|---|
> | 强制重建 | `ansible-playbook build.yml -e force_source=true` | 简单粗暴 |
> | **打版本 tag** | `ansible-playbook build.yml -e tag=v2` | **作者推荐**：每次构建递增版本号，模块会自然构建新镜像，无需 force |
> 
> **`latest` 是默认 tag，但对具体版本管理没什么用。**

##### Pushing Our Image to the Docker Registry 推送镜像（p249）

Example 13-3. `publish.yml`（**推送前必须先 `docker_login` 登录 registry**；`docker_login` 与 `docker_image` 都**默认用 Docker Hub**）：

```yaml
---
- name: Publish image to docker hub
  hosts: localhost
  gather_facts: false
  vars_prompt:
    - name: username
      prompt: Enter Docker Registry username
    - name: password
      prompt: Enter Docker Registry password
      private: true
  tasks:
    - name: Authenticate with repository
      docker_login:
        username: "{{ username }}"
        password: "{{ password }}"
      tags:
        - login
    - name: Push image up
      docker_image:
        name: "ansiblebook/nginx-ghost"
        push: true
        source: local
        state: present
      tags:
        - push
```

> [!note] `vars_prompt` 复习
> `private: true` 表示**输入时不回显**（适合密码）。这是把凭据"不落盘"地传进 playbook 的标准方式（对比第 10 章的 **ansible-vault**）。

换用别的 registry（Example 13-4，registry 在 `https://reg.example.com`）：给 `docker_login` 加 **`registry_url`**，并**给镜像名加上 registry 主机名（及非标准端口）前缀**：

```yaml
  tasks:
    - name: Authenticate with repository
      docker_login:
        registry_url: https://reg.example.com
        username: "{{ username }}"
        password: "{{ password }}"
      tags:
        - login
    - name: Push image up
      docker_image:
        name: reg.example.com/ansiblebook/nginx-ghost
        push: true
        source: local
        state: present
      tags:
        - push
```

> **注意：构建镜像的 playbook 也要跟着改镜像名**（`reg.example.com/ansiblebook/nginx-ghost`）。

#### Orchestrating Multiple Containers on Our Local Machine 本地编排多容器（p250）

常见情形：跑多个容器并把它们**接起来**。开发时全跑在本地；生产时通常分布在不同机器上（**应用常部署到 Kubernetes 集群，数据库常跑在专用机器**）。

本地开发（所有容器在同一台机器）用 **Docker Compose** 更简单；Ansible 用 **`docker_compose` 模块**控制它（把服务 bring up / down）。

Example 13-5. `docker-compose.yml`（假设有存放 TLS 证书文件的目录）：

```yaml
version: '2'
services:
  nginx:
    image: ansiblebook/nginx-ghost
    ports:
      - "8000:80"
      - "8443:443"
    volumes:
      - ${PWD}/certs:/certs
    links:
      - ghost
  ghost:
    image: ghost
```

Example 13-6. `ghost.yml`（建自定义 NGINX 镜像 → 生成自签证书 → 起服务）：

```yaml
---
- name: Run Ghost locally
  hosts: localhost
  gather_facts: false
  tasks:
    - name: Create Nginx image
      docker_image:
        build:
          path: ./nginx
        source: build
        name: bbaassssiiee/nginx-ghost
        state: present
        force_source: "{{ force_source | default(false) }}"
        tag: "{{ tag | default('v1') }}"
        
    - name: Create certs
      command: >
        openssl req -new -x509 -nodes
        -out certs/nginx.crt -keyout certs/nginx.key
        -subj '/CN=localhost' -days 365
      args:
        creates: certs/nginx.crt
    - name: Bring up services
      docker_compose:
        project_src: .
        state: present
...
```

> [!note] `command` + `args.creates` 是手工实现**幂等性**的经典写法：**证书文件已存在就跳过**。

> [!warning] 原文示例不一致（两处）
> 1. **镜像名/前缀**：Example 13-3/13-5 用 **`ansiblebook/nginx-ghost`**（默认 tag `latest`），Example 13-6 用 **`bbaassssiiee/nginx-ghost`**（默认 tag `v1`）；
> 2. 正文说"把 Dockerfile 和 **nginx.conf** 文件放在名为 `nginx` 的目录里"，但 Example 13-1/13-2 里那个配置文件实际叫 **`ghost.conf`**。

> [!tip] 作者对 `docker_compose` 的定位
> **它是给应用开发者用的模块**；一旦应用成熟到要上生产，**运行时需求往往会把你推向 Kubernetes**。

##### Querying Local Images 查询本地镜像（p252）

**`docker_image_info`** 模块可以查询本地镜像的**元数据**。Example 13-7. `image-info.yml`（查 Ghost 镜像暴露的端口和卷）：

```yaml
---
- name: Get exposed ports and volumes
  hosts: localhost
  gather_facts: false
  vars:
    image: ghost
  tasks:
    - name: Get image info
      docker_image_info:
        name: ghost
      register: ghost
    - name: Extract ports
      set_fact:
        ports: "{{ ghost.images[0].Config.ExposedPorts.keys() }}"
    - name: We expect only one port to be exposed
      assert:
        that: "ports|length == 1"
    - name: Output exposed port
      debug:
        msg: "Exposed port: {{ ports[0] }}"
    - name: Extract volumes
      set_fact:
        volumes: "{{ ghost.images[0].Config.Volumes.keys() }}"
        
    - name: Output volumes
      debug:
        msg: "Volume: {{ item }}"
      with_items: "{{ volumes }}"
...
```

输出：

```
$ ansible-playbook image-info.yml
PLAY [Get exposed ports and volumes] *******************************************
TASK [Get image info] **********************************************************
ok: [localhost]
TASK [Extract ports] ***********************************************************
ok: [localhost]
TASK [We expect only one port to be exposed] ***********************************
ok: [localhost] ==> {
    "changed": false,
    "msg": "All assertions passed"
}
TASK [Output exposed port] *****************************************************
ok: [localhost] ==> {
    "msg": "Exposed port: 2368/tcp"
}
TASK [Extract volumes] *********************************************************
ok: [localhost]
TASK [Output volumes] **********************************************************
ok: [localhost] => (item=/var/lib/ghost/content) => {
    "msg": "Volume: /var/lib/ghost/content"
}
```

> [!note] 三个复用点
> 1. **`register` + `set_fact` 抽取深层字段**：`ghost.images[0].Config.ExposedPorts.keys()`；
> 2. **`assert` + `ports|length == 1`**：把"假设"变成**可失败的断言**（第 8 章的 `assert` 模块）；
> 3. **用 `docker_image_info` 记录镜像的重要细节**——把镜像元数据当作事实来源。

#### Deploying the Dockerized Application 部署容器化应用（p253）

Ghost 默认用 **SQLite**；本章部署改用 **MySQL**。

用 **Vagrant** 起两台机器：

| 机器 | 角色 |
|---|---|
| **ghost** | 跑 Docker，运行 Ghost + NGINX 容器 |
| **mysql** | 跑 MySQL 服务器，作为 Ghost 数据的持久存储 |

假设以下变量定义在 frontend/backend 机器都可见的地方（如 `group_vars/all`）：

```yaml
database_name=ghost
database_user=ghost
database_password=mysupersecretpassword
```

##### Provisioning MySQL 配置 MySQL 机器（p253）

Example 13-8. MySQL provisioning：

```yaml
- name: Provision database machine
  hosts: mysql
  become: true
  gather_facts: false
  tasks:
    - name: Install packages for mysql
      apt:
        update_cache: true
        cache_valid_time: 3600
        name:
          - mysql-server
          - python3-pip
        state: present
    - name: Install requirements
      pip:
        name: PyMySQL
        state: present
        executable: /usr/bin/pip3
```

> [!note] 为什么还要装 PyMySQL？
> **`mysql_db` / `mysql_user` 模块在远程机上执行，需要 Python 的 MySQL 驱动**。这再次印证第 1 章的结论：**"远程主机要有 Python"**，模块依赖的库得自己装。

##### Deploying the Ghost Database 部署 Ghost 数据库（p254）

Example 13-9：要让数据库用户**能从别的机器连过来**，必须①**改 MySQL 的 bind-address 让它监听网络**，②**用 **handler** 重启 MySQL**（只在配置真的变了才重启）：

```yaml
- name: Deploy database
  hosts: database
  become: true
  gather_facts: false
  handlers:
    - name: Restart Mysql
      systemd:
        name: mysql
        state: restarted
  tasks:
    - name: Listen
      lineinfile:
        path: /etc/mysql/mysql.conf.d/mysqld.cnf
        regexp: '^bind-address'
        line: 'bind-address           = 0.0.0.0'
        state: present
      notify: Restart Mysql
    - name: Create database
      mysql_db:
        name: "{{ database_name }}"
        state: present
        login_unix_socket: /var/run/mysqld/mysqld.sock
 
   - name: Create database user
      mysql_user:
        name: "{{ database_user }}"
        password: "{{ database_password }}"
        priv: '{{ database_name }}.*:ALL'
        host: '%'
        state: present
        login_unix_socket: /var/run/mysqld/mysqld.sock
```

> [!warning] 安全提示（作者自己承认）
> **`bind-address = 0.0.0.0` + `host: '%'`（用户可从任意机器连接）并不是最安全的设置。**
> 
> [!warning] 原文不一致
> Example 13-8 的 `hosts:` 是 **`mysql`**，Example 13-9 却是 **`database`**；后文 Example 13-10 又用 `groups['database'][0]` 取数据库主机。
> **按后文推断，组名应为 `database`**（Example 13-8 的 `mysql` 是笔误）。照抄时需统一。

##### Frontend 前端（p255）

前端更复杂：两个容器要**接起来**，还要把配置传给 Ghost 容器让它能访问 MySQL。

做法：用 **Docker 网络**——**建一个自定义 Docker 网络并把容器挂上去，容器之间可以用容器名当主机名互相访问**。

```yaml
- name: Create network
  docker_network:
    name: "{{ net_name }}"
```

> [!note] 为什么用变量存网络名？
> 因为**每个要起的容器都要引用它**。

Example 13-10. Deploy Ghost（play 开头）：

```yaml
- name: Deploy Ghost
  hosts: ghost
  become: true
  gather_facts: false
  vars:
    url: "https://{{ inventory_hostname }}"
    database_host: "{{ groups['database'][0] }}"
    data_dir: /data/ghostdata
    certs_dir: /data/certs
    net_name: ghostnet
  tasks:
    - name: Create network
      docker_network:
        name: "{{ net_name }}"
```

> [!note] 魔法变量复习
> **`groups['database'][0]`** —— 取 `database` 组的**第一台**主机。本 playbook 假设该组**只有一台主机**。（`groups` 见第 5 章 Table 5-1。）

##### Frontend: Ghost（p256）

要配置 Ghost 连 MySQL、并以**生产模式**运行（把 production 标志传给 `npm start`）。配置通过**环境变量**传进容器；同时希望它产生的**持久化文件写到挂载卷**上。

Example 13-11. Ghost container：

```yaml
- name: Create ghostdata directory
  file:
    path: "{{ data_dir }}"
    state: directory
    mode: '0750'
- name: Start ghost container
  docker_container:
    name: ghost
    image: ghost
    container_default_behavior: compatibility
    network_mode: host
    networks:
      - name: "{{ net_name }}"
    volumes:
      - "{{ data_dir }}:/var/lib/ghost/content"
    env:
      database__client: mysql
      database__connection__host: "{{ database_host }}"
      database__connection__user: "{{ database_user }}"
      database__connection__password: "{{ database_password }}"
      database__connection__database: "{{ database_name }}"
      url: "https://{{ inventory_hostname }}"
      NODE_ENV: production
```

> [!note] 要点
> - **不用发布（publish）任何端口**，因为**只有 NGINX 容器会与 Ghost 容器通信**；
> - 环境变量用 Ghost 的**双下划线嵌套命名**（`database__connection__host`）；
> - 卷挂载 `{{ data_dir }}:/var/lib/ghost/content` —— 与 Example 13-7 查出来的 Volume 路径一致。

> [!warning] 原文可疑之处
> Example 13-11 同时写了 **`network_mode: host`** 和 **`networks:`（挂到 ghostnet）**——这两者在语义上是**冲突的**（`host` 网络模式意味着容器直接用宿主机网络栈，不会再挂到自定义网络）。后文 Example 13-12 的 NGINX 容器用的是 `network_mode: "{{ net_name }}"` + `networks`，看起来更合理。**照抄时请只用 `networks`。**

##### Frontend: NGINX（p257）

NGINX 容器的配置**在建镜像时就硬编码进去了**（连 `ghost:2368`）。部署时**只需把 TLS 证书拷进去**。同样用自签证书（Example 13-12）：

```yaml
- name: Create certs directory
  file:
    path: "{{ certs_dir }}"
    state: directory
    mode: '0750'
- name: Generate tls certs
  command: >
    openssl req -new -x509 -nodes
    -out "{{ certs_dir }}/nginx.crt"
    -keyout "{{ certs_dir }}/nginx.key"
    -subj "/CN={{ ansible_host }}" -days 90
  args:
    creates: certs/nginx.crt
- name: Start nginx container
  docker_container:
    name: nginx_ghost
    image: bbaassssiiee/nginx-ghost
    container_default_behavior: compatibility
    network_mode: "{{ net_name }}"
    networks:
      - name: "{{ net_name }}"
    pull: true
    ports:
      - "0.0.0.0:80:80"
      - "0.0.0.0:443:443"
    volumes:
      - "{{ certs_dir }}:/certs"
```

> [!warning] 两处要注意
> 1. **自签证书只在内部网络开发时短期使用**。一旦有别人依赖这个 web 服务，**就去拿一张 CA 签发的证书**；
> 2. **`args.creates` 写的是 `certs/nginx.crt`，但证书实际生成到 `{{ certs_dir }}/nginx.crt`（`/data/certs/nginx.crt`）**——路径不一致，会导致幂等判断失效（这应是示例 bug）。

##### Cleaning Out Containers 清理容器（p257）

开发/测试部署脚本时，能一键停删容器很方便。Example 13-13. Container cleanup：

```yaml
---
- name: Remove all Ghost containers and networks
  hosts: ghost
  become: true
  gather_facts: false
  tasks:
    - name: Remove containers
      docker_container:
        name: "{{ item }}"
        state: absent
        container_default_behavior: compatibility
      loop:
        - nginx_ghost
        - ghost
    - name: Remove network
      docker_network:
        name: ghostnet
        state: absent
```

> **`docker_container` 还有一个 `cleanup` 布尔参数，保证容器在每次运行后被移除。**

#### Conclusion 小结（p258）

Docker 已证明它有持久力。本章讲了**如何用 Ansible 模块管理容器镜像、容器和网络**。

> [!question] 第 13 章自测
> 1. 硬件虚拟化 vs 操作系统虚拟化：内核、开销、启动速度、能否跨 OS 各有什么差别？
> 2. Docker, Inc. 除了容器还创造了哪两样东西？"容器之于 Docker"的类比是什么？
> 3. 容器镜像为什么比虚拟机镜像小？**分层的机制**是什么？
> 4. Ansible 的 `docker_*` 模块通过什么与 Docker 交互？容器应用的五步生命周期是什么？
> 5. 跑容器时镜像不在本地会怎样？常见的 registry 有哪几个？
> 6. 用 Ansible 管容器时的五步（与纯 Docker 的差别在哪）？
> 7. Table 13-1 里 `docker_host` / `api_version` / `timeout` 的默认值分别是什么？参数与环境变量两种写法各是什么？
> 8. `docker_image` 构建镜像时**同名镜像已存在会怎样**？作者推荐的解决办法是什么（为什么不推荐 `force_source`）？
> 9. 换私有 registry 时要改哪两处？
> 10. `docker_compose` 模块的定位？作者对它和 Kubernetes 的关系怎么看？
> 11. 如何用 `docker_image_info` + `set_fact` + `assert` 验证镜像元数据？
> 12. 为什么 provision MySQL 时还要装 `PyMySQL`？这印证了 Ansible 的什么前提？
> 13. 让 MySQL 接受远程连接要改什么？为什么用 handler 重启？作者自己说这个配置有什么问题？
> 14. Docker 网络解决什么问题？容器之间如何互相寻址？
> 15. Ghost 容器的数据库配置是怎么传进去的（命名风格）？为什么它不需要 publish 端口？
> 16. NGINX 容器为什么需要 `pull: true` 和证书挂载？自签证书的使用边界是什么？

### 第 14 章 Quality Assurance with Molecule 用 Molecule 做质量保障（p259）

> [!tip] 本章定位
> **要开发 role，就需要测试基础设施。用一次性的 Docker 容器来测多种 Linux 发行版/版本是天作之合**——不碰别人在用的机器。
> **Molecule 是一个用于 Ansible role 的 [[Python]] 测试框架**：可测多实例、多操作系统、多发行版，可用多个测试框架和任意多个测试场景。
> 它就是第 6-9 章那条 Mezzanine 主线的延续：**写完 role → 用 Molecule 保证它真的对、真的幂等**。

**可扩展性**：Molecule 通过一类叫 **driver（驱动）** 的插件支持各种虚拟化平台。**driver 就是一个用来管理测试主机（创建与销毁）的 Python 库**。

> [!note] 项目背景
> 2015 年由 **@retr0h** 在 GitHub 上开源，现由 **Ansible by Red Hat 项目下的社区维护**。
> Molecule 推崇一种能产出"**风格一致、写得漂亮、易读易维护**"的 role 的开发方式。

#### Installation and Setup 安装与配置（p259）

| 依赖 | 要求 |
|---|---|
| **Python** | **3.6 或以上** |
| **Ansible** | **2.8 或以上** |

> [!warning] 一个重要的依赖设计
> **Ansible 不是 Molecule 的直接依赖——它是作为命令行工具被调用的**（`Ansible is not a direct dependency but is called as a command-line tool`）。

按操作系统装系统包：

```
# Red Hat
# yum install -y gcc python3-pip python3-devel openssl-devel python3-libselinux
# Ubuntu
# apt install -y python3-pip libssl-dev
```

然后用 pip 装 Molecule。**强烈建议装在 Python 虚拟环境里**——**把 Molecule 及依赖与系统 Python 包隔离，能省下大量处理 Python 打包问题的时间和精力**。

#### Configuring Molecule Drivers 配置 driver（p282）

**Molecule 自带只有一个 driver：`delegated`。** 想让 Molecule 在容器 / hypervisor / 云里管理实例，**就要额外装 driver 插件及其依赖**（有些 driver 插件依赖 `pyyaml>=5.1,<6`）。

driver 用 pip 装；**Ansible 侧的依赖如今打包成 Collections**（下一章详述）：

```
$ ansible-galaxy collection install <collection_name>
```

> Molecule 可以针对特定云环境扩展，从而**创建临时的（ephemeral）测试基础设施**。

Table 14-1. Molecule drivers（按原文重建；**PDF 抽取时列对齐有错乱，见下方说明**）：

| Driver plug-in | 公有云 | 私有云 | 容器 | Python 依赖 | Ansible collection |
|---|---|---|---|---|---|
| `molecule-alicloud` | √ | | | | `ansible_alicloud`、`ansible_alicloud_module_utils` |
| `molecule-azure` | √ | | | | |
| `molecule-containers` | | | √ | `molecule-docker`（存疑，见下） | |
| `molecule-docker` | | | √ | `docker` | `community.docker` |
| `molecule-digitalocean` | √ | | | | |
| `molecule-ec2` | √ | | | `boto3` | |
| `molecule-gce` | √ | | | `google.cloud` | `community.crypto` |
| `molecule-hetznercloud` | √ | | | | |
| `molecule-libvirt` | | | | | |
| `molecule-linode` | | | | | |
| `molecule-lxd` | | | √ | | |
| `molecule-openstack` | | √ | | `openstacksdk` | |
| `molecule-podman` | | | √ | | `containers.podman` |
| `molecule-vagrant` | | | | `python-vagrant` | |
| `molecule-vmware` | | √ | | `pyvmomi` | |

> [!warning] 原文表格存疑处
> 1. **`molecule-containers`** 那一行的 Python 依赖列在抽取文本里落在 `molecule-docker` 上——**可能表示它依赖 `molecule-docker`，也可能是列错位**。使用时以官方文档为准；
> 2. **`molecule-libvirt` / `molecule-linode`** 两行在原文里**所有列都为空**（未填依赖）。
> 
> 另注：几个 driver 插件依赖 **`pyyaml>=5.1,<6`**。

#### Creating an Ansible Role 创建 role（p283）

```
$ ansible-galaxy role init my_role
```

生成的目录树：

```
my_role/
├── README.md
├── defaults
│   └── main.yml
├── files
├── handlers
│   └── main.yml
├── meta
│   └── main.yml
├── tasks
│   └── main.yml
├── templates
├── tests
│   ├── inventory
│   └── test.yml
└── vars
    └── main.yml
```

给已有 role 初始化 Molecule、或新增一个场景：

```
$ molecule init scenario -r <role_name> --driver-name docker s_name
```

**`molecule init` 在 `ansible-galaxy role init` 的基础上多建了测试用的目录树**。快速开始：

```
$ molecule init role my_new_role --driver-name docker
```

生成：

```
├── README.md
├── defaults
│   └── main.yml
├── files
├── handlers
│   └── main.yml
├── meta
│   └── main.yml
├── molecule
│   └── default
│       ├── converge.yml
│       ├── molecule.yml
│       └── verify.yml
├── tasks
│   └── main.yml
├── templates
├── tests
│   ├── inventory
│   └── test.yml
└── vars
    └── main.yml
```

##### Scenarios 场景（p283）

`molecule/` 下的 **`default` 子目录就是第一个场景**。在该场景里跑 **`molecule test`** 会依次：

1. **检查语法**；
2. **跑 linters**；
3. **用该 role 跑一遍 playbook**；
4. **再跑一遍以检查幂等性**；
5. **跑一次验证检查**。

> **这一切都发生在 Docker 里的一个 CentOS 8 容器中。**

想加测 Ubuntu / Debian 就**再加场景**；各场景彼此独立：

```
$ molecule test -s <scenario_name>
```

##### Desired State 期望状态（p283）

Bas 的习惯：**写"安装软件"类 role 时，额外加一个 localhost 场景**，用 **`molecule converge`（安装）** 和 **`molecule cleanup`（卸载）** 来测"期望状态"。此时 role 的 `tasks/` 目录可能是：

- `absent.yml`
- `main.yml`
- `present.yml`

`main.yml` 只是**入口**，按 `desired_state` 变量动态 include：

```yaml
---
- name: "Desired state is {{ desired_state }}"
  include_tasks: "{{ desired_state }}.yml"
...
```

> [!note] 这是第 10 章"动态 include"思路的又一次应用：**用变量决定跑哪个任务文件**（`present` / `absent`），一套 role 同时覆盖"装"和"卸"。

##### Configuring Scenarios in Molecule 配置场景（p284）

文件 **`molecule/<scenario>/molecule.yml`** 用来配置 Molecule 与该场景用的 driver。下面三个示例配置作者认为很有用。

Example 14-1. **delegated driver**（最小示例，用 localhost 测试；**唯一前提是你能用 SSH 登录**，也可配合已有 inventory）：

```yaml
---
dependency:
  name: galaxy
  options:
    role-file: requirements.yml
    requirements-file: collections.yml
driver:
  name: delegated
lint: |
  set -e
  yamllint .
  ansible-lint
platforms:
  - name: localhost
provisioner:
  name: ansible
verifier:
  name: ansible
```

> [!note] 依赖阶段能装 role 和 collection（见 `dependency` 段）。**如果在本地（on-premises）工作，可以设选项忽略证书；但用正规证书时别这么干。**

##### Managing Virtual Machines 用虚拟机（p285）

Molecule 配容器很棒，但某些场景（比如**目标是 Windows 机器**）我们更想用虚拟机。

Example 14-2. 用 **vagrant driver** 在 VirtualBox 里起一台 Windows VM（场景：测试在各操作系统上安装 **Miniconda**——数据科学家常用的 [[Python]] 包管理器 Conda 的发行版）：

```yaml
---
driver:
  name: vagrant
  provider:
    name: virtualbox
lint: |
  set -e
  yamllint .
  ansible-lint
platforms:
  - name: WindowsServer2016
    box: jborean93/WindowsServer2016
    memory: 4069
    cpus: 2
    groups:
      - windows
provisioner:
  name: ansible
  inventory:
    host_vars:
      WindowsServer2016:
        ansible_user: vagrant
        ansible_password: vagrant
        ansible_port: 55986
        ansible_host: 127.0.0.1
        ansible_connection: winrm
        ansible_winrm_scheme: https
        ansible_winrm_server_cert_validation: ignore
verifier:
  name: ansible
```

> [!tip] 与第 12 章串起来
> 这里的 `host_vars` 就是第 12 章那套 WinRM 连接变量；镜像 **`jborean93/WindowsServer2016`** 由 **Jordan Borean** 制作（他写过用 **Packer** 制作该镜像的博客）。

##### Managing Containers 用容器（p286）

Molecule 可以在 Docker 里**创建网络**，从而评估**集群**配置。

[[Redis]] 是开源的内存数据结构存储，可作数据库、缓存、消息代理；提供 strings、hashes、lists、sets、sorted sets、bitmaps、hyperlogs、geospatial indexes、streams 等结构。**它对大规模应用很好用，也能作 Ansible facts 的缓存**（呼应第 20 章）。

Example 14-3 用 **docker driver** 模拟一个跑在 **CentOS 7** 上的 **Redis Sentinel 集群**。

> [!info] 建议复习原书图表：第 264 页 - 图 14-1 Using the docker driver to simulate a Redis Sentinel cluster on CentOS 7
> 一句话概括：**用 Docker driver 起 3 个 CentOS 7 容器组成一个 Redis Sentinel 集群**。
> 核心结论是**这类集群跑多个互相监视的 Redis 实例；主实例挂掉时可以选出另一个接管**——Molecule 能在本地用容器把这种拓扑完整复现出来。

Example 14-3. Redis cluster with Docker（三个实例，同一自定义网络 `redis`，固定 IP）：

```yaml
---
dependency:
  name: galaxy
driver:
  name: docker
lint: |
  set -e
  yamllint .
  ansible-lint
platforms:
  - name: redis1_centos7
    image: milcom/centos7-systemd
    privileged: true
    groups:
      - redis_server
      - redis_sentinel
    docker_networks:
      - name: 'redis'
        ipam_config:
          - subnet: '10.16.0.0/24'
    networks:
      - name: "redis"
        ipv4_address: '10.16.0.10'
  - name: redis2_centos7
    image: milcom/centos7-systemd
    privileged: true
    groups:
      - redis_server
      - redis_sentinel
    docker_networks:
      - name: 'redis'
        ipam_config:
          - subnet: '10.16.0.0/24'
    networks:
      - name: "redis"
        ipv4_address: '10.16.0.11'
  - name: redis3_centos7
    image: milcom/centos7-systemd
    privileged: true
    groups:
      - redis_server
      - redis_sentinel
    docker_networks:
      - name: 'redis'
        ipam_config:
          - subnet: '10.16.0.0/24'
    networks:
      - name: "redis"
        ipv4_address: '10.16.0.12'
provisioner:
  name: ansible
verifier:
  name: ansible
```

> [!note] 三个细节
> 1. **`privileged: true`** —— systemd 容器需要特权；
> 2. **`docker_networks` + `ipam_config` 定义子网**，`networks` 里给每个实例固定 `ipv4_address`；
> 3. 三个实例都属于 **`redis_server` 和 `redis_sentinel`** 两个组。
> 在 role 目录里跑 **`molecule converge`**，就能看到集群在 Docker 里被创建、Redis 被安装配置的全过程。

#### Molecule Commands Molecule 子命令（p288）

Molecule 是一个带子命令的命令，每个子命令负责质量保障的一部分。Table 14-2：

| Command | Purpose |
|---|---|
| `check` | 用 provisioner 做**干跑**（destroy, dependency, create, prepare, converge） |
| `cleanup` | 清理测试各阶段对外部系统所做的改动 |
| `converge` | 用 provisioner **配置实例**（dependency, create, prepare, converge） |
| `create` | 启动实例 |
| `dependency` | 管理 role 的依赖 |
| `destroy` | 销毁实例 |
| `drivers` | 列出 driver |
| `idempotence` | 配置实例并**解析输出判断幂等性** |
| `init` | 初始化新 role 或场景 |
| `lint` | 对 role 做 lint（dependency, lint） |
| `list` | 列出实例状态 |
| `login` | 登录到某个实例 |
| `matrix` | 列出测试实例所用的步骤矩阵 |
| `prepare` | 把实例准备到特定的初始状态 |
| `reset` | 重置 molecule 临时目录 |
| `side-effect` | 对实例施加副作用 |
| `syntax` | 语法检查 role |
| `test` | **运行测试矩阵** |
| `verify` | 对实例运行自动化测试 |

> [!tip] 作者的日常流程
> 1. **反复 `molecule converge`** 把 role 调对（converge 跑的是 `molecule init` 生成的 **`converge.yml`**）；
> 2. **若 role 有前置条件**（例如要先跑另一个 role），就写 **`prepare.yml`**，用 `molecule prepare` 调用，**开发时省时间**；
> 3. **用 delegated driver 时，写 `cleanup.yml`**，用 `molecule cleanup` 调用。

#### Linting 静态检查（p288）

**Lint = 在跑代码之前，用程序分析代码找出潜在错误。** Ansible 内容可以在多个层次上被分析：`ansible-playbook --syntax-check` 只查语法，另外还有程序看 **YAML 格式、最佳实践的应用、代码风格**。**Molecule 能一次性跑完所有这些 linter**：

```yaml
lint: |
  set -e
  yamllint .
  ansible-lint
  ansible-later
```

##### YAMLlint（p289）

YAMLlint 不只检查 YAML 语法有效性，还查**怪异之处**（key 重复）和**观感问题**（行长度、行尾空格、缩进等）。**它帮你产出统一的 YAML 文件，共享代码时非常有用**。通常建一个 **`.yamllint`** 配置文件（Example 14-4）以便与其他 linter 协同：

```yaml
---
extends: default
rules:
  braces:
    max-spaces-inside: 1
    level: error
  document-start: enable
  document-end: enable
  key-duplicates: enable
  line-length: disable
  new-line-at-end-of-file: enable
  new-lines:
    type: unix
  trailing-spaces: enable
  truthy: enable
...
```

（这些规则都可以开关；作者建议：**至少遵守 YAMLlint 的默认设置**。）

##### ansible-lint（p289）

由 **Will Thames** 创建，是 Ansible 的静态分析工具，**检查 playbook 里"可以改进的实践与行为"**。它用一个**以 Python 脚本实现规则的目录**；你甚至可以**自己另建一个规则目录**来检查特定行为。

用法：`ansible-lint <playbook 文件名>`。

Example 14-5. `lintme.yml`：

```yaml
---
- name: Run ansible-lint with the roles
  hosts: all
  gather_facts: true
  become: yes
  roles:
    - ssh
    - miniconda
    - redis
```

```
$ ansible-lint lintme.yml
WARNING  Listing 3 violation(s) that are fatal
yaml: truthy value should be one of [false, true] (yaml[truthy])
lintme.yml:6
yaml: missing document end "..." (yaml[document-end])
lintme.yml:14
yaml: too many blank lines (3> 0) (yaml[empty-lines])
lintme.yml:14
```

三类违规：**`become: yes` 应写 `true`** / **缺少文档结束标记 `...`** / **空行过多**。

可以通过配置文件跳过特定规则：

```yaml
# .config/ansible-lint.yml
skip_list:  
  - yaml  # Violations reported by yamllint.
```

```
Finished with 3 failure(s), 0 warning(s) on 22 files.
```

> [!tip] 作者建议
> **通常修掉任何冒出来的问题都是好主意**——这让你的 Ansible 代码更易维护。（替代方案是在 `.ansible-lint` 里维护 `skip_list`。）
> ansible-lint 由 Ansible 社区在 GitHub 上维护。

##### ansible-later（p290）

另一个针对 Ansible role 与 playbook 的**最佳实践扫描器**，**fork 自 `ansible-review`**（Will Thames 的另一个已废弃项目）。好处是**帮你强制推行代码风格指南**，让 role 对所有维护者都更易读，**减少排障时间**。

**通过在顶层目录放一个 `.later.yml` 配置文件**，可以让它与 YAMLlint、ansible-lint **互补而不冲突**（Example 14-6）：

```yaml
---
ansible:
  # Add the name of used custom Ansible modules.
  custom_modules: []
  # List of yamllint compatible literal bools (ANSIBLE0014)
  literal-bools:
    - "true"
    - "false"
...
```

#### Verifiers 验证器（p291）

**Verifier 用来断言"在 playbook 里跑这个 role 成功了"。**
虽然我们知道**Ansible 的每个模块都被测过**，但**role 的结果并没有保证**——所以**自动化验证结果是个好实践**。

Molecule 可用三种 verifier：

| Verifier | 说明 |
|---|---|
| **Ansible** | **默认 verifier** |
| **Goss** | 第三方，基于 **YAML 规范** |
| **TestInfra** | **Python 测试框架** |

> Goss 与 TestInfra 使用场景 `tests` 子目录下的文件：**`test_default.yaml`（Goss）** 与 **`test_default.py`（TestInfra）**。

##### Ansible verifier（p291）

用名为 **`verify.yml`** 的 playbook 在 converge 与 idempotence 步骤完成后验证结果：**直接用 Ansible 模块来测**——**`wait_for`、`package_facts`、`service_facts`、`uri`、`assert`**。

```
$ molecule verify
```

> [!note] 这是最"Ansible 原生"的验证方式：**不引入新语言，用你已经在用的模块做断言**。

##### Goss（p291）

**Goss** 是由 **Ahmed Elsabbahy** 发布的基于 YAML 的程序，能快速做服务器校验。Example 14-7 是 SSH 用的 `test_sshd.yml`：检查 SSH 服务是否运行、是否开机自启、是否监听 TCP 22、主机密钥的属性等等。

```yaml
---
file:
  /etc/ssh/ssh_host_ed25519_key.pub:
    exists: true
    mode: '0644'
    owner: root
    group: root
    filetype: file
    contains:
      - 'ssh-ed25519 '
port:
  tcp:22:
    listening: true
    ip:
      - 0.0.0.0
service:
  sshd:
    enabled: true
    running: true
user:
  sshd:
    exists: true
    uid: 74
    gid: 74
    groups:
      - sshd
    home: /var/empty/sshd
    shell: /sbin/nologin
group:
  sshd:
    exists: true
process:
  sshd:
    running: true
```

命令行跑（`v` = validate，`-f tap` = TAP 格式输出）：

```
$ /usr/local/bin/goss -g /tmp/molecule/goss/test_sshd.yml v -f tap
1..18
ok 1 - Group: sshd: exists: matches expectation: [true]
ok 2 - File: /etc/ssh/ssh_host_ed25519_key.pub: exists: matches expectation: 
[true]
ok 3 - File: /etc/ssh/ssh_host_ed25519_key.pub: mode: matches expectation: 
["0644"]
ok 4 - File: /etc/ssh/ssh_host_ed25519_key.pub: owner: matches expectation: 
["root"]
ok 5 - File: /etc/ssh/ssh_host_ed25519_key.pub: group: matches expectation: 
["root"]
ok 6 - File: /etc/ssh/ssh_host_ed25519_key.pub: filetype: matches expectation: 
["file"]
ok 7 - File: /etc/ssh/ssh_host_ed25519_key.pub: contains: all expectations found: 
[ssh-ed25519 ]
ok 8 - Process: sshd: running: matches expectation: [true]
ok 9 - User: sshd: exists: matches expectation: [true]
ok 10 - User: sshd: uid: matches expectation: [74]
ok 11 - User: sshd: gid: matches expectation: [74]
ok 12 - User: sshd: home: matches expectation: ["/var/empty/sshd"]
ok 13 - User: sshd: groups: matches expectation: [["sshd"]]
ok 14 - User: sshd: shell: matches expectation: ["/sbin/nologin"]
ok 15 - Port: tcp:22: listening: matches expectation: [true]
ok 16 - Port: tcp:22: ip: matches expectation: [["0.0.0.0"]]
ok 17 - Service: sshd: enabled: matches expectation: [true]
ok 18 - Service: sshd: running: matches expectation: [true]
```

> （第 11 章里那段"下载 goss 二进制"的 `delegate_to: localhost` 示例，正是为这个工具服务的。）

集成到 Molecule：pip 装 **`molecule-goss`** 并建场景：

```
$ molecule init scenario -r ssh \
    --driver-name docker \
    --verifier-name goss goss
```

把 Goss 的 YAML 文件放在 role 的 **`molecule/goss/tests/`** 子目录里。**这是给运维引入自动化测试的快速、强大之道。**

##### TestInfra（p293）

有高级测试需求时，用 [[Python]] 测试框架更顺手。**TestInfra 让你用 Python 写单元测试来验证被 Ansible 配置过的服务器的真实状态**。它的目标是成为 Ruby 的 **ServerSpec** 的 Python 等价物（ServerSpec 因作为 **Puppet** 系统的测试框架而流行）。

安装：

```
$ pip install pytest-testinfra
```

建场景：

```
$ molecule init scenario -r ssh \
    --driver-name docker \
    --verifier-name testinfra testinfra
```

创建 **`molecule/testinfra/tests/test_default.py`**（Example 14-8）：导入库后，**调用 Molecule inventory 取得 `testinfra_hosts`**；然后逐台主机测 openssh-server 包、sshd 服务、ed25519 主机密钥文件、以及正确的用户和组。

```python
import os
import testinfra.utils.ansible_runner
testinfra_hosts = testinfra.utils.ansible_runner.AnsibleRunner(
    os.environ["MOLECULE_INVENTORY_FILE"]
).get_hosts("all")
def test_sshd_is_installed(host):
    sshd = host.package("openssh-server")
    assert sshd.is_installed
def test_sshd_running_and_enabled(host):
    sshd = host.service("sshd")
    assert sshd.is_running
    assert sshd.is_enabled
def test_sshd_config_file(host):
    sshd_config = host.file("/etc/ssh/ssh_host_ed25519_key.pub")
    assert sshd_config.contains("ssh-ed25519 ")
    assert sshd_config.user == "root"
    assert sshd_config.group == "root"
    assert sshd_config.mode == 0o644
def test_ssh_user(host):
    assert host.user("sshd").exists
def test_ssh_group(host):
    assert host.group("ssh").exists
```

> [!note] 与 Goss 的取舍
> **Goss = YAML，快；TestInfra = Python，表达力强**（`host.package()` / `host.service()` / `host.file()` / `host.user()` / `host.group()`）。
> 注意最后一个断言 `host.group("ssh")` 与 Goss 文件里的 `sshd` **组名不一致**（一处写 `ssh`、一处写 `sshd`）——照抄时需按实际系统确认。

#### Conclusion 小结（p294）

**如果你是 Ansible 用户，Molecule 是你工具箱里极好的补充。它能帮你开发出一致、经过测试、写得漂亮且易读易维护的 role。**

> [!question] 第 14 章自测
> 1. 为什么测试 role 需要"一次性基础设施"？Molecule 的 driver 是什么（它管理什么）？
> 2. Molecule 对 Python / Ansible 的版本要求？**Ansible 是它的 pip 直接依赖吗**？
> 3. Molecule 自带哪个 driver？要管容器/云还需做什么？装 collection 的命令是什么？
> 4. `ansible-galaxy role init` 与 `molecule init role` 生成的目录树差别在哪（多出哪些文件）？
> 5. `molecule test` 对 default 场景依次做了哪五件事？发生在什么环境里？
> 6. "期望状态"模式（present/absent）是怎么用 `include_tasks` + `desired_state` 实现的？
> 7. `molecule.yml` 里 dependency / driver / lint / platforms / provisioner / verifier 各管什么？
> 8. Windows 场景里 vagrant driver 的配置要点？`provisioner.inventory.host_vars` 放的是什么？
> 9. Redis Sentinel 示例里 `privileged`、`docker_networks`/`ipam_config`、`ipv4_address` 各起什么作用？
> 10. Table 14-2 里 `check` / `converge` / `idempotence` / `prepare` / `cleanup` / `verify` 各做什么？
> 11. `molecule.yml` 里三个 linter 是什么？各自检查什么层次？
> 12. `.yamllint` 里 `line-length` 为什么常常被 disable？`truthy` 规则管什么？
> 13. `ansible-lint` 对 `lintme.yml` 报的三类违规是什么？怎么跳过规则（两种做法）？
> 14. `ansible-later` 的来源（fork 自哪个项目）与 `.later.yml` 的作用？
> 15. 三种 verifier 是什么？Goss 与 TestInfra 的测试文件分别叫什么、放在哪？
> 16. 用 Ansible 自带模块做验证时常用哪五个模块？
> 17. `molecule init scenario` 的完整参数形态（`-r` / `--driver-name` / `--verifier-name` / 场景名）怎么写？

### 第 15 章 Collections（p273）

> [!tip] 本章定位
> **Collection 是 Ansible 内容的分发格式。** 一个典型的 collection 面向一组相关用例（例如 **`cisco.ios`** 自动化管理 Cisco iOS 设备）。
> 可以把 collection 理解为 **Ansible 内容的"包格式"**：它把 **playbook、role、模块、插件**多种类型的内容打包在一起，大幅提升灵活性与可扩展性。

##### 为什么要有 collection（p273）

| 过去的做法 | 问题 |
|---|---|
| 模块作者**等自己的模块被标记进下一个 Ansible 发行版** | 节奏被 Ansible 版本绑死 |
| 或者**把模块塞进 role** | 消费与管理都更困难 |

**现在 Ansible 项目把"可执行文件"与"大部分内容"解耦了**：**高质量的 Ansible 发行可以更快、且与 collection 的发布异步进行**。把模块连同 role 和文档一起放进 collection 发布，**降低了准入门槛**，创作者可以按需求速度迭代；**厂商也能独立于 Ansible 的发布节奏，为产品/服务推出并自动化新功能**。

> [!note] 谁可以发布
> 任何人都能创建 collection 并发布到 **Ansible Galaxy** 或**私有的 Automation Hub 实例**。
> **Red Hat 合作伙伴可以把"认证 collection"发布到 Red Hat Automation Hub**（属于 Red Hat Ansible Automation Platform）——这意味着 **Ansible Content Collections 现在已经得到完全支持**。

#### Confession 作者的坦白：本书一直在用短名（p296）

> [!warning] 重要更正（影响全书前面的写法）
> 到此为止，Bas **把每个模块名都写成单个词**（如 `group`），是为了降低学习曲线——**但这没有考虑命名空间（namespace）**。
> - **命名空间用来区分所有者/维护者及其 collection**；
> - 在 playbook 里**应该使用 FQCN（fully qualified collection name，完全限定集合名）**，因为模块名会变得非常具体、便于检索（试着 google "group" vs "ansible.builtin.group"）。

| 旧写法（短名） | 新写法（FQCN） |
|---|---|
| ```yaml<br>- name: create group members<br>  group:<br>    name: members<br>``` | ```yaml<br>- name: create group members<br>  ansible.builtin.group:<br>    name: members<br>``` |

**对 `ansible.builtin` 来说这可能看起来有点怪，但一旦用上 collection，它对避免命名冲突就是必需的。**

> [!note] `collections` 关键字的作用
> 它让你声明**一个 collection 列表**，供该 role/playbook **搜索未限定的模块名与 action 名**。声明后，就可以在整个 role 或 playbook 里用短名了：
> ```yaml
> # myrole/meta/main.yml
> collections:
>   - my_namespace.first_collection:version
> ```
> 另外：**可以把 collection 装在完整 Ansible 安装旁边，用你装的版本覆盖自带的那个。**

#### Installing Collections 安装 collection（p296）

通过 **Ansible Galaxy 网站**或 **`ansible-galaxy` 命令**查找与下载。**默认使用 `https://galaxy.ansible.com`** 作为 Galaxy 服务器；**也可以把 role 和 collection 存在私有 Git 仓库里**：

```
$ ansible-galaxy collection install my_namespace.my_collection
```

用 `requirements.yml` 作为 `ansible-galaxy` 的输入：

```
$ ansible-galaxy install -r requirements.yml
```

**默认会"全局"安装到家目录下的子目录**：

```
$HOME/.ansible/collections/ansible_collections
```

> 想装到别处，**在 `ansible.cfg` 里配 `collections_paths`**。作者建议：**项目结构里，playbook.yml 旁边的一个 `collections` 目录是好位置**。

Example 15-1. `requirements.yml`（**两个列表：`roles` 与 `collections`**）：

```yaml
---
roles:
  - src: leonallen22.ansible_role_keybase
    name: keybase
  - src: https://github.com/dockpack/base_tailscale.git
    name: tailscale
collections:
  - check_point.gaia
  - check_point.mgmt
  - cyberark.conjur
  - cyberark.pas
  - fortinet.fortios
  - ibm.isam
  - junipernetworks.junos
  - paloaltonetworks.panos
...
```

> [!note] 观察
> 这份"推荐的安全相关 collection 与 role"清单里，**collection 全是网络与安全厂商的**（Check Point、CyberArk、Fortinet、IBM、Juniper、Palo Alto），**role 则是 Keybase 与 Tailscale**——正好示范了 role 与 collection 并存于同一份依赖清单。

#### Listing Collections 查看已安装（p297）

装完第一件事：**分清哪些是你单独装的、哪些是随 Ansible 自带的**：

```
$ ansible-galaxy collection list
```

> **列表有一百多条**——Ansible 确实"自带电池（batteries included）"。
> **如果觉得太多招架不住，可以考虑只装 `ansible-core` 加上你真正需要的 collection。**

列出某个 collection 里的模块：

```
$ ansible-doc -l namespace.collection
```

#### Using Collections in a Playbook 在 playbook 里用（p297）

Collection 可以打包分发 **playbook、role、模块、插件**。当你依赖自己安装的 collection 里的模块时，**应该在 playbook 里改用 FQCN**（例如写 `ansible.builtin.file` 而不是 `file`）。

同时，**为清晰起见，在 playbook 顶部用 `collections` 关键字声明你用到的 collection**（Example 15-2）：

```yaml
---
- name: Collections playbook
  hosts: all
  collections:
    - our_namespace.her_collection
  tasks:
    - name: Using her module from her collection
      her_module:
        option1: value
    - name: Using her role from her collection
      import_role:
        name: her_role
    - name: Using lookup and filter plug-ins from her collection
      debug:
        msg: '{{ lookup("her_lookup", "param1") | her_filter }}'
    - name: Create directory
      become: true
      become_user: root
      ansible.builtin.file:
        path: /etc/my_software
        state: directory
        mode: '0755'
...
```

> [!abstract] 核心结论
> **Collection 让我们能用"新的词汇"扩展 Ansible 这门语言**——并且可以选择**只跑 `ansible-core` + 真正需要的 collection**。
> 一个 collection 能同时提供：**模块**（`her_module`）、**role**（`import_role`）、**lookup 插件 + filter 插件**（`lookup("her_lookup", ...) | her_filter`）。

#### Developing a Collection 开发 collection（p298）

Collection 有**简单、可预测的数据结构**。`ansible-galaxy` 已被更新来管理 collection，**提供了和管理/创建/消费 role 基本相同的功能**。

创建骨架：

```
$ ansible-galaxy collection init a_namespace.the_bundle
```

在命名空间 `ansiblebook` 下创建名为 `the_bundle` 的 collection 时，生成的目录结构：

```
ansiblebook/
└── the_bundle
    ├── README.md
    ├── docs
    ├── galaxy.yml
    ├── plugins
    │   └── README.md
    └── roles
```

**元数据存放在 `galaxy.yml`**（Example 15-3）：包含**仓库链接、文档链接、issue 跟踪器**；**tags 是 `galaxy.ansible.com` 上的搜索词**；**`build_ignore` 用来从产物中过滤文件**。

```yaml
namespace: community
name: postgresql
version: 2.1.3
readme: README.md
authors:
  - Ansible PostgreSQL community
description: null
license_file: COPYING
tags:
  - database
  - postgres
  - postgresql
repository: https://github.com/ansible-collections/community.postgresql
documentation: https://docs.ansible.com/ansible/latest/collections/community/postgresql
homepage: https://github.com/ansible-collections/community/postgresql
issues: https://github.com/ansible-collections/community/postgresql/issues
build_ignore:
  - .gitignore
  - changelogs/.plugin-cache.yaml
  - '*.tar.gz'
```

> 完整要求与分发流程参见 "developer guide for distributing collections"。

##### 分发（p299）

发布渠道：

| 渠道 | 说明 |
|---|---|
| **Ansible Galaxy** | 公开 |
| **Red Hat Automation Hub** | 由**认证的 Red Hat 合作伙伴**提供内容 |
| **私有托管的 Automation Hub** | 见第 23 章 |

> [!note] 与 role 的关键差别
> **Collection 的分发基于 tarball，而不是源代码**（Galaxy 上的 role 通常是源码）。**tar.gz 格式更适合本地（on-premises）使用**。

```
# 打 tarball
$ ansible-galaxy collection build

# 本地验证安装并测试
$ ansible-galaxy collection install \
    a_namespace-the_bundle-1.0.0.tar.gz \
    -p ./collections

# 发布
$ ansible-galaxy collection publish path/to/a_namespace-the_bundle-1.0.0.tar.gz
```

> [!warning] 原文笔误
> "The **tag.gz** format is more suitable..." 应为 **`tar.gz`**。

#### Conclusion 小结（p300）

**Collection 是 Ansible 项目走向成熟的一大步。**
"**自带电池**"的愿景在"**成千上万开发者**"的规模下**被证明难以长期维系**。作者相信：**有了规范的命名空间和职责分离**——**厂商参与 Red Hat 生态、社区创新有足够空间**——**将重新赢回用户对 Ansible 承担关键 IT 自动化的信任**。
**如果你把自己的依赖管理好（collection、role、Python 库），你就能放心地自动化。**

> [!question] 第 15 章自测
> 1. Collection 是什么？一个 collection 能打包哪四类内容？
> 2. 没有 collection 的时代，模块作者面临哪两种困境？解耦后带来了什么好处？
> 3. 谁可以发布 collection？认证 collection 发布到哪？
> 4. **FQCN 是什么**？为什么本书前面用短名是"降低学习曲线"但也埋了隐患？
> 5. `collections:` 关键字的作用是什么？它与 FQCN 如何配合？
> 6. `ansible-galaxy collection install` 默认装到哪个目录？怎么改？
> 7. `requirements.yml` 里 `roles` 与 `collections` 两个列表怎么写？
> 8. 查看已装 collection 与某个 collection 里模块的命令分别是什么？觉得太多怎么办？
> 9. Example 15-2 演示了 collection 提供哪三种扩展（模块 / role / lookup+filter）？
> 10. 创建 collection 骨架的命令？生成的目录结构里 `galaxy.yml` 存什么？
> 11. `galaxy.yml` 里 `tags`、`build_ignore` 各有什么用？
> 12. Collection 与 role 在**分发格式**上的关键差别是什么？build / install / publish 三条命令怎么写？

### 第 16 章 Creating Images 创建镜像（p279）

#### Creating Images with Packer 用 Packer 创建镜像（p301）

**Packer 是一个"从单一源为多平台创建机器镜像"的工具**——**虚拟机镜像和容器镜像都能用 Packer 构建**。

| 工具 | 适用 | 局限 |
|---|---|---|
| **Dockerfile** | 把应用打包成单个镜像，易于在不同环境部署 | **只能在容器平台上跑** |
| **Packer** | 一份源 → 多平台镜像（云 + 容器） | 学习成本更高 |

> [!note] 为什么复杂镜像要用 Ansible
> **简单容器镜像用标准 Dockerfile 就够了**；但一旦开始创建更复杂的镜像，你会很快想念 Ansible 的能力。
> 好消息：**Ansible playbook 可以作为 HashiCorp Packer 的 provisioner**，**配合 role 能显著降低复杂度**。

> [!abstract] 本章工作流的两大价值
> 1. **推迟"在哪、怎么跑应用"的决策**——一份源可以为多家云厂商和容器都生成镜像；
> 2. **省钱**——**云上的在线使用可以与本地 Vagrant/VirtualBox 开发结合**。

> [!warning] Docker 远程 API 的安全提醒
> Docker 的远程 API 简化了自动化，但**要意识到这类 API 的安全挑战**（呼应第 13 章：所有 `docker_*` 模块都通过该 API 工作）。

##### Vagrant VirtualBox VM（p301）

第一个例子：用 Packer 定义为 Vagrant/VirtualBox 创建 **RHEL 8 镜像**（VirtualBox 称之为 **box**）。

```
$ packer build rhel8.pkr.hcl
```

该 Packer 文件定义了三类东西：**Kickstart 用的 ISO 镜像变量**、**构建镜像用的虚拟机属性**、**provisioning 的步骤**。

**Red Hat Linux 系的安装基于 Kickstart**：开机时 boot command 通过 HTTP 请求一份 Kickstart 配置，这份配置是 Red Hat 安装器 **Anaconda** 的输入。

Example 16-1. `rhel8.pkr.hcl`：

```hcl
variable "iso_url1" {
  type    = string
  default = "file:///Users/Shared/rhel-8.4-x86_64-dvd.iso"
}
variable "iso_url2" {
  type    = string
  default = "https://developers.redhat.com/content-gateway/file/rhel-8.4-x86_64-dvd.iso"
}
variable "iso_checksum" {
  type    = string
  default = "sha256:48f955712454c32718dcde858dea5aca574376a1d7a4b0ed6908ac0b85597811"
}
source "virtualbox-iso" "rhel8" {
  boot_command           = [
   "<tab> text inst.ks=http://{{ .HTTPIP }}:{{ .HTTPPort }}/
 ks.cfg<enter><wait>"
  ]
  boot_wait              = "5s"
  cpus                   = 2
  disk_size              = 65536
  gfx_controller         = "vmsvga"
  gfx_efi_resolution     = "1920x1080"
  gfx_vram_size          = "128"
  guest_os_type          = "RedHat_64"
  guest_additions_mode   = "upload"
  hard_drive_interface   = "sata"
  headless               = true
  http_directory         = "kickstart"
  iso_checksum           = "${var.iso_checksum}"
  iso_urls               = ["${var.iso_url1}", "${var.iso_url2}"]
  memory                 = 4096
  nested_virt            = true
  shutdown_command       = "echo 'vagrant' | sudo -S /sbin/halt -h -p"
  ssh_password           = "vagrant"
  ssh_username           = "root"
  ssh_wait_timeout       = "10000s"
  rtc_time_base          = "UTC"
  virtualbox_version_file= ".vbox_version"
  vrdp_bind_address      = "0.0.0.0"
  vrdp_port_min          = "5900"
  vrdp_port_max          = "5900"
  vm_name                = "RedHat-EL8"
}
build {
  sources = ["source.virtualbox-iso.rhel8"]
  provisioner "shell" {
    execute_command = "echo 'vagrant' | {{ .Vars }} sudo -S -E bash '{{ .Path }}'"
    scripts         = ["scripts/vagrant.sh", "scripts/cleanup.sh"]
  }
  provisioner "ansible" {
    playbook_file = "./packer-playbook.yml"
  }
  post-processors {
    post-processor "vagrant" {
      keep_input_artifact  = true
      compression_level    = 9
      output               = "output-rhel8/rhel8.box"
      vagrantfile_template = "Vagrantfile.template"
    }
  }
}
```

> [!note] 执行顺序
> **Anaconda 装完 → 虚拟机重启 → Packer 开始 provisioning**：先跑 shell 脚本，最后用 **`provisioner "ansible"`** 跑 `packer-playbook.yml`。**这个 ansible provisioner 是从你的机器上跑的**（对应第 2 章的 `ansible` provisioner，区别于 `ansible_local`）。

**RHEL 订阅**：个人开发者**可以免费注册和管理 16 套 RHEL 8 系统**；因为是订阅制，需要定义三个环境变量：**`RH_USER`、`RH_PASS`，以及可选的 `RH_POOL`（Pool ID）**。

Example 16-2. `packer-playbook.yml`（注册系统并安装容器工具）：

```yaml
---
- hosts: all:!localhost
  become: true
  gather_facts: false
  tasks:
    - name: Register RHEL 8
      redhat_subscription:
        state: present
        username: "{{ lookup('env','RH_USER') }}"
        password: "{{ lookup('env','RH_PASS') }}"
        pool_ids: "{{ lookup('env','RH_POOL') }}"
        syspurpose:
          role: "Red Hat Enterprise Server"
          usage: "Development/Test"
          service_level_agreement: "Self-Support"
    - name: Install packages
      yum:
        name: "{{ item }}"
        state: present
      loop:
        - podman
        - skopeo
...
```

> [!note] 两个复习点
> 1. **`lookup('env', 'RH_USER')`** —— 第 10 章的 env lookup 在这里派上用场：**把凭据留在环境变量里，不写进 playbook**；
> 2. **`hosts: all:!localhost`** —— 第 11 章的模式语法（排除）。

构建成功后，把 box 文件加成 Vagrant/VirtualBox 模板：

```
$ vagrant box add --force --name RedHat-EL8 output-rhel8/rhel8.box
```

本章示例代码里有 Vagrantfile 可据此起一台名为 `rhel8` 的虚拟机：

```
$ vagrant up rhel8
```

起来后可用远程桌面以 vagrant 用户连接：`rdp://localhost:5900`（与上面 `vrdp_port_min/max = 5900` 对应）。

##### Combining Packer and Vagrant 两者配合（p304）

**用 Packer 开发镜像时，配合 Vagrant 是明智的**：可以用 Vagrantfile **先原型验证新特性，成熟后再加进云镜像**。

> [!tip] 效率对比（核心理由）
> **对本地虚拟机跑 playbook 比跑一整轮 Packer 快得多**，能加快开发。
> **Packer 是一次性跑完，失败就销毁它创建的所有资源**；**旁边放个 Vagrant 就多了"增量开发"的可能**。

启动一台用 `centos/7` box 的虚拟机的 Vagrantfile：

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "centos/7"
  config.vm.box_check_update = true
  if Vagrant.has_plugin?("vagrant-vbguest")
    config.vbguest.auto_update = false
  end
  config.vm.graceful_halt_timeout=15
  config.ssh.insert_key = false
  config.ssh.forward_agent = true
  config.vm.provider "virtualbox" do |virtualbox|
    virtualbox.gui = false
    virtualbox.customize ["modifyvm", :id, "--memory", 2048]
    virtualbox.customize ["modifyvm", :id, "--vram", "64"]
  end
  config.vm.define :bastion do |host_config|
    host_config.vm.box = "centos/7"
    host_config.vm.hostname = "bastion"
    host_config.vm.network "private_network", ip: "192.168.56.20"
    host_config.vm.network "forwarded_port", id: 'ssh', guest: 22, host: 2220
    host_config.vm.synced_folder ".", "/vagrant", disabled: true
    host_config.vm.provider "virtualbox" do |vb|
      vb.name = "bastion"
      vb.customize ["modifyvm", :id, "--memory", 2048]
      vb.customize ["modifyvm", :id, "--vram", "64"]
    end
  end
  config.vm.provision :ansible do |ansible|
    ansible.compatibility_mode = "2.0"
    # Disable default limit to connect to all the servers
    ansible.limit = "all"
    ansible.galaxy_role_file = "ansible/roles/requirements.yml"
    ansible.galaxy_roles_path = "ansible/roles"
    ansible.inventory_path = "ansible/inventories/vagrant.ini"
    ansible.playbook = "ansible/playbook.yml"
    ansible.verbose = ""
  end
end
```

> [!note] Vagrant 的 ansible provisioner 可配置项
> **`compatibility_mode`、`limit`、`galaxy_role_file`、`galaxy_roles_path`、`inventory_path`、`playbook`、`verbose`**。
> 一切都可以自动完成，**也可以用 tags 跑 playbook 的一部分、登录进去检查**等等。
> 注意 `ansible.limit = "all"` 的注释：**关掉默认 limit 才能连上所有服务器**（呼应第 2 章 Vagrant  provisioning 默认只对当前机器生效的行为）。

##### Cloud Images 云镜像（p305）

Packer 能为**主流云厂商**（AWS EC2、Azure、Digital Ocean、GCP、Hetzner Cloud、Oracle）以及 **hypervisor**（OpenStack、Hyper-V、Proxmox、VMWare、VirtualBox、QEMU）创建虚拟机镜像。

> **Packer 让你推迟"部署应用到哪里"的决策，并把大量差异统一到一个通用接口之下。**

同时支持 Ansible 与 Packer 的厂商/技术清单（原文列举）：Alicloud ECS、Amazon EC2、Azure、CloudStack、Digital Ocean、Docker、Google Cloud Platform、Hetzner Cloud、HuaweiCloud、Hyper-V、Kamatera、Linode、LXC、LXD、OpenStack、Oracle、Parallels、ProfitBricks、Proxmox、QEMU、Scaleway、Vagrant、VirtualBox、VMware、Vultr。（**Google Cloud Platform 在列表中出现了两次**，属原文重复。）

###### GCP（p305）

```
export GCP_PROJECT_ID=myproject-332421
export CLOUDSDK_COMPUTE_REGION=europe-west4
export CLOUDSDK_COMPUTE_ZONE=europe-west4-b
```

装 role：

```
cd ansible && ansible-galaxy install -f -p roles -r roles/requirements.yml
```

Example 16-3. `gcp.pkr.hcl`：

```hcl
variable "gcp_project_id" {
  type        = string
  default     = "${env("GCP_PROJECT_ID")}"
  description = "Create a project and use the project-id"
}
variable "gcp_region" {
  type        = string
  default     = "${env("CLOUDSDK_COMPUTE_REGION")}"
  description = "https://console.cloud.google.com/compute/settings"
}
variable "gcp_zone" {
  type        = string
  default     = "${env("CLOUDSDK_COMPUTE_ZONE")}"
  description = "https://console.cloud.google.com/compute/settings"
}
variable "gcp_centos_image" {
  type        = string
  default     = "centos-7-v20211105"
  description = ""
}
variable "image" {
  type        = string
  default     = "centos7"
  description = "Name of the image when created"
}
source "googlecompute" "gcp_image" {
  disk_size     = "30"
  image_family  = "centos-7"
  image_name    = "${var.image}"
  machine_type  = "e2-standard-2"
  project_id    = "${var.gcp_project_id}"
  region        = "${var.gcp_region}"
  source_image  = "${var.gcp_centos_image}"
  ssh_username  = "centos"
  state_timeout = "20m"
  zone          = "${var.gcp_zone}"
}
build {
  sources = ["googlecompute.gcp_image"]
  provisioner "shell" {
    execute_command = "{{ .Vars }} sudo -S -E bash '{{ .Path }}'"
    scripts         = ["scripts/ansible.sh"]
  }
  provisioner "ansible-local" {
    extra_arguments = ["--extra-vars \"image=${var.image}\""]
    playbook_dir    = "./ansible"
    playbook_file   = "ansible/packer.yml"
  }
  provisioner "shell" {
    execute_command = "{{ .Vars }} /usr/bin/sudo -S -E bash '{{ .Path }}'"
    script          = "scripts/cleanup.sh"
  }
}
```

> [!note] 关键设计：`ansible-local`
> 1. **先用 shell provisioner 在虚拟机里装 Ansible**，然后才能用 **`provisioner "ansible-local"`**（在被构建的机器**本地**跑 playbook）；
> 2. **构建镜像用的机器规格与"从该镜像实例化出来的机器"无关**——**用强机器来创建复杂镜像，成本相同但活干得快**；
> 3. [!warning] **Packer 文件所在目录会被整体上传到 GCP 里运行的那台虚拟机**——**别在同一个目录里创建 box**（否则会把大文件一起传上去）。

###### Azure（p307）

```
export ARM_SUBSCRIPTION_ID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

建镜像前还需先创建**资源组（resource group）**和**存储账户（storage account）**，并选定 location。

Example 16-4. `azure.pkr.hcl`（节选关键部分）：

```hcl
source "azure-arm" "arm_image" {
  azure_tags = {
    product = "${var.image}"
  }
  image_offer                       = "CentOS"
  image_publisher                   = "OpenLogic"
  image_sku                         = "7.7"
  location                          = "${var.arm_location}"
  managed_image_name                = "${var.image}"
  managed_image_resource_group_name = "${var.arm_resource_group}"
  os_disk_size_gb                   = "30"
  os_type                           = "Linux"
  subscription_id                   = "${var.arm_subscription_id}"
  vm_size                           = "Standard_D8_v3"
}
build {
  sources = ["source.azure-arm.arm_image"]
  provisioner "shell" {
    execute_command = "{{ .Vars }} sudo -S -E bash '{{ .Path }}'"
    scripts         = ["scripts/ansible.sh"]
  }
  provisioner "ansible-local" {
    extra_arguments = ["--extra-vars \"image=${var.image}\""]
    playbook_dir    = "./ansible"
    playbook_file   = "ansible/packer.yml"
  }
  provisioner "shell" {
    execute_command = "{{ .Vars }} /usr/bin/sudo -S -E bash '{{ .Path }}'"
    script          = "scripts/cleanup.sh"
  }
  provisioner "shell" {
    execute_command = "chmod +x {{ .Path }}; {{ .Vars }} sudo -E sh '{{ .Path }}'"
    inline = [
      "/usr/sbin/waagent -force -deprovision+user",
      "sync"
    ]
    inline_shebang  = "/bin/sh -x"
  }
}
```

> [!note] Azure 比 GCP 多出来的最后一步
> **在最后运行 `waagent -force -deprovision+user`**，清理 VM 里的用户和 SSH 密钥，使镜像能安全地用于新的虚拟机实例。

###### Amazon EC2（p309）

需要 **`AWS_ACCESS_KEY_ID`、`AWS_SECRET_ACCESS_KEY`、`AWS_REGION`** 三个环境变量（云基础设施详见第 17 章）。

Example 16-5. `aws.pkr.hcl`：

```hcl
variable "aws_region" {
  type        = string
  default     = "${env("AWS_REGION")}"
  description = "https://docs.aws.amazon.com/general/latest/gr/rande.html"
}
variable "aws_centos_image" {
  type        = string
  default     = "ami-0e8286b71b81c3cc1"
  description = "https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html"
}
variable "image" {
  type        = string
  default     = "centos7"
  description = "Name of the image when created"
}
locals { timestamp = regex_replace(timestamp(), "[- TZ:]", "") }
source "amazon-ebs" "aws_image" {
  ami_name      = "${var.image}-${local.timestamp}"
  instance_type = "t2.micro"
  region        = "${var.aws_region}"
  source_ami    = "${var.aws_centos_image}"
  ssh_username  = "centos"
  tags = {
    Name = "${var.image}"
  }
}
build {
  sources = ["source.amazon-ebs.aws_image"]
  provisioner "shell" {
    execute_command = "{{ .Vars }} sudo -S -E bash '{{ .Path }}'"
    scripts         = ["scripts/ansible.sh"]
  }
  provisioner "ansible-local" {
    extra_arguments = ["--extra-vars \"image=${var.image}\""]
    playbook_dir    = "./ansible"
    playbook_file   = "ansible/playbook.yml"
  }
  provisioner "shell" {
    execute_command = "{{ .Vars }} /usr/bin/sudo -S -E bash '{{ .Path }}'"
    script          = "scripts/cleanup.sh"
  }
}
```

> [!note] 技巧
> **`locals { timestamp = regex_replace(timestamp(), "[- TZ:]", "") }`** —— 用时间戳给 AMI 命名去重（**AMI 名字在同一区域内必须唯一**）。

##### The Playbook 镜像里跑的 playbook（p310）

镜像基于 **CentOS 7**，可用作 **bastion 主机或 VPN**：

```yaml
---
- hosts: all:127.0.0.1
  gather_facts: true
  become: true
  vars:
    net_allow:
      - '10.1.0.0/16'
      - '192.168.56.0/24'
  roles:
    - {role: common, tags: common}
    - {role: epel, tags: epel}
    - {role: ansible-auditd, tags: auditd}
    - {role: nettime, tags: nettime}
    - {role: rsyslog, tags: syslog}
    - {role: crontab, tags: crontab}
    - {role: keybase, tags: keybase}
    - {role: gpg_agent, tags: gpg}
    - {role: tailscale, tags: tailscale}
...
```

> [!warning] 原文可疑：主机模式
> 这里写的是 **`hosts: all:127.0.0.1`**。按第 11 章的模式语法，`:` 表示并集、`!` 表示排除——**`all:127.0.0.1` 应理解成"all 与主机 127.0.0.1 的并集"**，这与 Example 16-2 的 `all:!localhost`（排除 localhost）**语义并不对等**。考虑到 `ansible-local` 场景，本意大概率是**排除本地**（即应为 `all:!localhost` 或 `all:!127.0.0.1`）。

**云上虚拟机必须加固**：这里跑了一批 role 来做**安全、审计、时间同步**，然后配置 SSH 并安装加密与 VPN 相关软件。

##### Docker Image: GCC 11 用 Packer 构建容器镜像（p310）

最后一个例子：**用 Packer 创建一个复杂的 GCC 容器镜像**。

**GCC** 用来构建 Linux 及编译原生软件。你的发行版自带某个版本的 GCC。**GCC 仍在活跃开发，新版编译器通常能因优化技术进步而为同一份源码生成更快的二进制**——**想要最快的程序就用最新编译器**；**需要的话就自己编译 GCC 11，因为它还没被打包进发行版**。

在 CentOS/RHEL 7 上编译 GCC 并用于 C++ 编程，需要额外装一批包、工具和库：**Boost**（著名 C++ 库集）、**CMake**（广泛使用的构建工具）、**Red Hat Developer Toolset (DTS)**（打包了大量开发者需要的工具）。

`roles/requirements.yml`（Bas 已发布到 Ansible Galaxy 的 role）：

```yaml
---
- src: dockpack.base_gcc
  name: base_gcc
  version: '1.3.2'
- src: dockpack.compile_gcc
  name: compile_gcc
  version: 'v1.0.5'
- src: dockpack.base_cmake
  name: base_cmake
  version: '1.3.1'
- src: dockpack.base_boost
  name: base_boost
  version: '2.1.9'
- src: dockpack.base_python
  name: base_python
  version: 'v1.1.2'
```

Example 16-6. `docker-playbook.yml`：

```yaml
---
- hosts: all:!localhost
  gather_facts: true
  vars:
    # Install Software Collections?
    collections_enabled: true
    # Devtoolset to compile with
    DTSVER: 10
    # C++ compiler to compile
    GCCVER: '11.2.0'
    dependencies_url_signed: false
    # Boost version to compile
    boost_version: 1.66.0
    boost_cflags: '-fPIC -fno-rtti'
    boost_cxxflags: '-fPIC -fno-rtti'
    boost_properties: "link=static threading=multi runtime-link=shared"
  roles:
    - role: base_python
    - role: base_cmake
    - role: base_gcc
    - role: compile_gcc
    - role: base_boost
...
```

> [!note] 先有鸡还是先有蛋（作者的讲解）
> **编译 GCC 11 的源码需要一个 GCC**。做法：在 CentOS 7 上从 **Software Collections** 装 **Developer Toolset 10** 拿到较新的 GCC，**先装 Python 和 CMake，再编译 GCC；有了 GCC 之后才能用它编译 Boost**。
> 这就是为什么 `roles` 的顺序是 `base_python` → `base_cmake` → `base_gcc` → `compile_gcc` → `base_boost`。

**Packer 的行为由模板决定**——模板由一系列声明和命令组成，告诉 Packer **用哪些插件（builders、provisioners、post-processors）、怎么配置它们、按什么顺序跑**。

Example 16-7. `gcc.pkr.hcl`：

```hcl
packer {
  required_plugins {
    docker = {
      version = ">= 0.0.7"
      source = "github.com/hashicorp/docker"
    }
  }
}
source "docker" "gcc" {
  changes     = ["CMD [\"/bin/bash\"]", "ENTRYPOINT [\"\"]"]
  commit = true
  image  = "centos:7"
  run_command = [
    "-d", 
    "-i", 
    "-t",
    "--network=host",
    "--entrypoint=/bin/sh",
    "--", "{{ .Image }}"
  ]
}
build {
  name    = "docker-gcc"
  sources = [
    "source.docker.gcc"
  ]
  provisioner "shell" {
    inline = ["yum -y install sudo"]
  }
  provisioner "ansible" {
    playbook_file = "./playbooks/docker-playbook.yml"
    galaxy_file   = "./roles/requirements.yml"
  }
  post-processors {
    post-processor "docker-tag" {
        repository =  "localhost/gcc11-centos7"
        tags = ["0.1"]
      }
  }
}
```

```
$ packer build gcc.pkr.hcl
```

> [!warning] **注意：这一步要跑好几个小时。**

> [!note] 注意这里用的是 **`provisioner "ansible"`**（从控制机跑），并且**用 `galaxy_file` 让 Packer 自动装 role 依赖**——与云镜像里用 `ansible-local` 不同。

#### Conclusion 小结（p313）

我们知道**用 Dockerfile 创建的 Docker 镜像可能变得很复杂**。**Packer 与 Ansible 提供了清晰的关注点分离**，让我们随时可以重新思考自己在用软件做什么。
**Packer、Vagrant 与 Ansible 是创建基础镜像的绝佳组合**——适用于 **IaaS、云上和本地**。
**如果你在大型组织工作，你可以创建供他人继续构建的基础镜像。**

> [!question] 第 16 章自测
> 1. Dockerfile 与 Packer 的适用边界？为什么复杂镜像要用 Ansible 当 provisioner？
> 2. 本章工作流的两大价值是什么（决策/成本）？
> 3. Red Hat 系安装基于什么机制（Kickstart + 哪个安装器）？个人开发者免费额度是多少？
> 4. RHEL 示例里三个环境变量是什么？playbook 里用什么方式读取它们（第 10 章的哪个 lookup）？
> 5. **`provisioner "ansible"` 与 `provisioner "ansible-local"` 的本质区别**？分别出现在哪些平台示例里？
> 6. 为什么 Azure 的构建最后要多跑 `waagent -force -deprovision+user`？
> 7. 为什么"用强机器来构建镜像"是划算的？
> 8. Packer 文件所在目录会被上传到 GCP 虚拟机上——这带来什么注意事项？
> 9. 为什么 Packer + Vagrant 配合开发更快？（Packer 失败时的行为是什么？）
> 10. AWS 示例里 `locals { timestamp ... }` 的作用是什么？AMI 命名有什么约束？
> 11. GCC 例子里的"先有鸡还是先有蛋"问题是怎么解决的？role 顺序为什么是那样？
> 12. `gcc.pkr.hcl` 里 `run_command`、`commit`、`docker-tag` post-processor 各起什么作用？

### 第 17 章 Cloud Infrastructure 云基础设施（p293）

> [!tip] 本章定位
> Ansible 有不少特性让公有云/私有云的工作变简单。本章以 **Amazon EC2** 为样本（它是最流行的云服务），但**多数概念可迁移到 Ansible 支持的其他云**。
> Ansible 支持 EC2 的两种方式：**① 动态 inventory 插件**；**② 对 EC2 执行动作的模块**（如创建服务器）。

#### 云的分层（p293）

> **云可以看作一个分层平台，用户在其中创建资源来跑软件应用。**
> **用户可以动态地、以编程方式分配或移除云基础设施（计算、网络、存储）——这叫 IaaS（基础设施即服务）。**

**IaaS 都是自助服务**（用户直接与软件服务交互，而不是给 IT 部门提工单）。多数 IaaS 云提供三类接口：

| 接口 | EC2 对应 |
|---|---|
| **Web 界面** | **AWS Management Console** |
| **命令行** | **AWS Command-Line Interface** |
| **REST API** | 由 Amazon 提供文档 |

**IaaS 通常靠虚拟机实现服务器**（也可用裸机或容器）。除开关服务器，还能：
- **配置存储**（块存储，可挂卸磁盘）；
- **配置网络**（定义拓扑、防火墙规则 / **安全组**）。

| 层 | 名称 | 谁管什么 |
|---|---|---|
| 基础设施 | **IaaS** | 计算/网络/存储 |
| 平台 | **PaaS**（容器集群、应用服务器、serverless、操作系统、数据库等） | **你管应用和数据，平台管其余** |
| 应用 | **SaaS** | 用户只用软件，**不知道服务器在哪** |

> [!note] 一个洞察
> **在 IaaS 上比成本效率是一条"通向底部"的竞赛**，所以 PaaS 的独特功能才是云厂商的竞争点。**不过 [[Kubernetes]] 容器平台（在任何云上都通用）获得了最大关注。**

#### What Is Cloud Provisioning? 什么是云资源开通（p293）

一段典型对话（原文）：用户要 5 台服务器（2 CPU / 4 GB 内存 / 100 GB 存储 / Ubuntu 20.04）→ 服务返回请求号 → 用户查询状态 → 服务返回 5 个 IP → 用户用完了 → 服务终止。

> **Provisioning（开通）= 创建配置和运行软件所需资源的过程。**

##### 基础设施即代码：声明式 vs 命令式（p294）

专业做法是用云的 API，称为 **infrastructure as code**。

| 方式 | 代表工具 | 特点 |
|---|---|---|
| **声明式** | **HashiCorp Terraform** | 建立期望状态模型，**工具与当前状态对比后行动**；**有 state 用于规划变更** |
| **命令式** | **Ansible** | **以幂等方式定义一个状态** |

> [!note] 两者的差别何时显现
> **当你想变更基础设施时**，以及**基础设施被开通工具以外的方式改变了状态时**。
> 命令式编码者**必须知道创建顺序**：network → subnet → security group → network interface → disk → VM image → VM；**声明式编码者只需知道相互依赖关系。**

> [!warning] Ansible 在云编排上的固有局限（作者诚实说明）
> - **Ansible 模块不要求是"可逆的"**；多加些功夫可以让 playbook 幂等且可撤销（用 `state: "{{ desired_state }}"` 实现 undo/redo 模式）；
> - **但 Ansible 没有用来规划变更的 state**（不像 Terraform）；
> - **当"为了做变更需要先查询基础设施状态"时，Ansible 的代码量会显著增加**。

Ansible 自带许多其他云服务的模块：**Microsoft Azure、Alibaba、Cloudscale、Digital Ocean、Google Compute Engine、Hetzner、Oracle Cloud、IBM Cloud、Rackspace、Vultr**，以及用 **oVirt、OpenStack、CloudStack、Proxmox、VMWare vSphere** 建的私有云。

> [!tip] 装 Ansible 时多数能力来自**捆绑的 collection**（版本未必最新）。**用某个具体云服务时，装上它的 collection 是合理的。**
> **如果 Table 17-1 里找不到你的厂商，去看 `community.general` collection 的文档**；**如果厂商还没发布 collection，你就得自己装对应云的 Python 库**。

Table 17-1. Cloud service collections and Python libraries：

| Cloud | Collection | Python library |
|---|---|---|
| Amazon Web Services | `amazon.aws` | `boto3` |
| Alibaba Cloud Compute Services | | `footmark` |
| Cloudscale.ch | `cloudscale_ch.cloud` | |
| CloudStack | `ngine_io.cloudstack` | `cs` |
| Digital Ocean | `community.digitalocean` | |
| Google Cloud | `google.cloud` | `google-auth`、`requests` |
| Hetzner Cloud | `hetzner.hcloud` | `hcloud-python` |
| IBM Cloud | `ibm.cloudcollection` | |
| Microsoft Azure | `azure.azcollection` | `ansible[azure]` |
| Openstack | `openstack.cloud` | |
| Oracle Cloud Infrastructure | `oracle.oci` | `oci` |
| Ovirt | `ovirt.ovirt` | |
| Packet.net | | `packet-python` |
| Rackspace | `openstack.cloud` | |
| Scaleway | `community.general` | |
| Vultr | `ngine_io.vultr` | |

> **Alibaba 那一行的 collection 列在原文为空、Python 库写成 `footmark`**（列对齐存疑，见 PDF 原文）。

#### Amazon EC2（p296）

> Ansible 有**一百多个**与 EC2 及其他 AWS 服务相关的模块，本章只讲基础。

##### Terminology 术语（p318）

| 术语 | 说明 |
|---|---|
| **Instance（实例）** | EC2 文档用它指代**虚拟机**；**从 Ansible 视角看，一个 EC2 实例就是一台主机**。注意 "creating/launching/running instances" 是"起新实例"，而 **"starting instances" 特指把已 stopped 的实例重新开机** |
| **AMI（Amazon Machine Image）** | 装好操作系统的虚拟机镜像。创建实例时**通过指定 AMI 来选择操作系统**。每个 AMI 有以 `ami-` 开头的 **AMI ID**（十六进制），如 `ami-1234567890abcdef0` |
| **Tags（标签）** | 可以给实例（以及 AMI、卷、安全组等）打的**字符串键值对元数据**，如 `Name=Staging database`、`env=staging`、`type=database` |

> [!note] AMI ID 的长度历史（考点）
> **2016 年 1 月之前**：连字符后 **8** 个字符（如 `ami-1a2b3c4d`）；
> **2016.1–2018.6**：迁移到连字符后 **17** 个字符；
> **取决于你的账号创建时间**，老资源可能是短 ID，**新建的一律是长 ID**。

> [!abstract] 标签为什么重要（本章高频）
> 1. **在 AWS 控制台给实例取名，实际上就是在打 tag**（key 就是 `Name`）——你可能在不知不觉中已经用过标签；
> 2. **标签不必唯一**（一百台实例可以有相同的 tag）；
> 3. **Ansible 的 EC2 模块经常用标签来识别资源并实现幂等**——所以本章会反复出现；
> 4. **给所有 EC2 资源加有意义的标签是好习惯，因为它本身就是一种文档。**

##### Specifying Credentials 指定凭据（p320）

**Ansible 中与 EC2 交互的部分都是调 EC2 API**——**API 不用用户名/密码**，而是用两个字符串：**access key ID** 与 **secret access key**。

```
• Sample EC2 access key ID: AKIAIOSFODNN7EXAMPLE
• Sample EC2 secret access key: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
```

通过 **IAM（Identity and Access Management）** 服务获取：创建不同权限的 IAM 用户 → 为该用户生成这两个字符串。

三种提供方式：

| 方式 | 说明 |
|---|---|
| **模块参数** | 直接传给 EC2 相关模块 |
| **环境变量** | EC2 模块与动态 inventory 插件都支持 |
| **IAM roles** | **当控制机本身就是 EC2 实例时**可用 |

###### Environment Variables（p320）

Example 17-1：

```bash
# Don't forget to replace these values with your actual credentials!
export AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE
export AWS_SECRET_ACCESS_KEY=wJatrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
export AWS_DEFAULT_REGION=us-west-2
```

> [!tip] Bas 的推荐做法（很值得抄）
> **用环境变量，这样凭据就不会出现在任何 Ansible 相关文件里。**
> Bas 把这些 export 放在一个名为 **`.env.rc`** 的文件里，**该文件用 **ansible-vault** 加密**，并在会话启动时加载（Zsh 放 `~/.zshrc`，Bash 放 `~/.bash_profile`）：
> ```bash
> export ANSIBLE_VAULT_PASSWORD_FILE=~/.apw_exe
> $(ansible-vault view ~/.ec2.rc)
> ```
> **`ANSIBLE_VAULT_PASSWORD_FILE` 指向一个可执行文件**，用来解密"存放 vault 密码的文件"。Bas 用 **GPG（GNU Privacy Guard，PGP 的开源实现）**：
> ```sh
> #!/bin/sh
> exec gpg -q -d ${HOME}/vault_pw.gpg
> ```
> **GPG 保证静态时不存未加密的敏感数据（不存在明文保存 vault 密码的文件）；GPG Agent 免去了反复输入密码的负担。**

###### Configuration Files（p321）

**不安全的替代方案**：把 EC2 凭据放进配置文件。因为 Ansible 使用 Python **Boto3** 库，所以支持 Boto3 在 **Boto 配置文件**中维护凭据的约定（格式本书不讲）。

##### Prerequisite: Boto3 Python Library（p321）

**所有 Ansible EC2 功能都要求在控制机上把 Boto3 装成 Python 系统包：**

```
# python3 -m venv --system-site-packages /usr/local
# source /usr/local/bin/activate
(local) # pip3 install boto3
```

验证 Boto3 与凭据是否正确（Example 17-2）：

```
$ python3
Python 3.6.8 (default, Sep  9 2021, 07:49:02)
[GCC 8.5.0 20210514 (Red Hat 8.5.0-3)] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import boto3
>>> ec2 = boto3.client("ec2")
>>> regions = [region["RegionName"] for region in ec2.describe_regions()["Regions"]]
>>> for r in regions:
...     print(f"  - {r}")
...
  - eu-north-1
  ...（17 个 region）
  - us-west-2
>>>
```

> [!warning] 踩坑：boto required for this module
> 浏览模块时可能撞上**为 Python 2 的 Boto 库写的遗留模块**（例如由 Ansible Core Team 而非 Amazon 维护的 `ec2` 模块），报错：
> ```
> fatal: [localhost]: FAILED! => changed=false
>   msg: boto required for this module
> ```
> **解决办法：确保 playbook 使用带前缀的 FQCN（`amazon.aws.`）——这正是第 15 章 FQCN 的意义。**

#### Dynamic Inventory 动态 inventory（p323）

如果服务器都在 EC2 上，**你不会想再维护一份 inventory 文件副本**——它会随着你起/删机器而过期。**直接用动态 inventory 插件从 EC2 拉主机信息简单得多。**

该插件属于 **`amazon.aws` collection（版本 2.2.0）**。检查已装版本：

```
$ ansible-galaxy collection list|grep amazon.aws
$ ansible-galaxy collection install amazon.aws   # 装最新
```

原来我们用 `playbooks/inventory/hosts` 文件；现在改用 **`playbooks/inventory/` 目录**，里面放 **`aws_ec2.yml`**。

Example 17-3. EC2 dynamic inventory：

```yaml
---
# Minimal example using environment variables
# Fetch all hosts in eu-central-1
plugin: amazon.aws.aws_ec2
regions:
  - eu-north-1
  - ap-south-1
  - eu-west-1
  - ap-northeast-1
  - sa-east-1
  - ca-central-1
  - ap-southeast-1
  - eu-central-1
  - us-east-1
  - us-west-1
# Ignores 403 errors rather than failing
strict_permissions: false
...
```

验证：

```
$ ansible-inventory --list|jq -r .aws_ec2
{
  "hosts": [
    "ec2-203-0-113-75.eu-central-1.compute.amazonaws.com"
  ]
}
```

> [!warning] 原文小出入：注释写 "Fetch all hosts in **eu-central-1**"，但 `regions` 列了 **10 个** region。注释应是旧版残留。

##### Inventory Caching inventory 缓存（p324）

每次执行 EC2 inventory 插件都要打一次或多次 EC2 endpoint，**可能很慢**，所以脚本可以**把信息写入本地缓存**，后续调用直接用缓存直到过期。

在 `ansible.cfg` 里改（**缓存超默认 300 秒 / 5 分钟**；想要一小时就设 3600）。Example 17-4：

```ini
[defaults]
fact_caching = jsonfile
fact_caching_connection = /tmp/ansible_fact_cache
fact_caching_timeout = 3600
[inventory]
cache = true
cache_plugin = jsonfile
cache_timeout = 3600
```

验证缓存已生成：

```
$ ls /tmp/ansible_fact_cache/
ansible_inventory_amazon.aws.aws_ec2_6b737s_3206c
```

> [!warning] 缓存的代价
> **如果你创建或销毁了实例，EC2 动态 inventory 脚本不会反映这些变化**，除非**缓存过期**或**你手动删除缓存**。

##### Defining Dynamic Groups with Tags 用标签定义动态组（p324）

动态 inventory 脚本会**自动按实例类型、安全组、密钥对、标签等属性创建组**。**EC2 标签是最方便的建组方式**，因为你可以随意定义。

用 **`keyed_groups`** 基于 AWS 返回的元数据构造额外结构：

```yaml
plugin: aws_ec2
keyed_groups:
  - prefix: tag
    key: tags
```

> [!note] 命名规则
> 打了 `type=web` 的实例 → 自动进组 **`tag_type_web`**。
> 生产 web 服务器打 `env=production` + `type=web` → 可以用 **`tag_env_production`** 和 **`tag_type_web`**，要"生产环境的 web 服务器"就用**交集语法**（第 11 章）：
> ```yaml
> hosts: tag_env_production:&tag_type_web
> ```

##### Applying Tags to Existing Resources 给已有资源打标签（p325）

理想情况下**创建时就打标签**；管理已存在的实例时，用 **`ec2_tag`** 模块补打。Example 17-5：

```yaml
---
- name: Add tags to existing instances
  hosts: localhost
  vars:
    web_production:
      - i-1234567890abcdef0
      - i-1234567890abcdef1
    web_staging:
      - i-abcdef01234567890
      - i-33333333333333333
  tasks:
    - name: Tag production webservers
      ec2_tag:
        resource: "{{ item }}"
        region: "{{ lookup('env','AWS_REGION') }}"
      args:
        tags: {type: web, env: production}
      loop: "{{ web_production }}"
    - name: Tag staging webservers
      ec2_tag:
        resource: "{{ item }}"
        region: "{{ lookup('env','AWS_REGION') }}"
      args:
        tags: {type: web, env: staging}
      loop: "{{ web_staging }}"
...
```

> [!note] **YAML** 内联字典
> `{type: web, env: production}` 是内联写法（为了紧凑）；常规写法同样可以：
> ```yaml
> tags:
>   type: web
>   env: production
> ```

##### Nicer Group Names 更好听的组名（p325）

Lorin 不喜欢 `tag_type_web`，想直接叫 `web`。做法：在 `playbooks/inventory/` 里**再加一个传统的 inventory 文件 `hosts`**（Example 17-6）：

```ini
[web:children]
tag_type_web
[tag_type_web]
```

> 之后就可以在 play 里把 **`web`** 当组用了（**groups of groups** 语法，见第 4 章；第二个空段声明 `tag_type_web` 存在）。

#### Virtual Private Clouds VPC（p326）

**2006 年 EC2 刚上线时，所有实例都在同一个扁平网络里**（每台实例都有私有 IP 和公网 IP）。**2009 年亚马逊推出 VPC**：用户可以控制实例如何组网、是否可从互联网访问。

> [!note] VPC 要点
> - **VPC = 一张隔离的网络**；创建时指定 IP 段，**必须是私有地址段的子集**（`10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`）；
> - **把 VPC 切成子网（subnet）**，子网的 IP 段是 VPC 段的子集；
> - **启动实例时把它分配到某个子网的 VPC 里**；可配置子网让实例拿到公网或私有 IP；
> - 还可以定义**路由表**（子网间路由）与**互联网网关**（子网到互联网）。

##### Configuring ansible.cfg for Use with ec2（p326）

Lorin 用 Ansible 配置 EC2 实例时会在 `ansible.cfg` 里加：

```ini
[defaults]
remote_user = ec2-user
host_key_checking = False
```

> **按镜像不同，SSH 用户可能是 `ec2-user`、`ubuntu` 或 `centos`；Lorin 关掉 host-key 检查，因为他事先不知道新实例的 host key。**（脚注：其实可以通过查询 EC2 的实例 console output 拿到 host key，但他从没写过解析脚本。）

#### Launching New Instances 启动新实例（p327）

**`amazon.aws.ec2_instance`** 模块用来启动新实例。**它是 Ansible 中最复杂的模块之一，因为支持的参数极多。**

Example 17-7. Action to create an EC2 instance：

```yaml
- name: Configure and start EC2 instance
  amazon.aws.ec2_instance:
    name: 'web1'
    image_id: 'ami-0e8286b71b81c3cc1'
    instance_type: 't2.micro'
    key_name: 'ec2key'
    region: "{{ lookup('env', 'AWS_REGION') }}"
    security_group: "{{ security_group }}"
    network:
      assign_public_ip: true
    tags:
      type: web
      env: production
    volumes:
      - device_name: /dev/sda1
        ebs:
          volume_size: 16
          delete_on_termination: true
    wait: true
    register: ec2
```

| 参数 | 含义 |
|---|---|
| **`image_id`** | **必须指定**。AMI ID；示例 `ami-0e8286b71b81c3cc1` 是 **64 位 CentOS 7** |
| **`instance_type`** | CPU 核数 / 内存 / 存储的组合。**EC2 不允许任意组合**，只能从亚马逊定义的实例类型里选。`t2.micro` = 64 位、**1 核、1 GB RAM、EBS 存储** |
| **`key_name`** | 已注册的 SSH 密钥对名称。**起第一台服务器前必须先创建或上传一个密钥对并注册名字** |
| **`region`** | 数据中心位置（示例从 `AWS_REGION` 环境变量取） |
| **`security_group`** | 与实例关联的防火墙规则列表（决定入站/出站连接，如 web 服务监听 80/443、Ansible 用 22） |
| **`network.assign_public_ip`** | 希望有公网 IP |
| **`tags`** | 键值对元数据 |
| **`volumes`** | 挂载的 EBS 卷（`device_name`、`volume_size`、`delete_on_termination`） |
| **`wait`** | 见后文"等待服务器就绪" |

> [!tip] 命令行终止实例（知道 instance ID 时）
> ```
> $ ansible localhost -m amazon.aws.ec2_instance -a \
> 'instance_id=i-01176c6682556a360' \
> -a state=absent'
> ```

> [!warning] 原文不一致
> Example 17-7 里 `key_name` 是 **`ec2key`**，但后文"EC2 Key Pairs"小节却说"我们假设 Amazon 已经知道一个名为 **`mykey`** 的 SSH 密钥对"。**两处名字对不上**（后面的上传示例用的是 `ec2key`）。
> 另外，正文讲解 `tags` 时展示的是 `Name: ansiblebook` + `type: web` + `env: production`，而 Example 17-7 里只有 `type` 和 `env`——**少了 `Name`**。

#### EC2 Key Pairs 密钥对（p328）

##### Creating a New Key 创建密钥（p329）

用带 passphrase 的 **ed25519** 密钥对，并加大暴力破解成本（`-a 100`）：

```
$ ssh-keygen -t ed25519 -a 100 -C '' -f ~/.ssh/ec2-user
```

公钥保存在 `~/.ssh/ec2-user.pub`，只有一行，形如：

```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOvcnUtQI2wd4GwfOL4RckmwTinG1Zw7ia96EpVObs9x
```

##### Uploading Your Public Key 上传公钥（p329）

> [!warning] **只上传公钥；私钥绝不与任何人共享，也不要把你用的公钥记进日志。隐私和安全很重要。**

```yaml
---
- name: Register SSH keypair
  hosts: localhost
  gather_facts: false
  tasks:
    - name: Upload public key
      amazon.aws.ec2_key:
        name: ec2key
        key_material: "{{ item }}"
        state: present
        force: true
      no_log: true
      with_file:
        - ~/.ssh/ec2key.pub
...
```

> [!note] 两个技巧
> 1. **`with_file:`** —— 第 10 章的 file lookup 循环形式，读取本地公钥文件内容；
> 2. **`no_log: true`** —— **防止密钥内容被打进日志**（呼应第 10 章 vault 小节"敏感数据要自己设 no_log"）。

#### Security Groups 安全组（p329）

Example 17-7 假设安全组 `my_security_group` 已存在；可以用 **`amazon.aws.ec2_group`** 先确保它存在。

**安全组类似防火墙规则**：规定谁可以、以什么方式连到机器。Example 17-8 允许任何互联网主机连 80/443；**22 端口示例里也放开了 `0.0.0.0/0`，但你大概会想限制到已知地址**；**出站允许 80/443，因为需要下载软件包**（更安全的替代是**只允许访问某个仓库或过滤代理服务器**）。

Example 17-8. Security groups：

```yaml
- name: Configure SSH security group
  amazon.aws.ec2_group:
    name: my_security_group
    description: SSH and Web Access
    rules:
      - proto: tcp
        from_port: 22
        to_port: 22
        cidr_ip: '0.0.0.0/0'
      - proto: tcp
        from_port: 80
        to_port: 80
        cidr_ip: 0.0.0.0/0
      - proto: tcp
        from_port: 443
        to_port: 443
        cidr_ip: 0.0.0.0/0
    rules_egress:
      - proto: tcp
        from_port: 443
        to_port: 443
        cidr_ip: 0.0.0.0/0
      - proto: tcp
        from_port: 80
        to_port: 80
        cidr_ip: 0.0.0.0/0
```

Table 17-2. Security group rule parameters：

| Parameter | Description |
|---|---|
| `proto` | IP 协议（`tcp`、`udp`、`icmp`）或 **`all`**（允许所有协议和端口） |
| `cidr_ip` | 允许连接的 IP 子网，用 **CIDR** 表示法 |
| `from_port` | 允许端口范围的**第一个**端口 |
| `to_port` | 允许端口范围的**最后一个**端口 |

##### Permitted IP Addresses 允许的 IP（p331）

用 **CIDR（classless interdomain routing）** 表示法指定子网。**`203.0.113.0/24`** 表示**前 24 位必须与 `203.0.113.0` 的前 24 位相同**——即 `203.0.113.0` ~ `203.0.113.255` 都在子网内（**注意 0 和 255 不能分配给主机**）。

> **`0.0.0.0/0` = 任何 IP 都可以连接。**
> > [!note] 示例地址 203.0.113.0/24 对应保留给示例用的特殊地址段 **TEST-NET-3**——"**IP 子网里的 example.com**"。

##### Security Group Ports 端口（p331）

EC2 允许指定**端口范围**，例如 5900–5999（**VNC** 远程桌面，是少数"指定端口范围"确实有意义的场景）。

> **但我们几乎从不指定范围，更多时候要放开不连续的端口（如 80 和 443）**——所以**几乎在所有情况下 `from_port` 与 `to_port` 都相同**。

#### Getting the Latest AMI 获取最新 AMI（p331）

硬编码 AMI 的问题：**Canonical（Ubuntu 项目的运营公司）频繁做小更新，每次都生成一个新 AMI**——昨天 `ami-0d527b8c289b4af7f` 是最新的 Ubuntu 20.04，明天就不一定了。

用 **`amazon.aws.ec2_ami_info`** 按过滤条件（架构、镜像名等）检索 AMI 列表。Example 17-9（找最新的 64 位 **Ubuntu Focal 20.04**、EBS 后端、SSD）：

```yaml
---
- name: Find latest Ubuntu image on Amazon EC2
  hosts: localhost
  gather_facts: false
  tasks:
    - name: Gather information on Ubuntu AMIs published by Canonical
      amazon.aws.ec2_ami_info:
        owners: 099720109477
        filters:
          name: "ubuntu/images/hvm-ssd/ubuntu-focal-20.04-*"
          architecture: "x86_64"
          root-device-type: "ebs"
          virtualization-type: "hvm"
          state: "available"
      register: ec2_ami_info
    - name: Sort the list of AMIs by date for the latest image
      set_fact:
        latest_ami: |
          {{ ec2_ami_info.images | sort(attribute='creation_date') | last }}
    - name: Display the latest AMI ID
      debug:
        var: latest_ami.image_id
...
```

> [!note] 三个要点
> 1. **`owners: 099720109477`** —— Canonical 的 AWS 账号 ID（只查官方发布的镜像）；
> 2. **Ubuntu 的镜像名总是以日期戳结尾**（如 `...-amd64-server-20211129`），**`name` 过滤器支持 `*` glob**；
> 3. **排序取最后一个**：`| sort(attribute='creation_date') | last`。
> 
> **每个发行版的 AMI 命名策略不同**——要部署非 Ubuntu 的发行版，得自己去研究合适的搜索串。

#### Create a New Instance and Add It to a Group 建实例并加组（p334）

有时想**一个 playbook 里先起实例、再对新实例跑配置**。麻烦在于：**跑 playbook 之前，这台主机还不存在**；**关掉 inventory 缓存也没用**，因为 **Ansible 只在 playbook 执行开始时调用一次动态 inventory 脚本——那时主机还不存在**。

解决：**用 `add_host` 模块把实例加进组**（Example 17-10）：

```yaml
- name: Create an ubuntu instance on Amazon EC2
  hosts: localhost
  gather_facts: false
  tasks:
    - name: Configure and start EC2 instance
      amazon.aws.ec2_instance:
        name: 'web1'
        image_id: "{{ latest_ami.image_id }}"
        instance_type: "{{ instance_type }}"
        key_name: "{{ key_name }}"
        security_group: "{{ security_group }}"
        network:
          assign_public_ip: true
        tags: {type: web, env: production}
        volumes:
          - device_name: /dev/sda1
            ebs:
            volume_size: 16
            delete_on_termination: true
        wait: true
      register: ec2
    - name: Add the instances to the web and production groups
      add_host:
        hostname: "{{ item.public_dns_name }}"
        groupname:
          - web
          - production
      loop: "{{ ec2.instances }}"
    - name: Configure Web Server
      hosts: web:&production
      become: true
      gather_facts: true
      remote_user: ubuntu
      roles:
        - webserver
```

> [!note] `add_host` 的意义
> **在 playbook 运行期间动态地把新主机加进组**（`groupname` 可以是列表），然后**下一个 play 就能用 `web:&production`（交集）选中它们**。这是第 4 章 `add_host` 的真实用武之地。

##### Returned Information 返回值（p334）

`amazon.aws.ec2_instance` 返回一个**含大量实例信息的字典**。**查文档请用（而不是 Google）：**

```
$ ansible-doc amazon.aws.ec2_instance
```

#### Waiting for the Server to Come Up 等服务器起来（p334）

创建实例需要时间，**提交创建请求后不能立刻跑 playbook**。实例由多个部件组成、依次创建，所以要等待。

> [!note] 两级等待（考点）
> 1. **`wait: true`** —— 让 ec2 任务**直到实例进入 running 状态才返回**；
> 2. **但这还不够**——**还要等到 SSH 服务器启动并开始接受连接**，用 **`wait_for`**：

```yaml
- name: Wait for EC2 instance to be ready
  wait_for:
    host: "{{ item.public_dns_name }}"
    port: 22
    search_regex: OpenSSH
    delay: 60
  loop: "{{ ec2.instances }}"
  register: wait
```

Example 17-11. Ubuntu 上 SSH 服务器初次响应：

```
SSH-2.0-OpenSSH_8.2p1 Ubuntu-4ubuntu0.3
```

> [!warning] 为什么不能只查端口 22 是否在监听
> **有时 SSH 服务器已经监听 22 但尚未完全可用**。**用 `search_regex: OpenSSH` 匹配初始响应字符串**，确保 wait_for 只在 SSH 真正就绪后返回。
> **示例用 `delay: 60`（一分钟），因为公网 DNS 名还需要额外时间生效。**

#### Putting It All Together 完整示例（p335）

Example 17-12. `ec2-example.yml`: complete EC2 playbook（**幂等**：可安全重复运行，只在实例不存在时创建）：

```yaml
---
- name: Provision Ubuntu Web Server on Amazon EC2
  hosts: localhost
  gather_facts: false
  vars:
    instance_type: t2.micro
    key_name: ec2key
    aws_region: "{{ lookup('env', 'AWS_REGION') }}"
    security_group: my_security_group
  tasks:
    - name: Upload public key ec2key.pub
      amazon.aws.ec2_key:
        name: "{{ key_name }}"
        key_material: "{{ item }}"
        state: present
        force: true
      no_log: true
      with_file:
        - ~/.ssh/ec2key.pub
    - name: Configure my_security_group
      amazon.aws.ec2_group:
        name: "{{ security_group }}"
        region: "{{ aws_region }}"
        description: SSH and Web Access
        rules:
          - proto: tcp
            from_port: 22
            to_port: 22
            cidr_ip: '0.0.0.0/0'
          - proto: tcp
            from_port: 80
            to_port: 80
            cidr_ip: 0.0.0.0/0
          - proto: tcp
            from_port: 443
            to_port: 443
            cidr_ip: 0.0.0.0/0
        rules_egress:
          - proto: tcp
            from_port: 443
            to_port: 443
            cidr_ip: 0.0.0.0/0
          - proto: tcp
            from_port: 80
            to_port: 80
            cidr_ip: 0.0.0.0/0
    - name: Gather information on Ubuntu AMIs published by Canonical
      amazon.aws.ec2_ami_info:
        region: "{{ aws_region }}"
        owners: 099720109477
        filters:
          name: "ubuntu/images/hvm-ssd/ubuntu-focal-20.04-*"
          architecture: "x86_64"
          root-device-type: "ebs"
          virtualization-type: "hvm"
          state: "available"
      register: ec2_ami_info
    - name: Sort the list of AMIs by date for the latest image
      set_fact:
        latest_ami: |
          {{ ec2_ami_info.images | sort(attribute='creation_date') | last }}
    - name: Configure and start EC2 instance
      amazon.aws.ec2_instance:
        region: "{{ aws_region }}"
        name: 'web1'
        image_id: "{{ latest_ami.image_id }}"
        instance_type: "{{ instance_type }}"
        key_name: "{{ key_name }}"
        security_group: "{{ security_group }}"
        network:
          assign_public_ip: true
        tags:
          type: web
          env: production
        volumes:
          - device_name: /dev/sda1
            ebs:
              volume_size: 16
              delete_on_termination: true
        wait: true
      register: ec2
    - name: Wait for EC2 instance to be ready
      wait_for:
        host: "{{ item.public_dns_name }}"
        port: 22
        search_regex: OpenSSH
        delay: 30
      loop: "{{ ec2.instances }}"
      register: wait
    - name: Add the instances to the web and production groups
      add_host:
        hostname: "{{ item.public_dns_name }}"
        groupname:
          - web
          - production
      loop: "{{ ec2.instances }}"
    - name: Configure Web Server
      hosts: web:&production
      become: true
      gather_facts: true
      remote_user: ubuntu
      roles:
        - ssh
        - webserver
...
```

> [!note] 七步流水线
> 上传公钥 → 建安全组 → 查最新 AMI → 起实例（`wait: true`）→ `wait_for` 等 SSH → `add_host` 加组 → 第二个 play 用 `web:&production` 配置。
> 
> [!warning] 原文不一致
> 前一小节的 `wait_for` 用 **`delay: 60`**（正文说"延迟一分钟"），Example 17-12 里是 **`delay: 30`**。

#### Specifying a Virtual Private Cloud 指定 VPC（p336）

前面都是把实例起进**默认 VPC**。Ansible 也可以**创建新 VPC 并把实例起进去**。

Example 17-13. `create-vpc.yml`（建 VPC + 互联网网关 + 两个子网 + 一张经网关出站的路由表）：

```yaml
---
- name: Create a Virtual Private Cloud (VPC)
  hosts: localhost
  gather_facts: false
  vars:
    aws_region: "{{ lookup('env', 'AWS_REGION') }}"
  tasks:
    - name: Create a vpc
      amazon.aws.ec2_vpc_net:
        region: "{{ aws_region }}"
        name: "Book example"
        cidr_block: 10.0.0.0/16
        tags:
          env: production
      register: result
    - name: Set vpc_id as fact
      set_fact:
        vpc_id: "{{ result.vpc.id }}"
    - name: Add gateway
      amazon.aws.ec2_vpc_igw:
        region: "{{ aws_region }}"
        vpc_id: "{{ vpc_id }}"
    - name: Create web subnet
      amazon.aws.ec2_vpc_subnet:
        region: "{{ aws_region }}"
        vpc_id: "{{ vpc_id }}"
        cidr: 10.0.0.0/24
        tags:
          env: production
          tier: web
    - name: Create db subnet
      amazon.aws.ec2_vpc_subnet:
        region: "{{ aws_region }}"
        vpc_id: "{{ vpc_id }}"
        cidr: 10.0.1.0/24
        tags:
          env: production
          tier: db
    - name: Set routes
      amazon.aws.ec2_vpc_route_table:
        region: "{{ aws_region }}"
        vpc_id: "{{ vpc_id }}"
        tags:
          purpose: permit-outbound
        subnets:
          - 10.0.0.0/24
          - 10.0.1.0/24
        routes:
          - dest: 0.0.0.0/0
            gateway_id: igw
...
```

**这些命令每个都是幂等的，但幂等判定机制各不相同**（Table 17-3）：

| Module | Idempotence check |
|---|---|
| `ec2_vpc_net` | **name 和 CIDR** 选项 |
| `ec2_vpc_igw` | **是否存在互联网网关** |
| `ec2_vpc_subnet` | **`vpc_id` 和 CIDR** 选项 |
| `ec2_vpc_route_table` | **`vpc_id` 和 tags**（注：若 `lookup` 设为 `id`，则用 `route_table_id` 而非 tags） |

> [!warning] 两个陷阱
> 1. **如果幂等检查匹配到多个实体，Ansible 会让该模块失败**；
> 2. **如果 `ec2_vpc_route_table` 不指定 tags，每次执行都会新建一张路由表**（所以它必须靠 tags 判定）。

> [!warning] 原文笔误
> VPC 小节正文说两个子网是 **`10.0.0.0/24` 和 `10.0.10/24`**（后者缺了一段、应为 `10.0.1.0/24`）；Example 17-13 里是正确的 `10.0.1.0/24`。

Example 17-14. EC2 security groups（web / db / ssh / outbound 四组）：

```yaml
---
- name: Create EC2 Security Groups
  hosts: localhost
  vars:
    aws_region: "{{ lookup('env', 'AWS_REGION') }}"
    database_port: 5432
    cidrs:
      web: 10.0.0.0/24
      db: 10.0.1.0/24
      ssh: 203.0.113.0/24
  tasks:
    - name: DB security group
      amazon.aws.ec2_group:
        name: db
        region: "{{ aws_region }}"
        description: allow database access for web servers
        vpc_id: "{{ vpc_id }}"
        rules:
          - proto: tcp
            from_port: "{{ database_port }}"
            to_port: "{{ database_port }}"
            cidr_ip: "{{ cidrs.web }}"
    - name: Web security group
      amazon.aws.ec2_group:
        name: web
        region: "{{ aws_region }}"
        description: allow http and https access to web servers
        vpc_id: "{{ vpc_id }}"
        rules:
          - proto: tcp
            from_port: 80
            to_port: 80
            cidr_ip: 0.0.0.0/0
          - proto: tcp
            from_port: 443
            to_port: 443
            cidr_ip: 0.0.0.0/0
    - name: SSH security group
      amazon.aws.ec2_group:
        name: ssh
        region: "{{ aws_region }}"
        description: allow ssh access
        vpc_id: "{{ vpc_id }}"
        rules:
          - proto: tcp
            from_port: 22
            to_port: 22
            cidr_ip: "{{ cidrs.ssh }}"
            
    - name: Outbound security group
      amazon.aws.ec2_group:
        name: outbound
        description: allow outbound connections to the internet
        region: "{{ aws_region }}"
        vpc_id: "{{ vpc_id }}"
        rules_egress:
          - proto: all
            cidr_ip: 0.0.0.0/0
...
```

> [!note] 设计意图
> **db 组只允许来自 web 子网的 5432**；**web 组对互联网开 80/443**；**ssh 组只放行 `cidrs.ssh`（203.0.113.0/24＝你所在位置）**；**outbound 组用 `proto: all` 放行全部出站**（为了装包）。
> **`vpc_id` 应该是缓存的 fact，或通过命令行 extra variable 传入。**

##### Dynamic Inventory and VPC（p340）

使用 VPC 时，常把一些实例放在**不可从互联网路由的私有子网**里——**这些实例没有公网 IP**。此时**你可能想从 VPC 内部的一台实例上跑 Ansible**。
**动态 inventory 脚本足够聪明：对没有公网 IP 的 VPC 实例，它会返回内网 IP 地址。**

#### Conclusion 小结（p340）

Ansible 对 EC2 及其他 AWS 服务的支持还更多；**"Ansible + EC2"大到够写一整本书——Yan Kurniawan 就写了：《Ansible for AWS》（Packt, 2016）**。消化完本章，你应能不太费力地上手其余模块。

> [!question] 第 17 章自测
> 1. IaaS / PaaS / SaaS 三层的边界？IaaS 云提供哪三类接口（EC2 对应什么）？
> 2. Provisioning 的定义？**声明式（Terraform）与命令式（Ansible）**在云编排上的核心差别？Ansible 缺什么（state）？
> 3. 找不到厂商 collection 时怎么办？Table 17-1 里 AWS / Azure / GCP / OpenStack 的 collection 与 Python 库分别是什么？
> 4. EC2 三个基础术语（instance / AMI / tag）？AMI ID 的长度历史？
> 5. **为什么 Ansible 的 EC2 模块依赖 tag 实现幂等**？给实例"取名"本质上是什么？
> 6. EC2 凭据的三种提供方式？Bas 推荐的"vault + GPG"方案具体怎么搭？
> 7. 报 `boto required for this module` 是什么原因、怎么修？
> 8. 动态 inventory 用什么插件、属于哪个 collection？缓存默认多久、怎么改成一小时？**缓存带来的副作用**？
> 9. `keyed_groups` 怎么把 tag 变成组？`tag_type_web` 的命名规则？如何用交集选中"生产的 web"？
> 10. 想让组名叫 `web` 而不是 `tag_type_web` 要怎么做（写什么文件）？
> 11. VPC 的 IP 段必须取自哪三个私有段？子网、路由表、互联网网关各是什么角色？
> 12. `ec2_instance` 的 `image_id` / `instance_type` / `key_name` / `security_group` / `wait` 各是什么？
> 13. 为什么"只用 wait: true 不够"？`wait_for` 的 `search_regex: OpenSSH` 解决什么问题？
> 14. 硬编码 AMI 有什么问题？`ec2_ami_info` + `sort(attribute='creation_date') | last` 的思路？
> 15. **为什么关掉 inventory 缓存也救不了"刚创建的实例"**？`add_host` 怎么解决？
> 16. Table 17-3 里四个 VPC 模块各自的幂等判定依据？`ec2_vpc_route_table` 不打 tags 会怎样？
> 17. 私有子网里的实例没有公网 IP 时，动态 inventory 会返回什么？

## 第四部分 扩展与工程实践：回调 / 自定义模块 / 提速 / 网络 / CI / AAP / 最佳实践（第 18-24 章）

> [!tip] 这一部分的主线
> 从第 18 章起进入"**扩展 Ansible 本身 + 把它放进工程流程**"：**回调插件**（18）→ **自定义模块**（19）→ **提速**（20）→ **网络与安全**（21）→ **CI/CD**（22）→ **AAP 平台**（23）→ **最佳实践收拢**（24）。
> 复习重点：**哪些能力是"插件"实现的**（callback / lookup / filter / strategy / inventory 都是插件），以及**Ansible 从"命令行工具"走向"平台"的路径**。

### 第 18 章 Callback Plug-ins 回调插件（p321）

> [!tip] 本章定位
> **回调插件可以在 Ansible 事件发生时执行自定义动作**（例如一个 play 开始、或某台主机上的任务完成）。
> 用途举例：**发一条 Slack 消息、往远程日志服务器写一条记录**。
> **事实上，你执行 playbook 时在终端里看到的输出，本身就是一个回调插件实现的。**

Ansible 支持三类回调插件：

| 类型 | 说明 |
|---|---|
| **Stdout 插件** | 控制**输出到终端的格式** |
| **Notification 插件** | 通知类动作 |
| **Aggregate 插件** | 聚合类动作 |

> Ansible 的实现**并不区分 notification 与 aggregate 插件**，它们能执行各种各样的动作。

#### Stdout Plug-ins（p321）

> [!note] 关键约束
> **同一时刻只能有一个 stdout 插件生效。** 通过 `ansible.cfg` 的 `[defaults]` 段里的 **`stdout_callback`** 指定。

示例（选 `yaml` 插件，让日志更易读）：

```ini
[defaults]
stdout_callback = yaml
```

查看你安装的版本里有哪些插件：

```
$ ansible-doc -t callback -l
```

Table 18-1. Stdout plug-ins（Bas 觉得有意思的几个）：

| Name | Description | Python requirement |
|---|---|---|
| `ara` | **ARA Records Ansible** | `ara[server]` |
| `debug` | 格式化的 stdout/stderr 显示 | |
| `default` | 默认 Ansible 屏幕输出 | |
| `dense` | **覆盖输出而不是滚动**（Ansible 2.3 新增） | |
| `json` | JSON 输出 | |
| `minimal` | 以极简格式显示任务结果 | |
| `null` | **完全不显示输出** | |
| `oneline` | 类似 minimal，但**打成一行** | |
| `actionable` | **已在 Ansible 2.11 移除**。改用 default 插件 + `display_skipped_hosts = false` 与 `display_ok_hosts = false` | |

##### ARA（p344）

**ARA Records Ansible（ARA，又是一个递归缩写）不只是一个回调插件**：**它通过保存 `ansible` 与 `ansible-playbook` 命令的详细、细粒度结果来提供报告**（无论你在哪里运行它们）。

> [!info] 建议复习原书图表：第 322 页 - 图 18-1 Recording data from Ansible to a database by ARA
> 一句话概括：**ARA 把 Ansible 的运行数据记录进数据库**。
> 核心结论是**如果整个团队都用 ARA，所有人都能看到正在发生什么**——它把"本机终端里的一次性输出"变成**可共享、可回溯的记录**。

最简单的部署是**记录进一个 SQLite 文件**；也可以跑一个 **Django 站点**用浏览器查看，或用 API、CLI 客户端。**用你跑 Ansible 的那个 Python 来装 ARA**：

```
$ pip3 install --user "ara[server]"
$ export ANSIBLE_CALLBACK_PLUGINS="$(python3 -m ara.setup.callback_plugins)"
# ... run playbooks or ad-hoc ...
$ ara-manage runserver
```

##### debug（p344）

`debug` 插件让**命令的 stdout（正常输出）与 stderr（错误输出）更易读**，对调试很有帮助。默认插件下输出很难读：

```
TASK [Clone repository] **********************************************************
fatal: [one]: FAILED! => {"changed": false, "cmd": "/usr/bin/git clone --origin 
origin '' /tmp/mezzanine_example", "msg": "Cloning into '/tmp/mezzanine_example'...
\n/private/tmp/mezzanine_example/.git: Permission denied", "rc": 1, "stderr": 
"Cloning into '/tmp/mezzanine_example'...\n/private/tmp/mezzanine_example/.git: 
Permission denied\n", "stderr_lines": ["Cloning into '/tmp/mezzanine_example'...", 
"/private/tmp/mezzanine_example/.git: Permission denied"], "stdout": "",
"stdout_lines": []}
```

换成 debug 插件后：

```
TASK [Clone repository] **********************************************************
fatal: [one]: FAILED! => {
    "changed": false,
    "cmd": "/usr/bin/git clone --origin origin '' /tmp/mezzanine_example",
    "rc": 1
}
STDERR:
Cloning into '/tmp/mezzanine_example'...
/private/tmp/mezzanine_example/.git: Permission denied
MSG:
Cloning into '/tmp/mezzanine_example'...
/private/tmp/mezzanine_example/.git: Permission denied
```

> [!note] 这就是第 8 章 "Humane Error Messages" 提到的那个插件：**把挤成一坨 JSON 的 `msg`/`stderr` 拆成可读的 STDERR / MSG 段落。**

##### default（p345）

不配置 `stdout_callback` 时，default 插件把任务格式化成：

```
TASK [Clone repository] ********************************************************
changed: [one]
```

##### dense（p345）

**总是显示两行输出，覆盖已有行而不是滚动**：

```
PLAY 1: LOCAL
task 1: one
```

##### json（p345）

生成**机器可读的 JSON**，便于用脚本处理 Ansible 输出。

> [!warning] 注意：**该回调在整本 playbook 执行完之前不会产生输出**（JSON 输出太长，书中未展示）。

##### minimal（p346）

几乎不对 Ansible 事件返回的结果做处理：

```
 one | CHANGED => {
    "after": "2c19a94be566058e4430c46b75e3ce9d17c25f56",
    "before": null,
    "changed": true
}
```

##### null（p346）

**完全不显示任何输出。**

##### oneline（p346）

类似 minimal，但**打成一行**（书中因排版折成多行）：

```
one | CHANGED => {"after": "2c19a94be566058e4430c46b75e3ce9d17c25f56","before": ...
```

#### Notification and Aggregate Plug-ins（p346）

其他插件执行各种动作，例如**记录执行时间**、**发送 Slack 通知**。

> [!note] 与 stdout 插件的关键区别
> **可以同时启用多个这类插件**（stdout 插件只能一个）。在 `ansible.cfg` 里把 **`callback_whitelist`** 设为逗号分隔的列表：

```ini
[defaults]
callback_whitelist = mail, slack
```

> **`callback_whitelist` 会被规范化为 `callback_enabled`。**（与第 11 章 `profile_tasks` 那处提示一致。）

**多数插件有配置选项，可通过环境变量或 `ansible.cfg` 设置。** Bas **偏好放在 `ansible.cfg`**，理由是**不污染环境变量**，而且 **`ansible.cfg` 可以进源码控制，方便用户/开发者共享这些设置**。

查看某个回调插件的选项：

```
$ ansible-doc -t callback plugin
```

Table 18-2. Other plug-ins：

| Name | Description | Python requirement |
|---|---|---|
| `foreman` | 发通知到 Foreman | `requests` |
| `jabber` | 发通知到 Jabber | `xmpppy` |
| `junit` | 写 **JUnit 格式 XML 文件** | `junit_xml` |
| `log_plays` | **按主机**记录 playbook 结果 | |
| `logentries` | 发通知到 Logentries | `certifi`、`flatdict` |
| `logstash` | 把结果发给 Logstash | `logstash` |
| `mail` | **任务失败时发邮件** | |
| `nrdp` | 把任务结果 POST 到 **Nagios** 服务器 | |
| `say` | 用**软件语音合成**播报 | |
| `profile_roles` | 给 **role** 加计时信息 | |
| `profile_tasks` | 给 **task** 加计时信息 | |
| `slack` | 发通知到 Slack | `prettytable` |
| `splunk` | 把任务结果事件发给 Splunk | |
| `timer` | 给 play 统计加总时长 | |

##### Python Requirements（p347）

**许多插件需要在 Ansible 控制机上装一两个 Python 库**（见 Table 18-2）。**装在你跑 Ansible 的那个 Python 里**，例如 Slack 需要 `prettytable`：

```
$ pip3 install prettytable
```

##### foreman（p347）

向 **Foreman** 发通知。配置项放在 `ansible.cfg` 的 **`[callback_foreman]`** 组（Table 18-3）：

| Environment var | Description | Default |
|---|---|---|
| `url` | Foreman 服务器 URL | `http://localhost:3000` |
| `client_cert` | HTTPS 时用 X509 证书认证 | `/etc/foreman/client_cert.pem` |
| `client_key` | 对应的私钥 | `/etc/foreman/client_key.pem` |
| `verify_certs` | 是否校验 Foreman 证书（**1** = 用已装 CA 校验，**路径** = 指定 CA bundle，**0** = 关闭校验） | `1` |

##### jabber（p347）

**注意：jabber 插件的所有配置项都没有默认值，且只能通过环境变量设置**（Table 18-4）：

| Environment var | Description |
|---|---|
| `JABBER_SERV` | Jabber 服务器主机名 |
| `JABBER_USER` | 认证用 Jabber 用户名 |
| `JABBER_PASS` | 认证用密码 |
| `JABBER_TO` | 接收通知的 Jabber 用户 |

##### junit（p347）

把 playbook 执行结果写成 **JUnit 格式的 XML 文件**（**这是把 Ansible 接进 CI 报表的关键插件**）。配置用环境变量（Table 18-5）：

| Environment var | Description | Default |
|---|---|---|
| `JUNIT_OUTPUT_DIR` | 文件输出目录 | `~/.ansible.log` |
| `JUNIT_TASK_CLASS` | 输出方式：每个 YAML 文件一个类 | `false` |
| `JUNIT_FAIL_ON_CHANGE` | **把任何报 changed 的任务视为 JUnit 测试失败** | `false` |
| `JUNIT_FAIL_ON_IGNORE` | 即使设了 `ignore_on_error`，也把失败任务视为 JUnit 测试失败 | `false` |
| `JUNIT_HIDE_TASK_ARGUMENTS` | 隐藏任务参数 | `false` |
| `JUNIT_INCLUDE_SETUP_TASKS_IN_REPORT` | setup 任务是否进最终报告 | `true` |

Table 18-6. Ansible 任务结果 → JUnit 报告的映射：

| Ansible task output | JUnit report |
|---|---|
| `ok` | **pass** |
| 任务名里带 **EXPECTED FAILURE** 的失败 | **pass** |
| 因异常失败 | **error** |
| 其他原因失败 | **failure** |
| `skipped` | **skipped** |

> [!tip] 两个很实用的开关
> - **`JUNIT_FAIL_ON_CHANGE=true`** —— 在 CI 里做**幂等性回归**：只要 playbook 第二次跑还报 changed，就让流水线失败；
> - 任务名里写 **EXPECTED FAILURE** 可以让"预期中的失败"仍然算 pass。

##### log_plays（p349）

把结果记录到 **`log_folder`** 下的日志文件，**每台主机一个日志文件**。

##### logentries（p349）

生成 JSON 对象并通过 **TCP** 发给 Logentries，用于**审计/调试**。配置项放在 **`[callback_logentries]`**（Table 18-7）：

| Config item | Description | Default |
|---|---|---|
| `token` | Logentries token | (None) |
| `api` | Logentries endpoint 主机名 | `data.logentries.com` |
| `port` | 端口 | `80` |
| `tls_port` | TLS 端口 | `443` |
| `use_tls` | 是否用 TLS | `false` |
| `flatten` | 展平结果 | `false` |

##### logstash（p349）

向 Logstash 报告 facts 与任务事件。配置项放在 **`[callback_logstash]`**（Table 18-8）：

| Config item | Description | Default |
|---|---|---|
| `format_version` | 日志格式 | `v1` |
| `server` | Logstash 服务器主机名 | `localhost` |
| `port` | 端口 | `5000` |
| `pre_command` | 运行前执行的命令，结果放到 `ansible_pre_command_output` 字段 | `null` |
| `type` | 消息类型 | `ansible` |

##### mail（p350）

**任务在某台主机上失败时发邮件**。配置项放在 **`[callback_mail]`**（Table 18-9）：

| Environment var | Description | Default |
|---|---|---|
| `bcc` | 密送收件人 | `null` |
| `cc` | 抄送收件人 | `null` |
| `mta` | 邮件传输代理 | `localhost` |
| `mtaport` | MTA 端口 | `25` |
| `sender` | 发件人 | `null` |
| `to` | 收件人 | `root` |

##### profile_roles（p350）

聚合 **role 级别**的性能剖析信息。

##### profile_tasks（p350）

生成**每个任务的执行时间 + playbook 总执行时间**的汇总：

```
Wednesday 11 August 2021  23:00:43 +0200 (0:00:00.910)       0:01:26.498 ******
===============================================================================
Install apt packages --------------------------------------------------- 83.50s
Gathering Facts --------------------------------------------------------- 1.46s
Check out the repository on the host ------------------------------------ 0.91s
Create project path ----------------------------------------------------- 0.40s
Create a logs directory ------------------------------------------------- 0.21s
```

任务运行期间也会输出计时信息，包含三段：

| 段 | 含义 |
|---|---|
| 任务开始的**日期时间** | 如 `Wednesday 11 August 2021 23:00:42 +0200` |
| **上一个任务的执行时间**（括号内） | 如 `(0:01:23.500)` |
| **本 play 的累计执行时间** | 如 `0:01:24.975` |

```
TASK [Create project path] ***************************************************
Wednesday 11 August 2021  23:00:42 +0200 (0:01:23.500)             0:01:24.975
changed: [web] ==> {"changed": true, "gid": 1000, "group": "vagrant", "mode":
"0755", "owner": "vagrant", "path": "/home/vagrant/mezzanine/mezzanine_example",
"size": 4096, "state": "directory", "uid": 1000}
```

Table 18-10. profile-tasks 的环境变量：

| Environment var | Description | Default |
|---|---|---|
| `PROFILE_TASKS_SORT_ORDER` | 排序输出（`ascending`、`none`） | `none` |
| `PROFILE_TASKS_TASK_OUTPUT_LIMIT` | 显示多少个任务，或 `all` | `20` |

> [!tip] 这是性能优化的第一入口（第 20 章的前提）：**先靠 `profile_tasks` 找出耗时 Top N 的任务，再针对性优化。**
> 上面的输出一眼可见：**`Install apt packages` 占了 83.5 秒**，其余任务都在 1.5 秒以内。

##### say（p351）

用 **`say` 或 `espeak`** 程序朗读 play 事件。**该插件没有配置选项**（`say` **模块**才有 `voice` 参数）。
**注意：`osx_say` 在 2.8 版本改名为 `say`。**（第 10 章 `with_lines` 那个"念出图灵奖得主名字"的例子用的就是 `say` 模块。）

##### slack（p351）

在 playbook 执行期间向 **Slack 频道**发通知。配置项放在 **`[callback_slack]`**（Table 18-11）：

| Config item | Description | Default |
|---|---|---|
| `webhook_url` | Slack webhook URL | (None) |
| `channel` | 发到哪个 Slack 房间 | `#ansible` |
| `username` | 以什么用户名发布 | `ansible` |
| `validate_certs` | 是否校验 Slack 服务器的 SSL 证书 | `true` |

##### splunk（p351）

把任务结果作为 **JSON 格式事件**发给 **Splunk HTTP collector**。Table 18-12：

| Config item | Description | Default |
|---|---|---|
| `authtoken` | 认证到 Splunk HTTP collector 的 token | `null` |
| `include_milliseconds` | 时间戳是否包含毫秒 | `false` |
| `url` | Splunk HTTP collector source 的 URL | `ansible` |
| `validate_certs` | 是否校验 Splunk 服务器的 SSL 证书 | `true` |

> [!warning] 原文笔误
> 正文说 splunk 的配置项放在 **`[call back_mail]`** 组下——应为 **`[callback_splunk]`**（明显是从 mail 那一节复制粘贴导致的残留）。

##### timer（p352）

只是给统计加上 **play 总时长**：

```
Playbook run took 0 days, 0 hours, 2 minutes, 16 seconds
```

> **一般来说你更应该用 `profile_tasks`，它还能显示每个任务的执行时间。**

#### Conclusion 小结（p352）

**Ansible 的回调插件提供了很多方式，把报告集成进组织正在使用的沟通渠道。** 这带来价值，因为 **Ansible 可以被用来把各个领域的方案与其他工具和谐地组合起来**。

> [!question] 第 18 章自测
> 1. 回调插件是什么？**你在终端看到的输出本身是什么实现的**？
> 2. 三类回调插件？**Ansible 的实现真的区分 notification 与 aggregate 吗**？
> 3. **stdout 插件最多能同时启用几个**？怎么指定？怎么列出可用插件？
> 4. Table 18-1 里 `ara` / `debug` / `dense` / `json` / `minimal` / `null` / `oneline` 各自的特点？`actionable` 为什么被移除、替代方案是什么？
> 5. ARA 是什么？最简部署与完整部署分别是什么样？装它的三条命令？
> 6. `debug` 插件相比 `default` 改进了什么（对排障的意义）？
> 7. `json` 插件有一个什么重要限制（何时才产生输出）？
> 8. **stdout 插件之外**的插件怎么启用（哪个配置项、新名字叫什么）？为什么 Bas 偏好放 `ansible.cfg` 而不是环境变量？
> 9. Table 18-2 里 `junit` / `mail` / `nrdp` / `say` / `slack` / `splunk` / `timer` 各干什么？各自需要什么 Python 库？
> 10. `junit` 插件的 `JUNIT_FAIL_ON_CHANGE` 有什么妙用？Ansible 结果到 JUnit 的映射规则（5 行）？
> 11. `profile_tasks` 输出的三段信息分别是什么？两个环境变量与默认值？为什么它比 `timer` 更值得用？
> 12. `say` 与 `osx_say` 的版本关系？`say` 插件与 `say` 模块的区别？
> 13. 各插件的 `ansible.cfg` 配置段命名规律是什么（`[callback_xxx]`）？splunk 那一处有什么笔误？

### 第 19 章 Custom Modules 自定义模块（p331）

> [!tip] 本章定位
> 有时你要做的事对 `command` / `shell` 来说太复杂，又没有现成模块能干——那就自己写一个模块。
> **可以把模块理解为 Ansible 这门"语言"里的"动词"——没有它们，YAML 什么也做不了。**
> **Ansible 模块在 Linux/BSD/Unix 上用 [[Python]] 写，在 Windows 上用 **PowerShell** 写；原则上可以用任何语言写。**

> [!info] 建议复习原书图表：第 331 页 - 图 19-1 Modules
> 一句话概括：**Ansible 的主要组成部分 —— 项目（playbook）、inventory、模块**。
> 核心结论是**模块处在"被推送到远程执行"的位置**，这正是本章要讲"Ansible 如何调用模块"的原因。

#### Example: Checking That You Can Reach a Remote Server 示例：检测远端可达性（p331）

需求：**检查能否连上某台远程服务器的某个端口；连不上就让 Ansible 当作错误并停止 play。**

> **本章要开发的自定义模块，本质上是 `wait_for` 模块的一个简化版。**

##### Using the Script Module Instead of Writing Your Own 用 script 模块替代（p331）

回顾第 7 章 Example 7-13：我们**用 `script` 模块在远程主机上执行自定义脚本**。**有时写个脚本比写一个完整的 Ansible 模块更简单。**

Lorin 习惯把这类脚本放在 playbook 旁边的 **`scripts` 目录**里。例如建一个 `playbooks/scripts/can_reach.sh`，接受三个参数：主机名、端口、超时秒数：

```
$ ./can_reach.sh www.example.com 80 1
```

Example 19-1. `can_reach.sh`：

```bash
#!/bin/bash -eu
host="$1"
port="$2"
timeout="$3"
nc -z -w "$timeout" "$host" "$port"
```

调用：

```yaml
- name: Run my custom script
  script: scripts/can_reach.sh www.google.com 80 1
```

> [!warning] 关键约束
> **你的脚本会在远程主机上执行**（和 Ansible 模块一样）。因此**脚本依赖的任何程序都必须事先装在远程主机上**（本例是 `nc`）。
> 本章的示例 Vagrantfile 会用 `vagrant up` 把所需的东西都装好。

也可以用纯 **Perl**（前提是远程主机装了 Perl），第一行指定解释器。Example 19-2. `can_reach.pl`（脚注：该脚本通过了 `perlcritic --brutal`）：

```perl
#!/usr/bin/perl
use strict;
use English qw( -no_match_vars );    # PBP 79
use Carp;                            # PBP 283
use warnings;                        # PBP 431
use Socket;
our $VERSION = 1;
my $host = $ARGV[0], my $port = $ARGV[1];
# create the socket, connect to the port
socket SOCKET, PF_INET, SOCK_STREAM, ( getprotobyname 'tcp' )[2]
    or croak "Can't create a socket $OS_ERROR\n";
connect SOCKET, pack_sockaddr_in( $port, inet_aton($host) )
    or croak "Can't connect to port $port! \n";
    
# eclectic reporting
print "Connected to $host:$port\n" or croak "IO Error $OS_ERROR";
# close the socket
close SOCKET or croak "close: $OS_ERROR";
__END__
```

> **用你喜欢的任何脚本语言配合 `script` 模块都可以。**

##### can_reach as a Module 做成真正的模块（p333）

期望的调用方式：

```yaml
- name: Check if host can reach the database
  can_reach:
    host: example.com
    port: 5432
    timeout: 1
```

语义：**检查主机能否与 example.com 的 5432 端口建立 TCP 连接；一秒内连不上就超时。**

#### Should You Develop a Module? 该不该自己写模块（p334）

动手前先问几个基本问题：

| 问题 |
|---|
| 你的模块**真的是新东西**吗？存在类似模块吗？ |
| 是否应该**使用或开发一个 action 插件**？ |
| 是否**简单用一个 role** 就够了？ |
| 是否应该**创建一个 collection 而不是单个模块**？ |

> [!note] 作者的判断
> **能复用现成代码就复用，用 Ansible 比用 Python 编程简单。**
> **如果你是厂商，且产品有 Python API，那就为它开发一个 collection**（模块可以作为 collection 的一部分，见第 15 章）。

#### Where to Put Your Custom Modules 放哪（p334）

- **Ansible 会在 playbook 同级的 `library` 目录里找**。示例把 playbook 放在 `playbooks` 目录，所以模块放 **`playbooks/library/can_reach`**；
- **`ansible-playbook` 会自动查找 `library` 目录**；但**想在 ad hoc 命令里用，需要在 `ansible.cfg` 加一行**：

```ini
library = library
```

- 模块也可以放在 **Ansible role 的 `library` 目录**里，或放进 **collection**；
- **可以用 `.py` 扩展名，也可以用你所用脚本语言的常见扩展名**。

#### How Ansible Invokes Modules Ansible 如何调用模块（p334）

五步：

1. **生成一个带参数的独立 Python 脚本**（仅 Python 模块）；
2. **把模块拷贝到主机**；
3. **在主机上创建参数文件**（仅非 Python 模块）；
4. **在主机上调用模块**，把参数文件作为参数传入；
5. **解析模块的标准输出**。

##### 第 1 步：生成独立 Python 脚本（仅 Python）（p334）

**如果模块用 Python 写、并且使用了 Ansible 提供的辅助代码**（后面会讲），Ansible 会**生成一个自包含的 Python 脚本，把辅助代码和模块参数一起注入进去**。

##### 第 2 步：拷贝模块到主机（p335）

- Python 模块 → 拷贝**生成的 Python 脚本**；
- 非 Python 模块 → 拷贝**本地文件** `playbooks/library/can_reach`。

拷到远程主机的临时目录，若以 `vagrant` 用户访问，路径类似：

```
/home/vagrant/.ansible/tmp/ansible-tmp-1412459504.14-47728545618200/can_reach
```

##### 第 3 步：在主机上创建参数文件（仅非 Python）（p335）

文件名类似：

```
/home/vagrant/.ansible/tmp/ansible-tmp-1412459504.14-47728545618200/arguments
```

若这样调用：

```yaml
- name: Check if host can reach the database server
  can_reach:
    host: db.example.com
    port: 5432
    timeout: 1
```

参数文件内容是：

```
host=db.example.com port=5432 timeout=1
```

**想让 Ansible 用 JSON 生成参数文件，在 `playbooks/library/can_reach` 里加一行：**

```
# WANT_JSON
```

配置成 JSON 输入后，参数文件长这样：

```json
{"host": "www.example.com", "port": "80", "timeout": "1"}
```

##### 第 4 步：调用模块（p335）

- **Python 模块**：执行相当于 `/path/to/can_reach`；
- **非 Python 模块**：**看模块第一行判断解释器**，执行相当于 `/path/to/interpreter /path/to/can_reach /path/to/arguments`。若 `can_reach` 是 Bash 脚本且首行 `#!/bin/bash`，则相当于：
  ```
  /bin/bash /path/to/can_reach /path/to/arguments
  ```

> [!note] 但严格说不止如此（作者坦白）
> Ansible 实际会**把模块包进一条 shell 命令行**，用来准备 locale 并在事后清理：
> ```
> /bin/sh -c 'LANG=en_US.UTF-8 LC_CTYPE=en_US.UTF-8 /bin/bash /path/to/can_reach \
> /path/to/arguments; rm -rf /path/to/ >/dev/null 2>&1'
> ```
> **给 `ansible-playbook` 传 `-vvv` 就能看到 Ansible 实际执行的确切命令。**
> Debian 可能需要先生成这些 locale：`localedef -i en_US -f UTF-8 en_US.UTF-8`。
> 
> **远程运行 Ansible Python 模块是一个"以 shell 为中心"的实现——注意 Ansible 不能使用受限 shell（restricted shell）。**

#### Expected Outputs 期望的输出（p336）

**Ansible 期望模块输出 JSON**，例如：

```json
{"changed": false, "failed": true, "msg": "could not reach the host"}
```

（**用 Python 写模块时，Ansible 提供辅助方法，让生成 JSON 输出变轻松。**）

#### Output Variables That Ansible Expects Ansible 特殊对待的返回变量（p336）

你的模块可以返回任意变量，但**某些返回变量会被 Ansible 特殊处理**。

| 变量 | 说明 |
|---|---|
| **`changed`** | **所有 Ansible 模块都应该返回它**。布尔值，表示模块执行**是否导致主机状态改变**。Ansible 运行时会在输出里显示是否发生了状态变化。**如果任务有 `notify`，只有 `changed` 为 true 时通知才会触发** |
| **`failed`** | 模块未能完成时**应返回 `"failed": true`**。Ansible 会把它当失败，**不再对该主机跑后续任务**，除非任务有 `ignore_errors` 或 `failed_when` 子句。**成功时可以返回 `"failed": false`，也可以干脆不返回这个变量** |
| **`msg`** | 用来**描述模块失败原因**的说明性消息。**若任务失败且模块返回了 `msg`，Ansible 会以略有不同的方式输出它**： |

```json
{"failed": true, "msg": "could not reach www.example.com:81"}
```

输出为：

```
failed: [fedora] ==> {"failed": true}
msg: could not reach www.example.com:81
```

> **一台主机失败后，Ansible 会尝试在其余未失败的主机上继续。**

#### Implementing Modules in Python 用 Python 实现（p336）

用 Python 实现时，Ansible 提供 **`AnsibleModule`** 类，让**解析输入、以 JSON 返回输出、调用外部程序**都变容易。

> **事实上，写 Python 模块时 Ansible 会把参数直接注入生成的 Python 文件，而不需要你去解析单独的参数文件。**

Example 19-3. `can_reach`（先给实现，再逐段拆解）：

```python
#!/usr/bin/env python3
""" can_reach ansible module """
from ansible.module_utils.basic import AnsibleModule            
def can_reach(module, host, port, timeout):
    """ can_reach is a method that does a tcp connect with nc """
    nc_path = module.get_bin_path('nc', required=True)          
    args = [nc_path, "-z", "-w", str(timeout), host, str(port)]
    # (return_code, stdout, stderr) = module.run_command(args)
    return module.run_command(args,check_rc=True)               
def main():
    """ ansible module that uses netcat to connect """
    module = AnsibleModule(                                     
        argument_spec=dict(                                     
            host=dict(required=True),
            port=dict(required=True, type='int'),               
            timeout=dict(required=False, type='int', default=3) 
        ),
        supports_check_mode=True                                
    )
    # In check mode, we take no action
    # Since this module never changes system state, we just
    # return changed=False
    if module.check_mode:                                       
        module.exit_json(changed=False)                         
    host = module.params['host']                                
    port = module.params['port']
    timeout = module.params['timeout']
    if can_reach(module, host, port, timeout)[0] == 0:
        msg = "Could reach %s:%s" % (host, port)
        module.exit_json(changed=False, msg=msg)                
    else:
        msg = "Could not reach %s:%s" % (host, port)
        module.fail_json(msg=msg)                               
if __name__ == "__main__":
    main()
```

| 代码行 | 作者的注解 |
|---|---|
| `from ansible.module_utils.basic import AnsibleModule` | **导入 AnsibleModule 辅助类** |
| `module.get_bin_path('nc', required=True)` | **取得外部程序的路径** |
| `module.run_command(args, check_rc=True)` | **调用外部程序** |
| `module = AnsibleModule(` | **实例化 AnsibleModule 辅助类** |
| `argument_spec=dict(` | **指定允许的参数集合** |
| `host=dict(required=True)` | **一个必需参数** |
| `timeout=dict(required=False, type='int', default=3)` | **一个带默认值的可选参数** |
| `supports_check_mode=True` | **声明该模块支持 check mode** |
| `if module.check_mode:` | **测试模块是否运行在 check mode** |
| `module.exit_json(changed=False)` | **成功退出**（第一次，返回值） |
| `module.params['host']` | **取出参数** |
| `module.exit_json(changed=False, msg=msg)` | **成功退出，带消息** |
| `module.fail_json(msg=msg)` | **失败退出，带错误消息** |

##### Parsing Arguments 解析参数（p339）

**通过 `argument_spec` 实例化 `AnsibleModule`**：一个字典，**键是参数名，值是描述该参数的字典**。

```python
module = AnsibleModule(
    argument_spec=dict(
        ...
```

- **必需参数**：漏传时 Ansible 会报错 —— `host=dict(required=True)`；
- **类型与默认值**：**Ansible 默认把参数当字符串**，所以要显式指定类型让它自动转换：

```python
timeout=dict(required=False, type='int', default=3)
```

> **若 `timeout` 未指定，模块会认为它的值是 3。**

- **`supports_check_mode = True`** —— 声明支持 check mode（后文解释）。

##### Accessing Parameters 访问参数（p339）

```python
module = AnsibleModule(...)
host = module.params["host"]
port = module.params["port"]
timeout = module.params["timeout"]
```

##### Importing the AnsibleModule Helper Class 导入辅助类（p339）

> [!note] 部署机制
> **Ansible 通过发送一个 ZIP 文件把模块部署到主机上，ZIP 里包含模块文件以及被导入的辅助文件。** 其结果是**你可以显式地导入类**：
> ```python
> from ansible.module_utils.basic import AnsibleModule
> ```
> （这解释了为什么模块只有单个文件却能用 `ansible.module_utils`。）

##### Argument Options 参数选项（p339）

Table 19-1. Argument options：

| Option | Description |
|---|---|
| `required` | 若为 True，该参数必需 |
| `default` | 参数非必需时的默认值 |
| `choices` | 该参数允许取值的列表 |
| `deprecated_aliases` | 元组或字典列表（含 name、version、date、collection_name） |
| `aliases` | 该参数的其它可用名字 |
| `type` | 参数类型 |
| `elements` | 当 `type` 为 list 时，用来定义列表元素的类型 |
| `fallback` | 一个"查找函数 + 传给它的列表"的元组 |
| `no_log` | 布尔，定义是否在日志中掩码 |
| `options` | 用子选项字典实现**复杂参数** |
| `mutually_exclusive` | 互斥的子选项名列表 |
| `required_together` | 必须同时出现的子选项名列表 |
| `required_one_of` | 必需的互斥子选项列表 |
| `required_if` | 序列的序列 |
| `required_by` | 把选项名映射到选项名序列的字典 |

###### required（p340）

**`required` 是你唯一应该总是指定的选项。** 为 True 时，用户没传该参数 Ansible 会报错。本例中 `host`、`port` 必需，`timeout` 不必需。

###### default（p341）

对 `required=False` 的参数，**一般应指定默认值**：

```python
timeout=dict(required=False, type='int', default=3)
```

若用户这样调用：

```yaml
can_reach: host=www.example.com port=443
```

则 `module.params["timeout"]` 的值为 **3**。

###### choices（p341）

限定取值：

```python
distro=dict(required=True, choices=['ubuntu', 'centos', 'fedora'])
```

传 `distro=debian` 会让 Ansible 抛错。

###### aliases（p341）

同一个参数可以有多个名字（`apt` 模块的 `package` 参数就是例子）：

```python
module = AnsibleModule(
    argument_spec=dict(
        ...
        package = dict(default=None, aliases=['pkg', 'name'], type='list'),
    )
)
```

于是以下三种调用**完全等价**：

```yaml
- apt:
    package: vim
- apt:
    name: vim
- apt:
    pkg: vim
```

###### type（p342）

**默认 Ansible 把所有参数当字符串。** 支持的类型：

```
str, list, dict, bool, int, float, path, raw, jsonarg, json, bytes, bits
```

```python
port=dict(required=True, type='int'),
```

> 不指定类型时，`module.params['port']` 会是**字符串**而不是整数。

- **列表用逗号分隔**：`foo: colors=red,green,blue`；
- **字典可以用 `key=value` 逗号分隔，也可以内联 JSON**：
  ```yaml
  - bar: tags=env=staging,function=web
  - bar: tags={"env": "staging", "function": "web"}
  ```

> **官方文档把传给模块的列表和字典称为 complex args（复杂参数）**——呼应第 7 章 "Complex Arguments in Tasks: A Brief Digression"。

##### AnsibleModule Initializer Parameters 初始化参数（p343）

Table 19-2（**唯一必需的是 `argument_spec`**）：

| Parameter | Default | Description |
|---|---|---|
| `argument_spec` | (None) | 保存参数信息的字典 |
| `bypass_checks` | False | 为 true 时**不检查任何参数约束** |
| `no_log` | False | 为 true 时**不记录该模块的行为** |
| `check_invalid_arguments` | True | 为 true 时，用户传了未知参数就报错 |
| `mutually_exclusive` | (None) | 互斥参数列表 |
| `required_together` | (None) | 必须同时出现的参数列表 |
| `required_one_of` | (None) | 至少出现一个的参数列表 |
| `add_file_common_args` | False | 支持 `file` 模块的那套参数 |
| `supports_check_mode` | False | 声明支持 check mode |

###### no_log（p343）

**模块在主机上执行时会把输出记到 syslog**（Ubuntu 上是 `/var/log/syslog`）：

```
Aug 29 18:55:05 ubuntu-focal python3[5688]: ansible-lineinfile Invoked with
dest=/etc/ssh/sshd_config.d/10-crypto.conf regexp=^HostKeyAlgorithms line=
state=present path=/etc/ssh/sshd_config.d/10-crypto.conf backrefs=False
create=False backup=False firstmatch=False unsafe_writes=False
search_string=None insertafter=None insertbefore=None validate=None
mode=None owner=None group=None seuser=None serole=None selevel=None
setype=None attributes=None
...
```

> **如果模块接受敏感信息作为参数，你可能想关掉这种日志**：给 `AnsibleModule` 初始化器传 **`no_log=True`**。
> 
> [!warning] 原文笔误
> 这里写成 **`no_tog=True`**，应为 **`no_log=True`**。

###### check_invalid_arguments（p343）

默认会校验用户传入的所有参数是否合法；传 `check_invalid_arguments=False` 可关掉。

###### mutually_exclusive（p343）

互斥参数列表。`lineinfile` 的 `insertbefore` 与 `insertafter` 不能同时用：

```python
mutually_exclusive=[['insertbefore', 'insertafter']]
```

###### required_one_of（p344）

**至少必须出现一个**：`pip` 模块可以接受包名或 requirements 文件：

```python
required_one_of=[['name', 'requirements']]
```

###### add_file_common_args（p345）

很多模块会创建或修改文件，用户常想设置其属主/组/权限。原本要两步：

```yaml
- name: Download a file
  get_url:
    url: http://www.example.com/myfile.dat
    dest: /tmp/myfile.dat
- name: Set the permissions
  file:
    path: /tmp/myfile.dat
    owner: vagrant
    mode: '0600'
```

快捷方式：声明模块接受 `file` 模块的全部参数（`add_file_common_args=True`），一步搞定：

```yaml
- name: Download a file
  get_url:
    url: http://www.example.com/myfile.dat
    dest: /tmp/myfile.dat
    owner: vagrant
    mode: '0600'
```

配套的两个辅助方法：

| 方法 | 作用 |
|---|---|
| **`load_file_common_arguments(params)`** | 从参数字典里**取出所有与文件属性相关的参数** |
| **`set_fs_attributes_if_different(file_args, changed)`** | **作为副作用设置文件属性**，并返回"是否发生了状态变化"（初始的 changed 或本次设置的改动） |

```python
module = AnsibleModule(
    argument_spec=dict(
        dest=dict(required=True),
        ...
    ),
    add_file_common_args=True
)
# "changed" is True if module caused host to change state
changed = do_module_stuff(param)
file_args = module.load_file_common_arguments(module.params)
changed = module.set_fs_attributes_if_different(file_args, changed)
module.exit_json(changed=changed, ...)
```

> [!warning] 注意
> **Ansible 假定你的模块有一个名为 `path` 或 `dest` 的参数来保存文件路径**——**但这并不一致**，请用 `$ ansible-doc module` 确认。
> **使用 common file 参数时，不要再显式声明这些参数。**

###### bypass_checks（p346）

模块执行前会检查的约束包括：互斥参数不同时出现 / `required` 参数存在 / `choices` 取值合法 / 类型一致 / `required_together` 同时出现 / `required_one_of` 至少一个存在。
**`bypass_checks=True` 可以一次性关掉全部检查。**

##### Returning Success or Failure 返回成功或失败（p346）

```python
module = AnsibleModule(...)
...
module.exit_json(changed=False, msg="meaningful message goes here")
```

```python
module = AnsibleModule(...)
...
module.fail_json(msg="Out of space")   # 原文：module.fail_json(msg="Out of disk space")
```

> **成功：用 `exit_json`，总要返回 `changed`，最好也返回有意义的 `msg`。**
> **失败：用 `fail_json`，总要返回 `msg` 解释失败原因。**

##### Invoking External Commands 调用外部命令（p346）

`AnsibleModule` 提供 **`run_command`** 便捷方法（**封装了 Python 原生 `subprocess` 模块**）。Table 19-3：

| Argument | Type | Default | Description |
|---|---|---|---|
| `args`（默认） | 字符串或字符串列表 | (None) | 要执行的命令 |
| `check_rc` | Boolean | False | **为 true 时，命令返回非零就调用 `fail_json`（含 stderr）** |
| `close_fds` | Boolean | True | 传给 `subprocess.Popen` 的 `close_fds` |
| `executable` | String（程序路径） | (None) | 传给 `Popen` 的 `executable` |
| `data` | String | (None) | 子进程存在时发到 stdin |
| `binary_data` | Boolean | False | 为 false 且有 data 时，发完 data 会**补一个换行** |
| `path_prefix` | String（路径列表） | (None) | 冒号分隔的路径，前置到 `PATH` |
| `cwd` | String（目录） | (None) | 执行前切到该目录 |
| `use_unsafe_shell` | Boolean | False | 见下 |

| 传参形式 | 行为 |
|---|---|
| **列表**（Example 19-4） | `subprocess.Popen(shell=False)` |
| **字符串** + `use_unsafe_shell=false`（Example 19-5） | 拆成列表，`shell=False` |
| **字符串** + `use_unsafe_shell=true` | 原样字符串传给 `Popen(shell=True)` |

```python
module.run_command(['/usr/local/bin/myprog', '-i', 'myarg'])   # Example 19-4
module.run_command('/usr/local/bin/myprog -i myarg')           # Example 19-5
```

> [!warning] 安全提醒
> **`shell=True`（`use_unsafe_shell`）意味着 shell 注入风险**；能用列表就用列表。

##### Check Mode (Dry Run) 检查模式（p348）

**check mode 由 `-C` / `--check` 开启**，类似其他工具的 dry run：**不真正改主机，只报告每个任务"会不会改变主机 / 会成功但不改 / 会报错"。**

> **模块必须显式配置才支持 check mode。作者建议：既然要写模块，就支持 check mode。**

Example 19-6（声明支持）：

```python
module = AnsibleModule(
    argument_spec=dict(...),
    supports_check_mode=True)
```

Example 19-7（在代码里判断）：

```python
module = AnsibleModule(...)
...if module.check_mode:
   # check if this module would make any changes
   would_change = would_executing_this_module_change_something()
   module.exit_json(changed=would_change)
```

> [!warning] **确保模块在 check mode 下不修改主机状态，是你（模块作者）的责任。**

#### Documenting Your Module 给模块写文档（p349）

**应按 Ansible 项目标准写文档**，这样 HTML 文档能正确生成、`ansible-doc` 也能显示。Ansible 用一种**特殊的基于 YAML 的语法**。

在模块靠上的位置定义三个字符串变量：

| 变量 | 内容 |
|---|---|
| **`DOCUMENTATION`** | 模块文档 |
| **`EXAMPLES`** | 用法示例 |
| **`RETURN`** | 若模块以 JSON 返回信息，在此记录 |

Example 19-8：

```python
DOCUMENTATION = r'''
---
module: can_reach
short_description: Checks server reachability
description: Checks if a remote server can be reached
version_added: "1.8"
options:
  host:
    description:
      - A DNS hostname or IP address
    required: true
  port:
    description:
      - The TCP port number
    required: true
  timeout:
    description:
      - The amount of time trying to connect before giving up, in seconds
    required: false
    default: 3
requirements: [nmap]
author: Lorin Hochstein, Bas Meijer
notes:
  - This is just an example to demonstrate how to write a module.
  - You probably want to use the native M(wait_for) module instead.
'''
EXAMPLES = r'''
# Check that ssh is running, with the default timeout
- can_reach: host=localhost port=22 timeout=1
# Check if postgres is running, with a timeout
- can_reach: host=example.com port=5432
'''
```

Table 19-4. Documentation markup：

| Type | Syntax with example | When to use |
|---|---|---|
| URL | `U(http://www.example.com)` | URLs |
| Module | `M(apt)` | 模块名 |
| Italics | `I(port)` | 参数名 |
| Constant-width | `C(/bin/bash)` | 文件和选项名 |

> **现有的 Ansible 模块是极好的文档范例来源。**

> [!warning] 原文不一致
> 文档里 `requirements: [nmap]`，但模块实现用的是 **`nc`（netcat）**（`get_bin_path('nc')`）——**依赖标注与实际不符**，照抄时应写 `requirements: [nc]`。

#### Debugging Your Module 调试模块（p349）

Ansible 的 GitHub 仓库里有脚本，可以**在本机直接调用你的模块**，不必通过 `ansible` / `ansible-playbook`。

```
$ git clone https://github.com/ansible/ansible.git
$ cd ansible
$ python3 -m venv venv
$ source venv/bin/activate
$ python3 -m pip install --upgrade pip
$ pip install -r requirements.txt
$ source hacking/env-setup
$ ansible/hacking/test-module -m /path/to/can_reach -a "host=example.com port=81"
```

因为 example.com 并不在 81 端口上提供服务，模块应当失败并给出有意义的错误消息——确实如此：

```
* including generated source, if any, saving to:
/Users/bas/.ansible_module_generated
* ansiballz module detected; extracted module source to:
/Users/bas/debug_dir
***********************************
RAW OUTPUT
{"cmd": "/usr/bin/nc -z -v -w 3 example.com 81", "rc": 1, "stdout": "",
"stderr": "nc: connectx to example.com port 81 (tcp) failed: Operation timed
out\n", "failed": true, "msg": "nc: connectx to example.com port 81 (tcp)
failed: Operation timed out", "invocation": {"module_args": {"host":
"example.com", "port": 81, "timeout": 3}}}
***********************************
PARSED OUTPUT
{
"cmd": "/usr/bin/nc -z -v -w 3 example.com 81",
"failed": true,
"invocation": {
"module_args": {
"host": "example.com",
"port": 81,
"timeout": 3
}
},
"msg": "nc: connectx to example.com port 81 (tcp) failed: Operation
timed out",
"rc": 1,
"stderr": "nc: connectx to example.com port 81 (tcp) failed: Operation
timed out\n",
"stdout": ""
}
```

> [!note] AnsiballZ（重要机制）
> 跑 `test-module` 时 Ansible 会**生成一个 Python 脚本并拷到 `~/.ansible_module_generated`**——这是一个**独立可直接执行的 Python 脚本**。
> **自 Ansible 2.1.0 起，这个脚本里含一个 base64 编码的 ZIP 文件**（真正的模块源码 + 展开并执行它的代码），称为 **ansiballz**。
> **这个脚本不接受任何参数——Ansible 把参数直接插进文件里的 `ANSIBALLZ_PARAMS` 变量**：
> ```python
> ANSIBALLZ_PARAMS = '{"ANSIBLE_MODULE_ARGS": {"_ansible_selinux_special_fs":
> ["fuse", "nfs", "vboxsf", "ramfs", "9p", "vfat"], "_ansible_tmpdir":
> "/Users/bas/.ansible/tmp/ansible-local-12753r6nenhh",
> "_ansible_keep_remote_files": false, "_ansible_version": "2.12.0.dev0",
> "host": "example.com", "port": "81"}}'
> ```
> > **"深入调试 Ansible 模块能帮你理解 Ansible——即便你不写模块。"**

#### Implementing the Module in Bash 用 Bash 实现模块（p352）

**给 Linux/Unix 写模块推荐用 Python**（因为有辅助类）；Windows 用 PowerShell。**但也可以用其他语言**——比如模块依赖的第三方库没有 Python 实现，或者模块太简单用 Bash 最省事。

Bash 版与 Example 19-1 的差别主要在两处：**解析输入参数** 与 **生成 Ansible 期望的输出**。这里用 JSON 输入 + **`jq`** 解析（**因此需要提前在主机上装好 jq**）。

Example 19-9. `can_reach` module in Bash：

```bash
#!/bin/bash -e
# WANT_JSON
# Read the variables from the file with jq
host=$(jq -r .host <"$1")
port=$(jq -r .port <"$1")
timeout=$(jq -r .timeout <"$1")
# Default timeout=3
if [[ $timeout = null ]]; then
    timeout=3
fi
# Check if we can reach the host
if nc -z -w "$timeout" "$host" "$port"; then
    echo '{"changed": false}'
else
    echo "{\"failed\": true, \"msg\": \"could not reach $host:$port\"}"
fi
```

> [!note] **`# WANT_JSON` 注释告诉 Ansible：我要 JSON 语法的输入。**
> 引述 Michael DeHaan 2013 年的话：Ansible 也支持 "**baby JSON**"，**它其实就是一组 key=value 对，所以严格来说你不一定要输出 JSON。**

##### Bash Modules with Shorthand Input 用简写输入的 Bash 模块（p352）

也可以用简写（key=value）输入，**但作者不推荐**——**最简单的做法要用 `source` 内建命令，这是潜在的安全风险**。真想这么做，可看 Jan-Piet Mens 的博客 "Shell Scripts as Ansible Modules"。他不用 jq，而是让 shell 直接解析参数文件：

```bash
source ${1}  # Very, *very*, dangerous!
```

##### Specifying an Alternative Location for Bash 指定 Bash 位置（p352）

模块假定 Bash 在 `/bin/bash`，但并非所有系统都如此。**可以用主机变量 `ansible_bash_interpreter` 告诉 Ansible 去别处找。**

例如 FreeBSD 主机 `fileserver.example.com` 的 Bash 装在 `/usr/local/bin/bash`，就建 `host_vars/fileserver.example.com`：

```yaml
ansible_bash_interpreter: /usr/local/bin/bash
```

> [!note] Ansible 判断解释器的机制
> **看 shebang（`#!`），然后取第一个元素的 base name**。看到 `#!/bin/bash` → base name 是 `bash` → 若用户指定了 `ansible_bash_interpreter` 就用它。
> 
> [!warning] 陷阱
> **如果 shebang 用 `/usr/bin/env`（如 `#!/usr/bin/env bash`），Ansible 会误把解释器识别成 `env`**——因为它对 `/usr/bin/env` 取 base name。
> **结论：shebang 里不要调 `env`；显式写出解释器路径，需要时用 `ansible_bash_interpreter` 覆盖。**

#### Conclusion 小结（p354）

本章讲了**如何用 Python 以及其他语言写模块**，以及**如何用 `script` 模块避免写完整模块**。
想深入：从 **dev guide for developing modules** 开始；**学习写 Ansible 模块最好的方式是读 GitHub 上随 Ansible 发布的模块源码。**

> [!question] 第 19 章自测
> 1. 为什么模块被比作 Ansible 语言的"动词"？Linux 与 Windows 上模块分别用什么语言写？
> 2. 什么时候应该"用 `script` 模块"而不是写模块？`script` 方案有什么隐含约束（依赖/执行位置）？
> 3. 决定"该不该自己写模块"要问哪五个问题？厂商有 Python API 时作者建议什么？
> 4. 自定义模块放哪三个地方？要在 ad hoc 里用还需配什么？
> 5. **Ansible 调用模块的五步**分别是什么？哪些步骤仅针对 Python、哪些仅针对非 Python？
> 6. `# WANT_JSON` 的作用？参数文件的两种内容格式分别是什么？
> 7. Ansible 实际执行模块时包了怎样的 shell 命令行（为什么要包）？怎么看到确切命令？
> 8. **`changed` / `failed` / `msg` 三个返回变量的语义**？`notify` 与 `changed` 的关系？
> 9. Example 19-3 里 `get_bin_path` / `run_command` / `exit_json` / `fail_json` 各干什么？
> 10. `argument_spec` 里 `required` / `default` / `choices` / `aliases` / `type` 各怎么用？支持哪些 type？
> 11. 复杂参数（list / dict）在简写语法里怎么传（两种写法）？
> 12. Table 19-2 的 9 个初始化参数？`add_file_common_args` 解决什么问题、配套哪两个方法？
> 13. `no_log` 关掉的是什么日志（写到哪里）？`bypass_checks` 会跳过哪些检查？
> 14. `run_command` 的 `check_rc`、`use_unsafe_shell` 各有什么作用/风险？
> 15. **模块如何声明并实现对 check mode 的支持**？作者的提醒是什么？
> 16. 模块文档用哪三个变量？Table 19-4 的四种 markup 怎么写、各用于什么？
> 17. 调试模块的完整流程（从 clone 到 `test-module`）？**AnsiballZ 是什么、参数藏在哪**？
> 18. Bash 版模块与 Python 版的主要差别？为什么 shebang 里不要用 `env`？

### 第 20 章 Making Ansible Go Even Faster 让 Ansible 跑得更快（p355）

> [!tip] 本章定位
> 用久了你总会希望 playbook 跑得更快。本章的提速手段按"**从连接层到调度层**"排列：
> **SSH 多路复用**（减少 TCP 协商）→ **SSH 算法调优** → **pipelining**（两次 SSH 变一次）→ **Mitogen**（重写连接层）→ **fact 缓存** → **并行度 forks** → **async 并发**。

#### SSH Multiplexing and ControlPersist（p355）

**Ansible 默认用系统 SSH 程序作为主要传输机制。** SSH 跑在 TCP 之上，**每次连接都要新建 TCP 连接，客户端与服务端必须先协商**——协商本身耗时不多，但**次数多了就成了"惩罚（penalty）"**。跑一个 playbook 要建立很多次 SSH 连接（拷文件、跑模块），**每次新连接都要付一次协商代价**。

**OpenSSH 支持一项叫 SSH multiplexing（也叫 ControlPersist）的优化**：**到同一台主机的多个 SSH 会话共享同一个 TCP 连接**——**只在第一次做 TCP 协商，之后就没有这个惩罚了。**

启用后的行为：

1. 第一次 SSH 到某台主机，OpenSSH 建立一条连接；
2. **OpenSSH 创建一个与该远程主机关联的 Unix domain socket（称为 control socket）**；
3. 之后再 SSH 到该主机，**OpenSSH 通过 control socket 通信，而不再新建 TCP 连接**。

> **主连接会保持一个可配置的时间（Ansible 默认 60 秒），之后 SSH 客户端关闭它。**

##### Manually Enabling SSH Multiplexing 手工启用（p356）

**Ansible 会自动启用 SSH 多路复用**；为了让你看清背后发生了什么，这里手工走一遍。

Example 20-1. `~/.ssh/config`：

```
ControlMaster auto
ControlPath ~/.ssh/sockets/%r@%h:%p
ControlPersist 10m
```

| 指令 | 作用 |
|---|---|
| **`ControlMaster auto`** | **启用 SSH 多路复用**，并让 SSH 在主连接和控制 socket 不存在时创建它们 |
| **`ControlPersist 10m`** | **10 分钟没有 SSH 连接就关闭主连接** |
| **`ControlPath ~/.ssh/sockets/%r@%h:%p`** | 指定控制 socket 文件在文件系统上的位置 |

**`ControlPath` 可用的占位符**：

| 占位符 | 含义 |
|---|---|
| `%l` | 本地主机名（含域名） |
| `%h` | 目标主机名 |
| `%p` | 端口 |
| `%r` | 远程登录用户名 |
| `%C` | `%l%h%p%r` 的哈希 |

以 vagrant 用户 SSH：

```
$ ssh -i ~/.vagrant.d/insecure_private_key vagrant@192.168.56.10.nip.io
```

第一次 SSH 时会在 `~/.ssh/sockets/vagrant@192.168.56.10.nip.io:22` 创建控制 socket。

> [!warning] ControlPath 的安全建议
> **建议至少包含 `%h`、`%p`、`%r`（或改用 `%C`），并放在其他用户不可写的目录里**——确保共享连接能被唯一标识（否则可能被别的会话复用）。

**检查主连接是否打开（`-O check`）**：

```
$ ssh -O check vagrant@192.168.56.10.nip.io
Master running (pid=5099)
```

```
$ ps 5099
  PID   TT  STAT      TIME COMMAND
 5099   ??  Ss     0:00.00 ssh: /Users/bas/.ssh/sockets/vagrant@192.168.56.10.
 nip.io:22 [mux]
```

**关闭主连接（`-O exit`）**：

```
$ ssh -O exit vagrant@192.168.56.10.nip.io
```

更多细节：`$ man 5 ssh_config`

##### 实测收益（p357）

测试"发起 SSH 连接并执行 `/usr/bin/true`（直接返回 0）"的耗时：

```
$ time ssh -i ~/.vagrant.d/insecure_private_key \
    vagrant@192.168.56.10.nip.io \
    /usr/bin/true
```

第一次：

```
real
0m0.319s
user
0m0.018s
sys
0m0.011s
```

第二次（复用连接）：

```
real
0m0.010s
user
0m0.004s
sys
0m0.006s
```

> [!note] 换算成 playbook 的收益
> **每次连接省约 0.3 秒**。而**Ansible 执行每个任务至少要用两次 SSH 会话：一次拷模块文件，一次执行模块文件**（其中一次**可以被 pipelining 优化掉**）。
> **于是 SSH 多路复用能为 playbook 里的每个任务省下大约一到两秒。**

##### SSH Multiplexing Options in Ansible（p358）

Table 20-1. Ansible 的默认值：

| Option | Value |
|---|---|
| `ControlMaster` | `auto` |
| `ControlPath` | `~/.ssh/sockets/%r@%h:%p` |
| `ControlPersist` | `60s` |

> [!note] 作者的经验
> - **`ControlMaster` 的默认值从没需要改过**；
> - **`ControlPersist=10m`** 能减少创建 socket 的开销，但**代价是：当你带着活跃的多路复用让笔记本休眠后，要等这么久才能感知到"网络变化导致的连接中断"**；
> - **`ControlPath` 我们确实需要改**。

> [!warning] ControlPath 过长：一个静默失效的坑（高频考点）
> **操作系统对 Unix domain socket 的路径长度有上限；ControlPath 太长时多路复用会失效。**
> **糟糕的是 Ansible 不会告诉你这件事——它会直接不使用 SSH 多路复用而继续跑。**

可以用 Ansible 会用的同一个 ControlPath 手工验证：

```
$ CP=~/.ansible/cp/ansible-ssh-%h-%p-%r
$ ssh -o ControlMaster=auto -o ControlPersist=60s \
    -o ControlPath=$CP \
    ubuntu@ec2-203-0-113-12.compute-1.amazonaws.com \
    /bin/true
```

太长时会看到（Example 20-2）：

```
"/Users/lorin/.ansible/cp/ansible-ssh-ec2-203-0-113-12.compute-1.amazonaws.
com-22-ubuntu.KIwEKEsRzCKFABch"
too long for Unix domain socket
```

> **连 **AWS** EC2 实例时这很常见，因为 EC2 主机名很长。**

官方推荐的 `ansible.cfg` 改法：

```ini
[ssh_connection]
control_path = %(directory)s/%%h-%%r
```

- **Ansible 把 `%(directory)s` 设为 `$HOME/.ansible/cp`**；
- **双百分号 `%%` 是转义**，因为百分号在 `.ini` 文件里是特殊字符。

> [!warning] 另一个坑
> **如果你启用了 SSH 多路复用，又改了 SSH 连接的配置（比如 `ssh_args`），只要之前的 control socket 还开着，改动就不会生效。**

#### More SSH Tuning 更多 SSH 调优（p359）

当你负责所有服务器时，会想优化 **SSH 客户端与服务端**的配置。**SSH 协议用若干算法来协商建立连接、认证双方主机、设定用户与会话参数**——**协商要时间，算法的速度与安全性也各不相同**。

> [!note] 一个务实的观察
> **各大 Linux 发行版自带的 SSH 服务端配置是"兼容优先"的**：只要知道合法的用户登录方式，任何人用任何客户端、从任何源 IP 都能连上。
> **如果你要的就是这个，那很好；但想要更快，就得自己细看。**

##### Algorithm Recommendations 算法建议（p359）

Bas 通过**改变 `ssh_args` 的顺序与取值、反复重放 `tests.yml`** 来研究连接性能，**结论是大部分已经被优化过了**。但他确实找到两个能再省几微秒的值（**需配合前面讲的多路复用选项**）：

```ini
 ssh_args = -4 -o PreferredAuthentications=publickey
```

- **`-4`** —— **只用 IPv4**（inet 协议族）；
- **`PreferredAuthentications=publickey`** —— **把用户认证重排到 ssh-agent 的 socket 之前**。

对 `sshd_config`：**把最快的算法放前面，并允许几个安全的备选以兼容，但按速度的逆序排列**。

**进一步提速：换用现代密钥类型。椭圆曲线 25519 比 RSA 更快也更安全**，所以 Bas 用它做 PublicKeyAuthentication 和主机密钥。生成密钥对时加 **`-a 100`** 做暴力破解防护：

```
$ ssh-keygen -t ed25519 -a 100 -C bas
```

用 Ansible 保证 deploy 用户只用这把 ed25519 公钥（`exclusive: true`）：

```yaml
- name: Change ssh key to ed25519
  authorized_key:
    user: deploy
    key: "{{ lookup('file', '~/.ssh/id_ed25519.pub') }}"
    exclusive: true
```

生成并配置 ed25519 主机密钥：

```yaml
- name: Check the ed25519 host key
  stat:
    path: /etc/ssh/ssh_host_ed25519_key
  register: ed25519
- name: Generate ed25519 host key
  command: ssh-keygen -t ed25519 -f /etc/ssh/ssh_host_ed25519_key -N ""
  when:
    - not ed25519.stat.exists|bool
  notify: Restart sshd
  changed_when: true
- name: Set permissions
  file:
    path: /etc/ssh/ssh_host_ed25519_key
    mode: '0600'
- name: Configure ed25519 host key
  lineinfile:
    dest: /etc/ssh/sshd_config
    regexp: '^HostKey /etc/ssh/ssh_host_ed25519_key'
    line: 'HostKey /etc/ssh/ssh_host_ed25519_key'
    insertbefore: '^# HostKey /etc/ssh/ssh_host_rsa_key'
    mode: '0600'
    state: present
  notify: Restart sshd
```

> [!note] 一个反直觉的结论
> **Bas 还确保 SSH 服务端的配置与客户端配置相匹配，让"第一个协商提议"两端都对得上。**
> **在客户端配置里加优化选项，提升不如在服务端加**——**因为这些文件是每次 SSH 连接都要读的。**

#### Pipelining（p361）

回顾 Ansible 执行一个任务的三步：

1. **根据被调模块生成一个 Python 脚本**；
2. **把该 Python 脚本拷到主机**；
3. **执行该 Python 脚本**。

**Pipelining（流水线）** —— 若连接插件支持，**通过"不真正传文件"来执行模块，减少所需的网络操作次数**：**Ansible 把 Python 脚本通过管道喂给 SSH 会话，而不是拷贝它**。
**省时间的原因是：一次 SSH 会话而不是两次。**

##### Enabling Pipelining（p361）

**默认关闭**（因为它可能需要远程主机上的一些配置），但作者喜欢启用它——**这是 Ansible 里你能实现的一个巨大加速**。Example 20-3：

```ini
[connection]
pipelining = True
```

> [!note] 原文写的是 `[connection]` 段；Ansible 官方文档通常把它放在 **`[ssh_connection]`** 段下（两者都能被识别，但 `[ssh_connection]` 更常见）。

##### Configuring Hosts for Pipelining 配置主机（p361）

**在 Linux 上要让 pipelining 工作，必须确保主机的 `/etc/sudoers` 里没有启用 `requiretty`**，否则会报（Example 20-4）：

```
failed: [centos] ==> {"failed": true, "parsed": false}
invalid output was: sudo: sorry, you must have a tty to run sudo
```

**若 sudo 会读取 `/etc/sudoers.d` 下的文件，最简单的解法是加一个 sudoers 配置文件，为你 SSH 用的那个用户关掉 `requiretty`。**

先用 ad hoc 命令检查该目录是否存在：

```
$ ansible vagrant -a "file /etc/sudoers.d"
```

存在：

```
centos | CHANGED | rc=0 >>
/etc/sudoers.d: directory
ubuntu | CHANGED | rc=0 >>
/etc/sudoers.d: directory
fedora | CHANGED | rc=0 >>
/etc/sudoers.d: directory
debian | CHANGED | rc=0 >>
/etc/sudoers.d: directory
```

不存在：

```
vagrant3 | FAILED | rc=1 >>
/etc/sudoers.d: ERROR: cannot open `/etc/sudoers.d' (No such file or
directory)
...
```

Example 20-5. `templates/disable-requiretty.j2`：

```jinja2
Defaults:{{ ansible_user }} !requiretty
```

Example 20-6. `disable-requiretty.yml`：

```yaml
---
- name: Do not require tty for ssh-ing user
  hosts: vagrant
  become: true
  tasks:
    - name: Set a sudoers file to disable tty
      template:
        src: disable-requiretty.j2
        dest: /etc/sudoers.d/disable-requiretty
        owner: root
        group: root
        mode: '0440'
        validate: 'bash -c "cat /etc/sudoers /etc/sudoers.d/* %s | visudo -cf-"'
...
```

> [!warning] 鸡生蛋问题（原文明确提醒）
> **跑这个 playbook 之前别忘了先关掉 pipelining，否则它会因错误而失败**（因为此时 `requiretty` 尚未解除，pipelining 无法工作）。
> 
> [!note] 权限 `mode: '0440'`——sudoers 片段**只给 root 和组读**。

##### Validating Files 校验文件（p363）

**`copy` 与 `template` 模块支持 `validate` 子句**：指定一个程序在 Ansible 生成的**目标文件**上运行，**用 `%s` 作为文件名的占位符**：

```yaml
validate: 'bash -c "cat /etc/sudoers /etc/sudoers.d/* %s|visudo -cf-"'
```

机制：**有 `validate` 时，Ansible 会先把文件拷到临时目录，再运行校验程序。校验程序返回 0 才把文件从临时位置拷到真正的目标；返回非零则报错**：

```
SSH | 367
failed: [myhost] ==> {"checksum": "ac32f572f0a670c3579ac2864cc3069ee8a19588", 
"failed": true}
msg: failed to validate: rc:1 error:
FATAL: all hosts have already failed -- aborting
```

> [!note] 为什么 sudoers 一定要 validate
> **坏的 sudoers 文件会让你无法再以 root 访问该主机**。所以**用 `visudo` 校验"sudoers 主文件 + `/etc/sudoers.d` 下的片段"的组合**是好习惯。
> 延伸阅读：Ansible 贡献者 **Jan-Piet Mens** 的博客 "**Don't Try This at the Office: /etc/sudoers**"。
> （这也呼应第 11 章 handler 示例里"重启 sshd 之前先校验配置"的思路。）

#### Mitogen for Ansible（p363）

**Mitogen 是一个第三方 [[Python]] 库，用来编写分布式的自我复制程序。**
**Mitogen for Ansible 是一套完全重新设计的 UNIX 连接层与模块运行时**：**改动配置极少**，它**把 Ansible 缓慢且浪费的"以 shell 为中心"的实现替换成纯 Python 的等价实现，通过经由 SSH 隧道的持久解释器上的高效远程过程调用来调用**。

> [!warning] 版本限制（写作时）
> **Mitogen 只支持 Ansible 2.9，更高版本尚不支持。**
> **目标主机不需要任何改动**；但**控制机上要装 Mitogen**：

```
$ pip3 install --user mitogen
```

配置为 strategy 插件（`ansible.cfg`）：

```ini
[defaults]
strategy_plugins = /path/to/strategy
strategy = mitogen_linear
```

> [!note] 注意它接管的是 **`strategy`**（第 11 章讲过 strategy 本身是插件）——`mitogen_linear` 是 linear 策略的替代实现。

#### Fact Caching（p363）

**Facts 里有很多有用的变量，但收集它们要花时间**，所以是调优的好目标。两个方向：**① 建本地缓存**；**② 干脆不收集**。

**如果 play 不引用任何 fact，可以关掉该 play 的 fact 收集**：

```yaml
- name: An example play that doesn't need facts
  hosts: myhosts
  gather_facts: false
  tasks:
    # tasks go here:
```

**默认关闭（对所有 play）**，在 `ansible.cfg` 加：

```ini
[defaults]
gathering = explicit
```

**如果 play 确实引用 facts，可以用 fact caching**：**Ansible 只在第一次连接某主机时收集 facts，之后（重跑同一 playbook 或跑另一个连同一主机的 playbook）都从缓存取，直到缓存过期。**

Example 20-7：

```ini
[defaults]
gathering = smart# 24-hour timeout, adjust if needed
fact_caching_timeout = 86400
# You must specify a fact caching implementation
fact_caching = ...
```

> [!warning] 原文排版问题
> 上面 `gathering = smart# 24-hour timeout` 把注释直接接在了值后面（**应换行写**），Example 20-8 里是分行写的正确版本。Example 20-10 也有同样的粘连。

> [!warning] 缓存的固有风险：数据陈旧（考点）
> **有些 fact 几乎不变**（如 CPU 架构 `ansible_architecture`）；**有些必然频繁变化**（如机器时间 `ansible_date_time`）。
> **启用 fact 缓存前，先弄清你的 playbook 用到的 fact 变化有多快，并设置合适的超时。**
> **想在跑 playbook 前清空 fact 缓存：给 `ansible-playbook` 传 `--flush-cache`。**

- **`gathering = smart`** = **smart gathering**：**只在缓存里没有或缓存过期时才收集 facts**；
- 缓存机制是**插件化的**，可用 `$ ansible-doc -t cache -l` 列出；
- [!note] **使用 fact 缓存时，playbook 里不要显式写 `gather_facts: true` 或 `false`**——否则会覆盖 smart 行为；
- **必须在 `ansible.cfg` 里显式指定 `fact_caching` 实现，否则 Ansible 不会跨 playbook 运行缓存 facts。**

三类实现：

| 类型 | 实现 |
|---|---|
| **文件型** | JSON、YAML、Pickle |
| **内存型（RAM，非持久）** | `memory` |
| **NoSQL** | **Redis**、Memcached、MongoDB |

> **Redis 是最常用的 fact 缓存实现。**

##### JSON File Fact-Caching Backend（p366）

Ansible 把收集到的 facts 写成**控制机上的文件**；文件存在就用文件，不再连主机收集。Example 20-8：

```ini
[defaults]
gathering = smart
# 24-hour timeout, adjust if needed
fact_caching_timeout = 86400
# JSON file implementation
fact_caching = jsonfile
fact_caching_connection = /tmp/ansible_fact_cache
```

- **`fact_caching_connection`** 指定存放 JSON 文件的目录，**目录不存在时 Ansible 会创建**；
- **Ansible 用文件修改时间判断是否已超时**；
- **JSON 文件是最简单的选项，但在多用户/多控制器的场景受限**（文件权限与位置问题）。

##### Redis Fact-Caching Backend（p366）

四步：① 在控制机装 Redis；② 确保 Redis 服务在跑；③ 装 Python 的 Redis 包；④ 改 `ansible.cfg`。Example 20-9：

```ini
[defaults]
gathering = smart
# 24-hour timeout, adjust if needed
fact_caching_timeout = 86400
fact_caching = redis
```

```
$ pip install redis
```

（[[Redis]] 特别适合**扩展到多台机器**的场景。）

##### Memcached Fact-Caching Backend（p367）

同样四步。Example 20-10：

```ini
[defaults]
gathering = smart# 24-hour timeout, adjust if needed
fact_caching_timeout = 86400
fact_caching = memcached
```

```
$ pip install python-memcached
```

#### Parallelism 并行度（p368）

**Ansible 会为每个任务并行连接主机，但不一定并行连接"所有"主机——并行度由一个参数控制，默认是 5。**

两种方式修改。环境变量（Example 20-11）：

```
$ export ANSIBLE_FORKS=8
$ ansible-playbook playbook.yml
```

配置文件（Example 20-12）：

```ini
[defaults]
forks = 8
```

> [!note] 作者的调参经验（很实用）
> - **forks 的数量与控制机的 CPU 核数有关**：**设得太高，上下文切换会拖累性能**（Bas 在自己的机器上设 8）；
> - **也与控制机的内存有关**：**forks 越多，控制进程要跟踪的运行中任务越多，需要的内存越多**；
> - **生产环境里 25 或 50 是相当常见的值**（当然取决于总主机数）。

#### Concurrent Tasks with Async 用 async 并发任务（p368）

**Ansible 引入 async 子句最初是为了绕过"连接超时"问题**：**任务执行时间超过超时值，Ansible 就会断连并报错**；**用 `async` 标记长任务可消除超时风险**。

**但 async 还有另一种用途：在第一个任务还没完成时就启动第二个任务**——适用于**两个都很耗时且互相独立**的任务。

Example 20-13（克隆一个巨大的 **Git** 仓库，同时并行装系统包）：

```yaml
- name: Install git
  become: true
  apt:
    name: git
    update_cache: true
- name: Clone Linus's git repo
  git:
    repo: git://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
    dest: /home/vagrant/linux
  async: 3600                                
  poll: 0                                    
  register: linux_clone                      
- name: Install several packages
  apt:
    name:
      - apt-transport-https
      - ca-certificates
      - linux-image-extra-virtual
      - software-properties-common
      - python-pip
  become: true
- name: Wait for linux clone to complete
  async_status:                              
    jid: "{{ linux_clone.ansible_job_id }}"  
  register: result
  until: result.finished                     
  retries: 3600
```

| 元素 | 含义 |
|---|---|
| **`async: 3600`** | 声明这是一个"**应在 3600 秒内完成**"的 async 任务。**超过该值，Ansible 会自动停掉与该任务关联的进程** |
| **`poll: 0`** | **让 Ansible 派生该异步任务后立刻继续下一个任务**。**若给非零值，Ansible 不会往下走**，而是**周期性轮询该 async 任务的状态，每次轮询之间 sleep `poll` 指定的秒数** |
| **`register`** | **跑 async 必须 register 结果**，结果对象里有 **`ansible_job_id`**，后面用它轮询 |
| **`async_status`** | 用来轮询之前启动的 async 任务的状态；**必须指定 `jid` 标识该任务** |
| **`until` + `retries`** | **`async_status` 只轮询一次**，所以要配 `until: result.finished` 让它**持续轮询直到任务完成或用尽 retries** |

#### Conclusion 小结（p370）

现在你应该知道如何配置 **SSH、pipelining、fact caching、parallelism 和 async** 来让 playbook 跑得更快。下一章讨论 **Ansible 的网络与安全**。

> [!question] 第 20 章自测
> 1. 为什么 SSH 的 TCP 协商会成为"惩罚"？多路复用（ControlPersist）怎么消除它？
> 2. 启用多路复用后的三步行为？control socket 是什么？主连接默认保持多久？
> 3. `ControlMaster` / `ControlPersist` / `ControlPath` 各管什么？`ControlPath` 的五个占位符？
> 4. **ControlPath 太长会发生什么？Ansible 会报错吗？** 官方推荐的 `ansible.cfg` 写法是什么（为什么要用 `%%`）？
> 5. 实测数据：第一次与第二次 SSH 各耗时多少？**为什么能为每个任务省 1-2 秒**（每个任务用几次 SSH）？
> 6. **改了 `ssh_args` 但没生效，可能是什么原因**？
> 7. `ssh_args = -4 -o PreferredAuthentications=publickey` 各部分的作用？为什么服务端调优收益更大？
> 8. 为什么推荐 ed25519？`-a 100` 是什么？
> 9. **pipelining 省掉的是哪一次 SSH 会话**？怎么启用？段名写什么？
> 10. **pipelining 与 `requiretty` 的冲突**：报错长什么样？怎么修？**跑修复 playbook 前必须先做什么**？
> 11. `validate` 子句的工作机制（临时目录 → 校验 → 移动）？`%s` 是什么？为什么 sudoers 必须校验？
> 12. Mitogen 的本质（重写了什么）？版本限制？控制机/目标机各要做什么？它接管的是哪个插件类型？
> 13. fact 缓存的三种实现类型？`gathering = smart` 与 `explicit` 的区别？**用 fact 缓存时 playbook 里不能写什么**？
> 14. **哪些 fact 适合缓存、哪些不适合**？清空缓存用什么参数？
> 15. JSON / Redis / Memcached 三种后端各自的配置项与前置条件？
> 16. `forks` 默认多少？两种改法？**设太高的代价是什么**（CPU / 内存）？生产常见值？
> 17. `async` + `poll: 0` 的语义？`poll` 非零时行为有何不同？`async_status` 为什么必须配 `until`？

### 第 21 章 Networking and Security 网络与安全（p371）

> [!tip] 本章定位
> 前半讲**网络设备自动化**（Ansible 怎么管交换机/路由器/防火墙），后半讲**安全自动化**（合规基线、加固、以及作者对"合规 ≠ 安全"的反思）。
> 复习重点：**网络设备管理的范式与 Linux/Windows 完全不同**——这是本章最反直觉的部分。

#### Network Management 网络管理（p371）

作者的怀旧开场：**telnet 登录控制台、敲几条命令、把配置存进 startup config，完事。** 很长一段时间里只有两种策略：

| 过去的策略 |
|---|
| 买昂贵的**专有软件**来配置设备 |
| 围绕配置文件做**最小工具化**：本地备份配置 → 手工编辑 → 通过控制台拷回设备 |

**两件事改变了局面**：

1. **网络设备厂商开始创建或开放他们的 API**；
2. **Ansible 社区不断往栈的更底层走**：硬件服务器、负载均衡设备、防火墙设备、网络设备、乃至路由器和专用设备。

> [!note] 演进史（考点）
> **Red Hat 在 Ansible 2.5 版统筹了 "Ansible for Network Automation"**；**2.5 到 2.9 之间重心在网络模块**。
> **出于可维护性原因，这个思路后来被放弃，改为 collection**。
> 作者评价：**网络领域也许正是"聚焦 ansible-core + 把认证内容交给 Red Hat 合作伙伴、其余交给社区"这一决策正确的最好证据**——**网络厂商纷纷跟进，或许正因为他们能自主发布内容**（呼应 JP Mens 那篇博客的观点，见第 15 章）。

##### Supported Vendors 支持的厂商（p372）

第一个问题自然是"我用的厂商/网络操作系统支持吗？"。**厂商 collection 的清单太长且太动态，书里不印**，但**社区（Community）命名空间有大量独立于厂商开发的内容**；此外 **`ansible.netcommon` 提供可跨厂商使用的抽象**（意味着有协调与设计，是件好事）。

部分品牌：Arista、Checkpoint、Cisco ACI、Cisco Meraki、Cyberark、F5 Networks、Fortinet、IBM、Infoblox、Juniper、Vyos。

> **其中一些厂商提供可供 **Vagrant** 使用的虚拟设备**；本章示例代码的 Vagrantfile 里包含 **junos、nxosv、vyos**。

> [!warning] 使用规范（考点）
> **显式地、从你安装的 collection 里使用网络自动化模块；并且务必用 FQCN，而不是 Ansible 捆绑模块里的短名。**
> **检查任务文件或 playbook 时，看模块名里有没有点**：例如 **`cisco.iosxr.iosxr_l2_interfaces`**。

##### Ansible Connection for Network Automation 网络连接方式（p372）

管网络设备与管 Windows/macOS/Linux 机器有差别：

| 目标 | 连接方式 |
|---|---|
| Linux | **SSH**（通用） |
| Windows | **WinRM** |
| 其他 | `local`、`docker`、`raw` |

> **用 `uri` 模块走 REST 不算一种 `ansible_connection`，因为我们无法在那种"连接"上使用其他模块。**

> [!abstract] 核心范式差异（本章最关键的一点）
> **网络设备上不跑 Python**，所以网络自动化需要**另一种范式**：
> **网络自动化运行在控制节点上，去和设备的 API 对话。** 因此网络自动化的 playbook 头部通常是：
> ```yaml
>  hosts: localhost 
> ```
> **从控制节点到设备的 `ansible_connection` 取决于平台和你要用的模块的目的。**

| 传输协议 | 用途 |
|---|---|
| **SSH** | 类似"普通" Ansible 里 `command` / `shell` 模块的 CLI 用法 |
| **HTTP/HTTPS** | 通常用于 **REST API** |
| **XML over SSH（netconf）** | **网络配置独有**；需要装 Python 库 **`ncclient`** |

##### Privileged Mode 特权模式（p373）

**不少网络设备区分普通用户模式与执行关键任务的特权模式，用 `ansible_become: true` 进入。**
**注意它用的不是 Linux 里我们熟悉的 sudo 方法，而是名为 `enable` 的方法。**
作者喜欢**把 become 写在任务开头、紧贴 name 下面，便于审计**。

用几个参数配置每类设备的 Ansible 连接，**inventory 的 vars 块是登记这些参数的自然选择**。除了连接协议，**Ansible 还需要知道网络设备的操作系统**。Example 21-1. `playbooks/inventory/hosts`：

```ini
[arista:vars]
# https://galaxy.ansible.com/arista/eos
ansible_connection=ansible.netcommon.httpapi
ansible_network_os=arista.eos.eos
ansible_become_method=enable
[cisco:vars]
# https://galaxy.ansible.com/cisco/ios
ansible_connection=ansible.netcommon.network_cli
ansible_network_os=cisco.ios.ios
ansible_become_method=enable
[junos:vars]
# https://galaxy.ansible.com/junipernetworks/junos
ansible_connection=ansible.netcommon.netconf
ansible_network_os=junipernetworks.junos.junos
ansible_become_method=enable
```

| 厂商 | `ansible_connection` | `ansible_network_os` |
|---|---|---|
| Arista | `ansible.netcommon.httpapi` | `arista.eos.eos` |
| Cisco | `ansible.netcommon.network_cli` | `cisco.ios.ios` |
| Juniper | `ansible.netcommon.netconf` | `junipernetworks.junos.junos` |

##### Network Inventory 网络 inventory（p374）

**虽然我们偏爱 INI 的简洁（以及云和 Vagrant 用动态 inventory），但 YAML 格式更适合"带层级的大型网络拓扑"**（Example 21-2）。

> **建模的最佳实践是回答几个基本问题：它是什么？它在哪？谁拥有它？以及它何时会经历开发、测试、试点、预发、生产？**

Example 21-2. YAML inventory：

```yaml
backbone:
  hosts:
    rt_dc1_noc_p:
      ansible_host: 10.31.1.1
  vars:
    ansible_connection: ansible.netcommon.network_cli
    ansible_network_os: cisco.ios.ios
    ansible_become_method: enable
perimeter:
  hosts:
    proxy_dc1_soc_p:
      ansible_host: 10.31.2.1
    vars:
      ansible_become_method: sudo
network:
  children:
    backbone:
    perimeter:
```

**可以把 inventory 当成图来审视：**

```
ansible-inventory -i inventory/hosts.yml --graph
```

> [!warning] 原文缩进可疑
> `perimeter` 下的 `vars:` 与 `proxy_dc1_soc_p:` 同级、都缩进在 `hosts:` 之下——按 **YAML** 语义，**这会把它解析成一台名叫 `vars` 的主机**，而不是 `perimeter` 组的组变量。对照 `backbone` 的写法（`vars` 与 `hosts` 同级），**`vars:` 应提升一层到 `perimeter` 之下**。

##### Network Automation Use Cases 使用场景（p374）

> **"精心绘制网络图纸就能设计出一套经得起时间考验的企业 IT 基础设施"这一理论，近几十年已被"普遍的熵"证伪**——想想 IT 发展、颠覆性竞争、全球危机、市场波动这些稳定性的敌人。
> **组织必须适应变化的条件，这意味着变化——持续的变化——以及敏捷性。**

多功能团队借助云原生技术自主地服务于业务目标，这一趋势让 **NOC 与 SOC（网络运营中心与安全运营中心）担忧**（说得很委婉）。

**Ansible 可以规模化地检查所有设备与主机的状态，收集配置管理与态势感知所需的 facts；可以配置设备、自动化更新，并测试一切是否按预期运行。总的来说，Ansible 网络自动化相比手工配置设备是巨大进步。**

#### Security 安全（p375）

**每个组织的安全要求都不同。** 美国不同行业有若干安全基线：**CIS、DISA-STIG、PCI、HIPAA、NIST、FedRAMP**（覆盖支付卡、医疗、联邦政府、国防承包商）。欧洲有 **BSI Germany、BSI UK、NCSC** 等国家机构的建议。**如果你的政府不要求某个安全标准，可以参考软件基金会（如 Mozilla）提供的示例。**

> [!note] 项目沿革
> **早在 Red Hat 收购 Ansible, Inc. 之前，就有了"确保符合特定安全基线"的机会。2015 年，Ansible, Inc. 把开源项目 `ansible-lockdown` 的协调工作交给了安全公司 MindPointGroup**（脚注：Bas 也为 CIS 与 DISA-STIG 合规贡献过一些代码）。
> 此后这些内容**部分从 PDF 文档和电子表格迁移成了 playbook**。**安全自动化是 Ansible 正在攻城略地的一个领域。**

**对网络设备、集群和主机做加固，用 Ansible 看起来是个极好的主意。**
**关注点分离是控制论的原则**，所以实践中你会**再找一个扫描工具，根据你选择的安全基线来评估加固 playbook 的结果**。

| 资源 | 说明 |
|---|---|
| **CIS（Center for Internet Security）** | 维护覆盖面很广的操作系统与中间件**网络安全基准**，详细解释各项配置 |
| **商业安全扫描器** | 商业可得 |
| **OpenSCAP** | **免费发布安全指南**，可选适合你行业的 profile，**非常详细地扫描 RHEL 系统的合规性**；**甚至能生成由 Red Hat 背书的 Ansible playbook 来修复偏差** |
| **DevSec Project（德国）** | GitHub 上独立开发者的其它加固项目 |

##### Comply with Compliance? 合规就等于安全吗？（p375）

即便有这些工具在手，**Thompson 的问题依然存在：「你信任谁？」**（脚注：Ken Thompson, "Reflections on Trusting Trust", CACM 27, no. 8, 1984）。往下追问还有更多问题：

- 你更信任一个 Ansible 加固 playbook，还是厂商的扫描结果？
- **合规等同于安全吗？**
- 你所在国家的国家标准是否限制密码学？
- 你的安全决策如何受监控、入侵检测、恶意软件检测、知识产权、公民权利、劳动法、工会和政治的影响？
- 网络安全顾虑是否会妨碍组织达成目标？
- 对话究竟有多私密？

> [!note] SSL  inspection 的两面性
> **SSL 检查在 Web 代理服务器中很常见**，用于避免 PC 感染恶意软件；它让 IT 管理员**看到并干预**公司内浏览器的网站流量。为避免法律问题，这类代理支持"可信/不可信站点类别"列表。
> **它既能帮员工避免病毒和勒索软件，也可能阻碍开发和创新。**
> 
> 另一个好实践：**建立软件库代理来理顺程序员的供应链**（**第 23 章会用 Sonatype Nexus 做一个这样的代理示例**）。**业务用户与 IT 人员的 Web 流量都应受一项"杜绝隐蔽通道"的策略约束。**

##### Secured, but Not Secure "被加固了"≠"安全"（p376）

本章示例代码创建一个名为 **`ansiblebook/Bastion`** 的 Vagrant box，**按 RHEL 8 的 Operating System Protection Profile（OSPP）加固**。该配置 profile 与 **CNSSI-1253** 一致（该标准要求美国国家安全系统遵守特定配置参数）。

**Ansible 角色：**

| Role | 作用 |
|---|---|
| **`ansible_role_ssh`** | 强制实施（自定义的）**系统级 crypto-policy** |
| **`ansible_role_ansible`** | 在这套加固过的操作系统上安装 Python、Python 依赖、Ansible、collection 和 role；**处理卷挂载选项、SELinux 和 fapolicyd 的限制** |

两个 role 已单独发布在 GitHub 上，可在别的 playbook 里复用。

在 kickstart 配置中（Example 21-3），**`org_fedora_oscap` add-on 使用的 profile 是 `ospp`**。**OSPP 基于 crypto policy FIPS**；**`FIPS:OSPP` crypto policy 比 FIPS 更进一步限制算法集**。目前 **FIPS 排除某些密码算法，而美国政府机构强制使用经 NIST 评估的特定算法集**。

Example 21-3. `packer-playbook.yml`：

```yaml
---
- name: Provisioner
  hosts: all
  become: true
  gather_facts: true
  vars:
    crypto_policy: FIPS:OSPP
    intended_user: vagrant
    home_dir: "/home/{{ intended_user }}"
  pre_tasks:
    - name: Generate 4096 bits RSA key pair for SSH
      user:
        name: "{{ intended_user }}"
        generate_ssh_key: true
        ssh_key_bits: 4096
    - name: Fetch ssh keys
      fetch:
        flat: true
        src: "{{ home_dir }}/.ssh/{{ item }}"
        dest: files/
        mode: '0600'
      loop:
        - id_rsa
        - id_rsa.pub
    - name: Install authorized_keys from generated file
      authorized_key:
        user: "{{ intended_user }}"
        state: present
        key: "{{ lookup('file','files/id_rsa.pub') }}"
        exclusive: false
    - name: Fix auditd max_log_file_action
      lineinfile:
        path: /etc/audit/auditd.conf
        regexp: '^max_log_file_action'
        line: max_log_file_action = rotate
        state: present
  roles:
    - ansible_book_ssh
    - ansible_book_ansible
```

> [!warning] 原文不一致
> 正文说两个 role 分别叫 **`ansible_role_ssh`** 和 **`ansible_role_ansible`**，而 Example 21-3 的 `roles:` 里写的是 **`ansible_book_ssh`** 与 **`ansible_book_ansible`**。

**`ansiblebook/Bastion` box 是用 Packer 配置的，为 Vagrant 创建了一对比默认更大的密钥对。** 下载这把 **4096 位 RSA 密钥**后即可用 Vagrant 启动，文件名按 Vagrantfile 里这样指定：

```ruby
config.ssh.private_key_path = "./playbooks/files/id_rsa"
```

Example 21-4. `vagrant-playbook.yml`（跑一次安全审计并把报告生成到你的 Downloads 目录）：

```yaml
---
- name: Security Audit
  hosts: bastion
  become: true
  gather_facts: true
  tasks:
    - name: 'Run the audit and create a report.'
      command:
        oscap xccdf eval \
          --report /tmp/report.html
          --profile ospp
          /usr/share/xml/scap/ssg/content/ssg-rhel8-ds.xml
      no_log: true
      ignore_errors: true
    - name: 'Fetch the report.'
      fetch:
        flat: true
        src: /tmp/report.html
        dest: "~/Downloads/ospp.html"
...
```

> **结果：这台机器通过了 200 项安全测试中的 198 项——相当不错。它确实被加固了。**

**但如果你在这台"已加固"的系统上跑 `ssh-audit`，会看到大量弱点：**

```
# key exchange algorithms
(kex) ecdh-sha2-nistp256      -- [fail] using weak elliptic curves
(kex) ecdh-sha2-nistp384      -- [fail] using weak elliptic curves
(kex) ecdh-sha2-nistp521      -- [fail] using weak elliptic curves
# host-key algorithms
(key) ecdsa-sha2-nistp256     -- [fail] using weak elliptic curves
                              `- [warn] using weak random number generator could 
                              reveal the key
# encryption algorithms (ciphers)
(enc) aes256-cbc              -- [fail] removed (in server) since OpenSSH 6.7, 
unsafe algorithm
                              `- [warn] using weak cipher mode
(enc) aes128-cbc              -- [fail] removed (in server) since OpenSSH 6.7, 
unsafe algorithm
                              `- [warn] using weak cipher mode
# message authentication code algorithms
(mac) hmac-sha2-256           -- [warn] using encrypt-and-MAC mode
(mac) hmac-sha2-512           -- [warn] using encrypt-and-MAC mode
# algorithm recommendations (for OpenSSH 8.0)
(rec) -aes128-cbc             -- enc algorithm to remove
(rec) -aes256-cbc             -- enc algorithm to remove
(rec) -ecdh-sha2-nistp256     -- kex algorithm to remove
(rec) -ecdh-sha2-nistp384     -- kex algorithm to remove
(rec) -ecdh-sha2-nistp521     -- kex algorithm to remove
(rec) -ecdsa-sha2-nistp256    -- key algorithm to remove
(rec) -hmac-sha2-256          -- mac algorithm to remove
(rec) -hmac-sha2-512          -- mac algorithm to remove
```

> [!abstract] 本章最尖锐的洞见
> **类似的弱点在 OpenSSH 8 的默认配置里也能找到**，在那些"**偏向监控而非系统安全**"的国家给出的建议里也能找到。
> **可以用 SSH role 的默认 `crypto_policy: STRICT` 来改用 ed25519 曲线——这更快也更安全**（埃因霍温理工大学的研究已证明）。
> **ed25519 曲线已被提议写入更新版的 FIPS，但 FIPS 186-5 文档仍是 draft 状态。STRICT crypto policy 能通过 ssh-audit。**
> **请注意：你只能得到一个"符合安全基线但密码学偏弱"的系统。**（原文这句结论带有强烈反讽：**compliant 与 secure 并不等价**。）

> [!note] 量子计算的威胁
> 量子计算机的出现对处理敏感信息的组织影响重大：**用流行密码算法加密的数据可能已经被截获，正等着未来的量子计算机来解密。**
> **OpenSSH 在 9.0 版做了改变：默认使用 NTRU 算法和 X25519 ECDH 密钥交换来防止这一点。**

##### Shadow IT 影子 IT（p379）

一系列拷问：你的设备是"**被加固了**"还是"**安全**"？你的安全控制有效吗？限制是在执行策略，还是可以被绕过？公司里的其他设备呢？IT 部门是否把网络基础设施、服务器、数据访问和你的桌面**加固到"你只能把文件发到自己私人邮箱才能干活"的程度**？

**影子 IT = 任何不是在公司治理下采购或交付的计算资源**：私人笔记本、藏在桌子下的旧 PC、个人云订阅、个人服务器等等。
有些公司为了跨越式超越竞争对手，**甚至会另起炉灶开一家全新的公司，以避开几十年积累下来的繁文缛节**。
**如果中央 IT 组织交付的系统达不到开发者的期望，开发者就会自己造一套。**

> 脚注推荐：**Kelly Shortridge** 写过一篇关于这类"安全阻碍主义（security obstructionism）"的精彩博客。

##### Sunshine IT 阳光 IT（p380）

**现代软件最好由自治团队创造**，前提是平台**不阻碍跨部门、跨地域、尤其是跨企业防火墙的生产力**。这些软件团队有所谓的"**智能自主**"——**他们能获取完成工作所需的任何信息、API、AI、SaaS、IaaS、PaaS、源代码、库或工具**，能自己组织工作并**在严格私密的环境下沟通**。**从战略上看这是竞争优势**，可能冲击你在中央 IT 的位置，但别怕！

**阳光 IT 讲的是协作**：**围绕面向互联网的 API、自助式基础设施和安全协作，为团队打造一个公共平台，让他们发光**。除业务专属应用外，一套**赋能技术栈**可以减轻团队负担：

| 赋能要素 |
|---|
| **软件定义基础设施**：以应用为中心 / 基于云 |
| **平台服务**：CI/CD as a service、容器平台 |
| **集成平台**：API 管理器 / 事件流 / 消息 |
| **技术监控** |

> **所以阳光 IT 不是"自治开发团队"，而是"组织内团队之间的协作"**，其中一些核心要素可以反过来强化自治团队。

##### Zero Trust 零信任（p380）

**零信任**（由安全专家 **John Kindervag** 提出的流行术语）认为：传统的"**城堡**"安全模型建立在一个**过时的假设**上——**组织网络内部的一切都应被隐式信任**，靠堡垒机和防火墙守住边界。
**这种隐式信任意味着缺乏细粒度的安全控制**：**一旦进入网络，用户（包括威胁行为者和恶意内部人员）就能自由横向移动、访问或窃取敏感数据。**
**在云与容器技术的时代，这个模型不再奏效。**

厂商会拿身份管理、显式验证、自动化、最小权限等流行词来推销更多东西——**直接把 Kindervag 这段话甩给他们**：

> **"零 Trust 的标志是简单。当每一个用户、每一个数据包、每一个网络接口、每一台设备都不被信任时，保护资产就变简单了。**
> **为降低网络安全环境的复杂度，组织可以优先选择支持'简单'的安全技术与工具：自动化重复的手工任务、集成并管理多个安全工具与系统、以及自动修复已知漏洞。"**
> —— John Kindervag, "The Hallmark of Zero Trust Is Simplicity", *Wall Street Journal*, 2021-04-15

> [!note] 新一代网络安全软件
> 有一代新的网络安全软件**可以用简单的 app 管理**：**管理员可以创建"可信用户组"，其系统可以在不可信网络上互联**，提供**细粒度的用户控制与跨平台加密**。

#### Conclusion 小结（p381）

想学更多网络自动化：**Network Getting Started** 与 **Network Advanced Topics**；想动手就装 Example 15-1 里的 role 和 collection；另见 Mozilla 基金会的建议站点。
**安全自动化是一个足以再写一本书的 Ansible 用例，所幸 Ansible 已经出了一份指南：Security Automation。**
顺着"自动化"这条主线，下一章看 **CI/CD 与 Ansible**。

> [!question] 第 21 章自测
> 1. 过去管理网络设备的两种策略是什么？改变局面的两件事是什么？
> 2. Ansible 网络自动化的演进：**2.5 做了什么、2.5–2.9 重心在哪、后来为什么转向 collection**？
> 3. 使用网络模块的两个硬性规范（关于 collection 与 FQCN）？怎么一眼检查？
> 4. **为什么网络自动化的 playbook 头部通常写 `hosts: localhost`**（与 Linux/Windows 的根本差别是什么）？
> 5. 三种网络传输协议（SSH / HTTPS / netconf）各自用途？netconf 需要装什么 Python 库？
> 6. 特权模式用的是什么 become 方法？三个厂商的 `ansible_connection` 与 `ansible_network_os` 分别是什么？
> 7. 为什么大型网络拓扑更适合 YAML inventory？用什么命令把它当图看？
> 8. 有哪些安全基线（美国/欧洲）？`ansible-lockdown` 的由来？CIS / OpenSCAP 各提供什么？
> 9. **"Comply with Compliance?" 这一节的核心质疑是什么**（合规 = 安全吗）？
> 10. `FIPS:OSPP` 与 FIPS 的关系？OSPP 与 CNSSI-1253 的关系？
> 11. Bastion 示例：为什么"200 项测试过 198 项"仍会被 `ssh-audit` 判出大量弱点？改用哪个 crypto policy 能通过？
> 12. **量子计算对现有加密数据的威胁**？OpenSSH 9 默认改用了什么？
> 13. **Shadow IT 的定义与成因**？Sunshine IT 与它的区别是什么？赋能技术栈包含哪四类？
> 14. 零信任批判的是哪种模型？Kindervag 那句"标志是简单"的完整表述？

### 第 22 章 CI/CD and Ansible（p383）

> [!tip] 本章定位
> **Role 是用 Ansible 编排 IaC 的基本组件。**
> **把系统管理当作软件工程、把软件开发实践应用到 IaC，是敏捷运维的基石之一**：**在软件环境中分级推进变更、并自动化验证变更**，可以**减少错误、提高生产力、获得更多成功的变更和更少的停机时间**。**通过在隔离环境中评估代码质量和自动化测试，你可以在错误的爆炸半径变大之前消除它们。**
> 本章搭一套 CI/CD 环境的核心：**二进制与库的中央仓库代理 + 源码控制系统 + 代码质量工具 + CI 服务器**。
> 示例代码用 **Vagrant** 起四台虚拟机：**Sonatype Nexus3、Gitea、SonarQube、Jenkins**。

#### Continuous Integration 持续集成（p383）

**2006 年 Martin Fowler 发表了关于持续集成（CI）的有影响力文章**，将其描述为：

> **一种软件开发实践：团队成员频繁地集成他们的工作，通常每人每天至少集成一次——导致每天多次集成。每次集成都由一次自动化构建（含测试）来验证，以便尽可能快地发现集成错误。许多团队发现这种做法显著减少了集成问题，让团队能更快速地开发内聚的软件。**

Fowler 的另一句经典：

> **"任何人都应该能拿一台全新的机器，从仓库里检出源码，敲一条命令，就能在自己机器上跑起一个系统。"**

> [!note] 今天的更大挑战
> **现代系统更复杂、常常需要不止一台机器来运行**，而且**它们的基础设施、配置管理、系统运维、安全与合规也常常以代码形式存在**。
> 开发者把所有代码放进版本控制，并在集成机上运行各种任务，以便测试它、并安全地存进仓库，等我们准备好上线时再部署。**简而言之：我们想把这件事自动化。**

##### Elements in a CI System CI 系统的组成（p384）

**把系统所需的一切存进版本控制系统（VCS）是 CI 的前提。** VCS 有两种：

| 类型 | 存什么 |
|---|---|
| **文本型 VCS** | 各种源代码 |
| **制品仓库（artifact repository）** | 二进制数据，如各种软件包 |

###### Artifact repository 制品仓库（p384）

**JFrog Artifactory 与 Sonatype Nexus 是最流行的制品仓库。** 本书示例代码把 **Nexus 部署为 Python 库的代理**。**Nexus 是一个 Java 程序**，部署它的 playbook 可以简单到这样：

```yaml
#!/usr/bin/env ansible-playbook
---
- name: Artefact Repository
  hosts: nexus
  become: true
  roles:
    - role: java
      tags: java
    - role: nexus
      tags: nexus
```

> [!note] 两个细节
> 1. **shebang 写法 `#!/usr/bin/env ansible-playbook`** —— 呼应第 3 章 "Shebang" 一小节：让 playbook 文件自身可执行；
> 2. **inventory 里有一个名为 `nexus` 的组和一台具名服务器**；这个四台服务器的 inventory 是**可复用**的。

role 从 Ansible Galaxy 安装（`roles/requirements.yml`）：

```yaml
---
roles:
  - src: ansible-thoteam.nexus3-oss
    name: nexus
  - src: geerlingguy.java
    name: java
```

`group_vars/nexus`：

```yaml
nexus_config_pypi: true
nexus_config_docker: true
nexus_admin_password: 'changeme'
nexus_anonymous_access: true
nexus_public_hostname: "{{ ansible_fqdn }}"
nexus_public_scheme: http
httpd_setup_enable: false
```

> **Nexus 有很多配置选项，并且是可脚本化的。**
> （`nexus_config_pypi: true` 就是它作为 **Python 库代理**的开关，呼应第 21 章"建立软件库代理"的建议。）

###### Gitea（p385）

**源码版本控制方面，**Git** 是当今最流行的 VCS 选择**，全球厂商和 SaaS 服务广泛实现。知名品牌：**GitHub、Atlassian 的 BitBucket、GitLab（开源）**。**企业环境里常见 BitBucket 与 Confluence、Jira 等 Atlassian 工具搭配使用**；GitHub 与 GitLab 都有企业版并在功能集上竞争。

**如果你想"自建 Git"，轻量选项是 Gitea**：**开源、自托管、有类 GitHub 的 UI 和非常易用的 API**。

在 inventory 里建一个 `git` 组，并写一个把 Gitea 和 MySQL 部署在同一台主机上的 playbook：

```yaml
---
- name: Git Server
  hosts: git
  become: true
  collections:
    - community.mysql
  roles:
    - role: mysql
      tags: mysql
    - role: gitea
      tags: gitea
```

> [!note] 这里示范了第 15 章的 **`collections:` 关键字**——声明后，role 里的模块短名会到 `community.mysql` 里去找。

`roles/requirements.yml`（**collection 与 role 可以写在同一份依赖清单里**）：

```yaml
collections:
  - community.mysql
roles:
  - src: do1jlr.gitea
    name: gitea
  - src: do1jlr.mysql
    name: mysql
```

`group_vars/git`：

```yaml
# https://github.com/roles-ansible/ansible_role_gitea
gitea_db_host: '127.0.0.1:3306'
gitea_db_name: 'gitea'
gitea_db_type: 'mysql'
gitea_db_password: "YourOwnPasswordIsBetter"
gitea_require_signin: false
gitea_fqdn: "{{ ansible_fqdn }}"
gitea_http_listen: '0.0.0.0'
gitea_http_port: '3000'
# https://github.com/roles-ansible/ansible_role_mysql
mysql_bind_address: '127.0.0.1'
mysql_root_password: ''  # insecure
mysql_user_home: /home/vagrant
mysql_user_name: vagrant
mysql_user_password: vagrant
mysql_databases:
  - name: 'gitea'
mysql_users:
  - name: "{{ gitea_db_name }}"
    password: "{{ gitea_db_password }}"
    priv: "{{ gitea_db_name }}.*:ALL"
    state: present
```

> [!warning] 安全提示（原文自己标注了 `mysql_root_password: ''  # insecure`）
> 这只是 Gitea 安装的**起点**，更成熟的设置应当演进（密码用 **ansible-vault**、绑定地址不要只监听 localhost 之外的暴露面等）。

###### Code quality 代码质量（p386）

开发者需要软件质量控制工具，**度量技术债和识别安全热点也需要工具**。**SonarSource SonarQube** 是能提供帮助的开源软件。安装 playbook：

```yaml
 - name: Code Quality
   hosts: sonar
   become: true
   collections:
     - community.postgres
   roles:
     - role: utils
     - role: java
     - role: postgres
       tags: postgres
     - role: sonarqube
```

`roles/requirements.yml`：

```yaml
---
collections:
  - community.postgresql
roles:
  - src: dockpack.base_utils
    name: utils
  - src: geerlingguy.java
    name: java
  - src: lrk.sonarqube
    name: sonarqube
  - src: robertdebock.postgres
    name: postgres
```

`group_vars/sonar` 里有数据库与 SonarQube（也叫 Sonar）的配置以及需要的包。**Sonar 可以用插件扩展，其中有一个运行 `ansible-lint` 的插件**——**对"同时用 Ansible 和其他语言源码"的软件项目很有用**。
**SonarQube 是 Java 程序，但支持许多编程语言。它与 Postgres 配合良好；不过为了建用户，我们得额外装一些包来编译 Python 需要的数据库库。** 至少需要：

```yaml
base_utils:
  - gcc
  - make
  - python36-devel
  - unzip
java_packages:
  - java-11-openjdk-devel
```

> [!warning] 原文不一致
> playbook 里声明的 collection 是 **`community.postgres`**，而 `requirements.yml` 里写的是 **`community.postgresql`**。两者名字不一致（Ansible 中实际存在的是 `community.postgresql`）——照抄时需统一。

###### CI server CI 服务器（p386）

取决于组织如何管理源码，你可能想要自己的构建服务器跑自动化任务。**GitHub 有 Actions，GitLab 有 Runners（在容器里跑自动化任务）**，两者**云上与本地都可用**，商业方案不同。另一种选择是**自建 CI 服务器**，例如 **TeamCity、Atlassian Bamboo 或 Jenkins**。

##### Jenkins（p386）

**Jenkins 是事实标准的 CI 服务器。它是 Java 程序，通过插件高度可定制。** 有多个与 Git 系统配合的插件（**Gitea、GitHub、BitBucket**），**也有 Ansible 与 Ansible Tower 插件**。

> **但对系统管理员来说，搭建 Jenkins 长期以来是一个手工、孤立的流程**：装依赖、运行并配置 Jenkins 服务器、定义流水线、配置任务。**不用说，这些都应尽可能自动化。**

在 inventory 里建 `jenkins` 组，并写部署 playbook（**用的是 Jeff Geerling 写的 role——《Ansible for DevOps》作者，Galaxy/GitHub 上的 @geerlingguy**）：

```yaml
- name: CI Server
  hosts: jenkins
  become: true
  roles:
    - role: epel
      tags: epel
    - role: utils
      tags: utils
    - role: java
    - role: docker
      tags: docker
    - role: jenkins
      tags: jenkins
    - role: configuration
      tags: qa
```

`roles/requirements.yml`：

```yaml
---
roles:
  - src: dockpack.base_utils
    name: utils
  - src: geerlingguy.repo-epel
    name: epel
  - src: geerlingguy.docker
    name: docker
  - src: geerlingguy.java
    name: java
  - src: geerlingguy.jenkins
    name: jenkins
...
```

`group_vars/jenkins`（插件与几个必要工具）：

```yaml
jenkins_plugins:
  - ansible
  - ansible-tower
  - ansicolor
  - configuration-as-code
  - docker
  - docker-build-step
  - docker-workflow
  - git
  - gitea
  - job-dsl
  - pipeline-build-step
  - pipeline-rest-api
  - pipeline-stage-view
  - sonar
  - timestamps
  - ws-cleanup
base_utils:
  - unzip
  - git
docker_users:
  - jenkins
  - vagrant
```

> **这段代码安装 Docker 并允许 Jenkins 使用它**（`docker_users` 里包含 `jenkins`）。

#### Jenkins and Ansible（p389）

> [!warning] 一个容易误解的点
> **安装 Ansible 与 Ansible Tower 插件只是把 `.jpi` 扩展名的 Java 归档加进去——你仍需自己安装 [[Python]] 和 Ansible。**

##### Jenkins configuration as code 配置即代码（p389）

如果你认同配置管理的理念，就会想**自动配置 Jenkins**。**Jenkins 有 API，`geerlingguy.jenkins` role 就用了它（用到 `get_url` 和 `uri` 等方法）。Jenkins 内部主要由 XML 文件配置。**

Table 22-1. Ansible modules for configuring Jenkins：

| Module | Purpose |
|---|---|
| `jenkins_job` | 管理 Jenkins 任务 |
| `jenkins_job_facts` | 获取 Jenkins 任务信息 |
| `jenkins_job_info` | 获取 Jenkins 任务信息 |
| `jenkins_plugin` | 添加/移除 Jenkins 插件 |
| `jenkins_script` | **在 Jenkins 实例中执行 Groovy 脚本** |

> **Groovy 是 Jenkins 内部使用的 JVM 脚本语言。**

也可以从命令行使用 Jenkins（**前提是从 API 下载 Java jarfile**）：

```yaml
- name: Get Jenkins CLI for automation
  get_url:
    url: "http://127.0.0.1:8080/jnlpJars/jenkins-cli.jar"
    dest: /var/lib/jenkins/jenkins-cli.jar
    mode: '0755'
    timeout: 300
  retries: 3
  delay: 10
```

> [!note] 作者的建议（很值得记住）
> **对于 Jenkins 这样复杂的可插拔自动化系统，你应该只用最少量的 Ansible，让它自己管理自己。**
> **插件 configuration-as-code（casC）用一个 YAML 文件配置 Jenkins 的各个部分。**

有了这个 YAML 配置文件，**Jenkins 可以自己安装一些工具**：

```yaml
tool:
  ansibleInstallation:
    installations:
    - home: "/usr/local/bin"
      name: "ansible"
  git:
    installations:
    - home: "git"
      name: "Default"
  jdk:
    installations:
    - properties:
      - installSource:
          installers:
          - jdkInstaller:
              acceptLicense: true
              id: "jdk-8u221-oth-JPR"
  maven:
    installations:
    - name: "Maven3"
      properties:
      - installSource:
          installers:
          - maven:
              id: "3.8.4"
  mavenGlobalConfig:
    globalSettingsProvider: "standard"
    settingsProvider: "standard"
  sonarRunnerInstallation:
    installations:
    - name: "SonarScanner"
      properties:
      - installSource:
          installers:
          - sonarRunnerInstaller:
              id: "4.6.2.2472"
```

> **并非所有工具都受支持**（Git 是用 utils role 装的）。
> **这种方法的巨大好处：Jenkins 会在需要这些工具的构建代理（build agent）上按需安装它们。**
> **构建代理是负载增加时你额外添加的服务器。**

配置 Jenkins 用 YAML 文件的方法（**注意：Jenkins 需要用额外的 Java 属性重启，告诉它去哪里找这些文件**）：

```yaml
- name: Ensure casc_configs directory exists
  file:
    path: "{{ casc_configs }}"
    state: directory
    owner: jenkins
    group: root
    mode: '0750'
- name: Create Jenkins jobs configuration
  template:
    src: jenkins.yaml.j2
    dest: "{{ casc_configs }}/jenkins.yaml"
    owner: jenkins
    group: root
    mode: '0440'
- name: Enable configuration as code
  lineinfile:
    dest: /etc/sysconfig/jenkins
    regexp: '^JENKINS_JAVA_OPTIONS='
    line:>-
      JENKINS_JAVA_OPTIONS="-Djava.awt.headless=true
      -Djenkins.install.runSetupWizard=false
      -Dcasc.jenkins.config={{ casc_configs }}"
    state: present
    mode: '0600'
  notify: Restart Jenkins
- name: Flush handlers
  meta: flush_handlers
  
- name: Wait for Jenkins
  wait_for:
    port: 8080
    state: started
    delay: 10
    timeout: 600
```

> [!note] 完整链路
> **把 YAML 文件装到 `/var/lib/jenkins/casc_configs`，并配置 Java 属性 `-Dcasc.jenkins.config=/var/lib/jenkins/casc_configs`**，告诉 Jenkins 去那里找要应用的配置。
> 这里还串起了第 11 章的 **`meta: flush_handlers`**（立刻重启）与 **`wait_for`**（等 8080 端口起来）——**"改配置 → 立刻生效 → 等服务就绪"的标准三段式**。

##### Jenkins job configurations as code 任务即代码（p391）

**可以用 job-dsl 插件再实现一层自动化。** 插件文档的描述：

> **Jenkins 是管理构建的绝妙系统，人们喜欢用它的 UI 配置任务。不幸的是，随着任务数量增长，维护它们变得乏味，用 UI 的模式就崩塌了。此外这种情况下常见做法是复制任务来创建新任务。但这些"子任务"有脱离原始"模板"的习惯，使得任务之间难以保持一致。**
> **Job DSL 插件试图解决这个问题：允许以程序化形式、在人类可读的文件中定义任务。幸运地是，你不必是 Jenkins 专家也能写这个文件，因为 Web UI 里的配置能直观地翻译成代码。**

**简而言之：基于一个 seed job 生成 Jenkins 任务。** 在 YAML casC 模板里多加一块：

```yaml
jobs:
  - file: /home/jenkins/jobs.groovy
```

然后需要一个描述任务的 Groovy 文件。**作为 Ansible 老手，我们抓过一个 Jinja2 模板** `jobs.groovy.j2`：

```jinja2
{% for repo in git_repositories %}
pipelineJob('{{ repo }}') {
  triggers {
    scm ''
  }
  definition {
    cpsScm {
      scm {
        git {
          remote {
            url('https://{{ git_host }}/{{ git_path }}/{{ repo }}.git')
          }
        }
      }
      scriptPath('Jenkinsfile')
    }
  }
}
{% endfor %}
```

需要的变量：

```yaml
git_host: github.com
git_path: ansiblebook
git_repositories:
  - ansible_role_ssh
  - ansible_role_ansible
  - ansible_role_web
```

安装并用 **Jenkins CLI**（`jenkins-cli.jar`，Jenkins 的 Java 命令行工具）激活任务：

```yaml
- name: Create Job DSL plugin seed job
  template:
    src: jobs.groovy.j2
    dest: /home/jenkins/jobs.groovy
    owner: jenkins
    mode: '0750'
- name: Activate jobs configuration with Jenkins CLI
  command: |
    java -jar jenkins-cli.jar \
    -s http://127.0.0.1:8080/ \
    -auth admin:{{ jenkins_admin_password }} \
    reload-jcasc-configuration
  changed_when: true
  args:
    chdir: /var/lib/jenkins
```

#### Running CI for Ansible Roles 为 role 跑 CI（p393）

**Molecule（第 14 章）是做 role 质量保证的好框架。** 要自动化一个 Jenkins 任务，在**每个要用 Jenkins 的源码仓库的根目录**加一个 Groovy 脚本，命名为 **`Jenkinsfile`**。示例里的 Jenkinsfile **为每一个想用的 Molecule 阶段定义一个 Jenkins stage**，并在最前面放一个信息性 stage：

```groovy
pipeline {
  agent any
  options {
    disableConcurrentBuilds()
    ansiColor('vga')
  }
  triggers {
    pollSCM 'H/15 * * * *'
    cron 'H H * * *'
  }
  stages {
    stage ("Build Environment") {
      steps {
        sh '''
          source /usr/local/bin/activate
          python -V
          ansible --version
          molecule --version
        '''
      }
    }
    stage ("Syntax") {
      steps {
        sh '(source /usr/local/bin/activate && molecule syntax)'
      }
    }
    stage ("Linting") {
      steps {
        sh '(source /usr/local/bin/activate && molecule lint)'
      }
    }
    stage ("Playbook") {
      steps {
        sh '(source /usr/local/bin/activate && molecule converge)'
      }
    }
    stage ("Verification") {
      steps {
        sh '(source /usr/local/bin/activate && molecule verify)'
      }
    }
    stage ("Idempotency") {
      steps {
        sh '(source /usr/local/bin/activate && molecule idempotence)'
      }
    }
  }
}
```

> [!info] 建议复习原书图表：第 394 页 - 图 22-1 Jenkins pipeline for Ansible role
> 一句话概括：**Jenkins 流水线把 Molecule 的各个 stage 显示成一目了然的进度条**。
> 核心结论是 **Molecule 的阶段（syntax / lint / converge / verify / idempotence）可以 1:1 映射成 Jenkins 的 stage**——这就是"**role 的 CI**"的标准形态。

> **Jenkinsfile 有非常多的可能性。这只是与 Molecule 阶段对应良好的一个简单例子，其它任务未实现**（详见 Jenkins 的流水线文档）。

#### Staging 分级环境（p394）

**大多数开发软件的组织都有一份 staging 蓝图。Staging 指的是在软件生命周期中为不同目的运行相互分离的环境**：**在虚拟桌面上开发 → 在 dev 环境构建 → 在 test 环境测试 → 部署做"验收（acceptance）" → 最终生产。**

> [!info] 建议复习原书图表：第 395 页 - 图 22-2 Different staging environments
> 一句话概括：**dev / test / acceptance / production 等多套环境的分级图**。
> 核心结论是**尽早发现问题**，并且**要用网络隔离和安全控制（防火墙、访问管理、冗余）**。

**基础配置很快就变成一头相当复杂难以管理的野兽，但 Jenkins——尤其是被限制在这类环境里的 Jenkins agent——能以合理安全的方式自动化 staging 流程。**

#### Ansible Plug-in（p395）

**Ansible Jenkins 插件为 Jenkins 任务里的一个构建步骤提供用户界面。** 如果你**想用带 Jenkinsfile 的流水线任务**，可以用下面这段 snippet 把 playbook 作为流水线的一部分运行：

```groovy
ansiblePlaybook become: true, colorized: true, credentialsId: 'Machines', 
disableHostKeyChecking: true, installation: 'ansible', inventory: 
'inventory/hosts', limit: 'webservers', playbook: 'playbooks/playbook.yml', 
tags: 'ssh', vaultCredentialsId: 'ANSIBLE_VAULT_PASSWORD'
```

> [!info] 建议复习原书图表：第 396 页 - 图 22-3 Jenkins Snippet Generator for Ansible playbook build step
> 一句话概括：**用 Snippet Generator 参数化这个构建步骤**。
> 核心结论是**UI 里点选参数即可生成上面的 `ansiblePlaybook` 调用**（`inventory` / `limit` / `playbook` / `tags` / `vaultCredentialsId` 等都能在这里配）。

> [!note] 用 Jenkins 跑 playbook 的优势
> **集中执行与集中日志。** 对已经熟悉并使用 Jenkins 的开发团队来说是自然契合。
> **前提：Jenkins 服务器或将要执行任务的 Jenkins agent 上必须有 Ansible。**

#### Ansible Tower Plug-in（p397）

**如果你在用 Ansible Automation Controller 自动化企业生产环境（见第 23 章），并且你在开发应用，那你也会想用 Ansible Tower 插件。**

| 对比 | Jenkins | Ansible Automation Controller |
|---|---|---|
| 扩展性 | 一般 | **更好的扩展性**（可用团队数量、**基于角色的访问控制 RBAC**） |
| 安全特性 | 一般 | **更多安全特性** |

**为了内控的职责分离，组织常常创建 staging 环境并限制对生产环境的访问。**
**开发者可以被授予"用一个明确定义的 playbook + 机器 + 凭据 + 其它预填选项组合来启动一个任务或工作流"的权限。**
**用 Jenkins 启动一个 job template，可以是迈向持续交付的一大步！**
**用 Jenkins Snippet Generator，可以创建对 Ansible Automation Controller 的细粒度访问，以指定参数启动一个 playbook（即 job template）。**
**你可以把凭据安全地存放在 Ansible Automation Controller 里，并把它们的使用委派给 Jenkins 任务**——这意味着**开发者不需要登录到 inventory 去部署他们的应用**（他们可能懒得做，也可能出于合规/风险原因不被允许）。

> **这个插件可以在软件于 staging 环境构建并测试之后使用，用来把应用部署到生产。**

用 Snippet Generator 在 Jenkinsfile 里组合出这样一个最终构建步骤：

```groovy
ansibleTower jobTags: 'appdeploy', jobTemplate: '1234', jobType: 'run', limit: 
'web', throwExceptionWhenFail: false, towerCredentialsId: 
'ANSIBLE_VAULT_PASSWORD', towerLogLevel: 'false', towerServer: 'tower'
```

> [!info] 建议复习原书图表：第 398 页 - 图 22-4 Jenkins Snippet Generator for Ansible Tower job template build step
> 一句话概括：**Snippet Generator 生成"调用 Tower/AAP job template"的构建步骤**。
> 核心结论是**Jenkins 负责"构建与测试"，AAP 负责"受控的生产部署"——两者用凭据与 job template 解耦**。

#### Conclusion 小结（p398）

**Ansible 是复杂软件系统持续交付中的一把好工具。** 它**不仅能管理开发环境，还能通过自动化各种各样"手工做会扼杀生产力"的杂务，深度集成进软件的 staging 流程**。

> [!question] 第 22 章自测
> 1. 为什么"把系统管理当软件工程"能减少错误与停机？Fowler 对 CI 的定义与他那句"virgin machine"名言？
> 2. CI 系统的两类 VCS 分别存什么？最流行的两个制品仓库是什么？
> 3. Nexus 示例里 playbook 的 shebang 有什么讲究？`nexus_config_pypi` 的意义？
> 4. Gitea 的定位？示例 playbook 里 **`collections:` 关键字**起什么作用？
> 5. SonarQube 的作用？它与 Ansible 的结合点（哪个插件）？示例里 collection 名字有什么不一致？
> 6. CI 服务器的几种选择（GitHub Actions / GitLab Runners / 自建）？Jenkins 为什么被称为"事实标准"？
> 7. **装了 Ansible 插件≠装了 Ansible**——这句话的含义？
> 8. Table 22-1 里五个 Jenkins 相关模块各干什么？Groovy 与 Jenkins 的关系？
> 9. **configuration-as-code（casC）的思路**？那段 `JENKINS_JAVA_OPTIONS` 里的三个 Java 属性各是什么？为什么后面要 `meta: flush_handlers` + `wait_for`？
> 10. **job-dsl 插件解决什么问题**（UI 配任务的三个痛点）？`jobs.groovy` 是怎么用 Jinja2 生成的？
> 11. **Jenkinsfile 如何把 Molecule 的五个阶段映射成 stage**？
> 12. Staging 的五个阶段？为什么要网络隔离与安全控制？Jenkins agent 在其中扮演什么角色？
> 13. `ansiblePlaybook` snippet 里各参数（inventory / limit / tags / vaultCredentialsId）的含义？
> 14. **Jenkins 与 AAP 的分工**（谁做构建测试、谁做生产部署）？凭据存在哪、怎么委派？

### 第 23 章 Ansible Automation Platform（p399）

> [!tip] 本章定位
> **Ansible Automation Platform（AAP）是 Red Hat 提供的商业软件产品；AAP 2 是面向企业的下一代自动化平台。**
> 它由**重新架构的 Automation Controller 4（前身即 Tower/AWX）**和 **Automation Hub（本地化的 Ansible 内容仓库，取代本地 Ansible Galaxy）**组成。
> 本章回答三个问题：**AAP 解决什么问题（访问控制 / 项目 / 清单 / 作业模板）**、**如何用 `awx.awx` 集合把 Controller 本身也自动化**、**为什么 AAP 2 用容器化的执行环境（Execution Environment）替代 Tower 的 Python 虚拟环境**。

#### Ansible Automation Platform 2 的组成（p399）

**Automation Hub 可以由管理员"策展（curate）"以匹配组织的治理策略**，也可以**单纯与社区内容同步**。管理员上传一个 `requirements.yml`（Example 23-1）来定义 Hub 在本地网络上要提供哪些集合——**注意：Automation Hub 需要互联网连接才能下载这些集合**。

> [!info] 建议复习原书图表：第 400 页 - 图 23-1
> **图 23-1 Uploading the requirements file**：**管理员在 Automation Hub 界面上传 requirements 文件**。
> 核心结论：**企业的内容供应链是被"策展"出来的，不是直接连 Galaxy 拉**。

Example 23-1. requirements.yml for community content on Automation Hub：

```yaml
---
collections:
  # Install collections from Ansible Galaxy.
  - name: ansible.windows
    source: https://galaxy.ansible.com
  - name: ansible.utils
    source: https://galaxy.ansible.com
  - name: awx.awx
    source: https://galaxy.ansible.com
  - name: community.crypto
    source: https://galaxy.ansible.com
  - name: community.docker
    source: https://galaxy.ansible.com
  - name: community.general
    source: https://galaxy.ansible.com
  - name: community.kubernetes
    source: https://galaxy.ansible.com
...
```

> [!note] 观察
> **书里选的 7 个集合正好覆盖本书后面几章的主题**：**Windows**（`ansible.windows`）、容器（`community.docker`）、云与 K8s（`community.kubernetes`）、以及**用来自动化 Controller 自身的 `awx.awx`**。

#### 在 ansible.cfg 中配置多个 Galaxy 服务器（p400）

**如果你用的是 AAP 2 里的 Private Automation Hub，可以在 `ansible.cfg` 中配置多个服务器**（Example 23-2）：

```ini
[galaxy]
server_list = automation_hub, release_galaxy, my_org_hub, my_test_hub
[galaxy_server.automation_hub]
url=https://cloud.redhat.com/api/automation-hub/
auth_url=https://sso.redhat.com/auth/realms/redhat-external/protocol/openid-connect/token
token=my_ah_token
[galaxy_server.release_galaxy]
url=https://galaxy.ansible.com/
token=my_token
[galaxy_server.my_org_hub]
url=https://automation.my_org/
username=my_user
password=my_pass
[galaxy_server.my_test_hub]
url=https://automation-test.my_org/
username=test_user
password=test_pass
```

> [!tip] server_list 的查找语义
> **`server_list` 是有序列表，`ansible-galaxy` 按顺序依次尝试**直到找到集合为止。
> 书里的用法：**`my_test_hub` 这类"预发布（staging）环境"用于测试本地集合，最终发布到 `my_org_hub`**。这就是把第 22 章的 staging 思路用在了集合分发上。
> **两种认证方式并存**：`automation_hub` / `release_galaxy` 用 `token`（`automation_hub` 还带 `auth_url` 走 SSO），`my_org_hub` / `my_test_hub` 用 `username` + `password`。

> [!warning] 敏感信息
> **这些 token 与密码是明文写在 `ansible.cfg` 里的**。生产环境应当用第 10 章的 **ansible-vault** 加密，或走 CI 的密钥注入。

#### AAP 2 的架构：控制平面与执行环境解耦（p401）

**AAP 2 的架构受益于容器技术的发展，比上一代更具可扩展性与安全性。最大的差别是：它把控制平面（control plane）与执行环境（execution environments）解耦**（图 23-2）。

> [!info] 建议复习原书图表：第 401 页 - 图 23-2
> **图 23-2 Ansible Automation Platform 2 Architecture**：**控制平面（Automation Controller + Automation Hub）与执行环境分离，执行环境以容器镜像形式挂载运行自动化**。
> 核心结论：**"跑自动化"这件事被彻底容器化了，控制器本身不再背负 Python 依赖**。

> [!info] 建议复习原书图表：第 401 页 - 图 23-3
> **图 23-3 Ansible Execution Environment**：**一个容器镜像里打包了 Ansible、Ansible 内容（集合 / 角色 / 模块 / 插件）以及所有其他依赖**。
> 核心结论：**执行环境 = 自包含、可复制、可移植、可分享的自动化运行时**。

**Ansible Tower 用 Python 虚拟环境（virtualenv）管理依赖**，但**这种方式给 Tower 运维团队带来了挑战**。**AAP 2 引入"自动化执行环境"：即在容器镜像中运行自动化**（图 23-3）。

> [!note] 与前面章节的连接
> 这是对第 15 章 **Collections** 与第 16 章 **Packer** 依赖管理问题的答案：**Linux 包 / Python 版本 / Ansible 版本 / 角色与集合版本**四者都在不断变化，**在多台机器上、或在不同时间点复现同一个执行环境非常困难**。执行环境把这个问题打包进镜像里解决。

#### 安装方式与订阅模型（p402）

**AAP 可以安装在 Red Hat OpenShift 上，也可以安装在 Red Hat Enterprise Linux 8 主机（rhel/8）上。** 本章示例代码**用 Vagrant 在 VirtualBox 上创建开发集群**，并**包含一个 Packer 配置用来创建 rhel/8 的 VirtualBox box**（Packer 见第 16 章）。

**Automation Controller 提供更细粒度的用户与基于角色的访问策略管理**，并配有一个 Web UI（图 23-4）与一个 RESTful API。

> [!info] 建议复习原书图表：第 402 页 - 图 23-4
> **图 23-4 Ansible Automation Controller dashboard**：**Controller 的仪表盘首页**。
> 核心结论：**AAP 不只是命令行，它有"给人看"的界面和"给系统调"的 API 两条路**。

##### Subscription Models 订阅模型（p402）

**Red Hat 以年度订阅方式提供支持，三种订阅类型对应不同的服务等级协议（SLA）**：

| 订阅类型 | 支持与 SLA |
|---|---|
| **Self-Support** | 无支持、无 SLA |
| **Standard** | 有支持，SLA：工作时间（business hours） |
| **Premium** | 有支持，SLA：7×24 小时 |

**所有订阅级别都包含 AAP 的常规更新与发行版本。**

> [!tip] 开发者白嫖路径
> **作为开发者可以免费获得 Red Hat 大量技术资源**：只需**注册 Red Hat Developer Subscription for Individuals**。
> **Ansible Automation Platform Trial**：**Red Hat 提供 60 天免费试用许可证，功能集等同 Self-Support，最多管理 100 台主机。**
> **注册开发者并申请试用后，可以导出许可证清单（license manifest）来激活实例**（图 23-5）。

> [!info] 建议复习原书图表：第 403 页 - 图 23-5
> **图 23-5 Managing subscriptions**：**订阅管理界面，导出 license manifest**。
> 核心结论：**试用许可的激活靠的是"导出清单文件 → 导入实例"这一动作**。

> [!note] AWX 的历史与现状
> **Red Hat 在 2015 年收购 Ansible, Inc. 之后，开始做一个 Ansible Tower 的开源版本，叫 AWX。**
> **AWX 通过 AWX Operator 安装在 Kubernetes 上**（安装步骤见官方文档），**源码在 GitHub 上**。
> 也就是说：**AWX = AAP 的上游开源项目**，功能领先但不提供 SLA。

##### 用 Vagrant 快速评估（p404）

```bash
$ git clone https://github.com/ansiblebook/ansiblebook.git
$ cd ansiblebook/ch23 && vagrant up
```

> [!warning] 排障提示（原书给出）
> **如果 Vagrant 机器在 `https://server03/` 不可达**，可能需要**在 Vagrant 机器内部执行下面这条命令来拉起与 IP `192.168.56.13` 关联的网络接口**：
>
> ```bash
> $ sudo systemctl restart network.service
> ```

#### What Ansible Automation Platform Solves AAP 解决什么（p404）

**AAP 不只是"盖在 Ansible 上的一层 Web UI"：它用访问控制、项目、清单管理以及按作业模板运行作业这些能力扩展了 Ansible 的功能。**

##### Access Control 访问控制（p404）

**在大型企业中，AAP 通过"下放控制权（delegating control）"来管理自动化**：

- **可以为每个部门创建一个组织（organization）**；
- **本地系统管理员可以建立团队（teams）并赋予角色，把员工加进去**，**让每个人获得完成其工作所需的、对受管主机与设备的控制权**。

> [!abstract] 职责分离（separation of duties）
> **AAP 是带着"职责分离"理念构建的——这是个强有力的想法，如果用得好。**
> 设想：**写 playbook 的开发者 ≠ 基础设施的所有者**。
> 具体做法：**为你的 playbook 建一个仓库，为你的清单再建另一个仓库**，这样**拥有自己机器的团队可以创建另一个清单来复用你的 playbook**。
> **AAP 有"组织（organizations）"的概念，组织下有团队，每个团队有不同级别的权限。**

**AAP 充当主机的看门人（gatekeeper）：任何团队或员工都不必拥有对受管主机的直接访问权——这降低了复杂度、提高了安全性**（图 23-6）。

> [!info] 建议复习原书图表：第 405 页 - 图 23-6
> **图 23-6 User management**：**AAP 的用户管理界面**。
> 核心结论：**人不需要直接 SSH 到目标机，权限收敛在平台上**。

**外部认证系统也可以接入**：**Azure AD、GitHub、Google OAuth2、LDAP、RADIUS、SAML、TACACS+**。**把 AAP 接入既有的认证系统（如 LDAP 目录）可以降低每用户的管理成本。**

##### Projects 项目（p405）

**在 AAP 术语里，"项目"只不过是一个装着逻辑上相关的 playbook 与角色的桶（bucket）。**

> [!warning] 与经典 Ansible 项目的重要差异
> **经典 Ansible 项目里，静态清单常常与 playbook、角色放在一起。AAP 把清单分开管理。**
> **项目中任何与清单和清单变量相关的东西（例如组变量、主机变量）在之后都不可访问。**

> [!tip] 目标（hosts）命名的最佳实践
> **这些 playbook 里的 target（例如 `hosts: <target>`）是关键的**：**要明智地选择，在各 playbook 之间使用一个通用名称**。
> **这样你就能把同一批 playbook 用在不同的清单上。**（与第 3 章 **Inventory** 的"清单与 playbook 解耦"呼应。）

**把项目连同 playbook 放在版本控制（SCM）系统中是最佳实践。** **AAP 的项目管理可以配置为从你的 SCM 服务器下载这些项目，并支持主流开源 SCM 系统：Git、Mercurial、Subversion。**

**回退方案**：**如果不想用 SCM，可以在 `/var/lib/awx/projects` 下设置一个静态路径**，让项目**本地驻留在 Automation Controller 上**；**也可以下载一个远程归档包（remote archive）**。

**项目会随时间演进，Controller 上的项目必须更新以与 SCM 保持同步。AAP 有多种更新方案**（图 23-7）：

| 方案 | 说明 |
|---|---|
| **Update on Launch** | **启动时更新**，确保 AAP 拥有项目的最新状态 |
| **定时更新作业** | **在每个项目上设置一个定期调度的更新作业** |
| **手动更新** | **自己掌控更新时机** |

> [!info] 建议复习原书图表：第 406 页 - 图 23-7
> **图 23-7 Ansible Automation Controller project SCM update options**：**项目的 SCM 更新选项界面**。
> 核心结论：**三种同步策略可以叠加使用，"Update on Launch" 是最省心的一种。**

##### Inventory Management 清单管理（p406）

**AAP 允许你把清单当作专门的资源来管理，包括管理其访问控制。**

- **常见模式**：**把生产（production）、预发布（staging）、测试（testing）主机放进各自独立的清单，各自拥有自己的凭据和变量值**；
- **在这些清单内，你可以添加默认变量，并手工添加组和主机**；
- **还可以从某个来源动态查询主机**（例如 **Microsoft Azure Resource Manager**），**并把这些主机放进一个组**（图 23-8）。

> [!info] 建议复习原书图表：第 407 页 - 图 23-8
> **图 23-8 Ansible Automation Controller inventory source**：**清单来源（inventory source）配置界面**。
> 核心结论：**Controller 把第 17 章讲的动态清单插件变成了 UI 上可配置的"来源"，并附带同步调度。**

> [!info] 建议复习原书图表：第 407 页 - 图 23-9
> **图 23-9 Ansible Automation Platform inventory excluded hosts**：**清单中被排除（禁用）的主机**。
> 核心结论：**组变量与主机变量可以在表单字段里添加，会覆盖默认值；你甚至可以点一下按钮临时禁用某台主机，使其被排除在任何作业运行之外。**

##### Run Jobs by Job Templates 用作业模板运行作业（p408）

**作业模板把项目与清单连接起来**（图 23-10）。**它定义允许用户如何把一个项目中的 playbook 执行到所选清单中的特定目标上。**

> [!info] 建议复习原书图表：第 408 页 - 图 23-10
> **图 23-10 Ansible Automation Platform job templates**：**作业模板列表视图**。
> 核心结论：**作业模板 = 项目 × 清单 × 凭据 × 运行参数，是"把自动化能力打包交给别人用"的载体。**

**可在 playbook 层面施加的细化（refinements）**：

- **附加参数（extra variables）与标签（tags）**；
- **指定 playbook 以什么模式运行**：例如**某些用户只被允许以 check mode 执行某个 playbook**，而**另一些用户只被允许在一部分主机上以 live mode 执行**。

**在目标层面，你可以选择一个清单，并可选地把它限制（limit）到某些主机或某个组。**

> [!note] 与命令行参数的对应
> 这里的"模式 / limit / tags"分别对应第 11 章讲过的 `-C/--check`、`--limit`、`--tags`，**只是从命令行参数变成了权限模型的一部分**。

**一个被执行过的作业模板会创建一条新的作业条目（job entry）**（图 23-11）。

> [!info] 建议复习原书图表：第 409 页 - 图 23-11
> **图 23-11 Ansible Automation Platform job entries**：**作业条目列表**。
> 核心结论：**每次运行都留痕，是可审计性的基础。**

> [!info] 建议复习原书图表：第 410 页 - 图 23-12
> **图 23-12 Ansible Automation Platform job detail view**：**单条作业的详细视图**。
> 核心结论：**在每条作业条目的详情视图里，你不仅能看到作业是否成功，还能看到：执行的日期与时间、何时结束、谁启动的、用了哪些参数。你甚至可以按 play 过滤，查看所有任务及其结果。**
> **所有这些信息都存储并保留在数据库中，因此你可以随时审计。**

##### RESTful API（p410）

**Automation Controller 暴露了一个 REST API，让你可以与既有的构建-部署流水线或持续部署系统集成。**

**由于该 API 是可浏览的（browsable），你可以直接在浏览器里打开 `http://<tower_server>/api/v2/` 查看所有可用资源**（图 23-13）：

```bash
$ firefox https://server03/api/v2/
```

**写作本书时，最新的 API 版本是 v2。**

> [!info] 建议复习原书图表：第 411 页 - 图 23-13
> **图 23-13 Ansible Automation Platform API version 2**：**可浏览的 REST API 资源列表**。
> 核心结论：**API 自描述、可在浏览器里点开看，是集成的第一入口。**

> [!tip] 但别直接用 cURL
> **用 API 可以作为一种集成方案，但要访问 Automation Controller，有更好的方式：一个 Ansible 集合 —— `awx.awx`。**

#### AWX.AWX 用 Playbook 自动化 Controller 自身（p412）

**如何只用 API 就在 Automation Controller 里创建一个新用户或启动一个作业？当然可以用 cURL，但 Ansible 提供了更友好的方式：playbook！**

> [!note] 开源状态差异
> **与 AAP 这个商业应用不同，Ansible Tower CLI 是开源软件，以 Apache 2.0 许可证发布在 GitHub 上。**

##### Installation 安装（p412）

```bash
$ ansible-galaxy collection install awx.awx
```

**由于 AAP 使用预配置的自签名 SSL/TLS 证书，在 `tower_cli.cfg` 的模板里跳过验证：**

```ini
[general]
host = https://{{ awx_host }}
verify_ssl = false
oauth_token = {{ awx_token }}
```

> [!warning] 安全取舍
> **`verify_ssl = false` 是因为评估环境用的是自签名证书。生产环境应配置真正的证书与 CA 校验，而不是关掉验证。**

**在访问 API 之前，必须先配置凭据——把 `admin_password` 作为 extra variable 传入**（Example 23-3）。

Example 23-3. awx-config.yml：

```yaml
---
- name: Configure awx
  hosts: automationcontroller
  become: false
  gather_facts: false
  vars:
    awx_host: "{{ groups.automationcontroller[0] }}"
    awx_user: admin
    cfg: "-k --conf.host https://{{ awx_host }} --conf.user {{ awx_user }}"
  tasks:
    - name: Login to Tower
      delegate_to: localhost
      no_log: true
      changed_when: false
      command: "awx {{ cfg }} --conf.password {{ admin_password }} -k login"
      register: awx_login
    - name: Set awx_token
      delegate_to: localhost
      set_fact:
        awx_token: "{{ awx_login.stdout | from_json | json_query('token') }}"
    - name: Create ~/.tower_cli.cfg
      delegate_to: localhost
      template:
        src: tower_cli.cfg
        dest: "~/.tower_cli.cfg"
        mode: '0600'
...
```

> [!tip] 这一段值得逐行复习（它把前面多章的知识点串起来了）
> | 写法 | 出处与含义 |
> |---|---|
> | `hosts: automationcontroller` + `become: false` | **在 Controller 主机上操作，且不需要提权** |
> | `gather_facts: false` | **不需要事实，配合第 20 章的提速思路** |
> | `awx_host: "{{ groups.automationcontroller[0] }}"` | **用第 3 章的 `groups` 魔法变量取出组内第一台主机** |
> | `delegate_to: localhost` | **CLI 命令在本地执行**（第 11 章） |
> | `no_log: true` | **避免密码/令牌泄露到日志**（第 19 章的 `no_log` 同源） |
> | `changed_when: false` | **登录不是"变更"，避免假 `changed`**（第 10 章） |
> | `register: awx_login` | **捕获 stdout**（第 6 章） |
> | `\| from_json \| json_query('token')` | **第 10 章的过滤器 + JMESPath 查询，从 JSON 里取出 token** |
> | `template` + `mode: '0600'` | **第 5 章 **Jinja2** 模板渲染配置文件，权限收紧** |

**这会创建带 token 的 `~/.tower_cli.cfg` 文件。现在你就可以写一个 playbook 来自动化你的 Automation Controller —— 更高一层的自动化（next-level automation）！**

##### Create an Organization 创建组织（p413）

**图 23-13 里的数据模型要求某些对象必须先存在，才能创建其他对象。所以你要创建的第一个东西是组织：**

```yaml
---
- name: Configure Organization
  hosts: localhost
  gather_facts: false
  collections:
    - awx.awx
  tasks:
    - name: Create organization
      tower_organization:
        name: "Tower"
        description: "Tower organization"
        state: present
    - name: Create a team
      tower_team:
        name: "Tower Team"
        description: "Tower team"
        organization: "Tower"
        state: present
```

> [!abstract] 数据模型的铁律
> **一切（everything）都要链接到一个组织或一个清单。**

> [!note] 注意 `collections:` 关键字
> 这里用的是第 15 章讲的 **`collections: - awx.awx`**，因此下面可以用 **`tower_organization` 这样的短名**；**但如果同时装了其他含同名模块的集合，就必须写成 FQCN `awx.awx.tower_organization`**。

##### Create an Inventory 创建清单（p413）

**为了示例代码简单，这里用 `awx.awx` 集合创建了一个简单的 AAP 清单。通常你会用一个指向 Git 仓库的 `tower_project`，并把它作为 `tower_inventory_source` 绑定到 `tower_inventory`：**

```yaml
---
- name: Configure Tower Inventory
  hosts: localhost
  gather_facts: false
  collections:
    - awx.awx
  tasks:
    - name: Create inventory
      tower_inventory:
        name: "Tower Inventory"
        description: "Tower infra"
        organization: "Tower"
        state: present
    - name: Populate inventory
      tower_host:
        name: "{{ item }}"
        inventory: "Tower Inventory"
        state: present
      with_items:
        - 'server01'
        - 'server02'
        - 'server03'
    - name: Create groups
      tower_group:
        name: "{{ item.group }}"
        inventory: "Tower Inventory"
        state: present
        hosts:
          - "{{ item.host }}"
      with_items:
        - group: automationcontroller
          host: 'server03'
        - group: automationhub
          host: 'server02'
        - group: database
          host: 'server01'
```

> [!question] 为什么这里用 `with_items` 而不是 `loop`？
> **原书在此处仍使用 `with_items`**（第 10 章已说明 **`loop` 是推荐的现代写法，`with_items` 等价但未退役**）。**这是原书代码风格不统一的地方，不是笔误**——`tower_group` 的任务还用了 **`item.group` / `item.host` 这种字典项的 `with_items` 变体**。
> 若改写为 `loop`，需要配 `loop_control: loop_var` 或直接用 `item`（**`loop` 的循环变量默认也是 `item`**）。

> [!tip] 与云上 VM 的关系
> **如果你用 Ansible 创建和销毁虚拟机，那你就是以这种方式管理清单的。**（呼应第 17 章 `add_host` / 动态清单。）

##### Running a Playbook with a Job Template 用作业模板跑 Playbook（p414）

**如果你习惯只用 Ansible Core 在命令行跑 playbook，那你大概也习惯了管理员权限。AAP 有办法把这件事建模成一个安全的、可扩展性好的配置。**

**Playbook 存放在像 Git 这样的源码控制系统里。一个项目（project）对应这样一个 Git 仓库。可以用 `tower_project` 模块导入项目：**

```yaml
- name: Create project
  tower_project:
    name: "test-playbooks"
    organization: "Tower"
    scm_type: git
    scm_url: https://github.com/ansible/test-playbooks.git
```

> [!abstract] 命令行方式与 AAP 方式的根本差异
> **当你在命令行运行 Ansible playbook 时，你大概是在清单里配置了 SSH key 或其他登录目标系统的方式。以那种方式运行 playbook 是绑定在你（在 Ansible 控制主机上）的用户账号上的。**
> **如果用 AAP，那么你把机器凭据（machine credentials）存放在（加密的）平台数据库里，用于访问清单中的机器。**
> 结论：**凭据从"个人账号"变成了"平台资源"，可以授权、可以轮换、可以审计。**

**虽然 SSH 私钥属于敏感数据，但有一种方式可以把加密的私钥添加到 Automation Controller，并让它在启动使用该凭据的作业模板时询问 passphrase：**

```yaml
- name: Create machine credential
  tower_credential:
    name: 'Tower Credential'
    credential_type: Machine
    ssh_key_unlock: ASK
    organization: "Tower"
    inputs:
      ssh_key_data: "{{ lookup('file', 'files/tower_ed25519') }}"
```

> [!note] 三个细节
> 1. **`credential_type: Machine`** —— 凭据有多种类型，这里是"机器凭据"；
> 2. **`ssh_key_unlock: ASK`** —— **运行时才询问私钥口令（passphrase）**，口令不落盘，对应第 10 章 **ansible-vault** 的 vault-ID 交互式解锁思路；
> 3. **`lookup('file', 'files/tower_ed25519')`** —— **用第 10 章的 lookup 插件读取本地私钥文件内容**，私钥用的是 **ed25519**（呼应第 20、21 章反复推荐的 ed25519）。

**现在你有了项目、清单，以及用机器凭据访问机器的能力，就可以创建作业模板，把项目里的 playbook 跑在清单里的机器上了：**

```yaml
- name: Create job template
  tower_job_template:
    name: "Test Job Template"
    project: "test-playbooks"
    inventory: "Tower Inventory"
    credential: 'Tower Credential'
    playbook: ping.yml
```

**你大概会想自动化"从作业模板启动一次作业"这件事。`awx.awx` 集合让这变得相当直白。你只需要知道想启动的作业模板的名字：**

```yaml
    - name: Launch the Job Template
      tower_job_launch:
        job_template: "Test Job Template"
```

> [!tip] 委托标准运维
> **作业模板对于标准运维流程（standard operational procedures）非常有用。**
> **到目前为止的例子在开发系统上很容易照着做。当你与多个团队协作时，在启动作业模板时请求输入（survey/额外变量）**：**这样你可以通过询问对方使用哪个清单、哪些凭据，把各种标准任务委托给他们，在他们的基础设施环境上执行。**

#### Using Containers to Run Ansible 用容器运行 Ansible（p416）

**容器在两个方面简化了 Ansible 的使用**：

1. **用 **Molecule** 测试 Ansible 角色**（第 14 章已讨论）；
2. **当外部依赖带来复杂性时**（而**这种复杂性对每个项目或团队可能都不一样**）：
   - **当你引入 Python 库，以及外部的 Ansible 内容（如角色、模块、插件、集合）时，创建并使用容器镜像可以帮助确保它们长期保持更新**；
   - **这里有很多活动部件：Linux 包、Python 版本、Ansible 版本，以及 Ansible 角色与集合，它们都在不断更新**；
   - **要在多台机器上、或在不同时间点获得相同的 Ansible 执行环境是很困难的**。

> [!abstract] 执行环境的价值主张（原文四个形容词，值得背下来）
> **Execution environments are a consistent, reproducible, portable, and sharable method to run Ansible Automation jobs on your laptop in the exact same way as they are executed on the AWX/Ansible Automation Platform.**
> 即：**一致（consistent）、可复现（reproducible）、可移植（portable）、可分享（sharable）**——**在你笔记本上的跑法与在 AWX/AAP 上的跑法完全一致**。

##### Creating Execution Environments 创建执行环境（p416）

**创建 Ansible 执行环境是一个高级话题，在使用 AAP 2 时你可能会需要。**

- **执行环境是从 Python 库 `ansible-runner` 的工作演化而来的**；
- **它们使用 RHEL 8 上的 Podman，并借助一个叫 `ansible-builder` 的 Python 工具来构建**（**Podman 是 RHEL 8 上开发者用的容器运行时**）。

**先创建一个虚拟环境来使用 ansible-builder 与 ansible-runner：**

```bash
$ python3 -m venv .venv 
```

**激活虚拟环境并更新工具：**

```bash
$ source .venv/bin/activate
$ python3 -m pip install --upgrade pip
$ pip3 install wheel
```

**然后安装 ansible-builder 和 ansible-runner：**

```bash
$ pip3 install ansible-builder
$ pip3 install ansible-runner
```

**Ansible Builder 需要一个名为 `execution-environment.yml` 的定义文件：**

```yaml
---
version: 1
ansible_config: 'ansible.cfg'
dependencies:
  galaxy: requirements.yml
  python: requirements.txt
  system: bindep.txt
additional_build_steps:
  prepend: |
    RUN pip3 install --upgrade pip setuptools
  append:
    - RUN yum clean all
```

> [!tip] 三类依赖各归其位
> | 键 | 内容 | 对应文件 |
> |---|---|---|
> | `dependencies.galaxy` | **Ansible 需求** | `requirements.yml`（第 15 章同款） |
> | `dependencies.python` | **Python 库** | `requirements.txt` |
> | `dependencies.system` | **二进制依赖**（如 `git`、`unzip`） | `bindep.txt` |
> | `additional_build_steps.prepend` | **在默认构建步骤前插入的命令** | `RUN pip3 install --upgrade pip setuptools` |
> | `additional_build_steps.append` | **在构建末尾追加的命令** | `- RUN yum clean all` |

**Python 库应列在 `requirements.txt` 中，Ansible 需求列在 `requirements.yml` 中。二进制依赖使用了一种新的文件类型，比如 `git` 和 `unzip` 包——它们在 `bindep.txt` 中连同其平台的包管理器一起列出：**

```ini
git [platform:rpm]
unzip [platform:rpm]
```

> [!note] bindep 格式
> **`[platform:rpm]` 是 bindep 的"按平台指定"语法**——**这样同一个 `bindep.txt` 在 Debian 系（`platform:dpkg`）与 RHEL 系（`platform:rpm`）下可以给出不同的包名**，实现跨发行版构建。

**一旦你对执行环境的定义满意，就可以构建它：**

```bash
$ ansible-builder \
--build-arg ANSIBLE_RUNNER_IMAGE=quay.io/ansible/ansible-runner:stable-2.11-latest \
-t ansible-controller -c context --container-runtime podman
```

**要使用这个执行环境，围绕下面这条命令创建一个包装脚本：**

```bash
$ podman run --rm --network=host -ti \
    -v${HOME}/.ssh:/root/.ssh \
    -v ${PWD}/playbooks:/runner \
    -e RUNNER_PLAYBOOK=playbook.yml \
    ansible-controller
```

> [!tip] 包装脚本的每个参数在干什么
> | 参数 | 作用 |
> |---|---|
> | `--rm` | **跑完即删容器** |
> | `--network=host` | **用主机网络，才能连到被管主机**（否则容器自带网络命名空间，出不去） |
> | `-ti` | **交互式 TTY** |
> | `-v ${HOME}/.ssh:/root/.ssh` | **把 SSH 私钥挂进容器**（对应前面 `tower_credential` 的思路） |
> | `-v ${PWD}/playbooks:/runner` | **把本地 playbook 目录挂到 ansible-runner 期望的 `/runner`** |
> | `-e RUNNER_PLAYBOOK=playbook.yml` | **用环境变量指定要跑哪个 playbook** |
> | `ansible-controller` | **上一步 `-t` 打出的镜像名** |

> [!warning] 原书排版小瑕疵
> **挂载参数一处写成 `-v${HOME}/...`（无空格）、另一处写成 `-v ${PWD}/...`（有空格），两种写法 shell 都能接受，仅为风格不统一。**

#### Conclusion（p417）

**Ansible Automation Platform 2 是一个面向企业范围的 IT 自动化产品。**

- **Automation Controller（前身为 Ansible Tower）提供基于角色的访问控制、职责分离与委托（delegation）**；
- **Ansible 项目从源码控制中获取，凭据可以被安全管理，清单可以被分配（allocated），并且每一次系统变更都可以被追责（accounted for）**；
- **这使得拥有数百个团队的组织能够管理数万台机器**——**难怪许可证成本是按主机数量计算的**。

**Automation Hub 提供由 Red Hat 合作伙伴创建的 Ansible 集合，同时让管理员能够策展社区内容，并限制或替换对 Ansible Galaxy 的访问。**

**在 AAP 2 中，Ansible 执行环境把软件依赖隔离在容器里，这比 Ansible Tower 使用的虚拟环境提供了更大的灵活性：**

- **你可以简单地把 Ansible 的"技术债"（需要的特定版本、冲突的库等）分别存放在几个容器里**；
- **执行环境可以由团队自己构建，而不必由管理员构建——这省去了交接（handovers）**。

> [!question] 第 23 章自检
> 1. **AAP 2 由哪两个主要部分组成？Automation Controller 4 的前身叫什么？**
> 2. **Automation Hub 与"本地 Ansible Galaxy"是什么关系？它下载集合需要什么网络条件？**
> 3. **在 `ansible.cfg` 里配置多个 galaxy server 时，`server_list` 的顺序有什么语义？**
> 4. **`[galaxy_server.*]` 段支持哪两种认证方式？分别用哪些键？**
> 5. **AAP 2 架构"最大的差别"是什么（一句话）？**
> 6. **Ansible Tower 管理依赖用的是什么？AAP 2 改成了什么？为什么前者有问题？**
> 7. **AAP 可以安装在哪两种环境上？本章示例用什么方式搭开发环境？**
> 8. **三种订阅类型及其 SLA 分别是什么？试用许可的期限与主机上限是多少？**
> 9. **AWX 是什么？它怎么安装、用什么许可证？**
> 10. **Vagrant 机器在 `https://server03/` 不可达时，原书给的排障命令是什么？**
> 11. **职责分离（separation of duties）在 AAP 里的具体落地建议是什么（playbook 仓库 vs 清单仓库）？**
> 12. **为什么说 AAP 是主机的"gatekeeper"？它支持哪些外部认证系统？**
> 13. **AAP 中"项目"的定义是什么？为什么项目里的 group_vars/host_vars 之后不可访问？**
> 14. **不用 SCM 时，项目可以放在哪个本地路径？项目同步有哪三种方案？**
> 15. **清单管理中"生产/预发布/测试"的常见模式是什么？如何临时排除某台主机？**
> 16. **作业模板连接了哪两样东西？可以在哪两个层面做细化（各举一例）？**
> 17. **作业详情视图里保留了哪些审计信息？**
> 18. **REST API 的入口路径是什么？当前版本是 v2 还是 v3？**
> 19. **`awx-config.yml` 里 `awx_token` 是怎么从登录输出里取出来的（写出过滤器链）？**
> 20. **AAP 数据模型的两条铁律是什么（"一切都要链接到……"；"第一个要创建的对象是……"）？**
> 21. **`tower_credential` 的 `ssh_key_unlock: ASK` 解决了什么问题？私钥如何读入？**
> 22. **`tower_project` / `tower_job_template` / `tower_job_launch` 三者的依赖关系是什么？**
> 23. **执行环境的四个形容词是什么？它们解决了哪四类"活动部件"的问题？**
> 24. **构建执行环境的工具链是什么（虚拟环境 → 工具 → 定义文件 → 构建命令）？**
> 25. **`execution-environment.yml` 里 galaxy / python / system 三类依赖分别对应哪些文件？`bindep.txt` 的 `[platform:rpm]` 是什么语法？**
> 26. **`podman run` 包装脚本里 `--network=host` 与两个 `-v` 挂载各起什么作用？**
> 27. **为什么执行环境能"省去交接"？**

### 第 24 章 Best Practices 最佳实践（p419）

> [!tip] 本章定位（原书自己的免责声明，值得原样记住）
> **本章提出一组最佳实践，作为"对话的引子（a conversation starter）"，因为我们清楚：最佳实践并不太能迁移到其他语境。**
> **对 Spotify 或 Netflix 有效的东西，对其他公司并不一定有效。**
> **我们的主要目标是让你开始思考这些议题，并讨论那些触发你想象或担忧的点。**
> **这些最佳实践基于设计原则，以及在各种环境中使用 Ansible 的经验。在管理层面上，我们还需要考虑：从业者如何表现（perform），以及如何对 DevOps 团队做基准评估（benchmark）。**

#### Simplicity, Modularity, and Composability 简单、模块化与可组合（p419）

> [!abstract] Ansible 的设计初衷
> **Michael DeHaan 设计 Ansible 是为了以能想到的最简单的方式把无聊的事情自动化**，**因为他想把时间花在更有意思的事情上**。
> **如今没有经验的用户也能浏览 Ansible Galaxy 网站找角色和集合，在几小时内用 Ansible 把东西跑起来。**

**自从 DeHaan 和 Greg DeKoenigsberg 创建 Ansible 社区以来，他们一直在思考和撰写最佳实践——不过文档在 2.9 里叫 "best practices"，到 2.10 改叫 "tips and tricks"。**

> [!note] 术语变迁
> **"最佳实践" → "技巧与窍门"** 这个改名本身就是一种态度：**他们不想让经验被当成教条。**

**他们指出：开源项目更容易获得并留住贡献者，当它具备两个特定的属性时：**

| 属性 | 别名 | 含义 |
|---|---|---|
| **High modularity 高模块化** | **loose coupling 松耦合** | **让人们可以自由地往 Ansible 里加东西** |
| **High option value 高期权价值** | **composability 可组合性** | **让你可以挑挑拣拣、自由搭配** |

**可组合性的两个例子**：
- **你可以从 Galaxy 里挑最适合你场景的东西**；
- **你也可以选择用 Terraform 做基础设施供给（provisioning），而用 Ansible 做系统管理（systems management）**。

> [!tip] 跨生态的共鸣
> **可组合性同时也是 HashiCorp 之道（the Tao of HashiCorp）的基石之一。**（呼应第 17 章"Terraform 负责供给、Ansible 负责配置"的分工。）

#### Organize Content 组织内容（p420）

> [!abstract] 内容组织七条
> 1. **用 GitHub 分享你的 Ansible 内容**，以便协作与长期保存。
> 2. **每个角色、集合、项目、清单各用一个仓库（a repo per role, collection, project, and inventory）。**
> 3. **用类似 GitHub Flow 的工作流来跟踪变更与审批。**
> 4. **管理好你的依赖：发行版、软件包、库、工具。**
> 5. **把文件放在正确的位置，魔法就会发生（Magic happens when you put your files in the right places）。**
> 6. **用对的工具干活：先试着找一个模块（try finding a module first）。**
> 7. **不要用 Ansible 去解决复杂性；试着用 Python 写一个模块。**

> [!warning] 第 7 条最容易被忽视
> **当你发现自己写了一长串 `command` / `shell` + 一堆过滤器去解析输出时，那就是信号：该写模块了。**
> 对应第 19 章 **自定义模块**：**模块是动词（modules are verbs）**，**用 `AnsibleModule` + `argument_spec` 表达"做什么"，而不是"怎么敲命令"**。

#### Decouple Inventories from Projects 清单与项目解耦（p420）

> [!abstract] 解耦六条
> 1. **让项目可复用，以服务多个用户。**
> 2. **让基础设施的所有者（infrastructure owners）在清单里定义对主机的访问。**
> 3. **使用按功能（或角色）命名的组的清单。**
> 4. **用独立的 Git 仓库，把项目与清单组合起来。**
> 5. **创建预发布（staging）环境，以便上线前妥善测试。**
> 6. **使用替代的目录布局（alternative directory layout），为 AWX / Ansible Automation Platform 做准备。**

> [!tip] 与第 23 章闭环
> 这一节是上一章的理论基础：**AAP 里"项目"和"清单"本来就是两种独立资源**（所以项目里的 `group_vars` / `host_vars` 不可访问）。
> **"按功能命名组" + "playbook 里用通用 target 名"** 两者配合，才谈得上"项目可复用"。

#### Decouple Roles and Collections 角色与集合解耦（p420）

> [!abstract] 角色与集合九条
> 1. **要清楚：角色是一种基于已知文件结构，自动加载 vars、files、tasks、handlers 和 templates 的机制。约定优于配置（Convention over configuration）是一种强大的模式。**
> 2. **一个角色把一件事做好（Do one thing well with a role）。**
> 3. **集合是角色、模块、插件等的复合体（composite）。把它们当作组件来测试。**
> 4. **按角色组织内容，便于与其他用户共享。**
> 5. **用 `roles/requirements.yml` 清单来表达带版本的依赖。**
> 6. **区分项目角色、共享角色和 Galaxy 角色。配置 `roles_path` 来搜索这些角色。**
> 7. **使用顶层目录 `files`、`templates`，用于角色模板的本地实现。**
> 8. **`defaults` 里的默认值很容易被用户用 `group_vars` 覆盖。**
> 9. **`vars` 不是给用户改的。**

> [!warning] 第 8、9 条是角色变量设计的分水岭
> 呼应第 9 章 **Roles**：**`defaults/main.yml` 优先级最低、专门留给用户覆盖；`vars/main.yml` 优先级高、被视为"角色内部实现细节"。**
> **判断标准**：**这个变量用户会不会想改？会 → `defaults`；不会 → `vars`。**

#### Playbooks（p421）

> [!abstract] Playbook 五条
> 1. **让 playbook 对非专业人士也易读（note to self——原书作者给自己的提醒）。**
> 2. **用声明式思考：期望状态（desired state），或简单的状态变更。**
> 3. **为新手提供安全的默认值。让整个团队的 IT 变简单。**
> 4. **能简单做的时候，就简单地做（When you can do something simply, do something simply）。**
> 5. **Playbook 是可执行的（带 `#!` shebang）；vars 文件不是。**

> [!note] 第 5 条的实操含义
> **给 playbook 加上 `#!/usr/bin/env ansible-playbook` 并 `chmod +x`，就能直接 `./site.yml` 运行**（本书前面多个示例正是这么写的）。
> **变量文件不能这样执行**——这也从侧面说明：**playbook 是"动作"，vars 是"数据"**。

#### Code Style 代码风格（p421）

> [!abstract] 代码风格五条
> 1. **用原生 YAML 风格格式化 playbook。**
> 2. **编辑器靠文件扩展名来做语法着色和 lint。**
> 3. **始终给你的 playbook、play、task 命名——要考虑到日志输出。**
> 4. **注释以井号（`#`）开头。多使用注释和空行（Overuse comments and empty lines）。**
> 5. **在提交之前发现内容里的问题：使用 `ansible-lint`、`ansible-later`、`yamllint`、`SonarQube`、`Pylint`、`ShellCheck`、`Perl::Critic`，或你项目要求的任何其他 linter 的规则。**

> [!tip] 与第 14 章的衔接
> **`ansible-lint` / `ansible-later` / `yamllint` 正是第 14 章 **Molecule** 的 lint 环节用到的三件套**；**`Pylint`（Python 模块）、`ShellCheck`（shell 脚本）、`Perl::Critic`（Perl 脚本）则对应第 19 章的自定义模块与脚本**。
> **"Overuse comments and empty lines" 是罕见地鼓励"过度"的建议**——因为 **`name:` 和空行直接决定日志与 diff 的可读性**。

#### Tag and Test All the Things 给一切打标签、做测试（p421）

> [!abstract] 标签与测试三条
> 1. **标签（tags）有助于组织 playbook 的执行。你可以运行或跳过 playbook 的某些部分。**
> 2. **标签可以助力测试。用 `unitTest` 标签添加单元测试任务。**
> 3. **用 Molecule 测试角色；验证结果（verify the result）。**

> [!note] `unitTest` 标签的巧思
> **在角色里内置一组带 `unitTest` 标签的验证任务**，就可以**在真实环境上跑 `ansible-playbook ... --tags unitTest` 做冒烟验证**，而**不必额外搭一套测试框架**——这是第 14 章 **Molecule** 之外的轻量补充。

#### Desired State 期望状态（p421）

> [!abstract] 期望状态五条
> 1. **幂等性（Idempotency）：同样的操作应该一次又一次地产出同样的结果。**
> 2. **确保"除非事情真的变了，否则没有任何变更"（no changes unless things change）。**
> 3. **没有不确定性：描述期望状态，并用变量来切换状态。**
> 4. **尽量支持 check mode。**
> 5. **用 delegated driver 测试状态：`molecule converge` 与 `molecule cleanup`。**

> [!warning] 最容易踩的坑：假 changed
> 第 2 条正是第 10 章 **`changed_when` / `failed_when`** 存在的理由：**`command` / `shell` 模块默认永远返回 `changed`，会污染"变更"语义**。
> 第 4 条则对应第 19 章自定义模块里的 **`supports_check_mode`** 与 **`if module.check_mode:` 分支**。

#### Deliver Continuously 持续交付（p422）

> [!abstract] 持续交付四条
> 1. **尽早、尽频繁地安排供给（provisioning）与部署。**
> 2. **在每个环境中使用相同的 playbook，只是凭据不同。**
> 3. **分阶段、以可见的方式（in a visible way）把变更推广到所有环境，使用 Tower 或 Jenkins + ARA。**
> 4. **理解用于滚动更新（rolling updates）的 `serial` 关键字。**

> [!tip] 与前文的三处呼应
> - **"相同的 playbook + 不同凭据"**：正是**第 3 章变量/清单分层**与**第 23 章 AAP 凭据模型**的目标；
> - **"in a visible way"**：对应**第 18 章 ARA 回调插件**（把每次运行结果变成可浏览的记录）；
> - **`serial`**：见**第 11 章**的 **`serial` / `max_fail_percentage`**。

#### Security 安全（p422）

> [!abstract] 安全十条
> 1. **让 vault 变量易于管理。**
> 2. **不要用 root 登录。不要以交互方式使用服务账号（service accounts）。**
> 3. **设计用户与组，以尽量减少特权的使用。**
> 4. **不要把登录名和密码存放在清单里。**
> 5. **用 **ansible-vault** 加密登录名、密码和令牌。**
> 6. **用 vault ID 区分不同的访问级别。**
> 7. **在任务顶部文档化 `become`，便于审计。**
> 8. **加固 SSH 与系统的攻击面。**
> 9. **运行 `ssh-audit` 校验 SSH 加密算法。**
> 10. **考虑使用签名的 SSH 密钥（signed SSH keys）。**

> [!tip] 与第 21 章的关系
> **第 8、9 条直接对应第 21 章的 `ssh-audit` 输出与 STRICT 加固**；**第 6 条对应第 10 章的 vault-ID（`--vault-id prod@prompt`）**；**第 7 条对应第 2 章的 `become` / `become_user`**。
> **"不要用 root 登录"** 与 **`become`** 并不矛盾：**登录用普通账号，需要时提权**。

#### Deployment 部署（p422）

> [!abstract] 部署四条
> 1. **在仓库中创建并存放软件包**，如 **Nexus** 或 **Artifactory**。
> 2. **发布软件是一个"一位的决定"（a one-bit decision），不是字节的传输。**
> 3. **用中央系统或 Git 工作流管理应用的配置。**
> 4. **创建冒烟测试（smoke tests）以确认正确启动，并验证正确的启动顺序。**

> [!note] "one-bit decision" 的含义
> **制品早就构建好、躺在仓库里了；"发布"只是把某个版本号标记为"生产在用"这一位开关**。
> 所以**回滚也只是把这个 bit 拨回去**——这就是第 22 章 **CI/CD** 里制品仓库（Nexus）存在的意义。

#### Performance Indicators 绩效指标（p422）

**如果你是团队经理、scrum master、产品负责人或软件项目的其他干系人，你需要一把尺子（yardstick）。**

> [!abstract] CALMS 框架
> **CALMS 是一个评估"采用 DevOps 流程的能力"的框架，也是在 DevOps 转型过程中衡量成功的一种方式。**
> **Jez Humble（《The DevOps Handbook》的合著者）创造了这个首字母缩略词**，它代表：
>
> | 字母 | 含义 |
> |---|---|
> | **C** | **Culture 文化** |
> | **A** | **Automation 自动化** |
> | **L** | **Lean 精益** |
> | **M** | **Measurement 度量** |
> | **S** | **Sharing 分享** |

**软件工程中"最佳实践采用程度"的关键绩效指标（KPI）包括：**

| 维度 | 自检问题 |
|---|---|
| **Collaboration 协作** | **团队是否在分享技术知识，并主动与其他团队协作以集成应用与环境？** |
| **Automation 自动化** | **团队是否在自动化应用与环境的部署与推广（promotion）流程？** |
| **Culture 文化** | **团队在构建和配置应用与环境时，是否追求改进、最佳实践和共同原则？** |
| **Measurement 度量** | **团队是否在把应用推广到生产环境之前（自动地）确认功能性与非功能性需求？** |
| **Sharing 分享** | **团队是否在提供并接收他们所需要的反馈，以维持对其所管理解决方案的掌控？** |

> [!warning] 原书此处的一处缺失（显式标注）
> **CALMS 缩写里有 L（Lean 精益），但紧接着给出的 KPI 列表只列了 Collaboration / Automation / Culture / Measurement / Sharing 五项，并没有对应 "Lean" 的条目与问题。**
> **原书未解释这一差异；此处忠实记录，不做补全。**

#### Benchmark Evidence 基准证据（p423）

> [!abstract] 六问自检
> **正确应用 Ansible 最佳实践，应当足以为以下所有挑战提供证据：**
>
> | # | 问题 | 对应能力 |
> |---|---|---|
> | 1 | **我们能精确复现我们的任何一个环境吗**——包括操作系统版本、补丁级别、网络配置、软件栈、部署其中的应用及其配置？ | **可复现性**（**Inventory** + **Roles** + 版本化） |
> | 2 | **我们能轻松地对其中任何单项做增量变更，并把该变更部署到任意乃至全部环境吗？** | **增量变更能力**（变量分层 + `--limit` + tags） |
> | 3 | **我们能轻松看到某个环境发生的每一次变更，并追踪回去看清变更究竟是什么、谁做的、什么时候做的吗？** | **可审计性**（第 18 章 ARA / 第 23 章作业历史） |
> | 4 | **我们能满足我们所适用的所有合规要求吗？** | **合规性**（第 21 章 CIS / DISA-STIG / OpenSCAP） |
> | 5 | **团队里每个人都能轻松获得所需信息并做出变更吗？还是说我们的策略反而增加了周期时间、减少了反馈，妨碍了高效交付？** | **自助服务 vs 流程负担** |
> | 6 | **当新成员加入团队时，我们给他们的第一印象是令人兴奋的吗？** | ** onboarding 体验** |

> [!note] 第 6 问很"软"但很关键
> **"enthusiastic first impression"** —— **新人第一天能否从零把环境跑起来**，是第 1 问（可复现）最诚实的检验：**如果新人要问三个人才能配好环境，那"可复现"就是假的。**

#### Final Words 结束语（p424）

> [!info] 作者的话（原书最后一段，值得原样保留大意）
> **写了这么多页之后，我们不敢说你能"两小时学会 Ansible、第三小时部署好 NGINX 和 Postgres"；但读完《Ansible: Up and Running》之后，你可以试着把学到的教给同事，甚至在一个 Meetup 上分享一个演示项目。**
> **Ansible 社区是全球性的！如果你有兴趣加入，去 Ansible 的社区页面即可。Ansible 的讨论组曾在 IRC、GitHub、Discord 和 Reddit 之间迁移**，用于在线讨论与支持。
> **如果你附近没有 Meetup，那就发起一个。如果它不够活跃，那就接过接力棒（take the baton）。**——**Bas 在 2014 年就是这样创办 Ansible Benelux Meetup 小组的。**
> **Meetups 是学习新事物、认识同好的绝佳方式。Bas 对在阿姆斯特丹各地举行的讨论、演示和工作坊有着美好的回忆。感谢大家！**
> **亲爱的读者：我们希望你从这本书和源码仓库中得到了你想要的东西，并且已经学到足够的 Ansible 知识来应对面前的任务。祝好运！**

> [!question] 第 24 章自检
> 1. **原书对本章"最佳实践"给出的免责声明是什么？举一个"不能照搬"的例子。**
> 2. **Ansible 文档在 2.9 和 2.10 之间把术语从什么改成了什么？**
> 3. **让开源项目更容易获得并留住贡献者的两个属性是什么？各自的别名是什么？**
> 4. **"可组合性"的两个例子分别是什么？它与 HashiCorp 之道有什么关系？**
> 5. **"每个 X 一个仓库"里的 X 是哪四类？**
> 6. **"Magic happens when you put your files in the right places" 指的是什么约定？**
> 7. **"不要用 Ansible 去解决复杂性" 这句话建议的替代方案是什么？**
> 8. **清单与项目解耦的六条里，哪一条是直接为 AAP 做准备的？**
> 9. **为什么 AAP 中项目里的 `group_vars` / `host_vars` 不可访问？**
> 10. **角色与集合解耦的九条中，`defaults` 与 `vars` 的分工是什么（一句话）？**
> 11. **`roles_path` 的作用是什么？要区分哪三类角色？**
> 12. **"Playbooks are executable; vars files are not" 靠的是什么机制？**
> 13. **代码风格五条里，哪一条是罕见地鼓励"过度使用"的？为什么？**
> 14. **提交前应该跑哪些 linter（至少说出 5 个）？分别针对什么语言/内容？**
> 15. **`unitTest` 标签的用途是什么？**
> 16. **幂等性与"no changes unless things change"分别对应哪两个模块/关键字？**
> 17. **"尽量支持 check mode" 在自定义模块里如何实现（模块的两个点）？**
> 18. **持续交付四条里，"以可见的方式"推荐用什么工具实现？**
> 19. **滚动更新用哪个关键字？（它在第 11 章还有哪些搭档参数？）**
> 20. **安全十条中，与 SSH 相关的有哪几条？具体工具是什么？**
> 21. **vault ID 用来解决什么问题？**
> 22. **"发布软件是一个一位的决定，不是字节的传输"是什么意思？**
> 23. **CALMS 五个字母分别代表什么？谁提出的？**
> 24. **原书给出的 KPI 五项与 CALMS 五个字母之间有什么不一致？**
> 25. **Benchmark Evidence 的六个问题中，哪一个最考验"可复现性"？为什么？**

## 附录：原书参考文献（Bibliography）（p425）

> [!tip] 怎么用这份书单
> **原书 Bibliography 共 28 条，横跨 SSH、Python、Perl、CI/CD、DevOps、云与 K8s。** 下面按"**本书哪一章会想让你去翻它**"重排，方便按图索骥做延伸阅读。

| # | 作者 | 书名 | 出版方 / 年份 | 关联章节 |
|---|---|---|---|---|
| 1 | **Barrett, Silverman, Byrnes** | **SSH The Secure Shell: The Definitive Guide** | O'Reilly, 2005 | 第 2 / 20 / 21 章（SSH 多路复用、ssh-audit、加固） |
| 2 | **Bauer, Kirk** | **Automating UNIX and Linux Administration** | Apress, 2003 | 第 1 章（自动化史） |
| 3 | **Clark, Mike** | **Pragmatic Project Automation** | Pragmatic Bookshelf, 2004 | 第 22 章（CI） |
| 4 | **Conway, Damien** | **Perl Best Practices** | O'Reilly, 2005 | 第 19 章（Perl 模块 / Perl::Critic） |
| 5 | **Dobies, Wood** | **Kubernetes Operators** | O'Reilly, 2020 | 第 13 章（K8s / Operators） |
| 6 | **Duvall, Matyas, Glover** | **Continuous Integration: Improving Software Quality and Reducing Risk** | Pearson, 2007 | 第 22 章 |
| 7 | **Forsgren, Humble, Kim** | **Accelerate: Building and Scaling High Performing Technology Organizations** | IT Revolution, 2018 | 第 24 章（度量） |
| 8 | **Geewax, JJ** | **Google Cloud Platform in Action** | Manning, 2018 | 第 17 章（云） |
| 9 | **Gift, Jones** | **Python for Unix and Linux System Administration** | O'Reilly, 2008 | 第 19 章（Python 模块） |
| 10 | **Hashimoto, Mitchell** | **Vagrant: Up and Running** | O'Reilly, 2013 | 第 2 / 16 章（**Vagrant**） |
| 11 | **Holzner, Steve** | **Ant: The Definitive Guide** | O'Reilly, 2005 | 第 22 章（构建工具史） |
| 12 | **Humble, Farley** | **Continuous Delivery: Reliable Software Releases through Build, Test, and Deployment Automation** | Pearson, 2011 | 第 22 章（CD） |
| 13 | **Hunt, Thomas** | **The Pragmatic Programmer: From Journeyman to Master** | Addison-Wesley, 2000 | 第 24 章（工程原则） |
| 14 | **Jaynes, Matt** | **Taste Test: Puppet, Chef, Salt, Ansible** | Self-published, 2014 | 第 1 章（同类工具对比） |
| 15 | **Kernighan, Pike** | **The UNIX Programming Environment** | Prentice Hall, 1984 | 全书（Unix 哲学底色） |
| 16 | **Kim, Humble, DeBois, Willis** | **The DevOps Handbook** | IT Revolution, 2016 | 第 24 章（**CALMS 出处**） |
| 17 | **Kleppmann, Martin** | **Designing Data-Intensive Applications** | O'Reilly, 2015 | 第 7 章（Postgres / 应用架构） |
| 18 | **Kurniawan, Yan** | **Ansible for AWS** | Leanpub, 2016 | 第 17 章（EC2） |
| 19 | **Limoncelli, Hogan, Chalup** | **The Practice of Cloud System Administration** | Addison-Wesley, 2014 | 第 17 章 |
| 20 | **Luksa, Marko** | **Kubernetes in Action** | Manning, 2018 | 第 13 章 |
| 21 | **Mell, Grance** | **The NIST Definition of Cloud Computing**（SP 800-145） | NIST, 2011 | 第 17 章（IaaS/PaaS/SaaS 定义出处） |
| 22 | **Morris, Kief** | **Infrastructure as Code: Dynamic Systems for the Cloud Age** | O'Reilly, 2021 | 第 1 / 17 / 24 章（**IaC** 与可组合性） |
| 23 | **Wikibooks** | **OpenSSH/Cookbook/Multiplexing** | 2014-10-28 | 第 20 章（ControlMaster/ControlPersist） |
| 24 | **Oram, Talbott** | **Managing Projects with Make** | O'Reilly, 1986 | 第 3 章（幂等的思想源头：`make` 的目标/时间戳） |
| 25 | **Reitz, Schlusser** | **The Hitchhiker's Guide to Python** | O'Reilly, 2016 | 第 19 / 23 章（venv / pip） |
| 26 | **Ryan, Lucifredi** | **AWS System Administration** | O'Reilly, 2018 | 第 17 章 |
| 27 | **Shafer, Andrew Clay** | **Agile Infrastructure in Web Operations** | O'Reilly, 2010 | 第 1 / 24 章 |
| 28 | **Turnbull, McCune** | **Pro Puppet** | Apress, 2011 | 第 1 章（对比 Puppet） |

> [!warning] 原书 Bibliography 的一处笔误（显式标注）
> **第 12 条原书写作 "Humble, Jeff, and David Farley"**，但**本书正文 p422 写的是 "Jez Humble, coauthor of The DevOps Handbook"**，且**《Continuous Delivery》的实际作者是 Jez Humble 与 David Farley**。
> **此处应为 "Jez Humble"**，原书 Bibliography 拼错了名字；忠实记录原文，不做静默修正。

## 附录：原书索引（未展开）（p427）

> [!info] 索引部分说明
> **原书 Index 从印刷第 427 页开始，约占 20 余页，为纯字母序的"术语 → 页码"对照表**（语料中形如 `add_host module, 83, 312`、`ansible-vault command-line tool, 205-207, 422`）。
> **它没有新增技术内容，本笔记不予展开。**
> 复习时若想按英文术语反查页码，直接翻原书 Index 即可；**本笔记的替代方案是用标题里的印刷页码 + 每章末尾的 `[!question]` 自检题定位。**

> [!note] 索引里几个值得留意的页码（可作为全书速查锚点）
> | 术语 | 原书索引给出的页码 |
> |---|---|
> | **ansible.cfg file** | **22-25**（配置 EC2：305） |
> | **add_host module** | **83, 312** |
> | **agent forwarding** | **118, 360**（Vagrant 机器启用：27） |
> | **all group / all pattern** | **47 / 209** |
> | **always clause**（**block**） | **202, 204** |
> | **ansible-vault command-line tool** | **205-207, 422** |
> | **AnsibleModule Python class** | **337**（`check_mode` 属性 348；导入 340；初始化参数 343-346；解析参数 339；`run_command` 347） |
> | **behavioral inventory parameters** | **65-67, 72** |
> | **Boto3 Python library** | **299** |
> | **callback plugins** | **321-330** |
> | **benchmarking evidence** | **423**（即第 24 章六问） |

> [!note] 书末其余部分
> **Index 之后是 O'Reilly 惯例的封面动物说明（Holstein 奶牛）、装帧与字体说明、版权页（©2022 O'Reilly Media, Inc.），无技术内容，未展开。**

---

## 复习检查清单

> [!question] 全书自检（建议按"能答出几个"给自己打分）
> 1. **Ansible 为什么是 agentless 的？控制节点与被管节点各需要什么？（第 1 章）**
> 2. **"声明式 / 期望状态 / 幂等"三者的关系是什么？举一个非幂等的反例并说明如何修正。（第 1 / 10 章）**
> 3. **`ansible.cfg` 的查找顺序是什么？`[defaults]` / `[ssh_connection]` 里你最常改的 5 个键是什么？（第 2 章）**
> 4. **YAML 的 5 个坑（`yes/no`、缩进、冒号后空格、`{{ }}` 开头需引号、多行字符串）你能各举一例吗？（第 3 章）**
> 5. **inventory 的 INI 与 YAML 两种写法如何对应？`ansible_host`、`ansible_connection`、`ansible_python_interpreter` 分别解决什么问题？（第 4 章）**
> 6. **变量优先级从低到高背得出来吗？`roles/defaults` 与 `roles/vars` 落在哪一级？（第 5 / 9 章）**
> 7. **facts 与 `register` 的区别？`hostvars`、`groups`、`inventory_hostname` 各自怎么用？（第 5 章）**
> 8. **Mezzanine 的四个组件（NGINX / Gunicorn / Postgres / Supervisor）各自职责？为什么需要 `become_user: postgres`？（第 6 / 7 章）**
> 9. **排障三板斧是什么？`--syntax-check`、`-C`、`-D`、`--step`、`--start-at-task` 分别在什么场景用？（第 8 章）**
> 10. **一个 role 的目录里各子目录的加载规则？`meta/main.yml` 依赖如何传递？（第 9 章）**
> 11. **`import_tasks` 与 `include_tasks` 的四点差别？`--list-tasks` 对两者的表现？（第 10 章）**
> 12. **`block` / `rescue` / `always` 的执行顺序？`ansible-vault` 的 vault-ID 用来干什么？（第 10 章）**
> 13. **`serial`、`max_fail_percentage`、`run_once`、`delegate_to`、`throttle` 分别解决什么问题？（第 11 章）**
> 14. **handler 何时触发？`meta: flush_handlers` 与 `listen` 各自的使用场景？（第 11 章）**
> 15. **Windows 主机为什么用 WinRM 而不是 SSH？`win_` 模块里哪个是例外？（第 12 章）**
> 16. **`docker_container` 与 `docker_compose` 各自适合什么场景？`docker_image` 的 `force_source` 与 `source: build` 怎么用？（第 13 章）**
> 17. **Molecule 的 `converge` / `idempotence` / `verify` 三个阶段分别在验证什么？（第 14 章）**
> 18. **为什么需要 Collections？FQCN 是什么？`collections:` 关键字与 FQCN 的关系？（第 15 章）**
> 19. **Packer 在 Ansible 工作流里的位置？用它构建 Vagrant box、云镜像、Docker 镜像各有什么差别？（第 16 章）**
> 20. **EC2 起一台实例的完整链路是什么（AMI → key pair → security group → 实例 → `add_host` → `wait_for`）？（第 17 章）**
> 21. **回调插件分哪三类？`stdout_callback = yaml` 与 ARA 各自解决什么问题？（第 18 章）**
> 22. **自定义模块的五步调用流程（ansiballz / WANT_JSON / 执行 / JSON 输出 / 解析）？`# WANT_JSON` 是给谁看的？（第 19 章）**
> 23. **提速五件套：SSH 多路复用、pipelining、Mitogen、fact caching、forks —— 各自的开启条件与代价？（第 20 章）**
> 24. **`async` + `poll: 0` + `async_status` 适合什么场景？与 `until/retries/delay` 有何不同？（第 10 / 20 章）**
> 25. **网络设备自动化的三种连接类型？"合规 ≠ 安全"这一节的论点是什么？（第 21 章）**
> 26. **CI 环境四件套（制品仓库 / SCM / 质量工具 / CI 服务器）在本书示例里分别对应什么？（第 22 章）**
> 27. **AAP 2 相比 Tower 的最大架构变化是什么？执行环境解决了什么问题？（第 23 章）**
> 28. **CALMS 五个字母分别是什么？原书 KPI 列表与它有哪一处不一致？（第 24 章）**
> 29. **"发布是一个一位的决定"是什么意思？它与制品仓库有什么关系？（第 24 章）**
> 30. **给你一台裸机和一个 Git 仓库，你能否从零重建整套环境？（这是第 24 章第 1、6 问的合并版，也是全书唯一的终极检验）**

> [!tip] 打分建议
> **能流畅答出 ≥24 题**：可以直接上手改造现有 playbook。
> **15-23 题**：重点回炉第 5（变量优先级）、9（roles）、10（include/import）、20（性能）四章。
> **<15 题**：按"目录概览"里的**三遍复习路线**重读，先别急着写生产 playbook。

## 相关笔记

- [[DevOps]] —— **CALMS、三步工作法**与本书第 22 / 24 章的 CI/CD 与度量互为注脚
- [[DevOps实践指南]] —— **《The DevOps Handbook》正是 CALMS 提出者 Jez Humble 的合著作品**
- [[SRE]] —— **与本书第 21 章（合规/安全）、第 24 章（Benchmark Evidence）在"可复现性 + 可审计性"上高度同构**
- [[Jenkins2]] —— **本书第 22 章用 Jenkins 做 role 的 CI（casC / job-dsl / Jenkinsfile）**
- [[Nginx核心知识]] —— **本书第 7 章 Mezzanine 部署里 NGINX 作为反向代理 + TLS 终点**
- [[监控]] / [[prometheus_upandrunning]] —— **自动化完成后的可观测性闭环**
- [[Learning OpenTelemetry Setting Up and Operating a Modern Observability System]] —— **部署流水线的"验证与反馈"环节**
- **IaC** —— **本书第 1 / 17 / 24 章：Terraform 供给 + Ansible 配置的"可组合性"分工**
- **Vagrant** —— **本书第 2 / 16 / 23 章的本地实验环境基石**
- **Molecule** / **ansible-vault** / **Roles** / **Inventory** / **Jinja2** / **幂等性** / **handler** / **block** / **Collections** / **自定义模块** —— **本笔记内部主题锚点**

