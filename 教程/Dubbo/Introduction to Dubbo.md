---
title: "Introduction to Dubbo"
source: "27d9295f6d462383.txt"
author: ""
tags:
  - Java/RPC
  - 微服务/服务治理
  - Dubbo
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 1857
---

# Introduction to Dubbo

> [!abstract] 全文主线
> 一篇 [[Dubbo]] 入门教程，主线是**"定位 → 架构 → 依赖 → 起服务 → 协议 → 缓存 → 集群"**：
> **开源 RPC + 微服务框架 → Provider / Consumer / Registry / Monitor 四角色 → 依赖 → Multicast/Simple 两种注册中心 → 7 种协议 → 结果缓存 → 负载均衡与容错**。
> 一句话定位：Dubbo 是一个**开源 [[RPC]] 和微服务框架**，它**可以进行服务治理，并且能让一个 monolith application（单体应用）快速重构为分布式架构**。

> [!warning] 语料说明
> 语料为纯文本大纲，**所有代码块（Maven 坐标、XML 配置、Java API 配置）在抽取中丢失**（保留了少量关键数值：`127.0.0.1:20880`、`multicast://224.1.1.1:9090`、`< 100K`、睡眠 `5 秒`）。
> 凡为便于复习补出的坐标 / 配置 / API，统一置于 `> [!note] 补充` 块中，不与原文混淆。

> [!tip] 复习建议
> 三个必背：**① 四角色中 Registry 与 Monitor 是可选的，但直连会牺牲稳定性；② `dubbo` 协议 = 长连接 + NIO + 非阻塞，<100K 数据包高效；③ 7 种负载均衡/容错策略的名字与语义**。

## 目录概览

| 编号 | 小节 | 关键词 |
|---|---|---|
| 1 | 概述 | RPC + 微服务框架、服务治理、单体转分布式 |
| 2 | Architecture | Provider / Consumer / Registry / Monitor、持久连接 |
| 3 | Maven Dependency | 依赖 |
| 4.1-4.3 | Multicast Registry | Provider / Service Registration / Consumer |
| 4.4 | Simple Registry | `SimpleRegistryService`、不建议生产使用 |
| 4.5 | Java Configuration | Java API / property / 注解 |
| 5 | Protocol Support | dubbo / RMI / hessian / HTTP / web service / thrift / memcached / redis |
| 6 | Result Caching | consumer 端缓存、`cache` 属性 |
| 7.1 | Load Balancing | 负载均衡策略、快慢 provider 实验 |
| 7.2 | Fault Tolerance | 容错策略、fail-over |

---

## 1. 概述

- **[[Dubbo]] 是一个开源 RPC 和微服务框架**。
- **它可以进行服务治理（service governance）**。
- **能让一个 monolith application（单体应用）快速重构为一个分布式架构**。

> [!note] 核心结论
> Dubbo 的双重身份：**RPC 框架**（解决"怎么调用远程方法"）+ **服务治理**（解决"服务在哪、挂了怎么办、流量怎么分"）。
> 后半句解释了它的典型用途：**不是重新写一套系统，而是把已有单体里的模块逐步拆出去**——先从本地调用换成远程调用，再谈集群与治理。

## 2. Architecture

原文要点：

1. **Provider 和 registry 之间的连接是持久性的**，**因此当 service provider down（宕机）时，registry 可以感知到**。
2. **Registry 和 monitor 这两个组件是可选的**。
3. **Consumer 可直接连接 service provider**，**但是这样整个系统的稳定性会受影响**。

> [!note] 核心考点：四个角色
> | 角色 | 职责 |
> |---|---|
> | **Provider** | **服务提供方**，暴露可被调用的服务 |
> | **Consumer** | **服务消费方**，发起远程调用 |
> | **Registry（注册中心）** | **服务发现**：地址注册与订阅；**可选** |
> | **Monitor（监控中心）** | **调用统计/监控**；**可选** |
>
> **为什么 Provider ↔ Registry 要保持持久连接？**
> 因为注册中心需要**实时感知 provider 存活**：连接一断，registry 立即知道该 provider 挂了，从而把它从可用列表里摘除，避免 consumer 继续调用一个死节点。这是**被动/可靠下线检测**的基础（比定时心跳更快）。

