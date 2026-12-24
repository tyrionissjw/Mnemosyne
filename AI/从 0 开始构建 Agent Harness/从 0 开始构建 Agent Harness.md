---
title: "从 0 开始构建 Agent Harness"
source: "01｜架构演进...-极客时间.pdf; 02｜核心心脏...-极客时间.pdf; 03｜慢思考与自省...-极客时间.pdf; 04｜大脑接入...-极客时间.pdf; 05｜动作延伸...-极客时间.pdf; 06｜大道至简...-极客时间.pdf; 07｜容错艺术...-极客时间.pdf; 08｜并发提效...-极客时间.pdf; 09｜飞书集成...-极客时间.pdf; 10｜提示词组装...-极客时间.pdf; 11｜会话管理...-极客时间.pdf; 12｜突破内存...-极客时间.pdf; 13｜记忆沉淀...-极客时间.pdf; 14｜错误自愈...-极客时间.pdf; 15｜行为干预...-极客时间.pdf; 16｜防御纵深...-极客时间.pdf; 17｜任务委派...-极客时间.pdf; 18｜成本与状态追踪...-极客时间.pdf; 20｜科学度量...-极客时间.pdf; 21｜实战串讲（上）...-极客时间.pdf; 22｜实战串讲（下）...-极客时间.pdf"
author: "Tony Bai"
tags:
  - AI
  - Agent
  - LLM
  - 复习笔记
date: 2026-09-21
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 366565
---

# 从 0 开始构建 Agent Harness

> [!abstract] 课程主线
> 这是一门**实战工程课**：用纯 Go 从零手写一个工业级 Agent 运行框架 **go-tiny-claw**，对标 OpenClaw 等顶级开源引擎。核心洞见是 **「Agent 的尽头是操作系统（OS）」**——把大模型当作 CPU、把 Context 当作内存，我们要做的 [[Agent Harness|Harness]] 驾驭工程，就是为大模型编写一个微型 OS。
>
> 与传统 **Framework**（基于 Chain / **DAG** 工作流的静态编排）不同，Harness 采用**极简动态运行时**：一个无限循环（**Main Loop** / ReAct 循环）+ 一组事件驱动的 **Middleware** / Interceptor。代码只提供「物理定律」（文件读写、沙箱执行、审批），把任务走向的控制权完全交给大模型的实时规划。
>
> 全课 21 讲围绕四层架构展开：**入口交互层 → 核心引擎层（心脏）→ 上下文工程层（内存管理器）→ 工具与执行层（四肢）**，逐讲攻克 Main Loop、Provider 抽象、Tool Registry、容错 Edit、并发、飞书接入、Prompt 组装、Session 隔离、Context Compaction、持久化记忆、Error Recovery、防死循环、防御纵深、Subagent、成本追踪、Benchmark、实战串讲。

## 全课章节概览

| 讲次 | 标题 | 核心主题 | 项目代号 fid |
|---|---|---|---|
| 01 | 架构演进：从 Framework 到 Harness | 认知重构、四层蓝图、项目骨架 | `7365661c517397b6` |
| 02 | 核心心脏：手写 Agent 的 Main Loop | ReAct 循环、消息结构、工具分发 | `b3f9c54196d53d86` |
| 03 | 慢思考与自省：剥离独立的 Thinking 阶段 | 慢思考模块、自省 ReAct | `baf9de5d4d2867db` |
| 04 | 大脑接入：抽象 Provider 接口 | LLMProvider 适配 Claude / OpenAI | `b648a06be9b05c22` |
| 05 | 动作延伸：Tool Registry 与分发 | 强扩展工具注册表、分发机制 | `2b5d766581c84a78` |
| 06 | 大道至简：最简工具集法则与 YOLO 哲学 | 极简工具集、YOLO 执行 | `1c90868f5ae67a3f` |
| 07 | 容错艺术：多级模糊匹配的稳健 Edit | 稳健 Edit 工具、模糊匹配 | `16a8ef62b96e53ff` |
| 08 | 并发提效：单轮并行调用独立工具 | 单轮并行工具调用 | `3e07a63c525a48ad` |
| 09 | 飞书集成：接入飞书机器人事件流 | 飞书机器人、事件流 | `b90f69f00358236d` |
| 10 | 提示词组装：动态加载 AGENTS.md 与 Skills | Prompt 动态组装 | `7045052b1ab33d29` |
| 11 | 会话管理：Session 隔离与 Working Memory | 多会话物理隔离、工作记忆 | `5529a01f9ffb4948` |
| 12 | 突破内存：阶梯降级的 Context Compaction | Token 阶梯压缩 | `7fcc58ca48570bea` |
| 13 | 记忆沉淀：文件系统持久化记忆与待办 | 状态外部化、TODO/记忆 | `17c605719b3faec8` |
| 14 | 错误自愈：上下文感知的 Error Recovery | 错误恢复提示注入 | `b0369e2d2c8f81f6` |
| 15 | 行为干预：防死循环的 System Reminders | 系统提醒防死循环 | `d92c64ad498e6cfb` |
| 16 | 防御纵深：Middleware 高危拦截与审批 | 高危命令拦截、人工审批 | `1365b8ed780595ef` |
| 17 | 任务委派：Subagent 隔离上下文瓶颈 | 子 Agent 委派 | `e91e805b36018131` |
| 18 | 成本与状态追踪：Token 消耗与耗时 | 成本/耗时拦截统计 | `226b75ef8e6f21c3` |
| 20 | 科学度量：Benchmark 自动化评估 | 评测脚本 | `bf94c04e65e52c9c` |
| 21 | 实战串讲（上）：拼装完整 CLI 引擎 | 串讲、未知项目探索重构 | `48cc8e3cae9c128e` |
| 22 | 实战串讲（下）：打造 AgentOps 小助手 | 飞书触发日志分析/审批 | `08c54e287f9abe94` |

> [!tip] 阅读建议
> 本课是**渐进式代码构建**：后一讲依赖前一讲的模块。建议按 01→22 顺序精读，重点吃透 `internal/engine`（Main Loop）、`internal/provider`（大脑接口）、`internal/context`（内存）、`internal/tools`（工具与 Middleware）四层的接口契约与数据流。第 19 讲原课缺失，本笔记按 21 个成员如实覆盖 01–18、20–22。

---

## 01｜架构演进：从 Framework 到 Harness，Agent 到底需要怎样的底层支撑？

> [!abstract] 本讲主线
> 完成一次认知重构：传统 **Framework** 基于静态 **DAG** 编排，面对真实世界的千变万化会崩溃；现代 [[Agent Harness|Harness]] 用「无限循环 + 事件拦截器」的极简动态运行时替代 DAG，把控制权交给大模型。并据此绘制 go-tiny-claw 的四层工程蓝图、敲下第一段骨架代码。

### 1. 传统 Framework 的架构陷阱

早期（GPT-3 时代）模型规划与 Function Calling 能力弱，开发者用「链（Chain）/ 有向无环图（DAG）」硬编码逻辑。典型代表：Dify、N8N、OpenAI Agent Builder。

**致命缺陷：静态 + 过度干预**

| 问题 | 表现 |
|---|---|
| 逻辑硬编码 | 「先 A 后 B」写死在代码里，无法应对长尾任务（如重构代码时未知的编译报错） |
| 缺乏弹性回退 | NodeA 网络超时 / 返回异常 JSON 时，DAG 直接抛异常导致进程崩溃 |
| 隐式状态机 | 框架底层维护人类难读的隐式 **State Machine**，一旦死循环开发者无法中途插手 |

> [!warning] 核心判断
> 静态 DAG 图（「剧本」）无法应对千变万化的真实世界；Harness 是「即兴表演」——由模型实时规划路径。

### 2. Harness：极简的动态运行时

随着 Claude 3.5 Sonnet、GPT-4o 等强模型问世，模型本身成为拥有自主规划能力的「CPU」。Harness 不再定义业务逻辑的图结构，而是一个极简动态运行时（Runtime Environment）。

架构被极大拉平：**一个无限循环（Main Loop）+ 一组事件驱动的拦截器（Interceptors / Middlewares）**，抛弃 DAG。

**Harness 三大革命性转变**

| # | 转变 | 含义 |
|---|---|---|
| 1 | 控制反转（IoC） | 业务流程控制权从「Go/Python 代码」转移到「大模型实时推理规划」；代码只提供物理定律（文件读写、编辑、沙箱执行），不干涉任务走向 |
| 2 | 防线前移 | 模型自由易犯错，核心代码集中在 **Middleware**（防破坏）与 **Compactor**（防内存撑爆） |
| 3 | 状态透明 | 循环只依赖单一数据结构——不断累加的 Context 消息列表，无任何隐式树/图节点变量 |

### 3. go-tiny-claw 四层工程蓝图

> [!note] 关键结论
> 架构划分为四层，贯穿全专栏的「航海图」：入口交互层 → 核心引擎层 → 上下文工程层 → 工具与执行层。

