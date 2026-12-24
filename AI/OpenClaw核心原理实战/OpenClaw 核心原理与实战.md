---
title: "OpenClaw 核心原理与实战"
source: "01｜OpenClaw 系统架构全景：如何设计高内聚低耦合的 Agent 系统？-OpenClaw 核心原理与实战-极客时间.pdf; 02｜Local-First 隐私哲学与数据主权：Agent 本地优先有什么优势？-OpenClaw 核心原理与实战-极客时间.pdf; 03｜统一消息模型与多平台适配：如何构建 Agent 的“万能插座”？-OpenClaw 核心原理与实战-极客时间.pdf; 04｜三层架构与执行流程总览：Agent 如何完成感知-思考-行动循环？-OpenClaw 核心原理与实战-极客时间.pdf; 05｜核心重试循环与七重容错策略：生产级 Agent 系统如何实现渐进式降级？-OpenClaw 核心原理与实战-极客时间.pdf; 06｜单次 LLM 尝试的完整流程：从工具注册开始发生了什么？-OpenClaw 核心原理与实战-极客时间.pdf; 07｜事件驱动的流式处理与状态管理：如何实现 Thinking 解析和状态处理？-OpenClaw 核心原理与实战-极客时间.pdf; 08｜四层记忆架构设计：如何构建完整的记忆系统骨架？-OpenClaw 核心原理与实战-极客时间.pdf; 09｜混合搜索、MMR 去重与时间衰减：如何协作解决“准、不重、够新”？-OpenClaw 核心原理与实战-极客时间.pdf; 10｜Embedding 存储与优化：向量从哪来？数据怎么存？查询怎么优化？-OpenClaw 核心原理与实战-极客时间.pdf; 11｜Agent 集成与数据流全景：记忆如何与 Agent 闭环联动？-OpenClaw 核心原理与实战-极客时间.pdf; 12｜消息全链路与回复生成管线：消息从进入到回复经历了什么？-OpenClaw 核心原理与实战-极客时间.pdf; 13｜七层路由匹配引擎：如何实现精准的消息分发？-OpenClaw 核心原理与实战-极客时间.pdf; 14｜Session Key 构建与会话隔离策略：如何实现多租户记忆隔离？-OpenClaw 核心原理与实战-极客时间.pdf; 15｜多 Agent 隔离与 Subagent 动态协作：如何让多个 Agent 分工协作？-OpenClaw 核心原理与实战-极客时间.pdf; 16｜环境搭建：如何快速搭建 OpenClaw 开发环境？-OpenClaw 核心原理与实战-极客时间.pdf; 17｜接入通道并配置多 Agent：实现多场景助手-OpenClaw 核心原理与实战-极客时间.pdf; 18｜金融投研助手构建：如何用 OpenClaw 构建专业领域 Agent？-OpenClaw 核心原理与实战-极客时间.pdf; 19｜智能客服系统搭建：如何基于 OpenClaw 构建 RAG 智能客服？-OpenClaw 核心原理与实战-极客时间.pdf; 20｜双层扩展体系与 Plugin 全貌：一个 Agent 框架如何变成万能生态？-OpenClaw 核心原理与实战-极客时间.pdf; 21｜Hook 系统深入：插件如何参与 Agent 生命周期的每一个关键时刻？-OpenClaw 核心原理与实战-极客时间.pdf; 22｜Provider、Skill 与 Channel 实战：如何用三种插件类型覆盖 80% 开发场景？-OpenClaw 核心原理与实战-极客时间.pdf; 23｜Plugin SDK 分层与生态工程化：如何从插件开发者升级为生态贡献者？-OpenClaw 核心原理与实战-极客时间.pdf; 24｜五层递进式上下文防护：如何应对 Token 爆炸问题？-OpenClaw 核心原理与实战-极客时间.pdf; 25｜三级故障转移链设计：如何保证 Agent 永不掉线？-OpenClaw 核心原理与实战-极客时间.pdf; 26｜冷却期与指数退避：如何让故障恢复既快又稳？-OpenClaw 核心原理与实战-极客时间.pdf; 27｜从防护到实战：全链路如何故障恢复？-OpenClaw 核心原理与实战-极客时间.pdf"
author: "极客时间《OpenClaw 核心原理与实战》"
tags:
  - AI
  - Agent
  - OpenClaw
  - 大模型应用
  - 复习笔记
date: 2026-09-21
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 222838
---

# OpenClaw 核心原理与实战

> [!abstract] 课程主线
> **OpenClaw** 是一个**类 [[Claude Code]] 的 Agent 客户端**，本专栏逐层拆解它的底层实现：从**系统架构**、**Local-First** 隐私哲学、**统一消息模型**，到**核心重试循环 / 七重容错 / 渐进式降级**的容错内核，再到**事件驱动**流式处理、**四层记忆架构**、**混合搜索**、**工具调用协议**、**多 Agent** 协作、**Plugin** 扩展体系，以及**五层上下文防护 / 三级故障转移 / 冷却期指数退避**的健壮性工程。
> 一句话记忆：**感知（消息接入）→ 思考（LLM 循环）→ 行动（工具调用）→ 记忆（四层回写）→ 容错（重试与降级）** 五段闭环，外加「本地优先 + 插件生态 + 永不掉线」三大工程支柱。

---

## 全课章节概览

| 讲 | 标题 | 核心主题 | 语料 fid |
|---|---|---|---|
| 01 | OpenClaw 系统架构全景 | 高内聚低耦合的 Agent 系统设计 | `8b02123b1dc3edfa` |
| 02 | Local-First 隐私哲学与数据主权 | 本地优先优势、数据主权 | `78834f105ddc10b6` |
| 03 | 统一消息模型与多平台适配 | Agent 的「万能插座」 | `519a14b0fa6d1cc3` |
| 04 | 三层架构与执行流程总览 | 感知-思考-行动循环 | `3c010acfa1ebf83c` |
| 05 | 核心重试循环与七重容错策略 | 生产级渐进式降级 | `0ecebbb3f6a7758e` |
| 06 | 单次 LLM 尝试的完整流程 | 从工具注册到单次推理 | `d920dae1bc12d59b` |
| 07 | 事件驱动的流式处理与状态管理 | Thinking 解析与状态处理 | `29f4c6a0fa3da5d8` |
| 08 | 四层记忆架构设计 | 记忆系统骨架 | `8e72eb86d73f7864` |
| 09 | 混合搜索、MMR 去重与时间衰减 | 准、不重、够新 | `bd68ee5b6122f350` |
| 10 | Embedding 存储与优化 | 向量来源/存储/查询优化 | `fb8ce81049f64e1b` |
| 11 | Agent 集成与数据流全景 | 记忆与 Agent 闭环联动 | `61308908ab22a2e3` |
| 12 | 消息全链路与回复生成管线 | 消息进入→回复生成 | `ee24d92498fa0c7a` |
| 13 | 七层路由匹配引擎 | 精准消息分发 | `a9fd91de22d8f9f1` |
| 14 | Session Key 构建与会话隔离 | 多租户记忆隔离 | `3c7d03cb009b6c76` |
| 15 | 多 Agent 隔离与 Subagent 协作 | 多 Agent 分工 | `2b5f455b81498fe5` |
| 16 | 环境搭建 | OpenClaw 开发环境 | `49efdb655b1cd9b7` |
| 17 | 接入通道并配置多 Agent | 多场景助手 | `a57e5b9f202ee06d` |
| 18 | 金融投研助手构建 | 专业领域 Agent | `5530c8e7ae709e36` |
| 19 | 智能客服系统搭建 | RAG 智能客服 | `20d486a916548012` |
| 20 | 双层扩展体系与 Plugin 全貌 | 万能生态 | `d4327787aaee6b3e` |
| 21 | Hook 系统深入 | 插件参与生命周期 | `20f3929d05eb2d4f` |
| 22 | Provider、Skill 与 Channel 实战 | 三种插件覆盖 80% 场景 | `c37129c2a8402ee0` |
| 23 | Plugin SDK 分层与生态工程化 | 插件开发者→贡献者 | `b254c2dc407f29bb` |
| 24 | 五层递进式上下文防护 | Token 爆炸应对 | `5efb5c9a208def7d` |
| 25 | 三级故障转移链设计 | Agent 永不掉线 | `03dbc35643621326` |
| 26 | 冷却期与指数退避 | 故障恢复快又稳 | `7c560d6c273838c2` |
| 27 | 从防护到实战 | 全链路故障恢复 | `7435755e463d4d47` |

---

## 01｜OpenClaw 系统架构全景：如何设计高内聚低耦合的 Agent 系统？

> [!abstract] 本讲主线
> **OpenClaw** 用一套**五层嵌套（洋葱式）架构**解决 Agent 系统的「意大利面条」困境：从最外层的**控制面**入口，到**Gateway** 网关、**消息通道层**、**核心引擎层**，再到最内层的**扩展层**，每层只管自己的职责、通过标准接口与邻层通信。本讲是整门课的「经络图」，后续每一讲都在某一层深挖。

> [!tip] 本讲定位
> 这是总览讲，重点记住**五层的名字与职责边界**和**三个关键数字**：监听端口 `18789`、**WebSocket** 挑战-响应握手、**24 个生命周期 Hook**。具体机制在 04/05/07/20/21 等讲展开。

### 五层嵌套架构（洋葱式 / 自外向内）

> [!note] 核心定义
> **OpenClaw** 采用**自上而下五层递进式架构**：数据从**控制面**进入 → 经 **Gateway** 安全认证与路由 → 经**消息通道层**做平台适配 → 在**核心引擎层**完成 AI 逻辑 → 通过 **Hook** 调用**扩展层**能力。目标是「真正的**高内聚低耦合**」。

| 层（自外向内） | 职责 | 关键接口 / 数字 |
|---|---|---|
| **控制面 Control Plane** | 用户交互入口，「展示 + 指令下发」，不含业务逻辑 | 三种形态入口；10 步初始化序列 |
| **Gateway 网关层** | 安全认证、路由分发、消息路由中枢 | JSON over **WebSocket**，端口 `18789`；7 层优先级匹配 |
| **消息通道层 Message Channels** | 平台适配，异构消息→统一格式 | **适配器模式**，`ChannelAdapter` → `UnifiedMessage` |
| **核心引擎层 Core Engines** | AI 逻辑处理（**AgentLoop** / **RalphLoop** 等） | 三层嵌套 `run/attempt/subscribe.ts` |
| **扩展层** | 第三方自定义逻辑注入 | **24 个生命周期 Hook 点**；38+ 官方 Plugin；52+ 内置 Skill |

```text
用户 ──▶ 控制面(WebUI/CLI/桌面App) ──▶ Gateway(18789,WS握手) ──▶ 消息通道层(适配器)
                                                                      │
                                                                      ▼
                                          核心引擎层(AgentLoop/RalphLoop/记忆/工具) ──▶ 扩展层(24 Hook)
```

