---
title: JAX-RS 2.0 RESTful Web Service
source: "WebService"
author: ""
tags:
  - 后端开发
  - 接口
  - JAX-RS
  - REST
  - WebService
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 96654
---

# JAX-RS 2.0 RESTful Web Service

> [!abstract] 全局主线
> 本笔记沿着“[[REST]] 约束与 API 设计 → **JAX-RS** 服务端资源建模 → 请求参数、实体与 Provider 扩展 → 客户端调用 → 推送与异步通信 → 性能调优”的路径，建立一套从协议语义到生产实践的复习框架。重点不是记住零散注解，而是理解 URI、HTTP 方法、状态码、媒体类型、缓存与并发机制怎样共同组成可演进的 **RESTful Web Service**。
> 复习时应能独立完成：设计资源与 URI；用资源类和注解实现请求分派；扩展序列化、异常映射、过滤器与拦截器；用 Client API 调用服务；在异步、SSE 与连接管理场景中做正确的工程取舍。

> [!tip] 复习路径
> 先掌握第 1～3 章的 REST 语义和 API 设计，再把第 4～5 章作为 JAX-RS 服务端/客户端工具箱，最后用第 8、10 章串联异步通信与生产调优。代码示例中的 API 名称、配置项和真实数值应按原文保留，版本差异或原文疑点会显式标注。

## 目录概览

| 章节 | 主题 | 复习抓手 |
|---|---|---|
| 第1章 | JAX-RS 2.0 入门 | REST 约束、成熟度模型、JAX-RS 规范边界 |
| 第2章 | JAX-RS 2.0 快速实现 | `Application`、资源类、HTTP 方法与参数注入 |
| 第3章 | REST API 设计 | URI、方法语义、状态码、媒体类型、版本与错误模型 |
| 第4章 | REST 请求处理 | 请求分派、参数转换、Provider、过滤器、拦截器与验证 |
| 第5章 | REST 客户端 | `Client`、`WebTarget`、`Invocation`、异步回调与连接管理 |
| 第8章 | REST 推送和异步通信 | `AsyncResponse`、`CompletionStage`、SSE 与 WebSocket 边界 |
| 第10章 | JAX-RS 调优 | 连接池、线程池、压缩、缓存验证与 Servlet 集成 |

> [!warning] 语料边界
> 本合集只提供第 1、2、3、4、5、8、10 章；第 6、7、9 章不在源目录中，文末仅列出缺失编号，不推测其标题或内容。

## 第1章 JAX-RS 2.0 入门

> [!abstract] 本章主线
> 先区分四个层次：[[REST]] 是架构风格，RESTful Web Service 是该风格在 Web 上的实现，**JAX-RS** 是 Java 领域的标准 API，Jersey 是参考实现。随后从资源、表述、状态转移和六项约束解释 REST，再对比 RPC、MVC，最后明确 JAX-RS 2.0 的目标、非目标与运行时元素。

> [!tip] 一句话定位
> REST 解决的是“网络系统应按什么约束组织”，JAX-RS 解决的是“Java 程序如何用标准注解和扩展接口实现这些约束”；不要把架构风格、规范和实现混为一谈。

| 层次 | 定义 | 典型对象 | 不负责什么 |
|---|---|---|---|
| 架构风格 | 一组约束与设计原则 | REST | 不规定 Java API、容器或具体数据格式 |
| Web 服务形态 | REST 约束在 HTTP/URI 上的应用 | RESTful Web Service、ROA | 不等于“返回 JSON 的 HTTP 接口” |
| Java 标准 | Java 对 RESTful Web Service 的编程模型 | JAX-RS 2.0 / JSR 339 | 不实现 HTTP 协议栈，不负责服务注册发现 |
| 参考实现 | 对标准 API 的可运行实现 | Jersey | 实现特性不必然都是 REST 本身的约束 |

#### 1.1 解读 REST

> [!note] 六项 REST 约束
> REST 的核心不是 URL 写法，而是 **Client–Server、Stateless、Cacheable、Uniform Interface、Layered System、Code-on-Demand** 六项约束。前五项是基本约束；按需代码在实践中通常视为可选约束。

| 约束 | 要求 | 直接收益 | 常见反例 |
|---|---|---|---|
| Client–Server | 客户端关注交互，服务端关注资源与业务 | 关注点分离、独立演化 | 页面逻辑与服务端内部类强耦合 |
| Stateless | 每个请求携带完成处理所需的全部应用上下文 | 可见性、可靠性、横向扩展、故障转移 | 只传 `SessionID`，处理依赖某台服务器内存中的会话 |
| Cacheable | 响应明确能否缓存及缓存条件 | 减少延迟、服务器负载与网络流量 | 对所有响应一律禁用缓存，或缓存语义不明确 |
| Uniform Interface | 以资源、表述、标准方法和自描述消息交互 | 客户端与服务端解耦，中间件可理解消息 | 把业务动作全部塞进 `POST /service?action=...` |
| Layered System | 组件只需了解与其直接交互的一层 | 可插入代理、网关、缓存和负载均衡 | 客户端依赖后端具体节点拓扑 |
| Code-on-Demand | 服务端可按需下发可执行代码扩展客户端 | 客户端能力可动态扩展 | 该约束可不采用，不影响多数 REST API |

- REST 是 **Representational State Transfer**，更准确的中文含义是“资源的表述在组件之间传递，并驱动应用状态变化”。
- REST 具有跨平台、跨语言特性，因为交互依赖公开的 URI、HTTP 语义和媒体类型，而不是调用某语言的本地方法。
- REST 只要求面向资源及统一接口，并没有给出“所有资源该怎样命名”的唯一标准；框架约定不能反推成 REST 定义。
- Ruby on Rails 等框架强调“约定优于配置”并支持 REST，但框架提供的全部能力并不都属于 REST。

> [!warning] 判断 RESTful 的最低标准
> “使用 HTTP”“URI 像目录”“响应是 JSON/XML”都只是表象。若接口滥用方法、依赖服务器会话、忽略缓存语义且消息不能自描述，它仍可能只是披着 HTTP 外衣的 RPC。

##### 1.1.1 一种架构风格

**1. 资源、表述与状态转移**

| 概念 | 含义 | 示例/判定 |
|---|---|---|
| Resource | 可命名、可寻址的概念实体；可以是应用对象、数据库记录、算法、文本、图片或服务 | “编号 42 的设备”是资源，不等同于某个 Java 对象 |
| URI | 资源标识符，回答“操作哪个资源” | `/devices/42` 指向设备资源；应优先表达名词层级 |
| Representation | 资源某一时刻状态的可传输快照，包含内容和格式 | 同一设备可表述为 `application/json`、`application/xml`、Atom 或二进制 |
| State Transfer | 客户端和服务端通过交换表述推动应用状态变化 | `PUT /devices/42` 发送新表述，`GET` 取回当前表述 |

交互过程可归纳为：

1. 客户端用 URI 选中资源。
2. 用 HTTP 方法表达通用操作语义，而不是在消息体里发明私有方法名。
3. 通过 `Accept` 声明期望的响应媒体类型，通过 `Content-Type` 声明请求实体的媒体类型。
4. 服务端读取/修改资源状态，返回资源表述、状态码以及必要的链接和元数据。
5. 客户端根据响应继续导航或改变自己的应用状态。

```http
GET /devices/42 HTTP/1.1
Accept: application/json
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id":42,"status":"online"}
```

> [!note] URI 与表述格式分离
> URI 应标识资源，不应把 `.html` 当作资源身份的一部分；表述格式由 `Accept` 与 `Content-Type` 协商。一个资源对应一个稳定标识，但可以同时拥有 XML、JSON、Atom 等多种表述。

**2. REST 不是什么**

- REST 不是一种具体技术、标准或协议，而是架构风格。
- 它复用 HTTP、URI、MIME、XML/JSON 等已有标准；“HTTP + URI + XML”是常见实现组合，不是唯一实现。
- REST 与 SOAP 不在同一抽象层直接对立：REST 更适合与 [[RPC]] 这种架构风格比较；SOAP 是消息协议，常用于 RPC 风格的大 Web Service 技术栈。

> [!warning] 原文术语需校正
> 原文把 REST 直译为“表现层状态转化”，容易与 MVC 的 Presentation Layer 混淆。这里的 `Representation` 是“资源表述”，不是 UI 表现层；更应理解为“表述性状态转移”。

**3. 应用状态与资源状态**

| 状态类型 | 归属 | 例子 | Stateless 约束下的处理 |
|---|---|---|---|
| Application State | 某个客户端正在进行的交互/工作流上下文 | 当前搜索页、下一步可执行动作、认证凭据 | 由客户端保存，并在请求中完整表达 |
| Resource State | 服务端资源当前持久化状态 | 设备 42 当前在线、订单当前已支付 | 服务端保存，通过表述暴露，可被授权请求改变 |

无状态并非“服务端没有数据库状态”，而是**服务器不在两个请求之间保存理解下一次请求所必需的客户端会话上下文**。因此：

- 任一请求应与其他请求隔离，自身包含处理所需参数、上下文和认证信息。
- 请求可交给任意等价节点处理，便于负载均衡、弹性扩容和故障转移。
- 代理、网关可仅凭当前 HTTP 消息完成转发、路由、缓存与鉴权。
- 服务节点重启不应让客户端因为丢失节点内会话而无法继续；资源持久化状态当然可以保留。
- 客户端缓存表述可以降低重复请求成本，但必须遵守服务端给出的缓存元数据。

**4. `SessionID` 与 credentials 的差异**

- 只发送 `SessionID` 的语义通常是：“请到服务器会话存储中取出理解本请求所需的应用状态。”这让请求依赖先前交互和特定会话，因而常被认为不符合 Stateless。
- 每个请求携带 credentials，则认证上下文本身随请求到达；从“请求自包含”角度更符合 REST。
- 这不意味着应裸传用户名密码。原文明确暂时忽略安全问题；工程上应使用 HTTPS 和适当的认证令牌，并控制令牌权限与生命周期。

> [!warning] 无状态的易错边界
> “每次带 token”并不能自动保证 RESTful：若 token 仅是服务器内存会话的索引，请求仍可能依赖会话状态。反过来，服务端保存资源、权限和审计记录并不违反 Stateless，因为它们不是某个请求链专属的应用上下文。

**5. 无状态对分布式系统的影响**

| 维度 | 有服务器会话依赖 | 请求自包含 |
|---|---|---|
| 调度 | 需要 sticky session，固定路由到持有状态的节点 | 任一节点可处理 |
| 容错 | 节点宕机可能丢失最近交互 | 可透明转移到其他节点 |
| 扩容 | 需复制/迁移会话，协调成本高 | 新节点直接承接流量 |
| 可见性 | 观察单次请求不一定能理解行为 | 单次消息含完整上下文 |
| 实现成本 | HTTP 上额外模拟会话钝化/激活 | 客户端承担应用状态管理 |

原文用浏览器后退说明差异：若流程必须按 `A → B → C` 且回退到 B 会因隐式服务器状态而失效，系统往往存在强会话耦合；搜索 URL 把查询词和偏移量放进请求，则可收藏、重放，并可由其他服务器处理。

> [!info] 建议复习原书图表：REST 资源交互与分层拓扑
> 复习时重点追踪“客户端状态 → 自包含请求 → 代理/网关 → 任一服务节点 → 资源表述”的数据流；核心结论是无状态与分层共同消除了对具体服务节点的依赖。

**6. 链接与导航**

服务端响应可嵌入指向其他资源的链接，让客户端从当前表述发现后续可执行动作，而非在客户端硬编码全部 URI。链接通常携带目标 URI、关系 `rel`、媒体类型和标题；这也是后文 `Link` API 与超媒体约束的概念基础。

> [!question] 自测
> 为什么“服务端保存订单状态”不违反 Stateless，而“请求只发 SessionID，让服务端找出当前流程步骤”通常违反？请分别从资源状态和应用状态回答。

##### 1.1.2 基本实现形式

REST 常借助现成 Web 标准实现：

| 职责 | 常用机制 | 关键点 |
|---|---|---|
| 标识资源 | URI | 稳定、可寻址、层级清晰 |
| 表达操作 | HTTP 方法 | `GET`、`POST`、`PUT`、`DELETE` 等语义统一 |
| 表达结果 | HTTP 状态码 | 成功、重定向、客户端错误、服务端错误可被通用组件理解 |
| 传输表述 | 文本、XML、JSON、Atom、二进制流 | JAX-RS 对格式保持开放 |
| 选择表述 | `Accept`、`Content-Type` 与 MIME 类型 | 内容协商使同一资源支持多个表示 |
| 承载中间能力 | 代理、网关、缓存 | 依靠自描述 HTTP 消息工作 |

- `HTTP + URI + XML` 是原文强调的基本形式，但不是唯一形式；JSON、文本和二进制都可作为表述。
- HTTP 与 URI 分别提供统一操作语义和资源定位，具体表述由客户端与服务端通过内容协商选择。
- URI 宜保持清晰的目录式资源层次，但“看起来像目录”不是 REST 的充分条件。
- 采用成熟标准降低学习成本，使开发者把注意力放在资源模型和业务约束上。

> [!warning] 实现形式不等于架构风格
> 一个应用即使同时使用 HTTP、URI 和 XML，也可能不满足 REST。判断时必须回到六项约束、统一接口、方法语义、无状态与缓存等设计，而不能只看技术清单。

#### 1.2 解读 REST 服务

> [!note] RESTful Web Service 的结构
> RESTful Web Service 是 **Resource-Oriented Architecture** 在 Web 服务中的应用：**方法信息由 HTTP 方法表达，作用域由 URI 表达，实体承载资源表述，状态码描述处理结果**。

例如获取设备列表：

```http
GET /devices?status=online&page=2&sort=name HTTP/1.1
Accept: application/json
```

- `GET` 是通用方法信息。
- `/devices` 标识设备集合资源。
- `status=online&page=2&sort=name` 描述过滤、分页与排序作用域。
- `Accept` 选择响应表述。

**REST、RPC 与大 Web Service 对比**

| 维度 | REST 风格 | XML-RPC | SOAP/WSDL/UDDI/WS-* 大 Web Service |
|---|---|---|---|
| 核心抽象 | 资源及其状态 | 远程方法调用 | 远程操作与消息契约 |
| 方法位置 | 标准 HTTP 方法 | XML 消息中的方法名；HTTP 通常统一用 `POST` | SOAP 消息/WSDL 操作；走 HTTP 时常用 `POST` |
| 作用域位置 | URI 显式表达 | 请求消息内部 | SOAP/WSDL 消息内部 |
| 请求实体 | 资源表述 | 方法名与参数结构 | SOAP Envelope 与操作参数 |
| 响应 | 状态码、实体、头及可选错误信息 | 方法返回值/故障 | SOAP 响应/Fault |
| 客户端耦合 | 可直接按 HTTP 交互，无须 stub | 依赖 RPC 消息约定 | 常依赖生成的客户端 stub 与契约 |
| 标准覆盖面 | 轻量，强调统一接口；完整安全策略等需另选机制 | 遗留实现，原文指出已被 SOAP 取代 | WS-* 能力全面，复杂类型与企业规范更强 |
| 复杂度 | 相对简单、轻量、实现快 | 中等 | 设计与工具链较重 |

XML-RPC 即使使用 XML 和 HTTP，消息主体仍是“调用哪个方法、传哪些参数”；REST 的 XML 主体应是资源表述，操作语义已由 HTTP 方法表达。Java 领域原有的 JAX-RPC 也已由 JAX-WS 取代。

> [!warning] 不要制造 REST 与 SOAP 的伪二选一
> 原文强调 REST 更轻、更直观，但也承认大 Web Service 对复杂类型和完整标准栈支持更强。选型应依据契约治理、安全规范、互操作性与系统复杂度，而不是把 SOAP 简化为“落后”。

**REST 与 MVC 对比**

| 维度 | MVC | REST |
|---|---|---|
| 首要问题 | 服务端内部 Model、View、Controller 分层 | 分布式组件之间的统一接口 |
| 耦合焦点 | 页面标签、控制器参数、服务端模型之间的映射 | URI、方法、媒体类型和消息语义 |
| 跨语言 | 服务端模板/标签库常绑定具体技术栈 | 纯 HTTP 客户端可跨平台、跨语言 |
| 关系 | 可用 MVC 组织 REST 服务的内部实现 | 不排斥 MVC；二者解决的问题不同 |

Spring MVC 可以开发 REST 接口；Jersey 也可提供 MVC 相关能力。因此不能把 MVC 和 REST 当作互斥阵营：前者偏内部职责分层，后者偏外部交互约束。

> [!question] 自测
> 一个接口固定使用 `POST /rpc`，并在 JSON 中传 `method=deleteDevice`，为什么从“方法信息”和“作用域信息”两个角度都更接近 RPC？

#### 1.3 解读 JAX-RS

> [!abstract] 规范边界
> **JAX-RS 2.0**（JSR 339）随 Java EE 7 发布，为 Java 中的 RESTful Web Service 定义基于 POJO 的服务端编程模型、扩展点和客户端 API；容器与实现负责把这些抽象接到实际 HTTP 运行时。

**JAX-RS 2.0 的目标**

| 目标 | 具体含义 | 工程影响 |
|---|---|---|
| 基于 POJO | 用注解、接口和类定义普通 Java 对象的生命周期、作用域和资源发布方式 | 资源类无须继承重量级框架基类 |
| 以 HTTP 为中心 | API 与注解清晰映射 HTTP 方法和 URI；允许 WebDAV、Atom 等扩展 | 业务方法必须尊重 HTTP 语义 |
| 格式独立 | HTTP Entity 可使用广泛的数据类型/格式，也允许应用扩展 | XML/JSON 只是 Provider 选择，不是资源方法的唯一形式 |
| 容器独立 | 可部署到 Tomcat、Jetty 等 Servlet 容器，也可运行于 GlassFish 等 Java EE 容器 | 应用代码尽量依赖标准 API |
| 内置 Java EE | 规范定义 Java EE 容器内资源类的集成方式 | 可与容器管理的生命周期和上下文协作 |

**明确的非目标**

| 非目标 | 责任归属 |
|---|---|
| 服务描述、注册、探测 | 由 WADL、注册中心、文档/治理工具等另行承担；规范本身不强制 |
| 新的 HTTP 协议栈 | 由 Servlet/Java EE 容器或具体运行时提供 |
| 所有实体格式的处理类 | 应用或实现通过 `MessageBodyReader` / `MessageBodyWriter` 等 Provider 提供 |

> [!warning] WADL 与规范能力边界
> 原文说 Jersey 默认提供 WADL，可查看应用公开资源；这是 Jersey 实现能力，不能据此认为 JAX-RS 规范负责服务描述、注册或发现。规范“允许实现提供”不等于“标准定义并保证”。

**JAX-RS 运行时元素**

| 元素 | 定义与职责 | 后续对应 API/注解 |
|---|---|---|
| Resource Class | 使用 JAX-RS 注解公布 Web 资源的 Java 类，常位于 `resource-service-dao` 最前层 | `@Path`、HTTP 方法注解 |
| Root Resource Class | 类级 `@Path` 定义资源树入口 | `@Path("/devices")` |
| Request Method Designator | 由元注解 `@HttpMethod` 标识某注解对应的 HTTP 方法 | `@GET`、`@POST`、`@PUT`、`@DELETE`、`@HEAD`、`@OPTIONS` |
| Resource Method | 同时具备请求方法标识符、处理匹配请求的 Java 方法 | 参数注入、实体参数、返回实体或 `Response` |
| Sub-resource Locator | 只有 `@Path`、没有 HTTP 方法标识符，用于继续定位资源对象 | 返回子资源类实例或类型 |
| Sub-resource Method | 在子路径上直接处理具体 HTTP 请求 | 方法级 `@Path` + `@GET` 等 |
| Provider | 扩展 JAX-RS 运行时能力的实现类 | `@Provider`、实体读写、上下文、异常与参数转换 |
| Filter | 在资源调用前后过滤请求/响应 | `ContainerRequestFilter`、`ContainerResponseFilter` |
| Entity Interceptor | 拦截实体读取/写出，可包装流或修改头 | `ReaderInterceptor`、`WriterInterceptor` |
| Invocation | 客户端中已经配置、可发布的 HTTP 请求 | 同步/异步 `invoke` |
| WebTarget | 以 URI 标识的客户端请求目标，可继续追加路径、查询参数 | `Client.target(...)` |
| Link | 携带 `rel`、媒体类型、标题等元数据的 URI | 超媒体导航和关系表达 |

资源树中的分派关系可抽象为：

```text
Application
└─ Root Resource @Path("/devices")
   ├─ Resource Method @GET
   ├─ Resource Method @POST
   └─ Sub-resource Locator @Path("/{id}")
      ├─ Sub-resource Method @GET
      ├─ Sub-resource Method @PUT
      └─ Sub-resource Method @DELETE
```

> [!info] 建议复习原书图表：JAX-RS 元素关系图
> 核心结论是：`Application` 确定应用边界，根资源类形成 URI 树，资源方法完成请求分派，Provider/Filter/Interceptor 横向扩展实体处理与调用链，Client API 用 `WebTarget → Invocation` 表达出站请求。

> [!note] 版本语境
> 本书围绕 Java EE 7 时代的 JAX-RS 2.0。后续规范包名与 API 会随 Jakarta EE 演进；复习本书代码时先掌握语义，再识别所用版本命名空间，避免把版本迁移问题误判成 REST 设计问题。

> [!question] 本章自测
> 能否不用“它是一个框架”来解释 JAX-RS？完整答案应同时包含：JSR 339、Java EE 7、POJO、HTTP 中心、格式/容器独立、非目标，以及 Jersey 只是参考实现。