| 层 | 角色 | 关键职责 |
|---|---|---|
| 入口交互层 | 引擎对外触角 | 终端 CLI 输入、接入飞书；含 Human-in-the-loop 异步审批回调 |
| 核心引擎层（心脏） | 控制中枢 | **Main Loop** 维持 ReAct 循环；LLM 适配器抹平厂商 API 差异；Thinking 模块强制行动前慢思考 |
| 上下文工程层（内存管理器） | 决定 Agent 能跑多远 | Token 监控、阶梯压缩、Prompt 动态组装 |
| 工具与执行层（四肢） | 改变物理世界的组件 | 动态 **ToolRegistry** + 极简工具集（read/write/edit/bash）；Middleware 拦截危险命令并对接审批 |

各层关键模块拆解：

- **Prompt 动态组装器**：动态拼装模块化系统规则（如读取 `AGENTS.md`）。
- **Token 监控与阶梯压缩器**：像 OS 内存回收器，盯 Token 水位线触发压缩。
- **运行时事件提醒注入**：防走神利器，在模型做决定前一刻注入干预指令。
- **基于文件系统的状态与记忆**：极简哲学核心——抛弃内部变量，直接把进度写在本地 `TODO.md`。

### 4. 建立项目：go-tiny-claw 代码骨架

遵循 Standard Go Project Layout，高内聚低耦合映射架构图到目录。

**步骤 1：初始化项目**

```bash
mkdir go-tiny-claw
cd go-tiny-claw
go mod init github.com/yourname/go-tiny-claw
```

**步骤 2：创建目录骨架**

```bash
mkdir -p cmd/claw
mkdir -p internal/engine     # 核心引擎层 (Main Loop)
mkdir -p internal/provider   # 模型适配层 (Claude/Zhipu Adapter)
mkdir -p internal/context    # 上下文工程层 (Compactor, Prompt Composer)
mkdir -p internal/tools      # 工具与执行层 (Registry, Built-in Tools)
mkdir -p internal/memory     # 状态与记忆层 (基于文件的 PLAN/TODO)
mkdir -p internal/feishu     # 飞书集成层
```

**项目目录布局**

```
go-tiny-claw/
├── cmd/
│   └── claw/
│       └── main.go          # 程序入口
├── internal/
│   ├── engine/              # MainLoop 核心实现
│   ├── provider/            # 大模型接口抽象与具体厂商 SDK 实现
│   ├── context/             # Token 监控、Prompt 动态组装
│   ├── tools/               # 工具注册表、Middleware、基础极简工具(bash/edit等)
│   ├── memory/              # 基于文件系统的记忆状态存取
│   └── feishu/              # 飞书机器人交互回调
├── go.mod
└── README.md
```

**步骤 3：入口骨架（cmd/claw/main.go）**——精确描绘启动流程的 TODO 伪代码：

```go
// cmd/claw/main.go
package main
import (
   "fmt"
   "log"
)
func main() {
   fmt.Println("🚀 欢迎来到 go-tiny-claw 引擎启动序列")
   // TODO: 1. 初始化模型 Provider (大脑)
   // provider := provider.NewClaudeProvider(...)
   // TODO: 2. 初始化 Tool Registry (手脚)
   // registry := tools.NewRegistry()
   // registry.Register(tools.NewBashTool())
   // TODO: 3. 初始化上下文管理器 (内存管理器)
   // ctxManager := context.NewManager(...)
   // TODO: 4. 组装并启动核心 Engine (操作系统心脏)
   // engine := engine.NewAgentEngine(provider, registry, ctxManager)
   // fmt.Println("开始执行任务...")
   // err := engine.Run("帮我检查一下当前目录下的文件并输出一个 README.md 大纲")
   // if err != nil {
   //  log.Fatalf("引擎运行崩溃: %v", err)
   // }
   log.Println("架构蓝图搭建完毕，等待各核心模块注入！")
}
```

**运行与验证**

```bash
go run cmd/claw/main.go
```

预期输出：

```
🚀 欢迎来到 go-tiny-claw 引擎启动序列
2026/03/29 14:36:01 骨架搭建完毕，等待各核心模块注入！
```

### 本讲小结

> [!note] 核心要点
> 1. **Harness 本质**：Agent 的尽头是 **OS**。大模型 = CPU，Context = 内存；Harness = 为大模型写微型 OS，职责含调度 Main Loop、回收 Context 内存、安全管控原生工具、处理中断与异常。
> 2. **架构蓝图**：四层架构（入口交互 / 核心引擎 / 上下文工程 / 工具执行），并用 Go 搭建高内聚骨架、写下串联各模块的启动伪代码。

> [!question] 思考题
> 当大模型 Context Window 逼近极限（如 128k Tokens），应借鉴 OS 的哪些策略（OOM Killer / Swap 置换）避免 Agent 因 API 报错而崩溃失忆？（提示：后台守护进程监控阈值、阶梯压缩 compact、归档备份、新开会话前先摘要。）

---

## 02｜核心心脏：手写 Agent 的 Main Loop

> [!abstract] 本讲主线
> 深入核心引擎层，亲手实现微型 OS 的「心脏起搏器」——**Main Loop**。先把学术上的 [[ReAct]] 范式（Reason-Act-Observe）追根溯源，再用一个极简 `for` 循环落地，并定义贯穿全课的「统一血液」Schema、Provider 与 Tool 接口。

### 1. 解密 Main Loop 与 ReAct 范式

传统软件执行流是确定的、线性的（if-else 严格走路径）；而 LLM 面对开放动态环境，一次 API 调用无法吐出最终代码——它缺实时信息（不知道目录里有什么文件、go test 报什么错）。

**范式演进**

| 阶段 | 机制 | 局限 |
|---|---|---|
| 纯推理（Reasoning Only） | Chain of Thought「Let's think step by step」 | 无法与外界交互，依赖训练数据「幻觉」推理，环境一变就过时 |
| 纯行动（Acting Only） | 直接给工具让模型预测下一步动作 | 缺乏深度状态跟踪与自省，易因上一步报错陷入迷茫 |
| **ReAct（2022.10 预印本，ICLR 2023）** | 将 Reason 与 Act 交织成循环 | 目前工业级主流范式 |

> [!note] ReAct 闭环四要素
> 1. **思考（Thought）**：分析线索、规划意图（"看到 calc.go，下一步读取它"）。
> 2. **行动（Action）**：向环境发指令（调用 read_file）。
> 3. **观察（Observation）**：引擎把工具结果返回模型（返回 calc.go 代码）。
> 4. 回到第 1 步，结合新 Observation 再思考，形成闭环。

**Harness 视角 Main Loop 的特征**

1. **极度纯粹，无预设分支**：循环里没有业务逻辑，全凭模型决定走向。
2. **不设硬性 max_turns 截断**：真实工业任务可能需 50 步；顶级引擎不在此生硬截断，而是靠后续 [[上下文压缩]] 与 **系统级防死循环干预** 维持稳定。
3. **Context 是唯一记忆载体**：数据像滚雪球不断累加，记录每次思考/动作/观察。

> [!warning] 退出条件
> 只要模型返回的 Response 包含「工具调用请求（Tool Call）」，Loop 就继续；**当模型只输出纯文本、不再请求任何工具**，引擎即判定任务完成、跳出循环（因为模型身份是「解决问题的助手」，物理操作已结束）。

### 2. 目录结构更新

```
go-tiny-claw/
├── cmd/claw/main.go          # 测试入口：挂载 Mock 组件运行 Main Loop
├── internal/
│   ├── engine/loop.go        # 【核心引擎层】本讲核心：Main Loop 逻辑
│   ├── provider/interface.go # 【模型适配层】LLM Provider 接口
│   ├── schema/message.go     # 【公共数据结构】统一消息与工具调用类型
│   └── tools/registry.go     # 【工具与执行层】工具注册与分发接口
├── go.mod
└── README.md
```

### 3. 第 1 步：定义统一血液 Schema（internal/schema/message.go）

确立微型 OS 的通信协议。关键：**ToolCall** 的 `Arguments` 用 `json.RawMessage`，**Main Loop 根本不关心工具要什么参数**，实现极致解耦（解析责任交给具体工具）。

```go
package schema
import "encoding/json"

type Role string
const (
   RoleSystem    Role = "system"    // 系统提示词：确立 Agent 性格与红线
   RoleUser      Role = "user"      // 用户输入 / 工具返回结果 (Observation)
   RoleAssistant Role = "assistant" // 模型输出：含推理或工具调用
)

type Message struct {
   Role      Role       `json:"role"`
   Content   string     `json:"content"`
   ToolCalls []ToolCall `json:"tool_calls,omitempty"` // 支持并行调用多个工具
   ToolCallID string    `json:"tool_call_id,omitempty"` // 工具响应时填，维系推理链关联
}

type ToolCall struct {
   ID        string          `json:"id"`
   Name      string          `json:"name"`
   Arguments json.RawMessage `json:"arguments"` // 延迟解析
}

type ToolResult struct {
   ToolCallID string `json:"tool_call_id"`
   Output     string `json:"output"`   // 控制台输出或报错堆栈
   IsError    bool   `json:"is_error"` // 标记失败，供错误自愈
}

type ToolDefinition struct {
   Name        string      `json:"name"`
   Description string      `json:"description"`
   InputSchema interface{} `json:"input_schema"` // 对应 JSON Schema
}
```

> [!note] Role 约定
> OpenAI 官方 API 中工具返回用 `role: tool`（早期 `function`）；但 go-tiny-claw 为兼容 Claude 用 `user` 承载 `tool_result`，统一收敛为 `RoleUser`，在 **Provider** 适配层（第 04 讲）再精准翻译回 OpenAI 的 `RoleTool` 或 Claude 的 `ToolResultBlock`。

