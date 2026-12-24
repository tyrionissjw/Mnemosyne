---
title: "Claude Code 企业级全链路开发实战"
source: "01｜你是架构师，Claude Code 是你的工程团队-Claude Code 企业级全链路开发实战-极客时间.pdf; 02｜规范驱动开发（SDD）：让 AI 永远在轨道上-Claude Code 企业级全链路开发实战-极客时间.pdf; 03｜产品定义：动第一行代码之前你该想清楚什么-Claude Code 企业级全链路开发实战-极客时间.pdf; 05｜架构设计（下）：部署架构、性能预判与数据设计-Claude Code 企业级全链路开发实战-极客时间.pdf; 06｜Claude Code 实战必备：CLAUDE.md、Skills 与工程规范-Claude Code 企业级全链路开发实战-极客时间.pdf; 07｜实操课：顶层设计全流程演示-Claude Code 企业级全链路开发实战-极客时间.pdf; 08｜工程初始化（上）：后端骨架与公共基础设施-Claude Code 企业级全链路开发实战-极客时间.pdf; 09｜工程初始化（下）：前端工程与一键启动-Claude Code 企业级全链路开发实战-极客时间.pdf; 10｜基础组件（上）：后端业务基础设施-Claude Code 企业级全链路开发实战-极客时间.pdf; 11｜基础组件（下）：前端 UI 设计与前端基础组件-Claude Code 企业级全链路开发实战-极客时间.pdf; 12｜实操课：工程搭建全流程演示-Claude Code 企业级全链路开发实战-极客时间.pdf; 13｜模型提供商管理：第一个完整功能的交付闭环-Claude Code 企业级全链路开发实战-极客时间.pdf; 14｜把经验变成 Skill：让 Claude Code 自动按流程走-Claude Code 企业级全链路开发实战-极客时间.pdf; 15｜Agent 创建与配置：复杂业务逻辑的拆解策略-Claude Code 企业级全链路开发实战-极客时间.pdf; 16｜对话引擎（上）：理解对话链路与流式技术选型-Claude Code 企业级全链路开发实战-极客时间.pdf; 17｜对话引擎（下）：让智能客服真正开口说话-Claude Code 企业级全链路开发实战-极客时间.pdf; 18｜复杂前端交互：让 Claude Code 帮你搞定流式聊天界面-Claude Code 企业级全链路开发实战-极客时间.pdf; 19｜实操课：核心功能基础篇全流程演示-Claude Code 企业级全链路开发实战-极客时间.pdf; 20｜RAG 知识库（上）：用 Claude Code 快速搞懂 RAG 和向量数据库-Claude Code 企业级全链路开发实战-极客时间.pdf; 21｜RAG 知识库（下）：给客服一本手册，对话功能集成 RAG-Claude Code 企业级全链路开发实战-极客时间.pdf; 22｜工作流编排（上）：搞懂工作流，把它存起来-Claude Code 企业级全链路开发实战-极客时间.pdf; 23｜工作流编排（下）：实现执行引擎，让工作流跑起来-Claude Code 企业级全链路开发实战-极客时间.pdf; 24｜MCP 工具接入（上）：搞懂协议，把 Client 跑通-Claude Code 企业级全链路开发实战-极客时间.pdf; 25｜MCP 工具接入（下）：自建 MCP Server，让 Agent 能做真正的事-Claude Code 企业级全链路开发实战-极客时间.pdf; 26｜实操课：核心功能高级篇全流程演示-Claude Code 企业级全链路开发实战-极客时间.pdf; 27｜AI 写代码，保证质量不靠运气，靠体系-Claude Code 企业级全链路开发实战-极客时间.pdf; 28｜容器化与部署：从本地到可交付-Claude Code 企业级全链路开发实战-极客时间.pdf; 29｜可观测性与排错：生产级系统的最后拼图-Claude Code 企业级全链路开发实战-极客时间.pdf; 30｜实操课：测试部署全流程演示-Claude Code 企业级全链路开发实战-极客时间.pdf"
author: "Robert（极客时间）"
tags:
  - AI
  - Claude Code
  - AI编程
  - 企业级开发
  - 复习笔记
date: 2026-09-21
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 310107
---

# Claude Code 企业级全链路开发实战

> [!abstract] 课程主线
> 极客时间《Claude Code 企业级全链路开发实战》（作者 Robert）以「**用 Claude Code 从零构建一个名为 Hify 的 AI Agent 开发平台**」为贯穿全程的项目，讲授企业级全链路开发方法。
> 核心认知：**你是架构师，Claude Code 是你的工程团队**——你做决策、它做执行，瓶颈不在 AI 而在你的思考质量。
> 贯穿全程的方法论：**SDD（规范驱动开发，Spec-Driven Development）**，通过 [[CLAUDE.md]] / [[AGENTS.md]] / [[Skills|Skill]] / [[Subagent|SubAgent]] / **MCP Server** / CI-CD 把"轨道"固定下来，让 AI 永远在规范内产出。
> 课程主线分五大阶段：认知篇（01-03）→ 顶层设计篇（05-07）→ 工程初始化与基础组件（08-13）→ 核心功能（14-26：Skill/Agent/对话引擎/RAG/工作流/MCP）→ 质量与交付（27-30：测试/容器化/可观测性/部署）。

## 全课章节概览

| 讲 | 标题 | 阶段 | 核心产出 |
|---|---|---|---|
| 01 | 你是架构师，Claude Code 是你的工程团队 | 认知 | 三层分工框架 + 三步检查法 |
| 02 | 规范驱动开发（SDD）：让 AI 永远在轨道上 | 认知 | SDD 理念、规范分层 |
| 03 | 产品定义：动第一行代码之前你该想清楚什么 | 认知 | 产品定义模板、PRD |
| 05 | 架构设计（下）：部署架构、性能预判与数据设计 | 顶层设计 | 部署拓扑、性能预判、数据模型 |
| 06 | Claude Code 实战必备：CLAUDE.md、Skills 与工程规范 | 顶层设计 | CLAUDE.md 编写、Skill 与规范 |
| 07 | 实操课：顶层设计全流程演示 | 顶层设计 | 顶层设计实操录屏要点 |
| 08 | 工程初始化（上）：后端骨架与公共基础设施 | 工程初始化 | 后端骨架、公共 Infra |
| 09 | 工程初始化（下）：前端工程与一键启动 | 工程初始化 | 前端工程、一键启动 |
| 10 | 基础组件（上）：后端业务基础设施 | 基础组件 | 后端基础设施组件 |
| 11 | 基础组件（下）：前端 UI 设计与前端基础组件 | 基础组件 | 前端 UI 组件 |
| 12 | 实操课：工程搭建全流程演示 | 基础组件 | 工程搭建实操要点 |
| 13 | 模型提供商管理：第一个完整功能的交付闭环 | 核心功能 | 模型 Provider CRUD 闭环 |
| 14 | 把经验变成 Skill：让 Claude Code 自动按流程走 | 核心功能 | 编写 Skill 固化流程 |
| 15 | Agent 创建与配置：复杂业务逻辑的拆解策略 | 核心功能 | SubAgent 拆分策略 |
| 16 | 对话引擎（上）：理解对话链路与流式技术选型 | 核心功能 | 对话链路、SSE 选型 |
| 17 | 对话引擎（下）：让智能客服真正开口说话 | 核心功能 | 流式对话实现 |
| 18 | 复杂前端交互：让 Claude Code 帮你搞定流式聊天界面 | 核心功能 | 流式聊天前端 |
| 19 | 实操课：核心功能基础篇全流程演示 | 核心功能 | 基础功能实操要点 |
| 20 | RAG 知识库（上）：用 Claude Code 快速搞懂 RAG 和向量数据库 | 核心功能 | RAG 原理、向量库 |
| 21 | RAG 知识库（下）：给客服一本手册，对话功能集成 RAG | 核心功能 | RAG 与对话集成 |
| 22 | 工作流编排（上）：搞懂工作流，把它存起来 | 核心功能 | 工作流建模与存储 |
| 23 | 工作流编排（下）：实现执行引擎，让工作流跑起来 | 核心功能 | 工作流执行引擎 |
| 24 | MCP 工具接入（上）：搞懂协议，把 Client 跑通 | 核心功能 | MCP 协议、Client |
| 25 | MCP 工具接入（下）：自建 MCP Server，让 Agent 能做真正的事 | 核心功能 | 自建 MCP Server |
| 26 | 实操课：核心功能高级篇全流程演示 | 核心功能 | 高级功能实操要点 |
| 27 | AI 写代码，保证质量不靠运气，靠体系 | 质量交付 | 测试体系、质量门禁 |
| 28 | 容器化与部署：从本地到可交付 | 质量交付 | Dockerfile、CI-CD 部署 |
| 29 | 可观测性与排错：生产级系统的最后拼图 | 质量交付 | 日志/Metrics/Tracing |
| 30 | 实操课：测试部署全流程演示 | 质量交付 | 测试与部署实操要点 |

> [!note] 说明
> 课程原连载含第 04 讲（架构设计上）与第 31 讲（老项目改造），本合并组语料未提供这两讲，故未覆盖。贯穿项目名为 **Hify**（AI Agent 开发平台）。

## 01｜你是架构师，Claude Code 是你的工程团队

> [!abstract] 本讲主线
> 建立核心认知：**你是架构师，Claude Code 是你的工程团队**。你的重心从"写代码"变成"做决策"；给出两个可落手的工具——「三层分工法」与「三步检查法」。

### 1. 为什么同样的工具，不同人用差那么多

> [!note] 关键结论：输入质量 → 输出质量是**阶梯式**而非线性的
> 当你的描述模糊时，AI 需要"猜"架构、设计意图、质量标准，每猜一个就可能错，错误还会叠加；当上下文足够清晰时它不用猜，输出会有**质的跳变**（描述从 60 分提到 80 分，输出可能从 40 直接跳到 85）。
> 作者亲历：第一天直接让 Claude Code 设计架构，拿到过度设计的微服务方案；花一晚写清产品边界/架构约束/技术规范喂成 [[CLAUDE.md]]，第二天输出质量完全不同。
> **瓶颈不在 AI 的能力，在你的思考质量。**

