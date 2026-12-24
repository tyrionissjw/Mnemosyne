---
title: "Introduction to GraphQL"
source: "664c2ec27e531b41.txt"
author: ""
tags:
  - GraphQL
  - API设计
  - 前后端解耦
  - 教程
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 1192
---

# Introduction to GraphQL

> [!abstract] 全文主线
> 一篇 GraphQL 入门文，按"为什么 → 术语 → schema 定义 → Java 实现"展开：
> **① `1.` 概述**（GraphQL 是**查询语句**，用直观灵活的语法构建客户端程序；REST 需访问多个 endpoint，**GraphQL 一个 URL 完成**；**返回值由调用者声明**——通过预定义 **Schema** 与 **Type** 实现）→ **② `2.` 基本术语**（`2.1` **Schema Loading**：两种方式加载 schema）→ **③ `3.` IDL**（**Interface Definition Language** 是指定 schema 最简单的方式）→ **④ `4.` GraphQL-java**（`4.1` 注解、`4.2` 依赖、`4.3` 实现：POJO → schema → query/mutation resolver → 用 **Ratpack** 做 HTTP）。
> 一句话记忆：**GraphQL 的核心价值是"返回值从静态变动态"——后端定义 Schema/Type，前端声明要什么字段；Java 侧用 `graphql-java-annotations` 把 POJO 与 Resolver 映射成 schema。**

> [!info] 原文结构说明
> 语料保留了编号 `1 / 2 / 2.1 / 3 / 4 / 4.1 / 4.2 / 4.3` 与要点文字，**示例代码与 payload 在抽取中丢失**。
> 本笔记**逐节展开、不合并编号**；缺失内容按该标题下的标准形态补出并统一用 `> [!note] 补充` 标注；原文的核心论述（REST 的两种补救方式、三端共用接口的敏感性）原样保留。

**目录**

| 编号 | 主题 | 一句话 |
|---|---|---|
| 1 | 概述 | 查询语句；**一个 URL** 完成查询；**返回值由调用者声明** |
| 2 | Basic GraphQL Nomenclature | 基本术语 |
| 2.1 | Schema Loading | **两种方式**加载 schema 到 server |
| 3 | Interface Definition Language | **IDL** 是指定 schema 最简单的方式 |
| 4 | GraphQL-java | Java 实现 |
| 4.1 / 4.2 / 4.3 | 注解 / 依赖 / 实现 | POJO → schema → query/mutation |

---

### 1 概述

> [!note] 原文要点（原样保留，逐条）
> **GraphQL 是一个查询语句，用于基于直观灵活的语法构建客户端程序。**
> **对于传统的 REST API 客户端，如果需要查询一组数据，需要访问不同的 endpoint。当使用 GraphQL server 时，查询一组数据通常可以在一个 URL 完成，客户端可以请求一组数据通过发送一个查询字符串。**

| 要素 | 说明 |
|---|---|
| 本质 | **查询语句（query language）** |
| 目的 | 基于**直观、灵活的语法**构建客户端程序 |
| 与 REST 的对比 ① | REST：查一组数据需**访问不同的 endpoint** |
| 与 REST 的对比 ② | GraphQL：查询一组数据通常**可以在一个 URL 完成** |
| 请求形式 | 客户端**发送一个查询字符串（query string）**来请求一组数据 |

#### REST 的痛点：返回值是"静态"的

> [!note] 原文要点（原样保留）
> **我们在使用 REST 接口时，接口返回的数据格式、数据类型都是后端预先定义好的，如果返回的数据格式并不是调用者所期望的，作为前端的我们可以通过以下两种方式来解决问题：**
> **① 和后端沟通，改接口（更改数据源）。**
> **② 自己做一些适配工作（处理数据源）。**
> **一般如果是个人项目，改后端接口这种事情可以随意搞，但是如果是公司项目，改后端接口往往是一件比较敏感的事情，尤其是对于三端（web、android、ios）公用同一套后端接口的情况。大部分情况下，均是按第二种方式来解决问题的。**