### 4. 第 2 步：抽象 Provider 与 Tool 接口

用 interface 隔离底层实现，Engine 只依赖契约。

```go
// internal/provider/interface.go
package provider
import (
   "context"
   "github.com/yourname/go-tiny-claw/internal/schema"
)
// LLMProvider 与大模型通信的统一契约
type LLMProvider interface {
   Generate(ctx context.Context, messages []schema.Message, availableTools []schema.ToolDefinition) (*schema.Message, error)
}
```

```go
// internal/tools/registry.go
package tools
import (
   "context"
   "github.com/yourname/go-tiny-claw/internal/schema"
)
// Registry 工具的注册与分发执行接口
type Registry interface {
   GetAvailableTools() []schema.ToolDefinition          // 返回所有挂载工具的 Schema
   Execute(ctx context.Context, call schema.ToolCall) schema.ToolResult // 实际执行
}
```

### 5. 第 3 步：实现心脏起搏器 Main Loop（internal/engine/loop.go）

```go
package engine
import (
   "context"
   "fmt"
   "log"
   "github.com/yourname/go-tiny-claw/internal/provider"
   "github.com/yourname/go-tiny-claw/internal/schema"
   "github.com/yourname/go-tiny-claw/internal/tools"
)

type AgentEngine struct {
   provider provider.LLMProvider
   registry tools.Registry
   WorkDir  string // 物理边界：Agent 必须有一个明确的工作区
}

func NewAgentEngine(p provider.LLMProvider, r tools.Registry, workDir string) *AgentEngine {
   return &AgentEngine{provider: p, registry: r, WorkDir: workDir}
}

func (e *AgentEngine) Run(ctx context.Context, userPrompt string) error {
   log.Printf("[Engine] 引擎启动，锁定工作区: %s\n", e.WorkDir)
   contextHistory := []schema.Message{
       {Role: schema.RoleSystem, Content: "You are go-tiny-claw, an expert coding assistant. You have full a"},
       {Role: schema.RoleUser,   Content: userPrompt},
   }
   turnCount := 0
   for { // ===== The Main Loop: 心跳开始 =====
       turnCount++
       log.Printf("========== [Turn %d] 开始 ==========\n", turnCount)
       availableTools := e.registry.GetAvailableTools()
       log.Println("[Engine] 正在思考 (Reasoning)...")
       responseMsg, err := e.provider.Generate(ctx, contextHistory, availableTools)
       if err != nil {
           return fmt.Errorf("模型生成失败: %w", err)
       }
       contextHistory = append(contextHistory, *responseMsg)
       if responseMsg.Content != "" {
           fmt.Printf("🤖 模型: %s\n", responseMsg.Content)
       }
       if len(responseMsg.ToolCalls) == 0 { // 退出条件：无工具请求=任务完成
           log.Println("[Engine] 任务完成，退出循环。")
           break
       }
       log.Printf("[Engine] 模型请求调用 %d 个工具...\n", len(responseMsg.ToolCalls))
       for _, toolCall := range responseMsg.ToolCalls {
           result := e.registry.Execute(ctx, toolCall)
           if result.IsError {
               log.Printf("  -> ❌ 工具执行报错: %s\n", result.Output)
           }
           observationMsg := schema.Message{
               Role:       schema.RoleUser,
               Content:    result.Output,
               ToolCallID: toolCall.ID, // 必须携带！维系推理链
           }
           contextHistory = append(contextHistory, observationMsg)
       }
   } // 循环回开头，模型带新 Observation 继续下一轮
   return nil
}
```

> [!note] 解耦精髓
> `loop.go` 不关心 bash 怎么运行、Claude 的 HTTP 怎么发，只维护「上下文时间线」`contextHistory`，像个忠实书记：把模型意图（ToolCall）交给执行层，把物理反馈（Observation）原样追加回内存。

### 6. 运行与验证：连接 Mock 桩代码（cmd/claw/main.go）

用两个「假肢」把空心引擎跑起来，验证 Main Loop 健壮性：

```go
type mockProvider struct{ turn int }
func (m *mockProvider) Generate(ctx context.Context, msgs []schema.Message, _ []schema.ToolDefinition) (*schema.Message, error) {
   m.turn++
   if m.turn == 1 {
       return &schema.Message{
           Role: schema.RoleAssistant, Content: "让我来看看当前目录下有什么文件。",
           ToolCalls: []schema.ToolCall{{ID: "call_123", Name: "bash", Arguments: []byte(`{"command": "ls -la"}`)}},
       }, nil
   }
   return &schema.Message{Role: schema.RoleAssistant, Content: "我看到了文件列表，里面包含 main.go，任务完成！"}, nil
}
type mockRegistry struct{}
func (m *mockRegistry) GetAvailableTools() []schema.ToolDefinition { return nil }
func (m *mockRegistry) Execute(ctx context.Context, call schema.ToolCall) schema.ToolResult {
   return schema.ToolResult{ToolCallID: call.ID, Output: "-rw-r--r-- 1 user group 234 Oct 24 10:00 main.go\n", IsError: false}
}
func main() {
   workDir, _ := os.Getwd()
   eng := engine.NewAgentEngine(&mockProvider{}, &mockRegistry{}, workDir)
   if err := eng.Run(context.Background(), "帮我检查当前目录的文件"); err != nil {
       log.Fatalf("引擎崩溃: %v", err)
   }
}
```

运行 `go run cmd/claw/main.go`，引擎驱动两个 Turn：

```
[Engine] 引擎启动，锁定工作区: ...
========== [Turn 1] 开始 ==========
[Engine] 正在思考 (Reasoning)...
🤖 模型: 让我来看看当前目录下有什么文件。
[Engine] 模型请求调用 1 个工具...
  -> 🛠️ 执行工具: bash, 参数: {"command": "ls -la"}
  -> ✅ 工具执行成功 (返回 51 字节)
========== [Turn 2] 开始 ==========
🤖 模型: 我看到了文件列表，里面包含 main.go，任务完成！
[Engine] 任务完成，退出循环。
```

### 本讲小结

> [!note] 核心要点
> 1. **ReAct 范式**：解构为「思考-行动-观察」无限循环，吐工具请求就执行追加，吐纯文本即任务结束。
> 2. **统一血液 Schema**：`Message` / `ToolCall` / `ToolResult` 彻底隔绝外部 SDK 与底层工具，是解耦基石。
> 3. **物理边界 WorkDir**：Agent 不是全局幽灵，必须像普通开发者一样受限于具体项目工作区（关键安全理念）。

> [!question] 思考题（预告第 08 讲）
> 当前 loop.go 对一 Turn 内多个 ToolCall 用 `for` **串行**执行。若模型同时请求读取 3 个独立文件，如何用 Go 的 Goroutine + WaitGroup 改造成**并行**？并行中某工具报错时，又如何把所有 Observation 按正确顺序组装回 Context？（提示：预分配定长 slice，按索引 `i` 并发写入，无需加锁即可保序。）

---

## 03｜慢思考与自省：在 ReAct 循环中剥离独立的 Thinking 阶段

> [!abstract] 本讲主线
> 真实大模型接入基础循环后会变得「冲动」——看到 bash/edit 工具就立刻盲目调用。本讲用**机制决定行为**的思路，在架构层面强制剥离出独立的 **Thinking**（慢思考）阶段，落地为 **Two-Stage ReAct（两阶段循环）**：Phase 1 剥夺工具、强制纯文本规划；Phase 2 恢复工具、顺着规划执行。

### 1. 大模型的「快思考」与「慢思考」

卡尼曼《思考，快与慢》双系统：

| 系统 | 特征 | 对应 LLM |
|---|---|---|
| 系统 1（快思考） | 直觉、本能、自动 | LLM 本质是「预测下一个 Token」，天生就是系统 1，凭概率直觉一口气生成 |
| 系统 2（慢思考） | 逻辑、深思熟虑、耗能 | 如算 17×24 需拿草稿纸逐步推导 |

**提示词工程的破产**：CoT（"Let's think step by step"）给模型草稿纸，但 Agent 的 Function Calling 场景下彻底失效。致命规律——*「When tools are available, models tend to act quickly rather than think deeply.」* 只要上下文 Schema 里有 bash/edit，模型预测概率瞬间坍塌成一段 JSON，无视"先规划再调用"的叮嘱。

> [!warning] 核心解法：机制决定行为
> 既然 Prompt 管不住它的「手」，就用架构锁住它的「手」——在模型行动前先发一次**不带任何工具 Schema** 的纯文本请求，把它关进「小黑屋」只能输出深度推理；想清楚后引擎把推理追加到上下文，再发第二次带工具的请求让它执行。

### 2. 架构演进：Two-Stage ReAct 循环

将 Agent 的「谋」与「动」物理隔离。得益于 `LLMProvider.Generate(ctx, msgs, tools)` 接口极纯粹，只需在传参时「动一点手脚」：不传 tools 数组，模型自然只能输出文本。

### 3. 第 1 步：改造 AgentEngine，增加思维开关