### 2. 你做决策，它做执行

> [!tip] 角色定位
> 架构师每天做的事：定方向（做什么/不做什么）、做取舍（矛盾选 A 还是 B）、立标准（代码/接口/错误处理规范）、验收成果。Claude Code 下达的每条指令＝架构师给团队派任务。

同一个需求，两种指令差距巨大（以 Hify「模型提供商管理」为例）：

| 维度 | 第一种方式（模糊） | 第二种方式（规范驱动） |
|---|---|---|
| 指令 | "帮我用 Spring Boot 实现一个模型提供商管理的 CRUD 接口" | "按照 CLAUDE.md 中的接口规范，实现模型提供商的 CRUD 接口，使用 MyBatis-Plus，错误码按规范定义，连通性测试的异常区分网络超时（2001）、认证失败（2002）、模型不存在（2003）三种情况。不需要工厂模式，用最简单的方式实现。" |
| 输出 | 缺规范、缺错误码 | 结构完整，有错误码、依赖管理、连通性测试，是成熟项目该有的样子 |

> [!warning] 反直觉点
> "你是不是不用懂技术了？"——**恰恰相反**。技术判断力是你当好架构师的前提：看不懂它写的代码就没法判断对不对；不了解细节就没法给出精确任务描述。**任何一行代码你都要能说清楚它在干什么，说不清就不能用。**

#### 2.1 三层分工法（可直接拿来用）

| 层 | 谁做 | 内容 | Hify 举例 |
|---|---|---|---|
| 第一层 | **必须你做** | 产品边界、架构决策、技术取舍、跨模块一致性 | 做不做 RAG？微服务还是模块化单体？线程池参数设多少？Claude Code 可给方案对比，但拍板必须是你 |
| 第二层 | **AI 做你验收** | 业务代码、接口、前端页面、测试用例、文档（工作量大头） | 硬标准：每行代码你都要能说清在干嘛 |
| 第三层 | **AI 全权处理** | 格式化、样板代码、简单重构、启动脚本、Makefile | 扫一眼没问题就行 |

> [!note] 边界是动态的
> 应用层项目（如 Hify）第二层比例大，AI 可写更多代码；基础设施项目（分布式/存储引擎）第一层比例大，核心代码最好自己写。**关键是你始终清楚哪些不能放手。**
> 没想清楚时也可先让 Claude Code 帮你梳理思路、它帮你想你来判断取舍（见后续"产品定义"讲）。

### 3. 怎么检查它给你的东西：三步检查法

以"删除模型提供商"为例，指令：`实现删除模型提供商的接口，路径 DELETE /api/v1/providers/{id}，删除前检查是否有 Agent 正在使用该提供商，如果有则拒绝删除。` 核心思路三步：查存在 → 查引用 → 删除，`BizException` 由 `GlobalExceptionHandler` 统一拦截返回错误码。

| 步 | 名称 | 查什么 | 本例发现 |
|---|---|---|---|
| 第一步 | **查意图** | 它做的是不是你让它做的 | 功能实现了，但自作主张加了软删除（标记 deleted=true）+ 操作日志——你没要求，范围被扩大 |
| 第二步 | **查质量** | 风格/规范/一致性 | 检查关联方法叫 `checkProviderUsage`，但项目约定是 `validateXxxBeforeDelete`；其他接口返回 `Result<Void>`，它直接返回 `ResponseEntity`——功能没问题但风格不统一 |
| 第三步 | **查边界** | 错误处理/异常/风险 | 没处理并发（检查通过→删除前新 Agent 绑定）；ID 不存在抛 500 而非 404 |

> [!warning] 顺序不能反
> 先查意图 → 再查质量 → 最后查边界。**意图错了后面两步白查。** 边界细节排查可让 Claude Code 自己再查一遍（它做细节很稳，不因疲劳漏掉）。
> **信任陷阱**：连续几次输出都没问题时人会放松警惕（认知规律，非意志力可对抗）→ 靠机制：关键模块强制跑测试再接收，别光靠肉眼。

### 4. 总结与思考题

> [!note] 本讲交付
> - 认知框架：你是架构师，Claude Code 是工程团队，重心从写代码变做决策。
> - 工具一：三层分工——每次派任务前先想一秒任务在哪层。
> - 工具二：三步检查法——意图→质量→边界，顺序不能反。

> [!question] 自测
> 回想你现在的 AI 编码方式：三层分工里有没有本该你拍板的事（技术选型、架构决策）不知不觉交给了 AI？是"自己想清楚再让 AI 执行"，还是直接问 AI"你觉得该怎么做"照着做？

## 02｜规范驱动开发（SDD）：让 AI 永远在轨道上

> [!abstract] 本讲主线
> 贯穿全课的核心方法论：**SDD（Spec-Driven Development，规范驱动开发）= 先定规范，再让 AI 按规范执行，而不是直接让它写代码**。它是贯穿项目生命周期的方法论，而非一次性 Prompt 技巧。四步闭环：定规范 → AI 执行 → 人验证 → 迭代规范。

### 1. 规范不是一次性指令，是一套体系

> [!note] 关键结论：Claude Code 没有长期记忆
> 单次指令的清晰度只解决"单次输出"质量。Claude Code 每次新对话都是从零开始，**上一轮的规范它这轮根本没看到**（不是"忘了"，是"没看到"）。
> Hify 真实反例：Provider 模块指令写得很细（实体不加前缀、返回 `Result<T>`、错误码按模块分段、不要设计模式），输出干净；两天后做 Agent 模块只说"实现 Agent 的 CRUD"，结果实体叫 `AgentConfig`、返回 `ResponseEntity`、错误码撞号、还加了 Builder 模式。
> **要保证几十上百次 AI 输出的一致性，需要的是一套写下来、每次自动加载的规范体系，而不是一条好指令。**

### 2. SDD 四步闭环

```mermaid
flowchart LR
    A[定规范] --> B[AI 按规范执行]
    B --> C[人验证输出]
    C --> D[迭代规范]
    D --> A
```

#### 2.1 第一步：定规范（覆盖最易跑偏的 4 块）

放在项目根目录的 [[CLAUDE.md]] 里，Claude Code 每次启动新对话**自动读取**，不用手动喂。第一版粗一点没关系，覆盖它最易跑偏的 4 块即可（"一页纸"，有和没有之间是完成与完美的差距）：

```markdown
# 命名规范
实体类大驼峰，不加前缀后缀。例如 Provider、Agent、ChatMessage。
字段小驼峰。例如 apiKey、baseUrl、modelName。
接口路径：/api/v1/{资源复数名}。

# 接口规范
所有接口统一返回 Result<T>：{ code, message, data }
列表字段空时返回空数组 []，不返回 null。
分页参数：page（从 1 开始）、pageSize（默认 20）。

# 错误码
四位数字，按模块分段：
1000-1999 通用 | 2000-2999 Provider | 3000-3999 Agent
4000-4999 Chat | 5000-5999 MCP

# 设计原则
不引入不必要的设计模式，除非明确要求。
不做过度抽象，一层能解决的不要拆成两层。
不引入技术栈以外的依赖，需要时先确认。
```

> [!tip] 规范从哪来
> 你已有经验能写大部分，但可先让 Claude Code 帮你梳理"这个项目需要定哪些规范"，它帮你想、你判断取舍（协作模式在第 09 讲展开）。

#### 2.2 第二步：AI 按规范执行

下达任务时**明确引用规范**：不说"帮我做个 Agent CRUD"，而说"**按照 CLAUDE.md 中的规范，实现 Agent 的 CRUD 接口**"。重点不在"按照规范"四字，而在提醒它去关注那份规范而非按自己"经验"来。

> [!note] 效果对比（同一 AI）
> 有规范：实体叫 `Agent`（不加后缀）、返回 `Result<T>`、错误码从 3000 开始（按模块分段）、无 Builder 模式。无规范：两种风格并存、前端要适配两套、错误码撞号。

#### 2.3 第三步：人验证输出

用第 01 讲的**三步检查法**（意图→质量→边界）核查是否符合规范。有了规范后 review 效率大幅提升——从"漫无目的看代码"变成"**对着清单打勾**"：命名按规范了？返回格式统一？有没有引入我明确说"不要"的设计模式？错误码在模块分段内？

> [!note] 规范把 review 从主观判断变成客观核查，标准已定好，不必每次重新思考"这里该怎么写"。

#### 2.4 第四步：迭代规范（Hify 真实案例）

**最关键也最易被忽略**：验证时发现规范没覆盖的缺口，每次都补上——跑偏一次补一条，以后同问题不再出现。Hify 的规范全部在开发中一条条补出来：

| 周次/阶段 | AI 跑偏现象 | 补的规范 |
|---|---|---|
| 第一周 | 空列表返回 `null`，前端白屏（期望 `[]`） | 列表空时返回空数组 `[]`；字符串空时返回 `""`，不返回 `null` |
| 第二周 | 改 Provider 接口签名，前端调用全报错 | 修改已有代码前先理解设计意图；不破坏已有接口契约 |
| 第三周 | 对话引擎业务逻辑写进 Controller（事务/校验/外部调用全塞一个方法） | `Controller` 只做参数校验和调用 Service，不写业务逻辑；跨模块走 Service 接口，不直接引用其他模块 Mapper |
| 做前端 | 引入非技术栈的 UI 库（多一个依赖） | 不引入技术栈以外的依赖，需要时先问我 |

> [!warning] 注意
> "文件编码用 UTF-8"它基本不会错，不值得占篇幅；"Controller 不写业务逻辑"它常犯，必须写。**注意力放在它真正容易犯错的地方**——AI 反复跑偏的写细，不跑偏的不写。

### 3. 什么样的规范才有用：三条判断标准

