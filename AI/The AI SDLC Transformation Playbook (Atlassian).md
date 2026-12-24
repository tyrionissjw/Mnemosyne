---
title: "The AI SDLC Transformation Playbook"
source: "ai_sdlc_transformation_playbook.pdf"
author: "Atlassian"
tags:
  - AI
  - SDLC
  - AI原生
  - 组织转型
  - Atlassian
  - 复习笔记
date: 2026-12-15
type: review-note
pages: 17
status: 精读完成
rating: 重点复习
source_format: "扫描图片版PDF（本机无OCR，采用逐页视觉精读）"
page_note: "原文印刷页码 1/15–15/15；PDF 物理页 = 印刷页 + 1（p1 为封面无印刷页码）。正文标题标注印刷页码。"
---

# The AI SDLC Transformation Playbook（Atlassian）

> [!abstract] 全文主线
> 这是 Atlassian 面向**技术与工程领导者**的 AI 原生 SDLC 转型手册（15 页印刷正文）。核心论断：**产业正把 AI 塞进为"人-sized 团队、人-sized 约束"设计的旧工作流，而旧工作流本身已成为瓶颈；产出不再是瓶颈，验证/集成/对这些产出的行动才是新的瓶颈**。因此转型不是"给每个阶段加个 AI 工具"，而是三件事同时做：①把 AI 培养成懂组织上下文的队友（context graph）；②投资度量与平台；③重构从规划到维护的五个工作流阶段，并管理由此带来的组织变化。
>
> > [!warning] 来源与提取方式（如实标注）
> > 该 PDF 共 17 页，**文字层几乎为空（全文仅 245 字符），全部是矢量/图片排版**。本机无 OCR 引擎（tesseract 未安装），故采用**逐页高分辨率渲染 + 视觉精读**。所有内容来自页面可见文字，未借助外部知识补写；表格与图示按页面可见内容重构，个别被图形化难以逐字辨认的正文段落按可辨识要点提炼，凡不确定处均以 `[!warning]` 标注。页码用**原文印刷页码**（页面右下 `n / 15`）。

---

## 01 Making the shift to AI-native SDLC（印刷 p2，PDF p3）

> [!abstract] 本阶段定位
> 回答"为什么必须整体转型而不是局部加 AI"——问题是**结构性**的，不是技术性的。

- 产业正快速重塑软件开发流程；AI 在**任务级**（单个编码、单条测试）能提升吞吐量、质量与速度，但很多团队整体回报有限。
- 原文判断：`The mismatch is structural, not technical.` —— 组织把 AI 嵌进为"人-sized 团队与人-sized 约束"设计的既有工作流，这些工作流现在成了瓶颈。
- Atlassian 的方法：依靠**人类判断 + 工程严谨性**建立一套新的团队分类（creating a new classification for teams）。
- 本指南定位：面向"想在自己组织内推动转型的人"与"想了解 Atlassian 如何应对新时代的人"，内容来自 Atlassian 自身内部经验 + 与顶级工程组织客户的协作。

> [!note] 关键结论
> **"Dev isn't the bottleneck anymore."** 开发不再是瓶颈——约束已从"代码写得多快"转移到"团队多快能验证、集成并基于产出行动"。这是全书的立论基石。

> [!info] 建议复习原书图表：印刷 p2 - 图 1（传统 SDLC vs AI-native SDLC 阶段对比图）
> 核心结论：图把 SDLC 各阶段（Planning → Design → Development → Testing → Deployment）在"传统"与"AI-native"两种模式下的形态并排对比；要点是 **AI-native 不是删掉阶段，而是每个阶段的工作内容与人/AI 分工被重新分配**，瓶颈从"开发"移到下游的验证与集成。

![[Pasted image 20261215174855.png|566]]
![[Pasted image 20261215174906.png|574]]
---

## 02 Traditional vs. AI-native SDLC workflows（印刷 p4，PDF p5）

> [!abstract] 本阶段定位
> 用一张三列对照表，逐阶段拆解传统 / AI 增强 / AI 原生三种工作流在各 SDLC 阶段的做法差异。

> [!info] 建议复习原书图表：印刷 p5 - 表（Planning / Design / Develop / Review / Maintain × 三列工作流）
> 核心结论：表格按五个 SDLC 阶段逐行、按三种成熟度逐列展开。要掌握的不是"哪一列用了 AI"，而是**同一阶段在 AI-native 下列的验收标准、人的角色、交付物形态都变了**——人从"执行者"转为"判断者/编排者"，交付从"人工产出"转为"AI 产出 + 人机审阅"。

> [!warning] 表格文字为图形化排版
> 原文该对照表为矢量绘制，单元格正文在视觉精读中只能辨认到句子片段（如各阶段描述性短句），无法逐字还原。此处保留结构（5 阶段 × 3 列）与可辨识要点，未逐字照抄；复习时建议回看原书印刷 p5 原表。

