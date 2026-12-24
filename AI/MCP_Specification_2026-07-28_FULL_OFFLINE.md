---
title: "MCP Specification 2026-07-28 (Full Offline)"
source: "eaa7cc0ad135f85d.txt"
author: "Model Context Protocol (modelcontextprotocol.io)"
tags:
  - AI
  - MCP
  - 协议规范
  - LLM
  - 复习笔记
date: 2026-09-22
type: review-note
pages: 344
status: 精读完成
rating: 核心必复习
source_chars: 351225
---

# MCP Specification 2026-07-28（完整离线版）

> [!abstract] 全文主线
> **Model Context Protocol（MCP）** 是一个开放协议，标准化「LLM 应用」与「外部数据源 / 工具」之间的集成方式。它用 **JSON-RPC 2.0** 作为消息格式，定义了**生命周期协商**、**传输层**、**服务端原语**（Tools / Resources / Prompts）、**客户端原语**（Sampling / Roots / Elicitation）与**通用 Utilities**（ping / completion / logging / caching / pagination），并配套 **OAuth 2.1 授权**与一套**安全与信任原则**。
> 本文档为 2026-07-28 版完整离线集合（31 个官方网页、按目录顺序保留）。阅读后应能回答：initialize 握手如何协商能力？stdio 与 Streamable HTTP 传输差异？Tools/Resources/Prompts 的 list/call/read 请求字段？Sampling 如何让服务器反向调用 LLM？OAuth 2.1 + PKCE 如何落地？

> [!note] 关键词约定（RFC 2119）
> 文中 **MUST / MUST NOT / REQUIRED / SHALL / SHALL NOT / SHOULD / SHOULD NOT / RECOMMENDED / MAY / OPTIONAL** 一律按 **RFC 2119** / **BCP 14** 解释——**仅当全大写时**具有规范强制力。这是 RFC 类文档的核心价值，本笔记逐条保留。

---

## 目录（31 个网页，按官方顺序）