| 标准 | 没用的写法 | 有用的写法 |
|---|---|---|
| **具体，不模糊** | "代码要简洁" / "接口要规范" | "不引入不必要的设计模式（工厂、策略、观察者等），除非明确要求" / "所有接口统一返回 `Result<T>`，格式 `{code,message,data}`，错误码四位按模块分段" |
| **有优先级，不贪多** | 堆满所有规则（稀释重要项） | AI 反复跑偏处写细，不跑偏处不写；Hify 的 CLAUDE.md 最终两三页，每条都因跑偏过才补 |
| **带原因，不只是规则** | "不要全量删除再全量插入"（它照犯） | 加原因："全量删除再插入会导致并发场景 Agent 瞬间失去所有工具关联，正在读取的对话会拿到空列表" → 它改用差异比对 |

> [!note] 判断标准：Claude Code 看到规范后是否还要"猜"你的意思？还要猜就不够具体。涉及工程权衡的规范带原因，遵循度明显更高（它会跟你讨论，可能你想的不对）；纯约定（如"实体不加前缀"）照做即可，不必解释。

> [!question] 自测
> "实体类不加前缀后缀"要不要写原因？"不破坏已有接口契约"要不要写原因？为什么两类规范待遇不同？

### 4. 规范的分层（全局 / 模块 / 任务）

| 层 | 存放位置 | 内容 | 变更频率 |
|---|---|---|---|
| **全局规范** | `CLAUDE.md`（项目根） | 命名规则、接口格式、错误码体系、设计原则、行为约束——地基，初期定好很少改 | 低 |
| **模块规范** | 模块目录 / 开发前指令 | Provider 接口契约、对话模块数据流、工作流节点类型规范 | 中 |
| **任务规范** | 临时，不落文档 | "这次不需要分页""异常区分三种""用差异比对不要全量替换" | 高 |

> [!warning] 优先级从上到下
> 任务规范可覆盖模块规范（这次不需要分页），**但不能违反全局规范**（所有接口统一返回 `Result<T>`）。三层叠加＝ Claude Code 每次干活看到的完整约束。

### 5. 工具推荐与总结

> [!info] 作者推荐的 SDD 工具（留言区）
> 1. **GitHub Spec Kit**：开源工具包，最易上手；2. **AWS Kiro**：专用 IDE，最重（最完整）；3. **Tessl Framework**：最激进（spec-as-source）。作者本人少用此类工具，倾向"一小部分一小部分合作、立住规范"；从 0 到 1 写完整功能时 SpecKit 合适，中间介入写则太重。
> **模型选型**：大型老项目务必选强模型——Claude 4.6 家族：`claude-opus-4-6`（最强、慢）、`claude-sonnet-4-6`（均衡、作者日常用）、`claude-haiku-4-5`（最轻快、高频简单任务）。`CLAUDE.md` 大小无硬限制，后期会拆分。

> [!note] 记住三件事
> 1. 规范不需一次写完，第一版覆盖最易跑偏的 4 处（命名/返回格式/错误码/设计原则），后期迭代补全。
> 2. AI 跑偏别只改代码，想规范是否该补一条——跑偏一次补一条，同样问题不再出现第二次。
> 3. 规范要具体到 AI 不需"猜"。

> [!question] 思考题
> 想一个你用 AI 写代码反复遇到的问题（命名不对/错误处理不统一/过度设计），为它写一条满足三标准的规范：具体不模糊、有优先级、带原因（若需）。

## 03｜产品定义：动第一行代码之前你该想清楚什么

> [!abstract] 本讲主线
> 动代码前的第一件事是**想清楚做什么**。全程让 Claude Code 协助但**不替你决策**：调研标杆 → 功能取舍（三问裁剪法）→ 技术选型 → 运维预期 → 落成文字写进 [[CLAUDE.md]]。Hify 定位＝可本地部署的简版 Dify，面向团队内部 20-50 人。

### 1. 先搞清楚业界标杆在做什么

> [!note] 方法：让 Claude Code 梳理标杆功能全景（须人工验证）
> 指令：`帮我梳理 Dify（https://dify.ai）这个产品的核心功能模块，按类别分组，每个模块用一两句话说明它做什么。`
> **AI 给的信息不能直接信**——作者拿清单和 Dify 官方文档、GitHub README 对了一遍，修正过时描述、补上遗漏的 MCP 协议支持。
> Dify 八大功能模块：**模型管理 / 应用创建 / 工作流编排（可视化拖拽）/ RAG 知识库 / 工具集成（含 MCP）/ 对话与调试 / 发布与 API / 运营功能（多租户、计费、成员管理）**。

### 2. 从 Dify 到 Hify：功能取舍（三问裁剪法）

让 Claude Code 初筛（`基于 Dify 做简化版 Hify，约束：一人开发、团队内部 20-50 人、本地部署，判断哪些必须做/可砍，给理由`），它给出**三档**（必须做 / 降级简化 / 砍掉）而非二分法。最终取舍你来拍板：

| 问 | 回答 | 结论 |
|---|---|---|
| **第一问：没有它产品还成立吗？**（区分核心/边缘） | 模型管理、Agent 配置、对话引擎、工具集成、管理控制台——砍任一都不成立；知识库+RAG、工作流砍了能用但价值大减；可视化拖拽/多租户/插件市场/计费砍了不影响核心 | 核心 5 个必做；知识库、工作流**降级做** |
| **第二问：做到什么程度够用？**（核心不做满） | 模型管理只 CRUD+连通性；Agent 只选模型/绑工具/设提示词；对话只流式+多轮；知识库只 TXT+固定分块；工作流只 JSON 配置；控制台能用就行 | 每个核心功能都"不做满" |
| **第三问：能不能一句话说清楚？** | Hify＝可本地部署的 AI Agent 开发平台，支持多模型管理、Agent 配置、知识库 RAG、简版工作流、对话交互和 MCP 工具接入，面向团队内部小规模使用 | 一句话能讲清＝边界清楚 |

> [!note] 两个关键取舍决策（你拍板）
> - **RAG 保留但降级**：作者原想砍（链路太长），Claude Code 指出"接入私有文档是团队用 Hify 而非直接用 ChatGPT 的主要理由"→ 采纳；一期只 TXT + 固定长度分块。
> - **工作流不做可视化拖拽**：只 JSON 配置线性流程+条件分支，覆盖"问题分类→走不同路径"。
> - **否决两级权限**（管理员/普通用户）：50 人内部互相认识，系统外约定即可，不值得每个功能多一层权限逻辑。

### 3. 技术选型：匹配定位，不追新

让 Claude Code 做四维度对比（开发效率/生态成熟度/AI 领域 SDK 支持/运维复杂度）：`Spring Boot+Vue` vs `Go+React` vs `Python FastAPI+React`。

| 方案 | 结论 |
|---|---|
| Python FastAPI + React | AI 生态碾压（LangChain/LlamaIndex/向量库客户端原生）；但工程化（异常体系、事务）需自搭 |
| Spring Boot + Vue（**选定**） | AI 生态有劣势但工程化成熟；**一个人一套技术栈不分裂** |
| Go + React | 中间档 |

> [!warning] 否决"折中方案"
> Claude Code 建议 FastAPI 做 AI 重逻辑（RAG/向量化）抽成 Python 小服务。作者否决：一人维护两套栈（Java+Python）两服务间通信/部署/调试复杂度翻倍。**技术选型不是选最好的，是选最匹配当前约束的。**

最终技术栈（写进 CLAUDE.md）：

```markdown
后端：Spring Boot 3.x + MyBatis-Plus + MySQL 8.x + Redis 7.x
前端：Vue 3 + TypeScript + Vite + Element Plus
容器化：Docker + Docker Compose
向量库：pgvector（建在 PostgreSQL 上）
```

> [!note] 语言可替换
> 作者明确：思路与提示词主体一致，可用 Python+FastAPI 代替 Spring Boot（只调提示词内容）；Codex 也可替代 Claude Code。本课程教方法论，工具/语言不成为瓶颈。

### 4. 提前想清楚怎么跑（运维预期）

让 Claude Code 查漏补缺：`Docker Compose 本地部署，目标 20-50 人同时在线，压力在对话接口（流式 SSE），估算 QPS、建议缓存策略、列运维事项`。关键结论：

| 维度 | 结论 |
|---|---|
| **QPS** | 50 人在线×活跃 60%×每人每分钟 2 条×RAG 放大 3 倍 ≈ **3-5 QPS**。瓶颈是 LLM 响应延迟（3-30s/次）的长连接，不是并发 |
| **SSE 长连接坑** | 50 并发 SSE 各持续 10-30s → 50 线程长期占用；用 `SseEmitter` 别阻塞线程；设 **60s 超时**防僵尸连接；**Nginx `proxy_buffering off`**（否则流式攒批，用户看不到打字机效果，要等 LLM 全输出才一次性吐出） |
| **缓存** | 模型/Agent 配置变更极低频 → Redis 缓存；**LLM 响应不缓存**（同问题不同时间答案可能不同）；对话历史直接读 DB（量小收益不大） |
| **持久化** | MySQL 数据目录、向量库目录、上传文档**必须挂 volume**，容器内不存任何数据 |
| **部署** | Docker Compose 一键启动；**JVM `-Xmx512m`** 防 OOM Kill |
| **监控/扩容** | 起步 Actuator+日志，后期 Prometheus+Grafana；一期单机，模块化设计留拆分口子 |

> [!warning] 运维预期反向影响架构
> "瓶颈在长连接不在并发"→ 第 04 讲 LLM 调用用**独立线程池隔离**；"一期单机"→ 不做微服务。运维预期从一开始就在影响每个设计决策。

### 5. 写进 CLAUDE.md（项目概述）

让 Claude Code 生成初稿，检查修改后定稿（CLAUDE.md 是活的，随理解加深更新，与 SDD 闭环同理）：