各阶段主题（据页面可辨识标题）：**Planning（规划）· Design（设计）· Develop（开发）· Review（评审）· Maintain（维护）**——这五阶段正是第 04 节 "Workflow shifts" 逐一展开的对象。

---

## 03 Platform investments（印刷 p6，PDF p7）

> [!abstract] 本阶段定位
> 转型需要两类平台投资：**Context Graph（上下文图谱）** 让 AI 像懂上下文的队友，**Measurement（度量）** 让效果可观测可管理。

### 3.1 Context Graph（印刷 p6）

- 智能体需要**推理、反思、编写与运行代码**，但只有当它们理解组织上下文时才能可靠做到：代码如何演变、团队为何做某些决策、让系统可靠运行的隐性知识。
- 这些上下文常散落在代码、工单、文档、聊天、会议纪要中；**当上下文不可访问时，智能体只能猜**——结果变得不可预测，质量下降。
- > [!note] WHAT GOOD LOOKS LIKE（做到什么样算好）
  > 组织需要一个**context graph（上下文图谱）**：包含横跨代码仓库、工作项、文档、技术标准、会议记录与聊天的**互连数据**；这些数据必须通过一个**权限感知层（permissions-aware layer）** 对人类和智能体同时可访问，使 AI 能像一个**knowledgeable teammate（懂行的队友）** 行动，而不是猜测系统形态。

> [!info] 建议复习原书图表：印刷 p6 - 图 2（Teamwork Graph 上下文图谱示意）
> 核心结论：图以 `Code` 为中心节点，放射状连出 `Why is this method important?`、`What else needs to change?`、`Who owns this?`、`Which services depend on it?` 等语义问题，再连到 `Page / Work Item / Decision / Spec / Pull Request` 与人员节点（Melanie / Liam）。要点是**代码本身不够，必须把代码与"为什么/谁负责/依赖什么/相关决策与规格"连成图谱**，agent 才能从任意代码点获得完整上下文。

- > [!info] SpotOn 客户实践（印刷 p7）
  > SpotOn CTO Mark Walz："当 agent 从错误的地方起步，一切都慢下来、成本上升。开发者最终要解释去哪找、代码为何这样写、还碰了什么。Teamwork Graph 把这一切一开始就放到 agent 面前，让它专注于把工作做完。"——印证 context graph 的实际价值。

### 3.2 Measurement（印刷 p7，PDF p8）

- > [!note] WHAT GOOD LOOKS LIKE
  > 要产出**可执行的洞见**，工作与 agent 活动必须**可观测、可度量**。通过整合来自记录系统（systems of record）、第三方 API 与 agent 会话的数据，组织可建立对 AI 有效性、影响与 ROI 的实时可见性，并与做事开发者的**定性信号**配对。

- > [!tip] ATLASSIAN APPROACH（Atlassian 自身做法）
  > Atlassian 用 **DX（getdx.com）** 度量并报告 AI 对 SDLC 与整体生产力的影响。DX 把来自 **Jira、Cursor、Claude Code** 的定量数据与**定性开发者反馈**结合；分析并对标该数据集帮助设定目标、引导投资、确保组织卓越。

> [!warning] 具体度量指标未给出
> 原文强调"度量 AI 有效性/影响/ROI"，但**未给出具体指标名称、公式或阈值**（如采用率、PR 周期、失败率等未在可见正文列出）。此处如实说明，未编造指标。

---

## 04 Workflow shifts（印刷 p9–p13，PDF p10–p14）

> [!abstract] 本阶段定位
> 逐一重构规划、设计、开发、评审、维护五个阶段。每个阶段按固定套路讲：**THE FRICTION（旧摩擦）→ THE SHIFT（转变）→ WHAT GOOD LOOKS LIKE（做到什么样算好）**，并穿插 ATLASSIAN APPROACH 与 QUICK WIN。

### 4.1 Planning（规划，印刷 p9–p10）

- **THE FRICTION**：传统 SDLC 中规划依赖人工与委员会驱动的共识。产品经理与分析师花数周起草需求、对齐干系人；由于定义工作的人往往对底层代码库了解不全，规格常遗漏架构约束与技术债，导致实现阶段摩擦与昂贵返工。
- **THE SHIFT**：AI 原生方法用智能体把客户需求与组织上下文**综合成需求与规格**，起草基于对业务和代码库的真实理解；人不再从零写规格，而是**运用判断力：精炼、决策、确保计划在工程开始前扎根现实**。
- > [!info] 建议复习原书图表：印刷 p9–p10 - Planning 阶段 FRICTION/SHIFT 对照框
  > 核心结论：规划阶段的价值从"把规格写出来"转为"把判断用对地方"——AI 负责综合与起草，人负责精炼与决策。

### 4.2 Design（设计，印刷 p10–p11）