| 问题 | 说明 |
|---|---|
| REST 的现实 | **接口返回的数据格式、数据类型都是后端预先定义好的** |
| 不匹配时怎么办 | ① **和后端沟通改接口**（改数据源）；② **自己做适配**（处理数据源） |
| 为什么常选 ② | **公司项目改后端接口比较敏感，尤其三端（web / android / ios）公用同一套后端接口时**；**大部分按第二种方式解决** |
| ② 的代价 | 前端要做大量适配代码；**冗余字段浪费带宽**、**字段不足要再发请求** |

**两条路线的成本对比**：

| 路线 | 成本 | 副作用 |
|---|---|---|
| ① 改后端接口 | **沟通成本高、排期长**、影响三端 | 改一个端的需求可能破坏另两个端 |
| ② 前端适配 | 前端**重复劳动**、**过度获取**（over-fetching）或**获取不足**（under-fetching） | 代码腐化 |

#### GraphQL 的解法：返回值从静态变动态

> [!note] 核心考点（原文结论，必背）
> **如果接口的返回值可以通过某种手段，从静态变为动态——即调用者来声明接口返回什么数据——很大程度上可以进一步解耦前后端的关联。**
> **在 GraphQL 中，我们通过预先定义一张 Schema 和声明一些 Type 来达到上面提及的效果。**

| 要素 | 说明 |
|---|---|
| 目标 | 返回值**从静态变为动态** |
| 含义 | **调用者来声明接口返回什么数据** |
| 收益 | **进一步解耦前后端的关联** |
| 实现方式 | **预先定义一张 Schema，并声明一些 Type** |

> [!note] 核心结论：Schema 是"契约"，Query 是"选择"
> - **后端**定义 **Schema + Type**（有哪些数据、什么类型、什么关系）→ 这是**能力边界**。
> - **前端**写 **Query**（要哪些字段）→ 这是**按需选择**。
> - 结果：**同一套后端接口，三端各取所需，互不干扰**——正好解决原文"三端共用一套接口"的痛点。

**REST vs GraphQL 全景对比**：

| 维度 | REST | GraphQL |
|---|---|---|
| 端点 | **多个 endpoint** | **一个 URL** |
| 返回结构 | **后端固定** | **客户端声明** |
| 过度获取 | 常见（拿到一堆用不到的字段） | **无**（只要什么给什么） |
| 获取不足 | 需**多次请求**（N+1 往返） | **一次请求**取全 |
| 版本管理 | 常见 `/v1` `/v2` | 靠 schema 演进（**废弃字段**） |
| 缓存 | **HTTP 缓存天然可用** | 需自己设计（常按 query 缓存） |
| 学习成本 | 低 | 较高（schema、resolver、N+1 问题） |

> [!warning] 易错点
> GraphQL 是**查询语言 + 运行时**，**不是数据库**，也**不要求后端换成图数据库**——它可以架在任意数据源（REST、DB、微服务）之上。
> 另外"一个 URL"不等于"一个请求搞定所有事"——复杂查询仍可能触发后端多次取数（**N+1 问题**，需 DataLoader 解决）。

---

### 2 Basic GraphQL Nomenclature（命名）

> [!info] 说明
> 原文仅有 `2. Basic GraphQL Nomenclature(命名)` / "基本术语" 标题，**术语清单在抽取中丢失**。以下为复习用补全。

> [!note] 补充：GraphQL 核心术语