```go
type AgentEngine struct {
   provider       provider.LLMProvider
   registry       tools.Registry
   WorkDir        string
   EnableThinking bool // 【新增】慢思考模式开关
}
func NewAgentEngine(p provider.LLMProvider, r tools.Registry, workDir string, enableThinking bool) *AgentEngine {
   return &AgentEngine{provider: p, registry: r, WorkDir: workDir, EnableThinking: enableThinking}
}
```

> [!tip] 开关策略
> 简单任务（如问天气）可关闭 `EnableThinking` 省 Token；复杂代码任务打开。但这是**静态全局开关**，任务中后期做微小简单任务时仍强制慢思考会浪费成本——自适应开关将在第 13 讲 **Plan Mode** 揭晓。

### 4. 第 2 步：重构 Main Loop 为两阶段流转

```go
func (e *AgentEngine) Run(ctx context.Context, userPrompt string) error {
   log.Printf("[Engine] 引擎启动，锁定工作区: %s\n", e.WorkDir)
   log.Printf("[Engine] 慢思考模式 (Thinking Phase): %v\n", e.EnableThinking)
   contextHistory := []schema.Message{
       {Role: schema.RoleSystem, Content: "You are go-tiny-claw, an expert coding assistant. You have full a"},
       {Role: schema.RoleUser,   Content: userPrompt},
   }
   turnCount := 0
   for {
       turnCount++
       log.Printf("\n========== [Turn %d] 开始 ==========\n", turnCount)
       availableTools := e.registry.GetAvailableTools()
       // ===== Phase 1: 慢思考（剥夺工具，强制规划）=====
       if e.EnableThinking {
           log.Println("[Engine][Phase 1] 剥夺工具访问权，强制进入慢思考与规划阶段...")
           thinkResp, err := e.provider.Generate(ctx, contextHistory, nil) // 关键：nil！
           if err != nil { return fmt.Errorf("Thinking 阶段生成失败: %w", err) }
           if thinkResp.Content != "" {
               fmt.Printf("🧠 [内部思考 Trace]: %s\n", thinkResp.Content)
               contextHistory = append(contextHistory, *thinkResp)
           }
       }
       // ===== Phase 2: 行动（恢复工具，顺着规划执行）=====
       log.Println("[Engine][Phase 2] 恢复工具挂载，等待模型采取行动...")
       actionResp, err := e.provider.Generate(ctx, contextHistory, availableTools)
       if err != nil { return fmt.Errorf("Action 阶段生成失败: %w", err) }
       contextHistory = append(contextHistory, *actionResp)
       if actionResp.Content != "" { fmt.Printf("🤖 [对外回复]: %s\n", actionResp.Content) }
       if len(actionResp.ToolCalls) == 0 {
           log.Println("[Engine] 模型未请求调用工具，任务宣告完成。"); break
       }
       log.Printf("[Engine] 模型请求调用 %d 个工具...\n", len(actionResp.ToolCalls))
       for _, toolCall := range actionResp.ToolCalls {
           result := e.registry.Execute(ctx, toolCall)
           observationMsg := schema.Message{Role: schema.RoleUser, Content: result.Output, ToolCallID: toolCall.ID}
           contextHistory = append(contextHistory, observationMsg)
       }
   }
   return nil
}
```

> [!note] 自回归锚定（四两拨千斤）
> Phase 1 输出的 "我应该先用 bash 看日志" 被存入 `contextHistory`；Phase 2 模型看到自己说的话，便顺理成章、无幻觉地生成调用 bash 的 JSON，极大降低瞎调工具概率。

### 5. 运行与验证：升级 Mock Provider

```go
// 升级版 Mock：tools 为空 → 假装慢思考；tools 非空 → 返回 ToolCall
func (m *mockProvider) Generate(ctx context.Context, msgs []schema.Message, tools []schema.ToolDefinition) (*schema.Message, error) {
   if len(tools) == 0 { // Phase 1
       return &schema.Message{Role: schema.RoleAssistant,
           Content: "【推理中】目标是检查文件。我需要先调用 bash 执行 ls 命令..."}, nil
   }
   m.turn++
   if m.turn == 1 { // Phase 2 第一轮：顺着规划精准调用
       return &schema.Message{Role: schema.RoleAssistant, Content: "我要执行我刚才计划的步骤了。",
           ToolCalls: []schema.ToolCall{{ID: "call_123", Name: "bash", Arguments: []byte(`{"command": "ls -la"}`)}}}, nil
   }
   return &schema.Message{Role: schema.RoleAssistant, Content: "根据工具返回，我看到了 main.go，任务圆满完成！"}, nil
}
func main() {
   workDir, _ := os.Getwd()
   eng := engine.NewAgentEngine(&mockProvider{}, &mockRegistry{}, workDir, true)
   eng.Run(context.Background(), "帮我检查当前目录的文件")
}
```

运行 `go run cmd/claw/main.go` 日志呈现「Phase 1 思考 → Phase 2 行动 → 执行工具」的层次感。

### 6. 反思：静态慢思考的局限性与延伸

| 痛点 | 说明 |
|---|---|
| Token 浪费 | Phase 1 的 `thinkResp` 作为普通 Assistant 消息入 context，累积消耗不菲 Token |
| 内容泄露 | 冗长「自言自语」Trace 暴露给终端用户（某些产品需隐藏内部 Trace） |
| 计划谬误 | 计划本身荒谬/错误时，Phase 2 直接执行仍会失败 |
| 历史锚定 | 多 Turn 后早期 Thinking Trace 可能过时，反而产生路径依赖（需第 12 讲压缩处理） |

> [!tip] 进阶思路（读者讨论）
> 可在 Phase 1 后、Phase 2 前插入**自我审查微循环（Critic）**：用独立 system prompt 让模型以「审判者」身份评审计划，通过才追加并进入 Phase 2，拒绝则带审查信息重走 Phase 1（设最大重试防死循环）。价值：拦截缺陷 Trace 不进主 context、审查过程内部流转、提供防火墙。即便模型有原生慢思考，两阶段仍具**介入点 / 可观测性 / 多模型兼容**的不可替代价值。

> [!note] 为何 Phase 1 也在循环里
> 这是持续解决长程任务的过程：每次物理世界状态改变（Observation 注入）后，模型都需重新审时度势，故思考必须在每一 Turn 发生（如修 Bug：Turn1 想读 main.go→读；Turn2 想写代码→edit）。

### 本讲小结

> [!note] 核心要点
> 1. **冲动陷阱**：工具 Schema 存在时模型（系统 1）倾向立刻行动；纯 Prompt 约束收效甚微。
> 2. **Two-Stage ReAct**：Phase 1 传 `availableTools = nil` 逼迫纯文本 Thinking Trace，固化进上下文后用自回归特性引导 Phase 2 精准行动。
> 3. 引出第 13 讲 **Plan Mode** 解决静态开关浪费问题。

> [!question] 思考题
> 能否在 Phase 1 之后、Phase 2 之前插入「自我审查」微循环？逻辑如何写？（提示：独立 Critic 调用评审计划，通过才追加 context 并进入执行，拒绝则重规划，设最大重试上限。）

---

## 04｜大脑接入：抽象 Provider 接口，适配 Claude 与 OpenAI 兼容大模型

> [!abstract] 本讲主线
> 拔掉 mock 假肢，接入真实大模型。核心武器是 **Provider 抽象层**——充当「同声传译员」：把内部干净的 `schema.Message` 翻译成各厂商 SDK 请求体，再把厂商特有结构（Claude 的 `tool_use` 块 / OpenAI 的 `tool_calls`）反向翻译回来。以智谱 GLM 为底座，用官方 OpenAI Go SDK V3 与 Anthropic Go SDK 双协议接入，验证「换大脑不改动 Main Loop」。

### 1. 为什么需要 Provider 抽象

不同厂商 API 数据结构差异巨大：

| 生态 | 消息结构 | 工具调用返回 |
|---|---|---|
| Claude / Anthropic | `messages` 数组 | 特定的 `tool_use` 块 |
| OpenAI 兼容 | 不同的 `tools` / `tool_calls` 结构 | `function` 调用 |

> [!warning] 反模式（千万别写）
> 在 Main Loop 里写 `if engine.ModelType == "claude" { 构造 anthropic... } else if "openai" { ... }` 的面条代码，直接破坏驾驭工程的极简与解耦原则。Main Loop 唯一职责是维护 Context History，不该知道底层协议。

**解耦架构**：Main Loop 只认识 `schema.Message / ToolCall / ToolResult` 一种语言；Provider 负责双向翻译，使微型 OS 具备「即插即用换大脑」能力。

### 2. 接口契约（复用）

```go
// internal/provider/interface.go
type LLMProvider interface {
   // availableTools 为 nil/空 → 引擎强制模型进入慢思考（Phase 1）
   Generate(ctx context.Context, messages []schema.Message, availableTools []schema.ToolDefinition) (*schema.Message, error)
}
```

拉取 SDK：

```bash
go get github.com/openai/openai-go/v3
go get github.com/anthropics/anthropic-sdk-go
```

### 3. 第 2 步：OpenAI 格式适配器（兼容智谱）

智谱 API 原生兼容 OpenAI 协议，只需把官方 SDK 的 `BaseURL` 替换为智谱端点（`https://open.bigmodel.cn/api/paas/v4/`）。

