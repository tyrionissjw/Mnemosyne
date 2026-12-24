---
title: "REST API 可发现性与 HATEOAS"
source: "c090269e9a410b5a.txt"
author: ""
tags:
  - RESTful/API设计
  - Spring/HATEOAS
  - Web/HTTP
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 2790
---

# REST API 可发现性与 HATEOAS

> [!abstract] 全篇主线
> 本合集覆盖 **RESTful** 最高成熟度要求的三篇：
>
> | 成员文档 | 内容 |
> |---|---|
> | **REST API Discoverability and HATEOAS** | 通用 **HTTP 层**的可发现性三条：405 + `Allow` 头、`Location` 头、`Link` 头 |
> | **HATEOAS for a Spring REST Service** | 成熟度模型、用**事件（events）**解耦发现性、在 Spring MVC 里手动加 `Location` / `Link` / 根入口 |
> | **An Intro to Spring HATEOAS** | 官方库 **Spring HATEOAS**：`ResourceSupport` / `Link` / `ControllerLinkBuilder` 三件套，relations 与实际效果 |
>
> 一句话：**HATEOAS（Hypermedia as the Engine of Application State）是 REST 架构风格中最复杂的约束，也是构建成熟 REST 服务的核心。**

> [!warning] 语料说明
> 三篇均为**纯文本大纲**，**所有代码块（Java 代码、HTTP 报文、Maven 坐标）在抽取中丢失**。
> 凡为便于复习补出的代码 / 报文 / API，统一置于 `> [!note] 补充` 块中，不与原文混淆。

> [!warning] 原文编号异常（全部原样保留，不重排）
> - 第一篇：**直接从 `3.1` 开始**（3.1 / 3.2 / 3.3），前面的 1、2、3 节不在语料中。
> - 第三篇：**缺第 1、2 节**（从 `3. Preparation` 开始）；**缺第 6 节**（5 之后直接到 `7. Spring HATEOAS in Action`）。

> [!tip] 复习建议
> 主线一句话：**"响应必须告诉客户端下一步能干什么、去哪里干"**。
> 实现手段从底层到上层是三级递进：**HTTP 头（`Allow`/`Location`/`Link`）→ Spring MVC 手工拼 URI → Spring HATEOAS 的 `ResourceSupport`/`Link`/`ControllerLinkBuilder`**。

## 目录概览

| 编号 | 小节 | 所属文档 |
|---|---|---|
| 3.1-3.3 | Discover the Valid HTTP Methods / URI of Newly Created Resource / URI to GET All Resources | Discoverability |
| 1 | HATEOAS 与 Richardson 成熟度模型 | Spring REST Service |
| 2 | Decoupling Discoverability Through Events | Spring REST Service |
| 3 | Making the URI of a Newly Created Resource Discoverable | Spring REST Service |
| 4 | Getting a Single Resource | Spring REST Service |
| 5 | Discoverability at the Root | Spring REST Service |
| 3 | Preparation（缺 1、2） | Spring HATEOAS |
| 4.1-4.3 | Adding Hypermedia Support to a Resource / Creating Links / Creating Better Links | Spring HATEOAS |
| 5 | Relations | Spring HATEOAS |
| 7（缺 6） | Spring HATEOAS in Action | Spring HATEOAS |

---

## 第一篇 REST API Discoverability and HATEOAS

> [!tip] 本篇定位
> 纯 **HTTP 协议层**的可发现性约定，**与语言和框架无关**。三节对应三个场景。

### 3.1 Discover the Valid HTTP Methods

原文要点：

1. **当一个 REST API 被一个无效的 HTTP 方法消费时，响应应该是 `405 (METHOD NOT ALLOWED)`**。
2. **API 也必须让客户端知道哪些 HTTP 方法是有效的**，**这是通过 HTTP Header**（即 `Allow` 响应头）。

> [!note] 核心考点：405 + `Allow` 必须成对出现
> ```http
> HTTP/1.1 405 Method Not Allowed
> Allow: GET, POST, PUT, DELETE        ← 明确告知本资源支持的方法
> ```
> | 要素 | 规则 |
> |---|---|
> | **状态码** | 用不支持的方法访问资源 → **405 Method Not Allowed**（不是 400/404） |
> | **响应头** | **`Allow: GET, POST, ...`** —— 列出该资源允许的方法 |
>
> **为什么必须带 `Allow`？** 只返回 405 而不说"哪些可以"，客户端只能**猜或重试**——这违背了 REST 的**自描述（self-descriptive）**原则。
> **对照**：`OPTIONS` 请求也应返回 200 + `Allow` 头来主动宣告支持的方法。