## 第2章 JAX-RS 2.0 快速实现

> [!abstract] 本章主线
> 一个可运行的 JAX-RS 应用要同时回答两件事：其一，怎样定义资源路径、请求输入和响应输出；其二，怎样把资源类注册到 `Application`/Servlet/独立 HTTP Server 并形成最终 URL。本章先用 Jersey + Grizzly 跑通最小服务，再扩展 XML/JSON 设备资源，最后比较四种部署类型和 Jersey 的 WADL 描述。

> [!tip] 复习抓手
> 把每段代码放进“API 层资源类 → 服务/DAO → JAX-RS 入口 → HTTP 容器 → Client 测试”的链路中理解。资源方法本身只声明相对路径；最终 URL 是服务器基址、应用映射和 `@Path` 的组合。

#### 2.1 第一个 Java REST 服务

最小示例使用 Jersey 自带的 `simple-service`。典型三层关系为：

```text
+-----------+
| API 层    |  ← JAX-RS 资源类，对外公布 REST 接口
+-----------+
| Service 层|  ← 业务逻辑
+-----------+
| 数据访问层|  ← 持久化或外部数据源
+-----------+
```

资源类位于最外层 API 层；JAX-RS 主要改变对外接口的声明和 HTTP 映射，Service 与数据访问层的开发方式与普通 Web 应用并无本质差别。

**最小资源类**

```java
package com.example;
...
// 关注点1: 资源路径
@Path("myresource")
public class MyResource {
	// 关注点2：资源方法；处理 HTTP GET
	@GET
	// 中文注释：响应实体按 text/plain 输出
	@Produces(MediaType.TEXT_PLAIN)
	public String getIt() {
		return "Got it!";
	}
}
```

| 声明 | 作用 | 此例取值 |
|---|---|---|
| `@Path("myresource")` | 声明根资源类的相对 URI 模板 | `myresource` |
| `@GET` | 把 Java 方法标识为 HTTP `GET` 处理方法 | 无请求实体 |
| `@Produces` | 声明可生成的响应媒体类型，用于内容协商 | `text/plain` |
| 返回 `String` | 由匹配的 `MessageBodyWriter` 写入响应实体 | `Got it!` |

> [!warning] 路径不是完整 URL
> 类级 `@Path` 只定义资源相对路径。此例最终地址为 `BASE_URI + "myresource"`，即 `http://localhost:8080/myapp/myresource`；资源类不应硬编码部署主机、端口或应用上下文。

**独立服务器入口**

```java
...
public class Main {
	// 关注点1：服务器路径
	public static final String BASE_URI = "http://localhost:8080/myapp/";
	public static HttpServer startServer() {
		// 关注点2：加载资源；扫描 com.example 包
		final ResourceConfig rc = new ResourceConfig().packages("com.example");
		// 关注点3：创建内嵌 Grizzly HTTP 服务器
		return GrizzlyHttpServerFactory.createHttpServer(URI.create(BASE_URI), rc);
	}
	public static void main(String[] args) throws IOException {
		final HttpServer server = startServer();
		// 中文注释：阻塞等待输入，便于手工访问服务
		System.in.read();
		// 中文注释：收到输入后立即关闭服务器
		server.shutdownNow();
	}
}
```

启动过程是：

1. `BASE_URI` 固定协议、主机、端口和应用根路径。
2. `new ResourceConfig().packages("com.example")` 扫描包中的资源类/Provider，构建 URI 到方法的内存映射。
3. `GrizzlyHttpServerFactory` 以该配置启动内嵌 **Grizzly**。
4. 无须另启 Tomcat/Jetty，适合示例、集成测试和本地验证。
5. 进程结束前调用 `shutdownNow()` 释放监听端口与服务器线程。

**最小客户端测试**

```java
package com.example;
...
public class MyResourceTest {
	// 关注点1：全局字段
	private HttpServer server;
	private WebTarget target;
	// 关注点2：准备测试环境
	@Before
	public void setUp() throws Exception {
		server = Main.startServer();
		Client c = ClientBuilder.newClient();
		// 中文注释：WebTarget 先指向应用根 URI
		target = c.target(Main.BASE_URI);
	}
	// 关注点3：释放测试环境
	@After
	public void tearDown() throws Exception {
		server.shutdownNow();
	}
	// 关注点4：测试 GET 方法
	@Test
	public void testGetIt() {
		String responseMsg = target.path("myresource").request().get(String.class);
		assertEquals("Got it!", responseMsg);
	}
}
```

客户端链式调用可拆为：

```text
ClientBuilder.newClient()
  → Client
  → target(BASE_URI)
  → WebTarget
  → path("myresource")
  → request()
  → GET
  → String.class 反序列化
```

`[[WebTarget]]` 是 JAX-RS 2.0 Client API 的资源定位对象。`path` 基于现有目标生成新目标，`request()` 开始构造请求，`get(String.class)` 同步发送并把成功响应实体读取为 `String`。

> [!note] 测试夹具职责
> `@Before` 每次启动服务并创建客户端目标，`@After` 关闭服务；测试本身只验证“URI 匹配 + GET 分派 + text/plain 实体读取”。生产代码还应关闭 `Client`，本例原文未展示该步骤。

##### 2.1.3 扩展服务

> [!warning] 原文编号缺口
> 当前语料从 `2.1` 直接跳到 `2.1.3`，未提供 `2.1.1`、`2.1.2` 标题；本笔记按源文件保留，不补造标题。

**1. 设备实体类**

实体是资源信息的 Java 表达，用于传输和持久化。原例用 JAXB 把 `Device` 映射为 XML，同时说明 Jersey 可在 POJO 与 XML/JSON 之间转换。

```java
// 关注点1：JAXB 根元素；XML 根标签名为 device
@XmlRootElement(name = "device")
public class Device {
	private String deviceIp;
	private int deviceStatus;
	public Device() {
	}
	public Device(String deviceIp) {
		super();
		this.deviceIp = deviceIp;
	}
	// 关注点2：普通属性，按 JavaBean 访问器暴露 IP
	public String getIp() {
		return deviceIp;
	}
	public void setIp(String deviceIp) {
		this.deviceIp = deviceIp;
	}
	// 中文注释：将 status 序列化为 XML 属性而不是子元素
	@XmlAttribute
	public int getStatus() {
		return deviceStatus;
	}
	public void setStatus(int deviceStatus) {
		this.deviceStatus = deviceStatus;
	}
}
```

- `@XmlRootElement(name = "device")` 让对象成为 JAXB 文档根元素。
- `@XmlAttribute` 标在 `getStatus()` 上，使状态表现为 `status="..."` 属性。
- 无参构造器用于反序列化时实例化 POJO。
- `getIp()` 未标 `@XmlAttribute`，但原文示例输出为 `<device ip="..." status="0"/>`，说明实际映射可能还依赖原文件中未抽取的注解/配置。

> [!warning] 原文代码与输出存在疑点
> 展示的 `Device` 代码只给 `getStatus()` 标了 `@XmlAttribute`，但示例 XML 同时把 `ip` 输出为属性。若无其他 JAXB 绑定配置，默认属性映射未必得到该结果；应以完整源码/运行结果核验，不能据此推导通用 JAXB 规则。

**2. 设备资源类**

```java
@Path("device")
public class DeviceResource {
	// 关注点1：注入 Dao 实例（原例实际是在构造器中直接创建）
	private final DeviceDao deviceDao;
	
	public DeviceResource() {
		deviceDao = new DeviceDao();
	}
	// 关注点2：GET 方法
	@GET
	@Produces({ MediaType.APPLICATION_JSON, MediaType.APPLICATION_XML })
	public Device get(@QueryParam("ip") final String deviceIp) {
		Device result = null;
		if(deviceIp != null) {
			result = deviceDao.getDevice(deviceIp);
		}
		return result;
	}
	// 关注点3：PUT 方法
	@PUT
	@Produces({ MediaType.APPLICATION_JSON, MediaType.APPLICATION_XML })
	public Device put(final Device device) {
		Device result = null;
		if(device != null) {
			result = deviceDao.updateDevice(device);
		}
		return result;
	}
}
```

| 方法 | 输入 | 处理 | 输出 |
|---|---|---|---|
| `GET /device?ip=...` | `@QueryParam("ip") String` | 按 IP 查设备 | `Device`，可协商 JSON/XML |
| `PUT /device` | 请求实体反序列化为 `Device` | 覆盖/更新设备 | 更新后的 `Device`，可协商 JSON/XML |

- `@QueryParam("ip")` 从查询字符串取值；缺少参数时为 `null`。
- 无注解的 `Device device` 是实体参数，由 `MessageBodyReader<Device>` 依据请求 `Content-Type` 读取。
- `@Produces` 只约束**响应**类型；原例 `PUT` 未写 `@Consumes`，因此没有在资源方法层明确限制请求实体媒体类型。
- 返回 `null` 的最终状态码/实体行为依赖 JAX-RS 运行时规则，不应把它当作明确的“未找到”错误模型；工程上更适合显式构造 `Response`。

> [!warning] “注入 DAO”用词不准确
> 原文注释称“注入 Dao 实例”，代码却在构造器中 `new DeviceDao()`，这不是依赖注入。它还会使资源类生命周期直接影响数据存活：若资源类按默认 per-request 创建，每次请求都会创建新 DAO 和新 `fakeDB`。

**3. 设备逻辑/数据类**

```java
public class DeviceDao {
	ConcurrentHashMap<String, Device> fakeDB = new ConcurrentHashMap<>();
	public DeviceDao() {
		// 关注点1：测试数据，初始化了两个设备实例
		fakeDB.put("10.11.58.163", new Device("10.11.58.163"));
		fakeDB.put("10.11.58.184", new Device("10.11.58.184"));
	}
	public Device getDevice(String ip) {
		return fakeDB.get(ip);
	}
	public Device updateDevice(Device device) {
		String ip = device.getIp();
		fakeDB.put(ip, device);
		return fakeDB.get(ip);
	}
}
```

`ConcurrentHashMap` 让单个 DAO 实例中的读写可并发进行；但它只是进程内假数据库，不具备持久化、跨实例共享和事务能力。构造器每次重新填入两个 IP：`10.11.58.163` 与 `10.11.58.184`。

> [!question] 自测
> 若 `DeviceResource` 使用默认 per-request 生命周期，先 `PUT` 把 `10.11.58.163` 状态改为 1，再发一个新的 `GET`，为什么可能重新看到初始状态？问题出在 HTTP、`ConcurrentHashMap`，还是对象生命周期？

##### 2.1.4 测试和运行服务

```java
public class DeviceResourceTest {
	private HttpServer server;
	private WebTarget target;
	@Before
	public void setUp() throws Exception {
		server = Main.startServer();
		final Client c = ClientBuilder.newClient();
		target = c.target(Main.BASE_URI);
	}
	@After
	public void tearDown() throws Exception {
		server.shutdownNow();
	}
	// 关注点1：测试 GET 方法
	@Test
	public void testGetDevice() {
		final String testIp = "10.11.58.184";
		// 关注点2：带参数的 GET 请求
		final Device device = target.path("device")
			.queryParam("ip", testIp).request().get(Device.class);
		// 关注点3：设备 IP 的断言
		Assert.assertEquals(testIp ,device.getIp());
	}
	// 关注点4：测试 PUT 方法
	@Test
	public void testUpdateDevice() {
		final String testIp = "10.11.58.163";
		final Device device = new Device(testIp);
		device.setStatus(1);
		// 中文注释：把 Device 包装成 application/xml 请求实体
		Entity<Device> entity = Entity.entity(device, MediaType.APPLICATION_XML_TYPE);
		final Device result = target.path("device").request().put(entity, Device.class);
		// 关注点5：设备状态的断言
		Assert.assertEquals(1, result.getStatus());
	}
}
```

| 测试 | Client API 关键点 | 断言 |
|---|---|---|
| `testGetDevice` | `queryParam("ip", testIp)` 构造查询参数；`get(Device.class)` 读取 POJO | 返回对象的 IP 等于 `10.11.58.184` |
| `testUpdateDevice` | `Entity.entity(device, APPLICATION_XML_TYPE)` 同时封装实体和请求媒体类型 | 返回对象状态等于 `1` |

浏览器可直接访问原例地址：

```text
http://localhost:8080/myapp/device?ip=10.11.58.184
```

原文给出的返回值：

```xml
<device ip="10.11.58.184" status="0"/>
```

> [!warning] 原文路径描述矛盾
> 本节实际访问资源是 `device`，但原文随后把 URI 格式写成“HTTP 服务器路径/REST 服务名称/`myresource`/”。`myresource` 属于前面的最小示例，不能当作所有资源的固定尾段。

##### 2.2.1 创建和分析 Web 服务

> [!warning] 原文编号缺口
> 当前语料未给出 `2.2` 标题，直接出现 `2.2.1`；这里保留源编号，不补造缺失标题。

最终资源路径由两部分组成：

```text
最终 URL = 服务器/应用映射路径 + 资源类及资源方法的相对 @Path
```

项目的服务器路径由部署环境确定；资源类只关心相对资源路径，因此同一资源类可部署到不同容器、主机和上下文中。

部署到 Tomcat 的原始 Maven 命令为：

```bash
mvn archetype:generate -DarchetypeArtifactId=jersey-quickstart-webapp -DarchetypeGroupId=org.glassfish.jersey.archetypes -DinteractiveMode=false -DgroupId=com.example -DartifactId=simple-service-webapp -Dpackage=com.example -DarchetypeVersion=2.9
```

原文随后给出：

```bash
mvn clean package -D skipTests=true
```

操作顺序：

1. 用 `jersey-quickstart-webapp` archetype 2.9 生成 `simple-service-webapp`。
2. 执行 Maven 打包得到 WAR。
3. 把 WAR 复制到 Tomcat 的 `webapps` 目录部署。

> [!warning] 原文命令疑似笔误
> `-D skipTests=true` 在 `-D` 后包含空格，通常应写为 `-DskipTests=true`。这里保留原始命令并显式标注，实际执行前应按所用 Maven 版本验证。

#### 2.3 REST 服务类型

> [!abstract] 入口选择
> 资源类负责接收请求和产生响应，但由 JAX-RS 入口与 Servlet 容器完成发现、注册和分派。`javax.ws.rs.core.Application` 是标准入口；没有自定义子类时，容器可提供默认 `Application`。

`Application` 获取资源/Provider 的主要方式：

- 覆盖 `getClasses()`，直接注册类。
- 覆盖 `getSingletons()`，注册已有单例对象。
- 使用 Jersey `ResourceConfig.packages(...)` 做包扫描，这是实现扩展而非纯标准 API。

原文按照“是否存在 `Application` 子类、Servlet 子类、`@ApplicationPath`”分成四类：

| 类型 | `Application` 子类 | Servlet 子类 | `@ApplicationPath` | 入口/映射方式 |
|---|---:|---:|---:|---|
| 类型一 | 无 | 无 | 不适用 | 容器动态生成默认 `Application` 对应入口，`web.xml` 映射 |
| 类型二 | 无 | 有 | 不适用 | 自定义 Servlet 子类负责入口与映射 |
| 类型三 | 有 | 可无 | 有 | 注解给出应用路径，可在 Servlet 3 场景省略 `web.xml` |
| 类型四 | 有 | 无 | 无/不可用 | `web.xml` 用 `Application` 子类全名注册并映射 |

> [!info] 建议复习原书图表：四类 REST 服务判定流程
> 从“存在 `Application` 子类？”开始，再判断“是否有 `@ApplicationPath`”或“是否存在 Servlet 子类”；核心结论是四类最终都要确定同一件事：谁是入口、哪些类被注册、哪个 URL pattern 接收请求。

**类型一：无自定义 `Application`，无 Servlet 子类**

Servlet 2 配置原文如下：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app version="2.5" xmlns="http://java.sun.com/xml/ns/Java EE"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xsi:schemaLocation="http://java.sun.com/xml/ns/Java EE http://java.sun.com/xml/ns/JavaEE/web-app_2_5.xsd">
<servlet>
	<servlet-name>Jersey Web Application</servlet-name>
	<servlet-class>org.glassfish.jersey.servlet.ServletContainer</servlet-class>
	<init-param>
		<!-- 中文注释：显式指定 Jersey 扫描的资源/Provider 包 -->
		<param-name>jersey.config.server.provider.packages</param-name>
		<param-value>com.example</param-value>
	</init-param>
	<load-on-startup>1</load-on-startup>