| 术语 | 含义 |
|---|---|
| **Schema** | **类型系统的完整描述**：有哪些类型、字段、关系，以及可执行的 query/mutation。是**前后端的契约** |
| **Type** | 数据类型。内置标量：`Int`、`Float`、`String`、`Boolean`、`ID`；自定义 `type`、`interface`、`union`、`enum`、`input` |
| **Field** | 类型上的字段（如 `User.name`） |
| **Query** | **读操作**的入口类型 |
| **Mutation** | **写操作**（增/改/删）的入口类型 |
| **Subscription** | **订阅**（长连接推送） |
| **Resolver** | **字段的取值函数**——告诉服务端这个字段的数据从哪来 |
| **Query String / Document** | 客户端发送的查询文本 |
| **Variable** | 查询中的参数占位（`$id`） |
| **Fragment** | 可复用的字段片段 |
| **Introspection** | **自省**：客户端可查询 schema 本身（GraphQL Playground 靠它工作） |
| **Nullable** | 字段默认可空；`!` 表示非空（`String!`） |

```graphql
# 补充：一个最小 schema 示例
type User {
  id: ID!
  name: String!
  email: String
  posts: [Post!]!        # 非空列表，元素非空
}

type Query {
  user(id: ID!): User
  users: [User!]!
}

type Mutation {
  createUser(name: String!, email: String): User!
}
```

> [!note] 核心考点：三种根类型
> **Query（读）/ Mutation（写）/ Subscription（订阅）**——所有操作都挂在它们下面。

#### 2.1 Schema Loading

> [!note] 原文要点（原样保留）
> **有两种方式将 schema 加载到 GraphQL server。**

| 方式 | 说明 |
|---|---|
| ① **IDL / SDL 优先（schema-first）** | 先写 `.graphqls` 文件（schema 文本），运行时**读取并解析**该文件，再绑定 DataFetcher |
| ② **代码优先（code-first / 注解驱动）** | 用**注解标注 Java 类**（`@GraphQLName` 等），由库**从代码生成 schema**（**本文第 4 节采用的方式**） |

```java
// 补充：方式① —— 从 IDL 文件加载
SchemaParser schemaParser = new SchemaParser();
TypeDefinitionRegistry registry = schemaParser.parse(new File("schema.graphqls"));

RuntimeWiring wiring = RuntimeWiring.newRuntimeWiring()
        .type("Query", b -> b.dataFetcher("users", usersFetcher))
        .build();

GraphQLSchema schema = new SchemaGenerator().makeExecutableSchema(registry, wiring);
```

```java
// 补充：方式② —— 从注解生成（本文第 4 节）
GraphQLSchema schema = new GraphQLAnnotations().generateSchema(SchemaUtils.Query.class);
```

> [!note] 核心考点
> **两种方式各有取舍**：
> | 方式 | 优点 | 缺点 |
> |---|---|---|
> | **IDL 优先** | schema 清晰可读、**与语言无关**、便于前后端协作与版本管理 | 需要**手工绑定**每个 DataFetcher（样板代码多） |
> | **代码优先（注解）** | **零样板**，改 Java 类即改 schema | schema 散落在代码里，可读性差 |
>
> 本文第 4 节走的是**代码优先**（`graphql-java-annotations`）。

---

### 3 Interface Definition Language

> [!note] 原文要点（原样保留）
> **IDL 是最简单的方式去指定 GraphQL schema。**

| 要点 | 说明 |
|---|---|
| 全称 | **Interface Definition Language**（也常称 **SDL / Schema Definition Language**） |
| 作用 | **指定 GraphQL schema** |
| 地位 | **最简单的方式**（原文明确） |

```graphql
# 补充：IDL 定义的 schema
schema {
  query: Query
  mutation: Mutation
}

type User {
  id: ID!
  name: String!
  age: Int
}

type Query {
  users: [User!]!
  user(id: ID!): User
}

type Mutation {
  createUser(name: String!, age: Int): User!
  deleteUser(id: ID!): Boolean!
}
```

**IDL 语法要点**（补充）：

| 语法 | 含义 |
|---|---|
| `type X { ... }` | 定义对象类型 |
| `String` / `Int` / `Float` / `Boolean` / `ID` | 内置标量 |
| `!` | **非空**（`String!`） |
| `[T]` | 列表（`[User]`） |
| `[T!]!` | 非空列表，元素非空 |
| `input X { ... }` | **输入类型**（用于 mutation 参数） |
| `interface` / `union` / `enum` | 抽象类型 / 联合 / 枚举 |
| `"""..."""` | 描述（文档） |