```markdown
## 项目概述
Hify 是一个简版的 AI Agent 开发平台（参考 Dify），可本地部署，
面向团队内部小规模使用（20-50 人同时在线）。

### 做什么
- 多模型提供商管理（OpenAI、Claude、Gemini、Ollama）
- Agent 创建与配置（选模型、绑工具、设系统提示词）
- 对话引擎（流式响应、多轮对话、上下文管理）
- 知识库 + RAG（一期只支持 TXT 文档，固定长度分块）
- 简版工作流（JSON 配置，线性 + 条件分支，不做可视化拖拽）
- MCP 工具接入（Agent 可通过 MCP 协议调用外部工具）
- 管理控制台（模型管理、Agent 配置、对话界面）

### 不做什么
- 不做可视化工作流拖拽编排
- 不做多租户 / 权限体系
- 不做插件市场、计费系统
- 不做文本生成应用、WebApp 发布、嵌入组件
- 不做标注与微调

### 技术栈
后端：Spring Boot 3.x + MyBatis-Plus + MySQL 8.x + Redis 7.x
前端：Vue 3 + TypeScript + Vite + Element Plus
容器化：Docker + Docker Compose

### 部署与运维预期
- Docker Compose 本地一键部署，JVM 内存设上限（-Xmx512m）
- 目标：20-50 人同时在线，峰值 3-5 QPS，瓶颈在 LLM 长连接
- 缓存：Redis Cache-Aside（配置信息 + 会话上下文）
- 监控：起步 Actuator + 日志，后期 Prometheus + Grafana
```

> [!note] 五步流程（通用，Hify 定义不可替代但思路通用）
> 调研标杆（Claude Code 梳理 Dify 全景）→ 功能取舍（三问裁剪法，Claude Code 初筛你拍板）→ 技术选型（Claude Code 对比，你按约束选）→ 运维预期（Claude Code 查漏补缺）→ 落成文字（写进 CLAUDE.md）。**全程 Claude Code 协助，但没一步它替你决策。**

> [!question] 思考题
> 用"五步"走一遍你工作中真正需要的系统，尤其第二步三问裁剪法，花 10 分钟列"做什么/不做什么"清单——很多"肯定要做"的功能用第一问就能砍掉。

## 05｜架构设计（下）：部署架构、性能预判与数据设计

> [!abstract] 本讲主线
> 系统层面架构：当前部署架构（模块化单体 + 三有状态服务）、性能瓶颈预判（一期只防 LLM 长连接）、分阶段扩展路线图、核心数据模型（约 16 张表）与数据库性能规范。所有决策写进 [[CLAUDE.md]]。
> ⚠️ 本讲反复引用「第 04 讲（架构设计上：模块划分、代码组织、跨模块走 Service 接口、LLM 独立线程池）」，该讲不在本合并组语料内，相关内容以"第 04 讲已定"形式出现。

### 1. 当前部署架构（50 人规模）

让 Claude Code 梳理：`模块化单体，Spring Boot+Vue+MySQL+Redis+pgvector，目标50人内部使用，生产用 Docker+K8s，设计部署架构、请求流转、组件职责`。结论＝标准单体 + 三个有状态服务：

```mermaid
flowchart LR
    U[用户] --> N[Nginx 静态+反向代理]
    N -->|静态资源| S[静态文件]
    N -->|API| B[Spring Boot]
    B --> MySQL[(MySQL 8.x 业务)]
    B --> Redis[(Redis 7.x 缓存/会话)]
    B --> PGV[(PostgreSQL+pgvector 向量)]
    B --> LLM[外部 LLM API]
```

| 组件 | 职责 |
|---|---|
| Nginx | 托管前端静态文件 + API 反向代理（`proxy_buffering off`） |
| Spring Boot | 业务编排（K8s 一期单副本） |
| MySQL / Redis / pgvector | 外部服务，三个有状态服务 |

> [!note] 单体 vs K8s 不冲突
> 作者澄清（留言区）：单体服务对应的是"没拆那么多微服务"，与 K8s 部署壳不冲突；**本地/开发用 Docker Compose 一键启动，生产用 K8s**；K8s 只作部署壳，不引服务网格/多副本等复杂机制。课程思路最终目标是 K8s 部署，也提供二进制部署。

> [!tip] 当前阶段该做 / 暂时跳过
> Claude Code 划了"现在做"和"以后做"的线：每个"暂时跳过"都有明确理由（一期不需要），等触发条件到（用户量/数据量上来）再逐步加。**无脑让 AI 完全实现一个应用当前还达不到，需你的积累与判断。**

### 2. 性能瓶颈预判

让 Claude Code 按严重程度排序（`分析性能瓶颈，按严重程度，给触发条件和一期是否处理`）。结论：**一期不需处理任何性能瓶颈**，50 人真实压力极小，触发条件都远超规模。唯一提前防范＝外部 LLM API 超时与费用失控（稳定性/成本问题，非性能）。

| 优先级 | 瓶颈 | 触发条件 | 一期处理？ |
|---|---|---|---|
| 1（唯一真实触发） | LLM 调用慢、占线程 | 50 人规模即存在 | **是**：超时+线程隔离+熔断（第 04 讲方案：独立线程池、Resilience4j、超时控制） |
| 2 | 其他（大表/高并发等） | 百万级数据或几百人并发 | 否，标记"已知暂不处理" |

> [!note] 一期只做两件事
> 1. LLM 调用设超时 + 线程隔离 + 熔断（覆盖所有用户）；2. Nginx 开 `gzip`（一行配置，首屏可感知提速）。
> 价值不在解决什么，而在脑子里有一张系统"软肋地图"——出问题不用猜，查表就行。这张表让 Claude Code 基于架构图几分钟就能画。

### 3. 扩展架构：分阶段路线图（50 → 几千人）

> [!warning] 过早优化比瓶颈破坏力更大
> 架构功力在于"现在每个决策都不堵未来的路"。每个阶段有明确触发条件，条件不到就不动。

| 阶段 | 触发条件 | 改什么 | 不改什么 | 难点 |
|---|---|---|---|---|
| **一（50→500）** | `docker stats` CPU/内存持续告警 | Spring Boot 1→2-3 副本；MySQL 读写分离（一主一从）；静态上 CDN | 单体架构、pgvector、Redis 单节点不动 | SSE 连接粘连 → Redis 做会话共享 |
| **二（500→2000）** | LLM 队列堆积、检索 P99>2s | 引入 MQ（RocketMQ/Kafka）做 LLM 异步削峰；pgvector→Qdrant；MySQL 按模块分库 | 单体、Redis 架构不动 | LLM 异步化后前端 SSE 改轮询/WebSocket（breaking change） |
| **三（2000→几千）** | 模块发布互相干扰、单模块资源远超其他 | 按模块拆微服务；API Gateway 替 Nginx；Redis 换集群 | MySQL 主从、Qdrant、K8s 编排不动 | 分布式事务 → Saga/TCC（第 04 讲"跨模块走 Service 接口"发挥作用：拆分只改调用方式，签名不变） |

> [!note] 第 04 讲决策都在留口子
> 模块化单体→微服务拆分成本可控；接口隔离→调用方式平滑切换；会话存 Redis→多副本不改代码。**现在做的每个决策都不堵未来的路。**

### 4. 数据模型概览（约 16 张表，按功能域）

`基于功能范围梳理核心表和关系，只要表名和关系`。定稿关系：

| 功能域 | 表与关系 |
|---|---|
| 模型管理 | `model_provider` → `model`（一对多，一个 OpenAI 下多个模型） |
| 知识库 | `knowledge_base` → `document` → `document_chunk`（一对多链；chunk 是向量化最小单位，存 pgvector） |
| 工具 | `tool` 独立表，存 MCP 工具定义 |
| Agent | `agent` → `model`（多对一）；`agent ↔ knowledge_base`（多对多 via `agent_knowledge_base`）；`agent ↔ tool`（多对多 via `agent_tool`） |
| 工作流 | `workflow` → `workflow_node`（一对多；node 的 LLM 节点关联 `model`） |
| 对话 | `conversation` → `message`（一对多）；conversation 关联 agent 或 workflow；`message → document_chunk` 多对多 via `message_reference` |
| 用户 | `user`、`api_key`（api_key 用于 API 发布调用） |

> [!note] 关键设计决策：`message_reference` 中间表
> 记录"这条 AI 回复引用了知识库哪些片段"。多数人做 RAG 不存此关系（回复完丢检索结果）。存下两个好处：①用户可见"回答依据"增可信度；②后续回溯分析检索质量优化 RAG。一张中间表成本低价值大。
> 作者评价：Claude Code 设计的表结构比他想的更完整更快——**AI 很适合模板化任务**。

### 5. 数据库性能规范（写进 CLAUDE.md，AI 建表/查询自动遵守）

#### 5.1 通用字段约定

```sql
id          BIGINT          NOT NULL AUTO_INCREMENT PRIMARY KEY,
created_at  DATETIME(3)     NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
updated_at  DATETIME(3)     NOT NULL DEFAULT CURRENT_TIMESTAMP(3) ON UPDATE CURRENT_TIMESTAMP,
deleted     TINYINT(1)      NOT NULL DEFAULT 0
```

**硬规矩**：主键自增 `BIGINT`，**禁止 UUID**（索引性能差）；禁止 `NULL`，空值用 `""` 或 `0`；金额/Token 用量用 `BIGINT` 最小精度，不用 `DECIMAL`；枚举用 `VARCHAR(32)`，**不用 MySQL `ENUM`**（加值要改表）。

#### 5.2 索引设计五条（每条带示例）

1. **逻辑删除字段必须进组合索引**（几乎所有查询带 `deleted=0`，不加等于白建）：
   ```sql
   INDEX idx_agent_user (user_id, deleted)   -- ✅ 正确
   INDEX idx_agent_user (user_id)            -- ❌ 不够
   ```
2. **组合索引等值列在前，范围列在后**（MySQL 基本原则，Claude Code 常不遵守）。
3. **多对多关联表两个方向都索引**（`agent_tool` 按 agent_id 和 tool_id 查都高频，只建一个方向另一方向全表扫描）。
4. **唯一约束用 `UNIQUE INDEX`**，不只代码层校验（并发有竞态，DB 约束才是最后防线）。
5. **禁止大文本字段建索引**（`content`/`prompt` 等 TEXT 需全文搜索后续引 ES）。

#### 5.3 大表预判