</servlet>
<servlet-mapping>
	<servlet-name>Jersey Web Application</servlet-name>
	<url-pattern>/webapi/*</url-pattern>
</servlet-mapping>
</web-app>
```

Servlet 2 对应的 `jersey-container-servlet-core` 不提供 Servlet 3 式自动发现，因此需显式写 `ServletContainer`、扫描包和 URL pattern。

Servlet 3 配置原文如下（原文 XML 属性存在截断，照录关键结构）：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app version="3.0" xmlns="http://java.sun.com/xml/ns/Java EE"
xmlns:xsi=http://www.w3.org/2001/XMLSchema-instance
xsi:schemaLocation="http://java.sun.com/xml/ns/Java EE http://java.sun.com/xml/ns/JavaEE/web-app_3
<servlet>
	<!-- 中文注释：以标准 Application 类名作为 Servlet 名称 -->
	<servlet-name>javax.ws.rs.core.Application</servlet-name>
</servlet>
<servlet-mapping>
	<servlet-name>javax.ws.rs.core.Application</servlet-name>
	<url-pattern>/webapi/*</url-pattern>
</servlet-mapping>
</web-app>
```

Servlet 3 可只声明 `servlet-name`；Jersey 对应容器支持包为 `jersey-container-servlet`。

> [!warning] 原文 XML 不完整
> Servlet 3 片段的 `xmlns:xsi` 缺少引号，`xsi:schemaLocation` 和 `<web-app>` 起始标签也被截断。它只能用于理解结构，不能直接复制部署。

**类型二：无 `Application` 子类，有 Servlet 子类**

```java
@WebServlet(
// 中文注释：扫描 com.example，并把全部请求映射到 /webapi/*
initParams = @WebInitParam(name = "jersey.config.server.provider.packages", value = "com.example"),
urlPatterns = "/webapi/*",
loadOnStartup = 1)
public class AirServlet extends ServletContainer {
}
```

`AirServlet` 继承 Jersey 2 的 `ServletContainer`（其继承 `HttpServlet`）。`@WebServlet`、`@WebInitParam` 与无 `web.xml` 部署是 Servlet 3 引入的能力，Servlet 2 不支持。

**类型三：有 `Application` 子类且有 `@ApplicationPath`**

标准注册类的原始代码：

```java
@ApplicationPath("/webapi/*")
public class AirApplication extends Application {
	@Override
	public Set<Class<?>> getClasses() {
		final Set<Class<?>> classes = new HashSet<Class<?>>();
		// 中文注释：显式注册根资源类
		classes.add(MyResource.class);
		return classes;
	}
}
```

Jersey `ResourceConfig` 扫包版本：

```java
@ApplicationPath("/webapi/*")
public class AirResourceConfig extends ResourceConfig {
	public AirResourceConfig() {
		// 中文注释：注册 com.example 包中的资源类与 Provider
		packages("com.example");
	}
}
```

- Servlet 3 可通过注解发现而省略 `web.xml`。
- 原文称 Servlet 2 仍需要 `web.xml`，但可只保留基本 `<web-app>` 定义。
- `getClasses()` 是标准显式注册；`ResourceConfig.packages()` 是 Jersey 的扫描便利能力。

> [!warning] `@ApplicationPath` 值的版本/实现疑点
> 原文使用 `@ApplicationPath("/webapi/*")`。该注解通常表达应用基路径而非 Servlet URL pattern，常见写法是 `@ApplicationPath("/webapi")`；`/*` 是否被接受应按规范版本和 Jersey 行为核验，不能与 `<url-pattern>/webapi/*</url-pattern>` 机械等同。

**类型四：有 `Application` 子类，无 `@ApplicationPath`**

```java
public class AirApplication extends Application {
	@Override
	public Set<Class<?>> getClasses() {
		final Set<Class<?>> classes = new HashSet<Class<?>>();
		// 中文注释：显式注册 MyResource
		classes.add(MyResource.class);
		return classes;
	}
}
```

因为代码未声明应用路径，需要在 `web.xml` 中注册并映射：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns="http://java.sun.com/xml/ns/Java EE"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"xsi:schemaLocation=
"http://java.sun.com/xml/ns/Java EE http://java.sun.com/xml/ns/Java EE/
web-app_3_0.xsd" version="3.0">
<servlet>
	<!-- 中文注释：以自定义 Application 子类全限定名作为 Servlet 名称 -->
	<servlet-name>com.example.AirApplication</servlet-name>
</servlet>
<servlet-mapping>
	<servlet-name>com.example.AirApplication</servlet-name>
	<url-pattern>/webapi/*</url-pattern>
</servlet-mapping>
</web-app>
```

> [!note] 选择入口方式的检查顺序
> 先确认目标 Servlet 版本和容器自动发现能力，再决定使用 `@ApplicationPath`、`web.xml`、Servlet 子类还是 Jersey `ResourceConfig`。不要同时配置多套入口却不清楚最终 URL 如何叠加。

#### 2.4 REST 应用描述

**WADL**（Web Application Description Language）以 XML 描述基于 HTTP 的 REST 服务部署情况，可表达资源、方法与数据类型。JAX-RS 规范不定义 WADL；Jersey 作为参考实现默认提供它。

默认访问模式：

```text
服务根路径/application.wadl
```

> [!warning] 描述能力不等于服务发现
> WADL 能列出当前应用的接口形状，但不改变第 1 章的规范边界：JAX-RS 2.0 本身不负责服务注册、探测或治理。

##### 2.4.1 应用的描述

原例访问路径：

```text
http://localhost:8080/simple-service-webapp-servlet3-application/webapi/application.wadl
```

WADL 外层结构：

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<application>
<!-- 中文注释：生成器及版本信息 -->
<doc jersey:generatedBy="Jersey: 2.3 2013-09-20 13:59:07"/>
<!-- 中文注释：可引用数据模式定义 -->
<grammars/>
<!-- 中文注释：应用基地址与资源集合 -->
<resources base="http://localhost:8080/simple-service-webapp-servlet3-application/webapi/">
　　 <resource path="myresource">...</resource>
　　 <resource path="application.wadl">...</resource>
</resources>
</application>
```

| 元素 | 含义 |
|---|---|
| `application` | WADL 文档根，代表应用 |
| `doc` | 说明/生成器元数据；例中为 Jersey 2.3 和时间 `2013-09-20 13:59:07` |
| `grammars` | 数据结构或 schema 引用，本例为空 |
| `resources` | 应用资源集合，`base` 是服务基地址 |
| `resource` | 单个相对资源路径；示例含 `myresource` 和 `application.wadl` |

> [!info] 建议复习原书图表：WADL 文档树
> 从 `application → resources(base) → resource(path) → method/representation` 追踪接口；核心结论是 WADL 把运行时资源模型投影成机器可读 XML，但它是 Jersey 能力，不是 REST 成熟度的证明。

##### 2.4.3 WADL 的配置

> [!warning] 原文编号缺口
> 当前语料从 `2.4.1` 跳到 `2.4.3`，没有提供 `2.4.2`；本笔记不推测缺失内容。

Jersey 默认可自动处理相关 `OPTIONS`/WADL 能力。不希望生成时，可设置：

```properties
jersey.config.server.wadl.disableWadl=true
```

用 `ResourceConfig` 禁用：

```java
public class AirApplication extends ResourceConfig {
	public AirApplication() {
		// 禁用 WADL 自动生成功能
		property(ServerProperties.WADL_FEATURE_DISABLE, true);
		// 中文注释：继续扫描资源包，禁用 WADL 不等于禁用资源发现
		packages("com.example.resource");
	}
}
```

或在 Servlet 启动参数中禁用：

```xml
<servlet>
	<servlet-name>com.example.AirApplication</servlet-name>
	<init-param>
	　　　<!-- 中文注释：Jersey WADL 禁用开关 -->
	　　　<param-name>jersey.config.server.wadl.disableWadl</param-name>
	　　　<param-value>true</param-value>
	</init-param>
</servlet>
```

| 配置方式 | 适用位置 | 值 |
|---|---|---|
| `ServerProperties.WADL_FEATURE_DISABLE` | `ResourceConfig` Java 代码 | `true` |
| `jersey.config.server.wadl.disableWadl` | Servlet init-param/properties | `true` |

> [!question] 本章自测
> 给定服务器上下文 `/shop`、应用路径 `/api`、类级 `@Path("orders")`、方法级 `@Path("{id}")`，请写出资源 URI 模板，并说明资源类为什么不应该知道主机与端口。

## 第3章 REST API 设计

> [!abstract] 本章主线
> REST API 设计由四条线组成：用 HTTP 方法建立统一接口；用 URI、路径/查询/矩阵/表单/Header/Cookie 参数定位资源与作用域；用媒体类型和 Provider 处理 XML/JSON 等表述；用链接、状态码、异常与内容协商构成自描述响应。本章代码存在多处拼写与编号错误，均按原意提炼并显式标注。

> [!tip] 设计检查顺序
> 先问“资源是什么”，再问“HTTP 方法语义是否安全/幂等”，随后确定 URI 与参数位置，最后设计输入输出媒体类型、状态码、错误实体和链接。反过来先写 Java 方法名，最容易退化成 HTTP 封装的 RPC。

#### 3.1 REST 统一接口

REST 与 RPC 在接口词汇上的根本差异：REST 复用有限、通用的 HTTP 方法；RPC 把每套业务方法名放进 HTTP/SOAP 消息。严谨使用统一接口必须理解：

- **安全性（safe）**：按协议语义，请求不应改变服务端资源状态。日志、计数等附带影响不改变其安全语义，但不能用 `GET` 执行业务写入。
- **幂等性（idempotent）**：相同请求执行一次或多次，服务端目标资源的最终状态相同；响应内容、时间戳和日志不要求逐字相同。

| 方法 | 典型用途 | 安全 | 幂等 | 请求实体 | 常见成功状态 |
|---|---|---:|---:|---|---|
| `GET` | 读取资源/集合 | 是 | 是 | 通常无 | `200 OK`、`304 Not Modified` |
| `HEAD` | 只读响应元数据 | 是 | 是 | 通常无 | 与 GET 类似但无响应实体 |
| `OPTIONS` | 查询资源支持的方法/通信选项 | 是 | 是 | 通常无 | `200 OK` / `204 No Content` + `Allow` |
| `PUT` | 用完整表述替换指定资源；客户端已知 URI 时创建 | 否 | 是 | 有 | `200 OK`、`204 No Content`、`201 Created` |
| `DELETE` | 删除指定资源 | 否 | 是 | 通常无 | `204 No Content`、`200 OK` |
| `POST` | 在集合下创建服务器定址资源，或提交非幂等处理 | 否 | 否 | 有 | `201 Created`、`200 OK`、`202 Accepted` |

> [!warning] 幂等不等于“响应永远相同”
> 两次 `DELETE` 可能分别返回 `204` 和 `404`，但删除后的资源状态都为“不存在”，所以方法语义仍可幂等。原文把幂等表述为“总得到相同数据/结果”过于绝对，应以最终资源状态判断。

**REST 成熟度模型（Richardson Maturity Model）**

| 级别 | 核心能力 | 示例 | 仍缺什么 |
|---|---|---|---|
| Level 0：POX | 单端点传消息，HTTP 仅作传输 | `POST /service` + `action=deleteBook` | 资源、方法、超媒体均未利用 |
| Level 1：Resources | 不同资源有不同 URI | `/books/42`、`/users/7` | 可能仍全部使用 POST |
| Level 2：HTTP Verbs | 正确使用方法、状态码、Header、缓存语义 | `GET /books/42`、`DELETE /books/42` | 客户端仍可能硬编码流程 |
| Level 3：Hypermedia Controls | 响应提供可继续操作的链接/关系 | `Link: <...>; rel="next"` 或实体 `_links` | 达到超媒体驱动的完整成熟形态 |

成熟度模型是渐进评估工具；而 REST 六约束是架构约束，两者不能互换。Level 2 接口也可能因强服务器会话或错误缓存而违反 REST 约束。

##### 3.1.1 GET 方法

`GET` 用于获取资源，语义上只读、安全且幂等。设计不良的 `GET` 处理器仍可能写数据库，但那是实现违反协议，而不是 `GET` 失去既定语义。

**资源命名原则**

- URI 以名词表达资源，不要用 `syncDevice`、`getBook` 之类自定义动作词。
- 单个资源可用单数或集合下标识符表达，集合资源通常使用复数，如 `/devices`、`/devices/{id}`；关键是全局一致。
- 同步动作应重新建模为可读/可创建的“同步任务”或目标资源状态，而不是直接把 `sync` 当 RPC 方法名。

JAX-RS 注解可声明在接口，再由实现类继承抽象契约。原始示例：

```java
@Path("book")
public interface BookResource {
	@GET
	public String getWeight();
}
public class EBookResoureImpl implements BookResource {
	/*
		在接口中定义了资源的请求方法类型后
		其全部实现类都无须再定义
	*/
	public String getWeight() {
		return "150M";
	}
}
public class GETTest extends JerseyTest {
	@Override
	protected Application configure() {
		// 加载的是实现类而不是接口
		return new ResourceConfig(EBookResoureImpl.class);
	}
	@Test
	public void testGet() {
		Response response = target("book").request().get();
		Assert.asssertEquals("150M", response.readEntity(String.class));
	}
}
```

> [!warning] 原文代码拼写
> `EBookResoureImpl`、`asssertEquals` 是原文拼写；后者应为 `assertEquals` 才能编译。注解继承规则还受类/方法覆盖方式影响，不能只凭示例推导所有实现行为，注册时加载的是实现类。

- `@HEAD` 定义 HEAD 资源方法：响应不含 HTTP 实体，因此安全且幂等。
- `@OPTIONS` 定义 OPTIONS 资源方法：常通过 `Allow` 返回支持的方法，也安全且幂等。
- 实现可在未显式声明 `@HEAD` 时由 `GET` 推导 HEAD，但显式方法便于自定义头部和避免不必要的实体生成。

##### 3.1.2 PUT 方法

`PUT` 是写操作，不安全但幂等。请求 URI 通常已经确定目标资源：

- **更新/替换**：把同一表述重复 PUT 到同一 URI，最终目标状态相同。
- **创建**：只有客户端可提供稳定且唯一的资源标识、服务端不再改写该标识时，`PUT /books/{client-id}` 才自然幂等。
- 若服务端每次生成自增 ID，同一请求会创建不同资源，应使用 `POST /books`。

原始资源接口片段：

```java
@Path("book")
public interface BookResource {
	@GET
	public String getWeight();
	
	@PUT
	// 中文注释：响应实体为 text/plain
	@Produces(MediaType.TEXT_PLAIN)
	// 中文注释：请求实体必须为 application/xml
	@Consumes(MediaType.APPLICATION_XML)
	public String newBook(Book book);
}
```

原始客户端测试：

```java
public class PUTTest extends JerseyTest {
	public static AtomicLong clientBookSequence = new AtomicLong();
	@Override
	protected Application configure() {
		// 加载的是实现类而不是接口
		return new ResourceConfig(EBookResoureImpl.class);
	}
	@Test
	public void testNew() {
		final Book newBook = new Book(clientBookSequence.incrementAndGet(), "book-"+System.nanoTime());
		MediaType contentTypeMediaType = MediaType.APPLICATION_XML_TYPE;
		MediaType acceptMediaType = MediaType.TEXT_PLAIN_TYPE;
		final Entity<Book> bookEntity = Entity.entity(newBook, contentTypeMediaType);
		final String lastUpdate = target("book").request(acceptMediaType).put(bookEntity, String,class);
		// 断言 lastUpdate 是否为空，它是更新方法 newBook 返回的更新时间戳
		Assert.assertNotNull(lastUpdate);
	}
}
```

| 客户端声明 | 对应 HTTP 头 | 服务端匹配 |
|---|---|---|
| `Entity.entity(newBook, APPLICATION_XML_TYPE)` | `Content-Type: application/xml` | `@Consumes(application/xml)` |
| `request(TEXT_PLAIN_TYPE)` | `Accept: text/plain` | `@Produces(text/plain)` |

> [!warning] 原文 PUT 测试有语法错误
> `put(bookEntity, String,class)` 应是 `put(bookEntity, String.class)`。另外 `System.nanoTime()` 使每次提交的书名不同，因此该测试没有真正验证“同一请求重复执行”的幂等性。

##### 3.1.3 DELETE 方法

`DELETE` 不安全但幂等。删除目标通常由路径主键表达；原例用查询参数：

```java
@Path("book")
public interface BookResource {
	@GET
	public String getWeight();
	
	@PUT
	@Produces(MediaType.TEXT_PLAIN)
	@Consumes(MediaType.APPLICATION_XML)
	public String newBook(Book book);
	
	@DELETE
	public void delete(@QueryParam("bookId") final long bookId);
}
```

```java
public class DELETETest extends JerseyTest {
	@Override
	protected Application configure() {
		// 加载的是实现类而不是接口
		return new ResourceConfig(EBookResoureImpl.class);
	}
	
	@Test
	public void testDelete() {
		// 无返回值的资源方法 delete() 返回响应实体为空，HTTP 状态码为 204
		final Response response = target("book").queryParam("bookId", "9527").
								  request().delete();
		int status = response.getStatus();
		Assert.assertEquals(Response.Status_NO_CONTENT.getStatusCode(), status);
	}
}
```

> [!warning] 原文状态常量拼写
> 标准枚举写法是 `Response.Status.NO_CONTENT.getStatusCode()`，原文的 `Response.Status_NO_CONTENT` 不能作为标准 JAX-RS API 使用。返回 `void` 通常映射为无实体响应，但业务上仍应区分已删除、目标不存在和权限不足。

##### 3.1.4 POST 方法

`POST` 是写操作，通常既不安全也不幂等，适合让服务端在集合下分配新资源标识。

```java
@Path("book")
public interface BookResource {
	@GET
	public String getWeight();
	
	@PUT
	@Produces(MediaType.TEXT_PLAIN)
	@Consumes(MediaType.APPLICATION_XML)
	public String newBook(Book book);
	
	@DELETE
	public void delete(@QueryParam("bookId") final long bookId);
	
	@POST
	@Produces(MediaType.APPLICATION_XML)
	@Consumes(MediaType.APPLICATION_XML)
	public Book createBook(Book book);
}
```

原测试意图是提交无服务端主键的对象，并断言返回实体获得主键：

```java
@Test
public void testPOST() {
	final Book newBook = new Book(clientBookSequence.incrementAndGet(), "book-"+System.nanoTime());
	MediaType contentTypeMediaType = MediaType.APPLICATION_XML_TYPE;
	MediaType acceptMediaType = MediaType.APPLICATION_XML_TYPE;
	final Entity<Book> bookEntity = Entity.entity(newBook, contentTypeMediaType);
	final Book book = target("book").request(acceptMediaType).put(bookEntity, Book,class);
	/*
		断言请求结果实体的主键是否为空，因为 POST 请求提交的添加资源操作中，主键的设置是在服务端完成，
		因此客户端成功添加资源后，应关注服务器端返回的实体结果是否有主键信息
	*/
	Assert.assertNotNull(book.getBookId());
}
```

> [!warning] 原文 POST 示例自相矛盾
> 测试名和说明均为 POST，但实际调用 `.put(...)`；`Book,class` 也应为 `Book.class`。另外构造请求前已用 `clientBookSequence` 设置 ID，与“主键由服务端完成”矛盾。正确设计应明确谁生成 ID，并用 `post(bookEntity, Book.class)` 或返回 `201 Created + Location`。

##### 3.1.5 WebDAV 扩展方法

**WebDAV** 扩展 HTTP/1.1 以支持远程文件协作：

| 方法 | 语义 |
|---|---|
| `PROPFIND` | 查询 XML 属性或远程目录结构 |
| `PROPPATCH` | 原子修改/删除资源的多个属性 |
| `MKCOL` | 创建集合/目录 |
| `COPY` | 从一个 URI 复制到另一个 URI |
| `MOVE` | 移动资源 |
| `LOCK` | 加共享锁或独占锁 |
| `UNLOCK` | 解锁资源 |

原文认为扩展方法会增加专用方法词汇，弱化统一接口，建议标准方法无法表达时再采用。JAX-RS 2.0 可用 `@HttpMethod` 定义扩展注解：

```java
@Target({ElementType.METHOD})
@Retention(RetentionPolicy.RUNTIME)
@HttpMethod(value="MOVE")
@Documented
public @interface MOVE{}
```

```java
@Path("book")
public interface BookResource {
	@MOVE
	public boolean moveBooks(Books books);
}
```

测试通过通用 `method("MOVE")` 发送请求，并切换 Grizzly connector：

```java
public class HttpMethodTest extends JerseyTest {
	@Override
	proteced Application configure() {
		ResourceConfig resourceConfig = new ResourceConfig(EBookResourceImpl.class);
		return resourceConfig;
	}
	
	@Override
	protected void configureClient(ClientConfig clientConfig) {
		// 中文注释：默认连接器只支持标准 HTTP 方法，扩展方法改用 Grizzly
		clientConfig.connectorProvider(new GrizzlyConnectorProvider());
		super.configureClient(clientConfig);
	}

	@Test
	public void testPOST() {
		final Response response = target("book").request().method("MOVE");
		Boolean result = response.readEntity(Boolean.class);
		Assert.assertEquals(Boolea.TRUE, result);
	}
}
```

> [!warning] 原文代码拼写
> `proteced` 应为 `protected`，`Boolea.TRUE` 应为 `Boolean.TRUE`，测试名 `testPOST` 与实际 `MOVE` 不一致。连接器是否支持任意方法必须单独验证。

#### 3.2 REST 资源定位

URI 设计必须面向资源、直观且可演进。单看 URI 不能唯一确定接口；真正分派键至少包含 **HTTP 方法 + URI + 请求媒体类型 + 可接受响应类型**。

##### 3.2.1 资源地址的设计

标准结构：

```text
scheme://host:port/path?queryString
```

| 部分 | 作用 | 示例 |
|---|---|---|
| `scheme` | 协议 | `http` / `https` |
| `host` | 主机名 | `localhost` |
| `port` | 端口 | `8080` |
| `path` | 用 `/` 表达资源/子资源层级 | `/books/123` |
| `?` | 分隔 path 与 query | `?` |
| `queryString` | 过滤、分页、排序等作用域；`&` 分隔键值 | `start=0&size=10` |

原例：

```text
http://localhost:8080/simple-service-webapp-spring-jpa-query/webapi/books/book?id=1
```

```text
requestURI = ContextPath + ServletPath + PathInfo
requestURL = http://localhost:8080 + requestURI
```

- `ContextPath` 取决于服务器部署/应用配置。
- `ServletPath` 与 `@ApplicationPath` 或 `web.xml` 映射有关。
- `PathInfo` 来自资源类、子资源及方法的 `@Path`。

**CRUD 与作用域示例**

| 功能 | 推荐接口 |
|---|---|
| 创建集合成员 | `POST /books` |
| 客户端指定 ID 创建 | `PUT /books/{id}` |
| 删除 | `DELETE /books/{id}` |
| 更新 | `PUT /books/{id}` |
| 查询全部 | `GET /books HTTP/1.1` |
| 主键查询 | `GET /books/{id} HTTP/1.1`，或原文备选 `GET /books?id=12345678` |
| 分页 | `GET /books?start=0&size=10` |
| 限制与排序 | `GET /books?limit=100&sort=bookname` |
| 有序范围（原文风格） | `GET /books/01,2002-12,2014` |
| 矩阵条件（原文风格） | `GET /books/restful;program=java;type=web` |

- 逗号 `,` 被原文用于有顺序的组合范围，如 `01,2002-12,2014`。
- 分号 `;` 表达路径段上的无序 **矩阵参数**，如 `program=java;type=web`。
- 对“借阅、折旧、下载”等动作，可优先把动作建模为子资源/任务资源；原文也给出查询参数动词或局部引入 RPC 的折中。

> [!warning] 一个资源可以有多个 URI 的代价
> 原文允许一个资源拥有多个 URI；工程上若多个 URI 都是主标识，会造成缓存键、链接与监控分裂。应选 canonical URI，其余入口使用重定向或明确关系。

##### 3.2.2 `@QueryParam` 注解

`@QueryParam` 从查询字符串按名称注入参数；`@DefaultValue` 在参数缺失时提供文本默认值。

```java
// 参数定义为 final，即输入参数只作逻辑算法的依据使用，其本身不会被修改
public Yijings getByPaging(@QueryParam("start") final int start,
                           @QueryParam("size") final int size) {
	int listSize = globalList.size();
	final int max = size > listSize ? listSize : size;
	for (int i=0, index=start ; i<max ; i++) {
		final Yijing yijing = globalList.get(index+i);
		// 每个资源条目的 URI 存入返回值，保证连通性
		final URI localtion = ub.clone().queryParam("id", yijing,getSequence()).build();
		final Link link = new Link("detail", location.toASCIIString(), MediaType.APPLICATION_XML);
		links.add(link);
		yijings.add(yijing);
	}
	result.setLinks(links);
	return result;
}
```

三个接口形态：

```text
/query-resource/yijings?start=24&size=10
/query-resource/sorted-yijings?limit=5&sort=pronounce
/query-resource/yijings?id=8
```

默认值示例：

```java
@DefaultValue("1000") @QueryParam("size") final Integer pageSize
```

> [!warning] 原文分页代码边界疑点
> `max` 只比较 `size` 和 `listSize`，循环却从 `start` 取 `index+i`，当 `start + max > listSize` 时可能越界；更合理的数量上限应考虑剩余元素 `listSize - start`。`localtion` 与 `location` 也拼写不一致。

##### 3.2.3 `@PathParam` 注解

`@Path` 可包含 `{name}` 或 `{name: regex}` 模板；匹配成功后，`@PathParam("name")` 把文本转换并注入参数。

```java
@GET
@PATH("{from:\\d+}-{to:\\d+}")
public String getByCondition(@PathParam("from") final Integer from,
                             @PathParam("to") final Integer to) {
}
```

可匹配 `/path-resource/199-1999`。原文写 `@PATH`，标准注解是大小写敏感的 `@Path`。

路径参数和查询参数可组合：

```java
@Path("{user: [a-zA-Z][a-zA-Z_0-9]*}")
@Produces(MediaType.TEXT_PLAIN)
public String getUserInfo(@PathParam("user") final String user,
                          @DefaultValue("shen yang") @QueryParam("home")
                          final String hometwon) { }
