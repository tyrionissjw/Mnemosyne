---
title: "Spring Web"
source: "corpus/c819b3d9ceb24165.txt"
tags:
  - 后端开发/Spring
  - SpringWeb
  - SpringMVC
  - SpringSecurity
  - 常见错误
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 45629
---

# Spring Web

> [!abstract] 本篇覆盖什么
> 《Spring Web 常见错误》精读笔记，共 **9 个专题、21 个案例**，全部来自真实踩坑场景：
> **HTTP 请求处理全流程 → URL 解析 → Header 解析 → Body 转化 → 参数校验 → 过滤器（上/下）→ Spring Security → 统一异常处理**。
> 每个案例统一按「**现象 → 源码级案例解析 → 问题修正**」三层展开，并保留原文的「重点回顾」。
> 全篇**不折叠任何小节**，所有类名、方法名、配置项、属性名均取自原文。

> [!info] 案例速查索引（先看这张表，再决定精读哪一节）
> | # | 专题 | 案例 | 一句话结论 |
> |---|---|---|---|
> | 1.1 | HTTP 流程 | 请求如何被处理 | 内嵌容器 → `DispatcherServlet` → `RequestMappingHandlerMapping` → 反射执行 |
> | 2.1 | URL | `@PathVariable` 遇到 `/` | `AntPathMatcher` 匹配不上 `/hi1/xiao/ming`；结尾 `/` 靠 `useTrailingSlashMatch` 兜底 |
> | 2.2 | URL | 误用 `@RequestParam` | 关闭 `-parameters`/`debug` 后参数名丢失 → 500 |
> | 2.3 | URL | 未考虑参数可选 | `required=true` + 非 Optional → 缺参直接 400 |
> | 3.1 | Header | 用 `Map` 接 Header | **必须用 `MultiValueMap` / `HttpHeaders`**，`Map` 只留一个值 |
> | 3.2 | Header | 大小写 | 直接取忽略大小写；**从 Map 取不忽略** |
> | 3.3 | Header | 自定义 `CONTENT_TYPE` | 特殊 Header，由消息转换器最终决定 |
> | 4.1 | Body | No converter found | 非 Boot 项目需自己加 JSON jar |
> | 4.2 | Body | 返回值「变了」 | 引入 Jackson 后**默认转换器从 Gson 切换**，null 行为不同 |
> | 4.3 | Body | Required request body is missing | **Body 是流，只能读一次**；用 `RequestBodyAdviceAdapter` |
> | 5.1 | 校验 | 对象参数校验失效 | 必须加 `@Validated` 或 `Valid` 开头注解 |
> | 5.2 | 校验 | 嵌套校验失效 | 嵌套字段**必须加 `@Valid`**，`@Validated` 不能修饰 Field |
> | 5.3 | 校验 | 误解 `@Size` | `@Size` 认为 **null 合法**，要配 `@NotNull`/`@NotEmpty` |
> | 6.1 | 过滤器上 | `@WebFilter` 无法注入 | 它只是 **InnerBean**，注入要拿 `FilterRegistrationBean` |
> | 6.2 | 过滤器上 | 多次 `doFilter()` | 业务代码执行两次 |
> | 7.1 | 过滤器下 | `@Order` 无效 | `@WebFilter` 包装时不设置 `order` |
> | 7.2 | 过滤器下 | 过滤器执行两次 | `@WebFilter` + `@Component` **同时用会产生两个 RegistrationBean** |
> | 8.1 | Security | 遗忘 `PasswordEncoder` | `UnmappedIdPasswordEncoder` 抛 `no PasswordEncoder mapped for the id "null"` |
> | 8.2 | Security | `ROLE_` 前缀 | `roles()` 自动加前缀，`authorities()` 不加 |
> | 9.1 | 异常 | 过滤器异常 | `@RestControllerAdvice` **管不到 Filter**，需手工交给 `HandlerExceptionResolver` |
> | 9.2 | 异常 | 404 特殊 | 需同时配 `throw-exception-if-no-handler-found` + `add-mappings=false` |

> [!warning] 语料形态说明
> 本篇语料在抽取时**丢失了全部代码块**（原文以截图/代码段呈现 `pom.xml`、Controller、Filter 等），仅保留标题与文字描述。
> 因此本笔记中所有**类名、方法签名、配置项、属性值、异常信息**均严格取自原文文字；凡原文只描述「修改如下」而未给出代码的，均以 `> [!warning] 语料缺失` 显式标注，**不编造代码**。
> 原文笔误亦原样标注（见 1.10）。

## 一、5 分钟轻松了解一个 HTTP 请求的处理过程

> [!note] 本章目标
> 抓主线：**绑定一个内嵌容器（**Tomcat**/**Jetty**/其他）来接收请求 → 为请求寻找一个合适的方法 → **反射**执行它**。
> 中间还有无数细节，但**抓住这个核心思想**，对理解后面所有错误案例大有裨益。

### 1.1 添加一个 HTTP 接口的关键「元素」

以 Spring Boot 为例，添加一个 HTTP 接口的代码里包含三个关键元素：

| 元素 | 示例 |
|---|---|
| **请求的 Path** | `hi` |
| **请求的方法** | `Get` |
| **对应方法的执行** | `hi()` |

如果自己实现 HTTP 请求处理，伪代码逻辑是：
① 需要**有一个地方（例如 Map）去维护从 HTTP path/method 到具体执行方法的映射**；
② **当一个请求来临时，根据请求的关键信息来获取对应的需要执行的方法**；
③ **根据方法定义解析出调用方法的参数值，然后通过反射调用方法，获取返回结果**。

除此之外，还需要**利用底层通信层来解析出 HTTP 请求**——只有解析出请求了，才能知道 path/method 等信息，才有后续的执行。

### 1.2 Spring 本身不提供通信层

**对于 Spring 而言，它本身并不提供通信层的支持，它是依赖于 **Tomcat**、**Jetty** 等容器来完成通信层的支持**。例如当我们引入 [[Spring Boot]] 时，我们就**间接依赖了 Tomcat**。

### 1.3 自由组合 → 可无缝换容器

正是这种自由组合的关系，让我们可以**直接置换容器而不影响功能**。例如可以通过配置从默认的 **Tomcat 切换到 Jetty**。

> [!warning] 语料缺失
> 原文在此处给出了「切换 Jetty 的具体配置」，但代码块在抽取时丢失。标准做法是**在 `spring-boot-starter-web` 中 `<exclusion>` 掉 `spring-boot-starter-tomcat`，再加入 `spring-boot-starter-jetty`**。

### 1.4 Tomcat 何时被启动

依赖了 Tomcat 后，**Spring Boot 在启动的时候，就会把 Tomcat 启动起来**做好接收连接的准备。关于 Tomcat 如何被启动，可以通过调用栈来了解其过程（原文给出调用栈截图）。

说白了，**就是调用下述代码行就会启动 Tomcat**：`TomcatWebServer` 初始化处（原文代码块丢失）。

### 1.5 为什么使用的是 Tomcat

可以看 **条件装配类**（原文指 `ServletWebServerFactoryAutoConfiguration` / `TomcatServletWebServerFactoryConfiguration` 一类的自动配置）：
**前面我们默认依赖了 Tomcat 内嵌容器的 JAR，所以下面的条件会成立，进而就依赖上了 Tomcat**。

> [!note] 本质
> 是 **`@ConditionalOnClass` 条件注解**在起作用：classpath 里有 Tomcat 的类 → 装配 Tomcat 的 `ServletWebServerFactory`。
> 这与 4.1「`jackson2Present` / `gsonPresent` 决定消息转换器」是**同一套机制**（Classpath 存在性驱动自动装配）。

### 1.6 NIO 通信接收数据

有了 Tomcat 后，**当一个 HTTP 请求访问时，会触发 Tomcat 底层提供的 NIO 通信来完成数据的接收**，这点可以从
`org.apache.tomcat.util.net.NioEndpoint.Poller#run` 中看出来：

- 上述代码会完成**请求事件的监听和处理**，最终在 **`processKey`** 中**把请求事件丢入线程池**去处理。
- **线程池对这个请求的处理的调用栈**：最终会进入 **Spring Boot 的处理核心，即 `DispatcherServlet`**（原文调用栈未截取完整）。

> [!abstract] `DispatcherServlet` 的定位
> **`DispatcherServlet` 是用来处理 HTTP 请求的中央调度入口程序**，为**每一个 Web 请求映射一个请求的处理执行体（API controller/method）**。

### 1.7 `DispatcherServlet` 的核心：它本质上是一种 Servlet

它**本质上就是一种 Servlet**，所以它是由下面的 Servlet 核心方法触发：`service()`（原文代码块丢失）。

最终它执行到的是 **`doService()`**，**这个方法完成了请求的分发和处理**。

### 1.8 分发与执行（两个关键步骤）

#### 1.8.1 ① 分发：根据请求寻找对应的执行方法

- 寻找方法参考 **`DispatcherServlet#getHandler`**。
- **具体的查找远比开始给出的 Map 查找来得复杂**，但是**无非还是一个根据请求寻找候选执行方法的过程**。
- **这里的关键映射 Map，其实就是 `RequestMappingHandlerMapping`**。

#### 1.8.2 ② 执行：反射执行寻找到的执行方法

- 参考 **`org.springframework.web.method.support.InvocableHandlerMethod#doInvoke`**。
- **最终我们是通过反射来调用执行方法的**。

#### 1.8.3 ③ Handler 的映射是如何构建出来的

**核心关键就是 `RequestMappingHandlerMapping` 这个 Bean 的构建过程**：
- 它的构建完成后，会**调用 `afterPropertiesSet`** 来做一些额外的事。
- 其中关键的操作是 **`AbstractHandlerMethodMapping#processCandidateBean`** 方法。
- `isHandler(beanType)` 的实现中，**判断的关键条件是：是否标记了合适的注解（`Controller` 或者 `RequestMapping`）**。**只有标记了，才能添加到 Map 信息**。

> [!note] 一句话总结构建逻辑
> **Spring 在构建 `RequestMappingHandlerMapping` 时，会处理所有标记 `Controller` 和 `RequestMapping` 的注解，然后解析它们构建出请求到处理的映射关系。**

### 1.9 小结

> 以上即为 Spring Boot 处理一个 HTTP 请求的核心过程，无非就是**绑定一个内嵌容器（Tomcat/Jetty/其他）来接收请求，然后为请求寻找一个合适的方法，最后反射执行它**。

### 1.10 本篇原文笔误清单

> [!warning] 原文笔误（本笔记保留原文并在此集中标注）
> - `@PathVarible`（案例 2.2 标题）——应为 `@PathVariable`。
> - `paramters` / `LocalVaribleTable`——应为 `parameters` / `LocalVariableTable`。
> - `RetentionPolicy 为 RUNTIM`——应为 `RUNTIME`。
> - `Jaskson`（4.4 重点回顾）——应为 `Jackson`。
> - `Spirng 容器`——应为 `Spring 容器`。
> - `doFIlter()`——应为 `doFilter()`。
> - `ElasticeSearch`——应为 `Elasticsearch`。
> - `WebServletHandler 处理了所有被 @WebFilter 注解的类`（6.1 案例解析）——按上下文应为 **`WebFilterHandler`**，原文疑似笔误。
> - 案例 2.3「问题修正」编号为 **1、2、4、4**（缺 3 且 4 重复）。
> - 案例 3.2「案例解析」出现**两个「3、」**（存取 Map / 从 Map 获取）。
> - 案例 4.2 正文中有孤立的 **`5`** 一行（原文「这个决定可以参考」后接编号 5，代码块丢失导致断层）。
> - 案例 9.1 出现**两个「2、」**（校验 Token / 验证失败情况）。
> - 案例 9.2「案例解析」出现**两个「4、」**。
> - 「案例解析」标题在本篇中一律保留原样，未改为「解析」。

## 二、Spring Web URL 解析常见错误

### 2.1 案例 1：当 `@PathVariable` 遇到 `/`

1. 在解析一个 URL 时，我们经常会使用 `@PathVariable` 这个注解：

```java
@GetMapping("/hi1/{name}")
public String hi1(@PathVariable("name") String name) { return name; }
```

当我们使用 `http://localhost:8080/hi1/xiaoming` 访问这个服务时，会返回 `"xiaoming"`，即 **Spring 会把 `name` 设置为 URL 中对应的值**。

2. 看起来顺风顺水，但是**假设这个 `name` 中含有特殊字符 `/`**（例如 `http://localhost:8080/hi1/xiao/ming`），会如何？
   - 如果我们不假思索，或许答案是 `"xiao/ming"`？
   - 然而**稍微敏锐点的程序员都会判定这个访问是会报错的**。**当 `name` 中含有 `/`，这个接口不会为 `name` 获取任何值，而是直接报 Not Found 错误**。
   - **当然这里的「找不到」并不是指 `name` 找不到，而是指服务于这个特殊请求的接口**。

3. 实际上，**这里还存在另外一种错误**：即**当 `name` 的字符串以 `/` 结尾时，`/` 会被自动去掉**。
   - 例如我们访问 `http://localhost:8080/hi1/xiaoming/`，**Spring 并不会报错，而是返回 `xiaoming`**。

#### 2.1.1 案例解析

1. 实际上，这两种错误都是 **URL 匹配执行方法**的相关问题。URL 匹配执行方法的大致过程参考 **`AbstractHandlerMethodMapping#lookupHandlerMethod`**，大体分为这样几个基本步骤。

##### 2.1.1.1 步骤 1：根据 Path 进行精确匹配

- 这个步骤执行的代码语句是 **`this.mappingRegistry.getMappingsByUrl(lookupPath)`**。
- 实际上，它是查询 **`MappingRegistry#urlLookup`**。
- 查询 `urlLookup` 是一个**精确匹配 Path** 的过程。很明显，`http://localhost:8080/hi1/xiao/ming` 的 `lookupPath` 是 `"/hi1/xiao/ming"`，**并不能得到任何精确匹配**。
- **这里需要补充的是，`"/hi1/{name}"` 这种定义本身也没有出现在 `urlLookup` 中**。

##### 2.1.1.2 步骤 2：假设 Path 没有精确匹配上，则执行模糊匹配

- 在步骤 1 匹配失败时，会根据请求来尝试**模糊匹配**。显然，`"/hi1/{name}"` 这个匹配方法已经出现在待匹配候选中了。
- 具体匹配过程可以参考方法 **`RequestMappingInfo#getMatchingCondition`**：
  - **现在我们知道匹配会查询所有的信息，例如 Header、Body 类型以及 URL 等。如果有一项不符合条件，则不匹配。**
- 在我们的案例中，当使用 `http://localhost:8080/hi1/xiaoming` 访问时，其中 **`patternsCondition` 是可以匹配上的**。实际的匹配方法执行是通过 **`AntPathMatcher#match`** 来执行。
- **但是当我们使用 `http://localhost:8080/hi1/xiao/ming` 来访问时，`AntPathMatcher` 执行的结果是 `"/hi1/xiao/ming"` 匹配不上 `"/hi1/{name}"`。**

##### 2.1.1.3 步骤 3：根据匹配情况返回结果

- ① **如果找到匹配的方法，则返回方法；如果没有，则返回 `null`**。在本案例中，`http://localhost:8080/hi1/xiao/ming` 因为找不到匹配方法最终报 **404** 错误。**追根溯源就是 `AntPathMatcher` 匹配不了 `"/hi1/xiao/ming"` 和 `"/hi1/{name}"`。**
- ② 思考 `http://localhost:8080/hi1/xiaoming/` 为什么没有报错而是直接去掉了 `/`：
  - 负责执行 `AntPathMatcher` 匹配的是 **`PatternsRequestCondition#getMatchingPattern`**。
  - 在这段代码中，`AntPathMatcher` 匹配不了 `"/hi1/xiaoming/"` 和 `"/hi1/{name}"`，所以不会直接返回。
  - 进而，在 **`useTrailingSlashMatch` 这个参数启用时（默认启用）**，**会把 Pattern 结尾加上 `/` 再尝试匹配一次**。
  - **如果能匹配上，在最终返回 Pattern 时就隐式自动加 `/`。**

> [!warning] 记忆点
> `{name}` **默认只能匹配一段路径**（不含 `/`）；结尾多一个 `/` 之所以还能命中，是 `useTrailingSlashMatch=true` 的**二次尝试**在兜底，不是 `{name}` 本身能匹配 `/`。

#### 2.1.2 问题修正