> [!warning] 易错点
> 用 **404** 表示"方法不支持"是常见错误：**资源存在但方法不对 → 405**；资源不存在 → 404。

### 3.2 Discover the URI of Newly Created Resource

原文要点：

1. **创建新的资源必须在响应中包含新创建资源的 URI**。
2. **可使用 HTTP header 的 `Location`**。
3. 示例：**先通过 POST 创建一个资源，在其响应头 `Location` 中获取资源 URI**；**之后，使用获取的 URI 通过 GET 请求得到刚才创建的资源**（代码块丢失）。

> [!note] 核心考点：POST 201 + `Location`（必背）
> ```http
> POST /foos HTTP/1.1
> { "name": "bar" }
>
> HTTP/1.1 201 Created
> Location: http://localhost:8080/foos/7      ← 新资源的 URI
> ```
> ```http
> GET /foos/7 HTTP/1.1                        ← 客户端直接用 Location 里的地址取回资源
> ```
> | 约定 | 值 |
> |---|---|
> | 成功创建的状态码 | **201 Created**（不是 200） |
> | 必回头 | **`Location: <新资源 URI>`** |
> | 客户端行为 | **无需自己拼 URI**，从响应头里读 |
>
> **这正是"可发现性"的价值**：客户端不必知道服务端用什么样的 ID 规则，服务变了也不影响它。

> [!warning] 易错点
> **返回 200 + 空 Location**，或 201 但 Location 省略 —— 客户端就失去了自描述能力，被迫回头依赖文档（属于 Level 2 而非 Level 3）。

### 3.3 Discover the URI to GET All Resources of That Type

- **当通过 GET 获取特定某个类型（比如 `Foo`）的资源时，其响应头里应该包含该类型下所有资源的列表**，**可使用 `Link` 作为响应 Header**。

> [!note] 核心考点：`Link` 头
> ```http
> GET /foos/7 HTTP/1.1
>
> HTTP/1.1 200 OK
> Link: <http://localhost:8080/foos>; rel="collection"    ← 指向该类型资源的集合 URI
> ```
> - **语法**：`<URI>; rel="关系名"`，遵循 RFC 8288（Web Linking）规范；
> - **常见 rel 值**：`self`（自身）、**`collection`**（所属集合）、`next`/`prev`（分页）、`first`/`last`。
>
> **理解**：客户端拿到单个 `Foo` 后，不需要知道"列表页在哪"就能顺着 `Link` 跳回去——这是超媒体驱动的核心。

> [!question] 自测
> 三个约定分别解决什么"下一步"问题？
> 答：**405+`Allow`** 解决"我能用什么方法"；**201+`Location`** 解决"刚建的东西在哪"；**`Link: rel=collection`** 解决"同类还有哪些、怎么回去看列表"。

---

## 第二篇 HATEOAS for a Spring REST Service

### 1. HATEOAS 与 Richardson 成熟度模型

原文要点（本段是全文理论核心）：

1. **HATEOAS（Hypermedia as the engine of application state）是 REST 架构风格中最复杂的约束，也是构建成熟 REST 服务的核心**。
2. **它的重要性在于打破了客户端和服务器之间严格的契约**，**使得客户端可以更加智能和自适应**；**REST 服务本身的演化和更新变得更加容易**。
3. **Richardson 成熟度模型把 REST 服务按成熟度划分为 4 个层次**：

| 层次 | 特征 | 例子 |
|---|---|---|
| **Level 0** | **只使用 HTTP 作为传输方式**，实质是 RPC 的一种具体形式 | **SOAP、XML-RPC** |
| **Level 1** | **引入资源的概念**：每个资源有对应的标识符和表达 | `/foos/1` |
| **Level 2** | **使用不同的 HTTP 方法进行不同的操作**，**并使用 HTTP 状态码表示不同结果** | GET 取资源、**DELETE 删资源**、200/201/404 |
| **Level 3** | **使用 HATEOAS**：**资源的表达中包含链接信息**，**客户端可以根据链接来发现可以执行的动作** | 本篇目标 |