| 表 | 增长 | 应对 |
|---|---|---|
| `message` | 每次对话 2-N 条，50 人每天几百到上千 | 建 `(conversation_id, created_at)` 时间范围索引，预留按时间归档；一期够用半年 |
| `document_chunk` | 100 篇文档→5000+ 行 | 向量存 pgvector，MySQL 只存元数据 + `vector_id`（指向 pgvector 记录） |
| `provider`/`agent`/`workflow` | 配置数据，增长慢 | 不特别处理 |

#### 5.4 分页与 pgvector 规范

```sql
-- ❌ 禁止 OFFSET 深分页，百万行极慢
SELECT * FROM message ORDER BY id DESC LIMIT 20 OFFSET 100000;
-- ✅ 游标分页
SELECT * FROM message
WHERE conversation_id = ? AND id < #{lastId} AND deleted = 0
ORDER BY id DESC LIMIT 20;
```

```sql
CREATE TABLE vector_chunk (
   id          BIGSERIAL PRIMARY KEY,
   chunk_id    BIGINT       NOT NULL,    -- 对应 MySQL document_chunk.id
   embedding   vector(1536) NOT NULL,
   created_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_embedding_hnsw
ON vector_chunk USING hnsw (embedding vector_cosine_ops)
WITH (m = 16, ef_construction = 64);
```

> [!note] 分页/向量硬规矩
> 分页：一期 OFFSET 够用但先定游标分页；管理后台 OFFSET 限制最大 10000 条；**COUNT 只第一页查，翻页不重复查**（Claude Code 易忽略，对大表影响大）。pgvector：维度固定 **1536**；**必须建 HNSW 索引**（数据量大没索引检索从毫秒变秒级）；**检索必须加 LIMIT**，禁全量排序。

### 6. 写进 CLAUDE.md（部署/缓存/数据库规范）

```markdown
### 部署架构
生产环境：Docker + K8s
- 前端：Nginx 托管静态文件 + API 反向代理（proxy_buffering off）
- 后端：Spring Boot，K8s Deployment（一期单副本）
- 数据库：MySQL 8.x（外部服务）
- 缓存：Redis 7.x（外部服务）
- 向量库：PostgreSQL + pgvector（外部服务）
- 本地开发：java -jar + npm run dev，start.sh 一键启动
### 缓存策略
- Provider/Agent 配置：Redis Cache-Aside，TTL 30min
- 对话上下文：Redis，TTL 2h
- 对话消息、知识库文档：不缓存，走数据库
- LLM 响应：不缓存
### 数据库规范
通用字段：主键 id BIGINT 自增禁 UUID；时间 DATETIME(3)；逻辑删除 deleted TINYINT(1)；禁止 NULL；
枚举 VARCHAR(32) 不用 ENUM
索引规则：命名 idx_{表名}_{字段名}；逻辑删除必须进组合索引；等值列前范围列后；多对多两方向索引；
唯一用 UNIQUE INDEX；禁 TEXT/BLOB 建索引；不建库级外键，应用层维护
分页规则：默认游标分页；OFFSET 限 10000；COUNT 只第一页查
大表预判：message 建 (conversation_id, created_at)；document_chunk 向量存 pgvector
pgvector 规范：向量表建 PostgreSQL，维度 1536；必须 HNSW 索引；检索必须 LIMIT
### 扩展路径
一期单副本 → 多副本+主从（500人）→ MQ异步+Qdrant（2000人）→ 微服务+Redis集群（几千人）
触发条件驱动，条件不到不动。
```

> [!question] 思考题
> 让 Claude Code 分析你当前项目的性能瓶颈：描述部署架构、数据库、缓存、用户量、主要压力，问"瓶颈可能在哪"，看它指出的问题里有没有你没想到的，把分析和判断写在留言区。

## 06｜Claude Code 实战必备：CLAUDE.md、Skills 与工程规范

> [!abstract] 本讲主线
> 系统性讲 Claude Code 机制：[[CLAUDE.md]] 是"你和 AI 的合作协议"（五层结构，根/子目录叠加）；[[Skills|Skill]] 是可复用的规范片段（`.claude/skills/`，指令重复即该建）；用业界规范喂 CC 生成适配版是写规范的加速器。顶层设计篇（03-06）到此完成。

### 1. CLAUDE.md：你和 AI 的合作协议

- **是什么**：项目根目录的 Markdown 文件，Claude Code 每次启动新会话**自动读取**，不用手动喂。
- **生效范围**：根目录 CLAUDE.md 对整个项目生效；**子目录放 CLAUDE.md 只对那个目录生效，与根目录叠加不覆盖**（如 `hify-web/` 放前端规范、`hify-chat/` 放对话引擎约定）。
- **五层结构（宏观→微观）**：项目上下文（03）→ 架构规范（04）→ 代码组织（04）→ 部署与数据库（05）→ 接口规范与行为指令（06 补完）。

> [!tip] 子目录叠加机制
> 全局规范放根，模块规范放子目录，两者叠加＝完整约束。优先级：任务规范 > 模块规范 > 全局规范，但任务/模块都不能违反全局规范。

### 2. 接口规范（写进 CLAUDE.md）

```markdown
## 接口规范
### 路径
RESTful 风格：/api/v1/{资源复数名}
GET    /api/v1/providers          # 列表（分页）
POST   /api/v1/providers          # 创建
GET    /api/v1/providers/{id}     # 详情
PUT    /api/v1/providers/{id}     # 更新
DELETE /api/v1/providers/{id}     # 删除
POST   /api/v1/providers/{id}/test-connection  # 非 CRUD 操作用动词
### 统一响应
所有接口返回 Result<T>：
{ "code": 200, "message": "success", "data": {...} }
### 分页
请求：page（从 1 开始）、pageSize（默认 20，最大 100）
响应：Result<PageResult<T>>，PageResult 包含 list、total、page、pageSize
### 空值
- 列表字段空时返回 []，不返回 null
- 字符串字段空时返回 ""，不返回 null
- 对象不存在时返回 null
### 错误码
四位数字，按模块分段：
1000-1999 通用 | 2000-2999 Provider | 3000-3999 Agent
4000-4999 Chat | 5000-5999 MCP | 6000-6999 Workflow | 7000-7999 Knowledge
```

> [!note] 错误码补全
> 第 05 讲分段到 `5000-5999 MCP`；本讲补全到 `6000-6999 Workflow`、`7000-7999 Knowledge`，与全课模块一一对应。

### 3. 行为指令（最易被忽略但最有用的部分）

```markdown
## 行为指令
### 写代码时
- 每个功能用最简单直接的方式实现
- 不引入不必要的设计模式，除非我明确要求
- 不做过度抽象
- 不引入技术栈以外的依赖，需要时先问我
- 所有外部调用必须有超时设置
- 配置项外化到 application.yml，不硬编码
### 改代码时
- 先理解相关模块的设计意图
- 不要为了新功能破坏已有接口契约
- 改完确保已有测试通过
### 不确定时
- 架构选择给我 2-3 个方案对比，我来拍板
- 规范没覆盖的情况，先问我，不要自己编规矩
```

> [!warning] 行为指令的价值
> "改代码时"三条从踩坑来：Claude Code 改模块会顺手改别的模块破坏接口。写了之后它修改前会先说"我理解这个模块的设计意图是…我打算改动…不会影响…"给你确认。"不确定时"让它主动问你而非自作主张编规矩。

### 4. 接口契约：模块级蓝图

CLAUDE.md 的接口规范是通用规矩；每个模块开发前还需具体蓝图（有哪些接口、入参出参）——即第 02 讲的"模块规范"。**不需要项目开始就写完所有模块，开发前写那个模块的即可**。以 Provider 为例：

```markdown
# Provider 模块接口契约
GET /api/v1/providers
 描述：分页查询提供商列表
 参数：page, pageSize, name(可选，模糊搜索)
 响应：Result<PageResult<ProviderListResp>>
POST /api/v1/providers
 描述：创建提供商
 请求体：ProviderCreateReq { name, type, apiKey, baseUrl }
 响应：Result<Long>
DELETE /api/v1/providers/{id}
 描述：删除提供商（需检查是否有 Agent 在使用）
 响应：Result<Void>
POST /api/v1/providers/{id}/test-connection
 描述：测试连通性
 响应：Result<ConnectionTestResp> { success, latencyMs, errorCode, errorMessage }
```

### 5. Skills：可复用的规范片段

> [!note] 何时创建 Skill
> CLAUDE.md 是项目级全局规范；针对某一类具体任务（写单测、做接口契约、做 review）的规范太细不宜塞进 CLAUDE.md，不写又每次重复描述 → 用 Skill。放在 `.claude/skills/` 目录的 Markdown 文件，CC 执行任务时**自动匹配相关 Skill**。信号：**发现自己给 CC 的指令有重复模式时，就该建 Skill**。一期不用太多，第 32 讲讲高阶用法（整模块交付流程固化成 Skill）。

接口契约设计 Skill 示例：

```markdown
# 接口契约设计 Skill
## 触发条件
当需要为一个新模块设计接口契约时使用。
## 步骤
1. 列出这个模块的核心业务操作（创建、查询、更新、删除、特殊操作）
2. 每个操作定义：HTTP 方法 + 路径 + 入参 + 出参
3. 路径遵循 /api/v1/{资源复数名} 格式
4. 所有接口返回 Result<T>
5. 列表接口支持分页（page, pageSize）
6. 删除接口标注是否需要关联检查
7. 非 CRUD 操作用动词路径（如 /test-connection）
```

### 6. 用业界规范喂 Claude Code（写规范的加速器）

> [!tip] 方法
> 很多规范不需从零发明，把业界标准喂给 CC 让它生成适配你项目的精简版（不要整本塞，会稀释重点）。review 一遍删不适用、调措辞即用。
> - **Java 编码规范**：`请基于阿里巴巴 Java 开发手册，帮我提炼最关键的 20 条编码规范，写成 CLAUDE.md 能直接用的格式，重点覆盖命名、异常处理、日志、并发。不要照搬原文，要精简到 AI 能直接执行。`
> - **MySQL 规范**：`基于业界 MySQL 设计规范，补充 Hify 数据库规范，看看还有哪些遗漏` → 可能补：VARCHAR 长度不超 5000（超了用 TEXT）、单表字段不超 30 个、**禁止 `SELECT *`**、`UPDATE/DELETE` 必须带 `WHERE` 条件。