1. 我们可能会想到可以**先用 `**` 匹配上路径，等进入方法后再尝试去解析**，这样就可以万无一失吧：

```java
@GetMapping("/hi1/**")
public String hi1(HttpServletRequest request) { /* 自己 split 解析 */ }
```

**但是这种修改方法还是存在漏洞**：**假设我们路径的 `name` 中刚好又含有 `"/hi1/"`，则 `split` 后返回的值就并不是我们想要的。**

2. 实际上，**更合适的修订代码示例如下**（原文代码块丢失）——思路是**用 `HttpServletRequest` 拿到完整路径后，按已知前缀做一次剥离**，而不是按分隔符切分。经过修改，**两个错误都得以解决**。

3. 当然也存在一些其他的方案：
   - **对传递的参数进行 URL 编码以避免出现 `/`**；
   - 或者**干脆直接把这个变量作为请求参数、Header 等，而不是作为 URL 的一部分**。
   - 你完全可以根据具体情况来选择合适的方案。

### 2.2 案例 2：错误使用 `@RequestParam`、`@PathVariable` 等注解

> [!warning] 原文笔误
> 本节标题原文写作 `@PathVarible`（缺 a），正确为 `@PathVariable`。

1. 我们是不是可以用下面这种方式来定义（**不写注解的 value**）：

```java
@GetMapping("/hi2")
public String hi2(@RequestParam String name) { ... }
```

2. **这种方式确实是可以的，本地测试也能通过**。但当我们**换一个项目**时，**有可能上线后就失效了，然后报错 500，提示匹配不上**。

#### 2.2.1 案例解析

1. 要理解这个问题出现的原因，首先需要把问题复现出来。例如我们可以**修改 `pom.xml` 来关掉两个选项**（原文代码块丢失）。

上述配置**显示关闭了 `parameters` 和 `debug`**，这 2 个参数的作用可以参考下面的表格：

| 编译参数 | 写入 class 的信息 | 是否含参数名 |
|---|---|---|
| **`debug`** | **`LocalVariableTable`**（原文写作 `LocalVaribleTable`） | ✅ 含 `name` |
| **`parameters`**（原文写作 `paramters`） | **`MethodParameters`** | ✅ 含 `name` |

2. 通过上述描述，我们可以看出**这 2 个参数控制了一些 debug 信息是否加进 class 文件中**。我们可以开启这两个参数来编译，然后使用 **`javap` 命令**来查看信息（原文命令丢失）。

3. **如果你关闭这两个参数，则 `name` 这个名称自然就没有了**。而这个方法本身在 `@RequestParam` 中又没有指定名称，那么 Spring 此时还能找到解析的方法么？
   - **答案是否定的**。
   - Spring 解析请求参数名称的过程参考 **`AbstractNamedValueMethodArgumentResolver#updateNamedValueInfo`**：
     - 其中 **`NamedValueInfo` 的 `name` 为 `@RequestParam` 指定的值。很明显，在本案例中，为 `null`。**
   - 所以这里我们就会尝试调用 **`parameter.getParameterName()`** 来获取参数名作为解析请求参数的名称。但是，**很明显，关掉上面两个开关后，就不可能在 class 文件中找到参数名了**。
   - **当参数名不存在，`@RequestParam` 也没有指明，自然就无法决定到底要用什么名称去获取请求参数，所以就会报本案例的错误。**

#### 2.2.2 问题修正

1. 模拟出了问题是如何发生的，我们自然可以**通过开启这两个参数让其工作起来**。但是思考这两个参数的作用，**很明显，它可以让我们的程序体积更小，所以很多项目都会青睐去关闭这两个参数**。

2. **为了以不变应万变，正确的修正方式是必须显式在 `@RequestParam` 中指定请求参数名**：

```java
@GetMapping("/hi2")
public String hi2(@RequestParam("name") String name) { ... }
```

> [!warning] 最大的坑：IDE 里能跑，产线挂
> **IDE 都喜欢开启相关 debug 参数，所以 IDE 里运行的程序不见得对产线适应**——例如针对 `parameters` 这个参数，**IDEA 默认就开启了**。
> 于是「本地好好的，上了线 500」。**永远显式写参数名**，不要依赖编译器保留参数名。

3. 顺带一个小困惑：我们这里讨论的参数，和 **`@QueryParam`、`@PathParam`** 有什么区别？

| 维度 | `@RequestParam` / `@PathVariable` | `@QueryParam` / `@PathParam` |
|---|---|---|
| 归属 | **Spring 框架中的注解**，**需要额外导入依赖包** | **JAX-RS 自身的注解**，**不需要额外导包** |
| 另 | **不同注解的参数也不完全一致** | 见 [[JavaEE8 Cookbook]] 的 1.3.6 |

### 2.3 案例 3：未考虑参数是否可选

1. 我们提到了 `@RequestParam` 的使用。而对于它的使用，我们常常会遇到另外一个问题。**当需要特别多的请求参数时，我们往往会忽略其中一些参数是否可选**。例如存在类似这样的代码：

```java
@GetMapping("/hi4")
public String hi4(@RequestParam("name") String name,
                 @RequestParam("address") String address) { ... }
```

2. 在访问 `http://localhost:8080/hi4?name=xiaoming&address=beijing` 时并不会出问题，但是**一旦用户仅仅使用 `name` 做请求**（即 `http://localhost:8080/hi4?name=xiaoming`）时，则会直接报错：
   - **此时，返回错误码 400，提示请求格式错误：此处缺少 `address` 参数。**
3. 实际上，部分初学者即使面对这个错误，也会觉得惊讶：**既然不存在 `address`，`address` 应该设置为 `null`，而不应该是直接报错**不是么？

#### 2.3.1 案例解析

1. 这里我们也能按注解名（`@RequestParam`）来确定解析发生的位置是在 **`RequestParamMethodArgumentResolver`** 中。参考其父类方法 **`AbstractNamedValueMethodArgumentResolver#resolveArgument`**。

2. **当缺少请求参数的时候，通常我们会按照以下几个步骤进行处理：**

##### 2.3.1.1 ① 查看 `namedValueInfo` 的默认值，如果存在则使用它

- 这个变量实际是通过 **`RequestParamMethodArgumentResolver#createNamedValueInfo`** 来获取的。
- 实际上就是 **`@RequestParam` 的相关信息**。

##### 2.3.1.2 ② 在 `@RequestParam` 没有指明默认值时，会查看这个参数是否必须，如果必须，则按错误处理

**若要判定一个参数是否是必须的，需要同时满足两个条件**：

| 条件 | 内容 |
|---|---|
| **条件 1** | **`@RequestParam` 指明了必须（即属性 `required` 为 `true`，实际上它也是默认值）** |
| **条件 2** | **要求 `@RequestParam` 标记的参数本身不是可选的** |

我们可以通过 **`MethodParameter#isOptional`** 方法看下「可选」的具体含义：
- **在不使用 Kotlin 的情况下，所谓可选，就是参数的类型为 `Optional`，或者任何标记了注解名为 `Nullable` 且 `RetentionPolicy` 为 `RUNTIME` 的注解。**
  > 原文写作 `RUNTIM`，缺 E，属笔误。

##### 2.3.1.3 ③ 如果不是必须，则按 `null` 去做具体处理

- **如果接受类型是 `boolean`，返回 `false`；如果是基本类型则直接报错**（原文此处不展开）。
- 结合我们的案例，我们的参数**符合步骤 2 中判定为必选的条件**，所以最终会执行方法 **`AbstractNamedValueMethodArgumentResolver#handleMissingValue`**。

#### 2.3.2 问题修正

**让参数有默认值或为非可选即可**，具体方法包含以下几种（原文编号为 1、2、4、4，**缺 3 且 4 重复**，按原文保留）：

```java
// 1、设置 @RequestParam 的默认值
@RequestParam(value = "address", defaultValue = "beijing") String address

// 2、设置 @RequestParam 的 required 值
@RequestParam(value = "address", required = false) String address

// 4、标记任何名为 Nullable 且 RetentionPolicy 为 RUNTIME 的注解
@RequestParam("address") @Nullable String address

// 4、修改参数类型为 Optional
@RequestParam("address") Optional<String> address
```

> [!warning] 坑：基本类型 + `required=false` 仍然会炸
> 即便 `required = false`，如果参数类型是 **`int` / `boolean` 之外的基本类型**（如 `long`、`double`），**没有默认值时会直接报错**（只有 `boolean` 会兜底为 `false`）。
> 所以**可选参数一律用包装类型**（`Integer` / `Long`）或 `Optional`，别用基本类型。

## 三、Spring Web Header 解析常见错误

### 3.1 案例 1：接受 Header 使用错 Map 类型

1. 在 Spring 中解析 Header 时，我们在多数场合中是直接按需解析的。例如，我们想使用一个名为 `myHeaderName` 的 Header，我们会书写代码如下：**定义一个参数，标记上 `@RequestHeader`，指定要解析的 Header 名即可**。

2. 但是**假设我们需要解析的 Header 很多时**，按照上面的方式很明显会使得参数越来越多。在这种情况下，**我们一般都会使用 `Map` 去把所有的 Header 都接收到**，然后直接对 Map 进行处理。于是我们可能会写出下面的代码：**粗略测试程序，你会发现一切都很好。而且上面的代码也符合针对接口编程的范式，即使用了 `Map` 这个接口类型**。

3. **但是上面的接口定义在遇到下面的请求时，就会超出预期**：
   - 这里存在一个 Header 名为 `myHeader`，**不过这个 Header 有两个值**。
   - **此时我们执行请求，会发现返回的结果并不能将这两个值如数返回**。

#### 3.1.1 案例解析

1. 对于一个**多值的 Header**，在实践中，通常有两种方式来实现：
   - **方式 1**：`myHeader: value1` + `myHeader: value2`（**重复同名 Header**）
   - **方式 2**：`myHeader: value1,value2`（**逗号分隔的单个 Header**）—— 也就是我们测试请求中的格式

2. 对于一个 Header 的解析，主要有两种方式，分别实现在 **`RequestHeaderMethodArgumentResolver`** 和 **`RequestHeaderMapMethodArgumentResolver`** 中，**它们都继承于 `AbstractNamedValueMethodArgumentResolver`，但是应用的场景不同**。我们可以对比下它们的 **`supportsParameter()`**：

| Resolver | 适用场景 |
|---|---|
| **`RequestHeaderMethodArgumentResolver`** | 标记了 `@RequestHeader` 的参数，**类型不是 `Map`** |
| **`RequestHeaderMapMethodArgumentResolver`** | 标记了 `@RequestHeader` 的参数，**类型是 `Map`** |

3. 在我们的案例中，很明显，参数类型定义为 `Map`，所以使用的自然是 **`RequestHeaderMapMethodArgumentResolver`**。接下来查看它是如何解析 Header 的，关键代码参考 **`resolveArgument()`**：
   - **针对我们的案例，这里并不是 `MultiValueMap`，所以我们会走入 `else` 分支**。
   - 这个分支**首先会定义一个 `LinkedHashMap`，然后将请求一一放置进去，并返回**。
   - 其中第 30 行是去解析获取 Header 值的实际调用，在不同的容器下实现不同。例如在 **Tomcat** 容器下，它的执行方法参考 **`MimeHeaders#getValue`**：
     - **当一个请求出现多个同名 Header 时，我们只要匹配上任何一个即立马返回。**
     - **所以在本案例中，只返回了一个 Header 的值。**

#### 3.1.2 问题修正

1. 在 `RequestHeaderMapMethodArgumentResolver` 的 `resolveArgument()` 中，**假设我们的参数类型是 `MultiValueMap`，我们一般会创建一个 `LinkedMultiValueMap`**，然后使用下面的语句来获取 Header 的值并添加到 Map 中去——**可以获取多个 Header 值**。
   - 另外**假设我们定义的是 `HttpHeaders`（也是一种 `MultiValueMap`），我们会直接创建一个 `HttpHeaders` 来存储所有的 Header**。

2. **有了上面的解析，我们可以得出这样一个结论：要完整接收到所有的 Header，不能直接使用 `Map` 而应该使用 `MultiValueMap`。** 我们可以采用以下两种方式来修正这个问题：

```java
// 方式 1
public String hi(@RequestHeader MultiValueMap<String, String> headers)

// 方式 2（推荐）
public String hi(@RequestHeader HttpHeaders headers)
```

3. **对比来说，方式 2 更值得推荐**，因为**它使用了大多数人常用的 Header 获取方法**，例如获取 `Content-Type` 直接调用它的 **`getContentType()`** 即可，诸如此类，非常好用。

### 3.2 案例 2：错认为 Header 名称首字母可以一直忽略大小写

1. **在 HTTP 协议中，Header 的名称是无所谓大小写的**。在使用各种框架构建 Web 时，我们都会把这个事实铭记于心。
2. 我们使用请求来测试接口是可以获取到对应的值的。
3. 另外，结合案例 1，我们知道可以使用 `Map` 来接收所有的 Header，那么**这种方式下是否也可以忽略大小写呢**？
   - **综合来看，直接获取 Header 是可以忽略大小写的，但是如果从接收过来的 Map 中获取 Header 是不能忽略大小写的。**

#### 3.2.1 案例解析

1. 对于 `@RequestHeader("MyHeader") String myHeader` 的定义，Spring 使用的是 **`RequestHeaderMethodArgumentResolver`** 来做解析。解析的方法参考 **`RequestHeaderMethodArgumentResolver#resolveName`**：
   - 从上述方法的关键调用 **`request.getHeaderValues(name)`** 去按图索骥，我们可以找到查找 Header 的最根本方法，即 **`org.apache.tomcat.util.http.ValuesEnumerator#findNext`**：
   - `name` 即为查询的 Header 名称，**可以看出这里是忽略大小写的**。

2. 如果我们用 `Map` 来接收所有的 Header，我们来看下这个 Map 最后存取的 Header 和获取的方法有没有忽略大小写。

3. **存取 Map 的 Header 是没有忽略大小写的**：
   - 参考案例 1 解析部分贴出的代码，可以看出，**在存取 Header 时，需要的 key 是遍历 `webRequest.getHeaderNames()` 的返回结果**。
   - 而这个方法的执行过程参考 **`org.apache.tomcat.util.http.NamesEnumerator#findNext`**：
   - **这里，返回结果并没有针对 Header 的名称做任何大小写忽略或转化工作。**

4. **从 Map 中获取的 Header 也没有忽略大小写**：
   - **这点可以从返回是 `LinkedHashMap` 类型看出，`LinkedHashMap` 的 `get()` 未忽略大小写。**

> [!warning] 原文编号笔误
> 本节「案例解析」出现了**两个「3、」**（「存取 Map 的 Header…」与「从 Map 中获取的 Header…」），按原文保留。

#### 3.2.2 问题修正

1. **就从接收类型 `Map` 中获取 Header 时注意下大小写就可以了**（修正代码原文丢失）。
2. 你可以思考一个问题：**如果我们使用 `HttpHeaders` 来接收请求，那么从它里面获取 Header 是否可以忽略大小写呢？**
   - **这点你可以通过它的构造器推测出来**：
   - **可以看出，它使用的是 `LinkedCaseInsensitiveMap`，而不是普通的 `LinkedHashMap`。所以这里是可以忽略大小写的。**

```java
public String hi(@RequestHeader HttpHeaders headers) {
    headers.get("myheader");   // ✅ HttpHeaders 内部是 LinkedCaseInsensitiveMap，忽略大小写
}
```

3. **在实际使用时，虽然 HTTP 协议规范可以忽略大小写，但是不是所有框架提供的接口方法都是可以忽略大小写的。**

> [!info] 三种接 Header 方式的「大小写 + 多值」能力矩阵
> | 方式 | 多值 | 忽略大小写 |
> |---|---|---|
> | `@RequestHeader("x") String` | ❌（只取第一个） | ✅ |
> | `@RequestHeader Map` | ❌（只存一个值） | ❌（`LinkedHashMap`） |
> | `@RequestHeader MultiValueMap` | ✅ | ❌ |
> | `@RequestHeader HttpHeaders` | ✅ | ✅（`LinkedCaseInsensitiveMap`） |
>
> **结论：默认就用 `HttpHeaders`。**

### 3.3 案例 3：试图在 Controller 中随意自定义 `CONTENT_TYPE` 等