> [!note] 核心考点
> IDL 之所以"最简单"，是因为它**独立于任何编程语言**——一份 `.graphqls` 文件，Java、Node、Go 服务端都能读，前端也能直接看懂并生成类型（如 TypeScript 类型生成）。

---

### 4 GraphQL-java

> [!tip] 本节定位
> Java 生态的实现。本文走**注解驱动（代码优先）**路线，用 **Ratpack** 做 HTTP 层。

#### 4.1 GraphQL-java Annotations

> [!info] 说明
> 原文仅有标题（内容在抽取中丢失）。以下为复习用补全。

```java
// 补充：常用注解
@GraphQLName("user")              // ① 指定该类型/字段在 GraphQL schema 中的名字
@GraphQLDescription("用户实体")    // 描述（出现在 introspection 里）
@GraphQLNonNull                   // 非空（对应 IDL 的 !）
@GraphQLIgnore                    // 排除该字段，不进 schema
@GraphQLQuery(name = "users")     // 该方法作为 query 字段
@GraphQLMutation(name = "createUser")  // 该方法作为 mutation 字段
@GraphQLArgument(name = "id")     // 参数名
```

> [!note] 核心考点：本文明确用到的两个 `@GraphQLName`
> | 用法 | 值 | 作用 |
> |---|---|---|
> | **`@GraphQLName("user")`** | 标在 **POJO 类**上 | **表示这个类是由 GraphQL 映射的**（原文明确） |
> | **`@GraphQLName(SchemaUtils.Query)`** | 标在查询类上 | **用于定义 query 操作**（原文明确） |
> | **`@GraphQLName(SchemaUtils.MUTATION)`** | 标在变更类上 | **用于定义 mutation 操作**（原文明确） |

#### 4.2 Dependencies

```xml
<!-- 补充：graphql-java 核心 -->
<dependency>
    <groupId>com.graphql-java</groupId>
    <artifactId>graphql-java</artifactId>
    <version>21.3</version>
</dependency>

<!-- 注解支持（本文 4.1 使用） -->
<dependency>
    <groupId>com.graphql-java</groupId>
    <artifactId>graphql-java-annotations</artifactId>
    <version>8.3</version>
</dependency>

<!-- HTTP 层：本文使用 Ratpack -->
<dependency>
    <groupId>io.ratpack</groupId>
    <artifactId>ratpack-core</artifactId>
    <version>1.9.0</version>
</dependency>
```

#### 4.3 Implementation

> [!note] 原文要点（原样保留，逐条）
> **Eg：一个简单的 API 提供 CRUD。**
> **首先，定义 POJO。**
> **`@GraphQLName("user")` 表示这个类是由 GraphQL 映射的。**
> **创建一个 schema，它用于组织 query 和 mutation。**
> **接下来使用 HTTP 库去管理 GraphQL 的 Resolver 特性（服务端代码）。**
> **`Handler` 是我们使用的 HTTP 库（Ratpack）的类。**
> **下面的类支持查询操作，它用于从服务端获取数据到客户端，也是服务端类。**
> **这里的 `getUsers` 是 `Handler` 类的 `getUsers()` 方法。**
> **`@GraphQLName(SchemaUtils.Query)` 用于定义 query 操作。**
> **类似 `UserQuery`，创建 `UserMutation`，用于管理更新操作，服务端类。**
> **`@GraphQLName(SchemaUtils.MUTATION)` 用于定义 mutation 操作。**
> **可使用如下 payload 去测试服务端。**
> **For the CREATE operation:** / **For the RETRIEVE operation:**（payload 在抽取中丢失）

**① 定义 POJO**

```java
// 补充：POJO
@GraphQLName("user")                     // ① 表示这个类是由 GraphQL 映射的
@GraphQLDescription("A user entity")
public class User {
    @GraphQLName("id")   private String id;
    @GraphQLName("name") private String name;
    @GraphQLName("email") private String email;
    // getters / setters
}
```

