---
title: Tomcat & Jetty 深度解析
source: "Tomcat&Jetty"
author: ""
tags:
  - 后端开发
  - 服务器
  - Tomcat
  - Jetty
  - Servlet容器
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 82579
---

# Tomcat & Jetty 深度解析

> [!abstract] 全局主线：一条请求在容器里的完整生命周期
> 浏览器发出的是**一串符合 HTTP 协议的字节流**；`Connector`（**连接器**）负责把它翻译成 `Request`/`Response` 对象，交给 `Container`（**Servlet容器**）去定位并调用业务 `Servlet`。
> 全书就围绕这条主线拆成五块：
> 1. **第1章 基础** —— 为什么需要 Servlet 规范：HTTP 服务器不直接调业务类，而是由**Servlet容器**按「URL → Servlet」映射反射加载并回调 `service()`。
> 2. **第2章 整体架构** —— Tomcat 的 `Server → Service → Connector + Engine → Host → Context → Wrapper` 包含关系、`server.xml` 元素属性、**Lifecycle** 状态机与事件监听、启动/停止流程。
> 3. **第3章 连接器** —— 三种 I/O 模型（BIO / [[NIO]] / NIO2 / **APR**）、`ProtocolHandler` / `Endpoint` / `Processor` / `Adapter` 四层分工、**线程池**参数、HTTP/1.1 与 AJP 协议解析、keep-alive、chunked。
> 4. **第4章 容器** —— 容器的 `Engine/Host/Context/Wrapper` 四层、**Pipeline**-**Valve** 管道机制、`StandardWrapper` 的 Servlet 装载与 `SingleThreadModel`、`Context` 的 `web.xml` 解析与 `Manager`（**Session** 管理、持久化、**Session复制**）。
> 5. **第5章 通用组件** —— **类加载器**体系（`WebappClassLoader` 与打破双亲委派）、` JMX`、`Digest`、以及 Jetty 架构（`Server`/`Connector`/`Handler` 树、`QueuedThreadPool`、`SelectorManager`、`ScopedHandler`）与 Tomcat 的对比。
>
> 一句话记法：**Connector 管「字节 → 对象」，Container 管「对象 → Servlet」，Lifecycle 管「什么时候生、什么时候死」，ClassLoader 管「谁能看见谁」。**

> [!tip] 复习建议
> 本书是**源码级**讲解，复习时务必按「架构图 → 配置 → 源码调用链」三遍走：第一遍只看架构图与配置，第二遍跟调用链，第三遍只背参数与易错点。
> 每章末尾的 `[!question]` 自测题合上书能答出来才算过关。

## 目录概览

| 章 | 主题 | 核心产出 |
|---|---|---|
| 第1章 | 你应该知道的 Servlet 规范和 Servlet 容器 | `Servlet` 接口体系、容器工作流程、`ServletContext`、Filter/Listener |
| 第2章 | Tomcat 整体架构 | 组件包含关系、`server.xml`、`Lifecycle`、启动流程 |
| 第3章 | 连接器 | I/O 模型、`ProtocolHandler` 四层、线程池、HTTP 解析 |
| 第4章 | 容器 | 四层容器、Pipeline-Valve、Servlet 装载、Session 管理 |
| 第5章 | 通用组件 | 类加载器、JMX、Jetty 架构与对比 |

## 第1章 你应该知道的 Servlet 规范和 Servlet 容器

> [!abstract] 本章主线
> 从「HTTP 服务器要调业务类」这个最朴素的诉求出发，推导出**为什么必须有 Servlet 接口 + Servlet 容器**这对组合，再展开容器做加载/映射、Web 应用目录结构、`ServletContext` 全局上下文，以及 Filter / Listener 两种扩展机制。

### 1.1 为什么需要 Servlet 规范

| 步骤 | 朴素做法 | 问题 |
|---|---|---|
| 1 | 浏览器发 HTTP 格式请求给 HTTP 服务器 | — |
| 2 | 服务器调用服务端程序（你写的 Java 类），不同请求由不同类处理 | — |
| 3 | 服务器代码里写一大堆 `if else`：A 请求 → X 类 M1 方法；B 请求 → Y 类 M2 方法 | **HTTP 服务器代码与业务逻辑硬耦合** |
| 4 | 面向接口编程：定义 `Servlet` 接口，所有业务类实现它 | 解耦了「怎么调」 |
| 5 | 但仍不知道「哪个请求给哪个 Servlet」「谁来实例化 Servlet」 | **HTTP 服务器不适合做这件事**，否则又耦合 |
| 6 | 发明 **Servlet容器**：由它加载和管理业务类；HTTP 服务器把请求交给容器，容器转发给具体 Servlet | 彻底解耦 |

> [!note] 关键结论
> **`Servlet` 接口其实是「Servlet 容器」与「具体业务类」之间的接口**，不是 HTTP 服务器与业务类的接口。
> HTTP 服务器只跟容器打交道，不直接跟业务类打交道。

> [!note] Servlet 规范的定义
> `Servlet` 接口 + `Servlet` 容器这一整套规范叫作 **Servlet 规范**。
> **Tomcat 和 Jetty 都按 Servlet 规范实现了 **Servlet容器**，同时它们本身也具有 HTTP 服务器的功能**——这就是「Web 容器」= HTTP 服务器 + Servlet 容器的由来。

### 1.2 Servlet 接口

- 接口中最重要的是 `service` 方法，具体业务类在这个方法里实现处理逻辑。
- `ServletRequest` 封装请求信息，`ServletResponse` 封装响应信息 —— **本质上这两个类是对通信协议的封装**（屏蔽了 Socket 与协议的细节）。

```java
public interface Servlet {
    void init(ServletConfig config) throws ServletException;
    ServletConfig getServletConfig();
    void service(ServletRequest req, ServletResponse res)
        throws ServletException, IOException;  // 最重要
    String getServletInfo();
    void destroy();
}
```

**继承体系（两条实现路径）：**

| 类 | 说明 |
|---|---|
| `GenericServlet` 抽象类 | Servlet 规范提供的通用实现；扩展它即可实现 Servlet（协议无关） |
| `HttpServlet` | 继承 `GenericServlet`，加入 HTTP 特性 |

> [!note] 日常开发只重写两个方法
> 大多数 Servlet 运行在 HTTP 环境中，所以我们**继承 `HttpServlet`**，只需要重写 `doGet` 和 `doPost`（`service()` 已在 `HttpServlet` 里按 method 分发）。
> 注意原文此处把接口名写作 "Servet"（第 9 行），系笔误，应为 **Servlet**。

> [!warning] 易错点
> Servlet 规范**并不在乎通信协议是什么**（所以才有协议中立的 `GenericServlet`）；只是绝大多数场景都是 HTTP，才有了 `HttpServlet`。
> 同理，`ServletRequest/Response` 是「通信协议的封装」，不是「HTTP 协议的封装」。

### 1.3 Servlet 容器

#### 1.3.1 工作流程

1. 客户请求某个资源 → HTTP 服务器用 `ServletRequest` 对象封装请求信息；
2. 调用 Servlet 容器的 `service` 方法；
3. 容器拿到请求，**根据请求的 URL 与 Servlet 的映射关系**找到相应 Servlet；
4. 若该 Servlet 还没被加载 → **用反射机制创建这个 Servlet**，并调用 `init` 方法完成初始化；
5. 调用 Servlet 的 `service` 方法处理请求；
6. 把 `ServletResponse` 对象返回给 HTTP 服务器 → HTTP 服务器把响应发回客户端。

> [!info] 建议复习原书图表：第1章 - Servlet 容器工作流程图
> 核心结论：**反射加载 + URL 映射 + init/service 回调**这三件事都由容器完成，业务类完全不知道自己被谁调用。

```mermaid
flowchart LR
    A[浏览器] -->|HTTP 字节流| B[HTTP 服务器]
    B -->|ServletRequest| C[Servlet 容器]
    C -->|URL 映射 + 反射加载| D[业务 Servlet]
    D -->|service 处理| C
    C -->|ServletResponse| B
    B -->|HTTP 响应| A
```

#### 1.3.2 Web 应用

- Servlet 是以 **Web 应用程序**的方式部署（注册）到容器中的。
- Servlet 规范规定了 Web 应用的**目录结构**：`Servlet 类文件`、`配置文件`、`静态资源` 分目录放置；容器通过读取配置文件就能找到并加载 Servlet。

> [!note] ServletContext = 一个 Web 应用的全局对象
> - Servlet 规范定义 `ServletContext` 接口来**对应一个 Web 应用**。
> - Web 应用部署好后，容器启动时加载 Web 应用，**为每个 Web 应用创建唯一的 `ServletContext` 对象**。
> - 一个 Web 应用可能有多个 Servlet，它们通过全局的 `ServletContext` **共享数据**：
>   - Web 应用的初始化参数；
>   - Web 应用目录下的文件资源；
> - 由于 `ServletContext` 持有所有 Servlet 实例，还可以用它**实现 Servlet 请求的转发**。

> [!warning] 易错点
> `ServletContext` 是**每个 Web 应用一个**（对应 `Context` 容器），不是每个 Servlet 一个，也不是整个 JVM 一个。
> 每个 Servlet 自己那份配置是 `ServletConfig`。

#### 1.3.3 扩展机制

引入 Servlet 规范后，开发者不用关心 Socket 通信、HTTP 协议、业务类如何实例化调用 —— 都被标准化了。但**规范 = 千篇一律**，无法满足个性化需求，所以规范必须内建扩展点。Servlet 规范提供**两种扩展机制**：

| 机制 | 定位 | 关键行为 |
|---|---|---|
| `Filter` | 过滤器：对请求/响应做**统一的定制化处理** | 部署完成后容器实例化 Filter 并链成 `FilterChain`；请求进来取第一个 Filter 调 `doFilter`，由 `doFilter` 负责调用链中的下一个 Filter |
| `Listener` | 监听器：监听容器内部**事件** | Web 应用启停、用户请求到达等事件发生时，容器调用监听器方法；自定义监听器配在 `web.xml` 中 |

- Filter 的典型用途：**根据请求频率限制访问**、**根据国家/地区修改响应内容**。
- Listener 的典型用途：**Spring 实现了自己的监听器监听 `ServletContext` 启动事件**，目的是在 Servlet 容器启动时创建并初始化全局的 Spring 容器（`ContextLoaderListener`）。

> [!tip] 复习要点
> `Filter` 是**责任链模式**（`FilterChain` 由 `doFilter` 显式推进，不调下一个就短路）；
> `Listener` 是**观察者模式**（容器是事件源，监听器是观察者）。这两个模式在第4章 Pipeline-Valve 里还会再见到。

> [!question] 第1章自测
> 1. 为什么 HTTP 服务器不能直接写 `if else` 调业务类？Servlet 接口解决的是哪一层耦合？
> 2. `Servlet` 接口到底是谁跟谁之间的接口？
> 3. 容器找不到已加载的 Servlet 时会做什么？（反射创建 + `init`）
> 4. `ServletContext` 的粒度是什么？它能共享哪些数据？
> 5. `FilterChain` 是如何往下走的？不调用下一个会怎样？

## 第2章 Tomcat 整体架构（上/下）+ 启停 + 高层组件 + Jetty 对比 + 启动优化

> [!abstract] 本章主线
> Tomcat 要干的只有两件事：**处理 Socket 连接（字节流 ↔ Request/Response）** 和 **加载管理 Servlet 并处理请求**。
> 于是拆出两大组件：`Connector`（**连接器**，对外交流）+ `Container`（**Servlet容器**，内部处理），再用 `Service` 把它们组装起来。
> 本章覆盖：总体架构 → 连接器设计 → 多层容器 → 请求定位 → **Lifecycle** 一键式启停 → Bootstrap/Catalina/Server/Service/Engine → Jetty Connector/Handler 对比 → 组件化设计原则 → 启动速度实战优化。

### 2.1 Tomcat 总体架构

#### 2.1.1 两个核心功能 → 两个核心组件

| 核心功能 | 负责组件 | 职责 |
|---|---|---|
| 处理 Socket 连接，负责**网络字节流与 Request/Response 对象的转化** | `Connector`（连接器） | **对外交流** |
| 加载和管理 [[Servlet]]，具体处理 Request 请求 | `Container`（容器） | **内部处理** |

> [!note] 关键结论
> 连接器与容器之间通过**标准的 `ServletRequest` 和 `ServletResponse` 通信**——这是两者唯一的耦合面，也是 Tomcat 能同时支持多协议多 I/O 模型的根本原因。

#### 2.1.2 支持的 I/O 模型与应用层协议

**I/O 模型（传输层）：**

| 模型 | 全称/实现 | 说明 |
|---|---|---|
| `NIO` | 非阻塞 I/O | 采用 Java NIO 类库实现 |
| `NIO2` | 异步 I/O | 采用 JDK 7 的 NIO2 类库实现 |
| `APR` | Apache 可移植运行库 | **C/C++ 编写的本地库**，见 **APR** |

**应用层协议：**

| 协议 | 用途 |
|---|---|
| `HTTP/1.1` | 大部分 Web 应用采用的访问协议 |
| `AJP` | 用于和 Web 服务器集成（如 Apache） |
| `HTTP/2` | 大幅度提升 Web 性能 |

> [!warning] 易错点（原文出入）
> 常见资料中说 Tomcat 支持 BIO/NIO/NIO2/APR 四种（BIO 即 `Http11Protocol`，Tomcat 8 起被移除）。**本章原文只列了 NIO、NIO2、APR 三种**，未提 BIO（因本章面向 Tomcat 8.5/9.0）。复习时按版本区分：Tomcat 7 及以前有 BIO，8.5/9.0 只有 NIO/NIO2/APR。

#### 2.1.3 Service 组件：把连接器和容器组装起来

- 一个容器可能对接**多个连接器**，好比一个房间有多个门。
- 但**单独的连接器或容器都不能对外提供服务**，必须组装起来 —— 组装后的整体叫 **`Service` 组件**。

> [!note] Service 本身不做重要事情
> `Service` 只是在连接器和容器外面**多包了一层**，把它们组装在一起。
> **Tomcat 内可能有多个 Service**，这样可以通过**不同端口号访问同一台机器上部署的不同应用**（灵活性考虑）。

```mermaid
flowchart TB
    Server --> Service1[Service]
    Server --> Service2[Service]
    Service1 --> C1[Connector :8080 HTTP]
    Service1 --> C2[Connector :8009 AJP]
    Service1 --> Engine1[Engine]
    Service2 --> C3[Connector :8081]
    Service2 --> Engine2[Engine]
    Engine1 --> Host --> Context --> Wrapper
```

> [!info] 建议复习原书图表：第2章 - Tomcat 总体架构图 / 组件层次图
> 核心结论：**Server 是顶层，Service 是「连接器组 + 一个 Engine」的包装**，一层套一层形成树，请求沿「Connector → Engine → Host → Context → Wrapper」逐层下沉。

### 2.2 连接器的设计

> [!abstract] 连接器要解决的三个问题
> 对 **Servlet容器** **屏蔽协议与 I/O 模型的区别**：无论是 HTTP 还是 AJP，容器里拿到的都是一个标准的 `ServletRequest` 对象。

#### 2.2.1 连接器的功能需求细化（9 步）

1. 监听网络端口
2. 接受网络连接请求
3. 读取请求网络字节流
4. 根据具体应用层协议（HTTP/AJP）解析字节流，**生成统一的 Tomcat Request 对象**
5. 将 Tomcat Request 对象转成标准的 `ServletRequest`
6. 调用 Servlet 容器，得到 `ServletResponse`
7. 将 `ServletResponse` 转成 Tomcat Response 对象
8. 将 Tomcat Response 转成网络字节流
9. 将响应字节流写回给浏览器

#### 2.2.2 三个高内聚功能 → 三个组件

| 高内聚功能 | 组件 | 抽象层次 |
|---|---|---|
| 网络通信 | `EndPoint` | 传输层（TCP/IP） |
| 应用层协议解析 | `Processor` | 应用层（HTTP/AJP） |
| Tomcat Request/Response ↔ ServletRequest/ServletResponse 转化 | `Adapter` | 适配层 |

**数据流向（单向链式）：**

```
EndPoint --字节流--> Processor --Tomcat Request--> Adapter --ServletRequest--> Container
```

> [!note] 可扩展性设计
> 要支持新的 I/O 方案、新的应用层协议，**只需要实现相关的具体子类，上层通用的处理逻辑不变**。

#### 2.2.3 ProtocolHandler：封装 I/O 模型 × 应用层协议的组合

- I/O 模型和应用层协议可**自由组合**（如 NIO + HTTP、NIO2 + AJP）。
- 设计者把「网络通信 + 应用层协议解析」放在一起考虑，抽象出 **`ProtocolHandler` 接口**来封装这两个变化点。
- 组合实例：**`Http11NioProtocol`**、**`AjpNioProtocol`**。

**继承体系（稳定部分上提到抽象基类）：**

```
ProtocolHandler (接口)
  └── AbstractProtocol (抽象基类，实现 ProtocolHandler)
        ├── AbstractAjpProtocol ── AjpNioProtocol / AjpNio2Protocol / AjpAprProtocol
        └── AbstractHttp11Protocol ── Http11NioProtocol / Http11Nio2Protocol / Http11AprProtocol
```

> [!tip] 设计意图
> 尽量把**稳定的部分放到抽象基类**，同时让每一种「I/O 模型 × 协议」组合都有具体实现类，使用时自由选择。这是**骨架抽象类 + 模板模式**（见 2.12.4）。

#### 2.2.4 EndPoint（通信端点）

- `EndPoint` 是**通信监听的接口**，是具体的 Socket 接收和发送处理器，**是对传输层的抽象**，用来实现 TCP/IP 协议。
- 继承：`EndPoint`（接口）→ `AbstractEndpoint`（抽象实现类）→ `NioEndpoint` / `Nio2Endpoint` …

**`NioEndpoint`/`Nio2Endpoint` 里两个重要子组件：**

| 子组件 | 作用 |
|---|---|
| `Acceptor` | **监听 Socket 连接请求** |
| `SocketProcessor` | 处理接收到的 Socket 请求；**实现 `Runnable`**，在 `run()` 里调用 `Processor` 处理 |

> [!note] 线程池 = Executor
> 为提高处理能力，`SocketProcessor` 被提交到**线程池**执行，这个线程池叫作**执行器（Executor）**。

#### 2.2.5 Processor（应用层协议解析）

- `Processor` 用来**实现 HTTP 协议**：接收来自 `EndPoint` 的 Socket，读取字节流解析成 Tomcat Request/Response，并通过 `Adapter` 提交给容器 —— **是对应用层协议的抽象**。
- 继承：`Processor`（接口，定义请求的处理等方法）→ `AbstractProcessor`（封装协议共有属性，**未实现方法**）→ `AJPProcessor` / `Http11Processor` …

**完整调用链：**

```
EndPoint 收到 Socket
   → 生成 SocketProcessor，提交到线程池
   → SocketProcessor.run() 调 Processor 解析应用层协议
   → Processor 生成 Request 对象
   → 调用 Adapter 的 service() 方法
```

#### 2.2.6 Adapter 组件（适配器模式的经典运用）

> [!warning] 为什么必须有 Adapter
> Tomcat 定义了自己的 `Request` 类来「存放」请求信息，`ProtocolHandler` 负责解析并生成 Tomcat `Request` —— 但**它不是标准的 `ServletRequest`**，不能作为参数调用容器。

**解决方案：`CoyoteAdapter`**

- 连接器调用 `CoyoteAdapter` 的 `service` 方法，**传入 Tomcat Request 对象**；
- `CoyoteAdapter` 负责把 Tomcat Request 转成 `ServletRequest`，再**调用容器的 `service` 方法**。

> [!note] 考点
> 这是**适配器模式**在 Tomcat 中最典型的一处应用：隔离了「Coyote 内部协议对象」与「Servlet 标准对象」两套体系。

> [!info] 建议复习原书图表：第2章 - 连接器组件关系图（ProtocolHandler / Endpoint / Processor / Adapter）
> 核心结论：**Endpoint + Processor 被一起抽象成 ProtocolHandler，Adapter 单独留在 ProtocolHandler 之外**——因为 Adapter 只做「对象转换」，与协议和 I/O 模型无关。

### 2.3 容器的层次结构

#### 2.3.1 4 种容器是父子关系，不是平行关系

| 容器 | 含义 | 备注 |
|---|---|---|
| `Engine` | 引擎，管理多个虚拟站点 | **一个 Service 最多只能有一个 Engine** |
| `Host` | 一个**虚拟主机 / 站点** | 可配置多个虚拟主机地址，一个 Host 下可部署多个 Web 应用 |
| `Context` | 一个 **Web 应用程序** | — |
| `Wrapper` | 一个 **Servlet** | 一个 Web 应用可能有多个 Servlet |

**包含关系：**

```
Server
 └── Service
      ├── Connector (多个)
      └── Engine (1个)
           └── Host (多个)
                └── Context (多个)
                     └── Wrapper (多个)
```

> [!note] 组合模式
> 所有容器组件都实现 `Container` 接口，因此**用户对「单容器对象」和「组合容器对象」的使用具有一致性**。
> - 单容器对象 = 最底层的 `Wrapper`
> - 组合容器对象 = `Context` / `Host` / `Engine`

#### 2.3.2 server.xml 与组件化设计

- Tomcat 采用**组件化设计**，所有构成组件都是**可配置**的；**最外层是 `Server`**，其他组件按格式要求配置在这个顶层容器中。
- 通过 `server.xml` 就能看出容器的父子层次（详见 2.9 及第5章）。

### 2.4 请求定位 Servlet 的过程

#### 2.4.1 Mapper 组件

- `Mapper` 的功能：**将用户请求的 URL 定位到一个 Servlet**。
- 原理：`Mapper` 里保存了 Web 应用的配置信息 —— 即**容器组件与访问路径的映射关系**：
  - `Host` 容器里配置的**域名**
  - `Context` 容器里的 **Web 应用路径**
  - `Wrapper` 容器里 **Servlet 映射的路径**
- 可以把这些配置信息想象成一个**多层次的 Map**；请求到来时，Mapper 解析 URL 中的域名和路径，到 Map 里查找，就能定位到一个 Servlet。

> [!warning] 易错点
> **一个请求 URL 最后只会定位到一个 `Wrapper` 容器，也就是一个 Servlet**。

#### 2.4.2 定位实例：网购系统

**部署场景：**

| 域名 | 面向 | Web 应用 |
|---|---|---|
| `manage.shopping.com` | 网站管理人员 | 用户管理、商品管理（两个独立 Web 应用） |
| `user.shopping.com` | 终端客户 | 搜索功能、订单管理（两个独立 Web 应用） |

**Tomcat 创建的结构：** 一个 `Service` + 一个 `Engine`；Engine 下两个 `Host`；每个 Host 下两个 `Context`；每个 Context 下多个 `Wrapper`。

**URL `http://user.shopping.com:8080/order/buy` 的四步定位：**

| 步 | 依据 | 结果 |
|---|---|---|
| ① 选定 Service 和 Engine | **协议和端口号**（8080 → HTTP 连接器；Tomcat 默认 HTTP 连接器 8080、AJP 连接器 8009） | 连接器属于某个 Service → Service 确定 → 该 Service 的 Engine 确定 |
| ② 选定 Host | **域名**（`user.shopping.com`） | Host2 |
| ③ 选定 Context | **URL 路径**（`/order`） | Context4 |
| ④ 选定 Wrapper | `web.xml` 中配置的 **Servlet 映射路径** | 具体 Wrapper / Servlet |

> [!info] 建议复习原书图表：第2章 - 请求定位 Servlet 过程图
> 核心结论：**端口定 Service、域名定 Host、一级路径定 Context、剩余路径定 Wrapper**——四级映射恰好对应四层容器。

#### 2.4.3 Pipeline-Valve 管道（责任链模式）

> [!note] 关键结论
> 并不是只有 Servlet 才处理请求 —— **查找路径上的父子容器都会对请求做处理**。
> `Adapter` 调用容器的 `service` 方法，最先拿到请求的是 **Engine**，Engine 处理后传给子容器 Host，依次类推，最后传给 **Wrapper**，Wrapper 调用最终的 Servlet。
> 这个调用过程用 **Pipeline-Valve 管道**实现，是**责任链模式**。

**Valve 与 Pipeline 的关键方法：**