1. Header 可以出现在返回中。正因为如此，一些应用会试图去定制一些 Header 去处理。例如使用 **Spring Boot 基于 Tomcat 内置容器**的开发中，存在下面这样一段代码**去设置两个 Header，其中一个是常用的 `CONTENT_TYPE`，另外一个是自定义的，命名为 `myHeader`**。

2. 运行程序测试下（访问 `GET http://localhost:8080/hi3`），我们会得到如下结果：
   - **可以看到 `myHeader` 设置成功了，但是 `Content-Type` 并没有设置成我们想要的 `"application/json"`，而是 `"text/plain;charset=UTF-8"`。**

#### 3.3.1 案例解析

1. 首先我们来看下在 Spring Boot 使用内嵌 Tomcat 容器时，尝试添加 Header 会执行哪些关键步骤。

**第一步**：查看 **`org.apache.catalina.connector.Response#addHeader`** 方法：
   - **正常添加一个 Header 是可以添加到 Header 集里面去的**；
   - **但是如果这是一个 `Content-Type`，则事情会变得不一样。它并不会如此做，而是去做另外一件事**，即**通过 `Response#checkSpecialHeader` 的调用来设置 `org.apache.coyote.Response#contentType` 为 `application/json`**。
   - **最终我们获取到的 Response 如下**：**Headers 里并没有 `Content-Type`，而我们设置的 `Content-Type` 已经作为 `coyoteResponse` 成员的值了。**

2. 当然也不意味着后面一定不会返回，我们可以继续跟踪后续执行。**在案例代码返回 `ok` 后，我们需要对返回结果进行处理，执行方法为 `RequestResponseBodyMethodProcessor#handleReturnValue`**。

3. 而在上述代码的调用中，**`writeWithMessageConverters` 会根据返回值及类型做转化，同时也会做一些额外的事情**。它的一些关键实现步骤：

##### 3.3.1.1 ① 决定用哪一种 MediaType 返回

- **上述代码是先根据是否具有 `Content-Type` 头来决定返回的 MediaType**；
- **通过前面的分析它是一种特殊的 Header，在 Controller 层并没有被添加到 Header 中去，所以在这里只能根据返回的类型、请求的 `Accept` 等信息协商出最终用哪种 MediaType**。
- **实际上这里最终使用的是 `MediaType#TEXT_PLAIN`。**
- **这里还需要补充说明下，没有选择 JSON 是因为在都支持的情况下，`TEXT_PLAIN` 默认优先级更高**，参考代码 **`WebMvcConfigurationSupport#addDefaultHttpMessageConverters`** 可以看出**转化器是有优先顺序的**，所以用上述代码中的 **`getProducibleMediaTypes()`** 遍历 Converter 来收集可用 MediaType **也是有顺序的**。

##### 3.3.1.2 ② 选择消息转化器并完成转化

- 决定完 MediaType 信息后，即可去选择转化器并执行转化：
  - **即结合 `targetType`（String）、`valueType`（String）、`selectedMediaType`（`MediaType#TEXT_PLAIN`）三个信息来决策可以使用哪种消息 Converter。**
- **最终，本案例选择的是 `StringHttpMessageConverter`**，在最终调用父类方法 **`AbstractHttpMessageConverter#write`** 执行转化时，**会尝试添加 `Content-Type`**，具体代码参考 **`AbstractHttpMessageConverter#addDefaultHeaders`**：
  - **结合案例，参考代码，我们可以看出，我们使用的是 `MediaType#TEXT_PLAIN` 作为 `Content-Type` 的 Header**，毕竟之前我们添加 `Content-Type` 这个 Header 并没有成功。
  - **最终运行结果也就不出意外了，即 `"Content-Type: text/plain;charset=UTF-8"`。**

4. **虽然我们在 Controller 设置了 `Content-Type`，但是它是一种特殊的 Header，所以在 Spring Boot 基于内嵌 Tomcat 开发时并不一定能设置成功，最终返回的 `Content-Type` 是根据实际的返回值及类型等多个因素来决定的。**

#### 3.3.2 问题修正

1. **返回符合预期也并非是在 Controller 设置的功劳**。不过围绕目标，我们也可以这样去修改下：

##### 3.3.2.1 ① 修改请求中的 `Accept` 头，约束返回类型

- **即带上 `Accept` 头，这样服务器在最终决定 MediaType 时，会选择 `Accept` 的值**。
- 具体执行可参考方法 **`AbstractMessageConverterMethodProcessor#getAcceptableMediaTypes`**。

##### 3.3.2.2 ② 标记返回类型

- **主动显式指明类型**：即**使用 `produces` 属性来指明即可**。
- **这样的方式影响的是可以返回的 Media 类型，一旦设置，下面的方法就可以只返回一个指明的类型了**。
- 参考 **`AbstractMessageConverterMethodProcessor#getProducibleMediaTypes`**。

```java
@GetMapping(value = "/hi3", produces = MediaType.APPLICATION_JSON_VALUE)
```

> [!note] 两条路径的本质
> **方式 ① 改的是 `getAcceptableMediaTypes()`（客户端侧意愿）；方式 ② 改的是 `getProducibleMediaTypes()`（服务端侧能力）。**
> 二者取**交集**决定最终 MediaType——这就是内容协商的全部秘密。

2. **上述两种方式，一个修改了 `getAcceptableMediaTypes` 返回值，一个修改了 `getProducibleMediaTypes`，这样就可以控制最终协商的结果为 JSON 了，从而影响后续的执行结果。**
3. **虽然我们最终结果返回的 `Content-Type` 头是 JSON 了，但是对于内容的加工，仍然采用的是 `StringHttpMessageConverter`**，感兴趣的话你可以自己去研究下原因。

#### 3.3.3 重点回顾

1. **要完整接收到所有的 Header，不能直接使用 `Map` 而应该使用 `MultiValueMap`。** 深究原因，**Spring 在底层解析 Header 时如果接收参数是 `Map`，则当请求的 Header 是多 Value 时，只存下了其中一个 Value**。
2. **在 HTTP 协议规定中，Header 的名称是无所谓大小写的。但是这并不意味着所有能获取到 Header 的途径，最终得到的 Header 名称都是统一大小写的。**
3. **不是所有的 Header 在响应中都能随意指定**，虽然表面看起来能生效，但是**最后返回给客户端的仍然不是你指定的值**。例如，**在 Tomcat 下，`CONTENT_TYPE` 这个 Header 就是这种情况**。

## 四、Spring Web Body 转化常见错误

### 4.1 案例 1：`No converter found for return value of type`

1. **在直接用 Spring MVC 而非 Spring Boot 来编写 Web 程序时**，我们基本都会遇到 **`No converter found for return value of type`** 这种错误。实际上，我们编写的代码都非常简单，例如：

```java
@RestController
public class HelloController {
    @GetMapping("/hi")
    public Student hi() { return new Student("xiaoming", Integer.valueOf(12)); }
}
```

2. 然后，我们的 `pom.xml` 文件也都是**最基本的必备项**。
3. **但是当我们运行起程序，执行测试代码，就会报错。**

#### 4.1.1 案例解析

1. 当我们的请求到达 Controller 层后，我们获取到了一个对象（即案例中的 `new Student("xiaoming", Integer.valueOf(12))`），**那么这个对象应该怎么返回给客户端呢？用 JSON 还是用 XML，还是其他类型编码？此时就需要一个决策**，我们可以先找到这个决策的关键代码所在，参考方法 **`AbstractMessageConverterMethodProcessor#writeWithMessageConverters`**。

**上述代码的基本逻辑**：

| 步骤 | 内容 |
|---|---|
| ① | **查看请求的头中是否有 `ACCEPT` 头，如果没有则可以使用任何类型** |
| ② | **查看当前针对返回类型（即 `Student` 实例）可以采用的编码类型** |
| ③ | **取上面两步获取结果的交集来决定用什么方式返回** |

2. **比较代码，我们可以看出，假设第 2 步中就没有找到合适的编码方式，则直接报案例中的错误。**
3. 那么当前可采用的编码类型是怎么决策出来的呢？我们可以进一步查看方法 **`AbstractMessageConverterMethodProcessor#getProducibleMediaTypes`**：
   - **假设当前没有显式指定返回类型（例如给 `GetMapping` 指定 `produces` 属性），那么则会遍历所有已经注册的 `HttpMessageConverter` 查看是否支持当前类型，从而最终返回所有支持的类型。**
4. 那么这些 `MessageConverter` 是怎么注册过来的？
   - **在 Spring MVC（非 Spring Boot）启动后，我们都会构建 `RequestMappingHandlerAdapter` 类型的 Bean 来负责路由和处理请求。**
   - **具体而言，当我们使用 `<mvc:annotation-driven/>` 时，我们会通过 `AnnotationDrivenBeanDefinitionParser` 来构建这个 Bean。**
   - **而在它的构建过程中，会决策出以后要使用哪些 `HttpMessageConverter`**，相关代码参考 **`AnnotationDrivenBeanDefinitionParser#getMessageConverters`**：
     - **这里我们会默认使用一些编解码器，例如 `StringHttpMessageConverter`**；
     - **但是像 JSON、XML 等类型，若要加载编解码，则需要 `jackson2Present`、`gsonPresent` 等变量为 `true`。**
5. 这里我们可以选取 `gsonPresent` 看下何时为 `true`：
   - **假设我们依赖了 Gson 包，我们就可以添加上 `GsonHttpMessageConverter` 这种转化器。**
   - **但是可惜的是，我们的案例并没有依赖上任何 JSON 的库，所以最终在候选的转换器列表里，并不存在 JSON 相关的转化器。**
   - 最终候选列表示例（原文截图）显示：**并没有任何 JSON 相关的编解码器。而针对 `Student` 类型的返回对象，上面的这些编解码器又不符合要求，所以最终走入了报错代码行。**

#### 4.1.2 问题修正

1. **不是每种类型的编码器都会与生俱来，而是根据当前项目的依赖情况决定是否支持。**
2. **要解析 JSON，我们就要依赖相关的包**，所以这里我们可以**以 Gson 为例修正下这个问题**：

```xml
<dependency>
    <groupId>com.google.code.gson</groupId>
    <artifactId>gson</artifactId>
</dependency>
```

**我们添加了 Gson 的依赖到 `pom.xml`。重新运行程序和测试案例，你会发现不再报错了。**

> [!note] 与 1.5 的条件装配呼应
> 这里的 `jackson2Present` / `gsonPresent` 就是「**classpath 里有没有某个类**」的布尔开关——与 Tomcat/Jetty 的选择（1.5）是**同一套自动装配思想**。
> **Spring Boot 之所以很少遇到本案例，是因为 `spring-boot-starter-web` 默认就带上了 Jackson。**

### 4.2 案例 2：变动地返回 Body

1. 上述代码接受了一个 `Student` 对象，然后原样返回。我们使用测试请求进行测试。
2. **但是随着项目的推进，在代码并未改变时，我们可能会返回以下结果**：
   - **即当 `age` 取不到值，开始并没有序列化它作为响应 Body 的一部分，后来又序列化成 `null` 作为 Body 返回了。**
3. 问题：**在什么情况下会如此？如何规避这个问题，保证我们的返回始终如一？**

#### 4.2.1 案例解析

1. 如果我们发现上述问题，那么很有可能是这样一种情况造成的：**在后续的代码开发中，我们直接依赖或者间接依赖了新的 JSON 解析器，例如依赖了 Jackson**。
2. **当存在多个 Jackson 解析器时，我们的 Spring MVC 会使用哪一种呢？** 这个决定可以参考优先级顺序（原文此处代码块丢失，只留下一个孤立的编号 `5`）。
3. **从上述代码可以看出，Jackson 是优先于 Gson 的。所以我们的程序不知不觉已经从 Gson 编解码切换成了 Jackson。所以此时，行为就不见得和之前完全一致了。**

> [!warning] 语料缺失
> 原文此处「这个决定可以参考」后仅剩编号 **`5`**，对应代码/截图丢失。可确定的结论是：**`MappingJackson2HttpMessageConverter` 的优先级高于 `GsonHttpMessageConverter`**（与 `WebMvcConfigurationSupport#addDefaultHttpMessageConverters` 的注册顺序一致）。

4. **针对本案例中序列化值为 null 的字段的行为而言，我们可以分别看下它们的行为是否一致：**

| 解析器 | 默认 ObjectMapper/Gson 来源 | 对 null 的行为 |
|---|---|---|
| **Gson** | **`GsonHttpMessageConverter` 默认使用 `new Gson()`** 来构建 Gson，它的构造器中指明了相关配置；**从 `DEFAULT_SERIALIZE_NULLS` 可以看出，它是默认不序列化 null 的** | **不输出 null 字段** |
| **Jackson** | **`MappingJackson2HttpMessageConverter` 使用 `Jackson2ObjectMapperBuilder.json().build()`** 来构建 `ObjectMapper`，它默认只显式指定了两个配置 | **默认对 null 做序列化** → `age` 为 null 时**仍然被序列化** |

5. **通过上面两种 JSON 序列化的分析可以看出，返回的内容在依赖项改变的情况下确实可能发生变化。**

#### 4.2.2 问题修正

1. 那么针对这个问题，如何修正呢？**即保持在 Jackson 依赖项添加的情况下，让它和 Gson 的序列化行为一致**。可以按照以下方式进行修改：
   - **我们可以直接使用 `@JsonInclude` 这个注解，让 Jackson 和 Gson 的默认行为对于 null 的处理变成一致。**

```java
@JsonInclude(JsonInclude.Include.NON_NULL)
public class Student { ... }
```

2. **上述修改方案虽然看起来简单，但是假设有很多对象如此，万一遗漏了怎么办呢？所以可以从全局角度来修改。**
3. **但是如何修改 `ObjectMapper` 呢？**
   - **这个对象是由 `MappingJackson2HttpMessageConverter` 构建的，看似无法插足去修改。**
   - **实际上，我们在非 Spring Boot 程序中，可以按照下面这种方式来修改：我们用自动注入的方式获取到 `RequestMappingHandlerAdapter`，然后找到 Jackson 解析器，进行配置即可。**
4. **通过上述两种修改方案，我们就能做到忽略 null 的 `age` 字段了。**

> [!info] Spring Boot 下的正确做法（原文未展开，按上下文补充标注）
> Boot 项目**不要**去改 `RequestMappingHandlerAdapter`，而是：
> ① `spring.jackson.default-property-inclusion=non_null`（配置项）；
> ② 或自定义一个 `Jackson2ObjectMapperBuilderCustomizer` Bean。
> 另：**Jackson 注解用法详见 [[JavaEE8 Cookbook]] 的 1.8.4.1.11。**

> [!warning] 通用教训
> 「**我只是加了个依赖，接口返回值就变了**」——这类问题的根源是**默认实现的优先级被悄悄替换**。
> 排查黄金路径：**先看 classpath 引入了哪些 JSON 库 → 再看 `HttpMessageConverter` 的实际顺序 → 最后统一 null/日期/命名策略**。

### 4.3 案例 3：`Required request body is missing`

1. 通过案例 1，我们已经能够解析 Body 了，但是有时候，我们会有一些很好的想法。例如**为了查询问题方便，在请求过来时，自定义一个 Filter 来统一输出具体的请求内容**。
2. 然后，我们可以把这个 Filter **添加到 `web.xml`** 并配置。
3. 再测试下 Controller 层中定义的接口，运行测试，我们会发现下面的日志：
   - **可以看到，请求的 Body 确实在请求中输出了，但是后续的操作直接报错了，错误提示：`Required request body is missing`。**

#### 4.3.1 案例解析

1. 要了解这个错误的根本原因，你得知道这个错误抛出的源头。查阅请求 Body 转化的相关代码，有这样一段关键逻辑（参考 **`RequestResponseBodyMethodProcessor#readWithMessageConverters`**）：
   - **当使用了 `@RequestBody` 且是必须时，如果解析出的 Body 为 `null`，则报错提示 `Required request body is missing`。**
2. 所以我们要继续追踪代码，来查询什么情况下会返回 body 为 `null`。关键代码参考 **`AbstractMessageConverterMethodArgumentResolver#readWithMessageConverters`**。
3. **当 message 没有 body 时（`message.hasBody()` 为 `false`），则将 body 认为是 `null`。**
   - 继续查看 message 本身的定义，**它是一种包装了请求 Header 和 Body 流的 `EmptyBodyCheckingHttpInputMessage` 类型**。
   - **Body 为空的判断是由 `pushbackInputStream.read()` 其值为 `-1` 来判断出的，即没有数据可以读取。**
   - **假设有 Body，`read()` 的执行不就把数据读取走了一点么？确实如此，所以这里我使用了 `pushbackInputStream.unread(b)` 调用来把读取出来的数据归还回去，这样就完成了是否有 Body 的判断，又保证了 Body 的完整性。**

