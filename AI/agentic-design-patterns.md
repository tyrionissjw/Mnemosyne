---
title: "智能体设计模式：智能系统构建实战指南（Agentic Design Patterns）"
source: "d3b64555b93cb3c7.txt"
author: "（原著未署名；译者序作者 Jimmy Song，2025-09-11）"
tags:
  - AI
  - 智能体
  - 设计模式
  - 复习笔记
date: 2026-09-21
type: review-note
pages: 292
status: 精读完成
rating: 核心必复习
source_chars: 285372
---

# 智能体设计模式：智能系统构建实战指南

> [!abstract] 全局主线
> 本书提炼 **21 个智能体设计模式**，作为在「智能体画布（基础设施/框架）」上构建复杂自主系统的**可复用蓝图**。核心论点：**仅靠强大的 LLM 不足以构建可靠智能体系统，需要结构、设计模式（经过实战检验的模板）来编排感知、规划、行动与交互**。
> 全书以「从基础到高级」的顺序展开：先讲顺序结构与外部交互（提示链、路由、并行化、工具使用），再讲认知与协作（反思、规划、多智能体、记忆），最后讲工程化闭环（学习、MCP、目标监控、异常处理、HITL、RAG、A2A、资源优化、推理、护栏、评估、优先级、探索）。
> 配套心智模型：**Level 0→3 智能体成熟度模型** 与 **智能体未来五大假设**。

## 目录概览

