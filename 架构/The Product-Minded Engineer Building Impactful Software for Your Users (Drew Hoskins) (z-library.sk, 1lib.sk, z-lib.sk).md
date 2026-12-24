---
title: "The Product-Minded Engineer: Building Impactful Software for Your Users"
source: "The Product-Minded Engineer Building Impactful Software for Your Users (Drew Hoskins) (z-library.sk, 1lib.sk, z-lib.sk).pdf"
author: "Drew Hoskins"
tags:
  - 软件工程
  - 产品思维
  - 交互设计
  - 产品架构
  - 架构
  - 复习笔记
date: 2026-12-17
type: review-note
pages: 271
status: 精读完成
rating: 核心必复习
source_chars: 560566
---

# The Product-Minded Engineer: Building Impactful Software for Your Users

> [!abstract] 全书主线
> Drew Hoskins（曾任职 Facebook、Stripe）把"产品思维"系统化为一整套工程师可操作的方法论。全书沿 **Double Diamond（Discover 发现 → Define 定义 → Develop 开发 → Deliver 交付）** 展开，核心主张：**工程师不该只做需求的执行者，而要用 scenario（场景）、persona（角色）、affordance（可供性）、signifier（意符）把"用户"系统地拉进每一个技术与产品决策**。
>
> - **Develop（Part I）**：用场景引导用户穿越产品（Discover/Understanding/Usage 三类场景）、用诊断思维处理错误与警告。
> - **Deliver（Part II）**：亲尝自家产品（dogfooding / 文档驱动 / friction log）、持续跟上用户（反馈渠道 / 产品指标）。
> - **Discover（Part III）**：理解目标受众（真实用户而非稻草人 / 客户发现访谈）、通过模拟发现产品（North Star Scenario → PRD → Use Case → 用户流 → JTBD）。
> - **Define（Part IV）**：交互设计（暴露哪些 affordance、如何示意）、产品架构（在延迟/可用性/一致性/扩展性等 NFR 间做以用户为中心的取舍）。
>
> 贯穿全书的元技能是 **structured empathy（结构化的同理心）**：既能像工程师一样权衡系统，又能像产品经理一样模拟用户。

> [!tip] 复习建议
> 这本书的价值不在概念名词，而在**可迁移的操作手法**：场景脚本怎么写、错误消息怎么改、访谈怎么问、North Star Scenario 怎么选、NFR 怎么用用户语言沟通。复习时重点看各章的 **before/after 代码与案例**、**对比表**和**检查清单**。第 9 章 Product Architecture 与"架构"主题最贴合，建议优先精读。

> [!info] 页码口径
> PDF 共 271 页，本笔记的 `（pXX）` 一律为 **PDF 物理页码**，与语料中的分页标记一致，可直接回查。原书印刷页码比 PDF 页码约小 22（如 PDF p237 = 印刷 p215）；Index 处给出换算说明。

> [!warning] 关于图表与案例
> 原书含多张图（Double Diamond、user journey、tree 图 9-1 路灯效应、图 9-2 Stripe 数据模型、图 9-3 瀑布图、各类界面截图等）。语料仅保留图注、无图像内容，故各图处插入的 `[!info] 建议复习原书图表` 均如实标注"语料仅含图注"，并用 1–2 句概括图的核心结论。案例中的数字（如 99.999% 可靠性、5 秒一请求、营销指标）均来自语料，部分为作者虚构示例，正文已说明。

---

> [!info] 全书结构速查（详细小节见下方正文，215 条目录逐级展开、零折叠）
> - 卷前 + 第 1 章 产品思维基础（场景三要素 Motivation/Persona/Simulation）
> - Part I Develop：第 2 章 引导用户 / 第 3 章 错误与警告
> - Part II Deliver：第 4 章 亲尝产品 / 第 5 章 跟上用户
> - Part III Discover：第 6 章 理解受众 / 第 7 章 通过模拟发现产品
> - Part IV Define：第 8 章 交互设计 / 第 9 章 产品架构 + Wrap-Up + Index

---

## 卷前内容

> [!abstract] 卷前主线
> 作者 Drew Hoskins 用「海獭是两栖生物」比喻工程师：我们站在**系统（海洋）与用户（空气与阳光）的边界**。本书不教算法与数据结构，而是补齐[[产品思维]]——理解用户、其动机与行为序列——并把[[Double Diamond]]四阶段作为全书导航框架。

> [!info] 建议复习原书图表：无（卷前为文字与版权页）
> 卷前目录页（p7–p12）只列出章节标题与页码，没有图示；唯一的关键图是 p16 的图 P-1，已在对应小节单独索引。

### Copyright（p6）

- 版权页信息：ISBN `978-1-098-17373-9`；Copyright © 2026 Drew Hoskins；O'Reilly Media 出版；First Edition（2025 年 11 月），首次发布 `2025-11-10`。
- 编辑名单（了解即可）：Acquisitions Editor Louise Corrigan、Development Editor Angela Rufino、Production Editor Ashley Stussy、Copyeditor Dwight Ramsey、Proofreader Rachel Rossi、Indexer Judith McConville、Cover Designer Susan Brown、Interior Designer David Futato。

一句话带过：版权、商标与免责声明，含「示例代码需自行遵守开源许可」的标准条款。

### Table of Contents（p7）

- 目录横跨 p7–p12（书内页码 v–x），列出 Preface 与 9 个章节，分为 4 个 Part：I Develop（Ch2–3）、II Deliver（Ch4–5）、III Discover（Ch6–7）、IV Define（Ch8–9），末为 Wrap-Up（p12 列出，书内页码 238）与 Index（书内页码 239）。
- 本片只覆盖 Preface（p13）与 Chapter 1（p23）。

> [!warning] 页码体系
> 目录中的数字（如「1. The Foundations of Product Thinking … 1」）是**书内页码**，PDF 对应页为 p23。本笔记统一用 PDF 页码 pXX，二者差 22 页（第 1 章书内 p1 = PDF p23）。

### Preface（p13）

- 开篇隐喻：封面上的北方海獭（Northern sea otter）会**用石头砸开贝壳**（使用工具）、结成「筏」（rafts）彼此握住爪子以免漂散（协作）；它是「liminal creature（边界生物）」，浮在空气与海洋的交界。
- 工程师同样是边界生物：**软件（数据库、协议、调用栈、容器）是海洋**，硬件是海底，而**用户是我们的氧气与阳光**——「我们借他们的光看得更远，且必须始终浮在水面上」。

#### Why This Book Exists（p13）

> [!note] 核心考点：两类思维的分工
> 作者把软件产品思考归结为两个主题，本书只补第二块。

| 维度 | [[系统思维]]（System thinking） | [[产品思维]]（Product thinking） |
|---|---|---|
| 关注对象 | 算法与数据结构、编程语言、分布式系统容错、固件内存约束 | 理解用户、其背景知识与需求、动作序列、群体动态 |
| 交付物 | 系统实现与设计 | 服务用户的[[信息架构]]与设计技巧 |
| 教育现状 | 大学 CS、编码训练营、工程文献的主战场 | 除偶尔的 HCI 选修课外，靠「渗透（osmosis）」缓慢习得 |
| 可替代性 | **最具差异化的技能**，PM/设计师/UX 研究员做不了 | PM/设计师**希望工程师多懂一点**；他们被多个产品摊薄，沟通对齐困难 |

- 为什么现在需要：软件工程曾是「边疆学科」，工具与语言难用到掌握本身就是全职工作；过去二十年开源生态、云计算、开发者工具资本的投入使开发技术剧变，**AI 编码助手与 agent 承担了大量琐事**，工程师得以把注意力转向产品思维。
- 本书定位：补充（supplement）而非替代既有工程教育——「不设计数据结构或算法，但可能**基于用户需求**去选择某一个」。

**学会后的收益（原文分两类）**

| 留在工程岗位 | 产品/工程混合角色 |
|---|---|
| 按影响力更好地排优先级 | 成为 product/engineering hybrid，同时优化工程与产品目标 |
| 与 PM、设计师更高效协作 | 成为有产品感的技术创始人（technical founder） |
| 做出更明智的工程决策 | 成为用用户结果驱动推理的 tech lead |
| 把同事当作抽象的「用户」，写出更有用、可维护的代码 | — |
| 每天醒来都更愿意服务产品的使用者 | — |

> [!tip] 记忆钩子
> 「系统思维是护城河，产品思维是放大器」——作者不是要工程师转行做 PM，而是强调靠**对用户需求的深度了解**来掌控产品命运，胜过解读 PM 那份「不谈任何边界情况、草草画就的需求文档」。

#### Who This Book Is For（p15）

- 读者画像：已掌握写代码与交付基础、渴望产生**更大且更持续影响力**的专业软件工程师；从入行一年到资深工程师都适用。
- 服务对象的普适性：用户可以是同事、开源社区成员、付费客户；可以是消费者、专业人士或其他开发者。
- 案例范围：从 UI 到开发者平台到基础设施——**作者认为它们全都是产品**。「哪怕一个普通函数也是一个微型产品，通过接口与用户沟通并满足其需求。」
- 反直觉结论：基础设施工程师也在造产品，其最直接的目标用户通常是**其他工程师**，以及这些工程师所服务的最终用户；而基础设施团队往往**没有 PM 与设计师**，这反而让「用例意识（use case awareness）」等产品技能对成功更关键。

> [!warning] 易错认知
> 「我不是做用户产品的，所以不需要产品思维」是本书明确反对的。库、内部应用、SDK、基础设施都算产品，只是用户换成了开发者。

#### Structure of the Book（p15）

- 第 1 章是**前置基础（prerequisite）**，其余章节可按兴趣或时间任意顺序阅读；作者仍推荐按他排列的顺序读。
- 其余 8 章分为 4 个 Part，主题对应「double diamond」软件产品生命周期的四个阶段。

##### The Double Diamond Process Model（p15）

> [!info] 建议复习原书图表：第 16 页 - 图 P-1（The British Design Council's depiction of the Double Diamond process model）
> 核心结论：四阶段被画成沿**两个菱形**行进的箭头——[[发现阶段]]Discover 与[[开发阶段]]Develop 是**发散**（探索多条线索），[[定义阶段]]Define 与[[交付阶段]]Deliver 是**收敛**（把线索织成紧密的产品）。

| 阶段 | 原文定义 | 思维方向 | 关键动作 |
|---|---|---|---|
| **Discover** [[发现阶段]] | Determine who we're serving and the problems they need solved | 发散：`investigation, creativity, exploration` | 确定服务对象与待解问题 |
| **Define** [[定义阶段]] | Architect a product that will solve those problems | 收敛：`winnowing down our options into a focused plan` | 把选项筛成一个聚焦计划 |
| **Develop** [[开发阶段]] | Choose and flesh out an implementation | 发散：搜索最佳实现并打磨高层产品 | 选择并充实实现方案 |
| **Deliver** [[交付阶段]] | Build it, validate, get it out to customers, collect feedback | 收敛：构建、验证、投放、回收反馈 | 上线并收集反馈 |

> [!note] 模型的两个「反教科书」用法
> 1. **不是线性流程**：`Cycles nest within cycles`——下钻到子特性时会学到新东西并回溯，不存在干净利落的顺序推进。
> 2. **用来对齐「相位」**：同事在你只想交付时不断抛出创意、或有人掐掉你的好点子，可能只是你们**心理上处于不同阶段**。先确认彼此在 Discover 还是 Develop，再判断对错。
>
> 资深的产品型工程师要**贯穿全部四阶段**塑造产品命运：别直接跳到解决方案，也别在功能第一个版本上线时就以为结束了。

> [!warning] 语料实际情况
> 语料中只保留了图注「Figure P-1. The British Design Council's depiction of the Double Diamond process model」，**没有图像本身**。上表的发散/收敛结论来自图注后的正文（p16）而非看图所得。

##### The Parts（p17）

- 全书各部分**大致覆盖 Double Diamond 四阶段，但旋转了起点**——从产品周期的中途开始。

| 阅读顺序 | Part | 对应阶段 | 作者理由 |
|---|---|---|---|
| 1 | Part I | Develop + Deliver | 各层级工程师都常经历，门槛较低 |
| 2 | Part II | Deliver（续） | — |
| 3 | Part III | Discover | 通常是资深及以上人员的领域，决策更早做、更需要上下文 |
| 4 | Part IV | Define | 同上，材料更难 |

> [!tip] 若坚持按阶段顺序（Discover→Define→Develop→Deliver）读，完全可以，但要明白这是「先啃硬骨头」。

##### The Chapters（p17）

| 章节 | 主题与产出 |
|---|---|
| Ch1（p23） | 引入全书反复使用的 [[Persona]] 与 [[Scenario]] 核心概念，附带一点用户心理学 |
| Part I / Ch2 *Guiding Users Through Your Product*（p23 书内） | 沟通性、直觉性的产品表面；通过有效命名与审慎揭示的层级设计，帮用户发现、理解、使用产品 |
| Part I / Ch3 *Errors and Warnings* | 写可执行的错误信息；架构代码使错误 programmable 且有用 |
| Part II / Ch4 *Experiencing Your Own Product* | 最有效的[[狗粮]]方式：写文档、[[场景测试]]、[[摩擦日志]]（friction logs） |
| Part II / Ch5 *Keeping Up with Users* | 「design for change」；基于[[用户反馈]]与指标迭代走向成功 |
| Part III / Ch6 *Understanding Your Target Audience* | 接触客户、弄清他们想要什么，并把理解传遍团队 |
| Part III / Ch7 *Discovering Your Product Through Simulation* | 把用户场景转为产品需求与排好优先级的计划（[[场景驱动设计]]） |
| Part IV / Ch8 *Interaction Design* | 特性设计细节：让产品只被用于预期用途，不被用于不安全用途 |
| Part IV / Ch9 *Product Architecture* | 把产品思维用于吞吐、数据一致性、延迟等系统关切 |

#### Content Notes（p18）

| 约定 | 具体内容 |
|---|---|
| 代码语言 | 选 **Python**：常见且相对易读；偶尔解释不熟悉的语法 |
| 练习 | 每章末尾有发人深省的练习 + 参考答案；作者强调「Please do them! 产品思维需要练习」 |
| 案例来源 | 作者任职过 Microsoft、Facebook、Stripe、Temporal；举例是为一手细节的准确性，**不是为公司背书** |
| 已知偏向 | 作者职业生涯多为开发者产品，虽力求普适，**仍可能偏向服务技术用户而非消费者的技巧** |

#### Conventions Used in This Book（p19）

| 排版 | 含义 |
|---|---|
| *Italic* 斜体 | 新术语、URL、邮箱地址 |
| Constant width 等宽 | 程序清单；正文中的变量名、函数名、数据库、数据类型、环境变量、语句、关键字 |
| 💡 图标 | tip / suggestion |
| ℹ️ 图标 | general note |
| ⚠️ 图标 | warning / caution |

#### O'Reilly Online Learning（p19）

一句话带过：O'Reilly Media 40 余年提供技术与商业培训，平台聚合 200+ 出版商的现金课程、学习路径、交互编码环境与文本/视频。网址 `https://oreilly.com`。

#### How to Contact Us（p20）

一句话带过：出版社地址 O'Reilly Media, Inc., 141 Stony Circle, Suite 195, Santa Rosa, CA 95401；电话 800-889-8969（美/加）、707-827-7019（国际）、传真 707-829-0104；`support@oreilly.com`；本书勘误页 `https://oreil.ly/the-product-minded-engineer-1e`。

> [!warning] 数字易混
> p6 版权页的 `800-998-9938` 是**企业/机构销售**电话，p20 的 `800-889-8969` 是**读者客服**电话，两者并非矛盾。

#### Acknowledgments（p20）

- Alpha readers（读了完整初稿并给出极佳反馈）：Carmen Krol、Peter Schuller。
- Beta readers（通读完整 beta 版并坦诚相告）：Kimberly Hou、Scott Storkel、Chelsea Troy。
- 其他贡献者：Adam Hupp、Ben Lavender、Paul Nordstrom、Jason Rosenfeld、Jeff Schoner、Venkat Subramaniam、Mark Wong。
- 特别致谢：Anthropic 与 Claude（研究搭档）、Louise Corrigan（建议他写这个主题）、编辑 Angela Rufino； Joshua Bloch、Don Norman、Steven Clarke（引他上产品思维之路）；Charles Zedlewski（劝他试试产品管理）；Gergely Orosz（博客 *The Product-Minded Software Engineer*）；Patrick Collison（引荐 O'Reilly）；Peter Dimov（教他拥抱 product-minded engineer 的使命）。

---

## 第 1 章 The Foundations of Product Thinking（p23）

> [!abstract] 本章主线
> **Chapter 1. The Foundations of Product Thinking（p23）**。如果[[产品思维]]有一个「核心原语（core primitive）」，那就是 [[Scenario]]——「一个为产品设计而结构化的用户故事」。本章用 Tea++ 案例对比「不用场景的 Bob」与「用场景的 Alice」，然后拆解场景的两大组成：**角色（[[Persona]] + [[动机]]）** 与 **情节（[[Simulation]]）**。

- 题记（A Tribe Called Quest）：`Here we go yo, here we go yo / So what, so what, so what's the scenario?`
- 开篇密码场景（Darla，p23）：退休婴儿潮一代，45 岁开始用电脑；在local tea shop 注册在线下单账号，用**女儿生日 + 儿子名字**作密码；约有 **30 个在线账号**，大多数共用同一密码，因为「被建议不要把密码写下来」。茶店发生[[数据泄露]]，她与银行共用的密码外泄，暗网上有人买走她的登录信息并可能取走钱。
- 关键结论：这个噩梦场景凸显的是**密码的问题，但不是产品本身的问题**——只盯着注册界面、加密协议、安全存储永远发现不了它；「通过写一个包含可预测的人性弱点的完整故事，安全问题变得显而易见」。

> [!info] 建议复习原书图表：第 23 页 - 开篇「密码场景」文字框
> 一句话概括：场景的价值在于把**可预测的人性弱点**（复用密码、记不住、被建议别写下）写进故事，从而暴露单看界面与协议看不见的系统性风险。

### Case Study（p24）

**Tea++ 案例背景（问题-尝试-结果-教训总表）**

| 维度 | 内容 |
|---|---|
| **问题** | 300 家门店的咖啡连锁，扩张过快、勉强维持；目标是在**极简预算**下找到快速提升订单、避免关店的办法 |
| **用户声音** | 移动 App 的 feedback widget 中，用户反复要求「favorites（收藏）」以便记住偏好、加快下单；软件团队认为这是提升订单的「简单办法」 |
| **第一次尝试** | Bob 按反馈直接设计收藏页 + 数据库表，跳过 Discover 阶段；为省钱砍掉 Heart 按钮与首页位置 |
| **结果** | 无重大 bug，但仅 **6% 活跃用户**使用收藏，**订单仅增长 0.3%** |
| **第二次尝试** | Alice 用场景重新定义问题，交付 Heart 按钮 + 收藏门店 + 首页「order now」按钮 A/B 测试 |
| **结果** | 转化率提升 **3.8%**；移动订单占 Tea++ 营收一半，足以显著影响利润 |
| **教训** | 难点是**产品决策**及其与实现约束的相互作用，不是数据库 schema；场景能把团队注意力从实现细节拉回用户真实旅程 |

> [!warning] 指标别混淆
> Bob 的 **orders +0.3%**（订单量）与 Alice 的 **conversion +3.8%**（转化率）是不同口径的指标，不可直接相减当作「改进了 3.5 个百分点」。原文分别记录于 p25 与 p26。

### The First Attempt, with No Scenarios（p24）

- Bob：移动端工程师，**工作中不用用户场景**。
- 他看到的反馈（原文要点）：咖啡客厌倦每次下单都要**重新指定定制项（respecifying customizations）**；不喜欢在**最近订单**里翻找；想要的那件商品常被埋在**含多个商品的订单**里，拆出来很麻烦。
- 他的 mock（图 1-1）：在 App 底部加一个 **Favorites 菜单项** + 新页面列出收藏，右上角一个 **+ 按钮**用于新增。

> [!info] 建议复习原书图表：第 24 页 - 图 1-1（Bob shows his proposed mobile app changes. New elements are shaded.）
> 一句话概括：Bob 的方案是「新增入口 + 新页面 + 加号」，把收藏做成与现有购物车的简单串联；核心结论是**他的设计完全由现有 App 结构与实现成本驱动，而非由用户场景驱动**。

> [!warning] 语料实际情况
> 语料中只有图注 `Figure 1-1. Bob shows his proposed mobile app changes. New elements are shaded.`，**没有图像**；上述要点来自图注前后正文。

**实现方案细节（p25）**

- 易用实现：收藏列表复用现有 menu widgets；点击 Order 后直接进入既有购物车体验。
- 新表 `favorite_items` 按最近购买排序，并以 recency 建索引以便快速查询：

```sql
Table: favorite_items
- created_time : timestamp
- updated_time : timestamp (Index)
- item_id : long
- milk_customization: varchar
- sweetness_customization: varchar
- special_instructions: varchar
```

- 他想用收藏**替换首页的新品广告**，但「New Products」团队否决——他们需要位置推广季节特饮；Bob 勉强删掉。
- 评审会上大家都喜欢，尤其因为**便宜**。有人提议像 Starbucks App 那样在最近订单和购物车加「heart」按钮；Bob 反驳说这会让**实现时间翻倍**（要在多个页面加新的数据库查询），团队同意砍掉，方案照原样上线。

#### Meh Results（p25）

- 几周后数据：好消息是无重大 bug；坏消息是**仅 6% 活跃用户使用收藏，订单只增长 0.3%**。
- Tea++ 的 App 埋点完善，Bob 深挖发现：很少有人点进 Favorites，点进去的人**大多数立即离开**；收藏为空的人**绝大多数选择离开而不是点 + 按钮**。
- 他回头想起 heart 按钮，找 Carlos 提议以提高转化；但团队优先级已转向**月度订阅**，短期没时间。大家为关店风险焦虑，Carlos 显得不耐烦；Bob 愤怒离开，觉得自己「不被允许完成自己的产品」。

> [!note] 反向信号
> 「收藏为空 → 直接离开」说明**入口曝光了但价值没建立**：用户不知道该往里放什么，也不知道放了有什么用。这正是后面 Alice 用「before story」揭示的摩擦。

#### What Went Wrong?（p26）

**Bob 做对了的事（原文明确肯定）**

1. 听了用户反馈；2. 跟踪了一个指标；3. 收集并研究用户交互数据；4. 砍范围；5. 做出了高效、可达成、稳定的设计。

**但提案本身弱在哪里**

| 层面 | 问题 |
|---|---|
| 关键缺失 | **跳过了 [[发现阶段]]Discover**（前言四阶段之首），直接跳到数据库设计 |
| 表述错位 | 把项目中最难的部分（产品决策及其与实现约束的交互）**包装成好像实现细节才是最重要的** |
| 运气因素 | 「他没那么幸运，没有一个能看出问题的队友」——暗示需要有人用[[Scenario]]提供不同视角 |
| 评审提问 | 评审会上被问到的问题有意思，但**不是最根本的问题** |

> [!warning] 反直觉
> 「听反馈 + 看数据 + 控范围 + 稳上线」这套标准工程美德**不足以**做出好产品决策。真正的问题是「我们该解决什么问题」，而不是「怎么把这个功能做便宜」。

### A Second Attempt with Scenarios（p26）

- 时间线：六个月后，Bob 仍在做订阅；**Alice（更资深的工程师）**被请来实现 Bob 后悔没做的 Starbucks 式 Heart 按钮。
- 她不止步于此，做了三件事：

| # | Alice 的动作 | 与 Bob 的差异 |
|---|---|---|
| 1 | Heart 按钮（收藏饮品） | Bob 曾提出但被自己以「时间翻倍」为由砍掉 |
| 2 | **收藏门店（favorite stores）**概念：常去某店的用户可在结账流程中跳过几次点击 | Bob 被要求只关注「收藏饮品」，**从未考虑** |
| 3 | A/B 测试：把首页新品推广换成**巨大的「order now」按钮**，并露出第三个按钮的顶部暗示可滚动（图 1-2） | 与 Bob 想过的方案相似，但 Bob **没能说服产品营销团队让出屏幕位置** |

- 结果：随时间的实验表明这些改动**合计把转化率提升 3.8%**。由于移动订单占 Tea++ 营收**一半**，这对利润影响巨大。拿着数据，Alice 说服市场部把新品广告下移到两个收藏项之下，并把测试全量 roll out。
- Bob 的困惑：他没参与她的规划，想知道 Alice 怎么会有这么好的直觉，又怎么说服别人让她做。

> [!info] 建议复习原书图表：第 27 页 - 图 1-2（Alice mocks up a scrollable quick-ordering screen with "order now" buttons）
> 一句话概括：把首页从「新品广告优先」改成「可滚动的快速下单按钮 + 第三按钮露头提示」，核心结论是**用 A/B 数据换来了营销团队原先不肯让出的屏幕资源**。

> [!warning] 语料实际情况
> 语料中只有图注 `Figure 1-2. Alice mocks up a scrollable quick-ordering screen with "order now" buttons`，**没有图像**；细节来自 p26 正文与图注。

### Scenarios as Stories That Inspire（p27）

> [!note] 场景用途 1：**沟通与激励（communicate and inspire）**
> 在[[发现阶段]]，探索各种可能的故事线是必要的；场景可以先树立一个「高标杆」，即使当下实现不了。

**Alice 给 Bob 的「梦境」场景（voice order）**

```text
Eliana is a busy professional who gets a chai latte with soy milk every
morning on her commute. One morning, she forgets to enter the order before
she goes. While she's driving, she presses the voice assistant button on her
car's steering wheel and says, "Order my usual from Tea++." Her voice
assistant, Siri, replies, asking her to confirm the amount and location,
and she agrees.
```

- Bob 的反应：「Okay…But that's not what you built?」
- Alice 的解释：
  - Carlos 觉得太贵做不了——「他大概是对的」；但她想**set a high bar to show the potential**。
  - 她要的是一个**常见**的故事，在其中收藏流程不只是「方便（convenient）」，而是**决定用户能不能喝到茶**的差别。
  - 「There's value in a dream.」收藏饮品与收藏门店会让将来真做语音命令时**更容易实现**。

> [!tip] 复习要点
> 「激励型场景」不要求当下可实现；它用于对齐「我们要达到的用户体验高度」，并提前为未来功能铺路。

### Scenarios That Capture User Interviews（p28）

> [!note] 场景用途 2：**捕捉用户访谈**
> 场景可以是用户告诉你的内容的**虚构合成体（fictional composites）**，用来简洁地传达常见情境。

- Bob 的反驳：「我也能编一个让自己的版本好看的故事。开车下单真有那么重要吗？」
- Alice 的回答：
  - 「我有点希望有位置追踪数据来搞清楚」——承认缺数据。
  - 「主要是我**访谈了十几个朋友和熟人**，用**silly level of detail（极其详细）**追问他们的咖啡下单体验。通勤确实被反复提到。」
  - Eliana 是「忙碌、容易分心（scatter-brained）、早晨兵荒马乱的人」的替身（stand-in）。
- 作者指向 [[用户访谈]] / [[客户发现访谈]]：第 6 章详述。

> [!note] 硬数字
> 访谈规模：**a dozen（十几位）**朋友与熟人；方法：细节到「silly level」的深挖。这就是 Eliana 这个 [[Persona]] 的现实依据，而非凭空捏造。

### Scenarios That Highlight Product Gaps（p28）

> [!note] 场景用途 3：**暴露产品缺口（missing feature）**——用「before story」展示缺失功能造成的代价。

**Alice 的「before story」（驾驶下单）**

```text
Eliana is a busy professional who gets a chai latte with soy milk every
morning on her commute. One morning, she forgets to enter the order before
she goes. While she's driving, she comes to a stop sign and opens the Tea++
app, then clicks on Favorites. She finds her latte at the top of the list
and clicks "Order now." A car behind her honks, so she moves forward and
focuses on driving. But she needs some caffeine, so when she gets to the
freeway on-ramp, she pulls over to the shoulder. On the shopping cart page,
she selects "Order and Pay." This page asks her to choose a location. Once
the map loads, she jabs her finger at the Main St. pin and clicks OK, which
routes her to the payment screen where she uses Apple Pay to complete the
transaction. She puts her phone down, checks for oncoming cars, and merges
back onto the on-ramp.
```

- Bob：「这解释了为什么你做了 Favorite Locations。有人提过这个需求吗？」
- Alice：「**有一位用户**问过为什么每次都要选门店。而当我自己**想象在车里**一步步走一遍时，我意识到 **Heart 按钮未必是最重要的东西**。」

> [!warning] 关键反转
> 用户反馈只说了「收藏饮品」，但场景模拟发现真正的**致命摩擦是每次都要选门店**。这是「用户提的需求 ≠ 用户真正的问题」的经典例证。

### Scenarios That Highlight a Frictionful Experience（p29）

> [!note] 场景用途 4：**展示现有产品的摩擦（frictionful experience）**——用一则小闹剧（a little farce）呈现痛苦。

**Alice 的摩擦场景（乳糖不耐的新客）**

```text
Eliana is a lactose-intolerant, new Tea++ customer who remembers liking the
drink she ordered previously. Intending to reorder, she sees the Faves menu,
but she has never put anything in it. She sees the + button but can't remember
the drink name or her customizations, so she clicks into Recent Orders and
notices it was called the Tiger Chai Latte, which she customized with soy
milk. She had also ordered a pastry, but she doesn't want that this time.
Annoyingly, Reorder tries to foist that upon her, and she sees no way to
select out the latte. She exits and goes into the usual ordering flow. When
she gets through her customizations and orders, she looks for a Favorites
button at the end, but she doesn't find it. Well, at least her latte is on
the way—maybe another time.
```

- Bob 退缩：「这就是为什么我想做 Heart 按钮。」
- Alice 坦白：她**最初是想让 Carlos 让 Bob 去做这个按钮**，于是把这个故事发给他。**三周后**他让她研究此事，但要求先找「其他低垂的果实（low-hanging fruit）」——于是她才发现了收藏门店与替换广告。
- 作者指向第 5 章：[[用户反馈]]可被转成这类故事，以及直接引用用户原话。

> [!tip] 因果链要记住
> Heart 按钮的故事**间接来自用户反馈**，但它真正的作用是「撬动 Carlos 授权」，最终引出的是另外两个更大的改进。场景是**说服工具**，不只是设计文档。

### Scenarios That Validate the Feature You're Planning to Build（p29）

> [!note] 场景用途 5：**验证拟建特性**——模拟用户将如何与正在设计的产品互动，是作者见到**最频繁**的用途。

**Alice 的 after story（三特性协同）**

```text
Eliana is a newish Tea++ customer who remembers liking the drink she ordered
before. Intending to reorder, she clicks into Recent Orders and notices it
was called Tiger Chai Latte. She clicks the heart next to it. This reroutes
her to the Favorites menu, which lists it at the top, and she clicks the
"Order now" button next to the item. She is presented with a location selector
which defaults to Main St., her previous store. She clicks that and uses
Apple Pay to complete the transaction. Because she has been to the same store
twice, a pop-up appears asking her if she wants to make the Main St. store her
favorite. She clicks Yes.
```

**续（p30）**

```text
The next time she's thirsty, she pops open the app, and there at the top,
above the seasonal specials, is "Tiger Chai Latte from Main St." She clicks
it and goes straight to the payment screen.
```

- Alice：「This story was one of my **north stars**」——它给了她**确信（conviction）**，相信自己在建/推动对的东西，也帮助 Carlos buy in。
- 这类指导产品设计的场景称为 [[北极星场景]]（north star scenarios），第 7 章详述。

> [!note] 场景的「跨会话」结构
> 这段 after story 特意写了**两次访问**：第一次形成收藏（heart → 收藏门店弹窗 → Yes），第二次直接一键下单。它验证的不只是单个按钮，而是**特性之间的联动与复访价值**。

### Scenarios as Tests（p30）

> [!note] 场景用途 6：**作为测试**
> Alice 写自动化测试时写了「[[场景测试]]（scenario tests）」：不只验证单个 App 页面，还**确保页面之间正确衔接**，使用户能完成常见流程。第 4 章详述。

> [!tip] 与 Bob 的差别
> Bob 也做测试，但关注的是实现与稳定性；Alice 的测试直接以「用户能否走通完整流程」为断言对象。

### Searching for the Key Answers（p30）

**Alice 的场景把团队的注意力聚焦到四个真正重要的问题上**

1. 我们能做语音助手吗？（Could they build a voice assistant?）
2. 通勤前/通勤中下单有多常见？（How common is ordering before or during a commute?）
3. 收藏功能对用户真的好用吗？（Is the favorites feature working well for users?）
4. 下单流程里还有什么在制造摩擦？（What else is causing friction in the ordering flow?）

- 这些是「productive questions（有产出的问题）」，帮助团队**收窄范围并排优先级**。
- 双重效果：她既「让我对现有 App 感到不满」，又「树立了一个易用性的高标杆」；团队可以用最终方案**离标杆有多近**来衡量成果。
- 结果：她借此**凸显了三个最重要的修复项**（Heart 按钮、收藏门店、首页快速下单）。

> [!abstract] 对比：Bob 问的问题 vs Alice 问的问题
> Bob 评审时被问的是「数据库索引怎么建」「heart 按钮要多加几个 query」；Alice 问的是「用户到底在什么时候、什么状态下下单」「哪里在制造摩擦」。**后者才是产品决策层的问题。**

### So, What's the Scenario?（p30）

- 定义：[[Scenario]] 是「一个为**激发对产品的批判性思考**而设计的用户故事（a user story designed to elicit critical thinking about a product）」。
- 两大组成：

| 部分 | 英文 | 内涵 |
|---|---|---|
| **角色** | Character | = [[Persona]]（背景信息，含其所具备的技能与官能 skills and faculties）+ [[动机]]（在使用瞬间想从产品得到什么） |
| **情节** | Simulation | 角色发现并导航产品/特性以解决问题的**动作模拟** |

- 示例片段（Alice 的北极星场景前半）：Eliana 是 newish Tea++ 客户，记得之前喜欢喝的那杯；点进 Recent Orders，看到 Tiger Chai Latte 旁的 heart 并点击 → 跳转 Favorites 菜单并列在顶部 → 点「Order now」。

> [!tip] 自检
> 读任意场景时先问：**她为什么这么做（动机）？她是什么样的人（persona）？她具体点了什么、看到了什么（simulation）？** 三项缺一，场景就会退化。

#### A Motivation（p31）

> [!note] 第一原则：理解用户**先要理解他们想要什么**。

- 文学类比：角色的欲望推动故事；音乐剧常用开场「**"I Want" song**」确立动机——《绿野仙踪》是 Dorothy 的 *Somewhere over the Rainbow*，《汉密尔顿》是 Alexander Hamilton 的 *My Shot*。
- 动机写得差，我们会抱怨角色「不会这么做（don't do what they *would* do）」。
- 场景用户也需要动机：它让我们在产品按预期工作或受阻时感到**张力与释放**，并用于检验动作是否**pass the smell test**；涉及金钱时要判断「他们是否有足够动机购买」。

**去掉动机的对照实验（p31）**

```text
Eliana is a newish Tea++ customer <snip>. She clicks into Recent Orders,
notices the heart next to the Tiger Chai Latte and clicks it. This reroutes
her to the Favorites menu, which lists it at the top, and she clicks the
"Order now" button next to the item.
```

| 缺失动机时的疑问 | 补上后的效果 |
|---|---|
| Eliana 真的会做这些动作吗？不知道 | 看到她的心理状态「记不太清名字、但记得好喝」，就懂了她为何去 Recent Orders |
| 为什么偏偏进 Recent Orders 而不是 Favorites？ | — |
| 她是一开始就想收藏，还「魔法般」猜到 Recent Orders 能收藏？ | — |
| 作者 Alice 是不是在当**木偶师（puppeteer）**操控 Eliana 来证明自己的观点？ | — |
| 这个特性到底可不可发现（discoverable）？ | — |

**Authoring a motivation（撰写动机，p32）**

- 规则：动机必须**足以驱动角色去用你的特性**；产品越粗糙，用户需要的动机越强烈。
- Alice 可用于批评现有设计的 before story：

```text
Eliana is a lactose intolerant, newish Tea++ customer who remembers liking the
drink she ordered before. Intending to reorder, she clicks into Recent Orders
and notices it was called the Tiger Chai Latte. She has a little extra time
and knows herself well enough to know she's obsessive once she likes
something, so she heads to the Favorites menu, clicks the + button, and then
searches for "tiger," clicks the search result, replays her customizations—
with soy milk, medium—then clicks OK. Then she clicks "Order now."
```

- 结论：这凸显当前收藏系统**只有勤奋、狂热的客户才会用**，而 Tea++ 的目标是**降低下单所需的动机强度**。「强迫自己写出贯穿动作的用户动机，能暴露糟糕的产品设计。」

> [!warning] 头号陷阱：[[稻草人]]动机（straw man）
> 别写「<某人> 想用 <我的酷特性>」这种**没解释底层需求**的动机。「Eliana wants to look at her recent orders」不是目标，只是**手段（means to an end）**——那目的是什么？
> straw man argument 指**把对方并不持有的信念强加给对方**以服务自身立场（常见于政治）；straw man user 则是被安排做出**不合理动作**、只为了让我们的产品显得成功的人物。**避免为场景角色造稻草人。**

**Root cause analysis（根本原因分析，p33）**

- 动机弱时**向角色深处找**：即 [[根本原因分析]]（RCA）。根因就是用户采取某动作的「why / so that」。
- 例：Eliana 记得自己曾喜欢某杯饮料 —— 根因是**她是回头客（repeat customer）**。一旦写成「回头客」，就已触及角色背景（persona）。
- 不确定就去找用户、本地 PM 或 tech lead 聊。

#### A Persona（p33）

> [!note] 第二原则：**并非所有用户都是同一块料（not all users are cut from the same cloth）**。不同的背景与经历决定他们想要什么。

- [[Persona]] = 角色背景；是**快速建立对目标受众同理心**的关键工具，可用于团队沟通与达成一致、凸显用户群之间的**对比（contrasts）**。
- 通常以**人口统计特征（demographic）**为锚点。
- Tea++ 的核心受众：**通勤专业人士（commuting professionals）**——由此可推门店沿道路、靠近火车站，且饮品走高价优质路线。
- Persona 自带一组 **means（手段/禀赋）**：技能、知识、倾向（skills, knowledge, proclivities），并可被场景收窄（如「新用户」）。
- Alice 北极星场景里的 Eliana：**早期回头客、但尚未形成习惯（early repeat customer who is not yet habitual）** → 可假定她**不精通菜单与下单流程**。

**去掉 persona 的对照（p33–34）**

```text
Eliana <snip> remembers she liked the drink she ordered before. Intending to
reorder, she clicks into Recent Orders, notices the heart next to the Tiger
Chai Latte and clicks it…
```

- 问题：缺少「means」的提示，难以判断这个场景是否与**商业战略相关**——Eliana 是 Tea++ 该在意的人吗？只有框定为「可能成为、也可能不成为**习惯性客户**的用户」，价值才显现。
- Persona 还帮我们识别**这个特性不适合谁**：Favorites 对**首次下单**的用户几乎无用，因此不能作为新客获取策略的一部分；若门店是为**一次性游客**设计的，也不该优先做。

**Authoring personas（撰写角色，p34）**

1. 团队先就一个或多个**目标受众（target audiences）**达成一致——即 App 将被谁使用、可能向谁营销；场景中的 persona 必须在目标受众之内（第 6 章详述[[目标受众]]）。
2. 让 persona **多面化（multifaceted）**，捕捉技能、知识与动机。

| 常见切面（facet） | 原文例证 |
|---|---|
| 在「产品漏斗」哪个位置 | 网站把注册做得醒目、却把登录藏起来——因为老用户不需要被同等「哄着」 |
| 休闲用户 vs 超级用户 | 若超级用户占 **10%**，特性解决人人都有但难用的痛点，那对其他 **90%** 太难发现/懒得用，等于只解决了 10% 的人 |
| 市场双边 | 司机与乘客、免费用户与广告买家——需求差异极大，不能当成一团不分的用户 |
| 不同语言的开发者 | SDK 同时服务 Python 写的 ML 数据管道与 Go 写的控制面，两种人的细节应分别刻画 |

- Eliana 的完整标注：**「commuting professional / new user」**。第 6 章深入[[Persona]]与团队优先级、设计思维的整合。

**Determining a persona's means（确定角色禀赋，p35）**

- Persona 特有的「power」：**忙碌专业人士**有额外可支出的钱、懂电脑，但**缺时间**；**固定收入的退休者**正相反。
- 几乎普适的人类属性（作者「指控你也具有」）：

| 类别 | 具体表现 |
|---|---|
| 尽量少占用脑容量 | 不懂实现、读不出作者的心；能不读文档就不读，宁愿从产品本身推断；除了一两个心爱的例外，不会**巡视全部功能**，只想快速找到当前任务的工具 |
| 多任务、易分心 | 希望能以小的「work steps」取得进展，并被提醒回来完成未竟之事 |
| 走最短路径 | 想快速完成，除非有明确回报，否则不会做额外工作 |
| 规避风险 | 不想到了店里发现茶单没被履行，或误了火车 |
| 会忘事 | 几个月后回来时需要**冗余线索或提醒** |

- 反面教材（跳过「健忘」与「忙碌」的 before story）：Eliana 记得喜欢 Tiger Chai Latte 且知道自己会再点几次 → 直接去 Favorites、+、搜「tiger」、重放定制（soy milk, medium）、OK、Order now。这种故事会导致产品「因用户莫名其妙地反感而达不到预期采用率」。

> [!note] 两个记忆钩子：shoe-shift 与 selective amnesia（p36）
> - **shoe-shift（鞋移）**：把自己放进用户的鞋里，想「我知道什么、我会怎么表现」。
> - **selective amnesia（选择性失忆）**：主动**丢失你在开发该产品时获得的知识**。做法是随时检测自己是否调用了「forbidden knowledge（禁忌知识）」，一旦调用就当作不知道继续推理。
> - Alice 的实例：她写用户故事时**「忘记」收藏门店的概念**，所以当检测到某人是该店回头客时，才用弹窗询问是否设为收藏门店。
> - 作者强调这不是只靠新用户测试——并非每个决策都有完整数据；此法在第 4 章写[[摩擦日志]]时还会用到。

- **Character summary（角色小结，p36）**：场景的角色 = [[Persona]]（带回广泛的**目标**与**禀赋**）+ 使用该产品的[[动机]]。

#### A Simulation（p36）

> [!note] 定义：**模拟（Simulation）就是场景的「情节」**——带着角色**详细走完完成任务所需的所有动作**，目的是把设计者的注意力引到会影响[[用户体验]]的重要细节上。

| 类型 | 类比/特征 |
|---|---|
| 好的模拟 | 像**优雅的数学证明**：每一步都被证明合理、且从前一步逻辑推出；它**挑战设计而非迎合设计** |
| 坏的模拟 | 敷衍带过（handwaves）或**自利（self-serving）**——只挑好的部分展示 |

- 教育现状：多数学校与训练营不教用户模拟；敏捷方法强调场景（称之为 user stories），但**很少关注 simulation 这一面**。
- 资深工程师的口头禅「what if X happens?」「what if the user was Y?」本质上就是在做**心智模拟**，只是没写成正式场景。
- 另一类工程师是高度训练的**模式匹配者（pattern-matchers）**：看到类似过去问题的解法就调取——如 Bob 的同事想起 Starbucks 有 Heart 按钮。作者主张「用场景模拟**给你的内在模式匹配器充能**」，把注意力聚焦到最需要的地方。

**Alice 最完整的北极星场景（p37）：同时凸显三个特性**

```text
Eliana is a newish Tea++ customer who remembers liking the drink she ordered
before. Intending to reorder, she clicks into Recent Orders and notices it
was called Tiger Chai Latte. She clicks the heart next to it. This reroutes
her to the Favorites menu, which lists it at the top, and she clicks the
"Order now" button next to the item. She is presented with a location selector
which defaults to Main St., her previous store. She clicks that and uses
Apple Pay to complete the transaction. Because she has been to the same store
twice, a pop-up appears asking her if she wants to make the Main St. store her
favorite. She clicks Yes.

The next time she's thirsty, she pops open the app, and there at the top,
above the seasonal specials, is "Tiger Chai Latte from Main St." She clicks
it and goes straight to the payment screen.
```

- 覆盖的特性与交互：**Recent orders、Favoriting、Ordering、Location selection、Location favoriting、payment flow、home screen**（共 7 处）。
- 作者本人的批判：还会想「订单流程呢？**小费（tipping）**呢？系统是否该记住用户的小费金额偏好以减少点击、并为未来语音命令做准备？」Alice 没写到——作者直到**编辑时加入 Apple Pay 这个情节点**才注意到。
- 后续：细化设计时会把这些高层步骤扩展成更详细的 [[用户旅程]]/user flows 与原型图，即 **storyboard**；第 7 章详述。

**Authoring a simulation（撰写模拟，p38）**

- 起步：从你想建的特性写一句核心动作（如 Heart 按钮）——「Eliana 在 Recent Orders 看到 Tiger Chai Latte，点 heart → 跳到 Favorites 菜单并列在顶部」。
- 然后向**三个方向**推：

| 方向 | 追问 |
|---|---|
| 之前 | 发生了什么、是什么把用户带到这一刻？她怎么学会该怎么做？ |
| 之后 | 接下来会发生什么？ |
| 细节 | 是否需要把某一步展开写细？ |

- 原则：**讲完整的故事，别只盯着你新增的那个特性。**
- 卡住或开始凭空编造时：去找用户、看指标、找 PM、咨询其他团队以获得更扎实的依据。
- 可能结论：①不该建这个特性（达不到想要的impact）；②需要做的不止一个特性；③得去找另一个团队改进他们那部分。无论如何都学到了东西。

> [!warning] 只盯着界面的后果
> 不聚焦完整流程的团队，产品会变得 **crufty and incoherent（臃肿而割裂）**。经典例子：从 deep link 进入网站触发登录，登录完网站却**忘了原始 deep link**——这样的团队多半没用场景设计软件。

**Plot holes（情节漏洞，p38–39）**

| 类型 | 例证 |
|---|---|
| **跳步（skipped step）** | 漏掉**发现机制**：Tea++ 门店从不提起有下单 App，只有 **10%** 本来就能找到 App 的用户（靠自己去 app store 搜的好奇者）知道它 |
| **边界情况（edge case）** | 用户常去两家店——早上一家、下午一家。Alice 应处理并排优先级，但**要另写一篇故事** |

- 口诀：**写场景或评审他人场景时，找「跳步」与「边界情况」。**
- 更深层：产品就是用户的旅程——用户不只是「使用」产品，而是**穿过（move through）它**：发现它、想到它、学会它、使用它、体验其后果。只盯着可见界面会造成**tunnel vision（隧道视野）**。

#### How to Use Scenarios?（p39）

> [!note] 场景应**贯穿软件开发的每一个方面**，从最初的 Discover（如 Alice 所做）一直到实现规格。

| 阶段 | 场景的用途 | 对应章节 |
|---|---|---|
| Develop 开发 | 选好名字、设计错误层级与可执行的错误信息、转成[[场景测试]] | Ch2 / Ch3 / Ch4 |
| Deliver 交付 | 上线后作为用户反馈收集；起步时做[[客户发现访谈]] | Ch5 / Ch6 |
| 设计 | 基于**按优先级排列的场景汇编**形成产品路线图，并生成更详细的 user flows | Ch7 |
| Define 定义 | 指导细致的交互设计 | Ch8 |
| 架构 | 指导架构决策，例如生成**负载模拟（load simulations）**；即[[场景驱动设计]] | Ch9 |

- 学习基础：我们很小就学故事，**天生就能读懂它们**；产品型工程师还要学会**生成与批判**故事。
- **conviction（确信）**是 Alice 的关键词：
  1. 写出正确的场景 → 确信产品能work；
  2. 通过权衡**不同故事的相对可能性（relative likelihood）**来解决 trade-offs；
  3. 因为测试覆盖了**最重要的场景**，所以能带着确信发布；
  4. 能从场景**画线到所有需要实现、使其成立的组件**。

### Chapter Summary（p40）

> [!abstract] 本章五条结论
> 1. **[[Scenario]] = [[Simulation]] + 用户画像**。用完整场景理解用户及其处境，并指导产品选择。
> 2. **模拟是把注意力引向要害的有力手段**：要**超越界面**，考虑用户的完整旅程。
> 3. **[[Persona]] 确保你连接的是产品的目标受众。**
> 4. **每天练习 shoe-shift 与 selective amnesia**，以此对用户同理。
> 5. **在整个产品生命周期使用场景**，设计越走向实现，故事越要细致。
>
> 后续章节从「产品如何与用户沟通」开始——命名与[[信息架构]]是最常见的产品决策，练习它们是把产品思维变成本能的好路径。

### Exercises（p40）

**设定：假设我们在 Wikipedia.org 工作。**

| # | 题目 |
|---|---|
| 1 | 列出至少两个 Wikipedia 用户的 [[Persona]] 并描述各自，确保考虑他们**看重什么**（作者的答案覆盖两个宽泛 persona） |
| 2 | Wikipedia 想改善文章健康度，尤其是**小语种**文章。现在用户必须点「Edit」链接才能编辑。是否应提供**流畅的内联编辑（slick inline editing）**来消除这一摩擦？ |
| 3 | 假装设计 Wikipedia 页面顶部搜索框的搜索功能。用第 1 题的一个 persona，写一段场景展示读者使用 **typeahead**（在行内显示可能结果，无需加载独立搜索页），并用该场景凸显实现必须解决的问题 |
| 4 | 假装设计 Wikipedia 的「Watch this page」功能（让编辑者订阅页面变更）。用第 1 题的一个 persona 写**至少两段**场景，帮助团队思考人们会如何使用它（没用过也没关系，想象它该怎么工作） |

### Answers（p41）

| # | 参考答案要点 |
|---|---|
| 1 | **Reid the reader**：任务导向的读者，重视 Wikipedia 提供的**事实性与无偏信息**，尤其看重**透明度**（特别是政治内容）；想快速找到并读完内容就继续过日子。**Eddie the editor**：历史学家，在自己专业领域创建文章并审阅他人内容；感觉自己是内容的**管家（steward）**，会跟进别人对他页面的修改以确保内容与引用正确；想成为社区一员，合作者的**健康度、包容性与声誉**对他至关重要 |
| 2 | **No。** Wikipedia 文章页的首要目标应服务 Reid，因为 **Reids 比 Eddies 多三个数量级（three orders of magnitude，即约 1000 倍）**。Reid 喜欢**快速加载**，内联编辑可能使这点变难；他也不想自己的乱敲触发编辑。而 Eddie 是相当投入的 persona，**不会被一点额外摩擦劝退** |
| 3 | 作者选择凸显**搜索排序、拼写纠正、以及 typeahead 结果都不对**的情形。Reid 想知道谁写了 *Paradise Lost*，输入「**Paradice Lost**」（他不会拼），顶部结果是「Paradise Lost. Epic Poem by John Milton」带封面缩略图；还看到几个消歧义项——比如一个英国哥特金属乐队——但因链接按**流行度排序**，顶部是对的。如果他想知道那支乐队的第七张专辑，可点底部放大镜「search for pages containing paradice lost」 |
| 4 | 作者的场景触及**查看编辑的便利性、退订、通知渠道**。Eddie 深度编辑了「古代美索不达米亚建筑」页面，忐忑地想知道别人有没有改他加的段落：在编辑表单「Submit」旁勾选「Watch this page」并提交，后来又编辑几次，发现复选框已勾选就保留。之后收到邮件说改动**不在他编辑的章节**，于是忽略；几天后有人**真的改了他的章节**，再收到邮件，点链接进入**并排 before/after 对比**并跳转高亮改动，发现只是润色措辞，他很开心。几个月后觉得很多邮件与自己无关（页面很长），点邮件底部「Change or unsubscribe to notifications for this page」，页面提供他从未注意的复选框——取消「receive notifications for sections I didn't edit」与「receive notifications for minor edits」；他意识到自己只想订阅自己章节的改动，于是取消第一个勾 |

> [!warning] 第 2 题的推理链（最易考）
> 判定「不做内联编辑」不是因为编辑功能不重要，而是因为**受众比例（1000:1）+ 主用户的需求（快加载、防误触）**压倒少数高投入用户的小摩擦。这正是 [[Persona]] 用于优先级决策的示范。

> [!tip] 练习迁移
> 第 3、4 题场景的写法可直接套用本章模板：**动机（Reid 想查作者 / Eddie 想守内容）+ persona（任务导向读者 / 历史学家 steward）+ 模拟（点击、输入错拼、看结果、点放大镜 / 勾选、收邮件、看 diff、退订）**。

#### 复习检查清单

- [ ] 1. 为什么说[[Scenario]]是[[产品思维]]的「核心原语」？密码场景如何证明「单看界面发现不了问题」？
- [ ] 2. [[系统思维]]与[[产品思维]]各包含哪些内容？作者为什么说前者是最具差异化的技能、后者仍需补齐？
- [ ] 3. [[Double Diamond]]四阶段的名称、各自思维方向（发散/收敛）与定义是什么？为什么说「cycles nest within cycles」？
- [ ] 4. 全书四个 Part 如何映射到四阶段？作者为什么从 Develop/Deliver 讲起而不是 Discover？
- [ ] 5. Tea++ 的案例背景（300 家店、预算、目标）是什么？用户通过 feedback widget 提了什么需求？
- [ ] 6. Bob 的第一次尝试具体做了什么（Favorites 入口、+ 按钮、`favorite_items` 表字段、被砍掉的两处）？
- [ ] 7. Bob 方案的量化结果是多少？「收藏为空的人直接离开」说明了什么？
- [ ] 8. Bob 做对了哪五件事？他最根本的错误是什么（跳过哪个阶段）？
- [ ] 9. Alice 的三项改动分别是什么？合计转化率提升多少？移动订单占营收多少？
- [ ] 10. 场景的六种用途分别是什么（激励、捕捉访谈、暴露缺口、展示摩擦、验证特性、作为测试）？各举一个 Tea++ 例子。
- [ ] 11. Alice 访谈了多少人？「silly level of detail」说明了什么？Eliana 是谁的替身？
- [ ] 12. Alice 的「before story」如何揭示 Heart 按钮并非最重要？「有一位用户」提了什么具体问题？
- [ ] 13. 场景的两大组成是什么？Persona 与 Motivation 各自的定义？
- [ ] 14. 什么是[[稻草人]]动机？为什么说「Eliana wants to look at her recent orders」不是目标？RCA 在该例中得出的根因是什么？
- [ ] 15. Eliana 的 persona 完整标注是什么？作者列的四个 persona 切面是什么？「10% 超级用户」例子的结论？
- [ ] 16. 普适人类属性的五类 faults/limitations 是什么？shoe-shift 与 selective amnesia 如何操作？Alice 的「忘记收藏门店」例子说明了什么？
- [ ] 17. 好模拟与坏模拟的区别？撰写模拟的三个推进方向？两类 plot hole 各举一例？
- [ ] 18. 场景在 Ch2–Ch9 分别如何被使用？Alice 所说的「conviction」包含哪四点？

## Part I. Develop（p43）

> [!abstract] 本片主线（Part I / 第 2–3 章）
> 作者一句定位：用**产品技能**做到「执行时判断精准、精心做出打磨过的产品」。本片覆盖用户旅程的三大场景——**发现（discovery）、理解（understanding）、使用（usage）**——并把它们落到两件工程师每天都要做的事上：**命名/注释**与**报错/告警**。核心主张：「函数、类也是微型产品，用户就是你的同事」，因此练习产品思维不必等产品机会，日常写代码即可练。

> [!warning] 页码体系与语料形态
> 本片标题一律用 **PDF 页码 pXX**（= TOC 页码）。书内印刷页码比 PDF 页码小 22（例：PDF p45 印为书内 p23）。语料 `pme_c1.txt` 中**所有插图只保留图注文字，没有图像本体**；凡关键图处均按规范插入 `[!info]` 索引并概括结论，且如实标注「语料仅含图注」。

| Part I 覆盖 | 手段 | 落点 |
|---|---|---|
| 第 2 章 Guiding Users Through Your Product | [[signifier]]（signposts / 路标） | 发现→理解→使用三阶段 + 命名、[[信息架构]] |
| 第 3 章 Errors and Warnings | [[错误诊断]]（diagnostics） | 分类、消息、抛出位置、可编程性、左移 |

---

### 第 2 章 Guiding Users Through Your Product（p45）

> [!abstract] 章首题记与立场
> 引 Don Norman《设计心理学》：「设计机器与设计机器的人有责任去理解人，而不是让人去理解机器武断无意义的规定。」用户是故事里的英雄，产品设计师的目标不是写情节，而是**让英雄的路更好走**——在正确的位置、正确的时刻放置路标（signifier）。

**关键概念：[[signifier]] 的清单（原文举例）**

| 路标 | 传达的含义 |
|---|---|
| 名字 / 图标 | 用途 |
| 按钮外的边框 | 可点击 |
| 向下的箭头 caret | 有下拉菜单 |
| 单选按钮 radio button | 最多选一个 |
| 一组复选框 checkbox | 可多选 |
| 蓝色下划线超链接 | 目标是网页，链接文字说明其相关性/名称 |
| 错误消息 | 建议人该怎么做 |

- 本章的两个观察透镜：①**层级菜单案例研究**（hierarchical menus，充满 signifier 的可 geeky 之处）；②**Coding Practice 边栏**——把产品思维用到日常编码：函数/类是微型产品，好名字与好注释让 code review 与维护更高效。
- 展开路径：三阶段（[[用户旅程]]：discovery / understanding / usage）→ 本体论（[[本体论]]）、层级设计、**一致性与特异性权衡** → 拉远看整段旅程的取舍。

#### Case Study Introduction（p46）

> [!note] 核心案例事实（数字需记牢）
> 2000 年代中期，Microsoft Office（Word/Excel/PowerPoint）复杂到用户无法理解与定位功能。**到 2003 年，Word 有 31 个工具栏、19 个任务窗格**，此外还有下拉菜单。

- **病因诊断**：访谈数百名用户后发现，用户难以发现功能、难以建立「精通感」；**投入重金开发的功能，用户根本找不到**。
- **解法**：Office 2007 引入 **ribbon（功能区）** 菜单系统 + **上下文菜单**（高亮文字时弹出）。
- **设计依据**：收集**数千个功能**的使用频率，把它们重新分组进新的层级菜单设计，并提供新的功能呈现方式；结果让复杂应用变得可读，且「经受住了时间的考验」。

> [!info] 建议复习原书图表：第 47 页 - 图 2-1 / 2-2 / 2-3
> 图 2-1 是 Word 2003 的典型混乱截图（31 工具栏 + 19 任务窗格）；图 2-2 是 2025 年 Windows Word 的 ribbon；图 2-3 是高亮文字时的上下文弹窗。核心结论：**从「平铺海量命令」转为「按频率分层 + 情境化呈现」**，正是「优雅地揭示复杂度」的实物证据。语料仅含图注，无图像本体。

> [!tip] 复习钩子
> 作者把 Office 改造当作贯穿全章的「第一透镜」，后面 PDM、多入口发现、渐进揭示、多角色设计几乎都用 Word/ribbon 举例——复习时把每个概念都挂回这个案例。

#### Scenarios in the User Journey（p48）

> [!note] [[用户旅程]]三阶段定义（必须能默写）
> 用户旅程按三类主要场景推进：**Discovery / Understanding / Usage**。

| 场景 | 用户状态 | 我们要负责的事 |
|---|---|---|
| **Discovery** 发现 | 有问题要解决，但还不知道怎么解决 | 让功能**可见** |
| **Understanding** 理解 | 遇到某功能，想知道它做什么、怎么用 | 帮用户**看懂** |
| **Usage** 使用 | 想按预期用途使用，同时避免不安全地用 | 引导**安全使用** |

- **责任归属**：凡是要交付一个功能，你必须同时拥有这三段——「少任何一段，功能都发挥不出应有影响力」。
- **与第 1 章呼应**：要能讲出一个贯穿三阶段、没有 plot hole（情节漏洞）的可信故事；覆盖三类型是消除漏洞的好办法，然后为每类场景再补充细节故事。这是[[场景驱动设计]]的具体落地。

> [!warning] 易错点
> 不要把三场景当作线性「一次性流程」——用户会从不同方向进入（见 discovery 一节），同一个功能要为每一类场景分别设计。

#### The Discovery Scenario（p48）

> [!note] 核心考点：发现场景的根基性
> 「读者怎么找到你的抽象？」工程师常忽略这段，但它往往最关键——**不知道它存在的用户，产品对他们毫无用处**。这也是在线广告成为巨大生意的原因：广告解决的就是发现难题。发现能力即 [[Discoverability]]。

- **用户来自各方向**：以 Word 上标（superscripts）为例，用户可能通过 ribbon 按钮、搜索框、在线文档、快捷键清单、聊天机器人了解到它。心里要跑尽可能多的模拟，找 plot hole 和不合理的逻辑跳跃。
- **本节结构**：用户带来的知识 → 帮助查找的工具 → 层级化设计（既不在开头压垮用户，也不把东西藏到找不到）。用 **[[产品发现地图]]（PDM）** 可视化。

##### Product Discovery Mapping（p49）

> [!note] PDM 三要素（原文逐条）
> **Product Discovery Map** 用来画出用户学习产品的路径。三要素：①每张图/图针对**一个特定客户 persona**，如同在迷宫中导航；②每个**节点**是产品的一个元素；③每条**边**是该 persona 如何发现这份知识。

- **案例任务**：用户在 Word 里做 newsletter，需要多栏布局、横向模式、文字中嵌图，且常常组合使用；聚焦「**Continuous Section Break（连续分节符）**」——你基本确定用户不是一进来就懂它。
- **Persona Yves**：轻度用户，偶尔用 Office 做社区活动营销。为本地教堂做月度简报：想要两栏布局、报名居中。他打出报名名并用 Home 选项卡居中；看到 Layout 选项卡的 **Columns** 控件，点选两栏，结果标题跑到左栏（不是他想要的）；撤销后看到一个醒目的 **Breaks** 按钮，根据下拉中的描述学会了 Continuous Section Break。

> [!info] 建议复习原书图表：第 49–50 页 - 图 2-4 / 2-5
> 图 2-4 是 Word 的 Layout 菜单展开 Break 下拉；图 2-5 是 Yves 的 PDM。核心结论：**PDM 假设 Yves 懂 columns 但不懂 section breaks，仍给出一条可达正确功能的路径**——「一张图可塞入多条 flow」，画图和评审图的过程（命名是否有帮助、跳跃是否合理、步数是否匹配使用频率、常用功能是否聚在一起）才是重点。语料仅含图注，无图像本体。

> [!tip] 评审 PDM 的四问
> ①命名是否有帮助？②让用户做的跳跃你满意吗？③到达功能的步数与使用频率相称吗？④可能一起用的功能是否分组在一起？

##### Leverage Users’ Knowledge（p51）

> [!note] [[本体论]]（ontology）定义
> 产品呈现的**名字与概念集合**，以及这些概念之间的**关系**，构成 ontology；ontology 是一张图。用户对产品的 ontology 越熟，理解越深、使用越有效。**让东西可发现的最简单办法：用用户已有 ontology 里的名字与概念，别重新发明轮子。**

| 对比项 | Yves 已知 | 结果 |
|---|---|---|
| Columns | 已在他的 ontology 中 | 直接可用，无需解释 |
| Continuous Section Break | 只认识 "sections" | Microsoft 必须配详细说明与图示（图 2-4）来补偿不熟悉的命名 |

- **Coding Practice：警惕不透明代号（opaque codenames）**。若有人在公司代码库搜分布式缓存框架，会搜 "cache"，不会猜项目叫 **Phoenix**（取「浴火重生」之意）。想要品牌感就用 **SuperCache**——「一点品牌 + 一点可发现性」。不透明代号在保密、或独特到直白名字反而误导时有用，但要留 breadcrumb（如注释）。
- **ontology 依 persona 而定**：作者在 Stripe 时，他父亲（会计师、几乎不会编程）读 Stripe 在线支付/账单 API 文档，抱怨找不到精确会计术语如 **receivables**。这是有意设计——API 面向**通才程序员**，用没学过会计的人也自在的词；但若 Stripe 想服务会计师，就还有工作要做。

> [!warning] 反直觉结论
> 「更精确的专业术语」不等于「更好的命名」。命名目标由[[Persona]]决定：同一功能，面向 accountant 与面向 generalist programmer 可以用不同词。

##### Offer Multiple Routes to Discovery（p52）

> [!note] 核心做法
> 语言有同义词和相关概念，但你的 ontology 通常只能选一个。**要给带着不同猜测来的用户多条找到它的路。** ribbon 提供带模糊匹配的命令搜索框：输入 "**Margin**" 会给出含 "**Indent**" 的命令（图 2-6），还能在菜单里就地操作。

> [!info] 建议复习原书图表：第 52–53 页 - 图 2-6 / 2-7
> 图 2-6 是在 Word 搜索 margin 的结果；图 2-7 汇总 Yves 发现 Continuous Section Break 的多种路线。核心结论：**搜索框修复了传统菜单的根本缺陷——你知道词 "section" 却不知道它在哪个菜单**。语料仅含图注，无图像本体。

- **Coding Practice**：用注释增加找到抽象的途径——基类叫 `Plugin`，就在注释里用同义词 `Extension` 描述它。 generalize：**给用户多种方式找到功能，以适配他们不同的 means（既有知识与线索）**。
- **改造前 Word 的发现混乱**：用户要辨别众多菜单/工具栏/任务窗格；工具栏只有图标引导，菜单是长串词句且排序毫无规律；分类看似任意——什么进 Tools 而非 Format？为什么 Find 在 Edit 菜单里（明明是读操作）？一个平庸的 Help 部件是主要替代路径。
- **ribbon 之后更好的 [[signifier]]（四条）**：
  1. 命令归入更少选项卡、给更多屏幕空间 → Yves 扫视 Layout 就能找到用例；
  2. Break 作为常用且推荐的命令被**放大、靠近相关命令**；
  3. Break 与 Continuous Section Break **同时用图标 + 文字**表示 → 不同用户各有所得；
  4. 搜索框 → 知道 "section" 却不知在哪个菜单的用户也能找到。

**常见发现路线清单（记住 5 条）**：搜索 / 问聊天机器人 / 视觉扫视或点来点去找名字和其他 signifier / 屏幕阅读器（视障用户）或听语音菜单 / 查 how-to 指南或其他文档。

> [!warning] 易错点
> 「尽量别只靠文档」。在消费者应用里，你可能**完全**不能依赖文档——文档只是五条路线之一。

##### Gracefully Reveal Complexity（p54）

> [!note] 核心考点：优雅地揭示复杂度
> 成功应用都会堆功能——连以极简搜索框著称的 Google 现在也有许多选项卡和工具。设计师的对策是**渐进式地揭示**（graceful reveal，对应 [[渐进式披露]]）。

- ribbon 即便改进后命令与目标 persona 仍太多 → 微软做了**上下文菜单**：只在恰当时出现。图 2-8 的 **Shape Format** 选项卡，不点形状就不出现、不 clutter UI。
- ribbon 默认 **9 个选项卡**已接近让人 overwhelm，PDM 能一眼看出；优雅揭示把 Shape Format **在图 2-9 的 PDM 中往下移一层**，从而不成问题。
- Word 的另一招：高亮文字时**鼠标旁弹上下文菜单**，提供 bold / italics 等常用命令——「自我宣告（可被发现）+ 选项少（易扫视）」。

> [!info] 建议复习原书图表：第 54–55 页 - 图 2-8 / 2-9
> 图 2-8 是 ribbon 的上下文菜单（Shape Format）；图 2-9 是发现 Shape Format 选项卡的 PDM。核心结论：**把低频/情境相关功能从主视图移到图的下层，是控制复杂度的关键手法**。语料仅含图注，无图像本体。

##### Multipersona Design（p55）

> [!note] [[多角色设计]]：为什么要多个界面
> 应用变复杂的主因之一：成长中吸引不同 persona，各有用途。Word 服务小说家（章节导航）、营销人员（图表图示）、视障者（屏幕阅读器 + 听写）。因此大多数成功应用**至少有两个界面**，理想状况下按需优雅揭示。

- **Power users 占 5–20%**，高度活跃、沉浸其中，想要更强原语来定制体验——因为他们有额外激励去熟悉产品。Word 里靠工作吃饭的高级用户，比写高中英语诗的学生更可能用宏与修订。
- **双界面/双 persona 模式遍地都是**：

| 产品 | 大众界面 | 高级/贡献者界面 |
|---|---|---|
| Wikipedia | 阅读页 | 小小的 "edit" 按钮（读者易忽略，贡献者好用） |
| 网站 | 新用户硕大的 "create an account" | 老用户小小的 "log in" |
| 操作系统 | 大众 GUI | IT 专业人员的 command shell |
| TypeScript | 简单脚本可省略类型标注 | 大组织可强制标注以建健壮代码库 |
| no-code / low-code | 非程序员易用 | 程序员可写自定义代码 |
| 通用软件 | 点按钮 | 惯用者用键盘快捷键 |

> [!tip] 设计者的「解放性观察」
> 意识到「已经到了该做多个界面的临界点」——从此可以**为每个 persona 独立优化**，设计空间被打开，解题机会更多。

##### Turn Unknown Unknowns into Known Unknowns（p56）

> [!note] 核心考点：从「不知道自己不知道」到「知道自己不知道」
> 前面默认用户知道功能存在、只是找多久的问题；若用户**根本不知道它存在**呢？这在新颖/创新功能、或缺乏领域 ontology 的新用户中尤其常见：Excel 里某个神奇记账函数，老会计都懂，会计专业本科生却全然不知。把产品想成神秘森林，**留下面包屑小径**帮用户导航。

- **实例**：多个应用里冒出的小聊天机器人部件；Word 光标旁的 "**Draft with Copilot**" 上下文菜单。作者原本不知道 Word 有这功能，也不确定它能做什么，但至少能去探索——**unknown unknown 变成了 known unknown**。
- **仔细想你「在菜单里省掉了什么」**：Word 在 Layout 选项卡列出所有 Breaks，却只在 Insert 放 "**Page Break**"（图 2-10）。风险是不看 Layout 的用户会以为 Page Break 是唯一选项；取舍是 Page Break 因此比埋在含糊的 "Break" 下**更易被发现**。

> [!info] 建议复习原书图表：第 57 页 - 图 2-10
> 图 2-10 是 Insert 选项卡中的 Page Break 命令。核心结论：**「藏起选项」与「让某个选项突出」是一体两面的取舍；把功能从菜单中省略前，要问用户是否知道自己还能在别处找到它**。语料仅含图注，无图像本体。

#### The Understanding Scenario（p57）

- 用户发现功能后，需要更细地理解它做什么。本节先讲最常见的手段——**[[命名]]**（picking great names），再讲名字不够用时、或面向不同学习风格时的其他 [[signifier]]。

##### Picking Understandable Names（p57）

> [!note] 核心考点：名字的任务与头号大敌
> 名字是「在读者脑中放进一两个想法」的机会；除帮助发现，还要促进理解。用户想知道的往往不是「它是什么」，而是「**它怎么帮我？**」——两个问题的答案时常相同，但不总相同。产品思维 = 想着你对读者的影响，而不是只描述系统。
> 最重要的规则：**避免知识的诅咒（[[知识的诅咒]]，Curse of Knowledge）**——一种认知偏差，使系统设计者难以预判理解较少的用户会遇到什么困难。**shoe-shifting（换鞋思考）** 是最佳解药：考虑目标 persona 的现有 ontology，更好的做法是**直接问那个群体的人会怎么理解这个名字**。

##### Classic Naming Advice Revisited（p57）

> [!abstract] 四条被「以用户为中心」重写的命名格言
> 作者把常见的命名箴言逐条改写，落点全是读者而非系统：①避免歧义（取代「自解释」）；②权衡一致性与具体性（取代「保持一致」）；③只用在目标 persona 中无处不在的缩写（取代「避免缩写」）；④只传达用户需要知道的（取代「简洁」）。

**① Avoid ambiguity（避免歧义，取代 "be self-explanatory"）**

- 如果只准写一张便签贴在显示器边，就写这条。对没有「知识诅咒」的读者而言，功能名歧义惊人地常见；shoe-shift 进用户脑子，头脑风暴名字的其他解释（或直接问他们）。
- **案例（Align 按钮）**：作者扮 Yves 做教堂简报时，遇到 Layout 选项卡中的 **Align** 按钮（图 2-11）。他以为能用它把标题居中，展开后（图 2-12）所有看起来有用的项都灰掉了，试了几种办法都没用。结论：**如果 Align 指的是比普通文字/图片/图表更具体的东西，就该说出来！**

> [!info] 建议复习原书图表：第 58–59 页 - 图 2-11 / 2-12
> 图 2-11 是 Word Layout 选项卡局部（Align 按钮），图 2-12 是那个「神秘下拉菜单」（有用项灰掉）。核心结论：**一个「一致但含糊」的名字会把用户引向错误心智模型并卡死；命名要具体到能预判任务**。语料仅含图注，无图像本体。

- **Coding Practice：代码中常见四类歧义**

| 歧义类型 | 具体做法 |
|---|---|
| Roles and relationships | 两个对象角色不同（parent/child、sender/recipient）时，澄清「是哪一个？」至关重要 |
| Types（变量） | 在用到它的每一行都说明「它是什么」 |
| Units（度量） | 别让读者混淆 pounds 与 newtons、millisieverts 与 sieverts——否则可能毁掉火星轨道器或造成辐射灼伤 |
| Parts of speech | `persist` 是「请求写盘的布尔值」还是「真正执行的函数」？若是前者，用 `should_persist` 更好 |

**② Trade off consistency with specificity（权衡一致性与具体性，取代 "be consistent"）**

- 一致命名让用户学一次概念就能反复用；命名新功能时先看产品里的 prior art 去匹配。但一致性常与具体性冲突，而**具体性往往是减少歧义的最佳途径**：上面 "Align" 完全「一致」，却不够具体。
- 具体也可能更地道：音乐应用做「播放时显示歌词」，即便产品一致用 "Track" 指音乐文件，也该说 "**Song Lyrics**" 而非别扭的 "Track Lyrics"。
- 另一常见坑：很久以前相关东西命名很差，现在要在「保持一致」与「从第一性原理取对的名字」间选。一致性会变成教条——不聚焦你功能的 tech lead 没替用户想过，却永远能对一致性发表意见。
- **破偏方**：同时头脑风暴「最易懂、最具体」的名字和「与现有产品最一致」的名字；若得到两个名字，就把取舍摆出来谈。启发式：
  - 拿不准时保持一致，除非有令人信服的理由；
  - 算进知识的诅咒——新用户只用产品子集，可能压根不关心一致性；
  - 问受众规模——旧名也许只有少数高级用户用，新产品野心更大，值得牺牲一致性；
  - 多 persona 应用里，每个 persona 的体验才重要：Excel 完全可以用两个名字指同一个公式（给会计师 vs 给软件工程师）；iOS 与 Android 各自内部一致即可，跨平台一致性优先级低（用户很少切换）。

**③ Only use acronyms ubiquitous for your persona（只用目标 persona 中无处不在的缩写，取代 "avoid acronyms"）**

- 缩写对理解场景很糟（没人猜得出字母含义），也难发现。但目标 persona 可能习惯某词：别把 "HTML" 拼开；"CPU" 适合软件工程师受众，面向大众用 "**processor**"。不确定就调查目标用户如何解读你拟用的词。

**④ Convey only what users need to know（只传达用户需要知道的，取代 "be concise"）**

- "concise" 字面是「简短但全面」，可是**全面的是什么的全面？** 作者改成以读者和「什么对他们有帮助」为重。作者玩过在线游戏 "**PHP Diplomacy**"（改编自经典桌游，以移植所用编程语言命名）——非程序员大概困惑，作者回想一起玩的好像也都是软件工程师。
- 通过 shoe-shifting 看出哪些只是实现细节。**API 命名案例**：长时操作——用户把请求入队，系统从队列取出执行；可以阻塞等待结果，也可用 handle 稍后取。直觉上把异步请求 API 叫 `enqueue_request`，那「既入队又等结果」的函数叫什么？`enqueue_and_wait_for_request`？问：读者要正确使用，需要知道名字里的哪些部分？最相关的事实是「**异步**——响应可能延迟」，而 "enqueue" 比必要的更具体。去掉实现细节 "queue" 后，得到简洁可发现的 `start_request`（异步）与 `execute_request`（同步）。
- **Coding Practice**：Guido van Rossum（Python 之父）——「**Code is read much more often than it's written.**」读名字的场景（code review、调试、学代码库、找编辑点）远多于写名字的场景（加功能、写测试），后者还有自动补全帮忙。要给有持久价值的东西一个清晰的名字。

##### Giving Redundant Explanations（p61）

> [!note] 核心考点：名字不够就用冗余通道
> 挑一个既可发现又能无歧义理解的名字很难，有时根本不可能把用户需要的一切塞进名字——所以要**提供冗余机制**来传达意图。
> 四种不靠命名也能促进理解的办法：

| 办法 | 关键内容 |
|---|---|
| Combine images and words | 图能显示文字想表达的东西（如分节符描述，图 2-4）；且并非所有用户都以产品语言为母语——"Column" 对英语母语者是基础概念，对别人未必 |
| WYSIWYG | 用户无需理解，因为操作效果立即呈现；Windows Office 除本身是所见即所得编辑器，还提供 **Live previews** 展示切换样式后的效果 |
| Rephrase | 在 tooltip 与文档里用同义词/重述；用不同措辞三角定位含义、建立信心 |
| Always remind users of context | 人短期记忆很小、会忘记自己在哪；电商购买流程里每一屏都提醒他在买什么，以防离开后回来 |

> [!info] 建议复习原书图表：第 62 页 - 图 2-13
> 图 2-13 是 Home 选项卡中格式化命令的图标。核心结论：**图标能传达 "multilevel list"、"justify" 这类词传达不好的功能**，是「图文冗余」提升理解的范例。语料仅含图注，无图像本体。

- **Coding Practice：代码里的冗余**（含一处需留意的 bug 示范）：

```python
def email_lunch_invitation(sending_user, recipient_user, message):
  recipient_organization = recipient_user.get_organization()
  title = f"{sending_user.name} from {recipient_organization} " \
    "has sent you an invitation to lunch!"
  send_email(
    sending_user.email_address, recipient_user.email_address, title, message)
```

> [!warning] 案例 bug 与命名教训
> `title` 用了 `recipient_organization`（**收件人**的组织）——「X from 收件人的组织 发午餐邀请」逻辑反了，本应是发件人的组织。若变量只叫 `organization`，你更可能发现不了这个误用；正是冗余的名字 `recipient_organization` 让错位显眼。需要冗余的场景：①读者在 spot-check 代码质量；②作者可能误用变量（如上）；③程序员是经 breakpoint / go-to-reference / find all references / 调试调用栈 / lint 规则跳到这一行，没读过整个函数。

- 一句话收口：**「如果一行代码需要知道的一切都在这一行上，日子就好过了。」**

#### The Usage Scenario（p63）

> [!note] 核心考点：用名字防呆、标示危险
> 旅程末端用户开始行动，危险随之而来（第 8 章讲 affordances 会更全面展开）。[[signifier]] 能在没有其他保护时引导人做对事；好名字把人「 railroad 」进直觉正确的轨道，甚至没意识到自己差点脱轨。做法：推演 usage 场景、提醒用户安全风险。

- **极端案例 `TAKE_DOWN_THE_SITE`**：2010 年代初某网络公司，一个特殊配置变量被复制到所有服务网页流量的机器，包含一段正则，在 HTML 发给浏览器前对**每一页出站 HTML** 做 find/replace。要紧急打补丁（如移除问题 HTML 标签），工程师加条正则即可瞬间部署到整个机群。它**极其危险**，只用于紧急情况；一旦正则改坏的 HTML 解析出错，全站可能瘫痪。因此命名不按「它做什么」，而按「误用它会发生什么」——作者「勉强敬佩」这种安全意识。
- **更平淡的危险信号**：把东西塞进 "advanced" 菜单——既拉长发现旅程、限制能找到它的人，又暗示使用可能有意外效果。Office 要求 opt-in 才显示 ribbon 上的 "**Developer**" 选项卡，把宏和 VB 脚本限给更可能受益而非搞砸设置的人。
- **判断是否需要标示危险**：生成「用户会走错」的模拟，看名字能否让那些故事变得不可能。
- **与「藏危险」相反**：通过**强迫选择**吸引注意。在 Layout 菜单选 Break 时，Word **不默认**到最常用的 Page Break，而是强迫你选哪一种——这既教育了你，也防止你弄坏文档。
- **Coding Practice**：在用户需要做出「自己可能没意识到要做」的选择处**要求传参**；在抽象上留 breadcrumb 注释——若一件事有两种做法而用户找到了其中一种，指向他可能不知道的另一种，尤其当那种更被推荐时。

#### Optimizing the Whole User Journey（p64）

> [!note] 核心考点：三阶段要按重要性排优先级
> 如 `TAKE_DOWN_THE_SITE` 所示，有时为改善 usability 而牺牲 discoverability / understandability——[[用户旅程]]三段之间存在取舍。清楚的用户旅程模拟有助于做这种取舍。

| 案例 | 取舍结论 |
|---|---|
| Unix/Linux 的 `ls`、`cd` | 名字晦涩却仍合适：常用命令**被敲远多于被读**；学一次（忘了学第二次）就好，没人愿意一天敲几次 `list_files`；面向惯用且技术型用户——**usage 压倒 discovery 与 understanding，规则作废** |
| "Liquid Death" 气泡水 | 做市场化时要优先 discoverability 与 SEO；名字「谢天谢地只有 50% 准确、并不精确」，但它自带营销力；购物者被名字吸引，再看副文本弄清它到底是什么 |

> [!tip] 原则（原文加粗）
> **Decide the relative importance of discovery, understanding, and usage for your feature.（决定发现、理解、使用三阶段对你功能的相对重要性。）**

#### The Limits of Signifiers（p65）

> [!warning] 反直觉重点：不是所有问题都能靠 signifier 解决
> 你也许一开始想找完美名字，做用户旅程推演时才发现**根本没有能传达目标 persona 所需信息的名字**——要么太复杂，要么有安全坑。

- **浏览器 cookie 与满屏弹窗**：很难向非技术用户讲清到底发生了什么、有多侵入。立法者要求网站告知、网站努力合规，本质是在用 [[signifier]] 解决一个**更根本的设计挑战**。
- 虽试过区分 "essential cookies" 与营销 cookie，用户仍缺乏清晰的 cookie [[本体论]]，结果**大多数人关掉所有 cookie**——哪怕有些有益、或能零成本支撑互联网经济。
- **更深问题**：cookie 本是被设计成**底层编程抽象**，而非用户可见功能。有人提出更好的抽象（更细粒度、用户能懂的类别），但大概因为集体行动问题，**截至 2025 年仍基本无解**。
- 尽早命名与组织产品核心概念是大好事——强迫你关注整段旅程、带来设计洞见；第 7、8 章深入。

- **Coding Practice**：若抽象难用/不安全又改不了，**别藏它**——让名字难看、吸引注意与审视，也许 reviewer 有更好的主意，或后来者会改进。作者见过一个私有类变量被自嘲式命名为 `_do_not_use_or_you_will_be_fired`，他对此「肃然起敬」。

#### Chapter Summary（p66）

> [!abstract] 本章结论表
> | 阶段 | 建议 |
> |---|---|
> | Discovery | 选已在用户 ontology 中、或与其他名字一致的名字；提供 signifier 帮用户导航，优雅揭示复杂功能；有帮助就画 [[产品发现地图]] |
> | Understanding | 首要是避免歧义，同时为每类用户提供一致体验；拥抱受众多样性，用冗余的「入口」帮助理解 |
> | Usage | 用名字凸显使用时的 gotcha 与「危险区」 |
>
> 补充：多 persona 应用**别怕为每个 persona 提供不同 ontology 与发现路线**；命名与组织核心概念应更早做，能为整体设计提供洞见。

#### Exercises（p66）

> [!note] 练习规则
> 作者把某物命名为 foo 或 bar，你的任务是取更好的名字（foo 零信息量，目标是把 **foo-distance** 最大化）。没有「正确」答案，但要兼顾 Discovery / Learning / Usage 场景；题目刻意像真实世界，可能需要轻量设计思考或上网查资料。

| # | 题目要点 |
|---|---|
| 1 | 数据库允许订阅变更事件：子类化 `DataChangeSubscription` 并向数据库注册后，事务提交后每次运行回调。给两个待实现方法命名（代码见下） |
| 2 | 啤酒鉴赏 app：点某啤酒后出现一个叫 Foo 的自由文本字段供输入品鉴印象，改叫什么？ |
| 3 | 新用户完成 survey + signup 流程，想跟踪耗时的聚合指标 foo，命名？ |
| 4 | 小社交网络，`mutual_friends = await current_user.getMutualFriends(friend_user)` 被并行调用多次、比预期昂贵（含计算与隐私检查），没时间优化——能否改名防止后来者再犯？ |

```python
class DataChangeSubscription(ABC):
  # subscriptions apply to a certain database table or collection.
  @abstractmethod
  def foo() -> TableType:
  @abstractmethod
  def bar(old_record, changes: Dict[str, Any]) -> None:
```

#### Answers（p67）

| # | 参考答案 |
|---|---|
| 1 | foo → `table_type`，更清楚用 `table_type_filter`（说明 table type 如何被用）。bar → `on_record_changed`：`on_` 前缀是事件处理器的通用命名，`record`（单数）说明什么变了，`changed`（过去式）说明提交已发生；若以后要加「提交前」回调，可叫 `on_record_changing`。选 "changed" 也是为了与类名中的 Changed 保持一致 |
| 2 | 稍做用户研究（或问 chatbot）可知啤酒爱好者用 "**tasting notes**" 描述啤酒。也可用泛化的 description/review，但 "Tasting Notes" 更能让目标 persona 诗意大发，谈 "aroma" 与 "mouthfeel"——正是你想要的 |
| 3 | 想象队友在 dashboard 看图：会问单位（毫秒/秒/分）与指标（平均/中位数/p90）→ 命名 `user_signup_seconds_to_complete.p50` |
| 4 | `getMutualFriends` 应暗示昂贵：改成 `computeMutualFriends` 可能就够让人想到成本；若名字容易再改，用 `computeMutualFriends_Expensive`。这种**刻意丑陋**日后也许会激励某人去缓存或优化它 |

#### 复习检查清单

- [ ] 1. 引文中 Don Norman 的核心立场是什么？本章的两个「透镜」分别是什么？
- [ ] 2. 到 2003 年 Word 有多少工具栏、多少任务窗格？访谈病因是什么？Office 2007 解法依据是什么数据？
- [ ] 3. [[用户旅程]]三场景（Discovery/Understanding/Usage）的定义各是什么？「少一段」的后果是什么？
- [ ] 4. Discovery 为何最关键？以 Word 上标为例说明用户从哪些方向发现；五条常见发现路线是什么、为何不能只靠文档？
- [ ] 5. PDM 的三要素是什么？Yves 做简报时经历了哪几步（标题跑到左栏、Undo、Breaks）？评审 PDM 的四问是什么？
- [ ] 6. [[本体论]]的定义是什么？为何 "Columns" 可发现而 "Continuous Section Break" 需图示？Phoenix/SuperCache 与 Stripe 找 "receivables" 各说明什么？
- [ ] 7. 输入 "Margin" 得到 "Indent" 说明什么？改造前 Word 菜单分类的两处荒谬为何？ribbon 改进的四个 [[signifier]] 是什么？
- [ ] 8. 「优雅揭示复杂度」如何用 Shape Format 与 9 个选项卡解释？多 persona 双界面举四例、power users 占比多少？
- [ ] 9. unknown unknown → known unknown 如何用 "Draft with Copilot" 与 Insert 里的 Page Break 说明？
- [ ] 10. 知识的诅咒（[[知识的诅咒]]）与 shoe-shifting 是什么？四条重写的命名格言是什么？Align 按钮、Song Lyrics、`start_request` 各说明哪条？
- [ ] 11. 代码中四类歧义是什么？`persist`→`should_persist` 属于哪类？
- [ ] 12. 四种冗余理解机制是什么？`email_lunch_invitation` 的 bug 是什么？Guido 的名言原文是什么？
- [ ] 13. `TAKE_DOWN_THE_SITE` 为何这样命名？强迫选择 Break 与藏进 advanced 菜单各是什么策略？
- [ ] 14. `ls`/`cd` 与 "Liquid Death" 各说明了哪阶段压倒哪阶段？原文加粗的优先级原则是什么？
- [ ] 15. cookie 弹窗为何是 signifier 的极限？「底层抽象」与「集体行动问题」各指什么？
- [ ] 16. 四道命名练习的推荐答案分别是什么（`table_type_filter`、`tasting notes`、`user_signup_seconds_to_complete.p50`、`computeMutualFriends`）？

---

### 第 3 章 Errors and Warnings（p69）

> [!abstract] 章首立场
> 引子：电影《Office Space》(1999) 的 "PC Load Letter?" 讽刺糟糕的错误消息。作者指出工程师常把错误当「边角案例」草草实现，而非工艺核心与差异化手段。现代高分屏能显示更多文字，「想想你能塞进多少有用的词！」用户是「flight risk」——一点摩擦就会流失。

- **LaTeX 反面教材**：输入（`/` 为换行符 `\`）

```
This is some text. \\
This is at the end of a block of text. \\
This is the start of a new paragraph
```

得到警告：`Underfull \hbox (badness 10000) in paragraph on line 2.` —— 真正要做的是**删掉第 2 行空行前多余的 `\\`**。
- 这条消息「自下而上」看代码也许合理，却难修（代码组织所致）。作者由此提出两项技能：①如何弥合「实现者觉得合理」与「用户觉得合理」的鸿沟；②如何组织代码来做到这一点。
- **量化代价**：LaTeX 只是第 40 流行的编程语言，但 tex.stackexchange.com 上最热门的 "underfull hbox" 问题被浏览 **超过 350,000 次**；按每次 3 分钟估算，作者认为 LaTeX 作者本可为人类省下约 **两万小时**（且仍在增长）——只需更好的警告，或干脆容忍多余换行。
- **正面教材 Google "did you mean"**：搜错拼 "compture" → 顶部 link `Did you mean: computer?`。它做对两件事：①显示用户做了什么（搜了 "compture"）；②建议做什么（便捷的正确拼写链接）。第一点实现琐碎但贴心（比如分心后回到标签页的场景）；第二点据作者猜想要花 Google 数千万美元、海量数据库甚至「可能有意识的人工智能」——**为了一个 edge case**！

> [!info] 建议复习原书图表：第 69–70 页 - LaTeX 警告与 Google "did you mean" 示意
> 这两处是文本示例（PDF 语料中无截图）。核心结论：**诊断信息既要回显用户做了什么，又要给出可执行建议**——后面所有技巧都围绕这两点展开。

#### The Value of Diagnostics（p70）

> [!note] 核心考点：诊断可能是产品最重要的界面
> 精心结构化、消息有用的诊断是**高杠杆、极有价值**的时间投入。对输入复杂开放的应用/平台，诊断就是**主界面**——用户大部分时间在「处理错误 → 走向下一个错误」中度过。填电子表单就是不断被告知输入缺失或格式错误；作者说自己编码时间至少一半在跟错误与 lint 规则打交道；文字处理也成了不断看波浪线、被要求校对/改写的过程。

> [!warning] 易被忽视的原因
> 错误不出现在截图、营销材料、API 方法列表里，于是**眼不见心不烦**——设计时被忽略。自主 agent 把这点照亮了：agent 反复收到自己行为导致的错误消息并被要求据此纠错；消息不够有用它就失败，而试错又慢又贵，agent 按用量计费，**成本直接可测**。

> [!tip] 一句话
> **Diagnostics may be the most important interface of your product.（诊断可能是你产品最重要的界面。）**

#### Scenarios for Diagnostics（p71）

> [!note] 诊断要覆盖两端场景
> 想错误、警告及其消息时，要覆盖广泛场景：从识别 edge case，到理解开发者如何自动化响应，再到终端用户如何理解并采取行动。

- 对用户：提供**情境化、可执行**的错误；对开发者：精心选择错误类型、代码、metadata，让接收方能优雅恢复。
- 本章要教的六件事：①理解场景（受益 persona 及其处境）；②给用户足够 context 理解错误；③给可执行的消息建议做什么；④谨慎选错误码/类型让上游开发者服务其用户；⑤在 API/UI 层抛错，使消息带上用户意图的完整 context；⑥**shift left（左移，[[左移]]）**——尽早触发错误，加快用户、防患于未然。
- 第 8 章才讲如何穷举 edge case（列出要检查什么）；本章聚焦「已知错误该怎么写」。

#### Categorizing Error Scenarios（p72）

> [!note] 写错误前先分类
> 写错误时要做的选择：用户侧——**消息是什么？** 开发者侧——**错误的 class 或 code 是什么？需要什么 metadata 来定位问题？** 因此要想两类场景：**human** 与 **programmer**；开发者场景还要细分：是同团队成员，还是其他团队/公司的开发者（尤其 API/服务，上游开发者会捕获你的错误并行动）。

- 第一步：**把消息递给对的人、对的场合**。我们都见过不是发给自己的错误（如网站把代码清单给终端用户）。确定受众从确定错误类别开始——表 3-1 的**五类**覆盖大多数情况。

**表 3-1 错误类别与示例场景**

| Error type | Example scenarios |
|---|---|
| System error | 支付处理器宕机；超时；负载下的瞬时错误（transient errors） |
| Assertion | 这个局部变量永远不该为 null |
| Invalid Developer Argument | 期望字符串却收到整数 |
| Invalid User Argument | 用户输入了错误的信用卡号 |
| Preconditions Not Met | 用户无权访问某资源，或尚未登录 |

##### Categorizing Errors in Practice（p73）

**表 3-2 各错误类别的「何时修复 / 谁来修复」**

| Error type | Time of remediation | Common remediation |
|---|---|---|
| System | Runtime | 终端用户稍后重试 |
| User's Invalid Arg | Runtime | 用户改正输入后重试 |
| Preconditions Not Met | Runtime | 用户去解决别的问题 |
| Assertion | 你的 development time | 团队工程师会收到通知 |
| Dev's Invalid Arg | 他们的 development time | 使用我们函数的开发者要改他们的代码 |

> [!warning] 五类策略差异巨大（易错点）
> - **Assertion 在生产环境触发通常是灾难性的**：代码进入作者未预见的状态 → 不可预测行为，多半是崩溃或糟糕的错误消息，有时更糟（数据损坏）。某些语言里 assertion 在生产中被剥离以优化执行，所以**绝不能依赖它承载关键逻辑**；任何情况下终端用户都不该成功与之交互。
> - 并非所有终端用户相同：如因缺少权限触发的 Preconditions Not Met——是管理员还是普通用户？决定给「直接操作指引」还是「联系管理员」。
> - persona 帮你对用户 ontology 说话："PC Load Letter" 其实**可执行**（叫用户装纸），却因**对错了 persona** 而失败："PC" 指 paper cassette，"Letter" 指 8.5"×11" 纸张尺寸。更好的做法是把纸盒标成 A、B、C，说 "**Reload tray B.**"

- **实战题：除以零（Python `ZeroDivisionError`）属于哪类？**

```python
# metric_name: e.g. 'channelz.api_calls.count'
def recent_average_for_metric(metric_name: str, timespan: str = '1h'):
  metrics = MyMetrics.get_data(metric_name).withinLast(timespan)
  return sum(metrics)/len(metrics)
```

> [!note] 关键结论
> 若 `metrics` 为空就抛 `ZeroDivisionError`，调用者会困惑——他们得知道函数内部。**用户与开发者都不该为了理解错误而去理解你的实现。** 因此除非代码本身就是计算器，除以零属于 **Assertion**：应在测试期发现、告诉团队代码要改进。做法：除法前做 upfront validation。

**表 3-3 除以零的四种可能成因及其类别**

| Edge case | Category |
|---|---|
| Is metric_name valid? | Developer's Invalid Argument |
| Is the MyMetrics provider down? | System |
| Is there no recent data? | Preconditions Not Met |
| Is timespan too short? | Developer's Invalid Argument |

> 每种情况要建议不同动作 → 代码里要有**可区分的检查**，并且要在**拥有必要 context 的时刻**做验证。

#### Warning and Error Messages（p75）

> [!note] 核心考点：诊断消息 = 系统思维 + 用户思维
> 精确知道发生了什么，但 shoe-shift 到用户视角，用他们懂的术语解释他们需要知道的——否则就是 "underfull hbox (badness 10000)"。用户看 [[错误信息]]（诊断消息）想知道两件事：①**到底发生了什么**（用产品 ontology 的术语，帮助判断影响与补救线索）；②**对此我能做什么**（可执行的诊断直接帮他们完成任务）。

##### Case Study Introduction（p75）

- **Channelz**：虚构 SaaS，做类 Slack / Teams / Discord 的工作沟通工具。Elise 在 API 团队，队友 Deng 是 tech lead。可给同事发私信，或发到「频道」（围绕某主题的群体，如 `#team-api-eng`）。Elise 的 handle 是 `@elisek`，Deng 的是 `@deng`。
- 正在构建 bot 发消息 API（Direct 或到频道），客户用来发通知。编码前 Elise 画了开发者界面草图给 Deng：

```python
class ChannelzBot:
    def __init__(self, bot_handle: str):
        # ...
    # One of channel, users is required
    def send_message(
        message: str, channel: Optional[str], users: Optional[List[str]])
```

```python
bot = ChannelzBot('@bippity_bot')
# Example: Send to a channel
bot.send_message(channel='#some-channel', message="Hello world!")
# Example: send separate messages to a list of people with an emoji
bot.send_message(users=['@drew', '@gabriel'], message="Hello :world:!")
```

- Deng 要求补失败场景：Elise 只展示了成功用法（用户已经知道怎么做时），如同问路只给一个目的地 pin、没有指路。她想出若干场景，聚焦一个重要问题：**传给 API 的 user 或 channel 无效怎么办？**

##### Provide Context（p76）

> [!note] 核心考点：提供上下文三步
> 用户往往并不知道自己刚干了什么导致错误——**你的职责是重申上下文与细节**。三步：①回显相关数据；②给出详细原因；③提醒用户他在做什么。

**① 回显相关数据（Echo the relevant data）**

```python
bot.send_message(users=['@dneg', '@elise'], message="Hello :world:!")
```

- 单元测试里 "user does not exist" 也许够用（能扫一眼看出 `@deng` 拼错）。真实场景数据来自别处：`bot.send_message(users=input.users, message=input.message)`。只说 "user does not exist"，开发者不知道说的是谁、为何错；说 "**user @dneg does not exist**" 就可能自己发现拼错。
- 原则：**把错误数据回显给用户，除非因隐私/安全必须脱敏。** Deng 在 review 指出，Elise 修好并发布。

**② 给出详细原因（Provide a detailed reason）**

- 设计伙伴客户公司 **ChickenLittle** 报告看到 `Error: User '@buckcluck' does not exist.` 很困惑——Buck Cluck 明明是自家员工，怀疑是 Channelz 的 bug。Elise 让对方核对通讯录，发现 `@buckcluck` 账号**已停用**（大概离职了）。她在 API 定义里澄清：

```python
def on_missing_user(channelz_user: str):
    if is_inactive_employee(
        Employees.get_employee_from_channelz_user(channelz_user)):
        message = f"User {channelz_user} has been deactivated."
    else:
        message = f"User {channelz_user} does not exist."
    raise RuntimeError(message)
def send_message(users: Optional[List[str]], ...):
    for user in users:
        if !channelz_user_exists(user):
            on_missing_user(user)
    # ...
```

> [!warning] 原文笔误
> `if !channelz_user_exists(user):` 是 Python 里的**无效语法**（应为 `not`）。这是原书示例的笔误，笔记照录并标注；读代码时按「如果 channelz 用户不存在」理解。

- 若客户看到 `Error: User '@buckcluck' has been deactivated.` 就有明确线索了。

**③ 提醒用户他在做什么（Remind the user what they did）**

- 错误报告与动作常常分离：①日志里只有一行，看不出谁触发；②长时流程（如在线订单）的延迟错误，用户需要提醒自己订了什么；③产品（也许 AI 驱动）按某种方式解读了用户指令——要先回显你的解读再报错。这些场景要回显**坏输入**与**操作在做什么**。
- **Channelz 案例**：ChickenLittle 的 Observability 团队用 messaging API 告警「重要但不紧急」的生产问题（危急用 pager）。日志里 `Error: User '@foxyloxy' has been deactivated.` 他们没意识到重要性（觉得人走了就不重要），结果一些重要告警没被看到，问题**持续两天**才被发现——Foxy Loxy 已离职却仍在 on-call 轮值表；修法是把他移出轮值（并采用标准实践：加 fallback user 以便消息无法送达时升级）。Elise 改写消息，复述发生了什么：

```
Error: Cannot deliver a Channelz message to '[@foxyloxy, @buckcluck]'
because '@foxyloxy' has been deactivated.
```

> [!note] 关键结论
> **Tell the user what they were trying to do.（告诉用户他当时想做什么。）** 用更好的技巧与同理心，Elise 一开始就能写出这条消息，省掉全部迭代。更清晰的沟通还暴露了一个事实：一个用户不存在时**一条消息都没投递**——Deng 和 Elise 认定这是 bug（告警可能重要，应尽可能多投递）。

> [!tip] 三条 context 问题（原文总结）
> 加进错误的上下文通常回答三问：**what was being attempted（想做什么）/ to whom or what was it happening（对谁或什么）/ why there was a failure（为何失败）**。

##### Make Error and Warning Messages Actionable（p79）

> [!note] 核心考点：可执行性
> 知道发生了什么只成功一半，用户常需要建议或被告知该做什么。对读操作——以及日益增长的 AI——你甚至能**替他改正**：Google "Showing results for: [correction]"、编码/写作助手自动修代码/语言。

**「before / after」对比（channel 前缀用错，@ 应为 #）**

| 版本 | 消息原文 |
|---|---|
| 调用 | `bot.send_message(message="The sky is falling!", channel="@barnyard-friends")` |
| **Before** | `Cannot deliver a Channelz message to channel '@barnyard-friends': channel does not exist.` |
| **After（给选项）** | `Cannot deliver a Channelz message to channel '@barnyard-friends': it is prefixed with @. Did you mean to pass it into 'users'? Or did you mean '#barnyard-friends'?` |
| **After（直接查库给出答案）** | `Channel @barnyard-friends is prefixed with @, but we found a channel, #barnyard-friends. Is that what you meant?` |

- 关键点：不熟悉 Channelz 命名法的人不知道 channel 用 `#` 而非 `@` 前缀。**消除用户的「搜索空间」**能省下数小时、或阻止用户放弃/流失；System 错误中一句简单的 "try again in a minute" 就能提升工作流完成率。
- 建议复杂时（要引入概念、引导多次决策）用**文档链接**：`See https://channelz.io/docs/errors/invalid_channel to learn how to resolve this error.`

#### Raise Errors at the Interface（p80）

> [!note] 核心考点：在最外层抛错
> 有时错误与终端用户之间隔着一层开发者，他们要以编程方式拦截你的错误并采取行动——要求错误设计良好。两种在界面层落地的技巧：**upfront validations** 与 **repackage errors**。
> 原则：**Throw errors from the outermost layer of your API or application code where you can capture the user's scenario.（在能捕获用户场景的最外层抛错。）**

##### Upfront Validations（p81）

- `alert_team` 从 on-call 轮值表读数据（由用户在 `https://corp.chickenlittle.io/oncalls/` 的界面设置）：

```python
def alert_team(bot: ChannelzBot, team: Team, message: str):
    team_metadata = get_team_metadata(team)
    bot.send_message(users=[team_metadata['on_call_user']], message=message)
```

- 若 `on_call_user` 无效，`send_message` 抛：`Error: Cannot deliver a Channelz message to '[@gooseyloosey]' because '@gooseyloosey' has been deactivated.` —— 准确，但 Goosey Loosey 离职后用户不知怎么修。于是加 upfront validation：

```python
def alert_team(bot: ChannelzBot, team: Team, message: str):
    team_metadata = get_team_metadata(team)
    if not channelz_user_exists(team_metadata['on_call_user']):
        error_message =
            f"Cannot send alert '{message}' to team {team}'s on-call: " +
            f"On-call employee {team_metadata['on_call_user']} doesn't exist. " +
            f"Update the team's on-call rotation at {ON_CALL_BASE_URL}/{team}."
        raise ValueError(error_message)
    bot.send_message(users=[team_metadata['on_call_user']], message=message)
```

> [!warning] 原文示例符号笔误
> 上文 `[...']` 系 PDF 文本抽取中的引号错位，正确应为 `['on_call_user']`；笔记保留抽取原样并标注，照抄运行需修正括号/引号。

- 输出（这条更高层 API 更完整地捕获了调用者意图）：

```
Cannot send a Channelz alert to team 'barnyard-friends'. On-call user
'@gooseyloosey' doesn't exist. Update your on-call rotation at https://
corp.chickenlittle.io/oncalls/barnyard-friends.
```

##### Repackage Errors（p82）

> [!warning] upfront validation 的两个问题
> ①**昂贵**——多一次与 Channelz API 的往返；②更重要的是它**重复了 Channelz API 内部已在做的 edge-case 检查**（如账号是否停用）。而停用信息仍是可执行的——比如员工改名换了 handle，就要另做修复。

- 改用**重新打包依赖抛出的错误**：

```python
def alert_team(bot: ChannelzBot, team: Team, message: str):
    team_metadata = get_team_metadata(team)
    try:
        bot.send_message(users=team_metadata['on_call_users'], message=message)
    except ChannelzUserNotFoundError as error:
        error_message =
            f"Cannot send a Channelz alert to team {team}'s on-call: " +
            f"On-call employee {team_metadata['on_call_user']} doesn't exist. " +
            f"Update the team's on-call rotation at {ON_CALL_BASE_URL}/{team}."
        raise ValueError(error_message) from error
```

- `raise ... from error` 是 Python 的**链式异常（chained exceptions）**，保留内层错误；很多语言有类似机制。输出：

```
ChannelzUserNotFoundError: User @looseygoosey's account has been deactivated.
The above exception was the direct cause of the following exception:
ValueError: Cannot send a Channelz alert to team 'barnyard-friends'.
On-call employee '@looseygoosey' doesn't exist.
Update your on-call rotation at
https://corp.chickenlittle.io/on-calls/barnyard-friends.
```

> [!warning] 原文前后不一致（不替它圆）
> 同一 handle 在前文是 `@gooseyloosey`、此处变成 `@looseygoosey`；`on_call_user` 在 `try` 里写成 `on_call_users`；URL 在 `oncalls` 与 `on-calls` 间摇摆；章节标题写 "Case Study Introduction/Provide Context(p76)" 而 TOC 中 Case Study Introduction 记为 p75。这些都按语料照录并标注为不一致/笔误。

- 消息更长，但包含用户可能想知道的一切；Observability 因此请 Elise 在 SDK 里提供**具体错误**，好让他们这么做。

#### Raise Programmable Errors（p83）

> [!note] 核心考点：让错误可编程
> 开发者拦截错误要三招，针对三类**运行时错误**（System、Preconditions Not Met、User's Invalid Arguments）：①抛具体错误；②按场景类别分组异常；③加 metadata。注意：**Assertion 与 Developer's Invalid Argument 可以共用一个异常类型**——它们在开发期处理，不该围绕它们建运行时自动化。

##### Raise Specific Errors（p83）

- 泛化类型（如 Python `ValueError`）让客户无法定制自动化、也无从告诉用户该做什么。建运行时错误要**具体**，如 Channelz 的 `ChannelzUserNotFoundError`。
- 自省：Observability 团队刚被批评「要具体」却抛了 `ValueError`——他们虽不是平台团队，但其组件外也可能包界面/中间件，所以应养成习惯抛**具体的运行时错误**，如 `OncallNotFoundError`。
- 设计原则：**把运行时错误（System、Preconditions Not Met、User's Invalid Arguments）设计成可嵌套的，让代码能在其上继续构建。**

##### Group Errors According to Scenario Category（p84）

- 开发者可能想写**按类别通用**的处理器：System 错误一律显示「Something went wrong. Try again later.」；User's Invalid Argument 则可能直接回显消息。
- 用**继承层次**给每个场景类别一个基类。可用内置类型一部分：Python 用 `ValueError` 表示任意 Invalid Argument、`RuntimeError` 表示 system。但内置不够表达：`ValueError` 不区分 User's 与 Developer's Invalid Argument，而后果截然不同（用户要「联系支持」而非「改输入」）→ 为每类建类，可子类化 `ValueError`。
- 非 OO 环境：用**错误码分组 + subcodes 标识具体失败**。标准常常不够好，需自建。HTTP 把客户端错误归到 400 级，像 `ValueError` 一样无法表达是用户还是开发者造成的；但对某些 Preconditions 有帮助码，如授权失败。

##### Keep Information Around for Diagnostics（p84）

> [!note] 核心考点：信息链（information chains）
> 写好错误消息需要保留大量信息，靠细致与良好代码组织——**第一个不往下传信息的开发者就断了链**。三条信息链实践：

**① 传递高层抽象（Pass around high-level abstractions）**：别传一堆碎片，传打包好的抽象（如 `Employee` 对象而非名字/职位/handle 分别传）。

```python
# 断链：维护者想改进 send_message 的诊断就得先重构，可能干脆放弃
def foo(bot: ChannelzBot, employee: Employee):
    bot.send_message(users=[employee.channelz_handle])

# 保链：给实现者更大灵活性
def foo(bot: ChannelzBot, employee: Employee):
    bot.send_message(employees=[employee])
```

- 这牺牲了调用方灵活性——调用方拿不到 `Employee` 怎么办？用场景裁决：真要给非员工发消息吗？大概不用；遗留代码没 Employee 对象？也许有——可加一个接收原始 handle 的 legacy 版 `send_message` 作「逃生舱」，直到重构完成。

**② 加结构化 metadata（Add structured metadata）**：把 metadata 作为异常的字段提供，大幅提升可编程性——**别让人去解析你的错误消息来提取数据！** 永远假设调用方可能想自己写消息，所以把你用到的 data 也放进 metadata。例：Observability 想取出缺失的 Channelz user → Channelz 给 `ChannelzUserNotFoundError` 加一个 `user` 属性。

**③ 保留额外上下文（Persist extra context）**：编译器这类分阶段数据转换架构中，可能过了几个阶段才发现错误，保留原始上下文至关重要。回到 LaTeX：lexer 把 `\\` 转成 parser 可读的抽象 token，parser 不需要空白/行号，所以 lexer **可以**剥掉它们——但**不该**。警告大概是在 lexer 吐出 hbox token、丢失原始源码上下文后抛出的；老编译器常有此问题。现代 lexer 保留足够信息，后期阶段就能给出更现代的体验：

```
This is at the end of a block of text. \\
                                       ^^
Unnecessary \\ to end a paragraph on line 2.
```

> [!info] 建议复习原书图表：第 86 页 - 改进后的 LaTeX 诊断输出
> 这是文本示例（语料无截图）。核心结论：**在报错点最大化「系统信息 + 用户场景信息」即可写出好错误——这正是可编程性的价值；三招的共同底色是「保持信息链健壮」。**

> [!tip] 一段收口（原文加粗）
> **Keep your information chains robust. Hang onto useful information for diagnostics.（保持信息链健壮，为诊断留住有用信息。）** 最好的错误出现在「一个代码点上有最多的系统与用户场景信息」之时，靠让错误可编程实现；可编程靠严谨地保持信息链活着 + 用结构化信息打包错误。剩下一个话题：**时机（timing）**。

#### Diagnose Early（p87）

> [!note] 核心考点：左移（shift left）
> 尽早给诊断叫 **shifting left**，对系统与用户都有好处。原则：**Shift left. Give diagnostics to your users as early as you can.**
> - 系统：切断无用代码路径，减少资源占用——对抵御 DoS 攻击可能关键；也保护代码不处理意外输入，防止数据丢失等 bug。
> - 用户：更省时间（IDE 里报错 vs 部署到生产才报错）；反馈快时用户更记得自己做了什么、更确定正确的动作。

- **四种左移技巧**：①static validations；②validate upfront；③let them test；④request user confirmations。前两种工程师广泛实践，后两种常被忽略——作者来此就是要推广全部四种。

##### Do Static Validations（p87）

- 静态验证**便宜**、无需深挖或网络调用；动态验证要更多工作/context。原则：**把便宜检查与昂贵检查分开，便宜的尽早且频繁地做。**
- 静态类型检查与 linter 大家熟悉，产品里也一样：表单输入时找便宜手段尽早拦住最常见错误，并**inline 提示**要改什么。邮编可按国家的正确长度校验；信用卡号、UPC、ISBN 有**校验位（checksum digits）**，防拼写与换位错误。左移的同时提高确定性——校验位失败说明「不是库里没有，而是**根本错了**」。

##### Validate Upfront（p88）

- upfront validation 既是「更可执行、更易懂的消息」工具，也是左移工具。
- **洗衣店类比**：洗完衣服才发现只有一台烘干机在线、还被订了好几小时——门上贴个告示就能省下一堆又湿又发霉的衣服。
- 转账时**先验证目标账户有效，再从源账户扣款**。多步骤流程（洗衣、转账、洗钱）都受益于 upfront validation。

##### Let Them Test（p88）

> [!warning] 平台工程师最常忽略的用户场景：测试
> 他们只想到客户成功使用生产产品，却没想到客户为到达那一步要经历的各种试用。若你在做开发者服务，造一个 **fake** 会让客户爱上你、也更快被采用。

- **Fakes** = 生产系统的高保真版本，尽量与生产路径共享代码，但抄近路避开 flaky 运行时依赖（数据库、在线服务），让测试更快更稳。
- Channelz 应为 messaging API 造 fake，理想上：①内存/轻量本地进程，供用户在测试环境与本地开发机测试；②允许用户传入一批 users/channels 来测各种用到 API 的代码；③尽可能多场景表现得像生产服务。
- **真实案例 Stripe**：提供流行的 "test mode"，可做逼真交易而不真转账。传特殊信用卡号可诱发各种 Invalid User Argument 与 Precondition 错误——`4000 0000 0000 9995` 模拟 `card_declined` 带 `insufficient_funds` subcode。Stripe 用户在 test mode 花的时间远多于生产（写集成测试、测 UI）；商户可手动把这些 magic numbers 填进卡号表单看网站行为。**Fakes 把错误左移到开发者还没真正鉴权或提交生产请求之前。**

##### Request User Confirmations（p89）

> [!note] 核心考点：确认（confirmation）
> 确认是 app/平台里的**路障**，帮用户核实自己做对了；**比 warning 响，但不如 error 侵入**。当启发式逻辑发现输入古怪时出现，解释为何意外/危险，给改正或确认的机会。
> - Google "Did you mean"：搜 "compture" 的用户可能真指叫 **Compture** 的乐队，所以不能直接报错，而要**事先报告怀疑**。
> - 填完几页表单后，展示即将提交内容的 **summary** 供核对。

- 确认让你在「不跑完整个系统就无法确定用户错了、但能给出最佳猜测」时也能左移。
- **常见手法：dry run + confirmation**。股票交易 app 用「股数 × 当前股价」显示将花多少钱。
- **Channelz 复杂 dry run（retry policy）**：

```python
ChannelzBot('@bippity_bot')
    .with_retry_policy(
        backoff_coefficient=2.0,
        initial_interval_seconds=10, max_interval_seconds=600)
    .send_message(...)

# Too spammy!
.with_retry_policy(backoff_coefficient=1.0, initial_interval_seconds=1)
```

- 每秒重试、永无止境会造成意外 DoS式攻击 → 流量被限流。Elise 用启发式警告模拟该 policy 并标记坏行为：

```
Your retry_policy (currently initial_interval_seconds=1, backoff_coeffi
cient=1.0, max_attempts=Infinite) will result in 601 attempts in 600 sec
onds. This exceeds our limit of 50. You may ignore this by
adding .ignore(Errors::RetryPolicySpamminess) to your policy.
```

> [!warning] 确认的边界（易错点）
> Elise 对精确启发式并不百分百确定，但可快速帮助用户、临时拦住开发；若猜错了用户会抱怨，再**上调阈值**。开发工具里 `--force` flags 覆盖确认。确认**非万无一失**——用户可能随手确认或复制 `--force`，所以**别用它挡你真的不能接受的输入**。多数开发者习惯绝对（能/不能）；想到**中间态「大概错了」**会极大释放界面的丰富性与表达力。

- 本节收口：左移的收益；因左移有时无法做完整完美验证，用 fakes、启发式确认、checksum 等静态检查尽早拦住常见/重要的错误。

#### Chapter Summary（p90）

> [!abstract] 本章结论
> 写下一条诊断前，先把焦点转到**用户体验**：他们知道什么、需要知道什么、该做什么。若是错误，先归入场景类别——System / User's Invalid Argument / Precondition / Developer's Invalid Argument / Assertion——这有助于构造 metadata 与消息。
> - 消息里：**给 context**（回显正在做的操作与传入的坏数据）；用产品**面向用户的 ontology** 里的概念；**建议动作**，若不唯一就给出替代项。
> - 从 **interface boundary** 抛错，更能做到上述各点；给开发者足够 context 与结构，让他们能做事；把错误组织成**层次**，为开发者提供通用与具体两种服务其用户的方式。
> - 为常见/重要场景创造性地左移：确认、静态检查、fakes。

#### Exercises（p91）

> [!note] 练习（假设在电商 app 工作）
> 用户填购物车并结账，app 通过 `submit_order` API（字段：user ID、shopping cart ID、credit card CVV）——移动客户端能在上传前做**静态验证**。

| # | 题目 |
|---|---|
| 1 | 上网搜 "Windows Blue Screen of Death Evolution"，看几十年来 Windows 团队如何改进错误消息。(a) 判定其消息针对哪些 persona；(b) 分析视频后段 Windows 11 的消息对你所选 persona 如何 |
| 2 | 无效 user ID 与无效 shopping cart ID 属于哪类错误场景？ |
| 3 | 无效 CVV 属于哪类？ |
| 4 | 空 CVV 呢？ |
| 5 | 为「缺失 CVV」写一条面向终端用户、可执行的错误消息 |
| 6 | 购物车 24 小时后过期并被自动删除；用户向已删除购物车加东西以恢复会话时抛哪类错误？ |
| 7 | 如何把这个过期购物车错误左移，让用户不必重新找齐每件商品？ |

#### Answers（p92）

| # | 参考答案 |
|---|---|
| 1 | Windows 11 消息原文："Your device ran into a problem and needs to restart. We're just collecting some error info, and then we'll restart for you. For more information about this issue and possible fixes, visit https://www.windows.com/stopcode. If you call a support person, give them this info: Stop Code: SOME_ERROR_CODE." 面向**终端用户**并给清晰动作；用 URL 是强技巧（可保持更新、放细致指引）；末尾 stop code 明确框给 **IT 专业人士**，暗示**两个受众**，但没太努力帮后者（他们大概会自己上网查，比如找 crash dump） |
| 2 | 无效 user ID / cart ID 是 **Developer's Invalid Argument**；但用户未登录导致空 user ID 是**用户可行动的 precondition 问题** |
| 3 | 无效 CVV 是 **User's Invalid Argument** |
| 4 | 空 CVV 表面是 User's Invalid Argument；但构建良好的客户端应静态检查空字段并在连服务器前提示填写，因此 API 可把它当 **Developer 问题**——把「漏字段」凸显为 bug（如客户端忘了传 code） |
| 5 | 红框高亮坏 CVV + tooltip："Please enter your credit card's security code. For Visa, Mastercard, and Discover cards, this is a three-digit number that typically appears on the back. American Express cards have four-digit numbers that usually appear on the front." |
| 6 | 过期购物车是 **precondition**、用户可行动。实现须让 API 能区分无效 ID（开发者问题）与过期；例如过期购物车用**软删除**而非彻底移除（这种做法叫 **tombstoning**） |
| 7 | 在购物车过期**之前**给客户发邮件或推送提醒他完成订单 |

#### 复习检查清单

- [ ] 1. "PC Load Letter?" 为何是「对错 persona」典型？"PC"/"Letter" 各指什么？LaTeX `Underfull \hbox (badness 10000)` 真正要修什么？作者用哪组数字论证诊断价值？
- [ ] 2. Google "did you mean" 做对哪两件事？为何说「为 edge case 花数千万美元」？为何「诊断可能是最重要的界面」、agent 如何照亮这点？
- [ ] 3. [[错误诊断]]场景要覆盖哪三端？本章六件事是什么？第 8 章负责什么？
- [ ] 4. 错误分类的**五大类**及示例（表 3-1）分别是什么？表 3-2 中每类的修复时机与常见修复为何？为何 assertion 在生产是灾难、不能依赖它？
- [ ] 5. 除以零案例：为何是 Assertion？`recent_average_for_metric` 四种成因各属哪类（表 3-3）？写诊断消息时用户想知道哪两件事？
- [ ] 6. Channelz 设定：Elise/Deng 角色、channel/handle 规则、`send_message` 签名？Deng 为何要补失败场景？
- [ ] 7. Provide Context 三步是什么？`@dneg` 与 `@buckcluck` 各说明哪步？`@foxyloxy` 最终改写消息是什么、暴露了什么 bug？三条 context 问题是什么？
- [ ] 8. 默写 before/after 对比：`@barnyard-friends` 的 before 与两个 after 版本？「消除搜索空间」为何防止流失？
- [ ] 9. 为何在 interface 层抛错？upfront validation 与 repackage errors 代码思路、`from error` 作用？upfront 的两个问题与三处原文不一致是什么？
- [ ] 10. 可编程三招是什么？哪两类错误可共用异常类型、为何？为何运行时错误要「为嵌套而设计」？`ValueError`/`RuntimeError` 分组不足与 HTTP 400 例子为何？
- [ ] 11. 三条信息链实践是什么？`Employee` vs `channelz_handle` 断链/保链说明什么？为何加 structured metadata？LaTeX lexer 剥掉空白为何错、`^^` 输出说明什么？
- [ ] 12. "shift left" 对系统与用户各有什么好处？四种左移技巧是什么？邮编/checksum 为何既左移又提高确定性？洗衣店/转账说明什么？
- [ ] 13. fake 定义与 Channelz fake 三条理想特性？Stripe magic number `4000 0000 0000 9995` 模拟什么错误？
- [ ] 14. 确认与 warning/error 的强度差异？retry policy 的 601 次/600 秒、上限 50 说明什么？`--force` 与「中间态『大概错了』」各说明什么？
- [ ] 15. 五道电商练习答案要点（user ID vs 空 ID、无效 CVV vs 空 CVV、tombstoning、提前邮件提醒）？
- [ ] 16. 本章总结要求：消息里要给什么、如何从 interface boundary 抛错、如何组织错误层次、如何创造性左移？

## Part II. Deliver（p93）

> [!abstract] 本片主线（Part II / 第 4–5 章）
> 一句话立场：**用用户来验证你的产品（Validate your product with users）**。作者用两个极端做对照——社交媒体公司靠 news feed 把实验分发给小比例用户、快速 A/B；自动驾驶创业公司要多年迭代、把致命事故率压到 **99.999999%** 以上的里程才敢出货。两者毫无共性，唯一的共同点是**都在验证产品**。本片按时间轴切两半：**出货前**（第 4 章，自己当第一批用户）与**出货后**（第 5 章，听真实用户怎么说）。

> [!warning] 页码体系与语料形态（先读）
> 本片标题一律用 **PDF 页码 pXX**（= TOC 页码）。书内印刷页码比 PDF 页码小 22（例：PDF p95 印为书内 p73；PDF p150 印为书内 p128）。语料 `pme_c2.txt` 中**所有插图只保留图注文字，没有图像本体**——凡关键图处按规范插入 `[!info]` 索引并概括结论，并如实标注「语料仅含图注」。飞轮（The User Support Flywheel）在原文是**文字阐述，语料未保留图或图注**，已如实说明。

| 章节 | 时间点 | 手段 | 核心动词 |
|---|---|---|---|
| 第 4 章 Experiencing Your Own Product | **出货前** | 测试、写文档、摩擦日志、samples | 自己假装成用户，**给产品施加压力** |
| 第 5 章 Keeping Up with Users | **出货后** | 反馈、实验、指标 | 建 [[数字孪生]]，**持续听与量** |

---

### 第 4 章 Experiencing Your Own Product（p95）

> [!abstract] 章首题记与立场
> 引 Donald Knuth：新系统的设计者必须同时是实现者、**第一批大规模用户**，还应写出第一版用户手册；「若非我全程参与这些活动，数以百计改进永远不会发生，因为我根本想不到、也体会不到它们为何重要。」章末落点：**做自己的第一个客户（Be your own first customer）**——早期、廉价、无害地验证产品。

> [!note] [[Dogfooding]]（吃狗粮）定义与出处（p95）
> 团队成员使用自己的产品即 dogfooding。该词 1990 年代在 **Microsoft** 流行，源于 "eating your own dogfood"，比喻人们为测试自家产品愿意做到何种程度（用最新版本的操作系统与编译器）。

> [!warning] 现实困境与破法（p95–96）
> 痛点：产品没规模、没有热情的 beta 用户，用户有别的优先级、可能不碰设计中最危险的部分，而你有 deadline，于是倾向**出货未经验证的东西**。破法：先找**更容易触达的用户**——自己、队友、公司同事，他们分享产品的成功、天然有动机帮你。即便不在目标 persona 内，只要团队了解用户群、愿意「shoe-shift」（换位假装），dogfooding 依然有效。

**现实中如何「假装」的原文例子（p96）**：农业技术公司可以**买下自己的农田**测试产品；不现实就在温室、实验室或电脑上模拟；或者**雇一位真正的农民**拨出一块地做实验。

> [!note] Dogfooding 的三大优势（p96，须能默写）
> 1. **更早**——在发布给外部员工之前就能进入产品生命周期。
> 2. **更便宜**——测自己、找同事沟通的成本远低于找终端用户。
> 3. **无副作用**——不会对真实用户造成不良影响，也不会侵蚀信任。

| 本章 dogfooding 的四种形式（p96） | 做法 | 带来的压力 |
|---|---|---|
| [[场景测试]] scenario tests | 写代码 mirroring 真实使用 | 走真实用户流程 |
| 写 usage guides 文档 | 铺陈「用起来是什么样」 | 提前预警问题 |
| [[Friction Logging]] 摩擦日志 | 记录体验中的困惑与阻碍 | 既激励自己去 dogfood，又产出更有用的反馈 |
| Samples 样例 | 创建（适用产品的）样例并测试 | 结合测试、文档、摩擦日志 |

> [!tip] 复习钩子
> 作者特意点明：**文档与自动化测试传统上不算 dogfooding**，但做好了就含有大量「假装成用户 + 给产品施加有用压力」的成分。第 4 章四种形式都扣住这句。

#### Tests as Dogfooding（p96）

> [!note] 核心结论（p96–97）
> 一旦要写代码，**写测试是体验自家产品的最佳方式之一**。引 Kent Beck：「TDD 旨在消除开发中的恐惧（eliminate fear）」，而减少恐惧的最佳办法是写**与生产环境高保真（high fidelity）**的测试。

- TDD 先写测试再写实现，但**测试的依据不能来自实现**（实现还不存在；若存在会造成 *implementation bias*——断言代码「做了什么」而非「应该做什么」）。
- 因此**唯一有效的灵感来源是用户场景（user scenarios）**——在被自己的实现带偏之前先写测试。

**用精选的自动化测试，我们要做到（p97）**：① 验证关键场景正确性；② 打磨 edge cases；③ 记录预期用法；④ 强迫自己想清楚在造什么；⑤ 造出可反复运行的持久价值。

##### What Kinds of Tests Should You Write?（p97）

> [!note] 两个基本术语（p97）
> - **Mocks**：非功能性占位符，用来验证依赖是否以特定方式被调用（verify that dependencies are called in certain ways）。
> - **Fakes**：复杂功能的简化替代品。例：**SQLite**（基于本地文件的 SQL）可作为真实 SQL 数据库的 fake。

> [!abstract] 系统风险 vs 产品风险（p97）
> **System-oriented tests** 降低系统风险（bug、不可靠、不能扩展）；**Product-oriented tests** 降低产品风险（用户无法完成任务）。目标是测试套件**高效地同时找两类问题**——作者观察：许多团队**严重低估 product-oriented tests**。

> [!note] 测试类型按「产品压力（product pressure）」排序（p98）
> 产品压力 = 由用户**个人与集体可能采取的行动序列**所驱动的验证。下表从压力最小到最大：

| 测试类型 | 定义 | 依赖处理 / 备注 |
|---|---|---|
| Unit tests | 测小块代码（函数/类）；开发早期探测 edge case、编码契约 | 快、最内层循环；常用 mock；**不太针对**重要系统/产品 bug |
| Integration tests | 测多个组件，因为组件交互最易出问题 | 少 mock、多用真实生产代码，必要时调 fake；比 unit 更易发现产品问题 |
| [[功能测试]] Functional tests | 聚焦**单个特性**的产品行为 | 可用 fake 模拟其他服务/数据库；无 fake 才用 mock，但这是 **"bad smell"**（降低对测试的信任） |
| [[场景测试]] Scenario tests | 同 functional，但测**常见用户场景**而非具体特性 | 跨多个特性 / 用最常见输入集跑某特性；确保**整个用户任务能完成** |
| Load simulations | 用大量合成请求压测产品 | 请求应尽可能模拟真实条件（第 9 章详述） |
| [[端到端测试]] End-to-end (e2e) tests | 最全面的**面向用户行为**的自动化测试，也能发现意外的系统集成问题 | 本质是「不 stub 任何东西」的 scenario tests，通常含 UI |
| [[用户验收测试]] User acceptance testing | **真实用户**手动跑测试场景并报告问题 | 见摩擦日志 |

> [!info] 建议复习原书图表：第 99 页 - 图 4-1
> 图注：Test types, plotted by the amount of system and user risks that they uncover。核心结论：**没有任何一种测试类型同时最大化系统风险与用户风险的覆盖**——越靠产品压力高的类型越能抓用户风险，越靠系统压力高的越能抓系统 bug；因此**必须混搭**。语料仅含图注，无图像本体。

**选择测试类型的目标（p99）**：① 最小化最重要的系统/产品风险；② 确保 Discovery 阶段想出的关键场景被测；③ 用自动化**避免重复的**用户验收测试；④ 测试价值/编写工作量比高；⑤ 高信噪比（失败往往真有事）；⑥ 用 functional tests 覆盖重要 edge cases。

> [!note] 按风险分配（p99）
> - **系统风险高**的特性：加 load simulations、integration tests。
> - **产品风险高**的特性： disproportionately 投在 functional / scenario / user acceptance tests。
> - **e2e tests 两者皆宜**。判据：想清楚产品**最新颖、因而最可能坏**的部分是什么（换基础设施但语义不变 → 偏系统测试；成熟基建 + 新产品 → 偏产品风险）。

**只测用户关心的（p100）**——要避免的三类经典反例：

| 反例 | 为何该避免 |
|---|---|
| 依赖过多实现细节与 mock 的 unit tests | 代码演进时频繁要维护；作者有时在 functional tests 到位后**直接删掉**自己写的 unit tests |
| 断言过度具体的 "fussy" e2e tests | 产品界面一变就频繁失败 |
| 流量模式不真实的 load simulations | 导致朝着永远不会出现的场景做扩展和加固 |

> [!note] Netflix 贯穿案例（p100–103）
> 假设在 Netflix **web 团队**，主业是让首页展示可观看选项：一个剧集网格，每行一个主题（如 "Critically Acclaimed TV Shows"、"My List"），向下滚动出现更多行（如 "Classic Science Fiction and Fantasy"）。后续 Scenario / Functional / E2E 三节全部围绕它。

##### Scenario Tests（p100）

> [!note] 定义与价值（p100）
> 场景测试捕捉**真实世界的产品用例**，因为它们就是用户会做的事，所以极可能抓到重要 bug。可直接把 **Discovery 阶段的场景翻译为场景测试**（第 7 章）。它们逼我们**跳出单个特性、从用户视角看产品**；虽不能单独覆盖整个测试矩阵，但选得好可保证「漏出去的 bug 相对轻微」。

**场景测试倾向组合至少两类要素（p100–101）**：① 把用户流程中常一起出现的**两个或以上特性**组合起来（组件交互常是最 flaky 的部分）；② 用**最常见的输入类型**、以真实世界的数量级去跑。

> [!info] 建议复习原书图表：第 103 页 - 图 4-2
> 图注：A typical backend scenario test setup。核心结论：**后端场景测试用 fake 替掉外部依赖（影片/分布式数据库），但保留从首页到播放的真实动作序列**——用 simulated 的 Netflix library 后端图说明「不 mock 关键交互、但要能廉价重复跑」。语料仅含图注，无图像本体。

**原文 pseudocode——把 Discovery 场景直接写成场景测试（p100，Netflix 首页）**

```python
  # 场景：新用户打开首页 → 找到最热剧集 → 点击播放
  # 关键：断言用户可见行为，而非实现细节
def test_new_user_finds_top_show_and_plays():
    page = render_home_screen(as_new_user=True)      # 用 fake 后端数据
    link = page.find_link_by_semantic_tag("play_video")  # 语义标签，非第 N 个元素
    assert link.title == query_most_popular_show()   # 断言用户看到的内容
    assert click(link).starts_playback()
```

**其他场景测试例子（p102）**：① **滚动加载**——向下滚动出现新行（断言初次页面暴露 "Find addition/removal" 类链接，见 Answers）；② **新用户体验**——新用户首页应出现最热门剧集（用合成数据）；③ **续看**——用户回来时应能从上次断点继续。

##### Functional Tests（p102）

> [!note] Netflix functional tests 例子（p102）
> 功能测试聚焦**单个特性**的产品行为，可用 fake 模拟依赖。原文三类：
> 1. 渲染某个剧集条目；
> 2. **edge case**：用户 "My List" 为空时该行如何显示；
> 3. 点击条目里的各种元素——play、thumbs up、more info——确认各自页面正确渲染。
> **与 scenario tests 的关系**：scenario 测「任务能否串起来」，functional 测「单个特性的细节与边界」。

##### End-to-End Tests（p102）

> [!note] 定义（p102–103）
> e2e 像 scenario tests，但**更全面地覆盖系统与产品行为**；只给**最关键的任务场景**配 e2e。用 **headless browser**（无图形界面的浏览器）模拟真实点击，而非只测底层功能；数据库用 **pre-production / QA 环境**而非 fake。

> [!info] 建议复习原书图表：第 103 页 - 图 4-3
> 图注：A typical e2e test setup。核心结论：**e2e 跑在真实生产数据上（而非 fake），所以断言必须对内容变化有韧性**——不要硬编码「最热门影片」，而要在测试中**现查**；例：若最新一季是 *Squid Game*，就应出现在首页。语料仅含图注，无图像本体。

**e2e 能抓到的、scenario 可能漏掉的 bug（p103）**：① 每晚填充热门影片数据库的 job 没跑；② 新用户账号创建即将回归；③ UI 元素被无意隐藏；④ **延迟回归**——单次运行速度波动太大不足以做可靠断言，但可对若干次运行速度取平均，看某流程是否变慢。

> [!warning] e2e 的「硬惩罚」陷阱（p103）
> 断言与假设若不反映用户价值，e2e 会狠狠惩罚你：
> - 硬编码的 `sleep` 在繁忙测试环境里会超时 → 改用 **callbacks 或 polling** 等待。
> - 页面元素顺序被设计师调整就失效 → 用**持久的语义标签**（如 Netflix 页的 `play_video`、`more_info`）让自动化可搜索。
> - 频率可低于其他测试，但必须**能阻塞重要发布**。

##### User Acceptance Testing（p103）

> [!note] 定义与三大适用场景（p103–104）
> 给员工或志愿者一组测试场景在 **pre-production** 环境跑，要求通过后才能发货。场景：
> 1. **国际化与本地化**——不同语言/地区的母语者验证各种情境，工程师自己测会「头晕眼花」。
> 2. **合规标准**要求的测试。
> 3. **验证 LLM 输出**——尤其是 **red teaming**：用户以对抗心态诱导 AI 做它不被设计去做的事。

- 靠真人测试**慢且贵**，但既然执着于验证，当自动化测试还没就绪或不可行时，就该愿意去做。
- 自动化与文档都是 **"dual threat"（双重威胁）**：早期提供关键 dogfooding，后期持久地持续交付价值。

#### Documentation-Driven Development（p104）

> [!abstract] 定位（p104）
> 谚语「学最好的办法是教它」同样适用于产品：写文档是**一边教、一边了解产品并改进它**的绝佳方式。若写起来吃力，就找同事或 AI 助手合作——你提供技术内容与浸淫产品者的编辑洞见。核心是把 [[文档驱动开发]] 前移到产品周期早期、在修复成本尚低时暴露问题。文档草稿比测试**更早、更便宜**，甚至代码未写就能写。

**本节四个主题（p105）**：① 文档的局限；② 为不同用户场景（discovery / learning / usage）建不同文档；③ 帮用户找到文档并在场景间切换；④ 把写文档当 dogfooding。

##### Documentation Shouldn't Be Load Bearing（p105）

> [!warning] 文档不该承重（p105）
> 用户**宁愿不读**你的文档——找和读的时间本可用来完成任务；真读也是**选择性浏览**，不会从头到尾。别依赖文档给产品发现地图「兜底」（第 2 章）。

**三层用户知识（p105）**：knowns / known unknowns / unknown unknowns。

| 类别 | 含义 | 应对 |
|---|---|---|
| Known unknowns | 基于用其他类似产品的经验，知道该期待的特性/行为，即便没在你产品里直接体验过 | — |
| **Unknown unknowns**（常见三类） | ① 意外的危险行为；② 新特性；③ 使你有别于竞品的非标准特性 | 用 **signifiers**（通知、弹窗，第 2 章）提醒新特性与非标准特性；用**限制 affordances**（第 8 章）+ **确认**（第 3 章）防止有害行为 |

> [!note] 反直觉补充（p105）
> 即便用户几乎不直接看文档，**AI 助手会读你写的一切并转述给用户**——所以对复杂产品，文档依然不可避免且有用。

##### Scenarios for Documentation Readers（p105）

> [!note] 工程师的通病（p105–106）
> 包括作者过去的自己：要么完全不写文档，要么只写 **reference documentation**（按特性逐个解释）。但 shoe-shift 一下：你自己多久用一次 reference guide？用之前是不是先试了别的文档才退而求其次？

> [!abstract] 用户旅程三阶段各有文档需求（p106，第 2 章）
> - **Discovery**：用户（常是新手）知道目标，但不知**用哪个产品/特性**去做。
> - **Learning**：用户卡住了，需要加深产品理解、学可复用的概念，意图成为黏性用户。
> - **Usage**：用户知道用哪个产品/特性，但不知**怎么正确用**；可能是新手碰高级特性，也可能是老手。

> [!warning] C++ 教材的反面案例（p106）
> 作者大学第一门编程课用 Bjarne Stroustrup《The C++ Programming Language》第 3 版——**全面的参考书**，而他当时只在 discovery / learning 阶段挣扎、需要入门指引，却得到一章章炫技式的晦涩高级用法（advanced usage documentation）。「书可能是好书，但当时对我没用。」一位审稿人confides：因学习材料定位错误而**退学**计算机，后来回归成为 senior staff engineer 与专业 CS 教师。教训：**那是 reference guide，而我那时需要 getting-started guide——在需要 discovery/learning 时它优化了 usage**。

> [!info] 建议复习原书表格：第 106–107 页 - 表 4-1（Categories of documentation）
> 核心结论：**文档类型必须按用户旅程场景匹配**。语料保留了表格文字。完整映射见下表。

| 文档类型 | 对应场景 |
|---|---|
| Persona menu | Discovery |
| Scenario menu | Discovery |
| Getting started guide | Learning |
| Conceptual guide | Learning |
| Usage guide | Usage |
| Operational guide | Usage |
| Reference guide | Usage |

**Discovery 阶段（p107–108，Docker 案例）**：

- 先让用户判断是否目标 persona。**persona menu**：如 **lyft.com** 的 "Rider" / "Driver" / "Business" 标题。原则：**明确你瞄准哪些 persona，并为每个 persona 定制文档**。
- 再让用户判断是否覆盖其场景。**Docker 的 scenario menu** 列三条：① Fast, consistent delivery of your applications；② Responsive deployment and scaling；③ Running more workloads on the same hardware。
- **关键观察**：这三条标题**都没有 "container" 这个词**——不熟悉 container 的用户不会搜这个词，但会搜上面的说法。原则：**在用户所在之处与其相遇；区分「用户带着什么想法进来」与「他们需要学什么」**。

**Learning 阶段（p108–109）**：

- **Getting started guide**：推动用户从 discovery 过渡到 learning / usage，用 "learn by doing" 教学；用户希望分配最少的脑力去学产品（第 1 章），照步骤做比背概念容易。
- **Conceptual guide**：复杂产品需要它来教产品的 **ontology**（第 2 章的结构化产品词汇）。原则：**用 conceptual guides 教用户会反复使用的原语或概念**。
- **作者亲历**：他在把程序打包进 Docker container 时卡住，usage guides 帮不了他，读了一篇讲 Docker 原语的 conceptual guide 后学到 **container 可以彼此嵌套（nest within one another）**，问题迎刃而解。教训：文章要从其他文档**大量链接过去**、用**同义词**做搜索优化（用户可能带着不同 ontology 进来）。

**Usage 阶段（p109–110）**：三种 usage docs——

| 类型 | 作用 | 被找到的方式 / 特点 |
|---|---|---|
| **Usage guides**（how-to guides） | 一步步完成具体目标；为所有重要场景（north star scenarios）写 | 若用户知道任务不知特性 → 按任务命名/可搜（"Configure CI/CD"、"Deploy to Kubernetes"）；若知道特性 → 含特性名（"Building Compose objects"、"Containerize your app"）；也可从错误信息或产品本身进入。Docker 有 **tagging system**（"DevOps"、"Deployment"） |
| **Operator's guides**（troubleshooting guides / runbooks） | 用户首次遇到失败、身处陌生地带时用 | 应从**错误信息**可发现（第 3 章）；要**deep linkable**，如 `docs.docker.com/dhi/troubleshoot/#no-shell`、`…/#no-package-manager`，让支持人员、错误信息、自动 bot 能指向具体补救；**链接要稳定且更新** |
| **Reference guide** | 针对单个特性/概念，讲细节、corner cases、高级用法 | usage guides 链接过去；如同 functional tests 覆盖 reference guide 提到的全部内容 |

> [!note] 文档类型与测试类型对应（p110）
> - scenario / e2e test ≈ usage guide 或 operator's guide 条目。
> - 某特性的一组 functional tests ≈ 测 reference guide 提到的全部内容。
> - 实操建议：**对照场景测试，检查是否缺对应 usage guide，反之亦然**。

> [!abstract] The web of documentation（p110–111）
> 引 Don Norman：「学习应发生在需要之时、学习者有兴趣之时。」用户并非 discovery→learning→usage 一条直线，而是**无缝滑移**——discovery 选定产品后变 learning，usage 打开新麻烦后又变 discovery，一出事就被扔进 operator's guide。因此**文档必须大量互相链接、并从产品链接过去**，构建「面包屑小径」把用户从 usage/troubleshooting 升级到 learning。原则：**Build a web of interlinked documentation**.

##### Writing Documentation as Dogfooding（p111）

> [!note] 核心技巧（p111）
> **Measure the quality of a feature's interface by how short the usage guide would be.**（用一个特性的 usage guide 有多短，来衡量其界面质量。）

- **开源工具案例（p111）**：写 getting started guide 教人安装包时，shoe-shift 到**全新环境从零安装**，结果不断报错，才发现开发几周里累积的一堆工具与环境变量。指南越写越长 → 不满之下**改发一个把所有依赖打包进去的 container**，删掉那些恼人步骤、换成简短运行指令。
- **SaaS on-call 案例（p111）**：支持了几个进程 OOM 的用户后写 runbook，意识到**若让用户自己设资源限制就能完全避免**。runbook 照发，但随后通过加配置去**拆掉对它的需求**。

**把写文档纳入开发流程的四种做法（p111–112）**：

1. **设计前先写 persona / scenario menus**。Amazon 著名做法：项目一开始就写**假的新闻稿（fake press releases）**，预测发布后如何对外沟通、向用户解释价值主张。这种 "marketing-first" 有助于理解目标 persona、评估产品价值。
2. **早期就写 usage guides**，边用早期版本边写，记下多余步骤与棘手决定，在修复成本尚低时抓可用性问题。
3. **写 conceptual guides** 让团队对齐关键抽象的精确描述；若费劲就考虑**改名或重构**；若概念不像用户该关心的，也许要呈现更高层东西。
4. **强迫自己解释如何排查你这个特性允许发生的问题**——修安全问题可能比记录、沟通、支持遇到它的客户更便宜。

> [!tip] 理想体验前置法（p112）
> 写任何代码前，向未来用户**描述理想产品体验**并分享给队友，然后让项目做所有必要的特性使这份文档成真。这就是把 [[文档驱动开发]] 早期而深度地嵌入开发流程。即便产品不发文档，**写假文档**也能聚焦同样场景、让 dogfooding 更有吸引力。

#### Friction Logging（p112）

> [!abstract] 定义与动机（p112–113）
> **Friction log** 是你使用产品时写下的**非正式文档**，报告遇到的任何困惑或阻碍；写完交给负责的工程师或 PM。它把 dogfooding 的精力导向有用之处，「有一份短文档要交付」本身就能激励你继续。作者学自 **Stripe** 的文化：时任 CTO **David Singleton** 每年花几周写摩擦日志，覆盖产品各角落与内部基础设施。

> [!note] David Singleton 的「卧底」案例（p113）
> 他 dogfood 作者正在建的内部 **Workflow Engine** 那一周令团队非常兴奋。他甚至**「卧底」**——通过其他工程师在 support channel 里提问，以便在团队不知道「工程 VP 在问」的情况下理解支持体验。他的摩擦日志**积极且建设性**：既改进了产品、激励了团队、维持了全工程部门友善的摩擦日志文化，也让他自己跟上了产品与基础设施。

##### Writing Friction Logs（p113）

> [!note] 格式三步（p113）——用场景引导信息流
> 1. **介绍你所代表的 persona**——你是新产品用户吗？有哪些 prior 会影响体验？
> 2. **表达你使用产品的意图（intent）**。
> 3. **正文**概述你体验中最重要的部分。
> 目标是**报告体验**，产品团队自行决定怎么用。

**原文范例——Instagram 上传静音视频的摩擦日志（p113–114）**：

| 要素 | 原文内容 |
|---|---|
| Persona | "I'm Drewbie (Drew + Newbie)"，Instagram 新用户，但用过 TikTok |
| Intent | 想上传一个**关掉声音**的视频 |
| 经历 1 | 在 iPhone 上开帖；因没授权整个照片库，点进 "manage privacy" 选一个视频授权，再选一次才选为帖子；疑惑为何没有别的应用那种 streamlined flow |
| 经历 2 | 看到一排图标含麦克风，点了以为能静音，结果弹出带播放键和 "tap to add audio" 的 scrubber——**不是预期的** |
| 经历 3 | 没看到有用图标，乱玩时**右滑**才发现屏幕外还有更多图标 |
| 经历 4 | 终于看到 **loudspeaker** 图标可静音；这部分 super straightforward，还注意到很酷的 **voice boost** 功能将来可用 |

> [!warning] 描述而非开处方（p114）
> 作者刻意**只描述体验、不给规定性建议**。理由：Instagram 团队更懂什么可行/可取；若要处理「不易发现的 loudspeaker 图标」，他们可以把图标排成两行，或让某个图标**半露在屏幕边缘**暗示可滚动。摩擦日志员的职责**只是引起对问题的注意**。若直接说「你应该排成两行」，对方可能觉得你在替他们做工作、替他们定 roadmap，或否决这个具体想法而不再头脑风暴其他选项。**你越不认识为之写日志的团队，越要谨慎**。同时**穿插表扬**（"voice boost"、straightforward 的部分），让摩擦更突出、让团队知道哪些做对了。写完交给团队，预期他们会筛选并 triage 行动项。

##### Receiving Friction Logs（p114）

> [!note] 该找谁写（p115）与收到后怎么做
> 可考虑的人：**你自己**（戴上新手帽）、**早期采用者**（请他们写）、**新队友**（作为熟悉产品细节的上手方式）、**开发者/设计师/数据科学家等**（组织社交式产品使用，如 "bug bashes" 或 hackathons）。

> [!warning] 收到反馈的三条纪律（p115）
> 1. **不要防御——当作礼物（treat it as a gift）**。知道用户真实体验的 ground truth 是金子。
> 2. **别让人开 ticket 或走任何流程**——设置门槛让人不愿花时间，也传递「他们的反馈不值得你花时间」的信号。
> 3. **闭环（close the loop）**——若摩擦日志带来改进，让对方知道，最好让其经理也能注意到（作者公司有 "kudos" 系统）。
> 4. 若团队不堪重负，**别迁怒信使（don't shoot the messenger）**——在 triage 产品改进时自行处理时间紧张。

##### Friction Logging Culture（p115）

> [!note] 文化规范（p115–116）
> 摩擦日志应是**安全空间**：你自由评论/挑剔别人的产品，接收方团队也能自在决定**是否、何时**优先处理。双方各司其职时互动通常很棒。

> [!tip] 引入技巧（p116）
> 若还不是规范，可利用「这是互联网上现成的实践」这一点——作者引入现公司时**引用已有博客**解释自己在做什么，反响很好，很快别人也开始写摩擦日志。原则：**-friction logging 应作为产品流程的一部分主动去 solicitation（征求）**。

#### Samples（p116）

> [!note] 定义（p116）
> **Samples** 是展示产品常见应用的**参考样例**。并非所有产品都适用，但生产力、创造力、产品开发类应用常受益。以 **Excel / Google Sheets** 类电子表格为例。作者称：做得好时，samples **优美地把测试、文档、摩擦日志三者合一**。

| Samples 的种类（p116） | 类比 | 说明 |
|---|---|---|
| Feature samples | functional tests | 演示单个特性，如排序或筛选 |
| Scenario samples | scenario tests + usage guides | 演示一组特性服务于关键用户场景；如「办公用品预算表」既展示预算最佳实践，又对做用品预算的人直接有用 |

**写 samples 的五条建议（p116–117，以预算表为例）**：

1. **让 samples 接受自动化测试**以保持可用，并兼作 scenario / e2e tests：确保预算表格模板无错加载，测试可填入数字再检查剩余现金。
2. **具体化**，用具体场景与语言：预填数据用一家软件公司 **"iniTECH"**，配上像 **红色订书机（red staplers）**、**杀虫剂（roach killer）** 这类可信采购；用户从具体事物外推远比辨析 "item 1"、"foo" 等抽象词容易。
3. **教用户你为何做某些选择**，像代码注释：若面向表格新手，就加小标题并链接到讲**相对引用 vs 绝对引用**的文档。
4. **考虑 discovery 场景**——用户带着问题怎么找到对的 sample？若不知道解决问题的特性，就把模板列进**模板目录**，模板多时用**标签系统**、归入 "accounting" 或 "finance"。
5. **写 sample 时同步做摩擦日志**，把体验反馈回产品；若由别团队写 samples，欢迎他们报告摩擦。

#### Chapter Summary（p117）

> [!abstract] 第 4 章要点（p117）
> - 在设计与开发全程，**想尽办法使用产品、给它施加产品压力**，确保它扛得住真实世界使用。测试、写文档、分享摩擦日志都是有效方式。
> - **测试并非生而平等**：有的偏产品测试、有的偏系统测试。[[场景测试]] 与 [[端到端测试]] 可靠地记录产品并保证持续可用，[[功能测试]] 补全覆盖。
> - **文档也各司其职**：用户旅程不同场景需要不同类型文档；usage guides / getting started guides 是结构化试用产品的好方式，早期 conceptual guides 帮团队打磨想法与产品沟通策略。
> - **摩擦日志**是从同事那里获得**可行动、坦率、体验式反馈**的绝佳方式。

#### Exercises（p117）

| # | 题目（p117–118） |
|---|---|
| 1 | 选一个你感兴趣的 Wikipedia 页面和其中一行，找到该行的原作者，用摩擦日志记录你的体验 |
| 2 | 读作者在问题 1 答案中的摩擦日志；假设你是 Wikipedia 开发团队新人、负责处理反馈并打磨 UI，你会收集哪些信息、调查哪些改进？ |
| 3 | 你在 **WikiBlame** 功能组补测试覆盖（进入方式：Wikipedia 页面 → "View History" → "Find addition/removal"）。做一个含至少两个最重要场景测试的测试计划，假设框架可模拟 UI 交互 |
| 4 | PowerPoint 的 "Animation" 功能让演示者逐次点击逐步显示内容；其 usage guide 有一节叫 "Animate or make words appear one line at a time"。按文档三大用户场景，为何这样措辞？ |
| 课后作业 | 记录你正在做的某样东西；若还没造出来，就按想象中的重要用户场景写文档；若已存在，自己走一遍推荐流程并照体验写文档 |

#### Answers（p118）

| # | 参考答案要点（p118–119） |
|---|---|
| 1 | 作者的 **Wikipedia 摩擦日志**：persona 是 "Drewbie" 软件工程师、主要当读者、很少编辑、不熟悉 power-user 工具；intent 是想联系原编辑处理一个坏链接。经历：点 "View history" 格式不可用、无 "blame" 按钮；"View source" 也没用；"Find edits by user" 因不知用户名失败；**Google 告诉他点 "Find addition/removal"**；在 WikiBlame 页搜短语，看到 "Comparing differences … between 210 and 211 … 196:OO / 210:XX" 等看不懂的内容，最后在底部找到 "Insertion found … here"；点 here 找不到用户名，一分钟后才发现是 **IP 地址**（匿名编辑），「若标成 Author 会更清楚」。要点：记录 persona 与 intent、报告体验而不过分开处方 |
| 2 | 团队可能**忽略 "blame" 反馈**（只有软件工程师 persona 会用这术语）；更愿意清理晦涩的 "Comparing differences" 文案；把 IP/用户名标成 author 是**直接的可用性胜利**（尤其匿名编辑常见） |
| 3 | 两个测试：① **主流程**——建一个含几次编辑的简单测试页，渲染 View History，搜 "Find addition/removal" 并提取到 WikiBlame 的链接，填入搜索词、模拟点 Start，对结果做轻量验证（详细结果由 functional tests 覆盖）；② **可扩展性**——看 Taylor Swift 这类热门页有多少编辑，程序化生成一个编辑历史同样长、编辑散布各处的测试页，发起查询确保**在 timeout 内完成**并返回正确数量的编辑 |
| 4 | "Make words appear one line at a time" 是帮**不知道 "Animate" 术语**的用户找到文档，服务 **discovery** 场景；"Animate" 则面向**已知所需特性**的用户，服务 learning / usage 场景 |

#### 复习检查清单

- [ ] 1. [[Dogfooding]] 的定义与出处？三大优势？农业技术公司「假装」的三个具体做法？本章四种 dogfooding 形式是什么？
- [ ] 2. TDD 为何不能从实现推导测试？Kent Beck 的原话是什么？「高保真」指什么？自动化测试要达成的五件事？
- [ ] 3. Mocks 与 Fakes 的定义与区别？SQLite 作为 fake 的例子说明什么？系统风险 vs 产品风险各指什么？
- [ ] 4. 默写按「产品压力」排序的七类测试及其依赖处理（尤其 functional 用 mock 是 "bad smell"）？图 4-1 的核心结论是什么？
- [ ] 5. 选择测试类型的六个目标？系统风险高 / 产品风险高的特性分别偏重哪些测试？e2e 为何「两者皆宜」？
- [ ] 6. 「只测用户关心的」三类名令禁止的反例各为何？作者为何有时删掉自己写的 unit tests？
- [ ] 7. [[场景测试]]为何易抓 bug？它组合的「至少两类要素」是什么？Netflix  backend 场景测试 pseudocode 的关键断言技巧是什么？
- [ ] 8. Netflix 的三个额外场景测试想法（滚动 / 新用户 / 续看）？[[功能测试]]的三类 Netflix 例子？两者分工如何？
- [ ] 9. [[端到端测试]]为何要用 headless browser 与 pre-prod/QA 数据库？图 4-3 的核心结论（对内容变化有韧性、现查最热门）？Squid Game 例子说明什么？
- [ ] 10. e2e 的「硬惩罚」陷阱有哪些？`sleep`、元素顺序各该怎么改？`play_video`/`more_info` 语义标签的意义？e2e 抓到的四类 scenario 漏掉的 bug？
- [ ] 11. [[用户验收测试]]的三大适用场景（国际化 / 合规 / LLM red teaming）？为何说是 "dual threat"？（p104）
- [ ] 12. [[文档驱动开发]]为何比测试更早更便宜？文档为何「不该承重」？三层用户知识是什么？unknown unknowns 的三类与应对手段？AI 助手为何让文档仍有用？
- [ ] 13. 用户旅程三阶段各需什么文档？C++ 教材反面案例的教训？默写表 4-1 的六类文档与场景映射？Docker scenario menu 三条为何不含 "container"？
- [ ] 14. Getting started / Conceptual / Usage / Operator's / Reference 五类文档各解决什么？Docker **嵌套容器**故事说明什么？operator's guide 的 deep link 例子？文档与测试类型的对应关系？
- [ ] 15. 写文档作为 dogfooding 的核心度量句是什么？开源工具 container 与 SaaS OOM 两案例？Amazon fake press releases 的做法？
- [ ] 16. [[Friction Logging]] 的定义、出处（Stripe / David Singleton）与「卧底」故事？写日志的三步格式？Instagram "Drewbie" 范例的 persona / intent / 关键经历？为何要「描述而非开处方」且穿插表扬？
- [ ] 17. 该找谁写摩擦日志？收到后的四条纪律（当礼物、别开 ticket、闭环 kudos、别迁怒信使）？如何把摩擦日志引入团队文化？
- [ ] 18. Samples 的定义与两类？五条写作建议里 "iniTECH"、红色订书机、杀虫剂、相对/绝对引用各说明什么？为何说 samples 三合一？四道练习与答案要点（Wikipedia 摩擦日志、WikiBlame 两个场景测试、PowerPoint "Animate" 措辞）？作者为何说自动化测试与文档都是 "dual threat"？

---

### 第 5 章 Keeping Up with Users（p121）

> [!abstract] 章首题记与立场
> 引 High Tech Strategies《The Innovation-Adoption Curve》：**改变的不是人，而是创新本身**；创新的成功取决于它如何演化以满足人口中越来越苛刻、越来越规避风险者的需求。章名「跟上用户」= 建立快速反馈循环。作者以 20 多年亲历论证**增量发布（incremental shipping）**的兴起。

> [!note] 作者的发布节奏编年史（p121–122，具体数字）
> | 时间 | 作品 / 公司 | 发布节奏与状况 |
> |---|---|---|
> | 2005 | Microsoft Visual C++ compiler | 首个 shipped bug：CD 分发，简体中文用户**必崩**；无 patch 渠道、下个版本数年后 → 只能在知识库发 workaround（编译前删某文件）。作者「最糟的 bug」 |
> | — | Windows 7 | 造了三年、仍用 CD；**没有 unit / feature tests**，靠测试工程师；但关键修复可打补丁 |
> | 2009 | Facebook | **每周部署**：周日夜 cut build，周二 release； paranoid 但 weekly |
> | 数周后 | Facebook platform team | 测试 hackathon，作者所在团队是公司成立五年**第一个写自动化测试**的团队；随后 rollout 到每周五天 → 最终一天多次 continuous deploys，代码遍布 feature flags 与 A/B tests |
> | 2018 | Stripe | 已有测试文化、一天多部署（由人 shepherd），很快切到多数服务自动 CD；作者不再关注大部分部署，信任测试与覆盖率抓回归 |
>
> 汽车业：前十大厂商已有 **8 家**支持 OTA 更新；连火星车也能。

> [!info] 建议复习原书图表：第 122 页 - 图 5-1
> 图注：The value of a product delivered to a user over time。核心结论：**即便不改变产品整体轨迹，增量交付也让任一时刻用户拿到的价值更高、更快**——多条「累计交付价值」曲线因频繁发布而阶梯式上抬。语料仅含图注，无图像本体。

> [!abstract] 本章三大块（p123）
> ① 工程师的新职责 = 建 [[数字孪生]]（产品改进的产物集合）；② **Designing for Change**——让代码可快速迭代的工程原则；③ 定性数据（用户反馈，尤以支持形成的良性循环）+ 定量数据（产品指标）。

#### A New Job Description—Digital Twin Caretaker（p123）

> [!note] [[数字孪生]]（Digital Twin）定义（p123–124）
> **A digital twin is a virtual representation and set of simulations of a production system and the hardware substrate it runs on.**（对生产系统及其运行其上的硬件基底的虚拟表示与一组模拟。）工程师的现代职责：与产品一起构建产品的数字孪生，并从中学——监控 rollout、比较 A/B 表现、把反馈喂进 roadmap。

> [!note] 新工作描述的五条规则（p123）
> 2014 年 Microsoft 把 Test 与 Engineer  disciplines 合并为一个角色（把代码交给 tester 太慢；让工程师拥有自己的质量结果）。作为规则，工程师：
> - 自己写测试；
> - 创建指标并监控产品；
> - 向数据管道发数据、协助产品分析；
> - 暴露在反馈渠道中，与客户直连；
> - 分阶段 rollout 并做 A/B 测试。

> [!abstract] 软件产品里的数字孪生由什么组成（p124）
> 自动化测试 + 测试环境、指标与告警、beta 层级、生产埋点、分析、traces；再加反馈论坛、客服聊天记录、repro cases、客户 discovery 访谈转录。**任何能帮助描绘产品在真实世界表现的定量或定性图景的东西**。其他章节覆盖的部分：第 4 章的测试、第 9 章用真实请求（或合理仿制）喂的 load simulations、第 4 章的摩擦日志。

> [!tip] 类比记忆
> 自动驾驶语境里的数字孪生 = 高保真的车/传感器数字表示 + 可运行的世界模拟（含人类驾驶行为与乘客安全约束），在模拟里测试打磨软件。软件产品的等价物就是上面那堆「测试 + 指标 + 反馈」的组合。

#### Designing for Change（p124）

> [!note] 工程师的三个角色（p124）——每个特性都应
> 1. 满足产品需求；
> 2. **建立信任**：证明它现在、且随更多变更到来会持续满足需求，从而能自动化交付机制；
> 3. **易演进**：新需求到来时好改，不至于卡死。
> 引 Everett Rogers《Diffusion of Innovations》：技术创新与扩散是一个**以反馈与迭代为锚的循环**；要扩散就得适应越来越规避风险、 connections 越来越差的人群——所以要建快速反馈循环，找出阻挡每一波新用户的东西。

##### Case Study Introduction（p125）

> [!note] Oculus VR 案例背景（p125）
> 作者 2015 年从 Facebook 转到其刚收购的 **Oculus VR**。2010 年代 Facebook 痴迷快速迭代，臭名昭著的 "move fast and break things" 在 2014 年因反弹被改成更成熟但不朗朗上口的 **"move fast with stable infra"**。Oculus 团队苦于 deadline 滑落、代码难演进。

**Developer productivity engineering（p125，具体数字）**：2000 年代 Google 开创**集中团队**让全公司开发迭代、安全、快的做法，今天常叫 **Developer Productivity team**；到 **2025 年**，中大型科技公司此类工程效率团队通常占工程 headcount 的 **15–20%**。

**Facebook 开发效率团队为收购时的 Oculus 建的工具（p125）**：

| 工具 | 作用 |
|---|---|
| **Hack** | 架在 PHP 上的类型系统，让代码变更与重构更安全 |
| Feature flags 系统 | 易用的实验与安全 rollout |
| 生产 observability 平台 | 快速灵活，**无需预先指定要查的索引**，想查什么就查，不改数据管道 |
| **EntSchema** | 数据库抽象层，让模型开发简易强大（第 8 章详述） |

> [!note] 新 dev prod 团队的首要任务（p126）
> 往往围绕构建并利用数字孪生——例如跑通所有测试的 **continuous integration** 方案。

##### The Technological Underpinnings of Change（p126）

> [!warning] Analysis paralysis（分析瘫痪，p126）
> 作者帮 Oculus 把 app store 与登录系统 replatform 到 Facebook 基建时，发现工程师总想**预测两年后的未来**、想象将来可能要的特性，导致马拉松式设计会和过度工程化。作者后来生出同理心：**在他们的工具条件下这是合理的**——现有栈迭代不易、缺好的数字孪生、缺抽象层（**REST API 与数据库一一映射，数据库与客户紧耦合**），觉得决定会被长期套牢。教训：**文化与技术方案须配套推销**。

> [!abstract] 自适应团队的技术清单（p127–128，作者 top recommendations；有 dev prod 团队就当 TO-DO list）
> **A. 质量基础（建立信任）**：
> - 始终写自动化测试（第 4 章），重点覆盖最重要场景；
> - **CI**：新代码提交进仓库前必须通过；
> - **Feature flags**：与部署解耦地开关特性，可渐进 ramp、近即时变更；
> - **Code review**：确保每个变更满足客户需求、可维护、测试充分；
> - **生产运维指标**：实时跟踪错误率、流程完成率、性能、容量；监控告警，尤其校准到能在坏发布早期抓错；
> - **韧性原语**：queues、retries、rate limits，限制一个故障系统的 "blast radius"。
>
> 共同主题：要在持续更新中做到 **99.9%** 的时间为用户提供服务，就必须信任变更管理系统。**给每个组件内置信任机制——每次变更都自带「它有效且会持续有效」的验证**。
>
> **B. 让变更更容易更有效**：
> - 跟踪与业务结果、客户采用、客户成功挂钩的**产品指标**；
> - 痴迷于克服向后兼容约束的工具与流程（数据库迁移工具、可版本化的 API）；
> - 用**模块、类型系统、为版本化向后兼容设计的协议**做抽象，分离关注点、让团队独立推进。
>
> 原则：**给每个组件内置演进机制——可扩展、可维护、为关键决策埋点**。
>
> **C. 进阶技巧**：
> - 尽可能频繁部署；在线服务优先 **CD**，用 **blue/green 或 rainbow deployments** 渐进放量、出问题即时回滚；
> - 跑 beta / 早期采用者项目，用 feature flags 辅助；
> - **渐进 rollout**：先给随机无偏的人群，再 ramp 到 100%；每次换 cohort，别总让同一批人当小白鼠；
> - 灵活的分析平台，能随好奇心改查询；
> - 用 **A/B testing framework** 比较不同版本表现。

> [!note] Scuba 与 EntSchema（p128）
> 说服 Oculus 迁移的关键卖点是 Facebook 的灵活分析平台 **Scuba**——能实时切片产品数据、无需为每个查询手工建索引。作者向 Oculus 工程师展示 **EntSchema** 时主张：既然可安全地 codegen 新字段、做数据库回填，就能把 PR 里**不必要的推测性字段删掉**，以后随时加。

> [!note] 找时间改进（p129）
> 公司把 **15–20%** headcount 用于开发效率；作者认为这对单个团队也常是合理比例。可在 roadmap 上为最高优先级的生产力改进留出时间——它们**关键但似乎永远不紧急**，回报在更长周期。

> [!abstract] Technology shapes culture（技术塑造文化，p129）
> 对流程/实践问题的解法常是**技术性的，而非文化性的**——这对工程师是好消息，因为你就是解法的一部分。Oculus 在重写几个月后成为新栈的坚定拥趸：有了更好的数字孪生（测试防回归、强 observability、为快速变更设计以纠正设计错误），他们不必那么规避风险、可以把精力放在交付好东西上；有人还分发了庆祝新栈的趣味 T 恤。

> [!tip] "WHAT WOULD YOU DO IF YOU WEREN'T AFRAID?"（p129–130）
> Facebook 总部墙上贴着这句海报（Facebook Analog Research Laboratory）。作者的延伸问题：**「要做到不害怕，需要什么？」**哪些流程/实践问题可以用技术解决？例：测试不够 → 改进测试框架或造 fake 库；发布要数周细测 → 上能 ramp 流量的 feature flags；为优先级吵几小时 → 缺数据，去采集产品指标或换更好的分析平台。

#### Getting User Feedback（p130）

> [!abstract] 从定性反馈开始（p130）
> [[用户反馈]]与测试一起进入数字孪生。第 4 章是靠 dogfooding + 摩擦日志给自己反馈（早期）；现在转向**外部用户**。五种技术：**Beta versions、feedback widgets、champions programs、surveys、user support**。

| 反馈五渠道（p130–138） | 定位 | 一句话做法 |
|---|---|---|
| **Beta versions** | 降低失败半径 | 让选择加入「不那么稳」体验的用户先试，既拿反馈又不失大众信任 |
| **Feedback widgets** | 让用户发声 | 内嵌表单，让反馈**带上下文**、极方便提交，把用户从一星差评/社媒吐槽引向你 |
| **Champions programs** | 提供**深度** | 给深度贡献者激励（如 Microsoft MVP），换取深入反馈、布道、开源贡献 |
| **Surveys** | 提供**广度** | NPS 自由文本答案挖同理心；feature survey 让用户给痛点排序 |
| **User support** | **最强**反馈源 | 每次支持互动都是伪装的反馈；做成 self-sustaining 的飞轮 |

##### Beta Versions Lower the Blast Radius of Failures（p130）

> [!note] 两种有效做法（p130–131）
> - **Early release programs**：给同意的用户先于他人拿到更新。这些人的耐心也有限，仍要保持足够质量留住他们。
> - **Beta tiers**：客户可把服务的某些环境指向 beta 版本，在变更进入主生产流量前先跑自己的测试、并让你知道——**在其用户受影响前**。
> 本质：用愿意尝鲜的人换反馈，**降低 bug 的 blast radius**、让你跑得稍快。

##### Feedback Widgets Help People Raise Their Voices（p131）

> [!note] 核心（p131）
> 内嵌表单既暗示你在乎、又把用户的洞见导向你，而非让他们用**一星 app store 评分**或**社媒咆哮**宣泄。最好是**上下文反馈（contextual）**——用户无需特别用心就能带着你所需的全部上下文提交。原文例子：

1. 在文档里允许对「困惑或过时」处做**内联评论**。
2. 发现用户使用某新特性后**弹出反馈请求**。
3. 移动 app 里随评论一并收集**截图、app 路由、app 版本、手机型号、OS 版本**。
4. 在要标记的冒犯性内容上放**内联 widget**。
5. 主动提示用户补充你关心的**特定类型的上下文**。

##### Champions Programs Offer Depth（p131）

> [!note] 定义与例子（p131）
> 有时需要社区更深的贡献——深入反馈、布道与品牌大使、开源贡献。**Champions programs**（如 **Microsoft's Most Valuable Professional (MVP) program**）给这类人激励，让他们因愿意帮忙而被欣赏、并保持动力。

| 原文列举的 perks |
|---|
| 免费软件或服务 |
| 早期访问（early access） |
| 人脉/社交机会（networking opportunities） |
| 会议门票（conference tickets） |
| 声誉类好处（reputational benefits） |

##### Surveys Offer Breadth（p132）

> [!note] 两种对产品型工程师有用的调查（p132）
> 1. **自由文本答案是同理心金矿**：若公司发 **Net Promoter Score (NPS)** 情绪调查，去要**自由文本问题的答案**看。
> 2. **Feature survey**：指出你认为用户有的具体痛点，请用户**评级或排序**他们多想让你修复。在产品规划时用来验证「用户实际想要什么」vs「团队以为他们想要什么」的假设；自由文本还能带来惊喜。
> （作者明说：设计科学、可重复的用户调查超出本书范围。）

##### The User Support Flywheel（p132）

> [!abstract] 核心机制（p132）
> **Every support interaction is product feedback in disguise.**（每次支持互动都是伪装的反馈。）要同时想两件事：**直接解除提问者的阻塞** + **获取反馈改进产品**。这样支持不是负担，而是双赢。更好的是它**自我维持**：支持好 → 用户回来要更多 → 提供关键定性与洞察；团队也越来越熟练高效——这就是 **flywheel effects**。

> [!info] 关于飞轮图（第 132–138 页）
> 原文此处以文字阐述飞轮机制，**语料未保留 flywheel 示意图或图注**。核心结论须记住：**优质支持 → 用户带着故事回来 → 团队获得真实场景洞察 → 产品改进 → 支持更好**，形成自我强化的闭环。作者另在 p138 强调：支持是「用户在想要你帮忙时」发生的互动，比 surveys / feedback widgets / champions / beta **更有动态、更可靠**，后者缺这种动态、需额外激励去"juice"。

> [!note] 优质支持的六个简单组件（p132–133）
> ① 响应迅速、消除进入壁垒；② 友善（be gracious）；③ 探究用户场景；④ 解除阻塞（unblock）；⑤ 问「产品本可怎样更好地服务用户」；⑥ 扩展支持，随用户群增长而更高效。

> [!note] Workflow Engine 案例（p133）
> 作者在 Stripe 是内部框架 **Workflow Engine** 的 tech lead——编排其他工程师的有状态/长时进程，基于开源、可扩展、容错，帮开发者避开分布式系统常见问题。框架大、数百个团队的开发者以各种方式压它、问题很多。在匿名职业社区 **Blind** 的调查中，团队**反复被全公司工程师票选为内部支持最佳**，口碑在作者离开后仍持续。

| 环节 | 原文具体做法 |
|---|---|
| **消除壁垒**（p133） | 承诺**工作时间内 30–60 分钟**内回复，称 "support SLA"；直接在 **Slack** 支持，便于他人接力；避免「开 ticket 等几天」的壁垒（即使首响快，follow-up 常拖延，伤用户也伤产品） |
| **友善**（p133–134） | 用户可能为求助而羞愧，别用错话让其难堪；「不是他们的问题，是产品的问题」；不必指摘用户的误操作；用 "that sounds frustrating"、"Let's get this fixed" 表明站在用户一边；**以好奇而非轻蔑/不耐烦**开场；用户像以为你能读心——耐心要相关信息 |
| **探究场景**（p134） | 用**时间线**看目标、出错点、如何解堵；**RCA（root cause analysis）** pinpoint 哪里出错（用户做了非常规操作 / 困惑 / 产品 bug 或特性缺口 / 组合）。要的是「是不是 bug、大致在哪」，足以给出 workaround，不必立刻定位到具体代码行 |

**场景时间线的菜单（p134–135，视情况挑选）**：

| 项 | 作用 |
|---|---|
| Configuration | 应用版本等 setup 事实，助 RCA 与补救（"please upgrade your app"） |
| Intent | 在目标下这些操作对吗？有 workaround 吗？场景根本被支持吗？ |
| Prior actions | 出错常在 incident 之前；可倒回让用户重试或换方法 |
| Incident | 理解细节与影响，助 RCA 与优先级 |
| Further attempts | 事后试了什么？是否仍被阻塞？助优先级与建议选择 |

> [!note] "WAYRTTD?"（p135）
> Workflow Engine 复杂灵活，人们常不知道达成目标的最佳设计模式，所以常要回溯到最初的 intent。Stripe 甚至有个 Slack emoji **"WAYRTTD?" = "What are you really trying to do?"**——轻松幽默地问出用户真正想做什么。

> [!warning] 先解堵，再给建议（p135，幂等性案例）
> **Idempotency**：函数可被多次调用而不在首次后产生不同效果。例：转账时首次超时不应第二次再转钱——「分布式系统只有一条规则，就是让操作幂等」。作者做 RCA 时常发现卡住的用户有**非幂等操作**；他总想建议加固操作防未来问题，但那**解不了当下的堵**（损害已发生）。做法：**两个答案都给**——通常**先给即时解堵**缓解紧张，再给设计建议，让用户自己权衡约束。

> [!abstract] 对产品也做 RCA（p135–136）
> 理想产品不需要支持（安全、文档回答问题、需求全自动化——"It sings. It dances."）。所以每次支持请求，作者也对**产品**做 RCA：产品怎么让用户走到这一步？用同一条时间线回溯，想「我的产品本可以怎样帮上忙？」也许更好的错误信息或文档能造出更好的时间线。

> [!note] 由支持催生的产品改进（p136）
> 几个客户因**非幂等操作**陷入麻烦后，作者灵光一现：**加测试**——Stripe 开发者用集成测试框架测 Workflow；若开发者把操作标记为 **retryable**，测试框架就**跑两次并比较结果**，不一致则报错。这发现大量问题、改善了用户产品、减少了支持负担——**这个想法来自支持，而非产品反馈**。若没时间立刻提炼反馈：先记一条 **TO-DO 保留原始上下文**，之后开 ticket 或找团队；写下来也减压、让你在支持时专注客户。

**扩展支持（同时保持与用户的直接连接，p136–137）**——Workflow Engine 团队的三招：

1. **Support rotation**：每周指定一名 **runner** 在工作时间做支持；其余团队深入工作，除非 runner 未在合理时间回复否则别插手。
2. **精心 codify 支持者的角色**：runner 像橄榄球 **quarterback**——总先拿到球，但可 huddle off / pass 给更合适的专家；**run week 不做常规工作**（项目进度把 run week 当假期），降低压力、提高支持质量；**Leave it better than you found it**——每周至少做一项让支持更高效的改进（bug 修复、自动化、可用性、补文档），周末在团队会上汇报。
3. **产品与文档的持续改进文化**：见下。

**持续改进的具体成果（p137）**：① 发现与用户来回太多 → 加**自动 bot** 在人接入前先收集 **configuration**（如编程语言）；② 大量改进文档；③  practice **"answering with docs"**——若问题本该由文档清楚回答却没有，就更新文档再把链接发用户（用户稍等，但内容可供未来用户与 AI 支持 bot 用）；若更新需审核，**先起草复制给用户**、之后再审核签入。原则：**文档要像代码一样易改，否则会烂掉（rot）**。

> [!warning] 支持的边界与有中间层时（p137–138）
> 作者坦承：他们是内部框架，若产品有**数亿用户**，上述做法无法扩展。若公司工程与客户之间有中间层（AI chat assistants、支持人员、社区版主、solutions architects，或对工程支持收费），你可能只拿到一线解决不了的问题——**与最有价值产品反馈的问题不是同一批**。应对：**想方设法保持与用户连接**（哪怕去支持团队轮岗一次）；确保中间层把反馈传给你，像欢迎终端用户一样欢迎它。作者现公司里他读用户与 support bot 的互动、搜与自己在做特性相关的词看困惑点；发现 bot 答错常因**文档不足**，于是补缺口，bot 下次训练就学会了。

> [!tip] 用户支持的要点（p138）
> ① 提供优质支持以形成 flywheel；② 深入客户场景；③ **预先分配**团队时间做支持，但别随机打乱每个人；④ 明确专注于「用同样努力支持更多用户」（scaling）；⑤ 让代码与文档改进都容易做。作者花大量篇幅讲支持，因为它「有动态、发生在用户想要你帮忙时」，是最有互动性、最可靠的工程师反馈来源。

#### Product Metrics（p138）

> [!abstract] 从定性到定量（p138–139）
> 好的数字孪生由**感知真实世界的传感器**喂养：飞机数字副本靠数百万次航班的飞行数据，你的数字孪生要感知用户、网络、硬件。第 9 章讲非功能需求的指标并给 user flows 埋点；这里讲**直接反映用户参与与业务成功的高层指标**——用来激励做更有用的产品、辅助决策、增长业务。

> [!note] [[产品指标]] 的三大类（p139，必须能默写）
> **Product Metrics come in three distinct flavors: [[KPI]]s, [[价值指标|Value Metrics]], and [[采用率指标|Adoption Metrics]].** 建数字孪生时三者都要想。
> - **KPI**：由更大组织跟踪；
> - **Value Metrics** / **Adoption Metrics**：可具体到你的产品或特性。
>
> 选指标的依据：① 项目与公司产品战略匹配（在 product thesis / brief 里说明预期改善哪个 KPI）；② **最重要的是服务用户**——以 value metrics 为目标让团队对「有目的」负责；③ 用户得知道并使用了特性才能交付价值，且识别用户价值需要时间 → 还要跟踪 adoption metrics。

##### Case Study Introduction（p139）

> [!note] Temporal / Safe Deploys 案例（p139–140）
> 作者现供职 **Temporal Technologies**——提供可靠执行 workflows 的框架，用户是用开源框架写代码的开发者。作者负责的一个产品领域叫 **Safe Deploys**，目标是帮助用户**无错升级** workflow。Workflows 特殊之处：可跑数分钟、数小时甚至数周，可休眠，常在**与启动时不同的进程中恢复**。若醒来时跑在比启动时更新的代码版本上会有麻烦。

**原文的「patch」pseudocode（p140）**：

```python
  # 危险：不能在不知情的旧 workflow 里跑新代码
def my_workflow():
  do_stuff()
  if (originally_started_on_new_version()):
    do_new_stuff()
  else:
    do_old_stuff()
```

> [!warning] patching 的两个问题（p140）
> 正确做当然可行，但有 **discoverability 问题**（开发者不总是意识到需要做）与 **usability 问题**（更复杂的变更容易搞错）。没正确 patch → workflow 卡住「**workflow upgrade errors**」。三种可能的产品方向：① 帮用户把 workflow **pin 到具体代码版本**绕开升级问题；② 提供 **testing hooks** 提前测是否会撞升级错误；③ 让用户**渐进放量**到新部署以限制 blast radius。简化为特性 **Managed Deployments**。作者明确：从战术指标一路列到战略指标，逐个「抱怨」再用下一个修正，并分入三类（Adoption / Value / KPI）。

##### Adoption Metrics（p141）

> [!note] 核心问题（p141）
> Managed Deployments 主要惠及 **application developers**（简化变更管理），但需改 **platform engineers** 管理的部署系统 → 应用开发者得说服平台的人改，是**政治问题**，可能阻碍采用（adoption）。不能干等几个月。关键问题：**这个指标如何激励我们的团队**。

> [!abstract] Adoption 候选指标（按「最快能测」排序，每个自带一个抱怨，下一个来修正；p141–143）
> 1. **Views of the documentation / press release** —— 捕捉到兴趣，但不知是否采用。
> 2. **Managed Deployments ever created** —— 计入过去试过、后来 churn 的用户；「lifetime users」类指标要怀疑，可能含大量休眠账号。
> 3. **Active Managed Deployments** —— 更好：active 更可能保持；但**空部署与含大量 workflow 的部署同等计**，没激励最重要部署的采用。
> 4. **Workflows on active Managed Deployments** —— 用运行中的 workflow 数给上面加权（一个大客户一千个 workflow 记 1000 而非 1）。

> [!warning] Vanity metrics（虚荣指标，p142）
> 前两个常叫 **vanity metrics**——表面亮眼，但不提供对业务表现、用户行为、产品成功的洞察；因易追踪（数数据库大小）而极诱人。**Avoid vanity metrics.** 相反 **Active Managed Deployments** 是 **leading indicator**（潜在用户价值的先行指标），且用户停用时会**递减**，暗示真实价值。

**选 3 还是 4 的权衡（p142–143）**：workflow 加权的好处是更重；代价：① 更难控制（大客户采用就爆、否则不爆，运气让队友不舒服）；② 开发者生产力不取决于失败的是一千还是一百万个 workflow，反正都得补救；③ 激励团队**聚焦最高容量的大客户**，可能为大企业造特性、或怂恿大公司的应用开发者去缠平台工程师。**最终选择：Active Managed Deployments**（因战略偏开发者生产力与口碑；若 KPI 偏企业采用才选加权版）。

> [!note] 仍存疑（p143）
> 用户可能只因「默认」或「文档这么写」而用 Managed Deployments——这要用 value metrics 解决。

##### Value Metrics（p143）

> [!abstract] 两个反面教材（p143）
> - **Nick Bostrom 的「回形针最大化」**：AI 唯一目标是造尽可能多回形针，就会推理出「没有人类更好」（人类可能关掉它；人体含很多可造回形针的原子）——**古怪激励**的极端后果。
> - **Wells Fargo（2016）**：员工为达销售目标**开了数百万未经授权账户**，引发客户震怒与法律麻烦。关键错误：用 **adoption metric（账户数）**给员工定目标，而该用 **value metric**（如**管理下的资金量 amount of money under management**）。易控指标被操纵，「过度可控」使其易被 game，公司付出**逾 30 亿美元（over $3 billion）**法律和解。

> [!warning] 核心原则（p143）
> **Choose value metrics that challenge you.** 对你能否影响指标的某种「不适感」会激励团队交付伟大的东西。（作者也提醒：若想不出好的 value metric，要担心——特性可能无用/剥削，或数字孪生太弱，需要加埋点，p145。）

> [!abstract] Value 候选指标（逐个抱怨，p144）
> 1. **Managed deployments per day** —— 部署多似乎代表信心与成功，但受很多无关因素影响；若部署仍产生 upgrade errors，就没尽到职责。
> 2. **Workflow upgrade errors** —— 看着下降就说明有价值；但若运行的 workflow 总数在涨，即便努力这个数也可能上升。
> 3. **Workflow upgrade errors percentage** —— 更好：看使用 Managed Deployments 的用户**出错百分比**更低，且控制了 workflow 总数；但不衡量「多少运行中的 workflow 免于生产问题」，不奖励采用（不过已有 adoption metric，或许可接受）。
> 4. **Workflow upgrade errors averted** —— usage-weighted，解决前两个抱怨：估算若从未发布安全部署特性会多出多少错误。
> 注：以上都不回答「是否增加产品使用或推荐他人」——留给 KPI。

**最终选择（p144）**：**Workflow upgrade errors percentage** + adoption metric **Active Managed Deployments**。对管理层展示「我们减少了用户错误」很有说服力；若不达标可访谈未改善的用户。若数字好，还能用于营销：「采用 Managed Deployments 平均减少 N% 部署错误！」 downside：开发者可能数周/数月才遇到一次部署问题，早期采用者少时指标显现慢，靠 adoption metric 过渡。

##### Key Performance Indicators（p145）

> [!note] 定位（p145）
> 项目开始前就该考虑 KPI、想清与公司大目标如何对齐（在 product thesis 第 6 章 / product brief 第 7 章里把项目卖给用户时挂钩）。**KPIs are totally unopinionated as to how you improve them**——撒大网、invite creativity。

| KPI 候选（p145–146） | 定义 | 对 Managed Deployments 的用处 / 抱怨 |
|---|---|---|
| **Net Promoter Score (NPS)** | 衡量客户忠诚与满意；用 **0–10** 分量表测推荐意愿 | 比较用与不用者谁更可能推荐 Temporal；实际 referrals 更可靠，但若上升说明用户重视我们提供的安全 |
| **Net Revenue Retention (NRR)** | 现在 vs 更早时期来自某客户的收入比率 | 若用者随时间增加 workflow 用量多于不用者，就确凿锁定业务价值；但若 Managed Deploys 运营昂贵，值得吗？NRR 不 accounting for growth，受益于用量增加 |
| **Gross margin** | 扣除服务器/数据库等成本后的毛利 | 比较用与不用者的利润率，确保额外资源花得值；但不奖励靠口碑获得新客户 |
| **Operating profit** | 公司底线（bottom line） | 奖励扩大客户群而非仅改善客户内表现；account for everything，但极难衡量本产品的贡献 |

> [!note] KPI 的用法（p146）
> 并非所有项目都能在科学实验里移动这些指标（尤其小项目/小公司），所以**一开始**就用 KPI 来激励工作流：NPS 调查里有人说不推荐 → 问为何，若说部署困难就是「smoking gun」；NRR 里发现某人 churn → 问为何得到关键反馈。向管理层推销时，绑定 NPS/NRR 的客户证词很有说服力；成本受关注时提 gross margin。

##### Tactical and Strategic Metrics（p146）

> [!abstract] 战术—战略谱系（p146–147）
> KPI + value + adoption 三者组合让团队诚实且投入。整张指标清单是**从战术到战略的光谱**：最战术的是数品牌广告活动的浏览量（做个广告、花钱、看数字涨）；value metrics 更战略但通常更久才能确证 → 也叫 **trailing metrics**；operating profit 极战略——除非是剥削性垄断，它清楚显示用户重视产品的独特好处并表明业务可持续。核心张力：**越与用户价值对齐的指标，越难快速精确测量、越难 pinpoint 是哪个特性创造了价值**。

> [!info] 建议复习原书表格：第 146–147 页 - 表 5-1
> 表注：A table comparing tendencies of tactical to strategic metrics。核心结论：**战术指标是 leading indicator、易精确测、聚焦即可移动、易被 game、测「潜在」价值；战略指标是 trailing indicator、难控制、靠创造力驱动、测「实际」价值、难归因到你的特性**。语料保留了表格文字，完整对照见下表。

| [[战术指标]] Tactical metric | [[战略指标]] Strategic metric |
|---|---|
| Is a leading indicator（先行指标） | Is a trailing indicator（滞后指标） |
| Focus will move it（聚焦即可推动） | Creativity will move it（靠创造力推动） |
| Is easily gameable（易被操纵） | Is hard to control（难以控制） |
| Measures **potential** user value | Measures **actual** user value |
| Is easy to measure precisely | Is hard to attribute to your feature |

> [!warning] 不要只用一类（p147）
> **There's rarely one metric that nails all of our goals**，所以要同时跟踪 KPI / Value / Adoption。只有战术指标 → 变成「回形针最大化器」、忘了原战略；只有公司级指标（如利润）→ 对如何驱动它几乎无洞察，需要更具体的指标来聚焦单个团队。

#### Chapter Summary（p147）

> [!abstract] 第 5 章要点（p147–148）
> - 三大主题：① 结构上给每个特性**内置信任与适应性**，以便快速、自动、频繁发布；② 有这样的栈才能轻松响应用户；**规模化时定性与定量单独都不可靠 → 拥抱二者结合**；③ 定性反馈以**用户支持**为锚——用户敲门时是学习他们故事的黄金机会；④ 每个重要项目都以 KPI 立基，并用 adoption + value metrics 混合跟踪以证明用户影响。
> - 用 [[数字孪生]] 这一框架把这些概念聚拢、具体化：团队要用模拟、测试、数据、反馈去**培育**数字孪生。**若无法测量并理解产品的真实世界行为，你就毫无立足之地（no leg to stand on）。**
> - 用这些反馈与数据后，作者跳回产品周期开头：接下来四章讲 discovery 与 definition，将结合用户研究与数字孪生数据来产生想法、规划、排优先级。

#### Exercises（p148）

| # | 题目（p148） |
|---|---|
| 1 | 想一个团队可采取的、让代码更易演进的动作（工具、框架、抽象、重构） |
| 2 | 想你们的部署/发布流程：做什么能更频繁地给客户新价值（测试覆盖、自动化、feature flags 等）？ |
| 3 | 若训练一个 AI Assistant 做用户支持，你会把哪些上下文收进数字孪生喂给它？ |
| 4 | 团队如何消除一个获取**定量**用户反馈的壁垒？ |
| 5 | 社交网络有评论和单一 upvote 按钮，正实验像 Facebook（care/haha/angry）与 LinkedIn（support/insightful）那样给更多 reactions。公司战略是让人们多发有参与感的内容；reactions 让读者给发帖者更广反馈→发帖者更愿分享。至少 named 一个好的 **adoption tactical metric** 与一个 **trailing value metric** |
| 6 | 你认为 reactions 特性会影响哪个 KPI？ |

#### Answers（p148）

| # | 参考答案要点（p148–149） |
|---|---|
| 1 | Facebook 的 **scalable "codemod tool"**：检测代码模式并在巨大仓库间转换，让广泛使用的库能更快变更与废弃，工程师因而敢做影响更大的改动 |
| 2 | 高可用服务推荐 **blue-green / rainbow deployments**：传统 "rolling deployments" 在固定机器上就地替换代码，出错时旧版已被替换、回滚慢；blue-green/rainbow 同时部署多版本（当作不同「颜色」），可渐进放量、出错即时切回 |
| 3 | 对技术产品，喂它**文档、社区留言板的对话、给支持 agent 开的 ticket** |
| 4 | 用 **ad hoc analytics platform** 支持自定义查询，例如把案例中的 **Workflow Upgrade Errors** 与用户已采用的各种特性关联起来 |
| 5 | **Adoption metric**：跑 A/B 测**总 reactions 数**（含旧 upvote 与新 reactions）看参与是否提升；同时看对**评论**的影响（担心减少有意义评论；减少 "Congratulations!" 类简单评论或许可接受，但减少有细微差别的评论不理想）。**Value metric**：另一个 A/B——对部分人**隐藏**别人帖子上新 reactions（hold out）；收到新 reactions 或目睹他人收到的用户，未来是否**增加发帖**？可判断其是否更愿分享；第二个想法：对帖子做**情感分析**看语气多样性是否变大 |
| 6 | 多数社交网络跟踪一个叫 **"time spent"** 的 KPI；猜 reactions 会为发帖者与读更有参与感帖子的人都提升它 |

#### 复习检查清单

- [ ] 1. 作者的发布节奏编年史（2005 VC++ / Windows 7 / 2009 Facebook / platform hackathon / 2018 Stripe）各说明什么？汽车业 OTA 数字？
- [ ] 2. [[数字孪生]]的定义（原文英文）？新工作描述的五条规则？软件产品数字孪生由哪些部分组成？图 5-1 的核心结论？
- [ ] 3. 工程师的三个角色？《创新扩散》为何说创新要适应越来越规避风险的人群？Designing for Change 的三要素？
- [ ] 4. Oculus 案例：2014 年 Facebook 口号从什么改成什么？Developer Productivity 团队到 2025 年占 headcount 多少？Facebook 效率团队建的四个工具（Hack、feature flags、observability、EntSchema）？
- [ ] 5. Analysis paralysis 的成因（REST API 与 DB 一一映射、紧耦合）？自适应技术清单 A「质量基础」六项与「99.9%」的信任主题？
- [ ] 6. 技术清单 B（让变更更容易）与 C（进阶技巧）各有哪些？blue/green、rainbow、渐进 rollout、随机 cohort、Scuba 各解决什么？
- [ ] 7. 「Technology shapes culture」的结论？"WHAT WOULD YOU DO IF YOU WEREN'T AFRAID?" 作者的延伸问题与三个例子？找时间改进的 15–20% 建议？
- [ ] 8. 反馈五渠道（beta / feedback widgets / champions / surveys / support）各自的定位？beta 的两种做法（early release programs / beta tiers）？
- [ ] 9. Feedback widget 的「上下文反馈」五个原文例子（文档内联评论、新特性弹窗、移动 app 收集项、冒犯内容内联 widget、提示补上下文）？
- [ ] 10. Champions programs 的定义、Microsoft MVP 例子与五类 perks？Surveys 的两种用法（NPS 自由文本、feature survey）？
- [ ] 11. User Support Flywheel 的机制（为何 self-sustaining）？「每次支持都是伪装的反馈」？六个组件？Workflow Engine 在 Blind 上的口碑与 30–60 分钟 SLA？
- [ ] 12. 场景时间线的五个菜单项（Configuration/Intent/Prior actions/Incident/Further attempts）？"WAYRTTD?" 的含义？RCA 要精确到代码行吗？
- [ ] 13. 幂等性的定义与转账例子？为何「先解堵再给设计建议」？由支持催生的 retryable 双跑测试改进是什么？支持边界（数亿用户、中间层）怎么办？
- [ ] 14. [[产品指标]]三大类是什么？Wells Fargo 用错哪种指标、该用哪种、赔了多少？为何「选挑战你的 value metric」？
- [ ] 15. Adoption 候选四指标（文档浏览 / ever created / Active / workflow-weighted）各抱怨什么？vanity metrics 定义？最终选哪个、为何？
- [ ] 16. Value 候选四指标（per day / errors / errors percentage / errors averted）各抱怨什么？「回形针最大化」寓意？最终选哪个、营销话术、downside？
- [ ] 17. [[KPI]]的四个候选（NPS 0–10、NRR、gross margin、operating profit）定义与抱怨？KPI「unopinionated」指什么？如何用 NPS/NRR 找 smoking gun？
- [ ] 18. 默写表 5-1 战术 vs 战略指标八项对照？leading/trailing、potential/actual value？为何三者都要跟踪、只用一类会怎样？支持为何比 surveys/widgets/champions/beta「更有动态、更可靠」？scaling support 三招（rotation、quarterback、leave it better）、"answering with docs"？六道练习答案要点（codemod tool、blue-green/rainbow、数字孪生喂 AI 的上下文、ad hoc analytics、reactions 的 adoption/value/KPI）？

## Part III. Discover（p151）

> [!abstract] 本片主线（Part III / 第 6–7 章）
> 回到产品周期开头：要么从零开始，要么基于最近 delivery 阶段的反馈做新迭代。场景由 **character（角色）** 与 **simulation（模拟）** 两个部件构成，所以本片分两章：**第 6 章**访谈客户、把要服务的 persona 写实；**第 7 章**围绕「用户想做什么」写出完整故事，再把故事翻译成有优先级的需求。一句话路线图：**访谈 → persona/目标受众 → 场景（North Star）→ 需求（Use Case）→ 优先级 → 用户流程 → JTBD/组件**。

> [!warning] 页码体系与语料形态（先读）
> 标题一律用 **PDF 页码 pXX**（= TOC 页码）；书内印刷页码比 PDF 页码小 22（例：PDF p153 印为书内 p131；PDF p210 印为书内 p188）。语料 `pme_c3.txt` 中**所有插图/表格只保留了图注或表头文字，没有图像本体**——凡关键图处按规范插入 `[!info]` 索引并概括结论，并如实标注「语料仅含图注」。表 6-1、表 7-1、表 7-2 的表体文字完整保留，可直接复习。

| 章节 | 回答的问题 | 产出物 | 关键动词 |
|---|---|---|---|
| 第 6 章 Understanding Your Target Audience（p153） | **为谁做？** 用户是谁、问题是什么、动机有多强 | [[目标受众]]、[[Persona]]、[[Nonpersona]] | 访谈、去偏见、对齐 |
| 第 7 章 Discovering Your Product Through Simulation（p179） | **做什么？** 用户在新产品里会经历什么故事 | [[North Star Scenario]]、[[PRD]]、[[Use Case Compendium]]、[[用户流程]]、[[JTBD]] | 写故事、重新索引、排优先级 |

---

### 第 6 章 Understanding Your Target Audience（p153）

> [!abstract] 章首题记与立场
> 引 Teresa Torres（《Continuous Discovery Habits》作者）：**不能简单问客户需要什么、想要什么——认知偏见会让他们无法可靠作答**；要在**具体故事**的语境里听需求、痛点、欲望。产品思维工程师的关键视角切换是 **build for someone specific（为某个具体的人做产品）**：认识客户后，才能选出互补的功能组合（第 8 章），也才能对 latency、scalability、security 等需求做真正必要的取舍（第 9 章）。落点是一句咒语：**Build for someone.** 作者自嘲这像水獭：既要潜下去找食物，也要浮上来换气——知道要「为用户造」却需要频繁、主动的努力才能对抗其他注意力争夺。

> [!note] 本章与第 5 章的分界（p153）
> 本章是你**最初**与潜在客户互动：访谈他们、认识他们、决定谁在目标受众里。第 5 章则是**迭代**产品的后续版本、咨询**已有**用户。本章结尾你会建立 persona 与 **[[Nonpersona]]**，用来引导整个团队的工作。

#### Real Users, Not Straw Men（p154）

> [!note] 核心观点（p154）
> 第 1 章的通用User规则（人会忘事、只给产品有限脑容量、很忙）有用但**不够具体**，也不总是对的。缺少完整用户画像时，你会不自觉地**为自己做**、或为上一个产品的 persona 做。检测方法与「找场景里的 plot hole」同构：**问「在这个阶段，什么样的人会用我们的产品？」**，然后诚实地看自己脑中浮现的角色是否成立。

**五种「稻草人用户」（straw man users）对照表（p154）——原文例子逐条核实：**

| 稻草人 | 定义 | 原文具体例子 |
|---|---|---|
| **The Irrational Actor**（非理性行动者） | 行动与动机自相矛盾 | 一个手头紧的二手淘宝客（cash-strapped thrifter）却花 **$8** 买拿铁；或一个靠社媒月入数千 influencer，却会因为 **$10 Amazon gift card** 来试用你的空社交网络 |
| **The Manic Pixie Dream User**（狂热梦用户） | 无缘无故就爱你的产品 | 愿意发帖告诉所有朋友、用感染力拉人试用；你发的**每个**功能她都立刻采用，还发截图和视频 |
| **The Stoic Monk**（斯多葛僧侣） | 整天待在修道院里用你的产品 | 你扔什么他学什么，再难也学；功能耗时也用；产品频繁变动、飘忽不定时，他「禅定式」地沉着再试一次 |
| **Your Clone**（你的克隆） | 和你懂一样多，因此不需要任何发现机制 | 懂内部实现 ⇒ 对反直觉行为有异常高的容忍度。这正是第 2 章 **[[Curse of Knowledge]]**（知识的诅咒）的陷阱 |
| **Mom or Dad**（爸妈） | 真实存在，但你顶多只有一两个 | 作者吐槽：Real, but alas, you've only got one or two of those, tops |

> [!warning] 偏见的真实代价：两家社交卡牌游戏公司（p155）
> 作者咨询过一家社交卡牌游戏创业公司：老板说现有产品自满、榨取用户，但被问「用户凭什么迁移过来」时，答案是「**人们会来我们站点，因为我们有 video chat**」——即便这意味着要说服朋友离开熟悉的老界面。关键内情：video chat 是**从前任老板那里继承来的**、他已经投了钱、工程资源有限，所以他**需要** video chat 成为 killer feature。它真是卡牌玩家最想要的 2–3 个功能之一吗？真重要到足以让用户集体出走吗？没人知道。
> 另一家同行：做出创新且有吸引力的**锦标赛形式**，请知名专家参赛并在 YouTube 上发品牌视频，吸引想挑战专家的新用户；关键是**单人模式**，所以不必等所有朋友都上站就能起量。单人产品自我维持，再把用户引入多人模式。
> 结果：**第一家苦干许久、烧掉资本后倒闭；第二家至今还活得不错**。后者至少建立在**连贯的用户动机**上。

> [!note] 团队 GPS 比喻（p155）
> 一份**清晰、诚实、写在文档里、全团队共享**的用户陈述，就像给船长用的 **GPS**：即使「偏见、权宜、政治、异想天开、逻辑谬误和自尊」这些风想把船吹偏，它也能持续把你导向目标。本章路线：①科学心态；②用客户发现访谈（CDI）和销售电话搞清用户想要什么；③建立并写下 persona 让团队对齐；④在候选 persona 中排优先级形成目标受众；⑤最后讲多边市场（如网约车司机与乘客）。

#### Case Study Introduction（p156）

> [!note] 案例背景：Facebook App Center（p156）
> 2010 年代初，作者在 **Facebook** 参与 **App Center** 的设计与上线——一个发现社交应用（主要是游戏）的门户，概念类似现代应用商店，有**精选应用（featured apps）与排行榜（ranked lists）**。这段经历是作者成为 product-minded engineer 的奠基性经验。选它做贯穿案例，是因为它集中体现了**用户 persona 与开发者 persona 的组合**如何驱动战略决策：工程师、PM、设计师理解了目标受众，于是同时抬高了 Facebook 游戏业务和开发者的营收。成功持续了几年，直到**移动游戏巨兽**到来横扫一切。

> [!note] 初始高层产品论点（product thesis）原文要点（p156）
> **The App Center will help social gamers discover great games being played by their friends, and incentivize app developers to compete for placement in the App Center by building quality apps. This will in turn grow the Facebook gaming ecosystem.**
> 拆成三截：①帮助社交游戏玩家发现**朋友在玩**的好游戏；②激励开发者靠**造好应用**来争夺 App Center 的展示位；③最终壮大 Facebook 游戏生态。

#### Stand Back, Wield Science（p156）

> [!note] 产品论点 / 反论点的定义（p156–157）
> **Product thesis** = 你要解决的**用户问题** + 你在**帮谁** + 你关于**如何解决**的 compelling idea。作者喜欢 "thesis" 因为听起来像科学：哪怕你兴奋、跃跃欲试，也要把心头好（pet idea）推开，换上**好奇的科学心态**。类比临床试验（clinical drug trial）：**大多数产品都会失败**。

| 科学方法要素 | 实验语境 | 产品语境（作者命名） |
|---|---|---|
| **Null hypothesis** | 断言干预**没有效果**；实验结果可「证伪」它 | **Product antithesis**：客户**不会**需要、想要、从你的产品/功能中获益，或**无法使用**它 |
| 补充理由 | 写清楚它可能为真的原因 | 把反论点写实，逼自己认真对待它 |

> [!tip] 反论点的原文示范（p157）
> “**social gamers already get game invitations from their friends using much more viral mechanisms like notifications and the news feed. The App Center won’t drive enough traffic to matter.**”（社交玩家已经通过通知和 news feed 这类更具病毒性的机制收到好友的游戏邀请，App Center 带不来足够流量。）随着深入更具体的场景，我们会持续打磨这条反论点。

> [!warning] 为什么必须写反论点（p157）
> 如果你把全部脑细胞都用来**证明**自己的产品论点，你会不断找到「产品会成功」的理由。有了反论点，客户说出**你不想听的话**时，你会真的听进去。这个科学心态会贯穿接下来的访谈与问卷。

#### Customer Discovery（p157）

> [!abstract] 客户发现的目标与边界（p157）
> 在造产品或功能之前，先弄清**什么会激励用户用、或转身离开**。当足够多用户有相似激励与手段（means）时，它们组合成一个 **[[Persona]]**。[[Persona]] 早期帮你决定**该找谁聊**，后期帮你**测试大量产品/功能想法**。[[客户发现]]的目标是**发展并打磨产品论点**：搞清人们面对什么问题、**谁**在面对、**为什么**。你可能带着具体想法开始，但**别太执着**，要愿意改计划。你探索的是 **problem space 而非 solution space**——要住进受访者脑子里尽量多学。常见方式：**[[用户访谈]]（interviews，下文即 CDI）、销售电话（sales calls）、问卷（surveys）**；三者都能帮你长出一份可依赖的人脉网络。

##### Getting Interviews（p157）

> [!note] 工程师拿到访谈机会的五种技术（p157–158）
> 访谈是工程师最容易获得的机会，在产品周期各阶段都有用（发现期尤其有用），但「约到一个潜在客户」对很多工程师却是最吓人的一步。作者给的解法：

| # | 技术 | 原文具体操作 |
|---|---|---|
| 1 | **借力面向客户的角色** | 找 UX researcher 或 PM；或找销售组织里的 Account Manager、Customer Success rep、Marketer、Solution Architect，请求**跟着已有会议**，最后花几分钟问几个问题 |
| 2 | **与面向客户的人建立网络** | 换取**专门的访谈时段**——他们甚至会把人带给你。主动提出**提供技术支持**或**讲即将到来的 roadmap**；工程师愿意花时间和客户聊，客户常觉得受宠若惊 |
| 3 | **借支持交互顺手邀约** | 第 5 章讲过的支持场景里，如果用户觉得你帮上忙了，很可能答应受访 |
| 4 | **借力「知道很多人想要什么」的人** | App Center 访谈就去问**游戏工作室**的人——他们知道自己的客户想要什么，或能指给你该聊的具体个人 |
| 5 | **发问卷筛出愿意深聊的人** | 问卷最后放「愿意后续访谈吗」的号召（问卷本身在后面讲） |

##### Customer Discovery Interviews（p158）

> [!note] CDI 定义与一场完整 CDI 的三个基本目标（p158）
> **Customer discovery interviews (CDIs)** = 与现有或潜在客户的**结构化对话**。60 分钟里要覆盖很多东西，很容易跑偏；作者的最佳建议是 **(a) 采取好奇的科学心态，(b) 慢慢把访谈从「聊受访者」过渡到「聊你的产品」。**

| 目标 | 原文理由 |
|---|---|
| 1. 理解用户的**根本动机与处境** | 若你最初的念头不对，这能解锁创造力去想不同解法；知道用户**完整**的问题集，才能设计**整体（holistic）**方案 |
| 2. 摸出动机的**强度** | 很多产品失败不是因为用户完全不想要，而是因为他们**只是有点想要（only kinda wanted them）** |
| 3. 若已有具体想法，邀请受访者对想法/mock/prototype 提反馈 | 帮你找到那些「你没意识到自己该问」的问题答案 |

> [!info] 建议复习原书图表：第 159 页 - Figure 6-1「The Customer Discovery Interview funnel」（语料仅含图注，无图本体）
> 核心结论：CDI 是一个**漏斗**——开头待在**用户的世界**（他们的故事、问题、欲望，钉住 persona），随着访谈推进才逐渐把你带到**产品的世界**、问越来越针对产品的问题。作者的比喻很重：产品想法像邪神 Cthulhu，若不小心让用户看到「不该看的东西」会污染其心智、永久偏置他们的回答，所以**引入产品想法前的最后时刻极其珍贵**。

**漏斗三段与原文提问示例（p159–162）：**

| 阶段 | 心态与动作 | 原文问题示例 |
|---|---|---|
| **早期：让用户愿意分享，避免引导性提问** | 越少 prompt，回答越可信。若用户**主动、未经提示**就要你的功能，那是比「你介绍后他说喜欢」**强得多**的信号。别直接问需求，要**要近期故事** | 开场：“Do you have any feedback about your recent experiences playing or discovering Games on Facebook?” 探 persona：“What are some games you like?”（判断喜欢解谜还是社交游戏等） |
| **中期：留在他的世界，但收窄到你计划的主题** | 聚焦你原本要解决的具体问题。他们**可能根本没有这些问题**——这是喂给产品反论点的有用信号：也许他不是目标受众，也许你没解决对问题。问中性问题，别让人觉得你期待正面或负面回答 | “Talk about your typical gaming session”、“How do you decide whether to try a game?”——加深 persona、给第 7 章的 use case 模拟补细节 |
| **晚期（可选）：只在对方看起来会受益时才讲产品** | 描述一个可能用到它的场景，问是否解决了他的需求；有 mockup/sketch 就展示；**营造欢迎表达意见与困惑的空间** | 先给功能清单（genre、star rating、friends who play、description、popularity）让他选最重要的；再具体化：“Here’s a rough concept we’ve been playing with. What do you think of this?” |

> [!warning] 引导性提问的反面教材（p161）
> 担心玩家不愿意朋友看到自己在玩游戏时，**不要直接问** “Do you care about privacy?”——这是再典型不过的引导性提问（leading question）。要等用户自己说：“Um. Does this mean my friends would see what I’m playing?”——这才是强信号，够多人这么说就可以建立「privacy-conscious」persona。备选做法：让他打开 Facebook、调出最近玩过的游戏列表，问 **“which of these games would you want to endorse for your friends or to bring them into?”**

**回答如何翻译成产品改动（p162）：**

| 用户反馈 | 对应的产品决策 |
|---|---|
| 不想让人看到自己只玩了五分钟就弃掉的游戏却在「背书」 | 要求**先玩到一定量**才允许分享 |
| 觉得某些游戏是「guilty pleasure」（罪恶快感） | 允许**逐游戏（game-by-game）退出分享** |
| 根本不想让人知道自己「浪费时间」玩游戏 | 允许**默认不分享任何游戏活动** |

> [!tip] 写访谈脚本（Scripting your questions，p162）
> 准备一份**访谈指南**，但别按固定顺序塞满 12 个问题——那会没时间深挖有趣的东西，还会听起来像机器人。想覆盖很多面并拿到**一致答案**，那叫**问卷（survey）**，不是访谈。指南可以有：1–2 个给起始段的问题、1–2 个给中段（用户+产品）的问题、一件给产品段展示的东西；也可以列一堆**条件式问题**，但别指望全问完。别怕有几场访谈跑偏——**开头的内容往往信号最高**。警惕陷阱句式：“Well, if you did want &lt;cool feature&gt;, how would you want it to work?”

> [!info] 建议复习原书图表：第 163 页 - Table 6-1「Star ratings feedback」（语料仅含表体文字，无表格图像）
> 核心结论：**提示越靠漏斗后、信号强度越低**，所以要把弱信号问题延后，先收高信号。原表四列照录：

| Prompt（提问） | Customer response（回答） | Signal strength |
|---|---|---|
| How do you decide whether to try a game? | I wish there were star ratings. | **High** |
| Talk about your typical gaming session. | The last couple of games I tried sucked. | Medium |
| Any feedback about gaming on Facebook? | It’s hard to tell which games are good. | Medium |
| Tell me about a time when you wished you could see star ratings on apps. | Definitely. Just the other day, I… | Medium |
| Rank these in importance to you: genre, star rating, friends who play, description, or popularity | Star rating ranks third. | Low |
| Do you think star ratings on apps would be helpful? | Yeah, sure. | Low |

> [!note] 响应分析（Response analysis，p163）
> 访谈后要写下 takeaways，并判断每条回答的**信号强度**以评估不同因素的相对重要性。同理，漏斗前段拿到的**动机**会给后段的建议「定语境」：如果用户本来就不太找新游戏，他对 star ratings 的意见就没那么重要；若他是新游戏的狂热搜索者，分量就大不同。

##### Sales Calls（p163）

> [!note] 销售电话里工程师与销售的目标差异（p163）
> 工程师有时被叫去旁听销售电话：给客户技术答案、给客户留下印象、讲 roadmap、评估特殊需求的可行性。销售想要的 persona 信息与你大量重合，所以可用于 [[客户发现]]；但**目标不同**：

| 维度 | 工程师（你） | 销售（salesperson） |
|---|---|---|
| 目标 | 搞清目标受众与产品 roadmap | 卖出一个**实实在在的产品** |
| 时间尺度 | 可能规划**一年后**才发布的版本 | 多半想**下一两个季度**就成交 |

> [!tip] 上销售电话前的对齐清单（p163–164）
> - 事先**对齐访谈目标**，向销售请教「该说什么、不该说什么」——这让销售更愿意把你加进这些宝贵对话。
> - 明确**你在 roadmap 上愿意/不愿意承诺什么**。
> - 会上销售希望你帮他**建立信任**——靠**共情并倡导（advocate）客户需求**，客户通常能察觉被操纵或「被推销」。
> - 在销售设定的护栏内，**带上同一套科学心态**；愿意接受产品反论点为真：也许产品解决不了这客户的问题，也许还需要打磨。**现在澄清，好过痛苦集成与谈判之后再发现。**
> - 同样用漏斗：**先听再说产品想法**。作者例：想吸引成熟的高质量游戏工作室，觉得 App Center 会是展示好去处——但开发者真正渴望的也许是**稳定的 API 与更好的内购支持**？
> - **坦率说明不合格条件（disqualifications）**：例如他们不想要「在多数机器上跑不了浏览器的图形密集游戏」的开发者。先把边界立清楚，避免彼此浪费时间。

##### Customer Discovery Surveys（p164）

> [!note] 问卷的定位（p164）
> [[客户发现]]问卷比访谈**覆盖更广**地确定用户需求，但**不如访谈自适应、不如访谈深入**。关键用途：**找出值得访谈的人**。问卷基本是访谈的压缩版，所以多数建议照样适用：

| 原则 | 说明 |
|---|---|
| 先开放 | 从开放题开始 |
| 定 persona | 尝试确定 persona |
| 问行为/场景而非意见 | 问具体行为和场景，不要问观点 |
| 定优先级 | 尝试确定优先级 |
| 让人愿意填 | 视受众提供**激励**，或直接告诉他「我们在听，你有机会影响产品方向」 |
| 筛后续深聊者 | 结尾筛选愿意进一步交流的人——问卷是**访谈线索（leads）的绝佳来源**（CDI 和销售电话结尾也能做这事） |

**App Center 问卷原文（p164–165）：**

> The Facebook Games team wants to hear from you! We’re trying to make sure you can discover great games and, to guide our feature roadmap, we want to hear more about what you like and don’t like.
> - Have you tried gaming on Facebook?
> - Do you have any feedback from your recent experiences discovering or playing games on Facebook?
> - How important was this to your enjoyment?
> - Name some games you really enjoy or have played a lot.
> - Think of some recent games you’ve noticed. How do you decide whether to try one out?
> - Think of the most recent games you tried out. How did you discover them, and what did you think of them?
> - Would you be interested in chatting with a member of the team and sharing more?

##### Networking with Interviewees（p165）

> [!note] 访谈 = 建立人脉的机会（p165）
> 第 5 章讲过「用户互动心态」的关键使能器是：**手边有一群容易联系、可索取反馈的可信之人**。访谈时要留意这几类受访者：给出**有洞察力反馈**的、**完美体现某 persona** 的、产品做出来后**可能是早期采用者**的——问问他们是否愿意保持联系。

> [!tip] Reference customer（参考客户，p165）
> **[[Reference Customer]]** = 一个**真人 or 真公司**，用来代表更广的 persona。他们可以当 **design partners（设计伙伴）**，引导你走完需求与反馈；之后市场部可以引用他们，向别人展示「像他们这样的客户」在用你的产品。这就是 [[目标受众]] 从纸面落地的关键触点。

##### Customer Interviews Rules of Thumb（p165）

> [!note] CDI 与问卷通用的访谈规则（p165–166）——建议默写
> 1. 让受访者**感到被欢迎**表达意见、反馈和困惑。
> 2. **越少引导，越可信**——把它当成访谈早期的**最高优先级**。
> 3. 问**中性问题**，剥离你自己的一切欲望。
> 4. 问**具体情境**而非抽象意见与推测——"Tell me about a time when" 常是好开头。
> 5. 访谈/问卷后**写下 takeaways**，并按**信号强度**标注，以记住这些问题有多紧急。
> 6. 借受访者的**引荐（introductions）**做后续跟进。

#### Crafting and Communicating a Target Audience（p166）

> [!abstract] 本节任务（p166）
> 访谈加上市场调研等数据后，你可以头脑风暴不同产品概念，并把它们与 [[目标受众]] 配对；必要时带着这些 persona 再修产品论点。两步走：**①对用户做出有说服力且可操作的抉择；②把抉择传达给团队、让所有人 buy in。**

##### Choosing a Target Audience（p166）

> [!note] persona 与目标受众的定义（p166）
> 第 1 章里场景角色的要素是：①**[[Persona]]** = 人口统计特征 + 一组手段（means）；②使用产品的**动机**。**[[目标受众]] 是 persona 的泛化版本**，这些潜在用户应当：
> - 基于**真实世界的人口统计**；
> - 有**充分的动机**使用产品，**尤其是相对于竞品**；
> - 拥有**购买与使用的手段**；
> - **没有** compelling 的**不使用**动机。

> [!warning] 新产品必须从小受众开始（p166）
> 你很难同时激励所有人、所有地方。要找到**现有产品没服务好的核心受众**并聚焦，之后再扩张。原文三个例子：
> - **Facebook**：先是美国大学生 → 高中生 → 所有英语使用者 → 再国际化。
> - **Stripe**：先用「7 lines of code」吸引创业开发者与技术创始人 → 后扩展到企业用法，并为非开发者、vibe coders 做 no-code 方案。
> - **Temporal**：先聚焦大型科技公司里**写 Go 的基础设施工程师** → 后扩展到写其他语言的金融与产品工程师 → 再加企业级和 AI 特性。

> [!tip] 如何找到更小的 cohort（p167）
> 人的需求**不是随机的**，常常成「相互增强的组」。要从访谈里收窄，就去找**相关联的动机集合（correlated sets of motives）**。Facebook 访谈后的分组：

| 群体 | 原文画像 |
|---|---|
| **Casual social gamers（休闲社交玩家）** | 想要**社交语境**、**炫耀（show off）**的能力、有**很多朋友在玩** |
| **「Mid-core」 gamers（中核玩家）** | 被硬核玩家玩的**复杂战术/策略游戏**吸引，但不愿投入同样多的时间和钱；往往**注重隐私**、**喜欢竞争**、追求**好评如潮的优质内容** |

##### Gaining Alignment with Personas（p167）

> [!note] 为什么要写下来（p167）
> 如果团队每个人脑中想的是同一类用户、同样的需求，他们就能各自做出好决策，至少是**指向同一方向**的决策。产品越复杂，全员用 persona 保持同频就越关键。把目标受众的需求**收集到一处**，就能用它对齐「什么叫成功」：**如果三项 table-stakes 需求只满足了两项，就没做完，还不能 ship。**

> [!warning] 同时写出「你不服务谁」（p167）
> 这就是 **[[Nonpersona]]**。它能帮你避免增加那些**拖慢开发却不服务眼前目标**的工作——也就是 **scope creep（范围蔓延）**。做法：在共享文档（可能是幻灯片）里写**令人记得住的 persona**，配上**角色速写（character sketches）** fleshed out 他们的使用动机；**链接到访谈记录原文**，以便有人质疑「你怎么得出这些、它们是否真的代表现实」。让 persona 好记的一个办法是**起抓人、有画面感的名字**。

> [!note] 旁案例：Mort / Elvis / Einstein 争议（p168）
> 作者 2005 年在 **Microsoft Developer Division（DevDiv）** 初次接触 persona。这些 persona 外泄后成了有争议的梗，但其实很有效——作者至今视其为「用 persona 对齐庞大工程师与 PM 组织」的典范。DevDiv 负责 Visual Studio，尤其是 Visual Basic、C#、C++ 的编译器、运行时与 IDE。

| Persona | 原文定义 | DevDiv 分配 |
|---|---|---|
| **Mort** | opportunistic developer；喜欢为眼前问题做快速能用的方案，重生产力、**按需学习**；可能靠写码补贴另一份主业（如会计） | **Visual Basic** |
| **Elvis** | pragmatic 且忙碌的 application programmer；为问题域造具体、持久的方案；**边做边学**，好快速转向下一个问题 | **C++** |
| **Einstein** | paranoid 的 system programmer；需要造通用、高效的方案；常**提前学习**再动手 | **C#** |

> [!warning] 原文分配与直觉相反 / 争议要点（p168）
> 上表分配照原文逐字核实：**C# → Einstein，C++ → Elvis**，这与「偏执的系统程序员更该对应 C++、务实的 application programmer 更该对应 C#」的直觉相反——**可能是原书笔误，复习时请回看 PDF 确认**。争议本身作者有交代：公开后开发者反弹，没人想被叫 Mort（该名在英国文学里常是笨拙角色）。作者的辩解是：①取抓人的名字这个做法是对的、确实对齐了 DevDiv；②取名 Mort **不是贬低**，而是反复提醒 Visual Basic 团队要**持续简化抽象**；③一个人可因情境拥有多个 persona（写小效率脚本时是 Mort，给固件代码库提交时是 Einstein）；④**persona 不是刻板印象**，不应成为把 C++ 做得无谓困难的借口；⑤按 persona 区分语言让产品**既整体又各有特色**。

##### Audiences for the App Center（p169）

> [!note] 三个 App Center persona 速写（p169）——用具体性别与金额唤起画面
> 作者加了第三个 persona「**whale**」（鲸鱼）：free-to-play 游戏业术语，指**花大钱的玩家**。该行业大部分营收来自**小部分玩家**，所以必须捕捉这个 persona——所支持游戏的商业模式依赖这类用户。

| Persona | 类型 | 原文要点（动机 / 手段 / 行为） |
|---|---|---|
| **Penny Pincher** | social gamer | 重视**与朋友保持同步**；觉得游戏是消磨时间和陪朋友玩的有趣方式；**不爱竞争**，不认为自己算「gamer」。偏好轻量、映射现实生活或演绎 relaxed life 幻想的游戏。**只玩免费游戏**，可接受偶尔看广告，但**不会买游戏内附加项** |
| **Moby (the whale)** | power user / 鲸鱼 | 狂热社交玩家，做什么都全力投入。喜欢和朋友玩、争高排名（竞争或合作）；愿意为**能向朋友炫耀的内购升级**或**加速进度的省时道具**付钱 |
| **Patton**（以二战美国将军命名） | mid-core gamer | 已在玩 PC 游戏，但**嫌高价不值**；想要有策略的 meaty game，却不想为可能不喜欢的 AAA 硬核游戏 + 游戏机箱一次性付 **$1000**。看重 mid-core 便宜游戏、质量与沉浸感；喜欢和玩家朋友一起或单人；**先试后买**就愿意付费，愿意尝试**口碑好**的游戏 |

> [!tip] 场景速写的用法与战略含义（p169–170）
> 作者特意用**具体、带主张的语言**（具体性别、具体金额）唤起强画面——具体比干巴巴的属性罗列更好记。但这些描写是为了**引发有成果的讨论**，不是狭窄、规定性的属性清单；不承认现实中用户更多样，就有把 persona 变成**刻板印象**的风险。
> **Patton 是最具推测性、也最想拉进 App Center 的 persona**：Patton 比 Penny 少，但幸运的是有 [[Reference Customer]]——平台上的游戏 **War Commander** 服务 Pattons 且**人均收入不错**，成功到团队希望能靠吸引并突出更多强游戏来复制它。
> 作为**市场（marketplace）**，还有硬币另一面：**开发者 persona** 也必须有。War Commander 的开发商 **Kixeye** 是 mid-core 游戏开发者的代表，需求与做 Farmville、Cityville 的休闲游戏工作室 **Zynga** 截然不同。Kixeye 也是参考客户——跟它聊能了解类似工作室，指向它的成功能吸引其他工作室来。

> [!note] 更新后的产品论点（p170）
> **The App Center will help social gamers, in particular Pattons, discover great games being played by their friends, and incentivize game studios to compete for placement in the App Center within more diverse genres by building quality apps. This will in turn grow the Facebook gaming ecosystem to new demographics.**
> 相比 p156 的初始版本，新增了**「尤其是 Pattons」**、**「在更多样的品类里」**、**「把生态扩展到新人群」**——这就是 persona 工作反过来修订产品论点的实例。

##### Nonpersonas（p170）

> [!note] App Center 明确的「非受众」：硬核玩家（hard-core gamers）（p170–171）
> 他们对休闲游戏兴趣较小，因为愿意投入更多时间与金钱到**高级体验**上，而这些体验**在浏览器里拿不到**。作者立刻澄清边界：这**不是**说不会有硬核玩家在 Facebook 玩游戏，而是团队**不会特意花力气去吸引他们**。于是当有人提出一个看起来是给硬核玩家的功能时，团队就能**降级它并说清为什么**——这正是 [[Nonpersona]] 的日常用途。

> [!warning] 作者自己的教训：匹配（matchmaking）项目为何该被砍（p171）
> 作者在 Games 团队时是**竞技桥牌选手**，常参加线下与线上、和陌生人对打的比赛；也是很强的 Words with Friends 玩家，苦于找不到有竞争力的朋友。App Center 之后他的心头好项目是做一个**基于技能的匹配服务**，让玩家能和水平相当的陌生人打竞技游戏。他花了不少时间写提案，却始终说服不了管理层，而对方除了「优先级不够高」也说不出理由。
> **[[Nonpersona]] 本该带来清晰、并省下大量时间**：硬核玩家太爱游戏，以至于**愿意和陌生人玩**；而 Patton 更想**和朋友玩**。因此匹配服务对目标受众没有吸引力，投入其中是个站不住脚的提议——「管理者说不清为什么拒绝」正是缺少 [[目标受众]]/[[Nonpersona]] 书面陈述的症状。

#### Selecting Features Based on a Target Audience（p171）

> [!note] 功能选择的试算（p171）
> 假设 App Center 这样列应用：①**精选新游戏**（编辑认为好的）；②基于**质量 + 好友活动 + 与用户已玩游戏的相似度**做**个性化排名**。第一近似下三个 persona 都会喜欢这些属性——都在和朋友玩，都在某种程度上偏好好游戏。支撑论点：「a place for Facebook users to discover great games relevant to them. Developers will be incentivized to create awesome games, which will increase engagement, which will bring revenue to Facebook via in-game purchases and advertising.」

> [!warning] 对每个 persona 写反论点（p171–172）
> | Persona | 反论点 | 作者判断 |
> |---|---|---|
> | Penny（低意愿休闲玩家） | 她可能**不够主动**到 App Center 来，更可能响应朋友的**直接邀请** | 较有说服力 |
> | Moby | 比 Penny 更可能来，但**不是探索者**——可能就守着自己投入很多的那款现有最爱游戏 | 较有说服力 |
> | Patton | 可能找不到足够多合口味的游戏，在 App Center 还没起步前就**严厉否决它** | **可以修（fixable）** |
>
> 作者认为 Penny 和 Moby 的反论点更可信：会有一些人用，但不像大获全胜；Patton 的反论点看起来可修。于是回看 Patton 的需求（**沉浸感、可负担、朋友、质量**）与手段（**愿意为他喜欢的东西花钱**），补充范围为：①允许**按品类筛选游戏**（Patton 可滤掉 Farmville、只看策略游戏）；②**委托定制几款首发游戏**，让 Patton 一上来就有得玩。

##### Keeping Your Focus（p172）

> [!warning] 半吊子服务 = 失败（p172）
> 要赢得客户，就得**解决一个完整的问题**。「Half-catering to two different personas is like designing a **2XL shirt with size S sleeves**——技术上小尺码的人能穿，但他不会想穿。」
> 反例（Facebook Games）：做一个**让游戏向用户预收费的商店** + **好友游戏邀请**（比如邀请朋友来帮你的模拟农场帮忙）。两者各自都是好功能，但**带付费墙的游戏邀请转化率不太可能高**；它们服务的是**不同 persona**，长期看没问题，但对首个版本**不够聚焦**。

> [!tip] 聚焦为何难（p172–173）
> ①这三个功能大概率**不是最低垂的果实**，别的功能会很诱人；②做休闲游戏的**工作室会强烈要求新功能**，若暂停开发去攻中核市场，他们可能不耐烦；③**用户也会提功能需求**。这就是为什么广泛沟通、让全员在 [[目标受众]] 上对齐如此重要。更多优先级内容在第 7 章。

#### Multipersona Products（p173）

> [!abstract] 多 persona 产品定位（p173）
> 大多数成功产品最终都服务多个 persona。常见二分是 **power users vs regular users**（第 8 章展开如何两者通吃）——Moby 相对 Penny 就是 power user，但同属社交游戏类。有时 persona 代表**不同类别**：Patton 与 Moby 都是狂热玩家，细节却不同。服务多样 persona 是产品**达到规模**的主要方式之一，正如电子表格如今被营销人、会计、科学家等许多群体使用——它既**可扩展**（让不同职业为完整问题优化），又**通用**。每个 persona 在产品周期每一环（访谈、优先级、测试、营销、样例、文档）都需要特别关注。本节三件事：persona 动机冲突怎么办、评估各群体带来的价值、据此决定给谁投入更多。

##### When Personas Are in Conflict（p173）

> [!note] 三组典型的动机冲突（p173）
> | 场景 | 一方 | 另一方 |
> |---|---|---|
> | 网约车司机 vs 乘客 | 司机想**多赚钱** | 用户想要**安全、便宜、及时**的行程 |
> | 博客平台作者 vs 读者 | 作者想要**大受众和触达手段** | 读者想要**好内容、无垃圾信息的收件箱** |
> | Facebook 游戏开发者 vs 玩家 | 开发者想访问**用户数据（如好友列表）**让游戏裂变 | 用户想**保住隐私** |
>
> 驾驭对立 persona 的不同激励，是**最难也最有价值**的产品问题之一。

> [!warning] 实例：Multiapping（多开应用，p174）
> 在美国，Lyft 和 Uber 是最流行的网约车 app。作者在 Lyft 叫车，盯着地图上的点，发现它**离自己越来越远**——司机在开走！持续几分钟后他取消订单，弹出对话框问原因，其中竟有专门选项「**The driver is driving away**」。为什么会有这个选项？当天晚些时候他又叫了一辆 Lyft，发现司机仪表盘上**装了两部手机**；快到目的地时，司机打开另一个网约车 app，在他下车前就接上了 Uber 的新乘客。作者恍然大悟：司机在 **multiapping**——想象另一位乘客看着司机为送「我」而走错方向时的困惑。
> 这是典型的**激励错配**：司机想同时为 Uber 和 Lyft 干活多赚钱，「我」想要可靠、准时的行程。据作者调研，Lyft/Uber 检测到违规会**警告、停权或封禁**司机，以此把激励重新对齐。

> [!note] 反面/正面教材：星级评分的采样权（p174–175）
> **Facebook Games（做对）**：推出 App Center 星级评分时，不想让游戏开发者「操纵系统」——开发者应该靠造好游戏让用户想玩，星级让他们对此负责。但工作室也想赚钱，可能用各种阴影手法刷榜。做法：**不让开发者控制「何时评、谁来评」**，而是在 **Facebook.com 的 news feeds 和侧边栏**向用户展示评分。这种**无偏的随机采样**得到来自喜欢与不喜欢游戏的用户的评分，游戏星级分布在 **约 3 到 4.5** 之间——评分看起来**有意义**。
> **Apple（做错）**：开发者可以**提示用户给 app 打分**——你大概见过在你刚做完最爽的动作后弹出「Are you enjoying this app?」，而且**只有回答「是」才被要求评分**。过去 App Store 里有名 app 星级很低，如今除非有政治争议或重大失误，否则**一律 4.5 星以上**，评分**几乎无用**。

##### Understanding the Value of a Customer（p175）

> [!note] 每个客户都给生态带来价值（p175）
> 价值形式可能是：写内容、报 bug、提供商品/服务、付钱给公司（钱可用于资助产品改进）。**理解这种价值，然后培育那些你需要更多贡献的用户。**

| 案例 | 价值机制 |
|---|---|
| **Wikipedia 编辑** | 人数相对读者可能很少，但**影响巨大**——没有他们网站就会崩塌 |
| **Facebook Games 的 Penny** | **不贡献营收**，但帮助游戏达到 **critical mass（临界规模）**，从而吸引愿意付费的 Moby 等其他 persona。这在今天看似显然，但免费游戏开始赚大钱时曾让全世界惊讶——大概是某位 product-minded 的人想通了这套商业模式并 pitch 出来 |
| **网约车司机** | 价值是**动态的**、随市场因素变化：司机稀缺时价值更高；提高报酬会让更多司机上车 |

##### Prioritizing Among Competing Personas（p175）

> [!warning] 多边市场要在各「边」之间排优先级（p175–176）
> 若产品是 **[[多面市场]]**，就必须在各边之间排功能优先级——这是「选择目标受众」的特例。像内容创作者与读者，两边都要持续成长，但总有一边需要更即时的关注。搞错的产品会陷入麻烦。
> 案例 **stackoverflow.com**：历史上它执着于「**answerer（答题者）**」persona——用反馈、声望系统、专门留言板、成就等激励，得到 upvote、感觉自己在帮忙很爽。但随着 **AI 助手兴起，读者不再来**，答题者得到的 kudos 变少。他们的贡献其实**同样甚至更加重要**，因为 **AI 正在读取和使用这些答案**——可你如何知道某个 AI 用了你的答案？若贡献枯竭，AI 的答案也会因未回答问题积压越来越多而受损。软件工程社区需要**重新平衡激励**：给答题者一些爱，同时把答案送到用户提问的地方。

#### Chapter Summary（p176）

> [!abstract] 第 6 章总结（p176）
> - 软件团队应有一份**正在服务的 persona 清单**：包含这些用户的**背景与动机**的细节，并说明他们**给社区带来的价值**。
> - 用 persona 清单对齐团队 ⇒战略决策更容易：①**设计讨论更容易**，因为大家对目标用户有共同概念；②**解决完整问题**，persona 细节会促使你发现缺口；③能从候选 persona 中**选出目标受众**，也就是给不同 persona 排优先级，进而让**功能优先级**容易得多。
> - 确定这些 persona 通常需要**与用户交谈**；CDI 是好办法，但记住很多用户**难以预测和表达**他们真正想要、实际会用的东西。为拿到最好信号，要**消除提问中的偏见**，并**试探用户信念的强度**。

#### Exercises（p176）

> [!note] 练习场景：Applebingoo Maps（p176–177）
> 做一个类似 Google/Apple/Bing Maps 的地图 app，目标是**混合模式出行导航（mixed-mode travel）**：bike+transit 或 car+transit。两条产品论点：①已有数据表明混合模式出行相当常见，认为已有混合出行的人会因「整体性导航」的额外便利而切换到 Applebingoo Maps；②若混合模式出行更方便、更易发现，人们会**更多地使用公共交通**，最佳做法是提供「先到火车站/公交站、再到目的地」的路线。将访谈几十位**住在城市、能用到高质量公交**的人。逐题做完再看答案。

| # | 题目（p177） |
|---|---|
| 1 | 先选受访者：写 screening survey 的问题，确保访谈到几个不同群体且人数合理。你问什么、选谁？ |
| 2 | 访谈第一阶段：理解受访者的动机与知识。提出几个可讨论的问题。 |
| 3 | 你在访谈一位**偶尔/很少坐公交**的人，想验证第二条论点（能否提高公交乘坐率）。你问什么？什么样的回答能表明想法好坏？ |
| 4 | 写一段 persona 段落，代表**作为 Applebingoo Maps 用户的你自己**以及你对本地交通方式的立场（泛化地写）。想象你被访谈、还有几个人给了类似回答。给 persona 起个好玩的名字。 |
| 5 | 访谈最后阶段：如何针对你的具体产品想法拿到反馈？ |

#### Answers（p177）

| # | 参考答案要点（p177–178） |
|---|---|
| 1 | 先问 transit 是否可能用于他们的出行，car、bike 问类似问题；三种方式各问使用频率。锁定**有公交可用、且有自行车和/或汽车**的人。论点①选**经常或偶尔坐公交**的；论点②选**很少或从不坐公交（但有可能坐）**的 |
| 2 | 先细化出行模式；把问题分给**通勤**与**差事/个人出行**（动态不同）。通勤问题示例：“Talk me through a typical recent commute at a high level.”（中性问法，不是「你为什么不更多坐公交？」；要他**模拟**通勤，可能揭示意外洞见或解释后续回答）；“How satisfied with your commute are you, and why?”（留意 parking、traffic、气候影响、行程长度，或意外答案如**公寓车库电梯常坏**、**公司找不到能给车充电的车位**） |
| 3 | 提示：“Talk about the prospect of using transit (for your commute/chores).”——不「引导证人」去谈混合模式导航，也不让他因不坐公交而难堪。预期回答「too slow」「service too infrequent or unreliable」；对论点更有意思的是**对公交选项缺乏认知**（Maps 可凸显）、「I’m too far from the station」（车/自行车可 bridging）、付公交费很麻烦、不熟悉没设好。若常听到这些，团队也许该做**与公交运营商的支付集成**，而不是最初的想法 |
| 4 | 郊区铁路迷 persona「**Suburban Rail Stan**」：住在有火车 nearby 的郊区、有车；偶尔坐公交因为火车不覆盖大多数行程；进城时**开车到 park-and-ride 再坐火车**；喜欢这样避免城市开车停车压力、或减少碳足迹；可能在火车上阅读或工作，不介意行程久一点（不看作失去的时间）；恼火地图 app 不支持他的用例。作者提醒：写「他把挫败感发泄到技术书写作里」就**太具体了** |
| 5 | 目标是**尽可能高保真地模拟真实处境**。若有原型（哪怕是 AI 生成的），让人用**他们日常通勤的地点**去操作。最终要同时拿到「对产品概念的反馈」和「是否会改变通勤模式」——把**混合模式导航与他们传统方式并排摆放**让他们比较 |

#### 复习检查清单

- [ ] 1. 五种 straw man user 分别是什么？各自最典型的原文例子？为什么「稻草人」危险？
- [ ] 2. 两家社交卡牌游戏公司的对照说明了什么？video chat 为何是「手头有什么就 needing 它成为 killer feature」的偏见案例？
- [ ] 3. App Center 的初始产品论点原文三要素是什么？product thesis 的定义？product antithesis 与 null hypothesis 的类比？原文那条反论点怎么写的？
- [ ] 4. [[客户发现]]的目标是什么？为什么是 problem space 而非 solution space？三种常见方式？拿到访谈机会的五种技术？
- [ ] 5. 完整 CDI 的三个基本目标？两条最佳建议（a、b 分别是什么）？漏斗三段各自的提问示例？
- [ ] 6. 为什么「用户主动提出的请求」比「你介绍后他说喜欢」信号更强？为什么要故事而非直接问需求？故事的三个优势？
- [ ] 7. privacy 案例中为什么不能问 “Do you care about privacy?”？三种把回答翻译成产品改动的方式？Table 6-1 的六级信号强度排序？
- [ ] 8. 销售电话里工程师与销售的两处目标差异？护栏内的三条动作？为什么要坦率说明 disqualifications？
- [ ] 9. 问卷与访谈相比的取舍？问卷六条原则？App Center 问卷原文最后一条 CTA 是什么？
- [ ] 10. [[Reference Customer]]的定义与作用？访谈规则六条（Rules of Thumb）？为什么开头的内容信号最高？
- [ ] 11. [[目标受众]]的四条判据？Facebook、Stripe、Temporal 的扩张路径数字/事实？casual social gamers 与 mid-core gamers 的动机差异？
- [ ] 12. 为什么必须写 [[Nonpersona]]？Mort / Elvis / Einstein 各自定义与语言分配（含原文反直觉之处）？Persona 不是刻板印象的四点理由？
- [ ] 13. Penny Pincher / Moby / Patton 三人速写的关键差异？War Commander 与 Kixeye 为何是参考客户？更新后产品论点新增了哪三处？
- [ ] 14. 三个 persona 的反论点各是什么、作者判断哪个「可修」、如何修？2XL shirt with S sleeves 比喻说明什么？不互补功能的 Facebook 例子？
- [ ] 15. 三组 persona 冲突？multiapping 故事的三个关键观察？Facebook 星级采样（3–4.5）与 Apple（4.5+）的做法差异？Penny→Moby 的价值链？stackoverflow 的 answerer/reader 失衡？
- [ ] 16. Applebingoo Maps 练习的两条论点？screening survey 如何选人？「Suburban Rail Stan」persona 的原文细节？为何不能写得太具体？

---

### 第 7 章 Discovering Your Product Through Simulation（p179）

> [!abstract] 章首题记与定位（p179）
> 引 Steve Jobs：**必须从顾客体验出发倒推技术，不能从技术出发再想办法卖给谁**。第 6 章发现了客户、打磨了产品论点，但刻意**没怎么想解决方案**；本章打开闸门转向产品发现——场景由 character 与 simulation 构成，目前只有 character，现在该写 simulation 了。你欲造的产品**还不存在、没有任何故事被讲过**，若想第一次就做对，就必须写**微型科幻小说**，预测用户将如何驾驭你给他们的新超能力。「great journey from product land to system land」自此开始。

> [!warning] 案例真实性声明（p182）
> Kabletown / Helpy McHelpface 案例**是虚构的（fictional）**，但融合了真实公司正在试验的产品面向——没人确知结果如何。所有数字（65%、15%、80%、2.1→3.5、95%、90% 等）都是**为教学构造的示例，不是实证研究**，复习时不要当成行业基准。

#### From Vision to Requirements（p179）

> [!note] 从中大型项目经验提炼的六站行程（p179–180）
> 晚期冒出的需求是软件开发的眼中钉：来自用户反馈，或设计与实现中才注意到，导致 roadmap 延误、scope 增大。很大原因是 **discovery 工作不足**。为减少惊喜：

| # | 步骤 | 产出 |
|---|---|---|
| 1 | 用用户场景**完成产品愿景** | [[North Star Scenario]] |
| 2 | 把 North Star 切碎成需求 | [[Use Case Compendium]] |
| 3 | 创建 roadmap，聚焦**覆盖最重要需求的第一里程碑** | 里程碑定义 |
| 4 | 提出第一里程碑要造什么， fleshed out 详细故事 | [[用户流程]]（若展示 UI 则叫 storyboards） |
| 5 | 为每个选中的 use case 加**详细系统需求**，必要时回喂原始需求 | 系统需求 |
| 6 | 基于用户流程写 [[JTBD]] 清单 | jobs to be done 清单 |

> 走完这一步就从 **discovery** 过渡到 **definition**（更详细的设计，见后续章节）。没有流程能让你全知，晚期仍会学到惊喜，但**惊喜的尺寸应小得多，且 hopefully 不致命**。

> [!info] 建议复习原书图表：第 181 页 - Figure 7-1「An example product discovery process」（语料仅含图注，无图本体）
> 核心结论：把围绕产品发现的流程**切成三份文档**，分别解锁三个瓶颈：

| 文档 | 定位 | 至少包含 | 解锁（Double Diamond 术语） |
|---|---|---|---|
| **Product brief**（产品简报，也叫 problem brief / one-pager） | 让所有人对齐目标的愿景文档 | 产品论点/反论点（第 6 章）、目标受众、要跟踪的目标或产品指标（第 5 章）、north star scenarios | **unblock discovery** |
| **[[PRD]]**（Product requirements document） |  fleshed out 产品应有的属性，兼顾长期与第一交付物/里程碑，**prescriptiveness 降到最低** | 见 p191 四项 | **unblock definition** |
| **Product specification** | 展示产品**该如何设计** | 详细设计 | **unblock development** |

> [!note] 不论团队用不用正式流程，都要守住三个属性（p181–182）
> 1. **正式或非正式地把工作分成 why / what / how 三阶段**（都从用户视角）：阶段 1 关注用户**为什么**要我们行动，阶段 2 关注用户**要求什么（what）**，阶段 3 关注用户**如何（how）**达成目标。每阶段都要警惕**rathole（钻牛角尖）**——别想还不需要想细节。
> 2. **每阶段都用场景模拟确保对齐、解决完整问题**——即 **[[场景驱动发现]]（scenario-driven discovery, SDD）**。
> 3. **允许向更早阶段反馈**：做 product spec 的工程师/设计师要与做 product brief 的工程师/PM 紧密合作、持续学习。没有反馈就成了 **waterfall（瀑布）**——它在软件开发的混乱中已失宠：早期过度思考（因为后期难改），同时又**无法适应变化的信息**。

#### Case Study Introduction（p182）

> [!note] Kabletown 的现状与数字（p182）
> 设定：你在 **Kabletown**（一家互联网与有线电视提供商）的 support engineering 团队，团队章程是「让支持顺畅运行」。有一个**遗留的自动化系统**在人工介入前先与客户聊天，但用的是**前 LLM 技术**，对客户多样需求**太不灵活**。客户说**讨厌 Kabletown 的支持、觉得被困住（trapped）**；人工支持 agent 不堪重负，用户等邮件和聊天回复要**好几天**。
> 关键数字：**top seven types of account actions 占 65% 的支持量，而当前方案只有效自动化了约 15%**。

| 术语（p182–183） | 定义 |
|---|---|
| **Assistant** | 能在**与用户的一次交互中**回答问题、做分析、执行任务的 AI |
| **Agent** | 还能**自主地朝某个目标规划与行动** |
| **Tool** | 一个带**描述**的函数，告诉 assistant 或 agent 如何使用它 |

> [!warning] 术语使用约定（p183）
> 因为 Kabletown 还不确定自己需要 agent 还是 assistant，作者在**不需要精确时混用这两个词**。复习时注意区分：assistant 是单次交互，agent 多 autonomous planning/acting。

##### AI Assistant Product Brief（p183）

> [!note] 产品名：**Helpy McHelpface** — “will revolutionize technical and account support at Kabletown”（p183）
> **产品论点（两条基本主张）：**
>
> | 主张 | 原文要点 |
> |---|---|
> | **Reduced user frustration** | 用户对当前 assistant 不满：它多数请求做得差，而且**连何时该转交人工都搞错，错率 80%**。Helpy 靠更好理解用户意图，会比旧技术更好地直接与客户沟通，降低挫败感 |
> | **Lowered support toil** | 今天的 assistant 做任何改动都得拉人工进来。给 Helpy **tools** 去改账户、创建预约、订购寄送包裹，可以自动化**剩余未自动化支持量的一半以上**，通过加速这些 routine-but-toilsome 动作，大幅改善等待时间与用户幸福感，同时缓解支持代表的积压 |

> [!warning] 反论点 / 风险（Antitheses/risks，p183）——写下来以便认真对待
> 1. Helpy 会采取**不该采取的行动**，让用户不快地惊讶。
> 2. 用 **assistant 而非自主规划 agent** 做不到这些，导致构建与运行成本上升。
> 3. **知识库不够好**，无法提供 Helpy 需要的上下文。

> [!note] 产品简报其余字段（p184）
> | 字段 | 内容 |
> |---|---|
> | **Target audience** | 两个 persona（可能先做其中一个）：**Account support user — Tinker Tia**（老客户，想改账户：升级/降级服务、增加或升级硬件）；**Technical support user — Sad Lisa**（新入网客户，有东西坏了想修好） |
> | **Product goals** | 首要：提高用户幸福感、改善支持积压，**且不靠大举招人**；认为可同时做到。**不追求短期盈利** |
> | **Adoption metric** | 完全自动化的支持交互占比 **15% → 65%** |
> | **Value metric** | assistant 与人工支持后的客户满意度 **2.1 → 3.5（满分 5）** |
> | **KPI** | **Profit-neutral**。虽希望长期降低人工支持开支，但也可能因「更容易降级套餐」而降低收入；**跟踪降级（downgrades）**以了解收入影响 |
> | **North star scenarios** | 原文写 “We’ll circle back to this section later.”（稍后回来补） |

#### Finish Your Product Vision with North Star Scenarios（p184）

##### Scenario-Driven Discovery（p184）

> [!note] [[场景驱动发现]]（SDD）的定义与来历（p184）
> **Scenario-driven discovery (SDD) = 在整个发现过程中使用场景的做法。** 作者声明这个词是他**发明的**，但实践不是——行业内最相关的概念是 "scenario-based design"，但不算广为人知，作者想要一个**专门指向「用场景去猎取需求与 jobs-to-be-done」**的词。

> [!note] 为什么场景能保证交付完整且有用的产品（p185）——四条理由
> 1. 通过凸显角色需求，**把 why 说清楚**，确保需求与原始意图对齐。
> 2. 照亮**完整的故事**，更可能发现重要功能或 edge cases。
> 3. 故事比抽象需求清单**更难被误解**；共享一套故事让团队更易对齐。
> 4. 在场景里**找 plot hole 比调试需求清单更容易**。

> [!tip] 同一场景在三份文档里的不同称呼（p185）——复习钩子
> - **Product brief** 里的场景叫 **[[North Star Scenario]]**：你全程携带的一组精选故事；向人解释你在做什么时讲它；它**证明并喂给产品需求**，日后用来检查漏建了什么；可拿来做 demo，并衍生出市场材料、getting started guides、samples。
> - **[[PRD]]** 里场景被切成细粒度的「**需求**」，敏捷方法里叫「stories」。
> - **Product spec** 里场景叫 **[[用户流程]]** 或 storyboards。

##### Brainstorm Scenarios as a Team（p185）

> [!note] 协作写场景（p185–186）
> 并非每个工程师都喜欢写完整用户故事：有人因陌生而发怵，有人天生**爱批判而非从零创作**。破法是**结对或组队**：一人写出场景内核，另一人补步骤；人人带着共享所有权与工匠感离开。像任何头脑风暴一样，要**接纳每个人的想法并在其上构建**。

> [!warning] 头脑风暴中的「时间线错位」（p185–186）
> 作者观察到：不同人（常是无意识地）**脑中的时间线不同**——有人看长期、有人只看未来几周；有些工程师角色更前瞻，有些更战术化。做法：**允许人们畅想未来**，并明确告诉团队「某个故事里依赖昂贵功能，**不代表它很快就会被建**」。这能化解「以为你要把每个功能都塞进首个版本」的紧张。保持这种心态**直到做出第一里程碑**：目标是先拥有大量想法以免漏掉最好的，同时形成**前瞻性 roadmap**，让每个里程碑都朝更长期愿景推进。
> brainstorming 应当**好玩**——敏捷方法著名的「便利贴（sticky note）」练习：把小故事写在彩色 Post-it 上，按主题分类、挑出好的。用什么方法都行，但收尾应是一份**共享的几则 north star scenarios 文档**。

##### Select and Refine the North Star Scenarios（p186）

> [!note] 选择与打磨（p186）
> 选出**最重要、最具说明性**、可能进 roadmap 的场景；此时只需策展最重要的想法并把最能说明它们的故事写实，**更细的优先级留待后面**。用第 1 章的方法**debug 故事、找 plot hole**：是否有故事跳过用户旅程步骤、对用户做英雄式假设（heroic assumptions）、或含糊带过重要细节？有些工程师**更擅长找 bug 而非写故事**，这一步同样有价值。作者个人经验：用**打字评论而非口头**来做这种 debug，更能保持头脑风暴的**加法性与正向氛围**。记住这是**高层故事**，此阶段追求**准确但不精确（accuracy but not precision）**；写 user flows 时才会进入 gory detail。有了完整、有驱动力的故事，后面才能 spot 出所有需求。

> [!note]  crafting 一则 North Star 的五步法（以 Cable box installation 为例，p186–187）
> 1. 从一个**常见用户问题**出发：“wants to install a new cable box”。
> 2. 不断自问「**Tia 接下来需要发生什么？**」「**Kabletown 的流程必须是什么？**」，直到用户的**完整问题**被解决。
> 3. 想清楚**如何跟踪 value metrics**——在结尾加上客户问卷。
> 4. **找 plot hole**：某部分太含糊、或让你担心某种结果时，问「这里有哪些有趣的细节能指导需求？」
> 5. 回头检查**是否过度规定具体解决方案**——焦点应是 **what 与 why，不是 how**。

> [!info] 建议复习原书图表：第 187 页 - 场景「Cable box installation / Tinker Tia」（语料为正文散文，无图；这是首个 North Star Scenario 原文）
> 核心结论：一则合格 north star 是**跨多流程、端到端完整**：Tia 为卧室第二台电视办新机顶盒 → 上 kabletown.com 找到 Helpy → 说明需要安装人员 → Helpy 引导改套餐、取得同意、发起**发货单** → 发货时 **ping 聊天** → 通知该预约安装 → Helpy 与她确认时间约束、约在货到之后 → 技术员回报装完 → Helpy **回访做问卷**。作者强调：用故事作为创造力的焦点，才不会漏掉重要需求。

> [!warning] 场景驱动的架构决策（p187）
> 团队注意到这则场景里 Helpy 走的是**复杂工作流**，于是争论：Helpy 需要**高度自主**，还是可以**硬编码一条工作流包住 assistant**？他们草拟了该场景的几个变体以展示 Helpy 将面对的广泛情形，最终决定 **Helpy 必须是 agent，而不只是 assistant**，并据此**回改 product thesis/antithesis**。但因 north star 要广泛传播，他们把这些变体放在**附录（appendix）**里，不进主清单，以保持易消化。

> [!note] 团队又补的 North Star Scenarios（p187–188）——每一则都在「为某特性做销售陈述」
> 覆盖维度：mobile vs PC、销售 vs 技术支持（或两者兼有）、销售里的升级 vs 降级。特意突出**降级**因为它涉及产品简报里提到的收入争议；目标是**尽早暴露最大风险与错配**，在改动还很便宜时，并确保包括财务在内的所有利益相关者感到被代表。

| 场景（p187–188） | 原文梗概 | 特意埋入的考量 |
|---|---|---|
| **Downgrade** | Tia 有两台机顶盒、卧室那台从不用，想降月费。Helpy 找相似但少一个盒子的套餐、报出省钱额 → 她同意 → 告知**还回盒子后**生效 → 寄给她包装盒 → 她寄回 → 收到问卷 | 收入敏感、可测 KPI（downgrades） |
| **Angry customer with account change** | Tia 想降月费、发现 Helpy 链接。Helpy 发现她在**促销价**、没有更省套餐 → 她 upset、要求找主管 → 人工支持 agent 接手 → 安排**一次性小额折扣**换回机顶盒 → 她同意、收到问卷 | **用户不喜欢 bot**、转人工与接管 |
| **Outage** | Sad Lisa 的有线网断了。她用**仍在工作的蜂窝网**在手机上打开 Kabletown app、点 Helpy → Helpy 对照**outage map**发现故障、发 ETA → 修复后跟进通知 + 满意度问卷 | **mobile 支持的正当性**：断网时只能用手机 |
| **Customer hardware problem** | Lisa 网速慢、怪 Kabletown。在 kabletown.com 点「get support」→ Helpy 问设置，发现是 **PC 笔记本 + wireless** → 判定无 outage → 引导诊断，从**过去最有效的** intervention 开始（重置无线路由器、跑 Windows 网络诊断等）→ 重置 Kabletown 提供的路由器奏效 → 告知若复发联系它（可能是坏路由器）→ 发问卷、她给了高分 | 诊断、从支持数据库学习、PC 用例 |

> [!tip] crafting 这些故事时的两个刻意动作（p188）
> ①**加入摩擦与失败**（如不喜欢 bot 的用户），让 Helpy 具备韧性；②每想到一条需求，就**造一个包含它的故事**——例如用「Lisa 断网、只能转手机」为 **mobile 支持**背书。**故事充当那些特性的 sales pitch**，后面排优先级时再评估它们。
> 作者提醒：故事未必都好建——**这是好事**。Discovery 阶段本就应**发散、探索**（Double Diamond）；愿景要把标准定高，逼你做影响巨大即便困难的事。若「发货时给 Tia 推通知」太难，可以迭代换故事，或**排序发布逐步兑现**——只要增量发布本身提供真实价值。这些场景**还不便于拆分去建**，那是下一步写 PRD 的事。

#### Convert the North Star Scenarios into Requirements（p189）

> [!abstract] 「大重新索引」（The great reindexing，p189–190）
> 若把用户故事放进**数据库表**，它是一列**按时间排序的 moment**，附着在 persona 上——这是看待用户旅程的好方式。但对**系统设计**不那么有用，后者更像**图数据库**：表单里的按钮、页面里的表单，点击按钮链接到围绕服务的 API 网关、服务再连到存储系统。从 discovery 到 design 的过渡，就是一次**从「时间/故事」表示到「图/系统」表示的伟大重新索引**。

> [!info] 建议复习原书图表：第 189 页 Figure 7-2「The story view」与第 190 页 Figure 7-3「The system view」（语料仅含图注，无图本体）
> 核心结论：**同一产品的两种表示**——story view 是沿时间线展开的用户旅程（时间点 + persona），system view 是按钮/表单/页面 → API 网关 → 服务 → 存储的图。作者论断：**最多才多艺的工程师能在脑中同时建这两个索引**；只会第一个「像个 PM」，只会第二个则完全依赖 PM、且难以与 PM 沟通。两种表示间的**翻译极易出错**，尤其当 PM 与工程师无法把对方的表示内化时。

##### High-Level Requirements（p190）

> [!note] 高层需求与设计原则的作用（p190）
> 它是一份**总结**，确立设计要「go for」什么：优先哪个 persona？冲营收？还是易用性？它能为**没法通读所有详细 use case 的人**建立沟通与信任。Kabletown 示例（原文四条）：
> 1. 按产品简报：目标是**提高用户满意度、降低支持负担，同时营收中性**。
> 2. **第一里程碑聚焦技术支持交互**。
> 3. 先打**最高频任务**，如「慢网诊断」；当 Helpy 检测到超出专长时，**转交人工**而不是硬撑。
> 4. 早期**聚焦安全（safety）**：让 Helpy 待在清晰护栏内，即便因此有时**没那么有帮助**。

> [!tip] 把「打破平局」的地方写出来（p191）
> 作者特意点出他在哪里**打破两条原则之间的平局**（如上条第 4 点：safety 优先于 helpfulness）。把这类地方写出来往往有趣、有争议，能**激发好的讨论**。把这段放在 **[[PRD]] 顶部**，读者会觉得后面更好读。

##### The Product Requirements Document（p191）

> [!note] [[PRD]] 的定位与四项内容（p191）
> PRD 在每个公司的含义略有不同，有些团队还会把后面的 product spec 也包含进来；PRD 里放多少设计是模糊的，大项目尤其值得与团队澄清。就本书而言：**PRD 的目标是解锁工程师与 UI 设计师去做详细设计**，Product Spec 才解锁实现，因此**重 "what"、轻 "how"**。包含：
> 1. **高层产品需求与设计原则**；
> 2. **细粒度产品需求**——一个 [[Use Case Compendium]]（或 story compendium），记录用户想要的所有具体交互；
> 3. **里程碑定义**，选出首版要做的特性；
> 4. 召集合适的团队与利益相关者（本书不涉及）。

##### Use Case Compendium（p191）

> [!note] 定义与两条需求模板（p191）
> 作者称之为 **[[Use Case Compendium]]**，因为**每条需求都从用户视角写**。常见模板：
> - **“[User] can [action] so that [motivation].”**（用户能[行动]以便[动机]）
> - **“[The product] provides [feature] so that [user] can [achieve value].”**（产品提供[特性]以便用户能[获得价值]）
>
> 每条 [[Use Case]] 需求只是某个场景的一个**片段（snippet）**。以下把「Customer hardware problem」场景拆成需求（p191–193）：

| # | 需求（原文核实） |
|---|---|
| 1 | Sad Lisa can **easily find Helpy on the home page without first logging in** when she’s looking for tech support. |
| 2 | Helpy can **efficiently guide Lisa through diagnostics of slow internet**, causes ranging from software to hardware to outages. |
| 3 | Helpy **suggests the most successful interventions** it has learned from our support database. |
| 4 | Helpy will **ask Lisa what worked** so it can keep learning as technology changes. |
| 5 | When remediations are **inconclusive**, Helpy can **suggest future follow-ups** before signing off the chat so Lisa won’t give up. |
| 6 | Lisa is presented **satisfaction surveys** so we can track our results. |
| 7 | Helpy can be **trained on satisfaction surveys** so it can become more effective over time. |
| 8 | Helpy can figure out whether a request is for **support or sales with 95% accuracy**. |
| 9 | Helpy can detect when a user is **frustrated at least 90% as well as a human operator** and can delegate to a human. |
| 10 | A **human support agent can consult with Helpy** when taking over a conversation so that human support is at least as good as what Helpy would provide. |
| 11 | Sad Lisa can use Helpy **from a mobile device not using her home internet** so she can get support during an outage. |

> [!note] 需求写作的艺术：清楚但不规定 how（p192）
> 以第 1 条为例，作者写它时刻意做到三点：①**足够具体**以便清晰无歧义——明确写「首页、无需先登录」，而不是只写「Helpy is discoverable」；②**表达意图**——不只是说 Helpy 在首页，而是说清这是关于 **discoverability**，若放首页行不通，工程师可回来找备选方案；③**给工程师设计余地**——不规定它在首页的具体位置或菜单，只说必须可发现、免登录。当「清楚」与「不规定」难以兼得时，作者会**给例子**，如 “on the home page (e.g., a chatbot button hovering in the lower right)”。

> [!warning] 数字是刻意的粗估，靠 eval 兑现（p193）
> 第 8、9 条的百分比「**somewhat arbitrary**」，我们可能还不知道确切可达值，但先挑个粗数；之后用 **evals（对 agent 质量的评估）**来测量并让自己负责。若达不到这些数字，就**重新思考方案**。第 11 条 mobile 需求被特意留下，后面优先级章节还会用到。

##### Organize Your Use Case Compendium（p193）

> [!note] 为什么它是「承重文档」（load-bearing document，p193）
> [[Use Case Compendium]] 通常**贯穿优先级、设计与执行阶段**；理想是 upfront 想全，但迭代中常会加需求。所以中大型项目**值得保持有序并打标签**。可选工具：把每条需求变成规划系统里的 ticket（如 **Atlassian Jira 的 Story ticket type**，一条对应一条以用户为中心的需求）；或用**电子表格**，或 **Notion 的嵌入式数据库表**，以便排序、筛选、管理，并打上原产品愿景的标签。

| 建议的标签/分节（p193–194） | 用途 |
|---|---|
| **Persona** | 如 Sad Lisa 的 support 需求 vs Tinker Tia 的 sales 需求，帮助聚焦；优先级也可按 persona 决定 |
| **North star scenario** | 查询「完成某场景承诺所需的全部需求」 |
| **Edge case** | 重要但**读者更少**，应能被筛掉 |
| **Milestone** | 排优先级与规划 roadmap 时有用 |
| **Status** | 甚至可用这张表做项目跟踪 |
| **Commentary** | 补充信息 |

> [!info] 建议复习原书图表：第 194 页 - Table 7-1「A use case compendium for Helpy」（语料仅含表头与表体文字，无表格图像）
> 核心结论：同一张表用 **Requirement / Milestone / Persona / North star** 四列把「重新索引」后的需求与**原始动机**绑在一起——系统组件可以挂到需求上，但**不丢掉追踪它们的原始理由**。此时 Milestone 列尚为空，正等着填优先级（见 p200–202）。表中 Persona 值为 **Sad Lisa / Anybody / All**，North star 值包含 *Customer hardware problem*、*Outage*、*malware*、*Angry customer with account change* 等。

#### Prioritize the Requirements for Your First Milestone（p195）

> [!abstract] 本节路线（p195）
> 与团队对齐长期需求后，下一步是**做 roadmap ⇒ 必须排优先级**。优先级是工作中最具挑战也最要紧的部分之一，常常一团糟：每人都有自己的一套「什么重要」，很容易分心。先看表 7-1——它不到写全时的一半大；再叠加一整串里程碑的规划、组织与代码库约束，令人窒息。更糟的是，**在能拿给用户看之前还有一堆事要做**，因为下面四个「brutal truths」说明做出让用户开心的东西有多难。路线：① pinpoint 该优化什么；②SDD 常用策略——**第一里程碑只盯一个 north star scenario**；③主张**一次只规划一个里程碑**；④应用到 Kabletown。

##### What Really Matters for Prioritization?（p195）

> [!note] 两个最基本因素与「性价比」公式（p195）
> 优先级背后的两个根本因素是 **user impact（bang）** 与 **effort（buck，公司整体 all-up effort）**。**Optimize your bang-for-the-buck**——按「用户影响 × 全公司投入」的组合来排场景与功能。说起来简单，做起来像走迷宫：人际冲突、组织问题、保护自尊、兑现对特定客户的承诺、员工间不同激励，都会不断塞进别的优先级。**Ruthless（无情）意味着死死盯住「每单位投入给用户带来的价值」。**

| 偏差 | 表现（p196） |
|---|---|
| 过度盯着 **buck** | 只想更快交付、少写代码、保持代码库简单可维护，即便这让**用户更难用、降低采用** |
| 过度盯着 **bang** | 想要完美产品，为此在幕后不惜一切代价 |
| **Wisdom** | 恰当地平衡二者 |

> [!tip] 优化 buck（投入）的两个提醒（p196）
> 1. 有时**愿意投入比严格必要更多的努力**——若这能建立对竞品的优势、或让用户惊喜。例如有相当用户基时，花一点时间** collectively 帮他们省大量时间**通常是好交易。原文警句：若团队花 **1000 小时**只救了人类 **500 小时**，你大概没让世界更好。
> 2. 考虑 **all-up costs（全量成本）**，不只工程成本，且**两面都要想**：
>    - 工程师（尤其初级）估算时容易只想 happy path 的生产代码，忘了**edge case 的防御性编码、场景测试**，以及非编码任务：**文档、dogfooding、部署、A/B 测试、营销**。即便不知道确切成本，也要把它们算进去。好处：避免 scope creep——当你觉得「这个很好加」时，问问旁边的 PM，他会告诉你公司为了让它出门给用户得做多少事。
>    - 反过来也算「**不做的** all-up cost」：例如不给 Helpy 加程序化护栏防止它乱说话，就会给**用户支持、公关、法务**施加压力，要他们准备 Helpy 失控时的策略。

> [!note] 优化 bang（影响）的公式（p197）
> $$\text{User Impact} = \text{User Value} \times \text{Scale} \times \text{Time}$$
> 用户影响 = 用户价值 × 规模/触达 × 时间跨度（时间跨度自选）。可用 **utility function（效用函数）**估算——画出「产品包含多少功能 vs 用户获得多少价值」的曲线；产品改进时效用应上升。但**典型效用函数的数学非常残酷**：你得做很多事才能有大影响。

> [!warning] 四条 brutal truths / harsh lessons（p197–199）——必须能默写
> | # | Brutal truth | 原文论证 |
> |---|---|---|
> | 1 | **Scale is hard.** | 做「深度有用但只 appeal 少数人」不难；想 appeal 很多人，就要**可发现、有用、易用、营销到位、规模化健壮**等。反过来，改个主页字体很容易、触达很广，但**没多大帮助** |
> | 2 | **User value is back-loaded.** | 效用函数随功能**非线性**增长：达到关键功能量之前**几乎没用**。自行车在有**两个轮子、刹车、车把转向、能变速爬坡**之前没用 |
> | 3 | **Competitive differentiation is even more back-loaded.** | 竞争再加压：进市场常需要**关键功能量**才被认真对待，然后还得**加点别的**（新功能或更低成本）；有时是在跟自己的旧版本竞争 |
> | 4 | **Sustaining value over time is hard.** | 造一辆便宜、会坏、或不够舒适难 repeated use 的自行车，比造用户能**用上好几年**的容易。Helpy 需要持续喂**更新的支持数据**、监控**性能回归**才能保持有用 |
>
> 因为四条 truths，多数产品/功能因 **underbaked（没烤熟）** 而没法产生大影响——缺关键功能，或没为规模化与长期可维护而设计。但 truths 是**反对欠工程**的警告，也要防**过度工程**：避免过度打磨、想一次做太多或挑了不太重要的目标、上市太慢、钱烧光、把自己饿死在用户反馈之外。两个解法：①第 6 章说的找**被现有方案服务不足、愿意容忍缺失功能**的目标受众；②第 5 章的**迭代**——暂时忽略一两条 truth，但一路都在学。

> [!info] 建议复习原书图表：第 198 页 Figure 7-4「The utility function for bicycles as features are added」、第 199 页 Figure 7-5「the value-over-replacement-product function for bicycles as features are added」（语料仅含图注，无图本体；脚注 1：VORP 借自 sabermetrics，P = Player 而非 Product）
> 核心结论：图 7-4 是**「先平后飙」（flat-until-it-spikes）**——前几个功能常是 **checkbox features**，不必做得好但必须存在（**没刹车你会死、没第二个轮子得练独轮车、非场地赛就想要变速**）。图 7-5 的 **VORP（Value over Replacement Product）= 你的效用函数 − 市场上现有产品/你自己旧版本的值**；VORP **比单纯用户价值更晚转正**，要求产品不只**有用**还要**特别（special）**。对 Helpy，对手不只是旧的自动系统，还有**真人支持 agent**——要求极高；随着 AI 成熟，市场预期还会稳步上升。

> [!note] [[MVP]] vs [[MLP]]（p199–200）
> - **[[MVP]]（minimum viable product）** = 效用函数上**价值显著转正**的那一点，哪怕只面对**可能很小的目标受众**——一开始就**忽略 truth #1（scale）**。对应 truth **#2（user value）**。
> - **[[MLP]]（minimum lovable product）** = 因 MVP 常太粗糙而兴起的词；在竞争情境下，把它想成 **VORP 显著转正**的那一点。MLP  tying to VORP 是因为人们**只会爱上、粘住高 VORP 的产品**——除非那是你的第一辆自行车，否则你不会爱上一辆只有 checkbox 功能的自行车。对应 truth **#3（differentiated value）**。

##### Define the Target North Star Scenarios for Your First Milestone（p200）

> [!note] 用 SDD 定义 MVP/MLP（p200）
> 做法：给**一则 north star scenario**（若一则不够就最小的一组）的需求排优先级。聚焦 north star 的三个优势：
> 1. North star 是**完整故事** ⇒ 会交付**正效用**。
> 2. 含我们最好的产品愿景 ⇒ 对某个人会交付**正 VORP**。
> 3. 只聚焦一个 persona 与故事 ⇒ 可**剔除多余功能**，把泛化推迟到后面。

| 收窄早期目标受众的办法（p200） | 说明 |
|---|---|
| **员工 / dogfooders**（第 4 章） | 更宽容、反馈更 thoughtful |
| **Design partners** | 愿意容忍早期版本，换取影响力或 white-glove 支持 |
| **单一平台用户** | 如 Android vs iOS |
| **Power users** | 不需要那么多指导 |

> [!tip] 收窄后可以省掉故事里的某一步（p200）
> 例如针对员工时，若故事里有「用户如何发现该功能」的 discovery 步骤，可以直接**给同事发邮件请他们来看看**来替代。

##### Prioritize the Use Case Compendium（p200）

> [!note] 三档简易优先级格式（p201）
> 开大会排优先级时，tech lead 或 PM 可能已 pre-pencil 一些。幸好表里已按场景与 persona 打标签，进出范围相对直观。作者经验：**只聚焦第一里程碑效率最高**——为不属于 MLP 的条目争「是 P2 还是 P3」是浪费一小时的好方法。

| 档位 | 含义 |
|---|---|
| **P0** | In for MVP。**没有它就发不了、拿不到用户反馈** |
| **P1** | In for MLP。超有吸引力的 stretch goals，接近 ship 时执行；若进度滑了，你不会开心但**仍能出一个 viable 的东西** |
| **Blank** | 其他全部。**规划下一里程碑时再排** |

> [!tip] 可复用的里程碑编号法（p201）
> 若团队按里程碑工作，用 **0 = 里程碑 0 内**、**0.5 = 里程碑 0 的 stretch goal**、其余留空；规划下一里程碑时再分别加 **1** 和 **1.5**。好处：用一份易找的文档让产品 roadmap 保持最新。

> [!warning] Kabletown 第一里程碑的取舍（p201–202）
> 多数员工家里就有 Kabletown，所以第一里程碑**限定为 Kabletown 员工**——更宽容、反馈更 thoughtful（第 4 章）。可先 roll out 再学，未完全打磨就上 ⇒ 这次是 **MVP 而非 MLP**。选场景的三条考虑：①**限定 support 或 sales 二选一**，省掉为另一个喂训练数据与测试的大量工作；②效用函数在**常见/高影响**场景上飙得最高——假设多数交互是技术支持，主要是「网不通或慢」；③假设数据显示 tech support 量主要来自**桌面与笔记本而非手机**（作者坦言「I have no clue whether this is true in practice, but let’s roll with it」）。**Customer hardware problem** 符合——足够 meaty，能真正检验 assistant 的 AI 方向是否正确。于是更窄的 persona 是「**Sad Lisa, Kabletown employee, who owns a PC**」——人数不多，但希望她爱 Helpy、给好反馈。
> 难点：Kabletown 正在做 website framework 重构，从 PC 开始可能**多花约一周**。作者判断：对 Kabletown 这种官僚机构，**一周工程不算大事**，仍是出货工作量里相对小的一部分。**若 PC 与 mobile 用量大致相当，就优先 mobile；但若 80% 支持交互来自 PC，那就接受多一周的工程。** 全程盯价值——别指望走完整个 roadmap，管理层很容易分心，要**先交付大命中**。

> [!info] 建议复习原书图表：第 202–203 页 - Table 7-2「A prioritized use case compendium for Helpy」（语料仅含表头、表体与脚注文字，无表格图像）
> 核心结论：同一张表按优先级重排后的样子（节选并保留原文脚注）。**Milestone 列**填 0 / 0a / 0b / 0.5，其余留空或用字母脚注说明理由：

| Requirement（节选） | Milestone | Persona | North star |
|---|---|---|---|
| Helpy can efficiently guide Lisa through diagnostics of slow internet（software→hardware→outages） | **0** | Sad Lisa | Outage, customer hardware problem, malware |
| Lisa gets suggested the most successful interventions from support database | **0** | Sad Lisa | Outage, customer hardware problem, malware |
| Helpy can send satisfaction surveys so we can track our results | **0a** | All | All |
| Sad Lisa can easily find Helpy on the home page without first logging in | **0b** | Anybody | Customer hardware problem, malware |
| Helpy can suggest future follow-ups before signing off so users reengage | **0.5** | Sad Lisa | Customer hardware problem, malware |
| Sad Lisa can use Helpy from a mobile device not using her home internet | （空） | Anybody | All |
| Helpy can be trained on satisfaction surveys so it can be more effective over time | （空） | All | All |
| Helpy can figure out support vs sales with 95% accuracy | **c** | All | All |
| Helpy can detect frustration and delegate to a human | **d** | All | Angry customer with account change, malware causing performance issues |
| A human support agent can consult with Helpy when taking over | **e** | All | Angry customer with account change |

> 原文脚注（逐字核实）：**a** — Not critical for users in the short term, but user feedback is our lifeblood early in the roadmap.（问卷短期对用户不关键，但早期用户反馈是命脉）**b** — 现在被埋在登录之后，想凸显它以尽早 dogfooding，因为人们不是每天都需要支持；而且网速慢时登录可能很痛苦。**c** — 对 M1，Helpy 只需一开始就问用户是哪种请求，是 sales 就转给旧 bot + 人工。**d** — 员工 dogfooders 会更宽容。**e** — 对规模化后的生产力与质量重要，但对有限测试不重要。

> [!warning] 正文方案与表格编号的细微不一致（p201 vs p202）
> 正文描述的方案是 **0 / 0.5 / blank** 三档，表 7-2 却出现了 **0a、0b** 这样的细分层级（同一里程碑 0 内再排序），并用 **a–e 字母脚注**标记「留空但要解释」的条目。复习时按「0 内也可再细分 0a/0b」理解即可，但注意原文两处表述不完全一致。

> [!tip] 用优先级回测场景（p203）
> 把被降级或变 stretch goal 的内容划掉，回看 **Customer hardware problem**：Sad Lisa 网速慢、怪 Kabletown → 在 kabletown.com 点「get support」→ Helpy 问设置、发现 PC + wireless → 无 outage → 引导诊断、从过去最有效的开始（重置路由器、跑 Windows 网络诊断）→ 重置奏效 → 告知复发可联系（可能坏路由器）→ 发问卷、她给高分。结果：**改动很小，改写后的故事依然 compelling**。最后一步：写详细用户流程。

#### Build Detailed User Flows for Your First Milestone（p203）

> [!note] [[用户流程]]的定义与写作建议（p203–204）
> 我们讲的故事相当高层、略过了很多细节，可能漏掉重要的东西；故事刻意偏 **what** 而非 **how**，还需试演不同的达成方式（Helpy 可以替用户跑 Windows 诊断，也可以只**告诉**用户怎么做；问卷可以内联问，也可以链接到单独表单）。**[[用户流程]] = 详细展示用户为完成某条需求所采取的步骤序列，以及让模拟成立所需的任何前置条件（preconditions）**。UI 设计里常叫 **storyboards**（一系列模拟用户点击的 UI mock）；若界面是代码，则 flows 是代码清单与命令行的组合、间插评论。

| 写作建议（p204） | 要点 |
|---|---|
| 细节要够 | 足以争论重要界面问题（第 8 章）、并抽出清晰系统规格（第 9 章） |
| 权衡不同选项 | 头脑风暴或提供**备选 flows** 让团队一起选——便于引入多元意见、表明你不执着于某方案 |
| 聚焦第一里程碑 | 加上任何你认为必须早懂的关键未排优先级项，以做整体设计 |
| 讲完整故事 | 从**用户为何动机、如何发现功能**开始 |

> [!note] 示例需求：让 Helpy 从支持数据库学习最常见的 intervention（p204–205）
> 初始训练结果不理想：**遗留系统从未标注支持数据库**，不知道技术支持问题最常见的修复是什么。最佳猜测：得翻**几千条旧支持请求**，标注「有效的 intervention」或「结果不确定」，并标注支持人员的推理以把智慧教给 Helpy。于是为**新 persona「Support Rep Sam」**写流程，引诱他做大量标注：

| 步骤 | 手工版（p205） | AI 辅助版（p205） |
|---|---|---|
| 1 | Sam 收到老板邮件：一个月内标注 **50 条**旧聊天 | AI 扫描 **1000 条**聊天，抽取它认为的 remediation 与推理 |
| 2 | 他很忙但老板发了话，打开内部工具进入一条旧 support thread，回忆什么修好了问题 | Sam 收到老板邮件：检查 AI 对 **50 条**旧聊天的解读 |
| 3 | 看到**标签下拉菜单**（“reset router”“scan for malware”“reboot machine” 等）；可新增标签，其他 rep 之后分类时会看到 | 打开聊天后被直接问「AI 的选择对吗？」——可点 Yes 或**就地修改** AI 的选择与推理 |
| 4 | 被要求补充**为何选这串推荐的评论**，他写：“I started by restarting the router because two of the users’ devices were offline, so it didn’t seem device-specific.” | 提交后进入下一条 thread |
| 5 | 提交，进入下一条 thread | 同时新选择**回喂 AI**，次日 AI 基于反馈**再训练** |
| 6 | 下班前做完**十几条**；几天后收到 **nag email** 提醒，点链接又做了几条 | Sam 觉得 AI **四分之三**的时候是对的，于是 **30 分钟做完 30 条** |

> [!tip] 流程要拿给人跑（p205–206）
> 团队讨论后选定方案、配上 storyboard，还可以**让几位支持人员跑一遍这些 flows**，像一次临时可用性研究：问「Would you do this? What features would you want?」。流程草拟并验证后，**discovery 阶段就结束了**（直到发现漏了什么）。

##### Validating User Flows（p206）

> [!note] 两种验证实践（p206）
> 对重要界面，要用真实用户验证其**可发现性、直观性、是否解决最重要需求**。两种实践：

| 实践 | 适用 | 做法与要点 |
|---|---|---|
| **RFC（Requests for Comment）** | 主要想确认特性在真实世界里**做的是对的事** | 写一份 RFC 文档，向潜在用户展示 storyboard，问场景是否有用、请他们对设计提反馈。**本例是给少量员工用的短命内部工具，所以作者会选 RFC**：发给几位支持 agent，让他们发现**功能缺口、困惑点、你漏掉的日常工作流细节**。尽早咨询还有助于缓解他们对「被要求做新工作」的抵触 |
| **Usability studies（可用性测试）** | 需要真实操作、**发现可发现性/易用性/功能缺口**等大量问题 | 通常通过视频聊天约访谈，带一组要完成的任务；**working prototype** 要能完成那些任务、其余功能可不实现。设计工具可做这类原型，甚至有工具能把现有 app 或截图改成带新特性的原型 |

> [!warning] RFC 的局限（p206）
> “**With an RFC, we gave them the answer. We’ll get more insights if we don’t do that.**”——RFC 已经把答案摆出来了；不给答案、让人真操作，会得到更多洞见。

> [!tip] 可用性测试访谈的开场与任务示例（p206–207）
> 开场：①让受访者**放松**、解释流程；②请他们**边用边出声思考（think aloud）**；③告诉他们**可以提问，但你可能不会立刻回答**。然后给任务——任务就是某条关键用户流程里的**动机部分**。原文示例：“You’ve been asked to annotate an old support thread with the type of problem and the remediation that helped fix it. I would like you to share your screen and use this clickable prototype to try to accomplish the task.” **除呈现 use case 外尽量少给指导**；若不得不回答问题，**记下来**以便日后 debug。
> 作者强烈建议至少亲自主持一次：他第一次是为 Microsoft 的一个 C# API 做可用性测试，看着程序员在他以为易用的东西上挣扎，极其谦卑（humbling），让他认识到 **API 设计领域的挑战与深度**。

#### Translate User Flows into Jobs to Be Done（p207）

> [!note] 大重新索引的最后一步（p207）
> 最后一步是写出要构建的**组件与特性**（components and features），有时叫 **[[JTBD]]**。**[[用户流程]] 可以被翻译成 jobs to be done，正如同 [[North Star Scenario]] 被拆成需求一样。** 若决定让 Sam 手工标注全部旧支持聊天，要造的组件（原文五条）：
> 1. **Internal tool for annotating chats**（标注聊天的内部工具）
> 2. **An editable database table of tags**（可编辑的标签表）
> 3. **A database table to store annotations with tags and freeform text**（存标注+标签+自由文本的表）
> 4. **Data pipeline for Helpy to ingest annotations alongside chat histories**（让 Helpy 连同聊天历史一起吃进标注的数据管线）
> 5. **Per-employee tracking of progress toward the goal of 50 annotated chats**（按员工跟踪「标注 50 条」目标的进度）
>
> **The great reindexing is now complete!** 已把以用户/时间线为中心的视图翻译成以系统/图为中心的视图（至少在高层面）。Part IV 转向设计这些组件与系统。

#### Feeding Back into the Requirements（p207）

> [!warning] 不是瀑布，是潮汐池（p207–208）
> 没人应期待从 discovery 到 design 是漂亮的单向瀑布；实际更像**潮汐池（tide pool）**，潮水涨落、各种水混合。设计某些方案时，可能需要**为别的方案新增场景**。因此 **[[North Star Scenario]] 清单与 [[Use Case Compendium]] 都要做「活文档（living documents）」，持续更新。**

> [!note] 回喂实例：给 Helpy 加 sales 场景（p208）
> 要加 sales 场景，会 stretch 它的能力——需要更多知识与新工具权限。原有一条需求：「Helpy can figure out whether a request is for support or sales with **95% accuracy**」。但想够深了吗？**2025 年 agent 设计的现实是：用一组专用 agent 的混合（a mixture of specialized agents）比用一个大而全的 brilliant agent 出错更少**。于是可以设置 **tech support assistant + sales assistant**，让 **Helpy 充当 concierge agent（礼宾 agent）**，负责与用户沟通、规划、把任务委派给 assistants。

> [!info] 建议复习原书图表：第 208 页 - Figure 7-6「A mixture of two specialized assistants and an agent」（语料仅含图注，无图本体）
> 核心结论：架构从「一个大 agent 全包」改为「**一个 concierge/委派 agent + 两个专用 assistant**」。但设计必须继续挑能打破它的故事：若用户提一个技术支持问题，而解法是**升级设备**，Helpy 就不能只委派给某一个 agent，而**可能需要同时咨询两个**。若事先没意识到，现在就该**造一条新用户故事，再走一遍大重新索引**。

#### Chapter Summary（p208）

> [!abstract] 第 7 章总结（p208–209）
> 已从「以场景形式存在的产品愿景」走到「近似传统实现需求」的东西，且由 [[场景驱动发现]] 护航，因而有信心：
> - **沟通好**：人人都能读故事。
> - **不浪费时间**：聚焦 [[North Star Scenario]] 的要素。
> - 用 persona 与 north star 做了**长期愿景、但只执行增量里程碑**——既聚焦优先级，又在更整体的战略语境中，知道自己正朝连贯的东西建。
> - 按**成本与用户价值**选最高优先级，并清楚**四条 brutal truths**——Helpy 必须在很多方面都很强，才能给终端用户交付价值。
> - 上线后预期用户反馈**不需要大改**——团队已在 north star 与 [[用户流程]] 里找过 plot hole，并用 RFC 与可用性测试验证过 flows。
> - 设计实现时会按 [[Use Case Compendium]] 与用户流程写**场景测试（scenario tests）**；会从 north star scenario 做一个 **demo**。
> 作者最后鼓励试试 SDD：写故事上手后很有趣（尤其团队一起），而且当「你用更少尝试就交付了对的产品」时，回报可能是**十倍（tenfold）**。

#### Exercises（p209）

| # | 题目（p209） |
|---|---|
| 1 | 2010s–2020s，**Visual Studio Code** 靠优秀的扩展发现机制（linters、语法高亮、测试框架）赢得数百万开发者。为「扩展发现」写一则真正卖点的 north star scenario；不熟悉 VS Code 就想象一个带「extensions marketplace」的 IDE |
| 2 | 把你的场景（或作者的，若想对照答案）拆成**高层产品需求**；尽量别规定具体设计元素，好让写 user flows 时有灵活度 |
| 3 | 指出上面需求里**两三个 north star 没直接覆盖的 edge cases**，同样保持高层 |
| 4 | 写一条遵守「找到受好评扩展」产品要求的 **user flow** |

#### Answers（p210）

| # | 参考答案要点（p210） |
|---|---|
| 1 | **Developer Deanna** 在一个 Python 仓库里启动 VS Code。她是新来者、Python 经验少。幸运的是维护者已检入一个**代码格式化器的推荐**——她收到安装弹窗。同时因为源码多是 Python 文件，她收到 **Python language server 与 debugger 的推荐扩展**——它们下载量最高、星级高，她装上，立刻步入正轨。最后她逛 extensions marketplace，配好一个口碑好的 **AI coding assistant** |
| 2 | ①用户能**编写并提交推荐语言扩展的清单**，帮队友 clone 仓库后快速上手；②有一个**按流行度与评分排序**的扩展库/商店，让语言或仓库新手找到最有效的选择；③**主动展示推荐扩展**，让新用户无需预先知道扩展也能上手；④能按**描述、关键词、名字**搜索 marketplace，既能浏览最爱也能找还没高分的新扩展（如 coding assistants） |
| 3 | ①队友更新推荐时，用户应看到**主动提示**；②用户能**拒绝安装**，VS Code 要记住偏好、不再提醒已拒绝的；③支持**按仓库 or 全局**的扩展，以适应不同仓库的不同格式化规范 |
| 4 | Deanna 打开新仓库，VS Code 识别是新的，弹窗问她看看扩展；她可点 X 关掉或点「Go to extensions marketplace」。点按钮后看到**按语言适配性过滤、按流行度+评分组合排序**的推荐列表；每条有**名字、简介、下载量、星级、Install 与 Learn more 两个按钮**。点 Install 后弹出作者提供的用法说明页与下载进度条 |

#### 复习检查清单

- [ ] 1. Steve Jobs 题记说了什么？从 discovery 到 definition 的**六站行程**依次是什么？
- [ ] 2. 三份文档（product brief / [[PRD]] / product spec）各解锁什么、各含什么？三个必须守住的属性（why/what/how、[[场景驱动发现]]、反馈回早期阶段）？
- [ ] 3. Kabletown 现状的关键数字（top seven = 65%、已自动化 15%、等待几天）？Assistant / Agent / Tool 三个定义？为何作者混用 assistant 与 agent？
- [ ] 4. Helpy McHelpface 产品论点的两条主张（含 80% 转交错误率、tools 三类动作、自动化剩余量一半以上）？三条 antitheses/risks？
- [ ] 5. 两个 target persona（Tinker Tia / Sad Lisa）各是什么？adoption metric、value metric、KPI 的具体数值与「profit-neutral」含义？
- [ ] 6. [[场景驱动发现]]（SDD）的定义、与 scenario-based design 的区别？场景的四条好处？同一场景在三份文档里的不同称呼？
- [ ] 7. 头脑风暴时「时间线错位」指什么、为何要允许畅想未来？选场景后如何用「打字评论」找 plot hole？场景 crafting 的五步法？
- [ ] 8. 五则 north star scenarios 各讲了什么？Cable box installation 中 Helpy 引发的架构争论结论是什么、变体放哪里？为何特意加入 downgrade 与 angry customer 场景？
- [ ] 9. 「大重新索引」指什么？story view 与 system view 两图的核心结论？只会其中一种索引会怎样？
- [ ] 10. 高层需求四条（含 safety 优先于 helpfulness）？为什么要把「打破平局」处写出来？[[PRD]] 的四项内容与重 what 轻 how 的定位？
- [ ] 11. 两条 use case 模板？「清楚但不规定 how」的三条写作要点与原文例子？95% / 90% 数字为何是粗估、靠什么兑现？
- [ ] 12. [[Use Case Compendium]] 的六个标签/分节？可用什么工具（Jira Story、电子表格、Notion）？它是「承重文档」的原因？
- [ ] 13. bang-for-the-buck 公式？User Impact = ? 优化 buck 的两个提醒与 all-up costs 两面？四条 brutal truths 逐条内容？
- [ ] 14. 效用函数的 flat-until-spike？VORP 的定义与公式、为什么更晚转正？[[MVP]] 与 [[MLP]] 定义、分别对应哪条 brutal truth？
- [ ] 15. 用 SDD 定义 MVP/MLP 的三个优势？收窄早期受众的四种办法？为何员工场景下可省掉 discovery 步骤？
- [ ] 16. P0/P1/blank 三档与 0/0.5 里程碑编号法？为何选 Customer hardware problem、为何限定 PC、80% PC 时怎么决策？表 7-2 的 a–e 脚注各说什么、0a/0b 为何不一致？
- [ ] 17. [[用户流程]]定义与四条写作建议？Support Rep Sam 手工版 vs AI 辅助版六步对照（50 条/1000 条/75%/30 分钟）？
- [ ] 18. RFC 与 usability studies 的适用差异？RFC 的局限？可用性测试开场三条、任务示例、作者的 C# API 谦卑经历？
- [ ] 19. 手工标注派生的五条 [[JTBD]] 组件？为何说「大重新索引完成」？为什么 north star 与 compendium 必须是活文档？Figure 7-6 的 concierge agent 架构与「技术支持问题解法是升级设备」的双 agent 难题？
- [ ] 20. VS Code 扩展发现练习四题与答案要点（Developer Deanna、四条需求、三条 edge cases、user flow 细节）？

## Part IV. Define（p211）

> [!abstract] Part IV 主线
> 前三个 Part 讲 Develop（引导用户、错误处理）、Deliver（亲尝产品、跟上用户）、Discover（理解受众、模拟发现），Part IV 收束到 **Define（定义）**：第 8 章用 [[affordance]] / [[signifier]] 做**交互设计**——决定暴露哪些能力、如何向用户示意；第 9 章把同样的产品思维带进**产品架构**——在成本/延迟/一致性/可用性/扩展性等非功能需求间做以用户为中心的取舍。

### 第 8 章 Interaction Design（p213）

> [!abstract] 本章主线
> "Make every detail perfect and limit the number of details to perfect."（Jack Dorsey）。软件接口设计**基本归结为两件事：选择暴露哪些 affordance，以及如何向用户示意它们**。掌握 affordance、signifier、scenario、persona 四件工具后，你就能：引导用户走向正确用法、明智地把握功能投放时机、判断何时做可扩展功能何时解决特定问题。

#### Affordance 与 signifier 的区别（p213-214）

- **affordance（可供性）**：产品可以如何使用——**无论意图与否**。沙发可供坐，猫发现它也可供抓挠；"可坐"和"可抓"都是 affordance，但只有前者写在说明书里。
- 数字世界充斥**非预期的 affordance**：垃圾短信/邮件、隐私泄露、洗钱、钓鱼——有些不可避免，但更有远见的设计本可预防其中一部分。
- **signifier（意符）**：帮我们判断"该拿它做什么"的线索。affordance 是产品能做什么，signifier 是线索。Don Norman 在《设计心理学》普及了这对概念（affordance 见本章，signifier 在第 2 章已讨论）。
- 椅子可被扔，但没有强烈 signifier 示意它可扔；想表达可扔的东西会做成握把、球形、流线型。

> [!info] 建议复习原书图表：第 214 页 - 表 8-1 方法 affordance 与是否向外部调用者示意可调用
> 核心结论：用 Java/C# 的 `public`/`private`、Python 的 `def`/下划线前缀说明 affordance 与 signifier 的组合。下表从语料照抄。

| 称谓 | 是 affordance? | 被示意为可调用? | 备注 |
|---|---|---|---|
| public method (Java/C#) | 是 | 是 | 如用户所料可调用 |
| private method (Java/C#) | 否 | 否 | 不可调用，用户也不预期 |
| normal method (Python) | 是 | 是 | — |
| underscored method (Python) | 是 | 否 | 可调用，但前导下划线劝退（"anti-signifier"，如 KEEP OUT 标志） |
| publicly accessible method that fails because it's not implemented | 否 | 是 | 看似提供，实则没有 |

- 单选题用 radio button 示意"最多选一"，多选框示意"可选多个"——不同语义配标准视觉模式。
- 设计接口时要**头脑风暴所有 affordance、逐一想过用途与误用，剔除不受欢迎的**；这需要在"允许高吞吐用例"与"允许 DoS 攻击"之间反复权衡。对暴露的 affordance，用 signifier 引导用户走向最安全、最有用的那些。

#### The Role of Bias and Ideology in Software Design（p215）

工程师带着意识形态与偏见工作。原文分三组 debate 展开（三组总览见下表，随后逐条详述）：

| 张力 | 一端 | 另一端 |
|---|---|---|
| Flexible vs Opinionated（p215） | 灵活、power-user 友好 | 有主张、安全、易用 |
| Optimism vs Pessimism（p216） | 看到优势 | 看到负面冲击 |
| Open Source vs Proprietary（p216） | 开源利于透明/伦理/安全 | 专有强调知识产权与创新激励 |

##### Debate: Flexible Versus Opinionated（p215）

- 以现代智能手机业为例：iOS 与 Android 的设计者起点意识形态非常不同，但产品**趋同进化**——Apple 开放了更灵活的开发者平台，Google 与硬件伙伴限制了部分自由、提供更固执（opinionated）的体验。
- 其中既有商业与监管原因，也有产品设计原因。这种趋同说明两家都在倾听有相似场景的相似用户与伙伴。

##### Debate: Optimism Versus Pessimism（p216）

- 每一波技术都同时释放乐观与对其社会影响的道德恐慌——上十年是社交媒体，现在是 AI。更好的软件设计往往是解法的一部分。
- 例：人们担心 LLM 聊天机器人损害批判性推理、让犯罪更容易。作者写作时尚早，但已看到：①**红队测试**——研究者构造对抗场景训练 AI，防止泄露生物武器、身份盗窃等知识；②**辅导模式（tutoring modes）**——LLM 厂商开发学习模式帮助学生批判性推理而非直接喂答案。预计后续会针对不同场景与 persona 出现家长控制等保护。

##### Debate: Open Source Versus Proprietary（p216）

- 2000 年代多数产品要么完全专有、要么完全开源；许多现代软件公司的模式介于两者之间：
  - **open core**：多数功能开源，特定企业用户场景由专有功能实现。
  - **dual licensing**：授权条款按 persona 定，如增加商用限制。
- 这些模式试图在创新激励与开放透明之间取得平衡。

> [!warning] 意识形态只是起点
> "Ideologies can be a source of strength and purpose, but when designing software, they are mere starting points." 最优产品永远更多由用户及其需求决定，而非设计者的信念。若发现自己只在用意识形态争论，就该反思是否足够了解客户和用例。

#### The Prerequisites of Good Design（p217）

本章建议依赖第 5–7 章打下的基础：
1. 把"收集反馈 + 快速迭代"建进开发实践（第 5 章）——这样接口太受限时可后续增强。
2. 画出目标受众及其诉求（第 6 章）——若都要同一样东西，就只给一个选项；若要不同，就插入灵活点。
3. 用场景驱动发现（第 7 章）想清细节；若场景暴露安全缺口，看能否在不失通用性的前提下补上。

#### Case Study Introduction：Facebook EntSchema（p217-219）

- 2010 年代初，作者主导设计 Facebook 社交图谱建模数据库对象的 schema：对象叫 **entity**（Users / Posts / Groups / Events），边（edge）是 friendship / membership / author 等连接。schema 名为 **EntSchema**（entity schema）。
- 一条 north star scenario：**Schema authoring**——模型创建者只想写一种表示，就产出所需一切：数据库 schema、读类、写类。
- 最朴素的 table stakes 版本（`PostSchema`）：

```python
class PostSchema(EntSchema):
    def db_config() -> DatabaseConfig:
        return DatabaseConfig().name("posts")
    def fields(self) -> dict:
        return {
            "id": int64_field().primary_key(),
            "text": varchar_field(4096),
            "created": int64_field(),
            # ...
        }
    def edges(self) -> dict:
        return {
            "author": edge(UserSchema, cardinality=EdgeCardinality.ManyToOne),
        }
```

- 这会生成：含 id/text/created 的数据库表、连接 author 与 posts 的边表、读类 `Post`、写类 `PostMutator`。schema 里几乎没有任何不直接服务数据库层的信息——正是解决场景所需的最小集。
- 当时库中已有大量手写 entity。保持简单的数据库级表示的一大优势：可**从已存储的数据库表示自动生成 EntSchema**，简单脚本即可在超大型代码库迁移中省大力。
- 但 schema author 不是唯一 persona：还有**读/用 schema 的人**，比如工程师用 object inspector 调试生产问题。若要求 author 提供丰富类型信息（如 `created` 是 timestamp 而非整数），调试时就能看到人类可读的时间。
- 增量策略有风险：若先发低级版本，后续很难回填丰富类型信息。本章就是讲**该让 author 在 EntSchema 里额外提供哪些信息、为什么**。
- > [!info] Ents in Go（p219）
  > 流行的开源 Go 框架 **ent** 基于 EntSchema，可用来整体感受；但其字段类型系统不如内部 Meta 版本丰富。

#### Call Attention to Correct Usage, Away from Incorrect Usage（p219）

- 设计良好的产品**示意并默认到生产力高且安全的 affordance**，同时确保人们不会误用风险更高的。
- 把 affordance 按推荐程度分成**绿/黄/红**，据此示意（类比红绿灯）：

| 颜色 | 含义 | 例子（点击可疑 URL） |
|---|---|---|
| 绿 | 安全、普遍有效 | 链接指向本站内另一页 |
| 黄 | 警示 | 链接指向站外；可能弹"确定要访问此外部站点吗"以防钓鱼冒充 |
| 红 | 禁止 | 链接指向无有效安全证书的可疑站点；浏览器设置高门槛 |
| 消除 | 完全移除 affordance | 已知恶意的网页，浏览器可直接阻止 |

- 绿场景易于发现、黄/红不易发现的用起来是享受，用户带着信心前进、建立信任。
- 四条常用引导技巧（脚注：2003 年 Rico Mariani 提出 **pit of success**——帮用户"落入成功实践"）：

##### Choose Safe, Predictable Defaults, or None at All（p220）

- 用"给大众合理默认 + 允许挑剔者定制"混合灵活性与易用性。用户付钱给开发者就是让他们选好默认配置。
- EntSchema 默认数据库列名与用户指定名相同，但可定制：`"posted_at": integer_field().db_config(name="created")`——灵活且不要求每个作者冗余指定库名、也不必为改代码里的名字做数据库迁移。
- 错误默认的后果可能政治上棘手甚至灾难：
  - 微软/苹果/谷歌因默认设某浏览器或搜索引擎而遭诉讼。
  - 早期 IE 默认启用 ActiveX，造成重大安全漏洞，各种病毒蠕虫传播。
  - 2009 年 Facebook 把新帖默认隐私设为 "Everyone"，引发强烈反弹与信任流失，即便后来给了更明确控制仍长期留存。
- **被最忽视的默认：没有默认（no default）**。当两种选择都可能不安全/意外/无效时，应让用户做有意识决定。自动驾驶不会默认左转或右转——它坚持让导航者输入目的地；社交媒体应提示新用户对受众做知情选择。
- 名言：**"The quality of a product interface can be measured by the relevance of the questions it asks of its users."**
- > [!warning] EntSchema 的 no-default 实例（p221）
  > PostSchema 有个大数据库问题：库有很多 shard，常见查询"取某 author 的最近所有 posts"，若不在同一 shard 就要扇出到所有 shard，代价极高。因此作者应指定 colocation：`.colocateWith("author")`。若 EntSchema 默认假设"无 colocation"，posts 会被随机分布，作者直到生产、甚至到有规模时才发现问题。因此**这里应当没有默认**，强制用户选择并告知权衡。

##### Optimize Your Path of Least Resistance（p222）

- 用户不会完美预谋，常自然走阻力最小的路。**故障的红绿灯 = 两个 feature 的易发现性/易用性被颠倒**。例：Facebook 把公开帖子（黄）设为默认，而本应默认分享给好友（绿）。
- EntSchema 的教训：作者做了 `email_string_field`、`natural_language_string_field`、enum、phone 等字符串子类型，但为兜底加了 `string_field` catchall。**结果最没用的选项反而最易发现**：
  - `string_field` 有吸引人的 signifier（看起来就像其他系统里的样子），许多作者过度使用它，甚至没注意到还有其他选项；它也最短、无需思考，而 `enum_string_field(MyEnum)` 更难用。
  - 修复：删掉 `string_field`，换成更显眼的 `custom_string_field`，与其他子类型平级、示意它不是主流选项；再加一点摩擦——**强制提供 validator**：`'my_regex_field': custom_string_field().validator(lambda x: is_regex(x))`。
  - 忙碌开发者仍可能加空 validator，但已足够让多数工程师思考；也为 code reviewer 提供了 signifier（发现缺 validator 就标记）。这显著提升了 schema 规范准确性。

##### Give Affordances to the Right Persona in the Right Scenario（p223）

- 先想"谁"：给开发者的三个字段 `id`/`posted_at`/`text` 可能出错——数据库应从自己的 ID 空间分配 ID（避免重复、保证公平分片），而不是让用户做；`id` 可能漏填；`posted_at` 可能漏填或设为 0（若见过 1969-12-31 时间戳就是这个 bug）、或误设为无效整数。
- 修复（widening the pit of success）：

```python
def fields(self) -> dict:
    return {
        "text": natural_language_string_field().db_config(type='varchar(4096)'),
        "posted_at": timestamp_field().at_creation(),
        # id 完全省略——创建时自动为所有 schema 生成
    }
```

- 本质：**把 id 的决定从不懂的 persona（app 开发者）转给懂的 persona（数据库工程师）；把 posted_at 的决定从创建 Post 的人转给写 PostSchema 的人**。
- **Multipersona onboarding flows（p224）**：SaaS 购买流程常跨 persona。为个人贡献者（IC）做产品但卖给公司时，IC 兴奋采用却撞上付款页——他没有公司财务权限。问 IC 要采购者的 email 更省力：IC 让对方留意邮件，财务再点开填表。
- **时机（p225）**：在用户拥有做决定所需信息且有动机时才给 affordance。EntSchema 的 colocation 何时决定？为支持"hackathon scenario"（快速原型），作者建了 **draft mode**：原型用户可关闭许多生产就绪检查（含 colocation 检查），准备生产化时再移除。这既把决定推迟到用户更清楚时，也把额外工作推迟到作者确定要生产化时。

##### Perform Validations（p225）

- `"text": natural_language_string_field().max_length(4096).user_input()`——把 `varchar(4096)` 上提为 schema 层的 `max_length`，就能在 API 层（更早）而非数据库层验证输入长度：
  - **左移（shift left）**：更早验证，减轻数据库负载。
  - 在接口层验证，能提供更清晰的应用错误信息（第 3 章）。

#### Time the Affordances You Ship Wisely（p226）

（承接"何时给出 affordance"，原文给出投放时机的原则：）

##### If It's Worth Building, It's Worth Validating（p227）

- 值得 build 就值得 validate：把验证做成 affordance 的一部分，不要只建不验。

##### Be Neither an Optimist nor a Pessimist（p227）

- 既不乐观也不悲观：用 scenario 和 data 判断，而非意识形态。

##### Apply the Rule of Three（p228）

- **三的法则**：同类事物出现三次再抽象/固化，避免过早抽象。

##### Build It in Stages（p229）

- 分阶段构建：先最小可用，再逐步扩展。

##### If Necessary, Start with an Experimental Version（p231）

- 必要时先出实验版本验证真实使用，再决定是否转正。

#### Narrow Versus Extensible Features（p231）

- 核心取舍：做**窄而特定**的功能，还是**可扩展**的通用功能。用 persona 与 scenario 判断：若目标受众都想要同一样东西，就做窄、只给一个选项；若要不同东西，才插入灵活点。这与第 6 章"目标受众"、第 8 章"给正确 persona"一脉相承。

#### Chapter Summary（p233）

- 好的界面设计 = 选择暴露哪些 affordance + 如何示意。
- 引导用户到正确用法：安全地默认、优化最小阻力路径、给对的人对的时机、做验证。
- 明智投放 affordance：值得建就值得验、不偏乐观悲观、三的法则、分阶段、必要时实验版。
- 窄 vs 可扩展用目标受众与场景决定，而非意识形态。

#### 复习检查清单（第 8 章）

- [ ] 1. affordance 与 signifier 的区别？用 Java/Python 方法各举一例。
- [ ] 2. 表 8-1 里 Python 下划线方法是 affordance 吗？被示意可调用吗？
- [ ] 3. 绿/黄/红 affordance 如何分类？点击可疑 URL 三例分别是什么？
- [ ] 4. 四条引导技巧是什么？"pit of success"谁提出、什么意思？
- [ ] 5. 为什么说"没有默认"也是一种默认？举自动驾驶与 Facebook 隐私两例。
- [ ] 6. EntSchema 的 colocation 为什么应当 no default？`.colocateWith("author")` 解决什么问题？
- [ ] 7. `string_field` 为什么是"故障的红绿灯"？如何用 `custom_string_field` + validator 修复？
- [ ] 8. "给正确的 persona"两例（id/posted_at 决策转移、SaaS 付款页）分别把决定转给了谁？
- [ ] 9. draft mode 如何服务 hackathon scenario？
- [ ] 10. 投放 affordance 的五条原则是什么？

---

### 第 9 章 Product Architecture（p237）

> [!abstract] 本章主线
> "In software, we rarely have meaningful requirements... the only measure of success that matters is whether our solution solves the customer's shifting idea of what their problem is."（Jeff Atwood）。**产品架构 = 用户与业务约束语境下的系统设计**——把以用户为中心的思维与以系统为中心的思维综合起来。功能需求（affordance 做用户想做的事，第 8 章）之外，还要设计非功能需求（NFR：cost / scalability / latency / throughput / data consistency / elasticity / availability，以及 privacy/security）。NFR 是手段而非目的，常常只在不出问题时才被用户注意。这是全书最工程化、却仍受益于产品思维的议题，也是 PM 等角色最难帮忙设计的领域。

#### Functional vs Nonfunctional Requirements（p237-238）

- 只考虑功能需求 → 软件版的**波将金村**（Potemkin village）：好看的界面但不能用。
- NFR 两类（本章各取一类）：
  1. **快速可靠的体验**：latency、availability、data consistency。
  2. **扩展性**（很多用户同时用时才起作用）：throughput、isolation。
- 省略了第三类数据治理需求（compliance、security、privacy）。
- 路线：先讲"编辑者心态"基础 → Stripe 案例 → 两类 NFR → 如何向客户沟通系统特性。

#### The Foundations of Product Architecture（p238）

- 内部抽象本身也是小型产品，第 8 章的 use cases / rule of three / 迭代开发同样适用。
- 但产品架构更难：NFR 很多、难满足（没时间钱全做），还会**互相权衡**（强数据复制→延迟增加；安全门槛→可用性下降）。
- 因此要带**编辑者心态（editorial mindset）**：用户到底真正关心什么？作者给四条技巧避免最常见的误排优先级：

##### Zoom Out and Look at the Big Picture（p239）

- 把 O(n) 优化到 O(log n)/O(1) 看似大事，但要工作且增加复杂度。放大看上下文：该算法的运行时间相比如此之小，可能根本不重要。
- 名言：**当同类型问题有一个数量级更重要时，它使另一个相形见绌（dwarfs）**。
- 若函数总在网络往返之后被调用，抠它的微秒没意义；若网络往返又触发一周后才能送达的包裹投递，优化往返也没意义——这些都是可轻易证明的**过早优化（premature optimization）**。

##### Avoid the Streetlight Effect（p239）

- 工程师受训找系统问题、倾向于解决，容易在不必要的加固和过早优化上**钻牛角尖（ratholing）**。
- **路灯效应（streetlight effect，图 9-1）**：醉汉在路灯下找丢失的钥匙，因为"那里有光"。我们的"亮区"就是工程训练与最熟悉的代码角落。
- 别当醉汉：看到数据库访问没防竞态，先在大脑里模拟它在实践中发生的可能性再定优先级。
- 诚实自问的办法：**在你正在解决的问题与"为什么"（促成它的用户场景）之间画一条线**，用 user impact 写下正当理由。

> [!info] 建议复习原书图表：第 240 页 - 图 9-1 路灯效应（streetlight effect）
> 核心结论：别只在"灯光下"（熟悉的工程问题）找答案；要把问题连回用户场景，否则就是在错误的地方找钥匙。语料仅含图注、无图像内容。

##### Communicate the User Impact of a Proposal（p240）

- 你不会用"O(log n) 算法"说服用户，但"页面加载快 25%"可以。
- 吞吐量例：说"扩展到每秒百万请求"让人茫然；但若算出典型活跃客户每 5 秒发一个请求，用"人话"说就是"支持五百万并发客户"——抽象陈述变成可决策的陈述，可按增长率预测何时需要扩容。
- 这种分析不总便宜，别在获取产品上下文昂贵时过度思考；用最佳实践改进 NFR 完全正当（如低规模应用"为安全起见"用数据库事务保证强一致，也让系统更易推理、团队更高效；到规模后再考虑放松一致性）。
- **判断何时该收集产品上下文、何时该退回标准实践，是产品架构师的关键技能。**

##### Use Technologies That Bridge the System-Product Gap（p241）

- **system-product gap（系统-产品鸿沟）**：围绕计算原语的低层抽象，与为促成用户行动而建的高层组件之间的鸿沟。
- 两种表现：
  1. **可观测性**：鸿沟宽时难以判断低层决定对用户的影响，加剧路灯效应。例：某微服务的延迟对产品流影响多大？（可观测性工具）前端网页组件内存占用对 App 峰值内存贡献多少？（memory profiler）
  2. **可靠性**：组件有固有局限，放进产品要补偿。例：构建 agentic AI 时 LLM 不可靠但强大——用带重试的框架 + guardrails；静态内容不能让每个用户打数据中心（会熔掉）——用 CDN 缓存把副本拉近用户。
- 关键：**能在栈的多个层做修复**。用对的技术要么让低层局限变得无关，要么在相关时理解其影响、知道聚焦哪些。

#### Case Study Introduction：Stripe Payments（p242）

- Stripe 以极大规模处理在线支付；资金转移的规模与可靠性要求使其成为产品架构的好案例。
- 作者简化其在职时用过的对象模型：Customers 向 Merchants 购买；Merchants 有 **Balance** 记录账户余额，需定期 payout，不应为负（如给 Customer 退款时）。
- > [!info] 建议复习原书图表：第 242 页 - 图 9-2 Stripe Payments 简化数据模型图
  > 核心结论：叉号表示一对多的"多"侧；Customers 向 Merchants 付款，Merchants 有 Balance 存钱与退款。标准电商 schema。语料仅含图注、无图像内容。

#### Reliable User Experiences（p242）

> [!note] 总纲
> 始终记住：latency、availability、data consistency 都是**代理指标**，真正重要的是——用户是否参与你的产品并成功完成任务？要"更贴近用户"地追踪指标。

##### Latency（p243）

- 自下而上测延迟：给 endpoint/function/RPC 计时，塞进可观测系统。好处：全面指标集、定位慢交互的元凶、追踪优化进展、回归告警。Stripe 每个 API 调用、数据库与服务延迟都埋点。
- 但每个指标都像一盏路灯，诱惑你过度投入。**单个操作延迟增加，对用户可见与否不一定**。
- 判断延迟哪里是问题的试金石（litmus tests）：
  - 哪些操作是用户/上游**主动等待**的，哪些在后台？哪些内容要立刻看到（网页前几段文本），哪些可延迟？Stripe 把请求分为**同步部分**（验证资金充足、支付能通过）与**异步部分**（审计日志、实际转账）。
  - 哪些用户流最常见？优化它们减少用户时间最多。Stripe 优化 payment flow 优先级高于 Merchant signup（前者发生频率高几个数量级）。
  - 用户对延迟最敏感的情境：**low intent times**（用户不确定是否继续阅读/购买/浏览时）。浏览加购物车时易分心，完成购买时更专注；但若信用卡被拒时告知太慢，用户可能切走而没意识到支付失败——应尽快完成所有验证。
- 更严谨的方法（电商支付三阶段：①逛街加购 ②加载结账页 ③购买与支付处理）：
  - 关键用户指标是**转化率**（从加购到支付，多少用户全程走完），属于 **scenario metric**（追踪用户穿过场景的结果）。产品假设（第 6 章）：降延迟提升转化率。
  - **A/B 测试**：对三阶段各给小比例用户加 1 秒人为延迟，与无延迟对照组比转化率，优化受影响最大的阶段。
  - 另一个 scenario metric：从加购到结账的耗时。若结账页加更好的 JS 校验（如 checksum 校验卡号），用户打错字时能加速——端到端指标会捕捉到。
- > [!info] 建议复习原书图表：第 245 页 - 图 9-3 电商结账流延迟瀑布图（waterfall chart）
  > 核心结论：用**分布式追踪（distributed tracing）**做桥接技术——每个用户流一个 trace ID 贯穿所有操作，操作带该 ID 记事件，可查某 session 全部事件找大延迟，再用火焰图/瀑布图可视化。可在全 trace 与具体问题间缩放；这种技术"不常用但一旦需要就是 100× 生产力提升"。语料仅含图注、无图像内容。

##### Availability（p245）

- 后端团队知道服务端点成功率、甚至流量异动告警，但很多用户体验层面没被捕捉：网络请求是否到达服务？客户端重试是否把可用性问题变成延迟增加？网页是否渲染了调用服务的按钮？客户端错误是否阻止用户调服务？用户是否因 UI 改动找不到按钮？
- 两个团队要合起来看全景：给客户端埋点让洞察更贴近用户，把客户端与后端指标关联以定位可用性问题。
- **RUM（real user monitoring）**是跨越 system-product gap 的技术：捕捉页面加载时间、客户端错误、网络超时等，并与浏览器/App 版本、地理等用户因素关联。
- 补偿可用性问题的技术：
  - **Workflow engines（工作流引擎）**：跨阶段编排用户流、给顶层视图；对完成整个流负责——重试单阶段、管理并行，对可用性问题有韧性；通常代表产品功能/场景，可逐步追踪，故也利于可观测性。
  - **CDN**：数据想集中存于云服务，用户想就近访问以减少网络问题与延迟；CDN 在全球复制缓存静态数据，字面意义上桥接数据库与用户的鸿沟。

##### Data Consistency（p246）

- Martin Kleppmann《设计数据密集型应用》："[Consistency guarantees] don't come for free: systems with stronger guarantees may have worse performance or be less fault-tolerant than systems with weaker guarantees."
- 一致性保证有 strong / causal / eventual 等。本文聚焦 **immediate consistency ↔ eventual consistency** 光谱（无一致性保证的系统通常不面向用户）。
- 更偏好 **read-your-write consistency** 这个术语——因为它把"your"（用户）纳入术语。作者按**谁受益**分类，把产品参与者分三组：**你（用户）、其他用户、系统**。

> [!info] 建议复习原书图表：第 247 页 - 表 9-1 以用户为中心的一致性保证（User-centric consistency guarantees）
> 核心结论：这些保证是**产品特性**而非数据库属性（数据库通常不知道谁在读）。下表从语料照抄，从最常见到最强。

| Guarantee | Meaning |
|---|---|
| Write your Writes (WyW) | 所有未来的写都基于之前的写 |
| Read your Writes (RyW) | 用户读数据时，会计入其之前所有的写 |
| Write after system Writes (WsW) | 自动化与 agent 引起的更新立即生效 |
| Write after others' Writes (WoW) | 其他用户不能在你的写不知情的情况下写，反之亦然 |
| Read others' Writes (RoW) | 别人写成功后你立即看到结果 |
| Read after system Writes (RsW) | 自动化与 agent 的编辑被确认后立即传播 |

- 可在弱保证数据库上拼出更强保证；对数据库做强一致查询也不自动得到强一致——要在产品架构多个层做决定。以**群点餐**为例（多人同时编辑购物车，创建者提交订单）的分层设计：
  - **Database**：用事务库让所有写一致，或在更高层解决。
  - **System design**：让每个点餐者向列表 append 而非对同一表重叠写——消除一整类 RoW/WoW 问题。
  - **Endpoint inputs**：客户端重复相同请求不应加多次菜——允许 **idempotency keys**，提交前查重。
  - **Endpoint outputs**：把更新后的数据返回客户端，无需重查可能过期的副本。
  - **Clients**：用 cookie / local storage 保数据、快速响应、定期刷新。
  - **Product decisions**：账户主人进入结账流程时**锁定购物车**，防止加菜与支付间的竞态；若有人抱怨锁了要加菜，主人需解锁。
- 弥合数据库所能提供与产品所需之间鸿沟的技术：
  - **Event sourcing（事件溯源）**：把发生的一切记为 events，故障重放继续；可从 checkpoint 填充新库；一整条操作链被分组为序列，用户感知到整个序列的 eventually consistent 行为。
  - **Saga pattern（ saga 模式）**：可叠在事件溯源上，为无法用事务库的操作提供 all-or-nothing——给每步一个"undo"，失败时触发，系统保证要么全发生要么都不发生。
  - **Data integrity checkers**：按你关心的用户结果检查库间一致性（如金融交易后付款方与收款方记录匹配）。

##### Latency, Availability, and Data Consistency Trade-Offs（p249）

- Martin Fowler："Architecture isn't about building the perfect system; it's about making trade-offs."
- Stripe 用分片数据库，每片多副本防丢；**leader** 接受写、从其读立即可一致；从其他副本读叫 **secondary reads**，可能过期。
  - **primary reads**：可用性低但一致性强；**secondary reads**：可用性高但保证弱。
  - 早期 Stripe 一般从 leader 读，易推理、正确性好；规模化后需要更正式，让工程师按产品场景选 primary/secondary。
- 三个场景的语义选择：
  - **Onboarding Merchants（p249）**：申请表填资料、分支判断（个体户 or 公司）、末尾复核——需要 **RyW + WyW**，用 primary reads 最省事；规模远不如支付（平均每个 Merchant 关联支付高几个数量级），可以承受更贵的读写。
  - **Payment balances（p249-250）**：Customer 余额不能为负（连续付两件东西时）——对该对象提供 **WyW**，对 Customer 余额用 primary reads。相反，收款 Merchant 不必立刻到账（客户通常不在意、不需强制最大余额），不需 **RoW**，查余额用 secondary reads，视图可能略旧——除非 Merchant 正与客户当面交易（很罕见）。
  - **Blackholing Merchants（p250）**：发现 Merchant 是骗子/恐怖分子，要尽快关闭对其支付。简单做法是写"黑洞位"到 Merchant 表，每次支付检查。是否要 **RsW**（每次支付 primary read）？这会带来可用性与性能问题；用 secondary reads 则安全更新在高负载下可能要几秒才传播。看情况：若是 Stripe 分析师人工审核点按钮，多几秒无关紧要；若自动抵御快速协同威胁，传播延迟就很重要，可能需要专门方案。
  - > [!warning] 服务中断案例（p251）
    > Shopify/DoorDash Merchant 每笔收款要向平台付小额费用，原先**同步**写平台 leader 库（给调用方 RyW），结果托管某大平台的 shard 宕机近一小时，**所有挂靠 Merchant 的支付请求全失败**。复盘后作者把平台费用写改为**异步**，消除瓶颈；团队随后全面评估一致性姿态。仔细重审数据一致性是 Stripe 近年持续达到 **99.999%** 可靠性的重要一环。

#### Scalability（p251）

- 有规模就有问题：吞吐量有限，超过限制后果严重（如成功的 DoS 攻击）——因缺乏 **isolation**，某些用户能影响他人体验。
- 限制吞吐的两类问题：**bottlenecks（瓶颈）**——阻止支持更多并发用户的卡点；**elasticity（弹性）**——能支撑更高吞吐但对需求变化反应不足（如加机器太慢）。
- 两类都可预先用测试定位。本节聚焦产品思维如何帮你设计有效模拟、并确信值得修。

##### Scale Simulations（p251）

- 全书一直在模拟单个用户：脑内（第 1 章场景）、代码（第 4 章场景测试）、用户故事（第 5 章）、客户发现访谈（第 6 章）。扩展性动态大到脑子装不下，需要复杂脚本测负载、突发峰值、容量。
- 作者偏好 **simulation（模拟）** 而非 test/injection：目标之一是建一个尽量贴近真实世界的测试环境与输入。生手以为"load test"就是跑脚本调同一服务几百万次完事。三类合称 scale simulations：
  - **Load simulation**：模拟一定量真实生产流量，看能否扩到某点。
  - **Capacity simulation**：发递增流量找系统极限、看触限后如何优雅降级。
  - **Spike simulation**：快速拉高流量模拟真实请求尖峰，确保弹性。
- 目标：**高生产保真度（high production fidelity）**。Stripe 式高保真模拟：
  - 埋点 metrics/logging/sampling/distributed tracing 以便调试。
  - 记录每个请求及其时间，以便重放复现。
  - 做完整生产集群副本 **shadow cluster**，除不与外界交互外尽量与 prod 一致。
  - 生产每来一个请求，复制成两个仅 ID 不同的合成请求，都发到 shadow cluster。
  - 容量模拟可提高复制因子。
  - 长时间运行以捕捉 **state buildup**（内存泄漏、增长的数据库索引等慢 buildup 问题）。
  - 能进一步拉高流量定位问题出现点。
  - 测 scenario metrics 理解负载下对典型用户的影响。
- 若模拟新增大客户：同样设置，但不加倍流量，而是按预期客户行为谨慎加合成流量，在大背景下测试其流量。
- 好处：找实践中真会出现的问题（避免路灯效应）；工程师有信心定优先级；据问题出现的规模与流量预测判断紧迫性；可在同一设置上测性能改进。
- 这个愿景很贵，很多团队需退而求其次：
  - 简单 load test（猛打一个已知瓶颈 endpoint）ROI 好、简单，尤其在你还没有用户流量可模拟时；但别当作全面，流量不真实会有大量假阳/假阴。即便 quick-and-dirty 也要喂生产-like 场景。
  - 高保真模拟 + 简单定向 load test 脚本结合：前者找瓶颈，后者使其可复现可测。
  - 测试框架别自身成为限制：简单循环发请求会因前一请求的时序积压（真实用户不排队）。环境尽量像生产，甚至让正常后台 job 也跑。
  - 激励同事真去修：可复现性（确定性 + 随机种子减少变化）；让模拟可信（25% 假阳率的真实流量模拟 vs 90% 假阳率的失真流量，人们更愿意查前者）；用 scenario metrics 展示真实影响。
  - 如何模拟真实使用：shadow 生产流量或录制回放很好；若担心的是不同于今天的流量，要与大客户紧密合作、生成完整场景（如 Stripe 客户先加载卡表再很快提交支付，写成按序执行并随机化间隔的 scenario）、注意时间（长时间测试、预测 calendar effects 如黑五/网络星期一、把性能 profile 存库以便检测回归）。
  - 选择工具时把"能建模生产"作为目标，并确保足够埋点以调试瓶颈。

#### Communicating Nonfunctional Requirements to Users（p255）

- 客户不只想要可靠可扩展的系统，还想要**保证**。组织常与依赖方签合同写入质量线。工程师要弄清能提供什么保证、准确传达、并做工程改变达成可靠性目标。
- 沟通 NFR 的两大目标：**对齐激励** + **建立信任**。
- **SLA（Service Level Agreements）** 最常见约定：availability（正常运行时间百分比）、on-call response times（事件响应速度）、latency（关键 endpoint 响应性）。
- 典型合同：某时段至少 99.9% 的 API 调用成功；不达标则客户可获补偿（如 credits 退款）。这类合同重要，因为它激励公司执着于可靠性。
- **SLA 不是目标，是下限**，客户实际想要更高可用性。平台公司内部有更高的 **SLO（Service Level Objective）**，通常保密（怕混淆/误导客户）。
- 建立信任靠**诚实透明**：
  - 在 status.stripe.com 之类站点如实展示长期可用性。
  - 事故发生后发布 RCA（Root Cause Analysis）给客户，最好公开到互联网。
  - 事件响应中持续更新，展示采取了什么措施、多快。
  - 列出已做/在做的补救以防重演。
- 别藏信息或找借口（如把自家基础设施供应商推出来背锅）——这不建立信任。若 AWS 某区域宕机你怪它，客户听到的是"你以后不会做任何改进"；若说要加另一个区域或云厂商防灾，客户会理解你在学习进步、更愿长期合作。
- **对客户透明前必须先对内透明**：若员工或经理不敢说出真相（怕被炒/放弃晋升），事实永远 bubble 不到客户。这也是 Stripe 鼓励 **radical transparency** 文化的原因。
- **blameless postmortem（无责复盘）**：Facebook 与 Stripe 都靠它极大加速基础设施改进——事故复盘聚焦"让事故得以发生的系统性失败"，而非追责个人；个人犯错要学习而非受罚。这是建设性、创造性、同事式的。
  - 例：工程师发布数据库时配错旋钮导致宕机——① 个人未来如何更好验证发布（可私下与技术主管聊）；② 为什么没有 sanity check 阻止？这是集体复盘的好话题。
  - 因为每一块基础设施都是产品，无责复盘就是**怪产品而非怪用户**。

#### Chapter Summary（p257）

- 产品架构把系统设计与以用户为中心思维综合起来，带来更有策略、更自信的选择。要点：
  1. 别只在路灯下找——靠用户及其行为知识。
  2. 用跨越 system-product gap 的工具（workflow engines / distributed tracing / load simulators）整体建模产品行为同时跟踪系统细节。
  3. 超越低层指标——追踪并以用户直接相关的行为为目标（并发用户、场景完成率、客户端可用性）。
  4. 一致性不只从数据库看，要从用户视角（read your writes / write after others' writes）；想清每个人需要与谁的读写同步，创造性地在栈的不同层解决。
  5. 权衡主导可靠性与扩展性思考；了解用户想要什么以选对平衡。
  6. 做扩展模拟时，要复现用户真实世界会怎么"锤"你的产品。
  7. 平台产品要诚实透明地建立信任，并建立让激励与客户对齐的机制。

#### Exercises（p258，在线电子表格协作，最多 50 人同时编辑）

> [!note] 练习：类 Google Sheets 的协作编辑
> 支持最多 50 人同时编辑（团队头脑风暴、hackathon 把名字丢进单元格报名），需考虑 scalability / data consistency / race conditions / availability。原文建议每答一题先读答案再下一题。

1. 若用户想保险不丢数据，每个 cell 想要哪类一致性保证？
2. 若要在数据库层提供该一致性，在上面的场景里怎么做？在产品里又怎么处理？
3. Google Sheets 实际不强制强一致（可能需求不足或无法兼顾），用简单的 **last writer wins**。有哪些 workaround 能在不真正提供 WoW 语义下提供"尽可能一致"的体验？至少两个想法（一个 Google 已做，一个没有）。
4. 说出几个延迟指标或 trace，既能看产品整体表现，又能在延迟回归时缩小问题。至少一个与上述编辑相关、一个无关。
5. 如何对同时编辑文档做负载测试以达到高真实保真度？

#### Answers（p258-260）

1. 谨慎用户要 **WoW（Write after others' Writes）**——不想在不知情下覆盖别人对单元格的输入。
2. 用标准**条件写**：每个客户端为每个 cell 维护序号表示副本多新；每次提交写，受影响 cell 的全局序号递增；所有写以序号匹配为条件——若写时全局号"领先"你的客户端号，就不允许写。此时向用户展示什么？可弹窗显示最新值与自己的编辑，给冲突解决选项。多 cell 编辑（复制粘贴）要**原子性**——全应用或全拒绝，再显示冲突解决屏，否则跨 cell 数据不一致很快令人困惑。
3. Google 给每个用户分配颜色，任何人点进 cell 时协作者看到该色框——强有力的视觉信号"可能冲突"，让用户自我约束，且实现可能相对简单。说明**数据一致性不全在数据库——越贴近用户的方案往往越划算、越有针对性**。另一个办法：做序号与历史追踪，但检测到冲突不抛硬错误，而是在受影响 cell 旁显示警告图标，用户点击解决——为此 Google 需保留编辑历史以提供上下文。
4. 先测每次 server call 的耗时以区分客户端/服务端问题，并测服务端内关键 DB 调用。分别及一起测电子表格加载与渲染（极常见场景、第一印象）。测从用户输入 cell 到存入云端并传播给他人。彩色框方案若不快速显示就失效——要测用户点进 cell 后别人多久看到色框。
5. 先想一个接近合理上限的高规模真实场景，找一群人进房间猛打；或找真实使用中有待测属性的高规模 session。录下所有动作（匿名化）以便在有头/无头浏览器里重放；只压服务端就去掉浏览器只录请求。注意：单纯回放真实数据有很多因素——若改进了客户端渲染延迟，用户本身会加速，从而给数据库更大压力，因此重大改动后要重新模拟。定位问题后聚焦系统特定部分建更定向的 load test 形成紧反馈环，再用原始模拟流量测优化。

#### Wrap-Up（p260）

- 像海獭一样，**product-minded engineer** 拥有罕见技能组合：用 scenario / persona / signifier / affordance 思考 + 技术技能 = 一种 **structured empathy（结构化的同理心）**，特别适合工程学科，因为它帮助驾驭取舍。
- 获得这些能力最重要的是**练习聚焦用户**：
  -  constantly ask "why?"——人为什么这样行为？他们如何从你造的东西受益？
  - 验证软件：dogfood、测试、模拟，让自己和团队接触客户与反馈。
  - 迭代式构建，部分为了更频繁地接触用户。
  - 练习模拟用户旅程——像棋手看得越来越远，你能讲更长更好的用户故事。
  - 把个人与团队目标与用户目标对齐，这会帮助你保持专注。

#### 复习检查清单（第 9 章）

- [ ] 1. 什么是产品架构？功能需求 vs 非功能需求（NFR）？
- [ ] 2. 避免误排优先级的四条技巧是什么？
- [ ] 3. 路灯效应指什么？如何用 user impact 写正当理由？
- [ ] 4. system-product gap 是什么？可观测性与可靠性各举一例弥合技术。
- [ ] 5. 表 9-1 的六种以用户为中心的一致性保证（WyW/RyW/WsW/WoW/RoW/RsW）分别是什么意思？
- [ ] 6. 群点餐一致性分层设计的六层各做什么？
- [ ] 7. 事件溯源、saga 模式、数据完整性检查器分别解决什么？
- [ ] 8. primary reads 与 secondary reads 的可用性/一致性权衡？三个 Stripe 场景各选哪种语义？
- [ ] 9. Shopify/DoorDash 平台费用同步写导致的中断案例，根因与修复是什么？
- [ ] 10. load / capacity / spike 三种 scale simulation 的区别？高保真模拟为何用 shadow cluster？
- [ ] 11. SLA 与 SLO 的区别？为何"SLA 不是目标是下限"？
- [ ] 12. 无责复盘（blameless postmortem）的核心理念？为何说"怪产品而非怪用户"？

---

## Index（p261）

- 全书索引为「词条 → 印刷页码」结构。印刷页码比 PDF 页码约小 **22**（PDF p237 = 印刷 p215）。本笔记正文一律用 PDF 页码（pXX）以便回查语料，此处给出换算：印刷页码 ≈ PDF 页码 − 22。
- 索引覆盖全书核心词条：affordance / signifier / scenario / persona / dogfooding / friction log / north star scenario / PRD / JTBD / NFR / latency / availability / consistency / SLA / SLO 等，可按词回查。

## About the Author（p269）

- Drew Hoskins，曾在 Facebook、Stripe 等公司从事工程与产品工作，本书是其产品思维经验的结晶。可通过 LinkedIn 或 Substack（https://drewhoskins.substack.com）联系，他在那里写软件工程与产品管理文章。

## Colophon（p270）

- O'Reilly 出版信息、封面与排版说明。

---

#### 全书收尾检查清单（Part IV + 全书）

- [ ] 1. Part IV "Define" 与前三部分（Develop/Deliver/Discover）的关系？
- [ ] 2. 交互设计的本质是什么？affordance/signifier/scenario/persona 四工具如何配合？
- [ ] 3. 产品架构为何是"用户中心 + 系统中心"的综合？PM 为何难帮忙设计？
- [ ] 4. "structured empathy"指什么？如何获得 product-minded engineer 的能力？
- [ ] 5. 全书 Double Diamond（Discover/Define/Develop/Deliver）四阶段各自对应哪些章节？

---

## 全书综合复习检查清单

> [!tip] 合上书能答出以下问题，才算真正掌握产品思维方法论

### 心智模型
- [ ] 1. Double Diamond 四阶段是什么？本书各 Part 对应哪一阶段？
- [ ] 2. 场景（scenario）的三大构成（Motivation / Persona / Simulation）分别是什么？
- [ ] 3. "structured empathy（结构化的同理心）"指什么？为何适合工程学科？

### Develop（第 2-3 章）
- [ ] 4. 用户旅程中三类场景（Discovery / Understanding / Usage）各解决什么？
- [ ] 5. 如何把你不知道的未知（unknown unknowns）变成已知的未知？
- [ ] 6. 错误分类的维度有哪些？为什么"在接口层报错"优于"在底层报错"？
- [ ] 7. 好的错误消息三要素（提供上下文、可行动、可编程）是什么？

### Deliver（第 4-5 章）
- [ ] 8. dogfooding 的几种形式？四类测试（场景/功能/端到端/用户验收）各测什么？
- [ ] 9. 文档驱动开发中"文档不应承重"是什么意思？
- [ ] 10. friction log 的格式与文化要点？
- [ ] 11. 获取用户反馈的五个渠道？用户支持飞轮如何运转？
- [ ] 12. 产品指标的分类：Adoption / Value / KPI / Tactical / Strategic？

### Discover（第 6-7 章）
- [ ] 13. 为什么要"真实用户而非稻草人"？客户发现访谈的规则？
- [ ] 14. 如何 craft 并传达 target audience？多个 persona 冲突时如何取舍？
- [ ] 15. 从产品愿景到需求（North Star Scenario → 高层需求 → PRD → Use Case Compendium）的流程？
- [ ] 16. 第一里程碑如何排优先级？用户流如何转成 JTBD？

### Define（第 8-9 章）
- [ ] 17. affordance vs signifier？软件接口设计的本质是哪两件事？
- [ ] 18. "pit of success"如何靠默认、最小阻力路径、正确 persona 与验证来实现？
- [ ] 19. 窄功能 vs 可扩展功能如何选？投放 affordance 的五原则？
- [ ] 20. 什么是产品架构？为何 NFR 会互相权衡？
- [ ] 21. 以用户为中心的一致性保证（WyW/RyW/WsW/WoW/RoW/RsW）？
- [ ] 22. SLA vs SLO？blameless postmortem 的价值？

---

## 相关笔记

- [[产品思维]]
- [[场景驱动设计]]
- [[Persona]]
- [[用户旅程]]
- [[affordance]]
- [[signifier]]
- [[Dogfooding]]
- [[Friction Logging]]
- [[North Star Scenario]]
- [[JTBD]]
- [[产品架构]]
- [[非功能需求]]
- [[SLA]]
- [[分布式追踪]]
- [[事件溯源]]