> [!note] `PushbackInputStream` 的小技巧
> 先 `read()` 一个字节判断是否为空，再 `unread(b)` **把字节塞回流里**——这样既完成了「有没有 Body」的探测，又不破坏 Body 完整性。这是流「只读一次」约束下的标准解法。

4. 分析到这里，再结合前面的案例，你应该能想到造成 Body 缺失的原因了吧？

| 原因 | 说明 |
|---|---|
| ① | **本身就没有 Body** |
| ② | **有 Body，但是 Body 本身代表的流已经被前面读取过了** |

5. **很明显，我们的案例属于第 2 种情况，即在过滤器中，我们就已经将 Body 读取完了。在这种情况下，作为一个普通的流，已经没有数据可以供给后面的转化器来读取了。**

#### 4.3.2 问题修正

1. **即定义一个 `RequestBodyAdviceAdapter` 的 Bean**：
   - **我们可以看到方法 `afterBodyRead` 的命名，很明显，这里的 Body 已经是从数据流中转化过的。**
2. **那么它是如何工作起来的呢？** 我们可以查看下面的代码（参考 **`AbstractMessageConverterMethodArgumentResolver#readWithMessageConverters`**）：
   - **当一个 Body 被解析出来后，会调用 `getAdvice()` 来获取 `RequestResponseBodyAdviceChain`；然后在这个 Chain 中，寻找合适的 Advice 并执行。**
3. **正好我们前面定义了 `PrintRequestBodyAdviceAdapter`，所以它的相关方法就被执行了。从执行时机来看，此时 Body 已经解析完毕了**，也就是说，**传递给 `PrintRequestBodyAdviceAdapter` 的 Body 对象已经是一个解析过的对象，而不再是一个流了**。
4. **通过上面的 Advice 方案，我们满足了类似的需求，又保证了程序的正确执行。** 至于其他的一些方案，你可以来思考一下。

> [!warning] 为什么不用「把 Body 缓存起来再回填」的 `ContentCachingRequestWrapper`？
> 思路可行但**成本高**：需要包一层 Wrapper 并把缓存的字节重新塞回 `ServletInputStream`，还要在 Filter 链最外层做。
> 而 **`RequestBodyAdviceAdapter` 是 Spring 官方给的扩展点**，时机天然在「解析之后」，**零侵入、零性能损耗**。
> 注意：它**只对 `@RequestBody` 生效**，读取 `HttpServletRequest.getInputStream()` 的场景仍然要自己缓存。

#### 4.3.3 重点回顾

1. **不同的 Body 需要不同的编解码器，而使用哪一种是协商出来的**，协商过程大体如下：
   - **查看请求头中是否有 `ACCEPT` 头，如果没有则可以使用任何类型**；
   - **查看当前针对返回类型（即 `Student` 实例）可以采用的编码类型**；
   - **取上面两步获取的结果的交集来决定用什么方式返回。**
2. **在非 Spring Boot 程序中，JSON 等编解码器不见得是内置好的，需要添加相关的 JAR 才能自动依赖上**，而**自动依赖的实现是通过检查 Class 是否存在来实现的**：**当依赖上相关的 JAR 后，关键的 Class 就存在了，相应的编解码器功能也就提供上了。**
3. **不同的编解码器的实现（例如 JSON 工具 Jackson 和 Gson）可能有一些细节上的不同**，所以**你一定要注意当依赖一个新的 JAR 时，是否会引起默认编解码器的改变，从而影响到一些局部行为的改变。**
   > 原文写作 `Jaskson`，属笔误。
4. **在尝试读取 HTTP Body 时，你要注意到 Body 本身是一个流对象，不能被多次读取。**

## 五、Spring Web 参数验证常见错误

### 5.1 案例 1：对象参数校验失效

1. 在构建 Web 服务时，我们一般都会对一个 HTTP 请求的 Body 内容进行校验。例如我们来看这样一个案例及对应代码。当开发一个学籍管理系统时，我们会提供了一个 API 接口去添加学生的相关信息，其对象定义参考下面的代码：

```java
public class Student {
    @Size(max = 10)
    private String name;
}
```

**这里我们使用了 `@Size(max = 10)` 给学生的姓名做了约束（最大为 10 字节），以拦截姓名过长、不符合「常情」的学生信息的添加。**

2. 定义完对象后，我们再定义一个 Controller 去使用它。
3. 我们提供了一个支持学生信息添加的接口。启动服务后，使用 IDEA 自带的 HTTP Client 工具来发送下面的请求以添加一个学生，**当然，这个学生的姓名会远超想象（即 `this_is_my_name_which_is_too_long`）**。
4. **很明显，发送这样的请求（`name` 超长）是期待 Spring Validation 能拦截它的，我们的预期响应如下**（省略部分响应字段）。
5. **但是理想与现实往往有差距。实际测试会发现，使用上述代码构建的 Web 服务并没有做任何拦截。**

#### 5.1.1 案例解析

1. 首先，我们来看下 `RequestBody` 接受对象校验发生的位置和条件。假设我们构建 Web 服务使用的是 Spring Boot 技术，我们可以参考下面的时序图了解它的核心执行步骤：
   - **当一个请求来临时，都会进入 `DispatcherServlet`，执行其 `doDispatch()`**，此方法会根据 Path、Method 等关键信息定位到负责处理的 Controller 层方法（即 `addStudent` 方法），然后**通过反射去执行这个方法**，具体反射执行过程参考下面的代码（**`InvocableHandlerMethod#invokeForRequest`**）：
   - **要使用 Java 反射去执行一个方法，需要先获取调用的参数**，上述代码正好验证了这一点：`getMethodArgumentValues()` 负责获取方法执行参数，`doInvoke()` 负责使用这些获取到的参数去执行。
2. 而具体到 `getMethodArgumentValues()` 如何获取方法调用参数，可以参考 `addStudent` 的方法定义，我们需要**从当前的请求（`NativeWebRequest`）中构建出 `Student` 这个方法参数的实例**。
   - 那么如何构建出这个方法参数实例？**Spring 内置了相当多的 `HandlerMethodArgumentResolver`**。
3. **当试图构建出一个方法参数时，会遍历所有支持的解析器（Resolver）以找出适合的解析器**，查找代码参考 **`HandlerMethodArgumentResolverComposite#getArgumentResolver`**：
   - **对于 `student` 参数而言，它被标记为 `@RequestBody`，当遍历到 `RequestResponseBodyMethodProcessor` 时就会匹配上**。匹配代码参考其 `RequestResponseBodyMethodProcessor` 的 `supportsParameter` 方法：
   - **找到 Resolver 后，就会执行 `HandlerMethodArgumentResolver#resolveArgument` 方法。它首先会根据当前的请求（`NativeWebRequest`）组装出 `Student` 对象并对这个对象进行必要的校验**，校验的执行参考 **`AbstractMessageConverterMethodArgumentResolver#validateIfApplicable`**：
4. **如上述代码所示，要对 `student` 实例进行校验（执行 `binder.validate(validationHints)` 方法），必须匹配下面两个条件的其中之一：**

| 条件 | 内容 |
|---|---|
| **条件 A** | **标记了 `org.springframework.validation.annotation.Validated` 注解** |
| **条件 B** | **标记了其他类型的注解，且注解名称以 `Valid` 关键字开头** |

5. **因此，结合案例程序，我们知道：`student` 方法参数并不符合这两个条件，所以即使它的内部成员添加了校验（即 `@Size(max = 10)`），也不能生效。**

#### 5.1.2 问题修正

1. **即对于 `RequestBody` 接受的对象参数而言，要启动 Validation，必须将对象参数标记上 `@Validated` 或者其他以 `@Valid` 关键字开头的注解。**

```java
// 2、标记 @Validated
public void addStudent(@Validated @RequestBody Student student)

// 3、标记 @Valid 关键字开头的注解（可以直接使用 javax.validation.Valid）
public void addStudent(@Valid @RequestBody Student student)
```

4. **另外，我们也可以自定义一个以 `Valid` 关键字开头的注解**，定义完成后，将它标记给 `student` 参数对象。

> [!warning] 自定义 Valid 前缀注解的头号坑
> **当使用第 3 种修正方法（自定义注解）时，一定要注意自定义的注解要显式标记 `@Retention(RetentionPolicy.RUNTIME)`，否则校验仍不生效。**
> **究其原因，不显式标记 `RetentionPolicy` 时，默认使用的是 `RetentionPolicy.CLASS`**——而这种类型的注解信息**虽然会被保留在字节码文件（`.class`）中，但在加载进 JVM 时就会丢失了**。所以**在运行时，依据这个注解来判断是否校验，肯定会失效**。
>
> 原文写作 `RUNTIM`（缺 E），属笔误。

> [!info] 判断条件的「前缀匹配」细节
> 条件 B 是「**注解名称以 `Valid` 关键字开头**」，**不是**「必须是 `javax.validation.Valid`」。
> 所以 `@ValidXxx`、`@Validated` 都命中——`@Validated` 之所以也被允许，是因为它**同时**满足条件 A。
> 这也解释了为什么 Spring 自己的 `@Validated` 与 JSR 的 `@Valid` 在这里**都能开启校验**，但二者语义不同：`@Validated` 支持**分组校验**，`@Valid` 支持**级联**（见 5.2）。

### 5.2 案例 2：嵌套校验失效

1. **Validation 最容易忽略的是对嵌套对象的校验**。学生可能还需要一个联系电话信息，所以我们可以定义一个 `Phone` 对象，然后关联上学生对象：

```java
public class Student {
    @Size(max = 10)
    private String name;
    private Phone phone;          // 嵌套对象
}
public class Phone {
    @Size(max = 10)
    private String number;
}
```

**这里我们也给 `Phone` 对象做了合法性要求（`@Size(max = 10)`），当我们使用下面的请求（请求 body 携带一个联系电话信息超过 10 位），测试校验会发现这个约束并不生效。**

#### 5.2.1 案例解析

1. 在解析案例 1 时，我们提及**只要给对象参数 `student` 加上 `@Valid`（或 `@Validated` 等注解）就可以开启这个对象的校验**。
   - **但实际上，关于 `student` 本身的 `Phone` 类型成员是否校验是在校验过程中（即案例 1 中的代码行 `binder.validate(validationHints)`）决定的。**
2. **在校验执行时，首先会根据 `Student` 的类型定义找出所有的校验点，然后对 `Student` 对象实例执行校验**，这个逻辑过程可以参考代码 **`ValidatorImpl#validate`**：
   - 这里语句 **`beanMetaDataManager.getBeanMetaData(rootBeanClass)`** 根据 `Student` 类型组装出 **`BeanMetaData`**，**`BeanMetaData` 即包含了需要做的校验（即 Constraint）**。
3. **在组装 `BeanMetaData` 过程中，会根据成员字段是否标记了 `@Valid` 来决定（记录）这个字段以后是否做级联校验**，参考代码 **`AnnotationMetaDataProvider#getCascadingMetaData`**：
   - 在上述代码中 **`annotatedElement.isAnnotationPresent(Valid.class)`** 决定了 **`CascadingMetaDataBuilder#cascading`** 是否为 `true`。
   - **如果是，则在后续做具体校验时，做级联校验**，而**级联校验的过程与宿主对象（即 `Student`）的校验过程大体相同，即先根据对象类型获取定义再来做校验**。
   - **在当前案例代码中，`phone` 字段并没有被 `@Valid` 标记，所以关于这个字段信息的 `cascading` 属性肯定是 `false`，因此在校验 `Student` 时并不会级联校验它。**

#### 5.2.2 问题修正

1. **要让嵌套校验生效，解决的方法只有一种，就是加上 `@Valid`**：

```java
public class Student {
    @Size(max = 10)
    private String name;
    @Valid                 // ← 必须加，否则 Phone 内部的约束永不生效
    private Phone phone;
}
```

2. **当修正完问题后，我们会发现校验生效了**。而如果此时去调试修正后的案例代码，**会看到 `phone` 字段 MetaData 信息中的 `cascading` 确实为 `true` 了**。
3. **使用 `@Validated` 来修正这个问题，但是此时你会发现，不考虑源码是否支持，代码本身也编译不过，这主要在于 `@Validated` 的定义是不允许修饰一个 Field 的**：

> [!warning] 记忆点（高频面试）
> | 注解 | 可用位置 | 分组 | 级联 |
> |---|---|---|---|
> | **`@Valid`**（`javax.validation`） | **方法参数、字段、方法返回值** | ❌ | ✅ |
> | **`@Validated`**（Spring） | **类、方法参数**；**不能修饰 Field** | ✅ | ❌（靠方法级 `validateOn` 之外的方式） |
>
> 所以：**外层方法参数上用 `@Validated`（为了分组），嵌套字段上一律用 `@Valid`（因为 `@Validated` 编译不过）。**

### 5.3 案例 3：误解校验执行

1. 之前我们定义的学生对象的姓名要求是小于 10 字节的（即 `@Size(max = 10)`）。此时我们可能想完善校验，例如，**我们希望姓名不能是空**，此时你可能很容易想到去修改关键行代码如下：`@Size(min = 1, max = 10)`。
2. 然后，我们以下面的 JSON Body 做测试：**测试结果符合我们的预期**。
3. 但是假设更进一步，**用下面的 JSON Body（去除 `name` 字段）做测试呢？我们会发现校验失败了。**
4. 这结果难免让我们有一些惊讶，也倍感困惑：**`@Size(min = 1, max = 10)` 都已经要求最小字节为 1 了，难道还只能约束空字符串（即 `""`），不能约束 `null`？**

#### 5.3.1 案例解析

1. **如果我们稍微留心点的话，就会发现其实 `@Size` 的 Javadoc 已经明确了这种情况**：
   - 如图所示，**`"null elements are considered valid"`** 很好地解释了约束不住 `null` 的原因。
2. **这里我们找到了完成 `@Size` 约束的执行方法，参考 `SizeValidatorForCharSequence#isValid` 方法**：
   - **如代码所示，当字符串为 `null` 时，直接通过了校验，而不会做任何进一步的约束检查。**

#### 5.3.2 问题修正

1. **关于这个问题的修正，其实很简单，我们可以使用其他的注解（`@NotNull` 或 `@NotEmpty`）来加强约束**：

```java
@NotEmpty   // 同时拒绝 null 和 ""（会先判 null 再判长度）
@Size(max = 10)
private String name;
```

**完成代码修改后，重新测试，你就会发现约束已经完全满足我们的需求了。**

> [!info] 三个「空」注解的边界
> | 注解 | `null` | `""` | `" "` |
> |---|---|---|---|
> | `@NotNull` | ❌ 拒绝 | ✅ | ✅ |
> | `@NotEmpty` | ❌ 拒绝 | ❌ 拒绝 | ✅ |
> | `@NotBlank` | ❌ 拒绝 | ❌ 拒绝 | ❌ 拒绝（**先 trim**） |
>
> 另见 [[JavaEE8 Cookbook]] 的 1.1.4：`@NotBlank` **会在校验前 trim 字符串**。

## 六、Spring Web 过滤器使用常见错误（上）

### 6.1 案例 1：`@WebFilter` 过滤器无法被自动注入

1. 假设我们要基于 Spring Boot 去开发一个学籍管理系统。**为了统计接口耗时，可以实现一个过滤器如下**（标记了 `@WebFilter`）。
2. 这个过滤器标记了 `@WebFilter`。所以**在启动程序中，我们需要加上扫描注解（即 `@ServletComponentScan`）让其生效**。
3. 然后，我们提供了一个 `StudentController` 接口来供学生注册。**上述程序完成后，你会发现一切按预期执行。**
4. 但是假设有一天，我们可能需要把 `TimeCostFilter` 记录的统计数据输出到专业的度量系统（Elasticsearch/InfluxDB 等）里面去，我们可能会添加这样一个 Service 类。**完成后你会发现，Spring Boot 都无法启动了**。

> [!question] 核心疑问
> **为什么会出现这样的问题？既然 `TimeCostFilter` 生效了，看起来也像一个普通的 Bean，为什么不能被自动注入？**

#### 6.1.1 案例解析