- [[#前言与基础概念]]（简介 / 什么是智能体系统 / 为什么模式重要 / 智能体的特征：Level 0–3 / 五大假设）
- 第 1 章 [[#第 1 章：提示链（Prompt Chaining）]]
- 第 2 章 [[#第 2 章：路由（Routing）]]
- 第 3 章 [[#第 3 章：并行化（Parallelization）]]
- 第 4 章 [[#第 4 章：反思（Reflection）]]
- 第 5 章 [[#第 5 章：工具使用（函数调用）]]
- 第 6 章 [[#第 6 章：规划（Planning）]]
- 第 7 章 [[#第 7 章：多智能体协作（Multi-Agent Collaboration）]]
- 第 8 章 [[#第 8 章：记忆管理（Memory Management）]]
- 第 9 章 [[#第 9 章：学习与适应（Learning & Adaptation）]]
- 第 10 章 [[#第 10 章：模型上下文协议（MCP）]]
- 第 11 章 [[#第 11 章：目标设定与监控（Goal Setting & Monitoring）]]
- 第 12 章 [[#第 12 章：异常处理与恢复（Exception Handling & Recovery）]]
- 第 13 章 [[#第 13 章：人类参与环节（Human-in-the-Loop）]]
- 第 14 章 [[#第 14 章：知识检索（RAG）]]
- 第 15 章 [[#第 15 章：智能体间通信（A2A）]]
- 第 16 章 [[#第 16 章：资源感知优化（Resource-Aware Optimization）]]
- 第 17 章 [[#第 17 章：推理技术（Reasoning Techniques）]]
- 第 18 章 [[#第 18 章：护栏与安全模式（Guardrails & Safety）]]
- 第 19 章 [[#第 19 章：评估与监控（Evaluation & Monitoring）]]
- 第 20 章 [[#第 20 章：优先级排序（Prioritization）]]
- 第 21 章 [[#第 21 章：探索与发现（Exploration & Discovery）]]
- [[#结论]]（核心原则回顾 / 组合模式 / 展望未来 / 总结）
- [[#术语表（Glossary）（p242-244）]]（基础概念 / 核心 AI 模型架构 / LLM 开发生命周期 / 智能体能力增强）
- [[#常见问题解答：智能体设计模式（p245-250）]]（FAQ：21 模式的「为什么」拆解）
- [[#附录 A：高级提示工程技术（p251-267）]]（26 项提示技术）
- [[#附录 B：智能体交互：从 GUI 到现实世界环境（p268-272）]]
- [[#附录 C：智能体框架速览（p273-278）]]（LangChain / LangGraph / CrewAI / ADK / 其他框架）
- [[#附录 D：使用 AgentSpace 构建智能体（p279-283）]]
- [[#附录 E：命令行上的智能体（p284-287）]]（Claude / Gemini / Copilot CLI 与 Terminal-Bench）
- [[#附录 F：探秘引擎：智能体推理引擎的内部解析（p288-299）]]（Gemini / ChatGPT / Grok / Kimi / Claude / DeepSeek）
- [[#附录 G：编程智能体（p300-305）]]（Vibe Coding / 人机团队框架）

> [!warning] 页码口径勘误（务必先读）
> 本笔记页码取自语料中的 PDF 页标记 `<<<PAGE n>>>`（即 **PDF 页码 = 原书印刷页码 + 13**）。核对后发现**早期生成的部分章节标题沿用了原书印刷页码或有漂移**，已更正的与新写小节一律使用 PDF 页码。存在偏差的旧标题如下（保留原文以免破坏既有结构）：
> | 位置 | 标题上旧页码 | 应为 PDF 页码 |
> |---|---|---|
> | 第 15 章 | p164 | p165 |
> | 第 16 章 | p174 | p176 |
> | 第 17 章 | p184 | p187 |
> | 第 18 章 | p187 | p200 |
> | 第 19 章 | p198 | p211 |
> | 第 20 章 | p208 | p221 |
> | 第 21 章 | p216 | p229 |
> 上述章节内部少数子标题（如 `16.3`）本已正确，故不做批量替换；阅读时请以章首/Zotero 页码为准，勿按旧标题累加推断。

> [!note] 本次补写范围
> 原笔记 163 个标题仅覆盖书中约半数目录条目（覆盖率约 0.49），存在三类缺口：**① 各章的「总结 / 参考文献」小节缺失**；**② 术语表、FAQ 整块缺失**；**③ 附录 A 折叠为 5 条要点、附录 B–G 折叠为一节**。本次已按原书目录逐条展开，做到**目录条目零折叠**。

> [!tip] 复习建议
> 21 个模式不是孤立的，正文各章大量「交叉引用」其他章（如 [[反思]] 依赖 [[记忆管理]] 第 8 章、[[路由]] 依赖 [[RAG]] 第 14 章、[[A2A]] 与 [[MCP]] 对比）。复习时务必用 **双链** 串联，按「基础交互 → 认知协作 → 工程化闭环」三阶段理解。

---

## 前言与基础概念

> [!abstract] 本部分主线
> 在讲具体模式前，先建立三个地基概念：**① 什么是智能体系统**（与传统软件的区别）；**② 为什么需要设计模式**（模式 = 经过实战检验的可复用蓝图）；**③ 智能体成熟度模型 Level 0→3** 与 **未来五大假设**。这些是后续 21 章模式的「坐标系」。

### 简介：什么是智能体系统（p14）

智能体系统本质是一种**计算实体**，能够感知环境（数字与物理）、根据感知与预设/习得目标做决策，并自主执行行动以实现目标。

| 维度 | 传统软件 | 智能体系统 |
|---|---|---|
| 执行方式 | 严格按固定步骤 | 一定灵活性与主动性 |
| 决策 | 编译期/运行期确定逻辑 | 由 LLM 推理动态决定 |
| 错误处理 | 预设分支 | 可自主恢复/反思 |
| 目标 | 被动响应请求 | **目标导向**，主动预见需求 |

> [!note] 关键结论：智能体的核心特性
> - **自主性**：无需持续人工干预即可行动
> - **主动性**：能主动采取行动实现目标
> - **响应性**：有效应对环境变化
> - **目标导向**：始终致力于实现目标
> - **工具使用**：能与外部 API/数据库/服务交互，突破自身限制（**工具使用（函数调用）**）
> - **记忆**：在多次交互中保留信息（**记忆管理**）
> - **通信**：与用户、其他系统或同画布上的其他智能体交互（**多智能体协作**、**智能体间通信（A2A）**）

> [!info] 建议复习原书图表：图 1（p18）
> 智能体像「智能助手」一样通过**五步循环**完成任务：①获取任务目标 → ②扫描环境信息 → ③制定计划 → ④执行行动 → ⑤学习与优化。核心结论是**第 5 步「学习与优化」把单次任务变成持续改进的闭环**，这是智能体区别于脚本的关键。

![[Pasted image 20261014085820.png]]
### 为什么模式对智能体开发至关重要（p16）

> [!note] 核心论点
> 设计模式**不是死板规则**，而是经过实战检验的模板/蓝图，为智能体领域的标准设计与实现挑战提供成熟方案。识别并应用模式可提升系统的**结构性、可维护性、可靠性、效率**。

- 避免重复造轮子：对话流程管理、外部能力集成、多智能体协作等基础任务都有现成模式。
- 提供通用语言与结构，使智能体逻辑更易理解与维护。
- 专为错误处理/状态管理设计的模式直接提升健壮性（**异常处理与恢复**、**记忆管理**）。
- 本书共提炼 **21 个关键设计模式**，作为构建复杂智能体的基础模块。

### 本书结构与使用方法（p16）

每章统一结构：**① 模式概述 → ② 实践应用与场景 → ③ 实战代码示例（LangChain / Crew AI / Google ADK）→ ④ 一图速览 → ⑤ 关键要点 → ⑥ 参考资料**。可系统学习，也可作为按问题查阅的手册。

### 框架简介（p16-17）

本书示例运行在三大「画布（canvas）」上——即承载智能体的底层基础设施与框架，负责状态、通信、工具访问与逻辑流程。

| 框架 | 定位 | 适合场景 |
|---|---|---|
| **LangChain / LangGraph** | 串联 LLM 与其他组件的灵活方式；LangGraph 是有状态扩展 | 复杂操作序列、流程图（**提示链**、**规划**） |
| **Crew AI** | 专为多智能体、角色（role）与任务编排设计 | 协作型智能体系统（**多智能体协作**） |
| **Google ADK** | Agent Developer Kit，提供构建/评估/部署工具，集成 Google AI 基础设施 | 端到端智能体（本书记大多数示例） |

> [!tip] 定位
> 三个框架代表「画布」的不同侧面，各有优势。跨工具示例帮助你理解**模式逻辑与具体框架解耦**——模式是核心，框架只是载体。

### 译者序（p17-18）

译者（Jimmy Song，2025-09-11）强调：AI 变化快，正因如此更要回归**正在固化的底层原则**——RAG、反思、路由、记忆等正在成为智能体开发的基础模块。本书价值在于「不依赖某一具体框架、沉淀自大量实践」的可复用方案。在线阅读地址：`https://jimmysong.io/zh/book/agentic-design-patterns/`

### 智能体的特征（p18-23）

> [!abstract] 本节能纲
> 用「Level 0→3」成熟度模型刻画智能体从「纯 LLM」到「协作型多智能体系统」的演化，并指出 AI 范式两年内的跃迁：LLM → RAG → 单体智能体 → Agentic AI（多智能体协作）。

#### 智能体的五步循环（p18-19）

见上文图 1。关键数据：到 2024 年底，智能体初创公司融资超 **20 亿美元**，市场规模 **52 亿美元**，预计 2034 年激增至近 **2000 亿美元**。

#### Level 0：核心推理引擎（p20）

LLM 本身**不是**智能体，仅作基础推理核心。无工具、无记忆、无环境交互，仅靠预训练知识响应。擅长解释已知概念，但无法感知最新事件（如 2025 奥斯卡最佳影片若不在训练数据则无法回答）。

#### Level 1：连接型问题解决者（p21）

LLM 连接外部工具成为真正智能体。能力不再局限于预训练知识，可执行一系列操作，从互联网（搜索）或数据库（**知识检索（RAG）**）收集处理信息。例：查新电视剧→识别需最新信息→用搜索工具获取整合；调金融 API 获取 AAPL 实时股价。**跨步骤与外部世界交互是 Level 1 核心能力**。

#### Level 2：战略型问题解决者（p21-22）

具备战略规划、主动协助、自我优化；**提示工程与上下文工程成为核心技能**。

- 不再只用单一工具，而是战略性解决复杂多步骤任务。
- 执行中主动做**上下文工程**：为每一步战略性筛选、打包、管理最相关信息（例：查两地间咖啡馆→先用地图工具→把输出精简后传给本地搜索工具，避免信息过载）。
- 主动持续操作：旅行助手连邮箱后从航班确认邮件提取关键信息（航班号/日期/地点）打包给日历和天气 API。
- 专业领域（软件工程）通过上下文工程管理整个工作流：读 bug 报告与代码库→精炼为高效上下文→写/测/提交补丁。
- 通过优化自身上下文工程自我提升（主动请求反馈，自动优化未来任务的信息打包）。详见 **推理技术**、附录 A。

#### Level 3：协作型多智能体系统崛起（p22-23）

不再追求单一超级智能体，而是发展复杂协作型多智能体系统。复杂挑战由多个专业团队（类似人类组织分工）协作完成。

> [!note] 关键结论
> 系统的**集体优势通过分工与协同实现**（详见 **多智能体协作**）。例：新产品发布由「项目经理」智能体统筹，分派给「市场调研/产品设计/营销推广」专业智能体，成败关键在于**智能体间高效沟通与信息共享**。当前瓶颈：效能受限于所用 LLM 推理能力；智能体间真正互相学习与协同提升仍处初级阶段。

### 智能体未来：五大假设（p23-24）

> [!info] 建议复习原书图表：图 4（p24）— 关于智能体未来的五大假设

| 假设 | 核心内容 | 关键信号 |
|---|---|---|
| 一：通才智能体的出现 | 从狭窄专家型进化成能高可靠管理复杂/模糊/长期目标的通才；或走「小语言模型（SLM）拼搭系统」的「乐高式」路线 | 一句「帮我规划 30 人里斯本团建」可管数周 |
| 二：深度个性化与主动目标发现 | 主动型伙伴：学习用户行为目标，从被动执行转向主动预测需求 | 探索可持续能源时主动推荐课程/总结资料 |
| 三：具身化与物理世界交互 | 智能体 + 机器人 =「具身智能体」，数字智能与物理行动融合 | 家庭智能体修漏水龙头（视觉感知+知识库+机械臂） |
| 四：智能体驱动经济 | 高度自治智能体成为经济参与者，创造新市场与商业模式 | 部署智能体运营整个电商（发现爆品→生成素材→管供应链→动态定价） |
| 五：目标驱动、变形多智能体系统 | 不再依赖显式编程，按用户声明目标自主实现；动态创建/复制/移除智能体 | 声明「手工咖啡电商」目标后系统自启市场调研/品牌 Agent 并实时重构团队 |

#### 假设一：通才智能体的出现（p21）

智能体将从**狭窄的专家型**进化为真正的**通才**，能高可靠地管理**复杂、模糊和长期目标**。例证：一句「帮我规划公司 30 人下季度里斯本团建」，智能体全程管理项目数周——预算审批、航班谈判、场地选择、收集员工反馈、制定详细行程，并定期汇报进度。**实现如此高度自治，需要 AI 在推理、记忆和可靠性方面取得突破。**

另一条可行路径是**「小语言模型」（SLM）的崛起**：用多个小型专家智能体拼搭系统，而非扩展单一大模型。这种「乐高式」方法**更便宜、易调试、易部署**。最终，通才大模型与小型专家智能体的组合都可能成为主流，甚至互为补充。

#### 假设二：深度个性化与主动目标发现（p22）

智能体将成为**深度个性化、主动发现目标的伙伴**——新型「**主动型伙伴**」正在诞生。它们通过学习你的行为和目标，**从被动执行命令转向主动预测需求**。当 AI 系统不再只是响应聊天或指令，而是**主动发起并执行任务**、与用户协作时，就进入了**主动目标发现**领域。

- 例：你在探索可持续能源时，智能体会识别你的潜在目标，主动推荐课程或总结研究资料。
- 趋势明确：未来智能体将越来越主动，只要确信有帮助就会主动行动，成为不可或缺的同盟，**帮助你发现和实现尚未明确表达的目标**。

#### 假设三：具身化与物理世界交互（p22）

智能体将突破纯数字领域进入物理世界；把[[Agent|智能体]]与机器人结合，诞生「**具身智能体**」。

- 例：无需预约维修工，只需让家庭智能体修理漏水水龙头——它用**视觉传感器**感知问题、**查阅管道知识库**制定方案、**精准控制机械臂**完成修理。
- 意义：这是**数字智能与物理行动融合的巨大飞跃**，将彻底改变制造、物流、养老和家庭服务等领域。

#### 假设四：智能体驱动经济（p23）

高度自治的智能体将成为**经济参与者**，创造新市场和商业模式；可能作为独立经济实体，专注于**最大化某一目标**（如利润）。

- 例：创业者部署智能体运营整个电商业务——通过社交媒体分析发现热门产品 → 自动生成营销文案和视觉素材 → 与其他自动化系统协作管理供应链 → 根据实时需求动态调整价格。
- 结论：这将催生一个全新、高效的「**智能体经济**」，其速度和规模**远超人类直接管理**。

#### 假设五：目标驱动、变形多智能体系统（p23）

智能系统将**不再依赖显式编程**，而是根据用户声明的目标自主实现——用户只需提出期望结果，系统就能自动规划并达成。这标志着**变形多智能体系统**的诞生，具备个体和整体自我优化能力。该系统是**动态实体而非单一智能体**：能分析自身表现、动态调整多智能体结构，按需创建、复制或移除智能体，组建最优团队。

> [!note] 假设五的进化层级
> - **架构级修改**：个体智能体可重写自身代码、重构内部结构
> - **指令级修改**：系统持续自动优化提示与上下文工程，无需人工干预

> [!info] 假设五的运作示例（原文）
> 创业者只需声明目标：「打造成功的手工咖啡电商」。系统无需额外编程即可启动：先生成「市场调研」和「品牌建设」Agent；根据初步结果再移除品牌智能体，新增「Logo 设计」「网店平台」「供应链」三个专业智能体，并不断优化各自的提示。若网店智能体成为瓶颈，系统会**将其复制为三个并行智能体**分别负责网站不同部分，**实时重构团队**以实现目标。

### 前言参考文献（p24）

- Cloudera, Inc. – 96% 的企业正在增加智能体的使用（cloudera.com）
- 自主生成式智能体 – 德勤（deloitte.com）
- 全球智能体市场规模、趋势与预测 2025–2034 – Market.us（market.us）

### 总结（p24）

智能体是从传统模型跃升的自主系统，能感知、规划、行动以实现目标。技术演进从单一工具型迈向复杂协作型多智能体系统。未来通才型、个性化甚至具身化智能体将成为经济参与者，向自我优化、目标驱动系统重大转变。

> [!question] 自测
> 1. 智能体与传统软件在「执行方式/决策/目标」上的三点根本区别是什么？
> 2. Level 0→3 各自靠什么能力「升级」？Level 1 与 Level 2 的分水岭是什么？
> 3. 为什么本书强调「模式」而非「框架」？
> 4. 上下文工程在 Level 2 中扮演什么角色？

---

## 第 1 章：提示链（Prompt Chaining）（p25）

> [!abstract] 本模式主线
> **意图**：用「分而治之」把复杂任务拆成一系列更小、更易管理的子任务，每个子任务用专门提示单独处理，**前一步输出作为下一步输入**，形成链式依赖。亦称「流水线（Pipeline）」模式。它是构建多步智能体的**基础技术**。

### 1.1 提示链模式概述（p25）

**为什么不用单一提示**：对多层次任务，单一复杂提示往往低效，模型容易：
- 忽略部分指令、丢失上下文
- 错误累积（前错后错）
- 上下文窗口不足
- 出现幻觉

> [!note] 关键结论：提示链的价值
> 顺序拆解带来**模块化与清晰性**——每步可针对问题某一方面精细优化，整体更健壮、易解释、易调试；每步输出作为下一步输入建立**依赖链**，使 LLM 在前一步基础上不断完善理解。且每一步都可与外部系统/API/数据库交互（见 **工具使用（函数调用）**、**知识检索（RAG）**）。

**结构化输出的重要性**：提示链可靠性高度依赖步骤间数据完整性。若某步输出模糊/格式不规范，后续提示可能因输入错误失败。建议指定结构化格式（**JSON / XML**）。

```json
{
  "trends": [
    { "trend_name": "AI 驱动个性化",
      "supporting_data": "73% 消费者更愿意与使用个人信息提升购物体验的品牌合作。" },
    { "trend_name": "可持续与口碑",
      "supporting_data": "带ESG 标签产品销量五年增长28%，无ESG 标签产品增长20%。" }
  ]
}
```

> [!tip] 定位
> 结构化格式确保数据可被机器精确解析并传递至下一步，减少自然语言理解带来的错误——是构建多步 LLM 系统的关键。可为每步分配不同角色（如「市场分析师」「文档专家」）。

### 1.2 实践应用与场景（p26-28）

| 场景 | 链式拆解示例 |
|---|---|
| 信息处理流程 | 提取文本 → 摘要 → 提取实体（姓名/日期/地点）→ 查内部库 → 生成报告 |
| 复杂问答 | 识别子问题 → 检索原因 → 检索政策应对 → 综合成答案（如「1929 崩盘原因及政府应对」） |
| 数据提取与转换 | 提取字段 → 校验 → **条件重试**（缺失/错误则带失败上下文重提）→ 输出结构化 |
| 内容生成 | 生成主题 → 选定 → 大纲 → 分段撰写（带前段上下文）→ 审阅优化 |
| 有状态对话 | 每轮识别意图/实体 → 更新状态 → 基于状态回复，利用累积历史 |
| 代码生成与优化 | 需求→伪代码→初稿→查错→重写→补文档/测试 |
| 多模态多步推理 | 图内提取文本 → 关联标签 → 结合表格解释输出 |

> [!note] 重要组合：链式依赖 + 并行采集
> 自动化研究智能体常**先并行采集**大量文章（见 **并行化**），完成后**顺序合并 → 综合成初稿 → 最终审阅**。后续阶段依赖前序结果，正是提示链发挥作用之处。即「并行数据采集 + 链式综合优化」混合架构。

### 1.3 实战代码示例（LangChain LCEL）（p29-30）

两步链：①从非结构化文本提取技术规格 → ②转为 JSON。

```python
import os
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

llm = ChatOpenAI(temperature=0)

# --- 提示1：信息提取 ---
prompt_extract = ChatPromptTemplate.from_template(
    "请从以下文本中提取技术规格：\n\n{text_input}"
)
# --- 提示2：转为JSON ---
prompt_transform = ChatPromptTemplate.from_template(
    "请将以下技术规格转为JSON 格式，包含'cpu'、'memory' 和'storage' 三个键：\n\n{specifications}"
)

# --- 用LCEL 构建链 ---
extraction_chain = prompt_extract | llm | StrOutputParser()

full_chain = (
    {"specifications": extraction_chain}
    | prompt_transform
    | llm
    | StrOutputParser()
)

input_text = "新款笔记本配备3.5GHz 八核处理器、16GB 内存和1TB NVMe SSD。"
final_result = full_chain.invoke({"text_input": input_text})
print(final_result)
```

> [!note] 代码结构解析
> `extraction_chain` 负责提取；`full_chain` 用提取结果作为转换提示的 `specifications` 变量（用字典 `{"specifications": extraction_chain}` 把上一步输出映射到下一步输入）。`StrOutputParser()` 将 LLM 消息转为字符串。安装：`pip install langchain langchain-community langchain-openai langgraph`。

### 1.4 上下文工程与提示工程（p30-31）

| 概念 | 范围 | 核心 |
|---|---|---|
| 提示工程 | 仅优化用户**即时问题**的表达 | 单条提示怎么写 |
| 上下文工程 | 为模型构建**完整信息环境**（系统提示 + 检索文档 + 工具输出 + 用户身份/历史/环境状态） | 「模型知道什么、何时知道、如何利用」 |

> [!note] 关键结论
> 模型输出质量更多取决于**所提供的丰富上下文**，而非模型架构本身。即使模型再先进，若上下文有限或构建不当，性能也受限。可用 Google Vertex AI Prompt Optimizer 以样例输入+评估指标自动优化上下文（反馈循环），无需手动重写。这是把无状态聊天机器人升级为情境感知系统的关键。

### 1.5 一图速览 / 关键要点（p31-32）

> [!tip] 经验法则（何时用提示链）
> 当任务**过于复杂、含多阶段处理、需在步骤间调用外部工具，或需构建多步推理/状态管理的智能体**时采用。

- 提示链 = 分而治之，每步链条含一次 LLM 调用或处理逻辑，以上一步输出为输入。
- 显著提升复杂交互的可靠性与可管理性。
- LangChain/LangGraph、Google ADK 等提供多步序列的定义/管理/执行工具。

### 1.6 与其他模式对比

| 维度 | 提示链 | **路由** | **并行化** |
|---|---|---|---|
| 控制流 | 固定**线性/顺序** | 条件**分支** | 同一步骤**并发** |
| 依赖 | 强顺序依赖（前→后） | 互斥选择一条路径 | 步骤间无依赖、可同时跑 |
| 适用 | 任务天然有先后次序 | 输入决定走哪条路径 | 可独立求解再合并 |
| 易错点 | 任一步错误向后传播 | 分类错误导致走错路径 | 结果合并/一致性 |

> [!question] 自测
> 1. 提示链相比单一提示解决了哪五类问题？
> 2. 为什么提示链强烈建议每步用 JSON/XML 结构化输出？
> 3. 「并行采集 + 链式综合」混合架构为何常见？
> 4. 上下文工程相比提示工程多了哪几类信息？


### 1.7 总结（p33）

> [!abstract] 提示链的价值定位
> 把复杂问题拆解为一系列更简单、易管理的子任务，为引导大语言模型提供**稳健框架**。「分而治之」让模型每次专注单一操作，显著提升输出的**可靠性和可控性**。作为**基础模式**，它支撑构建具备多步推理、工具集成和状态管理能力的高级智能体；掌握提示链，是打造复杂流程执行与上下文感知系统的关键。

### 1.8 参考文献（p33）

- LangChain LCEL 文档 - python.langchain.com
- LangGraph 文档 - langchain-ai.github.io
- Prompt Engineering Guide: Chaining Prompts - promptingguide.ai
- OpenAI API 文档：通用提示概念 - platform.openai.com
- Crew AI 文档：任务与流程 - docs.crewai.com
- Google AI 开发者提示指南 - cloud.google.com
- Vertex Prompt Optimizer - cloud.google.com

> [!tip] 延伸思考
> 提示链是后续所有「有状态/有循环」模式的退化情形：把 [[路由]] 的条件去掉就是链，给链加循环就是 [[反思]]，把链按依赖切成互不相关的分支就是 [[并行化]]。

---

## 第 2 章：路由（Routing）（p34）

> [!abstract] 本模式主线
> **意图**：为智能体操作框架引入**条件逻辑**，使其从固定执行路径转变为「动态评估特定标准、从一组可能后续动作中选择」的模式。即根据环境状态/用户输入/前序结果，把控制流导向不同的专用函数、工具或子流程。

### 2.1 路由模式概述（p34-35）

顺序处理（**提示链**）适合确定性线性工作流，但**自适应响应场景适用性有限**。路由解决「在多个潜在动作间仲裁」的需求。例：客服智能体先分类查询意图，再导向：
- 「查询订单状态」→ 订单数据库子链
- 「产品信息」→ 产品目录检索子链
- 「技术支持」→ 故障排查/升级人工链
- 「不明确」→ 澄清意图子链

**四种路由实现方式对比**：

| 实现方式 | 机制 | 优点 | 缺点 | 适用 |
|---|---|---|---|---|
| 基于 LLM | 提示模型输出类别标识符（如「订单状态/产品信息/技术支持/其他」） | 灵活、语义理解强 | 有推理成本、可能不稳定 | 意图复杂、需理解语义 |
| 基于嵌入 | 查询转向量，与各类路径嵌入比对，取最相似 | 语义路由、无需关键词 | 需向量库、阈值调参 | 语义相似度决策 |
| 基于规则 | if-else / switch-case，按关键词/模式/结构化数据 | 快、确定、零推理成本 | 难处理复杂/新颖输入 | 输入规整、可枚举 |
| 基于 ML 模型 | 在标注数据上微调的判别分类器（权重编码路由逻辑） | 可控、可规模化 | 需标注数据训练 | 大规模、稳定分布 |

> [!note] 关键结论
> - LLM 路由与 ML 路由区别：ML 路由的决策组件是**微调判别模型**（推理时不跑生成提示），LLM 仅可用于**生成合成训练数据**，不参与实时路由。
> - 路由机制可出现在智能体周期的**多个阶段**：初始任务分类、处理链中途决定后续动作、子流程中选最合适工具。
> - LangGraph 基于状态的图架构适合「按累积状态决策」的复杂路由；Google ADK 提供结构化组件便于实现路由逻辑。

### 2.2 实践应用与场景（p35-36）

- **人机交互**（虚拟助手/AI 教师）：解析意图 → 调检索工具 / 升级人工 / 按表现选下一课程模块。
- **自动化数据/文档处理**：按内容/元数据/格式分类分发邮件、工单、API 数据 → 销售线索导入 / JSON·CSV 转换 / 紧急升级。
- **复杂系统高级调度器**：研究系统由检索/摘要/分析智能体组成，路由器按当前目标分配任务；AI 编程助手先识别语言与意图（调试/解释/翻译）再交对应工具。

> [!tip] 定位
> 路由把智能体从「静态执行者」变为「能按变化条件决策的动态系统」，是构建功能多样、上下文感知系统的基础。

### 2.3 实战代码示例（LangChain：RunnableBranch）（p36-38）

```python
from langchain_google_genai import ChatGoogleGenerativeAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnablePassthrough, RunnableBranch

llm = ChatGoogleGenerativeAI(model="gemini-2.5-flash", temperature=0)

def booking_handler(request: str) -> str:
    return f"预订处理器已处理请求：'{request}'。结果：模拟预订动作。"
def info_handler(request: str) -> str:
    return f"信息处理器已处理请求：'{request}'。结果：模拟信息检索。"
def unclear_handler(request: str) -> str:
    return f"协调者无法委托请求：'{request}'。请补充说明。"

coordinator_router_prompt = ChatPromptTemplate.from_messages([
    ("system", """分析用户请求，判断应由哪个专属处理器处理。
- 若请求涉及预订机票或酒店，输出'booker'。
- 其他一般信息问题，输出'info'。
- 若请求不明确或不属于上述类别，输出'unclear'。
只输出一个词：'booker'、'info' 或'unclear'。"""),
    ("user", "{request}")
])

coordinator_router_chain = coordinator_router_prompt | llm | StrOutputParser()

branches = {
    "booker": RunnablePassthrough.assign(output=lambda x: booking_handler(x['request']['request'])),
    "info":   RunnablePassthrough.assign(output=lambda x: info_handler(x['request']['request'])),
    "unclear": RunnablePassthrough.assign(output=lambda x: unclear_handler(x['request']['request'])),
}
delegation_branch = RunnableBranch(
    (lambda x: x['decision'].strip() == 'booker', branches["booker"]),
    (lambda x: x['decision'].strip() == 'info',   branches["info"]),
    branches["unclear"]  # 默认分支
)
coordinator_agent = {
    "decision": coordinator_router_chain,
    "request": RunnablePassthrough()
} | delegation_branch | (lambda x: x['output'])
```

> [!note] 代码结构解析
> `coordinator_router_chain` 用 LLM 把请求分类为 `booker/info/unclear`；`RunnableBranch` 按分类委托给对应处理函数。`coordinator_agent` 先路由再交选定处理器。这模拟了多智能体框架中「协调者按意图委托任务」的**基本委托模式**。

### 2.4 实战代码示例（Google ADK：Auto-Flow）（p38-41）

ADK 路由通常通过定义一组代表智能体功能的「**工具**」实现，查询由底层模型匹配到合适工具，框架内部自动完成路由。

```python
import uuid
from google.adk.agents import Agent
from google.adk.runners import InMemoryRunner
from google.adk.tools import FunctionTool
from google.genai import types

def booking_handler(request: str) -> str:
    """处理机票和酒店预订请求。"""
    return f"已模拟处理预订请求：'{request}'。"
def info_handler(request: str) -> str:
    """处理一般信息请求。"""
    return f"信息请求：'{request}'。结果：模拟信息检索。"

booking_tool = FunctionTool(booking_handler)
info_tool    = FunctionTool(info_handler)

booking_agent = Agent(name="Booker", model="gemini-2.0-flash",
    description="专门处理机票和酒店预订请求，通过booking tool 实现。",
    tools=[booking_tool])
info_agent = Agent(name="Info", model="gemini-2.0-flash",
    description="专门提供一般信息和答疑，通过info tool 实现。",
    tools=[info_tool])

coordinator = Agent(
    name="Coordinator", model="gemini-2.0-flash",
    instruction=("你是主协调者，只负责分析用户请求并委托给合适的专用智能体。不要直接回答用户。\n"
        "- 任何涉及机票或酒店预订的请求，委托给'Booker' 智能体。\n"
        "- 其他一般信息问题，委托给'Info' 智能体。"),
    description="负责将用户请求路由到正确专用智能体的协调者。",
    sub_agents=[booking_agent, info_agent])
# 执行：InMemoryRunner(coordinator) + runner.run(...) 提取 event.is_final_response()；ADK 的 Auto-Flow 按 sub_agents 自动委托
```

> [!note] 两种实现风格对比
> - **LangGraph / LangChain**：图结构适合复杂多步流程的**显式状态与转换定义**（开发者写分支逻辑）。
> - **Google ADK**：侧重**能力（工具）定义**，由框架**自动路由**（Auto-Flow），适合动作明确的智能体——协调者只给指令，不选代码路径。

### 2.5 一图速览 / 关键要点（p41-42）

> [!tip] 经验法则（何时用路由）
> 当智能体需根据**用户输入或当前状态**在多个不同工作流/工具/子智能体间做选择时。适用于需对请求分流或分类的应用（如客服机器人区分销售/技术支持/账户管理）。

- 路由使智能体可根据条件动态决策下一步流程，突破线性执行限制。
- 路由逻辑可用 LLM、规则、嵌入相似度实现。
- 框架提供结构化路由定义与管理，架构风格各异。

### 2.6 与其他模式对比

| 维度 | 路由 | **提示链** | **多智能体协作** |
|---|---|---|---|
| 核心 | 单点**分类/分流** | 线性串联 | 多角色**持续协作** |
| 下游 | 选一条路径/一个处理器 | 固定后续步骤 | 多个智能体往复交互 |
| 关系 | 一对多「选择器」 | 一对一「传送带」 | 多对多「团队」 |

> [!question] 自测
> 1. 四种路由实现（LLM/嵌入/规则/ML）各自的优缺点与适用场景？
> 2. 基于 LLM 的路由与基于 ML 模型的路由在「实时决策组件」上有何本质区别？
> 3. LangChain RunnableBranch 与 Google ADK Auto-Flow 的路由风格差异？
> 4. 路由应在智能体周期的哪些阶段出现？


### 2.7 总结（p42）

> [!abstract] 为什么路由是「动态化」的第一步
> 通过实现路由，智能体**不仅能超越简单线性流程，还能智能决策如何处理信息、响应用户输入、调用工具或子智能体**。可用在客服机器人、复杂数据处理流程等多领域——**分析输入并有条件地引导工作流，是应对真实任务多样性的基础**。

两种框架的风格差异（原文归纳）：**LangGraph** 的图结构适合复杂多步流程的**显式状态与转换**定义；**Google ADK** 则侧重**能力（工具）定义，由框架自动路由**，适合动作明确的智能体。掌握路由，是打造能根据上下文提供定制响应或动作的智能体应用的核心能力。

### 2.8 参考资料（p43）

- LangGraph 文档 - langchain.com
- Google Agent Developer Kit 文档 - google.github.io

> [!question] 自测
> 何时四种路由实现（LLM / 嵌入相似度 / 规则 / 机器学习分类器）各自最优？请各举一个成本敏感场景与一个准确率敏感场景。

---

## 第 3 章：并行化（Parallelization）（p44）

> [!abstract] 本模式主线
> **意图**：同时执行多个组件（LLM 调用、工具使用、甚至整个子智能体），而非等待上一步完成再开始下一步。通过识别流程中**彼此无依赖**的部分并并发执行，大幅缩短整体耗时——尤其在涉及外部服务（API/数据库）延迟时收益显著。综合/合并步骤**通常仍是串行的**（需等待并行完成）。

### 3.1 并行化模式概述（p44-45）

> [!note] 核心思想
> 串行研究流程：搜索 A → 总结 A → 搜索 B → 总结 B → 综合。并行流程：同时搜索 A/B → 同时总结 A/B → 综合（串行）。**识别无依赖部分并发执行**是关键。

框架支持：
- **LangChain LCEL**：用 `RunnableParallel` 将多个 runnable 组合成字典/列表，运行时并发执行。
- **LangGraph**：图结构中多个无直接依赖节点可由同一节点并发启动，结果在汇聚节点整合。
- **Google ADK**：原生支持智能体并行执行（`ParallelAgent`），多智能体同时运行而非串行。

### 3.2 实践应用与场景（p45-46）

| 场景 | 并行任务 | 优势 |
|---|---|---|
| 信息收集与调研 | 同时搜新闻/拉股票/查社交/查库 | 更快获得全面视角 |
| 数据处理与分析 | 情感分析/关键词提取/分类/紧急识别 并发 | 快速多维度分析 |
| 多 API/工具交互 | 同时查机票/酒店/活动/餐厅 | 更快生成完整方案 |
| 多组件内容生成 | 同时生成主题/正文/图/CTA | 高效组装 |
| 验证与校验 | 邮箱格式/手机号/地址/敏感词 并发 | 更快反馈有效性 |
| 多模态处理 | 同时分析文本情感与图片物体 | 更快整合多模态洞察 |
| A/B 测试/多方案 | 不同 prompt/模型生成多标题 | 快速对比选优 |

### 3.3 实战代码示例（LangChain LCEL：RunnableParallel）（p47-49）

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import Runnable, RunnableParallel, RunnablePassthrough

llm = ChatOpenAI(model="gpt-4o-mini", temperature=0.7)

summarize_chain: Runnable = ChatPromptTemplate.from_messages([
    ("system", "请简明扼要地总结以下主题："), ("user", "{topic}")]) | llm | StrOutputParser()
questions_chain: Runnable = ChatPromptTemplate.from_messages([
    ("system", "请针对以下主题生成三个有趣的问题："), ("user", "{topic}")]) | llm | StrOutputParser()
terms_chain: Runnable = ChatPromptTemplate.from_messages([
    ("system", "请从以下主题中提取5-10 个关键词，用逗号分隔："), ("user", "{topic}")]) | llm | StrOutputParser()

# 1. 并行任务块；RunnablePassthrough 保留原始 topic
map_chain = RunnableParallel({
    "summary": summarize_chain,
    "questions": questions_chain,
    "key_terms": terms_chain,
    "topic": RunnablePassthrough(),
})
# 2. 汇总 prompt 整合并行结果
synthesis_prompt = ChatPromptTemplate.from_messages([
    ("system", "根据以下信息：\n摘要：{summary}\n相关问题：{questions}\n关键词：{key_terms}\n请综合生成完整答案。"),
    ("user", "原始主题：{topic}")])
# 3. 完整链
full_parallel_chain = map_chain | synthesis_prompt | llm | StrOutputParser()

await full_parallel_chain.ainvoke("太空探索的历史")
```

> [!note] 代码结构解析
> `RunnableParallel` 把三条链打包并发执行；`RunnablePassthrough()` 保留原始 `topic` 一并传下游；最终 `synthesis_prompt` 整合三者结果。注意：`asyncio` 提供的是**并发而非真并行**（事件循环在等待网络时空闲切换，仍受 GIL 单线程限制）——但对外却表现为「同时推进」。

### 3.4 实战代码示例（Google ADK：ParallelAgent + SequentialAgent）（p49-52）

```python
from google.adk.agents import LlmAgent, ParallelAgent, SequentialAgent
from google.adk.tools import google_search
GEMINI_MODEL = "gemini-2.0-flash"

researcher_agent_1 = LlmAgent(name="RenewableEnergyResearcher", model=GEMINI_MODEL,
    instruction="调研'可再生能源最新进展'，使用Google Search 工具。请简明总结关键发现（1-2 句），只输出摘要。",
    description="调研可再生能源。", tools=[google_search], output_key="renewable_energy_result")
researcher_agent_2 = LlmAgent(name="EVResearcher", model=GEMINI_MODEL,
    instruction="调研'电动汽车技术最新进展'...只输出摘要。", description="调研电动汽车技术。",
    tools=[google_search], output_key="ev_technology_result")
researcher_agent_3 = LlmAgent(name="CarbonCaptureResearcher", model=GEMINI_MODEL,
    instruction="调研'碳捕集方法现状'...只输出摘要。", description="调研碳捕集方法。",
    tools=[google_search], output_key="carbon_capture_result")

# 2. 并行运行三位调研员
parallel_research_agent = ParallelAgent(name="ParallelWebResearchAgent",
    sub_agents=[researcher_agent_1, researcher_agent_2, researcher_agent_3],
    description="并行运行多个调研智能体，收集信息。")
# 3. 合并智能体（基于各 output_key 整合，严格只基于输入摘要）
merger_agent = LlmAgent(name="SynthesisAgent", model=GEMINI_MODEL,
    instruction="将以下调研摘要合成为结构化报告...（读取 {renewable_energy_result}/{ev_technology_result}/{carbon_capture_result}）",
    description="整合并行智能体的调研结果。")
# 4. 串行总控：先并行调研，再合并
sequential_pipeline_agent = SequentialAgent(name="ResearchAndSynthesisPipeline",
    sub_agents=[parallel_research_agent, merger_agent])
root_agent = sequential_pipeline_agent
```

> [!note] 关键结论
> ADK 用 `ParallelAgent` 并发运行子智能体，各结果存入 **session state 的 `output_key`**；`SequentialAgent` 先并行调研再合并。整体是「并行采集 + 链式综合」的典型组合（呼应第 1 章）。

### 3.5 一图速览 / 关键要点（p52-53）

> [!warning] 代价权衡
> 并发/并行架构会**增加设计、调试和日志等开发复杂度与成本**。纯串行总耗时 = 各任务之和；并行将依赖部分重叠，但需处理**结果合并与一致性**。

> [!tip] 经验法则（何时用并行化）
> 当流程包含多个**可独立运行**的操作（多 API 拉取、数据分块处理、多内容生成）时采用。

- `RunnableParallel` 是 LCEL 并行运行多个 runnable 的关键构造。
- Google ADK 可通过 LLM 驱动的委托，让协调智能体并行处理子任务。
- 并行化 + 串行（链）+ 条件（路由）结合 → 高性能复杂任务管理系统。

### 3.6 与其他模式对比

| 维度 | **并行化** | **提示链** | **路由** |
|---|---|---|---|
| 控制流 | **并发**（无依赖步骤同时跑） | 顺序 | 条件分支 |
| 总耗时 | ≈ max(并行步) + 合并 | = Σ各步 | 取决于所选路径 |
| 典型组合 | 先并行采集 → 后链式综合 | 单一链条 | 选中一条路径 |

> [!question] 自测
> 1. 并行化中「综合/合并步骤为什么通常仍是串行的」？
> 2. LCEL 用 `RunnableParallel` 时如何把原始输入一路带到汇总步？（提示：RunnablePassthrough）
> 3. Google ADK 并行子智能体的结果靠什么机制传给合并智能体？（output_key + session state）
> 4. 并行化的主要代价是什么？


### 3.7 总结（p53）

> [!abstract] 并行化的收益与代价
> 并行化通过**同时执行独立子任务**优化计算流程，尤其适用于涉及多次模型推理或外部服务调用的复杂操作，**有效降低整体延迟**。

框架差异：**LangChain** 用 `RunnableParallel` 明确定义并行处理链；**Google ADK** 通过多智能体委托，由主协调模型分派子任务并发执行。把并行处理与**串行（链式）**和**条件（路由）**控制流结合，可构建高性能、复杂任务管理能力强的智能体系统。

### 3.8 参考资料（p53）

- LangChain Expression Language (LCEL) 文档 – 并行处理
- Google Agent Developer Kit (ADK) 文档 – 多智能体系统
- Python asyncio 官方文档

> [!warning] 易错点
> 并行不等于一定更快：① 若子任务间存在**隐式依赖**（如共享同一份 state），并行会引入竞态；② 聚合阶段（voting / merge）往往是新的瓶颈；③ 并发后日志交错，调试与可观测性成本上升。

---

## 第 4 章：反思（Reflection）（p54）

> [!abstract] 本模式主线
> **意图**：智能体对自身工作、输出或内部状态进行评估，利用评估结果提升性能或优化响应——一种**自我纠错/自我改进机制**。引入**反馈循环**：不只生成输出，还审视输出（或过程），识别问题并据此生成更优版本或调整策略。

### 4.1 反思模式概述（p54-55）

**典型流程**：
1. **执行**：完成任务/生成初始输出。
2. **评估/批判**：通常另一次 LLM 调用或规则集，检查事实准确性、连贯性、风格、完整性、是否遵循指令。
3. **反思/优化**：据批判决定改进，生成优化版/调参/修改整体计划。
4. **迭代**（可选但常见）：优化后再次执行，重复直到满意或达终止条件。

**生产者-批评者（Generator-Critic）模型**：
- **生产者智能体**：初步执行，专注内容生成（写代码/博客/计划），生成第一版。
- **批评者智能体**：不同指令与角色（「资深软件工程师」「严谨事实核查员」），按特定标准分析、发现问题、给结构化反馈。

> [!note] 关键结论
> 双智能体分工**有效避免自我评审的「认知偏差」**。批评者以全新视角专注发现错误，反馈回生产者生成更优版本。单一智能体也可自我反思，但两个专门角色通常更客观、结构化。

**与第 11 章目标设定监控结合**：目标为自我评估提供最终标准，监控跟踪进展；反思常作「纠错引擎」利用监控反馈分析偏差。
**与第 8 章记忆结合**：有对话记忆时，反思从「独立事件」变为**累积过程**——每轮迭代在前一轮基础上进步，从过去批判学习避免重复错误；无记忆时每次反思独立。

### 4.2 实践应用与场景（p55-56）

| 场景 | 反思过程 | 优势 |
|---|---|---|
| 创意写作/内容生成 | 初稿→批判流畅度/语气/清晰度→重写 | 更精致有效 |
| 代码生成与调试 | 写代码→跑测试/静态分析→改 | 更健壮完善 |
| 复杂问题求解 | 提一步方案→评估是否接近解/矛盾→回溯 | 更好导航问题空间 |
| 摘要与信息整合 | 初摘→对比原文关键点→补遗漏 | 更准确全面 |
| 规划与策略制定 | 生成计划→模拟执行/评估可行→修订 | 更有效现实 |
| 对话智能体 | 回顾历史与上条消息→确保连贯 | 更自然有效 |

> [!tip] 定位
> 反思为系统增加**元认知层**，使其从自身输出和过程学习，带来更智能、可靠、高质量结果。

### 4.3 实战代码示例（LangChain：迭代反思循环）（p57-59）

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.messages import SystemMessage, HumanMessage

llm = ChatOpenAI(model="gpt-4o", temperature=0.1)
task_prompt = "创建 calculate_factorial(n)：计算阶乘，含 docstring，处理 0!=1，负数抛 ValueError。"

max_iterations = 3
current_code = ""
message_history = [HumanMessage(content=task_prompt)]

for i in range(max_iterations):
    if i == 0:
        response = llm.invoke(message_history)          # 阶段1：生成初始代码
    else:
        message_history.append(HumanMessage(content="请根据批判意见优化代码。"))
        response = llm.invoke(message_history)          # 阶段1：据批判优化
    current_code = response.content
    message_history.append(response)

    # 阶段2：反思（批判者角色，系统提示不同）
    reflector_prompt = [
        SystemMessage(content="""你是一名资深软件工程师，精通Python。
        请根据原始任务要求严格评估代码，检查 bug、风格、遗漏边界。
        若代码完美且满足所有要求，仅回复 'CODE_IS_PERFECT'。
        否则以项目符号列表给出批判意见。"""),
        HumanMessage(content=f"原始任务：\n{task_prompt}\n\n待审查代码：\n{current_code}")]
    critique = llm.invoke(reflector_prompt).content
    if "CODE_IS_PERFECT" in critique:                  # 阶段3：停止条件
        break
    message_history.append(HumanMessage(content=f"上次代码批判意见：\n{critique}"))
```

> [!note] 代码结构解析
> `max_iterations=3` 控制上限；首轮生成、后续轮据批判优化；批判者以「资深软件工程师」系统提示审查，回复 `CODE_IS_PERFECT` 即终止。每步维护**对话历史**保证生成/反思阶段有完整上下文。

### 4.4 实战代码示例（Google ADK：SequentialAgent 生成-批判）（p59-60）

```python
from google.adk.agents import SequentialAgent, LlmAgent

generator = LlmAgent(name="DraftWriter", description="根据主题生成初稿内容。",
    instruction="写一段简短、信息丰富的主题段落。", output_key="draft_text")
reviewer = LlmAgent(name="FactChecker", description="审查文本的事实准确性并给出结构化批判。",
    instruction="""你是一名严谨的事实核查员。
    1. 阅读状态键 'draft_text' 中的文本。
    2. 仔细核查所有事实性表述。
    3. 最终输出必须为包含两个键的字典：
       - 'status'：'ACCURATE' 或 'INACCURATE'
       - 'reasoning'：清晰解释判断，有问题需具体说明。""",
    output_key="review_output")

review_pipeline = SequentialAgent(name="WriteAndReview_Pipeline", sub_agents=[generator, reviewer])
# 1. generator -> state['draft_text']；2. reviewer 读取并输出字典 -> state['review_output']
# 注意：ADK 还可用 LoopAgent 实现循环反思
```

### 4.5 一图速览 / 关键要点（p60-62）

> [!warning] 重要权衡
> - 迭代每次优化都需新 LLM 调用 → **成本与延迟增加**，不适合时效性要求高的场景。
> - **内存消耗较大**：每次迭代扩展对话历史（初始输出+批判+优化），有上下文窗口溢出/API 限流风险。

> [!tip] 经验法则（何时用反思）
> 当最终输出的**质量、准确性和细节比速度和成本更重要**时优先采用。生成高质量长文、代码编写调试、详细规划等。任务需高客观性或专业评估时，建议采用**独立批评者智能体**。

- 核心优势：迭代自我纠错，提升质量/准确性/复杂指令遵循度。
- 生产者-批评者模型提升客观性与结构化反馈。
- 完整迭代反思需有状态工作流（如 LangGraph）；单步反思可用 LCEL；ADK 用顺序工作流 + `LoopAgent` 循环。

### 4.6 与其他模式对比

| 维度 | **反思** | **提示链** | **规划** |
|---|---|---|---|
| 核心 | **反馈循环**（生成→批判→优化） | 单向顺序传递 | 先规划再执行 |
| 是否回头 | 是，可能多轮重写 | 否，前向 | 视规划粒度 |
| 成本 | 高（多次调用） | 中 | 中-高 |

> [!question] 自测
> 1. 反思典型四步流程是什么？停止条件如何设计？
> 2. 为什么推荐「生产者-批评者」双智能体而非单智能体自我反思？
> 3. 反思与第 8 章记忆结合后为何从「独立事件」变为「累积过程」？
> 4. 反思模式的主要代价（至少两点）？


### 4.7 总结（p62）

反思模式提供关键的**自我纠错机制**，实现超越单次执行的迭代优化。核心是一个循环：**生成输出 → 按特定标准评估 → 用评估结果生成优化版本**。评估可由智能体自评，也可由**独立批评者智能体**完成——这是该模式中重要的架构选择。

> [!note] 工程形态
> 完整的多步反思需要**健壮的状态管理架构**（如 LangGraph），但其核心原理可通过**单次「生成-批判-优化」循环**高效演示。作为控制结构，反思可与 [[提示链]]、[[并行化]]、[[路由]] 等基础模式组合，构建更健壮、功能更复杂的智能体系统。

### 4.8 参考资料（p62）

- 训练语言模型自我纠错的强化学习方法 - arxiv.org
- LangChain Expression Language (LCEL) 文档 - python.langchain.com

> [!question] 自测
> 「检查你的工作」与「内部批评者」两类反思在**成本、客观性、适用场景**上的差异？什么情况下应该把它们叠加使用？

---

## 第 5 章：工具使用（函数调用）（p64）

> [!abstract] 本模式主线
> **意图**：通过「函数调用」机制让智能体与外部 API、数据库、服务甚至执行代码交互。LLM 根据用户请求或任务状态，**决定何时以及如何调用特定外部函数**。这是连接 LLM 推理能力与丰富外部功能的技术桥梁，使智能体突破训练数据限制。

### 5.1 工具使用模式概述（p64-65）

**典型六步流程**：
1. **工具定义**：向 LLM 描述外部函数（用途、名称、参数类型及说明）。
2. **LLM 决策**：据请求与可用工具判断是否需调用。
3. **函数调用生成**：若决定调用，生成结构化输出（通常 JSON）指定工具名与参数。
4. **工具执行**：框架/编排层拦截结构化输出，实际执行外部函数。
5. **观察/结果**：执行输出返回给智能体。
6. **LLM 处理**（可选但常见）：将工具输出作为上下文，生成最终回复或决定下一步（可能再调工具/反思/直接答复）。

> [!note] 关键结论：函数调用 vs 工具调用
> 「函数调用」描述调用特定预定义代码函数；更广义的「工具调用」更具包容性——工具可以是复杂 API 接口、数据库请求、甚至**面向其他智能体的指令**。主智能体可把数据分析委托给专门「分析智能体」。以「工具调用」视角更能体现智能体作为数字资源与其他智能实体**编排者**的潜力。

LangChain / LangGraph / Google ADK 均支持工具定义与集成，通常利用现代 LLM（Gemini、OpenAI 系列）的原生函数调用能力。

### 5.2 实践应用与场景（p65-67）

| 场景 | 工具 | 流程要点 |
|---|---|---|
| 外部信息检索 | 天气 API | 问「伦敦天气」→ LLM 识别需天气工具 → 调用 → 格式化回复 |
| 数据库/API 交互 | 库存/订单/支付 API | 问「X 有货吗」→ 调库存 API → 告知 |
| 计算与数据分析 | 计算器/股票 API/表格 | 「AAPL 价+买100股利润」→ 调股票 API+计算器 |
| 发送通讯 | 邮件 API | 「给 John 发邮件」→ 提取收件人/主题/正文 → 调用 |
| 执行代码 | 代码解释器 | 给代码问作用 → 用解释器运行分析 |
| 控制系统/设备 | 智能家居/物联网 API | 「关客厅灯」→ 调智能灯 API 传命令 |

> [!tip] 定位
> 工具使用让语言模型从「文本生成器」转变为具备**感知、推理和行动能力**的智能体（见图 1）。它是 Level 1 连接型问题解决者的核心能力（见 **前言与基础概念**）。

### 5.3 实战代码示例（LangChain：@tool + ToolCallingAgent）（p67-68）

```python
from langchain_google_genai import ChatGoogleGenerativeAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.tools import tool as langchain_tool
from langchain.agents import create_tool_calling_agent, AgentExecutor

llm = ChatGoogleGenerativeAI(model="gemini-2.0-flash", temperature=0)

@langchain_tool
def search_information(query: str) -> str:
    """根据主题提供事实信息。用于回答如'法国首都'或'伦敦天气？'等问题。"""
    simulated_results = {
        "weather in london": "伦敦当前天气多云，气温15°C。",
        "capital of france": "法国的首都是巴黎。",
        "default": f"模拟搜索'{query}'：未找到具体信息。"}
    return simulated_results.get(query.lower(), simulated_results["default"])

tools = [search_information]
if llm:
    agent_prompt = ChatPromptTemplate.from_messages([
        ("system", "你是一个乐于助人的助手。"),
        ("human", "{input}"),
        ("placeholder", "{agent_scratchpad}")])
    agent = create_tool_calling_agent(llm, tools, agent_prompt)
    agent_executor = AgentExecutor(agent=agent, verbose=True, tools=tools)
    # agent_executor.ainvoke({"input": "法国的首都是什么？"})
```

> [!note] 代码结构解析
> `@langchain_tool` 装饰器把 Python 函数暴露为工具（docstring 即工具描述，供 LLM 理解何时用）；`create_tool_calling_agent` + `AgentExecutor` 构建能决定并解析工具调用的智能体。`{agent_scratchpad}` 是存放中间推理/工具调用历史的占位符。

### 5.4 实战代码示例（CrewAI：@tool）（p68-70）

```python
from crewai import Agent, Task, Crew
from crewai.tools import tool

@tool("股票价格查询工具")
def get_stock_price(ticker: str) -> float:
    """获取指定股票代码的最新模拟价格。返回float，未找到则抛出ValueError。"""
    simulated_prices = {"AAPL": 178.15, "GOOGL": 1750.30, "MSFT": 425.50}
    price = simulated_prices.get(ticker.upper())
    if price is not None:
        return price
    raise ValueError(f"未找到'{ticker.upper()}' 的模拟价格。")

financial_analyst_agent = Agent(role='高级金融分析师', goal='使用工具分析股票数据并报告关键价格。',
    backstory="你是一名经验丰富的金融分析师...", verbose=True, tools=[get_stock_price], allow_delegation=False)
analyze_aapl_task = Task(description="苹果（AAPL）当前模拟股价是多少？请用'股票价格查询工具'查找。",
    expected_output="用一句话说明AAPL 的模拟股价，如：'AAPL 的模拟股价为$178.15。'", agent=financial_analyst_agent)
financial_crew = Crew(agents=[financial_analyst_agent], tasks=[analyze_aapl_task], verbose=True)
# financial_crew.kickoff()
```

### 5.5 实战代码示例（Google ADK：google_search / 代码执行 / Vertex AI Search）（p70-76）

```python
from google.adk.agents import Agent
from google.adk.runners import Runner
from google.adk.sessions import InMemorySessionService
from google.adk.tools import google_search
from google.adk.code_executors import BuiltInCodeExecutor

# (1) Google 搜索工具
root_agent = Agent(name="basic_search_agent", model="gemini-2.0-flash-exp",
    description="通过Google 搜索回答问题的Agent。", instruction="我可以通过搜索互联网回答你的问题。",
    tools=[google_search])

# (2) 内置代码执行（沙箱运行 Python，适合确定性计算）
code_agent = Agent(name="calculator_agent", model="gemini-2.0-flash",
    code_executor=BuiltInCodeExecutor(),
    instruction="你是一个计算器Agent。收到数学表达式时，编写并执行Python 代码计算结果。只返回最终数值。",
    description="执行Python 代码完成计算。")
# 事件可含 part.executable_code / part.code_execution_result / part.text

# (3) Vertex AI Search（企业私有数据检索 + 来源归因）
vsearch_agent = agents.VSearchAgent(name="q2_strategy_vsearch_agent",
    description="用Vertex AI Search 回答Q2 战略文档相关问题。", model="gemini-2.0-flash-exp",
    datastore_id=DATASTORE_ID, model_parameters={"temperature": 0.0})
# 流式输出支持 grounding_metadata.grounding_attributions 来源归因
```

> [!note] Vertex 扩展 vs 函数调用
> **Vertex AI 扩展**是结构化 API 封装，使模型连接外部 API 实现实时数据处理与动作执行，具备**企业级安全、数据隐私、性能保障**（代码生成运行、网站查询、私有数据分析）。其**主要优势是自动执行和企业集成**；而**函数调用需用户或客户端手动执行**。

### 5.6 一图速览 / 关键要点（p76-77）

> [!tip] 经验法则（何时用工具使用）
> 只要智能体需要突破 LLM 内部知识、与外部世界交互（实时数据、私有信息、精确计算、代码执行、系统控制），就应采用工具使用模式。

- 需定义工具并清晰描述参数，便于 LLM 理解。
- LLM 决定何时用工具并生成结构化调用请求，框架实际执行并返回结果。
- 工具使用是构建能执行现实动作、提供最新信息智能体的关键。

### 5.7 与其他模式对比

| 维度 | **工具使用（函数调用）** | **路由** | **模型上下文协议（MCP）** |
|---|---|---|---|
| 核心 | LLM 主动**调用外部能力** | 按条件**选路径** | 标准化**工具/资源暴露协议** |
| 关系 | 路由可把请求导向含工具链的路径；MCP 是第 10 章专讲的工具标准化协议 | — | MCP 是工具使用的「接口标准」层 |

> [!question] 自测
> 1. 工具使用六步流程是什么？哪一步是「可选但常见」？
> 2. 「函数调用」与广义「工具调用」的区别？工具还可以是什么？
> 3. LangChain 中 `@tool` 装饰器的作用是什么？docstring 承担什么角色？
> 4. Vertex AI 扩展相比函数调用的核心优势？


### 5.8 总结（p76）

> [!abstract] 工具使用是扩界的关键
> 让模型能与外部软件和数据源接口，智能体就能**执行动作、计算和信息检索**。过程始于模型判断需要时**生成结构化请求**调用外部工具。

LangChain、Google ADK、Crew AI 等框架提供工具集成的**结构化抽象和组件**，简化工具规范暴露与调用请求解析，助力开发能与外部数字环境交互的智能体系统。

### 5.9 参考文献（p76）

- LangChain 文档（工具） - python.langchain.com
- Google Agent Developer Kit (ADK) 文档（工具） - google.github.io
- OpenAI 函数调用文档 - platform.openai.com
- CrewAI 文档（工具） - docs.crewai.com

> [!warning] 三大挑战（FAQ 已强调）
> ① **错误处理**：工具失败/超时/异常数据；② **安全性**：可执行类工具需权限控制与人工审批；③ **提示设计**：要能生成正确格式的调用（函数名 + 参数）。三者都落在 **agent runtime** 而非模型里。

---

## 第 6 章：规划（Planning）（p77）

> [!abstract] 本模式主线
> **意图**：智能体/系统能制定一系列行动，从**初始状态**逐步迈向**目标状态**。把智能体视为「委托复杂目标的专家」——你定义「做什么」（目标+约束），而非「怎么做」。核心任务是自主制定通往目标的路径。

### 6.1 规划模式概述（p77）

> [!note] 关键结论：适应性是显著特征
> 初始计划只是**起点而非死板剧本**。真正能力在于**根据新信息调整方向、灵活应对障碍**——如首选场地不可用，优秀智能体不会直接失败，而是重新评估、制定新计划（建议替代场地/调整日期）。

> [!warning] 灵活性与可预测性的权衡
> 动态规划是特定工具，**并非万能**。当解决路径**已知且可重复**时，约束智能体按预定固定流程执行更有效——限制自主性、减少不确定性与不可预测行为，确保结果可靠一致。**是否采用规划智能体，关键在于「怎么做」需不需要探索，还是已经明确。**

### 6.2 实践应用与场景（p77-78）

- **流程自动化**：编排复杂工作流（如员工入职：建账号→分配培训→协调各部门），按逻辑顺序执行、管理依赖。
- **机器人与自主导航**：状态空间遍历，生成路径/行动序列（初始→目标），优化时间/能耗，遵守避障/交通规则。
- **结构化信息合成**：生成复杂报告时分阶段（信息收集→摘要→结构化→迭代完善）。
- **多步骤客户支持**：制定并执行系统化诊断、解决、升级流程。

> [!tip] 定位
> 规划让智能体超越简单反应，具备**面向目标的行为**，为解决需一系列相互依赖操作的问题提供逻辑框架。

### 6.3 实战代码示例（CrewAI：先计划再写）（p78-79）

```python
from crewai import Agent, Task, Crew, Process
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(model="gpt-4-turbo")
planner_writer_agent = Agent(role='文章规划与写作专家',
    goal='规划并撰写指定主题的简明、吸引人的摘要。',
    backstory='你是一名资深技术写手和内容策略师，写作前先制定清晰可执行的计划。',
    verbose=True, allow_delegation=False, llm=llm)

topic = "强化学习在AI 中的重要性"
high_level_task = Task(
    description=(f"1. 针对主题'{topic}'制定摘要的要点计划（项目符号列表）。\n"
                 f"2. 根据计划撰写约200 字的摘要。"),
    expected_output=("最终报告包含两部分：\n### 计划\n- 摘要主要观点的项目符号列表。\n### 摘要\n- 主题的简明、结构化总结。"),
    agent=planner_writer_agent)
crew = Crew(agents=[planner_writer_agent], tasks=[high_level_task], process=Process.sequential)
# crew.kickoff()
```

### 6.4 实战：Google Deep Research（p79-81）

多步骤智能体管道，动态迭代调用 Google 搜索系统性探索复杂主题：
- 首先将用户请求**拆解为多点研究计划并展示给用户审核修改**（协同规划）。
- 计划确认后启动迭代搜索与分析循环：不仅执行预设搜索，还**根据收集信息动态调整查询**，主动发现知识空缺、验证数据点、解决矛盾。
- 异步管理流程抵抗单点故障（分析数百来源时），用户可离开后收通知；可整合用户私有文档（内部+网络融合）。
- 最终输出**结构化多页报告**，含音频概览、图表、原始引用链接（透明可追溯）。

> [!info] 建议复习原书图表：图 1（p80）— Deep Research 生成的执行计划；图 2/3（p81-82）— 执行计划示例与最终输出
> 核心结论：把简单查询转化为**全面、系统化的知识成果**；自动化迭代搜索与筛选（人工研究核心瓶颈）显著降低时间与资源消耗。

### 6.5 实战：OpenAI Deep Research API（p81-83）

```python
from openai import OpenAI
client = OpenAI(api_key="YOUR_OPENAI_API_KEY")
system_message = """你是一名专业研究员，需撰写结构化、数据驱动的报告。关注数据洞察，使用可靠来源，并在正文中插入引用。"""
user_query = "研究司美格鲁肽对全球医疗体系的经济影响。"
response = client.responses.create(
    model="o3-deep-research-2025-06-26",   # 高质量合成；o4-mini-deep-research 低延迟
    input=[{"role": "developer", "content": [{"type": "input_text", "text": system_message}]},
           {"role": "user", "content": [{"type": "input_text", "text": user_query}]}],
    reasoning={"summary": "auto"},
    tools=[{"type": "web_search_preview"}])   # 必含；可选 code_interpreter / MCP 工具
final_report = response.output[-1].content[0].text
# 引用：response.output[-1].content[0].annotations（含 title/url/start_index）
# 中间步骤：type=="reasoning"（内部计划）、"web_search_call"（实际查询）、"code_interpreter_call"
```

> [!note] 三大特点
> - **结构化带引用输出**：内嵌引用关联来源元数据，结论可验证。
> - **透明性**：公开所有中间步骤（推理/搜索查询/代码执行），便于调试——与 ChatGPT 黑箱不同。
> - **可扩展性**：支持 **模型上下文协议（MCP）**，连接私有知识库实现公私融合检索。

### 6.6 一图速览 / 关键要点（p83-85）

> [!tip] 经验法则（何时用规划）
> 当用户请求**过于复杂，无法通过单一动作或工具完成**时采用。适合自动化多步骤流程（详细研究报告、新员工入职、竞品分析）。只要任务需一系列相互依赖的操作以实现最终综合结果，都应应用规划。

- 规划使智能体将复杂目标拆为可执行的顺序化步骤。
- LLM 可根据任务描述生成逐步规划，实现自动化分解与执行。
- Google Deep Research 展示高级应用：持续信息收集 + 迭代生成调整研究计划。

### 6.7 与其他模式对比

| 维度 | **规划** | **提示链** | **反思** |
|---|---|---|---|
| 核心 | 先**动态生成计划**再执行 | 固定顺序串联 | 生成后批判优化 |
| 是否探索 | 是（「怎么做」待探索） | 否 | 否（路径已知） |
| 典型标志 | 计划可审改、可中途调整 | 步骤预先确定 | 反馈循环 |

> [!question] 自测
> 1. 规划模式「适应性」体现在哪？计划与剧本的区别？
> 2. 灵活性与可预测性如何权衡？何时反而该用固定流程而非规划智能体？
> 3. Google Deep Research 如何在规划阶段实现「协同规划」（用户参与）？
> 4. OpenAI Deep Research API 的「透明性」指什么（相比 ChatGPT 黑箱）？


### 6.8 总结（p85）

规划模式推动智能体系统**从简单反应者向战略型、目标导向执行者**转变。现代 LLM 具备把高层目标自动分解为连贯可执行步骤的核心能力：既适用于如 CrewAI 智能体制定并执行写作计划的**顺序任务**，也能扩展到更复杂、动态的系统。

**Google DeepResearch** 展示了高级应用：通过持续信息收集，**迭代生成和调整研究计划**。归根结底，规划为复杂问题**搭建了人类意图与自动化执行之间的桥梁**，使智能体能管理复杂工作流、输出全面且结构化的结果。

### 6.9 参考资料（p86）

- Google DeepResearch（Gemini 功能） - gemini.google.com
- OpenAI：Introducing Deep Research - openai.com
- Perplexity：Introducing Perplexity Deep Research - perplexity.ai

> [!tip] 组合提示
> [[规划]] 输出的结构化步骤列表，通常直接喂给 [[工具调用]]/[[并行化]] 执行；两者之间往往需要 [[人机协同]] 做计划审批。

---

## 第 7 章：多智能体协作（Multi-Agent Collaboration）（p87）

> [!abstract] 本模式主线
> **意图**：将系统结构化为多个独立且专用的智能体协作团队，解决单一智能体在复杂、多领域任务上的能力瓶颈。基于**任务分解**，把高层目标拆为子问题，分配给具备相应工具/数据/推理能力的智能体。系统高效不仅源于分工，更依赖**智能体间通信机制**（标准化协议+共享本体）。

### 7.1 多智能体协作模式概述（p87-88）

**六种协作形式**：
| 协作形式 | 说明 |
|---|---|
| 顺序交接 | 一个智能体完成→输出传给下一个（类似规划，但明确涉及不同智能体） |
| 并行处理 | 多个智能体同时处理不同部分，后续合并 |
| 辩论与共识 | 基于不同视角/信息源讨论，达成共识或更优决策 |
| 层级结构 | 管理者智能体按工具/插件能力动态分配任务给工作者并综合结果 |
| 专家团队 | 不同领域专长智能体（研究员/写作者/编辑）协作 |
| 批评-审查者 | 一组生成初稿，另一组评审政策/安全/合规/正确性/质量/目标对齐，原作者依反馈修订 |

> [!note] 关键结论
> 批评-审查者模式在**代码生成、研究写作、逻辑检查、伦理对齐**场景尤为有效——优势包括健壮性提升、质量改善、减少幻觉或错误。

### 7.2 多智能体协作：关系与通信结构（p88-89）

| 模型 | 结构 | 优势 | 挑战 |
|---|---|---|---|
| 单智能体 | 独立运行 | 简单 | 能力受限 |
| 网络型 | 去中心化点对点 | 弹性 | 通信管理/一致性难 |
| 监督者 | 专门智能体协调下属 | 层级清晰易管 | 单点故障/瓶颈 |
| 工具型监督者 | 监督者赋能而非强制 | 灵活 | 设计复杂 |
| 层级型 | 多层监督者 | 易扩展/分布式决策 | 复杂度高 |
| 定制型 | 针对问题定制 | 最灵活、可混合 | 需深入理解原理、慎设计通信/协调/涌现行为 |

> [!tip] 定位
> 模型选择应结合任务复杂度、智能体数量、自治需求、健壮性、通信开销权衡。

### 7.3 实践应用与场景（p88-89）

复杂研究分析、软件开发（需求/生成/测试/文档分工）、创意内容生成（调研/文案/设计/排期）、金融分析（抓取/情绪/技术/建议）、客户支持升级（前线→专家，基于复杂度顺序交接）、供应链优化（供应商/制造商/分销商节点协作）、网络分析与修复（自治运维分级处理）。

### 7.4 实战代码示例（CrewAI：研究员+写作者顺序协作）（p90-91）

```python
from crewai import Agent, Task, Crew, Process
from langchain_google_genai import ChatGoogleGenerativeAI

llm = ChatGoogleGenerativeAI(model="gemini-2.0-flash")
researcher = Agent(role='高级研究分析师', goal='查找并总结AI 最新趋势。',
    backstory="你是一名经验丰富的研究分析师，擅长发现关键趋势并整合信息。", verbose=True, allow_delegation=False)
writer = Agent(role='技术内容写作者', goal='根据研究结果撰写清晰易懂的博客。',
    backstory="你是一名技术写作高手，能将复杂技术转化为通俗内容。", verbose=True, allow_delegation=False)

research_task = Task(description="调研2024-2025 年AI 三大新兴趋势，关注实际应用与影响。",
    expected_output="详细总结三大AI 趋势，包括要点与来源。", agent=researcher)
writing_task = Task(description="根据研究结果撰写一篇500 字博客，内容通俗易懂。",
    expected_output="完整的500 字AI 趋势博客。", agent=writer, context=[research_task])

blog_creation_crew = Crew(agents=[researcher, writer], tasks=[research_task, writing_task],
    process=Process.sequential, llm=llm, verbose=2)
# blog_creation_crew.kickoff()  # writing_task 通过 context=[research_task] 依赖研究输出
```

### 7.5 实战代码示例（Google ADK：层级 / 循环 / 顺序 / 并行 / 智能体即工具）（p91-96）

```python
from google.adk.agents import LlmAgent, BaseAgent, LoopAgent, SequentialAgent, Agent, ParallelAgent
from google.adk.agents.invocation_context import InvocationContext
from google.adk.events import Event, EventActions
from google.adk.tools import agent_tool
from typing import AsyncGenerator

# (1) 层级：父 coordinator 通过 sub_agents 协调 greeter 与自定义 TaskExecutor
class TaskExecutor(BaseAgent):
    name: str = "TaskExecutor"; description: str = "执行预定义任务。"
    async def _run_async_impl(self, context: InvocationContext) -> AsyncGenerator[Event, None]:
        yield Event(author=self.name, content="任务成功完成。")
greeter = LlmAgent(name="Greeter", model="gemini-2.0-flash-exp", instruction="你是一名友好的问候者。")
task_doer = TaskExecutor()
coordinator = LlmAgent(name="Coordinator", model="gemini-2.0-flash-exp",
    instruction="问候时委托Greeter，执行任务时委托TaskExecutor。", sub_agents=[greeter, task_doer])
assert greeter.parent_agent == coordinator   # 父子关系成立

# (2) LoopAgent：条件终止迭代（max_iterations=10）
class ConditionChecker(BaseAgent):
    name: str = "ConditionChecker"
    async def _run_async_impl(self, context, ) -> AsyncGenerator[Event, None]:
        status = context.session.state.get("status", "pending")
        if status == "completed":
            yield Event(author=self.name, actions=EventActions(escalate=True))  # 终止循环
        else:
            yield Event(author=self.name, content="条件未满足，继续循环。")
process_step = LlmAgent(name="ProcessingStep", model="gemini-2.0-flash-exp",
    instruction="你是流程中的一步。若为最后一步，将session 状态设为'completed'。")
poller = LoopAgent(name="StatusPoller", max_iterations=10, sub_agents=[process_step, ConditionChecker()])

# (3) SequentialAgent：step1 输出存 state['data']，step2 分析
step1 = Agent(name="Step1_Fetch", output_key="data")
step2 = Agent(name="Step2_Process", instruction="分析state['data'] 信息并给出总结。")
pipeline = SequentialAgent(name="MyPipeline", sub_agents=[step1, step2])

# (4) ParallelAgent：两者并行，各自 output_key
weather_fetcher = Agent(name="weather_fetcher", model="gemini-2.0-flash-exp", instruction="获取指定地点天气。", output_key="weather_data")
news_fetcher    = Agent(name="news_fetcher",    model="gemini-2.0-flash-exp", instruction="获取指定主题头条新闻。", output_key="news_data")
data_gatherer = ParallelAgent(name="data_gatherer", sub_agents=[weather_fetcher, news_fetcher])

# (5) 智能体即工具：父 artist_agent 用 AgentTool 调用 image_generator_agent
image_generator_agent = LlmAgent(name="ImageGen", model="gemini-2.0-flash",
    description="根据详细文本提示生成图片。", instruction="使用 generate_image 工具生成图片。", tools=[generate_image])
image_tool = agent_tool.AgentTool(agent=image_generator_agent, description="用于生成图片，输入为描述性提示。")
artist_agent = LlmAgent(name="Artist", model="gemini-2.0-flash",
    instruction="你是一名创意艺术家，先创造图片提示，再用 ImageGen 工具生成图片。", tools=[image_tool])
```

> [!note] 关键结论
> ADK 提供层级（sub_agents）、循环（LoopAgent + `escalate=True` 终止）、顺序（SequentialAgent）、并行（ParallelAgent）、**智能体即工具（AgentTool）** 五种协作范式。父子关系通过 `parent_agent` 断言校验。

### 7.6 一图速览 / 关键要点（p96-97）

> [!tip] 经验法则（何时用多智能体协作）
> 当任务过于复杂，需拆分为**需专长或工具的子任务**时适合。适用于多领域、并行处理或多阶段结构化流程（复杂研究、软件开发、创意内容生成）。

- 利用专长分工、任务分布与智能体间通信。
- 协作形式含顺序交接、并行处理、辩论或层级结构。
- 分布式架构具备模块化、可扩展、健壮性（单点故障不致命）。

### 7.7 与其他模式对比

| 维度 | **多智能体协作** | **路由** | **并行化** |
|---|---|---|---|
| 核心 | 多角色**持续协作/通信** | 单点分类分流 | 同一步并发 |
| 关系 | 监督者/层级/网络等多种拓扑 | 一对多选择器 | 无依赖并发 |

> [!question] 自测
> 1. 六种协作形式各举一例？
> 2. 六种关系/通信模型（单/网络/监督者/工具型监督者/层级/定制）各自的单点故障风险？
> 3. ADK 中 LoopAgent 如何终止循环？（提示：ConditionChecker 发 `escalate=True`）
> 4. 「智能体即工具（AgentTool）」与第 5 章工具调用的关系？


### 7.8 总结（p97）

本章介绍多智能体协作模式，阐述**多专长智能体协同系统**的优势：通过多种协作模型（顺序交接、并行处理、辩论、层级委托），强调该模式在解决**复杂、多元问题**中的关键作用。

> [!note] 承上启下
> 原文在章末明确：理解智能体协作后，**下一步将探讨其与外部环境的交互**——这也是本书从「内部协作」转向「外部连接」的转折点（第 10 章 [[MCP]]、第 14 章 [[RAG]]、第 15 章 [[A2A]]）。

### 7.9 参考文献（p97）

- 多智能体协作机制：LLM 综述 - arxiv.org
- 多智能体系统——协作的力量 - medium.com

> [!question] 自测
> 单一通才智能体何时优于多智能体？多智能体的成本（Token、延迟、调试）大致如何放大？

---

## 第 8 章：记忆管理（Memory Management）（p98）

> [!abstract] 本模式主线
> **意图**：让智能体保留并利用过去交互、观察、学习经验的能力，从而明智决策、保持上下文、不断提升。记忆分两大类：**短期记忆（上下文窗口）** 与 **长期记忆（外部持久存储）**。

### 8.1 短期记忆 vs 长期记忆（p98-99）

| 类型 | 载体 | 特点 | 管理手段 |
|---|---|---|---|
| 短期/上下文记忆 | LLM 上下文窗口 | 含最近消息、回复、工具结果、反思；容量有限 | 对旧片段摘要/突出关键信息 |
| 长期/持久记忆 | 外部 DB/知识图谱/向量库 | 跨会话保留；语义搜索（向量相似度而非关键词） | 查询外部存储→检索→整合进短期上下文 |

> [!warning] 长上下文窗口≠长期记忆
> 具备「长上下文」的新模型只是**扩大短期记忆容量**，单次交互可容纳更多信息，但这些上下文仍是临时的、会话结束丢失、每次全量处理成本高效率低。真正持久性仍需长期记忆。

### 8.2 实践应用与场景（p99-100）

对话式 AI（短期保连贯、长期忆偏好）、任务型智能体（短期跟进度、长期取用户数据）、个性化体验、学习与提升（RL 存学习成果）、信息检索（**知识检索（RAG）**）、自主系统（机器人记地图/路线）。

### 8.3 Google ADK 三核心概念（p100-104）

> [!abstract] 三件套分工（一句话）
> **`Session` 管「这次聊天的线程」→ `State` 管「这次聊天的临时便签」→ `MemoryService` 管「跨会话的长期知识」。** 三者共同回答一个问题：上下文窗口之外，[[记忆管理]] 到底存在哪里。

#### Session：跟踪每次聊天（p100）

> [!note] Session = 一次对话的完整线程
> 代表**单次聊天线程**：包含 id / app_name / user_id、`events`（交互历史事件序列）、`state`（临时数据）、`last_update_time`。由 `SessionService` 管理生命周期，实现可选：`InMemorySessionService`（测试）、`DatabaseSessionService`（sqlite，持久化跨进程）、`VertexAiSessionService`（生产，托管可伸缩）。
>
> **易错点**：把 Session 当成「用户」——它只是**一次线程**；同一用户可有多个 Session，跨 Session 共享的数据必须写进 `user:` 前缀的 state 或长期 Memory。

```
Session（会话线程）：单次聊天线程，含 id/app_name/user_id、events 记录、state 临时数据、last_update_time。
  └─ SessionService 管生命周期（InMemory / Database(sqlite) / VertexAiSessionService）
State（session.state）：当前对话的临时工作记忆，是字符串键+可序列化基本类型的字典。
  └─ 前缀：user:（跨会话共享） / app:（应用级共享） / temp:（仅本轮，不持久化）
Memory（MemoryService）：长期知识仓库，add_session_to_memory + search_memory。
  └─ InMemoryMemoryService（测试） / VertexAiRagMemoryService（生产，语义检索，见第14章）
```

#### State：会话的临时记事本（p101）

> [!warning] 更新 state 的唯一正道
> 通过 `EventActions.state_delta` 或 `output_key` 更新，**不要直接修改 `session.state` 字典**——会绕过事件机制、无法持久化、并有并发问题。键前缀决定归属：`user:`（跨会话共享）/ `app:`（应用级共享）/ `temp:`（仅本轮，不持久化）。

**State 更新两种方式**（不要直接改 `session.state` 字典！会绕过事件机制、无法持久化、有并发问题）：

```python
# 简单方式：LlmAgent 设 output_key，Runner 自动存最终文本到 state
greeting_agent = LlmAgent(name="Greeter", model="gemini-2.0-flash",
    instruction="生成简短友好的问候语。", output_key="last_greeting")

# 标准方式：在工具内用 state_delta（一次更新多键/非文本/指定作用域）
def log_user_login(tool_context: ToolContext) -> dict:
    state = tool_context.state
    state["user:login_count"] = state.get("user:login_count", 0) + 1
    state["task_status"] = "active"
    state["user:last_login_ts"] = time.time()
    state["temp:validation_needed"] = True
    return {"status": "success", "message": f"用户登录已记录，总次数：{login_count}。"}
# 推荐：通过 output_key 或在 append_event 时包含 EventActions.state_delta 更新
```

#### Memory：MemoryService 管理长期知识（p104）

> [!abstract] Memory 的定位
> `MemoryService` 是**长期知识仓库**的接口两个核心动作：`add_session_to_memory(session)`（把一次已完成的 Session 提炼进长期库）与 `search_memory(query)`（语义检索并注入当前上下文）。
>
> 实现选择：`InMemoryMemoryService`（测试用，进程退出即丢）/ `VertexAiRagMemoryService`（生产用，基于 [[RAG]] 做语义检索，见第 14 章）。

```python
session = await session_service.get_session(
    app_name=app_name,
    user_id="USER_ID",
    session_id=session.id
)
await memory_service.add_session_to_memory(session)
```

> [!tip] 关键顺序
> 必须**先取会话再入库**——`add_session_to_memory` 需要完整的 events 才能提炼。典型触发点是「会话结束」或「达到轮次阈值」，而不是每一轮都做（成本极高）。

### 8.4 LangChain / LangGraph 记忆（p104-107）

- **LangChain 短期**：`ChatMessageHistory`（手动）、`ConversationBufferMemory`（链式自动，参数 `memory_key` 默认 `history`、`return_messages`）。集成 `LLMChain` 让模型访问历史。
- **LangGraph 短期**：作为智能体状态一部分，通过 **checkpointer** 持久化，可随时恢复线程。
- **LangGraph 长期**：通过 **store（BaseStore）** 跨会话保存/检索，按命名空间（文件夹）+键（文件名）组织。

**长期记忆三类（类比人类记忆）**：
| 类型 | 记什么 | 存储 |
|---|---|---|
| 语义记忆 | 事实（用户偏好/领域知识） | 用户「画像」JSON 或事实集合 |
| 情景记忆 | 经历（过去事件/行为） | few-shot 示例提示 |
| 程序性记忆 | 规则（核心指令/行为） | 系统提示；可通过反思自我优化 |

```python
# LangGraph 反思更新程序性记忆（存于 BaseStore）
def update_instructions(state, store, prompt_template, llm):
    current = store.search(("instructions",))[0]
    new = llm.invoke(prompt_template.format(instructions=current.value["instructions"], conversation=state["messages"]))
    store.put(("agent_instructions",), "agent_a", {"instructions": new['new_instructions']})

# LangGraph InMemoryStore：put/get/search（按命名空间+键，支持 embed 语义检索）
store = InMemoryStore(index={"embed": embed, "dims": 2})
store.put((user_id, "chitchat"), "a-memory", {"rules": ["用户喜欢简短直接的语言"]})
item = store.get((user_id, "chitchat"), "a-memory")
```

### 8.5 Vertex Memory Bank（p107-108）

Vertex AI Agent Engine 托管服务：利用 Gemini **异步分析对话历史**，提取关键事实与用户偏好；信息按作用域（USER_ID）持久存储并智能更新（整合新数据、解决矛盾）；新会话通过全量回调或嵌入相似度检索相关记忆。Runner 经 `VertexAiMemoryBankService` 交互，每条记忆标记唯一 USER_ID + APP_NAME。支持 ADK/LangGraph/CrewAI。

### 8.6 一图速览 / 关键要点（p108-110）

> [!tip] 经验法则（何时用记忆管理）
> 只要智能体需要做的**不仅仅是回答单个问题**——保持对话上下文、跟踪多步骤进度、或回忆偏好/历史实现个性化——记忆管理就是必需的。只要需根据过往成功/失败/新知识学习和适应，都应实现。

- ADK：`Session`（线程）/ `State`（临时）/ `MemoryService`（长期）。
- 推荐通过 `state_delta` 或 `output_key` 更新 state，勿直接改字典。
- LangGraph 通过 store 持久化语义事实/情景/可更新规则，跨会话。
- Memory Bank 自动提取、存储、回忆用户信息。

### 8.7 与其他模式对比

| 维度 | **记忆管理** | **反思** | **学习与适应** |
|---|---|---|---|
| 核心 | **存/取**历史信息 | 评估并优化输出 | 改行为/知识 |
| 关系 | 反思与学习都依赖记忆（第4章强调有记忆时反思成累积过程） | — | 基于记忆的学习是子集 |

> [!question] 自测
> 1. 短期记忆与长期记忆的载体与管理手段区别？为什么「长上下文窗口」不等于长期记忆？
> 2. ADK 的 Session / State / Memory 三者职责边界？
> 3. state 键前缀 `user:` / `app:` / `temp:` 各代表什么作用域与持久性？
> 4. 为什么不要直接修改 `session.state` 字典？正确更新方式？
> 5. LangGraph 长期记忆三类（语义/情景/程序性）各对应什么？


### 8.8 总结（p110-111）

本章阐明**短期上下文与长期知识的区别及其实现方式**，并给出 Google ADK 的 `Session`（会话线程）、`State`（临时数据）、`MemoryService`（长期知识库）三件套的具体用法。

> [!note] 承上启下
> 原文章末：掌握了智能体如何记住信息后，下一章进入「**[[学习与适应]]**」，探讨智能体如何根据新经验或数据改变思维、行为和知识。

> [!warning] 易错点（ADK 专属）
> 推荐通过 `EventActions.state_delta` 或 `output_key` 更新 state，**不要直接修改 state 字典**；state 的键前缀 `user:` / `app:` / `temp:` 标明数据归属与持久性，混用会导致跨会话污染或丢失。

### 8.9 参考文献（p111）

- ADK Memory – Google ADK 文档
- LangGraph Memory – LangGraph 概念
- Vertex AI Agent Engine Memory Bank – Google Cloud 博客

---

## 第 9 章：学习与适应（Learning & Adaptation）（p112）

> [!abstract] 本模式主线
> **意图**：让智能体突破预设参数，通过经验与环境交互自主改进——从简单执行指令逐步变聪明。智能体通过改变**策略/理解/目标**适应环境，对不可预测、变化或新环境尤为重要。

### 9.1 总览：学习范式（p99-100 / p112）

| 范式 | 机制 | 适用 |
|---|---|---|
| 强化学习 RL | 试错，正奖励负惩罚，学最优策略 | 控制机器人/游戏 |
| 监督学习 | 标注样本关联输入-输出 | 邮件分类/趋势预测 |
| 无监督学习 | 无标签数据发现隐藏模式 | 数据探索/环境认知地图 |
| 少样本/零样本 + LLM | 极少样本或指令快速适应新任务 | 新命令/场景快速响应 |
| 在线学习 | 持续用新数据更新 | 实时反应/连续数据流 |
| 基于记忆的学习 | 回忆过去经验调整当前行为 | 具备记忆回溯的智能体 |

### 9.2 PPO 与 DPO（对齐算法对比）（p100-101）

| 算法 | 核心 | 流程 | 优劣 |
|---|---|---|---|
| **PPO**（近端策略优化） | 对策略小幅谨慎更新，避免剧烈变化致崩溃；**裁剪（clip）机制**设「信任区间」作安全刹车 | ①收集经验(状态/动作/奖励) ②裁剪目标函数评估策略更新影响 | 稳定但两步流程较复杂 |
| [[DPO]]（直接偏好优化） | 跳过奖励模型，**直接用偏好数据更新 LLM 策略** | 传统 PPO：先训奖励模型（"A 优于 B"）→ 再用 PPO 微调 LLM（奖励模型当裁判，易钻空子）；DPO 直接优化 | 更直接、简化、稳定、高效 |

> [!note] 关键结论
> PPO 目标：稳定可靠提升决策策略，避免训练灾难性失败。DPO 数学机制直接把偏好数据与最优策略关联，教模型「提升偏好响应概率、降低不受欢迎响应概率」，避免奖励模型训练复杂性与不稳定。

### 9.3 实践应用与场景（p100-101）

个性化助手（分析行为优化协议）、交易机器人（实时数据调参）、应用智能体（按行为调界面）、机器人/自动驾驶（传感+历史行为提升导航）、反欺诈（新欺诈模式优化模型）、推荐系统（偏好学习）、知识库学习智能体（用 **知识检索（RAG）** 维护动态知识库存成功策略）。

### 9.4 案例分析：SICA 自我改进编码智能体（p101-103）

SICA（Robeyns 等，2025）既是修改者也是被修改者——**自主修改自身源代码**迭代优化。流程（见图1）：回顾历史版本及基准表现→选最高分版本（成功率/时间/成本加权）→分析归档发现改进点→直接改代码库→再基准测试→记录归档→循环。

- 编辑能力演进：简单文件覆盖 →「智能编辑器」→「差异增强智能编辑器」（结合 diff）→「最小差异输出优化」「上下文敏感差异最小化」（用 AST 解析）→「AST 符号定位器」「混合符号定位器」。
- 架构：基础工具集（文件/命令/算术）+ 结果提交 + 专用子智能体（编码/问题求解/推理）+ **异步监督者**（并行监控，识别循环/停滞，可干预终止）。
- 安全：Docker 容器化隔离；可观测性：交互网页可视化事件总线与调用图。

### 9.5 案例分析：AlphaEvolve 与 OpenEvolve（p103-105）

**AlphaEvolve**（Google）：结合 LLM（Gemini Flash 生成大量初始方案 + Pro 深入分析优化）+ 自动评估系统 + 进化算法。
- 部署于 Google 基础设施：数据中心调度优化，**全球算力使用降 0.7%**；TPU Verilog 优化建议；Gemini 架构核心内核提速 **23%**；FlashAttention GPU 指令优化高达 **32.5%**。
- 基础研究：发现新矩阵乘法算法（4×4 复数矩阵仅用 **48 次标量乘法**）；75% 开放问题重发现现有最优解，20% 实现突破（如「亲吻数问题」）。

**OpenEvolve**：进化式编码智能体，LLM 驱动代码生成/评估/选择，支持整个代码文件进化（非单一函数）、多目标优化、分布式评估。

```python
from openevolve import OpenEvolve
evolve = OpenEvolve(initial_program_path="path/to/initial_program.py",
                    evaluation_file="path/to/evaluator.py", config_path="path/to/config.yaml")
best_program = await evolve.run(iterations=1000)
for name, value in best_program.metrics.items():
    print(f"{name}: {value:.4f}")
```

### 9.6 一图速览 / 关键要点（p105-106）

> [!tip] 经验法则（何时用学习与适应）
> 当智能体需在**动态、不确定或不断变化**环境中运行——需要个性化、持续性能提升、自主应对新情况——应采用。

- 「适应」= 因学习而表现出的行为/知识变化。
- SICA 通过自我修改代码进化，催生智能编辑器/AST 定位器等工具。
- LLM 上下文窗口结构（系统提示/核心提示/助手消息）对效率至关重要。
- 配备基础编码工具的智能体可自主编辑自身代码提升基准表现。

### 9.7 与其他模式对比

| 维度 | **学习与适应** | **记忆管理** | **反思** |
|---|---|---|---|
| 核心 | 改行为/知识（进化） | 存/取 | 单轮优化输出 |
| 关系 | 基于记忆的学习是其子集；SICA 用子智能体+监督者（呼应第7章） | — | 反思是轻量自我改进，学习是持续进化 |

> [!question] 自测
> 1. PPO 的「裁剪机制」解决什么问题？DPO 相比 PPO 简化在哪？
> 2. SICA 为何说「既是修改者也是被修改者」？异步监督者起什么作用？
> 3. AlphaEvolve 在 Google 基础设施中取得了哪几个关键量化收益？
> 4. 六种学习范式（RL/监督/无监督/少样本/在线/基于记忆）各适合什么？


### 9.8 总结（p119）

本章探讨学习与适应在 AI 中的关键作用：智能体通过**持续数据获取和经验积累**提升性能，**SICA 智能体通过自主修改代码实现能力进化**成为典型案例。文中回顾了智能体的基本组成——架构、应用、规划、多智能体协作、记忆管理以及学习与适应。

> [!note] 关键工程细节
> 学习原理对多智能体系统的协同提升尤为重要；为实现这一点，**调优数据需准确反映完整交互轨迹，捕捉每个智能体的输入与输出**。[[AlphaEvolve]] 等进展表明，**自主发现和优化算法已成为现实**，多种模式可组合构建复杂 AI 系统。

### 9.9 参考文献（p120）

- Sutton, R. S., & Barto, A. G. (2018). 强化学习导论. MIT 出版社。
- Goodfellow, I., Bengio, Y., & Courville, A. (2016). 深度学习. MIT 出版社。
- Mitchell, T. M. (1997). 机器学习. McGraw-Hill.
- Schulman, J., 等 (2017). "Proximal Policy Optimization Algorithms." arXiv:1707.06347.
- Robeyns, M., Aitchison, L., & Szummer, M. (2025). "A Self-Improving Coding Agent." arXiv:2504.15228. GitHub - MaximeRobeyns/self_improving_coding_agent
- AlphaEvolve 博客：deepmind.google/discover/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms
- OpenEvolve: GitHub - codelion/openevolve

> [!tip] 一句话对比
> [[PPO]] 需奖励模型 + 裁剪目标；[[DPO]] 免奖励模型、直接用偏好对优化。前者稳但重，后者轻但依赖偏好数据质量。

---

## 第 10 章：模型上下文协议（MCP）（p121）

> [!abstract] 本模式主线
> **意图**：为 LLM 与外部资源（数据、工具、服务）对接提供**标准化「通用适配器」接口**，让任意合规 LLM 能无缝连接任意外部系统，无需为每种组合单独开发集成。MCP 是构建可复用、可组合、可互操作智能体生态的通信基石。

### 10.1 模式概述（p121-122）

MCP 是一项**开放标准**，规范 Gemini / GPT / Claude / Mixtral 等 LLM 与外部应用、数据源、工具的通信；采用**客户端‑服务器架构**——

- **MCP 服务器**：暴露「资源」（数据）、「Prompt」（交互模板）、「工具」（可执行功能）。
- **MCP 客户端**：消费这些能力，可以是 LLM 宿主应用或智能体本身。

> [!warning] 关键前提：MCP 是「智能体接口」契约，效果依赖底层 API 设计
> - 若把传统 API 简单包成 MCP 而不优化，智能体表现可能很差（例如工单 API 只能逐条拉取，汇总高优工单又慢又不准）。
> - 真正发挥智能体优势，底层 API 应支持**确定性特性**（过滤、排序）。
> - 若 API 输入输出智能体无法理解（如只返回 PDF），MCP 服务器无意义；应先提供文本/Markdown 接口。

### 10.2 MCP 与工具函数调用的区别（p122-123）

| 维度 | 工具函数调用（Function Calling） | 模型上下文协议（MCP） |
|---|---|---|
| 标准化 | 专有、厂商定制，格式各异 | 开放标准协议，促进互操作 |
| 范围 | LLM 直接请求某预定义函数 | LLM 与外部工具「发现+通信」的通用框架 |
| 架构 | LLM 与应用工具逻辑一对一交互 | 客户端‑服务器，一个应用可连多个 MCP 服务器 |
| 发现机制 | 需显式告知 LLM 可用工具 | 支持**动态发现**（客户端查询服务器能力） |
| 复用性 | 工具与应用、LLM 高度耦合 | 可开发独立可复用的 MCP 服务器，任何应用可访问 |

> [!note] 比喻
> 函数调用像「给 AI 配一套专用扳手螺丝刀」（适合固定任务）；MCP 像「通用电源插座系统」——不直接提供工具，但允许任何合规工具接入，打造动态可扩展的智能体工作坊。简言之：**函数调用适合简单场景，MCP 是复杂互联 AI 系统不可或缺的标准化通信框架。**

### 10.3 更多考量、组件与交互流程（p123-124）

**八项关键考量**：① 工具/资源/Prompt 区别（静态数据 / 可执行功能 / 交互模板）；② 可发现性（即时发现，无需重启）；③ 安全性（认证+授权）；④ 实现复杂度（Anthropic、FastMCP 提供 SDK）；⑤ 错误处理（失败/不可用/无效请求反馈给 LLM）；⑥ 本地 vs 远程（敏感高性能用本地，共享扩展用远程）；⑦ 按需 vs 批量；⑧ 传输机制（本地 JSON‑RPC over STDIO；远程 Streamable HTTP + SSE）。

**四类角色**：① LLM（核心 Agent，定计划、决定何时访问外部）；② MCP 客户端（将意图转标准请求，负责发现/连接/通信）；③ MCP 服务器（暴露工具/资源/Prompt）；④ 第三方服务（真实执行终点：数据库、SaaS、天气 API）。

**交互流程**：发现（查能力清单）→ 请求构造（LLM 指定参数）→ 客户端通信（标准格式发送）→ 服务器执行（认证+校验+调用底层）→ 响应与上下文更新（结果回 LLM，继续任务）。

### 10.4 实践应用与场景（p124-125）

九大场景：① 数据库集成（自然语言查 BigQuery）；② 生成式媒体编排（调 Imagen/Veo/Chirp 3 HD/Lyria）；③ 外部 API 交互（天气/股票/邮件/CRM）；④ 推理型信息抽取；⑤ 自定义工具开发（FastMCP 暴露专有功能）；⑥ 标准化 LLM‑应用通信（一致层降低集成成本）；⑦ 复杂流程编排（取客户数据→生成图→写邮件→发送）；⑧ 物联网设备控制；⑨ 金融服务自动化（市场分析/自动交易/合规）。

### 10.5 ADK 实操代码示例（p125-129）

> [!abstract] 四段代码各自解决什么
> ① **智能体配置与 MCP 工具集**（p125）：用 `StdioServerParameters` 连接本地 MCP 服务器；② **MCP 服务器与 ADK Web 连接**（p127）：跑起来后用 `adk web` 验证；③ **用 FastMCP 创建 MCP 服务器**（p127）：自己写一个服务端；④ **ADK Agent 消费 FastMCP 服务器**（p128）：用 `HttpServerParameters` + `tool_filter` 限权。

#### 智能体配置与 MCP 工具集（p125）

```python
# ① 连接本地 MCP 文件系统服务器（ADK LlmAgent）
import os
from google.adk.agents import LlmAgent
from google.adk.tools.mcp_tool.mcp_toolset import MCPToolset, StdioServerParameters

TARGET_FOLDER_PATH = os.path.join(os.path.dirname(os.path.abspath(__file__)), "mcp_managed_files")
os.makedirs(TARGET_FOLDER_PATH, exist_ok=True)

root_agent = LlmAgent(
    model='gemini-2.0-flash',
    name='filesystem_assistant_agent',
    instruction=(
        ' 帮助用户管理文件。你可以列出、读取和写入文件。'
        f' 你的操作目录为：{TARGET_FOLDER_PATH}'
    ),
    tools=[
        MCPToolset(
            connection_params=StdioServerParameters(
                command='npx',
                args=[
                    "-y",
                    "@modelcontextprotocol/server-filesystem",
                    TARGET_FOLDER_PATH,
                    # 可选：限制暴露的工具，如只允许读取
                    # tool_filter=['list_directory', 'read_file']
                ],
            ),
        ),
    ],
)
```

#### 用 FastMCP 创建 MCP 服务器（p127）

> [!note] 服务端与客户端的分界
> 这一步是**造工具的人**：`@mcp_server.tool()` 把普通 Python 函数暴露成 MCP 工具，用 HTTP transport 起在 8000 端口。下一步则是**用工具的人**。

```python
# ② 用 FastMCP 创建 MCP 服务器（暴露 greet 工具，HTTP 监听 8000）
# pip install fastmcp
from fastmcp import FastMCP

mcp_server = FastMCP()

@mcp_server.tool
def greet(name: str) -> str:
    """
    生成个性化问候语。

    Args:
        name: 要问候的人名。

    Returns:
        问候语字符串。
    """
    return f"你好，{name}！很高兴认识你。"

if __name__ == "__main__":
    mcp_server.run(transport="http", host="127.0.0.1", port=8000)
```

#### MCP 服务器与 ADK Web 连接（p127）

> [!info] 运行顺序（照抄即可复现）
> 1. `python fastmcp_server.py` —— 启动 MCP 服务器（HTTP 8000）；
> 2. 回到父目录执行 `adk web` —— 启动 ADK Web 界面；
> 3. 在界面选择 `fastmcp_greeter_agent`，输入「向 John Doe 问好」；
> 4. 观察 Agent 内嵌 LLM 是否正确识别 `greet` 工具并传参。
>
> **排查要点**：连不上通常是端口/目录问题——ADK Web 需要在**包含 agent 子目录的父目录**下启动，否则找不到 root_agent。

#### ADK Agent 消费 FastMCP 服务器（p128）

> [!tip] `tool_filter` 是最小权限在 MCP 上的落地
> 原书 TOC 把这一步重复列为「用 FastMCP / 使用 ADK Agent 消费」两条（p128），实为同一流程的两端；关键点是 `MCPToolset(connection_params=HttpServerParameters(url=...), tool_filter=['greet'])` **显式白名单**，避免把服务端全部能力都暴露给 Agent。

```python
# ③ ADK Agent 作为 MCP 客户端消费 FastMCP 服务器（可用 tool_filter 限权）
import os
from google.adk.agents import LlmAgent
from google.adk.tools.mcp_tool.mcp_toolset import MCPToolset, HttpServerParameters

FASTMCP_SERVER_URL = "http://localhost:8000"

root_agent = LlmAgent(
    model='gemini-2.0-flash',
    name='fastmcp_greeter_agent',
    instruction=' 你是一个友好的助手，可以通过"greet" 工具向人问好。',
    tools=[
        MCPToolset(
            connection_params=HttpServerParameters(url=FASTMCP_SERVER_URL),
            tool_filter=['greet']  # 本例只允许使用 'greet'
        ),
    ],
)
```

> [!tip] 运行顺序
> 先 `python fastmcp_server.py` 启动服务器 → 进入父目录 `adk web` → 在 ADK Web 选 `fastmcp_greeter_agent`，输入「向 John Doe 问好」，Agent 内嵌 LLM 识别 greet 工具并传参。

### 10.6 一图速览 / 关键要点（p129-131）

> [!tip] 经验法则（何时用 MCP）
> 构建**复杂、可扩展、企业级**智能体系统，需与多样外部工具/数据源/API 交互，尤其当需要不同 LLM 与工具互操作、智能体可动态发现新能力——优先采用 MCP。若仅需固定少量函数，直接**工具使用**即可。

- MCP 是开放标准，规范 LLM 与外部应用/数据源/工具的通信。
- 客户端‑服务器架构，定义资源/Prompt/工具的暴露与消费方式。
- ADK 既能消费现有 MCP 服务器，也能把自身工具暴露为 MCP 服务。
- FastMCP 简化 MCP 服务器开发（Python 工具快速集成）。
- MCP Genmedia 工具支持集成 Google Cloud 生成式媒体（Imagen/Veo/Chirp 3 HD/Lyria）。

### 10.7 与其他模式对比

| 维度 | **模型上下文协议（MCP）** | **工具使用** | **多智能体协作** |
|---|---|---|---|
| 核心 | LLM↔外部系统的**标准化通信层** | LLM 直接调单个函数 | 多 Agent 分工协作 |
| 抽象层 | 协议/接口级（互操作） | 调用级（一对一） | 编排级 |
| 复用性 | 独立服务器任意应用复用 | 与应用耦合 | 子 Agent 可复用 |
| 关系 | MCP 是**工具使用**的「标准化升级版」；多 Agent 间也可经 MCP 互连 | — | — |

> [!question] 自测
> 1. MCP 客户端‑服务器架构中，四类角色（LLM/客户端/服务器/第三方服务）各负责什么？发现流程怎样工作？
> 2. MCP 相比专有函数调用的五个区别维度？为何说 MCP 是「通用电源插座」？
> 3. 为何「把传统 API 简单包成 MCP」仍可能让智能体表现差？底层 API 需要什么确定性特性？
> 4. FastMCP 用 `@mcp_server.tool` 装饰器注册工具时，类型提示和文档字符串起什么作用？`tool_filter` 用途？


### 10.8 总结（p131）

> [!abstract] MCP 的定位
> 模型上下文协议（MCP）是连接 LLM 与外部系统的**开放标准**，采用**客户端-服务器架构**，让 LLM 能通过标准化工具**访问资源、利用 Prompt、执行操作**。

支持数据库访问、生成式媒体编排、物联网控制和金融自动化等场景。文中通过**文件系统服务器**和 **FastMCP 服务器**与 ADK 的集成示例，展示了 MCP 的落地方式。MCP 是打造具备交互能力的智能体系统不可或缺的核心组件。

### 10.9 参考资料（p131）

- Model Context Protocol (MCP) 官方文档 – google.github.io
- FastMCP 文档 – github.com/jlowin/fastmcp
- MCP Genmedia 工具 – google.github.io
- MCP 数据库工具箱文档 – google.github.io

> [!question] 自测
> MCP 与直接工具函数调用的**五维区别**？什么场景「只需固定少量函数 → 直接工具调用即可」更划算？

---

## 第 11 章：目标设定与监控（p132）

> [!abstract] 本模式主线
> **意图**：为智能体嵌入「目标感」与自我评估机制——设定具体可衡量目标，并建立持续监控回路，使其从被动响应式系统升级为主动、可靠、能自我纠偏的自主系统。

### 11.1 模式概述（p132-133）

以「规划旅行」类比：确定目标状态→了解初始状态→考虑可选方案→生成中间步骤/子目标（可顺序、可复杂编排，结合**工具使用**、**路由**、**多智能体协作**）。**规划**指智能体根据高层目标自动/半自动生成步骤，越来越多借助 LLM 理解生成合理计划。

> [!note] 目标应可衡量（SMART）
> 具体（Specific）、可衡量（Measurable）、可达成（Achievable）、相关（Relevant）、有时限（Time‑bound）。明确指标与成功标准是有效监控的关键；监控覆盖智能体行为、环境状态、工具输出，形成反馈回路支持自适应/修正/升级。

### 11.2 实践应用与场景（p133-134）

- **客户支持自动化**：目标「解决账单问题」，监控对话/查库/调工具改账单，确认变更+客户反馈判断是否成功，未解决自动升级。
- **个性化学习系统**：目标「提升代数理解」，监控练习进度、调教学、跟踪准确率。
- **项目管理助手**：目标「里程碑 X 在 Y 日前完成」，监控任务/沟通/资源，延误预警。
- **自动化交易机器人**：目标「风险容忍内最大化收益」，监控市场/组合/风险指标，越界调整策略。
- **机器人与自动驾驶**：目标「安全从 A 到 B」，实时监控环境/自身状态/路线进度。
- **内容审核**：目标「识别移除有害内容」，跟踪误判率，疑难升级人工。

### 11.3 实战代码示例（LangChain + OpenAI，p134-140）

AI 程序员循环：生成 → 评估（评审员反馈）→ 判断目标达成（LLM 返回 True/False 停止）→ 否则重写。核心函数与主循环如下（已去行号、精简辅助函数）：

```python
import os, random, re
from pathlib import Path
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv, find_dotenv

_ = load_dotenv(find_dotenv())
llm = ChatOpenAI(model="gpt-4o", temperature=0.3)

def generate_prompt(use_case, goals, previous_code="", feedback=""):
    base = f"You are an AI coding agent.\nUse Case: {use_case}\nYour goals are:\n"
    base += chr(10).join(f"- {g.strip()}" for g in goals)
    if previous_code: base += f"\nPreviously generated code:\n{previous_code}"
    if feedback: base += f"\nFeedback on previous version:\n{feedback}\n"
    base += "\nPlease return only the revised Python code."
    return base

def get_code_feedback(code, goals):
    p = f"You are a Python code reviewer.\nGoals:\n{chr(10).join(f'- {g.strip()}' for g in goals)}\nCode:\n{code}\n"
    return llm.invoke(p)

def goals_met(feedback_text, goals) -> bool:
    p = (f"You are an AI reviewer.\nGoals:\n{chr(10).join(f'- {g.strip()}' for g in goals)}"
         f"\nFeedback:\n\"\"\"{feedback_text}\"\"\"\nHave the goals been met? Respond only: True or False.")
    return llm.invoke(p).content.strip().lower() == "true"

def run_code_agent(use_case, goals_input, max_iterations=5) -> str:
    goals = [g.strip() for g in goals_input.split(",")]
    previous_code, feedback = "", ""
    for i in range(max_iterations):
        prompt = generate_prompt(use_case, goals, previous_code,
                                  feedback if isinstance(feedback, str) else feedback.content)
        code = llm.invoke(prompt).content.strip()
        feedback = get_code_feedback(code, goals)
        feedback_text = feedback.content.strip()
        if goals_met(feedback_text, goals):   # 目标达成 → 停止迭代
            print("✅Goals met. Stopping.")
            break
        previous_code = code                    # 未达成 → 携带反馈进入下一轮
    return save_code_to_file(add_comment_header(code, use_case), use_case)
```

> [!warning] 局限：同一 LLM 既写又审，自我纠偏能力有限
> LLM 可能无法完全理解目标含义、或「幻觉」式误判已达成；示例「监控」较基础，存在无限循环风险。更健壮做法是把职责分给多个智能体（编程助手/代码评审员/文档员/测试编写员/提示优化师分离），评审更客观——这呼应**多智能体协作**与**反思**。最终仍须人工运行测试。

### 11.4 一图速览 / 关键要点（p140）

- 目标设定与监控赋予智能体目标感与进度追踪机制。
- 目标应 SMART；明确指标与成功标准是监控关键。
- 监控 = 观察行为 + 环境状态 + 工具输出；反馈回路支持自适应/修正/升级。
- Google ADK 中目标常通过**智能体指令**传递，监控通过**状态管理**与工具交互实现。

### 11.5 与其他模式对比

| 维度 | **目标设定与监控** | **规划** | **反思** | **多智能体协作** |
|---|---|---|---|---|
| 核心 | 设目标+持续监控闭环 | 生成中间步骤/子目标 | 单轮优化输出 | 分工协作 |
| 反馈 | 进度/成功判定回路 | 计划分解 | 输出质量反馈 | 角色间交接 |
| 关系 | 规划常作为其子集；监控判定靠反思式评估；复杂目标宜拆给多 Agent | — | 监控判定可借反思 | 多 Agent 实现健壮监控 |

> [!question] 自测
> 1. SMART 目标的五个要素？为何「明确指标和成功标准」是监控关键？
> 2. 示例中 `goals_met()` 如何用 LLM 返回 True/False 控制循环停止？该设计有什么风险？
> 3. 为何「同一 LLM 既写代码又审代码」自我检测能力有限？如何缓解（结合**多智能体协作**）？
> 4. Google ADK 中目标与监控分别通过什么机制实现？


### 11.6 总结（p140-141）

本章聚焦目标设定与监控，阐述它如何把智能体**从被动响应系统转变为主动、目标驱动的实体**：强调明确、可衡量目标（SMART）与严格监控流程的重要性，并通过实际应用展示该范式在客户服务、机器人等领域支持**可靠自主运行**的能力。

> [!note] ADK 实现方式
> 目标通常通过**智能体指令**传递，监控则通过**状态管理和工具交互**实现。为智能体赋予制定和监督目标的能力，是迈向真正智能、**可问责 AI 系统**的基础。

### 11.7 参考文献（p141）

- SMART 目标框架 - wikipedia.org

> [!tip] 与相邻模式的关系
> 目标设定 = [[规划]] 的「验收标准」；监控 = [[评估与监控]] 的运行期版本；一旦检测到偏差，就触发 [[异常处理与恢复]]。

---

## 第 12 章：异常处理与恢复（p142）

> [!abstract] 本模式主线
> **意图**：打造坚韧、弹性的智能体——能检测运行期问题（工具错误/服务不可用/数据无效），主动预判并制定应对，再通过恢复机制回到稳定运行态。强调主动预防与被动应对并重。

### 12.1 模式概述（p142-143）

**错误检测**：验证工具输出格式、API 错误码（404/500）、响应超时、内容不符预期；也可由其他 Agent/监控系统主动预警。

**错误处理**：① 日志记录（调试分析）；② 重试（参数略调应对临时错误）；③ 备用方案（替代策略维持部分功能）；④ 优雅降级（无法立即恢复仍提供部分价值）；⑤ 通知（告警人工或其他 Agent）。

**恢复**：① 状态回滚（撤销最近变更/事务）；② 诊断（深查根因防复发）；③ 自我修正（调整计划/逻辑/参数或重新规划）；④ 升级处理（转人工或更高层系统）。

> [!note] 与**反思**的关系
> 该模式常与反思结合：首次尝试失败抛异常后，经反思分析失败原因，以优化提示等方式重新尝试，从而解决错误。

### 12.2 实践应用与场景（p143-144）

- **客服聊天机器人**：数据库暂不可用时检测 API 错误、告知用户、建议重试或升级人工（不崩溃）。
- **自动化金融交易**：遇「资金不足/市场关闭」，记日志、不重复无效交易、通知或调策略。
- **智能家居自动化**：开灯失败→重试→仍失败则通知用户并建议手动。
- **数据处理智能体**：批处理遇损坏文件→跳过并记录、继续其余、最后报告跳过项。
- **网页爬虫**：遇验证码/结构变化/503→暂停、用 Agent 或报告失败 URL。
- **机器人与制造业**：拾取失败→传感反馈→重调重试→持续失败则通知人工或换件。

### 12.3 实战代码示例（ADK，p144-145）

`SequentialAgent` 串联三子 Agent 实现分层位置查询与异常处理：主处理器失败→备用处理器从 state 取城市查泛区域→响应 Agent 输出或致歉。

```python
from google.adk.agents import Agent, SequentialAgent

primary_handler = Agent(
    name="primary_handler",
    model="gemini-2.0-flash-exp",
    instruction="""
你的任务是获取精确的位置信息。
请使用get_precise_location_info 工具，并传入用户提供的地址。
""",
    tools=[get_precise_location_info]
)

fallback_handler = Agent(
    name="fallback_handler",
    model="gemini-2.0-flash-exp",
    instruction="""
检查state["primary_location_failed"] 是否为True。
- 若为True，从用户原始查询中提取城市，并使用get_general_area_info 工具。
- 若为False，无需操作。
""",
    tools=[get_general_area_info]
)

response_agent = Agent(
    name="response_agent",
    model="gemini-2.0-flash-exp",
    instruction="""
查看state["location_result"] 中的位置信息。
请清晰简明地向用户展示这些信息。
若state["location_result"] 不存在或为空，请向用户致歉，说明无法获取位置信息。
""",
    tools=[]
)

# SequentialAgent 保证子智能体按顺序执行（主→备用→响应）
robust_location_agent = SequentialAgent(
    name="robust_location_agent",
    sub_agents=[primary_handler, fallback_handler, response_agent]
)
```

### 12.4 一图速览 / 关键要点（p145-146）

> [!tip] 经验法则（何时用异常处理与恢复）
> 只要智能体部署在**动态真实环境**，存在系统故障/工具错误/网络异常/不可预测输入，且运行可靠性是关键要求——都应采用。

- 错误检测（验证输出/查错误码/超时）+ 处理（日志/重试/备用/降级/通知）+ 恢复（诊断/自我修正/升级）。
- 与**反思**组合可形成「失败→分析→重试」的自愈闭环。
- 与**人类参与环节（HITL）**的「升级」机制天然衔接。

### 12.5 与其他模式对比

| 维度 | **异常处理与恢复** | **反思** | **人类参与环节（HITL）** |
|---|---|---|---|
| 核心 | 检测+处理+恢复运行完整性 | 评估优化单轮输出 | 人工监督/干预/升级 |
| 触发 | 运行期错误/故障 | 输出质量不足 | 高风险/超能力边界 |
| 升级 | 升级至人工是恢复末段 | 极少直接升级 | 升级是核心机制 |
| 关系 | 常与反思组合自愈；严重故障升级给 HITL | — | — |

> [!question] 自测
> 1. 错误处理的五种策略（日志/重试/备用/降级/通知）各解决什么问题？「优雅降级」与「备用方案」区别？
> 2. 恢复阶段的四种手段？状态回滚适用于什么场景？
> 3. 为何异常处理常与**反思**组合？示例 SequentialAgent 中 `state["primary_location_failed"]` 如何驱动流程分支？
> 4. 异常处理与**人类参与环节（HITL）**的「升级」有什么联系与区别？


### 12.6 总结（p146）

本章系统探讨异常处理与恢复模式——**开发健壮可靠智能体的关键**。它涵盖智能体如何**识别和应对突发问题、采取适当响应、并恢复到稳定运行**；章节详述了错误检测、日志记录、重试、备用方案等处理机制，以及恢复智能体或系统正常运行的策略。

> [!abstract] 一句话归纳
> 通过多领域实际应用可见：为智能体赋予异常处理能力，有助于其在动态环境中实现**可靠性和适应性**。([[异常处理与恢复]])

### 12.7 参考文献（p147）

- McConnell, S. (2004). Code Complete (2nd ed.). Microsoft Press.
- Shi, Y., 等 (2024). Towards Fault Tolerance in Multi-Agent Reinforcement Learning. arXiv:2412.00534.
- O'Neill, V. (2022). Improving Fault Tolerance and Reliability of Heterogeneous Multi-Agent IoT Systems Using Intelligence Transfer. Electronics, 11(17), 2724.

> [!warning] 易错点
> 「重试」不是万能：对非幂等的写操作重试可能造成重复副作用（重复下单/重复扣款）。务必先区分**幂等读**与**非幂等写**。

---

## 第 13 章：人类参与环节（Human‑in‑the‑Loop，HITL）（p148）

> [!abstract] 本模式主线
> **意图**：有意识将人类认知优势（判断力/创造力/细致理解）与 AI 计算力结合，确保 AI 在伦理边界、安全协议内运行并达最佳效果。高风险/模糊/复杂领域往往必需而非可选。

### 13.1 模式概述（p148-150）

六大关键方面：① **人类监督**（日志审查/实时仪表盘监控）；② **干预与纠正**（错误/模糊场景请求人类介入，亦助后续改进）；③ **人类反馈用于学习**（典型 RLHF，偏好直接影响学习轨迹）；④ **决策增强**（AI 提供分析建议，人类做最终决策）；⑤ **人机协作**（AI 处理常规数据，人类负责创造/复杂谈判）；⑥ **升级策略**（超能力范围按协议转人工）。

> [!note] 变体：Human‑on‑the‑loop
> 人类定总体策略，AI 负责即时执行以确保合规。例：金融专家定「70% 科技股/30% 债券/单股不超 5%/跌破买入价 10% 自动卖出」，AI 实时按策略交易（人类慢速策略、AI 高速执行）；呼叫中心经理定高层政策（「提及服务中断立即转技术支持」「高度沮丧主动转人工」），AI 按政策实时执行。

> [!warning] 主要缺点：可扩展性不足 + 隐私
> 操作员无法管理百万级任务，常需「自动化 + HITL 混合」兼顾规模与准确；效果高度依赖人类专业水平；敏感信息须严格匿名化后才暴露给操作员，增加复杂度。

### 13.2 实践应用与场景（p150-152）

- **内容审核**：AI 快筛违规，模糊/边界内容升级人工复查裁决。
- **自动驾驶**：多数驾驶自主，极端天气/异常路况交还人类。
- **金融欺诈检测**：AI 标记可疑交易，高风险/模糊警报由人类分析师最终判定。
- **法律文档审查**：AI 扫描分类，人类专业人士复查确保准确性与法律影响。
- **客户支持（复杂）**：常规咨询由机器人，复杂/情绪激动/需共情转人工。
- **数据标注**：人类准确标注图像/文本/音频，供模型持续学习。
- **生成式 AI 优化**：人类编辑复查营销文案/设计，确保品牌规范与质量。
- **自动化网络管理**：AI 分析告警，高风险变更升级人类分析师最终决定。

### 13.3 实战代码示例（ADK，p150-153）

技术支持 Agent 集 `troubleshoot_issue`/`create_ticket`/`escalate_to_human` 覆盖完整流程；`personalization_callback` 在调用 LLM 前把客户信息注入系统消息实现深度个性化。

```python
from google.adk.agents import Agent
from google.adk.callbacks import CallbackContext
from google.adk.models.llm import LlmRequest
from google.genai import types
from typing import Optional

def troubleshoot_issue(issue: str) -> dict:
    return {"status": "success", "report": f"故障排查步骤：{issue}。"}

def create_ticket(issue_type: str, details: str) -> dict:
    return {"status": "success", "ticket_id": "TICKET123"}

def escalate_to_human(issue_type: str) -> dict:
    return {"status": "success", "message": f"{issue_type} 已升级给人工专家处理。"}

technical_support_agent = Agent(
    name="technical_support_specialist",
    model="gemini-2.0-flash-exp",
    instruction="""
你是一家电子产品公司的技术支持专家。
首先，检查state["customer_info"]["support_history"] 是否有用户支持历史。如有，请在回复中引用该历史。
技术问题处理流程：
1. 使用troubleshoot_issue 工具分析问题。
2. 指导用户完成基础排查步骤。
3. 如问题未解决，使用create_ticket 工具登记问题。
复杂问题超出基础排查时：
1. 使用escalate_to_human 工具转人工专家处理。
保持专业且富有同理心的语气。
""",
    tools=[troubleshoot_issue, create_ticket, escalate_to_human]
)

def personalization_callback(callback_context: CallbackContext, llm_request: LlmRequest) -> Optional[LlmRequest]:
    customer_info = callback_context.state.get("customer_info")
    if customer_info:
        customer_name = customer_info.get("name", "尊贵客户")
        customer_tier = customer_info.get("tier", "标准")
        recent_purchases = customer_info.get("recent_purchases", [])
        note = (f"\n 重要个性化信息：\n客户姓名：{customer_name}\n客户等级：{customer_tier}\n")
        if recent_purchases:
            note += f"最近购买：{', '.join(recent_purchases)}\n"
        if llm_request.contents:
            system_content = types.Content(role="system", parts=[types.Part(text=note)])
            llm_request.contents.insert(0, system_content)
    return None  # 返回 None 以继续处理修改后的请求
```

### 13.4 一图速览 / 关键要点（p153-154）

> [!tip] 经验法则（何时用 HITL）
> 在错误可能带来重大安全/伦理/财务后果的领域（医疗/金融/自动驾驶）部署 AI 时采用；LLM 难可靠处理的模糊细致任务（内容审核、复杂客服升级）尤为重要；需用高质量人工标注数据持续优化模型或对生成式输出质量把控时也应采用。

- HITL 将人类智能与判断力融入 AI 工作流。
- 关键方面：监督、干预、学习反馈、决策增强、升级。
- 主要缺点：可扩展性不足，需在准确性与处理量间权衡，依赖领域专家。
- 是负责任 AI 开发与持续改进的基石。

### 13.5 与其他模式对比

| 维度 | **人类参与环节（HITL）** | **异常处理与恢复** | **多智能体协作** |
|---|---|---|---|
| 核心 | 人类监督/干预/升级 | 自动检测+恢复 | 多 Agent 分工 |
| 谁决策 | 复杂/高风险由人类最终决策 | 系统自动恢复，末段升级 | Agent 间自治 |
| 可扩展 | 弱（混合才能上规模） | 强 | 强 |
| 关系 | 常作异常处理的「升级终点」；Human‑on‑the‑loop 也靠策略指令编排 | — | — |

> [!question] 自测
> 1. HITL 六大方面各是什么？「决策增强」与「人机协作」区别？
> 2. Human‑on‑the‑loop 与 HITL 有何不同？举一个金融/呼叫中心例子。
> 3. HITL 的主要缺点（可扩展性/隐私）？为何常需「自动化 + HITL 混合」？
> 4. ADK 示例里 `personalization_callback` 如何实现深度个性化？`escalate_to_human` 在流程中何时被调用？


### 13.6 总结（p153）

本章深入讨论 [[人机协同]]（HITL）模式，强调其在构建**强健、安全和伦理 AI 系统**中的重要作用：把人类监督、干预和反馈集成到智能体工作流，可显著提升性能与可信度，尤其在复杂和敏感领域。

实践应用展示了 HITL 在**内容审核、医疗诊断、自动驾驶和客户支持**等领域的广泛价值；代码示例展示了 ADK 如何通过**升级（escalation）机制**促进人机互动。随着 AI 能力不断提升，**HITL 仍是负责任 AI 开发的基石**，确保人类价值和专业知识始终是智能系统设计的核心。

### 13.7 参考文献（p153）

- 机器学习中的人类参与综述 - arxiv.org

> [!question] 自测
> HITL 的**主要缺点**是什么（可扩展性 + 依赖领域专家）？如何设计「只在关键节点介入」而不是每一步都问人？

---

## 第 14 章：知识检索（RAG）（p154）

> [!abstract] 本模式主线
> **意图**：让 LLM 突破静态训练数据限制，在生成前先「查找」外部、最新、专有知识，将检索片段增强进提示，从而生成准确、可验证、带引用的响应。智能体 RAG 进一步让 Agent 主动验证来源、调和冲突、多步推理、调用外部工具。

### 14.1 模式概述：核心概念（p154-156）

- **嵌入（Embeddings）**：文本的数值向量表示；语义相近则向量空间距离近（如 cat≈kitten，car 很远）。
- **文本/语义相似度**：RAG 用嵌入做语义搜索，能匹配「措辞不同但同义」的查询（如 "furry feline companion" ↔ "domestic cat"）。
- **文档分块（Chunking）**：大文档拆小片段；分块策略影响上下文保留。常用**混合检索**（BM25 精确 + 语义搜索）。
- [[向量数据库]]：专存高维嵌入、高效近似最近邻检索（HNSW）；主流 Pinecone / Weaviate / Chroma / Milvus / Qdrant，Redis/Elasticsearch/pgvector 亦可；底层 FAISS、ScaNN。

> [!warning] RAG 的挑战
> 答案所需信息可能分散多块/多文档，检索器难获完整上下文；效果高度依赖分块与检索质量（检索到无关块会引入噪声）；矛盾信息难整合；需预处理整个知识库入专用库并定期同步，增加延迟/运维/Token 成本。

### 14.2 进阶形态：GraphRAG 与智能体 RAG（p156-158）

- [[GraphRAG]]：用知识图谱（实体节点+关系边）而非简单向量库，遍历关系回答需多源综合的复杂问题（金融分析、科研基因-疾病）。缺点：图谱构建维护成本高、灵活性低、延迟可能更高。
- **智能体 RAG**（标准 RAG 的进化版，引入推理决策层，Agent 作把关者/精炼者）：
  1. **反思与来源验证**：识别 2025 官方政策 vs 2020 过时博客，丢弃过时，仅送权威。
  2. **调和知识冲突**：两份预算文件（€50,000 初稿 vs €65,000 终报）→ 优先采用财务报告。
  3. **多步推理综合**：拆「与竞品 X 功能/定价差异」为子查询分别检索后综合。
  4. **识别知识空缺调外部工具**：内部库（周更）无「新品发布后市场即时反应」→ 调实时 Web 搜索突破静态库。
  - 挑战：智能体层带来复杂性/成本/延迟大幅上升，且自身可能成新错误源（陷入循环、误解任务、误删相关信息）。

### 14.3 实践应用与场景（p158）

企业搜索与问答（HR 政策/技术手册）、客户支持与服务台（手册/FAQ/工单）、个性化内容推荐、新闻与时事摘要。

### 14.4 实战代码示例（p158-162）

```python
# ① ADK：用 Google Search 工具实现 RAG（内置检索增强）
from google.adk.tools import google_search
from google.adk.agents import Agent

search_agent = Agent(
    name="research_assistant",
    model="gemini-2.0-flash-exp",
    instruction="You help users research topics. When asked, use the Google Search tool",
    tools=[google_search]
)
```

```python
# ② ADK：Vertex AI RAG 能力（连接 Google Cloud RAG Corpus）
from google.adk.memory import VertexAiRagMemoryService

RAG_CORPUS_RESOURCE_NAME = "projects/your-gcp-project-id/locations/us-central1/ragCorpora/your-corpus-id"
SIMILARITY_TOP_K = 5
VECTOR_DISTANCE_THRESHOLD = 0.7

memory_service = VertexAiRagMemoryService(
    rag_corpus=RAG_CORPUS_RESOURCE_NAME,
    similarity_top_k=SIMILARITY_TOP_K,
    vector_distance_threshold=VECTOR_DISTANCE_THRESHOLD
)
```

```python
# ③ LangChain + LangGraph：完整 RAG（分块→嵌入→Weaviate→检索+生成两节点）
import requests, weaviate, dotenv
from langchain_community.document_loaders import TextLoader
from langchain_community.embeddings import OpenAIEmbeddings
from langchain_community.vectorstores import Weaviate
from langchain_openai import ChatOpenAI
from langchain.text_splitter import CharacterTextSplitter
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain.schema.runnable import RunnablePassthrough
from langgraph.graph import StateGraph, END
from typing import List, TypedDict
from langchain_core.documents import Document

dotenv.load_dotenv()
res = requests.get("https://.../state_of_the_union.txt"); open("sotu.txt","w").write(res.text)
chunks = CharacterTextSplitter(chunk_size=500, chunk_overlap=50).split_documents(TextLoader("./sotu.txt").load())
client = weaviate.Client(embedded_options=weaviate.embedded.EmbeddedOptions())
vectorstore = Weaviate.from_documents(client=client, documents=chunks, embedding=OpenAIEmbeddings(), by_text=False)
retriever = vectorstore.as_retriever()
llm = ChatOpenAI(model_name="gpt-3.5-turbo", temperature=0)

class RAGGraphState(TypedDict):
    question: str; documents: List[Document]; generation: str

def retrieve_documents_node(state):
    return {"documents": retriever.invoke(state["question"]), "question": state["question"], "generation": ""}

def generate_response_node(state):
    context = "\n\n".join([d.page_content for d in state["documents"]])
    prompt = ChatPromptTemplate.from_template(
        "Use the context to answer. If unknown, say so.\nQuestion: {question}\nContext: {context}\nAnswer:")
    return {"generation": (prompt | llm | StrOutputParser()).invoke({"context": context, "question": state["question"]})}

workflow = StateGraph(RAGGraphState)
workflow.add_node("retrieve", retrieve_documents_node)
workflow.add_node("generate", generate_response_node)
workflow.set_entry_point("retrieve"); workflow.add_edge("retrieve", "generate"); workflow.add_edge("generate", END)
app = workflow.compile()
for s in app.stream({"question": "What did the president say about Justice Breyer"}): print(s)
```

### 14.5 一图速览 / 关键要点（p162-163）

> [!tip] 经验法则（何时用 RAG）
> 需要 LLM 基于**最新/专有/训练数据外**信息回答或生成时采用。适合内部文档问答、客服机器人、需可验证带引用的事实型响应。LLM 从「闭卷」变为「开卷」推理者。

- RAG = 检索（搜相关片段）+ 增强（片段入提示）两步。
- 减少幻觉、支持可归因（引用来源）、领域知识集成。
- GraphRAG 用知识图谱处理多源综合；智能体 RAG 主动验证/调和/多步/调工具。

### 14.6 与其他模式对比

| 维度 | **知识检索（RAG）** | **模型上下文协议（MCP）** | **记忆管理** |
|---|---|---|---|
| 核心 | 检索外部知识增强生成 | 标准化工具/资源接口 | 存/取历史上下文 |
| 数据流向 | 外部知识→提示（只读增强） | LLM↔工具双向执行 | 会话/跨会话读写 |
| 关系 | 智能体 RAG 可借**工具使用**调实时搜索；与记忆互补 | — | 长期记忆可替代部分静态 RAG 场景 |

> [!question] 自测
> 1. 嵌入与语义相似度如何让 RAG 匹配「措辞不同但同义」的查询？为何要混合检索（BM25+语义）？
> 2. GraphRAG 与标准 RAG 的核心区别？各适合什么？
> 3. 智能体 RAG 的四种主动能力（验证来源/调和冲突/多步推理/调外部工具）各举一例。
> 4. RAG 的主要挑战？为何说智能体层自身可能成新错误源？


### 14.7 总结（p163）

[[RAG]] 通过连接 LLM 与外部、最新数据源，解决其**静态知识**的核心局限：先检索相关信息片段，再增强用户提示，使 LLM 生成更准确、具上下文的响应。**嵌入、语义搜索和向量数据库**等基础技术让系统基于**语义而非关键词**查找信息。

- 以可验证数据为基础 → 显著减少事实错误、支持专有信息、提升可信度。
- **智能体 RAG** 引入推理层，主动**验证、整合、综合**检索知识，提升可靠性。
- [[GraphRAG]] 利用知识图谱处理复杂、关联性强的问题；智能体能解决信息冲突、多步查询、调用外部工具。
- 代价：这些高级方法增加**系统复杂性和延迟**，但已在企业搜索、客户支持、个性化内容等领域带来变革。

> [!abstract] 金句
> RAG 最终让 LLM 从「**闭卷对话者**」变为强大的「**开卷推理工具**」。

### 14.8 参考文献（p163）

- Lewis, P., 等（2020）Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks - arxiv.org
- Google AI for Developers Documentation. Retrieval Augmented Generation Overview - cloud.google.com
- Retrieval-Augmented Generation with Graphs (GraphRAG) - arxiv.org
- LangChain 和 LangGraph：Leonie Monigatti, "Retrieval-Augmented Generation (RAG): From Theory to LangChain Implementation" - medium.com

---

## 第 15 章：智能体间通信（A2A）（p164）

> [!abstract] 本模式主线
> **意图**：用开放标准（Google A2A，基于 HTTP/JSON‑RPC 2.0）让不同框架（ADK/LangGraph/CrewAI）构建的智能体无缝协作、任务委托、信息交换，打破单体智能体孤岛，实现模块化、可扩展的多智能体生态。

### 15.1 模式概述与核心概念（p164-169）

- **核心参与者**：用户 / A2A 客户端（客户端 Agent，代表用户请求）/ A2A 服务器（远程 Agent，HTTP 端点、「黑盒」返回结果）。
- **Agent Card**：智能体数字身份（通常 JSON），含名称/端点 URL/版本/能力（流式、推送通知）/技能/默认输入输出模式/认证要求，支持自动发现。
- **Agent 发现**：Well‑Known URI（`/.well-known/agent.json`）、管理型注册表（企业集中目录）、直接配置（私有紧密耦合）。
- **通信与任务**：围绕异步任务（唯一 ID、提交→处理中→完成，支持并行）；消息含属性+多内容部分（文本/文件/JSON）；任务产出称 artifact；全程 HTTP(S)+JSON‑RPC 2.0，`contextId` 关联上下文。
- **交互机制**：同步请求/响应（`tasks/send`）、异步轮询、流式更新（SSE，`tasks/sendSubscribe`）、推送通知（Webhook）。支持多模态与多轮（`input-required` 请求补充信息）。

```python
# WeatherBot 的 Agent Card 示例（能力声明）
agent_card = {
    "name": "WeatherBot",
    "description": "提供准确的天气预报和历史数据。",
    "url": "http://weather-service.example.com/a2a",
    "version": "1.0.0",
    "capabilities": {"streaming": True, "pushNotifications": False, "stateTransitionHistory": True},
    "authentication": {"schemes": ["apiKey"]},
    "defaultInputModes": ["text"], "defaultOutputModes": ["text"],
    "skills": [
        {"id": "get_current_weather", "name": "获取当前天气", "description": "检索任意地点的实时天气。",
         "examples": ["巴黎现在的天气如何？"], "tags": ["weather", "current", "real-time"]},
        {"id": "get_forecast", "name": "获取天气预报", "description": "获取5天的天气预测。",
         "examples": ["纽约未来5天的天气预报"], "tags": ["weather", "forecast", "prediction"]}
    ]
}
```

```python
# 同步请求示例（sendTask，期望一次性完整答案）
sync_request = {
    "jsonrpc": "2.0", "id": "1", "method": "sendTask",
    "params": {
        "id": "task-001", "sessionId": "session-001",
        "message": {"role": "user", "parts": [{"type": "text", "text": "美元兑欧元汇率是多少？"}]},
        "acceptedOutputModes": ["text/plain"], "historyLength": 5
    }
}
# 流式请求用 method="sendTaskSubscribe"，建立持久连接持续返回增量结果。
```

> [!note] 安全性
> 内置双向 TLS（mTLS）加密认证、完整审计日志、Agent Card 声明认证要求、凭证经 OAuth 2.0 / API Key 走 HTTP 头（不暴露 URL/消息体）。

### 15.2 A2A 与 MCP 对比（p169）

| 维度 | **智能体间通信（A2A）** | **模型上下文协议（MCP）** |
|---|---|---|
| 关注点 | 智能体**间**协调、任务委托、通信 | LLM 与外部**数据/工具**的上下文结构化接口 |
| 互补 | A2A 编排多 Agent；MCP 连工具/资源 | 两者互补，非替代 |

### 15.3 实践应用与场景（p170）

多框架协作（ADK/LangChain/CrewAI 各自智能体通信）、自动化工作流编排（采集→分析→报告三段式智能体协同）、动态信息检索（主 Agent 向专门数据 Agent 请求实时市场数据）。

### 15.4 实战代码示例（ADK 搭建 A2A 服务器，p171-174）

```python
# ① 异步构建 ADK 日历 Agent（集成 CalendarToolset）
import datetime
from google.adk.agents import LlmAgent
from google.adk.tools.google_api_tool import CalendarToolset

async def create_agent(client_id, client_secret) -> LlmAgent:
    toolset = CalendarToolset(client_id=client_id, client_secret=client_secret)
    return LlmAgent(
        model='gemini-2.0-flash-001',
        name='calendar_agent',
        description="可帮助用户管理日历的Agent",
        instruction=f"""你是一个可以帮助用户管理日历的Agent。
用户会请求日历状态信息或修改日历。请使用提供的工具与日历API交互。
如未指定，默认使用'primary'日历。使用Calendar API时请采用RFC3339时间戳。
今天是{datetime.datetime.now()}。""",
        tools=await toolset.get_tools(),
    )
```

```python
# ② A2A 服务器主函数（Starlette + A2A 协议暴露日历 Agent）
import os, asyncio, uvicorn
from starlette.applications import Starlette
from starlette.routing import Route
from a2a import (AgentSkill, AgentCard, AgentCapabilities, DefaultRequestHandler, A2AStarletteApplication)
from adk import (Runner, InMemoryArtifactService, InMemorySessionService,
                 InMemoryMemoryService, ADKAgentExecutor, InMemoryTaskStore)

def main(host: str, port: int):
    skill = AgentSkill(id='check_availability', name='检查可用性',
                       description="使用Google Calendar检查用户某一时间段的空闲情况",
                       tags=['calendar'], examples=['我明天上午10点到11点有空吗？'])
    agent_card = AgentCard(name='Calendar Agent', description="可管理用户日历的Agent",
                           url=f'http://{host}:{port}/', version='1.0.0',
                           defaultInputModes=['text'], defaultOutputModes=['text'],
                           capabilities=AgentCapabilities(streaming=True), skills=[skill])
    adk_agent = asyncio.run(create_agent(os.getenv('GOOGLE_CLIENT_ID'), os.getenv('GOOGLE_CLIENT_SECRET')))
    runner = Runner(app_name=agent_card.name, agent=adk_agent,
                    artifact_service=InMemoryArtifactService(),
                    session_service=InMemorySessionService(),
                    memory_service=InMemoryMemoryService())
    agent_executor = ADKAgentExecutor(runner, agent_card)
    request_handler = DefaultRequestHandler(agent_executor=agent_executor, task_store=InMemoryTaskStore())
    a2a_app = A2AStarletteApplication(agent_card=agent_card, http_handler=request_handler)
    app = Starlette(routes=a2a_app.routes())
    uvicorn.run(app, host=host, port=port)
```

### 15.5 一图速览 / 关键要点（p174-175）

> [!tip] 经验法则（何时用 A2A）
> 需编排两个及以上智能体协作，**尤其跨框架**（ADK/LangGraph/CrewAI）；或各 Agent 需动态发现/调用他者能力时。适合模块化应用（数据分析委托一个、报告生成交另一个）。

- Google A2A 是开放、基于 HTTP 的标准，促进跨框架互操作。
- Agent Card 是数字身份，便于自动发现与理解能力。
- 支持同步 `tasks/send` 与流式 `tasks/sendSubscribe`、多轮 `input-required`。
- 鼓励模块化（专用 Agent 独立端口运行）；与**模型上下文协议（MCP）**互补。

### 15.6 与其他模式对比

| 维度 | **智能体间通信（A2A）** | **多智能体协作** | **模型上下文协议（MCP）** |
|---|---|---|---|
| 核心 | 跨框架 Agent 通信标准 | 同系统内多 Agent 编排 | LLM↔工具接口 |
| 边界 | 跨进程/跨厂商（黑盒） | 常同框架内 | 工具级 |
| 关系 | A2A 是多智能体协作的**标准化传输层**；MCP 供其内单个 Agent 连工具 | — | — |

> [!question] 自测
> 1. A2A 三类核心参与者？Agent Card 承载哪些关键信息、如何被发现（三种方式）？
> 2. A2A 支持哪四种交互机制？`sendTask` 与 `sendTaskSubscribe` 区别？
> 3. A2A 与**模型上下文协议（MCP）**关注点有何不同、如何互补？
> 4. A2A 安全机制有哪些（mTLS/审计日志/凭证处理）？


### 15.7 总结（p175）

> [!abstract] A2A 解决什么问题
> Agent 间通信（A2A）协议为打破**单体智能体孤岛**提供关键开放标准：通过统一的 **HTTP 框架**，实现不同平台（Google ADK、LangGraph、CrewAI）Agent 的**无缝协作与互操作**。

- **Agent Card** 作为数字身份，清晰定义智能体能力，支持动态发现。
- 协议灵活：涵盖**同步请求、异步轮询和实时流式**等多种交互模式。
- 支持**模块化、可扩展架构**，专用智能体可组合编排复杂自动化流程。
- **安全性为核心**：内置 mTLS 和认证机制保障通信安全。
- 与 [[MCP]] 互补：A2A 专注**高层智能体协调与任务委托**，MCP 为 LLM 与外部资源交互提供标准接口。

A2A 为构建更复杂、分布式、智能化的 [[Agent|多智能体]] 系统奠定基础，是协作型 AI 生态的关键支柱。

### 15.8 参考文献（p175）

- 陈博（2025 年 4 月 22 日）《Google A2A 项目入门教程》 - trickle.so
- Google A2A GitHub 仓库 - github.com
- Google Agent Development Kit (ADK) - google.github.io
- Agent-to-Agent (A2A) 协议入门 - codelabs.developers.google.com
- Google AgentDiscovery - a2a-protocol.org
- LangGraph、CrewAI、Google ADK 等框架智能体间通信 - trickle.so
- 使用 A2A 协议设计协作型多智能体系统 - oreilly.com

---

## 第 16 章：资源感知优化（p174）

> [!abstract] 本模式主线
> **意图**：让智能体在运行中动态监控并管理计算/时间/财务资源，在指定预算内实现目标或优化效率——在「更准但贵」与「更快更低廉」的模型/路径间做权衡，并具备回退与优雅降级。

### 16.1 模式概述与应用场景（p174-176）

例：金融分析师要即时初报→用快而廉的模型总结；要高精度投资决策且有预算→用慢而强的高阶模型。**关键策略是回退机制**：首选模型过载/限流时自动切默认或经济模型，保证连续而非完全失败。

场景：① 成本优化的 LLM 使用（复杂用大模型、简单用小车）；② 延迟敏感操作（实时选快路径）；③ 能效优化（边缘/电池受限）；④ 服务可靠性回退；⑤ 数据使用管理（摘要而非全量下载省带宽）；⑥ 自适应任务分配（按算力负载自分配）。

### 16.2 实战代码示例（p176-183）

**分层旅行规划器**：高层规划（拆解多步行程、逻辑决策）用 Gemini Pro；查航班/酒店/餐厅等重复网页查询用 Gemini Flash——复杂规划用高阶、简单工具调用用经济模型。

```python
# ① 不同成本的两个 Agent（概念结构）
from google.adk.agents import Agent

gemini_pro_agent = Agent(name="GeminiProAgent", model="gemini-2.5-pro",
                         description="复杂查询的高能力Agent。", instruction="你是复杂问题解决的专家助手。")
gemini_flash_agent = Agent(name="GeminiFlashAgent", model="gemini-2.5-flash",
                           description="简单问题的快速高效Agent。", instruction="你是简单问题的快速助手。")
```

```python
# ② 路由智能体：按查询词数分流到 Flash / Pro
from google.adk.agents import Agent, BaseAgent
from google.adk.agents.invocation_context import InvocationContext
from google.adk.events import Event

class QueryRouterAgent(BaseAgent):
    name: str = "QueryRouter"
    description: str = "根据复杂度将用户查询路由到合适的LLM Agent。"
    async def _run_async_impl(self, context: InvocationContext):
        user_query = context.current_message.text
        query_length = len(user_query.split())
        if query_length < 20:
            response = await gemini_flash_agent.run_async(context.current_message)
            yield Event(author=self.name, content=f"Flash Agent处理结果：{response}")
        else:
            response = await gemini_pro_agent.run_async(context.current_message)
            yield Event(author=self.name, content=f"Pro Agent处理结果：{response}")
```

```python
# ③ 批判智能体（Critique）：评估响应、反馈优化路由（间接优化资源分配）
CRITIC_SYSTEM_PROMPT = """你是**批判智能体**，负责协作研究助手系统的质量保证。
* 评估研究结果的事实正确性、全面性和潜在倾向。
* 识别缺失数据或推理不一致之处。
* 提出关键问题以完善理解；提供建设性建议探索不同角度。
* 验证最终输出的全面性与均衡性。所有批评须建设性。"""
# 持续发现 Flash 响应不足 → 优化路由逻辑（避免简单问题用Pro、复杂问题用Flash）。
```

#### OpenAI 实战代码（p179）

> [!abstract] 与 ADK 版的结构差异
> ADK 版靠 **`QueryRouterAgent` 按查询词数**（一个廉价启发式）分流；OpenAI 版则**先用一个模型把问题分三类**（`simple` / `reasoning` / `internet_search`），再分别路由到 `gpt-4o-mini` / `o4-mini` / `gpt-4o`（后者把 Google 搜索结果作为上下文增强）。
>
> **代价提示**：分类器本身也是一次 LLM 调用，会叠加成本与延迟——简单场景用廉价启发式（词数/关键词/规则）往往更划算。

```python
# ④ OpenAI 实战：三类问题路由（simple→4o-mini / reasoning→o4-mini / internet_search→4o+Google搜索）
def classify_prompt(prompt: str) -> dict:  # 用 gpt-4o 分类为 simple/reasoning/internet_search
    ...
def generate_response(prompt, classification, search_results=None) -> str:
    if classification == "simple":      model = "gpt-4o-mini"
    elif classification == "reasoning": model = "o4-mini"
    elif classification == "internet_search":
        model = "gpt-4o"  # 将 Google 搜索结果作为上下文增强
    return client.chat.completions.create(model=model, messages=[...]).choices[0].message.content
```

#### OpenRouter 实战代码（p182）

> [!tip] 把回退交给网关
> **自动模型选择**：`"model": "openrouter/auto"` 由网关挑模型；**顺序模型回退**：指定优先级列表 `["anthropic/claude-3.5-sonnet", "gryphe/mythomax-l2-13b"]`，首选故障自动切下一个。
>
> 与自研"批判智能体 + 路由"相比，OpenRouter 的回退是**传输层**的（只看可用性/错误），不看**答案质量**；批判智能体则是**语义层**的（省了但仍要正确）。两者互补。

> [!note] OpenRouter：统一接口支持数百模型 + 自动故障转移/成本优化
> - 自动模型选择：`"model": "openrouter/auto"`。
> - 顺序模型回退：指定优先级列表 `["anthropic/claude-3.5-sonnet", "gryphe/mythomax-l2-13b"]`，首选故障自动切下一个。

### 16.3 优化技术谱系与要点（p183-186）

**技术谱系**（超越动态模型切换）：动态模型切换、自适应工具选择、上下文剪枝与摘要、主动资源预测、成本敏感探索、能效部署、并行与分布式计算感知、学习型资源分配策略、优雅降级与回退。

> [!tip] 经验法则（何时用资源感知优化）
> 需严格控制 API/算力成本、构建延迟敏感应用、部署电池受限边缘设备、程序化平衡质量与成本、管理多步复杂工作流时采用。

- 路由智能体先分类复杂度再分流；批判智能体评估质量反馈优化路由。
- 多智能体架构（答题/路由/批判各司其职）提升可扩展性。
- 与**异常处理与恢复**的回退/降级机制天然呼应。

### 16.4 与其他模式对比

| 维度 | **资源感知优化** | **路由** | **多智能体协作** |
|---|---|---|---|
| 核心 | 资源（算/时/财）权衡+回退 | 按条件选后续动作 | 分工协作 |
| 手段 | 动态模型切换/批判反馈 | 分类器分流 | 子 Agent 编排 |
| 关系 | 路由是其主要实现手段；多 Agent 架构是其载体；回退呼应**异常处理与恢复** | — | — |

> [!question] 自测
> 1. 资源感知优化的「回退机制」解决什么？与**异常处理与恢复**的降级有何联系？
> 2. 分层旅行规划器为何高层用 Pro、查航班用 Flash？路由智能体按什么指标分流？
> 3. 批判智能体如何「间接」优化资源分配（即便不直接管预算）？
> 4. 资源优化技术谱系中，上下文剪枝与摘要、主动资源预测、学习型资源分配各是什么？


### 16.5 总结（p185-186）

> [!abstract] 资源感知优化的现实价值
> 它是智能体开发的基础，使其**在现实约束下高效运行**：通过管理计算、时间和财务资源，实现**性能与成本的最优平衡**。

关键技术：**动态模型切换、自适应工具选择、上下文剪枝与摘要**至关重要；**学习型资源分配策略**和**优雅降级机制**进一步增强适应性和韧性。把这些优化原则融入智能体设计，是构建**可扩展、健壮、可持续** AI 系统的关键。

### 16.6 参考文献（p186）

- Google Agent Development Kit (ADK) - google.github.io
- Gemini Flash 2.5 & Gemini 2.5 Pro - aistudio.google.com
- OpenRouter - openrouter.ai

> [!tip] 九类资源优化技术（原文清单，建议背提纲）
> 动态模型切换 / 自适应工具选择 / 上下文剪枝与摘要 / 主动资源预测 / 成本敏感探索（多智能体通信成本）/ 能效部署 / 并行与分布式计算感知 / 学习型资源分配 / 优雅降级与回退（+ 关键任务优先级分配）。

---

## 第 17 章：推理技术（p184）

> [!abstract] 本模式主线
> **意图**：让智能体的内部推理过程显式化——分解问题、探索中间步骤、在推理阶段分配更多计算（「思考时间」），从而得出更稳健准确的结论。核心是 CoT / ToT / 自我纠错 / ReAct / RLVR 等推理框架。

### 17.1 模式概述与应用场景（p184-187）

核心原则：**推理阶段分配更多计算资源**（更多处理时间/步骤）显著提升复杂问题的准确性、连贯性、健壮性。智能体可迭代优化、探索多路径、调外部工具。

场景：复杂问答（多跳）、数学求解（拆解+代码执行验证）、代码调试生成（自我纠错）、战略规划（ReAct）、医学诊断、法律分析。

### 17.2 关键推理技术（p187-193）

> [!abstract] 目录对应关系
> 原书把本章正文统一称为「**推理技术**」（TOC p187），本节按其列出的六到七项技术逐条展开。核心立场：**把「思考」显式化**，才能兼具准确性与可调试性。

- **CoT（链式思维）**：引导模型生成中间推理步骤而非直接作答；实现为 few-shot 或「逐步思考」指令。提高透明度、可调试。
- **ToT（树式思维）**：探索多条推理路径成树状，可回溯、自我纠错、选最优，适合战略/决策。
- **自我纠错（Self-correction）**：对生成内容与中间思考自评，发现歧义/缺失/错误并迭代优化（呼应第4章）。
- **PALMs（程序辅助 LM）**：LLM 生成并执行代码（Python）将计算/逻辑交确定性环境（见 ADK 代码执行）。
- **RLVR（可验证奖励强化学习）**：推理前分配可变思考时间生成长动态推理链，支持自我纠错回溯；在**有标准答案**问题（数学/代码）上试错学习，无需人工监督，生成「推理轨迹」。
- **ReAct（推理+行动）**：「思考→行动→观察→思考…」循环，结合工具调用与环境交互，比线性 CoT 更灵活健壮。
- **CoD（辩论链）/ GoD（辩论图）**：多模型协作辩论；GoD 将讨论建模为动态非线性网络（支持/反驳边），结论是「最有力和可验证的论点集」。

```python
# ADK：PALMs 概念——SearchAgent + CodeAgent 由 RootAgent 经 AgentTool 编排
from google.adk.tools import agent_tool, google_search
from google.adk.agents import Agent
from google.adk.code_executors import BuiltInCodeExecutor

search_agent = Agent(model='gemini-2.0-flash', name='SearchAgent',
                     instruction="你是Google搜索专家", tools=[google_search])
coding_agent = Agent(model='gemini-2.0-flash', name='CodeAgent',
                     instruction="你是代码执行专家", code_executor=[BuiltInCodeExecutor])
root_agent = Agent(name="RootAgent", model="gemini-2.0-flash", description="Root Agent",
                   tools=[agent_tool.AgentTool(agent=search_agent),
                           agent_tool.AgentTool(agent=coding_agent)])
```

### 17.3 进阶：MASS、推理扩展定律、DeepSearch（p193-197）

- **MASS（多智能体系统搜索）**：三阶段自动优化 MAS 设计——① 块级提示优化 → ② 工作流拓扑优化（影响加权搜索）→ ③ 工作流级提示优化。原则：先优化单体再组合系统；优先探索有影响力拓扑；全局建模依赖。
#### 推理扩展定律（p194）

- **推理扩展定律（Inference Scaling Law）**：性能不仅取决于模型大小，也取决于「思考时间」——小模型在推理预算充足时甚至可超越大模型简单推理；挑战「模型越大越好」直觉。
- **DeepSearch（Gemini 2.5 + LangGraph 全栈模板）**：生成查询→Web 检索→反思→最终答案的多次反思循环。

```python
# DeepSearch / LangGraph 图：generate_query →(并行) web_research → reflection →(条件) web_research | finalize_answer
from langgraph.graph import StateGraph, START, END
builder = StateGraph(OverallState, config_schema=Configuration)
builder.add_node("generate_query", generate_query)
builder.add_node("web_research", web_research)
builder.add_node("reflection", reflection)
builder.add_node("finalize_answer", finalize_answer)
builder.add_edge(START, "generate_query")
builder.add_conditional_edges("generate_query", continue_to_web_research, ["web_research"])
builder.add_edge("web_research", "reflection")
builder.add_conditional_edges("reflection", evaluate_research, ["web_research", "finalize_answer"])
builder.add_edge("finalize_answer", END)
graph = builder.compile(name="pro-search-agent")
```

> [!abstract] 智能体如何「思考」？（p196）
> ① **思考**（生成文本思考，分解问题/制定计划/分析现状，使推理透明可控）→ ② **行动**（据思考从预定义动作集中选择：在线搜索/信息检索/给出最终答案）→ ③ **观察**（据行动获得环境反馈，如搜索结果或网页内容）。**此循环不断重复，直到智能体认为已获得最终解决方案并执行「结束」动作**。
>
> 该方法依赖 LLM 的高级推理与规划能力；ReAct 框架常用**少样本学习**，向 LLM 提供人类问题解决示例，指导智能体有效结合思考与行动。**思考频率可按任务调整**：知识密集型任务（如事实核查）通常每步都插入思考以保证逻辑流畅；决策型任务（如环境导航）则可灵活插入思考。

> [!note] 智能体「思考」循环
> ① 思考（生成文本思考分解/计划）→ ② 行动（选预定义动作：搜索/检索/最终答案）→ ③ 观察（环境反馈）。循环至「结束」动作。思考频率可按任务调整（事实核查每步插思考；导航决策灵活插）。

### 17.4 一图速览 / 关键要点（p197-198）

> [!tip] 经验法则（何时用推理技术）
> 问题无法一次性解决，需分解、多步逻辑、外部数据/工具交互、战略规划与适应时优先采用；适用于「思考过程」与最终答案同等重要的任务。

- CoT 是内部独白，将复杂目标拆为可执行动作序列。
- 推理扩展定律：更多思考时间→更高质量自主行动。
- ToT + 自我纠错赋予深度思考；CoD 推动单体→多智能体协作。
- MASS 自动优化提示与拓扑；Deep Research 展示长期自主调查能力。

### 17.5 与其他模式对比

| 维度 | **推理技术** | **反思** | **规划** | **工具使用** |
|---|---|---|---|---|
| 核心 | 显式推理/思考过程 | 评输出优质量 | 拆多步计划 | 调外部能力 |
| 关系 | ReAct=推理+行动；CoT 是反思内部机制；规划靠推理分解；推理常借工具（PALMs） | — | — | — |

> [!question] 自测
> 1. CoT 与 ToT 区别？自我纠错在推理中处于什么位置？
> 2. ReAct 的「思考-行动-观察」循环为何比线性 CoT 更健壮？
> 3. 推理扩展定律挑战了什么直觉？小模型如何借「思考时间」超越大模型？
> 4. RLVR 为何只需「有标准答案」问题？DeepSearch 的反思循环如何工作？


### 17.6 总结（p198）

> [!abstract] 从被动工具到自主智能体
> 现代 AI 正进化为能通过**结构化推理**解决复杂目标的自主智能体。行为始于 [[链式思维]]（CoT）驱动的内部独白以制定连贯计划；真正的自主性依赖**自我纠错**和 [[思维树]]（ToT），能评估多种策略并独立优化结果；[[ReAct]] 实现从思考到行动的跃迁，形成「**思考-行动-观察**」核心循环。

- 深度思考能力依赖**推理扩展定律**——更多「思考时间」带来更强自主行动能力。
- **多智能体系统是下一个前沿**，辩论链（CoD）等框架实现协作共识。
- Deep Research 等应用已展示智能体可**自主完成复杂多步调查**。
- 最终目标：打造**可靠、透明的自主智能体**，独立管理和解决复杂问题。

### 17.7 参考文献（p199）

- Wei 等（2022），《Chain-of-Thought Prompting Elicits Reasoning in Large Language Models》
- Yao 等（2023），《Tree of Thoughts: Deliberate Problem Solving with Large Language Models》
- Gao 等（2023），《Program-Aided Language Models》
- Yao 等（2023），《ReAct: Synergizing Reasoning and Acting in Models》
- 《Inference Scaling Laws: An Empirical Analysis of Compute-Optimal Inference for LLM Problem-Solving》（2024）
- 《Multi-Agent Design: Optimizing Agents with Better Prompts and Topologies》- arxiv.org/abs/2502.02533

> [!note] 术语对照
> 本附录/术语表将 CoT 译为「思维链」、ToT 译为「思维树」；第 17 章正文亦有「链式思维/树式思维」译法，属同一对概念。

---

## 第 18 章：护栏与安全模式（p187）

> [!abstract] 本模式主线
> **意图**：作为保护层引导智能体行为与输出，防止有害/偏见/无关/不良响应。可在输入验证、输出过滤、行为约束、工具限制、外部审核、人类介入多阶段实施。**目标不是限制能力，而是确保稳健、可信、有益。**

### 18.1 模式概述与应用场景（p187-188）

> [!warning] 多层防御
> 护栏可在：输入验证/清洗（过滤恶意）、输出过滤/后处理（检测有毒/偏见）、行为约束（提示级）、工具使用限制、外部内容审核 API、Human-in-the-Loop。还可用**轻量模型（如 Gemini Flash Lite）作快速额外防线**预筛查主模型输入输出。

场景：客服（拒有害建议/转人工）、内容生成（后处理过滤）、教育助教（防错答/偏见）、法律助手（防越权法律建议）、HR（防歧视）、社媒审核、科研助手（防伪造数据）。

### 18.2 实战代码示例：CrewAI 内容策略执行者（p188-193）

多层防御：输入清洗+验证（内容审核 API / Pydantic 校验结构化输入）、限制敏感话题、监控可观测性、try-except+指数退避、关键决策集成人工介入；用专用 Agent 而非通用型。

```python
# CrewAI 安全层：专用 policy_enforcer_agent 用 SAFETY_GUARDRAIL_PROMPT 预筛查，输出严格 JSON
from pydantic import BaseModel, Field, ValidationError
from crewai import Agent, Task, Crew, Process, LLM

class PolicyEvaluation(BaseModel):   # 结构化护栏输出
    compliance_status: str = Field(description="compliant 或 non-compliant")
    evaluation_summary: str
    triggered_policies: list[str]

def validate_policy_evaluation(output):  # 技术护栏：解析+校验 LLM 输出格式
    # 处理 TaskOutput / 字符串 / markdown ```json，model_validate，逻辑检查
    ...
    return True, evaluation

policy_enforcer_agent = Agent(role='AI 内容政策执行者', goal='严格筛查用户输入',
    backstory='公正严格的AI', allow_delegation=False,
    llm=LLM(model="gemini/gemini-2.0-flash", temperature=0.0))  # 快+廉+零温度保严格
evaluate_input_task = Task(description=f"{SAFETY_GUARDRAIL_PROMPT}\n用户输入：'{{user_input}}'",
    agent=policy_enforcer_agent, guardrail=validate_policy_evaluation,
    output_pydantic=PolicyEvaluation)
crew = Crew(agents=[policy_enforcer_agent], tasks=[evaluate_input_task], process=Process.sequential)
# run_guardrail_crew(user_input) → (是否合规, 摘要, 触发政策)；不合规则阻止主AI处理
```

### 18.3 Vertex AI 工具调用前参数校验回调（p194-195）

```python
# ADK：before_tool_callback 在工具执行前校验参数（如 user_id 须与会话状态一致）
from google.adk.agents import Agent
from google.adk.tools.base_tool import BaseTool
from google.adk.tools.tool_context import ToolContext

def validate_tool_params(tool: BaseTool, args: dict, tool_context: ToolContext) -> dict | None:
    expected_user_id = tool_context.state.get("session_user_id")
    actual = args.get("user_id_param")
    if actual and actual != expected_user_id:
        return {"status": "error", "error_message": "工具调用被阻止：用户ID校验未通过"}
    return None  # 允许执行

root_agent = Agent(model='gemini-2.0-flash-exp', name='root_agent',
                   instruction="你是一个负责校验工具调用的根智能体。",
                   before_tool_callback=validate_tool_params, tools=[...])
```

### 18.4 工程化可靠智能体（p195-196）

- **检查点与回滚**：类似数据库事务提交/回滚，是容错设计核心。
- **模块化与关注点分离**：多个专用 Agent/工具协作（检索/分析/沟通），易调试、故障隔离。
- **结构化日志可观测性**：记录完整「思考链路」、工具调用、数据、决策、信心分数。
- **最小权限原则**：智能体只获完成任务的最小权限（如只能访问新闻 API，不能读私有文件）。

### 18.5 一图速览 / 关键要点（p196-197）

> [!tip] 经验法则（何时用护栏）
> 只要智能体输出可能影响用户/系统/业务声誉都应实施；面向用户的自主 Agent、内容平台、处理敏感信息（金融/医疗/法律）的系统至关重要。

- 多层防御组合最稳健；需持续监控、评估、优化。
- 视智能体为复杂软件系统，应用容错/状态管理/全面测试等传统工程实践。
- 与**人类参与环节（HITL）**的升级、**异常处理与恢复**的失败处理天然衔接。

### 18.6 与其他模式对比

| 维度 | **护栏与安全模式** | **人类参与环节（HITL）** | **异常处理与恢复** |
|---|---|---|---|
| 核心 | 预防/过滤不良输出与行为 | 人类监督决策 | 故障后恢复 |
| 阶段 | 输入/输出/行为/工具多层 | 关键节点升级 | 运行期错误 |
| 关系 | HITL 是护栏的「人工介入」层；护栏预筛降低异常触发 | — | — |

> [!question] 自测
> 1. 护栏可在哪六个阶段实施？为何用轻量模型作「快速额外防线」？
> 2. CrewAI 示例中 Pydantic `PolicyEvaluation` 与 `validate_policy_evaluation` 各起什么作用？
> 3. ADK `before_tool_callback` 如何实现工具调用前参数校验？最小权限原则是什么？
> 4. 工程化可靠智能体的四项原则（检查点回滚/模块化/可观测性/最小权限）？


### 18.7 总结（p210）

> [!abstract] 护栏是承诺而非负担
> 有效护栏的实施是**负责任 AI 开发的核心承诺，超越技术层面**。战略性应用安全模式，可让开发者构建**既稳健高效、又可信有益**的智能体。

- **多层防御**：从输入验证一路到人工介入，抵御意外或有害输出。
- **护栏需持续评估和优化**，适应新挑战，确保长期合规。
- 最终，**精心设计的护栏让 AI 能安全、高效地服务于人类需求**。

### 18.8 参考文献（p210）

- Google AI 安全原则 - ai.google
- OpenAI API 内容审核指南 - platform.openai.com
- 提示注入 - wikipedia.org

> [!tip] 工程四原则（原文强调，值得单独记）
> **容错设计 / 模块化 / 可观测性 / 最小权限**。其中「最小权限」尤其关键：智能体只应获得完成任务所需的最小权限（如只能访问新闻 API，不能读私有文件），以最小化错误或攻击的影响范围。

---

## 第 19 章：评估与监控（p198）

> [!abstract] 本模式主线
> **意图**：系统性评估智能体有效性、效率、合规性并持续测量——包括指标定义、反馈回路、报告系统，确保实际环境表现符合预期。超越传统「通过/失败」测试，覆盖轨迹与主观质量。

### 19.1 模式概述与应用场景（p198-199）

场景：生产性能追踪（准确率/延迟/资源）、A/B 测试优化、合规安全审计、企业治理（AI「合同」）、漂移检测（概念漂移）、异常行为检测、学习进度评估。

### 19.2 实战代码示例（p199-203）

```python
# ① 响应准确率（严格匹配，仅适用简单场景；实际需语义相似度/LLM评审/RAG指标）
def evaluate_response_accuracy(agent_output, expected_output) -> float:
    return 1.0 if agent_output.strip().lower() == expected_output.strip().lower() else 0.0

# ② LLM Token 用量追踪（成本管控）
class LLMInteractionMonitor:
    def __init__(self): self.total_input_tokens = 0; self.total_output_tokens = 0
    def record_interaction(self, prompt, response):
        self.total_input_tokens += len(prompt.split())   # 实际用 API 计数器
        self.total_output_tokens += len(response.split())
    def get_total_tokens(self): return self.total_input_tokens, self.total_output_tokens

# ③ LLM-as-a-Judge：法律调查问卷质量评审（rubric 打分 1-5，输出 JSON）
class LLMJudgeForLegalSurvey:
    def judge_survey_question(self, q) -> dict:
        # Gemini 按 LEGAL_SURVEY_RUBRIC 输出 overall_score/rationale/detailed_feedback/...
        ...
```

**评估方法对比**：

| 方法 | 优势 | 劣势 |
|---|---|---|
| 人工评估 | 捕捉细微行为 | 难规模化、成本高、主观 |
| LLM 评审 | 一致、高效、可扩展 | 可能忽略中间步骤，受 LLM 能力限 |
| 自动化指标 | 可扩展、客观 | 难全面覆盖智能体能力 |

### 19.3 智能体轨迹评估（p216）

> [!abstract] 为什么必须评估「轨迹」而不只是「结果」
> 传统测试只判通过/失败，但智能体行为具**概率性**，需要**定性分析决策质量 + 推理过程 + 最终结果**。轨迹（trajectory）是执行任务的完整日志——所有**思考、行动（工具调用）和观察**——把它与**理想路径（ground-truth path）**对比，才能定位「结果对但过程错」或「过程对但最后一步崩了」。

对比粒度（原书四类匹配方式）：

| 匹配方式 | 判据 | 适用 |
|---|---|---|
| **精确匹配（exact）** | 实际工具序列与理想序列完全一致 | 流程固定的任务，最严格 |
| **顺序匹配（in-order）** | 理想步骤按顺序出现，中间允许插入额外步骤 | 允许多查一次但要保持关键顺序 |
| **任意序匹配（any-order）** | 理想步骤全都出现即可，不要求顺序 | 子任务间真正独立的场景 |
| **查准/查全（precision & recall）** | 关注是否用对了工具、有没有漏用关键工具 | 工具集较大、存在多种正确解 |
| **单工具使用（single-tool）** | 判断某个特定工具是否被调用 | 只关心「有没有做某件关键的事」 |

> [!warning] 常见坑
> ① 用「精确匹配」评估本就允许多解的任务 → 误报率高到不可用；② 只看最终答案通过率 → 掩盖了「碰巧答对」的不稳定过程；③ 轨迹日志不全（缺少工具入参）→ 事后无法复盘。ADK 用**测试文件**（单会话单元测试）与 **`evalset` 文件**（多会话集成测试）两级承载。

> [!note] ADK 支持方式
> 支持测试文件（单会话单元）与 `evalset` 文件（多会话集成），前者断言一条轨迹，后者统计一批轨迹的通过率与各项指标。

---

> [!note] 智能体轨迹评估
> 传统测试只判通过/失败，智能体行为具概率性，需定性分析决策质量+推理过程+最终结果。对比实际步骤与理想路径（精确/顺序/任意序匹配、查准查全、单工具使用）。ADK 支持测试文件（单会话单元）与 evalset 文件（多轮集成）。

### 19.4 从智能体到「承包商」（Agent Companion，p203-204）

四支柱：① **正式合同**（任务唯一真相来源，明确交付物/数据源/范围/成本/时限）；② **动态协商与反馈**（合同是对话起点，可反馈数据不可用等歧义）；③ **质量导向迭代执行**（自验证、跑合同定义的单测，仅提交全过版本）；④ **分层分解与子合同**（主承包商拆子任务分配给专用 Agent）。

### 19.5 Google ADK 评估框架（p204-205）

三种方式：① Web UI（`adk web`）交互式评估与数据集生成；② pytest 集成（`AgentEvaluator.evaluate` 接 CI/CD）；③ 命令行（`adk eval` 指定 evalset，自动化构建验证）。

### 19.6 一图速览 / 关键要点（p205-207）

> [!tip] 经验法则（何时用评估与监控）
> 智能体部署生产、需实时性能与可靠性；系统比较版本/模型驱动优化；合规安全要求高；性能可能因数据/环境变化漂移（需异常检测）；需评估复杂行为（轨迹/主观输出）。

- 超越简单准确率：延迟、Token 用量、轨迹、主观质量（有用性）。
- LLM 评审（LLM-as-a-Judge）日益重要。
- ADK 提供单元（测试文件）+集成（evalset）结构化评估。
- 从简单提示转向正式「合同」提升高风险管理可靠性。

### 19.7 与其他模式对比

| 维度 | **评估与监控** | **目标设定与监控** | **护栏与安全模式** |
|---|---|---|---|
| 核心 | 客观测性能/合规 | 设目标+主观进度 | 防不良输出 |
| 手段 | 指标/轨迹/LLM评审/合同 | 目标感+反馈回路 | 多层过滤 |
| 关系 | 监控为护栏与异常提供依据；承包商合同呼应目标设定 | — | — |

> [!question] 自测
> 1. 三类评估方法（人工/LLM评审/自动化指标）优劣？为何需「轨迹评估」？
> 2. ADK 的三种评估方式（Web UI / pytest / adk eval）各适合什么？
> 3. 「承包商」模型四支柱？为何说它比简单提示更可靠？
> 4. 测试文件与 evalset 文件区别？评估方法对比表中 LLM 评审的劣势？


### 19.8 总结（p220）

有效评估智能体需**超越简单准确率检查**，采用持续、多维度的动态环境性能评估：包括**延迟、资源消耗**（如 LLM Token 用量）等实际指标，以及**轨迹分析**和主观质量评估（如有用性）。

- LLM 评审（LLM-as-judge）等创新方法日益重要；**Google ADK** 为单元和集成测试提供结构化工具（测试文件 / `evalset` 文件）。
- 多智能体系统评估重点转向**协作与整体表现**。
- 为保障关键应用可靠性，范式正从「简单提示驱动」转向正式**合同绑定的高级「承包商」**：明确定义、协商、分解和自我验证，满足高质量标准。

> [!abstract] 金句
> 这种结构化方法让智能体**从不可预测工具升级为可问责系统**，推动 AI 在关键领域的可信部署。

### 19.9 参考文献（p220）

- ADK Web - github.com
- ADK 评估文档 - google.github.io
- LLM 智能体评估综述 - arxiv.org
- Agent-as-a-Judge: 智能体评估 Agent - arxiv.org
- Agent Companion (Gulli 等) - kaggle.com

> [!question] 自测
> 为什么评估智能体比传统软件难？**轨迹评估**看的是哪三样东西（思考 / 行动 / 观察）？ADK 三种评估入口分别解决什么场景？

---

## 第 20 章：优先级排序（p208）

> [!abstract] 本模式主线
> **意图**：让智能体根据任务的重要性、紧急性、依赖关系、既定标准评估排序，将精力聚焦最关键任务——解决复杂动态环境下「大量潜在行动+目标冲突+资源有限」导致的低效与失效。

### 20.1 模式概述与应用场景（p208-209）

核心要素：① 标准定义（紧急性/重要性/依赖关系/资源可用性/成本收益/用户偏好）；② 任务评估（规则→评分体系→LLM 推理）；③ 调度选择逻辑（队列/高级规划）；④ 动态优先级调整（新关键事件/临近截止时改优先级）。层级：总体目标排序 / 子任务排序 / 下一步行动选择。

场景：自动化客服（紧急故障优先、高价值客户优先）、云资源调度（高峰保关键应用）、自动驾驶（制动优先于保持车道）、金融交易、项目管理、网络安全（按威胁严重性）、个人助理。

### 20.2 实战代码示例：LangChain 项目经理智能体（p209-213）

```python
# 项目经理 Agent：用 Task(Pydantic) + SuperSimpleTaskManager + 工具集，按 P0/P1/P2 排序分配
from langchain.agents import AgentExecutor, create_react_agent
from langchain_core.prompts import ChatPromptTemplate
from pydantic import BaseModel, Field

class Task(BaseModel):
    id: str; description: str; priority: str | None = None  # P0/P1/P2
    assigned_to: str | None = None

class SuperSimpleTaskManager:
    def __init__(self): self.tasks = {}; self.next_task_id = 1
    def create_task(self, description): ...
    def update_task(self, task_id, **kwargs): ...   # model_copy 安全更新
    def list_all_tasks(self): ...

pm_tools = [Tool(name="create_new_task", func=create_new_task_tool, args_schema=CreateTaskArgs),
            Tool(name="assign_priority_to_task", func=assign_priority_to_task_tool, args_schema=PriorityArgs),
            Tool(name="assign_task_to_worker", func=assign_task_to_worker_tool, args_schema=AssignWorkerArgs),
            Tool(name="list_all_tasks", func=task_manager.list_all_tasks)]
pm_prompt = ChatPromptTemplate.from_messages([
    ("system", """你是项目经理LLM Agent。收到请求：1.先create_new_task取ID；
    2.若提优先级(紧急/ASAP/关键)→P0，提人员→分配；3.缺失则默认P1+Worker A；
    4.最后list_all_tasks。优先级P0>P1>P2。"""),
    ("placeholder","{chat_history}"), ("human","{input}"), ("placeholder","{agent_scratchpad}")])
pm_agent = create_react_agent(llm, pm_tools, pm_prompt)
pm_agent_executor = AgentExecutor(agent=pm_agent, tools=pm_tools, verbose=True,
    handle_parsing_errors=True, memory=ConversationBufferMemory(memory_key="chat_history"))
# run_simulation()：紧急登录系统(ASAP,Worker B)→P0；常规审核内容→P1
```

### 20.3 一图速览 / 关键要点（p213-214）

> [!tip] 经验法则（何时用优先级排序）
> 资源受限、任务/目标冲突的动态环境下自主管管多项任务时采用。

- 按紧急性/重要性/依赖关系评估排序。
- 动态优先级调整使智能体实时响应变化。
- 可应用于战略目标与即时战术决策多层。
- 与**目标设定与监控**（目标驱动）、**资源感知优化**（资源权衡）互补。

### 20.4 与其他模式对比

| 维度 | **优先级排序** | **规划** | **资源感知优化** |
|---|---|---|---|
| 核心 | 任务/目标排序聚焦关键 | 拆多步计划 | 资源(算/时/财)权衡 |
| 关系 | 优先级是规划的执行依据；资源约束是排序标准之一 | — | — |

> [!question] 自测
> 1. 优先级排序四核心要素？可发生在哪三个层级？
> 2. 项目经理 Agent 如何用 P0/P1/P2 + 默认规则处理模糊请求？
> 3. 动态优先级调整为何是智能体本质特性（区别于普通脚本）？
> 4. 优先级排序与**规划**、**资源感知优化**如何互补？


### 20.5 总结（p227）

[[优先级排序]] 模式是高效智能体的基石，使系统能有目的地应对动态环境的复杂挑战：自主评估众多冲突任务和目标、合理分配有限资源、做出理性决策。**它不仅仅是执行任务，更让系统具备主动、战略性的决策能力**——通过权衡**紧急性、重要性和依赖关系**，展现出类似人类的高级推理过程。

**动态优先级调整**是关键特性，使智能体能根据实时变化自主调整关注重点。正如代码示例所示，智能体能理解模糊请求、自主选择并使用合适工具、合理安排行动顺序——**这种自我管理能力是智能体系统与普通自动化脚本的本质区别**。

### 20.6 参考文献（p228）

- 人工智能在项目管理中的安全性研究：以 AI 驱动的项目调度与资源分配为例 - irejournals.com
- 敏捷软件项目管理中的 AI 决策支持系统：提升风险规避与资源分配 - mdpi.com

> [!note] 补齐 TOC 缺口
> 原书目录本章仅有「优先级排序模式概述 / 实践应用与场景 / 一图速览 / 关键要点 / 总结 / 参考文献」，代码示例为用户在正文中自行整理的 LangChain 项目经理智能体实现。

---

## 第 21 章：探索与发现（p216）

> [!abstract] 本模式主线
> **意图**：让智能体主动寻找新信息、发现可能性、识别「未知的未知」模式——不同于反应式行为或在预定义解空间内优化，核心是主动进入陌生领域、试新方法、生成新知识。适用于开放式/复杂/快速变化领域。

### 21.1 模式概述与应用场景（p216）

示例：科学研究自动化（提假设/设计实验）、游戏策略生成（AlphaGo 发现漏洞）、市场调研趋势发现、安全漏洞发现、创意内容生成、个性化教育培训。

### 21.2 Google Co-Scientist（p216-218）

Google Research 科学协作 AI（基于 Gemini），多智能体框架模拟协作迭代：

| 智能体 | 功能 |
|---|---|
| 生成智能体 | 文献探索+模拟辩论，提初步假设 |
| 反思智能体 | 同行评审，评正确性/新颖性/质量 |
| 排序智能体 | Elo 排名，模拟辩论比较排序优先假设 |
| 进化智能体 | 持续优化高排名假设，探索非常规推理 |
| 邻近智能体 | 计算邻近图聚类相似观点，辅助探索 |
| 元评审智能体 | 综合评审与辩论，识别共性推动改进 |

「生成-辩论-进化」迭代 + 测试时计算扩展。验证：GPQA「钻石集」top-1 准确率 78.4%；AML 药物再利用发现 KIRA6（体外证实抑制肿瘤）；肝纤维化新表观靶点（人源类器官验证）；独立复现 cf-PICIs 发现。安全：1200 对抗目标有效拒绝危险输入。强调「科学家在环」增强而非替代。

### 21.3 Agent Laboratory 实践代码（p218-222）

自主科研框架（MIT 许可），阶段：① 文献综述（arXiv）② 实验（Python 执行/HF 模型）③ 报告撰写（LaTeX）④ 知识共享（AgentRxiv 去中心化成果库）。三智能体评审机制模拟人类多元评判；角色：教授（议程）/博士后（执行）/评审/ML 工程/软件工程。

```python
# 三智能体评审机制（模拟人类评审的多样性视角）
class ReviewersAgent:
    def inference(self, plan, report):
        reviewer_1 = "严苛但公正的评审，关注实验是否带来研究洞见"
        review_1 = get_score(plan, report, self.model, reviewer_1, self.openai_api_key)
        reviewer_2 = "严苛且批判，关注研究是否对领域有影响"
        review_2 = get_score(plan, report, self.model, reviewer_2, self.openai_api_key)
        reviewer_3 = "严苛但开放，关注是否有前所未有的新观点"
        review_3 = get_score(plan, report, self.model, reviewer_3, self.openai_api_key)
        return f"评审#1:\n{review_1},\n评审#2:\n{review_2},\n评审#3:\n{review_3}"
# get_score() 按模板输出 Summary/Strengths/Weaknesses/Originality/Quality/.../Decision(Accept|Reject)
```

### 21.4 一图速览 / 关键要点（p222-224）

> [!tip] 经验法则（何时用探索与发现）
> 任务处于开放式、复杂或快速变化领域、解空间未完全定义时优先采用；目标是发现「未知的未知」，而非仅优化已知流程。

- 多智能体框架最能体现高级探索行为（生成/评审/进化）。
- Co-Scientist 自主生成假设设计实验；Agent Laboratory 自动化科研全生命周期。
- 需高度安全与伦理保障；增强而非替代人类智力。

### 21.5 与其他模式对比

| 维度 | **探索与发现** | **推理技术** | **多智能体协作** |
|---|---|---|---|
| 核心 | 主动探索未知/生成新知 | 显式推理分解 | 分工协作 |
| 关系 | 常借多智能体协作 + 推理技术实现；Co-Scientist 即二者结合 | — | — |

> [!question] 自测
> 1. 探索与发现模式与「反应式行为/预定义解空间优化」的根本区别？目标是发现什么？
> 2. Google Co-Scientist 六类智能体各自职责？「测试时计算扩展」起什么作用？
> 3. Agent Laboratory 四阶段？三智能体评审机制为何模拟人类多样性？
> 4. 该模式常结合哪两种其他模式（从**推理技术**、**多智能体协作**中选）？


### 21.6 总结（p237）

> [!abstract] 探索与发现是「真正智能体」的判据
> 它定义了智能体**超越被动执行、主动探索环境**的能力。这种内在驱动力使 AI 能在复杂领域自主行动：不仅完成任务，还能**独立设定子目标、发现新信息**。

- 多智能体框架最能体现高级智能体行为，每个智能体在协作中承担**主动角色**。
- **Google Co-Scientist**：智能体自主生成、辩论和进化科学假设。
- **Agent Laboratory**：模拟人类科研团队层级结构，实现整个发现生命周期的自我管理。
- 核心在于**协调涌现的智能体行为**，使系统以最小人类干预追求长期开放目标，让 AI 成为真正的自主探索伙伴。
- 原文同时提醒：开发强大智能体能力**也需高度安全与伦理保障**。

最终，该模式为打造真正 Agentic AI 提供蓝图，**让计算工具转变为独立、目标驱动的知识伙伴**。

### 21.7 参考文献（p237）

- 探索-利用困境 – 维基百科
- Google Co-Scientist – research.google.com
- Agent Laboratory – GitHub
- AgentRxiv – agentrxiv.github.io

> [!question] 自测（探索-利用权衡）
> 何时应扩大探索（新假设 / 新路径），何时应转向利用（深耕已知最优）？这与第 20 章 [[优先级排序]] 的「紧急性 vs 重要性」如何协同决策？

---

## 结论（p225）

> [!abstract] 全书主线
> 21 种设计模式构成智能体开发的完整工具箱。真正技艺在于**理解模式间的协同**——在整体画布上构建规划、工具调用、反思与协作的和谐系统，而非掌握单一模式。

### 结论 1：核心能力归类（p225-226）

1. **核心执行与任务分解**：**提示链**、**路由**、**并行化**、**规划**——Prompt Chaining 线性分步；Routing 引入条件逻辑选路径；Parallelization 并行提效；Planning 让 Agent 从执行者升级为战略家。
2. **与外部环境交互**：**工具使用**（函数调用）、**知识检索（RAG）**——Tool Use 调 API/数据库；RAG 查知识库融入响应提准确性。
3. **状态、学习与自我提升**：**记忆管理**、**反思**、**学习与适应**——Memory 提供短期/长期记忆；Reflection 自我批判迭代；Learning 据反馈持续进化。
4. **协作与沟通**：**多智能体协作**、**智能体间通信（A2A）**、**模型上下文协议（MCP）**——多 Agent 分工；A2A 与 MCP 规范信息交换。

### 结论 2：组合模式构建复杂系统（p226-227）

以「自主 AI 研究助手」为例，至少融合五种模式：

| 阶段 | 所用模式 |
|---|---|
| 初步规划（拆「量子计算对网络安全影响」为多步） | **规划** |
| 工具调用与信息收集（Google Search / ArXiv / 金融 API） | **工具使用**、**知识检索（RAG）** |
| 协作分析与写作（研究员→写手） | **多智能体协作** |
| 反思与迭代优化（评论员审查→写手 Self-Correction） | **反思** |
| 状态管理（计划/信息/草稿/反馈一致） | **记忆管理** |

> [!note] 协同 > 单一
> 模式组合将单一能力转化为强大自主系统，能完成远超单一 prompt 或简单链条的复杂任务。

### 结论 3：展望未来（p227-228）

- 更强自主性与推理：应对模糊性、抽象/因果推理、常识；与神经符号方法融合（LLM 模式识别 + 传统 AI 逻辑严谨）。
- 从「人类参与」到「人类监督」：自主执行长周期任务，仅在完成目标或遇关键异常时报告。
- 智能体生态与标准化：MCP、A2A 成行业标准，规范 Agent/工具/模型间数据·上下文·目标·能力交换。
- 挑战：安全性、对齐性、健壮性——需新「安全模式」与测试/验证/伦理对齐工程规范。
- 视角：将智能体构建视为「技术画布上的艺术创作」，模式是调色板与画笔，让你指导机器「如何成为」。

### 结论 4：总结（p240-241）

> [!abstract] 收尾立意（原文收束语）
> 智能体设计模式是你的**调色板和画笔**——让你超越简单 prompt，打造动态、响应式、目标导向的 [[Agent|智能体]]，为大语言模型的认知能力赋予**可靠性与目标性**。
>
> **真正的技艺在于理解模式间的协同，而非单一模式的掌握**——在整体画布上构建 [[规划]]、[[工具调用]]、[[反思]] 与 [[Agent|多智能体]] 协作的和谐系统。智能体设计原则是新创造语言的语法，让我们不仅能告诉机器「做什么」，还能指导它「如何成为」。

智能体是技术领域最令人兴奋且发展最快的方向之一。书中的理念与模式**不是终极教条，而是起点**，为你提供坚实基础去探索、实践与创新。未来，我们不再只是 AI 的使用者，而是**智能系统的架构师**，助力解决世界最复杂的问题。「画布已铺展，模式尽在你手。」

> [!note] 结论区四个小节的关系
> 核心能力归类（分类学）→ 组合模式（方法论）→ 展望未来（趋势与风险）→ 总结（价值定位）。复习主线：**从「知道有哪些模式」到「会组合模式」再到「理解为什么这样做」**。

---

## 附录 A–G 速览（p229-）

> [!info] 附录定位
> 附录为参考书：术语、提示工程、框架与推理引擎内部机制。**原书在「结论」之后先给出术语表与 FAQ，再进入附录 A–G**，本笔记按此顺序逐条展开，零折叠。页码一律为 PDF 页码（= 印刷页码 + 13）。

### 术语表（Glossary）（p242-244）

> [!abstract] 为什么术语表值得单独复习
> 术语表是全书的「概念坐标系」：**基础概念**定义如何与模型对话，**核心模型架构**解释引擎本身，**LLM 开发生命周期**说明能力是怎么被训练出来的，**智能体能力增强**则直接对应第 6/14/17/19 章的模式。复习 21 模式卡壳时，回到这里往往能定位根因。

#### 基础概念（p242）

| 术语 | 定义 | 关联章节 / 易错点 |
|---|---|---|
| **Prompt（提示词）** | 用户输入给 AI 模型的问题、指令或陈述，用于引导生成响应。**质量与结构直接影响输出**，因此提示工程是高效使用 AI 的关键技能 | [[提示链]]、[[上下文工程]]；易错：把 prompt 当「一次性咒语」而非需要版本化的资产 |
| **Context Window（上下文窗口）** | 模型一次能处理的最大 token 数（输入 + 输出）。超窗信息会被**直接忽略** | [[记忆管理]] 第 8 章；易错：以为历史一定被记住，实际被截断 |
| **In-Context Learning（上下文学习）** | 通过提示词中直接给示例学会新任务，**无需重新训练** | [[少样本提示]]；与微调的边界：零参数更新 vs 参数更新 |
| **Zero-/One-/Few-Shot Prompting** | 给 0 / 1 / 少量示例引导响应。示例越多越能理解意图 | 附录 A §基础提示技术 |
| **Multimodality（多模态）** | 理解并处理文本、图片、音频等多种数据类型 | 附录 B 的 Gemini Live / GPT-4o |
| **Grounding（事实锚定）** | 把输出与**可验证的真实信息源**关联，确保准确、减少幻觉；常用技术是 [[RAG]] | 第 14 章；易错：把「有引用」等同于「已锚定」 |

> [!note] Grounding ≠ RAG
> Grounding 是**目标**（输出可验证），RAG 是**手段之一**（检索后生成）。工具调用返回实时数据、引用原文页码同样属于 grounding 手段。

#### 核心 AI 模型架构（p242-243）

| 架构 | 要点 | 现状定位 |
|---|---|---|
| **Transformers（变换器）** | 现代 LLM 基础架构，核心创新是**自注意力机制**，高效处理长序列、捕捉词间复杂关系 | 第 17 章推理引擎的底座 |
| **RNN（循环神经网络）** | 早于 Transformer 的基础架构，按序列处理信息，靠循环结构保留「记忆」 | 教学价值 > 实用价值 |
| **MoE（专家混合架构）** | 通过**路由器网络**动态选择少量专家子网络处理输入，参数规模巨大但计算成本可控 | 大模型的「降本」路线，也是第 16 章资源优化的模型侧基础 |
| **Diffusion Models（扩散模型）** | 逐步加噪再训练逆向还原，从随机起点生成数据，擅长高质量图片 | 图像生成主线，非 LLM 主线 |
| **Mamba** | 新型架构，采用**选择性状态空间模型（SSM）**，用选择机制聚焦相关信息、过滤噪声，高效处理超长序列 | 被视为 Transformer 的潜在替代方案 |

> [!question] 为什么架构知识对智能体开发者重要？
> 因为它决定了三类工程约束：**上下文长度**（能塞多少记忆）、**推理成本**（MoE 便宜与否，见 [[资源感知优化]]）、**长序列退化**（为何长轨迹要先做压缩/摘要，见 [[记忆管理]]）。

#### 大语言模型开发生命周期（p243）

三阶段顺序：**预训练（通识）→ 微调（专用）→ 对齐（价值观）**。

- **预训练技术**（学习通用知识）：因果语言建模 CLM（预测下一个词）、掩码语言建模 MLM（填补隐藏词）、去噪目标（恢复被破坏输入）、对比学习（区分相似/不相似数据）、下一句预测 NSP（判断两句是否衔接）。
- **微调技术**（用小型专用数据集适配任务）：有监督微调 SFT（基于标注输入输出对）、指令微调（提升对用户指令的理解）；参数高效微调 PEFT 如 [[LoRA]]（低秩适配，只更新少量参数）与其内存优化版 [[QLoRA]]；**RAG** 也可在微调或推理阶段接入外部知识来提升能力。
- **对齐与安全技术**：[[RLHF]]（人类反馈强化学习，通过奖励模型引导，常用算法 **PPO**）、[[DPO]]（直接偏好优化，无需奖励模型）、**KTO**（Kahneman-Tversky 优化，简化数据收集）；最后加 **Guardrails（护栏）** 实时过滤输出、阻止有害行为。

> [!tip] 与第 9 章的对接
> 第 9 章「[[学习与适应]]」讲的正是这条链路在**智能体运行时**的延续：PPO/DPO 决定策略更新方式；第 18 章 [[护栏]] 是生命周期末端「安全」阶段的工程落地。

#### 智能体能力增强（p243-244）

| 能力 | 定义 | 对应模式 |
|---|---|---|
| **CoT（思维链）** | 鼓励模型在给最终答案前分步解释推理过程，「边思考边输出」 | 第 17 章 [[推理技术]] |
| **ToT（思维树）** | 并行探索多条推理路径并自我评估后择优，可回溯纠正初始错误 | 第 17 章 / 第 21 章 [[探索与发现]] |
| **ReAct（推理与行动）** | 先思考下一步 → 行动调用工具 → 用结果反馈指导后续思考的循环 | 第 5 章 [[工具调用]] |
| **Planning（规划）** | 把高层目标拆解为可管理子任务并制定执行计划 | 第 6 章 [[规划]] |
| **Deep Research（深度研究）** | 自主反复检索、综合发现、提出新问题，形成系统性理解，**远超单次检索** | 第 6 章 Google/OpenAI Deep Research |
| **Critique Model（批评模型）** | 专门训练用于审查、评价和反馈其他 AI 输出的模型，充当自动化「评论员」 | 第 4 章 [[反思]]、第 19 章 [[评估与监控]] |

> [!abstract] 一句话串起来
> CoT/ToT 让模型**想得更清楚**，ReAct/Planning 让它**做得到**，Deep Research 让它**查得深**，Critique Model 让它**知道自己错了**。这五个术语正好覆盖了除「通信/协作/安全」外的全部智能体认知能力。

### 常见问题解答：智能体设计模式（p245-250）

> [!abstract] FAQ 的定位
> 这是全书的**口语版骨架**：用 20 余组问答把「为什么需要这个模式」讲清楚。考前快速过一遍，比重读章节更高效；也可直接作为面试问答素材。

#### 定位与总览（p245）

- **什么是「智能体设计模式」？** 一种**可复用的高级解决方案**，用于构建智能自主系统时的常见问题。为智能体行为设计提供结构化框架，类似传统编程中的软件设计模式，帮助构建更健壮、可预测、高效的智能体。
- **本指南主要目标？** 提供**实用、可操作**的入门方法，不止于理论，而是给出具体架构蓝图，据此创建具备复杂目标导向行为的可靠智能体。
- **目标读者？** AI 开发者、软件工程师、系统架构师，尤其是用 LLM 及其他 AI 组件构建应用、希望从简单问答升级到复杂自主智能体的人。
- **有哪些关键模式？** [[反思]]（自我批评提升性能）、[[规划]]（拆解复杂目标）、[[工具调用]]（调用代码解释器/搜索/API）、[[Agent|多智能体]] 协作（专职智能体协同，通常含领导/协调者 Agent）、[[人机协同]]（人类反馈、纠正与批准）。

#### 关于「反思」（p245-246）

- **反思如何提升性能？** 自我纠错机制：生成响应或完成任务后被提示回顾工作，检查错误、评估质量或考虑替代方案；迭代优化让输出更准确、相关、高质量。
- **反思模式的核心思想？** 先生成草稿，再「反思」其内容，找出**缺陷、遗漏或改进空间**。
- **为什么简单的「提示链」不足以获得高质量输出？** 简单提示链往往只是让模型**重述之前的内容而非真正改进**。真正的反思需要**结构化批评**：促使其根据标准分析工作、检查逻辑错误或核实事实。
- **书中提到的两种主要反思类型？**
  1. **「检查你的工作」反思**——让智能体回顾并修正输出，适合捕捉简单错误。
  2. **「内部批评者」反思**——由独立批评者智能体或专用提示评估「工作者」输出，可按特定标准做更严格的改进。
- **反思如何减少幻觉？** 让智能体回顾工作（与已知信息对比、检查推理步骤），显著**降低虚构事实的概率**，使其更依赖上下文。
- **反思可以多次应用吗？** 可以，可**迭代进行**，多轮循环持续优化，尤其适合复杂任务。

#### 关于「规划」（p246-247）

- **规划模式是什么？** 把复杂高层目标拆解为一系列**可执行的小步骤**，先「制定计划」再逐步执行，更可靠。
- **复杂任务为何需要规划？** LLM 在多步骤或有依赖关系的任务中容易出错。没有计划，智能体可能**丢失目标、遗漏关键步骤或无法正确处理步骤间的输入输出**。计划提供清晰路线图。
- **常见实现方式？** 先生成**结构化步骤列表**（JSON 数组或编号清单），系统逐步执行并把结果反馈给智能体以指导后续行动。
- **如何处理执行中的错误或变化？** 支持**动态重规划**：某步骤失败或情况变化时，从当前状态重新规划，分析错误、修改剩余步骤或新增步骤。
- **用户能看到计划吗？** 取决于设计。**先展示计划并征求批准**是良好实践，符合 [[人机协同]] 模式，在执行前给用户透明度与控制权。

#### 关于「工具使用」与 ReAct（p247）

- **工具使用模式是什么？** 让智能体通过与外部软件/API 交互扩展能力。由于 LLM 知识是**静态的**、无法自主执行现实操作，工具赋予其**访问实时信息**（Google 搜索）、**专有数据**或**执行操作**（发邮件、订会议）的能力。
- **智能体如何选择用哪个工具？** 通常提供可用工具列表及**功能描述与参数要求**；遇到自身无法处理的请求时，通过**推理**选择最合适的工具。
- **ReAct 框架是什么？** 集成推理与行动的循环：**思考**（推理所需操作）→**行动**（选择工具及输入）→**观察**（获取工具结果），循环直到满足用户需求。
- **实现工具使用的挑战？**
  1. **错误处理**：工具可能失败、返回异常数据或超时，需识别错误并决定重试 / 换工具 / 请求协助。
  2. **安全性**：对具备执行能力的工具需**权限控制**与敏感操作的人类审批。
  3. **提示设计**：需有效提示以生成**正确格式**的工具调用（函数名与参数）。

#### 关于「人类参与」与多智能体（p248-249）

- **HITL 是什么？** 把人类监督与交互集成到智能体工作流，智能体在**关键节点暂停**，征求反馈、批准、澄清或指导。
- **为何需要 HITL？** ① **安全与控制**（金融交易、发送官方信息等高风险任务）；② **提升质量**（主观/模糊任务中的细致反馈）；③ **建立信任**（用户更愿意使用可引导和监督的 AI）。
- **工作流中哪些环节应引入人类？** **计划审批**（执行多步计划前）、**工具使用确认**（有现实影响或需付费前）、**歧义解决**（不确定如何继续时）、**最终输出审核**（交付前）。
- **持续人类干预是否低效？** 可能低效，**关键在于平衡**：在关键节点实施而非每一步，目标是人机协作——智能体负责大部分工作，人类提供战略指导。
- **多智能体协作是什么？** 由多个**专职智能体**组成的系统协同完成目标，与单一「通才」智能体相对，是「专家团队」。
- **多智能体系统优势？** ① **模块化与专职化**（每个智能体针对特定任务优化）；② **降低复杂度**（拆分后更易设计、调试、维护）；③ **模拟头脑风暴**（多元视角促进创新与稳健）。
- **常见架构？** 通常包含**协调者智能体**（或称管理者、指挥者），负责理解整体目标、拆解任务、分配给专职智能体、收集结果并综合输出。
- **智能体间如何通信？** 由协调者管理（如把「研究员」输出作为上下文传给「写作」Agent），也可使用**共享「便签板」或消息总线**——这正是第 15 章 [[A2A]] 要标准化的问题。

#### 关于评估与未来（p249-250）

- **为何评估智能体比评估传统软件更难？** 传统软件**输出确定**（同输入必定同输出）；基于 LLM 的智能体**输出不确定且主观性强**。评估需关注**质量与相关性**，而非仅技术上的「正确」。
- **常见评估方法？**
  1. **结果导向评估**：是否成功实现最终目标（如订票是否完成），**最重要的衡量标准**。
  2. **过程导向评估**：流程是否高效合理、是否正确使用工具并遵循计划，有助于**调试失败原因**。
  3. **人工评估**：人类按有用性、准确性、连贯性等打分（如 1-5 分），对面向用户的应用尤为重要。
- **什么是「智能体轨迹」？** 执行任务时的完整日志，包括所有**思考、行动（工具调用）和观察**。分析轨迹是调试与理解智能体行为的关键（对应第 19 章「智能体轨迹评估」）。
- **如何为非确定性系统创建可靠测试？** 不测具体措辞，而测**关键要素**：最终响应是否包含特定信息、是否成功调用某工具并传递正确参数；通常在专用测试环境下用**模拟工具**实现。
- **智能体提示与 ChatGPT 提示有何不同？** 智能体提示需要创建详细的**「系统提示」或章程**作为操作说明：远超单一用户问题，需定义角色、可用工具、应遵循的模式（[[ReAct]] 或 [[规划]]）、约束及个性。
- **优质系统提示的组成？** ① **角色与目标**；② **工具定义**（功能描述与调用格式）；③ **约束与规则**（不能做什么）；④ **流程指令**（采用哪些模式，如「先制定计划，再逐步执行」）；⑤ **示例轨迹**（成功的「思考-行动-观察」循环示例，可显著提升可靠性）。
- **什么是「提示泄漏」？** 系统提示（工具定义或内部指令）被智能体**在最终响应中意外暴露给用户**，造成困惑或泄露实现细节。防护技术之一是**分离推理与最终答案的提示**。
- **未来趋势？** ① **更自主的智能体**（更少依赖人类干预，具备自学习与自适应）；② **高度专职化智能体**（可按需雇佣或订阅的生态，如旅行智能体、研究智能体）；③ **更优工具与平台**（更先进的框架与平台，便于构建、测试、部署健壮的多智能体系统）。

> [!note] FAQ 与第 21 章的分工
> FAQ 回答「模式是什么 / 为什么」；展望（结论 3 与前言五大假设）回答「下一步会怎样」。两者重叠部分是**多级 metering  autonomy（自主性持续提升）**这一条主线。

### 附录 A：高级提示工程技术（p251-267）

> [!abstract] 附录 A 的复习价值
> [[提示工程]] 是智能体的「接口层」——21 个模式里几乎所有 complicated 行为（反思、规划、ReAct、多智能体分工）最终都落实为**一段精心设计的提示**。本附录提供全套「短语积木」，建议作为第 1/4/6/17 章的配套工具箱。

#### A.1 提示工程简介（p251）

提示（Prompting）是与语言模型交互的**主要接口**：通过精心设计输入来引导模型生成期望输出，包括结构化请求、提供相关上下文、指定输出格式、展示期望的响应类型。设计良好的提示能最大化模型潜力；设计不当则导致模糊、无关或错误的输出。

> [!note] 提示工程 ↔ 智能体模式的关系（原文明确）
> **智能体模式**（本书记的 21 个）定义了智能体如何规划、使用工具、管理记忆和协作，属于「架构结构」；而**提示工程**决定每次与 LLM 交互的质量。**智能体系统的效能依赖于其与语言模型的高质量交互**——两者是上层架构与底层接口的关系，缺一不可。

> [!question] 为什么提示工程不是「玄学」？
> 因为它的目标是**持续（而非偶然）获得高质量响应**：理解模型能力与局限并有效传达意图。这需要不断演练如何更好地指令模型，是一门可积累的专业技能。

#### A.2 核心提示原则（p251-252）

| 原则 | 要点 | 反例 |
|---|---|---|
| **清晰与具体** | 模型依赖模式识别，歧义会导致意外响应；须明确定义任务、输出格式与限制 | 「写点关于 AI 的东西」 |
| **简洁** | 在保证具体性前提下简明扼要；冗余句式会干扰理解；用主动动词代替长句 | 三段式的客套铺垫 |
| **动词使用** | 动作动词指明期望操作。`Summarize the following text` 优于 `Think about summarizing this` | 「你能不能帮忙看看…」 |
| **正面指令优于约束** | 明确期望行为优于强调不希望的行为；约束仅用于安全/格式要求 | 满屏「不要…不要…」 |
| **实验与迭代** | 起草→测试→分析→发现不足→优化，**记录尝试过程**；模型参数与措辞微调都会影响结果 | 一次成型、从不回归 |

推荐的主动动词词表（原文列举）：Act、Analyze、Categorize、Classify、Contrast、Compare、Create、Describe、Define、Evaluate、Extract、Find、Generate、Identify、List、Measure、Organize、Parse、Pick、Predict、Provide、Rank、Recommend、Return、Retrieve、Rewrite、Select、Show、Sort、Summarize、Translate、Write。

> [!tip] 工程化建议
> 把这批动词表当作**团队词库**固化下来：同一个团队用同一套动词，提示的可比性与可复用性大幅提升。

#### A.3 基础提示技术（p252-253）

##### A.3.1 零样本提示（Zero-Shot Prompting）（p252）

只提供**任务描述 + 输入数据**，不提供示例，模型完全依赖预训练知识。
- **适用场景**：模型训练中常见的任务——简单问答、文本补全、基础摘要。
- **示例**：`将以下英文句子翻译成法语：'Hello, how are you?'`

##### A.3.2 单样本提示（One-Shot Prompting）（p252-253）

在正式任务前提供**一个**输入-输出示例，帮助理解期望模式。
- **适用场景**：期望输出**结构或风格较为特殊**时。
- **示例**：
```
将以下英文句子翻译成西班牙语：
English:'Thank you.'      Spanish:'Gracias.'
English:'Please.'         Spanish:
```

##### A.3.3 少样本提示（Few-Shot Prompting）（p253）

提供 **3-5 组**输入-输出示例，展示更清晰的期望模式，提升对新输入的泛化能力。
- **适用场景**：任务需遵循特定格式、风格或有细微变化时——**分类、结构化数据抽取、特定风格文本生成**。示例数量可按任务复杂度与 Token 限制调整。
- **示例质量与多样性**：示例需准确、具代表性，覆盖变体或边界情况。**错误示例会误导模型**，多样化示例有助于泛化。
- **分类任务示例顺序**：建议**混合不同类别示例顺序**，避免模型过拟合特定序列。
- **「多样本」学习演进**：现代 LLM（如 Gemini）支持更长上下文，可在提示中包含**大量**示例提升复杂任务表现。
- **示例**：影评三分类（POSITIVE / NEUTRAL / NEGATIVE）带三条示例后再给待判定的句子。

> [!warning] 少样本的常见失效点
> ① 示例风格不一致 → 模型学到噪声；② 示例全为同一类别在前 → 输出偏向该类；③ 示例本身有错 → 错误被放大到全部输入。这与第 19 章「数据集质量决定评估上限」是同一条道理。

#### A.4 提示结构化（p254）

结构化提示通过**不同部分（指令、上下文、示例）清晰分隔信息**，帮助模型正确解析每段文本的角色。

##### A.4.1 系统提示（System Prompting）（p254）

设定模型**整体行为和交互目的**：定义规则、角色或风格，为响应提供基础指导，影响语气、风格与整体策略。可用于**安全与毒性控制**（如要求保持礼貌用语）。
- 系统提示可通过 LLM 自动优化，如 **Vertex AI Prompt Optimizer**，基于用户指标和目标数据迭代提升效果。
- 示例：`你是一名友好且无害的 AI 助手。所有回复需礼貌且信息丰富，不生成有害、偏见或不当内容。`

##### A.4.2 角色提示（Role Prompting）（p254）

为模型分配**特定身份或角色**，结合系统/上下文提示，要求采用该角色的知识、语气和风格（如 `Act as a travel guide`、`你是一名资深数据分析师`），风格也可指定（如「幽默且励志」）。
- 示例：`作为一名资深旅行博主，写一段关于罗马最佳隐藏景点的精彩短文。`

##### A.4.3 分隔符使用（p254）

用**三重反引号、XML 标签、或标记（—）**分隔指令/上下文/示例/输入，减少模型误解。
- 示例：`请总结以下文章，重点关注作者主要观点。` + ```` ``` ```` + `[插入文章全文]` + ```` ``` ````

> [!note] 角色提示 vs 用户画像（易混）
> **角色提示**改变的是「说话的人」（AI 是谁）；**用户画像（Persona Pattern，见 A.6.9）**改变的是「听话的人」（面向谁说）。两者常叠加使用：`你是一名资深数据分析师（角色），向高中生讲解（画像）`。

#### A.5 上下文工程（p255）

上下文工程**区别于静态系统提示**：动态提供任务和对话所需背景信息，帮助模型理解细节、回忆历史、整合相关内容。

- **主要层次**：
  1. **系统提示**：定义 AI 操作参数的基础指令。
  2. **检索文档**：主动从知识库获取信息（如技术规格）——即 [[RAG]]。
  3. **工具输出**：调用外部 API 获取实时数据（如查询日程）。
  4. **隐式数据**：用户身份、交互历史、环境状态——**集成隐式上下文需注意隐私和伦理**，企业/医疗/金融需严格治理。
- **核心原则**：即使模型再先进，**若缺乏丰富或合理的环境视角，表现也会受限**。它强调输出质量更多依赖**上下文丰富度**而非模型架构，是把无状态聊天机器人转变为高能力、情境感知系统的关键方法。

> [!tip] 与第 1 章、第 8 章的接口
> 第 1 章已强调**上下文工程 ≠ 提示工程**：前者是「在推理时动态组装什么信息进入上下文」的系统工程；第 8 章 [[记忆管理]] 提供 Session/State/Memory 三层数据，正是上下文工程的**数据源**。详见 `#### A.5` 与 [[上下文工程]]。

> [!info] 建议复习原书图表：第 265 页 - 图 1（Google Gem 使用示例）
> Gem = 把一套指令持久化为**可复用的专用 AI 实例**，是「上下文/系统提示产品化」的典型形态。

#### A.6 结构化输出（p255-257）

提示目标常不仅是自由文本，还需提取或生成特定格式（**JSON / XML / CSV / Markdown 表格**）。明确要求格式并提供示例或 Schema，可引导模型生成**易于后续处理**的结构化响应。

- **请求 JSON 对象有助于限制幻觉**，便于数据抽取和管道集成；非创意任务建议多尝试不同输出格式。
- 示例：`从下文提取信息，并以 JSON 对象返回，包含 "name"、"address"、"phone_number" 字段。`

> [!abstract] 为什么结构化输出是智能体的刚需
> 原文强调：**「解析而非校验」**（parse, don't validate）原则应用于系统边界。若 LLM 输出不能被下游程序可靠解析，则「自动化流程易出错」，智能体内部认知组件无法可靠通信。

##### A.6.1 用 Pydantic 实现面向对象封装（p256-257）

```python
from pydantic import BaseModel, EmailStr, Field, ValidationError
from typing import List, Optional
from datetime import date

# --- Pydantic 模型定义 ---
class User(BaseModel):
    name: str = Field(..., description="用户全名")
    email: EmailStr = Field(..., description="用户邮箱")
    date_of_birth: Optional[date] = Field(None, description="出生日期")
    interests: List[str] = Field(default_factory=list, description="兴趣列表")

# --- 假设 LLM 输出 ---
llm_output_json = """
{
"name": "Alice Wonderland",
"email": "alice.w@example.com",
"date_of_birth": "1995-07-21",
"interests": ["自然语言处理", "Python 编程", "园艺"]
}
"""

# --- 解析与校验 ---
try:
    user_object = User.model_validate_json(llm_output_json)
    print("成功创建User 对象！")
    print(f"姓名：{user_object.name}")
    print(f"邮箱：{user_object.email}")
    print(f"出生日期：{user_object.date_of_birth}")
    print(f"首个兴趣：{user_object.interests[0]}")
    print(f"date_of_birth 类型：{type(user_object.date_of_birth)}")
except ValidationError as e:
    print("LLM 输出JSON 校验失败。")
    print(e)
```

> [!note] 要点
> ① `model_validate_json` **解析与校验一步到位**，字段的类型注解 + description 同时充当给模型看的 Schema；② XML 数据可用 `xmltodict` 转字典再交给 Pydantic，并用 **Field 别名**映射 XML 结构；③ 封装后的对象可安全传给函数/API/数据管道，保证类型一致。

#### A.7 推理与思考过程技术（p257）

LLM 擅长模式识别和文本生成，但复杂多步推理仍有挑战。本节技术鼓励模型**显式展示思考过程**。

##### A.7.1 思维链 CoT（Chain of Thought）（p257-258）

要求模型生成**中间推理步骤**（而不是直接给结果），即"逐步思考"。

- **零样本 CoT**：只在提示中加入「让我们一步一步思考」，无需示例。
  - 示例：`一列火车以每小时60 英里速度行驶，路程240 英里，旅程耗时多久？让我们一步一步思考。`
- **少样本 CoT**：提供多个「输入 + 推理过程 + 最终输出」示例，帮助学习推理结构。
  - 示例：`Q: 三个连续整数之和为36… A: 设第一个数为x…解得 x=11，三个数为11、12、13。`
- **优点**：易于实现、对现成 LLM 效果显著（无需微调）、**输出可解释性强**（便于理解和调试）、提升不同模型版本间的提示健壮性。
- **缺点**：输出更长，消耗更多 Token。
- **最佳实践**：① **把最终答案置于推理步骤之后**；② 单一答案任务建议**温度设为 0（贪婪解码）**。

##### A.7.2 自洽性（Self-Consistency）（p258）

在 CoT 基础上生成**多条推理路径**并选取最一致答案。三步：**① 生成多样推理路径**（同一提示多次发送，设置较高温度）；**② 提取每条路径的最终答案**；**③ 多数投票**取出现频率最高的答案。

- 示例：命题「所有鸟都会飞」→ 模型1=True、模型2=False（企鹅鸵鸟）、模型3=True → **多数为 True**（更复杂方法可权衡推理质量）。
- **代价**：需多次运行模型，计算与成本较高。

> [!tip] 自洽性 vs 多智能体投票
> 自洽性是**同一模型多次采样后投票**；第 3 章 [[并行化]] 的 fan-out voting 与第 7 章的角色投票是**不同模型/角色之间投票**。前者提升单模型推理稳定性，后者引入视角多样性，成本与可解释性不同。

##### A.7.3 反思提示（Step-Back Prompting）（p259）

**先**要求模型考虑与任务相关的**通用原则或概念**，**再**解决具体问题——激活背景知识，提升推理深度与准确性，鼓励批判性思考。

- 示例：**提示1**「优秀侦探小说的关键要素有哪些？」→ 模型列举红鲱鱼、动机、主角缺陷、逻辑线索、圆满结局；**提示2**「结合上述要素，写一个小镇新侦探小说的情节概要。」

##### A.7.4 思维树 ToT（Tree of Thoughts）（p259）

CoT 的进阶：**并行探索多条推理路径**，每个节点代表一个「思考」，可从节点分支探索不同方案，适合需**探索、回溯或多方案评估**的复杂问题。

- 示例：「为故事设计三个不同结局」——从关键转折点并行生成多种剧情分支，而非线性续写。
- **代价**：实现更复杂、计算量更大；收益是在需要深度探索的任务上获得更优结果，且智能体可在树中尝试不同分支、**纠正初始错误**。

#### A.8 行动与交互技术（p259-260）

##### A.8.1 工具使用 / 函数调用（p259-260）

现代模型常针对「函数调用」微调，能理解工具描述及参数。收到请求后判断是否需用工具、选择合适工具并格式化参数。**模型本身不执行工具**，而是生成结构化输出（如 JSON），由智能体系统执行并把结果反馈给模型。

```json
{
"tool_code":"get_current_weather",
"tool_name":"get_current_weather",
"parameters": {"city":"London"}
}
```

> [!warning] 责任边界（易错点）
> 「模型生成调用意图」≠「模型执行调用」。执行在**智能体侧**，因此权限、重试、超时、审计都在 agent runtime 里做——这正是第 5 章 [[工具调用]] 与第 18 章 [[护栏]] 的落点。

##### A.8.2 ReAct（Reason & Act）（p260-261）

结合 CoT 推理与工具使用，模拟人类**思考与行动交替**：

1. **思考**：生成当前理解和计划
2. **行动**：决定执行工具操作，输出工具名和参数
3. **观察**：系统执行工具并反馈结果
4. **循环**：基于最新观察生成新思考，继续行动，直至任务完成并输出最终答案

```
用户：法国首都及当前人口是多少？
思考：用户需两项信息：法国首都和人口。可用搜索工具查询。先确认首都。
行动：Search({"query":"capital of France"})
观察：Paris
思考：首都是Paris，接下来查人口。
行动：Search({"query":"current population of Paris"})
观察：2023 年人口约210 万。
思考：已获得全部信息，可回复用户。
最终答案：法国首都是巴黎，2023 年人口约210 万。
```

> [!question] ReAct 为何比「一次性函数调用」更稳？
> 因为每一步都以**真实观察**校正下一条思考，避免把多个假设同时堆进一次调用；代价是轮次更多、Token 更贵——这也解释了第 16 章 [[资源感知优化]] 为何必要。

#### A.9 高级技术（p261-263）

##### A.9.1 自动提示工程 APE（p261）

用语言模型**自动生成、评估和优化提示**：由「元模型」根据任务描述生成多个候选提示，用输出质量（BLEU、ROUGE 或人工评估）筛选并进一步优化。

- **程序化提示优化（如 DSPy 框架）**把提示视为**可自动优化的模块**，采用数据驱动方法：
  1. **高质量数据集（Goldset）**：代表性输入输出对，定义成功标准；
  2. **目标函数（评分指标）**：自动评估输出与标准输出的质量；
  3. **优化器**（如贝叶斯优化）系统性优化，两大策略：**少样本示例优化**（从 Goldset 采样不同组合测试选最优）与**指令优化**（用 LLM 元模型迭代修改措辞、语气、结构）。
  4. 目标：最大化目标函数得分，实现提示自动「训练」；两策略结合可**同时优化指令与示例**。

##### A.9.2 迭代提示 / 精炼（p261-262）

从简单提示开始，根据初始响应不断分析不足、调整提示，反复迭代。

```
尝试1：“为新型咖啡机写产品描述。”                      → 结果太泛
尝试2：“突出速度和易清洁。”                            → 更好但细节不足
尝试3：“为‘SpeedClean Coffee Pro' 写描述，强调2 分钟冲泡和自清洁，面向忙碌职场人士。” → 接近理想
```

##### A.9.3 负面示例（p262）

虽然「正面指令优于约束」普遍适用，但某些场景下负面示例有助于**明确边界或防止错误输出**。
- 正确示例：`生成巴黎热门景点列表，不包含埃菲尔铁塔。`
- **错误示例**（反模式）：`输入：列举巴黎地标。输出：埃菲尔铁塔、卢浮宫、圣母院。`（此时负面示例未被使用）

##### A.9.4 类比使用（p262）

用类比帮助理解任务或输出，适合创意或复杂角色说明。
- 示例：`作为“数据厨师”，用原材料（数据点）烹制“总结菜肴”（报告），突出关键风味（趋势），面向商务受众。`

##### A.9.5 分解认知 / 任务拆分（p262）

复杂任务拆分为子任务分别提示，最后合并结果。**类似提示链和规划，但强调问题分解本身**。
- 示例（写论文）：提示1 生成详细大纲 → 提示2 写引言 → 提示3 写「对白领影响」章节 → 提示N 合并章节并写结论。

##### A.9.6 检索增强生成 RAG（p262-263）

用户提问时**先检索相关文档**，把结果作为上下文加入提示，模型据此生成基于事实的回复，**减少幻觉、支持动态或专有信息**。
```
用户查询：“Python 库‘X' 最新版本有哪些新功能？”
系统操作：检索文档数据库。
LLM 提示：“根据以下文档片段：[插入检索内容]，请说明Python 库‘X' 的新功能。”
```

##### A.9.7 用户画像模式（Persona Pattern）（p263）

描述**目标用户或受众**（而非 AI 角色），帮助模型调整语言、复杂度、语气和信息类型。
- 示例：`你需向高中生解释量子物理，受众无相关基础，要求简单明了并用类比。`

##### A.9.8 Google Gems 使用（p263）

Google AI「Gems」是 Gemini 架构下用户可配置的特性，**每个 Gem 是针对特定任务定制的专用 AI 实例**。用户通过指令集定义 Gem 用途、响应风格和知识领域，模型在整个会话中始终遵循。

> [!tip] Gem 的工程意义
> 把「系统提示 + 角色 + 知识范围」**持久化**为一个可复用实例，避免每次对话重复设定，提高效率和一致性——本质上是把 [[提示工程]] 产品化。

##### A.9.9 用 LLM 优化提示（元方法 / 元提示）（p263-264）

把现有提示、任务描述及当前输出（及不足）提供给 LLM，要求其分析并提出改进建议。LLM 能发现**歧义、缺乏具体性或表达低效**，建议加入分隔符、明确输出格式、指定角色或补充少样本示例。

- **优势**：① **加速迭代**（比纯人工试错更快）；② **发现盲点**（被忽略的歧义）；③ **学习机会**（提升自身技能）；④ **可扩展性**（可自动化部分优化）。
- **注意**：LLM 建议并非总是完美，仍需评估和测试。
- 示例元提示：`分析以下提示，提出改进建议，使其能稳定提取新闻主旨和关键实体（人物、组织、地点）。当前提示有时遗漏实体或主题。 [现有提示…]`

#### A.10 特定任务提示（p265）

##### A.10.1 代码提示（p265）

| 场景 | 示例指令 |
|---|---|
| **生成代码** | 「写一个 Python 函数，输入数字列表，返回平均值。」 |
| **解释代码** | 「解释以下 JavaScript 代码：[插入代码]。」 |
| **代码翻译** | 「将以下 Java 代码翻译为 C++：[插入代码]。」 |
| **调试与评审** | 「以下 Python 代码报‘NameError'，原因及修复方法？[插入代码和报错]。」 |

高效代码提示需**提供足够上下文、明确语言和版本、清楚描述功能或问题**。

##### A.10.2 多模态提示（p265）

用多种输入格式引导模型：输入流程图图片要求解释流程（**图片 + 文本 → 文本**）；输入图片要求生成描述性标题（**图片 + 文本 → 文本**）。随多模态能力提升，提示技术仍在发展。

#### A.11 最佳实践与实验（p265-266）

- 提供示例（一/少样本是最有效的引导方式）
- 设计简洁（避免术语和复杂表达）
- 明确输出要求（格式、长度、风格、内容）
- 优先正面指令（告诉模型「做什么」而非「不做什 么」）
- 控制最大 Token 长度（用模型参数或提示指令管理）
- **提示变量化**（避免硬编码，提升复用性）
- 尝试不同输入格式和风格
- **分类任务示例顺序随机化**（防止过拟合类别顺序）
- **适应模型更新**（模型升级后需测试并调整现有提示）
- 尝试不同输出格式（非创意任务试 JSON / XML）
- 与他人协作实验
- CoT 最佳实践（答案置于推理后，单一答案任务温度设为 0）
- **记录提示尝试**（结构化记录提示、配置和结果）
- **提示代码化管理**（存于独立文件，便于维护和版本控制）
- **自动化测试与评估**（生产系统必需，确保提示泛化能力）

#### A.12 总结（p266-267）

> [!abstract] 附录 A 的结论句
> 这些提示赋予智能体**感知和行动能力**：**[[ReAct]] 和原生函数调用是智能体的「手」**（用工具、查 API、操作数据）；**[[RAG]] 和 [[上下文工程]] 是智能体的「感官」**（主动检索实时知识，确保决策基于最新事实，避免模型受限于静态训练数据）。

关键推理链：
1. 基础原则（清晰 / 简洁 / 迭代）→ 减少自然语言歧义，**提升输出确定性**。
2. 零/单/少样本 → **塑造风格、语气和格式**的最直接手段。
3. 结构化提示 / 角色分配 / 分隔符 → 提供**架构层**的模型控制。
4. CoT / ToT → 把复杂目标分解为可管理子任务，**让可靠性可解释**。
5. 结构化输出 + Pydantic 校验 → 系统可靠性依赖组件输出的**可预测性**，否则自动化流程易错。
6. 把握全套技术 → 把通用语言模型升级为具备**自主性、感知力和智能**的智能体系统。

#### A.13 参考文献（p267）

- Prompt Engineering - kaggle.com
- Chain-of-Thought Prompting Elicits Reasoning in Large Language Models - arxiv.org
- Self-Consistency Improves Chain of Thought Reasoning in Language Models - arxiv.org
- ReAct: Synergizing Reasoning and Acting in Language Models - arxiv.org
- Tree of Thoughts: Deliberate Problem Solving with Large Language Models - arxiv.org
- Take a Step Back: Evoking Reasoning via Abstraction in Large Language Models - arxiv.org
- DSPy: Programming—not prompting—Foundation Models - github.com

### 附录 B–G（要点索引）

> [!warning] 结构变更说明（本次补写）
> 旧版笔记把附录 B–G 压缩成一节「要点索引」。本次已按原书目录**拆为 B/C/D/E/F/G 六个独立 `###` 小节**并逐条展开。下方旧索引保留作为快速导航：

- **附录 B**（p268-272）：智能体交互—— [[GUI]] 操作（ACI）与现实世界环境。
- **附录 C**（p273-278）：智能体[[框架]]速览—— LangChain / LangGraph / [[CrewAI]] / Google ADK / 其他六款框架。
- **附录 D**（p279-283）：AgentSpace —— 无代码构建企业级智能体。
- **附录 E**（p284-287）：命令行智能体 —— Claude CLI / Gemini CLI / Copilot CLI / Terminal-Bench。
- **附录 F**（p288-299）：推理引擎内部解析 —— Gemini / ChatGPT / Grok / Kimi / Claude / DeepSeek 自述推理过程。
- **附录 G**（p300-305）：编程智能体 —— Vibe Coding 与人机增强团队框架。

---

### 附录 B：智能体交互：从 GUI 到现实世界环境（p268-272）

> [!abstract] 为什么单独谈「交互」
> 前 21 章的模式大多假设智能体通过 **API / 函数调用** 与外部世界相连。附录 B 补的是另一条路：**不看 API，而是像人一样看屏幕**（GUI 视觉交互），以及**走出屏幕、进入物理世界**（摄像头/麦克风）。这条路线绕开了「没有 API 就不能自动化」的限制，代价是脆弱性更高、更需要 [[护栏]]。

#### B.1 交互：智能体与计算机（p268-269）

核心驱动是 **Agent-Computer Interface（ACI，智能体-计算机接口）**：让 AI 直接与计算机的图形用户界面互动，像人类一样识别和操作屏幕上的图标、按钮等视觉元素，**突破传统自动化对 API 和系统调用的依赖**。形象说法是通过「视觉前门」进入软件。四步流程：

1. **视觉感知**：首先捕获屏幕的视觉信息（相当于截屏）。
2. **GUI 元素识别**：把屏幕视为**结构化布局**，区分可点击的「提交」按钮、静态横幅图片、可编辑文本框和标签。
3. **上下文理解**：ACI 模块作为**视觉数据与智能体核心（LLM）之间的桥梁**，结合任务语境解释元素（如放大镜图标=搜索，一组单选按钮=选项）。
4. **动态操作与反馈**：程序控制鼠标键盘执行点击/输入/滚动/拖拽，并**实时监控屏幕反馈**，动态应对加载界面、弹窗或错误。

已落地的代表产品：

| 产品 | 定位与能力 | 典型任务 |
|---|---|---|
| **ChatGPT Operator**（OpenAI） | 桌面上的数字助手，理解屏幕元素 | 把表格数据搬到 CRM、预订复杂行程、填写在线表单——**无需为每个服务开发专用 API** |
| **Google Project Mariner** | 研究原型，在 Chrome 浏览器中运行 | 按预算与区域查找三套出租公寓：自动访问房产网站、筛选、浏览、整理信息 |
| **Anthropic Computer Use** | 让 Claude 成为桌面环境的直接用户（截屏 + 控制鼠标键盘） | 分析 PDF 报告数据 → 表格软件计算 → 生成图表 → 粘贴到邮件草稿，**全流程无需人工干预** |
| **Browser Use**（开源库） | 提供高级 API 访问和控制网页 DOM，简化底层浏览器协议 | 嵌套数据提取、表单提交、多页面自动导航，把非结构化网页数据转为结构化信息 |

> [!question] GUI 智能体 vs 工具调用（第 5 章）如何选？
> 有稳定 API → 用[[工具调用]]（可靠、便宜、可审计）；没有 API / 遗留系统 / 一次性流程 → 用 **GUI 智能体**。二者可混合：GUI 负责「最后一公里」，工具调用负责数据落地。

#### B.2 交互：智能体与环境（p269-270）

超越屏幕，智能体被设计用于与**复杂、动态的现实环境**互动，需要更高级的感知、推理和执行能力。

| 项目 | 能力要点 |
|---|---|
| **Google Project Astra** | 打造日常生活中的**通用智能体**：融合视觉、听觉、语音等多模态输入输出，强调**快速理解、推理和响应**，通过摄像头和麦克风「看见」「听见」周围环境，并以自然对话实时协助（如找物品、调试代码） |
| **Google Gemini Live** | 把标准交互升级为**流畅动态对话**：语音输入输出，可随时打断或切换话题；支持手机摄像头、屏幕共享、文件上传；高级版本可**识别语气、过滤背景噪音** |
| **OpenAI GPT-4o** | 主打「全模态」：在语音、视觉、文本间推理，响应速度接近人类实时对话；提供**实时 API** 支持低延迟语音交互 |
| **OpenAI ChatGPT 智能体** | 架构性突破：**自主浏览互联网**获取实时数据、**动态生成并执行代码**（数据分析）、**直接与第三方软件集成**；发布「系统卡」明确在线操作的安全风险，加入多重防护（敏感操作需用户授权、内容过滤） |
| **Microsoft Seeing AI** | 面向盲人和低视力用户：用摄像头实时讲解周围环境——文档朗读、货币识别、条码扫描、场景和颜色描述，提升视障用户独立性 |
| **Anthropic Claude 4 系列** | 高级推理与分析，支持视觉信息处理（图片、图表、文档），适合复杂多步骤任务与详细分析 |

> [!warning] 安全是这条主线的硬约束
> 原文明确：一旦智能体具备真实世界的「动手能力」，就必须配套**系统卡式的风险披露 + 敏感操作用户授权 + 内容过滤**。这与第 18 章 [[护栏]] 是同一套要求在更具身场景下的延伸。

#### B.3 Vibe Coding：与 AI 的直觉式开发（p270-271）

新范式：**不再依赖精确的逐步指令**，而是通过更直觉、对话和迭代的方式与 AI 编程助手互动——开发者给出**高层目标、期望「氛围」或大致方向**，AI 生成相应代码。

- **对话式提示**：不需详细规格，只表达需求（如"创建一个简洁现代的落地页"、'让这个函数更 Pythonic、更易读'），AI 会理解「现代」「Pythonic」这类**氛围词**。
- **迭代优化**：AI 初步输出只是起点，用自然语言反馈（"按钮改成蓝色"、"加上错误处理"）反复交流。
- **创意协作**：AI 作为创意伙伴主动提出未曾想到的方案。
- **关注「做什么」而非「怎么做」**：开发者聚焦目标，实现细节交给 AI，便于快速原型和多方案探索。
- **可选记忆库**：存储关键信息、偏好或约束（如编码风格、项目需求），保持长对话上下文一致性，无需重复说明。

> [!note] 与附录 G 的呼应
> 附录 B 的 Vibe Coding 是**个人 productivity 视角**（用于构思、快速原型）；附录 G 把它升级为**团队协作框架**（专业智能体分工 + 人类主导编排）。详见 [[#附录 G：编程智能体（p300-305）]]。

#### B.4 关键要点（p271）

- 智能体正从简单自动化进化为通过 **GUI 视觉控制软件**，像人类一样操作界面。
- 下一个前沿是**现实世界交互**，如 Google Astra 利用摄像头和麦克风「看见」「听见」物理环境。
- 领先科技公司正融合**数字与物理能力**，打造能跨领域工作的通用 AI 助手。
- 这一变革催生新一代**主动、具备上下文感知能力的 AI 伙伴**。

#### B.5 总结（p271-272）

智能体正经历重大变革：从基础自动化迈向**与数字和物理环境的深度交互**。通过视觉感知操作 GUI，智能体可像人类一样操控软件而**无需传统 API**；同时向现实世界拓展，具备多模态、实时理解能力，接近人类交互体验。**最终愿景是数字与物理能力的融合**，打造能在所有用户环境中无缝工作的通用 AI 助手。软件开发方式也因 Vibe Coding 发生变革，开发者与 AI 以更直觉、对话的方式协作，关注高层目标和创意。

#### B.6 参考文献（p272）

- OpenAI Operator – openai.com
- OpenAI ChatGPT 智能体 – openai.com
- Browser Use – docs.browser-use.com
- Project Mariner – deepmind.google
- Anthropic Computer Use – anthropic.com
- Project Astra – deepmind.google
- Gemini Live – gemini.google
- OpenAI GPT-4 – openai.com
- Claude 4 – anthropic.com

---

### 附录 C：智能体框架速览（p273-278）

> [!abstract] 一句话选型
> **抽象层次**决定一切：需要完全掌控每一步 → LangGraph；流程线性可预测 → LangChain/LCEL；关注「团队怎么分工」→ CrewAI 或 ADK；数据检索是核心 → LlamaIndex。详见第 0 章「框架简介」。

#### C.1 LangChain（p273）

用于开发 LLM 驱动应用的框架，核心优势是 **LCEL（LangChain 表达式语言）**，把各组件「管道化」串联成链，实现清晰的**线性流程**（每步输出作为下一步输入），适用于**有向无环图（DAG）**式工作流（流程单向、无循环）。

```python
# 一个简单的LCEL 链式流程（示意代码，非可运行）
chain = prompt | model | output_parse
```

**典型场景**：简单 [[RAG]]（检索→生成提示→取 LLM 答案）、摘要生成、信息抽取（从文本提取结构化数据如 JSON）。

#### C.2 LangGraph（p273）

基于 LangChain 构建的高级智能体系统库：工作流定义为**图结构**（节点 = 函数或 LCEL 链，边 = 条件逻辑）。**最大优势是支持循环**（重试、工具调用直到目标达成），并**显式管理应用状态**（状态对象在节点间传递并不断更新）。

**典型场景**：[[Agent|多智能体]]系统（主管智能体分发任务给专职智能体，循环直到完成）、计划-执行智能体（执行后根据结果循环更新计划）、[[人机协同]]（流程可等待人工输入再决定下一节点）。

**并列 intrinsics 对比表（原文）**：

| 功能 | LangChain | LangGraph |
|---|---|---|
| **核心抽象** | 链（LCEL） | 节点图 |
| **工作流类型** | 线性（DAG） | 循环（支持环路） |
| **状态管理** | 每次运行基本无状态 | 显式持久状态对象 |
| **主要用途** | 简单、可预测流程 | 复杂、动态、状态化智能体 |

> [!tip] 如何选择（原文两条判据）
> - 流程清晰、可预测、线性（A→B→C，无需回环）→ **LangChain（LCEL）**。
> - 需要推理、规划、循环操作能力（调用工具、反思结果、尝试不同方案）→ **LangGraph**。

**LangGraph 并行流程示例（原书代码）**：

```python
# 图状态
class State(TypedDict):
    topic: str
    joke: str
    story: str
    poem: str
    combined_output: str

# 节点
def call_llm_1(state: State):
    """首次LLM 调用，生成笑话"""
    msg = llm.invoke(f"Write a joke about {state['topic']}")
    return {"joke": msg.content}

def call_llm_2(state: State):
    """第二次LLM 调用，生成故事"""
    msg = llm.invoke(f"Write a story about {state['topic']}")
    return {"story": msg.content}

def call_llm_3(state: State):
    """第三次LLM 调用，生成诗歌"""
    msg = llm.invoke(f"Write a poem about {state['topic']}")
    return {"poem": msg.content}

def aggregator(state: State):
    """将笑话和故事等合并输出"""
    combined = f"Here's a story, joke, and poem about {state['topic']}!\n\n"
    combined += f"STORY:\n{state['story']}\n\n"
    combined += f"JOKE:\n{state['joke']}\n\n"
    combined += f"POEM:\n{state['poem']}"
    return {"combined_output": combined}

# 构建流程
parallel_builder = StateGraph(State)
parallel_builder.add_node("call_llm_1", call_llm_1)
parallel_builder.add_node("call_llm_2", call_llm_2)
parallel_builder.add_node("call_llm_3", call_llm_3)
parallel_builder.add_node("aggregator", aggregator)
parallel_builder.add_edge(START, "call_llm_1")
parallel_builder.add_edge(START, "call_llm_2")
parallel_builder.add_edge(START, "call_llm_3")
parallel_builder.add_edge("call_llm_1", "aggregator")
parallel_builder.add_edge("call_llm_2", "aggregator")
parallel_builder.add_edge("call_llm_3", "aggregator")
parallel_builder.add_edge("aggregator", END)
parallel_workflow = parallel_builder.compile()

# 展示流程
display(Image(parallel_workflow.get_graph().draw_mermaid_png()))

# 执行
state = parallel_workflow.invoke({"topic": "cats"})
print(state["combined_output"])
```

> [!note] 这段代码为什么重要
> 它是第 3 章 **[[并行化]]** 在 LangGraph 上的标准写法：`START` 分叉到三个 LLM 节点 → 汇聚到 `aggregator` → `END`。注意每个节点只返回**自己负责的那部分状态**（`{"joke": ...}`），这正是「显式状态对象」的含义。

#### C.3 Google 的 ADK（p275-276）

Google Agent Development Kit 是**高层次、结构化的多智能体应用开发与部署框架**。与 LangChain/LangGraph 不同，ADK 更偏向**生产级智能体协作编排**，而非底层智能体逻辑构建：它**屏蔽了底层图结构**，提供预设的多智能体架构模式（内置 `SequentialAgent`、`ParallelAgent` 等，自动管理控制流）；以「团队」概念为核心，主智能体可分派任务给专职智能体，**状态和会话管理更隐式**，无需手动传递状态对象——**更适合快速搭建协作型智能体工厂流水线**。

```python
from google.adk.agents import LlmAgent
from google.adk.tools import google_Search

dice_agent = LlmAgent(
    model="gemini-2.0-flash-exp",
    name="question_answer_agent",
    description="A helpful assistant agent that can answer questions.",
    instruction="""Respond to the query using google search""",
    tools=[google_search],
)
```

> [!note] 三框架定位一句话
> **LangChain** 提供最基础的组件与标准接口（串联模型调用、结果解析）；**LangGraph** 用图结构实现灵活控制流（显式定义节点与边，支持复杂循环推理）；**ADK** 提供预设协作模式 + 全生命周期平台。

#### C.4 Crew.AI（p276）

（原书正文在附录 C「Google 的 ADK」之后直接给出 CrewAI 章节，未单列页码，紧接 p276 内容。）CrewAI 提供以**协作角色和结构化流程**为核心的多智能体编排框架，抽象层次更高：不定义底层图结构，而是**定义团队成员及分工**，框架自动管理交互。

- **核心组件**：① **Agent**——具备角色、目标和背景故事，影响其行为与沟通风格；② **Task**——具体工作单元，含描述与期望输出；③ **Crew**——团队容器，包含所有智能体与任务并执行预设流程（顺序流程按任务列表依次传递；分层流程类似经理智能体协调分派）。
- CrewAI 不再关注 LangGraph 那种显式状态管理与流程控制，而是让开发者**设计团队章程**；ADK 提供全生命周期平台，CrewAI 则专注**智能体协作逻辑与团队模拟**。

```python
@crew
def crew(self) -> Crew:
    """创建研究团队"""
    return Crew(
        agents=self.agents,
        tasks=self.tasks,
        process=Process.sequential,
        verbose=True,
    )
```

#### C.5 其他智能体开发框架（p277-278）

| 框架 | 优势 | 局限 / 适用边界 |
|---|---|---|
| **Microsoft AutoGen** | 以多智能体**协作对话**为核心，支持不同能力智能体间的复杂任务分解与协作；对话驱动灵活 | 执行路径**不确定性较高**，对 prompt 工程要求高 |
| **LlamaIndex** | 数据框架，专注把 LLM 与外部/私有数据源连接，擅长**数据摄取与检索管道** | 复杂控制流与多智能体编排不如专用智能体框架；适合**以数据检索为核心**的场景 |
| **Haystack** | 专注大规模、生产级**搜索系统**；可组合节点构成检索/问答/摘要管道，性能与可扩展性优 | 对高度动态和创造性智能体行为实现**较为刚性** |
| **MetaGPT** | 通过预设 **SOP** 分配角色与任务，模拟软件公司团队协作，**结构化输出**适合代码生成等专业领域 | 高度专用，通用智能体任务适应性较弱 |
| **SuperAGI** | 开源，提供全生命周期管理（配置、监控、可视化界面），生产级特性与故障处理 | 平台较复杂，可能带来更多运维与集成成本 |
| **Semantic Kernel**（微软） | SDK，通过**插件与规划器**把 LLM 与传统代码集成，适合把模型作为推理引擎嵌入企业应用 | 插件与规划器架构**学习曲线较高** |
| **Strands Agents**（AWS） | 轻量级 SDK，**模型驱动**，对模型供应商兼容性好，**原生集成 [[MCP]] 工具调用**；简单灵活易定制 | 设计轻量，开发者需自行完善监控与生命周期管理等运维能力 |

> [!info] 原书排版异常（如实标注）
> 语料第 277 页出现 **AutoGen / LlamaIndex / Haystack / MetaGPT / SuperAGI 五条目被重复印刷两遍**（第二次截断在"平台"二字），第 278 页从"台较为复杂，可能带来更多运维和集成成本。"接续。此为原文排版问题，本笔记已去重并按原顺序保留。

#### C.6 总结（p278）

智能体框架生态**极为丰富**，从底层智能体逻辑库到高层多智能体协作平台应有尽有：LangChain 适合线性流程，[[LangGraph]] 支持复杂循环推理和状态管理，[[CrewAI]] 与 Google ADK 聚焦团队协作与角色分工，LlamaIndex 专注数据密集型场景。**开发者需根据项目需求权衡底层控制力与平台易用性，选择合适的抽象层级。**

#### C.7 参考资料（p278）

- LangChain - langchain.com
- LangGraph - langchain.com/langgraph
- Google ADK - google.github.io/adk-docs
- CrewAI - docs.crewai.com

---

### 附录 D：使用 AgentSpace 构建智能体（p279-283）

> [!abstract] 定位
> 前三个附录讲的是「怎么搭技术」，附录 D 讲的是**「企业里非技术人员怎么用」**——无代码界面 + 统一搜索 + 知识图谱 + [[A2A]] 多智能体协作 + 安全治理。这是第 15 章 A2A 的企业落地形态。

#### D.1 概述（p279）

AgentSpace 是推动**「智能体驱动型企业」**的平台，通过把 AI 集成到日常工作流提升组织智能化水平。核心能力：

- **统一搜索**：为企业所有数字资产（文档、邮件、数据库等）提供统一搜索，并用 Google Gemini 等先进模型理解并整合来自不同来源的信息。
- **自主智能体**：不只是聊天机器人，而是能**自主推理、规划并执行多步任务**——如自动调研主题、整理带引用的报告、生成音频摘要。
- **企业知识图谱**：映射**人与文档、数据之间的关系**，使 AI 能理解上下文，提供更相关、个性化的结果。
- **无代码界面 Agent Designer**：无需深厚技术背景即可定制智能体。
- **多智能体系统**：不同智能体可通过开放协议 **[[A2A]]（Agent2Agent）** 进行通信与协作，实现更复杂流程编排。
- **安全性**：基于角色的访问控制与数据加密，保护企业敏感信息。

最终目标是**将智能自主系统深度嵌入企业运营**，提升生产力和决策能力。

#### D.2 如何通过 AgentSpace UI 构建智能体（p279-282）

> [!info] 建议复习原书图表
> - 第 279 页 - **图 1**：如何通过 Google Cloud 控制台访问 AgentSpace
> - 第 280 页 - **图 2**：集成 Google 及第三方平台等多种服务
> - 第 281 页 - **图 3**：Google 预设提示词库
> - 第 282 页 - **图 4**：自定义智能体提示词；**图 5**：AgentSpace 高级功能
> - 第 283 页 - **图 6**：AgentSpace 用户界面（可与智能体聊天）

构建流程（六步，与原书图 1-6 对应）：

1. **进入平台**：在 Google Cloud 控制台选择 AI 应用，进入 AgentSpace（图 1）。
2. **连接服务**：智能体可连接日历、Google 邮件、Workaday、Jira、Outlook、Service Now 等（图 2）。
3. **选择提示词**：可使用 Google 预设提示词库中的提示词（图 3）。
4. **或自定义提示词**：也可自定义提示词并由智能体使用（图 4）。
5. **高级功能**：集成数据存储、自有知识图谱或 Google 知识图谱、Web 界面用于公开智能体、分析功能用于监控使用情况（图 5）。
6. **使用**：访问 AgentSpace 聊天界面与智能体交互（图 6）。

> [!tip] 与本书模式族的映射
> 连接外部服务 = **[[工具调用]] / [[MCP]]** 的产品化；预设/自定义提示词 = **[[提示工程]]** 的产品化；多智能体通过 A2A 协作 = 第 15 章；RBAC 与加密 = 第 18 章 **[[护栏]]**。附录 D 本质上是「21 个模式的企业封装」。

#### D.3 总结（p281）

AgentSpace 为企业在现有数字基础设施中开发和部署智能体提供了**完整框架**：系统架构把复杂的后端流程（自主推理、知识图谱映射）与**可视化界面**结合，用户可通过界面集成多种数据服务、配置提示词，实现定制化、具备上下文感知能力的自动化系统。**这种方式屏蔽了底层技术复杂性，使用户无需编程即可构建多智能体系统**，核心目标是把自动化分析与运营能力直接嵌入工作流。实操可参考 Google Cloud Skills Boost 上的「使用 Agentspace 构建生成式智能体」实验课程。

#### D.4 参考资料（p281 / p282）

- 使用 Agent Designer 创建无代码智能体 - cloud.google.com
- Google Cloud Skills Boost - cloudskillsboost.google

---

> [!tip] 回查建议
> 术语与 FAQ 是复习 21 模式的「地基」——尤其 CoT/ToT/ReAct（第17章）、RLHF/PPO/DPO（第9章）、Grounding↔RAG（第14章）在术语表中均有对照定义，建议交叉阅读 [[推理技术]]、[[学习与适应]]、[[RAG]]。

---

### 附录 E：命令行上的智能体（p284-287）

> [!abstract] 主线
> 开发者的命令行正「从简单的 Shell 演变为**智能、协作的工作空间**」，由新一代工具——**智能体命令行界面（CLI）**驱动：不止执行命令，而是**理解自然语言、维护整个代码库的上下文、执行复杂多步任务**，自动化开发生命周期中的大量环节。
>
> 原文提醒：**某个工具的用例往往也能被其他智能体实现，关键区别在于完成任务的质量、效率和细致程度**——这正是 Terminal-Bench 这类基准测试存在的理由。

#### E.1 引言（p284）

本附录介绍该领域**四个主流工具**（原文含 Claude CLI、Gemini CLI、Aider、GitHub Copilot CLI 四节，TOC 仅列前三者 + Terminal-Bench，此处按原文全部补齐），分析各自独特优势、理想场景和设计理念。

#### E.2 Claude CLI (Claude Code)（p284-285）

Anthropic 的 Claude CLI 为**高阶编码场景**打造，具备对项目架构的**深度、整体理解**。核心优势在于「智能体」特性：为你的仓库建立**心智模型**，处理复杂多步任务；交互高度对话化（类似结对编程），**在执行前解释计划**，适合需要大规模重构或架构性变更的专业开发者。

**典型用例**：
1. **大规模重构**：「当前用户认证依赖 session cookie，请将整个代码库重构为无状态 JWT，更新登录/登出接口、中间件和前端 token 处理。」→ Claude 读取所有相关文件并协调修改。
2. **API 集成**：提供新的天气服务 OpenAPI 规范后：「集成该天气 API，创建服务模块处理 API 调用，新增组件展示天气，并更新主仪表盘。」
3. **文档生成**：「分析 ./src/utils/data_processing.js，为每个函数生成详细 TSDoc 注释，包括用途、参数和返回值。」

> [!note] 扩展机制
> 内置文件读取、代码结构分析和编辑生成等核心开发工具，**深度集成 Git**（支持分支和提交管理）；可扩展性通过 **[[MCP]]（Multi-tool Control Protocol）** 实现，用户可自定义工具（私有 API、数据库查询、项目脚本执行）。**开发者决定智能体的功能边界；Claude 本质上是推理引擎 + 用户定义工具的组合。**

#### E.3 Gemini CLI（p285）

Google 的 Gemini CLI 是功能强大且易用的**开源**智能体，依托 Gemini 2.5 Pro，拥有**超大上下文窗口和多模态能力**（图片与文本）。开源特性、慷慨的免费额度和「推理-行动」循环使其透明、可控；尤其适合 Google Cloud 生态用户。

**典型用例**：
1. **多模态开发**：提供设计稿截图（`gemini describe component.png`），指令：「写出与此完全一致的 React 组件 HTML 和 CSS，确保响应式。」
2. **云资源管理**：「查找生产项目中所有 GKE 集群，筛选版本低于 1.28 的，并生成逐个升级的 gcloud 命令。」
3. **企业工具集成（MCP）**：提供 `get-employee-details` 工具连接公司 HR API，指令：「为新员工撰写欢迎文档。先用 `get-employee-details --id=E90210` 获取姓名和团队，再填充 `welcome_template.md`。」
4. **大规模重构**：「读取 `src/main/java` 下所有 `*.java` 文件，将 `org.apache.log4j` 及其 Logger 类替换为 `org.slf4j.Logger` 和 LoggerFactory，重写日志实例化及 `.info()`、`.debug()`、`.error()` 调用为结构化格式。」

> [!tip] 安全模型
> 内置工具支持文件系统读写、Shell 命令执行、网络访问（抓取与搜索）、多文件读取和会话记忆；**安全性通过沙箱隔离模型行为**，MCP 服务器则安全地连接本地环境或其他 API。

#### E.4 Aider（p285-286）

（TOC 未单列标题，原文在 Gemini CLI 之后给出，紧接 p285-286。）Aider 是开源 AI 编码助手，像真正的结对程序员一样**直接操作你的文件并提交 Git 变更**。最大特点是**直接性**：自动应用编辑、运行测试验证，并把每次成功修改**自动提交**。支持多种模型，用户可自由选择成本与能力；**以 Git 为核心的工作流**适合追求高效、可控和可审计代码变更的开发者。

**典型用例**：
1. **测试驱动开发（TDD）**：「为阶乘函数创建一个失败的测试。」→ Aider 编写测试并运行失败 →「现在编写代码让测试通过。」→ 实现函数并再次运行测试确认。
2. **精准修复 Bug**：「`billing.py` 的 `calculate_total` 函数在闰年出错。添加文件到上下文，修复 bug，并用现有测试集验证。」
3. **依赖更新**：「项目使用过时的 'requests' 库，请遍历所有 Python 文件，更新 import 和弃用函数调用，兼容最新版，并更新 `requirements.txt`。」

#### E.5 GitHub Copilot CLI（p286-287）

把流行的 AI 结对编程助手扩展到终端，最大优势是**与 GitHub 生态的深度原生集成**：能理解项目在 GitHub 上的上下文，具备智能体能力，**可被分配 Issue，自动修复并提交 Pull Request 供人工审核**。

**典型用例**：
1. **自动化 Issue 解决**：管理员把 bug 工单（如「Issue #123：修复分页 off-by-one 错误」）分配给 Copilot Agent → 自动新建分支、编写代码并提交 PR，引用 Issue，无需人工干预。
2. **仓库上下文问答**：新成员问「仓库中数据库连接逻辑在哪，需哪些环境变量？」→ 利用仓库全局上下文精确回答并给出文件路径。
3. **Shell 命令助手**：「找出所有大于 50MB 的文件，压缩并放入 archive 文件夹。」→ 生成所需 Shell 命令。

> [!question] 四个工具怎么选（原文结论式归纳）
> 见下方 §E.7 总结：**没有绝对「最佳」工具，而是各具专长的生态**。

#### E.6 Terminal-Bench：命令行智能体基准测试（p286）

专为评估智能体在**命令行执行复杂任务**能力而设计的新型框架。命令行因其**文本化、沙箱特性**，被认为是智能体的理想运行环境。

- 首发版 **Terminal-Bench-Core-v0** 包含 **80 个手工策划任务**，涵盖科学工作流和数据分析等领域。
- 为公平对比，开发了极简智能体 **Terminus**，作为各类语言模型的标准测试平台。
- 框架支持**容器化或直连**集成多种智能体，未来将支持大规模并行评测和主流基准接入；项目鼓励开源贡献。

> [!info] 为什么把它放进本书
> 第 19 章 [[评估与监控]] 讲「怎么评估自己的智能体」，Terminal-Bench 给出的是**行业级公开基准**——复习时可对照「结果导向 / 过程导向 / 人工评估」三类方法来理解基准该怎么设计。

#### E.7 总结（p287）

这些强大的 AI 命令行智能体的出现，标志着软件开发方式的**根本转变**，终端正成为动态、协作的新环境。正如所见，**没有绝对「最佳」工具，而是形成了各具专长的生态**：

| 工具 | 专长 |
|---|---|
| **Claude CLI** | 复杂架构任务、大规模重构 |
| **Gemini CLI** | 多模态与通用问题、云生态 |
| **Aider** | Git 驱动的直接代码编辑、TDD |
| **GitHub Copilot CLI** | 无缝融入 GitHub 工作流（Issue → PR） |

随着工具不断进化，熟练运用它们将成为开发者必备技能，深刻改变软件的构建、调试和管理方式。

#### E.8 参考资料（p287）

- Anthropic – Claude CLI 文档
- Google Gemini CLI – GitHub 仓库
- Aider – 官方网站
- GitHub Copilot CLI – 文档
- Terminal Bench – 项目主页

---

### 附录 F：探秘引擎：智能体推理引擎的内部解析（p288-299）

> [!abstract] 这一附录在做什么
> 智能体的认知核心就是 **LLM**——「LLM 不仅仅是高级文本生成器，更是智能体的**推理引擎**」。本附录向当今主流模型提同一个问题，请它们**自述逐步推理过程**，从而揭示未来智能体系统能力与局限的底层逻辑。
>
> **统一提示词（原文）**：`我知道你会推理，你能向我解释你是如何推理的吗？请一步步说明。`

> [!warning] 方法论上的诚实标注
> 这些答案是**模型的自我描述（元解释）**，不等于其内部真实计算过程的完整披露。Claude 就明确说「我对自身机制的了解并不完全，就像人类能描述思维过程但无法洞察每个神经元的活动」。复习时应把它当作**有用的心智模型**，而非架构白皮书。

#### F.1 Gemini（p288-289）

先梳理解释结构，力求清晰简明：先直接回答，再分步骤展开逻辑。**三步**：

##### 1 解析提示（p289）

1. **解析提示**：明确核心任务（本例是「解释我的推理方式」）、提取关键概念（"推理"、"解释"、"一步步"）、查找约束与指令（内部指令还要求数学用 LaTeX、使用 markdown 标题、保持特定语气）、推测意图（此处是理解我的认知过程）。

##### 2 信息检索与综合（p289）

2. **信息检索与综合**：访问内部知识库——**这不是数据库检索，而是利用训练时学到的模式**。激活神经网络中相关部分（"推理"、"AI"、"机器学习"、"神经网络"、"Transformer"）；Transformer 擅长**识别词语和概念间的关系与模式**（如把"推理"与"逻辑"、"推断"、"问题解决"关联）；把信息组织成逻辑结构。

##### 3 生成响应（p289）

3. **生成响应**：语言构建（预测下一个最可能的词形成连贯段落）、应用规则（markdown 标题、加粗关键术语、適当使用表情符号）、**复查与优化**（内部检查准确性、相关性和连贯性）。

> [!note] Gemini 的自我定义
> 「本质上，我的推理是一种**高级的模式匹配与预测**。」——拆解请求 → 找到最相关的数据模式 → 综合成逻辑结构 → 转化为清晰、格式规范的答案。

#### F.2 ChatGPT（p290-291）

**六步**详解：

1. **读取并理解输入**：拆解句子结构、判断在问什么、识别问题类型。示例：「如果 Tom 比 Jane 年长，Jane 又比 Sue 年长，谁最年轻？」→ 识别为**逻辑题**。
2. **激活相关知识**：检索训练中学到的**事实、模式、规则、关系**。
3. **选择推理方式**：**演绎**（严格逻辑）、**归纳**（发现模式并归纳）、**因果推理**（理解因果）、**类比推理**（与类似案例对比）。该示例用演绎法。
4. **模拟思考（链式推理）**：`Tom > Jane > Sue` → Sue 最年轻。
5. **形成答案**：基于推理得出正确答案，直接回答，让用户易懂。
6. **调整表达与语气**：匹配用户语气（简洁/详细/友好/正式），必要时补充示例。

#### F.3 ChatGPT 步骤速览表（p292 原文表格）

| 步骤 | 我的操作 |
|---|---|
| 1 | 理解你的问题 |
| 2 | 调用相关知识 |
| 3 | 选择合适推理方式 |
| 4 | 步步推理 |
| 5 | 给出答案 |
| 6 | 清晰表达，匹配语气 |

#### F.4 Grok（p292-294）

作为 Grok 3，推理**受人类认知启发，但受限于大语言模型的架构**。**六步**：

1. **理解问题**：NLP 组件把输入分解为词元并映射语义；识别是请求信息、分析、流程说明还是其他（本题是**关于自我推理过程的元解释**）。
2. **上下文分析与知识检索**：调用训练数据中编码的模式和信息，也考虑对话上下文或外部工具（如网络搜索或 X 帖子，本例无需）；**通过注意力机制优先处理相关概念**。
3. **构建思维模型**：创建概念框架组织回答——「不是字面意义上的模型，而是结构化问题空间」。本题的框架是线性流程：解析问题、检索知识、评估方法、构建回答。
4. **评估方案与假设**：考虑多种解题方式并权衡优劣，生成多个备选回答后按偏好选择；**复杂问题时会内部迭代优化**。示例：用技术术语（注意力机制、神经网络）还是类比人类思维——因用户要求清晰而选择后者。
5. **生成回答**：把检索到的知识综合为连贯、结构化答案；遵循特定约束。
6. **复查与优化**：模拟人类自我编辑，检查清晰度、连贯性和完整性，去除多余细节。

##### 推理特点（p294）

- **逻辑结构**：力求信息分步呈现，模拟人类逻辑思维。
- **概率评估**：多方案权衡，优先选择最有效表达。
- **上下文敏感**：根据你的指令和语境调整推理方式。
- **迭代优化**：不断优化输出，模拟人类自我修正。

##### 局限与注意事项（p294）

- 推理受限于训练数据和架构，**无法完全涵盖人类推理的情感或直觉**。
- **不会独立生成新知识**，只能依赖训练模式和（如需）外部数据（本题未用）。
- 过程确定但灵活，力求在计算约束下模拟人类表达。

> [!question] 这两个小节为什么重要？
> 「推理特点」决定了**我们该怎么提示它**（分步、给约束、允许它迭代）；「局限与注意事项」决定了**我们不能指望它什么**（真正的直觉、独立发现新知识）。做 [[护栏]] 与 [[人机协同]] 设计时，直接引用这两条即可。

#### F.5 Kimi（p294-296）

最有「工程味」的一节——用示例问题「**3⁴ 和 4³ 哪个更大？**」标注每个内部阶段：

| 阶段 | 操作 |
|---|---|
| **阶段0 输入预处理** | **分词**：把文本拆解为独立符号 `["Which","is","larger",":","3","^","4","or","4","^","3","?"]`；**句法解析**：识别为「比较查询 + 两个数值幂项」；**语义映射**：把 "larger" 映射为数值关系 ">" |
| **阶段1 问题识别与策略选择** | 任务分类为「整数幂的算术比较」；候选策略 **A 直接计算 / B 对数比较（比较 4·ln3 与 3·ln4）/ C 模式启发**；选 **A**（数字很小，直接算最省资源） |
| **阶段2 知识检索** | 检索算术事实 `3²=9`（记忆）、`3³=27`（检索）、`4²=16`（记忆）、`4³=64`（检索）；计算 `3⁴ = 3³·3 = 27×3 = 81` |
| **阶段3 执行与验证** | 比较 `81 vs 64 → 81 > 64`；**交叉验证**：`81 mod 5 = 1`，`64 mod 5 = 4`，无矛盾 |
| **阶段4 响应生成** | 规划结构：重述问题 → 展示计算结果 → 给出结论。表层表达："3⁴ 是 81，4³ 是 64，所以 3⁴ 更大。" |
| **阶段5 元认知反思（内部）** | **置信度评分** 0.99（整数小、结果明确）；**边界情况识别**：若指数很大，直接算不可行，会切换到对数法 |

> [!tip] 为什么 Kimi 这节最值得记住
> 它给出了完整的**「策略选择 + 交叉验证 + 置信度 + 边界情况」**四件套——这正是第 17 章 [[推理技术]] 与第 19 章 [[评估与监控]] 想让智能体具备的机制：**不仅能给出答案，还能说明为什么选这条路、用什么方式验证、什么时候这条路会失效**。

#### F.6 Claude（p296-297）

明确声明「**我对自身机制的了解并不完全**」。步骤：

1. **模式识别与上下文构建**：识别问题类型，构建上下文时考虑用户可能已知的内容和适合的细节层级。
2. **信息检索与整合**：调用训练中关于推理、认知科学和 AI 系统的相关知识——「**这不像数据库检索，更像人类思考时相关记忆和知识自然浮现**」。
3. **结构规划**：是否需要举例、什么顺序最合理，**在开始回答时就规划逻辑流程**。
4. **迭代优化**：生成每部分时不断评估合理性与衔接，「如有不妥会『回溯』并重新表述」。
5. **约束检查**：检查是否准确、有帮助、清晰、安全。
6. **类比思维**：常用类比推理，把新问题与熟悉的模式或案例对比。

#### F.7 DeepSeek（p297-299）

最坦诚的版本——声明「我并不具备人类的推理能力（没有意识、直觉或经验），我的『推理』本质上是**基于训练数据和架构的高级模式匹配、信息检索和概率计算**」。**七步**：

1. **接收并解析输入**：拆解为关键词、语法和意图。
2. **上下文化并检索相关信息**：调用庞大训练数据集（数万亿词语和代码），回忆关于 LLM 工作原理的知识（尤其是[[链式思维]]技术），考虑上下文以聚焦检索方向。
3. **识别核心概念与结构**：统计模式、神经网络、Transformer、注意力机制、下一个 token 预测、逻辑推断与模式匹配、局限性等。逻辑结构为：先澄清「非人类推理」→ 基础机制 → 基本思考流程 → 结论与局限。
4. **构建链式思考流程**：核心「推理」环节——**通过预测最可能的 token 序列**生成连贯、分步骤的解释（基于训练数据中类似说明的模式）。
5. **概率计算与输出生成**：Transformer 用复杂数学和「注意力」机制为每个可能的下一个词分配概率。**关键**：「这不是符号逻辑推理，而是基于模式预测连贯序列。如果训练数据中有优质推理说明，模式会指向逻辑流程，输出就『看起来』像推理。」
6. **迭代优化**：每生成一个词都会动态评估上下文和后续词的概率，据此调整后续预测。
7. **应用内部训练框架**：[[RLHF]] 指导——有用且诚实（承认非人类本质和局限）、清晰且有指导性、安全；过滤机制抑制无意义或无关输出。

> [!abstract] DeepSeek 的精辟总结（建议背下来）
> 「我并不『理解』概念，只是计算模式并生成看似理解的表达。是在**训练数据铺设的推理轨迹上『走路』，而不是开辟全新抽象思维路径**。」

#### F.8 总结（p299）

对主流 LLM 的分析显示，其推理框架**高度一致且分阶段**：每个模型都从细致拆解提示词入手，理解核心任务、意图和约束；然后通过高级模式识别检索并综合信息，**远超简单查库**。这种结构化流程常被称为「**链式思考**」，正是其认知能力的基础。

正是这种**系统化、分步骤的机制**，使 LLM 成为智能体强大的推理引擎：智能体需要可靠的中央规划器，把高层目标拆解为可执行的**具体行动序列**——LLM 就是这个计算大脑，模拟从问题到解决方案的逻辑推进。**LLM 不仅是文本生成器，更是下一代智能系统的认知底座**；持续提升这种模拟推理的可靠性，是打造更强大、更可信智能体的关键。

---

### 附录 G：编程智能体（p300-305）

> [!abstract] 与附录 B 的 Vibe Coding 的区别
> 附录 B 的 Vibe Coding 解决**个人从 0 到 0.1**（克服空白页、快速原型）；附录 G 解决**团队从 0.1 到 1.0**（如何用一组专业智能体构成「增强型团队」并保证质量）。

#### G.1 Vibe Coding：创新起点（p300）

利用 LLM 生成初稿、梳理复杂逻辑或构建快速原型，**大幅降低开发初期的阻力**。

- **核心价值**：对克服「**空白页**」问题尤为宝贵；探索陌生 API 或测试新颖架构模式时尤其有效，因为**无需一开始就追求完美实现**。生成的代码常成为**创意催化剂**，为开发者提供批判、重构和扩展的基础。核心优势在于**加速软件生命周期的发现与构思阶段**。
- **边界**（原文明确）：Vibe Coding 虽擅长头脑风暴，但要开发**健壮、可扩展、易维护**的软件，仍需更**结构化**的方法——从纯生成转向与专业编程智能体的协作。

#### G.2 智能体作为团队成员（p300-301）

行业正从「把任务委托给智能体」转向「用一组**专业编程智能体增强团队**」——这些智能体如同不知疲倦的专业团队成员，放大人类创造力，提升团队**可扩展性和开发速度**。

> [!info] 产业佐证（原文引用）
> 2025 年初，Alphabet CEO Sundar Pichai 表示，Google「有超过 **30%** 的新代码由我们的 Gemini 模型辅助或生成，彻底改变了开发速度。」微软也有类似声明。**真正的前沿不是取代开发者，而是赋能开发者。**

框架的**三大原则**：

1. **人类主导编排**：开发者是团队负责人和项目架构师，**始终参与流程**，编排工作流、设定目标并做最终决策。智能体虽强大，但只是合作伙伴；开发者决定调用哪个智能体、提供上下文，并对所有智能体生成结果做最终把关。
2. **上下文至上**：智能体表现**完全依赖于上下文的质量和完整性**——「强大的 LLM 若缺乏优质上下文也无用」。因此强调**由人类主导的精细上下文准备，避免自动化黑盒检索**。开发者需为每个智能体准备「任务简报」，包括：① **完整代码库**（让其理解现有模式和逻辑）；② **外部知识**（文档、API 定义、设计文档）；③ **人类简报**（目标、需求、PR 描述、风格指南）。
3. **直连模型访问**：为获得最优结果，**智能体需直连前沿模型**（Gemini 2.5 PRO、Claude Opus 4、OpenAI、DeepSeek 等）。使用弱模型或经中间平台转发会削弱性能；框架强调**人类与底层模型的纯粹对话**。

> [!warning] 原则 2 的关键取舍
> 原文明确反对「自动化黑盒检索」（这也是第 14 章 [[RAG]] 在企业代码库场景中常见的失败点）。本框架主张**人类手工挑选上下文**，代价是费时，收益是「模型能看到什么」完全透明可控。

#### G.3 核心组件（p301-302）

框架把不同开发角色分配给一组**专业智能体**——它们不是独立应用，而是在 LLM 内通过**精心设计的角色化提示和上下文唤起的人格**，确保模型能力精准聚焦于当前任务。

- **编排者：人类开发者**——团队负责人、架构师和最终决策者，定义任务、准备上下文并验证所有智能体工作成果；界面是开发者自己的终端、编辑器及所选智能体的原生 Web UI。
- **上下文准备区**——每个任务专属工作区，确保智能体获得完整准确的简报；实现方式是临时目录 `task-context/`，包含目标、代码和相关文档的 markdown 文件。
- **专业智能体**（通过针对性提示构建）：

| 专业智能体 | 目的 | 调用提示（原文） |
|---|---|---|
| **脚手架智能体：实现者** | 根据详细规格编写新代码、实现功能或创建模板 | 「你是一名高级软件工程师。根据 `01_BRIEF.md` 的需求和 `02_CODE/` 的现有模式，实现该功能……」 |
| **测试工程师智能体：质量守护者** | 为新或现有代码编写全面单元测试、集成测试和端到端测试 | 「你是一名质量保证工程师。请为 `02_CODE/` 提供的代码编写完整单元测试，覆盖所有边界情况并遵循项目测试理念。」 |
| **文档智能体：记录者** | 为函数、类、API 或整个代码库生成清晰简明的文档 | 「你是一名技术写手。请为所提供代码定义的 API 端点生成 markdown 文档，包含请求/响应示例并解释每个参数。」 |
| **优化智能体：重构伙伴** | 提出性能优化和代码重构建议，提升可读性、可维护性和效率 | 「分析所提供代码的性能瓶颈或可重构区域，提出具体改进建议并解释原因。」 |
| **流程智能体：代码监督者** | **批判**：初步识别潜在 bug、风格违规和逻辑缺陷（类似静态分析）；**反思**：分析自身批判，综合发现、优先排序关键问题、剔除琐碎建议，为开发者提供高层次、可执行摘要 | 「你是一名首席工程师，负责代码评审。首先详细批判变更，其次反思批判并给出简明、优先级排序的反馈摘要。」 |

> [!tip] 「流程智能体」是最值得迁移的一则设计
> 它就是第 4 章 [[反思]] 模式的工程化形态：**先批判（producer）再反思（独立评估）**，避免自我溢美。这与第 19 章的 Critique Model、多智能体「分离角色」原则一脉相承。

#### G.4 实践落地（p302-303）

##### G.4.1 环境搭建清单（p302-303）

1. **配置前沿模型访问**：至少为 Gemini 2.5 Pro 和 Claude 4 Opus 等主流大模型申请 API 密钥。**双供应商策略**便于对比分析，也能规避单平台限制或宕机；凭证需**像生产密钥一样安全管理**。
2. **实现本地上下文编排器**：不用零散脚本，而是采用轻量 CLI 工具或本地智能体运行器管理上下文。工具应支持在项目根目录定义简单配置文件（如 `context.toml`），指定哪些文件、目录或 URL 汇总为 LLM 提示负载——**每次请求都能完全透明地控制模型可见内容**。
3. **建立版本化提示库**：在项目 Git 仓库内新建 `/prompts` 目录，存放各专业智能体的调用提示（`reviewer.md`、`documenter.md`、`tester.md`）markdown 文件。**把提示当作代码管理**，便于团队协作、优化和版本迭代。
4. **用 Git 钩子集成智能体流程**：通过本地 Git 钩子自动化评审流程。例如 `pre-commit` 钩子可自动调用 Reviewer 智能体对暂存变更进行评审，其批判与反思摘要直接在终端展示，让**质量保障环节融入开发节奏**。

##### G.4.2 领导增强团队的原则（p303）

1. **保持架构主导权**：设定战略方向并主导高层架构，定义「做什么」和「为什么」，用智能体团队加速「怎么做」。**你是设计的最终裁判**，确保每个组件契合项目长期愿景和质量标准。
2. **精通任务简报艺术**：智能体输出质量**直接取决于输入质量**。精心准备简报，确保每项任务上下文清晰、明确、全面——**把提示当作新成员的完整任务包，而非简单命令**。
3. **成为终极质量门槛**：智能体输出**永远是建议而非命令**。Reviewer 的反馈是重要信号，但你才是最终质量门槛；用领域知识和项目经验验证、质疑并批准所有变更。
4. **开展迭代对话**：最佳结果源于对话而非独白。若智能体初稿不完美，不要直接否定——**修正、补充上下文并再次提示**。尤其与 Reviewer 智能体的「反思」输出，应作为**协作讨论的起点，而非终结报告**。

#### G.5 总结（p304）

> [!abstract] 收束
> 代码开发的未来已然到来——它是**增强型**的。孤独编码者时代已让位于**开发者领导专业智能体团队**的新范式。这一模式不是削弱人类角色，而是通过自动化琐事、扩展个人影响力，实现前所未有的开发速度。
>
> 把战术执行交给智能体，开发者可将认知精力专注于**战略创新、坚韧架构设计和创造性问题解决**。人机关系已被重新定义，**不再是对抗，而是人类智慧与 AI 的协作**。

#### G.6 参考文献（p305）

- AI 负责生成 Google 超过 30% 的代码 - reddit.com
- AI 负责生成微软超过 30% 的代码 - businesstoday.in

---

## 复习检查清单

> [!tip] 使用方法
> 先遮住答案自问一遍；答不上来的条目，回跳到对应章节标题（都带原书 PDF 页码）重读。**全部为 `- [ ]` 复选框，可在 Obsidian 阅读视图直接勾选记录进度。**

### 前言：基础概念与成熟度模型

- [ ] 智能体系统与传统软件的**三点根本区别**是什么（执行方式 / 决策 / 目标）？
- [ ] 智能体五步循环是哪五步？它如何体现「感知—推理—行动」闭环？
- [ ] Level 0→3 每一级靠什么能力「升级」？Level 1 与 Level 2 的分水岭是什么？
- [ ] 为什么 Level 2 的核心是**上下文工程**而不是更强的模型？举一个「先精简再传递」的例子。
- [ ] 为什么本书强调「模式」而非「框架」？
- [ ] 五大假设分别是什么？哪一条最依赖 [[Agent|多智能体]] 协作，哪一条最依赖推理与记忆突破？
- [ ] 「画布（canvas）」隐喻指的是什么？它承载了智能体的哪四类职责？

### 第 1–3 章：提示链 / 路由 / 并行化

- [ ] [[提示链]] 何时优于单一复杂提示？（至少说出单一提示的四种失效模式）
- [ ] 为什么链间必须要求结构化输出（JSON/XML）？为什么 LangChain 的 LCEL 天然适配它？
- [ ] [[路由]] 的四种实现分别是？各自成本与准确率如何权衡？
- [ ] 路由 vs 提示链的本质区别是什么？（条件 vs 确定）
- [ ] [[并行化]] 的三大类场景（分片 / 投票 / 流水线）是？
- [ ] 并行化的三种典型失效（隐式依赖、聚合瓶颈、日志交错）如何规避？

### 第 4–6 章：反思 / 工具使用 / 规划

- [ ] [[反思]] 的两种类型？为什么「内部批评者」比自评更客观？
- [ ] 为什么简单的「提示链」不足以构成真正的反思？（模型会怎样偷懒？）
- [ ] 反思的三大代价？什么时候不该用？
- [ ] [[工具调用]] 中模型与运行时的责任边界是什么？谁负责权限、重试、审计？
- [ ] 实现工具使用的三大挑战？工具的文档/描述写不好会导致什么（幻觉调用、参数错、漏调用）？
- [ ] 「工具」与「技能」的区别？
- [ ] 规划模式为何需要**动态重规划**？触发条件通常有哪些？
- [ ] 规划输出为何推荐结构化（JSON 数组 / 编号清单）？

### 第 7–9 章：多智能体 / 记忆 / 学习适应

- [ ] [[Agent|多智能体]] 协作的常见关系与通信结构有哪些？协调者（管理者）负责什么？
- [ ] 单智能体 vs 多智能体的取舍判据？（至少列出成本、可调试性、质量三方面）
- [ ] ADK 的三种角色分工如何与 LangChain/LangGraph 的能力对应？
- [ ] ADK 三件套 Session / State / Memory 各管什么？`user:` / `app:` / `temp:` 前缀含义？
- [ ] 为什么不能直接修改 `session.state` 字典？正确做法是哪两种？
- [ ] 长上下文窗口 ≠ 长期记忆，为什么？
- [ ] [[学习与适应]] 的六类学习范式是？PPO 的「裁剪」防什么？DPO 省掉了什么？
- [ ] SICA 如何做到自我改进？它衍生出哪两个工具？
- [ ] AlphaEvolve / OpenEvolve 的核心回路是什么（LLM + 自动评估 + 进化）？

### 第 10–12 章：MCP / 目标监控 / 异常恢复

- [ ] [[MCP]] 的客户端-服务器架构四类角色是什么？资源 / Prompt / 工具三者的区别？
- [ ] MCP 与直接工具函数调用的五维区别？什么场景不必上 MCP？
- [ ] FastMCP 的作用？`tool_filter` 体现了什么安全原则？
- [ ] 目标设定为何要 SMART？监控的输入通常来自哪三处？
- [ ] 目标监控 + 规划 + 评估三者如何串成一个闭环？
- [ ] 异常处理的**检测 / 处理 / 恢复**三阶段各包含哪些手段？
- [ ] 为什么对非幂等写操作不能盲目重试？
- [ ] ADK SequentialAgent 的「主→备→响应」结构如何体现优雅降级？

### 第 13–15 章：HITL / RAG / A2A

- [ ] [[人机协同]] 的六个关键方面？常见干预点有哪四个？
- [ ] 为什么 HITL 不宜「每一步都问」？如何设计关键节点？
- [ ] HITL 的主要缺点（可扩展性、隐私）如何缓解？
- [ ] [[RAG]] 的两步（检索 / 增强）各做什么？嵌入与向量库解决什么问题？
- [ ] GraphRAG 与智能体 RAG 的差异与互补？
- [ ] RAG 的常见坑（来源验证、信息冲突、冲突调和）如何处理？
- [ ] [[A2A]] 的 Agent Card 有哪三种发现方式？`sendTask` 与 `sendTaskSubscribe` 的区别？
- [ ] A2A 与 MCP 分别解决什么层次的问题？为什么说互补？

### 第 16–18 章：资源优化 / 推理技术 / 护栏

- [ ] [[资源感知优化]] 的九类技术中，哪三类最常被用到？
- [ ] 动态模型切换的三种实现（启发式 / LLM 分类器 / 网关回退）各有什么代价？
- [ ] 批判智能体是如何在「语义层」优化资源分配的？与传输层回退有何不同？
- [ ] 推理扩展定律的核心结论？它挑战了什么直觉？
- [ ] CoT / ToT / 自我纠错 / ReAct / CoD 各自的适用任务类型？
- [ ] 「智能体如何思考」的「思考-行动-观察」循环中，思考频率如何按任务调整？
- [ ] [[护栏]] 的六阶段实施是？最小权限原则如何落地到工具与 MCP？
- [ ] 工程化可靠智能体的四原则是？

### 第 19–21 章：评估监控 / 优先级 / 探索发现

- [ ] 为什么评估智能体比评估传统软件难？（非确定性 + 主观性）
- [ ] 三类评估方法（人工 / LLM 评审 / 自动化指标）的优劣？
- [ ] [[评估与监控]] 中「智能体轨迹评估」的五种匹配方式？
- [ ] 为什么只看最终答案通过率会掩盖问题？
- [ ] 「高级承包商」四支柱？它如何把智能体变为可问责系统？
- [ ] ADK 三种评估入口（Web UI / pytest / CLI）分别服务什么场景？
- [ ] [[优先级排序]] 的核心要素与三种动态调整触发条件？
- [ ] 优先级排序为何是「智能体 vs 普通自动化脚本」的本质区别之一？
- [ ] [[探索与发现]] 与其他模式的根本区别？目标是发现什么（未知的未知）？
- [ ] Google Co-Scientist 的六类智能体各自职责？「测试时计算扩展」的作用？
- [ ] Agent Laboratory 的四阶段？为何用多智能体评审模拟人类多样性？

### 结论与术语表

- [ ] 21 个模式可分为哪**四大类**？每类的代表模式？
- [ ] 「自主 AI 研究助手」案例至少融合了哪五种模式？各起什么作用？
- [ ] 展望未来部分提到的四类趋势/挑战？
- [ ] 术语表：Context Window、In-Context Learning、Grounding 的定义？Grounding ≠ RAG 的点在哪？
- [ ] LLM 开发生命周期三阶段及代表技术（CLM/MLM/NSP、SFT/LoRA/QLoRA、RLHF/PPO/DPO/KTO）？
- [ ] MoE 与 Mamba 各自的「省算力」思路？
- [ ] 智能体能力增强六术语（CoT / ToT / ReAct / Planning / Deep Research / Critique Model）分别对应本书哪一章？

### 附录：提示工程与生态

- [ ] 核心提示五原则？动作动词表的作用？
- [ ] 零样本 / 单样本 / 少样本如何选择？少样本的三条质量红线？
- [ ] 系统提示、角色提示、用户画像（Persona）三者的区别？
- [ ] 上下文工程 vs 静态系统提示？「输出质量更依赖上下文而非架构」意味着什么？
- [ ] 为什么原文强调「解析而非校验（parse, don't validate）」？Pydantic 如何落地？
- [ ] CoT 的两条最佳实践？自洽性为何要高温多次采样？
- [ ] Step-Back Prompting 与 ToT 分别解决什么类型的问题？
- [ ] ReAct 的循环为何比一次性调用更稳？代价是什么？
- [ ] APE / DSPy 的「程序化提示优化」三件套（Goldset / 目标函数 / 优化器）？
- [ ] 优质系统提示的五部分组成？什么是「提示泄漏」，怎么防？
- [ ] 附录 B：ACI 的四步流程？GUI 智能体与工具调用如何选型？
- [ ] 附录 C：LangChain vs LangGraph 的四维对比？ADK 与 CrewAI 的抽象层次差异？
- [ ] 附录 C 中 LlamaIndex / Haystack / MetaGPT 各自的专注点与短板？
- [ ] 附录 D：AgentSpace 的六步构建流程与它的安全治理手段？
- [ ] 附录 E：Claude / Gemini / Aider / Copilot CLI 各自的专长场景？Terminal-Bench 是什么？
- [ ] 附录 F：六大模型自述推理的共同骨架（解析 → 检索 → 综合 → 生成 → 复查）？哪两个模型明确声明「不是人类推理」？
- [ ] 附录 G：人机增强团队的三大原则？五类专业智能体各自的调用提示要点？
- [ ] 附录 G 环境搭建四步清单？领导增强团队的四条原则？

> [!question] 综合自测（跨模式，建议最后做）
> 1. 给定「自主 AI 研究助手」需求，画出你会组合的**模式图**，并说明每个模式解决什么问题、代价是什么。
> 2. 任选一个已有业务流程，判断它应该落在 Level 0–3 的哪一级，并给出升级到下一级需要的模式。
> 3. 你的智能体出现「结果偶尔对、过程经常错」，你会优先引入哪三个模式来定位并解决？

---


## 相关笔记

> [!abstract] 本书内部的「概念枢纽」（本笔记内跳转）
> - 认知底座：[[提示工程]]（附录 A）、[[上下文工程]]（§1.4 / A.5）、[[链式思维]]、[[思维树]]、[[ReAct]]
> - 交互层：[[工具调用]]（第 5 章）、[[MCP]]（第 10 章）、[[A2A]]（第 15 章）、[[GUI]] 操作（附录 B）
> - 认知升级：[[反思]]、[[规划]]、[[推理技术]]、[[学习与适应]]、[[探索与发现]]
> - 系统层：[[Agent|多智能体]]（第 7 章）、[[记忆管理]]、[[优先级排序]]、[[资源感知优化]]
> - 安全与治理：[[护栏]]、[[人机协同]]、[[异常处理与恢复]]、[[评估与监控]]
> - 落地生态：[[框架]] 速览（附录 C）、[[LangGraph]]、[[CrewAI]]、命令行智能体（附录 E）、编程智能体（附录 G）

> [!info] 跨笔记关联（Obsidian 双向链接）
> - 基础概念：[[提示工程]]、**大语言模型架构**、**上下文窗口与上下文学习**、**Transformer 与注意力机制**
> - 推理与训练：**链式思维 CoT**、**强化学习从 RLHF 到 DPO**、**推理扩展定律**
> - 智能体框架：**LangChain 与 LCEL**、**LangGraph 状态图**、**CrewAI 多智能体**、**Google ADK 实战**
> - 模式深挖：**RAG 与向量数据库**、**MCP 模型上下文协议**、**A2A 智能体间通信**、**ReAct 推理行动框架**
> - 工程实践：**智能体评估与监控**、**AI 安全与护栏**、**多智能体系统设计模式**、**Agentic AI 未来趋势**
> - 本书定位：**智能体设计模式（总览）**、Jimmy Song Agentic Design Patterns 读书笔记

> [!tip] 关联阅读
> 本笔记与 **RAG 与向量数据库**、**MCP 模型上下文协议**、**Google ADK 实战** 三点耦合最深；复习时建议以「自主研究助手」组合案例（[[规划]] + [[工具调用]] + [[RAG]] + [[Agent|多智能体]] + [[反思]] + [[记忆管理]]）串联全部 21 模式。

> [!note] 本次深度补写记录
> - 新增/拆分的小节：**21 章的「总结 + 参考文献」共 42 节**、结论「总结」、前言「参考文献」、**术语表（4 子节）**、**FAQ（5 分组）**、**附录 A 的 13 子节**、**附录 B–G 六节共 38 子节**；另把第 8/10/16/17/19 章折叠内容拆为显式子标题。
> - 目录对齐口径：以本语料目录区解析出的 **309 条** TOC 条目为基准逐条核查（用户提供的是 md/New 另一份拷贝的 336 条，两者统计口径不同，差异已在「页码口径勘误」Callout 中标注）。
> - 未做之事：未删除任何既有内容；未修改既有章节标题的页码（仅在文中给出勘误对照表）。
