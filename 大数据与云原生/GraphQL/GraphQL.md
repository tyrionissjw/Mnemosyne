---
title: "GraphQL"
source: "GraphQL.docx"
author: ""
tags:
  - 大数据与云原生/API
  - GraphQL/查询语言
  - GraphQL/Schema
  - Spring for GraphQL
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 29183
---

# GraphQL

> [!abstract] 全文主线
> 本文分两大块：**GraphQL 入门**（概念 → 规范主流程 → 查询与变更语法 → **Schema** 与类型系统 → 验证 → 执行 → 最佳实践 → HTTP 服务 → 分页 → 全局对象识别）与 **Spring for GraphQL**（Server Transports：HTTP / 文件上传 / 拦截器）。
> 一句话记住 GraphQL 与 REST 的根本差异：**REST 的语义是"资源 + URL"，GraphQL 的语义是"实体图 + 单个端点"**；客户端用一份查询字符串精确声明要哪些字段，服务端按 **Schema** 校验后交给 **resolver** 逐字段解析，最终组装出**与查询结构镜像一致**的 JSON。

> [!tip] 复习路线建议
> 1. 先背住「查询/变更/订阅 + 查询解析器/执行器/数据源」这三对概念（组件章）；
> 2. 再串主流程：`parse → validate → execute`（校验 → 变量强制 → 执行操作 → 执行选择集 → 执行字段）；
> 3. 语法层（字段/参数/别名/片段/变量/指令/内联片段）与类型层（对象/标量/枚举/列表非空/接口/联合/输入）**对照着记**——前者是客户端写法，后者是服务端声明，二者一一对应；
> 4. 执行层务必理解 **resolver 的 4 个入参** 与「**查询并发、变更串行**」这条铁律；
> 5. 工程层掌握 **Connections 分页模型** 与 **Node 全局对象识别**，这是生产级 GraphQL API 的两个事实标准。

## 目录概览

| 序号 | 主题 | 关键考点 |
|---|---|---|
| 1 | 定义 | 查询语言 + 服务端运行时；不绑定任何数据库 |
| 2 | 组件 | Query / Mutation / Subscription；查询解析器 / 执行器 / 数据源 |
| 3 | 使用场景 | 对比 REST 的 Overfetching / Underfetching |
| 4 | GraphQL 规范（含 4.5 执行阶段） | 查询语言 / 类型系统 / 执行模型 / 服务端定义；`__schema` / `__type` / `__typename`；Validating → Coercing → Executing |
| 5 | 实例 + 5.1 部署 | resolver 示例；Apollo Server / Spring Boot 两套端到端部署 |
| 6 | 查询和变更 | 字段、参数、别名、片段、变量、指令、变更串行、内联片段 |
| 7 | Schema 和类型 | 标量、枚举、列表与非空、接口、联合、输入类型 |
| 8 | 验证 | 片段回环、类型字段、对象必须展开 / 标量必须收尾 |
| 9 | 执行 | resolver(obj, args, context, info)、异步、标量强制、列表并发 |
| 10 | 最佳实践 | 单端点、GZIP、无版本、默认可空、Connections、DataLoader |
| 11 | 通过 HTTP 提供服务 | 单端点 `/graphql`、GET 的 `query`/`variables`/`operationName`、POST 的 `application/json` 与 `application/graphql` |
| 12 | 响应 | `data` + `errors` 并存的部分成功语义 |
| 13 | 授权 | 唯一真实来源 → 下沉业务层 |
| 14 | 分页 | 复数 → 切片 → 游标 + 边 → 连接 + pageInfo |
| 15 | 全局对象识别 | Node 接口 + node 根字段 + 字段稳定性 |
| 16 | Spring for GraphQL | `GraphQlHttpHandler`、`application/graphql-response+json`、`multipart-spring-graphql`、`WebGraphQlInterceptor` |

---

## 第一篇 GraphQL 入门

> [!abstract] 本篇主线
> 回答三个问题：**GraphQL 是什么**（定义 / 组件 / 为什么用它）→ **GraphQL 怎么跑**（规范四部分 + 主流程 + 自省 + 校验 + 执行阶段）→ **怎么写、怎么部署**（实例 + 部署 + 查询变更语法 + Schema 类型 + 执行细节 + 最佳实践）。

### 1 定义

> [!note] 核心考点：两句话定义
> 1. GraphQL 是一个**用于 API 的查询语言**，同时是一个**使用基于类型系统来执行查询的服务端运行时**（类型系统由**你的数据**定义）。
> 2. GraphQL **不与任何特定数据库或存储引擎绑定**，而是依靠你现有的代码和数据支撑。

| 维度 | 要点 |
|---|---|
| 本质 | 用于构建和查询 API 的**开发工具 + 语言** |
| 设计目标 | 作为更高效、灵活、可扩展的 **RESTful 架构替代方案** |
| 核心理念 | **客户端指定需要的数据，服务器只返回这些数据** |
| 直接收益 | 消除传统 REST 中的 **过度获取（Overfetching）** 与 **不足获取（Underfetching）** |

> [!warning] 易错点
> GraphQL **不是数据库**，也不是 ORM。它既不管存储也不管索引，只定义"能查什么"和"怎么解析"。把它当成"数据库查询语言"是最大的误解。

### 2 组件

#### 2.1 顶层三组件（面向使用者的视角）

| 组件 | 英文 | 作用 |
|---|---|---|
| 查询 | **Query** | 从服务器**获取**数据 |
| 变更 | **Mutation** | **修改**服务器上的数据 |
| 订阅 | **Subscription** | 客户端**实时**接收服务器上数据的更改通知 |

#### 2.2 底层三组件（面向实现的视角）

> [!note] 核心考点
> 底层实现 = **查询解析器（Query Parser） + 执行器（Executor） + 数据源（Data Sources）**。前两者通常属于 GraphQL 服务器本身，数据源则是外部后端系统。

**① 查询解析器（Query Parser）**

- 客户端请求到达时，负责**解析请求并验证其语法和结构的正确性**。
- 把**查询字符串**转换成可执行的**查询对象**，供后续执行。

**② 执行器（Executor）** —— GraphQL 的**核心组件**

- 通过**遍历查询对象的字段**，根据字段定义与**关联关系**，从相应数据源取数。
- 负责**字段解析、数据转换**，并把最终结果**组装成一个响应对象**返回。

**③ 数据源（Data Sources）**

- 实际存储和提供数据的地方：可以是**数据库、API、文件系统**或其他存储方式。
- 按执行器的请求提供数据并回传。

> [!tip] 可插拔性
> 不同语言/框架有不同的库来实现这三者，常见高级能力：**缓存、批处理、错误处理**。
> 例如 N+1 查询问题在 JS 生态里通常靠 **DataLoader** 做批处理解决（见「最佳实践 · 服务器端的批处理与缓存」）。

### 3 使用场景

#### 3.1 相对 RESTful 的四点优势

| 优势 | 具体说明 |
|---|---|
| **灵活性** | 客户端精确指定需要的字段，避免过多或不足的数据传输；前端更好控制数据流，减少不必要的网络请求 |
| **单一请求** | 一个请求可同时获取**多个数据源**的数据 → 减少网络请求数量，提高性能 |
| **类型系统** | 用类型系统定义 API 的能力和数据结构 → 开发者更易理解，**编译时即可捕获错误** |
| **自我描述性** | 客户端可通过 **introspection（自省）** 查询了解 API 功能与结构 → 简化文档编写与维护 |

#### 3.2 REST API 的问题与应对

> [!warning] 易错点：REST 的五个典型痛点（要能背出来）
> 1. **语义混淆**：`POST / PUT / DELETE` 傻傻分不清楚，有时界限模糊；
> 2. **路由过长**：操作资源时路由会很长，如 `/work-items/:id/comments/:cid/like`；
> 3. **Overfetching**：返回数据冗余；
> 4. **Underfetching**：返回数据缺少需要的字段；
> 5. **多平台兼容**：一套接口如何同时服务 Web / iOS / Android。

REST 下前端拿到"不是期望格式"的数据时，只有三条路：

1. **和后端沟通，改接口**（更改数据源）；
2. **自己做适配工作**（处理数据源）；
3. **后端专门为移动端另开一套接口**。

#### 3.3 GraphQL 的优势到底在哪

- 组织内不同客户端应用可以**只查询各自所需的数据**，这超越了其它 REST 方法，并带来**实际的应用性能提高**。
- 对比：传统 REST 端点成功响应**返回 35 个字段**，客户端就**照单全收 35 个字段**——哪怕只用其中 3 个。

> [!question] 自测
> 为什么 GraphQL 能"避免破坏性变更从而不需要版本号"？（提示：结合「只返回显式请求的数据」思考，答案见最佳实践 · 版本控制）

### 4 GraphQL 规范

#### 4.1 简介

> [!note] 规范四大部分（主体 6 大部分中，除去已讲的类型系统与语言，剩下的就是主流程）
> ① **查询语言（Query Language）** ② **类型系统（Type System）** ③ **执行模型（Execution Model）** ④ **服务端定义（Schema Definition）**

| 部分 | 定义 | 实现原理 |
|---|---|---|
| **查询语言** | 灵活、可组合的语法，描述客户端的数据需求；支持**别名、变量、指令**扩展 | 解析器把查询字符串转成内部的**查询对象**，通常是 **AST（Abstract Syntax Tree）**；并验证语法与结构，确保正确性、合法性 |
| **类型系统** | 描述 API 的数据结构与能力：对象、枚举、接口、联合类型及它们的关系；定义每个类型的**字段、参数、返回类型和其他元数据** | 服务器按类型系统定义**创建并维护类型的结构与关联**；可用内置类型系统或自定义类型定义 |
| **执行模型** | 规定查询的执行顺序、字段解析、数据获取过程；支持**深度遍历、数据缓存、错误处理** | 执行器按查询结构与定义遍历字段，按定义与关联从数据源取数；处理解析、转换、结果组装 |
| **服务端定义（Schema）** | API 的**入口点**：描述根 Query 类型、Mutation 类型、Subscription 类型；还定义支持的**操作、指令、自定义标量** | 服务器据以创建并维护 API 入口点，并**解析和验证**服务端定义，确保与实际的查询和类型系统相匹配 |

> [!info] 规范与实现的关系
> 实现 GraphQL 时，服务器必须按规范完成四件事：**解析查询 → 验证类型系统 → 执行查询 → 返回结果**。
> GraphQL 服务器框架提供工具/库来支撑，使开发者不必从零写解析器与执行器。

#### 4.2 流程总览

> [!note] 主流程（三步，务必能默画）
> 1. **客户端**书写查询语句 → 发送前转换为**标准请求体**；
> 2. 请求体（POST）应包含三个字段，表达客户端的三项诉求：**调用哪个方法、传递什么参数、返回哪些字段**；
> 3. **服务端**用事先定义好的 **服务端 Schema** 接收请求参数 → **校验参数** → 执行对应的 **resolver 函数** → 返回数据。