> [!warning] 易错点
> "Registry 可选"不等于"可以随意去掉"——**直连（consumer 直接连 provider）** 的代价是：
> - 地址硬编码，**扩容/迁移要改配置**；
> - **没有健康检查与故障摘除**，provider 挂了 consumer 仍会往它发请求；
> - 失去负载均衡与集群能力。
> ⇒ 原文结论：**这样做会影响整个系统的稳定性**。

> [!info] 建议复习原图：Dubbo 架构图（第 2 节）
> 一句话概括：Provider 向 Registry **注册**、Consumer 向 Registry **订阅**、Monitor 收集调用数据；
> 核心结论是 **"只有调用流量是 Provider↔Consumer 直连，注册/订阅/统计是旁路控制流"** —— 这也是为什么去掉 Registry 后调用仍能工作，但治理能力全失。

## 3. Maven Dependency

> [!warning] 原文此处缺失
> 只有标题，**坐标丢失**，不做伪造。

> [!note] 补充：坐标（复习用）
> ```xml
> <dependency>
>     <groupId>org.apache.dubbo</groupId>
>     <artifactId>dubbo</artifactId>
>     <version>3.2.11</version>
> </dependency>
> ```
> 若用 [[ZooKeeper]] 作为注册中心（第 7 节场景），还需对应注册中心客户端依赖（如 `curator` 相关 + `dubbo-registry-zookeeper` 模块）。

## 4. Bootstrapping

- **需要特性依赖配置文件**；**建议使用 XML 配置，因为它底层依赖 Spring**。

> [!note] 核心结论
> Dubbo **底层依赖 Spring 容器**：它的 `<dubbo:*>` XML 配置最终会被解析成 Spring Bean。
> 因此"为什么推荐 XML"的答案很直接——**与 Spring 配置文件天然同源**：会用 Spring 就会配 Dubbo，且便于把 provider/consumer 声明纳入同一个容器管理。

### 4.1 Multicast Registry – Service Provider

原文要点：

1. 示例：**创建一个 provider、一个 consumer 和一个不可见的 registry**；**由于使用一个多播（multicast）网络，因此 registry 不可见**。
2. **Service provider**（代码块丢失）。
3. **为了让 consumer 可以远程调用 provider service，它们必须共享一个相同的接口 `GreetingService`**；**因此 `GreetingService` 必须在 consumer 端也存在**。

> [!note] 核心考点：接口契约必须双边共享
> Dubbo 的远程调用是**面向 Java 接口**的：
> ```
> GreetingService（接口）
>   ├── provider 端：实现 GreetingServiceImpl 并暴露
>   └── consumer 端：引用同一个接口全限定名，注入代理对象后像本地方法一样调用
> ```
> ⇒ **接口是唯一的契约**。实践中把接口抽到一个单独的 **api 模块**，provider 与 consumer 都依赖它（与 **SPI** 的三模块范式一致）。**包名、类名、方法签名必须完全一致**，否则调用失败。

> [!note] 关键结论：multicast registry 为什么"不可见"
> **组播（multicast）注册**不需要启动独立的注册中心进程——**组播（multicast）注册**不需要启动独立的注册中心进程——provider 往组播地址发discovery消息，consumer 在同一组播组里监听。
> 优点：**零部署、适合演示**；缺点：**依赖网络支持组播**（很多云/容器网络不支持），**不适合生产**。

### 4.2 Multicast Registry – Service Registration

原文要点：

- **将 service 注册到 registry**；
- **将 `GreetingsService` 暴露到一个 URL：`127.0.0.1:20880`**；
- **将 service 注册到多播地址 `multicast://224.1.1.1:9090`**。
- **`dubbo` protocol 是 Dubbo 可支持的协议中的一种**，**它使用 NIO 和非阻塞特性**。

> [!note] 核心考点（含原文真实数值）
> | 配置项 | 值 | 说明 |
> |---|---|---|
> | **服务暴露地址** | **`127.0.0.1:20880`** | provider 对外提供服务的本机地址与端口（**20880 是 dubbo 协议默认端口**） |
> | **注册中心地址** | **`multicast://224.1.1.1:9090`** | 组播地址（**224.x.x.x 是 D 类组播地址段**） |
> | **协议** | **`dubbo`** | **基于 NIO + 非阻塞** 的 Dubbo 自有协议 |
>
> ```xml
> <dubbo:protocol name="dubbo" port="20880"/>
> <dubbo:registry address="multicast://224.1.1.1:9090"/>
> <dubbo:service interface="com.example.GreetingService" ref="greetingServiceImpl"/>
> ```
> 注意这三个配置的分工：**protocol = 怎么通信、registry = 去哪注册、service = 暴露哪个接口**。