| 接口 | 关键方法 | 说明 |
|---|---|---|
| `Valve` | `invoke(Request, Response)` | Valve 是一个**处理点**，`invoke` 就是来处理请求（如权限认证、记录日志） |
| `Valve` | `getNext()` / `setNext()` | 说明有一个**链表**把 Valve 串起来 |
| `Pipeline` | `addValve(Valve)` | Pipeline 维护 Valve 链表，Valve 可插入 Pipeline |
| `Pipeline` | `getBasic()` | 返回**基础阀 BasicValve** |
| `Pipeline` | —— | **Pipeline 中没有 `invoke` 方法** |

> [!warning] 反直觉点
> 1. 整个调用链的触发**由 Valve 完成**，不是 Pipeline：Valve 完成自己的处理后调用 `getNext().invoke()` 触发下一个 Valve。
> 2. **每个容器都有一个 Pipeline 对象**；触发第一个 Valve，该容器 Pipeline 中所有 Valve 都会被调用到。
> 3. 跨容器链式触发靠 **`BasicValve`**：它处于 Valve 链表**末端**，是 Pipeline 中**必不可少**的一个 Valve，负责**调用下层容器 Pipeline 的第一个 Valve**。
> 4. `Wrapper` 容器的最后一个 Valve 会**创建 Filter 链并调用 `doFilter()`**，最终调到 Servlet 的 `service` 方法。

```mermaid
flowchart LR
    E[Engine.Pipeline] -->|BasicValve| H[Host.Pipeline]
    H -->|BasicValve| C[Context.Pipeline]
    C -->|BasicValve| W[Wrapper.Pipeline]
    W -->|最后一个 Valve| F[FilterChain.doFilter]
    F --> S[Servlet.service]
```

#### 2.4.4 Valve 和 Filter 的区别

| 维度 | `Valve` | `Filter` |
|---|---|---|
| 规范归属 | **Tomcat 私有机制**，与 Tomcat 基础架构/API **紧耦合** | **Servlet API 公有标准**，所有 Web 容器（含 Jetty）都支持 |
| 作用级别 | **Web 容器级别**，拦截**所有应用**的请求 | **应用级别**，只能拦截**某个 Web 应用**的所有请求 |
| 结论 | 想做**整个 Web 容器的拦截器，必须通过 Valve** | 只拦单个应用用 Filter 即可 |

### 2.5 一键式启停：Lifecycle

> [!abstract] 问题的由来
> 组件之间有两层关系：
> 1. **有大有小**：大组件管理小组件（Server 管 Service，Service 管连接器和容器）；
> 2. **有外有内**：外层组件控制内层组件（连接器是外层，负责对外交流，外层调用内层完成业务功能），**请求处理过程由外层组件驱动**。
>
> 由此得出两个创建原则：**先创建子组件再创建父组件**（子组件注入父组件）；**先创建内层组件再创建外层组件**（内层注入外层）。
>
> [!warning] 但原文明确指出：「把所有组件按先小后大、先内后外的顺序创建出来再组装」这个思路**很有问题** —— 会造成代码逻辑混乱、组件遗漏，且不利于扩展。所以需要一种**通用、统一的方法管理组件生命周期**。

#### 2.5.1 LifeCycle 接口（不变点抽象）

| 类别 | 内容 |
|---|---|
| **不变点** | 每个组件都要经历**创建、初始化、启动**等过程，这些**状态及状态转化是不变的** |
| **变化点** | 每个具体组件的**初始化方法、启动方法不一样** |

`LifeCycle` 定义的四个方法：`init()`、`start()`、`stop()`、`destroy()`，由每个具体组件实现。

> [!note] 组合模式的再一次应用
> 父组件的 `init()` 里创建子组件并调用子组件的 `init()`；父组件的 `start()` 里调用子组件的 `start()`。
> 因此调用者可以**无差别地**调用各组件的 `init()`/`start()` —— **只要调用最顶层 Server 组件的 `init()` 和 `start()`，整个 Tomcat 就启动起来了**（一键式启停）。

> [!info] 语料说明
> 原文在此处给出 LifeCycle 接口的完整定义但**代码块未随文抽取**；可确定的方法为 `init()` / `start()` / `stop()` / `destroy()`，以及 2.5.2 中加入的 `addLifecycleListener()` / `removeLifecycleListener()` / `getState()` / `getStateName()`。

#### 2.5.2 可扩展性：LifeCycle 事件（观察者模式）

- 问题：`init()`/`start()` 的实现复杂多变（如 Host 的 `start()` 要扫描 `webapps` 目录、创建 Context）；将来加新逻辑直接改 `start()` 会**违反开闭原则**。
- 开闭原则：**不能直接修改已有类，但可以定义新类**。
- 解法：把**生命周期定义成一个个状态**，**状态转变看作一个事件**；事件有监听器，监听器里实现逻辑，且**可方便添加删除** —— 典型**观察者模式**。

**状态与事件对应关系（部分）：**

| 状态 | 含义 / 触发 |
|---|---|
| `NEW` | 组件刚刚被实例化 |
| `INITIALIZING` | 调用 `init()` 时进入，**触发 `BEFORE_INIT_EVENT` 事件** |
| `INITIALIZED` | 初始化完成 |
| `STARTING_PREP` | 启动准备 |
| `STARTING` | 启动中 |
| `STARTED` | 已启动 |

> [!note] 机制
> 一旦组件到达相应状态就触发相应事件；**有监听器监听该事件，它的方法就会被调用**。

#### 2.5.3 重用性：LifeCycleBase 抽象基类（模板模式）

- `LifeCycleBase` 实现 `LifeCycle` 接口，把公共逻辑放进基类：**生命状态的转变与维护、生命事件的触发、监听器的添加和删除**。
- 子类只负责实现自己的初始化/启动/停止方法；**为避免与基类方法同名，子类实现方法改名加 `Internal` 后缀**：`initInternal()`、`startInternal()`、`stopInternal()`、`destroyInternal()`。
- 这是典型的**模板设计模式**：基类实现所有接口方法，并定义抽象方法交给子类。

**`init()` 的四步（模板方法的骨架）：**

1. **检查状态合法性**（如当前状态必须是 `NEW` 才能初始化）
2. **触发 `INITIALIZING` 事件监听器**：`setStateInternal(LifecycleState.INITIALIZING, null, false)` —— `setStateInternal` 里会调用监听器的业务方法
3. **调用子类实现的抽象方法 `initInternal()`**
4. 子组件初始化后，**触发 `INITIALIZED` 事件监听器**：`setStateInternal(LifecycleState.INITIALIZED, null, false)`

#### 2.5.4 监听器是怎么注册进来的（两种情况）

| 情况 | 说明 | 例子 |
|---|---|---|
| ① Tomcat 自定义监听器 | **父组件在创建子组件的过程中注册到子组件** | `MemoryLeakTrackingListener`：用来检测 Context 容器中的内存泄漏，由 **Host 容器在创建 Context 容器时**注册到 Context |
| ② 用户自定义监听器 | 在 **`server.xml`** 中定义；Tomcat 启动时解析 `server.xml`，创建监听器并注册到容器组件 | — |

> [!info] 建议复习原书图表：第2章 - 生命周期管理总体类图
> 核心结论：`LifecycleBase` 用**模板方法**固化「检查状态 → 触发前置事件 → 调 `xxxInternal()` → 触发后置事件」这一不变骨架，把变化点下放到子类的 `xxxInternal()`，用**观察者模式**把扩展点外置到监听器。

### 2.6 启动流程：Bootstrap → Catalina → Server → Service

**执行 `bin/startup.sh` 之后发生了什么：**

| 步 | 组件 | 动作 |
|---|---|---|
| ① | `startup.sh` | Tomcat 本质是 Java 程序，脚本**启动一个 JVM** 来运行启动类 `Bootstrap` |
| ② | `Bootstrap` | 主要任务是**初始化 Tomcat 的类加载器**，并且**创建 `Catalina`**（见 **类加载器**） |
| ③ | `Catalina` | 启动类：**解析 `server.xml`、创建相应组件**，并调用 `Server` 的 `start()` |
| ④ | `Server` | 职责是**管理 Service 组件**，负责调用 Service 的 `start()` |
| ⑤ | `Service` | 职责是**管理连接器和顶层容器 `Engine`**，调用连接器和 Engine 的 `start()` |

#### 2.6.1 Catalina

- 需要**解析 `server.xml`**，把里面配置的各种组件一一创建出来，接着调用 `Server` 的 `init()` 和 `start()`，整个 Tomcat 就启动起来了。
- 作为「管理者」，还要处理异常情况：比如 **Ctrl+C 关闭 Tomcat 时如何优雅停止并清理资源** —— 因此 **Catalina 在 JVM 中注册了一个「关闭钩子」（shutdown hook）**。

### 2.7 Server 组件

- `Server` 继承 `LifecycleBase`，生命周期被统一管理；子组件是 `Service`，所以还要**管理 Service 的生命周期**（启动时调 Service 的启动方法，停止时调停止方法）。
- **内部用数组保存若干 Service**，且是**动态扩容**：添加新 Service 实例时**创建一个新数组并把原数组内容复制过去** —— 目的是**节省内存空间**（不预先分配长数组）。

> [!note] Server 的另一个重要任务：监听停止端口
> Server 启动一个 Socket 监听**停止端口**，这就是能通过 `shutdown` 命令关闭 Tomcat 的原因。
> `Catalina` 启动方法的最后一行就是调用 **`Server` 的 `await` 方法**：
> - 在 `await` 里创建 Socket **监听 8005 端口**；
> - 在**死循环**里接收 Socket 连接请求，有新连接就建立连接并读取数据；
> - **如果读到的数据是停止命令 `SHUTDOWN`，就退出循环，进入 stop 流程**。

> [!warning] 易错点
> 8005 是**关闭端口**，8080 是 HTTP 端口，8009 是 AJP 端口 —— 三个端口别混。收到明文 `SHUTDOWN` 即关闭，**没有任何认证**，生产环境必须改端口/改命令或禁用。

### 2.8 Service 组件（StandardService）

- 具体实现类 **`StandardService`**，继承 `LifecycleBase` 抽象类。
- 关键成员变量：`Server`、`Connector[]`、`Engine`、`Mapper`、`MapperListener`。

> [!note] 为什么需要 MapperListener
> 因为 **Tomcat 支持热部署**：Web 应用部署发生变化时，`Mapper` 中的映射信息也要跟着变化。
> `MapperListener` 就是**监听容器变化并把信息更新到 Mapper 的监听器** —— 典型观察者模式。

**启动顺序（由依赖关系决定）：**

```
1. Engine（内层容器）      → 内层组件启动好了才能对外提供服务
2. Mapper / MapperListener → Mapper 依赖容器组件，容器启动好才能监听其变化
3. Connector（外层连接器） → 最后才能启动对外
```

> [!warning] 考点
> **组件停止的顺序跟启动顺序正好相反**，也是基于依赖关系（先停 Connector，再停 Mapper，最后停 Engine）。

### 2.9 Engine 组件

- `Engine` 本质是容器，因此**继承 `ContainerBase` 基类并实现 `Engine` 接口**。
- 子容器是 `Host`，持有 Host 容器数组；这些功能被抽象到 **`ContainerBase`** 中：
  - `ContainerBase` **用 `HashMap` 保存子容器**；
  - 提供子容器的**「增删改查」**；
  - 甚至**提供子组件启动/停止的默认实现**，比如 **用专门的线程池来启动子容器**。

> [!note] Engine 自己做了什么
> Engine 对请求的「处理」其实就是**把请求转发给某一个 Host 子容器**，具体通过 **Valve** 实现。
> Engine 容器的**基础阀（Basic Valve）**实现非常简单：**把请求转发到 Host 容器**。
> **请求对象中怎么会有 Host 容器？** —— 因为请求到达 Engine 之前，**`Mapper` 已经对请求做了路由处理**：通过 URL 定位了相应容器，并**把容器对象保存到了请求对象中**。

#### 2.9.1 设计这类「管理者」组件的两个考量

| 考量 | 说明 | Tomcat 的选择 |
|---|---|---|
| ① 选用合适的数据结构保存子组件 | 数组结构简单、占用内存小；Map 占内存多一点但**查找快** | `Server` 用**数组 + 动态扩容**保存 Service；`ContainerBase` 用 **`HashMap`** 保存子容器 |
| ② 根据依赖关系决定启停顺序 | 以及如何**优雅停止，防止异常情况下资源泄漏** | 先内后外启动，反向停止（见 2.8） |

### 2.10 比较：Jetty 架构特点之 Connector 组件

> [!tip] 定位
> Jetty 与 Tomcat 架构上有不少相似之处，但 Jetty 的特点是**更加小巧、更易于定制化**。

#### 2.10.1 鸟瞰 Jetty 整体架构

- **Jetty Server = 多个 `Connector`（连接器）+ 多个 `Handler`（处理器）+ 一个线程池**。
- 与 Tomcat 一样，Jetty 也同时具备 HTTP 服务器和 **Servlet容器** 功能：`Connector` 和 `Handler` 分别实现这两个功能；**这两个组件工作所需的线程资源都直接从全局线程池 `ThreadPool` 获取**。
- 多个 Connector 可在不同端口监听；Handler 也可按场景选不同实现 —— **需要 Servlet 就用 `ServletHandler`，需要 Session 就再加一个 `SessionHandler`；不用就不配**。
- `Server` 类负责创建并初始化 Connector、Handler、ThreadPool，然后调用 `start()` 启动它们。

**与 Tomcat 的两个关键区别：**

| # | Jetty | Tomcat |
|---|---|---|
| ① | **没有 Service 的概念**；Connector 被**所有 Handler 共享** | 有 Service：包装多个连接器 + 一个容器组件；一个实例可配多个 Service，不同 Service 通过不同连接器监听不同端口 |
| ② | **所有 Connector 共享一个全局线程池** | **每个连接器都有自己的线程池** |

#### 2.10.2 Java NIO 回顾（Jetty 9 只支持 NIO）

> [!warning] 版本事实
> **Jetty 9 版本只支持 NIO**（不像 Tomcat 有 NIO/NIO2/APR 可选）。应用层协议方面，与 Tomcat 的 `Processor` 对应，Jetty 抽象出 **`Connection` 组件**来封装应用层协议差异。

| NIO 组件 | 作用 |
|---|---|
| `Channel` | 表示一个连接（可理解为一个 Socket）；通过它读写数据，但**不能直接操作数据，需要通过 `Buffer` 中转** |
| `Buffer` | 数据缓冲区 |
| `Selector` | 检测 Channel 上的 I/O 事件（读就绪、写就绪、连接就绪）；**一个 Selector 可同时处理多个 Channel**，因此单线程可监听多个 Channel，**大量减少线程上下文切换开销** |

**服务端 NIO 程序三步：**

1. 创建服务端 Channel，**绑定监听端口**并把 Channel 设为**非阻塞方式**；
2. 创建 Selector，并在 Selector 中注册 Channel 感兴趣的事件 **`OP_ACCEPT`**（有新的连接请求就通知我）；
3. Selector 在**死循环**里不断调用 `select()` 查询 I/O 状态；`select()` 返回 **`SelectionKey` 列表**，遍历该列表看是否有感兴趣的事件，有就采取相应动作。

> [!note] 三件事 → 三个组件
> 服务端 I/O 通信主要完成三件事：**监听连接、I/O 事件查询、数据读写**。
> Jetty 分别设计 **`Acceptor`**、**`SelectorManager`**、**`Connection`** 来做这三件事。

#### 2.10.3 Acceptor

- 与 Tomcat 一样，Jetty 也有**独立的 Acceptor 线程组**处理连接请求。
- 在 Connector 实现类 **`ServerConnector`** 中有一个 **`_acceptors` 数组**；Connector 启动时**根据 `_acceptors` 数组长度创建对应数量的 Acceptor**，**Acceptor 个数可配置**。
- `Acceptor` 是 `ServerConnector` 的**内部类**，同时是一个 `Runnable`，通过 **`getExecutor()` 得到的线程池执行**（即前面说的全局线程池）。
- **Acceptor 通过阻塞方式接受连接**（与 Tomcat 相同）。
- 接受连接成功后调用 **`accepted()` 函数**：把 `SocketChannel` 设为**非阻塞模式**，然后交给 Selector 处理。

#### 2.10.4 SelectorManager

- Jetty 的 Selector 由 **`SelectorManager`** 类管理，被管理的 Selector 叫 **`ManagedSelector`**；`SelectorManager` 内部有 **`ManagedSelector` 数组**，真正干活的是 `ManagedSelector`。
- `SelectorManager` 从自身的 Selector 数组中**选一个 Selector** 来处理这个 Channel，并创建一个 **Accept 任务**交给 `ManagedSelector`。

**ManagedSelector 处理该任务的两步：**

1. 调用 `Selector` 的 `register` 方法把 Channel 注册到 Selector 上，拿到一个 **`SelectionKey`**；
2. **创建一个 `EndPoint` 和一个 `Connection`，并跟这个 SelectionKey（Channel）绑在一起**。

> [!warning] 关键设计（易错点）
> `ManagedSelector` **并不直接调用 EndPoint 的方法去处理数据**，而是**调用 EndPoint 的方法返回一个 `Runnable`，然后把这个 Runnable 扔给线程池执行** —— 真正读数据和处理请求的是这个 Runnable。

#### 2.10.5 Connection（≈ Tomcat 的 Processor）

- 这个 Runnable 是 **EndPoint 的一个内部类**，它会**调用 `Connection` 的回调方法**来处理请求。
- Jetty 的 `Connection` 组件**类比 Tomcat 的 `Processor`**：负责具体协议的解析，得到 `Request` 对象，并调用 `Handler` 容器处理。

**请求处理（异步回调）：**

> [!note] 反直觉点
> `HttpConnection` **并不会主动向 EndPoint 读取数据**，而是**向 EndPoint 注册一堆回调方法** —— 告诉 EndPoint「数据到了你就调我这些回调方法 `_readCallback`」。
> **有点异步 I/O 的感觉，也就是说 Jetty 在应用层模拟了异步 I/O 模型。**

在回调方法 `_readCallback` 里：调用 EndPoint 接口去读数据 → 读完后让 **HTTP 解析器**解析字节流 → 解析器把解析后的数据（**请求行、请求头**等）存到 `Request` 对象里。

**响应处理：** `Connection` 调用 `Handler` 做业务处理 → Handler 通过 `Response` 对象操作响应流写入数据 → `HttpConnection` 再通过 `EndPoint` 把数据写到 Channel。

**一次请求的 7 步：**

1. `Acceptor` 监听连接请求，连接到达就接受连接；**一个连接对应一个 Channel**，Acceptor 把 Channel 交给 `ManagedSelector`；
2. `ManagedSelector` 把 Channel 注册到 Selector 上，创建 `EndPoint` 和 `Connection` 与该 Channel 绑定，接着不断检测 I/O 事件；
3. I/O 事件到了就调用 EndPoint 的方法拿到一个 `Runnable`，扔给线程池；
4. 线程池调度某个线程执行该 Runnable；
5. Runnable 执行时调用**回调函数**（该回调函数是 Connection 注册到 EndPoint 中的）；
6. 回调函数内部实现其实就是**调用 EndPoint 的接口方法读数据**；
7. `Connection` 解析读到的数据，生成请求对象并交给 `Handler` 组件处理。

#### 2.10.6 Jetty Connector 小结

| 要点 | 结论 |
|---|---|
| 组成 | 多个 Connector + 多个 Handler + 一个线程池，简洁明了 |
| I/O 模型 | **只支持 NIO**，通过 Java NIO API 实现（与 Tomcat 的 `NioEndpoint` 一样） |
| Selector 封装 | 在原生 Selector 基础上封装出 **`ManagedSelector`** |
| 线程模型（同 Tomcat） | 都是一个 **Acceptor 数组**监听连接 + 一个 **Selector 数组**侦测 I/O 事件 + **一个线程池**执行请求 |
| 线程模型（异 Tomcat） | **Jetty 用全局线程池**，所有线程资源都从线程池分配 |
| 最大特点 | **用回调函数模拟异步 I/O**（Connection 向 EndPoint 注册一堆回调）；本质是把**函数当参数传递**，「你准备好了就调这个回调函数」 |

### 2.11 比较：Jetty 架构特点之 Handler 组件

#### 2.11.1 Handler 是什么

`Handler` 就是一个**接口**，有一堆实现类；Jetty 的 Connector 组件调用这些接口来处理 Servlet 请求。

#### 2.11.2 Handler 继承关系

```
Handler (接口)
 └── AbstractHandler (抽象类)
      └── AbstractHandlerContainer (过渡类，为了实现链式调用
                                    —— Handler 内部必然要有其他 Handler 的引用，
                                       所以名字里才有 Container)
           ├── HandlerWrapper     —— 只包含「一个」其他 Handler 的引用
           │     ├── Server       —— Handler 模块的入口，本身也是 HandlerWrapper
           │     └── ScopedHandler —— 实现「具有上下文信息」的责任链调用
           │            └── ServletHandler / ContextHandler / SessionHandler
           │                / ServletContextHandler / WebAppContext
           └── HandlerCollection  —— 持有「一个 Handler 数组」的引用
```

> [!note] 为什么要 HandlerCollection
> Jetty 可能同时支持多个 Web 应用；如果**每个 Web 应用有一个 Handler 入口，多个 Web 应用的 Handler 就成了一个数组**。
> 比如 `Server` 中就有 `HandlerCollection`，Server **根据用户请求的 URL 从数组中选取相应的 Handler**（即选择特定的 Web 应用）来处理。

> [!warning] 易错点
> `Server` **本身也是一个 `HandlerWrapper`** —— 因为它是 Handler 模块的入口，必须把请求传递给其他 Handler，所以要持有下一个 Handler 的引用。

#### 2.11.3 Handler 的三种类型

| 类型 | 职责 | 代表 |
|---|---|---|
| ① **协调 Handler** | 把请求**路由到一组 Handler** 中去 | `HandlerCollection`（内部持有 Handler 数组，请求到来时转发到数组中某一个） |
| ② **过滤器 Handler** | 自己会处理请求，处理完**再转发给下一个 Handler** | `HandlerWrapper`（持有下一个 Handler 的引用）；**所有继承 `HandlerWrapper` 的 Handler 都具有过滤器特征**，如 `ContextHandler`、`SessionHandler`、`WebAppContext` |
| ③ **内容 Handler** | **真正调用 Servlet 处理请求、生成响应内容** | `ServletHandler`；请求静态资源则由 `ResourceHandler` 返回静态页面 |

#### 2.11.4 如何实现 Servlet 规范

- **`WebAppContext` 对应一个 Web 应用**。Servlet 规范中有 Context、Servlet、Filter、Listener、Session 等，Jetty 要支持规范就要**有相应的 Handler 分别实现这些功能**。
- Jetty 设计 **3 个组件：`ContextHandler`、`ServletHandler`、`SessionHandler`** 来实现 Servlet 规范规定的功能；而 **`WebAppContext` 本身就是一个 `ContextHandler`**，另外还负责**管理 `ServletHandler` 和 `SessionHandler`**。

| 组件 | 职责 |
|---|---|
| `ContextHandler` | **创建并初始化 Servlet 规范里的 `ServletContext` 对象**；同时包含一组让 Web 应用运行起来的 Handler（Context 本身也是一种 Handler，里面包含其他 Handler，能处理某个特定 URL 下的请求，如包含一个或多个 `ServletHandler`） |
| `ServletHandler` | 实现 Servlet 规范中的 **Servlet、Filter、Listener** 功能 |
| `SessionHandler` | 管理 **Session** |
| `SecurityHandler` / `GzipHandler` | 通用功能：安全控制 / 压缩与解压缩 |

**`ServletHandler` 依赖的四大组件：**

| 组件 | 含义 |
|---|---|
| `ServletHolder` | **Servlet 的包装类** |
| `FilterHolder` | **Filter 的包装类** |
| `ServletMapping` | **每一个 Servlet 与路径的映射**被封装成 `ServletMapping` |
| `FilterMapping` | **Filter 与拦截 URL 的映射**被封装成 `FilterMapping` |

- `WebAppContext` 会把这些 Handler **构建成一个执行链**，通过这个链最终调用到业务 Servlet。