**② 创建 schema（组织 query 与 mutation）**

```java
// 补充：创建 schema，用于组织 query 和 mutation
GraphQLSchema schema = GraphQLSchema.newSchema()
        .query(GraphQLObjectType.newObject()
                .name("Query")
                .field(f -> f.name("users")
                             .type(new GraphQLList(userType))
                             .dataFetcher(env -> userRepo.findAll()))
                .build())
        .mutation(GraphQLObjectType.newObject()
                .name("Mutation")
                .field(f -> f.name("createUser")
                             .type(userType)
                             .argument(a -> a.name("name").type(GraphQLString))
                             .dataFetcher(env -> userRepo.save(...)))
                .build())
        .build();

GraphQL graphQL = GraphQL.newGraphQL(schema).build();
```

**③ Query 类（读操作）**

```java
// 补充：查询类 —— 从服务端获取数据到客户端
@GraphQLName(SchemaUtils.Query)          // ★ 用于定义 query 操作
public class UserQuery implements Handler {     // Handler 是 Ratpack 的类

    @GraphQLQuery(name = "users")
    public List<User> getUsers() {       // 这里的 getUsers 是 Handler 类的 getUsers() 方法
        return userRepository.findAll();
    }

    @Override
    public void handle(Context ctx) throws Exception {
        // Ratpack 的 HTTP 处理逻辑：解析请求中的 GraphQL 查询并执行
    }
}
```

| 要点 | 说明 |
|---|---|
| 注解 | **`@GraphQLName(SchemaUtils.Query)`** —— **用于定义 query 操作** |
| 作用 | **支持查询操作，用于从服务端获取数据到客户端** |
| 类的性质 | **服务端类** |
| HTTP 集成 | 实现 Ratpack 的 **`Handler`** 接口 |
| 方法 | **`getUsers`**（`Handler` 类的 `getUsers()` 方法） |

**④ Mutation 类（写操作）**

```java
// 补充：变更类 —— 管理更新操作
@GraphQLName(SchemaUtils.MUTATION)       // ★ 用于定义 mutation 操作
public class UserMutation implements Handler {   // 同样是服务端类

    @GraphQLMutation(name = "createUser")
    public User createUser(@GraphQLArgument(name = "name") String name,
                           @GraphQLArgument(name = "email") String email) {
        return userRepository.save(new User(name, email));
    }

    @Override
    public void handle(Context ctx) throws Exception { ... }
}
```

| 对比 | **UserQuery** | **UserMutation** |
|---|---|---|
| 注解 | **`@GraphQLName(SchemaUtils.Query)`** | **`@GraphQLName(SchemaUtils.MUTATION)`** |
| 用途 | **查询**（读） | **管理更新操作**（写：增/改/删） |
| 对应 GraphQL 根类型 | `Query` | `Mutation` |
| 性质 | 服务端类 | 服务端类（**类似 UserQuery**） |

**⑤ 测试 payload**

```graphql
# 补充：CREATE 操作（Mutation）
mutation {
  createUser(name: "Alice", email: "alice@example.com") {
    id
    name
    email
  }
}
```

```graphql
# 补充：RETRIEVE 操作（Query）
query {
  users {
    id
    name
    email
  }
}
```

```bash
# 补充：用 curl 测试
curl -X POST http://localhost:5050/graphql \
  -H 'Content-Type: application/json' \
  -d '{"query":"{ users { id name email } }"}'
```

> [!note] 核心考点：Query 与 Mutation 的分工
> | 操作 | 根类型 | 注解常量 | 语义 |
> |---|---|---|---|
> | **读** | `Query` | **`SchemaUtils.Query`** | 从服务端**获取**数据到客户端 |
> | **写** | `Mutation` | **`SchemaUtils.MUTATION`** | **管理更新**操作 |
>
> 二者在本文是**两个独立的类**，各自实现 Ratpack 的 `Handler`。