```json
{
  "query": "query HeroName($ep: Episode) { hero(episode: $ep) { name } }",
  "operationName": "HeroName",
  "variables": { "ep": "EMPIRE" }
}
```

> [!warning] 易错点
> 这三个字段里 **`query` 是必填**，`operationName` 与 `variables` **都是可选**：仅当文档中存在**多个操作**时才必须给 `operationName`。

#### 4.3 自省（Introspection）

> [!abstract] 本节主线
> 自省 = **GraphQL 架构本身能够描述和暴露自身的能力与结构**。客户端通过查询 `__schema` / `__type` / `__typename` 三个**元字段（meta-field）**来"问服务端：你有什么"。

**自省的三个用途**

| 用途 | 说明 |
|---|---|
| **API 文档生成** | 查 `__schema` 可拿到所有类型、字段、关联关系、操作的详细描述 → 自动生成文档（GraphiQL / Playground 就是这么工作的） |
| **客户端工具生成** | 拿类型定义和结构信息 → 自动生成客户端代码（类型定义、查询/变更操作），如 codegen |
| **运行时类型检查** | 运行时拉取类型定义，校验查询字段与参数是否符合约束 → 提前发现并修复潜在错误 |

> [!tip] 实现原理
> 规范定义了两个特殊字段 `__schema` 与 `__type`，它们在服务器中被实现为**特殊的解析器**，根据查询参数返回相应类型信息。`__typename` 则是**执行查询过程中由服务器自动添加到结果中**的。

##### 4.3.1 `__schema`

- 特殊的**元字段**，用于获取 **整个 schema（模式）信息**：所有类型、字段、关联关系和操作。

```graphql
query {
  __schema {
    types {
      name
      fields {
        name
        type {
          name
          kind
        }
      }
    }
  }
}
```

> 该查询返回**所有类型**的名称，以及每个类型下字段的名称与类型信息（`name` + `kind`）。

##### 4.3.2 `__type`

- 用于获取**指定类型**的详细信息，需要传 `name` 参数。

```graphql
query {
  __type(name: "User") {
    name
    fields {
      name
      type {
        name
        kind
      }
    }
  }
}
```

| 作用 | 说明 |
|---|---|
| **类型探索** | 探索 API 中的类型：字段、关联关系、操作和其他元数据 |
| **动态查询构建** | 先取字段列表，再按需动态拼装查询——**不必提前知道所有可能的字段** |
| **运行时类型检查** | 按类型定义校验查询字段与参数是否符合约束 |

> [!warning] 原文标注
> 语料中该小节标题写作 `_type`（单下划线），而正文与示例均为 `__type`（双下划线）。**以 `__type` 为准**，标题处的 `_type` 系原文笔误。

##### 4.3.3 `__typename`

- 用于获取**当前数据对象的类型名称**，可以在查询的**任何位置**请求。

```graphql
query {
  posts {
    __typename
    id
    title
    author {
      __typename
      id
      name
    }
  }
}
```

| 作用 | 说明 |
|---|---|
| **类型识别** | 一次查询可能返回不同类型的数据对象，客户端据此走不同逻辑 |
| **数据映射** | 按类型名把返回对象映射到本地数据模型或 UI 组件 |
| **错误处理** | 帮助客户端识别错误对象的类型 |
| **缓存和数据处理** | 类型名可作**缓存键 / 标识符**，便于缓存管理、数据合并与更新 |

> [!note] 关键结论
> `__typename` 是**服务端在执行过程中自动注入**的，无需 schema 声明。Apollo / Relay 的**规范化缓存（normalized cache）**正是靠 `id + __typename` 做缓存键。

#### 4.4 校验

> [!note] 核心考点：graphql-js 的校验四步（按顺序背）
> 1. **校验服务端定义的 schema**：`validateSchema(schema)`；
> 2. 将客户端的 `query` 转为 `Source` 类型的结构；
> 3. 转为 **AST**：`graphql.parse` —— 根据特征字符串对 `source` 逐一解析生成 **lexer**，再执行 `parseDocument`，产出解析阶段的产物 **document**；
> 4. **校验客户端语法并给出合理解释**：`graphql.validate(schema, documentAST, validationRules)`。

```
query string
   │  new Source(...)
   ▼
Source ──graphql.parse──► lexer ──parseDocument──► document (AST)
                                                     │
                             validateSchema(schema) ──┤
                                                     ▼
                        graphql.validate(schema, documentAST, validationRules)
                                                     │
                                                     ▼
                                                 execute
```

> [!warning] 易错点
> 校验是**两件事**：`validateSchema` 校验的是**服务端自己的 schema 是否合法**，`graphql.validate` 校验的是**客户端文档相对该 schema 是否合法**。二者都要有，缺一不可；很多线上 500 就是因为服务端 schema 本身没过 `validateSchema`。

#### 4.5 执行阶段

> [!abstract] 本节主线
> 执行阶段严格分五步：**Validating Requests → Coercing Variable Values → Executing Operations → Executing Selection Sets → Executing Fields**。
> 一句话：**先保证请求合法，再把变量转成正确类型，然后从操作下沉到选择集，再下沉到字段**。

##### 4.5.1 Validating Requests（请求验证）

在执行阶段之前对请求做验证和检查，确保**有效性与安全性**：对请求的**结构、操作、字段、参数、指令**进行验证，并按 Schema 做**类型匹配与权限检查**。

| 步骤 | 验证内容 |
|---|---|
| ① 解析和验证 | 请求 → 查询文档；做**语法验证**与**结构验证**，确保符合规范且匹配 Schema |
| ② 操作验证 | 操作是否存在、操作名称是否与 Schema 中定义的一致 |
| ③ 字段和参数验证 | 字段/参数是否存在于 Schema，类型是否匹配 |
| ④ 指令验证 | 指令名称、使用位置是否正确，指令参数是否与定义匹配 |
| ⑤ 类型匹配验证 | 字段返回类型、操作返回类型、参数类型是否与 Schema 一致 |
| ⑥ 权限验证 | 按权限规则检查用户是否有权执行该操作/访问该字段（**可自定义**） |

> [!note] 错误处理
> 任一环节不通过，服务器**生成相应错误信息并返回客户端**，错误信息会指明问题所在：**缺失字段、无效操作、类型不匹配、权限不足**等。客户端据此修复后重发。
> 权限验证是**唯一规范未强制、由应用自定义**的环节——也正因如此，授权逻辑应放在**业务逻辑层**（见「授权」一节）。

##### 4.5.2 Coercing Variable Values（变量值强制转换）

把传入的变量值**转换为 Schema 中定义的正确类型**。

| 步骤 | 说明 |
|---|---|
| ① 变量类型验证 | 按 Schema 中声明的变量类型，检查传入值类型是否匹配 |
| ② 类型强制转换 | 不完全匹配时尝试**强制转换**为目标类型 |
| ③ 类型转换规则 | 规范定义了一套规则：**字符串→数字、布尔→字符串、字符串→日期**等 |
| ④ 转换失败处理 | 无法转换则**报错**，并指示变量值不正确 |

```graphql
query GetUser($id: ID!, $age: Int!) {
  user(id: $id, age: $age) {
    name
    email
  }
}
```

- `$id` 声明为 `ID`，若客户端传的是字符串 → GraphQL 尝试转成 `ID`；
- `$age` 声明为 `Int`，若客户端传的是字符串 → GraphQL 尝试转成 `Int`；
- 无法有效转换 → 报错，指示变量类型不匹配。

> [!warning] 易错点
> **Coercing 只发生在"变量"上**，查询字符串里写死的**字面量**走的是另一条校验路径。所以"字符串 `"18"` 能不能当 Int 用"这个问题的答案是：**写在 query 里不行，放在 variables 里可能被强制转换成功**——不要依赖这种行为。

##### 4.5.3 Executing Operations（执行操作）

按解析验证后的文档，执行具体的 **query / mutation / subscription** 并获取数据。

| 步骤 | 说明 |
|---|---|
| ① 解析和验证 | 查询字符串 → **AST**，并验证符合规范与 Schema |
| ② 执行计划生成 | 由 AST + Schema 生成**执行计划**：指导执行过程的**树状结构**，定义查询的字段、关联关系、指令 |
| ③ 数据解析和处理 | 遍历 AST，从数据源（数据库、API）取数，做**转换、过滤、排序** |
| ④ 数据合并和关联 | 多字段/多关联时，把多个数据源的返回**合并与关联**，组合成最终结果 |
| ⑤ 结果返回 | 转成合适格式（如 **JSON**）返回客户端 |

> [!note] 遍历顺序
> 执行时按**深度优先**顺序遍历 AST 并执行取数。该过程高度灵活，可按查询需求优化扩展。

##### 4.5.4 Executing Selection Sets（执行选择集）

按文档中的**选择集（selection set）**执行字段选择与取数。

1. 解析和验证（查询字符串 → AST，验证）；
2. 执行计划生成（AST + Schema → 树状执行计划）；
3. **执行选择集**：遍历 AST 中的选择集，执行字段选择与取数；
4. **字段选择**：对每个字段，按字段名与 Schema 确定要执行的具体操作（查询/变更/订阅）及取数方法；
5. **数据获取**：从数据源取数，可能涉及查询、过滤、排序；
6. **关联关系处理**：选择集中含关联字段时，执行关联取数（合并、连接、嵌套查询）；
7. **结果返回**：转 JSON 返回。

> [!warning] 易错点
> 执行选择集的过程是**递归**的，用来处理嵌套选择集和关联关系；同时它也是**深度优先**的。这两条决定了 GraphQL 天生适合表达树状/图状数据，但也意味着**深层嵌套查询容易引发 N+1 与深度攻击**——需要配合 DataLoader 与深度限制。

##### 4.5.5 Executing Fields（执行字段）

执行的最小粒度：按字段选择执行具体取数。

1. 解析和验证（→ AST）；
2. 执行计划生成；
3. **执行字段**：遍历 AST 中的字段选择，执行取数；
4. **字段选择和数据获取**：按字段名与 Schema 确定具体取数操作；
5. **数据获取**：从数据源取数（查询、过滤、排序）；
6. **结果返回**：转 JSON 返回。

> [!question] 自测
> Executing Operations / Selection Sets / Fields 三者是什么关系？
> **答**：是**逐层下沉**的关系——操作（Operation）包含选择集（Selection Set），选择集包含字段（Field）。规范把它们拆成三节，是因为各自的**错误处理与并发语义**不同（尤其 mutation 的串行语义定义在操作层）。

### 5 实例

> [!note] 核心考点：一个 GraphQL 服务的构造方式
> 1. 通过**定义类型和类型上的字段**来创建服务；
> 2. 给**每个类型上的每个字段**提供**解析函数（resolver）**。

例：服务告诉我们当前登录用户是 `me`，这个用户的名称可以这样查：

```graphql
{
  me {
    name
  }
}
```