让 CC 合并生成完整 CLAUDE.md：`贴上 03-05 讲所有片段 + 基于阿里 Java 手册补充编码规范，合并生成完整版，结构清晰具体到 AI 能直接执行` → 初稿覆盖约 80%，剩 20% 需改（如把"建议简单实现"改"必须最简单直接"；删多余的 logback 配置；补边界"不做多租户/计费/微调/WebApp 发布"）。

> [!warning] 背后的思维方式（比技巧重要）
> 1. **从架构决策推导规范**：第 04 讲选模块化单体→推导出"跨模块走 Service 接口，不直接引用其他模块 Mapper"。每条规范都应能追溯到架构决策或具体问题，追溯不到就没必要写。
> 2. **颗粒度跟着问题走**：反复跑偏写细，不跑偏不写（"UTF-8"不占篇幅，"Controller 不写业务逻辑"必须写）。
> 3. **规范是长出来的不是设计出来的**：从 03 讲半页纸到完整版，全在开发中遇到问题时补上，接受渐进完善。

> [!note] 顶层设计篇完成
> 产品定义（03）、架构设计上（04）、架构设计下（05）、Claude Code 实战技巧（06）。CLAUDE.md 写完，CC 对 Hify 的全部认知就位，下一讲进入工程搭建。

> [!question] 思考题
> 用"业界规范喂入"技巧，找一份你熟悉的规范（阿里 Java 手册/Google Style/公司编码规范），让 CC 生成适合你项目的 CLAUDE.md 编码规范部分，对比它补充了哪些你没想到、哪些条目不适用需删。

## 07｜实操课：顶层设计全流程演示

> [!abstract] 本讲主线
> 录屏演示顶层设计四场景（产品定义 / 应用架构 / 部署与数据 / CC 技巧）的真实指令与决策，并产出**一份完整的 Hify `CLAUDE.md`**（本讲 673-935 行）。核心是 `compact`/`clear` 工作流与"人定规范、AI 写代码"。
> ⚠️ **原文矛盾**：第 05 讲要求 pgvector"必须建 HNSW 索引"，本讲生成的完整 CLAUDE.md 实际用 `ivfflat` 索引（`lists=100`）——两者是 pgvector 不同索引类型，课程前后不一致，标注待你定夺。

### 1. 作者真实使用 Claude Code 的 8 类场景

| 场景 | CC 的角色 | 备注 |
|---|---|---|
| AI 协助前端页面 | 协作者（非执行者） | 作者非前端，用 CC 搭官网/运营平台 |
| 写文档 | 整理者 | 先讨论观点，让它整理成文章 |
| 市场调研 | 信息源 | 调研 AI Infra 公司、痛点、方案 |
| 角色推演 | 多视角镜 | 站架构师/开发/算法/Agent 自己发表看法，避免技术自嗨 |
| 技术方案讨论 | 验证者 | 作者有主见，多让它验证而非纯听 |
| 协作写代码 | 主力（按项目重要度定深度） | 部分项目全交，部分只写局部 |
| 翻译 | 极快 | 官网英文文档一句话生成 |
| 闲聊 | idea 探针 | 随时问看法 |

### 2. 场景一：产品定义（指令与决策要点）

| 步 | 指令 | 决策要点 |
|---|---|---|
| 梳理 Dify 全景 | `帮我梳理 Dify（https://dify.ai）这个产品的核心功能模块，按类别分组，每个模块用一两句话说明它做什么。` | CC 几秒给八大模块；**AI 加速信息收集但你要验证**（对官方文档修正过时描述、补 MCP） |
| 功能取舍 | `基于 Dify 做简化版 Hify，一人开发、团队内部 20-50 人、本地部署，判断哪些必须做/可砍，给理由` | CC 给三档（必须/降级/砍掉）；**RAG 保留降级**（内部部署区别于 ChatGPT 的核心价值，一期只 TXT）；**否决两级权限**（50 人不需要） |
| 技术选型 | `对比 Spring Boot+Vue / Go+React / Python FastAPI+React` + 追问 `Spring Boot 和 FastAPI 工程化差距` | CC 推荐 FastAPI 并给 Java+Python 混合法；**否决混合方案**（一人维护两套栈是灾难）；选 Spring Boot（工程化+技术栈统一优先） |

### 3. 场景二：应用架构设计

| 步 | 指令 | 决策要点 |
|---|---|---|
| 架构选型 | `模块化单体，后续可能扩到几千人，代码内部怎么组织？给方案对比` | CC 推荐微服务；**用"一人维护太重"否决，选模块化单体**；展示 Maven 七模块+common |
| 代码组织规范 | `定义代码组织规范：每模块分层、职责边界、跨模块调用规则，具体到 AI 能直接执行` | **规范是给 AI 写的不是给人写的**；Controller 只校验、跨模块走 Service（人凭习惯知道 AI 不知道） |
| 外部调用设计 | `调多个外部 LLM API（慢且不稳），从线程/容错/超时/重试给方案` + 追问 `SSE 用 WebFlux 吗` | **否决 WebFlux**（不加技术栈复杂度）；`SseEmitter` + 独立线程池 + 120s 超时，50 人够用 |

### 4. 场景三：部署架构与数据设计

- 部署架构：`模块化单体 + Spring Boot + Vue + MySQL + Redis + pgvector，生产 Docker+K8s`；展示"当前做 vs 暂时跳过"对比表（单副本够、MQ 过度设计、不需链路追踪）。
- 性能瓶颈：`基于部署架构分析瓶颈按严重程度排序` → CC 给 7 个瓶颈排序，结论"一期只做两件事"（LLM 线程隔离+熔断 / 向量索引）；**这张表＝系统软肋地图**。
- 数据库规范：`定义索引/大表/分页/通用字段规范，具体到 AI 建表能直接执行` → 展示五条索引规则（带正反例）、游标分页、pgvector HNSW 索引。

### 5. 场景四：Claude Code 实战技巧

> [!tip] compact / clear 工作流（最佳实践）
> - 任务中途上下文快满 → 输入 `/compact`（压缩上下文）；切换任务 → 输入 `/clear`（清空后 CLAUDE.md 自动重新加载，规范不丢）。
> - **每个任务完成后 `commit + clear` 是最佳实践**：CLAUDE.md 自动加载，项目规范不丢。
> - `compact` 适合任务中途；`clear` 适合切换任务。

- 业界规范喂入：`基于阿里巴巴 Java 开发手册提炼最关键 20 条编码规范，写成 CLAUDE.md 能直接用格式，覆盖命名/异常/日志/并发，精简到 AI 能直接执行` → 几分钟生成精简版（提炼非照搬），你 review 删不适用、调措辞。
- 生成完整 CLAUDE.md：贴全部片段+阿里手册补充 → 合并完整版；**3 处需人工改**：①行为指令措辞太软（"建议"改"必须"）；②"不做什么"有遗漏（补多租户/计费/微调/WebApp 发布）；③多了不必要的 logback 配置（删）。改完 commit。

### 6. 生成的完整 CLAUDE.md（核心交付物，节选关键规范与代码）

> [!note] 模块划分
> `com.hify`：`common/`（config、exception、web、util）+ `modules/`（model、agent、conversation、knowledge、workflow、mcp）。每个模块内四层：`api/`（跨模块 interface+DTO）、`domain/`（业务+事务）、`infra/`（Mapper、RepositoryImpl、外部客户端）、`web/`（Controller）。

**各层职责边界**：

| 层 | 职责 | 禁止 |
|---|---|---|
| web/ | 收请求、参数校验（@Valid）、调本模块 api/、返回 Result<T> | 直接调其他模块 domain |
| api/ | 定义跨模块 interface 和 DTO | 含业务逻辑实现 |
| domain/ | 业务、领域对象、事务边界（@Transactional） | 直接依赖 Mapper、依赖 web 层 |
| infra/ | Mapper、RepositoryImpl（PO↔领域对象转换）、外部调用 | 含业务逻辑 |

**跨模块调用规则**：只能经目标模块 `api/` 接口，禁止直接 import 其他模块 `domain/`/`infra/`；传 `api/` 下的 DTO 不传 PO/领域对象；循环依赖＝架构错误立即重构。

```java
// 正确：agent 模块通过 ModelService（api/ 接口）调用 model 模块
@Service
@RequiredArgsConstructor
public class AgentServiceImpl implements AgentService {
   private final ModelService modelService; // 来自 model 模块的 api/ 接口
}
```

**LLM 调用规范（线程池 + 超时 + 重试 + 熔断 + Fallback）**：

```java
// llm-pool: 非流式（阻塞等完整响应）
@Bean("llmExecutor")
public ThreadPoolExecutor llmExecutor() {
   return new ThreadPoolExecutor(20, 50, 60L, TimeUnit.SECONDS,
       new LinkedBlockingQueue<>(100),
       new ThreadFactoryBuilder().setNameFormat("llm-pool-%d").setDaemon(true).build(),
       new ThreadPoolExecutor.CallerRunsPolicy()); // 满载调用方线程执行，不丢任务
}
// llm-stream: 流式 SSE（长连接）
@Bean("llmStreamExecutor")
public ThreadPoolExecutor llmStreamExecutor() {
   return new ThreadPoolExecutor(30, 80, 60L, TimeUnit.SECONDS,
       new LinkedBlockingQueue<>(50),
       new ThreadFactoryBuilder().setNameFormat("llm-stream-%d").setDaemon(true).build(),
       new AbortPolicy()); // 流式超限直接拒绝，上层返回 503
}
```