> [!warning] 易错点
> ① 忘了在 POJO 上加 `@GraphQLName("user")` → 该类**不出现在 schema 中**，查询时报错 "Cannot query field"。
> ② query 与 mutation **混淆**（把写操作放进 Query 类）→ 语义错误（GraphQL 规范上 Query 应为只读、可缓存）。
> ③ Resolver 里返回 null 但 schema 声明为**非空**（`!`）→ 响应报错。
> ④ **N+1 问题**：`users { posts { ... } }` 会导致每个 user 查一次 posts——需用 **DataLoader** 批量加载。

> [!question] 自测
> 1. GraphQL 相对 REST 的两个核心改进？
> 2. 返回值"从静态变动态"靠什么实现？
> 3. 三端共用接口时 REST 的痛点？
> 4. 加载 schema 的两种方式？
> 5. IDL 的地位与优点？
> 6. `@GraphQLName("user")` 标在谁身上？含义？
> 7. query 与 mutation 分别用什么注解常量？
> 8. Handler 来自哪个库？
> 9. 什么情况下会出现 N+1 问题？如何缓解？

---

## 补充 A：核心 API 速查表

> [!note] 补充
> 以下速查表为**语料之外的结构化补充**，用于把散落在正文里的概念收敛成可速记的清单。凡未在原文出现的条目均属通用知识补充，请与"原文要点（原样保留）"区分。

### A1 类型系统速查

| 类别 | 写法 | 说明 |
|---|---|---|
| 标量 | `Int` `Float` `String` `Boolean` `ID` | **内置标量**，`ID` 序列化为 String 但语义是唯一标识 |
| 非空 | `T!` | schema 保证不为空；Resolver 返回 `null` 会**报错** |
| 列表 | `[T]` | 元素可空、列表本身可空 |
| 双重非空 | `[T!]!` | 列表非空且元素非空 |
| 对象 | `type X { ... }` | 自定义类型 |
| 输入 | `input X { ... }` | **只能用于参数**（mutation 的入参不能用 `type`） |
| 接口 | `interface X { ... }` | 抽象类型，供 `implements` |
| 联合 | `union X = A \| B` | 只能是**对象类型**，不能是标量/接口 |
| 枚举 | `enum X { A B }` | 固定取值集合 |

### A2 操作类型速查

| 操作 | 关键字 | 语义 | 本文对应 |
|---|---|---|---|
| **读** | `query` | 获取；**可缓存、可并行** | `UserQuery` / `SchemaUtils.Query` |
| **写** | `mutation` | 变更；**串行执行** | `UserMutation` / `SchemaUtils.MUTATION` |
| **订阅** | `subscription` | 长连接推送 | 本文未涉及 |

> [!warning] 易错点
> **Mutation 的字段按序串行执行**（避免竞态）；**Query 的字段可以并行**——这是规范层面的差异，不要靠"约定"理解。
> 另外：查询关键字可以省略（`{ users { id } }` 等价于 `query { users { id } }`），但 **mutation 不能省略**关键字。

### A3 graphql-java 关键类速查

| 类 | 作用 | 典型用法 |
|---|---|---|
| `GraphQLSchema` | **schema 的运行时表示** | `GraphQLSchema.newSchema().query(...).mutation(...).build()` |
| `GraphQL` | **执行入口** | `GraphQL.newGraphQL(schema).build()` |
| `ExecutionResult` | 执行结果 | `graphQL.execute(queryString)` |
| `DataFetcher<T>` / `DataFetchingEnvironment` | **字段取值器**（Resolver） | `env -> repo.findAll()` |
| `TypeDefinitionRegistry` | IDL 解析产物 | `new SchemaParser().parse(file)` |
| `RuntimeWiring` | **IDL → DataFetcher 的绑定** | `.type("Query", b -> b.dataFetcher("users", f))` |
| `SchemaGenerator` | 合成可执行 schema | `makeExecutableSchema(registry, wiring)` |
| `GraphQLAnnotations` | 注解驱动生成 schema | `new GraphQLAnnotations().generateSchema(Xxx.class)` |
| `@GraphQLName` | 指定 schema 中的名字 | 类上 / 字段上 / 常量 `SchemaUtils.Query` |

