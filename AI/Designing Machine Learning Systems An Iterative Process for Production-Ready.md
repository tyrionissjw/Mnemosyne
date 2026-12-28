---
title: "Designing Machine Learning Systems An Iterative Process for Production-Ready"
tags:
  - 机器学习系统
  - MLOps
  - 数据工程
  - 模型部署
  - 复习笔记
source: "D:\\Work\\MyDemos\\New\\Designing Machine Learning Systems An Iterative Process for Production-Ready.pdf"
source_format: pdf
pages: 389
source_chars: 842293
author: "Chip Huyen"
date: 2026-12-28
type: note
status: 完成
---

# Designing Machine Learning Systems：面向生产就绪的迭代过程

> [!abstract] 一句话结论
> Chip Huyen 这本书把「训练出一个模型」扩展到「设计并长期运维一套机器学习系统」：从业务目标与四类系统需求出发，沿数据工程 → 训练数据 → 特征工程 → 模型开发与离线评估 → 部署与预测服务 → 分布偏移与监控 → 持续学习与生产测试 → MLOps 基础设施 → 人的因素这条完整链路，逐阶段给出可落地的权衡、判据与反模式。全书 11 章 + 卷前卷尾，177 条内嵌目录逐条展开、零折叠。

> [!info] 页码口径
> PDF 共 389 页，本笔记 `（pXX）` 一律为 **PDF 物理页码**，与语料中的分页标记一致，可直接回查。原书印刷页码比 PDF 页码小约 20（各章实测略有浮动），仅作参考，不作为笔记页码依据。

> [!tip] 复习主线
> 1. 先读第 1–2 章建立「研究 vs 生产」「业务目标 vs ML 目标」「可靠性/可扩展性/可维护性/适应性」的框架。
> 2. 第 3–6 章是数据与模型侧的地基：列式存储与三种 dataflow、六种采样、类别不平衡、特征泄漏、离线评估与基线。
> 3. 第 7–9 章是上线后的核心：四条部署迷思、批/在线预测、四类压缩、分布偏移检测、监控可观测性、持续学习四阶段与五类生产测试。
> 4. 第 10–11 章收束到 MLOps 平台与人的因素（UX、团队结构、负责任 AI），与 [[AI Engineering Building Applications with Foundation Models]] 对照阅读可看清「传统 ML 系统」与「基础模型应用」在方法论上的继承与分叉。

---

## 篇目结构总览

| 部分 | 章节 | 核心问题 |
|---|---|---|
| 概念地基 | Ch1–Ch2 | 何时用 ML、研究 vs 生产、四类系统需求、迭代过程与目标函数 |
| 数据地基 | Ch3–Ch5 | 数据格式/模型/存储/流、训练数据采样与标注、特征工程与泄漏 |
| 模型与上线 | Ch6–Ch7 | 训练与离线评估、部署迷思、批/在线预测、模型压缩与边缘部署 |
| 生产运维 | Ch8–Ch9 | 故障成因、分布偏移检测、监控、持续学习、影子/A-B/金丝雀/交错/老虎机 |
| 组织与平台 | Ch10–Ch11 + Epilogue | MLOps 基础设施、自建 vs 采购、用户体验、团队结构、负责任 AI |

---

## 卷前内容（p1–p20）

> [!abstract] 卷前主线
> 本书不是算法教程，而是关于[[机器学习系统]]整体设计的书：作者在 Stanford 开设 CS 329S 后，被反复问到「用什么模型、多久重训、如何检测[[数据分布偏移]]、如何保证训练/推理特征一致」，答案永远是「It depends」（p13）。因此全书以**系统视角 + 真实案例 + 权衡框架**回答「如何让所有组件与所有干系人共同满足目标」（p14）。

> [!tip] 复习建议
> 先看 Preface 的「不覆盖什么」与「全书导航」（p15–p17），再进入第 1 章；本片只到 PDF p44，第 2 章（书页 25 = PDF p45）不在本片。

> [!warning] 页码口径（本片通用）
> 正文脚注与交叉引用中的「see page 41 / page 264」用的是**原书印刷页码**（第 1 章书页 1 = PDF p21，偏移 +20；Preface 书页 ix = PDF p13，偏移 +4），本笔记标题与正文一律标注 **PDF 物理页码 pXX**；被引用页码多数超出本片（p1–p44）范围，不据此推断后文内容。

### Cover（p1）

- 书名：*Designing Machine Learning Systems: An Iterative Process for Production-Ready Applications*，作者 Chip Huyen，O'Reilly Media（p1、p5）。
- 封底信息：US $59.99 / CAN $74.99，ISBN 978-1-098-10796-3（p2）。
- 扉页列出出版城市 Boston、Farnham、Sebastopol、Tokyo、Beijing（p5）。

> [!note] 封底给出的全书定位（p2）
> ML 系统**复杂**（多组件、多干系人）且**独特**（数据依赖，用例间数据差异极大）。全书用[[迭代过程]]把所有设计决策——训练数据处理、特征选择、重训频率、监控指标——放回「系统整体目标」中评估，目标是**reliable、scalable、maintainable、adaptive**（[[可靠性]]、可扩展性、[[可维护性]]、适应性）。

> [!note] 封底列出的五类场景（p2）
> 1. 为业务问题做数据工程并选择合适的指标；2. 自动化「持续开发—评估—[[上线部署]]—更新」；3. 建立[[模型监控]]以快速发现并处理生产问题；4. 架构可跨用例复用的 ML 平台（[[特征存储]]、[[模型存储]]）；5. 开发负责任的 ML 系统（[[公平性]]）。

> [!tip] 作者背景（p2）
> Chip Huyen 是实时 ML 平台 Claypot AI 联合创始人，曾在 NVIDIA、Netflix、Snorkel AI 帮助大型组织开发与部署 ML 系统；本书基于其在 Stanford 讲授的 CS 329S: Machine Learning Systems Design（p2）。

> [!info] 推荐语中的具体视角（p3–p4）
> Josh Wills（WeaveGrid 工程师、前 Slack 数据工程总监）称其为「在公司内构建、部署、扩展 ML 模型以取得最大影响的最佳书」；Jacopo Tagliabue（Coveo AI 总监、NYU MLSys 兼任教授）称其在混乱生态中提供端到端 ML 的「地图与罗盘」，尤其适合「reasonable scale」；Todd Underwood（Google ML SRE 高级工程总监、*Reliable Machine Learning* 合著者）特别指出本书**对业务需求的聚焦**罕见且有价值；另有 Laurence Moroney（Google）、Goku Mohandas（Made With ML）、Shreya Shankar（MLOps PhD）、Brian Spiering（Metis）、Andrey Kurenkov（Stanford AI Lab）的推荐。

### Copyright（p6）

版权页一句话带过：Copyright © 2022 Huyen Thi Khanh Nguyen，O'Reilly Media, Inc. 出版，ISBN 978-1-098-10796-3，2022 年 5 月第一版（First Release 2022-05-17），印刷于美国（p6）。

> [!note] 版权页可核实信息（p6）
> 编辑团队：Acquisitions Editor Nicole Butterfield、Development Editor Jill Leonard、Production Editor Gregory Hyman、Copyeditor/Indexer nSight, Inc.、Interior Designer David Futato、Cover Designer Karen Montgomery、Illustrator Kate Dullea；勘误页 `http://oreilly.com/catalog/errata.csp?isbn=9781098107963`（p6）。

### Table of Contents（p7）

全书按 ML 项目生命周期编排，下表照录目录中的**原书页码**（p7–p11），并标出本片覆盖状态：

| 章节 | 原书页码 | 本片（PDF p1–p44）覆盖 |
|---|---|---|
| Preface | ix | 是（PDF p13–p20） |
| 1. Overview of Machine Learning Systems | 1 | 是（PDF p21–p43） |
| 2. Introduction to Machine Learning Systems Design | 25 | **否**（PDF p45 起） |
| 3. Data Engineering Fundamentals | 49 | 否 |
| 4. Training Data | 81 | 否 |
| 5. Feature Engineering | 119 | 否 |
| 6. Model Development and Offline Evaluation | 149 | 否 |
| 7. Model Deployment and Prediction Service | 191 | 否 |
| 8. Data Distribution Shifts and Monitoring | 225 | 否 |
| 9. Continual Learning and Test in Production | 263 | 否 |
| 10. Infrastructure and Tooling for MLOps | 293 | 否 |
| 11. The Human Side of Machine Learning | 331 | 否 |
| Epilogue / Index | 355 / 357 | 否 |

> [!warning] 第 2 章不在本片（p7、p44）
> 目录中 Chapter 2「Business and ML Objectives（p26）、Requirements for ML Systems（p29：Reliability / Scalability / Maintainability / Adaptability）、Iterative Process（p32）、Framing ML Problems（p35）」等均起于原书 p25 = PDF p45；本片止于 PDF p44（空白页），故**不写第 2 章正文**，仅在此保留目录导航，不编造其内容。

> [!tip] 目录暴露的复习顺序（p7–p11）
> 第 1–2 章打地基 → 第 3、10 章是基础设施（数据系统 / 算力与平台）→ 第 4–6 章为部署前（训练数据、特征、开发评估）→ 第 7–9 章为部署与部署后（[[上线部署]]与预测服务、[[数据分布偏移]]与监控、[[持续学习]]与生产测试）→ 第 11 章是人的因素（UX、团队、Responsible AI）。

### Preface（p13）

> [!abstract] 序言核心（p13–p14）
> 自 2017 年在 Stanford 首次授课以来，作者被问的问题分两类：通用型（「该用什么模型」「多久重训」「怎么检测分布偏移」「训练与推理特征怎么保持一致」）与组织型（「如何说服经理允许从批量预测切到在线预测」「公司第一个 ML 平台从何起步」）。短答案永远是 **"It depends"**；长答案要先弄清提问者的处境、真正目标与各方案利弊（p13）。

- **为什么必须整体设计**：ML 系统复杂在组件多（ML 算法、数据、业务逻辑、评估指标、底层基础设施）且干系人多（数据科学家、ML 工程师、业务负责人、用户乃至整个社会）；独特在数据依赖，且数据随用例剧烈变化（p13）。
- **同域不同解**：两家公司同在电商、同做推荐系统，最终系统仍可能有不同模型架构、不同特征集、不同评估指标、不同投资回报（p13）。
- **反孤立决策**：博客/教程常「一次只回答一个问题」，容易制造「各问题可孤立考虑」的错觉；现实中**改一个组件会影响其他组件**，因此每个设计决策都要把系统当作整体（p14）。
- **方法论来源**：实际案例（很多作者亲历）、充分参考文献、学术界与工业界 ML 实践者评审；批处理 vs 流处理、存储与计算基础设施、Responsible AI 等深度章节另由该领域专家复审（p14）。

> [!note] 核心考点：两个「同域不同解」判据（p13）
> 1. **数据依赖**：数据不同 → 特征、指标、架构不同；2. **多干系人**：目标冲突 → 不存在脱离上下文的「最佳实践」。这是全书拒绝给「万能答案」的根本原因。

> [!warning] 后续章节的交叉引用口径（p14、p15、p16、p28、p39、p40）
> 序言中提到「MLOps Discord server、Twitter、LinkedIn、作者网站」（p14）、「第 1、2、11 章适合非技术背景读者」（p15）、「第 9 章 Continual Learning 原书 p264」（p28）、「Case study I 原书 p341、Case study II 原书 p344」（p28、p39）等，均为原书页码指向，本片不含这些正文。

#### Who This Book Is For（p14）

- **适用定位**：任何想用 ML 解决真实问题的人；ML 兼指深度学习与经典算法，偏向**中大型企业、高速成长创业公司**的规模化系统；小规模系统复杂度较低，受益较少（p14）。
- **语言与角色**：因作者工程背景，面向工程师——ML 工程师、数据科学家、数据工程师、ML 平台工程师、工程经理（p14）。

| 书中列出的 6 类工程场景（p14–p15） | 对应诉求 |
|---|---|
| 给定业务问题 + 大量原始数据 | 做数据工程、选对指标 |
| 离线模型表现不错 | 想[[上线部署]] |
| 上线后几乎无反馈 | 快速检测、调试、解决生产问题（[[模型监控]]） |
| 开发/评估/部署/更新多为手工、慢、易错 | 自动化并改进流程（[[MLOps]]） |
| 每个用例各自一套工作流 | 建立可复用的模型存储、特征存储、监控工具（ML 平台） |
| 担心系统存在偏见 | 让系统负责任（[[公平性]]、Responsible AI） |

- **延伸受众**（p15）：工具开发者（找 ML 生产中的未满足需求与生态定位）；寻求行业 ML 岗位的个人；考虑采用 ML 的技术与业务领导者（非强技术背景者读第 1、2、11 章收益最大）。

> [!warning] 语料提取瑕疵（p15）
> 原文项目符号列表在换行处出现重复的 `•`（如「• You have been given... / • engineer this data...」），属 PDF 文本提取断行重复，笔记按语义合并，未增删任何要点；同样现象见 p16–p17 的假设清单与 GitHub 清单。

#### What This Book Is Not（p15）

- **不是 ML 入门书**：刻意不讲 ML 理论，假定读者已对以下 5 类内容有基本认识（p15–p16）：
  1. 模型：clustering、logistic regression、decision trees、collaborative filtering，以及 feed-forward / recurrent / convolutional / transformer 等神经网络架构；
  2. 技术：supervised vs unsupervised、gradient descent、objective/loss function、regularization、generalization、hyperparameter tuning；
  3. 指标：accuracy、F1、precision、recall、ROC、mean squared error、log-likelihood；
  4. 统计：variance、probability、normal/long-tail distribution；
  5. 常见任务：language modeling、anomaly detection、object classification、machine translation。
- **不要求精通**：像 F1 score 这类不易记住精确定义的概念，书中附简短注释作参考，但入坑前需有大致概念（p16）。
- **不是工具教程**：工具迭代快，解决问题的**根本方法**更持久；书中用少量代码与大量**权衡、优缺点、具体案例**提供一个「评估哪个工具最适合自己用例」的框架（p16）。

> [!note] 核心考点：本书的取舍（p16）
> 少代码、少算法推导、多 trade-off 讨论；因为「工具会过时，框架更耐用」。这与第 1 章「算法只是 ML 系统一小部分」首尾呼应。

#### Navigating This Book（p16）

按数据科学家在 ML 项目生命周期中会遇到的问题排序（p16–p17）：

| 章节组 | 项目阶段 | 主要内容与建议 |
|---|---|---|
| 第 1–2 章 | 立项地基 | 是否需要 ML、设定目标、如何定义问题以简化方案；**已熟悉者可跳过** |
| 第 4–6 章 | 部署前 | 创建训练数据、特征工程、在开发环境中开发与评估模型；最需要 ML + 问题领域双重专长 |
| 第 7–9 章 | 部署与部署后 | 用一个多数读者有共鸣的故事说明「模型上线不是终点」，需[[模型监控]]并随环境与业务变化持续更新 |
| 第 3、10 章 | 基础设施 | 让不同背景干系人协作交付 ML 系统；第 3 章数据系统（数据库、数据格式、数据流动、处理引擎），第 10 章算力基础设施与 ML 平台 |
| 第 11 章 | 人的因素 | ML 系统由人构建、为人服务，可能影响许多人的生活，故以「人的一面」收尾 |

- **为什么第 3 章这么早讲数据系统**：ML 课程常稀疏覆盖数据库/格式/数据搬运/处理引擎，数据科学家易视其「底层、无关」；但 ML 系统依赖数据，早期建立共同语言有助于后文讨论（p16–p17）。
- **术语约定**：本书用 "data scientist" 作为**伞状术语**，泛指所有开发与部署 ML 模型的人，包括职称为 ML engineer、data engineer、data analyst 者（p17）。

> [!tip] 复习建议（p16）
> 若目标是「判断要不要做 ML、如何定目标」，只需第 1–2 章；若要落地，按「3 数据系统 → 4–6 训练与评估 → 7–9 部署与运维 → 10 平台 → 11 人与责任」的顺序复习。

#### GitHub Repository and Community（p17）

配套 GitHub 仓库包含 4 类内容：基础 ML 概念复习、书中参考文献与更进阶/更新的资源、书中代码片段、针对工作流中具体问题的可用工具清单；作者另运营 MLOps Discord 服务器供读者讨论与提问（p17）。

#### Conventions Used in This Book（p17）

| 排版约定 | 含义（p17–p18） |
|---|---|
| *Italic*（斜体） | 新术语、URL、邮箱、文件名与文件扩展名 |
| Constant width（等宽） | 程序清单，以及行文中指代变量/函数名、数据库、数据类型、环境变量、语句、关键字 |
| 一般注释图标 / 警告图标 | 分别表示 general note 与 warning or caution（图标本身在语料中未提取出，仅保留文字说明） |

> [!warning] 图缺失（p18）
> p18 两段「This element signifies a general note. / This element indicates a warning or caution.」在语料中只有说明文字，对应的图标图形未提取到；此处不臆测图标样式。

#### Using Code Examples（p18）

补充材料（示例、练习）下载于 `https://oreil.ly/designing-machine-learning-systems-code`；一般可在程序与文档中直接使用示例片段，无需许可，但**大量复制或销售/分发**需许可；推荐署名格式为 "Designing Machine Learning Systems by Chip Huyen (O'Reilly). Copyright 2022 Huyen Thi Khanh Nguyen, 978-1-098-10796-3."；技术疑问 `bookquestions@oreilly.com`，权限 `permissions@oreilly.com`（p18）。

> [!note] 许可边界速记（p18）
> 用几段代码 → 无需许可；引用示例代码回答问题 → 无需许可；销售/分发示例、把大量示例代码并入产品文档 → 需许可；署名「感谢但不强制」。

#### O’Reilly Online Learning（p18）

O'Reilly Media 逾 40 年提供技术与商业培训；其在线学习平台提供直播课程、深度学习路径、交互式编码环境，以及 O'Reilly 与 200+ 其他出版商的文本与视频，详见 `https://oreilly.com`（p18–p19）。

#### How to Contact Us（p19）

出版社联系方式一句话带过：O'Reilly Media, Inc., 1005 Gravenstein Highway North, Sebastopol, CA 95472；电话 800-998-9938（美加）/ 707-829-0515（国际）/ 传真 707-829-0104；勘误与示例页 `https://oreil.ly/designing-machine-learning-systems`；技术提问 `bookquestions@oreilly.com`（p19）。

#### Acknowledgments（p19）

致谢一句话带过：写作历时两年、准备更久；感谢 CS 329S 课程团队（Michael Cooper、Xi Yin、Chloe He、Kinbert Chou、Megan Leszczynski、Karan Goel、Michele Catasta）与教授 Christopher Ré、Mehran Sahami，以及 Eugene Yan、Josh Wills、Thomas Dietterich、Jacopo Tagliabue、Shreya Shankar、Sara Hooker 等评审者，早期读者与 O'Reilly 编辑团队（Jill Leonard、Kristen Brown、Sharon Tripp、Gregory Hyman），并致谢 Claypot AI、Primer AI、Netflix、NVIDIA、Snorkel AI 的同事与联合创始人 Zhenzhong Xu（p19–p20）。

#### 复习检查清单

- [ ] 1. 作者为什么对「用什么模型、多久重训」等问题的短回答永远是 "It depends"？（p13）
- [ ] 2. 用「同在电商、同做推荐」的例子说明 ML 系统为何既 complex 又 unique。（p13）
- [ ] 3. 本书「不覆盖什么」？读者入坑前被假定已掌握的 5 类基础是什么？（p15–p16）
- [ ] 4. 按项目生命周期说出第 1–2、3/10、4–6、7–9、11 章各自的定位，以及 "data scientist" 在本书中的含义。（p16–p17）

---

## 第 1 章 Overview of Machine Learning Systems（p21）

> [!abstract] 本章主线（p21、p43）
> 开篇用 2016 年 11 月 Google 将多语言神经机器翻译系统并入 Google Translate 作为规模化生产深度网络的早期成功案例：据 Google 称，这一次跃升带来的翻译质量提升**超过此前 10 年总和**（脚注 1：Mike Schuster、Melvin Johnson、Nikhil Thorat，Google AI Blog，2016-11-22）。随后指出：大众听到「ML 系统」只想到算法，但算法只是生产系统的一小部分；全章围绕三件事展开——**何时该用 ML、ML 用在哪、生产 ML 与研究/传统软件有何不同**（p21、p23）。

> [!info] 建议复习原书图表：第 22 页 - Figure 1-1
> 一句话概括：该图展示 ML 系统的全部组件及其在本书中的对应章节，核心结论是**「ML algorithms」只是整个系统的一小块，业务要求、交互界面、数据栈、开发/监控/更新逻辑与支撑基础设施同为系统组成部分**。
> 语料说明：PDF p22 仅提取到图注「Different components of an ML system. "ML algorithms" is usually what people think of when they say machine learning, but it's only a small part of the entire system.」，图像内容未提取到；组件清单据 p21 正文核实。

> [!note] 侧栏核心：MLOps 与 ML Systems Design 的关系（p22）
> - DevOps = Developments and Operations；"operationalize" 即带入生产，包含 **deploying、monitoring、maintaining**。
> - [[MLOps]] = 把 ML 带入生产的一套工具与最佳实践。
> - **ML systems design = 对 MLOps 采取系统方法**：整体考虑 ML 系统，确保所有组件与干系人协同满足既定目标与要求。
> - 本书不细讲任何具体算法，目标是提供「无论最终用哪个算法都适用」的框架；算法会迅速过时，框架则更耐用（p22）。

> [!tip] 本章定位（p23）
> 若你一直在做应用 ML，本章多为共识；若只有学术背景，本章是对真实世界 ML 的「诚实视图」，用于给第一个应用开个好头（p23）。

### 1.1 When to Use Machine Learning（p23）

> [!note] 可操作的定义：ML 到底做什么（p23）
> **"Machine learning is an approach to (1) learn (2) complex patterns from (3) existing data and use these patterns to make (4) predictions on (5) unseen data."**
> 五个斜体关键短语各自对应一条「该不该用 ML」的判据，外加 4 条与主流学习算法特性相关的加分特征（p23–p28）。

| # | 判据（p23–p28） | 判据含义 | 原文具体正/反例 |
|---|---|---|---|
| 1 | **Learn** | 系统须有学习能力，且要有可学习的来源；监督学习靠 (input, output) 样本对 | 反例：关系型数据库不会自己发现两列之间的关系，只能显式声明；正例：Airbnb 房源（面积、房间数、街区、设施、评分）→ 租金价格，学得后预测新房源 |
| 2 | **Complex patterns** | 有模式，且模式复杂到难以手写规则 | 反例：公平骰子无模式（脚注 4：分布 ≠ 模式，知道骰子结果分布但生成方式无模式）；简单模式：zip code → 州，用 lookup table 即可；复杂模式：房源特征 → 租金，交给 ML，即 [[软件 2.0]]（脚注 5：Andrej Karpathy，2017-11-11） |
| 3 | **Existing data** | 有数据或可采集数据 | 反例：想预测个人应缴税额，没有大规模人群的税务与收入数据就不可能；零样本/零数据学习仍须在**其他相关任务**上训练过；持续学习可无数据上线再从生产数据学，但风险是服务训练不足的模型；「fake-it-til-you-make-it」先由人给预测、攒数据再训模型 |
| 4 | **Predictions** | 必须是预测型问题，可为大量廉价近似预测提供价值 | 从「算精确结果」重构为「预测结果长什么样」：图形渲染中的 image denoising、screen-space shading（脚注 7：Bako 等 2017；Nalbach 等 2016） |
| 5 | **Unseen data** | 未见数据与训练数据须共享模式，即来自相似分布（[[数据分布偏移]]） | 反例：用 2008 年数据（App Store 最流行的是 Koi Pond）预测 2020 年圣诞节 App 下载量；只能假设「明天用户行为不会与今天差太多」，靠第 8 章监控与第 9 章生产测试发现假设失效 |
| 6 | **Repetitive**（加分） | 模式反复出现；多数算法仍需大量样本，人类却能 few-shot 学会 | 小孩看几张猫图就能认猫，多数 ML 算法要很多例子 |
| 7 | **Cost of wrong predictions is cheap**（加分） | 错判代价低，或平均收益大于错判代价 | 推荐系统：推错了用户不点即可；自动驾驶：一次算法错误可能致死，但统计上比人类司机更安全时仍值得做 |
| 8 | **At scale**（加分） | 前期数据/算力/基础设施/人才投入高，需大量预测摊薄；规模也带来更多训练数据 | 每年数百万封邮件分类、每天数千张工单分派；美国总统大选看似四年一次预测，实为为纳入新信息而每小时甚至更频繁更新 |
| 9 | **Patterns constantly changing**（加分） | 手写规则会迅速过时，ML 可用新数据更新而无需先弄清「怎么变的」，并可接入[[持续学习]] | 垃圾邮件特征：今天是「尼日利亚王子」，明天可能是「越南落难作家」 |

> [!warning] 两个容易踩的判断陷阱（p24、p26）
> 1. **「模型没预测出来」≠「没有模式」**：例如 Elon Musk 推文是否影响加密货币价格，可能确有模式但数据或算法不足以捕捉，必须严格训练评估后才能下结论（p24）。
> 2. **「复杂」是相对机器的**：10 的幂运算对人难、对机器易；判断图里有没有猫对人易、对机器难（p24）。
> 3. **脚注 3（p23）**：作者没问「ML 是否充分」，因为答案永远是「否」——即便 ML 能解决，也未必是最优解。

> [!info] 建议复习原书图表：第 25 页 - Figure 1-2
> 一句话概括：该图对比「手写模式由输入算出输出」与「ML 从 (输入, 输出) 中学习模式」，核心结论是**ML 不必显式指定计算规则，而是通过数据习得输入到输出的映射（故称 Software 2.0）**。
> 语料说明：PDF p25 仅提取到图注「Instead of requiring hand-specified patterns to calculate outputs, ML solutions learn patterns from inputs and outputs」，图像内容未提取到。

> [!note] 不该用 ML 的三种条件与「拆问题」策略（p28）
> 1. **不道德（It's unethical）** → 见原书 p341 "Case study I: Automated grader's biases"；
> 2. **更简单的方案就能解决（Simpler solutions do the trick）** → 第 6 章模型开发的四个阶段中，第一阶段应是**非 ML 方案**；
> 3. **不划算（It's not cost-effective）**。
> 但若整体问题不能用 ML 解决，可**拆解出部分子问题**：建不出回答所有客户咨询的聊天机器人，可以做「判断咨询是否匹配常见问题」的模型，命中则给答案，未命中转人工客服（p28）。

> [!warning] 反直觉提醒：别因「当下不划算」就否定新技术（p28）
> 多数技术进步是渐进的，现在低效不代表以后低效；若等技术在全行业被证明有价值才入场，可能落后竞争对手数年甚至数十年（p28）。

#### 1.1.1 Machine Learning Use Cases（p29）

> [!abstract] 用例全景（p29–p32）
> 2010 年代中期以来消费级 ML 应用爆发；但**多数 ML 用例仍在企业界**，且企业与消费应用在准确性、延迟、分发与变现上的要求截然不同（p29–p30）。

**消费端用例（p29）**：Amazon / Netflix 的推荐与搜索；手机预测输入（predictive typing）；照片编辑建议；指纹/人脸认证；机器翻译（作者因 Google Translate 让不懂英语的父母读懂其文字而入行）；Alexa、Google Assistant 智能助手；智能安防摄像头（宠物离家、不速之客）；居家健康监测预测老人跌倒。

| 维度 | 消费应用 | 企业应用（p29–p30） |
|---|---|---|
| 准确性要求 | 相对宽容：语音识别 95%→95.5% 多数用户几乎无感 | 更严格：资源分配效率提升 **0.1%**，即可为 Google 或 General Motors 这类公司省下数百万美元 |
| 延迟要求 | 更敏感：1 秒延迟就会让用户分心去打开别的东西 | 相对宽容，可容忍更高延迟 |
| 分发与变现 | 更易分发，但**更难变现** | 用例常不明显，需亲历才知，但商业价值直接 |

> [!info] 建议复习原书图表：第 30 页 - Figure 1-3
> 一句话概括：该图（改编自 Algorithmia）展示 2020 年企业 ML 应用的内部/外部用途分布，核心结论是**企业 ML 既服务内部降本与自动化，也服务外部体验、留存与客户互动，用途高度多样**。
> 语料说明：PDF p30 仅提取到图注「2020 state of enterprise machine learning. Source: Adapted from an image by Algorithmia」，**图中各类占比数值未提取到**；正文可核实的分类为内部用例（reducing costs、generating customer insights and intelligence、internal processing automation）与外部用例（improving customer experience、retaining customers、interacting with customers）（脚注 8：Algorithmia, "2020 State of Enterprise Machine Learning"）。

**企业用例清单（p31–p32）**：

| 用例 | ML 做什么 | 原文数字/判据与适用条件（p31–p32） |
|---|---|---|
| 欺诈检测（fraud detection） |  anomaly detection，从历史欺诈交易学习并预测未来交易是否欺诈 | 企业界最古老 ML 应用之一；凡涉及有价值交易即易受欺诈 |
| 价格优化（price optimization） | 估计某时段价格以最大化目标函数：**margin / revenue / growth rate** | 适合交易量大、需求波动、消费者接受动态定价：网络广告、机票、住宿预订、网约车、活动 |
| 需求预测（demand forecasting） | 预测客户需求以做预算、库存、资源分配、定价 | 杂货店例子：备货不足顾客找不到商品，备货过多则食品变质亏钱 |
| 客户获取（customer acquisition） | 识别潜在客户、精准投放广告、在恰当时机给折扣 | 2019 年 App 获取「会内购」用户的平均成本 **$86.61**（脚注 9 Statista）；Lyft 获取成本约 **$158/rider**（脚注 10 Forbes）；被投资人称为 "startup killer"（脚注 11 David Skok） |
| 流失预测（churn prediction） | 预测某客户何时将停用，以便挽回；亦可用于员工 | 获取新客成本约为留存老客的 **5–25 倍**（脚注 12 Amy Gallo, HBR 2014-10-29） |
| 工单自动分类 | 分析工单/邮件内容，预测应分派到哪个部门 | 缩短流转与响应时间，提升满意度；也用于内部 IT 工单 |
| 品牌监测（brand monitoring） | 监测品牌被提及的时间/地点/方式与情感倾向 | 显式提及（"Google"）与隐式提及（"the search giant"）；负面情感突增时及时应对；sentiment analysis 是典型 ML 任务 |
| 医疗健康 | 检测皮肤癌、诊断糖尿病 | 因准确性与隐私要求极严，通常经医院提供或辅助医生诊断，而非直接面向消费者 |

> [!note] 业务目标与 ML 目标的关系（p31、p34）
> 本片已出现两层「目标」：① 价格优化中 ML 直接优化**业务目标函数**（margin / revenue / growth rate，p31）；② 第 1.2.1 节餐厅推荐案例中，ML 工程师的「用户最可能点击」与销售团队的「带来最多服务费」是**两个不同目标**，作者预告的解法（呼应原书 p41 "Decoupling objectives"）是**为每个目标各建一个模型并组合其预测**（p34）。第 2 章 "Business and ML Objectives" 正文不在本片。

### 1.2 Understanding Machine Learning Systems（p32）

> [!abstract] 两组对照（p32）
> 本章用两组对比解释为何需要这本「系统视角」的书：**研究 vs 生产**（5 项主要差异，Table 1-1）与 **ML 系统 vs 传统软件**（代码/数据关系、测试版本、模型规模、监控调试）。

#### 1.2.1 Machine Learning in Research Versus in Production（p32）

> [!note] 原文 Table 1-1 照抄（p33）
> Table 1-1. Key differences between ML in research and ML in production

| | Research | Production |
|---|---|---|
| Requirements | State-of-the-art model performance on benchmark datasets | Different stakeholders have different requirements |
| Computational priority | Fast training, high throughput | Fast inference, low latency |
| Data | Static<sup>a</sup> | Constantly shifting |
| Fairness | Often not a focus | Must be considered |
| Interpretability | Often not a focus | Must be considered |

> <sup>a</sup> A subfield of research focuses on continual learning: developing models to work with changing data distributions. We'll cover continual learning in Chapter 9.（p33）

**① 需求：单目标 → 多干系人冲突（p33–p35）**

研究/排行榜项目通常只有一个共同目标：在基准数据集上取得 SOTA，为挤出微小提升常把模型做得过于复杂（p33）。生产中的餐厅推荐 App 案例（按每单收餐厅 **10% 服务费**，p33）：

| 干系人 | 各自诉求（p33–p34） |
|---|---|
| ML engineers | 推荐用户最可能下单的餐厅；倾向更多数据 + 更复杂模型 |
| Sales team | 推荐更贵的餐厅，因为服务费更高 |
| Product team | 发现**延迟每增加都会导致下单下降**，要求 **< 100 ms** 返回推荐 |
| ML platform team | 流量增长后因扩展问题半夜被叫醒，希望暂缓模型更新、优先加固平台 |
| Manager | 最大化利润，一种手段甚至是裁掉 ML 团队（脚注 14：IBM、Uber、Airbnb 裁员中被报道） |

- **must-have vs nice-to-have 判据**：若公司发现「超过 100 ms 会有 **10% 用户**失去耐心关闭 App」，则 100 ms 是硬约束，Model A（点击率最高）与 Model B（收入最高）都不可用；若只是加分项，才可考虑 A/B（p34）。
- **集成学习（[[集成学习]]）为何竞赛常用、生产少见**：ensembling 组合多个学习算法以获得优于任一单体的预测性能，是 100 万美元 Netflix Prize 等竞赛赢家常用技术，但会让系统预测更慢、结果更难解释，过于复杂而不实用（p34–p35，脚注 15）。
- **微小提升的价值取决于任务**：产品推荐系统 CTR 提升 **0.2%** 可为电商带来数百万美元收入；但在另一类任务中用户几乎无感，此时简单模型若已「做得合理」，复杂模型必须**显著更好**才值回复杂度（p35）。

> [!warning] 排行榜的三点批评（p35）
> 1. Kaggle、ImageNet、GLUE 等竞赛/榜单已把构建 ML 系统中许多最难的步骤替你做好（脚注 16 Julia Evans："Machine Learning Isn't Kaggle Competitions"）；
> 2. 多团队在同一 hold-out 测试集上反复测试构成**多重假设检验**，模型可能纯靠运气胜出（脚注 17 Lauren Oakden-Rayner："AI Competitions Don't Produce Useful Models"）；
> 3. Ethayarajh & Jurafsky（EMNLP 2020，脚注 18）指出基准以牺牲从业者看重的 compactness、fairness、energy efficiency 为代价换取更高准确率，造成研究/生产利益错位。

**② 计算优先级：快训练、高吞吐 → 快推理、低延迟（p35–p38）**

- **瓶颈迁移**：开发期会训练许多模型、每个模型对训练数据多轮遍历，而验证数据小得多且只预测一次 → **训练是瓶颈**；部署后模型的工作是生成预测 → **推理是瓶颈**（p35–p36）。
- **延迟 vs 吞吐**（[[延迟与吞吐]]）：延迟 = 从收到查询到返回结果的时间；吞吐 = 单位时间处理的查询数。研究可用激进 batching「以延迟换吞吐」，生产则必须顾及单次延迟（p36）。

| 处理方式 | 平均延迟 | 吞吐（p36） |
|---|---|---|
| 每次处理 1 个查询 | 10 ms | 100 queries/second |
| 每次处理 1 个查询 | 100 ms | 10 queries/second |
| 每批 10 个查询，一批 10 ms | 10 ms | 1,000 queries/second |
| 每批 50 个查询，一批 20 ms | 20 ms | 2,500 queries/second |

> [!warning] 术语冲突：latency 与 response time（p36）
> Martin Kleppmann（*Designing Data-Intensive Applications*，脚注 19）区分：response time = 客户端看到的总时间（含服务时间、网络延迟、排队延迟）；latency = 请求等待被处理的时间。本书为简化并贴合 ML 社区习惯，**用 latency 指 response time**，即「从请求发出到收到响应」。在线查询 batching 还需等待足够查询凑成批，会进一步推高延迟（p36–p37）。

> [!note] 延迟的商业代价（p37）
> - Akamai 2017：延迟增加 **100 ms**，转化率下降 **7%**（脚注 20）；
> - Booking.com 2019：延迟增加约 **30%**，转化率损失约 **0.5%**，「对公司是相关成本」（脚注 21）；
> - Google 2016：页面加载超过 **3 秒**，超过一半移动用户会离开（脚注 22）。
> 生产要为降延迟减少同硬件并发查询数 → 硬件利用率下降 → **单次查询成本上升**（p38）。

> [!info] 建议复习原书图表：第 37 页 - Figure 1-4
> 一句话概括：该图对比「逐个处理」与「批处理」下延迟与吞吐的关系，核心结论是**逐个处理时延迟越高吞吐越低，而批处理时更高延迟也可能伴随更高吞吐**。
> 语料说明：PDF p37 仅提取到图注「When processing queries one at a time, higher latency means lower throughput. When processing queries in batches, however, higher latency might also mean higher throughput.」；四条具体数值（10 ms/100 q/s、100 ms/10 q/s、10 查询批 10 ms/1,000 q/s、50 查询批 20 ms/2,500 q/s）均据正文 p36 核实。

- **延迟是分布，不是单一数字**（p38）：10 个请求 `100, 102, 100, 100, 99, 104, 110, 90, 3000, 95` ms，算术平均 **390 ms**，会被一次网络错误拖高而误导；应看分位数 p50（中位数）、p90、p95、p99。Amazon 上响应最慢的请求常来自账户数据最多的**最有价值客户**（脚注 23 Kleppmann），因此常用高分位数写 SLO（如 p90 或 p99.9 低于某阈值）（p38）。

> [!warning] 原文分位数口径疑点（p38）
> 原文称上述 10 个请求的 **p90 为 3,000 ms**。按「最近秩」定义，排序后第 9 个值是 **110 ms**；按 $(n+1)p = 9.9$ 线性插值约 **2,790 ms**。原文未说明所用分位数算法，此处**照录原文结论并显式标注口径差异**，不替其圆过去；复习时重点掌握「均值易被离群值误导、要看高分位数」的结论。

**③ 数据：静态干净 → 持续变化的脏数据（p38–p39）**

| 维度 | Research | Production（p38–p39） |
|---|---|---|
| 数据性质 | 干净、格式良好、静态，便于跨团队基准对比；数据集怪癖已知，可能有开源预处理脚本 | 有数据也往往噪声大、可能非结构化、持续变化、有偏且**可能不知道怎么偏**；标签稀疏、不平衡或错误；业务/项目需求变更可能要求重标；用户数据还涉隐私与合规 |
| 数据来源 | 主要是已存在的历史数据 | 还得处理用户、系统、第三方**持续生成**的数据 |

> [!info] 建议复习原书图表：第 39 页 - Figure 1-5
> 一句话概括：该图改编自 Andrej Karpathy（Tesla AI 总监）的图，对比其 PhD 期间与在 Tesla 遇到的数据问题，核心结论是**研究用的是干净静态基准数据，而生产数据的 messy/ shifting 才是主要工程负担**。
> 语料说明：PDF p39 仅提取到图注「Data in research versus data in production. Source: Adapted from an image by Andrej Karpathy」（脚注 24：Spark+AI Summit 2018 视频 17:54），图像内容未提取到；两侧数据特征据 p38–p39 正文核实。

**④ [[公平性]]：可推迟 → 必须考虑（p39–p40）**

- 研究阶段模型尚未作用于人，「先冲 SOTA、上线再管公平」在上生产时为时已晚；且截至成书**没有与准确率对等的 fairness SOTA 指标**（p39）。
- 真实偏见途径：贷款用 zip code 代理社会经济背景、简历排序按姓名拼写、房贷利率部分依赖偏向富裕阶层的信用分；另见 predictive policing、雇主性格测试、大学排名（p40）。
- **伯克利 2019 研究**（脚注 25 CBS News 2019-11-15）：2008–2015 年间，面向面签与线上放贷机构共拒绝 **130 万**信用合格的 Black 与 Latino 申请人；当研究者保留收入与信用分、**删除种族标识**后，同一房贷申请被接受（p40）。
- **规模放大与 98%/2% 困境**：ML 算法「不预测未来，而是编码过去」，在人身上规模化执行歧视，数秒内可对数百万人做武断判断；少数群体的误判对整体指标影响很小，若模型对 98% 人群已正确、改进剩余 2% 需数倍成本，公司可能选择不做。McKinsey 2019 调研中仅 **13%** 大公司表示在采取措施缓解算法偏见与歧视风险（脚注 27 Stanford HAI《2019 AI Index Report》）；延伸阅读 Cathy O'Neil《Weapons of Math Destruction》（脚注 26）（p40）。

> [!warning] 高频易错点（p40）
> 「整体准确率 98%」**不等于**模型公平：少数群体的错误被多数群体的正确稀释；因此不能只用单一整体指标验收生产模型。

**⑤ [[可解释性]]：可忽略 → 必需（p40–p41）**

- Geoffrey Hinton 2020 年初的著名提问（脚注 28，2020-02-20）：「假设你得了癌症，必须在**无法解释原理但治愈率 90% 的黑箱 AI 外科医生**与**治愈率 80% 的人类外科医生**之间选择，你会让 AI 外科医生违法吗？」作者向 30 位非科技上市公司技术高管提问，**恰好一半**选择 AI 外科医生，另一半选择人类外科医生（p40–p41）。
- 研究只评估单一性能指标，缺乏做可解释性的激励；生产中可解释性有两重作用：① 让业务领导与终端用户理解决策、建立信任、发现前述偏见（部分国家/场景有 "right to explanation"，脚注 29）；② 让开发者调试并改进模型（p41）。
- 但「必需」≠「都在做」：截至 2019 年仅 **19%** 大公司在改进算法可解释性（脚注 30 Stanford HAI《2019 AI Index Report》）（p41）。

> [!note] Discussion：为什么绝大多数 ML 岗位在生产侧（p41）
> 只懂学术没问题，但「研究岗位很多」是错的：多数公司负担不起纯研究，除非能带来短期业务应用；研究界「bigger, better」路线下，新模型常需海量数据与**仅算力就数千万美元**。随着 ML 研究与开箱即用模型更易获取，生产化需求上升，**绝大多数 ML 相关岗位已经并将继续是 "productionizing ML"**（p41）。

#### 1.2.2 Machine Learning Systems Versus Traditional Software（p42）

> [!abstract] 为什么不能直接照搬软件工程（p42）
> 传统 SWE 的最佳实践当然大量可用，但 SWE 有一个**代码与数据分离**的底层假设（模块化、关注点分离）；ML 系统则是「**一部分代码 + 一部分数据 + 一部分由二者产出的制品**」，因此测试、版本管理、部署与监控都要扩展到数据与模型（p42）。

| 维度 | 传统软件（SWE） | ML 系统（p42–p43） |
|---|---|---|
| 组成 | 代码与数据分离，追求模块化 | 部分代码 + 部分数据 + 二者生成的制品；数据变化快，需更快的开发/部署周期（[[迭代过程]]） |
| 竞争焦点 | 功能与代码质量 | 近十年趋势是**拥有最多/最好数据的应用胜出**，多数公司重心从改算法转向改数据 |
| 测试与版本 | 只需对代码做测试与版本管理 | 还须对**数据**做测试与版本管理：大数据集如何版本化？如何判断单个样本好坏？ |
| 样本价值 | 不强调样本间价值差异 | 样本不等价：已训练 100 万张正常肺部扫描、仅 1,000 张癌症肺部扫描时，癌症扫描价值远高于正常扫描；无差别接纳全部数据可能损害性能并招致[[数据投毒]]攻击（脚注 31：Chen 等，2017） |
| 制品规模 | 相对可控 | 2022 年常见模型达数亿乃至数十亿参数，加载需 GB 级 RAM；上[[上线部署]]尤其是 edge devices 是巨大工程挑战（脚注 32：第 7 章） |
| 速度约束 | 功能性正确为主 | 自动补全模型若「提示下一个字符比人打字还慢」就毫无用处 |
| 监控与调试 | 代码逻辑可见，较易定位 | 模型复杂且内部不可见，难快速发现问题、难判断出了什么错（[[模型监控]]） |

> [!warning] 易错点：不是「数据越多越好」（p42）
> 无差别把可用数据全加进训练集，既可能因样本价值不均而拉低表现，也会引入数据投毒风险；「数据工程」的核心是**筛选与版本化**，而非简单堆积。

> [!note] 历史对照：BERT 从「太大太慢」到「几乎每次英文搜索」（p43）
> 2018 年 BERT 论文发表时，人们认为它过大、过复杂、过慢而不实用；预训练 large BERT 有 **340 million 参数、1.35 GB**（脚注 33：Devlin 等，arXiv 2018-10-11）。仅两年后的 2020 年，BERT 及其变体已用于 Google **几乎每一次英文搜索**（脚注 34：Google Search On 2020）。结论：工程挑战会被以极快速度攻克，不要用当下的部署成本永久否定一类模型（呼应 p28）。

### 1.3 Summary（p43）

本章收束（p43）：

1. 巡检了生产 ML 的广泛用例；大众熟悉消费级应用，但**多数用例在企业界**。
2. 回答「何时该用 ML」：ML 能很好解决一部分问题，但**不能解决、也不该用于所有问题**；即便整体问题不能用 ML，也可能成为解决方案的一部分（拆分子问题）。
3. 对比研究 vs 生产，差异包括**干系人参与、计算优先级、数据性质、公平性严重性、可解释性要求**——对从学术界转入生产的人最有帮助。
4. 对比 ML 系统 vs 传统软件，引出全书必要性。
5. ML 系统由多组件构成，只盯算法远远不够，还须掌握数据栈、部署、监控、维护、基础设施；全书采取**系统方法（holistic approach）**，下一章展开其具体含义。

> [!warning] 本片边界（p44）
> PDF p44 为空白页，第 2 章 "Introduction to Machine Learning Systems Design" 起于原书 p25 = PDF p45，不在本片语料内；因此「业务与 ML 目标」「[[可靠性]] / 可扩展性 / [[可维护性]] / 适应性」「[[迭代过程]]」等第 2 章正文未作提炼，避免以外部知识冒充原文。

#### 复习检查清单

- [ ] 1. 用 5 个关键短语复述 ML 的定义，并说明每个短语对应的「该不该用 ML」判据与反例。（p23–p26）
- [ ] 2. 除了 5 条核心判据，主流算法还偏好哪 4 项问题特征？各举一个原文例子。（p27–p28）
- [ ] 3. 不该用 ML 的 3 个条件是什么？聊天机器人案例如何体现「拆问题」？（p28）
- [ ] 4. 消费应用与企业应用在准确性、延迟、分发/变现上的差异是什么？给出原文的两组数字对比。（p29–p30）
- [ ] 5. 列出企业 ML 的 8 类用例，并记住 $86.61、$158/rider、5–25 倍、0.1% 这几个数字的出处语境。（p29–p32）
- [ ] 6. 照默 Table 1-1 的 5 行差异（Requirements / Computational priority / Data / Fairness / Interpretability）。（p33）
- [ ] 7. 餐厅推荐案例中 5 类干系人各自的目标是什么？100 ms 与 10% 用户流失如何决定 must-have 约束？（p33–p34）
- [ ] 8. 为什么集成学习在 Netflix Prize 等竞赛中常见却少用于生产？0.2% CTR 提升的例子说明什么？（p34–p35）
- [ ] 9. 解释研究「快训练、高吞吐」与生产「快推理、低延迟」的瓶颈迁移，并复述 4 组延迟/吞吐数值。（p35–p36）
- [ ] 10. 本书对 latency 的定义与 Kleppmann 有何不同？Akamai、Booking.com、Google 三组延迟代价数字各是多少？（p36–p37）
- [ ] 11. 为什么均值延迟会误导？10 个请求例子中均值是多少、原文声称 p90 是多少、口径疑点在哪？（p38）
- [ ] 12. 生产数据在噪声、标签、来源、隐私上与基准数据有何不同？伯克利 2019 年 130 万申请人案例说明了什么？（p38–p40）
- [ ] 13. Hinton 的 AI 外科医生假设是什么？作者问 30 位高管的结果如何？生产中可解释性的两种用途是什么？（p40–p41）
- [ ] 14. ML 系统与传统软件在代码/数据关系、测试版本、样本价值、模型规模、监控上的差异是什么？复述肺部扫描例子与 BERT 的两个数字。（p42–p43）

## 第 2 章 Introduction to Machine Learning Systems Design（p45）

> [!abstract] 全章主线（p45–p67）
> 本章用「[[业务目标]] → 四类系统需求 → [[迭代过程]] → 问题框架与[[目标函数]] → [[Mind Versus Data]]」五步搭起 ML 系统设计骨架：先由业务目标翻译出 [[ML目标]]，再用[[可靠性]]、[[可扩展性]]、[[可维护性]]、[[适应性]]四条约束验收系统，通过循环而非一次性流程迭代，在动手建模前把模糊需求框成有 inputs / outputs / loss 的 ML 任务，最后讨论数据与智能算法孰轻孰重。作者立场：ML 系统设计是对 MLOps 的**系统视角**——业务要求、数据栈、基础设施、部署、监控及其全部相关方必须协同满足既定目标与需求（p45）。

> [!tip] 本章定位与复习建议（p45）
> 这是全书的「设计总纲」，第 3–11 章都是对本章某个环节的下钻。复习时按两条主线背：① **「业务指标是否动」是唯一验收标准**（p46–p48）；② **同一个业务需求可以有多种[[问题框架]]，框架决定难度**（p55、p59–p60）。本章所有数字与案例均为后文论证的锚点，建议配合原书 Figure 2-1 ~ 2-8 一起过一遍。

> [!warning] 页码口径（第 2 章）
> 正文中的交叉引用（如「see page 168」「page 237」）用的是**原书印刷页码**，与 PDF 物理页码相差 **+20**（书页 25 = PDF p45，书页 47 = PDF p67）。本笔记标题与正文一律标 **PDF 物理页码 pXX**：例如原文 page 168 = PDF p188，page 216 = PDF p236，page 311 = PDF p331，page 162 = PDF p182，page 302 = PDF p322，page 334 = PDF p354，page 237 = PDF p257，page 264 = PDF p284。

> [!warning] 图表与表格呈现说明（p45–p67）
> 语料仅含 Figure 2-1 ~ 2-8 的**图注与相邻正文**，不含图像本身；下文 `[!info]` 的核心结论只依据图注与正文提炼，不臆测画面细节。本章原文**没有数据表格**（仅 8 幅插图与脚注），因此不存在可照录的原文表格；笔记中的对比表均为按原文要点重构的复习表，并注明出处页码。

### Business and ML Objectives（p46）

> [!note] 核心矛盾：ML 指标 ≠ 业务指标（p46）
> 数据科学家关心 accuracy、F1 score、inference latency 等 [[ML目标]]，可能为把 accuracy 从 **94% 提到 94.2%** 投入大量数据、算力与工程时间；公司**除非该提升撬动了[[业务指标]]，否则根本不在乎**。作者观察到的短命项目典型模式：数据科学家沉迷 hack ML metrics → 经理看不到业务指标改善 → 项目被提前砍掉，甚至连带裁撤数据科学团队（脚注 1：Eugene Yan 关于数据科学家如何理解业务意图与上下文的文章）。

- **企业的最终目的**（p46，脚注 2）：按诺贝尔经济学奖得主 Milton Friedman《A Friedman Doctrine—The Social Responsibility of Business Is to Increase Its Profits》（*New York Times Magazine*, 1970-09-13），企业唯一目的是为股东最大化利润；因此项目必须直接或间接增利。
  - 直接：提高销售（conversion rates）、削减成本。
  - 间接：提高客户满意度、增加网站停留时间。
- **落地动作**：立项即写清新系统要影响哪个业务指标，例如广告收入额、月活跃用户数（monthly active users）（p46）。

> [!note] 业务目标 → ML 目标的三组具体映射（p46–p47）
> | 场景 | [[业务目标]]/业务指标 | 对应的 ML 目标与验证方式 |
> |---|---|---|
> | 电商推荐系统从 batch prediction 改为 online prediction | purchase-through rate（购买转化） | 假设「此刻更相关 → 转化更高」；做实验证明预测准确率提升 **X%**（原文为占位符），再用历史上「每 1% 准确率提升 → 一定转化提升」的经验关系推算 |
> | 广告点击率预测（CTR） | 广告收入 | CTR 每提升一点即对应实际广告收入，映射最直接，故成为 ML 最流行用例之一 |
> | 欺诈检测 | 止损金额 | 每拦下一笔欺诈交易即实际省钱，映射同样直接 |
> | Netflix 推荐系统 | total streaming hours、subscription cancellation rate | 自造中间指标 **take-rate = 高质量播放数（quality plays）/ 用户看到的推荐数**；take-rate 越高推荐越好，且实测高 take-rate 同时带来更高总观看时长与更低退订率（脚注 4：Ashok Chandrashekar 等，*Artwork Personalization at Netflix*, Netflix Technology Blog, 2017-12-07；脚注 5：Carlos A. Gomez-Uribe & Neil Hunt, *The Netflix Recommender System: Algorithms, Business Value, and Innovation*, ACM TMIS 6(4):13, 2016-01） |

> [!warning] 原文数字占位与双向效应（p47）
> ① 电商例子中「improve your recommender system's predictive accuracy by **X%**」是原文占位符，**没有给出具体百分比**，不要臆造。② 同一个「更个性化」模型可能让用户更满意、花更多钱，也可能更快解决用户问题、花更少钱——**方向并不确定**。因此要靠 [[A/B测试]] 等实验判定 ML 指标如何影响业务指标，并**选择业务指标更好的模型，哪怕它的 ML 指标更差**。

> [!warning] 复杂链路下的归因失效与「AI 溢价」（p48）
> 网络安全公司案例：ML 只负责检测流量异常 → 异常经一组 if-else 逻辑判定是否为潜在威胁 → 安全专家人工复核是否真实威胁 → 再由另一套流程阻断。阻断失败时**可能无法判定 ML 组件是否有关**，此时即便严谨实验也不足以厘清模型输出与业务指标的关系。另据脚注 6（Parmy Olson, *Forbes*, 2019-03-04, "Nearly Half of All 'AI Startups' Are Cashing In on Hype"），不少公司仅凭「AI-powered」标签即可吸引客户，与 AI 是否真的有用无关——评估收益必须剥离炒作。

> [!note] 投资回报取决于采用成熟度（p48）
> 作者原话：**「Magically: possible. Overnight: no.」** Google 在搜索、更高价更多广告、翻译质量、Android 应用上的收益来自**数十年**持续投入。采用越久，pipeline 越高效、开发周期越快、工程时间越少、云账单越低，ROI 越高。Algorithmia《2020 State of Enterprise Machine Learning》（脚注 7）数据：
>
> | 采用阶段 | 模型上线耗时 |
> |---|---|
> | 成熟（模型已在生产超过 5 年） | 几乎 **75%** 能在 **30 天内**部署 |
> | 刚起步（ML pipeline 尚在搭建） | **60%** 需要 **超过 30 天**才能部署 |

> [!info] 建议复习原书图表：第 49 页 - Figure 2-1（语料仅含图注，图未提取）
> 图注：*How long it takes for a company to bring a model to production is proportional to how long it has used ML. Source: Adapted from an image by Algorithmia*。核心结论：**公司把模型送上生产的速度与其使用 ML 的年限正相关**——ML 成熟度本身会复利式降低部署成本，因此「ML 不能一夜改变业务」，ROI 要按采用阶段预期。

> [!tip] 复习抓手（p46–p49）
> 牢记三句可复述的结论：① 94%→94.2% 若不动业务指标就无意义；② Netflix 用 take-rate 把推荐质量接到观看时长与退订率；③ 成熟度决定部署速度（~75% <30 天 vs 60% >30 天）。

### Requirements for ML Systems（p49）

- 用例不同则具体需求各异，但大多数系统应满足四条通用特征：**[[可靠性]]、[[可扩展性]]、[[可维护性]]、[[适应性]]**（p49）。

> [!note] 四类需求总览（p49–p52，按原文重构）
> | 需求 | 原文定义 | ML 特有风险 | 书中后续展开（PDF 页） |
> |---|---|---|---|
> | [[可靠性]]（p49） | 面对软硬件故障乃至人为错误，仍按期望性能水平持续执行正确功能 | 「正确性」难判定；`model.predict()` 调用成功却预测错误；无 ground truth 时无法判错；**静默失败**而非 crash/404 | 第 8 章（生产失败） |
> | [[可扩展性]]（p50） | 系统增长（复杂度 / 流量 / 模型数）时有合理应对方式 | 不只是 GPU 等资源伸缩，还有**上百个模型的制品管理与自动化重训** | 资源：p188 / p236 / p331；制品：p182 / p322 |
> | [[可维护性]]（p51） | 多角色协作下代码、数据、制品可版本化、可复现、可交接 | 部分代码部分数据、角色工具链异构，原作者离开后难重建上下文 | Team Structure，p354 |
> | [[适应性]]（p51） | 能发现改进空间，并在**不停服**前提下更新 | 数据分布漂移快于代码，需持续监控与[[持续学习]]；与可维护性紧耦合 | Data Distribution Shifts p257；Continual Learning p284 |

#### Reliability（p49）

- **定义**：系统即使遭遇硬件故障、软件故障甚至人为错误，仍继续以期望的性能水平执行正确的功能（p49）。
- **ML 特有的「正确性」难题**：
  1. `model.predict()` 可能被**正确调用**，但返回的预测本身是错的；若没有 ground truth labels 可供比对，如何判定预测错误？（p49）
  2. 传统软件失败通常给显式信号：系统崩溃、runtime error、404；而 **ML 系统会[[静默失败]]**——终端用户根本不知道它已经失效，继续照常使用（p49）。
  3. 原文例子：用 Google Translate 把一句话译成自己不懂的语言，即使译错也很难察觉（p49）。

> [!warning] 易错点（p49）
> 不要把「接口没报错 / 服务可用率 99.9%」等同于 ML 系统可靠。[[可靠性]]在 ML 中必须同时覆盖**预测质量正确**与**服务不中断**，而前者在缺标签时往往不可直接观测；具体生产失败模式见原书第 8 章。

#### Scalability（p50）

> [!note] ML 系统的三种增长维度（p50，原文数字核实）
> | 增长维度 | 原文起点 | 原文增长后 | 隐含压力 |
> |---|---|---|---|
> | 模型复杂度 | 去年用 logistic regression，塞进 AWS free tier 实例、**1 GB RAM** | 今年换成 **1 亿参数**神经网络，预测需 **16 GB RAM** | 单机资源、推理延迟、显存/内存预算 |
> | 流量体积 | 每天 **10,000** 次 prediction requests | 每天在 **1,000,000–10,000,000** 次之间波动 | 弹性伸缩、峰值容量 |
> | 模型数量 | 社交网站（如 Twitter）1 个模型检测 trending hashtags | 再加 1 个过滤 NSFW（not safe for work）内容、1 个过滤 bot 生成的推文；企业场景中一客一模——作者曾效力的创业公司为 **8,000 家企业客户**维护 **8,000 个生产模型** | [[制品管理]]、监控与重训自动化 |

- **资源伸缩（resource scaling）**：up-scaling 扩容、down-scaling 缩容（p50，脚注 8）。例：峰值需要 **100 GPUs**（graphics processing units），大多数时候只要 **10 GPUs**；100 张常开成本过高，必须能缩回 10 张。云服务 [[autoscaling]] 依负载自动增减机器，但实现棘手：Amazon Prime Day 自动伸缩失效导致系统崩溃，**1 小时停机估计损失 7,200 万–9,900 万美元**（脚注 9：Sean Wolfe, *Business Insider*, 2018-07-19）（p50）。

> [!warning] 原文术语张力（p50 正文 vs 脚注 8）
> 正文把 up-scaling / down-scaling 统称为 resource scaling；脚注 8 却明确说二者是 **「scaling out」** 的两个方面，并强调 scaling out ≠ **「scaling up」**（Leah Schoeb, Turbonomic Blog, 2018）：scaling out 是**并行增加等价功能组件分摊负载**，scaling up 是**把单个组件做得更大或更快**以承担更大负载。复习时以脚注的严格区分准，不要混淆。

- **[[制品管理]]才是模型数量增长的真难点**（p51）：1 个模型可人工监控性能、人工用新数据更新，甚至只留一个文件即可复现；**100 个模型**时监控与重训都必须自动化，且需要管理**代码生成（code generation）**，确保任意时刻能复现任一模型。

> [!tip] 复习抓手（p50–p51）
> 答「可扩展性」时务必先列**复杂度 / 流量 / 模型数**三维，再分**资源伸缩**与**制品管理**两面；只答 GPU autoscaling 会漏掉 8,000 模型这半壁江山。

#### Maintainability（p51）

- **协作现实**：参与 ML 系统的人包括 ML engineers、DevOps engineers、SMEs（subject matter experts），背景、编程语言、工具链差异大，各自只负责流程的一部分（p51）。
- **可维护性要求**（p51）：
  1. 组织工作负载与基础设施，让不同贡献者**用各自顺手的工具**，而不是某一群体把工具强加给他人。
  2. **代码写文档**；**代码、数据、制品全部版本化**。
  3. 模型**足够可复现**：即使原作者不在，其他人也有足够上下文在其基础上继续工作。
  4. 出问题时不同角色能协同定位并修复，而不是互相推诿（finger-pointing）。

> [!note] 与[[适应性]]的关系（p51–p52）
> [[可维护性]]是[[适应性]]的前提：数据快速变化要求系统快速演进，「这二者紧密相连」（p52）。团队组织细节见原书 Team Structure（PDF p354）。

#### Adaptability（p51）

- **定义**：为适应**变化的数据分布**与**变化的业务需求**，系统须具备两种能力——① **发现可改进之处**（discovering aspects for performance improvement）；② **不中断服务地完成更新**（allowing updates without service interruption）（p51）。
- **ML 特有动因**：ML 系统「一半是代码、一半是数据」，而数据可以变化得很快，因此必须能快速演化；与[[可维护性]] tightly linked（p52）。
- 后续章节：[[数据分布偏移]]见 Data Distribution Shifts（PDF p257），用新数据持续更新模型见[[持续学习]] Continual Learning（PDF p284）（p52）。

> [!warning] 易错点（p51–p52）
> 只把「能上线新模型」当[[适应性]]是不完整的：原文要求**同时**具备「发现需要改进」的监测/诊断能力，以及「不停服更新」的发布能力。数据漂移与业务需求漂移是两个独立触发源。

### Iterative Process（p52）

> [!note] 核心认知：循环，不是直线（p52）
> 作者自述部署第一个 ML 系统前以为流程是线性的「收集数据 → 训练模型 → 部署 → 完成」，实际是**大量来回折返的循环**；开发 ML 系统是迭代且（多数情况下）**永无止境**的过程，上线后仍须持续监控与更新（p52）。
> - 脚注 10（p52）：**早期审校者指出，「迭代且无止境」其实是传统软件也有的属性**——不要把它误当成 ML 独有特性。
> - 脚注 11（p52）：「Praying and crying 未画在图中，但贯穿全过程」——作者对流程反复的调侃。

> [!note] 广告展示预测的真实 13 步往返（p52–p53，原文实例逐条核实）
> 场景：预测用户进入搜索查询时是否应展示某广告；**初始优化指标选了 impressions（广告展示次数）**。
>
> | 步 | 动作 | 触发折返的原因 |
> |---|---|
> | 1 | 选一个要优化的指标：impressions（广告被展示的次数） | — |
> | 2 | 收集数据并获取标签 | — |
> | 3 | 特征工程 | — |
> | 4 | 训练模型 | — |
> | 5 | 误差分析发现错误来自**标签错误** → 重新标注数据 | 标签质量问题 |
> | 6 | 再次训练模型 | — |
> | 7 | 误差分析发现模型**总预测「不应展示广告」**，因为 **99.99% 的数据是 NEGATIVE 标签**（不应展示的广告）→ 补采更多「应展示」的样本 | [[类别不平衡]] |
> | 8 | 再次训练模型 | — |
> | 9 | 模型在现有测试集表现好，但测试集已**两个月旧**，在**昨天的数据**上表现差 → 模型 stale，用更新数据更新 | [[数据分布偏移]] / 模型陈旧 |
> | 10 | 再次训练模型 | — |
> | 11 | 部署模型 | — |
> | 12 | 业务人员找上门问**收入为何下降**：广告确实展示了，但很少有人点击 → 改为优化**广告点击率（CTR）** | ML 指标（impressions）与业务指标（收入）脱节 |
> | 13 | **回到第 1 步** | 指标变更触发整轮重来 |

> [!info] 建议复习原书图表：第 53 页 - Figure 2-2（语料仅含图注，图未提取）
> 图注：*The process of developing an ML system looks more like a cycle with a lot of back and forth between steps*。核心结论：**生产 ML 开发是带大量回跳的闭环而非单向流水线**；且该图是数据科学家/ML 工程师视角，ML 平台工程师或 DevOps 视角不同——他们对模型开发上下文介入较少，更多时间花在搭建基础设施上（p53）。

> [!note] 六阶段标准[[迭代过程]]总览（p54–p55）
> | 阶段 | 名称 | 输入/核心动作 | 对应章节 |
> |---|---|---|---|
> | Step 1 | Project scoping | 目标、目的、约束；识别并纳入相关方；估算并分配资源 | 第 1 章、本章前节、第 11 章 |
> | Step 2 | Data engineering | 处理多源多格式原始数据；抽样、生成标签， curated 出训练数据 | 第 3、4 章 |
> | Step 3 | ML model development | 特征提取、初始模型；最需 ML 知识、课程最常讲 | 第 5、6 章 |
> | Step 4 | Deployment | 让模型对用户可用；「像写作：永不『完成』，但终须拿出来」 | 第 7 章 |
> | Step 5 | Monitoring and continual learning | 监控性能衰减，适应环境变化与新需求 | 第 8、9 章 |
> | Step 6 | Business analysis | 对照业务目标评估模型、产出业务洞察→砍掉无产出项目或划定新项目，回到 Step 1 | 与 Step 1 闭环 |

##### Step 1. Project scoping（p54）

- 项目以 **scoping** 起步：明确 goals、objectives、constraints；**识别并让 stakeholders 参与进来**；估算并分配资源（p54）。相关方与生产 ML 项目关注点见第 1 章；业务语境下的 scoping 见本章 Business and ML Objectives；团队组织见第 11 章。

##### Step 2. Data engineering（p54）

- 当今绝大多数 ML 模型从数据中学习，故建模始于数据工程：处理来自不同 sources、formats 的数据（第 3 章）；拿到原始数据后，通过**抽样与生成标签**整理出训练数据（第 4 章）。

##### Step 3. ML model development（p54）

- 用初始训练集**抽取特征并开发初始模型**；这是最依赖 ML 知识、也是 ML 课程最常覆盖的阶段（第 5 章特征工程、第 6 章模型选择/训练/评估）。

##### Step 4. Deployment（p54）

- 模型必须**可被用户访问**。作者类比：开发 ML 系统像写作——永远达不到「完成」的那一点，但会到达「必须把它发布出去」的那一点（第 7 章讨论不同部署方式）。

##### Step 5. Monitoring and continual learning（p55）

- 上线后须监控**性能衰减（performance decay）**，并维护系统以适配**变化的环境**与**变化的需求**（第 8、9 章）。

##### Step 6. Business analysis（p55）

- 模型性能需要对着**业务目标**评估，并分析产出业务洞察；洞察用于**终止无产出的项目**或**圈定新项目**，因此与 Step 1 直接相连。

> [!tip] 复习抓手（p52–p55）
> 用「impressions → 99.99% NEGATIVE → 两个月旧测试集 → 收入下降改 CTR」这条故事线记忆**六阶段为何必须循环**：标签问题回 Step 2，不平衡回 Step 2/3，陈旧回 Step 5，指标错回 Step 1/6。

### Framing ML Problems（p55）

> [!note] 银行客服案例：业务问题 ≠ ML 问题（p55）
> 面向 millennial 用户的银行，老板听说竞对用 ML 把客服请求处理**快 2 倍**，下令照做。作者指出：**「客服响应慢是问题，但不是 ML 问题」**——ML 问题由三要素定义：**inputs、outputs、引导学习过程的 objective function**，而老板的请求里三者一个都不明确（p55）。
> 调查后定位瓶颈：把客户请求**路由到四个部门之一**——accounting、inventory、HR（human resources）、IT。于是框成**分类问题**：
> - input = 客户请求；output = 请求应去的部门；objective function = 最小化预测部门与真实部门的差异（p55）。
>
> 本节聚焦 **output** 与 **objective function**；从原始数据抽特征见第 5 章（p55）。

> [!warning] 高频误区（p55）
> 「用 ML 提速」只是愿望，不是任务定义。复习时每次都要能写出三元组 (inputs, outputs, objective function)；写不出就说明还没完成 framing。

#### Types of ML Tasks（p56）

- **模型的输出决定任务类型**；最一般的两类是 classification 与 regression，classification 下还有多个子类型（p56）。

> [!info] 建议复习原书图表：第 56 页 - Figure 2-3（语料仅含图注，图未提取）
> 图注：*Common task types in ML*。核心结论：**任务类型由输出形态决定**，classification 可继续细分为 binary / multiclass / multilabel 等子类型，而 classification 与 regression 之间可相互转化（p56–p58）。

##### Classification versus regression（p56）

| 任务类型 | 输出 | 原文示例 | 互相转化方式（p56） |
|---|---|---|---|
| [[分类任务]] Classification | 离散类别 | 邮件判为 spam 或 not spam | 房价回归 → 把价格**量化分桶**：under $100,000、$100,000–$200,000、$200,000–$500,000 等，预测所属桶 |
| [[回归任务]] Regression | 连续值 | house prediction model 输出给定房屋的价格 | 邮件分类 → 输出 0–1 之间的值，再设**阈值**判定（例如 > 0.5 判为 SPAM） |

> [!info] 建议复习原书图表：第 57 页 - Figure 2-4（语料仅含图注，图未提取）
> 图注：*The email classification task can also be framed as a regression task*。核心结论：**同一业务问题可换输出形态**——把垃圾邮件分类改成输出 0–1 连续分 + 阈值 0.5，即可当回归做（p56）。

##### Binary versus multiclass classification（p57）

- **[[二分类]] Binary**：仅两个可能类别，类越少问题越简单。例：评论是否有毒（toxic）、肺部扫描是否有癌症迹象、交易是否欺诈。作者存疑：这类问题在工业界常见，究竟因为**自然界如此**，还是因为**ML 从业者最擅长处理它们**？（p57）
- **[[多分类]] Multiclass**：超过两类；比二分类明显更难，例如算 F1、画混淆矩阵在两类时直观得多（p57）。
- **高基数（high cardinality）分类**：类别数很高时，如疾病诊断可达**数千种**、商品分类可达**数万种**（p57）。
  - **数据收集是第一挑战**：作者经验是**每类通常需要至少 100 个样本**才能学会分类该类 ⇒ **1,000 类至少需要 100,000 个样本**；类别多时稀有类必然出现，采集尤难（p57）。
- **[[层次分类]] hierarchical classification**（p58）：先用一个分类器把样本分入大组，再用另一个分类器分入子组。商品分类例：先分 **electronics / home and kitchen / fashion / pet supplies** 四大类；若判为 fashion，再用第二个分类器分入 **shoes / shirts / jeans / accessories**。

> [!warning] 易错点（p57）
> 「每类至少 100 个样本」是作者的**经验法则**（"In my experience, ML models typically need at least 100 examples for each class"），不是理论下界；高基数问题的难点首先是**数据收集**，其次才是模型结构，别只想到换大模型。

##### Multiclass versus multilabel classification（p58）

- **multiclass**：每个样本**恰好属于一个类**；**[[多标签分类]] multilabel**：一个样本可同时属于**多个类**。例：文章分入 tech / entertainment / finance / politics 四主题，一篇可同时属于 tech 与 finance（p58）。
- **两种实现路径**（p58）：
  1. 仿多类处理，标签改为非互斥向量：4 类时 entertainment 为 `[0, 1, 0, 0]`，而 entertainment + finance 为 `[0, 1, 1, 0]`。
  2. 拆成一组[[二分类]]问题：4 个主题各训 1 个模型，各自输出「是否属于该主题」。

> [!warning] 作者观察：公司踩坑最多的任务类型（p58）
> multilabel 之所以最难，是因为**每个样本拥有的类别数可变**，带来两重麻烦：① **标注分歧加剧**（label multiplicity，见第 4 章）——同一文章甲标 2 类、乙标 1 类，冲突难裁决；② **从原始概率抽取预测无确定规则**：四主题模型输出 `[0.45, 0.2, 0.02, 0.33]` 时，multiclass 直接取最大 **0.45**；multilabel 因不知该样本有几个标签，可能取 2 个（`0.45` 与 `0.33`）也可能取 3 个（`0.45`、`0.2`、`0.33`）。

##### Multiple ways to frame a problem（p59）

> [!note] 「预测用户下一个打开哪个 app」的两种框架对比（p59–p60）
> | 维度 | 朴素框架：[[多分类]]（p59，Figure 2-5） | 改进框架：[[回归任务]]（p59–p60，Figure 2-6） |
> |---|---|---|
> | 输入 | 用户特征 + 环境特征（人口统计信息、时间、位置、之前使用的 app） | 用户特征 + 环境特征 + **该 app 的特征** |
> | 输出 | 手机上**所有 app** 的概率分布（设候选 app 数为 $N$，输出长度为 $N$ 的向量） | **单个 0–1 值**，表示给定上下文下用户打开该 app 的可能性 |
> | 给定用户与时刻的预测次数 | **1 次**（产出 $N$ 维向量） | **$N$ 次**（每个 app 一次，每次是一个数） |
> | 新增 app 的代价 | 可能**从头重训模型**，至少重训所有参数量依赖 $N$ 的组件 | 只需把新 app 的特征作为**新输入**，**无需重训模型或其部分组件** |

> [!info] 建议复习原书图表：第 59 页 - Figure 2-5（语料仅含图注，图未提取）
> 图注：*Given the problem of predicting the app a user will most likely open next, you can frame it as a classification problem. The input is the user's features and environment's features. The output is a distribution over all apps on the phone.* 核心结论：把候选集写进输出维度会让模型参数与 $N$ 绑定，**每次增删 app 都动摇模型结构**，是扩展性差的框架。

> [!info] 建议复习原书图表：第 60 页 - Figure 2-6（语料仅含图注，图未提取）
> 图注：*Given the problem of predicting the app a user will most likely open next, you can frame it as a regression problem. The input is the user's features, environment's features, and an app's features. The output is a single value between 0 and 1 denoting how likely the user will be to open the app given the context.* 核心结论：**把候选 app 从输出移到输入**，输出退化为与 $N$ 无关的 0–1 打分，新增候选无需重训，是更可扩展的[[问题框架]]。

> [!warning] 易混点（p56 vs p59–p60）
> 第 56 页把「输出 0–1 + 阈值 0.5 判 SPAM」称作把分类转成回归；第 59 页又把「每 app 输出一个 0–1 打开概率」称作回归框架。二者叫法一致，但复习重点不是名称，而是**输出维度是否随候选集 $N$ 增长**——这决定新增候选时是否要重训。

#### Objective Functions（p60）

- **定义**：模型学习需要 objective function 引导；又称 **loss function**，因为学习目标通常是**最小化（或优化）错误预测带来的损失**（p60）。
- 监督式学习中，loss 由**模型输出**与 **ground truth labels** 比较得出，如 **RMSE（root mean squared error）**、**cross entropy**（p60）。
- **四主题文章交叉熵实例**（p60–p61）：某文章真实标签 `[0, 0, 0, 1]`（politics），模型输出原始概率分布 `[0.45, 0.2, 0.02, 0.33]`；其 cross entropy loss 即 `[0.45, 0.2, 0.02, 0.33]` 相对 `[0, 0, 0, 1]` 的交叉熵：

```python
import numpy as np
def cross_entropy(p, q):
    return -sum([p[i] * np.log(q[i]) for i in range(len(p))])

p = [0, 0, 0, 1]
q = [0.45, 0.2, 0.02, 0.33]
cross_entropy(p, q)
```

> [!warning] 代码缩进与原书约定（p61）
> 语料从 PDF 提取时丢失了 `return` 行缩进，上面按 Python 语法还原为 4 空格缩进，逻辑与原文一致。代码中 `p` 是 ground truth `[0,0,0,1]`、`q` 是模型预测 `[0.45,0.2,0.02,0.33]`，对应 $H(p,q)=-\sum_i p_i\log q_i$；原文**未给出计算结果数值**，不要自行补写。

> [!warning] 同名异义（p60 脚注 12）
> 本节数学意义的 **objective function（= loss function）**，与本章开头的 **business objectives / ML objectives** 是**不同层级的概念**：前者是训练时的可微/可优化数学函数，后者是系统与业务要达成的目标。复习时务必区分。

> [!note] 常用损失函数速查（p61）
> | 任务 | 常用 loss |
> |---|---|
> | Regression | **RMSE**、**MAE**（mean absolute error） |
> | Binary classification | **logistic loss**（又称 **log loss**） |
> | Multiclass classification | **cross entropy** |
>
> 作者说明：选 loss 通常「看起来直接」，**不是因为它简单**，而是设计有意义的损失函数需要代数知识，故多数 ML 工程师直接用上述通用损失（p61）。

##### Decoupling objectives（p61）

> [!note] 新闻流排序：从 3 个目标到 5 个目标（p61–p62）
> | 阶段 | 高层目标 | 具体 objectives |
> |---|---|---|
> | 初始 | 最大化用户 engagement | ① 过滤 spam ② 过滤 NSFW 内容 ③ 按 engagement（用户点击可能性）排序 |
> | 加入伦理约束后 | 最大化 engagement **同时**最小化极端观点与错误信息传播 | ① 过滤 spam ② 过滤 NSFW ③ 过滤 misinformation ④ 按 quality 排序 ⑤ 按 engagement 排序 |
>
> 动机：只优化 engagement 会让算法**偏好极端内容**，因为极端帖子互动更高（脚注 13：*SFist*, 2019-09-24 关于 Facebook 员工加薪算法偏爱愤怒帖；Kevin Roose, "The Making of a YouTube Radical", *NYT*, 2019-06-08）（p61）。新增冲突：一条帖子「很吸引人但质量可疑」到底该排高还是排低？脚注 14 为简化**假设我们已知如何度量帖子质量**（p62）。

> [!note] 多目标的两条技术路线（p62–p63）
> 设 `quality_loss` = 预测质量与真实质量之差，`engagement_loss` = 预测点击数与真实点击数之差（p62）。
>
> | 路线 | 做法 | 代价/收益 |
> |---|---|---|
> | **A. 合并损失，训一个模型** | $\text{loss} = \alpha\,\text{quality\_loss} + \beta\,\text{engagement\_loss}$；随机试 $\alpha,\beta$，或用 **[[帕累托优化]]**（Pareto optimization，脚注 15：Jin & Sendhoff, *IEEE TSMC-C* 38(3), 2008，"machine learning is inherently a multiobjective task"）系统调参 | **每次调 $\alpha,\beta$ 都必须重训模型**（如质量升、互动降时需降 $\alpha$ 升 $\beta$） |
> | **B. [[解耦目标]]，训两个模型** | `quality_model` 最小化 `quality_loss` 输出各帖预测质量；`engagement_model` 最小化 `engagement_loss` 输出各帖预测点击数；按 $\alpha\,\text{quality\_score} + \beta\,\text{engagement\_score}$ 组合打分排序 | **调 $\alpha,\beta$ 无需重训模型** |

- **通用建议**（p63）：多目标时**先解耦**，理由有二：① 调系统不必重训模型；② 维护节奏不同更易管理——**垃圾内容手法演化远快于公众对帖子质量的观感**，故 spam 过滤系统的更新频率必须远高于质量排序系统。

> [!tip] 复习抓手（p61–p63）
> 记住「把 $\alpha,\beta$ 从 loss 层挪到 score 层」这一招：同一组权重，放左边要重训、放右边不用重训；同时呼应[[可维护性]]里「不同组件不同维护频率」的要求。

### Mind Versus Data（p63）

> [!abstract] 争论的精确表述（p63–p64）
> 过去十年进展表明 ML 系统成功**很大程度上取决于训练数据**，因此多数公司把重心放在管理与改进数据而非改进算法（脚注 16：Anand Rajaraman, "More Data Usually Beats Better Algorithms", 2008-03-24）。所谓 mind 常伪装成 **inductive biases** 或**智能架构设计**，data 则常与 **computation** 打包（更多数据往往需要更多算力）；理论上可以兼得，但投入一边的时间会挤占另一边（脚注 17：Rich Sutton, "The Bitter Lesson", 2019-03-13）。**真正的争点不是「有限数据是否必要」，而是「有限数据是否充分」**——若是无穷数据，或许直接查表就能得答案；「海量」≠「无穷」（p64）。

> [!note] 两阵营人物、身份与主张对照（p63–p64，按原文核实）
> | 阵营 | 人物与身份 | 核心主张 / 原话与出处 |
> |---|---|---|
> | **Mind over data** | **Dr. Judea Pearl**，图灵奖得主，以**因果推断与贝叶斯网络**闻名 | 《The Book of Why》引言标题即「Mind over Data」，强调 **"Data is profoundly dumb."**；2020-09-27 推特（脚注 18）称 **3–5 年内** ML 将大变，继续跟随 data-centric 范式的人「会过时，甚至失业」（"outdated, if not jobless"） |
> | **Mind over data（温和版）** | **Prof. Christopher Manning**，Stanford Artificial Intelligence Laboratory 主任 | 巨大算力 + 海量数据 + 简单学习算法会造出**极差的学习器**；**结构（structure）**使系统能从**更少数据**中学到更多；见与 Yann LeCun 的 "Deep Learning and Innate Priors" 辩论（2018-02-02，脚注 19） |
> | **Data over mind** | **Prof. Richard Sutton**，University of Alberta 计算科学教授、DeepMind 杰出研究科学家 | "The Bitter Lesson"（2019-03-13，脚注 20）：**70 年 AI 研究最大的教训是，利用算力的通用方法最终最有效，且领先幅度很大**；研究者为短期收益借用人类的领域知识，但长期唯一重要的是利用算力 |
> | **Data over mind** | **Peter Norvig**，Google 搜索质量总监 | **"We don't have better algorithms. We just have more data."**（脚注 21：Alon Halevy, Peter Norvig, Fernando Pereira, "The Unreasonable Effectiveness of Data", *IEEE Computer Society*, 2009-03/04） |
> | **Data 是地基** | **Dr. Monica Rogati**，Jawbone 前数据 VP | 数据位于数据科学层级的**最底层**，要先建数据的**质量与数量**；**"Without data, there's no data science."**（"The AI Hierarchy of Needs", 2017-06-12，脚注 22） |

> [!info] 建议复习原书图表：第 65 页 - Figure 2-7（语料仅含图注，图未提取）
> 图注：*The data science hierarchy of needs. Source: Adapted from an image by Monica Rogati*。核心结论：**数据是数据科学（含 ML）的需求金字塔地基**——想用数据科学改善产品或流程，必须先解决数据的质与量；没有数据就没有数据科学（p64）。

> [!note] 语言模型数据集规模跃迁（p65–p66，原文数字核实）
> | 时间 | 数据集/模型 | 规模 |
> |---|---|---|
> | **2013** | One Billion Word Benchmark for Language Modeling（脚注 23：Chelba 等, arXiv, 2013-12-11） | **0.8 billion tokens** |
> | **6 年后（2019）** | OpenAI **GPT-2** | **10 billion tokens** |
> | **又 1 年后（2020）** | **GPT-3** | **500 billion tokens** |

> [!info] 建议复习原书图表：第 66 页 - Figure 2-8（语料仅含图注，图未提取）
> 图注：*The size of the datasets (log scale) used for language models over time*。核心结论：**语言模型训练数据量在对数坐标上数量级式增长**（0.8B → 10B → 500B tokens），与「模型越大、用数据越多」的产业趋势一致（p65–p66）。

> [!warning] 两处易误记点（p65–p66）
> ① 2013 年的基准名称叫 **One Billion Word Benchmark**，但语料明确写其含 **0.8 billion tokens**——不要按名字记成 10 亿 tokens。② **更多数据不总是更好**：低质量数据（**过时数据**、**标签错误的数据**）甚至可能**损害模型性能**（p66）。这正是第 3、4 章数据工程与标签质量的立论依据。

> [!abstract] 作者的落脚点（p66–p67）
> 无论哪一阵营最终被证明正确，**当下无人能否认数据的必要性**：研究与产业趋势都显示 ML 成功越来越依赖数据的质与量。AlexNet（Krizhevsky, Sutskever, Hinton, 2012）、BERT（Devlin 等, 2019）、GPT（OpenAI, 2019）等系统的成功（脚注 24）说明近十年 ML 进步依赖**大规模数据**；本书将用相当篇幅回答各类数据问题。

### Summary（p66）

1. 每个项目都要先回答**为什么做**，ML 项目不例外；全书假设**多数公司只在意能撬动业务指标的 ML 指标**，故业务目标必须先翻译成 ML 目标再指导建模（p66–p67）。
2. 好系统的具体需求因用例而异，本章聚焦四条最通用需求：**[[可靠性]]、[[可扩展性]]、[[可维护性]]、[[适应性]]**；满足它们的技术贯穿全书（p67）。
3. 构建 ML 系统**不是一次性任务，而是[[迭代过程]]**；满足上述需求的开发流程是循环式的（p67）。
4. 数据角色是哲学性讨论：**智能算法终将压倒海量数据**的观点仍有人相信，但 AlexNet / BERT / GPT 显示近十年进步靠的是大规模数据可得性；无论争论结果如何，**数据的重要性无可否认**（p67）。
5. 复杂 ML 系统由更简单的积木组成；下一章下钻到**数据工程基础（Data Engineering Fundamentals）**，把本章抽象挑战具体化（p67）。

> [!tip] 全章复习路线（p45–p67）
> 按「94%→94.2% 为什么不重要 → 四需求各举一个 ML 特有失效 → 广告 13 步与六阶段 → 银行路由三元组 → 房价/邮件互转与 $N$ 维 app 打分 → 交叉熵与 $\alpha,\beta$ 解耦 → Pearl vs Sutton/Norvig 与 0.8B/10B/500B」八组锚点自测，能完整复述即过关。

#### 复习检查清单

- [ ] 1. 数据科学家为何会把 accuracy 从 94% 提到 94.2%？为什么公司不为这类提升买单？短命 ML 项目是如何被砍掉的？（p46）
- [ ] 2. Milton Friedman 对企业目的的原话/论断是什么？业务目标「直接或间接增利」各举两个原文例子；立项时必须写清什么？（p46）
- [ ] 3. 电商推荐从 batch 改 online 的推理链条是什么？为何 CTR 预测与欺诈检测是 ML 最流行用例？Netflix 的 take-rate 如何定义，又与哪两个业务指标相关？（p47）
- [ ] 4. 为什么同一个个性化模型可能让用户花更多钱也可能花更少钱？遇到这种不确定性该用什么方法选模型？网络安全链路为何连严谨实验也难归因？（p47–p48）
- [ ] 5. Algorithmia 2020 调研中，成熟公司与起步公司在「30 天内部署」上的两个百分比各是多少？作者对 ML 回报的原话是什么？Google 的例子说明什么？（p48–p49）
- [ ] 6. [[可靠性]]的定义是什么？为什么 `model.predict()` 正确调用仍不等于系统可靠？「静默失败」的 Google Translate 例子说明了什么？（p49）
- [ ] 7. [[可扩展性]]的三种增长维度及各自原文数字是什么？正文与脚注 8 对 up-scaling / scaling out / scaling up 的术语差异是什么？Amazon Prime Day 停机损失是多少？（p50）
- [ ] 8. 为什么模型数从 1 个涨到 100 个时，[[制品管理]]必须自动化？作者亲历的 8,000 模型例子是什么？（p50–p51）
- [ ] 9. [[可维护性]]涉及哪三类角色？要做到可维护，对工具、文档、版本化、复现与协作各有什么具体要求？（p51）
- [ ] 10. [[适应性]]要求哪两种能力？它与[[可维护性]]为何紧密相连？对应的两个后续章节是什么？（p51–p52）
- [ ] 11. 默写广告展示预测的 13 步循环中三个折返点（99.99% NEGATIVE、两个月旧测试集、收入下降）分别暴露什么问题？六阶段[[迭代过程]]的名称与各自对应章节是什么？（p52–p55）
- [ ] 12. 银行客服案例中「业务问题 ≠ ML 问题」的理由是什么？ML 问题的三要素是什么？四部门路由被框成什么任务，其 input / output / objective 各是什么？（p55）
- [ ] 13. 分类与回归如何互相转化（房价分桶区间、邮件 0–1 与阈值 0.5）？高基数分类「每类至少 100 样本」的经验法则如何推出 1,000 类至少 100,000 样本？层次分类的商品例子是什么？（p56–p58）
- [ ] 14. multiclass 与 multilabel 的区别是什么？两种 multilabel 做法与 `[0,1,1,0]` 向量表示是什么？为什么 `[0.45, 0.2, 0.02, 0.33]` 在 multilabel 下难抽取预测？（p58）
- [ ] 15. 「预测下一个 app」的两种[[问题框架]]在输入、输出、预测次数与新增 app 代价上有何差异？为什么把 app 从输出移到输入就能免于重训？（p59–p60）
- [ ] 16. [[目标函数]]与 business/ML objectives 为何不是一回事？默写交叉熵代码与其 `p` / `q` 含义；回归、二分类、多分类各常用什么 loss？（p60–p61）
- [ ] 17. 新闻流排序的 3 个初始目标与 5 个新目标分别是什么？合并损失 $\alpha\,\text{quality\_loss}+\beta\,\text{engagement\_loss}$ 与训练两个模型再按 $\alpha\,\text{quality\_score}+\beta\,\text{engagement\_score}$ 排序相比，差在哪？解耦的两条通用理由是什么？（p61–p63）
- [ ] 18. [[Mind Versus Data]] 争论的精确焦点是什么（necessary vs sufficient）？Pearl、Manning、Sutton、Norvig、Rogati 各持什么主张？0.8B / 10B / 500B tokens 分别对应哪个模型，为什么「更多数据未必更好」？（p63–p67）

## 第 3 章 Data Engineering Fundamentals（p69）

> [!abstract] 全章主线（p69–p70）
> 本章沿「[[数据源]] → 数据格式 → 数据模型 → 存储引擎与处理 → [[数据流模式]] → 批/流处理」逐级展开：格式决定读写效率，模型决定「谁承担结构假设」，存储引擎按负载分为[[OLTP]]与[[OLAP]]，跨进程传递则有数据库、服务、实时传输三种模式，由此引出历史数据的批处理与流式数据的流处理（对应 static/dynamic features）。作者推荐进一步阅读 Martin Kleppmann《Designing Data-Intensive Applications》（O'Reilly, 2017）（p70）。

> [!warning] 页码口径（第 3、4 章通用）
> 正文脚注与交叉引用中的「see page 78 / page 57 / page 114」用的是**原书印刷页码**，与 PDF 物理页码相差 **+20**（第 3 章书页 49 = PDF p69，第 4 章书页 81 = PDF p101）。本笔记标题与正文一律标 **PDF 物理页码 pXX**；例如原文「page 78」= PDF p98、「page 57」= PDF p77、「page 114」= PDF p134。

> [!warning] 图表呈现说明
> 语料仅含 Figure 3-X / 4-X 的**图注与相邻正文**，不含图像本身；下文 `[!info]` 中「建议复习原书图表」的核心结论只依据图注与正文提炼，不臆测画面细节。

### Data Sources（p70）

> [!note] 五类数据源对照（p70–p72）
> | 数据源 | 具体内容 | 格式/质量风险 | 处理时效与成本 |
> |---|---|---|---|
> | User input data | 用户显式输入的文本、图像、视频、上传文件 | 「只要有可能输错，用户一定会输错」：文本过长/过短、该填数值却填文本、上传错格式 | 需要重度校验与处理；用户期待即时返回，要求快速处理 |
> | System-generated data（日志与系统输出） | 内存占用、实例数、被调用服务、所用包、批处理/训练作业结果、模型预测 | 系统生成，比用户输入更不易格式错乱 | 多数可按小时/天周期性处理；但异常需尽快检测通知（脚注 1：「interesting」在生产中通常指崩溃或云账单暴涨） |
> | 用户行为数据（系统记录） | 点击、选择建议、滚动、缩放、忽略弹窗、在某页面停留异常久 | 虽由系统生成，**仍属用户数据**，可能受隐私法规约束（脚注 3：浏览与购买行为「极其个人」） | 随日志体量增长带来噪声与存储问题 |
> | Internal databases | 库存、客户关系、用户等企业应用资产 | 结构化程度高 | Amazon 搜索「frozen」需先判意图（冷冻食品 vs Disney 的 *Frozen* 系列），再查内部库存后排序展示（p72） |
> | Third-party data | 第一方（自家收集）、第二方（他家对其客户收集后提供给你，通常付费）、第三方（非其直接客户的公众数据） | 依赖广告 ID 汇总跨应用活动 | 2021 年初 Apple 将 IDFA 改为 opt-in，iPhone 第三方数据骤减；广告业转向 CAID 设备指纹等 workaround（脚注 4、5，p72） |

> [!note] 第三方数据的粒度与用途（p72）
> 可购买社交媒体活动、购买历史、网页浏览习惯、租车记录、乃至按人群细分的政治倾向，细到「men, age 25–34, working in tech, living in the Bay Area」；由此推断「喜欢品牌 A 的人也喜欢品牌 B」，服务于推荐系统。第三方数据通常由供应商清洗加工后出售。IDFA（iOS Identifier for Advertisers）与 AAID（Android Advertising ID）曾作为跨 app/网站/签到服务的唯一标识；中国广告协会（China Advertising Association）投资的 CAID 设备指纹系统被 TikTok、Tencent 等用于继续追踪 iPhone 用户（脚注 5）。

> [!warning] 「记日志越多越好」的两个反噬（p71）
> ML 系统调试困难，常见做法是「能记的全记」，导致：① 信号淹没在噪声里，不知道去哪查（Logstash、Datadog、Logz.io 等日志分析服务，以及用 ML 处理海量日志）；② 日志量暴涨。对策是只保留当前调试仍有用的日志并及时丢弃，低频访问数据放低访问层级存储——截至 2021 年 11 月，AWS S3 Standard（毫秒级访问）每 GB 价格约为 S3 Glacier（1 分钟至 12 小时取回）的 **5 倍**（脚注 2）。

> [!tip] 复习抓手
> 按「谁产生、谁负责校验、时效要求、是否受隐私约束」四维区分数据源；尤其记住**系统记录的用户行为仍算用户数据**，以及**用户输入要即时、日志可延迟但要能快速告警**这组对比。

### Data Formats（p73）

- **数据序列化（data serialization）**：把数据结构或对象状态转换为可存储/传输并可后续重建的格式（p73）。
- 选型前要回答的三个具体问题（p73）：① 多模态样本（同时含图像与文本）如何存？② 存哪里既便宜又快？③ 复杂模型如何存才能在**不同硬件**上正确加载运行？
- **访问模式（access pattern）**：系统或程序读写数据的模式（脚注 6），是格式选择的核心依据。

> [!note] Table 3-1. Common data formats and where they are used（p73，照录）
> | Format | Binary/Text | Human-readable | Example use cases |
> |---|---|---|---|
> | JSON | Text | Yes | Everywhere |
> | CSV | Text | Yes | Everywhere |
> | Parquet | Binary | No | Hadoop, Amazon Redshift |
> | Avro | Binary primary | No | Hadoop |
> | Protobuf | Binary primary | No | Google, TensorFlow (TFRecord) |
> | Pickle | Binary | No | Python, PyTorch serialization |
>
> 更全清单参见 Wikipedia「Comparison of Data-Serialization Formats」。

#### JSON（p74）

- JSON = JavaScript Object Notation；虽源于 JavaScript 但**语言无关**，几乎所有现代语言可生成/解析；human-readable；键值对范式简单强大，可表达不同结构化程度的数据（p74）。

```json
{
  "firstName": "Boatie",
  "lastName": "McBoatFace",
  "isVibing": true,
  "age": 12,
  "address": {
    "streetAddress": "12 Ocean Drive",
    "city": "Port Royal",
    "postalCode": "10021-3100"
  }
}
```

同一份数据也可以存成非结构化文本块（p74）：

```json
{
  "text": "Boatie McBoatFace, aged 12, is vibing, at 12 Ocean Drive, Port Royal, 10021-3100"
}
```

> [!warning] JSON 的两大代价（p74）
> ① 一旦把 JSON 文件提交到某个 schema，**事后回溯修改 schema 极其痛苦**；② JSON 是文本文件，占空间大（见「Text Versus Binary Format」）。

#### Row-Major Versus Column-Major Format（p74）

- 两种代表范式：**CSV 是行式（row-major）**——同一行相邻元素在内存中相邻；**Parquet 是列式（column-major / [[列式存储]]）**——同一列相邻元素相邻（p74）。现代计算机处理顺序数据比非顺序数据更高效，因此行式按行访问快、列式按列访问快。
- 具体算例（p75）：1,000 个样本 × 10 个特征时，行式适合「取今天收集的所有样本」，列式适合「取所有样本的时间戳」。网约车交易表有 1,000 个特征但只想要 4 个（time、location、distance、price）：列式直接读这 4 列；行式若不知行长度只能读完所有列再过滤，即便知道行长度也要在内存中跳跃，无法利用缓存。
- **写性能**：行式写更快——不断追加单条新样本时，直接往已按行组织的文件尾写即可。结论：**大量写 → 行式；大量基于列的读 → 列式**（p75）。

> [!note] 行式 vs 列式对比（p74–p75）
> | 维度 | 行式（CSV） | 列式（Parquet） |
> |---|---|---|
> | 内存布局 | 同一行相邻元素相邻 | 同一列相邻元素相邻 |
> | 按行取全部样本 | 快（顺序读） | 需跨列拼接 |
> | 只取少数特征列（如 1000 列取 4 列） | 慢（读全列或内存跳跃、缓存失效） | 快（直接读目标列） |
> | 逐条追加写入 | 快 | 慢 |
> | 典型场景 | 事务处理、逐条事件写入 | 分析查询、特征列子集扫描 |

> [!info] 建议复习原书图表：第 75 页 - Figure 3-1 Row-major versus column-major formats
> 核心结论：同样是 1,000 样本 × 10 特征的表格，行式与列式在内存中的连续方向不同，决定了「按样本读」与「按特征读」谁占顺序访问优势。

> [!note] NumPy Versus pandas（p76，脚注 7：Just pandas Things）
> **pandas 是围绕列式构建的**——DataFrame 概念取自 R 的 Data Frame，以列为主序；NumPy 的 `ndarray` 创建时**默认行主序**且可指定 order。从 NumPy 转来的人常把 DataFrame 当 `ndarray` 按行访问，因而觉得 DataFrame 慢。

> [!info] 建议复习原书图表：第 76 页 - Figure 3-2
> 核心结论：同一个 DataFrame **按列迭代 0.07 秒，按行迭代 2.41 秒**（约 34 倍）；把它转成 NumPy `ndarray` 后按行访问显著变快——印证 pandas 的列式本质。

> [!warning] CSV 的争议（p77）
> 早期审稿人指出 CSV 是「糟糕的数据格式」：对非文本字符序列化很差，例如浮点 `0.12345678901232323` 写入 CSV 时可能被任意舍入成 `"0.12345678901"`（Stack Overflow、Microsoft Community 均有抱怨），Hacker News 上亦有激烈反对。作者以 CSV 为例仅因其普及且广为人知，并非背书。

#### Text Versus Binary Format（p77）

- 文本文件（CSV、JSON）是纯文本、通常 human-readable；二进制文件是所有非文本文件的统称，只含 0/1 字节，程序必须**确切知道字节布局**才能解读；文本编辑器打开二进制文件只会看到十六进制数字块（p77）。
- 体积算例（p77）：存数字 `1000000`，文本需 7 个字符 × 1 byte = **7 bytes**；二进制按 `int32` 存只需 **32 bits = 4 bytes**。
- 实测（p77–p78）：`interviews.csv` 共 **17,654 行 × 10 列**，CSV 格式 **14 MB**，转 Parquet 后 **6 MB**。
- AWS 建议用 Parquet（脚注 8，2019-12-03）：「Parquet 格式在 Amazon S3 中卸载速度**最高快 2 倍**、存储占用**最高减少 6 倍**（相比文本格式）」。

> [!info] 建议复习原书图表：第 78 页 - Figure 3-3
> 核心结论：同一份 17,654 行 × 10 列的访谈数据，CSV 为 14 MB、Parquet 仅 6 MB；二进制列式格式在体积与卸载吞吐上有数量级优势。

> [!tip] 格式选型速记
> 人眼可读与调试便利 → JSON/CSV；大规模列扫描与存储效率 → Parquet/Avro/Protobuf；Python/PyTorch 对象直存 → Pickle。列式 + 二进制是分析型 ML 数据栈的默认组合。

### Data Models（p78）

- **数据模型描述数据如何被表示**（p78）。同一辆真实世界的车可建模为 `(make, model, year, color, price)`，也可建模为 `(owner, license plate, history of registered addresses)`；前者方便购车者，后者方便警察追查罪犯（p79）。**选模型不仅影响系统怎么建，还决定系统能解决什么问题**。
- 本节讨论看似对立、实则正在融合的两类模型：[[关系模型]]与 [[NoSQL]]（p79）。

> [!abstract] 数据模型对比主线（p79–p86）
> 关系模型强在规范化、少冗余、统一查询语言 SQL；文档模型强在局部性与灵活 schema；图模型强在多跳关系遍历。结构化 vs 非结构化的实质不是「表 vs 文档」，而是**由写代码的人还是读代码的人承担结构假设**（p100）。

#### Relational Model（p79）

- Edgar F. Codd 于 **1970** 年提出（"A Relational Model of Data for Large Shared Data Banks", *CACM* 13(6): 377–87，脚注 9）。数据组织为 **relations**，每个 relation 是 **tuples 的集合**；表是 relation 的可视表示，行对应 tuple（脚注 10：并非所有表都是真正的 relation）。**关系无序**：打乱行序或列序仍是同一关系。关系型数据常以 CSV 或 Parquet 存储（p79）。

> [!info] 建议复习原书图表：第 79 页 - Figure 3-4
> 核心结论：在关系中**行序与列序都不重要**——relation 是元组集合而非有序数组，这是与数组/表直觉的关键差别。

- **规范化（normalization）**：遵循 1NF、2NF 等范式以减少冗余、提升数据完整性（p79）。原 `Book` 关系（Table 3-2，p79–p80）有 5 行：

> [!note] Table 3-2. Initial Book relation（p79–p80，照录）
> | Title | Author | Format | Publisher | Country | Price |
> |---|---|---|---|---|---|
> | Harry Potter | J.K. Rowling | Paperback | Banana Press | UK | $20 |
> | Harry Potter | J.K. Rowling | E-book | Banana Press | UK | $10 |
> | Sherlock Holmes | Conan Doyle | Paperback | Guava Press | US | $30 |
> | The Hobbit | J.R.R. Tolkien | Paperback | Banana Press | UK | $30 |
> | Sherlock Holmes | Conan Doyle | Paperback | Guava Press | US | $15 |

- 若出版社改名（「Banana Press」→「Pineapple Press」）或国家变更，需更新第 1、2、4 行。拆分出 `Publisher` 后（Tables 3-3、3-4），只需改 Publisher 一处；还便于统一拼写与多语言翻译。代价是数据分散到多个关系，**大表 join 代价高**（脚注 11：还可继续把 Format 单独拆表）。

> [!note] Table 3-3. Updated Book relation（p80，照录）
> | Title | Author | Format | Publisher ID | Price |
> |---|---|---|---|---|
> | Harry Potter | J.K. Rowling | Paperback | 1 | $20 |
> | Harry Potter | J.K. Rowling | E-book | 1 | $10 |
> | Sherlock Holmes | Conan Doyle | Paperback | 2 | $30 |
> | The Hobbit | J.R.R. Tolkien | Paperback | 1 | $30 |
> | Sherlock Holmes | Conan Doyle | Paperback | 2 | $15 |

> [!note] Table 3-4. Publisher relation（p80，照录）
> | Publisher ID | Publisher | Country |
> |---|---|---|
> | 1 | Banana Press | UK |
> | 2 | Guava Press | US |

- **SQL 与声明式**：SQL 是关系数据库最流行的查询语言，但已偏离原始关系模型——**SQL 表可以有重复行，真正的 relation 不能**，这一微妙差异被大多数人忽略（p80–p81）。
  - **声明式（declarative）vs 命令式（imperative）**：Python 命令式给出「怎么做」的步骤；SQL 声明式只给出「要什么」（表、条件、join/sort/group/aggregate），由数据库决定如何拆解、用什么方法、按什么顺序执行（p81）。
  - 加上某些特性后 SQL 可图灵完备，但实践中复杂查询难以编写/执行。脚注 12（Postgres 原论文合著者 Greg Kemnitz）曾写 **700 行** SQL、join/lookup **27 张表**、附约 **1,000 行注释**，花 **3 天**编写调试调优。
  - **[[查询优化器]]**负责枚举执行方式并找最快方案（Ioannidis, *ACM CSUR* 28(1):121–123, 1996，脚注 13；亦可用 ML 改进，如 Neo: A Learned Query Optimizer, arXiv:1904.03711, 2019，脚注 14）；优化器难做，但**只需做一次，所有应用共享**。规范化使数据分散，加剧 join 与优化难度。

> [!note] From Declarative Data Systems to Declarative ML Systems（p82，脚注 15）
> **声明式 ML**：用户只声明特征 schema 与任务，系统自动选最佳模型，无需手写构建/训练/调参代码。代表框架：Uber 的 **Ludwig**（可在 schema 与输出之上指定全连接层数、隐单元数）与 **H2O AutoML**（连模型结构与超参都不用指定，自动试验多个架构选最优）。原文示例：

```python
# Identify predictors and response
x = train.columns
y = "response"
x.remove(y)
# For binary classification, response should be a factor
train[y] = train[y].asfactor()
test[y] = test[y].asfactor()
# Run AutoML for 20 base models
aml = H2OAutoML(max_models=20, seed=1)
aml.train(x=x, y=y, training_frame=train)
# Show the best-performing models on the AutoML Leaderboard
lb = aml.leaderboard
# Get the best-performing model
aml.leader
```

> [!warning] 声明式 ML 没解决生产的难点（p82）
> 模型开发正日趋商品化，真正难的是 [[特征工程]]、数据处理、模型评估、[[数据分布偏移]]检测、[[持续学习]]等；声明式 ML 恰恰把这些留在了用户手里。

#### NoSQL（p83）

- 关系模型要求严格 schema，schema 管理痛苦：Couchbase 2014 调研中，**对 schema 管理的挫败感是采用其非关系数据库的头号原因**（脚注 16）。NoSQL 最初是 meetup 话题标签，后被重解释为 **Not Only SQL**，因许多 NoSQL 系统也支持关系模型（脚注 17，Kleppmann）。两大非关系模型：**文档模型**（数据以自包含文档出现、文档间关系稀少）与**图模型**（数据项间关系普遍且重要）（p83）。

> [!note] Document model（文档模型，p83–p85）
> - 文档 = 单个连续字符串，编码为 JSON、XML 或二进制 **BSON（Binary JSON）**；同一文档库假设全部文档同编码；每文档有唯一 key 用于检索。
> - 文档集合 ≈ 表，文档 ≈ 行，但**同一集合中不同文档可有完全不同 schema**。
> - 常被称为「schemaless」，这是**误导性**说法：读取文档的应用通常仍假定某种结构，文档库只是把「假定结构」的责任**从写数据的应用转移到读数据的应用**（p84）。
> - 优点：**局部性更好**——一本书的信息（含出版社、格式）都在一个文档里，无需像关系模型那样查 Book + Publisher(+Format) 多表。
> - 缺点：跨文档 join 更难更低效——找「价格低于 $25 的所有书」需读取所有文档、提取价格、比较、返回。
> - 融合趋势：PostgreSQL 与 MySQL 等数据库同时支持关系与文档两种模型（p85）。

> [!note] Examples 3-1 / 3-2 / 3-3（p84，照录）
> `harry_potter.json`：
```json
{
  "Title": "Harry Potter",
  "Author": "J .K. Rowling",
  "Publisher": "Banana Press",
  "Country": "UK",
  "Sold as": [
    {"Format": "Paperback", "Price": "$20"},
    {"Format": "E-book", "Price": "$10"}
  ]
}
```
> `sherlock_holmes.json`：
```json
{
  "Title": "Sherlock Holmes",
  "Author": "Conan Doyle",
  "Publisher": "Guava Press",
  "Country": "US",
  "Sold as": [
    {"Format": "Paperback", "Price": "$30"},
    {"Format": "E-book", "Price": "$15"}
  ]
}
```
> `the_hobbit.json`：
```json
{
  "Title": "The Hobbit",
  "Author": "J.R.R. Tolkien",
  "Publisher": "Banana Press",
  "Country": "UK",
  "Sold as": [
    {"Format": "Paperback", "Price": "$30"},
  ]
}
```

> [!warning] 原文示例的两处笔误/不一致（p80、p84）
> ① `the_hobbit.json` 的 `"Sold as"` 数组末尾多一个**尾逗号**（`{"Format": "Paperback", "Price": "$30"},`），并非合法 JSON；`harry_potter.json` 中 `"J .K. Rowling"` 在 J 与 .K. 间多空格（Table 3-3 为 `J.K. Rowling`）。② Table 3-2 / Table 3-3 末行 Sherlock Holmes 的第二个格式写成 `Paperback`、价格 `$15`，而 Example 3-2 中对应的是 `E-book`、`$15`。照录原样并在此标注，不要自行「圆」成一致。

> [!note] Graph model（图模型，p85–p86）
> 图由**节点（nodes）与边（edges）**组成，边显式表示节点间关系；文档库重「文档内容」，[[图数据库]]重「数据项之间的关系」。因关系被显式建模，按关系检索更快。图 3-5 的简单社交网络中节点可为 person、city、country、company 等类型：查「所有出生在美国的人」可从 `USA` 节点出发，沿 `within` 与 `born_in` 边遍历找到所有 `person` 节点；而**跳数未知**——Zhenzhong Xu 到 USA 要 **3 跳**，Chloe He 到 USA 只要 **2 跳**——用 SQL 或文档库都难以写出等价查询。原文结论：很多在一个模型里容易的查询在另一模型里很难，**选对数据模型能极大省力**（p86）。

> [!info] 建议复习原书图表：第 85 页 - Figure 3-5 An example of a simple graph database
> 核心结论：关系被显式存为边后，可变跳数的多跳遍历（从 USA 沿 within / born_in 找到所有 person）才可行；这是图模型相对关系/文档模型的不可替代优势。

> [!warning] 「schemaless = 无需结构」是误区（p84、p100）
> 结构化数据由**写数据**的代码假定结构，非结构化数据由**读数据**的代码假定结构。责任转移了，没有消失；读取端迟早要处理脏数据与字段变化。

#### Structured Versus Unstructured Data（p86）

> [!note] Table 3-5. The key differences between structured and unstructured data（p87，照录）
> | Structured data | Unstructured data |
> |---|---|
> | Schema clearly defined | Data doesn't have to follow a schema |
> | Easy to search and analyze | Fast arrival |
> | Can only handle data with a specific schema | Can handle data from any source |
> | Schema changes will cause a lot of troubles | No need to worry about schema changes (yet), as the worry is shifted to the downstream applications that use this data |
> | Stored in data warehouses | Stored in data lakes |

- **结构化数据**：遵循预定义数据模型/schema。例子：`name` 为至多 50 字符的字符串，`age` 为范围 0–200 的 8-bit 整数；求平均年龄只需取出所有 age 求均值（p86）。
- **schema 变更的真实事故**（p86，脚注 18）：以前不存用户邮箱、现在要存，需回填历史用户；某同事遇到的怪 bug 是 schema 把 **null 年龄全部替换成 0**，导致 ML 模型认为这些交易由 **0 岁的人**完成（将 null 年龄替换为 **–1** 才解决该具体问题）。
- **非结构化数据**：不受预定义 schema 约束，通常是文本，也可以是数字、日期、图像、音频（如模型生成的日志文件）。可以有内在模式但**不保证**所有行都遵守，例如：
```
Lisa, 43
Jack, 23
Huyen, 59
```
- **存储库区分**：[[数据仓库]]（data warehouse）存结构化、已加工就绪的数据；[[数据湖]]（data lake）存非结构化、通常是加工前的原始数据。非结构化存储允许把任意类型/格式数据统一转成 bytestrings 存在一起（p87）。

> [!tip] 与 Summary（p100）呼应
> 结构化 vs 非结构化的分界是**流动的（quite fluid）**，真正的判据只有一条：**谁必须假定数据的结构**——写端（结构化）还是读端（非结构化）。

### Data Storage Engines and Processing（p87）

- **存储引擎（storage engines）又称数据库（databases）**：是数据「如何在机器上存储与检索」的**实现**；而格式与模型只是用户存/取数据的**接口**（p87）。
- 数据库针对两类负载优化：**transactional processing** 与 **analytical processing**；随后介绍 [[ETL]]（p87）。

#### Transactional and Analytical Processing（p87）

- 数字世界的 transaction 指任何动作：发推、叫车、上传模型、看 YouTube 视频；插入即生成，偶尔更新或删除 → **[[OLTP]]（online transaction processing）**。因涉及用户，要求**低延迟**与**高可用性**（处理不了则交易不通过）（p87–p88，脚注 19 致谢 Kleppmann *DDIA*）。

> [!note] ACID 四项保证与原文例子（p88）
> | 特性 | 定义 | 原文例子 |
> |---|---|---|
> | Atomicity 原子性 | 事务所有步骤作为一个组全部成功；任一步失败则全部失败 | 用户支付失败，就不应再给其分配司机 |
> | Consistency 一致性 | 所有事务必须遵循预定义规则 | 交易必须由有效用户发起 |
> | Isolation 隔离性 | 并发事务如同彼此隔离，两用户访问同一数据不会同时改动它 | 两个用户不会同时订到同一位司机 |
> | Durability 持久性 | 一旦提交，即使系统故障仍保持已提交 | 叫车后手机没电，车仍会来 |
>
> 但事务数据库**不一定必须 ACID**；Kleppmann 称不满足 ACID 的系统为 **BASE = Basically Available, Soft state, Eventual consistency**，「定义甚至比 ACID 更模糊」（脚注 20，p88）。

- 事务按单元单独处理 → 事务库常为**行式**；对「What's the average price for all the rides in September in San Francisco?」这类需跨多行聚合列的分析问题效率低下 → **[[OLAP]]（online analytical processing）**分析库擅长从不同视角看数据（p89）。

> [!note] 为什么 OLTP / OLAP 术语「已过时」——三条理由（p89–p90）
> 1. **技术限制正在消失**：过去因技术做不到而拆分事务库与分析库，现在 CockroachDB（事务库可处理分析查询）、Apache Iceberg 与 DuckDB（分析库可处理事务查询）打破界限。
> 2. **存储与处理解耦（[[存算分离]]）**：传统 OLTP/OLAP 中存储与计算紧耦合，同一份数据可能存多份、用多引擎。新范式由 Google BigQuery、Snowflake、IBM、Teradata 采用（脚注 21）：数据存同一处，上层处理层针对不同查询优化。
> 3. **「online」语义过载**：从「连着互联网」→「在生产环境」→ 数据可用速度上的 **online / nearline / offline**（Wikipedia nearline，脚注 22）：online = 立即可用于 I/O；nearline = 非立即可用但无需人工干预即可迅速上线；offline = 需人工干预才能变为 online。

> [!info] 建议复习原书图表：第 89 页 - Figure 3-6
> 核心结论：按 Google Trends（截至 2021 年），OLAP 与 OLTP 搜索热度下滑，作者据此论证这两个标签已过时，三大原因是能力融合、存算分离与「online」一词歧义。

> [!tip] 选型映射
> 行式 + ACID/低延迟 → 事务库；列式 + 跨行聚合 → 分析库；不确定时留意「存算分离 + 一份数据多引擎」的现代数据栈趋势。

#### ETL: Extract, Transform, and Load（p90）

- **[[ETL]] = Extract, Transform, Load**，早期关系模型下数据多为结构化：从各源抽取后先转成目标格式，再加载进数据库/数据仓库；泛指把数据处理、聚合成所需形状与格式的过程（p90）。

> [!note] ETL 三步的具体操作（p90–p91）
> 1. **Extract（抽取）**：从所有数据源取所需数据；其中部分会损坏或格式错误 → **校验并拒绝**不合要求的数据，必要时通知数据源；作为第一步，做好可为下游省大量时间。
> 2. **Transform（转换）**：核心重头戏。多源 join 与清洗；**标准化取值范围**（例：一处用 `"Male"/"Female"`，另一处用 `"M"/"F"` 或 `"1"/"2"`）；转置、去重、排序、聚合、派生新特征、再次校验。
> 3. **Load（加载）**：决定**如何以及多久一次**把转换后的数据载入目标目的地（文件、数据库、数据仓库）。

> [!info] 建议复习原书图表：第 91 页 - Figure 3-7 An overview of the ETL process
> 核心结论：ETL 是「抽取时校验拒绝 → 转换时标准化与派生 → 按策略加载」的有序流水线，是许多组织数据层的底层结构。

- **ELT（extract, load, transform）**（p91）：互联网与硬件普及后数据量暴涨、源与 schema 演化，一些公司改为「先全量进 [[数据湖]]、应用需要时自己取原始数据处理」，以规避 schema 变更，且**到达快**（存储前几乎无需处理）。但随着数据增长，在海量原始数据里检索所需数据变得低效；脚注 23 特别说明：**初稿曾把「成本」列为不该存所有数据的理由，但如今存储极便宜，成本几乎不再是问题**。同时云上基础设施标准化使预定义 schema 重新可行。
- **融合方案**：厂商提供结合数据湖灵活性与数据仓库管理能力的 **data lakehouse（数据湖屋）**，如 **Databricks** 与 **Snowflake**（p92）。

> [!warning] ELT 没有消灭 schema 责任
> 它只把 schema 假设从写入端推迟到读取端（下游应用）；当原始数据规模很大时，反复扫描解析反而低效——这正是 lakehouse 出现的动因。

### Modes of Dataflow（p92）

> [!abstract] 三种数据流模式（p92）
> 生产环境往往有多个**不共享内存**的进程，数据从一个进程传到另一个即形成 **dataflow**。三种主要模式：① 经[[数据库]]传递；② 经服务请求（REST / RPC 的 POST/GET）传递；③ 经实时传输（Apache Kafka、Amazon Kinesis）传递。

| 模式 | 机制 | 优点 | 主要限制 |
|---|---|---|---|
| 经数据库（p92） | A 写库、B 读库 | 最简单 | 双方须能访问同一库（跨公司不可行）；读写慢，不适合严格延迟要求（几乎所有面向消费者的应用） |
| 经服务（p93–p94） | request-driven，A 发请求、B 经网络返回 | 可跨公司、可独立开发/测试/维护（微服务） | 同步耦合：被调方宕机导致主调方反复重试至超时，响应丢失可能级联宕机 |
| 经实时传输（p94–p97） | 事件驱动的 broker / in-memory storage | 异步、低延迟、解耦生产者与消费者 | 需引入 broker 与保留策略，语义（pubsub/queue）需选型 |

#### Data Passing Through Databases（p92）

- process A 写入数据库，process B 直接读取（参见「Data Storage Engines and Processing」）。两条硬限制（p92）：① **要求两个进程能访问同一个数据库**——若分属不同公司往往不可行；② 必须读/写数据库，**数据库读写慢**，不适合延迟严格的应用（原文：almost all consumer-facing applications）。

#### Data Passing Through Services（p93）

- **request-driven（请求驱动）**：A 经网络发请求说明所需数据，B 经同一网络返回；**service** = 可远程访问的进程。紧耦合于 service-oriented architecture。两服务可属不同公司（例：证券交易所提供实时股价服务，投资公司请求股价预测未来股价），也可属同一应用的不同组件 → **microservice architecture**（微服务架构），各组件可独立开发、测试、维护（p93）。
- **网约车定价三服务示例**（p93–p94，Lyft 式，实际有数百服务，此处简化为 3 个）：
  | 服务 | 职责 |
  |---|---|
  | Driver management service | 预测给定区域**下一分钟**可用司机数 |
  | Ride management service | 预测给定区域**下一分钟**被请求的乘车数 |
  | Price optimization service | 预测每单最优价格：低到乘客愿意付，高到司机愿意接且公司盈利 |
  每次用户叫车，定价服务需向另两者请求供给（司机数）与需求（乘车数）预测（脚注 24：实践中常用缓存预测值，约每分钟才重新请求一次）。
- **REST vs RPC**（p94，脚注 25 Kleppmann、脚注 26 Tyson Trautmann）：
  - REST 为**网络上的请求**而设计；RPC 试图让「对远程网络服务的请求看起来像调用本机语言里的函数/方法」。
  - **REST 是公共 API 的主流风格；RPC 框架主要面向同一组织、通常同一数据中心内服务之间的请求**。
  - REST ≠ HTTP：**HTTP 只是 REST 的一种实现**。

> [!warning] 易混点
> 「RESTful」指符合 REST 架构风格的实现，不能直接等同于「用 HTTP」；RPC 也不等于性能一定更好，二者定位（公网 API vs 内网服务）不同。

#### Data Passing Through Real-Time Transport（p94）

- **动机三服务全互联**（p94–p95）：driver management 还需要 ride management 的乘车数以调度司机，并需要 price optimization 的溢价预测作为司机激励（例：「现在上路可拿 2x surge charge」）；ride management 也可能需要另外两者的数据。若两两直接请求，如 Figure 3-8 所示每个服务都要向另两个发请求；扩展到数百/数千服务时，服务间数据传递会爆炸式膨胀成为瓶颈。
- **请求驱动的同步缺陷**（p95）：目标服务必须在监听；若 driver management 宕机，price optimization 会不断重发请求直至超时；若 price optimization 在收到响应前宕机，响应丢失。**一个宕机服务可拖垮所有依赖它的服务**。
- **Broker 方案**（p95–p96）：引入协调数据传递的 broker，每个服务只与 broker 通信。driver management 一旦做出「下一分钟预测司机数」就广播给 broker，需要方去 broker 取最新值；price optimization 的溢价预测同理。数据库技术上可当 broker，但读写太慢 → 改用**内存存储（in-memory storage）**；**real-time transport 可视为进程间传递数据的内存存储**。
- 广播到实时传输的一条数据称为 **event**，故此架构叫 **event-driven（事件驱动）**，实时传输有时称 **event bus**。经验规律（p96）：**request-driven 适合偏逻辑的系统，event-driven 适合数据密集（data-heavy）的系统**。
- **两类实时传输**（p96–p97）：
  | 类型 | 模型 | 代表系统 | 细节 |
  |---|---|---|---|
  | pubsub（publish-subscribe） | 任意服务可向不同 **topics** 发布，订阅该 topic 的服务可读其中所有事件；**生产者不关心谁消费** | Apache Kafka、Amazon Kinesis（脚注 27：Mitch Seymour 用水獭动画讲 Kafka） | 常有 **retention policy**：如保留 **7 天**，之后删除或移到永久存储（如 Amazon S3） |
  | message queue | event 有**预期消费者**（此时称 **message**），队列负责把消息送对消费者 | Apache RocketMQ、RabbitMQ | 面向定向投递 |

> [!info] 建议复习原书图表：第 95 页 - Figure 3-8
> 核心结论：三个服务互相请求就已经形成网状依赖；请求驱动架构的服务数增长会让服务间数据传递成为系统瓶颈。

> [!info] 建议复习原书图表：第 96 页 - Figure 3-9
> 核心结论：加入 broker 后每个服务只需与 broker 通信，把 N² 级服务间耦合降为星形结构。

> [!info] 建议复习原书图表：第 97 页 - Figure 3-10
> 核心结论：事件先存入内存存储供订阅者消费，按保留策略被丢弃或转存至 S3 等永久存储，因而实时传输是异步且低延迟的。

> [!info] 建议复习原书图表：第 97 页 - Figure 3-11
> 核心结论：Stackshare 截图展示 Apache Kafka 与 RabbitMQ 的实际采用公司，说明 pubsub 与消息队列两类实时传输均已被大规模采用。

> [!note] Summary（p100）对三种模式的定位
> 经数据库**最简单**；经服务**最流行**（与微服务架构紧密绑定）；经实时传输（原文举 Apache Kafka 与 RabbitMQ）近十年日益流行，**介于数据库与服务之间**：异步传递且延迟合理。

### Batch Processing Versus Stream Processing（p98）

> [!note] 历史数据 vs 流式数据（p98）
> | 维度 | [[批处理]]（Batch） | [[流处理]]（Stream） |
> |---|---|---|
> | 数据形态 | 已落入数据库/[[数据湖]]/[[数据仓库]]的**历史数据** | 仍在 Apache Kafka / Amazon Kinesis 等实时传输中的**流式数据** |
> | 触发方式 | 周期性作业（如每天算前一日所有乘车平均溢价） | 周期短得多（如每 5 分钟 vs 每天），或按需触发（用户叫车时查当前可用司机） |
> | 代表引擎 | MapReduce、Spark | Apache Flink、KSQL、Spark Streaming（Kafka 自带流处理能力但处理多数据源能力有限） |
> | 延迟与效率 | 延迟高，可充分利用分布式批引擎 | 数据生成即处理、无需先落库 → 低延迟；并非一定更低效 |
> | 计算特点 | 每次对窗口内全量重算 | **stateful computation**：如 30 天试用期内用户互动，批作业每天重算过去 30 天，流处理每天只算新增数据再与旧结果合并，避免冗余 |
> | ML 特征 | [[静态特征]]（static features），如司机评分（已跑数百单，日间变化小） | [[动态特征]]（dynamic features），如当前可用司机数、过去一分钟叫车数、未来两分钟将完成订单数、本区域最近 10 单价格中位数 |

- **流处理为何不一定比批处理低效**（p98）：① **Apache Flink** 被证明高度可扩展且全分布式，可并行计算；② 强在**有状态计算**（30 天试用期例子）。
- **ML 中的实际需求**（p99）：很多问题同时需要批特征与流特征，并把二者 join 后喂给模型（第 7 章展开）。欺诈检测、信用评分等应用的流特征可达**数百甚至上千个**，提取逻辑需要跨维度的复杂 join 与聚合；**Apache Flink 与 KSQL** 在工业界认可度更高并提供对数据科学家友好的 SQL 抽象（p99）。
- **根本难度**：流数据**无界（unbounded）**且到达速率/速度可变；让流处理器做批计算比让批处理器做流计算容易，Apache Flink 核心维护者多年主张「**Batch Is a Special Case of Streaming**」（脚注 28，Kostas Tzoumas, 2015-09-15）（p99）。

> [!tip] 复习抓手
> 记住「数据源在数据库 → 批 → 静态特征；数据源在实时传输 → 流 → 动态特征」这条链，以及「30 天试用期有状态计算」作为流处理不冗余的论据。

### Summary（p99）

1. 选对**存储格式**便于未来使用：行式 vs 列式、文本 vs 二进制的利弊（p99）。
2. 三大**数据模型**：关系、文档、图；各有擅长任务，关系模型因 SQL 最知名但三者均广泛使用（p99）。
3. 结构化 vs 非结构化的分界很**流动**：核心是「谁承担假定数据结构的责任」——写端（结构化）还是读端（非结构化）（p99–p100）。
4. 存储引擎分事务型与分析型；传统存算耦合，近年厂商推动**[[存算分离]]**，出现能处理分析查询的事务库与能处理事务查询的分析库（p100）。
5. 三种**数据流模式**：数据库（最简单）、服务请求（最流行，绑定微服务）、实时传输（介于两者之间，异步且低延迟）（p100）。
6. 库中历史数据走批作业产出**静态特征**，实时传输数据走流计算引擎产出**动态特征**；有人主张**批是流的特例**，可用流引擎统一两条管道（p100）。

> [!tip] 本章复习顺序
> 先背 Table 3-1（格式）与行式/列式、文本/二进制两组对比 → 再默写关系/文档/图与数据仓库/数据湖的适用边界 → 最后用「网约车三服务」把 OLTP/OLAP、ETL/ELT、三种 dataflow、批/流特征串成一个完整场景。

#### 复习检查清单

- [ ] 1. 五类数据源各是什么？用户输入为何需要「重度校验 + 快速处理」，日志为何可按小时/天处理却仍需快速告警？（p70–p71）
- [ ] 2. 用户点击、浏览、购买行为由系统记录，为何仍属于用户数据？IDFA/AAID 与 Apple 2021 年 opt-in 政策、CAID 的因果关系是什么？（p71–p72）
- [ ] 3. 默写 Table 3-1 六种格式的 Binary/Text、可读性、典型用例；数据序列化与 access pattern 各指什么？（p73）
- [ ] 4. 用「1000 样本 × 10 特征」和「网约车 1000 特征只读 4 列」两个例子解释行式 vs 列式；pandas 与 NumPy 默认主序分别是什么，Figure 3-2 的两个耗时数字是多少？（p74–p76）
- [ ] 5. 文本 vs 二进制的体积算例（`1000000`、`interviews.csv` 行列数与 MB 变化）以及 AWS 对 Parquet 的 2x/6x 说法分别是什么？（p77–p78）
- [ ] 6. 关系模型由谁在哪年提出？「relation 无序」与「SQL 表可有重复行」的差别是什么？规范化怎么减少冗余、代价是什么？默写 Tables 3-2/3-3/3-4。（p79–p81）
- [ ] 7. SQL 的声明式与 Python 的命令式有何区别？查询优化器做什么？脚注 12 的 700 行/27 表/3 天例子说明什么？（p81）
- [ ] 8. Ludwig 与 H2O AutoML 的差别是什么？为什么声明式 ML 没有解决生产 ML 的核心难题？（p82）
- [ ] 9. 为什么「schemaless」是误导？文档模型相对关系模型的局部性优势与 join 劣势分别是什么？Examples 3-1/3-3 有哪些原文笔误？（p83–p85、p100）
- [ ] 10. 「找出所有出生在美国的人」在图模型中怎么遍历？Zhenzhong Xu 与 Chloe He 各需几跳？结构化 vs 非结构化对照 Table 3-5 并复述 null 年龄被替换成 0 的事故。（p85–p87）
- [ ] 11. 默写 ACID 四项定义与各自例子；BASE 的全称是什么？为什么 OLTP 常用行式、OLAP 适合「九月旧金山平均车费」？（p87–p89）
- [ ] 12. OLTP/OLAP「过时」的三条理由是什么？online/nearline/offline 如何定义？ETL 三步各做什么、ELT 的优劣与 lakehouse 代表厂商是什么？（p89–p92）
- [ ] 13. 三种 dataflow 模式各自限制是什么？REST 与 RPC 的定位差别、REST 是否等于 HTTP？请求驱动同步架构的级联故障如何发生？（p92–p95）
- [ ] 14. pubsub 与 message queue 的区别、各自代表系统是什么？event/event bus 与保留策略如何工作？为什么用内存存储而非数据库做 broker？（p95–p97）
- [ ] 15. 批 vs 流在触发、引擎、延迟上的差别是什么？用「30 天试用期」解释有状态计算为何避免冗余；静态特征与动态特征各举三例；为什么有人说「批是流的特例」？（p98–p99）

## 第 4 章 Training Data（p101）

> [!abstract] 全章主线（p101）
> 本章从**数据科学视角**处理训练数据（第 3 章是系统视角）。「training data」涵盖开发阶段的所有数据，包括 train / validation / test splits；不用「dataset」是因为 dataset 暗示**有限且静止**，而生产数据**既非有限也非静止**（见 p237 [[数据分布偏移]]）。创建训练数据是迭代过程，随模型演进而演进（p101）。主线：[[采样]] → 标注（hand / [[自然标签]] / 缺标签时的四类替代）→ [[类别不平衡]] → [[数据增强]]。

> [!warning] 数据偏差警告（p102）
> 数据充满潜在偏差：采集、采样、标注各阶段都可能引入；历史数据可能嵌入人类偏见，模型会将其延续放大。原文告诫：**"Use data but don't trust it too much!"**

> [!warning] 页码口径与图示说明（同第 3 章）
> 交叉引用中的印刷页码 +20 = PDF 页码（如 "page 95" = PDF p115、"page 105" = PDF p125、"page 114" = PDF p134）。语料仅含图注与正文，无图像本身，下文 `[!info]` 概括均据图注与相邻正文。

### Sampling（p102）

- [[采样]]在 ML 生命周期的多个环节出现：① 从真实世界所有可能数据采出训练数据；② 从给定数据集采出 train/validation/test splits；③ 从系统内发生的所有事件中采样用于监控（p102）。
- **为何必需/有用**：无法获取真实世界全部数据；能拿到的数据太多、处理时间与资源不可行；还可先用小子集快速试验新模型是否有前景再全量训练（脚注 1 提醒：某些大模型在小数据上不工作，仍应试验不同数据规模以观察规模效应）（p102）。
- 理解采样方法可**避免采样偏差**并**提高所采数据的效率**。两大族：**nonprobability sampling（非概率采样）**与 **random sampling（随机采样）**（p102）。

#### Nonprobability Sampling（p103）

> [!note] 四类非概率采样准则（p103）
> | 类型 | 选择准则 | 原文例子 |
> |---|---|---|
> | Convenience sampling 便利采样 | 按「是否容易拿到」选 | 图省事 |
> | Snowball sampling 滚雪球采样 | 依已有样本选后续样本 | 无 Twitter 数据库权限时，先抓少量合法账号，再抓它们关注的账号，依此类推 |
> | Judgment sampling 判断采样 | 专家决定纳入哪些样本 | 依赖领域专家 |
> | Quota sampling 配额采样 | 按某切片的配额选，**不做任何随机化** | 调查中不论真实年龄分布，硬性各取 100 份：<30、30–60、>60 岁 |

- 非概率准则选出的样本**不代表真实世界数据**，充满 **selection bias**（Heckman, *Econometrica* 47(1):153–161, 1979，脚注 2）。但现实中 ML 训练数据仍常由「便利」驱动（p103）：
  1. **语言建模**：训练语料常是容易收集的 Wikipedia、Common Crawl、Reddit，而非所有文本的代表性样本。
  2. **通用文本情感分析**：多取自 IMDB 评论、Amazon 评论等带自然评分的数据集，偏向「愿意在线留评」的人群，不代表不上网或不留评者。
  3. **自动驾驶**（p104）：早期数据主要来自亚利桑那州 Phoenix（法规宽松）与加州 Bay Area（公司聚集），两地普遍晴朗；2016 年 Waymo 专门扩展到华盛顿州 Kirkland 以获取雨天数据（脚注 3，*Seattle Times* 2016-02-03），但晴天数据仍远多于雨/雪天。

> [!warning] 定位
> 非概率采样适合**快速启动项目、拿到初始数据**；要训练可靠模型应转用基于概率的采样方法（p104）。

#### Simple Random Sampling（p104）

- 最简单的随机采样：**总体中所有样本被选中的概率相等**（population 指统计总体，是潜在无限的所有可采样本集合，脚注 4）。例如随机抽取总体的 10%，每个成员都有相同的 10% 机会。
- 优点：易实现。缺点：**稀有类别可能根本没被抽中**——若某类只占总体 **0.01%**，只随机抽 **1%**，几乎不可能抽到该类；据此训练的模型可能认为该类别不存在（p104）。

#### Stratified Sampling（p104）

- 为规避上者：先把总体分成关心的组（**stratum / 层**），再从每组分别采样。例：抽二分类数据的 1%，就从 A 类抽 1%、B 类抽 1%，无论 A 或 B 多稀有都能保证被包含。
- 缺点：**并非总能分层**——当样本无法被划归互斥组时，尤其是 [[多标签任务]]（footnote 5：一个样本可同时属于 A 类与 B 类），分层难以实施（p105）。

#### Weighted Sampling（p105）

- 每个样本赋一个**权重**决定其被选概率：A/B/C 权重 0.5 / 0.3 / 0.2 → 选中概率 50% / 30% / 20%。
- 两大用途（p105）：① 融入**领域专业知识**（如较新数据更有价值，给更高权重）；② 修正**数据分布与真实分布不一致**——若手头数据 25% 红 / 75% 蓝，但真实世界红蓝各半，可给红色样本 **3 倍**于蓝色的权重。

```python
# Choose two items from the list such that 1, 2, 3, 4 each has
# 20% chance of being selected, while 100 and 1000 each have only 10% chance.
import random
random.choices(population=[1, 2, 3, 4, 100, 1000],
               weights=[0.2, 0.2, 0.2, 0.2, 0.1, 0.1],
               k=2)
# This is equivalent to the following
random.choices(population=[1, 1, 2, 2, 3, 3, 4, 4, 100, 1000],
               k=2)
```

> [!note] weighted sampling vs sample weights（p105）
> **weighted sampling（加权采样）**决定「哪些样本被选进训练集」；**sample weights（样本权重）**给已入选的训练样本赋「重要性/权重」，高权重样本对**损失函数**影响更大，改变 sample weights 可显著改变模型决策边界。

> [!info] 建议复习原书图表：第 106 页 - Figure 4-1
> 核心结论：左图为所有样本等权、右图为样本赋不同权重时的 SVM 决策边界（来源 scikit-learn「SVM: Weighted Samples」，脚注 6）——权重能把决策边界推向更重要的样本一侧。

> [!warning] 易混
> 别把「采样概率权重」与「损失权重」当成同一件事：前者作用于**抽样阶段**，后者作用于**训练阶段**。

#### Reservoir Sampling（p106）

- [[蓄水池采样]]用于**流式数据**：如不断涌入的 tweets，要抽固定数量 `k` 条做分析或训练，但**总数未知、内存装不下、事先无法确定每条被选中的概率**。需同时保证（p106）：① 每条 tweet 被选中的概率相等；② **任意时刻停止算法**，已抽出的样本都符合正确概率。
- 算法（数组作「蓄水池 reservoir」，三步伪代码，依原文 p106 改写）：

```text
1. 将前 k 个元素放入 reservoir
2. 对每一个新到达的第 n 个元素（n > k），生成随机数 i，使 1 <= i <= n
3. 若 1 <= i <= k：用第 n 个元素替换 reservoir 中第 i 个元素；否则什么都不做
```

- 概率结论（p107）：每个新到达的第 n 个元素进入 reservoir 的概率为 $\frac{k}{n}$；也可证明停止于时刻 n 时 reservoir 中每个元素留在其中的概率同为 $\frac{k}{n}$ → **所有样本机会均等，随时可停且概率正确**。

> [!info] 建议复习原书图表：第 107 页 - Figure 4-2 A visualization of how reservoir sampling works
> 核心结论：通过「前 k 个先占位 + 第 n 个以 k/n 概率随机替换一位」，在总长度未知、无法全量缓存的流上实现等概率的 k 样本均匀采样。

#### Importance Sampling（p107）

- [[重要度采样]]：当无法直接从目标分布 $P(x)$ 采样（太贵、太慢或不可行），但可从易采样分布 $Q(x)$ 采样时，从 $Q$ 采样并按 $\frac{P(x)}{Q(x)}$ 加权。$Q(x)$ 称 **proposal distribution / importance distribution**，唯一要求是 $P(x)\neq 0$ 时必有 $Q(x)>0$（p107）。

$$\mathbb{E}_{P(x)}[x] = \sum_x P(x)x = \sum_x Q(x)x\frac{P(x)}{Q(x)} = \mathbb{E}_{Q(x)}\left[x\frac{P(x)}{Q(x)}\right]$$

- ML 应用（p107）：**policy-based reinforcement learning**。更新策略时要估计新策略的值函数，但计算某动作的总回报需枚举直到时间 horizon 结束的所有可能结果，代价高昂；若新策略与旧策略足够接近，可基于**旧策略**计算总回报再按新策略重加权，旧策略回报即构成 proposal distribution。

> [!note] 六种采样方法归纳对照（依 p103–p107 正文重构）
> | 方法 | 选择依据/伪代码要点 | 适用场景 | 局限 |
> |---|---|---|---|
> | Nonprobability（convenience/snowball/judgment/quota） | 可用性 / 已有样本扩展 / 专家指定 / 定额无随机化 | 快速启动、无采样框时的初版数据 | 非代表性、selection bias 严重 |
> | Simple random | 总体等概率抽样（如 10%） | 实现简单、类别较均衡 | 稀有类（0.01% 类在 1% 抽样中）易丢失 |
> | Stratified | 先分层，每层独立按比例抽 | 关心特定层/稀有类必含 | 无法互斥分组时（如多标签、样本同属 A 与 B）不可行 |
> | Weighted | `random.choices(population, weights, k)` | 融入领域知识；修正样本分布≠真实分布（25/75 → 50/50 需 3 倍权重） | 权重设定依赖先验 |
> | Reservoir | 前 k 个入池；第 n 个以 k/n 概率替换一位 | 总数未知、内存不足的流；可随时停止 | 仅保固定 k 条；如需全量历史仍需落盘 |
> | Importance | 从 $Q$ 采样、按 $P(x)/Q(x)$ 加权 | $P$ 难采（如 RL 旧策略估计新策略值函数） | 需 $Q>0$ 覆盖 $P$ 支撑集；权重方差可能大 |

### Labeling（p108）

- 尽管无监督学习有前景，当今生产中的多数 ML 模型仍是**监督式**，性能高度依赖标注数据的质与量（p108）。
- Andrej Karpathy（Tesla AI 总监）对学生讲的轶事：决定组建内部标注团队时，招聘人员问「这个团队要用多久？」，他答「**我们需要工程团队用多久？**」——数据标注已从辅助任务变成许多生产 ML 团队的核心职能（p108）。

> [!abstract] 标注三条路径（p108–p114）
> 手标（hand labels）贵、慢、涉隐私 → 有 [[自然标签]] 时优先利用系统反馈 → 两者都缺时用**弱监督、半监督、迁移学习、主动学习**四类替代（Table 4-2）。

#### Hand Labels（p108）

> [!note] 手工标注的三大困难（p108–p109）
> | 困难 | 具体数字/例子 |
> |---|---|
> | **贵** | 判评论是否垃圾：众包平台找 20 名标注员、**15 分钟**培训即可；标胸部 X 光则需**持 board-certified 资格的放射科医生**，时间有限且昂贵 |
> | **隐私风险** | 必须有人看到数据；患者病历、公司机密财务信息不能发给第三方，往往须雇佣/签约标注员**驻场（on premises）** |
> | **慢** | 音素级语音转写耗时是语音时长的 **400 倍**（脚注 7，Xiaojin Zhu 2005 博士论文）：标注 **1 小时**语音需 **400 小时 ≈ 近 3 个月**；作者同事的肺癌 X 光分类研究等了**近一年**才拿到足够标签 |

- 慢标注 → 慢迭代 → 模型难适应变化（p109）。例子：品牌情绪分析原为 `NEGATIVE` / `POSITIVE` 两类，上线后 PR 团队发现「愤怒推文」危害最大，要加第三类 `ANGRY` → 需复查旧训练样本重新标注、甚至补采数据；期间旧模型性能持续退化。

> [!note] Label multiplicity（标签多重性，p109–p110）
> 多数据源 + 不同专业水平标注员 → 同一样本出现多个冲突标签。实体识别例句：
> `Darth Sidious, known simply as the Emperor, was a Dark Lord of the Sith who reigned over the galaxy as Galactic Emperor of the First Galactic Empire.`
>
> Table 4-1. Entities identified by different annotators might be very different（照录）
> | Annotator | # entities | Annotation |
> |---|---|---|
> | 1 | 3 | [Darth Sidious], known simply as the Emperor, was a [Dark Lord of the Sith] who reigned over the galaxy as [Galactic Emperor of the First Galactic Empire]. |
> | 2 | 6 | [Darth Sidious], known simply as the [Emperor], was a [Dark Lord] of the [Sith] who reigned over the galaxy as [Galactic Emperor] of the [First Galactic Empire]. |
> | 3 | 4 | [Darth Sidious], known simply as the [Emperor], was a [Dark Lord of the Sith] who reigned over the galaxy as [Galactic Emperor of the First Galactic Empire]. |
>
> **领域专业要求越高，标注分歧越大**（脚注 8：若这个标签这么显然，就不需要领域专长）。作者追问：若人类专家都无法一致，**"human-level performance" 到底意味着什么？**
> **缓解**：① 先有清晰问题定义——如规定「多个可能实体时取最长子串」，则应取 `Galactic Emperor of the First Galactic Empire` 而非拆成 `Galactic Emperor` 与 `First Galactic Empire`；② 把该定义纳入标注员培训。

> [!warning] 数据血缘（data lineage）与「加数据反而变差」（p110）
> 已有 100K 样本训练出中等水平模型 → 花大钱再标 100 万样本后**性能反而下降**：新样本外包给准确率远低于原数据的众包标注员；若已把新旧数据混在一起无法区分，就难以补救。**务必记录每个样本及其标签的来源（data lineage）**，用于标记潜在偏差与调试模型——不止一次发现「问题不在模型，而在近期采入数据的错误标签异常多」。

> [!tip] 复习抓手
> 记住三组数字：20 人/15 分钟（垃圾评论）、400 倍/400 小时≈3 个月（音素转写）、100K → +1M 反而变差（data lineage）；以及 Table 4-1 的 3 / 6 / 4 个实体分歧。

#### Natural Labels（p111）

- [[自然标签]]：模型预测可由系统**自动或部分评估**的任务标签（p111）：
  - Google Maps ETA：走完该路线后系统知道实际耗时，可评估预测；
  - 股价预测：预测后两分钟价格，两分钟后与真实价格比对；
  - **典型范例：推荐系统**——点击推荐项可视为 `POSITIVE`，一段时间（如 **10 分钟**）未点击可推定为 `NEGATIVE`；CTR 预测可建模为「基于用户活动历史与画像推荐最相关广告」。由点击、评分等行为推断的标签称 **behavioral labels**。
- **无天然标签也可设计反馈通道**：Google Translate 允许社区为糟糕翻译提交替代译文（需先审核）；Facebook 为 newsfeed 加 Like 等 reactions 收集排序反馈（p111）。
- **行业占比**（p111–p112）：作者调研自己圈内 **86 家公司**，其中 **63%** 从事带自然标签的任务（Figure 4-3；百分比之和不为 1，因一家公司可同时做多种标签来源的任务，脚注 9 指向 p115 的 programmatic labels）。**不要误读为「63% 的 ML 任务都有自然标签」——更可能是公司更倾向先做自然标签任务，因为更容易更便宜**。

> [!info] 建议复习原书图表：第 112 页 - Figure 4-3
> 核心结论：作者调研的 86 家公司中 63% 从事带自然标签的任务，说明自然标签在工业界常见，且可能是公司选题的偏好所致而非任务本身的分布。

- **隐式标签 vs 显式标签**（p112）：`implicit label` = 由「缺乏正标签」推定出的负标签（如超过窗口未点击）；`explicit label` = 用户明确给出低评分或点踩。

> [!note] 反馈循环长度（feedback loop length）与用户反馈类型（p112–p114）
> - **定义**：从服务预测到收到该预测反馈的时间。短反馈循环 = 分钟级（Amazon 相关商品、Twitter 推荐关注）；长内容（博客、文章、YouTube 视频）为**小时级**；Stitch Fix 服装推荐要等用户收货试穿，**数周**才有反馈。
> - **电商反馈类型**（点击 → 加购物车 → 购买 → 评分 → 留评 → 退货）：点击更快更频繁、**量更大**；购买是**更强信号**，且与业务指标（销售营收）更相关。优化点击还是购买无标准答案，需干系人严肃讨论。
> - **窗口长度权衡（速度 vs 准确性）**：窗口短 → 快拿标签、快发现问题，但易**过早把推荐标为负例**。Twitter 广告团队 2021 年初研究（脚注 10，Ktena et al., arXiv 2019-07-15）：**多数广告点击发生在前 5 分钟，但有些发生在展示数小时后** → 这类标签会**低估真实 CTR**；「若只记录 1,000 个 POSITIVE，真实点击数可能略超 1,000」。
> - **长反馈循环**：欺诈检测——用户争议窗口通常 **1–3 个月**，过期无争议则推定交易合法。此类标签适合季度/年度业务报告，却无法及时发现模型问题（等发现时漏放的欺诈可能已让小商家破产）。

> [!warning] 自然标签不是「免费真值」
> 隐式负标签含延迟与误判（premature negative），会系统性低估 CTR；反馈窗口越短越快但噪声越大，越长越准但模型迭代越慢。

#### Handling the Lack of Labels（p114）

> [!note] Table 4-2. Summaries of four techniques for handling the lack of hand-labeled data（p114，照录）
> | Method | How | Ground truths required? |
> |---|---|---|
> | Weak supervision | Leverages (often noisy) heuristics to generate labels | No, but a small number of labels are recommended to guide the development of heuristics |
> | Semi-supervision | Leverages structural assumptions to generate labels | Yes, a small number of initial labels as seeds to generate more labels |
> | Transfer learning | Leverages models pretrained on another task for your new task | No for zero-shot learning; Yes for fine-tuning, though the number of ground truths required is often much smaller than what would be needed if you train the model from scratch |
> | Active learning | Labels data samples that are most useful to your model | Yes |

> [!note] 弱监督（weak supervision）与 Snorkel（p115–p118，脚注 11：Ratner et al., *VLDB* 11(3):269–282, 2017）
> 核心洞察：领域专家本来就用**启发式规则**判数据。医生的急救分诊规则：「If the nurse's note mentions a serious condition like pneumonia, the patient's case should be given priority consideration.」Snorkel 将其封装为 **labeling function（LF，标注函数）**：

> ```python
> def labeling_function(note):
>    if "pneumonia" in note:
>      return "EMERGENT"
> ```

> - LF 可编码四类启发式：**关键词**（如上）、**正则表达式**（匹配/不匹配某模式）、**数据库查找**（笔记含危险疾病清单中的病名）、**其他模型输出**（既有系统判为 EMERGENT）。
> - 多个 LF 可能作用于同一样本并**给出冲突标签**，且启发式本身有噪；需对全部 LF **合并、去噪、重加权**得到最可能正确的标签（Figure 4-4，改编自 Ratner et al.）。
> - 理论上不需任何手标，但**推荐少量手标**以评估 LF 准确率、发现数据模式以写出更好的 LF；隐私场景下只需看一小部分**已获授权（cleared）**的子集写 LF，再应用到其余数据而无人查看个体样本。专长可被**版本化、复用、共享**，需求/数据变化时只需重跑 LF，故又称 **programmatic labeling（程序化标注）**。

> [!note] Table 4-3. The advantages of programmatic labeling over hand labeling（p116，照录）
> | Hand labeling | Programmatic labeling |
> |---|---|
> | Expensive: Especially when subject matter expertise required | Cost saving: Expertise can be versioned, shared, and reused across an organization |
> | Lack of privacy: Need to ship data to human annotators | Privacy: Create LFs using a cleared data subsample and then apply LFs to other data without looking at individual samples |
> | Slow: Time required scales linearly with number of labels needed | Fast: Easily scale from 1K to 1M samples |
> | Nonadaptive: Every change requires relabeling the data | Adaptive: When changes happen, just reapply LFs! |

> [!note] Stanford Medicine 案例研究（p117，脚注 13：Dunnmon et al., *Patterns* 1(2):100019, 2020）
> **1 位放射科医生花 8 小时写 LF** 得到的弱监督标签训练出的模型，性能与**近一年手工标注**数据训练出的模型相当（Figure 4-5，CXR 与 EXR 任务；fully supervised FS vs data programming DP 对比）。两个关键事实：① **不增加 LF、只增加无标签数据，模型仍持续改进**；② **LF 跨任务复用**——CXR（chest X-rays）与 EXR（extremity X-rays）之间复用了 **6 个 LF**；两任务分别只用 **18 / 20 个 LF**（脚注 14：实践中作者见过每任务上百个 LF）。
> 学生常问「启发式这么好为何还要 ML 模型？」答：**LF 可能无法覆盖所有样本**，可先用程序化标签训模型，再用该模型为未被任何 LF 覆盖的样本生成预测。局限：某些场景下弱监督标签噪声过大而不实用。

> [!info] 建议复习原书图表：第 116 页 - Figure 4-4
> 核心结论：多个带噪、可能冲突的标注函数经组合/去噪/重加权后合成训练标签，是弱监督把专家启发式规模化的机制。

> [!info] 建议复习原书图表：第 117 页 - Figure 4-5
> 核心结论：在 CXR 与 EXR 上，8 小时写 LF 的数据编程（DP）标签可达到接近近一年全手工标注（FS）的模型性能，且随无标签数据增加继续提升。

> [!warning] 原文脚注拼写不一致（p117）
> 脚注 13 与 15 作 `Dunnmon et al.`，脚注 15 正文引用处写成 `Dummon et al.`，系同一篇 Dunnmon 等人 2020 年 *Patterns* 论文；此处如实标注。

> [!note] 半监督（semi-supervision，p118–p119）
> 与弱监督用「启发式」不同，半监督用**结构假设**从**少量初始种子标签**生成更多标签（必需初始标签；Blum & Mitchell, COLT 1998，脚注 16）。三类方法：
> 1. **Self-training（自训练）**：在有标签数据上训模型 → 预测无标签样本 → 假设「高原始概率的预测正确」，把高置信预测加入训练集 → 在新扩展集上重训，迭代至满意。
> 2. **相似性假设**：相似特征样本同标签。例：把 `#AI` 标为 Computer Science，因 `#ML`、`#BigData` 与 `#AI` 同出现在 MIT CSAIL 的 Twitter profile，故也标为 CS（Figure 4-6）；更一般时需 **clustering** 或 **k-nearest neighbors** 发现相似样本。
> 3. **Perturbation-based（基于扰动）**：小扰动不改变标签；对样本加白噪声或对词嵌入加小随机值，扰动样本继承原标签（详见「Perturbation」，印刷 p114 = PDF p134）。
> 效果：某些情况下即使丢弃大量标签，半监督仍可达纯监督学习水平（Oliver et al., NeurIPS 2018，脚注 17）。
> **评估集取舍**：标签稀缺时，评估集太小 → 选出的「最佳」模型可能只是最过拟合该小集；评估集太大 → 用它选模型带来的增益可能小于把它并入训练集带来的增益。常见做法：**用较大的评估集选出冠军模型，再继续在评估集上训练该冠军模型**。

> [!info] 建议复习原书图表：第 118 页 - Figure 4-6
> 核心结论：#AI、#ML、#BigData 同现于 MIT CSAIL 的 Twitter profile，据此可用「共现相似性」把少量种子标签扩散到新样本。

> [!note] 迁移学习（transfer learning，p119–p121）
> 把为某任务训好的模型用作第二任务的起点。基础任务通常**标注廉价且数据充足**——**语言建模**（无需标注：任意书籍、Wikipedia、聊天记录，给定 token 序列预测下一个 token；如 `"I bought NVIDIA shares because I believe in the importance of"` → `"hardware"` / `"GPU"`；token 可为词、字符或词的一部分，脚注 18）。下游任务如情感分析、意图检测、问答。
> - **zero-shot learning**：直接用基座模型；**fine-tuning（微调）**：在下游数据上继续训练基座或其一部分（Howard & Ruder, ULMFiT, arXiv 2018-01-18，脚注 19）。
> - **Prompting（提示模板）**（脚注 20，Liu et al., arXiv 2021）：
```text
Q: When was the United States founded?
A: July 4, 1776.
Q: Who wrote the Declaration of Independence?
A: Thomas Jefferson.
Q: What year was Alexander Hamilton born?
A:
```
> 将以上 prompt 输入 GPT-3 之类语言模型，即可输出 Alexander Hamilton 的出生年份。
> - 应用：ImageNet 预训练的目标检测、BERT/GPT-3 预训练的文本分类（脚注 21）；即便下游标注充足，从预训练起步也常显著优于从零训练。
> - 近五年趋势：**基座模型通常越大，下游表现越好**；按 GPT-3 配置估算其训练成本达**数千万美元**，因此作者推测未来只有少数公司训练大型预训练模型，其余公司直接使用或微调（p121）。

> [!warning] 迁移学习的门槛转移
> 它把「标注成本」转成了「基座模型训练/获取成本」；zero-shot 不需真值，fine-tuning 需真值但远少于从零训练。

> [!note] 主动学习（active learning，p121–p122）
> 又称 query learning（日渐少用）：让模型**自己挑最值得标的样本**发给标注员，以更少标签换更高精度。启发式包括：
> 1. **Uncertainty measurement（不确定性）**：标模型最不确定的样本（如分类中预测类原始概率最低者），帮助学决策边界。Figure 4-7（Settles, *Active Learning*, 2012，脚注 22）：**400 个**从两个类高斯均匀采出的实例；随机标 **30 个** → 准确率 **70%**；主动学习选 **30 个** → 准确率 **90%**。
> 2. **Query-by-committee（委员会查询）**：**ensemble** 方法（第 6 章）；委员会由若干候选模型组成（同模型不同超参或不同数据切片），各自投票，标注**委员会分歧最大**的样本。
> 3. 其他：选能带来**最高梯度更新**或**最大损失下降**的样本（Angluin, *Machine Learning* 2:319–342, 1988，脚注 24；综述见 Settles 2010）。
> - **样本来源三种 regime**：模型在输入空间最不确定区域**合成**的样本；已收集大量无标签数据的**静止分布池**；生产中不断流入的**真实世界分布流**。
> - 作者最看好**实时数据**下的主动学习：数据持续变化，可更实时高效地学习、更快适应环境（p122）。

> [!info] 建议复习原书图表：第 121 页 - Figure 4-7
> 核心结论：在 400 实例玩具数据上，同样只标 30 个样本，不确定性主动学习达 90% 准确率，随机标注仅 70%——印证「选对样本」的杠杆。

### Class Imbalance（p122）

- [[类别不平衡]]通常指分类任务中各类样本数差异悬殊：肺癌 X 光检测中 **99.99%** 为正常肺、仅 **0.01%** 含癌细胞（p122）。
- **回归任务同样会发生**（脚注 25 例子：医疗账单）：中位数低、95 分位账单极高；`$250` 账单差 100%（实际 `$500`、预测 `$250`）可接受，`$10k` 账单差 100%（实际 `$20k`、预测 `$10k`）不可接受 → 可能宁愿牺牲总体指标也要提升 95 分位预测（p122–p123）。

#### Challenges of Class Imbalance（p123）

> [!note] 类别不平衡导致学习困难的三个原因（p123–p124）
> 1. **少数类信号不足**：少数类样本极少时退化为 **few-shot learning**；训练集中完全没有稀有类时，模型会假定该类不存在。
> 2. **易陷入「走捷径」的非最优解**：永远输出多数类即可得 **99.99% accuracy**（脚注 27：这正是准确率在不平衡任务上很差的缘由）；梯度下降加一点随机性反而可能降低准确率，很难跳出该局部解。
> 3. **错误代价不对称（asymmetric costs of error）**：把含癌细胞的 X 光误判为正常，远比把正常 X 光误判为癌症危险；若损失函数不体现此不对称，模型对所有样本一视同仁，可能得到「多数类与少数类表现同样好」的模型，而我们更想要「多数类略差、少数类好得多」的模型。

> [!info] 建议复习原书图表：第 123 页 - Figure 4-8
> 核心结论：改编自 Andrew Ng（HAI Seminar, 2020-09-22，脚注 26），展示 ML 在类别均衡时表现良好、在严重不平衡时失效，呼应「走捷径」与「信号不足」两大机理。

> [!note] 现实中的不平衡实例与三种成因（p124–p125）
> | 场景 | 原文数字/机制 |
> |---|---|
> | 欺诈检测 | 截至 2018 年，每 `$100` 持卡人消费中有 **6.8¢** 为欺诈（*The Nilson Report*，脚注 29） |
> | 流失预测 | 多数客户不会退订 |
> | 疾病筛查 | 多数人没有绝症 |
> | 简历筛选 | **98%** 求职者在初筛即被淘汰（WebWire, 2014，脚注 30） |
> | 目标检测 | 生成大量 bounding boxes，多数不含相关目标 |
> | **采样偏差导致的不平衡** | 用公司邮箱库做垃圾邮件检测：Talos Intelligence 称截至 2021 年 5 月**近 85% 邮件是垃圾邮件**，但多数垃圾邮件在入库前已被过滤，故库里垃圾邮件占比很小 |
> | **标注错误导致的不平衡**（较少见） | 标注员读错指令（以为只有 POSITIVE/NEGATIVE 两类而实际三类）或直接出错 |
>
> 结论：遇到类别不平衡，**先检查数据搞清成因**再选对策；作者感慨「上学时数据集都差不多均衡，工作后才发现不平衡才是常态」。

#### Handling Class Imbalance（p125）

- 三条路径：**选对评估指标**、**数据层方法**（改数据分布）、**算法层方法**（改学习方法）。
- 研究结论：Japkowicz（2000，脚注 33）表明**对不平衡的敏感度随问题复杂度上升**，非复杂、线性可分问题不受任何程度不平衡影响；二分类的不平衡比多分类容易；Ding 等（2017，脚注 34）表明「very deep」（2017 年指 **超过 10 层**）网络在不平衡数据上远优于较浅网络。
- 观点张力：随着网络容量变大，有人认为若真实世界本就不平衡，好模型应**学会建模这种不平衡**而非「修正」它；但做到这点很难，故仍需专门训练技术。综述推荐 Johnson & Khoshgoftaar 2019。

> [!note] 选对评估指标：准确率陷阱（p126–p127）
> 二分类 `CANCER`（正类） vs `NORMAL`（负类），90% 数据为 NORMAL，共 1,000 例：

> Table 4-4. Model A's confusion matrix; model A can detect 10 out of 100 CANCER cases（p126，照录）
> | Model A | Actual CANCER | Actual NORMAL |
> |---|---|---|
> | Predicted CANCER | 10 | 10 |
> | Predicted NORMAL | 90 | 890 |
>
> Table 4-5. Model B's confusion matrix; model B can detect 90 out of 100 CANCER cases（p126，照录）
> | Model B | Actual CANCER | Actual NORMAL |
> |---|---|---|
> | Predicted CANCER | 90 | 90 |
> | Predicted NORMAL | 10 | 810 |
>
> **A 与 B 的 accuracy 都是 0.9**（`(10+890)/1000` vs `(90+810)/1000`），但 B 能检出 90/100 癌症、A 只检出 10/100；逐类 accuracy 上，A 在 CANCER 类仅 **10%**，B 为 **90%**。

> [!note] Table 4-6. TP/FP/FN/TN 定义（p127，照录）与公式
> | | Predicted Positive | Predicted Negative |
> |---|---|---|
> | Positive label | True Positive (hit) | False Negative (type II error, miss) |
> | Negative label | False Positive (type I error, false alarm) | True Negative (correct rejection) |
>
> $$\text{Precision} = \frac{\text{True Positive}}{\text{True Positive} + \text{False Positive}},\quad \text{Recall} = \frac{\text{True Positive}}{\text{True Positive} + \text{False Negative}},\quad F1 = \frac{2 \times \text{Precision} \times \text{Recall}}{\text{Precision} + \text{Recall}}$$

> 三者是**非对称指标**，值随「哪个类被当作正类」改变：A 以 CANCER 为正时 F1 = **0.17**，以 NORMAL 为正时 F1 = **0.95**。截至 2021 年 7 月 `scikit-learn.metrics.f1_score` 的 `pos_label` 默认为 `1`，可改为 `0`（脚注 35）。

> [!note] Table 4-7. Both models have the same accuracy even though one model is clearly superior（p127，照录）
> | | CANCER (1) | NORMAL (0) | Accuracy | Precision | Recall | F1 |
> |---|---|---|---|---|---|---|
> | Model A | 10/100 | 890/900 | 0.9 | 0.5 | 0.1 | 0.17 |
> | Model B | 90/100 | 810/900 | 0.9 | 0.5 | 0.9 | 0.64 |

- **ROC 与 AUC**（p127–p128）：输出概率 > 0.5 判正、≤ 0.5 判负；扫阈值画 **TPR（= recall）vs FPR（误报概率）** 得 ROC 曲线，完美模型 recall = 1.0、曲线是顶部直线，越接近该线越好；**AUC** 为曲线下面积，越大越好（Figure 4-9）。
- Davis & Goadrich（ICML 2006，脚注 36）指出 ROC 与 F1/recall 一样只关注正类、不显示负类表现，建议改画 **Precision-Recall Curve**，在重度不平衡任务上信息量更大。

> [!info] 建议复习原书图表：第 128 页 - Figure 4-9 ROC curve
> 核心结论：ROC 通过扫阈值展示 TPR 与 FPR 的权衡、AUC 度量整体排序质量；但重度不平衡时 Precision-Recall 曲线更能反映少数类表现。

> [!warning] 两个必考陷阱
> ① accuracy 在不平衡下被多数类主导，两个临床表现天差地别的模型可同为 0.9；② F1/precision/recall 依赖 **pos_label 选谁**，报指标前必须声明正类。

> [!note] 数据层方法：重采样（resampling，p129–p130）
> - **Oversampling**：增加少数类实例（最简单是随机复制 minority 直到比例满意）；**Undersampling**：删除多数类实例（最简单是随机删除）（Figure 4-10，改编自 Rafael Alencar，脚注 37）。
> - **Tomek links**（1976，脚注 38）：找距离很近的异类样本对，删掉每对中的多数类样本；让决策边界更清晰，但模型无法学到真实边界的微妙之处，鲁棒性可能变差。
> - **SMOTE（Synthetic Minority Over-sampling Technique）**（Chawla et al., *JAIR* 16:341–378, 2002，脚注 39）：对少数类现有数据点做**凸组合**（脚注 40：「convex」近似「linear」）合成新少数类样本。
> - **维度限制**：SMOTE 与 Tomek links 仅在**低维数据**上被证明有效；Near-Miss、one-sided selection（脚注 41）等需计算实例间或实例到决策边界的距离，在高维特征空间（如大神经网络）中昂贵或不可行。
> - **进阶两法**：① **two-phase learning**（Lee et al., ICIP 2016，脚注 42）：先在重采样数据上训练（把大类随机欠采样到每类只剩 `N` 个），再在**原始数据**上微调；② **dynamic sampling**（Pouyanfar et al., MIPR 2018，脚注 43）：训练过程中**过采样表现差的类别、欠采样表现好的类别**，让模型少看已学会的、多看未学会的。

> [!warning] 重采样三条红线（p130）
> ① **绝不在重采样后的数据上评估模型**，否则会对重采样分布过拟合；② 欠采样有**丢失重要数据**的风险；③ 过采样有**对训练数据过拟合**的风险，尤其是简单复制少数类样本时。

> [!info] 建议复习原书图表：第 129 页 - Figure 4-10
> 核心结论：欠采样删多数、过采样补少数，二者都在人为改变训练分布以缓解学习难度，因此评估必须回到原始分布。

> [!note] 算法层方法：改损失函数（p130–p133）
> 保持训练数据分布不变，改算法（多通过改 loss）。设 $L(x;\theta)$ 为样本 $x$ 在参数 $\theta$ 下的损失，$N$ 为总训练样本数，常规平均损失为：
> $$L(X;\theta) = \sum_x \frac{1}{N} L(x;\theta)$$
> 它对所有样本等权，但错判代价可能相差很大。三种改法：
>
> 1. **Cost-sensitive learning（代价敏感学习）**（Elkan, IJCAI 2001，脚注 44）：用代价矩阵 $C_{ij}$ 指定「类 $i$ 被判为类 $j$」的代价，$i=j$ 通常为 0；若把 POSITIVE 判成 NEGATIVE 的代价是反方向的 **2 倍**，则令 $C_{10} = 2 C_{01}$。
>
> Table 4-8. Example of a cost matrix（p131，照录）
> | | Actual NEGATIVE | Actual POSITIVE |
> |---|---|---|
> | Predicted NEGATIVE | C(0, 0) = C00 | C(1, 0) = C10 |
> | Predicted POSITIVE | C(0, 1) = C01 | C(1, 1) = C11 |
>
> $$L(x;\theta) = \sum_j C_{ij} P(j|x;\theta)$$
> 缺点：**必须手工定义代价矩阵**，且因任务与尺度而异。
>
> 2. **Class-balanced loss（类别平衡损失）**：朴素版让类权重与样本数成反比（$N$ 为总样本数）：
> $$W_i = \frac{N}{\text{number of samples of class } i},\qquad L(x;\theta) = W_i \sum_j P(j|x;\theta)\,\text{Loss}(x,j)$$
> 其中 $\text{Loss}(x,j)$ 可为交叉熵或其他损失。更精细版本考虑样本间重叠 → **基于 effective number of samples 的 class-balanced loss**（Cui et al., CVPR 2019，脚注 45）。
>
> 3. **Focal loss**（Lin et al., *Focal Loss for Dense Object Detection*, arXiv 2017-08-07，脚注 46）：让「判对概率更低」的难样本获得更高权重，促使模型聚焦尚未学会的样本；Figure 4-11 图注称 focal loss（FL）训练的模型比交叉熵（CE）显示更低的 loss 值（改编自 Lin et al.）。
>
> 另有集成方法（ensembles）实证上有帮助（Galar et al., *IEEE TSMC-C* 42(4):463–484, 2012，脚注 47），但作者未放入本节，因使用 ensemble 通常不是为了解决类别不平衡，详见第 6 章。

> [!warning] 原文未给 focal loss 公式
> 正文只定性说明「判对概率低 → 权重高」，公式放在 Figure 4-11 图中，而语料仅有图注无图像；故此处**不补写公式**，复习时须回原书第 112 页（PDF p132）附近看图。

> [!info] 建议复习原书图表：第 133 页 - Figure 4-11
> 核心结论：focal loss（FL）通过加重难样本权重，相较交叉熵（CE）降低训练损失并让模型聚焦难例（来源：改编自 Lin et al.）。

### Data Augmentation（p133）

> [!abstract] [[数据增强]]三类手段（p133–p134）
> 数据增强用于增加训练数据量：传统上用于数据稀缺领域（如医学影像），近年即便数据充足也能提升对噪声与对抗攻击的鲁棒性；已是 CV 标准步骤并进入 NLP。技术强依赖数据格式（图像操作 ≠ 文本操作），分三类：**简单保标签变换（simple label-preserving transformations）**、**扰动（perturbation，即「加噪声」）**、**数据合成（data synthesis）**，每类各给 CV 与 NLP 例子。

#### Simple Label-Preserving Transformations（p134）

- **CV**：随机裁剪（cropping）、翻转（flipping）、旋转（rotating）、水平/垂直反转（inverting）、擦除局部（erasing part of the image）等，前提是**标签不变**（「旋转后的狗仍是狗」）。PyTorch、TensorFlow、Keras 均内置支持。
- AlexNet 论文（Krizhevsky et al., 2012，脚注 48）原话：「The transformed images are generated in Python code on the CPU while the GPU is training on the previous batch of images. So these data augmentation schemes are, in effect, **computationally free**.」
- **NLP**：随机把某词替换为相似词（同义词词典，或词嵌入空间中距离相近的词），假设不改变语义与情感。

> [!note] Table 4-9. Three sentences generated from an original sentence（p134，照录）
> | | |
> |---|---|
> | Original sentence | I'm so happy to see you. |
> | Generated sentences | I'm so glad to see you. |
> | | I'm so happy to see y'all. |
> | | I'm very happy to see you. |
>
> 这类增强是**快速把训练数据翻倍或翻三倍**的简便办法。

> [!warning] 保标签是硬前提
> 情感分析里把 `happy` 换成 `sad`、或医学影像里翻转破坏左右解剖语义，都会引入错标签；「相似词」必须由同义词典/近邻嵌入并保证语义情感不变。

#### Perturbation（p134）

- 扰动同样是保标签操作，但因其也常被用来**欺骗模型给出错误预测**，作者单列一节（p134）。神经网络对噪声敏感：**Su et al.（One Pixel Attack, *IEEE TEVC* 23(5):828–841, 2019，脚注 49）** 证明仅改 **1 个像素**即可让 **67.97%** 的 Kaggle CIFAR-10 测试自然图像与 **16.04%** 的 ImageNet 测试图像被误分类（Figure 4-12，三模型 AllConv、NiN、VGG；p135）。
- 用欺骗性数据诱使网络误判称 **adversarial attacks（对抗攻击）**；随图像分辨率升高，攻击成功率被进一步放大。把带噪样本加入训练集可帮助模型识别已学决策边界的薄弱点：噪声可来自**随机加噪**或**搜索策略**；Moosavi-Dezfooli 等（DeepFool, CVPR 2016，脚注 52）寻找以高置信造成误分类所需的**最小噪声注入**；此增强称 **adversarial augmentation**（Miyato et al., Virtual Adversarial Training, *IEEE TPAMI* 2017，脚注 53）。
- **NLP 差异**：图像加随机像素后仍像熊，但给句子随机加字符会变乱码 → 对抗增强在 NLP 较少见，扰动仍用于提升鲁棒性。**BERT** 的做法（脚注 54）：每个序列随机选 **15%** 的 tokens，再从中选 **10%** 替换为随机词 → 即 **1.5%** 的全部 token 可能语义荒谬；例 `"My dog is hairy"` → `"My dog is apple"`。消融实验显示这小比例随机替换带来小幅性能提升。第 6 章还会讲扰动如何用于**评估**模型性能。

> [!info] 建议复习原书图表：第 135 页 - Figure 4-12
> 核心结论：AllConv、NiN、VGG 三个模型在改 1 个像素前后预测标签即发生变化（来源：Su et al.），说明神经网络决策边界对极小扰动脆弱，从而需要对抗增强。

> [!warning] 数字别记混
> 67.97% 对应 **CIFAR-10 测试集**，16.04% 对应 **ImageNet 测试集**；BERT 的 15% 是「被选中 token 比例」，10% 是「被选中者中被随机替换的比例」，乘积才是全部 token 的 **1.5%**。

#### Data Synthesis（p136）

- 动机：采集数据贵、慢且有隐私顾虑，若能合成训练数据最理想；目前**远不能合成全部训练数据**，但可合成一部分来提升性能（p136）。
- **NLP 模板法**（p137）：聊天机器人团队用模板冷启动，如 `"Find me a [CUISINE] restaurant within [NUMBER] miles of [LOCATION]"`；配齐菜系列表、合理数字（如不会搜 **1,000 miles** 以外的餐厅）、以及每个城市的地点（home、office、landmarks、exact addresses），单个模板即可生成数千条训练 query。

> [!note] Table 4-10. Three sentences generated from a template（p137，照录）
> | | |
> |---|---|
> | Template | Find me a [CUISINE] restaurant within [NUMBER] miles of [LOCATION]. |
> | Generated queries | Find me a Vietnamese restaurant within 2 miles of my office. |
> | | Find me a Thai restaurant within 5 miles of my home. |
> | | Find me a Mexican restaurant within 3 miles of Google headquarters. |

- **CV：mixup**（Zhang et al., *mixup: Beyond Empirical Risk Minimization*, ICLR 2018，脚注 55）——把离散标签样本组合成**连续标签**新样本：DOG 编码 0、CAT 编码 1，由 $x_1$（DOG）与 $x_2$（CAT）生成：
$$x' = \gamma x_1 + (1-\gamma)x_2$$
其标签为 $\gamma \times 0 + (1-\gamma)\times 1$。作者证明 mixup 可**提升泛化、减少对损坏标签的记忆、增强对抗样本鲁棒性、稳定 GAN 训练**。
- **神经网络合成数据**（p137）：活跃研究但**尚未在生产中普及**；Sandfort 等（*Scientific Reports* 9(1):16884, 2019，脚注 56）把 **CycleGAN** 生成的图像加入原训练集，显著提升 CT（computed tomography）分割任务性能。CV 增强综述：Shorten & Khoshgoftaar 2019「A Survey on Image Data Augmentation for Deep Learning」。

> [!tip] 三类增强一句话区分
> 保标签变换＝改外观不改语义（裁剪/旋转/同义替换）；扰动＝加噪以增强鲁棒性（对抗样本、BERT 随机 token 替换）；数据合成＝造新样本与新标签（模板、mixup 连续标签、CycleGAN）。

### Summary（p138）

1. 训练数据仍是现代 ML 算法的基础；算法再聪明，**数据差则性能差**，值得投入时间精心整理与创造训练数据（p138）。
2. 先按目标选[[采样]]方法（非概率 vs 随机），决定哪些数据进入训练（p138）。
3. 多数生产算法为监督式，标签获取是核心环节；[[自然标签]]（如配送时间估计、推荐系统）常见但**通常有延迟**，其反馈循环长度是关键参数；公司往往更倾向从有自然标签的任务起步（p138）。
4. 无自然标签时依赖人工标注，但手标贵且慢；替代方案为**弱监督、半监督、迁移学习、主动学习**（p138）。
5. [[类别不平衡]]是现实常态；应对手段从**选对指标**到**重采样改数据分布**，再到**改损失函数让模型关注特定样本**（p138）。
6. 最后以[[数据增强]]提升 CV 与 NLP 模型的性能与泛化；下一步是从训练数据中做[[特征工程]]（第 5 章）（p138）。

#### 复习检查清单

- [ ] 1. 为什么作者用「training data」而非「training dataset」？采样在 ML 生命周期的三个环节是什么？为何「数据充满偏差」？（p101–p102）
- [ ] 2. 四类非概率采样的定义各是什么？语言建模、情感分析、自动驾驶三个例子的具体采样偏差分别是什么？（p103–p104）
- [ ] 3. 简单随机采样为何会漏掉 0.01% 稀有类（抽 1% 时）？分层采样如何规避、在多标签任务上为何不可行？（p104–p105）
- [ ] 4. 加权采样如何修正「25% 红 / 75% 蓝 vs 真实 50/50」？默写 `random.choices` 示例；weighted sampling 与 sample weights 的区别是什么？（p105–p106）
- [ ] 5. 默写蓄水池采样三步伪代码，写出第 n 个元素入池概率与被保留概率 k/n，并解释「随时可停」的含义。（p106–p107）
- [ ] 6. 重要度采样的公式、proposal distribution 的支撑集条件，以及策略型 RL 中「旧策略回报重加权」的例子是什么？（p107）
- [ ] 7. 手工标注的「贵、隐私、慢」三组具体数字是什么？Karpathy 关于标注团队的反问是什么？2 类改 3 类情绪模型为什么会让旧模型持续退化？（p108–p109）
- [ ] 8. Table 4-1 三位标注员找到的实体数各是多少？如何靠「最长子串」规则和标注员培训减少分歧？data lineage 事故中 100K→+1M 为何反而变差？（p109–p110）
- [ ] 9. 什么是自然标签与 behavioral labels？86 家公司 63% 的调研结果该如何正确解读？implicit 与 explicit label 的区别是什么？（p111–p112）
- [ ] 10. 反馈循环长度的定义是什么？举出分钟/小时/周三种例子；点击 vs 购买反馈的取舍、Twitter 广告「5 分钟 vs 数小时」如何导致 CTR 低估、欺诈检测的 1–3 个月争议窗口说明了什么？（p112–p114）
- [ ] 11. 默写 Table 4-2 四类缺标签替代方案的 How 与是否需要 ground truths；Snorkel 的 LF 代码与四类启发式是什么？（p114–p115）
- [ ] 12. 默写 Table 4-3 程序化标注相对手工标注的四条优势；Stanford Medicine 案例中 8 小时 vs 近一年、18/20 个 LF、复用 6 个 LF 各对应什么？（p116–p117）
- [ ] 13. 半监督的三种方法及必需前提是什么？「评估集大小」的两难与常见做法是什么？迁移学习中 zero-shot 与 fine-tuning、GPT-3 数千万美元训练成本说明了什么？（p118–p121）
- [ ] 14. 主动学习的不确定性准则与 query-by-committee 如何工作？Figure 4-7 的 400/30/70%/90% 分别是什么？三种数据 regime 是什么？（p121–p122）
- [ ] 15. 类别不平衡的三个成因及医疗账单 95 分位的回归例子是什么？为什么「总输出多数类」可得 99.99% accuracy？欺诈 6.8¢/$100、简历 98% 淘汰、邮件 85% 垃圾邮件各自说明什么？（p122–p125）
- [ ] 16. Model A 与 Model B 的混淆矩阵、共同 accuracy 0.9、CANCER 为正类时的 P/R/F1 各是多少？默写 TP/FP/FN/TN 与 P/R/F1 公式；ROC/AUC 与 Precision-Recall 曲线的取舍是什么？（p126–p128）
- [ ] 17. 重采样（过采样/欠采样、Tomek links、SMOTE、two-phase learning、dynamic sampling）各做什么？三条红线是什么？为何 Tomek/SMOTE 仅证实在低维有效？（p129–p130）
- [ ] 18. 默写代价敏感的 $C_{ij}$、class-balanced 的 $W_i=N/(\text{class } i \text{ 样本数})$ 与加权损失公式；focal loss 的机制及其公式为何在本笔记中未写出？（p130–p133）
- [ ] 19. 三类数据增强各是什么？AlexNet「computationally free」原话、Table 4-9 三句生成文本、Su et al. 单像素攻击的两个百分比、BERT 的 15%×10%=1.5% 各是什么？（p133–p135）
- [ ] 20. mixup 公式与其四条收益是什么？Table 4-10 模板生成的三条 query、CycleGAN 在 CT 分割上的结果分别说明什么？（p136–p137）

## 第 5 章 Feature Engineering（p139）

> [!abstract] 全章主线（p139–p167）
> 本章按「[[特征工程]]为何仍不可替代 → 六类常见特征操作 → [[数据泄漏]]的成因与检测 → 好特征的两条判据（[[特征重要性]]与[[特征泛化]]）」展开。作者立场：2014 年 Facebook 广告点击预测论文已指出**「有正确的特征」是模型开发中最重要的事**，其收益通常大于调参等算法技巧；SOTA 架构配上糟糕特征照样表现差（p139）。文末强调：数据和特征工作**只要模型还在生产就永不会结束**（p167）。

> [!tip] 本章定位与复习建议（p139）
> 与第 4 章（训练数据）、第 10 章（feature store）分工：feature store 属于支撑多个 ML 应用的基础设施，故放到第 10 章；本章聚焦「选什么信息、怎么把信息变成模型可用的格式」（p139、p142）。复习时优先背**三类缺失机制、三种缩放公式、哈希技巧、四类[[数据泄漏]]（含成因表）、覆盖度 vs 值分布**，再过一遍章末 9 条 best practices（p166–p167）。

> [!warning] 页码口径与语料图表说明（p139–p167）
> ① 正文交叉引用（如「see page 135」「page 126」）用的是**原书印刷页码**，与 PDF 物理页码相差 **+20**（书页 119 = PDF p139，书页 135 = PDF p155，书页 126 = PDF p146，书页 147 = PDF p167）。本笔记标题与正文一律用 **PDF 页码 pXX**。② 语料含 Figure 5-1 ~ 5-10 与 Table 5-1 ~ 5-3 的图注/表格文本，**不含图像本身**；所有 `[!info]` 图表索引均如实标注「仅含图注，图未提取」，核心结论只依据图注与相邻正文。

### Learned Features Versus Engineered Features（p140）

> [!note] 深度学习 ≠ 不必做[[特征工程]]（p140–p142）
> 深度学习有时被称为 *feature learning*（脚注 1：Loris Nanni、Stefano Ghidoni、Sheryl Brahnam, "Handcrafted vs. Non-handcrafted Features for Computer Vision Classification", *Pattern Recognition* 71, Nov 2017: 158–72）。但① 远未到所有特征都能自动化的程度；② **截至写作时，生产中的大多数 ML 应用并不是深度学习**（p140）。

**垃圾评论分类的手工特征流程（p140–p141）**

1. 经典 NLP 预处理：词形还原（lemmatization）、展开缩写（expanding contractions）、去标点、全小写；再切 n-gram（$n$ 可取 1、2）。n-gram 是文本中连续的 $n$ 个项（音素、音节、字母或词）。
2. 具体例子："I like food" 的词级 1-grams 为 `["I", "like", "food"]`，2-grams 为 `["I like", "like food"]`；取 $n=1,2$ 时特征集为 `["I", "like", "food", "I like", "like food"]`（p140）。
3. 建词表把每个 n-gram 映射到索引，帖子转成计数向量："I like food" 在 7 个 n-gram 的词表下编码为 `[1, 1, 0, 1, 1, 0, 1]`，每个元素是对应索引 n-gram 出现次数（p141）。

> [!info] 建议复习原书图表：第 141 页 - Figure 5-1（语料仅含图注，图未提取）
> 图注：*An example of techniques that you can use to handcraft n-gram features for your text*。核心结论：**文本特征工程是「预处理 → n-gram 抽取 → 词表索引 → 计数向量」的多步人工流水线**，依赖 NLP 与语种领域知识，迭代过程脆弱（漏做一步或某步效果差就得回退重来，p141–p142）。

| 索引（Table 5-1, p141） | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| 1-gram / 2-gram | I | like | good | food | I like | good food | like food |
| "I like food" 计数 | 1 | 1 | 0 | 1 | 1 | 0 | 1 |

> [!note] 深度学习的替代与仍需人工的部分（p142–p143）
> - **被自动化**：不必再纠结词形还原、标点、停用词，只需 tokenization → 建词表 → 转 one-hot/向量，由模型自己学特征；图像也可直接输入原始像素。
> - **仍需人工**：判断「用哪些信息、如何抽成模型可用格式」。垃圾评论例子除文本外还可取三类信息（见下表）；TikTok 下一个视频推荐的特征数可达**数百万**；欺诈交易检测需要银行与反欺诈领域专家（subject matter expertise）。

| 信息来源（p142） | 具体特征示例 |
|---|---|
| 评论本身 | upvotes / downvotes 数 |
| 发评论的用户 | 账号创建时间、发帖频率、该用户获得的 upvotes / downvotes |
| 评论所在 thread | 浏览量（热门 thread 更容易招来垃圾评论） |

> [!info] 建议复习原书图表：第 143 页 - Figure 5-2（语料仅含图注，图未提取）
> 图注：*Some of the possible features about a comment, a thread, or a user to be included in your model*。核心结论：**[[特征工程]]的难点不在「怎么算」，而在「从评论/用户/帖子上下文里挑出哪些信号」**——这些跨实体特征正是深度学习不会替你自动想到的。

### Common Feature Engineering Operations（p143）

六类高频操作：**缺失值处理、缩放、离散化、类别特征编码、[[特征交叉]]、位置/[[位置编码]]**（p143）。作者说明这份清单远非完备，但覆盖最常见且有用的起点。

#### Handling Missing Values（p143）

> [!warning] 面试高频点（p143，脚注 2）
> 作者原话：面试中候选人对「给定数据集如何处理缺失值」的把握程度，与其日后实际工作表现高度相关。**先判断缺失机制，再选删除还是填充**，不要一上来就 `dropna()`。

**三类缺失机制（p144，以 Table 5-2 买房预测为例）**

| 类型 | 全称 | 定义 | Table 5-2 中的例子 |
|---|---|---|---|
| **MNAR** | Missing not at random | 缺失原因与**真值本身**有关 | 高收入者更不愿披露收入 → 未报告者的收入往往高于报告者 |
| **MAR** | Missing at random | 缺失原因不是真值本身，而是**另一个已观测变量** | Gender "A" 的受访者常不填年龄（该群体不愿透露年龄） |
| **MCAR** | Missing completely at random | 缺失**无任何模式**，与真值和其他变量都无关 | "Job" 列偶尔忘记填；作者强调这类**非常罕见**，通常都有原因，应调查 |

**Table 5-2. Example data for predicting house buying in the next 12 months（p144，按原文照录，空白即原文缺失）**

| ID | Age | Gender | Annual income | Marital status | Number of children | Job | Buy? |
|---|---|---|---|---|---|---|---|
| 1 |  | A | 150,000 |  | 1 | Engineer | No |
| 2 | 27 | B | 50,000 |  |  | Teacher | No |
| 3 |  | A | 100,000 | Married | 2 |  | Yes |
| 4 | 40 | B |  |  | 2 | Engineer | Yes |
| 5 | 35 | B |  | Single | 0 | Doctor | Yes |
| 6 |  | A | 50,000 |  | 0 | Teacher | No |
| 7 | 33 | B | 60,000 | Single |  | Teacher | No |
| 8 | 20 | B | 10,000 |  |  | Student | No |

> [!note] 删除策略的两条路径与其代价（p145）
> | 策略 | 做法与原文阈值 | 风险 |
> |---|---|---|
> | 列删除 | "Marital status" 缺失 **>50%** 就想删列 | 可能丢掉强相关信号：已婚夫妇比单身者更可能买房（脚注 3：Rachel Bogardus Drew, "3 Facts About Marriage and Homeownership", Joint Center for Housing Studies of Harvard University, 2014-12-17） |
> | 行删除 | 仅适用于 **MCAR 且缺失样本很少**（如 **<0.1%**）；若会删掉 **10%** 就别做 | MNAR 时「缺失本身是信号」（缺收入可能意味着高收入 → 更可能买房）；MAR 时删掉所有缺 Age 的样本会删掉全部 Gender A（表中 3 个 A 全缺 Age），模型无法服务 A 群体并引入偏差 |

> [!note] [[缺失值填充]]策略与「0 值陷阱」（p145–p146）
> 1. **默认值**：Job 缺失填空字符串 `""`。
> 2. **集中趋势统计量**：均值 / 中位数 / 众数；如 7 月气温缺失，填「7 月气温的中位数」而非全局中位数。
> 3. **作者亲历事故**：App 前端不再要求用户输入年龄，缺失年龄被填成 `0`，而**训练时模型从未见过年龄 0**，于是输出垃圾预测。
> 4. **通用原则**：避免用「可能的真实值」填充，如把「子女数」缺失填 `0`——0 本身是可能值，会混淆「信息缺失的人」与「确实没孩子的人」。

> [!warning] 没有完美的缺失值处理（p146）
> 删除有信息损失与放大偏差的风险；填充有注入自身偏差、加噪、甚至引发[[数据泄漏]]的风险（见 p155）。若均值/中位数用到了 test split 的统计量，就是泄漏（p158）。因此做法是**先 split、只用 train split 的统计量填充所有 split**（p166）。

#### Scaling（p146）

- **动机**（p146）：Table 5-2 中 Age 取值 **20–40**，Annual Income 取值 **10,000–150,000**；模型只把它们当数字看，150,000 远大于 40 便可能被赋予更高权重，与真实预测力无关。脚注 4：作者曾靠特征缩放把模型性能提升**近 10%**；对梯度提升树、逻辑回归等经典算法尤其关键，不做可能输出胡言乱语。

$$
x' = \frac{x - \min x}{\max x - \min x} \quad (\text{缩放到 }[0,1]，\ min \to 0，\ max \to 1)
$$

$$
x' = a + (b-a)\frac{x - \min x}{\max x - \min x} \quad (\text{缩放到任意 }[a,b])
$$

> [!note] 缩放/标准化的选择与公式（p147）
> | 方法 | 公式 | 适用条件与作者经验 |
> |---|---|---|
> | Min-Max 归一化 | 见上式 $[0,1]$ 或 $[a,b]$ | 不对分布作假设；作者实测 **$[-1,1]$ 通常比 $[0,1]$ 更好** |
> | [[特征缩放]]·标准化 | $x' = \dfrac{x - \bar{x}}{\sigma}$（$\bar{x}$ 为均值，$\sigma$ 为标准差）| 怀疑变量近似正态分布时，使其**零均值、单位方差** |
> | Log transformation | $x \mapsto \log x$ | 缓解**偏态分布（skewed distribution）**；脚注 5：Changyong Feng 等, "Log-Transformation and Its Implications for Data Analysis", *Shanghai Archives of Psychiatry* 26(2), Apr 2014: 105–9 |

> [!warning] 关于 log 变换与全局统计量的两个坑（p147–p148）
> ① log 变换并非总有效，且要警惕**基于 log 变换后的数据做分析、却当成原始数据解释**（p147，脚注 5）。② 缩放依赖**全局统计量**（min/max/mean）：训练时算好，推理时复用；**这是[[数据泄漏]]的常见来源**，且若新数据与训练数据分布显著漂移，旧统计量会失效，因此需要**经常重训**（p148）。

> [!info] 建议复习原书图表：第 148 页 - Figure 5-3（语料仅含图注，图未提取）
> 图注：*In many cases, the log transformation can help reduce the skewness of your data*。核心结论：**log 变换把长尾偏态压向更对称的分布**，从而缓解模型对偏态特征的适应困难，但「in many cases」意味着并非万能（p147）。

#### Discretization（p148）

> [!note] [[分箱]]（quantization / binning）的机制（p148–p149）
> - **问题**：训练只见 `150,000`、`50,000`、`100,000` 等年收入；推理遇到 `9,000.50`，模型只知道它与 `10,000` 不同，却不懂两者实际几乎一样。
> - **做法**：把连续特征（也可用于离散特征）划入桶，让模型只学少数几类，**在训练数据有限时更有帮助**。
> - **收入三桶（p148–p149）**：Lower income `< $35,000/年`；Middle income `$35,000–$100,000/年`；Upper income `> $100,000/年`。
> - **年龄六桶（p149，Age 本身是离散变量仍可分箱）**：`< 18`、`18–22`、`22–30`、`30–40`、`40–65`、`> 65`。

> [!warning] 边界不连续性与作者态度（p149）
> 分箱在边界制造人为跳变：`$34,999` 与 `$35,000` 被当成完全不同，而 `$35,000` 与 `$100,000` 反而同类。选边界可用直方图、常识、基本分位数、领域专业知识。作者明言「为完整性而收录，**实践中很少发现分箱真的有帮助**」（p148）。

#### Encoding Categorical Features（p149）

- **静态类别**（年龄/收入档等）：类别数与集合事先已知，直接给每类一个编号即可（p149）。
- **动态类别的翻车链（Amazon 品牌，p149–p150）**：2019 年 Amazon 已有**超过 200 万**品牌（脚注 6：Marketplace Pulse, "Two Million Brands on Amazon", 2019-06-11）→ 编码为 `0` 到 `1,999,999` → 历史测试集表现惊艳 → 上线 **1%** 流量即因未见品牌无法编码而崩溃 → 加 `UNKNOWN = 2,000,000` → 训练集没见过 `UNKNOWN`，新品牌商品完全不被推荐、卖家投诉 → 改为只编码**前 99% 热门品牌**，后 **1%** 归 `UNKNOWN`（训练集里出现 `UNKNOWN`）→ 约 **1 小时**后推荐 CTR 暴跌：这一小时新加入 **20 个**品牌（新奢侈品牌、可疑山寨品牌、老牌品牌）全被当成训练里的冷门品牌同等对待。同样问题也见于新账号、新品类、新域名、新餐厅、新公司、新 IP 地址（p150）。

> [!note] [[哈希技巧]]（hashing trick）（p150–p152）
> | 要点 | 原文细节 |
> |---|---|
> | 来源 | Vowpal Wabbit（Microsoft 开发）推广；脚注 7 Wikipedia "Feature hashing"；脚注 8 Lucas Bernardi, "Don't Be Tricked by the Hashing Trick", Booking.com, 2018-01-10 |
> | 机制 | 用哈希函数为类别生成哈希值作为索引；**可预先指定哈希空间大小**，无需事先知道类别总数 |
> | 例子 | **18 bits** → $2^{18} = 262{,}144$ 个可能值，任何已见/未见类别都映射到 `0`–`262,143` |
> | 冲突（collision） | 两类共用同一索引；但冲突是**随机的**，新品牌可与任意已有品牌冲突，而非像 `UNKNOWN` 那样固定与冷门品牌同类 |
> | 实测影响 | Booking.com：**即使 50% 特征发生冲突，性能损失不到 0.5%**（log loss 增加 <0.5%） |
> | 缓解/增强 | 加大哈希空间；选用**局部敏感哈希（locality-sensitive hashing）**让相似类别（如名字相近的网站）映射到邻近值 |
> | 生态 | Vowpal Wabbit 的核心，scikit-learn、TensorFlow、gensim 均含；特别适合**持续学习（continual learning，第 9 章）**中不断到来的新类别 |

> [!info] 建议复习原书图表：第 151 页 - Figure 5-4（语料仅含图注，图未提取）
> 图注：*A 50% collision rate only causes the log loss to increase less than 0.5%. Source: Lucas Bernardi*。核心结论：**哈希冲突的破坏力远小于直觉**，[[哈希技巧]]用「可控维度的随机冲突」换取「无需维护无限增长的类别词表 + 优雅处理未见类别」，这是它在工业界被广泛采用的根本原因（p151–p152）。

> [!warning] 学术偏见与工业现实（p152）
> 因为是 trick，学术界常嫌其 hacky、不写入 ML 课程；但工业界广泛使用正说明其有效。另注意：**不能靠把新类别塞进几个手工桶来解决**——作者反问「怎么把新用户账号分到不同组？」（p150）。

#### Feature Crossing（p152）

> [!note] [[特征交叉]]的机制与适用模型（p152）
> 组合两个或更多特征生成新特征，用于建模**非线性关系**。例：怀疑婚姻状态与子女数存在非线性交互，合成 `marriage and children`：

**Table 5-3. Example of how two features can be combined to create a new feature（p152，原文照录）**

| Marriage | Children | Marriage and children |
|---|---|---|
| Single | 0 | Single, 0 |
| Married | 2 | Married, 2 |
| Single | 1 | Single, 1 |
| Single | 0 | Single, 0 |
| Married | 1 | Married, 1 |

- 对**学不会或不擅长学非线性关系**的模型至关重要：线性回归、逻辑回归、树模型；对神经网络没那么重要，但显式交叉偶尔能加速其学习非线性关系。
- 显式特征交互的成功模型族：**DeepFM**（Huifeng Guo 等, IJCAI 2017）与 **xDeepFM**（Jianxun Lian 等, arXiv 2018），用于推荐系统与 CTR 预测（脚注 9）。

> [!warning] 组合爆炸、过拟合与原文笔误（p152）
> ① 若特征 A 有 100 个可能值、特征 B 有 100 个可能值，交叉后新特征有 $100 \times 100 = 10{,}000$ 个可能值 → 需要**远多得多的数据**才能学全，且**容易过拟合**。② 原文写「feature B has 100 possible **features**」系笔误，按上下文与乘积式应为「100 possible **values**」，此处如实标注。

#### Discrete and Continuous Positional Embeddings（p153）

> [!note] [[位置编码]]为什么必须显式给出（p153）
> - 由 Vaswani 等 2017《Attention Is All You Need》引入深度学习界，现已成为 CV 与 NLP 的标准数据工程技术。
> - 语言模型例子：根据前文预测下一个 token（word / character / subword），实际序列长度可达 **512** 或更长；为讲清原理，简化为词级 token、序列长 **8**，例如 "Sometimes all I really want to do is" → 预测下一词。
> - **RNN** 按序处理，词序被隐式输入；**Transformer 并行处理**，必须显式注入位置，否则 "a dog bites a child" 与 "a child bites a dog" 无法区分。

> [!warning] 为什么不能直接把 0,1,…,7 或 [0,1] 缩放值喂进去（p153–p154）
> 绝对位置 `0, 1, 2, …, 7` **不是单位方差**，神经网络对这类输入表现不好（呼应 Scaling）；若缩放到 `[0,1]` 变成 `0, 0.143, 0.286, …, 1`，相邻位置差太小，**网络难以学会区分**。于是改用与词嵌入同维度的向量表示位置。

> [!note] 嵌入基础与两种位置嵌入（p153–p155）
> - **Embedding**：表示一个数据片的向量；同一算法为某类数据生成的所有可能 embedding 构成 *embedding space*，同空间向量维度相同。除词嵌入外，Criteo/Coveo 有商品嵌入（脚注 10：Vasile 等, "Meta-Prod2Vec", arXiv 2016-07-25；Coveo "Product Embeddings and Vectors"），Pinterest 有图像、图、query、用户的嵌入（脚注 11：Andrew Zhai, "Representation Learning for Recommender Systems", 2021-08-15）；多模态通用嵌入是研究热点。
> - **Learned（可学习）离散位置嵌入**：像词嵌入一样建矩阵，列数 = 位置数（本例 8 列，位置 0–7）；**位置嵌入维度通常与词嵌入相同以便相加**，例如位置 0 的 "food" = `word_embedding("food") + position_embedding(0)`；随模型权重更新而变。截至 **2021 年 8 月**，Hugging Face 的 BERT 即如此实现。
> - **Fixed（固定）位置嵌入**：每个位置是 $S$ 维向量，各元素由预设函数（通常 sine/cosine）算出；原 Transformer 论文规定**偶数索引用 sine、奇数用 cosine**；是 **[[傅里叶特征]]**的特例。

> [!info] 建议复习原书图表：第 154 页 - Figure 5-5（语料仅含图注，图未提取）
> 图注：*One way to embed positions is to treat them the way you'd treat word embeddings*。核心结论：**位置可以像词一样查表得到可训练向量，并与词向量逐元素相加**，维度必须对齐（p154）。

> [!info] 建议复习原书图表：第 155 页 - Figure 5-6（语料仅含图注，图未提取）
> 图注：*Example of fixed position embedding. H is the dimension of the outputs produced by the model*，其中 $H$ 是模型输出维度。核心结论：**固定位置嵌入用 sin/cos 周期函数按维度交替生成，无需可训练参数**，且可直接推广到连续坐标（p154–p155）。

> [!warning] 固定嵌入的 sin/cos 索引歧义（p154）
> 原文表述为「if the element is at an even index, use sine. Else, use cosine」，未明确该索引是沿 embedding 分量维还是位置维；**按原 Transformer 论文是沿通道维 $i$ 的偶/奇分量为 sin/cos**。复习 Figure 5-6 时核对原书图示，不要凭这一句硬记。

> [!note] 连续位置与[[傅里叶特征]]公式（p155）
> 茶壶表面的每个点是**三维连续坐标**，无法建立「列索引连续」的 embedding 矩阵，但 sin/cos 固定位置嵌入仍适用。坐标 $v$ 的 embedding（即 Fourier features）一般形式为：

$$
\gamma(v) = \begin{bmatrix}
a_1\cos(2\pi b_1^\top v),\; a_1\sin(2\pi b_1^\top v),\; \dots,\; a_m\cos(2\pi b_m^\top v),\; a_m\sin(2\pi b_m^\top v)
\end{bmatrix}^\top
$$

> Fourier features 已被证明能改善以坐标/位置为输入的模型性能（Tancik 等 2020, "Fourier Features Let Networks Learn High Frequency Functions in Low Dimensional Domains", p155）。

### Data Leakage（p155）

> [!abstract] 定义与危害（p155–p156）
> **[[数据泄漏]]**：某种形式的**标签信息「漏」进了用于预测的特征集合，而同样的信息在推理时不可用**。它难在**往往不明显**，险在即便经过充分评估测试，仍会让模型以出乎意料且惨烈的方式失效。

> [!note] 三个真实反例（p155–p156）
> | 案例 | 泄漏形式 | 结果 |
> |---|---|---|
> | MIT Technology Review 2021-07「Hundreds of AI Tools Have Been Built to Catch Covid. None of Them Helped」（脚注 12：Will Douglas Heaven, 2021-07-30） | 扫描时**躺卧 vs 站立**的体位；躺卧者更可能重症 → 模型学的是「体位」；部分模型甚至读到**医院标注扫描图的字体**，重症病例多的医院字体成了风险预测器 | 评估好看、生产无用 |
> | 医院 A vs 医院 B 的肺 CT 癌症检测 | 医院 A 怀疑肺癌才送更先进扫描仪，该机器输出略不同的 CT 图像 → 标签经「扫描机器」漏入特征；医院 B 随机分配机器 | A 测试集很好，B 上表现差 |
> | Kaggle Ion Switching（2020，利物浦大学，预测每个时间点打开的离子通道数） | 测试集由训练集合成，参赛者逆向工程找到泄漏并直接拿到测试标签（脚注 13、14） | 两支**利用泄漏的队伍**成为冠亚军（作者补充：不利用泄漏也可能夺冠） |

#### Common Causes for Data Leakage（p157）

| 成因（p157–p160） | 机制与原文数字/例子 | 规避方式 |
|---|---|---|
| **时间相关数据随机切分** | 股价：第 7 天价格进入 train 就把当日市场状态漏给模型（原文做法：前 6 天训练、第 7 天评估）；歌曲推荐：某艺人去世当天的整体收听趋势，因同日样本进 train 而被模型利用 | **按时间切分**：如有 5 周数据，用前 4 周做 train，第 5 周随机分 valid/test（Figure 5-7, p158） |
| **先缩放再切分** | 用整个训练数据算 mean/variance 后再切分 → test 样本的均值方差漏进训练；生产中拿不到该信息 | **先切分，再用 train split 统计量缩放所有 split**；有人甚至建议在任何 EDA/数据处理前就先切分 |
| **用含 test 的统计量填缺失值** | 用全量数据的均值/中位数填充缺失值，等价于缩放泄漏 | 只用 **train split** 统计量填充所有 split |
| **切分前未处理重复/近重复** | CIFAR-10 / CIFAR-100（2009 发布），Barz & Denzler 2019（脚注 15, *Journal of Imaging* 6(6):41）发现测试集分别有 **3.3%** 与 **10%** 图像在训练集有重复；2021 *Nature Machine Intelligence*（脚注 16：Roberts 等, 3:199–217）指出 COVID 数据集合并时未察觉子集互相包含；**oversampling** 也会制造重复 | **切分前查重，切分后再查一次**；**过采样放在切分之后** |
| **[[组泄漏]]（Group leakage）** | 同组样本标签强相关却被分到不同 split：同一病人间隔一周的两张肺 CT；目标检测中相隔毫秒拍摄的同一物体照片 | 需理解数据如何生成；无通用保险做法 |
| **数据生成过程泄漏** | 医院 A 的「advanced scan machine → 图像差异 → 肺癌标签」链路 | 追踪数据来源、理解采集处理流程、**跨来源归一化**（如统一 CT 分辨率，让不同来源均值方差一致）、**引入领域专家**；无万无一失的办法，只能降低风险 |

> [!info] 建议复习原书图表：第 158 页 - Figure 5-7（语料仅含图注，图未提取）
> 图注：*Split data by time to prevent future information from leaking into the training process*。核心结论：**用前 4 周训练、第 5 周再随机分 valid/test** 是最直观的时间切分范式，核心是把「未来」彻底隔离在训练之外（p157）。

#### Detecting Data Leakage（p160）

> [!note] 四条检测手段（p160–p161）
> 贯穿**生成、收集、采样、切分、处理、[[特征工程]]**全生命周期监测：
> 1. **测特征（或特征组合）对标签的预测力**：某特征相关性异常高时，追查其生成方式、这种相关性是否合理。**单特征各自无泄漏，组合起来可能泄漏**——员工入职日期与离职日期单独看信息有限，合在一起直接给出工龄。
> 2. **消融实验（ablation studies）**：移除某特征/特征组后性能显著下降 → 查它为何这么重要；若有约 **1,000 个特征**无法穷举所有组合，就对最可疑子集做；可放在机器空闲时离线跑。
> 3. **盯紧新加特征**：加入后性能大幅提升，要么真的好，要么它漏了标签信息。
> 4. **极度谨慎使用 test split**：除报告最终性能外，**任何**用 test split 想新特征、调超参的行为都会把未来信息漏进训练过程（与 p194、p205 呼应）。

### Engineering Good Features（p161）

> [!warning] 特征不是越多越好（p161–p162）
> 生产中特征清单通常只增不减，但过多特征带来五重代价：① **[[数据泄漏]]机会变多**；② **[[过拟合]]**；③ 在线服务内存上升 → 需要更贵的机器/实例；④ **在线预测延迟上升**（尤其需从原始数据实时抽取特征时，详见第 7 章）；⑤ 无用特征变成**技术债**（如 App 不再采集用户年龄时，所有依赖年龄的特征都要改）。
> 理论上 **L1 正则化**能把无用特征权重压到 0，但实践中主动删除无用/有害特征能让模型**学得更快**；被删特征可存档以便日后加回，特征定义也可存下来跨团队复用（注意：并非所有 feature store 都管理特征定义，详见第 10 章）。

判定好特征的两条判据：**[[特征重要性]]** 与 **[[特征泛化]]**（p162）。

#### Feature Importance（p162）

> [!note] 度量方法与直觉定义（p162–p164）
> | 方法 | 说明 |
> |---|---|
> | XGBoost 内置 | 脚注 17：`get_score`；适用于梯度提升树等经典算法，最简单 |
> | **SHAP**（SHapley Additive exPlanations） | 模型无关（model-agnostic），脚注 18/19：Scott Lundberg 的开源 Python 包；**既能度量全局重要性，也能解释单次预测的逐特征贡献** |
> | InterpretML | 开源包，借助特征重要性帮助理解模型如何做预测 |
>
> **直觉定义**：把某特征（或包含它的特征组）从模型中移除后，**模型性能恶化多少**就是它的重要性。

> [!info] 建议复习原书图表：第 163 页 - Figure 5-8（语料仅含图注，图未提取）
> 图注：*How much each feature contributes to a model's single prediction, measured by SHAP. The value LSTAT = 4.98 contributes the most to this specific prediction. Source: Scott Lundberg*。核心结论：**SHAP 可把单条预测拆解到每个特征的贡献**，本例中 `LSTAT = 4.98` 对该次预测贡献最大。

> [!info] 建议复习原书图表：第 163 页 - Figure 5-9（语料仅含图注，图未提取）
> 图注：*How much each feature contributes to a model, measured by SHAP. The feature LSTAT has the highest importance. Source: Scott Lundberg*。核心结论：**同一套 SHAP 方法汇总到全模型即得全局排序**，本例 `LSTAT` 重要性最高。

> [!info] 建议复习原书图表：第 164 页 - Figure 5-10（语料仅含图注，图未提取）
> 图注：*Boosting feature importance. X-axis corresponds to the number of features. Feature importance is in log scale. Source: He et al.*（脚注 20：Xinran He 等, "Practical Lessons from Predicting Clicks on Ads at Facebook", ADKDD '14, 1–9）。核心结论：**极少数特征扛起了大部分重要性**——Facebook CTR 模型中 **top 10 特征约占全部[[特征重要性]]的一半，最后 300 个特征贡献不到 1%**，这是删减长尾特征的实证依据。

> [!tip] 重要性的双重用途（p164）
> 除筛选特征外，[[特征重要性]]还服务于**可解释性**（理解模型内部机制）。配合 Facebook「10 个 ≈ 50%，末 300 个 <1%」的数字记忆最牢。

#### Feature Generalization（p164）

> [!note] [[特征泛化]]的两个方面（p164–p165）
> 模型目标是在**未见过的数据**上正确预测。例：评论 ID 完全不可泛化（不该用），发帖用户的 username 则仍可能有用。判据有二：
> 1. **特征覆盖率（coverage）**：有该特征取值的样本占比。经验法则：覆盖率很低则难泛化（如「子女数」仅 1% 样本可得，多半没用）。
> 2. **特征取值分布**：已见数据（train）与未见数据（test）的取值集合是否有交集。

> [!warning] 覆盖率的两个反直觉例外（p165）
> ① 经验法则很粗：**MNAR 时低覆盖率反而可能极有用**——某特征只出现在 **1%** 样本里，但这 1% 中 **99%** 是 POSITIVE 标签，那么「有没有这个特征」本身就是强信号。② 覆盖率在不同数据切片、同一切片不同时间可能剧烈变化：若 train 中覆盖率 **90%**、test 中仅 **20%**，说明 train/test 不同分布，应检查切分是否合理以及是否存在[[数据泄漏]]。

> [!note] 出租车 ETA 案例：覆盖 100% 也可能害了模型（p165–p166）
> 每周重训、用**过去 6 天**预测**今天**的 ETA：
>
> | 特征 | 覆盖率 | train 取值（周一至周六） vs test（周日） | 结论 |
> |---|---|---|---|
> | `DAY_OF_THE_WEEK` | 100% | **零交集**（train 周一–周六，test 周日） | 若无巧妙编码方案，**不能泛化、可能损害性能** |
> | `HOUR_OF_THE_DAY` | 100% | 取值**100% 重叠**（且时段影响路况） | 好特征 |
> | `IS_RUSH_HOUR` | — | 早高峰 `7–9 a.m.` 或晚高峰 `4–6 p.m.` 取 1 | 比 `HOUR_OF_THE_DAY` **更泛化但更不具体**；只用它不用小时会丢信息 |

> [!tip] 泛化性 vs 具体性的权衡（p166）
> 把细粒度特征压缩成粗粒度标志（如 `HOUR_OF_THE_DAY` → `IS_RUSH_HOUR`）提升泛化性，但牺牲区分度。**两者不是非此即彼**：先想清楚「未见过的数据里取值是否重叠」，再决定保留哪一层粒度。

> [!warning] 原文笔误 p165
> 「This feature coverage is 100%, because it's present in every **feature**」按语义应为「present in every **sample/example**」，语料原文如此，记时以「每条样本都有该特征」理解。

### Summary（p166）

> [!note] 特征工程 9 条 best practices（p166–p167，按原文逐条重述）
> 1. **按时间**切分 train/valid/test，而非随机切分。
> 2. 若做**过采样**，放在**切分之后**。
> 3. **切分之后再**缩放与归一化，避免[[数据泄漏]]。
> 4. 缩放与缺失值填充**只用 train split 统计量**，不用全量数据。
> 5. 理解数据如何生成、收集、处理；尽可能**引入领域专家**。
> 6. 追踪**数据血缘（data lineage）**。
> 7. 理解特征对模型的[[特征重要性]]。
> 8. 使用能良好[[特征泛化]]的特征。
> 9. 从模型中**移除不再有用的特征**。

> [!abstract] 作者的收束（p166–p167）
> 没有一劳永逸的答案；最好的学习方式是反复试特征并观察性能，以及阅读 Kaggle 获胜方案的特征工程思路。特征工程常需要领域专家，而专家未必是工程师，因此**工作流要设计成允许非工程师参与**。进入建模阶段**不等于**数据处理结束：生产中要持续用新数据改进模型（第 9 章 [[持续学习]]）。

#### 复习检查清单

- [ ] 1. 2014 年 Facebook 哪篇论文给出什么结论？为什么说「SOTA 架构 + 糟糕特征」仍会失败、feature store 为何不在本章讲？什么叫 feature learning？手工做 "I like food" 的 1-gram/2-gram 特征集与 7 维计数向量、Table 5-1 索引 0–6 分别是什么？（p139–p141）
- [ ] 2. 深度学习自动化了哪些文本/图像特征工作？垃圾评论例子里「评论、用户、thread」三层各有哪些具体特征？TikTok 与欺诈检测的例子说明什么？（p142–p143）
- [ ] 3. MNAR / MAR / MCAR 的定义与 Table 5-2 中各自对应哪一列？为什么作者说 MCAR 非常罕见？（p144）
- [ ] 4. 列删除与行删除的原文阈值（>50%、<0.1%、10%）分别是什么？为什么 MNAR 与 MAR 下行删除特别危险？（p145）
- [ ] 5. Table 5-2 中「年龄填 0」事故是怎么发生的？为什么「子女数填 0」也被作者反对？默认值/均值/中位数/众数填充各举一个原文例子。（p145–p146）
- [ ] 6. 默写 min-max 缩放到 $[0,1]$、缩放到 $[a,b]$、标准化三个公式；作者的经验区间偏好是什么？log 变换解决什么问题、又有什么警告？缩放为何既是[[数据泄漏]]来源又依赖全局统计量，推理时数据漂移后该怎么办？（p146–p148）
- [ ] 7. 年收入与年龄的分箱区间各是什么？分箱的边界不连续性举个具体数字例子，作者对其实际价值的态度如何？（p148–p149）
- [ ] 8. Amazon 品牌编码从 2,000,000 编号到 `UNKNOWN`、再到「top 99% + bottom 1%」、最后 CTR 暴跌的完整链条是什么？[[哈希技巧]]的 18-bit 空间、Booking.com 的 50% 冲突实验数据、局部敏感哈希各是什么？（p149–p152）
- [ ] 9. [[特征交叉]]为何对线性回归/逻辑回归/树模型重要、对神经网络没那么重要？Table 5-3 的例子与 $100\times100=10{,}000$ 组合爆炸的代价是什么？DeepFM/xDeepFM 的定位是什么？（p152）
- [ ] 10. Transformer 为何必须显式注入[[位置编码]]？为什么不能直接用 0–7 或缩放到 [0,1]？可学习（BERT 实现）与固定 sin/cos 位置嵌入、以及连续坐标的[[傅里叶特征]]公式分别是什么？（p153–p155）
- [ ] 11. [[数据泄漏]]的精确定义是什么？MIT Technology Review COVID 案例、医院 A/B CT 机案例、Kaggle Ion Switching 案例各泄漏了什么？（p155–p156）
- [ ] 12. 六类常见泄漏成因各是什么？CIFAR-10 / CIFAR-100 的重复比例、5 周数据的[[按时间切分]]方案、组泄漏与数据生成过程泄漏的缓解手段分别是什么？（p157–p160）
- [ ] 13. 检测[[数据泄漏]]的四条手段是什么？为什么「入职日期 + 离职日期」单独不漏、合起来漏？为什么不能拿 test split 调参或想特征？（p160–p161）
- [ ] 14. 特征过多的五重代价是什么？为什么 L1 正则化并不能替代主动删特征？[[特征重要性]]的直觉定义、XGBoost 与 SHAP 的区别、Facebook top 10 / 末 300 的数字是什么？（p161–p164）
- [ ] 15. [[特征泛化]]的两个方面是什么？「1% 覆盖率 + 99% 正样本」为何仍可用？出租车 ETA 中 `DAY_OF_THE_WEEK`、`HOUR_OF_THE_DAY`、`IS_RUSH_HOUR` 的差异与高峰时段定义是什么？（p164–p166）
- [ ] 16. 默写章末 9 条特征工程 best practices，并说明为什么数据和特征工作在生产后仍不结束。（p166–p167）

## 第 6 章 Model Development and Offline Evaluation（p169）

> [!abstract] 全章主线（p169–p209）
> 本章从「有了一批特征之后如何选算法」出发，按 **6 条[[模型选择]]建议 → [[集成学习]] → [[实验追踪]]与数据版本化 → 调试 → [[分布式训练]] → [[AutoML]] → 四阶段 ML 采用 → 离线[[模型评估]]（[[基线]] + 多种 sanity check）** 推进。作者强调：评估不能只看整体 accuracy/F1，必须比[[基线]]、做切片与校准检查；离线再好，**也只有上线后才知道生产表现**（p209）。

> [!tip] 本章定位与前置知识（p169–p170）
> 本章讨论「围绕算法的技术」，不逐个讲线性模型、决策树、KNN、神经网络内部原理；作者建议不熟悉者先修 ML 算法课或读教材，并推荐本书 GitHub 仓库的 "Basic ML Reviews" 小节（p169–p170）。追新趋势可看 **NeurIPS、ICLR、ICML** 与高信噪比研究者（p171）。

> [!warning] 页码口径与语料图表说明（p169–p209）
> ① 原书印刷页码 = PDF 物理页码 − 20（书页 149 = PDF p169，书页 188 = PDF p208，书页 106 = PDF p126），正文一律用 PDF pXX。② 语料含 Figure 6-1 ~ 6-11 的图注与 Table 6-1 ~ 6-5 的表格文本，**不含图像本身**；图表索引均注明「仅含图注，图未提取」。③ 本片语料**未出现** precision / recall / AUC 的公式，也**未讨论** holdout / cross-validation 等切分评估协议；相关指标在书中印刷页 106（PDF p126, "Using the right evaluation metrics"）及第 4 章，本节只写语料中确有的 accuracy、F1、log loss、perplexity、BLEU、FID、FP/FN 权衡、train/valid/test 时间切分与离线评估方法，**不臆造公式或章节内容**（p170–p208）。

### Model Development and Training（p170）

#### Evaluating ML Models（p170）

> [!note] 经典 ML 并未被深度学习取代（p170–p171）
> - 推荐系统仍大量依赖**协同过滤（collaborative filtering）与矩阵分解（matrix factorization）**；有严格延迟要求的分类任务仍由**树模型 / 梯度提升树**驱动。
> - 二者常**协同使用**：神经网络 + 决策树组成 ensemble；k-means 抽特征喂给神经网络；反向地，预训练网络（**BERT / GPT-3**）生成 embedding 喂给逻辑回归。

| 任务（p171） | 常见模型 |
|---|---|
| 有毒推文检测（文本分类） | naive Bayes、逻辑回归、RNN、Transformer（BERT、GPT 及变体） |
| 欺诈交易检测（异常检测 abnormality detection） | KNN、isolation forest、聚类、神经网络 |

> [!note] 选模型时不止看指标（p171）
> 指标有 **accuracy、F1 score、log loss**；还必须权衡**所需标注数据量、训练算力/时间、推理延迟、可解释性**。例如逻辑回归 accuracy 可能低于复杂神经网络，但需标注数据更少、训练更快、部署更易、预测理由更好解释。非神经网络算法通常比神经网络更可解释。算法迭代极快：**2016 年** LSTM-RNN 是 seq2seq（机器翻译/摘要/分类）主力，**仅两年后** NLP 大幅转向 Transformer（p171）。

> [!note] 模型选择的 6 条建议（p172–p176）
> | # | 建议 | 核心论据与原文数字/例子 |
> |---|---|---|
> | 1 | **Avoid the state-of-the-art trap** | SOTA 常指「在若干静态学术数据集上更好」，不等于在你的数据上更好，也不等于够快够便宜；若有更便宜更简单的解法就用它 |
> | 2 | **Start with the simplest models** | 简约三重作用：① 早部署以验证**预测流水线与训练流水线一致**；② 逐步加复杂度易理解易调试；③ 充当后续模型的[[基线]]。**「最简单」≠「最省力」**：预训练 BERT 模型本身复杂，但借 Hugging Face Transformers 上手省力；然而**上手省力、改进费力**，仍应跑简单模型确认 BERT 确实更优 |
> | 3 | **Avoid human biases in selecting models** | 工程师偏爱 BERT → 花两周调 BERT 胜过 GBT **5%**；数月后资深工程师重调 GBT 反超。**对比必须在可比设置下**：给一个架构跑 **100 次实验**、却只给对手跑几次是不公平的 |
> | 4 | **Evaluate good performance now vs later** | 用**[[学习曲线]]**（performance 对训练样本数的曲线，含 training loss / training accuracy / validation accuracy）判断是否值得加数据；脚注 1（Andrew Ng）：**高偏差（high bias）加数据帮助不大，高方差（high variance）加数据往往有效** |
> | 5 | **Evaluate trade-offs** | FP vs FN：指纹解锁宁可少 FP（不能把陌生人放行），COVID-19 筛查宁可少 FN（不能漏掉患者）；算力 vs 精度（GPU vs CPU 满足延迟）；可解释性 vs 性能 |
> | 6 | **Understand your model's assumptions** | George Box（1976）：「all models are wrong, but some are useful」；见下方假设表 |

**常见模型假设清单（p175–p176）**

| 假设 | 对应模型/方法 | 含义 |
|---|---|---|
| Prediction | 所有预测型模型 | 假定能由输入 $X$ 预测输出 $Y$ |
| IID | 神经网络 | 样本独立同分布，从同一联合分布独立抽取 |
| Smoothness | 所有监督学习方法 | 相似输入映射到相似输出；接近 $X$ 的输入产生比例上接近 $Y$ 的输出 |
| Tractability | 生成模型 | 设 $X$ 为输入、$Z$ 为潜表示，假定 $P(Z\mid X)$ 可计算 |
| Boundaries | 线性分类器 | 决策边界是线性的 |
| Conditional independence | naive Bayes | 给定类别时各属性值相互独立 |
| Normally distributed | 许多统计方法 | 数据服从正态分布 |

> [!info] 建议复习原书图表：第 174 页 - Figure 6-1（语料仅含图注，图未提取）
> 图注：*The learning curves of a naive Bayes model and an SVM model. Source: scikit-learn*。核心结论：**[[学习曲线]]告诉你「加数据还有没有收益」**（趋势/是否收敛），但不能精确预测加多少数据能涨多少点（p173–p174）。

> [!note] 「现在好」不等于「以后好」的生产实例（p174）
> 推荐场景离线评估时**协同过滤优于简单神经网络**；但简单神经网络能**每来一个样本就更新**，协同过滤必须重看全部数据才能更新底层矩阵。团队最终**同时部署两者**：协同过滤做用户预测，神经网络在生产中持续用新数据训练；**两周后**简单神经网络反超协同过滤。评估时要考虑模型未来的改进潜力与改进成本。

#### Ensembles（p176）

> [!note] [[集成学习]]的战绩与生产取舍（p176–p177）
> - 集成中每个模型叫 **base learner**；垃圾邮件三模型多数投票：至少 2 个投 SPAM 则判 SPAM。
> - **截至 2021 年 8 月，Kaggle 2021 年 22 个获胜方案中有 20 个用 ensemble**；**截至 2022 年 1 月，SQuAD 2.0（Stanford Question Answering Dataset）前 20 名全部是 ensemble**。
> - 生产中对集成**没那么青睐**（部署复杂、维护困难），但在「微小性能提升 → 巨额财务收益」的任务（如广告 CTR 预测）仍然常见。

> [!info] 建议复习原书图表：第 177 页 - Figure 6-2（语料仅含图注，图未提取）
> 图注：*As of January 2022, the top 20 solutions on SQuAD 2.0 are all ensembles*。核心结论：**竞赛与榜单场景下集成几乎是必备项**，性能收益来自多模型互补而非单一更强模型（p176–p177）。

> [!note] 为什么集成有效：70% × 3 → 78.4%（p177–p178）
> 假设三个分类器各自 accuracy **70%**、在各邮件上正确概率相等且**互不相关**，多数投票正确当且仅当至少 2 个正确：

**Table 6-1. Possible outcomes of the ensemble that takes the majority vote from three classifiers（p178，原文照录）**

| Outputs of three models | Probability | Ensemble's output |
|---|---|---|
| All three are correct | $0.7 * 0.7 * 0.7 = 0.343$ | Correct |
| Only two are correct | $(0.7 * 0.7 * 0.3) * 3 = 0.441$ | Correct |
| Only one is correct | $(0.3 * 0.3 * 0.7) * 3 = 0.189$ | Wrong |
| None are correct | $0.3 * 0.3 * 0.3 = 0.027$ | Wrong |

集成 accuracy $= 0.343 + 0.441 = 0.784 = \mathbf{78.4\%}$。

> [!warning] 「不相关」是 78.4% 的前提（p178）
> 若三个分类器**完全相关**（对每封邮件给出相同预测），集成 accuracy 与单个分类器完全相同。**base learner 之间相关性越低越好**，因此常混用差异极大的模型类型，例如 **1 个 Transformer + 1 个 RNN + 1 个梯度提升树**。另：bagging / boosting 与重采样结合对**类别不平衡数据集**也有帮助（脚注 3：Galar 等, *IEEE TSMC-C* 42(4), 2012: 463–84；Rekha 等, 2019）。

| 集成方法 | 机制（p178–p181） | 代表与要点 |
|---|---|---|
| **[[Bagging]]**（bootstrap aggregating） | 有放回抽样生成多个独立 bootstraps，各训一个模型；分类用多数投票（如 **10 票 SPAM vs 6 票 NOT SPAM → SPAM**），回归用平均 | 设计目标是同时改善**训练稳定性**（脚注 4：训练 loss 波动更小）与准确率，**降方差、防过拟合**；改善不稳定方法（神经网络、分类/回归树、线性回归中的子集选择），但对稳定方法（KNN）可能**轻微拉低**性能（脚注 5：Breiman, *Machine Learning* 24, 1996: 123–40）。**随机森林** = bagging + 特征随机（每棵树只用随机特征子集） |
| **[[Boosting]]** | 同一批样本、逐轮**重加权**：错分样本权重升高，后续弱学习器更聚焦难点；最终按训练误差给弱学习器加权组合（误差小者权重大） | 7 步流程见下方；**GBM** 以弱决策树为基，逐阶段构建并允许优化**任意可微损失函数**；**XGBoost** 曾横扫竞赛（分类、排序乃至 Higgs Boson 发现，脚注 7：Chen & He, PMLR 42: 2015: 69–80）；**LightGBM** 是支持并行学习的分布式梯度提升框架，大数据上通常更快 |
| **[[Stacking]]** | 先用训练数据训 base learners，再训 **meta-learner** 组合其输出 | meta-learner 可简单到多数投票/平均，也可以是逻辑回归或线性回归模型；Kaggle 传奇团队 MLWave 的 ensemble guide 有更多建议 |

> [!info] 建议复习原书图表：第 179 页 - Figure 6-3（图未提取；改编自 Sirakorn）
> 图注：*Bagging illustration*。核心结论：**有放回自助抽样制造模型多样性 → 投票/平均降方差**，每个 bootstrap 彼此独立是 Bagging 有效的前提（p178–p179）。

> [!info] 建议复习原书图表：第 180 页 - Figure 6-4（图未提取；改编自 Sirakorn）
> 图注：*Boosting illustration*。核心结论：**样本权重随前序集成的错题动态重分配**，使弱学习器串行地「补短板」，最后加权合成强分类器（p179–p180）。

**[[Boosting]] 的 7 步流程（p180）**

1. 在原始数据集上训练第一个弱分类器。
2. 按第一个分类器的分类表现重新加权样本（错分样本更高权重）。
3. 在重加权数据上训练第二个分类器，集成 = 分类器 1 + 2。
4. 按**当前集成**的分类表现再次加权样本。
5. 在重加权数据上训练第三个分类器并加入集成。
6. 按需重复多轮。
7. 把已有分类器**加权组合**成最终强分类器——训练误差越小权重越高。

> [!info] 建议复习原书图表：第 181 页 - Figure 6-5（图未提取）
> 图注：*A visualization of a stacked ensemble from three base learners*。核心结论：**Stacking 比投票多一层可训练的 meta-learner**，能学习「在什么情况下该信哪个 base learner」（p181）。

#### Experiment Tracking and Versioning（p182）

> [!note] [[实验追踪]] vs 版本化（p182）
> - 两个模型可能只差一个超参数（如 learning rate **0.003** vs **0.002**）而性能天差地别，因此必须记录**重建实验所需的全部定义与相关制品（artifact）**；artifact 指实验生成的文件，如 loss 曲线、eval loss 图、日志、训练中间结果。
> - **Experiment tracking**：追踪实验进度与结果；**Versioning**：记录实验全部细节以便复现或对比。工具已趋融合：**MLflow、Weights & Biases** 起于 tracking 后加 versioning；**DVC** 起于 versioning 后加 tracking。

> [!note] 训练中建议追踪的 6 类内容（p182–p183）
> 1. train split 与每个 eval split 对应的 **loss 曲线**。
> 2. 所有**非 test split** 上关心的性能指标：accuracy、F1、perplexity。
> 3. 样本、预测、ground truth 标签的日志（便于临时分析与 sanity check）。
> 4. 速度：**steps per second**；文本任务可用 **tokens processed per second**。
> 5. 系统性能指标：内存占用、CPU/GPU 利用率（定位瓶颈、避免浪费资源）。
> 6. 关键参数/超参数随时间的取值：学习率（若用 schedule）、**梯度范数**（全局与逐层，尤其做 gradient clipping 时）、**权重范数**（尤其做 weight decay 时）。
>
> 训练常见故障：loss 不下降、过拟合、欠拟合、权重波动、dead neurons、OOM。最简单追踪法是**自动复制实验所需代码文件并记录带时间戳的全部输出**；第三方工具额外提供 dashboard 与协作分享（脚注 9：作者仍在等一个能与 Git commit、DVC commit 集成的工具）。

> [!warning] 追踪越多越好？以及「追踪 ≠ 可复现」（p183、p184–p185）
> ① 理论上全追踪最好，但**工具限制下追踪过多会压垮看板、分散对关键项的注意力**（p183）。② 激进的追踪与版本化**有助于但不保证可复现**：框架与硬件引入的非确定性（脚注 10：CUDA atomic operations 的浮点舍入误差随操作顺序变化）会让结果无法完全复现（p184–p185）。

> [!note] 为什么[[数据版本化]]这么难：三大挑战（p183–p184）
> ML 系统 = 代码 + 数据，代码版本化已是行业标准，数据版本化却「像用牙线：人人都说该做，少有人做」：
> 1. **体量与粒度**：代码按行 diff，而数据一行（尤其二进制）可能长达 **1,000,000 字符**，行级 diff 无意义；数据集太大无法多份复制，甚至装不进单机。
> 2. **diff 与合并语义不清**：diff 指文件内容变、增删文件，还是整个仓库 checksum 变？**截至 2021 年，DVC 仅在总目录 checksum 改变或文件增删时登记 diff**；若开发者 1 用数据 X 训模型 A、开发者 2 用数据 Y 训模型 B，把 X、Y 合并成 Z **没有对应模型**，merge conflict 无解。
> 3. **法规约束**：如 **GDPR** 要求按用户请求删除数据，可能在法律上**无法恢复旧版本数据**。

> [!note] **Debugging ML Models（p185–p187，原书未编号小节）**
> - **为何难调试的三原因**：① **静默失败**（第 8 章展开）——代码编译、loss 下降、函数正确调用，预测却错，开发者和用户都没察觉；② **验证极慢**——改完可能要重训到收敛（数小时），甚至上线才知道；③ **跨职能复杂度**——数据（data engineers）、标签（SMEs）、算法（data scientists）、基础设施（ML/platform engineers）分属不同团队。
> - **五类成因**：理论约束（如非线性数据用线性模型）、实现 bug（如 PyTorch 评估时忘记停止梯度更新）、超参数选择差、数据问题（样本与标签错配、噪声标签、用过期统计量归一化）、特征选择差（太多 → 过拟合/泄漏；太少 → 预测力不足）。**预防 + 治疗并重**。
> - **三条实战技巧**（延伸阅读 Andrej Karpathy, "A Recipe for Training Neural Networks"）：
>   1. **从简入繁**：RNN 先跑单层再堆层/加正则；BERT 先用 MLM loss 再加 NSP loss。
>   2. **过拟合单个 batch**：图像识别用 **10 张图**跑到 **100% accuracy**；机器翻译用 **100 个句对**跑到 **BLEU 接近 100**；做不到则实现有 bug。
>   3. **固定随机种子**：权重初始化、dropout、数据打乱均带随机性，固定种子才能跨实验公平比较并复现错误。

#### Distributed Training（p188）

> [!note] 内存放不下时：out-of-core 与 [[梯度检查点]]（p188）
> 医疗 CT、基因组序列、大语言模型训练数据常**放不进内存**，预处理（zero-centering、normalizing、whitening）、shuffling、batching 必须 **out-of-core（脚注 12：数据大于主存时外部存储器算法）且并行**。单样本过大时 batch size 只能很小 → 梯度下降优化不稳定；甚至单样本都放不下时用 **gradient checkpointing**，用算力换内存：开源包 `gradient-checkpointing`（脚注 13：Salimans 等, 2017）称「**前馈模型可在 GPU 上容纳超过 10 倍大的模型，仅增加 20% 计算时间**」；即便样本放得下，checkpointing 也能加大 batch 从而加速训练。

> [!note] [[数据并行]]：同步 vs 异步 SGD（p188–p190）
> 每台机器保存**完整模型副本**，切分数据、各自算梯度再累积。
>
> | 方式 | 机制 | 问题与原文结论 |
> |---|---|---|
> | **Synchronous SGD** | 等所有机器完成一轮后再聚合 | **straggler（掉队者）问题**：整机被最慢 worker 拖住；机器越多越可能有人异常慢（脚注 14 Das 等, 2016；脚注 15 Chen 等 ICLR 2017、Zaharia 等 OSDI、Harlap 等 SoCC '16） |
> | **Asynchronous SGD** | 每台机器的梯度各自立即更新权重 | **gradient staleness（梯度过时）**：某机梯度到达时权重已被别机改过（脚注 16 Dean 等, NIPS 2012）。理论上异步收敛但需更多步；实践中参数量大时梯度更新**稀疏**（多数更新只改很小一部分参数），两台机器撞到同一权重的概率低，因此 staleness 影响小，收敛与同步相近（脚注 18 Hogwild!, Niu 等, 2011） |

> [!info] 建议复习原书图表：第 189 页 - Figure 6-6（图未提取；改编自 Jim Dowling）
> 图注：*Synchronous SGD versus asynchronous SGD for data parallelism*。核心结论：**同步等齐所有 worker（受 straggler 拖累）、异步各算各更（受梯度过时影响）**，二者在稀疏梯度下实践差距会缩小（p189–p190）。

> [!warning] 大 batch 与负载不均（p190）
> - 单机 batch **1,000** × **1,000 台** = batch **1M**；**OpenAI GPT-3 175B 在 2020 年使用 batch size 3.2M**（脚注 19 Brown 等, 2020）。粗略地，单机训练一个 epoch 需 **1M steps**，1,000 台机可能只要 **1,000 steps**；直觉是放大 learning rate，但过大会导致收敛不稳定，且 **batch 超过某点后收益递减**（脚注 20 McCandlish 等 2018；Shallue 等 *JMLR* 20: 1–49, 2019）。
> - 主 worker 常比其余 worker 消耗更多资源；最简单但**不是最有效**的平衡办法是**主 worker 用小 batch、其他 worker 用大 batch**。

> [!note] [[模型并行]]与[[流水线并行]]（p190–p192）
> - **[[模型并行]]**：不同模型组件放不同机器（如机器 0 管前两层、机器 1 管后两层；或若干机器管 forward、另若干管 backward）。**名字容易误导**：把大矩阵切两半放两机可真并行，但第 2 层依赖第 1 层输出时机器 2 必须等机器 1 算完。
> - **[[流水线并行]]**（GPipe，Huang 等 2019，脚注 22）：把每台机器的计算拆成多段，一段算完就把结果传给下一台并继续自己的下一段，实现重叠。具体例子：**4 台机器各放第 1–4 层，把每个 mini-batch 拆成 4 个 micro-batch**，机器 1 算第 1 个 micro-batch 的第 1 层后传给机器 2，同时自己算第 2 个 micro-batch 的第 1 层，依此类推；每台机器对自己那部分网络**同时跑 forward (F) 与 backward (B)**。
> - **数据并行与模型并行不互斥**，很多公司二者合用以提高硬件利用率，但工程投入显著。

> [!info] 建议复习原书图表：第 191 页 - Figure 6-7（图未提取；改编自 Jure Leskovec, Stanford 课程 lecture 13, 2020）
> 图注：*Data parallelism and model parallelism*。核心结论：**数据并行 = 每机一份全模型 + 不同数据；模型并行 = 同机不同层/组件**，两者解决的是不同维度的内存与算力瓶颈（p190）。

> [!info] 建议复习原书图表：第 192 页 - Figure 6-8（图未提取；改编自 Huang 等, GPipe）
> 图注：*Pipeline parallelism for a neural network on four machines; each machine runs both the forward pass (F) and the backward pass (B) for one component of the neural network*。核心结论：**micro-batch 切分让层间串行依赖变成流水线重叠**，显著提高多机模型并行的设备利用率（p191–p192）。

#### AutoML（p192）

> [!note] 缘起与软/硬 [[AutoML]] 分界（p192–p193）
> TensorFlow Dev Summit 2018 上 Jeff Dean 宣布 Google 想用 **100 倍算力**替代 100 名 ML 研究员/工程师去搜索最优模型。
> - **Soft AutoML = [[超参数调优]]**（生产中最多见、最温和的形式）：超参数由用户给定、控制学习过程，如 learning rate、batch size、隐藏层数/单元数、dropout 概率、Adam 的 $\beta_1$ 与 $\beta_2$；甚至**量化位数**（32/16/8 bit 或其混合，第 7 章）也可当超参数调。Melis 等 2018《On the State of the Art of Evaluation in Neural Language Models》证明**超参数调得好的弱模型可以胜过更花哨的强模型**。
> - **Hard AutoML = [[神经网络架构搜索]]（NAS）+ learned optimizer**：把卷积层尺寸、是否加 skip connection、是否接 pooling/ReLU 等 building blocks 与整个架构当成超参数搜索。

> [!info] 建议复习原书图表：第 193 页 - Figure 6-9（图未提取）
> 图注：*Jeff Dean unveiling Google's AutoML at TensorFlow Dev Summit 2018*。核心结论：标志「用算力换 ML 专家」的 AutoML 范式正式进入产业视野（p192）。

> [!note] [[超参数调优]]方法、工具与铁律（p194）
> - 人工凭直觉调参被作者戏称为 **graduate student descent（GSD）**（脚注 24）。
> - 工具：scikit-learn 的 **auto-sklearn**（2.0 还带基础模型选择，脚注 25）、TensorFlow 的 **Keras Tuner**、Ray 的 **Tune**。
> - 方法：**random search**（作者团队在 NVIDIA 开发的框架无关工具 **Milano** 即用随机搜索，脚注 26）、**grid search**、**Bayesian optimization**；常见实践是**先粗到细随机搜索，搜索空间显著缩小后再上 Bayesian 或 grid search**（脚注 27）。
> - 注意**模型对不同超参数的敏感度不同**，敏感者应更仔细调。
> - **铁律**：**绝不用 test split 调超参**——按 validation split 选最优超参，再在 test split 上报最终性能，否则会过拟合 test split。

> [!note] NAS 三组件与 learned optimizer（p194–p196）
> | 主题 | 细节 |
> |---|---|
> | **[[神经网络架构搜索]]（NAS）** | 三组件：① **search space**——定义可用 building blocks（不同尺寸卷积、linear、各类激活、pooling、identity、zero 等，随 CNN/Transformer 基类而变）与组合约束；② **performance estimation strategy**——无需把每个候选从头训到收敛就能评估（候选达 1,000 个时全训代价极高）；③ **search strategy**——随机搜索太贵，**强化学习**（奖励提升估计性能的选择）与**进化/变异**（Zoph & Le 2016；Real 等 AAAI 2019）更常用。搜索空间是**离散的**（DARTS 把搜索空间连续化以可微，但最终仍须转成离散架构，脚注 29） |
> | **Learned optimizer** | 通常学习过程是梯度下降 + 手工优化器（Adam、Momentum、SGD），但优化器对超参敏感、默认超参不跨架构通用 → 用**神经网络输出权重更新量**替代更新规则。可在同一数据集上训（每换任务就得重训），也可在一批已有任务上**只训一次**（以聚合 loss 为损失函数、以既有手工优化器为学习规则），之后泛化到新数据集/领域/架构；Metz 等 2020（脚注 31）用**数千个任务**训练，且学到的优化器还能用来训练更好的 learned optimizer |
> | **成本与收益** | 前期训练成本极高，全球仅少数公司负担得起；但产出可即插即用降本增效——Google AutoML 的 **EfficientNets**（Tan & Le 2019，脚注 32）**以最高 10 倍效率超越 SOTA 精度**，且可能解决旧架构/旧优化器做不到的问题 |

> [!note] **Four Phases of ML Model Development（p197–p198，原书未编号小节）**
> 四个采用阶段，**上一阶段的解法就是下一阶段的[[基线]]**：
> 1. **Phase 1 · Before machine learning**：先上非 ML 启发式。预测英文下一个字母，直接显示最常见的 "e"、"t"、"a" 即可得约 **30%** accuracy；Facebook newsfeed **2006 年**按时间顺序展示、无任何智能排序，直到 **2011 年**才把「最可能感兴趣」的动态置顶。Zinkevich《Rules of Machine Learning》（脚注 35）：**"If you think that machine learning will give you a 100% boost, then a heuristic will get you 50% of the way there."** 甚至可能发现根本不需要 ML。
> 2. **Phase 2 · Simplest machine learning models**：逻辑回归、梯度提升树、KNN——既能验证问题框架与数据是否有用，又易实现部署，快速打通「数据工程 → 开发 → 部署」框架。
> 3. **Phase 3 · Optimizing simple models**：换目标函数、[[超参数调优]]、[[特征工程]]、加数据、[[集成学习]]。
> 4. **Phase 4 · Complex models**：简单模型触顶且确有显著提升需求时再上复杂模型；同时试验**生产衰减速度（多久需重训，第 9 章）**以建设相应基础设施；业务与 ML 目标见 p26。

> [!info] 建议复习原书图表：第 197 页 - Figure 6-10（图未提取；来源 Iveta Ryšavá）
> 图注：*Facebook newsfeed circa 2006*。核心结论：**纯时间顺序的 newsfeed 就是非 ML 阶段的具象基线**，任何推荐算法都必须先证明自己显著优于它（p197）。

### Model Offline Evaluation（p198）

> [!note] 「怎么知道模型好不好」（p198–p199）
> 案例：某公司为 **100 架监控无人机**部署入侵检测，却**无法 measure 漏检了多少入侵**，因此无从比较算法优劣。解法是与业务团队共同定义更贴合业务的评估指标（见 "Business and ML Objectives", p26）。
> 理想情况是开发与生产评估方式一致，但**开发时有 ground truth、生产时通常没有**：部分任务可由自然标签（Natural Labels, p91）近似，如推荐点击可推断是否推荐得好，但带有偏差；更多任务需靠生产监控（第 8 章）发现性能变化与故障。本节聚焦**部署前的离线评估**。

#### Baselines（p199）

> [!warning] 没有[[基线]]的指标毫无意义：两个反例（p199）
> ① 有人说新生成模型在 ImageNet 上 **FID = 10.3**（脚注 38：Fréchet inception distance，越小越好），作者完全无法判断这个数是否有用。② 某分类任务正类占 **90%**，工程师兴奋汇报 F1 = **0.90**；若模型只是以 90% 概率随机输出正类，F1 也约 **0.90**、accuracy 约 **0.80**（脚注 39、40：F1 的不对称性回看印刷页 106 / PDF p126）——等于随机猜。

**Table 6-2. F1 and accuracy scores of a baseline model predicting at random（p200，二分类 NEGATIVE 90% / POSITIVE 10%，原文照录）**

| Random distribution | Meaning | F1 | Accuracy |
|---|---|---|---|
| Uniform random | Predicting each label with equal probability (50%) | 0.167 | 0.5 |
| Task's label distribution | Predicting NEGATIVE 90% of the time, and POSITIVE 10% of the time | 0.1 | 0.82 |

> [!tip] 自测手感（p200）
> 作者建议先心算 Table 6-2 的四个数再对照表：均匀随机的 accuracy 恰为 **0.5**；按标签先验随机的 accuracy 为 $0.9^2 + 0.1^2 = \mathbf{0.82}$，但 F1 反而更低（**0.1**）。这组「accuracy 高、F1 崩」的数字是理解类别不平衡的绝佳锚点。

> [!note] 五类常用[[基线]]（p200–p201）
> | 基线 | 定义与原文例子 |
> |---|---|
> | **Random baseline** | 按某分布随机预测：均匀分布，或任务真实标签分布（Table 6-2） |
> | **Simple heuristic** | 不用 ML 的简单规则：如新闻流按**倒序（最新在前）**排，看用户停留多久 |
> | **Zero rule baseline** | 简单启发的特例：**永远预测最多数类**。如推荐用户下一个最可能用的 App = 推荐其**最常用 App**；若它已有 **70%** 准确率，ML 模型必须显著超越才值得增加复杂度 |
> | **Human baseline** | 与人类专家比：自动驾驶必须对照人类司机才能赢得信任；即便只是辅助人类，也需知道在哪些场景有用 |
> | **Existing solutions** | 与现有业务逻辑（大量 `if/else`）或第三方方案比；ML 模型**不必更好才有用**——性能略差但更便宜/更易用时仍有价值 |

> [!abstract] 「好系统」≠「有用系统」（p201）
> 自动驾驶相对前代大幅进步可算「好」，但不如人类司机或不被信任就「没用」；手机下一词预测远逊于母语者可算「差」，但只要偶尔帮用户打得更快就「有用」。评估时要同时回答**相对基线的提升**与**业务可用性**。

#### Evaluation Methods（p201）

> [!note] 离线[[模型评估]]的六类 sanity check（p201–p208，按原文顺序）
>  academia 常盯着指标，生产中还要求模型 **robust、fair、calibrated、overall make sense**。

| 方法 | 做法与原文数字/例子 |
|---|---|
| **[[扰动测试]]（Perturbation tests，p201–p202）** | 学生用医院采集的 **2 秒**咳嗽音频训练 COVID-19 检测，上线后接近随机——真实用户录音有背景音乐/附近人声、麦克风质量参差、有人立刻开录有人延迟零点几秒。做法：**对 test split 加噪或随机裁剪**，选**在扰动数据上最好**的模型而非干净数据上最好的。对噪声越敏感 → 用户换手机就退化、越易受对抗攻击。脚注 41 其他噪声：不同光照的图像、拼写错误或故意把 "long" 打成 "loooooong" |
| **[[不变性测试]]（Invariance tests，p202）** | 某些输入变化**不应**改变输出。Berkeley 研究：**2008–2015 年 130 万**有信用资格的 Black 与 Latino 申请人因种族被拒房贷（脚注 42 CBS News, 2019-11-15）；保持收入与信用分、仅**删除种族识别特征**后申请即通过。同理，姓名不应影响简历筛选、性别不应影响薪酬。检测法是固定其他输入只改敏感信息；**更好的做法是训练时从一开始就排除敏感特征**（脚注 43：法律也可能强制排除） |
| **Directional expectation tests（p203）** | 某些输入变化**应**引起可预测的输出变化：房价模型中其他特征不变时增大地块面积不应降低预测价、减小建筑面积不应抬高预测价；反方向变化说明模型没学对，上线前须调查 |
| **[[模型校准]]（Model calibration，p203–p204）** | 见下方专条 |
| **Confidence measurement（p205）** | 以上多数指标衡量**系统平均表现**，置信度是**逐样本**的「该不该展示这条预测」阈值。手环把快走误判为跑步虽只是烦人，预测性警务把无辜者标为潜在罪犯则是灾难。低于阈值时选择：丢弃、转人工、向用户索取更多信息 |
| **[[切片评估]]（Slice-based evaluation，p205–p208）** | 把数据切成子集分别看性能，见下方专条与表格 |

> [!note] [[模型校准]]：定义、价值与度量（p203–p204）
> - **定义**：预测「某事件以 70% 概率发生」意味着在**所有做出该预测的情形中，实际发生比例为 70%**。若预测 A 队胜 B 队 70%，但两队交手 **1,000 次** A 队只赢 **60%**，则模型未校准，校准模型应报 **60%**。Nate Silver《The Signal and the Noise》称校准是「one of the most important tests of a forecast—I would argue that it is the single most important one」。
> - **两个重要性例子**：① 电影推荐：用户 A 看 **80% 爱情片 / 20% 喜剧**；只推「最可能看」会全推爱情片，而校准的推荐应 **80% 爱情 + 20% 喜剧**（脚注 44：Harald Steck 2018, "Calibrated Recommendations", Netflix）。② 广告 CTR：预测 ad A **10%**、ad B **8%**，**只需排序**时不必校准；但要**估计点击数**就必须校准（预测 10%、实际 5% → 点击数估计大偏），同等排序下应优先选校准更好的模型。
> - **度量**：统计模型输出概率 $X$ 与该预测成真的频率 $Y$，画 $X$–$Y$ 曲线；完美校准时处处 $X=Y$。scikit-learn 用 `sklearn.calibration.calibration_curve`。
> - **校准方法**：**Platt scaling**，scikit-learn 实现为 `sklearn.calibration.CalibratedClassifierCV`；另有 Geoff Pleiss 的开源实现；Google 的 Lee Richardson 与 Taylor Pospisil 有专文讨论神经网络校准。

> [!info] 建议复习原书图表：第 204 页 - Figure 6-11（语料仅含图注，图未提取）
> 图注：*The calibration curves of different models on a toy task. The logistic regression model is the best calibrated model because it directly optimizes logistic loss. Source: scikit-learn*。核心结论：**逻辑回归因直接优化 log loss 而校准最好**——排序能力相同也可能校准程度迥异（p204）。

**Table 6-3. Two models' performance on the majority and minority subgroups（p205，多数 subgroup 占 90%，原文照录）**

|  | Majority accuracy | Minority accuracy | Overall accuracy |
|---|---|---|---|
| Model A | 98% | 80% | 96.2% |
| Model B | 95% | 95% | 95% |

> [!warning] 只看整体 accuracy 的两类风险（p205–p206）
> ① **本应相同却不同**：只盯整体会选 Model A（96.2% > 95%），但它对少数群体仅 80%，可能对应代表性不足的人口群体并引发公开反弹——**2015 年 Google Photos 把两名非裔美国人误标为 gorilla**（脚注 45：Forbes, 2015-07-01）。② **本应不同却相同**：用户流失（churn）预测中，**付费用户比非付费用户更关键**，整体指标会掩盖关键切片表现。切片分析还能暴露**非 ML 问题**：作者团队曾发现模型整体很好、移动端极差，排查后是小屏上某个按钮被遮住一半。

**Table 6-4. An example of Simpson's paradox（p206，原文照录；脚注 a：Charig 等 1986 肾结石治疗研究, *BMJ* 292(6524): 879–82）**

|  | Group A | Group B | Overall |
|---|---|---|---|
| Model A | 93% (81/87) | 73% (192/263) | 78% (273/350) |
| Model B | 87% (234/270) | 69% (55/80) | 83% (289/350) |

> [!note] [[辛普森悖论]]：分组全胜、合并却输（p206）
> Table 6-4 中 Model A 在 Group A（93% > 87%）和 Group B（73% > 69%）**都优于** Model B，但合并后 Model B（83%）反超 Model A（78%）。**聚合会掩盖甚至逆转真实情况**，因此选模型必须同时看整体与各切片。

**Table 6-5. Berkeley's 1973 graduate admission data（p207，原文照录；脚注 a：Bickel, Hammel & O'Connell, *Science* 187, 1975: 398–404）**

| Department | All Applicants | All Admitted | Men Applicants | Men Admitted | Women Applicants | Women Admitted |
|---|---|---|---|---|---|---|
| A | 933 | 64% | 825 | 62% | 108 | 82% |
| B | 585 | 63% | 560 | 63% | 25 | 68% |
| C | 918 | 35% | 325 | 37% | 593 | 34% |
| D | 792 | 34% | 417 | 33% | 375 | 35% |
| E | 584 | 25% | 191 | 28% | 393 | 24% |
| F | 714 | 6% | 373 | 6% | 341 | 7% |
| Total | 12,763 | 41% | 8,442 | 44% | 4,321 | 35% |

> [!note] Berkeley 1973 数据怎么读（p207）
> 整体看男生录取率 **44%** 远高于女生 **35%**，引发性别歧视质疑；逐系看，**6 个系中有 4 个系女生录取率更高**（A 82% vs 62%、B 68% vs 63%、D 35% vs 33%、F 7% vs 6%；C、E 两系女生略低）。这是[[辛普森悖论]]的经典现实案例：女生更多申请了录取率低的系。

> [!tip] 发现 critical slices 的三条路径（p207–p208）
> 切片发现**更像艺术而非科学**，需要密集数据探索：
> 1. **Heuristics-based**：用领域知识切（Web 流量按 mobile vs desktop、浏览器类型、地理位置；不同地区用户对网站预期不同）。
> 2. **Error analysis**：人工逐条看错分样本找规律（作者团队就是这样发现移动端问题）。
> 3. **Slice finder**：自动化研究，如 Chung 等 "Slice Finder: Automated Data Slicing for Model Validation"（2019）、Sumyea Helal "Subgroup Discovery Algorithms: A Survey and Empirical Evaluation"（2016）；流程通常是**beam search / 聚类 / 决策树生成候选切片 → 剪掉明显差的 → 对剩余候选排序**。
> 前提：每个关键切片都要有**足够且标注正确**的评估数据——「评估质量不会高于评估数据的质量」。

### Summary（p208）

> [!note] 全章收束（p208–p209）
> 1. 不逐一罗列模型架构利弊（随新模型出现会迅速过时），而是给出面向**目标、约束与需求**做[[模型选择]]的框架与 6 条建议。
> 2. 除单模型外还讲了[[集成学习]]（竞赛/榜单常胜，生产权衡复杂度）。
> 3. 大量实验必须自动化[[实验追踪]]与版本化（工具与基础设施见第 10 章）。
> 4. 模型与数据日益庞大，[[分布式训练]]（[[数据并行]]、[[模型并行]]、[[流水线并行]]）成为必备技能，服务数亿乃至数十亿参数模型需要专门系统工程能力。
> 5. 指标必须对照[[基线]]才有意义；部署前需用扰动、不变性、方向期望、校准、置信度、切片等方法做 sanity check。
> 6. **无论离线评估多好，只有部署后才能真正知道生产表现**；下一章讲模型部署（第 7 章）。

#### 复习检查清单

- [ ] 1. 经典 ML 为何没有退出生产？举出「经典 + 神经」混合使用的三个具体组合；文本分类与欺诈检测各有哪些常见算法？选模型除了 accuracy / F1 / log loss 还要权衡哪些属性？2016–2018 年 NLP 主干架构发生了什么变化、可追踪哪些会议？（p170–p171）
- [ ] 2. 默写模型选择 6 条建议。为什么「最简单」不等于「最省力」？为什么给一个架构跑 100 次实验、对手只跑几次不公平？（p172–p173）
- [ ] 3. [[学习曲线]]的横纵轴是什么？高偏差 vs 高方差加数据的差别（Andrew Ng）是什么？协同过滤与简单神经网络推荐的两周反转案例说明了什么？（p173–p174）
- [ ] 4. FP/FN 权衡在指纹解锁与 COVID-19 筛查中方向为何相反？George Box 的原话是什么？默写 7 条常见模型假设及各归属模型。（p175–p176）
- [ ] 5. Kaggle 2021 与 SQuAD 2.0 的 ensemble 战绩数字各是多少？为什么生产不偏爱集成却仍用于广告 CTR？三个 70% 分类器多数投票得 78.4% 的概率分解是什么，其成立前提是什么？（p176–p178）
- [ ] 6. [[Bagging]]、[[Boosting]]、[[Stacking]] 各自的机制、聚合方式与代表模型是什么？Bagging 对哪些方法有效/可能有害？随机森林多了什么？Boosting 7 步流程与 XGBoost / LightGBM 的定位是什么？（p178–p181）
- [ ] 7. [[实验追踪]]与版本化的定义区别、artifact 定义、融合工具（MLflow / W&B / DVC）各是什么？应追踪的 6 类内容分别是什么？（p182–p183）
- [ ] 8. [[数据版本化]]的三大挑战是什么？截至 2021 年 DVC 何时登记 diff？为什么合并两个数据版本没有意义？GDPR 如何阻碍复现？为什么「激进追踪 ≠ 可复现」？（p183–p185）
- [ ] 9. ML 模型为何会「静默失败」、验证为何慢、跨职能复杂度在哪？五类失败成因与三条调试技巧（含 10 张图 / 100 句对的数字）各是什么？（p185–p187）
- [ ] 10. out-of-core 与 [[梯度检查点]]的「10 倍模型、20% 计算时间」出自哪里？[[数据并行]]下同步 SGD 的 straggler 与异步 SGD 的 gradient staleness 各是什么，为何稀疏梯度下两者收敛接近？（p188–p190）
- [ ] 11. GPT-3 175B 的 batch size 是多少？1,000 台 × 1,000 如何放大 batch，大 batch 的两个风险是什么？[[模型并行]]为何「名不副实」，[[流水线并行]]用 4 台机器/4 个 micro-batch 如何重叠 F 与 B？（p190–p192）
- [ ] 12. Jeff Dean 在 TensorFlow Dev Summit 2018 提出什么主张？Soft vs Hard [[AutoML]] 分别指什么？[[超参数调优]]有哪些工具与方法、常见实践顺序，以及绝不可违反的铁律是什么？（p192–p194）
- [ ] 13. NAS 的三组件是什么？搜索空间为何是离散的、performance estimation 为何必要？learned optimizer 两种训练路线与 Metz 等 2020 的结论、EfficientNets 的「10 倍效率」分别是什么？（p194–p196）
- [ ] 14. ML 采用四阶段各做什么、为何「上一阶段是下一阶段[[基线]]」？Zinkevich 关于「100% boost」与 heuristic 的原话是什么？Facebook newsfeed 2006 与 2011 分别如何排序？（p197–p198）
- [ ] 15. 无人机入侵检测案例说明了什么评估困境？开发与生产评估为何难一致、自然标签与监控各起什么作用？FID = 10.3 与「正类 90%、F1 = 0.90」两个反例各说明什么？默写 Table 6-2 的四个数字、五类[[基线]]与「好系统 vs 有用系统」的区别。（p198–p201）
- [ ] 16. [[扰动测试]]、[[不变性测试]]、Directional expectation tests 各如何设计？COVID 咳嗽、Berkeley 房贷、房价三个例子分别是什么？Berkeley 研究涉及多少申请人、哪几年？（p201–p203）
- [ ] 17. 什么是[[模型校准]]？70% 预测 / 1,000 场只赢 60% 的例子、电影推荐 80/20 与广告 CTR 的两个应用、`calibration_curve` 与 Platt scaling 分别是什么？（p203–p204）
- [ ] 18. Confidence measurement 为什么是逐样本指标？Table 6-3 中 Model A 与 B 的整体/分组准确率各是多少？[[辛普森悖论]]在 Table 6-4 与 Berkeley 1973（Table 6-5）中如何体现？发现 critical slices 的三条路径与 Slice Finder 三步流程是什么？（p205–p208）

## 第 7 章 Model Deployment and Prediction Service（p211）

> [!abstract] 全章主线（p211–p244）
> 第 4–6 章解决的是「模型逻辑」（训练数据 → 特征 → 模型 → 评估）；本章转向**让模型真正跑起来、可被访问**：先破除 4 条[[模型部署]]迷思，再在「[[批量预测]] vs [[在线预测]]」「云 vs 边缘」两组维度上做系统决策，最后用[[模型压缩]]与编译优化把推理做快。作者的核心判断（p243）：**部署主要不是 ML 问题，而是工程问题**；且随硬件变强，主流终将走向「在线 + 设备端（online and on the edge）」。

> [!tip] 本章定位与复习建议（p211–p214）
> 「Deploy」是宽松说法：让模型运行并可被访问，可部署到 staging 做测试或 production 给终端用户，本章聚焦生产环境（p211–p212）。**production 是一条光谱**：对有些团队只是 notebook 里出漂亮图给业务方看，对另一些团队是每天服务数百万用户——作者明说若属前者本章可略读（p212）。复习优先级：① 4 条迷思的具体数字；② Table 7-1 与三种预测模式；③ 批流不一致的 bug 机理与 Flink/feature store 解法；④ 四类[[模型压缩]]的原理与权衡（含 Roblox 案例数字）；⑤ IR / lowering / 四种本地优化 / autoTVM；⑥ WASM 与浏览器 ML。各节模块化，可独立阅读（p214）。

> [!warning] 页码口径与语料图表说明（p211–p244）
> ① 正文交叉引用（如「see page 216」「page 212」「page 78」「page 53」「page 300」）用的是**原书印刷页码**，比 PDF 物理页码小 **20**（书页 191 = PDF p211，书页 212 = PDF p232，书页 216 = PDF p236，书页 223 = PDF p243）。本笔记标题与正文一律用 **PDF 页码 pXX**。② 语料含 Figure 7-1 ~ 7-16 的**图注**与 Table 7-1 的表格文本，**不含图像本身**；所有 `[!info]` 图表索引均如实标注「仅含图注，图未提取」，核心结论只依据图注与相邻正文。③ PDF 文本抽取导致部分项目符号/编号重复换行（如 p217 三种预测模式、p241 autoTVM 四步），本笔记按原意还原为规范列表。

**「部署很容易——只要你忽略所有难的部分」（p212–p213）**

最小可行[[模型部署]]：把 `predict` 函数用 Flask 或 FastAPI 包成 POST endpoint，把依赖打进容器，再把模型和容器推到 AWS / GCP 暴露端点（p212）：

```python
# Example of how to use FastAPI to turn your predict function
# into a POST endpoint
@app.route('/predict', methods=['POST'])
def predict():
    X = request.get_json()['X']
    y = MODEL.predict(X).tolist()
    return json.dumps({'y': y}), 200
```

- 熟悉工具的人 **1 小时**就能做出一个能用的部署；作者 Stanford CS 329S 的学生经 **10 周**课程（此前几乎无部署经验）都能把 ML 应用作为期末项目上线（p212）。
- **真正难的部分**（p212）：让模型以**毫秒级延迟、99% uptime** 服务数百万用户；搭好基础设施以便出问题时**立刻通知到正确的人、定位问题、无缝发布修复更新**。
- 责任分工陷阱（p213）：不少公司由开发模型的团队自己部署，另一些则导出后交给独立团队。后者的代价是**跨团队沟通开销高、模型更新慢、出故障难 debug**。
- **模型导出 = 序列化**（p213）：导出两部分——`model definition`（结构，如几层 hidden layer、每层多少 unit）与 `parameter values`（各层各 unit 的取值），通常一起导出。TensorFlow 2 用 `tf.keras.Model.save()` 导出 **SavedModel**；PyTorch 用 `torch.onnx.export()` 导出 **ONNX**。注意：本章中 ONNX 仅在此处作为导出格式出现，后文边缘/浏览器部分并未把 ONNX Runtime 作为推理引擎讨论。

> [!note] 为什么开发者也要懂部署（p213）
> 生成预测的过程叫 **inference**；预测怎么服务、在哪算，会反过来决定**模型该怎么设计、需要什么基础设施、用户看到什么行为**。即便不亲自部署，了解约束也能让模型更贴合用途。

> [!info] 建议复习原书图表：第 211 页 - Figure 7-1（语料仅含图注，图未提取）
> 图注：*Different aspects that make up the ML model logic*。核心结论：**「模型逻辑」只是 ML 系统的一块**——从原始数据到 ML 模型的训练/特征/评估链条需要 ML 知识与领域专长，通常由 ML 或数据科学团队完成；而部署是迭代流程里另一块独立的工程工作。

### Machine Learning Deployment Myths（p214）

> [!abstract] 四条迷思的共同根源（p214）
> 来自学术背景的人容易把「单模型、静态、不必操心规模」的科研经验直接搬到生产，从而**要么畏惧部署，要么严重低估时间与人力投入**（p214）。四条迷思分别对应：**模型数量、性能衰减、更新频率、规模**。

#### Myth 1: You Only Deploy One or Two ML Models at a Time（p214）

- 学术项目被建议「选一个小问题聚焦」，于是只做一个模型；据此设计的基础设施**只能支撑一两个模型**，无法适配真实应用（p214）。
- 现实：一个应用有许多 feature，每个 feature 可能要自己的模型。以 Uber 为例，需要分别预测 **ride demand、driver availability、estimated time of arrival、dynamic pricing、fraudulent transaction、customer churn** 等；若覆盖 **20 个国家**，在能跨用户画像/文化/语言泛化之前，每国各自一套模型 → **20 × 10 = 200 个模型**（p214）。

| 公司/调研 | 原文给出的生产模型规模（p215） |
|---|---|
| Uber | **数千个**模型在生产中 |
| Google | 任意时刻**数千个**模型并行训练，规模达**数千亿参数** |
| Booking.com | **150+** 个模型 |
| Algorithmia《2021 Enterprise Trends in Machine Learning》 | 员工数 **>25,000** 的组织中，**41%** 有 **>100** 个模型在生产 |

> [!info] 建议复习原书图表：第 215 页 - Figure 7-2（语料仅含图注，图未提取）
> 图注：*Different tasks that leverage ML at Netflix. Source: Ville Tuulos*（InfoQ 2018 演讲 "Human-Centric Machine Learning Infrastructure @Netflix"）。核心结论：**单一产品内部就有大量彼此独立的 ML 任务**，因此基础设施必须按「多模型规模化管理与服务」而非「单模型」来设计。

#### Myth 2: If We Don’t Do Anything, Model Performance Remains the Same（p215）

- 软件不像陈年佳酿，**会随时间劣化**：即使「什么都没改」，程序性能也会退化，称为 **software rot / bit rot**（p215）。
- ML 系统还叠加了**[[数据分布偏移]]（data distribution shift）**：生产环境遇到的数据分布与训练分布不同（第 8 章展开，p216 脚注 10）。
- 结论：**模型在刚训练完时表现最好，之后随时间衰减**——「不动它」本身就是一种会使性能下降的决定（p216）。

> [!warning] 易错点：把「没改代码」等同于「系统没变」（p215–p216）
> 代码与模型权重可以完全冻结，但外部数据分布在变；因此[[模型部署]]后的性能监控与漂移检测不是可选项，而是第 8 章的主题。

#### Myth 3: You Won’t Need to Update Your Models as Much（p216）

- 作者纠正提问方式：不该问「**多久更新一次模型**」，该问「**多久能更新一次模型**」（*How often can I update my models?*）——既然性能会衰减，就应**尽可能快地更新**（p216）。
- 应向 DevOps 最佳实践学习，早在 **2015 年**就已高频发布（p216，脚注 11）：

| 公司 | 更新/部署频率（2015 年数据，p216） |
|---|---|
| Etsy | **50 次/天** |
| Netflix | **数千次/天** |
| AWS | **每 11.7 秒**一次 |

- 模型侧对照：许多公司仍**每月甚至每季度**更新一次模型；而**微博**部分 ML 模型的迭代周期是 **10 分钟**（QCon 2019，Flink），作者称在**阿里巴巴、ByteDance（TikTok 母公司）**也听到类似数字（p216）。
- Google 前 staff engineer、Slack 数据工程总监 Josh Wills：「We're always trying to bring new models into production just as fast as humanly possible.」（p216）。重训频率细节见第 9 章（p216）。

#### Myth 4: Most ML Engineers Don’t Need to Worry About Scale（p216）

- 「Scale」因应用而异：每秒数百次查询、每月数百万用户都算（p216）。看似只有 Google / Facebook / Amazon 才需要担心，但**少数大公司雇佣了大部分软件工程劳动力**（p216）。
- 证据：Stack Overflow Developer Survey 2019 中**超过一半**受访者供职于**至少 100 人**的公司；作者在 Twitter 上对 ML 岗位的非正式调查得到类似结果（p216–p217）。因此从统计上说，ML 工程师**大概率**会接触到需要可扩展性的 ML 应用（p217）。

> [!info] 建议复习原书图表：第 217 页 - Figure 7-3（语料仅含图注，图未提取）
> 图注：*The distribution of the size of companies where software engineers work. Source: Adapted from an image by Stack Overflow*。核心结论：**工程师高度集中在百人以上规模的公司**，所以「规模不是我的问题」在统计上站不住脚（作者也提醒公司规模与用户量并非完美相关，p216）。

### Batch Prediction Versus Online Prediction（p217）

> [!abstract] 必须先记住的三种预测模式（p217）
> 1. **[[批量预测]]（batch prediction）**：只用 batch features。
> 2. **[[在线预测]]（online prediction）只用 batch features**（如预计算好的 embeddings）。
> 3. **[[在线预测]]同时使用 batch features 与 streaming features**——也称 **[[流式预测]]（streaming prediction）**。
> 这一维度就是「预测何时生成」与「特征来自历史还是实时传输」的交叉，直接影响终端用户与开发者（p217）。

- **[[在线预测]]**：预测请求到达就立刻生成并返回（*on-demand prediction*），如输入英文句子到 Google Translate 立刻拿到法文翻译。传统上经 RESTful API（HTTP）发送请求，预测与请求同步生成，故也叫 **synchronous prediction**（p218）。
- **[[批量预测]]**：周期性或按触发条件生成预测，结果存入 SQL 表或内存数据库，按需读取。如 Netflix 每 **4 小时**为全体用户生成一次电影推荐，登录时取用；预测与请求异步，故也叫 **asynchronous prediction**（p218）。

> [!warning] 术语陷阱：batch/online ≠ synchronous/asynchronous（p218 侧栏 "Terminology Confusion"）
> 两者**都可以**一次预测多条样本（in batch）或一次一条，所以有人改用 synchronous / asynchronous；但这个区分也不完美——当[[在线预测]]通过**实时传输（real-time transport）**发送预测请求时，请求与预测在技术上其实是**异步**的。作者建议先抓住上面三种模式，术语混用可暂时放过（p217–p218）。

**特征口径：[[批处理特征]] vs [[流式特征]] vs online features（p219 侧栏）**

| 概念 | 定义 | 例子 |
|---|---|---|
| **Batch features** | 由历史数据（数据库、数据仓库）计算得到 | DoorDash 估计送达时间时用「该餐厅过去平均备餐时间」 |
| **Streaming features** | **仅（exclusively）**由流式数据（实时传输中的数据）计算得到 | 「最近 10 分钟该餐厅有多少其他订单、有多少骑手可用」 |
| **Online features** | 更宽泛：**任何用于在线预测的特征**，包括存在内存里的 batch features | 会话式推荐中预计算并按需读取的 **item embeddings**——算 online feature，**不算** streaming feature |

> [!note] item embeddings 是混淆高发点（p219）
> 物品 embedding 通常在 batch 中预计算，在线预测时读取；因此它属于 online feature 而非 streaming feature。「在线」说的是**使用时机**，「流式」说的是**数据来源与计算方式**。

> [!info] 建议复习原书图表：第 218 页 - Figure 7-4（语料仅含图注，图未提取）
> 图注：*A simplified architecture for batch prediction*。核心结论：**[[批量预测]]把「特征计算 → 模型推理 → 结果落库」放在请求到来之前**，请求到达时只做查表读取，因此用户侧延迟≈存储读取延迟而非推理延迟（p218、p222）。

> [!info] 建议复习原书图表：第 219 页 - Figure 7-5（语料仅含图注，图未提取）
> 图注：*A simplified architecture for online prediction that uses only batch features*。核心结论：**即使走在线请求通路，特征仍可全部由 batch 预计算**；这是「在线服务 + 离线特征」的常见形态，避免了在线计算复杂特征（p219）。

> [!info] 建议复习原书图表：第 220 页 - Figure 7-6（语料仅含图注，图未提取）
> 图注：*A simplified architecture for online prediction that uses both batch features and streaming features*。核心结论：**[[流式预测]]同时接入离线预计算特征与实时滑动窗口特征**，能响应瞬态变化（如最近 10 分钟订单/骑手数），代价是必须维护实时管道（p219–p220、p223）。

**原文 Table 7-1 照抄（p220）**

| Batch prediction (asynchronous) | Online prediction (synchronous) |
|---|---|
| **Frequency**: Periodical, such as every four hours | **Frequency**: As soon as requests come |
| **Useful for**: Processing accumulated data when you don't need immediate results (such as recommender systems) | **Useful for**: When predictions are needed as soon as a data sample is generated (such as fraud detection) |
| **Optimized for**: High throughput | **Optimized for**: Low latency |

**四个复习维度对照（据 p220–p223 正文整理）**

| 维度 | [[批量预测]] | [[在线预测]] |
|---|---|---|
| **延迟** | 请求侧只需取回已算好的结果，检索时间通常远小于生成时间；可当作「降低复杂模型推理延迟的 trick」（p222） | 毫秒级要求；请求到达即算，延迟受模型与实时特征管道双重制约（p222–p223） |
| **吞吐** | 优化目标是 **high throughput**：一次对多输入做分布式批量处理（p220、p221） | 优化目标是 **low latency**；但原文反驳「在线必然低效」——不一定无法做向量化/批处理优化（p221） |
| **成本** | 对**所有**已知用户都算，哪怕不访问：Grubhub 2020 年 **3,100 万用户、62.2 万日订单（≈2% 日活）**，若每天给每人生成预测，**98% 的预测算力被浪费**（p221，脚注 15） | 只给实际来访请求算，不为不访问的用户付费；因此「在线一定更贵」并不成立（p221） |
| **一致性/响应性** | 无法及时反映用户偏好变化：Netflix 例子中用户刚搜「comedy」，推荐列表要等下一批生成才更新；且**必须预先知道要为哪些请求生成预测**（p222） | 对偏好变化和不可预测查询（如英法翻译任意文本）即时响应；但训练/推理特征口径不一致会引入 bug（p222–p224） |

> [!warning] 反直觉结论：在线不一定比批量更贵、更慢（p221）
> 常见误解是「在线不能把输入打包，无法用向量化，所以成本与性能都差」。作者指出**未必如此**（参见第 3 章 p78 "Batch Processing Versus Stream Processing"）；且只服务真实访问用户可省掉大量无效计算。[[批量预测]]本质上是**当在线预测不够便宜或不够快时的 workaround**——「如果能以同样成本、同样速度按需生成每条预测，何必预先生成一百万条还操心存储与检索？」（p223）。

**混合与并用（p220–p221）**

- 混合方案：对**热门查询预计算**，对**长尾/不热门查询在线生成**（p220）。
- 并用案例：DoorDash / UberEats 用[[批量预测]]生成餐厅推荐（餐厅太多，在线算太慢），但点进某家餐厅后，**菜品推荐用[[在线预测]]**生成（p221）。
- 必须在线的场景（批量会导致严重故障或根本不可用，p222）：**高频交易、自动驾驶、语音助手、人脸/指纹解锁、老人跌倒检测、欺诈检测**。三小时前发现欺诈仍好过完全不发现，但实时拦截能阻止交易发生（p222）。

#### From Batch Prediction to Online Prediction（p221）

本节的演进逻辑是**双向辨析 + 向在线迁移的条件**：

1. **学术/原型默认在线**：给模型一个输入立刻出预测，最容易上手——导出模型、上传到 Amazon SageMaker 或 Google App Engine，拿到暴露端点（endpoint，即模型预测服务的入口 URL），往端点发带输入的请求即可拿回预测（p221，脚注 16）。瓶颈：模型可能**太慢**（p221）。
2. **退回到批量**：改为预先计算并存库，请求到来时读取；可一次对多输入用分布式技术高效处理，不再受推理耗时制约，也能「生成很多但不必全用」（如给所有客户预测购买新品的概率，只触达 **top 10%**）（p221–p222）。
3. **批量的两个硬伤**（p222）：① 对用户偏好变化**不敏感**（Netflix 恐怖片 → 搜 comedy 却不能即时更新列表，作者写作时仍如此）；② 需事先知道请求集合，无法覆盖不可预测查询（翻译任意英文文本）。
4. **迁移回在线的驱动**：「[[批量预测]]是[[在线预测]]不够便宜或不够快时的 workaround」；随硬件更定制、更强大，以及推理加速技术进步，**在线预测可能成为默认**（p223）。
5. **从批到在线必备的两个组件**（p223）：
   - 一个**（近）实时管道**：接入到达数据、按需抽取[[流式特征]]、输入模型并近实时返回预测 → 需要**实时传输 + 流计算引擎**组成的 streaming pipeline；
   - 一个**速度被终端用户接受的模型**：对多数消费级应用就是**毫秒级**。
6. 后续承接：流批统一见下一节（p223），推理加速见 `Model optimization`（书页 216 = PDF p236，p223、p226）。

> [!warning] 标题与行文的表面张力（p221–p223）
> 标题叫 "From Batch Prediction to Online Prediction"，但行文先讲「在线 → 批量」（因在线太慢而预计算），再论证「批量只是 workaround，未来会回到在线」。复习时按**「在线（原型）→ 批量（性能兜底）→ 在线（实时管道 + 快模型成熟后成为默认）」**这条完整链条记忆，不要只背单向。

#### Unifying Batch Pipeline and Streaming Pipeline（p223）

- **历史成因**：过去十年大数据由 MapReduce、Spark 等批系统主导，公司起步做 ML 时直接复用既有批系统；当在线预测需要[[流式特征]]时，只得**另建一条独立流式管道**（p223）。
- **具体例子（类 Google Maps 到达时间预测，p224）**：特征 = 「过去 5 分钟内路径上所有车辆的平均速度」。
  - **训练**：取最近一个月数据，放进 dataframe，对多条训练样本同时计算 → **batch 计算**；
  - **推理**：随行程推进在**滑动窗口（sliding window）**上持续计算 → **streaming 计算**。
- **同一特征两套实现 → 生产 bug 高发**（p224）：一条管道的改动未正确同步到另一条，就会抽出**两套不同的特征**；若分属不同团队维护（如 ML 团队管训练 batch 管道、部署团队管推理 stream 管道），问题尤其严重。

> [!note] 两条解决路线（p225）
> ① **用流处理器统一批流**：Uber、微博等公司对基础设施做大改造，采用 **Apache Flink** 统一批与流处理管道（p225，脚注 18）；② **[[特征存储]]（feature store）**：保证训练用的 batch features 与预测用的 streaming features 之间的一致性（第 10 章展开，p225）。

> [!info] 建议复习原书图表：第 224 页 - Figure 7-7（语料仅含图注，图未提取）
> 图注：*Having two different pipelines for training and inference is a common source for bugs for ML in production*。核心结论：**训练与推理各写一套特征逻辑是 train-serving skew 的结构性来源**，改动不同步或团队割裂会直接造成生产特征不一致。

> [!info] 建议复习原书图表：第 225 页 - Figure 7-8（语料仅含图注，图未提取）
> 图注：*A data pipeline for ML systems that do online prediction*。核心结论：**学术环境常只接触图中框出的 "Research" 部分**；真实在线预测系统还需围绕它补齐实时传输、流计算、离线训练与 serving 的完整数据管道（更详细但更复杂）。

### Model Compression（p226）

**推理提速的三条路径（p226）**：模型推理太慢时，① 让它**算得更快**（*inference optimization*），② 把**模型变小**（*model compression*），③ 让**运行它的硬件更快**。[[模型压缩]]最初是为了让模型塞进边缘设备，但模型变小通常也会变快。

- 生态规模：截至 **2022 年 4 月**，Awesome Open Source 的 "The Top 168 Model Compression Open Source Projects" 清单仍在增长（p226）。
- 最常见四类技术（p226）：**low-rank optimization（低秩优化）、[[知识蒸馏]]、[[剪枝]]、[[量化]]**；综述可读 Cheng 等《A Survey of Model Compression and Acceleration for Deep Neural Networks》（2020 更新，p226 脚注 19）。
- 推理优化（书页 216 = PDF p236）与硬件后端（书页 212 = PDF p232）分别在后面两节展开（p226）。

> [!warning] 命名小差异（p226）
> 本节导语称第一类为 *low-rank optimization*，而小节标题为 *Low-Rank Factorization*（[[低秩分解]]）；两者指同一类方法，复习时按标题「[[低秩分解]]」记忆，并留意原文的表述差异。

#### Low-Rank Factorization（p226）

- **原理**：用**更低维的张量替换高维张量**（引 Jaderberg、Vedaldi、Zisserman 2014 "Speeding up Convolutional Neural Networks with Low Rank Expansions"，p226 脚注 20）。一种形式是 **compact convolutional filters**：把**过参数化（over-parameterized，参数过多）**的卷积滤波器换成紧凑块，同时减少参数量与加速（p226）。
- **SqueezeNet**（2016，p227 脚注 21）：采用包括「用 **1 × 1 卷积替换 3 × 3 卷积**」在内的多种策略，在 ImageNet 上达到 **AlexNet 级精度**，参数量却少 **50 倍**。
- **MobileNets**（2017，p227 脚注 22）：把标准卷积 $K \times K \times C$ 分解为
  1. **depthwise convolution**：$K \times K \times 1$
  2. **pointwise convolution**：$1 \times 1 \times C$

  参数量由 $K^2 C$ 降为 $K^2 + C$；当 $K = 3$ 时，参数量约减少 **8–9 倍**（$K^2C/(K^2+C)$，如 $C$ 较大时趋近 9）（p227）。
- **权衡**：确实能显著加速并得到更小模型，但**高度依赖特定模型类型**（紧凑卷积滤波器只适用于 CNN），且需要大量架构知识来设计，**通用性差、尚未广泛使用**（p227–p228）。

> [!info] 建议复习原书图表：第 227 页 - Figure 7-9（语料仅含图注，图未提取）
> 图注：*Compact convolutional filters in MobileNets. The standard convolutional filters in (a) are replaced by depthwise convolution in (b) and pointwise convolution in (c) to build a depthwise separable filter. Source: Adapted from an image by Howard et al.*。核心结论：**depthwise separable filter 用「按通道独立空间卷积 + 1×1 跨通道混合」分解标准卷积**，把参数从 $K^2C$ 降到 $K^2 + C$（$K=3$ 时约 8–9 倍缩减）。

#### Knowledge Distillation（p228）

- **原理**：训练一个小模型（**student**）去模仿一个大模型或模型集成（**teacher**），**部署的是 student**。student 通常在 pretrained teacher 之后训练，但两者**也可以同时训练**（Hinton、Vinyals、Dean 2015，p228 脚注 23）。
- **生产实例 DistilBERT**（2019，p228 脚注 24）：模型体积比 BERT 小 **40%**，保留 **97%** 语言理解能力，速度快 **60%**。
- **优势**：**teacher 与 student 架构可以完全不同**——例如 teacher 是 transformer、student 是随机森林（p228）。
- **劣势与权衡**（p228）：
  - **强依赖 teacher 可得性**：有现成 pretrained teacher 时，student 训练**数据更少、更快**；没有 teacher 则必须先训 teacher，需要**多得多的数据和时间**；
  - **对应用与模型架构敏感**，因此在生产中尚未广泛使用（与「DistilBERT 已用于生产」并列记忆，见下方 warning）。

> [!warning] 原文张力：DistilBERT 已是生产案例，却说蒸馏「未广泛用于生产」（p228）
> 原文先称 DistilBERT 是 *a distilled network used in production*，段末又写 *hasn't found wide usage in production*。复习时不要把两者抹平：**特定架构（BERT → DistilBERT）成功 ≠ 通用生产手段**；瓶颈在于必须有强 teacher 且方法对架构/应用敏感。

#### Pruning（p228）

- **起源**：决策树中删掉对分类不关键、冗余的分支（故名 "pruning"，p228 脚注 25）；神经网络被意识到**过参数化**后，人们用它削减多余参数带来的计算量（p228）。
- **神经网络中的两种含义**（p228）——必须区分：
  1. **删掉整个节点**：改变网络架构、减少总参数量；
  2. **更常见的含义**：找出对预测最无用的参数并**置为 0**——**总参数量不变，只减少非零参数数**，架构保持不变；网络变**稀疏（sparse）**，稀疏结构通常比稠密结构省存储。
- **效果**：实验表明可将训练后网络的**非零参数数减少 90% 以上**，降低存储需求并提升推理计算性能，且不损害整体精度（Frankle & Carbin, *Lottery Ticket Hypothesis*, ICLR 2019，p229 脚注 26）。Pruning 也可能给模型引入**偏差**，第 11 章讨论（p229）。
- **学术争议（原文并列的相反结论，勿自行调和）**（p229）：
  - 共识：pruning 有效（Blalock 等 "What Is the State of Neural Network Pruning?"，p229 脚注 27）；
  - **Liu 等（2019，p229 脚注 28）**：主要价值**不在继承「重要权重」**，而在**剪枝后的架构本身**；某些情况下 pruning 可当作架构搜索范式，应把剪出的架构**从零重训为稠密模型**；
  - **Zhu 等（2017，p229 脚注 29）**：剪枝后的**大稀疏模型优于重训的稠密对应模型**。

> [!warning] 易混点：置零 ≠ 参数变少（p228）
> 常见剪枝只把权重置 0，*模型结构的参数总数不变*，收益来自稀疏化存储与计算；只有「删整个节点」才真正改变架构、减少参数总数。若底层硬件/框架不能利用稀疏性，置零未必带来实际推理加速。

#### Quantization（p229）

- **定位**：**最通用、最常用**的[[模型压缩]]方法——实现直接，且**跨任务、跨架构泛化**（p229）。原理：**用更少比特表示参数**。
- **精度与体积换算（必背数字，p229）**：
  - 默认多数软件包用 **32 bit** 表示浮点数（单精度）；**100M 参数 × 32 bit = 400 MB**；
  - 用 **16 bit** 表示浮点（**half precision / 半精度**）→ 内存占用**减半**（200 MB）；
  - 全整数模型每个整数仅 **8 bit**，称 **fixed point（定点）**；
  - 极端情况 **1 bit/权重**（binary weight neural networks），代表 **BinaryConnect**（2015）、**XNOR-Net**（2016）；XNOR-Net 论文作者孵化出 **Xnor.ai**，**2020 年初被 Apple 以约 2 亿美元（$200M）收购**（p229 脚注 30–31）。
- **为何同时提速**（p230）：① 占用内存小 → 可**增大 batch size**；② 精度更低 → 计算更快。按位加法假设每位耗时 $x$ 纳秒，32 位数需 **$32x$ ns**，16 位数只需 **$16x$ ns**。
- **代价（[[量化]]的 downside，p230）**：位数少 → 可表示的数值范围小，超范围值须**取整（rounding）和/或缩放（scaling）**；取整带来**舍入误差**，小误差可能引起大的性能变化；还可能因取整/缩放导致**下溢/上溢而被压成 0**。底层高效实现取整与缩放 non-trivial，但主流框架已内置。
- **两种时机**（p230）：
  - **[[量化感知训练]]（quantization aware training, QAT）**：训练时就用低精度 → 每参数内存更小，同样硬件可训更大模型；
  - **训练后量化（post-training quantization, PTQ）**：先用单精度浮点训练，推理前量化。

> [!warning] 脚注里的实现实情（p230 脚注 32）
> **截至 2020 年 10 月，TensorFlow 的 quantization aware training 实际上并不以更低比特权重训练模型，而只是收集统计量供 post-training quantization 使用。** 别把「QAT = 真的低比特训练」当成所有框架的默认事实。

- **硬件与框架支持（p230）**：NVIDIA **Tensor Cores** 支持**混合精度训练**（作者本人参与的 OpenSeq2Seq 工作，脚注 33）；Google **TPU** 支持 **Bfloat16**（16-bit Brain Floating Point Format，Google 称其为「Cloud TPU 高性能的秘密」，脚注 34）；**定点训练**尚不普及但已有很有前景的结果（脚注 35）。**定点推理已成为行业标准**，部分边缘设备**只支持定点推理**；**TensorFlow Lite、PyTorch Mobile、TensorRT** 都用几行代码免费提供 PTQ。

**案例研究：Roblox 把 BERT 扩到 CPU 上服务 10 亿+ 日请求（p231，脚注 36）**

- 目标：多个 NLP 服务需处理 **>25,000 inferences/second**、**<20 ms 延迟**，如图 Figure 7-10。
- 三步优化：大 BERT（固定形状输入）→ 换成 **DistilBERT** + **动态形状输入** → 最后做 **[[量化]]**。
- **最大收益来自量化**：**32 位浮点 → 8 位整数**，延迟**降低 7 倍**、吞吐**提升 8 倍**。

> [!warning] 案例结论要打折看（p231）
> 作者自己提醒：这些延迟数字「应持保留态度」，因为**没有提及每一步优化后输出质量的变化**。此外 Figure 7-10 图注把「动态形状输入」一并称作 *model compression methods*，严格说动态形状属于推理形状优化而非模型压缩——复习时区分「压缩」与「其他推理优化」。

> [!info] 建议复习原书图表：第 231 页 - Figure 7-10（语料仅含图注，图未提取）
> 图注：*Latency improvement by various model compression methods. Source: Adapted from an image by Le and Kaehler*。核心结论：**在该 CPU 服务场景下量化（FP32 → INT8）贡献了最大幅度的延迟下降（7×）与吞吐提升（8×）**，但原文未给出对应的精度损失数据。

### ML on the Cloud and on the Edge（p232）

**决策维度**：模型计算主要发生在**云**（public cloud / private cloud）还是**边缘**（[[边缘计算]]：浏览器、手机、笔记本、智能手表、汽车、安防摄像头、机器人、嵌入式设备、FPGA、ASIC，统称 edge devices，p232）。

| 维度 | 云端部署（p232–p233） | [[边缘计算]]（p232–p233） |
|---|---|---|
| **上手难度** | 最简单：打包模型经 AWS / GCP 等托管云服务上线，多数公司起步如此 | 需设备算力、内存、电量满足要求；需编译/优化工具链 |
| **成本** | 算力密集且昂贵：早在 **2018 年** Pinterest、Infor、Intuit 等大厂云账单已达**每年数亿美元**；中小企业 **$50K–$2M/年**；误配云服务甚至能让初创公司破产 | 计算前移 → 云端负载与服务器费用下降 |
| **网络与可用性** | 依赖稳定网络往返；无网/弱网（农村、发展中国家、严格 no-internet 策略的客户）不可用 | 可在无网络或网络不可靠处运行；**网络延迟常比推理延迟更大瓶颈**：ResNet-50 推理可从 **30 ms 压到 20 ms**，网络延迟却可达**数秒** |
| **隐私与合规** | 数据须经网络传输、易被截获；多用户数据集中存储，一次泄露波及面大：《Security》杂志称**近 80% 公司过去 18 个月发生过云数据泄露**；GDPR 下数据跨境/存储约束更难 | 减少数据外传，更易满足 GDPR；**但不能消除隐私风险**——攻击者可直接拿走设备 |
| **资源约束** | 云端算力/内存可弹性扩容 | 需足够算力、内存（存并加载模型）、电池/供电；**在手机上跑全尺寸 BERT 会迅速耗光电池** |

> [!warning] 边缘 ≠ 隐私万能药（p233）
> 原文明确反驳「上边缘就没有隐私问题」：edge computing *might reduce privacy concerns, it doesn't eliminate them altogether*；物理接触设备反而可能让攻击者直接窃取设备与数据。

- **产业动向**（p233）：Google、Apple、Tesla 均宣布自研芯片；ML 硬件初创融资数十亿美元；预计 **2025 年全球活跃边缘设备超过 300 亿台**。
- **由此引出的核心工程问题**（p233–p234）：硬件百花齐放，如何让**同一个模型高效运行在任意硬件后端**？答案是中间表示与编译优化。

#### Compiling and Optimizing Models for Edge Devices（p234）

**1. 框架 × 硬件的 N×M 困境（p234–p235）**

- 模型要跑在某硬件后端上，该框架必须被硬件厂商支持。例：**TPU 2018 年 2 月公开发布，直到 2020 年 9 月才支持 PyTorch**；此前用 TPU 只能选 TPU 支持的框架（p234）。
- 原因在于不同硬件的**计算原语（compute primitives）与内存布局**不同：CPU 的计算原语过去是**标量（scalar）**、GPU 是**一维向量**、TPU 是**二维向量（tensor）**；卷积算子在一维向量与二维向量上的实现差异巨大；还需考虑 **L1 / L2 / L3 布局与 buffer 大小**（p234–p235，脚注 44 补充：如今许多 CPU 有向量指令、部分 GPU 有二维的 tensor cores）。
- 结果：框架开发者只支持少数服务器级硬件，硬件厂商只为窄范围框架提供 kernel library，部署到新硬件需要大量手工（p235）。

> [!info] 建议复习原书图表：第 234 页 - Figure 7-11（语料仅含图注，图未提取）
> 图注：*Different compute primitives and memory layouts for CPU, GPU, and TPU. Source: Adapted from an image by Chen et al.*（TVM 论文，p234 脚注 43）。核心结论：**CPU/GPU/TPU 的计算原语（标量 / 一维向量 / 二维张量）与内存层级布局根本不同**，所以把同一框架直接搬到新硬件是工程密集型工作。

**2. 中间表示（IR）与 lowering（p235–p236）**

- 解法：在框架与平台之间加一层「中间人」——**[[中间表示]]（intermediate representation, IR）**。框架开发者只需把框架代码翻译为该 IR，硬件厂商只需支持这一个 IR（p235）。
- 编译器从模型原始代码出发，先生成一系列**高层与低层 IR**，最后生成目标硬件的原生机器码；这个过程叫 **lowering**（「降」到硬件原生代码），**不是翻译**，因为两者不存在一一映射（p235–p236）。
- **高层 IR 通常是[[计算图]]（computation graph）**：描述计算执行顺序的图（PyTorch / TensorFlow 中的 computation graphs，p236）。

> [!info] 建议复习原书图表：第 235 页 - Figure 7-12（语料仅含图注，图未提取）
> 图注：*A series of high- and low-level IRs between the original model code to machine code that can run on a given hardware backend*。核心结论：**编译器的本质是「模型代码 → 高层 IR（计算图）→ 低层 IR → 硬件原生机器码」的多级 lowering 链条**，IR 解耦了框架与硬件。

##### Model optimization（p236）

- **为什么需要**：能跑 ≠ 跑得快。生成的机器码可能没利用**数据局部性（data locality）、硬件缓存**，也没用上**向量/并行操作**（p236）。
- **跨框架开销**：典型 ML 工作流可能用 pandas/dask/ray 抽特征、NumPy 做向量化、Hugging Face Transformers 生成特征，再用 sklearn / TensorFlow / LightGBM 的 ensemble 预测；单函数各自或许已优化，**跨框架几乎无优化**，朴素地在函数间搬数据可导致**整个工作流慢一个数量级**。Stanford DAWN lab（Weld 论文，p236 脚注 45）发现典型 NumPy + pandas + TensorFlow 负载**单线程比手写优化代码慢 23 倍**（p236）。
- **人力替代方案与岗位画像**：公司常等模型上线太慢后雇 optimization engineer；Mythic 的 AI Engineering JD 要求 4 项工作（p236–p237）：
  1. 开发量化与鲁棒性重训工具；
  2. 研究利用神经网络适应性的新编译器特性；
  3. 为自家硬件产品开发优化的神经网络；
  4. 对接内外部客户需求。
  这类人才**兼具 ML 与硬件架构专长，稀缺且昂贵**；因此**优化编译器（optimizing compilers）**是自动化替代方案（p237）。
- **两种优化粒度（p237）**：
  - **局部（local）**：优化单个算子或一组算子；
  - **全局（global）**：端到端优化整张[[计算图]]。

**四种常见局部优化技术（p237–p238）**

| 技术 | 机制 | 要点 |
|---|---|---|
| **Vectorization（向量化）** | 对循环/嵌套循环，不再一次一项，而是**同时执行内存中连续的多项** | 减少数据 I/O 带来的延迟 |
| **Parallelization（并行化）** | 把输入数组（或 n 维数组）切成相互独立的工作块，各块分别计算 | 依赖数据可分块 |
| **Loop tiling（循环分块）** | 改变循环内的数据访问顺序以利用硬件内存布局与缓存 | **硬件相关**：CPU 上的好访问模式在 GPU 上未必好（p238 脚注 46） |
| **Operator fusion（[[算子融合]]）** | 把多个算子融合成一个以避免冗余内存访问：对同一数组的两个操作原本要两遍循环，融合后只需一遍 | 例见 Figure 7-13、Figure 7-14（p238–p239） |

> [!info] 建议复习原书图表：第 238 页 - Figure 7-13（语料仅含图注，图未提取）
> 图注：*An example of an operator fusion. Source: Adapted from an image by Matthias Boehm*。核心结论：**把作用在同一数组上的多个算子合并成一次遍历**，直接省掉重复的内存读写，是局部优化的典型手段。

> [!info] 建议复习原书图表：第 239 页 - Figure 7-14（语料仅含图注，图未提取）
> 图注：*Vertical and horizontal fusion of the computation graph of a convolution neural network. Source: Adapted from an image by TensorRT team*（TensorRT 3，脚注 48：**CBR = convolution, bias, and ReLU**）。核心结论：**利用计算图更高层结构做纵向/横向融合**能获得远大于单算子优化的加速，这正是 **TensorRT** 一类推理优化器的核心思路。

##### Using ML to optimize ML models（p240）

- **手工启发式的两大缺点**（p240）：① **非最优**（无法保证是最佳执行方案）；② **非自适应**（换框架或新硬件架构需重做海量工作）。优化还取决于计算图里的算子类型：CNN ≠ RNN ≠ Transformer；硬件厂商（NVIDIA、Google）主要优化 **ResNet-50、BERT** 这类热门模型，研究者提出新架构时往往得自己先优化出速度才可能被采纳。
- **穷举不可行**：三个算子 A、B、C 就可 fuse(A,B)、fuse(B,C)、fuse(A,B,C)；组合路径数爆炸，全试一遍 intractable → 用 ML **缩小搜索空间**并**预测路径耗时**（p240）。
- **两个具体方案**（p241）：
  - **cuDNN autotune**：PyTorch GPU 上设 `torch.backends.cudnn.benchmark = True`，在一组预设选项中搜索执行 convolution 的最快方式；**只对卷积算子有效**；
  - **autoTVM**（开源编译器栈 **TVM** 的一部分）：作用于**子图（subgraphs）**而非单个算子，搜索空间更复杂，四步流程（p241）：
    1. 把[[计算图]]拆成子图；
    2. 预测每个子图的大小；
    3. 为每个子图分配搜索时间、找最佳执行路径；
    4. 把各子图的最优路径拼接起来执行整张图。
    autoTVM **实测每条路径的真实运行时间**作为 ground truth 训练 **cost model** 预测未来路径耗时；**优点**：数据来自运行时，可自适应任意硬件；**缺点**：cost model 需要时间才开始变准（p241）。
- **代价与适用条件**：ML 驱动编译器**可能很慢**（复杂模型搜索需**数小时甚至数天**），但属于**一次性操作**——优化结果可缓存，同一硬件类型下多台设备复用，故最适合「模型已定稿 + 目标硬件明确」的生产场景（p241）。

> [!warning] 别过度解读硬件 benchmark（p240 脚注 49）
> 作者提醒**不要过度解读 MLPerf 之类榜单**：某个流行模型在某硬件上跑得极快，不代表任意模型都快，可能只是该模型被**过度优化（over-optimized）**了。

> [!info] 建议复习原书图表：第 242 页 - Figure 7-15（语料仅含图注，图未提取）
> 图注：*Speedup achieved by autoTVM over cuDNN for ResNet-50 on NVIDIA TITAN X. It takes ~70 trials for autoTVM to outperform cuDNN. Source: Chen et al.*。核心结论：**autoTVM 约需 70 次试验即可在 ResNet-50 / TITAN X 上超过 cuDNN**，说明基于搜索的编译优化能用有限试验换来超越手工启发式的性能。

#### ML in Browsers（p242）

- **核心思路**：生成**能在任意硬件后端上运行**的代码——只要放进浏览器，MacBook、Chromebook、iPhone、Android 手机都能跑，**不必关心芯片是 Intel 还是 ARM**（Apple 换芯片也不是你的问题）（p242）。
- **JavaScript 路线**：可用 **TensorFlow.js、Synaptic、brain.js** 把模型编译成 JavaScript；但 **JavaScript 慢**，且语言表达力有限，难以实现从数据抽特征等复杂逻辑（p242）。
- **更被看好的路线：[[WebAssembly]]（WASM）**（p243）：
  - 开放标准，让可执行程序跑在浏览器里；无论模型用 scikit-learn、PyTorch、TensorFlow 还是别的框架构建，都可**直接编译成 WASM**，得到可由 JavaScript 调用的可执行文件，而**不用为特定硬件编译**；
  - 作者评价：高性能、易用、生态爆发式增长；**截至 2021 年 9 月，全球 93% 设备支持 WASM**（脚注 51 Wasmer / Awesome Wasm，脚注 52 Can I Use _____?）；
  - **主要缺点**：运行在浏览器中所以仍然慢——比 JS 快得多，但与 iOS / Android 原生应用相比仍有差距。Jangda 等（USENIX，"Not So Fast: Analyzing the Performance of WebAssembly vs. Native Code"，脚注 53）测得 WASM 应用平均比原生慢 **45%（Firefox）到 55%（Chrome）**。

> [!warning] 浏览器 ML 的语料范围（p242–p243）
> 本章浏览器部分**只讨论了 JavaScript 编译（TensorFlow.js / Synaptic / brain.js）与 [[WebAssembly]]（WASM）**；原文**未提及 WebGL、WebGPU、ONNX Runtime Web** 等后端或推理运行时，复习时不要把这些工具记成第 7 章原文结论。此外 `ONNX` 在本章仅出现于 p213 的 `torch.onnx.export()` 模型导出示例。

### Summary（p243）

> [!note] 全章收束（p243–p244）
> 1. 这是全书「技术性可能最强」的一章，因为**[[模型部署]]是工程挑战而非 ML 挑战**（p243）。
> 2. 两组核心权衡：[[在线预测]]对**用户偏好变化更敏感**，但要承担**推理延迟**；[[批量预测]]是「模型太慢」的 workaround，代价是**灵活性下降**。云端推理**易搭建**，但受**网络延迟与云成本**制约；边缘推理省网络与钱，但要求设备有足够**算力、内存、电池**（p243）。
> 3. 作者判断：这些挑战大多源于当前硬件限制；随硬件变强且为 ML 优化，**ML 系统会转向「在线 + 设备端」**（online prediction on the edge）（p243）。
> 4. **部署不是 ML 项目的终点**：把模型从开发环境搬到生产环境会带出全新问题——如何让它持续留在生产中；第 8 章讨论模型在生产中如何失败、如何持续监控并尽快发现与修复（p244）。

> [!info] 建议复习原书图表：第 244 页 - Figure 7-16（语料仅含图注，图未提取）
> 图注：*As hardware becomes more powerful, ML models will move to online and on the edge*。核心结论：**「硬件能力」是推动预测范式迁移的自变量**——算力与专用优化到位后，[[在线预测]] + [[边缘计算]] 会取代「批量 + 云端」的历史折中。

#### 复习检查清单

- [ ] 1. 「Deploy」在本章的含义是什么？production 为什么是一条光谱？用 FastAPI 做最小部署需要哪几步，作者给出的耗时数字与「难的部分」分别是什么？（p211–p212）
- [ ] 2. 模型导出（序列化）包含哪两部分？TensorFlow 2 与 PyTorch 各用什么 API 导出成什么格式？开发与部署分离有什么代价？（p213）
- [ ] 3. 默写 4 条[[模型部署]]迷思。Myth 1 中 Uber 的 20 国 × 10 模型 = 200 怎么算？Uber、Google、Booking.com、Algorithmia 2021 调研的具体数字各是多少？（p214–p215）
- [ ] 4. Myth 2 中的 software rot / bit rot 与[[数据分布偏移]]如何叠加？Myth 3 为何说「多久更新一次」是错误问题？Etsy / Netflix / AWS 2015 年与微博 10 分钟的数字分别是什么？（p215–p216）
- [ ] 5. Myth 4 用哪份调研支撑「ML 工程师应关心规模」？Stack Overflow 2019 中百人以上公司占比如何表述？（p216–p217）
- [ ] 6. 默写作者要求记住的三种预测模式。[[在线预测]]/[[批量预测]]与 synchronous/asynchronous 为何不能简单划等号？（p217–p218）
- [ ] 7. [[批处理特征]]、[[流式特征]]、online features 三者定义差别是什么？为什么 item embeddings 是 online feature 却不是 streaming feature？DoorDash 估时例子中的两类特征各是什么？（p219）
- [ ] 8. 默写原文 Table 7-1 的三行对比，并从延迟/吞吐/成本/一致性四维复述；Grubhub 3,100 万用户与 62.2 万日订单如何推出「98% 预测算力被浪费」？（p220–p221）
- [ ] 9. 为什么「[[在线预测]]一定比[[批量预测]]低效」不成立？混合方案与 DoorDash/UberEats 并用案例各是什么？哪些场景必须用在线预测？（p220–p222）
- [ ] 10. 从「在线 → 批量 → 在线」的演进逻辑是什么？向在线迁移必需的两个组件各是什么？批量作为 workaround 的原话论点是什么？（p221–p223）
- [ ] 11. Google Maps 到达时间预测例子中，同一「过去 5 分钟平均车速」特征在训练与推理如何分别计算？两套管道引发 bug 的机理是什么？Uber/微博与 feature store 两条解法分别是什么？（p223–p225）
- [ ] 12. 降低推理延迟的三条路径是什么？[[模型压缩]]最初目的是什么？截至 2022 年 4 月开源项目数与四类最常见技术分别是什么？（p226）
- [ ] 13. [[低秩分解]]的原理是什么？SqueezeNet 的 50×/AlexNet 级精度靠什么？MobileNets 把 $K \times K \times C$ 拆成哪两步、参数量公式与 $K=3$ 时的缩减倍数是多少？其主要局限是什么？（p226–p228）
- [ ] 14. [[知识蒸馏]]的 teacher/student 机制与架构自由度是什么？DistilBERT 的 40% / 97% / 60% 三个数字分别指什么？为什么作者又说它未广泛用于生产？（p228）
- [ ] 15. [[剪枝]]在神经网络中的两种含义有何区别？「减少 90%+ 非零参数」为何不等于参数总数变少？Liu 等与 Zhu 等的相反结论分别是什么？（p228–p229）
- [ ] 16. [[量化]]的 32/16/8/1 bit 各叫什么、100M 参数 FP32 占多少 MB？提速的两个原因与按位加法 $32x$ vs $16x$ 怎么算？舍入/缩放的风险、QAT 与 PTQ 区别、TensorFlow QAT 的脚注实情是什么？（p229–p230）
- [ ] 17. 列出至少 4 个低精度训练/推理硬件或框架名及其支持点；Roblox BERT 案例的目标 QPS/延迟、三步改造、量化 7×/8× 收益及作者给的保留意见是什么？（p230–p231）
- [ ] 18. 云端与[[边缘计算]]在成本、网络/可用性、隐私合规、资源约束四方面的具体数字与例子各是什么？为什么「边缘消除隐私风险」是错的？ResNet-50 30 ms→20 ms 与网络延迟数秒说明什么？（p232–p233）
- [ ] 19. 为什么框架直接支持新硬件很难？TPU 与 PyTorch 的支持时间差是多少？IR 与 lowering 的定义、为什么 lowering 不是翻译、高层 IR 通常是什么？（p234–p236）
- [ ] 20. Stanford DAWN lab 的 23× 数字说明什么？局部 vs 全局优化的区别、四种局部优化技术各自机制、Figure 7-14 的 CBR 指什么？（p236–p239）
- [ ] 21. 手工启发式的两个缺点是什么？`torch.backends.cudnn.benchmark=True` 与 autoTVM 的适用范围及 autoTVM 四步流程分别是什么？约 70 次 trials 与「数小时甚至数天」分别出自哪里？（p240–p242）
- [ ] 22. 浏览器 ML 的 JavaScript 路线有哪些工具、局限是什么？[[WebAssembly]] 的 2021 年 9 月 93% 支持率与 Jangda 等 45%/55% 性能差距各说明什么？本章浏览器部分**没有**提到哪些常见 Web ML 后端？（p242–p243）

## 第 8 章 Data Distribution Shifts and Monitoring（p245）

> [!abstract] 本章主线（p245–p282）
> 部署模型不是终点，生产环境的性能会随时间退化。本章按「故障分类 → 数据分布偏移的成因/类型/检测/应对 → 监控与可观测性」展开：先区分软件系统故障与 ML 特有故障，再聚焦[[数据分布偏移]]这一几乎所有生产模型都会遇到的棘手问题，最后给出监控指标体系与工具箱。第 8 章只负责**被动发现**问题，**主动修复**由第 9 章[[持续学习]]完成。

开篇案例（p245–p246）：某公司请咨询公司花 6 个月开发了杂货库存预测模型，部署后表现良好并向投资人宣称自己是 AI 驱动公司；一年后部分商品需求被持续高估（过期损耗）、部分被持续低估（销售损失），库存团队起初手工修正预测，最终模型坏到无法使用。摆在公司面前的三个选项：付给原咨询公司一笔离谱费用更新模型、付给新咨询公司更多钱（还需时间熟悉业务）、或组建内部团队长期维护。教训：**模型上线后必须持续监控性能并部署更新**。

### Causes of ML System Failures（p246）

失败（failure）的定义：**系统的一项或多项预期被违反**。传统软件主要关心运行预期（operational expectations，如延迟、吞吐）；ML 系统同时关心运行预期与 ML 性能预期（ML performance expectations）。

| 预期类型 | 英法翻译系统实例（p246） | 违反时的典型信号 | 检测难度 |
|---|---|---|---|
| 运行预期 | 给定英文句子，1 秒内返回法文翻译 | 超时、404、OOM、段错误（segmentation fault） | 低，伴随明显运行故障 |
| ML 性能预期 | 返回译文 99% 的情况下准确 | 译文错误率持续超标，无报错 | 高，需在生产环境测量模型性能 |

> [!warning] ML 系统常常「静默失败」（p247）
> 输入一个英文句子没返回译文属于运行故障；返回了错误译文却不一定算故障（准确率预期允许误差），只有持续输入不同句子、持续得到错误译文才算违反性能预期。检测「是否 99% 正确」需要知道正确答案，而生产环境往往没有 ground truth，Google Translate 大量明显错译被用户照单全收就是典型。因此 ML 特有故障比非 ML 故障更隐蔽、更危险。

本节把故障分为两类：**software system failures**（非 ML 系统也会发生的故障）与 **ML-specific failures**（ML 系统特有故障）。

#### Software System Failures（p247）

即非 ML 系统同样会遇到的故障，原文列举 4 类：

| 故障 | 原文机制（p247–p248） |
|---|---|
| Dependency failure | 系统依赖的软件包或代码库损坏；第三方维护时高发，尤其当维护方已不存在时（脚注 2：这也是许多公司偏好开源软件的原因——至少能拿到代码自行维护） |
| Deployment failure | 部署错误，例如误部署旧版本模型的二进制文件、系统缺少读写特定文件的权限 |
| Hardware failures | 部署模型的 CPU/GPU 行为异常，例如 CPU 过热损坏（脚注 3：宇宙射线也会造成硬件软错误 soft error） |
| Downtime or crashing | 某组件运行在 AWS 或托管服务上，服务器宕机则系统随之宕机 |

关键实测数据（p248）：2020 年 Google 的 Daniel Papasian 与 Todd Underwood 回顾了过去 15 年间某大型 ML 流水线的 **96 起故障**，其中 **60 起（60/96 = 62.5%）** 与 ML 无直接关系，多数是分布式系统问题（workflow scheduler / orchestrator 出错）或数据管道问题（多源数据 join 错误、用错数据结构）。作者由此给出判断：**「ML engineering is mostly engineering, not ML」**，并推荐 O'Reilly 的 *Reliable Machine Learning*（Todd Underwood 为作者之一）。

> [!warning] 两个易错点（p248）
> 1. 非 ML 故障也可能**间接**由 ML 引起：ML 系统算力需求更大，可能使服务器更频繁崩溃（脚注 4）。
> 2. 随 MLOps 工具与最佳实践成熟，软件系统故障占比有望下降，而 [[ML 特有故障]] 占比会上升——因此「现在多数故障不是 ML 特有」不能作为忽视后者的理由。

#### ML-Specific Failures（p249）

ML 特有故障清单：数据采集与处理问题、糟糕的超参数、训练管线与推理管线变更未正确同步（反之亦然）、导致性能随时间退化的[[数据分布偏移]]、[[边缘案例]]、[[退化反馈循环]]。数据问题见第 4 章、超参数调优见第 6 章、训练/推理双管线风险见第 7 章；本章聚焦模型部署后新出现的三类：**生产数据不同于训练数据、边缘案例、退化反馈循环**。

> [!warning] 占比小不等于危害小（p249）
> 虽然 ML 特有故障在总故障中占比较小，但更难检测、更难修复，且可能直接导致 ML 系统完全无法被使用。

##### Production data differing from training data（p249）

模型学到的是训练数据的底层分布，目的是对未见数据（unseen data）给出准确预测；开发期用测试数据估计这种泛化能力。课程中的经典假设是：未见数据来自与训练数据**相同的平稳分布（stationary distribution）**。该假设在多数情况下不成立，原因有二（p250）：

1. **真实分布 ≠ 训练分布**：现实数据多维且近乎无限，训练数据受时间、算力、人力约束而有限；第 4 章讨论的各种选择与采样偏差会使二者背离，小到生产环境使用不同的 emoji 编码，都会造成 **[[训练服务偏差]]（train-serving skew）**——开发期表现极好、上线即崩。
2. **真实世界非平稳**：2019 年搜索「Wuhan」多想查旅行信息，COVID-19 之后则多想了解疫情起源，分布随时间变化；模型刚部署表现好、随后逐渐退化的失败模式需要**只要模型还在生产就持续监控**。

偏移并非罕见事件，而是**随时、突然/渐进/季节性**发生：竞争对手调价、新地区上线、名人提及带来用户激增（突然）；社会规范、文化、语言、趋势、行业演变（渐进）；冬季雨雪比春季更常叫网约车（季节性）。

> [!warning] 监控面板上的「偏移」多半是内部错误（p250–p251）
> 某监控服务公司 CTO 估计其服务捕获的漂移中约 **80% 由人为错误引起**（脚注 9）。典型内部错误：数据管道 bug、缺失值被错误填入、训练与推理特征提取不一致、用错数据子集统计量做标准化、模型版本错误、App 界面 bug 迫使用户改变行为。检测到偏移后先查内部错误，再谈分布变化。

##### Edge cases（p251）

自动驾驶 Carroll 式假设：99.99% 的时间安全驾驶，0.01% 的时间可能发生致残/致命事故（脚注 10：2019 年美国每 10 万持证驾驶员交通事故死亡 15.8 人，即 0.0158%，故 99.99% 仅略优于普通人类司机）——你会坐吗？**[[边缘案例]]** 是极端到令模型犯灾难性错误的数据样本；通常来自同一分布，但如果模型表现糟糕的样本数量突然增加，可能预示底层分布已发生偏移。除自动驾驶外，医疗诊断、交通控制、e-discovery（电子取证，脚注 12）等安全关键场景，以及客服聊天机器人偶尔输出种族主义/性别歧视内容这类品牌风险场景，都会因边缘案例而不可用。

##### Edge Cases and Outliers（p252）

> [!note] 异常值 vs 边缘案例（p252）
> **[[异常值]]（outlier）是数据层面的定义**：与其他样本显著不同的样本；**[[边缘案例]]是性能层面的定义**：模型表现显著差于其他样本的样本。异常值可能导致模型表现异常糟糕而成为边缘案例，但并非所有异常值都是边缘案例——高速公路上有人横穿是异常值，若自动驾驶车能准确检测并做出正确运动决策，就不是边缘案例。

开发期可删除异常值以改善决策边界与泛化（见 Figure 8-1）；推理期通常**无法**删除或忽略与其余查询显著不同的请求，可以转换（输入「mechin learnin」时 Google 提示「是否指 machine learning」），但更根本的做法是让模型对意外输入也表现良好。

> [!info] 建议复习原书图表：第 252 页（书页 232） - Figure 8-1
> 核心结论：单个异常值即可把决策边界拉偏、大概率降低对未见数据的准确性，因此训练前剔除异常值常有利；但推理期不能靠剔除来回避。语料仅含图注，无图像。

> [!warning] 语料图像缺失（全片适用）
> 语料中 Figure 8-1～8-8 与 Figure 9-1～9-7 均**只保留图注、无实际图像**，下文所有「建议复习原书图表」索引均依据图注概括核心结论，复习时需回看原书对应页核对图形细节。

##### Degenerate feedback loops（p253）

反馈回路原本指从展示预测到收到反馈、再用于评估与训练下一版模型的时间（第 4 章「Natural Labels」）。**[[退化反馈循环]]** 的定义：系统输出被用于生成系统未来的输入，进而影响未来的输出。在 ML 中，预测影响用户与系统的交互，而交互又被当作同一系统的训练数据。

- 推荐系统实例（p253）：歌曲 A、B 初始排名仅略有差异，因 A 略靠前而展示位置更高 → 用户更多点击 A → 系统更确信 A 好 → A 排名进一步提高。这也是热门电影/书籍/歌曲越来越热、新内容难以上榜的原因，别名包括 **exposure bias、popularity bias、filter bubbles、echo chambers**（Jiang et al. 2019）。
- 简历筛选实例（p253–p254）：若特征 X（可替换为「毕业于斯坦福」「在 Google 工作过」「男性」）能预测胜任度，模型推荐含 X 的简历 → 招聘官只面试含 X 者 → 公司只雇含 X 者 → 模型进一步加大 X 权重（脚注 14：与幸存者偏差 survivorship bias 相关）。监控特征重要性（第 5 章）有助于发现对 X 的异常偏重。
- 后果：轻则次优，重则放大数据中既有偏见。

###### Detecting degenerate feedback loops（p254）

离线难以检测，因为退化回路源自用户反馈，而系统上线前没有用户；但推荐系统可离线用**输出流行度多样性**间接衡量：物品被交互次数（seen/liked/bought 等）通常呈长尾分布，可用 **aggregate diversity**、**average coverage of long-tail items**（Brynjolfsson et al. 2011；Fleder & Hosanagar 2009；Abdollahpouri et al. 2019）度量，分数低说明输出同质化、可能存在 popularity bias。Chia et al.（2021）进一步提出 **hit rate against popularity**：先按流行度把物品分桶（如 bucket 1 为交互 <100 次，bucket 2 为 >100 且 <1000 次……），再逐桶测推荐准确率；若对热门物品远好于长尾物品，则可能受 popularity bias 影响。上线后若预测随时间越来越同质化，多半已出现退化反馈循环。

###### Correcting degenerate feedback loops（p255–p256）

两种修正方法：

1. **随机化（randomization）**：不只展示高分物品，而是插入随机物品以测其真实质量。TikTok 给每个新视频随机分配初始流量池（可达数百次 impressions），据此估计无偏质量以决定进入更大流量池还是判为无关；代价是用户体验下降（Adomavicius & Kwon 2012），可用[[上下文老虎机]]等智能探索策略在可接受的精度损失内提升多样性；Schnabel et al. 用少量随机化 + 因果推断估计歌曲无偏价值，修正了推荐对创作者的公平性。
2. **[[位置特征]]（positional features）**：若展示位置影响反馈，就把位置编码进特征——数值型（1、2、3……）或布尔型（是否排第一）。注意与第 5 章的 positional embeddings 不同。原文给出朴素示例 Table 8-1：训练时加入「1st Position」特征，让模型学到「排第一」对点击率的影响；推理时把该特征统一设为 `False`，得到与位置无关的点击概率，再自行决定展示顺序。

**Table 8-1. Adding positional features to your training data to mitigate degenerate feedback loops（p256）**

| ID | Song | Genre | Year | Artist | User | 1st Position | Click |
|---|---|---|---|---|---|---|---|
| 1 | Shallow | Pop | 2020 | Lady Gaga | listenr32 | False | No |
| 2 | Good Vibe | Funk | 2019 | Funk Overlord | listenr32 | False | No |
| 3 | Beat It | Rock | 1989 | Michael Jackson | fancypants | False | No |
| 4 | In Bloom | Rock | 1991 | Nirvana | fancypants | True | Yes |
| 5 | Shallow | Pop | 2020 | Lady Gaga | listenr32 | True | Yes |

> [!warning] 位置特征朴素做法并不充分（p256）
> 只加 `1st Position` 并在推理时置 `False` 可能不足以消除退化循环。更成熟的做法是双模型：模型 1 在给定展示位置时预测「用户看到并考虑该推荐」的概率；模型 2 在「已看到并考虑」条件下预测点击概率，**完全不含位置信息**。

### Data Distribution Shifts（p257）

**[[数据分布偏移]]（data distribution shift，简称 data shift）**：监督学习中模型所处理的数据随时间变化，导致预测随时间变得不准确。训练数据分布称 **source distribution**，推理数据分布称 **target distribution**。该问题早在 1986 年即有研究（Schlimmer & Granger, "Incremental Learning from Noisy Data"），另有 Quióneros-Candela 等 2008 年 MIT Press 专著 *Dataset Shift in Machine Learning*。

> [!warning] 术语混用（p257）
> 文献常把 data distribution shift 与 concept drift、covariate shift，偶尔与 label shift 混用，实为三个不同子类型。本节数学化定义主要服务于研究（设计检测/适应算法）；生产中的数据科学家通常不先分辨类型，而是直接关注如何应对。

#### Types of Data Distribution Shifts（p257）

设输入为 $X$、输出为 $Y$，训练样本来自联合分布 $P(X,Y)$，ML 通常建模 $P(Y|X)$。联合分布有两种分解：

$$P(X,Y) = P(Y|X)P(X)$$

$$P(X,Y) = P(X|Y)P(Y)$$

| 类型 | 定义 | 对应分解 | 直觉 |
|---|---|---|---|
| [[协变量偏移]] Covariate shift | $P(X)$ 变，$P(Y|X)$ 不变 | 第一种 | 输入变，给定输入的输出条件不变 |
| [[标签偏移]] Label shift（prior shift / prior probability shift / target shift） | $P(Y)$ 变，$P(X|Y)$ 不变 | 第二种 | 输出先验变，给定输出时输入分布不变 |
| [[概念漂移]] Concept drift（posterior shift） | $P(Y|X)$ 变，$P(X)$ 不变 | 第一种 | 相同输入、不同输出 |

> [!note] 脚注 21 的研究空白（p258）
> 第二种分解下「$P(X|Y)$ 变化而 $P(Y)$ 不变」的情形，作者称从未见到相关研究，询问专攻数据偏移的研究者后也被告知该设定太难研究。

##### Covariate shift（p258–p260）

协变量（covariate）指影响结果但非直接研究对象的自变量：研究位置对房价影响时，面积是协变量；监督学习中标签是直接关注变量，输入特征即协变量。

- **例子（乳腺癌检测，p258–p259）**：40 岁以上女性风险更高，故「年龄」为输入；训练数据中 40 岁以上占比高于推理数据，即 $P(X)$ 不同，但给定「>40 岁」时患癌概率 $P(Y|X)$ 不变。
- **开发期成因**：① 样本选择偏差（sample selection bias，如去乳腺癌检查诊所采样，40 岁以上占主导，Gretton et al. 2009）；② 为让模型易学而人为改变训练数据（对稀有类过采样/多采集）；③ 主动学习（active learning）按启发式挑最有价值的样本，改变了训练输入分布（Sugiyama & Kawanabe 2012）。
- **生产期成因**：免费用户转付费预测模型中收入是特征，市场部投放活动吸引更富裕人群，$P(X)$ 变化但给定收入水平的转化率 $P(Y|X)$ 不变。
- **已知偏移时的应对：[[重要性加权]]（importance weighting）** 两步：① 估计真实输入分布与训练输入分布的密度比；② 按该密度比给训练样本加权后训练模型（Fang et al. NeurIPS 2020；Gretton et al. 2009）。
- 若事先不知道真实分布如何变化，很难预先训练出鲁棒模型；学习跨分布不变潜变量表征的研究（Zhao et al. 2019）作者未见到工业界采用。

##### Label shift（p260）

$P(Y)$ 变、$P(X|Y)$ 不变。协变量偏移往往会**同时**带来标签偏移：乳腺癌例子中训练数据 40 岁以上更多 → 训练集中 POSITIVE 比例更高；但从训练集与测试集各随机抽一位患癌者，其超过 40 岁的概率相同，即 $P(X|Y)$ 不变。

> [!warning] 原文举例与论断不一致（p260）
> 原文先断言「然而，并非所有协变量偏移都会导致标签偏移（not all covariate shifts result in label shifts）」，随后举的例子却是：所有女性服用预防药物使各年龄的 $P(Y|X)$ 下降，「so it's no longer a case of covariate shift」，而给定患癌者年龄分布仍相同，「so this is still a case of label shift」。这个例子证明的是**「有标签偏移而没有协变量偏移」**，与前面的论断方向相反，原文未给出「有协变量偏移而无标签偏移」的例子。由于 $P(Y)=\int P(Y|X)P(X)dX$，当 $P(X)$ 变而 $P(Y|X)$ 不变时 $P(Y)$ 一般也会变，需注意该表述的逻辑问题。

检测与适应标签偏移的方法与协变量偏移类似；相关研究包括 Lipton et al.（2018）无需目标标签的 Black Box Shift Estimation。

##### Concept drift（p261）

$P(X)$ 不变、$P(Y|X)$ 变化，即「同样输入、不同输出」（后验偏移）。实例：COVID-19 前旧金山三居室公寓售价 $2,000,000，疫情初期人口外流后同样公寓仅 $1,500,000，房屋特征分布未变而价格条件分布已变。许多概念漂移呈**周期性/季节性**：网约车价格工作日与周末不同、节假日期间机票上涨；企业可为不同周期训练不同模型（如工作日模型 + 周末模型）。

> [!warning] 现实中的复合偏移（p261–p262）
> 没有规定一次只能发生一种偏移，模型可能同时承受多种漂移；研究界命名尚未统一，许多论文仍假设事先知道偏移方式或同时拥有源/目标分布的标签，而现实中未来数据未知、获取新标签可能昂贵、缓慢甚至不可能。

#### General Data Distribution Shifts（p261）

两类研究较少但同样会损害性能的变化：

| 变化 | 原文定义（p261–p262） | 具体例子 |
|---|---|---|
| **[[特征变更]] Feature change** | 新增/移除特征，或某特征所有可能取值集合变化（脚注 28：可视为 $P(X)$ 与 $P(Y|X)$ 同时变） | 「年龄」从年改为月导致取值区间漂移；作者团队某次因管道 bug 使某特征全变为 `NaN`，模型性能暴跌 |
| **[[标签模式变更]] Label schema change** | $Y$ 的可能取值集合改变；与标签偏移不同，**$P(Y)$ 与 $P(X|Y)$ 都变** | 回归：信用分从 300–850 换成 250–900；分类：新增疾病类别；情感分析从 POSITIVE/NEGATIVE/NEUTRAL 三类把 NEGATIVE 拆成 SAD/ANGRY 变四类 |

Schema 描述数据结构，如类到整数的映射 `{"POSITIVE": 0, "NEGATIVE": 1}`。分类类别数变化时模型结构可能随之变化（脚注 29：softmax 最后一层维度为 `[number_of_hidden_units × number_of_classes]`），可能需要**重新标注数据并从头重训**。高基数任务（high-cardinality，如商品/文档分类）尤其常见。

#### Detecting Data Distribution Shifts（p262）

偏移只有导致性能退化才是问题，因此最直接的思路是监控 accuracy、F1、recall、AUC-ROC 等准确率相关指标；「变化」通常指下降，但**无故突然上升或剧烈波动也应调查**。这些指标需要把预测与 ground truth 比较，而生产环境往往没有标签或标签延迟（第 4 章「Natural Labels」）；能在合理时间窗内拿到标签，会极大提升性能可见性。

| 可监控分布（p263） | 是否需要 ground truth $Y$ |
|---|---|
| 输入分布 $P(X)$ | 否 |
| 标签分布 $P(Y)$ | 是 |
| $P(X|Y)$、$P(Y|X)$ | 是 |

研究界有无需目标分布标签的标签偏移检测（Lipton et al. 2018 Black Box Shift Estimation），但工业界多数漂移检测聚焦**输入分布，尤其是特征分布**。

##### Statistical methods（p263–p265）

| 方法 | 机制与限制（p263–p264） |
|---|---|
| 汇总统计量 | min、max、mean、median、variance、分位数（5th/25th/75th/95th）、偏度、峰度；截至 2021 年 10 月 TensorFlow Extended 内置数据校验也只用汇总统计量检测训练/服务偏差与不同训练日之间的偏移（Hamel Husain 在 Stanford CS 329S 的讲座专门批评其 skew 检测效果差，脚注 31） |
| [[双样本检验]] two-sample test | 判断两组数据的差异是否统计显著：若显著，则差异来自随机采样波动的概率很低，说明来自不同分布（如昨天 vs 今天）。注意**统计显著 ≠ 实际重要**；实用启发式：小样本就能检出 → 差异可能严重；需海量样本才检出 → 多半不值得担心 |
| [[K-S 检验]] Kolmogorov–Smirnov test | 非参数检验，不对底层分布作假设；**只能用于一维数据**，适合标量预测/标签的偏移检测，不适合高维特征；计算昂贵且误报过多（Breck et al., SysML 2019） |
| Least-Squares Density Difference | 基于最小二乘密度差估计（Bu et al. 2018），作者称支持多维输入 |
| [[MMD 最大均值差异]] Maximum Mean Discrepancy | 基于核的多变量双样本检验（Gretton et al. 2012），变体 Learned Kernel MMD（Liu et al. 2020）；研究界流行，但作者写作时未听说工业界使用 |
| Alibi Detect | 开源 drift detection 算法库，实现多种上述算法（Figure 8-2） |

> [!warning] 汇总统计量相同的「假阴性」（p263）
> 只有当分布适合用均值/中位数/方差概括时这些量才有意义；若这些指标相近，**并不能保证没有发生偏移**。对高维特征，原文强烈建议先降维再做双样本检验（Rabanser, Günnemann & Lipton, "Failing Loudly", 2018），但降维会削弱检验效力。

> [!info] 建议复习原书图表：第 265 页（书页 245） - Figure 8-2
> 核心结论：Alibi Detect 把多种漂移检测算法（含统计检验类）封装为可直接调用的开源实现，是把检测方法落到工程的关键入口。语料仅含图注，无图像。

##### Time scale windows for detecting shifts（p265–p267）

- **突发 vs 渐进、空间 vs 时间**：突发变化比缓慢渐进更易检测（Early Drift Detection Method, Baena-García et al. 2006）；[[空间偏移]] 指跨接入点发生（新增用户群、改用不同类型设备），[[时间偏移]] 指随时间发生，常用做法是把输入当作时间序列处理（Ramanan et al. 2021）。
- **时间窗决定结论（Figure 8-3）**：若数据有周周期，小于一周的窗口无法检出该周期；取 day 9–14 为源分布时 day 15 看似偏移，取 day 1–14 为源分布时 day 15 很可能仍属同一分布。时间偏移与季节变化混杂时极难判定。
- **滑动统计 vs 累积统计（Figure 8-4）**：滑动统计（sliding）只在单一时间窗内计算（如 1 小时），每个窗口开始即重置；累积统计（cumulative）持续用更多数据更新、不重置，因包含历史窗口信息，可能**掩盖**某窗口内的突变（如 16–18 点准确率的骤降）。
- **工程实践**：很多公司以训练数据分布为基准分布，按小时/日粒度监控生产分布；窗口越短检测越快，但越容易误报（Figure 8-3）。部分平台提供 **merge operation** 把小时级统计合并成日级视图；更先进的平台提供 **[[根因分析]]（RCA）**，跨多个时间窗尺寸自动定位变化发生的确切时间窗。
- Lyft 工程团队的时间序列分解案例可作为季节性处理参考，但时间序列分解超出本书范围。

> [!info] 建议复习原书图表：第 266 页（书页 246） - Figure 8-3
> 核心结论：是否判定「已漂移」取决于所选源分布的时间窗；季节性会与真实漂移混淆，窗口过短会误报。语料仅含图注，无图像。

> [!info] 建议复习原书图表：第 267 页（书页 246） - Figure 8-4
> 核心结论：累积准确率会平滑掉小时 16–18 之间的突然下跌，监控突变应使用滑动统计而非累积统计。语料仅含图注，无图像（改编自 MadeWithML 图片）。

#### Addressing Data Distribution Shifts（p268）

| 应对路径 | 核心做法 | 代表工作 / 现状（p268–p269） |
|---|---|---|
| 1. 海量数据训练（研究主流） | 训练数据足够大，覆盖生产可能遇到的分布 | 寄望于学到足够完备的分布 |
| 2. 无新标签的目标分布自适应 | 不用目标分布标签，把已训模型适配到目标分布 | Zhang et al. 2013：因果解释 + 条件/边缘分布核嵌入，同时修正协变量偏移与标签偏移；Zhao et al. 2020：[[域不变表征学习]]无监督域适应；研究远未充分，工业界未广泛采用 |
| 3. 用目标分布的有标签数据重训（工业界主流） | 重训有两种含义：在旧+新数据上**从头训练**，或在已有模型上**继续训练（[[微调]] fine-tuning）** | 需回答两个问题：无状态重训练 vs 有状态训练（第 9 章详述）；用哪个时间窗的数据（最近 24 小时、上周、近 6 个月，或从漂移起点起）。需实验确定策略 |

> [!warning] 供应商宣称需谨慎（p269 脚注 45）
> 有监控厂商声称不仅能量化「何时该重训」，还能指出「用什么数据重训」，作者表示无法验证其有效性。另：许多公司凭直觉按月/周/日定期重训，缺乏实验依据（脚注 41：小公司数据少，基于时间的固定方案反而比过拟合稀疏数据更稳妥）。

与相关术语的关系：把分布视为 domain，适配新分布类似 [[域适应]]；把 $P(X,Y)$ 视为 task，跨联合分布适配可看作 [[迁移学习]]。但迁移学习不为第二任务从头重训基模型，而适配新分布可能需要从头重训。

**面向鲁棒性与可适应性的系统设计（p269–p270）**：

- 特征稳定性 vs 预测力权衡：预测用户是否下载 App 时，App Store 排名很准但变化极快，可把排名分桶为 top 10、11–100、101–1,000、1,001–10,000 等以减缓特征漂移；App 类目变化慢得多但预测力弱。不同特征漂移速率不同，选特征时要权衡准确率与重训频率。
- 按市场拆分模型：旧金山房价变动远快于亚利桑那州乡村，若用一个模型服务两地，必须按旧金山所需频率、用两地数据更新；若每个市场独立建模，则可各自按需更新。

> [!warning] 并非所有性能退化都需要 ML 解法（p270）
> 今天许多 ML 失败仍源于人为错误，应先定位并修复这些错误。检测偏移已很难，确定偏移的根因更难。

### Monitoring and Observability（p270）

**[[模型监控]]**（monitoring）= 跟踪、测量、记录能帮助判断「何时出问题」的各类指标；**[[可观测性]]**（observability）= 把系统搭建成能看清「出了什么问题」的形态，该搭建过程称 **[[插桩]]（instrumentation）**，例如给函数加计时器、统计特征中 NaN 个数、跟踪输入在系统内的变换、记录异常长输入等异常事件。可观测性是监控的一部分，没有一定程度的可观测性，监控无从谈起。

监控首先是**运行指标**（任何软件系统都要监控），分三层：网络层、机器层、应用层；例：延迟、吞吐、最近一分钟/小时/天的预测请求数、返回 2xx 的请求比例、CPU/GPU 利用率、内存利用率。

**可用性（availability）** 用 uptime（系统处于可用状态的时间比例）衡量，「可用」的判定写在 **[[服务级别协议]] SLO/SLA** 中（例如中位延迟 <200 ms 且 99 分位 <2 s 才视为 up）。AWS EC2 截至 2021 年 10 月提供月 uptime ≥ **99.99%（四个九）**，未达标则返还 service credit；99.99% 意味着每月只能宕机约 4 分钟，99.999% 仅约 26 秒。

> [!note] 运行健康 ≠ 模型健康（p271）
> 系统 uptime 达标但预测结果是垃圾，用户依然不满意；因此还必须监控 ML 特有指标。

#### ML-Specific Metrics（p271）

四个管线阶段产生四类 artifact，对应四类监控对象：**准确率相关指标、预测值、特征、原始输入**。

> [!info] 建议复习原书图表：第 271 页（书页 251） - Figure 8-5
> 核心结论：artifact 在管线中越靠后，经历的变换越多，其变化越可能由某个变换环节的错误引起；但同时也越结构化、越接近真正关心的指标，因而越容易监控。语料仅含图注，无图像。

##### Monitoring accuracy-related metrics（p272）

凡系统收到对预测的用户反馈（click、hide、purchase、upvote、downvote、favorite、bookmark、share 等）都应记录与跟踪：部分反馈可推断自然标签 → 直接计算 accuracy/F1/recall/AUC-ROC，是判断性能退化的最直接指标；即使不能直接推标签，也能反映性能变化。YouTube 推荐例：除点击率（CTR）外还应跟踪观看时长与完成率（completion rate）——若 CTR 不变但完成率下降，说明推荐可能在变差。Google Translate 提供赞/踩（Figure 8-6），踩数骤升提示问题，且可定向请专家重译被踩样本以指导下一版标注与训练。

> [!warning] 优化指标的副作用（p272 脚注 47）
> 把 completion rate 当作优化目标，可能使推荐系统偏向短视频。指标既是监控信号也是优化目标，需警惕 Goodhart 式偏移。

> [!info] 建议复习原书图表：第 272 页（书页 252） - Figure 8-6
> 核心结论：把用户显式反馈（赞/踩）接入系统，既提供评估信号，又能指导主动标注以形成数据飞轮。语料仅含图注，无图像。

##### Monitoring predictions（p272–p273）

最常见的监控对象：回归为连续值、分类为离散类别，通常维度低，便于可视化、汇总统计与双样本检验。**预测分布偏移是输入分布偏移的代理信号**——前提是模型权重与偏置没变，输入→输出映射函数不变，则预测分布变化通常意味着底层输入分布变化。还可监控异常模式：如连续输出大量 `False`，「连续 10 分钟全预测 False」可立刻发现，而准确率指标的变化可能要等数天到数周标签积累才显现。

##### Monitoring features（p273–p275）

工业界监控方案主要聚焦特征（模型输入特征 + 从原始输入到最终特征的中间变换），因为特征遵循预定义 schema、结构良好。第一步是 **[[特征验证]]**：检查是否违反从训练数据或常识生成的预期 schema，例如：

- min、max、中位数是否在可接受范围；
- 取值是否满足正则表达式格式；
- 所有取值是否属于预定义集合；
- 某特征值是否总大于另一特征值。

特征常按表组织（列=特征，行=样本），故特征验证又称 **table testing / table validation**，有人称之为「数据的单元测试」；常用开源库 **Great Expectations** 与 AWS 的 **Deequ**（Figure 8-7）。超出基础校验可做双样本检验，但高维特征需降维，会降低检验效力。

> [!info] 建议复习原书图表：第 274 页（书页 254） - Figure 8-7
> 核心结论：Great Expectations 把常见特征校验规则做成内置函数和可复用配置，是落地 table validation 的代表工具。语料仅含图注，无图像。

**特征监控的四大现实顾虑（p274–p275）**：

1. **规模与成本**：一家公司可能有数百个模型、每个模型数百甚至上千特征；每小时为全部特征算汇总统计量既耗算力又耗内存，持续计算过多指标还会拖慢系统、增加用户延迟与异常检测耗时。
2. **信号价值与[[告警疲劳]]**：特征分布一直在漂移且多数无害；理论上微小偏移可致灾难，实践中单个特征的轻微变化常不影响模型。对每个疑似漂移告警会迅速被误报淹没，最终监控团队不再理会告警；核心难题变成判断「哪些特征偏移是关键的」。
3. **归因困难**：特征提取多步骤（填缺失值、标准化）、多库（pandas、Spark）、多服务（BigQuery、Snowflake），输入可能是关系数据库、输出是 NumPy 数组；即使检测到有害特征变化，也难分辨是底层输入分布变了还是某个处理步骤出错。
4. **schema 演进**：需对 schema 做版本管理并映射每个特征对应的预期 schema，否则告警可能只是 schema 不匹配而非数据变化。

##### Monitoring raw inputs（p275）

监控原始输入未必更容易：来源多、格式多、结构多；很多 ML 工作流中原始输入由数据平台团队管理，数据先被搬运到数据仓库且已部分处理，ML 工程师只能查询仓库数据、无法直接访问原始输入。因此这通常是数据平台团队的职责，超出本书范围。

#### Monitoring Toolbox（p276）

业界常称 **metrics、logs、traces** 为监控三支柱，但作者认为三者界限模糊（traces 是 logs 的一种，metrics 可由 logs 计算），故改从使用者视角聚焦 **logs、dashboards、alerts**。

##### Logs（p276–p277）

日志记录运行时产生的事件：容器启动、占用内存、函数被调用/结束、调用了哪些函数、函数输入输出，以及崩溃、堆栈跟踪、错误码。Etsy 的 Ian Malpass 概括为「If it moves, we track it」，连尚未变化的东西也记录以防将来变动。规模极大：2019 年约会 App Badoo 每天处理 **200 亿（20 billion）事件**。现代系统由容器、调度器、微服务、多语言持久化、mesh 路由、临时自动扩缩实例、serverless Lambda 等组成，单个请求可能经过 **20–30 跳**，难点常不是「何时出错」而是「**在哪里出错**」。

**[[分布式追踪]]**：给每个进程分配唯一 ID，错误消息带上该 ID 以便检索关联日志，同时记录时间、服务、函数、关联用户等元数据。日志管理市场 2021 年约 **23 亿美元**，预计 2026 年达 **41 亿美元**。日志分析中的 ML 用例：异常检测、事件优先级分类（usual/abnormal/exception/error/fatal）、服务故障时估计其他相关服务受影响的概率（网络攻击时有用）。处理方式分**批处理**（SQL 查询、Spark/Hadoop/Hive 集群，吞吐高但只能周期性发现问题）与**流处理**（Kafka、Amazon Kinesis 实时传输；KSQL、Flink SQL 实时检索特定事件）。

##### Dashboards（p278）

可视化指标既帮助发现数值间关系，也让产品经理、商务等非工程干系人能参与监控。但图本身不够：Figure 8-8 中两条曲线只能看出 loss 波动大，无法判断是否发生偏移，「画一条波动的线比理解这条线容易得多」。指标过多会导致 **[[仪表盘腐化]]（dashboard rot）**，应精选指标或把底层指标抽象成更高层信号。

> [!info] 建议复习原书图表：第 278 页（书页 258） - Figure 8-8
> 核心结论：图形化不等于可诊断，解读波动需要统计知识与业务经验，过多指标反而稀释注意力。语料仅含图注，无图像。

##### Alerts（p279）

一条告警由三部分组成：

| 组件 | 内容（p279） |
|---|---|
| **alert policy** | 触发条件：指标越阈值，可选持续时长，如模型准确率 <90%，或 HTTP 响应延迟 >1 秒且至少持续 10 分钟 |
| **notification channels** | 通知对象与渠道：Amazon CloudWatch、GCP Cloud Monitoring、邮件 `mlops-monitoring@[your company email domain]`、Slack `#mlops-monitoring`、PagerDuty |
| **alert description** | 尽可能详细地说明现场，并附处置指引或 **runbook**（常规操作流程） |

原文告警描述示例：

```markdown
## Recommender model accuracy below 90%
${timestamp}: This alert originated from the service ${service-name}
```

> [!warning] 告警疲劳既打击士气又危险（p279）
> 半夜被不属于自己职责的琐碎告警叫醒会令人沮丧；长期暴露于无价值告警会让人对关键告警脱敏。必须设置 meaningful conditions，只发出关键告警。

#### Observability（p279）

传统监控不假设系统内部状态与外部输出之间有关系，只看外部输出判断内部是否出错，无法保证能定位根因。随着系统组件增多且大量依赖他方云服务、团队无法控制所有组件内部，业界转而采用源于控制论的 **[[可观测性]]**：用运行时收集的输出（**[[遥测]] telemetry**，希腊语 tele「远程」+ metron「测量」，即来自云服务或客户端设备的 logs 与 metrics）**推断系统内部状态**。它比监控多一层更强假设：内部状态（当前 GPU 利用率、过去一天平均 GPU 利用率）可由外部输出推知。

具备可观测性的系统，**无需发布新代码**即可通过查日志与指标定位问题；关键在于提前插桩、用 tags 与标识关键词记录输出，以便按任意维度切片查询。原文给出的查询示例（p281）：「过去一小时模型 A 返回错误预测的所有用户，按邮编分组」、「最近 10 分钟的异常请求」、「某个输入在系统中的全部中间输出」。在 ML 中，可观测性**包含可解释性**：性能退化时，找出对过去一小时所有错误预测贡献最大的特征（第 5 章特征重要性，书页 142），可帮助定位系统故障原因。

> [!note] 监控的局限（p281）
> 监控本质上是**被动**的：等偏移发生后才检测，揭示问题但不修复问题。要主动更新模型以应对偏移，需要第 9 章的[[持续学习]]。

#### Summary（p281）

- 两类故障：**软件系统故障**（非 ML 系统也会发生，Google 96 起故障中 60 起属此类）与 **ML 特有故障**；随 MLOps 成熟，后者占比预计上升。
- 三类 ML 特有故障成因：生产数据不同于训练数据、[[边缘案例]]（数据相关）、[[退化反馈循环]]（系统设计相关，输出反过来影响输入）。
- 三类偏移：[[协变量偏移]]、[[标签偏移]]、[[概念漂移]]；研究界命名不统一，且常假设已知偏移或源/目标都有标签，与现实的未知未来、标签昂贵/延迟矛盾。
- 监控指标：运行指标（延迟、吞吐、CPU 利用率）+ ML 特有指标（准确率相关指标、预测、特征、原始输入）；画图和算指标容易，判断曲线是否漂移、漂移来自数据还是管道错误需要统计知识；监控应向 DevOps 学习。
- 检测退化只是第一步，下一步是让系统适应变化。

> [!warning] 原文跨章措辞失误（p281）
> 第 8 章 Summary 末尾写「In the next section, we'll introduce continual learning」，但[[持续学习]]实际在**下一章（第 9 章）**而非下一节。此外正文多处内链页码为书的印刷页码而非 PDF 页码（如 p249 写 "Data Distribution Shifts" on page 237，实为 PDF p257；p257 写 "General Data Distribution Shifts" on page 241，实为 PDF p261；p283 写 "How Often to Update Your Models" on page 279，实为 PDF p299），复习时请以 `（pXX）` 标注的 PDF 页码为准。

#### 复习检查清单（p281）

> [!tip] 合上书自测：第 8 章
> 以下 15 题能完整答出，才算掌握本章。

- [ ] 1. 如何定义 ML 系统失败？英法翻译系统的运行预期与 ML 性能预期分别是什么，为何后者「静默失败」？（p246–p247）
- [ ] 2. 软件系统故障的 4 类清单是什么？Google 96 起故障中多少起与 ML 无直接关系，主要出在哪些环节？（p247–p248）
- [ ] 3. ML 特有故障清单包含哪些？本章新展开的三类是什么？（p249）
- [ ] 4. 训练/服务偏差（train-serving skew）的成因是什么？为什么说监控面板上大量「偏移」其实是人为错误？（p250–p251）
- [ ] 5. 异常值（outlier）与边缘案例（edge case）的定义差别是什么？举出「是异常值但不是边缘案例」的例子。（p252）
- [ ] 6. 退化反馈循环的形式化定义是什么？歌曲 A/B 排名与简历筛选 X 特征两个例子如何体现它？（p253–p254）
- [ ] 7. 离线与在线分别如何检测退化反馈循环？aggregate diversity、hit rate against popularity 怎么做？（p254）
- [ ] 8. 修正退化反馈循环的两类方法是什么？TikTok 初始流量池与双模型位置建模各解决什么问题？（p255–p256）
- [ ] 9. 写出 $P(X,Y)$ 的两种分解，并据此给出 covariate shift、label shift、concept drift 的定义与各自实例。（p257–p261）
- [ ] 10. 特征变更与标签模式变更和三类经典偏移有何区别？类别数变化对 softmax 层意味着什么？（p261–p262）
- [ ] 11. 汇总统计量、两样本检验、K-S 检验、LSDD、MMD 各自适用条件与局限是什么？为何建议先降维？（p263–p264）
- [ ] 12. 时间窗选择如何影响漂移判定？滑动统计与累积统计差别是什么，Figure 8-4 说明了什么？（p265–p267）
- [ ] 13. 应对分布偏移的三条主要路径是什么？特征稳定性与预测力的权衡、按市场拆分模型如何降低更新成本？（p268–p270）
- [ ] 14. 监控、可观测性、插桩、遥测四者关系是什么？四类 ML 特有监控 artifact 按管线顺序是什么？（p270–p271）
- [ ] 15. 一条告警由哪三部分组成？AWS EC2 99.99% uptime 对应每月约多少宕机时间？可观测性为什么包含可解释性？（p271–p281）

---

## 第 9 章 Continual Learning and Test in Production（p283）

> [!abstract] 本章主线（p283–p311）
> 第 8 章教「发现偏移」，本章教「适应偏移并安全上线」。主线三段：① [[持续学习]]——把更新模型的能力变成基础设施（无状态重训练 vs 有状态训练、四阶段演进、更新频率判据）；② **Test in Production**——用真实流量验证更新（影子部署、A/B 测试、金丝雀发布、交错实验、老虎机）；③ 强调「测什么」之外还有「谁来测」，评估流程应像 CI/CD 一样标准化、自动化。
> 与第 8 章互补：**监控**被动记录当前模型输出，**生产测试**主动选择由哪个模型产生输出，二者共同服务于「何时更新模型」，而持续学习负责安全高效地自动化这个更新。

### Continual Learning（p284）

常见误解：以为[[持续学习]]就是每来一个新样本就更新一次模型。极少公司这么做，原因有二：① 神经网络逐样本学习易发生 **[[灾难性遗忘]]**（catastrophic forgetting，学习新信息时突然彻底遗忘旧信息，Serrà et al. 2018）；② 现有硬件后端为批处理设计，一次只处理一个样本严重浪费算力、无法利用数据并行。

实际做法：以 **micro-batches** 更新，例如每 **512 或 1,024 条样本**更新一次（最优批量因任务而异）。更新前必须评估，因此**不能直接改现有模型**：创建其副本，用新数据更新副本，只有证明更优才替换。现有模型称 **champion model**，更新副本称 **[[英雄模型与挑战者模型|challenger]]**（Figure 9-1）。现实中可同时存在多个 challenger，失败 challenger 的处理也比「直接丢弃」复杂得多。

> [!warning] 持续学习 ≠ 高频更新（p285）
> 很多人把它想象成每 5 或 10 分钟更新一次。多数公司不需要这么快：一是流量不足、没有足够新数据支撑该频率；二是模型衰减没那么快。若把重训从一周改为一天没有收益却增加开销，就没必要改。

> [!info] 建议复习原书图表：第 285 页（书页 265） - Figure 9-1
> 核心结论：通过 champion/challenger 副本机制把「更新」与「上线」解耦，先评估 challenger 再决定是否替换 champion，是安全持续学习的基本骨架。语料仅含图注，无图像。

#### Stateless Retraining Versus Stateful Training（p285）

**持续学习的本质不是频率，而是重训的方式**：多数公司做的是 **[[无状态重训练]]（stateless retraining）**——每次从零训练；持续学习还允许 **[[有状态训练]]（stateful training）**——从上次 checkpoint 继续训练，又称 fine-tuning 或 incremental learning（脚注 2：叫 "stateful training" 而非 "stateful retraining"，因为这里并没有 re-training）。Figure 9-2 对比二者。

| 维度 | Stateless retraining（p285–p287） | Stateful training（p286–p287） |
|---|---|---|
| 起点 | 从零初始化 | 加载上一 checkpoint |
| 所需数据量 | 大，如近 3 个月全部数据 | 小，如从昨天 checkpoint 出发只需近 1 天数据 |
| 算力与收敛 | 成本高 | 收敛更快、算力更省 |
| 数据存储与隐私 | 同一数据样本会在多轮训练中被复用，必须持久化存储 | 每次更新只用新数据、样本只用一次，可能**完全不存储数据**，缓解严格隐私要求 |
| 实践 | 工业界主流 | 成功公司也常偶尔从零训练做校准，或与从零训练并行、用 [[参数服务器]] 合并两个更新模型（Li et al. 2013） |

硬数据（p286）：Grubhub 从每日 stateless retraining 改为每日 stateful training，训练算力成本降低 **45 倍**，purchase-through rate 提升 **20%**（Egg 2021）。

**两类模型更新（p287）**：

- **[[模型迭代]]（model iteration）**：给现有架构加新特征，或改变模型架构；
- **[[数据迭代]]（data iteration）**：架构与特征不变，仅用新数据刷新模型。

当前 stateful training 主要用于**数据迭代**；模型迭代仍需从头训练。研究尝试用 knowledge transfer（Google 2015）、**model surgery**（OpenAI 2019：选择网络中未变化的部分直接迁移已训权重，只重初始化须变部分）绕过从头训练，但作者未见到明确的工业界成果。

> [!info] 建议复习原书图表：第 286 页（书页 266） - Figure 9-2
> 核心结论：无状态重训练反复复用并存储历史数据，有状态训练仅用新数据沿 checkpoint 增量前进，因此后者更省数据、算力且利于隐私。语料仅含图注，无图像。

###### Terminology Ambiguity（p288）

作者用 "continual learning" 而不用 "online learning"（Google 搜索首屏是网课）或 "continuous learning"：

- 有人用 **online learning** 特指「每个新样本都学习」，此时 continual learning 是 online learning 的泛化；
- **continuous learning** 指逐样本持续学习，而 continual learning 是按一批批 / micro-batches 学习；
- continuous learning 有时也指 ML 的持续交付（DevOps 视角的 pipeline），而 continual learning 是 ML 视角；
- 因 "continuous learning" 歧义太大，作者希望社区弃用该词。

#### Why Continual Learning?（p288）

三个核心用例：

1. **对抗突发分布偏移（dynamic pricing）**：Lyft 某街区周四晚历史需求清淡，模型预测低价、司机不愿上线；当晚突然有大型活动、需求激增，若模型不能迅速提价并调动司机，乘客久等、转投竞品、收入流失。
2. **适应稀有事件**：Black Friday 一年一次，无法积累足够历史数据预测今年行为，模型应在当天用新鲜数据持续学习；2019 年阿里巴巴以 **$103 million** 收购 Apache Flink 背后的 Data Artisans 团队，用于改造 Flink 服务 ML， flagship 用例是双十一（Singles Day）推荐。
3. **[[连续冷启动]]（continuous cold start）**：经典冷启动是新用户无历史数据（只能推热门电影）；连续冷启动推广到**老用户**——从笔记本换手机导致行为变化、未登录（新闻站常见）、访问频率过低致历史数据过期。Coveo 发现电商站点常有 **>70% 的购物者一年访问少于 3 次**。若模型不能快速适应，用户可能在下次更新前就流失。TikTok 能在几分钟内、看几个视频后就适应用户，证明其预测潜力。

> [!note] 反向提问（p290）
> 「为什么需要持续学习？」应改问「为什么不持续学习？」——它是 batch learning 的超集，能覆盖传统批学习的一切并解锁后者做不到的用例；若搭建与运行成本相同，没有理由不做。

#### Continual Learning Challenges（p290）

三大挑战：**新鲜数据获取、评估、算法**。

###### Fresh data access challenge（p290–p292）

每小时更新就需要每小时有新数据。许多公司从数据仓库拉取训练数据，而入库速度受多源汇聚拖累；替代方案是**直接从 Kafka、Kinesis 等实时传输拉数据**，早于入库（Figure 9-3）。

新鲜数据还不够，监督模型还需标签，**更新速度常卡在标注速度**。最适合持续学习的任务是**自然标签 + 短反馈回路**：动态定价（估计需求与供给）、ETA 估计、股价预测、广告 CTR 预测、在线内容推荐（推文、歌曲、短视频、文章）。但自然标签通常只是行为活动，需抽取为标签——**[[标签计算]]（label computation）** 例（p291）：10:33 p.m. 用户 A 点击商品 ID 32345，系统要回查日志确认该商品是否曾推荐给 A、由哪个 query 触发，才能把该推荐标为好推荐（Figure 9-4）。批处理标签计算要等入库再等批任务；用流处理直接从实时传输抽取标签更快。若仍受标注速度限制，可用 **Snorkel** 等程序化标注工具或众包加速。

流式基础设施尚不成熟且工程成本高：Confluent（基于 Kafka）截至 2021 年 10 月估值 **$16 billion**；Snowflake 2020 年末组建流式团队；Materialize 截至 2021 年 9 月融资 **$100 million** 开发流式 SQL 数据库。

> [!info] 建议复习原书图表：第 291 页（书页 271） - Figure 9-3
> 核心结论：从 Kafka/Kinesis 等实时传输直接取数，可绕开数据仓库入库延迟，是提升数据新鲜度的关键架构选择。语料仅含图注，无图像。

> [!info] 建议复习原书图表：第 291 页（书页 271） - Figure 9-4
> 核心结论：用户点击等行为需回查日志并与历史推荐/query 关联才能转成标签，标签计算本身是持续学习的延迟瓶颈。语料仅含图注，无图像。

###### Evaluation challenge（p292–p293）

**最大挑战不是写更新函数（一个脚本即可），而是确保这次更新好到足以部署**。生产中的灾难性失败包括数以百万计的少数族裔被不公拒贷、过度信任 autopilot 导致致命车祸；持续学习会放大风险：① 更新越频繁，出错机会越多；② 在线从真实数据学习更易遭**协同操纵与对抗攻击**——2016 年 Microsoft 的 Tay 聊天机器人上线后即被 troll 用种族主义与厌女言论调教，发布 **16 小时**后被迫关停。

评估本身也构成更新频率瓶颈：某大型在线支付公司的反欺诈系统因欺诈样本极不平衡，新模型必须与现有模型做 A/B 测试后才能上线，而积累足够欺诈交易以准确判断优劣需要约 **两周**，因此系统只能**每两周更新一次**。

###### Algorithm challenge（p293–p294）

仅影响**想极快更新（如每小时）的矩阵类与树类模型**。神经网络可用任意大小的 batch 甚至单样本更新；而协同过滤等矩阵类模型需先用**全量数据**构建 user-item matrix 再做降维，若矩阵很大，频繁重做降维太慢太贵，不适合部分数据上的学习（脚注 20：有人称此设定为 learning with partial information，但该词另有所指）。树模型中 **Hoeffding Tree** 及其变体 **Hoeffding Window Tree**、**Hoeffding Adaptive Tree**（Domingos & Hulten 2000；Bifet & Gavaldà 2009）支持增量数据，但应用尚不广泛。

特征提取代码同样受限：min、max、median、variance 等缩放统计量通常需扫全量数据；若逐个 mini-batch 分别计算，统计量在不同子集间剧烈波动，模型难以跨子集泛化。解决思路是**在线增量计算/近似**这些统计量（Karnin et al. 2016, *Optimal Quantile Approximation in Streams*）；`sklearn.preprocessing.StandardScaler.partial_fit` 提供了运行统计能力，但内置方法慢且支持的 running statistics 种类有限。

#### Four Stages of Continual Learning（p294）

企业走向持续学习通常经历四阶段，每阶段有明确的晋级前置条件：

| 阶段（p295–p299） | 更新方式 | 触发/频率 | 关键基础设施与晋级要求 |
|---|---|---|---|
| **Stage 1: Manual, stateless retraining** | 手工、从零重训 | 性能坏到弊大于利**且**团队有空；半年/季度/一年甚至不更 | ad hoc：数据工程师查仓 → 另一人清洗/提特征/旧+新全量重训/导出二进制 → 再一人部署；代码改动常未同步到生产导致难查 bug。多数采用 ML <3 年、无 ML 平台团队的公司在此阶段 |
| **Stage 2: Automated retraining** | 脚本自动化、仍从零重训 | 定时任务（Spark 等），常凭直觉「每天」「夜间空闲算力时」 | 自动 7 步：拉数 → 下/上采样 → 提特征 → 处理/标注标签 → 启动训练 → 评估 → 部署；三要素：**scheduler**（Airflow/Argo）、**数据可得性**（Stitch Fix 的 Stefan Krawczyk 认为大部分时间花在这里）、**model store**（S3 桶简单但版本管理差且不可读；Amazon SageMaker、Databricks MLflow） |
| **Stage 3: Automated, stateful training** | 自动加载 checkpoint 增量训练 | 固定调度 | 心态转变 + **[[数据与模型谱系]]**追踪（1.0→1.1→1.2、2.0→2.1、3.32/2.11/1.64，须能追溯基模型与所用数据以复现调试；作者称当时无现成 model store 具备该能力，需自建）；若要从实时传输取数还需改造流式管道 |
| **Stage 4: Continual learning** | 按触发条件自动更新并评估 | 动态触发，非固定表 | 触发机制四类（见下）+ 可靠监控（误报会导致过度更新）+ 持续评估流水线；终极形态是**边缘部署 + 持续学习**（设备自带基础模型本地自适应，无需中心服务器与数据往返，省成本且保隐私安全） |

Stage 2 的细节（p296）：不同模型频率不同——推荐系统中商品 embedding 模型可能每周一次（商品属性变化不频繁；若每日新品很多需更频繁，脚注 24），排序模型可能每日一次；且有依赖（embedding 变了排序模型也要跟着更新）。

> [!tip] [[日志等待]]（Log and Wait，p297）
> 新数据已流过预测服务，预测服务已为其抽取过特征；直接复用这些已抽取特征做重训，既省算力，又保证预测与训练的一致性，是缓解 [[训练服务偏差]] 的经典手段。Faire 有相关博客讨论其利弊；该方法尚未普及但正在变流行。

**Stage 4 的四种触发机制（p299）**：

| 触发 | 原文示例 |
|---|---|
| Time-based | 每 5 分钟 |
| Performance-based | 模型性能骤降时 |
| Volume-based | 已标注数据总量增加 5% 时 |
| Drift-based | 检测到重大[[数据分布偏移]]时 |

> [!warning] 误报的连锁后果（p299）
> Stage 3→4 很陡：触发机制依赖可靠监控，而难点不在「检测变化」而在「判断哪些变化重要」。若监控误报多，模型会被以远高于必要的频率更新，且每次更新都带来评估风险。

#### How Often to Update Your Models（p299）

总原则：**先从新数据带来的收益定量入手**；收益越大，重训应越频繁。

##### Value of data freshness（p299–p300）

实验设计：用过去不同时间窗的数据训练多个版本，统一在「今天」的数据上评估，看性能随新鲜度如何变化。原文的 2020 年示例：A 用 1–6 月、B 用 4–9 月、C 用 6–11 月训练，三者都在 12 月数据上测试（Figure 9-5）；若「一个季度前的模型」远差于「一个月前的模型」，就不该等一个季度才重训。实践粒度可细到周/日/小时/分钟。

硬数据：Facebook 2014 年广告 CTR 预测实验（He et al., ADKDD '14）显示，从每周重训改为**每日重训可降低 loss 1%**，收益显著到足以切换整条重训流水线；有成熟基建的公司已细到每几分钟重训（微博 Flink 实践，Yu QCon 2019）。

> [!info] 建议复习原书图表：第 300 页（书页 280） - Figure 9-5
> 核心结论：固定评估集、变动训练时间窗，即可量化数据新鲜度的边际收益，从而用实验而非直觉决定重训频率。语料仅含图注，无图像。

##### Model iteration versus data iteration（p301）

两类更新都要做，但资源此消彼长。若数据迭代收益不大，应投入寻找更好的模型；反之，若换架构需 **100× 算力**换来 **1% 性能**，而用最近 **3 小时**数据更新同一模型只需 **1× 算力**也换来 **1% 性能**，则应选数据迭代。目前没有理论能预先判定哪种更优，只能实验。

> [!note] 实践结论（p301）
> 基建初期、更新 Manual 且慢时，答案是「**尽可能频繁地更新**（as often as you can）」；当基建成熟、数小时甚至数分钟即可完成更新时，答案取决于「更新鲜的数据能带来多少性能增益」，必须先量化[[数据新鲜度]]的价值。

### Test in Production（p301）

离线评估的两类主要方式及其不足：

| 方式 | 机制（p301–p302） | 局限 |
|---|---|---|
| 静态 test splits | 固定测试集，便于公平比较多个模型 | 来自旧分布，不足以评估为适配新分布而更新的模型 |
| **[[回测]] backtest** | 在「过去某一特定时段」的数据上测试预测模型，如用最近一天训练、最近一小时测试（假设最近一小时未进训练） | 若数据管道损坏致最近一小时数据污染，仅靠它不够；且「最近一小时好」不等于「未来好」 |

因此仍需把静态测试集作为 sanity check，并且**唯一能确认模型在生产表现的方式是部署它**——这就是 **Test in Production**（用真实流量在线评估）。以下五类技术大多可（基本）安全地完成在线评估。

| 技术 | 流量分配 | 用户是否接触候选模型预测 | 核心适用条件 / 代价 |
|---|---|---|---|
| [[影子部署]] | 100% 请求同时进两模型，只返回 champion 结果 | 否 | 风险最低；推理算力翻倍 |
| [[A/B测试]] | 随机切分给两（或多）变体 | 是 | 需要一个统计显著的基准比较；要求随机分流 + 足够样本；若模型间相互干扰需分时段交替运行 |
| [[金丝雀发布]] | 小比例逐步放量到 100% | 是 | 降低新版本上线风险；可不随机化（如先放非关键市场） |
| [[交错实验]] | 同一用户同时看到两模型结果 | 是 | 排序/推荐场景，需位置无偏（team-draft）；样本量远小于 A/B |
| [[多臂老虎机]] | 按当前收益动态路由 | 是 | 在线预测 + 短反馈回路；数据效率最高但实现最难 |

#### Shadow Deployment（p302）

三步：① 候选模型与现有模型并行部署；② 每个请求同时路由给两个模型产生预测，但**只把现有模型的预测返回给用户**；③ 记录新模型预测供分析；确认满意后再替换现有模型。

> [!warning] 安全的代价（p303）
> 在确认前不向用户暴露候选预测，风险不高于现有模型，是最安全的部署方式；但它让系统必须生成的预测数**翻倍**，通常意味着推理算力成本翻倍。

#### A/B Testing（p303）

定义：比较两个变体对响应的效果，本例中 champion vs candidate，按预设指标判定谁更好。普及程度：截至 2017 年 Microsoft 与 Google 各 conducts **超过 10,000 次 A/B 测试/年**（Kohavi & Thomke, HBR 2017）。

三步：① 候选模型与现有模型并行部署；② 按比例把流量路由给新模型，其余给现有模型——通常同时服务，但若一模型的预测会影响另一模型（如网约车动态定价中价格影响司机/乘客供给，进而影响另一模型预测），需**交替运行**（第一天全 A、第二天全 B）；③ 监控两边预测与用户反馈，判断性能差异是否统计显著。

两个关键前提（p303–p304）：

1. **真正随机分流**：若存在选择偏差（A 组多是手机用户、B 组多是桌面用户），A 准确率高时无法分辨是模型更好还是「手机」影响了预测质量。
2. **足够样本量**：样本数计算复杂，需参考专门 A/B 测试书籍。

显著性检验复用第 8 章的**[[双样本检验]]**：在漂移检测中统计差异说明分布变了，在 A/B 测试中统计差异说明有足够证据表明一个变体优于另一个。不显著也未必失败：若样本已很大仍不显著，说明两模型差别可能不大，任选其一通常可以。可扩展到 A/B/C、A/B/C/D 多变体。

> [!warning] 原文两处 p 值表述错误（p304）
> 原文写「get the result that model A is better than model B with the p-value of p = 0.05 or 5%, and we define statistical significance as p ≤ 0.5」——**p ≤ 0.5 与 p = 0.05 的语境矛盾，应为 p ≤ 0.05**。紧接着原文解释「重复多次实验，95% 的时候 A 优于 B、5% 的时候 B 优于 A」也**不是 p 值的正确定义**：p 值是零假设成立时观察到当前或更极端结果的概率，不能据此断言「A 优于 B 的概率为 95%」；作者想表达的只是「统计显著仍可能出错、重跑可能换选另一个模型」，这一结论成立但论证不成立。

> [!tip] 延伸阅读（p304）
> Ron Kohavi, *Trustworthy Online Controlled Experiments (A Practical Guide to A/B Testing)*；Michael Barber 的统计学入门（更短）。

#### Canary Release（p305）

**[[金丝雀发布]]**：先向小部分用户缓慢放量以降低引入新版本的风险（Sato, MartinFowler.com 2014）。ML 场景四步：① 候选模型与现有模型并行部署，候选称 **canary**；② 一部分流量路由给候选；③ 表现满意则加大流量，不满意则 **abort canary** 并把全部流量切回现有模型；④ 当 canary 承接全部流量（完成替换）或被中止时结束。判断依据是关注的核心指标相对现有模型是否显著退化。

与 A/B 的关系：设置相似，可用来实现 A/B 测试；但**金丝雀分析不必做 A/B 测试**——不要求随机分流，例如先推送到「不那么关键的市场」再全域上线。Netflix 与 Google 有关于自动化 canary analysis 的联合博客。

#### Interleaving Experiments（p305）

**[[交错实验]]** 解决推荐/排序场景的评估效率：A/B 测试把用户分成两组，每人只看 A 或 B 的 10 条推荐；交错实验则把**两个模型的推荐混合展示给同一用户**，看用户点击了谁的结果。由 Thorsten Joachims 于 2002 年为搜索排序提出；Netflix 实验发现它「reliably identifies the best algorithms with considerably smaller sample size compared to traditional A/B testing」（Parks et al. 2017）。

> [!info] 建议复习原书图表：第 306 页（书页 286） - Figure 9-6
> 核心结论：A/B 测的是组间核心业务指标（留存、播放量），交错实验测的是同一用户直接在两算法间的偏好，因此所需样本量小得多。语料仅含图注，无图像（改编自 Parks et al.）。

> [!warning] 偏好 ≠ 核心指标（p306）
> 交错实验由用户偏好裁决，但**无法保证用户偏好会带来更好的核心指标**（如留存、观看时长），因此不能完全取代 A/B 测试。

位置偏差是关键有效性前提：顶部推荐天然更易被点击，故必须保证**在任意位置上，该推荐来自 A 或 B 的概率相等**。**[[团队草稿交错]]（team-draft interleaving）** 模仿体育选秀：每个位置以相等概率随机选 A 或 B，由被选中的模型挑出「尚未被选走」的最高分推荐（Chapelle et al. 2012；Figure 9-7）。

> [!info] 建议复习原书图表：第 307 页（书页 287） - Figure 9-7
> 核心结论：team-draft 通过随机选队 + 轮流挑走未被选中的最佳推荐，在保持位置公平的同时混合两个排序器的结果。语料仅含图注，无图像（来源 Parks et al.）。

#### Bandits（p307）

**[[多臂老虎机]]** 源于赌博：赌场多台老虎机（one-armed bandit）赔付不同，需在**利用（exploitation，选历史上赔付最高的）**与**探索（exploration，试其他可能更高的）**之间平衡，同时最大化总收益。

| 维度（p308） | A/B testing | Bandits |
|---|---|---|
| 状态性 | **stateless**：不需知道各模型当前表现即可路由，甚至可用于 batch prediction | **stateful**：每次路由前需计算所有模型当前表现 |
| 数据效率 | 需较大样本达到置信水平 | 更高，常接近最优；更快把流量导向较好模型，降低机会成本 |
| 实现难度 | 低，工业界标准 | 高，需维护各模型 payoff，主要见于少数大厂（LinkedIn、Netflix、Facebook、Dropbox、Zillow、Stitch Fix） |

硬数据（p308）：Google 的 Greg Rafferty 实验中，A/B 测试需 **>630,000 样本**才能得到 95% 置信区间，而简单的 Thompson Sampling 用 **<12,000 样本**即判断出一个模型比另一个好 **5%**（理论见 Sutton & Barto *Reinforcement Learning* 第 2 章）。

Bandits 的三个前提（p308）：① 模型必须能做**在线预测**；② 最好有**短反馈回路**（如推荐点击即可推断为好，从而快速更新各模型 payoff）；③ 具备收集反馈、计算并跟踪各模型表现、按当前表现路由请求的机制。

##### Bandit Algorithms（p309）

| 算法 | 机制（p309） |
|---|---|
| **[[ε-贪心]] ε-greedy** | 原文例：90% 的时间路由给当前最佳模型，其余 10% 路由给随机模型（原文写作「say 90% of the time or ε = 0.9」） |
| **[[汤普森采样]] Thompson Sampling** | 按「该模型在现有知识下为最优」的概率选择模型，即选它优于其余所有模型的概率最大（Thompson 1933） |
| **[[UCB 上置信界]]** | 选上置信界最高的 arm，体现「不确定性下的乐观（optimism in the face of uncertainty）」，给不确定的项加「不确定性奖励 / 探索奖励」（Auer 2002） |

> [!warning] ε 的记号与原文不一致（p309）
> 原文把「90% 利用、10% 探索」记作 `ε = 0.9`，而标准的 ε-greedy 用 $\varepsilon$ 表示**探索概率**，此例应为 $\varepsilon = 0.1$（或以 $1-\varepsilon = 0.9$ 表示利用比例）。复习时记住「90% 给当前最佳、10% 随机」这一行为，勿照抄 ε=0.9 的定义。

##### Contextual bandits as an exploration strategy（p309–p310）

> [!warning] 术语歧义（p309）
> 有人把「用于模型评估的 bandits」也叫 contextual bandits。本书约定：*bandits* 指模型评估（估各模型的 payout = 预测准确率），***[[上下文老虎机]]*** 指确定**每个动作（展示的物品/广告）**的 payout（被点击概率）的探索策略。

1,000 个可推荐物品构成 **1,000-arm bandit**，每次只能展示 top 10，只有展示的 10 个能收到点击反馈，其余 990 个没有反馈，称 **partial feedback / bandit feedback**，可视为「带 bandit feedback 的分类问题」。若物品得 0 分，无法区分「从未展示」与「展示过但没点击」；若只展示历史高分物品，就会一直推热门、新物品永远 0 分。上下文老虎机平衡「展示用户可能喜欢的」与「展示需要反馈的」，即探索–利用权衡，又称 **one-shot reinforcement learning**（动作后立刻获得反馈，无需像 RL 那样连续多步才见 reward；Li et al. 2010；Twitter、Google 报告；Twitter 的 *Deep Bayesian Bandits*, Guo et al. 2020）。它比模型 bandits 更难实现，因为探索策略依赖模型架构（决策树 vs 神经网络），跨场景通用性差。

###### 谁来跑测试（p310–p311）

好的评估流水线不仅关乎「跑哪些测试」，还关乎「**由谁来跑**」。常见现状是数据科学家既开发模型又评估模型：① 带有偏见——他们掌握普通用户没有的模型上下文，使用方式不同于真实用户；② ad hoc 导致结果不稳定——不同数据科学家用不同测试集可能得出相反结论。解决办法：团队明确定义评估流水线（测试项、执行顺序、晋级阈值），每次模型更新自动触发，结果上报与复核，仿照传统软件的 **[[CI/CD]]** 流程。

#### Summary（p311）

- 四阶段演进：手工从零重训 → 自动化（无状态）重训 → 自动化有状态训练 → 按触发条件自动更新的持续学习；终极形态是边缘设备本地持续学习。
- 「多久更新一次」靠量化[[数据新鲜度]]价值 + 权衡[[模型迭代]]与[[数据迭代]]的资源投入，而非拍脑袋。
- 与第 7 章在线预测一样，持续学习需要成熟流式基础设施：训练可用批处理，但**在线评估需要流式**；相关方案已包括 Spark Streaming、Snowflake Streaming、Materialize、Decodable、Vectorize 等，三年前「流式又难又贵」的判断已过时。
- 持续学习是 ML 特有问题，但解法主要是**基础设施问题**，需要数据科学/ML 团队与平台团队协作。

> [!warning] 第 9 章 Summary 的措辞笔误（p311）
> 原文写四阶段是「from the manual, training from scratch stage to automated, **stateless** continual learning」，与前文四个阶段（Stage 2 才是 automated stateless retraining，Stage 3 为 automated stateful，Stage 4 为 continual learning）不符；结尾应为 automated **stateful** training / continual learning，属原文笔误。

#### 复习检查清单（p311）

> [!tip] 合上书自测：第 9 章
> 以下 15 题能完整答出，才算掌握本章。

- [ ] 1. 为什么极少公司逐样本在线更新模型？micro-batch（512/1024）与 champion/challenger 机制分别解决什么问题？（p284–p285）
- [ ] 2. 无状态重训练与有状态训练的定义、数据/算力/隐私差别是什么？Grubhub 的两组硬数字是多少？（p285–p286）
- [ ] 3. 模型迭代与数据迭代如何区分？为什么 stateful training 目前主要用于数据迭代？model surgery 做了什么？（p287）
- [ ] 4. continual learning、online learning、continuous learning 三词在原文中的差别是什么？（p288）
- [ ] 5. 持续学习的三个主要用例是什么？Alibaba 收购 Data Artisans 的金额与目的、Coveo 的 70% 数据分别说明什么？（p288–p290）
- [ ] 6. 新鲜数据获取、标签计算、Snorkel、流式传输（Kafka/Kinesis）在持续学习中各扮演什么角色？（p290–p292）
- [ ] 7. 评估挑战为何是最大挑战？Microsoft Tay 与支付公司反欺诈两周更新周期分别揭示了什么风险/瓶颈？（p292–p293）
- [ ] 8. 算法挑战为何主要影响矩阵类/树类模型？Hoeffding Tree 与 `StandardScaler.partial_fit` 分别如何应对？（p293–p294）
- [ ] 9. 持续学习四阶段各自的状态、晋级要求是什么？Stage 2 的自动 7 步与三大可行因素是什么？（p294–p298）
- [ ] 10. 什么是 Log and Wait？它与训练服务偏差的关系是什么？为什么 Stage 3 需要自建模型谱系？（p296–p298）
- [ ] 11. Stage 4 的四类触发机制是什么？为何可靠监控与误报控制是晋级前提？（p299）
- [ ] 12. 如何用「数据新鲜度实验」量化重训收益？Facebook 2014 实验的量化结论与 100×/1× 算力对比分别说明什么？（p299–p301）
- [ ] 13. 静态 test split、backtest 与 test in production 的适用边界是什么？（p301–p302）
- [ ] 14. 影子部署、A/B 测试、金丝雀发布的操作步骤、核心前提与代价分别是什么？A/B 测试原文 p 值表述的两处错误是什么？（p302–p305）
- [ ] 15. 交错实验为何需要 team-draft 位置公平？bandits 相对 A/B 的三项前提与 ε-greedy/Thompson Sampling/UCB 的机制分别是什么？（p305–p310）

## 第 10 章 Infrastructure and Tooling for MLOps（p313）

> [!abstract] 本章主线（p313–p350）
> 第 4–6 章讲 ML 系统的逻辑，第 7–9 章讲部署、监控与持续更新，本章补上一直被默认存在的前提：**让这些逻辑得以落地的[[MLOps]]基础设施**。作者的核心判断是「把模型投入生产本质上是基础设施问题」：基础设施搭对了可以自动化流程、减少对专家与工程时间的依赖、加快交付并缩小 bug 面积；搭错了则难用且替换昂贵。全章按四层展开——[[存储和计算层]] → [[开发环境]] → [[资源管理]] → [[ML平台]]，最后讨论[[自建还是采购]]。

> [!warning] 页码体系与图像缺失（全片适用）
> 1. 本笔记括号中的 `pXX` 一律为 **PDF 页码**；原书正文与索引中的交叉引用（如「see page 327」「page 320」）用的是**书内印刷页码 = PDF 页码 − 20**（PDF p313 对应书页 293，PDF p351 对应书页 331，PDF p377 对应书页 357）。例如 p340 正文写「We'll discuss this more in 'Build Versus Buy' on page 327」，实际指 PDF p347。
> 2. 语料中 Figure 10-1～10-10 与 Figure 11-1～11-4 **只保留图注、无实际图像**；下文所有「建议复习原书图表」均据图注与邻文概括核心结论，复习时需回看原书对应页核对图形细节。

基础设施需求由「应用数量 × 应用专精度 × 规模」决定，作者给出三段谱系（p313–p315）：

| 谱系位置 | 典型公司/场景 | 硬件与规模特征 | 基础设施策略 |
|---|---|---|---|
| 一端：临时分析或单一简单用例 | 季度规划中预测明年新用户数；给朋友看的 Android 目标检测 App | 零散分析 / 单模型 | 几乎不投资：Jupyter Notebooks + Python + Pandas；或直接用 TensorFlow Lite |
| 中间：**reasonable scale 的多数公司** | 欺诈检测、价格优化、流失预测、推荐系统等多个常见应用 | **每天 GB～TB 级**（非 PB 级），数据科学团队 **10 到数百名工程师**；20 人初创到 Zillow 量级，但不到 FAAAM 量级 | 受益于正在标准化的**通用 ML 基础设施**（本章重点） |
| 另一端：独特需求 | 自动驾驶（毫秒级响应、近完美准确率，错判可致严重事故）、Google Search | Google Search **63,000 次/秒**；Tesla、Waymo、Google 自建专用基础设施 | 自建高度专用基础设施，部分后来公开（Google 内部云基础设施 → Google Cloud Platform） |

「reasonable scale」的量级对照（p314，脚注 5–6）：2018 年 Uber 每天向数据湖新增**数十 TB**，Zillow 最大数据集每天引入 **2 TB 未压缩数据**；而早在 2014 年 Facebook 每天就产生 **4 PB**。FAAAM = Facebook, Apple, Amazon, Alphabet, Microsoft。

> [!warning] 原文算术不一致（p314）
> 原文称 Google Search「63,000 search queries a second, which translates to 234 million search queries an hour」。但 $63{,}000 \times 3{,}600 = 226{,}800{,}000 \approx 2.268$ 亿次/小时，不是 2.34 亿。记住「每秒 63,000 次」这一原始量级即可，勿引用 234 million 的换算。

> [!info] 建议复习原书图表：第 315 页（书页 295） - Figure 10-1
> 核心结论：基础设施投入随生产规模与需求专精度急剧上升，只有中间「reasonable scale」的大多数公司适合直接采用标准化通用基础设施。语料仅含图注，无图像。

ML 基础设施的四层定义（p315–p316，Figure 10-2）：

| 层 | 职责 | 原文举例 |
|---|---|---|
| [[存储和计算层]] | 存储层收集并存放数据；计算层提供训练模型、计算/生成特征等 ML 工作负载所需算力 | HDD/SSD、Amazon S3、Snowflake；AWS EC2、GCP |
| [[资源管理]] | 调度与编排工作负载，充分利用可用算力 | Airflow、Kubeflow、Metaflow |
| [[ML平台]] | 支撑 ML 应用开发的共享工具 | 模型库、特征库、监控工具；SageMaker、MLflow |
| [[开发环境]] | 写代码、跑实验、与生产环境交互；代码需版本化与测试，实验需跟踪 | IDE、版本控制、CI/CD |

讲解顺序刻意按「对数据科学家的抽象程度由高到低」排列：存储与计算最抽象但最易解释，故先讲；开发环境是天天接触的，故次之；资源管理是争议话题（数据科学家是否该懂这一层仍在争论）；ML 平台最新、组件仍在成熟，故最后讲——它需要前期投入，但做好后能跨业务用例大幅减轻数据科学家负担。即使需求完全相同，公司为各层选择的[[自建还是采购]]组合不同，最终形态也会不同。

> [!info] 建议复习原书图表：第 316 页（书页 296） - Figure 10-2
> 核心结论：四层基础设施自底向上为「存储与计算 → 资源管理 / 开发环境 → ML 平台」，数据与算力是所有 ML 项目的底座。语料仅含图注，无图像。

### Storage and Compute（p317）

存储层最简单形态是 HDD 或 SSD，可集中在单一位置（如全部放 Amazon S3 或 Snowflake），也可分散在多处（作者脚注 8 见过数据同时散落在 Amazon Redshift 与 GCP BigQuery、工程师很痛苦）。过去十年存储层已基本商品化并迁上云，存储便宜到多数公司干脆全量留存数据。

计算层 = 公司可获得的所有算力资源 + 决定资源如何使用的机制；算力上限决定工作负载的**可扩展性**，可视为执行作业的引擎。计算单元（compute unit）既可被切分并发使用，也可聚合执行更大作业：

| 计算单元形态 | 例子 | 生命周期 |
|---|---|---|
| 线程 / CPU 核 / GPU 核 | 一个 CPU 核支持两个并发线程；AWS `m5.xlarge` 2 核 × 2 线程 = **4 vCPU**（脚注 14） | 实例常驻 |
| 短寿命作业单元 | AWS Step Function、GCP Cloud Run | 作业结束后销毁 |
| 常驻「实例」（instance） | 虚拟机 | 不绑定单个作业 |
| 以「job」为单位 | Spark、Ray | 引擎抽象掉核的概念 |
| 以「pod」为单位 | Kubernetes：pod 是容器的包装，是最小可部署单元 | 同一 pod 内容器**不能独立启停** |

执行一个作业必须先把数据加载进计算单元的内存，再执行加、乘、除、卷积等操作；若内存不足以加载数组，除非有 out-of-memory 算法否则作业无法完成。因此计算单元主要由两个指标刻画：**内存容量**与**运算速度**。

- 内存：用 GB 衡量；写作本书时一个典型 ML 工作负载需 **4–8 GB 内存，16 GB 足以应付大多数 ML 工作负载**（脚注 10）。有些云商还强调「高带宽内存」或 I/O 带宽，因为数据进出内存的速度同样关键。
- 运算速度：常用 **FLOPS**（floating point operations per second），硬件商宣传 GPU/TPU/IPU 的 teraFLOPS（$10^{12}$ FLOPS）。但该指标有争议：① 各厂商对「一次操作」计数口径不同（融合操作算 1 次还是 2 次，见脚注 11 的 operation fusion）；② 峰值 FLOPS 不等于实际速度，比值称为 **utilization（利用率）**，如实例能力 1 million FLOPs 而作业实跑 0.3 million FLOPS 即 **30% 利用率**，100% 几乎不可达，50% 是好是坏取决于硬件与应用；利用率还受 I/O 带宽制约。
- 实操评估：与其纠结 FLOPS，不如测**常见工作负载的实际耗时**。业界标准 **MLPerf** 用「在 ImageNet 上训练 ResNet-50」「用 BERT-large 在 SQuAD 上生成预测」等基准衡量硬件。日常选型常直接看核数与内存（如 4 CPU 核 + 8 GB 内存）；注意 AWS 的 **vCPU 实际约等于半个物理核**（脚注 14）。

> [!warning] 原文交叉引用矛盾（p317）
> 正文写「We've covered the data layer intensively in **Chapter 3**」，但同页脚注 9 写「We only discuss data storage here since we've discussed data systems in **Chapter 2**」。同一页对「数据层已在哪章详述」给出第 2 章与第 3 章两种说法，复习时按索引核对，勿据此断言数据章节编号。

> [!info] 建议复习原书图表：第 319 页（书页 299） - Figure 10-3
> 核心结论：截至 2022 年 2 月 AWS 与 GCP 提供的 GPU/TPU 实例在核数、内存、加速器上差异巨大，选型应落到「核数 + 内存 + 实测工作负载耗时」而非纸面 FLOPS。语料仅含图注，无图像（来源：AWS 与 GCP 官网截图）。

#### Public Cloud Versus Private Data Centers（p320）

计算层与存储层一样已高度商品化：租 AWS/Azure 等云商按用量付费，而不必自建数据中心。云的核心价值是**弹性**，尤其适配 ML 开发期「实验爆发、生产期平稳」的 bursty 工作负载：

> 若一年中只有 1 天需要 1,000 CPU 核、其余 364 天只需 10 核：自建数据中心必须** upfront 为 1,000 核付钱**，云则只为那 1 天付 1,000 核、其余时间付 10 核；且多数云商支持自动扩缩实例，省去运维开销。

但**云是弹性的，不是魔法**：算力并非无限，云商对同时可用资源设配额（quota），部分可申请提高。例如写作时 AWS EC2 最大实例为 **X1e：128 vCPUs、近 4 TB 内存，价格 $26.688/小时**（脚注 15）；资源多也不等于好用，尤其为省钱使用 **spot instances**（无人使用时才可用、较 on-demand 打折，脚注 16）时。

市场趋势（Synergy Research Group，脚注 17，Figure 10-4）：**2020 年企业云基础设施服务支出增长 35%，达到近 $130B；企业数据中心支出下降 6%，跌破 $90B**。

> [!info] 建议复习原书图表：第 321 页（书页 301） - Figure 10-4
> 核心结论：2020 年企业支出发生结构性交叉——云基础设施 +35% 逼近 $130B，自建数据中心 −6% 跌破 $90B，说明早期「上云」几乎是默认最优解。语料仅含图注，无图像（改编自 Synergy Research Group 图）。

然而公司变大后云的性价比会反转，出现 **[[云回流]]（cloud repatriation）**：

| 证据 | 具体数字 | 来源（p321） |
|---|---|---|
| a16z 对上市软件公司披露支出的分析 | 云支出约占这些公司 **cost of revenue 的 50%** | Sarah Wang & Martin Casado, *The Cost of Cloud, a Trillion Dollar Paradox* |
| a16z 对 50 家头部上市软件公司的估算 | 相较自建基础设施，云对利润率的拖累造成约 **$100B 市值损失** | 同上 |
| Dropbox 2018 年 S-1 | IPO 前两年通过基础设施优化节省 **$75M**，其中很大一部分是把工作负载从公有云搬回自建数据中心 | Dropbox S-1 |

> [!warning] 上云容易、下云难（p321–p322）
> 云回流需要**非平凡的前期资本投入与工程投入**；因此越来越多公司走**混合（hybrid）路线**：大部分工作负载留在云上，同时逐步增加自建数据中心投资。别把「云更贵」直接等同于「应立即全部搬回」。

**[[多云策略]]（multicloud）**（p322，脚注 20–21）：把工作负载分散到多个云商以避免 **vendor lock-in**、选用各家中最好/最划算的技术。Gartner 2019 研究显示 **81% 的组织使用两个及以上公有云**；作者见过的常见 ML 模式是**在 GCP 或 Azure 上训练、在 AWS 上部署**。但多云往往**不是主动选择**：评审人 Josh Wills 说「Nobody in their right mind intends to use multicloud」，跨云搬数据与编排工作负载极难；现实动因常是组织内各部门各自决策、并购后被收购团队云不同尚未迁移，或战略投资驱动（Microsoft、Google 投资初创公司后，原本在 AWS 上的团队迁往 Azure/GCP）。

### Development Environment（p322）

开发环境是 ML 工程师写代码、跑实验、与生产环境交互（部署 champion 模型、评估 challenger 模型）的地方，由三部分组成：**IDE、版本化、CI/CD**。作者引用 Ville Tuulos《Effective Data Science Infrastructure》(Manning, 2022) 的观察：不少公司生产基础设施调得很好，却用 ad hoc 方式解决「代码怎么写、怎么调试、怎么测试」；并给出强烈建议——**「如果只来得及把一件基础设施做好，就做数据科学家的开发环境」**，因为工程师每天都在里面工作，开发环境的改进会直接转化为工程生产率的提升。

> [!tip] 复习定位（p322–p323）
> 开发环境是四层里**投入产出比最高、最容易被低估**的一层。记住「标准化 + 上云 + 容器化」这条主线：先统一包与 Python 版本，再统一机器类型，最后用 Dockerfile 把环境带进生产。

#### Dev Environment Setup（p323）

版本化工具现状是 ad hoc 拼装，ML 项目因**可变更对象极多**（代码、超参数、数据本身）且需复现历史运行，版本化比普通软件更重要：

| 对象 | 原文工具 |
|---|---|
| 代码 | Git |
| 数据 | DVC |
| 开发期实验跟踪 | Weights & Biases、Comet.ml |
| 部署期模型产物跟踪 | MLflow |
| 试图统一版本与跟踪全部 ML 工作流 | Claypot AI（正在做的平台） |

CI/CD 测试套件在推送到 staging 或 production 前验证代码，编排工具如 **GitHub Actions、CircleCI**（属软件工程范畴，本书不展开）。本节聚焦 IDE。

- 原生 IDE：VS Code、Vim；浏览器 IDE：AWS Cloud9。
- Notebook：**Jupyter Notebooks、Google Colab**（写作时 Colab 甚至提供免费 GPU，脚注 23）。Notebook 不只是写代码，还能嵌入图像、图表、表格等任意产物，适合 EDA 与分析训练结果；它**有状态（stateful）**，运行后可保留内存状态——若程序在第 4 步失败，只需重跑第 4 步，不必重载大数据集从步 1 跑到步 4。

> [!warning] Notebook 状态的双刃剑（p324–p325）
> 普通脚本必须按 1→2→3→4 顺序执行，Notebook 却可以按 2、3、4 甚至 4、3、2 乱序执行 cell，导致**可复现性极差**，除非附上 cell 执行顺序说明（原文以 Chris Albon 的玩笑图 Figure 10-6 调侃此事）。

> [!info] 建议复习原书图表：第 324 页（书页 304） - Figure 10-5
> 核心结论：Notebook 的 stateful 特性让失败时只需重跑失败 cell（如 step 4），避免重复加载大数据集，这是它在探索期不可替代的原因。语料仅含图注，无图像。

> [!info] 建议复习原书图表：第 325 页（书页 305） - Figure 10-6
> 核心结论：cell 可乱序执行意味着「同样的 Notebook 文件 ≠ 同样的结果」，是 Notebook 可复现性的核心风险。语料仅含图注，无图像（引用 Chris Albon 的玩笑）。

Netflix 2018 年文章《Beyond Interactive: Notebook Innovation at Netflix》列出让 Notebook 更强的基建工具：**Papermill**（用不同参数集派生多个 Notebook 并发跑实验，并汇总指标）与 **Commuter**（组织内查看、检索、分享 Notebook 的 hub）；另有 **nbdev**（Jupyter 之上的库，鼓励把文档与测试写在同处）。

#### Standardizing Dev Environments（p326）

作者用创业公司的三次踩坑说明「标准化」为何分三步递进（p326–p328）：

| 阶段 | 做法 | 触发事故 | 标准化对策 |
|---|---|---|---|
| 1. 各人本机 + bash 脚本建 conda 虚拟环境 + `requirements.txt` | 有时只写 `torch` 不写版本 `torch==1.10.0+cpu` | PR 在 A 电脑跑通、B 电脑跑不通，源于同包不同版本 | **包名 + 精确版本号**一并写入 `requirements.txt` |
| 2. 锁定包版本后 | 包列表完全一致 | 偶发 bug 复现不了：同事跑 20 次仍无；最终定位是 **Python ≤3.8 才有的并发问题**，作者用 3.8、同事用 3.9 | 全员统一 **Python 版本** |
| 3. 统一 Python 与包后 | 按 setup 步骤重装 | 同事换 **M1 MacBook**，当时 Docker 等工具在 M1 上有兼容问题，折腾一天 | 迁到**云开发环境**：不仅统一包与工具，还统一机器类型 |

云开发环境选型（p327）：可配云 IDE（AWS Cloud9 **无内置 Notebook**；Amazon SageMaker Studio **自带 hosted JupyterLab**，写作时后者更常用），但多数用云 IDE 的工程师会自己在云实例上装 Vim 等惯用 IDE；更流行的方案是**云环境 + 本地 IDE**，如本地 VS Code 通过 **SSH** 连云端。IDE 标准化常遭抵触（Vim vs Emacs 的 editor war，脚注 26），折中是推荐 VS Code（易与云实例集成）；作者公司选 **GitHub Codespaces**，AWS EC2 / GCP 实例 SSH 亦可。

成本顾虑与实际收益（p327–p328）：GitHub Codespaces **闲置 30 分钟自动关机**；AWS 4 vCPU + 8 GB 实例约 **$0.1/小时，全天候不关机约 $73/月**——工程时间更贵，每月省几小时就值。其余收益：① IT 支持只需维护一种云实例而非 1,000 台各异的本地机；② 远程工作可从任意电脑 SSH 进入；③ 安全（笔记本被盗只需吊销该设备对云实例的访问）；④ **对在云上做生产的公司，开发环境上云能缩小 dev–prod gap**（作者认为这是最大收益）；⑤ 有些场景数据不可下载到本地，只能通过有 S3 权限的云端 Notebook（SageMaker Studio）访问，属于「不得不」上云。代价：初期投入与**云卫生教育**（安全连接、合规、避免浪费），以及部分公司因合规禁止代码/数据上云而无法采用。

#### From Dev to Prod: Containers（p328）

开发期通常固定单台或少数实例、负载平稳（不会从 1,000 请求/小时突然跳到 100 万）；生产期服务分布多台实例且随流量动态伸缩（名人发推可致流量 **10×** 暴涨），云商已负责 autoscaling，但**新实例的依赖安装**仍须解决：动态分配实例意味着环境本质上是**无状态（stateless）**的，必须按预定义指令重建环境。

**[[容器化]]**（以 Docker 最流行）用 **Dockerfile** 逐条写明重建环境的指令（装包、下载预训练模型、设环境变量、进目录），使任意硬件都能运行代码。三个核心概念：**Dockerfile = 配方**，执行其全部指令得到 **Docker image = 模具**，运行 image 得到一个 **Docker container = 由模具产出的运行实例**（一个 image 可起多个 container）。

- 可从零构建，也可基于现有 image：如 NVIDIA 提供含 TensorFlow 及 GPU 优化库的 image，在其上加应用依赖。
- **container registry** 用于共享/查找镜像：Docker Hub、AWS ECR (Elastic Container Registry)。

原文 Dockerfile 示例（p329，作者声明仅示意 Dockerfile 工作原理，**可能不可直接执行**）：

```dockerfile
FROM pytorch/pytorch:latest
RUN git clone https://github.com/NVIDIA/apex
RUN cd apex && \
    python3 setup.py install && \
    pip install -v --no-cache-dir --global-option="--cpp_ext" \
    --global-option="--cuda_ext" ./
WORKDIR /fancy-nlp-project
RUN git clone https://github.com/huggingface/transformers.git && \
    cd transformers && \
    python3 -m pip install --no-cache-dir.
```

> [!warning] 原文 Dockerfile 笔误（p329）
> 末行 `python3 -m pip install --no-cache-dir.` 中 `--no-cache-dir` 与 `.` 之间**缺少空格**，应写作 `pip install --no-cache-dir .`，否则会把参数解析成 `--no-cache-dir.`；原文亦已提醒该示例不一定可执行。

为什么常常**不止一个容器**（p330）：

1. **资源画像不同**：特征化代码快但吃内存，训练代码慢但内存需求小；若塞进同一高内存 GPU 实例会很贵，不如特征化跑 CPU 容器、训练跑 GPU 容器。
2. **依赖冲突**：特征化要 NumPy 0.8、模型要 NumPy 1.0。
3. **规模化管理**：100 个微服务 = 100 个并发容器，手工构建/运行/分配/停止不可行。

**[[容器编排]]**工具：Docker Compose 是单主机轻量编排器；容器跨主机时改用 **Kubernetes (K8s)**——为容器建通信网络与共享资源，按算力/内存需求扩缩容器并维持高可用。K8s 自 2014 年问世后迅速成为生产标配，但对数据科学家不友好，业界一直在讨论如何把数据科学工作负载从 K8s 上挪开（脚注 27 引 Chip Huyen、Neil Conway & David Hershey 的争论）。

### Resource Management（p331）

前云时代算力与存储有限，资源管理关注「**如何最大化有限资源利用率**」，为一个应用加资源意味着挤压其他应用，需要复杂逻辑与工程时间。云时代资源弹性充足，关注点转向「**如何成本有效地使用资源**」：加资源不必挤占他人，只要新增成本能被额外收入或节省的工程时间摊平即可；在多数地区**工程师时间比算力时间更值钱**，因此「多堆算力」常优于「多花工程时间重新设计」，自动化调度即使资源利用率低于手工排程也往往划算。

#### Cron, Schedulers, and Orchestrators（p331）

ML 工作负载的两个关键特征决定资源管理方式：**重复性（repetitiveness）**与**依赖性（dependencies）**。例如每周训练一次模型、每 4 小时生成一批预测。

| 工具层级 | 能做什么 | 不能做/定位 | 代表 |
|---|---|---|---|
| **cron** | 在预定时间跑脚本，报告成功/失败 | **完全不管作业间依赖**：能让 A 在 B 后跑，但做不到「A 成功则跑 B、A 失败则跑 C」 | cron |
| **[[调度器]]（scheduler）** | 「带依赖的 cron」：输入工作流 DAG，按依赖排程；支持事件触发、失败重试次数；用队列跟踪作业、排优先级、匹配资源（如找 8 GB 内存 + 2 CPU 的实例并等其空闲）；优化资源利用率 | 处理 job 级抽象：DAG、优先队列、用户配额；单点故障会使所有相关工作流中断 | Slurm、Google Borg |
| **[[编排器]]（orchestrator）** | 处理更底层抽象：机器、实例、集群、服务分组、复制；作业多于实例池时自动 **provision** 更多机器；常用于常驻服务 | 回答「**从哪里拿这些资源**」，而非「何时跑作业」 | Kubernetes、HashiCorp Nomad、EKS、GKE |

典型 ML 工作流 5 步（p332）：① 从数据仓库拉取上周数据 → ② 抽取特征 → ③ 在特征上训练模型 A 与 B → ④ 在测试集上比较 A 与 B → ⑤ A 更好则部署 A，否则部署 B。第 5 步是 **conditional dependency（条件依赖）**：动作取决于前一步的**结果**。执行顺序与依赖用 **[[DAG]]（directed acyclic graph，有向无环图）**表达——必须「有向」才能表达依赖，必须「无环」否则作业永不终止。多数工作流管理工具要求以 DAG 形式定义工作流。

Slurm 作业提交示例（p333，原文用于说明「作业名、执行时间/时长、内存与 CPU 配额」）：

```bash
#!/bin/bash
#SBATCH -J JobName
#SBATCH --time=11:00:00       # When to start the job
#SBATCH --mem-per-cpu=4096   # Memory, in MB, to be allocated per CPU
#SBATCH --cpus-per-task=4          # Number of cores per task
```

> [!warning] Slurm 示例注释错误（p333）
> 原文把 `--time=11:00:00` 注释为 `# When to start the job`，正文也说「the time when the job needs to be executed」。但在 Slurm 中 `--time` 是**作业最长运行时限（wall-clock limit）**，不是开始时间。复习时按「运行时限」理解，勿照抄注释。

用户申报的资源常常不准（如申报 4 GB，实际峰值 4 GB 而平时只用 1–2 GB），高级调度器如 **Google Borg** 会**估算作业真实需求并回收闲置资源**给其他作业（脚注 28，EuroSys '15）。设计通用调度器极难：要管理任意规模的并发机器与工作流，且调度器宕机则所有依赖它的工作流全部中断。

调度器与编排器边界并不绝对，且调度器常跑在编排器之上：Slurm、Borg 带部分编排能力；HashiCorp Nomad、K8s 带部分调度能力；也可组合如 **Spark job scheduler on Kubernetes**、**AWS Batch scheduler on EKS**；Nomad 及数据科学专用工具 Airflow、Argo、Prefect、Dagster 各自带调度器。

> [!info] 建议复习原书图表：第 332 页（书页 312） - Figure 10-7
> 核心结论：一个含「训练 A/B → 测试集比较 → 条件部署」的 ML 工作流本质上是 DAG，有向表达依赖、无环保证终止，是几乎所有工作流管理工具的输入模型。语料仅含图注，无图像。

#### Data Science Workflow Management（p334）

[[工作流管理]]工具（Airflow、Argo、Prefect、Kubeflow、Metaflow 等）把工作流定义为 DAG，可用 **Python 代码或 YAML 配置**描述，每个步骤称为一个 **task**；几乎所有工具自带调度器，因此可视为「面向整个工作流而非单个 job 的调度器」，底层再与编排器配合分配资源（Figure 10-8）。作者比较五个最常见工具并指出各自设计取舍：

> [!info] 建议复习原书图表：第 335 页（书页 315） - Figure 10-8
> 核心结论：定义好工作流 DAG 后，其 task 由内置调度器排程、再由编排器分配算力执行——工作流管理工具位于调度器与编排器之上。语料仅含图注，无图像。

| 工具 | 定义方式 | 关键优势 | 关键缺陷（p336–p339） |
|---|---|---|---|
| **Airflow**（Airbnb 2014 发布） | Python，「configuration as code」 | 最早的工作流编排器之一，operator 库庞大，易对接各云商/数据库/存储 | 三大缺陷（Uber Engineering 博客详述）：① **单体化**，整个工作流打进一个容器（虽可用 `DockerOperator` 但不易）；② **DAG 不支持参数化**，跑同一模型不同学习率要建多个工作流；③ **DAG 是静态的**，无法在运行时按数据库记录数动态生成 step |
| **Prefect**（CEO Jeremiah Lowin 为 Airflow 核心贡献者） | Python，「configuration as code」 | **参数化 + 动态 DAG**，相对 Airflow 大幅改进 | 容器化步骤仍非一等公民：可每步跑容器，但要自己处理 Dockerfile 与向 Prefect 注册 docker |
| **Argo** | YAML | **每一步都在独立容器运行**，可在同一文件定义步骤及其依赖/需求 | YAML 繁琐凌乱；**只能跑在 K8s 集群**（通常只有生产环境有），本地测试得用 minikube 模拟，很麻烦 |
| **Kubeflow**（Pipelines 构建在 Argo 之上） | Python + Dockerfile + YAML | 目标是在 dev 与 prod 都能跑，抽象掉 Airflow/Argo 的基础设施样板代码；全参数化、动态；可直连本地 notebook 用生产算力 | 仍须写 Dockerfile 与 YAML 描述每组件规格再用 Python 拼接，作者吐槽「用让你写 Kubeflow 样板代码的方式来抽象别人的样板代码」；且须配合 K8s |
| **Metaflow** | 纯 Python 装饰器 | `@conda` 声明每步库/内存/算力依赖并自动建容器，省掉 Dockerfile 与 YAML；同一 notebook/script 无缝在 dev 与 prod 运行，可逐步指定不同执行环境（本地 vs `@batch`） | 自身调度能力有限，仍打算配合真正的调度器与编排器（AWS Batch 或 K8s） |

Airflow 示例（p335–p336，摘自其 GitHub 仓库）：

```python
from datetime import datetime, timedelta
from airflow import DAG
from airflow.operators.bash import BashOperator
from airflow.providers.docker.operators.docker import DockerOperator
  
dag = DAG(
    'docker_sample',
    default_args={'retries': 1},
    schedule_interval=timedelta(minutes=10),
    start_date=datetime(2021, 1, 1),
    catchup=False,
)
  
t1 = BashOperator(task_id='print_date', bash_command='date', dag=dag)
t2 = BashOperator(task_id='sleep', bash_command='sleep 5', retries=3, dag=dag)
t3 = DockerOperator(
    docker_url='tcp://localhost:2375',  # Set your docker URL
    command='/bin/sleep 30',
    image='centos:latest',
    network_mode='bridge',
    task_id='docker_op_tester',
    dag=dag,
)
  
t4 = BashOperator(
    task_id='print_hello', 
    bash_command='echo "hello world!!!"', 
    dag=dag
)
  
t1 >> t2
t1 >> t3
t3 >> t4   
```

Argo coinflip YAML 示例（p337，摘自 Argo GitHub 仓库；注意 `when` 条件如何表达 conditional dependency，且每步 template 自带 `image`）：

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: coinflip-
  annotations:
    workflows.argoproj.io/description: |
      This is an example of coin flip defined as a sequence of conditional steps.
      You can also run it in Python: 
      https://couler-proj.github.io/couler/examples/#coin-flip
spec:
  entrypoint: coinflip
  templates:
  - name: coinflip
    steps:
    - - name: flip-coin
        template: flip-coin
    - - name: heads
        template: heads
        when: "{{steps.flip-coin.outputs.result}} == heads"
      - name: tails
        template: tails
        when: "{{steps.flip-coin.outputs.result}} == tails"
    
    - name: flip-coin
      script:
        image: python:alpine3.6
        command: [python]
        source: |
          import random
          result = "heads" if random.randint(0,1) == 0 else "tails"
          print(result)
    - name: heads
      container:
        image: alpine:3.6
        command: [sh, -c]
        args: ["echo \"it was heads\""]
    
    - name: tails
      container:
        image: alpine:3.6
        command: [sh, -c]
        args: ["echo \"it was tails\""]
```

Metaflow 推荐系统 sketch（p338–p339）：同一流程让 `fitA` 用 `numpy 1.13.0` 在本地跑、`fitB` 用 `numpy 0.9.8` + `@batch(gpu=2, memory=16000)` 在 AWS 上跑，最后 ensemble：

```python
# Example: sketch of a recommender system that uses an ensemble of two models. 
# Model A will be run on your local machine and model B will be run on AWS.
class RecSysFlow(FlowSpec):
    @step
    def start(self):
        self.data = load_data()
        self.next(self.fitA, self.fitB)
    
    # fitA requires a different version of NumPy compared to fitB
    @conda(libraries={"scikit-learn":"0.21.1", "numpy":"1.13.0"})
    @step
    def fitA(self):
        self.model = fit(self.data, model="A")
        self.next(self.ensemble)
    
    @conda(libraries={"numpy":"0.9.8"})
    # Requires 2 GPU of 16GB memory
    @batch(gpu=2, memory=16000)
    @step
    def fitB(self):
        self.model = fit(self.data, model="B")
        self.next(self.ensemble)
    
    @step
    def ensemble(self, inputs):
        self.outputs = (
                   (inputs.fitA.model.predict(self.data) +   
                    inputs.fitB.model.predict(self.data)) / 2
                   for input in inputs
        )
        self.next(self.end)
    def end(self):
        print(self.outputs)
```

> [!warning] 原文 Metaflow 示例的可疑写法（p339）
> `ensemble` 中的 `self.outputs` 被赋为一个**未消费的生成器表达式**，且循环 `for input in inputs` 的循环变量完全没用上，内部却硬编码引用 `inputs.fitA` / `inputs.fitB`。这是原文标注的 "sketch"，理解「`@conda` 管依赖、`@batch` 管环境、不同 step 可在不同机器执行」即可，不要直接照抄这段代码。

### ML Platform（p339）

[[ML平台]]的起源故事（p339）：某大型流媒体公司 ML 平台经理最初做推荐系统，为部署推荐系统不得不自建特征管理、模型管理、监控等工具；2020 年前后公司意识到这些工具可被其他 ML 应用复用，遂成立独立 ML platform team，由工具最成熟的推荐团队贡献代码与人员。这代表 2020 年初起的趋势：**从「每个应用一套工具」走向「跨应用共享一套工具」**。作者聚焦最常见的三类组件（监控已在第 8 章讨论，此处跳过）：[[模型部署]]、[[模型存储]]、[[特征存储]]。

选型两个通用维度（p340）：

| 维度 | 要点 |
|---|---|
| 是否兼容你的云或自建数据中心 | 工具通常只对接少数云商；没人愿意为了一个工具再引入一个新云商 |
| 开源自托管 vs 托管服务 | 开源自托管更少数据安全/隐私顾虑，但增加维护工程时间；托管服务会把模型（及部分数据）放到服务商处，可能触犯监管；部分托管服务支持 **VPC（virtual private cloud）**，可把机器部署在自己的云集群中以助合规 |

> [!tip] 与后续章节的关系（p339–p340）
> ML 平台是第 10 章四层中最年轻的一层，组件边界仍在演进；作者明确说「what exactly constitutes an ML platform varies from company to company」，复习时抓住三大组件各自解决的问题，而非死记厂商分类。

#### Model Deployment（p340）

[[模型部署]]是最成熟的平台组件：把模型及其依赖推到生产可访问的位置，并把模型暴露为 endpoint——online prediction 时该 endpoint 触发模型即时生成预测，batch prediction 时该 endpoint 取回**预计算**的预测（第 7 章详述）。

| 类别 | 工具（p340） |
|---|---|
| 各大云商 | AWS **SageMaker**、GCP **Vertex AI**、Azure **Azure ML**、Alibaba **Machine Learning Studio** |
| 创业公司/开源 | **MLflow Models**、**Seldon**、**Cortex**、**Ray Serve** |

选型要点：

1. **同时评估 online 与 batch 的支持度**：小规模 online 通常只需向 endpoint 发 payload 拿预测，但 batch 往往要另建批作业并存储预测结果，明显更棘手（脚注 29）。注意「把多个 online 请求 batch 在一起」≠ batch prediction。许多公司干脆两套独立部署管线，如 **Seldon 做 online、Databricks 做 batch**。
2. **部署前质量验证仍是开放问题**：第 9 章的 [[影子部署]]、[[灰度发布]]（canary release）、[[A/B测试]] 等生产测试技术，选型时要确认部署服务是否容易配合执行。

#### Model Store（p341）

常见误区是把[[模型存储]]等同于「把模型二进制文件传到 S3」。作者用排错场景拆穿它：某组输入上模型性能下降，告警的是 DevOps 工程师，公司有 20 位数据科学家，该找谁？找到本人后，她用本地 notebook 与手头最终模型重放问题输入，**结果与生产不一致**，可能原因至少有四条（p341–p342）：

1. 生产用的模型文件与本地不是同一个（可能传错二进制）；
2. 模型对，但**特征列表**错了（本地推送前未重建代码）；
3. 模型与特征列表都对，但**特征化代码过时**；
4. 模型、特征列表、特征化代码都对，但**数据处理管道**出了问题。

更糟的是原作者可能已离职、休假或不保留 notebook。因此模型库必须追踪与模型关联的**全部 8 类产物**（其中多项与 model card 重叠）：

| # | 产物 | 具体内容（p342–p343） |
|---|---|---|
| 1 | Model definition | 定义模型形状：损失函数、神经网络隐藏层数与每层参数数 |
| 2 | Model parameters | 参数实际取值；与 definition 结合重建可预测模型（部分框架可一起导出） |
| 3 | Featurize and predict functions | 给定预测请求如何抽特征并送入模型，通常包装为 endpoint |
| 4 | Dependencies | Python 版本、Python 包等，通常打进容器 |
| 5 | Data | 训练数据的位置指针或数据名称/版本；用 DVC 时可为生成数据的 DVC commit |
| 6 | Model generation code | 所用框架、训练方式、train/valid/test 切分细节、实验次数、超参搜索范围、最终超参；成熟团队提交到 GitHub/GitLab，许多公司仍不 check in notebook |
| 7 | Experiment artifacts | 开发期产物，如 loss 曲线、测试集性能数字（第 6 章「Experiment Tracking and Versioning」） |
| 8 | Tags | 便于发现与过滤：owner（个人或团队）、task（如 fraud detection） |

> [!warning] 产物散落是现实常态（p343）
> 多数公司只存其中一部分，且散落各处：定义与参数在 S3、依赖容器在 ECS (Elastic Container Service)、数据在 Snowflake、实验产物在 Weights & Biases、特征化/预测函数在 AWS Lambda；靠手工 README 记录位置极易丢失。这正是模型库尚未被解决的理由。

生态现状（p344–p345）：**MLflow** 是不依附大云商的最流行 model store，但 Stack Overflow 上 MLflow 六大热门问题中有 **3 个关于如何存储与访问 artifacts**（Figure 10-9）；因此 **Stitch Fix** 等公司选择自建 model store，其追踪的产物包括序列化模型链接、Python 环境依赖、生成代码的 Git commit、至少标明归属团队的 tags 等（Figure 10-10，Stefan Krawczyk 在 Stanford CS 329S 的幻灯片）。

> [!info] 建议复习原书图表：第 344 页（书页 324） - Figure 10-9
> 核心结论：即使是最流行的 MLflow，其 Stack Overflow 前六大问题中也有 3 个围绕 artifact 存储与访问，说明「模型库」远未解决，是其自建潮的直接动因。语料仅含图注，无图像（Stack Overflow 页面截图）。

> [!info] 建议复习原书图表：第 345 页（书页 325） - Figure 10-10
> 核心结论：Stitch Fix 自建模型库把「序列化模型 + Python 环境 + Git commit + tags」绑定为一条记录，体现了模型库不止存权重、而要存可复现谱系的设计原则。语料仅含图注，无图像（改编自 Stefan Krawczyk 的 CS 329S 幻灯片）。

#### Feature Store（p345）

[[特征存储]]是语义最混乱的术语之一，不同厂商所指差异极大。作者归纳其能解决的**三大核心问题**（p345–p347）：

| 问题 | 内涵 | 代表工具/例子 |
|---|---|---|
| **Feature management（特征管理）** | 多模型共享/发现特征并管理角色与访问权限（敏感财务信息不能全员可见），相当于 **feature catalog** | Lyft 的 **Amundsen**、LinkedIn 的 **DataHub**；2017 年 Uber 跨团队已有约 **10,000 个特征**（Uber Michelangelo 博客）；例：流失预测模型与免费转付费预测模型可共享大量特征 |
| **Feature computation（特征计算，亦称 feature transformation，脚注 32）** | 定义后要真正算出来，如「昨天平均备餐时间」；若计算昂贵则只算一次并缓存复用，此时特征库相当于 **data warehouse** | 与上面可重叠 |
| **Feature consistency（[[特征一致性]]）** | 消除训练/推理双管线偏差：训练用历史数据的 batch features、推理用 streaming features；开发期用 Python 定义、生产为性能改写 Java/C，导致同一特征写两遍、产生 bug 与诡异行为 | 现代特征库的核心卖点是**统一 batch 与 streaming 特征逻辑**，保证训练与推理一致 |

> [!warning] 原文术语与数字核实（p345–p347）
> 1. p345 先称三大问题是「feature management, feature **transformation**, and feature consistency」，紧接的小标题却写「Feature **computation**」；脚注 32 说明「Some people use the term 'feature transformation'」，两者在文中指同一件事。
> 2. 特征库约 **2020 年**才开始起飞；**Feast** 是最流行开源方案但强在 batch、弱在 streaming；**Tecton** 是全托管、承诺兼顾 batch 与 online，但因需深度集成而推广缓慢；SageMaker 与 Databricks 也各有自己的解释。
> 3. 作者 **2022 年 1 月调研 95 家公司**：仅约 **40% 使用特征库**，其中**一半自建**。这说明特征库绝非生产必备的默认件。

不同厂商能力边界不一：有的只管特征定义不算特征、有的两者都做；有的做 **feature validation**（检测特征是否符合预定义 schema）、有的把校验交给监控工具。

### Build Versus Buy（p347）

「把模型上线是基础设施问题」的直接推论是[[自建还是采购]]决定投入规模：**用全托管 Databricks 集群可能只需 1 名工程师；自建自管 Spark Elastic MapReduce 集群可能要多 5 人**（p347）。两个极端：一端把全部 ML 用例外包给端到端 ML 应用供应商，自己只需维护「数据搬给供应商 + 预测搬回用户」的数据迁移基础设施；另一端因敏感数据禁止使用外部托管服务，连数据中心都得自建自维。多数公司落在中间，例如 **AWS EC2 管算力 + Snowflake 管数仓 + 自建特征库与监控面板**。

三个常见判据（p347–p348）：

| 判据 | 具体逻辑 |
|---|---|
| **公司所处阶段** | 起步期尽量用厂商方案快速上线，把有限资源投在产品核心；用例扩大后供应商费用可能变得离谱，自建反而更便宜 |
| **什么被视为公司核心竞争力** | Stitch Fix ML 平台经理 Stefan Krawczyk：「If it's something we want to be really good at, we'll manage that in-house. If not, we'll use a vendor.」零售、银行、制造等非科技行业 ML 基建不是主业，偏向**买**（甚至买 demand forecasting 这类 point solution）；科技公司以技术为护城河、强工程团队偏好掌控栈，偏向**建**，即便用托管服务也要求模块化、可插拔 |
| **可用工具的成熟度** | 想买模型库但没有成熟供应商，只得自建（或在开源方案上自建）。早期大厂因无成熟方案而自建，几年后供应商方案出现却难卖给大厂——无法适配各家定制基建 |

> [!warning] 原文笔误：「model store」写成「feature store」（p348）
> 「The maturity of the available tools」段写：团队决定需要 **model store**、本想找供应商，但没有足够成熟的供应商，「so you have to build your own **feature store**」。按上下文应为 build your own **model store**，属原文笔误。

> [!note] 「自建更便宜」是误区，且有「创新成本」（p349）
> 自建意味着招更多工程师开发与维护，还存在隐性的 **cost of innovation**：定制内部基建与其他系统集成困难，导致未来难以采用新技术。作者转述创业公司创始人的忠告：向大厂销售会陷入 **「integration hell」**（大量时间花在对接定制基建而非做核心功能），因此应优先服务栈更干净的初创公司。Erik Bernhardsson（Better.com 前 CTO）：「one of the most important jobs of a CTO is vendor/product selection」，且随基础设施空间高速增长，其重要性逐年上升（脚注 33）。

### Summary（p349）

1. **把 ML 模型投入生产是基础设施问题**；四层基础设施中，存储与计算已高度商品化，早期上云收益高、规模变大后成本转高，大公司开始考虑[[云回流]]与混合部署。
2. **[[开发环境]]投入产出比最高**：工程师大部分时间在此，标准化（精确包版本 → 统一 Python → 上云统一机器类型）直接提升生产力，再用容器打通 dev–prod。
3. **[[资源管理]]的争议不是要不要做，而是该由谁做**：工具沿 cron → scheduler → orchestrator 演化，ML 工作负载因重复性与依赖（DAG）需要专用[[工作流管理]]工具（Airflow/Argo/Prefect/Kubeflow/Metaflow 各有取舍）。
4. **[[ML平台]]是成熟度渐增的共享层**：聚焦模型部署、模型存储、特征存储三件套；[[自建还是采购]]没有通解，取决于阶段、核心竞争力与工具成熟度，且自建未必更便宜。

#### 复习检查清单（p349）

> [!tip] 合上书自测：第 10 章
> 以下 16 题能完整答出，才算掌握本章。

- [ ] 1. 基础设施需求的三段谱系如何划分？「reasonable scale」的数据量、团队规模与 Uber/Zillow/Facebook 的具体数字是多少？（p313–p314）
- [ ] 2. ML 基础设施四层各管什么？讲解顺序为何按「对数据科学家抽象程度」而非自底向上？（p315–p316）
- [ ] 3. 计算单元的两个核心指标是什么？FLOPS 为何有争议？utilization 的定义与 30% 例子、MLPerf 的两个基准任务分别是什么？（p317–p319）
- [ ] 4. 公有云的弹性优势如何体现在「1,000 核 1 天 vs 10 核其余时间」例子里？AWS EC2 最大实例 X1e 的规格与价格是多少？为什么云「elastic but not magical」？（p320）
- [ ] 5. 云回流的三个硬证据（Synergy 2020、a16z 50% / $100B、Dropbox $75M）分别说明什么？为何多数公司选 hybrid 而非全量迁回？（p320–p322）
- [ ] 6. 多云策略的收益、Gartner 81% 与「GCP/Azure 训练、AWS 部署」模式是什么？为什么 Josh Wills 说没人主动打算用多云？（p322）
- [ ] 7. Ville Tuulos 关于「只做好一件基础设施」的建议是什么？开发环境由哪三部分组成？版本化工具各自对应什么对象？（p322–p323）
- [ ] 8. Notebook 的 stateful 特性带来什么便利与什么可复现性风险？Netflix 的 Papermill、Commuter 与 nbdev 各解决什么问题？（p324–p326）
- [ ] 9. 作者创业公司标准化开发环境的三次踩坑（版本缺失 → Python 3.8 并发 bug → M1 MacBook）各自导出了什么规范？（p326）
- [ ] 10. 云开发环境的成本数字（$0.1/小时、$73/月、30 分钟自动关机）与四大收益是什么？有哪些公司无法采用？（p327–p328）
- [ ] 11. Dockerfile / image / container 三者关系是什么？为什么生产常需多个容器？Docker Compose 与 K8s 的适用边界在哪？（p328–p330）
- [ ] 12. 云时代资源管理目标如何从「最大化利用率」转向「成本有效」？cron、调度器、编排器三者分工与代表工具分别是什么？（p331–p334）
- [ ] 13. 为什么 ML 工作流用 DAG 表示？「条件依赖」对应哪一步？Slurm `--time` 参数的真实含义与原文注释错在哪？（p332–p333）
- [ ] 14. Airflow 的三大缺陷、Prefect 与 Argo 各自针对什么改进？Kubeflow 与 Metaflow 如何让代码横跨 dev/prod，`@conda`、`@batch` 各起什么作用？（p335–p339）
- [ ] 15. 模型库为何不能只是 S3 存二进制？需要追踪的 8 类产物是什么？MLflow 与 Stitch Fix 的案例各说明什么？（p341–p345）
- [ ] 16. 特征库解决的三大问题是什么？Feast/Tecton 的定位与 2022 年 95 家公司调研结论是什么？自建 vs 采购的三个判据与「创新成本」指什么？（p345–p349）

## 第 11 章 The Human Side of Machine Learning（p351）

> [!abstract] 本章主线（p351–p374）
> 前八章偏技术，本章转向「人」：ML 系统由人造、被人用、并作用于社会。三部分依次是——概率性/「大多正确」/高延迟如何改变[[用户体验]]（p351–p354）；多种角色如何组成[[跨职能团队]]、以及[[端到端数据科学家]]之争（p354–p359）；最后也是作者认为全书最重要的主题[[负责任的AI]]（p359–p373），以 Ofqual 自动评分与 Strava 热力图两个真实事故为起点，给出可操作的审计与治理框架。

ML 系统区别于传统软件的三点（p351，脚注 1）：① **概率性而非确定性**——同一输入在不同时间跑同一 ML 系统可能得到不同结果（甚至同一时刻跑两次也可能不同）；② 因此预测**大多正确（mostly correct）**，难点在于**通常不知道哪些输入会正确**；③ 模型可能很大，预测耗时可能意外地长。这三点共同决定了 ML 会以前所未有的方式影响用户体验。

### User Experience（p351）

作者用三个小节对应上述三个差异下的用户体验挑战与对策：预测不一致 → [[一致性-准确率权衡]]；预测大多正确且用户无法判断/修正 → [[人在回路]]多候选呈现；长尾高延迟 → [[平滑降级]]备用系统。

#### Ensuring User Experience Consistency（p352）

用户期待界面稳定（例：MacBook 上 Chrome 的「最小化」按钮在左上角，挪到右边就会困惑甚至恼火），但 ML 预测是概率且不一致的：同一用户今天与明天的预测可能不同。

**Booking.com 2020 年案例**（p352）：订住宿时有约 **200 个筛选项**（含「含早餐」「可带宠物」「无烟房」等），用户很难找到想要的筛选项；Applied ML 团队希望基于当前浏览会话中用过的筛选项自动推荐筛选条件。难点在于若模型每次推荐不同筛选条件，用户会因找不到之前用过的筛选项而困惑。团队的解决办法是**制定显式规则**：规定何时**必须返回相同推荐**（如用户已应用某个筛选项时），何时**可以返回新推荐**（如用户更换目的地时）。这就是 **consistency–accuracy trade-off（[[一致性-准确率权衡]]）**：系统认为最准确的推荐，未必是能给用户一致体验的推荐。

> [!note] 关键设计原则（p352）
> 一致性不是「模型准确率越高越自然」的副产品，而是需要用**产品规则显式约束**的目标；在有既有操作状态的用户流程里，稳定性可优先于单次推荐的精度。

#### Combatting “Mostly Correct” Predictions（p352）

本节反而主张**有时要更少一致性、更多多样性**（p352–p354）：自 2018 年 GPT 及其后继 GPT-2、GPT-3 以来，大语言模型几乎无需任务专属训练数据就能跨任务生成预测（Figure 11-1：把网页需求输入模型，输出建页所需的 React 代码，改编自 Sharif Shameem 的视频截图）。缺点是预测不总正确，且针对特定任务微调成本高。

- **可用的前提**：用户能轻易修正。「大多正确」的回复在客服场景很有用——人工坐席快速编辑即可，比从零写回复快。
- **失效的条件**：用户不知道如何修正或根本无力修正。生成 React 代码时，React 工程师能快速改好，但被这类应用吸引的恰恰是**不懂 React 的用户**——他们就是因为这个才来用应用的。
- **对策**：对同一输入**展示多个候选预测**，提高「至少一个正确」的概率，且必须把候选渲染成**非专家也能评判的形式**（如把多段 React 代码渲染成可视化网页，让用户挑最符合需求的）。这就是常说的 **[[人在回路]]（human-in-the-loop）AI**：由人挑出最佳预测或在机器生成结果上继续改进；延伸阅读推荐 Jessy Lin 的《Rethinking Human-AI Interaction》。

> [!info] 建议复习原书图表：第 353 页（书页 333） - Figure 11-1
> 核心结论：GPT-3 可从网页需求直接生成 React 代码，但生成结果「大多正确」且普通用户无力校验/修改，正是「多候选 + 可视化呈现」这一 UX 模式的动因。语料仅含图注，无图像（改编自 Sharif Shameem 视频截图）。

#### Smooth Failing（p354）

即使平时很快的模型，遇到某些查询也会耗时过长，尤其处理序列数据的语言模型/时间序列模型——长序列比短序列慢。[[平滑降级]]（smooth failing）的做法（p354）：

1. 配一个**效果较差但保证快速**的备用系统：启发式规则、简单模型，甚至**缓存的预计算预测**。
2. 用显式规则触发：如「主模型超过 $X$ 毫秒未出结果，就切换备用模型」。
3. 进阶版：另训一个模型**预测主模型对该查询的耗时**，据此路由到主模型或备用模型（注意这个附加模型本身也会引入额外推理延迟）。

> [!note] speed–accuracy trade-off 的另一解法（p354）
> 以前公司常被迫在「更准但慢」与「稍差但快」之间二选一；有了备用系统后可以**两者兼得**：常规查询用高准确率主模型，超时/长尾查询自动落到快模型。这与第 7 章模型压缩（p206）是不同层面的提速手段。

### Team Structure（p354）

ML 项目除数据科学家与 ML 工程师外，还涉及 DevOps 工程师、平台工程师以及非开发者干系人 **SMEs（subject matter experts，领域专家）**。本节聚焦两点：[[跨职能团队]]协作，以及争议很大的[[端到端数据科学家]]角色。

#### Cross-functional Teams Collaboration（p355）

**[[领域专家]]**（医生、律师、银行家、农民、造型师等）常被忽略，却是许多 ML 系统能否成立的关键——他们既是用户，也是**开发者**。

- **不止于标注**：多数人只在数据标注阶段想到 SME（如受训专业人员判读肺部 CT 是否有癌症迹象）；但生产中的训练是持续过程，标注与重标注贯穿整个项目生命周期。SME 还应参与**问题定义、特征工程、误差分析、模型评估、预测重排（reranking）、用户界面**（如何向用户或系统其他部分呈现结果）。
- **协作难点**：① 如何向没有工程/统计背景的 SME 解释算法的能力与局限？② 一切都要求版本化，但如何把领域知识（如「若 X 与 Y 之间某区域有个小点，则可能是癌症征兆」）转成代码并版本化？作者调侃：「Good luck trying to get your doctor to use Git.」
- **组织解法**：在**项目规划阶段就尽早让 SME 参与并赋权**，不必给工程师增加负担即可贡献。许多公司建设 **no-code/low-code 平台**，让非程序员直接改动；目前面向 SME 的无代码 ML 方案多集中在**标注、质量保证、反馈**环节，正扩展到**数据集创建**与**需 SME 介入的问题排查视图**。

#### End-to-End Data Scientists（p355）

MLOps 既需要 ML 专长也需要 Ops 专长（部署、[[容器化]]、[[编排器]]、[[工作流管理]]）。公司一般二选一：设独立团队管 Ops，或让数据科学家拥有全流程。

| 方案 | 做法与优势 | 主要缺陷（p356–p359） |
|---|---|---|
| **Approach 1：独立团队负责生产** | 数据科学/ML 团队在 dev 开发模型，Ops/platform/ML engineering 团队在 prod 生产化；**招聘更容易**（单一技能栈）、每个人只需专注一件事 | ① **沟通协调开销**：一个团队会成为其他团队的 blocker，引 Frederick P. Brooks「What one programmer can do in one month, two programmers can do in two months」；② **调试困难**：出故障难判是谁的代码，需多团队配合；③ **互相推诿（finger-pointing）**：定位后仍可能认为该由别组修；④ **视野狭窄（narrow context）**：平台团队有改进想法却只能等数据科学家提需求，而后者不碰基建、缺乏主动改进激励 |
| **Approach 2：数据科学家拥有全流程** | 数据科学团队自己负责生产化，消除交接墙 | 数据科学家变成 **「grumpy unicorns」**，被要求懂全流程，结果可能写更多样板代码而非做数据科学；**难以招聘**且即便招到也未必乐意干 |

作者的态度发生过**公开转变**（p356–p358）：她曾发推列出数据科学家/ML 工程师应会的全套技能（查询数据、建模、分布式训练、搭 endpoint、甚至 Kubernetes 与 Airflow，见 Figure 11-2），并与 Eugene Yan《Unpopular Opinion—Data Scientists Should be More End-to-End》(2020)、Eric Colson（Stitch Fix 首席算法官，曾任 Netflix VP Data Science & Engineering）《Beware the Data Science Pin Factory: The Power of the Full-Stack Data Science Generalist and the Perils of Division of Labor Through Function》(2019) 呼应。但深入了解底层基建后她改了主意：让数据科学家懂 K8s 不合理——**「expecting data scientists to know about infrastructure is like expecting app developers to know about how Linux kernels work」**（Erik Bernhardsson，脚注 4）；她加入 ML 公司是为了与数据打交道，不是为了起 AWS 实例、写 Dockerfile、扩缩集群、调 YAML。

> [!info] 建议复习原书图表：第 357 页（书页 337） - Figure 11-2
> 核心结论：这张技能清单代表作者早期「数据科学家应全栈」的观点，而后文明确自我修正为「应靠工具抽象基建」；对比两处正是理解端到端之争的关键。语料仅含图注，无图像。

**真正的解法是工具与抽象，而非全栈超人**（p358–p359）：Stitch Fix 与 Netflix 都指出，full-stack data scientist 的成功依赖于能把数据科学家从「容器化、分布式处理、自动故障转移等复杂计算机科学概念」中抽象出来的工具。理想交互是告诉工具：「数据存在 S3、要跑 featurizing 与 modeling 步骤、代码跑在 EC2/AWS Batch/Function、每步需要什么依赖」，其余基础设施由工具接管。Netflix 的 **full-cycle developers（"Operate What You Build"，2018）** 模式是：原本负责各环节的**专家先把自己的部分自动化成工具**，数据科学家再借这些工具端到端拥有项目（Figure 11-3）——这恰好把第 10 章的基础设施与本章的组织结构扣在一起。

> [!info] 建议复习原书图表：第 359 页（书页 339） - Figure 11-3
> 核心结论：Netflix 由各领域专家先构建自动化工具，再让数据科学家借工具「operate what you build」实现端到端负责，说明端到端可行性的前提是工具抽象而非人员全知。语料仅含图注，无图像（改编自 Netflix 博客）。

### Responsible AI（p359）

> [!note] 定义与范围（p359–p360）
> 本节由 **Abhishek Gupta**（Montreal AI Ethics Institute 创始人兼首席研究员）慷慨贡献；因 AI 比 ML 更广，本节统一用 AI。[[负责任的AI]] = 「以良好意图与充分觉察去设计、开发与部署 AI 系统，从而赋能用户、建立信任、确保公平且对社会产生积极影响」，涵盖 **fairness、privacy、transparency、accountability**。Cathy O'Neil《Weapons of Math Destruction》(Crown Books, 2016) 与本章两个案例说明：ML 渗透生活各处后，不公平与不伦理可致灾难性后果。开发者不仅要自己考虑影响，还要把伦理、安全、包容性**具体落到系统实现里**，帮助所有干系人履行对用户的责任。

延伸阅读（p360）：NIST Special Publication 1270《Towards a Standard for Identifying and Managing Bias in Artificial Intelligence》、ACM FAccT 论文集、Trustworthy ML 推荐资源、Sara Hooker 关于公平/安全/治理的幻灯片 (2022)、Timnit Gebru 与 Emily Denton 的 FAccT 教程 (2020)。另可查 **AI Incident Database**——但被记录的事件只是少数，**更多不负责任的 AI 在静默中发生**（p361）。

#### Irresponsible AI: Case Studies（p361）

**Case study I: Automated grader’s biases（p361–p364）**

2020 年夏英国因 COVID-19 取消决定大学录取的 **A levels** 考试；教育与考试监管机构 **Ofqual** 批准用自动化系统给学生定最终成绩（依据 Ada Lovelace Institute 的 Elliot Jones & Cansu Safak）。Ofqual 最初以「校际不公平、跨代不可比、成绩通胀贬值」否决纯教师评估，转而认为「结合历史成绩数据 + 教师评估」的统计模型更公平。结果模型在 **2019 年数据上平均准确率约 60%**——意味着预期 **40%** 的评级与学生真实成绩不同；Ofqual 辩称人类考官与高级考官之间的一致率也**约 60%**，但这只暴露了「单次时点评估学生」的固有不确定性，反而激化公愤，数百名学生抗议要求废除算法。

粗粒度准确率远不足以评价影响千万学生未来的模型；细看至少三重失败：

| 失败 | 机制与原文证据 |
|---|---|
| **1. 目标设错（Setting the wrong objective）** | 表面目标应是「学生评分准确」，Ofqual 实际优化的却是**「维持各校标准（maintaining standards）」**——把预测成绩拟合到各校历史成绩分布（如学校 A 历来优于学校 B，则模型平均给 A 校更高分）。**把校际公平置于学生个体公平之上**，导致历史上低表现学校里的优秀群体被不成比例压低：历来全 D 的班级里拿 A 的学生被降为 B/C；忽视「资源多的学校表现更好」，惩罚了低资源学校与弱势背景学生 |
| **2. 细粒度评估不足，未发现偏见** | 模型未处理教师评估在人口统计组间的不一致，也「没有考虑 2010 年 Equalities Act 下受保护群体遭受的多重不利（double/triple disadvantaged：低教师期望 + 某些学校普遍存在的种族歧视）」；因小校历史数据不足，Ofqual 对小校只用教师评估，实际造成「**私立学校学生（班级规模小）反而拿到更好成绩**」。若发布预测后按学校规模、学生背景做 **[[切片评估]]**，本可提前发现 |
| **3. 缺乏透明度** | 直到放榜日才公开「目标是校际公平」，公众无从在开发期质疑；教师提交评估与学生排名**之后**才被告知评估如何被模型使用（Ofqual 理由是防止教师操纵评估）；为同时放榜而直到放榜日才公布精确模型。出于善意的选择却让系统**缺乏独立外部审查**；英国皇家统计学会（RSS）指出「技术顾问组」构成与程序严谨性、透明度不足，模型合法性存疑 |

> [!warning] 更根本的边界问题（p364）
> 即便上述三点都修好，公众仍可能不接受自动评分。作者强调：鉴于 A-level 评分的灾难性后果，**它也许根本不该被自动化**。在「哪些决策可交给算法」的边界清晰之前，类似误用会继续出现；这需要 AI 开发者、公众与监管者共同投入时间与资源。

**Case study II: The danger of “anonymized” data（p364–p367）**

这起事故里**算法并非元凶，是数据接口与收集方式的设计导致敏感信息泄露**。美国劳工部对 **PII（personally identifiable information）** 的定义：「任何允许直接或间接合理推断出信息所指个人身份的信息表示」，如姓名、地址、电话（脚注 16）。

**Strava 2018 热力图事件**（p365，脚注 17–20，Figure 11-4）：Strava 发布全球用户运动轨迹热力图，聚合了 **2015 年至 2017 年 9 月的 10 亿次活动、270 亿公里**，声称已匿名化并排除标记为 private 的活动与用户自定义隐私区。但军人也在使用 Strava，聚合后的公开数据仍暴露了美军海外基地活动规律，包括**阿富汗的前进作战基地、叙利亚的土耳其巡逻队、以及叙利亚俄军作战区内可能的卫兵巡逻**；有分析者甚至称可推断个别用户姓名与心率（BBC News 分析图）。

匿名化为何失效与责任归属（p365–p367）：

1. **默认 opt-out**（不主动退出就被收集），且隐私设置不清晰；部分设置只能在 Strava 网站改、App 内改不了。作者主张 **opt-in（默认不收集）才是正确默认**，并需教育用户理解隐私设置。
2. 事发后责任被转嫁给用户（「军人不该用非军规 GPS 设备、应关闭定位服务」），但这只是表面。根本问题是设备**持续采集并上报**位置，数据必须被搬运和存储，随时可能被截取或滥用；Strava 的数据量相比 Amazon、Facebook、Google 还算小。
3. 开发者必须意识到用户往往**缺乏技术知识与隐私意识去选对设置**，因此必须**主动把正确设置设为默认，哪怕因此少收数据**。

> [!info] 建议复习原书图表：第 366 页（书页 346） - Figure 11-4
> 核心结论：基于 BBC News 分析制作的热力图表明，即使逐条「匿名化」并剔除私有活动，海量轨迹的**聚合模式**仍可还原军事基地位置与巡逻规律——匿名化不是隐私保证。语料仅含图注，无图像。

#### A Framework for Responsible AI（p367）

> [!warning] 框架不是万能通行证（p367）
> 作者明确前置：**某些应用无论遵循什么框架都不应做 AI**，例如 **criminal sentencing decisions（刑事量刑）** 与 **predictive policing（预测性警务）**。合规 ≠ 该不该建。

**1. Discover sources for model biases（p367–p368）**

[[算法偏见]]可在全生命周期任意环节潜入，常见来源（非穷举）：

| 环节 | 要问的问题与原文工具 |
|---|---|
| **Training data** | 训练数据是否代表真实世界将处理的数据？对训练数据中被代表较少的群体，模型可能带偏见 |
| **Labeling** | 如何衡量人工标注质量？如何保证标注者按统一标准而非主观经验？主观性越大，人为偏见空间越大 |
| **Feature engineering** | 是否用了含敏感信息的特征？是否造成 [[差别影响]]（disparate impact，Feldman et al. 2015：「一个看起来中立的选择过程，对不同群体产生差异极大的结果」）？即使不直接用受保护属性（种族、性别、宗教实践），相关变量亦可致差别影响——招聘用 **zip code 与 high school diplomas** 会经种族相关性产生差别影响。缓解：**AIF360（AI Fairness 360）的 `DisparateImpactRemover`**（Feldman 等方法实现）、或 **H2O 的 `Infogram`** 识别并可移除隐藏偏见变量 |
| **Model's objective** | 优化目标是否对所有用户公平？只优化全体平均性能会让模型偏向多数群体 |
| **Evaluation** | 是否做了充分细粒度的 **[[切片评估]]**（第 7 章 p185）以了解各用户群表现？公平评估依赖公平、充分的评估数据 |

**2. Understand the limitations of the data-driven approach（p369）**

数据关乎真实世界的人，带有社会经济与文化维度；过度依赖数据会产生盲区，需要跨越组织内外学科与职能边界，纳入受影响者的**真实生活经验**。例：构建公平的自动评分系统，必须与领域专家合作理解学生人口分布，以及社会经济因素如何反映在历史表现数据中。

**3. Understand the trade-offs between different desiderata（p369–p370）**

ML 文献常不切实际地假设「优化一个属性（如准确率）时其他属性不变」；现实中改善一项会让另一项退化：

| 权衡 | 机制与原文实证 |
|---|---|
| **Privacy vs accuracy（[[差分隐私]]）** | 差分隐私通过「让数据库中任意单条替换对查询结果的影响足够小」来公开群体模式而隐去个体信息（Wikipedia 定义，脚注 24），广泛用于训练数据；**隐私保护级别越高，模型准确率越低**。Bagdasaryan & Shmatikov (2019) 指出：**准确率下降在代表性不足的类别与子群上远更严重** |
| **Compactness vs fairness（[[模型压缩]]）** | 剪枝、量化可把参数量减少 **90%** 而整体准确率损失极小——前提是损失均匀分摊；Hooker et al. 2019《What Do Compressed Deep Neural Networks Forget?》发现「权重数悬殊的模型顶层指标相当，但在数据集的狭窄子集上行为差异很大」；Hooker et al. 2020《Characterising Bias in Compressed Models》进一步指出：当受保护特征（性别、种族、残障）位于分布长尾时，压缩会**放大算法伤害**；且不同压缩技术差别显著，**剪枝的差别影响远高于所评测的量化技术** |

> [!tip] 实操建议（p370）
> 若系统采用模型压缩或差分隐私，应**分配更多资源审计模型行为**，避免 uniformity 假设下的无意识伤害。

**4. Act early（p370–p371）**

盖一栋预期矗立 **75 年**的大楼，承包商为省钱用劣质水泥、业主为快而不请监理；一年内出现裂缝、被认定不安全而拆除，省下的钱与时间最终加倍偿还。ML 同理：为省时省钱绕过伦理问题，日后代价高得多（Ofqual 与 Strava 即例）。**越早在开发周期思考系统对用户的影响与潜在偏见，修复越便宜**；NASA 研究表明软件开发中**错误成本在项目生命周期每推进一个阶段就上升一个数量级**（脚注 29）。

**5. Create model cards（p371–p373）**

[[模型卡]]（Mitchell et al. 2018《Model Cards for Model Reporting》，脚注 30–31）是随训练模型附带的简短文档，说明训练与评估方式、预期使用场景与局限，目标是**标准化伦理实践与报告**，让干系人不仅按传统指标、也按伦理/包容/公平维度比较候选模型。改编自原论文的信息清单：

| 章节 | 应报告条目 |
|---|---|
| **Model details** | 开发个人或组织、模型日期、版本、类型、训练算法/参数/公平约束/所用特征、论文或其他资源、引用信息、许可证、提问与评论渠道 |
| **Intended use** | 主要预期用途、主要预期用户、**超出范围的用例（out-of-scope use cases）** |
| **Factors** | 相关 factor 与评估 factor：人口或表型群体、环境条件、技术属性等 |
| **Metrics** | 反映真实世界影响的指标：模型性能度量、决策阈值、variation approaches |
| **Evaluation data** | 定量分析所用数据集、动机、预处理 |
| **Training data** | 尽量与 Evaluation data 对称；若无法提供细节，至少给出训练数据在各 factor 上的分布 |
| **Quantitative analyses** | **Unitary results（单组结果）** 与 **Intersectional results（交叉群体结果）** |
| **Ethical considerations**；**Caveats and recommendations** | 伦理考量；注意事项与建议 |

模型卡尤其适用于「用模型的人 ≠ 开发模型的人」；模型每次更新都需同步更新模型卡，手工维护开销大，故应利用 **TensorFlow、Metaflow、scikit-learn 的模型卡生成功能**或自建自动化。鉴于模型卡与[[模型存储]]信息高度重叠，作者预判 model store 未来会演进为自动生成模型卡。

**6. Establish processes for mitigating biases（p373）**

流程越 ad hoc，出错空间越大；企业应建立系统化流程与**内部工具组合**供各干系人便捷使用。可参照 **Google 发布的负责任 AI 最佳实践**、**IBM 开源的 AI Fairness 360**（含指标、解释与缓解数据集/模型偏见的算法），并可考虑**第三方审计**。

**7. Stay up-to-date on responsible AI（p373）**

AI 是快速演进领域，新偏见来源与新挑战不断出现。建议持续跟进 **ACM FAccT Conference、Partnership on AI、Alan Turing Institute 的 Fairness, Transparency, Privacy 组、AI Now Institute**。

### Summary（p373）

1. ML 系统的概率性会带来体验不一致（「刚看到的选项怎么找不到了」）；「大多正确」若无法被用户修正就毫无用处，可**对同一输入给出多个「最正确」预测**提高命中率；高延迟用[[平滑降级]]兜底。
2. 组织上，分工到不同团队的代价是**沟通开销**，要求数据科学家端到端全包的代价是**难招且不愿干**；唯有配套足够好的工具与基础设施（第 10 章），端到端才可行。
3. 作者认为[[负责任的AI]]是全书最重要的主题：它已不是抽象理念而是迫切实践，既助个人成为专业的数据科学家/ML 工程师，也为组织赢得用户信任与竞争优势。**但绝不能把负责任 AI 当成满足合规的打勾活动**——框架可助合规，却**替代不了「这个产品到底该不该做」的批判性思考**。

#### 复习检查清单（p373）

> [!tip] 合上书自测：第 11 章
> 以下 14 题能完整答出，才算掌握本章。

- [ ] 1. ML 系统区别于传统软件、进而影响用户体验的三点是什么？脚注 1 对「同一时刻跑两次」说了什么？（p351）
- [ ] 2. Booking.com 约 200 个筛选项的案例如何导出 consistency–accuracy trade-off？哪两种条件下分别必须保持推荐一致、可以更新？（p352）
- [ ] 3. 为什么「大多正确」的 GPT-3 预测在客服有用、在生成 React 代码却可能无用？多候选 + 可视化渲染对应什么 AI 范式？（p352–p354）
- [ ] 4. Smooth failing 的三种备用系统与两种触发/路由策略是什么？它如何同时绕开 speed–accuracy 二选一？（p354）
- [ ] 5. SME 在 ML 生命周期中除标注外还能参与哪六个环节？无代码/低代码平台当前主要落在哪三个阶段，正扩展到什么？（p355）
- [ ] 6. 「让医生用 Git」的调侃对应哪两个具体协作难题？（p355）
- [ ] 7. 独立 Ops 团队的四大缺陷（含 Brooks 引文）是什么？端到端数据科学家为何被称作「grumpy unicorns」？（p356）
- [ ] 8. 作者对 K8s/全栈数据科学家的观点如何转变？Erik Bernhardsson 的 Linux 内核类比说明什么？Netflix full-cycle developers 的先后次序是什么？（p356–p359）
- [ ] 9. 负责任 AI 的定义与四个组成领域是什么？为何本节用 AI 而非 ML？还有哪些延伸阅读资源？（p359–p360）
- [ ] 10. Ofqual 自动评分案例的 60%/40% 数字、错误目标、细粒度评估缺失（含 2010 Equalities Act 与私立学校小校效应）、透明度缺失（含 RSS 质疑）分别是什么？（p361–p364）
- [ ] 11. Strava 热力图的 10 亿次活动 / 270 亿公里、暴露的三类军事目标、opt-out 与 opt-in 之争、以及「匿名化为何不是隐私保证」如何解释？（p364–p367）
- [ ] 12. 偏见来源五个环节是什么？disparate impact 的定义与 zip code/high school diplomas 例子、AIF360 `DisparateImpactRemover` 与 H2O `Infogram` 各做什么？（p367–p368）
- [ ] 13. 隐私–准确率与紧凑性–公平性两项权衡各自的原文实证（Bagdasaryan & Shmatikov 2019；Hooker et al. 2019/2020；剪枝 vs 量化；90% 参数削减）是什么？NASA 的错误成本结论是什么？（p369–p371）
- [ ] 14. 模型卡的 8 个章节包含哪些关键信息？为什么说模型卡应与模型存储联动自动生成？为什么「合规打勾」不足以构成负责任 AI？（p371–p373）

## Epilogue（p375）

作者收尾：读者刚读完一本 **10 万词、100 多幅插图**、由英语作为第二语言者写就的技术书，感谢在众多选项中选择了它。核心观点是：凭借当下已有的最佳实践与工具，已有许多了不起的 ML 用例在影响日常生活；**随着工具持续成熟，有影响力的用例只会越来越多，读者可能就是实现它们的人**。ML 系统充满挑战，并非全都有趣，但**全都是成长与产生影响的机会**；欢迎通过 Twitter **@chipro** 或邮箱 **chip@claypot.ai** 交流。

## Index（p377）

全书索引（p377–p387，印刷页 357–367），按字母与符号列出术语及书内印刷页码；检索本片主题可查 `Airflow 315-316`、`Argo 316-318`、`building versus buying 327-329`、`containers 308-310`、`feature store 325-327`、`infrastructure 293, 295`、`model cards 351-353`、`model store 321-325`、`predictions: "mostly correct" 332-334`、`smooth failing 334`、`user experience 331`、`workflow management 314`（均为印刷页码，换算 PDF 页码需 **+20**）。

> [!warning] 原书索引中的若干笔误（p379/p383/p384）
> 索引存在排版与拼写瑕疵，如 `edge cases: failure and, 231-231`（页码区间重复）、`SHAP (SHapley Additive exPlanations, 142`（缺右括号）、`MLOPs`（大小写异常）、`operation expectation violations`（正文为 operational expectations）。按正文核对，勿照搬索引写法。

## About the Author（p388）

**Chip Huyen**（https://huyenchip.com）是 **Claypot AI** 联合创始人兼 CEO（开发实时机器学习基础设施），此前任职于 **NVIDIA、Snorkel AI、Netflix**，帮助多家大型组织开发与部署 ML 系统；在斯坦福求学期间创建并讲授《TensorFlow for Deep Learning Research》，现于斯坦福讲授 **CS 329S: Machine Learning Systems Design**，本书即基于该课程讲义。她另著有四本越南语畅销书（含《Xách ba lô lên và Đi》系列，Quảng Văn 2012、2013，入选 FAHASA 2014 读者选择 Top 10）；LinkedIn 将其列入 **2019 年软件开发 Top 10 Voices** 与 **2020 年 Data Science & AI Top Voices**。

## Colophon（p388）

封面动物为**红腿石鸡（red-legged partridge, *Alectoris rufa*，亦称 French partridge）**，原产西欧大陆、被引入英格兰/爱尔兰/新西兰，因过度捕猎与栖息地消失而近危；封面插画由 **Karen Montgomery** 据 *The Riverside Natural History* 的古董线刻绘制，字体为 Gilroy Semibold / Guardian Sans（封面）、Adobe Minion Pro（正文）、Adobe Myriad Condensed（标题）、Dalton Maag 的 Ubuntu Mono（代码）；版权页（p389）标注 **©2022 O'Reilly Media, Inc.**

---

## 全书概念速查（双链索引）

> [!tip] 核心术语横向跳转
> [[机器学习系统]] · [[软件 2.0]] · [[业务目标]] · [[可靠性]] · [[可扩展性]] · [[可维护性]] · [[适应性]] · [[迭代过程]] · [[目标函数]] · [[列式存储]] · [[OLTP]] · [[OLAP]] · [[ETL]] · [[数据流模式]] · [[批处理]] · [[流处理]] · [[采样]] · [[蓄水池采样]] · [[自然标签]] · [[类别不平衡]] · [[数据增强]] · [[特征工程]] · [[数据泄漏]] · [[特征交叉]] · [[位置编码]] · [[模型评估]] · [[基线]] · [[集成学习]] · [[实验追踪]] · [[分布式训练]] · [[AutoML]] · [[模型部署]] · [[批量预测]] · [[在线预测]] · [[模型压缩]] · [[低秩分解]] · [[知识蒸馏]] · [[剪枝]] · [[量化]] · [[边缘计算]] · [[数据分布偏移]] · [[协变量偏移]] · [[概念漂移]] · [[模型监控]] · [[可观测性]] · [[持续学习]] · [[影子部署]] · [[A/B测试]] · [[金丝雀发布]] · [[多臂老虎机]] · [[MLOps]] · [[特征存储]] · [[模型存储]] · [[容器化]] · [[编排器]] · [[跨职能团队]] · [[负责任的AI]]

---

## 全书综合复习检查清单

> [!note] 使用方法
> 各章末尾已有分组检查题，以下为跨章综合题，用于检验是否把「数据 → 模型 → 部署 → 监控 → 迭代」串成闭环。

- [ ] 1. 什么情况下不该用机器学习？试举原文给出的判据与替代方案。
- [ ] 2. 研究环境与生产环境的 ML 系统在数据、评估、延迟、成本、反馈闭环上有哪些具体差异？
- [ ] 3. 可靠性、可扩展性、可维护性、适应性四类需求各自对 ML 系统提出了什么特有要求？
- [ ] 4. 行式存储与列式存储、OLTP 与 OLAP 分别适合什么查询模式？三种 dataflow 模式如何取舍？
- [ ] 5. 六种采样方法各自的适用场景、偏差来源与实现代价是什么？
- [ ] 6. 数据泄漏有哪些常见成因？如何在特征工程与离线评估阶段检测并切断泄漏？
- [ ] 7. 为什么说「没有基线就没有评估」？原文列举了哪些评估方法与陷阱？
- [ ] 8. 四条部署迷思分别错在哪里？各自对应的真实运维成本是什么？
- [ ] 9. 批量预测、在线预测、批流统一各自适用什么业务约束？
- [ ] 10. 低秩分解、知识蒸馏、剪枝、量化四类压缩方法的原理与质量/延迟权衡是什么？
- [ ] 11. 数据分布偏移有哪些类型？如何区分软件故障与 ML 特有故障？
- [ ] 12. 无状态重训练与有状态训练有何区别？持续学习四阶段各做什么？
- [ ] 13. 影子部署、A/B 测试、金丝雀发布、交错实验、老虎机各自解决什么问题、有什么统计与工程代价？
- [ ] 14. 模型库与特征库在 MLOps 平台中分别承担什么职责？自建与采购的判据是什么？
- [ ] 15. 面对「mostly correct」预测， UX 上如何设计一致性、平滑失败与用户信任？
- [ ] 16. 原文负责任 AI 案例给出了哪些具体教训？其框架包含哪些维度？

> [!warning] 原文问题阅读提示
> 本笔记已在正文原位用 `[!warning]` 标注原书的印刷/PDF 页码差异、图仅存图注、公式或表格排版瑕疵、交叉引用冲突及个别自相矛盾处（如 p260 协变量偏移与标签偏移的举例、p304 的 p 值解释、p309 的 ε-greedy 记号、p311 Summary 的 `stateless` 误写、第 10 章 Google Search 换算错误等）。所有标注均据原文如实记录，未替原文圆场，也未用外部知识补写原文未给出的参数。

## 相关笔记

- [[AI Engineering Building Applications with Foundation Models]] —— 同作者 Chip Huyen 的基础模型应用工程书，可与本书对照阅读
- [[Inference Engineering]] —— 本轮同批整理，聚焦推理阶段的模型/硬件/软件/优化与生产运维
- [[模型监控]] · [[MLOps]] · [[数据分布偏移]] · [[模型部署]]