配套的每个类型上字段的解析函数（JS 写法）：

```js
Query: {
  me: (parent, args, context, info) => context.db.getUser(context.userId)
},
User: {
  name: (parent) => parent.name
}
```

> [!tip] 服务跑起来之后
> 服务通常跑在 **web 服务的一个 URL 上**（一般是 `/graphql`），接收查询 → **先检查它只引用了已定义的类型和字段** → 再运行指定的解析函数生成结果。
> 注意顺序：**先校验后执行**。未经校验的查询不会被解析函数看到。

#### 5.1 部署

> [!abstract] 端到端部署五步
> ① 设置 GraphQL 服务器 → ② 创建并部署 **Schema** → ③ 编写客户端代码 → ④ 构建查询文档 → ⑤ 与服务器交互取数。

##### 5.1.1 设置 GraphQL 服务器

1. 选择适合项目的**编程语言和 GraphQL 库**，如 **Node.js + Apollo Server**；
2. 安装所需的依赖库和工具；
3. 创建并配置服务器：设置**端口、路由规则、身份验证**等。

##### 5.1.2 创建 GraphQL Schema

- 定义 Schema：**类型、查询（Query）和变更（Mutation）** 等操作；
- 按业务需求定义类型和字段，并定义查询和变更的**解析器函数**。

##### 5.1.3 编写客户端代码

- 选择适合项目的语言和 HTTP 库，如 **JavaScript + axios**；
- 代码职责：向 GraphQL 服务器**发送查询请求**并**处理响应**。

##### 5.1.4 与服务器交互

1. 在客户端构建 **GraphQL 查询文档**（查询字段、参数、指令等）；
2. 用 HTTP 库把查询 **POST 到服务器端点**；
3. 从响应中**提取所需数据**并进一步处理、展示。

##### 5.1.5 示例一：Node.js + Apollo Server

```bash
npm install apollo-server graphql axios
```

```js
const { ApolloServer, gql } = require('apollo-server');

const typeDefs = gql`
  type Query {
    hello: String
  }
`;

const resolvers = {
  Query: {
    hello: () => 'Hello world!'
  }
};

const server = new ApolloServer({ typeDefs, resolvers });
server.listen().then(({ url }) => {
  console.log(`Server ready at ${url}`);
});
```

客户端用 axios 请求：

```js
const axios = require('axios');

axios.post('http://localhost:4000/', {
  query: '{ hello }'
}).then((res) => {
  console.log(res.data.data.hello);   // Hello world!
});
```

> [!note] 关键点
> 响应体的结构是 `{ data: { ... } }`——GraphQL 的返回**永远包在 `data` 键下**，axios 的 `res.data` 是整个响应体，所以要取 `res.data.data`。

##### 5.1.6 示例二：Java 版本（Spring Boot + Spring for GraphQL）

- **启动应用**：运行 `Application` 类的 `main` 方法，启动 Spring Boot 应用；
- **发送查询**：用 HTTP 库（Postman / cURL）向 `http://localhost:8080/` 发 **POST** 请求，请求体为 GraphQL 查询文档。

```bash
curl -X POST http://localhost:8080/graphql \
  -H 'Content-Type: application/json' \
  -d '{"query": "{ hello }"}'
```

> [!warning] 易错点
> Spring for GraphQL 默认端点为 `/graphql`（Spring Boot 属性 `spring.graphql.path` 可改），**不是示例里提到的 `/`**。端口默认 `8080`。

### 6 查询和变更

> [!abstract] 本节主线
> GraphQL 查询语言的九个语法要素：**字段 → 参数 → 别名 → 片段 → 操作名称 → 变量（变量定义 / 默认值）→ 指令 → 变更（多字段串行）→ 内联片段（元字段）**。

#### 6.1 字段（Fields）

> [!note] 核心考点
> GraphQL 就是**关于请求对象上的特定字段**。

```graphql
{
  hero {
    name
  }
}
```

- 字段也能指代**对象类型（Object）**，此时可对该对象的字段做**次级选择（sub-selection）**。
- GraphQL 查询能**遍历相关对象及其字段**，一次请求拿到大量相关数据，**不像 REST 那样需要多次往返**。
- `friends` 返回数组项时：**GraphQL 查询同等看待单个项目与列表项目**，但我们可以通过 **schema 的指示**来预测会得到哪一种。

> [!warning] 易错点
> 正是"同等看待单个与列表"这一点，让客户端**必须依赖 schema 才能知道返回的是对象还是数组**——这也说明 schema 是客户端与服务端之间**唯一的契约**。

#### 6.2 参数（Arguments）

```graphql
{
  human(id: "1000") {
    name
    height(unit: FOOT)
  }
}
```

| 要点 | 说明 |
|---|---|
| 对比 REST | REST 只能传一组简单参数（query 参数 + URL 段）；**GraphQL 中每一个字段和嵌套对象都能有自己的一组参数** → 可完美替代多次 API 请求 |
| 标量也能带参 | 可以给**标量字段**传参，让**服务端做一次转换**，而不用每个客户端各转各的 |
| 参数类型 | 可以是多种类型；上例用了**枚举类型**（有限选项集合：`METER` / `FOOT`） |
| 自定义类型 | GraphQL 自带一套默认类型，服务器也可声明自己的定制类型，**只要能序列化成传输格式即可** |

#### 6.3 别名（Aliases）

> [!note] 为什么需要别名
> 结果字段名默认与查询字段名一致；由于**它们不包含参数**，你就**没法通过不同参数来查询相同的字段**。两个 `hero` 字段会**冲突**。用别名把结果字段重命名成任意名字，即可一次请求拿到两个结果。

```graphql
{
  empireHero: hero(episode: EMPIRE) {
    name
  }
  jediHero: hero(episode: JEDI) {
    name
  }
}
```

响应：

```json
{
  "data": {
    "empireHero": { "name": "Luke Skywalker" },
    "jediHero": { "name": "R2-D2" }
  }
}
```

#### 6.4 片段（Fragments）

- 片段是**可复用单元**：把一组字段组织起来，在需要的地方引入。
- 常用于把复杂应用的数据需求**分割成小块**——特别是把大量不同片段的 UI 组件**组合成一次初始数据获取**时。

```graphql
{
  leftComparison: hero(episode: EMPIRE) {
    ...comparisonFields
  }
  rightComparison: hero(episode: JEDI) {
    ...comparisonFields
  }
}

fragment comparisonFields on Character {
  name
  appearsIn
  friends {
    name
  }
}
```

##### 6.4.1 在片段内使用变量

> [!note] 核心考点
> **片段可以访问查询或变更中声明的变量**。

```graphql
query HeroComparison($first: Int = 3) {
  leftComparison: hero(episode: EMPIRE) {
    ...comparisonFields
  }
  rightComparison: hero(episode: JEDI) {
    ...comparisonFields
  }
}

fragment comparisonFields on Character {
  name
  friendsConnection(first: $first) {
    totalCount
    edges {
      node {
        name
      }
    }
  }
}
```

> [!tip] 实践价值
> 片段 + 变量 = **UI 组件与其数据需求共置（colocation）**。React 组件里写 `fragment X on Y`，由 codegen 生成类型，这是 Relay / Apollo 的主流用法。

#### 6.5 操作名称（Operation name）

```graphql
query HeroNameAndFriends {
  hero {
    name
    friends {
      name
    }
  }
}
```

| 要点 | 说明 |
|---|---|
| 简写句法 | 之前都省略了 `query` 关键字和查询名称；**生产中应写全以减少歧义** |
| 操作类型 | 可以是 **`query` / `mutation` / `subscription`** |
| 何时必需 | 操作类型**是必需的**，除非使用**查询简写语法**（此时**无法提供名称或变量定义**）；操作名称**仅在有多个操作的文档中必需** |
| 为什么鼓励用 | 对**调试和服务器端日志**极有用：日志里出现问题时，**按名称定位比破译内容容易得多** |
| 类比 | 就像程序语言里的**函数名**——匿名函数能工作，但命名后更易追踪、调试、记录日志 |
| 服务端价值 | 查询名、变更名、片段名都可成为服务端**识别不同 GraphQL 请求**的有效调试工具 |

#### 6.6 变量（Variables）

> [!note] 为什么需要变量
> 把参数写死在查询字符串里，就无法应对动态参数。GraphQL 提供**一级方法**把动态值**提取到查询之外**，作为分离的字典传入——这些动态值即**变量**。

**使用变量的三件事（必背）：**

1. 用 **`$variableName`** 替代查询中的静态值；
2. 把 **`$variableName`** 声明为该查询接受的变量之一；
3. 把 **`variableName: value`** 放进**传输专用（通常是 JSON）的分离变量字典**中。

```graphql
query HeroNameAndFriends($episode: Episode) {
  hero(episode: $episode) {
    name
    friends {
      name
    }
  }
}
```

```json
{ "episode": "JEDI" }
```

> [!tip] 收益
> 客户端代码只需**传入不同的变量**，而**不用构建一个全新的查询**。这对**查询缓存 / 持久化查询（persisted query）** 至关重要——同一份查询字符串可复用，只换 variables。

##### 6.6.1 变量定义（Variable definitions）

- 形如 **`($episode: Episode)`**，工作方式**跟类型语言中函数的参数定义一样**：列出所有变量，前缀必须为 **`$`**，后跟类型。
- **所有声明的变量都必须是标量、枚举型或者输入对象类型** —— 想传复杂对象，必须知道服务器上其匹配的 **input 类型**。
- 变量定义**可选或必需**：`Episode` 后没有 `!` 即**可选**；但若**传递变量的字段要求非空参数**，那该变量**一定是必需的**。

> [!warning] 易错点
> 变量只能声明为 **scalar / enum / input object** 三类。**不能**声明为普通对象类型（`type`）——那是输出类型。传复杂对象必须走 `input`。

##### 6.6.2 默认变量（Default variables）

- 在查询的类型定义后**附带默认值**：`$episode: Episode = JEDI`。
- **当所有变量都有默认值时，可以不传变量直接调用查询**。
- 若变量作为变量字典的一部分被传入，则**覆盖其默认值**。

#### 6.7 指令（Directives）

> [!note] 核心考点
> 需要一种**用变量动态改变查询结构**的方式（例如同一 UI 组件的概括视图 / 详情视图，后者字段更多）。指令可**附着在字段或片段包含的字段上**，以服务端期待的方式改变查询执行。

**核心规范包含的两个指令（必背）：**

| 指令 | 语义 |
|---|---|
| **`@include(if: Boolean)`** | 仅在参数为 `true` 时，**包含**此字段 |
| **`@skip(if: Boolean)`** | 如果参数为 `true`，**跳过**此字段 |

```graphql
query Hero($episode: Episode, $withFriends: Boolean!) {
  hero(episode: $episode) {
    name
    friends @include(if: $withFriends) {
      name
    }
  }
}
```

