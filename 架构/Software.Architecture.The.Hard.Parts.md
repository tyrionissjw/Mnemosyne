---
title: "Software Architecture: The Hard Parts"
source: "Software.Architecture.The.Hard.Parts.pdf"
author: "Neal Ford, Mark Richards, Pramod Sadalage, Zhamak Dehghani"
tags:
  - 架构
  - 软件架构
  - 权衡分析
  - 分布式
  - 复习笔记
date: 2026-09-23
type: review-note
pages: 442
status: 精读完成
rating: 核心必复习
source_chars: 802829
---

# Software Architecture: The Hard Parts

> [!abstract] 全局主线：本书到底在讲什么
> 本书不是最佳实践清单，而是**一套「如何在没有正确答案的场景里做决策」的方法论**。
> 全书围绕一条主链展开：
> 1. **为什么架构没有最佳实践** —— 架构师面对的每一个问题都是「雪花」（snowflake），现有技术生态偶然演化出来的约束决定了当年的主流风格（第 1 章）。
> 2. **先把纠缠的维度拆开** —— 用 **架构量子**（architecture quantum）、**耦合**（静态 / 动态）、**内聚** 把问题分解成可独立分析的维度（第 2 章）。
> 3. **Part I：拆开（Pulling Things Apart）** —— 模块化驱动力 → 代码库可分解性度量（传入/传出耦合、抽象性、不稳定性、主序列距离）→ 组件化分解模式 → 拆分运营数据 → 服务粒度的**拆散力（disintegrator）与聚合力（integrator）**（第 3–7 章）。
> 4. **Part II：装回去（Putting Things Back Together）** —— 复用模式 → **数据所有权**与分布式事务 → 分布式数据访问 → 分布式工作流（编排 vs 协同）→ **Saga** 八种模式 → 契约与标记耦合 → 分析型数据（数据仓库 / 数据湖 / 数据网格）→ 自建权衡分析（第 8–15 章）。
> 5. **统一收口** —— 每一步都用 **ADR（架构决策记录）** 记录决策，用 **架构适应度函数（fitness function）** 治理决策。
>
> 一句话收尾：**不要追求「最好的设计」，而要追求「最不坏的一组权衡」（the least worst combination of trade-offs）。**

> [!tip] 复习建议（怎么用这篇笔记）
> - 本笔记按**原书页码**标注，遇到需要复核的结论可直接翻原书对应页。
> - 每个议题都按「**问题场景 → 候选方案 → 权衡矩阵 → 决策判据**」四段式组织，复习时优先记**决策判据**（什么时候选 A，什么时候选 B）。
> - 贯穿全书的案例是 **Sysops Squad**（Penultimate Electronics 的家电上门维修派单系统），所有模式都在这个单体拆分案例上落地。先记住它的组件表（p18）与数据表（p19），后面每章都要用。
> - 双链术语（如 `[[限界上下文]]`、`[[事件溯源]]`、`[[CQRS]]`）建议配合其他笔记一起复习。

## 目录概览（原书结构，页码为原书页码）

| 部分 | 章节 | 主题 | 页码 |
|---|---|---|---|
| 前言 | Preface | 本书缘起：把《Fundamentals of Software Architecture》写不下的「难题堆」单独成书 | xi |
| 导论 | 1 | What Happens When There Are No “Best Practices”? | 1 |
| Part I | 2 | Discerning Coupling in Software Architecture（耦合与架构量子） | 25 |
| Part I | 3 | Architectural Modularity（模块化驱动力） | 45 |
| Part I | 4 | Architectural Decomposition（代码库可分解性与分解方式） | 63 |
| Part I | 5 | Component-Based Decomposition Patterns（6 个组件化分解模式） | 81 |
| Part I | 6 | Pulling Apart Operational Data（拆分运营数据 + 选数据库类型） | 131 |
| Part I | 7 | Service Granularity（服务粒度：拆散力 vs 聚合力） | 185 |
| Part II | 8 | Reuse Patterns（代码复制 / 共享库 / 共享服务 / Sidecar 与 Service Mesh） | 219 |
| Part II | 9 | Data Ownership and Distributed Transactions（数据所有权 + 最终一致模式） | 249 |
| Part II | 10 | Distributed Data Access（跨服务取数的 4 种模式） | 283 |
| Part II | 11 | Managing Distributed Workflows（编排 vs 协同 + 工作流状态管理） | 299 |
| Part II | 12 | Transactional Sagas（8 种 Saga 模式） | 323 |
| Part II | 13 | Contracts（严格契约 vs 松散契约 + 标记耦合） | 365 |
| Part II | 14 | Managing Analytical Data（数据仓库 / 数据湖 / 数据网格） | 381 |
| Part II | 15 | Build Your Own Trade-Off Analysis（自建权衡分析） | 399 |
| 附录 | A / B / C | 概念术语参考 / ADR 参考 / 权衡参考 | 417 / 419 / 421 |

> [!note] 全书最核心的一句话
> **"Don't try to find the best design in software architecture; instead, strive for the least worst combination of trade-offs."**
> 没有哪个架构特性（**可伸缩性**、**性能**、**可用性**、**可部署性**…）能在设计中被单独最大化；设计成功与否取决于**相互竞争的架构特性之间达成的平衡**。

---

## 前言与导论

> [!abstract] 本部分主线
> 建立整本书的**世界观**：架构问题本质上是决策问题，而决策需要两个工具 —— **ADR（记录决策）** 与 **适应度函数（治理决策）**。
> 同时交代贯穿全书的案例系统 Sysops Squad 与其单体结构。

### 前言 Preface（pxi）

> [!note] 本书的由来
> 两位作者（Neal Ford、Mark Richards）在写《Fundamentals of Software Architecture》时，不断遇到「太难、写不下」的例子 —— 它们**没有简单解法，只有一团混乱的权衡**。
> 他们把这些例子单独堆成一摞，取名 **"The Hard Parts"**，写完前一本后回头看这摞东西，试图回答：**为什么这些问题在现代架构里这么难解？**

关键洞察（前言，pxi）：

| 洞察 | 内容 |
|---|---|
| 数据的地位上升 | 「谁能访问数据、谁能写数据、如何分离分析型与运营型数据」变成了**架构决策**，不再只是 DB 团队的事 |
| 因此扩编作者 | 邀请数据领域的专家（Pramod Sadalage、Zhamak Dehghani）加入，使本书能同时从**架构→数据**和**数据→架构**两个方向做决策 |
| 本书的定位 | 难问题集合 + 让决策变难的权衡 + **一套可复用的权衡分析流程** |

> [!info] 版本信息（原书版权页，p6）
> - 书名：Software Architecture: The Hard Parts，副标题 *Modern Trade-Off Analysis for Distributed Architectures*
> - 作者：Neal Ford, Mark Richards, Pramod Sadalage, Zhamak Dehghani
> - 出版社：O'Reilly Media, Inc.，ISBN `978-1-492-08689-5`，Copyright © 2022
> - 首版发行：`2021-09-23: First Release`（October 2021: First Edition）
> - 配套代码与资料：`http://architecturethehardparts.com`；勘误 `https://oreil.ly/sa-the-hard-parts`

> [!note] 排版约定（原书 p13，复习时用于识别术语）
> - *Italic* —— 新术语、URL、文件名、路径
> - `Constant width` —— 程序清单，以及段落中的程序元素（变量、函数、数据库、数据类型、环境变量、语句、关键字）
> - **`Constant width bold`** —— 用户需要**原样输入**的命令
> - *`Constant width italic`* —— 需要用户按上下文替换的值

---

### 第 1 章 What Happens When There Are No "Best Practices"?（p1）

> [!abstract] 本章主线
> 架构师的问题**没法 Google**。本章回答三件事：
> ① 为什么叫 "The Hard Parts"（hard 一语双关）；
> ② 为什么本书刻意不写技术细节（追求** timeless advice**）；
> ③ 记录与治理架构决策的两件工具：**ADR** 与 **架构适应度函数**；
> 最后给出贯穿全书的案例 **Sysops Squad**。

#### 开篇：为什么没有「最佳实践」（p1）

> [!note] 核心考点：开发者 vs 架构师的问题性质不同
> | 角色 | 问题性质 | 解法 |
> |---|---|---|
> | 开发者 | 有大量**共性**问题（如何配置某个工具） | 搜索即可，Stack Overflow / 博客有答案 |
> | 架构师 | **每一个问题都是雪花（snowflake）** | 需要现场做权衡分析 |
>
> 原因：架构问题**把你所在组织的具体环境、具体约束揉在一起**了 —— 恰好有人遇到一模一样场景并写出来分享的概率极低。

> [!warning] 反直觉结论：不要找银弹
> - Fred Brooks（1986，"No Silver Bullet"）：**没有任何单一的技术或管理进展，能单独承诺在十年内带来一个数量级（十倍）的生产率、可靠性或简洁性提升。**
> - 架构师的真正工作 = **客观地找出并评估一个重大决策两侧的权衡集合**。
> - 作者不用 "best solution" 这个词，因为 "best" 暗示**所有相互竞争的因素都同时被最大化**了 —— 这在架构中不可能。

#### Why "The Hard Parts"?（p2）

> [!note] 标题中 hard 的**双重含义**（必考）
> 1. **hard = 困难**：架构师面对的困难问题，叠加了技术决策的长期影响 + 决策发生时的**人际与政治环境**。
> 2. **hard = 坚硬/固态**（如同 hardware 与 software 之分）：硬的那部分**应该变化得少得多**，因为它是软部分的基础。
>    - 同理，**架构（architecture）是结构性的，设计（design）更容易改变**。本书讲的是架构中「基础性的那部分」。

> [!info] 一句玩笑式定义
> **"Software architecture is the stuff that's hard to change later."** —— 本书讲的就是「那些以后很难改的东西」。

#### Giving Timeless Advice About Software Architecture（p3）

> [!note] 核心考点：技术生态如何偶然地自我替换（微服务为何取代 SOA）
> 历史事件链（原书 p3，务必按因果顺序记）：
> 1. **10 年前的主流**：编排驱动、面向服务的架构（orchestration-driven, SOA）。
> 2. 当时约束：大量公司**合并成企业** → 集成噩梦；当时**开源在大公司里还不可行**（往往是政治原因而非技术原因）。
> 3. 因此架构师强调**共享资源 + 集中式编排**作为解法。
> 4. 转折 1：**开源与 Linux 变得可行** → 操作系统**商业上免费**。
> 5. 转折 2（真正的引爆点）：**Puppet / Chef 等工具**出现 → Linux 变得**运维上也免费**（可用自动化构建以编程方式拉起环境）。
> 6. 结果：能力一旦到位，就催生了**微服务**的架构革命，以及容器与 Kubernetes 这类编排工具的快速涌现。
>
> 结论：**生态以完全出人意料的方式扩张演化；一项新能力引出另一项，最终一块一块地把整个生态替换掉。**

> [!tip] 本书的取舍（复习时不要期待看到具体框架代码）
> 本书**不聚焦技术或实现细节**，聚焦的是：
> - 架构师**如何做决策**
> - 面对新情况时**如何客观地称量权衡**
>
> 当代的场景与例子只是提供细节与上下文，**底层原则是权衡分析与决策**。

> [!warning] 易错点
> "timeless advice" 不是指「这些结论永远有效」，而是指**「做权衡分析的方法」不会过时**；具体技术选型（ESB、Kafka、K8s）都会变。

#### The Importance of Data in Architecture（p4）

> [!note] 核心考点：为什么现代架构变难了 —— 数据进入了架构关注面
> 引用 Tim Berners-Lee：**"Data is a precious thing and will last longer than the systems themselves."**
>
> | 对比 | 早期分布式系统 | 现代微服务 |
> |---|---|---|
> | 数据存放 | 大多数仍**持久化在单个关系型数据库** | 数据被**移进服务边界内** |
> | 完整性与事务 | 交给**数据库**处理 | 变成**一等架构关注点** |
> | 架构师关注 | 主要是服务划分与通信 | 服务划分 + **事务性 + 数据所有权** |
>
> 根本原因：微服务哲学上遵循 DDD 的 **限界上下文**（bounded context），用它来**限制实现细节的耦合范围** —— 而限界上下文把**数据库一起圈进服务边界**，于是**数据问题升级为架构问题**。

> [!note] 必背定义：运营型数据 vs 分析型数据（p4，全书反复使用）
> | 类型 | 定义 | 特征 |
> |---|---|---|
> | **Operational data**（运营型数据） | 业务运转所依赖的数据：销售、交易数据、库存等。公司靠它跑起来；一旦中断，组织撑不了多久 | 定义为 **OLTP（Online Transactional Processing）**，典型操作是 `INSERT` / `UPDATE` / `DELETE` |
> | **Analytical data**（分析型数据） | 数据科学家与业务分析师用于预测、趋势分析、商业智能的数据 | 通常**非事务性、往往非关系型**（可能在图数据库里，或是以不同于原始事务形式的快照存在）；不支撑日常运转，而支撑**长期战略方向与决策** |

> [!warning] 张力来源
> 现代架构中许多 hard parts **源自「数据关注点」与「架构关注点」之间的张力**，Part I 与 Part II 都在拆解这个张力。
> 数据架构师的本能倾向是构建**紧耦合**系统（保证完整性与一致性），这与分布式架构追求的**松耦合**直接冲突。

#### Architectural Decision Records（p5）

> [!note] 核心考点：ADR 是什么
> - 全称 **Architectural Decision Records (ADRs)**；最早由 **Michael Nygard** 在博客中推广，后被 **Thoughtworks Technology Radar** 标记为 **"adopt"**。
> - 形态：**一个短文本文件**（通常 1–2 页），描述一个具体的架构决策。
> - 载体：可用纯文本，但通常用 **AsciiDoc 或 Markdown**，也可用 wiki 页面模板。
> - 作者在前作《Fundamentals of Software Architecture》中用整章讲 ADR。

**本书使用的 ADR 格式（原书 p5，直接背下来）：**

```
ADR: <一个包含该架构决策的简短名词短语>

Context
  一段 1-2 句的问题描述，并列出备选方案（alternative solutions）。

Decision
  陈述架构决策，并给出该决策的详细论证（justification）。

Consequences
  描述决策落地后的各种后果（consequences），并讨论所考虑过的权衡（trade-offs）。
```

> [!tip] 使用约定
> 本书假设**每个 ADR 都是已批准（approved）的**。全书创建的所有 ADR 清单见 **附录 B（p419）**。
> 复习时建议：每读完一章，回想该章产生了哪个 ADR。

#### Architecture Fitness Functions（p6）

> [!note] 核心考点：适应度函数解决的是「治理」问题
> 问题场景：架构师定义了组件之间的关系与设计原则，但**实现者不是架构师自己** —— 怎么保证设计原则真的落地？
> 这属于 **架构治理（architecture governance）** 的范畴：对软件开发的一个或多个方面进行有组织的监督。
>
> 本书的做法：**在许多地方用适应度函数把设计原则与质量原则自动化**。

> [!info] 三次自动化浪潮的类比（原书 p6–7，帮助理解适应度函数的必然性）
> | 时代 | 原本由昂贵角色人工做的事 | 自动化后的结果 |
> |---|---|---|
> | 早期软件工程 | 制造业隐喻 → Waterfall；项目末期漫长的**集成阶段** | XP（Kent Beck，C3 项目）开创**持续集成** → 快速、持续的反馈 |
> | 2000s | 运维手工配置机器 | Linux + 可编程定义虚拟机 → **DevOps**，自动化大量重复运维杂务 |
> | 现在 | **架构治理**：代码评审、架构评审委员会 | **架构适应度函数** —— 把治理自动化 |
>
> 共同模式：**技术进步使某个由昂贵角色承担的重复工作可以被自动化**。

> [!warning] 人工治理为什么不够
> 架构师做代码评审或架构评审委员会（architecture review boards）来评估治理状态 —— 但就像手工配置机器一样，**重要细节很容易从表面的评审中漏掉**。

#### Using Fitness Functions（p7）

> [!note] 必背定义（原书《Building Evolutionary Architectures》，Neal Ford / Rebecca Parsons / Patrick Kua，2017）
> **架构适应度函数（architectural fitness function）= 对某个架构特性或一组架构特性组合执行客观完整性评估的任何机制。**
>
> 逐点拆解：
>
> | 要素 | 含义 |
> |---|---|
> | **Any mechanism（任何机制）** | 工具可以非常多样：专用测试库（测架构结构）、监控器（测性能 / 可伸缩性等运维特性）、混沌工程框架（测可靠性与弹性） |
> | **Objective integrity assessment（客观完整性评估）** | 前提是对架构特性有**客观定义**。架构师不能只说要「高性能网站」，必须给出**可被测试/监控/其他适应度函数度量的客观值** |
> | **Some characteristic or combination of characteristics（单个特性或特性组合）** | 决定适应度函数的**两种作用域**（见下） |

**适应度函数的两种作用域：**

| 作用域 | 定义 | 例子 |
|---|---|---|
| **Atomic（原子的）** | 在**隔离状态**下处理单一架构特性 | 检查代码库中是否存在**组件循环依赖**的适应度函数 |
| **Holistic（整体的）** | 校验**多个架构特性的组合** | 同时检验安全性 + 性能、可伸缩性 + 弹性，确保**组合效果不会负面地影响架构** |

> [!warning] 复合架构特性（composite architecture characteristics）—— 高频考点
> 有些特性**本身不可客观度量，其实是其他可度量特性的复合物**。
> - 例：**"agility（敏捷性）" 不可度量**。但拆开看，敏捷性 = 团队能对生态或领域变化**快速且自信地响应**。
> - 于是可以找到**可度量**的组成特性：**deployability（可部署性）、testability（可测试性）、cycle time（周期时间）** 等。
> - **判据：如果一个架构特性无法度量，往往说明它的定义太模糊。** 追求可度量的属性，才能把适应度函数自动化。
>
> 特性之间的**协同/冲突**（synergy）也要用 holistic 函数覆盖：
> - 提升安全性 → 很可能影响性能；
> - 可伸缩性（scalability）与弹性（elasticity）有时相冲突 —— 支持大量并发用户，会让**应对突发流量**变得更困难。

> [!note] 关键判据：什么时候写适应度函数，什么时候写单元测试？（原书 p8）
> **问一句："执行这个测试需要领域知识吗？"**
> - **需要** → 单元 / 功能 / 用户验收测试（验证领域维度）
> - **不需要** → 适应度函数（验证架构维度）
>
> 例：
> | 校验目标 | 归属 | 理由 |
> |---|---|---|
> | 弹性（elasticity）：应用能否承受用户突发流量 | 适应度函数 | 不需要知道是电商网站还是在线游戏 |
> | 校验邮寄地址的各个部分是否正确 | 传统测试 | 需要领域知识 |
>
> 当然这个划分**不是纯二元的**（有些会交叉），但目标是提供一条心智上的分界线。

**实例 1 —— 组件循环依赖（原书 p8，图 1-1 + Example 1-1）**

> [!info] 建议复习原书图表：第 8 页 - 图 1-1（Cyclic dependencies between components）
> 该图展示组件之间**互相引用**形成的环形依赖（每个组件都引用其他组件中的某些东西）。
> 核心结论：**环形依赖会摧毁模块化** —— 你无法单独复用任何一个组件而不把它依赖的组件一起拖走；一旦这些被依赖的组件又耦合到别的组件，架构就滑向 **Big Ball of Mud** 反模式。

> [!warning] 为什么代码评审救不了循环依赖
> 代码评审**在开发周期中发生得太晚**。如果让开发团队肆意跨代码库 import 一整周再评审，**代码库里的损害已经造成了**。
> 解法：写一个**检测组件循环的适应度函数**，接入持续构建。

```java
// Example 1-1. Fitness function to detect component cycles
public class CycleTest {
    private JDepend jdepend;
    @BeforeEach
    void init() {
        jdepend = new JDepend();
        jdepend.addDirectory("/path/to/project/persistence/classes");
        jdepend.addDirectory("/path/to/project/web/classes");
        jdepend.addDirectory("/path/to/project/thirdpartyjars");
    }
    @Test
    void testAllPackages() {
        Collection packages = jdepend.analyze();
        assertEquals("Cycles exist", false, jdepend.containsCycles());
    }
}
```

> [!note] 关键点
> 使用度量工具 **JDepend** 检查 Java 包之间的依赖；它理解 Java 包结构，**只要存在循环就让测试失败**。
> 把它接到项目的持续构建里，架构师就再也不用担心「手快的开发者」意外引入循环。
> 这是**「重要但不紧急」**实践的绝佳范例：对架构师很重要，对日常编码几乎无感。

**实例 2 —— 分层架构治理（原书 p9，图 1-2 + Example 1-2 / 1-3）**

> [!info] 建议复习原书图表：第 9 页 - 图 1-2（Traditional layered architecture）
> 展示传统分层架构（Controller / Service / Persistence）。
> 核心结论：**分层是为了保证关注点分离（separation of concerns）**，但架构师无法靠图来保证开发者尊重这些层 —— 有人不懂模式的重要性，有人因为「局部性能」等理由「先斩后奏」。必须**用可执行的适应度函数把层间关系固定下来**。

```java
// Example 1-2. ArchUnit fitness function to govern layers
layeredArchitecture()
    .layer("Controller").definedBy("..controller..")
    .layer("Service").definedBy("..service..")
    .layer("Persistence").definedBy("..persistence..")
    .whereLayer("Controller").mayNotBeAccessedByAnyLayer()
    .whereLayer("Service").mayOnlyBeAccessedByLayers("Controller")
    .whereLayer("Persistence").mayOnlyBeAccessedByLayers("Service")
```

```csharp
// Example 1-3. NetArchTest for layer dependencies
// Classes in the presentation should not directly reference repositories
var result = Types.InCurrentDomain()
    .That()
    .ResideInNamespace("NetArchTest.SampleLibrary.Presentation")
    .ShouldNot()
    .HaveDependencyOn("NetArchTest.SampleLibrary.Data")
    .GetResult()
    .IsSuccessful;
```

> [!note] 工具对照
> | 平台 | 工具 | 用途 |
> |---|---|---|
> | Java | **JDepend** | 包依赖 / 循环检测（低层、代码中心） |
> | Java | **ArchUnit** | 分层架构校验（宏结构） |
> | .NET | **NetArchTest** | 同上，C# 平台 |
> | 通用 | **SonarQube** 等代码卫生工具 | 开箱即用地实现了许多常见适应度函数 |

> [!warning] 易错点：objective ≠ static（客观不等于静态）
> - 有些适应度函数返回**无上下文**的值：`true/false` 或数值阈值（如性能阈值）。
> - 有些（称为 **dynamic** 动态适应度函数）**基于上下文返回值**：例如度量可伸缩性时，同时度量**并发用户数**和**每用户性能**；架构师设计成「用户数上升时每用户性能**轻微下降**，但**不能断崖式下跌**」。
> - **只要架构特性的度量是客观的，架构师就能测试它。**

> [!note] 自动化 vs 人工（原书 p11）
> - 大多数适应度函数应当**自动化并持续运行**。
> - 有些**必然是人工的**（manual fitness function）：例如含敏感法律信息的系统，需要律师审查关键部分的修改以确保合法性 —— 无法自动化。
> - 大多数部署流水线支持 **manual stages**，可容纳人工适应度函数。
> - **执行频率**：偶尔按需（罕见）或作为持续集成工作流的一部分（最常见）。**理想情况下尽可能频繁运行 —— 不运行的校验等于没校验。**

> [!info] 企业级治理实例：Equifax 数据泄露（原书 p11–12）
> 事实链（复习时记住时间点）：
> | 时间 | 事件 |
> |---|---|
> | 2017-03-07 | Apache 基金会发布声明，公布 Java 生态流行 Web 框架 **Apache Struts** 的漏洞 **CVE-2017-5638**，并发布补丁 |
> | 2017-03-08 | 美国国土安全部联系 Equifax 等公司，警告该问题 |
> | 2017-03-15 | 他们跑了扫描，**没有发现所有受影响的系统** |
> | 2017-07-29 | Equifax 安全专家识别出黑客行为（关键补丁此前一直未应用到许多老系统） |
> | 2017-09-07 | Equifax（美国大型信用评分公司）宣布发生数据泄露 |
>
> **核心结论**：手工流程易错且会漏掉细节。
> **理想替代方案**：每个项目都跑部署流水线，安全团队在每个团队的流水线里占一个「插槽」，可以部署适应度函数。零日漏洞出现时，**同一个机制**让安全团队向**每个项目**插入一个检查特定框架与版本号的测试；发现危险版本就**让构建失败并通知安全团队**。部署流水线被配置为**对生态的任何变化（代码、数据库 schema、部署配置、适应度函数）都唤醒**。

> [!warning] 适应度函数的正确使用姿势（防止走火入魔）
> - **不要过度使用**。架构师不该组个小圈子躲进象牙塔，造一套复杂到互相咬合、只会激怒开发者和团队的适应度函数。
> - 正确定位：它是架构师的**可执行检查清单（executable checklist）**，覆盖**重要但不紧急**的原则。
> - 技术债的常见成因："我们知道这不好，以后回来修" —— 而"以后"永远不来。
> - 类比：Atul Gawande《The Checklist Manifesto》中外科医生、飞行员等专业人士使用清单 —— **不是因为他们不懂或健忘，而是因为重复做同一件事时，人很容易欺骗自己「这次没跳过」**。适应度函数就是**跑在构建里的检查清单**，让开发者无法意外（或因工期压力故意）跳过。

> [!tip] 附带好处
> 适应度函数往往是**代码** —— 架构师又可以做点编码了。构建「任何人跑一下项目 build 就能验证的架构可执行规约」，迫使架构师**真正理解系统及其持续演进**，这与「跟上项目代码增长」的核心目标一致。

#### Architecture Versus Design: Keeping Definitions Simple（p13）

> [!note] 为什么本书坚定地站在 architecture 这一侧（三条理由）
> 1. 架构师必须**先理解底层架构原则**才能做出有效决策。例：**同步 vs 异步通信**的权衡，在叠加实现细节之前就已经存在。→ 《Fundamentals of Software Architecture》中的**软件架构第二定律：why 比 how 更重要**。
> 2. 聚焦架构概念可以**避开同一概念的多种实现**。例：异步通信有很多实现方式，本书只讲**为什么选异步**。
> 3. 如果把所有选项的所有实现都写一遍，这会是史上最长的书。

> [!note] 必背：本书使用的极简定义（原书 p14，全书通用）
> | 术语 | 本书定义 |
> |---|---|
> | **Service（服务）** | 通俗地说，是部署为**独立可执行文件**的一组内聚功能。多数讨论适用于广义的分布式架构，**特别是微服务架构**。在第 2 章的术语里，服务是**架构量子的一部分**（还包含静态与动态耦合的进一步定义） |
> | **Coupling（耦合）** | 两个工件（包括服务）**如果一个的变化可能需要另一个也变化才能维持正常功能**，则它们耦合 |
> | **Component（组件）** | 应用的架构构建块，执行某种业务或基础设施功能，通常体现为**包结构（Java）、命名空间（C#）**，或某种目录结构下的源码文件物理分组。例：组件 `Order History` 可能由命名空间 `app.business.order.history` 下的一组类文件实现 |
> | **Synchronous communication（同步通信）** | 调用方**必须等待响应**才能继续 |
> | **Asynchronous communication（异步通信）** | 调用方**不等待响应**即可继续；**可选地**，接收方可通过**单独通道**通知调用方请求已完成 |
> | **Orchestrated coordination（编排式协调）** | 工作流中**包含一个服务，其主要职责就是协调该工作流** |
> | **Choreographed coordination（协同式协调）** | 工作流**没有编排者**；工作流中的服务**共同分担协调职责** |
> | **Atomicity（原子性）** | 工作流的所有部分**在任何时刻都保持一致状态**则为原子；其反面是**最终一致性（eventual consistency）**谱系（第 6 章覆盖） |
> | **Contract（契约）** | 广义定义为**两个软件部分之间的接口**，可能涵盖方法/函数调用、集成架构远程调用、依赖等。**任何两个软件接合的地方，都涉及契约** |

> [!warning] 原书笔误（如实标注）
> 原书 p14 该定义的标题拼写为 **"Atomicty"**（少了字母 i），正确拼写应为 **Atomicity**。此处为原书排版笔误，不影响定义内容。

#### Introducing the Sysops Squad Saga（p15）

> [!note] saga 的双关
> - 字面义（Oxford English Dictionary）：**"A long story of heroic achievement."**（英雄事迹的长篇故事）
> - 引申义：架构师借用了 **saga** 一词描述分布式架构中的事务行为（详见第 12 章 **Saga**）。
> - 本书两种 saga 都讲：**字面上**讲 Sysops Squad 的故事，**比喻上**讲事务 saga。

> [!note] 案例背景（全书的「实验台」）
> **Penultimate Electronics** 是一家大型电子巨头，在全国有大量零售店。顾客购买电脑、电视、音响等电子设备时，可选择购买**支持计划（support plan）**。
> 出问题时，面向客户的技术专家（**Sysops Squad**）上门（到客户住所或办公室）修理设备。
>
> **为什么选一个既有系统（existing system）作为案例？**
> 很多架构书讲的是**全新开发**；但现实世界中大量问题存在于**既有系统**里。因此本书的故事从一个**已有的单体**开始。

**四类主要用户（原书 p15–16）：**

| 角色 | 职责 |
|---|---|
| **Administrator（管理员）** | 维护系统内部用户（专家名单及其技能集、位置、可用性）；管理**所有客户的账单处理**；维护静态参考数据（支持的产品、系统中的 name-value 对） |
| **Customer（客户）** | 注册 Sysops Squad 服务；维护客户档案、支持合同、账单信息；**录入问题工单**；工作完成后**填写调查问卷** |
| **Sysops Squad expert（专家）** | 被派发问题工单，按单修理；与**知识库**交互 —— 搜索解决方案、录入维修备注 |
| **Manager（经理）** | 跟踪工单运营情况；接收关于整体工单系统的**运营报表与分析报表** |

##### Nonticketing Workflow（p16）

> [!note] 非工单工作流（4 步，原书 p16）
> 1. 专家由**管理员**添加与维护，录入其 **locale、availability、skills**。
> 2. 客户注册 Sysops Squad 系统，**基于所购产品拥有多份支持计划**。
> 3. 客户**按账单信息中的信用卡信息每月自动扣费**；客户可通过系统查看账单历史与对账单。
> 4. 经理请求并接收各类**运营与分析报表**：财务报表、专家绩效报表、工单报表。

##### Ticketing Workflow（p17）

> [!note] 工单工作流（8 步，原书 p17 —— 全书后续所有拆分/工作流讨论都基于这条链）
> 1. 买了支持计划的客户通过 Sysops Squad 网站**录入问题工单**。
> 2. 工单进入系统后，系统基于 **skills、当前位置、服务区域、可用性** 决定哪位专家最合适。
> 3. 派单后，工单被上传到专家移动设备上**专用的定制移动 App**；同时通过**短信**通知专家有新工单。
> 4. 系统按客户档案中的偏好，通过 **SMS 短信或 email** 通知客户"专家正在路上"。
> 5. 专家用手机上的定制 App 获取工单信息与位置；也可通过 App 访问**知识库**，了解过去是如何修复该问题的。
> 6. 专家修好后把工单标记为 **"complete"**，并可向知识库补充问题与维修信息。
> 7. 系统收到工单完成通知后，**给客户发一封含调查问卷链接的邮件**，客户填写。
> 8. 系统收到客户填好的问卷，**记录调查信息**。

> [!tip] 记忆锚点
> 这条 8 步链是**第 11 章（编排 vs 协同）与第 12 章（Saga）的共用素材**。复习这两章时，先默写这 8 步。

##### A Bad Scenario（p17）

> [!note] 现状痛点（驱动后续所有架构决策的业务动因）
> - 当前的工单系统是一个**多年前开发的大型单体应用**。
> - 客户投诉：**顾问经常不出现**（工单丢失）、**派来的顾问不懂这块**（派错人）、**系统时常不可用以录入新工单**。
> - 变更困难且危险：每次改动**耗时太长**，且**总会弄坏别的东西**。
> - 可靠性问题：系统频繁"卡死"或崩溃，导致**所有应用功能不可用 5 分钟到 2 小时**，直到定位问题并重启应用。
> - 业务后果：再不解决，Penultimate Electronics 将被迫放弃这条**利润丰厚的支持合同业务线**，并裁掉所有 Sysops Squad 管理员、专家、经理与 IT 开发人员（**包括架构师**）。
>
> **这四条痛点对应后面要权衡的架构特性**：可部署性（变更慢）、可用性/容错（崩溃 5 分钟–2 小时）、可伸缩性（不可用时无法录单）、正确性（丢单、派错人）。

##### Sysops Squad Architectural Components（p18）

> [!info] 建议复习原书图表：第 18 页 - 图 1-3（Components within the existing Sysops Squad application）
> 展示单体内部各组件的静态结构与依赖关系。
> 核心结论：**这些组件就是后续章节做「组件化分解」「数据拆分」「服务粒度」时的原材料** —— 命名空间前缀 `ss.` 表示 Sysops Squad 应用上下文。

> [!note] 必记表：现有 Sysops Squad 组件（原书表 1-1，p18）

| Component | Namespace | Responsibility |
|---|---|---|
| Login | `ss.login` | 内部用户与客户的登录及安全逻辑 |
| Billing payment | `ss.billing.payment` | 客户月度账单与客户信用卡信息 |
| Billing history | `ss.billing.history` | 支付历史与历史账单对账单 |
| Customer notification | `ss.customer.notification` | 就账单、一般信息通知客户 |
| Customer profile | `ss.customer.profile` | 维护客户档案、客户注册 |
| Expert profile | `ss.expert.profile` | 维护专家档案（姓名、位置、技能等） |
| KB maint | `ss.kb.maintenance` | 维护与查看知识库条目 |
| KB search | `ss.kb.search` | 搜索知识库的查询引擎 |
| Reporting | `ss.reporting` | 所有报表（专家、工单、财务） |
| Ticket | `ss.ticket` | 工单创建、维护、完成、**公共代码** |
| Ticket assign | `ss.ticket.assign` | 找到专家并派单 |
| Ticket notify | `ss.ticket.notify` | 通知客户专家正在路上 |
| Ticket route | `ss.ticket.route` | 把工单发送到专家移动设备 App |
| Support contract | `ss.supportcontract` | 客户的支持合同、计划中的产品 |
| Survey | `ss.survey` | 维护问卷、采集并记录问卷结果 |
| Survey notify | `ss.survey.notify` | 向客户发送问卷邮件 |
| Survey templates | `ss.survey.templates` | 按服务类型维护各种问卷 |
| User maintenance | `ss.users` | 维护内部用户与角色 |

> [!warning] 易错点
> `Ticket`（`ss.ticket`）组件的职责里明确包含 **"common code"（公共代码）** —— 这是后续**共享代码 / 复用**讨论（第 8 章）与**组件依赖**讨论（第 5 章）的伏笔：公共代码是耦合的温床。

##### Sysops Squad Data Model（p19）

> [!info] 建议复习原书图表：第 19 页 - 图 1-4（Data model within the existing Sysops Squad application）
> 展示单体使用的 ER 模型（全部表放在**同一个 schema** 里）。
> 核心结论：**单一 schema + 大量视图**是后续「拆库」的最大障碍 —— 尤其是被 `Reporting` 组件大量使用的**视图**，它们把表在数据库层面焊死在一起。

> [!note] 必记表：现有 Sysops Squad 数据库表（原书表 1-2，p19–21）

| Table | Responsibility |
|---|---|
| `Customer` | 需要 Sysops 支持的实体 |
| `Customer_Notification` | 客户的通知偏好 |
| `Survey` | 售后客户满意度问卷 |
| `Question` | 问卷中的问题 |
| `Survey_Question` | 问题被分配到问卷 |
| `Survey_Administered` | 问卷问题被分配给客户 |
| `Survey_Response` | 客户对问卷的回答 |
| `Billing` | 支持合同的账单信息 |
| `Contract` | 实体与 Sysops 之间关于支持的合同 |
| `Payment_Method` | 支持的付款方式 |
| `Payment` | 为账单处理的付款 |
| `SysOps_User` | Sysops 中的各类用户 |
| `Profile` | Sysops 用户的档案信息 |
| `Expert_Profile` | 专家档案 |
| `Expertise` | Sysops 内的各种专长 |
| `Location` | 专家服务的地点 |
| `Article` | 知识库文章 |
| `Tag` | 文章上的标签 |
| `Keyword` | 文章的关键词 |
| `Article_Tag` | 与文章关联的标签 |
| `Article_Keyword` | 关键词与文章的关联表 |
| `Ticket` | 客户提出的支持工单 |
| `Ticket_Type` | 工单的不同类型 |
| `Ticket_History` | 支持工单的历史 |

> [!note] 数据模型特征（对后续拆库很关键）
> - 标准 **第三范式（3NF）** 数据模型。
> - **只有少量存储过程或触发器**（stored procedures / triggers）—— 这对拆库是有利条件。
> - 但存在**相当数量的视图（views）**，主要由 **Reporting** 组件使用 —— 这是**拆库的主要阻力**。
> - 架构团队要拆应用走向分布式架构，**必须与数据库团队协作**才能在数据库层面完成任务。

> [!question] 第 1 章自测
> 1. "hard" 在书名中的双重含义分别是什么？
> 2. 为什么作者认为架构师的问题「没法 Google」？
> 3. ADR 的三个组成部分及其各自写什么？
> 4. 适应度函数的定义是什么？atomic 与 holistic 的区别？
> 5. 判断「该写适应度函数还是单元测试」的提问是什么？
> 6. 运营型数据与分析型数据的区别？各对应什么缩写/存储形态？
> 7. Sysops Squad 的工单工作流有哪 8 步？
> 8. Equifax 案例说明了什么治理教训？

---

## Part I. Pulling Things Apart（p23）

> [!abstract] Part I 主线：先把纠缠的维度拆开
> 引用 Meilir Page-Jones（《What Every Programmer Should Know About Object-Oriented Design》, Dorset House）的洞见：
> **架构中的耦合可以分为静态耦合与动态耦合。**
>
> | 类型 | 含义 | 可度量时机 |
> |---|---|---|
> | **静态耦合（static coupling）** | 架构各部分（类、组件、服务…）**如何被连接起来**：依赖、耦合度、连接点等 | 通常可在**编译期**度量，因为它代表架构内的静态依赖 |
> | **动态耦合（dynamic coupling）** | 架构各部分**如何互相调用**：通信种类、传递什么信息、契约的严格程度等 | 运行时行为 |
>
> **Part I 的路线图（原书 p23–24）：**
> - 第 2 章 —— 定义静态与动态耦合的**范围**，给出必须拆开的完整图景（架构量子）。
> - 第 3 章 —— 开始拆解：定义**模块化**与关注点分离。
> - 第 4 章 —— 提供**评估与解构代码库的工具**（耦合度量）。
> - 第 5 章 —— 提供**辅助拆解过程的模式**。
> - 第 6 章 —— 处理**数据的架构影响**，包括如何调和**服务边界与数据边界**。
> - 第 7 章 —— 把架构耦合与数据关注点**系在一起**，定义 **integrators（聚合力）与 disintegrators（拆散力）** —— 促使服务边界变大或变小的作用力。

> [!tip] 类比
> 「小时候我们发现，想弄懂一个东西是怎么拼起来的，最好的办法是先把它拆开。」这就是 Part I 的名字由来。

---

### 第 2 章 Discerning Coupling in Software Architecture（p25）

> [!abstract] 本章主线
> 本章回答：**如何做现代架构的权衡分析？** 答案是**先把纠缠在一起的维度拆开（untangle）**，再分析它们如何耦合，最后评估变更对相互依赖系统的影响。
> 本章发明/定义的核心概念：**架构量子（architecture quantum）** + **静态耦合 / 动态耦合**。

> [!note] 权衡分析的三步框架（原书 p27，全书方法论骨架）
> 1. **Find what parts are entangled together.**（找出哪些部分纠缠在一起）
> 2. **Analyze how they are coupled to one another.**（分析它们之间如何耦合）
> 3. **Assess trade-offs by determining the impact of change on interdependent systems.**（通过确定变更对相互依赖系统的影响来评估权衡）
>
> 步骤简单，**hard parts 藏在细节里**。

> [!info] 建议复习原书图表：第 26 页 - 图 2-1（A braid entangles hair, making the individual strands hard to identify）
> 一根辫子把头发缠在一起，使单股难以辨认。
> 核心结论：**架构师看着纠缠的问题时之所以做不了权衡分析，是因为无法分离关注点，无法独立地考量它们** —— 所以权衡分析的第一步是**解开维度**。

**全书对 coupling 采用的最简定义（原书 p27）：**

> [!note] Coupling（耦合）
> **Two parts of a software system are coupled if a change in one might cause a change in the other.**
> （如果一个部分的变化**可能**引起另一个部分的变化，则这两部分耦合。）
>
> 注意用 "might" —— 是**可能性**而非确定性，这使得耦合可以被度量为一个**谱系**而非布尔值。

> [!warning] 反直觉结论（Logan 的引用，原书 p26）
> 引用 Paracelsus（帕拉塞尔苏斯）：**"All things are poison, and nothing is without poison; the dosage alone makes it so a thing is not poison."**（万物皆有毒，无物无毒；唯剂量使一物不成毒药。）
>
> **耦合本身不是坏的，架构师只需知道如何恰当地施加它。**
> "decouple as much as possible" 这种泛泛建议**没有给出如何实现的指导**，如果照做 —— **一切都会解耦到什么都无法与什么通信的地步，那样根本造不出软件**。

> [!note] 为什么微服务让复杂度陡增？（原书 p26，必考）
> | 过去的分布式系统 | 现代微服务 |
> |---|---|
> | 事件处理器通常**连接到单个关系型数据库** | 数据库被**移进服务边界内** |
> | 完整性与事务交给数据库 | **事务性成为一等架构关注点** |
>
> 根源：微服务的基本哲学受 **限界上下文**（bounded context）启发 —— 构建建模限界上下文的服务，要求架构师**微妙但重要地改变设计分布式系统的方式**：**把数据库移进服务边界，就把数据关注点变成了架构关注点**。

> [!warning] 为什么已有框架不够用
> 已有的权衡分析框架（如 **ATAM, Architecture Trade-off Analysis Method**）存在了数十年，但**缺乏对架构师日常面对的真实问题的聚焦**。
> 而 "Software architecture is the stuff you can't Google answers for" —— 现代架构师必须构建的核心技能就是**做权衡分析的能力**。

#### Architecture (Quantum | Quanta)（p28）

> [!note] 词源（原书 p28，帮助记忆单复数）
> - 借自物理学 **quantum mechanics**，但作者选这个词的理由和物理学家相同。
> - 源自拉丁语 **quantus**，意为 "how great" / "how many"。
> - 在物理借用之前，**法律界**用它表示"要求或允许的数额"（如损害赔偿）。
> - 也出现在拓扑学数学领域，讨论形状族的性质。
> - **因为拉丁词根，单数是 quantum，复数是 quanta** —— 类似于 **datum / data** 的对称关系。

> [!note] 必背定义（原书 p28）
> **Architecture quantum（架构量子）**
> An architecture quantum is an **independently deployable artifact** with **high functional cohesion**, **high static coupling**, and **synchronous dynamic coupling**.
> A common example of an architecture quantum is a **well-formed microservice within a workflow**.
>
> 它度量软件架构中**同时关于拓扑与行为的若干方面** —— 各部分如何连接、如何通信。

**架构量子的四个组成要素（原书 p28–31）：**

| 要素 | 定义 | 关键点 |
|---|---|---|
| **Independently Deployable**（可独立部署） | 每个量子代表架构内的一个**独立可部署单元** | 单体 = 单个量子；微服务中的服务通常 = 一个量子（**取决于耦合**） |
| **High Functional Cohesion**（高功能内聚） | 结构上指**相关元素的邻近程度**：类、组件、服务等 | 与 DDD **限界上下文** 的目标重叠：实现某个领域工作流的**行为 + 数据** |
| **High Static Coupling**（高静态耦合） | 量子内部的元素**被紧密地连接在一起** —— 其实是**契约（contract）**的一个侧面 | 契约形式不仅是 REST/SOAP，**方法签名、运维依赖（IP 地址、URL 等耦合点）也是契约** |
| **Synchronous Dynamic Coupling**（同步动态耦合） | 量子之间运行时的**同步**耦合行为 | 见 "Dynamic Quantum Coupling"（p38） |

> [!note] 静态耦合 vs 动态耦合的**本质区别**（原书 p28–29，必考）
> | 维度 | 静态耦合 Static coupling | 动态耦合 Dynamic coupling |
> |---|---|---|
> | 描述对象 | 服务**如何被连接在一起**（how services are wired together） | 服务**如何在运行时互相调用**（how services call one another at runtime） |
> | 内容 | 通过契约解析的**静态依赖**：操作系统、框架、库（经由传递依赖管理交付）、以及让量子能运行的任何其他运维需求 | 量子之间**同步或异步**的通信方式 |
> | 度量时机 | 通常可在**编译期**度量 | 运行时；因此其适应度函数**必须是持续的（continuous），通常利用监控器（monitors）** |
> | 分析的是什么 | **运维依赖（operational dependencies）** | **通信依赖（communication dependencies）** |
>
> 例子：微服务中一个服务**必须包含数据库等依赖组件** → 静态耦合（没有必需数据该服务无法运行）。
> 该服务在工作流中**调用其他服务** → 动态耦合（**除了这个运行时工作流之外，两个服务都不需要对方存在才能运行**）。

##### Independently Deployable（p29）

> [!note] 三个「有用的目的」（为什么要把量子定义成可部署资产）
> 1. **通用语言**：量子边界成为架构师、开发者、运维之间的共同语言 —— 架构师理解耦合特征，开发者理解行为范围，运维团队理解可部署特征。
> 2. **服务粒度的作用力之一**：静态耦合是架构师追求**合适的服务粒度**时必须考虑的力之一。粒度权衡中有一部分**围绕可部署性**：这个服务需要什么样的**发布节奏（release cadence）**？可能影响哪些其他服务？涉及哪些工程实践？→ 详见第 7 章。
> 3. **迫使把数据库等公共耦合点包含进来**：大多数架构讨论都方便地忽略数据库与用户界面等问题，但真实系统必须处理。
>    - **判定规则：任何使用共享数据库的系统，除非数据库部署与应用部署严格同步（in lockstep），否则就不满足架构量子的独立部署标准。**
>    - 许多本可以有多个量子的分布式系统，**因为共享了一个有自己部署节奏的数据库，就在「可独立部署」这一条上失败了**。

> [!warning] 易错点
> **仅仅考虑部署边界不足以提供有用的度量**。架构师还必须考虑第二条标准 —— **高功能内聚** —— 才能把架构量子限制在一个有用的范围内。
> 换句话说：**一个巨大的单体从「可独立部署」角度看完全符合架构量子的定义**（它就是部署为一个单元），但几乎肯定**不是高功能内聚的**。

##### High Functional Cohesion（p30）

> [!note] 核心考点
> - **High functional cohesion** 在结构上指**相关元素的邻近程度（proximity of related elements）**：类、组件、服务等。
> - 计算机科学史上定义了**多种内聚类型**（此处范围限定在通用"模块"，按平台可表现为类或组件）。
> - **从领域视角**：高功能内聚的技术定义与 DDD 中 **限界上下文** 的目标**重叠** —— 实现某个**特定领域工作流**的**行为与数据**。
> - **单体越大，越不可能具备单一的功能内聚性。**
> - 理想情况下，微服务架构中**每个服务建模单一领域或工作流**，因而表现出高功能内聚。
> - **此处的"内聚"不是关于服务之间如何交互来完成工作，而是关于一个服务相对另一个服务有多独立/多耦合。**

##### High Static Coupling（p30）

> [!note] 核心考点：契约即耦合
> 架构师容易把 REST 或 SOAP 认作**契约格式**，但**方法签名**和**运维依赖**（通过 IP 地址或 URL 等耦合点）**同样代表契约**。
> 因此：**契约是架构的 hard part** —— 涉及所有类型契约的耦合问题（包括如何选择恰当的契约）在第 13 章覆盖。

**用架构量子度量各种架构风格的静态耦合（原书 p31–37，图 2-2 ~ 图 2-10，高频考点）：**

| 架构风格 | 量子数 | 决定性耦合点 | 图 |
|---|---|---|---|
| **单体架构（任何单体风格）** | **恒为 1** | 部署为单元 + 单一数据库 | 图 2-2（p31） |
| **Service-based architecture（基于服务的架构）** | **1** | 虽然服务是分开部署的粗粒度服务，但**仍用单一关系型数据库** | 图 2-3（p32） |
| **Mediator 风格事件驱动架构（mediated EDA）** | **1** | 两个耦合点：① 数据库；② **Request Orchestrator 本身** | 图 2-4（p33） |
| **Broker 风格事件驱动架构（无中心中介）** | **1**（若共用单一关系型数据库） | 单一关系型数据库作为公共耦合点；即使某些服务不访问数据库，**只要它们依赖访问数据库的服务，就成为该量子静态耦合的一部分** | 图 2-5（p34） |
| **EDA，两组服务各有独立数据存储、无静态依赖** | **2** | 无公共耦合点 —— 每个量子都能在生产级生态中运行（也许不能参与系统的所有工作流，但能成功运行与操作） | 图 2-6（p34） |
| **微服务（每个服务一个限界上下文）** | **每个服务一个量子** | 高度解耦，包括数据依赖 | 图 2-7（p35） |
| **微服务 + 紧耦合用户界面** | **1** | **用户界面在前后端之间制造耦合点** —— 后端部分不可用时大多数 UI 无法工作 | 图 2-8（p36） |
| **微前端（micro-frontend）架构** | **服务 + 其 UI 组件 = 一个量子** | UI 元素**由服务自身发出**；UI 表面充当"画布"，组件之间通常用**事件**进行松耦合通信 | 图 2-9（p36） |
| **两个系统共享数据库** | **1** | 共享数据库形成耦合点 | 图 2-10（p37） |

> [!info] 建议复习原书图表：第 31 页 - 图 2-2（Monolithic architectures always have a quantum of one）
> 核心结论：**任何以单一单元部署并使用单一数据库的架构，量子数永远是 1**。架构量子的静态耦合度量**包含数据库**，因此依赖单一数据库的系统不可能有超过一个量子。

> [!info] 建议复习原书图表：第 33 页 - 图 2-4（A mediated EDA has a single architecture quantum）
> 核心结论：**任何架构整体运行所必需的 holistic 耦合点（如 Request Orchestrator），都会在它周围形成一个架构量子** —— 即使架构本身是分布式的。

> [!info] 建议复习原书图表：第 34 页 - 图 2-6（An event-driven architecture with multiple quanta）
> 核心结论：**当不存在公共耦合点时，分布式架构才可能产生多个量子**。判定问题是："**这个架构依赖是否是启动（bootstrap）该服务所必需的？**"

> [!info] 建议复习原书图表：第 36 页 - 图 2-8 与图 2-9（紧耦合 UI vs 微前端）
> 核心结论对比：**紧耦合 UI 会把微服务架构的量子数打回 1**；而**微前端**让「服务 + 其 UI 组件」各自成为量子，从而**每个量子可以有不同的架构特性**（性能、规模、弹性、可靠性…）。

> [!note] Service-Based Architecture 的精确定义（原书 p32，容易与"泛指的基于服务的架构"混淆）
> **不是**泛指"基于服务的架构"，而是一种**特定的混合架构风格**：
> - 分布式**宏观分层结构**（distributed macro-layered structure）
> - 由 **① 单独部署的用户界面 + ② 单独部署的远程粗粒度服务 + ③ 单体数据库** 构成
> - 它解决了微服务的一个复杂性：**数据库层面的分离**
> - 服务遵循与微服务相同的原则（基于 DDD 限界上下文），但**依赖单一关系型数据库**，因为架构师**没看到分离的价值**（或**看到了太多负面权衡**）
> - **常见于单体架构重构的目标形态** —— 允许在不破坏既有数据库 schema 与集成点的前提下做分解（分解模式见第 5 章）

> [!note] 静态耦合度量的完整清单（原书 p34）
> 架构量子的静态耦合度量评估的是**架构组件与运维组件之间的耦合依赖**。以下都构成静态耦合点：
> - 操作系统（operating system）
> - 数据存储（data store）
> - 消息代理（message broker）
> - 容器编排（container orchestration）
> - **以及所有其他运维依赖**
>
> 并且这些耦合点使用的是**最严格的契约（strictest possible contracts）** —— 运维依赖（契约在量子中的角色见第 13 章）。

> [!tip] 实践用途（原书 p37）
> 即使在涉及集成架构的复杂系统中，静态耦合也能提供有价值的洞察。
> 一个越来越常见的架构师技巧：**为遗留架构绘制静态量子图（static quantum diagram）**，搞清楚东西是怎么"接"在一起的 —— 这有助于判断**变更会影响哪些系统**，并提供**理解（以及潜在解耦）架构**的途径。
> **静态耦合只占分布式架构中作用力的一半；另一半是动态耦合。**

#### Dynamic Quantum Coupling（p38）

> [!note] 核心考点：定义中的最后一部分
> 架构量子定义的最后一部分关注**运行时的同步耦合** —— 即架构量子在分布式架构中**互相交互形成工作流**时的行为。
>
> 服务之间**如何调用**的性质造成了困难的权衡决策，因为它代表一个**多维决策空间**，受**三个互相咬合的力**影响：

| 力 | 含义 | 取值 |
|---|---|---|
| **Communication（通信）** | 使用的**连接同步性类型** | synchronous / asynchronous |
| **Consistency（一致性）** | 工作流通信**是否需要原子性**，还是可以利用最终一致性 | atomic / eventual |
| **Coordination（协调）** | 工作流**使用编排器**，还是服务之间通过协同（choreography）通信 | orchestrated / choreographed |

##### Communication（p38）

> [!note] 同步 vs 异步（原书 p38–39，图 2-11 / 图 2-12）
> | 类型 | 机制 | 行为 |
> |---|---|---|
> | **Synchronous（同步）** | 调用方用支持同步调用的协议之一（如 **gRPC**）发起调用 | **阻塞（block）** —— 不再做进一步处理 —— 直到接收方返回值（或表示状态变化/错误条件的状态） |
> | **Asynchronous（异步）** | 调用方**向接收方投递一条消息**（通常经由**消息队列**机制） | 一旦调用方**收到"消息将被处理"的确认**，就返回继续工作。**如果需要响应值，接收方可用 reply queue（回复队列）异步通知调用方结果** |
>
> **图示约定（重要）**：架构师通常用消息队列（图中灰色圆柱管）实现异步通信，但队列很常见且**会在图上制造噪音**，所以很多架构师**把队列省略**（图 2-12 下半部分）。**两种画法都表示异步消息**；第二种是视觉简写、实现细节更少。当然，异步通信**也可以不用消息队列**，用各种库或框架实现。

> [!info] 建议复习原书图表：第 39 页 - 图 2-12（Asynchronous communication allows parallel processing）
> 核心结论：**异步通信允许并行处理** —— 调用方把消息投递到队列后继续处理，直到被接收方通知所请求信息已可用（通过返回调用）。

> [!warning] 通信决策的影响面（原书 p40）
> 架构师在选择服务如何通信时必须考虑重大权衡。**围绕通信的决策会影响：**
> - synchronization（同步性）
> - error handling（错误处理）
> - transactionality（事务性）
> - scalability（可伸缩性）
> - performance（性能）
>
> 本书其余部分会深入探讨其中许多问题。

##### Consistency（p40）

> [!note] 核心考点
> **Consistency** 指通信调用必须遵守的**事务完整性严格程度**。
> - 谱系一端：**原子事务（atomic transactions）** —— 全有或全无（all-or-nothing），要求**请求处理期间保持一致性**。
> - 谱系另一端：**不同程度的最终一致性（eventual consistency）**。
>
> **事务性 —— 让多个服务参与一个全有或全无的事务 —— 是分布式架构中最难建模的问题之一**，因此**通用建议是尽量避免跨服务事务**。
> 一致性与"数据和架构的交集"在第 6、9、10、12 章讨论。

##### Coordination（p40）

> [!note] 核心考点
> **Coordination** 指通信所建模的工作流**需要多少协调**。
> - 微服务两种常见通用模式：**orchestration（编排）** 与 **choreography（协同）** —— 第 11 章详述。
> - **简单工作流**（单个服务回复一个请求）**不需要从这个维度做特殊考虑**。
> - **工作流的复杂度越高，对协调的需求就越大。**

> [!warning] 关键结论：三个力**不能孤立地**做选择 —— 它们互相有引力效应（gravitation effect）
> 原书原话：
> - **transactionality 在「同步 + 有中介（mediation）」的架构中更容易**；
> - **更高水平的规模（scale）在「最终一致 + 异步 + 协同（choreographed）」的系统中才可能**。
>
> 因此这三个力构成一个**三维空间**（图 2-13，p40）：每个力是一个维度，架构师可以**在空间中画出代表这些力强度的位置点**。

> [!info] 建议复习原书图表：第 40 页 - 图 2-13（The dimensions of dynamic quantum coupling）
> 三维坐标系（Communication × Consistency × Coordination）。
> 核心结论：**当架构师能对给定情境中的作用力建立清晰理解时，就产生了权衡分析的判据** —— 动态耦合的 8 个组合（2×2×2）对应 8 种模式（见表 2-1）。

> [!note] **必背表：表 2-1 分布式架构的维度交叉矩阵（原书 p40–41，全书最重要的一张表之一）**

| Pattern name | Communication | Consistency | Coordination | Coupling |
|---|---|---|---|---|
| **Epic Saga (sao)** | synchronous | atomic | orchestrated | **very high（极高）** |
| **Phone Tag Saga (sac)** | synchronous | atomic | choreographed | **high（高）** |
| **Fairy Tale Saga (seo)** | synchronous | eventual | orchestrated | **high（高）** |
| **Time Travel Saga (sec)** | synchronous | eventual | choreographed | **medium（中）** |
| **Fantasy Fiction Saga (aao)** | asynchronous | atomic | orchestrated | **high（高）** |
| **Horror Story (aac)** | asynchronous | atomic | choreographed | **medium（中）** |
| **Parallel Saga (aeo)** | asynchronous | eventual | orchestrated | **low（低）** |
| **Anthology Saga (aec)** | asynchronous | eventual | choreographed | **very low（极低）** |

> [!note] 缩写规则（记忆法）
> 括号里的缩写来自三个维度首字母：**s/a = synchronous/asynchronous，a/e = atomic/eventual，o/c = orchestrated/choreographed**。
> 例：`sao` = **s**ynchronous + **a**tomic + **o**rchestrated = Epic Saga。
>
> **耦合度递减规律**：同步 → 异步 降低耦合；原子 → 最终一致 降低耦合；编排 → 协同 降低耦合。
> 最低耦合是 `aec`（Anthology Saga），最高是 `sao`（Epic Saga）。

> [!tip] 全书阅读路线（原书 p41）
> 要充分理解这张矩阵，必须先**逐个研究每个维度**。因此后续章节帮你建立**通信、一致性、协调各自单独权衡**的上下文，然后在**第 12 章把它们重新纠缠回去**。
> - **Part I 剩余章节**：聚焦**静态耦合** —— 数据所有权、事务性、服务粒度。
> - **Part II（Putting Things Back Together）**：聚焦**动态耦合** —— 微服务中的通信模式。

> [!warning] 注意命名不一致（原书笔误/不一致，如实标注）
> 表 2-1 中前六种名称都带 "Saga" 后缀（`Epic Saga(sao)`…`Fantasy Fiction Saga(aao)`），但后两种 **`Horror Story(aac)`** 与 **`Anthology Saga(aec)`** 的命名不一致 —— `Horror Story` **未带** Saga 后缀，而 `Anthology Saga` 带了。
> 第 12 章目录中的写法为 "Horror Story(aac) Pattern" 与 "Anthology Saga(aec) Pattern"，与原表一致，可见是原书有意为之/笔误，**复习时以缩写 aac / aec 为准**。

#### Sysops Squad Saga: Understanding Quanta（p42）

> [!note] 对话中的核心知识点（原书 p42–44）
> 1. **架构量子 ≈ 用架构术语定义的 DDD 限界上下文**，但**不等同**：
>    - 限界上下文在 DDD 中有**特定定义**，再往上叠架构含义只会让人们不得不不断区分。
>    - 二者**相似但不同**：功能内聚 + 独立部署这两条确实与基于限界上下文的服务吻合；**但架构量子定义更进一步 —— 它识别耦合的类型（静态/动态）**。
> 2. **静态量子耦合的心智模型**：*"consider one of the services we're building... What is all the wiring required to bootstrap that service?"*（启动这个服务所需的全部接线是什么？）
>    - 例子：一个服务是 Java 写的、用 Postgres、跑在 Docker 里 —— **这远远不够**。
>    - 还要算上：**SpringBoot + 大约 15 到 20 个不同的框架与库**（可从 Maven POM 文件里查到全部依赖）。
>    - **还要算上消息代理（event broker）**：如果服务要正常工作**必须用到消息代理**，那代理**必须存在** → 这是静态耦合。
>    - **区分**：消息代理的**存在** = 静态耦合；服务**通过代理调用**另一个服务 = 动态耦合。
> 3. **静态量子耦合图的实践价值（"defensively" 画出来的）**：做**可靠性分析** —— 如果我改了这个东西，什么可能坏？"东西"可以是架构或运维中的任何东西。目的是**风险缓解（risk mitigation）**：改一个服务，他们想知道**必须测试什么**。也展示**团队之间可能如何互相影响**。
> 4. **没有现成工具可下载**：没人会把恰好匹配你独特架构组合的工具开源出来。平台团队在做**定制化工具**：
>    - 用 **container manifests、POM 文件、NPM 依赖**及其他依赖工具 → 构建并维护**构建依赖清单**；
>    - 用**所有服务的可观测性（observability）**产生的一致日志文件（什么系统调用什么、何时、多频繁）→ 构建 **call graph（调用图）**。
> 5. **Scalability vs Elasticity（必背区分）**：
>    - **Scalability（可伸缩性）** = 支持**大量并发用户**的能力；
>    - **Elasticity（弹性）** = 在**短时间窗口内支持突发用户请求**的能力。
> 6. **动态耦合的实际影响（Ticketing × Assignment 例子）**：
>    - 假设 Ticketing 与 Assignment 两个服务被精心设计成**高度静态解耦**，因而可以**独立地弹性伸缩**（这是静态耦合的另一个副作用 —— **它标识了运维架构特性的作用域**）。
>    - 假设 **Ticketing 正以 Assignment 的 10 倍弹性规模运行**，且两者之间需要一次调用：
>      - **同步调用** → 整个工作流会**拖慢**，因为调用方要等待较慢的服务处理并返回；
>      - **异步调用**（用消息队列作缓冲）→ 两个服务可以**在运维上独立执行**：调用方往队列里追加消息后继续工作，工作流完成时收到通知。
> 7. **架构量子定义了架构特性的作用域**；而**根据调用类型的不同，你可能会把两个服务临时耦合在一起** —— 架构量子**可以在一次调用期间暂时互相纠缠**，如果这次调用的性质把性能、响应性、规模等绑在了一起。

> [!question] 第 2 章自测
> 1. 架构量子的完整定义包含哪四个要素？
> 2. 静态耦合与动态耦合各分析什么依赖？分别在什么时机可度量？
> 3. 为什么"一个巨大的单体"符合可独立部署但不构成有用的架构量子？
> 4. 哪些架构风格的量子数恒为 1？哪些可能大于 1？决定因素是什么？
> 5. Service-based architecture 的确切定义是什么？为什么它常用于单体重构？
> 6. 动态耦合的三个维度是什么？表 2-1 的 8 种组合及其耦合等级？
> 7. `sao` / `aec` 各代表什么模式？耦合最高与最低的分别是哪个？
> 8. scalability 与 elasticity 的区别？

---

### 第 3 章 Architectural Modularity（p45）

> [!abstract] 本章主线
> 第 2 章给了「怎么分析」的方法；第 3 章回答「**为什么要拆**」—— 即**架构模块化的业务理由（business case）**。
> 核心逻辑：**业务驱动力（speed-to-market、竞争优势）← 由技术驱动力（五个架构特性）支撑**。
>
> 章节定位：**architectural modularity 描述的是 why（为什么拆），architectural decomposition 描述的是 how（怎么拆）**（第 4 章）。

> [!note] 为什么必须模块化（原书 p47）
> 双重变化压力：
> | 变化源 | 具体内容 |
> |---|---|
> | **业务侧** | 市场演化持续加速；并购（mergers and acquisitions）、市场竞争加剧、消费者需求增长、创新（如通过 ML 与 AI 实现自动化） |
> | **技术侧** | 容器化、向云基础设施迁移、DevOps 的采用、持续交付流水线的新进展 |
>
> **关键张力**：软件架构是系统的**基础结构**，通常被认为应当**保持稳定、不频繁变化**（像大楼的结构）；但**与建筑结构不同，软件架构必须不断变化和适应**，以满足当今业务与技术环境的新需求。

> [!info] 建议复习原书图表：第 47 页 - 图 3-1（A full glass representing a large monolithic application close to capacity）
> 玻璃杯 = 服务器（或虚拟机），水 = 应用。单体应用增长 → 消耗越来越多资源 → 杯子装满。
> 核心结论：**再加一个杯子（另一台服务器/虚拟机）毫无作用，因为新杯子里装的水和第一个一样多** —— 单体无法靠加机器扩容。

> [!info] 建议复习原书图表：第 48 页 - 图 3-2（Two half-full glasses representing an application broken apart）
> 把水（应用）分成两个独立部分，倒一半到新杯子 → **获得 50% 的额外容量**。
> 核心结论：**这是向业务干系人与 C-level 高管解释「架构模块化」的最佳类比** —— 毕竟他们会为架构重构买单。

> [!note] 水杯类比的完整表述（p47–48，可直接用于汇报）
> - 一个装满水的杯子 = 接近容量上限的大型单体应用；
> - 加第二个杯子没用（副本装同样的水）；
> - **把应用拆成两个独立部分** → 每个杯子半满 → **多出 50% 容量**，且为后续增长留出空间。
> - 模块化的这一面（拆成更小独立部分）**提供了进一步可伸缩与增长的容量，同时促进持续而快速的变更**，这些能力反过来帮助实现公司的战略目标。

> [!note] 敏捷性的业务论据（原书 p48–49）
> 引用 Forbes（2020 年 1 月，David Benjamin 与 David Komlos）：
> *"There is one thing that will separate the pack into winners and losers: the on-demand capability to make bold and decisive course-corrections that are executed effectively and with urgency."*
>
> **推论**：业务必须敏捷才能生存；但**业务干系人能快速决策、快速转向，公司的技术团队却可能无法足够快地实施这些新指令**。
> 让技术**跟得上业务的速度**（或反过来，**不让技术拖慢业务**）需要一定水平的**架构敏捷性（architectural agility）**。
>
> 并购场景下的三个架构关注点：**scalability、agility、extensibility** —— 大型单体（单一部署）系统**通常无法提供支撑大多数并购所需的可伸缩性、敏捷性与可扩展性**；额外机器资源（threads、memory、CPU）的容量**很快就被填满**。

#### Modularity Drivers（p49）

> [!warning] 前置判据（必考）
> **Architects shouldn't break a system into smaller parts unless clear business drivers exist.**
> （除非存在清晰的业务驱动力，架构师不应把系统拆成更小的部分。）
>
> 拆分成更小部分的**主要业务驱动力**：
> 1. **Speed-to-market / time-to-market（上市速度）**
> 2. **在市场中取得一定水平的竞争优势（competitive advantage）**

**驱动力之间的关系（原书 p49）：**

| 业务驱动力 | 如何达成 | 依赖的架构特性 |
|---|---|---|
| **Speed-to-market** | 通过**架构敏捷性**（快速响应变化的能力）达成 | **可维护性** **maintainability**、**可测试性** **testability**、**可部署性** **deployability**（agility 是由这些复合而成的复合架构特性） |
| **Competitive advantage** | speed-to-market **结合** scalability 与整体应用可用性/容错 | **scalability**、**availability**、**fault tolerance** |

> [!note] Fault tolerance 的定义（本章语境）
> **容错 = 系统某些部分失败时，其他部分仍能保持响应与可用的能力。**
> 例：零售应用中支付处理部分发生致命错误（如 out-of-memory），用户**仍应能搜索商品并下单**，即使支付处理不可用。
> 必要性：**确保应用的一部分失败时，其他部分仍能正常工作，把对最终用户的整体影响降到最低**。

> [!info] 建议复习原书图表：第 49 页 - 图 3-3（The drivers for modularity and the relationships among them）
> 技术驱动力与由此产生的业务驱动力之间的关系图（业务驱动力在方框内）。
> 核心结论：**支撑敏捷性、上市速度、最终支撑竞争优势的五个关键架构特性是 —— availability(fault tolerance)、scalability、deployability、testability、maintainability。**

> [!warning] 重要限定：模块化 ≠ 必须分布式
> **架构模块化并不总是必须转化为分布式架构。**
> maintainability、testability、deployability **也可以通过单体架构实现**，例如：
> - **模块化单体（modular monolith）** —— 组件被分组为**结构良好的领域**，形成所谓的 **domain partitioned architecture**（见《Fundamentals of Software Architecture》第 8 章，p103）
> - **微内核架构（microkernel architecture）** —— 功能被划分到独立的**插件组件**中，使得**测试与部署范围小得多**
>
> 这两种风格都**基于组件的构造方式**提供了一定程度的架构模块化。参考见**附录 B**。

##### Maintainability（p50）

> [!note] 定义
> **可维护性 = 添加、更改或移除功能的难易程度**，以及**应用内部变更**（维护补丁、框架升级、第三方升级等）的难易程度。
> 与大多数复合架构特性一样，**可维护性很难客观定义**。

> [!note] 核心考点：von Zitzewitz 可维护性度量（原书 p50）
> **Alexander von Zitzewitz**（软件架构师，hello2morrow 创始人）提出了一个客观定义应用可维护性水平的新度量。其初始形式为：

$$ML = 100 \times \sum_{i=1}^{k} c_i$$

> 其中：
> - $ML$ = 整个系统的**可维护性水平**（百分比，0% ~ 100%）
> - $k$ = 系统中**逻辑组件的总数**
> - $c_i$ = 任一给定组件的**耦合水平**，**特别关注传入耦合水平（incoming coupling levels）**
>
> **核心结论：组件之间的传入耦合水平越高，代码库的整体可维护性水平就越低。**
>
> 注：von Zitzewitz 的完整度量相当复杂、涉及很多因素，此处是其**初始形式**。

> [!note] 判断应用相对可维护性的典型度量（原书 p50–51，基于"组件"这一架构构建块）
> | 度量 | 含义 |
> |---|---|
> | **Component coupling（组件耦合）** | 组件之间**相互知晓的程度与方式** |
> | **Component cohesion（组件内聚）** | 一个组件内部各操作**相互关联的程度与方式** |
> | **Cyclomatic complexity（圈复杂度）** | 组件内的**间接层次与嵌套的整体水平** |
> | **Component size（组件规模）** | 组件内**聚合的语句（statements）数量** |
> | **Technical versus domain partitioning（技术分区 vs 领域分区）** | 组件是按**技术用途**对齐，还是按**领域用途**对齐（见附录 A） |
>
> 组件定义回顾：应用的架构构建块，执行某种业务或基础设施功能，通常体现为包结构（Java）、命名空间（C#）或目录结构下文件（类）的物理分组。例：`Order History` 组件可由命名空间 `app.business.order.history` 下的一组类文件实现。

> [!warning] 为什么大型单体可维护性低（三个原因）
> 1. **按层做技术分区**（technical partitioning of functionality into layers）
> 2. **组件之间紧耦合**
> 3. **从领域视角看组件内聚弱**
>
> 后果示例（原书 p51–52，图 3-4）：在传统单体分层架构中，给客户**愿望清单（wish list）**里的条目**增加一个过期日期（expiration date）**这个小需求 —— **变更范围处于应用级别（application level）**，因为变更会传播到应用内的**所有层**。

> [!info] 建议复习原书图表：第 51 页 - 图 3-4（With monolithic layered architectures, change is at an application level）
> 核心结论：**变更范围 = 应用级别**。因为 Wishlist 领域**散布在整个架构中**，维护某个领域或子领域变得更困难。

> [!note] 变更需要的团队协调（原书 p52，经典的三团队例子）
> 在单体分层架构中，实现"给愿望清单条目加过期日期"这个简单变更，**可能需要至少三个团队的协调**：
> | 团队 | 要做的事 |
> |---|---|
> | 用户界面团队 | 在界面上加新的 expiry 字段 |
> | 后端团队 | 添加与 expiry date 相关的业务规则，并**更改契约**以加入新字段 |
> | 数据库团队 | 更改表 schema，在 `Wishlist` 表中加入新的 expiry 列 |
>
> **模块化架构则把领域与子领域划分成更小的、单独部署的软件单元**，从而更容易修改某个领域或子领域。

> [!info] 建议复习原书图表：第 52–53 页 - 图 3-5 与图 3-6（变更范围的三级递进）
> - 图 3-5（service-based architecture）：**变更范围 = 领域级别（domain level）**，位于某个特定领域服务内 → 更容易隔离需要变更的部署单元。
> - 图 3-6（microservices architecture）：**变更范围 = 功能级别（function level）**，把变更隔离到负责愿望清单功能的**特定服务**。
>
> 核心结论（三级递进表，必记）：
>
> | 架构风格 | 变更范围 | 说明 |
> |---|---|---|
> | 单体分层架构 | **application level** | 变更传播到所有层 |
> | 基于服务的架构 | **domain level** | 变更落在某个领域服务内 |
> | 微服务架构 | **function level** | 变更隔离到负责该功能的特定服务 |
>
> **随着架构模块化水平提高，可维护性也随之提高** —— 更容易添加、更改或移除功能。

##### Testability（p54）

> [!note] 定义
> **可测试性 = 测试的难易程度**（通常通过自动化测试实现）**以及测试的完备性（completeness）**。
> 它是**架构敏捷性的必要成分**。

> [!warning] 单体为什么可测试性低（原书 p54）
> - 大型单体风格（如分层架构）**可测试性相对较低**（因而敏捷性也低），因为**难以对大型部署单元内的所有特性做完整、全面的回归测试**。
> - 即便有完整回归测试套件：为一个**简单的代码改动**就要执行**成百上千个单元测试** —— 不仅**耗时长**，而且开发者还要**去研究为什么几十个测试失败了，而这些失败的测试其实与他的改动毫无关系**。

> [!note] 模块化如何改善可测试性
> 架构模块化（把应用拆成更小的部署单元）**显著缩小了对某个服务所做变更的整体测试范围**，从而**同时改善测试的完备性与难易程度**。
> 不仅**测试套件更小、更有针对性**，而且**维护单元测试本身也变得更容易**。

> [!warning] 反直觉/易错点：模块化有时也会毁掉可测试性（原书 p54，图 3-7）
> 场景：应用被拆成三个**自包含**的部署单元（服务）。
> - 起初：改动 Service A → 测试范围**只限于该服务**，因为 Service B 和 C **没有与 A 耦合**。
> - 但是：**随着这些服务之间的通信增加**，可测试性**迅速下降** —— 因为对 Service A 的改动的测试范围**现在包含了 Service B 和 C**，于是**既影响测试的难易程度，也影响测试的完备性**。
>
> **结论：解耦（无通信）才带来测试收益；通信一多，收益消失。**

> [!info] 建议复习原书图表：第 54 页 - 图 3-7（Testing scope is increased as services communicate with one another）
> 核心结论：**测试范围随服务间通信的增加而扩大** —— 这是分布式架构中可测试性回退的机制。

##### Deployability（p55）

> [!note] 定义（三个要素，缺一不可）
> **可部署性 = ① 部署的难易程度 + ② 部署的频率 + ③ 部署的整体风险。**
> 要支撑敏捷性、快速响应变化，应用必须**同时支持这三个要素**。

> [!warning] 低频部署的双重代价
> **每两周（或更久）部署一次**不仅**因把多个变更打包在一起而增加整体部署风险**，而且**在大多数情况下不必要地延迟了已经可以推给客户的新特性或 bug 修复**。
> 当然，**部署频率必须与客户（或最终用户）快速消化变更的能力相平衡**。

> [!note] 单体 vs 模块化（原书 p55）
> | 维度 | 单体架构 | 有一定模块化的架构（独立部署单元） |
> |---|---|---|
> | 部署仪式（ceremony） | 多（**code freezes、mock deployments** 等） | 更少 |
> | 部署风险 | 高（**新特性或修复部署后可能弄坏别的东西**） | 更低 |
> | 部署间隔 | 长（**数周到数月**） | 更频繁 |

> [!warning] 与 testability 同样的陷阱（原书 p56）
> **随着服务变得更小、并且为了完成一个业务事务而更多地互相通信，可部署性同样受到负面冲击。**
> - **部署风险上升**；
> - **因为害怕弄坏其他服务，连一个简单的变更都难以部署**。
>
> 引用软件架构师 **Matt Stine**（他关于编排微服务的文章）：
> *"If your microservices must be deployed as a complete set in a specific order, please put them back in a monolith and save yourself some pain."*
> （如果你的微服务必须按特定顺序作为一整套来部署，那请把它们放回单体里，省点罪受。）
>
> **这种场景导致了通常所说的 "big ball of distributed mud"（分布式泥球）—— 架构模块化的好处几乎没有（如果有也极少）被实现。**

##### Scalability（p56）

> [!note] 必背定义（原书 p56）
> | 特性 | 定义 |
> |---|---|
> | **Scalability（可伸缩性）** | 系统**随着用户负载随时间逐渐增长**而**保持响应**的能力 |
> | **Elasticity（弹性）** | 系统在**显著高瞬时且 erratic（不稳定/突发）的用户负载尖峰**期间**保持响应**的能力 |
>
> 二者都把**响应性**作为**并发请求数（或系统中用户数）的函数**，但从架构与实现角度**处理方式不同**：
> - **Scalability 通常发生在较长的时间周期内**，是**公司正常增长**的函数；
> - **Elasticity 是对用户负载尖峰的即时响应**。

> [!info] 建议复习原书图表：第 56 页 - 图 3-8（Scalability is different from elasticity）
> 核心结论：**scalability 是"长周期随增长"、elasticity 是"对突发尖峰的即时响应"** —— 二者曲线形状不同（渐进增长 vs 瞬时尖峰）。

> [!note] 演唱会售票系统的例子（原书 p56，讲解 elasticity 的经典例子）
> - 大型演唱会活动之间：并发用户负载**相当轻**。
> - **热门演唱会开售的那一刻**：并发用户负载**显著尖峰** —— 系统可能在**几秒钟内从 20 个并发用户变成 3,000 个并发用户**。
> - 为保持响应性，系统必须**有能力处理用户负载的高峰**，并且**有能力瞬时启动额外的服务来处理流量尖峰**。
>
> **关键指标：MTTS（mean time to startup，平均启动时间）**
> - **弹性依赖于服务拥有非常小的 MTTS**；
> - 架构上通过**非常小、细粒度的服务**来实现；
> - 有了恰当的架构方案后，MTTS（因而弹性）还可以进一步通过**设计期技术**（如小型轻量级平台与运行时环境）来管理。

> [!warning] 关键区分（必考）：粒度 vs 模块化
> **虽然 scalability 与 elasticity 都随更细粒度的服务而改善，但：**
> - **elasticity 更像是粒度（granularity，部署单元的大小）的函数**；
> - **scalability 更像是模块化（modularity，把应用拆成独立部署单元）的函数**。

> [!info] 建议复习原书图表：第 57 页 - 图 3-9（Scalability and elasticity improve with modularity）
> 三种架构风格的星级评分（1 星 = 该能力不被架构风格很好支持；5 星 = 该能力是架构风格的主要特性且被很好支持）：
>
> | 架构风格 | Scalability | Elasticity | 原因（原书 p57） |
> |---|---|---|---|
> | 单体分层架构 | 低 | 低 | **难以且昂贵**地伸缩，因为**所有应用功能必须按同一程度伸缩**（application-level scalability + 差的 MTTS）。在云基础设施中尤其昂贵 |
> | 基于服务的架构 | **中等（提升，但不如 elasticity 提升得多）** | 提升较少 | 领域服务是**粗粒度**的，通常在**一个部署单元中包含整个领域**（如订单处理、仓储管理），并且**MTTS 太长**以至于无法对弹性的即时需求做出足够快的响应（domain-level scalability + 尚可的 MTTS） |
> | 微服务架构 | **最大化** | **最大化** | 每个独立部署的服务都是**小型、单一用途、细粒度**的（function-level scalability + 优秀的 MTTS） |
>
> 核心结论：**可伸缩性层级与模块化程度对应：application-level → domain-level → function-level。**

> [!warning] 与前面一致的警告（原书 p57）
> **与 testability、deployability 一样：为了完成单个业务事务而互相通信的服务越多，对 scalability 与 elasticity 的负面影响就越大。**
> 因此：**当需要高水平的 scalability 与 elasticity 时，把服务之间的同步通信保持在最低限度非常重要。**

##### Availability/Fault Tolerance（p58）

> [!note] 本章语境下的定义
> **容错 = 系统的某些部分在其他部分失败时仍能保持响应与可用的能力。**
> （fault tolerance 有各种定义，这里是架构模块化语境下的定义。）

> [!warning] 单体的容错困境（原书 p58）
> **所有单体系统的容错水平都很低。**
> 虽然在单体系统里可以通过**对整个应用做多实例负载均衡**来**略微缓解**容错问题，但这种技术**既昂贵又低效**：
> **如果故障源于一个编程 bug，那么该 bug 会同时存在于两个实例中，因此可能把两个实例都搞挂。**

> [!note] 模块化如何实现容错（原书 p58–59）
> **架构模块化对实现领域级与功能级容错至关重要。**
> 通过把系统拆成**多个部署单元**，**灾难性故障被隔离到该部署单元内**，从而让系统其余部分正常运行。

> [!warning] 关键前提（caveat，必考）
> **但是有一个前提：如果其他服务同步依赖于一个正在失败的服务，容错就没有实现。**
> 这正是**服务之间的异步通信对维持分布式系统良好容错水平至关重要**的原因之一。

#### Sysops Squad Saga: Creating a Business Case（p59）

> [!abstract] 本节的实操价值
> 这一节演示**如何把「系统症状」映射到「模块化驱动力」，从而构造可获批的业务理由** —— 这是架构师说服业务方掏钱的标准套路。

> [!note] 症状 → 驱动力映射表（原书 p59–61，可直接复用）

| 系统症状 | 映射到的驱动力 | 论证 |
|---|---|---|
| 无法有效施加变更，改一处就弄坏别处；变更耗时太长；测试变更很痛苦 | **Maintainability** | 拆分应用**不仅解耦代码**，还会**把功能隔离并分区到单独部署的服务**中，让开发者更容易施加变更 |
| 开发者抱怨代码库太大，难以找到施加变更的正确位置 | **Maintainability** | 同上 |
| **超过 30% 的测试用例被注释掉或已过时**；系统关键工作流部分**缺失测试用例**；任何改动（无论大小）都要跑**整个单元测试套件** —— 耗时长，且开发者被迫修复**与其改动无关**的问题 | **Testability** | 可测试性是"**测试的难易程度 + 测试的完备性**"，Sysops Squad **两者都没有**。拆分后可**显著缩小变更的测试范围**、**把相关自动化单元测试分组**、获得**更好的测试完备性 → 更少的 bug** |
| 因为是单体，**即便一个小 bug 修复也要部署整个系统**；部署风险高 → **Parker 坚持每月做一次生产发布**；于是**每次发布叠加多个变更，其中有些甚至没有一起测试过** | **Deployability** | 若拆成单独部署的服务，任一服务的变更范围**只限于该服务**。例：若 ticket assignment 是独立服务，则**测试范围缩小 + 部署风险显著降低** → 可以**更频繁、更少仪式地部署**，并显著减少 bug 数量 |
| mock deployments 与 code freezes 占用宝贵时间 | Deployability（**部分也是部署流水线问题**） | Austen 认为这是纯部署流水线问题；Addison 反驳说**它也与架构相关**（拆分成独立部署服务后变更范围被限制）。**双方都同意：最终仍必须改造现有部署流水线** |
| 系统有时不可用、白天某些时段崩溃、丢单与工单路由问题过多 → 客户开始取消支持计划 | **Availability / Fault Tolerance** | 最新指标显示**拖垮系统的不是核心工单功能，而是客户调查功能与报表功能**。把这些功能拆成独立服务 → **隔离故障，保持核心工单功能可用** |
| **超过 25 个客户同时创建工单时系统冻结**；白天客户录工单时**跑运营报表**也会冻结系统 | **Scalability + 数据库负载** | 拆分应用**和单体数据库** → 把报表**隔离到自己的系统**，同时为面向客户的工单功能**提供额外可伸缩性** |

> [!warning] 关键识别（容易忽略）
> 「调查功能与报表功能拖垮核心工单功能」这一发现，是**容错论证的独立且充分的理由** —— 因为**客户只与系统的工单部分交互**，把这两块拆出去就能保住核心功能的可用性。

> [!note] 完整 ADR 实例（原书 p61–62，原样保留）
> **ADR: Migrate Sysops Squad Application to a Distributed Architecture**
>
> **Context**
> The Sysops Squad is currently a monolithic problem ticket application that supports many different business functions related to problem tickets, including customer registration, problem ticket entry and processing, operations and analytical reporting, billing and payment processing, and various administrative maintenance functions. The current application has numerous issues involving scalability, availability, and maintainability.
>
> **Decision**
> We will migrate the existing monolithic Sysops Squad application to a distributed architecture. Moving to a distributed architecture will accomplish the following:
> - Make the core ticketing functionality more available for our external customers, therefore providing better fault tolerance
> - Provide better scalability for customer growth and ticket creation, resolving the frequent application freeze-ups we've been experiencing
> - Separate the reporting functionality and reporting load on the database, resolving the frequent application freeze-ups we've been experiencing
> - Allow teams to implement new features and fix bugs much faster than with the current monolithic application, therefore providing for better overall agility
> - Reduce the amount of bugs introduced into the system when changes occur, therefore providing better testability
> - Allow us to deploy new features and bug fixes at a much faster rate (weekly or even daily), therefore providing better deployability
>
> **Consequences**
> - The migration effort will cause delays for new features being introduced since most of the developers will be needed for the architecture migration.
> - The migration effort will incur additional cost (cost estimates to be determined).
> - Until the existing deployment pipeline is modified, release engineers will have to manage the release and monitoring of multiple deployment units.
> - The migration effort will require us to break apart the monolithic database.

> [!tip] 结果
> 业务干系人对汇报很满意，同意该方案，通知 Addison 与 Austen 推进迁移。
> **注意 Consequences 里最后一条：迁移将要求我们拆分单体数据库** —— 这直接引出第 6 章。

> [!question] 第 3 章自测
> 1. 拆分成更小部分的两个主要业务驱动力是什么？各自依赖哪些架构特性？
> 2. 支撑敏捷性的五个关键架构特性是哪五个？
> 3. 为什么说"架构模块化不必等于分布式架构"？举两个反例架构风格。
> 4. von Zitzewitz 的可维护性公式是什么？各符号含义？核心结论？
> 5. 单体分层 / 基于服务 / 微服务三种风格下的变更范围分别是什么级别？
> 6. testability 与 deployability 各自在什么情况下会**因**模块化而变差？
> 7. scalability 与 elasticity 的精确定义？哪个更依赖"粒度"、哪个更依赖"模块化"？MTTS 是什么？
> 8. 为什么单体做多实例负载均衡既昂贵又低效？容错的前提条件是什么？
> 9. Sysops Squad 的"超过 25 个客户同时创建工单"和"30% 测试用例失效"分别映射到哪个驱动力？

---

### 第 4 章 Architectural Decomposition（p63）

> [!abstract] 本章主线
> **Architectural modularity 描述 why；architectural decomposition 描述 how。**
> 本章给出两种拆解单体的方式，以及**判断该用哪种的客观度量工具**。
>
> 两种方案的定位：
> | 方案 | 本质 | 类比 |
> |---|---|---|
> | **Component-Based Decomposition（基于组件的分解）** | 一种**抽取（extraction）**方法，应用各种重构模式来**提炼并抽取组件**（应用的逻辑构建块），以**增量且受控**的方式形成分布式架构 | 搭积木 / 精心拆解 |
> | **Tactical Forking（战术分叉）** | 复制（replica）整个应用，然后**一点点凿掉不需要的部分**来形成服务 | 雕刻家从一整块花岗岩或大理石中雕出作品 |

> [!info] 建议复习原书图表：第 64 页 - 图 4-1（The decision tree for selecting a decomposition approach）
> 决策流程（必记）：
> 1. **第一步：判断代码库是否可分解（decomposable）** —— 见下一节。
> 2. 若可分解 → 判断源码是否**大体上是没有清晰可定义组件的无结构乱麻**：
>    - 是 → **tactical forking**（p73）
>    - 否（源码文件的组织方式把同类功能组合在**定义良好（哪怕是松散定义）的组件**中）→ **component-based decomposition**（p71）
>
> 核心结论：**选择分解方式的主要因素之一是现有单体应用代码的结构化程度** —— 代码库里是否存在清晰的组件与组件边界，还是它基本就是一个**无结构的泥球**？

> [!note] 反模式：大象迁移反模式（Elephant Migration Anti-Pattern，原书 p63–64）
> "How do you eat an elephant? One bite at a time!"（一口一口吃）
> Logan 的警告：**"Eating the elephant one bite at a time" 一开始看起来是好方法，但大多数情况下它导致一种无结构化的方法，最终产生 big ball of distributed mud —— 也有人称之为 distributed monolith（分布式单体）。**
> **不建议采用。**
> 正确做法：**对应用采取整体视角（holistic view）**，然后应用 **tactical forking** 或 **component-based decomposition**。

#### Is the Codebase Decomposable?（p65）

> [!note] 核心考点：Big Ball of Mud 反模式
> - 命名者：**Brian Foote**，1999 年同名论文。
> - 例子：**一个复杂的 web 应用，事件处理器直接连到数据库调用，没有任何模块化** —— 可被视为 Big Ball of Mud 架构。
> - **架构师一般不太花时间为这类系统创造模式**，因为**软件架构关注内部结构，而这些系统恰恰缺乏这一决定性特征**。

> [!warning] 关键现实
> **没有细致的治理，许多软件系统会退化成泥球**，留给后来的架构师（或者可能是"被鄙视的前任自己"）去修。
> **任何架构重构工作的第一步**是确定重构计划，而这需要架构师**理解内部结构**。
> 架构师必须回答的关键问题：**这个代码库还有救吗（is this codebase salvageable）？** 换句话说，它是否是分解模式的候选，还是另一种方式更合适？

> [!note] 度量定位
> **没有单一度量能判定代码库是否具有合理的内部结构** —— 这个评估落到一位或多位架构师身上。
> 但架构师**确实有工具**帮助判定代码库的**宏观特征**，特别是**耦合度量**，以辅助评估内部结构。

##### Afferent and Efferent Coupling（p66）

> [!note] 来源与定义（原书 p66）
> 1979 年，**Edward Yourdon 与 Larry Constantine** 出版《Structured Design: Fundamentals of a Discipline of Computer Program and Systems Design》(Yourdon)，定义了许多核心概念，包括 **afferent 与 efferent coupling** 度量。
>
> | 度量 | 定义 |
> |---|---|
> | **Afferent coupling（传入耦合）** | 度量**指向某个代码工件（组件、类、函数等）的入向连接数量** |
> | **Efferent coupling（传出耦合）** | 度量**指向其他代码工件的出向连接数量** |

> [!note] 为什么这两个度量在改变系统结构时极有价值（原书 p66，经典例子）
> 把单体解构成分布式架构时，架构师会发现**共享类**，比如 `Address`。
> - **构建单体时**：开发者复用 `Address` 这类核心概念是**常见且被鼓励的**；
> - **拆开单体时**：架构师现在**必须确定系统中有多少其他部分使用了这个共享资产**。
>
> **几乎所有平台都有工具**让架构师分析代码的耦合特征，以辅助重构、迁移或理解代码库。许多工具提供**类和/或组件关系的矩阵视图**。

> [!info] 建议复习原书图表：第 66 页 - 图 4-2（JDepend in Eclipse analysis view of coupling relationships）
> Eclipse 插件可视化 **JDepend** 的输出（见第 1 章 Example 1-1），包含**每个包的耦合分析**以及一些聚合度量。
> 核心结论：**这些工具帮架构师把"哪里耦合了"变成可视化矩阵，从而判断共享资产（如 `Address`）的影响面。**

##### Abstractness and Instability（p67）

> [!note] 来源
> **Robert Martin** 在 1990 年代末为一本 C++ 书创建了一些**派生度量**，**适用于任何面向对象语言**。
> 这两个度量 —— **abstractness（抽象性）** 与 **instability（不稳定性）** —— 度量**代码库内部特征的平衡**。

**Abstractness（抽象性）：**

> [!note] 定义
> **抽象性是抽象工件（抽象类、接口等）与具体工件（实现类）的比率。** 它代表**抽象 vs 实现**的度量。
> **抽象元素是代码库中让开发者更好地理解整体功能的特性。**
> 例：一个由**单个 `main()` 方法 + 10,000 行代码**组成的代码库，在这个度量上**得分接近零**，并且相当难理解。

$$A = \frac{\sum m_a}{\sum m_c + \sum m_a}$$

> 其中 $m_a$ 代表代码库中的**抽象元素**（接口或抽象类），$m_c$ 代表**具体元素**。
> 架构师通过计算**抽象工件之和与具体工件之和的比率**来计算抽象性。

**Instability（不稳定性）：**

$$I = \frac{C_e}{C_e + C_a}$$

> 其中 $C_e$ 代表 **efferent（出向）耦合**，$C_a$ 代表 **afferent（入向）耦合**。

> [!note] 核心考点：不稳定性度量的是什么
> **不稳定性度量确定代码库的易变性（volatility）。**
> **表现出高度不稳定性的代码库在变更时更容易坏**，因为高耦合。
>
> 原书两个对比场景（**都取 $C_a = 2$**）：
> | 场景 | $C_e$ | 不稳定性得分 |
> |---|---|---|
> | 场景 1 | $C_e = 0$ | $0 / (0+2) = \mathbf{0}$ |
> | 场景 2 | $C_e = 3$ | $3 / (3+2) = \mathbf{3/5}$ |
>
> **因此，一个组件的不稳定性度量反映的是：相关组件的变更可能迫使多少个潜在变更。**

> [!warning] 易错点：I 接近 0 既可能是 stable，也可能是 rigid（必须结合 A 看）
> | $I$ 值 | 含义 |
> |---|---|
> | **接近 1** | **高度不稳定（highly instable）** |
> | **接近 0** | **可能是 stable（稳定），也可能是 rigid（僵化）** |
>   - 若模块/组件**主要包含抽象元素** → **stable**
>   - 若它**主要由具体元素组成** → **rigid（僵化）**
>
> **高稳定性的代价是缺乏复用** —— 如果每个组件都自包含，**重复（duplication）很可能出现**。
>
> **因此，一般而言，重要的是同时看 $I$ 和 $A$ 的值，而不是孤立地看** —— 这就是下一节"主序列"存在的原因。

##### Distance from the Main Sequence（p69）

> [!note] 核心考点：架构师**少有的 holistic 结构度量之一**
> 它是一个**基于 instability 与 abstractness 的派生度量**：

$$D = A + I - 1$$

> 其中 $A$ = abstractness，$I$ = instability。

> [!note] 度量含义
> **主序列距离度量假想了 abstractness 与 instability 之间的一种理想关系；落在这条理想线附近的组件表现出这两个相互竞争关注点的健康混合。**
> 做法：**把候选组件画到图上，然后度量到这条理想线的距离**（图 4-3）。**离这条线越近，组件的平衡性越好。**

> [!info] 建议复习原书图表：第 69 页 - 图 4-3（Normalized distance from the main sequence for a particular component）
> 核心结论：**D 值 = 到理想线的距离，越接近 0 越平衡。**

> [!info] 建议复习原书图表：第 70 页 - 图 4-4（Zones of uselessness and pain）
> 二维图上（横轴 Instability，纵轴 Abstractness，理想线为从左上到右下）：
> - **右上角 = Zone of Uselessness（无用区）**：**代码过于抽象，变得难以使用**。
> - **左下角 = Zone of Pain（痛苦区）**：**实现过多而抽象不足的代码变得脆弱（brittle）且难以维护**。
>
> 核心结论：**两个极端区域都是病态；健康组件应贴近主序列线。**

> [!note] 对重构决策的指导（原书 p69–70）
> - **类比建筑**：移动一个**基础很差的大型结构**是有风险的。同样，如果架构师想重构一个应用，**改善内部结构会让这个实体更容易被移动**。
> - **判据**：如果架构师评估的代码库中**许多组件都落入无用区或痛苦区**，那么**试图把内部结构加固到可以修复的程度，可能不是对时间的好用法**。
> - 工具：许多平台都有提供这些度量的工具，在**因不熟悉、迁移或技术债评估**而分析代码库时辅助架构师。
>
> 按图 4-1 的流程图：一旦架构师判定代码库可分解，下一步就是确定用哪种方式分解。

#### Component-Based Decomposition（p71）

> [!note] 核心洞察（原书 p71）
> **经验之谈：把单体应用迁移到微服务这类高度分布式架构时，大部分困难与复杂性来自「架构组件定义得不好」。**
>
> 本章对 **component** 的定义：**应用的构建块，在系统中具有定义良好的角色与职责，以及定义良好的一组操作。**
> 大多数组件通过**命名空间或目录结构**体现，通过**组件文件（或源文件）**实现。

> [!info] 建议复习原书图表：第 71 页 - 图 4-5（The directory structure of a codebase becomes the namespace of the component）
> 例：目录结构 `penultimate/ss/ticket/assign` 表示名为 **Ticket Assign** 的组件，命名空间为 `penultimate.ss.ticket.assign`。
> 核心结论：**目录结构 = 组件的命名空间** —— 这是"目录即组件边界"的直接体现，也是后续所有分解模式的操作对象。

> [!note] 关键原则（原书 p71，带边框的重点提示）
> **When breaking monolithic applications into distributed architectures, build services from components, not individual classes.**
> （把单体拆成分布式架构时，**从组件构建服务，而不是从单个类构建。**）

> [!note] 组件化分解模式的目标（原书 p71）
> 这些模式（第 5 章详述）涉及**重构源代码**，以得到一组**定义良好的、最终可以变成服务的组件**，从而**减轻把应用迁移到分布式架构所需的工作量**。
> **本质上，这些组件化分解模式使你能够把单体架构迁移到 service-based architecture。**

**Service-based architecture 作为目标的四大优势（原书 p72，必考）：**

> [!note] 作为**踏脚石（stepping-stone）**的价值
> 1. **允许架构师决定哪些领域需要进一步细分为微服务，哪些可以保持为粗粒度领域服务**（这个决策在第 7 章详细讨论）。
> 2. **不需要拆数据库** —— 因此允许架构师**先聚焦领域与功能分区，再处理数据库分解**（第 6 章详细讨论）。
> 3. **不需要任何运维自动化或容器化** —— 每个领域服务都可以**用与原始应用相同的部署工件**来部署（如 **EAR 文件、WAR 文件、Assembly** 等）。
> 4. **迁移到 service-based architecture 是纯技术性的** —— 通常**不涉及业务干系人**，也**不需要改变 IT 部门的组织结构**，**不需要改变测试与部署环境**。

> [!note] 关键原则（原书 p72，带边框的重点提示）
> **When migrating monolithic applications to microservices, consider moving to a service-based architecture first as a stepping-stone to microservices.**

> [!warning] 转折：如果代码库是无结构泥球、几乎看不到可观察的组件呢？
> → 这就是 **tactical forking** 的用武之地。

#### Tactical Forking（p73）

> [!note] 来源
> **战术分叉模式由 Fausto De La Torre 命名**，是一种**务实的（pragmatic）**重构架构的方法，适用于那些**基本上就是泥球**的架构。

> [!info] 建议复习原书图表：第 73 页 - 图 4-6 vs 图 4-7（Extraction vs Deletion）
> - 图 4-6（**抽取**）：把想要的部分**挖出来**。
> - 图 4-7（**删除**）：**删掉不需要的部分**来隔离系统的一部分。
>
> 核心结论（原书 p73，务必记住这段对比）：
> - **在图 4-6 中**，开发者必须不断应付**定义这个架构的、繁茂的耦合藤蔓（exuberant strands of coupling）**；随着他们抽取各个部分，会发现**因为依赖，越来越多的单体必须跟着一起来**。
> - **在图 4-7 中**，开发者**删除不需要的代码，但依赖仍然存在**，从而**避免了抽取那种不断 unraveling（ unravel = 拆散/解开）的效应**。
>
> 一句话：**抽取 = 与依赖缠斗；删除 = 保留依赖、不动它。**

> [!note] Tactical Forking 的执行步骤（原书 p74–76，图 4-8 ~ 图 4-11）
> **初始状态（图 4-8）**：单个单体应用，由若干领域行为构成（图中用简单几何形状表示），**没有太多内部组织**。
> 目标：两个团队创建两个服务 —— 一个包含**六边形 + 方形**领域，另一个包含**圆形**领域。
>
> 1. **第一步（图 4-9）：克隆整个单体，给每个团队一份完整代码库的副本。**
> 2. **每个团队从整份代码库开始，删除他们不需要的代码（而不是抽取想要的代码）。**
>    - 开发者常发现这在**紧耦合代码库中更容易**，因为**不必操心抽取高耦合所造成的大量依赖**。
>    - **删除策略的规则：一旦功能被隔离出来，就删除任何"删了不会坏"的代码**（delete any code that doesn't break anything）。
> 3. **（图 4-10）随着模式推进，团队开始隔离出目标部分，然后继续逐步消除不需要的代码。**
> 4. **（图 4-11）完成时，团队把原单体拆成两部分，每部分保留了行为的粗粒度结构** —— 最终留下**两个粗粒度服务**。

> [!tip] 记忆点
> "雕刻家"类比：当被问到如何从一整块大理石中雕出美丽的作品时，他们回答 —— **他们只是把不该在那儿的大理石去掉了**。

#### Trade-Offs（p77）

> [!note] 权衡矩阵：Tactical Forking（原书 p77–78）
> **定位**：是更正式分解方法的**可行替代方案**，**最适合几乎没有或完全没有内部结构的代码库**。

| 类别 | 条目 |
|---|---|
| **Benefits（好处）** | ① **团队几乎无需前期分析就能立刻开始工作**；② **开发者发现删除代码比抽取代码更容易** —— 从混乱代码库中抽取代码因高耦合而困难，而**不需要的代码可以通过编译或简单测试来验证** |
| **Shortcomings（缺点）** | ① **产生的服务很可能仍然包含大量来自单体的、大多是"潜伏的"（latent）遗留代码**；② **除非开发者额外投入，新派生出的服务内部的代码不会比单体中的混乱代码更好 —— 只是量更少了**；③ **共享代码与共享组件文件的命名可能出现不一致**，导致**难以识别公共代码并保持其一致** |

> [!note] 模式命名点评（原书 p78）
> 这个名字很贴切（所有好的模式名都该如此）—— 它提供的是一种**战术（tactical）而非战略（strategic）**的架构重构方法，允许团队**快速把重要或关键系统迁移到下一代**（**尽管是以一种无结构的方式**）。

#### Sysops Squad Saga: Choosing a Decomposition Approach（p78）

> [!note] 决策过程（原书 p78–79）
> 1. **先用度量判断可分解性**：Addison 与 Austen 用 **abstractness 与 instability** 度量分析 Sysops Squad 应用。
>    结论：**"Most of the code lies along the main sequence. There are a few outliers of course, but I think we can conclude that it's feasible to break apart this application."**（大部分代码位于主序列上，当然有少数离群点，但可得出结论：拆开这个应用是可行的。）
> 2. **Austen 倾向 tactical forking**（雕刻家类比）。
> 3. **Addison 反对的理由（关键）**：
>    - tactical forking **会在每个服务里留下大量重复代码与共享功能**；
>    - Sysops Squad 的大部分问题恰恰与**可维护性、可测试性、整体可靠性**有关；
>    - **"你能想象必须同时把同一个改动应用到好几个不同的服务吗？那会是场噩梦！"**
>    - 已知存在**相当多的基础设施共享代码**（如 **logging、security**），并且**很多数据库调用是从应用的持久层共享出来的**。
> 4. **Austen 让步**：既然已经有**良好的组件边界定义**，同意采用**较慢的 component-based decomposition**。

> [!note] 完整 ADR 实例（原书 p79，原样保留）
> **ADR: Migration Using the Component-Based Decomposition Approach**
>
> **Context**
> We will be breaking apart the monolithic Sysops Squad application into separately deployed services. The two approaches we considered for the migration to a distributed architecture were tactical forking and component-based decomposition.
>
> **Decision**
> We will use the component-based decomposition approach to migrate the existing monolithic Sysops Squad application to a distributed architecture.
> - The application has well-defined component boundaries, lending itself to the component-based decomposition approach.
> - This approach reduces the chance of having to maintain duplicate code within each service.
> - With the tactical forking approach, we would have to define the service boundaries up front to know how many forked applications to create. With the component-based decomposition approach, the service definitions will naturally emerge through component grouping.
> - Given the nature of the problems we are facing with the current application with regard to reliability, availability, scalability, and workflow, using the component-based decomposition approach provides a safer and more controlled incremental migration than the tactical forking approach does.
>
> **Consequences**
> - The migration effort will likely take longer with the component-based decomposition approach than with tactical forking. However, we feel the justifications in the previous section outweigh this trade-off.
> - This approach allows the developers on the team to work collaboratively to identify shared functionality, component boundaries, and domain boundaries. Tactical forking would require us to break apart the team into smaller, separate teams for each forked application and increase the amount of coordination needed between the smaller teams.

> [!warning] 决策判据总结（component-based vs tactical forking）
> | 判据 | 选 Component-Based | 选 Tactical Forking |
> |---|---|---|
> | 代码库结构 | 有**定义良好（哪怕松散）的组件**，按命名空间/目录分组 | **无结构泥球**，看不到可观察的组件 |
> | 主序列度量 | 大多数组件贴近主序列 | 大量组件落在无用区/痛苦区 |
> | 重复代码容忍度 | 低（不能接受多服务重复维护） | 高 |
> | 服务边界是否已确定 | **不需要提前确定**（边界会随组件分组自然浮现） | **必须提前确定**（才知道要 fork 几份） |
> | 速度 | 慢 | 快（几乎无前期分析） |
> | 团队组织 | 保持一个团队协作 | 需拆成多个小团队，协调成本上升 |

> [!question] 第 4 章自测
> 1. afferent / efferent coupling 各是什么？出自哪本书、哪一年？
> 2. 抽象性与不稳定性的公式？各符号含义？
> 3. $I$ 接近 0 时，如何区分 stable 与 rigid？
> 4. 主序列距离公式？Zone of Uselessness 与 Zone of Pain 分别在哪一角、代表什么？
> 5. "从组件而非单个类构建服务"这条原则为什么重要？
> 6. 为什么建议先迁移到 service-based architecture 作为踏脚石？列 4 条理由。
> 7. tactical forking 的步骤？为什么"删除"比"抽取"在紧耦合代码库里更容易？
> 8. tactical forking 的 2 个好处与 3 个缺点？
> 9. Sysops Squad 为什么最终选了 component-based decomposition？

---

### 第 5 章 Component-Based Decomposition Patterns（p81）

> [!abstract] 本章主线：6 个组件化分解模式
> 适用前提：**代码库有一定结构化、按命名空间（或目录）分组**。
> 目标：**重构单体源码 → 得到一组定义良好的组件 → 最终变成服务**，从而显著减轻迁移到分布式架构的工作量。
>
> 六个模式的执行顺序（图 5-1，p82）：
> 1. **Identify and Size Components**（p84）—— 识别、管理并**恰当地调整组件规模**
> 2. **Gather Common Domain Components**（p94）——  consolidating 可能在整个应用中重复的**公共业务领域逻辑**，减少最终分布式架构中**潜在的重复服务**数量
> 3. **Flatten Components**（p101）—— **折叠或展开**领域、子领域与组件，确保**源码文件只存在于定义良好的组件内**
> 4. **Determine Component Dependencies**（p111）—— 识别并精化组件依赖，**判断迁移的可行性与整体工作量级别**
> 5. **Create Component Domains**（p120）—— 把组件**分组为逻辑领域**，并重构组件命名空间/目录以对齐领域
> 6. **Create Domain Services**（p126）—— **物理上**拆开单体，把逻辑领域移到**单独部署的领域服务**中
>
> **使用节奏**：迁移时**先按顺序一起使用**；之后在对单体做日常维护时**单独使用**。

> [!note] 本章每个模式的固定三段式结构（原书 p82–83）
> 1. **Pattern Description** —— 模式如何工作、为什么重要、应用后的产出是什么。
> 2. **Fitness Functions for Governance** —— 应用该模式后可使用的**自动化治理**，在持续维护期间**持续分析与验证代码库的正确性**（因为大多数系统在迁移期间是"移动靶"）。
> 3. **Sysops Squad Saga** —— 用真实世界案例说明模式的使用与转换后的形态。

#### Architecture Stories（p84）

> [!note] 核心考点：架构故事 vs 用户故事 vs 技术债故事
> | 类型 | 描述的内容 |
> |---|---|
> | **User story（用户故事）** | 需要实现或更改的**一个特性** |
> | **Architecture story（架构故事）** | **影响应用整体结构的特定代码重构**，并且**满足某种业务驱动力**（如提升可伸缩性、更好的上市时间等） |
> | **Technical debt story（技术债故事）** | 开发者需要在**后续迭代**中"清理代码"的事情 |
>
> **关键区分**：技术债故事是"以后清理"，架构故事是"**需要快速改变以支撑某个特定架构特性或业务需求**"。

> [!note] 架构故事的写法示例（原书 p84）
> *"As an architect, I need to decouple the payment service to support better extensibility and agility when adding additional payment types."*
> （作为架构师，我需要解耦支付服务，以在添加额外支付类型时支撑更好的可扩展性与敏捷性。）

#### Identify and Size Components Pattern（p84）

> [!note] 定位
> **任何单体迁移的第一步**。目的：**识别并编目应用的架构组件（逻辑构建块），然后恰当地调整组件规模。**

##### Pattern Description（p84）

> [!note] 为什么必须"调整大小"（sizing）
> **因为服务是从组件构建的**，所以不仅要识别组件，还要**正确调整其规模**。
> 本模式用于识别**过大（做太多事）**或**过小（做得不够）**的组件。
> **相对其他组件过大的组件通常：① 与其他组件耦合更多；② 更难拆成独立服务；③ 导致模块化程度更低的架构。**

> [!warning] 易错点：用什么度量组件规模？
> **源文件数、类数、总代码行数都不是好度量** —— 因为每个程序员设计类、方法、函数的方式不同。
>
> **作者推荐的有效度量：计算给定组件内的语句总数（statements）** —— 即**该命名空间或目录下所有源文件中语句的总和**。
>
> **statement（语句）的定义**：**在源代码中执行的一个完整动作**，通常由特殊字符终止：
> - 分号 `;` —— **Java、C、C++、C#、Go、JavaScript**
> - 换行 —— **F#、Python、Ruby**
>
> **虽然不是完美度量，但至少能很好指示"该组件在做多少事"以及"该组件有多复杂"。**

> [!note] 组件规模的两条判据（原书 p85，必考）
> 1. **应用中各组件的大小应落在平均值（mean）的 1 到 2 个标准差（standard deviations）之内**（保持相对一致的组件规模很重要）。
> 2. **每个组件所代表的代码百分比应在各组件之间 somewhat evenly distributed（大致均匀分布）**，不应显著波动。

> [!note] 工具局限
> 许多静态代码分析工具能显示**单个源文件内**的语句数，但**很多不会按组件累加语句总数**。因此架构师通常必须做**手工或自动化的后处理**来按组件累加语句总数，并计算该组件代表的代码百分比。

**本模式要收集与计算的 5 项信息（原书表 5-1，p85；定义见 p85–86）：**

| 字段 | 含义 |
|---|---|
| **Component name** | 组件的描述性名称与标识符，**必须在应用所有图与文档中保持一致**，且**尽可能自描述**。例：`Billing History` 显然是管理客户账单历史的组件。**如果组件的独特角色与职责不能立即被识别，就应考虑改名**（并可能改对应命名空间）。反例：`Ticket Manager` 这个名字**留下太多关于其在系统中角色与职责的未解问题**，应重命名 |
| **Component namespace** | 组件实现源码文件**被分组与存放位置**的物理（或逻辑）标识，通常用命名空间、包结构（Java）或目录结构表示。**用目录结构表示组件时，通常把文件分隔符转成点号（.）并创建对应逻辑命名空间**。例：`ss/customer/notification` 目录 → 命名空间 `ss.customer.notification`。**有些语言要求命名空间匹配目录结构（如 Java 的 package），有些不强制（如 C# 的 namespace）。无论用哪种标识符，务必保证应用中所有组件使用一致的类型** |
| **Percent** | 组件**相对于包含它的整体源代码**的相对大小。**通过计算该组件源文件中语句总数 ÷ 整个应用代码库语句总数得到**。例：表 5-1 中 `ss.billing.payment` 的 percent = 5，表示**该组件占整体代码库的 5%**。此度量有助于识别**看起来过大或过小**的组件 |
| **Statements** | 该组件内**所有源文件中源代码语句数的总和**。用途：① 判断组件相对大小；② 判断组件的整体复杂度。例：一个看似简单的单一用途组件 `Customer Wishlist` 可能**总计有 12,000 条语句**，说明**愿望清单条目的处理比看起来更复杂**。此度量也是计算 percent 的必要条件 |
| **Files** | 组件内包含的**源代码文件总数**（类、接口、类型等）。**这个度量与组件大小关系不大**，但从**类结构角度**提供额外信息。例：**一个 18,409 条语句却只有 2 个文件**的组件，是**重构成更小、更具上下文的类**的好候选 |

> [!note] 表 5-1 示例数据（原书 p85）
> | Component name | Component namespace | Percent | Statements | Files |
> |---|---|---|---|---|
> | Billing Payment | `ss.billing.payment` | 5 | 4,312 | 23 |
> | Billing History | `ss.billing.history` | 4 | 3,209 | 17 |
> | Customer Notification | `ss.customer.notification` | 2 | 1,433 | 7 |

> [!note] 如何缩小过大的组件（原书 p86）
> **建议使用功能分解（functional decomposition）方法或领域驱动方法，识别大组件内可能存在的子领域。**
>
> 例子：假设 Sysops Squad 有一个 **Trouble Ticket 组件，占代码库 22%**，负责**工单创建、派单、路由与完成**。
> → 把它拆成四个独立组件：**Ticket Creation、Ticket Assignment、Ticket Routing、Ticket Completion**，从而降低每个组件代表的代码百分比，创造更模块化的应用。
>
> **判据：如果大组件内不存在清晰的子领域，那就保持原样，不要拆。**

##### Fitness Functions for Governance（p87）

> [!note] 治理目标
> 应用本模式并正确识别与调整组件规模后，重要的是施加**某种自动化治理**，以：
> ① **识别新组件**；② **确保在正常应用维护期间组件不会变得过大**；③ **避免产生不需要或非预期的依赖**。
> **自动化 holistic 适应度函数可在部署时触发**，在超出指定约束（如 percent 度量、或用标准差识别离群点）时**提醒架构师**。
> 实现方式：**自定义代码**，或**开源/COTS 工具**，作为 CI/CD 流水线的一部分。

**适应度函数 1：Maintain component inventory（维护组件清单）**（Example 5-1，p87）

> 用途：通常在部署时通过 CI/CD 流水线触发，**保持组件清单最新**；当开发团队**新增或移除组件时提醒架构师**。**识别新增/移除的组件不仅对本模式关键，对其他分解模式也关键。**

```python
# Example 5-1. Pseudocode for maintaining component inventory
# Get prior component namespaces that are stored in a datastore
LIST prior_list = read_from_datastore()
# Walk the directory structure, creating namespaces for each complete path
LIST current_list = identify_components(root_directory)
# Send an alert if new or removed components are identified
LIST added_list = find_added(current_list, prior_list)
LIST removed_list = find_removed(current_list, prior_list)
IF added_list NOT EMPTY {
  add_to_datastore(added_list)
  send_alert(added_list)
}
IF removed_list NOT EMPTY {
  remove_from_datastore(removed_list)
  send_alert(removed_list)
}
```

**适应度函数 2：No component shall exceed `<some percent>` of the overall codebase**（Example 5-2，p88）

> 用途：识别**在"所代表的整体源代码百分比"上超过给定阈值的组件**并告警。
>
> **阈值如何定（原书 p88，重要）**：阈值百分比**取决于应用规模**，但**应设定为能识别出显著离群点**：
> | 应用规模 | 建议阈值 |
> |---|---|
> | 相对较小的应用（**仅 10 个组件**） | **30%** 足以识别过大的组件 |
> | 大型应用（**50 个组件**） | **10%** 更合适 |

```python
# Example 5-2. Pseudocode for maintaining component size based on percent of code
# Walk the directory structure, creating namespaces for each complete path
LIST component_list = identify_components(root_directory)
# Walk through all of the source code to accumulate total statements
total_statements = accumulate_statements(root_directory)
# Walk through the source code for each component, accumulating statements
# and calculating the percentage of code each component represents. Send
# an alert if greater than 10%
FOREACH component IN component_list {
  component_statements = accumulate_statements(component)
  percent = component_statements / total_statements
  IF percent > .10 {
    send_alert(component, percent)
  }
}
```

**适应度函数 3：No component shall exceed `<some number of standard deviations>` from the mean component size**（Example 5-3，p88–89）

> 用途：识别**与所有组件规模均值相差超过给定标准差数**的组件并告警。**标准差是判断组件规模离群点的有用手段。**

$$s = \sqrt{\frac{1}{N-1}\sum_{i=1}^{N}\left(x_i - \bar{x}\right)^2}$$

$$\bar{x} = \frac{1}{N}\sum_{i=1}^{N} x_i$$

> 其中 $N$ = 观测值数量，$x_i$ = 观测值，$\bar{x}$ = 观测值的均值。
> **标准差可与"与均值的差"一起使用，以确定组件规模距均值有多少个标准差。**

```python
# Example 5-3. Pseudocode for maintaining component size based on number of standard deviations
# Walk the directory structure, creating namespaces for each complete path
LIST component_list = identify_components(root_directory)
# Walk through all of the source code to accumulate total statements and number
# of statements per component
SET total_statements TO 0
MAP component_size_map
FOREACH component IN component_list {
  num_statements = accumulate_statements(component)
  ADD num_statements TO total_statements
  ADD component,num_statements TO component_size_map
}
# Calculate the standard deviation
SET square_diff_sum TO 0
num_components = get_num_entries(component_list)
mean = total_statements / num_components
FOREACH component,size IN component_size_map {
  diff = size - mean
  ADD square(diff) TO square_diff_sum
}
std_dev = square_root(square_diff_sum / (num_components - 1))
# For each component calculate the number of standard deviations from the
# mean. Send an alert if greater than 3
FOREACH component,size IN component_size_map {
  diff_from_mean = absolute_value(size - mean);
  num_std_devs = diff_from_mean / std_dev
  IF num_std_devs > 3 {
    send_alert(component, num_std_devs)
  }
}
```

> [!warning] 注意：阈值不一致（原书内部差异，如实标注）
> 正文中提出的**判据是"1 到 2 个标准差"**（p85），而 Example 5-3 的伪代码使用的**告警阈值是 3 个标准差**（p89）。
> 两者并不矛盾（一个是"应落在"的健康区间，一个是"必须告警"的离群阈值），但**复习时要分清**：**健康区间 = ±1~2σ；告警阈值示例 = 3σ**。

##### Sysops Squad Saga: Sizing Components（p90）

> [!note] 表 5-2：Sysops Squad 组件规模分析（原书 p90，**整体代码库共 82,931 条语句**）

| Component name | Namespace | Percent | Statements | Files |
|---|---|---|---|---|
| Login | `ss.login` | 2 | 1,865 | 3 |
| Billing Payment | `ss.billing.payment` | 5 | 4,312 | 23 |
| Billing History | `ss.billing.history` | 4 | 3,209 | 17 |
| Customer Notification | `ss.customer.notification` | 2 | 1,433 | 7 |
| Customer Profile | `ss.customer.profile` | 5 | 4,012 | 16 |
| Expert Profile | `ss.expert.profile` | 6 | 5,099 | 32 |
| KB Maint | `ss.kb.maintenance` | 2 | 1,701 | 14 |
| KB Search | `ss.kb.search` | 3 | 2,871 | 4 |
| **Reporting** | `ss.reporting` | **33** | **27,765** | **162** |
| Ticket | `ss.ticket` | 8 | 7,009 | 45 |
| Ticket Assign | `ss.ticket.assign` | 9 | 7,845 | 14 |
| Ticket Notify | `ss.ticket.notify` | 2 | 1,765 | 3 |
| Ticket Route | `ss.ticket.route` | 2 | 1,468 | 4 |
| Support Contract | `ss.supportcontract` | 5 | 4,104 | 24 |
| Survey | `ss.survey` | 3 | 2,204 | 5 |
| Survey Notify | `ss.survey.notify` | 2 | 1,299 | 3 |
| Survey Templates | `ss.survey.templates` | 2 | 1,672 | 7 |
| User Maintenance | `ss.users` | 4 | 3,298 | 12 |

> [!info] 建议复习原书图表：第 91 页 - 图 5-2（The Reporting component is too big and should be broken apart）
> 核心结论：**Reporting 组件（`ss.reporting`）占代码库 33%，显著大于其他所有组件** —— 这是典型的"过大组件"离群点，必须拆。

> [!note] 拆分决策（原书 p91–92）
> Addison 分析后发现 Reporting 组件内实现了**三类报表**：
> 1. **Ticketing reports** —— 工单人口统计报表、每日/每周/每月工单报表、工单解决时长报表等
> 2. **Expert reports** —— 专家利用率报表、专家分布报表等
> 3. **Financial reports** —— 维修成本报表、专家成本报表、利润报表等
>
> 同时识别出**所有报表类别共用的公共代码**：**common utilities、calculators、shared data queries、report distribution、shared data formatters**。
>
> 重构结果（图 5-3）：把单个 Reporting 组件拆成**四个独立组件** —— **Reporting Shared**（含公共代码）+ **Ticket Reports / Expert Reports / Financial Reports**（各代表一个功能报表领域）。

> [!info] 建议复习原书图表：第 92 页 - 图 5-3（The large Reporting component broken into smaller reporting components）
> 核心结论：**拆分后各组件规模分布相当均匀**，且**公共代码被显式隔离进 `shared` 组件** —— 为后续判断"共享代码占比是否过高"提供度量基础。

> [!note] 表 5-3：应用本模式后的组件规模（原书 p93，仅列变化部分）

| Component name | Namespace | Percent | Statements | Files |
|---|---|---|---|---|
| Reporting Shared | `ss.reporting.shared` | 7 | 5,309 | 20 |
| Ticket Reports | `ss.reporting.tickets` | 8 | 6,955 | 58 |
| Expert Reports | `ss.reporting.experts` | 9 | 7,734 | 48 |
| Financial Reports | `ss.reporting.financial` | 9 | 7,767 | 36 |

> [!warning] 重要概念转折（原书 p93）
> **Reporting 不再作为组件存在于表 5-3 或图 5-3 中。虽然命名空间 `ss.reporting` 仍然存在，但它不再被视为组件，而是一个 subdomain（子领域）。**
> 这是"根命名空间 vs 组件"概念的第一次出现 —— 下一节的 Flatten Components 模式会正式定义。

#### Gather Common Domain Components Pattern（p94）

> [!note] 定位
> 从单体架构迁移到分布式架构时，**识别并整合公共领域功能**通常是有益的 —— 这让**公共服务更容易被识别和创建**。
> 本模式用于**识别并收集公共领域逻辑，并将其集中到单一组件中**。

##### Pattern Description（p94）

> [!note] 必考区分：共享**领域**功能 vs 共享**基础设施**功能（原书 p94）
> | 类型 | 性质 | 例子 | 共性范围 |
> |---|---|---|---|
> | **Shared domain functionality（共享领域功能）** | 属于应用的**业务处理逻辑** | **notification（通知）、data formatting（数据格式化）、data validation（数据校验）** | 只**对部分流程**是公共的 |
> | **Infrastructure functionality（基础设施功能）** | **运维性质** | **logging（日志）、metrics gathering（指标采集）、security（安全）** | 对**所有流程**都是公共的 |

> [!note] 为什么要整合（原书 p94）
> **整合公共领域功能有助于在拆开单体系统时消除重复服务。**
> 通常，重复散布在应用各处的公共领域功能之间**只有非常细微的差别**，而**这些差别可以在单个公共服务（或共享库）内轻松解决**。

> [!note] 如何发现公共领域功能（两种线索，原书 p94–95）
> **1）跨组件使用的共享类，或被多个组件使用的公共继承结构。**
> 例：一个大型代码库中名为 **`SMTPConnection`** 的类文件被 **5 个类**使用，而这 5 个类**分别位于不同的命名空间（组件）**中。
> → 这是"**公共邮件通知功能散布在整个应用中**"的强烈信号，可能是整合的好候选。
>
> **2）通过逻辑组件或其对应命名空间的名称。**
> 例：大型代码库中的以下组件（用命名空间表示）：
> - `Ticket Auditing`（`penultimate.ss.ticket.audit`）
> - `Billing Auditing`（`penultimate.ss.billing.audit`）
> - `Survey Auditing`（`penultimate.ss.survey.audit`）
>
> 它们的共同点：**把所执行的动作与请求该动作的用户写入一张 audit 表**。虽然上下文不同，**最终结果相同 —— 往 audit 表插入一行**。
> → 可整合为一个新组件 **`penultimate.ss.shared.audit`**，从而**减少代码重复，也减少最终分布式架构中的服务数量**。
>
> **注意：查找公共领域功能大多是手工过程**，但可以做部分自动化辅助。

> [!note] 备选归宿
> **并非所有公共领域功能都必然成为共享服务。另一种选择是把公共代码收集到一个在编译期绑定到代码中的共享库（shared library）。**
> **共享服务 vs 共享库的利弊在第 8 章详细讨论。**

##### Fitness Functions for Governance（p95）

> [!warning] 治理难点
> **自动化治理共享领域功能相当困难**，因为**识别共享功能、并将其归类为"领域功能 vs 基础设施功能"具有主观性**。
> 因此，治理本模式的适应度函数**大多是 somewhat manual（偏手工）**的。
> 但仍有办法**自动化治理以辅助手工解读**。

**适应度函数 1：Find common names in leaf nodes of component namespace**（Example 5-4，p95–96）

> 用途：在部署时通过 CI/CD 流水线触发，**定位组件命名空间中的公共名称**。当**两个或更多组件之间存在公共的结尾命名空间节点名**时，提醒架构师，架构师可分析该功能以判断是否为公共领域逻辑。
> **为避免"误报（false positive）"持续发送**：可使用**排除文件（exclusion file）**存储那些**有公共结尾节点名但不被视为公共领域逻辑**的命名空间（例如多个以 `.calculate` 或 `.validate` 结尾的命名空间）。

```python
# Example 5-4. Pseudocode for finding common namespace leaf node names
# Walk the directory structure, creating namespaces for each complete path
LIST component_list = identify_components(root_directory)
# Locate possible duplicate component node names that are not in the exclusion
# list stored in a datastore
LIST excluded_leaf_node_list = read_datastore()
LIST leaf_node_list
LIST common_component_list
FOREACH component IN component_list {
  leaf_name = get_last_node(component)
  IF leaf_name IN leaf_node_list AND
     leaf_name NOT IN excluded_leaf_node_list {
    ADD component TO common_component_list
  } ELSE {
    ADD leaf_name TO leaf_node_list
  }
}
# Send an alert if any possible common components were found
IF common_component_list NOT EMPTY {
  send_alert(common_component_list)
}
```

**适应度函数 2：Find common code across components**（Example 5-5，p96–97）

> 用途：**定位命名空间之间共同使用的类**。虽然**不总是准确**，但确实有助于提醒架构师注意可能的重复领域功能。同样使用**排除文件**减少已知公共代码（不被视为重复领域逻辑）的误报。

```python
# Example 5-5. Pseudocode for finding common source files between components
# Walk the directory structure, creating namespaces for each complete path and a list
# of source file names for each component
LIST component_list = identify_components(root_directory)
LIST source_file_list = get_source_files(root_directory)
MAP component_source_file_map
FOREACH component IN component_list {
  LIST component_source_file_list = get_source_files(component)
  ADD component, component_source_file_list TO component_source_file_map
}
# Locate possible common source file usage across components that are not in
# the exclusion list stored in a datastore
LIST excluded_source_file_list = read_datastore()
LIST common_source_file_list
FOREACH source_file IN source_file_list {
  SET count TO 0
  FOREACH component,component_source_file_list IN component_source_file_map {
    IF source_file IN component_source_file_list {
      ADD 1 TO count
    }
  }
  IF count > 1 AND source_file NOT IN excluded_source_file_list {
    ADD source_file TO common_source_file_list
  }
}
# Send an alert if any source files are used in multiple components
IF common_source_file_list NOT EMPTY {
  send_alert(common_source_file_list)
}
```

##### Sysops Squad Saga: Gathering Common Components（p97）

> [!note] 表 5-4：Sysops Squad 中具有公共领域功能的组件（原书 p97）

| Component | Namespace | Responsibility |
|---|---|---|
| Customer Notification | `ss.customer.notification` | General notification |
| Ticket Notify | `ss.ticket.notify` | Notify that expert is en route |
| Survey Notify | `ss.survey.notify` | Send survey email |

> [!info] 建议复习原书图表：第 98 页 - 图 5-4（Notification functionality is duplicated throughout the application）
> 核心结论：**三个通知组件虽然上下文不同，但都做同一件事 —— 向客户发送信息**，且源码也非常相似。这是"按命名空间名发现公共领域功能"的典型命中。

> [!note] 权衡分析过程（原书 p97–99，本模式最重要的一段）
> **Austen 的担忧**：喜欢单一通知组件的想法，但**担心影响组件之间的整体耦合水平**。
> **Addison 的做法**：分析现有 Sysops Squad 通知组件的**传入（afferent）耦合水平**。
>
> **表 5-5：整合前的耦合分析（CA = 需要该组件的其他组件数 = afferent coupling）**
>
> | Component | CA | Used by |
> |---|---|---|
> | Customer Notification | 2 | Billing Payment, Support Contract |
> | Ticket Notify | 2 | Ticket, Ticket Route |
> | Survey Notify | 1 | Survey |
>
> **表 5-6：整合后的耦合分析**
>
> | Component | CA | Used by |
> |---|---|---|
> | **Notification** | **5** | Billing Payment, Support Contract, Ticket, Ticket Route, Survey |
>
> **关键发现（必考）**：新的整合组件**虽然传入耦合水平相当高（CA=5），但它并没有影响"通知客户"的整体 afferent（传入）耦合水平**。
> 换句话说：**三个独立组件的传入耦合总和是 5，合并后的单一组件也是 5。**

> [!warning] 决策判据（原书 p99）
> **分析整合公共领域功能之后的耦合水平极其重要。**
> - **某些情况下**，把公共领域功能合并到单一整合组件**会提高该组件的传入耦合水平**，从而导致**应用内对单个共享组件产生过多依赖** → 这时不应合并。
> - **本例中**，Addison 与 Austen 对耦合分析感到放心，同意合并通知功能，以**减少代码与功能的重复**。
>
> 结果：创建了单一组件 **`Notification`（`ss.notification`）**，移除了 `ss.customer.notification`、`ss.ticket.notify`、`ss.survey.notify` 三个组件。

> [!info] 建议复习原书图表：第 99 页 - 图 5-5（Notification functionality is consolidated into a new single component called Notification）
> 核心结论：**合并的判据不是"合并后 CA 是否高"，而是"合并后 CA 是否比合并前各组件 CA 之和更高"** —— 若相等或更低，则合并是安全的。

> [!note] 表 5-7：应用本模式后的组件清单（原书 p100–101，节选变化）

| Component | Namespace | Responsibility |
|---|---|---|
| Login | `ss.login` | User and customer login |
| Billing Payment | `ss.billing.payment` | Customer monthly billing |
| Billing History | `ss.billing.history` | Payment history |
| Customer Profile | `ss.customer.profile` | Maintain customer profile |
| Expert Profile | `ss.expert.profile` | Maintain expert profile |
| KB Maint | `ss.kb.maintenance` | Maintain & view knowledge base |
| KB Search | `ss.kb.search` | Search knowledge base |
| **Notification** | **`ss.notification`** | **All customer notification** |
| Reporting Shared | `ss.reporting.shared` | Shared functionality |
| Ticket Reports | `ss.reporting.tickets` | Create ticketing reports |
| Expert Reports | `ss.reporting.experts` | Create expert reports |
| Financial Reports | `ss.reporting.financial` | Create financial reports |
| Ticket | `ss.ticket` | Ticket creation & maintenance |
| Ticket Assign | `ss.ticket.assign` | Assign expert to ticket |
| Ticket Route | `ss.ticket.route` | Send ticket to expert |
| Support Contract | `ss.supportcontract` | Support contract maintenance |
| Survey | `ss.survey` | Send and receive surveys |
| Survey Templates | `ss.survey.templates` | Maintain survey templates |
| User Maintenance | `ss.users` | Maintain internal users |

#### Flatten Components Pattern（p101）

> [!note] 定位（原书 p101）
> 组件通常通过命名空间、包结构或目录结构识别，并通过这些结构内的**类文件（或源码文件）**实现。
> **但是，当组件建立在其他组件之上，那些组件又建立在其他组件之上时，它们开始失去身份，不再符合我们对"组件"的定义。**
> 本模式用于**确保组件不会互相叠建，而是被"压平"并表示为目录结构或命名空间中的叶子节点（leaf nodes）**。

##### Pattern Description（p102）

> [!note] 核心规则（原书 p102）
> **当代表某个组件的命名空间被扩展时（换句话说，命名空间或目录结构上又加了一个节点），先前的命名空间或目录就不再代表一个组件，而是一个 subdomain（子领域）。**
>
> 例：Sysops Squad 的调查功能由两个"组件"表示 —— `Survey`（`ss.survey`）与 `Survey Templates`（`ss.survey.templates`）。
>
> **表 5-8：Survey 组件包含孤儿类，应被压平**
>
> | Component name | Component namespace | Files |
> |---|---|---|
> | → Survey | `ss.survey` | 5 |
> | Survey Templates | `ss.survey.templates` | 7 |
>
> **问题**：虽然从开发者角度看这个结构合理（把模板代码与调查处理分开），但它**造成了一些问题** —— 因为作为组件的 **Survey Templates 会被视为 Survey 组件的一部分**。
> 有人可能想把它当作 Survey 的 subcomponent（子组件），但**当试图从这些组件形成服务时问题就来了**：**两个组件应该都放在一个叫 Survey 的单一服务里，还是 Survey Templates 应该是与 Survey 服务分离的另一个服务？**

> [!note] 本书的解决方式：**三个关键定义（原书 p102–103，必背）**
> | 术语 | 定义 |
> |---|---|
> | **Component（组件）** | **在叶子节点命名空间内分组的一组类**，执行应用中某种特定功能（如支付处理或客户调查功能）。→ **组件 = 命名空间或目录结构的最后一个节点（leaf node）** |
> | **Root namespace（根命名空间）** | **被另一个命名空间节点扩展的命名空间节点**。例：给定 `ss.survey` 与 `ss.survey.templates`，**`ss.survey` 是根命名空间**，因为它被 `.templates` 扩展了。**根命名空间有时也被称为 subdomains（子领域）** |
> | **Orphaned classes（孤儿类）** | **包含在根命名空间内的类**，因此**没有可定义的组件与之关联** |
>
> 于是：`ss.survey.templates` 是组件，而 **`ss.survey` 被视为子领域而非组件**。
> **因为 `ss.survey` 被扩展为包含 `.templates`，它不再被视为组件，因此不应包含任何类文件。**

> [!info] 建议复习原书图表：第 103 页 - 图 5-6（Components, root namespaces, and orphaned classes）
> 图中 C 方框表示该命名空间内包含的源代码；**图（及所有同类图）刻意从下往上画**，以**强调应用中"山丘（hills）"的概念，以及命名空间互相叠加构建的概念**。
> 核心结论：由于 `ss.survey` 与 `ss.ticket` 都被其他命名空间节点扩展，它们是**根命名空间**，其中的类是**孤儿类**；图中**真正的组件只有** `ss.survey.templates`、`ss.login`、`ss.ticket.assign`、`ss.ticket.route`。

> [!note] 两种压平方向（原书 p104–105）
> **方向 A —— 把叶子节点的代码合并回根命名空间（"压下去"）**（图 5-7）：
> 把 `ss.survey.templates` 命名空间内的源码**下移**到 `ss.survey` 命名空间，从而使 **`ss.survey` 成为一个单一组件**（`.survey` 现在成了该命名空间的叶子节点）。
>
> **方向 B —— 把根命名空间里的代码移到新的叶子节点（"抬起来"）**（图 5-8）：
> 对 `ss.survey` 内的源码应用**功能分解或领域驱动设计**，识别其中独立的功能区域，从而形成组件。
> 例：假设 `ss.survey` 内的功能是"**创建并向客户发送问卷**"以及"**处理从客户收到的已完成问卷**" → 可创建两个组件：**`ss.survey.create`**（创建并发送问卷）与 **`ss.survey.process`**（处理收到的问卷）。

> [!note] 关键原则（原书 p104，带边框提示）
> **Regardless of the direction of flattening, make sure source code files reside only in leaf node namespaces or directories so that source code can always be identified within a specific component.**

> [!note] 共享代码造成的孤儿类（原书 p105–106，图 5-9 / 图 5-10）
> 另一种常见场景：**代码被该命名空间内的其他组件共享时**，公共源码可能驻留在根命名空间中。
> 例：调查功能驻留在三个组件（`ss.survey.templates`、`ss.survey.create`、`ss.survey.process`）中，但**公共代码（如 interfaces、abstract classes、common utilities）驻留在根命名空间 `ss.survey`**。
> → **`ss.survey` 中的共享类即便代表共享代码，仍被视为孤儿类**。
> → 应用本模式把**这些共享的孤儿类移到一个名为 `ss.survey.shared` 的新组件**，从而**移除 `ss.survey` 子领域中的所有孤儿类**。

> [!tip] 命名建议与由此产生的两个关键度量（原书 p106，非常实用）
> **把共享代码移到独立组件（叶子节点命名空间）时，挑一个在该领域现有代码库中未被使用的词**，例如 **`.sharedcode`、`.commoncode`** 或类似的唯一名称。
> 这允许架构师生成两类度量：
>
> | 度量 | 用途 | 判据 |
> |---|---|---|
> | **所有以 `.sharedcode` 结尾的命名空间中语句总和占整体源码的百分比** | 判断**拆开单体应用的可行性** | **如果占比达到 45%，那么走向分布式架构很可能会产生过多共享库，最终因共享库依赖而变成维护噩梦** |
> | **以 `.sharedcode`（或任何约定的公共共享命名空间节点）结尾的组件数量** | 让架构师洞察**拆开单体后会产生多少个共享库（JAR、DLL 等）或共享服务** | 数量越多，共享库治理成本越高 |

##### Fitness Functions for Governance（p107）

> [!note] 治理难点
> 应用本模式**涉及相当多的主观性**（例如：应把叶子节点的代码合并到根命名空间，还是把根命名空间的代码移到叶子节点？）。但下面的适应度函数可协助自动化"保持组件扁平（只存在于叶子节点）"的治理。

**适应度函数：No source code should reside in a root namespace**（Example 5-6，p107）

> 用途：定位**孤儿类 —— 驻留在根命名空间中的类**。在单体迁移期间（尤其是迁移过程中对单体做日常维护时）**帮助保持组件扁平**。

```python
# Example 5-6. Pseudocode for finding code in root namespaces
# Walk the directory structure, creating namespaces for each complete path
LIST component_list = identify_components(root_directory)
# Send an alert if a non-leaf node in any component contains source files
FOREACH component IN component_list {
  LIST component_node_list = get_nodes(component)
  FOREACH node IN component_node_list {
    IF contains_code(node) AND NOT last_node(component_node_list) {
      send_alert(component)
    }
  }
}
```

##### Sysops Squad Saga: Flattening Components（p107）

> [!info] 建议复习原书图表：第 107 页 - 图 5-11（The Survey and Ticket components contain orphaned classes and should be flattened）
> 核心结论：**`ss.survey` 与 `ss.ticket` 两个根命名空间都含有孤儿类**，必须压平。

> [!note] 表 5-9：需要压平的 Ticket 与 Survey 组件（原书 p108）

| Component name | Component namespace | Statements | Files |
|---|---|---|---|
| Ticket | `ss.ticket` | 7,009 | 45 |
| Ticket Assign | `ss.ticket.assign` | 7,845 | 14 |
| Ticket Route | `ss.ticket.route` | 1,468 | 4 |
| Survey | `ss.survey` | 2,204 | 5 |
| Survey Templates | `ss.survey.templates` | 1,672 | 7 |

> [!note] Ticket 的处理（选择"抬起来"，原书 p109）
> 两个选项：① 把派单与路由组件的代码**合并进** `ss.ticket`；② 把 `ss.ticket` 中的 45 个类**拆成独立组件**，从而使 `ss.ticket` 成为子领域。
> **决策依据**：咨询开发者 Sydney 后，**基于工单派单功能的复杂性与频繁变更**，决定**保持这些组件独立**，并把 `ss.ticket` 根命名空间中的孤儿代码**移到其他命名空间**，从而形成新组件。
>
> 分析发现：`ss.ticket` 中的 45 个孤儿类实现了以下工单功能：
> 1. **Ticket creation and maintenance**（创建工单、更新工单、取消工单等）
> 2. **Ticket completion logic**（工单完成逻辑）
> 3. **Shared code common to most of the ticketing functionality**（大多数工单功能共用的共享代码）
>
> **表 5-10：原 Ticket 组件被拆成三个新组件（+ 两个已有组件）**
>
> | Component | Namespace | Responsibility |
> |---|---|---|
> | Ticket Shared | `ss.ticket.shared` | Common code and utilities |
> | Ticket Maintenance | `ss.ticket.maintenance` | Add and maintain tickets |
> | Ticket Completion | `ss.ticket.completion` | Complete ticket and initiate survey |
> | Ticket Assign | `ss.ticket.assign` | Assign expert to ticket |
> | Ticket Route | `ss.ticket.route` | Send ticket to expert |

> [!note] Survey 的处理（选择"压下去"，原书 p109）
> 判断依据：**调查功能很少变更，也不过于复杂**。Sydney 询问了最初创建 `ss.survey.templates` 命名空间的开发者 Skyler，发现**没有令人信服的理由把调查模板分到自己的命名空间**（"It just seemed like a good idea at the time"）。
> → 把 `ss.survey.templates` 的 7 个类文件**移入 `ss.survey` 命名空间**，并**移除 `ss.survey.templates` 组件**。

> [!info] 建议复习原书图表：第 110 页 - 图 5-12
> 核心结论：**Survey 组件被压平成单一组件；Ticket 组件被"抬起来"并压平，创造出 Ticket 子领域**。
> 压平后观察：**没有"山丘"（组件叠组件），也没有孤儿类，所有组件都只包含在对应命名空间的叶子节点中。**

> [!warning] 原书笔误（如实标注）
> 表 5-11 中 Survey 组件的 Responsibility 写作 **"Send and seceive surveys"**，其中 **"seceive" 应为 "receive"**。此为原书排版笔误。

> [!note] 表 5-12：应用 Flatten Components 模式后的组件清单（原书 p111）

| Component | Namespace |
|---|---|
| Login | `ss.login` |
| Billing Payment | `ss.billing.payment` |
| Billing History | `ss.billing.history` |
| Customer Profile | `ss.customer.profile` |
| Expert Profile | `ss.expert.profile` |
| KB Maint | `ss.kb.maintenance` |
| KB Search | `ss.kb.search` |
| Notification | `ss.notification` |
| Reporting Shared | `ss.reporting.shared` |
| Ticket Reports | `ss.reporting.tickets` |
| Expert Reports | `ss.reporting.experts` |
| Financial Reports | `ss.reporting.financial` |
| Ticket Shared | `ss.ticket.shared` |
| Ticket Maintenance | `ss.ticket.maintenance` |
| Ticket Completion | `ss.ticket.completion` |
| Ticket Assign | `ss.ticket.assign` |
| Ticket Route | `ss.ticket.route` |
| Support Contract | `ss.supportcontract` |
| Survey | `ss.survey` |
| User Maintenance | `ss.users` |

#### Determine Component Dependencies Pattern（p111）

> [!abstract] 本模式要回答的三个最常见的问题（原书 p111）
> 考虑从单体应用迁移到分布式架构时，最常被问的三个问题：
> 1. **Is it feasible to break apart the existing monolithic application?**（拆开现有单体应用是否可行？）
> 2. **What is the rough overall level of effort for this migration?**（这次迁移大概的整体工作量是多少？）
> 3. **Is this going to require a rewrite of the code or a refactoring of the code?**（这需要重写代码还是重构代码？）

> [!note] 高尔夫球 / 篮球 / 飞机的故事（原书 p111–112，经典）
> 作者之一参与一个大型迁移项目（把复杂单体迁到微服务）。**项目第一天，CIO 只想知道一件事：这次迁移工作量是一颗高尔夫球、一个篮球，还是一架飞机？**
> CIO 坚持说，既然是这种粗粒度估算，回答这个简单问题不该很难。
> → **应用 Determine Component Dependencies 模式快速且轻松地回答了这个问题 —— 不幸是"飞机"，但只是一架小型的 Embraer 190 迁移，而不是大型的 Boeing 787 Dreamliner 迁移。**

##### Pattern Description（p112）

> [!note] 目的
> **分析组件之间的入向与出向依赖（耦合），以确定拆开单体应用后，最终的服务依赖图可能是什么样子。**
> 虽然决定服务正确粒度水平有很多因素（见第 7 章），但**单体应用中的每个组件都是一个潜在的服务候选**（取决于目标分布式架构风格）。因此，**理解组件之间的交互与依赖至关重要**。

> [!warning] 关键限定：组件依赖 ≠ 类依赖
> **本模式关注的是组件依赖，不是组件内部的单个类依赖。**
> **组件依赖的形成：当一个组件（命名空间）中的类与另一个组件（命名空间）中的类交互时。**
>
> 示例（Example 5-7，p112）：假设 `ss.survey` 组件中的 `CustomerSurvey` 类调用 `ss.notification` 组件中的 `CustomerNotification` 类的方法来发送客户问卷：

```
# Example 5-7. Pseudocode showing a dependency between the Survey and Notification components
namespace ss.survey
class CustomerSurvey {
   function createSurvey {
      ...
   }
   function sendSurvey {
      ...
      ss.notification.CustomerNotification.send(customer_id, survey)
   }
}
```

> **依赖关系**：因为 `CustomerSurvey` 使用的 `CustomerNotification` 类**位于 `ss.survey` 命名空间之外** ——
> - **Survey 组件**对 Notification 组件有 **efferent（出向）依赖**；
> - **Notification 组件**对 Survey 组件有 **afferent（入向）依赖**。
>
> **注意：某个组件内部的类可能是一团高度耦合的依赖乱麻，但那在应用本模式时并不重要 —— 重要的只有组件之间的那些依赖。**

> [!note] 三档依赖图与三个问题的答案（原书 p113–115，高频考点）

> [!info] 建议复习原书图表：第 113 页 - 图 5-13（minimal component dependencies → golf ball sizing）
> 图中方框代表**组件（不是类）**，线代表**组件之间的耦合点**。注意**图中组件之间只有一条依赖**，说明**这些组件在功能上彼此独立**，是拆开的好候选。
>
> | 问题 | 答案 |
> |---|---|
> | 拆开是否可行？ | **Yes** |
> | 整体工作量？ | **A golf ball**（相对直接） |
> | 重写还是重构？ | **Refactoring**（把既有代码移入单独部署的服务） |

> [!info] 建议复习原书图表：第 114 页 - 图 5-14（high number of component dependencies → basketball sizing）
> **这张图是大多数业务应用中组件依赖的典型形态。** 特别注意：**图的左侧耦合水平最高，而右侧看起来可行得多。**
>
> | 问题 | 答案 |
> |---|---|
> | 拆开是否可行？ | **Maybe…** |
> | 整体工作量？ | **A basketball**（难得多） |
> | 重写还是重构？ | **Likely a combination of some refactoring and some rewriting**（可能是重构 + 部分重写的组合） |

> [!info] 建议复习原书图表：第 115 页 - 图 5-15（too many component dependencies → airliner sizing）
> 原书原话：**"In this case, the architect should turn around and run in the opposite direction as fast as they can!"**（在这种情况下，架构师应该转身、以最快速度朝反方向跑！）
>
> | 问题 | 答案 |
> |---|---|
> | 拆开是否可行？ | **No** |
> | 整体工作量？ | **An airliner** |
> | 重写还是重构？ | **Total rewrite of the application**（完全重写） |

> [!warning] 核心结论（原书 p115–116，务必记住）
> **再怎么强调这类可视化图的重要性都不为过。本质上，这些图形成一个"雷达"，据此判断敌人（高组件耦合）位于何处；同时也描绘出"如果把这个单体拆成高度分布式架构，最终的服务依赖矩阵会是什么样子"。**
>
> **经验之谈：组件耦合是决定单体迁移工作整体成功（与可行性）的最重要因素之一。**
> 识别并理解组件耦合水平，不仅让架构师**判断迁移的可行性**，还能**预期整体工作量**。
> **不幸的是，我们太常看到团队直接一头扎进把单体拆成微服务，却对单体应用本身长什么样没有任何分析或可视化** —— 毫不意外，这些团队在拆单体时挣扎不已。

> [!note] 耦合度量术语（原书 p116）
> | 缩写 | 全称 | 含义 |
> |---|---|---|
> | **CA** | **Afferent coupling** | **入向（incoming）耦合** —— 大多数工具中记为 CA |
> | **CE** | **Efferent coupling** | **出向（outgoing）耦合** —— 大多数工具中记为 CE |
> | **CT** | **Total coupling** | **总耦合 = afferent + efferent 之和** |
>
> 分析组件间耦合水平时，**两者都要分析**。

> [!note] 依赖重构机会（原书 p116，通过拆分组件降低耦合的经典算术）
> 假设**组件 A 的 afferent 耦合水平为 20**（意味着**有 20 个其他组件依赖 A 的功能**）。
> 这**并不一定意味着这 20 个组件都需要 A 的全部功能**。
> 也许**其中 14 个组件只需要 A 中包含的一小部分功能**。
> → **把组件 A 拆成两个不同的组件**：**A1**（包含较小、被耦合的那部分功能）与 **A2**（包含大部分功能）。
> → 结果：**A2 的 afferent 耦合降到 6**，而 **A1 的 afferent 耦合水平为 14**。

##### Fitness Functions for Governance（p117）

> [!note] 两种自动化治理方式
> 1. **确保没有组件有"过多"依赖**；
> 2. **限制某些组件不得耦合到其他组件**。

**适应度函数 1：No component shall have more than `<some number>` of total dependencies**（Example 5-8，p117）

> 用途：确保任何给定组件的耦合水平**不超过某个阈值**。**该最大阈值应由架构师根据应用内的整体耦合水平与组件数量决定。**
> 告警可让架构师与开发团队讨论耦合的增加，**可能推动"拆分组件以降低耦合"的行动**。
> **该适应度函数也可修改为仅对入向、仅对出向设置阈值告警（或作为独立的适应度函数）。**

```python
# Example 5-8. Pseudocode for limiting the total number of dependencies of any given component
# Walk the directory structure, gathering components and the source code files
# contained within those components
LIST component_list = identify_components(root_directory)
MAP component_source_file_map
FOREACH component IN component_list {
  LIST component_source_file_list = get_source_files(component)
  ADD component, component_source_file_list TO component_source_file_map
}
# Determine how many references exist for each source file and send an alert if
# the total dependency count is greater than 15
FOREACH component,component_source_file_list IN component_source_file_map {
  FOREACH source_file IN component_source_file_list {
    incoming count = used_by_other_components(source_file, component_source_file_map) {
    outgoing_count = uses_other_components(source_file) {
    total_count = incoming count + outgoing count
  }
  IF total_count > 15 {
    send_alert(component, total_count)
  }
}
```

> [!note] 阈值说明（原书 p117）：示例使用**总耦合（入向 + 出向）超过 15** 就告警 —— **对大多数应用而言，15 会被认为相对较高**。

**适应度函数 2：`<some component>` should not have a dependency on `<another component>`**（Example 5-9，p117–118）

> 用途：**限制某些组件不得依赖其他组件**。**大多数情况下，每个依赖限制对应一个适应度函数** —— 如果有 10 个不同的组件限制，就会有 10 个不同的适应度函数。

```java
// Example 5-9. ArchUnit code for governing dependency restrictions between components
public void ticket_maintenance_cannot_access_expert_profile() {
   noClasses().that()
   .resideInAPackage("..ss.ticket.maintenance..")
   .should().accessClassesThat()
   .resideInAPackage("..ss.expert.profile..")
   .check(myClasses);
}
```

##### Sysops Squad Saga: Identifying Component Dependencies（p118）

> [!info] 建议复习原书图表：第 118 页 - 图 5-16（Component dependencies in the Sysops Squad application）
> 初次生成时显示**大量组件间依赖**，Addison 一度有些气馁。
> 核心结论：**第一眼的高耦合未必等于不可拆 —— 要先区分"共享库依赖"与"核心功能依赖"。**

> [!note] 分析方法（原书 p118–119，非常实用）
> 1. 进一步分析后发现：**Notification 组件的依赖最多** —— 这不奇怪，因为**它是共享组件**。
> 2. 同时也看到 **Ticketing 与 Reporting 组件内部有大量依赖**。这两个领域都**有专门的共享代码组件（interfaces、helper classes、entity classes 等）**。
> 3. **关键洞察**：意识到 **ticketing 与 reporting 的共享代码大多只是基于编译的类引用（compile-based class references），很可能会实现为共享库而不是服务** → **把这些组件过滤掉**，以获得应用核心功能之间依赖的更好视图。

> [!info] 建议复习原书图表：第 119 页 - 图 5-17（Component dependencies without shared library dependencies）
> 核心结论：**过滤掉共享组件后，依赖相当少** —— 大多数组件**相对自包含**，Sysops Squad 应用**是拆成分布式架构的良好候选**。

#### Create Component Domains Pattern（p120）

> [!note] 定位（原书 p120）
> 虽然单体应用中识别出的**每个组件都可被视为独立服务的候选**，但**大多数情况下服务与组件之间是一对多关系** —— 即**一个服务可能包含一个或多个组件**。
> 本模式的目的是**把组件逻辑分组**，以便在拆开应用时可以创建**更粗粒度的领域服务**。

##### Pattern Description（p121）

> [!note] 与第 4 章建议的呼应（原书 p121）
> 回顾第 4 章的建议：
> **"When breaking apart monolithic applications, consider first moving to service-based architecture as a stepping-stone to other distributed architectures."**
> **创建组件领域是确定"最终会成为 service-based architecture 中的领域服务"的有效方式。**

> [!note] 组件领域如何在应用中物理体现（原书 p121）
> **组件领域通过组件命名空间（或目录）物理体现。因为命名空间节点本质上是层次化的，它们成为表示功能领域与子领域的极佳方式。**
>
> 图 5-18 的技术说明：命名空间
> `ss.customer.billing.payment.MonthlyBilling`
> - **第二个节点**（`.customer`）→ **领域（domain）**
> - **第三个节点**（`.billing`）→ **该领域下的子领域（subdomain）**
> - **叶子节点**（`.payment`）→ **组件（component）**
> - 末尾的 `.MonthlyBilling` → **Payment 组件内包含的一个类文件**

> [!warning] 为什么需要重构命名空间
> **许多较老的单体应用是在领域驱动设计广泛使用之前实现的，因此在许多情况下需要重构命名空间，以在结构上识别应用内的领域。**
>
> **表 5-13：重构前 Customer 领域相关组件（原书 p121）**
>
> | Component | Namespace |
> |---|---|
> | Billing Payment | `ss.billing.payment` |
> | Billing History | `ss.billing.history` |
> | Customer Profile | `ss.customer.profile` |
> | Support Contract | `ss.supportcontract` |
>
> 注意：**每个组件都与客户功能相关，但对应命名空间并没有反映这种关联。**
>
> **表 5-14：重构后（在命名空间开头加入 `.customer` 节点）**
>
> | Component | Namespace |
> |---|---|
> | Billing Payment | `ss.customer.billing.payment` |
> | Billing History | `ss.customer.billing.history` |
> | Customer Profile | `ss.customer.profile` |
> | Support Contract | `ss.customer.supportcontract` |
>
> 结果：**所有与客户相关的功能（账单、档案维护、支持合同维护）现在都归组在 `.customer` 之下，使每个组件都对齐到该特定领域。**

##### Fitness Functions for Governance（p122）

**适应度函数：All namespaces under `<root namespace node>` should be restricted to `<list of domains>`**（Example 5-10，p122–123）

> 用途：**限制应用内包含的领域**。此适应度函数**有助于防止开发团队无意中创建额外的领域**，并在**任何新命名空间（或目录）被创建于已批准领域清单之外时提醒架构师**。

```java
// Example 5-10. ArchUnit code for governing domains within an application
public void restrict_domains() {
   classes()
     .should().resideInAPackage("..ss.ticket..")
     .orShould().resideInAPackage("..ss.customer..")
     .orShould().resideInAPackage("..ss.admin..")
     .check(myClasses);
}
```

##### Sysops Squad Saga: Creating Component Domains（p123）

> [!note] 五个领域（原书 p123，与产品负责人 Parker 协作识别）
> | 领域 | 命名空间 | 包含的功能 |
> |---|---|---|
> | **Ticketing** | `ss.ticket` | **所有工单相关功能，包括工单处理、客户调查、以及知识库（KB）功能** |
> | **Reporting** | `ss.reporting` | 所有报表功能 |
> | **Customer** | `ss.customer` | 客户档案、账单、支持合同 |
> | **Admin** | `ss.admin` | 用户与 Sysops Squad 专家的维护 |
> | **Shared** | `ss.shared` | 被其他领域使用的登录与通知功能 |

> [!info] 建议复习原书图表：第 124 页 - 图 5-19（The five domains identified within the Sysops Squad application）
> 核心结论：**画领域图、把组件分组这个练习非常重要** —— 它**验证了识别出的领域候选**，也**证明了与业务干系人（如产品负责人或业务应用发起人）协作的必要性**。
> **判据：如果组件对不齐，或者剩下一些"哪儿都不属于"的组件，就需要与 Parker（产品负责人）进行更多协作。**
> Addison 满意的条件：**没有组件被漏掉，且每个领域内的组件之间有良好的内聚性**。

> [!note] 表 5-15：Ticket 领域的组件重构（原书 p124–125）

| Component | Domain | Current namespace | Target namespace |
|---|---|---|---|
| KB Maint | Ticket | `ss.kb.maintenance` | `ss.ticket.kb.maintenance` |
| KB Search | Ticket | `ss.kb.search` | `ss.ticket.kb.search` |
| Ticket Shared | Ticket | `ss.ticket.shared` | Same (no change) |
| Ticket Maintenance | Ticket | `ss.ticket.maintenance` | Same (no change) |
| Ticket Completion | Ticket | `ss.ticket.completion` | Same (no change) |
| Ticket Assign | Ticket | `ss.ticket.assign` | Same (no change) |
| Ticket Route | Ticket | `ss.ticket.route` | Same (no change) |
| Survey | Ticket | `ss.survey` | `ss.ticket.survey` |

> [!note] 表 5-16：Customer 领域的组件重构（原书 p125，同时创建了 Billing 子领域）

| Component | Domain | Current namespace | Target namespace |
|---|---|---|---|
| Billing Payment | Customer | `ss.billing.payment` | `ss.customer.billing.payment` |
| Billing History | Customer | `ss.billing.history` | `ss.customer.billing.history` |
| Customer Profile | Customer | `ss.customer.profile` | Same (no change) |
| Support Contract | Customer | `ss.supportcontract` | `ss.customer.supportcontract` |

> [!note] 表 5-17：Reporting 领域已对齐（原书 p125，无需变更）

| Component | Domain | Current namespace | Target namespace |
|---|---|---|---|
| Reporting Shared | Reporting | `ss.reporting.shared` | Same (no change) |
| Ticket Reports | Reporting | `ss.reporting.tickets` | Same (no change) |
| Expert Reports | Reporting | `ss.reporting.experts` | Same (no change) |
| Financial Reports | Reporting | `ss.reporting.financial` | Same (no change) |

> [!note] 表 5-18：Admin 与 Shared 领域的组件重构（原书 p126）

| Component | Domain | Current namespace | Target namespace |
|---|---|---|---|
| Login | Shared | `ss.login` | `aa.shared.login` |
| Notification | Shared | `ss.notification` | `ss.shared.notification` |
| Expert Profile | Admin | `ss.expert.profile` | `ss.admin.experts` |
| User Maintenance | Admin | `ss.users` | `ss.admin.users` |

> **Addison 还决定把 `ss.expert.profile` 重命名为 `ss.experts`**，以**避免在 Admin 领域下产生一个不必要的 Expert 子领域**。

> [!warning] 原书笔误（如实标注）
> 表 5-18 中 Login 组件的目标命名空间写作 **`aa.shared.login`**，按上下文（同表 Notification 为 `ss.shared.notification`，且 Shared 领域命名空间为 `ss.shared`）应为 **`ss.shared.login`**。`aa.` 系原书排版笔误。

#### Create Domain Services Pattern（p126）

> [!note] 定位（原书 p126）
> **一旦组件被恰当地调整规模、压平、并分组为领域，这些领域就可以被移到单独部署的领域服务中，创造出所谓的 service-based architecture（见附录 A）。**
> **领域服务 = 粗粒度的、单独部署的软件单元，包含某个特定领域（如 Ticketing、Customer、Reporting 等）的全部功能。**

##### Pattern Description（p126）

> [!info] 建议复习原书图表：第 127 页 - 图 5-20（The basic topology for a service-based architecture）
> **最简单形态的 service-based architecture：一个用户界面远程访问粗粒度的领域服务，所有服务共享一个单体数据库。**
> 虽然 service-based architecture 有许多拓扑变体（**拆分用户界面、拆分数据库、增加 API 网关**等），但图中的**基本拓扑是迁移单体应用的良好起点**。
> 核心结论：**UI + 远程粗粒度领域服务 + 共享单体数据库** —— 这是第 2 章定义的具体形态。

> [!note] 为什么要先到 service-based architecture（原书 p127，除第 4 章已列的好处之外的关键理由）
> **先迁移到 service-based architecture，能让架构师和开发团队更多地了解每个领域服务，从而判断它应该被拆成微服务架构中更小的服务，还是保持为更大的领域服务。**
>
> > [!warning] 常见错误
> > **太多团队犯了"起步就过细"的错误**，结果**必须拥抱微服务的一切包袱** ——
> > **数据分解、分布式工作流、分布式事务、运维自动化、容器化等等** ——
> > **而实际上并不需要所有这些细粒度微服务。**

> [!info] 建议复习原书图表：第 128 页 - 图 5-21（Component domains are moved to external domain services）
> 核心结论：**前一模式定义的 Reporting 组件领域被从单体应用中抽取出来，形成自己单独部署的 Reporting 服务。**

> [!warning] 忠告：不要过早应用本模式（原书 p128）
> **在所有组件领域都被识别和重构完成之前，不要应用本模式。**
> 这**有助于减少在移动组件（以及源码）时对每个领域服务所需的修改量**。
>
> 反例：假设 Sysops Squad 中所有工单与知识库功能已被分组并重构成 **Ticket 领域**，并从该领域创建了 **Ticket 服务**。现在假设**客户调查组件（通过 `ss.customer.survey` 命名空间识别）被认定属于 Ticket 领域** —— 由于 Ticket 领域已经迁移完成，**Ticket 服务现在必须被修改以包含 Survey 组件**。
> **更好的做法：先把所有组件对齐并重构成组件领域，然后才开始把这些组件领域迁移到领域服务。**

##### Fitness Functions for Governance（p129）

**适应度函数：All components in `<some domain service>` should start with the same namespace**（Example 5-11，p129）

> 用途：**保持每个领域服务内的组件与该领域对齐** —— **特别是当该领域服务将来会被拆成更小的微服务时**。这类治理**有助于防止领域服务变成它们自己的、无结构的单体服务**。

```java
// Example 5-11. ArchUnit code for governing components within the Ticket domain service
public void restrict_domain_within_ticket_service() {
   classes().should().resideInAPackage("..ss.ticket..")
   .check(myClasses);
}
```

> [!note] 说明：**每个领域服务都应基于其特定领域拥有自己对应的适应度函数。**

##### Sysops Squad Saga: Creating Domain Services（p129）

> [!note] 迁移计划要点（原书 p129）
> Addison 与 Austen 与开发团队紧密合作制定迁移计划，以**分阶段**从组件领域迁移到领域服务。
> 他们意识到这一工作**不仅需要把每个组件领域内的代码从单体中抽取出来、移到新的项目工作区，还需要让用户界面改为远程访问该领域内的功能**。

> [!info] 建议复习原书图表：第 130 页 - 图 5-22（Separately deployed domain services result in a distributed Sysops Squad application）
> 核心结论：**从前一模式（图 5-19）识别出的每个领域区域，现在都成为一个单独部署的服务** —— 团队**逐个组件地迁移**，最终到达 service-based architecture。

#### Summary（p130）

> [!note] 本章收尾（原书 p130）
> **经验之谈："seat-of-the-pants"（凭感觉/拍脑袋）的迁移工作很少产生好结果。**
> **应用这些组件化分解模式，为拆开单体架构提供了一种结构化、受控、增量的方式。**
> **一旦应用了这些模式，团队现在就可以着手：① 分解单体数据（见第 6 章）；② 按需把领域服务拆成更细粒度的微服务（见第 7 章）。**

> [!question] 第 5 章自测
> 1. 六个组件化分解模式的顺序与各自目的？
> 2. 架构故事与用户故事、技术债故事的区别？
> 3. 用什么度量组件规模？为什么不用代码行数？statement 如何界定？
> 4. 组件规模的"健康区间"是什么？percent 阈值怎么随应用规模变化？
> 5. 共享领域功能与共享基础设施功能的区别？各举 3 个例子。
> 6. Sysops Squad 合并通知组件前后的 CA 各是多少？为什么仍然可以合并？
> 7. Component / Root namespace / Orphaned classes 三个定义？两种压平方向？
> 8. `.sharedcode` 占比达到多少时说明拆分会变成噩梦？
> 9. 三档依赖图（golf ball / basketball / airliner）分别对应三个问题的什么答案？
> 10. CA / CE / CT 各是什么？拆分组件降低耦合的算术例子？
> 11. 为什么不要过早创建领域服务？

---

### 第 6 章 Pulling Apart Operational Data（p131）

> [!abstract] 本章主线
> **拆开数据库比拆开应用功能更难** —— 因为数据通常是公司最重要的资产，且**数据往往与应用功能高度耦合**，难以在大型数据模型中识别出定义良好的接缝（seams）。
>
> 本章双线结构：
> 1. **是否该拆**（Data Decomposition Drivers）—— **数据所有权** 视角的**六个拆散力（Data Disintegrators）** vs **两个聚合力（Data Integrators）**。
> 2. **怎么拆**（Decomposing Monolithic Data）—— **五步法**（基于 **data domain** 概念）；以及**怎么选数据库类型**（8 种数据库的 7 维对比）。

> [!note] 关键类比：应用分解 ↔ 数据分解（原书 p131）
> **拆分应用功能的一些技术同样可以应用于拆分数据**：
> | 应用侧概念 | 数据侧对应 |
> |---|---|
> | **components（组件）** | **data domains（数据领域）** |
> | **class files（类文件）** | **database tables（数据库表）** |
> | **类之间的 coupling points** | **数据库工件：foreign keys、views、triggers、stored procedures** |
>
> 架构风格的差异：
> - **微服务**等风格**要求把数据拆开**，以形成定义良好的**限界上下文**（每个服务拥有自己的数据）；
> - **service-based architecture** 等其他分布式架构**允许服务共享单一数据库**。

> [!tip] 人物与立场（原书 p131–132，谈判场景很有代表性）
> - **Addison**（架构师）与 **Devon**（DBA）认为必须拆库；
> - **Dana**（数据架构师，负责所有这些数据库）反对："I see no reason why it should be broken apart. **Unless you can convince me otherwise, I'm not going to budge on this issue.**"
> - Addison 用了关键的**谈判与引导技巧**：先道歉（"我们本该在最初讨论时就让你参与"），再问"**我们怎么做才能让你加入进来、帮我们分解数据库？**"
> - Dana 的回答：**"Convince me that the Sysops Squad database really does need to be broken apart. Provide me with a solid justification."**
> → **这定义了本章的方法论：用 data disintegrators 提供"拆"的正当理由，用 data integrators 提供"不拆"的正当理由，在两者之间求平衡并分析权衡。**

#### Data Decomposition Drivers（p132）

> [!info] 建议复习原书图表：第 132 页 - 图 6-1（Under what circumstances should a monolithic database be decomposed?）
> 核心结论：**架构师通过理解并分析 data disintegrators（支持拆数据的驱动力）与 data integrators（支持把数据合在一起的驱动力）来论证数据分解工作**；**在这两种驱动力之间求平衡、并分析各自的权衡，是把数据粒度做对的关键。**

##### Data Disintegrators（p133）

> [!note] 六个数据拆散力（原书 p133，必背）
> 回答的问题是：**"when should I consider breaking apart my data?"（我什么时候该考虑拆开我的数据？）**
>
> | # | 拆散力 | 判别问题 |
> |---|---|---|
> | 1 | **Change control（变更控制）** | **一次数据库表变更会影响到多少个服务？** |
> | 2 | **Connection management（连接管理）** | **我的数据库能否处理来自多个分布式服务所需的连接？** |
> | 3 | **Scalability（可伸缩性）** | **数据库能否伸缩以满足访问它的服务的需求？** |
> | 4 | **Fault tolerance（容错）** | **一次数据库崩溃或维护停机将影响到多少个服务？** |
> | 5 | **Architectural quanta（架构量子）** | **单一共享数据库是否正把我逼进一个不受欢迎的单一架构量子？** |
> | 6 | **Database type optimization（数据库类型优化）** | **我能否通过使用多种数据库类型来优化我的数据？** |

**1）Change control（p134）**

> [!note] 核心考点：破坏性变更 vs 非破坏性变更
> | 变更类型 | 例子 | 影响 |
> |---|---|---|
> | **Breaking changes（破坏性变更）** | **删除表或列、更改表/列名、甚至更改列类型** | **会破坏访问这些表的相应 SQL，进而破坏使用这些表的相应服务** |
> | **非破坏性变更** | **添加表或列** | **一般不影响既有查询或写入** |
>
> **变更控制在关系型数据库中受影响最大**，但**其他数据库类型也会产生变更控制问题**（见"Selecting a Database Type"，p161）。

> [!info] 建议复习原书图表：第 134 页 - 图 6-2（Services impacted by the database change must be deployed together with the database）
> 核心结论：**发生破坏性变更时，多个服务必须与数据库变更一起被更新、测试与部署**。随着**共享同一数据库**的**单独部署服务数量增加**，这种协调**很快变得既困难又易错**。
> 原书夸张的说法：**"Imagine trying to coordinate 42 separately deployed services for a single breaking database change!"**

> [!info] 建议复习原书图表：第 134–135 页 - 图 6-3（Services impacted by a database change but forgotten will continue to fail until redeployed）
> 核心结论（**真正的危险**）：**共享数据库变更的真正危险在于"忘记"那些访问刚被修改表的服务** —— 这些服务**在生产中会变成不可运行（nonoperational）状态，直到它们被更改、测试并重新部署**。
> 在 400 个服务共享同一个高可用集群关系型数据库的微服务生态里，靠**勤奋的影响分析 + 激进的回归测试**来缓解这个问题，几乎变成"令人头脑麻木的练习，通常会导致某种程度的疯狂"。

> [!note] 解法：限界上下文（原书 p135–137）
> **把数据库拆成定义良好的限界上下文，能显著帮助控制破坏性数据库变更。**
> **Bounded context 概念来自 Eric Evans 的开创性著作《Domain-Driven Design》(Addison-Wesley)**，它描述**源代码、业务逻辑、数据结构与数据全部被绑定在一起 —— 被封装 —— 在一个特定上下文内**。
>
> **"own"（拥有）的精确含义（原书 p135，必考）**：
> **限界上下文通常围绕服务以及该服务所"拥有"的数据形成。所谓"拥有"，我们指的是向数据库写入的服务（而不是对数据只有只读访问的服务）。**
> 分布式**数据所有权**在第 9 章更详细地讨论。

> [!info] 建议复习原书图表：第 136 页 - 图 6-4（Database changes are isolated to only those services within the associated bounded context）
> 核心结论：**围绕服务及其对应数据形成结构良好的限界上下文，有助于控制变更，因为变更被隔离到该限界上下文内的那些服务**。
> **图中关键场景**：Service C 需要访问 Database D 中的一些数据，而 Database D 与 Service D 处于同一个限界上下文内。**由于 Database D 在不同的限界上下文中，Service C 不能直接访问这些数据** —— 这不仅**违反限界上下文规则**，还**会在变更控制方面造成一团糟**。因此 **Service C 必须向 Service D 索取数据**。（服务访问"自己不拥有的数据"同时维持限界上下文的多种技术，在第 10 章详细讨论。）

> [!info] 建议复习原书图表：第 137 页 - 图 6-5（The contract from a service call abstracts the caller from the underlying database schema）
> **核心结论（本章最重要的机制之一）：数据库抽象（database abstraction）。**
> **限界上下文的优势在于：发送给 Service C 的数据可以是与 Database D 的 schema 不同的另一份契约。** 这意味着 **Database D 中某张表的破坏性变更只影响 Service D，而不必然影响发送给 Service C 的数据契约** —— 换句话说，**Service C 被从 Database D 的实际 schema 结构中抽象出来了**。

> [!note] 抽象机制的完整示例（原书 p137–138，代码原样保留）
> 假设 Database D 有一张 `Wishlist` 表：

```sql
CREATE TABLE Wishlist
(
CUSTOMER_ID VARCHAR(10),
ITEM_ID VARCHAR(20),
QUANTITY INT,
EXPIRATION_DT DATE
);
```

> Service D 响应 Service C 请求愿望清单条目时发送的对应 JSON 契约：

```json
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "properties": {
    "cust_id": {"type": "string"},
    "item_id": {"type": "string"},
    "qty": {"type": "number"},
    "exp_dt": {"type": "number"}
  },
}
```

> **注意差异**：JSON schema 中的过期数据字段命名为 **`exp_dt`**（与数据库列名 `EXPIRATION_DT` 不同），且类型指定为 **number**（一个 long 值，表示 **epoch time —— 自 1970 年 1 月 1 日午夜起的毫秒数**），而在数据库中它被表示为 **DATE 字段**。
> **因此，数据库中的任何列名变更或列类型变更都不再影响 Service C**，因为有独立的 JSON 契约。

```sql
-- 假设业务决定愿望清单条目不再过期，需要变更表结构：
ALTER TABLE Wishlist
DROP COLUMN EXPIRATION_DT;
```

> **Service D 必须被修改以适应这个变更**（因为它与数据库处于同一限界上下文内），**但对应契约不必同时变更**。
> **在契约最终被更改之前，Service D 可以：① 指定一个很远未来的日期；或 ② 把值设为 0 表示该条目不会过期。**
> **底线是：由于限界上下文的存在，Service C 被从 Database D 的破坏性变更中抽象出来了。**

**2）Connection management（p138）**

> [!note] 核心考点
> **建立到数据库的连接是一项昂贵的操作。数据库连接池常被用来① 提升性能，② 限制应用允许使用的并发连接数。**
> - **单体应用中**：连接池通常**由应用（或应用服务器）拥有**。
> - **分布式架构中**：**每个服务 —— 更确切地说，每个服务实例 —— 通常都有自己的连接池**。

> [!info] 建议复习原书图表：第 138 页 - 图 6-6（Database connections can quickly get saturated with multiple service instances）
> 核心结论：**当多个服务共享同一个数据库时，连接数会很快饱和，特别是随着服务数或服务实例数的增加。**

> [!warning] 诊断信号（原书 p139，实用）
> **频繁的连接等待（connection waits —— 等待连接变为可用所花的时间）通常是"已达到最大数据库连接数"的第一个信号。**
> **由于连接等待也可能表现为请求超时（request time-outs）或跳闸的断路器（tripped circuit breakers），我们建议：在使用共享数据库且这些情况频繁发生时，首先去查连接等待。**

> [!note] 连接数爆炸的算术（原书 p139，必考）
> | 项 | 值 |
> |---|---|
> | 原单体应用连接数 | **200 connections** |
> | 拆分后的服务数 | **50 services** |
> | 每服务的连接数 | **10** |
> | 每服务最小实例数 | **2** |
> | **总服务连接数** | **1,000** |
>
> **注意：同一应用上下文内的数据库连接数从 200 增长到 1,000 —— 而且服务还没开始伸缩！**
> **假设其中一半服务平均伸缩到各 5 个实例，数据库连接数会迅速增长到 1,700。**

> [!note] 治理手段：连接配额（connection quota，原书 p139–141）
> **如果没有某种连接策略或治理计划，服务会试图使用尽可能多的连接，频繁地让其他服务得不到急需的连接。**
> **一种有效方法是给每个服务分配一个 connection quota（连接配额），用以治理可用数据库连接在各服务之间的分配。连接配额指定一个服务被允许使用或在其连接池中提供的最大数据库连接数。**
> **如果某服务达到其配额内的最大连接数，它必须等待它正在使用的某个连接变为可用。**
>
> **两种实现方式：**
> | 方式 | 做法 | 优点 | 缺点 |
> |---|---|---|---|
> | **Even distribution（均匀分配）** | 给每个服务**分配相同的连接配额** | **简单**；**通常在首次部署服务时使用**，此时还不知道每个服务在正常与峰值运行时需要多少连接 | **不太高效** —— 有些服务需要更多连接，而另一些服务持有的连接可能闲置不用 |
> | **Variable distribution（按需分配）** | **根据每个服务的功能与伸缩需求**分配不同的连接配额 | **高效得多** —— 优化可用数据库连接在各分布式服务间的使用，确保需要更多连接的服务有连接可用 | **更复杂**：**需要了解每个服务的功能性质与伸缩需求** |
>
> **作者推荐做法**：
> 1. **从 even distribution 起步**；
> 2. **创建适应度函数来度量每个服务的并发连接使用量**；
> 3. **把连接配额值保存在外部配置服务器（或服务）中**，以便可以**手动或通过简单的机器学习算法**轻松调整。
> → 这**不仅有助于缓解连接饱和风险，还能在各分布式服务之间恰当地平衡可用数据库连接，确保没有闲置连接被浪费**。

> [!note] 表 6-1：均匀分配的连接配额（假设数据库最大支持 100 个并发连接）（原书 p140）
>
> | Service | Quota | Max used | Waits |
> |---|---|---|---|
> | A | 20 | 5 | No |
> | → B | 20 | 20 | **Yes** |
> | C | 20 | 15 | No |
> | → D | 20 | 20 | **Yes** |
> | E | 20 | 14 | No |
>
> **调优动作 1**：Service A 远低于配额，从 A 挪 5 个连接到 B、5 个到 D → 表 6-2（p141）：
>
> | Service | Quota | Max used | Waits |
> |---|---|---|---|
> | A | 10 | 5 | No |
> | → B | 25 | 25 | **Yes** |
> | C | 20 | 15 | No |
> | D | 25 | 25 | No |
> | E | 20 | 14 | No |
>
> **调优动作 2**：B 仍在等待 → 再从 A 和 E 各拿 2 个 → 表 6-3（p141，**无连接等待**）：
>
> | Service | Quota | Max used | Waits |
> |---|---|---|---|
> | A | 8 | 5 | No |
> | B | 29 | 27 | No |
> | C | 20 | 15 | No |
> | D | 25 | 25 | No |
> | E | 18 | 14 | No |
>
> **这类分析可源自持续运行的适应度函数（从各服务收集流式指标数据）**，还可用于判断：**已使用的最大连接数距可用最大连接数有多近**，以及**每个服务在配额与已用最大连接数方面还有多少缓冲**。

**3）Scalability（p141）**

> [!info] 建议复习原书图表：第 142 页 - 图 6-7（The database must also scale when services scale）
> 核心结论：**服务可伸缩性会给数据库带来巨大压力** —— 不仅是连接方面，还有**吞吐量（throughput）与数据库容量（capacity）方面**。**为了让分布式系统能伸缩，系统的所有部分都必须能伸缩 —— 包括数据库。**
>
> 可伸缩性判据：**数据库连接、容量、吞吐量与性能，都是判断共享数据库能否满足分布式架构中多个服务需求的因素。**

> [!note] 表 6-4：服务伸缩后，连接配额失效（原书 p142，必考）
>
> | Service | Quota | Max used | Instances | Total used |
> |---|---|---|---|---|
> | A | 8 | 5 | 2 | 10 |
> | B | 29 | 27 | 3 | 81 |
> | C | 20 | 15 | 3 | 45 |
> | D | 25 | 25 | 2 | 50 |
> | E | 18 | 14 | 4 | 56 |
> | **TOTAL** | **100** | **86** | **14** | **242** |
>
> **结论：即使连接配额被分配得刚好匹配可用的 100 个数据库连接，一旦服务开始伸缩，配额就不再有效 —— 因为已使用的连接总数增加到 242，比数据库可用连接多出 142 个。**
> **这很可能导致连接等待，进而导致整体性能下降与请求超时。**

> [!info] 建议复习原书图表：第 143 页 - 图 6-8（Breaking apart the database provides better database scalability）
> 核心结论：**把数据拆成独立的数据领域、甚至 database-per-service，每个数据库需要的连接更少，因此在服务伸缩时提供更好的数据库可伸缩性与性能。**
> 除连接外，**拆库还能降低每个数据库上的负载，从而也改善整体性能与可伸缩性。**

**4）Fault tolerance（p143）**

> [!note] 定义（本章语境）
> **容错 = 当一个服务或数据库失败时，系统某些部分能够不受中断地继续工作的能力。**

> [!info] 建议复习原书图表：第 144 页 - 图 6-9（If the database goes down, all services become nonoperational）
> 核心结论：**当多个服务共享同一数据库时，整体系统容错性变差，因为数据库成了单点故障（SPOF, single point of failure）** —— 数据库一挂，**所有服务都变成不可运行**。

> [!info] 建议复习原书图表：第 144 页 - 图 6-10（Breaking apart the database achieves better fault tolerance）
> 核心结论：**拆开数据可以消除系统中的单点故障，确保数据库崩溃时系统某些部分仍可运行。**
> 图中：**如果 Database B 挂了，只有 Service B 与 Service C 受影响并变为不可运行，而其他服务继续不受中断地运行。**

**5）Architectural quantum（p144）**

> [!note] 核心考点：数据库是架构量子的一部分
> 回顾第 2 章：**架构量子 = 一个可独立部署的工件，具有高功能内聚、高静态耦合与同步动态耦合。**
> **架构量子为"何时该拆库"提供指导，因此它是另一个数据拆散力。**

> [!info] 建议复习原书图表：第 145 页 - 图 6-11（The database is part of the architectural quantum）与第 146 页 - 图 6-12（Breaking up the database forms two architectural quanta）
> 核心结论：
> - **图 6-11**：尽管 Service A 与 Service B 被分组在一起且与其他服务需要不同的架构特性，**但因为单一共享数据库，它们不能形成一个独立的量子** —— 于是**全部五个服务连同数据库形成一个单一的架构量子**。
> - **图 6-12**：**由于数据库被拆开，Service A 与 Service B 连同对应数据，现在成为与 C、D、E 所形成的量子相分离的独立量子**。
> - **机制**：**因为数据库被包含在架构量子定义的"功能内聚"部分中，所以必须拆开数据，使每个结果部分可以处于自己的量子中。**

**6）Database type optimization（p146）**

> [!note] 核心考点
> **并非所有数据都被同等对待。使用单体数据库时，所有数据都必须遵循该数据库类型，因此对某些类型的数据会产生潜在的次优（sub-optimal）解决方案。**
> **拆开单体数据允许架构师把某些数据移到更优的数据库类型。**
>
> 例：假设一个单体关系型数据库存储了应用相关的事务数据，**其中包含以 key-value 对形式存在的参考数据（如 country codes、product codes、warehouse codes 等）**。
> **这类数据在关系型数据库中难以管理，因为数据本质上不是关系型的，而是 key-value 的。因此，key-value 数据库会比关系型数据库产生更优的解决方案。**

##### Data Integrators（p146）

> [!note] 核心考点：两个数据聚合力
> **数据聚合力做的与拆散力完全相反。** 它们回答的问题是：**"when should I consider putting data back together?"（我什么时候该考虑把数据重新合起来？）**
> **聚合力与拆散力一起，为"何时拆数据、何时不拆"的分析提供平衡与权衡。**
>
> | # | 聚合力 | 判别问题 |
> |---|---|---|
> | 1 | **Data relationships（数据关系）** | **是否存在 foreign keys、triggers 或 views 在表之间形成紧密关系？** |
> | 2 | **Database transactions（数据库事务）** | **是否需要单一事务工作单元来确保数据完整性与一致性？** |

**1）Data relationships（p147）**

> [!note] 核心考点
> **与架构中的组件一样，数据库表也可以被耦合 —— 在关系型数据库中尤其如此。像 foreign keys、triggers、views 和 stored procedures 这样的工件把表绑在一起，使数据难以被拆开。**

> [!info] 建议复习原书图表：第 147 页 - 图 6-13（Foreign keys (FK), triggers, and views create tightly coupled relationships between data）
> 核心结论：想象你走到 DBA 或数据架构师面前说，**因为数据库必须被拆开以支撑微服务生态中紧密形成的限界上下文，数据库里的每一个外键和视图都需要被移除** —— **这不是一个现实的（甚至可行的）场景，但这恰恰是支撑 database-per-service 模式所必须发生的事。**

> [!info] 建议复习原书图表：第 148 页 - 图 6-14（Data artifacts must be removed when breaking apart data）
> 核心结论：**把数据移到另一个 schema 或数据库以形成限界上下文时，这些工件（FK、view 等）必须被移除。**
> - **Service A 中各表之间的外键关系可以被保留**（因为数据在同一个限界上下文、schema 或数据库中）；
> - **Service B 与 Service C 中各表之间的外键必须被移除**（以及 Service C 中使用的那个 view），因为**那些表关联到不同的数据库或 schema**。

> [!note] 权衡分析实例（原书 p148，必考的"拆散力 vs 聚合力"对照问法）
> | 拆散力（支持拆） | 聚合力（支持合） | 要回答的问题 |
> |---|---|---|
> | change control | 保留表之间的**外键关系** | **变更控制是否比保留外键关系更重要？** |
> | fault tolerance | 保留表之间的**物化视图** | **容错是否比保留物化视图更重要？** |
>
> **识别"什么更重要"有助于做出决策：数据是否应该被拆开，以及最终的 schema 粒度应该是多少。**

**2）Database transactions（p148）**

> [!info] 建议复习原书图表：第 149 页 - 图 6-15（A single transactional unit of work exists when the data is together）
> 核心结论：**当单个服务对同一数据库或 schema 中的多个表执行多次数据库写操作时，这些更新可以在一个 ACID（Atomicity, Consistency, Isolation, Durability）事务内完成，并作为单一工作单元被提交或回滚。**

> [!info] 建议复习原书图表：第 149 页 - 图 6-16（Single unit of work transactions don't exist when data is broken apart）
> 核心结论：**当数据被拆成独立的 schema 或数据库时，由于服务之间的远程调用，单一事务工作单元不再存在。这意味着一次 insert 或 update 可能在一个表中被提交，却因错误条件在另一个表中没有被提交，从而导致数据一致性与完整性问题。**
>
> **分布式事务管理与事务 saga 的细节在第 12 章深入**；这里要强调的是：**数据库事务是另一个数据聚合力，在考虑拆库时必须纳入考量。**

#### Sysops Squad Saga: Justifying Database Decomposition（p150）

> [!note] 三条被 Dana 接受的论证（原书 p150–151，可作为说服数据库团队的模板）
> | 论证 | 证据 | 对应驱动力 |
> |---|---|---|
> | 1. **报表与工单争抢数据库** | 日志持续显示：**每当运营报表运行时，应用中的工单功能就冻结**。进一步分析：有些查询必须被包装在线程里；**工单功能的查询因报表查询运行时的 wait state 而超时**；**报表部分用并行线程并发查询较复杂报表的各个部分，实质上占用了全部数据库连接** | **Connection management + Scalability** |
> | 2. **连接数根本不够** | Devon 展示了最终计划的分布式应用中**预估的服务数量**与**每个服务随应用伸缩的实例数**。Dana 补充说明：**连接池包含在每个独立的服务实例中，而不像当前迁移阶段那样由应用服务器拥有连接池**。结论：**按这些预估，我们将需要额外 2,000 个数据库连接来提供处理工单负载所需的可伸缩性，而单一数据库根本没有这么多** | **Connection management + Scalability**（数字由 Addison 与 Devon 基于 **HTTP 流量量**以及 **Parker 提供的预估增长率**分析得出） |
> | 3. **单点故障** | 拆开服务已提供一定程度的容错，**但如果单体数据库因维护或服务器崩溃而宕机，所有服务都会变成不可运行**。拆库可以**通过为数据创建领域竖井（domain silos）提供更好的容错** —— 例：**如果 survey 数据库挂了，工单功能仍可用** | **Fault tolerance + Architectural quantum** |
>
> **Addison 的量子表述**：**"由于数据库是系统静态耦合的一部分，拆开它会让核心工单功能变得独立，不会同步依赖于系统的其他部分。"**

> [!note] Dana 认可的关键前提（原书 p151，容易被忽略）
> Dana 特别欣赏的一点是：**"you've already thought about not having services connect to multiple databases or schemas. As you know, in my book that's a no-go."**
> （你们已经考虑过**不让服务连接到多个数据库或 schema** —— 你知道的，在我这里那是绝对不行的。）
> → **这是后续"数据主权（data sovereignty per service）"目标的雏形。**

> [!note] Dana 的反驳与转折（原书 p151）
> Dana 仍质疑可行性：**"Do you realize how many foreign keys and views there are in that database? There's no way you're going to be able remove all of those things."**
> Devon 的回答：**"We don't necessarily have to remove all of those artifacts. That's where data domains and the five-step process come into play."**
> → 引出下一节。

#### Decomposing Monolithic Data（p151）

> [!abstract] 五步法总览
> **拆开单体数据库很难，需要架构师与数据库团队紧密协作才能安全有效地拆开数据。**
> 一种特别有效的技术是利用所谓的**五步法（five-step process）** —— 这是一个**演进式、迭代式**的过程，**利用 data domain（数据领域）概念作为载体，把数据有条不紊地迁移到独立 schema，进而迁移到不同的物理数据库**。

> [!info] 建议复习原书图表：第 151 页 - 图 6-17（Five-step process for decomposing a monolithic database）
> 核心结论：**五步 = ① 分析数据库并创建数据领域 → ② 把表分配到数据领域（schema）→ ③ 分离到数据领域的数据库连接 → ④ 把 schema 移到独立的数据库服务器 → ⑤ 切换到独立数据库服务器。**

> [!note] Data domain 的定义（原书 p152，必背）
> **A data domain is a collection of coupled database artifacts — tables, views, foreign keys, and triggers — that are all related to a particular domain and frequently used together within a limited functional scope.**
> （数据领域是一组耦合的数据库工件 —— 表、视图、外键和触发器 —— 它们**全部与某个特定领域相关，并且经常在一个有限的功能范围内被一起使用**。）

> [!note] 表 6-5：Sysops Squad 数据库表 → 数据领域分配（原书 p152）
>
> | Table | Proposed data domains |
> |---|---|
> | `customer` | **Customer** |
> | `customer_notification` | **Customer** |
> | `survey` | **Survey** |
> | `question` | **Survey** |
> | `survey_administered` | **Survey** |
> | `survey_question` | **Survey** |
> | `survey_response` | **Survey** |
> | `billing` | **Payment** |
> | `contract` | **Payment** |
> | `payment_method` | **Payment** |
> | `payment` | **Payment** |
> | `sysops_user` | **Profile** |
> | `profile` | **Profile** |
> | `expert_profile` | **Profile** |
> | `expertise` | **Profile** |
> | `location` | **Profile** |
> | `article` | **Knowledge Base** |
> | `tag` | **Knowledge Base** |
> | `keyword` | **Knowledge Base** |
> | `article_tag` | **Knowledge Base** |
> | `article_keyword` | **Knowledge Base** |
> | `ticket` | **Ticketing** |
> | `ticket_type` | **Ticketing** |
> | `ticket_history` | **Ticketing** |
>
> **共六个数据领域：Customer、Survey、Payment、Profile、Knowledge base、Ticketing。**
>
> **注意**：此处表名用的是小写形式（`customer`、`billing`…），而第 1 章表 1-2 用的是 `Customer`、`Billing` 等大写形式 —— **同一批表的两种书写形式，复习时按语义对应即可。**

> [!info] 建议复习原书图表：第 153 页 - 图 6-18（Database objects in a hexagon belong in a data domain）
> **足球类比**：**把数据库想象成一个足球，每个白色六边形代表一个独立的数据领域。** 每个白色六边形包含**一组领域相关的表**，以及**所有耦合工件（外键、视图、存储过程等）**。
> 核心结论：
> - **实线 = 自包含于该数据领域内的依赖（可以保留）**；
> - **虚线 = 跨越数据领域的依赖（当数据领域被抽取到独立 schema 时必须被移除）**。
> - 这种可视化方式让架构师与数据库团队**清楚看到数据领域边界，以及需要被打破的跨域依赖**。

> [!note] 抽取数据领域时必须移除的东西（原书 p154）
> **抽取一个数据领域时，这些跨域依赖必须被移除。这意味着移除数据领域之间的：**
> - **foreign-key constraints（外键约束）**
> - **views（视图）**
> - **triggers（触发器）**
> - **functions（函数）**
> - **stored procedures（存储过程）**
>
> **数据库团队可利用《Refactoring Databases: Evolutionary Database Design》(Addison-Wesley, Scott Ambler & Pramod Sadalage) 中的重构模式，安全地、迭代地移除这些数据依赖。**

> [!note] 移除跨域引用的完整示例（原书 p154–155，代码原样保留）
> 场景：创建一个代表 **Payment** 的数据领域。由于 **`customer` 表与 `v_customer_contract` 属于不同的数据领域**，`customer` 表必须从 Payment 领域中的视图里被移除。

```sql
-- Example 6-1. Database view to get open tickets for customer with cross-domain joins
CREATE VIEW [payment].[v_customer_contract]
  AS
SELECT
    customer.customer_id, customer.customer_name,
    contract.contract_start_date, contract.contract_duration,
    billing.billing_date, billing.billing_amount
FROM payment.contract AS contract
INNER JOIN customer.customer AS customer
    ON ( contract.customer_id = customer.customer_id )
INNER JOIN payment.billing AS billing
    ON ( contract.contract_id = billing.contract_id )
WHERE contract.auto_renewal = 0
```

```sql
-- Example 6-2. Database view to get open tickets in ticket domain for a given customer
CREATE VIEW [payment].[v_customer_contract]
  AS
SELECT
    billing.customer_id, contract.contract_start_date,
    contract.contract_duration, billing.billing_date,
    billing.billing_amount
FROM payment.contract AS contract
INNER JOIN payment.billing AS billing
    ON ( contract.contract_id = billing.contract_id )
WHERE contract.auto_renewal = 0
```

> **注意更新后的视图（Example 6-2）中，`customer` 与 `payment` 表之间的 join 被移除了，客户名那一列（`customer.customer_name`）也被移除了。**

> [!warning] 后果（原书 p155）
> **数据领域的限界上下文规则与单张表的规则完全一样 —— 一个服务不能与多个数据领域对话。**
> **因此，通过从这个视图中移除该表，Payment 服务现在必须调用 Customer 服务来获取它原先从视图中拿到的客户名。**

##### Step 1: Analyze Database and Create Data Domains（p156）

> [!info] 建议复习原书图表：第 156 页 - 图 6-20（Multiple services use the same database, accessing all the tables necessary）
> 核心结论：**所有服务都可以访问数据库中的所有数据** —— 这种实践被称为 **shared database integration style**（由 Gregor Hohpe 与 Bobby Woolf 在《Enterprise Integration Patterns: Designing, Building, and Deploying Messaging Solutions》(Addison-Wesley) 中描述），它**在数据与访问这些数据的服务之间造成紧耦合**，使变更管理非常困难。

> [!note] 第一步做法
> **拆库的第一步是识别数据库内的特定领域分组。** 例：如表 6-5 所示，把相关的表分组在一起，以帮助识别可能的数据领域。

##### Step 2: Assign Tables to Data Domains（p156）

> [!note] 核心考点：schema 的定义
> **下一步是沿着特定限界上下文对表进行分组，把属于某个特定数据领域的表分配到它们自己的 schema 中。**
> **schema 是数据库服务器中的一个逻辑构造（logical construct），包含表、视图、函数等对象。**
> - **在某些数据库服务器中（如 Oracle），schema 与 user 是同一个东西**；
> - **在其他数据库中（如 SQL Server），schema 是数据库对象的逻辑空间，用户拥有对这些 schema 的访问权限。**

> [!info] 建议复习原书图表：第 157 页 - 图 6-21（Services use the primary schema according to their data domain needs）
> 核心结论：**为每个数据领域创建 schema，并把表移到它们所属的 schema。** 服务按其数据领域需要使用 primary schema。
>
> **重要例外**：**当属于不同数据领域的表彼此紧耦合、互相关联时，数据领域必须被合并**，从而创造**一个更宽的限界上下文，其中多个服务共同拥有某个特定数据领域**。**合并数据领域在第 9 章更详细地讨论。**

> [!note] Data Domain vs Database Schema（原书 p157，必考区分）
> | 概念 | 性质 | 关系 |
> |---|---|
> | **Data domain** | **架构概念** | 与 schema 的关系**通常是一对一** |
> | **Schema** | **数据库构造**，承载属于某个特定数据领域的数据库对象 | **数据领域可以被映射到一个或多个 schema**，特别是**在因紧耦合数据关系而合并数据领域时** |
>
> **本书中我们将把 data domain 与 schema 视为同义，并交替使用这两个术语。**

> [!note] 移动表的两种方式（原书 p157–158）
> **方式 1：直接转移 schema**

```sql
ALTER SCHEMA payment TRANSFER sysops.billing;
```

> **方式 2：创建同义词（synonyms）**
> **数据库团队可以为不属于其 schema 的表创建同义词。同义词是数据库构造，类似于 symlink（符号链接），为另一个数据库对象提供一个替代名称，该对象可以存在于相同或不同的 schema 或服务器中。**
> **同义词的思想是消除跨 schema 查询，但访问它们需要读或写权限。**

```sql
-- 原始的跨域查询
SELECT
    history.ticket_id, history.notes, agent.name
FROM ticket.ticket_history AS history
INNER JOIN profile.sysops_user AS agent
    ON ( history.assigned_to_sysops_user_id = agent.sysops_user_id )
```

```sql
-- 在 ticketing schema 中为 profile.sysops_user 表创建同义词
CREATE SYNONYM ticketing.sysops_user
FOR profile.sysops_user;
GO
```

```sql
-- 结果：查询可以利用同义词 sysops_user 而不是跨域表
SELECT
    history.ticket_id, history.notes, agent.name
FROM ticket.ticket_history AS history
INNER JOIN ticket.sysops_user AS agent
    ON ( history.assigned_to_sysops_user_id = agent.sysops_user_id )
```

> [!warning] 同义词的本质（原书 p158，易错点）
> **不幸的是，用这种方式为跨 schema 访问的表创建同义词，等于给应用开发者提供了耦合点。要形成恰当的数据领域，这些耦合点必须在以后某个时间被拆开，从而把集成点从数据库层移到应用层。**
> **虽然同义词并没有真正消除跨 schema 查询，但它们确实让依赖检查与代码分析变得更容易，从而在以后更容易拆分这些依赖。**

##### Step 3: Separate Database Connections to Data Domains（p158）

> [!info] 建议复习原书图表：第 159 页 - 图 6-22（Move the cross-schema object access to the services, away from direct cross-schema access）
> 核心结论：**每个服务内的数据库连接逻辑被重构，以确保服务连接到特定 schema，并且只对其数据领域所属的表拥有读写访问权限。**
> **这是最困难的一步，因为所有跨 schema 访问都必须在服务层面被解决。**
> 图中：**Service C 与 Service D 通信，而不是与 SchemaD 通信。不存在跨 schema 访问；第 2 步中创建的所有同义词都被移除。**

> [!note] 关键原则（原书 p159，带边框提示）
> **When data from other domains is needed, do not reach into their databases. Instead, access it using the service that owns the data domain.**

> [!note] 完成本步达到的状态：Data sovereignty per service（原书 p159）
> **完成这一步后，数据库处于"每个服务的数据主权（data sovereignty per service）"状态 —— 即每个服务拥有自己的数据。**
> **Data sovereignty per service 是分布式架构的 nirvana state（理想境地）。**
>
> **利弊（必记）：**
> | 类别 | 条目 |
> |---|---|
> | **Benefits** | ① **团队可以变更数据库 schema 而不必担心影响其他领域的变更**；② **每个服务可以使用最适合其用例的数据库技术与数据库类型** |
> | **Shortcomings** | ① **当服务需要访问大量数据时会出现性能问题**；② **无法在数据库中维护参照完整性（referential integrity），从而可能产生糟糕的数据质量**；③ **所有访问属于其他领域的表的数据库代码（存储过程、函数）都必须被移到服务层** |

##### Step 4: Move Schemas to Separate Database Servers（p159）

> [!note] 为什么必须做这一步（原书 p159–160）
> **一旦数据库团队创建并分离了数据领域，并把服务隔离到只访问自己的数据，他们现在就可以把数据领域移到独立的物理数据库。**
> **这通常是一个必要步骤，因为即使服务访问各自的 schema，访问单一数据库仍然会创建一个单一的架构量子（见第 2 章），这可能对可伸缩性、容错与性能等运维特性产生不利影响。**

> [!note] 两种迁移选项（原书 p160，权衡必记）
> | 选项 | 步骤 | 优点 | 缺点 |
> |---|---|---|---|
> | **Backup and restore（备份与恢复）** | ① 备份每个含有数据领域的 schema；② 为每个数据领域架设数据库服务器；③ 恢复这些 schema；④ 把服务连接到新数据库服务器中的 schema；⑤ 最后从原数据库服务器移除这些 schema | 直接 | **通常需要停机时间（downtime）** |
> | **Replicate（复制）** | ① 为每个数据领域架设数据库服务器；② 复制这些 schema；③ 把连接切换到新数据库服务器；④ 从原数据库服务器移除这些 schema | **避免停机** | **需要做更多工作来建立复制并管理增加的协调** |

> [!info] 建议复习原书图表：第 161 页 - 图 6-23（Replicate schemas (data domains) to their own database servers）
> 核心结论：**数据库团队架设多个数据库服务器，使每个数据领域有一个数据库服务器** —— 这是 replication 选项的图示。

##### Step 5: Switch Over to Independent Database Servers（p161）

> [!info] 建议复习原书图表：第 161 页 - 图 6-24（Independent database servers for each data domain）
> 核心结论：**一旦 schema 被完全复制，服务连接就可以被切换。让数据领域与服务充当各自独立可部署单元的最后一步是：移除到旧数据库服务器的连接，并从旧数据库服务器中移除这些 schema。**
>
> **最终收益**：**团队可以针对可用性与可伸缩性优化各个数据库服务器；还可以分析数据以确定最适合使用的数据库类型，从而在生态中引入 polyglot database（多语言持久化）用法。**

#### Selecting a Database Type（p161）

> [!note] 背景：选择的悖论（原书 p161）
> **大约从 2005 年开始，数据库技术领域发生了一场革命。不幸的是，这段时期涌现的产品数量造成了一个被称为 "The Paradox of Choice（选择的悖论）" 的问题。**
> **有如此多的产品与选择，意味着要做更多的权衡决策。鉴于每个产品都针对某些权衡做了优化，软件架构师与数据架构师都有责任结合其问题空间，带着这些权衡去挑选合适的产品。**

> [!note] 七维评分体系（原书 p161–162，每种数据库类型都用这 7 个维度打星）
> | 维度 | 含义 | 星级方向 |
> |---|---|---|
> | **Ease-of-learning curve（学习曲线难易）** | 新开发者、数据架构师、数据建模师、运维 DBA 等**学习与采用的难易**。例：**大多数软件开发者都懂 SQL，而像 Gremlin（图查询语言）这样的可能是小众技能** | **星级越高 = 学习曲线越平缓** |
> | **Ease of data modeling（数据建模难易）** | 数据建模师**用数据模型表达领域的难易**。高星 = **数据建模匹配很多用例，且一旦建模完成，易于变更与采用** | 越高越好 |
> | **Scalability/throughput（可伸缩性/吞吐量）** | 数据库**扩展以处理增加的吞吐量的程度与难易**。能否**水平伸缩、垂直伸缩，或两者皆可** | 越高 = 越易伸缩、吞吐越高 |
> | **Availability/partition tolerance（可用性/分区容错）** | 是否支持高可用配置（如 **MongoDB 的 replica-sets**、**Apache Cassandra 的可调一致性**）；是否提供处理**网络分区**的特性 | 越高 = 越好 |
> | **Consistency（一致性）** | 是否支持"始终一致"范式；支持 **ACID** 事务还是倾向 **BASE + 最终一致性**；是否提供**可调一致性模型** | 越高 = 一致性越强 |
> | **Programming language support, product maturity, SQL support, and community（语言支持/产品成熟度/SQL 支持/社区）** | 支持哪些（及多少）编程语言、数据库成熟度、社区规模；**组织能否容易地招到会用该数据库的人** | 越高 = 支持更好、产品成熟、易招人 |
> | **Read/write priority（读/写优先级）** | 数据库**是优先读、优先写，还是平衡**。**这不是二元选择，更像是一个朝哪个方向优化的标度** | 非优劣维度 |

> [!warning] 说明
> 原书对各数据库类型的具体星级以**雷达图**形式给出（图 6-25 ~ 图 6-33），**文字部分只给出定性说明**。本笔记如实保留文字定性结论，**未列出图中具体星数（原文图中数值不便逐条转录，复习时请以原书图为准）**。

##### Relational Databases（p163）

> [!info] 建议复习原书图表：第 163 页 - 图 6-25（Relational databases rated for various adoption characteristics）
> 核心结论：**关系型数据库三十多年来一直是首选数据库，以无处不在的 SQL 与 ACID 属性著称；其 SQL 接口使其成为"在同一写模型之上实现不同读模型"的首选。**

| 维度 | 结论（原书 p163–164） |
|---|---|
| Ease-of-learning curve | **高** —— 存在多年，**学校里常教**，有**成熟的文档与教程**，因此比其他数据库类型**容易学得多** |
| Ease of data modeling | **灵活** —— 允许建模 key-value、document、类图结构，并允许**通过新增索引改变读模式**。**有些模型确实很难实现，例如任意深度的图结构**。把数据组织成**表与行（类似电子表格）**，对大多数建模师是自然的 |
| Scalability/throughput | **一般** —— **通常使用大型机器做垂直伸缩**；但**带复制与自动切换的搭建很复杂，需要更高的协调与设置** |
| Availability/partition tolerance | **偏低** —— **关系型数据库偏向一致性，而非可用性与分区容错**（见 "Table Split Technique"，p254） |
| Consistency | **高** —— **因支持 ACID 属性而多年占统治地位**。ACID 特性**处理了并发系统中的许多关注点，使应用开发无需关心并发的底层细节** |
| Language support / maturity / SQL / community | **高** —— 存在多年，**众所周知的设计、实现与运维模式**可应用，易于采用与集成。**许多关系型数据库缺乏对响应式流 API（reactive stream APIs）及类似新概念的支持**；**较新的架构概念在成熟的关系型数据库中实现得更慢**。**大量编程语言接口可用，用户社区很大（尽管分散在各厂商之间）** |
| Read/write priority | **平衡** —— 数据模型可以被设计成**让读更高效或让写更高效**；同一数据库可以处理不同类型的负载。**但并非所有用例都需要 ACID**，尤其在**大数据与大流量场景**，或**需要真正灵活 schema 的场景（如问卷管理）** —— 这些情况下其他数据库类型可能更好 |
>
> **流行产品**：**MySQL、Oracle、Microsoft SQL Server、PostgreSQL** —— 可作为独立安装运行，或以 **Database as a Service** 形式在主要云平台上提供。

> [!note] Aggregate Orientation（聚合导向，原书 p165，NoSQL 的共同基础）
> **聚合导向 = 偏好对"相关的、具有复杂数据结构的数据"进行操作。**
> **Aggregate（聚合）一词源自 Erik Evans 的《Domain-Driven Design: Tackling Complexity in the Heart of Software》。** 想一想 Sysops Squad 中的 **ticket** 或 **customer** 及其所有从属表 —— **它们就是聚合**。
>
> | 类别 | 条目 |
> |---|---|
> | **Benefits** | ① **便于在服务器集群中分布数据**，因为整个聚合可以被复制到不同服务器；② **改善读写性能**，因为它**减少了数据库中的 join**；③ **减少应用模型与存储模型之间的阻抗失配（impedance mismatch）** |
> | **Shortcomings** | ① **很难得出恰当的聚合，且变更聚合边界很困难**；② **跨聚合分析数据很困难** |
>
> **重要结论（p171）：所有 NoSQL 数据库都被设计成理解聚合导向。拥有聚合可以改善读写性能，并且在数据库以集群方式运行时允许更高的可用性与分区容错。**

##### Key-Value Databases（p165）

> [!note] 核心机制
> **Key-value 数据库类似于哈希表数据结构** —— 有点像 RDBMS 中**以 ID 列作 key、以一个 blob 列作 value** 的表，因此可以存储任何类型的数据。**Key-value 数据库属于 NoSQL 数据库家族。**
> （延伸阅读：**Pramod Sadalage（本书作者之一）与 Martin Fowler** 的《NoSQL Distilled: A Brief Guide to the Emerging World of Polyglot Persistence》(Addison-Wesley)）
>
> **Key-value 数据库是 NoSQL 中最容易理解的一类。应用客户端可以：插入一个 key 和一个 value、为已知 key 获取 value、或删除已知 key 及其 value。**
> **Key-value 数据库不知道 value 部分里面是什么，也不关心里面是什么 —— 这意味着数据库只能用 key 来查询，别无其他。**

> [!note] 选型要点（原书 p165）
> **与关系型数据库不同，key-value 数据库应基于需求来挑选：**
> - **持久化** key-value 数据库：**Amazon DynamoDB、Riak KV**
> - **非持久化**：**MemcacheDB**
> - **可配置为持久化或非持久化**：**Redis**
>
> **其他关系型数据库构造（join、where、order by）不受支持，支持的操作只有 get、put 和 delete。**

> [!info] 建议复习原书图表：第 166 页 - 图 6-26（Key-value databases rated for various adoption characteristics）
> 各维度结论（原书 p166–167）：
>
> | 维度 | 结论 |
> |---|---|
> | Ease-of-learning curve | **概念上易理解**；但因为**使用聚合导向**，**正确设计聚合很重要 —— 聚合的任何变更都意味着重写所有数据**。**从关系型数据库迁移到任何 NoSQL 数据库都需要练习，并需要"忘掉"熟悉的做法**。例：**开发者不能简单地查询"Get me all the keys."** |
> | Ease of data modeling | **聚合导向** —— 可以使用**数组、map 等内存结构，或任何其他类型的数据，包括大 blob**。数据**只能通过 key 或 ID 查询**，意味着**客户端应在数据库之外持有 key**。好的 key 例子：**`session_id`、`user_id`、`order_id`** |
> | Scalability/throughput | **高** —— 由于**按 key 或 ID 索引，key 查找非常快**（没有 join 或 order by 操作）。**取到 value 就返回给客户端，这让伸缩更容易、吞吐更高** |
> | Availability/partition tolerance | **因产品而异，甚至同一数据库可针对不同安装或每次读做不同配置**。例：**Riak 中可以使用 quorum 属性 —— `all`、`one`、`quorum`、`default`**。使用 **`one` quorum 时，任一节点响应即可返回成功**；使用 **`all` quorum 时，所有节点都必须响应才能返回成功**。**每次查询都可以调节分区容错与可用性**。**因此，假设所有 key-value 存储都一样是错误的** |
> | Consistency | **可调一致性（tunable consistency）** —— 每次写操作可以应用与读操作类似的配置。**更高的一致性可以通过牺牲延迟来换取**。**要使写高度一致，所有节点都必须响应，这会降低分区容错**。**使用多数派 quorum（majority quorum）被认为是一个好的权衡** |
> | Language support / maturity / community | **语言支持良好**，许多开源数据库有活跃社区。**由于大多数数据库都有 HTTP REST API，对接更容易** |
> | Read/write priority | **偏向读** —— **按 key 或 ID 访问数据天然倾向读优先**。可用于 **session 存储**，也可用于**缓存用户属性与偏好** |

> [!note] Sharding in Databases（分片，原书 p167）
> **分区（partitioning）的概念在关系型数据库中众所周知：表数据基于某个 schema 在同一数据库服务器上被划分成集合。**
> **分片（sharding）与分区类似，但数据驻留在不同的服务器或节点上。节点协作以基于一个 sharding key 确定数据存在于哪里或应被存储到哪里。**
> **shard 一词意为数据库中数据的水平分区。**

##### Document Databases（p167）

> [!note] 核心机制
> **文档（如 JSON 或 XML）是文档数据库的基础。文档是人类可读的、自描述的、层次化的树结构。**
> **文档数据库是另一种 NoSQL 数据库。这些数据库理解数据的结构，并且可以对文档的多个属性建立索引，从而提供更好的查询灵活性。**

> [!info] 建议复习原书图表：第 168 页 - 图 6-27（Document databases rated for various adoption characteristics）
> 各维度结论（原书 p168–169）：
>
> | 维度 | 结论 |
> |---|---|
> | Ease-of-learning curve | **较易** —— 文档数据库**就像 value 是人类可读的 key-value 数据库**，这让学习容易得多。**企业习惯于在不同上下文中处理 XML 与 JSON 这类文档**（如 API payload、JavaScript 前端） |
> | Ease of data modeling | **聚合导向**（如 orders、tickets 等领域对象）。**文档数据库在聚合设计上比较宽容（forgiving）**，因为**聚合的各个部分是可查询的、可以被索引的** |
> | Scalability/throughput | **易伸缩，但复杂索引会降低可伸缩性；数据量增大会导致需要分区或分片**。**一旦引入分片，就会增加复杂度，并强制选择 sharding key** |
> | Availability/partition tolerance | **可配置为更高可用性**。**当存在用于分片集合的复制集群时，配置会变复杂**。云厂商正试图让这些配置更易用 |
> | Consistency | **一些文档数据库已开始在单个 collection 内支持 ACID 事务，但在某些边缘情况下可能不工作**。与 key-value 数据库一样，**可用 quorum 机制调节读写操作** |
> | Language support / maturity / community | **NoSQL 中最流行的一类**，有**活跃用户社区、大量在线学习教程、以及便于采用的众多编程语言驱动** |
> | Read/write priority | **偏向读** —— 聚合导向 + 有二级索引可查询 |

> [!note] Schema-less Databases（无 schema 数据库，原书 p169，重要澄清）
> **NoSQL 数据库的一个共同主题是数据重复与 schema 属性名重复。没有任何两条记录在 schema 或属性名上必须相同。这引入了有趣的变更控制动态，并提供了灵活性。**
> **数据库的"无 schema"特性很强大，但重要的是要理解：数据始终是有 schema 的，即便它是隐式的或在别处定义的。应用需要处理数据库返回的 schema 的多个版本。**
> **声称 NoSQL 数据库完全无 schema 是具有误导性的（misleading）。**

##### Column Family Databases（p169）

> [!note] 核心机制
> **列族数据库（也称为 wide column 数据库或 big table 数据库）具有列数可变的行，其中每一列都是一个 name-value 对。**
> | 术语 | 含义 |
> |---|---|
> | **column-key** | name（列名） |
> | **column-value** | value（列值） |
> | **row key** | 行的主键 |
>
> **列族数据库是另一种 NoSQL 数据库，它把"在同一时间被访问的相关数据"分组在一起。**

> [!info] 建议复习原书图表：第 170 页 - 图 6-28（Column family databases rated for various adoption characteristics）
> 各维度结论（原书 p170–171）：
>
> | 维度 | 结论 |
> |---|---|
> | Ease-of-learning curve | **较难理解** —— 由于**一组 name-value 对属于一行，每一行可以有不同的 name-value 对**。有些 name-value 对可以包含一个列映射，称为 **super columns**。**学会如何使用这些需要练习与时间** |
> | Ease of data modeling | **需要适应** —— 数据需要被安排成"**具有单一行标识符的 name-value 对组**"，**设计这个 row key 需要多次迭代**。一些列族数据库（如 **Apache Cassandra**）引入了类 SQL 查询语言 **CQL（Cassandra Query Language）**，使数据建模更易上手 |
> | Scalability/throughput | **高度可伸缩**，适合**需要高写或高读吞吐**的用例。**读写都可水平伸缩** |
> | Availability/partition tolerance | **天然运行在集群中，集群部分节点宕机时对客户端透明**。**默认复制因子是 3**，意味着**至少制作三份数据副本**，提升可用性与分区容错。**与 key-value、文档数据库类似，可基于 quorum 需求调节读写** |
> | Consistency | **可调一致性（tunable consistency）** —— 每个操作可自行决定需要多少一致性。例：**高写场景中若能容忍一定数据丢失，可用写一致性级别 `ANY`**（至少一个节点接受了写）；**一致性级别 `ALL` 意味着所有节点都必须接受写并返回成功**。类似的级别也可用于读。**这是一个权衡 —— 更高的一致性级别会降低可用性与分区容错** |
> | Language support / maturity / community | **Cassandra 与 Scylla 有活跃社区；类 SQL 接口的开发使采用更容易** |
> | Read/write priority | **偏向写** —— 使用 **SSTables、commit logs、memtables** 概念；**由于 name-value 对只在数据存在时才被填充，它们比关系型数据库能更好地处理稀疏数据**。**是高写量场景的理想选择** |

> [!note] CAP 定理提示（原书 p171）
> **CAP 定理的概念在 "Table Split Technique"（p254）中有更详细的讨论。**

##### Graph Databases（p171）

> [!note] 核心机制
> **与关系型数据库（关系基于引用而隐含）不同，图数据库用节点（nodes）存储实体及其属性。这些节点通过边（edges）连接 —— 边也称为关系（relationships），是显式对象。节点按关系组织，并允许通过沿特定边遍历来分析连接数据。**

> [!info] 建议复习原书图表：第 171 页 - 图 6-29（In graph databases, direction of the edge has significance when querying）
> 核心结论：**图数据库中的边具有方向意义。**
> 例：一条类型为 **`TICKET_CREATED`** 的边，把 **ID 为 4235143 的 ticket 节点**连接到 **ID 为 Neal 的 customer 节点**。我们可以**从 ticket 节点沿出边（outgoing edge）`TICKET_CREATED` 遍历**，或**从 customer 节点沿入边（incoming edge）`TICKET_CREATED` 遍历**。
> **当方向被搞混时，查询图会变得非常困难。**

> [!warning] 原书图表引用不一致（如实标注）
> 原书正文在介绍图数据库评分时写的是 **"The ratings for graph databases are illustrated in Figure 6-29"**，但**实际承载评分的图是图 6-30**（图 6-29 是边的方向示意图）。此为原书正文引用编号笔误。

> [!info] 建议复习原书图表：第 172 页 - 图 6-30（Graph databases rated for various adoption characteristics）
> 各维度结论（原书 p172–173）：
>
> | 维度 | 结论 |
> |---|---|
> | Ease-of-learning curve | **学习曲线陡峭** —— 理解如何使用**节点、关系、关系类型与属性**需要时间 |
> | Ease of data modeling | **较难** —— 理解如何对领域建模并转换为节点与关系很困难。**一开始的倾向是把属性加到关系上**；随着建模知识提升，**会更多地使用节点与关系，并把一些关系属性转换为带有额外关系类型的节点，从而改善图遍历** |
> | Scalability/throughput | **读可伸缩，写受限** —— **复制节点改善读伸缩，吞吐可针对读负载调节**。**由于图难以切分或分片，写吞吐受所选图数据库类型制约**。**遍历关系非常快，因为索引与存储是持久化的，而不是在查询时计算的** |
> | Availability/partition tolerance | **部分分布式图数据库具有高分区容错与可用性**。**图数据库集群可以使用在当前 leader 不可用时被提升为 leader 的节点** |
> | Consistency | **许多图数据库支持 ACID 事务**。某些图数据库（如 **Neo4j**）支持事务，因此**数据始终一致** |
> | Language support / maturity / community | **社区支持很多**。**许多算法（如 Dijkstra 算法、节点相似度）已在数据库内实现**，无需从零编写。**Gremlin 语言框架可跨多种数据库工作**，提升易用性。**Neo4J 支持查询语言 Cypher**，让开发者容易查询 |
> | Read/write priority | **偏向读** —— **数据存储针对关系遍历做了优化**（不像关系型数据库需要在查询时查询并推导关系）。**图数据库更适合读密集场景** |

> [!note] 同一节点可有多种关系类型（原书 p173）
> Sysops Squad 例子：一个 `knowledge_base` 被 `sysops_user` **`created_by`**，且 `knowledge_base` 被 `sysops_user` **`used_by`**。于是 **`created_by` 与 `used_by` 这两个关系以不同的关系类型连接同样的节点**。

> [!warning] Changing Relationship Types（变更关系类型，原书 p173）
> **变更关系类型是一项昂贵的操作，因为每种关系类型都必须被重新创建。发生这种情况时，边连接的两个节点都必须被访问，创建新边，并移除旧边。**
> **因此，边类型（edge type）或关系类型（relationship type）必须被仔细考虑。**

##### NewSQL Databases（p173）

> [!note] 核心定义
> **Matthew Aslett 首先使用 NewSQL 一词来定义这样一类新数据库：它们旨在提供 NoSQL 数据库的可伸缩性，同时支持关系型数据库的特性（如 ACID）。**
> **NewSQL 数据库使用不同类型的存储机制，并且都支持 SQL。**
>
> **NewSQL 在关系型数据库之上做了改进：提供自动化的数据分区或分片，允许水平伸缩与更高的可用性，同时让开发者容易过渡到所熟悉的 SQL 与 ACID 范式。**

> [!info] 建议复习原书图表：第 174 页 - 图 6-31（New SQL databases rated for various adoption characteristics）
> 各维度结论（原书 p174–175）：
>
> | 维度 | 结论 |
> |---|---|
> | Ease-of-learning curve | **容易得多** —— 因为它们**就像关系型数据库**（SQL 接口 + 水平伸缩特性 + ACID 兼容）。**有些仅以 DBaaS（Database as a Service）形式提供，这会让学习更困难** |
> | Ease of data modeling | **熟悉、易上手** —— 与关系型数据库相同。**额外的难点是分片设计**，允许**把分片数据放置在地理上不同的位置** |
> | Scalability/throughput | **高** —— 为分布式系统的水平伸缩而设计，**允许多个活跃节点（multiple active nodes）**，不像**关系型数据库只有一个活跃 leader、其余为 follower**。**多活跃节点使 NewSQL 高度可伸缩、吞吐更好** |
> | Availability/partition tolerance | **高** —— 由于多活跃节点设计，**可用性收益可以非常高，分区容错更好**。**CockroachDB 是一个流行的 NewSQL 数据库，能在磁盘、机器与数据中心故障中存活** |
> | Consistency | **强一致** —— **支持强一致的 ACID 事务，数据始终一致**，这让关系型数据库用户可以轻松过渡到 NewSQL |
> | Language support / maturity / community | **有许多开源 NewSQL 数据库，学习门槛低**。**有些还支持与既有关系型数据库线兼容（wire-compatible）的协议**，从而**可以替换关系型数据库而没有任何兼容性问题** |
> | Read/write priority | **平衡，像关系型数据库一样使用**，并**额外受益于索引与地理分布**，可**改善读性能或写性能** |

##### Cloud Native Databases（p175）

> [!note] 背景
> **随着云使用增加，云数据库（如 Snowflake、Amazon Redshift、Datomic、Azure CosmosDB）越来越流行。这些数据库降低运维负担、提供成本透明度，并且因为不需要前期投资而是一种容易试验的方式。**

> [!info] 建议复习原书图表：第 176 页 - 图 6-32（Cloud native databases rated for various adoption characteristics）
> 各维度结论（原书 p176–177）：
>
> | 维度 | 结论 |
> |---|---|
> | Ease-of-learning curve | **因产品而异** —— **AWS Redshift 像关系型数据库，因此较易理解**；**Snowflake 有 SQL 接口但存储与计算机制不同，需要一些练习**；**Datomic 在模型上完全不同，使用不可变的原子事实（immutable atomic facts）** |
> | Ease of data modeling | **需理解各数据库提供的建模类型** —— **Datomic 没有表的概念，也不需要预先定义属性；必须定义各个属性的性质，实体可以拥有任意属性**。Snowflake 与 Redshift 更多用于**数据仓库类型的工作负载** |
> | Scalability/throughput | **相对简单** —— 由于都是纯云，资源可以按价格自动分配。**这类决策中的权衡通常与价格有关** |
> | Availability/partition tolerance | **Datomic 在使用 Production Topology 部署时高度可用 —— 没有单点故障，并得到广泛缓存支持**。Snowflake **跨区域与账户复制其数据库**。**其他数据库通过多种选项支持更高可用性**。**Redshift 运行在单一可用区，需要运行多个集群才能支持更高可用性** |
> | Consistency | **Datomic 使用存储引擎把块存储在块存储中，支持 ACID 事务**；**Snowflake 与 Redshift 也支持 ACID 事务** |
> | Language support / maturity / community | **许多这类数据库较新，找有经验的人帮忙可能困难**。**试验这些数据库需要一个云账户，这会造成另一道障碍**。**虽然云原生数据库降低了运维 DBA 的工作负载，但对开发者而言学习曲线更高**。**Datomic 所有示例都用 Clojure，存储过程也用 Clojure 编写，不懂 Clojure 可能成为使用障碍** |
> | Read/write priority | **两种负载都可用**。**Snowflake 与 Redshift 更偏向数据仓库类工作负载，倾向读优先**；**Datomic 可以支持两类负载，使用不同的索引，如 EAVT（Entity, Attribute, Value, then Transaction）优先** |

##### Time-Series Databases（p177）

> [!note] 背景
> **鉴于趋势，我们看到 IoT、微服务、自动驾驶汽车与可观测性的使用都在增加，这些都推动了时间序列分析的极大增长。**
> **这一趋势催生了针对"存储在某个时间窗口内收集的数据点序列"进行优化的数据库，使用户能够跟踪任意时长内的变化。**

> [!info] 建议复习原书图表：第 178 页 - 图 6-33（Time-series databases rated for various adoption characteristics）
> 各维度结论（原书 p178–179）：
>
> | 维度 | 结论 |
> |---|---|
> | Ease-of-learning curve | **理解时间序列数据通常容易 —— 每个数据点都附带一个时间戳，数据几乎总是被插入，从不被更新或删除**。**理解仅追加（append-only）操作需要从其他数据库用法中"忘掉"一些东西**（在其他数据库中数据错误可以用 update 纠正）。**InfluxDB、Kx、TimeScale 是一些流行的时间序列数据库** |
> | Ease of data modeling | **底层概念是分析数据随时间的变化**。例（Sysops Squad）：**对 ticket 对象所做的变更可以存储在时间序列数据库中，用变更的时间戳与 `ticket_id` 作为标签（tag）**。**在一个 tag 中放入多于一条信息被认为是坏实践** —— 例：**`ticket_status=Open`, `ticket_id=374737` 比 `ticket_info=Open.374737` 更好** |
> | Scalability/throughput | **Timescale 基于 PostgreSQL，允许标准的伸缩与吞吐改善模式**。**InfluxDB 以集群模式运行，使用管理元数据的 meta 节点与存储实际数据的 data 节点，从而提供伸缩与吞吐改善** |
> | Availability/partition tolerance | **某些数据库（如 InfluxDB）通过 meta 与 data 节点的配置以及复制因子，具有更好的可用性与分区容错选项** |
> | Consistency | **使用关系型数据库作为存储引擎的时间序列数据库获得 ACID 属性以保证一致性**；**其他数据库可以用 `any`、`one`、`quorum` 一致性级别来调节**。**更高的一致性级别配置通常带来更高的一致性与更低的可用性 —— 这是需要考量的权衡** |
> | Language support / maturity / community | **时间序列数据库近来很流行，有许多学习资源**。**某些数据库（如 InfluxDB）提供类 SQL 查询语言 InfluxQL** |
> | Read/write priority | **仅追加（append only），往往更适合读密集工作负载** |

> [!warning] 重要限定（原书 p179）
> **使用时间序列数据库时，数据库会自动为每个数据创建附加时间戳，数据包含标签（tags）或信息属性。数据基于某个事实在特定时间窗口之间被查询。因此，时间序列数据库不是通用数据库（not general-purpose databases）。**

> [!note] 表 6-6：数据库类型与产品汇总（原书 p178–179）

| Database type | Products |
|---|---|
| **Relational** | PostgreSQL, Oracle, Microsoft SQL |
| **Key-value** | Riak KV, Amazon DynamoDB, Redis |
| **Document** | MongoDB, Couchbase, AWS DocumentDB |
| **Column family** | Cassandra, Scylla, Amazon SimpleDB |
| **Graph** | Neo4j, Infinite Graph, Tiger Graph |
| **NewSQL** | VoltDB, ClustrixDB, SimpleStore (aka MemSQL) |
| **Cloud native** | Snowflake, Datomic, Redshift |
| **Time-series** | InfluxDB, kdb+, Amazon Timestream |

#### Sysops Squad Saga: Polyglot Databases（p179）

> [!note] 冲突与协作（原书 p179–180）
> - **Devon**（DBA）认为 **Survey 数据领域**非常适合从传统关系型数据库迁移到 **使用 JSON 的文档数据库**。
> - **Dana**（数据架构师）不同意，想保留为关系型："**The survey tables have always worked in the past as relational tables, so I see no reason to change things around.**"
> - **Skyler**（开发者）的反驳（关键论据）：**从用户界面角度看，为客户调查问卷这类东西处理关系型数据非常困难** —— "**dealing with relational data for the survey stuff has been a major pain point**"。
> - **Dana 的立场**：作为公司数据架构师，**她对所有这些不同数据库负有最终责任**，不能随便往系统里加数据库类型；"**I'm not going to cause a disruptor on the database teams just so Skyler can have an easier job maintaining the user interface.**"
> - **破局**：Skyler 提醒 Dana —— **"didn't we all agree that part of the problem of the current monolithic Sysops Squad application was that the development teams didn't work close enough with the database teams?"** → 双方同意一起解决；Dana 的要求是：**"what I'm going to need from you and Devon is a good solid justification for introducing another type of database into the mix."**

> [!note] 业务论证的建立（原书 p180–181，说服业务方的标准套路）
> Addison 安排与产品负责人 **Parker** 会面，验证迁移到文档数据库是否有业务理由。
> | 角色 | 痛点 |
> |---|---|
> | **Parker（产品负责人）** | **客户调查部分是市场部门以及他本人的主要痛点**。**连最小的变更请求都要花很长时间**；"**even the simplest of changes take you literally days to do. It's simply not acceptable.**"；**市场部门很多次干脆不提变更请求，因为他们知道那只会以沮丧和未计划的额外成本收场** |
> | **Devon（DBA，数据库侧）** | "**it's not too bad from the database side. I mean, it's a matter of adding a new column for a new question or changing the answer type.**"（只是加一列或改答案类型） |
> | **Skyler（开发者，UI 侧）** | "**Sorry, but for me it's a major change, even when you add an additional question. You have no idea how hard it is to query all of that relational data and render a customer survey in the user interface. So, my answer is, a very long time.**" |
>
> **Addison 的收口话术（关键）**：**"What if I were to tell you that the lack of flexibility and responsiveness to change requests has everything to do with the technology used to store customer surveys, and that by changing the way we store data, we could significantly improve flexibility as well as response time for change requests?"**
> → Parker：「那我会是世界上最开心的人，市场部门也是。」→ **业务理由成立。**

> [!note] 两个建模选项的权衡（原书 p181–184，本章最后的决策场景）
> 现有关系型结构（图 6-34 / 6-35）：**每张客户问卷由两张主表组成 —— `Survey` 表与 `Question` 表，两表之间是一对多关系**；`Question` 表包含**问题（question）、答案选项（answer options）与答案的数据类型（data type）**。
>
> **选项 A：单一聚合（single aggregate，图 6-36 + Example 6-3）**

```json
// Example 6-3. JSON document for single aggregate design with children embedded
# Survey aggregate with embedded questions
{
    "survey_id": "19999",
    "created_date": "Dec 28 2021",
    "description": "Survey to gauge customer...",
    "questions": [
        {
            "question_id": "50001",
            "question": "Rate the expert",
            "answer_type": "Option",
            "answer_options": "1,2,3,4,5",
            "order": "2"
        },
        {
            "question_id": "50000",
            "question": "Did the expert fix the problem?",
            "answer_type": "Boolean",
            "answer_options": "Yes,No",
            "order": "1"
        }
    ]
}
```

> **选项 B：拆分聚合（multiple aggregates with references，图 6-37 + Example 6-4）**

```json
// Example 6-4. JSON document with aggregates split and parent document showing references to children
# Survey aggregate with references to Questions
{
    "survey_id": "19999",
    "created_date": "Dec 28",
    "description": "Survey to gauge customer...",
    "questions": [
        {"question_id": "50001", "order": "2"},
        {"question_id": "50000", "order": "1"}
    ]
}
# Question aggregate
{
    "question_id": "50001",
    "question": "Rate the expert",
    "answer_type": "Option",
    "answer_options": "1,2,3,4,5"
}
{
    "question_id": "50000",
    "question": "Did the expert fix the problem?",
    "answer_type": "Boolean",
    "answer_options": "Yes,No"
}
```

> **权衡矩阵：**
> | 维度 | 单一聚合（single aggregate） | 拆分聚合（multiple aggregates） |
> |---|---|---|
> | 检索 | **整个客户问卷可以用一次 get 操作从数据库取出** | **更难渲染与检索** |
> | UI 开发 | **Skyler 偏好** —— "**Essentially, I wouldn't have to worry so much about aggregating things myself in the user interface, meaning I could simply render the document I retrieve on the web page.**" | 需要在 UI 侧自行聚合 |
> | 数据重复 | **问题数据会在每个问卷文档中被复制（replicated）** —— Devon 的顾虑（"the whole reuse argument"） | **同一问题可以在多个问卷中被复用** |
> | 数据库侧工作量 | 较少 | **需要额外工作** |
>
> **决策依据（Addison 的关键量化洞察）**：**只有五种问卷类型（每个产品类别一种）**，并且**大部分变更涉及添加或移除问题**。
> **最终决策：团队一致同意，愿意用"一定的问题数据重复"来换取"变更与 UI 渲染的易用性"** —— 选择**单一聚合**。

> [!note] 完整 ADR 实例（原书 p184，原样保留）
> **ADR: Use of Document Database for Customer Survey**
>
> **Context**
> Customers receive a survey after the work has been completed by the customer, which is rendered on a web page for the customer to fill out and submit. The customer receives one of five survey types based on the type of electronic product fixed or installed. The survey is currently stored in a relational database, but the team wants to migrate the survey to a document database using JSON.
>
> **Decision**
> We will use a document database for the customer survey.
> - The Marketing Department requires more flexibility and timeliness for changes to the customer surveys. Moving to a document database would not only provide better flexibility, but also better timeliness for changes needed to the customer surveys.
> - Using a document database would simplify the customer survey user interface and better facilitate changes to the surveys.
>
> **Consequences**
> - Since we will be using a single aggregate, multiple documents would need to be changed when a common survey question is updated, added, or removed.
> - Survey functionality will need to be shut down during the data migration from the relational database to the document database.

> [!question] 第 6 章自测
> 1. 六个数据拆散力是什么？各自的判别问题？
> 2. 两个数据聚合力是什么？
> 3. 什么是破坏性变更？限界上下文如何通过"契约"把调用方从 schema 变更中抽象出来？
> 4. 连接数爆炸的算术（200 → 1,000 → 1,700）怎么算出来的？
> 5. connection quota 的两种分配方式及其优缺点？
> 6. 表 6-4 说明什么？（100 配额 vs 242 实际使用）
> 7. data domain 的定义？足球类比中实线与虚线各代表什么？
> 8. 五步法分别是什么？第 3 步为什么最难？第 4 步的两种选项及权衡？
> 9. data domain 与 schema 的区别？synonym 的作用与其隐患？
> 10. data sovereignty per service 是什么？它的 2 个好处与 3 个缺点？
> 11. 八种数据库类型各是什么？各自的读/写优先级倾向？
> 12. "NoSQL 完全无 schema"这个说法为什么是误导性的？
> 13. Sysops Squad 问卷建模为何最终选了单一聚合？

---

### 第 7 章 Service Granularity（p185）

> [!abstract] 本章主线
> **模块化 modularity vs 粒度 granularity 的区分 + 六个拆散力 vs 四个聚合力的权衡平衡。**
> 本章回答全书开头那个核心问题：**"How do architects determine the size and communication styles for microservices?"**

> [!note] 必考区分：Modularity vs Granularity（原书 p186）
> **架构师与开发者经常混淆这两个术语，有时甚至把它们当成一个意思。**
>
> | 术语 | 词典定义 | 本书在软件架构语境下的用法 |
> |---|---|---|
> | **Modularity（模块化）** | *Constructed with standardized units or dimensions for flexibility and variety in use.* | **把系统拆成独立的部分**（见第 3 章） |
> | **Granularity（粒度）** | *Consisting of or appearing to consist of one of numerous particles forming a larger unit.* | **处理那些独立部分的"大小"** |
>
> **难怪这两个术语之间有这么多混淆！**
> **有趣的是：分布式系统中的大多数问题与挑战，通常与模块化无关，而是与粒度有关。**

> [!warning] 关键判断（原书 p186–187）
> **确定正确的粒度水平 —— 服务的大小 —— 是架构师与开发团队持续挣扎的众多 hard parts 之一。**
> **粒度不是由服务中类的数量或代码行数定义的，而是由"服务做什么"定义的 —— 这就是为什么把服务粒度做对如此困难。**

> [!note] 两个客观度量服务粒度的指标（原书 p187）
> | 指标 | 说明 |
> |---|---|
> | **服务内语句（statements）数量** | **每个开发者有不同的编码风格与技术，这正是"类的数量"与"代码行数"是糟糕度量的原因。** 而**语句数量至少能让架构师或开发团队客观地度量"这个服务在做什么"**。（statement 定义见第 4 章：源代码中执行的单个完整动作，通常以特殊字符终止 —— 分号用于 **Java、C、C++、C#、Go、JavaScript**；换行用于 **F#、Python、Ruby**） |
> | **服务暴露的公共接口或操作的数量** | 度量并跟踪服务暴露的 public interfaces / operations 数量 |
>
> **诚然，这两个度量仍有一定主观性与可变性，但这是我们目前找到的、最接近"客观度量与评估服务粒度"的东西。**

> [!info] 建议复习原书图表：第 187 页 - 图 7-1（Service granularity depends on a balance of disintegrators and integrators）
> 核心结论：**两个相反的作用力 —— granularity disintegrators 与 granularity integrators。**
> - **Granularity disintegrators** 回答：**"When should I consider breaking apart a service into smaller parts?"**
> - **Granularity integrators** 回答：**"When should I consider putting services back together?"**
>
> **许多开发团队常犯的一个错误是：过度关注拆散力而忽略聚合力。**
> **为服务找到恰当粒度水平的秘诀，是在这两个相反作用力之间达成均衡（equilibrium）。**

#### Granularity Disintegrators（p188）

> [!note] 六个粒度拆散力（原书 p188，必背）
> **注意：拆开一个服务的理由可能只涉及单个驱动力，但大多数情况下理由会基于多个驱动力。**
>
> | # | 拆散力 | 判别问题 |
> |---|---|---|
> | 1 | **Service scope and function** | **这个服务是不是在做太多不相关的事？** |
> | 2 | **Code volatility** | **变更是否只隔离在服务的一个部分？** |
> | 3 | **Scalability and throughput** | **服务的某些部分是否需要以不同方式伸缩？** |
> | 4 | **Fault tolerance** | **是否存在导致服务内关键功能失败的错误？** |
> | 5 | **Security** | **服务的某些部分是否需要比其他部分更高的安全级别？** |
> | 6 | **Extensibility** | **这个服务是否在不断扩张以添加新的上下文？** |

##### Service Scope and Function（p189）

> [!note] 两个分析维度（原书 p189）
> 1. **Cohesion（内聚）** —— **某个服务的各个操作相互关联的程度与方式**。
> 2. **组件的整体大小** —— 通常用**构成该服务的类中语句总数之和**来度量，或**服务的公共入口点数量**，或两者兼用。

> [!info] 建议复习原书图表：第 189 页 - 图 7-2（A service with relatively strong cohesion is not a good candidate for disintegration based on functionality alone）
> **例子：一个典型的 Notification Service 做三件事 —— 通过 SMS（Short Message Service）、email、或邮寄给客户的打印纸质信件（printed postal letter）通知客户。**
> 核心结论：**虽然把它拆成三个独立的单一用途服务（SMS 一个、email 一个、纸质信件一个）非常诱人，但仅凭这一点不足以证明该拆 —— 因为它已经具有相对强的内聚性：所有这些功能都关联到同一件事，即"通知客户"。**
> **由于"single purpose（单一用途）"留给了个人意见与解释，很难判断是否该拆开这个服务。**

> [!info] 建议复习原书图表：第 190 页 - 图 7-3（A service with relatively weak cohesion is a good candidate for disintegration）
> **反例：一个单一服务管理客户档案信息（customer profile）、客户偏好（customer preferences）、以及客户在网站上的评论（customer comments）。**
> 核心结论：**与前一个 Notification Service 例子不同，这个服务的内聚性相对较弱，因为这三个功能关联到一个更宽的范围 —— customer。这个服务可能做得太多，因而可能应该被拆成三个独立服务。**

> [!note] 与单一职责原则的关系（原书 p190）
> **这个粒度拆散力与 Robert C. Martin 作为其 SOLID 原则一部分提出的单一职责原则（single-responsibility principle）相关**，该原则声明：
> *"every class should have responsibility over a single part of that program's functionality, which it should encapsulate. All of that module, class or function's services should be narrowly aligned with that responsibility."*
> **虽然单一职责原则最初的范围是在类的语境内，但后来它已扩展到包含组件与服务。**

> [!warning] 主观性陷阱（原书 p190–191，必考）
> **在微服务架构风格中，微服务被定义为"单一用途的、单独部署的软件单元，把一件事做得非常好"。难怪开发者如此倾向于把服务做得尽可能小，却不考虑为什么这么做！**
> **"什么算单一职责、什么不算"的主观性，正是大多数开发者在服务粒度上陷入麻烦的地方。**
> **虽然有一些度量内聚的指标（如 LCOM），但涉及服务时它仍然是高度主观的 —— 通知客户算"一件事"，还是通过 email 通知算"一件事"？**
> **因此，理解其他粒度拆散力以确定恰当的粒度水平至关重要。**

##### Code Volatility（p191）

> [!note] 定义与应用
> **代码易变性（code volatility）—— 源代码变更的速率 —— 是另一个拆分服务的好驱动力。这也被称为基于易变性的分解（volatility-based decomposition）。**
> **客观度量服务中代码变更的频率（可通过任何源代码版本控制系统中的标准功能轻松完成），有时能给出拆分服务的好理由。**

> [!note] Notification Service 的变更度量（原书 p191，必记的数字）
> | 功能 | 变更频率 |
> |---|---|
> | SMS notification | **每六个月**（平均） |
> | Email notification | **每六个月**（平均） |
> | Postal letter notification | **每周**（平均） |
>
> **注意：纸质信件功能平均每周变更，而 SMS 与 email 功能很少变更。**
> **作为一个单一服务，对纸质信件代码的任何变更都会要求开发者测试并重新部署整个服务，包括 SMS 与 email 功能。**
> **根据部署环境不同，这还可能意味着在部署纸质信件变更时，SMS 与 email 功能不可用。**
> **因此，作为单一服务：测试范围扩大、部署风险高。**

> [!info] 建议复习原书图表：第 192 页 - 图 7-4（An area of high code change in a service is a good candidate for disintegration）
> 核心结论：**把这个服务拆成两个独立服务（Electronic Notification 与 Postal Letter Notification）后，频繁变更被隔离到一个更小的单一服务中。这进而意味着：测试范围显著缩小、部署风险更低、且 SMS 与 email 功能在纸质信件变更部署期间不会被中断。**

##### Scalability and Throughput（p192）

> [!note] Notification Service 的可伸缩性度量（原书 p192，必记的数字）
> | 功能 | 吞吐量需求 |
> |---|---|
> | **SMS notification** | **220,000 / 分钟** |
> | **Email notification** | **500 / 分钟** |
> | **Postal letter notification** | **1 / 分钟** |
>
> **注意发送 SMS 通知与发送纸质信件通知之间的极端差异。**
> **作为单一服务，email 与纸质信件功能必须不必要地随之伸缩以满足 SMS 通知的需求，从而影响成本，也影响在平均启动时间（MTTS）方面的弹性。**

> [!info] 建议复习原书图表：第 193 页 - 图 7-5（Differing scalability and throughput needs is a good disintegration driver）
> 核心结论：**把 Notification Service 拆成三个独立服务（SMS、Email、Letter），使这些服务各自能独立伸缩，以满足其各自不同的吞吐需求。**

##### Fault Tolerance（p193）

> [!note] 定义
> **容错描述的是：某个应用或特定领域内的功能，在发生致命崩溃（如 out-of-memory 条件）时仍能继续运行的能力。**

> [!info] 建议复习原书图表：第 194 页 - 图 7-6（Fault tolerance and service availability are good disintegration drivers）
> 核心结论：**如果 email 功能持续出现 out-of-memory 问题并致命崩溃，整个服务都会垮掉，包括 SMS 与纸质信件处理。**
> **把这个单一整合的 Notification Service 分成三个独立服务，为客户通知领域提供了一定程度的容错 —— 现在 email 服务功能中的致命错误不会影响 SMS 或纸质信件。**

> [!warning] 关键推理：为什么不是拆成"Email"和"其他"两个？（原书 p193–194，非常精彩的一段，必考）
> **注意在这个例子中，Notification Service 被拆成三个独立服务（SMS、Email、Postal Letter），尽管 email 功能是唯一有频繁崩溃问题的（另外两个非常稳定）。既然 email 是唯一有问题的，为什么不把 SMS 与纸质信件功能合并成一个服务？**
>
> - 回顾**代码易变性**的例子：在那个场景里，**纸质信件持续变更，而 SMS 与 Email 不变** → 拆成两个服务说得通（Postal Letter 是"惹事"的功能），**因为 Email 与 SMS 是相关的 —— 它们都关乎以电子方式通知客户**。
> - 现在看**容错**的例子：**除了都是通知客户的手段之外，SMS 通知与纸质信件通知有什么共同点？那个合并后的服务该叫什么合适的、自描述的名字？**
>
> **把 email 功能移到一个独立服务，会破坏整体的领域内聚性，因为 SMS 与纸质信件功能之间形成的内聚是弱的。**
> **想一下可能的服务名会是什么：Email Service 和…Other Notification Service？Email Service 和…SMS-Letter Notification Service？Email Service 和…Non-Email Service？**
>
> **这个命名问题回溯到了 service scope and function 这个粒度拆散力 —— 如果一个服务因为做了多件事而太难命名，那就考虑拆开它。**
>
> | 拆分方案 | 评价 |
> |---|---|
> | Notification Service → Email Service, **Other Notification Service** | **poor name** |
> | Notification Service → Email Service, **Non-Email Service** | **poor name** |
> | Notification Service → Email Service, **SMS-Letter Service** | **poor name** |
> | Notification Service → **Email Service, SMS Service, Letter Service** | **good names** |
>
> **通用原则（原书 p195，务必记住）**：
> **Whenever breaking apart a service, regardless of the disintegration driver, always check to see if strong cohesion can be formed with the "leftover" functionality.**
> （无论出于哪个拆散力而拆分服务，**总是要检查"剩下的"功能能否形成强内聚**。）
> **本例中只有最后一种拆分说得通，特别是考虑到将来还要加入另一种社交媒体通知 —— 那个该放哪儿？**

##### Security（p195）

> [!warning] 常见陷阱（原书 p195）
> **保护敏感数据时的一个常见陷阱是只从"数据存储"的角度思考。**
> 例：把 **PCI（Payment Card Industry）数据**与非 PCI 数据分开保护，可能通过**驻留在不同安全区域中的独立 schema 或数据库**来解决。
> **但这种做法有时缺失的是：也要保护"该数据如何被访问"。**

> [!info] 建议复习原书图表：第 195 页 - 图 7-7（Security and data access are good disintegration drivers）
> **场景：一个 Customer Profile Service 包含两个主要功能 —— ① 客户档案维护（添加、更改或删除基本档案信息：姓名、地址等）；② 客户信用卡维护（添加、移除和更新信用卡信息）。**
>
> 核心结论：**虽然信用卡数据可能受到保护，但对这些数据的访问处于风险之中，因为信用卡功能与基本客户档案功能被连接在一起。**
> **尽管进入这个整合的客户档案服务的 API 入口点可能不同，但仍然存在风险：某个进入该服务以检索客户姓名的人，可能也能访问信用卡功能。**
> **通过把这个服务拆成两个独立服务，用于维护信用卡信息的功能集合被放进一个单一用途的服务中，从而使其访问更加安全。**

##### Extensibility（p196）

> [!note] 定义与场景
> **可扩展性（extensibility）= 随着服务上下文增长而添加额外功能的能力。**
> **例子：一个支付服务管理通过多种支付方式（信用卡、礼品卡、PayPal 交易）进行的付款与退款。假设公司想开始支持其他受管支付方式，如积分（reward points）、退货产生的店铺信用（store credit from returns）；以及其他第三方支付服务，如 ApplePay、SamsungPay 等。**
>
> **单一整合服务的问题**：**每当添加一种新的支付方式，整个支付服务都需要被测试（包括其他支付类型），并且所有其他支付方式的功能都要被不必要地重新部署到生产环境。于是测试范围扩大、部署风险更高，添加额外支付类型更加困难。**
> **拆分后的好处**：**添加另一种支付方式（如积分）只需开发、测试并部署一个独立于其他服务的单一服务。结果是开发更快、测试范围更小、部署风险更低。**

> [!tip] 使用建议（原书 p196–197，重要限定）
> **我们建议仅当"事先已知"计划、期望或作为正常领域一部分需要额外的整合上下文功能时，才应用这个驱动力。**
> - **通知**领域：**通知手段不太可能持续扩展超越基本手段（SMS、email、letter）** → 不宜用它作为拆分理由。
> - **支付处理**领域：**极有可能在未来添加额外的支付类型** → 为每种支付类型建立独立服务是合理的。
>
> **由于有时很难"猜"上下文功能是否（以及何时）会扩展（例如额外的支付方式），我们的建议是：在这个驱动力上等待，直到能建立一个模式（pattern），或能确认持续的可扩展性，再把它作为粒度拆分的主要理由。**

#### Granularity Integrators（p197）

> [!note] 四个粒度聚合力（原书 p197，必背）
> | # | 聚合力 | 判别问题 |
> |---|---|---|
> | 1 | **Database transactions** | **独立服务之间是否需要 ACID 事务？** |
> | 2 | **Workflow and choreography** | **服务之间是否需要互相通信？** |
> | 3 | **Shared code** | **服务之间是否需要共享代码？** |
> | 4 | **Data relationships** | **虽然一个服务可以被拆开，但它所使用的数据是否也能被拆开？** |
>
> **分析拆散力驱动力与聚合力驱动力之间的权衡，是把服务粒度做对的秘诀。**

> [!warning] 原书目录表述瑕疵（如实标注）
> 原书目录（p197）把后三个聚合力挤在一行里写成："Workflow and Choreography — Do services need to talk to one another? **Shared code:** Do services need to share code among one another? **Database relationships:** Although a service can be broken apart, can the data it uses be broken apart as well?"
> 正文中这四个驱动力是**并列的小节**（p198 / p200 / p203 / p205），因此本笔记按**四个并列小节**展开。

##### Database Transactions（p198）

> [!note] 前提（原书 p198）
> **大多数单体系统以及使用关系型数据库的粗粒度领域服务，都依赖单一工作单元的数据库事务来维护数据完整性与一致性**（ACID（数据库）事务的细节及其与 BASE（分布式）事务的区别，见 "Distributed Transactions"，p263）。

> [!info] 建议复习原书图表：第 198 页 - 图 7-9（Separate services with atomic operations have better security access control）
> **场景：客户功能被拆成 Customer Profile Service（维护客户档案信息）与 Password Service（维护密码及其他安全相关信息与功能）。**
> 核心结论：**拥有两个独立服务为密码信息提供了良好级别的安全访问控制，因为访问是在服务级别而非请求级别。像"修改密码、重置密码、访问客户密码以登录"这类操作的访问，都可以被限制到单一服务（因而访问可被限制在该单一服务上）。**

> [!info] 建议复习原书图表：第 199 页 - 图 7-10（Separate services with combined operations do not support database (ACID) transactions）
> **注册新客户的流程（原书 p199，逐步）**：
> 1. 注册新客户时，**档案信息与加密后的密码信息从用户界面屏幕传入 Profile Service**；
> 2. **Profile Service 把档案信息插入其对应的数据库表，提交该工作**；
> 3. **然后把加密后的密码信息传给 Password Service**；
> 4. **Password Service 再把密码信息插入其对应的数据库表，并提交自己的工作。**
>
> 核心结论（权衡）：**虽然拆分服务为密码信息提供了更好的安全访问控制，但代价是：像"注册新客户"或"退订（删除）客户"这样的操作没有 ACID 事务。**
> **如果 password 服务在这些操作中的任何一个期间失败，数据就被留在不一致状态，导致复杂的错误处理（而错误处理本身也易错）来反转原来的档案插入或采取其他纠正措施**（分布式事务中的最终一致性与错误处理细节见 "Transactional Saga Patterns"，p324）。
> **因此：如果从业务角度需要单一工作单元的 ACID 事务，这些服务就应该被合并成单一服务**（图 7-11）。

##### Workflow and Choreography（p200）

> [!note] 定义
> **工作流与协同（workflow and choreography）—— 服务互相通信（有时也称为 interservice communication 或 east-west communications）。**
> **服务之间的通信相当常见，并且在微服务这类高度分布式架构中许多情况下是必要的。**
> **但是，随着服务基于上一节的拆散力因素走向更细的粒度，服务通信会增加到一个开始出现负面影响的程度。**

> [!info] 建议复习原书图表：第 201 页 - 图 7-12（Too much workflow impacts fault tolerance）
> **场景：Service A 与 B 和 C 通信，Service B 与 Service C 通信，Service D 与 Service E 通信，最后 Service E 与 Service C 通信。**
> 核心结论：**如果 Service C 挂了，所有其他服务都因与 Service C 的传递依赖（transitive dependency）而变成不可运行，从而在整体容错、可用性与可靠性方面产生问题。**
>
> **有趣的是：容错本身是上一节的一个粒度拆散力 —— 然而当那些服务需要互相通信时，从容错角度看什么也没得到。**
> **拆开服务时，总是要检查这些功能是否彼此紧耦合、互相依赖。如果是，那么从业务请求的角度看整体容错就无法实现，或许最好考虑把这些服务保持在一起。**

> [!info] 建议复习原书图表：第 202 页 - 图 7-13（Too much workflow impacts overall performance and responsiveness）
> **场景：一个大型 customer 服务被拆成五个独立服务（A 到 E）。虽然每个服务都有自己的一组内聚的原子请求，但从一个 API 请求把全部客户信息集中检索到单一用户界面屏幕，在使用协同（choreography）时涉及五次独立的跳（hops）。**
> 核心结论（算术，必记）：**假设每次请求有 300 ms 的网络与安全延迟，这个单一请求仅延迟就要额外产生 1500 ms！（300 ms × 5 hops = 1500 ms）**
> **把所有服务合并成单一服务会消除该延迟，从而提高整体性能与响应性。**（使用编排 orchestration 的替代方案见第 11 章。）

> [!note] 性能维度的经验法则（原书 p202–203，必考的百分比判据）
> **一个好的经验法则是：把"需要多个服务互相通信才能完成"的请求数量纳入考量，同时考虑那些需要服务间通信的请求的关键性（criticality）。**
>
> | 场景 | 判据 | 建议 |
> |---|---|---|
> | **30% 的请求需要服务间工作流，70% 是纯原子的**（只涉及单一服务、无需额外通信） | 比例偏低 | **可能可以保持服务分离** |
> | **比例反转**（70% 需要工作流） | 比例偏高 | **考虑把它们重新合起来** |
> | **30% 中包含了"要求极快响应时间的关键请求"** | 关键性高 | **即使 70% 是纯原子的，也可能应该把服务合回去** |
>
> **这当然假设"整体性能是重要的"。对于后端功能（最终用户不在等待请求完成）的情况，有更大的回旋余地。**

> [!info] 建议复习原书图表：第 203 页 - 图 7-14（Too much workflow impacts reliability and data integrity）
> **场景：客户信息被分离到五个独立的客户 Service 中。添加一个新客户涉及全部五个客户服务的协调。而如前所述，每个服务都有自己的数据库事务。**
> 核心结论：**图中 Service A、B、C 都已提交了客户数据的一部分，但 Service D 失败了。**
> **这造成了数据一致性与数据完整性问题，因为客户数据的一部分已经被提交，并且可能已经被另一个进程对这些信息的检索所依据，甚至可能已经从这些服务之一发出了基于该数据广播某个动作的消息。**
> **无论哪种情况，这些数据要么必须通过补偿事务（compensating transactions）回滚，要么必须被标记一个特定状态以知道事务在哪里中断以便重启它。这是一个非常棘手的局面**（详见 "Transactional Saga Patterns"，p324）。
> **如果数据完整性与数据一致性对某个操作重要或关键，明智的做法可能是考虑把这些服务重新合起来。**

##### Shared Code（p203）

> [!note] 前提（原书 p203–204）
> **共享源代码是软件开发中常见（且必要）的实践。像 logging、security、utilities、formatters、converters、extractors 等功能都是共享代码的好例子。**
> **但是在分布式架构中处理共享代码时事情会变复杂，有时会影响服务粒度。**
>
> **共享代码通常包含在共享库中** —— 如 **Java 生态中的 JAR 文件、Ruby 环境中的 GEM、.NET 环境中的 DLL** —— 并且**通常在编译期绑定到一个服务**。（代码复用模式详见第 8 章。）

> [!info] 建议复习原书图表：第 204 页 - 图 7-15（A change in shared code requires a coordinated change to all services）
> **场景：图中有五个服务。虽然拆分它们可能有好的拆散力驱动力，但它们都共享一个公共的领域功能代码库（而不是公共的工具类或基础设施功能）。**
> 核心结论：**如果共享库中发生变更，这最终会 necessite（ necessitate，原书拼写如此）使用那个共享库的相应服务发生变更。**
> **我们说"最终"，是因为有时可以用共享库的版本控制来提供敏捷性与向后兼容性（见第 8 章）。**
> **因此，所有这些单独部署的服务都必须被一起变更、测试与部署。在这些情况下，明智的做法可能是把这五个服务合并成单一服务，以避免多次部署，以及避免因使用不同版本的库而导致服务功能不同步。**
>
> **后果（原书 p204）**：产生**多次部署**，以及**因使用不同版本的库而导致服务功能不同步**。

> [!warning] 重要限定：并非所有共享代码都驱动"聚合"（原书 p204）
> **并非所有共享代码的使用都会驱动粒度聚合。**
> **例如，所有服务都使用的、与基础设施相关的横切功能 —— logging、auditing、authentication、authorization、monitoring —— 不是把服务合回去（甚至退回单体架构）的好驱动力。**

> [!note] 三条把共享代码视为粒度聚合力的判据（原书 p204–205，必考）
> | 判据 | 说明 |
> |---|---|
> | **1. Specific shared domain functionality（特定的共享领域功能）** | **共享领域功能 = 包含业务逻辑的共享代码**（与基础设施相关的横切功能相对）。**建议：如果共享领域代码的百分比相对较高，就把这个因素视为一个可能的粒度聚合力。** 例：**假设一组客户相关功能（档案维护、偏好维护、添加或移除评论）的公共（共享）代码占集合代码库的 40% 以上** —— 把集合功能拆成独立服务就意味着**几乎一半的源代码位于一个只被这三个服务使用的共享库中**。**在这个例子中，明智的做法可能是：把集合性的客户相关功能连同共享代码一起保留在一个单一的整合服务中**（**特别是当共享代码频繁变更时**，见下条） |
> | **2. Frequent shared code changes（共享代码频繁变更）** | **无论共享库大小如何，对共享功能的频繁变更都要求使用该共享领域功能的服务频繁地协调变更。虽然版本控制有时可帮助缓解协调变更，但最终使用那个共享功能的服务还是需要采用最新版本。如果共享代码频繁变更，明智的做法可能是考虑合并使用那个共享代码的服务，以缓解多个部署单元之间复杂的变更协调。** |
> | **3. Defects that cannot be versioned（无法通过版本化处理的缺陷）** | **虽然版本控制可以帮助缓解协调变更、并允许向后兼容性与敏捷性（快速响应变化的能力），但有时某些业务功能必须同时应用到所有服务（例如一个缺陷或业务规则的变更）。如果这种情况频繁发生，可能是时候考虑把服务合回去以简化变更。** |

##### Data Relationships（p205）

> [!note] 前提假设（原书 p205）
> **这个聚合力驱动力假设：拆开一个服务所产生的数据不是共享的，而是在每个服务内形成紧密的限界上下文，以便利变更控制并支撑整体可用性与可靠性。**

> [!info] 建议复习原书图表：第 206 页 - 图 7-16 + 表 7-1（The database table relationships of a consolidated service / Function-to-table mapping）
> **图例约定（重要）**：
> - **指向表的实线** = **对该表的写（因而是数据所有权 data ownership）**
> - **背离表的虚线** = **对该表的只读访问**
>
> **表 7-1：功能到表的映射**（owner = 写（及相应的读）；access = 对不由该功能拥有的表的只读访问）
>
> | Function | Table 1 | Table 2 | Table 3 | Table 4 | Table 5 | Table 6 |
> |---|---|---|---|---|---|---|
> | **A** | owner | owner | | owner | | owner |
> | **B** | | | **owner** | | **access** | |
> | **C** | | | **access** | | **owner** | |

> [!info] 建议复习原书图表：第 207 页 - 图 7-17（Database table relationships impact service granularity）
> **拆分后**：Service A 拥有 tables 1、2、4、6 作为其限界上下文的一部分；**Service B 拥有 table 3**；**Service C 拥有 table 5**。
> **问题**：**Service B 中的每一个操作都需要访问 table 5（由 Service C 拥有）中的数据，而 Service C 中的每一个操作都需要访问 table 3（由 Service B 拥有）中的数据。**
> **由于限界上下文，Service B 不能直接伸手去查询 table 5，Service C 也不能直接查询 table 3。**
>
> **为什么不能？（原书 p206，关键推理）**：假设拥有 table 3 的 Service B 决定变更其业务规则，需要从 table 3 中移除一列。**这样做会破坏 Service C 以及任何其他使用 table 3 的服务。这正是限界上下文概念在微服务这类高度分布式架构中如此重要的原因。**
> **解决方式**：**Service B 必须向 Service C 索取其数据，Service C 也必须向 Service B 索取其数据，导致这些服务之间来回的服务间通信**（图 7-17 底部）。
>
> 核心结论：**基于 Service B 与 C 之间数据的这种依赖，明智的做法是把这些服务合并成单一服务，以避免与这些服务之间服务间通信相关的延迟、容错与可伸缩性问题 —— 这表明表之间的关系可以影响服务粒度。**

> [!note] 为什么把这个聚合力放在最后（原书 p207）
> **我们把这个粒度聚合力放在最后，因为它是权衡最少的那个粒度聚合力。**
> **虽然偶尔从单体系统迁移需要重构数据的组织方式，但大多数情况下，为了拆开一个服务而重新组织数据库表的实体关系是不可行的。**（拆开数据的细节见第 6 章。）

#### Finding the Right Balance（p208）

> [!note] 表 7-2：拆散力驱动力（拆开一个服务）及其理由（原书 p208）

| Disintegrator driver | Reason for applying driver |
|---|---|
| **Service scope** | **Single-purpose services with tight cohesion**（单一用途、内聚紧密的服务） |
| **Code volatility** | **Agility**（减少测试范围与部署风险） |
| **Scalability** | **Lower costs and faster responsiveness**（更低成本、更快响应） |
| **Fault tolerance** | **Better overall uptime**（更好的整体正常运行时间） |
| **Security access** | **Better security access control to certain functions**（对某些功能更好的安全访问控制） |
| **Extensibility** | **Agility**（易于添加新功能） |

> [!note] 表 7-3：聚合力驱动力（把服务合回去）及其理由（原书 p208）

| Integrator driver | Reason for applying driver |
|---|---|
| **Database transactions** | **Data integrity and consistency**（数据完整性与一致性） |
| **Workflow** | **Fault tolerance, performance, and reliability**（容错、性能与可靠性） |
| **Shared code** | **Maintainability**（可维护性） |
| **Data relationships** | **Data integrity and correctness**（数据完整性与正确性） |

> [!tip] 核心方法论（原书 p208）
> **找到恰当的服务粒度水平很难。把粒度做对的秘诀是：同时理解粒度拆散力（何时拆开服务）与粒度聚合力（何时把它们合回去），并分析两者之间相应的权衡。**
> **如前面的场景所示，这要求架构师不仅要识别权衡，还要与业务干系人紧密协作来分析这些权衡，并得出恰当的服务粒度方案。**
> **架构师可以使用这些表中的驱动力来形成"权衡陈述（trade-off statements）"，然后与产品负责人或业务发起人协作讨论并解决。**

> [!note] 三个权衡陈述范例（原书 p208–209，可直接套用的话术模板）
> **Example 1（敏捷性 vs 数据完整性）**
> - 架构师："*We want to break apart our service to isolate frequent code changes, but in doing so we won't be able to maintain a database transaction. Which is more important based on our business needs—better overall agility (maintainability, testability, and deployability), which translates to faster time-to-market, or stronger data integrity and consistency?*"
> - 项目发起人："*Based on our business needs, I'd rather sacrifice a little bit slower time-to-market to have better data integrity and consistency, so let's leave it as a single service for right now.*"
>
> **Example 2（数据一致性 vs 安全性）**
> - 架构师："*We need to keep the service together to support a database transaction between two operations to ensure data consistency, but that means sensitive functionality in the combined single service will be less secure. Which is more important based on our business needs—better data consistency or better security?*"
> - 项目发起人："*Our CIO has been through some rough situations with regard to security and protecting sensitive data, and it's on the forefront of their mind and part of almost every discussion. In this case, it's more important to secure sensitive data, so let's keep the services separate and work out how we can mitigate some of the issues with data consistency.*"
>
> **Example 3（可扩展性 vs 响应性）**
> - 架构师："*We need to break apart our payment service to provide better extensibility for adding new payment methods, but that means we will have increased workflow that will impact the responsiveness when multiple payment types are used for an order (which happens frequently). Which is more important based on our business needs—better extensibility within the payment processing, hence better agility and overall time-to-market, or better responsiveness for making a payment?*"
> - 项目发起人："*Given that I see us adding only two, maybe three more payment types over the next couple of years, I'd rather have us focus on the overall responsiveness since the customer must wait for payment processing to be complete before the order ID is issued.*"

#### Sysops Squad Saga: Ticket Assignment Granularity（p209）

> [!note] 场景（原书 p209）
> **一旦工单被客户创建并被系统接受，就必须基于 Sysops Squad 专家的技能集、位置与可用性把它派给某位专家。**
> **工单派单涉及两个主要组件**：
> - **Ticket Assignment 组件** —— **决定应该把这项工作派给哪位顾问**；
> - **Ticket Routing 组件** —— **定位该 Sysops Squad 专家、把工单转发到专家的移动设备（通过定制的 Sysops Squad 移动 App），并通过 SMS 短信通知专家有新工单被派给他**。
>
> 争议：这两个组件应实现为**单一整合服务**还是**两个独立服务**（图 7-18）。

> [!note] 双方立场（原书 p210）
> | 角色 | 立场 |
> |---|---|
> | **Taylen（技术负责人）** | **派单算法非常复杂，因此应与工单路由功能隔离** —— 这样当那些算法变更时，他不必担心所有路由功能。**变更频率：他每月至少对这些算法应用 2 到 3 次变更**。他读了 **volatility-based decomposition**，认为这个情况完美契合 |
> | **Skyler** | 反对：如果拆成两个服务，它们之间需要持续通信；而且**派单与路由其实是一个功能，不是两个** |
>
> **Addison 的关键提问与推理（原书 p210–211）**：
> - 问：**"What happens in the current functionality if a ticket can't be routed to the expert?"** → Taylen：**"Then another expert is selected."**
> - 推理：**如果派单与路由是两个独立服务，那么路由服务将不得不回传给派单服务，告知无法定位该专家并请它另选一位。那是两个服务之间大量的协调。**
> - 收口提议：**"Can we all agree that the assignment and routing are two separate activities, but are tightly bound synchronously to each other? Meaning, one function cannot exist without the other?"**（两个独立活动，但彼此同步紧密绑定 —— 一个功能不能脱离另一个而存在）→ 双方同意。
> - 权衡问题：**"Which is more important—isolating the assignment functionality for change control purposes, or combining assignment and routing into a single service for better performance, error handling, and workflow control?"**
>
> **最终方案（折中，很实用）**：**在单一服务内创建三个不同的架构组件，用代码中的独立命名空间划分 assignment、routing 与 shared code** —— 既保持了单一服务（性能好、错误处理与工作流控制好），又满足了 Taylen 隔离派单代码的诉求。

> [!note] 完整 ADR 实例（原书 p211–212，原样保留）
> **ADR: Consolidated Service for Ticket Assignment and Routing**
>
> **Context**
> Once a ticket is created and accepted by the system, it must be assigned to an expert and then routed to that expert's mobile device. This can be done through a single consolidated ticket assignment service or separate services for ticket assignment and ticket routing.
>
> **Decision**
> We will create a single consolidated ticket assignment service for the assignment and routing functions of the ticket.
> - Tickets are immediately routed to the Sysops Squad expert once they are assigned, so these two operations are tightly bound and dependent each other.
> - Both functions must scale the same, so there are no throughput differences between these services, nor is back-pressure needed between these functions.
> - Since both functions are fully dependent on each other, fault tolerance is not a driver for breaking these functions apart.
> - Making these functions separate services would require workflow between them, resulting in performance, fault tolerance, and possible reliability issues.
>
> **Consequences**
> Changes to the assignment algorithm (which occur on a regular basis) and changes to the routing mechanism (infrequent change) would require testing and deployment of both functions, resulting in increased testing scope and deployment risk.

> [!note] Addison 的金句（原书 p211）
> **"it's not about winning, it's about analyzing the trade-offs to arrive at the most appropriate solution; that's all."**
> （这不是关于谁赢，而是关于分析权衡以得出最恰当的方案；仅此而已。）

#### Sysops Squad Saga: Customer Registration Granularity（p212）

> [!note] 场景（原书 p212）
> **客户必须注册到系统才能获得 Sysops Squad 支持计划的访问权。注册期间客户必须提供：**
> - **档案信息**（姓名、地址、如适用的公司名称等）
> - **信用卡信息**（按月计费）
> - **密码与安全问题信息**
> - **希望纳入 Sysops Squad 支持计划的已购产品清单**
>
> **三个候选方案（图 7-19）：**
> | 方案 | 内容 |
> |---|---|
> | A | **单一整合的 Customer Service**，包含所有客户信息 |
> | B | **每项功能一个独立服务** —— Profile 服务、Credit Card 服务、Password 服务、Supported Product 服务 |
> | C（Skyler 的方案，他有 **PCI** 与 **PII** 数据经验） | **只有两个服务** —— **Profile 服务**（含档案与产品信息）+ **独立的 Customer Secure 服务**（含信用卡与密码信息） |

> [!note] 与业务方/安全专家的权衡会议（原书 p213–215）
> | 角色 | 立场 |
> |---|---|
> | **Sam（Penultimate Electronics 安全专家）** | **信用卡与密码信息必须安全**。认为**拆分服务能对这类敏感信息提供更好的安全访问控制** |
> | **Parker（产品负责人）** | **"All of the customer information is either saved in the database, or it's not."** —— **绝对不能出现"有客户记录却没有对应信用卡或密码记录"的情况，永远不行**（all-or-nothing 需求） |
> | **Austen（架构师）** | 指出：只有一个客户注册 API 到后端，**如果拆成独立服务，注册客户时它们全部必须被协调在一起，这将需要一个分布式事务**；**无法把所有数据作为一个原子工作单元同步在一起** |
>
> **Austen 的破局提问**：
> 1. **"The credit card information is tokenized in the database, right?"** → Sam：**"Tokenized and encrypted."**
> 2. **"And the password information?"** → Sam：**"The same."**
> 3. 结论：**"so it seems to me that what we really need to focus on here is controlling access to the password and credit card information separate from the other customer-related requests."**（真正需要关注的是**控制对密码与信用卡信息的访问**，使其与获取/更新档案信息等请求分离。）
> 4. Sam 追问：**"Are you using the Tortoise security libraries to secure the API calls?"** → Austen：**我们不仅在 API 层使用这些库，还在每个服务内部通过 service mesh 控制访问，本质上是双重检查。**
> 5. Sam：**"OK, I'm good with a single service providing you use the Tortoise security framework."**
> 6. Parker：**"Me too, providing we can still have the all-or-nothing customer registration process."**

> [!note] 关键学习点（原书 p215，Parker 的观察 —— 架构 vs 设计的经典区分）
> **Parker 注意到 Austen 是通过"引导对话"而非"控制对话"来主持会议的。这是架构师在识别、理解与协商权衡时的重要一课。**
> **Parker 也因此更好地理解了 design 与 architecture 的区别**：
> **安全性可以通过设计来控制（使用带特殊加密的定制库），而不必通过架构（把功能拆成独立部署单元）。**

> [!note] 完整 ADR 实例（原书 p215–216，原样保留）
> **ADR: Consolidated Service for Customer-Related Functionality**
>
> **Context**
> Customers must register with the system to gain access to the Sysops Squad support plan. During registration, customers must provide profile information, credit card information, password information, and products purchased. This can be done through a single consolidated customer service, a separate service for each of these functions, or a separate service for sensitive and nonsensitive data.
>
> **Decision**
> We will create a single consolidated customer service for profile, credit card, password, and products supported.
> - Customer registration and unsubscribe functionality requires a single atomic unit of work.
> - A single service would support ACID transactions to meet this requirement, whereas separate services would not.
> - Use of the Tortoise security libraries in the API layer and the service mesh will mitigate security access risk to sensitive information.
>
> **Consequences**
> - We will require the Tortoise security library to ensure security access in both the API gateway and the service mesh.
> - Because it's a single service, changes to source code for profile info, credit card, password, or products purchased will increase testing scope and increase deployment risk.
> - The combined functionality (profile, credit card, password, and products purchased) will have to scale as one unit.
> - The trade-off discussed in a meeting with the product owner and security expert is transactionality versus security. Breaking the customer functionality into separate services provides better security access, but doesn't support the "all-or-nothing" database transaction required for customer registration or unsubscribing. However, the security concerns are mitigated through the use the custom Tortoise security library.

> [!question] 第 7 章自测
> 1. modularity 与 granularity 的词典定义与本书用法分别是什么？
> 2. 度量服务粒度的两个客观指标是什么？为什么不用代码行数？
> 3. 六个粒度拆散力是什么？各自的判别问题与"应用理由"（表 7-2）？
> 4. 四个粒度聚合力是什么？各自的"应用理由"（表 7-3）？
> 5. Notification Service 的变更频率与吞吐量数字分别是多少？
> 6. 为什么"Email Service + Other Notification Service"是糟糕的命名？通用原则是什么？
> 7. 5 次跳 × 300 ms = ? 这个例子说明什么？30%/70% 经验法则是什么？
> 8. 把共享代码视为聚合力的三条判据是什么？40% 阈值指什么？
> 9. 表 7-1 的 owner / access 图例含义？为什么 B 与 C 应合并？
> 10. Ticket Assignment 与 Customer Registration 两个案例各自的权衡是什么？最终决策与理由？

---

## Part II. Putting Things Back Together（p217）

> [!abstract] Part II 主线
> 引用 **Larry Constantine**：**"Attempting to divide a cohesive module would only result in increased coupling and decreased readability."**（试图拆分一个有内聚的模块，只会导致耦合增加与可读性下降。）
>
> **一旦系统被拆开，架构师经常发现有必要把它重新缝合起来，以使其作为一个有内聚的整体工作。**
>
> **Part I 是关于结构（structure）；Part II 是关于通信（communication）。一旦架构师理解了结构以及导致该结构的那些决策，就该思考这些结构部件之间如何交互了。**
>
> Part II 覆盖的难题（原书 p217）：
> - managing service communication（服务通信管理）
> - contracts（契约）
> - distributed workflows（分布式工作流）
> - distributed transactions（分布式事务）
> - **数据所有权**（data ownership）
> - data access（数据访问）
> - analytical data（分析型数据）

---

### 第 8 章 Reuse Patterns（p219）

> [!abstract] 本章主线
> **代码复用是软件开发的常态，在分布式架构中必须被正面处理。**
> 本章介绍四种在分布式架构中管理代码复用的技术：**① 代码复制（replicating code）② 共享库（shared libraries）③ 共享服务（shared services）④ 服务网格中的 Sidecar**。
> **对每一种方案，我们都讨论其 pros、cons 与 trade-offs。**

> [!note] 背景与立场（原书 p219–220）
> **虽然开发者应努力限制分布式架构中的代码复用量，但它终究是软件开发中的一个事实，必须被处理，在分布式架构中尤其如此。**
>
> **在微服务与 serverless 这类高度分布式架构中，架构师常抛出 "reuse is abuse!" 与 "share nothing!" 这样的口号**，试图减少这类架构中的共享代码量。
> **这些环境中的架构师甚至会用与著名的 DRY 原则（Don't Repeat Yourself）相对的缩写 —— WET（Write every time 或 Write everything twice）—— 来提供反制建议。**

> [!info] 建议复习原书图表：第 220 页 - 图 8-1（Code reuse is a hard part of distributed architecture）
> 核心结论：**在大多数单体架构中，代码复用几乎不需要多加考虑 —— 只需 import 或自动注入共享的类文件即可；但在分布式架构中，事情变得有点复杂，关于"如何处理共享功能"的问题随之产生。**

#### Code Replication（p221）

> [!note] 机制（原书 p221）
> **在代码复制中，共享代码被复制到每个服务（更确切地说，每个服务的源代码仓库）中**，从而**完全避免了代码共享**（图 8-2）。
> **虽然这听起来可能很疯狂，但这项技术在微服务的早期流行起来** —— 当时**围绕限界上下文概念产生了大量困惑与误解**，因此驱动了创建"share nothing architecture（无共享架构）"的冲动。
> **理论上，代码复制在当时看起来是减少代码共享的好方法，但在实践中它很快就崩塌了。**

> [!warning] 风险（原书 p221）
> **虽然代码复制如今已不常用，但它仍然是一种解决跨多个分布式服务代码复用的有效技术。**
> **这项技术应以极度谨慎的态度对待，理由显而易见：如果发现代码中有 bug，或需要对代码做重要变更，那么更新所有包含该复制代码的服务将非常困难且耗时。**

> [!note] 适用场景与示例（原书 p221–222，代码原样保留）
> **这项技术有时能派上用场，特别是对于大多数（或所有）服务都需要的、高度静态的、一次性的（one-off）代码。**
> 例：以下 **Java 代码（Example 8-1）**与对应的 **C# 代码（Example 8-2）**，用于标识服务中代表服务入口点的类（通常是服务内的 restful API 类）：

```java
// Example 8-1. Source code defining a service entry point annotation (Java)
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
public @interface ServiceEntrypoint {}
/* Usage:
@ServiceEntrypoint
public class PaymentServiceAPI {
   ...
}
*/
```

```csharp
// Example 8-2. Source code defining a service entry point attribute (C#)
[AttributeUsage(AttributeTargets.Class)]
class ServiceEntrypoint : Attribute {}
/* Usage:
[ServiceEntrypoint]
class PaymentServiceAPI {
   ...
}
*/
```

> **注意 Example 8-1 中的源代码实际上完全不包含任何功能。该注解只是一个标记（marker 或 tag），用于把某个特定类标识为代表服务入口点。然而，这个简单的注解对于放置关于某个特定服务的其他元数据注解非常有用，包括服务类型、领域、限界上下文等**（这些元数据自定义注解的描述见 Kevlin Henney 与 Trisha Gee 的《97 Things Every Java Programmer Should Know》(O'Reilly) 第 89 章）。
>
> **这类源代码是复制的好候选，因为它是静态的、不包含任何 bug（并且将来很可能也不会）。如果这是一个独特的一次性类，那么把它复制到每个服务的代码仓库，而不是为它创建一个共享库，可能是值得的。**
> **话虽如此，我们通常鼓励在选择代码复制技术之前，先研究本章介绍的其他代码共享技术。**

##### Trade-Offs（p222）

> [!note] 表 8-1：代码复制技术的权衡（原书 p222）
>
> | Advantages | Disadvantages |
> |---|---|
> | **Preserves the bounded context**（保留限界上下文） | **Difficult to apply code changes**（难以应用代码变更） |
> | **No code sharing**（无代码共享） | **Code inconsistency across services**（跨服务的代码不一致） |
> | **No versioning capabilities across services**（跨服务无版本控制能力） | |

##### When to Use（p223）

> [!note] 适用判据
> **当开发者拥有简单的静态代码（如注解、特性、简单的公共工具类等），且它是① 一个一次性的类，或 ② 不太可能因为缺陷或功能变更而改变的代码时，复制技术是一种好方法。**
> **然而，如前所述，我们鼓励在拥抱代码复制技术之前先探索其他代码复用选项。**
>
> **迁移场景下的特殊用法（原书 p223）**：**在从单体架构迁移到分布式架构时，我们还发现复制技术有时适用于公共的静态工具类。**
> 例：**通过把一个 `Utility.cs` C# 类复制到所有服务，每个服务现在可以移除（或增强）`Utility.cs` 类以适应其特定需求，从而消除不必要的代码，并允许该工具类针对每个特定上下文演进（类似于第 3 章描述的战术分叉技术）。**
> **同样，这项技术的风险是：由于代码为每个服务复制了一份，缺陷或变更很难传播到所有服务。**

#### Shared Library（p223）

> [!note] 机制（原书 p223）
> **共享代码最常见的技术之一是使用共享库。共享库是一个外部工件（如 JAR 文件、DLL 等），包含被多个服务使用的源代码，通常在编译期绑定到该服务**（图 8-3）。
> **虽然共享库技术看起来简单直接，但它也有其一堆复杂性与权衡，其中首当其冲的就是共享库粒度与版本控制。**

##### Dependency Management and Change Control（p224）

> [!note] 核心考点：共享库粒度的两个相反作用力（原书 p224）
> **与服务粒度（第 7 章讨论）类似，共享库的粒度也存在权衡。构成共享库权衡的两个相反作用力是：依赖管理（dependency management）与变更控制（change control）。**

> [!info] 建议复习原书图表：第 224 页 - 图 8-4（Changes to coarse-grained shared libraries impact multiple services but keep dependencies low）
> **粗粒度共享库**：**依赖管理相对直接（每个服务使用单一共享库），但变更控制不是。**
> 核心结论：**如果粗粒度共享库中的任何一个类文件发生变更，每个服务 —— 无论它在意与否 —— 最终都必须采用该变更，因为共享库会版本弃用（version deprecation）。**
> **这强制了对所有使用该库的服务进行不必要的重新测试与重新部署，从而显著增加共享库变更的整体测试范围。**

> [!info] 建议复习原书图表：第 225 页 - 图 8-5（Changes to fine-grained shared libraries impact fewer services but increase dependencies）
> **把共享代码拆成更小的、基于功能的共享库（如 security、formatters、annotations、calculators 等）对变更控制与整体可维护性更好，但不幸的是在依赖管理方面会造成一团乱麻。**
> 核心结论：**共享类 C7 的变更只影响 Service D 与 Service E，但管理共享库与服务之间的依赖矩阵很快就看起来像一个 big ball of distributed mud（或有人称之为 distributed monolith）。**

> [!warning] 决策判据与建议（原书 p225，必考）
> **共享库粒度的选择在只有少量服务时可能不太重要，但随着服务数量增加，变更控制与依赖管理相关的问题也随之增加。**
> **想象一个有 200 个服务和 40 个共享库的系统 —— 它会很快变得过于复杂且难以维护。**
>
> **鉴于变更控制与依赖管理的这些权衡，我们的建议是：通常避免大型的粗粒度共享库，并尽可能争取更小的、按功能划分的库 —— 也就是在依赖管理之上更偏向变更控制。**
> 例：**把相对静态的功能（如 formatters 与 security（认证与授权））切分到它们自己的共享库中，可以隔离这段静态代码，从而减少测试范围以及其他共享功能不必要的版本弃用部署。**

##### Versioning Strategies（p225）

> [!note] 首要建议
> **我们关于共享库版本控制的一般建议是：始终使用版本控制！为共享库做版本控制不仅提供向后兼容性，还提供高水平的敏捷性 —— 快速响应变化的能力。**
>
> **示例（原书 p225–226）**：一个包含公共字段校验规则的共享库 **`Validation.jar`** 被 **10 个服务**使用。假设其中一个服务需要立即变更某条校验规则。
> - **有版本控制**：**需要变更的那个服务可以立即纳入新的 `Validation.jar` 版本并马上部署到生产，而对其他 9 个服务没有任何影响。**
> - **没有版本控制**：**在进行共享库变更时，全部 10 个服务都必须被测试与重新部署**，从而**增加共享库变更的时间与协调量（因而敏捷性更低）**。

> [!warning] 版本控制的隐藏复杂性（原书 p226，金句）
> **虽然前面的建议看起来显而易见，但版本控制中存在权衡与隐藏的复杂性。事实上，版本控制可能如此复杂，以至于你的作者们常把版本控制视为分布式计算的第九个谬误："versioning is simple"（版本控制很简单）。**
>
> **复杂性 1：沟通版本变更。** 在拥有多个团队的高度分布式架构中，**往往很难把共享库的版本变更沟通出去。其他团队怎么知道 `Validation.jar` 刚升到 1.5 版？变更了什么？哪些服务受影响？哪些团队受影响？**
> **即使有管理共享库、版本与变更文档的大量工具（如 JFrog Artifactory），版本变更仍然必须被协调并在正确的时间沟通给正确的人。**
>
> **复杂性 2：旧版本的弃用（deprecation）—— 在某个日期之后移除不再支持的版本。弃用策略从"定制的"（针对单个共享库）一直到"全局的"（针对所有共享库）。两种方法都涉及权衡：**

| 弃用策略 | 做法 | 优点 | 缺点 |
|---|---|---|---|
| **Custom deprecation strategy（定制弃用策略）** | **为每个共享库单独指定弃用策略** | **通常是更理想的方法，因为各个库的变更速率不同**。例：**如果 `Security.jar` 不经常变更，只维护两三个版本是合理策略**；**但如果 `Calculators.jar` 每周变更，只维护两三个版本就意味着所有使用该库的服务都要按月（甚至按周）纳入更新版本 —— 造成大量不必要的频繁重测与重部署。因此，鉴于变更频率，维护 10 个 `Calculators.jar` 版本会是更合理的策略** | **必须有人维护与跟踪每个共享库的弃用 —— 这有时是一项令人生畏的任务，绝对不适合胆小者** |
| **Global deprecation strategy（全局弃用策略）** | **规定所有共享库，无论变更速率如何，都不支持超过一定数量的向后版本（例如四个）** | **更简单**，易于维护与治理 | **不太有效** —— **可能造成显著的 churn（持续的重测与重部署）**，仅仅为了与频繁变更的共享库的最新版本保持兼容。**这会把团队逼疯，并显著降低整体团队速度与生产力** |

> [!warning] 无论哪种弃用策略都会失效的情况（原书 p227）
> **无论使用哪种弃用策略，共享代码中的严重缺陷或破坏性变更会使任何弃用策略失效，导致所有服务同时（或在很短时间内）采用共享库的最新版本。**
> **这是我们建议保持共享库尽可能细粒度、并避免那种包含系统全部共享功能的粗粒度 `SharedStuff.jar` 类型库的另一个原因。**

> [!tip] 最后一条版本控制建议（原书 p227）
> **在指定服务需要哪个版本的库时，避免使用 `LATEST` 版本。**
> **我们的经验是：使用 `LATEST` 版本的服务在做快速修复或紧急热部署到生产时会遇到问题，因为 `LATEST` 版本中的某些东西可能与服务不兼容，从而给团队发布服务到生产带来额外的开发与测试工作。**

##### Trade-Offs（p227）

> [!note] 表 8-2：共享库技术的权衡（原书 p227）
>
> | Advantages | Disadvantages |
> |---|---|
> | **Ability to version changes**（能够版本化变更） | **Dependencies can be difficult to manage**（依赖可能难以管理） |
> | **Shared code is compile-based, reducing runtime errors**（共享代码基于编译，减少运行时错误） | **Code duplication in heterogeneous codebases**（异构代码库中的代码重复） |
> | **Good agility for shared code changes**（对共享代码变更有良好的敏捷性） | **Version deprecation can be difficult**（版本弃用可能困难） |
> | | **Version communication can be difficult**（版本沟通可能困难） |

##### When To Use（p227）

> [!note] 适用判据
> **共享库技术适用于同构环境（homogeneous environments），且共享代码变更为低到中等的情况。**
> **版本控制的能力（虽然有时复杂）允许在进行共享代码变更时获得良好的敏捷性水平。**
> **因为共享库通常在编译期绑定到服务，所以性能、可伸缩性与容错等运维特性不受影响；并且由于版本控制，用公共代码的变更弄坏其他服务的风险很低。**

#### Shared Service（p228）

> [!note] 机制（原书 p228）
> **使用共享库来实现公共功能的主要替代方案是改用共享服务。共享服务技术（图 8-6）通过把共享功能放进一个单独部署的服务中来避免复用。**
>
> **共享服务技术的一个区分性因素是：共享代码必须是组合（composition）的形式，而不是继承（inheritance）。**
> **虽然从源代码设计角度看，关于"组合 vs 继承"有很多争论**（见 Thoughtworks 文章 "Composition vs. Inheritance: How to Choose" 与 Martin Fowler 的文章 "Designed Inheritance"），**但从架构角度看，在选择代码复用技术时，组合与继承是有区别的，对共享服务技术尤其如此。**
>
> **过去，共享服务是解决分布式架构中共享功能的常见方法。对共享功能的变更不再需要重新部署服务；相反，由于变更被隔离在一个独立服务中，它们可以在不重新部署其他需要该共享功能的服务的情况下被部署。**
> **但与软件架构中的一切一样，使用共享服务涉及许多权衡：变更风险（change risk）、性能、可伸缩性与容错。**

##### Change Risk（p229）

> [!info] 建议复习原书图表：第 229 页 - 图 8-7（Shared functionality changes are isolated to only the shared service）
> **好处**：**使用共享服务技术变更共享功能变成一把双刃剑。如图 8-7 所示，变更共享功能只需修改一个独立服务（如一个折扣计算器）中包含的共享代码、重新部署该服务，然后 —— 瞧 —— 这些变更现在对所有服务可用，而无需重新测试与重新部署任何其他需要该共享功能的服务。**

> [!info] 建议复习原书图表：第 229 页 - 图 8-8（Changes to a shared service can break other services at runtime）
> **代价（核心结论）**：**问题当然是：对共享服务的变更是一个运行时变更（runtime change），而共享库技术下是编译期变更（compile-based change）。**
> **因此，共享服务中的一个"简单"变更实际上可以把整个系统搞垮。**

> [!note] 共享服务的版本控制难题（原书 p230）
> **这必然把版本控制话题推到前台。在共享库技术中，版本控制通过编译期绑定来管理，显著降低了共享库变更相关的风险。但是，如何为一个简单的共享服务变更做版本控制？**
>
> **第一反应当然是使用 API endpoint versioning（API 端点版本控制）—— 换句话说，为共享服务的每次变更创建一个包含新版本的新端点**，如 Example 8-3：

```
# Example 8-3. Discount calendar with versioning for shared service endpoint
app/1.0/discountcalc?orderid=123
app/1.1/discountcalc?orderid=123
app/1.2/discountcalc?orderid=123
app/1.3/discountcalc?orderid=123
latest change -> app/1.4/discountcalc?orderid=123
```

> **不难看出这种做法产生的问题：**
> 1. **访问折扣计算器服务的各个服务（或每个服务的对应配置）必须变更以指向正确的版本。**
> 2. **团队应该在什么时候创建一个新的 API 端点？一个简单错误消息变更呢？一个新的计算呢？** → **版本控制在这一点上开始变得很大程度上主观，而使用共享服务的服务仍然必须变更以指向正确的端点。**
> 3. **API 端点版本控制的另一个问题是：它假设对共享服务的所有访问都是通过网关的 RESTful API 调用或点对点通信。然而在某些情况下，通过服务间通信访问共享服务常通过其他类型的协议完成，如消息传递（messaging）与 gRPC（除 RESTful API 调用之外）。这进一步使变更的版本控制策略复杂化，使跨多种协议协调版本变得困难。**
>
> **底线：使用共享服务技术时，对共享服务的变更本质上是运行时的，因此比共享库承担更大的风险。虽然版本控制可以帮助降低这种风险，但它比共享库的版本控制复杂得多，难以应用与管理。**

##### Performance（p231）

> [!info] 建议复习原书图表：第 231 页 - 图 8-9（Shared service introduces network and security latency）
> 核心结论：**因为需要共享功能的服务必须对共享服务发起一次服务间调用，性能因网络延迟（以及安全延迟，假设到共享服务的端点是安全的）而受到影响。这个权衡在共享库技术中不存在。**
>
> **缓解手段**：**使用 gRPC 可以通过显著降低网络延迟来缓解部分性能问题；使用异步协议（如消息传递）也可以。**
> **使用消息传递时，需要共享功能的服务可以通过一个请求队列发出请求，执行其他工作，然后在需要时通过一个独立的回复队列、使用 correlation ID 检索结果**（消息传递技术的更多信息见 Mark Richards 等人的《Java Message Service, Second Edition》(O'Reilly)）。

##### Scalability（p232）

> [!info] 建议复习原书图表：第 232 页 - 图 8-10（Shared services must scale as dependent services scale）
> 核心结论：**共享服务技术的另一个缺点是：共享服务必须随使用它的服务一起伸缩。当多个服务并发访问同一个共享服务时，这有时会是一团难管的乱麻。**
> **而共享库技术没有这个问题，因为共享功能在编译期就包含在服务内部。**

##### Fault Tolerance（p232）

> [!info] 建议复习原书图表：第 233 页 - 图 8-11（Shared services introduce fault-tolerance issues）
> 核心结论：**虽然容错问题通常可以通过服务的多个实例来缓解，但在使用共享服务技术时它仍是一个需要考量的权衡。如果共享服务变得不可用，需要共享功能的服务就会变成不可运行状态，直到共享服务恢复可用。**
> **共享库技术没有这个问题，因为共享功能在编译期包含在服务中，因而通过标准的方法或函数调用来访问。**

##### Trade-Offs（p233）

> [!note] 表 8-3：共享服务技术的权衡（原书 p233）
>
> | Advantages | Disadvantages |
> |---|---|
> | **Good for high code volatility**（适合高代码易变性） | **Versioning changes can be difficult**（变更的版本控制可能困难） |
> | **No code duplication in heterogeneous codebases**（异构代码库中无代码重复） | **Performance is impacted due to latency**（性能因延迟受影响） |
> | **Preserves the bounded context**（保留限界上下文） | **Fault tolerance and availability issues due to service dependency**（因服务依赖导致的容错与可用性问题） |
> | **No static code sharing**（无静态代码共享） | **Scalability and throughput issues due to service dependency**（因服务依赖导致的可伸缩性与吞吐量问题） |
> | | **Increased risk due to runtime changes**（因运行时变更而风险增加） |
>
> **总结句（原书 p232）**：**虽然共享服务技术保留了限界上下文，并且适合频繁变更的共享代码，但性能、可伸缩性与可用性等运维特性会受损。**

##### When to Use（p234）

> [!note] 适用判据
> **共享服务技术适用于高度 polyglot 的环境（具有多种异构语言与平台的环境），也适用于共享功能往往经常变更的情况。**
> **虽然共享服务中的变更整体上往往比共享库技术敏捷得多，但要小心运行时副作用，以及对需要该共享功能的服务所带来的风险。**

#### Sidecars and Service Mesh（p234）

> [!note] 开篇：运维耦合（operational coupling）的"it depends"（原书 p234）
> **也许架构师对任何问题最常见的回答都是"It depends!"（看情况！）** —— **分布式架构中没有哪个问题比运维耦合（operational coupling）更能说明这种模糊性。**
>
> **微服务架构的设计目标之一是高度解耦，常体现为这条建议："Duplication is preferable to coupling."（重复优于耦合。）**
> 例：**假设两个 Sysops Squad 服务需要传递客户信息，而 DDD 的限界上下文坚持实现细节对服务保持私有。于是常见的解决方案是：允许每个服务拥有自己对 `Customer` 这类实体的内部表示，并以松耦合的方式（如 JSON 中的 name-value 对）传递该信息。**
> **注意这允许每个服务随意更改其内部表示，包括技术栈，而不会破坏集成。**
>
> **架构师通常不赞成重复代码，因为它会导致同步问题、语义漂移（semantic drift）和一大堆其他问题 —— 但有时存在比重复的问题更糟糕的作用力，而微服务中的耦合常常就是这样。**
> **因此，在微服务架构中，对"我们应该重复还是耦合到某种能力？"这个问题的答案很可能是"重复"；而在另一种架构风格（如 service-based architecture）中，正确答案很可能是"耦合"。看情况！**

> [!note] 真正的难题（原书 p234–235）
> **设计微服务时，架构师已经接受了"为实现解耦而重复实现"这一现实。但是，那些从高耦合中获益的能力该怎么办？**
> **例如，考虑常见的运维能力：监控（monitoring）、日志（logging）、认证与授权（authentication and authorization）、断路器（circuit breakers），以及每个服务都应该具备的一大堆其他运维能力。**
> **但让每个团队自己去管理这些依赖，往往会陷入混乱。**
> 例：**像 Penultimate Electronics 这样的公司试图标准化一个统一的监控方案，以便更容易地把各种服务投入运维。然而，如果每个团队都负责为其服务实现监控，运维团队如何能确定他们做到了？还有统一升级之类的问题 —— 如果监控工具需要在整个组织内升级，各团队如何协调？**

> [!info] 建议复习原书图表：第 235 页 - 图 8-12（The Hexagonal pattern separated domain logic from technical coupling）
> **Sidecar 模式基于 Alistair Cockburn 定义的、更早的架构模式 —— 六边形架构（hexagonal architecture）。**
> - **我们今天所称的领域逻辑（domain logic）位于六边形的中心**，周围是**通往生态系统其他部分的端口与适配器（ports and adaptors）** —— **事实上这个模式也被称为 Ports and Adaptors 模式**。
> - **与微服务的相似性**：虽然比微服务早了若干年，这个模式与现代微服务有相似之处。
> - **一个显著差异：数据保真度（data fidelity）。** **六边形架构把数据库当作另一个可以被插拔的适配器；但 DDD 的一个洞见表明：数据 schema 与事务性应该在内部 —— 就像微服务一样。**

> [!info] 建议复习原书图表：第 236 页 - 图 8-13 与图 8-14
> **Sidecar 模式利用与六边形架构相同的概念：把领域逻辑与技术（基础设施）逻辑解耦。**
> - **图 8-13**：两个微服务，每个服务都包含**运维关注点（图中服务下方较大的组件）与领域关注点（图中服务上方标为 "domain" 的方框）之间的划分**。
> - **如果架构师希望在运维能力上取得一致性，那些可分离的部分就进入一个 sidecar 组件** —— **隐喻性地以附着在摩托车上的挎斗（sidecar）命名**，**其实现要么是跨团队的共享职责，要么由一个集中式基础设施团队管理**。
> - **如果架构师可以假设每个服务都包含这个 sidecar，它就形成一个跨服务一致的运维接口，通常通过 service plane（服务平面）连接**（图 8-14）。

> [!info] 建议复习原书图表：第 237 页 - 图 8-15（A service mesh is an operational link among services）
> 核心结论：**如果架构师与运维可以安全地假设每个服务都包含 sidecar 组件（由适应度函数治理），它就形成一个 service mesh（服务网格）** —— **每个服务右侧的方框全部互连，形成一个"网格（mesh）"。**
> **拥有网格让架构师与 DevOps 能够创建仪表盘、控制规模等运维特性，以及一大堆其他能力。**

> [!note] Sidecar 对治理的价值（原书 p237）
> **Sidecar 模式让企业架构师这样的治理组织对"过多的 polyglot 环境"拥有合理的约束（reasonable restraint）：**
> - **微服务的优势之一是依赖集成而非公共平台，允许团队逐个服务地选择正确的复杂度与能力水平。**
> - **然而，随着平台数量激增，统一治理变得更加困难。**
> - **因此，团队常把服务网格的一致性作为驱动力，用以在多异构平台之间支撑基础设施及其他横切关注点。**
> 例：**如果没有服务网格，企业架构师想围绕一个统一监控方案统一起来，那么团队就必须为每个支持该方案的平台构建一个 sidecar。**

> [!note] Sidecar 是一种**正交复用模式**（原书 p238）
> **Sidecar 模式不仅代表一种把运维能力从领域中解耦的方法 —— 它还是一种正交复用模式（orthogonal reuse pattern），用以处理特定种类的耦合。**
> **架构解决方案常常需要多种类型的耦合，例如我们当前的例子：领域耦合 vs 运维耦合。**
> **正交复用模式提供了一种"与架构中一个或多个接缝（seams）相逆"的方式来复用某个方面。**
> 例：**微服务架构是围绕领域组织的，但运维耦合需要横切这些领域。Sidecar 允许架构师把这些关注点隔离在一个横切的、但一致的架构层中。**

> [!note] Orthogonal Coupling（正交耦合，原书 p238，边栏定义）
> **在数学中，两条线如果以直角相交则为正交（orthogonal），这也意味着独立（independence）。**
> **在软件架构中，架构的两个部分可能是正交耦合的（orthogonally coupled）：两个不同的目的，但仍必须相交以形成一个完整的解决方案。**
> **本章中明显的例子是像监控这样的运维关注点 —— 它是必需的，但独立于领域行为（如目录结账）。**
> **识别正交耦合让架构师能够找到使关注点之间纠缠最少的交点（intersection points）。**

##### Trade-Offs（p238）

> [!note] 表 8-4：Sidecar 模式 / 服务网格技术的权衡（原书 p238）
>
> | Advantages | Disadvantages |
> |---|---|
> | **Offers a consistent way to create isolated coupling**（提供一致的方式来创建隔离的耦合） | **Must implement a sidecar per platform**（必须为每个平台实现一个 sidecar） |
> | **Allows consistent infrastructure coordination**（允许一致的基础设施协调） | **Sidecar component may grow large/complex**（Sidecar 组件可能变得很大/很复杂） |
> | **Ownership per team, centralized, or some combination**（所有权可以按团队、集中式、或某种组合） | |

##### When to Use（p239）

> [!note] 适用判据
> **Sidecar 模式与服务网格提供了一种干净的方式，把某种横切关注点铺展到分布式架构中，并且可以被运维耦合之外的东西使用（见第 14 章）。**
> **它提供了 Gang of Four《Design Patterns》(Addison Wesley) 中装饰器设计模式（Decorator Design Pattern）的架构等价物 —— 它允许架构师"装饰"横跨分布式架构的行为，独立于正常的连接性。**

#### Sysops Squad Saga: Common Infrastructure Logic（p239）

> [!note] 触发问题（原书 p239–240）
> Sydney 与 Taylen 正在整合共享库，发现**出现了重复的日志消息 —— 看起来是共享库在写日志，而服务自己也在写日志**。
> **Addison 的定性**：**"We've bumped into operational shared behavior."**（我们撞上了运维共享行为。）**日志只是其中之一，还有监控、服务发现、断路器，甚至一些工具函数（如几个团队在共享的 JSON toXML 库）。**
> → 解法：**正在实施一个带 sidecar 组件的服务网格，把这些公共行为放进 sidecar。**

> [!warning] 核心原则（原书 p240，Addison 的原话，必考）
> **"The intent of the service mesh and sidecar is to consolidate operational coupling, not domain coupling."**
> （服务网格与 sidecar 的意图是**整合运维耦合，而不是领域耦合**。）
>
> **运维耦合（operational coupling）包括**：**logging、monitoring、service discovery、authentication and authorization 等等** —— **基本上涵盖了基础设施中所有没有领域职责的"管道（plumbing）"部分。**
> **但你绝不应该把领域共享组件（如 `Address` 或 `Customer` 类）放进 sidecar。**

> [!note] 为什么领域类不该放进 sidecar（原书 p240–241，Addison 的推理）
> | 论点 | 内容 |
> |---|---|
> | **耦合** | **"now you are increasing coupling in exactly the way we try to avoid in microservices. In most architectures, a single implementation of that service would be shared across the teams that need it. However, in microservices, that creates a coupling point, tying several services together in an undesirable way — if one team changes the shared code, every team must coordinate with that change."** **如果 `Address` 类变更，而两个服务都依赖它，它们都必须变 —— 这就是耦合的定义。我们用契约来处理这些问题。** |
> | **尺寸** | **"we don't want the sidecar to become the biggest part of the architecture."**（我们不想让 sidecar 成为架构中最大的部分。） |
>
> **注意原书的诚实表述**（原书 p240–241）：**"the architects could decide to put the shared library in the sidecar — it is, after all a technical capability. Neither answer is unambiguously correct, making this an architect decision and worthy of trade-off analysis."**
> （架构师**也可以**决定把共享库放进 sidecar —— 毕竟它是一项技术能力。**两种答案都不是无歧义地正确，这使其成为一个架构师决策，值得做权衡分析。**）

> [!note] JSONtoXML 库的权衡分析（原书 p241，量化判据）
> - 现状：**任何需要与大型机系统（mainframe system）集成的团队都需要它 —— 大概 16 或 17 个团队中的 5 个**。
> - **放进 sidecar 的好处**：**每个团队自动拥有该库，不必通过依赖把它接进来。**
> - **放进 sidecar 的坏处**：**让 sidecar 变大**（虽然"不算大 —— 它是个小库"）。
> - **Addison 的关键权衡陈述**：**"That's the key trade-off for shared utility code — how many teams need it versus how much overhead does it add to every service, particularly ones that don't need it."**
>   （共享工具代码的关键权衡是：**有多少团队需要它** vs **它给每个服务 —— 尤其是那些不需要它的服务 —— 增加了多少开销**。）
> - **Sydney 提出的阈值判据**：**"And if less than one-half the teams use it, it's probably not worth the overhead."**（**如果不到一半的团队使用它，那可能不值得这份开销。**）
> - **决策**：**暂时不把它放进 sidecar，也许将来再评估。**

> [!note] 完整 ADR 实例（原书 p241–242，原样保留）
> **ADR: Using a Sidecar for Operational Coupling**
>
> **Context**
> Each service in our microservices architecture requires common and consistent operational behavior; leaving that responsibility to each team introduces inconsistencies and coordination issues.
>
> **Decision**
> We will use a sidecar component in conjunction with a service mesh to consolidate shared operational coupling.
> The shared infrastructure team will own and maintain the sidecar for service teams; service teams act as their customers. The following services will be provided by the sidecar:
> - Monitoring
> - Logging
> - Service discovery
> - Authentication
> - Authorization
>
> **Consequences**
> - Teams should not add domain classes to the sidecar, which encourages inappropriate coupling.
> - Teams work with the shared infrastructure team to place shared, operational libraries in the sidecar if enough teams require it.

> [!note] 所有权安排（原书 p240）
> **Addison**：*"we have enough teams now; we've built a shared infrastructure team that is going to manage and maintain the sidecar component. They have built the deployment pipeline to automatically test the sidecar once it's been bound into the service with a set of fitness functions."*
> （我们已经有足够多的团队了；我们建立了一个**共享基础设施团队**来管理与维护 sidecar 组件；服务团队充当他们的客户。他们构建了部署流水线，用一组适应度函数在 sidecar 绑定到服务后自动测试它。）

#### Code Reuse: When Does It Add Value?（p242）

> [!note] 核心论点（原书 p242）
> **许多架构师在遇到某些情境时未能恰当评估权衡，这未必是一种缺陷 —— 许多权衡只有在事后才变得明显。**
> **复用是最被滥用的抽象之一，因为组织中的普遍观点是：复用代表一个值得团队追求的值得称赞的目标。然而，未能评估与复用相关的所有权衡，会导致架构内部出现严重问题。**

> [!info] 建议复习原书图表：第 242–243 页 - 图 8-16 与图 8-17
> **场景：一家保险公司，公司内每个部门（division）都有它关心的客户的某些方面。**
> - **图 8-16**：每个领域（domain）各有自己对客户的视图。
> - **图 8-17**：一旦发现这种共性，目标就是把组织对客户的视图整合成**单一服务**（一个集中的 `Customer` 服务）。
>
> **核心结论：虽然图 8-17 看起来合乎逻辑，但它在架构上是一场灾难，有两个原因：**
> 1. **如果关于 `Customer` 这样一个关键实体的全部机构信息必须驻留在单一位置，那么该实体必须复杂到足以处理任何领域与场景，这使得它在处理简单事情时难以使用。**
> 2. **更重要的是，它在架构中制造了脆弱性（brittleness）。如果每个需要客户信息的领域都必须从单一位置获取，那么当那个位置发生变化时，一切都会坏掉。** 例：**当 `CustomerService` 需要代表其中一个领域添加新能力时，那个变更可能影响所有其他领域，需要协调与测试以确保变更没有在整个架构中"涟漪式扩散（rippled）"。**
>
> **这是许多架构师从编排驱动的面向服务架构（orchestration-driven SOA）趋势中学到的教训之一 —— 当时许多组织的主要目标之一就是最大化复用。**

> [!note] 全书关于复用的一句核心结论（原书 p243，必背）
> **架构师们没有意识到的是：复用有两个重要方面；他们把第一个搞对了 —— 抽象（abstraction）。架构师与开发者发现复用候选的方式是通过抽象。然而，第二个考量才是决定效用与价值的那个：变更速率（rate of change）。**
>
> **为什么有些复用会造成脆弱性？看看大家成功复用的东西：操作系统、开源框架与库等等。它们与项目团队自建的资产有何区别？答案是：缓慢的变更速率（slow rate of change）。**
> **我们受益于技术耦合（如操作系统与外部框架），因为它们有被充分理解的变更速率与更新节奏。内部的领域能力或快速变化的技术框架，是糟糕的耦合目标。**
>
> > **Reuse is derived via abstraction but operationalized by slow rate of change.**
> > （**复用通过抽象被发现，但通过缓慢的变更速率才得以落地/发挥效用。**）
>
> **注意**：原书在此处写的是 "the early 20th century trend of orchestration-driven service-oriented architecture"（**"20 世纪早期"**），结合上下文（SOA 为 2000 年代的技术）**应为 21 世纪早期**。此为原书表述瑕疵，如实标注。

##### Reuse via Platforms（p244）

> [!note] 核心机制（原书 p244）
> **大量媒体宣扬组织内平台（platform）的价值，几乎到了语义扩散（semantic diffusion）的程度。但大多数人同意：平台是组织内复用的新目标 —— 意味着对于每个可区分的领域能力，组织构建一个平台，并配以定义良好的 API 来隐藏实现细节。**
>
> **缓慢的变更速率驱动了这一推理。正如我们在第 13 章讨论的，一个 API 可以被设计得与调用者相当松散地耦合，从而允许实现细节有激进的内部变更速率而不破坏 API。**
> **当然，这不能保护组织免受"它必须在各领域之间传递的信息语义"变更的影响 —— 但通过仔细设计封装与契约，架构师可以限制集成架构中破坏性变更与脆弱性的数量。**

#### Sysops Squad Saga: Shared Domain Functionality（p244）

> [!note] 场景（原书 p244）
> **经 Addison 批准，开发团队决定把核心工单功能拆成三个独立服务：面向客户的 Ticket Creation 服务、Ticket Assignment 服务、Ticket Completion 服务。**
> **然而，这三个服务都使用公共的数据库逻辑（查询与更新），并且共享工单数据领域中的一组数据库表。**
>
> **两个候选方案：**
> | 方案 | 提出者 | 形态 |
> |---|---|---|
> | **共享数据服务（shared data service）** —— 包含公共数据库逻辑，形成一个数据库抽象层 | **Taylen**（图 8-18） | 单独部署的服务 |
> | **单一共享库（shared library / DLL）** —— 每个服务在构建与部署时把它包含进来 | **Skyler**（图 8-19） | 编译期绑定 |

> [!note] 权衡分析全过程（原书 p245–247， Addison 用"假设驱动"方式引导）

| 类别 | 论点 | 提出者 |
|---|---|---|
| **共享数据服务的缺点 1：性能与容错** | 三个服务对**每个数据库查询或更新**都要向共享数据服务发起服务间调用 → 严重的性能损失；**如果共享数据服务挂了，三个服务全部变成不可运行** | Skyler |
| **反驳/修正** | Taylen："都是后端功能，谁在乎？后端不必那么快，服务失败也能很快起来。" → **Addison 纠正："it's not all backend functionality. Don't forget, the Ticket Creation service is customer facing."**（**Ticket Creation 服务是面向客户的**） | Addison |
| **共享数据服务的缺点 2：运行时变更风险** | 对共享数据服务做的任何变更都是**运行时变更** —— 改了并部署共享数据服务，**可能弄坏某些东西**。若想降低风险，**每次共享数据服务变更都要测试所有工单服务，显著增加测试时间**。而**共享 DLL 可以做版本控制以提供向后兼容性**。 | Skyler |
| **共享数据服务的缺点 3：伸缩协调** | **每次为 ticket creation 服务创建更多实例时，必须确保也为共享数据服务创建更多实例。** | Addison |
| **共享数据服务的优点 1：数据抽象** | 服务不必操心任何数据库逻辑，只需对共享数据服务发起一次远程服务调用。 | Taylen |
| **共享数据服务的优点 2（被弱化）：集中连接池** | Taylen 原本想说集中式连接池，**但因为要支持客户工单创建服务本来就需要多实例，所以帮助不大 —— 只有三个服务、每个服务实例也不多，不是重大改变游戏格局的因素**。 | Taylen |
| **共享数据服务的优点 3：变更控制更容易** | **数据库逻辑变更时不必重新部署任何工单服务。** | Taylen |

> [!note] 决定性证据（原书 p247）
> **Addison："Let's take a look at those shared class files in the repository and see historically how much change there really is for that code."**
> → 三人查看仓库历史后：**Taylen："I thought there were a lot more changes to that code than what is showing up in the repo. OK, so I guess the changes are fairly minimal for the shared database logic after all."**
> （**我以为那段代码的变更比仓库里显示的要多得多。好吧，看来共享数据库逻辑的变更实际上相当少。**）
>
> **结论：共享服务的负面似乎超过正面，并且没有真正令人信服的理由把共享数据库逻辑放进共享服务。**
> **这是一个典型的"用变更速率决定复用方式"的实例 —— 变更少 → 用共享库（编译期绑定、可版本化）；变更多 → 才考虑共享服务。**

> [!note] 完整 ADR 实例（原书 p247，原样保留）
> **ADR: Use of a Shared Library for Common Ticketing Database Logic**
>
> **Context**
> The ticketing functionality is broken into three services: Ticket Creation, Ticket Assignment, and Ticket Completion. All three services use common code for the bulk of the database queries and update statements. The two options are to use a shared library or create a shared data service.
>
> **Decision**
> We will use a shared library for the common ticketing database logic.
> - Using a shared library will improve performance, scalability, and fault tolerance of the customer-facing Ticket Creation service, as well as for the Ticket Assignment service.
> - We found that the common database logic code does not change much and is therefore fairly stable code. Furthermore, change is less risky for the common database logic because services would need to be tested and redeployed. If changes are needed, we will apply versioning where appropriate so that not all services need to be redeployed when the common database logic changes.
> - Using a shared library reduces service coupling and eliminates additional service dependencies, HTTP traffic, and overall bandwidth.
>
> **Consequences**
> - Changes to the common database logic in the shared DLL will require the ticketing services to be tested and deployed, therefore reducing overall agility for common database logic for the ticketing functionality.
> - Service instances will need to manage their own database connection pool.

> [!question] 第 8 章自测
> 1. 四种复用技术分别是什么？
> 2. 代码复制的 3 个优点与 3 个缺点？什么时候适合用？
> 3. 共享库粒度的两个相反作用力是什么？粗粒度 vs 细粒度各自的权衡？作者的建议？
> 4. 为什么作者把"versioning is simple"称为第九个分布式计算谬误？
> 5. 定制弃用策略 vs 全局弃用策略的权衡？
> 6. 共享服务的 4 个缺点（change risk / performance / scalability / fault tolerance）分别是什么？
> 7. 共享服务做版本控制为什么比共享库难？
> 8. 什么是正交耦合（orthogonal coupling）？Sidecar 为什么是正交复用模式？
> 9. 哪些东西可以放进 sidecar、哪些绝对不能？"不到一半团队使用就不值得放进去"这个阈值是谁提出的？
> 10. "Reuse is derived via abstraction but operationalized by slow rate of change" 这句话怎么理解？
> 11. Sysops Squad 的共享数据库逻辑为什么最终选了共享 DLL 而不是共享数据服务？

---

## 第 9 章 数据所有权与分布式事务（p249–282）

> [!abstract] 本章主线
> 第 6 章把数据**拆开**（disintegrators），第 9 章负责把数据**缝回去**的第一步：确定"谁拥有哪张表"。核心命题有三层：
> 1. **所有权归属**：写方即所有者（单一所有权）；多数服务都写（公共所有权）→ 抽专用服务；同域少数服务共写（联合所有权）→ 四种技术。
> 2. **事务语义降级**：一旦业务请求跨越多个独立部署的服务，ACID 必然退化为 BASE，原子性绑定到**服务**而不是**业务请求**。
> 3. **最终一致性**：用后台同步 / 编排式请求 / 事件驱动三种模式把数据重新对齐，每种模式都是"响应速度 vs 一致性 vs 错误处理复杂度"的取舍。

### 9.1 引子：专家档案表到底归谁？（p249）

**问题场景**。Sysops Squad 拆分后，Ticket Assignment 服务需要**高频读** expert profile 表做派单算法；而 User Maintenance 服务负责**低频写**（专家新增技能、改服务地点、新员工入职）。Sydney 主张把表划给 Ticket Assignment，Addison 主张划给 User Maintenance。

**候选方案与判据**（对话中逐步收敛）：

| 方案 | 论据 | 反驳 / 代价 |
| --- | --- | --- |
| A. 表归 Ticket Assignment | 派单算法强依赖，查询极频繁 | 谁来更新？写方不在同一个限界上下文里 |
| B. 表归 User Maintenance | 写方即所有者，符合一般规则 | 派单每次查询都要跨服务远程调用，性能不可接受 |
| C. 各连各的库（服务连多库） | 实现简单 | **Dana 的硬规则**：多个服务连同一个 schema 可以，但**一个服务连多个数据库/多个 schema 不行** |

> [!warning] 贯穿全书的数据铁律
> "It's OK for multiple services to connect to the same database schema, but it's not OK for a service to connect to multiple databases or schemas."
> 这条规则由 DBA（Dana）给出，是后面所有数据访问模式（第 10 章）的前提约束——**它直接否掉了"读写分离到两个库"这种朴素想法**。

> [!note] 组织层面的教训
> Sydney 的感叹："No wonder nothing ever seems to work around here... our company treating us as two separate teams." 数据所有权不是纯技术问题，**开发团队与数据库团队不协作就做不成限界上下文**——这是本章反复出现的隐性主题。

---

### 9.2 分配数据所有权 Assigning Data Ownership（p250）

> [!tip] 一般规则（rule of thumb）
> **对某张表执行写操作的服务，就是这张表的所有者。**
> 该规则在**单一所有权**下清晰好用；但一到**联合所有权（joint）**就变得复杂，到了**公共所有权（common）**几乎失效。

#### 9.2.1 参考示例：Wishlist / Catalog / Inventory 三服务（p250，图 9-1）

> [!info] 建议复习原书图表：第 250 页 - 图 9-1
> 三个服务（Wishlist Service、Catalog Service、Inventory Service）共享三张表（Wishlist、Product、Audit）。Wishlist 写 Wishlist+Audit，Catalog 写 Product+Audit，Inventory 也写 Product+Audit —— 一张图同时涵盖了本章全部三种所有权场景。

三张表各自的场景归类：

| 表 | 写方 | 场景 | 复杂度 |
| --- | --- | --- | --- |
| Wishlist | 仅 Wishlist Service | **单一所有权** | 低 |
| Audit | Wishlist + Catalog + Inventory（几乎全部服务） | **公共所有权** | 中 |
| Product | Catalog + Inventory（同域、仅两个） | **联合所有权** | 高 |

#### 9.2.2 单一所有权场景 Single Ownership（p251，图 9-2）

**定义**：只有**一个**服务向该表写。

**判据**：无论有多少其他服务需要**只读**访问该表，写入者即所有者。图示技巧：把表画进服务的矩形框内，表示二者构成同一个 **限界上下文**。

> [!tip] 处理顺序建议
> 先清掉所有单一所有权的归属，把"战场"扫干净，再集中精力对付 common 与 joint。这是作者给出的**解题顺序**，不是随意的。

#### 9.2.3 公共所有权场景 Common Ownership（p252，图 9-3）

**问题场景**：几乎所有服务都要往 Audit 表写审计记录。真实系统中可能是**数百甚至数千**个服务。

**候选方案对比**：

| 方案 | 说明 | 为什么不行 / 代价 |
| --- | --- | --- |
| A. 表放进共享库/共享 schema | 所有服务直连写入 | **完全退回第 6 章开头的问题**：变更控制、连接耗尽（connection starvation）、可伸缩性、容错 |
| B. **专门服务独占所有权**（推荐） | 新建 Audit Service，成为唯一读写方 | 新增一个服务；写方需要跨服务通信 |

**通信方式选择（取决于是否需要返回值）**：

| 是否需要返回信息 | 协议 | 例子 |
| --- | --- | --- |
| 不需要（fire-and-forget） | 异步 + **持久化队列** | 写审计记录 |
| 需要（回执号、数据库主键） | REST / gRPC / 请求-回复式消息（伪同步） | 创建订单后返回订单号 |

> [!warning] 持久化队列是硬要求
> "Making the queue persistent (meaning the message is stored on disk by the broker) provides guaranteed delivery." 只有持久化（broker 落盘）才能在服务或 broker 故障时**保证投递、不丢消息**。

> [!note] 只读访问的遗留问题
> 如果服务还需要**读**自己不拥有的公共数据，本章不解决——留到第 10 章（Distributed Data Access）的四种模式。

#### 9.2.4 联合所有权场景 Joint Ownership（p253，图 9-4）

**定义**：**同一域内的少数几个服务**对同一张表执行写操作。与 common 的区别：common 是"大多数或全部服务"，joint 是"同一域内的两三个"。

**Catalog vs Inventory 的职责划分**（这是理解后面四种技术的关键）：

| 服务 | 对 Product 表的操作 |
| --- | --- |
| Catalog Service | 插入新商品、删除下架商品、更新静态商品信息 |
| Inventory Service | 读取并更新当前库存（查询、售出、退货）；库存过低时补货 |

**四种解决技术**（后面 9.2.5–9.2.8 逐一展开）：表拆分（table split）、数据域（data domain）、委托（delegate）、服务合并（service consolidation）。

#### 9.2.5 表拆分技术 Table Split Technique（p254，图 9-5）

**问题场景**：Catalog 与 Inventory 共写 Product 表。

**方案**：把一张表**纵向/横向拆成多张**，让每个服务拥有自己负责的那部分数据。作者指出该技术详见《Refactoring Databases》及配套网站。

**实现步骤（三步）**：
1. 新建 Inventory 表，含 `product_id`（键）与 `inv_cnt`（可用数量）；
2. 从 Product 表把已有数据灌入 Inventory 表；
3. 从 Product 表删除 `inv_cnt` 列。

**原书代码（Example 9-1，逐字保留）**：

```sql
CREATE TABLE Inventory
(
product_id VARCHAR(10),
inv_cnt INT
);
INSERT INTO Inventory VALUES (product_id, inv_cnt)
AS SELECT product_id, inv_cnt FROM Product;
COMMIT;
ALTER TABLE Product DROP COLUMN inv_cnt;
```

**拆分后的代价**：Catalog 与 Inventory 之间**必须通信**以保持一致（新增/删除商品时同步库存行）。由此引出两个核心选择题：

| 选择题 | 选项 A | 选项 B |
| --- | --- | --- |
| 一致性 vs 可用性（CAP） | **可用性**：Catalog 永远能增删商品，哪怕 Inventory 行没建 | **一致性**：两张表始终同步，Inventory 不可用则整个操作失败 |
| 同步 vs 异步 | **同步**：Catalog 要求确认 → 一致性好、性能差 | **异步 fire-and-forget** → 性能好、一致性差 |

> [!warning] CAP 定理的直接落地
> "Because network partitioning is necessary in distributed architectures, the CAP theorem states that only one of these choices (consistency or availability) is possible."
> 注意：分布式架构中**网络分区是必然存在的前提**，所以 P 不可放弃，只剩 C 与 A 二选一。

**表 9-1 表拆分技术权衡**：

| 优点 | 缺点 |
| --- | --- |
| 保住了限界上下文 | 必须改造/重构表结构 |
| 单一的 **数据所有权** | 可能出现数据一致性问题 |
| 表更新之间**没有 ACID 事务** | 数据同步困难 |
| — | 可能产生表间数据复制 |

#### 9.2.6 数据域技术 Data Domain Technique（p256，图 9-6）

**方案**：不拆表，而是把共享的表放进**同一个 schema / 数据库**，由多个服务共同拥有，形成一个**更宽的限界上下文**。图示技巧：把表画在**两个服务框之外**的独立方框里，明确表达"这张表不属于任何一个服务的限界上下文，而是被它们共享"。

> [!question] 决策前必问（原书强调）
> 既然数据是相同的，**为什么还需要拆成多个服务？** 必须重新论证。可能的正当理由（见第 7 章）：
> - 可伸缩性差异（scalability）
> - 容错需求不同（fault tolerance）
> - 吞吐量差异（throughput）
> - 隔离代码易变性（isolating code volatility）
>
> 如果答不上来，就该考虑 9.2.8 的服务合并。

**表 9-2 数据域技术权衡**：

| 优点 | 缺点 |
| --- | --- |
| 数据访问性能好 | 数据结构（schema）变更牵涉更多服务 |
| 没有可伸缩性/吞吐量问题 | schema 变更的测试范围扩大 |
| 数据始终保持一致 | **写责任的治理**（谁可以写哪张表/哪些列）需要额外规则 |
| 服务之间无依赖 | schema 变更的部署风险上升 |

#### 9.2.7 委托技术 Delegate Technique（p258，图 9-7 / 图 9-8）

**方案**：指定**一个**服务作为表的唯一所有者（delegate，委托方），其他服务必须与它通信、由它代执行更新。

**如何选委托方？两个候选优先级**：

| 优先级选项 | 判据 | 本例结果 |
| --- | --- | --- |
| **主域优先**（primary domain priority） | 谁承担该实体**大部分 CRUD 操作**、最贴近主域，谁就是所有者 | **Catalog Service**（承担商品信息的主要 CRUD） |
| **运维特性优先**（operational characteristics priority） | 谁更需要高性能/可伸缩/可用性/吞吐，谁就是所有者 | **Inventory Service**（库存更新频率远高于静态商品数据） |

**两种优先级的权衡矩阵**：

| 维度 | 主域优先（图 9-7） | 运维特性优先（图 9-8） |
| --- | --- | --- |
| 高频操作性能 | 差：库存读写必须走远程协议 | 好：库存直连数据库，快且可靠 |
| 最易变数据的一致性 | 较弱 | 好：`inv_cnt` 保持高度一致 |
| 领域职责合理性 | **合理**：Catalog 管商品 | **不合理**：Inventory 服务被迫承担"新增/删除/更新静态商品信息"的数据库活动与错误处理 |
| 作者的推荐 | ✅ **推荐** | 仅在性能压倒领域语义时使用 |

> [!tip] 推荐组合：主域优先 + 缓存补偿
> 作者的原话："we usually recommend the domain priority option, and leveraging things like a replicated in-memory cache or a distributed cache to help address performance and fault-tolerance issues."
> 即：**先用领域语义定所有权，再用复制式内存缓存/分布式缓存补性能**——这为第 10 章的"复制缓存模式"埋下伏笔。

**委托技术的通信取舍**（与表拆分同样的问题）：

| 通信方式 | 一致性 | 性能 | 数据完整性 |
| --- | --- | --- | --- |
| 同步 | 强（等待更新完成） | 差 | 好 |
| 异步 | 仅最终一致 | 好 | **差**：Catalog 更新失败时 Inventory 无从得知，无保证 |

**表 9-3 委托技术权衡**：

| 优点 | 缺点 |
| --- | --- |
| 形成了单一表所有权 | 服务**高度耦合** |
| 数据 schema 变更控制良好 | 非所有者写入性能低 |
| 对其他服务抽象了数据结构 | 非所有者写入**没有原子事务** |
| — | 非所有者服务容错性低 |

> [!warning] 适用范围
> 委托技术**只适合**"不需要原子事务、且能容忍通过异步通信达成最终一致性"的写场景。需要强一致 + 原子性的场景请转向服务合并。

#### 9.2.8 服务合并技术 Service Consolidation Technique（p261，图 9-9）

**方案**：把多个共同所有者**合并成一个服务**，从而把联合所有权直接转回单一所有权。

**表 9-4 服务合并技术权衡**：

| 优点 | 缺点 |
| --- | --- |
| **保住了原子事务** | 可伸缩粒度变粗（部分功能被迫陪跑扩容） |
| 整体性能好 | 容错性下降（服务任何一部分故障，整体一起挂） |
| — | 部署风险上升 |
| — | 测试范围扩大 |

> [!note] "陪跑扩容"的典型例子
> 合并后，原本独立的 Catalog 维护功能（低频）必须跟着库存读写功能（高频）一起扩容——这是**粒度变粗**最直观的代价，与第 7 章的 granularity integrators 完全呼应。

**四种联合所有权技术的横向对比（本章决策核心）**：

| 技术 | 服务依赖 | 原子事务 | 性能 | 数据一致性 | schema 变更治理 | 适用场景 |
| --- | --- | --- | --- | --- | --- | --- |
| 表拆分 | 有（需同步两表） | ❌ | 中 | 弱（视同步/异步） | 好（各自拥有） | 表可按列/行清晰切分 |
| 数据域 | 无 | ✅（同库） | 好 | 强 | 差（牵涉多服务） | 能论证"为何仍需分服务" |
| 委托 | 强 | ❌ | 差（非所有者） | 中 | 好 | 可容忍最终一致的写 |
| 服务合并 | 无（已合一） | ✅ | 好 | 强 | 好 | 无法论证分服务的必要性 |

#### 9.2.9 数据所有权小结（p262，图 9-10）

> [!info] 建议复习原书图表：第 262 页 - 图 9-10
> 三种场景的最终归属结果：Wishlist 表 → Wishlist Service（单一所有权，紧界限界上下文）；Audit 表 → 新建 Audit Service（其他服务通过持久化队列异步发送）；Product 表 → **委托技术**，Catalog Service 为唯一所有者、Inventory Service 发更新请求给它。

> [!tip] 归属完成后的下一步
> "Once table ownership has been assigned to services, an architect must then **validate the table ownership assignments by analyzing business workflows and their corresponding transaction requirements**."
> 即：所有权定完不算完，必须拿**业务工作流**去验证——如果某个工作流跨多服务且要求原子性，前面的归属就要重新审视。这就自然过渡到 9.3。

---

### 9.3 分布式事务 Distributed Transactions（p263）

> [!abstract] 为什么必须先讲 ACID
> 作者立场："We firmly believe that without an understanding of ACID transactions, an architect cannot perform the necessary trade-off analysis for knowing when (and when not to) use a distributed transaction."
> **不懂 ACID，就无法判断什么时候不该用分布式事务。**

#### 9.3.1 ACID 四性质（p264，图 9-11）

| 性质 | 含义 | 反例说明（客户注册：Profile / Wallet / Security 三张表） |
| --- | --- | --- |
| **原子性 Atomicity** | 一个工作单元内所有更新要么全部提交、要么全部回滚，视为一个整体 | Profile 与 Wallet 插入成功、Security 失败 → 前两者也回滚 |
| **一致性 Consistency** | 事务过程中数据库不会处于不一致状态、不违反完整性约束（含外键约束） | 不能只插明细（订单项）而不插汇总（订单）；部分数据库推迟到 commit 时检查 |
| **隔离性 Isolation** | 未提交的数据对其他事务/请求不可见 | 事务提交前，其他服务看不到新插入的 Profile 数据 |
| **持久性 Durability** | commit 成功返回后，所有更新永久化，后续故障不影响 | commit 成功后即使宕机，数据仍在 |

> [!info] 建议复习原书图表：第 264 页 - 图 9-11
> 单体 Customer Service 内的一次 ACID 事务：billing 插入失败 → profile 与 support contract 的插入一并回滚；且事务过程中插入的数据对其他请求不可见（隔离性）。

> [!note] 关键边界
> ACID 事务**可以**存在于分布式架构的**每个服务内部**（前提是对应数据库支持 ACID）。每个服务对自己拥有的表独立提交/回滚。但**一旦业务请求跨越多个服务，整个业务请求就不能再是 ACID 事务**，而变成分布式事务。

#### 9.3.2 分布式事务为什么不支持 ACID（p265，图 9-12）

**场景**：同一次客户注册，改由三个独立部署的服务承担——Customer Profile Service、Support Contract Service、Billing Payment Service。

| ACID 性质 | 分布式事务中为何失效 |
| --- | --- |
| 原子性 | 每个服务各自提交自己的那部分，**原子性绑定到服务而非业务请求** |
| 一致性 | 某个服务失败 → 各表数据失同步；且**关系型数据库的约束（如外键必须匹配主键）无法在各自独立提交时施加** |
| 隔离性 | Customer Profile Service 一插入并提交，其他服务/请求**立刻可见**，尽管整个注册流程尚未完成 |
| 持久性 | 只对**单个服务**成立，不保证整个业务事务范围内的数据都已持久化 |

> [!warning] 最常见、也是最容易被忽略的一点
> 一致性失效不只是"数据不同步"，还包括**跨服务的数据库约束（外键）根本无法施加**。这是从单体库切到分库后最容易踩的坑。

#### 9.3.3 BASE：分布式事务的三性质（p266）

化学中 acid（酸）与 base（碱）恰好相反；ACID 事务与 BASE 事务同样相反。

| BASE 要素 | 含义 | 客户注册例子 |
| --- | --- | --- |
| **基本可用 BA**（Basic Availability） | 分布式事务中的所有服务/系统都应可用以参与事务 | 异步通信可解耦可用性问题，但会**拉长数据达成一致所需的时间** |
| **软状态 S**（Soft state） | 事务进行中，业务请求的状态尚未完成，**有时甚至不可知** | Profile 已插入并提交，Contract 与 Billing 还没有；若三服务并行处理，则**任意时刻都无法确定整体状态** |
| **最终一致 E**（Eventual consistency） | 给定足够时间，事务各部分最终都会成功、数据对齐 | 收敛耗时取决于所用的最终一致性模式与错误处理方式 |

> [!question] 自检：软状态的"不可知"从何而来？
> 当工作流使用**异步通信**（见第 11 章）时，分布式事务的进行中状态/最终状态**通常难以确定**。这正是后面需要"工作流状态管理"与"Saga 状态机"的根因。

---

### 9.4 最终一致性模式 Eventual Consistency Patterns（p267）

> [!abstract] 为什么依赖最终一致性
> 分布式架构大量依赖最终一致性，是为了换取更好的运维架构特性：**性能、可伸缩性、弹性、容错性、可用性**。

**三种主模式**：后台同步模式（background synchronization）、编排式请求驱动模式（orchestrated request-based）、基于事件的模式（event-based）。

**贯穿三者的统一示例**（图 9-13 / 9-14）：客户 123 是 Sysops Squad 订阅用户，数据在 Profile、Contract、Billing 三张分属不同服务的表中。客户 123 申请退订：Customer Profile Service 收到请求 → 从 Profile 表删除 → 立即返回"退订成功、不再计费"，但 Contract 表与 Billing 表里的残留数据怎么办？

> [!info] 建议复习原书图表：第 268 页 - 图 9-14
> 退订后数据失同步的瞬间：Profile 已清、Contract 与 Billing 仍在。三种模式要解决的是**同一件事**：如何让这三张表重新对齐。

#### 9.4.1 后台同步模式 Background Synchronization（p269，图 9-15 / 9-16）

**机制**：用一个**独立的外部服务或进程**定期检查各数据源并使其对齐。实现形态两种：
- 深夜跑的**批处理作业**（batch job）；
- 周期性唤醒的**服务**（例如每小时一次）。

**时间线示例**：11:23:00 客户发起退订 → Customer Profile Service 删除数据 → 11:23:01 回复客户"已退订" → **23:00** 后台批处理启动，通过事件流或主表/副表差分（deltas）检测到客户 123 已被删除 → 从 Contract 与 Billing 表删除数据。

**变更检测手段**：事件流（event stream）、数据库触发器（trigger）、或读取源表并与目标表对齐。

**表 9-5 后台同步模式权衡**：

| 优点 | 缺点 |
| --- | --- |
| 服务之间解耦 | **数据源耦合**（后台进程必须能写所有者的表） |
| 响应性好（用户不必等整个业务事务完成） | 实现复杂 |
| — | **破坏限界上下文** |
| — | **业务逻辑可能重复** |
| — | 最终一致的速度最慢 |

> [!warning] 两个致命缺点（务必记住）
> 1. **破坏 **限界上下文** 与数据所有权**：后台进程必须拥有各服务所属表的写权限，等于所有表在"服务 + 后台进程"之间形成了**共享所有权**。表结构变更（改列名、删列）都必须与这个外部进程协调。
> 2. **业务逻辑重复**：表面看只需对 Contract / Billing 表执行 `DELETE`，但实际业务规则是——客户退订后，既有合同与账单历史**要保留三个月**（以备重新订阅），因此不是删除，而是设置 `remove_date` 列（值为应删除日期，0 表示活跃客户），两个服务每天检查该列来决定真正删除的行。这段逻辑在哪里？**在 Support Contract 服务里、在 Billing Payment 服务里——也在后台批处理里。**

> [!tip] 适用边界
> 后台同步模式**不适合**要求紧界限界上下文的分布式架构（尤其是微服务）。它适合**封闭的、自包含的异构系统**：彼此不通信、不共享数据。原书例子：承包商建材订单录入系统（某平台）与承包商发票系统（另一平台），后台同步把订单搬到发票系统生成发票，订单变更/取消同样同步过去。

#### 9.4.2 编排式请求驱动模式 Orchestrated Request-Based（p272，图 9-17 / 9-18）

**机制**：在**业务请求进行中**（即用户还在等待时）就把所有数据源同步完毕，因此需要一个 **orchestrator（编排器）** 管理分布式事务。编排器的职责清单：
- 了解业务流程；
- 了解参与者；
- 组播逻辑（multicasting logic）；
- 错误处理；
- 契约所有权（contract ownership）。

**编排器的两种落位**：

| 方案 | 说明 | 代价 |
| --- | --- | --- |
| A. 指定某个已有主服务兼任（图 9-17） | 由 Customer Profile Service 兼任编排器 | 免去新建服务，但**职责过载**；且容易导致服务间**紧耦合与同步依赖** |
| B. **专用编排服务**（图 9-18，作者更偏好） | 新建 Unsubscribe Orchestrator Service | 多一个服务；但把原服务从事务管理责任中解放出来 |

**时间线示例（专用编排器）**：11:23:00 客户发起退订 → Unsubscribe Orchestrator Service 接收 → **同步**转发给 Customer Profile Service 删除 Profile → 1 秒后收到确认 → 编排器**并行**（多线程或异步协议）向 Support Contract 与 Billing Payment 服务发请求 → 两者各自处理并回执（再 1 秒）→ **11:23:02** 编排器向客户端返回"退订成功"（距初始请求 2 秒，数据已全部同步）。

**表 9-6 编排式请求驱动模式权衡**：

| 优点 | 缺点 |
| --- | --- |
| 服务之间解耦 | **响应较慢**（多一跳、多一次服务调用；串行/并行还影响总耗时） |
| 数据一致性强、及时 | **错误处理复杂** |
| 保住了原子业务请求 | 通常需要**补偿事务** |

> [!warning] 一致性优先于响应速度的具体体现
> 图 9-18 中 Customer Profile 的删除**故意做成同步**（而不是与其他服务并行），理由就是错误处理与一致性：如果因为存在未结清账单而无法删除 Profile，就**不需要**去回滚 Contract 与 Billing 的操作。牺牲了 1 秒响应时间，换来了错误路径的极大简化。

**错误处理的四个选项（原书列出的真实困境，图 9-19）**：当 Profile 与 Contract 都已删除、Billing 删除失败时，编排器必须在客户等待中决定：
1. 向 Billing Payment Service **重试**？
2. 执行**补偿事务**，让 Support Contract 与 Customer Profile 服务回滚各自的更新？
3. 告诉客户出错、请稍后重试，同时尝试修复不一致？
4. 忽略错误，指望别的进程来处理，并告诉客户"已成功退订"？

> [!note] 为什么 3 和 4 被直接否掉
> 因为本模式本身就是唯一的同步手段——一旦失败，没有其他机制能把数据拉回一致，所以"稍后修复"和"忽略"都不可行。**只剩补偿**：由编排器重新插入 Profile 行、把 Contract 表的 `remove_date` 置回 0。但这要求编排器**持有重插所需的全部信息**，且"重建客户"不能产生副作用（如重新初始化账单信息或支持合同）。

> [!warning] 补偿本身也会失败
> "Now the data is really out of sync, and there's no other service or process around to repair the problem." 补偿事务失败时，通常**只能人工介入**修复数据源。更系统的补偿方案见第 12 章"Transactional Saga Patterns"（原书指向 p324）。

#### 9.4.3 基于事件的模式 Event-Based（p277，图 9-20）

**机制**：事件 + **异步发布/订阅（pub/sub）** 模型，向 topic 或事件流发布**事件消息**（如 customer unsubscribed）或**命令消息**（如 unsubscribe customer）；参与分布式事务的服务监听相应事件并作出响应。

**时间线示例**：11:23:00 客户向 Customer Profile Service 发起退订 → 删除 Profile → 向 topic/事件流发布消息 → 1 秒后回复客户"已退订"；几乎同时，Support Contract 与 Billing Payment 服务收到退订事件并执行各自逻辑，使数据源最终一致。

> [!tip] 三个优点
> 1. **响应快**：触发事件的服务不必等同步完成就能返回客户；
> 2. **一致性及时**：异步消息处理的并行与解耦特性使收敛时间通常很短；
> 3. **服务高度解耦**。

**实现要点**：
- 传统 topic 型 pub/sub（ActiveMQ、RabbitMQ、AmazonMQ 等）：响应方必须配置为**持久化订阅者（durable subscriber）**——订阅者在消息发布时无需在线，恢复后保证收到消息，概念上类似持久化队列；
- 事件流型（如 Apache Kafka）：broker 必须**始终持久化消息**，并在 topic 中保留合理时长。

**错误处理**：多数 broker 会重试若干次；反复失败后消息进入**死信队列（DLQ, dead letter queue）**——一个可配置的目的地，事件先存放在那里，由自动化进程尝试修复；若程序化修复不了，通常转交**人工处理**。

**表 9-7 基于事件模式权衡**：

| 优点 | 缺点 |
| --- | --- |
| 服务之间解耦 | 错误处理复杂 |
| 数据一致性及时 | — |
| 响应快 | — |

**三种最终一致性模式的横向决策矩阵**：

| 维度 | 后台同步 | 编排式请求驱动 | 基于事件 |
| --- | --- | --- | --- |
| 一致性收敛速度 | 最慢（小时~隔夜） | 最快（请求内完成） | 快（毫秒~秒级） |
| 响应性 | 好 | **差**（用户等待全部完成） | 好 |
| 服务耦合 | 服务解耦，但**数据源强耦合** | 服务解耦，依赖编排器 | **最解耦** |
| 限界上下文 | **被破坏** | 保持 | 保持 |
| 错误处理复杂度 | 中 | **最复杂**（需补偿事务） | 复杂（DLQ / 人工） |
| 业务逻辑重复风险 | **高** | 低 | 低 |
| 适用场景 | 封闭自包含异构系统同步 | 要求原子业务请求、强一致 | 微服务 / 事件驱动架构首选 |

> [!tip] 一句话决策判据
> 能接受"隔夜对齐"且系统彼此封闭 → **后台同步**；必须在用户等待窗口内完成且要求原子业务请求 → **编排式**；微服务 / EDA 的默认选择 → **事件驱动**。

---

### 9.5 Sysops Squad Saga：工单处理的数据所有权（p279–282）

**场景一：单一所有权（专家档案表）**。Sydney 与 Addison 与 Dana（DBA）沟通后确认：执行写操作的服务拥有该表，无论有多少其他服务需要只读访问 → **User Maintenance Service 拥有 expert profile 表**。

**ADR：Single Table Ownership for Bounded Contexts（p298）**

```
Context
When forming bounded contexts between services and data, tables must be assigned
ownership to a particular service or group of services.

Decision
When only one service writes to a table, that table will be assigned ownership to that ser-
vice. Furthermore, services requiring read-only access to a table in another bounded con-
text cannot directly access the database or schema containing that table.
Per the database team, table ownership is defined as the service that performs write oper-
ations on a table. Therefore, for single table ownership scenarios, regardless of how many
other services need to access the table, only one service is ever assigned an owner, and
that owner is the service that maintains the data.

Consequences
Depending on the technique used, services requiring read-only access to a table in
another bounded context may incur performance and fault-tolerance issues when access-
ing data in a different bounded context.
```

**场景二：联合所有权（Survey 表）**。Ticket Completion Service 要写"工单完成时间戳 + 执行专家"，Survey Service 要写"问卷发送时间戳 + 问卷结果" → 两个服务都写 Survey 表。

**候选方案筛选（关键对话）**：

| 候选 | 结论 | 理由 |
| --- | --- | --- |
| 表拆分 | ❌ 排除 | Survey 表的结构无法拆分 |
| 公共数据域（两服务共享 schema） | ❌ 排除 | Ticket Completion Service **已经在连**公共 ticketing 数据域；而"一个服务不能连多个 schema" |
| 把 survey 表并入 ticketing 数据域 schema | ❌ 排除 | "Pretty soon we'll be right back to a monolithic database again"（一路把表并回去，最后又变回单体库） |
| **委托技术** | ✅ 采用 | Ticket Completion 本来就要给 Survey Service 发消息以启动问卷流程，**把需要的数据随消息一起带过去** |

> [!tip] 最优雅的解法往往藏在既有的通信路径里
> Addison 的洞察：Ticket Completion Service 无论如何都要发一条通知事件来触发问卷流程——那么把数据放进这条事件的 payload 即可，**Ticket Completion 从此完全不需要访问 Survey 表**。

**ADR：Survey Service Owns the Survey Table（p299–300）**

```
Context
Both the Ticket Completion Service and the Survey Service write to the Survey table.
Because this is a joint ownership scenario, the alternatives are to use a common shared
data domain or use the delegation technique. Table splitting is not an option because of
the structure of the Survey table.

Decision
The Survey Service will be the single owner of the Survey table, meaning it is the only ser-
vice that can perform write operations to that table.
Once a ticket is marked as complete and is accepted by the system, the Ticket Completion
Service needs to send a message to the Survey Service to kick off the customer survey
processing. Since the Ticket Completion Service is already sending a notification event,
the necessary ticket information can be passed along with that event, thus eliminating the
need for the Ticket Completion Service to have any access to the Survey table.

Consequences
All of the necessary data that the Ticket Completion Service needs to insert into the Sur-
vey table will need to be sent as part of the payload when triggering the customer survey
process.
In the monolithic system, the ticket completion inserted the survey record as part of the
completion process. With this decision, the creation of the survey record is a separate
activity from the ticket creation process and is now handled by the Survey Service.
```

> [!info] 建议复习原书图表：第 281 页 - 图 9-21
> Survey Service 通过委托技术拥有 Survey 表：Ticket Completion 服务以事件 payload 传递数据，不再直连该表。

> [!note] 原书文字小瑕疵（如实标注）
> 1. 第 288 页 "problems occur with regard to duplicated business logic **as**." —— 句末多出一个 `as`，疑为排版残留。
> 2. 第 299 页叙述 "pass data when **the table** notifies the Survey Service" —— 语义上应是 **Ticket Completion Service** 通知 Survey Service，原书此处措辞易生歧义。
> 3. 第 279 页 ADR 标题为 "Single Table Ownership for Bounded Contexts"，与 9.2.2 节的 "single ownership scenario" 术语一致；但正文此前一直用 "table ownership"，两者指同一概念。

---

### 9.6 第 9 章决策速查表

| 你面对的问题 | 首选技术 | 关键代价 |
| --- | --- | --- |
| 只有一个服务写这张表 | 单一所有权：写入者拥有 | 其他服务的只读访问问题交给第 10 章 |
| 几乎全部服务都要写这张表 | 新建专用服务独占所有权 + 持久化队列 | 多一个服务；不需要回执时才能 fire-and-forget |
| 同域两三个服务共写，且表可按列切分 | 表拆分 | 无 ACID、需同步、可能数据复制 |
| 同域两三个服务共写，且能论证分服务的必要 | 数据域（共享 schema） | schema 变更治理、写责任治理 |
| 同域两三个服务共写，可容忍最终一致 | 委托（推荐主域优先） | 服务耦合、非所有者无原子事务、性能与容错下降 |
| 同域共写且必须保住原子事务 | 服务合并 | 粒度变粗、扩容陪跑、容错与部署风险上升 |

> [!question] 第 9 章自测
> 1. 数据所有权的一般规则是什么？为什么它在 joint / common 场景下会失效？
> 2. 单一、公共、联合三种所有权场景的定义与判定方法？先处理哪一种，为什么？
> 3. 公共所有权为什么不能简单用共享库/共享 schema？推荐方案是什么？通信方式怎么选（需要/不需要回执）？
> 4. 表拆分技术的三步操作与 DDL（Example 9-1）？拆分后必须面对的两个取舍（C vs A、同步 vs 异步）？
> 5. 数据域技术的图示约定是什么？采用前必须重新论证什么问题？
> 6. 委托技术的两个优先级选项各是什么？作者推荐哪个、用什么手段补偿其性能缺陷？
> 7. 服务合并技术保住了什么、牺牲了什么？
> 8. ACID 四性质各自的定义与反例？
> 9. 分布式事务为什么**逐条**失去 ACID 四性质（尤其是"外键约束无法施加"这一点）？
> 10. BASE 三个要素的含义？软状态的"不可知"在什么情况下最严重？
> 11. 三种最终一致性模式的机制、时间线（11:23:00 起）与各自的权衡表？
> 12. 后台同步模式为什么"破坏限界上下文"？三个月的 `remove_date` 例子说明了什么？
> 13. 编排式请求驱动模式中，编排器的五项职责是什么？两种落位各自的代价？
> 14. Billing 删除失败时编排器的四个选项是什么？为什么只有补偿可行？补偿失败的后果？
> 15. 基于事件模式中 durable subscriber 与 DLQ 分别解决什么问题？
> 16. Sysops Squad 的 Survey 表为什么排除了表拆分、公共数据域、并入 ticketing 域三个方案？最终解法妙在哪里？
> 17. 本章两次出现 "一个服务不能连多个 schema" 这条规则，分别否决了哪些方案？

---

## 第 10 章 分布式数据访问（p283–298）

> [!abstract] 本章主线
> 第 9 章解决了"**谁拥有**数据"，本章解决"**别人怎么读**"。单体里一条 SQL join 就能拿到的数据，一旦被拆进不同服务各自拥有的库/schema，读访问就变成了架构难题。本章给出**四种**数据访问模式：服务间通信、列模式复制、复制缓存、数据域。四种模式本质是同一条曲线上的四个点：**越靠近"共享物理数据"，性能/容错/可伸缩越好，但限界上下文与变更治理越差**。

### 10.1 引子：派单服务读不到专家档案表（p283）

**问题场景**：expert profile 表已按第 9 章规则划归 **User Maintenance Service**，但 **Ticket Assignment Service** 的派单算法要高频读该表。

**候选方案与对话收敛过程**：

| 候选 | 提出者 | 否决理由 |
| --- | --- | --- |
| 改写派单算法减少查询次数 | Addison | Taylen 直接拒绝："Absolutely no way at all."（算法不可重写） |
| 每次查询走远程调用（REST） | Addison | Taylen/Sydney：查询量太大，性能不可接受 |
| 改成消息调用（messaging） | Sydney | Taylen："That's the same thing." —— 无论 REST 还是消息，**都要等数据回来**，远程访问协议的本质没变 |
| 把表放进 ticketing 数据域 | Taylen | 违反"一个服务不能连多个 schema" |

> [!tip] 一句话记住"消息不是万能药"
> "I still have to wait for the information to come back, whether we use messaging, REST, or any other remote access protocol."
> 把同步 REST 换成异步消息**并不能**消除"等待远端数据"这一本质约束——除非改为数据本地化（复制/缓存/共享域）。这是本章最容易被误解的一点。

> [!note] 原书笔误（如实标注）
> 第 283 页 "reduce the **nimber** of database calls" —— 应为 **number**。

### 10.2 四种模式与贯穿示例（p284，图 10-1）

**四种模式**：Interservice Communication、Column Schema Replication、Replicated Cache、Data Domain。

**贯穿示例（复用第 9 章的 Wishlist / Catalog）**：

| 服务 | 拥有的表 | 字段 |
| --- | --- | --- |
| Wishlist Service | Wishlist 表 | customer ID、item ID、加入日期 |
| Catalog Service | Product 表 | item ID、item description（item_desc）、静态商品尺寸（重量、高、长等） |

**待解决问题**：客户查看心愿单时，界面要同时返回 item ID **和** item_desc；但 item_desc 归 Catalog Service，处于紧界限界上下文中。Wishlist Service 必须通过上述四种模式之一拿到商品描述。

> [!info] 建议复习原书图表：第 284 页 - 图 10-1
> Wishlist Service 需要 item_desc，但访问不到包含该数据的 Product 表——本章全部四种模式都在解决这一个缺口。

---

### 10.3 服务间通信模式 Interservice Communication（p285，图 10-2）

**机制**：需要读数据的服务，用某种远程访问协议**直接问**拥有者要。这是分布式系统中**最常见**的模式。

**三类延迟（原书给出的实测区间，务必记住量级）**：

| 延迟类型 | 定义 | 典型区间 |
| --- | --- | --- |
| 网络延迟（network latency） | 数据包往返服务的传输时间 | **30 ms – 300 ms** |
| 安全延迟（security latency） | 目标服务端点需要额外授权所耗时间 | **20 ms – 400 ms**（取决于安全级别） |
| 数据延迟（data latency） | 需要多次数据库调用才能凑齐返回数据 | **10 ms – 50 ms**（本例中 Catalog 需额外一次查询） |

> [!warning] 累加效应
> 三类延迟相加，**仅为拿到商品描述就可能耗掉接近 1 秒**。而且这是**每一次**心愿单请求都要付的成本——不是一次性的。

**耦合后果**：Wishlist 依赖 Catalog 可用 → 二者既**语义耦合**又**静态耦合**；Catalog 不可用则 Wishlist 也不可用；且 Wishlist 扩容时 Catalog **必须跟着扩容**。

**表 10-1 服务间通信模式权衡**：

| 优点 | 缺点 |
| --- | --- |
| 简单 | 网络/数据/安全延迟（性能差） |
| 没有数据量问题 | 可伸缩性与吞吐量问题 |
| — | 无容错（可用性问题） |
| — | 服务之间需要契约（contracts） |

---

### 10.4 列模式复制 Column Schema Replication（p287，图 10-3）

**机制**：把需要的**列复制到另一张表里**，让数据在别的限界上下文中也可用。本例中把 `item_desc` 列加进 Wishlist 表，Wishlist Service 从此不必再问 Catalog。

**同步机制**：商品创建/下架/描述变更时，Catalog Service 必须以某种方式通知 Wishlist Service（及其他复制方）——通常通过**异步**通信（队列、topic、事件流）。

> [!tip] 为什么优先异步
> 除非要求**即时的、事务性的**同步，否则异步优于同步：它提升响应性，并**降低服务之间的可用性依赖**。

**两大核心缺点**：
1. **数据同步与一致性**：复制品必须持续对齐；
2. **数据所有权治理困难**：数据被复制进别的服务所属的表中，那些服务**也能改这份数据**，尽管它们并不正式拥有它 → 引发更多一致性问题。

**仍有的好处**：读取方对自己的表做简单 SQL join/查询即可，**性能、容错、可伸缩性都显著提升**——恰好是 10.3 的三个缺点。

> [!warning] 作者的明确告诫
> "While in general we caution against use of this data access pattern for scenarios such as the Wishlist Service and Catalog Service example..." —— 一般**不建议**在类似场景使用。仅在以下情形可以考虑：**数据聚合（data aggregation）、报表（reporting）**，或其他模式因**数据量大 / 响应要求高 / 容错要求高**而不适用时。

**表 10-2 列模式复制权衡**：

| 优点 | 缺点 |
| --- | --- |
| 数据访问性能好 | 数据一致性问题 |
| 无可伸缩性/吞吐量问题 | 数据所有权问题 |
| 无容错问题 | 需要数据同步 |
| 无服务依赖 | — |

---

### 10.5 复制缓存模式 Replicated Caching（p288，图 10-4 ~ 10-7）

**机制**：利用**复制式内存缓存（replicated in-memory caching）**，让别的服务需要的数据直接存在于各自服务内，无需请求。定义要点：**数据保存在每个服务的内存中，并持续同步，使所有服务在任何时刻都持有完全相同的数据**。

#### 10.5.1 三种缓存模型对比（p289）

| 模型 | 数据在哪 | 是否同步 | 能否共享 | 对复制缓存模式的适用性 |
| --- | --- | --- | --- | --- |
| **单实例内存缓存**（图 10-4） | 每个服务各自的内存 | ❌ 不同步，各服务独有数据 | ❌ | 不适用：无法共享数据 |
| **分布式缓存**（图 10-5） | 外部缓存服务器 | ✅ 集中共享 | ✅ | **不适用**（见下三条理由） |
| **复制式缓存**（图 10-6） | 每个服务各自的内存 | ✅ 持续同步，完全一致 | ✅ | ✅ 本章模式 |

> [!warning] 为什么**分布式缓存**不适合本模式（三个理由）
> 1. **容错问题没解决**：依赖从"某个服务"转移到了"缓存服务器"，只是换了依赖对象；
> 2. **破坏数据所有权**：集中共享意味着别的服务也能改数据，可能造成缓存与所属数据库不一致（只能靠严格治理勉强缓解）；
> 3. **仍有网络延迟**：访问集中式缓存是远程调用，响应性不如内存复制缓存。

**支持复制缓存的产品**（原书列出）：**Hazelcast、Apache Ignite、Oracle Coherence**。注意：并非所有缓存产品都支持复制缓存，必须向厂商确认。

#### 10.5.2 应用形态（p290，图 10-7）

Catalog Service **拥有**商品描述的内存缓存（唯一可修改方），Wishlist Service 持有同一缓存的**只读内存副本**。Wishlist 不再需要调用 Catalog；Catalog 更新描述时，缓存产品会把更新传播到 Wishlist 的缓存中。

**三大优点**：响应性（内存直取，最快）、容错性（Catalog 挂了 Wishlist 仍能运行，Catalog 恢复后缓存自动重连，Wishlist 无感知）、可伸缩性（Wishlist 可独立于 Catalog 扩容）。

> [!quote] 软件架构第一定律（引自《Fundamentals of Software Architecture》）
> "everything in software architecture is a trade-off, and if an architect thinks they have discovered something that isn't a trade-off, it means they just haven't identified the trade-off yet."
> 作者用这条定律引出：复制缓存看似完美，但仍有四个缺点。

#### 10.5.3 四个缺点（p292）

| # | 缺点 | 细节 |
| --- | --- | --- |
| 1 | **启动时序依赖** | Catalog 拥有并负责填充缓存，**首个** Wishlist 实例启动时 Catalog 必须在线，否则 Wishlist 必须等待连接建立。**只有首个实例**受影响：Catalog 宕机期间其他 Wishlist 实例仍可启动（缓存数据从其他 Wishlist 实例传输）。一旦缓存就位，Catalog 再上下线都**不影响** Wishlist |
| 2 | **数据量** | 数据量过大（例如**超过 500 MB**）时可行性迅速下降。**每个服务实例各持一份**：500 MB 缓存 × 5 个实例 = **2.5 GB** 总内存。必须同时评估**缓存大小**与**需要该数据的服务实例总数** |
| 3 | **更新速率** | 数据变更速率过高时，复制缓存通常**无法保持完全同步**（取决于数据量与复制延迟）。**不适合高度易变的数据**（如商品库存计数）；**适合相对静态的数据**（如商品描述） |
| 4 | **配置与搭建管理** | 服务之间通过 **TCP/IP 广播与查找**互相发现；广播/查找范围过宽会导致 socket 握手耗时过长。云环境与容器化环境尤其困难：**IP 地址不可控且动态变化** |

> [!note] 原书笔误（如实标注）
> 第 292 页 "If the **TCI/IP** broadcast and lookup range is too broad" —— 应为 **TCP/IP**。

**表 10-3 复制缓存模式权衡**：

| 优点 | 缺点 |
| --- | --- |
| 数据访问性能好 | 云/容器化环境配置困难 |
| 无可伸缩性/吞吐量问题 | 不适合大数据量 |
| 容错性良好 | 不适合高更新速率 |
| 数据保持一致 | 初始服务启动依赖 |
| 数据所有权得以保留 | — |

---

### 10.6 数据域模式 Data Domain（p293，图 10-8）

**机制**：与第 9 章解决联合所有权时**同一个手法**——把共享的表放进**同一个 schema**，由多个服务共同访问。

**适用前提（前三种都被排除时才用它）**：

| 模式 | 被排除的原因 |
| --- | --- |
| 服务间通信 | Catalog Service 可靠性问题 + 网络延迟 + 额外数据检索开销 |
| 列模式复制 | 需要**高水平的数据一致性**，复制做不到 |
| 复制缓存 | **数据量太大** |
| **数据域** | ✅ 剩下的唯一解 |

**机制细节**：Wishlist 表与 Product 表放进同一共享 schema，**不再属于任何一个服务**，形成**更宽的限界上下文**；Wishlist Service 拿商品描述只需一条简单 SQL join。

**四大优点**：
1. 服务**完全解耦** → 可用性依赖、响应性、吞吐量、可伸缩性问题一并解决；
2. 响应性极好——普通 SQL 调用即可，无需在服务内做额外的数据聚合（复制缓存模式则需要）；
3. **数据一致性与完整性极高**——同一份数据无需传输/复制/同步；**外键约束可以真正施加**；视图、存储过程、触发器等数据库对象也能存在于数据域内（**保留这些完整性约束与数据库对象本身就是采用本模式的驱动力之一**）；
4. 无需额外契约——**表 schema 本身就是契约**。

> [!warning] "schema 即契约"是双刃剑
> 优点：**不需要**服务间传输数据的契约。
> 缺点：**失去了抽象层**。服务间通信与复制缓存模式中的契约是覆盖在表 schema 之上的抽象，允许表结构变更留在紧界限界上下文内、不外溢；而数据域形成的是**更宽的限界上下文**——域内任何表结构变更，都可能需要**多个服务一起改**。

**另一个缺点：数据访问安全**。Wishlist Service 在数据域中拥有**对全部数据的完整访问权**。本例无害，但现实中某些服务**不应**看到某些数据——紧界限界上下文 + 严格服务所有权 + 契约可以阻止这种越权访问，数据域做不到。

**表 10-4 数据域模式权衡**：

| 优点 | 缺点 |
| --- | --- |
| 数据访问性能好 | 更宽的限界上下文，变更管理困难 |
| 无可伸缩性/吞吐量问题 | 数据所有权治理 |
| 无容错问题 | 数据访问安全 |
| 无服务依赖 | — |
| 数据保持一致 | — |

---

### 10.7 四种数据访问模式横向决策矩阵

| 维度 | 服务间通信 | 列模式复制 | 复制缓存 | 数据域 |
| --- | --- | --- | --- | --- |
| 数据物理位置 | 留在所有者库中 | 复制到请求方表中 | 复制到请求方内存中 | 两表同处一个共享 schema |
| 响应性 | 差（可达 ~1 s） | 好 | **最好**（内存） | 很好（本地 SQL join） |
| 容错性 | 差（依赖所有者可用） | 好 | 好（仅首次启动依赖） | **最好**（完全无服务依赖） |
| 可伸缩性 | 差（必须陪跑扩容） | 好 | 好（独立伸缩） | 好 |
| 数据一致性 | 强（读的就是源数据） | 弱（需同步） | 中（更新率高时难同步） | **最强**（含外键约束） |
| 数据所有权 | 严格保留 | **被削弱**（复制方能改） | 保留（只读副本） | **共享**（治理困难） |
| 限界上下文 | 紧 | 中 | 紧 | **更宽** |
| 数据量适应 | 无限制 | 中 | **差**（>500 MB 不宜） | 无限制 |
| 契约需求 | 需要 | 需要同步机制 | 需要 | 不需要（schema 即契约） |
| 典型场景 | 默认首选 | 数据聚合 / 报表 | 小体积静态数据的高频读 | 前三者都不行时的兜底 |

> [!tip] 决策判据（按此顺序问自己）
> 1. 数据量小、相对静态、读极频繁 → **复制缓存**；
> 2. 只用于聚合/报表/可容忍不一致 → **列模式复制**；
> 3. 要求强一致 + 外键/视图/存储过程，且能接受宽限界上下文 → **数据域**；
> 4. 其余（尤其是默认、简单优先） → **服务间通信**，但要清楚延迟账单与耦合代价。

---

### 10.8 Sysops Squad Saga：工单派单的数据访问（p295–298）

**筛选过程（把四种模式逐个排除）**：

| 模式 | 结论 | 理由 |
| --- | --- | --- |
| 服务合并 | ❌ | 两个服务处在**完全不同的域**（用户管理 vs 核心工单） |
| 共享数据域 | ❌ | Ticket Assignment Service 已连 ticketing 数据域，**不能连两个 schema**；且两域不应把表并进同一 schema |
| 服务间通信 | 备选 | 可行，但性能与容错都不理想 |
| **内存复制缓存** | ✅ | 数据量小、数据相对静态 |

**量化分析（本章最有价值的实测式推理，务必记住数字）**：

| 参数 | 数值 |
| --- | --- |
| 专家总数 | **900 人** |
| 每位专家所需数据（技能、服务区域、标准排班可用性） | **约 1.3 KB** |
| 数据总量 | **约 1200 KB（~1.2 MB）** |
| 数据特性 | **相对静态**（实时位置来自其他系统） |
| User Management Service 最大实例数 | **2** |
| Ticket Assignment Service 峰值最大实例数 | **4** |

> [!tip] 为什么这个量级"不是问题"
> 对照 10.5.3 的 500 MB 阈值：1.2 MB 的数据即使按实例数复制，总内存占用也微不足道。作者强调的方法是：**用最大预期实例数做保守估算**，而不是平均实例数。

**后续找出的两个负面权衡（团队自主分析）**：
1. **启动依赖**：Ticket Assignment Service 无法在 User Management Service 未启动时工作。
   - **反驳性论证**（Addison）：若改用远程调用，User Management 一挂，Ticket Assignment **立刻**不可用；而复制缓存**只要缓存已填充**就不再依赖它 → **复制缓存在这个场景下其实更容错**。结论：只需注意启动依赖即可。
2. **团队能力风险**：没人做过复制缓存。Taylen 自告奋勇做 PoC 与产品调研，Addison 负责**许可成本**与**部署环境技术限制**（可用区跨界、防火墙等）。

> [!note] 值得复制的架构师做法
> 本章展示了一个完整的**假设驱动（hypothesis-based）**决策流程：先提出假设（用复制缓存）→ 主动收集**反面证据** → 量化（数据量 × 实例数）→ 识别团队/成本/环境风险 → PoC 验证 → 专家（Logan）复核 → 写 ADR。

**ADR：Use of In-Memory Replicated Caching for Expert Profile Data（p297–298）**

```
Context
The Ticket Assignment Service needs continuous access to the expert profile table, which
is owned by the User Management Service in a separate bounded context. Access to the
expert profile information can be done through interservice communication, in-memory
replicated caching, or a common data domain.

Decision
We will use replicated caching between the User Management Service and the Ticket
Assignment Service, with the User Management Service being the sole owner for write
operations.
Because the Ticket Assignment Service already connects to the shared ticket data domain
schema, it cannot connect to an additional schema. In addition, since the user manage-
ment functionality and the core ticketing functionality are in two separate domains, we do
not want to combine the data tables in a single schema. Therefore, using a common data
domain is not an option.
Using an in-memory replicated cache resolves the performance and fault-tolerance issues
associated with the interservice communication option.

Consequences
At least one instance of the User Management Service must be running when starting the
first instance of the Ticket Assignment Service.
Licensing costs for the caching product would be required for this option.
```

> [!info] 建议复习原书图表：第 291 页 - 图 10-7
> 复制缓存数据访问模式：Catalog 拥有可写缓存，Wishlist 持有只读内存副本——对应 Sysops Squad 中 User Management（写方）与 Ticket Assignment（只读副本）的关系。

> [!question] 第 10 章自测
> 1. 为什么"把 REST 换成消息"并不能解决跨服务读数据的性能问题？
> 2. 四种数据访问模式分别是什么？贯穿示例（Wishlist / Catalog）要解决的具体缺口是什么？
> 3. 服务间通信模式的三类延迟各是多少毫秒？累加后可能达到什么量级？
> 4. 服务间通信为什么会导致"必须陪跑扩容"？
> 5. 列模式复制的同步为什么优先用异步？它的两大缺点是什么？作者一般不推荐它，例外场景有哪些？
> 6. 三种缓存模型（单实例内存 / 分布式 / 复制式）的核心差异？分布式缓存为什么不适合本模式的三个理由？
> 7. 支持复制缓存的产品有哪些？
> 8. 复制缓存的四个缺点分别是什么？500 MB 与 2.5 GB 这两个数字怎么来的？
> 9. 为什么说复制缓存"不适合库存计数，适合商品描述"？
> 10. 数据域模式为什么能施加外键约束、保留视图/存储过程/触发器？这对架构决策意味着什么？
> 11. "schema 即契约"为什么同时是优点和缺点？
> 12. 数据域模式的数据访问安全缺陷具体指什么？
> 13. Sysops Squad 的量化推理：900 专家 × 1.3 KB = ? 实例数分别是多少？为什么结论是"不是问题"？
> 14. 团队提出的两个负面权衡是什么？Addison 如何论证"复制缓存其实更容错"？
> 15. 本章的 ADR 里明确写了哪两条 Consequences？

---

## 第 11 章 管理分布式工作流（p299–321）

> [!abstract] 本章主线
> 第 2 章识别出动态量子耦合的三个维度：**通信（communication）、一致性（consistency）、协调（coordination）**。本章专攻**协调**——把两个或多个服务组合起来完成某项领域工作。两种基本协调模式：**编排 Orchestration**（有中心编排器）与**协同 Choreography**（无中心，服务像舞伴一样互相配合）。核心结论：**工作流越复杂、错误分支越多，越需要编排器；越追求吞吐与并行、错误场景越少，越适合协同。**

> [!note] 术语约定（本书最易混淆的一组，务必先对齐）
> | 英文 | 本书含义 | 本笔记中文 |
> | --- | --- | --- |
> | **Orchestration** | 有中心 **Orchestrator / Mediator** 统管工作流 | **编排**（中心化） |
> | **Choreography** | **无**中心协调者，各服务按事先编好的"舞步"自发配合 | **协同**（去中心化） |
>
> 注意：第 9 章的 "Orchestrated Request-Based Pattern"（编排式请求驱动）用的就是本章的 Orchestration 概念。

### 11.1 引子：能不能"永远只用协同"？（p299）

Austen 想直接写一条 ADR 规定"新架构只用 choreography 以保持一致解耦"，被 Logan 拦下。

> [!quote] Logan 导师的名言
> "**Never use absolutes when talking about architecture, except when talking about absolutes.** In other words, never say never."
> 架构里几乎没有"永远 / 绝不"适用的决策。这是全书"没有银弹"立场的最直白表达。

### 11.2 动态量子耦合三维度与两种拓扑（p299–300，图 11-1 / 11-2）

> [!info] 建议复习原书图表：第 300 页 - 图 11-1
> 动态量子耦合三维度：**通信、一致性、协调**。本章处理"协调"这一维——这也是第 2 章命名的那些模式（Saga 等）的由来。

> [!info] 建议复习原书图表：第 300 页 - 图 11-2
> 编排与协同的**拓扑差异**：区分两者的判别特征只有一个——**有没有编排器（orchestrator）**。

---

### 11.3 编排 Orchestration 通信风格（p301）

#### 11.3.1 概念：交响乐团与指挥（p301，图 11-3）

**Orchestrator**（有时也叫 mediator）负责：工作流状态、可选行为、错误处理、通知以及一系列工作流维护工作。命名源自交响乐团——**指挥（conductor）**把各不完整的声部同步成一首完整乐曲。

> [!warning] 微服务里是"每个工作流一个编排器"，不是全局 ESB
> "microservices have an orchestrator per workflow, **not** a global orchestrator such as an enterprise service bus (ESB)."
> 微服务的核心目标之一是解耦，而 ESB 这类全局组件会制造**不受欢迎的耦合点**。图 11-3 中 A–D 是各自拥有限界上下文、数据与行为的领域服务，Orchestrator **一般不承载**它所协调的工作流之外的任何领域行为。

#### 11.3.2 正常路径示例：Penultimate Electronics 在线下单（p302，图 11-4）

| 步骤 | 调用方 | 被调方 | 同步/异步 | 理由 |
| --- | --- | --- | --- | --- |
| 1 | Order Placement Orchestrator | Order Placement Service | **同步** | 记录订单并立即返回状态 |
| 2 | Orchestrator | Payment Service | **同步** | 更新支付信息，需即时确认 |
| 3 | Orchestrator | Fulfillment Service | **异步** | 订单履约**没有严格时序依赖**（例如一天只处理几次），没必要承担同步开销 |
| 4 | Orchestrator | Email Service | **异步** | 通知用户，非关键路径 |

> [!tip] 同步/异步的判据（原书给出的）
> "no strict timing dependencies exist for order fulfillment, unlike payment verification." 有严格时序依赖 → 同步；无 → 异步，省掉同步开销。图中虚线即表示异步（对时间不敏感的调用）。

#### 11.3.3 错误场景一：支付被拒（p303，图 11-5）

Order Placement 照常更新订单；Payment Service 拒绝支付（如信用卡过期）→ 通知编排器 → 编排器（通常异步）调用 Email Service 通知客户下单失败 → **同时更新 Order Placement Service 的状态**（它还认为这是一个活跃订单）。

> [!note] 这里已经埋下 Saga 伏笔
> 原书自注："we're allowing each service to maintain its own transactional state, modeling our 'Fairy Tale Saga(**seo**) Pattern' on page 333." 事务管理详见第 12 章。

#### 11.3.4 错误场景二：缺货需补订（back order）（p304，图 11-6）

工作流走得更远时 Fulfillment Service 报告缺货 → 编排器必须**退款**（原书顺带点出："this is why many online services don't charge until shipment, not at order time"——**很多电商发货时才扣款，就是为了避开这条补偿路径**）→ 并更新 Order Placement Service 的状态。

> [!tip] 编排器最被低估的优点
> "even in the most elaborate error scenarios, the architect **wasn't required to add additional communication paths that weren't already there**" —— 处理最复杂的错误场景时，**不需要新增任何幸福路径之外的通信链路**。这与协同形成鲜明对比（见 11.4.1）。

#### 11.3.5 编排风格的优缺点（p305，表 11-1）

| 优点 | 说明 | 缺点 | 说明 |
| --- | --- | --- | --- |
| **集中式工作流** | 复杂度上升时，拥有统一的状态与行为组件是有益的 | **响应性** | 所有通信都要经过中介，形成潜在吞吐瓶颈 |
| **错误处理** | 有工作流状态所有者，错误处理大为受助 | **容错** | 编排器成为**工作流的单点故障**（可用冗余解决，但增加复杂度） |
| **可恢复性** | 编排器监控工作流状态，可加入重试逻辑应对领域服务短期故障 | **可伸缩性** | 协调点（编排器）更多，削减了并行潜力，伸缩不如协同 |
| **状态管理** | 有编排器使工作流状态**可查询**，为其他工作流和瞬态状态提供落脚点 | **服务耦合** | 中心编排器与领域组件之间耦合更高（有时是必要的） |

> [!note] 原书笔误（如实标注）
> 第 323 页 "the workflow **preceeds** as normal" —— 应为 **proceeds**。

---

### 11.4 协同 Choreography 通信风格（p306）

**隐喻**：不是临时即兴表演——"舞步"由编舞者/架构师**事先规划**，但执行时**没有中心协调者**。每个服务像舞伴一样参与。

#### 11.4.1 幸福路径与两个错误场景（p306–308，图 11-7 / 11-8 / 11-9 / 11-10）

**幸福路径（图 11-7）**：初始请求进入职责链上的第一个服务（Order Placement）→ 更新内部订单记录 → 发异步请求给 Payment Service → 支付完成后 Payment 产生消息给 Fulfillment Service → 后者安排配送并向 Email Service 发消息。

**错误场景一：支付失败（图 11-8）**。Payment Service 不再给 Fulfillment 发消息，而是向 Email Service 与 Order Placement Service 各发一条失败消息以更新订单状态。**代价：只多了 1 条原本不存在的通信链路**——看起来还不算糟。

**错误场景二：缺货（图 11-9 / 11-10）**。此时工作流**已完成多步**。由于每个服务各自实现自己的事务性（原书自注：这是 "Anthology Saga(**aec**) Pattern" p349 的例子），出错时**每个服务都必须向其他服务发出补偿消息**：Fulfillment 发现错误后，应生成符合自己限界上下文的事件（可能是广播消息），由 Email、Payment、Order Placement 订阅。

> [!warning] 协同的真正陷阱
> "the error case (and others) keeps adding more complexity to the choreographed solution" —— **每一个错误场景都会迫使领域服务之间互相连接，不断新增幸福路径不需要的通信链路**（图 11-10 一目了然）。初看更简单的图 11-7，在错误分支堆积后复杂度反超图 11-4。

#### 11.4.2 语义耦合 vs 实现耦合（p309，图 11-11 / 11-12）

**定义**：任何工作流都有一定量的**语义耦合（semantic coupling）**——问题域本身固有的耦合。例如 Sysops Squad 的派单流程：客户必须发起请求 → 技能必须匹配到具体专家 → 再与排班和位置交叉比对。架构师**建模**这种交互的方式，就是**实现耦合**。

> [!quote] 本章最重要的一句话
> "An architect can **never reduce semantic coupling via implementation, but they can make it worse.**
> （架构师永远无法通过实现手段**减少**语义耦合，但可以让它变得更糟。）"

**分层单体 vs 模块化单体（图 11-11 / 11-12）**：

| 架构 | 切分依据 | "Catalog Checkout" 落在哪 |
| --- | --- | --- |
| 传统分层架构（左） | **技术能力**：持久化层、业务规则层…… | 被**涂抹（smeared）**在各实现层里 |
| 模块化单体 / 领域分区（右） | **领域关注点**：Catalog Checkout、Update Inventory | 只出现在**对应的领域组件与数据库**中 |

> [!tip] 由此得到的行动原则
> "**The major lesson of the last decade of architecture design is to model the semantics of the workflow as closely as possible with the implementation.**"
> 若架构的组织方式与领域一致，工作流实现的复杂度就与语义复杂度相当；若额外强加技术分层，就必须**同时**应对语义复杂度和实现复杂度。
>
> **但额外复杂度有时是值得的**：分层架构的动机之一是靠整合架构模式（如数据库连接池）省钱——这时权衡的是"技术分区带来的成本节省" vs "额外强加的复杂度"，很多情况下成本赢了。

#### 11.4.3 协同中的工作流状态管理：三种方案（p311）

编排方案的状态所有者显而易见（编排器；也有人做无状态编排器以换取更高伸缩性）。**协同没有明显的状态所有者**，常见三种选项：

**方案 A：Front Controller 模式（p311，图 11-13，表 11-2）**
把状态责任放在职责链上**第一个被调用的服务**（本例为 Order Placement Service）——它同时持有"订单"与"工作流状态"两类信息，其他领域服务必须有通往它的通信链路来查询和更新订单状态。

| 优点 | 缺点 |
| --- | --- |
| 在协同中创造出一个**伪编排器**（pseudo-orchestrator） | 给领域服务增加了额外的工作流状态 |
| 使查询订单状态变得**轻而易举** | 增加通信开销 |
| — | 因集成通信"喋喋不休"（chatter）而损害性能与伸缩 |

**方案 B：无状态协同 Stateless Choreography（p313，表 11-3）**
完全不保存瞬态工作流状态，靠**查询各个服务**来拼出实时快照。简化了首个服务的状态，但**大幅增加网络 chatter**。客户想查订单状态时，必须构建一个工作流去逐个询问各领域服务。

| 优点 | 缺点 |
| --- | --- |
| 高性能与高伸缩 | 工作流状态必须**即时拼装** |
| 极度解耦 | 复杂度随工作流复杂度**迅速上升** |

**方案 C：印记耦合 Stamp Coupling（p313，表 11-4）**
把额外的工作流状态**存进服务间传递的消息契约**里。每个领域服务更新自己那部分整体状态，然后传给职责链上的下一个。于是任何该契约的消费方都能查看工作流状态，无需逐个查询服务。

| 优点 | 缺点 |
| --- | --- |
| 领域服务可传递工作流状态，无需额外查询状态所有者 | 契约必须**变大**以容纳工作流状态 |
| 消除了对 front controller 的需要 | **不提供即时（just-in-time）状态查询** |

> [!note] 部分解
> 原书明说 stamp coupling 只是"partial solution"——它仍**没有**给用户提供单一查询入口，只是让状态随工作流在服务间传递，并为每个服务提供额外上下文。第 13 章会进一步讨论契约如何增减协同方案中的工作流耦合（详见 "Stamp Coupling for Workflow Management" p378）。

#### 11.4.4 协同风格的优缺点（p314，表 11-5）

| 优点 | 说明 | 缺点 | 说明 |
| --- | --- | --- | --- |
| **响应性** | 单点阻塞更少，并行机会更多 | **分布式工作流** | 没有工作流所有者，错误管理与边界条件更难 |
| **可伸缩性** | 缺少编排器这类协调点，可更独立地伸缩 | **状态管理** | 没有集中状态持有者，持续状态管理受阻 |
| **容错性** | 没有单一编排器，可用多实例增强容错 | **错误处理** | 领域服务必须掌握更多工作流知识，错误处理更难 |
| **服务解耦** | 无编排器 = 更少耦合 | **可恢复性** | 没有编排器去重试与补救，恢复更难 |

---

### 11.5 编排 vs 协同的权衡（p315，图 11-14）

**状态所有者与耦合的关系**：状态所有权总要落在某处——要么是正式的 mediator（编排器），要么是协同中的 front controller。**移除中介会迫使服务之间产生更高频的通信**，这本身可能就是一笔划算的交易。

> [!info] 建议复习原书图表：第 316 页 - 图 11-14
> 横轴是工作流复杂度，纵轴是"对编排器的需要程度"——**随着工作流复杂度上升，对编排器的需要成正比上升**。协同的甜蜜点在复杂度低处。

**判据汇总**：

| 判据 | 倾向 |
| --- | --- |
| 工作流需要高伸缩/高吞吐，错误场景少或不频繁 | **协同** |
| 工作流复杂、含边界与错误条件 | **编排** |
| 工作流中语义复杂度越高 | 编排器越有价值（因为实现无法改善语义耦合，只能别再把它变糟） |

**与第 12 章 Saga 模式的对应关系（重要索引）**：

| 通信风格 | 对应的 Saga 模式（含原书缩写与页码） |
| --- | --- |
| **协同** | Phone Tag Saga(**sac**) p330、Time Travel Saga(**sec**) p336、Anthology Saga(**aec**) p349；混合用力过猛时 → Horror Story(**aac**) p343 |
| **编排** | Epic Saga(**sao**) p325、Fairy Tale Saga(**seo**) p333、Fantasy Fiction Saga(**aao**) p340、Parallel Saga(**aeo**) p346 |

> [!tip] 缩写速记（第 12 章会展开）
> 三个字母依次表示：**通信（s=synchronous 同步 / a=asynchronous 异步）**、**一致性（a=atomic 原子 / e=eventual 最终）**、**协调（o=orchestrated 编排 / c=choreographed 协同）**。例如 `seo` = 同步通信 + 最终一致 + 编排协调。

---

### 11.6 Sysops Squad Saga：主工单流的工作流管理（p317–321）

**待建模的主工单流（四/五个服务）**：

**面向客户的操作**
1. 客户通过 **Ticket Management Service** 提交故障工单，并拿到工单号。

**后台操作**
1. **Ticket Assignment Service** 为工单找到合适的 Sysops 专家；
2. Ticket Assignment Service 把工单**路由**到该专家的移动设备；
3. 通过 **Notification Service** 通知客户"专家正在赶来"；
4. 专家修好问题并**标记工单完成**，结果发回 Ticket Management Service；
5. Ticket Management Service 通知 **Survey Service** 让客户填写问卷。

**决策过程（Logan 引导的三问）**——这是本书展示"如何做权衡分析"最完整的一段：

| # | 关注点 | 结论 | 记分 |
| --- | --- | --- | --- |
| 1 | **丢失/错送工单**（业务已抱怨，成为优先事项） | "更容易控制工作流"→ 编排更好：所有工作流问题都可在编排器里处理 | **编排** ✅（表 11-6） |
| 2 | **随时查询工单状态**（业务要求，也便于跟踪指标） | 看似需要编排器；但 Addison 指出：**可以查询任一服务是否处理了某一步，或用 stamp coupling** → 两者都可行 | **双方都得分**（表 11-7） |
| 3 | **错误处理**（客户可取消工单；因专家可用性、移动设备断连、专家在客户现场延误而需**重新派单**） | "复杂的工作流必须有个去处，要么在编排器里，要么散落在各个服务里。能有一个地方集中处理错误是好事" → 协和在这一点上得分很差 | **编排** ✅（表 11-8） |

> [!tip] 方法亮点："这不是零和游戏"
> Logan："**this isn't a zero-sum game**——It's possible that both or neither work just as well." 权衡表的每一格都要独立评估，**允许两边同时得分、也允许两边都不得分**，不能预设"总有一方胜出"。

**最终权衡表（表 11-8）**：

| 关注点 | 编排 Orchestration | 协同 Choreography |
| --- | --- | --- |
| 工作流控制（Workflow control） | ✅ | — |
| 状态查询（State query） | ✅ | ✅ |
| 错误处理（Error handling） | ✅ | — |

**ADR：Use Orchestration for Primary Ticket Workflow（p321）**

```
Context
For the primary ticket workflow, the architecture must support easy tracking of lost or mis-
tracked messages, excellent error handling, and the ability to track ticket status. Either an
orchestration solution illustrated in Figure 11-16 or a choreography solution illustrated in
Figure 11-15 will work.

Decision
We will use orchestration for the primary ticketing workflow.
We modeled orchestration and choreography and arrived at the trade-offs in Table 11-8.

Consequences
Ticketing workflow might have scalability issues around a single orchestrator, which
should be reconsidered if current scalability requirements change.
```

> [!info] 建议复习原书图表：第 318 页 - 图 11-15 / 图 11-16
> 同一条主工单流的两种建模：图 11-15 为协同（链式消息），图 11-16 为编排（中心编排器）。对比两张图可直观看到"错误分支如何长出新的通信链路"。

> [!note] Consequences 写得极好，值得模仿
> 它没有粉饰：明确指出"单一编排器可能带来可伸缩性问题"，并给出**触发复审的条件**——"if current scalability requirements change"。好的 ADR 应该写明**什么情况下要重新审视这个决策**。

> [!question] 第 11 章自测
> 1. 动态量子耦合的三维度是什么？本章处理哪一维？
> 2. 区分编排与协同的判别特征是什么？为什么微服务要"每个工作流一个编排器"而不是 ESB？
> 3. 图 11-4 中哪些调用是同步、哪些是异步？判据是什么？
> 4. 编排风格处理"支付被拒"与"缺货"两个错误场景时分别怎么做？为什么说它**不需要新增通信链路**？
> 5. 编排风格的 4 个优点与 4 个缺点？
> 6. 协同风格的"舞伴"隐喻想表达什么？幸福路径看起来更简单，为什么错误分支会反超？
> 7. 什么是语义耦合 vs 实现耦合？"架构师永远无法减少语义耦合，只能让它更糟"怎么理解？
> 8. 分层单体 vs 模块化单体中 "Catalog Checkout" 的位置差异说明了什么？为什么说额外复杂度有时是值得的？
> 9. 协同中管理工作流状态的三种方案各是什么？各自的表（11-2 / 11-3 / 11-4）权衡？
> 10. Stamp coupling 为什么只是"部分解"？它不解决什么问题？
> 11. 协同风格的 4 个优点与 4 个缺点？与编排的优缺点是否恰好互补？
> 12. "随着工作流复杂度上升，对编排器的需要成正比上升"——图 11-14 的结论怎么用于决策？
> 13. Saga 缩写（如 sao / sec / aec）三个字母分别代表什么？哪些 Saga 属编排、哪些属协同？
> 14. Sysops Squad 主工单流的 6 个步骤是什么？
> 15. 三个关注点（丢单、状态查询、错误处理）分别是怎么记分的？为什么状态查询两边都得分？
> 16. 本 ADR 的 Consequences 是什么？为什么值得模仿？

---

## 第 12 章 事务型 Saga（p323–364）

> [!abstract] 本章主线
> 分布式事务**缺乏原子性**（见第 9 章 p263），因此"出错时会发生什么"才是分布式事务真正有趣的地方。本章把第 2 章的三维交叉矩阵展开成**八种 Saga 模式**，逐一评级；然后给出两种错误管理路线——**补偿更新（compensating updates）** vs **状态管理 + 最终一致性**；最后给出落地技术（注解/特性 + 代码走查工具）。

### 12.1 引子：Austen 撞进了 Horror Story（p323）

Austen 设计的工作流被 Addison 一眼认出是"horror story"——Logan 直接猜中：**异步通信 + 原子事务性 + 协同** = Horror Story(aac) 反模式。

**Saga 概念的来源**：
- Saga 概念**早于微服务**，最初关注的是在早期分布式架构中**限制数据库锁的作用域**；
- 一般认为提出该概念的论文出自 **1987 年 ACM 会议论文集**；
- **Chris Richardson** 在《Microservices Patterns》(Manning) 及其网站的 "Saga Pattern" 部分，把微服务中的 saga 描述为：**一系列本地事务，每次更新都发布一个事件，从而触发序列中的下一次更新；若任一更新失败，saga 发出一系列补偿更新（compensating updates）来撤销此前所做的改动**。

> [!warning] 关键提醒
> Richardson 描述的只是八种可能中的一种（即 Epic Saga(sao)）。**本章的存在意义就是告诉你还有另外七种。**

### 12.2 八种 Saga 模式总览（p324，表 12-1）

**三维度的取值**：**通信**（Synchronous 同步 / Asynchronous 异步）、**一致性**（Atomic 原子 / Eventual 最终）、**协调**（Orchestrated 编排 / Choreographed 协同）。

> [!tip] 缩写记法（原书贴心设计）
> 每个模式名后带上三个字母的上标，按**字母序**对应三维度取值：第 1 位 = 通信（**s/a**），第 2 位 = 一致性（**a/e**），第 3 位 = 协调（**o/c**）。例如 `Epic Saga(sao)` = **s**ynchronous + **a**tomic + **o**rchestrated。作者明说"不想让你背名字"，所以给了这套助记编码。

**表 12-1（完整保留）**：

| 模式名 | Communication | Consistency | Coordination |
| --- | --- | --- | --- |
| Epic Saga(**sao**) | Synchronous | Atomic | Orchestrated |
| Phone Tag Saga(**sac**) | Synchronous | Atomic | Choreographed |
| Fairy Tale Saga(**seo**) | Synchronous | Eventual | Orchestrated |
| Time Travel Saga(**sec**) | Synchronous | Eventual | Choreographed |
| Fantasy Fiction Saga(**aao**) | Asynchronous | Atomic | Orchestrated |
| Horror Story(**aac**) | Asynchronous | Atomic | Choreographed |
| Parallel Saga(**aeo**) | Asynchronous | Eventual | Orchestrated |
| Anthology Saga(**aec**) | Asynchronous | Eventual | Choreographed |

> [!info] 建议复习原书图表：第 325 页 - 图 12-1
> 同构图（isomorphic diagrams）的图例——后续八种模式都用这套通用符号展示服务间交互，作者称之为 ISO architecture interaction diagrams。每个模式**只画其区别于其他模式的特征**，不重复展示所有交互。

---

### 12.3 Epic Saga(sao)（p325–329，图 12-2 / 12-3 / 12-4 / 12-5）

**定位**：许多人理解的"传统 saga"，因协调方式为编排，也称 **Orchestrated Saga**。

> [!tip] 极强的直觉锚点
> "if a monolithic system were added to this diagram in Figure 12-2, it would be the **origin (0, 0, 0)**, lacking distribution entirely."
> 单体系统就坐在这个三维空间的**原点**。Epic Saga 的目标就是**模仿单体行为**——所以它对传统事务系统出身的架构师/开发者最熟悉。

**机制**：编排器编排一个包含三个服务更新的工作流，要求三者**要么全成功、要么全失败**。

> [!warning] 关于"模式"本身的重要认知
> "Many nascent or naive architects trust that, because a pattern exists for a problem, it represents a clean solution. However, **the pattern is recognition of only commonality, not solvability**."
> 模式的存在只说明"这个情况很常见"，**不代表它已被很好地解决**。分布式事务就是最佳反例。

**补偿更新（compensating update）**：在分布式事务作用域内，逆转另一个服务已执行的数据写操作（如反向 update、重新插入已删行、删除已插行）。

| 图 | 场景 |
| --- | --- |
| 图 12-4 | 成功的编排式事务 Epic Saga（使用补偿事务框架） |
| 图 12-5 | 出错时，mediator 必须向其他服务发送补偿请求 |

**Epic Saga 的四维评级特征**：

| 维度 | 评价 | 说明 |
| --- | --- | --- |
| 耦合水平 | **极高**（八个模式中最高） | 同步 + 原子 + 编排，三维全满 |
| 复杂度 | 低 | 同步调用缓解了部分复杂度——不必担心竞态与死锁 |
| 响应性/可用性 | 低 | 编排器必须确认全部参与者成功或失败，形成**时序瓶颈**；任一服务不可用即失败 |
| 伸缩/弹性 | **极低** | 同上 |

**表 12-2 Epic Saga(sao) 评级**：

| 维度 | 评级 |
| --- | --- |
| Communication | Synchronous |
| Consistency | Atomic |
| Coordination | Orchestrated |
| Coupling | **Very high** |
| Complexity | Low |
| Responsiveness/availability | Low |
| Scale/elasticity | **Very low** |

> [!note] 为什么它这么流行
> 它建模了熟悉的行为、有成熟的名字、且**干系人常常要求**（有时是强令）状态变更必须同步——无论技术约束如何。但作者明确说：许多其他动态量子耦合模式可能提供**更好的权衡组合**。

---

### 12.4 Phone Tag Saga(sac)（p330–333，图 12-6 / 12-7）

**定位**：把 Epic Saga 的**协调**从编排改为**协同**。

> [!info] 建议复习原书图表：第 330 页 - 图 12-6
> Phone Tag 采用松耦合通信。名字源自北美的儿童游戏 **Telephone（传话游戏）**：孩子们围成圈，一人把秘密耳语给下一个人，依次传递，最后由最后一人说出听到的版本。

**机制**：没有正式编排器，但原子性仍需要某种协调 → **最初被调用的服务成为协调点（front controller）**。它完成工作后把请求传给工作流中的下一个服务，直到成功；**一旦出错，每个服务都必须内置沿链回发补偿请求的逻辑**。

**为什么还需要它**（这是一个"罕见组合"）：一般选协同的人也会选异步。Phone Tag 是同步+协同，其价值在于——**同步调用确保每个领域服务在调用下一个之前完成自己那部分，消除了竞态条件**。若错误条件容易解决、或领域服务能用**幂等与重试**，则相对 Epic Saga 可构建更高的并行规模。

| 维度 | 评价 |
| --- | --- |
| 耦合水平 | **高**（比 Epic 略低：放松了协调一维；但原子性要求不变，工作流复杂度被分发到各领域服务） |
| 复杂度 | **高**（比 Epic 显著更高；复杂度**与工作流的语义复杂度成线性正比**；可用 stamp coupling 把工作流信息放进消息以维持状态，但增加了每个服务的上下文开销） |
| 响应性/可用性 | 低（非错误路径更快，因为没有协调者；但**错误条件慢得多**——每个服务都要回卷调用链） |
| 伸缩/弹性 | 低（比 Epic 略好，因为少了一个可能成为瓶颈的 mediator；但仍有两个维度紧耦合） |

**表 12-3 Phone Tag Saga(sac) 评级**：Communication=Synchronous，Consistency=Atomic，Coordination=Choreographed，Coupling=**High**，Complexity=**High**，Responsiveness/availability=Low，Scale/elasticity=Low。

> [!tip] 关于"耦合奇点"
> "A nice feature of nonorchestrated architectures is the **lack of a coupling singularity**, a single place the workflow couples to." 无编排架构没有"工作流耦合到某一点"的奇点——**通常，降低耦合就能提升规模**（"In general, reducing coupling increases scale."）。

**适用**：**简单**、错误条件不多、但需要更高规模的工作流。

---

### 12.5 Fairy Tale Saga(seo)（p333–335，图 12-8 / 12-9）

**定位**：同步通信 + **最终一致** + 编排。童话之所以为童话：情节简单、结局美满。

**机制**：编排器存在，负责协调请求、响应与错误处理；但**编排器不负责管理事务**——事务职责由**每个领域服务各自保留**。因此编排器**可以**管理补偿调用，但**不要求这些调用发生在活动事务之内**。

> [!tip] 为什么放宽原子性带来巨大收益
> "if a service is down temporarily, eventual consistency allows for **caching a change until the service restores**." 服务临时下线时，可以把变更缓存起来等它恢复——原子事务做不到这一点。

| 维度 | 评价 |
| --- | --- |
| 耦合水平 | **高**（同步通信 + 编排协调两维拉满；但**最麻烦的耦合驱动因素——事务性——消失了**） |
| 复杂度 | **极低**（最方便的两个选项：编排 + 同步；配上最松的约束：最终一致） |
| 响应性/可用性 | **中**（虽是同步调用，但 mediator 需要维持的"进行中事务"时序敏感状态更少，负载均衡更好；真正的性能飞跃要等异步模式） |
| 伸缩/弹性 | **高**（去掉事务耦合后，每个服务可更独立地伸缩） |

**表 12-4 Fairy Tale Saga(seo) 评级**：Communication=Synchronous，Consistency=Eventual，Coordination=Orchestrated，Coupling=High，Complexity=**Very low**，Responsiveness/availability=**Medium**，Scale/elasticity=**High**。

> [!note] 流行度
> 原书称这是"much more attractive pattern and appears commonly in many microservices architectures"——**最常见的微服务选择之一**：有 mediator 便于管理工作流、同步是最容易的通信选择、最终一致性移除了最难的协调挑战（尤其对错误处理）。

---

### 12.6 Time Travel Saga(sec)（p336–339，图 12-10 / 12-11）

**定位**：同步 + 最终一致 + **协同**。无中心 mediator，工作流职责完全落在参与的领域服务上。

**机制**：每个服务接受请求、执行动作、再把请求转发给另一个服务。可实现 **Chain of Responsibility** 设计模式或 **Pipes and Filters** 架构风格——任何**单向、单序列步骤**的工作流。每个服务"拥有"自己的事务性，因此架构师必须把工作流错误条件**设计进领域设计**。

> [!tip] 名字的含义
> "It is called Time Travel Saga(sec) because **everything is decoupled from a time standpoint**: each service owns its own transactional context, making workflow consistency **temporally gradual**——the state will become consistent over time based on the design of the interaction."
> 一致性是**随时间渐进**达成的，故名"时间旅行"。

| 维度 | 评价 |
| --- | --- |
| 耦合水平 | **中**（无编排器降低的耦合，被仍存在的同步通信耦合抵消） |
| 复杂度 | 低（去掉事务性降低了复杂度；**准专用**——极适合高速吞吐、单向通信的架构） |
| 响应性/可用性 | **中**（对"为其量身定制"的系统很高；对复杂错误处理很低——每个服务都要自行恢复最终一致，同步调用带来大量开销） |
| 伸缩/弹性 | **高**（只有再加上异步才能更好，即 Anthology Saga(aec)） |

**表 12-5 Time Travel Saga(sec) 评级**：Communication=Synchronous，Consistency=Eventual，Coordination=Choreographed，Coupling=**Medium**，Complexity=Low，Responsiveness/availability=Medium，Scale/elasticity=High。

**适用**：**"fire and forget" 式工作流**——电子数据摄取（electronic data ingestion）、批量交易等，追求极高吞吐。

> [!tip] 它是一块"跳板"
> "The Time Travel Saga(sec) pattern provides an **on-ramp** to the more complex but ultimately scalable Anthology Saga(aec) pattern." 同步通信更容易推理、实现和调试——**如果 Time Travel 的伸缩性已经够用，就不必拥抱更复杂但更可伸缩的替代方案**。

---

### 12.7 Fantasy Fiction Saga(aao)（p340–342，图 12-12 / 12-13）

**定位**：**异步**通信 + **原子**一致性 + **编排**协调。除通信方式外与 Epic Saga 完全相同。

**为什么它是"奇幻小说"**：传统上架构师用异步提升响应性（操作并行而非串行），看似是改善 Epic Saga 感知性能的好办法。但——

> [!warning] 异步不是简单替换，它叠加了多层复杂度
> 假设事务型工作流 **Alpha** 开始；因为全是异步，**Alpha 还悬着的时候 Beta 开始了**——mediator 现在必须跟踪**所有处于 pending 状态的事务**。
> 更糟：假设 **Gamma** 开始，但它的第一次调用**依赖于 Alpha 尚未产出的结果**——怎么建模？可能，但复杂度不断膨胀。
> 给编排式工作流加上异步 = 引入**异步事务状态**，打破了顺序化的假设，带来**死锁、竞态**以及一系列并行系统的挑战。

| 维度 | 评价 |
| --- | --- |
| 耦合水平 | **高**（编排器 + 原子性 + 异步通信，协调更难，必须处理竞态与乱序问题） |
| 复杂度 | **高**（设计复杂度 + 调试与运维复杂度） |
| 响应性/可用性 | 低（尝试跨调用的事务协调；若一个或多个服务不可用则**极差**） |
| 伸缩/弹性 | 低（事务系统几乎不可能高伸缩；**改成最终一致的 Parallel Saga(aeo) 会好得多**） |

**表 12-6 Fantasy Fiction(aao) 评级**：Communication=Asynchronous，Consistency=Atomic，Coordination=Orchestrated，Coupling=High，Complexity=High，Responsiveness/availability=Low，Scale/elasticity=Low。

> [!warning] 原书的直白批评
> "This pattern is unfortunately **more popular than it should be**" —— 大多源于"想改善 Epic Saga 性能又想保住事务性"的错误尝试。**更好的选择通常是 Parallel Saga(aeo)。**

---

### 12.8 Horror Story(aac)（p343–345，图 12-14 / 12-15）

**定位**：**异步** + **原子** + **协同**——八个模式中最糟的组合。

> [!warning] 为什么最糟
> 它把**最严格的一致性耦合（原子）**与**两种最松的耦合风格（异步 + 协同）**强行组合在一起。没有 mediator 来管理跨服务的事务一致性，却还在用异步通信 → **每个领域服务都必须自己跟踪多个挂起事务的 undo 信息（而且可能因为异步而乱序）**，并在出错时相互协调。
>
> 原书举的例子：事务 Alpha 开始，悬着的时候 Beta 开始；Alpha 的某次调用失败 → 协同中的各服务必须**逆着触发顺序**逐个撤销（且可能乱序）事务元素。

| 维度 | 评价 |
| --- | --- |
| 耦合水平 | **中**（出人意料地不是最差——"最差"的荣誉属于 Epic Saga(sao)）。因为它虽然尝试了最糟的单一耦合（事务性），却**缓解了另外两个**：既无 mediator，也没有增加耦合的同步通信 |
| 复杂度 | **极高**（八个模式中最高） |
| 伸缩/弹性 | **中**（比有 mediator 的模式伸缩更好，异步也带来更多并行能力） |
| 响应性/可用性 | 低（与其他要求整体事务的模式类似；工作流协调需要大量服务间 "chatter"） |

**表 12-7 Horror Story(aac) 评级**：Communication=Asynchronous，Consistency=Atomic，Coordination=Choreographed，Coupling=**Medium**，Complexity=**Very high**，Responsiveness/availability=Low，Scale/elasticity=**Medium**。

> [!tip] 它是怎么被"造"出来的（最值得记住的一段）
> 一位善意的架构师从 **Epic Saga(sao)** 出发 → 发现复杂工作流导致性能慢 → 知道提升性能的手段包括**异步通信**与**协同** → 于是两个都加上 → 得到 Horror Story。
> "this thinking provides an excellent example of **not considering all the entangled dimensions of a problem space**. In isolation, asynchronous communication improves performance. However, as architects, we cannot consider it in isolation when it is entangled with other architecture dimensions."
> **孤立地看，异步提升性能；但它与一致性、协调纠缠在一起时，不能孤立考虑。** 这一论断直接通向第 15 章的"自己动手做权衡分析"。

---

### 12.9 Parallel Saga(aeo)（p346–348，图 12-16 / 12-17）

**定位**：Epic Saga 的两个关键放宽版——**异步通信 + 最终一致**，因此更容易实现。

**机制**：使用 mediator（适合复杂工作流），但用**异步通信**以获得更好的响应性与并行执行。**一致性落在领域服务身上**——可能需要一些共享数据的同步，或在后台进行、或由 mediator 驱动。出错时 mediator 可向各相关领域服务发**异步消息**去补偿失败的变更（可能是重试、数据同步或其他补救）。

| 维度 | 评价 |
| --- | --- |
| 耦合水平 | **低**（把"加剧耦合的事务"这一力隔离在单个领域服务的作用域内；异步通信进一步让服务摆脱等待状态，允许更多并行处理——但给耦合分析引入了**时间维度**） |
| 复杂度 | **低**（编排让工作流与错误处理设计更简单） |
| 伸缩/弹性 | **高**（异步通信 + 更小的事务边界；在领域层隔离事务，使架构可以**围绕领域概念伸缩**——例如面向公众的服务需要高伸缩，后台服务不需要伸缩但需要更高安全性） |
| 响应性/可用性 | **高**（没有协调式事务 + 异步通信；每个服务维护自己的事务上下文，非常适合服务间性能特征差异大的场景，可按需求对不同服务不同伸缩） |

**表 12-8 Parallel Saga(aeo) 评级**：Communication=Asynchronous，Consistency=Eventual，Coordination=Orchestrated，Coupling=**Low**，Complexity=Low，Responsiveness/availability=**High**，Scale/elasticity=**High**。

> [!tip] 代价是什么
> 放宽约束必然 trade 掉一些好处：**缺少事务性给 mediator 增加更多负担**去解决错误与工作流问题；**异步通信虽提升响应性，却使时序与同步问题更难解决**——竞态、死锁、**队列可靠性**，以及一堆分布式架构的头痛事都在这个空间里。

**总体评价**："offers an attractive set of trade-offs for many scenarios, **especially with complex workflows that need high scale**."

---

### 12.10 Anthology Saga(aec)（p349–351，图 12-18 / 12-19）

**定位**：与 Epic Saga(sao) **完全相反**的三个取值——异步 + 最终一致 + 协同，是八个模式中**耦合最低**的一个。

**机制**：用**消息队列**向其他领域服务发异步消息，无编排。每个服务维护自己的事务完整性；没有编排器 → **迫使每个领域服务包含更多关于其所参与工作流的上下文**，包括错误处理与其他协调策略。

| 维度 | 评价 |
| --- | --- |
| 耦合水平 | **极低**（所有力组合中最低，非常适合高伸缩与高弹性） |
| 复杂度 | **高**（尤其对复杂工作流——恰恰是缺少编排器最不方便的地方。可用 stamp coupling 携带工作流状态，如 Phone Tag Saga 所述） |
| 伸缩/弹性 | **极高**（八个模式中最高，与整体低耦合相关） |
| 响应性 | **高**（缺少"速度限制器"——事务一致性、同步通信；使用了"响应加速器"——协同协调） |

**表 12-9 Anthology Saga(aec) 评级**：Communication=Asynchronous，Consistency=Eventual，Coordination=Choreographed，Coupling=**Very low**，Complexity=High，Responsiveness/availability=High，Scale/elasticity=**Very high**。

**适用**：**极高吞吐**且错误条件简单或不频繁的通信——原书点名：**Pipes and Filters 架构正好契合此模式**。**不适合**复杂或关键工作流（协调困难到"令人望而却步"）。

### 12.11 八种 Saga 模式总评级对照（本章核心速查表）

| 模式 | 通信 | 一致性 | 协调 | 耦合 | 复杂度 | 响应性/可用性 | 伸缩/弹性 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Epic(**sao**) | Sync | Atomic | Orch | Very high | Low | Low | Very low |
| Phone Tag(**sac**) | Sync | Atomic | Choreo | High | High | Low | Low |
| Fairy Tale(**seo**) | Sync | Eventual | Orch | High | Very low | Medium | High |
| Time Travel(**sec**) | Sync | Eventual | Choreo | Medium | Low | Medium | High |
| Fantasy Fiction(**aao**) | Async | Atomic | Orch | High | High | Low | Low |
| Horror Story(**aac**) | Async | Atomic | Choreo | Medium | Very high | Low | Medium |
| Parallel(**aeo**) | Async | Eventual | Orch | **Low** | Low | **High** | High |
| Anthology(**aec**) | Async | Eventual | Choreo | **Very low** | High | High | **Very high** |

> [!tip] 三条决策捷径
> 1. **要熟悉感、能接受低伸缩** → Epic(sao)；
> 2. **要均衡、最常见的微服务默认** → Fairy Tale(seo)；
> 3. **复杂工作流 + 高伸缩** → **Parallel(aeo)**（原书最推荐的组合之一）；**简单工作流 + 极高吞吐** → Anthology(aec)。
> 4. **永远先问能不能用最终一致**：一旦把 Atomic 换成 Eventual，伸缩/弹性评级立刻从 Low → High。

---

### 12.12 状态管理与最终一致性（p351，图 12-20）

**另一条错误管理路线**：不做补偿更新，而是**管理 saga 的状态**（借助有限状态机），始终知道事务 saga 的当前状态，并通过**重试**或某种自动/人工纠正措施**最终**修复错误。

> [!info] 建议复习原书图表：第 352 页 - 图 12-20
> 工单完成场景的 Fairy Tale Saga(seo) 实现：Survey Service 在分布式事务作用域内不可用 → **不发补偿更新**，而是把 saga 状态改为 **NO_SURVEY** 并向 Sysops 专家返回成功响应（第 7 步）；Ticket Orchestrator Service 随后在后台异步地通过重试与错误分析解决；实在解决不了，就发给管理员/主管**人工修复**。

**收益**：终端用户（Sysops 专家）**不必担心问卷没发出去**——那是 Ticket Orchestrator Service 的责任。响应性好，用户可以继续做别的事。

**表 12-11 状态管理（相对于"原子分布式事务 + 补偿更新"）的权衡**：

| 优点 | 缺点 |
| --- | --- |
| 响应性好 | 出错时数据可能失同步 |
| 错误对终端用户影响小 | 最终一致可能需要一些时间 |

> [!tip] 原书的中立立场
> "The choice between using compensating updates or state management ... depends on the situation as well as trade-off analysis between **responsiveness and consistency**. **Regardless of the technique used**, the state of the distributed transaction should be known and also managed."
> 无论用哪种技术，**分布式事务的状态都必须被知晓并加以管理**——这是底线。

### 12.13 Saga 状态机（p352–355，图 12-21，表 12-10）

**定义**：状态机描述分布式架构中**所有可能存在的路径**。它总以一个启动事务 saga 的**起始状态**开始，然后包含**转换状态**以及转换发生时应执行的对应动作。

**示例工作流（Sysops Squad 新建故障工单）**：客户录入新工单 → 分配给下一位可用专家 → 路由到专家移动设备 → 专家接单并修理 → 专家完成并标记完成 → 向客户发送问卷。

> [!info] 建议复习原书图表：第 353 页 - 图 12-21
> 新建问题工单的状态图：以 **START** 节点作为 saga 入口，以 **CLOSED** 节点作为 saga 出口。

**各状态与转换动作详解**：

| 状态 | 说明 | 可能的出边 |
| --- | --- | --- |
| **START** | saga 起点。验证客户支持计划、校验工单数据；工单插入数据库后状态转为 CREATED 并通知客户。**这是该状态唯一的可能结果**——此状态内的任何错误都会阻止 saga 启动 | → CREATED |
| **CREATED** | 工单创建成功后分配给专家。**若无可用专家，则保持在等待状态**直到有专家可用；一旦分配，转为 ASSIGNED。**唯一结果** | → ASSIGNED |
| **ASSIGNED** | 唯一结果是把工单路由给专家（假定分配算法已定位到专家且专家可用）。**若专家无法定位或不可用，则停留在本状态**直到能路由。路由后专家必须**确认**收到；确认后转为 ACCEPTED。**唯一结果** | → ACCEPTED |
| **ACCEPTED** | **两个**可能结果：COMPLETED 或 REASSIGN。专家修好并标记 complete → COMPLETED；若工单派错或专家无法完成 → REASSIGN | → COMPLETED / → REASSIGN |
| **REASSIGN** | 系统把工单重新派给另一位专家。无可用专家则停留本状态；找到并分配后进入 ASSIGNED，等待新专家确认。**唯一结果** | → ASSIGNED |
| **COMPLETED** | **两个**可能结果：CLOSED 或 NO_SURVEY。发问卷给客户并转 CLOSED（saga 结束）；若 Survey Service 不可用或发送出错 → NO_SURVEY | → CLOSED / → NO_SURVEY |
| **NO_SURVEY** | 错误条件状态。系统**持续尝试**发送问卷；一旦成功发送即转 CLOSED，标志 saga 结束。**唯一结果** | → CLOSED |

**表 12-10 Saga 状态机（原表逐行保留）**：

| Initiating state | Transition state | Transaction action |
| --- | --- | --- |
| START | CREATED | Assign ticket to expert |
| CREATED | ASSIGNED | Route ticket to assigned expert |
| ASSIGNED | ACCEPTED | Expert fixes problem |
| ACCEPTED | COMPLETED | Send customer survey |
| ACCEPTED | REASSIGN | Reassign to a different expert |
| REASSIGN | ASSIGNED | Route ticket to assigned expert |
| COMPLETED | CLOSED | Ticket saga done |
| COMPLETED | NO_SURVEY | Send customer survey |
| NO_SURVEY | CLOSED | Ticket saga done |

> [!tip] 实践建议
> 把所有可能的状态转换与对应动作整理成表，开发者可据此在编排服务（或协同下的各服务）中实现**状态转换触发器**与可能的错误条件。

### 12.14 管理 Saga 的技术：注解 / 自定义特性 + 代码走查工具（p355–357）

> [!warning] 前提认知
> "Distributed transactions are not something that can be simply 'dropped into' a system. They cannot be downloaded or purchased using some sort of framework or product like ACID transaction managers—**they must be designed, coded, and maintained** by developers and architects."
> **没有现成的事务管理器可买**——分布式事务必须自己设计、编码和维护。

**技术**：利用 **Java 注解（annotation）** 或 **C# 自定义特性（custom attribute）**（其他语言的类似工件亦可）。这些语言工件本身**不含任何实际功能**，但提供了一种**程序化地捕获与记录系统中事务 saga** 的方式，并能把服务与事务 saga 关联起来。

**原书代码（Example 12-1，Java 注解定义，逐字保留）**：

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
public @interface Saga {
   public Transaction[] value();
   public enum Transaction {
      NEW_TICKET,
      CANCEL_TICKET,
      NEW_CUSTOMER,
      UNSUBSCRIBE,
      NEW_SUPPORT_CONTRACT
   }
}
```

**原书代码（Example 12-2，C# 自定义特性，逐字保留）**：

```csharp
[AttributeUsage(AttributeTargets.Class)]
class Saga : System.Attribute {
   public Transaction[] transaction;
   public enum Transaction {
      NEW_TICKET,
      CANCEL_TICKET,
      NEW_CUSTOMER,
      UNSUBSCRIBE,
      NEW_SUPPORT_CONTRACT
   };
}
```

> [!tip] 设计要点
> 事务 saga（NEW_TICKET、CANCEL_TICKET 等）都收在 `Transaction` 枚举里——**在源码中提供单一位置来列举和记录应用上下文中存在的各种 saga**。

**原书代码（Example 12-3，使用注解标注服务参与哪些 saga，逐字保留）**：

```java
@ServiceEntrypoint
@Saga(Transaction.NEW_TICKET)
public class SurveyServiceAPI {
   ...
}
@ServiceEntrypoint
@Saga({Transaction.NEW_TICKET,)
       Transaction.CANCEL_TICKET})
public class TicketServiceAPI {
   ...
}
```

> [!note] 原书代码瑕疵（如实标注）
> Example 12-3 中 `@Saga({Transaction.NEW_TICKET,)` 这一行的括号明显不匹配——应为 `@Saga({Transaction.NEW_TICKET,` 。属排版错误，含义仍清晰：Ticket Service 同时参与 NEW_TICKET 与 CANCEL_TICKET 两个 saga。

**为什么这有价值**：NEW_TICKET saga 同时包含 Survey Service 与 Ticket Service——开发者据此可以确定**变更某个工作流/saga 时的测试范围**，也能知道改动 saga 内某个服务可能影响哪些其他服务。

**配套 CLI 工具（原书输出，逐字保留）**：

```
$ ./sagatool.sh NEW_TICKET -services
-> Ticket Service
-> Assignment Service
-> Routing Service
-> Survey Service
$
```

> [!tip] 实现思路
> 自定义代码走查工具扫描应用上下文中每个带 `@ServiceEntrypoint` 注解的类文件，检查其 `@Saga` 注解中是否包含目标 saga（此处为 `Transaction.NEW_TICKET`）。"This sort of custom tool is not complicated to write" —— 写起来不复杂，但对管理事务 saga 极有价值。**开发者、架构师甚至业务分析师都能实时查询。**

> [!note] 与第 1 章的呼应
> 这正是**架构适应度函数（fitness function）**思想的具体落地：用可执行的方式（注解 + 走查工具）把架构知识固化下来，而不是写在文档里等人去看。

---

### 12.15 Sysops Squad Saga：原子事务与补偿更新（p358–364，图 12-22 / 12-23 / 12-24）

**场景**：Sysops 专家在移动 App 上把工单标记为"完成"。这是 **Epic Saga(sao)** 的实例。

**九步工作流（图 12-22）**：

| 步 | 内容 | 同步/异步 |
| --- | --- | --- |
| 1 | 专家用移动 App 标记工单完成，**同步**发给 Ticket Orchestrator Service | 同步 |
| 2 | Ticket Orchestrator 向 **Ticket Service** 发同步请求，把工单状态从 in-progress 改为 complete | 同步 |
| 3 | Ticket Service 在数据库表中更新工单状态为 complete 并提交 | — |
| 4 | 作为工单完成流程的一部分，Ticket Service **异步**把工单信息（维修时长、等待时长、持续时间等）发到队列，由 **Analytics Service** 取走。发完后 Ticket Service 向 Ticket Orchestrator 回执"更新完成" | 异步 |
| 5 | 大约同时，Analytics Service 异步收到更新的工单分析数据并开始处理 | 异步 |
| 6 | Ticket Orchestrator 向 **Survey Service** 发同步请求，准备并向客户发送问卷 | 同步 |
| 7 | Survey Service 向表中插入问卷信息（客户、工单信息、时间戳）并提交 | — |
| 8 | Survey Service 通过 email 把问卷发给客户，并向 Ticket Orchestrator 回执"问卷处理完成" | — |
| 9 | Ticket Orchestrator 向专家移动设备返回响应，说明工单完成处理完毕。此后专家可选择下一个工单 | — |

> [!info] 建议复习原书图表：第 359 页 - 图 12-22
> Epic Saga 要求"工单状态更新"与"发送问卷"在**一次同步的原子操作**内完成。

**问题一：缺少事务隔离导致的副作用（图 12-23）**

Survey Service 不可用 → 发出补偿更新（第 7 步）给 Ticket Service，把状态从 completed 退回 in-progress（第 8 步）→ 因为是原子分布式事务，还要向专家**返回错误**并让其重试。

> [!question] Logan 的反问（本章最锋利的一问）
> "**why should the Sysops Squad expert have to worry that the survey is not sent?**"
> Austen 答："但这在单体里不就是这个工作流的一部分吗？我记得所有事情都发生在一个事务里。"
> Addison："我一直觉得那很奇怪，只是没说。**专家只想接着处理下一个工单。**"

**这就是"终端用户被不必要地语义耦合到业务流程"**——原子分布式事务的典型症状。

**副作用（side effect）问题**：原来把工单标记为 completed 时，Ticket Service 已**异步**把工单信息发到队列（第 4 步），并由 Analytics Service 处理（第 5 步）；等补偿更新发到 Ticket Service（第 7 步）时，**工单信息已经被 Analytics Service 处理掉了**。

> [!warning] " turtles all the way down "
> 逆转 Ticket Service 中的事务时，**其他服务基于先前更新数据所执行的动作可能已经发生，且可能无法逆转**。要让 Analytics Service 忽略先前那份工单信息，就得让它再收一条"忽略"请求——**想象一下这需要多少复杂代码与时序逻辑**；而且 Analytics Service 已处理过的分析数据可能已经触发了**更多的下游动作**，需要逆转纠正的事件链进一步加长。
> 原书原话："it really is sometimes **turtles all the way down**."

**问题二：补偿失败（compensation failure，图 12-24）**

第 7 步发出补偿更新把状态改回 in-progress，但**第 8 步 Ticket Service 在改状态时报错**。

> [!warning] 常见错误假设
> "Architects and developers **tend to assume that compensating updates will always work**. But sometimes they don't."
> 此时的困境：工单状态**已经被标记为 complete**（因为补偿失败了），所以再重试一次"标记完成"请求只会得到另一个错误（如 "Ticket already marked as complete"）。**终端用户的困惑可想而知。**

> [!tip] 一条很好用的经验法则（Logan）
> "Often developers are good checks on incomplete or confusing architecture solutions. **If they are confused, there may be a good reason.**"
> 如果开发者对某个架构方案感到困惑，那很可能有充分理由——把开发者的困惑当作架构不完善的信号。

**问题三：响应性**。出错时终端用户必须**等到所有纠正动作（补偿更新）执行完**才能收到错误响应。

**表 12-12 原子分布式事务与补偿更新的权衡（原表逐行保留）**：

| 优点 | 缺点 |
| --- | --- |
| 所有数据恢复到先前状态 | **没有事务隔离** |
| 允许重试与重启 | 补偿时**可能出现副作用** |
| — | **补偿可能失败** |
| — | 终端用户响应性差 |

**Logan 在总结时点出的另外两个挑战**（由 Addison / Austen 说出）：

| 挑战 | 说明 |
| --- | --- |
| **服务无法执行回滚** | 若某个服务不能成功撤销先前操作怎么办？编排器必须有协调代码来指示"事务未成功" |
| **要不要锁住参与的服务？** | mediator 调用服务 A 更新了值，接着调用工作流中的后续服务；此时若**出现另一个针对服务 A 的请求**（来自同一 mediator 或不同上下文），且该请求取决于第一个请求的解决结果，怎么办？**调用是异步而非同步时这个问题更严重**（见 Phone Tag Saga(sac) p330）。另一个选项是 mediator 要求其他服务在工作流期间**不接受调用**——这能保证事务有效，但**摧毁性能与可伸缩性** |

> [!quote] Logan 的哲学总结
> "Conceptually, transactions force participants to **stop their individual worlds and synchronize on a particular value**. This is so easy to model with monolithic architectures and relational databases that architects **overuse** transactions in those systems. Much of the real world isn't transactional, as observed in the famous essay by **Gregor Hohpe, 'Starbucks Does Not Use Two-Phase Commit'**. Transactional coordination is one of the hardest parts of architecture, and **the broader the scope, the worse it becomes**."

**替代方案**：Logan 建议改用 **Fairy Tale Saga(seo)** 或 **Parallel Saga(aeo)**——它们依赖**异步的最终一致性 + 状态管理**，而不是"原子分布式事务 + 补偿更新"。用户更少受到错误影响（错误在幕后处理），响应性也更好。

> [!question] 第 12 章自测
> 1. Saga 概念的起源是什么？Chris Richardson 描述的 saga 是八种中的哪一种？
> 2. 三维度的取值各有哪些？上标缩写（sao / sec / aec 等）三个字母分别代表什么？
> 3. 八种模式的名称、三维度取值与四个评级（耦合/复杂度/响应性/伸缩）分别是什么？（背表 12-1 + 12.2~12.10 的总表）
> 4. 为什么说"单体系统会是这个三维空间的原点"？
> 5. Epic Saga 为什么耦合最高、伸缩最低？为什么它还是最流行的？
> 6. Phone Tag Saga 的 front controller 是谁？为什么"同步+协同"这个罕见组合仍有价值？
> 7. Fairy Tale Saga 为什么"最吸引人"？服务临时下线时它有什么优势？
> 8. Time Travel Saga 为什么叫"时间旅行"？适合什么类型的系统？它与 Anthology 的关系？
> 9. Fantasy Fiction Saga 的 Alpha/Beta/Gamma 例子说明了什么？作者说更好的选择是什么？
> 10. Horror Story 为什么是最糟组合？它的耦合水平为什么反而不是最高？它是怎么被"造"出来的？
> 11. Parallel Saga 与 Anthology Saga 各自的定位与最佳场景？两者的评级差异？
> 12. 如果只能记住一条：把 Atomic 换成 Eventual 会带来什么变化？
> 13. 状态管理路线与补偿更新路线的区别？NO_SURVEY 状态怎么工作？表 12-11 的权衡？
> 14. Saga 状态机的 7 个状态与 9 条转换（表 12-10）？哪些状态是"唯一结果"、哪些有两条出边？
> 15. 管理 saga 的注解技术是什么？Java 与 C# 的实现分别长什么样？CLI 工具怎么用？
> 16. Epic Saga 的九步工单完成流程？副作用问题、补偿失败问题、响应性问题分别是什么？
> 17. "为什么要让专家操心问卷没发出去"——这个反问想说明什么？
> 18. "To lock or not lock participating services" 这个挑战的两难是什么？
> 19. Gregor Hohpe 的《Starbucks Does Not Use Two-Phase Commit》被引用来说明什么？

---

## 第 13 章 契约 Contracts（p365–380）

> [!abstract] 本章主线
> 通信、一致性、协调三个力构成了第 2 章的三维交叉空间；而**契约（contract）**是一个**横切**所有这些维度的常量因素——用三维隐喻说，契约是一个**额外维度**，正如时间之于三个物理维度是正交的。本章讨论严格契约 vs 松散契约的谱系、微服务中的契约、消费者驱动契约、印记耦合（stamp coupling）及其在带宽与工作流管理中的正反两面。

### 13.1 引子：先定契约类型，再选实现（p365）

Sydney 问："为什么不全部用 gRPC？听说它很快。"

> [!quote] Addison 的回答（一句话分清架构决策与实现决策）
> "**that's an implementation, not an architecture**" —— 我们必须先决定要什么**类型的契约**，再决定怎么实现它。只要能通过我们的**适应度函数（fitness functions）**，实现方式交给你们定。

### 13.2 契约的定义（p366，图 13-1）

**字典定义**：contract = "A written or spoken agreement, especially one concerning employment, sales, or tenancy, that is intended to be enforceable by law."

**本书（hard parts）定义**：

> **hard parts contract**：架构各部分用来传递信息或依赖所采用的**格式**（The format used by parts of an architecture to convey information or dependencies）。

这个定义**涵盖所有**把系统各部分"接线"在一起的技术，包括：框架与库的**传递依赖**、内部与外部**集成点**、**缓存**，以及各部分之间的任何其他通信。

> [!info] 建议复习原书图表：第 366 页 - 图 13-1
> 分布式架构中消息传递三力的三维交叉空间。契约是横切这一空间的第四维。

### 13.3 严格契约 vs 松散契约（p367，图 13-2）

**谱系**（从严格到松散），严格契约要求遵守**名称、类型、顺序及所有其他细节**，不留歧义：

| 严格程度 | 例子 | 说明 |
| --- | --- | --- |
| **最严格** | 远程方法调用（如 Java **RMI**） | 远程调用模仿内部方法调用，匹配名称、参数、类型与所有细节 |
| 严格 | **gRPC**（默认严格契约）、各类 **RPC** 变体 | 许多严格契约格式都在模仿方法调用的语义 |
| 中等 | 带 schema 的 **JSON**（见 Example 13-1） | 表面松散的格式也能选择性附加 schema 信息 |
| 较松 | **REST**（建模资源而非方法端点）、**GraphQL**（只读聚合数据） | 加信息不会破坏已有查询 |
| **最松** | **name-value pairs**（JSON / YAML，见 Example 13-4） | 只有原始事实，无元数据、无类型信息 |

> [!warning] 严格契约的代价：脆弱性（brittleness）
> 架构师喜欢严格契约，因为它建模了内部方法调用的相同语义行为。但严格契约在集成架构中制造**脆弱性**——而这是要避免的。第 8 章的教训在此重演：**契约是分布式架构中的"胶水"，它越频繁变更，给其他服务带来的涟漪问题越多**。契约同时"频繁变化"且"被多个架构部分使用"，正是麻烦的配方。

**原书代码（Example 13-1，严格 JSON 契约，逐字保留）**：

```json
{
    "$schema": "http://json-schema.org/draft-04/schema#",
    "properties": {
      "acct": {"type": "number"},
      "cusip": {"type": "string"},
      "shares": {"type": “number", "minimum": 100}
   },
    "required": ["acct", "cusip", "shares"]
}
```

> [!note] 原书排版瑕疵（如实标注）
> 上面 `"shares": {"type": “number", "minimum": 100}` 中的 `“number` 使用了**弯引号**（curly quote）而非直引号 `"number"，属 PDF 抽取/排版残留，语义不变。另：按正文描述，三个属性的类型分别是 acct=number、cusip=**string**、shares=number（且 shares 有 `minimum: 100` 约束）——请以上下文描述为准。

**GraphQL 的两个例子（Example 13-2 / 13-3）**——同一概念 `Profile` 的两种不同视图：

```graphql
# Example 13-2. Customer Wishlist Profile representation
type Profile {
    name: String
}
```

```graphql
# Example 13-3. Customer Profile representation
type Profile {
    name: String
    addr1: String
    addr2: String
    country: String
    . . .
}
```

> [!warning] 由此引出的经典反模式
> 有些架构师假定 Wishlist **将来可能**需要 Profile 的其他字段，于是**从一开始就把它们全放进契约**——这就是 **stamp coupling**，多数情况下是**反模式**。
> 后果：Wishlist 只关心 `name`，契约却规定了 Profile 的每一个字段（"以防万一"）。于是 **Profile 中一个 Wishlist 根本不关心的字段变更，也会导致契约破裂并需要协调修复**。
> **"need to know" 原则**：把契约保持在"需要知道"的级别，在语义耦合与必要信息之间取得平衡，而不给集成架构制造无谓的脆弱性。

#### 13.3.1 严格契约的权衡（p370，表 13-1）

| 优点 | 说明 | 缺点 | 说明 |
| --- | --- | --- | --- |
| **保证契约保真度**（Guaranteed contract fidelity） | 契约内建 schema 校验，确保对值、类型及其他受管元数据的精确遵守 | **紧耦合**（Tight coupling） | 两个服务共享严格契约，契约一变，**两个服务都必须变** |
| **有版本**（Versioned） | 一般需要版本策略，以支持接受不同值的两个端点，或管理领域随时间演进；允许集成点渐进变更，并有选择地支持若干历史版本 | **有版本**（Versioned） | **同一特性同时出现在优点与缺点栏**：保持不同版本虽带来精确性，但如果团队没有清晰的弃用策略、或试图支持过多版本，会变成**集成噩梦** |
| **构建期更易校验** | 许多 schema 工具提供构建期校验机制，为集成点增加一层类型检查 | — | — |
| **文档更好** | 明确的参数与类型提供了无歧义的优秀文档 | — | — |

#### 13.3.2 松散契约的权衡（p371，表 13-2）

| 优点 | 说明 | 缺点 | 说明 |
| --- | --- | --- | --- |
| **高度解耦** | 微服务的目标之一就是高度解耦，松散契约提供最大的灵活性 | **契约管理**（Contract management） | 松散契约按定义不具备严格契约的特性，可能出现**名称拼写错误、缺失 name-value 对**等 schema 本可修好的缺陷 |
| **更易演进** | 几乎没有 schema 信息，契约可更自由地演进。当然，**语义耦合的变更仍需所有相关方协调**——实现无法减少语义耦合——但松散契约让**实现演进**更容易 | **需要适应度函数** | 为解决上述问题，许多团队使用**消费者驱动契约（consumer-driven contract）**作为架构适应度函数，确保松散契约仍包含足够信息 |

---

### 13.4 微服务中的契约（p372，图 13-3 / 13-4）

**问题场景**：两个各自拥有独立事务性的微服务，必须共享领域信息（如 Customer Address）。

| 方案 | 图 | 做法 | 代价 |
| --- | --- | --- | --- |
| A. 同一技术栈 + 严格类型契约 | 图 13-3 | 用平台特定的 RPC（如 RMI）或与实现无关的 **gRPC** 传递客户信息，对契约保真度高度自信 | **紧耦合**，违背了微服务"创建解耦服务"的核心诉求 |
| B. 各自内部表示 + name-value pairs | 图 13-4 | 每个服务有自己的 Customer 限界上下文定义，用 JSON 的 name-value pairs 传递相关信息 | 契约保真度不确定（需后述手段补） |

> [!tip] 方案 B 的两个收益
> 1. **高度解耦**的服务按限界上下文建模，每个团队可以**按需激进地演进内部表示**；
> 2. **实现解耦**——两个服务起初用同一技术栈，若第二个团队要换平台，**大概率完全不影响第一个服务**。所有主流平台都能生产和消费 name-value pairs，使其成为**集成架构的通用语（lingua franca）**。

#### 13.4.1 消费者驱动契约 Consumer-Driven Contracts（p373，图 13-5）

**要解决的矛盾**：微服务既要**松散耦合**，又要**契约保真度**——看似自相矛盾。

**机制**：把契约关系从**推（push）模型**反转为**拉（pull）模型**：

| 模型 | 谁决定契约 |
| --- | --- |
| 传统 push 模型 | **服务提供方**决定向集成伙伴发出哪些信息（provider 把契约推给 consumer） |
| **消费者驱动（pull 模型）** | **消费方**整理出自己需要从提供方获得的条目契约，交给提供方；提供方把它**纳入自己的构建**，并**始终保持契约测试为绿** |

> [!info] 建议复习原书图表：第 373 页 - 图 13-5
> 左侧团队向右侧各消费方团队提供（大概率重叠的）信息片段；每个消费方创建规定所需信息的契约交给提供方，提供方把他们的测试纳入 CI/CD 流水线——**通过自动化的架构治理让提供方与消费方保持同步**。

**表 13-3 消费者驱动契约的权衡**：

| 优点 | 说明 | 缺点 | 说明 |
| --- | --- | --- | --- |
| **允许服务间松散的契约耦合** | name-value pairs 是两个服务间最松的耦合，允许实现变更且破坏风险最小 | **要求工程成熟度**（Requires engineering maturity） | 适应度函数是"**只有在团队纪律良好、实践到位、不跳步骤时才真正奏效**"的能力。若所有团队都跑含契约测试的 CI，则验证机制很好；反之若许多团队**忽略失败的测试**或不及时跑契约测试，集成点可能长时间处于破损状态 |
| **允许严格程度的可变性** | 用适应度函数可以构建比 schema 更严格的校验——大多数 schema 只能指定"数值类型"，**无法指定可接受的值域范围**；适应度函数想多具体就多具体 | **两套咬合机制而非一套** | 架构师常常希望用**单一机制**解决问题，而 schema 工具确实有端到端连接的复杂能力。但有时**两个简单的咬合机制反而更简单地解决问题**。代价是团队需要维护两套机制 |
| **可演进** | 松耦合蕴含可演进性 | — | — |

> [!tip] 决策落点
> "The architect's best solution for this trade-off comes down to **team maturity** and decoupling with loose contracts versus **complexity plus certainty** with stricter contracts."
> 即：**团队成熟度高 → 松散契约 + 消费者驱动契约；团队成熟度低 → 严格契约（用复杂度换确定性）**。

---

### 13.5 印记耦合 Stamp Coupling（p376，图 13-6）

**定义**：在服务之间传递一个**大型数据结构**，但每个服务只与该数据结构的一小部分交互。

> [!info] 建议复习原书图表：第 376 页 - 图 13-6
> 四个服务之间的 stamp coupling：每个服务只读/写（或两者）所传递数据结构的一小部分。

**正当用途**：存在**行业标准文档格式**时（通常是 XML）。原书例子：旅游业有一个全球标准的 XML 文档格式规定行程细节，多个与旅行相关的系统**整体传递该文档，只更新自己相关的部分**。

**但也常常是意外的反模式**：架构师在契约中**过度规定了并不需要的细节**，或**为普通调用意外消耗了过多带宽**。

### 13.6 由印记耦合导致的过度耦合（p376，图 13-7）

> [!warning] 典型的"未来证明"反模式
> Wishlist Service 只需要 `name`（通过唯一 ID 访问），架构师却把 **Profile 的整个数据结构**作为契约耦合进来——也许是出于误导性的"未来证明（future proofing）"。
> **负面副作用是脆弱性**：如果 Profile 改了一个 Wishlist 根本不关心的字段（例如 `state`），**仍然会破坏契约**。

> [!note] 原书的公允表述
> "Over-specifying details in contracts is generally an anti-pattern but **easy to fall into** when also using stamp coupling for legitimate concerns, including uses such as workflow management." —— 过度规定一般是反模式，但当印记耦合服务于**正当关切**（如工作流管理）时，很容易滑进去。

### 13.7 带宽（p377）

**又一个分布式计算谬误**：**带宽是无限的**。

在单体中，架构师和开发者很少需要考虑累积的方法调用体积，因为存在天然屏障；而**这些屏障在分布式架构中大多消失了**。

**原书的量化对比（务必记住这组数字）**：

| 场景 | 单请求 payload | 吞吐 | 带宽总需求 |
| --- | --- | --- | --- |
| 印记耦合（整个 Profile 结构） | **500 KB** | 2,000 请求/秒 | **1,000,000 KB/秒**（！） |
| 仅传必要信息（`name`） | 200 字节 | 2,000 请求/秒 | 约 **400 KB/秒** |

> [!note] 原书表述小瑕疵（如实标注）
> 第 377 页原文写 "the overhead changes to **200 bytes per second**, for a perfectly reasonable 400 KB" —— 按算术（200 字节 × 2,000 请求/秒 = 400,000 字节 ≈ 400 KB）应为 **200 bytes per request**。疑为原书笔误，本笔记按算术修正理解。

---

### 13.8 用印记耦合管理工作流（p378，图 13-8）

**问题场景**：第 12 章的几个动态量子通信模式采用**协同**协调；架构师倾向于用中介（mediation）处理复杂工作流。**但如果可伸缩性等其他因素把架构师推向"既协同又复杂"的方案怎么办？**

**机制**：用 stamp coupling 在**契约中同时传递领域知识与工作流状态**：

1. 架构师设计契约时纳入工作流信息——**工作流状态、事务状态**等；
2. 每个领域服务接受契约 → **更新契约中自己那部分**以及工作流状态 → 继续传递；
3. 工作流结束时，**接收方可以查询该契约**以判断成功或失败，并获取状态与错误信息（如错误消息）；
4. 若系统需要在全流程实现**事务一致性**，则领域服务应把契约**再广播**给此前访问过的服务，以恢复原子一致性。

**表 13-4 印记耦合的权衡**：

| 优点 | 缺点 |
| --- | --- |
| 允许在**协同方案中实现复杂工作流** | 在协作者之间造成（有时是人为的）**高耦合** |
| — | **高规模下可能产生带宽问题** |

> [!tip] 为什么这个权衡仍然划算
> "Using stamp coupling to manage workflow does create higher coupling between services than nominal, but **the semantic coupling must go somewhere**——remember, an architect cannot reduce semantic coupling via implementation."
> 语义耦合总要有地方安放（呼应第 11 章）。而在很多情况下，**改用协同能改善吞吐与可伸缩性**，因此"用印记耦合替代中介"成为有吸引力的选择。

---

### 13.9 Sysops Squad Saga：管理工单契约（p379–380，图 13-9）

**契约严格程度的分配（这是本章最有实操价值的一段）**：

| 契约对象 | 严格程度 | 理由 |
| --- | --- | --- |
| Orchestrator ↔ **Ticket Management** / **Ticket Assignment** | **紧（tight）** | 这些信息**高度语义耦合**且**很可能一起变化**。例如：如果增加新的管理对象类型，派单必须同步跟上 |
| Orchestrator ↔ **Notification** / **Survey Service** | **松（loose）** | 信息变化更慢，且**不会从脆弱耦合中获益** |
| Orchestrator ↔ **Sysops Squad 专家移动应用** | **松（loose）** | 名义上我们希望能与 ticket assignment 一样紧；但**移动应用要通过公共应用商店部署，其审批流程有时耗时很长**。契约更松 → 获得灵活性与**更慢的变更速率** |

> [!tip] 一个易被忽略但极重要的决策维度：**部署渠道决定契约严格度**
> 移动 App 走应用商店发布 → 契约变更的**生效延迟不可控** → 因此**刻意选择松散契约 + 扩展机制**，用"慢变更速率"换取不被审批流程卡住。这与第 8 章"Reuse is derived via abstraction but operationalized by slow rate of change"是同一条原理的另一种体现。
>
> Sydney 的提问方式也值得学习：她主动**质疑了看起来不一致的一处**（"移动应用的契约难道不该和派单一样紧吗？"），Addison 称之为 "Good catch"。

**ADR：Loose Contract for Sysops Squad Expert Mobile Application（p380）**

```
Context
The mobile application used by Sysops Squad experts must be deployed through the
public app store, imposing delays on the ability to update contracts.

Decision
We will use a loose, name-value pair contract to pass information to and from the orches-
trator and the mobile application.
We will build an extension mechanism to allow temporary extensions for short-term
flexibility.

Consequences
The decision should be revisited if the app store policy allows for faster (or continuous)
deployment.
More logic to validate contracts must reside in the orchestrator and mobile application.
```

> [!tip] 这份 ADR 的两个亮点
> 1. **决策带复审触发条件**："if the app store policy allows for faster (or continuous) deployment" —— 清楚写明什么情况下要重新评估；
> 2. **诚实列出代价**：更多校验逻辑必须落在 orchestrator 与移动应用两侧（松散契约的必然代价）。

> [!question] 第 13 章自测
> 1. 本书对 contract 的定义是什么？它涵盖了哪些东西？为什么说契约是"横切的第四维"？
> 2. 严格→松散的契约谱系上有哪些代表格式？最严格与最松分别是什么？
> 3. 严格契约的 4 个优点与 2 个缺点？为什么"有版本"同时出现在优点和缺点栏？
> 4. 松散契约的 2 个优点与 2 个缺点？
> 5. 微服务中共享领域信息的两种方案（图 13-3 / 13-4）各自的代价？
> 6. 什么是消费者驱动契约？它把什么模型反转成了什么模型？谁把谁的测试纳入构建？
> 7. 消费者驱动契约的 3 个优点与 2 个缺点？"两套咬合机制"指什么？
> 8. 什么情况下该选严格契约、什么情况下该选松散契约 + 消费者驱动契约？
> 9. 什么是 stamp coupling？它的正当用途是什么（旅游业的例子）？
> 10. "Wishlist 只需要 name 却耦合整个 Profile"这个反模式的后果是什么？"need to know" 原则怎么表述？
> 11. 带宽的例子：500 KB × 2000 req/s vs 200 B × 2000 req/s 各是多少？本笔记标注了什么瑕疵？
> 12. 用 stamp coupling 管理工作流的四步机制是什么？为什么它"划算"？表 13-4 的权衡？
> 13. Sysops Squad 的三类契约分别定为紧还是松？各自的理由？
> 14. 移动应用契约为什么刻意选松？与本 ADR 的两条 Consequences 是什么？

---

## 第 14 章 管理分析型数据（p381–398）

> [!abstract] 本章主线
> 前 13 章处理的几乎都是**运维型数据（operational data）**的艰难权衡。本章转向**分析型数据（analytical data）**：把数据库拆散之后，还要为了报表和分析把它们粘回去。三种方案的演进逻辑是——**数据仓库（集中 + 先转换后加载）→ 数据湖（集中 + 先加载后转换）→ 数据网格（去中心 + 领域所有权）**。核心洞察：前两者都是**技术分区**，把数据从其领域上下文中剥离；数据网格则恢复**领域分区**。

### 14.1 引子：Dana 的难题（p381）

Dana（数据架构师）的问题："我们把数据库拆成小块，但为了报表和分析，还得把这些数据粘回去。我们正在推进**更好的预测性规划（predictive planning）**，意味着要用更多数据科学与统计来做战略决策。我们是不是要建一个数据仓库？"

Logan 的回答："我们研究过建数据仓库，**虽然它解决了整合问题，但带给我们一堆麻烦**。"

> [!tip] 方法论层面的提醒
> "the techniques we highlight can also be used to understand **brand-new capabilities** as they appear in the software development ecosystem; **data mesh is an excellent example**."
> 本书教的权衡分析技术不只用于既有架构风格，也能用来理解**全新出现的能力**——数据网格就是范例。

---

### 14.2 数据仓库 Data Warehouse（p382–385）

**历史动因**：早期（大型机、早期个人电脑）应用是单体的，代码与数据在同一物理系统上；跨物理系统的事务协调变得困难。随着数据需求变得更大、加上办公室局域网出现 → **客户端/服务器应用**兴起（强大的数据库服务器在网络上，桌面应用在本地）→ 应用与数据处理分离带来了更好的事务管理与协调，也**使得历史数据可以开始用于分析等新用途**。

**它要解决的核心问题**：运维型数据与分析型数据的**格式与 schema 并不必然匹配**（甚至不允许互通）。例如许多分析问题需要**聚合与计算**，而这些在关系型数据库上是昂贵操作——**尤其是在已经承受繁重事务负载的库上**。

**数据仓库模式的七个特征**（原书逐条列出）：

| 特征 | 说明 |
| --- | --- |
| 1. 从多源抽取数据 | 运维数据分散在各个库中，本模式规定一种机制把数据抽到另一个（**海量**）数据存储——即"仓库"。跨组织内所有数据库做查询来生成报表并不现实 |
| 2. 转换为单一 schema | 运维 schema 往往不匹配报表所需。运维系统围绕**事务**组织 schema 与行为；分析系统则很少是 OLTP 数据（见第 1 章），通常处理**大量数据**用于报表、聚合等。因此多数数仓采用 **Star Schema（星型模型）**实现**维度建模**，把不同格式的运维数据转换成仓库 schema。为追求速度与简洁，仓设计者会**反规范化（denormalize）**数据 |
| 3. 加载进仓库 | 必须构建机制**定期抽取、转换并放入**仓库。可用关系库内建机制（如复制）或专用工具构建从原 schema 到仓 schema 的转换器。**运维系统 schema 的任何变更都必须在转换后的 schema 中复刻，使变更协调变得困难** |
| 4. 在仓库上做分析 | 数据"住在"仓库里，所有分析都在那里做。从运维角度看这很理想：数仓机器通常具备海量存储与算力，把繁重需求卸载到自己的生态中 |
| 5. 由数据分析师使用 | 数据分析师的职责包括构建报表与其他 BI 资产。但**构建有用的报表需要领域理解**——意味着**领域专长必须同时存在于运维数据系统与分析系统两侧** |
| 6. BI 报表与仪表盘 | 产出包括商业智能报表、提供分析数据的仪表盘、报表等，帮助公司做出更好的决策 |
| 7. 类 SQL 接口 | 多数数仓查询工具提供熟悉的便利，如类 SQL 语言。前述"数据转换"步骤的原因之一，就是为用户提供**更简单的复杂聚合查询方式** |

#### 14.2.1 Star Schema（星型模型）（p384）

**概念**：把数据语义分为**事实（facts）**——持有组织的可量化数据；与**维度（dimensions）**——包含事实数据的描述性属性。因此也叫**维度模型（dimensional models）**。

**Sysops Squad 的例子**：

| 类别 | 例子 |
| --- | --- |
| **事实数据** | 小时费率（hourly rate）、修复时长（time to repair）、到客户距离（distance to client）等具体可度量的东西 |
| **维度数据** | 队员专长（squad member specialties）、队员姓名、门店位置等元数据 |

**特点**：**刻意反规范化**，以获得更简单的查询、更简化的业务逻辑（即更少的复杂 join）、更快的查询与聚合、**复杂分析（如数据立方体 data cubes）**以及形成多维查询的能力。代价：多数星型模型会变得**极其复杂**。

> [!warning] 数据仓库是"技术分区"的典型
> "warehouse designers transform the data into a schema that facilitates queries and analysis but **loses any domain partitioning**, which must be re-created in queries where required."
> 转换后的 schema 便于查询与分析，但**丧失了任何领域分区**，需要时在查询中重新创建——因此需要**高度训练有素的专家**才能构造查询。

#### 14.2.2 数据仓库的主要失败之处（p384–385）

| 失败点 | 说明 |
| --- | --- |
| **集成脆弱性**（Integration brittleness） | 本模式内建的"注入阶段转换数据"要求造成了**毁灭性的脆弱性**。特定问题域的数据库 schema 与该问题的语义**高度耦合**：领域变更 → schema 变更 → 数据导入逻辑变更 |
| **领域知识的极端割裂** | 构建复杂业务工作流需要领域知识；构建复杂报表与 BI **也需要**领域知识，还要叠加专门的 analytics 技术。两者的维恩图**只有部分重叠**——架构师、开发者、DBA、数据科学家必须在数据变更与演进上互相协调，**迫使生态中差异极大的各部分之间形成紧耦合** |
| **复杂度** | 为支持高级分析而构建**另一套 schema**给系统增加复杂度，还要加上持续的数据摄取与转换机制。数仓是**组织正常运维系统之外的一个独立项目**，必须作为一个**完全独立的生态**来维护，却又与运维系统内嵌的领域高度耦合 |
| **对既定目标的有限功能** | 多数数仓最终失败，是因为**它们交付的业务价值与创建/维护所需的投入不相称**。该模式流行于云环境之前，**基础设施的实物投资巨大**，还有持续的开发与维护。数据消费方常常请求某种数仓**提供不了**的报表——"such an ongoing investment for ultimately limited functionality doomed most of these projects" |
| **同步造成瓶颈** | 数仓需要跨大量运维系统同步数据，造成**运维与组织双重瓶颈**——多个本应独立的数据流必须汇聚的位置。常见副作用：**同步过程反过来影响运维系统**，尽管初衷是解耦 |
| **运维型与分析型契约的差异** | 记录系统（systems of record）有特定的契约需求（见第 13 章）；分析系统也有契约需求，且**常常与运维侧不同**。数仓的流水线常常**同时**承担转换与摄取，在转换过程中引入**契约脆弱性** |

**表 14-1 数据仓库模式权衡**：

| 优点 | 缺点 |
| --- | --- |
| 数据的集中整合 | 领域知识的极端割裂 |
| 专用分析孤岛提供隔离 | 集成脆弱性 |
| — | 复杂度 |
| — | 对既定目标的有限功能 |

---

### 14.3 数据湖 Data Lake（p386–388）

> [!note] 出处
> Martin Fowler 于 **2015 年**在其博客发表了关于 Data Lake 模式的有影响力的文章：`https://martinfowler.com/bliki/DataLake.html`（原书脚注 1）。

**定位**：作为对数仓"复杂、昂贵、失败"的**反应式回应**，设计钟摆摆到了相反极——数据湖**有意成为数据仓库的反面**。

> [!tip] 一句话区别
> 数据仓库：**transform and load（先转换后加载）**
> 数据湖：**load and transform（先加载后转换）**——保留集中模型与流水线，但**反转**了转换与加载的次序。

**哲学转变**：与其做大量"可能永远用不上"的转换工作，**不如不做转换**，让业务用户以**自然格式**访问分析数据。工作负担从**主动（proactive）变为被动（reactive）**——只按需做转换，而不是做可能不需要的工作。

**动机**：
1. 数仓中**预构建的 schema 常常不适合**用户需要的报表或查询类型，需要额外工作去理解仓 schema 才能拼出解决方案；
2. 许多**机器学习模型**用"更接近半原始格式"的数据效果更好，而非转换后的版本；
3. 对已经懂领域的领域专家而言，这是一种**煎熬**：数据被**剥离了领域分隔与上下文**才转换成数仓格式，结果却仍需要领域知识去构造"对新 schema 并不自然的"查询。

**数据湖的三个特征**：

| 特征 | 说明 |
| --- | --- |
| 从多源抽取数据 | 运维数据仍被抽取，但**转换为另一 schema 的工作更少**——数据通常以"原始/原生（raw, native）"形式存储。仍可能发生一些转换（例如上游系统把格式化文件按基于列的快照组织后倾倒入湖） |
| 加载进湖 | 湖通常部署在**云环境**中，由运维系统的**定期数据倾卸**构成 |
| 由数据科学家使用 | 数据科学家及其他分析数据消费方**自行发现**湖中的数据，并执行所需的聚合、组合与其他转换来回答具体问题 |

#### 14.3.1 数据湖仍然存在的局限（p387–388）

| 局限 | 说明 |
| --- | --- |
| **难以发现正确的资产** | 数据流入非结构化的湖时，**领域内数据关系的大部分理解会蒸发**。领域专家仍必须亲自参与构造分析 |
| **PII 与其他敏感数据** | 随着数据科学家把零散信息拼合、学出**侵犯隐私的知识**的能力提升，对 PII 的担忧同步上升。**许多国家现在不仅限制私人信息，还限制"可被组合以识别个人"的信息**（用于广告定向或其他不那么光彩的目的）。把非结构化数据倾倒入湖常常**冒暴露可被拼接以侵犯隐私的信息**的风险。而正如发现过程一样，**只有领域专家具备避免意外暴露的知识**，迫使他们重新分析湖中的数据 |
| **仍然是技术分区，而非领域分区** | 当前架构趋势是从"按技术能力分区"转向"**按领域分区**"，而数仓与数据湖**都聚焦技术分区**——一般都有界限分明的摄取、转换、加载、服务分区，各自专注一项技术能力。现代架构模式**偏好领域分区**，把技术实现细节**封装**起来（例如微服务按领域而非技术能力分离服务，把包括数据在内的领域知识封装在服务边界内）。**这两种模式都试图把数据作为独立实体分离出去，在此过程中丢失或模糊了重要的领域视角（如 PII 数据）** |

> [!warning] 最关键的那一句
> "The last point is critical—increasingly, architects design around domain rather than technical partitioning in architecture, and **both previous approaches exemplify separating data from its context**."
> 架构师需要的是：**既保留恰当的宏观分区，又支持分析型数据与运维型数据的干净分离**——这就是数据网格要解决的问题。

**表 14-2 数据湖模式权衡**：

| 优点 | 缺点 |
| --- | --- |
| 比数据仓库结构化程度低 | 有时难以理解数据关系 |
| 前期转换更少 | 需要**临时（ad hoc）转换** |
| 更适合分布式架构 | — |

> [!warning] 三个未解决/新产生的问题
> 1. **脆弱性与病态耦合的流水线依然存在**——数据湖虽然转换更少，但转换（以及**数据清洗 data cleansing**）仍很常见；
> 2. **数据完整性测试、数据质量等质量问题被推到下游湖流水线**，可能造成与数仓相同的运维瓶颈；
> 3. **数据陈旧（data staleness）**——因为技术分区与类批处理性质，若不仔细协调，架构师要么**忽略上游系统变更导致数据陈旧**，要么**任由耦合的流水线破裂**。

---

### 14.4 数据网格 Data Mesh（p389–393）

**起源**：**Zhamak Dehghani** 等人从**微服务的领域导向解耦**、**服务网格（service mesh）**与 **sidecar** 中提炼出数据网格的核心思想，并经过改造应用于分析型数据。

> [!tip] 与第 8 章的连接：正交耦合
> "the Sidecar Pattern provides a **nonentangling way to organize orthogonal coupling**; the separation between operational and analytical data is another excellent example of just such a coupling, **but with more complexity than simple operational coupling**."
> 运维数据与分析数据的分离，是正交耦合的又一绝佳例子——只是比单纯的运维耦合更复杂。

#### 14.4.1 数据网格的定义与四原则（p389–390）

**定义**：数据网格是一种**社会技术（sociotechnical）**方法，以**去中心化**的方式共享、访问与管理分析型数据。它满足广泛的用例（报表、**ML 模型训练**、生成洞察）。与先前架构相反，它通过**让数据的架构与所有权同业务领域对齐**，并支持**点对点（peer-to-peer）**的数据消费来实现。

| 原则 | 内容 |
| --- | --- |
| **1. 数据的领域所有权** | 数据由**最熟悉它的领域**拥有与共享：要么是**产生数据的领域**，要么是数据的**一等消费方**。允许从多个领域以**点对点**方式分布式共享与访问数据，**不需要任何中介与集中式湖/仓，也不需要专门的数据团队** |
| **2. 数据即产品** | 为防止数据孤岛、鼓励领域共享数据，引入**数据作为产品（data as a product）**的概念：建立必要的**组织角色与成功度量**，确保各领域以提供"让全组织数据消费方愉悦的体验"的方式提供数据。该原则引出一个新的架构量子——**数据产品量子（data product quantum, DPQ）**，用于维护与服务**可发现、可理解、及时、安全、高质量**的数据 |
| **3. 自助数据平台** | 为使领域团队能构建并维护自己的数据产品，引入一套新的**自助平台能力**，聚焦于改善数据产品开发者与消费方的体验。包括：**数据产品的声明式创建**、通过搜索与浏览在网格中**发现**数据产品、以及管理**数据血缘（lineage）与知识图谱**等其他智能图的涌现 |
| **4. 计算型联邦治理** | 尽管数据所有权去中心化，仍要保证**全组织范围的治理要求**（合规、安全、隐私、数据质量，以及数据产品的互操作性）在所有领域一致地得到满足。引入由**领域数据产品所有者**组成的**联邦决策模型**；他们制定的策略被**自动化并作为代码嵌入每一个数据产品**。**架构上的体现：由平台在每个数据产品量子中提供一个嵌入式 sidecar，用于存放并在访问点（数据读/写）执行这些策略** |

> [!note] 延伸阅读
> 数据网格的完整论述见 **Zhamak Dehghani《Data Mesh》(O'Reilly)**。**本章只聚焦其核心架构元素——数据产品量子**。

#### 14.4.2 数据产品量子 DPQ（p390–392，图 14-1 / 14-2）

> [!info] 建议复习原书图表：第 391 页 - 图 14-1
> 数据产品量子的结构：服务 Alpha 同时包含**行为**与**事务型（运维）数据**；该领域还包含一个 **DPQ**，它**也**包含代码与数据，并充当整个系统分析与报表部分的**接口**。DPQ 是一组**运维上独立但高度耦合**的行为与数据。

**三种常见 DPQ 类型**：

| 类型 | 说明 |
| --- | --- |
| **源对齐（原生）DPQ**（Source-aligned / native） | 代表协作的架构量子（通常是微服务）提供分析型数据，充当**协作量子（cooperative quantum）** |
| **聚合 DPQ**（Aggregate DPQ） | 从多个输入聚合数据，可同步也可异步。例如某些聚合异步请求就够了；另一些情况下聚合 DPQ 可能需要对源对齐 DPQ 执行**同步查询** |
| **专用 DPQ**（Fit-for-purpose DPQ） | 为特定需求定制的 DPQ，可能涵盖分析报表、商业智能、机器学习或其他支撑能力 |

> [!note] 原书术语不一致（如实标注）
> 第 391 页列举三种类型时，"Source-aligned (native) **DPQ**" 与 "Fit-for-purpose **DPQ**" 写法正常，但 "Aggregate **DQP**" 出现了字母顺序颠倒（QP 而非 PQ）。全书其余位置统一为 **DPQ（data product quantum）**，此处应属排版笔误。

**协作量子（Cooperative quantum）的定义（p392，原书定义框，逐字保留要点）**：

> **Cooperative quantum**：一个**运维上独立**的量子，通过**异步通信与最终一致性**与其合作者（cooperator）通信，但与合作者之间具有**紧密的契约耦合**，而与**分析量子**（负责报表、分析、BI 等的服务）之间一般是**较松散的契约耦合**。两个协作量子虽在运维上独立，却代表数据的两面：**量子里是运维数据，数据产品量子里是分析型数据**。

**分析量子的耦合特征**：系统中总有部分承担分析与 BI 责任，会形成自己的领域与量子。该分析量子与它所需信息的各个 DPQ 之间具有**静态量子耦合**。它对 DPQ 的调用可以是同步或异步，取决于请求类型——例如**某些 DPQ 会向分析型 DPQ 提供 SQL 接口，允许同步查询**；其他需求可能跨多个 DPQ 聚合信息。

#### 14.4.3 数据网格、耦合与架构量子（p393）

| 耦合视角 | 结论 |
| --- | --- |
| **静态量子耦合** | 因为分析报表大概率是方案的必需特性，**DPQ 及其通信实现属于架构量子的静态耦合**。例如在微服务架构中，服务平面必须可用，正如设计中若用到消息就必须有可用的消息代理 |
| **正交性** | 与服务网格中的 Sidecar 模式一样，**DPQ 应当与服务内部的实现变更保持正交**，并与数据平面维持**独立的契约** |
| **动态量子耦合** | 数据 sidecar **应当始终**实现那些同时具备**最终一致性与异步性**的通信模式之一——即 **Parallel Saga(aeo)（p346）** 或 **Anthology Saga(aec)（p349）** |

> [!warning] 两条硬性约束
> 1. **数据 sidecar 绝不应该包含"让运维与分析数据保持同步"的事务性要求**——那会**彻底破坏用 DPQ 做正交解耦的初衷**；
> 2. 通往数据平面的通信**一般应当是异步的**，以便对领域服务的运维架构特性影响最小。

#### 14.4.4 何时使用数据网格（p393，表 14-3）

**表 14-3 数据网格模式权衡**：

| 优点 | 缺点 |
| --- | --- |
| 非常适合微服务架构 | 需要与数据产品量子进行**契约协调** |
| 遵循现代架构原则与工程实践 | 需要**异步通信与最终一致性** |
| 允许分析型与运维型数据之间的**优秀解耦** | — |
| 精心形成的契约允许分析能力的**松耦合演进** | — |

**适用判据**：
- ✅ **最适合**现代分布式架构（如微服务）——**事务性被良好地收拢、服务之间隔离良好**。它让领域团队自行决定被其他量子消费的数据的**数量、节奏（cadence）、质量与透明度**。
- ❌ **更难**用于"分析型数据与运维型数据必须时刻保持同步"的架构——这在分布式架构中是个**令人生畏的挑战**。原书的建议：**设法支持最终一致性**（也许配上非常严格的契约），能让许多模式不再引入其他困难。

> [!tip] 升华
> "Data mesh is an outstanding example of the **constant incremental evolution** that occurs in the software development ecosystem; new capabilities create new perspectives, which in turn help address some persistent headaches from the past, such as **the artificial separation of domain from data**, both operational and analytical."

---

### 14.5 Sysops Squad Saga：数据网格落地（p394–397）

**业务驱动力**：数据科学家要解决一个长期问题——**专家供给规划（expert supply planning）**：不同地理位置、不同时间点的技能需求预测，以支撑招聘、培训等供给相关职能。

**落地现状**：每个新服务都包含一个 DPQ；**领域团队负责运行和维护自己服务的 DQP 协作量子**（原书此处同样出现 DQP 写法）。平台团队提供自助能力。

**图 14-3 Ticket Management Domain**：包含两个服务各自带自己的 DPQ，以及一个 **Tickets DPQ**。Logan："Tickets DPQ **是它自己的架构量子**，充当其他系统关心的若干工单视图的**聚合点**。"

**平台团队（Dana 描述）提供的自助能力**：
- 让任何想构建新分析用例的团队**搜索并发现**既有架构量子中的数据产品、直连并开始使用；
- 支持领域创建**新的数据产品**；
- **持续监控**网格中任何数据产品的停机，或与治理策略的不兼容，并**通知领域团队采取行动**。

**联邦治理的落地形态**（Logan 描述）：领域数据产品所有者与安全、法务、风险、合规 SME 以及平台产品所有者协作，组成**全球联邦治理组**，决定 DPQ 中必须标准化的方面——**数据共享契约、数据异步传输模式、访问控制**等；平台团队随时间推移**用新的策略执行能力充实 DPQ 的 sidecar，并在整个网格中统一升级 sidecar**。

> [!tip] 这正是第 8 章 Sidecar 模式的复用
> 治理策略以 sidecar 形式嵌入每个数据产品量子，并在**访问点（读/写）执行**——与运维耦合 sidecar 是同一种架构手法，只是治理的是**数据策略**而非监控/日志。

**专家供给问题的解决方案（图 14-4）**：

| 数据来源 | 提供什么 |
| --- | --- |
| **Tickets DPQ** | 所有提出与解决的工单的**长期视图** |
| **User Maintenance DPQ** | 所有专家档案的**每日快照** |
| **Survey DPQ** | 所有客户问卷结果的**日志** |

**新建**：**Experts Supply DPQ**，异步接收上述三个 DPQ 的输入。它的第一个产品叫 **supply recommendations**——用一个 ML 模型（基于从 surveys、tickets、maintenance 三个领域的 DPQ 聚合的数据训练），在有新的工单、问卷、专家档案数据时**每日**产出推荐数据。

**一个真实的数据质量挑战（Logan 提出）**：趋势分析依赖可靠数据。如果某个 feeder 源系统在某段时间返回**不完整信息**，会不会带偏趋势分析？

> [!tip] Dana 的回答很有启发
> "**no data for a time period is better than incomplete data**, which makes it seem like there was less traffic than there was. We can just **exempt an empty day**, as long as it doesn't happen much."
> **一段时期"没有数据"胜过"不完整的数据"**——后者会让人误以为流量比实际少。

**ADR：Ensure that Expert Supply DPQ Sources Supply an Entire Day's Data or None（p397）**

```
Context
The Expert Supply DPQ performs trend analysis over specified time periods. Incomplete
data for a particular day will skew trend results and should be avoided.

Decision
We will ensure that each data source for the Expert Supply DPQ receives complete snap-
shots for daily trends or no data for that day, allowing data scientists to exempt that day.
The contracts between source feeds and the Expert Supply DPQ should be loosely cou-
pled to prevent brittleness.

Consequences
If too many days become exempt because of availability or other problems, accuracy of
trends will be negatively impacted.

Fitness functions:
Complete daily snapshot. Check timestamps on messages as they arrive. Given typical mes-
sage volume, any gap of more than one minute indicates a gap in processing, marking
that day as exempt.
Consumer-driven contract fitness function for Ticket DPQ and Expert Supply DPQ. To ensure
that internal evolution of the Ticket Domain doesn't break the Experts Supply DPQ.
```

> [!tip] 这份 ADR 是全书方法论的收束
> 它同时用上了本书前 13 章的三件武器：
> 1. **契约（第 13 章）**——明确要求源 feed 与 Expert Supply DPQ 之间的契约**松耦合**以防脆弱性；
> 2. **消费者驱动契约（第 13 章）**——作为**架构适应度函数**，防止 Ticket 领域内部演进破坏 Experts Supply DPQ；
> 3. **适应度函数（第 1 章）**——**"完整每日快照"检查**：按消息到达时的时间戳检查，在典型消息量下，**任何超过 1 分钟的空档**即表示处理出现缺口，把那天标记为 exempt。
>
> 原书借 Logan 之口点出这个反射："**an ADR that specifies complete information or none, and a fitness function to make sure we get complete data**"。

> [!note] 原书文字小瑕疵（本章集中标注）
> 1. 第 384 页 "mechanisms required to **injest** and transform data" —— 应为 **ingest**；
> 2. 第 393 页 "communication to the data plane should **genearlly** be asynchronous" —— 应为 **generally**；
> 3. 第 395 页 "we're further along **that** I thought" —— 应为 **than**；
> 4. 第 396 页 "you know what **than** means" —— 应为 **that**；
> 5. 多处出现 **DQP**（字母顺序颠倒），应为 **DPQ**。

> [!question] 第 14 章自测
> 1. 运维型数据与分析型数据的核心差异是什么？为什么不能直接在运维库上做分析？
> 2. 数据仓库的七个特征？"转换"这一步为什么是脆弱性的根源？
> 3. 星型模型中的 fact 与 dimension 分别是什么？Sysops Squad 的例子？为什么要反规范化？
> 4. 数据仓库的六个主要失败点分别是什么？"领域知识的极端割裂"怎么理解？
> 5. 数据湖与数据仓库的核心区别（transform-and-load vs load-and-transform）？它解决了什么、没解决什么？
> 6. 数据湖的三个特征与三个遗留问题？PII 风险为什么会加剧？
> 7. 为什么说数仓与数据湖"都是技术分区"？这与微服务倡导的领域分区有何冲突？
> 8. 数据网格的四原则分别是什么？"data as a product" 引出了什么概念？
> 9. 三种 DPQ 类型分别是什么？
> 10. 什么是 cooperative quantum？它与合作者、与分析量子之间的契约耦合强度分别是怎样的？
> 11. 数据 sidecar 在动态量子耦合上必须选择哪两种 Saga 模式？为什么绝不能要求事务同步？
> 12. 数据网格的权衡表（表 14-3）？适合与不适合的场景分别是什么？
> 13. Sysops Squad 的三个源 DPQ 各提供什么数据？Experts Supply DPQ 怎么工作？
> 14. "没有数据胜过不完整数据"这个判断怎么落到 ADR 与适应度函数上？1 分钟阈值是什么意思？
> 15. 数据网格里的 sidecar 与第 8 章的 sidecar 是什么关系？

---

## 第 15 章 构建你自己的权衡分析（p399–416）

> [!abstract] 本章主线
> 全书用统一示例演示了分布式架构中**如何通用地做权衡分析**。但通用方案在架构里几乎不存在——即便存在，对高度特定的架构与其独特问题也往往不完整。因此第 2 章的通信分析**不是终点，而是起点**：你要为自己问题空间中纠缠在一起的独特元素**增加更多列**。本章给出做这件事的**三步流程 + 六条技巧**。

### 15.1 引子：回顾会（retrospective）（p399–400）

Sysops Squad 业务线从"train wreck"被挽救回来，业务发起人 Bailey 追问：技术上究竟是怎么扭转的？

| 发言人 | 认为最关键的转变 |
| --- | --- |
| **Austen** | "不是某一件事，而是很多事的组合。首先，我们 IT 学到了宝贵一课——**把业务驱动因素（business drivers）作为解决问题与创造方案的途径**。以前我们只关注问题的技术面，因而从来看不到全局。" |
| **Dana**（数据库团队） | "对我和数据库团队而言，转折点是**开始更多与应用团队协作解决问题**。以前数据库侧做我们的、应用开发团队做他们的。不协作、不一起干，我们永远走不到今天。" |
| **Addison** | "对我来说是**学会正确地分析权衡**。如果没有 Logan 的指导、洞察与知识，我们不会有今天。**是因为 Logan，我们才能从业务视角论证我们的方案。**" |
| **Bailey**（业务方） | "坦白说，**正是你们最初的业务论证**促使我们再给你们最后一次机会去修补这个烂摊子。这不是我们习惯看到的东西，而且——说真的——让我们吃了一惊，是好的那种。" |

> [!quote] Morgan（市场部负责人）质疑"这不就是加了一堆额外流程和手续吗？"
> Logan 的回答只有两个字：**"No. That's architecture. And as you can see, it works."**
> ——持续为所有决策创建**权衡表**、通过 **ADR** 记录与沟通决策、与其他团队协作，这些不是"额外流程"，**这就是架构本身**。

**Logan 给出的"如何保持这个势头"的答案**：**Discipline（纪律）**。

---

### 15.2 现代权衡分析的三步流程（p400）

> [!tip] 三步流程（第 2 章提出，本章展开）
> 1. **Find what parts are entangled together.**（找出哪些部分纠缠在一起）
> 2. **Analyze how they are coupled to one another.**（分析它们之间如何耦合）
> 3. **Assess trade-offs by determining the impact of change to interdependent systems.**（通过确定变更对相互依赖系统的影响来评估权衡）

---

### 15.3 第一步：找出纠缠的维度 Finding Entangled Dimensions（p401）

**任务**：发现哪些维度被**纠缠（entangled）或编织（braided）**在一起。这在特定架构中是**独一无二**的，但可以由有经验的开发者、架构师、运维人员以及其他熟悉既有生态及其能力与约束的角色**发现**。

#### 15.3.1 耦合的最简定义（p401）

> **耦合（coupling）**：软件开发世界对耦合有大量定义，本书在这个练习中使用**最简单、最直观**的版本——**如果有人改了 X，会不会可能迫使 Y 也改？**（if someone changes X, will it possibly force Y to change?）

#### 15.3.2 静态耦合图（p401）

第 2 章描述的**架构量子之间的静态耦合**提供了一份**技术耦合的完整结构图**。**不存在生成它的通用工具**，因为每个架构都是独特的；但在组织内部，开发团队**可以**构建静态耦合图，**手工或通过自动化**。

**为一个微服务构建静态耦合图需要收集的细节（五项清单）**：

1. 操作系统 / 容器依赖（Operating systems/container dependencies）
2. 通过**传递依赖管理**交付的依赖（框架、库等）
3. 对数据库、搜索引擎、云环境等的**持久化依赖**
4. 服务**自举（bootstrap）**所需的架构集成点
5. 实现与其他量子通信所需的**消息基础设施**（如消息代理）

> [!warning] 静态耦合图**不**考虑什么
> "The static coupling diagram does **not** consider other quanta whose only coupling point is workflow communication with this quantum."
> 例如：若 **AssignTicket Service** 在工作流中与 **ManageTicket** 协作，但**没有其他耦合点**，则二者**静态独立**（但在实际工作流中是**动态耦合**的）。

> [!tip] 落地建议
> 已经用自动化构建大部分环境的团队，可以在那套**生成机制中额外增加一个能力**：在系统构建时**顺带把耦合点记录下来**。

#### 15.3.3 本书三维度是怎么来的（p401–402）

为了衡量分布式架构中耦合与通信的权衡，作者**审视了数百个**分布式架构实例（微服务及其他），以找出**共同的耦合点**。换言之：他们看过的所有例子，**都对通信、一致性、协调这三个维度的变更敏感**——于是这三个就成了动态量子耦合的三维度。

> [!tip] 迭代设计的价值
> "No architect is so brilliant that their first draft is always perfect. Building **sample topologies** for workflows (much as we do in this book) allows an architect or team to build a **matrix view** of trade-offs, allowing quicker and more thorough analysis than ad hoc approaches."

---

### 15.4 第二步：分析耦合点 Analyze Coupling Points（p402–403）

**任务**：识别完要分析的耦合点后，下一步是**以轻量方式建模各种可能的组合**。某些组合可能**根本不可行**，可以直接跳过建模。分析的目标是确定架构师需要研究**哪些力**——即哪些力需要权衡分析。

**本书选择的关注点**：除了分析通信、一致性、协调这三个力之外，还选择了 **耦合（coupling）、复杂度（complexity）、响应性/可用性（responsiveness/availability）、伸缩/弹性（scale/elasticity）** 作为主要的权衡关注点。

**表 15-1 Parallel Saga 的评级（原表，p402）**：

| Parallel Saga | Ratings |
| --- | --- |
| Communication | Asynchronous |
| Consistency | Eventual |
| Coordination | **Centralized** |
| Coupling | Low |
| Complexity | Low |
| Responsiveness/availability | High |
| Scale/elasticity | High |

> [!note] 原书术语不一致（如实标注）
> 表 15-1（p402）中 Parallel Saga 的 Coordination 写作 **"Centralized"**，而第 12 章表 12-8（p346）同一模式写作 **"Orchestrated"**。二者含义相同（有中心编排器），但**术语不统一**，疑为原书在不同章节使用了不同措辞。复习时以第 12 章的 **Orchestrated / Choreographed** 为准。

**表 15-2 动态耦合模式的综合比较（原表逐行保留，p403）**：

| Pattern | Coupling level | Complexity | Responsiveness/availability | Scale/elasticity |
| --- | --- | --- | --- | --- |
| Epic Saga | Very high | Low | Low | Very Low |
| Phone Tag Saga | High | High | Low | Low |
| Fairy Tale Saga | High | Very low | Medium | High |
| Time Travel Saga | Medium | Low | Medium | High |
| Fantasy Fiction Saga | High | High | Low | Low |
| Horror Story | Medium | Very high | Low | Medium |
| Parallel Saga | Low | Low | High | High |
| Anthology Saga | Very low | High | High | Very high |

**由矩阵得出的两个观察（本章最重要的两个结论）**：

| 观察 | 结论 |
| --- | --- |
| 1 | **耦合水平与伸缩/弹性之间存在直接的反向相关**：模式中耦合越多，可伸缩性越差。这符合直觉——工作流中涉及的服务越多，架构师越难为伸缩做设计 |
| 2 | **响应性/可用性与耦合水平之间也有类似（但不那么直接）的相关性**：耦合越高，响应性与可用性越低，因为**工作流中涉及的服务越多，整个工作流因某个服务故障而失败的可能性越大** |

> [!tip] 迭代架构的本质
> "No architect, regardless of their cleverness, can instantly understand the nuances of a truly unique situation... Building a **matrix of possibilities** informs the modeling exercises an architect might want to do in order to study the implications of **permutating one or more dimensions** to see the resulting effect."

### 15.5 第三步：评估权衡 Assess Trade-Offs（p403）

一旦建立了支持迭代式 **"what if" 场景**的平台，就聚焦于**给定局面的根本权衡**。

**示例**：同步 vs 异步通信——这个选择创造了大量可能性与限制。选择一个**基础维度**（如同步性）会**限制后续选择**。该维度一旦固定，就对**由它促成或强制的后续决策**执行同样的迭代分析。架构团队可以**不断迭代**这个过程，直到解决掉那些困难决策——**即带有纠缠维度的决策**。

> [!quote] 一句话收尾
> "What's left is **design**."
> 把纠缠维度的困难决策解决完之后，**剩下的就是设计了**。

---

### 15.6 权衡技术六条（p404–415）

#### 15.6.1 定性分析 vs 定量分析（p404）

**观察**：本书几乎所有权衡表都是**定性（qualitative）**的——基于性质而非数量——而**不是定量（quantitative）**的。这是**必要的**，因为**两个架构总会差异大到无法做真正的定量比较**。不过，**在大数据集上使用统计分析**可以进行合理的定性分析。

**本书的做法**：比较各模式的可伸缩性时，他们查看了通信/一致性/协调组合的**多种不同实现**，逐一评估可伸缩性，从而构建出表 15-2 的**比较标度**。

**组织内的做法**：构建耦合关注点的**维度矩阵**，并观察**代表性实例**（组织内既有的，或用于验证理论的**局部 spike**）。

> [!tip] 建议
> "We recommend you **hone the skill of performing qualitative analysis**, as few opportunities for true quantitative analysis exist in architecture."
> **磨练定性分析的技能**——架构中真正的定量分析机会很少。

> [!note] 原书笔误（如实标注）
> 第 404 页小节标题 "Qualitative Versus **Quantative** Analysis" —— 应为 **Quantitative**。

#### 15.6.2 MECE 列表（p404–405）

**要解决的问题**：架构师必须确保自己在比较**同一类东西**，而不是 wildly different 的东西。例如：**把一个简单的消息队列与一个企业服务总线（ESB）比较是无效的**——ESB 包含消息队列，还有几十个其他组件。

**MECE** = **Mutually Exclusive, Collectively Exhaustive（相互独立、完全穷尽）**，借用自技术战略领域：

| 要素 | 含义 | 例子 |
| --- | --- | --- |
| **Mutually exclusive（相互独立）** | 被比较的各项能力之间**不能重叠**。把消息队列与整个 ESB 比较是无效的，因为它们**不是同一类东西**。若只想比较 ESB 的消息能力而剔除其他部分，就把比较约简为**两个可相互比较的东西** | 消息队列 vs ESB ❌ → 消息队列 vs ESB 的消息能力 ✅ |
| **Collectively exhaustive（完全穷尽）** | 意味着你已**覆盖决策空间中的所有可能性**，没有漏掉任何明显的能力。例如评估高性能消息队列时，若只考虑了 ESB 和简单消息队列**而没考虑 Kafka**，就没有穷尽这个空间 | 漏了 Kafka ❌ |

> [!info] 建议复习原书图表：第 405 页 - 图 15-1
> MECE 列表的图示：完整覆盖一个类别空间，**没有空洞、没有重叠**。

> [!tip] 为什么"完全穷尽"特别重要
> 软件生态**持续演进**，不断揭示新的能力。做有长期影响的决策时，架构师应确认**没有刚刚出现的、会改变评判标准的新能力**。"Ensuring that comparison criteria is collectively exhaustive encourages that exploration."

#### 15.6.3 "脱离上下文"陷阱 The "Out-of-Context" Trap（p405–407）

**要解决的问题**：评估权衡时必须**把决策保持在上下文中**，否则外部因素会不适当地影响分析。常常有方案**有很多有益方面，却缺少关键能力**导致无法成功。架构师必须确保平衡的是**正确的那组权衡**，而不是**所有可得的**权衡。

**示例（图 15-2 / 15-3 / 15-4）**：决定在分布式架构中，用**共享服务**还是**共享库**来承载公共功能。
- 架构师通过研究 + 组织内实验数据，得到一张权衡矩阵（图 15-3），矩阵**明显偏向共享库**；
- 但继续研究**这个具体情境的实际上下文**后，**决策标准改变了**（图 15-4）——这就是 **out-of-context 问题**。

> [!quote] 关键原则
> "generic solutions are rarely useful in real-world architectures **without applying additional situation-specific context**."

**由此得出两个重要观察**：

| 观察 | 说明 |
| --- | --- |
| 1. **找到最佳上下文可让架构师考虑更少的选项** | 软件智者们常说 "embrace simple designs（拥抱简单设计）"，却从不解释**怎么做到**。原书给出的答案：**为决策找到正确的、狭窄的上下文，使架构师需要思考的东西变少**，在很多情况下就简化了设计 |
| 2. **迭代设计至关重要** | 画出样例架构方案来做定性的 "what-if" 游戏，观察架构维度如何互相影响。用迭代设计，架构师可以**在真正建系统之前**研究可能方案并发现决策所属的正确上下文 |

#### 15.6.4 建模相关的领域场景 Model Relevant Domain Cases（p408–409）

**原则**：架构师不应在**真空中**做决策——要加上**相关的驱动因素**，它们能帮架构师**过滤可得选项**、聚焦到**真正重要的权衡**上。

**示例（图 15-5 ~ 15-8）**：创建一个**单一支付服务**，还是**每种支付类型一个服务**？第 7 章的 integrators / disintegrators 可以辅助，但那些力是**通用的**——架构师可以通过**建模一些可能的场景**来为决策增加细微差别。

| 场景 | 图 | 建模内容 | 观察 |
| --- | --- | --- | --- |
| **场景 1** | 图 15-6 | 更新信用卡处理服务 | 独立服务提供**更好的可维护性、可测试性、可部署性**（基于量子级隔离）；**缺点**是常常需要**复制代码**以避免服务间的静态量子耦合，削弱了拆分的好处 |
| **场景 2** | 图 15-7 | 系统**新增一种支付类型**（添加 reward points 支付类型） | 凸显**可扩展性（extensibility）**是独立服务的好处。到此为止独立服务看起来很吸引人 |
| **场景 3** | 图 15-8 | **在一次支付中使用多种支付类型**（复杂工作流） | 这才是真正的权衡浮现之处：用独立服务需要**协调**这个工作流，最好由**编排器**处理；但如第 11 章所述，**转向编排器很可能负面影响性能，并让数据一致性变得更难**。架构师也可以避开编排器，但**工作流逻辑必须有地方安放**——记住，**语义耦合只能通过实现被增加，永远不会被减少** |

**建模三个场景后的收敛**：真正的权衡分析归结为——
- **单支付服务**：偏向 **性能** 与 **数据一致性**；
- **独立服务**：偏向 **可扩展性** 与 **敏捷性**。

> [!tip] 一句话总结本节
> "Thinking about architecture problems in the generic and abstract gets an architect **only so far**. As architecture generally **evades generic solutions**, it is important for architects to build their skills in **modeling relevant domain scenarios** to home in on better trade-off analysis and decisions."

#### 15.6.5 宁要"底线结论"，不要"铺天盖地的证据"（p410–411）

**问题**：架构师很容易在追求"了解某个权衡分析的所有方面"的过程中**积累海量信息**。而且，任何人学到新东西后**通常都想告诉别人**，尤其当他们认为对方会感兴趣时。但架构师挖出的许多技术细节**对非技术干系人来说是晦涩的（arcane）**，细节的量会**压垮他们提供有意义洞察的能力**。

**做法**：不要展示所有收集到的信息，而应把权衡分析**精简为几个关键点**（有时是若干单项权衡的**聚合**）。

**示例（图 15-9，表 15-3）**：微服务架构中选择**同步 vs 异步**通信。
- 同步方案：编排器用**同步 REST 调用**与工作流协作者通信；
- 异步方案：用**消息队列**实现异步通信。

**表 15-3 信用卡处理的同步/异步通信权衡（原表逐行保留）**：

| Synchronous advantage | Synchronous disadvantage | Asynchronous advantage | Asynchronous disadvantage |
| --- | --- | --- | --- |
| Credit approval is guaranteed to start before customer request ends | Customer must wait for credit card approval process to start | No wait for process to start | No guarantee that the process has started |
| — | Customer application rejected if orchestrator is down | Application submission not dependent on orchestrator | — |

**建模完这些场景后，架构师可以为干系人做出"底线式"决策**：哪个更重要——**"保证信用审批流程立即开始"**，还是**"响应性与容错性"**？

> [!tip] 为什么要这么做
> "Eliminating confusing technical details allows the **nontechnical domain stakeholders to focus on outcomes rather than design decisions**, which help avoids drowning them in a sea of details."
> **让非技术干系人聚焦结果，而不是设计决策。**

> [!note] 原书表格排版提示
> 表 15-3 在 PDF 中的四列排版较乱（advantage/disadvantage 成对交叉），本笔记按"同步优点 / 同步缺点 / 异步优点 / 异步缺点"四列重排，语义与原书一致。

#### 15.6.6 避开"狗皮膏药"与"传教士" Avoiding Snake Oil and Evangelism（p412–415）

**问题**：对技术的热情会带来一个不幸的副作用——**传道（evangelism）**。这本该是技术负责人与开发者的奢侈品，却**常常让架构师惹上麻烦**。

> [!warning] 麻烦的根源
> "when someone evangelizes a tool, technique, approach... they start **enhancing the good parts and diminishing the bad parts**. Unfortunately, in software architecture, **the trade-offs always eventually return to complicate things**."

**两条防御建议**：
1. 警惕任何**承诺惊人新能力**的工具或技术（这类东西定期出现又消失）；
2. **强迫传道者对优点与缺点给出诚实评估**——架构中**没有什么是全好的**——从而做出更平衡的决策。

**示例 A：架构师变成传教士（图 15-10）**
某架构师过去在"**可扩展性**是关键驱动架构特性"的问题上成功过，于是相信该能力**永远**驱动决策。但架构中的方案**很少能在特定问题空间的狭窄边界之外扩展**。而**轶事证据往往很有说服力**——如何穿透这种膝跳反射式的传道，找到背后真正的权衡？

> [!tip] 答案：场景分析
> "**scenario analysis** is one of an architect's most powerful tools to allow iterative design without building whole systems."

**示例 B：单 topic 广播 vs 点对点队列（图 15-11 / 15-12，表 15-4）**

**问题**：既有系统用**单个 topic 广播变更**（发布-订阅）。架构师的目标是给工作流**加上 bid history（出价历史）**——是保留既有的发布-订阅方式，还是改为**每个消费方一个点对点消息队列**？

**场景 1：把 bid history 加到既有 topic 上（图 15-11）**——能用，但有三个问题：

| # | 问题 | 说明 |
| --- | --- | --- |
| 1 | **契约差异** | 若各团队需要**不同的契约**怎么办？构建一个包罗万象的大契约，就实现了第 13 章 "Stamp Coupling for Workflow Management"（p378）的**反模式**——迫使每个团队统一到单一契约，在架构中制造了一个**意外的耦合点**：一个团队改了它所需的信息，**所有团队都必须协调**这个变更 |
| 2 | **数据安全** | 用单个发布-订阅 topic，**每个消费方都能访问全部数据**，可能造成**安全问题**与 **PII**（个人身份信息，见第 14 章）问题 |
| 3 | **运维特性差异** | 若运维团队想对 bid capture 与 bid tracking **监控队列深度并使用自动伸缩**，而另外两个服务不需要——**单一 topic 使这一能力无法实现**：消费方在**运维上被耦合在一起** |

**场景 2：各自独立队列（图 15-12）**——工作流的每个部分（bid capture、bid tracking、bid analytics、bid history）**使用自己的消息队列**，解决了前述问题：
1. **每个消费方可有自己的契约** → 消费方彼此解耦；
2. **数据安全与访问控制落在生产者与每个消费方之间的契约里** → 允许信息与变更速率上的差异；
3. **每个队列可独立监控与伸缩**。

**表 15-4 点对点 vs 发布-订阅的权衡（原表逐行保留）**：

| Point-to-point | Publish-and-subscribe |
| --- | --- |
| Allows heterogeneous contracts | Extensibility (easy to add new consumers) |
| More granular security access and data control | — |
| Individual operational profiles per consumer | — |

> [!note] 原书的公允提醒
> "the point-to-point based system **isn't perfect either** but offers a different set of trade-offs." 最后架构师应咨询相关方（运维、企业架构师、业务分析师等）来决定哪一组权衡更重要。

**示例 C：被逼着当"反方"时怎么办——monorepo vs trunk-based development**

某技术负责人是 monorepo 的狂热支持者，试图逼作者**站到对立面**。作者的做法：
1. **拒绝被逼着传道**：指出这**是一个权衡**（"it's not an argument if two sides don't exist"——两边不存在就不成其为争论）；
2. **温和解释**：技术负责人吹捧的许多优点**需要一定程度的纪律，而这个团队过去从未展现过这种纪律**（但"肯定以后会改善"）；
3. **把决策拉回真实世界的权衡分析**（而非通用方案）：**同意试用 monorepo，但要收集度量**，确保方案的负面方面不会显现。例如他们想避免的破坏性反模式之一是**因仓库邻近而产生的两个项目之间的意外耦合**——于是架构师与团队**构建了一系列适应度函数**，确保"技术上可以制造耦合点"这件事**被适应度函数阻止**。

> [!quote] 本章的行动箴言
> "**Don't allow others to force you into evangelizing something—bring it back to trade-offs.**"
> 我们建议架构师**避免传道**，努力成为**权衡的客观仲裁者**。架构师为组织创造真实价值，不是靠追逐一个又一个银弹，而是靠**磨练分析权衡的技能**。

> [!note] 原书笔误（如实标注）
> 第 409 页 "best handled by an **orchestrater**" —— 应为 **orchestrator**。

---

### 15.7 Sysops Squad Saga：尾声 Epilogue（p416）

Austen 的领悟："我们真的不能依赖通用建议——我们的架构跟别人太不一样了。我们得**持续地**做权衡分析这项苦活。"

> [!quote] Logan 的回答（全书最好的收尾之一）
> "That's correct. But **it's not a disadvantage—it's an advantage**. Once we all learn how to isolate dimensions and perform trade-off analysis, we're learning **concrete things about our architecture**. Who cares about other, generic ones?
> If we can boil the number of trade-offs for a problem down to a small enough number to actually model and test them, we gain invaluable knowledge about our ecosystem.
> You know, structural engineers have built a ton of math and other predictive tools, but building their stuff is difficult and expensive. **Software is a lot…well, softer.** I've always said that **testing is the engineering rigor of software development**. While we don't have the kind of math other engineers have, **we can incrementally build and test our solutions**, allowing much more flexibility and leveraging the advantage of a more flexible medium.
> **Testing with objective outcomes allows our trade-off analyses to go from qualitative to quantitative—from speculation to engineering.** The more concrete facts we can learn about our unique ecosystem, the more precise our analysis can become."

> [!tip] 全书最后一块拼图
> 第 15.6.1 节说"架构里少有真正的定量分析机会"；尾声给出了**把定性变定量的路径**：**用有客观结果的测试（testing with objective outcomes）**。这也正是**适应度函数**的终极意义——把架构决策变成**可执行、可度量的工程事实**。

---

## 附录（p417–422）

### 附录 A 概念与术语参考（p417）

本书多次引用了前作《**Fundamentals of Software Architecture**》中详述的术语与概念。以下为前向引用（原表逐行保留）：

| 术语 / 概念 | 出处 |
| --- | --- |
| Cyclomatic complexity（圈复杂度） | Chapter 6, page 81 |
| Component coupling（组件耦合） | Chapter 7, page 92 |
| Component cohesion（组件内聚） | Chapter 7, page 93 |
| Technical versus domain partitioning（技术分区 vs 领域分区） | Chapter 8, page 103 |
| Layered architecture（分层架构） | Chapter 10, page 135 |
| Service-based architecture（基于服务的架构） | Chapter 13, page 163 |
| Microservices architecture（微服务架构） | Chapter 12, page 151 |

> [!note] 注
> 上表中的"Chapter / page"指的是《Fundamentals of Software Architecture》一书的章节与页码，**不是本书**。

### 附录 B 架构决策记录（ADR）索引（p419）

书中每个 Sysops Squad 决策都配有对应的 ADR，此处汇总以便查阅（原表逐行保留）：

| ADR 标题 | 页码 |
| --- | --- |
| A short noun phrase containing the architecture decision | 5 |
| Migrate Sysops Squad Application to a Distributed Architecture | 61 |
| Migration Using the Component-Based Decomposition Approach | 79 |
| Use of Document Database for Customer Survey | 184 |
| Consolidated Service for Ticket Assignment and Routing | 211 |
| Consolidated Service for Customer-Related Functionality | 215 |
| Using a Sidecar for Operational Coupling | 241 |
| Use of a Shared Library for Common Ticketing Database Logic | 247 |
| Single Table Ownership for Bounded Contexts | 280 |
| Survey Service Owns the Survey Table | 281 |
| Use of In-Memory Replicated Caching for Expert Profile Data | 297 |
| Use Orchestration for Primary Ticket Workflow | 321 |
| Loose Contract for Sysops Squad Expert Mobile Application | 380 |

> [!note] 完整性说明（如实标注）
> 附录 B 的这一列表**只收录到"第 8 章 共享库"为止的中间 ADR 与第 9–13 章的 ADR**，但**未收录**第 14 章的 "ADR: Ensure that Expert Supply DPQ Sources Supply an Entire Day's Data or None"（p397）。原书附录 B 存在遗漏，可能是成书时间差所致。本笔记在 14.5 节已完整收录该 ADR。

### 附录 C 权衡参考（p421–422）

本书的主要焦点是权衡分析；为此作者在第二部分创建了大量权衡表与图。本附录汇总所有权衡表与图以便查阅（原表逐行保留）：

**图（数据库选型星级图，第 6 章）**：

| 图 | 名称 | 页码 |
| --- | --- | --- |
| Figure 6-25 | Relational databases rated for various adoption characteristics | 163 |
| Figure 6-26 | Key-value databases rated for various adoption characteristics | 166 |
| Figure 6-27 | Document databases rated for various adoption characteristics | 168 |
| Figure 6-28 | Column family databases rated for various adoption characteristics | 170 |
| Figure 6-30 | Graph databases rated for various adoption characteristics | 172 |
| Figure 6-31 | New SQL databases rated for various adoption characteristics | 174 |
| Figure 6-32 | Cloud native databases rated for various adoption characteristics | 175 |
| Figure 6-33 | Time-series databases rated for various adoption characteristics | 177 |

**表**：

| 表 | 名称 | 页码 |
| --- | --- | --- |
| Table 8-1 | Trade-offs for the code replication technique | 223 |
| Table 8-2 | Trade-offs for the shared library technique | 227 |
| Table 8-3 | Trade-offs for the shared service technique | 233 |
| Table 8-4 | Trade-offs for the Sidecar pattern / service mesh technique | 239 |
| Table 9-1 | Joint ownership table split technique trade-offs | 256 |
| Table 9-2 | Joint ownership data-domain technique trade-offs | 258 |
| Table 9-3 | Joint ownership delegate technique trade-offs | 261 |
| Table 9-4 | Joint ownership service consolidation technique trade-offs | 262 |
| Table 9-5 | Background synchronization pattern trade-offs | 272 |
| Table 9-6 | Orchestrated request-based pattern trade-offs | 277 |
| Table 9-7 | Event-based pattern trade-offs | 279 |
| Table 10-1 | Trade-offs for the Interservice Communication data access pattern | 286 |
| Table 10-2 | Trade-offs for the Column Schema Replication data access pattern | 288 |
| Table 10-3 | Trade-offs associated with the replicated caching data access pattern | 293 |
| Table 10-4 | Trade-offs associated with the data domain data access pattern | 295 |
| Table 11-1 | Trade-offs for orchestration | 306 |
| Table 11-2 | Trade-offs for the Front Controller pattern | 312 |
| Table 11-3 | Stateless choreography trade-offs | 313 |
| Table 11-4 | Stamp coupling trade-offs | 314 |
| Table 11-5 | Trade-offs for the choreography communication style | 315 |
| Table 11-6 | Trade-off between orchestration and choreography for ticket workflow | 319 |
| Table 11-7 | Updated trade-offs between orchestration and choreography for ticket workflow | 320 |
| Table 11-8 | Final trade-offs between orchestration and choreography for ticket workflow | 320 |
| Table 12-11 | Trade-offs associated with state management rather than atomic distributed transactions with compensating updates | 356 |
| Table 12-12 | Trade-offs associated with atomic distributed transactions and compensating updates | 363 |
| Table 13-1 | Trade-offs for strict contracts | 371 |
| Table 13-2 | Trade-offs for loose contracts | 372 |
| Table 13-3 | Trade-offs for consumer-driven contracts | 375 |
| Table 13-4 | Trade-offs for stamp coupling | 379 |
| Table 14-1 | Trade-offs for the Data Warehouse pattern | 385 |
| Table 14-2 | Trade-offs for the Data Lake pattern | 388 |
| Table 14-3 | Trade-offs for the Data Mesh pattern | 394 |
| Table 15-2 | Consolidated comparison of dynamic coupling patterns | 403 |
| Table 15-3 | Trade-offs between synchronous and asynchronous communication for credit card processing | 411 |
| Table 15-4 | Trade-offs between point-to-point versus publish-and-subscribe messaging | 414 |

> [!note] 附录 C 的两处不完备（如实标注）
> 1. 图号**从 6-25 跳到 6-30**（缺少 6-29），而第 6 章正文曾写道 "ratings ... illustrated in **Figure 6-29**" —— 与附录 C 的图号序列不一致，本笔记已在第 6 章标注。
> 2. 附录 C **未收录**第 12 章八个 Saga 模式的评级表（表 12-2 ~ 12-10）与第 9/10/11 章的部分图，只收录了表 12-11 与 12-12。复习时请以各章正文表格为准。

> [!question] 第 15 章与附录自测
> 1. 现代权衡分析的三步流程是什么？
> 2. 本书使用的"耦合"最简定义是什么？
> 3. 为微服务构建静态耦合图需要收集哪五类细节？什么情况下两个服务"静态独立但动态耦合"？
> 4. 本书的三个动态量子耦合维度是怎么被发现的？
> 5. 表 15-2 的八种 Saga 四维度评级？由该矩阵得出的两个观察是什么？
> 6. 为什么本书的权衡表几乎都是定性而非定量的？组织内可以怎么做？
> 7. MECE 是哪四个词？"把消息队列与 ESB 比较"违反了哪一条？漏掉 Kafka 违反了哪一条？
> 8. 什么是 "out-of-context" 陷阱？共享服务 vs 共享库的例子说明了什么？由此得出的两个观察？
> 9. 支付服务三个场景（更新信用卡 / 新增支付类型 / 多类型支付）各自的结论？最终收敛到什么权衡？
> 10. 为什么"宁要底线结论，不要铺天盖地的证据"？表 15-3 的四列内容？
> 11. 为什么要避免 evangelism？遇到传道者（含被逼站队）时架构师该怎么办？
> 12. 单 topic vs 点对点队列的三个问题与三个解决？表 15-4 的权衡？
> 13. monorepo 的例子中，作者用哪三步把争论拉回权衡分析？适应度函数在其中起什么作用？
> 14. 尾声里 Logan 说"软件……更软"，据此如何把定性分析变成定量分析？
> 15. 附录 A/B/C 分别收录什么？本笔记标注了它们的哪些不完备之处？

---

## 全书复习检查清单

> [!tip] 使用方法
> 建议**先闭卷回答**，再回到对应章节核对。每条都指向一个"能直接用于决策"的知识点，而非定义复述。

1. **架构量子（architecture quantum）**的定义是什么？静态耦合与动态耦合如何区分？给出"静态独立但动态耦合"的例子。
2. 第 2 章的**动态量子耦合三维度**是什么？为什么第 12 章能由此推出恰好 8 种 Saga 模式？（组合数学角度回答）
3. 度量耦合与内聚的**三个耦合度指标**（传入耦合 CA / 传出耦合 CE / 总耦合 CT）以及**抽象性 A、不稳定性 I、到主序列的距离 D** 的公式分别是什么？**无用区**与**痛苦区**各指什么？
4. 组件化分解（component-based decomposition）与**战术分叉（tactical forking）**各自的适用场景与代价？为什么作者更推荐前者？
5. 第 5 章识别组件的**五步流程**（识别与度量组件 → 收集公共领域组件 → 展平组件 → 确定组件依赖 → 创建组件领域 → 创建领域服务）分别做什么？其中**标准差**用来判断什么？
6. 第 6 章的**六个数据拆分器（disintegrators）与两个整合器（integrators）**分别是什么？五步数据分解流程是什么？
7. 八种数据库类型各自的**七维星级评分**中，你最少能复述哪三种的关键差异？（关系型、文档型、图数据库）
8. **服务粒度**的六个拆分器与四个整合器分别是什么？"golf ball / basketball / airliner" 这个比喻用来说明什么？
9. 四种**复用模式**（代码复制 / 共享库 / 共享服务 / sidecar + 服务网格）各自的权衡表？为什么说 sidecar 是**正交复用**？"不到一半团队使用就不值得放进 sidecar"这个阈值怎么来的？
10. **"Reuse is derived via abstraction but operationalized by slow rate of change"** 这句话怎么解释？早期的 SOA 在这一点上做错了什么？
11. 数据所有权的三种场景（单一 / 公共 / 联合）与四种解决技术（表拆分 / 数据域 / 委托 / 服务合并）分别是什么？委托技术的**主域优先**与**运维特性优先**怎么选？
12. **ACID 四性质**各是什么？分布式事务中它们**逐条**如何失效？**BASE** 三要素各是什么？
13. 三种**最终一致性模式**（后台同步 / 编排式请求驱动 / 基于事件）的机制与权衡表？后台同步为什么"破坏限界上下文"？
14. 四种**分布式数据访问模式**（服务间通信 / 列模式复制 / 复制缓存 / 数据域）各自的适用场景？三类延迟的量级（30–300 ms / 20–400 ms / 10–50 ms）？复制缓存的**500 MB 阈值**与**启动依赖**？
15. **编排（Orchestration）vs 协同（Choreography）**的判别特征是什么？各自的 4 个优点与 4 个缺点？为什么"工作流复杂度上升 → 对编排器的需要成正比上升"？
16. **语义耦合 vs 实现耦合**：为什么架构师"永远无法减少语义耦合，只能让它更糟"？分层单体 vs 模块化单体中的 "Catalog Checkout smeared across layers" 说明什么？
17. 八种 Saga 模式的**缩写解码**（s/a · a/e · o/c）与四维度评级？哪些用编排、哪些用协同？**Horror Story(aac)** 是怎么被"造"出来的？
18. **补偿更新 vs 状态管理**两条错误管理路线的权衡？工单完成的 Epic Saga 九步流程中，**副作用**与**补偿失败**两个问题分别是什么？
19. **严格契约 vs 松散契约**的权衡表？什么是**消费者驱动契约**（push → pull 反转）？**印记耦合**在"过度规定"与"工作流管理"两种场景下分别是反模式还是正解？
20. 分析型数据三阶段：**数据仓库**（transform-and-load）→ **数据湖**（load-and-transform）→ **数据网格**（去中心 + 领域所有权）。数据网格的**四原则**是什么？**DPQ** 有哪三种类型？为什么数据 sidecar 只能用 **Parallel Saga(aeo)** 或 **Anthology Saga(aec)**？
21. **三步权衡分析法**（找出纠缠维度 → 分析耦合点 → 评估权衡）？**MECE**、**out-of-context 陷阱**、**定性 vs 定量**、**避免传道**这四条技巧各解决什么问题？
22. 能说出全书出现过的 **13 份 ADR** 中至少 6 份的 Context / Decision / Consequences 要点吗？好的 ADR 为什么要写明"**什么情况下需重新审视**"？

---

## 相关笔记

> [!note] 主题双链（可直接点击跳转 / 反向链接）
> 本笔记涉及的核心概念：
> **架构量子** · **耦合** · **内聚** · **限界上下文** · **数据所有权** · **Saga** · **事件溯源** · **CQRS** · **分布式事务** · **最终一致性** · **可维护性** · **可测试性** · **可部署性** · **可伸缩性** · **性能** · **可用性** · **架构决策记录** · **适应度函数** · **数据网格**

> [!info] 延伸阅读（原书明确引用的外部资料）
> - Mark Richards、Neal Ford，《**Fundamentals of Software Architecture**》（O'Reilly）——附录 A 指向的前作
> - Chris Richardson，《**Microservices Patterns**》（Manning）+ 其网站的 "Saga Pattern" 部分
> - Gregor Hohpe，《**Starbucks Does Not Use Two-Phase Commit**》（著名随笔）
> - Zhamak Dehghani，《**Data Mesh**》（O'Reilly）
> - Scott J. Ambler & Pramod J. Sadalage，《**Refactoring Databases**》+ 配套网站（表拆分技术的出处）
> - Martin Fowler 博客，《**DataLake**》（2015）：https://martinfowler.com/bliki/DataLake.html
> - Alistair Cockburn 的**六边形架构**（Ports and Adaptors）——Sidecar 模式的思想源头
> - Mark Richards 等，《**Java Message Service, Second Edition**》（O'Reilly）——请求/回复队列与 correlation ID

> [!abstract] 一句话复盘
> 全书没有给出任何"最佳实践"，它给出的是一套**可复用的权衡分析动作**：把纠缠的维度找出来 → 建模耦合点 → 用矩阵评估 → 写成 ADR → 用适应度函数固化 → 定期复审。
> 记住 Logan 在尾声的那句话：**"it's not a disadvantage—it's an advantage."**