> [!info] 建议复习原书图表：第 01 讲 - 五层架构全景图
> 该图把系统画成「洋葱/蛋糕」分层；核心结论是**相邻层只通过标准接口通信、跨层不直连**，因此改记忆系统不会波及消息路由——这正是「高内聚低耦合」的可视化证据。

### 控制面（Control Plane）：用户与系统的接触点

- 提供**三种形态入口**，适配不同用户习惯（精美 SwiftUI 界面 / 命令行 / 桌面 App），体现「控制面只负责展示与指令下发，不承担任何业务逻辑」。
- 无论哪种入口，指令最终被**标准化为相同的消息格式**再传给下一层。
- 承担系统生命周期管理，设计了**10 步初始化序列**（依赖有序、任一步失败则优雅回滚并报错，避免半初始化状态）：

| Step | 动作 | 组件 |
|---|---|---|
| 1 | 加载配置文件 | `config.yaml` |
| 2 | 初始化日志系统 | Winston / Pino |
| 3 | 建立数据库连接 | SQLite |
| 4 | 加载安全策略 | Policy Engine |
| 5 | 初始化 Memory 向量索引 | SQLite-vec |
| 6 | 注册核心 Agent 实例 | — |
| 7 | 加载 Plugins | 38+ 官方扩展 |
| 8 | 解析 Skills | 52+ 内置技能 |
| 9 | 启动 Gateway 监听 | Port 18789 |
| 10 | 激活消息通道 | WhatsApp / Telegram / … |

> [!warning] 易错点：控制面 ≠ 业务层
> 控制面（入口）与**Gateway** 都涉及「通道/入口」概念，容易混淆：控制面是**用户侧的交互形态**（App/CLI/WebUI），Gateway 是**系统侧的通信枢纽**（18789 端口、WebSocket）。读者留言也问到「channel 在 gateway 下面？channel 不是入口吗？」——作者澄清：Layer1 控制面里包含 App/飞书/WebUI 等入口，而 Gateway 下面的 channel 是**各 channel 的消息通道**，二者层级不同。

### Gateway 网关层：系统的「交通枢纽」

> [!note] 关键结论
> 所有数据流必须经 Gateway「检票、安检、分流」才到目的地。它同时承担了**协议承载、安全握手、消息路由**三重角色。

- **协议选型**：采用 **JSON over WebSocket**，监听 **`18789` 端口**。选 WebSocket 而非 HTTP 的原因：Agent 系统有大量**双向实时通信**（用户发消息、Agent 流式回复、工具结果返回、状态推送），长连接效率远高于 HTTP 轮询。
- **四步安全握手（挑战-响应 Challenge-Response）**：防范重放攻击。每次 `nonce` 是动态生成的一次性随机数，截获历史数据也无法伪造连接；`deviceVerification` 机制实现**设备级绑定认证**。
- **消息路由中枢**：依 **7 层优先级匹配规则**决定消息分发给哪个 Agent —— 这是支持**多 Agent** 协作的关键（路由逻辑集中在 Gateway，避免「各自为战」）。

### 消息通道层（Message Channels）：连接异构世界的桥梁

> [!note] 核心模式
> 采用**适配器模式（**适配器模式**）**：每个平台对应一个 `ChannelAdapter`，把平台特有格式转为统一的 **`UnifiedMessage`** 对象。

- 现实平台五花八门：WhatsApp 用 Baileys 库、Telegram 用 MTProto、Discord 用 Bot API……
- 精妙之处：**核心引擎层完全不知道消息来自哪个平台**，`AgentLoop` 永远处理标准化 `UnifiedMessage`。
- 收益 = 「信息隐藏」降低耦合 + 「一次开发，多平台运行」。

### 核心引擎层（Core Engines）：智能的「心脏」

包含四个相对独立、高度内聚的子系统。

#### 1. AgentLoop：三层嵌套的执行引擎

> [!note] 最具创新性的设计
> `AgentLoop` 拆成三层，关注点分离：**改重试策略只动 `run.ts`，改 Prompt 只动 `attempt.ts`，改流式响应只动 `subscribe.ts`**。

| 层文件 | 职责 | 关键能力 |
|---|---|---|
| `run.ts`（外层） | 全局生命周期管理 | 双重队列化、指数退避容错、Session 串行化、Jitter 抖动；按错误类型决定重试或放弃 |
| `attempt.ts`（中层） | 单次 LLM 交互会话 | Sandbox 解析、工具注册、Prompt 构建、6 个关键 Plugin Hook（`before_llm` / `after_tool` 等） |
| `subscribe.ts`（内层） | 流式事件消费 | 工具调用执行、实时状态同步，确保每个 token 被正确处理 |

#### 2. RalphLoop 范式：三原则驱动的智能迭代

| 原则 | 含义 |
|---|---|
| **新鲜上下文 Fresh Context** | 每轮迭代重新构建上下文，避免历史信息累积污染 |
| **客观验证 Objective Check** | 引入外部工具验证 LLM 输出，而非盲目信任 |
| **Stop Hook 强制迭代** | 通过 Hook 机制强制 Agent 必要时停止，避免无限循环 |

> [!warning] 易错点：RalphLoop 不是「让它一直想」
> 三原则组合起来是为了**防止幻觉循环 / 失控迭代**——早期某些 Agent 会陷入死循环，OpenClaw 用「客观验证 + 强制停止」把迭代关进笼子里。

#### 3. 其他核心子系统

除 Agent Engine 外，核心引擎层还包括记忆管理、工具执行等子系统（详见 08/11/12 讲）。

### 扩展层：24 个 Hook 点的能力边界

- 通过 **24 个生命周期 Hook 点**，第三方开发者可在**不修改核心代码**的前提下注入自定义逻辑。
- 核心价值：既保持核心稳定，又具备极强可扩展性——「可以添加任何能力，而不破坏原有功能」。

### 技术选型：为什么是 Node.js 和 SQLite？

| 选型 | 理由 |
|---|---|
| **Node.js 22+** | Agent 核心是大量并发 I/O（等 LLM、等工具、等平台回复），正是事件驱动模型强项；事件循环比 Python asyncio 更成熟；处理 WebSocket 长连接有天然优势；原生 TS 支持保类型安全免编译配置 |
| **SQLite-vec** | 体现 **Local-First** 哲学：数据全本地、用户拥有**数据主权**；单文件部署，复制一个 `.db` 即带走所有记忆（而非 Pinecone / Milvus 等云端方案） |

### 设计哲学总结（架构即哲学）

> [!note] 四大设计哲学
> 1. **分层解耦**：每层只关注自身职责，通过标准接口与邻层通信。
> 2. **Local-First**：数据主权归用户，隐私保护是底线而非可选项。
> 3. **可扩展性**：通过 Hook 开放能力边界，而非无限膨胀核心代码。
> 4. **容错优先**：从最外层就考虑失败场景，而非事后补救。

### 思考题

> [!question] 自测与讨论
> 1. 在五层架构中新增一个即时通讯平台（如 Slack）支持，需要改哪些层？如何体现「高内聚低耦合」？
>    - 社区共识答案：新增平台主要在**消息通道层**写 `ChannelAdapter` 适配即可；Gateway 仅做极简注册（标准化插件声明纳入路由表）；如需平台特有工具则扩展到**扩展层**；核心引擎层无需为平台改造。
> 2. SQLite 实现 Local-First，什么场景会成为限制？如何在不牺牲数据主权下解决？
>    - 限制：**不支持多端数据同步、存储并发量大、大规模检索慢**。
>    - 解法（**Local-First** 取舍）：(1) 加密存储 + 自建云端；(2) 开启 **WAL** 提升性能；(3) 引入其他 local-first 嵌入式向量库（LanceDB / Qdrant 本地模式）专责检索，SQLite 仍管事务与元数据。

---

## 02｜Local-First 隐私哲学与数据主权：Agent 本地优先有什么优势？

> [!abstract] 本讲主线
> **Local-First** 回答一个务实问题：**在获得智能服务的同时，如何不必用隐私作代价？** 它给出「七大原则 + **CRDT** 同步 + **SQLite-vec** 本地语义理解 + 法律防线」的完整技术栈，并把云的 Role 从「数据监狱」重定义为「加密搬运工」。核心概念是**数据主权**与**源头真相**。

> [!tip] 本讲定位
> 这是 01 讲技术选型的哲学展开。重点记住**七大原则的三层分类**、**CRDT 是解决多端冲突的关键**、**Source of Truth 是 Local-First 与 Cloud-First 的本质分野**。

### 为什么需要 Local-First（云端集中化风险）

> [!note] 残酷现实
> 数据存云端 = 把钥匙交给别人。2024 年三大事件：Snowflake 泄露连累 AT&T 等约 **1.1 亿**客户数据；NPD **2.9 亿**条含社安号记录泄露致其破产；Change Healthcare 勒索攻击影响全美 **1/3** 人口医疗账单，损失 **28.7 亿美元**。

- **性能量化**：本地磁盘访问延迟 **< 1 ms**；Cloud-First 受 RTT 限制普遍 **50–200 ms**。对频繁访问记忆/知识库的 Agent，这是「即时响应」与「等待加载」的本质差别。

### Local-First 七大原则（Martin Kleppmann & Ink & Switch, 2019）

源自里程碑论文《Local-First Software: You Own Your Data, in spite of the Cloud》，分三层：

| 层 | 原则 | 含义 |
|---|---|---|
| **基础层** | ① No Spinners（即时响应） | 数据在本地设备，读取是毫秒级磁盘访问而非跨洋网络请求 |
| | ② Network Optional（离线可用） | 完全离线也能工作（飞机/地铁）；基于本地大模型可在任何环境运行 |
| | ③ Not Hostage（数据不绑架） | 数据存开放、可迁移格式，可轻松导出到其他应用（如房产证写你名） |
| **能力层** | ④ Privacy（隐私安全） | 数据不出设备，隐私从信任问题变技术问题；需同步时采用 **E2EE** 端到端加密 |
| | ⑤ Collaboration（无缝协作） | 多设备/多人协作靠设备间**直接同步**，而非中心服务器中转 |
| | ⑥ Longevity（长期保存） | 用开放格式（SQLite / Markdown / JSON），即使原应用消失数据仍可读取 |
| **目标层** | ⑦ User Control（用户控制） | 对数据拥有访问/修改/导出/共享/遗忘的完全控制权——数据主权的核心目标 |

### CRDT：让数据自动对账的魔法

> [!note] 为什么必学
> 没有可靠多端同步，Local-First 会变成信息孤岛；而引入「中央裁判服务器」解决冲突又违背初衷。**CRDT**（Conflict-free Replicated Data Types，无冲突复制数据类型）让你在**完全去中心化**下实现无冲突同步——像银行自动合并不同 ATM 的交易记录。