- [[#01 Specification]]
- [[#02 Key Changes]]
- [[#03 Deprecated Features]]
- [[#04 Architecture]]
- [[#05 Overview]]
- [[#06 Versioning and Compatibility]]
- [[#07 Overview - Message Patterns]]
- [[#08 Multi Round-Trip Requests]]
- [[#09 Subscriptions]]
- [[#10 Cancellation]]
- [[#11 Progress]]
- [[#12 Overview - Transports]]
- [[#13 stdio]]
- [[#14 Streamable HTTP]]
- [[#15 Authorization]]
- [[#16 Authorization Server Discovery]]
- [[#17 Client Registration]]
- [[#18 Authorization Security Considerations]]
- [[#19 Roots]]
- [[#20 Sampling]]
- [[#21 Elicitation]]
- [[#22 Server - Overview]]
- [[#23 Discovery]]
- [[#24 Prompts]]
- [[#25 Resources]]
- [[#26 Tools]]
- [[#27 Caching]]
- [[#28 Completion]]
- [[#29 Logging]]
- [[#30 Pagination]]
- [[#31 Schema Reference]]

> [!tip] 阅读建议
> 先打通 **04 Architecture → 05 Overview（生命周期）→ 12-14 Transports**，再分块看原语（19-26）与授权（15-18）。第 31 章 Schema Reference 是字段字典，用到时查。

> [!warning] 本版（2026-07-28）已 vs 旧版重大变更
> 任务简报提到「生命周期 `initialize` / `initialized`」——但在 **2026-07-28 版已被移除**：协议改为**无状态**，握手被删除（见 [[#02 Key Changes]] 第 2 条）。每个请求自带 `protocolVersion` 与 `clientCapabilities`（放在 `_meta`），版本协商改由 `server/discover` 完成。请以此版为准，不要按旧版 `initialize` 流程记忆。

---

## 01 Specification

> [!abstract] 全文主线
> MCP 是开放协议，用 **JSON-RPC** 2.0 标准化「LLM 应用」与「外部数据/工具」的连接。核心三角色：**Host**（发起连接的 LLM 应用）、**Client**（Host 内与单个 Server 1:1 连接的连接器）、**Server**（提供上下文与能力的服务）。

### 1 Overview

- MCP 为应用提供标准化的方式：
  - **Share contextual information** with language models（与模型共享上下文）
  - **Expose tools and capabilities** to AI systems（向 AI 暴露工具/能力）
  - **Build composable integrations and workflows**（构建可组合集成与工作流）
- 协议用 **JSON-RPC** 2.0 在以下两者间建立通信：
  - **Hosts**：发起连接的 LLM 应用
  - **Clients**：Host 应用内部的连接器
- 本规范基于 `schema.ts` 的 TypeScript 定义，是**权威协议要求**。

### 2 Key Details

#### 2.1 Base Protocol

- 消息格式：**JSON-RPC** 2.0
- 请求是**无状态、自包含**的（stateless, self-contained）
- **逐请求能力协商**（per-request capability negotiation）——每个请求自带能力与版本

#### 2.2 Features

| 提供方 | 提供的特性 |
|---|---|
| **Servers** | **Resources**（用户/模型可用的上下文与数据）、**Prompts**（面向用户的模板化消息与工作流）、[[工具调用|Tools]]（供 AI 模型执行的函数）、**Elicitation**（服务器主动请求用户补充信息） |
| **Clients** | Configuration、Progress tracking（进度）、Cancellation（取消）、Error reporting（错误上报） |

#### 2.3 Additional Utilities

> 通用辅助能力（详见 [[#27 Caching]]、[[#28 Completion]]、[[#29 Logging]]、[[#30 Pagination]] 等）。

#### 2.4 Extensions

- 扩展是**可选**的，增加模块化/专用/实验性功能；**永远 opt-in**，需要 client 与 server 在初始化时显式协商。
- 知名扩展：`Tasks`（异步长任务，轮询 + 中途输入 + 持久句柄）、`Skills over MCP`（通过 MCP 发现并消费的富结构化智能体工作流指令）、`MCP Apps`（会话内联渲染的交互式 UI 元素：图表/表单/视频播放器）。

### 3 Security and Trust & Safety

> [!note] 核心考点
> MCP 通过「任意数据访问 + 代码执行路径」提供强能力，因此**所有实现者都必须认真处理安全与信任**。协议本身无法在协议层强制这些原则，需由实现者落实。

#### 3.1 Key Principles

1. **User Consent and Control（用户同意与控制）**
   - 用户必须**显式同意并理解**所有数据访问与操作
   - 用户必须保留对「共享什么数据、采取什么动作」的控制
   - 实现者应提供清晰的 UI 用于审查与授权活动
   - Hosts 在把用户数据暴露给 servers **之前必须获得显式用户同意**
   - Hosts **未经用户同意不得**把 resource 数据传到别处
2. **Data Privacy（数据隐私）**
   - 用户数据应受适当访问控制保护

#### 3.2 Implementation Guidelines

> [!warning] 易错点
> MCP **本身无法在协议层强制**上述安全原则。实现者 **SHOULD**：
> 1. 在应用中构建健壮的**同意与授权流程**
> 2. 提供清晰的安全影响文档
> 3. 实现适当的访问控制与数据保护
> 4. 在集成中遵循安全最佳实践
> 5. 在功能设计中考虑隐私影响

#### 3.3 Tool Safety

- [[工具调用|Tools]] 代表**任意代码执行**，必须以恰当谨慎对待。
- 工具行为描述（如 annotations）**视为不可信**，除非来自受信任的 server。
- Hosts 在调用任何 tool **之前必须获得显式用户同意**。
- 用户在授权前**应理解**每个 tool 的作用。

---

## 02 Key Changes

> [!abstract] 全文主线
> 相对上一版（2025-11-25）的变更。**最重要**：协议改为无状态、移除 `initialize` 握手、引入 `server/discover` 与 **MRTR（Multi Round-Trip Requests）** 模式、用 `subscriptions/listen` 取代 GET/SSE 订阅、错误码区间重新分配。

### 1 Major changes（9 条）

1. **移除协议级 session 与 `Mcp-Session-Id`**（Streamable HTTP）：`tools/list`、`resources/list`、`prompts/list` 不再随连接变化。需要跨调用状态的 server 用**显式、server 生成的 handle** 作为普通 tool 参数传递（SEP-2567）。
2. **MCP 改为无状态**：移除 `initialize` / `notifications/initialized` 握手。每个请求在 `_meta` 携带协议版本与客户端能力：
   - `io.modelcontextprotocol/protocolVersion`
   - `io.modelcontextprotocol/clientCapabilities`
   - Clients **SHOULD** 每次请求标识自己（`io.modelcontextprotocol/clientInfo`）
   - Servers **SHOULD** 在每个结果的 `_meta` 标识自己（`io.modelcontextprotocol/serverInfo`）
   - 版本不匹配返回 `UnsupportedProtocolVersionError`（SEP-2575）
3. **新增 `server/discover`**：servers **MUST** 实现以通告支持的协议版本、能力、身份。Clients **MAY** 在任何其他请求前调用它做前置版本选择，或作为 STDIO 的向后兼容探测（SEP-2575）。
4. **用 `subscriptions/listen` 取代 HTTP GET 端点与 `resources/subscribe` / `resources/unsubscribe`**：单个长生命周期 POST-response 流，用于已 opt-in 的 server→client 变更通知。Clients opt-in 到具体类型（`toolsListChanged`、`promptsListChanged`、`resourcesListChanged`、`resourceSubscriptions`）；server 确认并用 `io.modelcontextprotocol/subscriptionId` 标记通知。**请求级通知**（如 `notifications/progress`、`notifications/message`）仍流经「对应请求的 response 流」，而非 listen 流（SEP-2575）。
5. **移除 `ping`、`logging/setLevel`、`notifications/roots/list_changed`**：日志级别改为按请求通过 `_meta` 的 `io.modelcontextprotocol/logLevel` 设置；servers **MUST NOT** 为未带该字段的请求发出 `notifications/message`（SEP-2575）。
6. **把实验性 `tasks` 移出核心协议**到官方扩展 `io.modelcontextprotocol/tasks`：以 `tasks/get` 轮询取代阻塞的 `tasks/result`，新增 `tasks/update` 用于 client→server 输入，移除 `tasks/list`，允许 server 主动返回 task handle（无需逐请求 opt-in）（SEP-2322）。
7. **引入 MRTR（Multi Round-Trip Requests）模式**，取代原先 server 主动发起的请求（`roots/list`、`sampling/createMessage`、`elicitation/create`）：server 返回 `InputRequiredResult`（`resultType:"input_required"`），其 `inputRequests` 携带所需补充信息；client 在**重放原请求**时附上 `inputResponses`（SEP-2322）。
8. **所有结果都带必填 `resultType` 字段**：`"complete"` 普通结果、`"input_required"` 中间结果。Client **MUST** 把「旧协议 server 省略该字段」的结果当作 `"complete"`（SEP-2575）。
9. **从 Streamable HTTP 移除 SSE 流可恢复性与消息重投**（`Last-Event-ID` 头与 SSE event ID）：断流会丢失在途请求；client **MUST** 以新 request ID 作为新请求重新发起（SEP-2575）。

### 2 Minor changes（12 条）

1. 在 `ClientCapabilities` 与 `ServerCapabilities` 增加 `extensions` 字段，支持核心协议之外的可选扩展（SEP-414）。
2. 文档化 `_meta` 键的 **OpenTelemetry** trace context 传播约定：`traceparent`、`tracestate`、`baggage`（SEP-414）。
3. Servers **SHOULD** 以**确定性顺序**返回 `tools/list`，以支持 client 端缓存、提升 LLM prompt 缓存命中率。
4. 在 Streamable HTTP POST 请求上要求标准 MCP 请求头 `Mcp-Method`、`Mcp-Name`；支持通过 `x-mcp-header` 从 tool 参数带自定义头（SEP-2549）。
5. 通过新 `CacheableResult` 接口，在 `tools/list`、`prompts/list`、`resources/list`、`resources/read`、`resources/templates/list` 的结果上要求 `ttlMs` 与 `cacheScope` 字段：`ttlMs` 是新鲜度提示（毫秒），`cacheScope`（`"public"`/`"private"`）控制共享中介能否缓存。两者补充既有 listChanged 通知（SEP-2243）。
6. 资源未找到错误码由 `-32002` 改为 `-32602`（Invalid Params），与 JSON-RPC 规范对齐。
7. 授权 server **SHOULD** 按 **RFC 9207** 在授权响应中带 `iss`；MCP client **MUST** 在校验 present `iss` 与记录的 issuer 一致后才可兑换授权码（SEP-2468）。
8. MCP client 在 Dynamic Client Registration 时**必须指定**恰当的 `application_type`，避免 OpenID Connect redirect URI 冲突（SEP-837）。
9. 客户端凭证**绑定**到签发它的授权 server：client **MUST** 按 issuer 标识持久化凭证、**MUST NOT** 复用到不同 AS、**MUST** 在 AS 变更时重新注册（SEP-2352）。
10. 放宽 `inputSchema` / `outputSchema` 允许任意 JSON Schema 2020-12 关键字，`structuredContent` 允许任意 JSON 值；新增 `$ref` 解析要求与组合关键字资源上限（SEP-2106）。
11. 移除 `notifications/elicitation/complete` 通知与 URL 模式 elicitation 请求的 `elicitationId`（均于 2025-11-25 引入）。在 MRTR 模式下 client 通过重放原请求得知带外交互结果，故不再需要 server 主动完成信号；需跨重试关联的 server 在 `requestState` 编码自身标识（SEP-2577）。
12. 定义**错误码分配策略**，划分 JSON-RPC server-error 区间：`-32000`~`-32019` 仍实现自定义（既有 SDK 用法保留），`-32020`~`-32099` 保留给 MCP 规范。相应重编号：`HeaderMismatch -32001→-32020`、`MissingRequiredClientCapability -32003→-32021`、`UnsupportedProtocolVersion -32004→-32022`；并把 `HeaderMismatchError` 加入 schema（此前只在传输层散文里）（SEP-2596）。

### 3 Deprecated（本版弃用清单）

1. **弃用 Roots、Sampling、Logging**（SEP-2577）：弃用窗口内仍完全可用，但新实现不应新增支持。迁移：用 tool 参数/resource URI/server 配置传目录文件代替 Roots；直接对接 LLM provider API 代替 Sampling；stdio 写 stderr 或用 OpenTelemetry 代替 Logging。
2. **把 HTTP+SSE 传输**（自 2025-03-26 弃用）依特性生命周期策略重分类为 Deprecated（SEP-2596）：迁移到 Streamable HTTP。
3. **把 `includeContext` 取值 `"thisServer"` / `"allServers"`**（自 2025-11-25 软弃用）重分类为 Deprecated（SEP-2596）：省略该字段或用 `"none"`，最迟随 Sampling 特性一起移除。
4. **弃用 OAuth 2.0 Dynamic Client Registration（RFC7591）**作为客户端注册机制，改用 Client ID Metadata Documents（SEP-2596）：对不支持 CIMD 的 AS 仍可用作向后兼容。

### 4 Other schema changes

1. `schema.json` 现在正确反映 TypeScript 定义中 `minimum`/`maximum`/`default` 是 `number` 而非仅 `integer`（因生成器曾用 `--defaultNumberType integer` 导致）。

### 5 Governance and process updates

1. 采用规范**特性生命周期策略**，定义 Active / Deprecated / Removed 三态、至少 12 个月弃用窗口、以及弃用注册表（SEP-2596）。

### 6 Process changes

1. 形式化基于 PR 的 SEP 工作流：`seps/` 目录下 markdown 文件、PR 派生编号、sponsor 责任、通过 PR label 管理状态（SEP-1850）。

---

## 03 Deprecated Features

> [!abstract] 全文主线
> 当前处于 **Deprecated** 状态的特性注册表。Deprecated 特性仍是规范一部分但计划移除：新实现 **SHOULD NOT** 采用，既有实现 **SHOULD** 在「最早移除」前迁移。「最早移除」只是具备移除资格的时间点，实际移除由 Core Maintainer 在发版准备时决定，可能更晚。

### 1 Deprecated（注册表）

| Feature | Deprecation SEP | Deprecated in | Migration path | Earliest removal |
|---|---|---|---|---|
| **Roots** | SEP-2577 | 2026-07-28 | 通过 tool 参数 / resource URI / server 配置传目录文件 | 2027-07 |
| **Sampling** | SEP-2577 | 2026-07-28 | 直接对接 LLM provider API | 2027-07 |
| **Logging** | SEP-2577 | 2026-07-28 | stdio 写 stderr；用 OpenTelemetry 观测 | 2027-07 |
| `includeContext: "thisServer"/"allServers"` | (软弃用 2025-11-25) | 2025-11-25 | 省略字段或用 `"none"` | 跟随 Sampling |
| HTTP+SSE transport | SEP-2596 | 2025-03-26 | 迁移到 Streamable HTTP | — |
| Dynamic Client Registration (RFC7591) | PR #2858 | — | Client ID Metadata Documents | — |

### 2 Removed

- 尚无特性在本策略下被移除。当某 Deprecated 特性被移除时，其行移到本节并链接记录移除的 changelog 条目。

> [!warning] 易错点
> 注意：本版**弃用**了 **Roots**、**Sampling**、**Logging** 三大客户端原语（2027-07 最早移除）。但它们在 [[#19 Roots]]、[[#20 Sampling]]、[[#29 Logging]] 章节仍完整描述且当前可用——复习时按「将被弃用但暂可用」理解，不要当成已删除。

---

## 04 Architecture

> [!abstract] 全文主线
> MCP 采用 **client-host-server** 架构，每个 host 可运行多个 client 实例。MCP 是**无状态协议**：每个请求自包含、自带协议版本与能力。架构在维持清晰安全边界、隔离关注点的同时让用户跨应用集成 AI 能力。基于 JSON-RPC，聚焦 client/server 间的上下文交换与 sampling 协调。

### 1 Core Components

#### 1.1 Host

Host 进程是容器与协调者：
- 创建并管理多个 client 实例
- 控制 client 连接权限与生命周期
- 强制执行安全策略与同意要求
- 处理用户授权决策
- 协调 AI/LLM 集成与 sampling
- 管理跨 client 的上下文聚合

#### 1.2 Clients

每个 client 由 host 创建，与**恰好一个** server 通信：
- 与特定 server 保持 1:1 关系
- 在**每个请求**上附带协议版本与能力
- 双向路由协议消息
- 管理订阅与通知
- 维护 server 之间的安全边界

#### 1.3 Servers

Servers 提供专门的上下文与能力：
- 通过 MCP 原语暴露 **Resources**、[[工具调用|Tools]]、**Prompts**
- 独立运行、职责聚焦
- 通过回复中的 `InputRequiredResult` **请求 client 输入**（sampling / elicitation / roots）
- 必须尊重安全约束
- 可以是本地进程或远程服务

> [!note] 核心考点（架构边界）
> - 一个 **Host** 管理**多个 Client**；一个 **Client** 只连**一个 Server**（1:1）。
> - **Server 看不到整个对话**，也不能「窥探」其他 server——完整对话历史留在 Host，server 只收到必要上下文（设计原则之三）。

### 2 Design Principles

1. Servers 应**极易构建**（简单接口最小化实现开销）
2. Servers 应**高度可组合**（多 server 无缝组合、共享协议互操作）
3. Servers **不应能读取整个对话**，也不能「看进」其他 server（Host 强制安全边界、跨 server 交互受 Host 控制）
4. 能力可**渐进式**加入 server 与 client（核心协议只给最小必需功能，附加能力按需协商；server/client 独立演进、保持向后兼容）

> [!tip] 设计取向
> Host 承担复杂编排；Server 聚焦特定明确能力；模块化支持可扩展；协议为未来扩展而设计。

### 3 Capability Negotiation

- MCP 用**基于能力（capability-based）的协商**：client 与 server 在**每个请求**上声明支持的特性。
- Client 在 `_meta.io.modelcontextprotocol/clientCapabilities` 包含其能力（每个请求）。
- Server 在响应 `server/discover` 时通告能力（client 可在任何其他请求前调用以做前置能力发现）。
- Server 声明：tool 支持、resource 订阅、prompt 模板等。
- Client 声明：sampling 支持、elicitation 处理等。
- 双方在整个交互中**必须尊重**已声明的能力；附加能力可通过协议扩展协商。

> [!note] 核心考点（协商触发）
> - 实现的 capability **必须**在 server 的能力中通告。
> - 接收 resource 更新通知需打开 `subscriptions/listen` 流并带上目标 resource URI。
> - 调用 Tool 需要 server 声明 tool 能力。

> [!info] 建议复习原书图表：Capability Negotiation 时序图（Architecture 章）
> 该图展示 `server/discover`（版本+能力）→ 用户/模型发起动作 → 带 `_meta` 的请求 → `InputRequiredResult` 反向索取输入 → 重放带输入的原请求 → 响应；以及 `subscriptions/listen` 长流的变更通知。核心结论是**无状态 + 逐请求能力 + MRTR 重试**取代了旧版有状态握手。

---

## 05 Overview

> [!abstract] 全文主线
> 所有实现 **MUST** 支持基协议、版本协商、消息模式；其余组件（原语/工具）**MAY** 按需实现。协议层明确关注点分离：基于 **JSON-RPC** 2.0，消息分 Requests / Responses / Notifications 三类。

### 1 Messages

- 所有 client↔server 消息 **MUST** 遵循 **JSON-RPC** 2.0。
- 协议组件分层：Base Protocol / Versioning / Message Patterns / Authorization / Server Features / Client Features / Utilities。

#### 1.1 Requests

- 由 client 发往 server，发起操作。
- Requests **MUST** 包含 string 或 integer 的 `id`。
- 与基础 JSON-RPC 不同：`id` **MUST NOT** 为 `null`。
- `id` **MUST NOT** 与发送方已发出且未收到响应的其他请求 `id` 重复。

```json
{ "jsonrpc": "2.0", "id": "string | number", "method": "string", "params": { "[key: string]": "unknown" } }
```

#### 1.2 Responses

- 作为对请求的回复，携带 result 或 error。

##### 1.2.1 Result Responses

- Result responses **MUST** 携带与对应请求相同的 `id`。
- result **MUST** 包含 `resultType` 字段。
- `resultType: "complete"`：请求成功完成，含最终内容。
- `resultType: "input_required"`：请求未完成，需更多信息；result 含 `InputRequiredResult`（携带补充信息）。
- 扩展 **MAY** 增加 `ResultType` 值；支持集**必须**来自核心协议定义集 + 经能力通告的扩展值。
- 客户端不认识的 `resultType` **MUST** 视为无效。
- **向后兼容**：对未带 `resultType` 的旧版 server 结果，client **MUST** 当作 `"complete"`。

```json
{ "jsonrpc": "2.0", "id": "string | number", "result": { "resultType": "string", "[key: string]": "unknown" } }
```

###### 1.2.1.1 ResultType

- `resultType` 指示返回结果的类型；MCP 支持多态结果，client 用它决定如何解析。

##### 1.2.2 Error Responses

- 操作失败/出错时发送。
- Error responses **MUST** 携带与对应请求相同的 `id`（除因请求畸形无法读取 `id` 的错误情形）。
- Error responses **MUST** 包含 `error` 字段（`code` + `message`）。
- 错误码 **MUST** 为整数。
- Error responses **MAY** 包含 `data`（任意类型，如嵌套错误）。

```json
{ "jsonrpc": "2.0", "id": "string | number", "error": { "code": "number", "message": "string", "data": "unknown" } }
```

##### 1.2.3 Error Codes

- 使用标准 **JSON-RPC** 2.0 错误码（`-32700`、`-32600`~`-32603`）处理通用协议失败。
- JSON-RPC 保留 `-32000`~`-32099` 给实现自定义 server 错误；**MCP 划分如下**：

| 子区间 | 含义 |
|---|---|
| `-32000`~`-32019` | **legacy**：本策略引入前由实现分配的码。新码 **MUST NOT** 分配在此；新实现 **SHOULD NOT** 使用。除 `-32002` 外，接收方 **MUST NOT** 假定具体含义。 |
| `-32020`~`-32099` | **保留给 MCP 规范**：仅由本规范定义并记录于 schema。实现 **MUST NOT** 发出此区间内未定义的码，且必须按指定含义使用。 |

**MCP 已定义错误码：**

| Code | Name | 说明 |
|---|---|---|
| `-32020` | `HeaderMismatch` | 头与 body 不一致（如 `MCP-Protocol-Version` 头与 `_meta` 不符） |
| `-32021` | `MissingRequiredClientCapability` | 请求所需客户端能力未声明；`data.requiredCapabilities` 列出缺失项 |
| `-32022` | `UnsupportedProtocolVersion` | 协议版本不支持；`data.supported` + `data.requested` 列出 |
| `-32002` | （资源未找到，2025-11-25 及更早；已被 `-32602` 取代） | 客户端 **SHOULD** 仍接受旧版 server 的此码 |
| `-32042` | （URL elicitation required，仅 2025-11-25） | — |

> [!warning] 易错点
> 资源未找到错误码在 2025-11-25 起由 `-32002` 改为 `-32602`（Invalid Params），与 JSON-RPC 对齐。此区间（`-32020`~`-32099`）之外的新错误码 **SHOULD** 分配在 `-32768`~`-32000`（应用自定义区间）。

#### 1.3 Notifications

- 单向消息，client→server 或反之；接收方 **MUST NOT** 发送响应。

```json
{ "jsonrpc": "2.0", "method": "string", "params": { "[key: string]": "unknown" } }
```

#### 1.4 Message Patterns

- Request and Response：client 发请求，server 回 result/error。
- Multi Round-Trip Requests（MRTR）：server 需 client 输入（sampling/elicitation/roots）时完成请求。
- Subscribe and Notify：client 订阅 server 通知流，按发生推送。

### 2 Statelessness（无状态）

- MCP 是**无状态协议**：处理请求所需全部信息都在请求本身。
- Server 独立处理每个请求；**不得**从先前请求推断状态（即使同一连接/流）。
- Notifications **MUST NOT** 包含 `id`。
- Servers **MUST NOT** 依赖同连接上的先前请求建立上下文（能力、版本、身份）；每个请求在 `_meta` 提供这些元数据。
- 开放连接（如 STDIO 进程）**不是**会话：client 可在同传输上交错无关请求；server 不得把连接/进程身份当作会话连续性代理。
- 长生命周期请求（如 `subscriptions/listen`）仍是 request/response，响应只是一个开放的通知流；其状态**限定于请求本身**，而非底层连接。
- 跨多请求的状态（长任务、应用级 handle）**MUST** 由 client 在每次请求上显式传递标识符引用。

### 3 Auth

- MCP 为 HTTP 提供 **OAuth 2.1** 框架；用 HTTP 传输的实现 **SHOULD** 遵循，用 STDIO 的实现 **SHOULD NOT**，而从环境取凭证。
- client 与 server **MAY** 协商自定义认证/授权策略。
- Servers **SHOULD** 能处理关联多个任务/线程/会话的请求；**SHOULD NOT** 要求 client 复用同一连接/进程；client **SHOULD NOT** 用单个任务/线程/会话作为 stdio 进程的生命周期边界。

### 4 Schema

- 完整协议定义为 **TypeScript schema**（所有协议消息与结构的权威来源）。
- 另有自动从 TypeScript 生成的 **JSON Schema**，供自动化工具使用。

### 5 JSON Schema Usage

#### 5.1 Schema Dialect

1. **默认 dialect**：schema 不含 `$schema` 时默认为 **JSON Schema 2020-12**。
2. **显式 dialect**：schema **MAY** 含 `$schema` 指定不同 dialect。
3. 实现 **MUST** 至少支持 2020-12，**SHOULD** 文档化额外支持的 dialect。
4. 实现者 **RECOMMENDED** 使用 2020-12。

#### 5.2 Example Usage

**默认 dialect（2020-12）：**

```json
{ "type": "object", "properties": { "name": { "type": "string" }, "age": { "type": "integer", "minimum": 0 } }, "required": ["name"] }
```

**显式 dialect（draft-07）：**

```json
{ "$schema": "http://json-schema.org/draft-07/schema#", "type": "object", "properties": { "name": { "type": "string" }, "age": { "type": "integer", "minimum": 0 } }, "required": ["name"] }
```

#### 5.3 Implementation Requirements

- Clients/servers **MUST** 支持 2020-12（对无 `$schema` 的 schema）。
- **MUST** 按其声明或默认 dialect 校验 schema；对不支持的 dialect **MUST** 优雅返回适当错误。
- **SHOULD** 文档化支持的 dialect。
- Schema **MUST** 按其声明/默认 dialect 有效。

#### 5.5 $ref Resolution

- 实现 **MUST NOT** 自动解引用解析到网络 URI 的 `$ref`。
- **MAY** 提供 opt-in 模式获取非本地 `$ref`，但**默认禁用**，且 **SHOULD** 强制主机 allowlist（或至少拒绝 loopback/link-local/私有网络地址）、应用超时与大小限制、记录被解引用的 URI。
- 因未解析外部 `$ref` 而校验失败的 schema **SHOULD** 被拒绝，而非静默当作宽松。

#### 5.6 Composition-Keyword Resource Use

- `anyOf`/`oneOf`/`allOf`/`if`/`then`/`else` 与 `$defs` 可表达力强但校验昂贵。
- 实现 **SHOULD** 施加合理上限（最大 schema 深度、subschema 总数上限、单次校验时间预算），防止恶意 schema 成为校验器 DoS 向量。

### 6 General fields

#### 6.1 _meta

- `_meta` 用于 client/server 在交互上附加元数据。某些键名被 MCP 保留；实现 **MUST NOT** 对这些键的值做假设。
- **键名格式**：`prefix/name`。`prefix` 为点分隔标签 + `/`；若第二标签为 `modelcontextprotocol` 或 `mcp` 则保留（如 `io.modelcontextprotocol/`、`dev.mcp/`）。建议使用反向 DNS（`com.example/`）。
- `name` 非空时须以字母数字起止，中间可含 `-`、`_`、`.`、字母数字。

**保留的 `_meta` 键：**

| Key | 描述 | 定义处 |
|---|---|---|
| `progressToken` | 让请求 opt-in 进度通知 | Progress |
| `io.modelcontextprotocol/protocolVersion` | 请求的协议版本 | 逐请求协议字段 |
| `io.modelcontextprotocol/clientInfo` | 客户端名与版本 | 逐请求协议字段 |
| `io.modelcontextprotocol/clientCapabilities` | 请求相关的客户端能力 | 逐请求协议字段 |
| `io.modelcontextprotocol/logLevel` | server 对本请求应发出的最低日志级别 | Logging |
| `io.modelcontextprotocol/subscriptionId` | 把通知与其来源订阅关联 | Subscriptions |
| `traceparent` / `tracestate` / `baggage` | **OpenTelemetry** trace context 传播 | OTel |

**逐请求协议字段（client 请求在 `_meta` 携带）：**

| Key | Type | Required | 描述 |
|---|---|---|---|
| `io.modelcontextprotocol/protocolVersion` | string | **Yes** | 本请求协议版本（如 `"2026-07-28"`） |
| `io.modelcontextprotocol/clientInfo` | Implementation | No | 客户端名与版本（**SHOULD** 包含） |
| `io.modelcontextprotocol/clientCapabilities` | ClientCapabilities | **Yes** | 本请求相关客户端能力 |
| `io.modelcontextprotocol/logLevel` | LoggingLevel | No | 本请求最低日志级别 |

- 缺失必填字段的请求为畸形；server **MUST** 以 `-32602`（Invalid params）拒绝；HTTP 上响应状态 **MUST** 为 `400 Bad Request`。
- 若处理请求所需能力未在 `clientCapabilities` 声明，server **MUST** 返回 `MissingRequiredClientCapabilityError`（`-32021`），`data.requiredCapabilities` 列出缺失项；HTTP 状态 `400`。
- **逐响应字段**：server **SHOULD** 在每个结果 `_meta` 包含 `io.modelcontextprotocol/serverInfo`。
- `clientInfo` / `serverInfo` 由发送方自报、协议不校验；**SHOULD NOT** 用于改变行为或做安全决策。
- `subscriptions/listen` 流上的通知，server **MUST** 在 `_meta` 含 `subscriptionId`。
- **OpenTelemetry trace context**：`traceparent`/`tracestate`/`baggage` 例外免前缀要求，保留给 OTel；其值时** MUST** 分别遵循 W3C Trace Context / W3C Baggage 格式。

#### 6.2 icons

- `icons` 提供 server 暴露资源/工具/prompt/实现视觉标识的标准方式；是 `Icon` 对象数组。
- 每个 icon：`src`（URI，必填；可为 HTTP/HTTPS URL 或 base64 data URI）、`mimeType`（可选）、`sizes`（可选，如 `["48x48"]`、`["any"]`）、`theme`（可选 `light`/`dark`）。
- 支持渲染 icon 的 client **MUST** 至少支持 `image/png`、`image/jpeg`；**SHOULD** 支持 `image/svg+xml`、`image/webp`。
- **安全**：把 icon 元数据与字节视为不可信；**MUST** 拒绝 `javascript:`/`file:`/`ftp:`/`ws:`/本地 app URI 等不安全 scheme 与跨源重定向；防御超大图/大尺寸/多帧的资源耗尽；无凭证获取 icon；**SHOULD** 同源；SVG 含可执行内容需谨慎。用 magic bytes 校验 MIME。
- 可附加到：Implementation / Tool / Prompt / Resource。

---

## 06 Versioning and Compatibility

> [!abstract] 全文主线
> **没有协商握手**。每个请求自带协议版本，server 独立接受或拒绝。版本在 `_meta` 与 HTTP 头（`MCP-Protocol-Version`）携带。

### 1 Terminology

- **Modern**：以逐请求元数据传递版本/身份/能力的协议版本（2026-07-28 及之后）。
- **Legacy**：用 `initialize` 握手建立会话的版本（2025-11-25 及更早）。
- **Dual-era**：同时支持 modern 与 legacy 的实现。

### 2 Protocol Version Negotiation

- 每个请求在 `_meta` 声明所用协议版本；HTTP 上同时由 `MCP-Protocol-Version` 头携带。
- 若 server 未实现所请求版本（未知或已知但选择不支持），**MUST** 响应 `UnsupportedProtocolVersionError`（`-32022`）列出支持版本：
```json
{ "jsonrpc": "2.0", "id": 1, "error": { "code": -32022, "message": "Unsupported protocol version", "data": { "supported": ["2026-07-28", "2025-11-25"], "requested": "1900-01-01" } } }
```
- client **SHOULD** 从支持列表选共同版本并重试，若无兼容版本则向用户报错。
- Servers **MUST** 实现 `server/discover`；Clients **MAY** 在其他请求前调用以提前获知支持版本（非必须）。

### 3 Extension Negotiation

- 可选扩展通过能力中的 `extensions` 字段协商：`map<extensionId, settingsObject>`。扩展 ID **MUST** 遵循 `_meta` 键命名规则（强制前缀）。
- 示例：`io.modelcontextprotocol/ui`（MCP Apps）、`io.modelcontextprotocol/tasks`（Tasks）。空对象 = 支持无附加设置。
- 若一方支持另一方不支持，支持方 **MUST** 回退到核心协议行为或拒绝请求；扩展 **SHOULD** 文档预期回退行为。

### 4 Backward Compatibility with Initialization-Based Versions

- 想同时支持 legacy（期望 `initialize` 握手）与 modern（逐请求元数据）client 的 server **MAY** 实现两种行为。
- client 通过传输特定机制探测 server 的 era（stdio 用 `server/discover`；HTTP 用首个 modern 请求 + 400 响应体）。识别到现代错误（如 `UnsupportedProtocolVersionError`）即现代 server，重试而非回退；否则为 legacy。
- era 是 server 的属性，非单个请求。client **SHOULD** 缓存结果（stdio 进程生命周期 / HTTP origin），**MAY** 跨同配置重启持久化。
- 仅支持 modern 的 server **SHOULD** 在拒绝 `initialize` 的错误中列出支持版本（legacy client 无前代机制）。

#### 4.1 Compatibility Matrix

| Client | Server | Outcome |
|---|---|---|
| Modern | Modern | 可用。`server/discover` 可选；版本不匹配表现为 `UnsupportedProtocolVersionError`，client 用共同版本重试。 |
| Modern | Legacy | **失败**。server 可能返回实现定义错误/静默/按 legacy 语义处理。stdio 上 client **SHOULD** 先发 `server/discover` 以确定性失败，再向用户报告可操作错误。 |
| Dual-era | Modern | 可用。stdio probe 返回 DiscoverResult 或现代错误；HTTP 首个 modern 请求成功或返回现代错误。client 保持 modern。 |
| Dual-era | Legacy | 可用。stdio：probe 返回非现代错误或超时 → 回退 `initialize`；HTTP：modern 请求返回无现代错误体的 4xx → 回退 `initialize`（并可能进一步回退到弃用 HTTP+SSE）。 |
| Legacy | Modern | **失败**。stdio：server 以 JSON-RPC 错误拒绝 `initialize`（码实现定义）；HTTP：缺必需头，按 server validation 以 400 拒绝。Legacy client 无前代机制。 |
| Legacy | Dual-era | 可用。server 应答 `initialize` 并按协商 legacy 版本服务。 |
| Legacy | Legacy | 按 legacy 版本可用（超出本文档范围）。 |

---

## 07 Overview - Message Patterns

> [!abstract] 全文主线
> 每个传输承载全部消息模式；传输只决定消息如何分帧与投递。每次交互由 client 发起；**Servers MUST NOT 发起 JSON-RPC 请求，clients 不发送 JSON-RPC 响应**。

### 1 Request and Response

- client 发请求；server 以 result 或 error 应答。请求在途时，server **MAY** 发送作用域于该请求的通知（如 `notifications/progress`、`notifications/message`）。

### 2 Multi Round-Trip Requests（MRTR）

- server 需 client 输入（sampling/elicitation/roots）时，以 `InputRequiredResult` 应答；client 用匹配的 `inputResponses` 重试请求（详见 [[#08 Multi Round-Trip Requests]]）。

### 3 Subscribe and Notify

- client 发 `subscriptions/listen`；回复是所需通知类型的长生命周期流。流状态限定于请求：底层通道丢失时 client 重新发起请求。

### 4 Adding Patterns

- 所有核心协议特性都由这些模式构建；新增模式的协议修订须定义在本页。传输以纯请求/响应/通知表达新模式，无需改动。

---

## 08 Multi Round-Trip Requests

> [!warning] 重大变更
> MRTR 于本版引入，**取代**原先 server 主动发起请求的模式。Servers **MUST** 用 MRTR 发送 server→client 请求（`roots/list`、`sampling/createMessage`、`elicitation/create`）。旧 server-initiated 模式不再支持——**breaking change**。
> 为简洁，本页示例省略 `_meta`（每个请求 **MUST** 含必需 `_meta` 字段）。

### 1 Multi Round-Trip Requests（高层流程）

1. Client 发初始请求（含执行所需参数）。
2. Server 判定需补充信息，响应请求更多信息。
3. Client 从用户/其他来源收集信息，重试原请求并附补充信息。
4. Server 判定信息充足，响应最终结果。

#### 1.1 Core Types

##### 1.1.1 InputRequests

- `InputRequests`：server→client 请求的 map。键为 server 分配的字符串标识；值为请求对象（`ElicitRequest` / `CreateMessageRequest` / `ListRootsRequest`）。

```json
{ "github_login": { "method": "elicitation/create", "params": { "mode": "form", "message": "Please provide your GitHub username", "requestedSchema": { "type": "object", "properties": { "name": { "type": "string" } }, "required": ["name"] } } }, "capital_of_france": { "method": "sampling/createMessage", "params": { "messages": [ { "role": "user", "content": { "type": "text", "text": "What is the capital of France?" } } ], "systemPrompt": "You are a helpful assistant.", "maxTokens": 100 } } }
```

##### 1.1.2 InputResponses

- `InputResponses`：client 对 server 请求的响应 map。键对应 `InputRequests` 的键；值为各请求结果（`ElicitResult` / `CreateMessageResult` / `ListRootsResult`）。

```json
{ "github_login": { "action": "accept", "content": { "name": "octocat" } }, "capital_of_france": { "role": "assistant", "content": { "type": "text", "text": "The capital of France is Paris." }, "model": "claude-3-sonnet-20240307", "stopReason": "endTurn" } }
```

##### 1.1.3 InputRequiredResult

- `InputRequiredResult`：一种 `Result`，`resultType: "input_required"`，表示完成前需额外输入。
- `inputRequests`（可选）：server 发起请求的 `InputRequests` map，client 必须履行。
- `requestState`（可选）：仅对 server 有意义的**不透明字符串**；Clients **MUST NOT** 检查/解析/修改/假定其内容。

```json
{ "jsonrpc": "2.0", "id": 1, "result": { "resultType": "input_required", "inputRequests": { "github_login": { "method": "elicitation/create", "params": { "mode": "form", "message": "Please provide your GitHub username", "requestedSchema": { "type": "object", "properties": { "name": { "type": "string" } }, "required": ["name"] } } }, "capital_of_france": { "method": "sampling/createMessage", "params": { "messages": [ { "role": "user", "content": { "type": "text", "text": "What is the capital of France?" } } ], "modelPreferences": { "hints": [ { "name": "claude-3-sonnet" } ], "intelligencePriority": 0.8, "speedPriority": 0.5 }, "systemPrompt": "You are a helpful assistant.", "maxTokens": 100 } } }, "requestState": "AEAD-protected blob" } }
```

#### 1.2 Supported Requests

- Servers **MAY** 在以下 client 请求上发送 `InputRequiredResult`：`prompts/get`、`resources/read`、`tools/call`。
- Servers **MUST NOT** 在其他 client 请求上发送 `InputRequiredResult`。

#### 1.3 Basic Workflow

- 允许 server 在不维护任何 server 端状态的情况下请求补充信息：server 把所需上下文编码进 `requestState`，client 重试时原样回显。

##### 1.3.1 Server Requirements（Basic Workflow）

1. Servers **MAY** 对任何受支持请求响应 `InputRequiredResult`。
2. `InputRequiredResult` **MAY** 含 `inputRequests`。
3. **MAY** 含 `requestState`（不透明字符串，可 base64/HMAC/AEAD/序列化）。
4. 若请求含 `requestState`，server **MUST** 将其视为**攻击者可控输入**；若其影响授权/资源访问/业务逻辑，server **MUST** 保护其完整性（HMAC 或 AEAD），校验失败 **MUST** 拒绝。仅当篡改最坏后果仅是请求失败时可省略完整性保护。
5. 为防重放，server **SHOULD** 在完整性保护负载内包含：短 TTL（过期拒绝）、来源 principal 标识（拒绝不同 principal 呈现的状态）、来源请求标识（method + 参数摘要，拒绝不匹配请求）。
6. 每个 `InputRequiredResult` **MUST** 至少含 `inputRequests` 或 `requestState` 之一。
7. **MUST NOT** 发送 client 能力未声明的 `inputRequests`（如 client 未声明 elicitation，则不得含 `elicitation/create`）。
8. **MUST NOT** 假定 client 会履行 `inputRequests` 或重试原请求；**MAY** 在同一请求多次尝试时反复返回 `InputRequiredResult`。

> [!note] 核心考点（requestState 安全）
> `requestState` 经 client 传递，恶意 client 可能篡改以绕过授权。Server **MUST** 校验其完整性；需一次性消费的（如兑换码）**MUST** 在服务端强制该不变量。

##### 1.3.2 Client Requirements（Basic Workflow）

1. 收到含 `inputRequests` 的 `InputRequiredResult`，client **MUST** 在重试前构造所请求输入；不含则 **MAY** 立即重试。
2. 含 `requestState` 时，client **MUST** 原样回显该值；**MUST NOT** 检查/解析/修改；不含则 **MUST NOT** 在重试中加。
3. 初始请求与重试的 JSON-RPC `id` **MUST** 不同（它们是独立请求）。
4. `inputRequests` 与 `requestState` 仅影响 client 对原请求的重试，**MUST NOT** 用于并行发送的其他请求。

#### 1.4 Error Handling

- Servers **SHOULD** 校验 client 提供的 `InputResponses` 可正确解析；协议错误（畸形 JSON/无效 schema/内部错误）**SHOULD** 返回适当 JSON-RPC 错误。
- 对未识别/不需要的额外参数 **SHOULD** 忽略。
- 若 client 未提供所需全部信息，server **SHOULD** 以新的 `InputRequiredResult` 再次请求，而非返回错误。

#### 1.5 Security Considerations

- `requestState` 经 client，恶意/被攻陷 client 可能篡改以改变 server 行为、绕过授权、破坏逻辑；Servers **MUST** 按 Server Requirements 校验。

---

## 09 Subscriptions

> [!abstract] 全文主线
> `subscriptions/listen` 打开 server→client 的长生命周期通知流，取代原 `resources/subscribe` RPC 与 HTTP GET 端点。

### 1 Opening a Stream

- client 发 `subscriptions/listen`，带 `notifications` 过滤器指定想收的事件类型；server **MUST NOT** 发送 client 未显式请求的类型。

```json
{ "jsonrpc": "2.0", "id": 1, "method": "subscriptions/listen", "params": { "_meta": { "io.modelcontextprotocol/protocolVersion": "2026-07-28", "io.modelcontextprotocol/clientInfo": { "name": "ExampleClient", "version": "1.0.0" }, "io.modelcontextprotocol/clientCapabilities": {} }, "notifications": { "toolsListChanged": true, "resourceSubscriptions": ["file:///project/config.json"] } } }
```

#### 1.1 Notification Filter

- 所有字段可选；省略 = 不订阅该类型。

| Field | Type | 描述 |
|---|---|---|
| `toolsListChanged` | boolean | 接收 `notifications/tools/list_changed` |
| `promptsListChanged` | boolean | 接收 `notifications/prompts/list_changed` |
| `resourcesListChanged` | boolean | 接收 `notifications/resources/list_changed` |
| `resourceSubscriptions` | string[] | 接收这些 resource URI 的 `notifications/resources/updated` |

### 2 Acknowledgment

- server **MUST** 先发 `notifications/subscriptions/acknowledged`（首条消息），在 `_meta` 的 `io.modelcontextprotocol/subscriptionId` 带订阅 ID；**MUST NOT** 在其之前发任何通知。stdio 上多订阅共享一通道，顺序按订阅 ID 定义。
- acknowledged 的 `notifications` 反映 server 同意履行的子集；不支持的类型省略。
- client **SHOULD** 核对 acknowledged 过滤器与请求，优雅处理不支持类型。

### 3 Receiving Notifications

- 流上所有通知在 `_meta` 携带 `subscriptionId`（= `subscriptions/listen` 请求的 JSON-RPC ID）。stdio 上 client **MUST** 用此字段关联通知与来源订阅。

```json
{ "jsonrpc": "2.0", "method": "notifications/subscriptions/acknowledged", "params": { "_meta": { "io.modelcontextprotocol/subscriptionId": 1 }, "notifications": { "toolsListChanged": true, "resourceSubscriptions": ["file:///project/config.json"] } } }
{ "jsonrpc": "2.0", "method": "notifications/resources/updated", "params": { "_meta": { "io.modelcontextprotocol/subscriptionId": 1 }, "uri": "file:///project/config.json" } }
```

### 4 Multiple Concurrent Subscriptions

- client **MAY** 同时有多个活跃订阅；每个由 `subscriptions/listen` 请求的 JSON-RPC ID 标识，通知携带该 ID 以便解复用。

### 5 Cancellation

- 订阅在以下情况结束：client 取消（关闭 SSE 流 / stdio 发 `notifications/cancelled` 引用 listen ID）；server 拆除（**SHOULD** 发成功 `subscriptions/listen` 响应以优雅结束）；底层传输关闭（超时/TCP 断/stdio 进程退出）。

#### 5.1 Graceful Closure

- server 主动结束时 **SHOULD** 先以 completion result 响应原 `subscriptions/listen` 再关流（携带 `subscriptionId`）；client 收到即知干净关闭，传输无此响应关闭则 **MAY** 视为触发重连。
- stdio 上若连接终止后重建，client **MUST** 重发 `subscriptions/listen` 重建订阅（server 不在重连间保留订阅状态）。

```json
{ "jsonrpc": "2.0", "id": 1, "result": { "resultType": "complete", "_meta": { "io.modelcontextprotocol/subscriptionId": 1 } } }
```

---

## 10 Cancellation

> [!abstract] 全文主线
> 通过通知消息可选取消在途请求。Client **SHOULD** 发取消通知；server 拆除订阅流时 **MUST** 发 `notifications/cancelled` 引用 listen ID（不得用于其他目的）。

### 1 Cancellation Flow

- client 发 `notifications/cancelled`，含：`requestId`（要取消的请求 ID）+ 可选 `reason` 字符串。

```json
{ "jsonrpc": "2.0", "method": "notifications/cancelled", "params": { "requestId": "123", "reason": "User requested cancellation" } }
```

### 2 Transport-Specific Cancellation

- **stdio**：无逐请求流可关；client **MUST** 发 `notifications/cancelled` 引用请求 ID。
- **Streamable HTTP**：关闭该请求的 SSE 响应流即取消信号；server **MUST** 把 client 断开视为该请求取消，无需 `notifications/cancelled`。

### 3 Timeouts

- 实现 **SHOULD** 为所有发送请求设超时，防挂连与资源耗尽；超时未得响应则 **SHOULD** 取消并不再等待。
- **MAY** 收到对应 `progress` 通知时重置超时时钟（表明工作在进行）；但 **SHOULD** 始终强制最大超时（无论进度通知），限制行为异常 client/server 影响。

### 4 Behavior Requirements

1. 取消通知 **MUST** 仅引用：client 先前发出且仍被认为在途的请求。
2. server 发的取消通知 **MUST** 引用 `subscriptions/listen` 请求以终止该订阅流。
3. 收到取消的 server **SHOULD**：停止处理、释放资源、不为该请求发响应。
4. server **MAY** 在以下情况忽略取消：引用请求未知 / 已处理完 / 不可取消。
5. client **SHOULD** 忽略之后到达的被取消请求的响应。

### 5 Timing Considerations

- 因网络延迟，取消可能晚于处理完成甚至响应已发；双方 **MUST** 优雅处理竞态。

### 6 Implementation Notes

- 双方 **SHOULD** 记录取消原因以便调试；应用 UI **SHOULD** 指示取消已请求。

### 7 Error Handling

- 无效取消通知 **SHOULD** 被忽略（未知请求 ID / 已完成请求 / 畸形通知）。

---

## 11 Progress

> [!abstract] 全文主线
> 通过通知消息可选跟踪长任务进度。Server **MAY** 发进度通知。

### 1 Progress Flow

- client 想在请求上收进度，则在请求 `_meta` 含 `progressToken`。
- server **MAY** 发进度通知，含：原 `progressToken`、当前 `progress` 值、可选 `total`、可选 `message`。
- 进度 token **MUST** 为 string 或 integer；client 可任意选择但 **MUST** 在所有活跃请求间唯一。

```json
{ "jsonrpc": "2.0", "id": 1, "method": "some_method", "params": { "_meta": { "progressToken": "abc123" } } }
```

### 2 Behavior Requirements

1. 进度通知 **MUST** 仅引用：活跃请求提供且关联在途操作的 token。
2. server 收到带 token 的请求 **MAY**：不发任何进度 / 按自定频率发 / 未知 total 时省略 total。
3. `progress` 值 **MUST** 随每次通知递增（即使 total 未知）；值 **MAY** 为浮点；`message` **SHOULD** 提供相关人类可读信息。

```json
{ "jsonrpc": "2.0", "method": "notifications/progress", "params": { "progressToken": "abc123", "progress": 50, "total": 100, "message": "Reticulating splines..." } }
```

### 3 Implementation Notes

- 双方 **SHOULD** 跟踪活跃进度 token；**SHOULD** 实现限流防洪泛；进度通知 **MUST** 在完成后停止。

---

## 12 Overview - Transports

> [!abstract] 全文主线
> 传输是**绑定（binding）**：定义消息如何分帧/投递、请求元数据如何携带、取消与终止如何发信号。**不定义消息含义**（消息模式属于核心协议，所有绑定相同）。标准绑定：stdio、Streamable HTTP。

### 1 Messages

- MCP 用 **JSON-RPC** 编码消息；**MUST** UTF-8 编码。
- 绑定 **MUST** 把 client 发的请求/通知投递给 server，把 server 发的响应/通知投递给 client。无其他方向：server 不发起请求，client 不发响应。

### 2 Request Metadata

- 所有协议元数据在消息体 `_meta.io.modelcontextprotocol/*` 中。绑定 **MAY** 把选定体字段镜像到信封元数据（Streamable HTTP 镜像到 HTTP 头以便中介路由/检查）；**体始终是真相来源**。

### 3 Cancellation

- 每个绑定定义 client 如何放弃在途请求：stdio → `notifications/cancelled`；Streamable HTTP → 关闭该请求响应流。协议级规则处处相同。

### 4 Custom Transports

- client/server **MAY** 实现自定义传输；**MUST** 保留 JSON-RPC 格式、消息模式、逐请求元数据模型；**SHOULD** 文档化连接建立/分帧/取消模式。
- 跑在可靠双向字节流（Unix socket/TCP）上的自定义传输 **SHOULD** 复用 **stdio 分帧**（stdio 仅是字节流上的换行分隔 JSON-RPC，仅其进程生命周期规则特定于标准流）。

### 5 Backward Compatibility

- 早前修订用 `initialize` 握手建立连接级会话并允许 server 发起请求；互操作方检测对方 era 并按 [[#06 Versioning and Compatibility]] 回退（含兼容性矩阵）。

---

## 13 stdio

> [!abstract] 全文主线
> client 把 MCP server 作为子进程启动，双方通过子进程标准流通信。线格式（可靠双向字节流上每行一个换行分隔 JSON-RPC 消息）在 Unix socket / TCP 上也一样；仅子进程特定方面（启动、stderr、关流关闭、进程重启）需通道特定等价物。

### 1 Sending Messages

- server 从 stdin 读、向 stdout 写 JSON-RPC 消息；每条消息是单个请求/通知/响应，由换行分隔，**MUST NOT** 含嵌入换行。
- server **MAY** 向 stderr 写 UTF-8 字符串用于日志（info/debug/error）；client **MAY** 捕获/转发/忽略，且 **SHOULD NOT** 假定 stderr 输出表示错误。
- server **MUST NOT** 向 stdout 写任何非有效 MCP 消息的内容；client **MUST NOT** 向 stdin 写非有效 MCP 消息；client **MUST NOT** 写 JSON-RPC 响应。

### 2 Receiving Messages

- client 从 stdout 逐行读；所有消息共享单通道，无逐请求流。server 写三类：① 按 id 关联的响应；② 关联在途请求的通知（`notifications/progress`/`notifications/message`）；③ 活跃 `subscriptions/listen` 请求的通知（client **MUST** 用 `_meta` 的 `subscriptionId` 关联）。
- server **MUST NOT** 向 stdout 写 JSON-RPC 请求（server→client 交互以 `InputRequiredResult` 回复承载，见 [[#08 Multi Round-Trip Requests]]）。

### 3 Request Metadata

- 全部请求元数据内联在 JSON-RPC 消息体 `_meta.io.modelcontextprotocol/*`；**无头层**。

### 4 Cancellation

- client **MUST** 发 `notifications/cancelled` 引用请求 ID（stdio 无逐请求流可关）；server **SHOULD** 尽快停止该请求工作且 **MUST NOT** 再为其发任何消息。

### 5 Shutdown

- client **SHOULD** 如此发起关闭：① 关闭到子进程（server）的输入流；② 等待 server 退出；③ 若未在合理时间退出，用 OS 适当机制强终止。POSIX 通常 `SIGTERM`→`SIGKILL` 升级；Windows 用 `TerminateProcess` / Job Objects。
- server **SHOULD** 在 stdin 关闭或读到 EOF 时尽快退出（这是主要且唯一可移植的优雅关闭信号）。
- server **MAY** 通过关闭其到 client 的输出流并退出发起关闭。

### 6 Unexpected Termination

- server 进程意外退出，client **SHOULD** 重启；因协议无状态，在途请求直接丢失，可在新进程上重试；活跃 `subscriptions/listen` 流重启后也必须重建。

### 7 Backward Compatibility

- 同时支持 modern 与需 `initialize` 握手的 legacy 的 client，在发其他请求前 **SHOULD** 用 `server/discover` 探测（在 `_meta` 设偏好 modern 版本）。三种结果：
  - 返回 `DiscoverResult`：server 为 modern，从 `supportedVersions` 选共同版本继续。
  - 返回认可的现代错误（如 `UnsupportedProtocolVersionError`）：modern 但不支持请求版本，用其通告版本之一，**不要**回退到 `initialize`。
  - 返回其他错误或超时无响应：legacy，回退到 `initialize` 握手。
- 回退 **MUST NOT** 绑定到单一错误码（legacy server 常以实现定义错误如 `-32601`/`-32602` 或不响应）。仅支持 modern 的 client 不必探测，但探测仍 **RECOMMENDED**（防 legacy 在 `initialize` 前按 legacy 语义处理歧义方法如 `tools/call`）。

---

## 14 Streamable HTTP

> [!abstract] 全文主线
> 2025-03-26 引入取代 HTTP+SSE（2024-11-05）。**2026-07-28 变更**：移除 GET 流端点、移除协议级 session。Server 作为独立进程处理多 client 连接；**单一 HTTP 端点（MCP endpoint）接受 POST**；每 JSON-RPC 请求/通知各自一个 POST；响应为单个 JSON 或限定的 SSE 流。

### 1 Security & Endpoint

- server **MUST** 校验所有入站连接的 `Origin` 头防 DNS rebinding；若 `Origin` 存在且无效，**MUST** 响应 `403 Forbidden`。
- 本地运行时 server **SHOULD** 仅绑定 localhost（`127.0.0.1`）而非全网络接口（`0.0.0.0`）。
- server **SHOULD** 对所有连接实现适当认证。

### 2 Sending Messages

- 每 client 发出的 JSON-RPC 消息 **MUST** 是新的 HTTP POST 到 MCP endpoint。
- client **MUST** 用 POST；**MUST** 含 `Accept: application/json, text/event-stream`；**MUST** 含请求元数据头；body **MUST** 是单个 JSON-RPC 请求或通知；client **MUST NOT** 发 JSON-RPC 响应。
- 通知 POST：若 `Origin` 无效，server **MUST** 响应 `403`（`400` 也可，但推荐 403）。

### 3 Receiving Messages

- server 返回 `Content-Type: application/json`（单对象）或 `text/event-stream`（SSE 流），client **MUST** 两者都支持。
- 本修订在 Streamable HTTP 上**无** client→server 通知（唯一核心通知 `notifications/cancelled` 仅 stdio 用；HTTP 上关 SSE 流即取消信号）。
- server **MAY** 在最终响应前发通知（如 `notifications/progress`/`notifications/message`），**MUST** 关联原请求；**MUST NOT** 在该流上发独立 JSON-RPC 请求（server→client 交互以 `InputRequiredResult` 内的输入请求承载）。
- 长生命周期变更通知由 `subscriptions/listen` 请求获得（其响应本身是 SSE 流）。
- server **SHOULD** 在 SSE 响应含 `X-Accel-Buffering: no`（防反向代理缓冲）；长流 **SHOULD** 周期发 SSE 注释行（`:\r\n`）keep-alive。
- **Resumable SSE via `Last-Event-ID` 不支持**。

### 4 Message Flow

- 简单响应：`POST tools/call` → `200 OK, application/json`。
- 流式响应：`POST` → SSE: `notifications/progress` ×N → JSON-RPC 响应，流关闭。
- MRTR：`POST tools/call (id:1)` → `InputRequiredResult` → `POST tools/call (id:2)`（原参数 + `inputResponses`）→ 最终结果。
- 变更通知：`POST subscriptions/listen` → SSE: `notifications/subscriptions/acknowledged` → `notifications/tools/list_changed` / `notifications/resources/updated`。

### 5 Cancellation

- 关闭 SSE 响应流 **MUST** 被 server 视为该请求取消；server **SHOULD** 尽快停止，**MUST NOT** 再发消息（详见 [[#10 Cancellation]]）。

### 6 Request Metadata

- Streamable HTTP 把选定 body 字段镜像到 HTTP 头以便中介路由/检查；**body 始终为真**。

#### 6.1 Protocol Version Header

- 每 POST **MUST** 含 `MCP-Protocol-Version` 头，值 **MUST** 匹配 body `_meta` 的 `protocolVersion`；不符 server **MUST** 以 `400` + `HeaderMismatch` 拒绝。
- server 不支持所请求版本 → `400` + `UnsupportedProtocolVersionError`（列支持版本）。
- server 不支持 RPC 方法 → `404` + `-32601`（Method not found）。
- 支持早于 2025-06-18 client（无该头）的 server **MAY** 视为 2025-03-26；不支持则 **MUST** 按 server validation 拒绝。

#### 6.2 Standard Request Headers

| Header | Source Field | Required For |
|---|---|---|
| `Mcp-Method` | `method` | 所有请求 |
| `Mcp-Name` | `params.name` 或 `params.uri` | `tools/call` / `resources/read` / `prompts/get` |

- `Mcp-Name` 源值无法安全表示为纯 ASCII 头值时，client **MUST** 用 Base64 sentinel 格式编码。

```http
POST /mcp HTTP/1.1
Content-Type: application/json
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: get_weather
```

#### 6.3 Custom Headers from Tool Parameters

- server **MAY** 用 `inputSchema` 中参数的 `x-mcp-header` 扩展属性把指定 tool 参数镜像到 HTTP 头；clients **MUST** 支持此特性并在含注解时镜像。
- client 用 Streamable HTTP 外的传输 **MAY** 完全忽略 `x-mcp-header`。

##### 6.3.1 Schema Extension

- `x-mcp-header` 指定用于构造头名 `Mcp-Param-{name}` 的名称部分。约束（违反则 Streamable HTTP client **MUST** 拒绝该 tool 定义，从 `tools/list` 排除；**SHOULD** 记录警告）：
  - **MUST NOT** 为空；**MUST** 匹配 HTTP field-name token 语法（`1*tchar`）；**MUST NOT** 含控制字符（CR/LF）；
  - **MUST** 大小写不敏感地全局唯一；
  - **MUST** 仅用于基元类型（`integer`/`string`/`boolean`，**不允许** `number`）；integer 须在 JS 安全范围（`-(2^53-1)`~`2^53-1`）；
  - **MUST** 仅可从 schema 根经纯 `properties` 链静态可达（不得经 `items`/组合关键字/`if-then-else`/`$ref`）。

```json
{ "name": "execute_sql", "description": "Execute SQL on Google Cloud Spanner", "inputSchema": { "type": "object", "properties": { "region": { "type": "string", "x-mcp-header": "Region" }, "query": { "type": "string" } }, "required": ["region", "query"] } }
```

##### 6.3.2 Value Encoding

- 类型转换：string 原样；integer 十进制串；boolean 小写 `true`/`false`。
- 值无法安全表示为纯 ASCII（非 ASCII/控制字符/首尾空白）时，client **MUST** 用 UTF-8 的 Base64 并格式 `=?base64?{...}?=`（前缀后缀大小写敏感，须原样）；server 校验时 **MUST** 先解码再比对 body。任何匹配 sentinel 模式的纯 ASCII 值 client **MUST** 也 Base64 编码以避歧义。`Mcp-Name` 同规则。

| 原值 | 原因 | 编码头值 |
|---|---|---|
| `us-west1` | 纯 ASCII | `Mcp-Param-Region: us-west1` |
| `Hello, 世界` | 含非 ASCII | `Mcp-Param-Greeting: =?base64?SGVsbG8sIOS4lueVjA==?=` |
| ` padded ` | 首尾空格 | `Mcp-Param-Text: =?base64?IHBhZGRlZCA=?=` |

##### 6.3.3 Client Behavior

- 构造 `tools/call` 时 client **MUST**：① 从 body 提取标准头值；② 加 `Mcp-Method`（及适用 `Mcp-Name`）；③ 检查 `x-mcp-header` 注解并按确切属性路径提值（无值则省略头）；④ 按 Value Encoding 编码；⑤ 加 `Mcp-Param-{Name}: {Value}` 头。
- 若 server 因缺失/不匹配 `Mcp-Param-*` 以 `HeaderMismatch` 拒绝，client **SHOULD** 调 `tools/list` 检查 `inputSchema` 变更后重试。

##### 6.3.4 Server Behavior for Custom Headers

- 不识别 `Mcp-Param-{Name}` 的中介 **MUST** 转发并忽略。
- server **MUST** 拒绝含非法字符的已识别 `Mcp-Param-{Name}`；处理 body 的 server **MUST** 校验（Base64 解码后）头值 == body 对应值；失败 **MUST** 以 `400` + `-32020`（`HeaderMismatch`）拒绝。

#### 6.4 Case Sensitivity

- 头名（field name）大小写不敏感；头值（如 method 名）大小写敏感。

#### 6.5 Server Validation

- 处理 body 的 server **MUST** 拒绝头值与 body 值不符的请求（防负载均衡按头路由而 server 按 body 执行的漏洞）。
- 校验 integer 时 server **SHOULD** 数值比较（`42.0`==`42`）。
- 失败 **MUST** 返回 `400` + 下列错误码：

| Code | Name | 说明 |
|---|---|---|
| `-32020` | `HeaderMismatch` | HTTP 头与 body 值不符，或缺失/畸形必需头（`MCP-Protocol-Version`/`Mcp-Method`/`Mcp-Name`）；或头值含非法字符 |

```json
{ "jsonrpc": "2.0", "id": 1, "error": { "code": -32020, "message": "Header mismatch: Mcp-Name header value 'foo' does not match..." } }
```

> [!warning] 易错点
> 中介若基于镜像头强制策略（如按 tenant 路由/限流），**SHOULD** 先验证 `MCP-Protocol-Version` 指示需要头-体校验的版本；版本更旧或无头时 **SHOULD** 拒绝而非信任未校验头值。

### 7 Backward Compatibility

- modern+legacy client **MAY** 先试 modern 请求探测 era；遇 `400` **SHOULD** 先查响应体再回退（modern server 也用 400 表示 `UnsupportedProtocolVersionError`/`MissingRequiredClientCapabilityError`/头校验失败）。

#### 7.1 Earlier Streamable HTTP Revisions

- 2025-03-26~2025-11-25 的 Streamable HTTP 形态不同：`Mcp-Session-Id` 会话、HTTP GET 开独立 SSE、server 可在 SSE 发 JSON-RPC 请求、流经 `Last-Event-ID` 可恢复——**本修订均不含**。
- 仅支持本修订的 server 收到旧 client 流量：body 含认可现代错误 → 现代，重试；body 空或非认可现代错误 → 回退 `initialize`。

#### 7.2 HTTP+SSE Transport（2024-11-05）

- **已弃用**（自 2025-03-26，依特性生命周期策略重分类 Deprecated）；新实现 **SHOULD NOT** 采用，迁移到 Streamable HTTP。
- 兼容：server 想支持旧 client **SHOULD** 同时托管旧 SSE+POST 端点；对旧传输的 `Mcp-Session-Id`/`Last-Event-ID` 忽略。client：POST 成功=新传输；若 `400`/`404`/`405` 且响应体非认可现代错误 → 发 GET 开 SSE，按旧 HTTP+SSE 传输通信。

---

## 15 Authorization

> [!abstract] 全文主线
> 传输级授权，使 MCP client 能代表资源所有者向受限 MCP server 发请求。基于 **OAuth 2.1**（含 PKCE、Resource Indicators、Protected Resource Metadata、CIMD、DCR）。auth 对 MCP **OPTIONAL**；HTTP 传输 **SHOULD** 遵循，STDIO **SHOULD NOT**（从环境取凭证）。

### 1 Introduction

#### 1.1 Purpose and Scope

- 定义 HTTP 传输授权流；MCP server 作受保护资源，client 代表资源所有者发请求。

#### 1.2 Protocol Requirements

- Authorization **OPTIONAL**。支持时：HTTP 传输实现 **SHOULD** 遵循本规范；STDIO **SHOULD NOT**，而从环境取凭证；替代传输 **MUST** 遵循其协议安全最佳实践。

#### 1.3 Standards Compliance

- 基于 OAuth 2.1（draft-ietf-oauth-v2-1-13）、RFC6750（Bearer Token）、RFC9728（Protected Resource Metadata）、RFC8414（AS Metadata）、RFC8707（Resource Indicators）、RFC9207（iss）、RFC7591（DCR，弃用）、Client ID Metadata Documents 草案、OpenID Connect Discovery/Registration。

### 2 Roles

- **Protected MCP server** = OAuth 2.1 resource server（用 access token 接受/响应受保护资源请求）。
- **MCP client** = OAuth 2.1 client（代表资源所有者发请求）。
- **Authorization server** = 与用户交互并发 token；实现细节超范围，可与资源服务器同驻或独立。

### 3 Overview

1. Authorization server **MUST** 实现 OAuth 2.1（对 confidential 与 public client 均有安全措施）。
2. AS 与 client **SHOULD** 支持 Resource Indicators（RFC8707）。
3. AS 与 client **MAY** 支持 DCR（RFC7591，**已弃用**，仅向后兼容）。
4. MCP server **MUST** 实现 Protected Resource Metadata（RFC9728）；client **MUST** 用它发现。
5. MCP AS **MUST** 提供至少一种发现机制；client **MUST** 支持两种（见 [[#16 Authorization Server Discovery]]）。

### 5 Client Registration

- 发起授权流前，client **MUST** 通过三种机制之一取得 client ID：CIMD / 预注册 / DCR（按 [[#17 Client Registration]] 的优先级）。

### 6 Scope Selection Strategy

- server **SHOULD** 在 `WWW-Authenticate` 头含 `scope`（RFC6750 §3）指示所需 scope（最小权限）。
- `scopes_supported` 表示基本功能所需最小 scope 集；挑战中的 scope **MUST** 被 client 视为当前操作权威；client **MUST NOT** 假定其与 `scopes_supported` 有特定集合关系。
- client 初始授权优先级：① 用 401 响应中 `WWW-Authenticate` 的 `scope`；② 否则用 `scopes_supported` 全部（未定义则省略 `scope` 参数）。

### 7 Authorization Flow Steps

- 完整流程：无 token 请求 → `401` + `WWW-Authenticate` → 取 Protected Resource Metadata → 取 AS metadata → （CIMD/预注册/DCR 注册）→ 生成 PKCE → 含 `resource` 参数 → 用户授权 → 校验 `iss`（RFC9207）→ 带 token 通信。

#### 7.1 Authorization Response Validation

- 重定向 user-agent 前，client **MUST** 记录所选 AS 已校验 metadata 的 `issuer` 值，并与存 PKCE verifier 的每请求记录关联。
- MCP AS **SHOULD** 在授权响应（含错误响应）含 `iss`（RFC9207）；含 `iss` 时 **MUST** 设 `authorization_response_iss_parameter_supported: true`。
- 收到授权响应，client **MUST** 按 RFC9207 §2.3 校验后再发 code 到 token 端点：

| `authorization_response_iss_parameter_supported` | `iss` 在响应中 | Client 动作 |
|---|---|---|
| true | 存在 | 与记录 issuer 简单字符串比较 |
| true | 缺失 | **拒绝**响应 |
| false 或缺失 | 存在 | 与记录 issuer 简单字符串比较 |
| false 或缺失 | 缺失 | 继续 |

- 解码 `iss` 后 **MUST NOT** 做 scheme/host 大小写折叠、默认端口省略、尾斜杠、百分号归一化。错误响应不匹配时 client **MUST NOT** 处理/显示 `error` 等。

### 8 Resource Parameter Implementation

- client **MUST** 实现 Resource Indicators（RFC8707）：`resource` 参数 **MUST** 在授权与 token 请求中都含；**MUST** 标识目标 MCP server；**MUST** 用其规范 URI（RFC9728/8707）。无论 AS 是否支持 client **MUST** 发送。

#### 8.1 Canonical Server URI

- 规范 URI 遵循 RFC8707/9728 的 resource 标识。有效示例：`https://mcp.example.com/mcp`、`https://mcp.example.com:8443`、`https://mcp.example.com/server/mcp`。
- 无效：`mcp.example.com`（缺 scheme）、`https://mcp.example.com#fragment`（含 fragment）。尾斜杠形式技术上有效但 **SHOULD** 一致用无尾斜杠。

### 9 Access Token Usage

#### 9.1 Token Requirements

- client **MUST** 用 `Authorization: Bearer <token>` 头（OAuth 2.1 §5.1.1）；**MUST NOT** 把 token 放 URI query；授权 **MUST** 在每个 HTTP 请求包含。

```http
GET /mcp HTTP/1.1
Host: mcp.example.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

#### 9.2 Token Handling

- server（作 OAuth 2.1 resource server）**MUST** 按 RFC9702 校验 access token，并 **MUST** 校验 token 是专门为其（audience）签发（RFC8707）；失败 **MUST** 按 RFC6750 返回 `401`。
- client **MUST NOT** 把非本 server AS 签发的 token 发给 server；server **MUST** 仅接受自身资源的 token，**MUST NOT** 接受/中转其他 token。

### 10 Refresh Tokens

- client **MUST** 在传输与存储中保密 refresh token；**SHOULD** 在 `grant_types` 含 `refresh_token`；AS metadata 含 `offline_access` 时 **MAY** 在授权/token 请求 `scope` 加 `offline_access`；**MUST NOT** 假定会签发。
- server **SHOULD NOT** 在 `WWW-Authenticate` scope 或 `scopes_supported` 含 `offline_access`（refresh token 非资源需求）。

### 11 Error Handling

| Status | 含义 | 使用 |
|---|---|---|
| 401 | Unauthorized | 需授权或 token 无效 |
| 403 | Forbidden | scope 无效或权限不足 |
| 400 | Bad Request | 畸形授权请求 |

#### 11.1 Scope Challenge Handling

##### 11.1.1 Runtime Insufficient Scope Errors

- client 运行时带 scope 不足的 token 请求，server **SHOULD** 响应 `403 Forbidden` + `WWW-Authenticate: Bearer error="insufficient_scope", scope="...", resource_metadata="..."`。
- server **SHOULD** 在单次挑战中含当前操作所需全部 scope（不增量挑战，避免多次往返）；scope 由请求参数/上下文动态确定后一起发出。

```http
HTTP/1.1 403 Forbidden
WWW-Authenticate: Bearer error="insufficient_scope", scope="files:write", resource_metadata="https://mcp.example.com/.well-known/oauth-protected-resource"
```

##### 11.1.2 Step-Up Authorization Flow

- 遇 `insufficient_scope`，代表用户的 client **SHOULD** 通过 step-up 授权请求更大 scope 集；自行行动 client（`client_credentials`）**MAY** 尝试或立即中止。
- 流程：① 解析错误；② 计算「先前请求 scope 集 ∪ 当前挑战 scope」的并（保留已授予权限）；③ 用该 scope 集（重新）授权；④ 重试原请求**不超过几次**，否则视为永久失败。
- server **MUST** 在判定 token 是否足够时考虑 scope 层级（宽 scope 蕴含窄 scope）。

### 12 Security Considerations

- 实现 **MUST** 遵循 Security Best Practices 文档的规范安全需求（token audience 绑定/校验、token  theft、通信安全、授权码保护、mix-up/confused deputy、开放重定向、CIMD 安全）。

### 13 MCP Authorization Extensions

- 可选、加性（不修改/破坏核心）、可组合、独立版本化。

---

## 16 Authorization Server Discovery

> [!abstract] 全文主线
> MCP server 通过 Protected Resource Metadata 通告关联 AS；client 通过 AS metadata 发现端点与能力。

### 1 Authorization Server Location

- server **MUST** 实现 Protected Resource Metadata（RFC9728），其文档 **MUST** 含 `authorization_servers` 字段（≥1 个 AS）。
- 多 AS 时各为独立 OAuth 2.0 AS；client 标识符对签发它的 AS 唯一。client **MUST** 为每个 AS 维护独立注册状态（凭证、token），**MUST NOT** 假定一个 AS 凭证被另一接受。

### 2 Protected Resource Metadata Discovery Requirements

- server **MUST** 实现以下之一以向 client 提供 AS 位置：① `WWW-Authenticate` 头在 `401` 响应中带 `resource_metadata`；② Well-Known URI（RFC9728）。
- client **MUST** 支持两种；存在头的 `resource_metadata` URL 时用之，否则 **MUST** 回退按序构造/请求 well-known URI。
- server **MAY** 在 `WWW-Authenticate` 挑战含 `scope`（语义见 [[#15 Authorization]] §6）。

### 3 Authorization Server Metadata Discovery

- MCP 用 RFC8414 默认 `oauth-authorization-server` well-known 后缀（无应用特定后缀）。
- 含 path 的 issuer（如 `https://auth.example.com/tenant1`）client **MUST** 按序试：① OAuth path 插入；② OIDC path 插入；③ OIDC path 追加。无 path 则：① OAuth；② OIDC。
- 取回 metadata 后 client **MUST** 校验文档 `issuer` 与用于构造 well-known URL 的 issuer 标识**完全相同**；不同则 **MUST NOT** 使用该 metadata（如 `attacker.example` 文档含 `honest.example` 须拒绝）。

---

## 17 Client Registration

> [!abstract] 全文主线
> 三种机制，支持全部选项的 client **SHOULD** 按优先级：① 预注册信息；② CIMD（若 AS 支持）；③ DCR（回退）；④ 提示用户输入。

### 1 Client ID Metadata Documents（CIMD）

- client 与 AS **SHOULD** 支持：client 用 HTTPS URL 作 client_id，指向含 client metadata 的 JSON 文档（解决无预存在关系场景）。

#### 1.1 Implementation Requirements

- **Clients MUST**：在 HTTPS URL（含 path，如 `https://example.com/client.json`）托管 metadata 文档；文档**至少**含 `client_id`/`client_name`/`redirect_uris`；`client_id` 值**MUST** 与文档 URL 完全匹配；**MAY** 用 `private_key_jwt` 认证。
- **Authorization Servers MUST**：遇 URL 形式 client_id 时获取文档；校验文档 `client_id` 与 URL 完全匹配；尊重 HTTP 缓存头缓存；校验授权请求 `redirect_uri` 属于文档；校验文档结构为有效 JSON 含必需字段。

#### 1.2 Example Metadata Document

```json
{ "client_id": "https://app.example.com/oauth/client-metadata.json", "client_name": "Example MCP Client", "client_uri": "https://app.example.com", "logo_uri": "https://app.example.com/logo.png", "redirect_uris": ["http://127.0.0.1:3000/callback", "http://localhost:3000/callback"], "grant_types": ["authorization_code"], "response_types": ["code"], "token_endpoint_auth_method": "none" }
```

#### 1.4 Advertising CIMD Support

- AS 在 OAuth AS metadata 含 `"client_id_metadata_document_supported": true` 通告；client **SHOULD** 检查此能力，不可用时 **MAY** 回退 DCR/预注册。

### 2 Pre-registration

- client **SHOULD** 支持静态凭证选项（硬编码特定 client ID/凭证，或 UI 让用户输入）。

### 3 Dynamic Client Registration（DCR）

- **已弃用**（用 CIMD 替代）；仍为不支持 CIMD 的 AS 保留向后兼容。client/AS **MAY** 支持 RFC7591 免交互取得 client ID。

#### 3.1 Application Type and Redirect URI Constraints

- client **MUST** 在 DCR 时指定恰当 `application_type`：native 应用（桌面/移动/CLI/localhost web）**SHOULD** 用 `"native"`；web 应用（非 localhost 远程浏览器应用）**SHOULD** 用 `"web"`。省略默认 `"web"` 可能与 native 风格 redirect URI 冲突。
- client **MUST** 准备处理因 redirect URI 约束的注册失败，向用户/开发者展示有意义错误；**MAY** 调整 `application_type` 或 redirect URI 重试。

### 4 Authorization Server Binding

- 用预注册或持久化 DCR 凭证的 client **MUST** 把凭证与签发 AS 关联（以 issuer 标识为键）；AS 变更（经更新的 protected resource metadata 检测）时 **MUST NOT** 复用其他 AS 凭证，**MUST** 重新注册。
- CIMD 形式 client ID 跨 AS 可移植（自托管 HTTPS URL，AS 按需解析），AS 变更无需重注册。

---

## 18 Authorization Security Considerations

> [!abstract] 全文主线
> 实现 **MUST** 考虑的安全要求；并 **MUST** 遵循 OAuth 2.1 §7 最佳实践。

### 1 Token Audience Binding and Validation

- client **MUST** 在授权/token 请求含 `resource` 参数（RFC8707）；server **MUST** 校验呈交的 token 是专门为其签发。**Token 透传（passthrough）显式禁止**。

### 2 Token Theft

- client/server **MUST** 实现安全 token 存储；AS **SHOULD** 发短寿命 access token 减小泄露影响；public client **MUST** 轮换 refresh token（OAuth 2.1 §7.5）。

### 3 Communication Security

- **MUST** 遵循 OAuth 2.1 §7.1：所有 AS 端点 **MUST** HTTPS；所有 redirect URI **MUST** 为 localhost 或 HTTPS。

### 4 Authorization Code Protection

- client **MUST** 实现 PKCE（RFC7636）并在继续前校验 AS 支持；技术上可行时 **MUST** 用 `S256` challenge 方法。
- OAuth 2.0 AS metadata 若 `code_challenge_methods_supported` 缺失 → AS 不支持 PKCE，client **MUST** 拒绝继续；OIDC Discovery **MUST** 含该字段，缺失则 **MUST** 拒绝。

### 5 Mix-Up Attacks

- 控制某 AS 的攻击者可能让 client 把另一诚实 AS 签发的 code/token 发给自己（mix-up）。**MUST** 按 RFC9207（校验 `iss`）缓解。

### 6 Open Redirection

- client **MUST** 有在 AS 注册的 redirect URI；AS **MUST** 精确校验防重定向攻击；client **SHOULD** 用/校验 `state` 参数并丢弃不匹配结果。

### 7 Client ID Metadata Document Security

- AS 实现 CIMD **MUST** 考虑 SSRF 风险（取 metadata 文档时）。
- **7.1 Abuse Protection**：AS **SHOULD** 考虑滥用保护。
- **7.2 Localhost Redirect URI Risks**：CIMD 自身不能防 localhost URL 冒充；AS **SHOULD** 对仅 localhost 的 redirect URI 显示额外警告，**MAY** 要求额外证明。
- **7.3 Trust Policies**：AS **MAY** 实现基于域的信任策略接受 CIMD。

### 8 Confused Deputy Problem

- 作第三方 API 中介的 MCP proxy server 用静态 client ID 时，**MUST** 在转发到第三方 AS 前为每个第三方 AS 取得用户同意；**MUST** 在授权时清晰显示 redirect URI 主机名。

### 9 Access Token Privilege Restriction

- server **MUST** 在处理前校验 access token 是专门为其签发（audience），拒绝不含自身 audience 的 token。
- 若 server 向上下游 API 发请求，所用 access token 是上游 AS 签发的**独立** token；server **MUST NOT** 把从 MCP client 收到的 token 透传给上游。client **MUST** 实现并使用 `resource` 参数（RFC8707）绑定 token 到目标资源。

---

## 19 Roots

> [!warning] 已弃用（SEP-2577）
> 自 2026-07-28 弃用，至少保留 12 个月后才可移除。新实现 **SHOULD NOT** 采用；迁移为用 tool 参数 / resource URI / server 配置传目录文件。当前仍可用。

- Roots 让 client 向 server 暴露文件系统「roots」（目录/文件），使 server 聚焦相关操作。它们是**信息性指引而非访问控制机制**；协议不强制 server 留在 roots 内。server 可向支持的 client 请求 roots 列表。

### 1 User Interaction Model

- 通常通过 workspace/project 选择器暴露；可结合 VCS 自动检测。协议不强制特定交互模型。

### 2 Capabilities

- 支持 roots 的 client **MUST** 在每个请求的 `_meta.io.modelcontextprotocol/clientCapabilities` 声明 `roots` 能力。

### 3 Protocol Messages

#### 3.1 Listing Roots

- 处理 client 请求期间，server 发含 `roots/list` 请求的 `InputRequiredResult`；client 在重试请求的 `inputResponses` 返回 `roots` 数组（`uri` + `name`）。

```json
{ "method": "roots/list" }
{ "roots": [ { "uri": "file:///home/user/projects/myproject", "name": "My Project" } ] }
```

### 4 Message Flow

- `tools/call(id:1)` → `InputRequiredResult(roots/list)` → `tools/call(id:2, inputResponses{key: roots} + requestState)`。

### 5 Data Types

#### 5.1 Root

- `uri`：root 唯一标识；当前规范 **MUST** 为 `file://` URI。`name`：可选展示名。

```json
{ "uri": "file:///home/user/projects/myproject", "name": "My Project" }
```

#### 5.1.1 Project Directory / 5.1.2 Multiple Repositories

- 多仓库示例：`file:///home/user/repos/frontend`、`file:///home/user/repos/backend` 两个 root。

### 6 Error Handling

- 出错时 client 无需以错误消息重放初始调用（MRTR 模式下 server 不在等待响应）。

### 7 Security Considerations

- **Clients MUST**：仅以适当权限暴露 roots；校验所有 root URI 防路径遍历；实现访问控制；监控可达性；处理 roots 不可用；操作中尊重 root 边界。
- **Servers SHOULD**：操作中校验路径；尊重 root 边界。

### 8 Implementation Guidelines

- **Clients SHOULD**：暴露前征用户同意；提供清晰 root 管理 UI；暴露前校验可达性；监控变更；使用前检查 roots 能力；适当缓存。
- **Servers SHOULD**：操作中尊重 root 边界；适当缓存 root 信息。

---

## 20 Sampling

> [!warning] 已弃用（SEP-2577）
> 自 2026-07-28 弃用；迁移为直接对接 LLM provider API。当前仍可用。

- Server 经 client 请求 LLM 采样（completions/generations）；client 保留对模型访问/选择/权限的控制，无需 server API key。Server 可请求文本/音频/图像，可选含 MCP server 上下文。

### 1 User Interaction Model

- 支持 agentic 行为（LLM 调用嵌套在其他 server 特性内）。信任安全上 **SHOULD** 始终有人在环可拒绝采样请求。

### 2 Tools in Sampling

- Server 可在采样请求中提供 `tools` 数组 + 可选 `toolChoice` 请求工具使用。工具定义**限定于该采样请求**（无需对应已注册工具）。
- Client **MUST** 声明 `sampling.tools` 能力才收到工具启用请求；server **MUST NOT** 向未声明的 client 发工具启用请求。

### 3 Capabilities

- 支持 sampling 的 client **MUST** 声明 `sampling` 能力。工具用：`sampling: {tools:{}}`；上下文包含（**弃用**）：`sampling: {context:{}}`。
- `includeContext` 取值 `"thisServer"`/`"allServers"` 依 SEP-2596 弃用（最迟随 Sampling 移除）；server **SHOULD** 避免（省略即默认 `"none"`），**SHOULD NOT** 用除非 client 声明 `sampling.context`。

### 4 Protocol Messages

#### 4.1 Creating Messages

- 处理 client 请求期间，server 发含 `sampling/createMessage` 的 `InputRequiredResult`；params 含 `messages`/`modelPreferences`/`temperature`/`systemPrompt`/`includeContext`/`maxTokens`。

```json
{ "method": "sampling/createMessage", "params": { "messages": [ { "role": "user", "content": { "type": "text", "text": "What is the capital of France?" } } ], "modelPreferences": { "hints": [ { "name": "claude-3-sonnet" } ], "costPriority": 0.3, "intelligencePriority": 0.8, "speedPriority": 0.5 }, "temperature": 0.1, "systemPrompt": "You are a helpful assistant.", "includeContext": "thisServer", "maxTokens": 100 } }
```

#### 4.2 Sampling with Tools

- 请求带 `tools` + 可选 `toolChoice`；LLM 可调用指定工具、收结果、续对话（单采样请求流内）。

#### 4.3 Multi-turn Tool Loop

- 收到 LLM 工具使用后，server 通常：① 执行工具；② 新采样请求附工具结果；③ 收 LLM 响应（可能含新工具使用）；④ 按需重复（可设上限，末轮 `toolChoice: {mode:"none"}` 强制最终结果）。

### 5 Message Content Constraints

#### 5.1 Tool Result Messages

- 含 `tool_result` 的 user 消息 **MUST** 仅含 tool results，不得与其他内容类型混合（兼容 OpenAI `tool`/Gemini `function` 角色）。

#### 5.2 Tool Use and Result Balance

- 每个含 `ToolUseContent` 的 assistant 消息 **MUST** 后跟一个**完全由 `ToolResultContent` 组成**的 user 消息，每个工具使用（`id`）在任意其他消息前由对应 `toolUseId` 结果匹配。

### 6 Cross-API Compatibility

- 跨 Claude/OpenAI/Gemini：工具使用在继续前解决；provider 可并行处理多工具使用；保持一致的请求-响应模式。

#### 6.1 Message Roles

- 两角色 `user`/`assistant`；工具使用以 `assistant` 角色发送，工具结果以 `user` 角色返回且不得含其他内容。

#### 6.2 Tool Choice Modes

- `auto`（默认，模型自决）、`required`（完成前 MUST 用至少一工具）、`none`（MUST NOT 用工具）。

#### 6.3 Parallel Tool Use

- MCP 允许模型并行多工具使用（返回 `ToolUseContent` 数组）；Claude/OpenAI（`parallel_tool_calls:false` 可禁）/Gemini 原生支持。

### 8 Data Types

#### 8.1 Messages

- `role` 为 `user`/`assistant`；`content` 可为 `text`/`image`（base64+`mimeType`）/`audio`。采样请求的消息列表 **SHOULD NOT** 跨请求保留。

#### 8.2 Model Preferences

- 模型选择抽象：能力优先级 + 可选模型提示。

##### 8.2.1 Capability Priorities

- 三个归一化优先级（0-1）：`costPriority`（低成本）、`speedPriority`（低延迟）、`intelligencePriority`（高能力）。

##### 8.2.2 Model Hints

- 提示作可灵活匹配模型名的子串；多提示按偏好顺序评估；client **MAY** 映射到不同 provider 等效模型；提示为建议性，client 做最终选择。

#### 8.3 System Prompt

- 可选 `systemPrompt`；client **MAY** 修改或忽略且不通知 server。

#### 8.4 Context Inclusion

- `none`（无附加）/ `thisServer` / `allServers`（后两者弃用）。client **MAY** 修改或忽略。

#### 8.5 Sampling Parameters

- `temperature`：随机性；`maxTokens`：**必填**，client **MUST** 尊重；`stopSequences`；`metadata`：client **MAY** 修改或忽略。

#### 8.6 Result Fields

- `role`/`content`（单块或数组）/ `model`/`stopReason`：`endTurn`/`stopSequence`/`maxTokens`/`toolUse`（非穷举，实现可自定义）。

### 9 Error Handling

- 出错或用户拒绝时 client 无需重放初始调用。

### 10 Security Considerations

- client **SHOULD** 实现审批控制、校验消息内容、尊重模型提示、限流；双方 **MUST** 妥善处理敏感数据。
- 用工具时：server **MUST** 确保 `stopReason:"toolUse"` 时每个 `ToolUseContent` 由匹配 `toolUseId` 的 `ToolResultContent` 回应，且 user 消息仅含工具结果；双方 **SHOULD** 实现工具循环迭代上限。

---

## 21 Elicitation

> [!abstract] 全文主线
> Server 经 client 向用户请求补充信息。两种模式：**Form**（带可选 JSON Schema 的结构化数据）与 **URL**（导向外部 URL 处理敏感交互，不流经 MCP client）。

### 1 User Interaction Model

- 嵌套交互式工作流。「敏感信息」指授权/交易的 secret 与凭证；一般联系/档案信息不绝对禁止。
- **MCP clients MUST**：server **MUST NOT** 用 form 模式请求敏感信息（密码/API key/token/支付凭证），**MUST** 用 URL 模式；client 须清晰显示请求 server、尊重隐私、提供拒绝/取消、form 允许审阅修改、URL 显示域名并征得同意后再导航。

### 2 Capabilities

- 支持 elicitation 的 client **MUST** 声明 `elicitation` 能力，含 `form`/`url`；空对象等价于仅 form（向后兼容）。**MUST** 支持至少一种模式；server **MUST NOT** 发 client 不支持的模式。

```json
{ "elicitation": { "form": {}, "url": {} } }
```

### 3 Protocol Messages

#### 3.1 Elicitation Requests

- 处理 client 请求期间，server 发含 `elicitation/create` 的 `InputRequiredResult`。所有请求 **MUST** 含：`mode`（`form`/`url`，form 可省略默认 `"form"`）、`message`。

| Name | Type | Options | 描述 |
|---|---|---|---|
| `mode` | string | `form`,`url` | 模式；form 可省略默认 `form` |
| `message` | string | — | 解释为何需要交互的可读消息 |
| `requestedSchema` | object | — | form 模式：定义响应结构的 JSON Schema |

#### 3.2 Form Mode Elicitation Requests

- **MUST** 指定 `mode:"form"` 或省略，并含 `requestedSchema`。

##### 3.2.1 Requested Schema

- 限制为**仅有基元属性的扁平对象**。支持类型：

| 类型 | 说明 |
|---|---|
| string | 支持 `format`: `email`/`uri`/`date`/`date-time` |
| number / integer | 数值 |
| boolean | 布尔 |
| enum（单选/多选） | `enum` 或 `oneOf`/`anyOf` + `const`（可带 `title`） |

- 复杂嵌套结构、对象数组（枚举除外）等高级特性**不支持**（简化 client 体验）。所有基元类型支持可选 `default`。

##### 3.2.2 Example: Simple Text Request / 3.2.3 Example: Structured Data Request

```json
{ "method": "elicitation/create", "params": { "mode": "form", "message": "Please provide your GitHub username", "requestedSchema": { "type": "object", "properties": { "name": { "type": "string" } }, "required": ["name"] } } }
// 响应: { "action": "accept", "content": { "name": "octocat" } }
```

#### 3.3 URL Mode Elicitation Requests

- **MUST** 指定 `mode:"url"`、`message`，并含 `url`（有效 URL）。**不**用于授权 MCP client 访问 MCP server（那是 MCP auth）；用于 server 需代用户获取敏感信息或第三方授权。client 的 bearer token 不变。

```json
{ "method": "elicitation/create", "params": { "mode": "url", "url": "https://mcp.example.com/ui/set_api_key", "message": "Please provide your API key to continue." } }
```

### 4 Message Flow

- **4.1 Form Mode**：`tools/call(id:1)` → `InputRequiredResult(elicitation/create mode:form)` → 用户填 → `tools/call(id:2, user response)` → 结果。
- **4.2 URL Mode**：`tools/call(id:1)` → `InputRequiredResult(elicitation/create mode:url, requestState)` → 用户同意打开 URL → 带外交互 → `tools/call(id:2, Accept, requestState)` → server 据 `requestState` 判断完成 → 结果。

### 5 Response Actions

- **Accept**（提交数据，form 含 `content`）、**Decline**（显式拒绝，省略 `content`）、**Cancel**（未显式选择而关闭，省略 `content`）。server 应分别处理（处理数据/提供替代/稍后重试）。

### 6 Implementation Considerations

#### 6.1 Statefulness

- Elicitation 不要求 server 经 MRTR 维护用户状态；若存状态，server **MUST** 依安全最佳实践将其安全关联到个体用户。

#### 6.2 URL Mode for Sensitive Data

- server 导向 HTTPS 安全页 → 用户信任域填凭证 → server 安全绑定用户身份存储 → 后续请求用存储凭证。敏感凭证**从不**流经 LLM 上下文/MCP client/中间 server。

#### 6.3 URL Mode for OAuth Flows

- 与外部 API 的授权**独立于 MCP 授权**；server **MUST NOT** 依赖 URL 模式为自身授权用户。

##### 6.3.1 Understanding the Distinction

- 关键安全要求：① 第三方凭证**不得**流经 MCP client；② server **MUST NOT** 用 client 凭证访问第三方（即 token 透传，禁止）；③ 用户**MUST** 直接在 MCP 协议外授权 server；④ server 负责存储/管理第三方 token（即 server 须有状态）。

##### 6.3.2 Implementation Pattern

- server 生成授权 URL（作第三方 OAuth client）→ 存绑定用户身份的状态 → 发 URL 模式请求（含 `requestState`）→ 用户完成 OAuth → 第三方重定向回 server → server 绑定用户身份存 token → 后续请求用。

### 7 Error Handling

- server **SHOULD NOT** 假定 elicitation 总成功，**MUST** 处理用户拒绝/取消或 client 失败。

### 8 Security Considerations

#### 8.1 Safe URL Handling

- **Server MUST**：URL 中 **MUST NOT** 含终端用户敏感信息（凭证/PII）；**MUST NOT** 提供预认证可访问受保护资源的 URL（防冒充）；非开发环境 **SHOULD** 用 HTTPS。
- **Client MUST**：**MUST NOT** 自动预取 URL/元数据；**MUST NOT** 未经用户明确同意打开；**MUST** 同意前展示完整 URL；以安全方式打开（不使 client/LLM 可 inspect 内容）；**SHOULD** 高亮域名防子域伪造、对 Punycode 等可疑 URI 警告。

#### 8.2 Identifying the User

- server **MUST NOT** 依赖 client 提供的用户标识（可伪造），**SHOULD** 依赖 MCP authorization server（如 `sub` claim）识别。

#### 8.3 Form Mode Security

- server **MUST NOT** 经 form 请求敏感信息；client **SHOULD** 按 schema 校验响应；server **SHOULD** 校验收到数据匹配 schema。

##### 8.3.1 Phishing

- URL 模式可被攻击者用于发钓鱼链接。server **MUST** 验证打开 URL 的用户与发起 elicitation 的用户一致（如比对 MCP AS 的权威 `sub` 与 session cookie 的 `sub`），防 Alice 诱骗 Bob 完成授权导致账号接管。机制须抗攻击者修改 elicitation URL。

---

## 22 Server - Overview

> [!abstract] 全文主线
> Server 提供把上下文注入语言模型的基本构件（primitives）。每个原语可归为如下控制层级：Prompts = 用户控制、Resources = 应用控制、Tools = 模型控制。

- Server 提供让 client / server / LLM 间产生丰富交互的基础构件。三类原语：

| Primitive | Control | Description | Example |
|---|---|---|---|
| Prompts | User-controlled | 交互式模板，由用户选择触发 | 斜杠命令、菜单项 |
| Resources | Application-controlled | 由 client 附加与管理的上下文数据 | 文件内容、git 历史 |
| Tools | Model-controlled | 暴露给 LLM 以执行动作的函数 | API POST 请求、写文件 |

- **Prompts**：预定义模板或指令，引导语言模型交互。
- **Resources**：向模型提供额外上下文的结构化数据或内容。
- [[工具调用|Tools]]：允许模型执行动作或检索信息的可执行函数。

---

## 23 Discovery

> [!note] 替代握手
> `server/discover` 让 client 在发送任何其他请求前查询 server 支持的协议版本、能力与身份。Server **MUST** 实现它（取代旧版 `initialize` 握手）。

### 1 Request

- 请求除标准 `_meta` 外不携带任何 body 参数。

```json
{
  "jsonrpc": "2.0",
  "id": "discover-1",
  "method": "server/discover",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientInfo": {
        "name": "ExampleClient",
        "version": "1.0.0"
      },
      "io.modelcontextprotocol/clientCapabilities": {}
    }
  }
}
```

### 2 Response

- Server 用其支持的协议版本、能力与身份应答。该操作支持 **caching**。

```json
{
  "jsonrpc": "2.0",
  "id": "discover-1",
  "result": {
    "resultType": "complete",
    "supportedVersions": ["2026-07-28"],
    "capabilities": {
      "tools": {},
      "resources": {}
    },
    "_meta": {
      "io.modelcontextprotocol/serverInfo": {
        "name": "ExampleServer",
        "version": "1.0.0"
      }
    },
    "instructions": "This server provides weather and resource utilities.",
    "ttlMs": 3600000,
    "cacheScope": "public"
  }
}
```

### 3 When to Call

- 调用 `server/discover` 对 client **可选**——client 可内联调用任何 RPC，并在 server 不支持所请求版本时处理 `UnsupportedProtocolVersionError`。但在两种场景有用：
  - **Presenting server information**：一次性取回 identity / capabilities / supported versions，免得分别探测 `tools/list`/`prompts/list`/`resources/list`。
  - **stdio backward-compatibility probe**：stdio 无逐请求 HTTP 状态码驱动回退；同时支持现代（`_meta`）与旧版（`initialize` 握手）server 的 client **SHOULD** 先发 `server/discover` 探测（见上文响应示例）。

### 4 Data Types

#### 4.1 DiscoverResult

- 发现结果包含：
  - `supportedVersions`：server 支持的协议版本；client 应从中选一个用于后续请求。
  - `capabilities`：server 支持的能力（tools / resources / prompts 等）。
  - `_meta['io.modelcontextprotocol/serverInfo']`：server 软件名与版本；server **SHOULD** 包含此字段。
  - `instructions`：可选的、面向 LLM 的自然语言使用指引。

> [!warning] serverInfo 不可信
> `serverInfo` 由 server 自报、协议不验证，仅供展示/日志/调试。Client **SHOULD NOT** 据其改变行为，**SHOULD NOT** 据其做安全决策。

---

## 24 Prompts

> [!abstract] 全文主线
> Server 标准化暴露 prompt 模板：client 可发现可用 prompts、取回内容、传参定制。本页请求示例省略 `_meta`（每个请求 **MUST** 含所需 `_meta` 字段）。

### 1 User Interaction Model

- Prompts 设计为 **user-controlled**（由用户显式选择触发，非指内容由谁编写——内容由 server 定义）。通常经 UI 中用户发起的命令（如斜杠命令）触发；协议不强制特定交互模型。

### 2 Capabilities

- 支持 prompts 的 server **MUST** 在 `DiscoverResult.capabilities` 声明 `prompts` 能力：

```json
{ "capabilities": { "prompts": { "listChanged": true } } }
```

- `listChanged`：server 在可用 prompt 列表变化时是否发通知。
- 声明 `prompts` 能力的 server **MUST** 响应 `prompts/list` 请求，返回当前对请求 client 可用的 prompt 集合。该集合 **MAY** 为空、**MAY** 随时间变化（见 List Changed Notification），但 **MUST NOT** 随连接变化或作为同一连接上其他请求的副作用变化。集合 **MAY** 随请求所带授权变化（如仅返回调用者 scope 允许的 prompts）——因凭证是逐请求输入而非连接状态。

### 3 Protocol Messages

#### 3.1 Listing Prompts

- client 发 `prompts/list` 取回可用 prompts。该操作支持 **pagination** 与 **caching**。

```json
{ "jsonrpc": "2.0", "id": 1, "method": "prompts/list", "params": { "cursor": "optional-cursor-value" } }
```

#### 3.2 Getting a Prompt

- client 发 `prompts/get` 取回特定 prompt；参数可经 **completion API** 自动补全。

```json
{ "jsonrpc": "2.0", "id": 2, "method": "prompts/get", "params": { "name": "code_review", "arguments": { "code": "def hello():\n    print('world')" } } }
```

- Server **MAY** 也以 `InputRequiredResult` 响应 `prompts/get`，表示解析 prompt 前需额外输入（遵循 **Multi Round-Trip Requests**）。重试时 client 在请求参数中带 `inputResponses`，并（若 server 提供）带 `requestState`。

#### 3.3 List Changed Notification

- 可用 prompt 列表变化时，声明 `listChanged` 能力的 server **SHOULD** 向已开 `subscriptions/listen` 流（`promptsListChanged: true`）的 client 发通知：

```json
{ "jsonrpc": "2.0", "method": "notifications/prompts/list_changed" }
```

### 4 Message Flow

| | Server | Client | 说明 |
|---|---|---|---|
| Discovery | `prompts/list` | List of prompts | — |
| Usage | `prompts/get` | Prompt content | — |
| Changes | `subscriptions/listen` (promptsListChanged:true) → `notifications/subscriptions/acknowledged` → `notifications/prompts/list_changed` | `prompts/list` | Updated prompts |

### 5 Data Types

#### 5.1 Prompt

- `name`：prompt 唯一标识。
- `title`：可选的可读展示名。
- `description`：可选的可读描述。
- `icons`：可选的 UI 展示图标数组。
- `arguments`：可选的定制参数列表。

#### 5.2 PromptMessage

- `role`：`user` 或 `assistant`，指示说话者。
- `content`：下列内容类型之一。所有内容类型支持可选 `annotations`（audience / priority / modification 元数据）。

##### 5.2.1 Text Content

```json
{ "type": "text", "text": "The text content of the message" }
```

##### 5.2.2 Image Content

```json
{ "type": "image", "data": "base64-encoded-image-data", "mimeType": "image/png" }
```

- 图像数据 **MUST** base64 编码并含合法 MIME type（启用多模态交互）。

##### 5.2.3 Audio Content

```json
{ "type": "audio", "data": "base64-encoded-audio-data", "mimeType": "audio/wav" }
```

- 音频数据 **MUST** base64 编码并含合法 MIME type。

##### 5.2.4 Resource Links

- Prompt 消息 **MAY** 含指向 **Resources** 的链接（URI 由 client 取回），支持与常规 resources 相同的 `annotations`。

```json
{ "type": "resource_link", "uri": "file:///project/src/main.rs", "name": "main.rs", "description": "Primary application entry point", "mimeType": "text/x-rust" }
```

##### 5.2.5 Embedded Resources

- 嵌入式资源允许在消息中直接引用 server 侧资源（文本或二进制，须含合法 URI + MIME type）。

```json
{ "type": "resource", "resource": { "uri": "resource://example", "mimeType": "text/plain", "text": "Resource content" } }
```

### 6 Error Handling

- Server **SHOULD** 对常见失败返回标准 JSON-RPC 错误：

| 失败 | 错误码 |
|---|---|
| Invalid prompt name | `-32602` (Invalid params) |
| Missing required arguments | `-32602` (Invalid params) |
| Internal errors | `-32603` (Internal error) |

### 7 Implementation Considerations

- Server **SHOULD** 处理前校验 prompt 参数。
- Client **SHOULD** 对大 prompt 列表处理分页。
- 双方 **SHOULD** 尊重能力协商。

### 8 Security

- 实现 **MUST** 仔细校验所有 prompt 输入/输出，防注入攻击或越权访问资源。

---

## 25 Resources

> [!abstract] 全文主线
> Server 标准化暴露 resources（向 LLM 提供上下文的数据，如文件、DB schema、应用特定信息）。每个 resource 由唯一 **URI** 标识。本页请求示例省略 `_meta`（每个请求 **MUST** 含所需 `_meta` 字段）。

### 1 User Interaction Model

- Resources 设计为 **application-driven**（host 应用按自身需要决定如何纳入上下文）：可经 UI 元素显式选择、搜索过滤、或依启发式/模型选择自动包含。协议不强制特定交互模型。

### 2 Capabilities

- 支持 resources 的 server **MUST** 声明 `resources` 能力：

```json
{ "capabilities": { "resources": { "listChanged": true, "subscribe": true } } }
```

- `listChanged`：列表变化时是否发通知。`subscribe`：是否支持经 `subscriptions/listen` 的 `resourceSubscriptions` 过滤器对特定资源发更新通知。两特性可独立/同时/都不声明；都不声明时可省略。

- 声明 `resources` 能力的 server **MUST** 响应 `resources/list`，返回当前对请求 client 可用的资源集合。该集合 **MAY** 为空、**MAY** 变化，但 **MUST NOT** 随连接变化或作为其他请求副作用变化；**MAY** 随请求所带授权变化。

### 3 Protocol Messages

#### 3.1 Listing Resources

- client 发 `resources/list` 发现可用资源，支持 **pagination** + **caching**。

```json
{ "jsonrpc": "2.0", "id": 1, "method": "resources/list", "params": { "cursor": "optional-cursor-value" } }
```

#### 3.2 Reading Resources

- client 发 `resources/read` 取回内容，支持 **caching**。Server **MAY** 在单次响应中返回多个资源内容（如读目录资源时返回多文件）。Server **MAY** 也以 `InputRequiredResult` 响应（遵循 **Multi Round-Trip Requests**）。

```json
{ "jsonrpc": "2.0", "id": 2, "method": "resources/read", "params": { "uri": "file:///project/src/main.rs" } }
```

- 若 `uri` scheme 为 `https://`，client **MAY** 直接从 web 取回资源（见 Common URI Schemes）。

#### 3.3 Resource Templates

- 资源模板用 **URI templates** 暴露参数化资源；参数可经 completion API 自动补全；支持 pagination + caching。

```json
{ "jsonrpc": "2.0", "id": 3, "method": "resources/templates/list", "params": { "cursor": "optional-cursor-value" } }
```

#### 3.4 List Changed Notification

- 列表变化时，声明 `listChanged` 的 server **SHOULD** 发通知：

```json
{ "jsonrpc": "2.0", "method": "notifications/resources/list_changed" }
```

#### 3.5 Subscriptions

- client 经 `subscriptions/listen` 并在 `notifications.resourceSubscriptions` 列出资源 URI 来订阅变更；server 在被 watch 的资源变化时经所得流发 `notifications/resources/updated`。完整机制见 **Subscriptions**。

```json
{ "jsonrpc": "2.0", "method": "notifications/resources/updated", "params": { "_meta": { "io.modelcontextprotocol/subscriptionId": 4 }, "uri": "file:///project/src/main.rs" } }
```

### 4 Message Flow

| | Server | Client | 说明 |
|---|---|---|---|
| Resource Discovery | `resources/list` | List of resources | — |
| Resource Template Discovery | `resources/templates/list` | List of resource templates | — |
| Resource Access | `resources/read` | Resource contents | — |
| Subscribe to changes | `subscriptions/listen` (resourceSubscriptions) → `notifications/subscriptions/acknowledged` | `notifications/resources/updated` → `resources/read` | Updated contents |

### 5 Data Types

#### 5.1 Resource

- `uri`：资源唯一标识。`name`：资源名。`title`：可选展示名。`description`：可选描述。`icons`：可选图标。`mimeType`：可选 MIME type。`size`：可选字节大小。

#### 5.2 Resource Contents

- 资源可含文本或二进制数据。

##### 5.2.1 Text Content

```json
{ "uri": "file:///example.txt", "mimeType": "text/plain", "text": "Resource content" }
```

##### 5.2.2 Binary Content

```json
{ "uri": "file:///example.png", "mimeType": "image/png", "blob": "base64-encoded-data" }
```

#### 5.3 Annotations

- 资源、资源模板与内容块支持可选 `annotations` 提示 client 如何使用/展示资源：

| 字段 | 说明 |
|---|---|
| `audience` | 数组，预期受众；合法值 `"user"` / `"assistant"` |
| `priority` | 0.0–1.0，重要程度；1=最重要，0=最可选 |
| `lastModified` | ISO 8601 时间戳，资源最后修改时间 |

```json
{ "uri": "file:///project/README.md", "name": "README.md", "title": "Project Documentation", "mimeType": "text/markdown", "annotations": { "audience": ["user"], "priority": 0.8, "lastModified": "2025-01-12T15:00:58Z" } }
```

### 6 Common URI Schemes

#### 6.1 https://

- 表示 web 上可用资源。Server **SHOULD** 仅当 client 能自行从 web 取回/加载时才用此 scheme（不需经 MCP server 读取）；其他场景 **SHOULD** 用其他 scheme 或自定义 scheme。

#### 6.2 file://

- 标识行为如文件系统的资源（不须映射到真实物理文件系统）。MCP server **MAY** 以 XDG MIME type（如 `inode/directory`）标识非正则文件（如目录）。

#### 6.3 git://

- Git 版本控制集成。

#### 6.4 Custom URI Schemes

- 自定义 URI scheme **MUST** 符合 RFC3986，并考虑上述指引。

### 7 Error Handling

- 资源不存在时，server **MUST** 返回 code `-32602`（Invalid Params）的 JSON-RPC 错误；内部错误 **SHOULD** 返回 `-32603`。
- 向后兼容：client **SHOULD** 也接受 `-32002` 作资源未找到错误（旧版用此码）。
- Server **MUST NOT** 为不存在资源返回空 `contents` 数组（歧义：可能表示存在但无内容，或根本不存在）。

```json
{ "jsonrpc": "2.0", "id": 5, "error": { "code": -32602, "message": "Resource not found", "data": { "uri": "file:///nonexistent.txt" } } }
```

### 8 Security Considerations

- Server **MUST** 校验所有资源 URI。
- 敏感资源 **SHOULD** 实现访问控制。
- 二进制数据 **MUST** 正确编码。
- 操作前 **SHOULD** 校验资源权限。
- 服务 `file://` 资源时，server **MUST** 净化文件路径防目录遍历攻击。

---

## 26 Tools

> [!abstract] 全文主线
> Server 暴露可被 LLM 调用的 tools（查 DB、调 API、计算等）。每个 tool 由唯一 `name` 标识并含描述 schema 的元数据。本页请求示例省略 `_meta`（每个请求 **MUST** 含所需 `_meta` 字段）。

### 1 User Interaction Model

- Tools 设计为 **model-controlled**（LLM 依上下文理解与用户提示自动发现/调用）。协议不强制特定交互模型。
- 信任与安全：应**始终有人在环**可拒绝 tool 调用。应用 **SHOULD**：提供清晰展示哪些 tool 暴露给模型的 UI；tool 调用时插入视觉指示；对操作弹确认提示确保人在环。

### 2 Capabilities

- 支持 tools 的 server **MUST** 声明 `tools` 能力（`listChanged` 指示列表变化时是否发通知）：

```json
{ "capabilities": { "tools": { "listChanged": true } } }
```

- 声明 `tools` 能力的 server **MUST** 响应 `tools/list`，返回当前可用的 tool 集合（**MAY** 为空/变化，但 **MUST NOT** 随连接或副作用变化；**MAY** 随授权变化）。
- Server **SHOULD** 以确定性顺序返回 tools（底层集合不变时跨请求一致），以利 client 缓存 tool 列表、提升 LLM prompt 缓存命中率。

### 3 Protocol Messages

#### 3.1 Listing Tools

- client 发 `tools/list` 发现可用 tools，支持 pagination + caching。

```json
{ "jsonrpc": "2.0", "id": 1, "method": "tools/list", "params": { "cursor": "optional-cursor-value" } }
```

#### 3.2 Calling Tools

- client 发 `tools/call` 调用 tool：

```json
{ "jsonrpc": "2.0", "id": 2, "method": "tools/call", "params": { "name": "get_weather", "arguments": { "location": "New York" } } }
```

#### 3.3 Input Required Tool Results

- Server **MAY** 以 `InputRequiredResult` 响应 `tools/call`（表示完成前需额外输入，遵循 **Multi Round-Trip Requests**）。重试时 client 带 `inputResponses` 与（若提供）`requestState`，且 JSON-RPC `id` **MUST** 与初始请求不同。

```json
{ "jsonrpc": "2.0", "id": 2, "result": { "resultType": "input_required", "inputRequests": { "github_login": { "method": "elicitation/create", "params": { "mode": "form", "message": "Please provide your GitHub username", "requestedSchema": { "type": "object", "properties": { "name": { "type": "string" } }, "required": ["name"] } } } }, "requestState": "eyJsb2NhdGlvbiI6Ik5ldyBZb3JrIn0..." } }
```

#### 3.4 List Changed Notification

- 工具列表变化时，声明 `listChanged` 的 server **SHOULD** 向已开 `subscriptions/listen` 流（`toolsListChanged: true`）的 client 发通知：

```json
{ "jsonrpc": "2.0", "method": "notifications/tools/list_changed" }
```

### 4 Message Flow

| | Server | Client | LLM | 说明 |
|---|---|---|---|---|
| Discovery | `tools/list` | List of tools | — | — |
| Tool Selection | — | Select tool | — | — |
| Invocation | `tools/call` | Tool result | Process result | — |
| Updates | `subscriptions/listen` (toolsListChanged:true) → `notifications/subscriptions/acknowledged` → `notifications/tools/list_changed` | `tools/list` | — | Updated tools |

### 5 Data Types

#### 5.1 Tool

- `name`：工具唯一标识。`title`：可选展示名。`description`：功能可读描述。`icons`：可选图标。`inputSchema`：定义期望参数的 JSON Schema（默认 2020-12；**MUST** 为合法 JSON Schema 对象而非 `null`；无参 tool 用 `{ "type": "object", "additionalProperties": false }` 或 `{ "type": "object" }`）。`outputSchema`：可选、定义期望输出的 JSON Schema。`annotations`：可选、描述 tool 行为的属性。
- 信任与安全：client **MUST** 将 tool `annotations` 视为不可信，除非来自受信 server。

##### 5.1.1 Tool Names

- Tool 名 **SHOULD** 长 1–128 字符（含）；**SHOULD** 区分大小写；仅允许 ASCII 字母、数字、`_`、`-`、`.`；**SHOULD NOT** 含空格/逗号/特殊字符；**SHOULD** 在单 server 内唯一。
- 唯一性限定在单 server；聚合多 server 的 client/proxy **MAY** 遇命名冲突并 **SHOULD** 实现消歧策略（如加 server 前缀）。`serverInfo.name` 不保证全局唯一，**SHOULD NOT** 用于消歧。
- 合法示例：`getUser`、`DATA_EXPORT_v2`、`admin.tools.list`。

##### 5.1.2 x-mcp-header

- `x-mcp-header` 扩展属性让 server 指定将特定 tool 参数镜像为 **Streamable HTTP** 传输下的 HTTP 头，使网络中间件（LB/代理/WAF）无需解析 body 即可路由。其值指定结果 `Mcp-Param-{name}` 头的 name 部分。
- 约束（违反则 Streamable HTTP client **MUST** 拒绝该 tool 定义——即排除出 `tools/list` 结果，并 **SHOULD** 记录含 tool 名与原因的告警；其他传输如 stdio **MAY** 忽略）：
  - **MUST NOT** 为空。
  - **MUST** 匹配 HTTP field-name token 语法（1\*tchar，RFC 9110 §5.1）。
  - **MUST NOT** 含控制字符（含 CR/LF）。
  - 在 `inputSchema` 内所有 `x-mcp-header` 值间 **MUST** 大小写不敏感唯一。
  - **MUST** 仅用于基元类型参数（integer/string/boolean）；`number` 类型不允许。整数值 **MUST** 在 IEEE754 双精度安全范围（−2^53+1 至 2^53−1）。
  - **MUST** 仅用于从 schema 根静态可达的属性。
- Server 开发者 **SHOULD NOT** 将敏感参数（密码/API key/token/PII）标 `x-mcp-header`（头值对网络中间件可见）。

```json
{ "name": "execute_sql", "description": "Execute SQL on Google Cloud Spanner", "inputSchema": { "type": "object", "properties": { "region": { "type": "string", "description": "The region to execute the query in", "x-mcp-header": "Region" }, "query": { "type": "string", "description": "The SQL query to execute" } }, "required": ["region", "query"] } }
```

- 调用 `"region": "us-west1"` 时 client 加头 `Mcp-Param-Region: us-west1`。

#### 5.2 Tool Result

- Tool 结果可含 **structured** 或 **unstructured** 内容。非结构化内容在 `content` 字段（可含多类型项）。所有内容类型支持可选 `annotations`（同 resources/prompts 格式）。

##### 5.2.1 Text Content

```json
{ "type": "text", "text": "Tool result text" }
```

##### 5.2.2 Image Content

```json
{ "type": "image", "data": "base64-encoded-data", "mimeType": "image/png", "annotations": { "audience": ["user"], "priority": 0.9 } }
```

##### 5.2.3 Audio Content

```json
{ "type": "audio", "data": "base64-encoded-audio-data", "mimeType": "audio/wav" }
```

##### 5.2.4 Resource Links

- Tool **MAY** 返回指向 **Resources** 的链接（client 可订阅/取回）。支持同常规资源 `annotations`。Tool 返回的 resource links **不保证** 出现在 `resources/list` 结果中。

```json
{ "type": "resource_link", "uri": "file:///project/src/main.rs", "name": "main.rs", "description": "Primary application entry point", "mimeType": "text/x-rust" }
```

##### 5.2.5 Embedded Resources

- **MAY** 嵌入合适 URI scheme 的资源提供额外上下文；使用嵌入式资源的 server **SHOULD** 实现 `resources` 能力。支持同常规资源 `annotations`。

```json
{ "type": "resource", "resource": { "uri": "file:///project/src/main.rs", "mimeType": "text/x-rust", "text": "fn main() {\n    println!(\"Hello world!\");\n}", "annotations": { "audience": ["user", "assistant"], "priority": 0.7, "lastModified": "2025-05-03T14:30:00Z" } } }
```

##### 5.2.6 Structured Content

- 结构化内容以 JSON 值形式返回在 `structuredContent` 字段（任意 JSON 值，若定义 `outputSchema` 须符合之）。向后兼容：返回结构化内容的 tool **SHOULD** 同时以 `TextContent` 块返回序列化 JSON。`structuredContent` 是 server 产生的结果数据，与 LLM「structured outputs」（schema 约束模型生成）无关。

##### 5.2.7 Output Schema

- Tool **MAY** 提供 `outputSchema` 校验结构化结果：server **MUST** 提供符合 schema 的结构化结果；client **SHOULD** 据此校验。

```json
{ "name": "get_weather_data", "title": "Weather Data Retriever", "inputSchema": { "type": "object", "properties": { "location": { "type": "string" } }, "required": ["location"] }, "outputSchema": { "type": "object", "properties": { "temperature": { "type": "number" }, "conditions": { "type": "string" }, "humidity": { "type": "number" } }, "required": ["temperature", "conditions", "humidity"] } }
```

#### 5.3 Schema Examples

##### 5.3.1 Tool with default 2020-12 schema

```json
{ "name": "calculate_sum", "description": "Add two numbers", "inputSchema": { "type": "object", "properties": { "a": { "type": "number" }, "b": { "type": "number" } }, "required": ["a", "b"] } }
```

##### 5.3.2 Tool with explicit draft-07 schema

```json
{ "name": "calculate_sum", "description": "Add two numbers", "inputSchema": { "$schema": "http://json-schema.org/draft-07/schema#", "type": "object", "properties": { "a": { "type": "number" }, "b": { "type": "number" } }, "required": ["a", "b"] } }
```

##### 5.3.3 Tool with no parameters

```json
{ "name": "get_current_time", "description": "Returns the current server time", "inputSchema": { "type": "object", "additionalProperties": false } }
```

- 提供 `outputSchema` 帮助：严格校验响应、提供类型信息、引导正确解析、改善文档体验。数组输出示例：`{ "name": "list_users", "outputSchema": { "type": "array", "items": { "type": "object", "properties": { "id": {"type":"string"}, "name": {"type":"string"}, "email": {"type":"string"} }, "required": ["id","name","email"] } } }`。

### 6 Stateful Tools

- 非规范性设计指引：协议无「state handle」概念；从线路看 handle 只是 tool 结果中的普通字符串、及后续 tool 调用的普通参数。MCP 无协议级 session，server 不能依赖隐式按连接状态关联调用。需跨调用维持状态的 server（购物车/浏览器上下文/DB 事务）应：从创建 tool 返回显式 handle，并在后续调用中将该 handle 作参数接受。模型负责把 `basket_id` 向前传递；server 按 key 存储并在每次调用查找。
- 设计 handle 时考虑：① **Authorization**：handle 是名字而非能力，每次调用 server 应据 handle 校验调用者授权；未认证 server 中 handle 即 bearer token，应以足够熵生成（如 UUIDv4）并设有限寿命。② **Opacity**：编码内部结构的 handle 易被解析/猜测，opaque 标识符不会。③ **Lifetime**：handle 存活超过单连接，server 保留策略应写在创建 tool 描述中（如「baskets 闲置 24h 过期」）。④ **Expiry errors**：对过期/未知 handle 的调用应返回 tool 执行错误说明，使模型可重建恢复。

### 7 Error Handling

- Tool 用两种错误报告机制：
  - **Protocol Errors**（请求结构问题，模型难自修）：标准 JSON-RPC 错误——Unknown tool、Malformed requests（不满足 `CallToolRequest` schema）、Server errors。

```json
{ "jsonrpc": "2.0", "id": 3, "error": { "code": -32602, "message": "Unknown tool: invalid_tool_name" } }
```

  - **Tool Execution Errors**（含可行动反馈，模型可自修正重试）：在 tool 结果中以 `isError: true` 报告——API failures、输入校验错误、业务逻辑错误。

```json
{ "jsonrpc": "2.0", "id": 4, "result": { "resultType": "complete", "content": [ { "type": "text", "text": "Invalid departure date: must be in the future." } ], "isError": true } }
```

- Client **MAY** 向模型提供 protocol errors（难恢复）；**SHOULD** 提供 tool execution errors 以启用自修正。

### 8 Security Considerations

- **Servers MUST**：校验所有 tool 输入；实现适当访问控制；对 tool 调用限流；净化 tool 输出；对敏感操作请求用户确认。
- **Clients SHOULD**：调用前向用户展示 tool 输入（防恶意/意外数据外泄）；将结果传 LLM 前校验；按 `$ref` 解析要求校验 input/output schema；实现 tool 调用超时；记录 tool 使用以供审计。

---

## 27 Caching

> [!note] 与通知互补
> MCP 支持对部分结果缓存，减少不必要的重新获取。Caching 与 change notifications 互补，两者可共存。

### 1 Cacheable Results

- Server **MUST** 对以下返回 `resultType: "complete"` 的结果附缓存提示：`server/discover`、`tools/list`、`prompts/list`、`resources/list`、`resources/templates/list`、`resources/read`。
- `resultType: "input_required"` 的临时结果**不可缓存**，不携带缓存提示。

### 2 Cache Key

- 缓存响应由「请求方法 + 影响结果的请求参数」（如 `resources/read` 的 `uri`、分页请求的 `cursor`）标识。Client **MUST NOT** 对方法或参数不同的请求提供缓存响应。
- 经 **Multi Round-Trip Requests** 机制重试（携带 `inputResponses`/`requestState`）产生的响应 **MUST NOT** 被缓存（依赖不在缓存键内的输入）。

### 3 Cacheable Model

- MCP 用两个字段提供缓存提示：

#### 3.1 Time-to-Live (TTL) Field

- `ttlMs`：server 提示结果新鲜时长（毫秒），语义类比 HTTP `Cache-Control: max-age`。Server **MUST** 提供 `ttlMs >= 0`。

##### 3.1.1 Freshness Calculation

- `ttlMs == 0`：响应**应**立即视为过期，client **MAY** 每次需要都重新获取。
- `ttlMs > 0`：client **SHOULD** 在收到后该毫秒数内视为新鲜。
- `ttlMs` 缺失：client **SHOULD** 默认 0（立即过期），依赖自身启发式或通知（仅旧版 server 发生）。
- `ttlMs` 为负：client **SHOULD** 忽略并视为 0。
- 新鲜条件：`now < t_received + ttlMs`。TTL 是新鲜度提示而非保证。
- Client **SHOULD NOT** 把 TTL 当轮询间隔触发后台自动重取（若选择轮询 **MUST** 加 jitter 与 backoff）。Client **MAY** 在 TTL 过期前因相信数据已变而重取；重取出错时 **MAY** 提供过期响应。

#### 3.2 Cache Scope Field

- `cacheScope`：`"public"` / `"private"`，类比 HTTP `Cache-Control: public/private`。

##### 3.2.1 Choosing a Cache Scope

| 值 | 含义 |
|---|---|
| `"public"` | 不含用户特定数据；任何 client、共享网关或缓存代理 **MAY** 存储并服务于任何用户 |
| `"private"` | 含不宜跨调用者共享的私有数据；缓存 **MAY** 在同授权上下文复用；**MUST NOT** 跨授权上下文共享（不同 access token 需不同缓存） |

### 4 Interaction with Notifications

- TTL 与 server-push 通知互补：缓存仍新鲜时收到相关通知，该通知立即使缓存过期（立即视为 stale）。
- `"public"` 适用于对所有用户相同的 tools/prompts/resource templates 列表；`"private"` 适用于依赖认证用户的 `resources/read` 结果或按用户过滤的列表。
- Server **MAY** 提供 `ttlMs` 但不广告 `listChanged: true`（完全依赖 TTL 新鲜度）；**MAY** 同时广告 `listChanged: true` 并提供 `ttlMs`（通知作即时失效信号）。

### 5 Interaction with Pagination

- 列表结果**分页**时，每页是独立可缓存响应（类比 HTTP 分页资源）。
- Server **MUST** 对同一 list 请求的所有页应用相同的 `cacheScope`。每页带自己的 `ttlMs`，新鲜时钟自该页收到时起算。Server **MAY** 不同页返回不同 `ttlMs`。某页过期时 client **SHOULD** 用其 `cursor` 重取该页。
- 无跨页一致性保证；需一致快照的 client **SHOULD** 从开头（无 cursor）重取；cursor 失效时 **SHOULD** 丢弃所有缓存页并从开头重取。

### 6 Security Considerations

- `cacheScope: "public"` 表示响应不含用户特定数据、可跨调用者共享，即使来自认证端点。Server 实现者 **MUST** 使 `cacheScope` 正确反映原语预期可见性；**MUST** 应用适当的逐原语访问控制，**MUST NOT** 仅靠 `cacheScope` 防越权访问。

---

## 28 Completion

> [!abstract] 全文主线
> Server 为 prompts / resource templates 的参数提供自动补全建议（交互体验类似 IDE 补全）。本页请求示例省略 `_meta`（每个请求 **MUST** 含所需字段）。

### 1 User Interaction Model

- 设计为支持类似 IDE 代码补全的交互体验；协议不强制特定交互模型。

### 2 Capabilities

- 支持补全的 server **MUST** 声明 `completions` 能力：`{ "capabilities": { "completions": {} } }`。

### 3 Protocol Messages

#### 3.1 Requesting Completions

- client 发 `completion/complete` 指定补全目标（ref 类型）：

```json
{ "jsonrpc": "2.0", "id": 1, "method": "completion/complete", "params": { "ref": { "type": "ref/prompt", "name": "code_review" }, "argument": { "name": "language", "value": "py" } } }
```

#### 3.2 Reference Types

| Type | Description | Example |
|---|---|---|
| `ref/prompt` | 按 name 引用 prompt | `{"type":"ref/prompt","name":"code_review"}` |
| `ref/resource` | 引用资源 URI 或 URI 模板 | `{"type":"ref/resource","uri":"file:///{path}"}` |

- 多参数时 client **should** 在 `context.arguments` 含先前补全以提供给后续请求上下文。

#### 3.3 Completion Results

- Server 返回按相关性排序的补全值数组：每响应**最多 100 项**；可选 `total` 总数；`hasMore` 布尔表示是否有更多。

### 4 Message Flow

| | Server | Client | 说明 |
|---|---|---|---|
| User types argument | `completion/complete` | Completion suggestions | — |
| User continues typing | `completion/complete` | Refined suggestions | — |

### 5 Data Types

#### 5.1 CompleteRequest

- `ref`：`PromptReference` 或 `ResourceTemplateReference`（resource 时 `uri` 为 URI 或 URI 模板）。`argument`：`{ name, value }`。`context`：`{ arguments: 已解析参数映射 }`。

#### 5.2 CompleteResult

- `completion`：`{ values: string[] (max 100), total?: number, hasMore?: boolean }`。

### 6 Error Handling

| 失败 | 错误码 |
|---|---|
| Method not found（能力不支持） | `-32601` |
| Invalid prompt name | `-32602` |
| Missing required arguments | `-32602` |
| Internal errors | `-32603` |

### 7 Implementation Considerations

- Server **SHOULD**：按相关性排序、适当模糊匹配、限流、校验所有输入。
- Client **SHOULD**：防抖快速请求、适当缓存、优雅处理缺失/部分结果。

### 8 Security

- 实现 **MUST**：校验所有补全输入、适当限流、控制敏感建议访问、防基于补全的信息泄露。

---

## 29 Logging

> [!warning] 已弃用（SEP-2577）
> 自 2026-07-28 弃用，至少保留 12 个月。新实现 **SHOULD NOT** 采用；应迁移为 stdio 输出到 stderr，或采用 **OpenTelemetry** 做结构化可观测性。

### 1 User Interaction Model

- 协议不强制特定交互模型。

### 2 Capabilities

- 发日志通知的 server **MUST** 声明 `logging` 能力：`{ "capabilities": { "logging": {} } }`。

### 3 Log Levels

- 遵循 RFC 5424 syslog 严重级别：`debug` / `info` / `notice` / `warning` / `error` / `critical` / `alert` / `emergency`。

### 4 Requesting Log Messages

#### 4.1 Per-request log level

- 在请求 `_meta` 含 `io.modelcontextprotocol/logLevel` 以接收特定请求日志。Server **MUST NOT** 对不含此字段的请求发 `notifications/message`。该字段存在时，server **MAY** 在响应流上最终响应前发该级别及以上通知；`notifications/message` 是请求作用域的——server **MUST NOT** 在 `subscriptions/listen` 流或其他流投递（取代原 `logging/setLevel` RPC）。

### 5 Protocol Messages

#### 5.1 Log Message Notifications

```json
{ "jsonrpc": "2.0", "method": "notifications/message", "params": { "level": "error", "logger": "database", "data": { "error": "Connection failed", "details": { "host": "localhost", "port": 5432 } } } }
```

### 6 Error Handling

- 不识别的 `logLevel`：`-32602`；内部错误：`-32603`。

### 7 Implementation Considerations

- Server **SHOULD**：限流、在 `data` 含上下文、用一致 logger 名、去除敏感信息。
- Client **MAY**：UI 展示、过滤/搜索、视觉显示严重度、持久化日志。

### 8 Security

- 日志 **MUST NOT** 含：凭证/密钥、个人身份信息（PII）、可助攻击的内部系统细节。

---

## 30 Pagination

> [!note] 游标分页
> MCP 用 **opaque cursor** 而非编号页码分页，避免一次性返回大结果集。本页请求示例省略 `_meta`（每个请求 **MUST** 含所需字段）。

### 1 Pagination Model

- 基于不透明游标（opaque cursor）；页大小由 server 决定，client **MUST NOT** 假设固定页大小。

### 2 Response Format

- server 响应含当前页结果 + 可选 `nextCursor`（存在表示有更多）。

```json
{ "jsonrpc": "2.0", "id": "123", "result": { "resultType": "complete", "resources": [...], "nextCursor": "eyJwYWdlIjogM30=", "ttlMs": 300000, "cacheScope": "public" } }
```

### 3 Request Format

- 收到 `cursor` 后，client 带该 cursor 继续分页：

```json
{ "jsonrpc": "2.0", "id": "124", "method": "resources/list", "params": { "cursor": "eyJwYWdlIjogMn0=" } }
```

### 4 Pagination Flow

| | Server | Client | 说明 |
|---|---|---|---|
| List Request (no cursor) | Page of results + nextCursor | — | — |
| List Request (with cursor) | Page of results + nextCursor | — | loop |

### 5 Operations Supporting Pagination

- `resources/list`、`resources/templates/list`、`prompts/list`、`tools/list`。

### 6 Implementation Guidelines

- Server **SHOULD**：提供稳定 cursor、优雅处理无效 cursor、把缺失 `nextCursor` 视为结束。
- Client **SHOULD**：同时支持分页与非分页流、不假设 cursor 格式、不解析/修改 cursor。

### 7 Error Handling

- 无效 cursor **SHOULD** 返回 `-32602`（Invalid params）。
- Client **MUST** 将 cursor 视为不透明令牌：不解析/修改；**MUST NOT** 基于 cursor 值做判定（空字符串是合法 cursor，**MUST NOT** 视为结束）。

---

## 31 Schema Reference

> [!abstract] 全文主线
> 本页列出协议所有 TypeScript 类型定义（JSON-RPC 基础类型、公共类型、错误、内容块、各原语请求/结果、能力协商对象）。保留关键字段说明与规范性约束。

### 1 JSON-RPC 基础类型

```typescript
type JSONRPCMessage = JSONRPCRequest | JSONRPCNotification | JSONRPCResponse;
interface JSONRPCRequest { method: string; params?: { [key: string]: any }; jsonrpc: "2.0"; id: RequestId; }
interface JSONRPCNotification { method: string; params?: { [key: string]: any }; jsonrpc: "2.0"; }
interface JSONRPCResponse = JSONRPCResultResponse | JSONRPCErrorResponse;
interface JSONRPCResultResponse { jsonrpc: "2.0"; id: RequestId; result: Result; }
interface JSONRPCErrorResponse { jsonrpc: "2.0"; id?: RequestId; error: Error; }
```

### 2 公共类型（Common Types）

- `Annotations`：`audience?: Role[]`、`priority?: number`(0–1)、`lastModified?: string`(ISO 8601)。
- `Cursor: string`：分页不透明令牌。
- `EmptyResult: Result`：成功但无数据。
- `Icon`：`src`(URI/data URI)、`mimeType?`、`sizes?`(WxH 或 `any`)、`theme?: "light"|"dark"`。消费方 **SHOULD** 确保图标 URL 来自同域或受信域；消费 SVG **SHOULD** 防可执行 JS。
- `JSONValue = string | number | boolean | null | JSONObject | JSONArray`。
- `LoggingLevel`：`debug|info|notice|warning|error|critical|alert|emergency`（RFC 5424，已弃用）。
- `MetaObject: Record<string, unknown>`：表示 `_meta` 内容。特定 key 名被 MCP 保留；实现 **MUST NOT** 对这些 key 的值做假设。合法 key 两段：Prefix（**SHOULD** 用反向 DNS，如 `com.example/`；第二段为 `modelcontextprotocol`/`mcp` 的保留给 MCP）+ Name（非空时首尾须字母数字，内部可含 `-`/`_`/`.`）。
- `NotificationMetaObject`：扩展 `MetaObject`，加 `io.modelcontextprotocol/subscriptionId?`（server **MUST** 在每 `subscriptions/listen` 流通知上带此键）。
- `PaginatedRequestParams`：`_meta: RequestMetaObject`、`cursor?: string`。
- `ProgressToken = string | number`。
- `RequestId = string | number`。
- `RequestMetaObject`：扩展 `MetaObject`，加 `progressToken?`、`io.modelcontextprotocol/protocolVersion`(**Required**)、`clientInfo?`、`clientCapabilities`(**Required**)、`logLevel?`。
  - `protocolVersion`：HTTP 传输下 **MUST** 匹配 `MCP-Protocol-Version` 头，否则 server **MUST** 返回 400；不支持则 **MUST** 返回 `UnsupportedProtocolVersionError`。
  - `clientInfo`：自报、未验证，server **SHOULD NOT** 据其改行为或做安全决策。
  - `clientCapabilities`：逐请求声明（非初始化时一次）；空对象=无可选能力；server **MUST NOT** 从先前请求推断能力。
  - `logLevel`：缺省时 server **MUST NOT** 发 `notifications/message`（取代 `logging/setLevel`）。
- `RequestParams`：`{ _meta: RequestMetaObject }`。
- `Result`：`_meta?: ResultMetaObject`、`resultType: string`(**Required**)、`[key:string]: unknown`。实现此版本 server **MUST** 含 `resultType`；旧版缺省时 client **MUST** 视为 `"complete"`。
- `ResultMetaObject`：扩展 `MetaObject`，加 `io.modelcontextprotocol/serverInfo?`（自报、未验证）。
- `ResultType = "complete" | "input_required" | string`。`complete`=成功含最终结果；`input_required`=需额外输入（含 `InputRequiredResult`）。
- `Role = "user" | "assistant"`。

### 3 错误类型（Errors）

```typescript
interface Error { code: number; message: string; data?: unknown; }  // message SHOULD 限一句
```

| 错误 | code | 说明 |
|---|---|---|
| `ParseError` | `-32700` | 收到无效 JSON |
| `InvalidRequestError` | `-32600` | 非合法请求对象（缺 `jsonrpc`/`method` 或类型错） |
| `MethodNotFoundError` | `-32601` | 方法不存在/不可用（含能力未广告如未声明 `prompts` 却调 `prompts/list`）；需客户端能力未声明走 `-32021` |
| `InvalidParamsError` | `-32602` | 参数无效/畸形（Tools 未知 tool/参数错、Prompts 未知名/缺参、分页无效 cursor、Logging 无效级别、Elicitation 模式未声明、Sampling 缺 tool 结果或结果混其他内容） |
| `InternalError` | `-32603` | 接收方内部意外错误 |
| `HEADER_MISMATCH` | `-32020` | HTTP 头与 body 值不匹配/缺/畸形；HTTP **MUST** 返回 400 |
| `MISSING_REQUIRED_CLIENT_CAPABILITY` | `-32021` | 需客户端未声明能力；HTTP **MUST** 返回 400，`data: { requiredCapabilities }` |
| `UNSUPPORTED_PROTOCOL_VERSION` | `-32022` | 请求的协议版本不支持；HTTP **MUST** 返回 400，`data: { supported, requested }` |

> [!warning] 错误码重排
> 2026-07-28 重编号：`-32020` HeaderMismatch、`-32021` MissingRequiredClientCapability、`-32022` UnsupportedProtocolVersion；资源未找到由 `-32002`→`-32602`。server-error 分区 `-32000`–`-32019` 旧版遗留，`-32020`–`-32099` 为 MCP 保留。

### 4 内容块（Content）

- `ContentBlock = TextContent | ImageContent | AudioContent | ResourceLink | EmbeddedResource`。
- `TextContent`：`type:"text"`、`text`、`annotations?`、`_meta?`。
- `ImageContent`：`type:"image"`、`data`(base64)、`mimeType`、`annotations?`。
- `AudioContent`：`type:"audio"`、`data`(base64)、`mimeType`、`annotations?`。
- `ResourceLink`：`type:"resource_link"`、`uri`、`name`、`title?`、`description?`、`mimeType?`、`icons?`、`annotations?`、`size?`。Tool 返回的 resource link **不保证** 出现在 `resources/list`。渲染图标 **MUST** 至少支持 `image/png`/`image/jpeg`/`image/svg+xml`(需安全预防)/`image/webp`。
- `EmbeddedResource`：`type:"resource"`、`resource: TextResourceContents | BlobResourceContents`、`annotations?`。
- `TextResourceContents`：`uri`、`mimeType?`、`text`（仅文本可设）。
- `BlobResourceContents`：`uri`、`mimeType?`、`blob`(base64 二进制)。

### 5 completion/complete

- `CompleteRequest` / `CompleteRequestParams { _meta, ref, argument:{name,value}, context? }` / `CompleteResultResponse` / `CompleteResult { resultType, completion:{values[],total?,hasMore?} }` / `PromptReference { type:"ref/prompt", name, title? }` / `ResourceTemplateReference { type:"ref/resource", uri }`。

### 6 elicitation/create

- `ElicitRequest { method:"elicitation/create", params: ElicitRequestParams }`；`ElicitRequestParams = ElicitRequestFormParams | ElicitRequestURLParams`。
  - `ElicitRequestFormParams`：`mode?:"form"`、`message`、`requestedSchema`（受限 JSON Schema 子集：**仅顶层属性、无嵌套**）。
  - `ElicitRequestURLParams`：`mode:"url"`、`message`、`url`。
- `ElicitResult { action:"accept"|"decline"|"cancel", content? }`：`accept`+form 时 `content` 含匹配 schema 的提交数据；带外（URL）模式省略 `content`。
- 受限基元 schema：`StringSchema`(format: uri/email/date/date-time)、`NumberSchema`(number|integer, min/max)、`BooleanSchema`、`EnumSchema`(Single/Multi Select，Titled/Untitled/`enumNames` 遗留)。`PrimitiveSchemaDefinition` 仅允许基元无嵌套。

### 7 通知类型

- `notifications/cancelled` (`CancelledNotification`)：client 取消先前请求；stdio 上 server 也用它终止 `subscriptions/listen` 流（引用该 listen 请求 ID），**MUST NOT** 用于取消其他请求。`requestId` **MUST** 对应 client 先前发出的请求。
- `notifications/message`（已弃用）：`LoggingMessageNotification`（`level`、`logger?`、`data`）。
- `notifications/progress` (`ProgressNotification`)：`progressToken`、`progress`(应递增)、`total?`、`message?`。
- `notifications/prompts/list_changed`、`notifications/tools/list_changed`：仅 `subscriptions/listen` 流、`promptsListChanged`/`toolsListChanged` 过滤下投递。
- `notifications/resources/list_changed`：仅 `resourcesListChanged` 过滤下投递。
- `notifications/resources/updated`：`ResourceUpdatedNotification { uri }`，仅 `resourceSubscriptions` 订阅的资源变化。
- `notifications/subscriptions/acknowledged` (`SubscriptionsAcknowledgedNotification`)：server **MUST** 为订阅发送的首条带 `subscriptionId` 的消息；确认前 **MUST NOT** 在订阅上发任何通知。

### 8 Multi Round-Trip

- `InputRequests: any`：server 发起、client 须满足的请求映射（键 server 分配，值为请求对象）。
- `InputRequiredResult { _meta?, resultType, inputRequests?, requestState? }`：**至少** `inputRequests` 或 `requestState` 之一 **MUST** 存在。
- `InputResponses: any`：client 对 server 请求的响应映射（键对应 `InputRequests`）。

### 9 prompts/get 与 prompts/list

- `GetPromptRequest` / `GetPromptRequestParams { _meta, name, arguments?, inputResponses?, requestState? }` / `GetPromptResultResponse { result: InputRequiredResult | GetPromptResult }` / `GetPromptResult { resultType, description?, messages: PromptMessage[] }`。
- `PromptMessage { role: Role, content: ContentBlock }`（类似 SamplingMessage 但支持嵌入资源）。
- `ListPromptsRequest`(`PaginatedRequestParams`) / `ListPromptsResult { resultType, nextCursor?, ttlMs, cacheScope, prompts: Prompt[] }` / `Prompt { icons?, name, title?, description?, arguments?: PromptArgument[] }` / `PromptArgument { name, title?, description?, required? }`。

### 10 resources/list、resources/read、resources/templates/list

- `ListResourcesRequest` / `ListResourcesResult { resultType, nextCursor?, ttlMs, cacheScope, resources: Resource[] }` / `Resource { icons?, name, title?, uri, description?, mimeType?, annotations?, size? }`。
- `ReadResourceRequest` / `ReadResourceRequestParams { _meta, uri, inputResponses?, requestState? }` / `ReadResourceResultResponse { result: InputRequiredResult | ReadResourceResult }` / `ReadResourceResult { resultType, ttlMs, cacheScope, contents: (TextResourceContents|BlobResourceContents)[] }`。
- `ListResourceTemplatesRequest` / `ListResourceTemplatesResult { resourceTemplates: ResourceTemplate[] }` / `ResourceTemplate { uriTemplate (RFC 6570), name, title?, description?, mimeType?, annotations? }`。

### 11 roots/list 与 sampling/createMessage（均已弃用 SEP-2577）

- `ListRootsRequest`(server→client) / `ListRootsResult { roots: Root[] }` / `Root { uri (当前 MUST 为 `file://`), name? }`。
- `CreateMessageRequest` / `CreateMessageRequestParams { messages, modelPreferences?, systemPrompt?, includeContext?("none"|"thisServer"|"allServers", 后两者弃用 SEP-2596), temperature?, maxTokens(Required), stopSequences?, metadata?, tools?, toolChoice? }` / `CreateMessageResult { model, stopReason?, role, content }`。
- `ModelPreferences { hints?, costPriority?, speedPriority?, intelligencePriority? }`（皆 advisory，client **MAY** 忽略；多 hint 时 **MUST** 按序评估）。`ModelHint { name? }`（作 model name 子串）。
- `SamplingMessage { role, content: SamplingMessageContentBlock }`；`SamplingMessageContentBlock = TextContent|ImageContent|AudioContent|ToolUseContent|ToolResultContent`。`ToolUseContent { type:"tool_use", id, name, input }`；`ToolResultContent { type:"tool_result", toolUseId, content, structuredContent?, isError? }`（含 `tool_use` 的 assistant 消息 **MUST** 后跟完全由 `ToolResultContent` 组成的 user 消息）。`ToolChoice { mode?: "none"|"required"|"auto" }`。

### 12 server/discover 与能力协商

- `DiscoverRequest` / `DiscoverResultResponse` / `DiscoverResult { resultType, supportedVersions: string[], capabilities: ServerCapabilities, instructions?, ttlMs, cacheScope }`。Server **MUST** 实现 `server/discover`；client **MAY** 调用（也可经逐请求 `_meta` 内联协商版本）。`instructions` 用于改善 LLM 对 server 的理解，不应重复 tool 描述。
- `ClientCapabilities { experimental?, roots?, sampling?, elicitation?, extensions? }`（非封闭集）：`roots?{}`、`sampling?{context?,tools?}`、`elicitation?{form?,url?}`、`extensions?{ [id]: settings }`（键 **MUST** 遵循 `_meta` key 命名规则带前缀）。
- `ServerCapabilities { experimental?, logging?, completions?, prompts?:{listChanged?}, resources?:{subscribe?,listChanged?}, tools?:{listChanged?}, extensions? }`（非封闭集）。
- `Implementation { icons?, name, title?, version, description?, websiteUrl? }`（name/version 必填，其余可选；自报未验证）。

### 13 subscriptions/listen

- `SubscriptionsListenRequest` / `SubscriptionsListenRequestParams { _meta, notifications: SubscriptionFilter }`。取代原 HTTP GET 端点，确保 HTTP/STDIO 一致行为。server **MUST NOT** 发 client 未显式请求的 notification 类型。
- `SubscriptionFilter { toolsListChanged?, promptsListChanged?, resourcesListChanged?, resourceSubscriptions?: string[] }`（每项 opt-in；`resourceSubscriptions` 取代原 `resources/subscribe` RPC）。
- `SubscriptionsListenResultResponse` / `SubscriptionsListenResult { resultType, _meta: SubscriptionsListenResultMetaObject }`（仅 server 优雅拆除订阅时发；`resultType` **MUST** 存在）。
- `SubscriptionsListenResultMetaObject`：`io.modelcontextprotocol/serverInfo?`、`io.modelcontextprotocol/subscriptionId: RequestId`（**MUST** 标识所关流的 ID）。

### 14 tools/call 与 tools/list

- `CallToolRequest` / `CallToolRequestParams { _meta, name, arguments?, inputResponses?, requestState? }` / `CallToolResultResponse { result: InputRequiredResult | CallToolResult }` / `CallToolResult { resultType, content: ContentBlock[], structuredContent?, isError? }`。
  - 工具错误 **SHOULD** 在结果对象内以 `isError:true` 报告（非 MCP 协议级错误），否则 LLM 无法见错自修正；找不到 tool/不支持调用等异常条件才报 MCP 错误。
- `ListToolsRequest`(`PaginatedRequestParams`) / `ListToolsResult { resultType, nextCursor?, ttlMs, cacheScope, tools: Tool[] }`。
- `Tool { icons?, name, title?, description?, inputSchema:{ $schema?, type:"object", ... }, outputSchema?, annotations?: ToolAnnotations, _meta? }`：`inputSchema` 根 **MUST** `type:"object"`，可用 2020-12 全部关键字（含 `oneOf/anyOf/$ref` 等）及 `x-mcp-header`；默认 2020-12。属性 `title` 优先级：`title` > `annotations.title` > `name`。
- `ToolAnnotations { title?, readOnlyHint?, destructiveHint?, idempotentHint?, openWorldHint? }`：**全部为 hints，不保证描述真实行为**；client **MUST NOT** 据不可信 server 的 annotations 做工具使用决策。默认：readOnly=false、destructive=true(仅 readOnly==false 时有意义)、idempotent=false、openWorld=true。

---

## 复习检查清单

- [ ] 1. 2026-07-28 版 MCP 是**无状态**协议：`initialize`/`notifications/initialized` 握手、`Mcp-Session-Id`、`Last-Event-ID` 重连、SSE 流均已移除，改由逐请求 `_meta` 携带版本/身份/能力。
- [ ] 2. 识别版本与能力不再靠握手，而是 `server/discover`（server **MUST** 实现）或逐请求 `_meta` 内联协商。
- [ ] 3. `_meta` 保留键：`io.modelcontextprotocol/protocolVersion`(请求必填)、`clientInfo`、`clientCapabilities`(请求必填)、`serverInfo`、`subscriptionId`、`logLevel`、`progressToken`；另支持 OTel `traceparent`/`tracestate`/`baggage`。
- [ ] 4. 每个结果**必须**含 `resultType`：`"complete"` / `"input_required"`；缺省（旧版）按 `"complete"` 处理。
- [ ] 5. 服务端发起请求改用 **MRTR**：`InputRequiredResult`(`inputRequests`/`requestState`)+ 客户端 `inputResponses` 重试；取代原 `roots/list`/`sampling/createMessage`/`elicitation/create` 的 server→client 推送。
- [ ] 6. JSON-RPC 2.0 三类消息：Request(有 `id`)、Response(`result` 或 `error`)、Notification(无 `id`、无响应)；错误码 `-32700`/`-32600`~`-32603` 标准，`-32020` HeaderMismatch/`-32021` MissingRequiredClientCapability/`-32022` UnsupportedProtocolVersion 为 MCP 保留。
- [ ] 7. 传输层两种：**stdio**（换行分隔 JSON over 子进程 stdin/stdout，stderr 日志，SIGTERM→SIGKILL）与 **Streamable HTTP**（单 POST 端点，`Accept: application/json, text/event-stream`，请求作用域 SSE，`MCP-Protocol-Version` 头）。
- [ ] 8. Streamable HTTP 自定义头：`Mcp-Method`/`Mcp-Name`/`Mcp-Param-{Name}` + `x-mcp-header`；`x-mcp-header` 违规则 HTTP client **MUST** 拒绝该 tool（排除出 `tools/list`）。
- [ ] 9. 订阅取代 GET 流 + `resources/subscribe`：`subscriptions/listen`(过滤 `toolsListChanged`/`promptsListChanged`/`resourcesListChanged`/`resourceSubscriptions`)→`notifications/subscriptions/acknowledged`→后续通知；server 发通知前**必须**先 ack。
- [ ] 10. 取消：`notifications/cancelled`（stdio 上 server 也用它终止 listen 流，**MUST NOT** 取消其他请求）。
- [ ] 11. 进度：`notifications/progress` 配 `progressToken`；中断恢复用 `completion/complete`/`logging` 不适用此处。
- [ ] 12. 授权：OAuth 2.1（draft-ietf-oauth-v2-1-13）+ PKCE S256；优先 CIMD，DCR 弃用；受保护资源元数据、canonical server URI、`resource` 参数、token audience 绑定；**禁止 token passthrough**；`insufficient_scope`→403 step-up。
- [ ] 13. 发现授权服务器：RFC 9728 元数据发现 + RFC 7591 DCR（弃用）、RFC 8707 资源参数、RFC 9207 `iss` 防 mix-up。
- [ ] 14. 安全信任原则：用户同意、数据最小化、工具安全（人在环可拒绝）；`ToolAnnotations` 仅为 hints，不可信 server 的 annotations **MUST NOT** 驱动决策。
- [ ] 15. 服务端三类原语控制层级：Prompts=用户控制、Resources=应用控制、Tools=模型控制。
- [ ] 16. **Prompts**：`prompts/list`(分页+缓存)、`prompts/get`(可返回 `InputRequiredResult`)、`notifications/prompts/list_changed`；`Prompt` 含 `name`/`title`/`description`/`arguments`/`icons`；`PromptMessage` 支持 text/image/audio/resource_link/embedded。
- [ ] 17. **Resources**：`resources/list`/`resources/read`/`resources/templates/list`(RFC 6570 模板)、`notifications/resources/list_changed`、`notifications/resources/updated`(经 `resourceSubscriptions`)；支持 `annotations`(`audience`/`priority`/`lastModified`)、URI scheme `https://`/`file://`/`git://`；资源不存在→`-32602`，client **应**接受 `-32002` 兼容。
- [ ] 18. [[工具调用|Tools]]：`tools/list`(确定性顺序、分页+缓存)、`tools/call`(可 `input_required`)、`notifications/tools/list_changed`；`Tool` 含 `inputSchema`/`outputSchema`/`annotations`/`structuredContent`；`isError` 区分协议错误与工具执行错误。
- [ ] 19. 客户端原语（**已弃用 SEP-2577**）：Roots、Sampling、Logging；新实现 **SHOULD NOT** 采用，迁移为 tool 参数/资源 URI/直接对接 LLM API/OpenTelemetry。
- [ ] 20. **Elicitation** 两种模式：Form（受限扁平基元 JSON Schema）/ URL（敏感信息、不流经 MCP client）；响应 `accept`/`decline`/`cancel`；server **MUST NOT** 用 form 请求敏感信息。
- [ ] 21. **Caching**：`ttlMs`(≥0，0=立即过期) + `cacheScope`(`public`/`private`)；`input_required` 结果与 MRTR 重试结果不可缓存；`public` 可被跨授权共享，server **MUST NOT** 仅靠 scope 防越权。
- [ ] 22. **Completion**：`completion/complete` 补全 prompt/resource 参数；每响应最多 100 项；ref 类型 `ref/prompt`/`ref/resource`。
- [ ] 23. **Pagination**：不透明 cursor 分页；client **MUST** 视 cursor 为不透明（空串合法、不得当结束）；无效 cursor→`-32602`。
- [ ] 24. **Schema Reference**：JSON Schema 默认 dialect 2020-12，`$ref` 解析受限；错误类型 `HEADER_MISMATCH`/`-32021`/`-32022`；`Result` 必含 `resultType`；`MetaObject` 保留前缀（`io.modelcontextprotocol/` 等）不得假设其值。

---

## 相关笔记

- MCP Specification 2026-07-28（完整离线版）
- **JSON-RPC**
- **OAuth 2.1**
- **PKCE**
- **Streamable HTTP**
- **stdio 传输**
- **Multi Round-Trip Requests**
- **server/discover**
- **Subscriptions**
- [[工具调用|Tools]]
- **Resources**
- **Prompts**
- **Sampling**
- **Roots**
- **Elicitation**
- **Completion**
- **Caching**
- **Pagination**
- **OpenTelemetry**
- **RFC 2119**
- **RFC 5424**
- **RFC 6570**
- **RFC 8707**
- **RFC 9207**
- **RFC 9728**
- **JSON Schema 2020-12**