### 4.3 Multicast Registry – Service Consumer

原文要点：

1. **通常，consumer 需要指定一个接口可以用于远程调用**，**该接口就是服务端的接口**。
2. **registry 是可选的**，**可直接让 consumer 连接 service**（直连）。

> [!note] 补充：consumer 侧配置
> ```xml
> <dubbo:application name="demo-consumer"/>
> <dubbo:registry address="multicast://224.1.1.1:9090"/>
> <dubbo:reference id="greetingService" interface="com.example.GreetingService"/>
> ```
> 拿到 `greetingService` 这个 **代理对象**后即可像本地 Bean 一样调用。
> **直连写法**（跳过 registry）：`<dubbo:reference ... url="dubbo://127.0.0.1:20880"/>`。
> **[!warning] 直连只用于调试/测试**，理由见第 2 节。

### 4.4 Simple Registry

原文要点：

1. **为了创建一个可管理的 registry，使用 `SimpleRegistryService`**。
2. **之后需要在 provider 和 consumer 端调整 registry 的配置**。
3. **`SimpleRegistryService` 可被在测试时使用，但是不建议在生产中使用**。

> [!note] 核心结论
> | Registry 方案 | 是否需要外部进程 | 适用 |
> |---|---|---|
> | **Multicast** | 否（组播发现） | 演示/本机调试 |
> | **`SimpleRegistryService`** | 否（Dubbo 内置的**内存式简易注册中心**） | **测试**（原文明确：可用于测试，**不建议生产**） |
> | **[[ZooKeeper]] / Nacos** | **是**（独立集群） | **生产** |
>
> 原因很直接：`SimpleRegistryService` 把注册信息存在**内存里**，进程一停数据全丢，且没有集群与高可用能力——一旦它挂，整个服务发现就瘫痪（**单点故障**）。

### 4.5 Java Configuration

原文要点：

1. **通过 java API、property、注解进行配置也是可行的**；**但是 property 和注解最好只用于架构不是很复杂的情况**。
2. **将 xml 配置转为 API 配置，并配置 registry 和 service provider**。
3. **Consumer 端配置**（代码块丢失）。

> [!note] 核心考点：四种配置方式的取舍
> | 方式 | 载体 | 建议 |
> |---|---|---|
> | **XML** | `<dubbo:service>` / `<dubbo:reference>` | **推荐**（尤其复杂场景，集中可见，与 Spring 同源） |
> | **Java API** | `ApplicationConfig` / `RegistryConfig` / `ServiceConfig` / `ReferenceConfig` | 适合**需要动态拼装配置**的场景 |
> | **Property** | 属性文件 / `-D` 参数 | **规模不大时可用** |
> | **注解** | `@DubboService` / `@DubboReference` | **规模不大时可用**，代码简洁但分散 |
>
> **原文的态度很明确：复杂架构优先 XML**（"property 和注解最好只用于架构不是很复杂的情况"），理由是配置集中、可审计、无需改动源码。

> [!note] 补充：Java API 写法（与上面 XML 等价）
> ```java
> ApplicationConfig app = new ApplicationConfig("demo-provider");
> RegistryConfig reg = new RegistryConfig("multicast://224.1.1.1:9090");
> ProtocolConfig proto = new ProtocolConfig("dubbo", 20880);
>
> ServiceConfig<GreetingService> service = new ServiceConfig<>();
> service.setApplication(app);
> service.setRegistry(reg);
> service.setInterface(GreetingService.class);
> service.setRef(new GreetingServiceImpl());
> service.export();                      // 暴露服务
> ```
> consumer 侧对应 `ReferenceConfig.get()`。

## 5. Protocol Support

原文要点：