### A4 一次 GraphQL 请求的完整链路

> [!note] 补充：执行流程（按步）
> 1. **客户端**发送 `POST /graphql`，body 为 `{"query": "...", "variables": {...}, "operationName": "..."}`。
> 2. **服务端**收到查询字符串 → **解析（parse）**成 AST。
> 3. **校验（validate）**：对照 **Schema** 检查字段/参数/类型是否合法（**这一步挡住了"查询不存在的字段"**）。
> 4. **执行（execute）**：按字段调用 **Resolver / DataFetcher**，自上而下逐层取值。
> 5. **序列化**成与查询形状一致的 JSON 返回（**返回结构 = 查询结构**）。

```json
// 补充：标准请求 / 响应形状
// 请求
{ "query": "query($id: ID!) { user(id: $id) { id name } }", "variables": { "id": "1" } }
// 成功响应
{ "data": { "user": { "id": "1", "name": "Alice" } } }
// 部分失败：data 与 errors 同时存在（★ 这是 GraphQL 的特色）
{ "data": { "user": null }, "errors": [ { "message": "...", "path": ["user"] } ] }
```

> [!note] 核心考点：HTTP 状态码
> GraphQL **几乎总是返回 200**（含 schema 校验失败、业务异常），错误放在 **`errors` 数组**里。
> 只有**服务端自身崩溃 / 查询无法解析**时才可能出现 4xx/5xx——因此**不能只靠 HTTP 状态码判断成败**。

---

## 补充 B：工程落地要点

> [!note] 补充
> 语料未涉及部署与运维，以下为复习所需的通用补充。

### B1 接入步骤（Java 服务端）

| 步骤 | 动作 | 产物 |
|---|---|---|
| 1 | 定义 **领域 POJO**（`User`）并加 `@GraphQLName` | 实体类 |
| 2 | 编写 **Query / Mutation 类**（Resolver） | `UserQuery` / `UserMutation` |
| 3 | **加载 schema**（IDL 或注解生成） | `GraphQLSchema` |
| 4 | 构建 `GraphQL` 实例（**单例**，线程安全） | `GraphQL` |
| 5 | 用 HTTP 框架暴露 **一个 POST 端点**（本文用 **Ratpack** 的 `Handler`） | `/graphql` |
| 6 | 用 **payload / curl / GraphQL Playground** 验证 | 响应 JSON |

### B2 三层职责划分

| 层 | 组件 | 职责 |
|---|---|---|
| **Schema 层** | `.graphqls` / 注解 | 描述**能力边界**（能查什么、什么类型） |
| **Resolver 层** | `DataFetcher` / `@GraphQLQuery` 方法 | 描述**数据从哪来**（DB / REST / 微服务） |
| **传输层** | Ratpack `Handler` / Spring Controller / Servlet | **HTTP 收发**，与 GraphQL 无关 |

> [!tip] 记忆点
> GraphQL **不绑定传输协议**（虽然实践中 99% 走 HTTP POST）。本文用 Ratpack，换成 Spring Boot 只需把 `Handler` 换成 `@RestController`，**schema 与 resolver 完全不用改**。

### B3 常见坑位清单

| 坑 | 现象 | 处理 |
|---|---|---|
| **N+1 查询** | `users { posts { } }` → 每个 user 一次 DB 查询 | **DataLoader** 批量 + 缓存（per-request） |
| **深层嵌套攻击** | 恶意构造 100 层嵌套查询打爆 CPU | 限制 **查询深度** / **复杂度分析** |
| **分页无约束** | `users` 一次返回百万条 | schema 层强制 **分页参数**（`first/after` 游标） |
| **缓存失效** | 单端点使 HTTP GET 缓存失效 | 持久化查询（persisted query）+ 服务端结果缓存 |
| **非空违约** | Resolver 返回 null 但声明 `!` | 向上冒泡为 `null`，**父字段非空则整条报错** |
| **版本管理** | 没有 `/v1` 可用 | 用 **`@deprecated`** 标记字段，靠 introspection 追踪使用率 |