- **两大技术流派**：基于状态（state-based / CvRDT）与基于操作（op-based / CmRDT），实现方式有本质区别。
- **主流开源对比**：Automerge vs Yjs。Figma 用类 CRDT 原理处理图形树并发编辑；JupyterLab 集成 Yjs 实现多用户代码单元格协作。

#### LWW-Register 实现示例（Python）

```python
import time
from dataclasses import dataclass
from typing import Any

@dataclass
class LWWRegister:
    """
    Last-Writer-Wins Register: 基于时间戳的CRDT实现
    原理：每次写入记录(值, 时间戳)，合并时保留时间戳较大的版本
    """
    value: Any = None
    timestamp: float = 0.0
    node_id: str = "default"

    def set(self, new_value: Any) -> 'LWWRegister':
        """写入新值，使用当前时间戳"""
        return LWWRegister(
            value=new_value,
            timestamp=time.time(),
            node_id=self.node_id
        )

    def merge(self, other: 'LWWRegister') -> 'LWWRegister':
        """
        合并两个副本 - CRDT的核心操作
        满足半格性质：交换律、结合律、幂等性
        """
        if self.timestamp > other.timestamp:
            return self
        elif self.timestamp < other.timestamp:
            return other
        else:
            return self if self.node_id >= other.node_id else other
```

> [!warning] 易错点：CRDT 的「无冲突」靠数学约束保证
> `merge` 必须满足**半格（semilattice）性质：交换律、结合律、幂等性**，且时间戳相同用 `node_id` 做确定性 tie-break（取较大者）——这样才能保证多设备并发写最终收敛到同一结果，不会「谁覆盖谁」随机。

### Local-First vs Cloud-First：架构对比

> [!note] 本质区别：谁是「源头真相」Source of Truth
> - **Cloud-First**：云端服务器是**唯一**源头真相，客户端只是缓存副本。服务器说对就对、删了就消失、宕机就停摆。
> - **Local-First**：每个用户设备都是**独立**源头真相，设备间用 **CRDT** 去中心化同步，无需「权威」裁决；即使同步服务器消失，数据仍完整留本地。

> [!tip] 比喻记忆
> Cloud-First 下用户是**租客**（房东可进、可涨、可收回）；Local-First 下用户是**房主**（钥匙在手，无人可擅入）。

### SQLite-vec：本地向量搜索的利器

语义理解需把文本转高维 [[嵌入|Embedding]] 并做相似度搜索。**SQLite-vec** 作为 SQLite 扩展完美契合 Local-First（作者 Alex Garcia：用此扩展「不会有任何一个字节的数据离开设备」）。

#### vec0 向量表与 KNN 搜索示例

```sql
-- 创建向量表
CREATE VIRTUAL TABLE documents USING vec0(
   embedding FLOAT[384]  -- 384维向量
);
-- KNN相似搜索
SELECT rowid, distance
FROM documents
WHERE embedding MATCH ?  -- 查询向量
ORDER BY distance
LIMIT 10;
```

### 数据主权与法律冲突

> [!warning] 技术架构即法律声明
> 采用云端存储时，美国《**CLOUD Act**》(2018) 可要求美资企业交出海外（如欧盟）数据，与欧盟《**GDPR**》第 48 条（跨境调证须基于国际协定）直接冲突——企业陷入两难。Local-First + 客户端加密则从技术上筑起法律难穿透的防线。

Local-First 规避路径：

| 路径 | 做法 |
|---|---|
| 客户端加密 CSE | 云端服务商技术上无法解密，收到调证也无法响应 |
| 文件原生架构 | 如 Obsidian / Logseq 直接操作本地 Markdown，经 Syncthing / Git 自控同步通道 |
| 去中心化身份 DID | 用户身份与数据访问权不依赖单一中心化入口 |

### 局限与权衡

> [!warning] Local-First 的边界
> 1. **本地硬件性能要求**：大规模向量检索、本地 LLM 推理对设备算力有要求，低端设备体验可能不如云端。
> 2. **多端同步复杂性**：CRDT 虽优雅，但实现比中心化同步复杂得多；冲突策略选择、历史记录存储开销都是工程挑战。

> [!note] 核心观点
> Local-First **不是消灭云，而是重定义云的角色**——从「数据的监狱」变为「加密的搬运工」：云可作同步中继，但只能看到密文、只能传输，无权解读/扣留/删除。本质是问：你愿做数据的**租客还是房主**？

### 思考题

> [!question] 自测与讨论（私人财富管理 Agent）
> 1. 你会优先采用哪 3 个原则确保资产数据绝对安全？——社区共识：**④ Privacy、⑥ Longevity、⑦ User Control**。
> 2. 「长期保存」原则在该场景的特殊意义？——确保 Agent 应用升级时数据仍保持一致、可读。
> 3. 客户要求无网络环境（私人飞机）可用，需满足哪些原则？——**① No Spinners + ② Network Optional**。

---

## 03｜统一消息模型与多平台适配：如何构建 Agent 的"万能插座"？

> [!abstract] 本讲主线
> **OpenClaw** 用 **统一消息模型（**UnifiedMessage**）+ 适配器模式** 把各平台的「方言」翻译成系统内部的「普通话」，实现「一次开发、多平台运行」。核心三件套：**Mapper（无状态格式转换）→ ChannelAdapter（有状态连接管理）→ AdapterRegistry（注册中心 / 开闭原则）**，再交给**7 层路由引擎**按 `metadata` 分发。

> [!tip] 本讲定位
> 这是 01 讲「消息通道层」的工程落地。重点区分 **Mapper 与 Adapter 的职责边界**，以及 **Registry 如何实现热插拔**。注：本讲代码部分为教学抽象示例，不完全等同 OpenClaw 源码。

> [!warning] 易错点：「万能插座」≠「零适配」
> 读者常误以为统一模型后「每个平台接入都不用写逻辑」。作者澄清：**不同平台协议差异太大无法通用**，统一模型只是把「定制逻辑」收敛到适配层，框架用标准化流程解决定制问题——本质是用「适配层复杂度」换「核心逻辑简洁性」。

### 多平台接入痛点

- N 个平台维护 N 套消息处理代码，业务变更要改 N 处。
- 例：电商退款流程改「先人工初审」，需分别改 WhatsApp Webhook、Telegram Bot 监听、Discord Gateway——三倍工作量 + 逻辑不一致风险（漏一个判断条件就可能损失）。

### UnifiedMessage：Agent 的通用语言

> [!note] 核心契约
> 所有外部交互最终封装为 `UnifiedMessage`。接口设计需完成三大职责：

| 职责 | 内容 |
|---|---|
| 身份标识 | `id` 唯一 ID、`conversationId` 会话 ID、`sender`（平台用户 ID / 名称 / 是否 Bot） |
| 内容承载 | 统一表示 `text` / `image` / `file` / `interactive` 等多种消息类型，含 `mediaUrl` / `buttons` / `payload` |
| 上下文传递 | 携带 `channel`、`timestamp`、平台来源等 `metadata`（`raw` 保留原始 JSON 供调试） |

```typescript
// 统一消息主接口定义
interface UnifiedMessage {
  id: string;              // 内部唯一ID
  channel: string;         // 渠道名
  sender: {
    id: string;            // 平台用户ID
    name?: string;         // 显示名称
    isBot: boolean;        // 是否为机器人
    metadata?: any;        // 平台特有用户信息
  };
  content: {
    type: 'text' | 'image' | 'file' | 'interactive';
    text?: string;         // 文本内容
    mediaUrl?: string;     // 附件地址
    buttons?: any[];       // 交互按钮
    payload?: any;         // 自定义载荷
  };
  timestamp: number;       // 毫秒时间戳
  metadata: {
    conversationId: string; // 会话/群组ID
    raw?: any;              // 原始JSON对象（调试用）
  };
}
```

### 消息归一化：从原始载荷到标准件

> [!note] 最繁忙的「加工厂」
> 归一化（Normalization）由平台 **Mapper** 完成，把原始数据经**五道工序**加工成核心引擎能懂的「标准件」：

1. **入站 Inbound**：适配器像「海关收件窗口」，经 Webhook / 长连接签收原始包裹。
2. **解析 Parse**：拆包，识别是文本还是图片。
3. **归一化 Normalize**：调用 Mapper，填入 `UnifiedMessage` 模板。
4. **处理 Process**：核心引擎按统一模型推理决策。
5. **出站 Outbound**：把响应逆向翻译回目标平台格式并发送。

### 实战：Telegram Mapper 实现片段

`TelegramMapper` 的「转换头」需完成四项任务：① 提取身份（`chat_id` / `user_id`）；② 转换消息类型（message/photo/document → 统一 `type`）；③ 解析内容载荷（text / `file_id`）；④ 填充元数据（时间戳、平台来源）。

```typescript
class TelegramMapper {
  toUnified(raw: any): UnifiedMessage {
    return {
      id: crypto.randomUUID(),
      channel: 'telegram',
      sender: {
        id: String(raw.from.id),
        name: raw.from.first_name,
        isBot: raw.from.is_bot
      },
      content: {
        type: raw.photo ? 'image' : 'text',
        text: raw.text || raw.caption,
        mediaUrl: raw.photo ? raw.photo[raw.photo.length - 1].file_id : undefined
      },
      timestamp: raw.date * 1000, // 秒转毫秒
      metadata: {
        conversationId: String(raw.chat.id),
        raw: raw
      }
    };
  }
}
```

### ChannelAdapter：Agent 的「万能插座」

> [!note] Mapper 与 Adapter 的职责分离
> - **Mapper**：只负责数据格式转换，是「无状态」纯函数（转换头）。
> - **Adapter**：负责连接管理、错误恢复、心跳检测、重试等「有状态」生产级问题（插座本体：供电稳定 / 过载保护 / 漏电检测）。

Adapter 三大核心职责：

| 职责 | 说明 |
|---|---|
| 协议转换 | `UnifiedMessage` 与平台原生协议（MTProto / Signal 等）互转 |
| 连接管理 | 维护长连接心跳、处理 Webhook 握手 |
| 错误处理 | 捕获平台限流（Rate Limit）、Token 失效等异常 |

### 状态机与自愈机制

> [!warning] 永不掉线的关键
> 连接因网络波动断开时，Adapter 自动进入 `Reconnecting` 状态并启动**指数退避（Exponential Backoff）**：第 1 次 1s、第 2 次 2s、第 3 次 4s……**最大间隔 60s**（防止对平台服务器造成 DDoS）。

### AdapterRegistry：适配器注册中心