```java
// 非流式：有 readTimeout
@Bean("standardLlmClient")
public OkHttpClient standardLlmClient() {
   return new OkHttpClient.Builder()
       .connectTimeout(5, TimeUnit.SECONDS)
       .readTimeout(120, TimeUnit.SECONDS)
       .writeTimeout(30, TimeUnit.SECONDS)
       .connectionPool(new ConnectionPool(20, 5, TimeUnit.MINUTES))
       .addInterceptor(new LoggingInterceptor()).build();
}
// 流式：readTimeout 设为 0（SSE 不能有读超时）
@Bean("streamLlmClient")
public OkHttpClient streamLlmClient() {
   return new OkHttpClient.Builder()
       .connectTimeout(5, TimeUnit.SECONDS)
       .readTimeout(0, TimeUnit.SECONDS)
       .writeTimeout(30, TimeUnit.SECONDS).build();
}
```

> [!note] LLM 容错三层保护
> 1. OkHttp `connectTimeout=5s`（TCP 握手）；2. `readTimeout=120s`（单次读取，仅非流式）；3. `CompletableFuture.get(90, SECONDS)`（总体兜底）。
> **重试**（Resilience4j）：普通 LLM 最多 3 次、初始 500ms、指数退避 2x、最大 10s；Ollama 最多 5 次、初始 2s；仅网络异常/5xx 重试，4xx 不重试。
> **熔断**：COUNT_BASED 滑动窗口 20 次、失败率>50% 或慢调用(>30s)>80% 触发；open 30s 后 half-open 放行 5 次探测。
> **Fallback**：`openai→ollama, claude→openai, gemini→ollama`；主 Provider 熔断/异常自动切换，fallback 失败抛 BizException。

**部署架构**（生产）：Ingress Nginx（L7 + SSL + SSE）→ hify-frontend（2 副本）/ hify-backend（2 副本）→ MySQL / Redis / PostgreSQL+pgvector。Ingress SSE 关键配置：

```yaml
nginx.ingress.kubernetes.io/proxy-read-timeout: "300"
nginx.ingress.kubernetes.io/proxy-buffering: "off"
nginx.ingress.kubernetes.io/limit-rps: "20"
```

```dockerfile
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75.0", "-XX:+UseG1GC",
           "-Djava.security.egd=file:/dev/./urandom", "-jar", "app.jar"]
```

**数据库规范（关键索引/分页）**：

```sql
-- 正确：conversation_id 高区分度在左，deleted 次之，created_at 范围在右
INDEX idx_conv_created (conversation_id, deleted, created_at)
-- 游标分页（对话记录）
SELECT id, role, content, created_at FROM t_message
WHERE conversation_id = ? AND deleted = 0
  AND (created_at < ? OR (created_at = ? AND id < ?))
ORDER BY created_at DESC, id DESC LIMIT 20;
```

> [!warning] 索引红线
> 区分度低字段（deleted/status）不单独建索引须组合；组合索引最左前缀；含 `deleted` 的查询必须把 `deleted` 纳入索引；每表索引≤5 个（写多读少≤3）；禁 TEXT/BLOB 普通索引。**索引检测**：开发期 p6spy 拦截>10ms 查询自动 EXPLAIN；CI 期 `IndexCoverageTest` 阻断 type=ALL；生产期查 `performance_schema.events_statements_summary_by_digest` 找未用索引。

**编码规范（阿里手册提炼 20 条，节选硬规矩）**：类名 UpperCamelCase、禁拼音/单字母；Service 接口不加 I 前缀、Impl 后缀；表名 `t_` 前缀。异常：禁 `e.printStackTrace()`/空 catch；业务异常统一 `BizException(ErrorCode)`；只在 GlobalExceptionHandler 转 HTTP。日志：SLF4J+Logback（`@Slf4j`）；禁循环体打日志；占位符格式；**LLM 调用必须记录 provider/model/耗时/token/是否命中缓存**。并发：线程池显式创建禁 `Executors.newFixedThreadPool`；ThreadLocal 用完 `remove()`；`CompletableFuture` 必须指定线程池。

**性能瓶颈一期处理清单**：P0＝LLM 延迟（线程隔离+熔断+Fallback）、向量检索无索引（建 ivfflat）；P1＝对话深分页（游标）、N+1（批量查询）；P2＝连接池耗尽（HikariCP `maximumPoolSize=20`）；延后＝静态 gzip、JVM GC（G1GC 已启）。

> [!warning] 矛盾标注（pgvector 索引类型）
> 第 05 讲：`必须建 HNSW 索引 (m=16, ef_construction=64)`。第 07 讲生成完整 CLAUDE.md：`知识库向量表 ivfflat 索引，lists=sqrt(行数)，行数<10万时 lists=100，查询 SET ivfflat.probes=10`。二者是 pgvector 不同索引算法，课程前后不一致，**实战取哪一种需你按数据量定**（小数据量 ivfflat 够、大数据量 HNSW 更优）。已如实标注，未替它圆。

### 7. 总结

四场景走完，手上已有：完整产品定义 + 应用架构 + 系统架构（部署/瓶颈地图/三阶段扩展/数据库规范）+ 一份完整 CLAUDE.md。**没写一行业务代码，但所有决策已落成文字**——规范越清楚，后面写代码越快越稳。下一讲进入工程搭建。

> [!question] 思考题
> 回顾你手上现在有什么：产品定义、应用架构、系统架构、CLAUDE.md。试着用 compact/clear 工作流，在一个真实小任务上跑一遍"commit+clear"，感受规范自动加载的体感。

## 08｜工程初始化（上）：后端骨架与公共基础设施

> [!abstract] 本讲主线
> 让 CC 搭建 Hify 后端骨架（Maven 多模块 + common 公共基础设施 + 业务模块空壳 + 验收），并提炼 3 个贯穿全程的方法论：**大任务要拆、按影响范围 review、每步验收**。本讲 0 手写代码完成 Web Service 初始化。
> ⚠️ **结构差异标注**：第 07 讲生成的 CLAUDE.md 定义模块内四层 `api/domain/infra/web`；本讲实操让 CC 创建的是经典 Spring 分层 `controller/service/service-impl/mapper/entity/dto/config`。作者留言承认"两次目录结构有点差别"——以你最终工程为准，二者不冲突功能。

### 1. 方法论一：面对体量大的任务，要拆

> [!warning] 一次性生成几十个文件效果不好
> 作者试过"帮我初始化 Hify 后端项目"：父 pom 模块声明和目录不一致、common 依赖错塞进 chat、版本冲突、异常处理器和 Result 用两种错误码格式。**问题不在 CC 能力，是一次性生成太多，细节难自洽，review 也易漏。**

**拆的两个标准（满足其一就拆）**：
1. 生成的代码量是否超出你一次能 review 的范围（十几行不拆，几十文件/几百行必须拆）。
2. 步骤之间是否有依赖关系（第二步依赖第一步结果，必先验证第一步再做第二步）。

**顺序按依赖关系**：Maven 骨架（容器）→ hify-common（被所有模块依赖）→ 业务模块（依赖 common）→ 验收。先地基、后框架、最后验收。

### 2. 分步搭建（四步）

#### 2.1 第一步：Maven 多模块骨架

指令关键句：**"只创建 pom 和目录结构，不需要写 Java 代码"**——不说这句 CC 会顺手生成 Application 类、配置、示例，与后续冲突（控制范围）。

拿到输出重点查三件事：
1. 模块声明 `<modules>` 与实际目录完全对应，不多不少；
2. 依赖关系正确（如 hify-chat 依赖 hify-agent/hify-provider，hify-agent 依赖 hify-mcp），无多余无遗漏；
3. 版本统一管理：Spring Boot / MyBatis-Plus / Redis 版本号只在父 pom `<dependencyManagement>`，子模块不重复声明。

#### 2.2 第二步：hify-common 公共基础设施（拆 5 小任务）

| 任务 | 指令要点 | 关键产出 |
|---|---|---|
| ① 统一响应 | `Result<T>` 含 code/message/data，提供 `ok()`/`fail()`；`PageResult<T>` 继承，含 total/page/size | Result + PageResult |
| ② 错误码+异常 | `ErrorCode` 枚举（code+message，覆盖通用错误）；`BizException` 持有 ErrorCode，支持自定义 message 覆盖 | ErrorCode + BizException |
| ③ 全局异常处理 | `@RestControllerAdvice` 捕获 BizException→对应错误码；`MethodArgumentNotValidException`→参数校验错误；兜底 Exception→系统内部错误；**全用 `Result.fail()` + ErrorCode** | GlobalExceptionHandler |
| ④ MyBatis-Plus 配置 | 分页插件、自动填充（createTime/updateTime）、逻辑删除 | 配置类 |
| ⑤ Redis 配置 | `RedisTemplate` 序列化（key=String，value=JSON）+ 基础 `RedisUtil`（get/set/delete/expire） | 配置类+工具 |

> [!note] SDD 闭环日常运转（任务三实例）
> 第一次生成的兜底 Exception 硬编码 `code:500, message:"系统繁忙"`，违反"所有错误响应必须走 ErrorCode"。作者改为 `Result.fail(ErrorCode.INTERNAL_ERROR)`，并在 CLAUDE.md 行为指令补一条：**"异常处理必须使用 ErrorCode 枚举，禁止硬编码错误码和错误信息。"** —— 下次写同类代码不再犯。**每次 AI 跑偏，不只改当前错，更补规范堵同类口子。**

#### 2.3 第三步：业务模块空壳

指令：`为 hify-provider/hify-agent/hify-chat/hify-mcp 等创建标准 package 结构，按代码组织规范每个模块含 controller/service/service-impl/mapper/entity/dto/config，只创建 package + 空占位类`；再在 `hify-app` 创建启动类 `HifyApplication` + `application.yml`（数据库/Redis/MyBatis-Plus 配置，端口 8080）。

#### 2.4 第四步：验收

```bash
# 本地先起 MySQL / Redis（Docker 临时，仅开发环境）
cd hify
mvn clean install -DskipTests
mvn spring-boot:run -pl hify-app      # 启动日志末行显示 Started HifyApplication
```

让 CC 加健康检查接口验证：`GET /api/v1/health` 返回 `Result.ok("Hify is running")`（即 `{"code":200,"message":"success","data":"Hify is running"}`）。看到即后端骨架成功——Maven 结构、依赖、common 的 Result/异常、Spring 配置全 OK。