```

变长路径用正则与 `List<PathSegment>`：

```java
@GET
@Path("{region:.+}/shenyang/{district:\\w+}")
public String getByAddress(@PathParam("region") final List<PathSegment> region,
                           @PathParam("district") final String district) {
    final StringBuilder result = new StringBuilder();
    for(final PathSegment pathSegment : region) {
	   // 获取每个子资源片段的名称
	   result.append(pathSegment.getPath()).append("-");
	}
	result.append("shenyang-"+district);
	...
}
```

矩阵参数可整体读取：

```java
@Path("q/{condition}")
public String getByCondition3(@PathParam("condition") final PathSegement condition) {
	...
	final MultivaluedMap<String, List<String>> matrixParamters = condition.getMatrixParameters();
	final Iterator<Entry<String, List<String>>> iterator = matrixParamters.entrySet.iterator();
	...
}
```

对 `path-resource/q/restful;program=java;type=web`，原文期望得到：

```text
[program=[java], type=[web]]
```

> [!warning] 原文类型/泛型拼写
> `PathSegement` 应为 `PathSegment`；`getMatrixParameters()` 通常返回 `MultivaluedMap<String,String>`，原文再写成 `MultivaluedMap<String,List<String>>` 会形成多一层列表；`entrySet.iterator()` 也缺少括号。

`@MatrixParam` 可直接逐项注入：

```java
@Path("q/{condition}")
public String getByCondition4(@PathParam("condition") final PathSegement condition,
                              @MatrixParam("program") final String program,
                              @MatrixParam("type") final String type) {
}
```

##### 3.2.4 `@FormParam` 注解

`@FormParam` 读取 `Content-Type: application/x-www-form-urlencoded` 的表单字段；`@Encoded` 禁止容器自动解码该参数。

```java
@Path("form-resource")
public class FormResource {
	@POST
	public String newPassword(
		@DefaultValue("feuyuex") @FormParam(FormResouce.USER) final String user,
		@Encoded @FormParam(FormResource.PW) final String password,
		@Encoded @FormParam(FormResource.NEW) final String newpassword,
		@FormParam(FormResource.VNPW) final String verfication) {
	}
}
```

```java
@Test
public void testPost2() {
	final Form form = new Form();
	form.param(FormResource.USER, "feyeux");
	form.param(FormResource.PW, "北京");
	form.param(FormResource.NPW, "上海");
	form.param(FormResource.VNPW, "上海");
	final String result = target("form-resource").request().post(
		Entity.entity(form, MediaType.APPLICATION_FORM_URLENCODED_TYPE), String.class);
	assertEquals(result, "feuyuex:%E5%8C...:上海 ")；
}
```

`password` 和 `newpassword` 标 `@Encoded` 后收到百分号编码文本；未标注的字段由容器解码。原文展示“北京”的截断编码 `%E5%8C...`，不是可直接断言的完整值。

> [!warning] `@Encoded` 不是安全措施
> 它只控制 URI/form 的百分号解码，不提供加密、口令保护或输入消毒。原示例把密码置于普通表单仅用于参数机制演示。

##### 3.2.5 `@BeanParam` 注解

`@BeanParam` 把多来源参数聚合为自定义 Bean，减少资源方法形参：

```java
@GET
@Path("{region:.+}/shenyang/{district:\\w+}")
public String getByAddress(@BeanParam JaxrsGideParam param) {}
```

```java
public class Jaxrs2GuideParam {
	// 这些字段定义一个参数组合
	@HeaderParam("accept")
	private String acceptParam;
	@PathParam("region")
	private String regionParam;
	@PathParam("district")
	private String districtParam;
	@QueryParam("station")
	private String stationParam;
	@QueryParam("vechicle")
	private String vehicleParam;
}
```

它同时演示：

- `@HeaderParam("accept")`：读取指定 HTTP Header。
- `@PathParam`：读取 URI 模板值。
- `@QueryParam`：读取查询字符串。
- Bean 可在字段或 setter/构造参数上组合这些注入点。

原文请求与字段存在多处拼写差异：`JaxrsGideParam`/`Jaxrs2GuideParam`、`vechicle`/`vichicle`、`Works`/`Workers`，且请求路径与正则示例不完全一致。应统一参数名后再运行。

##### 3.2.6 `@CookieParam` 注解

```java
@GET
public String getHeaderParams(
	@CookieParam("longitude") final String longitude,
	@CookieParam("latitude") final String latitude,
	@CookieParam("population") final double population,
	@CookieParam("area") final int area) {
	return longitude+","+latitude+","+...;
}
```

```java
final Builder request = target(path).request();
request.cookie("longitude", "123.38");
request.cookie("latitude", "43.38");
String result = request.get().readEntity(String.class);
```

`@CookieParam` 按 cookie 名取字符串并执行类型转换；若缺失而目标为基本类型，需注意默认值（如 `0`）与“未提供”无法区分，可配合包装类型或 `@DefaultValue`。

##### 3.2.7 `@Context` 注解

`@Context` 注入运行时上下文，而非从单个字符串参数转换：

```java
public String getByAddress(
	@Context final Application application,
	@Context final Request request,
	@Context final javax.ws.rs.ext.Providers prodiver,
	@Context final UriInfo uriInfo,
	@Context final HttpHeaders headers) {
}
```

`UriInfo` 常用读取：

```java
final MultivaluedMap<String, String> pathMap = uriInfo.getPathParameters(); // 路径参数
final MultivaluedMap<String, String> queryMap = uriInfo.getQueryParameters(); // 查询参数
final List<PathSegment> segmentList = uriInfo.getPathSegments();
final MultivaluedMap<String, String> headerMap = uriInfo.getRequestHeaders();
```

> [!warning] 原文 API 归属错误
> `getRequestHeaders()` 属于 `HttpHeaders`，不属于标准 `UriInfo`。应使用已注入的 `headers.getRequestHeaders()`；`prodiver` 只是变量拼写错误。

**JAX-RS 参数注解速查（全集）**

| 注解 | 来源/作用 | 取值示例 |
|---|---|---|
| `@Path` | 类/方法 URI 模板 | `@Path("books/{id}")` |
| `@GET` | GET 方法 | `@GET public Book get(...)` |
| `@POST` | POST 方法 | `@POST public Response create(Book b)` |
| `@PUT` | PUT 方法 | `@PUT public Book replace(Book b)` |
| `@DELETE` | DELETE 方法 | `@DELETE public void delete(...)` |
| `@HEAD` | HEAD 方法，无响应实体 | `@HEAD public Response metadata()` |
| `@OPTIONS` | OPTIONS 方法/能力查询 | `@OPTIONS public Response options()` |
| `@Produces` | 可生成的响应媒体类型 | `@Produces({"application/json","application/xml"})` |
| `@Consumes` | 可消费的请求媒体类型 | `@Consumes("application/json")` |
| `@PathParam` | URI 模板变量 | `/books/42` → `@PathParam("id") long id` 得 `42` |
| `@QueryParam` | 查询参数 | `?page=2` → `@QueryParam("page") int page` 得 `2` |
| `@MatrixParam` | 路径段矩阵参数 | `/books;lang=zh` → `@MatrixParam("lang")` 得 `zh` |
| `@HeaderParam` | HTTP Header | `X-Trace-Id: abc` → 值 `abc` |
| `@CookieParam` | Cookie | `sid=xyz` → 值 `xyz` |
| `@FormParam` | URL 编码表单字段 | `user=alice` → 值 `alice` |
| `@BeanParam` | 聚合多种参数注入 | `SearchParams` 同时容纳 page/header/path |
| `@DefaultValue` | 参数缺失时的文本默认值 | `@DefaultValue("1000") Integer size` |
| `@Encoded` | 禁止自动百分号解码，可标参数/方法/类 | `%E5%8C...` 保持编码文本 |
| `@Context` | 注入请求/应用上下文 | `UriInfo`、`HttpHeaders`、`Request`、`Providers` |

#### 3.3 REST 传输格式

REST 常用 XML、JSON，但 JAX-RS 实体机制可处理基本类型、字节/字符流、文件和自定义类型。选择由 Java 类型、`Content-Type`、`Accept` 与已注册 Provider 共同决定。

##### 3.3.1 基本类型

```java
@POST
@Path("b")
public String postBytes(final byte[] bs) {
	return new String(bs);
}
```

```java
final String message = "Test";
final Builder request = target(path).path("b").request();
// byte[] 数组使用 text/plain 作为请求媒体类型
final Response response = request.post(Entity.entity(message,MediaType.TEXT_PLAIN_TYPE), Response.class);
String result = response.readEntity(String.class);
Assert.assertEquals(message, result);
```

Jersey 支持 Java 基本/包装类型及常见 JDK 类型；但字节与字符串互转应明确 charset，原例 `new String(bs)` 使用平台默认编码，不适合作为跨环境协议约定。

##### 3.2.2 文件类型（原文编号，疑为 3.3.2）

> [!warning] 原文编号冲突
> 本节位于 3.3.1 与 3.3.3 之间，却标为 `3.2.2`，并与前面的 `3.2.2 @QueryParam` 重号；按原编号保留，逻辑上应为 `3.3.2`。

```java
@POST
@Path("f")
public File postFile(final File f) throws Exception {
	BufferedReader br = new BufferedReader(new FileReader(f));
}
```

```java
final URL resource = getClass().getClassLoader().getLoader("gua.txt");
final String file = resource.getFile();
final File f = new File(file);
final Builder request = target(path).path("f").request();
Entity<File> e = Entity.entity(f, MediaType.TEXT_PLAIN_TYPE);
final Response response = request.post(e, Response.class);
File result = response.readEntity(File.class);
BufferedReader br = new BufferedReader(new FileReader(result));
```

> [!warning] `File` 不是跨网络文件句柄
> HTTP 上传的是文件内容字节，不会让服务端直接访问客户端磁盘路径。原资源方法声明返回 `File` 却没有 `return`，`getLoader` 也疑为 `getResource`，因此片段不可直接编译。媒体类型在文字中写 `text/html`，测试却用 `text/plain`，存在矛盾。

##### 3.3.3 `InputStream` 类型

```java
@POST
@Path("bio")
public String postStream(final InputStream is) throws Exception {
	BufferedReader br = new BufferedReader(new InputStreamReader(is));
	...
}
```

```java
final InputStream resource = getClass().getClassLoader().getResourceAsStream("gua.txt");
final Builder request = target(path).path("bio").request();
Entity<InputStream> e = Entity.entity(resource, MediaType.TEXT_PLAIN_TYPE);
final Response response = request.post(e, Response.class);
String result = response.readEntity(String.class);
```

流式实体避免一次性把大内容装入内存，但资源方法必须明确关闭责任、字符编码和最大体积；客户端读完/关闭 `Response` 才能归还连接。

##### 3.3.4 `Reader` 类型

字符流形式与 `InputStream` 相同，只把实体参数换成 `Reader`。`Reader` 已包含字符解码层，适合文本；`InputStream` 保留原始字节，适合二进制或自选解码。

##### 3.3.5 XML 类型

Jersey 支持两条 XML 路径：

| 标准 | 模型 | 优点 | 代价 |
|---|---|---|---|
| JAXP | DOM、SAX、StAX；输入 `DOMSource`/`SAXSource`/`StreamSource` | 精确控制解析过程，适合流式/树式处理 | 业务代码需显式解析 XML |
| JAXB | 注解驱动的 POJO/XML 绑定 | 资源方法直接收发领域对象 | 依赖绑定模型和 Provider 配置 |

JAXP 原始方法族：

```java
@POST
@Path("stream")
@Consumes(MediaType.APPLICATION_XML)
@Produces(MediaType.APPLICATION_XML)
public StreamSource getStreamSource(javax.xml.transform.StreamSource streamSource) {
	return streamSource;
}
...
public SAXSource getStreamSource(javax.xml.transform.sax.SAXSource saxSource) {
	return saxSource;
}
...
public DOMSource getStreamSource(javax.xml.transform.dom.DOMSource domSource) {
	return domSource;
}
...
public Document getStreamSource(org.w3c.dom.Document document) {
	return document;
}
```

JAXB 可接收 `JAXBElement<Book>` 或直接接收 POJO：

```java
@POST
@Path("jaxb")
@Consumes(MediaType.APPLICATION_XML)
@Produces(MediaType.APPLICATION_XML)
public Book getEntity(JAXBElement<Book> bookElement) {
	Book book = bookElement.getValue();
	return book;
}

@POST
@Consumes({MediaType.APPLICATION_XML, MediaTYPE.APPLICATION_JSON})
@Produces(MediaType.APPLICATION_XML)
public Book getEntity(Book book) {
	return book;
}
```

```java
@XmlRootElement
public class Book implements Serializable {
	@XmlAttribute(name="bookId")
	public Long getBookId() { return bookId; }
	@XmlAttribute(name="bookName")
	public Long getBookName() { return bookName; }
	@XmlAttribute(name="publisher")
	public Long getPublisher() { return publisher; }
}
```

原文建议大数据量、无外部 schema 约束时用 XML 属性减少包体，但这不是普遍规则：属性不适合复杂嵌套/可重复内容，可读性和 schema 语义也应一起权衡。

Jersey 默认启用 `XMLConstants.FEATURE_SECURE_PROCESSING`；原文给出关闭 XML 安全处理的配置：

```java
@ApplicationPath("/*")
public class XXXResourceConfig extends ResourceConfig {
	public XXXResourceConfig() {
		packages("xxx.yyy.zzz");
		property(MessageProperties.XML_SECURITY_DISABLE, Boolean.TRUE);
	}
}
ClientConfig config = new ClientConfig();
config.property(MessageProperties.XML_SECURITY_DISABLE, Boolean.TRUE);
```

> [!warning] 不要用关安全特性解决模型过大
> 原文建议在属性/元素过多触发 `well-formedness error` 时设 `XML_SECURITY_DISABLE=true`。这会弱化 XML 安全防护，可能重新暴露实体扩展等风险；应先确认真正报错原因并调整合法上限/模型，不能把禁用安全作为默认调优。

##### 3.3.6 JSON 类型

Jersey 2 时代四种 JSON 方案：

| 能力 | MOXy | JSON-P | Jackson | Jettison |
|---|---:|---:|---:|---:|
| POJO-based JSON Binding | 是 | 否 | 是 | 否 |
| JAXB-based JSON Binding | 是 | 否 | 是 | 是 |
| Low-level parsing/processing | 否 | 是 | 否 | 是 |
| 典型模型 | JAXB/POJO 绑定 | `JsonObject`/`JsonArray` | 流、树、数据绑定 | XML↔JSON 映射 |

> [!note] Provider 选择
> MOXy/Jackson 更适合领域 POJO 绑定；JSON-P 是标准 JSON 对象模型/流处理 API，不是 JSONP；Jettison 从 XML 映射 JSON，输出形态受映射规则影响。项目应只启用预期 Provider，避免同一媒体类型出现模糊选择。

###### 3.3.6.1 使用 MOXy 处理 JSON

Jersey 的 `MoxyJsonFeature` 默认可被自动发现；可分别禁用：

```text
CommonProperties.MOXY_JSON_FEATURE_DISABLE  // 服务端与客户端
ServerProperties.MOXY_JSON_FEATURE_DISABLE  // 服务端
ClientProperties.MOXY_JSON_FEATURE_DISABLE  // 客户端
```

```java
@ApplicationPath("/api/*")
public class JsonResourceConfig extends ResourceConfig {
	public JsonResourceConfig() {
		register(BookResource.class);
		/*
		   property(org.glassfish.jersey.CommonProperties.MOXY_JSON_FEATURE_DISABLE,true);
		*/
	}		
}
```

资源类可把媒体类型放到类级，覆盖全部方法：

```java
@Path("books")
@Consumes(MediaType.APPLICATION_JSON)
@Produces(MediaType.APPLICATION_JSON)
public class BookResource {
	private static final HashMap<Long, Book> memoryBase;
	static {
		memoryBase = com.google.common.collect.Maps.newHashMap();
		memoryBase.put(1L, new Book(1L, "java Restful Web"));
		memoryBase.put(2L, new Book(2L, "java Restful Web"));
	}
	
	@GET
	public books getBooks() {
		final List<Book> bookList = new ArrayList<>();
		final Set<Map.Entry<Long, Book>> entries = BookResource.memoryBase.entrySet();
		final Iterator<Entry<Long, Book>> iterator = entries.iterator();
		while (iterator.hasNext()) {
			final Entry<Long, Book> cursor = iterator.next();
			bookList.add(cursor.getValue());
		}
		final Books books = new Books(bookList);
		return books;
	}
}
```

多语言接口可声明字符集；原文还给出 JSONP 媒体类型：

```java
@Produces({"application/x-javascript;charset=UTF-8", "application/json;charset=UTF-8"})
```

> [!warning] JSONP 的现代边界
> `application/x-javascript` + JSONP 是脚本回调式跨域旧方案，不等同 JSON。现代 API 通常使用 JSON + CORS；本书示例用于说明媒体类型配置。

**MOXy 与 Jackson Provider 配置对比**

| 项目 | MOXy | Jackson |
|---|---|---|
| Jersey 常用启用方式 | 自动发现 `MoxyJsonFeature`，或显式注册 | 显式 `register(JacksonFeature.class)` |
| 底层 Provider | EclipseLink MOXy；独立场景可使用 `MOXyJsonProvider` | Jackson JAX-RS JSON Provider |
| 注解模型 | JAXB/OXM 为主，也支持 POJO 映射 | Jackson 注解、JAXB 注解或无注解 Bean |
| 定制入口 | MOXy properties / `ContextResolver<JAXBContext>` | `ContextResolver<ObjectMapper>` |
| 客户端 | 可自动发现或配置 `ClientProperties` | 客户端也需注册 `JacksonFeature`/resolver |
| 冲突控制 | 通过 `*_MOXY_JSON_FEATURE_DISABLE` 禁用自动发现 | 明确注册并避免与其他 JSON writer 同时竞争 |

###### 3.3.6.2 使用 JSON-P 处理 JSON

**JSON-P** 是 Java API for JSON Processing；JSONP（JSON with Padding）是通过脚本回调规避旧式跨域限制，两者无关。

禁用属性：

```text
CommonProperties.JSON_PROCESSING_FEATURE_DISABLE
ServerProperties.JSON_PROCESSING_FEATURE_DISABLE
ClientProperties.JSON_PROCESSING_FEATURE_DISABLE
```

格式化输出配置（原文拼写照录）：

```java
@ApplicationPath("/api/*")
public class JsonResourceConfig extends ResourceConfig {
	register(xxx.class);
	property(JsonGenerator.PRETY_PRINGTING, true);
}
```

> [!warning] 原文常量拼写
> `PRETY_PRINGTING` 疑为 `PRETTY_PRINTING`。格式化会增加输出字节和处理成本，只适合调试/可读性优先场景。

核心对象：`JsonObjectBuilder → JsonObject`，`JsonArrayBuilder → JsonArray`。资源方法直接返回 JSON-P 模型：

```java
@GET
public JsonArray getBooks() {
	final JsonArrayBuilder arrayBuilder = Json.createArrayBuilder();
	...
	JsonArray result = arrayBuilder.build();
	return result;
}
```

原测试把结果声明为 `JsonArray` 却调用 `.get(Books.class)`，类型不一致；应按实际实体类型读取，再将 `JsonValue` 转成 `JsonObject`。

###### 3.3.6.3 使用 Jackson 处理 JSON

Jackson 三种处理模型：

1. 流式 API：`JsonParser`/`JsonGenerator` 按事件增量读写。
2. 树模型：`JsonNode` 构成类似 DOM 的内存树。
3. 数据绑定：`ObjectMapper` 在 JSON 与 POJO 间转换，可组合 Jackson/JAXB 注解。

注册示例：

```java
@ApplicationPath("/api/*")
@ApplicationPath("/api/*")
public class JsonResourceConfig extends ResourceConfig {
	register(BookResosurce.class);
	register(JacksonFeature.class);
	// 注册 ContextResolver 的实现类 JsonContextProvider
	register(JsonContextProvider.class);
}
```

> [!warning] 原文重复与拼写
> `@ApplicationPath` 重复两次，`BookResosurce` 拼错；实际代码应只保留一个应用路径并注册正确资源类。

三类 POJO 策略：仅 JAXB 注解、JAXB 与 `@JsonProperty` 混合、无注解 JavaBean。原文说 `@JsonProperty` “定义 XML 属性”是笔误，它定义 JSON 属性名。

`ContextResolver<ObjectMapper>` 根据实体类型提供配置：

```java
@Provider
public class JsonContextProvider implements ContextResolver<ObjectMapper> {
	final ObjectMapper d;
	final ObjectMapper c;
	
	public JsonContextProvider() {
		d = createDefaultMapper();
		c = createCombineMapper();
	}
	
	private static ObjectMapper createCombineMapper() {
		Pair ps = createIntrospector();
		ObjectMapper result = new ObjectMapper();
		result.setDeserializationConfig(result.getDeserializationConfig().witAnnotationIntrospector(ps));
		result.setSerializationConfig(result.getDeserializationConfig().witAnnotationIntrospector(ps));
		return result;
	}
	
	private static ObjectMapper createDefaultMapper() {
		ObjectMapper result = new ObjectMapper();
		result.configure(Feature.INDENT_OUTPUT,true);
		return result;
	}
	
	private static Pair createIntrospector() {
		AnnotationIntrospector p = new JacksonAnnotationIntrospector();
		AnnotationIntrospector s = new JaxAnnotationIntrospector();
		return new Pair(p, s);
	}
	
	@Override
	public ObjectMapper getContext(Class<?> type) {
		if (type == JsonHybridBook.class) {
			return c;
		} else {
			return d;
		}
	}
}
```

`JsonHybridBook` 使用组合 mapper，其他类型使用默认 mapper。服务端和客户端都注册：

```java
ResourceConfig config = new ResourceConfig(BookResource.class);
config.register(JacksonFeature.class);