> [!note] 开闭原则（OCP）的体现
> 所有适配器启动时注册到统一 Registry——对扩展开放（新增平台）、对修改关闭（核心不变）。三大好处：**动态发现**（运行时查询支持的平台）、**统一调度**（路由层通过 Registry 取 Adapter）、**热插拔**（新增平台只注册、不改核心）。

```typescript
class AdapterRegistry {
  private adapters = new Map<string, ChannelAdapter>();
  register(adapter: ChannelAdapter) {
    this.adapters.set(adapter.channel, adapter);
  }
  async send(msg: UnifiedMessage) {
    const adapter = this.adapters.get(msg.channel);
    if (!adapter) throw new Error(`未找到渠道 ${msg.channel} 的适配器`);
    return await adapter.send(msg);
  }
}
```

### 7 层路由引擎：基于模型的智能分发

> [!note] 路由只关心 UnifiedMessage
> 路由引擎不再关心消息来自哪个平台，只看 `metadata` 决策，保证「微信或 Telegram 发图片，触发的都是同一个图片处理逻辑」。三种典型路由：
> - **会话路由**：用 `conversationId` 锁定多轮对话上下文。
> - **权限路由**：检查 `sender.id` 是否在管理员白名单。
> - **功能路由**：按 `content.type`（如 image）分发给视觉识别插件。

### 实战：跨境电商双平台接入

完整链路：**原始消息 → Adapter 接收 → Mapper 转换 → UnifiedMessage → 路由分发 → Agent 处理**。Agent 核心代码完全不感知平台差异。

```typescript
async function startEcommerceAgent() {
  const registry = new AdapterRegistry();
  // 1. 接入微信适配器
  registry.register(new WeChatAdapter({
    appId: process.env.WECHAT_ID,
    token: process.env.WECHAT_TOKEN
  }));
  // 2. 接入Telegram适配器
  registry.register(new TelegramAdapter({
    botToken: process.env.TG_BOT_TOKEN
  }));
  // 3. 统一处理逻辑
  const onMessage = async (msg: UnifiedMessage) => {
    console.log(`收到来自 ${msg.channel} 的消息: ${msg.content.text}`);
    // 业务逻辑：所有平台共享退款查询功能
    if (msg.content.text?.includes('退款')) {
      const response = await refundService.query(msg.sender.id);
      await registry.send({
        ...msg,
        content: { type: 'text', text: response }
      });
    }
  };
  // 启动所有连接
  await Promise.all([...registry.values()].map(a => a.connect(onMessage)));
}
```

### 总结与权衡

| 权衡点 | 说明 |
|---|---|
| 适配器维护成本 | 业务逻辑统一了，但每个平台 API 升级仍需更新对应 Adapter——用「适配层复杂度」换「核心逻辑简洁性」 |
| 信息损失风险 | 归一化求「最大公约数」，平台特有功能（如 Discord 复杂嵌入卡片）可能丢细节 |
| 性能开销 | 多层转换 + 状态机带来毫秒级延迟，对话场景通常可接受 |

### 思考题

> [!question] 自测与讨论
> 1. 为什么需要统一消息模型？（解决多平台维护噩梦）
> 2. Mapper 与 Adapter 的职责边界？（数据转换 vs 连接管理）
> 3. 如何新增一个平台接入？（实现 Mapper + Adapter + 注册）
> 4. 延伸：未来能否让 LLM 直接担任「适配器」，用自然语言生成各平台 API 调用载荷？

---

## 04｜三层架构与执行流程总览：Agent 如何完成感知-思考-行动循环？

> [!abstract] 本讲主线
> **Agent Loop** 是 Agent 的「心跳」：感知当前状态 → 思考下一步 → 执行并观察，循环直到 LLM 自主判定任务完成。它与普通 LLM 调用的本质区别是**循环由 LLM 自主控制**。**OpenClaw** 把 Loop 拆成**外层（重试容错）/ 中层（单次准备）/ 内层（事件处理）**三层，并用**双重队列**解决并发，用 **Usage 累计器**精确计量 Token。

> [!tip] 本讲定位
> 本讲是「感知-思考-行动」循环的全局概念模型，是 05（七重容错）、06（单次 LLM 尝试）、07（事件流处理）三讲的总纲。务必先吃透三层职责边界。

### Agent Loop 是什么：从「单次调用」到「自主循环」

- **普通 API 调用**：发送 → 等待 → 获得回复 → 结束，控制权在调用方。
- **Agent Loop**：以「帮我分析销售数据并生成可视化报告」为例，内部可能经历 6 轮迭代（读 CSV → 清洗 → 算指标 → 重清洗 → 绘图 → 整合报告）。**每一轮结束时由 LLM 判断：完成没？继续吗？下一步做什么？**

> [!note] 三个关键特征（即 [[ReAct]] 范式核心）
> 1. **多轮执行**：LLM 自主决定是否继续循环。
> 2. [[工具调用]]：可搜索、执行代码、生成文件。
> 3. **自主终止判断**：循环终止由 LLM 决定，而非调用方。
> 三者共同构成 Reasoning + Acting 交替的 [[ReAct]] 范式。

### 为什么需要分层（关注点分离）

> [!warning] 不分层会成「意大利面条」
> 若把重试、工具注册、Prompt 构建、流式处理、错误恢复全写进一个函数，改重试策略可能误伤事件处理逻辑。**OpenClaw** 用**关注点分离（SoC）**把 Loop 拆三层：大脑（外层，战略决策）/ 脊髓（中层，协调执行）/ 神经末梢（内层，实时感知）。

### 三层架构详解

| 层 | 函数 / 文件 | 核心职责（回答的问题） | 关键能力 |
|---|---|---|---|
| **外层** | `runEmbeddedPiAgent()` / `run.ts`（约 1708 行） | **「失败怎么办？」** 不关心 LLM 怎么调，只管下层报错后的恢复策略 | 实现**七重容错**（Auth 刷新 / 上下文压缩 / Profile 轮换 / 模型降级等，见 05 讲） |
| **中层** | `runEmbeddedAttempt()` / `attempt.ts`（约 2923 行） | **「一次调用准备什么？」** | 注册工具、构建 System Prompt、清理会话历史、适配不同 Provider API 格式 |
| **内层** | `subscribeEmbeddedPiSession()` / `pi-embedded-subscribe.ts` + 5 个 handlers | **「LLM 说话时发生了什么？」** | 实时解析每个 token（思考 or 回复？是否触发工具？如何分块推送）；处理 **10 种事件类型**、维护 **40+ 状态字段** |

> [!note] 分层优势
> - **可维护性**：改重试策略不影响事件处理。
> - **可测试性**：每层可独立单测。
> - **可扩展性**：新增 Provider 只需在中层加适配器。

### 入口机制：双重队列嵌套

> [!note] 生产环境的并发挑战
> ① 同一会话竞态（消息 A 未处理完 B 就开始，会话历史混乱）；② 全局资源耗尽（并发涌入耗尽 API 额度 / 系统资源）。

| 队列 | 位置 | 作用 |
|---|---|---|
| **Session 队列**（内层） | 每会话独立 | 保证同一会话**串行**执行，避免历史被并发写入 |
| **Global 队列**（外层） | 全局门禁 | 控制最大并发数，满则新请求等待，防资源耗尽 |

> [!tip] 比喻记忆
> 像医院挂号：Session 队列保证每个患者按顺序看病，Global 队列控制同时就诊人数不超诊室容量——「先取全局许可，再进会话队列」。

```typescript
// 双重队列的逻辑简化示意
async function runAgentLoop(sessionId: string, message: string) {
  // 第一层：获取全局并发许可
  await globalQueue.acquire();
  try {
    // 第二层：在Session队列中串行执行
    await sessionQueues.get(sessionId).run(async () => {
      await executeAgentLoop(sessionId, message);
    });
  } finally {
    globalQueue.release();
  }
}
```

> [!warning] 易错点：长任务会阻塞「同一会话」
> 读者问：30 分钟长任务是否阻塞该用户其他会话？作者答：同一窗口（同一 Session）内对话是**串行的、会阻塞**；不同窗口（不同 Session）只看 Global 队列容量，互不阻塞。优化方向是对长任务做「出队 + 反馈用户是否继续」。

### 模型异步解析与默认值体系

- **`resolveModelAsync()`**：动态确定用哪个 Provider（Anthropic / OpenAI / Ollama）、哪个模型版本、API Key 是什么；**该过程可被插件 **Hook** 介入**——插件可据用户身份切模型、据任务类型选 Provider、运行时覆盖默认配置。

```typescript
async function resolveModelAsync(context: AgentContext) {
  let model = defaults.model;
  let provider = defaults.provider;
  if (context.profile?.model) { model = context.profile.model; }   // Profile 级覆盖
  const hookResult = await hooks.trigger('before_model_resolve', { model, provider, context });
  return hookResult ?? { model, provider };
}
```

- **`defaults.ts`**：系统「出厂设置」，提供默认值；「默认值 + 多级覆盖」= 开箱即用 + 灵活定制。

### Usage 累计器：精确计量 Token 消耗

> [!note] 为什么区分「累计」与「最后一次」
> 多轮执行中 Input / Output Token 统计逻辑不同，否则会**重复计算历史 Input** 导致统计远超实际。

| Token 类别 | 统计方式 | 原因 |
|---|---|---|
| **Output Token** | **累加**所有轮次 | 每一轮 LLM 都产生新输出 |
| **Input Token** | 只记**最后一次** | 会话历史会累积，最后一次 Input 已包含之前所有内容 |

```typescript
interface UsageAccumulator {
  totalOutputTokens: number;        // 累计值（Output）
  totalCacheCreationTokens: number;
  lastInputTokens: number;          // 最后一次值（Input）
  lastCacheReadTokens: number;
}
function updateUsage(accumulator, currentUsage) {
  accumulator.totalOutputTokens += currentUsage.outputTokens;        // 累加
  accumulator.totalCacheCreationTokens += currentUsage.cacheCreationTokens;
  accumulator.lastInputTokens = currentUsage.inputTokens;            // 覆盖
  accumulator.lastCacheReadTokens = currentUsage.cacheReadTokens;
}
```

> [!warning] 读者易混点
> 有读者困惑「每次都把历史输入输出交给 LLM，为何 Input 只统计最后一次」。答：历史确实每轮都送 LLM（且更可能命中缓存、消耗更低），但**计量**时最后一次 Input 已涵盖全部历史，累加会重复，故只取最后一次值。

### 总结：Agent Loop 的概念闭环

1. **本质**：LLM 自主控制的「思考-行动-观察」循环，具多轮 / 工具调用 / 自主终止三特征。
2. **三层架构**：外层重试容错、中层单次准备、内层事件处理。
3. **双重队列**：Session 串行 + Global 控并发。
4. **模型解析**：`resolveModelAsync()` 动态解析 + Hook 介入，`defaults.ts` 多级覆盖。
5. **Usage 累计器**：累计值 vs 最后一次值，精确计量。