> [!warning] 该阶段可见正文有限
> Design 阶段在视觉精读中可辨识到阶段标题与 FRICTION/SHIFT/WHAT GOOD LOOKS LIKE 的结构框，但具体段落文字被图形化排版遮挡较多，未能逐字还原全部论点；此处保留可辨识主题，复习时建议回看原书印刷 p10–p11。

### 4.3 Development（开发，印刷 p11）

- 主体论点延续"开发不再是瓶颈"：AI-native 下开发阶段产能被释放，重点转为如何让产出可被快速验证与集成。

### 4.4 Review（评审，印刷 p12–p13）

- **04 Outreach / REVIEW**：评审成为新的关键环节——当 AI 大量产出代码，人的评审带宽成为约束点。
- > [!note] QUICK WIN（印刷 p12 快速见效框）
  > 原文在 workflow shifts 各阶段穿插 QUICK WIN 建议框（可立即落地的小动作）。视觉精读可辨识到存在该框，但其完整文字未在可辨认范围内逐字给出，此处如实标注，未编造具体建议内容。

> [!info] 建议复习原书图表：印刷 p12 - QUICK WIN 建议框
> 核心结论：转型不必等平台全部就绪，各阶段都有可先行的"快速见效"动作；具体条目回看原书。

### 4.5 Maintenance（维护，印刷 p13）

- 维护阶段关注 AI 辅助下的系统理解、onboarding、重构与更新——与库内《The AI-Enabled SDLC》第 8–9 章（AI onboarding/explanations、augment/refactor/update）主题呼应。

---

## 05 Navigating change（印刷 p14，PDF p15）

> [!abstract] 本阶段定位
> 组织转型的最大障碍往往不是工具而是人。本阶段给出管理变革的若干动作（the moves）。

- 核心议题：采用 AI 会改变角色与工作方式，领导者需要主动管理这一变化而非任其自然发生。
- 原文列出若干 "move"（举措），包括让团队参与、明确期望、建立信任与心理安全等方向性建议。

> [!warning] 具体举措文字未逐字还原
> "Navigating change" 阶段的具体举措列表在视觉精读中可辨识到标题与列表结构，但逐条文字因图形化排版未能完整辨认；此处保留主题方向，未编造具体条目。复习时建议回看原书印刷 p14。

---

## About Atlassian（印刷 p15，PDF p16）

- Atlassian 是团队协作软件的产品公司，使命是"释放每个团队的潜力"（unleash the potential of every team）。旗下含 Jira、Confluence、Bitbucket、Trello、Loom 等产品。
- 该 playbook 是其面向工程领导者、关于 AI 原生 SDLC 转型的经验与最佳实践输出。

---

> [!tip] 本篇复习建议
> 1. 记住立论基石：**开发不再是瓶颈，验证/集成/行动才是**——这是理解全部阶段重构的钥匙。
> 2. 记住两类平台投资：**Context Graph（懂上下文的队友）+ Measurement（可观测可管理）**。
> 3. 记住五阶段重构套路：**FRICTION → SHIFT → WHAT GOOD LOOKS LIKE**。
> 4. 本篇为图片版手册，细节有限；深度机制请配合库内《The AI-Native SDLC Playbook》《The AI-Enabled SDLC》《The New SDLC with Vibe Coding》三篇一起复习。

---

#### 复习检查清单

- [ ] 1. 作者说"mismatch is structural, not technical"指什么？为什么局部加 AI 工具无法解决？
- [ ] 2. "Dev isn't the bottleneck anymore"——新的瓶颈是什么？
- [ ] 3. Context Graph 的定义？它要让 AI 成为什么样的角色？
- [ ] 4. Context Graph 需要连通哪些数据（至少列 5 类）？通过什么层访问？
- [ ] 5. 图 2（Teamwork Graph）中 Code 节点连出哪些语义问题与实体？核心结论是什么？
- [ ] 6. Atlassian 用什么工具度量 AI 对 SDLC 的影响？结合了哪两类数据？
- [ ] 7. 度量部分提到了哪些工具来源（Jira/Cursor/Claude Code）？原文是否给出具体指标公式？
- [ ] 8. 传统 vs AI-native SDLC 对照表覆盖哪五个阶段？
- [ ] 9. Planning 阶段：旧摩擦是什么？AI-native 下人从"写规格"转为做什么？
- [ ] 10. Workflow shifts 每阶段通用的三段式套路是什么？
- [ ] 11. Review 阶段为什么成为新的关键环节？
- [ ] 12. "Navigating change"阶段的核心议题是什么？
- [ ] 13. 本篇原文印刷页码与 PDF 物理页的换算关系是什么？

---

## 相关笔记

- [[The AI-Native SDLC Playbook]]
- [[The AI-Enabled SDLC]]
- [[The New SDLC with Vibe Coding]]
- [[上下文工程]]
- [[Context Graph]]
- [[AI 原生 SDLC]]
- [[DX 度量]]
- [[组织转型]]