4. **从模型中可以看到，使用 HATEOAS 的 REST 服务是成熟度最高的，也是推荐的做法**。
5. **不使用 HATEOAS 的情况**：
   - **客户端和服务器紧密耦合**；
   - **客户端需要根据服务器提供的相关文档来了解所暴露的资源和对应的操作**；
   - **当服务器发生变化（如修改了资源的 URI），客户端也需要相应修改**。
6. **使用 HATEOAS 的情况**：
   - **客户端可以通过服务器提供的资源表达来智能地发现可执行的操作**；
   - **服务器变化时客户端不需要修改**，**因为资源的 URI 和其他信息都是动态发现的**。

> [!note] 核心考点：Level 2 → Level 3 的那一步究竟加了什么
> - Level 2 你已经会：**正确的动词 + 正确的状态码**；
> - Level 3 额外要求：**响应里带"接下来能做什么"的链接**。
> - **收益的本质**：把"URI 与操作"从**客户端硬编码**变成**服务端下发**，从而**解耦演化**。
>
> 一句话对比：**Level 2：客户端知道 URL 去调；Level 3：客户端跟着服务给的链接走。**

> [!warning] 易错点
> 很多人以为"返回 JSON 里带几个 url 字段就叫 HATEOAS"——关键是**链接必须携带语义关系（rel）**，且**客户端依赖这些链接导航**，而不是拼字符串。

### 2. Decoupling Discoverability Through Events

原文要点：

① **服务发现性需要和 web 层解耦**，**因此不能在 controller 上直接操作响应**，**而是 controller 通过触发事件（events）来操作响应**。

② **创建事件类**（代码块丢失）。

③ **Controller**（代码块丢失）：**两个方法 `findById` 和 `create`**。

> [!note] 核心考点：为什么要引入事件
> | 方案 | 问题 |
> |---|---|
> | **在 controller 里直接操作 response 加 Link/Location** | 每个 controller 方法都要写一遍；**HTTP 关注点污染业务代码**；难以复用与测试 |
> | **用事件解耦（本篇推荐）** | controller 只发事件；**listener 统一加 header** |
>
> ```java
> // ① 事件：携带"当前请求 + 新资源 id"
> public class ResourceCreatedEvent extends ApplicationEvent {
>     private final String resourceId;
>     public ResourceCreatedEvent(HttpServletRequest request, String resourceId) {
>         super(request);
>         this.resourceId = resourceId;
>     }
>     public String getResourceId() { return resourceId; }
>     public HttpServletRequest getRequest() { return (HttpServletRequest) getSource(); }
> }
>
> // ② Controller 只发事件，不碰响应
> @RestController
> @RequestMapping("/foos")
> public class FooController {
>     @Autowired ApplicationEventPublisher publisher;
>
>     @GetMapping("/{id}")  public Foo findById(@PathVariable String id) { ... }
>     @PostMapping         public Foo create(@RequestBody Foo foo) {
>         Foo saved = service.save(foo);
>         publisher.publishEvent(new ResourceCreatedEvent(request, saved.getId()));  // ← 发事件
>         return saved;
>     }
> }
> ```
> **设计价值**：Controller 的返回值保持纯净（业务对象），发现性由**监听器**横向织入——这是典型的**横切关注点**处理思路。

### 3. Making the URI of a Newly Created Resource Discoverable

原文要点：

- **创建一个 listener 来监听 controller 发送的事件**；**对于创建一个资源的事件，使用如下 listener**（代码块丢失）。
- **`ServletUriComponentsBuilder`（Spring 类）用于构建 URI**；**`buildAndExpand()` 方法替换 path 中变量的 `/{idOfNewResource}`**。

> [!note] 补充：监听器写法（对应第一篇 3.2 的 Location 约定）
> ```java
> @Component
> public class ResourceCreatedListener implements ApplicationListener<ResourceCreatedEvent> {
>     @Override
>     public void onApplicationEvent(ResourceCreatedEvent event) {
>         String uri = ServletUriComponentsBuilder
>                 .fromRequestUri(event.getRequest())          // ① 以当前请求 URI 为起点
>                 .path("/{idOfNewResource}")                  // ② 追加含变量的路径
>                 .buildAndExpand(event.getResourceId())       // ③ 用 id 替换变量
>                 .toUriString();
>         event.getResponse().addHeader(HttpHeaders.LOCATION, uri);
>     }
> }
> ```
> | API | 作用 |
> |---|---|
> | **`ServletUriComponentsBuilder`** | Spring 提供的 **URI 构建器**，能从当前 request 推导出 base URI（host、context path） |
> | `fromRequestUri(request)` | 以当前请求 URI 为起点 |
> | `path("/{idOfNewResource}")` | 追加含变量的路径 |
> | **`buildAndExpand(id)`** | **用实际 id 替换 `{idOfNewResource}`** |
> | `toUriString()` | 得到最终 URI 字符串，写入 `Location` 头 |
>
> **收益**：不必硬编码 `http://localhost:8080`，也无须感知 context path —— 由 builder 从 request 推导。