> [!note] Jetty ↔ Tomcat 组件对照（高频考点）
> | Jetty | Tomcat | 说明 |
> |---|---|---|
> | `WebAppContext` | `Context` | 都对应一个 Web 应用 |
> | `ServletHandler` | `Wrapper` | 负责初始化和调用 Servlet，并实现 Filter 功能 |
> | `Connection` | `Processor` | 应用层协议解析 |
> | `Handler` 树 | `Container` 树 + Pipeline-Valve | 请求处理链 |

> [!tip] 设计思想
> 请求处理模块被抽象成 `Handler`，不管是实现 Servlet 规范的 Handler 还是通用功能的 Handler（安全、解压缩），都可以**任意添加或裁剪这些「功能模块」，从而实现高度可定制化** —— 体现了**「微内核 + 插件」**的设计思想。

### 2.12 总结：从 Tomcat 和 Jetty 中提炼组件化设计规范

#### 2.12.1 组件化及可配置（两个要点）

1. **面向接口编程**：按「高内聚、低耦合」拆分系统功能，每个组件都有相应接口，组件之间**通过接口通信**，从而方便替换组件（比如选择不同连接器类型，只要实现同一接口即可）。
2. **提供一个载体把组件组装在一起**：容器通过**责任链模式**把请求依次交给各组件处理。用户只需告诉 Web 容器由哪些组件处理请求。把组件组织起来需要一个「管理者」—— 这就是 **Tomcat 和 Jetty 都有 `Server` 概念**的原因。

> [!warning] 与 Spring 的本质区别（易错点）
> 表面上「通过配置组装组件」与 Spring 的 Bean 依赖注入相似，但**不同**：
> - **Spring**：Bean 之间的依赖关系**完全由用户自己定义**（配置文件或注解）。
> - **Web 容器**：组件之间的关系是**固定的** —— Tomcat 中 Engine 下有 Host、Host 下有 Context……**你不能在 Host 里「注入」一个 Wrapper**，这是由 Web 容器本身的功能决定的。

#### 2.12.2 组件的创建（反射 + 类加载器）

- 组件可配置 ⇒ **Web 容器在启动前不知道要创建哪些组件**，不能硬编码实例化，需要**通过反射机制动态创建**。
- Web 容器**不是通过 `new` 实例化组件对象，而是通过 `Class.forName` 创建组件**。
- 无论哪种方式，实例化前都要**把组件类加载到 JVM**，这就涉及**类加载问题 → Web 容器设计了自己的类加载器**（详见第5章 **类加载器**）。

> [!note] Spring 的类加载器从哪来
> Spring 也是通过反射动态实例化 Bean，它用到的类加载器是 **Web 容器给每个 Web 应用创建的那个类加载器**，由 Web 容器**传给**它。

#### 2.12.3 组件的生命周期管理

两个要点：
1. **父组件负责子组件的创建、启停和销毁** —— 只要启动最上层组件，整个 Web 容器就启动起来了（一键式启停）。
2. **定义组件生命周期状态，并把状态转变定义成事件**；一个组件的状态变化会触发子组件的变化。联动示例：

```
Host 容器启动事件 → 触发 Web 应用扫描和加载 → 在 Host 下创建相应 Context 容器
Context 组件启动事件 → 触发 Servlet 扫描 → 创建 Wrapper 组件
```

> [!note] 实现方式
> 用**观察者模式**：创建监听器监听容器状态变化，在监听器方法里实现相应动作。
> **这些监听器其实就是组件生命周期过程中的「扩展点」。**

#### 2.12.4 组件的骨架抽象类和模板模式

Tomcat 和 Jetty 都**大量采用骨架抽象类和模板模式**：

| 框架 | 接口 → 骨架抽象类 → 具体实现 |
|---|---|
| Tomcat | `ProtocolHandler` → **`AbstractProtocol`**（协议处理层骨架和通用逻辑）→ 具体协议抽象基类 `HttpProtocol` / `AjpProtocol` → 具体实现 |
| Jetty | `Handler` → **`AbstractHandler`** → …；`Connector` → **`AbstractorConnector`** → … |

> [!note] 模式本质
> 抽象骨架类实现通用逻辑，并**定义一些抽象方法由子类实现；抽象骨架类调用这些抽象方法来实现骨架逻辑**。

### 2.13 实战：优化并提高 Tomcat 启动速度

> [!tip] 适用范围
> 针对 **Tomcat 8.5 和 9.0 版本**。

#### 2.13.1 清理你的 Tomcat

| 清理项 | 做法 | 原理 |
|---|---|---|
| ① 不必要的 Web 应用 | 删除 `webapps` 下不需要的工程：`host-manager`、`example`、`doc` 等默认工程，以及以前添加但现在用不着的 | 每次启动 Tomcat 都会**重新部署**这些工程 |
| ② XML 配置文件 | 尽量保持配置文件简洁 | **XML 解析代价不小**，要解析的东西越少速度越快 |
| ③ JAR 文件 | 删除所有不需要的 JAR | JVM 类加载器加载类时**需要查找每一个 JAR 文件**去找所需类；JAR 越少查找越快 |
| ④ 其他文件 | 清理 `logs` 下不需要的日志；删除 `work` 文件夹下的 `catalina` 文件夹 | `work/Catalina` 是 **Tomcat 把 JSP 转换为 Class 文件的工作目录**；改了代码重启仍没效果时可删掉它，下次启动会重新生成 |

> [!warning] 易错点（JAR 清理）
> **Web 应用中的 `lib` 目录下不应该出现 Servlet API 或者 Tomcat 自身的 JAR**，这些由 Tomcat 负责提供。
> 用 Maven 构建时，对 Servlet API 的依赖应指定为 **`<scope>provided</scope>`**。

#### 2.13.2 禁止 Tomcat TLD 扫描

- Tomcat 为支持 JSP，应用启动时会**扫描 JAR 包里的 TLD 文件，加载里面定义的标签库**。启动日志里常出现「扫描了 Web 应用下的 JAR 包，发现 JAR 包里没有 TLD 文件」的提示，并建议配置不扫描这些 JAR，以提高启动速度、节省 JSP 编译时间。

**两种配置方式：**

| 场景 | 配置 |
|---|---|
| ① **没用 JSP**（用 Velocity 等模板引擎）→ 完全禁用 TLD 扫描 | 在 `conf/context.xml` 的 `Context` 标签下加 **`JarScanner`** 和 **`JarScanFilter`** 子标签 |
| ② **用了 JSP**（TLD 扫描无法避免）→ 只扫描含 TLD 的 JAR | 在 **`conf/catalina.properties`** 的 **`jarsToSkip`** 配置项中加上你的 JAR 包 |

#### 2.13.3 关闭 WebSocket 支持

- Tomcat 会扫描 WebSocket 注解的 API 实现，如 **`@ServerEndpoint`** 注解的类；**注解扫描一般比较慢**，不用就关掉。
- 方法：在 `conf/context.xml` 给 `Context` 标签加一个 **`containerSciFilter`** 属性。
- 更进一步：不需要 WebSocket 就**删除 Tomcat `lib` 目录下的 `websocket-api.jar` 和 `tomcat-websocket.jar`** 这两个 JAR，进一步提高性能。

#### 2.13.4 关闭 JSP 支持

- 与关闭 WebSocket 一样，不需要 JSP 就用**同样的 `containerSciFilter` 属性**关闭 JSP 功能。
- **同时关闭 WebSocket 和 JSP**：把两者的值一起配在 `containerSciFilter` 属性里。

> [!note] 考点
> `containerSciFilter` 过滤的是 **SCI（`ServletContainerInitializer`）**——JSP 与 WebSocket 都是通过 SCI 在启动时做扫描的，所以共用一个开关。

#### 2.13.5 禁止 Servlet 注解扫描

- Servlet 3.0 引入注解 Servlet，Tomcat 为支持该特性会在 **Web 应用启动时扫描你的类文件**。若没用 Servlet 注解，可告诉 Tomcat 不要扫描。
- 配置：在 Web 应用的 `web.xml` 中设置 `<web-app>` 元素的 **`metadata-complete="true"`**。
- **`metadata-complete` 的含义**：`web.xml` 里配置的 Servlet 是**完整的**，不需要再去库类中找 Servlet 的定义。

```xml
<web-app metadata-complete="true" ...>
```

#### 2.13.6 配置 Web-Fragment 扫描

- Servlet 3.0 引入「Web 模块部署描述符片段」**`web-fragment.xml`**（可完成 `web.xml` 的配置功能）。
- 该文件必须存放在 JAR 文件的 **`META-INF` 目录**下，而 JAR 包通常放在 **`WEB-INF/lib`** 目录 —— 因此 Tomcat 需扫描 JAR 文件才能支持该功能。
- 配置：通过 `web.xml` 里的 **`<absolute-ordering>`** 元素**直接指定哪些 JAR 包需要扫描 web fragment**；**若 `<absolute-ordering/>` 为空，则表示不需要扫描**。

```xml
<absolute-ordering />
```

#### 2.13.7 随机数熵源优化

- **Tomcat 7 以上依赖 Java 的 `SecureRandom` 类生成随机数**（如 **Session ID**）。
- JVM 默认使用**阻塞式熵源（`/dev/random`）**，某些情况下会导致 **Tomcat 启动变慢**；阻塞较长时日志中会出现警告。
- 解决方案 —— 让 JVM 使用**非阻塞式熵源**：
  - **设置 JVM 参数**（推荐）；
  - 或设置 **`$JAVA_HOME/jre/lib/security/java.security`** 文件：`securerandom.source=file:/dev/./urandom`

> [!warning] 原文细节与易错点
> 1. **`/dev/./urandom` 中间有个 `./` 的原因是 Oracle JRE 中的 Bug**；**Java 8 里的 `SecureRandom` 类已经修正这个 Bug**。（原文表述为「已修正」，但实践中很多环境仍沿用 `/dev/./urandom` 写法以兼容旧 JRE —— 复习时记住「`./` 是绕 Bug 的历史写法」即可。）
> 2. **阻塞式熵源（`/dev/random`）安全性较高；非阻塞式熵源（`/dev/./urandom`）安全性低一些**。若对随机数要求高，可考虑**使用硬件方式生成熵源**。
> 3. 原文指出「因为如果你对随机数的要求比较高」—— 该句连接词逻辑上应为「**因此**」，属原文笔误，此处如实标注。

#### 2.13.8 并行启动多个 Web 应用

- 默认情况下 Tomcat **一个一个启动** Web 应用，等所有 Web 应用全部启动完成才算启动完毕。
- 优化：配置**多个应用并行启动** —— 修改 `server.xml` 中 **`Host` 元素的 `startStopThreads` 属性**。
- **`startStopThreads` 的值表示用多少个线程来启动 Web 应用；设成 `0` 表示并行启动 Web 应用**。

> [!note] 扩展
> **`Engine` 元素里也配置了这个参数** —— 意味着如果 Tomcat 配了多个 Host（虚拟主机），Tomcat 会**以并行方式启动多个 Host**。

#### 2.13.9 小结

> [!tip] 嵌入式场景
> 如果用嵌入式方式运行 Tomcat（如 **Spring Boot**），也可以通过 Spring Boot 的方式去修改 Tomcat 参数，**调优的原理都是一样的**。

> [!question] 第2章自测
> 1. Tomcat 的两大核心组件分别解决什么？它们之间通过什么对象通信？
> 2. Tomcat 支持哪些 I/O 模型和协议？BIO 在哪个版本被移除？
> 3. `Service` 组件存在的意义是什么？为什么可以配多个 Service？
> 4. `Endpoint`/`Processor`/`Adapter` 各自职责与抽象层次？`ProtocolHandler` 封装了哪两个变化点？
> 5. `CoyoteAdapter` 用的是什么设计模式？为什么不能直接拿 Tomcat Request 调容器？
> 6. 四层容器的含义与父子关系？`ContainerBase` 用什么数据结构保存子容器？
> 7. URL 定位 Servlet 的四步分别依据什么？（端口 / 域名 / 路径 / 映射）
> 8. `Pipeline` 有没有 `invoke` 方法？调用链由谁推进？`BasicValve` 的作用是什么？
> 9. `Valve` 与 `Filter` 的两点区别？
> 10. `LifecycleBase.init()` 的四步？子类的 `Internal` 后缀方法体现了什么模式？
> 11. Tomcat 启动链：Bootstrap → Catalina → Server → Service → ? 各自职责？
> 12. Server 的 `await` 方法监听哪个端口、收到什么字符串会关闭？
> 13. `StandardService` 的启动顺序是什么？为什么？停止顺序呢？
> 14. Jetty 与 Tomcat 在线程池、`Service` 概念上的两点区别？
> 15. Jetty 的 `ManagedSelector` 为什么不直接调 EndPoint 处理数据？
> 16. Jetty Handler 的三种类型？`WebAppContext` vs Tomcat 的什么组件？
> 17. 启动优化的 8 个手段中，哪些是通过「减少扫描」提速的？

## 第3章 连接器（NioEndpoint / Nio2Endpoint / AprEndpoint / Executor / WebSocket / Jetty 线程策略 / 对象池 / 高性能之道）

> [!abstract] 本章主线
> 第2章把连接器拆成了 `ProtocolHandler`（`Endpoint` + `Processor`）+ `Adapter`，本章进入 `Endpoint` 的三种具体实现：**[[NIO]]（`NioEndpoint`）、NIO2 异步（`Nio2Endpoint`）、**APR**（`AprEndpoint`）**，以及给它们提供线程的 **`Executor` 定制线程池**。
> 后半章延伸到：WebSocket 支持（SCI + `UpgradeProcessor`）、Jetty 的 **`EatWhatYouKill` 线程策略**、**对象池**技术、高性能高并发之道，最后补一节操作系统底层（内核如何阻塞与唤醒进程）。

> [!tip] 复习建议
> 本章参数密集：**`maxConnections`=10000、`acceptCount`=100、`minSpareThreads`、`maxThreads`、`maxQueueSize`=`Integer.MAX_VALUE`** 必须背下来并知道它们分别卡在哪一层。

### 3.1 NioEndpoint 组件：Tomcat 如何实现非阻塞 I/O

#### 3.1.1 BIO / NIO / AIO 对比（铺垫）

> [!note] Java 多路复用器的使用无非两步
> 1. 创建一个 `Selector`，在它上面**注册各种感兴趣的事件**，然后调用 `select()` 等待感兴趣的事情发生；
> 2. 感兴趣的事情发生了（比如可以读了），这时便**创建一个新的线程从 Channel 中读数据**。

| 模型 | 全称 | 阻塞? | 同步/异步 | Tomcat 对应 Endpoint |
|---|---|---|---|---|
| BIO | 阻塞 I/O | 阻塞 | 同步 | `JIoEndpoint`（Tomcat 7 及以前，8.5/9 已移除） |
| **NIO** | 非阻塞 I/O | 非阻塞 | **同步**（ selector 自己去查、自己读） | **`NioEndpoint`** |
| **NIO2 / AIO** | 异步 I/O | 非阻塞 | **异步**（内核读完回调通知） | **`Nio2Endpoint`** |
| **APR** | Apache 可移植运行库 | 非阻塞 | 同步（JNI 调本地库） | **`AprEndpoint`** |

> [!warning] 核心区别（原文原话）
> **NIO 和 NIO.2 最大的区别是，一个是同步一个是异步。**

#### 3.1.2 总体工作流程：NioEndpoint 的 5 个组件

| 组件 | 职责 |
|---|---|
| **`LimitLatch`** | **连接控制器**，控制最大连接数；**NIO 模式下默认是 10000**，达到阈值后连接请求被拒绝 |
| **`Acceptor`** | 跑在**单独线程**里，在死循环里调用 `accept()` 接收新连接；一旦有新连接，`accept()` 返回 `Channel`，交给 `Poller` 处理 |
| **`Poller`** | **本质是一个 Selector**，也跑在单独线程；内部维护一个 **Channel 数组**，死循环检测 Channel 数据就绪状态；一旦有 Channel 可读，生成 `SocketProcessor` 任务对象扔给 `Executor` |
| **`SocketProcessor`** | 任务类，实现 `Runnable`；`run()` 调用 `Http11Processor` 读取和解析请求数据 |
| **`Executor`** | 线程池，负责运行 `SocketProcessor` |

```mermaid
flowchart LR
    A[LimitLatch 限流] --> B[Acceptor 线程组 accept]
    B -->|Channel 封装 PollerEvent 入队| C[Poller / Selector 线程组]
    C -->|可读| D[SocketProcessor]
    D -->|提交| E[Executor 线程池]
    E --> F[Http11Processor 解析协议]
    F --> G[Container → Servlet]
```

> [!info] 建议复习原书图表：第3章 - NioEndpoint 工作过程图（5 组件）
> 核心结论：**接收连接、检测 I/O 事件、处理请求三件事被拆成三组不同规模的线程**，这是 Tomcat 高并发的根本。

> [!note] 补充：`Http11Processor` 是应用层协议的封装
> 它会**调用容器获得响应，再把响应通过 Channel 写出**。

#### 3.1.3 LimitLatch（连接控制器 + AQS）

- 用来**控制连接个数**：连接数到达最大时**阻塞线程**，直到后续组件处理完一个连接后将连接数减 1。

> [!warning] 易错点（高频）
> **到达最大连接数后，操作系统底层还是会接收客户端连接，但用户层已经不再接收。**
> 也就是说 `maxConnections` 卡在 Tomcat 应用层，不是内核层。

**实现要点（内部类 `Sync` 扩展 `AQS`）：**

| 点 | 内容 |
|---|---|
| AQS 是什么 | Java 并发包核心类，内部维护**一个状态和一个线程队列**，控制线程什么时候挂起、什么时候唤醒 |
| 如何获取 | 用户线程调用 `LimitLatch` 的 **`countUpOrAwait()`** 拿锁；拿不到就被阻塞到 AQS 队列中 |
| 谁决定阻塞 | **由 AQS 的使用者（内部类 `Sync`）决定** —— `Sync` 重写了 `tryAcquireShared()`：**当前连接数 `count < limit` 则获取锁返回 1，否则返回 -1** |
| 谁决定唤醒 | 同样由 `Sync` 决定 —— 重写 `releaseShared()`：**一个连接请求处理完了，又能接收新连接，前面阻塞的线程被唤醒** |

#### 3.1.4 Acceptor

- 实现 `Runnable` 接口，可跑在单独线程里。
- **一个端口号只能对应一个 `ServerSocketChannel`**，因此该 `ServerSocketChannel` 在**多个 Acceptor 线程之间共享**；它是 **Endpoint 的属性**，由 Endpoint 完成初始化和端口绑定。

> [!note] `bind()` 的第二个参数 = 操作系统等待队列长度
> 当应用层面连接数到达最大值时，操作系统还能继续接收的连接数就是这个队列长度 —— 可通过 **`acceptCount` 参数配置，默认是 100**。

- **`ServerSocketChannel` 被设置成阻塞模式**（以阻塞方式接收连接）。
- `accept()` 返回 `SocketChannel` → 封装成 **`PollerEvent`** 对象 → **压入 Poller 的 Queue**。

> [!note] 生产者-消费者模式
> **Acceptor 与 Poller 线程之间通过 Queue 通信**。

#### 3.1.5 Poller（本质是一个 Selector）

- 内部维护一个 **`SynchronizedQueue`**：`offer`、`poll`、`size`、`clear` 方法都用 **`synchronized`** 修饰，保证同一时刻只有一个 Acceptor 线程对 Queue 读写。
- **同时有多个 Poller 线程在运行，每个 Poller 线程都有自己的 Queue**；每个 Poller 线程可能同时被多个 Acceptor 线程调用来注册 `PollerEvent`。
- **Poller 的个数可以通过 `pollers` 参数配置**。

**Poller 的两大任务：**

1. 不断通过内部 Selector 向内核查询 Channel 状态，一旦可读就生成 `SocketProcessor` 交给 `Executor`；
2. **循环遍历检查自己所管理的 `SocketChannel` 是否超时，超时就关闭这个 SocketChannel**。

#### 3.1.6 SocketProcessor

- 由 Poller 创建，交给线程池处理；实现 `Runnable`，主要就是调用 **`Http11Processor`** 组件处理请求。
- `Http11Processor` 读取 Channel 数据生成 `ServletRequest` 对象。

> [!warning] 关键抽象：`Http11Processor` 并不直接读 Channel
> 原因：Tomcat 同时支持**同步非阻塞 I/O** 和**异步 I/O**，Java API 中对应的 Channel 类不同（如 `AsynchronousSocketChannel` 与 `SocketChannel`）。
> 为了对 `Http11Processor` **屏蔽这些差异**，Tomcat 设计了包装类 **`SocketWrapper`**；`Http11Processor` **只调用 `SocketWrapper` 的方法读写数据**。

#### 3.1.7 Executor

- **Tomcat 定制版的线程池**，负责创建真正干活的工作线程：执行 `SocketProcessor.run()` → 解析请求 → 通过容器处理 → 最终调用到我们的 Servlet。（详见 3.4）

#### 3.1.8 高并发思路

> [!abstract] 高并发的本质
> 高并发 = 能快速处理大量请求 → 需要合理设计线程模型**让 CPU 忙起来，尽量不要让线程阻塞**（一阻塞 CPU 就闲下来）；另外**有多少任务就用相应规模的线程数去处理**。

`NioEndpoint` 的三件事 → 三组可配置线程：

| 事情 | 线程组 | 是否可配置 |
|---|---|---|
| 接收连接 | 专门的线程组跑 **Acceptor** | **Acceptor 个数可配置** |
| 检测 I/O 事件 | 专门的线程组跑 **Poller** | **Poller 个数可配置**（`pollers`） |
| 处理请求 | 专门的线程池 | **线程池大小可配置**（`maxThreads` 等） |

> [!warning] 反直觉点
> **线程数并不是越多越好** —— CPU 核数有限，线程太多处理不过来，会导致**大量线程上下文切换**（见 3.8.2）。

### 3.2 Nio2Endpoint 组件：Tomcat 如何实现异步 I/O

#### 3.2.1 Java NIO.2 回顾（为什么异步 I/O 需要线程池）

> [!note] 异步 I/O 模型
> 应用程序**不知道数据什么时候到达**，因此**向内核注册回调函数**，数据到达时**内核调用这个回调**。
> 同时为提高处理速度，**会提供一个线程池给内核使用** —— 这样内核只需把工作交给线程池就立即返回，不会耽误内核线程。

**回调类 `AcceptHandler`：**

- 实现 **`CompletionHandler`** 接口。
- `CompletionHandler` 有两个模板参数 **V 和 A**：分别表示 **I/O 调用的返回值**和**附件类**。
  - `accept` 的返回值 = `AsynchronousSocketChannel`
  - 附件类由用户决定（示例中传入 `Nio2Server`）
- 两个方法：**`completed(V, A)`**（I/O 成功）和 **`failed(...)`**（I/O 失败）。
- **Java NIO.2 调用回调方法时会把返回值和附件类当作参数传给使用者。**

**处理读的回调类 `ReadHandler`：**

- `read` 调用的**返回值是一个整型数**（表示有多少数据被读到了 Buffer 中），所以回调第一个参数是整型；
- 第二个参数是 **`ByteBuffer`** —— 因为调用 `read` 时把存放数据的 `ByteBuffer` **当作附件类传进去了**，回调里直接从该 `ByteBuffer` 取数据。

#### 3.2.2 Nio2Endpoint 总体工作流程

- 总体流程与 `NioEndpoint` **相似**：`LimitLatch`（连接控制器）+ `Nio2Acceptor` + `Executor` + `SocketProcessor` + `Http11Processor`。
- `Nio2Acceptor` **扩展了 `Acceptor`**，用异步 I/O 方式接收连接，**跑在单独的线程里，也是一个线程组**。
- 接收新连接后得到 **`AsynchronousSocketChannel`** → 封装成 **`Nio2SocketWrapper`** → 创建 `SocketProcessor` 交给线程池，**`SocketProcessor` 持有 `Nio2SocketWrapper` 对象**。
- `Executor` 执行时，`SocketProcessor.run()` 调用 `Http11Processor`；`Http11Processor` 通过 `Nio2SocketWrapper` 读取解析请求，容器处理后再通过它写出响应。

> [!warning] 最大不同点
> **`Nio2Endpoint` 中没有 `Poller` 组件，也就是没有 Selector**。
> 为什么？**因为在异步 I/O 模式下，Selector 的工作交给内核来做了。**