---

## 补充 C：与同类方案的对比（补充说明）

> [!note] 补充
> 以下对比为**语料之外的补充**，用于定位 GraphQL 在技术选型中的位置。

| 方案 | 返回结构 | 端点数量 | 强类型契约 | 适用场景 |
|---|---|---|---|---|
| **REST** | 后端固定 | 多 | 靠 OpenAPI（**可选**） | 简单 CRUD、需要 HTTP 缓存、对外开放 API |
| **GraphQL** | **客户端声明** | **1** | **schema 强制** | **多端消费同一后端**、字段需求差异大、聚合多个数据源 |
| **gRPC** | 后端固定（protobuf） | 多（方法） | **.proto 强制** | **内部服务间**高性能通信、强流式需求 |
| **JSON-RPC / SOAP** | 后端固定 | 1 | WSDL / 约定 | 遗留系统、强事务语义 |
| **OData** | 客户端用 `$select` 声明 | 多 | 元数据文档 | 企业数据开放、偏 .NET 生态 |

> [!warning] 易错点（选型）
> GraphQL **不是 REST 的替代品**，而是**不同取舍**：
> - **不适合**：需要精细 HTTP 缓存/CDN、文件上传为主、团队对 schema 治理无投入。
> - **特别适合**：**BFF（Backend For Frontend）**层、多端（web/android/ios）共用接口、需要聚合多个微服务的场景——正好对应原文"三端公用同一套后端接口"的痛点。

---

## 复习检查清单

> [!question] 自测题（能口述即达标）
> 1. GraphQL 的本质是什么？它对 REST 的两个核心改进分别是什么？
> 2. 为什么 REST 下"改后端接口"在公司项目里是敏感事？
> 3. 返回值"从静态变为动态"具体靠什么机制实现？
> 4. Schema 与 Type 分别扮演什么角色？谁是契约、谁是选择？
> 5. REST 与 GraphQL 在端点数、返回结构、缓存、版本管理上的差异？
> 6. 加载 schema 的两种方式是什么？各自的优缺点？本文用哪种？
> 7. 什么是 IDL？为什么原文说它是"指定 schema 最简单的方式"？
> 8. GraphQL 的三种根类型分别是什么？
> 9. 内置标量有哪几个？`!` 和 `[T!]!` 分别意味着什么？
> 10. `@GraphQLName("user")` 标在谁身上、含义是什么？
> 11. `SchemaUtils.Query` 与 `SchemaUtils.MUTATION` 分别用于定义什么？
> 12. 本文的 `Handler` 来自哪个库？Query 与 Mutation 类的关系是什么？
> 13. 一次 GraphQL 请求的服务端执行链路分哪几步？
> 14. GraphQL 出错时 HTTP 状态码通常是什么？错误信息放在哪里？
> 15. Query 与 Mutation 在执行语义上（并行/串行）有什么区别？
> 16. 什么是 N+1 问题？用什么手段缓解？
> 17. GraphQL 与 gRPC、OData 的选型差异？
> 18. 什么场景不适合用 GraphQL？

---

## 相关笔记

- [[GraphQL]]
- **Schema**
- [[REST]]
- **API设计**
- **查询语言**
- **Resolver**
- **DataFetcher**
- **Ratpack**
- **接口契约**
- **前后端解耦**
- **N+1问题**
- **DataLoader**
- **Introspection 自省**
- **BFF**
- **RESTEasy**
- [[Apache CXF]]
- [[Introduction to RSocket]]
- [[Introduction to Java Microservices with MSF4J]]