// 客户端也注册 JSON 功能和上下文解析器
config.register(new JacksonFeature());
config.register(JsonContextProvider.class);
```

> [!note] `ContextResolver` 的价值
> `[[ContextResolver]]` 不直接读写实体，而是按上下文类型向 JSON/XML Provider 提供 `ObjectMapper`、`JAXBContext` 等配置对象，实现“不同模型使用不同序列化策略”。

###### 3.3.6.4 使用 Jettison 处理 JSON

Jettison 以 StAX 思路在 XML 与 JSON 间映射，支持 `JETTISON_MAPPED`（默认）和 `BADGERFISH`。

```java
@ApplicationPath("/api/*")
public class JsonResourceConfig extends ResourceConfig {
	register(BookResosurce.class);
	register(JettsionFeature.class);
	register(JsonContextProvider.class);
}
```

`ContextResolver<JAXBContext>` 为不同 POJO 选择映射：

```java
@Provider
public class JsonContextProvider implements ContextResolver<JAXBContext> {
	private final JAXBContext context1;
	private final JAXBContext context2;
	
	public JsonContextProvider() {
		Class[] clz = new Class[]{JsonBook.class, JsonBook2.class, Books.class, Book.class};
		this.context1 = new JettisonJaxbContext(JettisonConfig.DEFAULT, clz);
		this.context2 = new JettisonJaxbContext(JettisonConfig.bagdgerFish().build(), clz);
	}
	