### 思考题

> [!question] 自测与讨论
> 1. 架构设计：新增「执行超 10 轮未完成自动通知用户是否继续」功能，应在哪层实现？——社区共识：**外层**（最外层负责判断任务是否结束、据上次结果制定下一步计划，需做失败策略处理）。
> 2. 并发设计：30 分钟长任务是否阻塞用户其他会话？如何优化？——同 Session 串行会阻塞；跨 Session 看 Global 容量；可长任务出队并反馈用户。

---

## 05｜核心重试循环与七重容错策略：生产级 Agent 系统如何实现渐进式降级？

> [!abstract] 本讲主线
> **OpenClaw** 外层 `run.ts` 的核心是 **while 重试循环**（Agent 的「心脏起搏器」），其容错内核是**七重容错策略**，遵循「**代价递增 / 渐进式降级**」原则：先试零成本方案，无效再逐级加码，直到全面妥协的模型 Fallback。每种策略都内置**断路器**终止条件，防止无限循环。

> [!tip] 本讲定位
> 这是整门课「健壮性内核」的总纲，是用户最关心的**核心循环 / 重试机制 / 渐进式降级**所在。重点记住 `maxAttempts = 24 + profileCount×8`、七策略的**代价递增排序**与各自终止条件。

### 重试循环骨架（run.ts 的「心脏起搏器」）

外层只关心两件事：**成功就返回，失败就想办法恢复**——不关心 LLM 怎么调、Prompt 怎么建。

```typescript
async function runEmbeddedPiAgent(context: AgentContext) {
  let attemptCount = 0;
  const maxAttempts = calculateMaxAttempts(context.profiles);
  while (attemptCount < maxAttempts) {
    try {
      const result = await runEmbeddedAttempt(context);   // 调用中层单次尝试
      if (result.completed) return result;                 // 成功完成，退出
      attemptCount++;                                      // LLM 决定继续下一轮
    } catch (error) {
      const recovery = await handleError(error, context);   // 按错误类型选恢复策略
      if (recovery.shouldRetry) { attemptCount++; continue; }
      else throw error;                                    // 不可恢复，上抛
    }
  }
  throw new MaxAttemptsExceededError();
}
```

### 动态重试上限：与 Profile 数量挂钩

> [!note] 公式
> `maxAttempts = 24 + profileCount × 8`，结果**限制在 [32, 160]** 区间。
> 原理：更多 Profile（API Key） = 更多「备用弹药」，一个 Key 被限流可切另一个继续，容错空间更大，自然允许更多重试。

### 七重容错策略详解（按代价递增排列）

> [!warning] 易错点：是「错误类型匹配」还是「优先级」？
> 读者质疑：标题说「七层降级按优先级」，但实际是按错误类型进对应策略，为何有优先级？作者澄清：**七重策略本身是按「代价从小到大」排成 if 链**——同一错误只进对应分支，但整体排列体现「先试便宜的，不行再升级」；并非所有错误都从策略一走起。

| # | 策略 | 触发条件（错误判断函数） | 原理 | 代价 | 终止条件（断路器） |
|---|---|---|---|---|---|
| 1 | **Runtime Auth 自动刷新** | `isAuthAssistantError` + 配了 Runtime Auth | 令牌过期前 **5 分钟**主动刷新；`refreshInFlight` 时等待刷新完成再重试 | **零成本**（不丢信息、不改模型行为） | 无法刷新则跳过 |
| 2 | [[上下文压缩]] | `isLikelyContextOverflowError` 且 `compactAttempts < 3` | 调 `contextEngine.compact()` 用 LLM 摘要历史；`preserveRecent:5`、`summaryMaxTokens:2000` | 信息损失（旧细节模糊） | **最多 3 次** |
| 3 | **工具结果截断** | 压缩达 3 次仍溢出 + `sessionLikelyHasOversizedToolResults` | 截断巨量工具输出（`maxResultLength:50000`，头 30% + 尾 20%，中间标 `[truncated]`） | 更多信息损失（直接丢原始数据） | 无该大结果则跳过 |
| 4 | **Profile 轮换** | `isAuthOrRateLimitError`（401/429） | 标记当前 Profile 失败（`cooldown:15min`），切下一个可用 Profile | 资源切换（消耗备用额度） | **Profile 耗尽**即停 |
| 5 | **Thinking 降级** | `isThinkingLevelNotSupportedError` | 推理深度 `high→medium→low→off` 逐级降 | 功能妥协（推理质量下降） | 降到 `off` 即停 |
| 6 | **Overload 指数退避** | `isOverloadError`（503） | 初始 **250ms**，每次翻倍，**上限 1500ms**，加 **20% Jitter** 防惊群 | 时间成本（响应延迟增加） | 达最大延迟后停 |
| 7 | **模型 Fallback** | 上述全无效 + 配了备选模型 | 抛 `FailoverError`，外层 Fallback 链捕获后切完全不同模型（Claude→GPT-4 / 云端→Ollama）重跑 | **全面妥协**（能力/成本/延迟/风格突变） | 备选模型耗尽 |

#### 关键代码片段

```typescript
// 策略1：Auth 刷新（零成本，排第一）
if (isAuthAssistantError(error) && context.runtimeAuth) {
  if (context.runtimeAuth.refreshInFlight) { await context.runtimeAuth.waitForRefresh(); return { shouldRetry: true, strategy: 'auth_refresh' }; }
  if (canRefreshToken(context.runtimeAuth)) { await context.runtimeAuth.refresh(); return { shouldRetry: true, strategy: 'auth_refresh' }; }
}
// 策略2：上下文压缩（最多3次）
if (isLikelyContextOverflowError(error) && compactAttempts < 3) {
  await context.contextEngine.compact({ session: context.session, preserveRecent: 5, summaryMaxTokens: 2000 });
  compactAttempts++; return { shouldRetry: true, strategy: 'context_compact' };
}
// 策略4：Profile 轮换（15min 冷却）
if (isAuthOrRateLimitError(error)) {
  markProfileFailed(context.currentProfile, { reason: error.code, cooldownMinutes: 15 });
  const nextProfile = advanceAuthProfile(context.profiles);
  if (nextProfile) { context.currentProfile = nextProfile; return { shouldRetry: true, strategy: 'profile_rotation' }; }
}
// 策略5：Thinking 降级映射
const fallbackMap = { high:'medium', medium:'low', low:'off', off:null };
// 策略6：指数退避（250ms→翻倍→1500ms，20% jitter）
let delay = Math.min(250 * Math.pow(2, overloadRetryCount), 1500);
const jitter = delay * 0.2 * (Math.random() - 0.5) * 2;
await sleep(Math.floor(delay + jitter)); overloadRetryCount++;
// 策略7：模型 Fallback（最后手段，抛 FailoverError 交外层链捕获）
throw new FailoverError({ originalError: error, fallbackTo: fallbackModel, message: `...falling back to ${fallbackModel.name}` });
```

> [!note] 读者追问：为何前几种容错没有指数退避？
> 答：Auth 刷新 / 压缩 / Profile 轮换都是**便宜且快速**的本地操作，无需退避；只有**服务端过载（503）**时才需退避——因为立即重试只会加剧拥堵（惊群效应），故策略 6 单独引入指数退避 + Jitter。

### 设计哲学：渐进式降级与断路器

> [!note] 三大支柱
> 1. **渐进式降级（代价递增）**：先试便宜的、不行再升级，确保以最小代价解决问题。
> 2. **断路器（Circuit Breaker）**：每种策略都有明确终止条件，防止无限重试死循环：上下文压缩 ≤3 次、Profile 耗尽即停、Thinking 降到 off 即停、指数退避达 max 即停、**总重试 32–160 次硬上限**。
> 3. **可观测性**：`isAuthAssistantError` / `isLikelyContextOverflowError` / `isOverloadError` 等分类函数既驱动恢复策略，也为监控告警提供基础（不同错误类型设不同阈值）。

### 思考题

> [!question] 自测与讨论
> 1. 策略排序：部署在网络不稳定边缘环境、常遇超时，如何调整七重优先级？是否新增专门策略？——社区：会把**上下文压缩、降级 Thinking**等提优先级，并增加「响应超时重试机制」。
> 2. 断路器：对话普遍很长、3 次压缩后仍常溢出，如何提高上限？提高上限是否好？还有其他思路？——盲目提高上限会丢失过多信息；应结合**工具结果截断**、**更长保留近期轮次**、或增大 `summaryMaxTokens`。

---

## 06｜单次 LLM 尝试的完整流程：从工具注册开始发生了什么？

> [!abstract] 本讲主线
> 中层 `attempt.ts`（约 2923 行）是「发射前检查清单」：一次 LLM 调用前要经过**工具注册（建 Sandbox 边界 + 工厂注册 20+ 工具）→ 七级策略管道过滤 → 参数化 System Prompt 六组件 → 五步历史清理 → StreamFn 九层 Provider 适配 → 8+ Hook 点**，最后才 `session.prompt()` 真正发往 LLM。

> [!tip] 本讲定位
> 这是 04 讲「中层」的展开。重点掌握**七级策略过滤的优先级顺序**、**五步历史清理各自解决的问题**、**StreamFn 为何要九层包装**。

### 工具注册：定义 Agent 的能力边界

> [!note] 第一步为什么是工具注册
> 必须先回答「Agent 能做什么」——没注册工具的 Agent 只会说不会做；注册了文件读写 / 代码执行 / 网页搜索等才「知行合一」。

- **Sandbox 环境解析**：`resolveUserPath()` 先解析工作目录、建立安全边界（`workspaceRoot` / `allowedPaths` / `deniedPaths`），Agent 只能在指定「房间」内活动，不能进「禁区」。

```typescript
const sandboxConfig = await resolveUserPath({
  workspaceRoot: '/usr/local/app/workspace',
  allowedPaths: ['/usr/local/app/workspace/**'],
  deniedPaths: ['/etc/**', '/root/**', '**/.env']
});
```

- **工厂集中注册**：`createOpenClawCodingTools()` 注册 20+ 工具，集中管理便于审计，且支持按场景动态调整（如「只读模式」自动排除写入类工具）。
- **类型体系与错误分类**：所有工具遵循 `AnyAgentTool` 接口；错误被精细分类——**400 可修复**（LLM 可调参数重调）、**403 不可逾越**（权限限制，绝不应绕过）。

### 工具策略管道：七级过滤的责任链

> [!note] 责任链模式（漏斗，粒度由粗到细）
> 工具须依次通过多级关卡，全部通过才进入 LLM 可用列表。优先级从高到低：