> [!tip] 价值
> 指令让你**不必通过字符串拼接来增减查询字段**——这在保持"查询字符串可缓存/可持久化"的前提下实现了条件字段。
> 服务端实现**也可以定义新指令**来扩展特性（如 `@deprecated`、`@specifiedBy`）。

#### 6.8 变更（Mutations）

> [!note] 约定
> **任何导致写入的操作都应显式通过变更（mutation）发送。**
> 变更字段**返回对象类型时也能请求其嵌套字段**——**获取一个对象变更后的新状态**十分有用。

```graphql
mutation CreateReviewForEpisode($ep: Episode!, $review: ReviewInput!) {
  createReview(episode: $ep, review: $review) {
    stars
    commentary
  }
}
```

```json
{
  "ep": "JEDI",
  "review": {
    "stars": 5,
    "commentary": "This is a great movie!"
  }
}
```

| 要点 | 说明 |
|---|---|
| 返回新状态 | `createReview` 返回新建 review 的 `stars` 和 `commentary`；**变更已有数据后再取新值**（如字段自增）可**一个请求完成**：变更 + 查询新值 |
| 输入对象 | 传递的 `review` 变量**并非标量**，而是**输入对象类型（input object type）** —— 一种特殊的对象类型，可作参数传递 |

##### 6.8.1 变更中的多个字段（Multiple fields in mutations）

> [!warning] 铁律（高频考点）
> 一个变更也能包含多个字段，一如查询。但查询与变更**除名称外的一个重要区别**是：
> **查询字段时并行执行；变更字段时线性执行，一个接一个。**
> → 若一个请求里发两个 `incrementCredits` 变更，**第一个保证在第二个之前执行**，从而**不会出现竞态**。

```graphql
mutation {
  first: incrementCredits(amount: 1)
  second: incrementCredits(amount: 2)
}
```

> [!note] 关键解析
> 串行语义是 GraphQL 对 mutation 的**强保证**，也是为什么"自增类操作"能安全放在一个 mutation 里。反过来，**不要依赖查询字段的顺序**——它们是并发的，顺序不确定。

#### 6.9 内联片段（Inline Fragments）

> [!note] 核心考点
> GraphQL schema 具备定义**接口（Interface）** 和**联合类型（Union）** 的能力。若查询字段返回的是接口或联合类型，就需要**内联片段**取出下层具体类型的数据。

```graphql
query HeroForEpisode($ep: Episode!) {
  hero(episode: $ep) {
    name
    ... on Droid {
      primaryFunction
    }
    ... on Human {
      height
    }
  }
}
```

- `hero` 返回 `Character` 类型，取决于 `episode` 参数，实际可能是 `Human` 或 `Droid`。
- **直接选择时只能请求 `Character` 上存在的字段**（如 `name`）。
- 要请求具体类型上的字段，需使用**类型条件内联片段**：`... on Droid` 标注的 `primaryFunction` **仅在 `hero` 返回的 `Character` 实际为 `Droid` 时才执行**；同理 `... on Human` 的 `height`。

##### 6.9.1 元字段（Meta fields）

> [!note] 核心考点
> 某些情况下你**并不知道会从服务获得什么类型**，需要一种方法在客户端决定如何处理。GraphQL 允许在**查询的任何位置**请求 **`__typename`**（元字段），以获得那个位置的**对象类型名称**。

```graphql
{
  search(text: "an") {
    __typename
    ... on Human {
      name
    }
    ... on Droid {
      name
    }
    ... on Starship {
      name
    }
  }
}
```

- `search` 返回**联合类型**，可能是三种选项之一。**没有 `__typename` 字段，几乎不可能在客户端分辨开这三个不同类型**。

> [!warning] 易错点
> `__typename` 是**唯一不需要在 schema 中声明就能查询的字段**。它跟 `__schema` / `__type` 一起构成 GraphQL 的**元字段三件套**，全部以双下划线开头——双下划线开头的名字是**规范保留**的，自定义字段不得使用。

### 7 Schema 和类型

> [!abstract] 本节主线
> Schema 是**服务端对"能查什么"的完整声明**。本节按 **类型系统 → 类型语言 → 对象类型和字段 → 参数 → Query/Mutation 类型 → 标量 → 枚举 → 列表和非空 → 接口 → 联合 → 输入类型** 依次展开。

#### 7.1 类型系统（Type System）

> [!note] 核心考点
> 1. GraphQL 查询语言基本上就是**关于选择对象上的字段**：从特殊对象 **"root"** 开始 → 选择其上的 `hero` 字段 → 对 `hero` 返回的对象选择 `name` 和 `appearsIn`。
> 2. 因为**查询的结构和结果非常相似**，即便不知道服务器情况也能预测返回什么。但"**能选什么字段？服务器返回哪种对象？对象下有哪些字段？**"仍需确切描述 —— **这就是引入 schema 的原因**。
> 3. **每一个 GraphQL 服务都会定义一套类型**，描述你可查询到的数据；**每当查询到来，服务器就根据 schema 验证并执行查询**。

#### 7.2 类型语言（Type Language）

- GraphQL 服务可以用**任何语言编写**，因为**不依赖任何特定语言的句法句式**（如 JavaScript）来与 schema 沟通。
- 因此定义了自己的简单语言：**"GraphQL schema language"** —— **与查询语言很相似**，使我们可以**无语言差异地**与 schema 沟通。

> [!tip] 实践意义
> Schema 用 **SDL（Schema Definition Language）** 书写，是**与语言无关的中间表示**。Java / Go / Node 实现可以共享同一份 `.graphqls` 文件，这也是 **schema-first** 开发模式的基础。

#### 7.3 对象类型和字段（Object Types and Fields）

```graphql
type Character {
  name: String!
  appearsIn: [Episode!]!
}
```

| 元素 | 解读 |
|---|---|
| `Character` | 一个 **GraphQL 对象类型**，表示可从服务上获取的一类对象；**schema 中的大多数类型都会是对象类型** |
| `name` / `appearsIn` | `Character` 类型上的**字段**；在**任何操作 `Character` 类型的查询部分，只能出现这两个字段** |
| `String` | **内置标量类型**之一；标量解析到单个标量对象，**无法对其做次级选择** |
| `String!` | **非空**：服务保证查询该字段**总会返回一个值**；类型语言中用**感叹号**表示 |
| `[Episode!]!` | 一个 **`Episode` 数组**；外层 `!` 表示**数组本身非空**（查询总能得到数组，零个或多个元素）；内层 `Episode!` 表示**每个元素都是非空的 `Episode` 对象** |

#### 7.4 参数（Arguments）

```graphql
type Starship {
  id: ID!
  name: String!
  length(unit: LengthUnit = METER): Float
}
```

- **每一个字段都可能有零个或多个参数**。
- **所有参数必须具名传递**（本例 `length` 定义了参数 `unit`）。
- 参数**可必选或可选**；可选时可定义**默认值** —— `unit` 未传则默认为 `METER`。

#### 7.5 查询和变更类型（The Query and Mutation Types）

> [!note] 两个特殊类型
> schema 中大部分类型是普通对象类型，但有**两个特殊类型**：每一个 GraphQL 服务都有 **`query` 类型**，**可能有 `mutation` 类型**。它们与常规对象类型无差，**特殊之处在于它们定义了每一个 GraphQL 查询的入口**。

```graphql
schema {
  query: Query
  mutation: Mutation
}

type Query {
  hero(episode: Episode): Character
  droid(id: ID!): Droid
}
```

- 看到查询 `{ hero { name } droid(id: "2001") { name } }` → 说明该服务需要一个 **`Query` 类型，且其上有 `hero` 和 `droid` 字段**。
- 变更同理。
- **必须记住**：除了作为 **schema 的入口**，`Query` 和 `Mutation` 与其它对象类型**别无二致**，它们的字段工作方式也一样。

#### 7.6 标量类型（Scalar Types）

> [!note] 核心考点
> 标量表示 **GraphQL 查询的叶子节点**（如 `name` / `appearsIn`）。它们**没有任何次级字段** —— 正因为它们是查询的叶子。

| 内置标量 | 说明 |
|---|---|
| **`Int`** | 有符号 **32 位**整数 |
| **`Float`** | 有符号**双精度**浮点值 |
| **`String`** | **UTF-8** 字符序列 |
| **`Boolean`** | `true` / `false` |
| **`ID`** | **唯一标识符**，通常用于**重新获取对象**或作为**缓存中的键**；序列化方式与 `String` 相同，但定义为 `ID` 意味着**并不需要人类可读** |

**自定义标量**：大部分实现支持自定义，例如 `Date`：

```graphql
scalar Date
```

> 随后取决于实现如何定义其**序列化、反序列化、验证**。例如指定 `Date` 总是序列化成**整型时间戳**，客户端应知道任何 `date` 字段都是这个格式。

> [!warning] 易错点
> `Int` 是**32 位**有符号整数。超过 $2^{31}-1$ 的数值（如数据库 BIGINT 主键、时间戳毫秒值）**必须转成 String 或自定义标量**，否则会溢出报错。这是 Java 后端接入 GraphQL 时最常见的坑。

#### 7.7 枚举类型（Enumeration Types）

- 枚举（**enum**）是一种**特殊的标量**，限制在**一个特殊的可选值集合**内。
- 两个作用：① **验证**该类型的任何参数是可选值之一；② 与类型系统沟通：**一个字段总是一个有限值集合的其中一个值**。

```graphql
enum Episode {
  NEWHOPE
  EMPIRE
  JEDI
}
```

#### 7.8 列表和非空（Lists and Non-Null）

> [!note] 核心考点
> **对象类型、标量、枚举是你唯一可以定义的三种类型种类**。但在使用它们时（schema 其它部分、查询变量声明处），可以施加**额外的类型修饰符**来影响验证。

| 写法 | 含义 | 合法性示例（JSON） |
|---|---|---|
| `String` | 可空字符串 | `null` ✅ / `"a"` ✅ |
| `String!` | **非空字符串** | `null` ❌（触发**执行错误**） |
| `[String]` | 可空数组，元素可空 | `null` / `[]` / `["a", null]` ✅ |
| `[String!]` | 数组本身**可为空**，但**不能有任何空值成员** | `null` ✅ / `[]` ✅ / `["a","b"]` ✅ / `["a",null]` ❌ |
| `[String]!` | 数组**不可为空**，但**可以包含空值成员** | `[]` ✅ / `["a", null]` ✅ / `null` ❌ |
| `[String!]!` | 数组非空且元素非空 | 仅 `[]` / `["a"]` 等 |

> [!warning] 易错点：修饰符位置决定语义
> - **非空修饰符用于字段参数**时，若传了空值（无论通过查询字符串还是变量）→ 服务器返回**验证错误**；
> - **非空修饰符用于字段返回值**时，若 resolver 实际产出 null → 触发 **GraphQL 执行错误**，且错误会**向上传播**（见最佳实践 · 可以为空的性质）。
> 二者的错误类型不同：**验证错误 vs 执行错误**。