> [!warning] 易错点
> 直接拼字符串（`"http://localhost:8080/foos/" + id`）在换端口、加 context-path、走 HTTPS 时全部失效；用 builder 是唯一稳妥做法。

### 4. Getting a Single Resource

原文要点：

1. **当通过 GET 获取特定某个类型（比如 `Foo`）的资源时，需要将该类型的所有资源加入**（即响应头里加入该类型的集合链接）。
2. **其中 `LinkUtil.createLinkHeader` 如下**；**`LINK_HEADER` 是 `HttpHeaders.LINK`**（代码块丢失）。

> [!note] 补充：单资源响应加 `Link: rel="collection"`
> ```java
> public class LinkUtil {
>     public static final String LINK_HEADER = HttpHeaders.LINK;   // 原文明确指出
>
>     public static String createLinkHeader(String uri, String rel) {
>         return "<" + uri + ">; rel=\"" + rel + "\"";            // <URI>; rel="collection"
>     }
> }
> ```
> ```http
> HTTP/1.1 200 OK
> Link: <http://localhost:8080/foos>; rel="collection"
> ```
> 与第 3 节呼应：**创建新资源加 `Location`；查询单资源加 `Link: rel="collection"`**。

### 5. Discoverability at the Root

- **用于在响应中增加整个服务的入口信息**；**当 client 第一次访问服务时，用于返回 rootContext 的名称**。

> [!note] 核心结论
> **"根的可发现性"是 Level 3 的最后一环**：客户端**第一次进入系统**时，手上只有一个根 URL，服务端必须在根响应里**把主要资源入口都列出来**，客户端才能一路"顺藤摸瓜"。
> ```http
> GET / HTTP/1.1
> HTTP/1.1 200 OK
> Link: <http://localhost:8080/foos>; rel="foos",
>       <http://localhost:8080/bars>; rel="bars"
> ```
> 类比网站首页：`rel` 相当于导航菜单的语义名字，`href` 是链接。

> [!warning] 易错点
> 只给业务资源加了 Link 而**根入口没加**，客户端仍然需要硬编码第一个业务 URL —— **可发现性链条断了**。

---

## 第三篇 An Intro to Spring HATEOAS

> [!tip] 本篇定位
> 前两篇是"手工拼头"，本篇是**用官方库** **Spring HATEOAS** 做同样的事，并提供更好的抽象。
> 本篇编号不完整：**缺 1、2 节，缺 6 节**。

### 3. Preparation（本篇缺第 1、2 节）

原文要点：

1. **如果不用 Spring Boot，那么需要加入如下依赖**（坐标丢失）。
2. 示例：**`Customer` 作为 Resource**（代码块丢失）。

> [!note] 补充：坐标（复习用）
> ```xml
> <!-- Spring Boot 场景 -->
> <dependency>
>     <groupId>org.springframework.boot</groupId>
>     <artifactId>spring-boot-starter-hateoas</artifactId>
> </dependency>
> <!-- 非 Spring Boot 场景（原文所说） -->
> <dependency>
>     <groupId>org.springframework.hateoas</groupId>
>     <artifactId>spring-hateoas</artifactId>
> </dependency>
> ```
> 示例资源类：`Customer`（POJO），后续要被包装成 HATEOAS 资源。

### 4. Adding HATEOAS Support

- **在 Spring HATEOAS 中，不必查询具体的 Context 路径并手动将路径变量连接到 base URI**。
- **Spring HATEOAS 提供 3 种抽象 API：`ResourceSupport`、`Link`、`ControllerLinkBuilder`**。

> [!note] 核心考点：三件套分工（必背）
> | 抽象 | 作用 |
> |---|---|
> | **`ResourceSupport`** | **资源基类**：自定义 Resource **继承它**，从而具备 add link 的能力 |
> | **`Link`** | **链接对象**：由 **`rel`**（关系）与 **`href`**（实际 URI）组成 |
> | **`ControllerLinkBuilder`** | **链接构造器**：**从 controller 类/方法反推 URI，避免硬编码**（见 4.3） |
>
> 这正是本篇相对第二篇的改进：**不再需要 `ServletUriComponentsBuilder` 手工拼路径**。