1. **本质上，过滤器被 `@WebFilter` 修饰后，`TimeCostFilter` 只会被包装为 `FilterRegistrationBean`，而 `TimeCostFilter` 自身，只会作为一个 `InnerBean` 被实例化**，这意味着 **`TimeCostFilter` 实例并不会作为 Bean 注册到 Spring 容器**。
   - **所以当我们想自动注入 `TimeCostFilter` 时，就会失败了。**
   - 知道这个结论后，我们可以带着两个问题去理清一些关键的逻辑：
     ① **`FilterRegistrationBean` 是什么？**
     ② **它是如何被定义的？`TimeCostFilter` 是怎么实例化，并和 `FilterRegistrationBean` 关联起来的？**

##### 6.1.1.1 问题 ①：`FilterRegistrationBean` 是什么？它是如何定义的？

- ① **实际上，`WebFilter` 的全名是 `javax.servlet.annotation.WebFilter`，很明显，它并不属于 Spring，而是 Servlet 的规范。**
  - **当 Spring Boot 项目中使用它时，Spring Boot 使用了 `org.springframework.boot.web.servlet.FilterRegistrationBean` 来包装 `@WebFilter` 标记的实例。**
  - **从实现上来说，即 `FilterRegistrationBean#Filter` 属性就是 `@WebFilter` 标记的实例。**
  - 另外，**当我们定义一个 Filter 类时，我们可能想的是，我们会自动生成它的实例，然后以 Filter 的名称作为 Bean 的名字来指向它。但是调试下你会发现，在 Spring Boot 中，Bean 名字确实是对的，只是 Bean 实例其实是 `FilterRegistrationBean`。**
- ② **那么这个 `FilterRegistrationBean` 最早是如何获取的呢？** 这还得追溯到 `@WebFilter` 这个注解是如何被处理的。**使用 `@WebFilter` 时，Filter 被加载有两个条件：**

| 条件 | 内容 |
|---|---|
| **条件 1** | **声明了 `@WebFilter`** |
| **条件 2** | **在能被 `@ServletComponentScan` 扫到的路径之下** |

- ③ **这里我们直接检索对 `@WebFilter` 的使用，可以发现 `WebFilterHandler` 类使用了它**，直接在 **`doHandle()`** 中加入断点，开始调试。
  - **从堆栈上，我们可以看出对 `@WebFilter` 的处理是在 Spring Boot 启动时，而处理的触发点是 `ServletComponentRegisteringPostProcessor` 这个类。**
  - **它继承了 `BeanFactoryPostProcessor` 接口，实现对 `@WebFilter`、`@WebListener`、`@WebServlet` 的扫描和处理，其中对于 `@WebFilter` 的处理使用的就是上文中提到的 `WebFilterHandler`。**
  - **最终，`WebServletHandler` 通过父类 `ServletComponentHandler` 的模版方法模式，处理了所有被 `@WebFilter` 注解的类**：

```java
// 关键代码（简化）：通过 BeanDefinitionBuilder 动态构建 FilterRegistrationBean 的 BeanDefinition
BeanDefinitionBuilder builder = BeanDefinitionBuilder.rootBeanDefinition(FilterRegistrationBean.class);
// ... 从 @WebFilter 的属性中取值填充
registry.registerBeanDefinition(name, builder.getBeanDefinition());
```

  > [!warning] 原文笔误
  > 此处原文写作 **`WebServletHandler` 通过父类 `ServletComponentHandler` 的模版方法模式**处理 `@WebFilter`——按上下文应为 **`WebFilterHandler`**，原文疑似笔误。

  - **从这里，我们第一次看到了 `FilterRegistrationBean`。通过调试上述代码的最后一行，可以看到，最终我们注册的 `FilterRegistrationBean`，其名字就是我们定义的 `WebFilter` 的名字。**

##### 6.1.1.2 问题 ②：`TimeCostFilter` 何时被实例化？

- 我们可以在 `TimeCostFilter` 的构造器中加个断点，然后使用调试的方式快速定位到它的初始化时机。
- **在上述的关键调用栈中，结合源码，你可以找出一些关键信息：**
  1. **Tomcat 等容器启动时，才会创建 `FilterRegistrationBean`；**
  2. **`FilterRegistrationBean` 在被创建时（`createBean`）会创建 `TimeCostFilter` 来装配自身，`TimeCostFilter` 是通过 `ResolveInnerBean` 来创建的；**
  3. **`TimeCostFilter` 实例最终是一种 `InnerBean`**，我们可以通过调试视图看到它的一些关键信息。
- **最终 `TimeCostFilter` 实例是一种 `InnerBean`，所以自动注入不到也就非常合理了。**

#### 6.1.2 问题修正

1. **从上述的解析中，我们可以了解到，当使用 `@WebFilter` 修饰过滤器时，`TimeCostFilter` 类型的 Bean 并没有注册到 Spring 容器中，真正注册的是 `FilterRegistrationBean`。** 这里考虑到可能存在多个 Filter，所以我们可以这样修改下案例代码：

```java
@Autowired
@Qualifier("com.spring.puzzle.filter.TimeCostFilter")   // ① 类型是 FilterRegistrationBean
private FilterRegistrationBean<?> timeCostFilter;        // ② 名称是包含包名的长名称
```

| 要点 | 内容 |
|---|---|
| **①** | **注入的类型是 `FilterRegistrationBean` 类型，而不是 `TimeCostFilter` 类型** |
| **②** | **注入的名称是包含包名的长名称，即 `com.spring.puzzle.filter.TimeCostFilter`（不能用 `TimeCostFilter`），以便于存在多个过滤器时进行精确匹配** |

**经过上述修改后，代码成功运行无任何报错，符合我们的预期。**

> [!tip] 更推荐的写法
> 如果过滤器**需要注入 Spring Bean**（绝大多数真实场景都是），**不要用 `@WebFilter` + `@ServletComponentScan`**，而是：
> ```java
> @Component            // 让 Filter 本身成为 Spring Bean，依赖注入正常
> @Order(1)
> public class TimeCostFilter implements Filter { ... }
> ```
> 或者手工注册 `FilterRegistrationBean`（见 7.1.2）。`@WebFilter` 只适合**无依赖、纯 Servlet 规范**的极简过滤器。

### 6.2 案例 2：Filter 中不小心多次执行 `doFilter()`

1. 如果我们需要构建的过滤器是**针对全局路径有效，且没有任何特殊需求**（主要是指对 Servlet 3.0 的一些异步特性支持），那么**你完全可以直接使用 `Filter` 接口（或者继承 Spring 对 `Filter` 接口的包装类 `OncePerRequestFilter`），并使用 `@Component` 将其包装为 Spring 中的普通 Bean**，也是可以达到预期的需求。
2. **你都可能会遇到一个共同的问题：业务代码重复执行多次。** 考虑到上一个案例用的是 `@ServletComponentScan` + `@WebFilter`，这里我们不妨再以 `@Component` + `Filter` 接口的实现方式来呈现下我们的案例。
3. 首先，还是需要通过 Spring Boot 创建一个 Web 项目，**不过已经不需要 `@ServletComponentScan`**。`StudentController` 保持功能不变。**另外我们定义一个 `DemoFilter` 用来模拟问题，这个 Filter 标记了 `@Component` 且实现了 `Filter` 接口**，已经不同于我们上一个案例的方式。
4. **全部代码实现完毕，执行后结果如下：这里我们可以看出，业务代码被执行了两次，这并不符合我们的预期。**
5. **我们本来的设计目标是希望 Filter 的业务执行不会影响到核心业务的执行，所以当抛出异常时，我们还是会调用 `chain.doFilter`。不过往往有时候，我们会忘记及时返回而误入其他的 `chain.doFilter`，最终导致我们的 Filter 执行多次。**

#### 6.2.1 案例解析

1. **在解析之前，我先给你讲下 Filter 背后的机制，即责任链模式。** 以 Tomcat 为例，我们先来看下它的 Filter 实现中最重要的类 **`ApplicationFilterChain`**。**它采用的是责任（职责）链设计模式，在形式上很像一种递归调用。**
2. **但区别在于递归调用是同一个对象把子任务交给同一个方法本身去完成，而职责链则是一个对象把子任务交给其他对象的同名方法去完成。**
   - **其核心在于上下文 `FilterChain` 在不同对象 `Filter` 间的传递与状态的改变**，通过这种链式串联，**我们就可以对同一种对象资源实现不同业务场景的处理，达到业务解耦**。

> [!abstract] 带着两个问题去理解 FilterChain
> ① **`FilterChain` 在何处被创建，又是在何处进行初始化调用，从而激活责任链开始链式调用？**
> ② **`FilterChain` 为什么能够被链式调用，其内在的调用细节是什么？**

##### 6.2.1.1 问题 ①：FilterChain 在何处被创建与激活

接下来我们直接查看负责请求处理的 **`StandardWrapperValve#invoke()`**：
- **通过代码可以看出，Spring 通过 `ApplicationFilterFactory.createFilterChain()` 创建 `FilterChain`，然后调用其 `doFilter()` 执行责任链。而这些步骤的起始点正是 `StandardWrapperValve#invoke()`。**

##### 6.2.1.2 问题 ②：FilterChain 为何能链式调用

- 首先查看 **`ApplicationFilterFactory.createFilterChain()`**：**它创建 `FilterChain`，并将所有 Filter 逐一添加到 `FilterChain` 中。**
- 然后我们继续查看 `ApplicationFilterChain` 类及其 **`addFilter()`**：**在 `ApplicationFilterChain` 里，声明了 3 个变量：**

| 变量 | 类型 | 含义 |
|---|---|---|
| **`filters`** | **`ApplicationFilterConfig` 的数组** | **维护了所有用户定义的过滤器** |
| **`n`** | 过滤器总数计数器 | **`n` 为过滤器总数**，等于 `filters` 数组的长度 |
| **`pos`** | 已执行过滤器个数 | **`pos` 是运行过程中已经执行的过滤器个数** |

- 每个被初始化的 Filter **都会通过 `filterChain.addFilter()`，加入到类型为 `ApplicationFilterConfig` 的类成员数组 `filters` 中**，并**同时更新 `n`**。
- 接下来，我们继续看 FilterChain 的执行细节，即 **`ApplicationFilterChain` 的 `doFilter()`**：**这里逻辑被委派到了当前类的私有方法 `internalDoFilter`**。

> [!info] `internalDoFilter()` 的六条核心知识点（原文归纳）
> ① **`ApplicationFilterChain` 的 `internalDoFilter()` 是过滤器逻辑的核心**；
> ② **`ApplicationFilterChain` 的成员变量 `filters` 维护了所有用户定义的过滤器**；
> ③ **`ApplicationFilterChain` 的类成员变量 `n` 为过滤器总数，变量 `pos` 是运行过程中已经执行的过滤器个数**；
> ④ **`internalDoFilter()` 每被调用一次，`pos` 变量值自增 1**，即从类成员变量 `filters` 中取下一个 Filter；
> ⑤ **`filter.doFilter(request, response, this)` 会调用过滤器实现的 `doFilter()`，注意第三个参数值为 `this`，即为当前 `ApplicationFilterChain` 实例**，这意味着：**用户需要在过滤器中显式调用一次 `javax.servlet.FilterChain#doFilter`，才能完成整个链路**；
> ⑥ **`pos < n` 意味着执行完所有的过滤器，才能通过 `servlet.service(request, response)` 去执行真正的业务。**

- **执行完所有的过滤器后，代码调用了 `servlet.service(request, response)` 方法。** 经历了一个很长的看似循环的调用栈，我们终于从 `internalDoFilter()` 执行到了 Controller 层的 `saveUser()`。

> [!warning] 案例成因
> **`DemoFilter` 代码中的 `doFilter()` 在捕获异常的部分执行了一次，随后在 try 外面又执行了一次，因而当抛出异常的时候，`doFilter()` 明显会被执行两次**，相对应的 **`servlet.service(request, response)` 方法以及对应的 Controller 处理方法也被执行了两次**。

#### 6.2.2 问题修正

1. **其实只需要删掉重复的 `filterChain.doFilter(request, response)` 就可以了**，于是代码就变成了这样：

```java
public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
        throws IOException, ServletException {
    try {
        // 前置逻辑
        chain.doFilter(request, response);     // ← 只调用一次
    } catch (Exception e) {
        // 异常处理，但【不再】调用 chain.doFilter
        throw e;
    } finally {
        // 后置逻辑（耗时统计等）
    }
}
```

> [!tip] 更彻底的防御：`OncePerRequestFilter`
> Spring 提供的 **`OncePerRequestFilter`** 通过 **「请求属性 + 已过滤标记」** 保证 `doFilterInternal()` **在一次请求中只执行一次**，从框架层面杜绝重复执行与重复调用。
> 原文也提到：**无特殊需求（异步特性）时，完全可以直接继承 `OncePerRequestFilter`。**

#### 6.2.3 重点回顾

1. **`@WebFilter` 这种方式构建的 Filter 是无法直接根据过滤器定义类型来自动注入的**，因为**这种 Filter 本身是以内部 Bean 来呈现的，它最终是通过 `FilterRegistrationBean` 来呈现给 Spring 的**。所以我们**可以通过自动注入 `FilterRegistrationBean` 类型来完成装配工作**。
2. **我们在过滤器的执行中，一定要注意避免不要多次调用 `doFilter()`，否则可能会出现业务代码执行多次的问题。** 这个问题出现的根源往往在于「不小心」，但是**要理解这个问题呈现的现象，就必须对过滤器的流程有所了解**。

> [!info] 过滤器执行核心流程（原文归纳的 6 步）
> | 步 | 内容 |
> |---|---|
> | ① | **当一个请求来临时，会执行到 `StandardWrapperValve` 的 `invoke()`，这个方法会创建 `ApplicationFilterChain`，并通过 `ApplicationFilterChain#doFilter()` 触发过滤器执行** |
> | ② | **`ApplicationFilterChain` 的 `doFilter()` 会执行其私有方法 `internalDoFilter`** |
> | ③ | **在 `internalDoFilter` 方法中获取下一个 Filter，并使用 `request`、`response`、`this`（当前 `ApplicationFilterChain` 实例）作为参数来调用 `doFilter()`** |
> | ④ | **在 Filter 类的 `doFilter()` 中，执行 Filter 定义的动作并继续传递，获取第三个参数 `ApplicationFilterChain`，并执行其 `doFilter()`** |
> | ⑤ | **此时会循环执行进入第 2 步、第 3 步、第 4 步，直到第 3 步中所有的 Filter 类都被执行完毕为止** |
> | ⑥ | **所有的 Filter 过滤器都被执行完毕后，会执行 `servlet.service(request, response)` 方法，最终调用对应的 Controller 层方法** |

## 七、Spring Web 过滤器使用常见错误（下）

### 7.1 案例 1：`@WebFilter` 过滤器使用 `@Order` 无效

1. 首先，创建启动程序的代码；实现的 Controller 代码**提供了一个 Restful 接口 `/regStudent`。该接口只有一个参数 `name`，注册成功会返回 `"success"`**。
2. 现在，我们来实现两个新的过滤器：

| Filter | 作用 |
|---|---|
| **`AuthFilter`** | **限制特定 IP 地址段（例如校园网内）的用户方可注册为新用户**（案例中仅 `Sleep 1 秒` 来模拟这个过程） |
| **`TimeCostFilter`** | **计算注册学生的执行耗时，需要包括授权过程** |

**在上述代码中，我们使用了 `@Order`，期望 `TimeCostFilter` 先被执行**，因为 `TimeCostFilter` 设计的初衷是统计这个接口的性能，所以**是需要统计 `AuthFilter` 执行的授权过程的**。

3. **全部代码实现完毕，执行结果如下：从结果来看，执行时间并不包含授权过程，所以这并不符合我们的预期**，毕竟我们是加了 `@Order` 的。**但是如果我们交换 Order 指定的值，你会发现也不见效果。**

> [!question] 核心疑问
> **为什么会如此？难道 `Order` 不能用来排序 `WebFilter` 么？**

#### 7.1.1 案例解析