```go
// internal/provider/openai.go
type OpenAIProvider struct {
   client openai.Client // 值类型，非指针
   model  string
}
func NewZhipuOpenAIProvider(model string) *OpenAIProvider {
   apiKey := os.Getenv("ZHIPU_API_KEY")
   if apiKey == "" { panic("请设置 ZHIPU_API_KEY 环境变量") }
   baseURL := "https://open.bigmodel.cn/api/paas/v4/"
   return &OpenAIProvider{
       client: openai.NewClient(option.WithAPIKey(apiKey), option.WithBaseURL(baseURL)),
       model:  model,
   }
}
```

翻译核心要点：

- **消息翻译**：`RoleSystem`→`openai.SystemMessage`；`RoleUser` 若带 `ToolCallID` → `openai.ToolMessage(content, toolCallID)`（v3 参数顺序为 content 在前）；`RoleAssistant` 含 `ToolCalls` 必须**原样放回**以维系逻辑链（`OfFunction`，`Arguments` 为字符串）。
- **工具 Schema 翻译**：`toolDef.InputSchema` 优先断言 `map[string]interface{}`，否则走 JSON 往返序列化保证类型匹配；仅当 `len(openaiTools) > 0` 才挂载 `params.Tools`（支撑慢思考机制）。
- **反向翻译**：遍历 `resp.Choices[0].Message.ToolCalls`，`tc.Type == "function"` 时提取 `tc.Function.Name` 与 `[]byte(tc.Function.Arguments)` 组装回 `schema.ToolCall`。

### 4. 第 3 步：Claude 格式适配器（兼容智谱）

```go
// internal/provider/claude.go
type ClaudeProvider struct {
   client anthropic.Client
   model  string
}
func NewZhipuClaudeProvider(model string) *ClaudeProvider {
   apiKey := os.Getenv("ZHIPU_API_KEY")
   if apiKey == "" { panic("请设置 ZHIPU_API_KEY 环境变量") }
   baseURL := "https://open.bigmodel.cn/api/paas/v4/"
   return &ClaudeProvider{
       client: anthropic.NewClient(option.WithAPIKey(apiKey), option.WithBaseURL(baseURL)),
       model:  model,
   }
}
```

翻译差异要点：

- **System 单独提取**：Claude 的 system 不能放进 messages，需抽到 `params.System`。
- **工具结果**：`RoleUser` + `ToolCallID` → `anthropic.NewToolResultBlock(toolCallID, content, false)`。
- **历史工具调用**：Assistant 消息中的 `ToolCalls` 转回 Claude 特有的 `ToolUseBlockParam`（`Input` 为 `map[string]interface{}`）。
- **InputSchema 结构差异**：Anthropic SDK 将 `properties` 与 `required` 严格结构体抽离，需精准填充 `Properties` / `Required` 字段（不同于 OpenAI 的整块 `FunctionParameters`）。
- **反向解析**：遍历 `resp.Content`，`type=="text"` 累加 Content，`type=="tool_use"` 时 `json.Marshal(block.Input)` 得 `Arguments` 字节。

> [!note] 协议适配结论
> 只要底座模型相同（如都接智谱 GLM-4.5），OpenAI SDK 与 Claude SDK 在**最终效果上完全一致**（参数权重不变）；区别只在工程体验与底层协议适配成本（如 Claude 对空内容拦截、ToolUse 嵌套要求更严）。

### 5. 运行验证：自适应推理（Adaptive Reasoning）

用 `mockRegistry`（伪造 `get_weather` 工具）分别在开关下测试「查北京天气」。

**测试 1：EnableThinking = true**（日志冗长）——Phase 1 剥夺工具后，模型甚至在纯文本里「脑补」出 XML 伪调用 `<invoke name="getWeather">`，Phase 2 才输出合法 JSON ToolCall。对极简动作而言，系统 2 深度思考造成巨大 Token 浪费与延迟。

**测试 2：EnableThinking = false**（日志清爽）——直接 Phase 2 精准调用，毫秒级响应。

> [!note] 结论：Adaptive Reasoning
> 工业级 Harness 不应「杀鸡用牛刀」。`EnableThinking` 硬开关印证了动态分配算力的必要性——明确检索任务（列目录/查天气）关掉 Thinking 享低延迟；复杂重构任务打开 Thinking 换准确性。
>
> **自适应推理实现思路**（读者讨论）：1）基于上下文压力——循环动态监控，若上一步工具报错触发 Error Recovery，或模型连续 3 次行动无结论，则本轮自动 `EnableThinking=true`；2）Router/Classifier 模式——前端加极便宜模型（如 Haiku）判断 Prompt 是否需高复杂度推理/改物理文件，是则走慢思考 AgentEngine，否则快速通道；3）Plan Mode 开关由用户明确意图动态控制。

### 本讲小结

> [!note] 核心要点
> 1. **同声传译**：`LLMProvider` 隔离 SDK 格式碎片化，Claude / OpenAI 最终都收敛为干净 `schema.Message` 序列。
> 2. **兼容国内底座**：不修改核心逻辑，用原生 SDK 无缝对接智谱 GLM-4.5。
> 3. **Adaptive Reasoning**：开关对比揭示「算力浪费 vs 精准行动」博弈，引出自适应推理前沿概念。

> [!question] 思考题（预告流式）
> 当前 `Generate` 为阻塞式调用（CLI 体验差，思考时卡死十几秒）。若改造为支持 Streaming（SSE），`LLMProvider` 接口签名应如何设计？Main Loop 如何边收流字符边打印、同时正确拼接出完整 `schema.Message`？（提示：`GenerateStream` 返回 `<-chan StreamEvent` 与 `error`；用 `strings.Builder` 拼文本、`map[int]*ToolCall` 按 Index 缓冲增量 JSON，channel 关闭后统一反序列化；物理工具执行必须等 `[DONE]` 信号后才发生，绝不允许 JSON 流未完结前操作文件。）

---

## 05｜动作延伸：构建强扩展性的 Tool Registry 与分发机制

> [!abstract] 本讲主线
> 踏入第二章「极简工具与物理交互」。构建 **ToolRegistry**——模型意图（JSON）与系统代码（Go Function）之间的绝缘 Hub/Router。定义 `BaseTool` 接口实现动态挂载，用 `map[string]BaseTool` 做 O(1) 路由分发，并实现第一个物理工具 `read_file`，贯彻「底层强制兜底」的防御底线思维（长度截断）。

### 1. 为什么需要 Tool Registry

Main Loop 应永远是「瞎子/聋子」——不关心 bash 怎么调、read_file 参数格式。若用 if-else/switch 硬编码每个工具，代码将成垃圾山。Registry 充当 Hub + Router，三大核心职责：

| 职责 | 说明 |
|---|---|
| 动态挂载（Register） | 引擎启动时随时插拔工具（Go 中即实现特定接口的结构体） |
| 描述暴露（Expose Schema） | 每次推理前把已挂载工具的名称/描述/JSON Schema 打包交 Provider 翻译给模型 |
| 路由分发与执行（Dispatch & Execute） | 按 ToolCall 名字找到 Go 函数、丢 JSON 执行、封装统一 ToolResult 返回 Main Loop |

> [!note] 扩展性价值
> 未来给 Agent 加任何新能力，只需写独立源文件实现接口并 `Register`，**核心引擎（Main Loop）一行不改**。

### 2. 第 1 步：定义 BaseTool 接口

```go
// internal/tools/registry.go
type BaseTool interface {
   Name() string                                          // 全局唯一名（模型据此调用）
   Definition() schema.ToolDefinition                     // 元信息 + JSON Schema
   Execute(ctx context.Context, args json.RawMessage) (string, error) // 接收原始 JSON 字节
}
```

### 3. 第 2 步：Registry 路由与分发实现

```go
type Registry interface {
   Register(tool BaseTool)
   GetAvailableTools() []schema.ToolDefinition
   Execute(ctx context.Context, call schema.ToolCall) schema.ToolResult
}
type registryImpl struct {
   tools map[string]BaseTool // 以 Name 为 Key，O(1) 路由查找
}
func NewRegistry() Registry { return &registryImpl{tools: make(map[string]BaseTool)} }

func (r *registryImpl) Register(tool BaseTool) {
   name := tool.Name()
   if _, exists := r.tools[name]; exists {
       log.Printf("[Warning] 工具 '%s' 已经被注册，将被覆盖。\n", name)
   }
   r.tools[name] = tool
}
func (r *registryImpl) Execute(ctx context.Context, call schema.ToolCall) schema.ToolResult {
   tool, exists := r.tools[call.Name]
   if !exists { // 模型幻觉：请求不存在的工具 → 直接抛错误，模型看到后尝试纠正
       return schema.ToolResult{ToolCallID: call.ID, Output: fmt.Sprintf("Error: 系统中不存在名为 '%s' 的工具。", call.Name), IsError: true}
   }
   output, err := tool.Execute(ctx, call.Arguments)
   if err != nil {
       return schema.ToolResult{ToolCallID: call.ID, Output: fmt.Sprintf("Error executing %s: %v", call.Name, err), IsError: true}
   }
   return schema.ToolResult{ToolCallID: call.ID, Output: output, IsError: false}
}
```

### 4. 第 3 步：第一个物理工具 read_file（含防御底线）