```
工具 → Profile策略 → Provider Profile策略 → 全局策略
     → 全局Provider策略 → Agent策略 → Agent Provider策略
     → 群组策略 → 最终可用工具列表
```

- **前置过滤 + Schema 归一化**：进七级管道前先处理特殊场景；归一化修复不同 Provider 对 JSON Schema 的格式差异（如 Gemini 要求特定字段顺序）。
- **典型过滤规则**：
  - 消息通道过滤：语音（voice）通道禁用 TTS 工具，避免重复朗读。
  - 模型能力过滤：模型内置搜索（如部分 Claude）则自动禁用自定义 `web_search`，防冲突。
  - 权限标记：`Owner-Only` 工具（如 `exec`）仅会话所有者可用。

### System Prompt 参数化构建

> [!warning] 动态 Prompt 而非静态
> Agent 系统中可用工具 / 用户身份 / 执行环境都变，写死的 Prompt 无法适应。**OpenClaw** 把 System Prompt **分解为六个独立组件**，运行时动态组装（每个组件可独立修改、测试，并支持 Plugin 扩展）。

| 六组件 | 内容 |
|---|---|
| `buildBaseIdentity` | Agent 基础身份 |
| `buildRuntimeContext` | 运行时环境 |
| `buildToolDeclarations` | 工具声明 |
| `buildChannelCapabilities` | 通道能力 |
| `buildSkillInjections` | 技能注入 |
| `buildPluginExtensions` | 插件扩展 |

```typescript
function buildSystemPrompt(context: AttemptContext): string {
  const parts = [
    buildBaseIdentity(context.agent),
    buildRuntimeContext(context.environment),
    buildToolDeclarations(context.availableTools),
    buildChannelCapabilities(context.channel),
    buildSkillInjections(context.skills),
    buildPluginExtensions(context.plugins)
  ];
  return parts.filter(Boolean).join('\n\n');
}
```

### Session 管理与历史清理管道（五步）

> [!note] 为什么要清理
> 原始历史常「脏」：格式不统一、工具调用未闭合（`tool_use` 无 `tool_result`）、长度超限。直接传会降质或导致 API 报错。五步管道：

1. **格式清理**：不同来源消息统一转 `UnifiedMessage`（如 WhatsApp / CLI 各异 → 标准结构）。
2. **轮次校验**：检查 `user → assistant → user → assistant` 严格交替，发现连续同角色则合并或插占位。
3. **截断处理**：接近上下文上限时**保头保尾**（保留最早几轮背景 + 最新几轮上下文），中间截断或摘要。
4. **配对修复**：为每个未闭合 `tool_use` 插入「超时 / 中断」结果消息，避免 LLM 困惑。
5. **最终组装**：清理后历史 + System Prompt + 当前消息 → 完整请求 payload。

```typescript
async function cleanSessionHistory(rawHistory: Message[]): Promise<Message[]> {
  let messages = rawHistory;
  messages = formatCleanup(messages);      // Step 1
  messages = validateTurns(messages);       // Step 2
  messages = truncateIfNeeded(messages);    // Step 3
  messages = repairToolPairs(messages);     // Step 4
  return messages;                          // Step 5 组装
}
```

### StreamFn 多层适配：抹平 Provider 差异

> [!note] 九层适配器「洋葱结构」
> LLM 市场碎片化（Claude / GPT / Gemini / Ollama API 格式、认证、流式各异）。`StreamFn` 用**多层适配器**封装所有差异，对上层暴露统一接口。每层可独立开发/测试/替换——支持新 Provider 只需在最内层加执行器，外层适配逻辑完全复用。

### Plugin Hook：全生命周期的扩展点

单次尝试关键节点暴露 **8+ 个 Hook 点**，开发者可注入自定义逻辑（从日志记录到 A/B 测试），不改核心代码。

### 总结：准备链条完整图景

1. 工具注册：Sandbox 边界 + 20+ 工具工厂 + `AnyAgentTool` 类型体系。
2. 策略管道：七级过滤（责任链）确保权限精确。
3. Prompt 构建：六组件动态组装。
4. 历史清理：五步管道保干净合规。
5. Provider 适配：九层 StreamFn 抹平差异。
6. Hook 扩展：8+ 关键节点 Plugin 介入。

### 思考题

> [!question] 自测与讨论
> 1. 策略设计：「试用模式」每天限 10 次 `exec`，应在七级管道哪级实现？记录哪些状态？——社区共识：**Profile 策略层**；记录用户 id、时间、调用次数（如 Redis ZSet：key=用户id、时间戳排序、调用为 value，调用前统计时限内次数判断）。
> 2. 历史管理：「配对修复」为未闭合 `tool_use` 插超时结果，但若工具（30s 代码执行）仍在跑会否出问题？——社区：可临时记录工具返回，下轮请求补上（加标记说明是候补结果），但可能导致上下文对不上。

---

## 07｜事件驱动的流式处理与状态管理：如何实现 Thinking 解析和状态处理？

> [!abstract] 本讲主线
> 内层 `subscribeEmbeddedPiSession()` 是 Agent 的「神经系统」：实时解析 LLM 每个 token。核心是**六模块关注点分离**、**10 种事件类型**、**有状态的 Thinking 标签跨 Delta 状态机（**stripBlockTags**）**、**Block 分块发送 + 消息去重**，以及贯穿全程的 **40+ 字段状态对象 `EmbeddedPiSubscribeState`**。

> [!tip] 本讲定位
> 这是 04 讲「内层」的展开，也是用户重点关心的**事件驱动流式处理 / Thinking 解析 / 状态管理**。务必吃透「标签被切断」的状态机解法与状态对象的分组。

### 事件处理架构：六模块的关注点分离

> [!note] 单一职责拆分
> 流式场景复杂度高，OpenClaw 把事件处理拆成 6 个模块：入口（`subscribeEmbeddedPiSession`）、中央分发（`handlers.ts`）、消息（`handlers.messages.ts`）、工具（`handlers.tools.ts`）、生命周期（`handlers.lifecycle.ts`）、类型（`handlers.types.ts`）。

```typescript
export async function subscribeEmbeddedPiSession(session, options) {
  const state = initializeState(options);          // 1. 初始化状态对象（40+字段）
  session.on('event', (event) => {                 // 2. 订阅流式输出
    handleEvent(event, state, options);             // 3. 路由到分发中心
  });
  return { state, cancel: () => session.cancel() };  // 4. 返回控制句柄
}
```

`handlers.ts` 用 `switch/case` 把事件分到三组：

```typescript
switch (event.type) {
  case 'agent_start': case 'agent_end':
  case 'auto_compaction_start': case 'auto_compaction_end':
    handleLifecycleEvent(event, state, options); break;        // 生命周期组
  case 'message_start': case 'message_update': case 'message_end':
    handleMessageEvent(event, state, options); break;          // 消息组
  case 'tool_execution_start': case 'tool_execution_update': case 'tool_execution_end':
    handleToolEvent(event, state, options).catch(() => {}); break; // 工具组（静默捕获）
}
```

### 十种事件类型（三个功能组）

> [!note] 消息组是频率最高的
> `message_update` 承载每个 token，细分为 **6 个子类型**：`thinking_start` / `thinking_delta` / `thinking_end`（思考过程）与 `text_start` / `text_delta` / `text_end`（正式回复）。分流让系统可对思考与正式回复采取不同策略（如只展示最终回复）。

> [!warning] 工具事件为何 `.catch(() => {})` 静默捕获
> 两个原因：① **不阻塞主事件循环**——工具执行（读写文件、网络请求）可能耗时，同步等会卡 UI；② **防流崩溃**——工具失败常见，若上抛会导致整个事件订阅中断；静默捕获后文本流仍能继续（仿神经系统：肢体受伤大脑仍处理其他感知）。

### Thinking 标签流式解析：跨 Delta 的状态机

> [!warning] 工程难点：被切断的标签
> 流式返回的 delta 可能把 `<think>` / `</think>` 切在边界上（Delta1 `<thi` + Delta2 `nk>`），若对每 delta 独立匹配，`<thi` 和 `nk>` 会被当普通文本输出。

**解法：有状态的 `stripBlockTags()` 解析器**——跨 delta 维护状态机，「记住」上一 delta 结尾的未完成前缀。`BlockParserState` 含 `pendingTag`（暂存不完整前缀）、`thinking`、`inlineCode`。