#### 4.1 Adding Hypermedia Support to a Resource

- **自定义 Resource 需要继承 `ResourceSupport`**。

> [!note] 补充
> ```java
> public class Customer extends ResourceSupport {     // ① 继承 ResourceSupport
>     private String customerId;
>     private String name;
>     private String company;
>     // getters/setters
> }
> ```
> **为什么要继承？** `ResourceSupport` 提供了 `add(Link)` / `getLinks()` 等能力，使**资源本身自带链接集合**——这是 Level 3（"资源的表达中包含链接信息"）的直接落地。

#### 4.2 Creating Links

原文要点：

1. **Spring HATEOAS 提供一个 `Link` 对象用于存储元数据（location or URI of the resource）**；**`Link` 对象由 `rel` 和 `href` 组成**：
   - **`rel` 代表和该资源相关的资源**（relationship）；
   - **`href` 代表实际资源本身（实际地址）**。
2. **`Link` 类遵循 **Atom** 规范中对于链接的定义**，**包含 `rel` 和 `href` 两个属性**：
   - **a、`rel` 表示链接所表示的关系（relationship）**；
   - **b、`href` 表示链接指向的资源标识符，一般是 URI**；
   - **c、资源通常都包含一个 `rel` 值为 `self` 的链接，用来指向该资源本身**。
3. **在 `Customer` 资源的构造器中使用 `ResourceSupport` 的 `add` 方法加入如下 `Link`**（代码块丢失）。
4. **加入 Link 后资源表达形式**（JSON 代码块丢失）。

> [!note] 补充：加 link 与最终的 JSON
> ```java
> public class Customer extends ResourceSupport {
>     public Customer(CustomerEntity e) {
>         this.customerId = e.getId();
>         this.name       = e.getName();
>         add(new Link("http://localhost:8080/customers/" + e.getId()));        // 默认 rel
>         add(new Link("http://localhost:8080/customers/" + e.getId(), "self"));// 显式 rel=self
>     }
> }
> ```
> ```json
> {
>   "customerId": "10A",
>   "name": "Jane",
>   "company": "ABC Company",
>   "_links": {
>     "self": { "href": "http://localhost:8080/customers/10A" }
>   }
> }
> ```
> **关键约定（c 条）**：**每个资源都应有一个 `rel="self"` 指向自身的链接**——这是客户端"我从哪来/我是谁"的锚点。
> JSON 里的 `_links` 就是 `ResourceSupport` 维护的链接集合。

> [!warning] 易错点
> 上面这种写法把 URL 硬编码进构造器，路径变了全挂——这正是 **4.3 要解决的问题**。

#### 4.3 Creating Better Links

- **`ControllerLinkBuilder` 也用于创建 Link**，**但是它无需 hard code**。

> [!note] 核心考点
> ```java
> import static org.springframework.hateoas.server.mvc.WebMvcLinkBuilder.*;   // 新版
> // 旧版：ControllerLinkBuilder
>
> add(linkTo(CustomerController.class)
>         .slash(getCustomerId())
>         .withSelfRel());                       // ← 自动推导 host/port/context-path
>
> // 或从方法导出
> add(linkTo(methodOn(CustomerController.class).getOrdersForCustomer(getCustomerId()))
>         .withRel("orders"));
> ```
> | 做法 | 硬编码？ | 结果 |
> |---|---|---|
> | `new Link("http://localhost:8080/customers/" + id)` | **是** | 换环境即失效 |
> | **`ControllerLinkBuilder.linkTo(...)`** | **否** | 由 **controller 类/方法 + 当前 request** 反推出 URI |
>
> **这个类为什么能"反推"？** 因为它读取 controller 上 `@RequestMapping` 的路径与方法签名（`methodOn` 生成代理），再结合当前请求的 host/context-path，拼出完整 URI。

### 5. Relations

原文要点：

1. **假设有另一个资源 `Order`**。
2. **`CustomerController` 有一个方法返回特定 `Customer` 下的所有 `Order`**（代码块丢失）。