#### 3.2.3 Nio2Acceptor（回调式接收连接）

- 基本思路仍是用 **`LimitLatch`** 控制连接数，但**监听连接的过程不是死循环里不断调 `accept`**，而是**通过回调函数完成**。
- 调用 `accept` 方法时**第二个参数是 `this`**，表明 **`Nio2Acceptor` 自己就是处理连接的回调类** —— 因此它实现了 `CompletionHandler` 接口。
- `CompletionHandler` 的两个模板参数分别是 **`AsynchronousServerSocketChannel`**（accept 的返回值）和 **`Void`**（附件类，此处为 Void）。

**`completed` 方法的处理逻辑：**

| 分支 | 行为 | 原因 |
|---|---|---|
| **没有连接限制** | 继续**在本线程中**调用 `accept` 接收新连接 | — |
| **有连接限制** | 在**线程池里跑 `run` 方法**去接收新连接 | `run` 里会检查连接数，**达到最大数时线程可能被 `LimitLatch` 阻塞**；**如果放在当前线程执行，`completed` 可能被阻塞，导致回调方法一直不返回** |

- 接着 `completed` 调用 **`setSocketOptions`** 方法：在其中创建 **`Nio2SocketWrapper`** 和 **`SocketProcessor`**，交给线程池处理。

#### 3.2.4 Nio2SocketWrapper：两次 read 调用（本章最难点）

> [!question] 核心疑问
> `Http11Processor` 是**不能阻塞等待数据**的。按异步 I/O 套路，它调用 `Nio2SocketWrapper.read()` 时需注册回调类，`read` **立即返回** —— 可立即返回后 `Http11Processor` 还没读到数据，这个请求的处理不就失败了吗？

**Tomcat 的解法：`Http11Processor` 通过 2 次 read 调用完成数据读取。**

**① 第一次 read 调用：**

1. 连接刚建立，Acceptor 创建 `SocketProcessor` 交给线程池；
2. `Http11Processor` 处理请求时调用 `Nio2SocketWrapper.read()` **发出第一次读请求**，同时**注册回调类 `readCompletionHandler`**；
3. **因为数据没读到，`Http11Processor` 把当前 `Nio2SocketWrapper` 标记为「数据不完整」**；
4. 接着 **`SocketProcessor` 线程被回收** —— `Http11Processor` **并没有阻塞等待数据**。

> [!note] 状态保存在哪
> **`Http11Processor` 维护了一个 `Nio2SocketWrapper` 列表，也就是维护了连接的状态。**

**② 第二次 read 调用：**

1. 数据到达后，**内核已经把数据拷贝到 `Http11Processor` 指定的 Buffer 里**；
2. 同时回调类 **`readCompletionHandler` 被调用**；
3. 在回调处理方法里**重新创建一个新的 `SocketProcessor` 任务**来继续处理这个连接，**该新任务持有原来那个 `Nio2SocketWrapper`**；
4. 这一次 `Http11Processor` **可以**通过 `Nio2SocketWrapper` 读取数据了 —— 因为数据已经到了应用层的 Buffer。

> [!note] 关键实现细节
> 回调类 `readCompletionHandler` 最关键的一点：**`Nio2SocketWrapper` 是作为「附件类」来传递的**，这样在回调函数里能拿到**所有的上下文**。

#### 3.2.5 小结：抽象的价值

> [!abstract] 原文结论
> NIO 与 NIO.2 的 **API 接口和使用方法完全不同**；一个已经支持同步 I/O 的系统要再支持异步 I/O，**改动比较大，很有可能不得不重新设计组件之间的接口**。
> 但 Tomcat 通过充分抽象 —— **`SocketWrapper` 对 Channel 的封装** + **`Http11Processor` 的两次 read 调用** —— 巧妙解决了这个问题，使得**协议处理器 `Http11Processor` 与 I/O 通信处理器 `Endpoint` 之间的接口保持不变**。

### 3.3 AprEndpoint 组件：Tomcat APR 提高 I/O 性能的秘密

#### 3.3.1 APR 是什么

- **APR（Apache Portable Runtime Libraries）= Apache 可移植运行时库**，用 **C 语言**实现，目的是**向上层应用程序提供一个跨平台的操作系统接口库**。
- Tomcat 可用它处理**文件和网络 I/O**，从而提升性能。

| Endpoint | 如何实现非阻塞 I/O |
|---|---|
| `NioEndpoint` | 通过调用 **Java 的 NIO API** |
| `AprEndpoint` | 通过 **JNI 调用 APR 本地库** |

> [!warning] 为什么同样是 NIO，APR 更好
> 某些场景需要**频繁与操作系统交互**，Socket 网络通信正是如此 —— **特别是 Web 应用使用 TLS 加密传输时，TLS 握手过程有多次网络交互**。这种情况下 **Java 与 C 语言程序相比还是有一定差距，而这正是 APR 的强项**。

#### 3.3.2 AprEndpoint 工作过程

- 与 `NioEndpoint` 的图很像：从左到右同样有 **`LimitLatch`、`Acceptor`、`Poller`、`SocketProcessor`、`Http11Processor`**；
- **只是 Acceptor 和 Poller 的实现与 `NioEndpoint` 不同**。

#### 3.3.3 Acceptor（JNI 调四个操作系统 API）

- 功能：监听连接、接收并建立连接；本质是调用四个操作系统 API：**`socket`、`bind`、`listen`、`accept`**。
- **Java 如何直接调 C 语言 API？通过 JNI**，具体两步：
  1. 封装一个 Java 类，在里面定义一堆用 **`native`** 关键字修饰的方法；
  2. **用 C 代码实现这些方法**（如 `bind` 函数）。

#### 3.3.4 Poller（JNI 调 APR 的 poll → 操作系统 epoll）

- Acceptor 收到新 Socket 后同样交给 `Poller` 查询 I/O 事件；
- 但 AprEndpoint 的 Poller **不是调用 Java NIO 的 Selector**，而是**通过 JNI 调用 APR 中的 `poll` 方法**，而 **APR 又是调用操作系统的 `epoll` API** 实现的。

> [!note] 特别之处：`deferAccept` 参数（TCP 层优化）
> `AprEndpoint` 可配置 **`deferAccept`** 参数，对应 TCP 协议中的 **`TCP_DEFER_ACCEPT`**。
> 设置后：**客户端有新连接请求到达时，服务端先不建立连接，而是再等等，直到客户端有请求数据发过来时才建立连接。**
> **好处：服务端不需要用 Selector 反复查询请求数据是否就绪。**

> [!warning] 为什么 Java 不提供这个参数
> 这是 **TCP 协议层的优化，不是每个操作系统内核都支持**；Java 作为跨平台语言需要**屏蔽操作系统差异**，因此没有暴露给用户。
> 而 **APR 的目的就是尽可能提升性能，所以它向用户暴露了这个参数**。

#### 3.3.5 APR 提升性能的秘密之一：JVM 堆 VS 本地内存

**背景：**

- 运行 `java my.class` 时，操作系统创建一个**进程**执行 java 可执行程序，**每个进程都有自己的虚拟地址空间**；JVM 用到的内存（堆、栈、方法区）从进程的虚拟地址空间分配。
- **JVM 内存只是进程空间的一部分**，此外进程空间内还有**代码段、数据段、内存映射区、内核空间**等。**从 JVM 角度看，JVM 内存之外的部分叫「本地内存」**，C 程序代码运行时用的内存就是本地内存。

**Buffer 的两种方式：**

| Buffer | 对象在哪 | 字节数组 `byte[]` 在哪 | 接收网络数据的拷贝路径 |
|---|---|---|---|
| **`HeapByteBuffer`** | JVM 堆 | **JVM 堆** | 内核 → **临时本地内存** → JVM 堆（**多一次中转**） |
| **`DirectByteBuffer`** | JVM 堆 | **本地内存**（对象中有个 `long address` 字段记录本地内存地址） | 内核 → 本地内存（**JVM 直接读本地内存，少一次拷贝**） |

> [!warning] 为什么 HeapByteBuffer 不能直接从内核拷到 JVM 堆？
> 因为**数据从内核拷贝到 JVM 堆的过程中 JVM 可能发生 GC，GC 过程中对象可能被移动** —— JVM 堆上的字节数组可能被移动，**Buffer 地址就失效了**。
> 如果**经过本地内存中转**，从本地内存到 JVM 堆的拷贝过程中 **JVM 可以保证不做 GC**。

> [!note] 性能结论
> `DirectByteBuffer` 比 `HeapByteBuffer` **少一次拷贝，一般速度快好几倍**。

**Tomcat 的选择（高频考点）：**

| Endpoint | 用哪种 Buffer |
|---|---|
| **`AprEndpoint`** | **`DirectByteBuffer`** |
| **`NioEndpoint` / `Nio2Endpoint`** | **`HeapByteBuffer`** |

> [!warning] 为什么 Nio/Nio2 不用 DirectByteBuffer？
> **本地内存不好管理，发生内存泄漏难以定位**；**从稳定性考虑，NioEndpoint 和 Nio2Endpoint 没有去冒这个险**。

#### 3.3.6 APR 提升性能的秘密之二：Sendfile（零拷贝）

**场景：浏览器通过 Tomcat 获取一个 HTML 静态文件。传统方式：**

1. 从磁盘读取 HTML 到内存；
2. 将内存内容通过 Socket 发送出去。

**传统方式的 6 次内存拷贝：**

| 步 | 拷贝 |
|---|---|
| ① | 内核把文件内容读到**内核缓冲区** |
| ② | 用 HeapByteBuffer 时，文件数据从**内核 → JVM 堆**需经**本地内存中转** |
| ③ | 推入网络时，从 **JVM 堆 → 内核缓冲区**也需经本地内存中转 |
| ④ | 最后把文件从**内核缓冲区拷贝到网卡缓冲区** |

> [!warning] 代价
> 这个过程有 **6 次内存拷贝**，且 `read`/`write` 等系统调用导致**进程从用户态到内核态切换**，耗费大量 CPU 和内存资源。

**`sendfile` 系统调用（非常简洁）：**

```c
sendfile(socket, file, len);
```

- 两个关键参数：**Socket 和文件句柄**。
- 将文件从磁盘写入 Socket **只有两步**：
  1. 将文件内容读取到**内核缓冲区**；
  2. **数据并没有从内核缓冲区复制到 Socket 关联的缓冲区**，只有**记录数据位置和长度的描述符被添加到 Socket 缓冲区**中；接着**把数据直接从内核缓冲区传递给网卡**。

> [!info] 建议复习原书图表：第3章 - HeapByteBuffer/DirectByteBuffer 内存拷贝对比图 + sendfile 零拷贝图
> 核心结论：**APR 快的两大来源是「DirectByteBuffer 少一次内存拷贝」和「sendfile 把 6 次拷贝砍成 2 次」**，两者都是**绕过 JVM 堆、直接跟内核/网卡打交道**。

### 3.4 Executor 组件：Tomcat 如何扩展 Java 线程池

#### 3.4.1 Tomcat 线程池

> [!note] 一句话
> **Tomcat 的线程池也是一个定制版的 `ThreadPoolExecutor`。**

#### 3.4.2 定制版的 ThreadPoolExecutor

**回顾 JDK 原生线程池的两个关键参数维度：**

| 线程池 | 是否限制线程个数 | 是否限制队列长度 |
|---|---|---|
| `FixedThreadPool` | 限制 | 不限制（无界队列） |
| `CachedThreadPool` | 不限制 | 不限制（SynchronousQueue） |

> [!warning] Tomcat 的选择
> **这两个资源都需要限制**（要对高并发进行控制），否则 **CPU 和内存有资源耗尽的风险**。

**Tomcat 传入的参数：**

| 参数 | 含义 |
|---|---|
| **`minSpareThreads`** | **核心线程数** |
| **`maxThreads`** | **最大线程数** |
| **`maxQueueSize`** | Tomcat 定制版任务队列的**最大长度** |
| 定制版任务队列 + 线程工厂 | Tomcat 有自己的 `TaskQueue` 和 `ThreadFactory` |

**Tomcat 定制的任务处理流程（重写 `execute`）：**

1. 前 **`corePoolSize`** 个任务时，**来一个任务就创建一个新线程**；
2. 再来任务，就把任务**添加到任务队列**让所有线程去抢；**队列满了就创建临时线程**；
3. **如果总线程数达到 `maximumPoolSize`，则继续尝试把任务添加到任务队列中去**；
4. 如果缓冲队列也满了，插入失败，**执行拒绝策略**。

> [!warning] 与 JDK 原生线程池的唯一区别（高频考点）
> 区别就在**第 3 步**：Tomcat 在**线程总数达到最大数时，不是立即执行拒绝策略**，而是**再尝试向任务队列添加任务，添加失败后才执行拒绝策略**。

#### 3.4.3 定制版的任务队列（TaskQueue）

- `execute` 方法最开始有一行：把原子变量 **`submittedCount`** 加一；**任务执行失败抛出拒绝异常时，将这个原子变量减一**。
- **Tomcat 用 `submittedCount` 维护「已经提交到线程池但还没执行完的任务个数」**。

**为什么要维护它？—— 因为 `maxQueueSize` 默认无限制：**

- `TaskQueue` 扩展了 Java 的 `LinkedBlockingQueue`；`LinkedBlockingQueue` **默认长度无限制**，除非给它一个 `capacity`。
- `TaskQueue` 构造函数有个整型参数 `capacity`，传给父类构造函数；**该 capacity 由 Tomcat 的 `maxQueueSize` 参数配置**。

> [!warning] 由此带来的问题（关键）
> **默认情况下 `maxQueueSize` 的值是 `Integer.MAX_VALUE`，等于没有限制** —— 这样**当前线程数达到核心线程数之后，再来任务总会成功加入队列，于是永远没有机会创建新线程了**。

**解法：`TaskQueue` 重写 `LinkedBlockingQueue` 的 `offer` 方法，在「合适的时机」返回 false。**

- 返回 `false` = 任务添加失败 → 线程池会**创建新线程**。
- 判断「合适的时机」就需要 **`submittedCount`**（已提交未完成任务数）。

> [!note] 一句话总结
> **Tomcat 需要维护「已提交任务数」这个变量，目的就是在任务队列长度无限制的情况下，让线程池有机会创建新的线程。**

> [!question] 自测
> `maxQueueSize` 默认 `Integer.MAX_VALUE` 会导致什么后果？`TaskQueue.offer()` 为什么要依赖 `submittedCount` 返回 false？

### 3.5 新特性：Tomcat 如何支持 WebSocket

> [!tip] 背景
> HTML5 推出 WebSocket 标准，使浏览器和服务器之间**任何一方都可以主动发消息**，服务器有新数据时可主动推送给浏览器。

#### 3.5.1 WebSocket 工作原理

| 概念 | 说明 |
|---|---|
| `Socket` | 网络上两个程序通过一个**双向链路**通信，链路的一端称为一个 Socket；**一个 Socket 对应一个 IP 地址和端口号**；应用程序通常通过 Socket 发出请求或应答网络请求。**Socket 不是协议，是对 TCP/IP 协议层抽象出来的 API** |
| WebSocket | **不是一套 API，跟 HTTP 一样是一个应用层协议** |

**握手与兼容：**

- 为与现有 HTTP 协议保持兼容，WebSocket **通过 HTTP 协议进行一次握手**，握手之后**数据直接从 TCP 层的 Socket 传输，就与 HTTP 无关了**。
- 浏览器发给服务端的请求带上相关请求头：**`Connection: Upgrade`** 和 **`Upgrade: websocket`**。
- 服务器支持 WebSocket 时，同样在 HTTP 响应里加上 WebSocket 相关的 HTTP 头部。

**数据传输以 frame 形式：** 一条消息分为几个 frame，按先后顺序传输。好处：

1. **大数据可以分片传输**，不用考虑数据大小的问题；
2. **和 HTTP 的 chunk 一样，可以边生成数据边传输，提高传输效率**。

#### 3.5.2 Tomcat 如何支持 WebSocket：两种 Endpoint 定义方式

> [!note] 规范要点
> 根据 Java WebSocket 规范，Java WebSocket 应用程序由一系列 **`Endpoint`** 组成。**`Endpoint` 是一个 Java 对象，代表 WebSocket 连接的一端**。
> **与 Servlet 不同的地方：Tomcat 会给每一个 WebSocket 连接创建一个 Endpoint 实例。**

**方式一：编程式**

- 编写 Java 类继承 **`javax.websocket.Endpoint`**，实现 **`onOpen`、`onClose`、`onError`** 方法（与 Endpoint 生命周期有关，由 Tomcat 管理生命周期并调用）。
- 浏览器连接到一个 Endpoint 时，Tomcat 给该连接创建**唯一的 Session（`javax.websocket.Session`）**；**Session 在 WebSocket 连接握手成功之后创建，连接关闭时销毁**。
- 触发生命周期事件时，Tomcat 把当前 Session 作为参数传给回调方法 —— **一个 Endpoint 实例对应一个 Session**。
- 通过在 Session 中添加 **`MessageHandler`** 消息处理器接收消息，`MessageHandler` 中定义了 **`onMessage`** 方法。
- **Session 的本质是对 Socket 的封装**，Endpoint 通过它与浏览器通信。

**方式二：注解式**

```java
@ServerEndpoint(value = "/websocket/chat")
public class ChatEndpoint {
    @OnOpen ...  @OnClose ...  @OnError ...  @OnMessage ...
}
```

`@ServerEndpoint(value = "/websocket/chat")` 表明当前业务类 `ChatEndpoint` 是一个实现了 WebSocket 规范的 Endpoint。

**聊天室示例（群发）：**

- 浏览器端 JS：创建 WebSocket 对象并实现回调 **`onopen`、`onclose`、`onmessage`**；连接建立、关闭和有新消息时浏览器负责调用。
- 服务端 `ChatEndpoint` 内部用一个**全局静态集合 `CopyOnWriteArraySet`** 维护所有 `ChatEndpoint` 实例 —— **每个实例对应一个 WebSocket 连接，即代表一个加入聊天室的用户**；某实例收到消息后向集合中其他实例背后的连接推送。

> [!note] Tomcat 主要做两件事
> **Endpoint 加载** 和 **WebSocket 请求处理**。

#### 3.5.3 WebSocket 加载（SCI 机制）

- **SCI 全称 `ServletContainerInitializer`**，是 **Servlet 3.0 规范**中定义的用来**接收 Web 应用启动事件**的接口。
- 为什么要监听 Servlet 容器启动事件？**这样就有机会在 Web 应用启动时做初始化工作**，比如 WebSocket 需要**扫描和加载 Endpoint 类**。

**SCI 用法：**

1. 将实现 `ServletContainerInitializer` 接口的类加上 **`@HandlesTypes` 注解**，并在注解内指定一系列类和接口集合；
2. Tomcat 启动阶段扫描类时，把 `@HandlesTypes` 中指定的**类都扫描出来**，作为 SCI 的 **`onStartup` 方法的参数**并调用它。

**Tomcat 的 WebSocket SCI 类 = `WsSci`：**

- 其 `@HandlesTypes` 注解中定义了 **`ServerEndpoint.class`、`ServerApplicationConfig.class` 和 `Endpoint.class`**；
- 因此启动阶段会把这些类的**类实例（注意不是对象实例）**传给 `WsSci.onStartup`。

**`onStartup` 做了什么：**

- 构造一个 **`WebSocketContainer`** 实例 —— 可以理解为**专门处理 WebSocket 请求的 Endpoint 容器**；
- Tomcat 把扫描到的 **Endpoint 子类**和加了 **`@ServerEndpoint` 注解的类**注册到这个容器中；
- 该容器还**维护 URL 到 Endpoint 的映射关系**，这样通过请求 URL 就能找到具体的 Endpoint。

#### 3.5.4 WebSocket 请求处理（UpgradeProcessor）

> [!warning] 关键结论
> **WebSocket 本质就是一个应用层协议，因此不能用 `HttpProcessor` 处理，而要用专门的 Processor —— 在 Tomcat 中叫 `UpgradeProcessor`。**

**升级流程：**

1. WebSocket 通过 HTTP 协议握手，握手请求到来时由 **`HttpProtocolHandler`** 首先接收；
2. 处理该 HTTP 请求时，Tomcat 通过一个**特殊的 Filter** 判断当前 HTTP 请求是否是 **WebSocket Upgrade 请求**（即包含 **`Upgrade: websocket`** 的 HTTP 头信息）；
3. 如果是，就在 HTTP 响应里添加 WebSocket 相关响应头，并**进行协议升级**：
   - 用 **`UpgradeProtocolHandler` 替换当前的 `HttpProtocolHandler`**；
   - 相应地，**把当前 Socket 的 Processor 替换成 `UpgradeProcessor`**；
   - 同时 Tomcat **创建 WebSocket Session 实例和 Endpoint 实例**，并与当前 WebSocket 连接一一对应；
4. 该 WebSocket 连接**不会立即关闭**；后续请求处理中**不再使用原有 HttpProcessor**。

> [!note] 两个重要结论
> - **Tomcat 对 WebSocket 请求的处理没有经过 Servlet容器**，而是通过 `UpgradeProcessor` 组件**直接把请求发到 `ServerEndpoint` 实例**；
> - Tomcat 的 WebSocket 实现**不需要关注具体 I/O 模型的细节**，从而**实现了与具体 I/O 方式的解耦**。

### 3.6 比较：Jetty 的线程策略 EatWhatYouKill

> [!tip] 定位
> Jetty 总体上由一系列 `Connector`、一系列 `Handler` 和一个 `ThreadPool` 组成。
> Jetty 的 Connector 支持 NIO 通信模型，在 Java 原生 Selector 基础上封装了自己的 **`ManagedSelector`**。**`ManagedSelector` 在线程策略方面做了大胆尝试：将 I/O 事件的侦测和处理放到同一个线程来处理，充分利用 CPU 缓存并减少线程上下文切换开销。**

#### 3.6.1 Selector 编程的一般思路（常规做法）

1. 启动一个线程，在死循环里不断调用 `select` 方法检测 Channel 的 I/O 状态；一旦 I/O 事件到达（如数据就绪），就把该 I/O 事件以及一些数据**包装成一个 `Runnable`，放到新线程中去处理**；
2. 于是**有两个线程在干活**：一个是 **I/O 事件检测线程**，另一个是 **I/O 事件处理线程**。

#### 3.6.2 Jetty 中的 Selector 编程（为什么要改）

> [!warning] 常规做法的缺点
> 当 Selector 检测到读就绪时，**数据已经被拷贝到内核缓存，同时 CPU 缓存中也有这些数据**；**CPU 缓存比内存快得多**。
> 若用**另一个线程**去读，**很可能这个读线程使用另一个 CPU 核**，而不是之前检测数据就绪的 CPU 核 —— **CPU 缓存中的数据就用不上了，并且线程切换也需要开销**。

**Jetty 的大胆尝试：** 把 **I/O 事件的生产和消费放到同一个线程处理** —— 若执行过程中线程不阻塞，**操作系统会用同一个 CPU 核执行这两个任务，从而利用 CPU 缓存**。

#### 3.6.3 ManagedSelector 与 SelectorUpdate 接口

> [!note] 为什么需要「Selector 更新任务」队列 `_updates`
> 对 Selector 的操作无非是**把 Channel 注册到 Selector** 或**告诉 Selector 我对什么 I/O 事件感兴趣** —— 这些操作本质是**对 Selector 状态的更新**，Jetty 把它们抽象成 **`SelectorUpdate` 接口**。

- **你不能直接操作 ManagedSelector 中的 Selector**，而是需要**向 ManagedSelector 提交一个实现 `SelectorUpdate` 接口的任务类**，在 **`update` 方法**里定义你想做的操作。
- 例子：Connector 中 `Endpoint` 组件对读就绪事件感兴趣，就提交一个内部任务类，其中 `_updateKeyAction` 就是一个 `SelectorUpdate` 实例；它的 `update` 方法里调用 **`SelectionKey` 的 `interestOps` 方法，传入 `OP_READ`**，意思是现在对这个 Channel 上的读就绪事件感兴趣了。
- **谁来负责执行这些 update 方法？答案是 `ManagedSelector` 自己** —— 它在**一个死循环里拉取这些 `SelectorUpdate` 任务类逐个执行**。

#### 3.6.4 Selectable 接口