1. **框架支持多种协议**，包括 **`dubbo`、`RMI`、`hessian`、`HTTP`、`web service`、`thrift`、`memcached` 和 `redis`**。
2. **对于 `dubbo` 协议**：
   - **它保持了一个在 provider 和 consumer 之间的持久化连接**；
   - **长连接和非阻塞通讯协议**；
   - **在数据包小于 100K 时非常高效**。
3. **有许多 dubbo 协议的配置**，比如**每个 consumer 的连接数量以及最大连接数量**。
4. **Dubbo 也支持通过不同协议暴露 service**，**service 可选用不同协议**。

> [!note] 核心考点：协议清单（背下来 8 个）
> | 协议 | 备注 |
> |---|---|
> | **`dubbo`** | **默认/自有协议**，长连接 + NIO + 非阻塞，**<100K 数据包高效** |
> | **`RMI`** | Java 原生远程方法调用 |
> | **`hessian`** | 跨语言二进制 HTTP 协议 |
> | **`HTTP`** | 通用、**跨语言友好**、易穿透防火墙 |
> | **`web service`** | SOAP，重，兼容性好 |
> | **`thrift`** | 跨语言 RPC |
> | **`memcached`** | 缓存语义协议 |
> | **`redis`** | 缓存语义协议 |

> [!note] 关键结论：为什么 dubbo 协议快
> ```
> 长连接（复用，避免频繁握手） + NIO（少量线程处理大量连接） + 非阻塞（不等结果）
> ```
> **适用边界是明确的：小数据包（<100K）**。大报文场景下长连接容易被大包占满，优势会被削弱——这是选型时的重要判据。

> [!note] 补充：可调参数（原文提到两类）
> | 参数 | 含义 |
> |---|---|
> | **每个 consumer 的连接数量** | 单 consumer 到单 provider 建立几条连接 |
> | **最大连接数量** | provider 侧承载上限，用于保护自己不被压垮 |
>
> 另外：**同一个 service 可以用不同协议同时暴露**（例如给内部走 `dubbo`、给外部走 `http`）。

## 6. Result Caching

原文要点：

1. **可在 consumer 端配置缓存**。
2. **远程结果缓存用于加速访问热点数据**。
3. **可简单地加入一个 `cache` 属性在 bean 引用中**。

> [!note] 核心考点：缓存在哪一侧、解决了什么
> - **位置：consumer 端**（注意：不是 provider 端！）。
> - **收益**：重复请求**不再发生网络往返**，直接命中本地缓存 → **热点数据访问加速**。
> - **代价**：数据可能过期、非实时；仅适合**读多写少、允许短暂不一致**的数据。
>
> ```xml
> <dubbo:reference id="greetingService" interface="..." cache="lru"/>
> ```
> 一个 **`cache` 属性**即可开启（常见取值如 `lru` / `threadlocal` / `jcache`）。

> [!warning] 易错点
> 把结果缓存加到**写操作**或**强一致读**上是危险的：consumer 本地缓存里的旧值不会自动失效，会出现"改了还读到旧数据"。**只给幂等查询/热点只读数据加缓存。**

## 7. Cluster Support

原文要点：

- **Dubbo 帮助我们自由地扩展服务**，**通过它的 load balancing（负载均衡）能力和不同的容错策略**。
- **假设使用 [[ZooKeeper]] 作为 registry 去管理 service 集群**。
- **加入 maven**（依赖代码块丢失）。

> [!note] 核心结论
> 有了 **集群**（多个 provider）+ **注册中心**（本例 ZooKeeper），就自然引出两个问题：**流量怎么分（7.1）？失败怎么办（7.2）？**

### 7.1 Load Balancing

原文要点：

1. **支持如下 load balance 策略**（策略清单丢失）。
2. 实验设计：**创建一些 service provider**，**一个标准的 "fast provider" 去做即刻响应**，**一个特殊的 "slow provider" 会对每个请求睡眠 5 秒钟后再响应**。
3. **Consumer 调用**（代码块丢失）。
4. **注意：负载均衡策略可配置在 service 端或 consumer 端**。