#### 7.9 接口（Interfaces）

> [!note] 核心考点
> **接口是抽象类型**，包含某些字段，**对象类型必须包含这些字段（并有对应参数和返回类型），才算实现了这个接口**。

```graphql
interface Character {
  id: ID!
  name: String!
  friends: [Character]
  appearsIn: [Episode!]!
}

type Human implements Character {
  id: ID!
  name: String!
  friends: [Character]
  appearsIn: [Episode!]!
  totalCredits: Int
  starships: [Starship]
}

type Droid implements Character {
  id: ID!
  name: String!
  friends: [Character]
  appearsIn: [Episode!]!
  primaryFunction: String
}
```

- `Human` 和 `Droid` 都具备 `Character` 的全部字段，同时引入自己的字段：`totalCredits`、`starships`、`primaryFunction`。
- **当你要返回一个对象或一组对象，特别是一组不同的类型时，接口特别有用**。
- 查询 `hero` 返回 `Character` 时**只能查接口中存在的字段**；要查只存在于特定对象类型的字段（如 `primaryFunction`）必须使用**内联片段**。

#### 7.10 联合类型（Union Types）

```graphql
union SearchResult = Human | Droid | Starship
```

| 对比项 | 接口（Interface） | 联合类型（Union） |
|---|---|---|
| 共同字段 | **必须指定**一组共同字段 | **不指定任何共同字段** |
| 成员要求 | 实现类型必须包含接口字段 | 成员**必须是具体对象类型** |
| 成员可否为接口/联合 | — | **不能**用接口或其他联合类型来构造联合类型 |

- 查询返回 `SearchResult` 的字段时，**必须使用内联片段才能查询任意字段**。
- **`__typename` 字段解析为 `String`**，允许你在客户端**区分不同的数据类型**。
- 若成员共享公共接口（如 `Human` / `Droid` 都实现 `Character`），可以在**一个地方查询它们的公共字段**，不必在多个类型里重复：

```graphql
{
  search(text: "an") {
    __typename
    ... on Character {
      name        # Human 与 Droid 都命中
    }
    ... on Starship {
      name        # Starship 不是 Character，必须单独写
    }
  }
}
```

> [!warning] 易错点
> `... on Character { name }` **只覆盖 Human 和 Droid**。**`Starship` 不是 `Character`，`name` 仍需在 `Starship` 上单独指定**，否则它不会出现在结果中。这是联合类型最常踩的坑。

#### 7.11 输入类型（Input Types）

```graphql
input ReviewInput {
  stars: Int!
  commentary: String
}
```

- 除了枚举和字符串等标量，**你也能很容易地传递复杂对象**。输入对象在 schema language 中**看上去和常规对象一模一样，除了关键字是 `input` 而不是 `type`**。
- 可在 mutation 中使用（见 7.8 示例）。

> [!warning] 三条限制（必背）
> 1. 输入对象类型上的字段**本身也可以指代输入对象类型**（支持嵌套）；
> 2. **不能在 schema 中混淆输入和输出类型** —— `type` 声明的类型不能用作 `input` 字段的类型，反之亦然；
> 3. **输入对象类型的字段不能拥有参数**。

### 8 验证

> [!abstract] 本节主线
> 通过类型系统可以**预判一个查询是否有效**，让服务端和客户端在**无效查询创建时**就通知开发者，而**不必依赖运行时检查**。以下按六类无效查询逐个展开。

> [!note] 核心考点
> 类型系统带来的最大收益：**把错误前移**。REST 里"少传了个必填参数"要等运行时 500；GraphQL 里**解析+验证阶段就被拒**。

#### 8.1 片段不能形成回环

> [!warning] 易错点
> **片段不能引用其自身或创造回环**，因为这会导致结果无边界。

```graphql
# ❌ 无效：三层嵌套的回环（即便没有显式写出三层）
{
  hero {
    ...NameAndAppearances
  }
}

fragment NameAndAppearances on Character {
  name
  ...NameAndAppearances      # 自引用 → 无边界
}
```

#### 8.2 只能查询给定类型上存在的字段

```graphql
# ❌ 无效
{
  hero {
    favoriteSpaceship     # Character 上没有这个字段
  }
}
```

> `hero` 返回 `Character`，只能查询 `Character` 上的字段；该类型没有 `favoriteSpaceship` → 查询无效。

#### 8.3 非标量/枚举字段必须给出次级选择

```graphql
# ❌ 无效
{
  hero        # Character 是对象类型，必须指定要哪些字段
}
```

> 查询字段时，若返回值**不是标量或枚举**，就**必须指明想从这个字段获取哪些数据**。省略 `name` / `appearsIn` → 无效。

#### 8.4 标量字段不能再次级选择

```graphql
# ❌ 无效
{
  hero {
    name {
      firstLetterOfName    # name 是 String，不能再往下选
    }
  }
}
```

> 若字段是标量，进一步查询它上面的字段**没有意义**，也会导致查询无效。

> [!note] 记忆锚点
> 9.3 与 9.4 是一对**镜像规则**：**对象类型必须展开，标量类型必须收尾**。合并起来就是"**查询必须止于标量**"。

#### 8.5 用片段查询具体类型上的字段

```graphql
# ❌ 无效
{
  hero {
    name
    primaryFunction        # 不是 Character 的字段
  }
}
```

> 需要一种方法表示："**如果对应的 `Character` 是 `Droid`，就取 `primaryFunction`；其他情况忽略**"。

**方案一：具名片段**（先定义再引入）

```graphql
query {
  hero {
    name
    ...DroidFields
  }
}

fragment DroidFields on Droid {
  primaryFunction
}
```

**方案二：内联片段**（推荐，只用一次时）

```graphql
query {
  hero {
    name
    ... on Droid {
      primaryFunction
    }
  }
}
```

> [!tip] 选择依据
> 具名片段**在需要多次使用时更有价值**；若只使用一次，**应使用内联片段而不是具名片段**——同样能表达要查询的类型，还不必单独命名。

### 9 执行

> [!abstract] 本节主线
> 一个字段 = 一个 **resolver 函数调用**。本节按 **根字段 & 解析器 → 异步解析器 → 不重要的解析器 → 标量强制 → 列表解析器 → 产生结果** 六步，完整走一遍 `human(id: "1000") { name appearsIn starships { name } }` 的执行过程。

> [!note] 核心机制（必背）
> **GraphQL 不能脱离类型系统处理查询。**
> 可以把查询中的**每个字段视为返回子类型的父类型函数或方法** —— 事实上，**这正是 GraphQL 的工作原理**：
> - 每个类型的每个字段都由**一个 resolver 函数**支持，由服务端开发人员提供；
> - 字段被执行时，**相应的 resolver 被调用以产生下一个值**；
> - 若字段产生**标量值**（字符串/数字）→ **执行完成**；
> - 若字段产生**对象** → 继续对该对象的字段执行 resolver，**直到生成标量值**。
>
> **→ GraphQL 查询始终以标量值结束。**

#### 9.1 根字段 & 解析器

> [!note] 核心考点
> 每一个 GraphQL 服务端应用的**顶层**，必有一个类型代表着**所有进入 GraphQL API 可能的入口点**，称为 **Root 类型**或 **Query 类型**。

```graphql
type Query {
  human(id: ID!): Human
}
```

> `human` 字段的 resolver 可能**请求数据库之后通过构造函数返回一个 `Human` 对象**。

**resolver 函数接收 4 个参数（必背）：**

| 参数 | 含义 |
|---|---|
| **`obj`** | **上一级对象**；若字段属于根节点 Query 类型，通常不会被使用 |
| **`args`** | GraphQL 查询中**传入的参数** |
| **`context`** | 提供给**所有 resolver**，持有重要上下文信息，如**当前登录用户**或**数据库访问对象** |
| **`info`** | 保存与当前查询相关的**字段特定信息**以及 **schema 详细信息**的值 |

```js
Query: {
  human(obj, args, context, info) {
    return context.db.loadHumanByID(args.id).then(
      userData => new Human(userData)
    );
  }
}
```

> [!warning] 易错点
> `context` 是**每个 resolver 都能拿到**的，且**在同一次请求内共享**——这是做**认证信息透传**和**DataLoader 批处理**的关键：DataLoader 实例必须挂在 `context` 上（每请求一个实例），否则批处理会跨请求污染。

#### 9.2 异步解析器

```js
human(obj, args, context, info) {
  return context.db.loadHumanByID(args.id).then(
    userData => new Human(userData)
  );
}
```

- `context` 提供**数据库访问对象**，用查询参数 `id` 查数据。
- 从数据库拉取是**异步操作**，所以该方法返回一个 **`Promise` 对象**（JavaScript 中 `Promise` 用于处理异步操作）。
- 数据库返回结果后，构造并**返回一个新的 `Human` 对象**。

> [!warning] 易错点（性能要害）
> **只有 resolver 能感知 `Promise` 的进度**；GraphQL 查询只关注"包含 `name` 属性的 `human` 字段是否返回"。
> **在执行期间若异步操作没完成，GraphQL 会一直等待下去** → 这个环节**必须关注异步处理的优化**（并发、批处理、超时）。

#### 9.3 不重要的解析器（Trivial resolvers）

- `Human` 对象生成后，GraphQL **仍会继续递归执行下去**。
- **服务端业务取决于类型系统的结构**：在 `human` 返回值之前，类型系统已确定 `human` 返回 `Human` 对象，GraphQL 会**按预设的 `Human` 类型决定如何解析字段**。
- `name` 字段处理非常清晰：其 resolver 被调用时，回调的 **`obj` 参数就是上层回调生成的 `new Human` 对象**。

> [!note] 默认 resolver（重要考点）
> **许多 GraphQL 库允许省略这些简单的 resolver** —— 假定一个字段**没有提供 resolver** 时，应该**从上层返回对象中读取并返回与该字段同名的属性**。

```js
// 下面这个 resolver 可以完全不写
Human: {
  name(obj) { return obj.name; }
}
```

> [!tip] 实践
> 这条规则是 **schema-first** 能在 Java（Spring for GraphQL / graphql-java）里跑起来的原因：POJO 的 getter 天然充当默认 resolver。只有**字段名与属性名不一致**或**需要计算**时才手写 resolver。

#### 9.4 标量强制（Scalar coercion）

- `name` 处理完后，`appearsIn` 和 `starships` 可以**同步执行**。
- `appearsIn` 也可以有一个简单 resolver，但值得细看：

> [!note] 核心考点
> 类型系统声明 `appearsIn` 返回**具有已知值的枚举值**，但 resolver 函数**返回的是数字**（如 `4`、`5`、`6`）！
> 这就是**强制标量**的例子：**因为类型系统已被设定，resolver 的返回值必须符合与类型系统对应的 API 规则约束**。
> 案例中，服务端内部用数字 `4/5/6` 表示枚举，但在 GraphQL 类型系统中**把它们表示为枚举值**。