- I/O 事件到达时，`ManagedSelector` 怎么知道该调哪个函数处理？也是通过一个任务类接口 —— **`Selectable`**，**它返回一个 `Runnable`**，这个 Runnable 就是 I/O 事件就绪时的处理逻辑。
- `ManagedSelector` 的使用者（如 Endpoint 组件）注册读就绪事件时，同时要**传入一个附件类，该附件类需实现 `Selectable` 接口**；`ManagedSelector` 通过调用 **`onSelected`** 拿到一个 Runnable，然后把 Runnable 扔给线程池执行。
- Endpoint 的 `onSelected` 实现很简单：**读事件到了就读，写事件到了就写**。

#### 3.6.5 ExecutionStrategy：四种策略（本章最核心对比）

> [!abstract] 核心模型
> `ManagedSelector` 将 **I/O 事件的生产和消费**看作**生产者-消费者模式**；为了**充分利用 CPU 缓存**，生产和消费尽量放到同一个线程处理。Jetty 定义了 **`ExecutionStrategy`** 接口：
> 它把**具体任务的生产委托给内部接口 `Producer`**，而在自己的 **`produce` 方法**里实现具体执行逻辑 —— **生产出来的任务要么由当前线程执行，要么放到新线程中执行**。

| 策略 | 行为 | 优点 | 缺点 |
|---|---|---|---|
| **`ProduceConsume`** | 任务生产者**自己依次生产和执行任务**，即用一个线程侦测和处理一个 ManagedSelector 上所有 I/O 事件 | 简单、能利用 CPU 缓存 | **后面的 I/O 事件要等前面的处理完，效率明显不高** |
| **`ProduceExecuteConsume`** | 生产者**开启新线程**运行任务（典型的侦测与处理分线程） | 并发度高 | **不能利用 CPU 缓存，线程切换成本高** |
| **`ExecuteProduceConsume`** | 生产者**自己运行任务**，但该策略可能**新建一个新线程以继续生产和执行任务**；也被称为「**吃掉你杀的猎物**」（对应线程：不应该生成自己不打算运行的任务） | **能利用 CPU 缓存** | 若**处理 I/O 事件的业务代码执行时间过长，会导致线程大量阻塞和线程饥饿** |
| **`EatWhatYouKill`** | Jetty 对 `ExecuteProduceConsume` 的**改良**：**线程池线程充足时等同于 `ExecuteProduceConsume`；系统比较忙、线程不够时，切换成 `ProduceExecuteConsume`** | 兼顾两者 | — |

> [!warning] 为什么要 EatWhatYouKill（高频考点）
> `ExecuteProduceConsume` 在同一线程执行 I/O 事件的生产和消费，**它使用的线程来自 Jetty 全局线程池**；这些线程**有可能被业务代码阻塞**，阻塞多了**全局线程池的线程就不够用了**，最坏情况**连 I/O 事件的侦测都没有线程可用，会导致 Connector 拒绝浏览器请求**。
> 于是 Jetty 做了优化：**低线程情况下执行 `ProduceExecuteConsume`** —— I/O 侦测用**专门的线程**，I/O 事件处理扔给线程池（**放进队列慢慢处理**）。

**`SelectorProducer`**（`ManagedSelector` 的内部类，实现 `ExecutionStrategy.Producer` 的 `produce` 方法，返回一个 Runnable）主要干三件事：

1. 如果 Channel 集合中有 **I/O 事件就绪**，调用 `Selectable` 接口获取 Runnable，**直接返回给 `ExecutionStrategy`** 去处理；
2. 如果**没有 I/O 事件就绪**，就干点杂活：看看有没有客户提交了**更新 Selector 上事件注册的任务（即 `SelectorUpdate` 任务类）**；
3. 干完杂活**继续执行 `select` 方法**，侦测 I/O 就绪事件。

> [!info] 建议复习原书图表：第3章 - 四种 ExecutionStrategy 对比图（绿色=生产任务，蓝色=执行任务，棕色=线程切换）
> 核心结论：**`ProduceConsume` 串行慢、`ProduceExecuteConsume` 丢失 CPU 缓存、`ExecuteProduceConsume` 会饿死侦测线程，`EatWhatYouKill` 按线程池余量在两者间自适应切换**。

### 3.7 总结：Tomcat 和 Jetty 中的对象池技术

#### 3.7.1 什么场景适合对象池

> [!note] 适用条件（三个同时满足）
> 1. **Java 对象数量很多**并且**存在时间比较短**；
> 2. **对象本身比较大比较复杂**；
> 3. **对象初始化的成本比较高**。

Tomcat/Jetty 处理 HTTP 请求的场景完全符合：请求数量多 → 单个请求需创建不少复杂对象（如 Tomcat 连接器中的 **`SocketWrapper`** 和 **`SocketProcessor`**）→ 请求处理时间短 → 处理完即销毁。

> [!warning] 前提
> **维护对象池本身也需要资源开销，不是所有场景都适合用对象池。**

#### 3.7.2 Tomcat 的 SynchronizedStack

- Tomcat 用 **`SynchronizedStack`** 类实现对象池：内部维护**一个对象数组**，用数组实现栈接口 **`push`（归还对象）** 和 **`pop`（获取对象）**。

> [!question] 为什么不用 `ConcurrentLinkedQueue` 这类高级并发容器？
> 1. `SynchronizedStack` **用数组而不是链表维护对象，可以减少结点维护的内存开销**；
> 2. 它**只支持扩容不支持缩容** —— 数组对象在使用过程中**不会被重新赋值，也就不会被 GC**；
> 3. 这样设计的目的是**用最低的内存和 GC 代价来实现无界容器**；
> 4. 同时 **Tomcat 的最大同时请求数是有限制的**，因此不需要担心对象数量无限膨胀。

#### 3.7.3 Jetty 的 ByteBufferPool

- Jetty 的对象池 **`ByteBufferPool`** 本质是**一个 `ByteBuffer` 对象池**：网络数据读写时**不需要每次在 JVM 堆上分配新 Buffer**，只需从池里拿一块**预先分配好的 Buffer**，避免频繁分配和释放内存。（**Mina、Netty 中也能看到同样设计**。）

```java
public interface ByteBufferPool {
    ByteBuffer acquire(int size, boolean direct);  // 分配
    void release(ByteBuffer buffer);               // 释放
}
```

- **`acquire` 和 `release` 分别用来分配和释放内存**；可通过 `acquire` 方法的 **`direct` 参数**指定 buffer 是**从 JVM 堆分配还是从本地内存分配**。
- 实现类 **`ArrayByteBufferPool`**：
  - **用不同的桶（Bucket）管理不同长度的 ByteBuffer**（可能需要 1024 字节的，也可能需要 64K 的）；
  - **桶的内部用一个 `ConcurrentLinkedDeque` 放置 ByteBuffer 对象的引用**；
  - **Buffer 的分配和释放 = 找到相应桶，对桶中的 Deque 做出队/入队操作**，而**不是直接向 JVM 堆申请和释放内存**。

#### 3.7.4 对象池的思考（4 个注意点 + 4 条使用纪律）

**设计层面：**

1. **锁竞争**：对象池是全局资源，高并发下多线程争抢对象会因锁竞争而阻塞 —— **使用对象池有线程同步开销**。池本身设计要**尽量无锁化**（如 Jetty 用 `ConcurrentLinkedDeque`）；**内存足够大时可考虑用线程本地（`ThreadLocal`）对象池**，每线程一个池，互不干扰。
2. **必须限制池的大小**：除自动扩容外**还要考虑自动缩容**，防止无限膨胀。
3. **内存泄漏风险**：**所有池化技术（包括缓存）都会面临内存泄漏** —— 对象池/缓存本质是一个 Java 集合类（List、Stack），**集合类持有缓存对象的引用，只要集合类不被 GC，缓存对象也不会被 GC**；维持大量对象也占内存，**必要时需主动清理**。

**使用纪律：**

1. 对象用完后**需要调用对象池的方法将对象归还**；
2. 池中对象**再次使用时需要重置**，否则产生**脏对象** —— 脏对象可能持有上次使用的引用导致内存泄漏；若下次使用时没被清理，**程序运行中会发生意想不到的问题**；
3. **对象一旦归还给对象池，使用者就不能对它做任何操作**；
4. 向对象池请求对象时**可能出现阻塞、异常或返回 null**，这些都需要额外处理以确保程序正常运行。

#### 3.7.5 小结

| 使用场景 | 说明 |
|---|---|
| ① 频繁创建销毁 + 创建代价大 | 一般表现为 **GC 压力大、CPU 占用率高**，此时可考虑对象池 |
| ② 需要对资源使用做限制 | 如**数据库连接**（不能无限制创建 → 数据库连接池）；可把关键资源池化统一管理，防止滥用 |

### 3.8 Tomcat 和 Jetty 的高性能、高并发之道

> [!abstract] 两个关键指标 + 两个原则
> **指标：响应时间** 和 **每秒事务处理量（TPS）**。
> **资源高效利用的两条原则：**
> ① **减少资源浪费** —— 尽量避免线程阻塞（一阻塞就线程切换，耗费 CPU）；网络通信时数据从内核空间拷贝到 Java 堆内存需经本地内存中转（多一次拷贝）。
> ② **当某种资源成为瓶颈时，用另一种资源来换取** —— **缓存和对象池是用内存换 CPU**；**数据压缩后再传输是用 CPU 换网络**。

#### 3.8.1 I/O 和线程模型

> [!note] I/O 模型的本质
> **为了缓解 CPU 和外设之间的速度差**。线程发起 I/O 请求（如读写网络数据）时网卡数据没准备好 → 线程阻塞让出 CPU → **线程切换是无用功**，且**阻塞的线程持有的内存资源并没有释放，阻塞线程越多消耗内存越大**。
> 因此 **I/O 模型的目标就是尽量减少线程阻塞** —— Tomcat 和 Jetty **都已抛弃传统同步阻塞 I/O，采用非阻塞 I/O 或异步 I/O**，目的是**业务线程不需要阻塞在 I/O 等待上**。

**线程模型三件事：**

| 事情 | 谁来做 |
|---|---|
| ① 连接请求 | 专门的 **Acceptor 线程组** |
| ② I/O 事件侦测 | 专门的 **Selector 线程组** |
| ③ 具体协议解析和业务处理 | 交给**线程池**（Tomcat）或交给 **Selector 线程**（Jetty） |

> [!warning] 分开的好处 & 红线
> 好处是**解耦**，并可根据实际情况**合理设置各部分线程数**。
> 但**线程数并不是越多越好** —— **CPU 核数有限，线程太多处理不过来，会导致大量线程上下文切换**。

#### 3.8.2 减少系统调用

- **系统调用非常耗资源**（涉及 CPU 从用户态切换到内核态），编写程序要有意识尽量避免。
- Tomcat/Jetty 中系统调用最多的就是**网络通信操作**：**一个 Channel 上的 `write` 就是一次系统调用**。
- 最直接的方法：**使用缓冲，当输出数据达到一定大小才 flush 缓冲区** —— **Tomcat 和 Jetty 的 Channel 都带有输入输出缓冲区**。

> [!note] 延迟解析策略（重要考点）
> Tomcat 和 Jetty 解析 HTTP 协议数据时都采取**延迟解析**：**HTTP 请求体（HTTP Body）直到用的时候才解析**。
> 也就是说：**当 Tomcat 调用 Servlet 的 `service` 方法时，只是读取和解析了 HTTP 请求头，并没有读取 HTTP 请求体**；
> 直到 Web 应用调用了 `ServletRequest` 的 **`getInputStream`** 方法或 **`getParameter`** 方法时，Tomcat 才去读取和解析请求体数据。
> **意味着如果应用没调这两个方法，请求体数据就不会被读取和解析 —— 省掉了一次 I/O 系统调用。**

#### 3.8.3 池化、零拷贝

- **池化的本质是用内存换 CPU**；
- **零拷贝是不做无用功，减少资源浪费**。

#### 3.8.4 高效的并发编程：四条具体手段

| 手段 | 做法 | Tomcat/Jetty 中的实例 |
|---|---|---|
| ① **缩小锁的范围** | **不直接在方法上加 `synchronized`，而是使用细粒度的对象锁** | — |
| ② **用原子变量和 CAS 取代锁** | 用 `AtomicInteger` 等 | **`_threadsStarted`**（当前线程池已启动的线程数）是一个原子变量 `AtomicInteger` |
| ③ **使用并发容器** | 按需选择 | **`CopyOnWriteArrayList`** 适用于**读多写少**场景：**Tomcat 用它「存放」事件监听器** —— 监听器一般在初始化过程中确定后基本不变，事件触发时需要遍历该列表，**符合读多写少** |
| ④ **`volatile` 关键字** | 保证一个线程修改变量，另一个线程能读到这种变化 | **生命周期状态**需要在各个线程中保持最新值，因此**采用 `volatile` 修饰** |

> [!warning] 锁的代价（为什么要尽量避免）
> **拿锁的过程本身就是个系统调用**；锁没拿到线程会阻塞，**又发生线程上下文切换**；**大量线程同时竞争一把锁时，会浪费大量系统资源**。
> 因此要有意识避免锁的使用（用原子类 CAS 或并发集合代替）；**万不得已用锁，也要尽量缩小锁的范围和锁的强度**。

### 3.9 热点问题答疑（2）：内核如何阻塞与唤醒进程？

#### 3.9.1 进程和线程（Linux 视角）

| 要点 | 内容 |
|---|---|
| 进程的创建 | 操作系统运行可执行程序：先把程序文件加载到内存，然后 CPU 读取执行指令；**一个进程就是「一次程序的运行过程」**；内核给每个进程创建名为 **`task_struct`** 的数据结构（内核本身也是一段程序，系统启动时被加载到内存） |
| 虚拟内存 | 物理内存有限（如 16GB），**Linux 给每个进程虚拟出一块很大的地址空间** —— **32 位机器上进程虚拟地址空间是 4GB，从 `0x00000000` 到 `0xFFFFFFFF`**；这 4GB 不是真实物理内存，访问到还没对应物理内存页的虚拟地址会**产生缺页中断，分配物理内存**，**MMU（内存管理单元）把虚拟地址与物理内存页的映射关系保存在页表中** |
| 用户/内核空间 | **低地址 3GB 属用户空间，高地址 1GB 是内核空间**；**用户程序只能访问用户空间，内核程序可访问整个进程空间，且只有内核可直接访问硬件资源（磁盘、网卡）**；用户程序访问硬件 → **通过系统调用** |
| 系统调用 | 可理解为**内核实现的函数**（如 `Socket.read`）；**CPU 执行系统调用时从用户态切换到内核态**：用户态用**用户空间的栈**、访问用户空间内存；切换到内核态后执行内核代码、用**内核空间上的栈** |
| 用户空间布局 | 从低到高：**代码区、数据区、堆、共享库与 mmap 内存映射区、栈、环境变量**；**堆向高地址增长，栈向低地址增长** |
| `mmap` | 把文件内容映射到内存映射区，**用户读写这段内存即实现对文件的读取和修改，无需 read/write 系统调用，省去了用户空间和内核空间之间的数据拷贝**；**Java 的 `MappedByteBuffer` 就是通过它实现的**；系统共享库也通过 mmap 映射到该区域 |
| `task_struct` | **本身分配在内核空间**；其 **`vm_struct`** 成员变量保存各内存区域的起始和终止地址；还保存进程号、打开的文件、创建的 Socket、CPU 运行上下文等 |
| 线程 | **Linux 中线程是轻量级进程**：只是**一个 CPU 调度单元**，有自己的 `task_struct` 和运行栈区，但**其他资源与父进程共用**（虚拟地址空间、打开的文件和 Socket 等） |

#### 3.9.2 阻塞与唤醒的实现

| 阶段 | 内核行为 |
|---|---|
| 运行 | 内核维护**可运行进程队列**，所有处于 **`TASK_RUNNING`** 状态的进程放入其中（本质用**双向链表**把 `task_struct` 链接起来），排队使用 CPU 时间片；时间片用完重新调度 |
| 调度 | 在可运行进程列表中选一个进程，再从 CPU 列表中选一个可用 CPU，**把进程上下文恢复到该 CPU 的寄存器中**，然后执行进程上下文指定的下一条指令 |
| **阻塞** | **把进程的 `task_struct` 移出运行队列、添加到等待队列**，并把进程状态置为 **`TASK_UNINTERRUPTIBLE`** 或 **`TASK_INTERRUPTIBLE`**，**重新触发一次 CPU 调度让出 CPU** |
| **唤醒** | 线程加入等待队列的同时**向内核注册了一个回调函数**（告诉内核「我在等这个 Socket 上的数据，数据到了就唤醒我」）；**网卡接收到数据时产生硬件中断，内核通过调用回调函数唤醒进程**：把 `task_struct` **从等待队列移到运行队列**，状态置为 **`TASK_RUNNING`**，进程有机会重新获得 CPU 时间片；**此过程中内核还会把数据从内核空间拷贝到用户空间的堆上** |

#### 3.9.3 总结：一次 Socket read 系统调用的全过程

1. CPU 在**用户态**执行应用程序代码，访问进程虚拟地址空间的**用户空间**；
2. `read` 系统调用 → **CPU 从用户态切换到内核态**，执行内核代码；
3. 内核检测到 **Socket 上数据未就绪** → 把进程的 `task_struct` **从运行队列移到等待队列**，**触发一次 CPU 调度，进程让出 CPU**；
4. **网卡数据到达** → 内核**把数据从内核空间拷贝到用户空间的 Buffer**；
5. 接着把 `task_struct` **重新移到运行队列**，进程有机会重新获得 CPU 时间片；
6. **系统调用返回**，CPU **从内核态切换回用户态**，访问用户空间的数据。

> [!question] 第3章自测
> 1. `NioEndpoint` 的 5 个组件各自职责？`LimitLatch` 默认最大连接数是多少？
> 2. `maxConnections` 达到上限后，操作系统还会不会接收连接？`acceptCount` 默认多少、控制的是什么队列？
> 3. `LimitLatch` 如何用 AQS 实现？`Sync` 重写了哪两个方法？
> 4. Acceptor 与 Poller 之间如何通信？`ServerSocketChannel` 是阻塞还是非阻塞？
> 5. Poller 除了检测读就绪还做什么？Poller 个数怎么配？
> 6. `Http11Processor` 为什么不直接读 Channel？`SocketWrapper` 解决了什么？
> 7. `Nio2Endpoint` 与 `NioEndpoint` 最明显的不同是什么？为什么？
> 8. `Nio2Acceptor.completed()` 在有连接限制时为什么要放到线程池里跑？
> 9. `Http11Processor` 的「两次 read」分别是谁发起的？连接状态保存在哪里？
> 10. APR 为什么在某些场景比 Java NIO 快？举出具体场景。
> 11. `deferAccept` / `TCP_DEFER_ACCEPT` 的作用？为什么 Java 不提供？
> 12. `HeapByteBuffer` 与 `DirectByteBuffer` 的拷贝次数差异？为什么前者需要本地内存中转？Tomcat 三种 Endpoint 各用哪种？
> 13. `sendfile(socket, file, len)` 把拷贝次数从几次降到几次？关键机制是什么？
> 14. Tomcat 线程池与 JDK 原生 `ThreadPoolExecutor` 在 `execute` 流程上的唯一区别？
> 15. 为什么 `TaskQueue` 要重写 `offer()`？`submittedCount` 是什么？
> 16. Tomcat 线程池四个关键参数：`minSpareThreads`/`maxThreads`/`maxQueueSize`/`acceptCount` 的默认值与作用层次？
> 17. WebSocket 握手用了哪两个 HTTP 头？为什么要用 frame 传输？
> 18. WebSocket 的 SCI 类叫什么？`@HandlesTypes` 里指定了哪三个类？
> 19. WebSocket 请求为什么不能用 `HttpProcessor`？升级时被替换成什么 Processor？
> 20. Jetty 四种 `ExecutionStrategy` 的区别？`EatWhatYouKill` 为什么存在？
> 21. `SynchronizedStack` 为什么不用 `ConcurrentLinkedQueue`？
> 22. `ByteBufferPool` 的桶 + `ConcurrentLinkedDeque` 机制？
> 23. 什么是「延迟解析」？调用 `service` 时请求体有没有被读取？
> 24. 阻塞的本质是什么？唤醒靠什么机制？

## 第4章 容器（Host 热部署热加载 / Context 类加载器与隔离 / Servlet-Filter-Listener 管理 / 异步 Servlet）

> [!abstract] 本章主线
> 第2章讲了容器的**层次**与 **Pipeline**-**Valve**，本章讲容器**真正干的三件脏活**：
> 1. **`Host` 容器**：如何用后台线程 + **类加载器**实现**热加载（不清 Session，开发环境）**和**热部署（清 Session，生产环境）**；
> 2. **`Context` 容器（上/中）**：`WebAppClassLoader` **打破双亲委派**的六步 `loadClass`，以及 `Common/Shared/Catalina/WebApp` 四级**类加载器**如何同时满足「隔离 + 共享」，Spring 为什么需要**线程上下文加载器**；
> 3. **`Context` 容器（下）**：`Wrapper` 如何包装 Servlet、`StandardWrapperValve.invoke` 三步、Filter 链的链式推进、Listener 两类事件；最后是**异步 Servlet** 的 `AsyncContext` 原理。

### 4.1 Host 容器：Tomcat 如何实现热部署和热加载

#### 4.1.1 热加载 vs 热部署（先分清两者）

| 对比项 | **热加载（Hot Loading）** | **热部署（Hot Deployment）** |
|---|---|---|
| 实现方式 | Web 容器启动**后台线程**，**定期检测类文件的变化**，有变化就**重新加载类** | 同样由**后台线程定时检测**，但检测的是 **Web 应用的变化**，**重新加载整个 Web 应用** |
| 是否清空 **Session** | **不会清空 Session** | **会清空 Session** |
| 干净程度 | 较轻 | **更加干净、彻底** |
| 适用环境 | **开发环境** | **生产环境** |

> [!note] 共同前提
> 两者**都跟类加载机制有关**。

#### 4.1.2 Tomcat 的后台线程：ScheduledThreadPoolExecutor

- Tomcat 通过 **`ScheduledThreadPoolExecutor`** 开启后台线程。
- **第一个参数就是要周期性执行的任务类 `ContainerBackgroundProcessor`** —— 它是一个 `Runnable`，同时是 **`ContainerBase` 的内部类**（`ContainerBase` 是所有容器组件的基类）。

#### 4.1.3 ContainerBackgroundProcessor 的实现

- 它调用 **`processChildren`** 方法，把「宿主类」（即 `ContainerBase` 的类实例）当作参数传给 `run` 方法。
- `processChildren` 里只做**两步**：
  1. 调用**当前容器**的 **`backgroundProcess`** 方法；
  2. **递归调用子孙容器的 `backgroundProcess` 方法**。

> [!note] 关键设计（高频考点）
> `backgroundProcess` 是 **`Container` 接口中的方法**，即**所有类型的容器都可以实现它**，在里面完成需要周期性执行的任务。
> **我们只需要在顶层容器（Engine）中启动一个后台线程**，那么这个线程**不但会执行 Engine 容器的周期性任务，还会执行所有子容器的周期性任务**。

#### 4.1.4 backgroundProcess 方法（周期事件是一种扩展机制）

- 上述代码都在基类 `ContainerBase` 中实现。**具体容器类只需要：有周期性任务就实现 `backgroundProcess`，没有就重用基类的。**
- **不仅每个容器可以有周期性任务，容器中的其他通用组件也可以** —— 如跟集群管理有关的 **`Cluster`** 组件、跟安全管理有关的 **`Realm`** 组件。
- 容器之间的链式调用通过 **Pipeline**-**Valve** 实现；**容器中的 Valve 也可以有周期性任务，并被 `ContainerBase` 统一处理**。

> [!note] 「周期事件」是什么
> 在 `backgroundProcess` 方法最后**触发了容器的「周期事件」**。它跟生命周期事件一样是一种**扩展机制**：
> **「又一段时间过去了，容器还活着，你想做点什么吗？」** —— 想做就创建一个监听器监听这个「周期事件」，事件到了容器负责调用你的方法。

> [!tip] 设计价值
> 有了 `ContainerBase` 的后台线程和 `backgroundProcess` 方法，**各种子容器和通用组件不需要各自弄一个后台线程**来处理周期性任务 —— 设计优雅整洁。

#### 4.1.5 Tomcat 热加载（在 Context 容器中实现）

