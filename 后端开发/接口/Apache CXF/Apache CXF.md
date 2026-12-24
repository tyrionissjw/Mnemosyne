---
title: Apache CXF
source: "Apache CXF"
author: ""
tags:
  - 后端开发
  - 接口
  - Apache CXF
  - WebService
  - JAX-WS
  - JAX-RS
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 101087
---

# Apache CXF

> [!abstract] 全局主线
> 本笔记覆盖《Apache CXF》一书的第 1、4、5、6、7、8、9、11、12、14 章（原目录缺第 2、3、10、13 章，见文末「未纳入源文件」）。
> 全书的逻辑主线是**一条消息从「编程模型」进入、经「数据绑定」序列化、由「拦截器链」加工、交给「传输层」发出**的完整管道，而 **Bus** 是把这条管道上所有可插拔部件（Frontend / Interceptor / Transport / DataBinding / WorkQueue）粘在一起的核心运行时。
> 复习时应始终抓住三根轴：
> 1. **可插拔**：CXF 的每个环节（前端、绑定、传输、拦截器）都是可替换的扩展点，靠 `Bus` 上的注册表 + Spring 配置装配；
> 2. **两种主流前端**：`[[JAX-WS]]`（SOAP/WSDL，服务端 `JaxWsServerFactoryBean` / 客户端 `JaxWsProxyFactoryBean` / `EndpointImpl`）与 `[[JAX-RS]]`（REST，服务端 `JAXRSServerFactoryBean` / 客户端 `JAXRSClientFactory`）；
> 3. **管道即拦截器**：一切横切能力（日志、安全 `[[WS-Security]]`、MTOM、Failover、异步）都实现为 `[[拦截器]]` 挂在 `Phase` 上，理解 `InterceptorChain` 的执行顺序就理解了 CXF 的 80%。

> [!tip] 使用建议
> 本笔记按「章节序号 → 小节编号」逐级展开，不折叠任何小节。建议复习顺序：先 1 章（是什么）→ 4 章（跑通一个例子）→ 5 章（架构，最重要）→ 6/7/8 章（前端/绑定/传输三大件）→ 9 章（配置调试）→ 11 章（REST）→ 12/14 章（扩展与高级）。

## 目录概览

| 部分 | 章节 | 主题 | 核心考点 |
|---|---|---|---|
| 第一部分 | 第 1 章 | Apache CXF 概述 | 基本特性、功能特性、SOA 基础、安装包工具链 |
| 第二部分 | 第 4 章 | 简单的 Apache CXF 例子 | 环境搭建、第一个 SOAP 服务与客户端 |
| 第三部分 | 第 5 章 | Apache CXF 的架构体系 | Bus / Frontend / Interceptor / Transport / DataBinding / WorkQueue |
| 第四部分 | 第 6 章 | CXF 的前端应用 | JAX-WS 服务端/客户端、简单前端、动态客户端、REST 前端 |
| 第五部分 | 第 7 章 | CXF 的数据绑定 | JAXB、Aegis、XMLBeans、MTOM 附件、JSON |
| 第六部分 | 第 8 章 | CXF 的传输 | HTTP / HTTPConduit、ClientPolicy、TLS、JMS、Local |
| 第七部分 | 第 9 章 | CXF 的配置、调试和日志 | cxf.xml、Spring、API 编程、log4j category |
| 第八部分 | 第 11 章 | CXF 实现 REST 服务 | 资源类、provider、异常处理、客户端代理 |
| 第九部分 | 第 12 章 | CXF 对动态语言的支持 | JavaScript / Groovy 等脚本化客户端 |
| 第十部分 | 第 14 章 | CXF 的高级功能 | 异步、Failover、集群、OSGi、Message/Exchange 模型 |

---

## 第一部分 Apache CXF 概述（第 1 章）

> [!abstract] 第 1 章主线
> 第 1 章回答三个问题：CXF **是什么**（一个支持多种前端、多种传输、多种数据绑定的 Web Service / REST 框架）、**遵循什么**（JSR 规范 + WS-* 规范 + SOA 思想）、**带了什么**（bin 目录下的命令行工具链）。
> 复习要点：把所有规范名、绑定名、传输名、工具名做成**对照表**背下来，这是后面所有章节的「名词表」。

> [!warning] 源文件编号跳跃
> 本章语料只有 `1.2`、`1.3`、`1.3.2`、`1.3.3`、`1.3.5`、`2.1`、`2.1.1`、`2.1.2`、`3.1` 这些编号。
> **未出现**：`1.1`（CXF 的由来/历史）、`1.3.1`、`1.3.4`、`2.2`、`3.2`、`3.3`。此处如实标注，不编造。

### 第 1 章 Apache CXF 概述

#### 1.2 Apache CXF 的基本特性

CXF 的基本特性可以归纳为 4 条，每条都对应后面章节的一整块内容：

| 编号 | 基本特性 | 具体内容 | 对应后续章节 |
|---|---|---|---|
| 1 | **[[WebService]] 标准（WS-* 规范）的支持** | 支持 SOAP 1.1 与 SOAP 1.2、WSDL、WS-Addressing、WS-Policy、**WS-Security** 等 | 第 6 章前端、第 14 章高级功能（安全） |
| 2 | **前端模式（Frontend）** | 实现了 [[JAX-WS]] 的 API；另提供「简单前端（Simple Frontend）」——**无需注解**即可创建客户端与 SEI 终端；同时支持 **WSDL 优先（WSDL-first / Contract-first）** 与 **代码优先（Code-first）** 两种实现模式；针对 RESTful 提供 **JAX-RS** 支持 | 第 6 章、第 11 章 |
| 3 | **易用性** | 简洁的 API、Spring 友好、约定优于配置 | 第 4 章、第 9 章 |
| 4 | **二进制与遗留协议支持** | 采用**可插拔架构**，提供能整合任意传输类型的架构容器；不仅支持 XML 类型绑定，也支持非 XML 绑定，如 JSON 和 **CORBA** | 第 7 章（数据绑定）、第 8 章（传输） |

> [!note] 核心考点：两条正交的「可插拔」维度
> - **协议绑定（Binding）**：SOAP / REST(HTTP) / 纯 XML —— 决定消息长什么样；
> - **数据绑定（DataBinding）**：**JAXB** / Aegis / XMLBeans / SDO / JiBX —— 决定 Java 对象与 XML 之间怎么映射。
>
> 很多人把这两者混为一谈。**Binding 是信封格式，DataBinding 是信封里内容的类型映射**。

> [!warning] 易错点：「简单前端无注解」
> 简单前端（Simple Frontend）**不使用 `@WebService` 之类的注解**，而是直接拿一个普通 Java 接口（SEI）当服务契约。
> 代价是：无法精细控制 WSDL 的命名空间、操作名、参数名（这些恰好是注解的作用）。生产环境做 WSDL 契约治理时仍应走 [[JAX-WS]] 注解或 WSDL 优先。

#### 1.3 Apache CXF 的功能特性

##### 1.3.1 支持众多标准（规范族）

CXF 支持的规范分两大族：

| 规范族 | 具体标准 | 说明 |
|---|---|---|
| **JSR 相关规范** | `[[JAX-WS]]`（JSR-224，SOAP/WebService）、`[[JAX-RS]]`（JSR-311/339，REST）、`SAAJ`（SOAP with Attachments API for Java） | Java 官方标准 API，CXF 是它们的实现 |
| **WS-* 及其相关规范** | `WS-Addressing`、`WS-Policy`、`[[WS-Security]]`、`WS-ReliableMessaging` 等 | OASIS/W3C 的 Web Service 扩展规范，多数由 CXF 通过拦截器 + **WSS4J** 实现 |

> [!tip] 记忆法
> - `JAX-WS` = **Java API for XML-Web Services** → SOAP 路线；
> - `JAX-RS` = **Java API for RESTful Web Services** → REST 路线；
> - `SAAJ` = 底层带附件的 SOAP 消息 API，一般只在写拦截器直接操作 `SOAPMessage` 时才碰。

##### 1.3.2 支持多种传输协议和协议绑定、数据绑定和数据格式

这是全书最需要背下来的**四张清单**：

**① 协议绑定（Protocol Binding）**

| 绑定 | 说明 |
|---|---|
| SOAP | 1.1 与 1.2 都支持 |
| REST / HTTP | 无 SOAP 信封，直接基于 HTTP 动词 |
| 纯 XML（XML-over-HTTP） | 只有 XML 载荷、没有 SOAP 信封 |

**② 数据绑定（DataBinding）**

| 数据绑定 | 说明 / 适用 |
|---|---|
| `[[JAXB]] 2.x` | **默认、主流**。基于注解/生成的 `ObjectFactory`，标准且生态最好 |
| `Aegis` | CXF 自带的轻量绑定，对 Java 类型（集合、Map）更宽容 |
| `Apache XMLBeans` | 基于 XML Schema 全量生成，Schema 驱动场景 |
| `SDO` | Service Data Objects，IBM 系 SOA 常用 |
| `JiBX` | 通过绑定文件（binding file）做映射，性能好但配置繁琐 |

**③ 数据格式（Format）**

| 格式 | 说明 |
|---|---|
| XML | 默认 |
| JSON | REST / 轻量场景，靠 provider 实现 |
| FastInfoset | **XML 的二进制编码**（ITU-T X.891 / ISO IEC 24824-1），比文本 XML 更小更快 |

> [!note] FastInfoset 考点
> 书里写作 `FastInfoest`（疑为笔误，正确拼写是 **FastInfoset**）。
> 它的价值：同一份 XML Infoset 用 ASN.1 二进制编码，**体积小、解析快**，适合对带宽/CPU 敏感的 SOAP 场景，但**人不可读**，调试时记得关掉。

**④ 传输协议（Transport）**

| 传输 | 说明 |
|---|---|
| HTTP | 默认，对应 `[[HTTPConduit]]` |
| Servlet | 部署在 Web 容器里，走 `CXFServlet` |
| JMS | 面向消息中间件，天然支持异步/可靠投递 |
| Local（JVM 内部消息机制） | **同 JVM 内直连**，不走网络，用于测试或同进程服务编排，性能最高 |
| TCP | 长连接自定义协议 |
| SMTP / POP3 | 邮件协议传输（小众） |
| Jabber | XMPP 即时消息协议（小众） |

> [!question] 自测
> 1. 「Local」传输的价值是什么？为什么它能大幅提升性能？
> 2. 如果服务消费者和服务提供者部署在同一个 JVM，用 HTTP 传输会有什么额外开销？
>
> **答**：Local 传输绕过 Socket/序列化/序列化到字节流的开销，直接在 JVM 内传递 `Message` 对象，省掉 TCP 往返与 HTTP 头解析；同 JVM 用 HTTP 至少要经历「序列化→网卡（即使是 loopback）→反序列化→HTTP 解析」四步。

##### 1.3.3 灵活部署

| 部署形态 | 具体容器 |
|---|---|
| **轻量级容器** | Jetty、Tomcat（CXF 自带 Jetty，可 `java -jar` 式独立启动） |
| **Java EE 集成** | JBoss、WebLogic 等应用服务器 |

> [!tip] 部署形态的记忆点
> - 轻量容器路线：`CXFServlet` 注册在 `web.xml`，服务通过 `cxf-servlet.xml`（Spring）发布；
> - Java EE 集成路线：可直接用 `@WebService` + `Endpoint` 或容器自带的 JAX-WS 栈；CXF 需要替换掉容器自带实现（如 JBoss 的 JAX-WS 栈）。

##### 1.3.4 支持的工具（原书编号跳至 1.3.5）

> [!warning] 编号跳跃
> 语料中 `1.3.4` 缺失，直接从 `1.3.3 灵活部署` 跳到 `1.3.5 支持的工具`。如实标注。

##### 1.3.5 支持的工具

工具按「输入 → 输出」分类，四类：

| 类别 | 工具能力 | 典型命令 |
|---|---|---|
| **① 代码生成工具** | WSDL → Java；WSDL → JavaScript；Java → JavaScript | `wsdl2java`、`wsdl2js`、`java2js` |
| **② WSDL 生成工具** | Java → WSDL；XSD → WSDL；IDL → WSDL；WSDL → XML | `java2ws`、`xsd2wsdl`、`idl2wsdl`、`wsdl2xml` |
| **③ 增加服务端点** | WSDL → IDL | `wsdl2service`（生成 Service 文档） |
| **④ 验证文件** | WSDL 验证 | `wsdlvalidator` |

> [!note] 高频考点：`wsdl2java` vs `java2ws` 的方向
> - `wsdl2java`：**契约优先**——先有 WSDL，生成 Java 骨架（SEI、实现类、客户端 stub）。跨语言异构系统集成、契约由架构组统一管控时用这个。
> - `java2ws`：**代码优先**——先有 Java 实现类，反向生成 WSDL 对外发布。快速开发、Java 单一技术栈时用这个。
>
> 判断依据：**WSDL 是「资产」还是「产物」**。WSDL 是团队契约资产 → `wsdl2java`；WSDL 只是发布产物 → `java2ws`。

#### 2.1 SOA 基础知识

> [!abstract] 为什么 CXF 要讲 SOA
> CXF 是 SOA/ESB 时代的主流服务框架。理解 **SOA** 才能理解为什么 CXF 要强调「契约中立、松耦合、多传输、多绑定」——这些设计目标都直接来自 SOA。

##### 2.1.1 SOA 的定义、基本特征

**① SOA 定义（四种表述，都要能复述）**

| 视角 | 定义 |
|---|---|
| 通用定义 | SOA（Service-Oriented Architecture，**面向服务架构**）是一种架构模型，可以根据需求通过网络对**松散耦合的粗粒度**应用组件进行分布式部署、组合和使用。**服务层是 SOA 的基石**，服务可以被应用调用 |
| 「服务」的定义 | 服务提供者完成一组工作，为服务使用者**交付所需的最终结果**。最终结果通常使**使用者**的状态发生变化，但也可能使**提供者**状态改变，或**双方都改变** |
| IBM 定义 | 面向服务的体系结构是一个**组件模型**，将应用程序的不同功能单元称为服务，通过服务之间**定义良好的接口**联系起来。**接口独立于实现服务的平台和编程语言**，使服务可以统一方式交互 |
| 软件工程视角 | SOA 是一种软件工程学，也是一种新的软件开发模型。以松散耦合的粗粒度服务为基本单元，通过**开放的、标准的、独立于硬件平台/操作系统/编程语言**的接口发布服务，通过开放式和规范性的通信协议通信 |

> [!note] 四个定义抽出的共同关键词
> **松散耦合 + 粗粒度 + 接口中立（与平台/语言无关）+ 标准化协议**。
> 这四点在 CXF 里都有直接映射：接口中立 → WSDL；标准化协议 → SOAP/HTTP；粗粒度 → 服务操作是业务级动作而非细粒度 CRUD。

**② SOA 的优点（6 条）**

| # | 优点 | 机理 |
|---|---|---|
| 1 | **灵活性、开放性和可扩展性** | 组件化、模块化的底层服务可用不同方式组合成高层服务——细粒度小服务 → 集成/合并/整合 → 粗粒度大服务，实现复用。这是**灵活性/开放性**；服务消费者通过**服务中介**访问服务生产者，体现**可扩展性** |
| 2 | **明确开发人员职责** | 服务提供者 / 消费者 / 中介角色分离 |
| 3 | **支持多种访问** | 借助 XML、Web Services 标准，可支持智能手机、PC 等多种客户端 |
| 4 | **更易维护** | 服务提供者与使用者**松散耦合**，一方内部改动不波及另一方 |
| 5 | **更好的伸缩性** | （原文仅列条目） |
| 6 | **更高可靠性** | 由于松耦合，使用者无须了解提供者实现细节，提供者可在 **SOA 集群环境**中灵活部署，使用者可被**转接到可用的服务上**（Failover 的思想雏形，对应第 14 章的 Failover 特性） |

> [!warning] 原文缺失
> 第 5 条「更好的伸缩性」原文**只有标题、没有展开说明**。如实标注，不补充。

**③ SOA 的根本价值**

> [!note] 核心结论
> **以 SOA 架构的系统能够更从容地面对和处理业务的急剧变化。**
> 这是 SOA 的全部意义：把「变化」隔离在服务边界之内，用重新编排代替重写代码。

##### 2.1.2 SOA 参考架构

**① 松耦合（Loose Coupling）**

- SOA 具有**中立的接口定义**（没有强制绑定到接口实现上）的特性，该特性称为服务之间的**松耦合**；
- 松耦合系统的优势是**灵活性**：当组成整个应用程序的**每个服务内部结构和实现逐渐发生改变**时，**作为整体的服务还能继续存在**。

> [!warning] 易错点：松耦合 ≠ 随便改
> 松耦合保护的是「**接口之下**」的自由：服务内部换语言、换数据库、换实现，只要**契约（WSDL / Schema）不变**，消费者不受影响。
> 但**契约一变就是破坏性变更**，必须走版本化（新命名空间 / 新端点），不是改了也没事。

**② SOA 参考架构的适用范围**

> SOA 参考架构主要应用在**企业集成**领域：能以服务的形式**共享和复用企业现有应用和信息资产**，并能以服务方式构建新的业务流程和服务对象，对组织中的业务流程进行**灵活的重构和优化**。SOA 中的服务通过**模块化的方式**集成。

**③ SOA 参考架构分层图（原书插图）**

> [!info] 建议复习原书图表：SOA 参考架构分层图（第 1 章 2.1.2）
> 该图为五纵列 + 一横条的矩阵：最底层横条是**架构服务**；其上并列 6 类服务——**交互服务 / 流程服务 / 信息服务**（上层）与**合作服务 / 企业应用服务 / 访问服务**（下层）；中间用一条横贯的 **ESB（企业服务总线）** 把上下两层串起来；整图的左右两侧分别是「开发设计模块」（左）与「管理」（右）。
> **核心结论**：**ESB 是 SOA 参考架构的核心，它为所有服务提供通信能力**；ESB 之上是面向业务的编排层（交互/流程/信息），之下是面向资产的接入层（合作/企业应用/访问）；左侧「开发设计」与右侧「管理」两条竖带说明 SOA 是**全生命周期工程**，不只是运行时架构。

**各层职责速查表：**

| 层 / 服务 | 职责 |
|---|---|
| **ESB（企业服务总线）** | **SOA 参考架构的核心**，为所有服务提供通信能力 |
| 交互服务 | 直接面对用户的一层服务，将 IT 的功能和数据交付给最终用户，并提供交互界面 |
| 流程服务 | 提供服务**控制能力**，将多个服务串起来形成业务流程，对服务进行**编排**；服务组合能构建**更大粒度**的服务 |
| 信息服务 | 通过**联合、复制和转换**解决基于不同实现方式的不同数据源的数据共享问题 |
| 企业应用服务 | 为新的应用组件提供**运行时环境** |
| 合作服务 | （原文列于图中，未单独展开） |
| 访问服务 | （原文列于图中，未单独展开） |
| 架构服务 | 最底层，提供基础架构支撑 |
| 适配器服务 | 实现底层**适配**工作，将组织**现有应用系统封装成可复用的服务**，是**应用集成的基础** |

**④ SOA 方案由三部分组成**

| 组成部分 | 内容 |
|---|---|
| **① SOA 的建模和组装** | 工具是集成架构的基本组件；SOA 参考架构提供「开发服务」和「业务创新优化服务」。**开发服务**用于实现新开发的组件以及重用基础架构的能力；**业务创新优化服务**用于从 **IT 和业务两个层面**监控和管理运行情况 |
| **② SOA 的部署** | 包括交互服务、流程服务等，通过 **ESB 进行集成**（即上表各层） |
| **③ SOA 的自治和管理** | SOA 的实现可以**从一个小项目启动**；新项目实施时，新功能能轻松加到架构中，通过**渐进的方式**在企业范围内扩大集成范围 |

> [!tip] 落地启示
> 「从一个小项目启动 + 渐进扩大」是 SOA 落地的关键方法论。对应到 CXF：先用一个服务打通 `Bus + JAX-WS + HTTP`，再逐步叠加拦截器（日志/安全）、换传输（JMS）、加 Failover。

#### 3.1 Apache CXF 安装包

CXF 发行包的 **`bin` 目录**存放框架提供的**代码生成、校验、管理控制**工具（`.bat` / shell 脚本）。

| 功能 | 脚本 | 作用 |
|---|---|---|
| IDL → WSDL | `idl2wsdl.bat` | 实现 IDL 生成 WSDL |
| Java → JavaScript | `java2js.bat` | 实现 Java 生成 JavaScript 代码 |
| Java → WSDL | `java2ws.bat` | 实现 Java 生成 WSDL 文档 |
| CXF Management Console Tool | `mc.bat` | 管理控制台工具 |
| WSDL → Java | `wsdl2java.bat` | 实现 WSDL 生成 Java 代码 |
| WSDL → JavaScript | `wsdl2js.bat` | 实现 WSDL 生成 JavaScript 代码 |
| WSDL → Service | `wsdl2service.bat` | 实现 WSDL 生成 Service 文档 |
| WSDL → SOAP | `wsdl2soap.bat` | 实现 WSDL 生成 SOAP 文档 |
| WSDL → XML | `wsdl2xml.bat` | 实现 WSDL 生成 XML 文档 |
| WSDL Validation | `wsdlvalidator.bat` | WSDL 文档验证 |
| XSD → WSDL | `xsd2wsdl.bat` | 实现 XSD 文档生成 WSDL 文档 |

> [!note] 工具命名规律（背这个比背表快）
> 脚本名 = **`<源>2<目标>`**：
> - 源：`idl` / `java` / `wsdl` / `xsd`
> - 目标：`wsdl` / `java` / `js` / `service` / `soap` / `xml`
>
> 例外：`wsdlvalidator`（验证）、`mc`（管理控制台）。

> [!warning] 与 1.3.5 的对照
> 1.3.5 的「增加服务端点」写的是 `wsdl2service`（生成 Service 文档），而这里的表格把 `WSDL to Service` 写作 `wsdl2service.bat`。
> 需要注意：**同样是 `wsdl2service`，在不同语境下含义略有出入**（1.3.5 归为「增加服务端点」，此处归为「生成 Service 文档」）。复习时以 bin 目录实际脚本为准。

#### 第 1 章 小结与高频考点

> [!note] 本章必背清单
> 1. CXF 四大基本特性：WS-* 支持 / 多前端 / 易用性 / 二进制与遗留协议（可插拔架构）
> 2. 三类协议绑定：SOAP、REST-HTTP、纯 XML
> 3. 五种数据绑定：JAXB 2.x、Aegis、XMLBeans、SDO、JiBX
> 4. 三种数据格式：XML、JSON、FastInfoset
> 5. 七种传输：HTTP、Servlet、JMS、Local、TCP、SMTP/POP3、Jabber
> 6. 工具链命名规律 `<源>2<目标>`，重点 `wsdl2java`（契约优先）与 `java2ws`（代码优先）
> 7. SOA 四关键词：松散耦合、粗粒度、接口中立、标准协议；ESB 是参考架构核心
## 第二部分 简单的 Apache CXF 例子（第 4 章）

> [!abstract] 第 4 章主线
> 第 4 章用**同一个 HelloWorld 服务**演示了 CXF 的四种发布/调用形态，逐级递进：
> `4.1` 纯 API + JAX-WS 内置服务器（`Endpoint.publish`）→ `4.2` Spring 容器托管（`jaxws:endpoint` / `jaxws:client`）→ `4.3` Servlet 容器发布（`CXFServlet` + 相对地址）→ `4.4` 复杂类型（`Map`）的 **JAXB** 适配器实战。
> **核心结论**：这四节的**业务代码（SEI + 实现类）完全一样**，变的只是「谁来托管服务生命周期」和「地址怎么写」——这正体现了 CXF「前端与传输解耦」的架构优势。

> [!tip] 复习建议
> 把 4.1 的代码完整默写一遍（SEI → Impl → Server → Client），这是所有 CXF 服务的「最小骨架」。4.4 的 `XmlAdapter` 是本章唯一难点，务必理解「JAXB 不能直接映射 `Map`」这一根本问题。

### 第 4 章 简单的 Apache CXF 例子

#### 4.1 一个简单的 JAX-WS 服务程序

本例采用 **JAX-WS 内置的服务器**进行发布，调用方式为**前端应用（Frontends）模式**。

##### ① 创建该应用的 4 个步骤

1. 创建一个 JAX-WS 服务项目
2. 编写一个对外发布的 Services 代码
3. 对外发布 Web Service
4. 客户端调用 Web Service

##### ② 例子的整体流程图（原书插图）

> [!info] 建议复习原书图表：第 4 章 4.1 节的「WSDL 契约驱动开发流程」图
> 图中左右两块：**左边是客户端、右边是服务器端**，中间用一条 `--------WSDL--------` 横线连接，WSDL 向下各自生成代码（客户端侧生成 SEI 与调用代理，服务端侧生成带 JAX-WS/JAXB 注解的骨架）。右侧服务器端内部标注了 ①配置 → ②添加 JAX-WS/JAXB 等注释 → ④发布；左侧客户端内部标注了 ⑥生成 → ⑤调用。
> **核心结论**：**WSDL 是客户端与服务端的唯一契约**，两端各自从 WSDL 生成代码，因此可以异构（Java 服务端 + .NET 客户端）；服务端是「从 Java 开始写代码 → 加注解 → 发布 → 产出 WSDL」，客户端是「拿 WSDL → 生成 SEI → 通过 SEI 调用」，**方向正好相反**。

流程可重述为：

```text
          --------------- WSDL ---------------
        ⑥ 生成                             ↓ 生成
          ↓                              ③ ↓
  [ 客户端 ]                        [ 服务器端 ]
  服务端点接口 SEI                  添加 JAX-WS、JAXB 等注释 ②
  通过 SEI 调用 Web 服务   ⑤调用 →    ↓④ 发布      ↓① 配置
                                      Web 服务      从 Java 开始
```

##### ③ 环境准备：创建项目并加入依赖

> 在 Eclipse 中创建一个 `hello_world_jax_ws` 的项目，将 Apache CXF 依赖库加入到项目中，包括 **Spring 的依赖库**和一些其他库，最后加入 `cxf-2.3.3.jar`。

> [!note] 考点：为什么 JAX-WS 例子也要 Spring 依赖？
> 因为 CXF 的 `Bus`（核心运行时）默认实现 `SpringBus` 依赖 Spring 的 `ApplicationContext`。即使你不写任何 Spring XML，CXF 内部也会创建一个 Spring 容器来装配 `Bus` 及其上的扩展（见第 5 章）。
> 版本号 `cxf-2.3.3.jar` 是本书成书时的版本（CXF 2.3.3），实际项目已到 3.x/4.x，**包结构与 JAX-RS API 版本有差异**，复习时以本书为准。

##### ④ 编写服务器端程序

**SEI（Service Endpoint Interface，服务端点接口）**

```java
@WebService
public interface HelloWorld {
    String sayHello(@WebParam(name="text") String text);
}
```

**实现要点（3 条）：**

| # | 要点 | 说明 |
|---|---|---|
| 1 | `@WebService` 和 `@WebParam` **这两项是必需的** | 缺 `@WebService` 就不是 Web Service；缺 `@WebParam` 参数名会退化为 `arg0` |
| 2 | `@WebService` 说明这是一个 Web Services；`@WebParam` 说明参数名称 | 因为 **Java 接口不存储类文件的参数名称**（`interface` 编译后方法参数名丢失），如果省略该参数名称，**系统将其命名为 `arg0`** |
| 3 | `@WebParam(name="text")` 的作用 | 让 WSDL 中的参数名是 `text` 而不是 `arg0`，提升契约可读性 |

> [!warning] 易错点：`arg0` 问题的本质
> 这是**编译期信息丢失**问题，不是 CXF 的 bug：Java `.class` 文件的 `interface` 方法参数名默认不保留（除非 `-parameters` 编译选项）。
> 后果：WSDL 里出现 `<part name="arg0" .../>`，客户端生成的代码参数也叫 `arg0`，**可读性差且契约不稳定**（一旦调整参数顺序，语义就错了）。
> 解法：**所有 SEI 方法的参数都显式加 `@WebParam(name=...)`**。

**实现类**

```java
@WebService(serviceName="HelloWorld")
public class HelloWorldImpl implements HelloWorld {
    @Override
    public String sayHello(String text) {
        System.out.println("sayHello called");
        return "Hello"+text+", This is world.";
    }
}
```

> [!note] 核心考点：实现类上的 `@WebService` 有什么用？
> **实现类的 `@WebService` 注解让 Apache CXF 知道开发者使用哪个接口来创建 WSDL 内容。**
> 也就是说：CXF 通过实现类反查它实现的 SEI，再依据 SEI（+ 注解）生成 `wsdl:portType`、操作名、消息结构。`serviceName="HelloWorld"` 指定 `<wsdl:service name="HelloWorld">` 的名字。

##### ⑤ 发布服务

```java
public class Server {
    public Server() {
        System.out.println("Starting Server");
        HelloWorld helloWorld = new HelloWorldImpl();
        String address = "http://localhost:9000/HelloWorld";
        Endpoint.publish(address, helloWorld);   // 一行发布，使用 JAX-WS 内置服务器
    }

    public static void main(String[] args) throws Exception {
        new Server();
        System.out.println("Server Ready....");
        Thread.sleep(5 * 60 * 1000);            // 主线程睡 5 分钟，保持服务存活
        System.out.println("Server exiting...");
        System.exit(0);
    }
}
```

**验证方式：**

> 在浏览器上通过 `http://localhost:9000/HelloWorld?wsdl` 测试，如果有 WSDL 则发布成功。

> [!warning] 易错点：`Thread.sleep(5*60*1000)` 的作用
> `Endpoint.publish()` 启动的是**内置轻量 HTTP 服务器（JDK 自带的 `com.sun.net.httpserver`）**，它是**守护线程**。
> 如果不阻塞 `main` 线程，JVM 会立刻退出、服务随之终止。这是**演示代码的权宜之计**——生产环境请用 Spring 容器或 Servlet 容器托管（即 4.2 / 4.3 的做法）。

##### ⑥ 访问和调用 Web Service —— 方式一：标准 JAX-WS 规范（代码方式）

```java
public class Client {
    // 定义服务的服务名称和服务端口（QName = 命名空间 + 本地名）
    private static final QName SERVICE_NAME = new QName("http://helloworld.cxf.demo/", "HelloWorld");
    private static final QName PORT_NAME    = new QName("http://helloworld.cxf.demo/", "HelloWorldPort");

    public static void main(String[] args) {
        System.out.println("Starting Client");
        /*
            用服务名称创建一个服务：SERVICE_NAME 映射到 WSDL 文档的 <wsdl:service> 元素，
            该 <wsdl:service> 元素定义服务端点
        */
        Service service = Service.create(SERVICE_NAME);
        // 定义 EndPoint 地址的内容
        String endpointAddress = "http://localhost:9000/HelloWorld";
        // 在服务中增加端口：PORT_NAME 映射到 <wsdl:portType> 元素
        service.addPort(PORT_NAME, SOAPBinding.SOAP11HTTP_BINDING, endpointAddress);

        /* 获取 SEI 代理组件 */
        HelloWorld helloWorld = service.getPort(HelloWorld.class);
        System.out.println(helloWorld.sayHello("Rodger"));
        System.exit(0);
    }
}
```

**关键 API 与 WSDL 元素的映射表：**

| Java API | 参数 | 对应 WSDL 元素 |
|---|---|---|
| `Service.create(SERVICE_NAME)` | `QName("http://helloworld.cxf.demo/", "HelloWorld")` | `<wsdl:service>`（定义服务端点） |
| `service.addPort(PORT_NAME, ...)` | `QName(..., "HelloWorldPort")` | `<wsdl:portType>`（原文如此，见下方 warning） |
| `service.addPort(..., SOAPBinding.SOAP11HTTP_BINDING, ...)` | SOAP 1.1 over HTTP 绑定 | `<wsdl:binding>` |
| `service.getPort(HelloWorld.class)` | SEI 的 Class | 返回实现 SEI 的**动态代理** |

> [!warning] 原文标注：`PORT_NAME` 的映射表述
> 原文注释写「`PORT_NAME` 映射到 `<wsdl:portType>` 元素」。严格来说，**`portName` 对应的是 `<wsdl:service>` 下的 `<wsdl:port name="...">`**，而 `<wsdl:portType>` 是接口类型定义，由 `getPort(SEI.class)` 的 SEI 决定。
> 此处**原文表述与 JAX-WS 规范略有出入**，如实标注，复习时记住「`SERVICE_NAME` → `<wsdl:service>`，`PORT_NAME` → 其中的 `<wsdl:port>`」即可。

> [!note] `Service.create(SERVICE_NAME)` 的重载陷阱
> 这里用的是**不带 WSDL URL 的重载** `Service.create(QName)`，因此 CXF/JAX-WS 无法从 WSDL 得知端口与绑定，**必须手动 `addPort()` 指定地址与绑定类型**。
> 若用 `Service.create(URL wsdlDocumentLocation, QName serviceName)`，则端口信息从 WSDL 读取，通常直接 `getPort()` 即可。

##### ⑦ 方式二：Apache CXF 实现模式（`JaxWsProxyFactoryBean`）

```java
public class CXFClient {
    public static void main(String[] args) {
        System.out.println("Starting Client");
        // 定义 JaxWs 的代理工厂
        JaxWsProxyFactoryBean factory = new JaxWsProxyFactoryBean();
        // 设置 JaxWs 代理工厂的属性，包括服务类和地址
        factory.setServiceClass(HelloWorld.class);
        factory.setAddress("http://localhost:9000/HelloWorld");

        // 获取服务类的对象并处理
        HelloWorld helloWorld = (HelloWorld) factory.create();
        System.out.println(helloWorld.sayHello("Rodger "));
        System.exit(0);
    }
}
```

##### ⑧ 两种客户端写法的对比

| 维度 | 标准 JAX-WS（`Service.create` + `addPort` + `getPort`） | CXF 模式（`JaxWsProxyFactoryBean`） |
|---|---|---|
| 规范依赖 | 纯 JAX-WS 标准 API，**可移植**（换 Metro/Axis2 也能跑） | CXF 私有 API，**绑定 CXF** |
| 代码量 | 多（需构造 2 个 `QName`、`addPort`） | 少（2 个 setter + `create()`） |
| 需要 WSDL | 通常需要（否则手动 `addPort`） | **不需要**，只要有 SEI 接口 + 地址 |
| 可配置性 | 弱 | **强**：可 `getInInterceptors()/getOutInterceptors()` 加拦截器、设数据绑定、设传输 |
| 适用场景 | 追求标准兼容、可能更换实现 | 需要 CXF 高级特性（日志、安全、MTOM、Failover） |

> [!tip] 选型结论
> **需要拦截器/WS-Security/日志/MTOM 时，必须用 `JaxWsProxyFactoryBean`**——因为标准 JAX-WS 的 `Service` API 无法直接拿到 CXF 的拦截器链。这是本章最实用的一条经验。

#### 4.2 利用 Spring 创建 Web Services 服务程序

##### ① 5 个步骤

1. 创建一个 JAX-WS 服务项目
2. 编写一个对外发布的 Services 代码
3. **定义服务发布程序和配置文件**（本节新增的关键步骤）
4. 对外发布 Web Service
5. 客户端调用 Web Service

##### ② 编写对外发布的 Services 代码

与 4.1 **完全相同**（SEI + 实现类），此处不再重复：

```java
@WebService
public interface HelloWorld {
    String sayHello(@WebParam(name="text") String text);
}

@WebService(serviceName="HelloWorld")
public class HelloWorldImpl implements HelloWorld {
    @Override
    public String sayHello(String text) {
        System.out.println("sayHello called");
        return "Hello"+text+", This is world.";
    }
}
```

> [!note] 核心结论
> **业务代码零改动**就从 4.1 迁移到 4.2，这是 CXF「前端与传输/托管方式解耦」的直接证据。变的只有「谁来 `new` 服务对象、谁来持有它」。

##### ③ 定义服务发布程序和配置文件

**服务端启动类（只做一件事：拉起 Spring 容器）**

```java
public class Server {
    public Server() {
        System.out.println("Starting Server");
        // 加载 Spring 配置文件，容器启动时 <jaxws:endpoint> 自动发布服务
        new ClassPathXmlApplicationContext(new String[] {"/demo/cxf/helloworld/server/server-beans.xml"});
    }

    public static void main(String[] args) throws Exception {
        new Server();
        System.out.println("Server Ready....");
        Thread.sleep(5 * 60 * 1000);
        System.out.println("Server exiting...");
        System.exit(0);
    }
}
```

**Spring 配置文件（`server-beans.xml`）**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:jaxws="http://cxf.apache.org/jaxws"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
                           http://www.springframework.org/schema/beans/spring-beans.xsd
                           http://cxf.apache.org/jaxws
                           http://cxf.apache.org/schemas/jaxws.xsd">
    <jaxws:endpoint id="ProjectManager"
                    implementor="spring.cxf.helloworld.HelloWorldImpl"
                    address="http://localhost:9000/HelloWorld">
    </jaxws:endpoint>
</beans>
```

> [!warning] 原文标注：id 与实现类名不一致
> 该例中 `id="ProjectManager"` 而 `implementor="spring.cxf.helloworld.HelloWorldImpl"`，**id 用的是另一个例子（4.4 ProjectManager）的名字**，疑似原文复制粘贴遗留。
> 功能上不受影响（`id` 只是 Spring 容器内的 bean 标识），但**复习时不要以为 `id` 必须等于服务名**。

**`<jaxws:endpoint>` 三要素：**

| 属性 | 含义 |
|---|---|
| `id` | 该 bean 在 Spring 容器中的唯一标识 |
| `implementor` | Web Service 的**实现类全限定名**（也可以 `implementorRef` 引用容器中已有 bean 实例） |
| `address` | 服务发布地址 |

##### ④ 客户端调用 —— 方式一：`<jaxws:client>`（推荐）

**Java 代码**

```java
public class Client {
    public static void main(String[] args) {
        ClassPathXmlApplicationContext context =
            new ClassPathXmlApplicationContext(new String[] {"/spring/cxf/helloworld/client/client-beans.xml"});
        HelloWorld helloWorld = (HelloWorld) context.getBean("client");
        System.out.println(helloWorld.sayHello("Rodeger "));
    }
}
```

**配置文件（`client-beans.xml`）**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:jaxws="http://cxf.apache.org/jaxws"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
                           http://www.springframework.org/schema/beans/spring-beans.xsd
                           http://cxf.apache.org/jaxws
                           http://cxf.apache.org/schemas/jaxws.xsd">
    <jaxws:client id="client"
                  serviceClass="spring.cxf.helloworld.HelloWorld"
                  address="http://localhost:9000/HelloWorld"/>
</beans>
```

> [!note] `<jaxws:client>` vs `<jaxws:endpoint>` 属性差异
> - 服务端用 `implementor`（**类/实例**）；
> - 客户端用 `serviceClass`（**接口 SEI**）。
> 因为客户端只需要接口定义来生成代理，不需要实现类。

##### ⑤ 客户端调用 —— 方式二：直接用 `JaxWsProxyFactoryBean` 作为工厂 bean

**Java 代码**

```java
public class CXFClient {
    public static void main(String[] args) {
        ClassPathXmlApplicationContext context =
            new ClassPathXmlApplicationContext(new String[] {"CXFClient-beans.xml"});
        HelloWorld helloWorld = (HelloWorld) context.getBean("client");
        System.out.println(helloWorld.sayHello("Rodeger "));
    }
}
```

**配置文件（`CXFClient-beans.xml`）**

```xml
<!-- 用工厂 bean 模式：client 由 clientFactory 的 create() 方法产出 -->
<bean id="client" class="spring.cxf.helloworld.CXFClient"
      factory-bean="clientFactory" factory-method="create"/>

<bean id="clientFactory" class="org.apache.cxf.jaxws.JaxWsProxyFactoryBean">
    <property name="serviceClass" value="spring.cxf.helloworld.HelloWorld" />
    <property name="address" value="http://localhost:9000/HelloWorld" />
</bean>
</beans>
```

> [!warning] 原文笔误标注
> 该配置片段中 `<bean id="client" class="spring.cxf.helloworld.CXFClient" .../>` 的 `class` 属性写得**不正确**。
> 按 `JaxWsProxyFactoryBean.create()` 的返回类型，`class` 应该是 **SEI 接口 `spring.cxf.helloworld.HelloWorld`**（实际上用 `factory-bean` + `factory-method` 时 `class` 属性通常**可以省略**，Spring 会从工厂方法返回类型推断）。
> 此外 `demo.cxf.helloworld` 与 `spring.cxf.helloworld` 两个包名在本章不同示例中混用，属原文不一致，如实标注。

> [!tip] 两种 Spring 客户端写法怎么选？
> **优先用 `<jaxws:client>`**（方式一）：语义清晰、由 CXF 命名空间处理器负责装配，还能直接在其内部配置 `<jaxws:inInterceptors>` / `<jaxws:outInterceptors>` / `<jaxws:features>` / `<jaxws:properties>` 等子元素做扩展。
> 方式二的「工厂 bean」写法是通用 Spring 技巧，仅在需要完全自定义工厂时才用。

#### 4.3 Servlet 容器中的 Web Services 实现

##### ① 4 个步骤

1. 创建一个 JAX-WS 服务 **Web 项目**
2. 编写一个对外发布的 Services 代码
3. **通过 Servlet 容器对外发布 Web Service**
4. 客户端调用 Web Service

##### ② 编写对外发布的 Services 代码

> 与上面（4.1 / 4.2）相同。

##### ③ 通过 Servlet 容器对外发布 Web Service

**`web.xml`**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xmlns="http://java.sun.com/xml/ns/javaee"
         xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_3_0.xsd"
         id="WebApp_ID" version="3.0">

   <!-- 指定 Spring 配置文件位置 -->
   <context-param>
      <param-name>contextConfigLocation</param-name>
      <param-value>WEB-INF/server-beans.xml</param-value>
   </context-param>

   <!-- 加载 Spring 容器：随 Web 应用启动而初始化 -->
   <listener>
      <listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
   </listener>

   <!-- 配置 CXF 的 Servlet -->
   <servlet>
     <servlet-name>CXFServlet</servlet-name>
     <servlet-class>
        org.apache.cxf.transport.servlet.CXFServlet
     </servlet-class>
     <load-on-startup>1</load-on-startup>
   </servlet>

   <servlet-mapping>
     <servlet-name>CXFServlet</servlet-name>
     <url-pattern>/*</url-pattern>
   </servlet-mapping>
</web-app>
```

**Spring 配置文件（`WEB-INF/server-beans.xml`）**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:http-conf="http://cxf.apache.org/transports/http/configuration"
       xmlns:jaxws="http://cxf.apache.org/jaxws"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
                           http://www.springframework.org/schema/beans/spring-beans.xsd
                           http://cxf.apache.org/transports/http/configuration
                           http://cxf.apache.org/schemas/configuration/http-conf.xsd
                           http://cxf.apache.org/jaxws
                           http://cxf.apache.org/schemas/jaxws.xsd">

<!-- 导入 CXF 为扩展 Spring 提供的几个 Schema，它们都在 cxf.jar 中 -->
<import resource="classpath:META-INF/cxf/cxf.xml"/>
<import resource="classpath:META-INF/cxf/cxf-extension-soap.xml"/>
<import resource="classpath:META-INF/cxf/cxf-servlet.xml"/>

<!--
    id：表示所定义的 bean 在 spring 容器中的唯一标识
    implementor：指定 webservice 的实现类，或者引用容器中另一个已有的 bean 实例
    address：指定所创建的 web service 地址，因为 cxf 不知道该 web 应用对应的 URL，
             也不知道 web 服务器的端口，因此 address 是一个相对地址，
             CXF 将会在运行时动态确定服务器地址
-->
<jaxws:endpoint id="HelloWorld"
                implementor="demo.cxf.helloworld.HelloWorldImpl"
                address="/HelloWorld"/>
</beans>
```

> [!note] 核心考点：**Servlet 容器下 `address` 必须是相对地址**
> 这是 4.3 与 4.2 最本质的区别：
>
> | 场景 | `address` 写法 | 原因 |
> |---|---|---|
> | 4.2 独立 Spring 容器 | `http://localhost:9000/HelloWorld`（**绝对**） | CXF 自己起 HTTP 服务器，**必须**自己知道 IP 和端口 |
> | 4.3 Servlet 容器 | `/HelloWorld`（**相对**） | CXF **不知道**该 Web 应用对应的 URL，也**不知道** Web 服务器的端口；由容器（Tomcat/Jetty）决定，CXF 在**运行时动态确定** |
>
> 最终实际 URL = `http://<host>:<port>/<contextPath>/<servletPath>/HelloWorld`，加上 `?wsdl` 即 `.../HelloWorld?wsdl`。

> [!note] 三个 `import` 的作用

| import 资源 | 作用 |
|---|---|
| `classpath:META-INF/cxf/cxf.xml` | CXF **核心** Spring 配置：`Bus` 及各扩展的 bean 定义 |
| `classpath:META-INF/cxf/cxf-extension-soap.xml` | **SOAP** 绑定的扩展（SOAP 11/12 绑定工厂、拦截器） |
| `classpath:META-INF/cxf/cxf-servlet.xml` | **Servlet 传输**相关的扩展（HTTP transport、destination registry、servlet controller） |

> [!warning] 易错点：CXF 2.x 与 3.x 的 import 差异
> 本书（CXF 2.3.3）需要**显式 import 这三个文件**。
> 在 **CXF 3.x** 中 `cxf-extension-soap.xml` 已被**移除/合并**（SOAP 绑定默认已注册），只保留 `cxf.xml`、`cxf-servlet.xml`（以及可选 `cxf-extension-*.xml`）。
> 若在 3.x 中照抄 2.x 配置会报 `FileNotFoundException: class path resource [META-INF/cxf/cxf-extension-soap.xml] cannot be opened`。**这是版本迁移的高频坑。**

**`web.xml` 关键元素速查：**

| 元素 | 值 | 作用 |
|---|---|---|
| `<context-param>` `contextConfigLocation` | `WEB-INF/server-beans.xml` | 告诉 `ContextLoaderListener` 去哪加载 Spring 配置 |
| `<listener>` | `org.springframework.web.context.ContextLoaderListener` | Web 应用启动时**加载 Spring 容器** |
| `<servlet>` | `org.apache.cxf.transport.servlet.CXFServlet` | CXF 的前端 Servlet，负责把所有请求分发给 `Bus` 上注册的 endpoint |
| `<load-on-startup>` | `1` | 容器启动时即初始化 Servlet（**不等第一个请求**） |
| `<url-pattern>` | `/*` | 拦截所有请求交给 CXF 处理 |

##### ④ 客户端调用 Web Service

客户端代码与 4.2 完全一致（不因服务端部署方式改变而变化）：

```java
public class Client {
    public static void main(String[] args) {
        ClassPathXmlApplicationContext context =
            new ClassPathXmlApplicationContext(new String[] {"/spring/cxf/helloworld/client/client-beans.xml"});
        HelloWorld helloWorld = (HelloWorld) context.getBean("client");
        System.out.println(helloWorld.sayHello("Rodeger "));
    }
}
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:jaxws="http://cxf.apache.org/jaxws"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
                           http://www.springframework.org/schema/beans/spring-beans.xsd
                           http://cxf.apache.org/jaxws
                           http://cxf.apache.org/schemas/jaxws.xsd">
    <jaxws:client id="client"
                  serviceClass="spring.cxf.helloworld.HelloWorld"
                  address="http://localhost:9000/HelloWorld"/>
</beans>
```

> [!warning] 注意地址要跟着服务端变
> 客户端的 `address` 是**绝对地址**，必须与 Servlet 容器中的实际 URL 一致（含 contextPath 与端口，如 `http://localhost:8080/cxf-demo/HelloWorld`）。
> 原文示例沿用 `http://localhost:9000/HelloWorld`，与 Servlet 容器部署的端口不一致，**实际运行需修改**。如实标注。

#### 4.4 采用 Map 并基于 JAX-WS 规范的前端实现

> [!abstract] 4.4 主线
> 本节解决一个真实痛点：**JAXB 不能直接映射 `java.util.Map`**（Map 没有对应的 XML Schema 结构，且 JAXB 需要具体类型）。
> 解法是经典的「**中间类型 + `XmlAdapter`**」三步法：`StringProjectMap`（可映射的中间结构）→ `StringProjectMapAdapter`（`XmlAdapter` 双向转换器）→ SEI 方法上标 `@XmlJavaTypeAdapter`。

##### ① 5 个创建步骤

1. 创建一个服务端点接口（SEI）以及相关对象（**包括 HashMap**）与注释
2. 编写发布这个 Java 程序为 Web Services 的服务端程序
3. 编写客户端
4. 发布
5. 客户端调用

##### ② 定义 Java Bean：`Project`

```java
public class Project {
    private String projectID;
    private String projectName;
    private String projectDescribe;

    public String getProjectID() { return projectID; }
    public void setProjectID(String projectID) { this.projectID = projectID; }

    public String getProjectName() { return projectName; }
    public void setProjectName(String projectName) { this.projectName = projectName; }

    public String getProjectDescribe() { return projectDescribe; }
    public void setProjectDescribe(String projectDescribe) { this.projectDescribe = projectDescribe; }
}
```

> [!note] 考点：这是标准 JavaBean
> 必须提供 **无参构造（默认）+ getter/setter**，**JAXB** 默认按 `PUBLIC_MEMBER`（public getter/setter 对）访问属性。
> 属性顺序按字母序或按 `@XmlType` 的 `propOrder`——未指定时 JAXB 2.x 默认按**字母序**输出，可能与字段声明顺序不同，这点常被忽略。

##### ③ 定义中间类型：`StringProjectMap`

```java
// 用于告诉 Apache CXF 框架有一种新的数据类型 StringProjectMap
@XmlType(name="StringProjectMap")
@XmlAccessorType(XmlAccessType.FIELD)
public class StringProjectMap {
    @XmlElement(nillable=false, name="entry")
    List<StringProjectEntry> entries = new ArrayList<StringProjectEntry>();

    public List<StringProjectEntry> getEntries() {
        return entries;
    }

    @XmlType(name="IdentifiedProject")
    @XmlAccessorType(XmlAccessType.FIELD)
    static class StringProjectEntry {
        @XmlElement(required=true, nillable=false)
        String id;
        Project project;

        public String getId() { return id; }
        public void setId(String id) { this.id = id; }

        public Project getProject() { return project; }
        public void setProject(Project project) { this.project = project; }
    }
}
```

**注解逐条解析：**

| 注解 | 位置 | 作用 |
|---|---|---|
| `@XmlType(name="StringProjectMap")` | 类 | 在 XML Schema 中生成的**复杂类型名**为 `StringProjectMap` |
| `@XmlAccessorType(XmlAccessType.FIELD)` | 类 | 指定 JAXB 直接读取**字段**（而非 getter/setter），因此 `entries`、`id`、`project` 即使是非 public 也能被映射 |
| `@XmlElement(nillable=false, name="entry")` | 字段 `entries` | 生成的元素名为 `entry`，**不允许为 null** |
| `@XmlType(name="IdentifiedProject")` | 内部静态类 | 生成类型名 `IdentifiedProject`（即 Map 的一个 `Entry`） |
| `@XmlElement(required=true, nillable=false)` | 字段 `id` | 元素**必填**且不可为 null |

> [!warning] 易错点：`@XmlAccessorType(XmlAccessType.FIELD)` 必须与字段可见性配合
> 用了 `FIELD` 后，JAXB **只看字段、不看 getter/setter**。因此字段上的注解（`required`、`nillable`、`name`）才生效；
> 若误用默认的 `PUBLIC_MEMBER`，`String id;`（包级私有）会被**忽略**，导致映射出空元素。
> 另外内部静态类 `StringProjectEntry` 上写的是 `@XmlType(name="IdentifiedProject")`，而字段名是 `entry`——**类型名（`IdentifiedProject`）与元素名（`entry`）是两个不同概念**，不要混淆。

##### ④ 定义适配器：`StringProjectMapAdapter`

```java
// 该类实现新数据类型 StringProjectMap 的适配处理
public class StringProjectMapAdapter extends XmlAdapter<StringProjectMap, Map<String, Project>> {

    // XML → Java：把 StringProjectMap 还原成 LinkedHashMap
    @Override
    public Map<String, Project> unmarshal(StringProjectMap v) throws Exception {
        Map<String, Project> map = new LinkedHashMap<String, Project>();
        for (StringProjectMap.StringProjectEntry e : v.getEntries()) {
            map.put(e.getId(), e.getProject());
        }
        return map;
    }

    // Java → XML：把 Map 拆成 entry 列表
    @Override
    public StringProjectMap marshal(Map<String, Project> v) throws Exception {
        StringProjectMap map = new StringProjectMap();
        for (Map.Entry<String, Project> e : v.entrySet()) {
            StringProjectMap.StringProjectEntry iue = new StringProjectMap.StringProjectEntry();
            iue.setId(e.getKey());
            iue.setProject(e.getValue());
            map.getEntries().add(iue);
        }
        return map;
    }
}
```

**`XmlAdapter<BoundType, ValueType>` 泛型含义（极易搞反）：**

| 泛型位 | 名称 | 本例取值 | 含义 |
|---|---|---|---|
| 第 1 个 | `ValueType`（**XML 侧**） | `StringProjectMap` | **JAXB 能直接映射**的中间类型，出现在 XML/Schema 里 |
| 第 2 个 | `BoundType`（**Java 侧**） | `Map<String, Project>` | **业务代码真正使用**的类型，JAXB 原本映射不了 |

> [!warning] 高频考点：`XmlAdapter` 两个泛型参数的顺序
> `XmlAdapter<ValueType, BoundType>` = **`<XML 能处理的类型, 业务用的类型>`**。
> 记忆法：**`marshal` 的参数类型是第二个泛型**（`marshal(BoundType v)` → 返回 `ValueType`）；**`unmarshal` 的参数类型是第一个泛型**（`unmarshal(ValueType v)` → 返回 `BoundType`）。
> 本例 `marshal(Map<String,Project> v)`、`unmarshal(StringProjectMap v)` 正好印证。
> 写反会导致编译错误或运行时 ClassCastException。

> [!note] 为什么 `unmarshal` 用 `LinkedHashMap` 而不用 `HashMap`？
> 实现类里放的是 `HashMap`（无序），适配器还原时用了 **`LinkedHashMap`**（保持遍历顺序）。
> 这保证了**客户端按服务端发送顺序遍历 entry**，便于测试与日志比对；但严格说 `Map` 语义不保证顺序，**不要依赖它做业务逻辑排序**。

##### ⑤ 编写 SEI 与实现类

```java
@WebService(targetNamespace="http://webservices.cxf.demo/", name="ProjectManager")
@SOAPBinding(style=Style.RPC, use=Use.LITERAL)
public interface ProjectManager {
    @XmlJavaTypeAdapter(StringProjectMapAdapter.class)
    public Map<String, Project> getProjectMap();
}
```

```java
@WebService(serviceName="ProjectManagerImplService",
            portName="ProjectManagerImplPort",
            targetNamespace="http://webservices.cxf.demo/",
            endpointInterface="demo.cxf.webservices.ProjectManager")
public class ProjectManagerImpl implements ProjectManager {
    private Project project;
    private Map<String, Project> projectMap;

    public ProjectManagerImpl() {
        project = new Project();
        project.setProjectID("defaultId");
        project.setProjectName("defaultName");
        project.setProjectDescribe("defaultProjectDescribe");

        projectMap = new HashMap<String, Project>();
        projectMap.put(project.getProjectID(), project);
    }

    @Override
    public Map<String, Project> getProjectMap() {
        return projectMap;
    }
}
```

**SEI 注解解析：**

| 注解 | 属性 | 含义 |
|---|---|---|
| `@WebService` | `targetNamespace="http://webservices.cxf.demo/"` | WSDL 的目标命名空间（通常是**包名倒序**） |
| `@WebService` | `name="ProjectManager"` | `<wsdl:portType>` 的名字 |
| `@SOAPBinding` | `style=Style.RPC` | **RPC 风格**（而非 `DOCUMENT`）：SOAP Body 里以「操作名 + 参数」形式组织 |
| `@SOAPBinding` | `use=Use.LITERAL` | **字面量**编码（而非 `ENCODED`/SOAP Encoding）：消息体直接是 XML Schema 实例 |
| `@XmlJavaTypeAdapter` | `StringProjectMapAdapter.class` | 告诉 JAXB：映射 `Map<String,Project>` 时走这个适配器 |

> [!warning] 重要考点：`RPC/LITERAL` vs `DOCUMENT/LITERAL`
> | 组合 | 说明 | 现状 |
> |---|---|---|
> | `RPC/ENCODED` | 最老，用 SOAP Encoding 规则 | **已废弃**，WS-I Basic Profile 不支持 |
> | `RPC/LITERAL` | Body 直接以操作名为根元素，参数作为子元素；**不是 Schema 可校验的** | 本例使用；兼容性一般 |
> | `DOCUMENT/LITERAL`（默认） | Body 是**符合 Schema 的文档** | **WS-I 推荐、CXF/JAX-WS 默认**，应优先使用 |
> | `DOCUMENT/LITERAL wrapped` | CXF/JAX-WS 默认且最常用 | 生产首选 |
>
> 本例显式指定 `Style.RPC` 是**为了演示**，新项目不要模仿。

> [!note] 实现类 `@WebService` 的 4 个属性

| 属性 | 值 | 含义 |
|---|---|---|
| `serviceName` | `ProjectManagerImplService` | `<wsdl:service>` 的名字 |
| `portName` | `ProjectManagerImplPort` | `<wsdl:port>` 的名字 |
| `targetNamespace` | `http://webservices.cxf.demo/` | 目标命名空间（**必须与 SEI 一致**，否则绑定不上） |
| `endpointInterface` | `demo.cxf.webservices.ProjectManager` | **显式指定 SEI 全限定名**——当实现类实现多个接口或有歧义时必须写 |

##### ⑥ 启动服务

```java
public class Server {
    public Server() {
        System.out.println("Starting Server");
        ProjectManager helloWorld = new ProjectManagerImpl();
        String address = "http://localhost:9000/ProjectManager";
        Endpoint.publish(address, helloWorld);
    }

    public static void main(String[] args) throws Exception {
        new Server();
        System.out.println("Server Ready....");
        Thread.sleep(5 * 60 * 1000);
        System.out.println("Server exiting...");
        System.exit(0);
    }
}
```

##### ⑦ 客户端调用

```java
public class CXFClient {
    public static void main(String[] args) {
        System.out.println("Starting Client");
        // 定义 JaxWs 的代理工厂
        JaxWsProxyFactoryBean factory = new JaxWsProxyFactoryBean();
        // 设置 JaxWs 代理工厂的属性，包括服务类和地址
        factory.setServiceClass(ProjectManager.class);
        factory.setAddress("http://localhost:9000/ProjectManager");

        // 获取服务类的对象并处理
        ProjectManager projectManager = (ProjectManager) factory.create();
        Map<String, Project> projectMap = projectManager.getProjectMap();
        for (Map.Entry<String, Project> currentProject : projectMap.entrySet()) {
            System.out.println(currentProject.getKey() + ": " + currentProject.getValue().getProjectName());
        }
        System.exit(0);
    }
}
```

> [!note] 关键观察：客户端侧**完全感知不到** `XmlAdapter`
> 客户端代码拿到的是**干净的 `Map<String, Project>`**，直接 `entrySet()` 遍历。
> `StringProjectMap` 这个中间类型只存在于「线上 XML」和「适配器内部」，**对业务代码透明**。
> 这正是 `@XmlJavaTypeAdapter` 的设计价值：**把「不可映射类型」的映射复杂度封装在适配器里，不污染 API**。

##### ⑧ 4.4 全链路数据流（复习主线）

```text
服务端 Java:  HashMap<String,Project>
        │  marshal(StringProjectMapAdapter)
        ▼
JAXB 中间类型: StringProjectMap { List<StringProjectEntry> entries }
        │  JAXB 按 @XmlType / @XmlElement 映射
        ▼
XML 报文:     <entry><id>defaultId</id><project>...</project></entry>
        │  HTTP 传输
        ▼
客户端 JAXB:  StringProjectMap
        │  unmarshal(StringProjectMapAdapter)
        ▼
客户端 Java:  LinkedHashMap<String,Project>
```

> [!question] 自测
> 1. 为什么 JAXB 不能直接映射 `Map`？
> 2. `XmlAdapter<StringProjectMap, Map<String,Project>>` 中哪个是 `BoundType`？
> 3. `@XmlAccessorType(XmlAccessType.FIELD)` 与默认 `PUBLIC_MEMBER` 的区别？
>
> **答**：① `Map` 是**泛型接口、无具体类型信息**（类型擦除），且没有对应的 XML Schema 构造，JAXB 需要具体可实例化的类型；② **`Map<String,Project>` 是 `BoundType`（第 2 个）**；③ `FIELD` 直接读字段（读私有字段也行），`PUBLIC_MEMBER` 只读 public 字段 + public getter/setter 对。

#### 第 4 章 小结与高频考点

> [!note] 四种发布/调用形态对比（本章最重要的一张表）

| 维度 | 4.1 内置服务器 | 4.2 Spring 容器 | 4.3 Servlet 容器 | 4.4 Map 类型 |
|---|---|---|---|---|
| 发布方式 | `Endpoint.publish()` | `ClassPathXmlApplicationContext` + `<jaxws:endpoint>` | `CXFServlet` + `<jaxws:endpoint>` | `Endpoint.publish()` |
| 生命周期托管 | main 线程 `sleep` | Spring 容器 | **Web 容器** | main 线程 `sleep` |
| `address` | 绝对 `http://localhost:9000/...` | 绝对 | **相对 `/HelloWorld`** | 绝对 |
| 是否需要 `web.xml` | 否 | 否 | **是** | 否 |
| 是否 import cxf.xml 等 | 否（隐式） | 否（示例未写） | **是（3 个 import）** | 否 |
| 客户端写法 | `Service.create` / `JaxWsProxyFactoryBean` | `<jaxws:client>` / 工厂 bean | 同 4.2 | `JaxWsProxyFactoryBean` |
| 适用 | 学习/测试 | 独立 Java 应用 | **生产 Web 部署** | 复杂类型演示 |

> [!warning] 本章三处原文不一致（考试/复习时留意）
> 1. 4.2 服务端 `id="ProjectManager"` 与 `implementor="...HelloWorldImpl"` 不匹配（疑为复制遗留）；
> 2. 4.2 方式二 `<bean id="client" class="...CXFClient">` 的 class 写法有误（应为 SEI 接口或省略）；
> 3. 4.3 客户端 `address` 仍写 `http://localhost:9000/HelloWorld`，与 Servlet 容器端口不符。
> 另：包名 `demo.cxf.helloworld` 与 `spring.cxf.helloworld` 在不同示例中混用。
## 第三部分 Apache CXF 的架构体系（第 5 章）

> [!abstract] 第 5 章主线（**全书最重要的一章**）
> 第 5 章把 CXF 拆成 8 类组件：**总线（Bus）、消息与拦截器（Messaging/Interceptors）、前端（Frontend）、服务模型（Service Model）、数据绑定（Data Bindings）、绑定（Bindings）、传输（Transport）、注解（Annotations）**。
> 一句话记忆：**`Bus` 是主干和共享资源池；`Frontend` 面向开发者；`Service Model` 是内部契约描述；`DataBinding` 管 Java↔XML；`Binding` 管消息格式（SOAP/XML）；`Transport` 管怎么发出去（Conduit/Destination）；`Interceptor` 横切一切**。
> 理解了 5.2 的 Bus 类图和 5.4 的 Frontend 类图，后面所有配置与 API 调用都能「对号入座」。

> [!tip] 复习建议
> 本章要能**默画两张图**：① Bus 类图（`BusFactory` → `Bus` → `CXFBusImpl` → `ExtensionManagerBus`，顶层接口 `InterceptorProvider`）；② Frontend 类图（`AbstractEndpointFactory` ← `AbstractWSDLBasedEndpointFactory` ← `ServerFactoryBean` / `ClientFactoryBean` / `ClientProxyFactoryBean`）。

### 第 5 章 Apache CXF 的架构体系

#### 5.1 Apache CXF 的核心架构

CXF 核心架构主要由 **8 类组件**组成：

| # | 组件 | 英文 | 一句话职责 | 对开发者可见？ |
|---|---|---|---|---|
| 1 | 总线组件 | `Bus` | 架构主干，共享资源的配置场所 | 可见（可扩展/替换） |
| 2 | 前端编程组件 | `Frontend` | 服务端/客户端的编程模型（JAX-WS / JAX-RS / 简单前端 / JavaScript） | **可见（主要使用面）** |
| 3 | 消息和拦截器组件 | `Messaging` / `Interceptors` | 通用消息层 + 拦截器链 | 可见（可自定义拦截器） |
| 4 | 服务模型组件 | `Service Model` | 服务的内部描述（`ServiceInfo`、`Service`） | **不可见** |
| 5 | 数据绑定组件 | `Data Bindings` | XML ↔ Java 映射 | **可见** |
| 6 | WSDL 绑定组件 | `Bindings` | 在传输协议之上提供具体格式/协议映射（SOAP / XML / REST） | 半可见 |
| 7 | 传输协议组件 | `Transport` | 具体传输（HTTP / JMS / Local...），含 `Conduit` 与 `Destination` | 可见（配置 Conduit） |
| 8 | 注释组件 | `Annotations` | 注解驱动（`@WebService`、`@XmlJavaTypeAdapter` 等） | **可见** |

> [!info] 建议复习原书图表：第 5 章核心架构总图（5.1 / 5.2 节）
> 图呈「**上下夹住 Bus**」的布局：Bus 横条居中，其内标注 `Bus 接口 / BusFactory / BusException`；
> 上方箭头向下指向 Bus 的是 `Messaging 组件`、`Interceptor 组件`、`Transport 组件`、`Databinding 组件`；
> 下方箭头向上指向 Bus 的是 `Frontend 组件`、`ServiceModel 组件`、`Binding 组件`、`WS-Support 组件`。
> **核心结论**：**Bus 是所有组件的汇聚点与装配中心**——上层的消息/拦截器/传输/数据绑定和下层的前端/服务模型/绑定/WS 支持，全部**注册到 Bus 上**并通过 Bus 互相发现；这正是 CXF「可插拔」的**结构基础**。

> [!note] 记忆框架：一条消息的完整旅程
> ```text
> 开发者代码（Frontend: JAX-WS/JAX-RS/简单前端）
>         ↓ 构建
> Service Model（ServiceInfo：接口/绑定/端点 + Service：数据绑定/拦截器/属性）
>         ↓ 运行时
> Message / Exchange（通用消息层）
>         ↓ 逐 Phase 加工
> InterceptorChain（In 链 / Out 链 / Fault 链）
>         ↓ 序列化
> DataBinding（JAXB / Aegis / XMLBeans / MTOM）→ Binding（SOAP / XML）
>         ↓ 发送
> Transport（Conduit 出站 / Destination 入站；HTTP / JMS / Local）
> ```
> 而 **Bus 全程提供这些组件的注册与查找**。

#### 5.2 总线（Bus）介绍

> [!abstract] 5.2 主线
> `[[Bus]]` 是 **CXF 的架构主干**，职责有二：**① 共享资源的配置场所**（类似 Spring 的 `ApplicationContext`）；**② CXF 的资源管理者与调度者**。

##### 5.2.1 Bus 的两大职责

**职责一：为共享资源提供可配置的场所**

- 类似 **Spring 的 `ApplicationContext`**；
- 通过对 `Bus` 进行扩展，可以方便地**容纳自己的资源，或替换现有资源**；
- **默认 `Bus` 实现基于 Spring**，通过**依赖注入**在运行时将组件串起来；
- `BusFactory` 负责 `Bus` 的创建，**默认的 `BusFactory` 是 `SpringBusFactory`**，对应默认的 `Bus` 实现；
- 在构造过程中，`SpringBusFactory` 会**搜索 `META-INF/cxf`（包含在 CXF 的 jar 中）下的所有 bean 配置文件**，根据这些配置文件构建 `ApplicationContext`；
- **开发者也可以通过自己的配置文件定制 `Bus`**。

**职责二：CXF 的资源管理者和调度者**

- 通过 `Bus` 的调度，开发人员可以在 CXF 运行环境中**共享资源**。共享资源包括：**WSDL 管理、数据绑定管理**等；
- 同时它是**调度器**：开发人员对 CXF 框架进行的业务处理，**最终都转换到对 `Bus` 的调用**；
- 它**不是静态组件**，可以**动态扩展**；
- 它通过**各种接口**去支持**多种数据绑定**、实现**多种协议交换**。

> [!note] 核心结论（必背）
> **一切对 CXF 的操作，最终都落到对 `Bus` 的调用。**
> `Bus` 不是「一个配置对象」而是「**运行时的根**」：Endpoint、Conduit、Destination、DataBinding、Interceptor 都是从 `Bus` 上的 `ExtensionManager` 里取出来的。

##### 5.2.2 Bus 的架构位置图（原书插图）

```text
Messageing 组件   Interceptor 组件   Transport 组件   Databinding 组件
      ↓                 ↓                  ↓                 ↓
 |------------------------------------------------------------|
 |                            Bus                              |
 |  Bus 接口              BusFactory            BusException    |
 |------------------------------------------------------------|
      ↑                 ↑                  ↑                ↑
Frontend 组件    ServiceModel 组件    Binding 组件     WS-Support 组件
```

> 默认 `Bus` 实现基于 Spring 模式，采用**插件方式**来装配其他组件，如 Messaging 组件、Interceptor 组件、Transport 组件等。

##### 5.2.3 `META-INF/cxf` 目录下的 3 个 bean 配置文件

| 文件 | 作用 |
|---|---|
| `META-INF/cxf/cxf.xml` | **仅仅配置 CXF 核心内容** |
| `META-INF/cxf/cxf-extension.xml` | 配置 CXF 的**扩展内容**，如 JMS、JAX-WS 等 |
| `META-INF/cxf/cxf-property-editors.xml` | 属性编辑器配置（Spring 类型转换用） |

> [!warning] 与 4.3 节 import 列表的差异
> 4.3 的 Servlet 示例 import 的是 `cxf.xml`、`cxf-extension-soap.xml`、`cxf-servlet.xml` 三个；
> 5.2 说的是 `cxf.xml`、`cxf-extension.xml`、`cxf-property-editors.xml` 三个。
> **两者并不矛盾**：`META-INF/cxf/` 目录下**实际有多个** bean 配置文件（还有 `cxf-servlet.xml`、`cxf-extension-soap.xml`、`cxf-extension-jaxrs.xml` 等），5.2 只列举了其中 3 个最具代表性的。
> 复习时记住：**`cxf.xml` = 核心，`cxf-extension*.xml` = 扩展，`cxf-servlet.xml` = Servlet 传输扩展**。

##### 5.2.4 Bus 的类图（原书插图，**重点必背**）

```text
                                                    extends
                        InterceptorProvider <---------------- AbstractBasicInterceptorProvider (abstract)
                                 ↑ extends                              ↑ extends
                        0..*     ↑                                      ↑
BusFactory (abstract) ----------> Bus <--------------------------- CXFBusImpl
     ↑                  ↑                                              ↑
     ↑ extends          ↑ extends                                      ↑ extends
     ↑                  ↑                                              ↑
CXFBusFactory      SpringBusFactory                            ExtensionManagerBus
```

**类图要点解析（原文 3 条）：**

| # | 要点 | 说明 |
|---|---|---|
| ① | **设计模式** | `Bus` 组件采用**工厂模式**（`BusFactory` 创建 `Bus`）和**桥梁模式**（抽象与实现分离）。**`InterceptorProvider` 是最顶层接口**。`Bus` 接口通过 `SpringBusFactory` 工厂创建，`Bus` 接口实现类是 `CXFBusImpl`。**`CXFBusImpl` 在 `cxf.xml` 中定义**。`ExtensionManagerBus` 实现 `Bus` 的扩展性 |
| ② | **可插拔装配** | CXF 提供对多种 **Data Bindings、Binding、Transport** 的可插拔配置，**只需在类路径中添加相关 jar 包**，CXF 的 `Bus` 就会**自动加载**这些模块，并调用相关接口创建 Data Bindings、Binding、Transport |
| ③ | **`cxf.xml` 分析** | `<bean id="cxf" class="org.apache.cxf.bus.CXFBusImpl" destroy-method="shutdown"/>` —— `CXFBusImpl` 是 `Bus` 的默认实现类。**在其他配置文件中，都会引入该 bean 定义** |

> [!note] 核心考点：可插拔是怎么实现的？
> 机制 = **类路径扫描 + Spring bean 装配**：
> 1. 把 `cxf-rt-transports-jms`、`cxf-rt-databinding-aegis` 等 jar 放进 classpath；
> 2. 这些 jar 里自带 `META-INF/cxf/cxf-extension-*.xml`（或 3.x 的 `META-INF/cxf/bus-extensions.txt`）；
> 3. `SpringBusFactory` 扫描并加载它们，把 `TransportFactory` / `DataBinding` / `BindingFactory` 注册进 `Bus` 的 `ExtensionManager`；
> 4. 运行时按 `namespace`/`transportId` 从 `Bus` 上查出来用。
>
> **结论：加 jar 就等于加能力，无需改代码。**

> [!note] `destroy-method="shutdown"` 的意义
> `Bus` 持有线程池（WorkQueue）、连接池（HTTPConduit）等资源，必须在关闭时释放。
> Spring 容器销毁 `id="cxf"` 这个 bean 时调用 `shutdown()`，**避免线程/连接泄漏**。这是把 CXF 嵌进 Web 应用时最容易漏的一步。

> [!tip] `CXFBusFactory` vs `SpringBusFactory`
> | 工厂 | 特点 |
> |---|---|
> | `CXFBusFactory` | 不依赖 Spring，**纯 Java 方式**创建 Bus（早期/轻量场景） |
> | `SpringBusFactory`（**默认**） | 基于 Spring `ApplicationContext` 创建，支持 XML 扩展装配，**生产默认** |
>
> 可通过系统属性 `org.apache.cxf.bus.factory` 或 `-Dcxf.bus.factory` 切换。

#### 5.3 消息（Messaging）和拦截器（Interceptors）组件

> [!abstract] 5.3 主线
> CXF **是建立在通用消息层（Message）上的应用框架**。其构成包括：**消息组件、拦截器组件、相位（Phase）组件**。
> 拦截器组件包括**拦截器**和**拦截器链**；**拦截器是基本的功能单位**。

##### 5.3.1 消息层与拦截器的基本定位

- CXF 通过**划分处理和发送消息的方式**来构建一个灵活的架构，它可以在**处理过程中重新配置任何节点**，这给予 CXF **暂停以及恢复拦截器链条**的能力。

> [!note] 核心结论
> 「可以暂停/恢复拦截器链」是 CXF 拦截器机制的**关键能力**，也是**异步调用**（第 14 章）的实现基础：
> 一个请求发出后，链可以 `pause()`，等响应回来再 `resume()`，中间不占用线程。

##### 5.3.2 Messaging 组件的两个核心接口

| 接口 | 职责 |
|---|---|
| **`Message` 接口** | CXF 传递信息的**基础**；所有的操作都是通过转换成一定的消息格式传输的。`Message` 接口和 `Interceptor` 接口结合起来执行处理操作 |
| **`Exchange`（交换器）接口** | 它不仅进行消息的转换，还可以**转换特定属性**（承载 in/out/fault 消息与属性容器） |

> [!warning] 易错点：Message 与 Exchange 的关系
> - `Message` = **一条**消息（请求或响应），携带内容（`Content`）、头、属性；
> - `Exchange` = **一次**交换（会话），持有 `inMessage` / `outMessage` / `faultMessage`，以及 `oneway`、`synchronous` 等属性。
> - 二者是 **1 个 Exchange : 多个 Message** 的关系。**同一次调用内共享状态应放 Exchange，不要放 Message**（Message 在 in/out 之间会切换）。

- **消息组件对开发人员不可见**，但开发人员定义的**数据绑定、协议绑定，最终转换为消息组件的处理机制**。

##### 5.3.3 拦截器与拦截器链的依赖关系

- **拦截器和拦截器链同时出现**；
- 拦截器链**依赖**拦截器接口（**组合模式**）；
- 同时，**拦截器和拦截器链接口又依赖消息接口**。

> [!info] 依赖关系图（可默画）
> ```text
> InterceptorChain ──依赖──> Interceptor      （组合模式：链由多个拦截器组成）
>        │                       │
>        └───────────┬───────────┘
>                    ↓ 依赖
>                 Message
> ```

##### 5.3.4 自定义拦截器的价值

> 通过定制 `Interceptors`，可以在**不修改核心模块**的情况下，**动态添加功能**，如**日志记录、SOAP 消息处理**等。

> [!note] 典型内置拦截器（复习时对照第 9/14 章）
> | 拦截器 | 用途 |
> |---|---|
> | `LoggingInInterceptor` | 打印入站消息（请求/响应） |
> | `LoggingOutInterceptor` | 打印出站消息 |
> | `WSS4JInInterceptor` / `WSS4JOutInterceptor` | **WS-Security** 签名/加密/用户名令牌 |
> | `SoapPreProtocolOutInterceptor` 等 | SOAP 协议处理 |
> | `AttachmentInInterceptor` / `AttachmentOutInterceptor` | **MTOM** 附件处理 |

##### 5.3.5 CXF 实现拦截器的原理：动态代理

> [!info] 建议复习原书图表：第 5 章 5.3 节「拦截器动态代理原理图」
> 图为两个方框：左侧 `Proxy`（含 `speak()`）、右侧 `Class`（含 `speak()`），中间双向箭头相连；`Caller` 指向 `Proxy`，箭头链上标注 `Interceptor`。
> **核心结论**：**拦截器本质是对目标对象生成动态代理**——调用方（`Caller`）拿到的不是原始对象而是代理，代理在调用原始方法（`Class.speak()`）前后插入拦截逻辑。这解释了为什么 CXF 客户端 `factory.create()` 返回的是「代理」而非真实实现。

```text
Caller ----> Proxy                   Class
            +--------+            +--------+
            | speak()|----------->| speak()|
            |        |<-----------|        |
            +--------+            +--------+
             Interceptor            原始方法
```

> 开发人员在希望关注点插入自己的程序处理，可使用**拦截器绑定到需要它的方法**。实际上就是**对目标对象生成一个动态代理**。

##### 5.3.6 `Interceptor` 接口的两个方法

```java
public abstract interface Interceptor<T extends Message> {
    public abstract void handleMessage(T paramT) throws Fault;  // 正常消息处理
    public abstract void handleFault(T paramT);                 // 出错消息处理
}
```

> [!warning] **线程安全红线（高频考点）**
> 在实现具体 `Interceptor` 中，**千万别调用 Interceptor 内部的成员变量**。
> 原因：**Interceptor 是面向消息来进行处理的，每个 Interceptor 都有可能运行在不同的线程中**；如果调用了 Interceptor 中的内部成员变量，会造成**线程安全问题**。
>
> ✅ 正确做法：
> - 需要跨拦截器传递数据 → 放到 `Message` 或 `Exchange` 上（`message.put(key, value)` / `exchange.put(...)`）；
> - 需要配置 → 在构造时注入**不可变**的 final 字段（只读不写）；
> - 需要计数 → 用 `AtomicXxx` 或放到外部 Bean。

##### 5.3.7 `InterceptorChain` 的能力清单

CXF 使用 `InterceptorChain` 实现拦截器链，该接口的能力分四类：

| 类别 | 方法 | 说明 |
|---|---|---|
| **配置** | `add`、`remove` | 用于配置拦截器 |
| **控制消息处理** | `doIntercept`、`pause`、`resume`、`reset`、`abort` | 执行链、暂停、恢复、重置、中止 |
| **交付不正确处理** | `getFaultObserver()` | 把错误交给 Fault 观察者 |
| **灵活控制处理顺序** | `doInterceptStartingAfter`、`doInterceptStartingAt` | 从**某个拦截器之后 / 某个拦截器处**开始执行 |

> [!note] 核心考点：为什么需要 `pause` / `resume`？
> 这是 **异步（Asynchronous）** 与 **oneway + 回调** 场景的基础：
> 出站链执行到传输拦截器时，若判定为异步调用，链 `pause()` 并释放线程；响应到达后由传输层 `resume()` 链，继续执行剩余拦截器。
> **没有 pause/resume 就没有 CXF 的异步客户端。**

##### 5.3.8 `InterceptorProvider` 接口

- `InterceptorProvider` 接口是**核心接口的基础**；
- **`Bus` 都继承它**；
- 它的 `getInInterceptors()` 可以获得 **In** 的 `Interceptor`；
- 它的 `getOutInterceptors()` 可以获取 **out** 的 `Interceptor`；
- **这些 Interceptor 都是开发者添加的**。

> [!note] `InterceptorProvider` 的继承譜系（重要）
> ```text
> InterceptorProvider（最顶层接口）
>      ↑ extends
> AbstractBasicInterceptorProvider（抽象基类）
>      ↑ extends
>    Bus / Endpoint / Client / Server / Binding / Service / Conduit / Destination ...
> ```
> 因为 **Bus、Endpoint、Client、Server 都实现了 `InterceptorProvider`**，所以它们**都能挂拦截器**，只是**作用域不同**：
>
> | 挂载点 | 作用域 |
> |---|---|
> | `Bus` | **全局**，对该 JVM 内所有客户端/服务端生效 |
> | `Endpoint` / `Server` | **仅该服务端点**（仅入站 or 出站，取决于链） |
> | `Client` / `Conduit` | **仅该客户端** |
> | `Binding` | **仅该绑定** |
> | `Service` | **仅该服务** |

> [!tip] 日志拦截器该挂哪里？
> - **调试全链路** → 挂 `Bus`（一劳永逸，但日志量巨大）；
> - **只看某个客户端** → `client.getOutInterceptors().add(new LoggingOutInterceptor())`；
> - **只看某个服务** → `<jaxws:endpoint>` 的 `<jaxws:inInterceptors>` / `<jaxws:outInterceptors>`。

#### 5.4 前端编程模型

> [!abstract] 5.4 主线
> 前端编程模型是 **CXF 服务端和客户端进行交互的模型**。其设计规范遵循 **[[JAX-WS]] 和 JAX-RS**，这样可以实现**前端组件与 CXF 其余组件分离解耦**。

##### 5.4.1 CXF 支持的四种前端模式

| # | 前端模式 | 说明 |
|---|---|---|
| 1 | **JAX-WS** | 标准 SOAP/WebService 前端，注解驱动 |
| 2 | **JAX-RS** | RESTful 前端，注解（`@Path` / `@GET` 等）驱动 |
| 3 | **JavaScript 语言** | 支持脚本语言（见第 12 章动态语言支持） |
| 4 | **简化前端模式（Simple Frontend）** | 无注解，直接用普通 Java 接口作为 SEI |

##### 5.4.2 前端与后端的依赖链（**原文重点，逐层背下来**）

> 在结构上，**JAX-WS 和 JAX-RS 都通过提供的 `FactoryBean` 来进行前端和后端的交互实现**。
> 但 **JAX-WS 和 JAX-RS 提供 `FactoryBean` 部件依赖于 `Frontend` 组件的 `FactoryBean` 部件**，而 **`Frontend` 组件的 `FactoryBean` 部件又依赖于 `Endpoint` 组件的由 `Client`、`Endpoint` 和 `Server` 接口实现的组件**，且 **`Endpoint` 组件最终依赖于 `Interceptors` 组件**。

```text
JAX-WS / JAX-RS 的 FactoryBean
        ↓ 依赖
Frontend 组件的 FactoryBean
        ↓ 依赖
Endpoint 组件（由 Client、Endpoint、Server 接口实现）
        ↓ 依赖
Interceptors 组件
```

> [!note] 核心结论
> 这条依赖链说明：**所有前端最终都收敛到 `Client` / `Server` / `Endpoint`，而这三者都建立在拦截器和消息之上**。
> 因此无论用哪种前端，都能用同一套拦截器/传输/绑定机制——这就是 CXF「前端可替换、底层统一」的架构保证。

##### 5.4.3 CXF 前端模式类图（原书插图）

```text
                    AbstractEndpointFactory                AbstractBasicInterceptorProvider
                              ↑                                        ↑
                              ↑                                        ↑
ServerFactoryBean ----> AbstractWSDLBasedEndpointFactory <----- ClientFactoryBean <----0..*---- ClientProxyFactoryBean
                              ↑
                              ↑
                    AbstractServiceFactory -----> ServiceBuilder

（Abstract 开头的都是抽象类）
```

**各组件职责：**

| 组件 | 职责 |
|---|---|
| `ServerFactoryBean` | 主要用于**服务器端的服务端点** |
| `ClientFactoryBean` | 将创建一个**客户端**，用于实现特定的服务类 |
| `ClientProxyFactoryBean` | 创建**客户端代理**（返回 SEI 的动态代理） |
| `AbstractServiceFactory` | 用于**简化前端模式**的实现；通过实现它即可实现 Client 和 Server 端的 `FactoryBean` |
| `AbstractWSDLBasedEndpointFactory` | 基于 WSDL 的端点工厂抽象基类（JAX-WS 前端的基类） |
| `AbstractEndpointFactory` | 端点工厂的顶层抽象，定义拦截器、特性、绑定等公共配置 |
| `ServiceBuilder` | 构建 `Service Model`（见 5.5） |

> [!note] 与 `InterceptorProvider` 的关系
> 类图右侧 `AbstractBasicInterceptorProvider` 说明：**这些 FactoryBean 同时也是 `InterceptorProvider`**（多重继承语义），所以能 `getInInterceptors()/getOutInterceptors()` 挂拦截器。
> 这解释了 4.1 里 `JaxWsProxyFactoryBean` 为什么能加拦截器——它继承自这条链。

##### 5.4.4 简化前端（ClientProxyFactoryBean）的用法

```java
ClientProxyFactoryBean factory = new ClientProxyFactoryBean();
factory.setServiceClass(xxx.class);
xxx client = (xxx) factory.create();
// 拿到 CXF 的 Client 对象，进而访问拦截器链、Conduit 等底层能力
Client cxfClient = ClientProxy.getClient(client);
```

> [!warning] 原文笔误标注
> 原文写的是 `ClientProxyFactoyBean`（少了 `r`，正确拼写是 **`ClientProxyFactoryBean`**），以及 `ClientProxy.getClient(client)`（正确）。此处如实标注。

> [!note] 核心考点：`ClientProxy.getClient(proxy)` 的价值
> 这是**从「业务代理」拿回「CXF 底层 Client」的桥**：
> 拿到 `Client` 后可以做标准 JAX-WS API 做不到的事——
> `client.getOutInterceptors().add(...)`、`client.getRequestContext()`、`HTTPConduit`、`client.invoke(...)`（动态调用）、设置超时等。
> **只要需要超出 JAX-WS 标准的能力，就用这行代码。**

#### 5.5 服务模型（Service Model）组件

> [!abstract] 5.5 主线
> 服务模型**对开发人员不可见**，主要用于**内部对象之间互相处理**。

##### 5.5.1 服务模型的两部分组成

| 部分 | 内容 |
|---|---|
| **第一部分：`serviceInfo`** | 包含该服务的 **WSDL 模型**以及**操作（Operation）、绑定（Binding）和端点（Endpoint）** |
| **第二部分：`service` 本身** | 包含 `ServiceInfo`、**数据绑定**、**服务拦截器**、**服务属性**等 |

##### 5.5.2 服务的构造来源与构建者

- `Service` 可以由**不同来源**构造，如**类**、**WSDL** 等；
- **前端模型通过 `ServiceBuilder` 来创建一个服务**；
- 编程模型构建服务模型并配置**服务拦截器、数据绑定**等。

##### 5.5.3 服务模型的结构

在结构上，CXF 服务模型主要由 **`Service` 组件接口**和**三个实现组件**组成：

**`Service` 组件接口（3 个）：**

| 接口/类 | 说明 |
|---|---|
| `Service` 接口 | 服务模型顶层接口 |
| `ServiceBuilder` 接口 | 服务构建器接口 |
| `ServiceImpl` 类 | `Service` 的实现类 |

**三个实现组件：**

| 组件 | 说明 |
|---|---|
| `factory` 组件 | 工厂相关 |
| `invoker` 组件 | 调用器（负责真正反射调用业务方法） |
| `model` 组件 | 模型组件，包含**顶级 `ServiceInfo` 组件** |

**`model` 组件的三个子组件：**

| 子组件 | 说明 |
|---|---|
| `InterfaceInfo` 组件 | 接口信息（对应 `wsdl:portType`） |
| `BindingInfo` 组件 | 绑定信息（对应 `wsdl:binding`） |
| `EndpointInfo` 组件 | 端点信息（对应 `wsdl:port`，含地址） |

> [!info] 层次结构图（可默画）
> ```text
> Service (ServiceImpl)
>   ├── ServiceInfo  ← 顶级
>   │     ├── InterfaceInfo    （portType：操作集合）
>   │     ├── BindingInfo      （binding：SOAP/XML 格式）
>   │     └── EndpointInfo     （port：地址 address）
>   ├── DataBinding
>   ├── Interceptors
>   └── Properties
> ```

> [!note] 核心结论（原文原话）
> **CXF 的服务模型核心是 `ServiceInfo`。**
> 复习抓手：`ServiceInfo` 就是 **WSDL 在内存中的对象化表示**，前端（`ServiceBuilder`）负责把「Java 类 + 注解」或「WSDL 文档」翻译成 `ServiceInfo`，后面所有组件（绑定、传输、拦截器）都读它。

#### 5.6 数据绑定（Data Bindings）组件

> [!abstract] 5.6 主线
> 数据绑定实现 **XML 和 Java 之间的映射**。数据绑定通过**生成 XML Schema 的方式**让 XML 和 Java 互转。**该组件对开发人员可见。**

##### 5.6.1 接口的三角结构

在结构上，数据绑定组件主要由**数据绑定接口**和**四个实现组件**组成。

**三个核心接口：**

| 接口 | 职责 |
|---|---|
| `DataReader` | 负责**数据的读取**（XML → Java，反序列化方向） |
| `DataWriter` | 负责**数据的编写**（Java → XML，序列化方向） |
| `DataBinding` | 负责**将 `DataReader` 和 `DataWriter` 结合起来** |

##### 5.6.2 四个实现组件

| 实现组件 | 说明 |
|---|---|
| **Aegis 组件** | CXF 自带轻量绑定 |
| **JAXB 组件** | 标准 **JAXB** 绑定（默认） |
| **XMLBeans 组件** | Apache XMLBeans，Schema 驱动 |
| **MTOM 组件** | **MTOM** 附件优化传输 |

> 这些组件**分别实现不同的 `DataBinding`、`DataReader` 和 `DataWriter` 接口**。采用**策略模式**。同时这种框架还可以继续扩展。

> [!note] 核心考点：策略模式
> `DataBinding` 是策略接口，`JAXBDataBinding` / `AegisDatabinding` / `XMLBeansDataBinding` / `MTOMDataBinding`(Soap11/12) 是具体策略。
> 切换方式：`factory.getServiceFactory().setDataBinding(new AegisDatabinding())` 或 Spring 配置。
> **记住：`MTOM` 也在这里作为「数据绑定」出现**——因为它改变的是「Java 对象 ↔ XML 的映射方式」（二进制变附件引用），本质属于绑定范畴。

#### 5.7 绑定（Bindings）组件

> [!abstract] 5.7 主线
> 绑定（`Bindings`）组件**在顶层传输协议上提供了具体格式和协议的映射**。

##### 5.7.1 绑定的三个组成部分

| 组件 | 职责 |
|---|---|
| **`BindingFactoryManager`** | **`BindingFactory` 的容器**（管理器） |
| **`BindingFactory`** | **`Binding` 的工厂类** |
| **`Binding`** | 具体绑定实现 |

##### 5.7.2 运行机理

> 在实际运行过程中，**`BindingFactory` 通过服务模式的 `BindingInfo` 构建一个绑定**。
> 该绑定实现了 **`createMessage()` 方法**来定制化拦截器，而拦截器实现了一个**针对绑定消息的具体功能**。

> [!note] 核心结论
> 绑定层**通过 `createMessage()` 生产特定格式的消息（如 `SoapMessage`），并通过注入自己的拦截器来完成格式编解码**。
> 这就是「**Binding 决定消息格式，Interceptor 实现格式处理**」的分工。
>
> 例：SOAP 绑定 → `SoapMessage` + `SoapPreProtocolOutInterceptor`/`Soap11Interceptor` 负责写 SOAP Envelope。

> [!info] 绑定与数据绑定的分工对照（必背）
> | 概念 | 英文 | 管什么 | 例子 |
> |---|---|---|---|
> | **绑定** | `Binding` | **消息信封格式**（顶层传输之上） | SOAP 1.1、SOAP 1.2、纯 XML、REST |
> | **数据绑定** | `DataBinding` | **Java 对象 ↔ XML 的类型映射** | JAXB、Aegis、XMLBeans、MTOM |

#### 5.8 传输协议（Transport）组件

> [!abstract] 5.8 主线
> 为了在开发过程中**对绑定和前端屏蔽内部的传输细节**，CXF 提供**自己的传输协议抽象**。
> CXF 框架包括其本身的**传输抽象层**以达到**针对前端层和绑定层隐藏具体传输细节**的目的，具体实现包括 **HTTP、HTTPS、JMS** 等。

##### 5.8.1 传输组件的两个主要部分

在结构上，CXF 的传输协议（`Transport`）组件包含**两个主要部分**：

| 组件 | 方向 | 说明 |
|---|---|---|
| **`Conduits` 组件** | **出站（Outbound）** | 客户端用来**发送请求**的抽象；`[[HTTPConduit]]` 是其 HTTP 实现（第 8 章详解） |
| **`Destination` 组件** | **入站（Inbound）** | 服务端用来**接收请求**的抽象；如 `HTTPDestination`（Servlet/Jetty）、`JMSDestination` |

> [!note] 一句话记忆
> **Conduit = 管道（往外发），Destination = 目的地（往里收）。**
> 客户端配 `Conduit`（超时、代理、TLS），服务端配 `Destination`（地址、Servlet 映射）。详见第 8 章。

> [!warning] 原文截断说明
> 第 5 章语料在 `5.8.2` 之后结束（后续内容为空白行）。按 STYLE_GUIDE 如实标注：**第 5 章 5.8 节仅有 5.8.1 传输组件构成的内容，未展开 `Conduit` / `Destination` 的接口方法细节**。这些内容在第 8 章（传输）补充。

#### 第 5 章 小结与高频考点

> [!note] 本章必背清单
> 1. **8 大组件**：Bus / Frontend / Messaging+Interceptors / ServiceModel / DataBinding / Bindings / Transport / Annotations
> 2. **Bus 两大职责**：① 共享资源的配置场所（类 `ApplicationContext`）② 资源管理者与调度者（一切操作最终转为对 Bus 的调用）
> 3. **默认实现链**：`SpringBusFactory` → `CXFBusImpl`（定义在 `cxf.xml`，`destroy-method="shutdown"`）→ `ExtensionManagerBus`（扩展性）；顶层接口 `InterceptorProvider`
> 4. **可插拔机制**：classpath 加 jar → 扫描 `META-INF/cxf/cxf-extension*.xml` → 自动注册到 Bus
> 5. **Interceptor 线程安全红线**：**不要用成员变量**；状态放 `Message`/`Exchange`
> 6. **`InterceptorChain` 四类能力**：配置（add/remove）、控制（doIntercept/pause/resume/reset/abort）、容错（getFaultObserver）、顺序（doInterceptStartingAfter/At）
> 7. **前端依赖链**：JAX-WS/JAX-RS FactoryBean → Frontend FactoryBean → Endpoint（Client/Endpoint/Server）→ Interceptors
> 8. **`ServiceInfo` 三子件**：`InterfaceInfo`（portType）/ `BindingInfo`（binding）/ `EndpointInfo`（port+address）
> 9. **DataBinding 三接口**：`DataReader`（读）/ `DataWriter`（写）/ `DataBinding`（组合），**策略模式**，四实现：Aegis / JAXB / XMLBeans / MTOM
> 10. **Binding 三件套**：`BindingFactoryManager`（容器）→ `BindingFactory`（工厂）→ `Binding`（实现 `createMessage()` 注入拦截器）
> 11. **Transport 两件套**：`Conduits`（出站）/ `Destination`（入站）

> [!question] 自测
> 1. `Bus` 和 Spring `ApplicationContext` 的关系是什么？为什么 CXF 必须带 Spring 依赖？
> 2. 为什么自定义 `Interceptor` 不能用成员变量？状态该放哪？
> 3. `Binding` 与 `DataBinding` 的区别？各举 2 例。
> 4. `Conduit` 与 `Destination` 分别对应客户端还是服务端？
> 5. 想让某个 CXF 客户端打印完整 SOAP 报文，应该在哪一层加什么？
>
> **答**：① 默认 `Bus` 实现 `CXFBusImpl` 通过 `SpringBusFactory` 创建，`SpringBusFactory` 扫描 `META-INF/cxf/*.xml` 构建 `ApplicationContext`，所以 Bus **就是**建立在 Spring 容器之上的；② Interceptor 面向消息、多线程并发，**成员变量会线程不安全**，状态应放 `Message`/`Exchange` 的属性；③ Binding 管信封格式（SOAP/XML），DataBinding 管 Java↔XML 类型映射（JAXB/Aegis）；④ `Conduit` 客户端出站，`Destination` 服务端入站；⑤ 在 `Client`（`ClientProxy.getClient(proxy)`）上加 `LoggingOutInterceptor` / `LoggingInInterceptor`，或挂到 `Bus` 上做全局。
## 第四部分 CXF 的前端应用（第 6 章）

> [!abstract] 第 6 章主线
> 第 6 章讲「**CXF 作为服务的消费者（客户端）与提供者（服务端）时，开发者面对的编程模型**」。
> 五种前端实现：**JAX-WS 前端**、**JAX-RS 前端**、**动态客户端技术**、**Provider/Dispatch**、**简化前端模式**。其中 **JAX-WS 和简化前端都支持 SOAP**。
> JAX-WS 前端又有两条路线：**代码优先（6.2）** 与 **WSDL 优先 / 协议优先（6.3）**。
> 本章的「硬骨头」是 **6.2.1.2 的 9 个 JAX-WS 注解**——它们是生成 WSDL 的**唯一控制手段**，必须逐条记住属性与默认值。

> [!tip] 复习建议
> 6.2.1.2 的注解表要能**默写属性与默认值**（尤其是 `@WebService` 的 `name/targetNamespace/serviceName/portName` 的默认值规则）；6.5 的 Dispatch 两种模式（MESSAGE / PAYLOAD）与四种数据类型是选择题高频点。

### 第 6 章 CXF 的前端应用

#### 6.1 CXF 的前端应用简介

##### 6.1.1 前端应用的定义

> Apache CXF 的前端应用（Frontends）就是 **Apache CXF 作为 Web Services 的消费者**，通过采用**客户端模式**来调用后台的 Web Services 服务。

> [!note] 术语澄清
> 虽然定义里强调「作为消费者（客户端）」，但 CXF 的 Frontend 组件**同时覆盖服务端与客户端**（见 5.4：`ServerFactoryBean` 管服务端、`ClientFactoryBean` 管客户端）。
> 准确理解：**Frontend = 面向开发者的那层编程模型**，服务端用它发布、客户端用它调用。

##### 6.1.2 CXF 前端应用的 5 种实现

| # | 前端实现 | 说明 | 是否支持 SOAP |
|---|---|---|---|
| 1 | **JAX-WS 前端模式** | 标准注解驱动的 SOAP WebService 前端 | ✅ **支持** |
| 2 | **JAX-RS 前端模式** | RESTful 前端（第 11 章） | ❌ REST/HTTP |
| 3 | **动态客户端技术** | 运行时根据 WSDL 动态生成客户端（6.6） | ✅ |
| 4 | **Provider 和 Dispatch 接口的方式** | 直接处理 XML 的低层 API（6.5） | ✅ |
| 5 | **简化前端模式** | Simple Frontend，无注解（6.4） | ✅ **支持** |

> [!note] 核心结论
> **JAX-WS 和简化前端模式都支持 SOAP 协议的 Web Services**；JAX-RS 走 REST；动态客户端与 Provider/Dispatch 是「不走强类型 SEI」的两条旁路。

##### 6.1.3 JAX-WS 前端的两种实现方式

| 方式 | 别名 | 路线 |
|---|---|---|
| **代码优先** | Code-first / Bottom-up | 先写 Java → 加注解 → 生成 WSDL |
| **协议优先** | WSDL-first / Contract-first / Top-down | 先有 WSDL → 生成 Java 代码 |

#### 6.2 基于代码优先的 JAX-WS 前端模式

##### 6.2.1 使用 Java 创建 JAX-WS WebService 的 4 个步骤

1. **创建服务端点接口（SEI）**，定义公开的 Web Services 服务方法。可以直接从一个 Java 类或一个接口开始，**接口比 Java 类要好，与实现解耦**
2. **为 Java 类添加注释**
3. **编写发布服务的 Java**
4. **编写客户端**

> [!note] 核心考点：为什么「接口比类好」？
> 用**接口（SEI）**作为契约载体时，**客户端只需依赖接口**，不依赖实现类；服务端可自由替换实现（换 ORM、换算法、加缓存）而不影响契约。
> 这也是 4.1 中「实现类 `@WebService` + `endpointInterface`」写法存在的原因——当有多个接口时需**显式指定**用哪个当 SEI。

##### 6.2.1.1 创建 SEI

1. **SEI（Service Endpoint Interface，服务端点接口）是一个标准的 Java 接口**。
   - 该代码**共享于客户端和服务端**，用于实现两者请求和响应的关系；
   - 即**客户端通过 SEI 来提交请求，而服务端通过 SEI 反馈响应**。
2. 在一个 SEI 中，**定义方法是为了映射到一个公开操作的服务**。
   - **SEI 对应 `wsdl:portType` 元素**；
   - **SEI 的方法对应 `wsdl:portType` 元素中的 `wsdl:operation` 元素**。

> [!info] 映射速查（贯穿全章，务必记住）
> | Java 元素 | WSDL 元素 |
> |---|---|
> | SEI（接口） | `<wsdl:portType>` |
> | SEI 的方法 | `<wsdl:operation>`（在 `portType` 内） |
> | 方法参数 / 返回值 | `<wsdl:message>` / `<wsdl:part>` |
> | `@WebService.serviceName` | `<wsdl:service>` 的 `name` |
> | `@WebService.portName` | `<wsdl:port>` 的 `name` |
> | `@WebService.targetNamespace` | `<wsdl:definitions>` 的 `targetNamespace` |
> | `@WebFault` | `<wsdl:fault>` |

##### 6.2.1.2 代码注释（**本章最核心，9 个注解**）

###### ① `@WebService` 注释

> 该接口是作为服务来使用的。

| 属性 | 含义 | 映射 / 影响 | 默认值 | 备注 |
|---|---|---|---|---|
| `name` | Web Service 的名称 | 映射到 WSDL 文件中的 **`<wsdl:portType>` 元素** | 服务实现类的**非限定名称 + PortType** | 改变它会影响通过 `wsimport` 生成客户端代理类（标注 `@WebServiceClient`）的**端口名称**，即客户端代理类中标注 `@WebEndpoint` 的方法名。**如果没有指定，使用默认名，其值为服务端标注 `@WebService` 类的类名** |
| `targetNamespace` | 从此 Web Service 生成的 WSDL 和 XML 元素的 XML 名称空间 | 生成 WSDL 的 **`<wsdl:definitions>` 元素的 `targetNamespace` 属性值** | 服务实现类**所在包的名称** | 当通过 `wsimport` 生成客户端类时，**该 `targetNamespace` 值的倒序是生成的客户端类的包名** |
| `serviceName` | Web Service 的服务名 | 映射到 WSDL 文件中的 **`<wsdl:service>` 元素** | 服务实现类的**名称后面加上字符串 `Service`** | 可选 |
| `portName` | 指定该服务发布端点的名称 | WSDL 的 `service` 元素的 `port` 子元素的 `name` 属性 | 实现类**名称 + `Port`** | **注：SEI 是不允许定义该属性** |
| `wsdlLocation` | 预定义 WSDL 文件的相对或绝对 URL | 若指定，当 Java 文件与 WSDL 中的端口类型和绑定**不一致**时，`jwsc` Ant 任务**不生成 WSDL 文件，并且会返回错误** | — | 可选 |
| `endpointInterface` | 指定实现类中 SEI 的全名 | 此属性**仅用于当服务属性是一个实现类时** | — | **注：SEI 是不允许定义该属性** |

**`serviceName` 影响的三处（假设 `serviceName` 是 `Test`）：**

| 标记 | 受影响处 | 表现 |
|---|---|---|
| a | `@WebServiceClient` 注解的 `name` 属性 | `@WebServiceClient(name="Test", targetNamespace="http://ns.soacookbook.com")` |
| b | 客户端服务类的**类名称** | `public class Test extends Service` |
| c | 客户端服务类中自动生成的一个**字段名称** | `private final static URL TEST_WSDL_LOCATION;` |

```java
@WebServiceClient(name="Test",                              // a
                  targetNamespace="http://ns.soacookbook.com")
public class Test /* b */ extends Service {
    private final static URL TEST_WSDL_LOCATION /* c */;
}
```

**`portName` 的影响（假设 `portName` 是 `haha`）：**

```xml
<wsdl:service name="Test">
  <wsdl:port name="haha" binding="tns:hahaBinding">
  ...
</wsdl:service>
```

> 该属性改变所生成服务类返回服务实现存根的方法的名称；**在接口中，它没有任何效果**（覆盖 `@WebService` 的 `name` 属性对 `@WebEndpoint` 的 `name` 属性的影响）。

```java
public class Test extends Service {
    @WebEndpoint(name="haha")
    public CatalogService gethaha() { ... }
}
```

> [!warning] 两条「SEI 不允许」规则（高频考点）
> 1. **`portName` 不允许定义在 SEI 上**（只能写在实现类）；
> 2. **`endpointInterface` 不允许定义在 SEI 上**（只能写在实现类，用来指向 SEI）。
>
> 记忆法：**这两个属性都是「实现类才需要说的」**——`portName` 是发布出来的端口名（属部署期概念），`endpointInterface` 是「我实现的是哪个接口」（属实现类自我声明）。

> 除了使用 `@WebService` 注释 SEI，**还必须使用 `@WebService` 注释来注释服务实现类**。当添加注释到服务实现类时，开发者只需指定 `endpointInterface` 属性设置 SEI 全名。

###### ② `@SOAPBinding` 注释

1. 如果服务使用的 SOAP 绑定，可以使用该注释指定绑定属性，**这些属性可直接映射到 WSDL 协议中**，指定一个服务属性。
   - 该注释可以在 **SEI 或 SEI 任何一个方法上**指定，**方法上的注释会覆盖类上的**；
   - 指定 Web Service 到 **SOAP 消息协议的映射**。
2. **如果 `@SOAPBinding` 没有指定，服务一般使用 `doc/literal`（DOCUMENT/LITERAL）的 SOAP 绑定。**

```java
@SOAPBinding(style=SOAPBinding.Style.DOCUMENT,
             use=SOAPBinding.Use.LITERAL,
             parameterStyle=SOAPBinding.ParameterStyle.WRAPPED)
```

| 属性 | 含义 | 取值 | 约束 |
|---|---|---|---|
| `style` | 指定 SOAP 消息的样式 | `DOCUMENT`（**默认**）、`RPC` | — |
| `use` | 指定 SOAP 消息中的数据如何被传输 | `LITERAL`、`ENCODED` | — |
| `parameterStyle` | 指定 WSDL 协议消息的方法参数如何映射到 SOAP 消息体上 | `WRAPPED`、`BARE` | **只有将 `style` 设为 `DOCUMENT`、且 `use` 设为 `LITERAL` 的情况下才能指定 `WRAPPED`**。**如果设置成 RPC 样式，必须使用 `WRAPPED`** |

> [!note] 三种组合速判表

| 组合 | WS-I 兼容 | 说明 |
|---|---|---|
| `DOCUMENT/LITERAL/WRAPPED` | ✅ **推荐** | JAX-WS/CXF **默认**，Body 内是「以操作名命名的包装元素」，Schema 可校验 |
| `DOCUMENT/LITERAL/BARE` | ✅ | Body 内直接是参数元素，**无包装**；方法参数通常只能有一个 |
| `RPC/LITERAL` | ⚠️ 一般 | Body 以操作名为根元素，参数为其子元素；**不可被 Schema 完整校验** |
| `RPC/ENCODED` | ❌ **废弃** | 用 SOAP Encoding 编码，**WS-I Basic Profile 不支持** |

###### ③ `@WebMethod`

1. 它被**放置在 SEI 方法上**，提供通常在 **`wsdl:operation` 元素**描述相关的操作方法。
2. `@WebMethod` 明确地将一个方法指定为服务操作：
   - **如果对一个方法使用了该注解，其他方法都必须使用，否则其他方法会被排除在 WSDL 的生成中**；
   - **如果都不指定，那么 `@WebService` 类中的 public 方法自动成为服务操作**；
   - 可以明确**排除**某个 public 方法成为服务操作：`@WebMethod(exclude=true)`。
3. `operationName`：操作的名称。映射到 WSDL 文件中的 **`<wsdl:operation>` 元素**和 **`<wsdl:message>` 的 `name` 属性**，默认值为该方法的名称；可选。
4. `action`：指定由方法生成的 **`soap:operation` 元素内 `soapAction` 属性值**，默认是一个**空字符串**；可选。

> [!warning] 易错点：`@WebMethod` 的「要么全标要么全不标」
> 一旦在**任何一个**方法上写了 `@WebMethod`，JAX-WS 就认为你**显式声明**了操作集合，**未标注的方法不会出现在 WSDL 里**。
> 排查「方法莫名消失」问题时先看这里。

###### ④ `@RequestWrapper`

1. 它被**放置在 SEI 方法上**：
   - `@RequestWrapper` 指定的**实现包装 Bean 的 Java 类请求的方法参数**，该方法参数是由一个远程调用**发送请求消息中包含的参数**；
   - 它还可用于运行时进行**请求消息编组和解组**过程中指定元素的**名称和命名空间**。
2. `localName`：指定请求消息 XML 表示形式的**包装元素的本地名称**。默认为**方法名**或 `@WebMethod` 注释 `operationName` 属性值；可选。
3. `targetNamespace`：指定在 XML 包装元素定义下的**命名空间**。默认值是 **SEI 的目标命名空间**；可选。
4. `className`：指定**实现包装元素的 Java 类全名**；**必须**。

> [!note] 什么是「Wrapper（包装 Bean）」？
> `DOCUMENT/LITERAL/WRAPPED` 风格下，方法的**所有参数**会被打包成一个以操作名命名的 XML 元素。JAX-WS 会（或由开发者指定）生成/使用一个「包装类」来承载这些参数。
> `@RequestWrapper` / `@ResponseWrapper` 就是**显式指定这个包装类**及其 XML 名字，常用于**契约已固定、不能让工具自由生成**的场景。

###### ⑤ `@ResponseWrapper`

1. 它被**放置在 SEI 方法上**（原文此处写作「`@RequestWrapper` 指定的实现包装 Bean 的 Java 类**响应**的方法参数」，**疑为笔误，应为 `@ResponseWrapper`**，如实标注）：
   - 指定实现包装 Bean 的 Java 类**响应**的方法参数，该参数由远程调用**发送响应消息中包含的参数**；
   - 同样可用于运行时**响应消息编组和解组**时指定元素的名称和命名空间。
2. `localName`：指定（响应）消息 XML 表示形式的包装元素的本地名称。默认为方法名或 `operationName` 属性值；可选。
3. `targetNamespace`：指定 XML 包装元素定义下的命名空间。默认值是 SEI 的目标命名空间；可选。
4. `className`：指定实现包装元素的 Java 类全名；**必须**。

**原文给出的示例：**

```java
@RequestWrapper(targetNamespace="http://demo.iona.com/types", className="java.lang.String")
@RequestWrapper(targetNamespace="http://demo.iona.com/types", className="org.eric.demo.Quote")
public Quote getQuote(String ticker);
```

> [!warning] 原文笔误标注（两处）
> 1. 示例里**连续两行都是 `@RequestWrapper`**，但一行 `className="java.lang.String"`、另一行 `className="org.eric.demo.Quote"`；按语义**第二行应为 `@ResponseWrapper`**。
> 2. 同一个方法上出现两次相同注解在 Java 中**除非容器注解否则不合法**，此处属原文示例错误。
> 正确形式应为：
> ```java
> @RequestWrapper (targetNamespace="http://demo.iona.com/types", className="java.lang.String")
> @ResponseWrapper(targetNamespace="http://demo.iona.com/types", className="org.eric.demo.Quote")
> public Quote getQuote(String ticker);
> ```

###### ⑥ `@WebFault`

1. 用来**映射 Java 异常到 `wsdl:fault` 元素**。
   此信息用于**编组异常到一个代理**，该代理可以由服务的创建者和消费者来进行处理。
2. `name`：指定**异常元素的本地名称**；**必须**。
3. `targetNamespace`：指定异常故障元素定义下的命名空间。默认值是 **SEI 的目标命名空间**；可选。
4. `faultName`：指定**实现异常的 Java 类全名**；可选。

> [!note] 考点：SOAP Fault 与 Java 异常
> SOAP 的**错误只能靠 `wsdl:fault` 表达**（因为 SOAP Fault 是消息级概念，跨语言）。
> 所以业务异常必须：① 定义带 `@WebFault` 的 Exception 类；② 在 SEI 方法上 `throws` 它；③ 异常类里携带** Fault Bean**（getter + 构造函数），这样才能被编组成 `<detail>`。

###### ⑦ `@Oneway`

- 指定该方法**只具有输入参数，但不返回值**；
- **此批注必须只与 `@WebMethod` 批注一起使用**；
- 对于「返回的内容不是 `void`」「采用 `Holder` 类作为输入参数」或者「抛出 checked 异常」的方法使用此批注是**错误的**；
- **此批注没有任何特性**。

```java
@WebMethod()
@Oneway()
public void helloWorld(String input) {
    ...
}
```

> [!note] 核心结论
> `@Oneway` = **单向（fire-and-forget）**：客户端发出请求后**不等待响应**，服务端也不返回 SOAP 响应（HTTP 202/200 空体）。
> 它与异步（第 14 章）不同：**oneway 根本没有响应**，异步是有响应但用回调/轮询取。

###### ⑧ `@WebParam`

放置在 **SEI 自定义方法参数**上。

| 属性 | 含义 | 映射规则 | 默认值 | 必选 |
|---|---|---|---|---|
| `name` | WSDL 文件中参数的名称 | 对 **RPC 样式**：映射到表示该参数的 `<wsdl:part>` 元素的 `name` 属性；对 **document 样式**：映射到表示该参数的 `<wsdl:part>` 元素的 **parameter** 属性 | **`argN`，N 从 0 开始** | **必选** |
| `targetNamespace` | 该参数的 XML 名称空间 | 此值**仅用于文档样式**的 Web Service，其中该参数映射到 XML 元素 | 该 Web Service 的 `targetNamespace` | 可选 |
| `mode` | 该参数的**流方向** | `WebParam.Mode.IN` / `OUT` / `INOUT` | `WebParam.Mode.IN` | 可选 |
| `header` | 如果为 `true`，则参数是从**消息头**而不是消息正文获取的 | — | `false` | 可选 |

**`mode` 的三条规则：**

1. 默认值为 `WebParam.Mode.IN`；
2. **如果指定 `OUT` 或 `INOUT`，则该参数的数据类型必须为 `Holder` 或扩展 `Holder`**；
3. **`OUT` 和 `INOUT` 模式仅对于 RPC 样式的 Web Service 或映射到头的参数受支持**。

> [!note] 核心考点：为什么需要 `Holder`？
> 因为 **`OUT`/`INOUT` 参数 / `OUT` 参数都表示「传递引用」，而 Java 中是传值调用**，因此使用 **`Holder` 接口**实现传递引用调用。
> 有一些内置的 Holder，如 `IntegerWrapperHolder` 等，也可以**自定义 Holder**。

**自定义 Holder 示例（为 `BeanTest` 这个 Bean 定义 Holder）：**

```java
public class BeanTestHolder implements javax.xml.rpc.holders.Holder {
    public BeanTest value;

    public BeanTestHolder() {
    }

    public BeanTestHolder(BeanTest beanTest) {
        value = beanTest;
    }
}
```

**`header=true`：向 SOAP 请求添加头**

> 根据调用的 WSDL 结构，创建一个 `Holder<T>` 来将头作为消息参数添加。

**场景 A：WSDL 在 `<binding>` 中声明了 `<soap:header>`，但 `<portType>` 中没有**

```xml
<message name="usernameHeader">
    <part name="usernameHeader" element="types:usernameHeader"/>
</message>

<wsdl:portType name="SecureCatalogPortType">
    <wsdl:operation name="execute">
        <wsdl:input message="tns:aRequest"/>
        <wsdl:output message="tns:aResponse"/>
    </wsdl:operation>
</wsdl:portType>

<wsdl:binding name="SecureCatalogBinding" type="tns:SecureCatalogPortType">
     <soap:binding style="document" transport="http://schemas.xmlsoap.org/soap/http"/>
     <wsdl:operation name="execute">
        <soap:operation/>
        <wsdl:input>
            <soap:body message="tns:aRequest"/>
            <soap:header message="tns:usernameHeader" part="usernameHeader"/>
        </wsdl:input>
        <wsdl:output>
            <soap:body message="tns:aResponse"/>
        </wsdl:output>
    </wsdl:operation>
</wsdl:binding>
```

**关键分析（a、b 两点）：**

| 标记 | 结论 |
|---|---|
| a | 从 WSDL 的 `<binding>` 元素可以看到，有一个名为 `execute` 的操作，接收单个参数 `aRequest` 并返回 `aResponse`。该绑定还指定了随 SOAP 消息传递的单个头 `usernameHeader`，**该头没有在 `portType` 中指定，而是出现在操作定义中**，这意味着**它不是服务抽象契约的一部分**。因此，**当使用 `wsimport` 创建 SEI 时，不会生成任何内容来说明该头**。方法签名为：`public String execute(String arg0)` |
| b | 通过给 `wsimport` 命令加入选项 **`-XadditionalHeaders`**，方法签名改为：`public String execute(String arg0, String additionalHeader);` |

> [!warning] 易错点：头不在 `portType` 里，`wsimport` 就看不到
> `portType` 是**抽象契约**，`binding` 是**具体绑定**。只有出现在 `portType`（即 `<wsdl:input>` 的 `message` 的 `part`）里的东西才是「方法参数」。
> 若头只在 `binding` 的 `<soap:header>` 中声明，默认 `wsimport` **不会**把它变成方法参数——**必须加 `-XadditionalHeaders`**，否则你的客户端**根本没有地方填这个头**（典型症状：服务端报「缺少认证头」）。

**场景 B：用 `Holder<T>` 表示头信息（WSDL 已在 `message` 中定义头 part）**

```xml
<message name="verify">
    <part name="parameters" element="tns:verify"></part>
    <part name="username"   element="tns:username"></part>
    <part name="password"   element="tns:password"></part>
</message>

<portType name="EmailCheck">
    <operation name="verify" parameterOrder="parameters username password">
        <input message="tns:verify"></input>
        <output message="tns:verifyResponse"></output>
    </operation>
</portType>

<binding name="EmailCheckPortBinding" type="tns:EmailCheck">
    <soap:binding transport="http://schemas.xmlsoap.org/soap/http" style="document"></soap:binding>
    <operation name="verify">
        <soap:operation soapAction=""></soap:operation>
        <input>
            <soap:body use="literal" parts="parameters"></soap:body>
            <soap:header message="tns:verify" part="username" use="literal"></soap:header>
            <soap:header message="tns:verify" part="password" use="literal"></soap:header>
        </input>
        <output>
            <soap:body use="literal" parts="result"></soap:body>
            <soap:header message="tns:verifyResponse" part="username" use="literal"></soap:header>
            <soap:header message="tns:verifyResponse" part="password" use="literal"></soap:header>
        </output>
    </operation>
</binding>

<service name="EmailCheckService">
    <port name="EmailCheckPort" binding="tns:EmailCheckPortBinding">
        <soap:address location="http://localhost:8080/TestHeaders/EmailCheckService">
    </soap:address>
    </port>
</service>
```

| 标记 | 要点 |
|---|---|
| c | 通过在 `<binding>` 中使用 `<soap:header>` 元素，该 WSDL **允许头作为方法参数传递**。该 WSDL 将**用户名和密码**作为信封中 `SOAP <header>` 元素的子元素进行添加 |
| d | 其 `<portType>` 的 `verify` 操作指定了一个名为 **`parameterOrder`** 的属性，该属性给出**按照方法的任何常规参数**，`Holder` 将哪种顺序指定给数组中的参数。该例中 **`parameters` 最先，然后是 `username`，最后是 `password`** |

**生成的方法签名：**

```java
public String verify(
    @WebParam(mode=WebParam.Mode.IN,      name="email")    String email,
    @WebParam(mode=WebParam.Mode.INOUT, header=true, name="username") Holder<String> username,
    @WebParam(mode=WebParam.Mode.INOUT, header=true, name="password") Holder<String> password
)
```

**客户端调用（e）：**

```java
...
Holder<String> username = new Holder<String>();
username.value = "ebn";
Holder<String> password = new Holder<String>();
password.value = "sec1";
String response = port.verfify(params, username, password);
```

> [!warning] 原文笔误标注
> 客户端调用示例写的是 `port.verfify(...)`（**多了一个 f**，正确应为 `verify`），与 WSDL 中 `operation name="verify"` 不一致。如实标注。

> [!note] 核心结论：三种「填 SOAP 头」的方式
> 1. **`wsimport -XadditionalHeaders`** → 头变成普通方法参数（最简单，但要重新生成代码）；
> 2. **`Holder<T>` + `@WebParam(mode=INOUT, header=true)`** → WSDL 已定义头 part 时（场景 B）；
> 3. **CXF 拦截器**在 `PRE_PROTOCOL`/`WRITE` 阶段手工往 `SoapMessage` 的 header 里塞元素（最灵活，运行期可控，适合 token/签名动态变化）。

###### ⑨ `@WebResult`

1. 它被**放置在 SEI 定义的方法**上，自定义 **Web Service 操作返回值**和生成的 WSDL 文件的对应元素之间的映射。
2. `name`：WSDL 文件中参数的名称。
   - 对 **RPC 样式**：该名称映射到**表示返回值的 `<wsdl:part>` 元素**；
   - 对 **document 样式**：该 `<wsdl:part>` 元素的 `name` 属性为 **`result`**；
   - **默认值是 `return`**（原文写「默认值是返回值」）；可选。
3. `targetNamespace`：返回值的 XML 名称空间。**此值仅用于文档样式**的 Web Service（其中返回值映射到 XML 元素）。默认值为该 Web Service 的 `targetNamespace`；可选。
4. `header`：如果为 `true`，则（返回值）是从**消息头**而不是消息正文获取的。

> [!warning] 原文表述不清
> 原文写「默认值是返回值」，语义含糊。JAX-WS 规范中 `@WebResult.name` 的默认值是 **`return`**（document 样式下常被工具改写成 `result`）。
> 此处如实标注原文，复习时记住：**默认名不是方法名，而是 `return`**，这也是 WSDL 里常看到 `<part name="return">` 的原因。

##### 6.2.1.3 九个注解速查总表（**建议单独背**）

| 注解 | 位置 | 关键属性 | 映射到 WSDL |
|---|---|---|---|
| `@WebService` | SEI / 实现类 | `name`、`targetNamespace`、`serviceName`、`portName`（仅实现类）、`wsdlLocation`、`endpointInterface`（仅实现类） | `portType` / `definitions@targetNamespace` / `service` / `port` |
| `@SOAPBinding` | SEI / 方法 | `style`、`use`、`parameterStyle` | `binding` / `soap:binding` |
| `@WebMethod` | 方法 | `operationName`、`action`、`exclude` | `operation`、`soap:operation@soapAction` |
| `@RequestWrapper` | 方法 | `localName`、`targetNamespace`、`className`（**必须**） | 请求包装元素 |
| `@ResponseWrapper` | 方法 | `localName`、`targetNamespace`、`className`（**必须**） | 响应包装元素 |
| `@WebFault` | 异常类 | `name`（**必须**）、`targetNamespace`、`faultName` | `wsdl:fault` |
| `@Oneway` | 方法（须配合 `@WebMethod`） | **无属性** | 无响应消息 |
| `@WebParam` | 方法参数 | `name`（**必选**，默认 `argN`）、`targetNamespace`、`mode`、`header` | `part` |
| `@WebResult` | 方法 | `name`、`targetNamespace`、`header` | 返回值 `part` |

#### 6.3 基于 WSDL 优先的 JAX-WS 前端模式实现

##### 6.3.1 实现的 4 个步骤

1. **获得一个 WSDL 文档**
2. **生成服务端代码**
3. **发布 WebService**
4. **开发客户端**

##### 6.3.2 生成服务端代码

###### ① 使用 `wsdl2java` 工具

```bash
wsdl2java -ant -impl -server -d <outputdir> mywsdl.wsdl
```

| 选项 | 作用 |
|---|---|
| `-ant` | 将生成 **ant 的构建文件 `build.xml`**，可用于生成代码 |
| `-impl` | 将生成**一个服务实现类** |
| `-server` | 将生成**一个服务器组件**，可以用于发布并启动服务 |
| `-d` | 可用来直接生成代码到**一个特定的文件夹** |

###### ② 生成的文件类型（5 种）

| # | 文件类型 | 说明 |
|---|---|---|
| a | **JAXB 的输入和输出信息类** | 请求/响应消息对应的 JAXB 类 |
| b | **Web Services 接口** | 包含 Web Services 方法（即 SEI） |
| c | **Web Services 实现类** | `xxxImpl`（需填充业务逻辑） |
| d | **独立服务器类** | 用于发布和测试基于 JAX-WS 规范的 Web Services |

> 工具把 **`<wsdl:definitions>` 元素的 `targetNamespace` 属性映射为应用程序包名**。

> [!note] 包名映射规则（重要）
> `targetNamespace` 的**倒序**映射成 Java 包名。
> 例：`targetNamespace="http://webservices.cxf.demo/"` → 包名 `demo.cxf.webservices`。
> 这正是 4.4 中 `@WebService(targetNamespace="http://webservices.cxf.demo/", ...)` 与 `endpointInterface="demo.cxf.webservices.ProjectManager"` 呼应的原因。

###### ③ 编写实现逻辑

> 对于生成的服务实现类 `xxxImpl implements xxx`，需要**编写它的服务方法逻辑**。

###### ④ 客户端需手动编写

> **`wsdl2java` 只是生成服务端的相关类，客户端仍然需要手动编写**。
> 对于测试客户端，可以使用**生成的 SEI 及其实现类**作为调用的类。

> [!warning] 原文考点：客户端不自动生成
> 加了 `-server` 只生成**服务器组件**；客户端代码**不在生成物里**，要自己写（或再用 `wsdl2java -client`）。
> 这与很多人的直觉（「wsdl2java 应该生成全套」）相反，是常见误解。

##### 6.3.3 代码优先 vs WSDL 优先 决策表

| 维度 | 代码优先（6.2） | WSDL 优先（6.3） |
|---|---|---|
| 起点 | Java 类/接口 | WSDL 文档 |
| 工具 | `java2ws` | `wsdl2java` |
| 契约控制力 | **弱**（由注解推导，Schema 细节难精细控制） | **强**（Schema 完全手写可控） |
| 跨语言互操作 | 一般（生成的 Schema 可能不理想） | **好**（契约先行，双方遵守） |
| 开发速度 | 快 | 慢（要先写 WSDL/XSD） |
| 适用场景 | 内部系统、Java 单一栈 | **企业集成、异构系统、契约需评审/版本化** |
| 改动风险 | 改 Java 会**悄悄改变 WSDL** | 改 Java 不影响已发布契约 |

> [!tip] 选型结论
> **契约要被别人依赖 → WSDL 优先**；**只是内部快速打通 → 代码优先**。
> SOA/ESB 场景（第 1 章）几乎总是 WSDL 优先。

#### 6.4 简化前端模式

##### 6.4.1 简化前端模式概述

| # | 要点 |
|---|---|
| 1 | 它与 JAX-WS 不同，它在开发和部署 Web Services 时**不提供任何正式的规范或标准**。简化前端模式采用**简单工厂模式**创建服务，**工厂组件采用 Java 反射 API** 去动态创建服务组件和客户端组件。这种模式**易于使用，不需要任何工具来构建服务**。但它**不支持注解** |
| 2 | **默认情况下前端模式使用 JAXB 数据绑定** |
| 3 | 简化前端模式的**服务端使用 `ServerFactoryBean` 对象**，**客户端采用 `ClientProxyFactoryBean` 对象**。`ServerFactoryBean` 产生一个服务器实例，它需要一个**服务类和地址**来公布服务，通过创建一个 `Server`，可以提供服务给外部 |

> [!note] 核心结论
> 简化前端 = **无注解 + 反射 + 工厂**。
> 它牺牲的是「对 WSDL 的精细控制」（无法设 `serviceName`/`portName`/`targetNamespace` 精细值、无法用 `@WebParam` 命名参数 → **参数名仍是 `arg0`**），换来的是「零学习成本、无需代码生成工具」。

##### 6.4.2 简化前端模式的例子

###### ① 5 个步骤

1. 创建一个服务端点接口（SEI）以及其他对象
2. 编写发布这个程序为 Web Services 的服务端程序
3. 编写 Web Services 客户端程序
4. 启动服务，发布 Web Services
5. 客户端调用服务

###### ② 创建 SEI 及其他对象（**POJO，无注解**）

```java
// 将一个 POJO 作为 SEI，并且无须注解
public interface ProjectManager {
    public String greeting();
    public Project getDefaultProject();
    ...
}

public class ProjectManagerImpl implements ProjectManager {
}
```

###### ③ 服务端发布程序（`ServerFactoryBean`）

```java
public class ServerFactoryBean {
    public ServerFactoryBean() {
        ProjectManager projectManager = new ProjectManagerImpl();
        ServerFactoryBean svrFactory = new ServerFactoryBean();
        svrFactory.setServiceClass(ProjectManager.class);                  // 服务类（接口）
        svrFactory.setAddress("http://localhost:9000/ProjectManager");     // 发布地址
        svrFactory.setServiceBean(projectManager);                         // 服务实现实例
        svrFactory.create();                                               // 创建并启动 Server
    }

    public static void main(String[] args) {
        new ServerFactoryBean();
        System.out.println("Server Ready....");
        Thread.sleep(5 * 60 * 1000);
        System.out.println("Server exiting...");
        System.exit(0);
    }
}
```

> [!warning] 原文问题标注（两点）
> 1. **示例类名就叫 `ServerFactoryBean`**，与 CXF 的 `org.apache.cxf.frontend.ServerFactoryBean` **同名**，示例内部又 `new ServerFactoryBean()` —— 这会造成**自引用/递归构造**的阅读困扰（严格讲 `new ServerFactoryBean()` 在该类内部会调用自身构造器，形成无限递归）。实际编码时**务必换一个类名**（如 `SimpleServer`）。如实标注。
> 2. `main` 方法声明为 `public static void main(String[] args)` 但**未声明 `throws Exception`**，而 `Thread.sleep` 会抛 `InterruptedException`，原文代码**无法编译**；4.1/4.4 的同类代码都写了 `throws Exception`。如实标注。

**`ServerFactoryBean` 三要素：**

| 方法 | 说明 |
|---|---|
| `setServiceClass(...)` | 服务类/接口 |
| `setAddress(...)` | 发布地址 |
| `setServiceBean(...)` | **服务实现实例**（JAX-WS 前端用 `implementor`，此处用 `serviceBean`） |
| `create()` | 创建并启动 `Server` |

###### ④ 客户端调用程序（`ClientProxyFactoryBean`）

```java
public class ClientProxyFactoryClient {
    public static void main(String[] args) {
        ClientProxyFactoryBean factory = new ClientProxyFactoryBean();
        factory.setServiceClass(ProjectManager.class);
        factory.setAddress("http://localhost:9000/ProjectManager");
        ProjectManager projectManager = (ProjectManager) factory.create();
        Project p = projectManager.getDefaultProject();
    }
}
```

##### 6.4.3 简化前端模式实现 Servlet 的例子

###### ① 6 个步骤

1. 创建一个服务端点接口（SEI）以及其他对象
2. 编写 `web.xml` 和 `server-bean.xml`
3. 发布配置文件到 Servlet 服务器
4. 编写 Web Services 客户端程序
5. 启动服务，发布 Web Services
6. 客户端调用服务

###### ② `web.xml` 与 `server-bean.xml`

> `web.xml` 定义如上（同 4.3）。`server-bean.xml` 定义如下：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:http-conf="http://cxf.apache.org/transports/http/configuration"
       xmlns:simple="http://cxf.apache.org/simple"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
                           http://www.springframework.org/schema/beans/spring-beans.xsd
                           http://cxf.apache.org/transports/http/configuration
                           http://cxf.apache.org/schemas/configuration/http-conf.xsd
                           http://cxf.apache.org/simple
                           http://cxf.apache.org/schemas/simple.xsd">

<import resource="classpath:META-INF/cxf/cxf.xml"/>
<import resource="classpath:META-INF/cxf/cxf-extension-soap.xml"/>
<import resource="classpath:META-INF/cxf/cxf-servlet.xml"/>

<simple:server id="ProjectManager" serviceClass="demo.hw.server.HelloWorld" address="/ProjectManager">
    <simple:serviceBean>
        <bean class="demo.hw.server.ProjectManagerImpl" />
    </simple:serviceBean>
</simple:server>
</beans>
```

> [!note] 核心考点：`simple:` 命名空间
> 简化前端在 Spring 里的命名空间是 **`http://cxf.apache.org/simple`**（前缀 `simple`），元素是 **`<simple:server>` 与 `<simple:serviceBean>`**；
> JAX-WS 前端则是 `jaxws:` 命名空间的 `<jaxws:endpoint>`。
> 两者的 `import`（三个 cxf xml）**完全相同**——因为这是 `Bus` 层面的装配，与前端无关。

> [!warning] 原文不一致标注
> `<simple:server id="ProjectManager" serviceClass="demo.hw.server.HelloWorld" ...>` 中：
> - `id` 是 `ProjectManager`，`serviceClass` 却是 **`HelloWorld`**，而 `<simple:serviceBean>` 里又是 **`ProjectManagerImpl`** —— **三者不一致**（疑为从 4.x 的 HelloWorld 例子复制后未改全）。
> 正确写法应统一为 `serviceClass="demo.hw.server.ProjectManager"`。如实标注。

##### 6.4.4 简化前端 vs JAX-WS 前端 对比

| 维度 | 简化前端（Simple） | JAX-WS 前端 |
|---|---|---|
| 注解 | **不支持** | 依赖 `@WebService` 等 |
| 服务端工厂 | `ServerFactoryBean`（`setServiceBean`） | `JaxWsServerFactoryBean`（`setServiceClass` + `setServiceBean`） |
| 客户端工厂 | `ClientProxyFactoryBean` | `JaxWsProxyFactoryBean` |
| Spring 命名空间 | `simple:server` | `jaxws:endpoint` / `jaxws:client` |
| 数据绑定 | **默认 JAXB** | 默认 JAXB（可换） |
| WSDL 精细控制 | **无**（参数名 `arg0`） | 有（`serviceName`/`portName`/`@WebParam` 等） |
| 规范依据 | **无正式规范** | JSR-224 JAX-WS |
| 适用 | 快速原型、内部简单服务 | **生产、异构集成** |

#### 6.5 Provider/Dispatch 服务端应用模式

##### 6.5.0 为什么需要 Provider/Dispatch

> 通过 **SEI 的调用都是高层次的调用**，主要针对**服务方法**进行调用。但有些场景需要**对服务内部 XML 进行解析**，则使用该模式。

##### 6.5.1 Provider/Dispatch 服务端应用模式介绍

| # | 要点 |
|---|---|
| 1 | 当 WebServices **传输的 XML 量非常大**，开发人员**不想在 Java 对象和 XML 消息之间的转换上开销大**。在这种情况下，使用该模式就非常有优势。这种方式由**开发人员直接处理 XML** 而不是交给 Web Service 框架 |
| 2 | **`Provider` 接口可以处理 XML 消息**；**`Dispatcher` 客户端可以通过 XML 消息格式来提交请求**，同时遵循相同格式获取响应。**`Provider` 实现类作为一个服务端点在服务器上发布**。它俩**都能解析原始 XML** |

> [!note] 核心结论
> `Provider`（服务端）/ `Dispatch`（客户端）= **绕过数据绑定，直接操作 XML**。
> 权衡：
> - ✅ 省掉 JAXB 编组/解组的 CPU 与内存开销，**大报文场景**优势明显；
> - ❌ 失去类型安全，开发者自己解析 DOM/StAX，**代码量大、易错**（原文 2 也承认 SAAJ「代码会很长」）。

##### 6.5.1.1 JAX-WS Dispatch API

###### ① Dispatch 概述（两种模式）

> Dispatch 对象有两种使用模式：**消息模式（Message Mode）**、**负载模式（Payload Mode）**。开发过程中，指定 Dispatch 实例化对象的使用模式并使用特定的用户级代码。

| 模式 | 常量 | 处理范围 | 说明 |
|---|---|---|---|
| **消息模式** | `javax.xml.ws.Service.Mode.MESSAGE` | **完整 SOAP 消息**（含信封、头、体） | 一个 Dispatch 实例化对象与一个**复杂消息**一块工作。该复杂消息**包括具有绑定的消息头定义和包装体**。消费者代码负责**完成和读取 SOAP 消息报头和 SOAP 消息内封装的信息**。**如果使用 JAXB 对象，消息模式不会被处理** |
| **负载模式** | `javax.xml.ws.Service.Mode.PAYLOAD` | **仅消息有效负载（Body 内容）** | Dispatch 实例化对象**只与一个消息有效负载**协同工作。消费者代码**只需要处理 SOAP 消息内的正文，不需处理报头** |

> [!warning] 高频考点：两种模式的选择
> - 要**读写 SOAP Header**（如加 token、WS-Security 头）→ 必须 **`MESSAGE`** 模式；
> - 只关心业务 Body → **`PAYLOAD`** 模式更简单；
> - **JAXB 对象不能用于 `MESSAGE` 模式**（因为 JAXB 无法表示 Envelope/Header 结构）。

###### ② Dispatch 对象的四种数据类型

> 因为 Dispatch 是**更低层次的对象**，一般使用**非 JAXB 等高层次的 API** 来处理。

| # | 数据类型 | 适用条件 | 说明 |
|---|---|---|---|
| 1 | `javax.xml.transform.Source` | 通用 | Dispatch 可以接受和返回继承该接口的对象。`Source` 接口有**访问和操作 XML 文档内容的方法**。实现该接口的对象有 **`DOMSource`、`SAXSource`、`StreamSource`** 等 |
| 2 | `javax.xml.soap.SOAPMessage` | **SOAP 绑定 + 消息模式** | 当 Dispatch 对象使用 SOAP 绑定并且使用消息模式，Dispatch 可以使用该接口的实现对象 |
| 3 | `javax.activation.DataSource` | **HTTP 绑定 + 消息模式** | 当 Dispatch 对象使用 HTTP 绑定并且使用消息模式，Dispatch 可以使用该接口的实现对象 |
| 4 | `JAXB` | PAYLOAD 模式 | 虽然 Dispatch 是低层次的 API，但**允许开发者使用原始消息来调用 JAXB 对象**。如要使用 JAXB 对象，**Dispatch 对象必须通过 `JAXBContext` 知道如何编组和反编组 JAXB 对象** |

> [!note] 速记表
> | 类型 | 绑定要求 | 模式要求 |
> |---|---|---|
> | `Source` | 任意 | 任意 |
> | `SOAPMessage` | **SOAP** | **MESSAGE** |
> | `DataSource` | **HTTP** | **MESSAGE** |
> | `JAXB` | 任意 | **PAYLOAD**（且需 `JAXBContext`） |

###### ③ Dispatch 对象的使用（4 步）

1. **创建 Dispatch 对象**
2. **构建请求消息**
3. **调用适当的 `invoke()` 方法**
4. **解析响应消息**

###### ④ 创建 Dispatch 对象（2 步）

1. 基于 **`wsdl:service` 元素定义**来创建一个**服务对象**代表；
2. 使用服务对象的 **`createDispatch` 方法**来创建 Dispatch 对象。

**示例 A：使用 `Source` / `DOMSource` 作为数据类型**

```java
QName SERVICE_NAME = new QName("http://helloworld.cxf.demo/", "HelloWorld");
QName PORT_NAME    = new QName("http://helloworld.cxf.demo/", "HelloWorldPort");
Service service = Service.create(SERVICE_NAME);

// 以 DOMSource 为数据类型、PAYLOAD 模式创建 Dispatch
Dispatch<DOMSource> dispatch =
    service.createDispatch(portName, DOMSource.class, Service.Mode.PAYLOAD);

// 构建请求文档
DocumentBuilder db = DocumentBuilderFactory.newDocumentBuilderFactory();
Document requestDoc = db.newDocument();
Element root = requestDoc.createElementNS("http://helloworld.cxf.demo/HelloWorld", "HelloWorld");
root.setNodeValue("DOW");
DOMSource request = new DOMSource(requestDoc);

// 调用并解析
DOMSource bookResponse = dispatch.invoke(request);
DOMResult dom = new DOMResult();
Transformer trans = TransformerFactory.newInstnace().newTransformer();
trans.transform(bookResponse, dom);
```

**示例 B：使用 `StreamSource`（字符串负载）**

```java
Dispatch<Source> dispatch =
    service.createDispatch(portQName, Source.class, Service.Mode.PAYLOAD);

String payload = "<i:isbn xmlns:i='http://ns.soacookbook.com/catalog'>12345</i:isbn>";
StreamSource request = new StreamSource(new StringReader(payload));
Source bookResponse = dispatch.invoke(request);

DOMResult dom = new DOMResult();
Transformer trans = TransformerFactory.newInstnace().newTransformer();
trans.transform(bookResponse, dom);
```

> [!warning] 使用 `Source` 类型的两条约束（原文强调）
> 1. 该请求的**根元素对应 `wsdl:operation` 的 `name` 属性值**，其操作被调用；
> 2. 该请求的**根元素受到命名空间限制**。
>
> 即：**根元素名 = 操作名，且必须带正确的命名空间**，否则服务端找不到操作。

> [!warning] 原文笔误标注
> 代码中 `TransformerFactory.newInstnace()` **拼写错误**，正确为 **`TransformerFactory.newInstance()`**（`instance` 而非 `instnace`）。原文两处（示例 A、B）都写错，如实标注。
> 另：示例 B 的字符串常量原文写作 `String payload = "<i:isbn xmlns:i="http://ns.soacookbook.com/catalog'">12345</i:isbn>";` —— **引号不匹配**（前双引号后单引号），属原文排版错误，正确应为 `xmlns:i='http://ns.soacookbook.com/catalog'`。

**示例 C：使用 JAXB 作为数据类型**

```java
...
Dispatch<DOMSource> dispatch =
    service.createDispatch(portName, JAXBContext.class, Service.Mode.PAYLOAD);
JAXBContext jbc = JAXBContext.newInstance("helloworld.cxf.demo.Helloworld");
Unmarshaller u = jbc.createUnmarsharller();
File rf = new File("request.xml");
HelloWorld request = (HelloWorld) u.unmarshal(rf);
dispatch.invoke(request);
```

> [!warning] 原文矛盾标注（这是较明显的一处）
> 示例 C 存在**三处矛盾**：
> 1. 声明类型是 `Dispatch<DOMSource>`，但 `createDispatch` 的第二参数是 **`JAXBContext.class`** —— 泛型与实参不一致；
> 2. 传 `JAXBContext.class` 作为类型参数本身不合 JAX-WS 规范（应传 JAXB 生成的**对象类型**，如 `HelloWorld.class`）；
> 3. `JAXBContext.newInstance("helloworld.cxf.demo.Helloworld")` 里 **`Helloworld` 大小写**与前面命名空间/类名 `HelloWorld` 不一致；且 `createUnmarsharller()` 拼写错误，正确为 **`createUnmarshaller()`**。
>
> 正确示意：
> ```java
> JAXBContext jbc = JAXBContext.newInstance("helloworld.cxf.demo");
> Dispatch<Object> dispatch = service.createDispatch(portName, jbc, Service.Mode.PAYLOAD);
> ```
> （JAX-WS 提供 `createDispatch(QName, JAXBContext, Mode)` 重载。）如实标注原文错误，不替它圆过去。

###### ⑤ 使用 `SOAPMessage` —— SAAJ

**SAAJ 三条基本认识：**

| # | 要点 |
|---|---|
| 1 | **SAAJ = SOAP with Attachments API for Java**，创建能够与基于 SOAP 的 Web 服务进行通信的客户端 |
| 2 | SAAJ 用**编程的方法手工创建信封以及内容**，但**代码会很长**，而且调用 Web 服务时需要对**必须处理的请求和响应的内容结构有着深入的理解** |
| 3 | 使用 SAAJ 意味着**不使用 `wsimport` 和 `wsdl2java` 之类的工具**，这些工具适用于 JAX-WS |

> [!warning] 原文编号错位说明（重要）
> 以下 SAAJ 内容在**第 6 章语料**中出现，但原文编号写作 **`14.4.1` / `14.4.2` / `14.4.3`**（属第 14 章编号）。
> 从内容上看它与本节（Dispatch + `SOAPMessage` + SAAJ）**直接连续、不可分割**，故**按原文出现位置置于 6.5.1.1 之下，并保留原编号**（`14.4.x`）以便回查原书。
> 这是**原书排版或语料抽取的错位**，如实标注，不做删改。

##### 14.4.1 SAAJ 包和类

| # | 要点 |
|---|---|
| 1 | **JDK 5 后就包含了 SAAJ API**，所有的类都放在 **`javax.xml.soap`** 以及子包中 |
| 2 | **`SOAPMessage` 类是所有 SOAP 类的根**。创建完它后，就可以创建消息的信封、创建 **`SOAPPart`** 对象（它包含信封）；由于信封封装头和主体，因此可以从信封调用 API 获取头和主体。**SAAJ API 使用大量工厂** |
| 3 | 在 SAAJ 中，**SOAP 规范描述的对象（信封、主体、头、错误等）都实现了 `SOAPElement` 接口**。该接口提供基本方法处理对象内容，比如**获取元信息（命名空间、编码样式）**、**操作 XML 树数据**（如添加属性、子元素、获得内容的文本值） |

**SAAJ 对象创建链（必背）：**

```java
MessageFactory mf = MessageFactory.newInstance();
SOAPMessage message = mf.createMessage();      // 根
SOAPPart soapPart = message.getSOAPPart();     // 包含信封的部件
SOAPEnvelope env = soapPart.getEnvelope();     // 信封
SOAPBody body = env.getBody();                 // 主体
SOAPHeader header = env.getHeader();           // 头
```

```text
SOAPMessage
   └── SOAPPart
         └── SOAPEnvelope
               ├── SOAPHeader
               └── SOAPBody
                     └── SOAPBodyElement（implements SOAPElement）
```

##### 14.4.2 创建带有限定名称的 SOAP 元素

| # | 要点 |
|---|---|
| 1 | 使用 **`javax.xml.namespace.QName`**（Java 5 新增），它代表一种**限定名称**，允许定义**命名空间 URI、前缀和本地名称**，它们是**不可变类** |
| 2 | 该名称定义了一个**名称空间 URI**、一个**本地部件**和一个**前缀**。 |

```java
QName bodyName = new QName("http://example.com", "getQuote", "e");
```

| QName 组成部分 | 类比 / 作用 |
|---|---|
| **名称空间 URI** | 作用**类似 Java 包**，它划分两组不同元素之间的逻辑界限。允许**同名但不同属性的多个元素包含同一本地部件**，它们不会冲突 |
| **前缀** | **是命名空间的一种快捷方式** |

**两种 QName 构造的 XML 输出对比：**

```java
// 三参构造：URI + 本地名 + 前缀
QName bodyName = new QName("http://example.com", "getQuote", "e");
// 生成：
// <e:getQuto xmlns:e="http://example.com"/>

// 两参构造：URI + 本地名（无前缀 → 默认命名空间）
QName bodyName = new QName("http://example.com", "getQuote");
// 生成：
// <getQuto xmlns="http://example.com"/>
```

> [!note] 核心考点
> **`QName` 的 `equals` 和 `hashCode` 方法不使用前缀。**
> 即：只要 **URI + 本地名** 相同，即使前缀不同，两个 `QName` 也相等——因为前缀只是书写快捷方式，不是名称的一部分。

> [!warning] 原文笔误
> 生成的 XML 示例写作 `<e:getQuto ...>`（**少一个 e**，应为 `getQuote`），与 `QName` 的本地名 `getQuote` 不一致。如实标注。

##### 14.4.3 SOAP 的各种操作（17 项，**逐条整理**）

###### ① 构建 SOAP 消息的基础

1. 使用 **`javax.xml.ws.soap.SOAPMessage`** 类来构建**信封、任何头、主体和任何附加**。它是 **JDK 6 内置 SAAJ 1.3 API** 的一部分。

2. **SOAP 1.1 消息的文本示例：**

```xml
<SOAP-ENV:Envelope xlmns:SOAP-ENV="http://Schemas.xmlsoap.org/soap/envelope/">
    <SOAP-ENV:Header/>
    <SOAP-ENV:Body>
        <isbn xmlns="http://ns.soacookbook.com/catelog">12345</isbn>
    </SOAP-ENV:Body/>
<SOAP-ENV:Envelope/>
```

> [!warning] 原文 XML 笔误
> 该 XML 片段有**多处不合法**：① `xlmns` 应为 **`xmlns`**；② `<SOAP-ENV:Body/>` 与 `<SOAP-ENV:Envelope/>` 的**结束标签写成了自闭合形式**（应为 `</SOAP-ENV:Body>`、`</SOAP-ENV:Envelope>`）；③ 命名空间 `http://Schemas.xmlsoap.org/soap/envelope/` 的官方写法是 `http://schemas.xmlsoap.org/soap/envelope/`（**小写 schemas**）。
> 另：后文 Java 代码中的 `catelog` 与 `catalog` 两种拼写混用。如实标注，不修改原文语义。

###### ② 完整的 Dispatch + SAAJ 调用示例（**核心代码，建议默写**）

```java
URL wsdl = new URL("http://localhost/CatalogService/Catalog?wsdl");
String ns = "http://ns.soacookbook.com/catelog";

// 创建 Service 名称
String svcName = "CatalogService";
QName svcQName = new QName(ns, svcName);

// 得到一个代理包装：此时服务端的 WebService 必须启动，否则该语句报无法连接
Service service = Service.create(wsdl, svcQName);

// 创建端口名称
String portName = "CatalogPort";
QName portQName = new QName(ns, portName);

// 创建本地动态服务代理（SOAPMessage 类型 + MESSAGE 模式）
Dispatch<SOAPMessage> dispatch =
    service.createDispatch(portQName, SOAPMessage.class, Service.Mode.MESSAGE);

// 创建消息
SOAPMessage soapMsg = MessageFactory.newInstance().createMessage();

// 得到消息主体
SOAPPart soapPart = message.getSOAPPart();
SOAPEnvelope env = soapPart.getEnvelope();
SOAPBody body = env.getBody();

// 创建元素
String iNs = "http://ns.soacookbook.com/catelog";
String elementName = "isbn";
QName isbnQName = new QName(iNs, elementName);

// 将元素加入 body
body.addBodyElement(isbnQName).setValue("12345");

/**
  将 SOAP 响应写出到输出流，比如控制台或某个文件
  使用 SOAPMessage.writeTo 方法
  这是一种简单的测试、调试方法，防止通过 SAAJ 创建 SOAP 信封
  时忘记声明头或命名空间之类的。
*/
soapMsg.writeTo(System.out);

// 调用本地动态服务代理，并通过代理自动调用 web 服务端，返回结果是 web 服务端的响应
SOAPMessage response = dispatch.invoke(soapMsg);

/**
  当调用 extractContentAsDocument() 时，JAX-WS 将创建一个新的 DOM 节点，
  删除 SOAPElement 部件，将 SOAP 主体作为文档元素添加到新的 DOM 节点。
*/
Document doc = response.getSOAPBody().extractContentAsDocument();
NodeList isbnNodes = (NodeList) doc.getElementByTagName("lastName");
String value = isbnNodes.item(0).getTextContent();
response.writeTo(System.out);
```

> [!warning] 原文代码问题标注（3 处）
> 1. `SOAPMessage soapMsg = MessageFactory.newInstance().createMessage();` 创建的是 `soapMsg`，但下一行用的是 **`message.getSOAPPart()`**（变量名不一致，应为 `soapMsg.getSOAPPart()`）；
> 2. `doc.getElementByTagName("lastName")` 应为 **`getElementsByTagName`**（少一个 `s`）；且按上下文应查的是 **`isbn`** 之类的元素，写 `lastName` 与前文 `isbn` 不连贯（疑为从别的例子复制）；
> 3. `(NodeList) doc.getElementByTagName(...)` 的强制转换在正确方法名下是多余的。
> 如实标注原文错误。

> [!tip] `writeTo(System.out)` 的调试价值
> 原文特别强调：**用 `SOAPMessage.writeTo()` 把消息打到控制台/文件，是一种简单的测试、调试方法**，可防止手工创建 SOAP 信封时**忘记声明头或命名空间**。
> 对应到 CXF → 就是 `LoggingOutInterceptor`（第 9 章）。

###### ③ 添加 MIME 头

> 希望在消息的 **HTTP 传输包**上添加友好的 MIME 头（**不是 SOAP 头**）。

```java
MessageFactory factory = MessageFactory.newInstance();
SOAPMessage message = factory.createMessage();
message.getMimeHeaders().addHeader("x-Powered-By", "Duff");
```

> [!note] 区分两个「头」
> - **MIME 头** = HTTP 传输层头（如 `SOAPAction`、`Content-Type`、`x-Powered-By`）；
> - **SOAP 头** = 信封内 `<SOAP-ENV:Header>` 里的元素。
> 二者层级完全不同，**不要混用 API**：MIME 头用 `getMimeHeaders()`，SOAP 头用 `env.getHeader().addHeaderElement(...)`。

###### ④ 添加命名空间声明

```java
SOAPEnvelope env = msg.getSOAPPart().getEnvelope();
// 向信封添加命名空间声明
env.addNamespaceDeclaration("e", "http://example.com/nyMs");
// 使用新的命名空间：在试图使用前必须先声明，否则报错
SOAPBody body = msg.getSOAPPart().getEnvelope().getBody();
QName bodyName = env.createQName("Quote", "e");
SOAPBodyElement q = body.addBodyElement(bodyName);
```

**生成的消息：**

```xml
<SOAP-ENV:Envelope xmlns:SOAP-ENV="..." xmlns:e="http://example.com/nyMs">
<SOAP-ENV:Header/>
<SOAP-ENV:Body>
<e:Quote/>
...
```

> [!warning] 顺序约束
> **必须先声明命名空间，再使用**。否则报错。这是 SAAJ 手工构造消息最常见的错误来源。

###### ⑤ 指定 SOAPAction MIME 头

| # | 要点 |
|---|---|
| 1 | 指定 **SOAPAction MIME 头**来调用**必须具有该头**的 Web 服务 |
| 2 | **SOAPAction HTTP request header** 被用来**标识 SOAP HTTP 请求的目的地**，其值是一个 **URI 地址**。SOAPAction header 的内容可以被用在服务端，诸如：**防火墙适当地过滤基于 HTTP 的 SOAP 请求消息**等场景，**只需要检查 SOAPAction 就可以确定消息指定的需要访问的方法** |
| 3 | 一般情况下，SOAP 消息指明了要去执行服务端的方法，此时**不需要 SOAPAction**。当利用底层协议如 HTTP 的 Post 发送消息时，SOAP 消息**并没有显式地指定要调用的服务方法名**，此时**需要使用 SOAPAction** |

```java
dispatch.getRequestContext().put(Dispatch.SOAPACTION_USE_PROPERTY, "1");  // "1" 表示 true
dispatch.getRequestContext().put(Dispatch.SOAPACTION_URI_PROPERTY, "http://www.ss.net/GetQuote");
```

**生成的 HTTP 头：**

```text
SOAPAction: "http://www.ss.net/GetQuote"
```

> [!note] 核心考点：什么时候必须设 SOAPAction？
> - **HTTP POST 一个裸 SOAP 信封**（没有方法名信息）时，服务端**靠 SOAPAction 判断调哪个方法**；
> - 现代 JAX-WS 通常用 **wrapped doc/literal**，Body 根元素就是操作名，服务端能自己判别 → **不需要**；
> - 但**老旧服务 / .NET 服务 / Axis 1.x 服务**常强制要求 SOAPAction，此时必须设。

###### ⑥ 向元素添加属性

```java
QName bodyName = new QName("http://example.com", "getQuote", "e");
SOAPBodyElement bodyEl = body.addBodyElement(bodyName);
QName name = new QName("ticker");
SOAPElement ticker = bodyEl.addChildElement(name);
ticker.addTextNode("Java");

/**
  当为属性创建 QName 时，不需要为其指定命名空间，
  因为它将从其父级属性继承。
*/
QName attributeName = new QName("countryCode");
ticker.addAttribute(attributeName, "US");
```

**生成的消息：**

```xml
<SOAP-ENV:Envelope xmlns:SOAP-ENV="..." xmlns:e="http://example.com/nyMs">
<SOAP-ENV:Header/>
<SOAP-ENV:Body>
<e:getQuote xmlns:e="http//example.com">
    <ticker countryCode="US">Java</ticker>
</e:getQuote>
</SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```

> [!note] 属性命名空间的继承规则
> **为属性创建 `QName` 时不需要指定命名空间**，因为属性会**从其父元素继承**。
> 这与元素不同——带前缀的元素必须有已声明的命名空间。
>
> ⚠️ 原文另有笔误：`tricker.addAttribute(...)`（应为 `ticker`）、`xmlns:e="http//example.com"`（缺冒号，应为 `http://`）。

###### ⑦ 从 SOAP 消息去掉头

> 可以不使用信封头部分，**可以减轻传输的负载**；或者已经对 SOAP 消息进行了处理，**希望将消息转发给下一个处理程序**。

```java
SOAPHeader header = env.getHeader();
header.detachNode();
```

**获得 SOAP 信封（仅包含信封和主体）：**

```xml
<SOAP-ENV:Envelope xmlns:SOAP-ENV="...">
<SOAP-ENV:Body>
...
```

> [!tip] 实用场景
> 网关/代理类应用：**验签 → 去掉安全头 → 转发**给后端。用 `detachNode()` 比重建消息便宜得多。

###### ⑧ 向 SOAP 请求添加头

1. 头用于**存储 SOA 中有关消息交换的所有数据样式的一种主流方法**。当需要使用某些种类的操作时，可以按照该规范定义许多 SOAP 头，包括 **`mustUnderstand`、`role` 和 `relay`**。

```java
SOAPEnvelope env = msg.getSOAPPart().getEnvelope();
SOAPHeader header = env.getHeader();
// 可以为头添加多个元素
QName passwordQname = new QName(NS, "passwordHeader");
SOAPHeaderElement headerElement = header.addHeaderElement(passwordQname);
headerElement.addTextNode("s3cr3t");
```

> [!note] SOAP 头的三个标准属性（与 **WS-Security** 相关）
> | 属性 | 含义 |
> |---|---|
> | `mustUnderstand` | 接收方**必须**理解并处理该头，否则必须返回 Fault |
> | `role`（SOAP 1.2）/ `actor`（SOAP 1.1） | 指定该头**由哪个角色**处理（支持 SOAP 中间节点路由） |
> | `relay` | 该头**是否允许被中继**到下一跳 |

###### ⑨ 访问所有 SOAP 头元素

```java
private static void showHeaders(SOAPMessage message) {
    SOAPHeader header = message.getSOAPHeader();
    Iterator<SOAPHeaderElement> allHeaders = header.examineAllHeaderElements();
    while (allHeaders.hasNext()) {
        SOAPHeaderElement headerElement = allHeaders.next();
        QName headerName = headerElement.getElementQName();
        ...
    }
}
```

> [!note] `examineAllHeaderElements()` vs `examineMustUnderstandHeaderElements()`
> 前者遍历**所有**头元素，后者只看 **mustUnderstand=1** 的。写拦截器判断「我是否该处理这个头」时用后者。

###### ⑩ 向传出的 SOAP 消息添加附件

**设置附件时，可以使用以下四种内容类型：**

| # | 内容类型 |
|---|---|
| 1 | `String` |
| 2 | `Stream` |
| 3 | `javax.xml.transform.Source` |
| 4 | `javax.activation.DataHandler` |

**设置字符串形式附件：**

```java
AttachmentPart attachment = message.createAttachmentPart();
String data = "Some attachement data";
attachment.setContent(data, "text/plain");   // 内容 + MIME 类型
attachment.setContentID("my-data");          // Content-ID，用于引用
message.addAttachmentPart(attachment);
```

**设置二进制数据（如 PDF、XML 源等）：**

```java
URL url = new URL("http://java.sun.com/a.gif");
DataHandler dataHandler = new DataHandler(url);
AttachmentPart att = msg.createAttachmentPart(dataHandler);
msg.addAttachmentPart(att);
```

> [!note] `DataHandler` 的价值
> **`DataHandler` 提供有一致的接口来处理各种格式、不同来源的数据**。它**自动检测传递给它的 MIME 类型对象**。
> 当使用 URL 时，它在内部创建一个 **`URLDataSource` 对象**，该类实现 **`DataSource` 接口**，可以通过**输入和输出流**访问数据。

> [!tip] 与 MTOM 的关系
> 用 `DataHandler` 承载二进制，正是 **MTOM**/XOP 的 Java 表示方式（第 7 章）。MTOM 会把它优化成 MIME  multipart 中的独立部分，而不是 base64 内嵌。

###### ⑪ 访问传入的附件数据

```java
Iterator<AttachmentPart> it = msg.getAttachments();
while (it.hasNext()) {
    AttachmentPart attachment = it.next();
    String id = attachment.getContentId();
    if ("clientVersion".equals(id)) {
        String type = attachment.getContentType();
        if ("text/plain".equals(type)) {
            Object content = attachment.getContent();
            System.out.println(content);
        }
    }
}
```

> [!warning] 原文拼写标注
> 原文写作 `AttachementPart attachement`（**多一个 e**），正确拼写为 **`AttachmentPart` / `attachment`**。代码无法编译，如实标注。

###### ⑫ 在没有 WSDL 的情况下连接到 SAAJ 端点

> 某个服务**不具有某个定义的 WSDL**，就必须使用 **SOAP 连接**，它允许将 SOAP 消息发送给 **URL 末尾的资源**，这适用于任何场合（**包括有 WSDL 的场合**）。

```java
SOAPMessage request = MessageFactory.newInstance().createMessage();
// add data to request SOAP Mesage here

// create connection
SOAPConnectionFactory scf = SOAPConnectionFactory.newInstance();
SOAPConnection connection = scf.createConnection();
// 创建代表远程资源（Servlet）的 URL 对象
URL endpoint = new URL("http://localhost/SAAJProvider/SAAJProviderServlet");
SOAPMessage response = connection.call(request, endpoint);
// 需要关闭连接
connection.close();
```

**服务端（`SAAJProviderServlet`）侧：**

1. 该 Servlet 在 `web.xml` 中注册；
2. 使用 `MessageFactory` 创建响应 SOAP 消息 `SOAPMessage` 对象：

```java
factory = MessageFactory.newInstance();
SOAPMessage r = factory.createMessage(getMimeHeaders(request), request.getInputStream());
```

3. 获取 Servlet 的输出流 `OutputStream os = response.getOutputStream();`，将 SOAPMessage 写入输出流：`SOAPMessage.writeTo(os);`

> [!warning] 原文笔误
> `connction.close()` 应为 **`connection.close()`**。如实标注。

> [!note] 核心结论：`SOAPConnection` 的定位
> `SOAPConnection.call(request, endpoint)` = **最原始的「把 SOAP 信封 POST 到一个 URL」**。
> 它**不需要 WSDL、不需要生成客户端**，适合：① 服务端没有 WSDL；② 做**测试探针/抓包工具**；③ 网关转发。
> 缺点：**完全手工、无类型安全、必须记得 `close()`**。

###### ⑬ 异步方式（Dispatch 的三个异步方法）

| 方法签名 | 使用方式 |
|---|---|
| `Response<T> invokeAsync(T msg);` | 使用返回值 `Response` **轮询** |
| `Future<?> invokeAsync(T msg, AsyncHandler<T> handler);` | 使用 **`AsyncHandler` 回调** |
| `void invokeOneWay(T msg)` | 当一个请求**不会获得一个响应**时，使用该方法 |

> [!note] 与 CXF 异步的关系
> 这是 **JAX-WS 标准**的异步（`Response` / `Future` / `AsyncHandler`），CXF 在第 14 章还有自己的异步机制（基于 `InterceptorChain` 的 `pause`/`resume`，见 5.3.7）。
> 二者层次不同：**Dispatch 异步是 API 层的（返回 `Response`/`Future`）；CXF 异步是传输/链层的（不占线程）**。

##### 6.5.1.2 Provider/Dispatch 模式总结

> [!question] 自测
> 1. `MESSAGE` 与 `PAYLOAD` 模式的区别？JAXB 能用于哪种？
> 2. 要读写 SOAP Header，必须选哪个模式 + 哪类数据类型？
> 3. 什么时候必须用 `SOAPAction`？
> 4. `QName` 的 `equals` 是否考虑前缀？
>
> **答**：① `MESSAGE` 处理完整信封（含头），`PAYLOAD` 只处理 Body；**JAXB 只能用于 `PAYLOAD`**（消息模式下 JAXB 对象不会被处理）；② **`MESSAGE` 模式 + `SOAPMessage` 类型**（且需 SOAP 绑定）；③ 当 SOAP 消息本身未显式指明要调用的方法（如裸 HTTP POST 信封），或服务端强制要求时；④ **不考虑前缀**，只比较 URI + 本地名。

#### 6.6 采用 Apache CXF 的动态客户端技术

##### 6.6.0 动态客户端的适用场景

> 一般情况下，客户端应用程序都使用 **SEI 或 SEI 代理接口**来调用服务方法。
> 在有些情况下，需要提供一个**在运行时动态生成的客户端**。当开发人员**不希望创造和维护一个客户端需要额外的开销**时，动态客户端比较适合。
> 由于动态客户端**动态检查 WSDL**，并在 **WSDL 定义的基础上动态创建客户端输入和输出对象**，它**也可以验证 WSDL 文件和输入/输出消息格式**，但实际上**动态客户端并没有调用 Web 服务作为单元测试**。

> [!note] 动态客户端的三大价值
> 1. **免代码生成**：不用 `wsdl2java`、不用维护生成物；
> 2. **运行时适配**：WSDL 变了，客户端不用重新编译（只要方法名/签名不变）；
> 3. **可作 WSDL 校验器**：因为它在运行时解析 WSDL 并构造消息，能**验证 WSDL 与消息格式是否合法**。
>
> ❌ **不适合做单元测试的替代品**——它验证了「消息格式」，不验证「业务逻辑」。

##### 6.6.1 Apache CXF 动态客户端介绍

###### ① 两个工厂类

| 工厂类 | 说明 |
|---|---|
| `JaxWsDynamicClientFactory` | 通过使用该工厂类来阐明动态的概念（**支持 JAX-WS**） |
| `DynamicClientFactory` | 它提供了一个**不支持 JAX-WS** 的类。**如果服务组件不使用 JAX-WS 的任意 API，这个类有用** |

> [!note] 选型
> - 服务端是 JAX-WS（有 `@WebService`、标准 WSDL）→ `JaxWsDynamicClientFactory`；
> - 服务端是**简单前端**或不用任何 JAX-WS API → `DynamicClientFactory`。

###### ② 创建一个简单的动态客户端应用（Java 反射方式）

> 使用 WSDL 文件生成动态客户端，**`JaxWsDynamicClientFactory` 会利用该 WSDL 在内存中创建和维护 SEI 和数据类**。

```java
QName SERVICE_NAME = new QName("http://webservices.cxf.demo/", "ProjectManagerImplService");

// 通过静态方法创建 JaxWsDynamicClientFactory
JaxWsDynamicClientFactory dcf = JaxWsDynamicClientFactory.newInstance();

// 通过 createClient 创建客户端组件，它返回一个 org.apache.cxf.endpoint.ClientImpl 对象
Client client = dcf.createClient("http://localhost:8080/OrderProcess?wsdl", SERVICE_NAME);

// 使用上下文类加载器动态生成一个 Order 实例
Object order = Thread.currentThread().getContextClassLoader()
                    .loadClass("demo.order.Order").newInstance();

// 利用反射给刚生成的 Order 实例赋值
Method m1 = order.getClass().getMethod("setCustomerID", String.class);
Method m2 = order.getClass().getMethod("setItemID", String.class);
Method m3 = order.getClass().getMethod("setQty", Integer.class);
Method m4 = order.getClass().getMethod("setPrice", Double.class);
m1.invoke(order, "C001");
m2.invoke(order, "I001");
m3.invoke(order, 100);
m4.invoke(order, 200.00);

// 调用服务方法 processOrder，该方法还有一个参数 Order
Object[] response = client.invoke("processOrder", order);
```

**另一种方式，使用 `DynamicClientFactory`：**

```java
DynamicClientFactory dcf = DynamicClientFactory.newInstance();
Client client = dfc.createClient("http://localhost:8080/OrderProcess?wsdl", SERVICE_NAME);
ClientImpl projectManager = (ClientImpl) client;
Object[] response = projectManager.invoke("greeting", "greet");
...
```

> [!warning] 原文笔误标注
> 第二段代码中：`DynamicClientFactory dcf = ...` 创建的是变量 **`dcf`**，但下一行用的是 **`dfc.createClient(...)`**（字母顺序颠倒），**代码无法编译**。正确应为 `dcf.createClient(...)`。如实标注。

> [!note] 动态客户端调用三步法（必背）
> ```text
> 1. dcf.createClient(wsdlUrl [, serviceQName])   → 得到 Client（ClientImpl）
> 2. 用「上下文类加载器 + 反射」构造入参对象（因为编译期没有这个类！）
>    Thread.currentThread().getContextClassLoader().loadClass("demo.order.Order")
> 3. client.invoke("方法名", 参数...)  → 返回 Object[]
> ```
> **关键点**：编译期**没有** `Order` 类，只能用**反射**设置属性；这也是动态客户端「省了代码生成、多了反射代码」的代价。

###### ③ 用 Apache CXF 的服务模型（Service Model）创建动态客户端

> 上述代码采用 **Java 反射机制**；Apache CXF 也可以采用其他机制创建动态客户端，例如，采用 **Apache CXF service model** 创建动态的 Web Services 客户端。

**Service Model 结构：**

```text
ServiceInfo
    |
    |-------------- InterfaceInfo
    |                    |
    |                    |--- OperationInfo ---- |--- Input : MessageInfo
    |                                            |--- Output: MessageInfo
    |                                            |--- Faults: MessageInfo
    |
    |-------------- BindingInfo
    |                    |
    |                    |-- BindingOperationInfo
    |
    |-------------- EndpointInfo
```

> [!info] 与 5.5 节的对照（**同一张图，两处出现**）
> 5.5 节的 `model` 组件也画了 `ServiceInfo` → `InterfaceInfo` / `BindingInfo` / `EndpointInfo`。
> 本节的图**更细一层**：把 `InterfaceInfo` 下的 `OperationInfo` 及其 `Input/Output/Faults` 三个 `MessageInfo`，以及 `BindingInfo` 下的 `BindingOperationInfo` 都画出来了。
> **核心结论**：**Service Model 就是 WSDL 的对象化**——`ServiceInfo`=definitions，`InterfaceInfo`=portType，`OperationInfo`=operation，`BindingInfo`=binding，`BindingOperationInfo`=binding 内的 operation，`EndpointInfo`=port。

**示例：用 Service Model 构造入参并调用**

```java
JaxWsDynamicClientFactory dcf = JaxWsDynamicClientFactory.newInstance();
Client client = dcf.createClient("http://localhost:8080/OrderProcess?wsdl");

Endpoint endpoint = client.getEndpoint();
ServiceInfo serviceInfo = endpoint.getService().getServiceInfos().get(0);

QName bindingName = new QName("http://order.demo/", "OrderProcessServiceSoapBinding");
Binding binding = serviceInfo.getBinding(bindingName);

QName opName = new QName("http://order.demo/", "processOrder");
BindingOperationInfo boi = binding.getOperation(opName);

BindingMessageInfo inputMessageInfo = null;
if (!boi.isUnwrapped()) {
    inputMessageInfo = boi.getWrappedOperation().getInput();
} else {
    inputMessageInfo = boi.getUnwrappedOperation().getInput();
}

List<MessagePartInfo> parts = inputMessageInfo.getMessageParts();
MessagePartInfo partInfo = parts.get(0);
Class<?> orderClass = partInfo.getTypeClass();      // 直接拿到类型，不用字符串 loadClass
Object orderObject = orderClass.newInstance();

// 用 PropertyDescriptor 设置属性（比反射 getMethod 更规范）
PropertyDescriptor custProperty = new PropertyDescriptor("customerID", orderClass);
custProperty.getWriteMethod().invoke(orderObject, "C001");
...
Object[] result = client.invoke(opName, orderObject);
```

> [!note] 两种方式对比

| 维度 | 反射方式（②） | Service Model 方式（③） |
|---|---|---|
| 拿到参数类型 | `Thread.currentThread().getContextClassLoader().loadClass("全限定名")` | `partInfo.getTypeClass()`（**从模型直接取**） |
| 设置属性 | `getMethod("setXxx", type).invoke(...)` | `new PropertyDescriptor("xxx", cls).getWriteMethod().invoke(...)` |
| 硬编码 | **类名字符串硬编码** | **QName + 属性名**（稍好，仍硬编码） |
| 是否需要懂 WSDL 结构 | 否 | **是**（要写 bindingName、opName、判断 unwrapped） |
| 优势 | 简单直观 | **能感知 wrapped/unwrapped、能拿到 part 的元信息** |

> [!warning] 原文逻辑存疑：`isUnwrapped()` 的分支
> ```java
> if (!boi.isUnwrapped()) {
>     inputMessageInfo = boi.getWrappedOperation().getInput();
> } else {
>     inputMessageInfo = boi.getUnwrappedOperation().getInput();
> }
> ```
> 语义上「**如果不是 unwrapped，就取 wrapped 的 input**」是自洽的（未解包 → 用包装视图）。
> 但需注意：**`getWrappedOperation()` 返回的 `BindingOperationInfo` 在 CXF 不同版本语义有差异**，且当操作已经是 unwrapped 时 `getWrappedOperation()` 可能返回 `null`。
> 生产代码建议显式判断 `boi.isUnwrapped()` / `boi.isUnwrappedCapable()` 并做 null 检查。如实标注风险。

##### 6.6.2 五种前端的终极对比表

| 前端 | 服务端组件 | 客户端组件 | 类型安全 | 需要 WSDL | 典型场景 |
|---|---|---|---|---|---|
| **JAX-WS 代码优先** | `@WebService` + `JaxWsServerFactoryBean` / `Endpoint.publish` | `JaxWsProxyFactoryBean` / `Service.getPort` | ✅ 强 | ❌（运行时生成） | 内部系统，Java 栈 |
| **JAX-WS WSDL 优先** | `wsdl2java` + 实现 `xxxImpl` | 手写或 `wsdl2java -client` | ✅ 强 | ✅ | 异构集成、契约治理 |
| **简化前端** | `ServerFactoryBean`（`setServiceBean`） | `ClientProxyFactoryBean` | ✅（SEI 接口） | ❌ | 快速原型、无注解偏好 |
| **Provider / Dispatch** | `Provider` 实现类 | `Dispatch` + `invoke` | ❌（XML） | 视情况 | **大报文**、要操作 Header、无类型 |
| **动态客户端** | — | `JaxWsDynamicClientFactory` / `DynamicClientFactory` | ❌（反射） | ✅ | 免生成、WSDL 校验、运维工具 |

#### 第 6 章 小结与高频考点

> [!note] 本章必背清单
> 1. **5 种前端**：JAX-WS、JAX-RS、动态客户端、Provider/Dispatch、简化前端；**JAX-WS 与简化前端支持 SOAP**
> 2. **JAX-WS 两条路线**：代码优先（Java→WSDL，`java2ws`）vs WSDL 优先（WSDL→Java，`wsdl2java -ant -impl -server -d`）
> 3. **9 个注解**及其默认值：`@WebService`（`name` 默认 类名+PortType / `targetNamespace` 默认 包名 / `serviceName` 默认 类名+Service / `portName` 默认 类名+Port；**`portName`、`endpointInterface` 不得写在 SEI 上**）、`@SOAPBinding`（默认 DOCUMENT/LITERAL）、`@WebMethod`（要么全标要么全不标；`exclude=true`）、`@RequestWrapper`/`@ResponseWrapper`（`className` 必填）、`@WebFault`（`name` 必填）、`@Oneway`（须配 `@WebMethod`，方法必须 `void`）、`@WebParam`（`name` 必选，默认 `argN`；`OUT`/`INOUT` 必须 `Holder`）、`@WebResult`
> 4. **Dispatch 两模式**：`MESSAGE`（整信封）/ `PAYLOAD`（仅 Body）；**JAXB 只能 PAYLOAD**
> 5. **Dispatch 四数据类型**：`Source`（通用）、`SOAPMessage`（SOAP+MESSAGE）、`DataSource`（HTTP+MESSAGE）、JAXB（PAYLOAD+`JAXBContext`）
> 6. **SAAJ 创建链**：`MessageFactory` → `SOAPMessage` → `SOAPPart` → `SOAPEnvelope` → `SOAPHeader` / `SOAPBody`
> 7. **`QName` 的 equals/hashCode 不看前缀**
> 8. **动态客户端三步**：`createClient(wsdl)` → 反射/ServiceModel 构造入参 → `client.invoke(opName, obj)`
## 第五部分 CXF 的数据绑定（第 7 章）

> [!abstract] 第 7 章主线
> 数据绑定（DataBindings）= **Java 对象与 XML 互相转换的技术**（第 5 章已给出其接口三角：`DataBinding` / `DataReader` / `DataWriter` + 策略模式）。
> CXF 支持的数据绑定类型：**Aegis、Aegis Databinding、JAXB、MTOM Attachments with JAXB、XMLBeans、SDO**。
> 本章重点是 **JAXB（默认）** 与 **MTOM（二进制附件）**，以及 **XMLBeans** 的两种配置方式。

> [!tip] 复习建议
> 本章的关键决策题是「**什么时候不该用数据绑定**」（7.1.3 两条）与「**大二进制怎么传**」（7.4 Base64 vs MTOM）。MTOM 的启用方式有三种（API / XML / properties），要能互相转换着写。

### 第 7 章 CXF 的数据绑定

#### 7.1 数据绑定（DataBindings）介绍

##### 7.1.1 定义

> **数据绑定是 Java 对象与 XML 互相转换的技术。**

##### 7.1.2 数据绑定的优点（相对于文档模型）

除了编程之外，数据绑定还有其他优点：

| # | 优点 | 机理 |
|---|---|---|
| 1 | **内存中处理文档性能会好** | 由于数据绑定对许多**文档细节进行了抽象** |
| 2 | **内存占用少** | 数据绑定通常所需的内存**比文档模型方法（DOM 等）要少** |
| 3 | **访问速度快** | 由于**不需要遍历文档结构**以获取数据，因此用数据绑定方法访问程序内的数据要比用文档模型方法快 |
| 4 | **特殊类型可被转换成内部表示** | 对于一些特殊类型的数据（**如数字和日期**）可以被转换成**内部表示**，而不是**保留文本形式** |

> [!note] 核心对比：数据绑定 vs 文档模型（DOM/StAX）

| 维度 | 数据绑定（JAXB 等） | 文档模型（DOM） |
|---|---|---|
| 内存 | **少**（只存业务字段） | 多（每个元素/属性/文本都是节点对象） |
| 访问速度 | **快**（直接 getter） | 慢（要遍历/查询节点树） |
| 类型处理 | `int`/`Date` 转成**内部表示** | 全是 `String`，需手工解析 |
| 文档细节保真 | **差**（抽象掉了注释、空白、元素顺序等） | **好**（完整保留） |
| 结构要求 | **需要固定的 Schema/结构** | 任意结构 |

##### 7.1.3 何时**不该**用数据绑定（改用文档模型）

> 如果数据绑定有这么多的好处，何时使用文档模型方法？

| # | 场景 | 说明 |
|---|---|---|
| ① | **需要关注 XML 文档细节** | 如注释、CDATA、实体、元素顺序、空白——数据绑定把它们抽象掉了 |
| ② | **当正在处理的文档不需要遵循固定的结构时** | 数据绑定**不是一种好方法**（Schema 无法预先定义） |

> [!warning] 反直觉结论
> 「数据绑定性能好」不是绝对的：**如果只取文档里 1 个字段，用 StAX 流式读会更快**；数据绑定的优势在于**全量映射 + 反复访问**。
> 另外 6.5 节的 Provider/Dispatch 之所以存在，正是「**大报文 + 不想付编组开销**」——是本章 7.1.3 的直接应用。

##### 7.1.4 CXF 支持的数据绑定类型

CXF 支持的数据绑定类型如下：

| 数据绑定 | 说明 |
|---|---|
| **Aegis** | CXF 特有（见 7.3） |
| **Aegis Databinding** | 同上，指其 `DataBinding` 实现类 |
| **JAXB** | **默认**（见 7.2） |
| **MTOM Attachments with JAXB** | **MTOM** 附件 + JAXB 组合（见 7.4） |
| **XMLBeans** | Apache XMLBeans（见 7.5） |
| **SDO** | Service Data Objects |

> [!info] 与 1.3.2、5.6 的对照
> | 出处 | 列举的数据绑定 |
> |---|---|
> | 1.3.2（概述） | JAXB 2.x、Aegis、Apache XMLBeans、**SDO**、**JiBX** |
> | 5.6（架构） | **Aegis、JAXB、XMLBeans、MTOM**（四个实现组件） |
> | 7.1.4（本章） | Aegis、Aegis Databinding、JAXB、MTOM Attachments with JAXB、XMLBeans、**SDO** |
>
> **差异说明**：三处列举**并不完全一致**（1.3.2 有 JiBX 无 MTOM；5.6 有 MTOM 无 SDO/JiBX；7.1.4 有 SDO、MTOM 无 JiBX）。
> 如实标注：**这是全书在不同章节按不同视角列举的结果**，复习时以「CXF 支持 JAXB / Aegis / XMLBeans / SDO / MTOM（+JiBX）」这一并集为准。

#### 7.2 JAXB 数据绑定

> [!abstract] 7.2 主线
> **Apache CXF 的默认数据绑定是 JAXB。** JAXB 支持**代码优先**和**WSDL 文档优先**两种编程方式（对应 6.2 / 6.3）。

##### 7.2.1 JAXB 介绍

**① 定义**

> 它是一项**根据 XML Schema 产生 Java 类**的技术。JAXB 采用 Java 技术提供一种**简便、快捷**的方式将 Java 类转化为 XML 模式，这样可以**简化 Web Services 开发**。

**② 优点（4 条）**

| # | 优点 | 说明 |
|---|---|---|
| 1 | **简单易用** | 开发人员**不用知道 XML 编程技巧**，就能在 Java 应用程序中利用核心 XML 数据的灵活性，可以充分利用 XML 的优势而**不用依赖于复杂的 XML 处理模型** |
| 2 | **维护性好** | 当数据模型发生改变，**只需重新定义 Schema，然后让 JAXB 重新生成**对 XML 文档进行操纵的类 |
| 3 | **数据兼容性好** | （原文仅列条目，未展开） |
| 4 | **性能好** | 因为 JAXB 运行时**大部分时间都是直接操作内存中的 Java 对象**，只有在**读取和存储时才会使用 I/O 操作** |

> [!warning] 原文缺失
> 第 3 条「数据兼容性好」**原文只有标题、无展开说明**。如实标注。

**③ 缺点（1 条，但很重要）**

> 从 XML 生成对象时，**不能直接生成 JDK 中的对象**（如 `java.awt.Button` 等）。JAXB 在大多数时候**只能生成中间进行数据传递的对象**（如 JavaBean 对象等）。
> 因此，如果要通过 XML 生成 `java.awt.Button` 对象，**需要先从 XML 中利用 JAXB 生成 "MyButton" 对象，再通过 "MyButton" 对象中的数据去初始化 "java.awt.Button" 对象**。
> 这种**间接的数据传递**带来的影响是：**产生大量传递数据的中间对象**。

> [!note] 核心考点：DTO 膨胀（"中间对象"问题）
> JAXB 生成的是**纯数据载体（DTO/JavaBean）**，不能直接产出有行为/有状态的领域对象（如 GUI 组件、带连接池的客户端）。
> 后果：系统里会多出一层 **「XML DTO ↔ 领域对象」的转换代码**。
> 这正是第 4 章 4.4 的 `XmlAdapter` 存在的意义——**用适配器把转换逻辑收敛到一个类里，而不是散落各处**。

##### 7.2.2 Apache CXF 实现 JAXB 的方式

**① 两类可配置属性**

> 支持两种方式配置 JAXB。**JAXB 明确了程序修改操作的两个属性集：上下文属性和编组性质。CXF 允许应用程序添加这些属性。**

**② JAXB 属性如何注入**

> 通过 **`JAXBDataBinding` 类的两个属性**添加内容到 `JAXBDataBinding` 对象中。
> 在 `JAXBDataBinding` 类的 **`contextProperties`** 和 **`marshallerProperties`** 的属性内部都有 **`Map<String,Object>`** 变量。
> **无论开发人员在 `Map<String,Object>` 中传入什么参数，CXF 都将传递给 JAXB。**

| 属性 | 对应 JAXB 的什么 |
|---|---|
| `contextProperties` | `JAXBContext` 的**上下文属性**（`JAXBContext.newInstance(..., properties)`） |
| `marshallerProperties` | `Marshaller` 的**编组属性**（如格式化输出、编码、schema 校验） |

> [!note] 核心结论
> CXF 对这两个 Map **不做任何校验和过滤**——「**无论传入什么参数，CXF 都将传递给 JAXB**」。
> 好处：JAXB 实现的任何私有/扩展属性（如 RI 的 `com.sun.xml.bind.*`）都能透传；
> 风险：**写错 key 不会有报错**，只会静默无效，排查困难。

**③ Spring 配置示例（`contextProperties`）**

```xml
<jaxws:server id="bookServer"
    serviceClass="org.myorg.mytypes.AnonymousComplexTypeImpl"
    address="http://localhost:8080/act"
    bus="cxf">
    <jaxws:invoker>
      <bean class="org.apache.cxf.service.invoker.BeanInvoker">
        <constructor-arg>
          <bean class="org.myorg.mytypes.AnonymousComplexTypeImpl"/>
        </constructor-arg>
      </bean>
    </jaxws:invoker>
    <jaxws:dataBinding>
      <bean class="org.apache.cxf.jaxb.JAXBDataBinding">
        <property name="contextProperties">
          <map>
            <entry>
              <key><value>com.sun.xml.bind.defaultNamespaceRemap</value></key>
              <value>uri:ultima:thule</value>
            </entry>
          </map>
        </property>
      </bean>
    </jaxws:dataBinding>
</jaxws:server>
```

**该配置逐条解析：**

| 元素 / 属性 | 说明 |
|---|---|
| `<jaxws:server>` | 服务端（与 `<jaxws:endpoint>` 类似，但更偏向显式 `serviceBean`/`invoker` 配置） |
| `bus="cxf"` | **显式引用 id 为 `cxf` 的 Bus bean**（即 5.2 中 `CXFBusImpl`） |
| `<jaxws:invoker>` + `BeanInvoker` | 指定**调用器**为 `BeanInvoker`（把请求分派给一个具体 Bean 实例），构造参数是业务实现类 |
| `<jaxws:dataBinding>` | 指定数据绑定实现为 `org.apache.cxf.jaxb.JAXBDataBinding` |
| `contextProperties` 的 entry | key = `com.sun.xml.bind.defaultNamespaceRemap`，value = `uri:ultima:thule`——**把默认命名空间重映射到指定 URI** |

> [!tip] 两个高频 JAXB 属性
> | 属性集 | 常用 key | 作用 |
> |---|---|---|
> | `contextProperties` | `com.sun.xml.bind.defaultNamespaceRemap` | 重映射默认命名空间 |
> | `marshallerProperties` | `jaxb.formatted.output`（=`Marshaller.JAXB_FORMATTED_OUTPUT`） | **XML 缩进格式化输出**（调试时非常好用） |
> | `marshallerProperties` | `jaxb.encoding` | 指定输出编码 |
> | `marshallerProperties` | `jaxb.schemaLocation` | 在输出中写入 `xsi:schemaLocation` |

#### 7.3 Aegis 数据绑定

##### 7.3.0 定位

> 它是 **CXF 框架特有的数据绑定**。

##### 7.3.1 Aegis 介绍

> **Aegis 是一种数据绑定方式，即可以从 Java 对象映射到基于 XML Schema 描述的 XML 文档。**

> [!warning] 原文内容缺失
> 第 7 章语料中，**7.3.1 之后（第 67 行起）至 7.4 之前（第 103 行）为空白行**，即 **Aegis 的详细特性、配置方式、与 JAXB 的对比、示例均未在语料中出现**。
> 按规范如实标注「原文此处缺失」，**不编造**。
> 可确认的信息仅为：① Aegis 是 CXF 特有；② 它做 Java 对象 ↔（基于 XML Schema 描述的）XML 文档映射。

> [!note] Aegis vs JAXB（基于 CXF 通识的补充，仅供对照，**非原文内容**）
> | 维度 | Aegis | JAXB |
> |---|---|---|
> | 归属 | CXF 特有 | Java 标准（JSR-222） |
> | 是否需要注解 | **不需要**（按 Java 类型自动推导） | 需要（或由 Schema 生成） |
> | 集合/Map 支持 | **更宽容**（可直接映射接口、泛型） | 需 `XmlAdapter`（见 4.4） |
> | 契约控制 | 弱 | 强 |
> | 适用 | 快速、内部服务 | 生产、异构集成 |

#### 7.4 MTOM

> [!abstract] 7.4 主线
> **MTOM** 解决一个具体问题：**SOAP 是基于 XML（文本）的，二进制怎么传？**
> 最朴素的做法是 **Base64 内嵌**（体积膨胀约 **1/3**）；MTOM 的做法是**把二进制作为 MIME 附件外挂**，SOAP Body 里只放一个引用（XOP），**整体传输的消息比较小**。

##### 7.4.1 MTOM 简介

**① 定义**

> **MTOM（Message Transmission Optimization Mechanism，消息传输优化机制）**，它是 **W3C 的消息传输优化机制规范**，即**通过 Web Services 方法有效地发送二进制数据**。
> 一般 **MTOM 消息编码与 `WSHttpBinding` 同时使用**。
> **MTOM 是一种机制，用原始字节的形式传输包含 SOAP 消息并且文件内容较大的二进制附件，这样整体传输的消息比较小。**

**② MTOM 是一个标准**

> [!note] 考点
> MTOM 不是 CXF 的私有特性，而是 **W3C 标准**（与 XOP — XML-binary Optimized Packaging 配套）。因此**跨框架可互操作**（.NET WCF 也支持）。

**③ 问题的根源：Base64**

> 在使用 SOAP 进行传递时，首先将被传递的数据进行**序列化**，也就是将数据**转换成字符串**在 XML 文档中传送。在目的地，字符串再被**反序列化**，即再被转换成表示原来的值的数据类型。
> **把二进制数据放入 SOAP 报文最简单的方法是使用 Base64 编码方式**对其进行编码，以实现数据的序列化和反序列化。
> **Base64 是一种很常见的编码规范**，其作用是**将二进制序列化转换为可读的 ASCII 字符序列**，常用在需通过**文本协议**传输二进制数据的情况下，**如 HTTP 和 SMTP**。

**④ Base64 编码原理（**必背，含具体数值**）**

> 把**三个 8bit 的字节**转换成为**四个 6bit 的字节**，然后为 6bit 再**添加两位高位 0**，组成**四个 8bit 的字节**，**不满四个字节的以 `=` 填充**。
> 因为 Base64 将输入的数据编码成只含有 **`{'A-Z', 'a-z', '0-9', '+', '/'}` 这 64 个字符**的字符串，所以称为 Base64 编码。
> **转换后的字符串理论上要比原来的长 1/3。**

| 项目 | 数值 |
|---|---|
| 输入分组 | 3 字节 = **24 bit** |
| 输出分组 | 4 字节 = 4 × (2 位高位 0 + **6 bit**) = **32 bit** |
| 膨胀率 | **4/3 ≈ 1.333**，即**比原来长 1/3** |
| 字符表 | `A-Z`、`a-z`、`0-9`、`+`、`/`（共 **64** 个） |
| 填充符 | `=`（不满 4 字节时） |

> [!warning] 原文笔误
> 「不慢四个字节的以 `=` 填充」应为「**不满**四个字节的」。如实标注。

> [!note] 为什么要算这笔账？
> 1 MB 的图片 → Base64 后 ≈ **1.33 MB**，且要放进 XML 被 DOM/StAX 解析（**CPU + 内存双重开销**）。
> MTOM 后：XML 主体只有几百字节的引用，1 MB 二进制作为 **MIME part 原样传输**，**不膨胀、不做 XML 转义**。

**⑤ 启用后的效果**

> 当 **MTOM 作为一种服务启用**时，MTOM **携带二进制数据并且创建一个附件**。

##### 7.4.2 CXF 实现 MTOM 的方式

###### ① 4 个步骤

1. **配置文件**
2. **注释 POJO**
3. **启动 MTOM 属性**
4. **调用 `DataHandler` 对象实现**

###### ② 原始 Schema（`base64Binary`，未启用 MTOM）

```xml
<schema targetNamespace="http://pictures.com"
        xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <element name="Picture">
    <complexType>
      <sequence>
        <element name="Title"     type="xsd:string"/>
        <element name="ImageData" type="xsd:base64Binary"/>
      </sequence>
    </complexType>
  </element>
</schema>
```

###### ③ 加 `xmime:expectedContentTypes` 注解（Schema 侧改动）

> 开发者希望 `ImageData` 元素能作为**附件**来进行数据传送，要做到这一点，**只需要添加一个 `xmime:expectedContentTypes` 注释即可**。

```xml
<schema targetNamespace="http://pictures.com"
        xmlns:xsd="http://www.w3.org/2001/XMLSchema"
        xmlns:xmime="http://www.w3.org/2005/05/xmlmime">
  <element name="Picture">
    <complexType>
      <sequence>
        <element name="Title" type="xsd:string"/>
        <element name="ImageData" type="xsd:base64Binary"
                 xmime:expectedContentTypes="application/octet-stream"/>
      </sequence>
    </complexType>
  </element>
</schema>
```

**这个改动的作用（原文解释）：**

> 这告诉 CXF 框架，`ImageData` 区域的数据**不仅是为 `base64Binary` 元素创建一个 `byte[]` 数组，也可以是任何内容类型**，系统将创建一个 **`DataHandler`**，而不仅仅只用于流创建。

| 有无 `xmime:expectedContentTypes` | JAXB 映射出的 Java 类型 | 传输方式 |
|---|---|---|
| **无** | `byte[]` | Base64 内嵌 |
| **有（`application/octet-stream`）** | **`DataHandler`** | **MTOM 附件（原始字节）** |

> [!note] 核心考点：类型从 `byte[]` 变成 `DataHandler`
> 这是 MTOM 在 Java 侧的**唯一可见变化**。拿到 `DataHandler` 后：
> ```java
> Picture picture = ...;
> DataHandler handler = picture.getImageData();
> InputStream is = handler.getInputStream();   // 流式读取，不必一次性载入内存
> ```
> **用 `InputStream` 而不是 `byte[]`，是大文件处理的关键**（避免 OOM）。

###### ④ POJO 侧：加 `@XmlMimeType` 注解

> 需要在 POJO 上添加注释表明 `imageData` 字段是一个 MTOM 的内容。

```java
@XmlType
public class Picture {
    private String title;

    @XmlMimeType("application/octet-stream")
    private DataHandler imageData;

    public String getTitle() { return title; }
    public void setTitle(String title) { this.title = title; }

    public DataHandler getImageData() { return imageData; }
    public void setImageData(DataHandler imageData) { this.imageData = imageData; }
}
```

> [!note] 注解速记
> | 位置 | 注解 | 作用 |
> |---|---|---|
> | **XSD** | `xmime:expectedContentTypes="application/octet-stream"` | 声明该元素期望的内容类型 |
> | **Java（POJO）** | `@XmlMimeType("application/octet-stream")` | 等价的 Java 侧声明，告诉 JAXB 生成 `DataHandler` 并走 MTOM |
>
> 两者**二选一即可**（WSDL 优先时改 XSD；代码优先时加注解）。

###### ⑤ 启用 MTOM —— 方式一：JAX-WS API（服务端）

```java
Endpoint ep = Endpoint.publish("http://localhost/myService", new MyService());
SOAPBinding binding = (SOAPBinding) ep.getBinding();
binding.setMTOMEnabled(true);          // 关键：一行启用
```

###### ⑥ 启用 MTOM —— 方式二：XML 配置（JAX-WS 前端）

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:jaxws="http://cxf.apache.org/jaxws"
    xsi:schemaLocation="
   http://www.springframework.org/schema/beans
   http://www.springframework.org/schema/beans/spring-beans-2.0.xsd
   http://cxf.apache.org/jaxws
   http://cxf.apache.org/schema/jaxws.xsd">

  <jaxws:endpoint
    id="helloWorld"
    implementor="demo.spring.HelloWorldImpl"
    address="http://localhost/HelloWorld">
    <jaxws:properties>
      <entry key="mtom-enabled" value="true"/>
    </jaxws:properties>
  </jaxws:endpoint>

</beans>
```

###### ⑦ 启用 MTOM —— 方式三：简化前端（编程方式）

> 如果是**简化前端模式**编写程序，可以在代码中设置 **`ServerFactoryBean`** 或 **`ClientProxyFactoryBean`** 的 MTOM 功能的属性。

```java
Map<String,Object> props = new HashMap<String, Object>();
// Boolean.TRUE or "true" will work as the property value below
props.put("mtom-enabled", Boolean.TRUE);

ClientProxyFactoryBean pf = new ClientProxyFactoryBean();
pf.setPropertyies(props);        // （原文拼写，见下方 warning）
...
YourClient client = (YourClient) pf.create();

ServerFactoryBean sf = new ServerFactoryBean();
sf.setPropertyies(props);
...
sf.create();
```

> [!warning] 原文拼写标注
> `pf.setPropertyies(props)` / `sf.setPropertyies(props)` 中 **`setPropertyies` 拼写错误**（多一个 `e`），正确方法名为 **`setProperties(Map<String,Object>)`**。如实标注。

**同样，如果使用 XML 发布（简化前端）服务端点，配置代码如下：**

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:simple="http://cxf.apache.org/simple"
    xsi:schemaLocation="
http://www.springframework.org/schema/beans
http://www.springframework.org/schema/beans/spring-beans-2.0.xsd
http://cxf.apache.org/simple
http://cxf.apache.org/schema/simple.xsd">
 <!-- 服务端 -->
  <simple:server
    id="helloWorld"
    serviceClass="demo.spring.HelloWorldImpl"
    address="http://localhost/HelloWorld">
    <simple:properties>
      <entry key="mtom-enabled" value="true"/>
    </simple:properties>
  </simple:server>
 <!-- 客户端-->
  <simple:client
    id="helloWorldClient"
    serviceClass="demo.spring.HelloWorldImpl"
    address="http://localhost/HelloWorld">
    <simple:properties>
      <entry key="mtom-enabled" value="true"/>
    </simple:properties>
  </simple:client>

</beans>
```

> [!note] MTOM 启用方式汇总（**必背**）

| 方式 | 前端 | 代码 / 配置 |
|---|---|---|
| **API** | JAX-WS | `((SOAPBinding) endpoint.getBinding()).setMTOMEnabled(true)` |
| **属性（编程）** | 简化前端 | `props.put("mtom-enabled", Boolean.TRUE); factory.setProperties(props)` |
| **属性（XML）** | JAX-WS | `<jaxws:properties><entry key="mtom-enabled" value="true"/></jaxws:properties>` |
| **属性（XML）** | 简化前端 | `<simple:properties><entry key="mtom-enabled" value="true"/></simple:properties>` |

> [!warning] 客户端也要开
> MTOM 是**端到端**的：**服务端开了，客户端也必须开**，否则客户端会按普通 `base64Binary` 解析，拿到 `byte[]` 而不是附件。
> 这是最常见的 MTOM 故障（症状：附件内容为空 / 报类型不匹配）。

###### ⑧ 启用后的业务代码

```java
Picture picture = ...;
DataHandler handler = picture.getImageData();
InputStream is = handler.getInputStream();   // 流式读取附件
```

##### 7.4.3 CXF 实现 MTOM 的例子

###### ① SEI（两个方法：`byte[]` 与 `DataHandler` 对比）

```java
@WebService
public interface ProjectManager {
    ...
    @ResponseWrapper(localName="doByteArrayResponse",
    targetNamespace="http://webservices.cxf.demo/types",
    className="demo.cxf.webservices.types.ByteArrayType")
    @RequestWrapper(localName="doByteArray",
    targetNamespace="http://webservices.cxf.demo/types",
    className="demo.cxf.webservices.types.ByteArrayType")
    @WebMethod
    public void doByteArray(@WebParam(mode=WebParam.Mode.INOUT, name="name",
                            targetNamespace="http://webservices.cxf.demo/types") Holder<String> name,
                            @WebParam(mode=WebParam.Mode.INOUT, name="attachinfo",
                            targetNamespace="http://webservices.cxf.demo/types") Holder<byte[]> attachinfo);

    @ResponseWrapper(localName="doDataHandlerResponse",
    targetNamespace="http://webservices.cxf.demo/types",
    className="demo.cxf.webservices.types.DataHandlerType")
    @RequestWrapper(localName="doDataHandler",
    targetNamespace="http://webservices.cxf.demo/types",
    className="demo.cxf.webservices.types.DataHandlerType")
    @WebMethod
    public void doDataHandler(@WebParam(mode=WebParam.Mode.INOUT, name="name",
                              targetNamespace="http://webservices.cxf.demo/types") Holder<String> name,
                              @WebParam(mode=WebParam.Mode.INOUT, name="attachinfo",
                              targetNamespace="http://webservices.cxf.demo/types") Holder<DataHandler> attachinfo);
}
```

**两个方法的设计意图（关键对比）：**

| 方法 | 附件类型 | 语义 |
|---|---|---|
| `doByteArray` | `Holder<byte[]>` | **不启用 MTOM 时的写法**——二进制以 `byte[]` 整体载入内存，走 Base64 |
| `doDataHandler` | `Holder<DataHandler>` | **启用 MTOM 的写法**——二进制用 `DataHandler` 承载，可流式处理 |

> [!note] 为什么用 `Holder` + `INOUT`？
> 因为这两个方法**既要传入附件、又要回传处理结果**（服务端会写回 `attachinfo.value`），返回类型是 `void`。
> 按 6.2.1.2 ⑧ 的规则：`OUT`/`INOUT` 参数**必须用 `Holder`**，因为 Java 是传值调用。

###### ② 实现类

```java
@WebService
public class ProjectManagerImpl implements ProjectManager {
    public void doByteArray(Holder<String> name, Holder<byte[]> attachinfo) {
        System.out.println("图形数据的大小是: " + attachinfo.value.length);
        name.value = "Hello " + name.value;
    }

    public void doDataHandler(Holder<String> name, Holder<DataHandler> attachinfo) {
        InputStream mtomIn = attachinfo.value.getInputStream();
        ByteArrayOutputStream out = new ByteArrayOutputStream();
        copy(mtomIn, out);
        mtomIn.close();
        // 用原附件的内容重新构造一个 DataHandler 回传，保留原 Content-Type
        attachinfo.value = new DataHandler(
            new ByteArrayDataSource(out.toByteArray(), attachinfo.value.getContentType()));
    }
}
```

> [!note] `doDataHandler` 的关键点
> 1. 用 **`getInputStream()`** 流式读，而不是 `getContent()`（后者可能一次性载入内存）；
> 2. 回传时**显式保留原来的 `getContentType()`**——否则客户端拿到的 MIME 类型会丢失；
> 3. `ByteArrayDataSource` 是 `javax.mail` 的 `DataSource` 实现，把 `byte[]` 包成 DataSource 给 `DataHandler`。

###### ③ 两个包装类型（Wrapper Type）

> 在上述实现类中增加了两种数据类型 `ByteArrayType` 和 `DataHandlerType`，要把这两种数据类型通知到 CXF 框架，所以还要添加两个类。

```java
@XmlAccessorType(XmlAccessType.FIELD)
@XmlType(name="ByteArrayType", propOrder={"name", "attachinfo"})
public class ByteArrayType {
    @XmlElement(required=true)
    protected String name;
    @XmlElement(required=true)
    protected byte[] attachinfo;

    // getter & setter
}

@XmlAccessorType(XmlAccessType.FIELD)
@XmlType(name="DataHandlerType", propOrder={"name", "attachinfo"})
public class DataHandlerType {
    @XmlElement(required=true)
    protected String name;
    @XmlElement(required=true)
    @XmlMimeType("application/octet-stream")     // ← 只有这里多了这一行
    protected DataHandler attachinfo;

    // getter & setter
}
```

> [!note] 两个类的**唯一差异**就是 `@XmlMimeType`
> 这一个注解决定了：JAXB 是生成 `byte[]`（Base64 内嵌）还是 `DataHandler`（MTOM 附件）。
> 其余部分（`propOrder`、`@XmlElement(required=true)`）完全一致——**这是理解 MTOM 最精炼的对照**。
>
> 另外 `@XmlType(propOrder={"name","attachinfo"})` **显式指定了元素顺序**（呼应 4.4 里提到的「不指定时 JAXB 按字母序」问题）。

###### ④ 创建服务（继承 `Service` 的客户端服务类）

```java
@WebServiceClient(name="ProjectManagerService",
                  targetNamespace="http://webservices.cxf.demo/")
public class ProjectManagerService extends Service {
    public final static URL WSDL_LOCATION = new URL("");
    public final static QName ProjectManagerSERVICE =
        new QName("http://webservices.cxf.demo/", "ProjectManagerService");
    public final static QName ProjectManagerPort =
        new QName("http://webservices.cxf.demo/", "ProjectManagerPort");

    public ProjectManagerService(URL wsdlLocation) {
        super(wsdlLocation, ProjectManagerSERVICE);
    }

    public ProjectManagerService(URL wsdlLocation, QName serviceName) {
        super(wsdlLocation, ProjectManagerSERVICE);
    }

    @WebEndpoint(name="ProjectManagerPort")
    public ProjectManager getTestMtomPort() {
        return super.getPort(ProjectManagerPort, ProjectManager.class);
    }
    ...
}
```

> [!warning] 原文问题标注（两处）
> 1. `public final static URL WSDL_LOCATION = new URL("");` —— ① `URL("")` 会抛 `MalformedURLException`；② 作为类字段**没有 `throws` 声明，无法编译**（实际 `wsimport` 生成的代码会用静态块 + try/catch）。如实标注。
> 2. **原文有两个连续的「2、」编号**（「2、创建服务（通过继承 Service）」和「2、发布服务」），第二个应为 **「3、」**。属原文编号错误，如实标注。

###### ⑤ 发布服务（**服务端启用 MTOM**）

```java
Endpoint ep = Endpoint.publish("http://localhost/myService", new MyService());
SOAPBinding binding = (SOAPBinding) ep.getBinding();
binding.setMTOMEnabled(true);
```

###### ⑥ 客户端调用（**客户端也要启用 MTOM**）

```java
ProjectManagerService service = new ProjectManagerService(wsdlURL, SERVICE_NAME);
ProjectManager port = (ProjectManager) service.getPort(PORT_NAME, ProjectManager.class);
SOAPBinding binding = (SOAPBinding) port.getBinding();
binding.setMTOMEnabled(true);              // ← 客户端同样必须启用

Holder<String> name  = new Holder<String>("测试");
Holder<byte[]> param = new Holder<byte[]>();
param.value = new byte[fileSize];
InputStream in = fileURL.openStream();
int len = in.read(param.value);
// 循环读满（read 不保证一次读满，要循环）
while (len < fileSize) {
    len += in.read(param.value, len, (int)(fileSize - len));
}
port.doByteArray(name, param);
```

> [!warning] 循环读取的必要性
> `InputStream.read(byte[])` **不保证一次读满**缓冲区，必须循环直到读满。
> 原文这段循环是**教科书式的正确写法**，值得记住；但同时它把整个文件读进 `byte[]`（`fileSize` 大小），**大文件仍有 OOM 风险**——`doDataHandler` + `InputStream` 才是大数据量的正解。

##### 7.4.4 MTOM 全流程小结

```text
[服务端]                                        [客户端]
POJO: @XmlMimeType("application/octet-stream")  同上
      DataHandler imageData                     DataHandler imageData
          │                                          ▲
          │  MTOM 启用（setMTOMEnabled / mtom-enabled）│
          ▼                                          │
SOAP Body: <xop:Include href="cid:xxx"/>  ──HTTP──>  解析 XOP 引用
MIME part: 原始二进制字节（不膨胀）                   取回 InputStream
```

> [!question] 自测
> 1. Base64 为什么会让数据变长 1/3？
> 2. MTOM 启用后，Java 侧的类型从什么变成什么？由哪个注解/Schema 属性触发？
> 3. 服务端开了 MTOM，客户端没开，会怎样？
>
> **答**：① 3 字节（24 bit）→ 4 字节（32 bit，每字节只有 6 bit 有效 + 2 位补 0），**4/3 = 1.333**；② 从 **`byte[]`** 变成 **`DataHandler`**，由 **`@XmlMimeType("application/octet-stream")`**（Java）或 **`xmime:expectedContentTypes="application/octet-stream"`**（XSD）触发；③ 客户端按普通 `base64Binary` 解析，拿不到附件（内容为空或类型不匹配）——**MTOM 必须两端同时启用**。

#### 7.5 XMLBeans 的使用

> [!abstract] 7.5 主线
> XMLBeans 是**另一种 XML 映射模式**，允许开发人员**像访问任何 Java 对象或 JavaBean 一样访问 XML 文件**。

##### 7.5.1 XMLBeans 简介

**① 定义与特点**

> XMLBeans **以 XML Schema 为基础**建立的、访问 XML 的一种解决方法，具有**既可以完全访问 XML 内容、又不丢失 XML Schema 信息**的强大功能。
> 使用 XMLBeans 可以采用**面向对象的观点**来对待和处理 XML 数据与文档。

**② 类比 ORM（重要记忆点）**

> 可以将 XMLBeans 看成**对象关系映射器（ORM）**，但是**是针对 XML 文件而非关系数据库**。
> XMLBeans 允许访问 Java 对象或 JavaBean，**像访问 XML 文件一样**。

| 对比项 | ORM | XMLBeans |
|---|---|---|
| 映射目标 | 关系数据库 | **XML 文件 / XML Schema** |
| 映射源 | 表结构 | **XML Schema（XSD）** |
| 产物 | Entity 类 | 继承 `XmlObject` 的 Java 类 |

**③ 优点（4 条）**

| # | 优点 | 说明 |
|---|---|---|
| 1 | **基于标记流，可用指针导航** | 它基于**标记流**，因此可以轻松使用**指针**在 XML 数据和文档之间导航，**访问某个数据项时，不需要解析所有的 XML 数据和文档**。**指针接口适用于所有 XML 数据和文档** |
| 2 | **全量生成 Java 类** | 对于**所有 XML Schema** 的 XML 数据和文档，XMLBeans 将**生成这些 XML 数据和文档的 Java 类代码** |
| 3 | **强制 Schema 约束** | 开发者可以使用这些 Java 代码**读/写 XML 文档，并强制执行 XML Schema 中规定的约束** |
| 4 | **忠实描述原始内容** | 生成的 Java 类代码都能够**忠实描述原始 XML 数据和文档的内容**，因为 Java 类代码都是基于**受保护的、最基本的 XML 表现** |

> [!note] XMLBeans 与 JAXB 的根本差异
> JAXB 是「**XML ↔ 业务对象**」（丢掉 XML 细节）；
> XMLBeans 是「**XML ↔ 同时也是 XML 的 Java 对象**」（**保留全部 XML Infoset**，并带 `XmlCursor` 指针）。
> 所以 XMLBeans 适合 **Schema 复杂、必须保真** 的场景（如金融报文、医疗 HL7）。

**④ XMLBeans 的三个主要 API**

| # | API | 说明 |
|---|---|---|
| 1 | **`XmlObject`** | 从 XML Schema 生成的 Java 类**全都继承 `XmlObject`**。这些生成类充当了**强类型的所有要素和 XML 定义的二传手**。**复杂类型主要是 `XmlObject` 的子类，简单类型返回正确的 Java 类型，如 `String` 等** |
| 2 | **`XmlCursor`** | 在**任何 `XmlObject`** 中，开发人员可以得到一个 `XmlCursor` 对象（用于指针式导航） |
| 3 | **`SchemaType`** | **Xml Schema 对象模型**（用于在运行时检视 Schema 元信息） |

##### 7.5.2 CXF 实现 XMLBeans 的方式

###### ① Spring 配置方式

**服务端（方式 A：`<jaxws:server>` + `serviceBean`）**

```xml
<jaxws:server serviceClass="...HelloWorld" address="/hello_world">
    <jaxws:serviceBean>
        <bean class="demo.hw.server.HelloWorldImpl" />
    </jaxws:serviceBean>
    <jaxws:dataBinding>
        <bean class="org.apache.cxf.xmlbeans.XmlBeansDataBinding"/>
    </jaxws:dataBinding>
</jaxws:server>
```

**服务端（方式 B：`<jaxws:endpoint>` + `implementor`）**

```xml
<jaxws:endpoint implementor="...HelloWorldImpl" address="http://localhost/HelloWorld">
    <jaxws:dataBinding>
        <bean class="org.apache.cxf.xmlbeans.XmlBeansDataBinding"/>
    </jaxws:dataBinding>
</jaxws:endpoint>
```

**客户端**

```xml
<jaxws:client serviceClass="...HelloWorld" address="http://localhost:9002/HelloWorld">
    <jaxws:dataBinding>
        <bean class="org.apache.cxf.xmlbeans.XmlBeansDataBinding"/>
    </jaxws:dataBinding>
</jaxws:client>
```

> [!note] 统一规律
> **换数据绑定 = 只改 `<jaxws:dataBinding>` 里的 bean class**，其余（地址、serviceClass/implementor）完全不动。
> 这正是 5.6 「策略模式」的体现：`JAXBDataBinding` / `XmlBeansDataBinding` / `AegisDatabinding` 互换即可。
> **客户端与服务端必须配置相同的数据绑定**，否则消息解析会失败。

###### ② FactoryBeans 编程方式

> 如果不采用 Spring 配置方式而使用编程的方式，可采用数据绑定的 **`ClientProxyFactory`** 或 **`ServerFactoryBean`**。

```java
factory.getServiceFactory().setDataBinding(new org.apache.cxf.xmlbeans.XmlBeansDataBinding());
```

> [!note] 编程方式 vs XML 方式对照
> | 场景 | 配置方式 |
> |---|---|
> | Spring | `<jaxws:dataBinding><bean class="...XmlBeansDataBinding"/></jaxws:dataBinding>` |
> | 编程 | `factory.getServiceFactory().setDataBinding(new XmlBeansDataBinding())` |
>
> 注意编程方式要走 **`getServiceFactory()`** 这一层（呼应 5.4 类图中的 `AbstractServiceFactory`）。

##### 7.5.3 实现简化前端 XMLBeans 数据绑定的例子

###### ① 服务器端点接口

```java
@WebService
public interface ProjectManager {
    public String greeting();
    public Project getDefaultProject();
    ...
}

public class ProjectManagerImpl implements ProjectManager {
}
```

> [!warning] 原文矛盾标注
> 7.5.3 标题写的是「**简化前端** XMLBeans 数据绑定」，但示例的 SEI 上**带 `@WebService` 注解**，而 6.4.1 明确说简化前端「**不支持注解**」。
> 代码使用的是 `ServerFactoryBean` / `ClientProxyFactoryBean`（**确属简化前端**），因此**接口上的 `@WebService` 是多余的/矛盾的**。
> 如实标注：**此处原文自相矛盾**。

###### ② 服务器发布程序

```java
public class ServerFactoryBean {
    public ServerFactoryBean() {
        ProjectManager projectManager = new ProjectManagerImpl();
        ServerFactoryBean svrFactory = new ServerFactoryBean();
        svrFactory.setServiceClass(ProjectManager.class);
        svrFactory.setAddress("http://localhost:9000/ProjectManager");
        svrFactory.setServiceBean(projectManager);
        // 设置数据的绑定模式为 XmlBeansDataBinding
        svrFactory.getServiceFactory().setDataBinding(
            new org.apache.cxf.xmlbeans.XmlBeansDataBinding());
        svrFactory.create();
    }

    public static void main(String[] args) {
        new ServerFactoryBean();
        System.out.println("Server Ready....");
        Thread.sleep(5 * 60 * 1000);
        System.out.println("Server exiting...");
        System.exit(0);
    }
}
```

###### ③ 客户端调用程序

```java
public class ClientProxyFactoryClient {
    public static void main(String[] args) {
        ClientProxyFactoryBean factory = new ClientProxyFactoryBean();
        factory.setServiceClass(ProjectManager.class);
        factory.setAddress("http://localhost:9000/ProjectManager");
        // 设置数据的绑定模式为 XmlBeansDataBinding
        factory.getServiceFactory().setDataBinding(
            new org.apache.cxf.xmlbeans.XmlBeansDataBinding());
        ProjectManager projectManager = (ProjectManager) factory.create();
        Project p = projectManager.getDefaultProject();
    }
}
```

> [!warning] 原文笔误标注
> 客户端代码中原文写作 **`svrFactory.getServiceFactory().setDataBinding(...)`** —— 但客户端类里**根本没有 `svrFactory` 变量**（那是服务端的变量名），正确应为 **`factory.getServiceFactory().setDataBinding(...)`**。
> 属复制粘贴错误，如实标注。

> [!warning] 与 6.4.2 相同的两个问题
> 1. 示例类名 `ServerFactoryBean` 与 CXF 类同名，内部 `new ServerFactoryBean()` 会造成**自引用**；
> 2. `main` 未声明 `throws Exception` 却调用 `Thread.sleep`，**无法编译**。
> （同 6.4.2，属原文示例通病。）

#### 第 7 章 小结与高频考点

> [!note] 本章必背清单
> 1. **数据绑定定义**：Java 对象 ↔ XML 的转换技术
> 2. **4 个优点**：性能好 / 内存少 / 访问快 / 数字日期转内部表示
> 3. **2 个不用数据绑定的场景**：① 需要关注 XML 文档细节；② 文档无固定结构
> 4. **CXF 支持**：Aegis、JAXB（默认）、MTOM with JAXB、XMLBeans、SDO（+ JiBX，见 1.3.2）
> 5. **JAXB 缺点**：不能直接生成 JDK 对象（如 `java.awt.Button`），只能生成中间传递对象 → **DTO 膨胀**
> 6. **`JAXBDataBinding` 两个属性 Map**：`contextProperties`（上下文）、`marshallerProperties`（编组）；**CXF 不校验，原样透传给 JAXB**
> 7. **Base64**：3×8bit → 4×(2+6)bit，**比原来长 1/3**，字符表 64 个，`=` 填充
> 8. **MTOM 触发点**：`@XmlMimeType("application/octet-stream")`（Java）或 `xmime:expectedContentTypes`（XSD）→ 类型由 `byte[]` 变 **`DataHandler`**
> 9. **MTOM 启用 4 种写法**：API `setMTOMEnabled(true)`、`<jaxws:properties key="mtom-enabled">`、`<simple:properties>`、`factory.setProperties(props)`；**两端都要开**
> 10. **XMLBeans**：类比 ORM（针对 XML）、三大 API `XmlObject` / `XmlCursor` / `SchemaType`、配置 `XmlBeansDataBinding`
## 第六部分 CXF 的传输（第 8 章）

> [!abstract] 第 8 章主线
> 传输（Transport）解决「**消息怎么从 A 到 B**」。第 5 章已给出其抽象：**`Conduits`（出站）** 与 **`Destination`（入站）**。
> Apache CXF 支持多种传输协议，包括 **HTTP、HTTPS、JMS 和本地（Local）协议**。**前三者是 TCP 的远程路由协议，而本地协议主要是在 JVM 内部进行信息传递。**
> **传输主要是信息的路由。**
> 本章四种传输：**HTTP（8.2）、JMS（8.3）、Local（8.4）**，HTTPS 作为 HTTP 的安全变体。

> [!tip] 复习抓手
> 本章最有价值的两块：① **WSDL 里 `<soap:binding>` / `<soap12:binding>` / `<http:binding>` 三种 binding 的写法与 URI**；② **JMS 的 `jms:address` 属性表与 `jms:runtimePolicy` / `jms:sessionPoolConfig`（含具体默认值 20 / 500）**。

### 第 8 章 CXF 的传输

#### 8.1 传输协议概述

| 传输 | 类型 | 说明 |
|---|---|---|
| **HTTP** | TCP 远程路由协议 | 默认，对应 `[[HTTPConduit]]` |
| **HTTPS** | TCP 远程路由协议 | HTTP + TLS/SSL |
| **JMS** | TCP 远程路由协议 | 面向消息中间件，**天然异步/可靠** |
| **Local** | **JVM 内部** | 不走网络，用于同进程服务编排 |

> [!note] 核心结论
> **前三者是 TCP 的远程路由协议，而本地协议主要是在 JVM 内部进行信息传递。传输主要是信息的路由。**
> 因此 CXF 把传输抽象成一层：**上层（前端/绑定/数据绑定）完全不用知道自己跑在 HTTP 还是 JMS 上**——这就是 5.8 说的「对绑定和前端屏蔽内部的传输细节」。

#### 8.2 HTTP 传输协议

##### 8.2.1 CXF 支持 HTTP 传输协议介绍

###### ① CXF 支持 HTTP 的两种方式

Apache CXF 对 HTTP 传输协议的支持有**两种方式**：

| # | 方式 | 说明 |
|---|---|---|
| 第一种 | **HTTP 协议上面的 SOAP 协议** | SOAP over HTTP（主流） |
| 第二种 | **简单的 HTTP 协议** | 独立 HTTP 协议（见下 ⑤） |

**SOAP 协议包括 SOAP 1.1 和 SOAP 1.2。**

###### ② SOAP 1.1 协议

1. 可通过 **`<soap:binding>` 元素**定义 SOAP 1.1 协议。
   - `<soap:binding>` 元素是 **`<wsdl:binding>` 元素的子元素**。
   - 当使用 `<soap:binding>` 表示，**标识使用 SOAP 1.1 协议**。
   - 该 `<soap:binding>` 元素中的**传输属性**可以定义一个指定的传输协议，在这种情况下，它将会使用 HTTP。
   - **其 URI 形式为：`http://schemas.xmlsoap.org/soap/http`**
2. WSDL 代码示例（SOAP 1.1 与 HTTP 传输绑定）：

```xml
<wsdl:binding name="HelloServiceHttpBinding" type="tns:HelloServicePortType">
    <wsdlsoap:binding style="document" transport="http://schemas.xmlsoap.org/soap/http"/>
    ...
</wsdl:binding>
```

###### ③ SOAP 1.2 协议

1. 可以通过 **`<soap12:binding>` 协议**来定义 SOAP 1.2 协议。
   - 它是 **`<wsdl:binding>` 的子元素**。
   - 该 `<soap12:binding>` 元素中的传输属性可以定义一个指定的传输协议，在这种情况下，它将会使用 HTTP。
   - **其 URI 形式为：`http://schemas.xmlsoap.org/soap/http`**（原文重复写了两遍该 URI，见下方 warning）
2. WSDL 代码示例：

```xml
<wsdl:binding name="HelloServiceHttpBinding" type="tns:HelloServicePortType">
    <wsdlsoap12:binding style="document" transport="http://schemas.xmlsoap.org/soap/http"/>
    ...
</wsdl:binding>
```

**修改 `service` 元素：**

```xml
<wsdl:service name="HelloService">
    <wsdl:port name="HelloServiceHttpPort" binding="tns:HelloServiceHttpBinding">
        <wsdlsoap12:address location="http://localhost:8080/xfire/services/HelloService" />
    </wsdl:port>
</wsdl:service>
```

> 通过 **`<wsdlsoap12:address>`** 元素来发送 SOAP 1.2 消息。

> [!warning] 原文三处问题（如实标注）
> 1. **URI 重复**：8.2.1 第 4)①条把 `http://schemas.xmlsoap.org/soap/http` **连写了两遍**。
> 2. **小标题写错**：第 4)②条写「下面的 WSDL 代码说明 **SOAP1.1** 与 HTTP 传输绑定」，但该段讲的是 **SOAP 1.2**（元素为 `wsdlsoap12:binding`、地址元素为 `wsdlsoap12:address`）。应为「SOAP 1.2」。
> 3. **SOAP 1.2 的 transport URI 实际为** `http://schemas.xmlsoap.org/soap/http`（两者相同），但**命名空间**不同：SOAP 1.1 用 `http://schemas.xmlsoap.org/wsdl/soap/`，SOAP 1.2 用 `http://schemas.xmlsoap.org/wsdl/soap12/`。原文未区分命名空间，复习时注意。
> 另：示例地址里出现 **`xfire`**（CXF 的前身项目 XFire），是历史遗留路径，属原文内容，如实保留。

**SOAP 1.1 vs SOAP 1.2 对照：**

| 项 | SOAP 1.1 | SOAP 1.2 |
|---|---|---|
| WSDL binding 元素 | `<soap:binding>`（前缀 `wsdlsoap`） | `<soap12:binding>`（前缀 `wsdlsoap12`） |
| WSDL address 元素 | `<soap:address>` | `<soap12:address>` |
| WSDL 命名空间 | `http://schemas.xmlsoap.org/wsdl/soap/` | `http://schemas.xmlsoap.org/wsdl/soap12/` |
| 信封命名空间 | `http://schemas.xmlsoap.org/soap/envelope/` | `http://www.w3.org/2003/05/soap-envelope` |
| Content-Type | `text/xml` | `application/soap+xml` |
| transport URI（HTTP） | `http://schemas.xmlsoap.org/soap/http` | `http://schemas.xmlsoap.org/soap/http` |

###### ④ 独立 HTTP 协议

> Web Services 通常遵循 SOAP 协议，**也可以根据需要使用 HTTP 协议格式发送信息**。
> **独立 HTTP 协议使用 HTTP 消息格式发送 Web Services。它使用 `GET` 和 `POST` 实现消费者和服务端点之间的请求和响应。**

```xml
<wsdl:binding name="HelloServiceHttpBinding" type="tns:HelloServicePortType">
    <http:binding verb="GET"/>
    <wsdl:operation name="processOrder">
        <http:operation locaiton="processOrder"/>
        <input>
          <http:urlEncoded/>
        </input>
          <mime:content type="text/html" />
        <output>
        </output>
    </wsdL:operation>
</wsdl:binding>
```

**元素解析：**

| 元素 | 含义 |
|---|---|
| `<http:binding verb="GET"/>` | 使用 HTTP **GET** 动词（也可用 `POST`） |
| `<http:operation location="processOrder"/>` | 该操作对应的 URL 路径（原文写作 `locaiton`，见 warning） |
| `<http:urlEncoded/>` | **输入的信息**采用**「名称=值」对**的形式（即 `application/x-www-form-urlencoded`） |
| `<mime:content type="text/html"/>` | 输出内容类型为 `text/html` |

**指定服务端点地址：**

```xml
<wsdl:service name="HelloService">
    <wsdl:port name="HelloServiceHttpPort" binding="tns:HelloServiceHttpBinding">
        <http:address location="http://localhost:8080/xfire/services/HelloService" />
    </wsdl:port>
</wsdl:service>
```

> **`<http:address>` 元素用 HTTP 格式发送消息。**

> [!warning] 原文三处笔误
> 1. `<http:operation locaiton="processOrder"/>` —— **`locaiton` 拼写错误**，正确为 **`location`**；
> 2. `</wsdL:operation>` —— **`wsdL` 大小写错误**，正确为 **`</wsdl:operation>`**（XML 对大小写敏感，此写法**不合法**）；
> 3. `<mime:content type="text/html" />` 出现在 `<input>` 之后、`<output>` 之前，**位置可疑**（按 WSDL 规范 `mime:content` 应位于 `<output>` 内部）。如实标注。

> [!note] 独立 HTTP 绑定的定位
> 这是 WSDL 1.1 标准里**非 SOAP** 的 HTTP 绑定，本质是「把服务操作映射成 HTTP GET/POST + query string」——**已经是 REST 的雏形**。
> 现代 CXF 项目**不用这个**（用第 11 章的 JAX-RS），但理解它有助于看懂老 WSDL。

###### ⑤ HTTP 管道（HTTP Conduit）

> Apache CXF 在创建服务中包括**两个 HTTP 选项**：
> 1. 开发者把 **Servlet 传输**部署在 **Servlet 容器**中；
> 2. **独立基于 Jetty 的 HTTP 服务器**。

| 选项 | 说明 | 对应本章其他内容 |
|---|---|---|
| **Servlet 传输** | 部署到 Tomcat/JBoss 等容器，走 `CXFServlet` | 4.3 节 |
| **独立 Jetty** | CXF 自带 Jetty，`Endpoint.publish` 时的默认服务器 | 1.3.3「轻量级容器：Jetty、Tomcat」 |

> [!info] 与 `Conduit` 的关系
> `[[HTTPConduit]]` 是 CXF 的 **HTTP 出站管道实现**（5.8 的 `Conduits` 组件）。
> 客户端所有 HTTP 相关的行为（超时、代理、TLS、Keep-Alive、认证）都配在它上面。
> 获取方式：
> ```java
> Client client = ClientProxy.getClient(proxy);           // 从业务代理拿 Client
> HTTPConduit conduit = (HTTPConduit) client.getConduit(); // 拿 HTTP 出站管道
> ```

##### 8.2.2 HTTPConduit 与 `http-conf` 配置（**补充整理**）

> [!warning] 原文范围说明
> 第 8 章语料对 HTTP Conduit 只给了上面一段（「两个 HTTP 选项」），**没有展开 `ClientPolicy` / `HTTPClientPolicy` 的具体配置项**。
> 但本章所有 Spring 配置都声明了命名空间 **`xmlns:http-conf="http://cxf.apache.org/transports/http/configuration"`**（schemaLocation 指向 `http://cxf.apache.org/schemas/configuration/http-conf.xsd`），说明 CXF 确实提供该配置能力。
> 以下为**基于该命名空间的 CXF 通用配置项整理（非原文逐字内容）**，明确标注为补充，供复习与实操参考。

**`http-conf` 命名空间下的三类配置元素：**

| 元素 | 作用对象 | 说明 |
|---|---|---|
| `<http-conf:conduit>` | **客户端**（出站） | 配置 `HTTPConduit`，可设 `ClientPolicy`（`HTTPClientPolicy`）、`Authorization`、`ProxyAuthorization`、`TLSClientParameters` |
| `<http-conf:destination>` | **服务端**（入站） | 配置 `HTTPDestination`，可设 `ServerPolicy`（`HTTPServerPolicy`） |
| `<http-conf:server>` / `<http-conf:client>` | 端点级 | 与 `jaxws:endpoint` / `jaxws:client` 嵌套使用 |

**`HTTPClientPolicy`（客户端策略）常见配置项：**

| 配置项 | 含义 | 典型值 / 说明 |
|---|---|---|
| `ConnectionTimeout` | **连接超时**（建立 TCP 连接的上限） | 默认 **30000 ms**（30 秒） |
| `ReceiveTimeout` | **接收超时**（等待响应数据的上限） | 默认 **60000 ms**（60 秒） |
| `Connection` | 是否 **Keep-Alive**（连接复用） | `Keep-Alive` / `close` |
| `AllowChunking` | 是否允许 **HTTP chunked** 分块传输 | `true` / `false`；关闭可避免某些老网关不兼容 |
| `ChunkingThreshold` | 分块阈值（字节） | 默认 **4096** |
| `MaxRetransmits` | 重传次数 | 默认 **0** |
| `AutoRedirect` | 是否自动跟随 **3xx 重定向** | `true` / `false` |
| `ProxyServer` / `ProxyServerPort` | **HTTP 代理服务器**与端口 | 需要走代理时设置 |
| `ProxyServerType` | 代理类型 | `HTTP` / `SOCKS` |
| `NonProxyHosts` | 不走代理的主机列表 | 正则/分号分隔 |
| `AcceptEncoding` / `ContentType` | 内容协商头 | 如 `gzip,deflate` |

**编程方式示例：**

```java
Client client = ClientProxy.getClient(port);
HTTPConduit conduit = (HTTPConduit) client.getConduit();
HTTPClientPolicy policy = new HTTPClientPolicy();
policy.setConnectionTimeout(10_000L);   // 连接超时 10 秒
policy.setReceiveTimeout(60_000L);      // 接收超时 60 秒
policy.setConnection(HTTPClientPolicy.CONNECTION_KEEP_ALIVE);  // 保持长连接
policy.setAllowChunking(false);         // 关闭分块（兼容老网关）
conduit.setClient(policy);
```

**XML 方式示例：**

```xml
<http-conf:conduit name="{http://cxf.apache.org/}HelloWorldPort.http-conduit">
    <http-conf:client ConnectionTimeout="10000"
                      ReceiveTimeout="60000"
                      Connection="Keep-Alive"
                      AllowChunking="false"/>
</http-conf:conduit>
```

**TLS/SSL（客户端）配置要点：**

| 配置项 | 作用 |
|---|---|
| `TLSClientParameters` | 承载 SSL 配置的对象 |
| `keyManagers` / `trustManagers` | 客户端证书 / 信任库（`KeyManager[]` / `TrustManager[]`） |
| `secureSocketProtocol` | 协议，如 `TLSv1.2` |
| `disableCNCheck` | 是否**关闭主机名（CN）校验**（测试环境常用，**生产禁止**） |
| `SSLSocketFactory` | 自定义 socket 工厂 |

> [!warning] `conduit` 的 `name` 属性格式（易错）
> `name` 必须是 **`{WSDL 命名空间}端口名.http-conduit`**，例如 `{http://cxf.apache.org/}HelloWorldPort.http-conduit`。
> 写错（命名空间不对 / 端口名不对 / 少了 `.http-conduit` 后缀）→ **配置静默不生效**，是最常见的「配了超时却没用」的原因。
> （对应 JMS 的 `.jms-conduit` / `.jms-destination`，见 8.3.2。）

> [!question] 自测
> 1. 客户端「连接超时」和「接收超时」应该配在哪个对象上？
> 2. WSDL 里如何区分 SOAP 1.1 与 SOAP 1.2 的绑定？
>
> **答**：① 配在 **`HTTPConduit` 的 `HTTPClientPolicy`** 上（`ConnectionTimeout` / `ReceiveTimeout`），通过 `ClientProxy.getClient(p).getConduit()` 或 `<http-conf:conduit>` 设置；② SOAP 1.1 用 `<soap:binding>`（命名空间 `.../wsdl/soap/`），SOAP 1.2 用 `<soap12:binding>`（命名空间 `.../wsdl/soap12/`）；信封命名空间分别为 `http://schemas.xmlsoap.org/soap/envelope/` 与 `http://www.w3.org/2003/05/soap-envelope`。

#### 8.3 JMS 传输协议

> [!abstract] 8.3 主线
> JMS 传输让 CXF 走**消息中间件**（而非 HTTP 请求/响应）。核心价值：**异步、可靠投递、持久化订阅、事务**。
> 关键配置对象：`jms:address`（连接信息）、`jms:JMSNamingProperties`（JNDI 属性）、`jms:runtimePolicy`（消息类型与关联策略）、`jms:sessionPoolConfig`（会话池）。

##### 8.3.1 JMS 简介

**① JMS 定义与 CXF 集成图**

> **JMS：面向消息中间件互通信的应用程序接口。**
> 它**既支持点对点（P2P），也支持订阅/发布（Pub/Sub）**，并提供如下类型支持：
> - **经认可的消息传递**
> - **事务类型的传递**
> - **一致性消息**
> - **具有持久性的订阅者**

**CXF 与 JMS 的集成图（原书插图）：**

```
                     |--------------------------|
                     |   JMS 代理（Broker）      |
                     |                          |
       ------------->| 请求队列(Request queue)   |----------->
客户端               |                          |            服务器
Client               |                          |            Server
       <-------------| 响应队列(Response queue)  |<-----------
                     ----------------------------
```

> [!info] 建议复习原书图表：第 8 章 8.3.1 JMS 与 CXF 集成图
> 图为一个中间大方框「JMS 代理」，内含**请求队列**与**响应队列**两个队列；左侧 `客户端 Client` 用右箭头指向请求队列、用左箭头从响应队列接回；右侧 `服务器 Server` 用箭头从请求队列取、向响应队列回。
> **核心结论**：**JMS 传输是「双队列」模型**——请求与响应走**两个不同的队列**，而不是 HTTP 那样的「同一连接请求-响应」。这决定了 JMS 传输**天然支持异步与解耦**，也需要**额外的关联机制**（消息 ID / CorrelationID）把响应匹配回请求。

**② JMS 的对象模型**

> JMS 发送和接收消息的基础是**连接（Connection）**，它负责**分配 JVM 之外的资源**。

| JMS 概念 | P2P（点对点） | Pub/Sub（发布订阅） |
|---|---|---|
| 连接 | `QueueConnection` | `TopicConnection` |
| 会话 | `Session`（管理消息发送和接收的结构） | 同左 |
| 发送方 | **`QueueSender`** | **`TopicPublisher`** |
| 接收方 | **`QueueReceiver`** | **`TopicSubscriber`** |
| 目的地 | **`Queue`** | **`Topic`** |

> 通常 JMS 提供者**至少为 P2P 事务实现一个 `QueueConnection` 连接**，**至少为 P/S 事务实现一个 `TopicConnection` 连接**。
> 这些连接提供一个 **`Session`**，**它是管理消息发送和接收的结构**。
> **P2P 事务管理的基本结构是 `QueueSender` 和 `QueueReceiver`**；**用于 P/S 事务管理的基本结构是 `TopicSubscriber` 和 `TopicPublisher`**。
> **`Topic` 和 `Queue` 对象封装了每条目标消息的特定信息**。

**③ 开发典型 JMS 程序的 6 个步骤（**必背顺序**）**

1. 通过 **JNDI** 查询 **`ConnectionFactory`**
2. 通过 **JNDI** 查询一个或多个 **`Destination`**
3. 用 **`ConnectionFactory`** 创建一个 **`Connection`**
4. 用 **`Connection`** 创建一个或多个 **`Session`**
5. 用 **`Session` 和 `Destination`** 创建所需的 **`MessageProducer` 和 `MessageConsumer`**
6. **启动 `Connection`**

```text
JNDI 查 ConnectionFactory → JNDI 查 Destination → Connection → Session
                                                                  ↓
                                                   MessageProducer / MessageConsumer
                                                                  ↓
                                                        启动 Connection
```

##### 8.3.2 在 Apache CXF 中使用 JMS

###### ① 消息包装方式

> CXF 中使用**插件通过 JNDI 获取 JMS 引用**。一旦 CXF 建立一个连接到一个 JMS 提供者，**无论作为一个 JMS 的 `JMS ObjectMessage` 或 `TextMessage`，CXF 框架都支持消息包装的传递**。

| 消息类型 | Java 侧数据存储方式 |
|---|---|
| **`ObjectMessage`** | **`byte[]`**（二进制） |
| **`TextMessage`** | **`String`**（文本） |

###### ② JMS 命名空间

> 在 WSDL 中，使用 **`http://cxf.apache.org/transport/jms`** 定义一个 JMS 端点的 **WSDL 扩展**。为了使用 JMS 扩展，在 WSDL 中需要添加下面的命名空间定义：

```xml
xmlns:jms="http://cxf.apache.org/transport/jms"
```

###### ③ 基本端点配置（两种方式）

> JMS 端点需要知道一些**如何建立一个正确的连接目的地的基本信息**，这些信息可以通过 **WSDL** 或 **XML 配置**两种方式之一获取。
> 下面的配置中所描述的元素**都可以用于客户端和服务器端目的地**。

###### ④ 方式一：使用 WSDL —— `jms:address` 属性表

> JMS 目的地信息通过 **`jms:address`** 和子元素提供。
> **`jms:address` 使用下面的属性配置 JMS 代理：**

| 属性 | 含义 |
|---|---|
| `destinationStyle` | 指定 JMS 目的地是一个**队列（queue）还是主题（topic）** |
| `jndiConnectionFactoryName` | 指定**绑定到 JMS 连接工厂的 JNDI 名称**，以供连接到 JMS 目的地使用 |
| `jndiDestinationName` | 指定**绑定到 JMS 连接工厂的 JNDI 名称**，以供**请求**被发送 |
| `jndiReplyDestinationName` | 指定**绑定到 JMS 连接工厂的 JNDI 名称**，以供**答复**被发送。用于**自定义目的地进行答复** |
| `connectionUserName` | 连接到 JMS 代理时的**用户名** |
| `connectionPassword` | 连接到 JMS 代理时的**密码** |

**`jms:JMSNamingProperties` 元素（子元素）：**

> `jms:address` 的子元素，允许开发人员通过指定特定值来达到**连接到 JNDI 提供者**的属性。
> 该元素有**两个属性：`name` 和 `value`**。`name` 属性指定设置的属性名称，`value` 属性指定属性值。

**使用命名答复地址（默认行为）：**

> 默认，**CXF 端点使用 JMS 创造一个来回送答复的临时队列**，可以通过**修改 `jndiReplyDestinationName` 属性**更改此项配置。
> **客户端端点将监听指定的目的地答复，并在所有传出请求覆盖的 `ReplyTo` 领域指定属性值。**
> **如果没有在请求中指定任何目的地，服务端点将使用 `jndiReplyDestinationName` 作为答复位置。**

**WSDL 配置示例：**

```xml
<service name="JMSService">
    <port binding="tns:Greeter_SOAPBinding" name="SOAPPort">
        <jms:address jndiConnectionFactoryName="ConnectionFactory"
                     jndiDestinationName="dynamicQueues/test.cxf.jmstransport">
             <jms:JMSNamingProperties name="java.naming.factory.initial"
                                      value="org.apache.activemq.jndi.ActiveMQInitialContextFactory" />
             <jms:JMSNamingProperties name="java.naming.provider.url"
                                      value="tcp://localhost:61616" />
        <jms:address>
    </port>
</service>
```

> [!warning] 原文 XML 错误
> 示例中**结束标签写成了 `<jms:address>`**（应为 **`</jms:address>`**），且 `<jms:address>` 未自闭合却缺少 `/`。XML 不合法，如实标注。

###### ⑤ 方式二：使用 XML 配置

> 除了使用 WSDL 文件指定一个 JMS 端点的连接信息外，还可以用 **XML 文件**进行配置。

**配置元素（两个）：**

| 元素 | 作用 | `name` 属性格式 |
|---|---|---|
| **`jms:conduit`** | 该元素中包含一个**消费者（客户端）端点配置** | **`{WSDLNamespace}WSDLPortName.jms-conduit`** |
| **`jms:destination`** | 该元素包含一个**提供者（服务端）端点配置** | **`{WSDLNamespace}WSDLPortName.jms-destination`** |

> [!warning] 原文笔误
> 原文把格式写成 **`{WSDLNamespace}WSDLPortName.jsm-conduit`** 和 **`.jsm-destination`**（**`jsm` 而非 `jms`**，字母顺序颠倒）。
> 但**后文示例**中写的是正确的 `.jms-conduit` / `.jms-destination`。**原文前后不一致**，如实标注，正确后缀为 **`.jms-conduit` / `.jms-destination`**。

**地址元素：** 也是通过 `jms:address` 基本配置添加子元素，**与在 WSDL 中使用相同**。

**XML 配置示例：**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
 xmlns:http-conf="http://cxf.apache.org/transports/http/configuration"
 xmlns:simple="http://cxf.apache.org/simple"
 xsi:schemaLocation="http://www.springframework.org/schema/beans
                     http://www.springframework.org/schema/beans/spring-beans.xsd
                     http://cxf.apache.org/transports/http/configuration
                     http://cxf.apache.org/schemas/configuration/http-conf.xsd
                     http://cxf.apache.org/simple
                     http://cxf.apache.org/schemas/simple.xsd">

<import resource="classpath:META-INF/cxf/cxf.xml"/>
<import resource="classpath:META-INF/cxf/cxf-extension-soap.xml"/>
<import resource="classpath:META-INF/cxf/cxf-servlet.xml"/>

<jms:conduit name="{http://cxf.apache.org/jms_endpt}HelloWorldJMSPort.jms-conduit">
    <jms:address destinationStyle="queue"
                 jndiConnectionFactoryName="myConnectionFactory"
                 jndiDesinationName="myDestination"
                 jndiReplyDestinationName="myReply">
         <jms:JMSNamingProperties name="java.naming.factory.initial" value="org.apache.activemq.jndi.ActiveMQInitialContextFactory" />
         <jms:JMSNamingProperties name="java.naming.provider.url" value="tcp://localhost:61616" />
    </jms:address>
</jms:conduit>
</beans>
```

> [!warning] 原文拼写错误
> 示例中 `jndiDesinationName="myDestination"` **缺少 `t`**，正确属性名为 **`jndiDestinationName`**（对照 ④ 的属性表）。如实标注。

###### ⑥ 消费者端点配置（消息类型）

> JMS 消费者端点指定它们所使用的**消息类型**，可以使用 **`JMS ObjectMessage` 或 `JMS TextMessage`**。
> **前者使用 `byte[]` 作为数据存储方法，后者使用 `String` 作为数据存储方法。**
> 它也可以通过 **WSDL 和 XML** 进行配置。

###### ⑦ 服务端点配置 —— `jms:runtimePolicy`

> 使用一个 **`jms:runtimePolicy` 元素的一个属性**来指定消费者支持的消息类型。**`messageType`** 指定时使用 `JMS ObjectMessage` 或 `JMS TextMessage`。

**`jms:runtimePolicy` 属性表（**含默认值，必背**）：**

| 属性 | 含义 | 默认值 |
|---|---|---|
| `messageType` | 指定消息类型（`ObjectMessage` / `TextMessage`） | — |
| `useMessageIDAsCorrealationID` | 指定 JMS 代理是否使用**消息 ID** 去**关联消息** | **`false`** |
| `durableSubscriberName` | 指定一个名称，用于注册一个**持久订阅** | — |
| `messageSelector` | 指定一个使用**选择器**的消息字符串值 | — |
| `transactional` | 指定本地 JMS broker 是否将**创建消息过程中的事务** | **`false`** |

> [!warning] 原文拼写标注
> `useMessageIDAsCorrealationID` 拼写有误（**`Correalation`**），CXF 实际属性为 **`useMessageIDAsCorrelationID`**。如实标注。

> [!note] 三个关键属性的作用
> | 属性 | 为什么重要 |
> |---|---|
> | `useMessageIDAsCorrelationID` | **请求-响应关联**：客户端怎么知道哪个响应是自己的？默认用 `CorrelationID`，设为 true 则用 `MessageID`。**两边必须一致**，否则响应匹配不上（超时） |
> | `durableSubscriberName` | **持久订阅**：订阅者离线时消息不丢（Pub/Sub 场景必需） |
> | `transactional` | **事务**：本地 JMS broker 事务，保证「取消息 + 处理」的原子性 |

**消费者端点配置示例：**

```xml
<jms:conduit name="{http://cxf.apache.org/jms_endpt}HelloWorldJMSPort.jms-conduit">
    <jms:address destinationStyle="queue" ... />
    <jms:runtimePolicy messageType="binary"/>
</jms:conduit>
```

> [!note] `messageType="binary"` → 对应 **`ObjectMessage`**（`byte[]`）；`text` → 对应 **`TextMessage`**（`String`）。

###### ⑧ 会话池配置 —— `jms:sessionPoolConfig`

> 使用 **`jms:sessionPoolConfig`** 元素来配置一个端点的 **JMS 会话池**。此属性设置 **JMS 会话的使用数量**。
> **端点被保证维持 JMS 会话数量不低于低位也不高于高位。**

| 属性 | 含义 | **默认值** |
|---|---|---|
| `lowWaterMark` | 指定 JMS 会话池**最低数量** | **20** |
| `highWaterMark` | 指定 JMS 会话池**最高数量** | **500** |

> [!note] 两个默认值是硬考点：**低水位 20、高水位 500**。
> 会话池的作用：JMS `Session` 创建代价高（要跟 broker 交互），池化后复用；`lowWaterMark` 保证**预热**到 20 个，`highWaterMark` 限制**峰值**不超 500，防止连接打爆 broker。

##### 8.3.3 Spring 注入实现 JMS 的例子

###### ① 消息组件程序（启动 ActiveMQ Broker）

```java
import org.apache.activemq.broker.BrokerService;

public final class MessageBroker {
    // 创建并启动代理
    public static void main(String[] args) {
        BrokerService broker = new BrokerService();
        broker.setPersistenceAdatper(new MemoryPersistenceAdapter());  // 内存持久化（非持久化）
        broker.addConnector("tcp://localhost:61616");                  // 监听端口 61616
        broker.start();
        Thread.sleep(5 * 60 * 1000);
        broker.stop();
    }
}
```

> [!warning] 原文三处拼写错误（如实标注）
> 1. `BrokenService broker = new BrokenService();` —— 应为 **`BrokerService`**（`Broken` → `Broker`）；
> 2. `broker.setPersistenceAdatper(...)` —— 应为 **`setPersistenceAdapter`**（`Adatper` → `Adapter`）；
> 3. `main` 未声明 `throws Exception` 却调用 `Thread.sleep` 与 `broker.start()`（后者抛 `Exception`），**无法编译**。
>
> 另：`MemoryPersistenceAdapter` 是 ActiveMQ 的类，意为**消息只存内存**（重启即丢），适合示例/测试。

###### ② 服务端点 SEI 和相关对象

> 同上（复用 `ProjectManager` / `ProjectManagerImpl`）。

###### ③ 服务器发布程序（**关键：定制 Bus**）

```java
public class Server {
    public Server() {
        ProjectManager pm = new ProjectManagerImpl();
        String address = "http://localhost:9000/ProjectManager";
        // 用 SpringBusFactory 从指定配置文件创建 Bus
        org.apache.cxf.bus.spring.SpringBusFactory factory = new SpringBusFactory();
        Bus bus = factory.createBus("demo/cxf/transport/jms/server/server-bean.xml");
        factory.setDefaultBus(bus);       // 设为默认 Bus，后续 Endpoint.publish 会用它
        Endpoint.publish(address, pm);
    }

    public static void main(String[] args) {
        new Server();
        ...
    }
}
```

> [!note] 核心考点：为什么要 `SpringBusFactory.createBus(...)`
> 因为 JMS 传输不是 CXF 默认装配的 HTTP 传输，需要在 Spring 配置里注册 `jms:destination` 与 `JMSConfiguration`。
> **做法**：① 用 `SpringBusFactory` 从**自己的配置文件**创建一个 Bus；② `setDefaultBus(bus)` 把它设为**默认**；③ 之后 `Endpoint.publish` 才会在**这个 Bus 上**发布端点，从而拿到 JMS 传输。
> 若先 publish 再设 Bus，端点会挂在默认 Bus 上，**JMS 配置不生效**——顺序很重要。

**配置文件 `server-bean.xml`：**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
 xmlns:http-conf="http://cxf.apache.org/transports/http/configuration"
 xmlns:simple="http://cxf.apache.org/simple"
 xsi:schemaLocation="http://www.springframework.org/schema/beans
                     http://www.springframework.org/schema/beans/spring-beans.xsd
                     http://cxf.apache.org/transports/http/configuration
                     http://cxf.apache.org/schemas/configuration/http-conf.xsd
                     http://cxf.apache.org/simple
                     http://cxf.apache.org/schemas/simple.xsd">

<import resource="classpath:META-INF/cxf/cxf.xml"/>
<import resource="classpath:META-INF/cxf/cxf-extension-soap.xml"/>
<import resource="classpath:META-INF/cxf/cxf-servlet.xml"/>

<!-- JMS 入站目的地 -->
<jms:destination name="{http://service.test/}IHelloPort.jms-destination">
    <jms:address destinationStyle="queue"
                 jndiConnectionFactoryName="ConnectionFactory"
                 jndiDestinationName="dynamicQueues/test.cxf.jmstransport.queue"
                 connectionUserName="testUser" connectionPassword="testPassword">
        <jms:JMSNamingProperty name="java.naming.factory.initial" value="org.apache.activemq.jndi.ActiveMQInitialContextFactory" />
        <jms:JMSNamingProperty name="java.naming.provider.url" value="tcp://localhost:61616" />
    </jms:address>
</jms:destination>

<!-- 用 JMSConfigFeatures 把 JMSConfiguration 挂到端点上 -->
<jaxws:endpoint id="ProjectManager" implementor="...ProjectManagerImpl" address="jms://">
    <jaxws:features>
        <bean class="org.apache.cxf.transport.jms.JMSConfigFeatures" p:jmsConfig-ref="jmsConfig">
    </jaxws:features>
</jaxws:endpoint>

<bean id="jmsConfig" class="org.apache.cxf.transport.jms.JMSConfiguration"
      p:connectionFactory-ref="jmsConnFactory"
      p:targetDestination="test.cxf.jmstransport.queue"/>

<bean id="jmsConnFactory" class="org.apache.activemq.ActiveMQConnectionFactory">
    <property name="brokerURL" value="tcp://localhost:61616"/>
</bean>
```

**该配置的三层结构：**

| 层 | 元素 | 作用 |
|---|---|---|
| 连接层 | `jmsConnFactory`（`ActiveMQConnectionFactory`） | 真正连 broker，`brokerURL=tcp://localhost:61616` |
| 配置层 | `jmsConfig`（`JMSConfiguration`） | 聚合连接工厂 + 目标队列名 |
| 特性层 | `JMSConfigFeatures` + `<jaxws:features>` | 把 JMS 配置**作为 Feature 注入端点**（呼应第 14 章的 `@Features` / Feature 机制） |

> [!note] `address="jms://"` 的含义
> 端点地址写成 **`jms://`** 表示「用 JMS 传输」，具体队列由 `JMSConfiguration.targetDestination` 决定。
> 这与 HTTP 的 `http://host:port/path`、Local 的 `local://name` 是同一套 **URL Scheme → TransportID** 映射机制。

###### ④ 客户端及配置文件

```java
public class Client {
    public static void main(String[] args) {
        ClassPathXmlApplicationContext context =
            new ClassPathXmlApplicationContext(new String[] {"/demo/cxf/helloworld/client/client-beans.xml"});
        ProjectManager projectManager = (ProjectManager) context.getBean("xxx");
    }
}
```

```xml
...
<jaxws:client id="ProjectManager" ServiceClass="...ProjectManager" address="jms://">
    <jaxws:features>
        <bean class="org.apache.cxf.transport.jms.JMSConfigFeatures" p:jmsConfig-ref="jmsConfig">
    </jaxws:features>
</jaxws:client>
...
```

> [!warning] 原文问题标注
> 1. 属性名写成 **`ServiceClass`**（首字母大写），Spring/CXF 的属性名应为 **`serviceClass`**（首字母小写）。如实标注。
> 2. `context.getBean("xxx")` 的 `"xxx"` 是占位符，应填配置中 `<jaxws:client id="ProjectManager">` 的 id。
> 3. `<bean ... p:jmsConfig-ref="jmsConfig">` **未闭合**（缺少 `/>` 或 `</bean>`），XML 不合法。

**运行顺序（原文明确）：**

> **运行时先启动 `MessageBroker`，再启动 `Server`，最后调用 `Client`。**

> [!note] 为什么顺序不能乱？
> - 先起 **Broker**：JMS 服务端点启动时要用 JNDI 查 `ConnectionFactory`、连 `tcp://localhost:61616`，**broker 不在就会连不上**；
> - 再起 **Server**：服务端在队列上注册消费者；
> - 最后 **Client**：发请求到请求队列，从响应队列（或临时队列）取回。
> 这正是「JMS 是**异步解耦**」的体现：**生产者和消费者不需要同时在线**（与 HTTP 必须两端同时在相反）。

##### 8.3.4 JMS vs HTTP 传输对比

| 维度 | HTTP | JMS |
|---|---|---|
| 通信模型 | 同步请求-响应（同一连接） | **双队列**（请求队列 + 响应队列） |
| 两端是否需同时在线 | **是** | **否**（消息可暂存） |
| 可靠性 | 靠重试 | **持久化、事务、持久订阅** |
| 异步 | 需 CXF 异步机制 | **天然异步** |
| 响应关联 | 同一连接天然对应 | 需 `CorrelationID` / `MessageID`（`useMessageIDAsCorrelationID`） |
| 传输单元 | SOAP/XML over HTTP | `ObjectMessage`（`byte[]`）或 `TextMessage`（`String`） |
| 地址形式 | `http://host:port/path` | `jms://` + `jms:address` 配置 |
| 典型场景 | 同步查询、REST | **削峰、可靠投递、跨系统异步集成** |

#### 8.4 Local 传输协议

> [!abstract] 8.4 主线
> Local 传输 = **同一 JVM 内的服务调用**，不走网络。
> **该消息首先被序列化，并通过管道（Conduit）模式从一个服务器端点到另一个服务器端点。**
> **它采用的传输协议链接为 `local://{端点名称}`，其中端点名称可以支持任何字符集。**

##### 8.4.1 Local 传输概述

| 要点 | 说明 |
|---|---|
| 适用范围 | **一个单独的 JVM 内部**发送消息 |
| 处理方式 | 消息**首先被序列化**，并通过**管道模式**从一个服务器端点到另一个服务器端点 |
| 地址格式 | **`local://{端点名称}`** |
| 端点名称 | **可以支持任何字符集** |

> [!warning] 注意：Local **仍然会序列化**
> 虽然不走网络，但消息**还是要经过序列化**（XML → 消息对象）。
> 所以 Local 传输省掉的是：**TCP 连接、HTTP 头解析、网络往返**；**没省掉**：数据绑定（编组/解组）与拦截器链的开销。
> 这是"Local 比 HTTP 快但不如直接方法调用快"的原因。

##### 8.4.2 CXF 的 Local 配置和使用

###### ① 基于 JAX-WS 的使用

**代码方式（一行）：**

```java
Endpoint.publish("local://hello", new HelloServiceImpl());
```

**配置文件方式：**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
 xmlns:soap="http://cxf.apache.org/bindings/soap"
 xmlns:simple="http://cxf.apache.org/simple"
 xsi:schemaLocation="http://www.springframework.org/schema/beans
                     http://www.springframework.org/schema/beans/spring-beans.xsd
                     http://cxf.apache.org/bindings/soap
                     http://cxf.apache.org/schemas/configuration/soap.xsd
                     http://cxf.apache.org/simple
                     http://cxf.apache.org/schemas/simple.xsd">

<import resource="classpath:META-INF/cxf/cxf.xml"/>
<import resource="classpath:META-INF/cxf/cxf-extension-soap.xml"/>

<!-- 注册 LocalTransportFactory 并声明它支持哪些 transportIds -->
<bean class="org.apache.cxf.transport.local.LocalTransportFactory">
    <property name="transportIds">
        <list>
            <value>http://cxf.apache.org/transports/local</value>
            <value>http://schemas.xmlsoap.org/soap/http</value>
            <value>http://schemas.xmlsoap.org/wsdl/soap/http</value>
        </list>
    </property>
<bean>

<jaxws:endpoint name="helloWorld" address="local://hello" implementor="org.example.HelloServiceImpl"/>
</beans>
```

> [!warning] 原文 XML 错误
> `<bean class="org.apache.cxf.transport.local.LocalTransportFactory">` 的**结束标签写成了 `<bean>`**，应为 **`</bean>`**。XML 不合法，如实标注。

**`transportIds` 列表的三个值（**必背**）：**

| transportId | 含义 |
|---|---|
| `http://cxf.apache.org/transports/local` | **Local 传输自身**的 ID |
| `http://schemas.xmlsoap.org/soap/http` | **SOAP over HTTP** 的绑定 ID |
| `http://schemas.xmlsoap.org/wsdl/soap/http` | **WSDL 中 SOAP over HTTP** 的绑定 ID |

> [!note] 核心考点：为什么要把 `soap/http` 也注册给 Local？
> 因为服务的 WSDL 里写的绑定是 **`soap/http`**。若 `LocalTransportFactory` 不认领这个 ID，CXF 就会去找 HTTP 传输。
> **把 `soap/http` 也注册给 Local**，等于告诉 CXF：「凡是写 `soap/http` 的端点，**都用 Local 管道走**」。
> 这就是 **Local 传输最常用的技巧：不改 WSDL，就能把 SOAP 服务切成本地调用**（用于测试、或同进程内服务编排）。

###### ② 采用简化模式（编程注册）

> 使用本地传输协议之前，开发人员需要在**总线的 `LocalTransportFactory`** 注册**默认 SOAP 的 transportURI**。

```java
Bus bus = BusFactory.getDefaultBus();
LocalTransportFactory localTransport = new LocalTransportFactory();

// 注册 Destination 工厂（入站）
dfm.registerDestinationFactory("http://schemas.xmlsoap.org/soap/http", localTransport);
dfm.registerDestinationFactory("http://schemas.xmlsoap.org/wsdl/soap/http", localTransport);
dfm.registerDestinationFactory("http://schemas.xmlsoap.org/bindings/xformat", localTransport);
dfm.registerDestinationFactory("http://cxf.apache.org/transports/local", localTransport);

// 注册 Conduit 发起器（出站）
ConduitInnitiatorManager extension = bus.getExtension(ConduitInnitiatorManager.class);
extension.registerConduitInitiator("http://cxf.apache.org/transports/local", localTransport);
extension.registerConduitInitiator("http://schemas.xmlsoap.org/wsdl/soap/http", localTransport);
extension.registerConduitInitiator("http://schemas.xmlsoap.org/soap/http", localTransport);
extension.registerConduitInitiator("http://schemas.xmlsoap.org/bindings/xformat", localTransport);
```

**注册清单（**4 个 URI × 2 个方向**）：**

| transportURI | Destination（入站） | Conduit（出站） |
|---|---|---|
| `http://schemas.xmlsoap.org/soap/http` | ✅ | ✅ |
| `http://schemas.xmlsoap.org/wsdl/soap/http` | ✅ | ✅ |
| `http://schemas.xmlsoap.org/bindings/xformat` | ✅ | ✅ |
| `http://cxf.apache.org/transports/local` | ✅ | ✅ |

> [!warning] 原文问题标注（3 处）
> 1. **`dfm` 未定义**：代码直接用了 `dfm.registerDestinationFactory(...)`，但前文没有 `DestinationFactoryManager dfm = bus.getExtension(DestinationFactoryManager.class);` 之类的声明。按对照的 `ConduitInnitiatorManager` 写法，应为 **`DestinationFactoryManager dfm = bus.getExtension(DestinationFactoryManager.class);`**。如实标注。
> 2. **`ConduitInnitiatorManager` 拼写**：应为 **`ConduitInitiatorManager`**（`Innitiator` → `Initiator`）。
> 3. **`http://schemas.xmlsoap.org/bindings/xformat`** 这个 URI 中 `xformat` 疑为 CXF 内部「XML Format」绑定的 ID，与常见的 `http://cxf.apache.org/bindings/xformat` 写法不同；原文如此，如实保留。

###### ③ 简化前端 + Local 的工厂 Bean 用法

> 也可以通过使用 **`local://` 地址**的方式获得服务器和客户端工厂的 Bean。

```java
// 服务端
ServerFactoryBean sf = new ServerFactoryBean();
sf.setAddress("local://hello");
sf.setServiceBean(new HelloServiceImpl());
sf.setServiceClass(HelloService.class);
sf.create();

// 客户端
ClientProxyFactoryBean cf = new ClientProxyFactoryBean();
cf.setAddress("local://hello");
cf.setServiceClass(HelloService.class);
HelloService h = (HelloService) cf.create();
```

> [!note] 核心结论：Local 用法的「零改动」特性
> 与 HTTP 版本相比，**唯一变化就是把 `setAddress` 的值从 `http://...` 换成 `local://hello`**，其余代码一行不改。
> 这是 5.8「传输抽象层对前端和绑定隐藏细节」最直观的证明。
> **典型用途**：单元测试里把 SOAP 服务跑在本地，避免起端口、避免网络不稳定。

#### 第 8 章 小结与高频考点

> [!note] 本章必背清单
> 1. **四种传输**：HTTP / HTTPS / JMS（TCP 远程路由）+ **Local（JVM 内部）**；**传输主要是信息的路由**
> 2. **CXF 两种 HTTP 选项**：Servlet 传输（部署在 Servlet 容器）/ 独立 Jetty HTTP 服务器
> 3. **SOAP 1.1 vs 1.2 的 WSDL 元素**：`<soap:binding>` vs `<soap12:binding>`；`<soap:address>` vs `<soap12:address>`；transport URI 都是 `http://schemas.xmlsoap.org/soap/http`
> 4. **独立 HTTP 绑定**：`<http:binding verb="GET">` + `<http:operation location>` + `<http:urlEncoded/>`（名称=值对）+ `<http:address>`
> 5. **HTTPConduit 配置**：`ClientPolicy`（`ConnectionTimeout` 默认 30000、`ReceiveTimeout` 默认 60000、Keep-Alive、chunking 默认阈值 4096、代理、TLS）；`name` 格式 `{WSDLNamespace}PortName.http-conduit`
> 6. **JMS 6 步开发法**：JNDI 查 ConnectionFactory → 查 Destination → 建 Connection → 建 Session → 建 Producer/Consumer → 启动 Connection
> 7. **`jms:address` 6 属性**：`destinationStyle`、`jndiConnectionFactoryName`、`jndiDestinationName`、`jndiReplyDestinationName`、`connectionUserName`、`connectionPassword`
> 8. **`jms:runtimePolicy`**：`messageType`、`useMessageIDAsCorrelationID`（默认 **false**）、`durableSubscriberName`、`messageSelector`、`transactional`（默认 **false**）
> 9. **`jms:sessionPoolConfig`**：`lowWaterMark` 默认 **20**、`highWaterMark` 默认 **500**
> 10. **两种 JMS 消息**：`ObjectMessage` → `byte[]`；`TextMessage` → `String`
> 11. **Local**：地址 `local://{端点名称}`；**仍会序列化**；通过把 `soap/http` 注册给 `LocalTransportFactory` 实现「不改 WSDL 切本地」
> 12. **JMS 示例运行顺序**：`MessageBroker` → `Server` → `Client`
## 第七部分 CXF 的配置、调试和日志（第 9 章）

> [!abstract] 第 9 章主线
> 第 9 章讲「**CXF 的配置从哪来、怎么改、出问题怎么查**」。
> 可确认的原文内容：**CXF 的配置管理包括 4 部分——配置文件、Bus 配置、Feature 列表和 JMX 管理**。

> [!warning] **源文件严重缺失（务必知悉）**
> 第 9 章语料**只有 9.1 与 9.1.1 两节**，共 14 行、约 300 字，到「CXF 的配置文件和 Spring 配置文件 XSD 格式一样」即结束。
> **未出现**：9.1.2 及之后的 Bus 配置、Feature 列表、JMX 管理，**以及 9.2（调试）、9.3（日志 / log4j category 配置）的全部内容**。
> 按规范「缺失处如实标注、不编造」：下面只写原文确有的 9.1 / 9.1.1；随后补一节**明确标注为「补充」**的配置与日志小结，其来源为**本书前几章已出现过的真实配置片段**与 CXF 通用实践，不作原文冒充。

### 第 9 章 CXF 的配置、调试和日志

#### 9.1 CXF 的配置

> **Apache CXF 的配置管理包括：配置文件、Bus 配置、Feature 列表和 JMX 管理。**

| 配置维度 | 内容 |
|---|---|
| **配置文件** | `cxf.xml` 及用户自定义 XML（见 9.1.1） |
| **Bus 配置** | 对 `Bus` 本身及其上注册组件的定制（见 5.2） |
| **Feature 列表** | 以 Feature 形式批量注入拦截器/能力（见 8.3.3 的 `JMSConfigFeatures`、第 14 章 `@Features`） |
| **JMX 管理** | 通过 JMX 运行时管理与监控 |

##### 9.1.1 CXF 配置概述

###### ① CXF 提供的配置文件（**自动搜索机制**）

> Apache CXF 框架在 **Web Services 启动过程中**，可以在程序的**服务端和客户端自动搜索**开发人员配置的 XML 文件。

| 场景 | 默认查找位置 |
|---|---|
| 一般情况 | CXF 框架**先寻找一个默认的基本配置目录**，正常情况下是 **`/cxf.xml`** 路径 |
| 运行在 **Servlet 容器**中 | 配置文件一般会放置在 Web 应用程序下的 **`/WEB-INF/classes`** 目录中 |

> [!note] 核心考点：CXF 的「约定优于配置」
> 你**什么都不写**，CXF 也会去 classpath 根找 `cxf.xml`；找到了就加载，找不到就用 jar 里 `META-INF/cxf/cxf.xml` 的默认配置（见 5.2.3）。
> 这就是为什么 4.1 的 `Endpoint.publish` 例子**没有任何配置文件也能跑起来**。

###### ② 修改默认位置（两个系统属性）

> 如果开发人员修改默认位置，可以用一个命令行来指定文件的默认属性：

| 指定方式 | 系统属性 | 值 |
|---|---|---|
| **指定文件路径** | **`-Dcxf.config.file=xxx.xml`** | 配置文件路径 |
| **指定 URL** | **`-Dcxf.config.file.url=config_url`** | 配置的 URL |

```bash
# 方式一：指定文件路径
java -Dcxf.config.file=/opt/myapp/my-cxf.xml -jar myapp.jar

# 方式二：指定 URL
java -Dcxf.config.file.url=file:///opt/myapp/my-cxf.xml -jar myapp.jar
# 也可以是 http:// 等任意 URL
```

> [!warning] 两个属性的区别
> - `cxf.config.file` → 按**文件路径**解析；
> - `cxf.config.file.url` → 按 **URL** 解析（支持 `file:`、`http:` 等）。
> 二者**互斥**，同时设置时需注意 CXF 的优先级（通常 URL 形式优先）。运维部署到不同环境时，用 `-D` 覆盖是最省事的方式（**不用改代码、不用改打包**）。

###### ③ CXF 配置文件与 Spring 配置文件的关系

> **Apache CXF 的配置文件和 Spring 的配置文件的 XSD 格式一样。**
> 实际上，**仅仅 `<beans>` 标签是与 Spring 有关的**，故只需创建这个标签，**其中的标签内容可以是其他的标签**。

| 层次 | 说明 |
|---|---|
| `<beans>` 根元素 | **唯一与 Spring 有关的部分**（Spring beans schema） |
| `<beans>` 内部 | 可以是任意 CXF 命名空间的元素（`jaxws:`、`simple:`、`jms:`、`http-conf:` 等） |

> [!note] 核心结论
> CXF 配置文件 = **Spring 的 `<beans>` 外壳 + CXF 的自定义命名空间内容**。
> 这解释了 5.2 的现象：`SpringBusFactory` 把这些文件当成 Spring `ApplicationContext` 来构建 → CXF 的 bean 与你的业务 bean **在同一个容器里**，因此可以互相 `@Autowired` / `ref`。
> 也解释了为什么 CXF **强依赖 Spring**（见 4.1 的「要加 Spring 依赖库」）。

###### ④ 配置文件的完整结构示例（本书前几章片段汇总）

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"          <!-- ① Spring 外壳 -->
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:jaxws="http://cxf.apache.org/jaxws"                     <!-- ② CXF JAX-WS 前端 -->
       xmlns:simple="http://cxf.apache.org/simple"                   <!-- ③ CXF 简化前端 -->
       xmlns:jms="http://cxf.apache.org/transport/jms"               <!-- ④ CXF JMS 传输 -->
       xmlns:http-conf="http://cxf.apache.org/transports/http/configuration"  <!-- ⑤ HTTP Conduit -->
       xsi:schemaLocation="...">

  <!-- ⑥ 导入 CXF 核心/扩展/Servlet 的 bean 定义（见 4.3、5.2） -->
  <import resource="classpath:META-INF/cxf/cxf.xml"/>
  <import resource="classpath:META-INF/cxf/cxf-extension-soap.xml"/>
  <import resource="classpath:META-INF/cxf/cxf-servlet.xml"/>

  <!-- ⑦ 业务端点 -->
  <jaxws:endpoint id="HelloWorld" implementor="demo.cxf.helloworld.HelloWorldImpl" address="/HelloWorld"/>
</beans>
```

**七个组成部分的作用：**

| # | 部分 | 作用 |
|---|---|---|
| ① | `beans` 默认命名空间 | Spring 外壳（唯一 Spring 相关部分） |
| ② | `jaxws:` | JAX-WS 前端端点（`<jaxws:endpoint>` / `<jaxws:client>` / `<jaxws:server>`） |
| ③ | `simple:` | 简化前端（`<simple:server>` / `<simple:client>`） |
| ④ | `jms:` | JMS 传输（`<jms:conduit>` / `<jms:destination>` / `<jms:address>`） |
| ⑤ | `http-conf:` | HTTP Conduit/Destination 策略（超时、代理、TLS） |
| ⑥ | 三个 `import` | 装载 `Bus` 核心与扩展（**CXF 2.x 必需**） |
| ⑦ | 端点定义 | 真正的服务配置 |

##### 9.1.2 三种配置方式对比（**补充整理**，原文未展开）

> [!warning] 以下为补充内容（非第 9 章原文），基于本书前几章（4.x / 7.x / 8.x）已出现的真实写法归纳。

| 配置方式 | 形态 | 优点 | 缺点 | 本书出处 |
|---|---|---|---|---|
| **XML / Spring bean** | `cxf.xml`、`cxf-servlet.xml`、`server-beans.xml` | **不改代码、运维可改、集中管理**；与业务 bean 同容器 | 需懂 CXF 命名空间；写错不报错 | 4.2、4.3、6.4.3、7.5.2、8.3.3 |
| **API 编程** | `JaxWsServerFactoryBean` / `JaxWsProxyFactoryBean` / `ServerFactoryBean` / `ClientProxyFactoryBean` / `SpringBusFactory.createBus()` | **动态、可运行时决定**、类型安全 | 与代码耦合，改配置要重新编译 | 4.1、6.4.2、8.3.3、8.4.2 |
| **系统属性 `-D`** | `-Dcxf.config.file=xxx.xml` | **完全外置**，最灵活 | 只能指定配置文件位置 | 9.1.1 |
| **注解** | `@WebService`、`@SOAPBinding`、`@XmlMimeType`、`@Features` | 与代码同在、直观 | 改契约要改代码 | 6.2.1.2、7.4.2、第 14 章 |

**`cxf.xml` vs `cxf-servlet.xml` 的职责划分：**

| 文件 | 职责 | 是否必须 import |
|---|---|---|
| `META-INF/cxf/cxf.xml` | **CXF 核心**：`Bus`（`CXFBusImpl`）、各管理器、默认扩展 | **是**（几乎所有场景） |
| `META-INF/cxf/cxf-servlet.xml` | **Servlet 传输**：`CXFServlet`、HTTP `DestinationFactory`、`ServletController` | **Servlet 容器部署时必须**；独立 Jetty 时不需要 |
| `META-INF/cxf/cxf-extension-soap.xml` | **SOAP 绑定**扩展 | CXF 2.x 需要；**3.x 已合并/移除**（见 4.3 的 warning） |
| `META-INF/cxf/cxf-extension.xml` | 通用扩展（JMS、JAX-WS 等） | 视功能而定 |
| `META-INF/cxf/cxf-property-editors.xml` | Spring 属性编辑器 | 通常不需要显式 import |

##### 9.1.3 调试与日志（**补充整理**，原文第 9 章未包含）

> [!warning] **原文缺失说明**
> 第 9 章语料**没有**「9.2 调试」与「9.3 日志 / log4j category 配置」的内容（语料在 9.1.1 即结束）。
> 以下内容为 **CXF 通用调试与日志实践整理**，明确标注为补充，不冒充原文。

###### ① 日志拦截器（调试 CXF 的第一手段）

| 拦截器 | 方向 | 作用 |
|---|---|---|
| `LoggingInInterceptor` | 入站 | 打印**收到的**消息（服务端收到请求 / 客户端收到响应） |
| `LoggingOutInterceptor` | 出站 | 打印**发出的**消息（客户端发请求 / 服务端发响应） |

**编程方式（客户端）：**

```java
JaxWsProxyFactoryBean factory = new JaxWsProxyFactoryBean();
factory.setAddress("http://localhost:9000/HelloWorld");
factory.setServiceClass(HelloWorld.class);
HelloWorld client = (HelloWorld) factory.create();

// 拿到 CXF 的 Client，挂日志拦截器
Client cxfClient = ClientProxy.getClient(client);
cxfClient.getInInterceptors().add(new LoggingInInterceptor());    // 打印入站
cxfClient.getOutInterceptors().add(new LoggingOutInterceptor());  // 打印出站
```

**XML 方式（服务端）：**

```xml
<jaxws:endpoint id="helloWorld" implementor="demo.cxf.HelloWorldImpl" address="/HelloWorld">
    <jaxws:inInterceptors>
        <bean class="org.apache.cxf.interceptor.LoggingInInterceptor"/>
    </jaxws:inInterceptors>
    <jaxws:outInterceptors>
        <bean class="org.apache.cxf.interceptor.LoggingOutInterceptor"/>
    </jaxws:outInterceptors>
</jaxws:endpoint>
```

**全局方式（挂到 `Bus` 上，对所有端点生效）：**

```xml
<bean id="cxf" class="org.apache.cxf.bus.spring.SpringBus">
    <property name="inInterceptors">
        <list><bean class="org.apache.cxf.interceptor.LoggingInInterceptor"/></list>
    </property>
    <property name="outInterceptors">
        <list><bean class="org.apache.cxf.interceptor.LoggingOutInterceptor"/></list>
    </property>
</bean>
```

> [!tip] 日志拦截器常用构造参数
> `new LoggingInInterceptor(int limit)` —— **限制打印的字节数**（超过只打印前 N 字节）。
> 生产环境建议设限（如 64KB），否则大附件会把日志撑爆。

###### ② log4j category 配置（CXF 的日志分类）

CXF 使用 **JULI / java.util.logging**（CXF 2.x 默认），可通过 `logging.properties` 或 log4j 桥接控制。**关键 logger 分类：**

| logger（category） | 内容 | 建议级别（调试时） |
|---|---|---|
| `org.apache.cxf.interceptor.LoggingInInterceptor` | 入站原始报文 | `INFO` / `DEBUG` |
| `org.apache.cxf.interceptor.LoggingOutInterceptor` | 出站原始报文 | `INFO` / `DEBUG` |
| `org.apache.cxf.services.*` | 服务级日志（含 **fault 堆栈**） | `INFO` |
| `org.apache.cxf.transport.http.HTTPConduit` | HTTP 传输细节（连接、头） | `DEBUG` |
| `org.apache.cxf.phase.PhaseInterceptorChain` | **拦截器链执行顺序**（查拦截器不生效时极有用） | `DEBUG` |
| `org.apache.cxf.wsdl.service.factory.ReflectionServiceFactoryBean` | WSDL 生成过程（查「方法没生成」） | `DEBUG` |
| `org.apache.cxf.transport.jms.*` | JMS 传输细节 | `DEBUG` |
| `org.apache.cxf.ws.security.wss4j.*` | **WS-Security** 处理过程 | `DEBUG` |

**log4j.properties 示例：**

```properties
# 控制台输出
log4j.rootLogger=INFO, stdout

# CXF 报文日志（调 SOAP 报文时打开）
log4j.logger.org.apache.cxf.interceptor.LoggingInInterceptor=INFO
log4j.logger.org.apache.cxf.interceptor.LoggingOutInterceptor=INFO

# 拦截器链顺序（查拦截器没执行时打开）
log4j.logger.org.apache.cxf.phase.PhaseInterceptorChain=DEBUG

# HTTP 传输细节
log4j.logger.org.apache.cxf.transport.http.HTTPConduit=DEBUG

# 服务级（含异常堆栈）
log4j.logger.org.apache.cxf.services=INFO
```

> [!warning] CXF 2.x 的日志门面
> CXF 2.x 默认用 **`java.util.logging`（JUL）**，需要通过 `META-INF/cxf/org.apache.cxf.Logger` 文件或系统属性切换为 **log4j / slf4j**。
> 常见做法：在 classpath 放 `META-INF/cxf/org.apache.cxf.Logger`，内容为 `org.apache.cxf.common.logging.Log4jLogger`，即可用 log4j 接管。
> **CXF 3.x 起改用 SLF4J**，不再需要这个文件。

###### ③ 常见问题的调试路径（速查）

| 症状 | 排查手段 |
|---|---|
| 方法没出现在 WSDL | 查 `@WebMethod` 是否「部分标注」（见 6.2.1.2 ③）；开 `ReflectionServiceFactoryBean` DEBUG |
| 参数名是 `arg0` | 加 `@WebParam(name=...)`（见 4.1） |
| 拦截器没执行 | 开 `PhaseInterceptorChain` DEBUG，看链里有没有它、Phase 对不对 |
| 超时不生效 | 检查 `<http-conf:conduit>` 的 `name` 格式（`{ns}Port.http-conduit`），见 8.2.2 warning |
| MTOM 附件为空 | **客户端是否也启用了 MTOM**（见 7.4.2 warning） |
| JMS 收不到响应 | 查 `useMessageIDAsCorrelationID` 两端是否一致（见 8.3.2 ⑦） |
| 报「无法连接 WSDL」 | `Service.create(wsdl, qname)` 时**服务端必须已启动**（见 6.5.1.1 注释） |

#### 第 9 章 小结与高频考点

> [!note] 必背（原文确有的部分）
> 1. **CXF 配置管理 4 部分**：配置文件、Bus 配置、Feature 列表、JMX 管理
> 2. **默认配置文件位置**：`/cxf.xml`；Servlet 容器中在 **`/WEB-INF/classes`**
> 3. **两个覆盖属性**：`-Dcxf.config.file=xxx.xml`（路径）、`-Dcxf.config.file.url=config_url`（URL）
> 4. **CXF 配置文件 = Spring 的 `<beans>` 外壳 + 任意 CXF 命名空间内容**（仅 `<beans>` 与 Spring 有关）

> [!warning] 本章语料缺失清单（如实标注，勿以为已学）
> - 9.1.2 及之后的 **Bus 配置**细节
> - **Feature 列表**的系统讲解（仅 8.3.3 出现过 `JMSConfigFeatures`、第 14 章讲 `@Features`）
> - **JMX 管理**
> - **9.2 调试**、**9.3 日志 / log4j category 配置** 全部内容
## 第八部分 CXF 实现 REST 服务（第 11 章）

> [!abstract] 第 11 章主线
> 第 11 章讲 **CXF 怎么做 RESTful Web Services**。原文给出两条路线：
> - **11.3**：**JAX-WS 的 `Provider`/`Dispatch` 实现 REST**——绕过 SOAP 栈，直接处理 POX（Raw XML）/JSON，靠 `MessageContext` 拿 HTTP method 做分发；
> - **11.4**：**CXF 的 **JAX-RS** 实现 REST**——用 `@Path` 资源类 + `JAXRSServerFactoryBean` 发布，客户端用 `HttpClient` 请求。
>
> **核心结论**：11.3 是「**用 SOAP 栈的机制做 REST**」（手工解析、手工分发），11.4 是「**用标准 JAX-RS 做 REST**」（注解声明、框架路由）。**新项目一律选 11.4**。

> [!warning] 源文件缺失
> 第 11 章语料**只有 11.3 与 11.4 两节**。**11.1、11.2 缺失**（推测为 REST 概念与 JAX-RS 规范介绍），如实标注，不编造。

### 第 11 章 CXF 实现 REST 服务

#### 11.3 JAX-WS Provider 和 Dispatch 实现 RESTful WebServices

##### 11.3.1 基本原理（**4 个关键改动**）

> 在 JAX-WS 中，我们可以**跳过 SOAP 栈的处理**，直接调用 Service Endpoint，这样我们就可以传输 **POX（Raw XML）或者 JSON** 给 Service Endpoint 处理，并可以通过 **`MessageContext` 拿到 HTTP method**，从而进行判断，调用不同的逻辑。

| # | 改动 | 具体做法 |
|---|---|---|
| 1 | **换注解** | 将 Endpoint 的 **`@WebService` 替换成 `@WebServiceProvider`** |
| 2 | **实现接口** | **需要实现 `Provider<Source>` 接口** |
| 3 | **换绑定** | 将 **`BindingType` 改为 `value = HTTPBinding.HTTP_BINDING`**，表明**直接处理的是 HTTP，而不是 SOAP** |
| 4 | **手工分发** | 从 `MessageContext` 取 `PATH_INFO` / `QUERY_STRING` / `HTTP_REQUEST_METHOD`，自己 if-else 路由 |

> [!note] 核心考点：`HTTPBinding.HTTP_BINDING`
> | 绑定 | 常量 | 处理结果 |
> |---|---|---|
> | SOAP 绑定 | `SOAPBinding.SOAP11HTTP_BINDING` / `SOAP12HTTP_BINDING` | 走 SOAP 栈（Envelope 解析） |
> | **HTTP 绑定** | **`HTTPBinding.HTTP_BINDING`** | **跳过 SOAP 栈**，直接处理 HTTP 载荷（POX/JSON） |
>
> 这正是 6.2.1.2 ② `@SOAPBinding` 的对立面：**不要 SOAP 信封了**。

> [!warning] 这种方式的本质
> 它**没有** JAX-RS 的路由能力——`@Path`、`@GET`、`@PathParam` 都不可用，**必须自己解析 path 和 query**。
> 所以 11.3 是「**能跑 REST，但很原始**」。它的价值在于：**在只有 JAX-WS 栈的环境下也能提供 REST 端点**。

##### 11.3.2 服务端：`RestSourcePayloadProvider`

```java
@WebServiceProvider()                              // ① 不是 @WebService
@ServiceMode(value = Service.Mode.PAYLOAD)         // ② PAYLOAD 模式：只处理载荷，不管信封
public class RestSourcePayloadProvider implements Provider<DOMSource> {

    @Resource
    protected WebServiceContext wsContext;         // ③ 注入上下文，用来拿 HTTP 信息

    public RestSourcePayloadProvider() {
    }

    public DOMSource invoke(DOMSource request) {
        MessageContext mc = wsContext.getMessageContext();
        String path       = (String) mc.get(Message.PATH_INFO);           // 路径
        String query      = (String) mc.get(Message.QUERY_STRING);        // 查询串
        String httpMethod = (String) mc.get(Message.HTTP_REQUEST_METHOD); // HTTP 方法

        System.out.println("--path--- " + path);
        System.out.println("--query--- " + query);
        System.out.println("--httpMethod--- " + httpMethod);

        if (httpMethod.equalsIgnoreCase("POST")) {
            // TBD: parse query info from DOMSource
            System.out.println("---Invoking updateCustomer---");
            return updateCustomer(request);
        } else if (httpMethod.equalsIgnoreCase("GET")) {
            if (path.equals("/customerservice/customer") && query == null) {
                System.out.println("---Invoking getAllCustomers---");
                return getAllCustomers();
            } else if (path.equals("/customerservice/customer") && query != null) {
                System.out.println("---Invoking getCustomer---");
                return getCustomer(query);
            }
        }

        return null;
    }

    private DOMSource getAllCustomers() {
        return createDOMSource("CustomerAllResp.xml");
    }

    private DOMSource getCustomer(String customerID) {
        return createDOMSource("CustomerJohnResp.xml");
    }

    private DOMSource updateCustomer(DOMSource request) {
        // TBD: returned update customer info
        return createDOMSource("CustomerJohnResp.xml");
    }

    private DOMSource createDOMSource(String fileName) {
        DocumentBuilderFactory factory;
        DocumentBuilder builder;
        Document document = null;
        DOMSource response = null;

        try {
            factory = DocumentBuilderFactory.newInstance();
            //factory.setValidating(true);
            builder = factory.newDocumentBuilder();
            InputStream greetMeResponse = getClass().getResourceAsStream(fileName);

            document = builder.parse(greetMeResponse);
            response = new DOMSource(document);
        } catch (Exception e) {
            e.printStackTrace();
        }
        return response;
    }
}
```

**代码要点逐条解析：**

| 标记 | 要点 | 说明 |
|---|---|---|
| ① | `@WebServiceProvider` | **Provider 端点的注解**（不是 `@WebService`）。`Provider` 是「直接处理消息」的服务端点（呼应 6.5.1） |
| ② | `@ServiceMode(Service.Mode.PAYLOAD)` | **只处理载荷**。因为 HTTP 绑定下没有 SOAP 信封，`MESSAGE`/`PAYLOAD` 差别不大，但显式声明 PAYLOAD 是惯例 |
| ③ | `@Resource WebServiceContext` | 通过 **JNDI 注入**拿到 `WebServiceContext`，进而取 `MessageContext` |
| ④ | `Message.PATH_INFO` | 请求路径（如 `/customerservice/customer`） |
| ⑤ | `Message.QUERY_STRING` | 查询串（如 `id=1234`）；**`GET` 且 query 为 null → 查全部，不为 null → 查单个** |
| ⑥ | `Message.HTTP_REQUEST_METHOD` | HTTP 动词（`GET` / `POST`） |
| ⑦ | `createDOMSource(fileName)` | 本例是**从 classpath 读静态 XML 文件**返回——仅演示，真实业务应查库 |

> [!note] 核心考点：这三条 `MessageContext` key 是 REST 分发的全部依据

| `MessageContext` key | 含义 | 本例用法 |
|---|---|---|
| `Message.PATH_INFO` | 请求路径 | 判断是不是 `/customerservice/customer` |
| `Message.QUERY_STRING` | 查询串 | `null` → 查全部；非 null → 按 id 查 |
| `Message.HTTP_REQUEST_METHOD` | HTTP 方法 | `POST` → 更新；`GET` → 查询 |

> [!warning] 手写 REST 路由的脆弱性
> 这段代码对 path 用的是 **`equals` 精确匹配**，一旦路径多一个斜杠、大小写不同、带了 contextPath，就会走到 `return null`。
> 这正是 JAX-RS（11.4）用 `@Path` + 模板（`/customer/{id}/info`）要解决的问题——**框架帮你做模式匹配与参数绑定**。

##### 11.3.3 启动类

```java
public class Server {

    protected Server() throws Exception {
        System.out.println("Starting Server");
        // 关键：用 HTTPBinding.HTTP_BINDING 创建端点（而不是 SOAP 绑定）
        Endpoint e = Endpoint.create(HTTPBinding.HTTP_BINDING, new RestSourcePayloadProvider());
        String address = "http://localhost:9000/customerservice/customer";
        e.publish(address);
    }

    public static void main(String args[]) throws Exception {
        new Server();
        System.out.println("Server ready...");

        Thread.sleep(5 * 60 * 1000);
        System.out.println("Server exiting");
        System.exit(0);
    }
}
```

> [!note] 与 4.1 的对比
> | 项 | 4.1（SOAP） | 11.3（REST） |
> |---|---|---|
> | 创建方式 | `Endpoint.publish(address, impl)` | **`Endpoint.create(HTTPBinding.HTTP_BINDING, provider)`** + `publish` |
> | 第一个参数 | 实现类实例 | **绑定类型 + Provider 实例** |
> | 地址 | `http://localhost:9000/HelloWorld` | `http://localhost:9000/customerservice/customer`（**带 REST 风格路径**） |

##### 11.3.4 客户端（三种调用方式）

```java
public final class Client {

    private Client() {
    }

    public static void main(String args[]) throws Exception {
        QName serviceName = new QName("http://apache.org/hello_world_xml_http/wrapped", "cutomerservice");
        QName portName    = new QName("http://apache.org/hello_world_xml_http/wrapped", "RestProviderPort");
        String endpointAddress = "http://localhost:9000/customerservice/customer";

        // ① HTTP GET 请求：查询所有客户信息
        URL url = new URL(endpointAddress);
        System.out.println("Invoking server through HTTP GET to query all customer info");
        InputStream in = url.openStream();
        StreamSource source = new StreamSource(in);
        printSource(source);

        // ② HTTP GET 请求：按 id 查询单个客户
        url = new URL(endpointAddress + "?id=1234");
        System.out.println("Invoking server through HTTP GET to query customer info");
        in = url.openStream();
        source = new StreamSource(in);
        printSource(source);

        // ③ HTTP POST 请求：用 JAX-WS Dispatch 更新客户信息
        URI endpointURI = new URI(endpointAddress.toString());
        String path = null;
        if (endpointURI != null) {
            path = endpointURI.getPath();
        }

        Service service = Service.create(serviceName);
        service.addPort(portName, HTTPBinding.HTTP_BINDING, endpointAddress);
        Dispatch<DOMSource> dispatcher =
            service.createDispatch(portName, DOMSource.class, Service.Mode.PAYLOAD);
        Map<String, Object> requestContext = dispatcher.getRequestContext();

        Client client = new Client();
        InputStream is = client.getClass().getResourceAsStream("CustomerJohnReq.xml");
        Document doc = XMLUtils.parse(is);
        DOMSource reqMsg = new DOMSource(doc);

        requestContext.put(MessageContext.HTTP_REQUEST_METHOD, "POST");
        System.out.println("Invoking through HTTP POST to update customer using JAX-WS Dispatch");
        DOMSource result = dispatcher.invoke(reqMsg);
        printSource(result);

        System.out.println("Client Invoking is succeeded!");
        System.exit(0);
    }

    private static void printSource(Source source) {
        try {
            ByteArrayOutputStream bos = new ByteArrayOutputStream();
            StreamResult sr = new StreamResult(bos);
            Transformer trans = TransformerFactory.newInstance().newTransformer();
            Properties oprops = new Properties();
            oprops.put(OutputKeys.OMIT_XML_DECLARATION, "yes");   // 省略 <?xml ...?> 声明
            trans.setOutputProperties(oprops);
            trans.transform(source, sr);
            System.out.println("**** Response ******");
            System.out.println(bos.toString());
            bos.close();
            System.out.println();
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

**三种客户端调用方式对比：**

| # | 方式 | 代码 | 适用 |
|---|---|---|---|
| ① | **纯 `URL.openStream()`** | `new URL(addr).openStream()` → `StreamSource` | **GET 查询**，最简单，不涉及任何 WebService API |
| ② | **带 query 的 GET** | `new URL(addr + "?id=1234").openStream()` | 按参数查询 |
| ③ | **JAX-WS `Dispatch` + POST** | `Service.create` → `addPort(HTTPBinding.HTTP_BINDING)` → `createDispatch` → `requestContext.put(MessageContext.HTTP_REQUEST_METHOD, "POST")` → `invoke` | **需要发请求体（POST/PUT）** |

> [!note] 关键技巧：用 `Dispatch` 做 POST
> `Dispatch` 默认是 POST（带请求体），但**必须显式设置 HTTP 方法**时：
> ```java
> requestContext.put(MessageContext.HTTP_REQUEST_METHOD, "POST");
> ```
> 若要做 PUT/DELETE，同理改成 `"PUT"` / `"DELETE"`。这是 JAX-WS `Dispatch` 层面**唯一能控制 HTTP 动词**的手段。

> [!warning] 原文笔误
> `QName(..., "cutomerservice")` 拼写为 **`cutomerservice`**（缺 `s`，应为 **`customerservice`**）。
> 由于这里 `Service.create(serviceName)` 只用了 `QName` 做标识、且服务端是 `Provider`（不校验 service 名），**运行不受影响**，但与语义不符。如实标注。

> [!note] `printSource` 的调试技巧
> 用 `Transformer` + `StreamResult(ByteArrayOutputStream)` 把 `Source` 转成字符串打印，并设置 **`OutputKeys.OMIT_XML_DECLARATION = "yes"`** 省略 XML 声明。
> 这是**打印 XML 响应的标准写法**，与 6.5.1.1 的 `SOAPMessage.writeTo(System.out)` 属同一类调试手法。

##### 11.3.5 11.3 路线小结

> [!question] 自测
> 1. 用 JAX-WS 做 REST，注解要怎么换？绑定要怎么换？
> 2. 服务端怎么知道客户端用的是 GET 还是 POST？
> 3. 客户端想发 POST 请求体，必须用什么 API？
>
> **答**：① `@WebService` → **`@WebServiceProvider`** + 实现 `Provider<Source>`；绑定改为 **`HTTPBinding.HTTP_BINDING`**；② 从 `WebServiceContext.getMessageContext()` 取 **`Message.HTTP_REQUEST_METHOD`**；③ 用 **JAX-WS `Dispatch`**，并在 `requestContext` 里 `put(MessageContext.HTTP_REQUEST_METHOD, "POST")`。

#### 11.4 CXF 实现 RESTful WebServices（JAX-RS）

> [!abstract] 11.4 主线
> 客户端使用 **`HttpClient`** 请求。服务端用**标准 **JAX-RS** 注解**（`@Path` / `@GET` / `@PathParam` / `@QueryParam` / `@Produces`）声明资源，用 **`JAXRSServerFactoryBean`** 发布。

##### 11.4.1 服务端四件套

###### ① 实体 Bean（`Customer`）

```java
@XmlRootElement(name="Customer")        // ① JAXB 根元素注解：决定序列化成 <Customer>
public class Customer {
    private String id;
    private String name;
    private Date birthday;

    public String getId() { return id; }
    public void setId(String id) { this.id = id; }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public Date getBirthday() { return birthday; }
    public void setBirthday(Date birthday) { this.birthday = birthday; }

    @Override
    public String toString() {
        return org.apache.commons.lang.builder.ToStringBuilder.reflectionToString(this);
    }
}
```

> [!note] 核心考点：`@XmlRootElement`
> - 位置：**JAXB 注解**（`javax.xml.bind.annotation`），不是 JAX-RS 注解；
> - 作用：声明该类可以作为 **XML 根元素**序列化，`name="Customer"` 指定元素名；
> - **为什么必须有**：REST 的响应体要序列化成 XML/JSON，底层仍走 **JAXB**（呼应 6.4.1「简化前端默认使用 JAXB 数据绑定」）。
> - **没有这个注解** → 报 `no @XmlRootElement` / 序列化失败。

###### ② RESTful Web Service 接口类（**资源接口**）

```java
@Path(value = "/customer")          // ① 资源根路径
@Produces("*/*")                    // ② 可产生的媒体类型
//@Produces("application/xml")
//@Produces("application/json")
public interface CustomerService {

    @GET                                                        // ③ HTTP GET
    @Path(value = "/{id}/info")                                 // ④ 子路径 + 路径模板变量
    Customer findCustomerById(@PathParam("id")String id);       // ⑤ 路径参数绑定

    @GET                                                        // HTTP GET
    @Path(value = "/search")                                    // 子路径
    Customer findCustomerByName(@QueryParam("name")String name);// ⑥ 查询参数绑定
}
```

**JAX-RS 注解逐条解析：**

| 注解 | 位置 | 含义 |
|---|---|---|
| `@Path("/customer")` | **类/接口** | 资源的**基路径** |
| `@Path("/{id}/info")` | **方法** | 子路径，**`{id}` 是路径模板变量** |
| `@Produces("*/*")` | 类或方法 | 该资源**可返回的媒体类型**（`*/*` = 任意） |
| `@GET` | 方法 | HTTP 方法为 GET（对应还有 `@POST` / `@PUT` / `@DELETE`） |
| `@PathParam("id")` | 参数 | 从**路径模板** `{id}` 取值 |
| `@QueryParam("name")` | 参数 | 从 **query string**（`?name=abc`）取值 |

**两个方法的 URL 映射（**必背**）：**

| 方法 | HTTP | 完整 URL（地址 `http://localhost:9000/ws/jaxrs`） |
|---|---|---|
| `findCustomerById("1")` | GET | **`http://localhost:9000/ws/jaxrs/customer/1/info`** |
| `findCustomerByName("abc")` | GET | **`http://localhost:9000/ws/jaxrs/customer/search?name=abc`** |

URL 拼装规则：`setAddress(...)` + `@Path`(类) + `@Path`(方法)，路径模板变量被实参替换。

> [!warning] `@Produces("*/*")` 的隐患（易错）
> | 写法 | 后果 |
> |---|---|
> | `@Produces("*/*")` | **接收什么都返回什么**（内容协商完全交给客户端 `Accept` 头） |
> | `@Produces("application/xml")` | **强制返回 XML** |
> | `@Produces("application/json")` | **强制返回 JSON** |
>
> 生产上建议**显式声明**（如 `{"application/xml","application/json"}`），否则客户端 `Accept` 头一变，返回格式就变，**容易出兼容性问题**。原文把三种写法都列出来（两行注释），正是说明这一点。

> [!note] JAX-RS 常用注解速查（**补充**，原文只出现了其中 6 个）

| 注解 | 作用 | 示例 |
|---|---|---|
| `@Path` | 资源路径（类/方法） | `@Path("/customer/{id}")` |
| `@GET` / `@POST` / `@PUT` / `@DELETE` / `@HEAD` / `@OPTIONS` | HTTP 方法 | `@GET` |
| `@PathParam` | 路径模板参数 | `@PathParam("id") String id` |
| `@QueryParam` | 查询串参数 | `@QueryParam("name") String name` |
| `@FormParam` | 表单参数 | `@FormParam("user")` |
| `@HeaderParam` | HTTP 头参数 | `@HeaderParam("Authorization")` |
| `@CookieParam` | Cookie 参数 | `@CookieParam("JSESSIONID")` |
| `@MatrixParam` | 矩阵参数 | `@MatrixParam("v")` |
| `@Produces` | 响应媒体类型 | `@Produces("application/json")` |
| `@Consumes` | 可接受的请求媒体类型 | `@Consumes("application/xml")` |
| `@Context` | 注入上下文（`UriInfo`、`HttpHeaders`、`Request`） | `@Context UriInfo uriInfo` |
| `@DefaultValue` | 参数默认值 | `@DefaultValue("1") @QueryParam("page") int page` |

###### ③ 实现类（**注意：实现类是纯 POJO，没有 JAX-RS 注解**）

```java
public class CustomerServiceImpl implements CustomerService {

    public Customer findCustomerById(String id) {
        Customer customer = new Customer();
        customer.setId(id);
        customer.setName(id);
        customer.setBirthday(Calendar.getInstance().getTime());
        return customer;
    }

    public Customer findCustomerByName(String name) {
        Customer customer = new Customer();
        customer.setId(name);
        customer.setName(name);
        customer.setBirthday(Calendar.getInstance().getTime());
        return customer;
    }
}
```

> [!warning] 易错点：注解在**接口**上，但注册的是**实现类**
> `factoryBean.setResourceClasses(CustomerServiceImpl.class)` 注册的是**实现类**，而 `@Path` / `@GET` 注解写在**接口 `CustomerService`** 上。
> CXF 的 JAX-RS 实现会**沿类层次向上查找注解**（接口上的 JAX-RS 注解同样生效），所以这样是可行的。
> 但要注意：**若实现类上也写了 `@Path`，会与接口上的合并/冲突**——一般建议**只在接口或只在实现类上写一处**。

###### ④ Server 端代码（`JAXRSServerFactoryBean`）

```java
public class MyServer {
    public static void main(String[] args) throws Exception {
        JAXRSServerFactoryBean factoryBean = new JAXRSServerFactoryBean();
        factoryBean.getInInterceptors().add(new LoggingInInterceptor());    // 入站日志
        factoryBean.getOutInterceptors().add(new LoggingOutInterceptor());  // 出站日志
        factoryBean.setResourceClasses(CustomerServiceImpl.class);          // 资源类
        factoryBean.setAddress("http://localhost:9000/ws/jaxrs");           // 服务地址
        factoryBean.create();                                               // 启动
    }
}
```

**`JAXRSServerFactoryBean` 关键 API：**

| 方法 | 作用 |
|---|---|
| `setResourceClasses(Class...)` | 注册**资源类**（可多个） |
| `setAddress(String)` | 服务**基地址** |
| `getInInterceptors()` / `getOutInterceptors()` | 挂**拦截器**（见下） |
| `setProviders(List<?>)` | 注册 **provider**（`MessageBodyReader`/`Writer`、异常映射器等） |
| `create()` | 创建并启动 `Server` |

> [!note] 核心考点：`JAXRSServerFactoryBean` 也能挂 CXF 拦截器
> 这是 **CXF 架构统一性的体现**：JAX-RS 前端虽与 JAX-WS 前端不同，但它们都继承自 5.4 的 `AbstractEndpointFactory`（实现 `InterceptorProvider`），所以 **`LoggingInInterceptor` / `LoggingOutInterceptor` / `WSS4JInInterceptor` 等通用拦截器完全通用**。
> **这就是 CXF「一套拦截器、两种前端」的价值。**

##### 11.4.2 客户端：使用 `HttpClient` 请求

```java
public class MyClient {

    public static void main(String[] args) throws Exception {
        go("http://localhost:9000/ws/jaxrs/customer/1/info");
        go("http://localhost:9000/ws/jaxrs/customer/search?name=abc");
    }

    private static void go(String url) throws Exception {
        HttpClient client = new HttpClient();
        GetMethod method = new GetMethod(url);
        int statusCode = client.executeMethod(method);
        if (statusCode != HttpStatus.SC_OK) {
            System.err.println("Method failed: " + method.getStatusLine());
        }
        byte[] responseBody = method.getResponseBody();
        System.out.println(new String(responseBody));
    }
}
```

> [!note] 核心结论：REST 客户端**不需要 CXF**
> 这里用的是 **Apache Commons HttpClient**（`HttpClient` + `GetMethod` + `HttpStatus.SC_OK`），**完全不依赖 CXF/JAX-RS**。
> 这正是 REST 相对 SOAP 的巨大优势：**只要会发 HTTP 就能调用**，任何语言、任何框架都行。
> 对照 4.1 的 SOAP 客户端（需要 `QName`、`Service.create`、`addPort`、`getPort`）——**门槛天差地别**。

> [!warning] Commons HttpClient 版本
> `org.apache.commons.httpclient.HttpClient`（3.x）已**停止维护**，现代项目应使用 **Apache HttpComponents 4.x/5.x**（`org.apache.http.client`）或 Java 11+ 的 `java.net.http.HttpClient`。原文示例为成书时写法，如实保留。

##### 11.4.3 JAX-RS 客户端与 Provider（**补充整理**，原文未涉及）

> [!warning] 原文范围说明
> 第 11 章语料**未出现** `JAXRSClientFactory`、provider 注册、异常处理（`ExceptionMapper`）的内容。
> 以下为 **CXF JAX-RS 通用实践补充**，明确标注，与上文 11.4（原文）区分。

###### ① CXF 的 JAX-RS 客户端代理：`JAXRSClientFactory`

```java
// 基于资源类创建客户端代理（复用接口上的 @Path 等注解）
CustomerService proxy = JAXRSClientFactory.create(
        "http://localhost:9000/ws/jaxrs", CustomerService.class);

Customer c1 = proxy.findCustomerById("1");       // → GET /customer/1/info
Customer c2 = proxy.findCustomerByName("abc");   // → GET /customer/search?name=abc
```

**与 `HttpClient` 方式的对比：**

| 维度 | `JAXRSClientFactory`（代理） | `HttpClient`（裸 HTTP） |
|---|---|---|
| 依赖 | **需要 CXF + JAX-RS API** | **零依赖** |
| 类型安全 | ✅ 返回 `Customer` 对象（自动反序列化） | ❌ 只拿到 `byte[]`/`String`，自己解析 |
| URL 拼接 | **框架根据 `@Path` 注解自动拼** | 手工拼字符串（易错） |
| 能挂拦截器 | ✅（可加日志、安全） | ❌ |
| 适用 | **Java 客户端、需要强类型** | 跨语言、脚本、curl、测试 |

> [!note] 一句话选型
> **Java 客户端 → `JAXRSClientFactory`**（类型安全、可复用接口注解）；**非 Java / 快速测试 → 裸 HTTP**。

###### ② Provider 注册（三种方式）

JAX-RS 的 **provider** 负责：消息体读写（`MessageBodyReader` / `MessageBodyWriter`）、异常映射（`ExceptionMapper`）、上下文注入等。

**方式一：编程方式**

```java
JAXRSServerFactoryBean sf = new JAXRSServerFactoryBean();
sf.setResourceClasses(CustomerServiceImpl.class);
sf.setAddress("http://localhost:9000/ws/jaxrs");
// 注册 provider：JSON provider + 自定义异常映射器
sf.setProviders(Arrays.asList(
    new JacksonJsonProvider(),          // JSON 序列化 provider
    new MyExceptionMapper()             // 异常处理 provider
));
sf.create();
```

**方式二：XML 方式**

```xml
<jaxrs:server id="restContainer" address="/ws/jaxrs">
    <jaxrs:serviceBeans>
        <bean class="demo.cxf.CustomerServiceImpl"/>
    </jaxrs:serviceBeans>
    <jaxrs:providers>
        <bean class="com.fasterxml.jackson.jaxrs.json.JacksonJsonProvider"/>
        <bean class="demo.cxf.MyExceptionMapper"/>
    </jaxrs:providers>
</jaxrs:server>
```

**方式三：自动发现**（JAX-RS 的 `@Provider` 注解 + classpath 扫描）

```java
@Provider
@Produces("application/json")
public class MyExceptionMapper implements ExceptionMapper<MyException> {
    @Override
    public Response toResponse(MyException ex) {
        return Response.status(Response.Status.BAD_REQUEST)   // 400
                       .entity(new ErrorInfo(ex.getMessage()))
                       .type("application/json")
                       .build();
    }
}
```

###### ③ JSON Provider 对比（**重要**）

| Provider | 依赖 | 特点 |
|---|---|---|
| **Jackson**（`JacksonJsonProvider`） | `jackson-jaxrs-json-provider` | **事实标准**；性能好、注解丰富（`@JsonProperty` 等）、CXF 3.x 推荐 |
| **Jettison** | `cxf-rt-rs-extension-providers` | **JSON-in-XML 约定**（badgerfish / mapped）；**CXF 2.x 默认**；会产生奇怪的字段名（如 `$`） |
| **MOXy**（EclipseLink） | `eclipselink` | 基于 JAXB 注解的 JSON 绑定，`@XmlElement` 直接生效 |
| **Gson** | 需自行实现 `MessageBodyReader/Writer` | 不与 JAXB 注解联动，需额外适配 |

> [!warning] CXF 2.x → 3.x 的 JSON provider 变化
> CXF **2.x 默认用 Jettison**（JSON 是 XML 的映射产物，字段名可能带 `$`、数组处理怪异）；
> CXF **3.x 起推荐 Jackson**（原生 JSON 模型）。
> **若升级后返回 JSON 格式变了，八成是这个原因**——换成 `JacksonJsonProvider` 即可。

###### ④ 异常处理：`ExceptionMapper`

| 方式 | 说明 |
|---|---|
| 直接抛 `WebApplicationException` | `throw new WebApplicationException(Response.Status.NOT_FOUND)`（404） |
| 抛自定义异常 + `ExceptionMapper` | **推荐**：把异常映射成统一的错误响应体（见上方 `@Provider` 示例） |
| CXF 默认处理 | 未映射的异常返回 **500 Internal Server Error** |

> [!note] 最佳实践
> 用 `ExceptionMapper` **统一错误格式**（如 `{code, message, timestamp}`），避免把 Java 堆栈直接暴露给客户端（**信息泄露**）。

##### 11.4.4 11.3 vs 11.4 路线对比（**本章结论**）

| 维度 | 11.3（JAX-WS Provider/Dispatch） | 11.4（JAX-RS） |
|---|---|---|
| 规范 | JAX-WS（`@WebServiceProvider` + `Provider<Source>`） | **JAX-RS**（`@Path` + `@GET`） |
| 绑定 | `HTTPBinding.HTTP_BINDING` | HTTP（无 SOAP 概念） |
| 路由 | **手工**：读 `MessageContext` 的 `PATH_INFO`/`QUERY_STRING`/`HTTP_REQUEST_METHOD` 后 if-else | **声明式**：`@Path` 模板 + `@PathParam`/`@QueryParam` |
| 参数绑定 | 手工解析 DOM/字符串 | **框架自动绑定**（含类型转换） |
| 序列化 | 自己 `createDOMSource` 拼 XML | **`MessageBodyWriter` 自动**（JAXB/Jackson） |
| HTTP 方法支持 | 靠 `requestContext.put(MessageContext.HTTP_REQUEST_METHOD, ...)` | **`@GET`/`@POST`/`@PUT`/`@DELETE` 注解** |
| 数据格式 | POX / JSON（都要手工处理） | **`@Produces` / `@Consumes` 声明**，provider 自动 |
| 拦截器 | CXF 拦截器可用 | **CXF 拦截器可用**（`JAXRSServerFactoryBean.getInInterceptors()`） |
| 适用场景 | **只有 JAX-WS 栈**、需要极细粒度控制报文 | **新项目首选** |

> [!note] 共同点（不要忽略）
> 两条路线**都能挂 CXF 的 `LoggingInInterceptor` / `LoggingOutInterceptor`**——因为 CXF 的拦截器层在**前端之下**，对 SOAP 和 REST 一视同仁。

#### 第 11 章 小结与高频考点

> [!note] 必背清单
> 1. **11.3 四改动**：`@WebService` → **`@WebServiceProvider`**；实现 **`Provider<Source>`**；`@ServiceMode(PAYLOAD)`；绑定改 **`HTTPBinding.HTTP_BINDING`**
> 2. **三个 `MessageContext` key**：`Message.PATH_INFO`、`Message.QUERY_STRING`、`Message.HTTP_REQUEST_METHOD`
> 3. **11.3 客户端三种方式**：裸 `URL.openStream()`（GET）、带 query 的 GET、`Dispatch` + `requestContext.put(MessageContext.HTTP_REQUEST_METHOD, "POST")`
> 4. **JAX-RS 注解**：`@Path`（类+方法）、`@GET`/`@POST`/`@PUT`/`@DELETE`、`@PathParam`、`@QueryParam`、`@Produces`、`@Consumes`
> 5. **实体 Bean 必须有 `@XmlRootElement`**（JAXB 注解，决定 XML 根元素名）
> 6. **URL 拼装**：`setAddress` + 类 `@Path` + 方法 `@Path`，如 `http://localhost:9000/ws/jaxrs` + `/customer` + `/{id}/info` → `/ws/jaxrs/customer/1/info`
> 7. **`JAXRSServerFactoryBean`**：`setResourceClasses` / `setAddress` / `setProviders` / `create`；**可挂 CXF 通用拦截器**
> 8. **`JAXRSClientFactory.create(address, iface)`** 做类型安全客户端；**裸 `HttpClient` 做零依赖客户端**
> 9. **JSON provider**：CXF 2.x 默认 **Jettison**，3.x 推荐 **Jackson**
> 10. **`@Produces("*/*")` 的隐患**：响应格式随客户端 `Accept` 变化，生产应显式声明
## 第九部分 CXF 对动态语言的支持（第 12 章）

> [!abstract] 第 12 章主线
> 第 12 章讲「**用脚本语言（如 JavaScript）写 Web Service 的服务端实现**」。
> 核心机制：**CXF 把脚本文件包装成一个 JAX-WS 的 `Provider<DOMSource>` 端点**——脚本负责「**接收一个 DOM 文档、返回另一个 DOM 文档**」，CXF 负责其余全部（传输、绑定、WSDL）。
> 完成一个脚本服务需要 **3 步**：**① 定义 JAX-WS 样式的元数据 → ② 编写业务逻辑（实现 `invoke` 函数）→ ③ 用 `ServerApp` 部署发布**。

> [!warning] 源文件范围
> 第 12 章语料**只有 12.1（对 JavaScript 的支持）与 12.1.3（部署 Script 服务）**。
> **12.2 及之后的内容缺失**（推测为对 Groovy / JRuby / Jython 等其他动态语言的支持）。如实标注，不编造。

### 第 12 章 CXF 对动态语言的支持

#### 12.1 CXF 对 JavaScript 的支持

> 使用如下**两个步骤**完成：
> 1. **定义 JAX-WS 样式的元数据**
> 2. **编写服务的业务逻辑数据**

##### 12.1.1 定义 JAX-WS 样式的元数据

###### ① 为什么需要「变量代替注解」

> Java 使用**注解**来指定 JAX-WS 元数据。**由于 JavaScript 不支持注解**，所以采用**普通的 JavaScript 变量**来定义 JavaScript 实现的元数据。
> **CXF 框架把任何「相同名字」或用「`WebServiceProvider` 开头」的 JavaScript 变量都作为 JAX-WS 元数据变量。**

| 语言 | 元数据表达方式 |
|---|---|
| Java | **注解**（`@WebService`、`@WebServiceProvider`、`@ServiceMode`...） |
| JavaScript | **普通变量**（`var WebServiceProvider1 = {...}`） |

> [!note] 命名规则（**核心考点**）
> CXF 识别元数据变量的规则有两条，**满足其一即可**：
> 1. 变量名**等于**某个元数据名（如 `wsdlLocation`、`serviceName`...）；
> 2. 变量名**以 `WebServiceProvider` 开头**（如 `WebServiceProvider1`、`WebServiceProvider`）→ **整个对象被视为元数据容器**。
>
> 所以示例中的 `var WebServiceProvider1 = { ... }` 被整体识别为**一组**元数据。

###### ② 可定义的 JAX-WS 元数据变量（**6 个，必背**）

| 变量 | 含义 |
|---|---|
| **`wsdlLocation`** | 指定 **WSDL 定义的网址** |
| **`serviceName`** | 指定**服务的名称** |
| **`portName`** | 会指定**服务的端口名称** |
| **`targetNamespace`** | 指定**服务的目的地命名空间** |
| **`ServiceMode`** | 服务模式（对应 Java 的 `@ServiceMode`，如 `PAYLOAD` / `MESSAGE`） |
| **`BindingMode`**、**`EndpointAddress`** | 绑定模式、端点地址 |

> [!info] 与 Java 注解的对照（一张表打通）
> | JavaScript 变量 | Java 注解 / 属性 | 本章出处 |
> |---|---|---|
> | `wsdlLocation` | `@WebService.wsdlLocation` | 6.2.1.2 ① |
> | `serviceName` | `@WebService.serviceName` | 6.2.1.2 ① |
> | `portName` | `@WebService.portName` | 6.2.1.2 ① |
> | `targetNamespace` | `@WebService.targetNamespace` | 6.2.1.2 ① |
> | `ServiceMode` | `@ServiceMode(Service.Mode.PAYLOAD)` | **11.3.2** |
> | `BindingMode` | `@BindingType` / `HTTPBinding.HTTP_BINDING` | **11.3.2** |
> | `EndpointAddress` | `Endpoint.publish(address, ...)` | 4.1 |
>
> **结论**：脚本服务的元数据与 Java 端**完全同源**，只是载体从注解变成变量。这保证了**同一份 WSDL 契约**可以用 Java 或 JS 实现。

###### ③ JavaScript 元数据描述示例

```javascript
var WebServiceProvider1 = {
    'wsdlLocation':    'file:./wsdl/hello_world.wsdl',
    'serviceName':     'SOAPService1',
    'portName':        'SoapPort1',
    'targetNamespace': 'http://apache.org/hello_world_soap_http'
}
```

**逐项解析：**

| 键 | 值 | 含义 |
|---|---|---|
| `wsdlLocation` | `file:./wsdl/hello_world.wsdl` | WSDL 用 **`file:` 协议**指向本地文件（也可用 `http:`） |
| `serviceName` | `SOAPService1` | 对应 WSDL 的 `<wsdl:service name>` |
| `portName` | `SoapPort1` | 对应 `<wsdl:port name>` |
| `targetNamespace` | `http://apache.org/hello_world_soap_http` | 目标命名空间 |

> [!note] 关键结论：**脚本服务是 WSDL 优先**
> 因为 JavaScript 没有类型信息，**无法从代码推导 WSDL**（做不了代码优先）。
> 所以脚本服务**必须提供现成的 WSDL**（`wsdlLocation`）——这一点与 6.3 的 WSDL 优先路线一致，是脚本实现的**硬性约束**。

##### 12.1.2 编写服务的业务逻辑数据

###### ① 机制：`invoke` 属性

> **通过查询 `WebServiceProvider` 变量的调用属性（`invoke`）来实现服务的逻辑。**
> **这个变量是一个函数，它接受一个输入参数：一个 `DOMSource` 节点，并返回相同类型的文档。**

| 项 | 说明 |
|---|---|
| 入口 | **`WebServiceProvider.invoke`** 函数 |
| 入参 | **一个 `DOMSource` 节点**（请求报文） |
| 返回 | **相同类型的文档**（响应报文） |

> [!note] 与 Java 的对照
> | | Java | JavaScript |
> |---|---|---|
> | 接口 | `Provider<DOMSource>` | 无接口，直接给 `WebServiceProvider` 挂 `.invoke` 属性 |
> | 方法 | `public DOMSource invoke(DOMSource request)` | `WebServiceProvider.invoke = function(document) {...}` |
> | 类型 | 强类型（`DOMSource`） | **弱类型**（就是 DOM 文档） |
>
> 二者**结构完全同构**——这正是 11.3 的 `RestSourcePayloadProvider implements Provider<DOMSource>`。

###### ② 业务逻辑示例

```javascript
WebServiceProvider.invoke = function(document) {
    var ns4 = "http://apache.org/hello_world_soap_http";

    // ① 创建一个新文档，根元素为 ns4:greetMeResponse
    var newDoc = document.getImplementation().createDocument(ns4, "ns4:greetMeResponse", null);

    // ② 创建子元素 ns4:responseType
    var e1 = newDoc.createElementNS(ns4, "ns4:responseType");

    // ③ 创建文本节点并插入
    var txt = newDoc.createTextNode("Hi " + name);
    e1.insertBefore(txt, null);

    // ④ 把子元素挂到根元素上
    newDoc.getDocumentElement().insertBefore(e1, null);

    return newDoc;
}
```

**代码逐行解析：**

| 行 | 操作 | 说明 |
|---|---|---|
| ① | `document.getImplementation().createDocument(ns4, "ns4:greetMeResponse", null)` | 用**入参文档的 `DOMImplementation`** 创建新文档，根元素 `ns4:greetMeResponse`（**即 SOAP 响应体内容**） |
| ② | `newDoc.createElementNS(ns4, "ns4:responseType")` | 创建**带命名空间**的子元素 |
| ③ | `newDoc.createTextNode("Hi " + name)` | 创建文本节点 |
| ④ | `newDoc.getDocumentElement().insertBefore(e1, null)` | 挂到根元素下（`insertBefore(node, null)` = appendChild） |
| — | `return newDoc` | 返回文档作为响应 |

> [!warning] 原文问题标注（两处）
> 1. **`name` 变量未定义**：`createTextNode("Hi " + name)` 中的 `name` 在函数内**没有声明**，也没从入参 `document` 里解析出来。真实实现应**先从 `document` 中提取请求参数**（如 `document.getElementsByTagName("ns4:requestType")` 后取文本）。
>    本例是**示意性伪代码**，如实标注。
> 2. **`getImplementation()` 的可用性**：入参被描述为 `DOMSource`，但示例直接调用了 `document.getImplementation()`（这是 **`Document`** 的方法，不是 `DOMSource` 的）。实际应写作 `document.getDocument()` 或类似方式先取出 `Document`。**原文此处类型不一致**，如实标注。

> [!note] 核心考点：脚本服务是「**DOM 到 DOM**」
> 脚本服务的全部工作 = **解析入参 DOM → 构造出参 DOM**。
> - 没有 JAXB、没有 POJO、没有类型绑定（呼应 7.1.3「文档无固定结构/要关注细节时用文档模型」）；
> - 优点：**零编译、改脚本即生效**、适合做**轻量适配层/编排层**；
> - 缺点：**无类型安全、全靠手工 DOM 操作**（呼应 6.5.1 对 Provider 的评价「代码会很长」）。

##### 12.1.3 部署 Script 服务

###### ① 发布命令

> 使用如下命令将 js 发布到服务器：

```bash
java org.apach.cxf.js.rhnio.ServerApp [-a addressURL] [-b baseAddressURL] file.js [file2.js ...]
```

**命令结构解析：**

| 部分 | 含义 |
|---|---|
| `java org.apach.cxf.js.rhnio.ServerApp` | CXF 提供的**脚本服务启动类** |
| `-a addressURL` | **完整地址**（含端口），见下 ② |
| `-b baseAddressURL` | **基地址**（不含端口），见下 ② |
| `file.js [file2.js ...]` | **一个或多个** JS 文件（可一次发布多个服务） |

> **如果 `ServerApp` 在文件中定位到 JAX-WS 元数据，则 `ServerApp` 为每个服务创建并注册一个 JAX-WS 的 `Provider<DOMSource>` 对象。该对象代理一个请求处理并在相关文件中实现。**

> [!warning] 原文拼写标注
> 类全名写作 `org.apach.cxf.js.rhnio.ServerApp`，其中：
> - **`org.apach`** 应为 **`org.apache`**（缺 `e`）；
> - **`rhnio`** 应为 **`rhino`**（**Rhino** 是 Mozilla 的 JavaScript 引擎，字母顺序颠倒）。
>
> 正确应为 **`org.apache.cxf.js.rhino.ServerApp`**。原文两处拼写错误，如实标注。
>
> **Rhino 是关键信息**：CXF 用 **Mozilla Rhino** 作为 JavaScript 引擎（JDK 6/7 内置的 JS 引擎就是 Rhino 的移植版），因此**脚本服务依赖 Rhino**。

> [!note] 核心机制（一句话）
> `ServerApp` 读取 JS → 发现 `WebServiceProvider*` 元数据变量 → **为每个服务生成并注册一个 `Provider<DOMSource>` 端点** → 请求进来时**代理调用** JS 里的 `invoke` 函数。
> 这与 12.1 开头「CXF 把脚本包装成 Provider 端点」完全吻合。

###### ② `-a` 与 `-b` 的区别（**必考**）

| 选项 | 命令示例 | 行为 |
|---|---|---|
| **`-a`（address）** | `java org.apach.cxf.js.rhnio.ServerApp -a http://cxf.apache.org/goodness xx.js` | 将其**发布到指定的网址和端口**；**如果 JS 中定义了端口 `portName`，则被覆盖** |
| **`-b`（baseAddress）** | `java org.apach.cxf.js.rhnio.ServerApp -b http://cxf.apache.org xx.js` | **使用 JS 中定义的端口发布** |

> [!note] 记忆法
> - **`-a` = Address = 完整地址，我说了算**（JS 里的 `portName` **被覆盖**）；
> - **`-b` = Base = 只给基址，端口听 JS 的**（用 JS 中 `portName` 拼出最终地址）。
>
> 最终地址 = `baseAddressURL` + `/` + `portName`（`-b` 模式）；或直接是 `addressURL`（`-a` 模式）。

> [!question] 自测
> 1. 脚本服务为什么必须提供 WSDL？
> 2. `-a` 和 `-b` 的区别？
> 3. JS 里 CXF 通过什么规则识别元数据变量？
>
> **答**：① JavaScript **无类型信息、无注解**，无法做代码优先推导 WSDL，必须 WSDL 优先（`wsdlLocation`）；② `-a` 用命令行给的**完整地址**（覆盖 JS 的 `portName`），`-b` 只给**基地址**、端口取自 JS 的 `portName`；③ **任何同名变量，或以 `WebServiceProvider` 开头的变量**。

##### 12.1.4 其他动态语言（**补充**，原文缺失）

> [!warning] 原文范围说明
> 第 12 章语料**只有 JavaScript** 一节，**未出现 Groovy / JRuby / Jython 等其他动态语言的内容**。
> 以下为**背景补充**，明确标注，不作原文冒充。

| 语言 | JSR-223 引擎 | 备注 |
|---|---|---|
| **JavaScript** | **Rhino**（JDK 6/7 内置；JDK 8+ 为 Nashorn，JDK 15 移除） | **本章原文唯一涉及的语言**；CXF 通过 `cxf-rt-javascript` + Rhino 支持 |
| **Groovy** | Groovy 引擎 | JVM 原生脚本语言，与 Java 互操作性最好 |
| **Jython** | Jython（Python） | Python 语法 |
| **JRuby** | JRuby（Ruby） | Ruby 语法 |

> [!note] 通用机制
> CXF 的动态语言支持基于 **JSR-223（Scripting for the Java Platform）** 的 `ScriptEngine` 抽象：
> 只要 JVM 上有对应语言的 `ScriptEngine`，就能用同样的「元数据 + `invoke` 函数」模式写服务端点。
> **JavaScript 只是本书给出的一个具体实例**。

#### 第 12 章 小结与高频考点

> [!note] 必背清单
> 1. **三步**：定义 JAX-WS 元数据（JS 变量）→ 编写 `WebServiceProvider.invoke` 函数 → `ServerApp` 部署
> 2. **为什么用变量不用注解**：**JavaScript 不支持注解**
> 3. **元数据识别规则**：**同名变量**，或**以 `WebServiceProvider` 开头的变量**
> 4. **6 个元数据变量**：`wsdlLocation`、`serviceName`、`portName`、`targetNamespace`、`ServiceMode`、`BindingMode`/`EndpointAddress`
> 5. **`invoke` 函数签名**：入参一个 **DOM 节点**，返回**同类型文档**
> 6. **部署命令**：`java org.apache.cxf.js.rhino.ServerApp [-a|-b] file.js`（原文写作 `org.apach...rhnio`，为笔误）
> 7. **`-a` vs `-b`**：`-a` 完整地址（**覆盖** JS 的 `portName`）；`-b` 基地址（**用** JS 的 `portName`）
> 8. **底层机制**：`ServerApp` 为每个服务**创建并注册一个 JAX-WS `Provider<DOMSource>` 端点**，请求代理到 JS 的 `invoke`
> 9. **JS 引擎**：**Mozilla Rhino**
> 10. **脚本服务是 WSDL 优先**（JS 无类型信息，无法代码优先）
## 第十部分 CXF 的高级功能（第 14 章）

> [!abstract] 第 14 章主线
> 第 14 章讲 CXF 的三个高级扩展点：
> 1. **Feature（14.1）**——把「一组拦截器 + 配置」打包成**可复用的功能单元**，一次添加即可定制服务端/客户端/总线；
> 2. **Interceptors 与 Phases（14.2）**——CXF 的**基本功能单元**与**相位机制**，决定拦截器「何时执行」；
> 3. **Invoker（14.3）**——控制「**谁来提供服务对象实例**」（单例 / 工厂 / Spring Bean）。
>
> **核心结论**：**Feature 是「拦截器组合的封装」，Interceptor 是「功能的最小单位」，Invoker 是「业务对象的提供者」**。

> [!warning] 源文件范围与编号说明
> 第 14 章语料包含：**14.1、14.1.1、14.1.2、14.1.4、14.2、14.2.1.1、14.2.1.2、14.3、14.3.1**。
> - **14.1.3 缺失**（无内容）；
> - **14.4（SAAJ 包和类 / 创建带限定名称的 SOAP 元素 / SOAP 的各种操作）在本书语料中位于第 6 章文件内**，已按原文出现位置收录于 **6.5.1.1 ⑤ 之下**（见该处的编号错位说明）；
> - **未出现**：异步、Failover、集群、OSGi、Message 与 Exchange 模型的系统讲解（Message/Exchange 已在 5.3.2 讲过）。
> 相关补充会**明确标注**为补充内容。

### 第 14 章 CXF 的高级功能

#### 14.1 CXF 的 Feature 功能

##### 14.1.1 CXF 的 Feature 功能说明

**① Feature 的定位**

> 实现 CXF 的 Feature 功能通常是**通过添加功能来定制服务端、客户端和总线**。
> 例如，增加一个 **`LoggingFeature`** 功能来记录服务端和客户端的**每个消息**。

| 特性 | 说明 |
|---|---|
| 作用对象 | **服务端、客户端、总线（Bus）** 都能加 |
| 本质 | **一组拦截器 + 相关配置的打包** |
| 价值 | **一次添加，多处复用**（避免每处都手写几个 `add(new XxxInterceptor())`） |

**② 核心机制：`initializeProvider(InterceptorProvider)`**

> 默认，**CXF 的所有初始化方法都委托给 Feature 对象的 `initializeProvider(InterceptorProvider)` 方法**。如果开发人员希望增加一些新功能，**只需要覆盖该方法即可**。

```java
public abstract class AbstractFeature {
    ...
    protected void initializeProvider(InterceptorProvider provider, Bus bus) {
        // 对 Feature 有特殊处理时，把要操作的内容添加到 initializeProvider 方法即可
    }
    ...
}
```

> [!note] 核心考点：为什么是 `initializeProvider(InterceptorProvider, Bus)`？
> 因为 **`InterceptorProvider` 是 Bus / Endpoint / Client / Service / Binding 的共同父接口**（见 5.3.8）。
> 传入 `provider`，Feature 就**不关心自己被加到了哪里**（总线？端点？客户端？），统一用 `provider.getInInterceptors().add(...)` 即可。
> 这就是 Feature 能「**一处编写、到处挂载**」的原因——**面向接口而非面向具体组件**。
> 第二个参数 `Bus` 则允许 Feature 访问全局资源（如 `bus.getExtension(...)`）。

##### 14.1.2 编写和配置 CXF 的 Feature

###### ① 编写 Feature：继承 `AbstractFeature` + 覆盖 `initializeProvider`

> 编写 Feature 的方法：**继承 `AbstractFeature` 抽象类并覆盖 `initializeProvider` 方法**，同时在新建 Feature 类中写功能扩展代码来**定制客户端或服务器配置拦截器**。

```java
public class LoggingFeature extends AbstractFeature {
    // 静态常量：限制每条消息最多打印 10 KB（防止大报文撑爆日志）
    private static final LoggingInInterceptor IN  = new LoggingInInterceptor(10 * 1024);
    private static final LoggingOutInterceptor OUT = new LoggingOutInterceptor(10 * 1024);

    @Override
    protected void initializeProvider(InterceptorProvider provider, Bus bus) {
        if (limit == 10 * 1024) {                       // （原文如此，见下方 warning）
            provider.getInInterceptors().add(IN);       // 加入站日志拦截器
            provider.getOutInterceptors().add(OUT);     // 加出站日志拦截器
        }
        ...
    }
}
```

> [!warning] 原文代码问题标注（两处）
> 1. **`limit` 变量未定义**：`if (limit == 10 * 1024)` 中的 `limit` 在类中**没有声明**（既不是字段也不是参数）。
>    推测原意是「 Feature 上有一个可配置的 `limit` 属性，默认 10 KB 时挂这两个静态拦截器」。
>    实际写法应为：`private int limit = 10 * 1024;` 并配 getter/setter。如实标注。
> 2. **拦截器用 `static final`**：`LoggingInInterceptor` 用 `static final` 共享是**可以的**（呼应 5.3.6：拦截器**不要用可变成员变量**；这两个拦截器内部无可变状态），属于正确示范。

> [!note] 为什么 CXF 内置拦截器要用 `static final`？
> 回到 5.3.6 的红线：**Interceptor 不能依赖成员变量做状态存储**（多线程）。
> `LoggingInInterceptor` 是无状态的配置持有者（只有 limit），所以可以安全地做成 `static final` **单例共享**，避免每个端点都 `new` 一个。

###### ② 配置 Feature 的三种方式

**方式一：注解 `@Features`（加在实现类上）**

> 要在服务器和客户端添加 Feature 功能，需要使用服务类的 **Feature 注释**。

```java
@Features(features="org.apache.cxf.jaxws.service.AnnotationFeature")
public class HelloServiceImpl implements HelloService {
    ..
}
```

**方式二：编程方式（加到 `ServerFactoryBean` / `ClientFactoryBean`）**

```java
// 服务端
ServerFactoryBean factory = new ServerFactoryBean();
MyFeature feature = new MyFeature();
factory.setFeatures(new ArrayList().add(feature));
...

// 客户端
ClientFactoryBean client = new ClientFactoryBean();
client.setFeatures(new ArrayList().add(feature));
..
```

> [!warning] 原文代码错误标注
> `factory.setFeatures(new ArrayList().add(feature))` 有两处问题：
> 1. **`new ArrayList().add(feature)` 返回的是 `boolean`**，不是 `List` —— **类型不匹配，无法编译**；
> 2. 正确写法（也是 14.1.4 示例中使用的）是：
>    ```java
>    factory.getFeatures().add(feature);                  // 推荐
>    // 或
>    factory.setFeatures(Arrays.asList(feature));
>    ```
> 另：原文用**裸类型** `new ArrayList()`（未写泛型）。如实标注。

**方式三：XML 配置文件**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:cxf="http://cxf.apache.org/core"
       xmlns:jaxws="http://cxf.apache.org/jaxws"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
                           http://www.springframework.org/schema/beans/spring-beans.xsd
                           http://cxf.apache.org/core
                           http://cxf.apache.org/schemas/core.xsd
                           http://cxf.apache.org/jaxws
                           http://cxf.apache.org/schemas/jaxws.xsd">

    <!-- 给 bus 增加 Feature 功能 -->
    <cxf:bus>
        <cxf:features>
            <cxf:logging/>
        </cxf:features>
    </cxf:bus>

    <bean id="myFeature" class="...MyFeature" />

    <!-- 客户端 -->
    <jaxws:client id="client" serviceClass="xxx">
        <jaxws:features>
            <bean ref="myFeature"/>
        </jaxws:features>
    </jaxws:client>

    <!-- 服务端 -->
    <jaxws:server id="client" serviceBean="xxx" address="xxx">
        <jaxws:features>
            <bean ref="myFeature"/>
        </jaxws:features>
    </jaxws:server>
</beans>
```

**三种配置方式对照（**必背**）：**

| 方式 | 语法 | 作用范围 |
|---|---|---|
| **注解** | `@Features(features="全限定类名")` | 该类（服务端实现类 / 客户端） |
| **编程** | `factory.getFeatures().add(feature)` | 该工厂创建的 Server / Client |
| **XML（Bus 级）** | `<cxf:bus><cxf:features><cxf:logging/></cxf:features></cxf:bus>` | **全局**（该 Bus 上所有端点） |
| **XML（端点级）** | `<jaxws:features><bean ref="myFeature"/></jaxws:features>` | 该 `<jaxws:client>` / `<jaxws:server>` |

> [!note] 新出现的命名空间：`cxf:`（core）
> 本章首次出现 **`xmlns:cxf="http://cxf.apache.org/core"`**（schemaLocation `http://cxf.apache.org/schemas/core.xsd`）。
> 它用于配置 **Bus 级别的公共设施**：`<cxf:bus>`、`<cxf:features>`、`<cxf:inInterceptors>`、`<cxf:outInterceptors>`、`<cxf:logging/>`。
> 与 `jaxws:`（JAX-WS 前端）、`simple:`（简化前端）、`jms:`、`http-conf:` 并列——**同一个 `<beans>` 外壳下的不同 CXF 命名空间**（呼应 9.1.1 ③）。

> [!warning] 原文小错
> `<jaxws:server id="client" ...>` 的 **id 写成了 `client`**（与上面的 `<jaxws:client id="client">` 重复），Spring 中 **id 必须唯一**，否则后者覆盖前者。应为 `id="server"` 之类。如实标注。
> 另：`<bean ref="myFeature"/>` 的 Spring 正确写法通常是 **`<ref bean="myFeature"/>`**。

##### 14.1.3 （原文缺失）

> [!warning] 原文缺失
> 编号从 `14.1.2` 直接跳到 `14.1.4`，**`14.1.3` 无内容**。如实标注。

##### 14.1.4 CXF 实现 Feature 例子（**GZIP 压缩**）

###### ① SEI 和实现

> 与之前相同（复用 `ProjectManager` / `ProjectManagerImpl`）。

###### ② 服务端发布程序（GZIP 压缩）

```java
public class Server {
    public Server() {
        ProjectManager projectManager = new ProjectManagerImpl();

        // CXF 自带 Feature 用于压缩消息
        GZIPFeature gzip = new GZIPFeature();
        gzip.setThreshold(1);                    // 压缩阈值：1 字节（即几乎全部压缩）

        JaxWsServerFactoryBean server = new JaxWsServerFactoryBean();
        server.setServiceBean(projectManager);
        String address = "http://localhost:8000/ProjectManager";
        server.setAddress(address);
        server.getFeatures().add(gzip);          // ← 正确写法（对比 14.1.2 的错误写法）
        server.create();
    }
}
```

**代码要点：**

| 行 | 要点 |
|---|---|
| `GZIPFeature gzip = new GZIPFeature()` | **CXF 自带的 Feature**，用于对消息做 **GZIP 压缩** |
| `gzip.setThreshold(1)` | **压缩阈值 = 1 字节**：超过 1 字节就压缩（**演示用**，生产一般设 1 KB～几十 KB，小报文压缩反而变慢变大） |
| `server.getFeatures().add(gzip)` | **这才是正确的加 Feature 写法**（`getFeatures()` 返回 List，再 `add`） |

> [!note] GZIPFeature 的价值与代价
> - ✅ 大幅减少 SOAP/XML 报文的**网络传输量**（XML 冗余度高，压缩率通常 **80%+**）；
> - ❌ 增加 **CPU 开销**（压缩/解压）；
> - ⚠️ **两端都要启用**——服务端压缩了客户端不解压，拿到的是乱码；
> - ⚠️ 阈值太小会**得不偿失**（1 字节就压缩 → 几字节的响应也走压缩，纯浪费 CPU）。
>
> **与 **MTOM** 的分工**：MTOM 解决「**二进制附件**」，GZIP 解决「**文本报文**」，两者可叠加。

###### ③ 客户端调用程序

> 通过配置文件配置 `GZIPFeature`。

```xml
<jaxws:client id="projectManager" serviceClass="...ProjectManager"
              address="http://localhost:8000/ProjectManager">
    <jaxws:features>
        <bean class="org.apache.cxf.transport.common.gzip.GZIPFeature">
            <property name="threshold" value="1"/>
        </bean>
    </jaxws:features>
</jaxws:client>
```

> [!warning] 原文缺失与标注
> 原文只写了「通过配置文件配置 `GZIPFeature`」一句话，**未给出实际 XML**。上方 XML 为**按 14.1.2 的 XML 范式补齐的示意**，明确标注为补充。

##### 14.1.5 CXF 内置 Feature 一览（**补充**，原文仅出现 Logging / GZIP）

> [!warning] 补充内容，非原文

| Feature | 作用 | 备注 |
|---|---|---|
| `LoggingFeature` | 记录每个消息（入站 + 出站） | **本章原文示例** |
| `GZIPFeature` | 消息 GZIP 压缩 | **本章原文示例（14.1.4）** |
| `JMSConfigFeatures` | 注入 JMS 配置 | **8.3.3 原文出现** |
| `WSAddressingFeature` | 支持 **WS-Addressing** | 1.2 提到的标准 |
| `WSPolicyFeature` | 支持 **WS-Policy** | 1.2 提到的标准 |
| `FastInfosetFeature` | 启用 **FastInfoset** 二进制 XML | 1.3.2 提到的格式 |
| `MTOMFeature` / `@MTOM` | 启用 **MTOM** | 7.4 的能力 |
| `LoggingFeature` 的 XML 简写 | `<cxf:logging/>` | 14.1.2 原文 |

#### 14.2 CXF 的拦截器（Interceptors）和相位器（Phases）

> [!abstract] 14.2 主线
> **拦截器（Interceptors）是 CXF 的基本单元。**
> 本节要解决的核心问题是：**一个拦截器到底在「什么时候」被执行**——答案由 **Phase（相位）** 决定。

##### 14.2.1 拦截器的三个基本概念

###### ① 拦截器链与拦截器的机会

> 拦截器（Interceptors）是 CXF 的**基本单元**。
> **当服务被调用时，首先创建一个拦截器链（InterceptorChain）。** 在其上，**每个拦截器都有机会处理拦截器的消息**，包括：
> - **读消息**
> - **修改消息**
> - **增加消息头**
> - **验证消息**，等等

###### ② 四个方向的拦截器链（**核心考点，必背**）

> 拦截器可以应用在服务器端和客户端。
> **当 CXF 客户端调用 CXF 服务端时**：
> - 对于 **CXF 客户端**拦截器而言，这是一个**传出拦截器链**；
> - 但对于 **CXF 服务器端**而言，这是一个**传入拦截器链**。
>
> **当服务器发送响应返回给客户端**：
> - 对于 **CXF 服务器端**的拦截器，这是一个**传出拦截器链**；
> - 而对于 **CXF 客户端**而言，这是一个**传入拦截器链**。
>
> **在 SOAPFaults 情况下**：
> - CXF 框架将创建一个**独立的传出错误处理拦截器链**；
> - 客户端将创建一个**独立的传入错误处理拦截器链**。

**四链模型（**必背**）：**

| 场景 | 角色 | 链类型 |
|---|---|---|
| 客户端**发请求** | 客户端 | **Out（传出）链** |
| 服务端**收请求** | 服务端 | **In（传入）链** |
| 服务端**发响应** | 服务端 | **Out（传出）链** |
| 客户端**收响应** | 客户端 | **In（传入）链** |
| 服务端**出错** | 服务端 | **OutFault（传出错误）链** |
| 客户端**收到错误** | 客户端 | **InFault（传入错误）链** |

```text
   客户端                                    服务端
     |--- Out 链（发请求） ------------->  In 链（收请求）
     |                                        |
     |                                   业务调用（Invoker）
     |                                        |
     |<-- In 链（收响应） --------------  Out 链（发响应）
     |
     |   出错时：
     |<-- InFault 链 -------------------  OutFault 链
```

> [!note] 核心考点：「In / Out」是**相对于自己**的
> 同一个 HTTP 请求，从客户端看是 **Out**、从服务端看是 **In**。
> 这就是为什么 `LoggingOutInterceptor` 挂客户端能打印请求报文、挂服务端能打印响应报文——**同一个类在不同角色下打印的是不同方向的消息**。

###### ③ CXF 内置的三个拦截器

| # | 内置拦截器 | 作用 |
|---|---|---|
| ① | **`SoapActionInterceptor`** | 处理 **SOAPAction 消息头**（呼应 6.5.1.1 ⑤ 的 SOAPAction MIME 头） |
| ② | **`StaxInInterceptor`** | 从**传输的输入流**中创建一个 **StAX `XMLStreamReader`**（即「字节 → XML 事件流」的入口） |
| ③ | **`Attachment(In/Out)Interceptor`** | 转换**多部分/相关（multipart/related）消息**到**一系列附件**（呼应 7.4 **MTOM** 与 6.5.1.1 ⑩ 的 `AttachmentPart`） |

##### 14.2.2 相位（Phases）——**本章最重要的表**

> **拦截器链被划分为几个阶段。**
> **每个拦截器的阶段定义一般在拦截器的构造方法中。**
> **每个阶段（Phases）可能包含多个拦截器。**

###### ① 传入（In）拦截器链的阶段（**11 个，按顺序**）

| # | Phase | 含义 |
|---|---|---|
| 1 | **`RECEIVE`** | **传输级处理** |
| 2 | **`(PRE/USER/POST)_STREAM`** | **数据流级处理 / 传输** |
| 3 | **`READ`** | 这通常会发生在**读取消息头**的阶段 |
| 4 | **`(PRE/USER/POST)_PROTOCOL`** | **协议处理**，如 JAX-WS 的 SOAP 处理程序 |
| 5 | **`UNMARSHAL`** | **请求的解组**（XML → Java 对象，即 DataBinding 的 `DataReader`） |
| 6 | **`(PRE/USER/POST)_LOGICAL`** | **解组请求的处理**（操作 Java 对象） |
| 7 | **`PRE_INVOKE`** | **预调用**操作 |
| 8 | **`INVOKE`** | **服务调用**（真正反射调业务方法，由 Invoker 完成，见 14.3） |
| 9 | **`POST_INVOKE`** | **即将离开服务**的调用链 |

> [!warning] 原文笔误
> 原文写作 **`UNMARHSAL`**（字母顺序颠倒），正确拼写为 **`UNMARSHAL`**。如实标注。

###### ② 传出（Out）拦截器链的阶段（**12 个，按顺序**）

| # | Phase | 含义 |
|---|---|---|
| 1 | **`SETUP`** | 为以下几个阶段进行**任何设置** |
| 2 | **`(PRE/USER/POST)_LOGICAL`** | **编组对象的处理**（操作 Java 对象） |
| 3 | **`PREPARE_SEND`** | **连接的开放** |
| 4 | **`PRE_STREAM`** | 流处理前的准备 |
| 5 | **`PRE_PROTOCOL`** | **杂项协议行动** |
| 6 | **`WRITE`** | **协议消息的写法**，如 **SOAP 信封** |
| 7 | **`MARSHAL`** | **对象的编组**（Java 对象 → XML，即 `DataWriter`） |
| 8 | **`(USER/POST)_PROTOCOL`** | **协议消息的处理** |
| 9 | **`(USER/POST)_STREAM`** | **字节层次的处理** |
| 10 | **`SEND`** | **最后消息的发送**和**输出流关闭** |

###### ③ `PRE/USER/POST` 三段式约定

> [!note] 命名规律（**必背**）
> CXF 把若干阶段拆成 **`PRE_` / `USER_` / `POST_`** 三个子阶段：
>
> | 子阶段 | 含义 | 谁在用 |
> |---|---|---|
> | **`PRE_*`** | 框架自己的**预处理** | CXF 内部拦截器 |
> | **`USER_*`** | **留给用户**扩展的位置 | **自定义拦截器应挂在这里** |
> | **`POST_*`** | 框架自己的**后处理** | CXF 内部拦截器 |
>
> 涉及的三组：`*_STREAM`（字节流）、`*_PROTOCOL`（协议/SOAP 头）、`*_LOGICAL`（业务对象）。
> **自定义拦截器的落位原则**：
> - 要操作 **SOAP 头 / 报文原文** → `USER_PROTOCOL` 或 `USER_STREAM`；
> - 要操作 **业务对象（Java 对象）** → `USER_LOGICAL`。

###### ④ In 链与 Out 链的对照（理解数据流）

```text
【In 链】字节 → XML → 对象 → 调用
RECEIVE（传输）
  → *_STREAM（字节流）
  → READ（读消息头）
  → *_PROTOCOL（协议/SOAP 头）
  → UNMARSHAL（解组：XML → Java 对象）   ← 数据绑定在这里
  → *_LOGICAL（操作 Java 对象）
  → PRE_INVOKE → INVOKE（调业务方法）     ← Invoker 在这里
  → POST_INVOKE

【Out 链】对象 → XML → 字节 → 发送
SETUP（设置）
  → *_LOGICAL（操作 Java 对象）
  → PREPARE_SEND（开连接）
  → PRE_STREAM → PRE_PROTOCOL
  → WRITE（写 SOAP 信封）
  → MARSHAL（编组：Java 对象 → XML）     ← 数据绑定在这里
  → (USER/POST)_PROTOCOL
  → (USER/POST)_STREAM（字节层）
  → SEND（发送并关闭流）
```

> [!warning] 反直觉点：`WRITE` 在 `MARSHAL` **之前**
> 直觉上应该「先编组对象，再写信封」。但 CXF 的顺序是：
> **`WRITE`（写 SOAP 信封骨架）→ `MARSHAL`（把对象编组进 Body）**。
> 原因是**流式处理**：CXF 先把 Envelope/Header 写进输出流，再让数据绑定往 Body 里写，避免一次性在内存中构造完整文档。
> 记不住就想：**先搭信封骨架，再往里填内容**——这样大报文也只需要常驻一小段缓冲。

> [!info] 与 5.3.7 的呼应
> 5.3.7 提到 `InterceptorChain` 有 `doInterceptStartingAfter` / `doInterceptStartingAt`——这两个方法就是**按 Phase / 按拦截器名跳转执行**，其依据正是本节的 Phase 划分。

##### 14.2.1.1 CXF 的 InterceptorProviders 使用

###### ① 添加拦截器的唯一方式

> CXF 内部几个不同组件可以对一个 `InterceptorChain`（拦截器链）提供多种 `Interceptors`（拦截器）。
> **对一个拦截器链要添加拦截器，只需把拦截器提供到 `InterceptorProvider` 即可**，如：

```java
provider.getInInterceptors().add(new MyInterceptor());
```

###### ② `InterceptorProvider` 接口的四个方法

```java
public interface InterceptorProvider {
    List<Interceptor> getInInterceptors();         // 入站
    List<Interceptor> getOutInterceptors();        // 出站
    List<Interceptor> getOutFaultInterceptors();   // 出站错误
    List<Interceptor> getInFaultInterceptors();    // 入站错误
}
```

> [!note] 四条链（正好对应 14.2.1 ② 的四链模型）
> | 方法 | 对应链 |
> |---|---|
> | `getInInterceptors()` | **In**（收请求 / 收响应） |
> | `getOutInterceptors()` | **Out**（发请求 / 发响应） |
> | `getOutFaultInterceptors()` | **OutFault**（服务端出错时发出） |
> | `getInFaultInterceptors()` | **InFault**（客户端收到错误时） |
>
> 5.3.8 只提到了 `getInInterceptors()` / `getOutInterceptors()`，**本节补全了另外两条 Fault 链**。

###### ③ 实现 `InterceptorProvider` 的组件（**5 个，必背**）

> CXF 框架内实现 `InterceptorProvider` 接口的组件有：**客户端、服务器端点（Endpoint）、服务（Service）、总线、绑定**。

| 组件 | 英文 | 作用域 |
|---|---|---|
| **总线** | `Bus` | **全局**（该 JVM 内全部） |
| **服务器端点** | `Endpoint` | 该端点 |
| **服务** | `Service` | 该服务 |
| **绑定** | `Binding` | 该绑定 |
| **客户端** | `Client` | 该客户端 |

> [!note] 与 5.3.8 的对照
> 5.3.8 说的是「Bus 都继承它」并列举了 Bus / Endpoint / Client / Server / Binding / Service / Conduit / Destination。
> 本节给出的官方清单是 **5 个**：**客户端、服务器端点、服务、总线、绑定**。
> 两处**略有出入**（5.3.8 多了 Server / Conduit / Destination），如实标注——实际 CXF 中实现该接口的组件**不止 5 个**，本节是主要清单。

##### 14.2.1.2 编写和配置一个拦截器

###### ① 编写拦截器：继承 `AbstractPhaseInterceptor` 或其子类

> 直接继承 **`AbstractPhaseInterceptor`**，或继承其子类，如 **`AbstractSoapInterceptor`** 等。
> **从 `AbstractSoapInterceptor` 继承的拦截器可以访问消息接口的方法。**

**示例：`AttachmentInInterceptor`（CXF 内置）**

```java
public class AttachmentInInterceptor extends AbstractPhaseInterceptor<Message> {

    public AttachmentInInterceptor() {
        super("receive");                    // ← 在构造方法中指定 Phase = "receive"
    }

    public void handleMessage(Message message) {
        // GET 请求没有附件，直接跳过
        if (isGET(message)) {
            LOG.fine("AttachmentInInterceptor skipped in HTTP GET method");
            return;
        }

        // 读取 Content-Type 判断是否支持该 MIME 类型
        String contentType = (String) message.get("Content-Type");
        if (AttachmentUtil.isTypeSupported(contentType, getSupportedTypes())) {
            AttachmentDeserializer ad = new AttachmentDeserializer(message, getSupportedTypes());
            try {
                ad.initializeAttachments();      // 反序列化附件
            } catch (IOException e) {
                throw new Fault(e);              // CXF 的运行时异常
            }
        }
    }
    ...
}
```

**代码要点：**

| 行 | 要点 |
|---|---|
| `extends AbstractPhaseInterceptor<Message>` | 泛型参数指定处理的**消息类型**（这里是通用 `Message`） |
| `super("receive")` | **在构造方法中指定 Phase** —— 字符串 `"receive"` 即 `Phase.RECEIVE` |
| `message.get("Content-Type")` | `Message` 本质是一个 **`Map<String, Object>` 风格的容器**（属性存取） |
| `throw new Fault(e)` | CXF 的运行时异常（呼应 5.3.6 `handleMessage(...) throws Fault`） |
| `isGET(message)` | **GET 请求跳过附件处理**（因为 GET 没有请求体/附件） |

> [!note] 两个基类该怎么选（**核心考点**）
> | 基类 | 能拿到的消息类型 | 适用 |
> |---|---|---|
> | **`AbstractPhaseInterceptor<Message>`** | 通用 `Message` | 通用处理（传输级、字节级） |
> | **`AbstractSoapInterceptor`（子类）** | **`SoapMessage`** | **需要访问 SOAP 头 / SOAP 版本等信息** |
>
> > 继承 `AbstractPhaseInterceptor` 子类的拦截器可以**获得比直接从 `AbstractPhaseInterceptor` 继承的拦截器更具体的消息接口信息**。
> > **`AbstractSoapInterceptor` 是其一个子类**，从它继承的拦截器**可以访问 SOAP 消息头和 `SoapMessage` 类而非 `Message` 类**。
>
> 记忆：**要碰 SOAP 就继承 `AbstractSoapInterceptor`；否则用 `AbstractPhaseInterceptor`。**

###### ② 控制同一 Phase 内的先后顺序：`getBefore()` / `getAfter()`

> 对于同一阶段运行在其他拦截器的前面或后面的方法：

```java
public class MyInterceptor extends AbstractSoapInterceptor {
    public MyInterceptor() {
        super(Phase.USER_PROTOCOL);
        // 该拦截器运行在同一阶段中 Interceptor1 拦截器「之后」
        getAfter().add(Interceptor1.class.getName());
        // 该拦截器运行在同一阶段中 Interceptor2 拦截器「之前」
        getBefore().add(Interceptor2.class.getName());
    }
}
```

> [!note] 两层排序机制（**必背**）
> | 层级 | 机制 | 控制者 |
> |---|---|---|
> | **跨 Phase** | Phase 的**固定顺序**（如 `RECEIVE` 一定在 `READ` 之前） | CXF 框架 |
> | **Phase 内** | **`getBefore()` / `getAfter()`** 声明对其他拦截器的相对顺序 | **开发者** |
>
> `getBefore()` / `getAfter()` 接收的是**拦截器的类名字符串**（`Class.getName()`）。
> 若声明的顺序**成环**（A 在 B 前、B 在 A 前），CXF 会在建链时报错。

###### ③ 通过编程添加拦截器（三种位置）

**① 添加到服务器：**

```java
Server server = serverFactoryBean.create();
server.getEndpoint().getInterceptor().add(new MyInterceptor());
```

**② 添加到客户端：**

```java
ClientProxyFactoryBean factory = new ClientProxyFactoryBean();
factory.setServiceClass(ProjectManager.class);
factory.setAddress("http://localhost:9000/ProjectManager");
factory.getInterceptor().add(new MyInterceptor());
ProjectManager projectManager = (ProjectManager) factory.create();
```

**③ 使用注解（通过 SEI 或服务器加入）：**

> 当 CXF 创建了服务器或客户端，**CXF 的拦截器根据注释被添加到系统中**。

```java
@InInterceptors(interceptors={"com.xx.Test1Interceptor"})
@InFaultInterceptors(interceptors={"com.xx.Test2Interceptor", "com.xx.Test4Interceptor"})
@OutInterceptors(interceptors={"com.xx.Test3Interceptor"})
@WebService
public class ...
```

**四个注解（与 `InterceptorProvider` 的四条链一一对应）：**

| 注解 | 对应链 |
|---|---|
| `@InInterceptors` | In |
| `@OutInterceptors` | Out |
| `@InFaultInterceptors` | InFault |
| `@OutFaultInterceptors` | OutFault |

> [!warning] 原文 API 名称标注
> ① ② 中的 **`getInterceptor()`** 方法名**存疑**。
> CXF 的实际 API 是 `getInInterceptors()` / `getOutInterceptors()`（见 14.2.1.1 的 `InterceptorProvider` 接口定义），**并没有 `getInterceptor()` 这个单数方法**。
> 且 `server.getEndpoint()` 返回的 `Endpoint` 也没有 `getInterceptor()`。
> 正确写法应为：
> ```java
> // 服务端
> server.getEndpoint().getInInterceptors().add(new MyInterceptor());
> // 客户端
> factory.getInInterceptors().add(new MyInterceptor());
> ```
> 原文写作 `getInterceptor().add(...)` 属**笔误**，如实标注。

###### ④ 通过配置添加拦截器（Bus 级）

```xml
<bean id="MyInterceptor" class="xxxx" />

<cxf:bus>
    <cxf:inInterceptors>
        <ref bean="MyInterceptor" />
    </cxf:inInterceptors>
    <cxf:outInterceptors>
        <ref bean="MyInterceptor" />
    </cxf:outInterceptors>
</cxf:bus>
```

> [!note] 核心结论
> 挂到 **`<cxf:bus>`** 上 → **全局生效**（该 Bus 上所有客户端与服务端端点都会走这个拦截器）。
> 这是**最省事的全局日志/全局鉴权做法**，但要注意**性能影响**（所有消息都要过一遍）。

###### ⑤ 拦截器添加方式汇总（**必背**）

| 方式 | 代码 / 配置 | 作用范围 |
|---|---|---|
| **编程 - Client** | `factory.getInInterceptors().add(...)` | 该客户端 |
| **编程 - Server** | `server.getEndpoint().getInInterceptors().add(...)` | 该服务端点 |
| **编程 - Bus** | `bus.getInInterceptors().add(...)` | **全局** |
| **注解** | `@InInterceptors` / `@OutInterceptors` / `@InFaultInterceptors` / `@OutFaultInterceptors` | 该 SEI / 实现类 |
| **XML - Bus** | `<cxf:bus><cxf:inInterceptors><ref bean="..."/></cxf:inInterceptors></cxf:bus>` | **全局** |
| **XML - 端点** | `<jaxws:inInterceptors>` / `<jaxws:outInterceptors>` | 该端点 |
| **Feature** | `initializeProvider(provider, bus)` 里统一 add | 取决于 Feature 挂哪 |

##### 14.2.3 WS-Security 与 `WSS4JInInterceptor`（**补充**，原文未展开）

> [!warning] 原文范围说明
> 第 14 章语料**未出现 WS-Security 的具体实现**。1.2 节把 `[[WS-Security]]` 列为 CXF 支持的标准之一。
> 以下为**基于 CXF 通用实践的补充**，明确标注。

| 拦截器 | 方向 | 作用 |
|---|---|---|
| **`WSS4JInInterceptor`** | 入站 | **校验**签名/加密/用户名令牌（`UsernameToken`）、时间戳 |
| **`WSS4JOutInterceptor`** | 出站 | **生成**签名/加密/令牌 |

```java
// 服务端：校验客户端传来的 UsernameToken
Map<String, Object> inProps = new HashMap<>();
inProps.put(WSHandlerConstants.ACTION, WSHandlerConstants.USERNAME_TOKEN);
inProps.put(WSHandlerConstants.PASSWORD_TYPE, WSConstants.PW_TEXT);
// 密码回调：校验用户名密码
inProps.put(WSHandlerConstants.PW_CALLBACK_REF, new ServerPasswordCallback());

endpoint.getInInterceptors().add(new WSS4JInInterceptor(inProps));
```

> [!note] 安全拦截器应该挂在哪个 Phase？
> **校验**必须在业务逻辑之前 → 挂在 **In 链的 `PRE_PROTOCOL` / `USER_PROTOCOL`**（此时报文还是 SOAP 原文，可验签）；
> **签名/加密生成**必须在报文写出之前 → 挂在 **Out 链的 `PRE_PROTOCOL` / `USER_PROTOCOL` / `WRITE` 附近**。
> **绝不能挂 `_LOGICAL`**——那时已经解组成 Java 对象，原文已丢失，**无法验签**。

#### 14.3 CXF 的代理（Invoker）

##### 14.3.1 CXF 的代理（Invoker）功能说明

> **`Invoker` 允许开发人员定义一个特定的方法，它可以为服务提供单个对象**，即通过一个**工厂**来进行创建或使用 **JavaBeans**。
> 在这种情况下，**单个实例化对象被创建并提供给所有的服务调用**。

> [!note] 核心考点：Invoker 管的是「对象从哪来」
> 默认情况下，CXF 每次调用会 **new 一个服务实现类实例**（或按 JAX-WS 规则创建）。
> `Invoker` 让你接管这一步：
> - **单例**：所有调用共用一个对象（**必须保证线程安全！**）；
> - **从 Spring 拿**：服务实现类是 Spring 托管的 Bean（可 `@Autowired` 依赖）；
> - **自定义工厂**：按需创建（如多租户场景按租户选实现）。

> [!warning] 单例 Invoker 的线程安全红线
> 「**单个实例化对象被创建并提供给所有的服务调用**」意味着**并发调用共享同一个实例**。
> 若服务实现类里有**可变的实例字段**（计数器、缓存、连接），**必须**：
> - 用 `synchronized` / `AtomicXxx` / `ConcurrentHashMap`；
> - 或改成无状态（推荐）。
> 这与 5.3.6「Interceptor 不要用成员变量」是**同一类问题的两个场景**。

##### 14.3.2 使用示例

```java
// 访问服务对象的两种方法
ServerFactoryBean factory = new ServerFactoryBean();
Server service = factory.create();
EnpointImpl endpoint = (EnpointImpl) Endpoint.publish("http://host/service", new MyService());
Server service = factory.create();

// 设置 invoker
service.setInvoker(new BeanInvoker(new MyCustomBean(somParams)));
```

**代码解析：**

| 行 | 要点 |
|---|---|
| `factory.create()` | 创建 `Server` 实例 |
| `Endpoint.publish(...)` 强转 `EndpointImpl` | 另一种拿到服务端对象的途径（**返回的是 `EndpointImpl`**） |
| `service.setInvoker(...)` | **设置 Invoker** |
| `new BeanInvoker(new MyCustomBean(somParams))` | **`BeanInvoker`** = 「永远返回同一个指定对象」的 Invoker；`MyCustomBean` 是你预先构造好的实例（可带参数） |

> [!warning] 原文问题标注（三处）
> 1. **`EnpointImpl` 拼写**：应为 **`EndpointImpl`**（缺 `i`）。
> 2. **变量名重复声明**：`Server service = factory.create();` 出现了**两次**，且中间夹着 `EnpointImpl endpoint = ...`。这是**示意性伪代码**，实际无法编译（同一作用域重复声明）。
> 3. **`somParams`** 疑为 `someParams` 的笔误（缺 `e`）。
> 如实标注。

**`BeanInvoker` 的正确完整用法（对照 7.2.2 的 Spring 配置）：**

```java
// 独立 Java 应用
ServerFactoryBean sf = new ServerFactoryBean();
sf.setServiceClass(ProjectManager.class);
sf.setAddress("http://localhost:9000/ProjectManager");
sf.setInvoker(new BeanInvoker(new ProjectManagerImpl()));  // 指定唯一的业务对象
sf.create();
```

```xml
<!-- Spring 方式（7.2.2 原文出现的写法） -->
<jaxws:server id="bookServer" serviceClass="..." address="..." bus="cxf">
    <jaxws:invoker>
      <bean class="org.apache.cxf.service.invoker.BeanInvoker">
        <constructor-arg>
          <bean class="org.myorg.mytypes.AnonymousComplexTypeImpl"/>
        </constructor-arg>
      </bean>
    </jaxws:invoker>
</jaxws:server>
```

> [!note] 三种 Invoker 用法对照
> | 方式 | 写法 | 场景 |
> |---|---|---|
> | **编程** | `server.setInvoker(new BeanInvoker(new MyBean()))` | 独立应用 |
> | **Spring XML** | `<jaxws:invoker><bean class="...BeanInvoker"><constructor-arg>...</constructor-arg></bean></jaxws:invoker>` | Spring 托管（**7.2.2 原文**） |
> | **Spring 集成** | `SpringInvoker`（从容器按 bean id 取） | 服务实现需要依赖注入 |

> [!info] 与 5.5 的呼应
> 5.5.3 提到服务模型的三个实现组件之一是 **`invoker` 组件**（负责真正反射调用业务方法）。
> 本节的 `Invoker` 就是它——**它决定「拿哪个对象、调哪个方法」**。
> 在 14.2.2 的 Phase 表中，Invoker 的工作发生在 **`INVOKE`** 阶段。

##### 14.3.3 Message 与 Exchange 模型回顾（**已见于 5.3.2**）

> [!note] 交叉引用
> 任务要求覆盖的 **Message 与 Exchange 模型**，本书的讲解在 **5.3.2**：
> - **`Message`**：CXF 传递信息的**基础**，所有操作都转换成消息格式传输；与 `Interceptor` 结合执行处理；
> - **`Exchange`（交换器）**：不仅进行消息转换，还可**转换特定属性**；持有 in/out/fault 消息；
> - **对开发人员不可见**，但数据绑定与协议绑定最终都转换为消息组件的处理机制。
>
> 详见本文档 `#### 5.3.2 Messaging 组件的两个核心接口` 与 `> [!warning] 易错点：Message 与 Exchange 的关系`。

##### 14.3.4 异步、Failover、集群、OSGi（**补充**，原文缺失）

> [!warning] 原文缺失说明（重要）
> 第 14 章语料**未包含**异步调用、Failover、集群、OSGi 的内容（语料在 14.3.1 即结束）。
> 以下为 **CXF 通用能力补充**，明确标注，不作原文冒充。其中「异步」在本书中另有两处相关原文：
> - **5.3.1 / 5.3.7**：`InterceptorChain` 的 **`pause` / `resume`** —— 这是 CXF 异步的**底层机制**；
> - **6.5.1.1 ⑬**：Dispatch 的 `invokeAsync` / `invokeOneWay` —— JAX-WS 标准异步 API。

###### ① 异步（Asynchronous）

| 层次 | 机制 | 出处 |
|---|---|---|
| **JAX-WS 标准 API** | `Response<T> invokeAsync(T msg)`（**轮询**）；`Future<?> invokeAsync(T msg, AsyncHandler<T> handler)`（**回调**）；`void invokeOneWay(T msg)`（**无响应**） | 6.5.1.1 ⑬ |
| **CXF 传输/链层** | `InterceptorChain.pause()` / `resume()` —— 链暂停后**释放线程**，响应到达再恢复 | **5.3.1、5.3.7（原文）** |
| **CXF 客户端** | 使用 `java.util.concurrent.Future` + `AsyncHandler`；或设置 `org.apache.cxf.continuations` | 补充 |

```java
// JAX-WS 标准异步：回调方式
Future<?> future = dispatch.invokeAsync(request, new AsyncHandler<SOAPMessage>() {
    public void handleResponse(Response<SOAPMessage> res) {
        try {
            SOAPMessage reply = res.get();   // 取结果
        } catch (Exception e) { ... }
    }
});
```

> [!note] 核心价值
> 异步的意义是**不阻塞调用线程**：CXF 的 `pause`/`resume` 让拦截器链在等待响应时**不占用线程**，从而用少量线程支撑大量并发请求。
> **没有 5.3.7 的 pause/resume，就没有真正的异步。**

###### ② Failover（故障转移）

| 要点 | 说明 |
|---|---|
| 目的 | 服务不可用时**自动切换到备用地址**（呼应 1.1 的 SOA「更高可靠性：服务使用者可以被转接到可用的服务上」） |
| 实现 | **FailoverFeature** / `FailoverTargetSelector`：配置多个备选地址 |
| 触发条件 | 连接失败、超时、指定异常 |
| 注意 | **需要幂等**——重试可能导致重复提交；非幂等操作（如扣款）要谨慎 |

```java
FailoverFeature failover = new FailoverFeature();
failover.setTargetSelector(new FailoverTargetSelector());
// 配置多个备选地址，按顺序/随机策略选择
```

###### ③ 集群（Clustering）

| 要点 | 说明 |
|---|---|
| 目的 | 多个服务实例间**负载均衡 + 故障转移** |
| 实现 | CXF 提供 `ClusteringFeature` / 静态/动态服务列表 |
| 无状态前提 | 服务应**无状态**（否则需要会话复制 / 粘性会话） |
| 相关 | 与 1.1.2 的「SOA 集群环境中灵活部署」呼应 |

###### ④ OSGi

| 要点 | 说明 |
|---|---|
| 目的 | 把 CXF 部署到 **OSGi 容器**（如 Apache Karaf、Apache ServiceMix、Eclipse Equinox） |
| 价值 | **模块化、热部署、版本隔离**——SOA/ESB 场景常见 |
| CXF 支持 | CXF 的 jar 本身就是 **OSGi bundle**（`MANIFEST.MF` 带 `Bundle-SymbolicName` 等） |
| 典型组合 | **Karaf + CXF + Camel**（Camel-CXF 组件）——ESB 集成方案 |
| DOSGi | **Distributed OSGi**：用 CXF 作为远程传输，把 OSGi 服务暴露成 Web Service |

> [!note] 一句话串起来
> **OSGi 管模块化部署 → 集群管横向扩展 → Failover 管故障切换 → 异步管线程效率**。四者都是「企业级 CXF 部署」的必备能力，且都建立在 CXF **可插拔架构（Bus + Feature + Interceptor）** 之上。

#### 第 14 章 小结与高频考点

> [!note] 必背清单
> 1. **Feature 定位**：定制**服务端、客户端、总线**；本质是「拦截器 + 配置的打包」
> 2. **Feature 核心方法**：**`initializeProvider(InterceptorProvider provider, Bus bus)`**——所有初始化都委托给它，覆盖即可扩展
> 3. **Feature 三种配置**：`@Features` 注解 / `factory.getFeatures().add(...)` / XML（`<cxf:bus><cxf:features>` 全局、`<jaxws:features>` 端点级）
> 4. **新命名空间**：`xmlns:cxf="http://cxf.apache.org/core"` → `<cxf:bus>`、`<cxf:features>`、`<cxf:logging/>`、`<cxf:inInterceptors>`、`<cxf:outInterceptors>`
> 5. **`GZIPFeature`**：`setThreshold(1)`（阈值，演示值；生产应调大）；**两端都要启用**
> 6. **拦截器是 CXF 的基本单元**；服务被调用时**先创建拦截器链**
> 7. **四链模型**：客户端 Out / 服务端 In / 服务端 Out / 客户端 In；出错时 **OutFault / InFault 独立链**
> 8. **3 个内置拦截器**：`SoapActionInterceptor`（SOAPAction 头）、`StaxInInterceptor`（输入流 → `XMLStreamReader`）、`Attachment(In/Out)Interceptor`（multipart → 附件）
> 9. **In 链 9 个 Phase**：`RECEIVE` → `*_STREAM` → `READ` → `*_PROTOCOL` → `UNMARSHAL` → `*_LOGICAL` → `PRE_INVOKE` → `INVOKE` → `POST_INVOKE`
> 10. **Out 链 10 个 Phase**：`SETUP` → `*_LOGICAL` → `PREPARE_SEND` → `PRE_STREAM` → `PRE_PROTOCOL` → `WRITE` → `MARSHAL` → `(USER/POST)_PROTOCOL` → `(USER/POST)_STREAM` → `SEND`
> 11. **`PRE/USER/POST` 约定**：**自定义拦截器挂 `USER_*`**；`USER_PROTOCOL`/`USER_STREAM` 操作报文原文，`USER_LOGICAL` 操作 Java 对象
> 12. **`WRITE` 在 `MARSHAL` 之前**（先搭信封骨架，流式填充 Body）
> 13. **`InterceptorProvider` 四方法**：`getInInterceptors()` / `getOutInterceptors()` / `getOutFaultInterceptors()` / `getInFaultInterceptors()`
> 14. **实现 InterceptorProvider 的 5 个组件**：**客户端、服务器端点、服务、总线、绑定**
> 15. **拦截器基类选择**：`AbstractPhaseInterceptor<Message>`（通用）vs **`AbstractSoapInterceptor`**（要访问 **SOAP 头 / `SoapMessage`**）
> 16. **Phase 内排序**：`getAfter().add(Xxx.class.getName())` / `getBefore().add(...)`
> 17. **四个拦截器注解**：`@InInterceptors` / `@OutInterceptors` / `@InFaultInterceptors` / `@OutFaultInterceptors`
> 18. **Invoker**：决定「服务对象从哪来」；`BeanInvoker`（**单例**，注意线程安全）；工作在 **`INVOKE`** Phase
## 未纳入源文件

> [!warning] 原文目录缺章声明
> 本合集依据的源目录 `Backend接口\Apache CXF` **缺少第 2、3、10、13 章**，因此本笔记**未包含**这四章的任何内容。
> 以下清单**如实标注缺失，不编造、不推测章节内容**。

| 缺失章节 | 状态 | 说明 |
|---|---|---|
| **第 2 章** | ❌ **源文件缺失** | 语料中不存在对应文件，笔记未覆盖 |
| **第 3 章** | ❌ **源文件缺失** | 语料中不存在对应文件，笔记未覆盖 |
| **第 10 章** | ❌ **源文件缺失** | 语料中不存在对应文件，笔记未覆盖 |
| **第 13 章** | ❌ **源文件缺失** | 语料中不存在对应文件，笔记未覆盖 |

**本笔记实际覆盖的章节（10 个）：第 1、4、5、6、7、8、9、11、12、14 章。**

> [!note] 章内亦有缺失的小节（汇总，便于回查原书）
> | 章节 | 缺失 / 编号跳跃的小节 |
> |---|---|
> | 第 1 章 | `1.1`、`1.3.1`、`1.3.4`、`2.2`、`3.2`、`3.3`；另「SOA 优点第 5 条：更好的伸缩性」仅有标题无展开 |
> | 第 5 章 | `5.8.2` 之后语料结束，`Conduit` / `Destination` 接口细节未展开（部分在第 8 章补充） |
> | 第 7 章 | `7.3.1` 之后至 `7.4` 之前为空白，Aegis 的详细特性/配置/示例**全部缺失**；`7.2.1` 优点第 3 条「数据兼容性好」无展开 |
> | 第 9 章 | **仅 9.1 与 9.1.1**；`9.1.2` 及以后、Feature 列表、JMX 管理、**9.2 调试**、**9.3 日志/log4j** 全部缺失 |
> | 第 11 章 | `11.1`、`11.2` 缺失（仅 11.3、11.4） |
> | 第 12 章 | `12.2` 及以后缺失（仅 JavaScript 一节，Groovy 等其他动态语言未在语料中） |
> | 第 14 章 | `14.1.3` 缺失；`14.4.x`（SAAJ）在语料中位于第 6 章文件内，已按原文位置收录于 6.5.1.1；**异步、Failover、集群、OSGi 未在语料中出现** |

> [!tip] 标注为「补充」的内容
> 为满足复习完整性，本笔记在若干处补充了 CXF 通用知识（均已在正文中用 `> [!warning] 补充/原文范围说明` 明确标注，未冒充原文）：
> - 8.2.2：`HTTPConduit` / `HTTPClientPolicy` 配置项与 TLS
> - 9.1.2 / 9.1.3：三种配置方式对比、调试与 log4j category
> - 11.4.3：`JAXRSClientFactory`、provider 注册、JSON provider 对比、`ExceptionMapper`
> - 12.1.4：其他动态语言（Groovy / Jython / JRuby）与 JSR-223
> - 14.2.3：`WSS4JInInterceptor` / `WSS4JOutInterceptor`
> - 14.3.4：异步、Failover、集群、OSGi

---

## 复习检查清单

> [!question] 自测（合上原书能答出来才算过关，共 30 条，覆盖全部 10 章）
>
> **第 1 章 概述**
> 1. CXF 的四大基本特性是什么？哪一条直接对应「可插拔架构」？
> 2. 三类协议绑定、五种数据绑定、三种数据格式、七种传输协议分别是什么？
> 3. `wsdl2java` 与 `java2ws` 的方向分别是什么？各自适用场景？
> 4. SOA 的四个关键词是什么？ESB 在 SOA 参考架构中处于什么地位？
>
> **第 4 章 简单例子**
> 5. 为什么 JAX-WS 的 SEI 方法参数必须加 `@WebParam`？不加会怎样？
> 6. `Endpoint.publish` 启动的服务为什么必须 `Thread.sleep` 阻塞主线程？
> 7. Servlet 容器部署时 `<jaxws:endpoint>` 的 `address` 为什么必须是**相对地址**？
> 8. JAXB 为什么不能直接映射 `Map`？`XmlAdapter<V,B>` 两个泛型哪个是 `BoundType`？
> 9. `RPC/LITERAL` 与 `DOCUMENT/LITERAL` 哪种是 WS-I 推荐？CXF 默认用哪种？
>
> **第 5 章 架构（最重要）**
> 10. CXF 的 8 大组件是什么？哪些对开发者「不可见」？
> 11. `Bus` 的两大职责是什么？为什么「一切操作最终都转换到对 Bus 的调用」？
> 12. 默认 Bus 工厂与实现类分别是什么？定义在哪个文件？`destroy-method` 是什么？
> 13. CXF 的「可插拔」是怎么实现的（classpath 加 jar 就生效的机制）？
> 14. 自定义 `Interceptor` 为什么**不能用成员变量**？状态应该放哪？
> 15. `InterceptorChain` 的 `pause` / `resume` 有什么用？
> 16. 前端依赖链是什么（从 JAX-WS/JAX-RS 的 FactoryBean 到 Interceptors）？
> 17. `ServiceInfo` 的三个子组件是什么？分别对应 WSDL 的什么元素？
> 18. `Binding` 与 `DataBinding` 的区别？`Conduit` 与 `Destination` 的区别？
>
> **第 6 章 前端应用**
> 19. CXF 支持哪 5 种前端？哪些支持 SOAP？
> 20. `@WebService` 的 `name` / `targetNamespace` / `serviceName` / `portName` 默认值分别是什么？哪两个属性**不能写在 SEI 上**？
> 21. `@WebMethod` 的「要么全标要么全不标」规则是什么？如何排除某个方法？
> 22. `@WebParam` 的 `mode` 为 `OUT`/`INOUT` 时，参数类型必须是什么？为什么？
> 23. `Dispatch` 的 `MESSAGE` 模式与 `PAYLOAD` 模式区别？JAXB 能用于哪个？
> 24. `Dispatch` 的四种数据类型及其适用条件？（`Source` / `SOAPMessage` / `DataSource` / JAXB）
> 25. `QName` 的 `equals`/`hashCode` 是否考虑前缀？为什么？
> 26. 动态客户端的三步是什么？为什么只能用反射构造入参？
>
> **第 7 章 数据绑定**
> 27. 数据绑定相对于 DOM 的 4 个优点？哪两种场景**不该**用数据绑定？
> 28. Base64 为什么会让数据变长 1/3？（给出具体位数换算）
> 29. 启用 MTOM 后，Java 侧类型从什么变成什么？由哪个注解 / XSD 属性触发？
> 30. MTOM 的四种启用写法是什么？服务端开了客户端没开会怎样？

> [!question] 自测（续，第 8/9/11/12/14 章，共 25 条）
>
> **第 8 章 传输**
> 31. CXF 支持哪四种传输？哪一种是 JVM 内部的？
> 32. WSDL 中如何区分 SOAP 1.1 与 SOAP 1.2 的绑定？两者的信封命名空间分别是什么？
> 33. `HTTPClientPolicy` 的 `ConnectionTimeout` 与 `ReceiveTimeout` 分别管什么？默认多少？
> 34. `<http-conf:conduit>` 的 `name` 属性格式是什么？写错会怎样？
> 35. 开发一个 JMS 程序的 6 个步骤是什么？
> 36. `jms:address` 的 6 个属性分别是什么？
> 37. `jms:runtimePolicy` 的 `useMessageIDAsCorrelationID` 与 `transactional` 默认值是什么？
> 38. `jms:sessionPoolConfig` 的 `lowWaterMark` / `highWaterMark` 默认值是多少？
> 39. `ObjectMessage` 与 `TextMessage` 在 Java 侧的数据存储方式分别是什么？
> 40. Local 传输的地址格式是什么？为什么要把 `soap/http` 也注册给 `LocalTransportFactory`？
> 41. JMS 示例的运行顺序是什么？为什么不能乱？
>
> **第 9 章 配置、调试和日志**
> 42. CXF 配置管理包括哪 4 部分？
> 43. CXF 默认在哪里找配置文件？Servlet 容器中呢？如何覆盖？
> 44. 两个覆盖配置位置的系统属性分别是什么？
> 45. CXF 配置文件与 Spring 配置文件的关系？（哪一部分与 Spring 有关？）
> 46. 想看完整的 SOAP 报文，应该加什么拦截器、挂在哪一层？
>
> **第 11 章 REST**
> 47. 用 JAX-WS 做 REST 需要哪 4 个改动？
> 48. 服务端怎么拿到 HTTP 方法、路径、查询串？（给出三个 `MessageContext` key）
> 49. JAX-RS 的 `@Path` / `@GET` / `@PathParam` / `@QueryParam` / `@Produces` 各管什么？
> 50. 实体 Bean 为什么必须加 `@XmlRootElement`？
> 51. `http://localhost:9000/ws/jaxrs` + `@Path("/customer")` + `@Path("/{id}/info")` 拼出的完整 URL 是什么？
> 52. `JAXRSServerFactoryBean` 的关键 API 有哪些？它能挂 CXF 通用拦截器吗？
> 53. CXF 2.x 与 3.x 的默认 JSON provider 分别是什么？
>
> **第 12 章 动态语言**
> 54. 为什么 JavaScript 服务要用**变量**而不是注解来定义元数据？
> 55. CXF 识别 JS 元数据变量的规则是什么？
> 56. `ServerApp` 的 `-a` 与 `-b` 有什么区别？
> 57. `ServerApp` 底层为每个服务创建了什么对象？
>
> **第 14 章 高级功能**
> 58. Feature 的核心方法是什么？为什么传 `InterceptorProvider` 就能「一处编写到处挂载」？
> 59. Feature 的三种配置方式是什么？Bus 级全局配置用什么命名空间？
> 60. In 链有哪 9 个 Phase？Out 链有哪 10 个？（按顺序说出关键几个即可）
> 61. 为什么 `WRITE` 在 `MARSHAL` **之前**？
> 62. 自定义拦截器应该挂在 `PRE_*` / `USER_*` / `POST_*` 中的哪一个？为什么？
> 63. `AbstractPhaseInterceptor` 与 `AbstractSoapInterceptor` 怎么选？
> 64. `InterceptorProvider` 的四个方法是什么？CXF 中哪 5 个组件实现了它？
> 65. Invoker 管什么？`BeanInvoker` 意味着什么？有什么线程安全红线？

> [!tip] 及格线
> 上面 65 条中，**第 5 章（10-18）、第 6 章注解（19-22）、第 14 章 Phase（58-64）** 是必须满分的三块——它们决定了你能不能在出问题时**定位到是哪一层错了**。

---

## 相关笔记

- [[Apache CXF]]
- [[JAX-WS]]
- **JAX-RS**
- [[WebService]]
- **SOAP**
- **WSDL**
- **SOA**
- **ESB**
- **Bus**
- **拦截器**
- **JAXB**
- **Aegis**
- **XMLBeans**
- **MTOM**
- **DataHandler**
- **HTTPConduit**
- **WS-Security**
- **WSS4J**
- **SAAJ**
- [[JMS]]
- **Spring 框架**
- [[REST]]
- [[JSON]]
- **OSGi**
- **WebService 安全**