```js
Human: {
  appearsIn(obj) {
    return obj.appearsIn;   // 返回 [4, 5, 6]，被强制转换为 [NEWHOPE, EMPIRE, JEDI]
  }
}
```

> [!warning] 易错点
> 枚举的**内部表示（数字）** 与**外部表现（枚举名字符串）** 是两回事。客户端在 JSON 里**永远收到枚举名**，如 `"NEWHOPE"`，而不是 `4`。自定义标量同理——序列化格式由服务端定义，客户端必须遵守约定。

#### 9.5 列表解析器

> [!note] 核心考点
> 解析 `starships` 时，resolver **不仅仅是返回一个 `Promise`，而是返回一个 `Promise` 列表**。
> `Human` 对象持有他们驾驶的 `Starships` 的 **id 列表**，需要通过这些 id 拿到真正的 `Starship` 对象。

```js
Human: {
  starships(obj, args, context, info) {
    return obj.starshipIDs.map(id => context.db.loadStarshipByID(id));
  }
}
```

> **GraphQL 将并发执行这些 Promise**；当执行结束返回一个对象列表后，它会**继续并发加载列表中每个对象的 `name` 字段**。

> [!warning] 易错点（N+1 的根源）
> 列表 resolver 天然是"**先并发取列表，再并发取每个元素的字段**"——如果每个元素的字段 resolver 又各查一次库，就产生 **N+1 查询**。
> 正解：**DataLoader 批处理**（见最佳实践 11.6）：把同一事件循环内的 N 个 `load(id)` 合并成 1 次批量查询。

#### 9.6 产生结果

> [!note] 核心考点：结果组装规则（必背）
> 1. 当每个字段被解析时，结果被放入**键值映射**中：**字段名（或别名）作为键**，**resolver 的值作为值**；
> 2. 这个过程**从查询字段的底部叶子节点开始返回**，直到根 `Query` 类型的起始节点；
> 3. 最后合并成**能够镜像到原始查询结构**的结果，然后（通常为 **JSON** 格式）发送给请求的客户端。

```json
{
  "data": {
    "human": {
      "name": "Luke Skywalker",
      "appearsIn": ["NEWHOPE", "EMPIRE", "JEDI"],
      "starships": [
        { "name": "X-Wing" },
        { "name": "Imperial shuttle" }
      ]
    }
  }
}
```

> [!tip] 记忆锚点
> **响应形状 = 查询形状**。用了别名，响应里就是别名；查了几个字段，响应里就只有那几个字段。这条"镜像"性质是 GraphQL 相对 REST 最直观的收益，也是做**响应缓存与 UI 数据绑定**的基础。

### 10 GraphQL 最佳实践

> [!abstract] 本节主线
> 六个工程实践：**单入口 HTTP → JSON + GZIP → 无版本演进 → 默认可空 → Connections 分页 → 服务端批处理与缓存**。

#### 10.1 HTTP

- GraphQL 通常**通过单入口来提供 HTTP 服务的完整功能**，这一实现方式与"暴露一组 URL、每个 URL 只暴露一个资源"的 **REST API 不同**。
- GraphQL 也**可以**暴露多个资源 URL 来使用，但这**可能导致在使用 GraphiQL 等工具时遇到困难**。

> [!warning] 易错点
> 单入口 ≠ 只有一个 POST 路由就万事大吉。单端点带来的副作用是：**HTTP 层缓存（CDN / 浏览器缓存）几乎失效**（GET 除外），且**监控与限流粒度变粗**——必须下沉到**操作名（operationName）维度**做治理。

#### 10.2 JSON（使用 GZIP 压缩）

- GraphQL 服务**通常返回 JSON 格式**的数据，但 **GraphQL 规范并未要求这一点**。
- 推荐**任何生产环境的 GraphQL 服务都启用 GZIP**，并推荐客户端在请求头中加入：

```http
Accept-Encoding: gzip, deflate, br
```

> [!note] 为什么必须压缩
> GraphQL 响应**与查询结构镜像**，嵌套深、字段名重复多，JSON 冗余度极高。开启 GZIP 后通常可**压缩到原来的 10%~20%**，这是一条几乎零成本的优化。

#### 10.3 版本控制

> [!note] 核心考点
> GraphQL **强烈认为可以通过 schema 的持续演进来避免版本控制**（→ **无版本 API**）。

| 对比 | REST | GraphQL |
|---|---|---|
| 为何需要版本 | API 入口能返回的数据**被限制**，任何更改都可能被视为**破坏性变更** → 必须发新版本 | 只返回**显式请求的数据** |
| 如何加新功能 | 加功能就要新版本 | **增加新类型和基于新类型的新字段**即可，**不造成破坏性变更** |
| 权衡 | 经常发版 + 大量增量版本 vs. API 可理解性/可维护性之间取舍 | 衍生出「**始终避免破坏性变更 + 提供无版本 API**」的通用做法 |

> [!warning] 易错点：什么叫"破坏性变更"
> 删除字段、改字段类型、把可空改成非空、改枚举值——**这些都是破坏性的**。
> 正确做法是：**新增字段 → 旧字段打 `@deprecated(reason: "...")` → 观察客户端调用量 → 确认无人使用后再删除**。

#### 10.4 可以为空的性质（Nullability）

> [!note] 核心考点（反直觉，高频考点）
> 大多数能识别 `null` 的类型系统提供"普通类型"和"可空版本"，且**默认情况下类型不包括 `null`，除非明确声明**。
> **但 GraphQL 类型系统中，默认情况下每个字段都可以为空。**

**为什么默认可空？** 因为在由**数据库和其他服务**支撑的联网服务中可能出现很多问题：

- 数据库可能会**宕机**；
- 异步操作可能会**失败**；
- 异常可能会被**抛出**。

→ 通过默认可空，以上任何原因都只会导致**该字段返回 `null`，而不是导致请求完全失败**。

**非空（non-null）变体的语义**：

- 保证客户端请求时该字段**永远不会返回 `null`**；
- **相反，如果发生错误，则上一个父级字段将为 `null`**（错误向上传播）。

> [!warning] 易错点：非空是"传染"的
> 把字段标成 `!` 意味着**错误会向上冒泡直到遇到第一个可空父字段**，可能导致整块子树变 `null`。
> 设计 schema 时务必自问：**"在所有可能导致错误的情况下，`null` 是否是该字段合理的返回值？"** 通常它是；**偶尔它不是** —— 那时才用非空。
> 实践建议：**输入参数（`$id: ID!`）大胆用非空**；**输出字段谨慎用非空**，尤其是对接下游不稳定服务时。

#### 10.5 分页

- 为长列表分页的功能**交给 API 设计者自行实现**。
- 通常字段返回长列表时，可接收参数 **`first`** 和 **`after`** 来指定列表的特定区域，其中 **`after` 是列表中每个值的唯一标识符**。
- 最终在具有功能丰富的分页的 API 设计中，衍生出一种称为 **"Connections"** 的最佳实践模式（详见「分页」一节）。

#### 10.6 服务器端的批处理与缓存

> [!note] 核心考点
> N+1 查询问题通常通过**批处理技术**解决：收集短时间内来自后端的**多个数据请求**，然后通过诸如 **Facebook 的 DataLoader** 等工具，将其**打包成单个请求**再发送到底层数据库或微服务。

```js
const DataLoader = require('dataloader');

const starshipLoader = new DataLoader(async (ids) => {
  const rows = await db.loadStarshipByIDs(ids);   // 1 次批量查询
  return ids.map(id => rows.find(r => r.id === id));
});

// 每个请求创建一份，挂到 context 上
const server = new ApolloServer({
  typeDefs, resolvers,
  context: () => ({ starshipLoader: new DataLoader(batchFn) })
});
```

> [!warning] 易错点
> DataLoader 有两把钥匙：**批处理（batching）** 与 **每请求缓存（per-request cache）**。
> 若把 loader 定义在**模块级/全局**，缓存会**跨请求共享 → 读到脏数据**。必须**每个请求新建实例放 `context`**。

### 11 通过 HTTP 提供服务

> [!abstract] 本节主线
> 客户端 ↔ 服务端的传输约定：**URI 和路由** + **HTTP 方法、标题和正文**。

#### 11.1 URI 和路由

| 对比 | REST | GraphQL |
|---|---|---|
| 核心概念 | **"资源"** | **实体图（entity graph）** |
| 实体寻址 | 通过 **URL** 识别 | **实体无法通过 URL 识别** |
| 端点 | 一组 URL，每个暴露一个资源 | **单个 URL / 入口端点**（通常为 `/graphql`） |
| 请求流向 | 按资源分散 | **所有 GraphQL 请求都应被导向此入口端点** |

> [!warning] 易错点
> 既然实体**不能通过 URL 识别**，那么在 GraphQL 世界里**给对象做全局标识**就必须靠另一套机制 —— 这就是后面「**全局对象识别**」要解决的问题（`Node` 接口 + `node(id:)` 根字段）。

#### 11.2 HTTP 方法、标题和正文

> [!note] 总要求
> GraphQL HTTP 服务器**应当能够处理 HTTP GET 和 POST 方法**。

##### 11.2.1 GET 请求

- 收到 HTTP GET 请求时，应当在 **`query` 查询字符串（query string）** 中指定 GraphQL 查询。

```http
GET /graphql?query={me{name}} HTTP/1.1
Host: example.com
```

- **查询变量**可作为 **JSON 编码的字符串**，发送到名为 **`variables`** 的附加查询参数中。
- 若查询**包含多个具名操作**，可用 **`operationName`** 查询参数控制应当执行哪一个。

```http
GET /graphql?query=query%20A%7Bme%7Bname%7D%7D%20query%20B%7Bme%7Bid%7D%7D&operationName=A
```

##### 11.2.2 POST 请求

标准的 GraphQL POST 请求应当使用 **`application/json`** 内容类型，并包含如下 JSON 编码的请求体：

```json
{
  "query": "query HeroName($episode: Episode) { hero(episode: $episode) { name } }",
  "operationName": "HeroName",
  "variables": { "episode": "JEDI" }
}
```

> `operationName` 和 `variables` 是**可选字段**；**仅当查询中存在多个操作时才需要 `operationName`**。

##### 11.2.3 建议额外支持的两种情况

| 情况 | 处理方式 |
|---|---|
| ① 存在 **`query` 查询字符串参数**（如上面的 GET 示例） | 应当**以与 HTTP GET 相同的方式**解析和处理（即使是 POST 请求） |
| ② 存在 **`application/graphql`** Content-Type 头 | 将 **HTTP POST 请求体内容视为 GraphQL 查询字符串** |

```bash
curl -X POST http://localhost:4000/graphql \
  -H 'Content-Type: application/graphql' \
  -d '{ me { name } }'
```

### 12 响应

> [!note] 核心考点：响应格式（必背）
> 无论使用任何方法发送查询和变量，**响应都应当以 JSON 格式在请求正文中返回**。
> 查询结果可能是**一些数据和一些错误**，应当用如下形式的 JSON 对象返回：