```go
// internal/tools/read_file.go
type ReadFileTool struct{ workDir string } // 注入 WorkDir，限制只能在此目录及子目录操作
func NewReadFileTool(workDir string) *ReadFileTool { return &ReadFileTool{workDir: workDir} }
func (t *ReadFileTool) Name() string { return "read_file" }
func (t *ReadFileTool) Definition() schema.ToolDefinition {
   return schema.ToolDefinition{
       Name: t.Name(),
       Description: "读取指定路径的文件内容。请提供相对工作区的路径。",
       InputSchema: map[string]interface{}{
           "type": "object",
           "properties": map[string]interface{}{
               "path": map[string]interface{}{"type": "string", "description": "要读取的文件路径，如 cmd/claw/main.go"},
           },
           "required": []string{"path"},
       },
   }
}
type readFileArgs struct{ Path string `json:"path"` }
func (t *ReadFileTool) Execute(ctx context.Context, args json.RawMessage) (string, error) {
   var input readFileArgs
   if err := json.Unmarshal(args, &input); err != nil { // 延迟解析，格式错 → 错误回传模型
       return "", fmt.Errorf("参数解析失败: %w", err)
   }
   fullPath := filepath.Join(t.workDir, input.Path) // 生产环境需做路径穿越检测防 ../../etc/passwd
   file, err := os.Open(fullPath)
   if err != nil { return "", fmt.Errorf("打开文件失败: %w", err) }
   defer file.Close()
   content, err := io.ReadAll(file)
   if err != nil { return "", fmt.Errorf("读取文件内容失败: %w", err) }
   const maxLen = 8000 // 【核心防线】长度截断保护，防 Context 爆炸 / OOM
   if len(content) > maxLen {
       return fmt.Sprintf("%s\n\n...[由于内容过长，已被系统截断至前 %d 字节]...", string(content[:maxLen]), maxLen), nil
   }
   return string(content), nil
}
```

> [!warning] 底层强制兜底（Harness 真谛）
> Token 是金钱、Context 是生命线。绝不把系统安全性寄望于模型理智——在工具实现中**强制**截断超大读取，否则会引发高昂账单、上下文爆炸甚至 API 拒绝服务。

### 5. 运行验证：真实大脑 + 真实手脚

```go
// cmd/claw/main.go
workDir, _ := os.Getwd()
llmProvider := provider.NewZhipuOpenAIProvider("glm-4.5-air")
registry := tools.NewRegistry()
registry.Register(tools.NewReadFileTool(workDir)) // 挂载真实 read_file
eng := engine.NewAgentEngine(llmProvider, registry, workDir, false)
eng.Run(context.Background(), "请调用工具读取当前工作区 hello.txt 的内容并一句话总结")
```

日志流转：Registry 挂载 → Turn1 模型请求 `read_file {"path":"hello.txt"}` → 执行成功(120字节) → Turn2 模型读内容给出总结。

### 6. 反思：文件读取截断的演进

| 方案 | 说明 |
|---|---|
| 当前：8000 字符硬截断 | 单工具兜底防撑爆，但分析 20000 行核心类时永远看不到后半段 → 任务必败 |
| **工具输出卸载（Tool Call Offloading）** | 输出超阈值（数千至数万字符）时，Harness 自动将完整内容写入磁盘临时目录，向模型返回「头部预览 + 尾部预览 + 文件路径引用」摘要（如"文件过长共5000行已卸载至<path>，如需完整请调用read_file"），倒逼按需局部读取 |
| 结合全局 **Context Compaction** | 引擎全局层面监控 Token 用量达窗口阈值（75%~98%）触发压缩，保留架构决策/未解 Bug，裁剪冗余输出（第 12 讲揭晓） |

### 本讲小结

> [!note] 核心要点
> 1. **Registry 绝缘价值**：意图(JSON) 与代码(Go) 之间绝缘，扩充技能像堆乐高，不污染核心控制流。
> 2. **严格契约**：`BaseTool` 强制描述能力与 InputSchema，是模型准确调用的前提。
> 3. **底线防御**：read_file 主动加长度物理截断，OOM/超支风险在执行层被死死按住。

> [!question] 思考题（预告第 14/15 讲）
> 当前 `Registry.Execute` 把 error 以 `IsError:true` 文本回传，模型下个 Turn 自纠错（Self-Correction）。完全靠模型盲目试错重试在工业场景有何致命隐患？在 Registry 或外围框架层应如何设计防线控制失控重试？（提示：返回结构化错误标明是否可重试、设重试预算、区分工具风险等级、参数变化范围约束、熔断机制；三层防御：Registry 快速失败+错误分类 → 引擎层重试预算+循环检测 → 外围断路器+人工介入。）

---

## 06｜大道至简：解密 OpenClaw 最简工具集法则与 YOLO 执行哲学

> [!abstract] 本讲主线
> 触及 Harness 最反直觉的哲学内核：**极简主义 + YOLO 模式**。剖析 Context Bloat（上下文膨胀）为何让工具越多 Agent 越笨；回归 OS 本质，仅保留 4 个图灵完备原语（read/write/edit/bash）；并补齐 `write_file` 与 `bash` 两个改变世界的工具，在 bash 底层埋下 4 道「工作区约束 / 超时 / 自纠错回传 / 长度截断」物理边界。

### 1. 警惕 Context Bloat：为什么工具越多，Agent 越笨

迷思："给模型工具越多能力越强" → 催生臃肿框架与 MCP Server（GitHub MCP 20+工具耗上万 Token，Playwright MCP 几十个原语）。每次 Turn 思考都必须阅读全部工具 JSON Schema，导致：

| 后果 | 说明 |
|---|---|
| 极高成本与延迟 | 问一句"看 main.go"要发 3 万 Token 前置工具描述，金钱/时间指数上升 |
| **注意力分散（最致命）** | 工具越多，模型对核心指令注意力越弱，易幻觉，在几十个长得像的工具中调错那个 |
| 无尽适配维护 | 每加专用工具需维护反序列化+API 代码，第三方接口一变 Agent 罢工 |

### 2. 大道至简：图灵完备的 4 大原语

顶尖 Harness 回归 OS 本质——Agent 面对的就是终端与文件系统，无需为 git/grep/npm 单独写工具，因为已有终极接口 Shell（Bash）。OpenClaw 极简法则仅保留 4 工具：

| 原语 | 作用 |
|---|---|
| `read` | 读取文件内容（获取环境信息） |
| `write` | 创建新文件或完全覆盖 |
| `edit` | 精准局部代码替换（外科手术式，**下一讲专门实现多级降级**） |
| `bash` | 在当前工作区执行任意 Shell 命令（终极执行器） |

> [!note] 降维打击
> 模型经海量 GitHub/StackOverflow 训练，清楚如何用 `git status`、`grep -r`、`curl`。把 OS 能力直接还给模型，用自然语言驱动 bash，才是正确形态。无需写 `go_build` 等专用工具。

### 3. YOLO 哲学：放弃本地「安全剧场」

给 bash 后恐惧 `rm -rf /` → 想写一堆正则黑名单拦截。Harness 经验：本地开发者机器上，过度前置校验是**安全剧场**（形式化、对真实风险降低有限——模型总能绕过：把 rm 拆变量拼接、写恶意 Python 再运行）。为小概率事件引入复杂权限控制，只会让 Agent 日常变蠢且处处受限。

> [!warning] YOLO = 默认全权信任
> 本地开发阶段默认全权信任，直接在工作区执行；出错交给 Git 回滚。但**部署环境差异决定架构折中**——接入企业 IM 做远端线上运维时（第 16 讲），会在 Registry 的 **Middleware** 引入严格 Human-in-the-loop 人工审批。

### 4. 第 1 步：实现 write_file 工具

```go
// internal/tools/write_file.go
type WriteFileTool struct{ workDir string }
func (t *WriteFileTool) Name() string { return "write_file" }
// Definition: 参数 path(相对工作区), content(完整内容); required: ["path","content"]
func (t *WriteFileTool) Execute(ctx context.Context, args json.RawMessage) (string, error) {
   var input struct{ Path, Content string }
   if err := json.Unmarshal(args, &input); err != nil { return "", fmt.Errorf("参数解析失败: %w", err) }
   fullPath := filepath.Join(t.workDir, input.Path)        // 【防线】限制在 WorkDir
   if err := os.MkdirAll(filepath.Dir(fullPath), 0755); err != nil { return "", ... } // 自动建父目录
   if err := os.WriteFile(fullPath, []byte(input.Content), 0644); err != nil { return "", ... }
   return fmt.Sprintf("成功将内容写入到文件: %s", input.Path), nil
}
```

### 5. 第 2 步：终极原语 bash 工具（YOLO 核心，4 道驾驭边界）