> [!note] 补充：relations 就是把资源之间的关系表达成 link
> ```java
> @RestController
> @RequestMapping("/customers")
> public class CustomerController {
>     @GetMapping("/{customerId}/orders")            // 某个 Customer 下的所有 Order
>     public List<Order> getOrdersForCustomer(@PathVariable String customerId) { ... }
> }
> ```
> ```java
> // Customer 资源里挂上指向其 orders 的链接
> add(linkTo(methodOn(CustomerController.class).getOrdersForCustomer(getCustomerId()))
>         .withRel("orders"));
> ```
> ```json
> "_links": {
>   "self":   { "href": "http://localhost:8080/customers/10A" },
>   "orders": { "href": "http://localhost:8080/customers/10A/orders" }
> }
> ```
> **这正是 `rel` 的意义所在**：`orders` 这个名字表达了"该 Customer 与其订单的关系"，客户端**按关系名导航**，而不需要知道 URL 模板。
> **注意 `methodOn` 的用法**：它生成一个方法调用的**代理记录**，让 `linkTo` 能把方法签名上的 `@RequestMapping` 路径拼出来。

### 7. Spring HATEOAS in Action（本篇缺第 6 节）

原文要点：

1. **访问该方法**（请求示例丢失）。
2. **返回值**（响应 JSON 丢失）。

> [!note] 补充：实际调用效果
> ```http
> GET /customers/10A HTTP/1.1
> Host: localhost:8080
> ```
> ```json
> {
>   "customerId": "10A",
>   "name": "Jane",
>   "company": "ABC Company",
>   "_links": {
>     "self":   { "href": "http://localhost:8080/customers/10A" },
>     "orders": { "href": "http://localhost:8080/customers/10A/orders" }
>   }
> }
> ```
> **客户端如何使用（Level 3 的正确姿势）**：
> 1. 先请求根 → 拿到各资源入口；
> 2. 请求 `/customers/10A` → 得到 `_links`；
> 3. 想看订单时，**读 `_links.orders.href` 再发请求**——**全程不需要硬编码任何业务 URL**。

> [!info] 建议复习原图/示例：资源的 HATEOAS 表达
> 一句话概括：返回体在业务字段之外多了一个 `_links` 对象，用 `rel → href` 描述可用导航；
> **核心结论是「客户端由照文档拼 URL 改为跟着 rel 走」，这正是 Level 2 与 Level 3 的分界线。**

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> **HTTP 层可发现性**
> 1. 用无效 HTTP 方法访问资源应返回什么状态码？还必须在哪个响应头里告知可用方法？
> 2. 创建资源后必须返回哪个状态码与哪个头？客户端如何使用它？
> 3. 获取单个资源时应通过哪个头告知"同类资源的列表"？它的语法是什么？
>
> **成熟度模型**
> 4. Richardson 模型把 REST 分为几层？每层的特征是什么？
> 5. Level 0 的代表技术有哪些？
> 6. Level 2 相对 Level 1 多了什么？Level 3 相对 Level 2 多了什么？
> 7. 不使用 HATEOAS 时，服务端改 URI 会有什么后果？
> 8. 使用 HATEOAS 后为什么客户端不需要修改？
>
> **Spring MVC 手工实现**
> 9. 为什么要把"发现性"与 web 层解耦？怎么做？
> 10. Controller 里示例有哪两个方法？
> 11. `ServletUriComponentsBuilder` 用来做什么？`buildAndExpand()` 的作用是什么？
> 12. `LINK_HEADER` 常量的值是什么？
> 13. "Discoverability at the Root" 解决什么问题？
>
> **Spring HATEOAS**
> 14. Spring HATEOAS 提供的三种抽象分别是什么？各自职责？
> 15. 自定义资源需要继承哪个类？为什么？
> 16. `Link` 由哪两个属性组成？它们的含义分别是什么？
> 17. 为什么资源通常需要一个 `rel="self"` 的链接？
> 18. `Link` 遵循哪个规范的定义？
> 19. `ControllerLinkBuilder` 相比 `new Link(...)` 的优势是什么？
> 20. 如何表达"某 Customer 的所有 Order"这一关系？（`withRel("orders")` + `methodOn`）
> 21. 带 `_links` 的返回体长什么样？客户端应如何使用它？

## 相关笔记

- **RESTful**
- **HATEOAS**
- **Richardson成熟度模型**
- **Spring HATEOAS**
- **HTTP状态码**
- [[HTTP]]
- **事件驱动**
- **Spring MVC**
- **URI**
- **Atom**
- **API设计**