- 有了 `ContainerBase` 的周期性任务「框架」，具体子类只需实现自己的周期性任务。**Tomcat 的热加载就是在 `Context` 容器的 `backgroundProcess` 中实现的**。
- **`WebappLoader`** 实现热加载的方式：**调用 Context 容器的 `reload` 方法**。

**`reload` 的五步：**

| 步 | 动作 |
|---|---|
| ① | **停止和销毁 Context 容器及其所有子容器**（子容器就是 `Wrapper`，即 **Wrapper 里的 Servlet 实例也被销毁**） |
| ② | 停止和销毁 Context 容器关联的 **Listener 和 Filter** |
| ③ | 停止和销毁 Context 下的 **Pipeline 和各种 Valve** |
| ④ | 停止和销毁 **Context 的类加载器，以及类加载器加载的类文件资源** |
| ⑤ | **启动 Context 容器**，在此过程中**重新创建前面四步被销毁的资源** |

> [!note] 类加载器与 Context 一一对应
> **一个 Context 容器对应一个类加载器**；类加载器销毁时会**把它加载的所有类也全部销毁**；Context 启动过程中**会创建一个新的类加载器来加载新的类文件**。

> [!warning] 两个必须记住的细节
> 1. 在 Context 的 `reload` 方法里**并没有调用 Session 管理器的销毁方法**，也就是说**这个 Context 关联的 Session 没有被销毁**（这正是热加载「不清空 Session」的实现依据）。（原文此处写作 `distroy`，系笔误，应为 `destroy`。）
> 2. **Tomcat 的热加载默认是关闭的** —— 需要在 **`conf` 目录下的 `Context.xml`** 中设置 **`reloadable` 参数**来开启：

```xml
<Context reloadable="true">
```

#### 4.1.6 Tomcat 热部署（在 Host 容器中实现）

- 热部署会**重新部署 Web 应用**，**原来的 Context 对象会整个被销毁**，因此**这个 Context 关联的一切资源都会被销毁，包括 Session**。
- **由哪个容器实现？`Host`** —— 因为它是 Context 的**父容器**。

> [!warning] 与热加载的实现路径不同（易错点）
> 跟 Context 不一样，**`Host` 容器并没有在 `backgroundProcess` 方法中实现周期性检测**，而是通过**监听器 `HostConfig`** 实现的 —— **`HostConfig` 就是前面提到的「周期事件」的监听器**。
> 「周期事件」到达时，`HostConfig` 执行 **`check` 方法**。

**`HostConfig.check()` 检查 `webapps` 目录下的所有 Web 应用：**

| 情况 | 动作 |
|---|---|
| 原来的 Web 应用目录**被删掉了** | 把相应 **Context 容器整个销毁掉** |
| 有**新的 Web 应用目录**放进来，或有**新的 WAR 包**放进来 | **部署相应的 Web 应用** |

> [!note] 粒度的区别
> `HostConfig` 做的事情比较「**宏观**」：**它不会检查具体类文件或资源文件是否有变化，而是检查 Web 应用目录级别的变化**。
> 而热加载检查的是**类文件级别**（由 Context/WebappLoader 完成）。

> [!info] 建议复习原书图表：第4章 - 热加载/热部署流程图
> 核心结论：**热加载 = Context 级别 reload（保留 Session，换类加载器）；热部署 = Host 级别目录扫描（销毁整个 Context，Session 一起没）**，前者由 `backgroundProcess` 驱动，后者由「周期事件 + `HostConfig` 监听器」驱动。

### 4.2 Context 容器（上）：Tomcat 如何打破双亲委托机制

#### 4.2.1 JVM 的类加载器与双亲委托

> [!note] 前提
> **JVM 并不是在启动时就把所有 `.class` 文件都加载一遍**，而是**程序运行过程中用到了这个类才去加载**（懒加载）。JVM 类加载由类加载器完成，JDK 提供抽象类 **`ClassLoader`**。

**`ClassLoader` 的四个关键方法：**

| 方法 | 职责 |
|---|---|
| **`loadClass`** | **`public` 方法，才是对外提供服务的接口**；默认实现就是**双亲委托机制** |
| **`findClass`** | 主要职责是**找到 `.class` 文件**（可能来自文件系统或网络），读到内存得到字节码数组，然后调用 `defineClass` |
| **`defineClass`** | 工具方法，调用 **`native` 方法**把 Java 类的字节码**解析成一个 Class 对象**（native 方法由 C 语言实现，Java 通过 **JNI** 调用） |
| `parent` 字段 | **JVM 的类加载器是分层次的，有父子关系**，每个类加载器持有 `parent` 字段指向父加载器 |

**`loadClass` 的默认实现（双亲委托）：**

1. 首先检查**这个类是不是已经被加载过**，加载过直接返回；
2. 否则**交给父加载器去加载** —— **这是一个递归调用**；
3. 父加载器在自己的加载路径中搜索；**当父加载器在自己的加载范围内找不到时，才交还给子加载器加载** —— **这就是双亲委托机制**。

#### 4.2.2 JDK 中的默认类加载器与双亲委托的目的

| 类加载器 | 加载内容 |
|---|---|
| **`BootstrapClassLoader`**（启动类加载器） | **由 C 语言实现**，加载 JVM 启动所需核心类，如 **`rt.jar`、`resources.jar`** |
| **`ExtClassLoader`**（扩展类加载器） | 加载 **`\jre\lib\ext` 目录下 JAR 包** |
| **`AppClassLoader`**（系统类加载器） | 加载 **classpath 下的类**，**应用程序默认用它加载类** |
| **自定义类加载器** | 加载自定义路径下的类 |

> [!note] 本质区别与双亲委托的目的
> **这些类加载器的工作原理是一样的，区别是加载路径不同** —— 即 **`findClass` 查找的路径不同**。
> **双亲委托机制是为了保证一个 Java 类在 JVM 中是唯一的**：假如你不小心写了一个与 JRE 核心类同名的类（比如 `Object`），双亲委托保证**加载的是 JRE 里的那个 `Object`，而不是你写的 `Object`**。

> [!warning] 两个高频易错点
> 1. **类加载器的父子关系不是通过继承实现的** —— 而是 **`AppClassLoader` 的 `parent` 成员变量指向 `ExtClassLoader` 对象**（组合，不是继承）。
> 2. 自定义类加载器**不去继承 `AppClassLoader`**，而是**继承 `ClassLoader` 抽象类，再重写 `findClass` 和 `loadClass`**。
>    **如果要打破双亲委托机制，就需要重写 `loadClass` 方法** —— 因为 **`loadClass` 的默认实现就是双亲委托机制**。
>    Tomcat 正是通过自定义类加载器实现自己的类加载逻辑。

#### 4.2.3 Tomcat 的自定义类加载器 WebAppClassLoader

> [!abstract] 核心结论
> **`WebAppClassLoader` 打破了双亲委托机制：它首先自己尝试去加载某个类，如果找不到再代理给父类加载器。**
> **目的：优先加载 Web 应用自己定义的类。**
> 具体实现就是重写 `ClassLoader` 的两个方法：**`findClass`** 和 **`loadClass`**。

##### 4.2.3.1 findClass 方法（三个步骤）

1. **先在 Web 应用本地目录下查找**要加载的类；
2. 如果没有找到，**交给父加载器去查找** —— **它的父加载器就是系统类加载器 `AppClassLoader`**；
3. 如果父加载器也没找到，**抛出 `ClassNotFound` 异常**。

##### 4.2.3.2 loadClass 方法（六个步骤 —— 本章最核心）

| 步 | 行为 |
|---|---|
| ① | **先在本地 Cache 查找**该类是否已经加载过（Tomcat 类加载器是否已加载过） |
| ② | 如果 Tomcat 类加载器没加载过，**再看看系统类加载器是否加载过** |
| ③ | 如果都没有，**让 `ExtClassLoader` 去加载** ← **这一步比较关键** |
| ④ | 如果 `ExtClassLoader` 加载失败（说明 JRE 核心类中没有这个类），**就在本地 Web 应用目录下查找并加载** |
| ⑤ | 如果本地目录也没有，说明**不是 Web 应用自己定义的类**，**由系统类加载器去加载**（通过 **`Class.forName`** 调用交给系统类加载器，因为 **`Class.forName` 的默认加载器就是系统类加载器**） |
| ⑥ | 上述全部失败，**抛出 `ClassNotFound` 异常** |

> [!warning] 第 ③ 步为什么存在（最难理解的考点）
> **目的：防止 Web 应用自己的类覆盖 JRE 的核心类。**
> 因为 Tomcat 打破了双亲委托，**假如 Web 应用里自定义了一个叫 `Object` 的类，先加载它就会覆盖 JRE 里的 `Object`**。
> 所以 Tomcat 优先尝试用 **`ExtClassLoader`** 去加载：`ExtClassLoader` 会委托给 `BootstrapClassLoader`，**`BootstrapClassLoader` 发现自己已经加载了 `Object` 类，直接返回给 Tomcat 的类加载器** —— 这样 Tomcat 类加载器**就不会去加载 Web 应用下的 `Object` 类**，避免了覆盖 JRE 核心类。

> [!note] 一句话总结
> **Tomcat 类加载器打破双亲委托，先在本地目录加载；为避免本地目录下的类覆盖 JRE 核心类，先尝试用 JVM 扩展类加载器 `ExtClassLoader` 去加载。**

### 4.3 Context 容器（中）：Tomcat 如何隔离 Web 应用

> [!abstract] 三个必须同时解决的问题
> ① **Web 应用之间的类需要隔离** —— 两个 Web 应用有**同名但功能不同的 Servlet**，Tomcat 要**同时加载和管理这两个同名 Servlet 类，保证不冲突**。
> ② **Web 应用之间需要共享第三方 JAR** —— 两个应用都依赖 Spring，**Spring 的 JAR 被加载后要保证两个应用共享，即只加载一次**，否则随依赖增多 **JVM 内存会膨胀**。
> ③ **Tomcat 本身的类与 Web 应用的类要隔离** —— 跟 JVM 一样。
>
> 补充背景：Tomcat 既要加载我们的 Servlet 类及 Servlet 依赖的 JAR，又要加载它自己（作为 Java 程序）的类和依赖 JAR。

#### 4.3.1 Tomcat 类加载器的层次结构

```
                     BootstrapClassLoader (C 实现)
                              ↑
                     ExtClassLoader
                              ↑
                     AppClassLoader (系统类加载器)
                              ↑
                     CommonClassLoader
                        ↑           ↑
        CatalinaClassLoader     SharedClassLoader
        (Tomcat 自身的类)        (Web 应用间共享的类)
                                     ↑
                          WebAppClassLoader (每个 Web 应用一个)
```

| 类加载器 | 角色 | 解决什么问题 |
|---|---|---|
| **`CommonClassLoader`** | 作为 `CatalinaClassLoader` 和 `SharedClassLoader` 的**父加载器** | 两者**共享**的类 |
| **`CatalinaClassLoader`** | 专门加载 **Tomcat 自身的类** | 与 Web 应用隔离（兄弟关系） |
| **`SharedClassLoader`** | 作为 `WebAppClassLoader` 的**父加载器**，加载 **Web 应用之间共享的类** | 共享第三方 JAR，避免重复加载 |
| **`WebAppClassLoader`** | **每个 Web 应用一个实例**，由 **Context 容器负责创建和维护** | Web 应用之间**隔离** |

#### 4.3.2 WebAppClassLoader：解决隔离

> [!warning] 为什么默认 `AppClassLoader` 不行
> 如果用 `AppClassLoader` 加载 Web 应用，**它只能加载一个 Servlet 类**；加载第二个同名 Servlet 时，**`AppClassLoader` 会返回第一个 Servlet 类的 Class 实例** —— 因为在它看来**同名 Servlet 类只被加载一次**。

**Tomcat 的解决方案：**

- 自定义类加载器 **`WebAppClassLoader`**，**给每个 Web 应用创建一个类加载器实例**，**每个 Context 容器负责创建和维护一个实例**。
- **原理：不同的加载器实例加载的类被认为是不同的类，即使它们的类名相同**。
- 这相当于**在 JVM 内部创建了一个个相互隔离的 Java 类空间，每一个 Web 应用都有自己的类空间**，Web 应用之间通过各自的类加载器互相隔离。

#### 4.3.3 SharedClassLoader：解决共享

- 思路：**在双亲委托机制里，各子加载器都可以通过父加载器去加载类** —— 那么**把需要共享的类放到父加载器的加载路径下**即可（**应用程序正是通过这种方式共享 JRE 核心类**）。
- 因此 Tomcat 加了 **`SharedClassLoader`** 作为 `WebAppClassLoader` 的父加载器，专门加载 Web 应用之间共享的类。
- 流程：`WebAppClassLoader` 自己没加载到某类 → **委托父加载器 `SharedClassLoader`** → `SharedClassLoader` 在**指定目录**加载共享类 → 返回给 `WebAppClassLoader`。

#### 4.3.4 CatalinaClassLoader：解决 Tomcat 与 Web 应用的隔离

> [!note] 共享 vs 隔离的通用法则
> **要共享可以通过父子关系；要隔离就需要兄弟关系。**
> **兄弟关系 = 两个类加载器平行，可能拥有同一个父加载器，但两个兄弟加载器加载的类是隔离的。**

- Tomcat 设计 **`CatalinaClassLoader`** 专门加载 **Tomcat 自身的类**。
- **由此产生的问题：Tomcat 和各 Web 应用之间需要共享一些类时怎么办？** → 见下节。

#### 4.3.5 CommonClassLoader：解决 Tomcat 与 Web 应用的共享

- 老办法：**再增加 `CommonClassLoader`，作为 `CatalinaClassLoader` 和 `SharedClassLoader` 的父加载器**。
- 效果：**`CommonClassLoader` 能加载的类都可以被 `CatalinaClassLoader` 和 `SharedClassLoader` 使用**；而 **两者各自能加载的类则与对方相互隔离**。

> [!info] 建议复习原书图表：第4章 - Tomcat 类加载器层次结构图
> 核心结论：**父子关系 = 共享，兄弟关系 = 隔离**；`Common` 是 `Catalina` 与 `Shared` 的共同父亲（共享），`Catalina` 与 `Shared` 互为兄弟（隔离 Tomcat 自身类与 Web 应用共享类）。

#### 4.3.6 Spring 的加载问题：线程上下文加载器（Thread Context ClassLoader）

> [!warning] JVM 的一条隐含规则
> **默认情况下，如果一个类由类加载器 A 加载，那么这个类的依赖类也是由相同的类加载器加载。**
> Spring 作为 Bean 工厂需要创建业务类实例，创建前需要加载这些类；**Spring 通过调用 `Class.forName` 加载业务类**，而 **`forName` 内部会用「调用者（即 Spring）的加载器」去加载业务类**。

**矛盾：**

- Spring 作为共享的第三方 JAR，**本身由 `SharedClassLoader` 加载**；
- Spring 要加载的**业务类在 Web 应用目录下**，**不在 `SharedClassLoader` 的加载路径下**；
- 按上述规则，加载 Spring 的 `SharedClassLoader` 也会去加载业务类 —— **但它找不到**。

**解法：线程上下文加载器（一种类加载器传递机制）**

- **为什么叫「线程上下文加载器」？** 因为**这个类加载器保存在线程私有数据里**；**只要是同一个线程，一旦设置了线程上下文加载器，线程后续执行过程中就能把它取出来用**。
- **Tomcat 为每个 Web 应用创建一个 `WebAppClassLoader`，并在启动 Web 应用的线程里设置线程上下文加载器**；
- 这样 **Spring 启动时就把线程上下文加载器取出来，用来加载 Bean**。

> [!note] 原文笔误标注
> 原文中该类加载器有一处写作 `WebAppClassLoarder`（字母顺序错误），应为 **`WebAppClassLoader`**。

#### 4.3.7 总结（三条实践结论）

1. **每个 Web 应用自己的 Java 类文件和依赖 JAR**，分别放在 **`WEB-INF/classes`** 和 **`WEB-INF/lib`** 目录下；
2. **多个应用共享的 Java 类文件和 JAR 包**，放在 **Web 容器指定的共享目录下**；
3. **出现 `ClassNotFound` 错误时，应该检查你的类加载器是否正确。**

### 4.4 Context 容器（下）：Tomcat 如何实现 Servlet 规范

#### 4.4.1 为什么需要 Wrapper 而不是 Servlet 数组

> [!note] 前提
> **Context 容器并不直接持有 Servlet 实例**，而是通过**子容器 `Wrapper`** 来管理 Servlet —— **可以把 `Wrapper` 容器看作 Servlet 的包装**。

**为什么不直接维护一个 Servlet 数组？**

> 因为 **Servlet 不仅仅是一个类实例，它还有相关的配置信息**，比如：
> - 它的 **URL 映射**
> - 它的**初始化参数**
>
> 因此需要设计一个**包装器**，**把 Servlet 本身和它相关的数据包起来** —— 这就是面向对象的思想。

#### 4.4.2 Servlet 管理

- Tomcat 用 `Wrapper` 容器管理 Servlet；**`Wrapper` 拥有一个 Servlet 实例**，并通过 **`loadServlet` 方法实例化 Servlet**。
- **`loadServlet` 主要做两件事：创建 Servlet 的实例，并且调用 Servlet 的 `init` 方法。**

> [!warning] 启动时机（高频考点）
> 1. **默认情况下 Tomcat 在启动时不会加载你的 Servlet** —— 除非把 Servlet 的 **`loadOnStartup` 参数设置为 true**。
> 2. **虽然启动时不会创建 Servlet 实例，但是会创建 Wrapper 容器。**

**Servlet 是被谁调用的？（调用链）**

- 每个容器组件都有自己的 `Pipeline`，每个 `Pipeline` 中有一个 Valve 链，且每个容器组件有一个 **BasicValve（基础阀）**。
- **`Wrapper` 的 BasicValve 叫 `StandardWrapperValve`**。
- **`Context` 容器的 BasicValve 会调用 Wrapper 容器中 Pipeline 的第一个 Valve**，然后会调用到 **`StandardWrapperValve` 的 `invoke`**。

**`StandardWrapperValve.invoke` 的三步：**

1. **创建 Servlet 实例**；
2. **给当前请求创建一个 Filter 链**；
3. **调用这个 Filter 链**。

> [!question] 两个为什么
> **① 为什么需要给每个请求创建一个 Filter 链？**
> 因为**每个请求的请求路径都不一样，而 Filter 都有相应的路径映射**，**不是所有 Filter 都需要处理当前请求**，需要**根据请求路径选择特定的一些 Filter**。
> **② 为什么没看到调用 Servlet 的 `service` 方法？**
> 因为 **Filter 链的 `doFilter` 方法会负责调用 Servlet** —— 具体来说就是 **Filter 链中的最后一个 Filter 会负责调用 Servlet**。

#### 4.4.3 Filter 管理

- **Filter 的作用域是整个 Web 应用**，因此 **Filter 的实例是在 `Context` 容器中进行管理的** —— **`Context` 容器用 `Map` 集合来保存 Filter**。
- **Filter 链的存活期很短，它是跟每个请求对应的**：新请求来了就**动态创建一个 Filter 链**，请求处理完 Filter 链就被回收。

**Filter 链的内部结构：**

| 成员 | 说明 |
|---|---|
| **Filter 对象数组** | 该请求命中的 Filter 集合 |
| **整数变量 `pos`** | **记录当前被调用的 Filter 在数组中的位置** |
| **一个 Servlet 实例** | 因为**每个 Filter 链最后都会调到一个 Servlet** |
| `doFilter` 方法 | **Filter 链本身也实现了 `doFilter`**，直接调用内部方法 **`internalDoFilter`** |

**`internalDoFilter` 的逻辑：**

- **如果当前 Filter 的位置 `<` Filter 数组长度**（Filter 还没调完）→ 从数组**拿下一个 Filter，调用它的 `doFilter`**；
- **否则**（所有 Filter 都调到了）→ **调用 Servlet 的 `service` 方法**。

> [!warning] 链式调用是怎么推进的？（易错点）
> 方法体里**没有循环**。真正的推进机制是：
> **每个 Filter 在实现 `doFilter` 时，必须要调用 Filter 链的 `doFilter` 方法**；
> 而 **Filter 链中保存了当前 Filter 的位置，会调用下一个 Filter 的 `doFilter`** —— **这样链式调用就完成了**。
> 换言之：**Filter 自己 `doFilter` → Filter 链 `doFilter`（`internalDoFilter`）→ 下一个 Filter `doFilter` → … → 最后一个 Filter 调 Servlet `service()`。**

```mermaid
flowchart LR
    A[StandardWrapperValve.invoke] --> B[创建 FilterChain]
    B --> C[chain.doFilter → internalDoFilter]
    C --> D[Filter[0].doFilter]
    D --> C
    C --> E[Filter[1].doFilter]
    E --> C
    C -->|pos == n| F[Servlet.service]
```

#### 4.4.4 Listener 管理

**监听容器内部发生的事件，主要有两类：**

| 类型 | 例子 |
|---|---|
| ① **生命状态的变化** | Context 容器**启动和停止**、**Session 的创建和销毁** |
| ② **属性的变化** | Context 容器**某个属性值变了**、Session 的某个属性值变了、**新的请求来了**等 |

- **Tomcat 通过 Context 容器来管理这些监听器**；Context 容器**将两类事件分开管理，分别用不同的集合存放不同类型事件的监听器**。
- 剩下的事情就是**触发监听器**：比如**在 Context 容器的启动方法里，就触发了所有的 `ServletContextListener`**。

### 4.5 新特性：Tomcat 如何支持异步 Servlet

#### 4.5.1 为什么要异步 Servlet

> [!abstract] 问题
> 如果 Web 应用需要**较长的时间**处理请求（如数据库查询、等待下游服务调用返回），**Tomcat 线程一直不回收，会占用系统资源**；
> **极端情况下会导致「线程饥饿」** —— Tomcat 和 Jetty **没有更多线程来处理新的请求**。

**Servlet 3.0 引入异步 Servlet 的解法：**

**在 Web 应用里启动一个单独的线程执行耗时请求，Tomcat 线程立即返回，不再等待** —— 这样 **Tomcat 线程可以立即被回收到线程池，用来响应其他请求**。

#### 4.5.2 异步 Servlet 示例（三步）

```java
@WebServlet(urlPatterns = "/async", asyncSupported = true)   // ① 必须加 asyncSupported=true
public class AsyncServlet extends HttpServlet {
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) {
        AsyncContext ctx = req.startAsync();        // ② 拿到异步上下文，保存了请求和响应对象
        new Thread(() -> {
            // 耗时操作...
            ctx.complete();                          // ③ 处理完成通知 Tomcat
        }).start();
    }
}
```

| 步 | 动作 |
|---|---|
| ① | 通过注解注册 Servlet：除 `@WebServlet` 外**还需要加上 `asyncSupported=true`**，表明当前 Servlet 是异步 Servlet |
| ② | Web 应用调用 **Request 对象的 `startAsync` 方法**拿到异步上下文 **`AsyncContext`**（**保存了请求和响应对象**） |
| ③ | Web 应用开启新线程处理耗时操作，**处理完成后调用 `AsyncContext` 的 `complete` 方法**，告诉 Tomcat 请求已处理完成 |

> [!warning] 超时限制（必背数字）
> 异步 Servlet 虽然允许用更长时间处理请求，但**有超时限制，默认是 30 秒**。
> **如果 30 秒内请求还没处理完，Tomcat 会触发超时机制，向浏览器返回超时错误**；
> **此时如果 Web 应用再调用 `ctx.complete()`，会得到一个 `IllegalStateException` 异常。**

#### 4.5.3 异步 Servlet 原理：startAsync 做了什么

> [!note] `AsyncContext` 的作用
> `startAsync` 其实就是**创建了一个异步上下文 `AsyncContext` 对象**，作用是**保存请求的中间信息**（Request、Response 等上下文信息）。
> **为什么需要保存这些信息？** 因为 **Tomcat 的工作线程在 `Request.startAsync` 调用之后就直接结束回到线程池了，线程本身不会保存任何信息** —— 一个请求执行到一半，Web 应用正在处理，**这时 Tomcat 的工作线程没了，就需要有个缓存保存原始的 Request 和 Response 对象 —— 这个缓存就是 `AsyncContext`**。