```typescript
function stripBlockTags(delta: string, state: BlockParserState) {
  let output = ''; let i = 0;
  if (state.pendingTag) { delta = state.pendingTag + delta; state.pendingTag = ''; }
  while (i < delta.length) {
    if (delta[i] === '`') { state.inlineCode = !state.inlineCode; output += delta[i++]; continue; }
    if (state.inlineCode) { output += delta[i++]; continue; }       // 代码块内直接输出
    if (delta[i] === '<') {
      const remaining = delta.slice(i);
      if (remaining.startsWith('<think>')) { state.thinking = true; i += 7; continue; }
      if (remaining.startsWith('</think>')) { state.thinking = false; i += 8; continue; }
      if ('<think>'.startsWith(remaining) || '</think>'.startsWith(remaining)) {
        state.pendingTag = remaining; break;                        // 不完整前缀，暂存
      }
    }
    if (!state.thinking) output += delta[i];                         // thinking 中则过滤
    i++;
  }
  return { output, state };
}
```

**四步逻辑**：① **Pending 暂存**不完整前缀（如 `<thi`）入 `pendingTag` 不输出；② **Confirm/Release** 下个 delta 拼接，确认是标签则切 `thinking` 状态，否则作为普通文本释放；③ **Filter** `thinking=true` 时拦截所有文本不发给用户；④ **Code Detection** 用 `inlineCode` 追踪代码块边界，避免把代码里的 `<` 误判为标签。

### Block Reply 分块发送与消息去重

> [!note] 按语义边界分块
> 既不能等全生成完才发（用户久等），也不能每 token 发一次（代码块被撕碎）。`EmbeddedBlockChunker` 按段落边界（`\n\n+`）切分，保留最后可能不完整的段，结束 `flush` 残余。

```typescript
class EmbeddedBlockChunker {
  private buffer = '';
  push(delta: string): string[] {
    this.buffer += delta;
    const paragraphs = this.buffer.split(/\n\n+/);
    this.buffer = paragraphs.pop() || '';        // 保留最后一个（可能不完整）
    return paragraphs.filter(p => p.trim()).map(p => p.trim());
  }
  flush() { const r = this.buffer.trim(); this.buffer = ''; return r || null; }
}
```

> [!note] 消息去重（防重复）
> LLM 可能先经 `send_message` 工具发过一段，最终回复又重复。OpenClaw 用 `messagingToolSentTexts` 记录已发文本，最终回复时**归一化比较**（去空白差异），语义相同则跳过。

```typescript
function shouldSkipChunk(chunk: string, sentTexts: Set<string>): boolean {
  const normalized = chunk.replace(/\s+/g, ' ').trim();
  for (const sent of sentTexts) {
    if (normalized === sent.replace(/\s+/g, ' ').trim()) return true;
  }
  return false;
}
```

### 核心状态对象：EmbeddedPiSubscribeState（40+ 字段）

> [!note] 为什么需要这么多字段
> 流式处理是「时间轴上的数据处理」，需大量「记忆」：记住已收内容（缓冲）、当前状态（状态机）、已做事（去重）、进行中操作（工具追踪）。状态对象就是 Agent 的「短期记忆」。

| 字段组 | 关键字段 | 作用 |
|---|---|---|
| 文本收集组 | `deltaBuffer` / `blockBuffer` / `fullText` / `thinkingText` | 累积原始 delta、待分块缓冲、完整响应、思考内容 |
| Thinking 状态机组 | `blockState.thinking` / `inlineCode`、`partialBlockState.pendingTag` | 状态机当前与待确认态 |
| Reasoning 模式组 | `showReasoning`、`reasoningStyle`('inline'\|'collapsed'\|'hidden')、`reasoningStarted/Ended` | 是否/如何展示推理 |
| 工具追踪组 | `currentToolId`、`toolExecutions`、`toolSummariesSent` | 追踪进行中工具与已发摘要 |
| 消息去重组 | `messagingToolSentTexts`、`pendingSendTexts`、`lastSentChunk` | 去重与发送追踪 |
| 压缩控制组 | `isCompacting`、`compactionPaused`、`queuedDuringCompaction` | 压缩期间事件排队 |

```typescript
interface EmbeddedPiSubscribeState {
  deltaBuffer: string; blockBuffer: string; fullText: string; thinkingText: string;
  blockState: { thinking: boolean; inlineCode: boolean };
  partialBlockState: { pendingTag: string };
  showReasoning: boolean; reasoningStyle: 'inline' | 'collapsed' | 'hidden';
  reasoningStarted: boolean; reasoningEnded: boolean;
  currentToolId: string | null; toolExecutions: Map<string, ToolExecution>;
  toolSummariesSent: Set<string>;
  messagingToolSentTexts: Set<string>; pendingSendTexts: string[]; lastSentChunk: string | null;
  isCompacting: boolean; compactionPaused: boolean; queuedDuringCompaction: AgentEvent[];
  // ... 更多字段
}
```

### 总结

1. 六模块架构：入口 / 分发 / 消息 / 工具 / 生命周期 / 类型，高内聚低耦合。
2. 十种事件：生命周期组 + 消息组（含 6 子类型）+ 工具组（异步 + 静默捕获）。
3. Thinking 解析：`stripBlockTags()` 跨 delta 状态机解决标签切断。
4. Block Reply 与去重：`EmbeddedBlockChunker` 语义分片 + 归一化去重。
5. 40+ 字段 `EmbeddedPiSubscribeState` 是事件处理的「记忆中枢」。

### 思考题

> [!question] 自测与讨论
> 1. 状态机：当前 `<think>` 仅支持一层嵌套，若需多层（`<think><deep_think>...</deep_think></think>`），如何改状态机？——需用**栈**代替单一 `thinking` 布尔，记录嵌套深度与各层状态。
> 2. 性能：单回复 10000 token 产生大量分片，如何优化 `EmbeddedBlockChunker`？——可动态调整分片粒度（如按句子/更大段落），或累积阈值批量发送，平衡实时性与分片数。

---

## 08｜四层记忆架构设计：如何构建完整的记忆系统骨架？

> [!abstract] 本讲主线
> Agent Loop 上下文在会话结束即**归零**（「金鱼脑」）。**OpenClaw** 的 Memory 系统用**四层架构**（数据源 Markdown → 处理 Embedding → 存储 SQLite-vec/FTS5 → 搜索混合检索）赋予 Agent **跨会话持久记忆**，并用三层继承的 `MemoryIndexManager` 组织代码。下讲打开「混合搜索 / MMR / 时间衰减」三个黑盒。

> [!warning] 版本漂移提醒（读者反馈）
> 多位读者指出本文的 `MemoryIndexManager` / 双层缓存工厂实现与**最新源码已有较大差异**，且记忆机制后续改动明显。本讲按课程发布版记录**架构思想与核心算法**，落地时请以当前源码为准。

### 动机：为什么需要 Memory

Agent Loop 每次循环结束，对话历史 / 推理 / 工具结果随会话关闭**归零**——像每天失忆的人。Memory 系统让其跨会话记住项目背景、技术偏好、团队成员。

### Memory 系统的六大挑战

| # | 挑战 | 说明 |
|---|---|---|
| 1 | 存储 | 数月/年累积（日 5000 字 → 年 180 万字），需可靠高效存储 + 复杂查询 |
| 2 | 检索 | 数十万条中毫秒级找相关，暴力遍历不可行 |
| 3 | 相关性 | 需语义理解（"性能问题" ↔ "React 渲染优化" 无共同词） |
| 4 | 多样性 | 避免前 10 条 8 条说同一事，浪费上下文窗口 |
| 5 | 时效性 | 3 月前决策可能过时，近期记忆应权重更高 |
| 6 | 隐私 | 含商业机密，坚持 **Local-First**，数据留本地 |

### 四层架构设计

| 层 | 职责 | 关键组件 |
|---|---|---|
| **L1 数据源层** | 记忆从哪来 | `MEMORY.md`（常青记忆，不受时间衰减）+ `memory/YYYY-MM-DD.md`（每日会话日志，Memory Flush 自动生成）|
| **L2 处理层** | 文本→向量 | 多 Embedding 引擎；`auto` 模式按 **local → openai → gemini → voyage** 自动尝试，智能降级 |
| **L3 存储层** | 持久化 | SQLite + `sqlite-vec`（余弦相似度 / ANN）+ `FTS5`（内置全文检索，BM25 排序）|
| **L4 搜索层** | 检索编排 | 混合搜索 = 向量 + 关键词；含加权合并（默认 0.7/0.3）、时间衰减、MMR 去重（下讲展开）|

> [!note] 为什么选 SQLite 而非专用向量库
> 答案仍是 Local-First：单文件、免启服务，完美契合本地部署。

### Memory Manager 三层类继承体系

```text
MemoryManagerSyncOps        ← 底层：数据库生命周期、chokidar 文件监控、同步协调（dirty）
      ↓ extends
MemoryManagerEmbeddingOps   ← 中间层：批量嵌入、embedding_cache、降级为纯 FTS
      ↓ extends