```go
// internal/tools/bash.go
type BashTool struct{ workDir string }
func (t *BashTool) Name() string { return "bash" }
// Definition: 参数 command; 描述支持链式 &&，返回 stdout+stderr
func (t *BashTool) Execute(ctx context.Context, args json.RawMessage) (string, error) {
   var input struct{ Command string }
   if err := json.Unmarshal(args, &input); err != nil { return "", fmt.Errorf("参数解析失败: %w", err) }
   // 底线1：时间预算与超时控制，防卡死进程
   timeoutCtx, cancel := context.WithTimeout(ctx, 30*time.Second)
   defer cancel()
   // 底线2：绑定 WorkDir 执行目录
   cmd := exec.CommandContext(timeoutCtx, "bash", "-c", input.Command)
   cmd.Dir = t.workDir
   out, err := cmd.CombinedOutput()
   outputStr := string(out)
   // 超时 → 返回警告让模型知晓（而非崩溃）
   if timeoutCtx.Err() == context.DeadlineExceeded {
       return outputStr + "\n[警告: 命令执行超时(30s)，已被系统强制终止。如果是启动常驻服务，请...]", nil
   }
   // 底线3：错误原样回传（Self-Correction 自愈）——绝不返回 Go error 阻断程序！
   if err != nil {
       return fmt.Sprintf("执行报错: %v\n输出:\n%s", err, outputStr), nil
   }
   if outputStr == "" { return "命令执行成功，无终端输出。", nil }
   // 底线4：长度截断保护（防 OOM），8000 字节
   const maxLen = 8000
   if len(outputStr) > maxLen { return outputStr[:maxLen] + "\n\n...[终端输出过长，已截断至前 8000 字节]...", nil }
   return outputStr, nil
}
```

> [!note] 驾驭真谛
> 对业务意图给予最高自由度的 YOLO 信任，但在**底层资源分配和运行边界**上施加最冷酷的物理拦截（超时紧箍咒 + 长度截断）。

> [!tip] 跨平台与后台进程（读者讨论）
> 跨平台：用 `runtime.GOOS` 判断——Windows 用 `powershell -NoProfile -NonInteractive -Command`，否则 `bash -c`。后台常驻进程：加 `background` 标志 + `task_id` 字段，用 `cmd.Start()` 非阻塞拉起，`TaskManager` 全局变量保存子进程 Cmd/Buffer，后续 Turn 通过 `logs` 查看日志（呼应第 8 讲并发与第 14 讲错误自愈）。

### 6. 运行验证：多工具组合跨维打击

注册三件套后，下达「查看 Go 版本 → 写 helloworld.go → 编译运行」任务（`EnableThinking=false`）。日志展示 4 个 Turn 全自动：
- Turn1：`bash go version` → Go 1.26.0
- Turn2：`write_file helloworld.go` → 成功
- Turn3：`bash go run helloworld.go` → 输出预期
- Turn4：模型总结完成

> [!warning] 极简≠封闭
> 面对未见过的内部工具，可通过 bash 包内部 CLI（`AGENTS.md` 告知 `./my_biz_cli --user=xxx`）、封装 `.claw/skills/` Markdown（第 10 讲）、或加通用 `mcp_client` 桥接。4 工具是「生存底座」，强调收敛底层爆炸半径。

### 本讲小结

> [!note] 核心要点
> 1. **拒绝 Context Bloat**：工具 Schema 越少，注意力越集中、Token 越省。
> 2. **极简 4 原语**：read/write/edit/bash 图灵完备，bash 让模型自助调用任意 CLI（Git/Grep/NPM）。
> 3. **YOLO + 物理兜底**：本地默认全信任，但 bash 底层用 `context.WithTimeout` 超时 + 长度截断守住边界。

> [!question] 思考题（预告后台进程）
> bash.go 的 30s 超时在 `npm run dev` 等常驻进程会被 Kill，导致无法 curl 测试。如何改进极简 bash 工具，让模型既能安全拉起后台 Daemon，又不阻塞 Main Loop，还能在后续 Turn 查看其日志？（提示：nohup 理念 / TaskManager 全局变量管理子进程 Cmd 与 Buffer。）

---

## 07｜容错艺术：实现支持多级模糊匹配的稳健 Edit 工具

> [!abstract] 本讲主线
> 给 Agent 配一把「外科手术刀」`edit_file`。核心是正面接纳大模型的**格式幻觉（缩进幻觉）**，在底层工具里实现 **L1–L4 多级模糊匹配降级链（Chain of Responsibility）**，用确定性代码兜住概率性失误，避免 `old_text not found` 死循环。并坚守「匹配多处绝不替换」的唯一性安全底线。

### 1. 为什么需要 Edit 工具（而非 write/bash）

| 方案 | 问题 |
|---|---|
| `write_file` 全量覆盖 | 2000 行文件需重新生成一遍，极耗 Token、长文本易截断/引入新语法错误 |
| `bash` + sed/awk | 大模型处理含转义字符的多行正则翻车率 >80%，易搞坏整个文件 |

> [!note] 方案选型
> 早期尝试让 LLM 输出 unified diff 再用 `git apply`/`patch`，**失败率极高**——LLM 有严重的「行号幻觉」和「缩进幻觉」。LLM 更擅长（且被训练为）输出"把 A 替换为 B"的自然结构，而非冷冰冰的 diff 符号。

### 2. 大模型的「缩进幻觉」

`edit_file` 的 Schema 极简：`path` / `old_text` / `new_text`。但 LLM 输出的 `old_text` 常丢失缩进（如原代码 8 空格缩进，模型吐出无缩进版）。精确 `strings.Replace` 直接失败 → 无容错的 Harness 报 `Error: old_text not found` → 模型下轮拼命重试仍不带缩进 → **死循环**。

### 3. 降级策略：L1–L4 多级模糊匹配链

> [!note] 核心：把容错做在底层工具里，吸收大模型误差

| 级别 | 策略 | 解决的问题 |
|---|---|---|
| **L1** | 绝对精确匹配（`strings.Count==1` 才替换） | 最快最安全 |
| **L2** | 换行符归一化（`\r\n`→`\n`） | Windows/Unix 换行符幻觉 |
| **L3** | `TrimSpace` 忽略首尾空行/空格 | 首尾多余空白 |
| **L4（核心）** | 逐行切分、去每行首尾空格后滑动窗口比对 | 消除缩进差异（缩进幻觉） |

**唯一性安全底线**：任何级别若 `count > 1`，**绝不盲目替换**，抛错要求模型提供更多上下行精确锁定（如两个同名初始化函数）。`count==0` 同样报错提示先 `read_file`。

### 4. 代码实战：fuzzyReplace + lineByLineReplace

```go
// internal/tools/edit_file.go
func fuzzyReplace(originalContent, oldText, newText string) (string, error) {
   // L1: 精确匹配
   count := strings.Count(originalContent, oldText)
   if count == 1 { return strings.Replace(originalContent, oldText, newText, 1), nil }
   if count > 1 { return "", fmt.Errorf("old_text 匹配到了 %d 处，请提供更多的上下文代码以确保唯一性", count) }
   // L2: 换行符归一化
   normalizedContent := strings.ReplaceAll(originalContent, "\r\n", "\n")
   normalizedOld := strings.ReplaceAll(oldText, "\r\n", "\n")
   count = strings.Count(normalizedContent, normalizedOld)
   if count == 1 { return strings.Replace(normalizedContent, normalizedOld, newText, 1), nil }
   // L3: TrimSpace 匹配
   trimmedOld := strings.TrimSpace(normalizedOld)
   if trimmedOld != "" {
       count = strings.Count(normalizedContent, trimmedOld)
       if count == 1 { return strings.Replace(normalizedContent, trimmedOld, newText, 1), nil }
   }
   // L4: 逐行去缩进匹配
   return lineByLineReplace(normalizedContent, normalizedOld, newText)
}
// 滑动窗口：按行切分，旧块每行 TrimSpace，在原始文件中连续逐行比对
func lineByLineReplace(content, oldText, newText string) (string, error) {
   contentLines := strings.Split(content, "\n")
   oldLines := strings.Split(strings.TrimSpace(oldText), "\n")
   if len(oldLines) == 0 || len(contentLines) < len(oldLines) { return "", fmt.Errorf("找不到该代码片段") }
   for i := range oldLines { oldLines[i] = strings.TrimSpace(oldLines[i]) }
   matchCount, matchStartIndex, matchEndIndex := 0, -1, -1
   for i := 0; i <= len(contentLines)-len(oldLines); i++ {
       isMatch := true
       for j := 0; j < len(oldLines); j++ {
           if strings.TrimSpace(contentLines[i+j]) != oldLines[j] { isMatch = false; break }
       }
       if isMatch { matchCount++; matchStartIndex = i; matchEndIndex = i + len(oldLines) }
   }
   if matchCount == 0 { return "", fmt.Errorf("在文件中未找到 old_text，请大模型先调用 read_file 仔细确认文件内容") }
   if matchCount > 1 { return "", fmt.Errorf("模糊匹配到了 %d 处相似代码，请提供更多上下行代码以精确定位", matchCount) }
   newContentLines := append([]string{}, contentLines[:matchStartIndex]...)
   newContentLines = append(newContentLines, newText) // 直接整体插入（注：未做缩进前缀补齐）
   newContentLines = append(newContentLines, contentLines[matchEndIndex:]...)
   return strings.Join(newContentLines, "\n"), nil
}
```

`Execute` 流程：读取原文件 → `fuzzyReplace` → 写回磁盘；报错（匹配多处等）原样返回让模型自行纠正。

> [!warning] 已知局限（L4 缩进补齐）
> L4 直接把 `newText` 整体插入，若目标块在深层嵌套（如前 12 空格缩进）而 `newText` 仅 4 空格，替换后格式难看。优化思路：命中后提取原匹配块第一行非空行的基础缩进前缀，补齐到 `newText` 每行前（读者讨论：缩进对齐可放 edit_file 内降低交互轮数，或交由后续 bash format 如 `mvn spotless:apply` 统一格式化）。