**`startAsync` 的第二个关键任务：通知 `CoyoteAdapter` 别结束请求**

- 必须告诉 Tomcat：**当前 Servlet 处理方法返回时，不要把响应发到浏览器**（响应还没生成），**并且不能销毁 Request 和 Response 对象**（后面还要用）。
- **在 Tomcat 中负责 flush 响应数据的是 `CoyoteAdapter`，它还会销毁 Request 和 Response 对象**，因此需要通过某种机制通知它 —— 具体来说是通过**一个 Callback 的 `action` 方法**，**在里面设置 Request 对象的状态为「异步 Servlet 请求」**。

**请求的后续流转：**

1. 连接器调用 **`CoyoteAdapter.service`**，`CoyoteAdapter` 调用容器的 `service`；
2. **容器的 `service` 返回时，`CoyoteAdapter` 判断当前请求是不是异步 Servlet 请求** —— **如果是，就不会销毁 Request 和 Response 对象，也不会把响应信息发到浏览器**；
3. 当 `CoyoteAdapter.service` 返回到 **`ProtocolHandler`** 组件时，**`ProtocolHandler` 判断返回值**：**如果当前请求是异步 Servlet 请求，它会把当前 Socket 的协议处理者 `Processor` 缓存起来，将 `SocketWrapper` 对象和相应的 `Processor` 存到一个 `Map` 数据结构里**。

#### 4.5.4 异步 Servlet 原理：complete 做了什么

> [!warning] 关键约束
> `ctx.complete` 最重要的就是**把响应数据发送到浏览器**。
> **但这件事不能由 Web 应用线程直接做** —— **应该由 Tomcat 线程来做**。

**为什么？** 连接器中 `Endpoint` 检测到有请求数据到达时会创建 `SocketProcessor` 交给线程池处理 —— **Endpoint 的通信处理和具体请求处理在两个线程里运行**。

**异步场景的做法：** Web 应用调用 `ctx.complete` 时，**也可以生成一个新的 `SocketProcessor` 任务类，交给线程池处理**。对于异步 Servlet 请求，**相应的 Socket 和 Processor 都被缓存起来了，且这些对象都可以通过 Request 对象拿到**。

**调用链：**

```
ctx.complete()
  → Request.action()
      → Processor.processSocketEvent(操作码 OPEN_READ)
          → SocketWrapper.processSocket()
              → 创建 SocketProcessor 任务类 → 交给 Tomcat 线程池处理
```

#### 4.5.5 总结：什么场景适合异步 Servlet

> [!tip] 判断标准（一条即可）
> 适合的场景很多，主要看实际情况。**如果拿不准，就看一条：**
> **如果你发现 Tomcat 的线程不够了，大量线程阻塞在等待 Web 应用的处理上，而 Web 应用又没有优化空间了、确实需要长时间处理 —— 这时不妨尝试异步 Servlet。**

> [!question] 第4章自测
> 1. 热加载与热部署在「是否清 Session」「检查粒度」「实现容器」「适用环境」四点上的区别？
> 2. `ContainerBackgroundProcessor` 由谁启动、如何递归到子容器？为什么只在 Engine 启一个线程就够？
> 3. 「周期事件」是什么？`HostConfig` 监听的是什么事件？
> 4. `Context.reload()` 的五步？热加载默认开启吗？怎么开启？为什么热加载不清 Session？
> 5. `HostConfig.check()` 检查什么目录、哪两种变化？为什么热部署由 Host 实现？
> 6. 双亲委托机制的目的是什么？为什么要重写 `loadClass` 才能打破它？
> 7. 类加载器的父子关系是继承还是组合？
> 8. `WebAppClassLoader.loadClass` 的六步？第 ③ 步为什么要用 `ExtClassLoader`？
> 9. Tomcat 四级类加载器（Common/Catalina/Shared/WebApp）各自加载什么？父子/兄弟关系分别解决什么？
> 10. 为什么同名 Servlet 在两个 Web 应用里能共存？
> 11. Spring 为什么必须用线程上下文加载器？背后的 JVM 隐含规则是什么？
> 12. 为什么需要 `Wrapper` 而不是 Servlet 数组？`loadOnStartup` 的作用？
> 13. `StandardWrapperValve.invoke` 的三步？为什么每个请求都要新建一个 Filter 链？
> 14. Filter 链没有循环，链式调用靠什么推进？谁负责调 Servlet 的 `service`？
> 15. Listener 的两类事件分别是什么？由哪个容器管理？
> 16. 异步 Servlet 默认超时多少秒？超时后再 `complete()` 会怎样？
> 17. `AsyncContext` 为什么必须存在？`CoyoteAdapter` 在异步请求时哪两件事不做？
> 18. `ctx.complete()` 为什么不能直接发响应？它最终通过什么调用链把响应发出去？

## 第5章 通用组件（Logger / Manager-Session / Cluster / 性能监控 / 内存溢出 / CPU 过高）

> [!abstract] 本章主线
> 前四章讲「请求怎么进来、怎么被处理」，本章讲**支撑这些容器的通用组件**：
> 1. **Logger** —— Tomcat 默认用 **JULI**（门面 JCL + 实现 `java.util.logging`），可整体切换为 **SLF4J + Logback**；
> 2. **Manager** —— **Session** 的创建（`RequestFacade`→`Request`→`Context`→`StandardManager`）、清理（60 秒一次）、事件通知（`HttpSessionListener`）；
> 3. **Cluster** —— 节点间**组播心跳**维持成员列表 + **TCP 会话复制**（`DeltaManager` all-to-all / `BackupManager` 单备份）；
> 4. **监控与调优** —— JMX/JConsole 关键指标、JMeter 压测实验、六种 OOM、CPU 过高的定位套路。

### 5.1 Logger 组件：Tomcat 的日志框架及实战

#### 5.1.1 SLF4J 与日志框架的关系（门面模式）

> [!note] 一句话
> **SLF4J 是一个日志门面**：对外提供一套通用的日志记录 API，**而不提供具体的日志输出服务**；要实现日志输出需**集成其他日志框架**（Log4j、Logback、Log4j2 等）。
> 代码里只关注记录日志的 API（通过 SLF4J 指定的接口记日志）；**当我们需要改变系统的日志输出服务时，不用修改代码，只需要改变引入的日志输出框架 JAR 包**。

#### 5.1.2 Tomcat 默认的日志方案

- **默认情况下 Tomcat 使用自身的 `JULI` 作为 Tomcat 内部的日志处理系统**。
- **JULI 的日志门面采用了 `JCL`**；**JULI 的具体实现构建在 Java 原生日志系统 `java.util.logging` 之上**。

#### 5.1.3 Java 日志系统（java.util.logging）

Java 日志包在 **`java.util.logging`** 路径下，包含几个重要组件：

| 组件 | 职责 |
|---|---|
| **`Logger`** | 用来记录日志的类 |
| **`Handler`** | **规定日志的输出方式**，如控制台输出、写入文件 |
| **`Level`** | **定义日志的不同等级** |
| **`Formatter`** | **将日志信息格式化**，比如纯文本、XML |

#### 5.1.4 JULI

> [!warning] 为什么要重新实现（而不是直接用 JDK 日志）
> JULI 对日志的处理方式与 Java 自带的基本一致，**但 Tomcat 中可以包含多个应用，而每个应用的日志系统应该相互独立**。
> **Java 原生日志系统是每个 JVM 有一份日志配置文件，这不符合 Tomcat 多应用的场景**，所以 JULI 重新实现了一些日志接口。

##### 5.1.4.1 DirectJDKLog

- **Log 的基础实现类是 `DirectJDKLog`**，相对简单，就是**包装了一下 Java 的 `Logger` 类**。
- 但在原基础上做了一些修改，比如**修改默认的格式化方式**。

##### 5.1.4.2 LogFactory（工厂 + 单例 + ServiceLoader）

- **Log 使用工厂模式向外提供实例**；**`LogFactory` 是一个单例**。
- 可以通过 **`ServiceLoader`** 为 Log 提供**自定义的实现版本**；**如果没有配置，就默认使用 `DirectJDKLog`**。

##### 5.1.4.3 Handler：FileHandler 与 AsyncFileHandler

| Handler | 说明 |
|---|---|
| **`FileHandler`** | 可简单理解为**在特定位置写文件的工具类**，有 `open`、`write(publish)`、`close`、`flush` 等写操作常用方法，**使用了读写锁**；其中日志信息通过 **`Formatter`** 格式化 |
| **`AsyncFileHandler`** | **继承自 `FileHandler`，实现异步写操作** |

> [!note] AsyncFileHandler 的异步机制
> - **缓存存储通过阻塞双端队列 `LinkedBlockingDeque` 实现**；
> - 应用记录一条消息时，**消息先被存储到队列中**；**后台有一个专门的线程**处理队列中的消息，**取出的消息通过父类的 `publish` 方法写入相应文件**；
> - 效果：**大量日志需要写入时起到缓冲作用，防止都阻塞在写日志这个动作上**。
>
> [!warning] 注意点
> **可以为阻塞双端队列设置不同的模式**，在不同模式下对新进入的消息有不同处理方式 —— **有些模式下会直接丢弃一些日志**。

##### 5.1.4.4 Formatter（JULI 新增三个）

`Formatter` 通过 **`format` 方法**将日志记录 `LogRecord` 转化成格式化的字符串。JULI 提供三个新的 Formatter：

| Formatter | 特点 |
|---|---|
| **`OnlineFormatter`** | 基本与 Java 自带的 `SimpleFormatter` 格式相同，**不过把所有内容都写到了一行中** |
| **`VerbatimFormatter`** | **只记录日志信息，没有任何额外信息** |
| **`JdkLoggerFormatter`** | 格式化了一个**轻量级**的日志信息 |

##### 5.1.4.5 日志配置（conf/logging.properties）

**Tomcat 的日志配置文件为 Tomcat 文件夹下 `conf/logging.properties`。**

```properties
handlers = 1catalina.org.apache.juli.AsyncFileHandler, 2localhost.org.apache.juli.AsyncFileHandler, 3manager.org.apache.juli.AsyncFileHandler, 4host-manager.org.apache.juli.AsyncFileHandler, java.util.logging.ConsoleHandler
.handlers = 1catalina.org.apache.juli.AsyncFileHandler, java.util.logging.ConsoleHandler
```

> [!note] 命名规则拆解（以 `1catalina.org.apache.juli.AsyncFileHandler` 为例）
> - **数字**（1、2、3、4）：为了**区分同一个类的不同实例**；
> - **`catalina`、`localhost`、`manager`、`host-manager`**：**Tomcat 用来区分不同系统日志的标志**；
> - **后面的字符串**：表示 **Handler 具体类型**；要添加 Tomcat 服务器的自定义 Handler，**需要在字符串里添加**。

**每个 Handler 的等级、目录和文件前缀（自定义 Handler 也要在这里配详细信息）：**

```properties
1catalina.org.apache.juli.AsyncFileHandler.level = FINE
1catalina.org.apache.juli.AsyncFileHandler.directory = ${catalina.base}/logs
1catalina.org.apache.juli.AsyncFileHandler.prefix = catalina.
1catalina.org.apache.juli.AsyncFileHandler.maxDays = 90
1catalina.org.apache.juli.AsyncFileHandler.encoding = UTF-8
```

#### 5.1.5 Tomcat + SLF4J + Logback（切换实战）

**JCL vs SLF4J 的区别（绑定机制）：**

| 门面 | 绑定机制 |
|---|---|
| **`JCL`** | **运行时动态绑定** —— 在运行时动态寻找和加载日志框架实现 |
| **`SLF4J`** | **编译时静态绑定** —— 相对简单，只需要提前引入需要的日志框架 |

> [!note] Logback 定位
> **Logback 可以说是 Log4j 的进化版**，在性能和可用性方面都有所提升。

**切换步骤：**

1. 根据 Tomcat 版本，从 **`https://github.com/tomcat-slf4j-logback/tomcat-slf4j-logback/releases`** 下载所需文件；解压后会看到一个**类似于 Tomcat 目录结构的文件夹**；
2. **替换或拷贝**相应文件到 **Tomcat 的安装目录**；
3. **删除 `<Tomcat>/conf/logging.properties`**；
4. **启动 Tomcat**。

> [!warning] 易错点
> 第 3 步很关键：**不删除 `conf/logging.properties` 的话，旧的 JULI 配置仍会生效**，切换不干净。

### 5.2 Manager 组件：Tomcat 的 Session 管理机制解析

#### 5.2.0 Session 也可以交给 Spring（Spring Session 原理）

> [!note] 与特定 Web 容器解耦
> Session 管理还可以交给 **Spring** 来做，好处是**与特定的 Web 容器解耦**。
> **Spring Session 的核心原理：通过 `Filter` 拦截 Servlet 请求，将标准的 `ServletRequest` 包装一下，换成 Spring 的 Request 对象** —— 这样当我们调用 Request 对象的 `getSession` 方法时，**Spring 在背后为我们创建和管理 Session**。

#### 5.2.1 Session 的创建（调用链）

> [!abstract] 起点
> **Tomcat 中主要由每个 Context 容器内的一个 `Manager` 对象来管理 Session。默认实现类为 `StandardManager`。**

当我们调用 **`HttpServletRequest.getSession(true)`** 时（**参数 `true` 的意思是「如果当前请求还没有 Session，就创建一个新的」**），Tomcat 背后做了这些事：

| 步 | 事实 |
|---|---|
| ① | `HttpServletRequest` 是接口，**Tomcat 的实现类是 `org.apache.catalina.connector.Request`** |
| ② | **但这并不是我们拿到的 Request** —— Tomcat **为避免暴露实现细节 + 基于安全考虑**，定义了 Request 的包装类，叫作 **`RequestFacade`** |
| ③ | **`RequestFacade.getSession()` 调用的是 `Request` 类的 `getSession` 方法** |
| ④ | **`Request` 对象中持有 `Context` 容器对象**，而 **Context 容器持有 Session 管理器 `Manager`** —— 通过 Context 组件就能拿到 Manager 组件 |
| ⑤ | **最后由 Manager 组件创建 Session** |

**Manager 的继承与存储：**

- `StandardManager` 的父类叫 **`ManagerBase`**；**`createSession` 方法定义在 `ManagerBase` 中，`StandardManager` 直接重用这个方法**。
- **创建出来后 Session 会被保存到一个 `ConcurrentHashMap` 中：**

```java
protected Map<String, Session> sessions = new ConcurrentHashMap<>();
```

**Session 的具体实现：**

> [!note] `StandardSession` + `StandardSessionFacade`
> **Session 的具体实现类是 `StandardSession`**，它**同时实现了 `javax.servlet.http.HttpSession` 和 `org.apache.catalina.Session` 接口**。
> **对程序员暴露的是 `StandardSessionFacade` 外观类** —— **保证 `StandardSession` 的安全，避免程序员调用其内部方法进行不当操作**（外观模式的又一次应用，与 `RequestFacade` 一样）。

> [!warning] 语料缺失如实标注
> 本语料**未展开** `StandardManager` 的 **Session 持久化**（`FileStore` / `JDBCStore`，即 `StandardManager` 的 `doLoad`/`doUnload`、重启恢复 Session 的细节），也**未涉及 `PersistentManager`**。复习时需另行补充。

#### 5.2.2 Session 的清理（60 秒一次）

- 容器组件会开启一个 **`ContainerBackgroundProcessor`** 后台线程，调用自己以及子容器的 **`backgroundProcess`** 进行后台逻辑处理。
- **和 `Lifecycle` 一样，这个动作也具有传递性** —— 子容器还会把该动作传递给自己的子容器。
- **`StandardContext` 重写了 `backgroundProcess`**，它会**调用 `StandardManager` 的 `backgroundProcess`** 进而完成 Session 清理。

> [!warning] 两个数字（高频考点）
> 1. **`backgroundProcess` 由 Tomcat 后台线程调用，默认是每隔 10 秒调用一次**；
> 2. 但 **Session 清理动作不能太频繁**（需要遍历 Session 列表，耗费 CPU），所以**在 `backgroundProcess` 方法中做了取模处理：`backgroundProcess` 调用 6 次，才执行一次 Session 清理** —— 即 **Session 清理每 60 秒执行一次**。

计算：$10\text{s} \times 6 = 60\text{s}$

#### 5.2.3 Session 事件通知（HttpSessionListener）

- 按 Servlet 规范，**Session 生命周期过程中要将事件通知监听者**；Servlet 规范定义了 Session 的监听器接口（**`HttpSessionListener`**，含 `sessionCreated` / `sessionDestroyed`，**两个方法的参数都是 `HttpSessionEvent`**）。
- Tomcat 需要**先创建 `HttpSessionEvent` 对象**，然后**遍历 Context 内部的 `LifecycleListener`，判断是否为 `HttpSessionListener` 实例**，是则调用其 **`sessionCreated`** 方法进行事件通知。
- **这些事情都是在 Session 的 `setId` 方法中完成的** —— 即 **Session 一拿到 id 就触发创建事件**。

#### 5.2.4 总结

> [!note] 三条结论
> 1. Servlet 规范定义了 `HttpServletRequest` 和 `HttpSession` 接口，Tomcat 实现了它们，**但具体实现细节并没有暴露给开发者，因此定义了两个包装类：`RequestFacade` 和 `StandardSessionFacade`**。
> 2. **Tomcat 通过 `Manager` 管理 Session，默认实现是 `StandardManager`。**
> 3. **`StandardContext` 持有 `StandardManager` 的实例，并存放了 `HttpSessionListener` 集合；Session 在创建和销毁时会通知监听器。**

### 5.3 Cluster 组件：Tomcat 的集群通信原理

#### 5.3.1 集群中保持数据一致性的两种基本方式

| 方式 | 说明 |
|---|---|
| ① **集中式** | **把所有 Session 数据放到一台服务器或一个数据库中**，集群中所有节点通过访问这台 Session 服务器获取数据 |
| ② **同步拷贝（节点间复制）** | 在集群节点间进行 Session 数据同步拷贝，又分两种策略：<br>**a. 将一个节点的 Session 拷贝到集群中其他所有节点**<br>**b. 只将一个节点上的 Session 数据拷贝到另一个备份节点** |

> [!note] **对于 Tomcat 的 Session 管理来说，这两种方式都支持。**

#### 5.3.2 集群通信原理：组播（Multicast）

**Tomcat 通过组播（Multicast）实现成员管理：**

| 要素 | 默认值 / 行为 |
|---|---|
| 心跳 | **每一个 Tomcat 节点在启动时和运行时都会周期性发送组播心跳包，默认周期 500 毫秒** |
| 监听 | **同一个集群内的节点都在相同的组播地址和端口监听这些信息** |
| 故障判定 | **在一定时间内（默认 3 秒）不发送组播报文的节点会被认为已经崩溃，会从集群中删去** |
| 结果 | 通过组播，**集群中每个成员都能维护一个集群成员列表** |

#### 5.3.3 集群通信配置

- 有了成员列表，**集群中的节点就能通过 TCP 连接向其他节点传输 Session 数据**。
- **Tomcat 通过 `SimpleTcpCluster` 类来进行会话复制（In-Memory Replication）**。
- **开启集群功能：只需要将 `server.xml` 里 `<Cluster className="org.apache.catalina.ha.tcp.SimpleTcpCluster"/>` 这一行的注释去掉就行**（Tomcat 已设置很多默认参数）。

**两种 Session 管理组件：**

| 组件 | 工作方式 | 适用场景 |
|---|---|---|
| **`DeltaManager`**（默认） | **all-to-all**：集群中的节点**把 Session 数据向所有其他节点拷贝**，**不管其他节点是否部署了当前应用** | **集群节点数比较少时（比如少于 4 个）是不不错的选择**；Session 在各节点都有备份，**任何节点崩溃都不影响整体，可靠性高** |
| **`BackupManager`** | **只向一个备份节点拷贝数据** | **节点数比较多时**（all-to-all 的**数据拷贝开销成指数级增长**）；**只要这俩节点不同时崩溃，Session 数据就不会丢失** |

> [!warning] 部署注意事项
> - **一台服务器部署多个节点时需要修改 `Receiver` 的侦听端口**；
> - **为了在节点间高效拷贝数据，所有 Tomcat 节点最好采用相同的配置。**

#### 5.3.4 集群工作过程（Tomcat A + Tomcat B 时间线）

| # | 事件 | 关键行为 |
|---|---|---|
| ① | **Tomcat A 启动** | Host 对象被创建时，一个 **`Cluster` 组件（默认 `SimpleTcpCluster`）被关联到这个 Host**；**当某个应用在 `web.xml` 中设置了 `Distributable` 时**，Tomcat 为此应用的上下文创建 **`DeltaManager`**；`SimpleTcpCluster` 启动 **Membership 服务**和 **Replication 服务** |
| ② | **Tomcat B 启动（A 之后）** | 先做与 A 一样的操作；然后 `SimpleTcpCluster` 建立由 A、B 组成的 **Membership**；**B 向 A 请求 Session 数据**；**如果 A 没响应，B 会在 60 秒后 time out**；**在 Session 数据拷贝完成之前 B 不会接收浏览器的请求** |
| ③ | **A 接收请求，创建 Session 1** | A 响应客户请求，**在把结果发回客户端之前，`ReplicationValve` 会拦截当前请求**（若 Filter 中配置了不需拦截的请求类型则跳过，**默认拦截所有请求**）；发现当前请求**更新了 Session**，就调用 Replication 服务建立 TCP 连接，把 Session 拷贝到 Membership 列表中的其他节点（B）。**拷贝时，所有保存在当前 Session 中的可序列化对象都会被拷贝，而不仅仅是发生更新的部分** |
| ④ | **A 崩溃** | B 被告知 A 已退出集群，**把 A 从自己的 Membership 列表中删除**；**B 的 Session 更新时不再往 A 拷贝**；**负载均衡器把后续 HTTP 请求全部转发给 B**；**此过程中所有 Session 数据不会丢失** |
| ⑤ | **B 接收本应发往 A 的请求** | B 正常响应，**因为 B 保存了 A 的所有 Session 数据** |
| ⑥ | **A 重新启动** | 按步骤 ①② 启动，加入集群，**从 B 拷贝所有 Session 数据**，拷贝完成后开始接收请求 |
| ⑦ | **A 上 Session 1 被用户注销** | 注意：**这里的失效并非因为超时，而是应用程序执行了注销操作（如用户登出）**。**A 向 B 发送一个 `Session 1 Expired` 消息，B 收到后也会把 Session 1 设为失效** |
| ⑧ | **B 收到新请求，创建 Session 2** | 同理，这个新 Session 也会被拷贝到 A |
| ⑨ | **A 上的 Session 2 过期** | **因超时引起的 Session 失效，A 无需通知 B** —— B 同样知道 Session 2 已超时 |

> [!warning] 最重要的运维红线
> **对于 Tomcat 集群有一点非常重要：所有节点的操作系统时间必须一致。**
> 否则会出现**某个节点 Session 已过期，而另一节点此 Session 仍处于活动状态**的现象（因为超时失效不广播，各节点自行按时间判断）。

> [!info] 建议复习原书图表：第5章 - Tomcat 集群工作过程时序图（A/B 双节点 9 步）
> 核心结论：**主动注销要广播 Expired 消息，超时失效不广播** —— 这一差异直接导致「节点间时钟必须同步」的硬性要求。

#### 5.3.5 总结

| 节点规模 | 推荐组件 | 理由 |
|---|---|---|
| **节点少** | **`DeltaManager`** | Session 在各节点都有备份，**任一节点崩溃都不影响整体，可靠性高** |
| **节点多** | **`BackupManager`** | 一个节点的 Session 只拷到另一个节点，**拷贝开销少**；**只要这两个节点不同时崩溃，Session 数据就不会丢失** |

### 5.4 如何监控 Tomcat 的性能？

#### 5.4.1 Tomcat 的关键指标

| 类别 | 指标 |
|---|---|
| **业务指标（最关心）** | **吞吐量、响应时间、错误数** |
| **系统资源指标** | **线程池、CPU、JVM 内存** |

> [!note] 二者关系
> **当某个资源出现瓶颈就会影响前面的业务指标**。

**JMX 的作用：** Tomcat 可以通过 **JMX** 将上述指标暴露出来。**JMX 使用管理 MBean 来监控业务资源** —— **这些 MBean 在 JMX MBean 服务器上注册，代表 JVM 中运行的应用程序或服务**；**每个 MBean 都有一个属性列表**；**JMX 客户端可以连接到 MBean Server 读写 MBean 的属性值**。