MemoryIndexManager          ← 顶层：search() 入口、策略编排、status()
```

- **底层 SyncOps**：建表/建索引/关连接；`chokidar` 监听 `memory/`；变更置 `dirty=true` 触发增量索引。
- **中间层 EmbeddingOps**：文本分块批量调用 Embedding API；向量存 `embedding_cache` 表避免重算；嵌入不可用则降级纯 FTS。
- **顶层 IndexManager**：`search(query, options)` 唯一入口；编排混合搜索 / MMR / 时间衰减；`status()` 返回索引状态。

### 核心类 MemoryIndexManager：关键字段与设计决策

```typescript
protected readonly cfg: OpenClawConfig;
protected readonly agentId: string;
protected readonly settings: ResolvedMemorySearchConfig;
protected provider: EmbeddingProvider | null;   // 可为 null → 纯关键词降级
protected db: DatabaseSync;
protected readonly vector: { enabled: boolean; available: boolean | null };
protected watcher: FSWatcher | null = null;    // chokidar
protected dirty: boolean = false;              // 懒同步标志位
private syncing: Promise<void> | null = null;  // 同步互斥锁
```

> [!note] 三个设计决策
> 1. **provider 可为 null**：无嵌入服务也能跑，退化为纯关键词搜索。
> 2. **dirty 懒同步**：文件变更不立即索引，下次搜索前批量处理。
> 3. **syncing 互斥锁**：防并发搜索触发重复同步。

### 双层缓存工厂方法 `get()`

必须通过静态 `get()` 获取实例，解决单例共享 + 并发安全。若无第二层缓存，连续 3 次请求会同时加载 3 个本地模型 → 内存爆炸；有 `INDEX_CACHE_PENDING` 后，后续请求等待同一 Promise。

```typescript
const INDEX_CACHE = new Map<string, MemoryIndexManager>();              // 已创建实例
const INDEX_CACHE_PENDING = new Map<string, Promise<MemoryIndexManager>>(); // 创建中 Promise
static async get(cfg, agentId, options?) {
  const cacheKey = `${cfg.configHash}:${agentId}`;   // 含 configHash，防配置热更新失败
  if (!options?.forceRefresh) { const c = INDEX_CACHE.get(cacheKey); if (c) return c; }
  const pending = INDEX_CACHE_PENDING.get(cacheKey); if (pending) return pending;
  const creationPromise = (async () => {
    try {
      const provider = await createEmbeddingProvider(cfg);
      const instance = new MemoryIndexManager(cfg, agentId, provider);
      await instance.initialize();
      INDEX_CACHE.set(cacheKey, instance); return instance;
    } finally { INDEX_CACHE_PENDING.delete(cacheKey); }
  })();
  INDEX_CACHE_PENDING.set(cacheKey, creationPromise);
  return creationPromise;
}
```

> [!warning] 读者补充：懒同步的真实行为
> 实际是「定时同步 + 检索前触发」双机制，且检索前触发是**异步不阻塞主线程**（`void this.sync({reason:"search"})`），即**本次检索仍用旧索引数据**，并非严格先同步再查。

### search() 八步流程

```typescript
async search(query, options = {}) {
  if (this.dirty) { await this.sync(); this.dirty = false; }        // Step1 会话预热
  const cleanedQuery = cleanQuery(query);                            // Step2 参数确定
  if (!cleanedQuery) return [];
  const minScore = options.minScore ?? 0.3;
  const maxResults = options.maxResults ?? 20;
  const useHybrid = this.provider !== null && this.vector.available === true; // Step3 模式分支
  if (!useHybrid) return this.ftsOnlySearch(cleanedQuery, maxResults, minScore); // 降级纯FTS
  const keywordResults = this.executeKeywordSearch(buildFtsQuery(cleanedQuery), maxResults * 2); // Step4 BM25
  const queryEmbedding = await this.provider!.embedQuery(cleanedQuery);                        // Step5 向量
  const vectorResults = this.executeVectorSearch(queryEmbedding, maxResults * 2);
  const merged = await mergeHybridResults({                          // Step6 混合合并
    vector: vectorResults, keyword: keywordResults,
    vectorWeight: 0.7, textWeight: 0.3, mmr: this.settings.mmr, temporalDecay: this.settings.temporalDecay
  });
  let finalResults = merged.filter(r => r.score >= minScore);        // Step8 过滤与降级
  if (finalResults.length === 0 && keywordResults.length > 0) {      // 安全网：放宽到 0.5
    finalResults = keywordResults.filter(r => r.score >= minScore * 0.5).slice(0, maxResults);
  }
  return finalResults.slice(0, maxResults);
}
```

| Step | 动作 |
|---|---|
| 1 会话预热 | `dirty` 时触发增量索引 |
| 2 参数确定 | `cleanQuery`；`minScore` 默认 0.3，`maxResults` 默认 20 |
| 3 模式分支 | `useHybrid = provider!null && vector.available` |
| 4 关键词搜索 | BM25，多取 `maxResults*2` 供后续筛 |
| 5 向量搜索 | 生成 query 向量并检索 |
| 6 混合合并 | `mergeHybridResults`（0.7 向量 + 0.3 关键词，内含 MMR/时间衰减） |
| 7 后处理 | 时间衰减 + MMR 已在 merge 内完成 |
| 8 过滤降级 | `minScore` 阈值；为空则放宽到 0.5 取关键词兜底 |

### 总结与思考题

> [!question] 自测与讨论
> 1. **降级设计**：`provider=null` 时降级纯 FTS，好处是即使无 embedding 也能返回记忆内容；否则记忆检索全不可用，Agent 像失忆。
> 2. **缓存键**：用 `${configHash}:${agentId}` 而非仅 `agentId`——含 `configHash` 才能在配置热更新时失效旧缓存，否则一直用老配置。
> 3. **dirty 懒同步优缺点**：优点＝实现简单、免锁（守护线程同步）、降低 embedding 调用频率与成本、同步时可检测 `.md` 是否在更新避免脏数据；缺点＝数据不实时（牺牲时效换复杂度/成本/一致性）。

---

## 09｜混合搜索、MMR 去重与时间衰减：如何协作解决"准、不重、够新"？

> [!abstract] 本讲主线
> 打开上讲的三个黑盒：`mergeHybridResults`（**准**）、`mmrRerank`（**不重**）、`applyTemporalDecay`（**够新**）。**OpenClaw** 用**向量 0.7 + 关键词 0.3 双引擎**融合，BM25 负数 rank 经 `relevance/(1+relevance)` 归一化，MMR 用 **Jaccard + λ=0.7** 贪心去重保多样性，时间衰减用**指数模型（30 天半衰期）**让近记忆权重更高，`MEMORY.md` 常青记忆永不衰减。

> [!tip] 本讲定位
> 这是 08 讲 search() Step6 的展开。重点记住**三个算法的数学公式**与**各自的工程取舍**（如为何用 Jaccard 而非余弦）。

### 混合搜索：向量 + 关键词双引擎

> [!note] 为什么必须混合
> - **纯向量**：擅长语义（"如何部署" ≈ "怎么上线"），但专有名词 / 代码片段易失焦。
> - **纯关键词**：精确匹配强（搜 `MemoryIndexManager` 绝不漏），但无法理解同义表达。
> - 默认 **向量权重 0.7 + 关键词权重 0.3**——向量贡献语义主体，关键词作「精确锚点」。

- **向量路径**：优先用 `sqlite-vec` 的 `vec_distance_cosine()` 在 DB 层做 ANN；扩展不可用则降级 JS 层算余弦。距离转相似度：`similarity = 1 - distance/2`（`distance ∈ [0,2]` → `similarity ∈ [0,1]`）。
- **关键词路径**：FTS5 `MATCH` + `bm25()` 排名。`buildFtsQuery` 把自然语言查询转合法表达式。

```typescript
export function buildFtsQuery(raw: string): string | null {
  const tokens = raw.match(/[\p{L}\p{N}_]+/gu)?.map(t => t.trim()).filter(Boolean) ?? [];
  if (tokens.length === 0) return null;
  const quoted = tokens.map(t => `"${t.replaceAll('"', "")}"`);  // 双引号包裹防注入
  return quoted.join(" AND ");   // AND 连接，要求所有词都出现（提精度）
}
```

> [!warning] BM25 分数转换（负数 → (0,1)）
> SQLite `bm25()` 返回**负数**（越小越相关，-10 优于 -1），但混合加权需 (0,1) 分。公式：`relevance = -rank`，再 `score = relevance / (1 + relevance)`。

```typescript
export function bm25RankToScore(rank: number): number {
  if (!Number.isFinite(rank)) return 1 / (1 + 999);
  if (rank < 0) { const relevance = -rank; return relevance / (1 + relevance); }
  return 1 / (1 + rank);
}
// bm25RankToScore(-10) ≈ 0.909（高）  bm25RankToScore(-1)=0.5  bm25RankToScore(-0.1)≈0.091（低）
```

### 混合合并五步流程 mergeHybridResults

```text
Step1 按 ID 合并两路结果（同 ID 互补 vectorScore/textScore，无则置 0）
Step2 加权求和：score = vectorWeight × vectorScore + textWeight × textScore
Step3 应用时间衰减
Step4 按 score 降序排序
Step5 若启用 MMR 则重排（默认 enabled=false, λ=0.7）
```

### MMR 去重算法：多样性的数学保证

> [!note] 问题场景
> 搜「Agent 架构设计」返回前 5 条可能都在讲同一话题不同段落——信息增益有限。MMR（Maximal Marginal Relevance）惩罚与已选文档相似的候选。

$$\text{MMR}(d) = \lambda \cdot \text{Rel}(d) - (1-\lambda) \cdot \max_{s\in S}\text{Sim}(d,s)$$

- `Rel(d)`：归一化相关性；`Sim(d,s)`：候选与已选集合最大相似度；**λ 默认 0.7（偏相关性）**。
- **相似度选 Jaccard** 而非余弦：`Jaccard(A,B)=|A∩B|/|A∪B|`，在效率与效果间务实平衡（"够用即可"）。

```typescript
function jaccardSimilarity(a: Set<string>, b: Set<string>): number {
  if (a.size === 0 && b.size === 0) return 1;
  const inter = [...a].filter(t => b.has(t)).length;
  const union = new Set([...a, ...b]).size;
  return inter / union;
}
function computeMMRScore(relevance: number, maxSimilarity: number, lambda: number) {
  return lambda * relevance - (1 - lambda) * maxSimilarity;
}
// 主函数：贪心迭代，每轮选 MMR 分最高候选；平局用原始 score 作 tiebreaker
```

> [!note] 推演示例（λ=0.7）
> 候选 A(rel1.0) B(rel0.8,与A Jaccard0.6) C(rel0.6,与A Jaccard0.1)：Round1 选 A；Round2 B 的 MMR=0.7×0.8−0.3×0.6=0.38，C 的 MMR=0.7×0.6−0.3×0.1=0.39 → **选 C**（虽 B 更相关但太像 A）；最终 A→C→B，多样性得保。

### 时间衰减机制：让记忆有「保鲜期」

> [!note] 指数衰减模型
> `decay = e^(-λ × age_days)`，其中 `λ = ln(2) / halfLifeDays`，**半衰期默认 30 天**。

```typescript
export function calculateTemporalDecayMultiplier({ ageInDays, halfLifeDays = 30 }) {
  const lambda = Math.LN2 / halfLifeDays;
  const clampedAge = Math.max(0, ageInDays);
  return Math.exp(-lambda * clampedAge);
}
// 今天→1.0；30天前→0.5；60天前→0.25；90天前→0.125
```

> [!warning] 时间戳三层优先级（决定「年龄」）
> 1. **路径解析日期**：`memory/2026-03-19.md` 正则提取。
> 2. **常青记忆**：`MEMORY.md` → `isEvergreen=true`，返回当前时间、**永不衰减（decay=1.0）**。
> 3. **文件修改时间** `fileStats.mtimeMs`；兜底 `Date.now()`。

```typescript
if (timestampInfo.isEvergreen) { result.score *= 1.0; }      // 常青，不衰减
else {
  const ageInDays = (nowMs - timestampInfo.timestamp) / 86400000;
  result.score *= calculateTemporalDecayMultiplier({ ageInDays, halfLifeDays });
}
```

### 总结

1. 混合搜索：70% 向量 + 30% 关键词；`buildFtsQuery` Unicode 感知分词。
2. BM25 转换：`relevance/(1+relevance)` 把负数 rank 映到 (0,1)。
3. 五步合并：ID 去重 → 加权求和 → 时间衰减 → 排序 → MMR 重排。
4. MMR：Jaccard + λ=0.7 贪心，平衡相关性与多样性。
5. 时间衰减：指数模型，30 天半衰期，常青记忆永不衰减。

### 思考题

> [!question] 自测与讨论
> 1. 参数调优（法律文档检索，极高精度非多样性）：应**提高关键词权重（textWeight↑）**、降向量占比，并把 **MMR λ 调到 0.1–0.2**（读者实践）——因法律要高度相似类案，多样性需求低。
> 2. 算法改进：MMR 用 Jaccard 偏字面，若愿牺牲性能换语义去重，可**复用已有 Embedding 向量**算余弦相似度替代 Jaccard。
> 3. 边界：chunk 无路径日期也无 `fileStats` 时返回 `Date.now()`（age=0 不衰减）——读者质疑此默认值是否合理，更好策略可能是标记未知时间戳或给一个保守默认 age。

---


---

## 复习检查清单

> [!question] 全书自测
> 1. OpenClaw 的系统架构如何做到**高内聚低耦合**？模块边界按什么切分？
> 2. **Local-First（本地优先）** 的隐私哲学带来哪些设计约束？数据主权如何保证？
> 3. **统一消息模型**是什么？它如何屏蔽多平台（Telegram / Discord / 飞书）的差异？新增一个平台要改哪些地方？
> 4. 三层架构与**感知-思考-行动**循环的对应关系？
> 5. 核心重试循环的**七重容错策略**分别是什么？渐进式降级是按什么顺序触发的？
> 6. 单次 LLM 尝试的完整流程从工具注册开始，依次经过哪些环节？
> 7. 事件驱动的**流式处理**如何处理半包与乱序？Thinking 解析的状态机有几个状态？
> 8. 四层记忆架构分别是哪四层？各自的读写时机与生命周期？
> 9. 混合检索里关键词与向量的权重如何取舍？**MMR** 的 λ 参数调大调小分别偏向什么？
> 10. 时间衰减用什么模型？半衰期取值的实际影响是什么？无时间戳的数据怎么兜底？
> 11. 哪些地方的设计明显是为了**可观测性/可调试性**而不是性能？

## 相关笔记

- [[Agent]]
- **OpenClaw**
- **Local-First**
- **流式处理**
- **SSE**
- **记忆系统**
- **混合检索**
- **MMR**
- **向量检索**
- [[嵌入|Embedding]]
- **容错设计**
- [[上下文工程]]