```json
{
  "data": { "hero": { "name": "R2-D2" } },
  "errors": [
    {
      "message": "Name for character with ID 1002 could not be fetched.",
      "locations": [{ "line": 4, "column": 5 }],
      "path": ["hero", "friends", 1, "name"]
    }
  ]
}
```

> [!warning] 两条硬性规则
> 1. **如果没有返回错误，响应中不应当出现 `"errors"` 字段**。
> 2. **如果没有返回数据**，则根据 GraphQL 规范，**只能在执行期间发生错误时才能包含 `"data"` 字段**。

> [!tip] 部分成功语义（GraphQL 的独门特性）
> `data` 与 `errors` **可以同时出现** —— 这代表**部分成功**：部分字段解析成功、部分失败（失败字段为 `null`）。这是 GraphQL 与 REST「要么 200 要么 500」最大的语义差异。客户端必须**同时处理两个键**，不能只看 `data`。

### 13 授权

> [!warning] 易错点（本节核心结论）
> 授权行为**应当在业务逻辑层实施**。把授权逻辑放在 **GraphQL 层是很吸引人的**，但不要这么做：

```js
// ❌ 反例：在每个 resolver 里重复授权
const resolvers = {
  Query: {
    users: (obj, args, context) => {
      if (!context.user.isAdmin) throw new ForbiddenError('no access');
      return context.db.getAllUsers();
    }
  }
};
```

**问题**：需要**把这段代码复制到服务中的每一个入口端点**；一旦**无法保证授权逻辑的完全同步，用户可能在使用不同的 API 时看到不同的数据**。

> [!note] 正解
> 通过确定授权的**唯一真实来源（single source of truth）**来避免这种情况 —— 即把授权下沉到**业务/领域层**，GraphQL 层只做**透传身份（context.user）**。
> 类比：GraphQL 只是**一个入口**，你的服务可能同时还有 REST、RPC、消息队列消费者；授权放在业务层才能保证**所有入口一致**。

### 14 分页

> [!abstract] 本节主线（GraphQL 最经典的 API 设计范式）
> 一个常见用例是**遍历对象集合之间的关系**。GraphQL 有多种展示方式，逐步演进：
> **复数（Plurals）→ 切片（Slicing）→ 分页和边（Pagination & Edges）→ 列表的结尾、计数以及连接（End-of-list, Counts, Connections）→ 完整的连接模型（Complete Connection Model）**。

#### 14.1 复数

暴露对象之间连接**最简单的方法**是返回一个**复数类型**的字段：

```graphql
{
  hero {
    name
    friends {
      name
    }
  }
}
```

> [!note] 局限
> 一次拿到**全部**朋友列表 —— 无法限制数量，也无法翻页。只适合**数量确定且很小**的关系。

#### 14.2 切片

客户希望能**指定想要获取的朋友数量**（比如只要前两个）：

```graphql
{
  hero {
    name
    friends(first: 2) {
      name
    }
  }
}
```

> [!question] 自测
> 即便只取前两个，我们**仍可能想要在列表中分页**：客户端拿到前两个朋友后，可能会发**第二个请求**要接下来的两个。**如何启用这个行为？** → 见 14.3。

#### 14.3 分页和边

**三种实现方式（要能对比复述）：**

| 方式 | 写法 | 说明 |
|---|---|---|
| ① **偏移分页** | `friends(first: 2, offset: 2)` | 请求列表中接下来的两个结果 |
| ② **ID 分页** | `friends(first: 2, after: $friendId)` | 请求上一次获取到的**最后一个朋友之后**的两个结果 |
| ③ **游标分页** | `friends(first: 2, after: $friendCursor)` | 从最后一项**获取一个游标**并用它来分页 |

> [!note] 核心结论（必背）
> 一般来说，**基于游标的分页是最强大的分页**。
> 特别当**游标是不透明的（opaque）**时，则可以通过为游标设置**偏移或 ID** 来实现基于偏移或基于 ID 的分页 —— 即**游标是超集**；并且**如果分页模型将来发生变化，使用游标可以提供额外的灵活性**。
> **提醒**：游标是**不透明的**，其格式**不应该被依赖**；**建议用 base64 编码它们**。

```graphql
{
  hero {
    name
    friends(first: 2, after: "Y3Vyc29yOjI=") {
      name
    }
  }
}
```

**新问题：如何从对象中获取游标？**

- 我们**不希望游标放在 `User` 类型上** —— 它是**连接的属性，而不是对象的属性**。
- 所以需要引入**一个新的间接层**：`friends` 字段应该给我们一个**边（edge）的列表**，**边同时具有游标和底层节点**。

```graphql
{
  hero {
    name
    friends(first: 2) {
      edges {
        cursor
        node {
          name
        }
      }
    }
  }
}
```

> [!warning] 易错点：偏移分页的坑
> `offset` 分页在**列表发生增删时会错位/漏数据**（第 2 页的起点漂移）。游标分页不受此影响。**生产环境优先游标**。

#### 14.4 列表的结尾、计数以及连接

**两个待解决问题：**

1. 如何知道**何时到达连接的结尾**？（否则必须一直查到收到**空列表**为止，多一次请求）
2. 如何知道**连接本身的附加信息**，例如 R2-D2 **有多少个朋友**？

**解法**：`friends` 字段返回一个**连接对象（connection object）**。连接对象拥有：

- 一个存放**边**的字段；
- 以及**其他信息**：如**总计数**和**有关下一页是否存在的信息**。

```graphql
{
  hero {
    name
    friendsConnection(first: 2, after: "Y3Vyc29yOjI=") {
      totalCount
      edges {
        cursor
        node {
          name
        }
      }
      pageInfo {
        hasNextPage
        hasPreviousPage
        startCursor
        endCursor
      }
    }
  }
}
```

> [!tip] 设计细节
> 我们也可能在 **PageInfo** 对象中包含 **`endCursor` 和 `startCursor`**。这样，如果**不需要边所包含的任何附加信息**，就**不需要查询边** —— 直接从 `pageInfo` 拿到分页所需的游标。
> 由此带来一个**可用性改进**：相比只暴露 `edges` 列表，还可以**额外暴露一个仅包含节点的专用列表**，以避免使用间接层：

```graphql
friendsConnection(first: 2) {
  pageInfo { hasNextPage endCursor }
  friends {          # 直接的节点列表，省掉 edges 这一层
    name
  }
}
```

#### 14.5 完整的连接模型

> [!note] 核心考点：采用 Connections 设计后获得的四种能力（必背）
> 1. **为列表分页**的能力；
> 2. 请求**有关连接本身的信息**的能力，如 **`totalCount`** 或 **`pageInfo`**；
> 3. 请求**有关边本身的信息**的能力，如 **`cursor`** 或 **`friendshipTime`**；
> 4. **改变后端如何实现分页**的能力 —— 因为用户**仅使用不透明的游标**。

> [!info] 动手建议（原文给出的实验）
> 在示例 schema 中有一个附加字段 **`friendsConnection`**，它暴露了上述所有概念。可以：
> 1. 把 `friendsConnection` 的 **`after` 参数移除**，观察分页如何受影响（回到第一页）；
> 2. 用连接上的 **`friends` 辅助字段**替换 `edges` 字段 —— 当适用于客户端时，可**直接访问朋友列表而无需额外的边这一层**。

> [!tip] 记忆锚点
> Connections 模型的三层结构：**Connection（连接）→ Edge（边）→ Node（节点）**，边上挂 `cursor`，连接上挂 `pageInfo` + `totalCount`。这是 **Relay Cursor Connections 规范**，也是 GitHub GraphQL API 的实际形态。

### 15 全局对象识别

> [!abstract] 本节主线
> **一致的对象访问**实现了**简单的缓存和对象查找**。为此客户端需要：**以 ID 请求对象的标准机制**；响应中 schema 需提供**提供这些 ID 的标准方式**。我们称它们为对象 **"节点"（node）**。

```graphql
{
  node(id: "4") {
    id
    ... on User {
      name
    }
  }
}
```

| 要点 | 说明 |
|---|---|
| 入口 | GraphQL schema 允许通过**根查询对象上的 `node` 字段**获取**任何**对象 |
| 返回类型 | 返回的对象符合 **"Node" 接口** |
| 可缓存 | 可以**安全地从响应中提取 `id` 字段**，通过缓存和重新获取**存储以供重用** |
| 类型化 | 客户端可使用**接口片段**提取符合 Node 接口的特定类型信息（本例为 `User`） |

#### 15.1 保留类型

> [!note] 核心考点
> 与此规范兼容的 GraphQL 服务端**必须保留某些类型和类型名称**，以支持一致的对象标识模型。规范为以下类型创建了准则：
> 1. 一个名为 **`Node`** 的**接口**；
> 2. 根查询类型上的 **`node` 字段**。

#### 15.2 Node 接口

- 服务端**必须提供一个名为 `Node` 的接口**。
- 该接口**必须有且仅有一个名为 `id` 的字段**，该字段返回**非空的 ID**（`ID!`）。

```graphql
interface Node {
  id: ID!
}
```

> [!warning] 易错点
> `id` 应当是该对象的**全局唯一标识符**，并且**只要给出这个 id，服务端就应该能够重新获取该对象**。
> 注意是**全局唯一**，不是"表内唯一" —— 所以实践中 id 通常是 `base64("TypeName:localId")` 的形式，如 `User:4` → `VXNlcjo0`。

#### 15.3 内省（Node 接口的内省）

正确实现上述接口的服务端将**接受如下内省查询**，并返回提供的响应：

```graphql
query {
  __type(name: "Node") {
    name
    kind
    fields {
      name
      type {
        kind
        ofType {
          name
          kind
        }
      }
    }
  }
}
```

```json
{
  "__type": {
    "name": "Node",
    "kind": "INTERFACE",
    "fields": [
      {
        "name": "id",
        "type": { "kind": "NON_NULL", "ofType": { "name": "ID", "kind": "SCALAR" } }
      }
    ]
  }
}
```

#### 15.4 Node 根字段

- 服务端**必须提供一个名为 `node` 的根字段**，**返回 `Node` 接口**。
- 该根字段**必须有且仅有一个参数**，即名为 **`id`** 的**非空 ID**（`id: ID!`）。

> [!note] 往返一致性（round-trip）
> 如果一个查询返回的对象**实现了 `Node`**，那么当把服务端在 `Node` 的 `id` 字段中返回的值**作为 `id` 参数传给 `node` 根字段**时，该根字段**应该重新获取相同的对象**。

> [!warning] 易错点：并非总能成功
> 服务端**必须尽最大努力**获取此数据，但**并非总能成功**。例如：服务端返回了一个带有效 id 的 `User`，但当用 `node` 根字段重新获取时，**该用户的数据库可能不可用，或者用户可能已删除账户**。
> **在这种情况下，查询该字段的结果应为 `null`** —— 这是**合法的**，不是错误。