#### 5.4.2 通过 JConsole 监控 Tomcat

**开启 JMX 远程监听端口：** 在 Tomcat 的 `bin` 目录下新建 **`setenv.sh`**（Windows 为 **`setenv.bat`**），输入 JVM 参数；**重启 Tomcat 后 JMX 监听端口 9001 就开启**，再用 JConsole 连接该端口。

##### 5.4.2.1 吞吐量、响应时间、错误数

- 在 **MBeans 标签页**下选择 **`GlobalRequestProcessor`**，这里有 Tomcat 请求处理的统计信息。
- 展开 **`http-nio-8080`** 可看到该连接器上的统计信息：

| 属性 | 含义 |
|---|---|
| **`maxTime`** | **最长的响应时间** |
| **`processingTime`** | **平均响应时间** |
| **`requestCount`** | **吞吐量** |
| **`errorCount`** | **错误数** |

##### 5.4.2.2 线程池

- 选择「**线程**」标签页，可看到当前 Tomcat 进程中有多少线程：**左下方是线程列表，右边是线程的运行栈**。
- **如果大量线程阻塞，通过观察线程栈能看到线程阻塞在哪个函数** —— **可能是 I/O 等待，或者是死锁**。

##### 5.4.2.3 CPU

- 主界面可找到 CPU 使用率指标。
- **注意：这里的 CPU 使用率指的是 Tomcat 进程占用的 CPU，不是主机总的 CPU 使用率。**

##### 5.4.2.4 JVM 内存

- 「内存」标签页可看到 Tomcat 进程的 JVM 内存使用情况，还可查看各内存区域：**大的层面分堆区和非堆区；堆区里分为 Eden、Survivor 和 Old**。
- 选择「**VM Summary**」标签可看到虚拟机内的详细信息。

#### 5.4.3 实战案例：JMeter 压测 + JConsole 观察

**实验设计：**

| 步骤 | 做法 |
|---|---|
| ① 造一个慢接口 | 创建 Web 应用，**根据传入的参数 `latency` 休眠相应秒数**，模拟访问下游服务的延迟 |
| ② Spring Boot 程序 | 加一个 `RestController`，**读取 URL 传来的 `seconds` 参数，先休眠相应秒数再返回** —— 这样客户端压测工具能控制服务端延迟 |
| ③ 加大最大线程数 | 在 **`application.properties`** 中加入配置（加大 Tomcat 的 `maxThreads`） |
| ④ JMeter 压测 | **压测线程数设为 100**；**客户端 Timeout 设置为 1000 毫秒** —— 因为 **JMeter 测试线程在收到响应前不会发出下一次请求**，加了 Timeout 才能**按固定吞吐量**向 Tomcat 发送请求 |
| ⑤ 三阶段 | **第一阶段服务端休眠 2 秒 → 暂停 → 第二阶段 4 秒 → 第三阶段 6 秒** |

**观测结果（必背数字）：**

| 阶段 | Tomcat 线程数 | 推算依据 |
|---|---|---|
| 压测开始前 | **约 40** | 基线 |
| 阶段一（休眠 2s） | **约 250** | **JMeter 每秒发 100 个请求，每个请求休眠 2 秒 → 需要 200 个工作线程**；再加 Tomcat 处理网络通信和后台任务的其他线程 → 总数约 250 |
| 阶段一暂停后 | **回落到 40** | **线程池会回收空闲线程** |
| 阶段二（休眠 4s） | **约 420** | 每个请求休眠 4 秒 |
| 阶段三（休眠 6s） | **约 620** | 每个请求休眠 6 秒 |

**CPU 与内存：**

- **CPU：三个阶段峰值始终比较稳定** —— 因为 **JMeter 控制了总体吞吐量，服务端处理这些请求消耗的 CPU 基本一样**。
- **内存：各阶段略有增加** —— 因为**线程数增加了，创建线程也要消耗内存**。

> [!abstract] 本章最重要的实战结论
> **对于一个 Web 应用来说，下游服务的延迟越大，Tomcat 所需要的线程数越多，但是 CPU 保持稳定。**
> **所以：如果你在实际工作中碰到「线程数飙升但 CPU 没有增加」的情况，你需要怀疑 —— 你的 Web 应用所依赖的下游服务是不是出了问题，响应时间是否变长了。**

> [!info] 建议复习原书图表：第5章 - JMeter 三阶段压测下线程数/CPU/内存曲线图
> 核心结论：**线程数随下游延迟线性增长（200→400→600），而 CPU 曲线基本持平** —— 这条反差就是判断「下游变慢」而非「流量变高」的依据。

### 5.5 Tomcat 内存溢出的原因分析及调优

#### 5.5.1 java.lang.OutOfMemoryError: Java heap space

**三种可能原因：**

| 原因 | 说明 | 解法 |
|---|---|---|
| ① **内存泄漏** | Java 应用程序**一直持有 Java 对象的引用，导致对象无法被 GC 回收**，比如**对象池和内存池中的对象无法被 GC 回收** | 定位泄漏点（见 5.5.7） |
| ② **配置问题** | 通过 JVM 参数指定的堆大小（或未指定的默认大小）**对应用程序来说不够** | **通过 JVM 参数加大堆的大小** |
| ③ **`finalize` 方法过度使用** | 想在类实例被 GC 前执行逻辑（如清理资源）而定义 `finalize` → **JVM GC 不会立即回收这些对象，而是把对象实例添加到 `java.lang.ref.Finalizer.ReferenceQueue` 队列**，执行 `finalize` 后才回收。**`Finalizer` 线程与主线程竞争 CPU 但优先级低，处理速度跟不上主线程创建对象的速度** → 队列对象越来越多 → 最终 OOM | **尽量不要给 Java 类定义 `finalize` 方法** |

#### 5.5.2 java.lang.OutOfMemoryError: GC overhead limit exceeded

- **原因：垃圾收集器一直在运行，但 GC 效率很低** —— 如 **Java 进程花费超过 98% 的 CPU 时间来进行一次 GC，但回收的内存少于 2% 的 JVM 堆，并且连续 5 次 GC 都是这种情况**，就抛出该 OOM。
- **解法：** 查看 GC 日志或生成 **Heap Dump** 确认是否内存泄漏；**不是泄漏则考虑增加 Java 堆大小**。
- 也可以通过参数 **`-XX:-UseGCOverheadLimit`** 告诉 JVM 无论如何不要抛这个异常 —— **但并不推荐，因为这只是延迟了 OOM 的出现**。

#### 5.5.3 java.lang.OutOfMemoryError: Requested array size exceeds VM limit

- 原因：**「请求的数组大小超过 JVM 限制」** —— 应用程序尝试分配一个超大数组。
- 例子：**应用程序尝试分配 512MB 的数组，但最大堆大小为 256MB**，则抛出该 OOM。
- 定性：**通常是配置问题（JVM 堆太小），或者是应用程序 Bug**（如错误计算数组大小，导致尝试创建 1GB 的数组）。

#### 5.5.4 java.lang.OutOfMemoryError: MetaSpace

- **JVM 元空间的内存分配在本地内存中，但大小受参数 `MaxMetaSpaceSize` 限制**；
- **当元空间大小超过 `MaxMetaSpaceSize` 时，JVM 抛出带有 `MetaSpace` 字样的 OOM**；
- **解法：加大 `MaxMetaSpaceSize` 参数的值。**

#### 5.5.5 java.lang.OutOfMemoryError: Request size bytes for reason. Out of swap space

- 触发条件：**本地堆内存分配失败或本地内存快要耗尽**时，Java HotSpot VM 代码抛出此异常；
- VM 会触发**「致命错误处理机制」**，生成**「致命错误」日志文件**，其中包含**崩溃时线程、进程和操作系统的有用信息**；
- 排查方法：**根据 JVM 错误信息诊断**；或使用操作系统提供的 **DTrace** 工具**跟踪系统调用**，看什么样的程序代码在不断分配本地内存。

#### 5.5.6 java.lang.OutOfMemoryError: Unable to create native threads

**抛出过程：**

1. Java 程序向 JVM 请求创建一个新的 Java 线程；
2. **JVM 本地代码（Native Code）代理该请求，调用操作系统 API 创建操作系统级别的线程 Native Thread**；
3. 操作系统尝试创建新的 Native Thread，**需要同时分配一些内存给该线程** —— **每一个 Native Thread 都有一个线程栈，线程栈大小由 JVM 参数 `-Xss` 决定**；
4. 由于各种原因，**操作系统创建新线程可能失败**；
5. JVM 抛出 `Unable to create new native thread` 错误。

**四个导致线程创建失败的因素：**

| # | 因素 | 细节 |
|---|---|---|
| ① | **内存大小限制** | Java 创建线程需要消耗栈空间，由 **`-Xss`** 指定。**栈空间过小可能导致 `StackOverflowError`（尤其递归调用）；栈空间过大则占用过多内存**。对 **32 位 Java 应用，用户进程空间 4GB、内核占 1GB、用户空间剩 3GB**，因此能创建的线程数大致可通过该公式算出。<br>**64 位应用虚拟进程空间近乎无限大，不会因为线程栈过大而耗尽虚拟地址空间**；但 **64 位 Java 进程能分配的最大内存数仍受物理内存大小限制** |
| ② | **`ulimit` 限制** | Linux 下执行 **`ulimit -a`** 可看到各种资源限制；其中 **「max user processes」就是一个进程能创建的最大线程数**，可修改该参数 |
| ③ | **`sys.kernel.threads-max`** | **限制操作系统全局的线程数**（示例中当前系统能创建的总线程数是 **63752**）；调整方法：在 **`/etc/sysctl.conf`** 中加入 **`sys.kernel.threads-max = 999999`** |
| ④ | **`sys.kernel.pid_max`** | **系统全局 PID 号数值的限制** —— 每个线程都有 ID，**ID 值超过这个数线程就会创建失败**；同样在 `/etc/sysctl.conf` 中加大：**`sys.kernel.pid_max = 999999`** |

#### 5.5.7 内存泄漏定位实战（工具链）

**实验：** 创建一个 Web 应用，**不断 `new` 新对象放到一个 `List` 中**，模拟内存泄漏。

| 步 | 工具 | 做法与结论 |
|---|---|---|
| ① | **`verbosegc`** | 运行程序并打开 `verbosegc`，**把 GC 日志输出到 `gc.log` 文件** |
| ② | **`jstat`** | `jstat` 观察 GC 过程（示例中 **94223 是进程 ID，2000 表示每隔 2 秒执行一次，1000 表示持续执行 1000 次**）。**`verbosegc` 参数对程序影响比较小，很适合在生产环境现场使用** |
| ③ | **GCViewer** | 打开 `gc.log`：**红色线 = 年老代占用内存（一直在增加）；黑色竖线 = 一次 Full GC**。后期 **JVM 频繁 Full GC 但年老代内存没有降下来 —— 这是典型的内存泄漏特征** |
| ④ | **`jmap`** | 生成 **Heap Dump** |
| ⑤ | **Eclipse Memory Analyzer（MAT）** | 打开 Dump 文件做泄漏分析 —— **发现 JVM 内存中有一个长度为 4000 万的 List，至此找到泄漏点** |

**`jstat` 输出列含义：**

| 列 | 含义 |
|---|---|
| `S0C` / `S1C` | 第一个 / 第二个 **Survivor 区总的大小** |
| `S0U` / `S1U` | 第一个 / 第二个 **Survivor 区已使用内存大小** |
| `E` / `O` / `M` | **Eden / Old / Metadata** |
| `YGC` / `YGCT` | 原文表述为「YGC 表示 Minor GC 的总时间，YGCT 表示 Minor GC 的次数」—— **注意：按 JDK 惯例应为 `YGC` = 次数、`YGCT` = 总时间，原文此处两项含义疑似对调，如实标注** |
| `FGC` | **Full GC**（次数） |

> [!warning] 原文矛盾标注
> 上表 `YGC` / `YGCT` 两项的解释与 JDK 官方文档相反（`jstat` 中 `YGC` 为 young GC **次数**，`YGCT` 为 young GC **总耗时**）。**原文此处疑为笔误，不做圆场。**

### 5.6 Tomcat 进程占用 CPU 过高怎么办？

#### 5.6.1 解决思路

> [!tip] 两个要点
> 1. **「CPU 使用率过高」隐含一个基准值** —— 比如 **JVM 在峰值负载下的平均 CPU 利用率为 40%，如果飙到 80% 就可以认为不正常**。
> 2. **最重要的是找到哪些线程在消耗 CPU，通过线程栈定位到问题代码**；**如果没有找到个别线程的 CPU 使用率特别高，要怀疑是不是线程上下文切换导致了 CPU 使用率过高。**

##### 5.6.1.1 定位高 CPU 使用率的线程和代码（四步）

**实验：** 模拟程序在线程池中创建 **4096 个线程**；Linux 下启动时**把线程栈大小指定为 256KB**（**操作系统默认值 8192KB 过大**，因为要创建 4096 个线程）。

| 步 | 命令/动作 | 结果 |
|---|---|---|
| ① | **`top`** | 看到 **Java 进程 CPU 使用率达到 262.3%，进程 ID 是 4361** |
| ② | **`top -H -p 4361`** | 精细化查看该 Java 进程内各线程的 CPU：发现名为 **`scheduling-1` 的线程占用较多 CPU，达 42.5%** |
| ③ | **`jstack`** 生成线程快照（可写入文件，如 `4361.log`） | — |
| ④ | 在快照中定位 `scheduling-1` 线程 | 从线程栈看到 **`AbstractExecutorService.submit`** 函数调用 —— **说明它是 Spring Boot 启动的周期性任务线程，向线程池中提交任务，该线程消耗了大量 CPU** |

##### 5.6.1.2 进一步分析上下文切换开销

> [!question] 疑点
> Java 进程占用 **262.3%** CPU，而 `scheduling-1` 线程只占 **42.5%** —— **剩下的约 220% 被谁占了？**

**排查过程：**

1. `top -H -p 4361` 的线程列表里还有许多名为 **`pool-1-thread-x`** 的线程 —— **单个 CPU 使用率不高但数量多**，这些是线程池中干活的线程；
2. 看 `jstack` 输出：**这些线程基本都处于 `WAITING` 状态** —— **等待在 `getTask` 方法调用上**（尝试从线程池队列取任务，**队列为空，于是通过 `LockSupport.park` 进入 Waiting 状态**）；
3. 统计 `pool-1-thread-x` 的数量：**结果是 4096，正好跟线程池中的线程数相等**；
4. 于是**怀疑 CPU 上下文切换开销**（线程数太多）；
5. 用 **`vmstat`** 查看操作系统层面的线程上下文切换活动：**`cs` 栏 = 线程上下文切换次数，`in` = CPU 中断次数 —— 两个数字都非常高**，基本证实猜测；
6. **停止 Spring Boot 测试程序后再次运行 `vmstat`，`in` 和 `cs` 都大幅下降** —— 证实引起上下文切换开销的 Java 进程正是 **4361**。

> [!warning] Blocking 与 Waiting 的区别（高频易错点）
> | 状态 | 含义 |
> |---|---|
> | **Blocking** | 一个线程**因为等待临界区的锁**（`Lock` 或 `synchronized`）而被阻塞 —— **处于这个状态的线程还没有拿到锁** |
> | **Waiting** | 一个线程**拿到了锁，但需要等待其他线程执行某些操作**：调用了 **`Object.wait`、`Thread.join` 或 `LockSupport.park`** 时进入。<br>细节：**进入 Waiting 状态前，操作系统层面会自动释放锁**；**当等待条件满足，外部调用 `Object.notify` 或 `LockSupport.unpark`，线程会重新竞争锁，成功获得锁后才能进入 Runnable 状态继续执行** |

#### 5.6.2 总结（CPU 过高排查套路）

1. **先定位是哪个进程**导致 CPU 过高；
2. 再用 **`top -H -p pid`** **定位到具体线程**；
3. 用 **`jstack`** 查看**线程的状态、线程个数**：**如果线程数过多，可以怀疑是线程上下文切换的开销**；
4. 用 **`vmstat`** 和 **`pidstat`** 这两个工具**确认上下文切换**开销。

> [!question] 第5章自测
> 1. JULI 的日志门面和具体实现分别是什么？为什么 Tomcat 不能直接用 JDK 原生日志？
> 2. `AsyncFileHandler` 用什么队列做缓冲？有什么风险？
> 3. `logging.properties` 里 `1catalina.org.apache.juli.AsyncFileHandler` 的三段分别代表什么？
> 4. JCL 与 SLF4J 的绑定机制区别？切换到 SLF4J+Logback 的关键一步是什么？
> 5. Session 创建链：`RequestFacade` → `Request` → ? → `Manager` → `StandardManager`，Session 存在什么容器里？
> 6. `StandardSession` 实现了哪两个接口？对外暴露的包装类叫什么？为什么需要它？
> 7. `backgroundProcess` 多久调用一次？Session 清理多久一次？为什么取模？
> 8. Session 创建事件在哪个方法里触发？如何通知监听器？
> 9. Tomcat 集群维持成员列表的机制与两个默认时间数值？
> 10. `DeltaManager` 与 `BackupManager` 的工作方式与适用规模？
> 11. `ReplicationValve` 在什么时候拦截请求？拷贝的是「增量」还是「全部可序列化对象」？
> 12. 主动注销导致的 Session 失效与超时失效，在集群中的通知行为有何不同？由此得出什么运维要求？
> 13. JMX 里 `maxTime`/`processingTime`/`requestCount`/`errorCount` 各是什么指标？
> 14. 压测实验中，下游延迟 2s/4s/6s 时 Tomcat 线程数分别是多少？CPU 为何稳定？由此得出什么排查经验？
> 15. `Java heap space` OOM 的三种原因？`finalize` 为什么会导致 OOM？
> 16. `GC overhead limit exceeded` 的判定条件（98%/2%/5 次）？
> 17. `Unable to create native threads` 的四个限制因素？
> 18. 内存泄漏定位的工具链顺序？GCViewer 图中什么现象是内存泄漏特征？
> 19. `Blocking` 与 `Waiting` 的区别？`pool-1-thread-x` 为什么是 Waiting？
> 20. CPU 过高排查的四步套路与用到的命令？

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 为什么 HTTP 服务器不能直接 `if else` 调业务类？`Servlet` 接口到底是「谁跟谁」之间的接口？
> 2. Tomcat 的两大核心组件各解决什么问题？它们之间通过什么对象通信？`Service` 组件的意义是什么？
> 3. Tomcat 支持哪些 I/O 模型和哪些应用层协议？（BIO 在哪个版本被移除？）
> 4. `Endpoint` / `Processor` / `Adapter` 的职责与抽象层次？`ProtocolHandler` 封装了哪两个变化点？`CoyoteAdapter` 用的是什么设计模式、为什么必须有它？
> 5. 四层容器 `Engine`/`Host`/`Context`/`Wrapper` 分别代表什么？`ContainerBase` 用什么数据结构保存子容器？`Server` 用什么保存 Service、如何扩容？
> 6. 一个 URL 定位到 Servlet 的四步，分别依据端口/域名/路径/映射中的哪一个？
> 7. `Pipeline` 有没有 `invoke` 方法？调用链由谁推进？`BasicValve` 的作用？`Valve` 与 `Filter` 的两点区别？
> 8. `LifecycleBase.init()` 的四步？`xxxInternal()` 后缀体现了什么模式？监听器有哪两种注册来源？举出 `MemoryLeakTrackingListener`。
> 9. 启动链 `Bootstrap → Catalina → Server → Service → Connector/Engine` 各做什么？`Catalina` 注册的关闭钩子是干什么的？`Server.await()` 监听哪个端口、收到什么字符串会关闭？
> 10. `StandardService` 的启动顺序（Engine → Mapper/MapperListener → Connector）及原因？停止顺序呢？
> 11. `NioEndpoint` 的 5 个组件？`LimitLatch` 默认最大连接数？达到上限后操作系统还收不收连接？`acceptCount` 默认多少、控制的是什么队列？
> 12. `LimitLatch` 如何用 AQS 实现（`Sync` 重写哪两个方法）？Acceptor 与 Poller 之间如何通信？`ServerSocketChannel` 是阻塞还是非阻塞？
> 13. `Http11Processor` 为什么不直接读 Channel？`SocketWrapper` 屏蔽了什么差异？
> 14. `Nio2Endpoint` 与 `NioEndpoint` 最明显的不同是什么、为什么？「两次 read」分别由谁发起、连接状态保存在哪？
> 15. APR 为什么在 TLS 等场景比 Java NIO 快？`deferAccept`/`TCP_DEFER_ACCEPT` 的作用？为什么 Java 不提供该参数？
> 16. `HeapByteBuffer` vs `DirectByteBuffer`：拷贝次数、GC 与地址失效的关系？三种 Endpoint 各用哪种？为什么 Nio/Nio2 不用 Direct？
> 17. `sendfile(socket, file, len)` 把拷贝次数从几次降到几次？关键机制是什么？
> 18. Tomcat 线程池与 JDK 原生 `ThreadPoolExecutor` 在 `execute` 流程上的唯一区别？为什么 `TaskQueue` 要重写 `offer()`、`submittedCount` 是什么？
> 19. 四个关键参数 `maxThreads` / `minSpareThreads` / `acceptCount` / `maxConnections`（以及 `maxQueueSize` 默认值）分别卡在哪一层？
> 20. WebSocket 握手用了哪两个 HTTP 头？为什么用 frame 传输？SCI 类名与 `@HandlesTypes` 里的三个类？为什么不能用 `HttpProcessor`、被替换成什么 Processor？
> 21. Jetty 四种 `ExecutionStrategy` 的区别？`EatWhatYouKill` 存在的理由？Jetty 与 Tomcat 在线程池与 `Service` 概念上的区别？
> 22. Jetty Handler 的三种类型？`WebAppContext` / `ServletHandler` 分别对应 Tomcat 的什么组件？
> 23. `SynchronizedStack` 为什么不用 `ConcurrentLinkedQueue`？`ByteBufferPool` 的桶 + `ConcurrentLinkedDeque` 机制？对象池使用的四条纪律？
> 24. 什么是「延迟解析」？调用 `service` 时请求体有没有被读取？什么时候才读？
> 25. 热加载与热部署在「是否清 Session」「检查粒度」「实现容器」「适用环境」上的区别？`Context.reload()` 五步？热加载默认开关与开启方式？
> 26. `WebAppClassLoader.loadClass` 六步？第 ③ 步为什么用 `ExtClassLoader`？四级类加载器（Common/Catalina/Shared/WebApp）各自加载什么、父子/兄弟关系解决什么？Spring 为什么必须用线程上下文加载器？
> 27. 为什么需要 `Wrapper` 而不是 Servlet 数组？`loadOnStartup` 的作用？`StandardWrapperValve.invoke` 三步？Filter 链没有循环，靠什么推进、谁调 `service`？
> 28. 异步 Servlet 默认超时多少秒？超时后再 `complete()` 会怎样？`AsyncContext` 为什么必须存在？`CoyoteAdapter` 在异步请求时哪两件事不做？
> 29. Session 创建链与存储容器？`StandardSession` 实现哪两个接口、对外包装类叫什么？`backgroundProcess` 多久一次、Session 清理多久一次？
> 30. 集群维持成员列表的机制与两个默认数值？`DeltaManager` vs `BackupManager`？「超时失效不广播」带来的运维红线是什么？
> 31. JMX 中 `maxTime`/`processingTime`/`requestCount`/`errorCount` 的含义？压测实验里 2s/4s/6s 延迟对应的线程数？「线程飙升但 CPU 不涨」说明什么？
> 32. 六种 OOM 各自的成因与解法？`Unable to create native threads` 的四个限制因素？
> 33. `Blocking` 与 `Waiting` 的区别？CPU 过高排查的四步套路与命令？

## 相关笔记

- **Servlet容器**
- [[Servlet]]
- **连接器**
- [[NIO]]
- **NIO2**
- **APR**
- **Lifecycle**
- **Pipeline**
- **Valve**
- **线程池**
- **类加载器**
- **Session**
- **Session复制**
- **对象池**
- **WebSocket**
- **异步Servlet**
- **JMX**
- **Jetty**
- **Tomcat**
- **零拷贝**
- **热部署**
- **HTTP协议解析**