1. 我们得知：当一个请求来临时，**会执行到 `StandardWrapperValve` 的 `invoke()`**，这个方法会创建 `ApplicationFilterChain`，并通过 `ApplicationFilterChain#doFilter()` 触发过滤器执行，**并最终执行到内部私有方法 `internalDoFilter()`**，我们可以尝试在 `internalDoFilter()` 中寻找一些启示。
2. **从上述代码我们得知：过滤器的执行顺序是由类成员变量 `filters` 决定的**，而 **`filters` 变量则是 `createFilterChain()` 在容器启动时顺序遍历 `StandardContext` 中的成员变量 `FilterMaps` 获得的**。
   - 下面继续查找对 `StandardContext` 成员变量 `FilterMaps` 的写入引用，我们找到了 **`addFilterMapBefore()`**。
   - **到这，我们已经知道过滤器的执行顺序是由 `StandardContext` 类成员变量 `FilterMaps` 的顺序决定**，而 `FilterMaps` 则是一个**包装过的数组**，所以我们只要进一步弄清楚 `FilterMaps` 中各元素的排列顺序即可。
3. 我们继续在 `addFilterMapBefore()` 中加入断点，尝试从调用栈中找到一些线索：
   - **可知，Spring 从 `selfInitialize()` 一直依次调用到 `addFilterMapBefore()`**。
   - 稍微分析下 `selfInitialize()`，我们可以了解到，**这里是通过调用 `getServletContextInitializerBeans()`，获取所有的 `ServletContextInitializer` 类型的 Bean，并调用该 Bean 的 `onStartup()`**，从而一步步以调用栈显示的顺序，最终调用到 `addFilterMapBefore()`。
4. 那么上述的 `selfInitialize()` 又从何处调用过来呢？这里你可以先想想（原文留作思考题）。现在我们继续查看 `selfInitialize()` 的细节。
   - **首先，查看上述代码中的 `getServletContextInitializerBeans()`**，因为**此方法返回的 `ServletContextInitializer` 类型的 Bean 集合顺序决定了 `addFilterMapBefore()` 调用的顺序，从而决定了 `FilterMaps` 内元素的顺序，最终决定了过滤器的执行顺序**。
   - **上述方法的返回值是个 `Collection`，可见 `ServletContextInitializerBeans` 类是一个集合类，它继承了 `AbstractCollection` 抽象类。**
   - 既然 `ServletContextInitializerBeans` 是集合类，那么我们就可以先查看其 **`iterator()`**：**此集合类对外暴露的集合遍历元素为 `sortedList` 成员变量**。
   - 也就是说，上述 `selfInitialize()` 最终遍历的即为 `sortedList` 成员变量。**反过来说，`sortedList` 中的过滤器 Bean 元素顺序，决定了最终过滤器的执行顺序。**
5. 现在我们继续查看 **`ServletContextInitializerBeans` 的构造方法**：
   - **通过第 8 行，可以得知：我们关心的类成员变量 `this.sortedList`，其元素顺序是由类成员变量 `this.initializers` 的 values 通过比较器 `AnnotationAwareOrderComparator` 进行排序的。**
6. 继续查看 `AnnotationAwareOrderComparator` 比较器，忽略比较器调用的细节过程，**其最终是通过两种方式获取比较器需要的 order 值，来决定 `sortedInitializers` 的排列顺序：**

| 方式 | 内容 |
|---|---|
| **①** | **待排序的对象元素自身实现了 `Order` 接口，则直接通过 `getOrder()` 获取 order 值** |
| **②** | **否则执行 `OrderUtils.findOrder()` 获取该对象类 `@Order` 的属性** |

- **这里多解释一句，因为 `this.initializers` 的 values 类型为 `ServletContextInitializer`，其实现了 `Ordered` 接口，所以这里的比较器显然是使用了 `getOrder()` 获取比较器所需的 order 值**，对应的类成员变量即为 `order`。
7. **继续查看 `this.initializers` 中的元素在何处被添加，我们最终得知，`addServletContextInitializerBeans()` 以及 `addAdaptableBeans()` 这两个方法均构建了 `ServletContextInitializer` 子类的实例，并添加到了 `this.initializers` 成员变量中。** 在这里，**我们只研究 `addServletContextInitializerBeans`，毕竟我们使用的添加过滤器方式（使用 `@WebFilter` 标记）最终只会通过这个方法生效**。
   - **在这个方法中，Spring 通过 `getOrderedBeansOfType()` 实例化了所有 `ServletContextInitializer` 的子类。**
   - **根据其不同类型，调用 `addServletContextInitializerBean()`，我们可以看出 `ServletContextInitializer` 的子类包括了 `ServletRegistrationBean`、`FilterRegistrationBean` 以及 `ServletListenerRegistrationBean`，正好对应了 Servlet 的三大要素。**
   - **而这里我们只需要关心对应于 Filter 的 `FilterRegistrationBean`，显然，`FilterRegistrationBean` 是 `ServletContextInitializer` 的子类（实现了 `Ordered` 接口），同样由成员变量 `order` 的值决定其执行的优先级。**
8. **通过上述代码，我们再次看到了 `FilterRegistrationBean`。但问题来了，我们没有定义 `FilterRegistrationBean`，那么这里的 `FilterRegistrationBean` 是在哪里被定义的呢？其 `order` 类成员变量是否有特定的取值逻辑？**
   - 不妨回想下上节课的案例 1，**它是在 `WebFilterHandler` 类的 `doHandle()` 动态构建了 `FilterRegistrationBean` 的 `BeanDefinition`**（即通过 `BeanDefinitionBuilder` 动态构建了 `FilterRegistrationBean` 类型的 `BeanDefinition`）。
   - **然而遗憾的是，此处并没有设置 `order` 的值，更没有根据 `@Order` 指定的值去设置。**
9. **所有被 `@WebFilter` 注解的类，最终都会在此处被包装为 `FilterRegistrationBean` 类的 `BeanDefinition`。** 虽然 `FilterRegistrationBean` 也拥有 `Ordered` 接口，**但此处却并没有填充值**，因为**这里所有的属性都是从 `@WebFilter` 对应的属性获取的，而 `@WebFilter` 本身没有指定可以辅助排序的属性**。

> [!abstract] 顺序的决定链（原文总结）
> ```
> RegistrationBean.order 属性
>   ← ServletContextInitializerBeans.sortedList（由 AnnotationAwareOrderComparator 排序）
>     ← this.initializers（由 addServletContextInitializerBeans / addAdaptableBeans 填充）
>       ← FilterRegistrationBean（由 WebFilterHandler#doHandle 动态构建 BeanDefinition）
>         ← StandardContext.FilterMaps（顺序）
>           ← ApplicationFilterChain.filters（顺序）
>             ← 过滤器实际执行顺序
> ```
> **可见，`RegistrationBean` 中 `order` 属性的值最终可以决定过滤器的执行顺序。但是可惜的是：当使用 `@WebFilter` 时，构建的 `FilterRegistrationBean` 并没有依据 `@Order` 的值去设置 `order` 属性，所以 `@Order` 失效了。**

#### 7.1.2 问题修正

1. **一个常见的做法，即实现自己的 `FilterRegistrationBean` 来配置添加过滤器，不再使用 `@WebFilter`：**

```java
@Bean
public FilterRegistrationBean<AuthFilter> authFilterRegistration() {
    FilterRegistrationBean<AuthFilter> bean = new FilterRegistrationBean<>(new AuthFilter());
    bean.setOrder(2);                    // ← 手工设置 order
    return bean;
}

@Bean
public FilterRegistrationBean<TimeCostFilter> timeCostFilterRegistration() {
    FilterRegistrationBean<TimeCostFilter> bean = new FilterRegistrationBean<>(new TimeCostFilter());
    bean.setOrder(1);                    // ← 数字越小越先执行
    return bean;
}
```

- **我们直接手工实例化了 `FilterRegistrationBean` 实例，而且设置了其 `setOrder()`。**
- **同时不要忘记去掉 `AuthFilter` 和 `TimeCostFilter` 类中的 `@WebFilter`，这样问题就得以解决了。**

### 7.2 案例 2：过滤器被多次执行

1. 我们继续沿用上面的案例代码，要解决排序问题，可能有人就想了**是不是有其他的解决方案呢？比如我们能否在两个过滤器中增加 `@Component`，从而让 `@Order` 生效呢？**
2. 最终执行结果如下。
3. **更改 `AuthFilter` 类中的 Order 值为 0，继续测试，得到结果如下：显然，通过 Order 的值，我们已经可以随意调整 Filter 的执行顺序，但是我们会惊奇地发现，过滤器本身被执行了 2 次，这明显不符合我们的预期！**

#### 7.2.1 案例解析

1. **从案例 1 中我们已经得知被 `@WebFilter` 的过滤器，会在 `WebServletHandler` 类中被重新包装为 `FilterRegistrationBean` 类的 `BeanDefinition`，而并非是 `Filter` 类型。**
2. **而当我们在自定义过滤器中增加 `@Component` 时，我们可以大胆猜测下：理论上 Spring 会根据当前类再次包装一个新的过滤器，因而 `doFilter()`（原文写作 `doFIlter()`）被执行两次。因此看似奇怪的测试结果，也在情理之中了。**
3. **当过滤器同时被 `@WebFilter` 和 `@Component` 修饰时，会导致两个 `FilterRegistrationBean` 实例的产生。** `addServletContextInitializerBeans()` 和 `addAdaptableBeans()` 最终都会创建 `FilterRegistrationBean` 的实例，但不同的是：

| 注解 | 走的方法 | 过程 |
|---|---|---|
| **`@WebFilter`** | **`addServletContextInitializerBeans()`** | **实例化并注册所有动态生成的 `FilterRegistrationBean` 类型的过滤器** |
| **`@Component`** | **`addAdaptableBeans()`** | **实例化所有实现 `Filter` 接口的类，然后再逐一包装为 `FilterRegistrationBean` 类型的过滤器** |

#### 7.2.2 问题修正

1. **解决这个问题提及的顺序问题，自然可以继续参考案例 1 的问题修正部分。**
2. **另外我们也可以去掉 `@WebFilter` 保留 `@Component` 的方式进行修改**（修改后的 Filter 示例原文代码块丢失）：

```java
@Component          // 只保留 @Component
@Order(1)
public class TimeCostFilter implements Filter { ... }
```

> [!warning] 铁律：`@WebFilter` 与 `@Component` 二选一，绝不能同时用
> 同时标注 → **两条注册路径各生成一个 `FilterRegistrationBean`** → **同一个 Filter 被执行两次**（耗时统计翻倍、鉴权逻辑跑两遍）。
> 选型建议：
> | 需求 | 选择 |
> |---|---|
> | 需要注入 Spring Bean / 需要 `@Order` 排序 | **`@Component` + `@Order`** |
> | 需要精确控制 urlPatterns / dispatcherTypes / 手工 setOrder | **`@Bean` 返回 `FilterRegistrationBean`** |
> | 纯 Servlet 规范、无任何 Spring 依赖、不需要排序 | `@WebFilter` + `@ServletComponentScan` |

#### 7.2.3 重点回顾

> [!info] `@WebFilter` 与 `@Component` 的异同（原文归纳）
> **相同点**
> 1. **它们最终都被包装并实例化成为了 `FilterRegistrationBean`**；
> 2. **它们最终都是在 `ServletContextInitializerBeans` 的构造器中开始被实例化。**
>
> **不同点**
> 1. **被 `@WebFilter` 修饰的过滤器会被提前在 `BeanFactoryPostProcessors` 扩展点包装成 `FilterRegistrationBean` 类型的 `BeanDefinition`**，然后在 **`ServletContextInitializerBeans.addServletContextInitializerBeans()`** 进行实例化；
>    **而使用 `@Component` 修饰的过滤器类，是在 `ServletContextInitializerBeans.addAdaptableBeans()` 中被实例化成 `Filter` 类型后，再包装为 `RegistrationBean` 类型。**
> 2. **`@WebFilter` 修饰的过滤器不会注入 `Order` 属性，但被 `@Component` 修饰的过滤器会在 `ServletContextInitializerBeans.addAdaptableBeans()` 中注入 `Order` 属性。**

## 八、Spring Security 常见错误

### 8.1 案例 1：遗忘 `PasswordEncoder`

1. **当我们第一次尝试使用 Spring Security 时，我们经常会忘记定义一个 `PasswordEncoder`。因为这在 Spring Security 旧版本中是允许的。而一旦使用了新版本，则必须要提供一个 `PasswordEncoder`。**
2. 这里我们可以先写一个反例来感受下：**首先我们在 Spring Boot 项目中直接开启 Spring Security**（加入依赖后，Spring Security 就已经生效了）。**然后我们配置下安全策略**。**这里，我们故意「注释」掉 `PasswordEncoder` 类型 Bean 的定义。**
3. 然后我们定义一个 `SpringApplication` 启动程序来启动服务，**我们会发现启动成功了**。
4. **但是当我们发送一个请求时（例如 `http://localhost:8080/admin`），就会报错：**

```
java.lang.IllegalArgumentException: There is no PasswordEncoder mapped for the id "null"
```

#### 8.1.1 案例解析

1. **假设我们没有这样的一个东西（`PasswordEncoder`），那么当用户输入登录密码之后，我们如何判断密码和内存或数据库中存储的密码是否一致呢？**
   - **假设就是简单比较下是否相等，那么必然要求存储起来的密码是非加密的，这样其实就存在密码泄露的风险了。**
   - **反过来思考，为了安全，我们一般都会将密码加密存储起来。那么当用户输入密码时，我们就不是简单的字符串比较了。我们需要根据存储密码的加密算法来比较用户输入的密码和存储的密码是否一致。所以我们需要一个 `PasswordEncoder` 来满足这个需求。这就是为什么我们需要自定义一个 `PasswordEncoder` 的原因。**
2. 再看下它的两个关键方法 **`encode()`** 和 **`matches()`**，相信你就能理解它们的作用了。
3. **思考下，假设我们默认提供一个出来并集成到 Spring Security 里面去，那么很可能隐藏错误，所以还是强制要求起来比较合适。**

> [!note] 设计哲学
> Spring Security **故意不提供默认 `PasswordEncoder`**：一旦默认了弱实现，开发者就不会意识到密码是明文/弱哈希存储的。**强制显式声明 = 强制安全决策**。

4. **我们再从源码上看下 "no PasswordEncoder" 异常是如何被抛出的？**
   - **当我们不指定 `PasswordEncoder` 去启动我们的案例程序时，我们实际指定了一个默认的 `PasswordEncoder`**，这点我们可以从构造器 **`DaoAuthenticationProvider`** 看出来。
   - 我们可以看下 **`PasswordEncoderFactories.createDelegatingPasswordEncoder()`** 的实现：**其实它是多个内置的 `PasswordEncoder` 集成在了一起（即 `DelegatingPasswordEncoder`）。**
5. **当我们校验用户时，我们会通过下面的代码来匹配，参考 `DelegatingPasswordEncoder#matches`：**
   - **可以看出，假设我们的 `prefixEncodedPassword` 中含有 id，则根据 id 到 `DelegatingPasswordEncoder` 的 `idToPasswordEncoder` 找出合适的 Encoder；**
   - **假设没有 id，则使用默认的 `UnmappedIdPasswordEncoder`。**
   - 我们来看下它的实现：**从上述代码可以看出，`no PasswordEncoder for the id "null"` 异常就是这样被 `UnmappedIdPasswordEncoder` 抛出的。**
6. **那么这个可能含有 id 的 `prefixEncodedPassword` 是什么？**
   - **其实它就是存储的密码**，在我们的案例中由代码行中的 **`password()`** 指定。
   - **这里我们不妨测试下，修改下上述代码行，给密码指定一个加密方式，看看之前的异常还存在与否**：
   - **此时，以调试方式运行程序，你会发现，这个时候已经有了 id，且取出了合适的 `PasswordEncoder`。**
7. **问题的根源还是在于我们需要一个 `PasswordEncoder`，而当前案例没有给我们指定出来。**

#### 8.1.2 问题修正

1. **如何解决这个问题，无非就是自定义一个 `PasswordEncoder`：**

```java
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();     // 推荐
}
```

2. **相信你也想到了另外一种解决问题的方式，就是在存储的密码上做文章。** 具体到我们案例，可以采用下面的修正方式：

```java
// 存储密码时带上算法前缀
.withUser("admin").password("{noop}password123").roles("ADMIN")
```

- **然后定位到这个方式，实际上就等于指定 `PasswordEncoder` 为 `NoOpPasswordEncoder` 了。**
- **不过，这种修正方式比较麻烦，毕竟每个密码都加个前缀也不合适。所以综合比较来看，还是第一种修正方式更普适。**
- **当然如果你的需求是不同的用户有不同的加密，或许这种方式也是不错的。**