> [!note] 验收中的真实坑
> 作者 `mvn clean install` 报错→`mvn clean install -DskipTests` 修复→又失败→继续让 CC 修；CC 一度给错启动命令，后纠正为 `mvn spring-boot:run -pl hify-app`。**起不来就让 CC 继续修复，循环往复得到可启动应用。**

### 3. 方法论二：大批量代码按影响范围 review

| 优先级 | 看什么 | 理由 |
|---|---|---|
| 第一 | 结构性：模块依赖、pom 与架构一致、package 路径 | 错了全盘建在错误地基 |
| 第二 | 公共模块核心：Result 字段/方法、异常处理捕获优先级、MyBatis-Plus 自动填充 | 所有业务模块依赖，错了影响最大 |
| 第三 | 配置文件：application.yml 项、有无硬编码 | 影响范围小，随时可调 |
| 最后 | 业务模块空壳：package + 占位类 | 几乎不出错，扫一眼 |

> [!tip] 逻辑
> 影响范围越大的问题越先查：结构 > 公共模块 > 配置 > 空壳。不只适用于工程初始化，后面每讲大量代码都同此。

### 4. 方法论三：每步验收（不是搭完才验）

> [!warning] 不验证就往前冲，错误会累积
> Maven 骨架好→`mvn install` 通吗？common 写好→编译过吗？全搭完→`spring-boot:run` 启吗？每步验收给你"到这里为止是对的"的信心。

### 5. 总结

本讲做两件事：搭后端骨架 + 总结 3 方法论（大任务要拆 / 按影响范围 review / 每步验收）。**0 手写代码完成 Web Service 初始化**——模型强 + 前期基础好 + 大任务拆小，是生产力提升来源。下一讲补前端 Vue 工程与启动脚本，一键跑起前后端。

> [!question] 思考题
> 回想你之前的工程初始化方式（手动/脚手架/复制）。若用 CC 做，列出你的拆解步骤和每步验收标准。

## 09｜工程初始化（下）：前端工程与一键启动

> [!abstract] 本讲主线
> 补齐前端 Vue 工程（骨架 → axios 统一请求层 → 路由页面空壳）、前后端联通、启动脚本（`start.sh`/`stop.sh`/`Makefile`），交付 `./start.sh` 一键启动完整闭环。axios 封装是前后端规范体系的接合点（一份 Result<T> 规范两端对齐）。
> 🔎 留言区剧透第 27 讲质量体系：Anthropic 说 Claude Code 自身代码全由 AI 写、工程师只 review——前提是有一套**质量保障体系**（核心链路识别→单测→集成测试→混沌测试），"保证质量的是体系不是 AI"。详见第 27 讲。

### 1. 前端 Vue 工程搭建（三步，复用拆解方法论）

#### 1.1 第一步：项目骨架

指令：`初始化 hify-web，Vue 3 + TypeScript + Vite + Element Plus，目录结构按 CLAUDE.md 前端结构；Vite 开发服务器配置代理：/api 转发到 localhost:8080`。

验收两件事：①目录结构与 CLAUDE.md 一致；②Vite 代理正确（前端 5173 端口，经代理 `/api` → 后端 8080，解决跨域）。

> [!note] 作者零前端基础也能做
> "提示词要完整且清晰"即可得到一个前端服务。参考上面的提示词结构。

#### 1.2 第二步：axios 统一请求层（前后端规范接合点）

后端定了统一响应 `Result<T>`，前端 axios 封装要对齐，让业务代码免手写 code 判断与 data 解包。

```ts
import axios from 'axios'
import { ElMessage } from 'element-plus'
const instance = axios.create({ baseURL: '/api', timeout: 60000 })
instance.interceptors.response.use(
  (response) => {
    const { code, message, data } = response.data
    if (code !== 200) {
      ElMessage.error(message || '请求失败')
      return Promise.reject(new Error(message))
    }
    return data   // ✅ 自动解包 data
  },
  (error) => {
    ElMessage.error(error.message || '网络异常')
    return Promise.reject(error)
  }
)
export const get = <T>(url: string, params?: object): Promise<T> => instance.get(url, { params })
export const post = <T>(url: string, data?: object): Promise<T> => instance.post(url, data)
export const put = <T>(url: string, data?: object): Promise<T> => instance.put(url, data)
export const del = <T>(url: string): Promise<T> => instance.delete(url)
```

```ts
import { get } from '@/utils/request'
export const getHealth = () => get<string>('/v1/health')  // 完整路径 = /api/v1/health
```

> [!tip] 为什么拦截器自动解包 data
> 不封装每个页面要写 `const list = result.data`；封装后直接 `const list = await api.getList()`。几十个接口累积代码干净很多。**这也印证 06 讲：接口规范写进 CLAUDE.md，后端 Result<T>/路径/错误码，前端 axios 全照着来——一份规范两端对齐。**

#### 1.3 第三步：路由和页面空壳

指令：`配置 Vue Router，创建模型管理/Agent管理/对话 路由及空壳页面（如 ProviderList.vue 只显示"模型提供商管理"）；App.vue 布局：左侧 Element Plus 菜单（三项对应三路由），右侧 router-view`。

产出：有完整导航结构的空壳应用（左菜单、右内容、点菜单切页、页面占位文字），后续填内容。

### 2. 前后端联通

指令：`修改 ProviderList.vue，页面加载调 getHealth()，成功显示绿色"后端已连接：Hify is running"，失败红色"后端未连接"`。启动前后端开 `http://localhost:5173`，应见左菜单 + 右绿"后端已连接"。验证整条链路：Vite 代理、axios 封装、后端接口、Result 格式前端解析。红色则把浏览器控制台错误贴给 CC 排查。

### 3. 启动脚本（三层分工：AI 全权处理，你验收）

> [!tip] 归属判断
> 启动脚本/Makefile 是 01 讲三层分工里的"第三层——AI 全权处理"。脚本逻辑不复杂但手写易漏（进程管理、日志、端口检查），交 CC 特别合适；不需逐行 review shell，跑一下能起来即过。

| 文件 | 功能 |
|---|---|
| `start.sh` | 检查 MySQL/Redis 可用 → 构建后端并后台启动 → 轮询等待健康检查通过 → 启前端 dev server；任一步失败即停并提示 |
| `stop.sh` | 按 PID 文件找进程，先 `SIGTERM` 等待，超时 `SIGKILL` 优雅停止 |
| `Makefile` | `make start`/`stop`/`restart`/`build`（后端+前端）/`clean`（清构建产物）/`package`（打 tar.gz 分发） |

> [!note] 价值
> 三文件一两百行脚本，拉下代码 `make start` 就跑、`make package` 就能分发，使用体验提升一档。

### 4. 验收时刻

```bash
sh start.sh
# 若 MySQL 未配置 → [ERROR] MySQL 不可达（localhost:3306），请先启动 MySQL
# 调整后打开 http://localhost:5173：
# 左菜单：模型管理 / Agent 管理 / 对话
# 点"模型管理" → 右显绿色"后端已连接：Hify is running"
```

工程初始化完成：前后端都能跑的空项目，结构清晰、规范就绪、一键启动。

### 5. 总结与方法论回顾

> [!note] 两讲方法论
> 1. **任务拆解**：按依赖关系拆有序步骤，每步验证再下一步；标准＝生成量超 review 范围 / 步骤有依赖，满足其一就拆。
> 2. **基础设施先行**：Maven 骨架 → 公共模块 → 业务空壳 → 前端 → 脚本，顺序不能乱（后步依赖前步）。
> 3. **每步验收**：每步做完即验证，给你"到这里是对的"信心。

空项目还缺**基础组件层**（分页、入参校验、外部 API 客户端封装、线程池、熔断）——所有业务模块共用的底层能力。**下一讲换协作模式：不是你告诉 CC 做什么，而是先让它告诉你该做什么。**

> [!question] 思考题
> 回想你平时项目里哪些"不难但繁琐"的模板性工作（结构/配置/公共组件/脚本）？列 3 个最适合交 AI 的，并写清你会怎么描述需求。

<!-- APPEND_BELOW -->


---

## 复习检查清单

> [!question] 全书自测（合上笔记能答出来才算过关）
> 1. **SDD（规范驱动开发）三步**分别是什么？为什么说"瓶颈不在 AI 而在你的思考质量"？
> 2. 三层分工框架里，**架构师 / Claude Code / 规范文件**各自的职责边界在哪？
> 3. [[CLAUDE.md]] 应该写哪几类内容？哪些内容写了反而有害（为什么不能塞满 API 细节）？行数控制在什么量级？
> 4. [[Skills|Skill]]、[[Subagent|SubAgent]]、**MCP Server** 三者的**适用边界**如何区分？什么场景该 Skill，什么场景该起 SubAgent？
> 5. 任务拆解到什么粒度才能丢给 AI？粒度太粗和太细分别会怎样？
> 6. 对话引擎为什么选 **SSE** 而不是 WebSocket？流式返回要解决哪几个具体问题（半包、心跳、断连重续）？
> 7. 模型 Provider 抽象层怎么设计才能让多家厂商**可插拔**？统一哪几个字段？
> 8. [[RAG]] 接入时分块策略、embedding 选型、召回评测各要注意什么？如何验证召回质量而不是"看起来能用"？
> 9. 如何让 AI **始终产出符合规范**的代码？规范写在哪、怎么让它每次都读到？
> 10. 最后交付阶段的测试、容器化、可观测性三件事，最小可行配置分别包含什么？
> 11. 课程里说的"下一步换协作模式：先让它告诉你该做什么"指的是什么？为什么这样更好？
> 12. 如果让你从零复刻这套流程，你的**第一步到第五步**分别做什么？

## 相关笔记

- [[Claude Code]]
- **SDD 规范驱动开发**
- [[CLAUDE.md]]
- [[AGENTS.md]]
- [[Skills|Skill]]
- [[Subagent|SubAgent]]
- **MCP Server**
- **SSE**
- [[RAG]]
- [[提示工程]]
- [[上下文工程]]
- **前端开发/流式渲染**