#### 15.5 内省（node 根字段的内省）

正确实现上述需求的服务端将接受如下内省查询，并返回包含所提供响应的响应：

```graphql
query {
  __type(name: "Query") {
    fields {
      name
      type { name kind }
      args { name type { kind ofType { name kind } } }
    }
  }
}
```

> 响应中应能看到 `node` 字段、其返回类型 `Node`（INTERFACE），以及唯一参数 `id`（`NON_NULL` → `ID`）。

#### 15.6 字段稳定性（Field stability）

> [!note] 核心考点（两条规则 + 递归定义）
> **规则 1（对象相等）**：如果一个查询中出现**两个对象**，并且**都使用相同的 ID 来实现 Node**，则这两个对象**必须相等**。
> **规则 2（字段相等）**：如果在两个对象上都查询了一个字段，则**第一个对象上查询该字段的结果必须等于第二个对象上查询该字段的结果**。

**"相等"的递归定义：**

| 字段返回类型 | 相等性定义 |
|---|---|
| **标量** | 定义为**该标量的相等性** |
| **枚举** | 定义为**两个字段都返回相同的枚举值** |
| **对象** | **按上述方法递归定义相等性** |

> [!tip] 为什么重要
> 字段稳定性是**客户端规范化缓存（normalized cache）成立的前提**：Relay / Apollo 用 `id` 作为缓存主键，把同一对象在响应中出现的多份数据**合并成一份**。若服务端不满足字段稳定性，客户端就会出现"同一对象在不同页面显示不一致"的诡异 bug。

---

## 第二篇 Spring for GraphQL

> [!abstract] 本篇主线
> Spring for GraphQL 的 **Server Transports（服务端传输层）**：**HTTP** 传输、`application/graphql-response+json` 媒体类型、**文件上传**（graphql-multipart-request-spec）与 **Interception（拦截链）**。

### 16 Server Transports

#### 16.1 HTTP

> [!note] 核心考点
> 1. **`GraphQlHttpHandler`** 处理 **GraphQL over HTTP** 请求，并**委托给拦截链（Interception chain）**执行请求。
> 2. 请求**必须使用 HTTP POST**，内容类型为 **`application/json`**，GraphQL 请求详情以 **JSON 形式放在请求体中**（正如 *GraphQL over HTTP* 规范草案所定义）。
> 3. **默认且首选**的媒体类型是 **`application/graphql-response+json`**，但**也支持 `application/json`**。

```java
@RestController
public class GraphQlController {
    @PostMapping(path = "/graphql",
                 consumes = MediaType.APPLICATION_JSON_VALUE,
                 produces = "application/graphql-response+json")
    public ResponseEntity<Object> graphql(@RequestBody Map<String, Object> body) {
        ...
    }
}
```

> [!warning] 易错点
> 规范推荐的新媒体类型是 **`application/graphql-response+json`**（带 `-response+`），不要写成 `application/graphql+json`。它相比 `application/json` 的好处是：**客户端能据此判断响应一定是 GraphQL 响应**（即使 HTTP 状态码非 2xx），从而安全解析 `errors`。

#### 16.2 File Upload（文件上传）

> [!note] 核心考点
> 1. GraphQL **作为协议专注于文本数据的交换**，这**不包括二进制数据**（如图片）。
> 2. 但存在一个**独立的、非正式的 `graphql-multipart-request-spec`**，允许 **GraphQL over HTTP 上传文件**。
> 3. 若想在应用中使用该规范，可以通过库 **`multipart-spring-graphql`** 实现。

```http
POST /graphql HTTP/1.1
Content-Type: multipart/form-data; boundary=---abc

-----abc
Content-Disposition: form-data; name="operations"

{ "query": "mutation($file: Upload!) { upload(file: $file) }", "variables": { "file": null } }
-----abc
Content-Disposition: form-data; name="map"

{ "0": ["variables.file"] }
-----abc
Content-Disposition: form-data; name="0"; filename="a.png"
Content-Type: image/png

<binary>
-----abc--
```

> [!tip] 三部分约定（multipart 规范）
> **`operations`**（JSON 请求体，file 变量置 null）+ **`map`**（文件槽位到变量路径的映射，如 `{"0": ["variables.file"]}`）+ **`0`/`1`/...**（真实二进制 part）。
> 上传需声明自定义标量 **`scalar Upload`**。

#### 16.3 Interception（拦截）

> [!note] 核心考点
> **服务端传输层允许在调用 GraphQL Java 引擎处理请求之前和之后拦截请求。**

##### 16.3.1 `WebGraphQlInterceptor`

**HTTP 和 WebSocket 传输**会调用一条由 **0 个或多个 `WebGraphQlInterceptor`** 组成的链，后接一个 **`ExecutionGraphQlService`**（由它调用 GraphQL Java 引擎）。

调用链：

```
HTTP/WebSocket Request
   └─► WebGraphQlInterceptor #1 ─► #2 ─► ... ─► ExecutionGraphQlService ─► GraphQL Java engine
                                                        │
                                                        ▼
                                              ExecutionResult（沿链反向返回，可被各层修改）
```

**`WebGraphQlInterceptor` 允许应用做以下四件事：**

| # | 能力 |
|---|---|
| ① | **检查 HTTP 请求详情**（Check HTTP request details） |
| ② | **定制 `graphql.ExecutionInput`** |
| ③ | **添加 HTTP 响应头**（Add HTTP response headers） |
| ④ | **定制 `graphql.ExecutionResult`** |

**示例一：拦截器把 HTTP 请求头透传给 `DataFetcher`**

```java
class RequestHeaderInterceptor implements WebGraphQlInterceptor {
    @Override
    public Mono<WebGraphQlResponse> intercept(WebGraphQlRequest request, Chain chain) {
        String value = request.getHeaders().getFirst("myHeader");
        request.configureExecutionInput((executionInput, builder) ->
                builder.graphQLContext(Collections.singletonMap("myHeader", value)).build());
        return chain.next(request);
    }
}

// 在 DataFetcher 中取出
@QueryMapping
public String hello(GraphQLContext context) {
    return context.get("myHeader");
}
```

**示例二：反向 —— 拦截器访问 controller 放入 `GraphQLContext` 的值**

```java
class ResponseHeaderInterceptor implements WebGraphQlInterceptor {
    @Override
    public Mono<WebGraphQlResponse> intercept(WebGraphQlRequest request, Chain chain) {
        return chain.next(request).doOnNext(response -> {
            String value = response.getExecutionInput().getGraphQLContext().get("myKey");
            response.getResponseHeaders().add("myHeader", value);
        });
    }
}
```

> [!warning] 易错点：拦不到的错误
> **`WebGraphQlHandler` 可以修改 `ExecutionResult`**，例如**检查并修改在执行开始之前抛出的请求验证错误** —— 这类错误**无法用 `DataFetcherExceptionResolver` 处理**。
> 原因很清楚：**验证发生在执行之前**，此时根本没有 `DataFetcher` 被调用，异常解析器自然无从介入。**要统一处理"校验类错误"，只能在 `WebGraphQlInterceptor` 层做。**

> [!tip] 与「授权」一节的呼应
> 官方建议授权下沉业务层，但**身份透传**（从 HTTP header 取 token → 放入 `GraphQLContext` → 供 `DataFetcher` 使用）正是 `WebGraphQlInterceptor` 的典型职责。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. GraphQL 的两句话定义是什么？为什么说它**不与任何数据库绑定**？
> 2. 顶层三组件（Query / Mutation / Subscription）与底层三组件（查询解析器 / 执行器 / 数据源）分别是什么？
> 3. REST 的五个典型痛点是什么？Overfetching 与 Underfetching 分别指什么？
> 4. GraphQL 规范的四大组成部分是什么？各自的实现原理一句话概括。
> 5. 客户端 POST 请求体的三个字段是什么？哪些是可选的？`operationName` 何时必填？
> 6. 三个元字段 `__schema` / `__type` / `__typename` 各自的作用？`__typename` 是谁注入的？
> 7. graphql-js 的校验四步是什么？`validateSchema` 与 `graphql.validate` 分别校验什么？
> 8. 执行阶段五步的顺序是什么？Coercing Variable Values 只作用于什么？
> 9. 为什么需要**别名**？不用别名会遇到什么冲突？
> 10. 变量使用的"三件事"是什么？变量能被声明成哪三种类型？
> 11. 两个核心指令 `@include(if:)` 与 `@skip(if:)` 的语义？
> 12. **查询字段并行、变更字段串行**——这条铁律为什么能避免 `incrementCredits` 的竞态？
> 13. 接口（Interface）与联合类型（Union）的三点区别？Union 的成员能否是接口？
> 14. `[String]` / `[String!]` / `[String]!` / `[String!]!` 四种写法的合法性差异？
> 15. 输入类型（input）的三条限制是什么？
> 16. resolver 的 4 个入参分别是什么？`context` 为什么必须每请求新建 DataLoader？
> 17. 什么叫"标量强制"？枚举内部用数字 4/5/6，客户端 JSON 里收到的是什么？
> 18. 结果的组装规则是什么？为什么说"响应形状 = 查询形状"？
> 19. 为什么 GraphQL 默认每个字段可空？把字段标成 `!` 后错误如何传播？
> 20. 为什么 GraphQL 可以做到**无版本 API**？什么叫破坏性变更？
> 21. Connections 模型的三层结构是什么？为什么游标分页优于 offset 分页？游标为什么建议 base64？
> 22. `pageInfo` 里通常有哪些字段？什么情况下可以不用查 `edges`？
> 23. Node 接口的硬性要求是什么？`node(id:)` 根字段的往返一致性指什么？取不到时应返回什么？
> 24. 字段稳定性的两条规则是什么？相等性对标量/枚举/对象分别如何定义？
> 25. 授权为什么不能放在 GraphQL 层？"唯一真实来源"指什么？
> 26. Spring for GraphQL 首选的媒体类型是什么？文件上传用的是哪个非正式规范与库？
> 27. `WebGraphQlInterceptor` 能做哪四件事？为什么**请求验证错误**不能用 `DataFetcherExceptionResolver` 处理？

> [!tip] 高频陷阱速记
> - `Int` 是 **32 位**，BIGINT 必须转 String；
> - 输入类型用 `input`，**不能**用 `type`；
> - `__typename` 在联合类型查询里**几乎是必需的**；
> - DataLoader **必须每请求一个实例**，否则跨请求污染；
> - `data` 与 `errors` **可同时出现**（部分成功）；
> - 非空字段出错会**向上冒泡**到第一个可空父字段。

## 相关笔记

- **Schema**
- [[GraphQL]]
- [[REST]]
- **AST**
- **DataLoader**
- **N+1 查询**
- **游标分页**
- **自省 Introspection**
- **类型系统**
- [[Spring Boot]]
- [[HTTP]]
- [[JSON]]
- **Apache Flume**
- [[Kubernetes]]