> [!warning] 前缀语法速查
> `DelegatingPasswordEncoder` 支持的密码前缀形如 **`{id}encodedPassword`**：`{bcrypt}`、`{noop}`、`{pbkdf2}`、`{scrypt}`、`{sha256}`、`{MD5}` 等。
> **`{noop}` 表示明文不加密——仅限测试，生产禁用。**
> 这也是「老系统有多种哈希算法共存」时**平滑迁移**的标准方案。

### 8.2 案例 2：`ROLE_` 前缀与角色

1. **Spring Security 中关于权限角色的案例，`ROLE_` 前缀加还是不加？** 我先提供一个接口，这个接口需要管理的操作权限。
2. 然后我们使用 **Spring Security 默认的内置授权**来创建一个授权配置类。通过上述代码，我们添加了 **3 个用户**：

| 用户 | 角色 | 添加方式 |
|---|---|---|
| **`fujian`** | `USER` | 方式 A |
| **`admin1`** | `ADMIN` | 方式 A（`roles(...)`） |
| **`admin2`** | `ADMIN` | 方式 B（`authorities(...)` / `UserDetails`） |

3. **然后我们从浏览器访问我们的接口 `http://localhost:8080/admin`，使用上述 3 个用户登录，你会发现用户 `admin1` 可以登录，而 `admin2` 设置了同样的角色却不可以登录**，并且提示错误。

#### 8.2.1 案例解析

1. **对比 `admin1` 和 `admin2` 用户的添加，你会发现，这仅仅是两种添加内置用户的风格而已。但是为什么前者可以正常工作，后者却不可以？本质就在于 Role 的设置风格。**
2. **我们先来查看下 `admin1` 的添加最后对 Role 的处理（参考 `User.UserBuilder#roles`）：**
   - **可以看出，当 `admin1` 添加 `ADMIN` 角色时，实际添加进去的是 `ROLE_ADMIN`。**
3. **但是我们再来看下 `admin2` 的角色设置，最终设置的方法其实就是 `User#withUserDetails`：**
   - **所以，`admin2` 的添加，最终设置进的 Role 就是 `ADMIN`（没有前缀）。**
4. **此时我们可以得出一个结论：通过上述两种方式设置的相同 Role（即 `ADMIN`），最后存储的 Role 却不相同，分别为 `ROLE_ADMIN` 和 `ADMIN`。**

**那么为什么只有 `ROLE_ADMIN` 这种用户才能通过授权呢？**

- 这里我们不妨通过调试视图看下授权的调用栈。**对于案例的代码，最终是通过 `UsernamePasswordAuthenticationFilter` 来完成授权的。**
- **而且从调用栈信息可以大致看出，授权的关键其实就是查找用户，然后校验权限。** 查找用户的方法可参考 **`InMemoryUserDetailsManager#loadUserByUsername`**，即**根据用户名查找已添加的用户**。
- **完成账号是否过期、是否锁定等检查后，我们会把这个用户转化为下面的 Token（即 `UsernamePasswordAuthenticationToken`）供后续使用。**
- **最终在判断角色时，我们会通过 `UsernamePasswordAuthenticationToken` 的父类方法 `AbstractAuthenticationToken#getAuthorities` 来取到上述截图中的 `ADMIN`。**
- **而判断是否具备某个角色时，使用的关键方法是 `SecurityExpressionRoot#hasAnyAuthorityName`：**
  - **在上述代码中，`prefix` 是 `ROLE_`（默认值，即 `SecurityExpressionRoot#defaultRolePrefix`）**；
  - **`Roles` 是待匹配的角色 `ROLE_ADMIN`**；
  - **产生的 `defaultedRole` 是 `ROLE_ADMIN`**；
  - **而我们的 role-set 是从 `UsernamePasswordAuthenticationToken` 中获取到 `ADMIN`**，所以**最终判断的结果是 `false`**。
- **最终这个结果反映给上层来决定是否通过授权，可参考 `WebExpressionVoter#vote`：**
  - **很明显，当是否含有某个角色（表达式 `hasRole('ROLE_ADMIN')`）的判断结果为 `false` 时，返回的结果是 `ACCESS_DENIED`。**

> [!warning] 一图胜千言
> ```
> hasRole("ADMIN")  →  prefix "ROLE_" + "ADMIN"  =  "ROLE_ADMIN"
>                      与 token 中的 authority 比对：
>   admin1: authorities = [ROLE_ADMIN]   → ✅ 通过
>   admin2: authorities = [ADMIN]        → ❌ ACCESS_DENIED
> ```
> 而 **`hasAuthority("ADMIN")`** 则**不加前缀**，`admin2` 反而能通过——这就是 `hasRole` 与 `hasAuthority` 的唯一区别。

#### 8.2.2 问题修正

1. **`ROLE_` 前缀在 Spring Security 中非常重要。而要解决这个问题，也非常简单，我们直接在添加 `admin2` 时，给角色添加上 `ROLE_` 前缀即可：**

```java
// 修正：authorities 里写上完整前缀
User.withUsername("admin2").password("{noop}123").authorities("ROLE_ADMIN").build();
```

#### 8.2.3 重点回顾

1. **`PasswordEncoder`**
   - **在新版本的 Spring Security 中，你一定不要忘记指定一个 `PasswordEncoder`**，因为**出于安全考虑，我们肯定是要对密码加密的**。
   - **至于如何指定，其实有多种方式。常见的方式是自定义一个 `PasswordEncoder` 类型的 Bean。**
   - **还有一种不常见的方式是通过存储密码时加上加密方法的前缀来指定**，例如**密码原来是 `password123`，指定前缀后可能是 `{MD5}password123`**。我们可以根据需求来采取不同的解决方案。
2. **`Role`**
   - **在使用角色相关的授权功能时，你一定要注意这个角色是不是加了前缀 `ROLE_`。**
   - **虽然 Spring 在很多角色的设置上，已经尽量尝试加了前缀，但是仍然有许多接口是可以随意设置角色的。**
   - **所以有时候你没意识到这个问题去随意设置的话，在授权检验时就会出现角色控制不能生效的情况。**
   - **从另外一个角度看，当你的角色设置失败时，你一定要关注下是不是忘记加前缀了。**

## 九、Spring Exception 常见错误

### 9.1 案例 1：小心过滤器异常

1. 沿用之前在事务处理中用到的学生注册的案例。**为了保证安全，这里需要给请求加一个保护，通过验证 Token 的方式来验证请求的合法性。这个 Token 需要在每次发送请求的时候带在请求的 header 中，header 的 key 是 `Token`。**
2. **为了校验这个 Token，我们引入了一个 Filter 来处理这个校验工作**，这里我使用了一个最简单的 Token：`111111`。
   - **当 Token 校验失败时，就会抛出一个自定义的 `NotAllowException`，交由 Spring 处理。**
   - **`NotAllowException` 就是一个简单的 `RuntimeException` 的子类。**
   - **同时，新增了一个 `RestControllerAdvice` 来处理这个异常，处理方式也很简单，就是返回一个 403 的 `resultCode`。**
3. **为了验证一下失败的情况，我们模拟了一个请求，在 HTTP 请求头里加上一个 Token，值为 `111`，这样就会引发错误了**，我们可以看看会不会被 `NotAllowExceptionHandler` 处理掉。**然而，在控制台上，我们只看到了下面这样的输出，这其实就说明了 `NotAllowExceptionHandler` 并没有生效。**

> [!warning] 原文编号笔误
> 本案例出现了**两个「2、」**（「为了校验这个 Token…」与「为了验证一下失败的情况…」），按原文保留。

#### 9.1.1 案例解析

1. **当所有的过滤器被执行完毕以后，Spring 才会进入 Servlet 相关的处理**，而 **`DispatcherServlet` 才是整个 Servlet 处理的核心**。正是在这里，**Spring 处理了请求和处理器之间的对应关系，以及这个案例我们所关注的问题——统一异常处理**。
2. **我们已经了解到过滤器内异常无法被统一处理的大致原因，就是因为异常处理发生在 `DispatcherServlet` 中的 `doDispatch()`，而此时，过滤器已经全部执行完毕了。**

> [!abstract] 关键结论
> **`@RestControllerAdvice` / `@ControllerAdvice` 只能捕获 `DispatcherServlet#doDispatch()` 之内的异常。**
> 过滤器（Filter）**在 `DispatcherServlet` 之前**执行，因此**过滤器里抛出的异常，全局异常处理器收不到**。
> | 位置 | 能否被 `@ControllerAdvice` 捕获 |
> |---|---|
> | Controller / Service（doDispatch 之内） | ✅ |
> | Interceptor（`HandlerInterceptor`） | ✅（在 doDispatch 内） |
> | **Filter（doDispatch 之前）** | ❌ |
> | **容器级错误（如 404 未匹配）** | ❌（见 9.2） |

3. 下面我们将深入分析 Spring Web 对异常统一处理的逻辑，深刻理解其内部原理。

##### 9.1.1.1 ControllerAdvice 如何被加载并对外暴露

- **在 Spring Web 的核心配置类 `WebMvcConfigurationSupport` 中，被 `@Bean` 修饰的 `handlerExceptionResolver()`，会调用 `addDefaultHandlerExceptionResolvers()` 来添加默认的异常解析器。**
- 最终按照调用栈，**Spring 实例化了 `ExceptionHandlerExceptionResolver` 类**。
- **从源码中我们可以看出，`ExceptionHandlerExceptionResolver` 类实现了 `InitializingBean` 接口，并覆写了 `afterPropertiesSet()`。**
- **并在 `initExceptionHandlerAdviceCache()` 中完成了所有 `ControllerAdvice` 中的 `ExceptionHandler` 的初始化。** 其具体操作，**就是查找所有 `@ControllerAdvice` 注解的 Bean，把它们放到成员变量 `exceptionHandlerAdviceCache` 中。**

> [!note] 小结（原文）
> **`WebMvcConfigurationSupport` 中的 `handlerExceptionResolver()` 实例化并注册了一个 `ExceptionHandlerExceptionResolver` 的实例，而所有被 `@ControllerAdvice` 注解修饰的异常处理器，都会在 `ExceptionHandlerExceptionResolver` 实例化的时候自动扫描并装载在其类成员变量 `exceptionHandlerAdviceCache` 中。**

##### 9.1.1.2 ControllerAdvice 如何被消费并处理异常

- **当第一次请求发生时，`DispatcherServlet` 中的 `initHandlerExceptionResolvers()` 将获取所有注册到 Spring 的 `HandlerExceptionResolver` 类型的实例**，而 **`ExceptionHandlerExceptionResolver` 恰好实现了 `HandlerExceptionResolver` 接口**，这些实例则会被写入到类成员变量 **`handlerExceptionResolvers`** 中。
- 接着我们再来了解下 ControllerAdvice 是如何被 Spring 消费并处理异常的。下文贴出的是核心类 `DispatcherServlet` 中的核心方法 **`doDispatch()`** 的部分代码：
  - **Spring 在执行用户请求时，当在「查找」和「执行」请求对应的 handler 过程中发生异常，就会把异常赋值给 `dispatchException`，再交给 `processDispatchResult()` 进行处理。**
  - **进一步处理后，即当 `Exception` 不为 `null` 时，继续交给 `processHandlerException` 处理。**
  - **然后，`processHandlerException` 会从类成员变量 `handlerExceptionResolvers` 中获取有效的异常解析器，对异常进行解析。**
  - **显然，这里的 `handlerExceptionResolvers` 一定包含我们声明的 `NotAllowExceptionHandler#NotAllowException` 的异常处理器的 `ExceptionHandlerExceptionResolver` 包装类。**

#### 9.1.2 问题修正

1. **为了利用 Spring MVC 的异常处理机制，我们需要对 Filter 做一些改造。手动捕获异常，并将异常交给 `HandlerExceptionResolver` 进行解析处理。**
2. **我们可以这样修改 `PermissionFilter`，注入 `HandlerExceptionResolver`：**

```java
@Component
public class PermissionFilter implements Filter {
    @Autowired
    @Qualifier("handlerExceptionResolver")
    private HandlerExceptionResolver resolver;      // ← 注意必须是这个名字的 Bean

    @Override
    public void doFilter(ServletRequest req, ServletResponse resp, FilterChain chain) {
        try {
            // Token 校验，失败抛 NotAllowException
            chain.doFilter(req, resp);
        } catch (Exception e) {
            resolver.resolveException((HttpServletRequest) req, (HttpServletResponse) resp, null, e);
        }
    }
}
```

3. **然后，在 `doFilter` 里捕获异常并交给 `HandlerExceptionResolver` 处理。当我们尝试用错误的 Token 请求，控制台得到了预期信息。**

> [!warning] 注入 `HandlerExceptionResolver` 的两个坑
> ① **必须用 `@Qualifier("handlerExceptionResolver")`**——容器里可能有多个 `HandlerExceptionResolver` 实现（如 `DefaultHandlerExceptionResolver`），不限定名字会注入错对象（甚至注入一个 Composite）。
> ② **处理完异常后不要再 `chain.doFilter()`**，否则会绕回 6.2 的「重复执行」问题。
> 另：Filter 里的异常**不会走 `@ResponseStatus` 的 HTTP 状态码转换**，需要在 `resolveException` 后手工设置 `response.setStatus(...)`（如果需要）。

### 9.2 案例 2：特殊的 404 异常

1. 继续沿用学生注册的案例，**为了防止一些异常的访问，我们需要记录所有 404 状态的访问记录，并返回一个我们的自定义结果。**
2. **一般使用 RESTful 接口时我们会统一返回 JSON 数据**，返回值格式统一。
3. **但是 Spring 对 404 异常是进行了默认资源映射的，并不会返回我们想要的结果，也不会对这种错误做记录。**
4. **于是我们添加了一个 `ExceptionHandlerController`，它被声明成 `@RestControllerAdvice` 来全局捕获 Spring MVC 中抛出的异常。`ExceptionHandler` 的作用正是用来捕获指定的异常。**
5. **我们尝试发送一个错误的 URL 请求到之前实现过的 `/regStudent` 接口，并把请求地址换成 `/regStudent1`，得到了以下结果：**
   - **很显然，这个结果不是我们想要的，看起来应该是 Spring 默认的返回结果。**

#### 9.2.1 案例解析

1. **我们可以从异常处理的核心处理代码开始分析，`DispatcherServlet` 中的 `doDispatch()` 核心代码如下：**
   - **首先调用 `getHandler()` 获取当前请求的处理器，如果获取不到，则调用 `noHandlerFound()`。**
   - **`noHandlerFound()` 的逻辑非常简单，如果 `throwExceptionIfNoHandlerFound` 属性为 `true`，则直接抛出 `NoHandlerFoundException` 异常，反之则会进一步获取到对应的请求处理器执行，并将执行结果返回给客户端。**
2. **我们只需要将 `throwExceptionIfNoHandlerFound` 默认设置为 `true` 即可**，这样就会抛出 `NoHandlerFoundException` 异常，**从而被 `doDispatch()` 内的 catch 俘获**。进而就像案例 1 介绍的一样，**最终能够执行我们自定义的异常处理器 `MyExceptionHandler`。**
3. **于是，我们开始尝试，因为 `throwExceptionIfNoHandlerFound` 对应的 Spring 配置项为 `throw-exception-if-no-handler-found`，我们将其加入到 `application.properties` 配置文件中，设置其值为 `true`。设置完毕后，重启服务并再次尝试，你会发现结果没有任何变化，这个问题也没有被解决。**

> [!question] 为什么配了还是不行？（第二个坑）
> **在 Spring Web 的 `WebMvcAutoConfiguration` 类中，其默认添加的两个 `ResourceHandler`**，**一个是用来处理请求路径 `/webjars/**`，而另一个是 `/**`。**
> - **即便当前请求没有定义任何对应的请求处理器，`getHandler()` 也一定会获取到一个 Handler 来处理当前请求**，因为**第二个匹配 `/**` 路径的 `ResourceHandler` 决定了任何请求路径都会被其处理**。
> - **`mappedHandler == null` 判断条件永远不会成立**，显然就**不可能走到 `noHandlerFound()`**，那么**就不会抛出 `NoHandlerFoundException` 异常，也无法被后续的异常处理器进一步处理**。