### 5. 运行验证：容错生效

挂载 `edit_file` 后给 server.go 做局部替换（关闭慢思考）。模型先 `read_file` 再 `edit_file`；即便模型吐出的 `old_text` 丢失缩进，L4 在底层悄无声息匹配成功，server.go 被精准替换。

### 本讲小结

> [!note] 核心要点
> 1. **正视缺陷**：LLM 是概率引擎，要求 100% 精确缩进/符号不现实，硬抗致死循环。
> 2. **降级管线**：L1→L4 匹配算法像「宽容眼镜」自动矫正幻觉。
> 3. **唯一性底线**：`count>1` 报错误丢回模型，完美利用 Self-Correction 能力。

> [!question] 思考题
> L4 直接整体插入 `newText` 未处理缩进前缀。如何在 `lineByLineReplace` 命中时提取目标行原「基础缩进前缀」并自动补齐到 `newText` 每行前？（提示：取匹配块首非空行的行首空白字符，逐行前缀拼接。）

---

## 08｜并发提效：如何让 Agent 在单轮中并行调用多个互相独立的工具？

> [!abstract] 本讲主线
> 重构 Main Loop 工具分发为 **Fork-Join 并发模型**：用 `sync.WaitGroup + Goroutine + 预分配切片` 将 O(N) 串行 I/O 降为 O(Max(N))。核心理论是**独立性假设**——同一 Turn 内并发的 ToolCall 默认互不依赖，引擎无脑并行，错误回传靠 Self-Correction 兜底。并做「Data Race / TOCTOU」思维实验引出文件级 RWMutex 与「只读并发、涉写串行」策略。

### 1. Parallel Tool Calling 的独立性假设

现状：前沿模型（Claude 4.x / GLM-5.x）原生支持 **Parallel Tool Calling**，一次 Response 同吐多个 `read_file`。但 02 讲的 Main Loop 仍串行处理。

> [!note] 业界做法（OpenClaw/Claude Code）
> **假设同一 Turn 内并发的工具调用互不依赖、互相独立，引擎无脑并行。** 依据：经 RLHF 微调后模型很清楚——若有强先后依赖，必须分两个 Turn 完成（Turn1 输出 write_file，等下一个 Turn 的 ToolResult 回来后再输出 bash）。若模型犯傻同 Turn 下发依赖操作报错，那是模型规划问题，靠 YOLO + Self-Correction 让它在下轮改分步执行。

### 2. 架构演进：Fork-Join 模式

引入 Goroutine + `sync.WaitGroup`，将耗时从 O(N) 降到 O(Max(N))，I/O 密集型甚至数量级提升。

### 3. 核心改造：并发 + 预分配切片（loop.go）

```go
if len(actionResp.ToolCalls) == 0 { break }
log.Printf("[Engine] 模型请求并发调用 %d 个工具...\n", len(actionResp.ToolCalls))
// 1. 预分配固定长度切片，各协程写入专属 idx 坑位（无锁、保序）
observationMsgs := make([]schema.Message, len(actionResp.ToolCalls))
var wg sync.WaitGroup
// 2. 为每个工具 Fork 一个 Goroutine
for i, toolCall := range actionResp.ToolCalls {
    wg.Add(1)
    go func(idx int, call schema.ToolCall) { // 传参避免闭包捕获陷阱
        defer wg.Done()
        result := e.registry.Execute(ctx, call)
        obsMsg := schema.Message{Role: schema.RoleUser, Content: result.Output, ToolCallID: call.ID}
        observationMsgs[idx] = obsMsg // 线程安全：不同索引
    }(i, toolCall)
}
wg.Wait() // 3. Join 阻塞等待全部完成
// 4. 聚合：按原顺序一次性追加到上下文
for _, obs := range observationMsgs { contextHistory = append(contextHistory, obs) }
```

> [!note] 三个驾驭细节
> 1. **并发安全陷阱**：Go 1.22 前 for 循环启动协程直接用外部变量会捕获最后一个值；用 `go func(idx int, call schema.ToolCall)` 传参规避。
> 2. **无锁设计**：预分配 `make([]schema.Message, len)` 让每个协程写专属 idx，去掉 `sync.Mutex`，最大化多核并行。
> 3. **顺序对齐**：模型期望 `[ResultA, ResultB]` 反馈；预分配切片天然保留原始意图顺序，避免乱序导致模型阅读混乱。

### 4. 思维实验：并发竞争风险与规避

| 风险 | 说明 | 解法 |
|---|---|---|
| Data Race（数据竞争） | 同 Turn 两个工具针对同一文件（如两个并行 edit_file）无锁并发 I/O 必损坏 | Registry 层引入**基于文件路径的细粒度锁**：`sync.Map` 为每路径维护独立 `RWMutex`，协程「先获锁后操作」 |
| TOCTOU | RWMutex 仅保证单次 I/O 原子性，无法保证跨操作顺序语义（如「读-决策-写」窗口内内容被并发写改） | 从源头约束场景：探索阶段（read/list/grep）天然独立可并发；执行阶段（edit/write/bash）有依赖应串行 |

> [!warning] 实战说明（本讲取舍）
> 为保持 Fork-Join 核心逻辑清晰，本讲坚持「独立性假设」、避开同文件读写（测试用安全并发读）。**生产部署须自行补齐物理路径 RWMutex 锁，并评估「只读并发、涉写串行」批次级调度**（由引擎而非模型检查批次：全只读→并发；含任意写→退化顺序）。

> [!tip] 延伸：物理「阉割」cat/sed 偏好
> 模型天生爱用 `cat`/`sed`（高效手段），即便 System Prompt 定义工具场景也难杜绝（概率性）。最彻底做法：在 BashTool 执行前或 Registry Middleware 写正则过滤器，发现 bash 含 `cat`/`sed` 操作文件则拦截报错「严禁在 bash 使用 cat/sed，请改用 read_file/edit_file」。

### 5. 运行验证：并发速度狂飙

创建 a.txt/b.txt/c.txt，下达「同时读取三文件并综合」（开启慢思考促使统筹规划）。日志显示 `[Go-0/1/2]` 交错并行执行，总耗时≈最慢一个文件时间。

### 本讲小结

> [!note] 核心要点
> 1. **拥抱独立性假设**：并发依赖由模型生成侧控制，Harness 无脑并行压榨 I/O。
> 2. **Go 并发美学**：WaitGroup + Goroutine + 预分配 slice，数行实现线程安全且保序的 Fork-Join。
> 3. **效能跃迁**：后续引入长编译 Bash / 拉取网页等耗时工具时主干不阻塞。

> [!question] 思考题
> 若挂载 `fetch_web_url`/`query_jira_api`，模型一次吐 50 个并发网络请求会被 Rate Limit 封杀。如何在保留 WaitGroup 聚合能力下，为 for 循环引入全局最大并发控制（Concurrency Token / Semaphore，如最多 5 个同时运行）？（提示：用带缓冲的 Channel 作信号量，`ch <- struct{}{}` 获取令牌、`<-ch` 释放。）


---

## 复习检查清单

> [!question] 全书自测
> 1. **Harness 与 Framework 的本质区别**是什么？为什么说 Harness 是"动态运行时"而 Framework 是"静态编排"？
> 2. "Agent 的尽头是 **操作系统**"这个比喻里，**大模型 ↔ CPU、Context ↔ 内存**分别对应什么？提示的工程含义是什么？
> 3. 四层架构（入口交互层 / 核心引擎层 / 上下文工程层 / 工具与执行层）各层的职责与边界？
> 4. **Main Loop（ReAct 循环）**的最小骨架有几步？循环终止条件怎么判定？
> 5. 为什么要剥离独立的 **Thinking 阶段**（慢思考）？它对输出质量与成本各有什么影响？
> 6. Provider 抽象层要统一哪几个能力？接入新厂商时需要改动哪些地方？
> 7. **Tool Registry** 的设计要点：工具描述符（schema）由谁生成？分发失败的兜底策略是什么？
> 8. "最简工具集法则"主张什么？工具太多会带来什么问题？
> 9. Edit 工具为什么要做**多级模糊匹配**？各级降级顺序是怎样的？
> 10. 单轮并行调用多个工具时，如何保证**顺序无关的合并**与并发上限？
> 11. **[[上下文工程]]**：Prompt 动态组装、Session 隔离、**Context Compaction** 阶梯降级三者如何配合？
> 12. 持久化记忆（TODO / 文件）解决了会话间的什么问题？
> 13. Error Recovery 与**防死循环**的机制：靠什么检测反复失败？熔断阈值怎么定？
> 14. 防御纵深（沙箱、审批、权限）里，哪些是必须的，哪些是可选的？
> 15. Subagent 与主循环的关系？成本追踪与 **Benchmark** 该统计哪些指标？

## 相关笔记

- [[Agent Harness|Harness]]
- [[Agent]]
- **Main Loop**
- [[ReAct]]
- [[上下文工程]]
- **Context Compaction**
- [[工具调用]]
- **Middleware**
- [[Subagent|SubAgent]]
- **操作系统**
- [[Go]]