	@Override
	public JAXBContext getContext(Class<?> objectType) {
		if (objectType == JsonBook2.class) {
			return context2;
		} else {
			return context1;
		}
	}
}
```

原文结果对比：

```json
{"jsonBook":{"bookId":1, "bookName":"java"}}
```

```json
{"jsonBook2":{"bookId":{"$":"1""}, "bookName":{"$":"java"}}
```

> [!warning] 原文 BadgerFish JSON 非法
> `"1""` 多了引号，且结尾括号不完整；这里只保留用于识别原文映射形态，不能作为合法 JSON。`bagdgerFish`、`JettsionFeature` 也疑为拼写错误。

#### 3.4 REST 连通性

REST 连通性通过链接让客户端从当前响应发现下一步：

- **Web Link**：在 HTTP `Link` Header 中表达当前资源与目标资源的关系；JAX-RS 用 `javax.ws.rs.core.Link`。
- **HATEOAS**：把链接作为超媒体表述的一部分，客户端根据 `rel` 选择动作并改变应用状态。

##### 3.4.1 过渡型链接

原例展示三种 URI 构造方式：从当前绝对路径追加、用模板逐项解析、用 `UriBuilder` 设置 scheme/host/port/path。

```java
@Path("weblink-resource")
public class WebLinkResource {
	@Context
	UriInfo uriInfo;
	
	@Post
	@Produces(MediaType.APPLICATON_XML)
	@Consumes({MediaType.APPLICATON_XML， MediaType.APPLICATON_JSON， MediaType.TEXT_XML})
	public Response saveBook(final Book book) {
		book.setBookId(newId);
		LinkCache.map.put(newId, book);
		// 方式一：从当前绝对路径追加新 ID
		final UriBuilder ub = uriInfo.getAbsolutePathBuilder();
		final URI location = ub.path(""+newId).build();
		// 方式二：解析 URI 模板
		final String uriTemplate = "http://{host}:{port}/{path}/{param}";
		final URI location2 = UriBuilder.fromUri(uriTemplate)
									.resolveTemplate("host", "loaclhost")
									.resolveTemplate("port", "999");
									.resolveTemplate("path", "weblink-resource");
									.resolveTemplate("param", newId).build();
		// 方式三：链式设置 URI 组件
		final UriBuilder ub3 = uriInfo.getAbsolutePathBuilder();
		final URI location3 = ub3.schema("http").host("localhost").port(999).path("weblink-resource")
		.path(""+newId).build();
		// 返回 201 Created、Location，并附加 view1/view2 链接
		return Response.created(location).link(location2,"view1").link(location3,"view2").entity(book).build();
	}
}
```

> [!warning] 原文代码不可直接编译
> `@Post` 应为 `@POST`，`APPLICATON` 拼错，中文逗号不是 Java 分隔符，`loaclhost` 拼错，连续 `resolveTemplate` 被分号截断，`schema` 通常应为 `scheme`。设计重点是 `Response.created(location)` 产生 `201 + Location`，而不是照抄片段。

##### 3.4.2 结构型链接

原文用包装 POJO 的 `link` 字段模拟 HATEOAS：

```java
@Path("weblink-resource")
public class HATEOASResource {
	@Context
	UriInfo uriInfo;
	
	@Post
	@Produces(MediaType.APPLICATON_XML)
	@Consumes({MediaType.APPLICATON_XML})
	public Response saveBook(final Book book) {	
		book.setBookId(newId);
		LinkCache.map.put(newId, book);
		final UriBuilder ub = uriInfo.getAbsolutePathBuilder();
		final URI location = ub.path(""+newId).build();
		BookWrapper b = new BookWrapper();
		b.setBook(book);
		b.setLink(uri.toString());
		return b;
	}
}
```

> [!warning] 原文签名与返回值矛盾
> 方法声明返回 `Response`，实际返回 `BookWrapper`；变量定义为 `location`，使用时却写 `uri`。应二选一：改返回类型为 `BookWrapper`，或 `return Response.created(location).entity(b).build()`。

> [!info] 建议复习原书图表：Web Link 与 HATEOAS
> Web Link 把关系放在响应头，HATEOAS 把关系嵌入实体；核心结论是客户端依赖稳定的 `rel` 语义发现流程，而不是拼接服务器内部路径。

#### 3.5 REST 响应处理

完整响应应同时设计：HTTP 状态码、响应头、实体 Java 类型、实体媒体类型与异常映射。JAX-RS 常见返回形态有 `void`、`Response`、`GenericEntity<T>` 和自定义/JDK 实体类型。

##### 3.5.1 返回类型

| 返回类型 | 实体 | 默认/典型状态 | 适用场景 |
|---|---|---|---|
| `void` | 无 | `204 No Content` | 成功且无需返回实体，如删除 |
| `Response` | 由 `entity(...)` 指定 | 显式控制 | 需要状态、Header、Location、Cookie 等 |
| `GenericEntity<T>` | 保留泛型运行时类型 | 取决于外层响应 | 返回 `List<Book>` 等受擦除影响的泛型 |
| 自定义/JDK 类型 | 由 Provider 序列化 | 通常 `200 OK` | 简单成功响应 |

```java
@POST
@Path("c")
public Response get(final String s) {
	// 无返回值：return Response.noContent().build();
	// 中文注释：ResponseBuilder 先选 200，再设置实体，最后 build
	return Response.ok().entity("char[] : "+s).build();
}
```

```java
@POST
@Path("b")
public String get(final byte[] bs) {
	return new GenericEntity<String>("byte[]: "+new String(bs), String.class);
}
```

> [!warning] 原文 `GenericEntity` 示例签名错误
> 方法声明返回 `String`，实际返回 `GenericEntity<String>`；应调整返回类型。`GenericEntity` 的重点是保留泛型参数，不是给普通 `String` 增加价值。

**`Response` / `ResponseBuilder` / `Response.Status` 速查**

```java
Response ok = Response.ok(entity).type(MediaType.APPLICATION_JSON).build();
Response created = Response.created(location).entity(entity).build();
Response empty = Response.noContent().build();
Response error = Response.status(Response.Status.NOT_FOUND)
        .type(MediaType.TEXT_PLAIN)
        .entity("book not found")
        .build();
```

| 状态 | 语义 | 设计要点 |
|---|---|---|
| `200 OK` | 成功且通常有实体 | GET/普通处理结果 |
| `201 Created` | 已创建资源 | 应返回 `Location`，可带新资源表述 |
| `202 Accepted` | 已接受但异步未完成 | 提供任务状态 URI/重试信息 |
| `204 No Content` | 成功且无实体 | 不应再写响应 body |
| `304 Not Modified` | 条件 GET 命中缓存 | 无响应实体，复用客户端缓存 |
| `400 Bad Request` | 请求语法/参数无效 | 给稳定错误结构 |
| `404 Not Found` | 目标资源不存在 | 不要以 `200 + null` 代替 |
| `409 Conflict` | 与当前资源状态冲突 | 并发版本/业务状态冲突 |
| `412 Precondition Failed` | `If-Match` 等条件失败 | 乐观并发控制 |
| `415 Unsupported Media Type` | 请求 `Content-Type` 无可消费方法 | 检查 `@Consumes`/Reader |
| `406 Not Acceptable` | 无法生成客户端接受的类型 | 检查 `Accept`/`@Produces`/Writer |
| `500 Internal Server Error` | 未处理服务端异常 | 不泄露堆栈和内部信息 |

##### 3.5.2 处理异常

`WebApplicationException` 携带可转为 HTTP 响应的信息。原文列出：

- `RedirectionException`：3xx。
- `ClientErrorException`：4xx；其子类如 `NotFoundException` 对应 404。
- `ServerErrorException`：5xx。

自定义异常原例：

```java
public class JaxrsGuideNotFoundException extends WebApplicationException {
	public JaxrsGuideNotFoundException() {
		super(javax.ws.rs.core.Response.Status.NOT_FOUND);
	}
	
	public JaxrsGuideNotFoundException(String message) {
		super(message);
	}
}
```

通用映射 Provider：

```java
@Provider
public class EntityNotFoundMapper implements ExceptionMapper<Jaxrs2GuideNotFoundException> {
	@Override
	public Response toResponse(final Jaxrs2GuideNotFoundException ex) {
		return Response.status(404).entity(ex.getmessage()).type("text/plain").build();
	}
}
```

`[[ExceptionMapper]]` 把指定异常统一转换为 `Response`，避免每个资源方法重复 `try/catch`。应注册为 `@Provider` 或显式加入 `Application`。

> [!warning] 原文异常类名与方法拼写
> Mapper 泛型是 `Jaxrs2GuideNotFoundException`，前面定义的却是 `JaxrsGuideNotFoundException`；`getmessage()` 应为 `getMessage()`。带 `message` 的构造器只调用 `super(message)` 是否仍得到 404 需核验，稳妥做法是显式附带 `Response.Status.NOT_FOUND`。

#### 3.6 REST 内容协商

客户端通过 `Accept`、`Accept-Charset`、`Accept-Language`、`Accept-Encoding` 描述偏好；服务端从可用表述中选出最佳结果。JAX-RS 资源方法匹配主要直接支持媒体类型，其他维度可结合 Header/API/过滤器处理。

> [!warning] 原文 Header 拼写
> 多处写成 `Accpet`，正确为 `Accept`。Header 名大小写不敏感，但字母顺序不能拼错。

##### 3.6.1 `@Produces` 注解

`@Produces` 声明响应实体类型，可放在类或方法上。客户端 `Accept` 的 `q` 表示客户端偏好；服务端媒体类型声明可用 `qs` 表示服务端相对质量。

```java
@Path("conn-resource")
public class ConnegResource {
	@GET
	@Path("{id}")
	@Produces(MediaType.APPLICATON_XML)	
	public Book getJaxbBook(@PathParam("id") final Long bookId) {	
		return new Book(bokId);
	}
	
	@GET
	@Path("{id}")
	@Produces(MediaType.APPLICATON_JSON)	
	public Book getJsonBook(@PathParam("id") final Long bookId) {	
		return new Book(bokId);
	}
}
```

客户端偏好 JSON：

```java
WebTarget path = target("conneg-resource").path("123");
Builder request = path.request();
request.header("Accpet", "application/xml;q=0.1,application/json;q=0.2");
```

单方法声明服务端质量：

```java
@GET
@Produces({"application/json; qs=.9", "application/xml; qs=.5"})
public Book getBook(@PathParam("id") final Long bookId) {	
	return new Book(bokId);
}
```

选择时综合：具体程度、客户端 `q`、服务端 `qs` 与实现匹配规则。原文声称在未给 `Accept` 或质量完全相等时 XML 必然优先，这不应当作跨实现保证；应通过明确默认媒体类型或避免同等歧义来稳定行为。

> [!warning] 原文代码拼写
> `APPLICATON_XML/JSON` 应为 `APPLICATION_XML/JSON`，`bokId` 应为 `bookId`，`Accpet` 应为 `Accept`。

##### 3.6.2 `@Consumes` 注解

`@Consumes` 只声明资源方法可读取哪些**请求实体媒体类型**，用于方法筛选，不表示响应内容协商：

```java
@Consumes({MediaType.APPLICATON_XML, MediaType.APPLICATON_JSON})
```

- 请求 `Content-Type` 匹配其中之一，方法才有资格处理。
- 没有可消费该类型的资源方法/Reader 时，返回 `415 Unsupported Media Type`。
- 响应类型由 `@Produces` 与 `Accept` 决定；不要把 `Content-Type` 和 `Accept` 对调。

> [!note] 请求分派的完整心智模型
> 先用 HTTP 方法和 URI 模板筛选候选资源方法，再依据请求 `Content-Type` 匹配 `@Consumes`，依据 `Accept` 匹配 `@Produces`，最后由对应 `MessageBodyReader`/`MessageBodyWriter` 完成 Java 类型与实体流转换。

> [!question] 本章自测
> 若客户端发送 `Content-Type: application/json`、`Accept: application/xml;q=.8, application/json;q=.5`，资源方法只 `@Consumes(application/xml)`、`@Produces(application/xml)`，应先遇到 415 还是执行后返回 XML？为什么？

## 第4章 REST 请求处理

> [!abstract] 本章主线
> JAX-RS 请求并非“匹配资源方法后直接调用”：客户端和服务端之间依次经过 Filter、Interceptor、`MessageBodyReader`/`MessageBodyWriter`、资源方法和异常映射。Provider 是横向扩展机制，名称绑定/动态绑定控制作用域，`@Priority` 控制链内顺序。

#### 4.1 REST 和 AOP

Jersey 可借助 GlassFish **HK2** 提供容器级 AOP 能力，无须依赖 Spring AOP。开发者实现标准扩展接口并注册，运行时就在请求处理的特定节点调用：

| 扩展点 | 面向对象 | 典型用途 |
|---|---|---|
| Filter | 请求/响应元数据和流程 | 认证、授权、Header、CORS、短路响应、日志 |
| Reader/Writer Interceptor | 实体输入/输出流 | GZIP、签名、加解密、统计字节数 |
| MessageBodyReader/Writer | 字节流与 Java 实体转换 | JSON/XML/自定义媒体类型 |
| ExceptionMapper | 异常到 HTTP 响应 | 统一错误码和错误实体 |
| ContextResolver | 向其他 Provider 提供上下文配置 | `ObjectMapper`、`JAXBContext` |
| ParamConverterProvider | 字符串参数到业务类型 | `String ↔ LocalDate/自定义 ID` |

> [!warning] 与方法级代理的区别
> JAX-RS Filter/Interceptor 围绕 HTTP 消息管线工作，不等同于“拦截某个 Java 方法”的通用 AOP。需要事务、领域审计等业务切面时，仍应使用与容器生命周期兼容的机制。

#### 4.2 Providers 详解

`javax.ws.rs.ext.Providers` 是查找已注册 Provider 的上下文接口，可用 `@Context` 注入。原始接口：

```java
public abstract interface Providers {
	public abstract <T> MessageBodyReader<T> getMessageBodyReader(
		Class<T> paramClass, Type paramType, Annotation[] paramArrayOfAnnotation,
		MediaType paramMediaType);

	public abstract <T> MessageBodyWriter<T> getMessageBodyWriter(
		Class<T> paramClass, Type paramType, Annotation[] paramArrayOfAnnotation,
		MediaType paramMediaType);

	public abstract <T extends Throwable> ExceptionMapper<T> getExceptionMapper(Class<T> paramClass);

	public abstract <T> ContextResolver<T> getContextResolver(
		Class<T> paramClass, MediaType paramMediaType);
}
```

**注册方式与作用域**

| 方式 | 示例 | 特点 |
|---|---|---|
| 自动发现 | 类标 `@Provider` | 由实现扫描加载；部署环境要确认扫描范围 |
| 标准类注册 | `Application#getClasses()` | 返回类，由运行时实例化与管理 |
| 标准单例注册 | `Application#getSingletons()` | 返回对象，整个应用共享该实例 |
| Jersey 编程注册 | `ResourceConfig.register(MyProvider.class)` | 明确、便于测试，是 Jersey 扩展 |
| 包扫描 | `ResourceConfig.packages("com.example")` | 方便但依赖实现与扫描配置 |

`@Provider` 只是标记可发现组件；若自动发现被禁用或包不在扫描范围，仍需显式注册。

**资源类生命周期**

| 生命周期 | 创建时机 | 状态/线程安全要求 | 参数注入注意 |
|---|---|---|---|
| per-request（默认） | 每个请求创建一个资源实例 | 实例字段通常只服务当前请求 | 构造/字段注入可绑定当前请求上下文 |
| singleton | 应用共享一个实例；如放入 `getSingletons()` | 多线程并发访问，实例字段必须线程安全 | 不应把请求专属的代理值固化为构造期数据 |

> [!warning] 生命周期会改变语义
> 第 2 章 `DeviceResource` 构造器里 `new DeviceDao()`：per-request 会让假数据库每次重置；改成 singleton 又会使所有线程共享可变状态。正确做法是把持久化服务交给受管理、线程安全且生命周期明确的组件，而不是靠资源实例保存业务状态。

**参数转换规则与 `ParamConverterProvider`**

`@PathParam`、`@QueryParam`、`@HeaderParam` 等先得到字符串，再按目标 Java 类型转换。常见规则包括：

1. 目标为 `String`，直接使用文本。
2. 目标类型存在接收单个 `String` 的 public 构造器，可据此构造。
3. 目标类型存在静态 `valueOf(String)` 或规范支持的 `fromString(String)`，可调用转换。
4. 集合类型可接收重复参数值；基本类型缺失时与包装类型的 `null` 语义不同。
5. 自定义规则通过 `ParamConverterProvider#getConverter(...)` 返回 `ParamConverter<T>`。

```java
@Provider
public class BookIdConverterProvider implements ParamConverterProvider {
    @Override
    public <T> ParamConverter<T> getConverter(Class<T> rawType, Type genericType,
                                               Annotation[] annotations) {
        // 中文注释：只为 BookId 类型提供转换器；其他类型交给后续 Provider
        if (rawType != BookId.class) {
            return null;
        }
        return (ParamConverter<T>) new ParamConverter<BookId>() {
            @Override
            public BookId fromString(String value) {
                return new BookId(Long.valueOf(value));
            }
            @Override
            public String toString(BookId value) {
                return String.valueOf(value.getValue());
            }
        };
    }
}
```

> [!note] Provider 选择
> 实体 Provider 按 Java 原始类型、泛型类型、注解和媒体类型判断；参数转换器按 raw/generic type 与注解判断；多个候选再受 `@Priority` 和实现选择算法影响。返回 `null` 表示“本 Provider 不处理”，不是转换结果为空。

##### 4.2.1 实体 Providers

Jersey 之所以能处理字节数组、字符串、文件、流、XML、JSON，是因为运行时拥有相应的 `MessageBodyReader<T>` 和 `MessageBodyWriter<T>`。

###### 4.2.1.1 `MessageBodyReader`

`[[MessageBodyReader]]<T>` 把 HTTP 请求实体流反序列化为 Java 对象：

```java
public abstract interface MessageBodyReader<T> {
	public abstract boolean isReadable(
		Class<?> paramClass, Type paramType,
		Annotation[] paramArrayOfAnnotation, MediaType paramMediaType);
	
	public abstract T readFrom(
		Class<T> paramClass, Type paramType,
		Annotation[] paramArrayOfAnnotation, MediaType paramMediaType,
		MultivaluedMap<String, String> paramMultivaluedMap,
		InputStream paramInputStream)
		throws IOException, WebApplicationException;
}
```

选择分两步：

1. `isReadable(...)` 判断该 Reader 是否支持当前原始类型、泛型、注解和媒体类型。
2. 选中后 `readFrom(...)` 读取请求 Header 与输入流，返回资源方法实体参数。

字节数组 Reader 的原始判断：

```java
public boolean isReadable(Class<?> type, Type genericType,
                          Annotation[] annotations, MediaType mediaType) {
    // 中文注释：只接受 byte[]，其他类型由别的 Reader 处理
    return type == byte[].class;
}
```

注册 Reader 有两种方式：实现类标 `@Provider` 自动发现，或加入 `Application`/`ResourceConfig`。

###### 4.2.1.2 `MessageBodyWriter`

`[[MessageBodyWriter]]<T>` 把 Java 对象序列化到 HTTP 响应实体流；核心方法是：

- `isWriteable(...)`：判断当前类型/泛型/注解/媒体类型能否写。
- `writeTo(...)`：设置必要 Header 并把对象写入输出流。

同一种格式的 Provider 常同时实现 Reader 和 Writer，使请求/响应双向转换保持一致，但规范不要求必须成对。

> [!warning] 不要在 `isReadable/isWriteable` 做重工作
> 这些方法属于候选选择阶段，应快速、无副作用。真正的解析、序列化和 I/O 放进 `readFrom/writeTo`。

###### 4.2.1.3 `MessageBodyWorkers`

Jersey 的 `MessageBodyWorkers` 负责从大量 Reader/Writer 中选取当前处理器，可用 `@Context` 注入；`MessageBodyFactory` 是其实现。它属于 Jersey 内部/扩展能力，不是业务代码必须直接依赖的标准 API。

选择依据可记为：

```text
Java raw type + generic type + annotations + media type + priority
                  ↓
        MessageBodyReader / Writer
```

##### 4.2.2 上下文 Providers

`[[ContextResolver]]<T>` 向资源类或其他 Provider 提供特定类型上下文，核心方法：

```java
T getContext(Class<?> type)
```

第 3 章 `JsonContextProvider` 即按 `JsonHybridBook.class` 返回组合注解 `ObjectMapper`，其他类型返回默认 `ObjectMapper`。Resolver 不直接处理网络流，而是配置真正执行读写的 Provider。

**Provider 职责对照**

| Provider | 输入 | 输出 | 典型例子 |
|---|---|---|---|
| `MessageBodyReader<T>` | HTTP 输入流 | Java `T` | JSON → `Book` |
| `MessageBodyWriter<T>` | Java `T` | HTTP 输出流 | `Book` → JSON |
| `ExceptionMapper<E>` | 异常 `E` | `Response` | `NotFoundException` → 404 错误体 |
| `ContextResolver<T>` | 目标类/媒体类型上下文 | 配置对象 `T` | 返回 `ObjectMapper` |
| `ParamConverterProvider` | 参数目标类型/注解 | `ParamConverter<T>` | 路径文本 → `BookId` |

#### 4.3 REST 请求流程

> [!info] 建议复习原书图表：客户端—JAX-RS 容器完整请求流程
> 核心结论是 Filter 处理元数据/控制流，Interceptor 包围实体流，MessageBody Provider 执行真正的类型转换；客户端调用 `readEntity()` 时才进入客户端实体读取链。

**正常双向流程（按原文 13 步重构）**

1. 用户提交数据，进入客户端 `ClientRequestFilter.filter()`。
2. 客户端 `WriterInterceptor.aroundWriteTo()` 包围序列化。
3. 客户端 `MessageBodyWriter` 把 Java 实体写成请求字节流。
4. 服务器接收请求，先进入带 `@PreMatching` 的 `ContainerRequestFilter`。
5. 容器完成资源方法匹配，再进入默认 post-matching `ContainerRequestFilter`。
6. 服务端 `ReaderInterceptor.aroundReadFrom()` 包围反序列化。
7. 服务端 `MessageBodyReader` 生成 Java 实体参数，资源方法执行。
8. 资源结果进入 `ContainerResponseFilter`，响应状态/Header 可被调整。
9. 服务端 `WriterInterceptor.aroundWriteTo()` 包围实体写出。
10. 服务端 `MessageBodyWriter` 序列化响应实体，字节流返回客户端。
11. 客户端 `ClientResponseFilter` 查看/调整响应元数据。
12. 用户调用 `response.readEntity()`，进入客户端 `ReaderInterceptor`。
13. 客户端 `MessageBodyReader` 把响应流反序列化，返回 Java 对象。

```text
ClientRequestFilter
  → client WriterInterceptor
  → client MessageBodyWriter
  → @PreMatching ContainerRequestFilter
  → resource method matching
  → post-matching ContainerRequestFilter
  → server ReaderInterceptor
  → server MessageBodyReader
  → resource method
  → ContainerResponseFilter
  → server WriterInterceptor
  → server MessageBodyWriter
  → ClientResponseFilter
  → client ReaderInterceptor
  → client MessageBodyReader
```

若资源不匹配、媒体类型不支持或中途抛异常，正常链会从出错点转入短路响应/异常映射，不保证所有后续扩展点都执行。

> [!warning] 客户端实体读取通常是惰性的
> `Response` 到达不代表实体已经转成 Java 对象；`readEntity()` 才触发客户端 ReaderInterceptor/MessageBodyReader。忘记读取或关闭响应，会妨碍连接归还连接池。

#### 4.4 REST 过滤器

四种 Filter 的宏观顺序：

```text
ClientRequestFilter
→ ContainerRequestFilter
→ resource method
→ ContainerResponseFilter
→ ClientResponseFilter
```

Filter 主要操作 URI、方法、Header、状态与流程，可在服务端请求阶段调用 `abortWith(Response)` 短路。

##### 4.4.1 `ClientRequestFilter`

`filter(ClientRequestContext)` 可读取或修改：

```java
context.getMethod();   // HTTP 方法
context.getUri();      // 请求 URI
context.getHeaders();  // 请求 Header
```

原始 Basic Auth 过滤器：

```java
@Override
public void filter(ClientRequestContext rc) throws IOException {
	if (!rc.getHeaders().contiansKey(HttpHeaders.AUTHORIZATION)) {
		// 中文注释：仅在调用方未提供 Authorization 时补充默认凭据
		rc.getHeaders().add(HttpHeaders.AUTHORIZATION, authentication);
	}
}
```

`authentication` 原文表示为：

```text
"Basic" + Base64.encodeAsString(usernamePassword)
```

> [!warning] Basic Auth 细节
> 原文 `contiansKey` 应为 `containsKey`；规范格式在 `Basic` 后需要空格：`Basic <base64>`。Base64 不是加密，必须在 HTTPS 上使用，且日志不得输出凭据。

##### 4.4.2 `ContainerRequestFilter`

- 默认是 **post-matching**：资源方法匹配完成后执行，可结合 `ResourceInfo` 获知目标方法。
- 类标 `@PreMatching` 后在匹配前执行，可重写 URI/HTTP 方法或尽早拒绝请求。
- `filter(ContainerRequestContext)` 可读写服务端请求上下文。
- `@Priority(Priorities.AUTHENTICATION)` 让认证过滤器位于较早阶段；数值越小，请求链优先级越高。

> [!warning] 认证与授权顺序
> 认证应先建立主体，授权再检查资源权限；若顺序颠倒，授权过滤器拿不到身份。预匹配过滤器又无法依赖已匹配的资源方法元数据。

##### 4.4.3 `ContainerResponseFilter`

`filter(ContainerRequestContext, ContainerResponseContext)` 同时看到请求与服务端响应，可设置 Header、Cookie、状态和媒体元数据。原文 `EncodingFilter` 根据 `Accept-Encoding` 完成编码协商并添加响应头；实际压缩实体由 WriterInterceptor/编码器完成。

##### 4.4.4 `ClientResponseFilter`

`filter(ClientRequestContext, ClientResponseContext)` 同时看到原请求和响应，适合统一检查状态、跟踪 Header、指标与客户端缓存元数据；此时实体通常尚未由 `readEntity()` 反序列化。

#### 4.5 REST 拦截器

Filter 与 Interceptor 都是横切 Provider，但关注面不同：

| 比较 | Filter | Interceptor |
|---|---|---|
| 处理对象 | 请求/响应上下文和 Header | 实体输入/输出流 |
| 典型方法 | `filter(...)` | `aroundReadFrom(...)` / `aroundWriteTo(...)` |
| 典型能力 | 认证、授权、日志、CORS、短路 | GZIP、加密、签名、实体审计 |
| 客户端/服务端 | 各有专门 Filter 接口 | Reader/Writer 接口两端通用 |
| 是否必须继续链 | Filter 直接返回；请求可 `abortWith` | 必须调用 `context.proceed()` 才继续 |

`ReaderInterceptor` 原文签名写成：

```java
pubic Object aroundReadFrom(ReaderInterceptorContext ctx)
    throws IOException, WebApplicationException
```

标准拼写应为 `public`。`WriterInterceptor` 的标准返回类型是 `void`，原文写 `Object` 属于错误：

```java
public void aroundWriteTo(WriterInterceptorContext ctx)
    throws IOException, WebApplicationException
```

Jersey `ContentEncoder` 的核心逻辑：

```java
@Override
public final Object aroundReadFrom(ReaderInterceptorContext context) {
	String contentEncoding = context.getHeaders().getFirst(HttpHeaders.CONTENT_ENCODING);
	// 判断是否包含 Content-Encoding 头信息
	if (contentEncoding != null && getSupportedEncodings().contains(contentEncoding)) {
		// 用解码流包装原输入流
		context.setInputStream(decode(contentEncoding, context.getInputStream()));
	}
	// 继续调用后续拦截器，最终进入 MessageBodyReader
	return context.proceed();
}

@Override
public final void aroundWriteTo(WriterInterceptorContext context)
        throws IOException, WebApplicationException {
	String contentEncoding = (String) context.getHeaders().getFirst(HttpHeaders.CONTENT_ENCODING);
	// 判断是否包含 Content-Encoding 头信息
	if (contentEncoding != null && getSupportedEncodings().contains(contentEncoding)) {
		// 用编码流包装原输出流
		context.setOutputStream(encode(contentEncoding, context.getOutputStream()));
	}
	// 继续调用后续拦截器，最终进入 MessageBodyWriter
	context.proceed();
}
```

`encode()`、`decode()` 留给子类实现；Jersey 的 `GZipEncoder` 同时实现读/写方向以处理 GZIP。

> [!warning] `proceed()` 是链路开关
> 忘记调用会阻断后续 Interceptor 与 MessageBody Provider；重复调用则可能造成实体被多次读写。流包装应在 `proceed()` 前完成，并保持关闭/flush 语义正确。

#### 4.6 绑定机制

Filter/Interceptor 默认全局生效，只要：

1. 编程注册到 `Application`/`Configuration`；或
2. 标 `@Provider` 并被自动探测。

局部作用域可用 `@NameBinding`；运行时条件选择可用 `DynamicFeature`。

##### 4.6.1 名称绑定注解

定义自定义名称绑定：

```java
@NameBinding
@Target({ElementType.Type, ElementType.METHOD})
@Retention(value=RententionPolicy.RUNTIME)
public @interface AirLog{}
```

绑定 Provider：

```java
@AirLog
@Priority(Priorities.USER)
public class AirNameBindingFilter
        implements ContainerRequestFilter, ContainerResponseFilter {
	...
}
```

绑定资源方法：

```java
@Path("books")
public class BookResource {
	@AirLog
	@GET
	@Produces({MediaType.APPLICATION_JSON, MediaType.APPLICATION_XML})
	public Books getBooks() {
		...
	}
}
```

只有标 `@AirLog` 的资源类/方法进入该 Filter。原文 `ElementType.Type` 应为 `ElementType.TYPE`，`RententionPolicy` 应为 `RetentionPolicy`。

> [!note] `@NameBinding` 适合声明式策略
> 可定义 `@Authenticated`、`@Audited`、`@Compressed` 等业务语义注解，把资源方法与具体 Filter 类解耦；Filter 本身也必须使用同一绑定注解。

##### 4.6.2 动态绑定

`DynamicFeature` 在应用初始化时查看 `ResourceInfo`，按资源类、方法名或注解动态注册 Provider：

```java
public class AirDynamicBindingFilter implements ContainerRequestFilter {
	...
}
public class AirDynamicFeature implements DyanmicFeature {
	@Override
	public void configure(final ResourceInfo resourceInfo, final FeatureContext context) {
		// 类匹配
		boolean classMatched = BookResource.class.isAssignableFrom(resourceInfo.getResourceClass());
		// 方法名匹配
		boolean methodNamedMatched = resourceInfo.getResourceMethod().getName().contains("getBookBy");
		// 请求方法注解匹配
		boolean methodTypeMatched = resourceInfo.getResourceMethod().isAnnotationPresent(POST.class);
		if (classMatched && (methodNameMatched || methodTypeMatched)) {
			// 匹配成功，仅为该资源方法注册过滤器
			context.register(AirDynamicBindingFilter.class);
		}
	}
}
```

注册 Feature：

```java
ResourceConfig config = new ResourceConfig(BookResource.class);
config.register(AirDynamicFeature.class);
```

> [!warning] 原文动态绑定拼写
> `DyanmicFeature` 应为 `DynamicFeature`；变量定义为 `methodNamedMatched`，条件却用 `methodNameMatched`。按方法名字符串匹配也较脆弱，能用注解表达时优先用注解。

#### 4.7 优先级

同一扩展点有多个 Provider 时用 `@Priority(int)` 排序，标准常量位于 `javax.ws.rs.Priorities`。原文规则：

| 链 | 顺序 | 解释 |
|---|---|---|
| `ContainerRequestFilter`、pre-match request、`ClientRequestFilter`、Reader/Writer Interceptor | 升序 | 数值越小越先执行 |
| `ContainerResponseFilter`、`ClientResponseFilter` | 降序 | 数值越大越先执行，形成请求链的逆向返回 |

```java
@Priority(Priorities.USER)
public class AirNameBindFilter { }

@Priority(Priorities.USER + 1)
public class AirNameBindFilter1 { }
```

在请求方向 `AirNameBindFilter` 先执行；响应方向若二者都是响应 Filter，则 `AirNameBindFilter1` 先执行。

**Bean Validation 请求验证补充**

JAX-RS 可与 **Bean Validation** 集成，在资源参数、实体图和返回值上声明约束：

```java
@POST
@Consumes(MediaType.APPLICATION_JSON)
public Response create(@NotNull @Valid Book book) {
    return Response.status(Response.Status.CREATED).entity(book).build();
}
```

- `@NotNull`：实体引用本身不得为 `null`。
- `@Valid`：级联验证 `Book` 内部字段上的约束，如 `@NotNull title`。
- 参数/返回值违反约束时可能抛 `ConstraintViolationException`；应由实现的默认映射或自定义 `ExceptionMapper<ConstraintViolationException>` 转为稳定 4xx 错误实体。
- 不要把所有验证失败都转成 500，也不要直接把内部属性路径和敏感值泄露给客户端。

```java
@Provider
public class ValidationExceptionMapper
        implements ExceptionMapper<ConstraintViolationException> {
    @Override
    public Response toResponse(ConstraintViolationException ex) {
        // 中文注释：生产代码应把 violations 转为稳定、脱敏的错误列表
        return Response.status(Response.Status.BAD_REQUEST)
                .entity(ex.getConstraintViolations())
                .build();
    }
}
```

> [!question] 本章自测
> 一个启用 GZIP、认证、JSON 反序列化和 Bean Validation 的 POST 请求，从客户端 Java 对象到服务端资源方法依次经过哪些扩展点？若认证失败，哪个阶段应最早短路？

## 第5章 REST 客户端

> [!abstract] 本章主线
> JAX-RS 2.0 首次标准化 Client API：`Client` 管理连接器和 Provider，`WebTarget` 以不可变方式构造目标 URI，`Invocation.Builder` 配置请求并同步/异步执行。生产使用的关键不是链式语法，而是复用重量级 Client、关闭 Response/Client、设置超时并正确配置连接池。

> [!note] 与 JAX-RS 1.x 的差异
> JAX-RS 1.x 没有标准客户端；2.0 的高层 API 能与 Provider 集成，响应实体可直接读成业务 POJO，而不必只操作底层字节或 JAXB 中间对象。

#### 5.1 客户端接口

三个核心接口的关系：

```text
ClientBuilder
  → Client（运行时、连接器、Provider、配置）
  → WebTarget（目标 URI 模板、path、query）
  → Invocation.Builder（Accept/Header/Cookie/请求构造）
  → Invocation / SyncInvoker / AsyncInvoker（执行）
  → Response 或业务实体
```

| 接口 | 核心职责 | Jersey 2 实现 |
|---|---|---|
| `Client` | 管理客户端运行时与连接资源，创建目标 | `JerseyClient` |
| `WebTarget` | 不可变地定位资源并组合 URI | `JerseyWebTarget` |
| `Invocation` | 表示配置完成、可执行的 HTTP 请求 | `JerseyInvocation` |

##### 5.1.1 `Client` 接口

`[[Client]]` 是重量级、可复用对象，内部持有连接器、Provider、线程与连接等资源。不应每次请求都 `newClient()`，且生命周期结束必须 `close()`。

最简创建：

```java
Client client = ClientBuilder.newClient();
```

带配置创建：

```java
ClientConfig clientConfig = new ClientConfig();
// 中文注释：注册实体 Provider
clientConfig.register(MyProvider.class);
// 中文注释：注册成组启用的 Feature
clientConfig.register(MyFeature.class);
// 中文注释：注册客户端请求过滤器实例
clientConfig.register(new AuthorClientFilter());
Client client = ClientBuilder.newClient(clientConfig);
// 用于设置自定义属性
client.property("aa","value");
```

查看有效配置：

```java
private void checkConfig() {
	Configuration newConfiguration = client.getConfiguration();
	Map<String, Object> properties = newConfiguration.getProperties();
	Iterator<Entry<String, Object>> iterator = properties.entrySet().iterator();
	// 迭代属性，核查连接器、超时等最终配置
}
```

**推荐生命周期模式**

```java
Client client = ClientBuilder.newBuilder()
        .connectTimeout(1, TimeUnit.SECONDS)
        .readTimeout(2, TimeUnit.SECONDS)
        .build();
try {
    WebTarget books = client.target(BASE_URI).path("books");
    // 多次复用 books/client 发请求
} finally {
    client.close();
}
```

> [!warning] Client 泄漏
> `Client` 关闭通常会释放连接池、连接器线程和其他底层资源。把 Client 建成全局共享时应在应用关闭阶段统一 `close()`；建成短生命周期时连接复用收益会消失。

##### 5.1.2 `WebTarget` 接口

`[[WebTarget]]` 是资源定位 DSL，可追加 path、query parameter 和 URI template。它采用**不可变模式**：每次配置返回新对象。

无效写法：

```java
WebTarget t = client.target(BASE_URI);
t.path("books");
t.path("book");
t.queryParam("bookId","1");
// 中文注释：每次返回的新 WebTarget 都被丢弃，t 仍指向 BASE_URI
```

正确接收每一步：

```java
WebTarget t = client.target(BASE_URI);
WebTarget t1 = t.path("books");
WebTarget t2 = t1.path("book");
WebTarget t3 = t2.queryParam("bookId","1");
```

或链式保存最终目标：

```java
WebTarget t = client.target(BASE_URI)
        .path("books")
        .path("book")
        .queryParam("bookId", "1");
```

> [!tip] 不可变目标的价值
> 基础 `WebTarget` 可安全派生多个查询目标而不互相污染：`books.queryParam("page",1)` 与 `books.queryParam("page",2)` 是两个对象。不要把它误当成 `StringBuilder` 式原地修改。

##### 5.1.3 `Invocation` 接口

`[[Invocation]]` 在 URI 定位后封装可执行请求。`Invocation.Builder` 继承 `SyncInvoker`，可直接 `get/post/put/delete/method`；也能先 `buildGet()`/`buildPost()` 得到可重复调度的 Invocation。

**同步调用**

```java
Response response = client.target(BASE_URI)
        .path("books")
        .path("42")
        .request(MediaType.APPLICATION_JSON_TYPE)
        .get();
try {
    if (response.getStatusInfo().getFamily() == Response.Status.Family.SUCCESSFUL) {
        Book book = response.readEntity(Book.class);
    }
} finally {
    response.close();
}
```

**直接读业务实体**

```java
Book book = client.target(BASE_URI)
        .path("books/42")
        .request(MediaType.APPLICATION_JSON_TYPE)
        .get(Book.class);
```

直接泛型返回仍由底层实体读取逻辑完成，语法更短，但拿不到状态/Header，错误响应也更难精确处理。

**构建后执行**

```java
Invocation invocation = client.target(BASE_URI)
        .path("books/42")
        .request(MediaType.APPLICATION_JSON_TYPE)
        .buildGet();
Response response = invocation.invoke();
```

**异步 Future 与 `InvocationCallback`**

```java
Future<Book> future = client.target(BASE_URI)
        .path("books/42")
        .request(MediaType.APPLICATION_JSON_TYPE)
        .async()
        .get(Book.class);
```

```java
client.target(BASE_URI)
        .path("books/42")
        .request(MediaType.APPLICATION_JSON_TYPE)
        .async()
        .get(new InvocationCallback<Book>() {
            @Override
            public void completed(Book book) {
                // 中文注释：请求成功且实体已转换为 Book
                consume(book);
            }

            @Override
            public void failed(Throwable error) {
                // 中文注释：统一处理连接、超时、转换等失败
                log(error);
            }
        });
```

| 方式 | 返回 | 适用场景 | 注意 |
|---|---|---|---|
| 同步 `get(Book.class)` | `Book` | 简单阻塞流程 | 调用线程等待 |
| 同步 `get()` | `Response` | 需检查状态/Header | 必须读取或关闭 |
| 异步 `get(Book.class)` | `Future<Book>` | 由调用方等待/取消 | `get()` 仍可能阻塞 |
| 异步 callback | 提交句柄/回调 | 完成事件驱动 | 回调线程不可做长时间阻塞 |

> [!warning] 资源释放的准确理解
> 原文说 `Response.readEntity()` 返回实体时会完成客户端资源释放，因此开发者无须关心资源管理。这个说法过于宽松：读取实体通常会消费/关闭实体流并允许连接复用，但未读取的 Response、流式实体和异常路径仍必须显式 `close()`；`Client` 本身也必须关闭。

#### 5.3 连接器

> [!warning] 原文编号缺口
> 当前语料从 `5.1.3` 直接跳到 `5.3`，未提供 `5.2`；本笔记不推测缺失内容。

Jersey 客户端 Connector 实现：

| Connector | 所在模块 | 底层/特点 |
|---|---|---|
| `HttpUrlConnector` | `jersey-client` | 默认，基于 `HttpURLConnection` |
| `ApacheConnector` | `jersey-apache-connector` | 基于 Apache HttpClient，代理与连接池能力更强 |
| `GrizzlyConnector` | `jersey-grizzly-connector` | Grizzly/异步客户端能力，原文表述含歧义 |
| `InMemoryConnector` | 测试支持 | JVM 内模拟请求，不经过真实网络 |

**默认连接器**

未显式配置 `ClientConfig` connector 时，Jersey 默认构造 `HttpUrlConnector`。它配置简单，但功能和连接管理能力取决于 `HttpURLConnection`。

**Apache Connector**

原始配置：

```java
final ApacheConnector connector = new ApacheConnector(clientConfig);
clientConfig.connector(connecotr);
client = ClientBuilder.newClient(clientConfig);
```

> [!warning] 原文变量拼写
> 定义的是 `connector`，注册时写成 `connecotr`；应统一。具体 Jersey 版本也可能使用 `connectorProvider(new ApacheConnectorProvider())`，必须以依赖版本 API 为准。

代理设置：

```java
// 代理服务器设置
clientConfig.property(ApacheClientProperties.PROXY_URI, "http://192.168.0.100");
clientConfig.property(ApacheClientProperties.PROXY_USERNAME, "aaa");
clientConfig.property(ApacheClientProperties.PROXY_PASSWORD, "**");
```

超时设置：

```java
// 连接阶段最多等待 1000 ms
clientConfig.property(ClientProperties.CONNECT_TIMEOUT, 1000);
// 连接成功后，读取响应最多等待 2000 ms
clientConfig.property(ClientProperties.READ_TIMEOUT, 2000);
```

| 超时 | 覆盖阶段 | 超时结果 |
|---|---|---|
| `CONNECT_TIMEOUT` | 建立 TCP/代理连接 | 放弃连接并抛异常 |
| `READ_TIMEOUT` | 已连接后等待响应数据 | 关闭/放弃读取并抛异常 |

原文指出默认不设置时可能一直等待，直到成功或对端断开。生产环境必须结合上游 SLA 设置有限值；连接超时和读取超时不能互相替代。

ApacheConnector 原文基于 `DefaultHttpClient`，其连接管理器/参数可通过：

```text
ApacheClientProperties.CONNECTION_MANAGER
ApacheClientProperties.HTTP_PARAMS
```

默认值均为 `null`，意味着采用底层默认构造策略。

**Grizzly Connector**

```java
final GrizzlyConnector connector = new GrizzlyConnector(clientConfig);
clientConfig.connector(connector);
client = ClientBuilder.newClient(clientConfig);
```

> [!warning] 原文描述疑点
> 原文写“GrizzlyConnector 可不使用异步客户端 AsyncHttpClient 作为底层连接”，语义不清，可能漏字；应按对应 Jersey/Grizzly 版本文档确认底层实现。

**HTTP 连接池**

原始示例：

```java
final ClientConfig clientConfig = new ClientConfig();
final SchemeRegistry registry = new SchemeRegistry();
registry.register(new Scheme("http", 8080, PlainSocketFactory.getSocketFactory()));
// 该类是线程安全的，支持多线程并发操作
final PoolingClientConnetionManager cm = new PoolingClientConnetionManager(registry);
// 设置最大连接数
cm.setMaxToal(2000);
// 设置每条路由的默认最大连接数
cm.setDefaultMaxPreRoute(10000);
// 将连接管理实例配置为 clientConfig 的属性值
clientConfig.property(ApacheClientProperties.CONNECTION_MANAGER, cm);
final ApacheConnector connector = new ApacheConnector(clientConfig);
clientConfig.connector(connecotr);
client = ClientBuilder.newClient(clientConfig);
```

> [!warning] 原文连接池代码有多处拼写/配置问题
> `PoolingClientConnetionManager` 应为对应版本的 `PoolingClientConnectionManager`，`setMaxToal` 应为 `setMaxTotal`，`setDefaultMaxPreRoute` 应为 `setDefaultMaxPerRoute`，`connecotr` 应为 `connector`。此外“总连接 2000、每路由 10000”逻辑倒置：单路由上限不应高于池总上限，否则仍受总上限截断。

**连接池参数关系**

| 参数 | 含义 | 约束 |
|---|---|---|
| Max Total | 全部目标路由共享的最大连接数 | 应按进程并发、文件描述符和对端容量设定 |
| Default Max Per Route | 单个 host:port 路由默认上限 | 通常 `≤ Max Total` |
| Connection request timeout | 从池中租连接的等待时间 | 池耗尽时避免无限阻塞；原文未给 |
| Connect timeout | 建连上限 | 原例 `1000 ms` |
| Read timeout | 读取响应上限 | 原例 `2000 ms` |
| Keep-Alive/idle eviction | 连接复用与空闲清理 | 防止陈旧连接和资源长期占用 |

连接复用前提：

1. 全局/按上游复用少量 `Client`，而非每请求创建。
2. 每个 `Response` 的实体被完整消费或显式关闭。
3. 并发上限与业务线程池匹配，避免大量线程只等待池连接。
4. 对上游设置连接、租借、读取超时；失败重试必须考虑方法幂等性。
5. 应用关闭时关闭 Client 和连接管理器。

> [!info] 建议复习原书图表：Client—Connector—连接池关系
> `Client` 是可复用上层运行时，Connector 适配具体 HTTP 实现，连接池属于 Connector 底层资源；核心结论是复用 Client 才能复用连接，而正确关闭 Response 才能把连接归还池。

> [!question] 本章自测
> 为什么下面代码最终仍请求 `BASE_URI` 而不是 `/books/42`：`WebTarget t=client.target(BASE_URI); t.path("books"); t.path("42");`？如果响应不读取也不关闭，会怎样影响连接池？

## 第8章 REST 推送和异步通信

> [!abstract] 本章主线
> HTTP 以客户端发起请求，但可用轮询、长轮询、流式响应和 SSE 实现服务器事件通知；需要同一连接双向通信时改用 WebSocket。JAX-RS 2.0 的标准服务端异步核心是 `@Suspended + AsyncResponse`，客户端用 `AsyncInvoker/Future/InvocationCallback`；`CompletionStage` 与标准 `ServerSentEvent` 属于后续 JAX-RS 2.1 能力，必须区分版本。

#### 8.1 服务器—浏览器通信

服务器推送的目标是：业务数据或资源状态改变时，尽快通知浏览器。原文认为 HTTP 每次请求都新建并断开连接，这在 HTTP keep-alive 环境下过于绝对；真正限制是**服务器不能脱离已有请求/连接，任意向浏览器发起一个普通 HTTP 响应**。

常见方案：

| 方案 | 谁发起连接 | 连接形态 | 方向 | 延迟/开销 |
|---|---|---|---|---|
| Polling | 客户端 | 周期性短请求 | 请求/响应 | 延迟取决于间隔；大量空响应 |
| Long Polling | 客户端 | 请求挂起到事件/超时，完成后重连 | 逻辑上服务端推送，传输仍请求/响应 | 延迟低，连接与重连有成本 |
| Streaming/SSE | 客户端 | 长连接分块持续响应 | 服务端→客户端 | 低延迟，单向，需处理重连 |
| WebSocket | 客户端握手 | 升级为长连接 | 双向全双工 | 交互强，协议与状态管理更复杂 |

> [!warning] 规范边界
> 原书语境下 JAX-RS 2.0 没有标准 SSE API；Jersey 通过 `jersey-media-sse` 扩展提供支持。标准 SSE 与 `CompletionStage` 响应进入 JAX-RS 2.1，不能把后来的 API 当作 2.0 原生能力。

##### 8.1.1 Polling 技术

浏览器 JavaScript 定时请求资源状态：

- 优点：实现简单，对现有服务侵入小，可即插即拔；所有 HTTP 客户端都能使用。
- 缺点：状态未变化时仍发生请求，浪费带宽和服务器处理；事件发现延迟最多接近轮询间隔；合理间隔依赖业务经验。
- 改进：条件请求（`ETag`/`If-None-Match`）、指数退避、服务端建议重试间隔和批量状态接口。

> [!question] 间隔权衡
> 间隔越短，通知越及时但空轮询越多；间隔越长，负载下降但延迟上升。应根据事件频率、允许延迟、客户端数和缓存命中率共同设定，而不是给所有业务一个固定值。

##### 8.1.2 Comet 技术

**Comet** 是反向 AJAX 技术集合，包含 Long Polling 与 Streaming。“反向”指最终效果由服务端及时提交事件，连接本身仍由浏览器发起。

**长轮询过程**

1. 浏览器发起请求。
2. 服务端挂起请求，直到事件发生或超时。
3. 事件发生后服务端提交响应并完成该请求。
4. 客户端处理响应，立即再发一个长轮询请求等待下一事件。

优点是比固定轮询少空请求、事件延迟低；缺点是服务器必须高效管理大量长寿命请求，并处理超时、断连和重连。原文把保持连接归因于 `keepAlive` 请求头并不准确：HTTP 持久连接与异步挂起/长轮询等待是不同机制。

###### 8.1.2.1 Comet 中长轮询的实现方法

**script 标签方案**

服务端挂起请求，事件发生时返回脚本，再插入新 `<script>` 获取下一事件。优点是旧浏览器下可跨域且容易实现；缺点是连接状态和错误处理能力弱，也带来脚本注入安全面。

**XMLHttpRequest 长轮询客户端原码**

```javascript
jQuery(function($) {

	function processEvents(events) {
		if (events.length) {
			$('#logs').append('<span style="color: blue;">[client] ' + events.length + ' events</span><br/>');
		} else {
			$('#logs').append('<span style="color: red;">[client] no event</span><br/>');
		}
		for (var i in events) {
			$('#logs').append('<span>[event] ' + events[i] + '</span><br/>');
		}
	}

	function long_polling() {
		$.getJSON('ajax', function(events) {
			processEvents(events);
			// 中文注释：当前请求结束后，立即发起下一次长轮询
			long_polling();
		});
	}

	long_polling();

});
```

Servlet 3 `AsyncContext` 服务端原码：

```java
public final class ReverseAjaxServlet extends HttpServlet {

    private final Queue<AsyncContext> asyncContexts = new ConcurrentLinkedQueue<AsyncContext>();

    private final Random random = new Random();
    private final Thread generator = new Thread("Event generator") {
        @Override
        public void run() {
            while (!Thread.currentThread().isInterrupted()) {
                try {
                    Thread.sleep(random.nextInt(5000));
                    while (!asyncContexts.isEmpty()) {
                        AsyncContext asyncContext = asyncContexts.poll();
                        HttpServletResponse peer = (HttpServletResponse) asyncContext.getResponse();
                        peer.getWriter().write(new JSONArray().put("At " + new Date()).toString());
                        peer.setStatus(HttpServletResponse.SC_OK);
                        peer.setContentType("application/json");
                        // 中文注释：提交响应并结束本次异步 Servlet 请求
                        asyncContext.complete();
                    }
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                } catch (IOException e) {
                    throw new RuntimeException(e.getMessage(), e);
                }
            }
        }
    };

    @Override
    public void init() throws ServletException {
        generator.start();
    }

    @Override
    public void destroy() {
        generator.interrupt();
    }

    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp)
            throws ServletException, IOException {
        /*
         * Servlet 3.0 的 AsyncContext 挂起请求并释放容器请求线程；
         * 之后可由其他线程 complete() 或 dispatch()。
         */
        AsyncContext asyncContext = req.startAsync();
        // 中文注释：0 表示不由 Servlet 超时，生产环境应避免无限挂起
        asyncContext.setTimeout(0);
        asyncContexts.offer(asyncContext);
    }
}
```

> [!warning] 原例生产风险
> `setTimeout(0)` 会无限等待；队列无界；浏览器断开后的 `AsyncContext` 未清理；每次事件会把队列全部清空。生产实现必须设置超时、断连清理、背压和有界容量。

##### 8.1.3 SSE 技术

**SSE**（Server-Sent Events）使用 HTML5 `EventSource`，响应媒体类型为：

```http
Content-Type: text/event-stream
```

浏览器事件：`onopen`、`onmessage`、`onerror`。SSE 的优势是标准文本协议、跨语言、自动重连语义和服务端单向推送；局限是同一通道只能服务端→客户端，客户端另发普通 HTTP 请求提交数据。

事件帧典型字段：

```text
id: 42
event: book-created
data: {"bookId":42}

```

空行结束一个事件；`id` 可帮助断线续传，`event` 映射命名事件，`data` 可多行。

##### 8.1.4 WebSocket 技术

**WebSocket** 经 HTTP Upgrade 建立一条 TCP 上的双向全双工通道，Java EE 7 已支持。

| 选择因素 | SSE | WebSocket |
|---|---|---|
| 数据方向 | 服务端→客户端 | 双向全双工 |
| 协议 | HTTP 流，`text/event-stream` | HTTP 握手后升级 WebSocket |
| 浏览器 API | `EventSource` | `WebSocket` |
| 重连 | 浏览器原生支持基本重连 | 应用自行设计 |
| 数据 | 文本事件 | 文本/二进制帧 |
| 适合 | 通知、日志、行情、进度 | 聊天、协作编辑、游戏、双向控制 |
| 复杂度 | 较低 | 状态、心跳、背压与横向扩展更复杂 |

> [!warning] WebSocket 不是“更快的 REST”
> 它改变了通信模型，失去部分 HTTP 缓存、代理和统一方法语义。只需要单向事件通知时优先评估 SSE；需要高频双向消息时再选 WebSocket。

##### 8.2.2 SSE 流程

> [!warning] 原文编号缺口
> 当前语料直接出现 `8.2.2`，未包含 `8.2` 和 `8.2.1`；本笔记不补造其内容。

Jersey 扩展包 `jersey-media-sse` 提供两种模式：

| 模式 | 通道 | 关系 |
|---|---|---|
| 发布—订阅 | 单个 `EventOutput` ↔ 单个 `EventInput` | 端到端 |
| 广播 | `SseBroadcaster` → 多个订阅者 | 一对多 |

###### 8.2.2.1 发布—订阅模式

原书流程可重构为：

1. 客户端以 `WebTarget` 创建 `EventSource` 并实现 `onEvent(InboundEvent)`。
2. EventSource 向 `GET /sse` 发请求，`Accept: text/event-stream`。
3. 服务端返回 `EventOutput`，HTTP 连接保持；客户端用 `EventInput` 读取。
4. 业务端通过另一个 `POST /sse` 提交事件数据。
5. 服务端构造 `OutboundEvent` 写入 `EventOutput`；`OutboundEventWriter` 序列化。
6. 客户端 `InboundEventReader` 反序列化为 `InboundEvent` 并触发监听器。
7. 任一端可关闭通道；客户端应处理重连和重复事件。

> [!info] 建议复习原书图表：Jersey SSE 发布—订阅流程
> 关键是两条逻辑通路：GET 建立长期 `EventOutput → EventInput` 推送通道，POST 触发业务事件；两者通过服务端共享的事件出口关联，而不是同一个 HTTP 请求双向传输。

###### 8.2.2.2 广播模式

广播的客户端订阅方式不变；服务端把单个 `EventOutput` 改为 `SseBroadcaster`，一次向多个连接发送 `OutboundEvent`。`closeAll()` 可关闭全部通道。

> [!warning] 慢消费者与失败隔离
> 广播必须考虑某个客户端读取过慢、断线或缓冲区满时是否拖累其他客户端。关闭广播器是全局动作，不等于只注销某个订阅者。

##### 8.2.3 SSE 实现

Jersey Application 原码：

```java
@Application("/event/*")
public class AirResourceConfig extends ResourceConfig {
	public AirResourceConfig() {
		// 注册 SSE Feature、发布订阅资源类和广播资源类
		super(SseFeature.class, AirSsePubSubResource.class, AirBroadcastResource.class);
	}
}
```

> [!warning] 原文注解错误
> 标准应用路径注解应为 `@ApplicationPath`，不是 `@Application`；路径中的 `/*` 也应结合 Jersey 版本核验。

发布—订阅资源：

```java
@Path("pubsub")
public class AirSsePubSubResource {
	private static EventOutput eventOutput = new EventOutput();
	@GET
	@Produces(SseFeature.SERVER_SENT_EVENTS)
	public EventOutput publicMessage() {
		// 中文注释：GET 暴露持续推送通道
		return eventOutput;
	}
	
	@POST
	public void saveMesssage(String message) {
		// 中文注释：id/name/data 组成一个出站事件
		eventOutput.write(new OutputEvent.Builder().id(System.nanoTime()+"")
			.name("post message").data(String.class, message).build());		
	}
}
```

测试以 `CountDownLatch` 等待异步事件：

```java
final CountDownLatch latch = new CountDownLatch(testCount);
final EventSource eventSource = new EventSource(target().path(ROOT_PATH)) {
	private int i;
	@Override
	public void onEvent(InboundEvent inboundEvent) {
		inboundEvent.getId()+" "+inboundEvent.getName()+" "+new String(inboundEvent.getRawData());
		Assert.assertEquals(messagePrefix+i++, inboundEvent.readData(String.class));
		latch.countDown();
	}
};
for (int i=0 ; i<testCount ; i++) {
	target().path(ROOT_PATH).request().post(Entity.text(messagePrefix+i));
}
try {
	latch.await();
} finally {
	// 中文注释：无论断言/等待是否成功都关闭 EventSource
	eventSource.close();
}
```

广播队列原码：

```java
@Path("broadcast")
public class AirSseBroadcastResource {
	// 只缓存最新一条资源信息；队列容量为 1
	private static final BlockingQueue<BroadcastProcess> processQueue = new LinkedBlockingQueue<>(1);
	
	@Path("book")
	@Post
	public boolea postBook(@DefaultValue("0") @QueryParam("total") int total, String bookName) {
		final BroadcastProcess p = new BroadcastProcess(total, bookName);
		processQueue.add(p);
		Executors.newSingleThreadExecutor().execute(processQueue);
		return true;
	}
	
	static class BroadcastProcess implements Runnable {
		public void run() {
			OutboundEvent.Builder builder = new OutboundEvent.Builder().mediaType(MediaType.TEXT_PLAIN_TYPE);
			OutboundEvent event = builder.id(processId+"").name("New Book")
				.data(String.class, bookName).build();
			// 广播 SSE 事件
			broadcaster.broadcast(event);
			...
		}
	}
}
```

> [!warning] 原文广播代码不可直接运行
> `@Post` 应为 `@POST`，`boolea` 应为 `boolean`；`Executor.execute` 需要 `Runnable`，而 `processQueue` 是队列。每次请求新建单线程池还会泄漏线程。应复用受管理 Executor，并提交 `p`。

**标准 `ServerSentEvent`（版本补充）**

JAX-RS 2.1 才标准化 `Sse`、`SseEventSink`、`SseBroadcaster` 与 `OutboundSseEvent`；Jakarta REST 后续名称中可见 `ServerSentEvent`/SSE API。概念映射如下：

| Jersey 2.0 扩展 | 标准化方向 | 职责 |
|---|---|---|
| `OutboundEvent` | `OutboundSseEvent` / `ServerSentEvent` | 单条出站事件 |
| `EventOutput` | `SseEventSink` | 单客户端事件输出 |
| `SseBroadcaster` | `SseBroadcaster` | 多订阅者广播 |
| `EventSource` | 标准客户端 SSE/EventSource 能力 | 建连与接收事件 |

#### 8.3 异步通信

异步适合耗时、批处理或等待外部事件的请求。关键是区分：

- **服务端异步**：释放容器请求线程，不等于客户端无需等待 HTTP 结果。
- **客户端异步**：调用线程不阻塞，可稍后取 Future 或接收 callback。
- **业务异步**：先返回 `202 Accepted`，任务在请求之外继续，客户端通过任务资源/回调取结果。

| 方案 | 初始响应 | 结果获取 | 优点 | 代价 |
|---|---|---|---|---|
| Polling 任务资源 | `202 + 进度 URI` | 客户端轮询，完成后 100%；过期/错误可 404 | 无额外客户端协议，反馈及时 | 有空轮询 |
| Web Hook | `202 + 任务 URI` | 服务端调用客户端提供的 callback URI | 无轮询负载 | 仅适合能接收回调的服务端客户端；需鉴权、防 SSRF、重试与幂等 |
| Comet/长连接 | 保持请求 | 同连接返回结果 | 一次请求响应内完成 | 长连接资源和第三方实现复杂度 |
| HTML5 SSE/WebSocket | 建立事件通道 | 推送事件/双向帧 | 实时性好 | 连接状态、背压和重连治理 |

标准异步任务模式：

```http
HTTP/1.1 202 Accepted
Location: /jobs/8f3a
Retry-After: 2
```

客户端轮询 `/jobs/8f3a`，未完成返回进度，完成后返回结果或结果链接。`202` 不是“处理成功完成”，只表示已接受。

> [!warning] Web Hook 安全边界
> 客户端提供的回调 URL 属于不可信输入。服务端若任意访问，可能形成 SSRF；应限制协议/目标、签名回调、设置超时、重试幂等键，并防止回调伪造。

#### 8.4 JAX-RS 2.0 实现异步通信

JAX-RS 2.0 由容器管理异步请求生命周期。资源方法通过 `@Suspended AsyncResponse` 挂起响应，业务完成时 `resume(...)`；“挂起”释放请求线程，但保持响应上下文，不要求为每个请求固定占用一个容器线程。

> [!warning] 原文“两线程”模型过度简化
> 规范不保证恰好两个线程，也不要求每请求新建线程；实际由容器 Executor、I/O 模型和应用任务执行器决定。手工 `newSingleThreadExecutor()` 每请求创建线程池反而会破坏容器调度。

##### 8.4.1 服务器端实现

原始异步资源：

```java
@Path("books")
public class AsyncResource {
	@POST
	@Consumes({MediaType.APPLICATION_XML, MediaType.TEXT_XML})
	public void asyncBaychSave(@Suspended final AsyncResponse asyncResponse,
	                          final Books books) {
		configResponse(asyncResponse);
		final BatchRuner batchTask = new BatchRunner(books.getBookList());
		Future<String> bookIdsFuture = Executors.newSingleThreadExecutor().submit(batchTask);
		String ids;
		try {
			ids = bookIdsFuture.get();
			// 中文注释：恢复挂起响应，ids 成为响应实体
			asyncResponse.resume(ids);
		} catch(Exception e) {..}
	}
}
```

> [!warning] 原例“异步后立即阻塞”
> 提交任务后马上 `bookIdsFuture.get()`，当前执行资源方法的线程仍然阻塞，未充分发挥异步价值；且每次请求新建 Executor 未关闭。应使用容器管理 Executor，在任务线程完成时直接 `asyncResponse.resume(result/error)`。

`AsyncResponse` 关键操作：

| API | 作用 |
|---|---|
| `resume(entity/Response)` | 成功或带状态恢复响应；只能完成一次 |
| `resume(Throwable)` | 交给异常处理链 |
| `cancel(...)` | 取消并产生相应响应 |
| `setTimeout(...)` | 设置最长挂起时间 |
| `setTimeoutHandler(...)` | 自定义超时响应 |
| `register(...)` | 注册完成、连接断开等回调 |

完成回调原码：

```java
asyncResponse.register(new CompletionCallback() {
	@Override
	public void onComplete(Throwable throwable) {
		// 中文注释：throwable 为空通常表示正常完成，否则记录失败
		...
	}
});
```

连接断开回调：

```java
asyncResponse.register(new ConnectionCallback() {
	@Override
	public void onDisconnect(AsyncResponse disconnected) {
		disconnected.resume(Response.status(Response.Status.GONE)
			.entity("disconnected!").build());
	}
});
```

客户端断开后再发送 410 未必能到达客户端；回调更重要的用途是取消后端任务、释放订阅和指标记录。

超时处理：

```java
asyncResponse.setTimeoutHandler(new TimeoutHandler() {
	@Override
	public void handleTimeout(AsyncResponse asyncResponse) {
		asyncResponse.resume(Response.status(Response.Status.SERVICE_UNAVALIABLE)
			.entity("timeout!").build());
	}
});
asyncResponse.setTimeout(TIMEOUT, TimeUnit.SECONDS);
```

> [!warning] 原文状态枚举拼写
> `SERVICE_UNAVALIABLE` 应为 `SERVICE_UNAVAILABLE`。默认无限等待容易耗尽连接/上下文，生产必须设置超时并确保所有成功、失败、取消路径最终完成响应。

**`CompletionStage` 版本对比**

`CompletionStage<T>` 作为异步资源方法返回类型是 JAX-RS 2.1 之后的能力，不属于 2.0：

```java
@POST
public CompletionStage<Response> create(Book book) {
    return service.createAsync(book)
            .thenApply(saved -> Response.created(saved.getUri()).entity(saved).build());
}
```

| 方式 | 版本语境 | 完成责任 |
|---|---|---|
| `@Suspended AsyncResponse` | JAX-RS 2.0 | 应用必须在所有路径 `resume/cancel` |
| `CompletionStage<Response>` | JAX-RS 2.1+ | stage 完成/失败驱动响应，组合式更强 |

##### 8.4.2 客户端实现和测试

Future 异步原码：

```java
public class TIAsyncJFTTest extends JerseyTest {
	@Test
	public void testAsyncBatchSave() throws Exception {
		List<Book> bookList = new ArrayList<>(COUNT);
		...
		try {
			final AsyncInvoker async = request.async();
			final Future<String> responseFuture = async.post(booksEntity,String.class);
			String result = null;
			// 中文注释：客户端等待时间比服务端 TIMEOUT 多 1 秒
			result = responseFuture.get(AsyncResource.TIMEOUT+1, TimeUnit.SECONDS);
		} catch(Exception ex) {
		}
	}
}
```

调用 `async.post` 后当前线程可先处理其他业务；一旦调用 `Future.get(...)`，该线程仍会阻塞到完成或超时。

Callback 原码：

```java
final Future<String> responseFuture = async.post(booksEntity, new InvocationCallback<String>() {
	// 监听并处理 REST 调用成功事件
	@Override
	public void completed(String result) {
	}
	
	// 监听并处理 REST 调用失败事件
	@Override
	public void failed(String result) {
	}	
});
```

> [!warning] 原文回调签名错误
> `InvocationCallback.failed` 的参数应为 `Throwable`，不是 `String`。回调方法运行在线程池线程上，不能执行长时间阻塞操作；共享状态需保证线程安全。

> [!question] 本章自测
> 请区分“释放服务端请求线程”“客户端调用不阻塞”“业务已完成”三个概念。为什么服务端使用 `@Suspended`，客户端仍可能同步等待？为什么返回 `202` 时不能声称任务已完成？

## 第10章 JAX-RS 调优

> [!abstract] 本章主线
> 调优不是只调一个线程数：客户端连接/超时决定出站吞吐，服务器线程池和异步任务池决定并发承载，GZIP 在 CPU 与带宽间交换，HTTP 缓存用 freshness validator 降低请求，用 `ETag`/`Last-Modified` 做条件验证，Servlet 集成则决定底层请求能力与容器边界。

> [!warning] 语料范围
> 当前第 10 章语料仅出现 `10.1.1` 与 `10.1.3`，没有 `10.1`、`10.1.2`，也未提供连接池、线程池、GZIP、`HttpServletRequest` 的原编号小节。以下先完整保留缓存小节，再按任务要求以“非原编号专题”整合相关调优点，不伪造缺失标题。

##### 10.1.1 缓存协商

HTTP 缓存分两类机制：

| 机制 | Header | 问题 | 命中结果 |
|---|---|---|---|
| 新鲜度（freshness） | `Cache-Control: max-age`、`Expires` | 缓存副本在多久内可直接复用 | 未过期时不请求源站 |
| 验证（validation） | `ETag` + `If-None-Match`；`Last-Modified` + `If-Modified-Since` | 已过期副本是否仍与源站一致 | 未改变返回 `304`，客户端复用已有实体 |

**Header 语义**

| Header/指令 | 方向 | 准确语义 |
|---|---|---|
| `Expires` | 响应 | 绝对过期时间；受时钟偏差影响，精度/可控性不如相对时间 |
| `Cache-Control: public` | 响应 | 允许共享缓存存储，即使通常不可共享也可授权 |
| `Cache-Control: private` | 响应 | 只允许私有缓存保存，不允许共享缓存保存 |
| `Cache-Control: no-cache` | 响应/请求 | **可以存储，但每次复用前必须向源站验证** |
| `Cache-Control: no-store` | 响应/请求 | 不得存储请求/响应内容 |
| `Cache-Control: max-age=N` | 响应/请求 | 从生成/获取起 `N` 秒内保持新鲜；与 `Expires` 共存时优先 |
| `must-revalidate` | 响应 | 过期后必须成功验证，不能在断网等情况下直接使用陈旧副本 |
| `Last-Modified` | 响应 | 服务端知道的最后修改时间，HTTP 日期精度通常为秒 |
| `If-Modified-Since` | 请求 | 仅当资源晚于给定时间修改才返回新实体 |
| `ETag` | 响应 | 当前资源**表述版本**的 opaque validator，可为强/弱标签 |
| `If-None-Match` | 请求 | 若当前 ETag 与客户端候选均不匹配才返回实体；GET/HEAD 匹配通常 304 |

> [!warning] 原文缓存语义有三处错误
> 1. `no-cache` 不等于“不能缓存”，不能存储应使用 `no-store`；2. `must-revalidate` 不等同 `no-cache`；3. `ETag` 不是“每次请求唯一”，同一表述未改变时必须保持可比较，否则每次验证都会失效。

条件 GET：

```text
第一次：GET /books/42
← 200 OK
  ETag: "v7"
  Cache-Control: max-age=1200
  [entity]

过期后：GET /books/42
If-None-Match: "v7"
← 304 Not Modified   // 无实体，客户端复用已有缓存
```

`Last-Modified` 适合能可靠记录修改时间的资源，但秒级精度下短时间多次变化可能无法区分；`ETag` 可表达更精细版本。两者同时存在时，验证优先级应遵循 HTTP 规则。

> [!info] 建议复习原书图表：新鲜度与条件验证流程
> 未过 `max-age` 时直接用缓存；过期后携带 validator 请求服务器；`evaluatePreconditions` 返回非空 Builder 表示条件已决定响应（GET 常为 304），为空才构造最新 `200 + entity + validator`。

##### 10.1.3 REST 缓存实践

> [!warning] 原文编号缺口
> 当前语料从 `10.1.1` 跳到 `10.1.3`，未提供 `10.1.2`，本笔记不推测其内容。

**`CacheControl`**

原始代码：

```java
CacheControl cahceControl = new CacheControl();
cahceControl.setMaxAge(1200);
cahceControl.setMustRevalidate(true);
```

- `max-age=1200` 表示 1200 秒，即 **20 分钟**。
- `must-revalidate=true` 表示过期后必须验证，不是“强制客户端不缓存”。
- 原文变量 `cahceControl` 拼错但前后一致；工程代码宜改为 `cacheControl`。

**`EntityTag`**

```java
EntityTag tag = new EntityTag(userId.hashCode()+"");
```

`[[EntityTag]]` 对应响应 `ETag`。但只用 `userId.hashCode()` 不能反映实体内容变化，同一用户内容更新后 ETag 仍可能不变；也可能哈希碰撞。应基于版本号、更新时间+内容版本或稳定内容摘要生成，并区分表示变体。

**`ResponseBuilder` 写入缓存元数据**

```java
Response.ok(getIt()).cacheControl(cacheControl).build();
Response.ok(getIt()).cacheControl(cacheControl).lastModified(date).build();
Response.ok(getIt()).cacheControl(cacheControl).tag(tag).build();
```

这些链式方法在 `ResponseBuilder` 上设置 `Cache-Control`、`Last-Modified` 与 `ETag`，最后 `build()` 得到不可变 `Response`。

**按 `Last-Modified` 验证**

```java
Date lastModified = map.get(userId);
Response.ResponseBuilder rb = null;
if (lastModified != null) {
	rb = request.evaluatePreconditions(lastModified);
}
if (rb != null) {
   // 中文注释：条件满足，无须传输新实体；通常构造 304
   return rb.cacheControl(cacheControl).build();
} else {
   Date date = new Date();
   map.put(userId, date);
   // 中文注释：资源需要返回，连同新的 Last-Modified 和缓存策略
   return Response.ok(getIt()).cacheControl(cacheControl).lastModified(date).build();
}
```

**按 `ETag` 验证**

```java
EntityTag tag = new EntityTag(userId.hashCode()+"");
Response.ResponseBuilder rb = request.evaluatePreconditions(tag);
if (rb != null) {
  // 中文注释：If-None-Match 命中，使用运行时构造的条件响应
  return rb.cacheControl(cacheControl).build();
} else {
  // 中文注释：未命中，返回 200、新实体和当前 ETag
  return Response.ok(getIt()).cacheControl(cacheControl).tag(tag).build();
}
```

`Request.evaluatePreconditions(...)` 的核心判定：

| 返回 | 含义 | 处理 |
|---|---|---|
| 非 `null` `ResponseBuilder` | 请求前置条件已经决定响应 | 补充缓存头并 `build()`；条件 GET 常为 304 |
| `null` | 前置条件未阻止正常处理 | 获取实体并返回 200，同时附新 validator |

> [!warning] 不要在每次 GET 时修改 `lastModified`
> 原例在未命中后用 `new Date()` 更新 map，即便资源实体实际没变也会改变 validator。最后修改时间应在资源真正变更时更新；GET 只读取当前版本，否则条件缓存永远不稳定。

**非原编号专题：客户端连接超时与连接池**

客户端调优基线：

```java
ClientConfig config = new ClientConfig();
config.property(ClientProperties.CONNECT_TIMEOUT, 1000); // 建连最多 1000 ms
config.property(ClientProperties.READ_TIMEOUT, 2000);    // 读响应最多 2000 ms
config.connectorProvider(new ApacheConnectorProvider());
Client client = ClientBuilder.newClient(config);
```

| 参数 | 过小 | 过大/无限 | 调优依据 |
|---|---|---|---|
| connect timeout | 网络轻微抖动就失败 | 故障节点拖住请求 | DNS、TCP/TLS 建连分位数与 SLA |
| read timeout | 正常慢请求被中断 | 下游卡死占住线程/连接 | 端点处理时间 P95/P99 与调用链预算 |
| pool max total | 排队、吞吐受限 | 文件描述符/对端连接压力 | 并发量、平均响应时间、节点数 |
| per-route max | 热点上游被限流 | 单上游吃光全池 | 各目标并发权重 |
| connection request timeout | 池繁忙时过早失败 | 线程无限等连接 | 可接受排队时间 |

连接池必须和线程池一起估算。近似并发需求可用 Little's Law：

$$L = \lambda W$$

其中 $L$ 为平均在途请求数，$\lambda$ 为平均到达率，$W$ 为平均响应时间。池大小不能仅按 QPS 猜测，还要考虑响应尾延迟、突发流量与每路由配额。

> [!warning] 重试放大
> 超时后自动重试会增加在途请求。仅对幂等操作或带幂等键的写操作重试，并设置总调用 deadline、退避和最大次数；不要让每层都独立重试造成乘法放大。

**非原编号专题：服务器线程池与异步执行器**

| 池 | 承担工作 | 常见风险 |
|---|---|---|
| 容器 I/O/请求线程池 | 接收、解析、执行同步资源方法 | 阻塞外部调用导致线程耗尽 |
| 异步业务 Executor | `AsyncResponse`/任务计算 | 无界队列堆积、每请求建线程池 |
| 客户端回调线程池 | `InvocationCallback` | 回调里阻塞导致完成事件拥塞 |
| 定时调度池 | 超时、轮询、心跳 | 长任务阻塞定时任务 |

调优原则：

1. 不在每个请求里 `Executors.newSingleThreadExecutor()`；使用容器管理或应用共享的有界 Executor。
2. CPU 密集任务并发接近可用核数；I/O 密集任务可更多，但受连接池、下游容量和内存约束。
3. 队列必须有界并定义拒绝/降级策略；监控 active、queue、rejected、task latency。
4. `@Suspended` 释放请求线程不等于减少业务计算；后端任务仍消耗 Executor 与连接。
5. 客户端连接池容量、服务端线程池和下游限额应协同，避免“1000 个线程争 50 条连接”。

**非原编号专题：GZIP 压缩**

请求协商：

```http
Accept-Encoding: gzip
```

响应：

```http
Content-Encoding: gzip
Vary: Accept-Encoding
```

Jersey 可注册 `EncodingFilter` 与 `GZipEncoder`，Filter 依据 `Accept-Encoding` 选择编码，WriterInterceptor 包装输出流执行压缩；读取方向由 ReaderInterceptor 解压。

```java
ResourceConfig config = new ResourceConfig();
config.register(EncodingFilter.class);
config.register(GZipEncoder.class);
```

| 适合压缩 | 不宜压缩 |
|---|---|
| 较大的 JSON、XML、文本 | 已压缩的 JPEG/PNG/ZIP/PDF |
| 带宽昂贵、CPU 有余量 | 很小实体，Header/CPU 开销可能超过收益 |
| 跨慢链路响应 | 高 CPU 压力、极低延迟小包 |

> [!warning] 缓存与压缩联动
> 同一 URI 可能有 gzip 与 identity 两种表述；响应应包含 `Vary: Accept-Encoding`，ETag 也要明确针对哪种表述，否则共享缓存可能把压缩内容发给不支持 gzip 的客户端。

**非原编号专题：`HttpServletRequest` 集成**

在 Servlet 容器中可通过 `@Context` 获取底层请求：

```java
@GET
public Response inspect(@Context HttpServletRequest servletRequest) {
    String remoteAddr = servletRequest.getRemoteAddr();
    String requestUri = servletRequest.getRequestURI();
    // 中文注释：只在必须访问 Servlet 专有能力时使用
    return Response.ok(requestUri + " from " + remoteAddr).build();
}
```

| 可以使用的场景 | 更优先的 JAX-RS 抽象 |
|---|---|
| Servlet 异步属性、容器专有认证、底层 request attribute | `SecurityContext` |
| 原始 URI/Servlet 映射调试 | `UriInfo` |
| Header/Cookie | `HttpHeaders`、`@HeaderParam`、`@CookieParam` |
| 通用请求条件 | `Request` |

> [!warning] 可移植性边界
> `HttpServletRequest` 把资源类绑定到 Servlet 环境，部署到非 Servlet JAX-RS 运行时可能不可用。除非标准 JAX-RS 上下文无法表达需求，否则优先 `UriInfo`、`HttpHeaders`、`SecurityContext` 和 `Request`。

**调优观测闭环**

```text
定义 SLA/错误预算
→ 采集连接等待、建连、首字节、实体读写、资源方法、队列时间
→ 找到瓶颈层（客户端池 / 网络 / 容器池 / Provider / 下游）
→ 单变量调整
→ 压测与回归
→ 监控 4xx/5xx、超时、池饱和、GC、压缩率、304 命中率
```

> [!note] 优先级
> 先保证超时、资源关闭和有界并发，再优化序列化/压缩；先建立正确 `Cache-Control`/validator，再追求高 304 比例。错误的缓存会比无缓存更危险。

> [!question] 本章自测
> 为什么 `ETag=userId.hashCode()` 无法验证内容变化？`no-cache` 与 `no-store` 有何区别？若连接池 50、业务线程 500 且读超时无限，故障时会形成什么排队链？

## 未纳入源文件

> [!warning] 源目录缺失
> 以下章节不在本次提供的 7 个语料文件中，仅记录缺失编号，不推测标题、目录或内容：
>
> - 第 6 章
> - 第 7 章
> - 第 9 章

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. REST 的六项约束分别是什么？为什么“返回 JSON”不能证明接口是 RESTful？
> 2. Resource、Representation、Application State、Resource State 各是什么？服务器保存数据库状态为何不违反 Stateless？
> 3. Richardson 成熟度 Level 0～3 的区别是什么？Level 2 与 REST 六约束是什么关系？
> 4. `GET`、`HEAD`、`OPTIONS`、`PUT`、`DELETE`、`POST` 的安全性和幂等性分别如何？
> 5. 客户端已知资源 ID 与服务端生成 ID 时，创建资源为什么分别适合 `PUT` 和 `POST`？
> 6. `@ApplicationPath`、`Application#getClasses()`、`getSingletons()`、`ResourceConfig.packages()` 分别怎样确定应用入口和组件注册？
> 7. per-request 与 singleton 资源生命周期有什么线程安全和注入差异？为什么不能用资源实例字段保存共享业务状态？
> 8. `@PathParam`、`@QueryParam`、`@MatrixParam`、`@HeaderParam`、`@CookieParam`、`@FormParam` 应分别从请求哪里取值？
> 9. `@BeanParam`、`@DefaultValue`、`@Encoded`、`@Context` 各解决什么问题？`@Encoded` 为什么不是安全机制？
> 10. 参数字符串转换为 Java 类型时会尝试哪些标准入口？何时编写 `ParamConverterProvider`？
> 11. 请求从 Client 到资源方法再返回实体，Filter、Interceptor、MessageBodyReader/Writer 的完整执行顺序是什么？
> 12. `@PreMatching` 的 `ContainerRequestFilter` 与默认 post-matching Filter 能访问的信息有何不同？
> 13. `@NameBinding` 与 `DynamicFeature` 如何控制 Provider 作用域？请求 Filter 和响应 Filter 的 `@Priority` 顺序为何相反？
> 14. `MessageBodyReader`、`MessageBodyWriter`、`ContextResolver`、`ExceptionMapper`、`ParamConverterProvider` 的输入输出分别是什么？
> 15. MOXy、JSON-P、Jackson、Jettison 的数据模型和配置方式有何差异？什么时候需要 `ContextResolver<ObjectMapper>`？
> 16. `@Valid` 与 `@NotNull` 的职责有何区别？`ConstraintViolationException` 应怎样映射成稳定且脱敏的错误响应？
> 17. `Response.ok()`、`created()`、`noContent()`、`status()` 返回的是何种构建对象？`201`、`202`、`204`、`304`、`409`、`412`、`415`、`406` 各表达什么？
> 18. `Client` 为什么是重量级对象？`WebTarget` 的不可变模式会让哪种分行写法失效？
> 19. `Response.readEntity()`、`Response.close()`、`Client.close()` 与 HTTP 连接池复用有什么关系？
> 20. `CONNECT_TIMEOUT`、`READ_TIMEOUT`、连接租借超时分别覆盖哪个阶段？为什么每路由上限不应大于总连接上限？
> 21. Polling、Long Polling、SSE、WebSocket 的连接形态、数据方向和适用场景分别是什么？
> 22. `@Suspended AsyncResponse` 怎样完成、超时、取消和监听断连？为什么提交 Future 后立即 `get()` 仍会阻塞？
> 23. `CompletionStage` 与标准 `ServerSentEvent` 属于哪个 JAX-RS 版本语境？与 Jersey 2.0 扩展 API 如何区分？
> 24. `Cache-Control: no-cache`、`no-store`、`private`、`max-age`、`must-revalidate` 的准确语义是什么？
> 25. `ETag/If-None-Match` 与 `Last-Modified/If-Modified-Since` 怎样驱动条件 GET？`evaluatePreconditions()` 返回非空 Builder 时应做什么？
> 26. 启用 GZIP 时为什么要返回 `Vary: Accept-Encoding`？哪些实体不值得再次压缩？
> 27. `@Context HttpServletRequest` 会带来什么可移植性代价？哪些需求应优先使用 `UriInfo`、`HttpHeaders`、`Request` 或 `SecurityContext`？
> 28. 如何用 $L=\lambda W$ 粗估在途并发，并把客户端连接池、服务器线程池、异步任务池与下游容量协同起来？

## 相关笔记

- **JAX-RS**
- [[REST]]
- **RESTful Web Service**
- **HTTP方法**
- **HTTP状态码**
- **内容协商**
- **Jersey**
- **Provider**
- **MessageBodyReader**
- **MessageBodyWriter**
- **ExceptionMapper**
- **ContextResolver**
- **ParamConverterProvider**
- **Bean Validation**
- **WebTarget**
- **Invocation**
- **异步响应**
- **SSE**
- **WebSocket**
- **ETag**
- **HTTP缓存**
- **连接池**
- **GZIP**