4. **首先我们来了解下 `ControllerAdvice` 是如何被 Spring 加载并对外暴露的。**（此处原文复用了一段加载说明，见 9.1.1.1。）
   - **同样是在 `WebMvcConfigurationSupport` 类中，被 `@Bean` 修饰的 `resourceHandlerMapping()`，它新建了 `ResourceHandlerRegistry` 类实例，并通过 `addResourceHandlers()` 将 `ResourceHandler` 注册到 `ResourceHandlerRegistry` 类实例中。**
   - **最终通过 `ResourceHandlerRegistry` 类实例中的 `getHandlerMapping()` 返回了 `SimpleUrlHandlerMapping` 实例，它装载了所有 `ResourceHandler` 的集合并注册到了 Spring 容器中。**
   - **当前方法中的 `addResourceHandlers()` 最终执行到了 `WebMvcAutoConfiguration` 类中的 `addResourceHandlers()`**，通过这个方法，我们可以知道当前有哪些 `ResourceHandler` 的集合被注册到了 Spring 容器中：
     - **从而验证我们一开始得出的结论，此处添加了两个 `ResourceHandler`，一个是用来处理请求路径 `/webjars/**`，而另一个是 `/**`。**
   - **这里你可以注意一下方法最开始的判断语句，如果 `this.resourceProperties.isAddMappings()` 为 `false`，那么会直接返回，后续的两个 `ResourceHandler` 也不会被添加。**
   - **至此，有两个 `ResourceHandler` 被实例化且注册到了 Spring 容器中**（原文写作 `Spirng`，属笔误）。
5. **同样，当第一次请求发生时，`DispatcherServlet` 中的 `initHandlerMappings()` 将会获取所有注册到 Spring 的 `HandlerMapping` 类型的实例**，而 **`SimpleUrlHandlerMapping` 恰好实现了 `HandlerMapping` 接口**，这些实例则会被写入到类成员变量 **`handlerMappings`** 中。
6. **接着我们再来了解下被包装为 `handlerMappings` 的 `ResourceHandler` 是如何被 Spring 消费并处理的。**
   - 我们来回顾一下 `DispatcherServlet` 中的 `doDispatch()` 核心代码：**这里的 `getHandler()` 将会遍历成员变量 `handlerMappings`。**
   - **因为此处有一个 `SimpleUrlHandlerMapping`，它会拦截所有路径的请求。**
   - **所以最终在 `doDispatch()` 的 `getHandler()` 将会获取到此 handler，从而 `mappedHandler == null` 条件不能得到满足，因而无法走到 `noHandlerFound()`，不会抛出 `NoHandlerFoundException` 异常，进而无法被后续的异常处理器进一步处理。**

> [!warning] 原文编号笔误
> 本节「案例解析」出现了**两个「4、」**（资源处理器注册 与 ControllerAdvice 加载说明），按原文保留。

#### 9.2.2 问题修正

1. **`WebMvcAutoConfiguration` 类中 `addResourceHandlers()` 的前两行代码：如果 `this.resourceProperties.isAddMappings()` 为 `false`，那么此处直接返回，后续的两个 `ResourceHandler` 也不会被添加。**
2. 其调用 `ResourceProperties` 中的 `isAddMappings()` 的代码（原文代码块丢失）。
3. **到这，答案也就呼之欲出了，增加两个配置文件如下：**

```properties
# ① 让找不到 handler 时抛出异常，而不是静默返回 404 默认页
spring.mvc.throw-exception-if-no-handler-found=true
# ② 关闭默认的静态资源映射（否则 /** 的 ResourceHandler 会兜住所有请求）
spring.resources.add-mappings=false
```

4. **修改 `MyExceptionHandler` 的 `@ExceptionHandler` 为 `NoHandlerFoundException` 即可：**

```java
@RestControllerAdvice
public class MyExceptionHandler {
    @ExceptionHandler(NoHandlerFoundException.class)
    public Result handle404(NoHandlerFoundException e) { /* 记录 + 返回自定义 JSON */ }
}
```

> [!warning] `add-mappings=false` 的副作用（必须知道）
> 关掉静态资源映射后，**`/webjars/**` 和 `/**` 都不再自动映射**，即：
> - 你的 `static/`、`public/`、`resources/` 下的**静态文件全部访问不到**；
> - 若还要提供静态资源，必须**自己实现 `WebMvcConfigurer#addResourceHandlers` 精确注册路径**（不要再用 `/**`）。
> 另一个**更小代价**的方案：不动 `add-mappings`，改用 **`/error` 路径的 `ErrorController`** 统一处理——但那样拿不到 `NoHandlerFoundException`，粒度更粗。

#### 9.2.3 重点回顾

1. **`DispatcherServlet` 类中的 `doDispatch()` 是整个 Servlet 处理的核心**，它**不仅实现了请求的分发，也提供了异常统一处理等等一系列功能**。
2. **`WebMvcConfigurationSupport` 是 Spring Web 中非常核心的一个配置类**，无论是**异常处理器的包装注册（`HandlerExceptionResolver`）**，还是**资源处理器的包装注册（`SimpleUrlHandlerMapping`）**，**都是依靠这个类来完成的**。

## 复习检查清单

> [!tip] 使用方式
> 遮住答案自问自答；答不上来回到对应小节编号。带 ⭐ 的是面试/实战高频。

### HTTP 请求处理流程（一）
1. 一个 HTTP 接口包含哪三个关键「元素」？自己实现的话需要哪三个组件？⭐
2. Spring 自己提供通信层吗？它依赖什么？如何把 Tomcat 换成 Jetty？
3. 为什么默认用的是 Tomcat？（提示：`@ConditionalOnClass` 条件装配）
4. Tomcat 的 NIO 接收在哪个类的方法里？事件最终被丢到哪儿？
5. **`DispatcherServlet` 的定位一句话**？它由哪个 Servlet 核心方法触发、最终执行到哪个方法？⭐
6. 分发的两个关键步骤分别是什么？映射 Map 实际是哪个类？
7. `RequestMappingHandlerMapping` 是在哪个回调里构建的？`isHandler()` 的判断条件是什么？⭐
8. 请求最终是怎么被执行的（反射）？

### URL 解析（二）
9. `/hi1/{name}` 能否匹配 `/hi1/xiao/ming`？为什么？报什么错、是「谁」找不到？⭐
10. `/hi1/xiaoming/` 为什么能命中且返回 `xiaoming`？是哪个参数在兜底？默认值？
11. URL 匹配的三个步骤是什么？`urlLookup` 里有没有 `{name}` 这种模板？
12. 用 `/hi1/**` + `split` 修有什么漏洞？更合适的修法是什么？
13. **关闭 `parameters` 和 `debug` 后为什么 `@RequestParam String name` 会 500**？⭐
14. `-parameters` 与 `-g`（debug）分别往 class 里写什么表？
15. 为什么 IDE 里能跑、产线挂？正确修法？
16. `@RequestParam`/`@PathVariable` 与 `@QueryParam`/`@PathParam` 的区别（归属 + 是否需要导包）？
17. 缺参数为什么会 400 而不是 `null`？判定「必须」的**两个条件**是什么？⭐
18. `MethodParameter#isOptional` 判定「可选」的两类情况？
19. 缺参且判为必选时最终走哪个方法？若参数类型是 `boolean` 会怎样？其他基本类型呢？
20. 修可选参数的四种写法？

### Header 解析（三）
21. **为什么用 `Map` 接 Header 会丢值**？Tomcat 的哪个方法决定了「只返回第一个」？⭐
22. 两个 Header Resolver 的分工（按参数类型如何选）？
23. 多值 Header 的两种表达形式？
24. 正确接法有哪两种？为什么推荐 `HttpHeaders`？
25. 直接 `@RequestHeader("X")` 取是否忽略大小写？底层哪个类？
26. **从接收的 `Map` 中取为什么不忽略大小写**？`HttpHeaders` 为什么又能忽略？（`LinkedCaseInsensitiveMap`）⭐
27. 四种接 Header 方式的「多值 + 大小写」能力矩阵？
28. 为什么在 Controller 里设置 `Content-Type` 不生效？Tomcat 的哪个方法做了特殊处理？⭐
29. 最终 `Content-Type` 由什么决定？`MediaType` 协商的三步？
30. 为什么 `TEXT_PLAIN` 优先于 JSON？（转换器有优先顺序）
31. 修 `Content-Type` 的两种方式分别改的是哪两个方法（`getAcceptableMediaTypes` / `getProducibleMediaTypes`）？

### Body 转化（四）
32. `No converter found for return value of type` 的成因？为什么 Boot 项目很少遇到？⭐
33. 消息转换器注册的决策条件是什么（`jackson2Present`/`gsonPresent`）？在哪个 Parser 里？
34. **为什么「加了个依赖，返回值就变了」**？Jackson 与 Gson 谁优先？
35. Gson 与 Jackson 对 null 的默认行为差异？两种修法（注解 / 全局）？⭐
36. `Required request body is missing` 抛在哪？Body 为 null 的两个原因？
37. `EmptyBodyCheckingHttpInputMessage` 如何既判断空又不破坏流？（`PushbackInputStream.unread`）⭐
38. 为什么在 Filter 里读 Body 会导致后续报错？正确扩展点是什么（`RequestBodyAdviceAdapter`）？
39. `afterBodyRead` 的时机意味着什么？它对非 `@RequestBody` 场景有效吗？

### 参数校验（五）
40. `@RequestBody` 对象校验生效的**两个条件**？⭐
41. 为什么 `@Validated` 和 `@Valid`（以及任何 `Valid` 开头注解）都能开启校验？
42. 自定义 `Valid` 前缀注解为什么必须显式 `@Retention(RUNTIME)`？默认是什么、会怎样？⭐
43. **嵌套对象校验为什么失效**？决定级联的字段属性叫什么、由哪行代码判定？⭐
44. 为什么**不能用 `@Validated` 修饰 Field**？`@Valid` 与 `@Validated` 的位置/能力对比？
45. `@Size(min=1)` 为什么管不住 `null`？底层 Validator 方法？⭐
46. `@NotNull` / `@NotEmpty` / `@NotBlank` 三者的边界表？

### 过滤器（六、七）
47. **为什么 `@WebFilter` 的 Filter 无法被自动注入**？它最终是什么 Bean？真正的 Bean 是什么？⭐
48. `@WebFilter` 生效的两个条件？处理它的 PostProcessor 与 Handler 分别叫什么？
49. `FilterRegistrationBean` 的 BeanDefinition 是谁、在哪个方法里动态构建的？
50. `TimeCostFilter` 何时被实例化、以什么身份（`InnerBean`）？
51. 要注入它，类型与名称分别要怎么写？
52. Filter 链的两个核心问题（何处创建 / 为何能链式调用）？
53. `ApplicationFilterChain` 的 3 个成员变量 `filters` / `n` / `pos` 各自含义？⭐
54. `internalDoFilter()` 的六条要点？第三个参数 `this` 的含义？
55. **为什么 `doFilter()` 写两次会导致业务执行两次**？修法？`OncePerRequestFilter` 的作用？⭐
56. 过滤器执行顺序的决定链（从 `RegistrationBean.order` 到 `ApplicationFilterChain.filters`）？⭐
57. **为什么 `@WebFilter` 上的 `@Order` 无效**？哪个环节没设置 order？⭐
58. `@Order` 生效的正确做法（手工 `FilterRegistrationBean` + `setOrder`）？
59. **`@WebFilter` + `@Component` 同时用会怎样**？两条注册路径分别是什么？⭐
60. `addServletContextInitializerBeans()` 与 `addAdaptableBeans()` 的差异？
61. `@WebFilter` 与 `@Component` 的相同点与不同点（各 2 条）？
62. 过滤器选型的三种场景建议？

### Spring Security（八）
63. 为什么新版本必须提供 `PasswordEncoder`？不提供时报什么异常、由哪个类抛出？⭐
64. `DelegatingPasswordEncoder#matches` 的逻辑（有 id / 无 id 分别如何）？
65. `UnmappedIdPasswordEncoder` 抛的异常信息原文是什么？
66. 两种修法（自定义 Bean / 密码加前缀）？`{noop}` 的含义与风险？
67. **为什么 `roles("ADMIN")` 与 `authorities("ADMIN")` 结果不同**？⭐
68. `hasRole` 与 `hasAuthority` 的唯一区别？`defaultRolePrefix` 默认值？
69. `hasAnyAuthorityName` 的匹配过程（prefix + roles + defaultedRole）？
70. 授权失败最终由谁投票、返回什么？（`WebExpressionVoter` / `ACCESS_DENIED`）

### 统一异常处理（九）
71. **为什么 Filter 里抛的异常 `@RestControllerAdvice` 抓不到**？⭐
72. `@ControllerAdvice` 的处理器被扫描到哪个成员变量里？由哪个类完成？
73. `doDispatch()` 中异常如何流转（`dispatchException` → `processDispatchResult` → `processHandlerException`）？
74. 如何让 Filter 异常走统一处理？注入什么 Bean、Qualifier 名是什么、注意什么？⭐
75. **404 为什么特殊**？`noHandlerFound()` 的条件？⭐
76. 为什么单配 `throw-exception-if-no-handler-found=true` 还不够？第二个坑是什么？⭐
77. 两个默认 `ResourceHandler` 的路径？`isAddMappings()` 的作用？
78. 修 404 的完整两个配置项 + `@ExceptionHandler(NoHandlerFoundException.class)`？
79. **`spring.resources.add-mappings=false` 的副作用**？
80. `WebMvcConfigurationSupport` 在整个 Spring Web 中负责了哪两类注册的包装？

## 相关笔记

- [[JavaEE8 Cookbook]] —— JAX-RS 的 `@QueryParam`/`@PathParam`（对比本篇 2.2）、Jackson 注解全表（本篇 4.2 的 `@JsonInclude`）、Java EE 8 Security API（对比本篇第八章 Spring Security）
- [[Spring Batch]] —— Spring 生态的另一块：批处理 Job/Step、事务边界与 Chunk 提交
- [[ApacheMina]] —— NIO 网络框架，与本篇 1.6（Tomcat `NioEndpoint.Poller`）对照理解通信层
- [[importNew]] —— Java 基础与 JVM，理解本篇反射执行（1.8.2）与类加载
- [[importNew1]] —— JDBC / 类加载 / NIO，本篇 Filter 链与责任链的底层背景
- [[importNew2]] —— 并发与锁，与本篇 `ApplicationFilterChain` 的线程模型对照
- [[Java QA]] —— Java 基础问答合集
- [[Spring Web]] —— 本篇自身（Spring Web 常见错误 21 案例）
- **DispatcherServlet** —— 本篇 1.7-1.8 的核心：它本质上是一种 Servlet
- [[Tomcat&Jetty]] —— 本篇 1.2-1.6 的通信层容器
- [[Servlet]] —— 理解 Filter 链与 `DispatcherServlet` 的基础
- **Spring Security** —— 本篇第八章：PasswordEncoder 与 ROLE_ 前缀
- **PasswordEncoder** —— 本篇 8.1 的强制显式安全决策
- **Jackson** —— 本篇 4.1-4.2 的消息转换器与默认转换器切换
- [[Spring Core]] —— Bean 注入与 InnerBean（本篇 6.1 的 @WebFilter 无法注入）
- [[Spring Boot]] —— 本篇案例的运行底座与自动配置
- [[NIO]] —— 本篇 1.6 Tomcat `NioEndpoint.Poller` 的通信模型
- **反射** —— 本篇 1.8.2 根据方法定义解析参数并反射调用

> [!warning] 全篇遗留问题清单（原文未解答 / 语料缺失，需另行查证）
> 1. **切换 Tomcat → Jetty 的具体 `pom.xml` 配置**（1.3，代码块丢失）。
> 2. **启动 Tomcat 的具体代码行**（1.4，代码块丢失）。
> 3. **2.1.2 中「更合适的修订代码」原文**（思路描述保留，代码丢失）。
> 4. **2.2.1 关闭 `parameters`/`debug` 的 `pom.xml` 配置与 `javap` 命令**（代码块丢失）。
> 5. **4.2.1 中 Jackson 与 Gson 优先级的代码**（原文只剩一个孤立的编号 `5`）。
> 6. **4.2.2 全局修改 `ObjectMapper` 的具体代码**（仅描述了「注入 `RequestMappingHandlerAdapter` 再找 Jackson 解析器」）。
> 7. **8.2 / 9.2 中多处配置代码与截图**（3 个用户的完整配置、`ResourceProperties#isAddMappings` 代码）。
> 8. 原文 7.1.1 第 4 点留下的**思考题：`selfInitialize()` 从何处被调用**（原文未解答）。
> 9. 语料中所有代码块在抽取时**基本丢失**，本笔记中的代码骨架均按原文文字描述还原，已在对应小节标注，**不可当作原文逐字代码引用**。