> [!note] 补充：Dubbo 的负载均衡策略（配合实验理解）
> | 策略 | 英文 | 语义 | 适合场景 |
> |---|---|---|---|
> | **随机**（默认） | Random | 按权重随机 | provider 性能相近 |
> | **轮询** | RoundRobin | 按权重轮流分发 | 请求均匀分配 |
> | **最少活跃调用数** | LeastActive | **发给当前处理中请求最少的 provider** | **存在慢节点（正对本节的 slow provider 实验）** |
> | **一致性 Hash** | ConsistentHash | 相同参数的请求恒定发到同一 provider | 需要会话保持/缓存亲和性 |
>
> **实验的意义**：fast provider 立即返回，slow provider 每个请求睡 5 秒 ⇒ 在**随机/轮询**下，总有一部分请求被拖到 5 秒；而 **leastactive** 会把新请求优先给"活跃数少"的 fast provider，**整体响应显著变快**。这是理解 leastactive 价值最直观的例子。

> [!note] 关键结论：配置位置的两个选择
> 负载均衡策略**既可配在 provider（service）端，也可配在 consumer 端**：
> - 配 provider 端 = **服务端给出建议**（默认策略，适合"我最了解自己的容量"）；
> - 配 consumer 端 = **调用方说了算**（更灵活，可为不同调用方定制）。
> 冲突时通常以 **consumer 端**优先。

### 7.2 Fault Tolerance

原文要点：

1. **支持的容错策略**（清单丢失）。
2. **当使用 fail-over 容错策略时**，**当一个 provider 失败，consumer 会尝试连接其他 service**。
3. **配置在 service provider 端**。

> [!note] 补充：Dubbo 的容错（集群容错）策略
> | 策略 | 语义 | 适用 |
> |---|---|---|
> | **Failover（失败自动切换）** | **失败后重试其它服务器**（可配重试次数） | **默认**；读操作/幂等操作 |
> | **Failfast（快速失败）** | 失败立即报错，**不重试** | **非幂等写操作**（如下单），避免重复提交 |
> | **Failsafe（安全失败）** | 失败**直接忽略**（吞掉异常） | 不重要日志类调用 |
> | **Failback（失败自动恢复）** | 失败记录，**后台定时重发** | 消息类操作 |
> | **Forking（并行调用）** | **同时调多个，谁快用谁** | 对实时性要求高的读 |
> | **Broadcast（广播）** | 逐个调用**全部** provider，**任一失败即整体失败** | 通知所有节点更新本地状态（如刷新缓存） |
>
> **本节原文重点讲 Failover**：一个 provider 挂了/失败 → consumer **自动换到另一台**继续调用，调用方无感知。
> **注意**：这种"自动重试"意味着**被调用方可能被重复调用**——非幂等写操作必须改用 **Failfast**。

> [!warning] 易错点
> 把 Failover 用在**非幂等写接口**上会造成**重复下单/重复扣款**事故。这是 Dubbo 容错配置里最危险的一条。

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> 1. Dubbo 的双重身份是什么？（RPC 框架 + 微服务/服务治理框架）
> 2. 它对单体应用改造的价值是什么？
> 3. 架构中四个角色分别是什么？其中哪两个是可选的？
> 4. Provider 与 Registry 之间为什么要用持久连接？
> 5. Consumer 直连 provider 有什么后果？
> 6. 为什么推荐使用 XML 配置？
> 7. 4.1 的示例里创建了哪三种东西？为什么 registry 不可见？
> 8. 为什么 `GreetingService` 接口必须在 consumer 端也存在？
> 9. 服务暴露到哪个地址？注册到哪个多播地址？
> 10. `dubbo` 协议使用什么 IO 特性？在什么数据规模下高效？
> 11. Dubbo 支持哪些协议（至少说出 6 个）？
> 12. 同一个 service 能否用不同协议暴露？
> 13. 结果缓存配置在哪一端？目的是什么？怎么开启？
> 14. 7 节的示例用什么作为 registry？
> 15. 负载均衡策略可以在哪两端配置？
> 16. slow provider 实验里睡了多久？它用来验证哪种策略的价值？
> 17. Failover 的行为是什么？为什么不能用于所有接口？
> 18. `SimpleRegistryService` 的适用与不适用场景分别是什么？

## 相关笔记

- [[Dubbo]]
- [[RPC]]
- **服务治理**
- [[ZooKeeper]]
- [[负载均衡]]
- **容错**
- [[NIO]]
- **Spring**
- **服务发现**
- [[缓存]]
- [[序列化]]
- [[微服务]]
